# Gamified Learning System — Project Plan
> **Audience:** AI Project Manager — for breakdown into executable tasks for Claude Code.

---

## 1. Project Overview

A Python-based gamified learning platform where users (Players) and NPCs grow by acquiring skills and completing missions/training. No traditional "overall level" exists — power is determined by the accumulation of stats derived from skills. A single System actor governs the rules, skill validation, and economy.

---

## 2. Actors

| Actor | Count | Description |
|-------|-------|-------------|
| **Player** | Many | Human-controlled. Has stats, skills, gold. |
| **NPC** | Many | System/programmatically controlled. Behaves like a Player except actions are automated. |
| **System** | 1 | Global authority. Manages skill list, validates submissions, issues missions. |

---

## 3. Core Data Models

### 3.1 Stats
Every Player and NPC has 5 base stats. Stats are **derived** from skills — they are not set directly.

```
Stats:
  - strength      (float, min: 0)
  - speed         (float, min: 0)
  - intelligence  (float, min: 0)
  - stamina       (float, min: 0)
  - charm         (float, min: 0)

total_power = sum of all stats  # replaces "overall level"
```

### 3.2 Skill Definition (System-managed master list)

```
SkillDefinition:
  - skill_id          (unique string, e.g. "basic-science")
  - name              (string)
  - category          (enum: BASIC | MEDIUM | ADVANCED | MASTER)
  - base_stat_contributions (dict)
      # e.g. { "intelligence": 1 }
      # e.g. { "speed": 1, "stamina": 1 }
  - status            (enum: PENDING | APPROVED | REJECTED)
  - submitted_by      (actor_id or "system")
  - verified_by       (actor_id, only System can approve)
```

**Skill Contribution Examples:**
| Skill | Category | Stat Contributions |
|---|---|---|
| basic-science | BASIC | +1 intelligence |
| basic-running | BASIC | +1 speed, +1 stamina |
| basic-pullup | BASIC | +1 stamina, +1 strength |
| medium-english | MEDIUM | +5 intelligence, +1 charm |
| basic-makeup | BASIC | +1 charm |
| basic-math | BASIC | +1 intelligence |

### 3.3 Player Skill Instance (per actor)

```
ActorSkill:
  - skill_id          (ref to SkillDefinition)
  - level             (int, 0–100)
  - current_xp        (float)
  - xp_to_next_level  (float, computed)
  - is_unlocked       (bool)
      # False when level == 0; must reach level 1 to activate stat contribution
  - effective_contribution (dict)
      # base_stat_contributions * level_multiplier
```

**Level Unlock Rule:**
- Level 0 = skill exists but contributes **nothing** to stats.
- Level 1 = skill is unlocked; base stat contributions become active.
- Levels 2–100 = multiplier applied to base contributions.

---

## 4. Skill Leveling System

### 4.1 Level Multiplier

Each level has a defined multiplier applied to the skill's base stat contribution.

```
Multiplier Table (illustrative — exact values to be configured):
  Level 1  → multiplier = 1.0   (base value)
  Level 2  → multiplier = 1.1
  Level 3  → multiplier = 1.21
  ...
  Level N  → multiplier = round(1.0 * (1.1 ^ (N-1)), 4)
  
  # Alternatively, load multipliers from a config table for fine-tuned control.
```

```pseudo
function get_multiplier(level):
    if level == 0: return 0
    return MULTIPLIER_TABLE[level]  # loaded from config

function compute_effective_contribution(skill_def, actor_skill):
    if actor_skill.level == 0: return {}
    multiplier = get_multiplier(actor_skill.level)
    return { stat: value * multiplier for stat, value in skill_def.base_stat_contributions }
```

### 4.2 XP Required per Level

XP requirement scales with level to discourage easy maxing.

```pseudo
function xp_required_to_level(current_level):
    BASE_XP = 100
    SCALING_FACTOR = 1.5
    return floor(BASE_XP * (SCALING_FACTOR ^ current_level))

# Examples:
# Level 0 → 1: 100 XP
# Level 1 → 2: 150 XP
# Level 5 → 6: 759 XP
# Level 99 → 100: very large number
```

### 4.3 XP Allocation

When an actor gains XP from a mission/training, it is **not raw XP to one skill** but distributed according to an **allocation ratio**.

```
XPGain:
  - total_xp      (float)
  - allocation    (dict)  # { skill_id: ratio }  — must sum to 1.0
  # e.g. { "basic-running": 0.6, "basic-pullup": 0.4 }
```

```pseudo
function allocate_xp(actor, xp_gain):
    for skill_id, ratio in xp_gain.allocation:
        skill = actor.get_skill(skill_id)
        skill.current_xp += xp_gain.total_xp * ratio
        check_level_up(actor, skill)

function check_level_up(actor, skill):
    while skill.current_xp >= xp_required_to_level(skill.level):
        skill.current_xp -= xp_required_to_level(skill.level)
        skill.level += 1
        skill.is_unlocked = True  # becomes true at level 1
        recalculate_stats(actor)
        if skill.level >= 100: break
```

---

## 5. Stats Recalculation

Stats are always **derived**, never stored directly as a mutable value.

```pseudo
function recalculate_stats(actor):
    stats = { "strength": 0, "speed": 0, "intelligence": 0, "stamina": 0, "charm": 0 }
    for actor_skill in actor.skills:
        contributions = compute_effective_contribution(
            get_skill_def(actor_skill.skill_id),
            actor_skill
        )
        for stat, value in contributions:
            stats[stat] += value
    actor.stats = stats
    actor.total_power = sum(stats.values())
```

---

## 6. Skill Management

### 6.1 Adding Skills to Actor

- Any **APPROVED** BASIC skill can be self-added by any actor.
- Medium/Advanced/Master skills may have prerequisites (to be configured per skill).
- Adding a skill initialises it at **level 0**.

```pseudo
function add_skill_to_actor(actor, skill_id):
    skill_def = system.get_approved_skill(skill_id)
    if skill_def is None: raise SkillNotFoundError
    if actor.has_skill(skill_id): raise SkillAlreadyOwnedError
    actor.skills.append(ActorSkill(skill_id=skill_id, level=0, current_xp=0))
```

### 6.2 Submitting New Skills

- Players and NPCs can **propose** new skills.
- Proposed skills enter `PENDING` status.
- Only **System** can approve or reject.
- Approved skills are added to the global skill list.

```pseudo
function submit_skill(submitter, skill_proposal):
    new_skill_def = SkillDefinition(
        ...skill_proposal fields...,
        status = PENDING,
        submitted_by = submitter.id
    )
    system.skill_pending_queue.append(new_skill_def)

function system_review_skill(skill_id, decision):  # decision: APPROVE | REJECT
    skill_def = system.get_pending_skill(skill_id)
    skill_def.status = decision
    skill_def.verified_by = system.id
    if decision == APPROVE:
        system.approved_skill_list.append(skill_def)
```

---

## 7. Missions

### 7.1 Mission Structure

```
Mission:
  - mission_id        (unique)
  - title             (string)
  - description       (string)
  - issued_by         (System or NPC id)
  - required_skills   (list of { skill_id, min_level })
  - sub_missions      (list of Mission, optional — nested)
  - time_limit        (duration in seconds/minutes)
  - deadline          (datetime, computed at acceptance)
  - status            (enum: OPEN | IN_PROGRESS | COMPLETED | FAILED | EXPIRED)
  - xp_reward         (XPGain object — total XP + allocation ratio)
  - gold_reward       (float)
  - assigned_to       (actor_id, set at acceptance)
```

### 7.2 Mission Lifecycle

```pseudo
function accept_mission(actor, mission_id):
    mission = system.get_open_mission(mission_id)
    validate_skill_requirements(actor, mission.required_skills)
    mission.assigned_to = actor.id
    mission.deadline = now() + mission.time_limit
    mission.status = IN_PROGRESS

function complete_mission(actor, mission_id):
    mission = get_mission(mission_id)
    if now() > mission.deadline:
        mission.status = EXPIRED
        raise MissionExpiredError  # no XP, no gold
    
    # Check all sub-missions completed if any
    if mission.sub_missions:
        for sub in mission.sub_missions:
            if sub.status != COMPLETED: raise SubMissionIncompleteError

    mission.status = COMPLETED
    allocate_xp(actor, mission.xp_reward)
    actor.gold += mission.gold_reward
    recalculate_stats(actor)

function fail_mission(actor, mission_id):
    mission = get_mission(mission_id)
    mission.status = FAILED
    # No XP, no gold awarded
```

### 7.3 Sub-Missions

Sub-missions follow the same structure as a Mission recursively. They must all be completed before the parent mission can be marked complete.

```pseudo
function check_deadline_violations():
    # Run periodically (scheduler / event loop)
    for mission in all_active_missions:
        if now() > mission.deadline and mission.status == IN_PROGRESS:
            fail_mission(mission.assigned_to, mission.mission_id)
```

---

## 8. Training

### 8.1 Training Structure

Training is a self-directed or NPC/System-directed activity targeting skill XP gain.

```
Training:
  - training_id       (unique)
  - title             (string)
  - initiated_by      (any actor or system)
  - target_skills     (list of skill_id — which skills gain XP)
  - tasks             (list of TrainingTask, 1 to many)
  - time_limit        (duration)
  - deadline          (datetime, set at start)
  - status            (enum: ACTIVE | COMPLETED | FAILED | EXPIRED)
  - xp_reward         (XPGain object)
  - assigned_to       (actor_id)

TrainingTask:
  - task_id
  - description
  - is_completed      (bool)
```

### 8.2 Training Lifecycle

```pseudo
function start_training(actor, training):
    training.assigned_to = actor.id
    training.deadline = now() + training.time_limit
    training.status = ACTIVE

function complete_training_task(actor, training_id, task_id):
    training = get_training(training_id)
    task = training.get_task(task_id)
    task.is_completed = True

function finalise_training(actor, training_id):
    training = get_training(training_id)
    if now() > training.deadline:
        training.status = EXPIRED
        raise TrainingExpiredError
    if not all(task.is_completed for task in training.tasks):
        raise TrainingIncompleteError
    training.status = COMPLETED
    allocate_xp(actor, training.xp_reward)
    recalculate_stats(actor)
```

---

## 9. Gold & Economy

```
Actor.gold  (float, min: 0)

Sources of gold:
  - Completing missions (gold_reward field on Mission)

Uses of gold:
  - Purchasing items (shop system — to be defined in future scope)
  - Potentially: paying for certain trainings or skills (future scope)
```

---

## 10. System Actor Responsibilities

| Responsibility | Description |
|---|---|
| Skill List Management | Owns the canonical approved skill list |
| Skill Approval | Reviews PENDING skills; approves or rejects |
| Mission Issuance | Can create and publish missions to any actor |
| Deadline Enforcement | Runs background checks; marks expired missions/trainings as FAILED |
| Rule Enforcement | Validates all business rules (skill requirements, level checks, etc.) |

---

## 11. Entity Relationship Summary

```
System
  └── manages ──► SkillDefinition[] (approved list)
  └── issues ───► Mission[]

Player / NPC
  └── has ──────► ActorSkill[] (instances of SkillDefinition)
  └── has ──────► Stats (derived from ActorSkill[])
  └── has ──────► Gold (float)
  └── accepts ──► Mission[]
  └── runs ─────► Training[]
  └── submits ──► SkillDefinition (to System for approval)

Mission
  └── may contain ► SubMission[] (recursive)
  └── requires ───► SkillRequirement[] (skill_id + min_level)
  └── rewards ────► XPGain + Gold

Training
  └── contains ───► TrainingTask[] (1 to many)
  └── rewards ────► XPGain (no gold)

XPGain
  └── allocates ──► ActorSkill.current_xp (by ratio)
  └── triggers ───► Level Up → Multiplier recalc → Stats recalc
```

---

## 12. Key Business Rules (Enforcement Checklist)

1. **Skill level 0 = no stat contribution.** Stats only kick in at level 1+.
2. **Only System can approve skills.** Player/NPC submissions are always PENDING until reviewed.
3. **All actors (Player + NPC) follow identical skill/stat/XP rules.**
4. **Mission failure (timeout or explicit) = zero XP, zero gold.**
5. **Training failure (timeout or incomplete tasks) = zero XP.**
6. **Stats are always recomputed from skills** — never set directly.
7. **Total Power = sum of all 5 stats** — this is the actor's effective rank.
8. **Sub-missions must all be completed** before parent mission can complete.
9. **XP allocation ratios must sum to 1.0** — enforced on creation.
10. **Skill level cap is 100.**
11. **Gold minimum is 0** — cannot go negative.

---

## 13. Suggested Module Breakdown (for AI Project Manager)

| Module | Responsibility |
|---|---|
| `models/` | All dataclasses/Pydantic models: Actor, Skill, Mission, Training, XPGain, Stats |
| `engine/skill_engine.py` | Skill add/remove, XP allocation, level-up, multiplier logic, stat recalc |
| `engine/mission_engine.py` | Mission creation, acceptance, completion, failure, sub-mission validation |
| `engine/training_engine.py` | Training creation, task completion, finalisation |
| `engine/system.py` | System actor logic: skill approval queue, mission issuance, deadline scheduler |
| `engine/economy.py` | Gold tracking, transactions |
| `data/skill_definitions.json` | Seed data for approved skills and their base contributions |
| `data/multiplier_table.json` | Level 1–100 multiplier values |
| `scheduler.py` | Background loop to check deadlines and expire missions/trainings |
| `cli.py` or `api.py` | Entry point (CLI for now; API later if needed) |
| `tests/` | Unit tests per module |

---

## 14. Out of Scope (Future Considerations)

- Shop / item purchase system (gold usage)
- PvP or actor-vs-actor interactions
- Skill prerequisites / unlock trees for Medium/Advanced/Master
- NPC AI behaviour logic (automated mission acceptance, training)
- Persistence layer (database — SQLite or Postgres)
- Frontend / UI

---

*End of Project Plan — v1.0*

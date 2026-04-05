# 02 — Skills

> The core progression mechanic. Skills define what actors can do and drive all stat growth.

---

## 1. Skill Definition (System-managed master list)

```
SkillDefinition:
  - skill_id                (unique string, e.g. "basic-science")
  - name                    (string)
  - category                (enum: BASIC | MEDIUM | ADVANCED | MASTER)
  - base_stat_contributions (dict)
      # e.g. { "intelligence": 1 }
      # e.g. { "speed": 1, "stamina": 1 }
  - prerequisites           (list of { skill_id, min_level }, default: [])
  - status                  (enum: PENDING | APPROVED | REJECTED)
  - submitted_by            (actor_id or "system")
  - verified_by             (actor_id, only System can approve)
```

### Base Stat Budget by Category

Each category defines a **range** for base stat contributions. Within a tier, general skills sit at the low end and specialized skills sit at the high end. All skills start from BASIC and progress upward through the tiers.

| Category | Base Stat Range (per contribution) | Typical Total Base | XP Cost Multiplier |
|---|---|---|---|
| BASIC | 1–3 | 1–5 | 1x |
| MEDIUM | 3–9 | 6–15 | 3x |
| ADVANCED | 10–25 | 15–40 | 10x |
| MASTER | 25–60 | 30–90 | 30x |

> **Design rationale:**
> - Ranges allow **specialization depth within a tier** — a specialized BASIC skill (e.g., neurology) can have higher base stats than a general BASIC skill (e.g., biology), but still requires prerequisites within the same tier.
> - The overlap between tier ranges is intentional — a maxed specialized BASIC skill equals an entry-level MEDIUM skill, rewarding horizontal depth.
> - The XP cost multiplier mirrors the tier jump so power-per-XP stays balanced.

### 1.1 Tier Balance — Effective Contributions (√level multiplier)

| Skill | Tier | Base | Lv 1 | Lv 10 | Lv 50 | Lv 100 |
|---|---|---|---|---|---|---|
| General BASIC | BASIC (low) | 1 | 1.0 | 3.2 | 7.1 | 10.0 |
| Specialized BASIC | BASIC (high) | 3 | 3.0 | 9.5 | 21.2 | 30.0 |
| General MEDIUM | MEDIUM (low) | 3 | 3.0 | 9.5 | 21.2 | 30.0 |
| Specialized MEDIUM | MEDIUM (high) | 9 | 9.0 | 28.5 | 63.6 | 90.0 |
| General ADVANCED | ADVANCED (low) | 10 | 10.0 | 31.6 | 70.7 | 100.0 |
| Specialized ADVANCED | ADVANCED (high) | 25 | 25.0 | 79.1 | 176.8 | 250.0 |
| General MASTER | MASTER (low) | 25 | 25.0 | 79.1 | 176.8 | 250.0 |
| Specialized MASTER | MASTER (high) | 60 | 60.0 | 189.7 | 424.3 | 600.0 |

Key crossover points:
- **Specialized BASIC lv 100 (30.0) = General MEDIUM lv 100 (30.0)** — deep BASIC mastery matches general MEDIUM mastery
- **General BASIC lv 100 (10.0) > General MEDIUM lv 1 (3.0)** — mastery always beats entry level
- Overlap between tiers is intentional and rewards horizontal specialization

### 1.2 Skill Progression — All Skills Start from BASIC

Every skill domain begins at BASIC tier and progresses through the tiers. Within each tier, skills can branch into specializations that have higher base stats but require prerequisites within the same tier.

**Example: Biology Skill Tree**

```
basic-biology (BASIC, base 1)
  ├──► basic-neurology (BASIC, base 2)        prereq: basic-biology lv 10
  │      └──► basic-neuroanatomy (BASIC, base 3)  prereq: basic-neurology lv 15
  │              └──► medium-neuroscience (MEDIUM, base 8)  prereq: basic-neuroanatomy lv 20
  │                      └──► advanced-neuroscience (ADVANCED, base 20)
  │                              └──► master-neuroscience (MASTER, base 55)
  │
  ├──► basic-botany (BASIC, base 2)            prereq: basic-biology lv 10
  │      └──► medium-botany (MEDIUM, base 5)
  │              └──► advanced-botany (ADVANCED, base 15)
  │
  └──► medium-biology (MEDIUM, base 3)         prereq: basic-biology lv 15
          └──► advanced-biology (ADVANCED, base 10)
                  └──► master-biology (MASTER, base 30)
```

> **Pattern:** General path (biology → medium-biology → ...) has lower base stats.
> Specialized path (biology → neurology → neuroanatomy → ...) costs more prerequisites
> but rewards higher base stats. Both are valid progression paths.

### Skill Contribution Examples

| Skill | Category | Stat Contributions | Total Base | Prerequisites |
|---|---|---|---|---|
| basic-biology | BASIC | +1 intelligence | 1 | none |
| basic-neurology | BASIC | +2 intelligence, +1 creativity | 3 | basic-biology lv 10 |
| basic-neuroanatomy | BASIC | +3 intelligence | 3 | basic-neurology lv 15 |
| basic-running | BASIC | +1 speed, +1 stamina | 2 | none |
| basic-sprinting | BASIC | +2 speed, +1 stamina | 3 | basic-running lv 10 |
| basic-math | BASIC | +1 intelligence | 1 | none |
| basic-makeup | BASIC | +1 charm | 1 | none |
| medium-biology | MEDIUM | +3 intelligence | 3 | basic-biology lv 15 |
| medium-neuroscience | MEDIUM | +5 intelligence, +3 creativity | 8 | basic-neuroanatomy lv 20 |
| medium-combat | MEDIUM | +3 strength, +3 speed | 6 | basic-pullup lv 10, basic-running lv 10 |
| advanced-biology | ADVANCED | +10 intelligence | 10 | medium-biology lv 20 |
| advanced-neuroscience | ADVANCED | +15 intelligence, +5 creativity | 20 | medium-neuroscience lv 20 |
| master-biology | MASTER | +30 intelligence | 30 | advanced-biology lv 30 |
| master-neuroscience | MASTER | +40 intelligence, +15 creativity | 55 | advanced-neuroscience lv 30 |

---

## 2. Actor Skill Instance (per actor)

```
ActorSkill:
  - skill_id              (ref to SkillDefinition)
  - level                 (int, 0–100)
  - current_xp            (float)
  - xp_to_next_level      (float, computed)
  - is_unlocked           (bool)
      # False when level == 0; level 1+ activates stat contribution
  - effective_contribution (dict)
      # base_stat_contributions * √level
```

### Level Unlock Rule

- Level 0 = skill exists but contributes **nothing** to stats.
- Level 1 = skill is unlocked; base stat contributions become active (multiplier = 1.0).
- Levels 2–100 = √level multiplier applied to base contributions.

---

## 3. Prerequisites

- **General BASIC** skills: no prerequisites — any actor can self-add.
- **Specialized BASIC** skills: may require other BASIC skills at a minimum level (horizontal depth).
- **MEDIUM / ADVANCED / MASTER** skills: require specific lower-tier skills at a minimum level.

Prerequisites are defined per skill in the `prerequisites` field. Prerequisites can reference skills within the **same tier** (for specialization) or from **lower tiers** (for progression).

| Skill | Category | Prerequisites | Notes |
|---|---|---|---|
| basic-biology | BASIC | none | General — entry point |
| basic-neurology | BASIC | basic-biology lv 10 | Specialized — same tier prereq |
| basic-neuroanatomy | BASIC | basic-neurology lv 15 | Deep specialization — chained BASIC |
| medium-neuroscience | MEDIUM | basic-neuroanatomy lv 20 | Cross-tier progression |
| medium-combat | MEDIUM | basic-pullup lv 10, basic-running lv 10 | Multiple prereqs |
| master-martial-arts | MASTER | advanced-combat lv 30 | High-tier progression |

> **Design rationale:** Prerequisites serve two purposes:
> 1. **Horizontal depth** — same-tier prereqs create specialization paths within BASIC/MEDIUM (biology → neurology → neuroanatomy).
> 2. **Vertical gating** — cross-tier prereqs force investment in lower tiers before unlocking higher ones, narrowing the specialist vs generalist power gap.

---

## 4. Adding Skills to an Actor

```pseudo
function add_skill_to_actor(actor, skill_id):
    skill_def = system.get_approved_skill(skill_id)
    if skill_def is None: raise SkillNotFoundError
    if actor.has_skill(skill_id): raise SkillAlreadyOwnedError
    if not meets_prerequisites(actor, skill_def): raise PrerequisiteNotMetError
    actor.skills.append(ActorSkill(skill_id=skill_id, level=0, current_xp=0))
```

---

## 5. Submitting New Skills

- Players, NPCs, and **System** can propose new skills.
- Player/NPC submissions enter `PENDING` status and require System approval.
- **System-submitted skills are auto-approved.**

```pseudo
function submit_skill(submitter, skill_proposal):
    new_skill_def = SkillDefinition(
        ...skill_proposal fields...,
        submitted_by = submitter.id
    )
    if submitter.is_system():
        new_skill_def.status = APPROVED
        new_skill_def.verified_by = submitter.id
        system.approved_skill_list.append(new_skill_def)
    else:
        new_skill_def.status = PENDING
        system.skill_pending_queue.append(new_skill_def)

function system_review_skill(skill_id, decision):  # decision: APPROVE | REJECT
    skill_def = system.get_pending_skill(skill_id)
    skill_def.status = decision
    skill_def.verified_by = system.id
    if decision == APPROVE:
        system.approved_skill_list.append(skill_def)
```

---

## 6. Removing / Dropping a Skill

An actor can lose a skill (e.g., injury, disuse, penalty). Removal is permanent and destructive — all progress is lost. **Only System or NPCs can initiate removal** — players cannot remove their own skills directly.

```pseudo
function remove_skill_from_actor(actor, skill_id, removed_by):
    actor_skill = actor.get_skill(skill_id)
    if actor_skill is None: raise SkillNotOwnedError

    # Record to history before removal
    save_actor_skill_history(actor, actor_skill, change_type=SKILL_REMOVED)

    # Remove skill — XP and level are lost
    actor.skills.remove(actor_skill)

    # Recalculate stats (removed skill no longer contributes)
    recalculate_stats(actor)
```

### What happens on removal

| Aspect | Outcome |
|---|---|
| **Stat contributions** | Gone — stats are recalculated without the removed skill |
| **XP invested** | Lost — not refunded or transferred |
| **Skill level** | Lost — if re-added later, starts at level 0 again |
| **Prerequisites** | If other skills depend on the removed skill as a prerequisite, those skills remain but the actor can no longer add new skills that require it |
| **Audit trail** | Removal is recorded in skill history (SCD) |

> **Example:** A player has `basic-running` at lv 50 contributing speed +7.1, stamina +7.1.
> An injury event removes the skill. The player loses 14.2 total power immediately.
> If they re-acquire `basic-running` later, they start from level 0 again.

### Removal Triggers (Future — TBD)

The removal engine will be built and tested, but the events that trigger removal are deferred to future design. Below are candidate triggers for future discussion:

| Trigger | Description | Initiator |
|---|---|---|
| **Injury event** | Player fails a physical mission critically → loses a related physical skill | System (auto, based on mission failure rules) |
| **Skill decay / inactivity** | Skill unused for X days → degrades over time, eventually removed at level 0 | System (scheduler, periodic check) |
| **Curse / penalty** | Failed a special mission with a penalty clause → lose a skill as punishment | NPC or System |
| **Sacrifice / trade-off** | Special missions that require sacrificing one skill to unlock another (voluntary, but with reward) | Player (voluntary, reward-driven) |
| **Lore / narrative event** | System-driven story event — e.g., "a plague swept the land, all actors lose basic-running" | System (event-driven) |

> **For v1:** Build the `remove_skill_from_actor` function as a System-only action.
> Trigger events will be designed when the mission penalty system or decay system is scoped.

---

## 7. Playstyle Balance

### Specialist (Master of One) vs Generalist (Beginner of All)

| | Specialist | Generalist |
|---|---|---|
| Strategy | 1 MASTER skill → lv 100 | 20+ BASIC skills → lv 10–25 |
| Total Power | ~600 (high, concentrated) | ~100–200 (lower, spread across all 6 stats) |
| XP Cost | 30X (tier multiplier) + prereq investment | 20X (many cheap skills) |
| Mission Access | Limited — only qualifies for missions matching their narrow skills | **Wide** — qualifies for many different missions |
| Stat Profile | Spike in 1–2 stats, zero in others | Balanced across all 6 stats |

> **Design philosophy:** Specialists are rewarded with higher raw power, but generalists
> have broader mission access and versatility. Both playstyles are viable because
> power alone doesn't determine success — you need the right skills to accept missions.

---

## 8. Resolved Decisions

- [x] **Stat budget by tier:** Range-based — BASIC=1–3, MEDIUM=3–9, ADVANCED=10–25, MASTER=25–60 per stat contribution. General skills at low end, specialized at high end.
- [x] **Skill progression:** All skills start from BASIC and progress upward. Within a tier, skills can branch into specializations with higher base stats but same-tier prerequisites.
- [x] **Prerequisites:** Enforced. Higher-tier skills require lower-tier skills at minimum levels.
- [x] **System submissions:** Auto-approved. Player/NPC submissions require System review.
- [x] **Playstyle balance:** Specialists dominate on power; generalists dominate on breadth/access. Both viable.
- [x] **Skill removal:** Yes — skill can be removed. All XP, level, and stat contributions are lost permanently. Re-adding starts from level 0. Removal is recorded in history (SCD).

---

## 9. Key Rules

1. **Skill level 0 = no stat contribution.** Stats only kick in at level 1+.
2. **Only System can approve skills.** Player/NPC submissions are always PENDING until reviewed.
3. **System-submitted skills are auto-approved.**
4. **Skill level cap is 100.**
5. **Base stat budget must follow tier ranges** — BASIC: 1–3, MEDIUM: 3–9, ADVANCED: 10–25, MASTER: 25–60 per stat contribution.
6. **XP cost scales by tier** (1x, 3x, 10x, 30x) to balance power-per-XP across categories.
7. **All skills start from BASIC** — higher tiers are unlocked through prerequisite chains.
8. **Same-tier prerequisites allowed** — enables horizontal specialization within a tier.

# 04 — Missions

> Primary activity for earning XP and gold. Issued by System, NPCs, or Players.

---

## 1. Mission Structure

```
Mission:
  - mission_id          (unique)
  - title               (string)
  - description         (string)
  - issued_by           (actor_id — System, NPC, or Player)
  - issuer_type         (enum: SYSTEM | NPC | PLAYER)
  - visibility          (enum: PUBLIC | PRIVATE)
  - required_skills     (list of { skill_id, min_level })
  - sub_missions        (list of Mission, optional — nested/recursive)
  - max_participants    (int, min: 1)
  - time_limit          (duration — per-participant, starts at acceptance)
  - status              (enum: OPEN | FULL | CLOSED | EXPIRED)
  - xp_reward           (XPGain object — total XP + allocation ratio, per participant)
  - gold_reward         (float, per participant)
  - downpayment         (float, optional — per participant, max 50% of gold_reward)
```

### Mission Participant (per-participant tracking)

```
MissionParticipant:
  - mission_id          (ref to Mission)
  - actor_id            (ref to Actor)
  - status              (enum: IN_PROGRESS | COMPLETED | FAILED | EXPIRED)
  - deadline            (datetime — computed at acceptance: now() + mission.time_limit)
  - downpayment_paid    (float)
  - escrow_gold         (float — issuer's per-slot reward + participant's downpayment)
  - accepted_at         (datetime)
  - completed_at        (datetime, nullable)
```

> **Key design:** The Mission itself tracks slots and visibility. Each participant gets their own
> deadline, status, and escrow. Participants are settled independently — one person failing
> does not affect another person's completion.

---

## 2. Mission Visibility

### Public Missions
- Listed on the **guild mission board** — any eligible actor can browse and accept.
- Visible to all players in the guild.

### Private Missions
- **Not listed** on the mission board.
- Issuer shares the mission directly with specific players (e.g., via invite/link).
- Only invited players can view and accept.

| Visibility | Listed on Board | Who Can See | Who Can Accept |
|---|---|---|---|
| PUBLIC | Yes | All guild members | Any eligible actor |
| PRIVATE | No | Only invited players | Only invited players |

---

## 3. Participants & Slots

### Slot Management

- Issuer sets `max_participants` at mission creation.
- Each acceptance fills one slot.
- When all slots are filled, mission status becomes `FULL` — no new participants can join.
- Each participant gets their **own deadline** starting from their acceptance time.

```pseudo
function accept_mission(actor, mission_id):
    mission = get_mission(mission_id)
    if mission.status not in [OPEN, FULL]: raise MissionNotAvailableError
    if count_participants(mission_id) >= mission.max_participants:
        raise MissionFullError
    validate_skill_requirements(actor, mission.required_skills)
    if mission.visibility == PRIVATE:
        validate_invitation(actor, mission_id)

    # Per-slot escrow: deduct issuer gold for this slot
    if mission.issuer_type == PLAYER:
        deduct_gold(get_actor(mission.issued_by), mission.gold_reward)

    # Taker downpayment
    downpayment_paid = 0
    if mission.downpayment > 0:
        deduct_gold(actor, mission.downpayment)
        downpayment_paid = mission.downpayment

    participant = MissionParticipant(
        mission_id = mission_id,
        actor_id = actor.id,
        status = IN_PROGRESS,
        deadline = now() + mission.time_limit,
        downpayment_paid = downpayment_paid,
        escrow_gold = mission.gold_reward + downpayment_paid,
        accepted_at = now()
    )

    # Update mission status if full
    if count_participants(mission_id) + 1 >= mission.max_participants:
        mission.status = FULL
```

### Per-Participant Deadline

Each participant's timer starts independently at acceptance. Early acceptors do **not** get more time than late ones — everyone gets the same `time_limit` duration.

```
Participant A accepts at 10:00, time_limit = 2h → deadline 12:00
Participant B accepts at 11:30, time_limit = 2h → deadline 13:30
```

---

## 4. Mission Issuers

### Who Can Issue Missions

| Issuer | Can Issue | Constraints |
|---|---|---|
| **System** | Any tier, any level | No restrictions |
| **NPC** | Any tier, any level | No restrictions (AI subagents) |
| **Player** | BASIC, MEDIUM, ADVANCED only | Must meet issuance requirements (see §4.1) |

### 4.1 Player-Issued Mission Requirements

To issue a mission for a skill, the player must hold a related skill **one tier above** at a minimum level. The issuer's level in that higher-tier skill also determines the **difficulty range** of missions they can create.

**Minimum Level to Issue:**

| Mission Target Skill | Issuer Must Hold | Minimum Level |
|---|---|---|
| BASIC skill | MEDIUM in same domain | lv 20+ |
| MEDIUM skill | ADVANCED in same domain | lv 20+ |
| ADVANCED skill | MASTER in same domain | lv 20+ |
| MASTER skill | — | Players cannot issue MASTER missions |

**Issuer Level Determines Mission Difficulty Cap:**

| Issuer's Higher-Tier Skill Level | Can Issue Missions Targeting Up To |
|---|---|
| Lv 20–35 | Target skill lv 1–25 |
| Lv 36–50 | Target skill lv 1–50 |
| Lv 51–75 | Target skill lv 1–75 |
| Lv 76–100 | Target skill lv 1–100 |

> **Example:** A player with `medium-science` at lv 50 can issue missions targeting
> `basic-science` up to lv 50. They'd need `medium-science` lv 51+ to target lv 75.

**Cross-domain missions:** If a mission's XP allocation spans multiple skills, the issuer must meet the issuance requirement for **each** target skill.

### 4.2 Issuer Rewards — XP (on completion only)

The issuer earns a **flat percentage** of the mission's single-completion XP, allocated to the **higher-tier skill** that qualified them to issue the mission. This percentage does **not** multiply with participant count.

| Mission Target Skill Category | Issuer XP % |
|---|---|
| BASIC | 5% |
| MEDIUM | 3% |
| ADVANCED | 2% |
| MASTER | N/A (System/NPC only) |

> **Flat rate:** Issuer earns 5%/3%/2% of a single completion's XP regardless of how many
> participants complete the mission. This prevents XP farming via high-participant easy missions.

> **Example:** Player issues a basic-science mission (500 XP, 10 slots). All 10 complete.
> Issuer gets 25 XP (5% of 500) → medium-science. NOT 250 XP (5% × 10).

---

## 5. Mission Economics — Gold & Downpayment

### 5.1 Gold Flow by Issuer Type

**System/NPC-issued missions:**
- Gold reward is created by the System (minted). No escrow needed.

**Player-issued missions:**
- Gold is escrowed **per-slot** — deducted from issuer's inventory as each participant accepts.
- Issuer is NOT charged upfront for unfilled slots.

### 5.2 Downpayment (Player-Issued Missions Only)

The issuer can optionally require a **downpayment** from each participant as a commitment deposit.

- Downpayment is **optional** — set by the issuer at mission creation.
- **Capped at 50% of the gold reward** — prevents exploitative missions.
- Deducted from the participant's inventory at acceptance and held in escrow.

### 5.3 Per-Participant Gold Settlement

Each participant is settled independently. One person's failure does not affect another's rewards.

| Outcome | Participant Receives | Issuer Receives |
|---|---|---|
| **Completed** | Gold reward + downpayment returned | Issuer XP (gold not returned) |
| **Failed / Expired** | Nothing (downpayment forfeited) | Slot gold returned + forfeited downpayment |

### 5.4 Unfilled Slots

When a mission expires or is closed by the issuer, unfilled slots cost the issuer nothing — gold was never escrowed for those slots.

### 5.5 Gold Flow Example

Mission: 10G reward, 10 max participants, 5G downpayment (50% cap)

| Event | Issuer Gold Change | Escrow Total | Notes |
|---|---|---|---|
| Mission created (0 participants) | 0 | 0 | No upfront lock-up |
| Participant 1 accepts | -10G | 15G (10 reward + 5 downpayment) | Per-slot escrow |
| Participant 2 accepts | -10G | 30G | |
| ... 8 more accept (10 total) | -100G total | 150G (100 reward + 50 downpayment) | Mission status → FULL |
| 7 complete | | 7 × (10G + 5G) out to takers | Each gets 15G |
| 3 fail | | 3 × (10G + 5G) back to issuer | Issuer gets 45G back |
| **Net result** | Issuer spent 55G, got 45G back | | Net cost: 55G for 7 completions |
| **Issuer XP** | 5% of single-completion XP | | Flat rate, not per-head |

### 5.6 Settlement Pseudocode

```pseudo
function complete_participant(actor, mission_id):
    mission = get_mission(mission_id)
    participant = get_participant(mission_id, actor.id)
    if now() > participant.deadline:
        expire_participant(mission, participant)
        raise ParticipantExpiredError
    if mission.sub_missions:
        for sub in mission.sub_missions:
            if sub.status != COMPLETED: raise SubMissionIncompleteError
    participant.status = COMPLETED
    participant.completed_at = now()

    # Participant rewards
    allocate_xp(actor, mission.xp_reward)
    add_gold(actor, mission.gold_reward)
    if participant.downpayment_paid > 0:
        add_gold(actor, participant.downpayment_paid)  # downpayment returned
    recalculate_stats(actor)

    # Issuer XP reward (player-issued only, flat rate)
    if mission.issuer_type == PLAYER:
        issuer = get_actor(mission.issued_by)
        if not issuer_already_rewarded_xp(mission):  # only once per mission
            issuer_xp_pct = get_issuer_xp_percentage(mission)
            issuer_xp = mission.xp_reward.total_xp * issuer_xp_pct
            allocate_xp(issuer, XPGain(total_xp=issuer_xp, allocation=issuer_skill_allocation))
            recalculate_stats(issuer)

function fail_participant(mission, participant):
    participant.status = FAILED
    # No XP, no gold for participant
    if mission.issuer_type == PLAYER:
        issuer = get_actor(mission.issued_by)
        add_gold(issuer, mission.gold_reward)                 # slot gold returned
        if participant.downpayment_paid > 0:
            add_gold(issuer, participant.downpayment_paid)     # forfeited downpayment

function expire_participant(mission, participant):
    participant.status = EXPIRED
    fail_participant(mission, participant)  # same settlement as failure

function check_deadline_violations():
    # Run periodically (scheduler)
    for participant in all_active_participants:
        if now() > participant.deadline and participant.status == IN_PROGRESS:
            mission = get_mission(participant.mission_id)
            expire_participant(mission, participant)
    # Close missions past recruitment period
    for mission in all_open_missions:
        if mission_recruitment_expired(mission):
            mission.status = CLOSED
```

---

## 6. Sub-Missions

Sub-missions follow the same structure as a Mission recursively. All sub-missions must be completed before the parent mission can be marked complete by a participant.

---

## 7. Open Questions

- [ ] **Repeatable missions:** Can a mission be completed multiple times by the same actor?
- [ ] **Partial credit:** If some sub-missions are complete but the parent fails/expires, does the participant keep sub-mission rewards?
- [ ] **Mission recruitment period:** Should there be a separate deadline for accepting participants (distinct from the completion time_limit)?
- [ ] **Issuer cancellation:** Can an issuer cancel/close a mission early? What happens to active participants?

---

## 8. Resolved Decisions

- [x] **Mission creators:** System, NPCs, and Players can issue missions. Players require one-tier-above skill at lv 20+.
- [x] **Visibility:** PUBLIC (listed on guild board) or PRIVATE (shared to specific players).
- [x] **Multi-participant:** Missions have `max_participants`. Each participant has independent deadline, status, and settlement.
- [x] **Per-participant deadline:** Each taker's timer starts at their acceptance time.
- [x] **Per-slot escrow:** Issuer gold deducted per acceptance, not upfront for all slots. Unfilled slots cost nothing.
- [x] **XP allocation on missions:** Defined by the mission creator, not chosen by the taker.
- [x] **Issuer XP reward:** Flat rate on completion only — BASIC: 5%, MEDIUM: 3%, ADVANCED: 2%. Does NOT multiply with participant count.
- [x] **Downpayment:** Optional, capped at 50% of gold reward per participant. Forfeited on failure, returned on completion.
- [x] **Gold escrow:** Player-issued missions escrow per-slot. System-issued missions mint gold.
- [x] **Independent settlement:** Each participant settled independently — one failure doesn't affect others.

---

## 9. Key Rules

1. **Mission failure (timeout or explicit) = zero XP, zero gold** for the participant.
2. **Sub-missions must all be completed** before parent mission can complete.
3. **Skill requirements are checked at acceptance** — actor must meet min_level for required skills.
4. **Breadth = access.** Generalist players with many skills qualify for a wider variety of missions.
5. **Player-issued missions require one-tier-above skill** at minimum lv 20 in the same domain.
6. **Downpayment capped at 50%** of gold reward — prevents exploitative missions.
7. **Issuer earns XP only on completion, flat rate** — prevents farming via high-participant or impossible missions.
8. **Player-issued gold comes from issuer's inventory** — no gold minting. Only System can mint gold.
9. **Per-slot escrow** — issuer is only charged as participants accept, not upfront for all slots.
10. **Per-participant deadline** — each taker's timer starts independently at acceptance.
11. **Mission becomes FULL** when `max_participants` reached — no new acceptances until a slot opens (failure/expiry).
12. **Unfilled slots** cost the issuer nothing — gold returned/never charged.

# 06 — Economy (Gold & Rewards)

> Full economy system — gold faucets, sinks, XP bonus sources, achievements, and streaks.

---

## 1. Gold Model

```
Item:            { item_code: "GOLD", item_type: CURRENCY }
ActorInventory:  { actor_id, item_id: <GOLD>, quantity: float }
```

> Gold is an item in the `Item` table. Each actor's gold balance is an `ActorInventory` row
> referencing the GOLD item. See 01_actors_and_models.md for full schema.

---

## 2. Gold Faucets (Sources — gold enters the system)

### 2.1 System/NPC Mission Completion (Primary)

The main gold source. System and NPC missions mint gold on completion.

| Source | Minted By | Amount | Notes |
|---|---|---|---|
| System/NPC mission completion | System | `mission.gold_reward` | Primary gold source |

> See 04_missions.md for full mission economics including player-issued missions (transferred gold, not minted).

### 2.2 Training Completion

Training now awards a small gold bonus alongside XP.

| Source | Minted By | Amount | Notes |
|---|---|---|---|
| Training completion | System | `training.gold_reward` | Small amount — training is primarily for XP |

### 2.3 Daily Login Reward

Players earn gold for logging in each day. Only awarded once per calendar day.

```
DailyLogin:
  - actor_id        (ref to Actor)
  - login_date      (date, unique per actor per day)
  - gold_awarded    (float)
  - streak_day      (int — current consecutive day count)
```

| Config Key | Value | Description |
|---|---|---|
| `daily_login_gold` | `5` | Base gold per daily login |

### 2.4 Skill Level-Up Milestones

Gold is awarded when a skill reaches specific level milestones. Amount scales by skill tier.

| Milestone | Base Gold | BASIC (1x) | MEDIUM (3x) | ADVANCED (10x) | MASTER (30x) |
|---|---|---|---|---|---|
| Lv 10 | 50G | 50G | 150G | 500G | 1,500G |
| Lv 25 | 150G | 150G | 450G | 1,500G | 4,500G |
| Lv 50 | 500G | 500G | 1,500G | 5,000G | 15,000G |
| Lv 75 | 1,000G | 1,000G | 3,000G | 10,000G | 30,000G |
| Lv 100 | 5,000G | 5,000G | 15,000G | 50,000G | 150,000G |

> Milestone gold uses the same tier multiplier as XP cost (1x/3x/10x/30x).

```pseudo
function on_level_up(actor, skill, new_level):
    milestone_rewards = GameConfig.get("milestone_rewards")
    if new_level in milestone_rewards:
        tier_mult = GameConfig.get("tier_xp_multiplier")[skill.category]
        gold = milestone_rewards[new_level] * tier_mult
        add_gold(actor, gold)
```

### 2.5 Streak Bonus (Gold)

Consecutive days of activity (completing at least one mission or training) earn bonus gold.

| Streak Length | Gold Bonus | Notes |
|---|---|---|
| 7-day streak | 50G | Weekly bonus |
| 14-day streak | 150G | Bi-weekly bonus |
| 30-day streak | 500G | Monthly bonus |
| 60-day streak | 1,500G | |
| 90-day streak | 5,000G | Quarterly bonus |

> Streak resets to 0 if a day is missed. Streak rewards are one-time per streak milestone
> (not repeated every 7 days — awarded at day 7, then next at day 14, etc.)

### 2.6 Achievement Unlocks (Gold)

One-time gold rewards for reaching specific milestones. See §5 for full achievement system.

### 2.7 Bounties

System-posted high-value targets — first player to reach a goal claims the bounty.

```
Bounty:
  - bounty_id       (unique)
  - title            (string)
  - description      (string)
  - condition        (JSONB — e.g., { "skill_id": "advanced-physics", "min_level": 30 })
  - gold_reward      (float)
  - xp_reward        (XPGain, optional)
  - max_claims       (int — how many players can claim, default: 1)
  - claimed_by       (list of actor_id)
  - status           (enum: OPEN | CLAIMED | EXPIRED)
  - expires_at       (datetime, nullable)
```

> Bounties are System-created only. They create aspirational goals with large gold rewards.
> Example: "First 3 players to reach master-neuroscience lv 10" — 10,000G each.

### 2.8 Peer Review Rewards

Small gold and XP for reviewing/validating another player's mission completion.

```
PeerReview:
  - review_id        (unique)
  - reviewer_id      (actor_id)
  - mission_id       (ref to Mission)
  - participant_id   (actor_id — the player being reviewed)
  - verdict          (enum: APPROVED | REJECTED)
  - reviewed_at      (datetime)
```

| Reward | Amount | Notes |
|---|---|---|
| Gold | Small fixed amount (e.g., 2G) | Per review completed |
| XP | Small amount → reviewer's relevant skill | Encourages domain experts to review |

> Peer review is optional — not all missions require it. Issuers or System can flag missions
> as requiring peer validation before completion is finalised.

---

## 3. XP Bonus Sources

Beyond missions and training, additional XP sources:

### 3.1 Daily Practice

Small XP for logging a skill activity each day — micro-XP allocated to the practiced skill.

```
DailyPractice:
  - actor_id         (ref to Actor)
  - skill_id         (ref to SkillDefinition)
  - practice_date    (date)
  - xp_awarded       (float)
```

| Config Key | Value | Description |
|---|---|---|
| `daily_practice_xp` | `10` | Base XP per daily practice log |

> Actor logs one practice per skill per day. Encourages daily engagement with specific skills.

### 3.2 Streak XP Multiplier

Active streaks boost all XP earned from missions and training.

| Streak Length | XP Multiplier |
|---|---|
| 3-day streak | +5% XP |
| 7-day streak | +10% XP |
| 14-day streak | +15% XP |
| 30-day streak | +20% XP |

> Applied as a bonus on top of mission/training XP. Does not apply to daily practice XP.

```pseudo
function get_streak_xp_multiplier(actor):
    streak = get_current_streak(actor)
    multipliers = GameConfig.get("streak_xp_multiplier")
    # Return highest applicable multiplier
    applicable = [mult for days, mult in multipliers if streak >= days]
    return max(applicable) if applicable else 0
```

### 3.3 Discovery Bonus

One-time XP bonus for being the first player to unlock a new skill.

| Config Key | Value | Description |
|---|---|---|
| `discovery_bonus_xp` | `500` | XP awarded to the first player who unlocks a skill (reaches lv 1) |

> Encourages exploration of new/rare skills. Only applies to the very first player globally.

### 3.4 Achievement XP

One-time XP for reaching achievement milestones. See §5.

### 3.5 Peer Review XP

Small XP for reviewing other players' mission completions. See §2.8.

---

## 4. Gold Sinks (Spending — gold leaves or circulates)

| Sink | Type | Notes |
|---|---|---|
| Player-issued mission rewards | Circulated (transferred to taker) | Gold moves between players, not destroyed |
| Forfeited downpayments | Circulated (transferred to issuer) | |
| Shop / item purchases | Destroyed (future) | Primary planned gold sink |
| Training fees | Destroyed (future) | Pay for premium trainings |
| Skill unlock fees | Destroyed (future) | Pay to unlock certain high-tier skills |

> **Economic note:** For v1, gold is mostly faucets with few sinks. Gold will accumulate.
> The shop system (future) is the main planned gold sink to balance the economy.

---

## 5. Achievement System

Achievements are one-time milestone rewards that grant gold and/or XP.

```
Achievement:
  - achievement_id    (unique)
  - title             (string)
  - description       (string)
  - condition         (JSONB — e.g., { "type": "skill_level", "skill_id": "any", "level": 50 })
  - gold_reward       (float)
  - xp_reward         (XPGain, optional)
  - is_repeatable     (bool, default: false — most are one-time)

ActorAchievement:
  - actor_id          (ref to Actor)
  - achievement_id    (ref to Achievement)
  - unlocked_at       (datetime)
```

### Example Achievements

| Achievement | Condition | Gold | XP |
|---|---|---|---|
| First Steps | Unlock your first skill (reach lv 1) | 10G | 50 |
| Dedicated Learner | Get any skill to lv 25 | 100G | 250 |
| Master of One | Get any skill to lv 100 | 10,000G | 5,000 |
| Jack of All Trades | Unlock 10 different skills | 500G | 500 |
| Renaissance Player | Have skills in all 6 stat categories | 1,000G | 1,000 |
| Mentor | Issue your first mission as a player | 200G | 200 |
| Helpful Hand | Complete 5 peer reviews | 100G | 100 |
| Mission Streak | Complete 10 missions in a row without failure | 500G | 500 |
| Wealthy | Accumulate 10,000G total | 1,000G | — |
| Explorer | Be the first to unlock a skill | 500G | 500 |

> Achievements are seeded by System and checked automatically when relevant events occur
> (level-up, mission completion, skill unlock, etc.)

---

## 6. Activity Tracking

Several reward systems (streaks, daily login, daily practice) require tracking daily activity.

```
ActivityLog:
  - log_id            (UUID)
  - actor_id          (ref to Actor)
  - activity_type     (enum: LOGIN | MISSION_COMPLETE | TRAINING_COMPLETE | PRACTICE | PEER_REVIEW)
  - activity_date     (date)
  - reference_id      (UUID, nullable — mission_id, training_id, etc.)
  - created_at        (datetime)
```

```pseudo
function check_streak(actor):
    recent_dates = get_activity_dates(actor, last_n_days=90)
    streak = count_consecutive_days_from_today(recent_dates)
    return streak

function on_daily_login(actor):
    if already_logged_today(actor): return
    log_activity(actor, LOGIN)
    add_gold(actor, GameConfig.get("daily_login_gold"))
    streak = check_streak(actor)
    check_streak_milestones(actor, streak)  # award streak bonuses if applicable
```

---

## 7. Reward Summary — All Sources

| Source | Gold | XP | Frequency |
|---|---|---|---|
| System/NPC mission completion | Yes (primary) | Yes | Per completion |
| Player-issued mission completion | Yes (transferred) | Yes | Per completion |
| Training completion | Yes (small) | Yes | Per completion |
| Daily login | Yes (5G) | No | Once per day |
| Daily practice | No | Yes (small) | Once per skill per day |
| Skill level-up milestones | Yes (scaled by tier) | No | At lv 10, 25, 50, 75, 100 |
| Streak bonus (gold) | Yes | No | At streak milestones |
| Streak multiplier (XP) | No | Yes (% boost) | Active during streak |
| Achievements | Yes | Yes (optional) | One-time |
| Bounties | Yes (large) | Yes (optional) | One-time / limited claims |
| Peer review | Yes (small) | Yes (small) | Per review |
| Discovery bonus | No | Yes (500 XP) | First player only |
| Player mission issuance (issuer XP) | No | Yes (5%/3%/2%) | On taker completion |

---

## 8. Key Rules

1. **Gold minimum is 0** — cannot go negative.
2. **Only System can mint gold** — player-issued missions transfer, not mint.
3. **Milestone rewards scale by skill tier** (1x/3x/10x/30x).
4. **Streak resets on missed day** — no retroactive streak recovery.
5. **Discovery bonus is first-player-only** — global, not per-guild.
6. **Achievements are mostly one-time** — checked on relevant events.
7. **Bounties are System-created only** — limited claims, can expire.
8. **Daily login / practice rewards are once per day** — no double-dipping.

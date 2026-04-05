# 03 — Leveling & XP System

> Governs how skills gain XP, level up, and translate into stat growth.

---

## 1. Level Multiplier — Square Root

The multiplier applied to a skill's base stat contribution is `√level`.

```pseudo
function get_multiplier(level):
    if level == 0: return 0
    multiplier_type = GameConfig.get("multiplier_type")  # "sqrt"
    if multiplier_type == "sqrt": return sqrt(level)

function compute_effective_contribution(skill_def, actor_skill):
    if actor_skill.level == 0: return {}
    multiplier = get_multiplier(actor_skill.level)
    return { stat: value * multiplier for stat, value in skill_def.base_stat_contributions }
```

> All formula parameters (`multiplier_type`, `xp_base`, `xp_scaling_factor`, `tier_xp_multiplier`)
> are read from the `GameConfig` table at runtime. See 07_system_and_infra.md §2.

### Multiplier Reference Table

| Level | Multiplier (√level) | Notes |
|---|---|---|
| 0 | 0 | No contribution |
| 1 | 1.0 | Skill unlocked, base value |
| 5 | 2.24 | |
| 10 | 3.16 | |
| 25 | 5.0 | |
| 50 | 7.07 | |
| 75 | 8.66 | |
| 100 | 10.0 | Max — 10x base value |

> **Why square root?** Provides a 10x range across 100 levels. Progression always feels
> rewarding (never flattens like logarithmic), while avoiding the explosive scaling of
> exponential multipliers. Leveling from 1→25 gives the same relative gain as 25→100,
> creating satisfying early growth with meaningful late-game push.

### Effective Contribution by Tier (per base stat point)

| Skill Tier | Base | Lv 1 | Lv 10 | Lv 25 | Lv 50 | Lv 100 |
|---|---|---|---|---|---|---|
| BASIC | 1 | 1.0 | 3.2 | 5.0 | 7.1 | 10.0 |
| MEDIUM | 3 | 3.0 | 9.5 | 15.0 | 21.2 | 30.0 |
| ADVANCED | 10 | 10.0 | 31.6 | 50.0 | 70.7 | 100.0 |
| MASTER | 30 | 30.0 | 94.9 | 150.0 | 212.1 | 300.0 |

---

## 2. XP Required per Level

XP requirement scales with level. **Tier multiplier** is applied so higher-tier skills cost proportionally more XP.

```pseudo
function xp_required_to_level(current_level, skill_category):
    BASE_XP = GameConfig.get("xp_base")                        # 100
    SCALING_FACTOR = GameConfig.get("xp_scaling_factor")        # 1.5
    TIER_MULTIPLIER = GameConfig.get("tier_xp_multiplier")      # { BASIC: 1, ... }
    return floor(BASE_XP * (SCALING_FACTOR ^ current_level) * TIER_MULTIPLIER[skill_category])
```

### XP Cost Comparison by Tier

| Level Transition | BASIC (1x) | MEDIUM (3x) | ADVANCED (10x) | MASTER (30x) |
|---|---|---|---|---|
| 0 → 1 | 100 | 300 | 1,000 | 3,000 |
| 1 → 2 | 150 | 450 | 1,500 | 4,500 |
| 5 → 6 | 759 | 2,278 | 7,594 | 22,781 |
| 10 → 11 | 5,766 | 17,298 | 57,665 | 172,995 |
| 20 → 21 | 332,525 | 997,576 | 3,325,257 | 9,975,770 |

> **Note:** With scaling factor 1.5, levels above ~30 become very expensive. This acts
> as a soft cap — combined with the √level multiplier's diminishing returns, players
> are naturally encouraged to diversify rather than grind one skill endlessly.

---

## 3. XP Allocation

When an actor gains XP from a mission/training, it is distributed to skills according to an **allocation ratio** defined by the mission/training.

```
XPGain:
  - total_xp    (float)
  - allocation   (dict)  # { skill_id: ratio } — must sum to 1.0
  # e.g. { "basic-running": 0.6, "basic-pullup": 0.4 }
```

> **Who defines allocation?** The mission or training defines which skills receive XP
> and in what ratio. This is set by the mission/training creator (System or NPC),
> not chosen by the actor.

```pseudo
function allocate_xp(actor, xp_gain):
    for skill_id, ratio in xp_gain.allocation:
        skill = actor.get_skill(skill_id)
        skill.current_xp += xp_gain.total_xp * ratio
        check_level_up(actor, skill)

function check_level_up(actor, skill):
    skill_def = get_skill_def(skill.skill_id)
    while skill.current_xp >= xp_required_to_level(skill.level, skill_def.category):
        skill.current_xp -= xp_required_to_level(skill.level, skill_def.category)
        skill.level += 1
        skill.is_unlocked = True
        recalculate_stats(actor)
        if skill.level >= 100: break
```

> **Overflow XP:** Excess XP carries over and can trigger multiple level-ups in one action.

---

## 4. Stats Recalculation

Stats are always **derived**, never stored directly as mutable values.

```pseudo
function recalculate_stats(actor):
    stats = { "strength": 0, "speed": 0, "intelligence": 0, "stamina": 0, "charm": 0, "creativity": 0 }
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

## 5. Playstyle XP Economics

### Specialist vs Generalist — XP Investment Comparison

| Player | Strategy | XP Invested | Total Power | Power/XP |
|---|---|---|---|---|
| Specialist | 1 MASTER skill (base 30×2 stats) → lv 100 | 30X + prereq cost | ~600 | ~18/X |
| Generalist | 20 BASIC skills (base 1×1.5 stats avg) → lv 25 | 20X | ~150 | ~7.5/X |
| Generalist+ | 20 BASIC → lv 50 | ~20 × 8X = 160X | ~212 | ~1.3/X |

> Specialists have better power-per-XP, but generalists unlock more content through
> broader skill coverage. The tier XP multiplier (30x for MASTER) ensures specialists
> can't reach max level cheaply.

---

## 6. Resolved Decisions

- [x] **Multiplier:** Square root (`√level`). Range: 0 at lv 0, 1.0 at lv 1, 10.0 at lv 100.
- [x] **XP scaling factor:** 1.5 (acts as soft cap at high levels — intentional).
- [x] **Tier XP multiplier:** BASIC=1x, MEDIUM=3x, ADVANCED=10x, MASTER=30x.
- [x] **XP allocation:** Defined by mission/training creator, not by the actor.
- [x] **Overflow XP:** Carries over on level-up (multi-level-up is possible).

---

## 7. Key Rules

1. **XP allocation ratios must sum to 1.0** — enforced on creation.
2. **Level 0 multiplier is 0** — no stat contribution until level 1.
3. **Skill level cap is 100.**
4. **XP cost scales by tier** — higher-tier skills require proportionally more XP per level.
5. **Multiplier = √level** — applied to base stat contributions.

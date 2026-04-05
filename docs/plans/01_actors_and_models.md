# 01 — Actors & Core Models

> Foundation layer — everything else depends on this.

---

## 1. Actors

| Actor | Count | Description |
|-------|-------|-------------|
| **Player** | Many | Human-controlled. Has stats, skills, inventory. Originates from external platforms (e.g., Discord). |
| **NPC** | Many | AI subagents derived from the main AI agent. Primary purpose is to issue missions to Players. Follows the same skill/stat rules as Players. |
| **System** | 1 | Global authority. Manages skill list, validates submissions, issues missions. Seeded as `actor_id = 00000000-0000-0000-0000-000000000000`. |


### Actor Table

```
Actor:
  - actor_id              (UUID, primary key)
  - name                  (string)
  - actor_type            (enum: PLAYER | NPC)
  - origination_id        (string — external platform user ID, e.g. Discord user ID)
  - origination_platform  (string — e.g. "discord", "slack", etc.)
  - created_at            (datetime)
  - created_by            (UUID / actor_id)
  - updated_at            (datetime, nullable)
  - updated_by            (UUID / actor_id, nullable)
  - deleted_at            (datetime, nullable — soft delete)
  - deleted_by            (UUID / actor_id, nullable)

Constraints:
  - UNIQUE(origination_id, origination_platform)  # no duplicate accounts per platform
  - Soft delete: records are never physically removed; filter by deleted_at IS NULL
```

### Actor History Table (SCD)

Stores a snapshot of the Actor row **before** every UPDATE for audit/change tracking.

```
ActorHistory:
  - history_id            (UUID, primary key)
  - actor_id              (UUID, ref to Actor)
  - name                  (string — value before change)
  - actor_type            (enum)
  - origination_id        (string)
  - origination_platform  (string)
  - changed_at            (datetime — when the change occurred)
  - changed_by            (UUID / actor_id — who made the change)
  - change_type           (enum: UPDATE | SOFT_DELETE)
```

### Item Table

Master list of all items in the system. Gold is an item, not a special column.

```
Item:
  - item_id               (UUID, primary key)
  - item_code             (string, unique — e.g. "GOLD", "POTION_HP")
  - name                  (string — e.g. "Gold", "Health Potion")
  - description           (string, nullable)
  - item_type             (enum: CURRENCY | CONSUMABLE | EQUIPMENT | MATERIAL)
  - is_stackable          (bool, default: true)
  - created_at            (datetime)
  - created_by            (UUID / actor_id)
  - updated_at            (datetime, nullable)
  - updated_by            (UUID / actor_id, nullable)
  - deleted_at            (datetime, nullable)
  - deleted_by            (UUID / actor_id, nullable)
```

> **Seed item:** Gold is seeded as `{ item_code: "GOLD", item_type: CURRENCY, is_stackable: true }`.

### Actor Inventory Table

Each row represents an actor's holding of a specific item. Gold is stored as an inventory row like any other item.

```
ActorInventory:
  - inventory_id          (UUID, primary key)
  - actor_id              (UUID, ref to Actor)
  - item_id               (UUID, ref to Item)
  - quantity              (float, min: 0, default: 0)
  - created_at            (datetime)
  - created_by            (UUID / actor_id)
  - updated_at            (datetime, nullable)
  - updated_by            (UUID / actor_id, nullable)
  - deleted_at            (datetime, nullable)
  - deleted_by            (UUID / actor_id, nullable)

Constraints:
  - UNIQUE(actor_id, item_id)  # one row per item per actor
```

> **Example:** Actor has 500 gold → `ActorInventory { actor_id: X, item_id: <GOLD_UUID>, quantity: 500 }`

### System Actor (Seed)

The System actor is seeded on first run with a fixed UUID:

```
System Actor:
  - actor_id:              00000000-0000-0000-0000-000000000000
  - name:                  "System"
  - actor_type:            SYSTEM
  - origination_id:        "system"
  - origination_platform:  "internal"
  - created_by:            00000000-0000-0000-0000-000000000000  (self)
```

> The `actor_type` enum becomes: `PLAYER | NPC | SYSTEM`. Only one SYSTEM actor can exist.
> All `created_by`, `updated_by`, `deleted_by` audit fields reference this UUID when the System performs the action.

### Actor Creation

Actors are created via a CLI function, typically called by the System (AI model):

```
create_actor(actor_type, origination_id, origination_platform, player_name)
  → creates Actor row
  → creates ActorInventory row for GOLD (quantity = 0)
```

Validation: reject if `(origination_id, origination_platform)` pair already exists (non-deleted).

### Stats

Every Player and NPC has 6 base stats, **derived** from skills (not stored on Actor).

```
Stats:
  - strength      (float, min: 0)
  - speed         (float, min: 0)
  - intelligence  (float, min: 0)
  - stamina       (float, min: 0)
  - charm         (float, min: 0)
  - creativity    (float, min: 0)

total_power = sum of all stats  # replaces "overall level"
```

---

## 2. Resolved Decisions

- **Actor identity:** UUID as primary key. External platform IDs tracked via `origination_id` + `origination_platform` (unique pair).
- **No duplicate accounts:** `UNIQUE(origination_id, origination_platform)` constraint prevents multiple accounts from the same platform user.
- **Actor creation:** CLI function `create_actor(type, origination_id, origination_platform, name)` — called by System.
- **Soft delete:** All deletes set `deleted_at` + `deleted_by`. No physical row removal.
- **Audit trail:** `ActorHistory` table captures pre-change snapshots on every UPDATE/SOFT_DELETE (SCD pattern).
- **Gold is an item:** Gold is a row in the `Item` table (type: CURRENCY). Actors hold gold via `ActorInventory` like any other item.
- **Inventory design:** `ActorInventory` is item-based — one row per (actor, item) pair. `UNIQUE(actor_id, item_id)` constraint.
- **Audit fields on all tables:** `created_at/by`, `updated_at/by`, `deleted_at/by` as standard.
- **Additional attributes:** Deferred to future `player_details` table. Keep Actor lean for now.

---

## 3. DB Conventions (applied to all tables)

These conventions apply project-wide, not just to Actor:

1. **Soft delete** — all tables use `deleted_at` / `deleted_by` instead of physical deletion.
2. **Audit columns** — all tables include `created_at`, `created_by`, `updated_at`, `updated_by`, `deleted_at`, `deleted_by`.
3. **History tables** — tables with mutable data get a corresponding `*_history` table for SCD tracking.
4. **UUID primary keys** — all tables use UUID as PK.

---

## 4. Entity Relationship Summary

```
Player / NPC (Actor)
  └── has ──────► ActorInventory[] (1:many — one row per item, including gold)
  └── has ──────► ActorSkill[] (instances of SkillDefinition)
  └── has ──────► Stats (derived from ActorSkill[], computed not stored)
  └── accepts ──► Mission[]
  └── runs ─────► Training[]
  └── submits ──► SkillDefinition (to System for approval)
  └── tracked by ► ActorHistory[] (SCD audit trail)

System (singleton)
  └── manages ──► SkillDefinition[] (approved list)
  └── issues ───► Mission[]
  └── reviews ──► SkillDefinition[] (pending queue)
```

---

## 5. Key Rules

1. **All actors (Player + NPC) follow identical skill/stat/XP rules.**
2. **Stats are always recomputed from skills** — never set directly.
3. **Total Power = sum of all 6 stats.**
4. **Gold minimum is 0** — cannot go negative.
5. **No duplicate accounts** — one actor per (origination_id, origination_platform) pair.
6. **No hard deletes** — soft delete only across the system.

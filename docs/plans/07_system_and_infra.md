# 07 — System Actor & Infrastructure

> System actor responsibilities, tech stack, persistence, scheduling, and project structure.

---

## 1. System Actor Responsibilities

| Responsibility | Description |
|---|---|
| Skill List Management | Owns the canonical approved skill list |
| Skill Approval | Reviews PENDING skills; approves or rejects |
| Mission Issuance | Can create and publish missions to any actor |
| Deadline Enforcement | Runs background checks; marks expired missions/trainings as FAILED |
| Rule Enforcement | Validates all business rules (skill requirements, level checks, etc.) |

---

## 2. Tech Stack

### Language: TypeScript (Full Stack)

TypeScript is used across the entire project — backend, frontend, mobile, and shared game logic.

**Why TypeScript:**
- One language across backend, web, and mobile — game engine logic written once, shared everywhere
- Strong type safety maps well to the complex domain model (skills, stats, multipliers, JSONB configs)
- Best ecosystem for web + mobile (Next.js, React Native)
- First-class AI SDK support (`@anthropic-ai/sdk` for the System actor)
- Aligns with existing tooling (Robin/OpenClaw runs on Node.js, discord.js)

### Stack Components

| Layer | Technology | Purpose |
|---|---|---|
| **Runtime** | Node.js | Server runtime |
| **Language** | TypeScript | Full-stack type safety |
| **Backend Framework** | NestJS (or Fastify) | REST/GraphQL API, dependency injection, modular architecture |
| **ORM** | Prisma | Database access, migrations, JSONB support with typed interfaces |
| **Database** | PostgreSQL | Primary data store — JSONB for flexible fields (stats, config, contributions) |
| **Web Frontend** | Next.js (React) | Web application |
| **Mobile** | React Native / Expo | Mobile application (future) |
| **AI Integration** | `@anthropic-ai/sdk` | Claude API for System actor intelligence |
| **Discord** | discord.js | Player interaction via Discord |
| **Real-time** | Socket.io or SSE | Live updates (level-ups, mission deadlines, stat changes) |
| **Testing** | Vitest | Unit and integration tests |
| **Shared Logic** | Monorepo package | Game engine types and logic shared across backend, web, and mobile |

### Monorepo Structure

The project uses a monorepo to share game engine types and logic across all apps.

```
inotives_gamife/
├── docs/                              # Project documentation
├── packages/
│   └── game-engine/                   # Shared game logic & types
│       ├── src/
│       │   ├── types/                 # TypeScript interfaces & enums
│       │   │   ├── actor.ts
│       │   │   ├── skill.ts
│       │   │   ├── mission.ts
│       │   │   ├── training.ts
│       │   │   ├── inventory.ts
│       │   │   └── config.ts
│       │   ├── engine/                # Pure game logic (no DB dependency)
│       │   │   ├── skill-engine.ts    # Skill add/remove, XP allocation, level-up, stat recalc
│       │   │   ├── mission-engine.ts  # Mission validation, lifecycle rules
│       │   │   ├── training-engine.ts # Training validation, task completion
│       │   │   └── economy.ts         # Gold/inventory transactions
│       │   └── index.ts
│       ├── tests/
│       └── package.json
│
├── apps/
│   ├── api/                           # Backend API
│   │   ├── src/
│   │   │   ├── modules/
│   │   │   │   ├── actor/             # Actor CRUD, creation, history
│   │   │   │   ├── skill/             # Skill management, approval queue
│   │   │   │   ├── mission/           # Mission CRUD, acceptance, completion
│   │   │   │   ├── training/          # Training CRUD, task management
│   │   │   │   ├── inventory/         # Inventory & gold management
│   │   │   │   ├── system/            # System actor logic, AI integration
│   │   │   │   └── config/            # GameConfig management
│   │   │   ├── scheduler/             # Background deadline checker (cron)
│   │   │   └── prisma/
│   │   │       ├── schema.prisma      # Database schema
│   │   │       ├── migrations/        # DB migrations
│   │   │       └── seed.ts            # Seed data (System actor, GOLD item, game config)
│   │   ├── tests/
│   │   └── package.json
│   │
│   ├── web/                           # Next.js web frontend
│   │   ├── src/
│   │   └── package.json
│   │
│   ├── discord-bot/                   # Discord bot (player interaction)
│   │   ├── src/
│   │   └── package.json
│   │
│   └── mobile/                        # React Native / Expo (future)
│       ├── src/
│       └── package.json
│
├── data/
│   ├── seed_skills.json               # Seed data for approved skills
│   ├── seed_items.json                # Seed data for items (GOLD, etc.)
│   └── seed_game_config.json          # Seed data for GameConfig table
│
├── package.json                       # Root — monorepo workspace config
├── tsconfig.json                      # Shared TS config
└── turbo.json (or nx.json)            # Monorepo task runner
```

> **Key design:** The `packages/game-engine` contains pure TypeScript logic with no database
> dependency — just types, interfaces, and computation functions. This package is imported by
> `apps/api` (for server-side enforcement), `apps/web` (for client-side display/validation),
> and `apps/mobile` (future). Write once, use everywhere.

---

## 3. Game Config Table

System-wide tuning parameters stored in a single config table. These are **not per-skill or per-actor** — they govern global game rules.

```
GameConfig:
  - config_id       (UUID, primary key)
  - config_key      (string, unique)
  - config_value    (JSONB)
  - description     (string)
  - created_at      (datetime)
  - created_by      (UUID / actor_id)
  - updated_at      (datetime, nullable)
  - updated_by      (UUID / actor_id, nullable)
```

### Seed Config Data

| config_key | config_value | description |
|---|---|---|
| **Skill & Leveling** | | |
| `multiplier_type` | `"sqrt"` | Multiplier formula applied to skill levels |
| `xp_base` | `100` | Base XP required for level 0 → 1 |
| `xp_scaling_factor` | `1.5` | XP growth rate per level |
| `tier_xp_multiplier` | `{ "BASIC": 1, "MEDIUM": 3, "ADVANCED": 10, "MASTER": 30 }` | XP cost multiplier by skill category |
| `tier_base_stat_range` | `{ "BASIC": [1, 3], "MEDIUM": [3, 9], "ADVANCED": [10, 25], "MASTER": [25, 60] }` | Base stat contribution range per tier (min/max per stat) |
| `skill_level_cap` | `100` | Maximum skill level |
| `stats_list` | `["strength", "speed", "intelligence", "stamina", "charm", "creativity"]` | All valid stat names |
| **Economy & Rewards** | | |
| `daily_login_gold` | `5` | Gold awarded per daily login |
| `daily_practice_xp` | `10` | Base XP per daily practice log |
| `discovery_bonus_xp` | `500` | XP for first player to unlock a skill |
| `milestone_gold` | `{ "10": 50, "25": 150, "50": 500, "75": 1000, "100": 5000 }` | Gold awarded at skill level milestones (multiplied by tier) |
| `streak_gold` | `{ "7": 50, "14": 150, "30": 500, "60": 1500, "90": 5000 }` | Gold awarded at streak day milestones |
| `streak_xp_multiplier` | `{ "3": 0.05, "7": 0.10, "14": 0.15, "30": 0.20 }` | XP % boost during active streaks |
| `peer_review_gold` | `2` | Gold per peer review completed |
| `peer_review_xp` | `5` | XP per peer review completed |
| `issuer_xp_percentage` | `{ "BASIC": 0.05, "MEDIUM": 0.03, "ADVANCED": 0.02 }` | Issuer XP % on mission completion |
| `downpayment_cap` | `0.5` | Max downpayment as fraction of gold reward |

> **Usage:** Engine functions read from `GameConfig` at runtime. To rebalance the game,
> update config rows — no code changes or redeployment needed.

---

## 4. Database — PostgreSQL

### Why PostgreSQL
- Native JSONB support for flexible fields (`base_stat_contributions`, `config_value`, `allocation`)
- UUID primary key support
- Robust indexing on JSONB fields
- Mature ecosystem with Prisma ORM

### DB Conventions (project-wide)

1. **Soft delete** — all tables use `deleted_at` / `deleted_by` instead of physical deletion.
2. **Audit columns** — all tables include `created_at`, `created_by`, `updated_at`, `updated_by`, `deleted_at`, `deleted_by`.
3. **History tables** — tables with mutable data get a corresponding `*_history` table for SCD tracking.
4. **UUID primary keys** — all tables use UUID as PK.

> These conventions were originally defined in 01_actors_and_models.md §3 and apply to all tables.

---

## 5. Deadline Scheduler

Background job that runs periodically to enforce time-based rules.

```pseudo
function check_deadline_violations():
    # Run periodically via cron job (e.g., every minute)
    for mission in all_active_missions:
        if now() > mission.deadline and mission.status == IN_PROGRESS:
            fail_mission(mission.assigned_to, mission.mission_id)
    for training in all_active_trainings:
        if now() > training.deadline and training.status == ACTIVE:
            training.status = EXPIRED
```

> Implementation: NestJS `@Cron()` decorator or a standalone cron worker within `apps/api/src/scheduler/`.

---

## 6. Resolved Decisions

- [x] **Language:** TypeScript (full stack) — shared game logic across backend, web, and mobile.
- [x] **Backend:** NestJS (or Fastify) + Prisma + PostgreSQL.
- [x] **Frontend:** Next.js (React) for web, React Native / Expo for mobile (future).
- [x] **Database:** PostgreSQL with JSONB. Prisma as ORM.
- [x] **Project structure:** Monorepo with shared `game-engine` package.
- [x] **AI integration:** `@anthropic-ai/sdk` for System actor.
- [x] **Discord:** discord.js for player interaction.
- [x] **Config management:** `GameConfig` table with JSONB values. Seeded from `seed_game_config.json`.
- [x] **Seed data:** Auto-loaded on first run via Prisma seed script (`prisma/seed.ts`).

---

## 7. Potential Vendors

| Vendor | URL | Purpose |
|---|---|---|
| Pixel Lab | https://www.pixellab.ai/ | AI-powered pixel art and game asset generation — potential vendor for UI design and game visuals |

---

## 8. Out of Scope (Future)

- Shop / item purchase system (gold spending)
- PvP or actor-vs-actor interactions
- NPC AI behaviour logic (automated mission issuance)
- Frontend / UI (web and mobile — structure is ready, implementation deferred)

# CLAUDE.md — inotives_gamife

## Project Overview

A TypeScript-based gamified learning platform where Players and NPCs grow by acquiring skills and completing missions/training. No traditional "overall level" — power is determined by stats derived from skills. A System actor (AI agent, UUID `00000000-0000-0000-0000-000000000000`) governs rules, skill validation, and economy.

## Tech Stack

- **Language:** TypeScript (full stack)
- **Backend:** NestJS (or Fastify) + Prisma ORM
- **Database:** PostgreSQL (JSONB for flexible fields)
- **Frontend:** Next.js (React)
- **Mobile:** React Native / Expo (future)
- **Discord:** discord.js for player interaction
- **AI:** @anthropic-ai/sdk (Claude API for System actor)
- **Real-time:** Socket.io or SSE
- **Testing:** Vitest
- **Monorepo:** Turborepo or Nx

## Project Structure

Monorepo with shared game engine:
- `packages/game-engine/` — shared types & pure game logic (no DB dependency)
- `apps/api/` — NestJS backend API
- `apps/web/` — Next.js web frontend
- `apps/discord-bot/` — Discord bot
- `apps/mobile/` — React Native (future)
- `docs/` — project documentation (prioritized topic files)
- `data/` — seed data JSON files

## Documentation

All design docs are in `docs/` folder, prioritized:
- `01_actors_and_models.md` — Actors, identity, stats, inventory, DB conventions
- `02_skills.md` — Skill definitions, tiers, prerequisites, leveling, removal
- `03_leveling_and_xp.md` — √level multiplier, XP curves, tier XP cost, stat recalc
- `04_missions.md` — Missions, player-issued missions, multi-participant, escrow, downpayment
- `05_training.md` — Training structure, tasks, lifecycle
- `06_economy.md` — Full economy: gold faucets/sinks, achievements, streaks, bounties, peer review
- `07_system_and_infra.md` — System actor, tech stack, GameConfig, DB, project structure
- `gamified_learning_system_plan.md` — Original master plan (reference only)

## Key Design Decisions

- **6 stats:** strength, speed, intelligence, stamina, charm, creativity
- **Skill tiers:** BASIC (base 1-3), MEDIUM (3-9), ADVANCED (10-25), MASTER (25-60)
- **Multiplier:** √level (range 0–10x across 100 levels)
- **XP tier cost:** 1x / 3x / 10x / 30x for BASIC / MEDIUM / ADVANCED / MASTER
- **Skills start from BASIC** — same-tier prerequisites enable horizontal specialization
- **Soft delete** on all tables, audit columns (created/updated/deleted at/by), UUID PKs
- **SCD history tables** for mutable data
- **Gold is an item** in the Item table (not a column on Actor)
- **Per-slot escrow** for player-issued missions
- **GameConfig table** (JSONB) for all tunable game parameters

## DB Conventions

All tables follow:
1. UUID primary keys
2. Soft delete (`deleted_at` / `deleted_by`)
3. Audit columns (`created_at/by`, `updated_at/by`, `deleted_at/by`)
4. History tables for SCD tracking on mutable data

## Pending Discussions

- **Infrastructure hosting:** Railway/Fly.io recommended for Phase 1 (~$14/mo), AWS for Phase 2. Discussion deferred.
- **UI/Design vendor:** Pixel Lab (https://www.pixellab.ai/) — potential vendor for pixel art and game visuals

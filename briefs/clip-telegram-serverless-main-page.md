---
type: brief
source: clipping
title: New chat (Telegram Serverless; main page)
date: 2026-10-06
cite: "[[Clippings/Telegram Serverless; main page]]"
url: https://gemini.google.com/app/f936e1b969a770e2?hl=en-GB
labels: [clippings, gold]
---
# Telegram Serverless puts bot backends in V8 isolates next to the Bot API, with SQLite and agent docs built in

**Questions**
- What is Telegram Serverless, for a CEO, a PM and an architect?
- How is a project laid out, tested and deployed?
- What are its limits?
- Who is it built for?

**Pitch:** Telegram Serverless runs JavaScript handlers, Mini App endpoints and an SQLite database for bots on Telegram's own infrastructure in V8 sandboxes, with no servers to manage and `AGENTS.md` in every project.

## Exec summary
- **CEO:** Zero infrastructure for bots and Mini Apps, co-located with Telegram's core, and scaffolded for AI coding agents so solo founders can ship.
- **PM:** Handlers for bot updates, RPC endpoints for Mini Apps, static front-end hosting in one repo; dry-run from the CLI or edit from a phone via @BotFather.
- **Architect:** Plain ES modules run on demand in V8 isolates next to the Bot API; a pre-authenticated `sdk`, an async SQLite query builder, no build step and no npm at runtime.

## Concepts
- **`tgcloud`:** the CLI and project folder for Telegram Serverless.
- **`handlers/`:** one module per Telegram update type (`message.js`, `callback_query.js`).
- **`endpoints/`:** functions a Mini App calls via `Telegram.WebApp.Serverless.call`.
- **`schema.js`:** Drizzle-style table definitions over persistent SQLite (`sdk/db`).
- **`push` vs `migrate`:** atomic code deploy vs a separate, confirmed schema migration.
- **`tgcloud run`:** executes local handlers on the platform without deploying.

## Explain it to a senior engineer
A function-as-a-service runtime scoped to one platform: V8 isolates co-located with the Bot API, each
project bound to its own SQLite. Webhooks and auth are implicit, so the handler is the whole backend.
Deploys are module-level and atomic, schema changes are a separate step, and optimistic conflict
detection rejects a push when the remote has changed. The trade-off is a narrow box: async DB only, no
foreign keys, no npm packages at runtime, no build step.

## Aha
- Telegram Serverless scaffolds every project with `AGENTS.md` and SDK docs for coding agents: the platform is designed to be built on by AI agents.
- Telegram co-locates bot code with the Bot API and its database, removing hosting for bots and Mini Apps.

## Learnings
- Telegram Serverless constraints: async DB only, no foreign keys, no npm runtime packages, no build step.
- Telegram Serverless decouples deploy (`push`) from schema migration (`migrate`), and optimistic conflict detection blocks overwriting teammates.
- Telegram Serverless layout: `handlers/` per update type, `endpoints/` for Mini App RPC, `lib/`, `schema.js` table DSL.
- `npx tgcloud run` dry-runs handlers on the platform; @BotFather manages it from a phone.
- Mini App front-ends deploy alongside the bot at `app<app_id>.tgcloud.ai` (October 2026 change).

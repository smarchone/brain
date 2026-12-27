---
type: brief
source: clipping
title: "Telegram Serverless (telegram.org)"
date: 2026-07-15
cite: "[[Clippings/Telegram Serverless - hackernews]]"
url: https://news.ycombinator.com/item?id=48918534
labels: [clippings]
---
# Hacker News likes Telegram Serverless and won't build on it without limits, prices or secrets

**Questions**
- What does Telegram Serverless do?
- What are its quotas, limits and pricing?
- How does it handle data across regions?
- What's missing compared with Cloudflare Workers?

**Pitch:** Commenters like free bot hosting beside the Bot API with SQLite included, but undocumented quotas, no pricing and no secrets store make them hesitate to build anything serious.

## Exec summary
- **CEO:** The missing business model is itself a cost: "will it stay free, once enough people invested in it?"
- **PM:** People already use Telegram as the UI for personal scripts. This removes the server they had to run.
- **Architect:** Each bot effectively runs in one home data center, so its SQLite needs no global replication.

## Concepts
- **Home data center:** the Telegram location an account is tied to from registration.
- **V8 isolate:** a light JavaScript sandbox; Cloudflare's open-source `workerd` offers the same isolation.

## Aha
- A chat app is a free UI: several commenters run personal scripts with Telegram as the only interface.
- Telegram skips the hard part of edge databases because each bot lives in one place.

## Learnings
- No secrets store, cron, TypeScript or package support, and no documented quotas.
- It was in closed beta, so there was no pricing and the toggle was missing for most users.
- Outgoing HTTP is text-only with a 32 MB response cap.
- Bots can't message people first, unlike scripts driving ordinary accounts.
- Bot chats aren't end-to-end encrypted, which some commenters treat as a reason to use Signal.
- Readers spotted the docs as AI-written, and some trusted the product less for it.

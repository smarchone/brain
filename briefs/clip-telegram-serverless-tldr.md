---
type: brief
source: clipping
title: New chat (Telegram serverless TLDR;)
date: 2026-12-07
cite: "[[Clippings/Telegram serverless TLDR;]]"
url: https://gemini.google.com/app/5268a8aa96f9bdba?hl=en-GB
labels: [clippings, gold]
---
# Telegram Serverless is Cloudflare's isolate primitive, scoped down to chat-triggered micro-apps

**Questions**
- Is Telegram Serverless something similar to Cloudflare?
- What does it trade away for running next to the Bot API?
- Which bots fit it, and which don't?

**Pitch:** Asked "is the telegram serverless something similar to cloudflare?", Gemini says yes at the runtime (V8 isolates) and no at the scope: Telegram trades a global edge, cron, secrets and npm for colocation with its Bot API and SQLite.

## Exec summary
- **CEO:** The win over hosting a bot on Cloudflare is zero-config auth and webhooks inside @BotFather; the price is single-vendor lock-in and a closed beta with no documented quotas.
- **PM:** "Chat-triggered micro-apps with zero infrastructure": LLM chat wrappers with memory, Mini App games and leaderboards, group moderation, API glue, Stars payments.
- **Architect:** V8 isolates in ~3 regional DCs pinned to the user's home DC, a bundled SQLite next to them, text-only outbound HTTP capped at 32 MB.

## Concepts
- **V8 isolate:** a lightweight JavaScript sandbox inside one process; no container or VM per request.
- **Colocation vs global edge:** code next to the Bot API and its data in a few DCs vs replicated across hundreds of PoPs.
- **`workerd`:** Cloudflare's open-source Workers runtime, which HN noted Telegram could have built on.
- **Chat-triggered micro-app:** a stateful handler that runs only when a message, button tap or Mini App action arrives.

## Explain it to a senior engineer
Same execution primitive as Cloudflare Workers, different placement and amenities. Workers spread
isolates over a global edge with KV/R2/D1, secrets, cron and npm; Telegram pins isolates to the user's
home DC beside the Bot API and a per-bot SQLite, and wires auth and webhooks for you. Because there is
no cron or background worker, everything is request-triggered: a bot can't wake itself. Text-only HTTP
under 32 MB and no npm keep it to glue code that calls out for heavy work.

## Aha
- Telegram Serverless and Cloudflare Workers share the V8 isolate primitive; Telegram trades a global edge and amenities for colocation next to its Bot API and zero-config auth.
- No cron means a Telegram bot can't wake itself: it's a reactive micro-app runtime, not a resident agent.
- Telegram Serverless's guardrails (no heavy npm, text-only HTTP capped at 32 MB) push code toward glue that delegates heavy work to external APIs.

## Learnings
- Telegram Serverless runs in ~3 regional DCs pinned to the user's home DC, not hundreds of PoPs.
- Telegram Serverless lacks secrets management, dependency management, cron and documented quotas (closed beta).
- Telegram Serverless fits personal LLM chat wrappers with SQLite memory, Mini App game backends and leaderboards, group moderation, API glue, Telegram Stars payments.
- Telegram Serverless doesn't fit scheduled digests, media pipelines or multi-secret apps; use a VPS or Workers.

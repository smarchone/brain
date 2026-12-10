---
type: topic
updated: 2026-12-10
---
# Agent Runtime

**Where should an agent live, and what should it cost?** Agents mostly wait, so the bill comes from
what each one carries while idle, not from compute.

## Idle agents shouldn't each pay for a kernel

**A process, container or VM per agent is mostly overhead.** When agents are many and mostly idle, run
many inside one host process, or drop the OS entirely, so you pay only for the work.

- **10M Codex CLIs on one server:** an empty Linux process alone pins ~70KB of kernel memory. LFI keeps guests in bounds inside one process by rewriting their assembly, at ~7% compute cost. A toy runtime fit 1.2B sandboxes in 10GB, but the real runtime (scheduling, files, network) is still unbuilt. ([[clip-running-10-million-codex-clis-on-one-server|10M Codex CLIs]])
- **Telegram Serverless:** bot backends run as plain modules in V8 isolates (the primitive Cloudflare Workers use) beside the Bot API, each with its own SQLite, instead of a container per bot. ([[clip-telegram-serverless-tldr|Telegram Serverless]])
- **No OS at all:** Qwen3-0.6B booted on a ~50KB assembly OS ran ~5–10% faster than on Ubuntu. It has no network and no filesystem. ([[clip-this-ai-operating-system-is-smaller-than-this-thumbnail-llm-asm|llm.asm]])
- **Cloudflare agents:** an agent is a Durable Object that sleeps with its own SQLite and keeps files in storage on isolates. A Linux sandbox attaches only for Python, compilers or servers, so the ~80% of turns that just read, search and edit pay for no idle container. (yours) ([[convo-2026-11-21-cloudflare-agents-sdk-and-computer-vs-sandbox|CF Agents SDK]])
- **Telegram's docs:** no servers means a narrow box: no npm packages at runtime, no build step, async database only. ([[clip-telegram-serverless-main-page|Telegram Serverless docs]])

## Every agent needs one long-lived home

**Stateless functions forget; agents can't.** Give each agent or contended record one owner that keeps
its state, handles one request at a time and sleeps when idle. Keep multi-step work in a journal that
replays after a crash.

- **Booking systems:** a Durable Object gives a contended counter or chat room one single-threaded owner. Durable execution gives a long booking saga a journal that replays after a crash. Together they restore what stateless serverless took away. ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])
- **Vercel vs Cloudflare:** Vercel checkpoints workflows, whose code replays and so must be deterministic. Cloudflare gives one Durable Object per user that hibernates: great for millions of idle users, but one hot user can't scale out. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- **pi harness:** it grew from a local process into a client/server layer with replicated sessions, because sessions had to outlive the process. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- **Four clouds:** at Google, AWS, Vercel and Cloudflare the session has replaced the request as the unit of compute. State lives in an actor (chatty agents) or a workflow log (auditable pipelines). ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])
- Against: **A hobby chat needs no home.** On Cloudflare, every cut removed a product until one stateless Worker was left; the browser holds the history. ([[convo-2026-11-13-cloudflare-hobby-agent-chat-stateless-worker-bro|Cloudflare hobby chat]])

See also: Agents must wake without a request

## Agents must wake without a request

**A runtime that only answers requests can't follow up.** No checking in, no schedules. Judge a
runtime by whether it can wake on its own, with a timer and its own state.

- **Telegram Serverless:** no cron and no background worker, so a bot only reacts to a message or tap. It fits chat micro-apps, not scheduled digests. ([[clip-telegram-serverless-tldr|Telegram Serverless]])

## Whoever builds the prompt reads it and pays

**Someone assembles the full prompt every turn.** Whoever does can read every hidden instruction and
pays for the call, so pick that place on purpose.

- **Cloudflare hobby chat:** a stateless Worker adds the hidden prompt and skills to the history the browser sends, and the owner pays from a daily free quota. So the Worker trims history and rate-limits the public endpoint. ([[convo-2026-11-13-cloudflare-hobby-agent-chat-stateless-worker-bro|Cloudflare hobby chat]])
- **Claude artifact:** the page itself builds the prompt and calls Claude. The hidden skill is readable in devtools, the viewer pays instead of the owner, and the whole conversation resends every turn under a 256 KiB cap. ([[convo-2026-11-27-skill-app-on-claude-artifacts-distilled|artifact chat app]])

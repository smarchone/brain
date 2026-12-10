---
type: topic
updated: 2026-12-10
---
# Where agents run

An agent waits far more than it computes, so the cost of hosting it is set by what each instance
carries, not by compute. These ideas are about stripping that per-instance overhead, giving each agent
a home for its state that can wake on its own, and what the platforms around agents really sell.

## Run many agents in one process instead of one machine each

Every process, container or VM carries its own kernel state, and when instances are many and mostly
idle, that overhead is the bill. The idea: isolate many guests inside one host process, or strip the
OS away entirely, so only the work itself is paid for.

- Sizing one server for 10M Codex CLIs, an empty Linux process alone pins ~70KB of kernel memory, so LFI rewrites assembly to keep guests in bounds inside one process at ~7% compute cost; a toy runtime fit 1.2B sandboxes in 10GB, but the real runtime (scheduling, files, network) is still unbuilt. ([[clip-running-10-million-codex-clis-on-one-server|10M Codex CLIs]])
- Telegram Serverless runs bot backends in V8 isolates, the primitive Cloudflare Workers use, pinned next to the Bot API with a per-bot SQLite instead of a container per bot. ([[clip-telegram-serverless-tldr|Telegram Serverless]])
- Booting Qwen3-0.6B on a ~50KB assembly OS with no Linux, 2MB huge pages and weights read in place ran ~5–10% faster than the same engine on Ubuntu, at the price of having no network or filesystem. ([[clip-this-ai-operating-system-is-smaller-than-this-thumbnail-llm-asm|llm.asm]])
- On Cloudflare, an agent is a Durable Object that sleeps with its own SQLite state and keeps its files in a DO-backed file system on isolates; a Linux sandbox attaches only for Python, compilers or servers, so the ~80% of a coding agent's turns that read, search and edit pay for no idle container. (yours) ([[convo-2026-11-21-cloudflare-agents-sdk-and-computer-vs-sandbox|CF Agents SDK]])
- Telegram's own docs describe bot backends as plain ES modules run on demand in V8 isolates beside the Bot API, each project bound to its own SQLite; the price of no servers is a narrow box: no npm packages at runtime, no build step, async database only. ([[clip-telegram-serverless-main-page|Telegram Serverless docs]])

## An always-on agent has to be able to wake itself

A runtime that only runs when a request arrives can host a bot, not an agent that follows up, checks
in or works on a schedule. The idea: judge an agent runtime by whether it can wake without a user,
with a timer and its own state.

- Telegram Serverless has no cron or background worker, so a bot only reacts to a message, tap or Mini App action; it fits chat micro-apps and glue code, not scheduled digests or anything that must act unprompted. ([[clip-telegram-serverless-tldr|Telegram Serverless]])

## Give each agent one long-lived home for its state

Stateless functions forget everything between requests, but agents and contended records need state
that outlives a request and survives a crash. The idea: route every request for one entity to a single
owner that keeps its state, serializes access and sleeps when idle, and keep multi-step work in a
journal that replays after a failure.

- Working up from movie, train and Airbnb bookings, a Durable Object gives a contended counter or chat room one single-threaded owner (a durable `this`), while durable execution gives a long saga a journal that replays after a crash (a durable program counter); together they give back what stateless serverless took away. ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])
- Comparing Vercel and Cloudflare, an agent waits far more than it computes, outlives a request and runs code you didn't write; Vercel answers with checkpointed workflows whose bodies replay and so must be deterministic, Cloudflare with one Durable Object per user that hibernates, which fits millions of mostly idle users but can't scale out one hot one. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- The minimal pi harness grew from a local process into a client/server layer with replicated, persisted sessions, because sessions had to outlive the process. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- Across Google, AWS, Vercel and Cloudflare, the session has replaced the request as the unit of compute, and agent state lives either in an actor (chatty agents) or a workflow log (auditable pipelines); both look likely to survive. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])
- Against: for a hobby chat on Cloudflare, every cut removed a product until one stateless Worker was left: the browser holds the history and no server-side home is needed. ([[convo-2026-11-13-cloudflare-hobby-agent-chat-stateless-worker-bro|Cloudflare hobby chat]])

See also: An always-on agent has to be able to wake itself

## Each platform builds its agent stack from what it already sells

Vendors present their agent offerings as new, but each is its founding abstraction reapplied to a new
workload. The idea: to predict where a platform's agent stack is strong and where it strains, look at
the abstraction it started from.

- Vercel reapplied its old idea that an annotation in your code compiles to infrastructure, now for waiting and durability instead of caching; Cloudflare found that isolates and per-entity actors, built to run a CDN better, were what agents need, and wrapped them as its Agents SDK. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- Mapping agent infrastructure, Google builds from Kubernetes, AWS from VMs and IAM, Vercel from serverless and Cloudflare from edge actors, and agent governance is IAM, API gateway and service catalog again, with a new principal: an agent acting for a user. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])

## A hosted agent sells operations, not a smarter loop

The agent loop itself is small and widely copied: call the model, run tools, repeat. What costs teams
time is everything around it: sandboxes, secrets, scheduling, persistence, hosting and evals. The idea:
judge an agent platform by which of those operations it takes off your hands.

- Comparing the pi harness with agent SDKs and managed agents, the split is who writes the loop and who runs it; pi's four tools and ~1k-token prompt barely changed, and managed agents add containers, secrets, scheduling and persistence, which is what a hosted pi would sell too. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- Docker Agent runs any agent from a YAML file and ships it through registries, solving the harness once; hosting, auth, state, logs, cost and evals stay yours, so it lowers the cost of shipping an agent, not of operating one. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

## The side that builds the prompt can read it and pays for the call

A chat app with a system prompt and skills has to assemble the full prompt somewhere on every turn. The
idea: choose that place on purpose, because whoever assembles it can read every hidden instruction and
is billed for the call, while the other side can hold just the conversation.

- For a hobby chat on Cloudflare's free tier, a stateless Worker adds the hidden prompt and skills to the history the browser sends each turn and streams Workers AI back; the owner pays from a daily neuron allowance, so the Worker trims history and rate-limits the public endpoint. ([[convo-2026-11-13-cloudflare-hobby-agent-chat-stateless-worker-bro|Cloudflare hobby chat]])
- Running a skill-based chat app as a Claude artifact, the page itself builds the prompt and calls Claude, so the hidden skill is readable in devtools, each call bills the viewer instead of the owner, and the whole conversation resends every turn under a 256 KiB cap. ([[convo-2026-11-27-skill-app-on-claude-artifacts-distilled|artifact chat app]])

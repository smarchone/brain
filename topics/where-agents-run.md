---
type: topic
updated: 2026-12-28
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
- **15M web servers:** once guests share one process, the kernel's sockets are the next cost, at ~3.3KB each even when idle. Moving TCP/IP into the app cut an idle server to ~620 bytes and fit 16M in 10GB. ([[clip-15-million-web-servers-on-one-vm-smoltcp-dpdk-af-xdp|15M web servers]])
- **OpenSwarm:** a waiting worker's process exits completely, and a daemon resumes the same session when someone mentions it. Idle workers cost nothing and keep their context. ([[clip-openswarm-vs-claude-code|OpenSwarm]])
- Against: **The leanest runtime isn't the cheapest business.** LFI would beat V8 isolates on memory, but it can't run fast JavaScript. Fewer developers means emptier servers, and utilization drives cost more than the last 10% of CPU. ([[clip-lightweight-fault-isolation|LFI vs V8]])

## Every agent needs one long-lived home

**Stateless functions forget; agents can't.** Give each agent or contended record one owner that keeps
its state, handles one request at a time and sleeps when idle. Keep multi-step work in a journal that
replays after a crash.

- **Booking systems:** a Durable Object gives a contended counter or chat room one single-threaded owner. Durable execution gives a long booking saga a journal that replays after a crash. Together they restore what stateless serverless took away. ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])
- **Vercel vs Cloudflare:** Vercel checkpoints workflows, whose code replays and so must be deterministic. Cloudflare gives one Durable Object per user that hibernates: great for millions of idle users, but one hot user can't scale out. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- **pi harness:** it grew from a local process into a client/server layer with replicated sessions, because sessions had to outlive the process. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- **Four clouds:** at Google, AWS, Vercel and Cloudflare the session has replaced the request as the unit of compute. State lives in an actor (chatty agents) or a workflow log (auditable pipelines). ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])
- Against: **A hobby chat needs no home.** On Cloudflare, every cut removed a product until one stateless Worker was left; the browser holds the history. ([[convo-2026-11-13-cloudflare-hobby-agent-chat-stateless-worker-bro|Cloudflare hobby chat]])
- **Grok Bot vs Perplexity:** a computer that stays signed in suits recurring chores; a sandbox wiped after each task suits one finished report. The lasting one is handier and riskier, since one confused bot can reach every login. ([[convo-2026-12-16-personal-ai-agents-persistence-not-judgment|personal agents]])
- **LangChain:** agents that run for minutes or hours outlive an HTTP request. That forced a move from simple API serving to a managed runtime with saved checkpoints. ([[convo-2026-12-25-langchain-evolution-free-layer-thins|LangChain evolution]])
- **Browser agents:** they need logins and page state that outlast one run. A saved profile skips sign-in; a full memory snapshot lets ten attempts start from the same step. ([[clip-modern-browser-infra|browser infrastructure]])

See also: Agents must wake without a request

## Agents must wake without a request

**A runtime that only answers requests can't follow up.** No checking in, no schedules. Judge a
runtime by whether it can wake on its own, with a timer and its own state.

- **Telegram Serverless:** no cron and no background worker, so a bot only reacts to a message or tap. It fits chat micro-apps, not scheduled digests. ([[clip-telegram-serverless-tldr|Telegram Serverless]])
- **OpenSwarm:** it sits outside the coding CLI, so it can't wake the coordinator once that agent ends its turn. The coordinator hears back only while it is blocked waiting. ([[clip-openswarm-vs-claude-code|OpenSwarm]])
- **Persistent agents:** they wake on events, on fixed schedules, or on schedules they set themselves. Booking its own next run is what turns an assistant into something proactive. ([[clip-how-to-build-persistent-agents-with-langsmith|persistent agents]])
- **neural-swarms:** agents that polled "are you done?" every 15 seconds burned 700,000 tokens in one seat. A mailbox that wakes a sleeping agent removed the waiting cost. ([[clip-you-need-to-learn-about-llm-swarm-orchestration-right-now|neural-swarms build]])

## Whoever builds the prompt reads it and pays

**Someone assembles the full prompt every turn.** Whoever does can read every hidden instruction and
pays for the call, so pick that place on purpose.

- **Cloudflare hobby chat:** a stateless Worker adds the hidden prompt and skills to the history the browser sends, and the owner pays from a daily free quota. So the Worker trims history and rate-limits the public endpoint. ([[convo-2026-11-13-cloudflare-hobby-agent-chat-stateless-worker-bro|Cloudflare hobby chat]])
- **Claude artifact:** the page itself builds the prompt and calls Claude. The hidden skill is readable in devtools, the viewer pays instead of the owner, and the whole conversation resends every turn under a 256 KiB cap. ([[convo-2026-11-27-skill-app-on-claude-artifacts-distilled|artifact chat app]])

## Long sessions pay again for their history

**An agent's own past becomes its biggest bill.** Every turn resends the history or squeezes it into a summary, so long sessions cost more than the work inside them suggests. Prefer short sessions with a written handoff.

- **Voice agents:** flat per-minute pricing is a taxi meter; token pricing is a snowball that re-bills the conversation each turn. Four 15-minute Gemini sessions cost at most ~$2.70, one 60-minute session up to $8.81. ([[convo-2026-12-27-oratory-voice-agent-sparring-partner-plus-coach|oratory agent]])
- **1,000-agent swarm:** agents spent 23% of output tokens summarizing their own context, nearly four times what they spent messaging each other. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **Tolan:** a voice companion rebuilds its context from parts each turn instead of keeping a transcript. Long transcripts degraded, and reused context was wrong as soon as the subject changed. ([[clip-tolan-voice-first-ai-companion-paula-dozsa-tolan|Tolan]])
- **Claude Code:** each call resends the whole history, so the latest log record shows how full the session is. When compacting, say what to keep, such as changed files and failing tests. ([[clip-how-to-trigger-compaction-in-claude-session-externally|external compaction]])

## Match the model to the stakes

**Most turns don't need the best model.** Send routine work to small, cheap ones and save the strongest for moments where a mistake costs something.

- **Tolan:** a cheap classifier reads each turn's emotional weight. First conversations and crises get the frontier model; moving a third of turns to a small one barely changed retention. ([[clip-tolan-voice-first-ai-companion-paula-dozsa-tolan|Tolan]])
- **Open vs closed models:** open ones already take ~70% of tokens and closed ones ~70% of spending, by the speaker's reading. Receipts and claims go cheap; open-ended work goes to the frontier. ([[clip-2027-predictions|2027 predictions]])
- **Memory extraction:** pulling names and topics out of a chat doesn't need a frontier model. The vendor estimates 30–150x fewer tokens with specialised ones. ([[clip-designing-data-layers-for-agentic-ai-patterns-for-state-memory-and-coordination-at-scale|agent data layers]])
- **Laptop models:** a 15B model with 2.5B active parameters fits on a 16GB laptop and fixed two planted bugs, though that test ran through the maker's API. It suits offline and private work, not the hardest jobs. ([[clip-agi-is-coming|small capable models]])

---
type: topic
updated: 2026-12-28
---
# System Design

**How do I keep a system simple as it grows?** Lessons from live counts, bookings, games and video
pipelines.

## Build the engine once; ship variants as data

**When each variant changes code, variants cost rebuilds and drift apart.** Build the engine once for
the hardest case, and make everything that varies data it reads.

- **Browser MOBA:** one combat↔strategy dial moves only data (time to kill, cooldowns, map size). Netcode is built once, for 10 players and the fastest combat; a dial that moved netcode would make two games. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])
- **Educational Shorts:** voice, pacing, type and visual style are locked in templates; agents only generate each episode's facts, script and visuals. Even simple 2D diagrams read as one series. ([[convo-2026-11-14-how-an-agentic-pipeline-produces-consistent-educ|educational Shorts]])
- **Docker Agent:** every agent runs on the same binary, so an agent is just a YAML file (model, instructions, tools) shipped through registries like an image. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])
- **Salesforce:** each customer's custom objects and rules are stored as metadata that one shared app reads, so a new customer needs no database change. ([[convo-2026-12-24-salesforce-customer-state-machine|Salesforce]])
- **Oratory agent:** each negotiation is one small file with a brief, a persona, a hidden limit and a concession rule. A new practice case needs no code. ([[convo-2026-12-27-oratory-voice-agent-sparring-partner-plus-coach|oratory agent]])

## Serve the live number fast; settle it later

**One number that's both live and exact is costly and fragile.** Show a cheap estimate for what people
watch live; compute the exact figure later, in batch, for anything money depends on.

- **Twitch viewer count:** heartbeats fold into small mergeable sketches, read by millions with ~1–2% error and up to a minute of lag. Creator payouts run on a separate batch job over the raw heartbeats. ([[convo-2026-08-27-twitch-viewer-count-heartbeat-aggregation|Twitch viewer count]])
- Against: **One copy can serve both.** Databricks keeps a single copy in shared storage, with separate engines for transactions and analytics. Neither slows the other, by its own account. ([[clip-ltap-real-time-analytics-on-live-operational-data|Databricks LTAP]])

## Orchestrate only what you must undo

**A central owner couples every team; pure event chains leave failures unowned.** For each step, ask:
is the whole still correct if this fails? If not, an orchestrator owns and undoes it. If so, it just
listens for events.

- **Airbnb booking:** the charge, booking row, calendar and payout fail that test and are orchestrated. Notifications, iCal and marketing just listen for events, so independent teams don't block each other. (yours) ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])

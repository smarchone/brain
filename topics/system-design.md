---
type: topic
updated: 2026-12-10
---
# Simple Systems at Scale

How do I design a system that stays simple as it grows? Lessons from everyday systems (live counts,
bookings, games, content pipelines): split the fast number from the exact one, give one owner only the
steps that must be undone, and keep the engine fixed while the data changes.

## Build the engine once; ship variants as data

When each variant changes code, every new version costs a rebuild and the variants drift apart. Build
the engine once for the hardest case, and express everything that varies (tuning, content,
configuration) as data it reads.

- Planning a lightweight browser MOBA, one combat↔strategy dial moves only data (time to kill, cooldowns, map scale) while the netcode is built once for 10 players and the fastest combat; a dial that moved netcode would make two games. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])
- An educational Shorts channel keeps one look because voice, pacing, type and visual grammar are locked in templates, and agents only generate each episode's facts, script and beat-synced visuals; even simple 2D diagrams read as a series. ([[convo-2026-11-14-how-an-agentic-pipeline-produces-consistent-educ|educational Shorts]])
- Docker Agent runs every agent with the same binary, so an agent is just a YAML file (model, instructions, tools, sub-agents) shipped through registries like an image. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

## Serve the live number fast; settle it later

One number that must be both live and exact is expensive and fragile. Serve a cheap, fuzzy estimate for
what people watch in real time, and compute the exact figure later in batch from the raw log, for
anything money depends on.

- For a live viewer count like Twitch's, clients send heartbeats that regional collectors fold into small mergeable sketches, cached once and read by millions with ~1–2% error and up to a minute of lag; creator payouts run on a separate batch job over the raw heartbeats. ([[convo-2026-08-27-twitch-viewer-count-heartbeat-aggregation|Twitch viewer count]])

## Orchestrate only what you must undo

A central owner for a multi-step process is easy to reason about but couples every team to it; pure
event chains decouple teams but leave nobody owning a failure. For each step, ask whether the whole is
still correct if it fails: if not, one orchestrator owns and undoes it; if so, it just listens for
events.

- In an Airbnb booking, the charge, booking row, calendar and payout fail that test and are orchestrated, while notifications, iCal and marketing listen for events; choreography exists so independent teams share the load without getting in each other's way. (yours) ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])

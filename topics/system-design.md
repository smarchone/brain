---
type: topic
updated: 2026-12-10
---
# System design

Lessons from everyday systems (live counts, bookings, games, content pipelines) that carry over to
anything built at scale. These ideas are about splitting fast from exact, deciding which steps need one
owner, and keeping the engine fixed while the data changes.

## Keep the fast approximate number apart from the slow exact one

One number that must be both live and exact is expensive and fragile. The idea: serve a cheap, fuzzy
estimate for what people watch in real time, and compute the exact figure later in batch from the raw
log, for anything money depends on.

- For a live viewer count like Twitch's, clients send heartbeats that regional collectors fold into small mergeable sketches, cached once and read by millions with ~1–2% error and up to a minute of lag; creator payouts run on a separate batch job over the raw heartbeats. ([[convo-2026-08-27-twitch-viewer-count-heartbeat-aggregation|Twitch viewer count]])

## Orchestrate the steps you must undo; let the rest react to events

A multi-step process with one central owner is easy to reason about but couples every team to it; pure
event chains decouple teams but leave nobody owning a failure. The idea: for each step, ask whether the
whole is still correct if that step fails; if not, one orchestrator owns it and undoes it, and if so, it
just listens for events.

- In an Airbnb booking, the charge, booking row, calendar and payout fail that test and are orchestrated, while notifications, iCal and marketing listen for events; choreography exists so independent teams share the load without getting in each other's way. (yours) ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])

## Build the engine once and vary only the data

When each variant changes code, every new version costs a rebuild and the variants drift apart. The
idea: build the engine once for the hardest case, and express everything that varies (tuning, content,
configuration) as data it reads.

- Planning a lightweight browser MOBA, one combat↔strategy dial moves only data (time to kill, cooldowns, map scale) while the netcode is built once for 10 players and the fastest combat; a dial that moved netcode would make two games. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])
- An educational Shorts channel keeps one look because voice, pacing, type and visual grammar are locked in templates, and agents only generate each episode's facts, script and beat-synced visuals; even simple 2D diagrams read as a series. ([[convo-2026-11-14-how-an-agentic-pipeline-produces-consistent-educ|educational Shorts]])
- Docker Agent runs every agent with the same binary, so an agent is just a YAML file (model, instructions, tools, sub-agents) shipped through registries like an image. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

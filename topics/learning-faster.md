---
type: topic
updated: 2026-12-10
---
# Learning faster

How to understand a new product, system or skill quickly and make it stick. These ideas are about
concrete cases over abstract summaries, practice on simulated situations, and testing your own read out
loud.

## Learn from a few concrete cases, then compress them into one table

Abstract descriptions of a product blur together and don't stick. The idea: learn from a handful of
concrete, sourced cases, including near-misses that show what it can't do, then compress them into one
short table or pitch whose every line points back to a case.

- Learning Meta's Muse Spark from six sourced cases (canonical, real-world, edge, near-miss) laid out in one table gave the version worth rereading. (yours) ([[convo-2026-10-12-meta-muse-spark-personal-ai-use-cases-learned-in|Muse Spark]])
- Learning HubSpot from seven scenarios, two of them near-misses, the CEO pitch was then built line by line from a buyer's fear and the scenario that answers it, so the cases became the pitch's evidence. ([[convo-2026-10-14-hubspot-as-a-lifecycle-system-of-record-action-l|HubSpot]])

## Practice judgment on simulated situations, not on the real thing

Skills used under stress, such as running an incident, fade without practice, and practicing on live
systems is costly and risky. The idea: train on simulated situations that react to what the learner
does, with the same tools they'd use for real, and score the behaviors that matter, not just the outcome.

- Uptime Labs found that major incidents are lost to cognitive load and miscommunication, not missing dashboards, so it runs drills on synthetic telemetry that reacts to the responder, mirrors Datadog and Grafana, adds false leads so clues can't be memorized, and scores communication. ([[convo-2026-10-12-uptimelabs-simulation-core|Uptime Labs]])

## Say your own summary out loud and have it corrected

Reading an explanation feels like understanding until you try to restate it. The idea: after each
answer, state your own one-line read and ask for it to be checked; the corrections show exactly where
your picture was wrong.

- Learning booking systems, pushing back on a first answer and stating syntheses to be checked (choreography is for decoupling teams; durable execution supplies the infra that makes simpler code possible) built the orchestration and Durable Object picture step by step. (yours) ([[convo-2026-09-09-booking-systems-orchestration-durable-objects|booking systems]])
- Working through just-in-time ontologies, restating the talk as "schema is inferred just in time from the facts, sources and decision" and having it corrected, then asking for a simulation, turned a talk into a working model. (yours) ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])
- Testing Docker Agent, a stream of theses (an SDK packaged for Docker, sub-agents talking over A2A, only for simple agents) got corrected one by one: sub-agents are an in-process hierarchy, and "simple" describes the control flow, not the capability. (yours) ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])
- Learning agent evals, stating "context is about signal and evals is about verification" and having it refined turned scattered eval concepts into one frame. (yours) ([[convo-2026-09-27-evals-mental-models|evals mental models]])

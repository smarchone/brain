---
type: index
updated: 2026-12-10
generated: brain.py render (from topics/*.md); edit the topic files, not this one
---
# Brain

What I keep learning across agents, systems, products and learning itself

## Where agents run
[[brain/topics/where-agents-run|Where agents run →]]

An agent waits far more than it computes, so the cost of hosting it is set by what each instance carries, not by compute. These ideas are about stripping that per-instance overhead, giving each agent a home for its state that can wake on its own, and what the platforms around agents really sell.

### Run many agents in one process instead of one machine each
Every process, container or VM carries its own kernel state, and when instances are many and mostly idle, that overhead is the bill. The idea: isolate many guests inside one host process, or strip the OS away entirely, so only the work itself is paid for. _(5 briefs)_

### An always-on agent has to be able to wake itself
A runtime that only runs when a request arrives can host a bot, not an agent that follows up, checks in or works on a schedule. The idea: judge an agent runtime by whether it can wake without a user, with a timer and its own state. _(1 brief)_

### Give each agent one long-lived home for its state
Stateless functions forget everything between requests, but agents and contended records need state that outlives a request and survives a crash. The idea: route every request for one entity to a single owner that keeps its state, serializes access and sleeps when idle, and keep multi-step work in a journal that replays after a failure. _(5 briefs)_

### Each platform builds its agent stack from what it already sells
Vendors present their agent offerings as new, but each is its founding abstraction reapplied to a new workload. The idea: to predict where a platform's agent stack is strong and where it strains, look at the abstraction it started from. _(2 briefs)_

### A hosted agent sells operations, not a smarter loop
The agent loop itself is small and widely copied: call the model, run tools, repeat. What costs teams time is everything around it: sandboxes, secrets, scheduling, persistence, hosting and evals. The idea: judge an agent platform by which of those operations it takes off your hands. _(2 briefs)_

### The side that builds the prompt can read it and pays for the call
A chat app with a system prompt and skills has to assemble the full prompt somewhere on every turn. The idea: choose that place on purpose, because whoever assembles it can read every hidden instruction and is billed for the call, while the other side can hold just the conversation. _(2 briefs)_

## Trusting agent output
[[brain/topics/trusting-agent-output|Trusting agent output →]]

Agents produce more than anyone can review. These ideas move trust away from the producer: plain code gathers the data, a small independent checker decides what passes, every caught failure becomes a check, and people own the definition of correct.

### Let a script collect the data; the model only makes the call
When a model both gathers the data and decides, cost and mistakes grow with every item it touches. The idea: let plain code fetch and shape the data and run the fixed steps, and hand the model only the decision, returned in a form code can act on. _(4 briefs)_

### Check agent output with something independent of the agent
An agent's own confidence, a model grader and tests written by the same agent share its blind spots. The idea: gate output on a check that is independent of whoever produced it, and small enough to trust and rerun. _(3 briefs)_

### People define what correct means; machines write and prove the code
Once code, and even proofs, are cheap to generate, the human work left is deciding what correct means. The idea: people write and validate the specification first, and machines implement and verify against it. A proof of the wrong property is still a proof, so the spec is where errors hide. _(2 briefs)_

### Turn every caught failure into a test or a written rule
A failure fixed once leaves nothing behind to stop it coming back, and invented test cases miss what real use hits. The idea: route each failure caught in production or review into a permanent check, a regression test or a written definition, so the checks grow from real failures. _(2 briefs)_

### Check each tool call against what the user actually asked
Allow-lists fail for agents because the risk sits in the arguments: a hijacked agent calls tools it is allowed to call, with the wrong intent. The idea: put a gateway in the path of every tool call that compares the call with the user's request, and record the agent as acting for that user. _(1 brief)_

## Building with agents
[[brain/topics/building-with-agents|Building with agents →]]

Agents do the work fast, but they forget between sessions and drift when left to their own output. These ideas are about keeping them on course: a goal and decisions fixed outside them, a clock on every handoff, a gate on every merge, and effort spent where better models help instead of hurt.

### Write decisions down where agents read them but can't change them
Agents forget between sessions and drift when they feed on their own output, so the same choices get re-made and contradicted. The idea: write the goal and the decisions down where every agent reads them but none can change them, and measure the work against that. _(2 briefs)_

### Give each handed-off task a deadline, and make the doer report back
Delegated work goes quiet: people rarely announce that they are blocked or idle, and the delegator can't track every open task. The idea: give each task an agreed duration and one owner, make the owner report when the clock runs out, done or blocked, and add a manager whose only job is to remove walls between dependent tasks. The same shape is offered for handing work to agents. _(4 briefs)_

### Run many agents, but keep only work that passes an automatic test
Running many agents in parallel on one codebase promises more attempts per hour, but their changes collide. The idea: give each agent its own lane, let it branch from main, and merge only a change that scores higher than main on a fixed benchmark. _(2 briefs)_

### Expect new models to make workarounds obsolete; invest in the core
Pipelines and workarounds built around a model's weaknesses turn into dead weight when the next model lands. The idea: expect that scaffolding to be thrown away every few months, and put the effort into the core that improves as models do. _(1 brief)_

## Context for agents
[[brain/topics/context-for-agents|Context for agents →]]

Every team has the same models; what differs is the context they're given. These ideas are about where that context lives, how agents find their way around it, what to tune in it, and who decides what counts as true.

### Give agents one curated data source instead of a connection to every tool
Wiring an agent straight to every tool gives it many partial views, each with its own auth and schema, and no way to join them. The idea: bring the sources into one governed layer that already holds the definitions, and give the agent a single entry point with a map of what's there. _(3 briefs)_

### Turn session logs into a few files you choose to keep
Session logs are mostly noise, and indexing them raw keeps superseded designs alive as contradictions. The idea: distill decisions, constraints and failure modes into durable files beside the work, and choose explicitly what becomes canonical. _(2 briefs)_

### With the model fixed, tune the context you give it
Most teams can't change the model, so quality has to come from somewhere else. The idea: treat prompts, skills, docs and data as context sources, and tune which ones reach the model and how well they are retrieved, with evals telling you which layer failed. _(2 briefs)_

### Define what data means for each decision, not once for all
A schema fixed ahead of time bakes in one decision's reading of the data, and agents fill every gap with their own assumptions. The idea: derive the fields and their meaning when a decision is made, from the question and the sources, then cache that definition with its evidence and reuse it for the same kind of decision. _(1 brief)_

## Product and platform bets
[[brain/topics/product-bets|Product and platform bets →]]

What companies give away, what they rent out, and what customers actually pay for. These ideas are about free as a lever, renting versus owning, and how to tell whether a product is wanted.

### Give it away free when the world depending on you is worth more
Charging for something that costs almost nothing per extra user limits how many come to depend on it. The idea: give the base layer away when wide dependence buys more than fees would (data, standards, leverage, a funnel to the paid product), and charge where that dependence lands. _(3 briefs)_

### Rent what you don't sell; own the data so you can leave
Building or self-hosting a tool you don't sell saves a subscription but costs engineer time and on-call forever. The idea: rent the running service, but keep the raw data and a thin wrapper of your own in front of it, so the vendor stays replaceable. _(2 briefs)_

### Buy a tool that acts on your records, not one that only stores them
A system that only records customers leaves people to do the chasing and the reporting by hand. The idea: what buyers want is the work done (follow-ups, assignments, nudges), so judge a tool by what it does with the records, not by how it stores them. _(2 briefs)_

### Judge a prototype by whether people come back unasked
Early prototypes collect polite praise and feature requests that say little about real pull. The idea: test the smallest version of the core experience and measure one thing: whether people return, or ask for another round, without being prompted. _(1 brief)_

## Learning faster
[[brain/topics/learning-faster|Learning faster →]]

How to understand a new product, system or skill quickly and make it stick. These ideas are about concrete cases over abstract summaries, practice on simulated situations, and testing your own read out loud.

### Learn from a few concrete cases, then compress them into one table
Abstract descriptions of a product blur together and don't stick. The idea: learn from a handful of concrete, sourced cases, including near-misses that show what it can't do, then compress them into one short table or pitch whose every line points back to a case. _(2 briefs)_

### Practice judgment on simulated situations, not on the real thing
Skills used under stress, such as running an incident, fade without practice, and practicing on live systems is costly and risky. The idea: train on simulated situations that react to what the learner does, with the same tools they'd use for real, and score the behaviors that matter, not just the outcome. _(1 brief)_

### Say your own summary out loud and have it corrected
Reading an explanation feels like understanding until you try to restate it. The idea: after each answer, state your own one-line read and ask for it to be checked; the corrections show exactly where your picture was wrong. _(4 briefs)_

## System design
[[brain/topics/system-design|System design →]]

Lessons from everyday systems (live counts, bookings, games, content pipelines) that carry over to anything built at scale. These ideas are about splitting fast from exact, deciding which steps need one owner, and keeping the engine fixed while the data changes.

### Keep the fast approximate number apart from the slow exact one
One number that must be both live and exact is expensive and fragile. The idea: serve a cheap, fuzzy estimate for what people watch in real time, and compute the exact figure later in batch from the raw log, for anything money depends on. _(1 brief)_

### Orchestrate the steps you must undo; let the rest react to events
A multi-step process with one central owner is easy to reason about but couples every team to it; pure event chains decouple teams but leave nobody owning a failure. The idea: for each step, ask whether the whole is still correct if that step fails; if not, one orchestrator owns it and undoes it, and if so, it just listens for events. _(1 brief)_

### Build the engine once and vary only the data
When each variant changes code, every new version costs a rebuild and the variants drift apart. The idea: build the engine once for the hardest case, and express everything that varies (tuning, content, configuration) as data it reads. _(3 briefs)_

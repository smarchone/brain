---
type: index
updated: 2026-12-10
generated: brain.py render (from topics/*.md); edit the topic files, not this one
---
# Brain

What I keep learning across agents, systems, products and learning itself

## Where the Agent Lives
[[brain/topics/where-agents-run|Where the Agent Lives →]]

Where should an agent live, and what should it cost? An agent waits far more than it computes, so the bill is set by what each instance carries and where its state lives, not by compute.

### Idle agents shouldn't each pay for a kernel
Every process, container or VM carries its own kernel state, and when agents are many and mostly idle, that overhead is the bill. Isolate many agents inside one host process, or strip the OS away entirely, so only the work itself is paid for. _(5 briefs)_

### Every agent needs one long-lived home
Stateless functions forget everything between requests, but agents and contended records need state that outlives a request and survives a crash. Route every request for one entity to a single owner that keeps its state, serializes access and sleeps when idle, and keep multi-step work in a journal that replays after a failure. _(5 briefs)_

### If it can't wake itself, it's a bot
A runtime that only runs when a request arrives can answer, but it can't follow up, check in or work on a schedule. Judge an agent runtime by whether it can wake without a user, with a timer and its own state. _(1 brief)_

### Whoever builds the prompt reads it and pays
A chat app with a system prompt and skills has to assemble the full prompt somewhere on every turn. Whoever assembles it can read every hidden instruction and is billed for the call, so choose that place on purpose; the other side can hold just the conversation. _(2 briefs)_

## What People Really Pay For
[[brain/topics/product-bets|What People Really Pay For →]]

What is a product really selling, and does anyone want it? Free tiers, rented services and agent platforms each look like one thing and earn from another; these posts find where the money and the dependence actually land.

### Give it away when dependence is worth more
Charging for something that costs almost nothing per extra user limits how many come to depend on it. Give the base layer away when wide dependence buys more than fees would (data, standards, leverage, a funnel), and charge where that dependence lands. _(3 briefs)_

### Platforms sell agents their oldest abstraction
Vendors present their agent offerings as new, but each is its founding abstraction reapplied to a new workload. To predict where a platform's agent stack is strong and where it strains, look at what it started from. _(2 briefs)_

### The loop is free; operations are the product
The agent loop itself is small and widely copied: call the model, run tools, repeat. What costs teams time is everything around it: sandboxes, secrets, scheduling, persistence, hosting and evals. Judge an agent platform by which of those it takes off your hands. _(2 briefs)_

### Rent the service, own the data
Building or self-hosting a tool you don't sell saves a subscription but costs engineer time and on-call forever. Rent the running service, but keep the raw data and a thin wrapper of your own in front of it, so the vendor stays replaceable. _(2 briefs)_

### Buyers pay for work done, not records kept
A system that only records customers leaves people to do the chasing and reporting by hand. What buyers want is the work done (follow-ups, assignments, nudges), so judge a tool by what it does with its records, not how it stores them. _(2 briefs)_

### Demand shows when people come back unasked
Early prototypes collect polite praise and feature requests that say little about real pull. Test the smallest version of the core experience and watch one thing: whether people return, or ask for another round, without being prompted. _(1 brief)_

## A Workforce That Forgets
[[brain/topics/building-with-agents|A Workforce That Forgets →]]

How do I get real work out of agents? They work fast but forget between sessions, drift on their own output and break silently. Keep the judgment theirs and everything else fixed: code for the steps, written decisions for the direction, a clock on every handoff.

### Scripts fetch; the model only decides
When a model both gathers the data and decides, cost and mistakes grow with every item it touches. Let plain code fetch and shape the data and run the fixed steps, and hand the model only the judgment, returned in a form code can act on. _(4 briefs)_

### Every handoff needs a deadline and a report
Delegated work goes quiet: nobody announces they are blocked or idle, and the delegator can't track every open task. Give each task a written brief, an agreed duration and one owner who reports back when the clock runs out, done or blocked. The same shape works for people and for agents. _(4 briefs)_

### Agents drift unless decisions live outside them
Agents forget between sessions and drift when they feed on their own output, so the same choices get re-made and contradicted. Write the goal and the decisions down where every agent reads them but none can change them, and measure the work against that. _(2 briefs)_

### Your scaffolding expires with the next model
Pipelines and workarounds built around a model's weaknesses turn into dead weight when the next model lands. Expect that scaffolding to be thrown away every few months, and put the effort into the core that gets stronger as models do. _(1 brief)_

## Who Checks the Agent
[[brain/topics/trusting-agent-output|Who Checks the Agent →]]

How do I know agent work is right? Agents produce more than anyone can review, so trust has to move away from the producer: an independent check decides what passes, real failures become permanent checks, and people own the definition of correct.

### Agents shouldn't grade their own work
An agent's own confidence, a model grader and tests written by the same agent share its blind spots. Gate output on a check that is independent of whoever produced it, and small enough to trust and rerun. _(3 briefs)_

### Swarms pay off only behind a numeric gate
Running many agents in parallel promises more attempts per hour, but their output collides and most of it is noise. Value appears only where a machine-checkable bar throws most of it away: each agent works in its own lane, and a change merges only if it beats main on a fixed benchmark. _(2 briefs)_

### Code is cheap; defining correct is the job
Once code, and even proofs, are cheap to generate, the work left for people is deciding what correct means. People write and validate the specification, and machines implement and verify against it. A proof of the wrong property is still a proof, so the spec is where errors hide. _(2 briefs)_

### Every caught failure should become a test
A failure fixed once leaves nothing behind to stop it coming back, and invented test cases miss what real use hits. Route each failure caught in production or review into a permanent check, a regression test or a written definition, so the checks grow from real failures. _(2 briefs)_

### Tool calls must match what the user asked
Allow-lists fail for agents because the risk sits in the arguments: a hijacked agent calls tools it is allowed to call, with the wrong intent. Put a gateway in the path of every tool call that compares the call with the user's request, and record the agent as acting for that user. _(1 brief)_

## What the Agent Knows
[[brain/topics/context-for-agents|What the Agent Knows →]]

What should an agent know, and who decides it's true? Every team has the same models; what differs is the context. These posts are about where that context lives, what gets promoted into it, and who defines what the data means.

### One curated source beats a connector per tool
Wiring an agent straight to every tool gives it many partial views, each with its own auth and schema, and no way to join them. Bring the sources into one governed layer that already holds the definitions, and give the agent a single entry point with a map of what's there. _(3 briefs)_

### With the model fixed, context is the lever
Most teams can't change the model, so quality has to come from somewhere else. Treat prompts, skills, docs and data as context sources, tune which ones reach the model and how well they're retrieved, and let evals tell you which layer failed. _(2 briefs)_

### Session logs are noise until you promote them
Raw session logs are mostly noise, and indexing them keeps superseded designs alive as contradictions. Distill decisions, constraints and failure modes into a few durable files beside the work, and make promotion into them an explicit step, so one session's mistake doesn't become everyone's belief. _(2 briefs)_

### Data means what the decision needs
A schema fixed ahead of time bakes in one decision's reading of the data, and agents fill every gap with their own assumptions. Derive the fields and their meaning when a decision is made, from the question and the sources, then cache that definition with its evidence for the next decision of the same kind. _(1 brief)_

## Learning Out Loud
[[brain/topics/learning-faster|Learning Out Loud →]]

How do I understand something new quickly and make it stick? Concrete cases over abstract summaries, practice on simulated situations, and saying my own read out loud to have it corrected.

### Restate it yourself, then get corrected
Reading an explanation feels like understanding until you try to restate it. After each answer, state your own one-line read and ask for it to be checked; the corrections show exactly where your picture was wrong. _(4 briefs)_

### A few concrete cases beat an abstract summary
Abstract descriptions of a product blur together and don't stick. Learn from a handful of concrete, sourced cases, including near-misses that show what it can't do, then compress them into one short table or pitch whose every line points back to a case. _(2 briefs)_

### Practice judgment on simulations, not production
Skills used under stress, such as running an incident, fade without practice, and practicing on live systems is costly and risky. Train on simulated situations that react to what the learner does, with the same tools they'd use for real, and score the behaviors that matter, not just the outcome. _(1 brief)_

## Simple Systems at Scale
[[brain/topics/system-design|Simple Systems at Scale →]]

How do I design a system that stays simple as it grows? Lessons from everyday systems (live counts, bookings, games, content pipelines): split the fast number from the exact one, give one owner only the steps that must be undone, and keep the engine fixed while the data changes.

### Build the engine once; ship variants as data
When each variant changes code, every new version costs a rebuild and the variants drift apart. Build the engine once for the hardest case, and express everything that varies (tuning, content, configuration) as data it reads. _(3 briefs)_

### Serve the live number fast; settle it later
One number that must be both live and exact is expensive and fragile. Serve a cheap, fuzzy estimate for what people watch in real time, and compute the exact figure later in batch from the raw log, for anything money depends on. _(1 brief)_

### Orchestrate only what you must undo
A central owner for a multi-step process is easy to reason about but couples every team to it; pure event chains decouple teams but leave nobody owning a failure. For each step, ask whether the whole is still correct if it fails: if not, one orchestrator owns and undoes it; if so, it just listens for events. _(1 brief)_

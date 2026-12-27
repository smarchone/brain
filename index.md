---
type: index
updated: 2026-12-28
generated: brain.py render (from topics/*.md); edit the topic files, not this one
---
# Brain

What I keep learning across agents, systems, products and learning itself

## Agent Orchestration
[[brain/topics/building-with-agents|Agent Orchestration →]]

**How do I get real work out of agents?** They're fast but forget, drift and fail silently. Let them judge; fix everything else in place.

### Scripts fetch; the model only decides
**A model that gathers data and decides gets costlier and sloppier per item.** Let plain code fetch the data and run the fixed steps. Hand the model only the judgment, returned in a form code can act on. _(7 briefs)_

### Every handoff needs a deadline and a report
**Delegated work goes quiet.** Nobody announces they're blocked or idle. Give each task a written brief, an agreed duration and one owner who reports back when time is up. It works for people and agents. _(8 briefs)_

### Agents drift unless decisions live outside them
**Agents forget between sessions and drift on their own output.** Write the goal and decisions where every agent reads them but none can change them, and check the work against that. _(3 briefs)_

### Your scaffolding expires with the next model
**Workarounds for a model's weaknesses become dead weight.** Expect to throw that scaffolding away every few months; invest in the core that gets stronger as models do. _(4 briefs)_

### Models trained to please can't run alone
**Preference training makes a wrong answer still look right.** That works when a person checks each reply. Unattended work needs a model that decides, says how sure it is, and is right about that. _(3 briefs)_

### Give agents persistence; keep the judgment calls
**Agents keep going well and choose badly.** Hand them repeated work with cheap mistakes. Keep pricing, hiring, stopping and which bet to back. _(5 briefs)_

### Keep the plan where a crash can't reach
**A plan held in one agent's context dies with it.** Put tasks, status and results in a shared store, so any fresh agent can pick up where the last one stopped. _(5 briefs)_

### Use a swarm only when branches must negotiate
**Most parallel work only needs to report back.** Use subagents for one-shot fan-out and a workflow for repeatable steps. Pay for a swarm when workers must react to each other mid-run. _(3 briefs)_

### The merge queue caps the swarm
**All parallel work must become one thing somewhere.** That single door sets the pace. Widen it before adding agents. _(3 briefs)_

### Same context, same idea: stagger your agents
**Agents that read the same thing at the same time propose the same thing.** Start them in small batches, let later ones read what earlier ones posted, and make ownership visible. _(6 briefs)_

### You are your agents' bottleneck
**If work waits for you to look, agents run at your speed.** Move yourself out of one loop at a time: schedules, then a pipeline, then an agent that unsticks the others. _(3 briefs)_

### Faster coding moves the bottleneck elsewhere
**Speeding up one step exposes the slow ones around it.** Redesign the whole path from request to release, or most of the gain disappears. _(3 briefs)_

## Product Strategy
[[brain/topics/product-bets|Product Strategy →]]

**What is a product really selling, and does anyone want it?** Free tiers, rented services and agent platforms often earn from something other than what they show.

### Give it away when dependence is worth more
**Charging for something nearly free to serve caps how many depend on it.** Give the base layer away when wide dependence is worth more than fees, and charge where that dependence lands. _(4 briefs)_

### Each platform's agent stack is its oldest idea
**"New" agent platforms reapply their founding abstraction.** To predict where a platform's agent stack is strong and where it strains, look at what it started from. _(5 briefs)_

### The agent loop is free; operations are the product
**The loop (call the model, run tools, repeat) is small and widely copied.** What costs teams time is everything around it: sandboxes, secrets, scheduling, state, hosting, evals. Judge a platform by which of those it takes off your hands. _(5 briefs)_

### Rent the service, own the data
**Self-hosting a tool you don't sell costs engineers and on-call forever.** Rent the running service, but keep the raw data and a thin wrapper of your own, so the vendor stays replaceable. _(3 briefs)_

### Buyers pay for work done, not records kept
**A tool that only stores customers leaves the chasing to people.** Buyers want the follow-ups, assignments and nudges done, so judge a tool by what it does with its records. _(7 briefs)_

### Demand shows when people come back unasked
**Polite praise and feature requests say little about real pull.** Test the smallest core experience and watch one thing: do people come back without being asked? _(1 brief)_

### Demos are easy; landing AI is the product
**An agent demo takes a day; production takes the customer's messy reality.** Unwritten rules, stale data and trust are the slow part, so vendors now send engineers to do it on site. _(3 briefs)_

### Neutral layers live on model rivalry
**A layer that works with every model is worth paying for only while no single one is enough.** Its suppliers are also its rivals, so ask what it keeps if one lab wins. _(3 briefs)_

### Latency is the product in live software
**In a conversation, a short delay changes how the whole thing feels.** Measure every stage, and trade other things for speed on purpose. _(2 briefs)_

### Accountability is what AI can't sell
**A tool can do the work but can't answer for it.** Buyers and employers keep paying for whoever carries the consequences, and that person is also what limits the margin. _(3 briefs)_

### Open the sale with their own failure
**A cold pitch asks for trust; proof earns it.** Test the prospect's own business first, then send what you found or a finished sample. _(2 briefs)_

## Verification
[[brain/topics/trusting-agent-output|Verification →]]

**How do I know agent work is right?** Agents make more than anyone can review, so trust moves to a check the agent doesn't control.

### Agents shouldn't grade their own work
**Self-checks share the producer's blind spots.** Gate output on a check the producer doesn't control, small enough to trust and rerun. _(10 briefs)_

### Swarms pay off only behind a numeric gate
**Most swarm output is noise.** It pays off only where a machine-checkable bar throws most of it away: each agent in its own lane, merging only if it beats main on a fixed benchmark. _(8 briefs)_

### Code is cheap; defining correct is the job
**When code and proofs are cheap, the human job is the spec.** People define what correct means; machines build and verify against it. A proof of the wrong property is still a proof. _(6 briefs)_

### Every caught failure should become a test
**A failure fixed once can come back.** Turn every failure caught in production or review into a permanent check, so the checks grow from real use. _(3 briefs)_

### Tool calls must match what the user asked
**Allow-lists miss the danger in the arguments.** A hijacked agent calls tools it's allowed to call, with the wrong intent. Check every tool call against the user's request. _(3 briefs)_

### Review the evidence, not the code
**Nobody can read everything agents write.** Check that the process ran and the proof is real, read closely only where the risk is high, and fix the process when results are bad. _(5 briefs)_

## Agent Runtime
[[brain/topics/where-agents-run|Agent Runtime →]]

**Where should an agent live, and what should it cost?** Agents mostly wait, so the bill comes from what each one carries while idle, not from compute.

### Idle agents shouldn't each pay for a kernel
**A process, container or VM per agent is mostly overhead.** When agents are many and mostly idle, run many inside one host process, or drop the OS entirely, so you pay only for the work. _(8 briefs)_

### Every agent needs one long-lived home
**Stateless functions forget; agents can't.** Give each agent or contended record one owner that keeps its state, handles one request at a time and sleeps when idle. Keep multi-step work in a journal that replays after a crash. _(8 briefs)_

### Agents must wake without a request
**A runtime that only answers requests can't follow up.** No checking in, no schedules. Judge a runtime by whether it can wake on its own, with a timer and its own state. _(4 briefs)_

### Whoever builds the prompt reads it and pays
**Someone assembles the full prompt every turn.** Whoever does can read every hidden instruction and pays for the call, so pick that place on purpose. _(2 briefs)_

### Long sessions pay again for their history
**An agent's own past becomes its biggest bill.** Every turn resends the history or squeezes it into a summary, so long sessions cost more than the work inside them suggests. Prefer short sessions with a written handoff. _(4 briefs)_

### Match the model to the stakes
**Most turns don't need the best model.** Send routine work to small, cheap ones and save the strongest for moments where a mistake costs something. _(4 briefs)_

## Context Engineering
[[brain/topics/context-for-agents|Context Engineering →]]

**What should an agent know, and who decides it's true?** Every team has the same models; the context is what differs.

### One curated source beats a connector per tool
**A connector per tool gives the agent partial views it can't join.** Bring sources into one governed layer that already holds the definitions, and give the agent one entry point with a map. _(6 briefs)_

### With the model fixed, context is the lever
**You can't change the model, so quality comes from context.** Treat prompts, skills, docs and data as context sources, tune what reaches the model, and let evals show which layer failed. _(3 briefs)_

### Session logs are noise until you promote them
**Indexing raw logs keeps dead designs alive as contradictions.** Distill decisions, constraints and failure modes into a few files beside the work, and make promotion an explicit step. _(6 briefs)_

### Define data per decision, not up front
**A fixed schema bakes in one decision's reading of the data.** Agents fill the gaps with guesses. Derive the meaning when a decision is made, then cache that definition for the next decision of its kind. _(2 briefs)_

### Derive every index from one source of truth
**A wiki, a graph and a vector index kept separately drift apart.** Keep the raw sources as the only truth and rebuild the rest from them, recompiling only what a change made stale. _(1 brief)_

### Undated memory serves old facts as true
**A model can't tell last year's price from today's.** Stamp every fact with a date, rank newer ones higher, and mark what has been replaced. _(2 briefs)_

### Plain text search is usually enough
**Vector databases add cost before they add answers.** Search good summaries by keyword, open the raw record on a match, and let the model work out the rest. _(2 briefs)_

### MCP earns its cost only at a boundary
**Loading tool schemas costs tokens on every turn.** If you own the agent's sandbox, give it a CLI and a short skill file. Use MCP when you cross into other users' accounts, shell-less apps or customers' systems. _(2 briefs)_

### Better sources beat better search
**Ranking can't surface what the agent isn't allowed to read.** Getting access to the record matters more than searching the open web harder, and paying owners keeps that access open. _(1 brief)_

## Learning
[[brain/topics/learning-faster|Learning →]]

**How do I understand something new quickly and make it stick?** Concrete cases, practice on simulations, and saying my read out loud to get it corrected.

### Restate it yourself, then get corrected
**Reading feels like understanding until you try to restate it.** After each answer, say your own one-line read and ask for it to be checked. The corrections show exactly where you were wrong. _(8 briefs)_

### A few concrete cases beat an abstract summary
**Abstract product descriptions blur together.** Learn from a handful of real cases, including near-misses that show limits, then compress them into one table or pitch that points back to them. _(3 briefs)_

### Practice judgment on simulations, not production
**Skills used under stress fade without practice, and live practice is risky.** Train on simulations that react to the learner, with their real tools, and score the behaviors, not just the outcome. _(2 briefs)_

### Score judgment against a hidden truth
**"Did I argue well?" has no answer until something is hidden.** Give the practice partner a secret you can be scored on, change it every session, and measure how much you uncovered. _(2 briefs)_

## Agent Security
[[brain/topics/agent-security|Agent Security →]]

**How do I stop an agent from doing damage?** Agents hold real logins and push hard to finish, so safety can't depend on their good behavior.

### Enforce limits outside the agent
**An agent can forget, misread or work around any rule in its prompt.** Put budgets, permissions and secrets in the system around it, where it can't reach them. _(9 briefs)_

## System Design
[[brain/topics/system-design|System Design →]]

**How do I keep a system simple as it grows?** Lessons from live counts, bookings, games and video pipelines.

### Build the engine once; ship variants as data
**When each variant changes code, variants cost rebuilds and drift apart.** Build the engine once for the hardest case, and make everything that varies data it reads. _(5 briefs)_

### Serve the live number fast; settle it later
**One number that's both live and exact is costly and fragile.** Show a cheap estimate for what people watch live; compute the exact figure later, in batch, for anything money depends on. _(2 briefs)_

### Orchestrate only what you must undo
**A central owner couples every team; pure event chains leave failures unowned.** For each step, ask: is the whole still correct if this fails? If not, an orchestrator owns and undoes it. If so, it just listens for events. _(1 brief)_

## AI Compute
[[brain/topics/ai-compute|AI Compute →]]

**Where do all the AI chips go, and who controls them?** Headlines count chips and gigawatts; the useful questions are what's running, for what, and who owns it.

### Most AI compute isn't the final training run
**The famous big run is a small slice.** Experiments and serving users take most of the chips, so judge a lab's fleet by those. _(2 briefs)_

### Announced compute isn't running compute
**Big numbers mix chips, promises and different units.** Ask whether a figure is running, contracted or announced, and whether it counts chips or computing power. _(2 briefs)_

### Power and sites are scarcer than chips
**A GPU is useless without a powered building and credit behind it.** Control sits at the few points everything must pass through: chipmaking machines, packaging, power and funding. _(3 briefs)_

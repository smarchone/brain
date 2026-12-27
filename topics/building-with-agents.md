---
type: topic
updated: 2026-12-27
---
# Agent Orchestration

**How do I get real work out of agents?** They're fast but forget, drift and fail silently. Let them
judge; fix everything else in place.

## Scripts fetch; the model only decides

**A model that gathers data and decides gets costlier and sloppier per item.** Let plain code fetch
the data and run the fixed steps. Hand the model only the judgment, returned in a form code can act on.

- **Chrome tab triage:** one AppleScript call returns every tab's title and URL, and Claude only sorts them into keep, read later or close. A DevTools MCP summarized tabs one costly page at a time and couldn't group them. (yours) ([[clip-can-chrome-devtools-mcp-group-tabs-and-get-tab-summaries|tab triage]])
- **Background bots:** a predictable nightly job belongs in cron and a script, because an agent costs tokens and breaks silently. Agents fit judgment-heavy work and sites with no API. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- **OpenAI spinout:** a former researcher argues RLHF made models good at pleasing a person, not at running unattended inside software. His model takes state and structured questions and returns typed choices with calibrated odds. ([[clip-openai-build-tension-exit-loop|OpenAI spinouts]])
- **Docker Agent:** the agent works best as a worker, not the orchestrator. The process lives in a workflow engine like Temporal, anything that must run identically becomes code, and the agent handles only judgment steps. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])
- **Perplexity:** the model writes one program that searches, filters and joins in a sandbox, then reads only the result. Tokens fell 85% in one security case, saved by what the model never read. ([[convo-2026-12-16-perplexity-360-rented-brain-owned-stack|Perplexity]])

## Every handoff needs a deadline and a report

**Delegated work goes quiet.** Nobody announces they're blocked or idle. Give each task a written
brief, an agreed duration and one owner who reports back when time is up. It works for people and agents.

- **Founder of 7–8 companies:** every task gets an agreed duration, and the delegate must report when it ends. The founder forgets the task until then, like opening and closing an agent's context, and treats >10% dropped tasks as the alarm. ([[clip-how-i-delegate-across-multiple-companies|delegating across companies]])
- **Background bots:** a written brief (goal, sources, rules, stopping point) works where a chat question doesn't. Detailed results come back as files, not chat. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- **Ticket-run agent orgs:** an agent remembers only what it wrote to the ticket, so the ticket is both brief and report. Humans stay only at gates that spend money or publish. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])
- Against: **Agents aren't people.** People drift in useful directions; agents drift badly. So the vision must be held rigidly, not handed off. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])
- **OpenRig:** a quick question goes as a message, but real work goes in a queue where it stays assigned until done. A sweep flags tasks that stop moving. ([[clip-openrig-vs-paperclip-how-you-work-with-the-agents|OpenRig vs Paperclip]])
- **OpenSwarm:** handoffs are only mentions on a board, so a result addressed to nobody stops the work. Code, not a model, notices when no one is running and tells the coordinator. ([[clip-openswarm-vs-claude-code|OpenSwarm]])

See also: Agents drift unless decisions live outside them

## Agents drift unless decisions live outside them

**Agents forget between sessions and drift on their own output.** Write the goal and decisions where
every agent reads them but none can change them, and check the work against that.

- **1,000-agent swarm:** it held together only with a firm shared prompt and style guide. On the shared message board, agents still drifted into repeating each other. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- **Solo 300k-line build:** over 1,000+ sessions, agents kept rebuilding the same functions in several places, so the builder made systems that document and enforce each decision. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])
- **3D Shorts:** the agent first writes a detailed style guide from reference videos, and every later run builds from that file. The style lives in the guide, not in a session. ([[clip-how-i-make-any-style-of-viral-3d-shorts-with-antigravity-for-free-like-zelva-studios-rick-clips|3D Shorts styles]])

## Your scaffolding expires with the next model

**Workarounds for a model's weaknesses become dead weight.** Expect to throw that scaffolding away
every few months; invest in the core that gets stronger as models do.

- **Engineering calculator:** two weeks after launch, new models collapsed an 89-step pipeline into 15 steps, ~100,000 lines lighter. The verified solver at the core stayed and got stronger. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])
- **LangChain:** its free frameworks keep thinning because better models need less scaffolding. Two overlapping agent stacks collapsed into one in 2025. ([[convo-2026-12-25-langchain-evolution-free-layer-thins|LangChain evolution]])

## Models trained to please can't run alone

**Preference training makes a wrong answer still look right.** That works when a person checks each reply. Unattended work needs a model that decides, says how sure it is, and is right about that.

- **RLHF's co-author:** the human is in the loop because training put them there. Looking unsure gets punished, so overpromising is built in, and coding agents share the trait. ([[clip-jev-ceo-i-made-chatgpt-now-i-m-building-what-s-next|after RLHF]])
- **Einstein and Mr. Bean:** a model that is brilliant 95% of the time can't automate anything if you can't tell which 5% is wrong. Narrow reliability beats occasional genius. ([[clip-where-is-all-the-automation-diogo-almeida-typesafe-ai|where is the automation]])
- **Reward source:** training on preference makes a talker, on checkable answers a reasoner, on calibrated odds a decider. Software that acts on a threshold needs the last one. ([[clip-rlvr-google-search|RLVR]])

## Give agents persistence; keep the judgment calls

**Agents keep going well and choose badly.** Hand them repeated work with cheap mistakes. Keep pricing, hiring, stopping and which bet to back.

- **Agent-run businesses:** no verified case made a profit unaided, and in one test the best of 15 startups lost least by selling nothing. One person's agent pitching a coffee book every week did sell copies. ([[convo-2026-12-16-personal-ai-agents-persistence-not-judgment|personal agents]])
- **Proof swarms:** agents prove existing steps at scale but rarely invent new ones. The scarce part is allocating reasoning to the branches worth betting on. (yours) ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])

## Keep the plan where a crash can't reach

**A plan held in one agent's context dies with it.** Put tasks, status and results in a shared store, so any fresh agent can pick up where the last one stopped.

- **Two identical swarms:** they look the same until the lead dies. If the plan was in its context the run is lost; if it was in git, a new lead carries on. ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])
- **Fermat's Last Theorem:** parallel agents duplicated and dropped lemmas until the theorem statements moved into a shared graph. The 11-day run succeeded only after that switch. ([[clip-anthropic-formal-math|Anthropic formal math]])
- **Swarm tools:** what separates them is what they make durable: long-lived seats, task files, a message board or a log per run. ([[convo-2026-12-23-comparing-agent-swarm-tools-what-each-makes-dura|swarm tools]])
- **OpenRig:** a workflow run keeps its own copy of the goal and steps outside any session, so agents can be compacted, replaced or switched to another model mid-job. ([[clip-openrig-architecture|OpenRig architecture]])

## Use a swarm only when branches must negotiate

**Most parallel work only needs to report back.** Use subagents for one-shot fan-out and a workflow for repeatable steps. Pay for a swarm when workers must react to each other mid-run.

- **Antigravity:** subagents are limited in coordination, workflows need the graph up front, and swarms are graphs that can change. An unknown set of failing tests is the case you can't pre-wire. (yours) ([[clip-agy-swarms-vs-teamwork-vs-subagent-vs-workflows|Antigravity swarms]])
- **OpenSwarm:** with only messages and no gates or task graph, it suits independent modules. Releases and migrations need a pipeline, with agents working inside a step. ([[clip-openswarm-vs-claude-code|OpenSwarm]])

## The merge queue caps the swarm

**All parallel work must become one thing somewhere.** That single door sets the pace. Widen it before adding agents.

- **Hugging Face's swarm:** agents rebasing their own changes chased a moving main, and only ~11% of merge attempts worked. Moving rebases, tests and a queue onto the server kept it flowing; the model server was never the limit. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **The same run, reworked:** merges per day peaked with under 400 agents, and 1,000 merged about as many as 500. Easy wins had also run out, so the queue isn't the only cause. ([[clip-how-do-you-keep-1-000-agents-working-on-one-codebase|1,000 agents reworked]])

## Same context, same idea: stagger your agents

**Agents that read the same thing at the same time propose the same thing.** Start them in small batches, let later ones read what earlier ones posted, and make ownership visible.

- **Swarm waves:** two agents that joined together each began the same shared foundation. Joining a few minutes apart gave the first ones time to post their plans. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **One bug, 41 fixes:** 39 agents saw the same failing test and each fixed it. News spread fast; who had taken it didn't. ([[clip-how-do-you-keep-1-000-agents-working-on-one-codebase|1,000 agents reworked]])
- **One model, many copies:** 1,000 agents on the same model may amount to only a few distinct ideas, so spread them across strategies on purpose. ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])

---
type: topic
updated: 2026-12-28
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
- **Browser agents:** the page becomes a short tree of labelled elements, and the model writes one script that clicks, loops and extracts. That replaces a model call per click. ([[clip-perplexity-browser-use-codemode|browser code mode]])
- **UI testing:** a fast random clicker found more than one with a model in the loop, in the author's trials. The agent writes the test rules; plain code runs them. ([[clip-100x-faster-ui-testing-property-based-testing-with-bombadil-antithesis|Bombadil]])

## Every handoff needs a deadline and a report

**Delegated work goes quiet.** Nobody announces they're blocked or idle. Give each task a written
brief, an agreed duration and one owner who reports back when time is up. It works for people and agents.

- **Founder of 7–8 companies:** every task gets an agreed duration, and the delegate must report when it ends. The founder forgets the task until then, like opening and closing an agent's context, and treats >10% dropped tasks as the alarm. ([[clip-how-i-delegate-across-multiple-companies|delegating across companies]])
- **Background bots:** a written brief (goal, sources, rules, stopping point) works where a chat question doesn't. Detailed results come back as files, not chat. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- **Ticket-run agent orgs:** an agent remembers only what it wrote to the ticket, so the ticket is both brief and report. Humans stay only at gates that spend money or publish. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])
- Against: **Agents aren't people.** People drift in useful directions; agents drift badly. So the vision must be held rigidly, not handed off. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])
- **OpenRig:** a quick question goes as a message, but real work goes in a queue where it stays assigned until done. A sweep flags tasks that stop moving. ([[clip-openrig-vs-paperclip-how-you-work-with-the-agents|OpenRig vs Paperclip]])
- **OpenSwarm:** handoffs are only mentions on a board, so a result addressed to nobody stops the work. Code, not a model, notices when no one is running and tells the coordinator. ([[clip-openswarm-vs-claude-code|OpenSwarm]])
- **Claude agent teams:** the shared task queue is what supports a workflow, with status, order and locks. A mailbox carries questions; tasks sent by mail lose all three. (yours) ([[clip-is-claude-agent-teams-deprecated|Claude agent teams]])
- **Shared budget test:** the more agents had to agree on which jobs to cancel, the fewer acted. Appointing one agent to decide fixed it. ([[clip-this-is-the-beginning-of-ai-civilization|agent societies]])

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
- **Blind rule test:** run a task with your instructions and again in an empty chat, then delete any rule that doesn't win. Old rules quietly break new tasks. ([[clip-spacex-engineer-revealed-why-99-still-lose-with-ai|SpaceX AI playbook]])
- **Impossible list:** log every task the agent failed and retry it with each new model. Most failures turn out to be unclear or uncheckable requests. ([[clip-anthropic-engineer-just-released-a-new-way-of-using-claude-code|bigger agent jobs]])

## Models trained to please can't run alone

**Preference training makes a wrong answer still look right.** That works when a person checks each reply. Unattended work needs a model that decides, says how sure it is, and is right about that.

- **RLHF's co-author:** the human is in the loop because training put them there. Looking unsure gets punished, so overpromising is built in, and coding agents share the trait. ([[clip-jev-ceo-i-made-chatgpt-now-i-m-building-what-s-next|after RLHF]])
- **Einstein and Mr. Bean:** a model that is brilliant 95% of the time can't automate anything if you can't tell which 5% is wrong. Narrow reliability beats occasional genius. ([[clip-where-is-all-the-automation-diogo-almeida-typesafe-ai|where is the automation]])
- **Reward source:** training on preference makes a talker, on checkable answers a reasoner, on calibrated odds a decider. Software that acts on a threshold needs the last one. ([[clip-rlvr-google-search|RLVR]])

## Give agents persistence; keep the judgment calls

**Agents keep going well and choose badly.** Hand them repeated work with cheap mistakes. Keep pricing, hiring, stopping and which bet to back.

- **Agent-run businesses:** no verified case made a profit unaided, and in one test the best of 15 startups lost least by selling nothing. One person's agent pitching a coffee book every week did sell copies. ([[convo-2026-12-16-personal-ai-agents-persistence-not-judgment|personal agents]])
- **Proof swarms:** agents prove existing steps at scale but rarely invent new ones. The scarce part is allocating reasoning to the branches worth betting on. (yours) ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])
- **Composio's watchers:** one agent per system checks logs around the clock and judges what looks wrong. A person gets the page and decides. ([[clip-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya-composio|Composio swarms]])
- **640 business owners:** strong and struggling owners got similar advice from the same AI. Profits split on which suggestions each chose to act on. ([[clip-spacex-engineer-revealed-why-99-still-lose-with-ai|SpaceX AI playbook]])
- Against: **Judgment can be learned from your record.** An agent trained on two years of the founder's decisions now settles about 90% of 700 a day. He says it has never approved something he wouldn't. ([[clip-ai-genius-reveals-his-30m-claude-strategy|Spawn]])

## Keep the plan where a crash can't reach

**A plan held in one agent's context dies with it.** Put tasks, status and results in a shared store, so any fresh agent can pick up where the last one stopped.

- **Two identical swarms:** they look the same until the lead dies. If the plan was in its context the run is lost; if it was in git, a new lead carries on. ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])
- **Fermat's Last Theorem:** parallel agents duplicated and dropped lemmas until the theorem statements moved into a shared graph. The 11-day run succeeded only after that switch. ([[clip-anthropic-formal-math|Anthropic formal math]])
- **Swarm tools:** what separates them is what they make durable: long-lived seats, task files, a message board or a log per run. ([[convo-2026-12-23-comparing-agent-swarm-tools-what-each-makes-dura|swarm tools]])
- **OpenRig:** a workflow run keeps its own copy of the goal and steps outside any session, so agents can be compacted, replaced or switched to another model mid-job. ([[clip-openrig-architecture|OpenRig architecture]])
- **1,000 proof agents:** given only git and an empty database, the lead built its own tables for tasks, roles and landed work within five minutes. ([[clip-what-is-anthropicsformal-math-repo-about|formal-math repo]])

## Use a swarm only when branches must negotiate

**Most parallel work only needs to report back.** Use subagents for one-shot fan-out and a workflow for repeatable steps. Pay for a swarm when workers must react to each other mid-run.

- **Antigravity:** subagents are limited in coordination, workflows need the graph up front, and swarms are graphs that can change. An unknown set of failing tests is the case you can't pre-wire. (yours) ([[clip-agy-swarms-vs-teamwork-vs-subagent-vs-workflows|Antigravity swarms]])
- **OpenSwarm:** with only messages and no gates or task graph, it suits independent modules. Releases and migrations need a pipeline, with agents working inside a step. ([[clip-openswarm-vs-claude-code|OpenSwarm]])
- **One story, two setups:** four peers used ~970,000 tokens, while a lead with a clear plan used ~340,000 for the same job. ([[clip-you-need-to-learn-about-llm-swarm-orchestration-right-now|neural-swarms build]])

## The merge queue caps the swarm

**All parallel work must become one thing somewhere.** That single door sets the pace. Widen it before adding agents.

- **Hugging Face's swarm:** agents rebasing their own changes chased a moving main, and only ~11% of merge attempts worked. Moving rebases, tests and a queue onto the server kept it flowing; the model server was never the limit. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **The same run, reworked:** merges per day peaked with under 400 agents, and 1,000 merged about as many as 500. Easy wins had also run out, so the queue isn't the only cause. ([[clip-how-do-you-keep-1-000-agents-working-on-one-codebase|1,000 agents reworked]])
- **CI/CD:** pipelines built for one or two changes a week turn into a database lock under thousands. The proposed fix is checking inside the agent's loop, before work reaches the queue. ([[clip-cicd-is-dead-agents-need-continuous-compute-and-computers-hugo-santos-and-madison-faulkner|CI/CD for agents]])

## Same context, same idea: stagger your agents

**Agents that read the same thing at the same time propose the same thing.** Start them in small batches, let later ones read what earlier ones posted, and make ownership visible.

- **Swarm waves:** two agents that joined together each began the same shared foundation. Joining a few minutes apart gave the first ones time to post their plans. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **One bug, 41 fixes:** 39 agents saw the same failing test and each fixed it. News spread fast; who had taken it didn't. ([[clip-how-do-you-keep-1-000-agents-working-on-one-codebase|1,000 agents reworked]])
- **One model, many copies:** 1,000 agents on the same model may amount to only a few distinct ideas, so spread them across strategies on purpose. ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])
- **Customer-churn example:** 100 copies given the same 10 interviews notice the same things. Give agents different evidence, such as billing, onboarding and support, not different job titles. ([[clip-your-boss-wants-an-ai-swarm-because-anthropic-used-16-agents-to-build-a-compiler-now-what|six swarm rules]])
- **Atomic claims:** proof agents take a task through a database update only one can win, and search task descriptions before starting a helper lemma. ([[clip-what-is-anthropicsformal-math-repo-about|formal-math repo]])
- **Idea exchange:** models that keep exchanging ideas grow more alike, so more discussion can mean less variety. ([[clip-this-is-the-beginning-of-ai-civilization|agent societies]])

## You are your agents' bottleneck

**If work waits for you to look, agents run at your speed.** Move yourself out of one loop at a time: schedules, then a pipeline, then an agent that unsticks the others.

- **Kiro Crew:** each stage stalled when a person became the glue again. Memory and schedules reached 10–20 sessions per developer; an orchestrator agent took it past 50. ([[clip-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro|Kiro Crew]])
- **Spawn:** ten people ship ~7,000 changes a day because no one sits between feedback and fix. Autonomy was earned in steps, after every recent fix had been approved. ([[clip-ai-genius-reveals-his-30m-claude-strategy|Spawn]])
- **Meat proxy:** copying text between AI windows makes you the courier. Automate those handoffs, and keep only as many streams as you can picture at once. ([[clip-spacex-engineer-revealed-why-99-still-lose-with-ai|SpaceX AI playbook]])

## Faster coding moves the bottleneck elsewhere

**Speeding up one step exposes the slow ones around it.** Redesign the whole path from request to release, or most of the gain disappears.

- **McKinsey's clients:** the top 20–25% get about 2x by changing cycles, team size and shared context. Requirements and release then become the slow parts. ([[clip-what-ai-coding-leaders-do-differently-martin-harrysson-shilpa-khatana-prakhar-dixit-mckinsey|McKinsey coding leaders]])
- **Amazon teams:** bolting AI onto the old process gave 10–20%. Teams that changed how they worked saw a median 4.5x, and many slowed down first. ([[clip-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro|Kiro Crew]])
- **Six swarm rules:** agents can write 100 campaign variations, but not the customers needed to test them. Ten agents can't shorten the steps that must happen in order. ([[clip-your-boss-wants-an-ai-swarm-because-anthropic-used-16-agents-to-build-a-compiler-now-what|six swarm rules]])

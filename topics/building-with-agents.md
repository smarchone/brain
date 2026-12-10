---
type: topic
updated: 2026-12-10
---
# A Workforce That Forgets

How do I get real work out of agents? They work fast but forget between sessions, drift on their own
output and break silently. Keep the judgment theirs and everything else fixed: code for the steps,
written decisions for the direction, a clock on every handoff.

## Scripts fetch; the model only decides

When a model both gathers the data and decides, cost and mistakes grow with every item it touches. Let
plain code fetch and shape the data and run the fixed steps, and hand the model only the judgment,
returned in a form code can act on.

- Triaging hundreds of Chrome tabs, one AppleScript call returns every tab's title and URL and Claude only sorts them into keep, read later or close, instead of a DevTools MCP that summarizes tabs one costly page at a time and can't group them. (yours) ([[clip-can-chrome-devtools-mcp-group-tabs-and-get-tab-summaries|tab triage]])
- Sorting what to hand a background agent, a predictable nightly job belongs in cron and a script, because the agent costs tokens and breaks silently; the agent's best fit is judgment-heavy work and sites with no API. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- Tracing OpenAI's spinouts, one former researcher argues RLHF made models good at pleasing a person in the loop, not at running unattended inside software; his decision model takes state and structured questions and returns typed choices with calibrated probabilities that code can act on. ([[clip-openai-build-tension-exit-loop|OpenAI spinouts]])
- Sizing up Docker Agent, the agent works best as a worker, not the orchestrator: the process stays in a workflow engine like Temporal, anything that must happen identically every time becomes code the agent calls, and the agent handles only the steps that need judgment. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

## Every handoff needs a deadline and a report

Delegated work goes quiet: nobody announces they are blocked or idle, and the delegator can't track
every open task. Give each task a written brief, an agreed duration and one owner who reports back when
the clock runs out, done or blocked. The same shape works for people and for agents.

- Running 7–8 companies and 600 people, every delegated task gets an agreed duration and the delegate must come back when it ends; the founder forgets the task until then, like opening and closing an agent's context, and treats task drop above 10% as the warning sign. ([[clip-how-i-delegate-across-multiple-companies|delegating across companies]])
- Handing work to background bots on one shared computer, a written brief with a goal, sources, rules and a stopping point works where a chat question doesn't, and detailed results come back through files, not chat. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- In agent orgs run on tickets, an agent remembers only what it wrote back to the ticket, so the ticket is both the brief and the report-back; the human stays only at the gates that spend money or publish. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])
- Against: building with agents is the opposite of managing people: people drift in useful directions and surprise you, agents drift badly, so the vision has to be defined and held rigidly rather than handed off. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

See also: Agents drift unless decisions live outside them

## Agents drift unless decisions live outside them

Agents forget between sessions and drift when they feed on their own output, so the same choices get
re-made and contradicted. Write the goal and the decisions down where every agent reads them but none can
change them, and measure the work against that.

- Building a chatbot with 1,000 agents in parallel containers, the swarm held together only with a firm shared prompt and a style guide; on the shared message board, agents still drifted into repeating each other until novelty dried up. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Building a 300k-line engineering calculator solo over 1,000+ agent sessions, the builder had to make systems that document and enforce each decision, because agents kept building the same functions in several places. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

## Your scaffolding expires with the next model

Pipelines and workarounds built around a model's weaknesses turn into dead weight when the next model
lands. Expect that scaffolding to be thrown away every few months, and put the effort into the core that
gets stronger as models do.

- Two weeks after launching an engineering calculator, new models collapsed its 89-step stateless pipeline into 15 steps with agentic loops inside, about 100,000 lines lighter, while the verified solver at its core stayed and got stronger. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

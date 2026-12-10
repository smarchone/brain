---
type: topic
updated: 2026-12-10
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

## Every handoff needs a deadline and a report

**Delegated work goes quiet.** Nobody announces they're blocked or idle. Give each task a written
brief, an agreed duration and one owner who reports back when time is up. It works for people and agents.

- **Founder of 7–8 companies:** every task gets an agreed duration, and the delegate must report when it ends. The founder forgets the task until then, like opening and closing an agent's context, and treats >10% dropped tasks as the alarm. ([[clip-how-i-delegate-across-multiple-companies|delegating across companies]])
- **Background bots:** a written brief (goal, sources, rules, stopping point) works where a chat question doesn't. Detailed results come back as files, not chat. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- **Ticket-run agent orgs:** an agent remembers only what it wrote to the ticket, so the ticket is both brief and report. Humans stay only at gates that spend money or publish. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])
- Against: **Agents aren't people.** People drift in useful directions; agents drift badly. So the vision must be held rigidly, not handed off. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

See also: Agents drift unless decisions live outside them

## Agents drift unless decisions live outside them

**Agents forget between sessions and drift on their own output.** Write the goal and decisions where
every agent reads them but none can change them, and check the work against that.

- **1,000-agent swarm:** it held together only with a firm shared prompt and style guide. On the shared message board, agents still drifted into repeating each other. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- **Solo 300k-line build:** over 1,000+ sessions, agents kept rebuilding the same functions in several places, so the builder made systems that document and enforce each decision. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

## Your scaffolding expires with the next model

**Workarounds for a model's weaknesses become dead weight.** Expect to throw that scaffolding away
every few months; invest in the core that gets stronger as models do.

- **Engineering calculator:** two weeks after launch, new models collapsed an 89-step pipeline into 15 steps, ~100,000 lines lighter. The verified solver at the core stayed and got stronger. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

---
type: topic
updated: 2026-12-09
---
# Building with agents

Agents do the work fast, but they forget between sessions and drift when left to their own output.
These ideas are about keeping them on course: a goal and decisions fixed outside them, a clock on
every handoff, a gate on every merge, and effort spent where better models help instead of hurt.

## Write decisions down where agents read them but can't change them

Agents forget between sessions and drift when they feed on their own output, so the same choices get
re-made and contradicted. The idea: write the goal and the decisions down where every agent reads them
but none can change them, and measure the work against that.

- Building a chatbot with 1,000 agents in parallel containers, the swarm held together only with a firm shared prompt and a style guide; on the shared message board, agents still drifted into repeating each other until novelty dried up. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Building a 300k-line engineering calculator solo over 1,000+ agent sessions, the builder had to make systems that document and enforce each decision, because agents kept building the same functions in several places. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

See also: Give each handed-off task a deadline, and make the doer report back

## Give each handed-off task a deadline, and make the doer report back

Delegated work goes quiet: people rarely announce that they are blocked or idle, and the delegator
can't track every open task. The idea: give each task an agreed duration and one owner, make the owner
report when the clock runs out, done or blocked, and add a manager whose only job is to remove walls
between dependent tasks. The same shape is offered for handing work to agents.

- Running 7–8 companies and 600 people, every delegated task gets an agreed duration and the delegate must come back when it ends; the founder forgets the task until then, like opening and closing an agent's context, and treats task drop above 10% as the warning sign. ([[clip-how-i-delegate-across-multiple-companies|delegating across companies]])
- Handing work to background bots on one shared computer, a written brief with a goal, sources, rules and a stopping point works where a chat question doesn't, and detailed results come back through files, not chat. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- In agent orgs run on tickets, an agent remembers only what it wrote back to the ticket, so the ticket is both the brief and the report-back; the human stays only at the gates that spend money or publish. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])
- Against: building with agents is the opposite of managing people: people drift in useful directions and surprise you, agents drift badly, so the vision has to be defined and held rigidly rather than handed off. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

## Run many agents, but keep only work that passes an automatic test

Running many agents in parallel on one codebase promises more attempts per hour, but their changes
collide. The idea: give each agent its own lane, let it branch from main, and merge only a change that
scores higher than main on a fixed benchmark.

- In a 1,000-agent swarm writing a chatbot, a PR merged only when it beat main on a ground-truth benchmark with a model judge, agents were started in waves to avoid bottlenecks, and they ran on open-source harnesses against a self-hosted model server instead of per-seat subscriptions. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Against: the same lecture's ten-agent run merged to 34 of 81, below its own best single change (49) and below one good harness alone (51), because the gate checks each change against main, not how changes combine. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Across agent orgs run as an org chart of tickets and budgets, value showed up only where a machine-checkable bar threw out most output: 51 trading hypotheses became 1 paper-traded strategy through a 16-test gate, while open-ended bookkeeping with no pass/fail grew into hundreds of self-created tasks. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])

## Expect new models to make workarounds obsolete; invest in the core

Pipelines and workarounds built around a model's weaknesses turn into dead weight when the next model
lands. The idea: expect that scaffolding to be thrown away every few months, and put the effort into
the core that improves as models do.

- Two weeks after launching an engineering calculator, new models collapsed its 89-step stateless pipeline into 15 steps with agentic loops inside, about 100,000 lines lighter, while the verified solver at its core stayed and got stronger. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

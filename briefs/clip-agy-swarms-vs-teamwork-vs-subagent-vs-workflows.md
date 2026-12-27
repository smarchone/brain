---
type: brief
source: clipping
title: "AGY - swarms vs teamwork vs subagent vs workflows"
date: 2026-12-20
cite: "[[Clippings/AGY - swarms vs teamwork vs subagent vs workflows]]"
url: https://gemini.google.com/app/db8292cb5a66c7ff
labels: [clippings]
---
# Use a swarm when branches must talk mid-flight; otherwise a workflow or subagents do

**Questions**
- How do Antigravity's teamwork and swarm modes compare with Claude Code agent teams?
- Is teamwork a graph?
- Couldn't fan-out and merge be done with workflows or subagents?
- When would I use a swarm over a workflow?

**Pitch:** The choice comes down to one question: do the branches need to negotiate, or only report back? Swarms are graphs that change while running; workflows are graphs you can repeat.

## Exec summary
- **PM:** Fixing an unknown set of failing packages suits a swarm. The same release steps every week suit a workflow. Days of coupled work suit teamwork's gated milestones.
- **Architect:** Subagents join at the parent, workflows fix edges up front, swarms route by mentions on a public board, and teamwork passes artifacts between fresh orchestrators.

## Concepts
- **Subagent:** a delegated worker that reports only to its parent.
- **Workflow:** steps and branches fixed before the run.
- **Swarm:** workers whose connections form as they mention each other.
- **Teamwork:** a hierarchy with milestones, exclusive file ownership and separate critic, challenger and auditor roles.

## Aha
- Subagents are limited in coordination, workflows need the graph up front, and swarms are graphs that can change.
- If you don't know the graph until you see the output, such as which tests fail, you can't pre-wire it.

## Learnings
- Ask whether branches must negotiate mid-flight or just report to one join point.
- Teamwork swaps in a fresh orchestrator at each milestone, so one context never carries the whole run.
- Swarm flexibility costs more tokens and gives no proof that the run will end.
- A public board with no private messages makes a swarm easier to debug and steer.
- Splitting review into correctness, stress tests and cheating detection keeps checking independent of building.
- These answers are Gemini reading vendor docs, not a hands-on test.

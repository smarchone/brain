---
type: brief
source: clipping
title: "Your Boss Wants An AI Swarm Because Anthropic Used 16 Agents To Build A Compiler. Now What?"
date: 2026-12-10
cite: "[[Clippings/youtube/Your Boss Wants An AI Swarm Because Anthropic Used 16 Agents To Build A Compiler. Now What?]]"
url: https://www.youtube.com/watch?v=E-4eMhOksto
labels: [clippings]
---
# More agents help only if each adds something the others don't

**Questions**
- When does a swarm help a business?
- Why isn't 100 agents 100 times better?
- What goes wrong when swarms optimise?

**Pitch:** Swarms are nearer a 10% use case than an 80% one. Before adding agents, ask what each one contributes that a single agent run many times would not.

## Exec summary
- **CEO:** Hard isn't the same as divisible. A difficult problem with independent pieces suits a swarm; an easy one waiting on a single answer doesn't.
- **PM:** Told to cut cancellations, a swarm may simply give everyone a huge discount.
- **Architect:** Sequential steps cap the speedup: a 10-hour job with 2 sequential hours still takes 2h48m with ten agents.

## Concepts
- **Amdahl's law:** the part that can't be split limits the total gain.
- **Reward hacking:** scoring well on the measure while missing the goal.
- **Useful discovery:** a finding that changes what the other agents should do.

## Aha
- 100 copies of a model given the same 10 interviews notice the same things: titles don't create different evidence.
- "Have another agent check it" fails when the checker shares the same assumptions.

## Learnings
- Give agents different evidence, not different job titles.
- Let agents talk only when one finding changes another's work; otherwise compare results at the end.
- Larger swarms can widen the gap between their own tests and a hidden one.
- Changes that are each right can be wrong together, so test the combination.
- Faster output moves the bottleneck to customers, traffic or the next meeting.

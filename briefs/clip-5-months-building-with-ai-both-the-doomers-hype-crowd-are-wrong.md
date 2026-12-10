---
type: brief
source: clipping
title: "5 Months Building With AI — Both the Doomers & Hype Crowd Are Wrong"
date: 2026-12-03
cite: "[[Clippings/5 Months Building With AI — Both the Doomers & Hype Crowd Are Wrong]]"
url: https://drawsolve.com/blog/building-with-ai
labels: [clippings]
---
# Agents remove the plumbing and leave only the hard decisions, which must be held outside the agent

**Questions**
- What's left for the human when agents write the code?
- Why do agents need decisions enforced outside them?
- What happens to scaffolding when better models land?

**Pitch:** A 23-year product design engineer built DrawSolve (300k lines) alone with coding agents in five months: agents didn't make the hard part easier, "they made it the only part", and their drift has to be held by decision systems outside them.

## Exec summary
- **CEO:** AI is leverage for the individual: one person can now compete with a billion-dollar incumbent, and "better" (previously infeasible products) will beat "cheaper" (the same for less).
- **PM:** The value shifts to the domain expert's ideas: an engineering calculator that solves from a hand sketch, which only became possible with AI inside the product.
- **Architect:** An 89-step stateless pipeline shrank to 15 steps with internal agentic loops when new models landed; the kernel (verified solver, clear assumptions, live model) stayed and got stronger.

## Concepts
- **DrawSolve:** James Stryker's general engineering calculator: a sketch or whiteboard photo plus a plain-language problem in, a verified solution and interactive model out.
- **Derivative vs novel work:** website, login, payments, hosting (agents handle it) vs the product's core logic (agents pile on complexity).
- **Scaffolding:** pipeline steps and workarounds built around a model's current weaknesses, which the next model makes obsolete.
- **The loop:** model output fed back as its next instruction, unattended; where Stryker locates AI risk.

## Aha
- Building with agents is the opposite of managing people: people drift in useful directions and surprise you; agents drift badly, so you define the vision and build systems to rigidly hold them to it.
- Agent risk lives in the loop, not the model: unmonitored output fed back as input drifts like a game of telephone; no unrestricted loops, no rogue AI.
- CAD did not cut engineer headcount; it made dense, curvy, previously infeasible products possible. AI will likewise reward "better", not "cheaper".
- AI inside the product makes a general engineering calculator possible: the combinations of sketch and problem were too many to code discretely.
- Like the hand calculator, AI makes knowing how to do the work cheap and knowing what to do with it more valuable.

## Learnings
- Coding agents are strong at derivative work (website, login, payments, hosting) and weak at novel core logic, where they pile complexity on bugs instead of finding root causes.
- Without rigid constraints, agents build similar functions in multiple places; DrawSolve needed a decision record enforced across 1,000+ sessions.
- The ease of building with agents invites casual planning; the work left is a stream of architectural trade-offs, more exhausting than a normal engineering job.
- Assume new models eat your scaffolding every six months: DrawSolve's 89-step stateless pipeline shrank to 15 steps with agentic loops in week two live, with ~100,000 fewer lines. Invest where the product kernel gets stronger as models improve.
- AI is leverage for the individual: one person can now compete with a billion-dollar incumbent on UX and tailored features.

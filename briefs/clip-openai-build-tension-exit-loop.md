---
type: brief
source: clipping
title: New chat (openai - build->tension -> exit loop)
date: 2026-12-07
cite: "[[Clippings/openai - build->tension -> exit  loop]]"
url: https://gemini.google.com/app/47a039dbe69b55af?hl=en-GB
labels: [clippings, gold]
---
# OpenAI's internal debates keep becoming companies, each a bet on a different optimization trade-off

**Questions**
- How did OpenAI's internal disagreements keep turning into new companies?
- What trade-off does each spinout bet on?
- Why is RLHF good for assistants but risky for automation?
- What does a model built for automated decisions look like?

**Pitch:** The user's build → tension → exit loop: OpenAI projects forced decisions, contributors disagreed, and some left to build on their conviction; each spinout is a different answer to what a model should optimize for.

## Exec summary
- **CEO:** Every OpenAI split is a bet on what comes after next-token prediction and standard RLHF: safety (Anthropic, SSI), deterministic software logic (TypeSafe AI), human-in-the-loop tooling (Thinking Machines Lab).
- **Architect:** Diogo Almeida's Jev is a "System One" decision model: state plus structured questions in, typed choices and calibrated probabilities out, which code can inspect and act on.

## Concepts
- **Build → tension → exit loop:** the user's frame: projects evolve, decisions get made, contributors disagree, some leave and build their own.
- **Assistance vs automation:** pleasing a human in the loop vs running reliably inside software unattended.
- **RLHF:** reinforcement learning from human feedback; optimizes for human preference.
- **RLVR:** reinforcement learning from verifiable rewards (math, code); optimizes for checkable correctness.
- **Jev:** TypeSafe AI's decision model, built by GPT-4/RLHF co-author Diogo Almeida.
- **Calibrated decision:** a typed choice with a probability that matches how often it is right.

## Aha
- The user's frame: a build → tension → exit loop: projects evolve, decisions get made, contributors disagree, and some leave to build on their conviction.
- Every OpenAI split exposes an optimization trade-off: human approval vs truth/safety (Anthropic, SSI), chat generation vs deterministic software logic (TypeSafe AI/Jev), full autonomy vs human-in-the-loop tooling (Thinking Machines Lab).
- Almeida's point is about what you optimize for (human preference vs calibrated task decisions), not how a transformer is sliced.

## Learnings
- RLHF made models great at assistance (pleasing a human in the loop), not automation (running reliably inside software).
- RLHF's preference optimization rewards sounding confident and helpful even when wrong: fine for a co-pilot, risky for an unattended system making real decisions.
- Jev is a "System One" decision model: state plus structured questions in, typed choices and calibrated probabilities out, which code can act on.
- RLVR pushes toward verifiable correctness; Almeida argues automation needs calibrated decisions.

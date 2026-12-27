---
type: brief
source: clipping
title: "Training vs inference: how AI compute is actually split"
date: 2026-10-19
cite: "[[Clippings/Training vs inference how AI compute is actually split]]"
url: https://safeguard.sh/resources/blog/training-vs-inference-share-of-ai-compute-what-the-data-shows
labels: [clippings]
---
# Nobody publishes how AI compute splits, and the biggest slice is often failed experiments

**Questions**
- Is inference bigger than training?
- How much goes to the final training run?
- How should I read a claimed percentage?

**Pitch:** The split depends on whose compute, which unit and what date. Meta was ~70% inference in 2021; OpenAI's 2024 spend was only about a quarter inference, with most of the rest going to experiments.

## Exec summary
- **CEO:** Training is a lumpy cost per model; inference grows with every user. The two trade against each other, so labs increasingly plan them as one budget.
- **Architect:** Training rewards raw compute and fast links between chips; inference is often limited by memory size and bandwidth.

## Concepts
- **Three buckets:** experimentation, final training runs, inference.
- **Final training run:** the one that produces the released model.
- **Test-time compute:** spending more at answer time instead of training a bigger model.

## Aha
- The missing third bucket explains most disagreements: experiments get counted as training, separately or not at all.
- A dollar split and a compute split can differ, because research uses chips less efficiently.

## Learnings
- Final runs were 9.6% of R&D compute spending at OpenAI (2024), 22.6% at MiniMax and 12.3% at Z.ai.
- Deloitte's "two thirds is inference" for 2026 is a prediction, not a measurement.
- Before trusting a split, ask whose compute, what counts as training, which unit, what date and who says so.
- Lab figures miss inference sold through clouds, which may add ~25% to OpenAI's total.
- Longer reasoning and agent steps push inference up; batching and caching push it down.

---
type: brief
source: clipping
title: "Basics of Swarm Engineering | Build your first agent swarm"
date: 2026-12-04
cite: "[[Clippings/Basics of Swarm Engineering  Build your first agent swarm]]"
url: https://www.youtube.com/watch?v=IDikbUi32zA
labels: [clippings]
---
# A 1,000-agent swarm works only with a fixed goal, lanes and a merge-must-beat-main gate, and still loses to one good harness

**Questions**
- What is a swarm, as opposed to a main agent with subagents?
- What holds 1,000 parallel agents to one goal?
- Does a swarm beat one good harness?

**Pitch:** Swarm engineering runs many agents in parallel containers on one codebase; what holds them together is a firm shared goal and a gate that merges only changes that beat main. Even then, a ten-agent swarm's merged result (34/81) lost to the Pi harness (51/81).

## Exec summary
- **CEO:** Swarms are a bet that parallel agents beat one strong agent; this lecture's own result says not yet.
- **Architect:** A controller, worker agents in isolated sandboxes and a model server (Legion), a shared repo and a message board, with an eval-gated merge to main.

## Concepts
- **Swarm engineering:** coordinating many independent agents in parallel containers on one codebase toward one goal.
- **Lanes:** areas of responsibility assigned to agents so they don't collide.
- **Merge must beat main:** a PR merges only if it scores higher than main on the benchmark.
- **Semantic collapse:** agents converging on repeated ideas after many rounds of shared messages.
- **PyBot:** a deterministic pure-Python chatbot written by 1,000 agents for Hugging Face; the case study.
- **Small Talk Bench:** the ground-truth dataset plus model judge used to score PyBot.

## Explain it to a senior engineer
Think of it as CI-gated optimistic concurrency: workers branch from main, and a benchmark is the
only merge gate. The gate is per change, not per combination, so two individually better changes can
merge into something worse (34 vs best single 49 of 81). Coordination runs through a message board,
which drifts toward consensus and repetition. Workers are cheap because harnesses talk to a
self-hosted model server instead of per-seat subscriptions.

## Aha
- A swarm's merged result scored lower than its own best single change (34 vs 49 of 81): a gate that checks each change against main doesn't check how changes combine.
- Agents on a shared message board drift into "semantic collapse": they start repeating each other and novelty dries up after many rounds.

## Learnings
- A main agent spawning subagents is not a swarm; a swarm is many independent agents in parallel containers toward one goal.
- Telling 1,000 agents what "good" means takes a firm shared prompt, a style guide and lanes of responsibility, measured against a ground-truth benchmark with a model judge.
- The merge rule that worked: a pull request merges only if it objectively beats the current main.
- You don't need 1,000 subscriptions: open-source harnesses (Pi, Legion) on GPU-hosted models carry the swarm.
- Starting a swarm in waves keeps the system healthy and avoids bottlenecks.

---
type: brief
source: clipping
title: "RLVR - Google Search"
date: 2026-12-07
cite: "[[Clippings/RLVR - Google Search]]"
url: https://www.google.com/search?q=RLVR&oq=RLVR
labels: [clippings]
---
# What the reward checks decides what a model is good for

**Questions**
- What is RLVR?
- How do RLHF, RLVR and RLCD differ?
- Why are decision models like Jev faster than Opus?
- Do the big labs use RLVR too?

**Pitch:** RLHF rewards what people prefer, RLVR what a program can verify, and RLCD honest probabilities. Labs stack them, because each fails where another works.

## Exec summary
- **CEO:** Decision models are cheap to run because they never write text, not because they're known to be small; Jev's size is undisclosed.
- **PM:** Chat needs RLHF, checkable reasoning needs RLVR, and a pipeline that acts on a threshold needs calibrated odds.
- **Architect:** Jev reads the input once and scores all options in a single pass; a chat model generates token by token.

## Concepts
- **RLVR:** sample answers, check them with a test or solver, reward the ones that pass.
- **RLCD:** training so that stated probabilities match how often things happen.
- **GRPO:** a common algorithm for applying those rewards.
- **Verifier gap:** a weak check that training learns to game.

## Aha
- The reward source is the product decision: preference makes a talker, verification a reasoner, calibration a decider.
- A verifier can't be flattered, but it can be gamed if it checks too little.

## Learnings
- RLVR works only where correctness can be checked: math, code, SQL, formal proofs.
- Major labs combine steps: pre-training, supervised tuning, RLVR for reasoning, RLHF for tone and safety.
- Skipping text generation is what makes a decision model fast; there's no token-by-token loop.
- Researchers still debate whether RLVR adds new ability or only helps a model reach right answers in fewer tries.

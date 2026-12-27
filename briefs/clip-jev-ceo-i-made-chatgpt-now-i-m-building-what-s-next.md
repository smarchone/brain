---
type: brief
source: clipping
title: "Jev CEO: I made ChatGPT, now I'm building what's next"
date: 2026-08-01
cite: "[[Clippings/Jev CEO I made ChatGPT, now I'm building what's next]]"
url: https://www.youtube.com/watch?v=cJ0EOzey--o&t=20s
labels: [clippings, gold]
---
# RLHF put a human in the loop on purpose, so assistance came easy and automation didn't

**Questions**
- Why do smart people disagree so much about whether AI works?
- Why does every LLM seem to need a human in the loop?
- What comes after the ChatGPT era?

**Pitch:** RLHF optimizes for human preference, so overpromising is built in. What's next is not coding agents but models trained for calibrated decisions that run without a person.

## Exec summary
- **CEO:** Businesses learned to keep AI away from decisions with stakes, and to push the cost of errors onto users.
- **PM:** SaaS has barely changed since 2019 except for a chatbot on the side, because assistants are what the models were built to be.
- **Architect:** Each training method has its own target: RLHF for preference, RLVR for checkable correctness, and TypeSafe's for calibrated decisions, with a differently shaped API.

## Concepts
- **RLHF:** training on which answers people prefer.
- **RLVR:** training on answers a program can check.
- **Calibrated:** being right about 80% of the time when the model says 80%.

## Aha
- The human is in the loop because training put them there; it's in the name.
- A preference-trained model that is wrong still looks right, because looking unsure is what gets punished.
- Coding agents belong to the same era as chat: their goal is still to please the person using them.

## Learnings
- Tasks where AI looks superhuman have a person catching mistakes; tasks where it fails are meant to run alone.
- Pre-training isn't the problem in his view; the trouble is optimizing for preference on top.
- The task matters more than data, and data more than compute.
- We automated writing software, but what software can express stayed the same.

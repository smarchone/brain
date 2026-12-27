---
type: brief
source: clipping
title: "sonnet tier open weight model"
date: 2026-12-11
cite: "[[Clippings/sonnet tier open weight model]]"
url: https://www.google.com/search?q=sonnet+tier+open+weight+model&oq=sonnet+tier+open+weight+model
labels: [clippings]
---
# Self-hosting a Sonnet-tier coding model needs ~1TB of GPU memory and 100+ developers

**Questions**
- Which open-weight models sit near the Sonnet tier?
- What hardware do they need?
- Does general-purpose coding really need a ~1T-parameter model?
- 8x B200 or 8x H100?
- How many developers does self-hosting take to break even?

**Pitch:** Open models now reach the Sonnet tier, but every expert must sit in memory. Renting a node only beats API bills at roughly 100 heavy users, or 450+ against the cheapest open-model API.

## Exec summary
- **CEO:** Under about 50 developers, stay on APIs. A 24/7 rented 8x H200 node costs about $34,000 a month before anyone operates it.
- **PM:** Smaller models handle most daily coding; the gap shows in multi-file refactors and agents that must recover from their own errors.
- **Architect:** Size by total parameters, not active ones. An 8x H200 node (1.13 TB) is the safe floor, because long coding contexts need memory beyond the weights.

## Concepts
- **Open-weight:** a model you can download and run yourself.
- **Active vs total parameters:** what runs per token vs what must stay loaded.
- **KV cache:** memory that grows with context length.
- **Break-even headcount:** the number of users whose API bills equal the node's rent.

## Aha
- A cheap enough API can never be beaten by one node: against DeepSeek's prices, the node fills up (~150–300 developers) before it breaks even (~450).
- Sparse models are cheap to run and expensive to hold.

## Learnings
- Break-even on a rented 8x H200: ~100 developers against Claude Sonnet, ~170 against Amazon Ergo, ~450 against DeepSeek V4.1 Flash.
- Running the node only in working hours cuts its cost by about 65%.
- 8x H100 (640 GB) is a trap: weights fit, long contexts don't.
- A single 24 GB GPU can run a 27B model that is fine for everyday code.
- A hybrid works: an API for hard multi-file work, a local model for completions and private snippets.
- Prices and scores come from Google AI Mode in December 2026 and will date quickly.

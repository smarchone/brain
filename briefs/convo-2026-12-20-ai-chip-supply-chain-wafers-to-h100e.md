---
type: brief
source: convo
title: "AI chips from wafer to H100e: ASML gates the leading edge, final training runs use under 10% of lab compute, and China splits work across Nvidia and Ascend"
date: 2026-12-20
cite: "[[golden-convo/2026-12/2026-12-20-ai-chip-supply-chain-wafers-to-h100e]]"
covers: ["[[Clippings/AI Chats/sarvam trains models on shakti cloud ?]]", "[[Clippings/AI Chats/yotta Shakti Studio current nvidia stockpile]]", "[[Clippings/AI Chats/is b200 the best gpu]]", "[[Clippings/AI Chats/how many H100 does openai use to train its model]]", "[[Clippings/AI Chats/who sells silicon wafers for chip manufacturers]]"]
labels: [platforms, competitive-analysis, geopolitics]
---
# AI compute is mostly experiments and serving, and one Dutch company gates the leading edge

**Questions**
- How could Sarvam train a 100B model on 4K GPUs when labs use 100K?
- What share of GPUs goes to training, post-training, R&D and inference?
- Which country owns the most AI compute, and where does India stand?
- Who sells the wafers, and who has the lithography machines?
- Can China train on Ascend chips?

**Pitch:** The GPU race isn't one big training run. Most lab compute goes to experiments and serving, and who gets chips comes down to EUV machines, packaging and power.

**Context:** Five Google AI Mode chats, joined, followed your question about Sarvam training on Yotta's cloud outward to fleets, countries, wafers and lithography. You asked for everything in H100 equivalents to keep it comparable. It landed on a correction to your last guess: Chinese labs tend to save scarce Nvidia chips for training and serve users on Ascend. All figures are AI Mode answers built on estimates.

## Exec summary
- **CEO:** ASML is the only maker of the EUV machines leading-edge chips need. More than half of India's AI compute (~55%) belongs to foreign hyperscalers.
- **PM:** Small active size is what makes a national model affordable: Sarvam 105B activates only ~9–10B parameters per token.
- **Architect:** H100e depends on precision. One B300 counts as 2.27 H100s for training and 7.07 for low-precision inference.

## Concepts
- **H100e:** compute measured in Nvidia H100 chips; not a chip count.
- **Mixture-of-Experts:** a model that uses only a slice of its parameters per token.
- **EUV vs DUV:** 13.5 nm light for the smallest features vs older light that needs repeated exposures.
- **CoWoS:** TSMC's packaging step that joins a GPU to its memory.

## Aha
- The final training run is only ~5–10% of a lab's compute; experiments take most of it, and they are training runs too.
- Chip counts mislead: China holds ~18% of the chips but 9–10% of the compute.
- The same fleet can be worth 74,200 or 192,400 H100e, depending on the precision you count.

## Learnings
- Training compute scales with active parameters, not total, so 4,096 H100s were enough for Sarvam 105B.
- Runs stay near 2–3 months: longer and the recipe is outdated, and past ~200–300K GPUs synchronization hits latency walls.
- China makes 7nm-class AI chips on older DUV tools, at yields of about 20–40%.
- Chinese labs train on scarce Nvidia GPUs and serve on Ascend, because a serving glitch retries one prompt while a training glitch stops the run.
- Nvidia doesn't buy wafers; foundries do, mostly from five suppliers.
- IndiaAI's ~50,000 H100e isn't extra hardware; it's already counted inside private operators' fleets.

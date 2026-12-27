---
type: brief
source: clipping
title: "'Where is all the automation?' — Diogo Almeida, TypeSafe AI"
date: 2026-11-16
cite: "[[Clippings/"Where is all the automation?" — Diogo Almeida, TypeSafe AI]]"
url: https://www.youtube.com/watch?v=Cyt3LU8TyNc
labels: [clippings]
---
# AI assists brilliantly and automates poorly because it was trained to please a person

**Questions**
- Why can AI solve hard math but not touch accounting?
- What would make a model reliable enough to run unattended?
- What could software do with a judgment primitive built in?

**Pitch:** Models trained on human preference are Einstein 95% of the time and Mr. Bean 5%. Automation needs narrow, reliable decisions inside the software's inner loop, not a chatbot beside it.

## Exec summary
- **CEO:** The speaker sells this: TypeSafe's Jev is a decision model. The claim is that automation is worth more than assistance and barely exists yet.
- **PM:** Today's pattern is a chatbot bolted to the side that can't take an expensive decision for you.
- **Architect:** Treat model judgment as a fourth logic gate: a cheap, fast primitive that composes with ordinary code, with stages that can be verified and state managed outside the KV cache.

## Concepts
- **Assistance vs automation:** pleasing the person in the loop vs removing the person from it.
- **Jev:** TypeSafe's model that returns decisions instead of prose.
- **Fourth logic gate:** semantic judgment as a building block, like AND, OR and NOT.
- **KV cache tyranny:** agents designed around one growing transcript because anything else is costly to run.
- **Right task:** what you train for; he ranks it above data, compute and algorithms.

## Aha
- If you can't tell the 95% from the 5%, you can't automate either.
- A new primitive multiplies uses: blue LEDs didn't add a third color, they made white light and screens possible.
- Slop is unreliability pushed onto others: when a tool can't be trusted with your costs, people use it where someone else pays.

## Learnings
- Doing the right task beat scale: a small instruction-trained model matched what far larger ones would have needed.
- Put intelligence in the inner loop instead of only using it to write the same software faster.
- Agents forced into one shared transcript can't easily share state or remember everything.
- Catching a bad action is easier than committing it; what's missing is a check fast and cheap enough to run live.
- Benchmarks don't show reliability, which is why users notice it and leaderboards don't.

---
type: brief
source: clipping
title: "100x Faster UI Testing? Property-Based Testing with Bombadil (Antithesis)"
date: 2026-12-12
cite: "[[Clippings/youtube/100x Faster UI Testing? Property-Based Testing with Bombadil (Antithesis)]]"
url: https://www.youtube.com/watch?v=u5QP7pgu1QY
labels: [clippings]
---
# State what must always be true, then let a fast random clicker try to break it

**Questions**
- Why are UI tests brittle?
- What is property-based testing?
- How does Bombadil test a UI without an LLM?

**Pitch:** Example tests check only the paths you thought of. Bombadil clicks at random, checks general rules after every step, and finds the states you didn't imagine.

## Exec summary
- **PM:** Keep a few example tests for the paths that earn money; use properties for the rest.
- **Architect:** Loop: read the state, check properties, pick a weighted random action, wait. No model in the loop, so it stays fast.

## Concepts
- **Property:** a rule that must hold for any input, such as "every click shows a loading state within a second".
- **Extractor:** a function that reads state from the page.
- **Shrinking:** cutting a failing run down to the smallest one that still fails.
- **Fuzzing:** random input with a single property: it doesn't crash.

## Explain it to a senior engineer
Two axes: example vs property, and unit vs end-to-end. UI work rarely tries properties end to end.
Properties are written in a temporal logic (always, next, eventually within a time bound), and action
generators carry weights so the tester doesn't keep leaving through external links. Random walks struggle
with long forms, so past runs are being used to learn better weights.

## Aha
- Speed is what finds bugs: a fast random walk beat putting an LLM in the loop, in the author's trials.
- AI browser testing removes some brittleness but still checks only the path you asked for.

## Learnings
- Start with free properties: no error pages, no uncaught exceptions, no "undefined" on screen.
- A coding agent can write the specs, while the checks run without it.
- Weight actions toward finishing a form over clicking navigation.
- It isn't formal verification: it explores more, but proves nothing.
- Slow checking wastes a software factory's time more than slow writing does.

---
type: brief
source: clipping
title: "Tolan: Voice-First AI Companion — Paula Dozsa, Tolan"
date: 2026-09-15
cite: "[[Clippings/youtube/Tolan Voice-First AI Companion — Paula Dozsa, Tolan]]"
url: https://www.youtube.com/watch?v=xLUQOqjudtA
labels: [clippings]
---
# In voice, half a second is the product, and stale context is worse than none

**Questions**
- Why does voice break the usual way of building LLM apps?
- How do you cut cost without hurting the experience?
- How should a companion remember people?

**Pitch:** When replies drifted from 2 to 2.5 seconds, nearly every metric fell. Tolan measures each stage, picks a model by emotional stakes, and rebuilds the context on every turn.

## Exec summary
- **CEO:** The frontier model costs about five times the small one, and a third of turns can use the small one with almost no effect on retention.
- **PM:** Stop trying to reduce interruptions; reduce the wrong ones. Spending 60 ms halved the worst early cutoffs.
- **Architect:** Memory is retrieval: facts and moods extracted, looked up in under 50 ms, and compressed nightly to merge duplicates and settle contradictions.

## Concepts
- **Tone router:** a cheap classifier that reads the emotional stakes of each turn.
- **Volatile context:** talk that changes subject mid-sentence.
- **Pinned memory:** facts recalled often enough to sit in a stable, cached block.

## Explain it to a senior engineer
Each turn: detect the end of speech, transcribe, classify, assemble, generate, speak. Context is rebuilt
from parts (recent summary, persona, retrieved memories, tone, app state) because a reused window is
wrong as soon as the subject changes. That gives up some prompt caching, which stable pinned memories
win back.

## Aha
- Route by stakes, not by cost: a first conversation or a crisis always gets the best model.
- Reusing context to save money can mean being confidently wrong.

## Learnings
- Measure every stage separately; "it feels slow" can't be fixed.
- Compress memory on a schedule, not only when the window fills.
- Agents learn more from a consistent codebase than from an instruction file.
- Judge a new character from several angles, including the ears of a skeptical user.
- Engineers with management experience got the most from running many agents.

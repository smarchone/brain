---
type: brief
source: clipping
title: "OpenAI Skydive Works"
date: 2026-09-29
cite: "[[Clippings/AI Chats/OpenAI Skydive Works]]"
url: https://www.google.com/search?q=how+openai+skydive+works
labels: [clippings]
---
# Skydive's edge is being live, and it pays for that by the second

**Questions**
- How does OpenAI Skydive work, and is it natively multimodal?
- Does it run in the background, or guess ahead to cut latency?
- How does it compare with accessibility-tree agents?
- Is there a live variant for drawing on Excalidraw?
- What can the open-source clones do?

**Pitch:** Skydive streams your screen and voice into the model continuously, so it reacts while you talk. The price is a meter that runs through silence, and a single cursor you have to share.

## Exec summary
- **PM:** It suits work you steer together on screen. Background chores belong in a cloud workspace.
- **Architect:** The model weights are the same as in the ordinary computer-use tool. The 17x speedup comes from replacing the screenshot loop with a live stream.

## Concepts
- **Screenshot loop:** capture, think, click, capture again.
- **Pixel streaming vs tree reading:** watching the display vs querying a structured outline of it.
- **Wait tax:** paying while the agent watches a loading spinner.

## Explain it to a senior engineer
Video and raw audio flow over one persistent connection, so perception overlaps action. It works on
canvases, games and old apps that expose no structure. Tree agents are cheap, precise and parallel, but
blind there. For Excalidraw the better design is neither: give the agent tools that edit the scene
directly, and it draws beside you without taking your cursor.

## Aha
- The live experience is what sets it apart: latency is the user experience.
- Same model, new pipe. Much of what feels like intelligence was waiting time.
- For a drawing app, structured edits beat a faster mouse.

## Learnings
- It bills by connection time, silence included; $100 a month buys about five hours a week.
- Moving your mouse interrupts it at once, which makes it easier to trust.
- Acting mid-sentence sometimes means acting before the constraint is spoken.
- Open-source clones copy the overlay and voice, but most still use screenshots at 1–3 seconds a step.
- A practical hybrid reads the tree first and falls back to vision for canvases.

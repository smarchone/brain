---
type: brief
source: clipping
title: "Openrig Architecture"
date: 2026-12-19
cite: "[[Clippings/Openrig Architecture]]"
covers: ["[[Clippings/You said rig is a peer2peerorg mesh...worflow is...]]"]
url: https://gemini.google.com/app/d9f9386c44e9a4e0?hl=en-GB
labels: [clippings]
---
# OpenRig keeps the team, the job and the proof in three separate layers

**Questions**
- Is OpenRig's messaging based on an inbox?
- How does managed compaction work?
- A rig is an org mesh and a workflow is a graph?
- What is the work tree for, and is it where humans work?
- Does OpenRig or Paperclip have role-based memory?

**Pitch:** A rig is who works, a workflow is what happens next, and the work tree is what counts as done. Keeping them apart lets agents be swapped without losing the job.

## Exec summary
- **PM:** You write the goal in SPEC.md and record accept or reject; agents write notes and attach evidence in the same files.
- **Architect:** Messages are typed into live terminals and are throwaway. Tasks live in a queue and survive restarts. Closing a workflow step creates the next one based on how it ended.

## Concepts
- **Seat:** a named role that outlives the agent sitting in it.
- **Workflow:** steps, owners and what follows each outcome (handoff, waiting, done, failed).
- **Work tree:** files holding the goal, notes, progress and proof; not a git worktree.
- **Restore map:** notes an agent writes before its context is compacted and reads back after.

## Explain it to a senior engineer
Three stores with different lifetimes. The rig is topology: seats, pods, edges. A workflow run holds its
own snapshot of the spec and creates tasks lazily, one per exit. The work tree holds requirements and
evidence, and readiness is derived from recorded verdicts, not from a passing test alone. Chat stays
outside all three. The gap is learning: a seat keeps continuity, but nothing carries a role's lessons to
another project.

## Aha
- Attaching a passing test doesn't accept a requirement. Evidence and the verdict are recorded separately.
- Continuity isn't memory: both tools keep sessions and tickets, and neither keeps what a role learned.

## Learnings
- Use messages to nudge and the queue for anything that must survive a restart.
- Moving the loop out of one agent's session is what lets compaction, handover or a model swap happen mid-job.
- Before compaction, have the agent write what it's doing and why, then read it back.
- In Paperclip, lessons are proposed from past work and a human promotes approved ones into company docs.
- A handoff creates the next step, but the receiving agent still judges the work.
- These answers come from Gemini reading OpenRig's docs, and some internals weren't documented.

---
type: brief
source: clipping
title: "OpenSwarm  vs Claude Code"
date: 2026-12-20
cite: "[[Clippings/OpenSwarm  vs Claude Code]]"
url: https://gemini.google.com/app/1e168d003ade5f30
labels: [clippings]
---
# OpenSwarm coordinates by messages alone, so a missed mention stops the work

**Questions**
- How is OpenSwarm different from Claude Code agent teams?
- Are its workers single-session agents?
- Is coordination done only by messaging?
- What kind of problems suit it?

**Pitch:** OpenSwarm lets different coding CLIs share one message board, and parked workers cost nothing. With no task graph or gate, it suits loose parallel work, not workflows.

## Exec summary
- **PM:** Good for splitting independent modules, or pairing one CLI's strengths with another's. Poor for releases, migrations or shared-file refactors.
- **Architect:** An append-only board file plus a daemon. A worker posts, exits its process, and is resumed in the same session when mentioned.

## Concepts
- **Parked worker:** a session whose process has exited until someone mentions it.
- **Board:** one append-only file holding every brief, handoff and status.
- **Dropped handoff:** a result posted without mentioning who acts next.

## Explain it to a senior engineer
There's no queue, lock or dependency graph: ordering exists only in briefs and mentions. The daemon
detects the resulting failure in code: if nobody is running or queued, the coordinator gets an idle
signal with the unread posts. Workers keep full context across parking and can switch models mid-job. The
asymmetry is that the coordinator can't be woken once its own turn ends.

## Aha
- An idle agent can cost nothing: exit the process, keep the session, resume on a mention.
- When messages are the only coordination, forgetting to address someone is the main way work dies.

## Learnings
- Detect stalls in code, not with another model on a timer.
- Use a pipeline when steps need gates, retries or strict order, and let agents act inside a step instead of routing between steps.
- It suits independent slices that each verify themselves.
- Lessons from past swarms go in one file that the next swarm starts with.
- A swarm of four costs about what four separate runs cost.

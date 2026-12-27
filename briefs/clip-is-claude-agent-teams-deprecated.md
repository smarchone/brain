---
type: brief
source: clipping
title: "Is Claude Agent Teams Deprecated"
date: 2026-02-05
cite: "[[Clippings/AI Chats/is claude agent teams deprecated]]"
url: https://www.google.com/search?q=is+claude+agent+teams+deprecated
labels: [clippings]
---
# A task queue decides what happens next; a mailbox only carries conversation

**Questions**
- Are Claude Code agent teams deprecated?
- Are teammates basically subagents?
- What's the difference between a shared task queue and a mailbox?
- Can a mailbox be used for tasks?
- Which sessions and subagents can talk to each other?

**Pitch:** Teammates are subagents that stay alive, with a mailbox and a shared task list. The task list is what turns a group of agents into a workflow.

## Exec summary
- **PM:** Use plain background subagents for most parallel work, and a team when workers need to argue with each other.
- **Architect:** The queue is the control plane (state, order, locks, dependencies); the mailbox is for talk. Queue state sits on disk, so it survives crashes and compaction.

## Concepts
- **Shared task queue:** tasks with a status and blockers that idle workers claim.
- **Mailbox:** messages addressed to one agent, which wake it.
- **Subtask command:** a side job that inherits your conversation and reports back into it.
- **Fork:** an independent copy of the conversation that doesn't report back.

## Explain it to a senior engineer
One spawn primitive, different wiring. A subagent runs a prompt and returns; add a name and the team
flag, and it gains an inbox, a shared list and direct messages. Tasks carry blocked-by edges, so the
list is a graph that agents can extend while running. Plain subagents can't message each other;
separate named sessions and teammates can.

## Aha
- The task queue is the construct that supports workflows: dependencies live on disk instead of in anyone's memory.
- Teammate or subagent isn't a different engine, only a different lifetime and wiring.

## Learnings
- Sending tasks by mail loses load balancing, ordering, locking and a view of progress.
- Use mail for a direct handoff or a question in the middle of a task.
- A checklist on disk keeps a long session on course after its history is compacted.
- Agent teams were still experimental and off by default in December 2026.

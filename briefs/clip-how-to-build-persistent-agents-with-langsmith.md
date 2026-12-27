---
type: brief
source: clipping
title: "How to Build Persistent Agents with LangSmith"
date: 2026-12-22
cite: "[[Clippings/youtube/How to Build Persistent Agents with LangSmith]]"
url: https://www.youtube.com/watch?v=NA2RAuZ3rZU&t=13s
labels: [clippings]
---
# A persistent agent has a goal instead of a task, and can wake itself

**Questions**
- What makes an agent persistent?
- What do you need beyond the agent loop?
- How do you keep one under control?

**Pitch:** Four traits define it: it pursues a goal, stays on, improves from past runs, and works where a team already does. Each needs infrastructure the model doesn't provide.

## Exec summary
- **CEO:** LangChain is describing its own product; the pattern itself matches what other vendors shipped in 2026.
- **PM:** A task is "write this article"; a goal is "grow readership 50% this year".
- **Architect:** Harness for context and memory files, server for durable runs, schedules and events, then sandboxes, connections, traces and a kill switch.

## Concepts
- **Agent-set schedule:** the agent booking its own next run.
- **Seed memory:** knowledge loaded at the start from existing data, such as sent emails.
- **Dreaming:** a background job that turns past runs into memory.
- **Agent identity:** whether it acts as itself or on behalf of a user.

## Explain it to a senior engineer
Runs are checkpointed, so another worker can resume one after a crash or wait indefinitely for approval.
Wake-ups come from events, fixed schedules or the agent itself. Memory is plain files, readable by people
and split between one user and all users. A gateway outside the model controls spend, fallbacks and tool
permissions.

## Aha
- The step from assistant to colleague is self-scheduling: the agent decides when it next needs to act.

## Learnings
- Three ways to wake: real events, preset schedules, and schedules the agent sets.
- Good outcomes are feedback too, not only corrections.
- Keep agent memory in files so people can read and fix it.
- Decide per tool whether the agent uses its own identity or the user's.
- Long-running agents need deterministic limits, including a kill switch.

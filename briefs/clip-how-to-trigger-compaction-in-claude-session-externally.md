---
type: brief
source: clipping
title: "how to trigger compaction in claude session externally"
date: 2026-12-19
cite: "[[Clippings/AI Chats/how to trigger compaction in claude session externally]]"
url: https://www.google.com/search?q=how+to+trigger+compaction+in+claude+session+externally
labels: [clippings]
---
# An outside process can compact an agent's session, if it asks instead of editing the file

**Questions**
- How do I trigger compaction in a Claude session from outside?
- Can a daemon do it for background sessions?
- Does `/compact` need a terminal?
- How would a daemon know how full the context is?

**Pitch:** A watcher can read token usage from the session log and send `/compact` between turns. Check the built-in automatic compaction first, because it may already be enough.

## Exec summary
- **Architect:** Read the log, act through the CLI. The latest assistant record gives the exact context size, so nothing has to be counted by hand.

## Concepts
- **Compaction:** replacing a long history with a summary so the session can continue.
- **Context occupancy:** fresh, cache-read and cache-written input tokens on the latest call, added together.
- **Compact boundary:** the event written to the log when compaction finishes.

## Explain it to a senior engineer
Tail the session's JSONL, take the last assistant record, add its three input-token fields and compare
with the model's window. If the last turn is complete and no request is pending, resume the session
headless with `/compact`. A session that is live in the background rejects slash commands sent from
outside, so stop it first or attach through a pseudo-terminal.

## Aha
- Every call resends the whole history, so one record tells you how full the window is. Adding up records gives spend instead.

## Learnings
- Never edit a session file while a process owns it.
- Track pending requests, or a long tool call ends with several compactions queued.
- Tell the compaction what to keep, such as changed files and failing tests.
- These details come from Google AI Mode in December 2026; CLI flags change, so check the docs.

---
type: brief
source: clipping
title: "How do you keep 1,000 agents working on one codebase?"
date: 2026-11-25
cite: "[[Clippings/How do you keep 1,000 agents working on one codebase?]]"
url: https://thousand-agents-one-codebase.vercel.app/
labels: [clippings]
---
# Past ~500 agents the swarm got no faster, because every change goes through one door

**Questions**
- What did one agent, and one merged change, really cost?
- Did doubling the swarm double the output?
- Was the winning setup just run for longer?
- What does this run not prove?

**Pitch:** Reworking Hugging Face's own data by hand shows a swarm that mostly waits. Merges peaked with under 400 agents, and the single merge queue set the ceiling, not GPUs or intelligence.

## Exec summary
- **CEO:** The authors estimate $5,000–11,000 of rented machines, about a dollar per merged change; paying per token could have run to roughly $800,000.
- **PM:** Nobody showed that 1,000 agents beat 500. The last 89 hours, at full size, added 2.3 points.
- **Architect:** Only ~5.5% of working agents were inside the model at any moment. The rest waited on tests, searches and Git.

## Concepts
- **Single door:** the one place where everyone's work has to become one thing.
- **Agent-hour:** one agent running for an hour; a merged change took about 16.
- **Deck:** the test conversations the agents wrote for themselves, as opposed to the hidden exam.

## Explain it to a senior engineer
Throughput is capped by a serialized merge queue: main moved every 90 seconds on average, so optimistic
rebasing by agents failed ~9 times for each success. Server-side fixes brought success to 43%, yet 39%
of queue exits still ended in conflict. Merges per agent fell from 4.3 a day at ~370 agents to 0.8 at
1,000. Easy wins running out and reclaimed machines also contributed, so the queue isn't the only cause.

## Aha
- A swarm isn't a fast worker times a thousand. It's a thousand workers who mostly wait.
- Find your single door: it sets the ceiling, and the number of agents doesn't.
- News travels fast and ownership doesn't: one bug drew 41 fixes from 39 agents.

## Learnings
- The merge rule wins at equal budget too: 2–3 times the best earlier setup at the same hours or number of versions.
- Before buying GPUs, measure what share of working agents is inside the model.
- If a quarter of tokens goes to compaction, shorter sessions with a handoff note may be cheaper.
- 72% of new board threads got no answer from another agent; talk concentrated in a few standing threads.
- Reading every message would have cost up to 17 times the tokens of all the work.
- It's one run with no control, and the same model both wrote the bot and judged it.
- A reviewer who must rerun a comparison has less to trade away than one giving an opinion.

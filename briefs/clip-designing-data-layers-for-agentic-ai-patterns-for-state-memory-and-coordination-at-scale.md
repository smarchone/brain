---
type: brief
source: clipping
title: "Designing Data Layers for Agentic AI: Patterns for State, Memory, and Coordination at Scale"
date: 2026-12-21
cite: "[[Clippings/youtube/Designing Data Layers for Agentic AI Patterns for State, Memory, and Coordination at Scale]]"
url: https://www.youtube.com/watch?v=nu9mHR3NT1Q
labels: [clippings]
---
# Agent teams fail for lack of shared memory, and what's shared should be promoted by hand

**Questions**
- Why do multi-agent systems fail?
- What memory should be personal and what should be shared?
- Why not use a separate database for each kind of memory?

**Pitch:** Agents that share only conclusions can't check each other. Yugabyte's Meko keeps memory, knowledge, history and decision traces in one layer, and lets people promote what the whole team should know.

## Exec summary
- **CEO:** Speakers cite misalignment between agents as the top cause of failure, affecting nearly 37% of deployments. They're launching a product for it.
- **PM:** A new support person gets the best colleague's past fixes from the agent on day one.
- **Architect:** Graph, vector and relational data in one Postgres-compatible store, so one query can filter across all three.

## Concepts
- **Decision trace:** the reasoning and steps behind an answer, kept for later.
- **Promotion:** moving a memory from one person to the team.
- **Data pack:** a project's memory, knowledge and history that any agent can mount.

## Explain it to a senior engineer
Each conversation yields 2–10 memories, and each touches a graph, vectors and rows. Split across
databases, that means constant syncing and no global query plan. One store plans across them. Cheap
specialised models handle extraction, frontier models the reasoning. Roles decide who may contribute,
promote or delete, with every item traceable to its conversation.

## Aha
- "My name is X" is personal and "our product must be multi-tenant" is for everyone: the sorting is the feature.
- When agents write the code, git blame shows what changed but not why; the conversation holds the why.

## Learnings
- Keep decision traces, so a bad answer can be blamed on the model, the data or the query.
- Use small specialised models for extraction, at 30–150x fewer tokens by the vendor's estimate.
- Memory outside the coding tool lets you switch tools without starting over.
- Separate who may contribute a memory from who may promote it.

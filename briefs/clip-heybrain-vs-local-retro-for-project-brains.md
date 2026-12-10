---
type: brief
source: clipping
title: Heybrain vs Local Retro for project brains
date: 2026-12-07
cite: "[[Clippings/Heybrain vs Local Retro for project brains]]"
url: https://gemini.google.com/app/0022ce0762bc7151?hl=en-GB
labels: [clippings]
---
# A hosted governed context layer solves team problems; a solo project brain wants local distillation you control

**Questions**
- What is HeyBrain, and how is it different from a wiki?
- Does a solo developer building a project brain need it?
- What should a project brain keep from session logs?

**Pitch:** HeyBrain is "a central context layer with gov", built for teams; a solo developer doing retro analysis on sessions should skip it and distill sessions locally into files they control.

## Exec summary
- **CEO:** HeyBrain sells governance (ACLs, audit logs, shared Rooms) at $30-100/month; a solo developer doesn't have the problems it solves.
- **PM:** The user already builds a project brain by retro analysis of sessions; for that, a local brain beside the repo wins on control and cost.
- **Architect:** A governed, multi-client context broker: central ingestion and entity resolution over SaaS tools, one MCP endpoint, permission-filtered retrieval, plus a runtime for background agents.

## Concepts
- **HeyBrain:** a hosted memory layer and agent workspace that syncs work tools and serves compressed context to any AI client over MCP.
- **Context broker:** a layer between tools and models that holds canonical state and serves query-relevant slices.
- **Permission-aware retrieval:** retrieval filtered by the source's ACLs (e.g. Drive sharing), with an audit log.
- **Rooms:** HeyBrain's shared spaces where background agents post output for human approval.
- **Project brain:** the user's durable store of a project's decisions, constraints and failure modes, distilled from session retros.
- **Promotion to canonical state:** choosing what moves from append-only session archives into files like `DECISIONS.md` or `GOTCHAS.md`.

## Explain it to a senior engineer
HeyBrain is ingest → entity-resolve → graph → MCP serve, with ACLs inherited from sources and checked at
query time, so one canonical state reaches Claude, Cursor or ChatGPT without each holding its own memory.
That shape fits continuous SaaS streams and many readers with different rights. Session retro is the
opposite workload: point-in-time artifacts, one owner, and the value is in the distillation step. Indexing
raw logs into a vector layer keeps superseded designs alive as contradictions.

## Aha
- The user's read: HeyBrain is "a central context layer with gov": a governed, multi-client context broker over MCP. (confirmed by Gemini)
- A wiki is where humans write docs for AI to read; HeyBrain is an ingestion engine syncing work tools and serving compressed context to any model.
- Governance, ACLs and audit logs solve organizational problems a solo developer doesn't have.
- Session logs are point-in-time working artifacts, mostly noise; the value of a project brain is distilling decisions, constraints and failure modes into durable files, with explicit control over what gets promoted to canonical state.

## Learnings
- HeyBrain: MCP delivery to any assistant, selective retrieval (claims 92% fewer tokens), an auto knowledge graph over Drive/Slack/Gmail/Notion/GitHub, background agents posting to Rooms for approval, permission-aware retrieval.
- Permission-aware retrieval prevents the RAG failure of an agent leaking restricted data to an unauthorized user.
- Feeding raw session logs into a vector layer creates stale contradictions when an early design is superseded later.
- A local filesystem brain beside the repo is version-controlled and free; HeyBrain costs $30-100/month.
- HeyBrain only fits solo when context lives across many SaaS tools or you want hosted overnight agents.
- For code context, Claude Code, Cursor and Codex already index the local repo; an external memory hop adds latency without much gain.

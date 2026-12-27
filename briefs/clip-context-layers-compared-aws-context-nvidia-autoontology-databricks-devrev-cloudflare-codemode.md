---
type: brief
source: clipping
title: "Context Layers Compared (AWS Context, NVIDIA AutoOntology, Databricks, DevRev, Cloudflare CodeMode)"
date: 2026-12-14
cite: "[[Clippings/youtube/Context Layers Compared (AWS Context, NVIDIA AutoOntology, Databricks, DevRev, Cloudflare CodeMode)]]"
url: https://www.youtube.com/watch?v=TkjC4KR4D-E&t=2s
labels: [clippings]
---
# Tools give an agent access; only shared definitions give it meaning

**Questions**
- What goes wrong when an agent connects to a company through MCP?
- How do the context layers from AWS, NVIDIA, Databricks and DevRev differ?
- Which one should I pick?

**Pitch:** Two separate problems get mixed up: too many tool definitions, and no idea what "revenue" means. Code mode fixes the first, a context layer the second, and you likely need both.

## Exec summary
- **CEO:** Follow your data: the layer closest to where it already sits has the head start. All accuracy numbers are the vendors' own.
- **PM:** Ask three agents one question and you can get three different figures, because the definition lives in people's heads.
- **Architect:** Four choices separate the vendors: who builds the map, whether data stays in place, read-only or able to act, and who runs it.

## Concepts
- **Context layer:** a map of the business (things, relations, definitions) served to agents.
- **Tool flood:** tool definitions filling the context; five ordinary servers cost about 55,000 tokens.
- **Code mode:** two tools, search and execute, with the model writing the calls.
- **Learned vs certified knowledge:** definitions inferred from use vs approved by a person.

## Explain it to a senior engineer
AWS and NVIDIA have machines draft the map and people approve it. Databricks also learns from queries and
dashboards, ranking sources by origin, use and freshness. All three leave data in place and mainly
answer. DevRev copies records into its own graph and can write back. Failure modes: learning from a messy
dashboard, lock-in to one platform, and a map nobody owns going stale.

## Aha
- Fixing the tool flood doesn't fix meaning: an agent can load tools perfectly and still give a confident wrong number.
- NVIDIA keeps an inferred join only if it actually returns rows: a cheap test that filters the model's guesses.

## Learnings
- Cloudflare's 2,500+ endpoints fit in about 1,000 tokens as code mode, against over a million as tools, by its own count.
- If the goal is doing work rather than answering, pick a layer that can act.
- Without a named owner, a context layer becomes another stale metadata project.
- Test vendors on your own questions; much of this is still in preview.

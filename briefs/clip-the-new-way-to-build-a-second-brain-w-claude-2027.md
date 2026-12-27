---
type: brief
source: clipping
title: "The NEW Way to Build a Second Brain w/ Claude (2027)"
date: 2026-10-18
cite: "[[Clippings/The NEW Way to Build a Second Brain w Claude (2027)]]"
url: https://www.youtube.com/watch?v=LP7bfT4vOlo
labels: [clippings]
---
# A company second brain runs on plain text search, date stamps and cheap summaries

**Questions**
- What does a personal knowledge base do that a big context window doesn't?
- How do I stop old facts from beating new ones?
- Do I need embeddings or a vector database?
- Which sources should feed it?

**Pitch:** Nick Saraev's Engram holds 35–50,000 records and answers with plain keyword search (BM25). The quality comes from fresh pipelines, date stamps and a cheap model writing summaries.

## Exec summary
- **CEO:** The payoff is institutional memory: implicit decisions become written and searchable for people and agents.
- **PM:** Ask anything about the company and get an answer in about half a second of search, favoring this month's price over one from two years ago.
- **Architect:** One small connector per source pulls only what's new and stamps the date. A cheap model writes a summary plus exact facts; search hits the summary, then opens the raw record.

## Concepts
- **Recency weighting:** boosting records with a newer date stamp.
- **Atom:** an exact error message, fix, command or decision pulled out of a long record.
- **Connector:** a small script that fetches only new data from one source.
- **BM25:** a 1990s keyword-ranking algorithm.
- **Context rot:** answers getting worse as more text sits in the window.

## Explain it to a senior engineer
Connectors run on a schedule (every 15 minutes here) with read-only access and append dated records. At
ingest, a small model writes a summary, the question someone would type to find the record, and atoms. At
query time the agent picks a search term, BM25 ranks summaries with a recency boost, and the top matches
go into the prompt. It skips embeddings entirely. The failure mode is a dead connector, so a background
check watches for broken keys and permissions.

## Aha
- A model given everything treats a two-year-old price and today's as equally true. The date stamp is what tells it otherwise.
- Write the summary as the question someone will ask, and keyword search becomes enough.

## Learnings
- Dropping embeddings for plain text search cut inference time and upkeep cost by about 90%, by his own account.
- Agent sessions are easy to index: they already sit on disk as plain text, normally for only 30 days.
- Freshness matters most: a stopped connector quietly makes the whole brain wrong.
- Use the cheapest model you trust for summaries; it runs on every record.
- Give connectors read-only access.

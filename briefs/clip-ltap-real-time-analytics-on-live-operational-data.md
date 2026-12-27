---
type: brief
source: clipping
title: "LTAP: Real-time Analytics on Live Operational Data"
date: 2026-12-15
cite: "[[Clippings/youtube/LTAP Real-time Analytics on Live Operational Data]]"
url: https://www.youtube.com/shorts/8LkrEuIb9Do
labels: [clippings]
---
# Databricks wants transactions and analytics to share one copy of the data

**Questions**
- Why is real-time analytics on live data hard?
- How does LTAP avoid copies and pipelines?

**Pitch:** Keep one copy in open formats on cheap storage, let a Postgres engine write it and an analytics engine read it, and the pipeline between them disappears.

## Exec summary
- **CEO:** This is a Databricks product pitch; the bet is that agents push operational systems harder and need fresh data.
- **Architect:** Engines stay separate and storage is shared. Commits go to a replicated log, page servers replay it, and analytics reads object storage plus the latest commits.

## Concepts
- **LTAP:** transactions and analytics unified at the storage layer.
- **HTAP:** the older approach of forcing both into one engine.
- **Safekeeper:** a node that stores the write log so a commit counts as durable.

## Aha
- Share the data, not the engine: each side scales alone and neither slows the other.

## Learnings
- Every copy of data needs its own access rules, so copies multiply governance work as well as lag.
- Querying the live database directly slows the transactions it exists to serve.

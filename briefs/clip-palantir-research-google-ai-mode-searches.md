---
type: brief
source: clipping
title: "Palantir research - Google AI Mode searches"
date: 2026-12-12
cite: "[[Clippings/Palantir research - Google AI Mode searches]]"
covers: ["[[Clippings/AI Chats/how palantir evolved]]", "[[Clippings/AI Chats/Palantir Alternative - Google Search]]"]
url: https://myactivity.google.com/
labels: [clippings]
---
# An ontology turns tables into things an agent can act on, and defining it stays human work

**Questions**
- Is a Palantir ontology just a knowledge graph?
- Is data copied into Palantir, and how does federation work?
- How is a forward deployed engineer different from a consultant?
- Is a semantic layer better represented as a graph?
- What do I still need to know to build data platforms when agents write the code?

**Pitch:** Eleven searches circle one layer: business meaning kept above the data. Palantir adds actions to it, Microsoft and Atlan ground agents with it, and it's the part coding agents can't design for you.

## Exec summary
- **CEO:** The bottleneck in enterprise AI moved from building to landing, so product companies now embed engineers and trade services margin for lock-in.
- **PM:** Without shared definitions, "customer lifetime value" means whatever the agent guesses.
- **Architect:** Ontology defines things and relations; the semantic layer defines metrics and compiles them to SQL. Use a graph for context and a metric store for exact numbers.

## Concepts
- **Ontology:** business entities, properties, relationships and, in Palantir, actions.
- **Semantic layer:** metric definitions mapped to physical tables, defined once.
- **Virtual table:** a live pointer to external data, with the work pushed down to the source engine.
- **Context pipeline:** ingest, enrich and index data for agents instead of dashboards.
- **Context repo:** versioned files that tell agents how a company works.
- **Lakeflow:** Databricks' declarative pipelines: declare the tables and the engine runs the jobs.

## Explain it to a senior engineer
Queries federate the way Trino's do: pointers to external tables, filters pushed down, results joined. On
top sits an object graph with write-back, so a click can change the ERP. Atlan stores its context in
Iceberg tables, so you can ask what an agent knew yesterday. At scale, inferences are computed at ingest
and stored as edges, so queries stay fast. The hard failure is organizational: teams that define one term
differently stall the ontology.

## Aha
- Palantir's ontology is a knowledge graph plus verbs: actions that write back are what make it operational.
- When agents write pipelines, the architect's job becomes definitions, contracts and guardrails.
- FDEs want to finish and leave, since they sell a product; hourly consultants earn by staying.

## Learnings
- Agents make a data platform more fragile without a blueprint: shared metrics, data contracts, isolated clones, automatic data diffs and spend limits.
- An ontology stalls on politics before technology: marketing and finance must agree what a converted lead is.
- Vector search can't answer "what was Q3 revenue?"; exact numbers need the semantic layer.
- Filter retrieval by permission before it reaches the model, or an indexed HR file leaks.
- Embeddings go stale the moment a document changes, so re-embed on change.
- Declarative pipelines remove boilerplate and add lock-in; plain Spark keeps control and portability.
- Data can stay where it is: virtual tables query the source instead of copying it.

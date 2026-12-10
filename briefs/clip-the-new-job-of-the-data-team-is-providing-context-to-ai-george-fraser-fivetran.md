---
type: brief
source: clipping
title: "The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran"
date: 2026-12-01
cite: "[[Clippings/The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran]]"
url: https://www.youtube.com/watch?v=sMkeP2FQWbc
labels: [clippings]
---
# Agents can write SQL; what they lack is business context, and the data team already owns it

**Questions**
- Why do data agents give unreliable answers?
- Why not connect agents to every system over MCP?
- How does an agent find its way around a warehouse?

**Pitch:** George Fraser (Fivetran) argues data agents should be grounded in the warehouse and dbt models data teams already maintain, with an AGENTS schema as their map, instead of a web of MCP connections to scattered systems.

## Exec summary
- **CEO:** Don't build AI as a separate silo; extend the data team's existing source of truth to agents.
- **PM:** Agents grounded in the same modeled data as BI give more reliable answers than over-engineered integrations.
- **Architect:** Warehouse + dbt for definitions, an AGENTS schema of table descriptions and joins as the map, and vector indexes in the same database for unstructured text.

## Concepts
- **Data-grounded agent:** an agent that answers by querying the modeled warehouse rather than live source systems.
- **MCP web:** direct MCP connections from an agent to each scattered system; can't join across sources.
- **AGENTS schema:** a schema inside the database holding metadata (table descriptions, joins) as a navigable map for agents.
- **Hybrid query:** structured SQL plus vector search over unstructured text in one database.
- **F1 analyst:** Fraser's demo: BigQuery and dbt over F1 telemetry plus press-conference transcripts.

## Explain it to a senior engineer
Instead of fanning an agent out over N MCP servers (each with its own auth, schema and failure modes, and
no way to join), ingest the sources into one warehouse, model them in dbt, and give the agent one
connection. The agent learns the database from an AGENTS schema it can query like any table. Unstructured
text gets embedded and indexed in the same database, so one query can join telemetry with transcripts.
The trade-off is freshness and ingestion cost for consistency and joinability.

## Aha
- The data team's new job is providing context to AI: agents are a new consumer of the existing data stack, not a separate silo.
- The "MCP web" fails for analytics: direct MCP connections to scattered systems are error-prone and can't join across sources.
- An AGENTS schema inside the database (table descriptions, joins) gives agents a map of the data.

## Learnings
- Ramp, Stripe and DoorDash patterns ground data agents in the warehouse.
- Databases can index unstructured text beside structured data, so agents run hybrid queries (F1 telemetry plus press-conference transcripts in BigQuery).
- Keeping definitions in code (dbt) and standard database parts avoids vendor lock-in.

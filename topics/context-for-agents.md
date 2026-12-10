---
type: topic
updated: 2026-12-10
---
# Context for agents

Every team has the same models; what differs is the context they're given. These ideas are about where
that context lives, how agents find their way around it, what to tune in it, and who decides what counts
as true.

## Give agents one curated data source instead of a connection to every tool

Wiring an agent straight to every tool gives it many partial views, each with its own auth and schema,
and no way to join them. The idea: bring the sources into one governed layer that already holds the
definitions, and give the agent a single entry point with a map of what's there.

- For analytics agents, Fivetran grounds them in the warehouse and dbt models the data team already maintains, with an AGENTS schema of table descriptions and joins as their map and unstructured text indexed in the same database, instead of a direct MCP connection to each system. ([[clip-the-new-job-of-the-data-team-is-providing-context-to-ai-george-fraser-fivetran|Fivetran context]])
- Atlan turned its data catalog's graph into a machine-readable "context layer" over MCP and Iceberg, so every agent imports one certified store of definitions instead of copies in each prompt that drift apart; agents draft the definitions, humans certify them. ([[convo-2026-10-04-atlan-context-layer-origin|Atlan context layer]])
- HeyBrain syncs Drive, Slack, Gmail, Notion and GitHub into one knowledge graph and serves it to any AI client over a single MCP endpoint, filtering retrieval by each source's permissions; it is built and priced for teams. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])

See also: Turn session logs into a few files you choose to keep

## Turn session logs into a few files you choose to keep

Session logs are mostly noise, and indexing them raw keeps superseded designs alive as contradictions.
The idea: distill decisions, constraints and failure modes into durable files beside the work, and
choose explicitly what becomes canonical.

- For a solo project brain built from session retros, a hosted governed layer solves problems a single owner doesn't have; a local, version-controlled brain beside the repo, with an explicit step that promotes what holds into files like DECISIONS.md, fits better and costs nothing. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])
- Mapping agent memory infrastructure, learned context (what agents observed, trusted after promotion) and governed context (what the org certified, trusted before use) turned out to be one promotion path from opposite ends; skip the gate and one agent's mistake becomes everyone's belief. (yours) ([[convo-2026-10-11-meko-learned-vs-atlan-governed-context|Meko vs Atlan]])

## With the model fixed, tune the context you give it

Most teams can't change the model, so quality has to come from somewhere else. The idea: treat prompts,
skills, docs and data as context sources, and tune which ones reach the model and how well they are
retrieved, with evals telling you which layer failed.

- Learning agent evals, prompts, skills, agents, wiki docs and docs over MCP all turned out to be context sources, with context and tools the only things left to tune; a skill is retrieval with the model as router, so most skill failures are routing failures. (yours) ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Meta's Muse Spark is small and fast by design; its personal-AI edge comes from what Meta can feed it (camera, group chats, Marketplace), not from model size. ([[convo-2026-10-12-meta-muse-spark-personal-ai-use-cases-learned-in|Muse Spark]])

## Define what data means for each decision, not once for all

A schema fixed ahead of time bakes in one decision's reading of the data, and agents fill every gap
with their own assumptions. The idea: derive the fields and their meaning when a decision is made, from
the question and the sources, then cache that definition with its evidence and reuse it for the same
kind of decision.

- From a talk on just-in-time ontologies, no "customer" exists apart from the question asked (the payer for refunds, the legal entity for credit), so each kind of decision ends with its own definitions rather than one universal model, and reuse for the same decision is nearly free. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

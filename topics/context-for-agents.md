---
type: topic
updated: 2026-12-10
---
# What the Agent Knows

What should an agent know, and who decides it's true? Every team has the same models; what differs is
the context. These posts are about where that context lives, what gets promoted into it, and who defines
what the data means.

## One curated source beats a connector per tool

Wiring an agent straight to every tool gives it many partial views, each with its own auth and schema,
and no way to join them. Bring the sources into one governed layer that already holds the definitions,
and give the agent a single entry point with a map of what's there.

- For analytics agents, Fivetran grounds them in the warehouse and dbt models the data team already maintains, with an AGENTS schema of table descriptions and joins as their map and unstructured text indexed in the same database, instead of a direct MCP connection to each system. ([[clip-the-new-job-of-the-data-team-is-providing-context-to-ai-george-fraser-fivetran|Fivetran context]])
- Atlan turned its data catalog's graph into a machine-readable "context layer" over MCP and Iceberg, so every agent imports one certified store of definitions instead of copies in each prompt that drift apart; agents draft the definitions, humans certify them. ([[convo-2026-10-04-atlan-context-layer-origin|Atlan context layer]])
- HeyBrain syncs Drive, Slack, Gmail, Notion and GitHub into one knowledge graph and serves it to any AI client over a single MCP endpoint, filtering retrieval by each source's permissions; it is built and priced for teams. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])

See also: Session logs are noise until you promote them

## With the model fixed, context is the lever

Most teams can't change the model, so quality has to come from somewhere else. Treat prompts, skills,
docs and data as context sources, tune which ones reach the model and how well they're retrieved, and let
evals tell you which layer failed.

- Learning agent evals, prompts, skills, agents, wiki docs and docs over MCP all turned out to be context sources, with context and tools the only things left to tune; a skill is retrieval with the model as router, so most skill failures are routing failures. (yours) ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Meta's Muse Spark is small and fast by design; its personal-AI edge comes from what Meta can feed it (camera, group chats, Marketplace), not from model size. ([[convo-2026-10-12-meta-muse-spark-personal-ai-use-cases-learned-in|Muse Spark]])

## Session logs are noise until you promote them

Raw session logs are mostly noise, and indexing them keeps superseded designs alive as contradictions.
Distill decisions, constraints and failure modes into a few durable files beside the work, and make
promotion into them an explicit step, so one session's mistake doesn't become everyone's belief.

- For a solo project brain built from session retros, a hosted governed layer solves problems a single owner doesn't have; a local, version-controlled brain beside the repo, with an explicit step that promotes what holds into files like DECISIONS.md, fits better and costs nothing. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])
- Mapping agent memory infrastructure, learned context (what agents observed, trusted after promotion) and governed context (what the org certified, trusted before use) turned out to be one promotion path from opposite ends; skip the gate and one agent's mistake becomes everyone's belief. (yours) ([[convo-2026-10-11-meko-learned-vs-atlan-governed-context|Meko vs Atlan]])

## Data means what the decision needs

A schema fixed ahead of time bakes in one decision's reading of the data, and agents fill every gap
with their own assumptions. Derive the fields and their meaning when a decision is made, from the question
and the sources, then cache that definition with its evidence for the next decision of the same kind.

- From a talk on just-in-time ontologies, no "customer" exists apart from the question asked (the payer for refunds, the legal entity for credit), so each kind of decision ends with its own definitions rather than one universal model, and reuse for the same decision is nearly free. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Every caught failure should become a test

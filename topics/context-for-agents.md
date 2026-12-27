---
type: topic
updated: 2026-12-28
---
# Context Engineering

**What should an agent know, and who decides it's true?** Every team has the same models; the context
is what differs.

## One curated source beats a connector per tool

**A connector per tool gives the agent partial views it can't join.** Bring sources into one governed
layer that already holds the definitions, and give the agent one entry point with a map.

- **Fivetran:** analytics agents read the warehouse and dbt models the data team already maintains, with an AGENTS schema of table descriptions and joins as their map. Unstructured text is indexed in the same database, instead of an MCP connection per system. ([[clip-the-new-job-of-the-data-team-is-providing-context-to-ai-george-fraser-fivetran|Fivetran context]])
- **Atlan:** turned its data catalog into a "context layer" served over MCP, so every agent reads one certified set of definitions instead of drifting copies in prompts. Agents draft definitions; humans certify them. ([[convo-2026-10-04-atlan-context-layer-origin|Atlan context layer]])
- **HeyBrain:** syncs Drive, Slack, Gmail, Notion and GitHub into one knowledge graph behind a single MCP endpoint, filtered by each source's permissions. Built and priced for teams. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])
- **Palantir:** data stays in Databricks or the ERP, and one model of the business sits on top. People and agents both read and act through it, so permissions and audit live in one place. ([[convo-2026-12-12-palantir-semantic-control-plane|Palantir]])
- **Fabric and Atlan:** both ground agents in shared business definitions instead of raw tables. Atlan keeps its context in queryable tables, so you can check what an agent knew yesterday. ([[clip-palantir-research-google-ai-mode-searches|ontology research]])
- **Access isn't meaning:** a connector lets an agent run a query, but not know what an active customer is. Ask three agents and you can get three numbers. ([[clip-context-layers-compared-aws-context-nvidia-autoontology-databricks-devrev-cloudflare-codemode|context layers compared]])

See also: Session logs are noise until you promote them

## With the model fixed, context is the lever

**You can't change the model, so quality comes from context.** Treat prompts, skills, docs and data as
context sources, tune what reaches the model, and let evals show which layer failed.

- **Agent evals:** prompts, skills, wiki docs and MCP docs all turned out to be context sources, leaving context and tools as the only knobs. A skill is retrieval with the model as router, so most skill failures are routing failures. (yours) ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- **Meta's Muse Spark:** small and fast by design. Its edge comes from what Meta can feed it (camera, group chats, Marketplace), not model size. ([[convo-2026-10-12-meta-muse-spark-personal-ai-use-cases-learned-in|Muse Spark]])
- **LangChain:** its founder traced most agent failures to the wrong context. At Stripe the value was 1,000+ skills written by 100+ teams, not the agent, whose first version took a week. ([[convo-2026-12-25-langchain-360-free-tools-paid-control-room|LangChain]])

## Session logs are noise until you promote them

**Indexing raw logs keeps dead designs alive as contradictions.** Distill decisions, constraints and
failure modes into a few files beside the work, and make promotion an explicit step.

- **Solo project brain:** a hosted governed layer solves problems one owner doesn't have. A local, version-controlled brain beside the repo, with a step that promotes what holds into files like DECISIONS.md, fits better and costs nothing. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])
- **Meko vs Atlan:** learned context (trusted after promotion) and governed context (trusted before use) are one promotion path from opposite ends. Skip the gate and one agent's mistake becomes everyone's belief. (yours) ([[convo-2026-10-11-meko-learned-vs-atlan-governed-context|Meko vs Atlan]])
- **Coding sessions:** the why behind code is said in the session, then the session is discarded and only the diff survives. Treat sessions as evidence and extract the decisions; they're the most valuable part. (yours) ([[convo-2026-12-12-agent-memory-is-context-in-keep-out-over-one-sub|agent memory]])
- **OpenRig and Paperclip:** both keep sessions or tickets, and neither keeps what a role learned. In Paperclip a human promotes approved lessons into versioned company docs. ([[clip-openrig-architecture|OpenRig architecture]])
- **Spawn:** it recorded every meeting and message for two years before models could use them. Principles distilled from those decisions now guide its agents. ([[clip-ai-genius-reveals-his-30m-claude-strategy|Spawn]])
- **Meko:** a personal fact stays with one user, and a project rule gets promoted to the team. Who may contribute and who may promote are separate permissions. ([[clip-designing-data-layers-for-agentic-ai-patterns-for-state-memory-and-coordination-at-scale|agent data layers]])

## Define data per decision, not up front

**A fixed schema bakes in one decision's reading of the data.** Agents fill the gaps with guesses.
Derive the meaning when a decision is made, then cache that definition for the next decision of its kind.

- **Just-in-time ontologies:** there's no "customer" apart from the question (the payer for refunds, the legal entity for credit). Each kind of decision gets its own definitions, and reusing them for the same decision is nearly free. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])
- Against: **Agents need shared definitions first.** Without one agreed meaning of "customer lifetime value", each agent guesses its own. The hard part is political: teams must agree on the term. ([[clip-palantir-research-google-ai-mode-searches|ontology research]])

See also: Every caught failure should become a test

## Derive every index from one source of truth

**A wiki, a graph and a vector index kept separately drift apart.** Keep the raw sources as the only truth and rebuild the rest from them, recompiling only what a change made stale.

- **Memory as a build system:** raw files are the source code, the graph tracks dependencies, and wiki pages are compiled output. A human correction is saved as a new source, so rebuilds keep it. (yours) ([[convo-2026-12-12-agent-memory-is-context-in-keep-out-over-one-sub|agent memory]])

## Undated memory serves old facts as true

**A model can't tell last year's price from today's.** Stamp every fact with a date, rank newer ones higher, and mark what has been replaced.

- **Engram:** connectors stamp each record and search boosts recent ones. A stopped connector is the main risk, because the brain goes stale without anyone noticing. ([[clip-the-new-way-to-build-a-second-brain-w-claude-2027|Engram second brain]])
- **The third axis:** recall is how complete a fetch is and precision how clean; neither catches out of date. "Prefers Postgres" and "moving to Dynamo" both come back unless one is marked replaced. ([[convo-2026-12-12-agent-memory-is-context-in-keep-out-over-one-sub|agent memory]])

## Plain text search is usually enough

**Vector databases add cost before they add answers.** Search good summaries by keyword, open the raw record on a match, and let the model work out the rest.

- **Engram:** a cheap model writes each record's summary and the question it answers, then BM25, a 1990s ranking method, searches those. The builder says dropping embeddings cut cost and time by ~90%. ([[clip-the-new-way-to-build-a-second-brain-w-claude-2027|Engram second brain]])
- Against: **Some answers must be complete.** "Which customers' SLAs break if we drop this library?" takes five hops, and missing one path is an incident. That needs a typed graph, not text search. ([[convo-2026-12-12-agent-memory-is-context-in-keep-out-over-one-sub|agent memory]])

## MCP earns its cost only at a boundary

**Loading tool schemas costs tokens on every turn.** If you own the agent's sandbox, give it a CLI and a short skill file. Use MCP when you cross into other users' accounts, shell-less apps or customers' systems.

- **MCP vs CLI:** large MCP servers can load 10k–50k tokens before any work starts, while a CLI costs nothing until called and can filter output first. MCP's gain is per-user sign-in that keeps secrets out of the sandbox. (yours) ([[clip-if-mcp-servers-are-remote-tool-servers-why-is-it-named-model-context-protocol|MCP vs CLI]])
- **Tool flood:** five ordinary MCP servers cost ~55,000 tokens before the first question. Cloudflare exposes 2,500+ endpoints in ~1,000 by letting the model write code instead. ([[clip-context-layers-compared-aws-context-nvidia-autoontology-databricks-devrev-cloudflare-codemode|context layers compared]])

## Better sources beat better search

**Ranking can't surface what the agent isn't allowed to read.** Getting access to the record matters more than searching the open web harder, and paying owners keeps that access open.

- **Firecrawl Alexandria:** it pays data owners, so sites that would block agents become suppliers. The bet depends on self-serve payouts; until then, 550 providers mean 550 contracts. ([[convo-2026-12-12-firecrawl-alexandria-from-scraping-the-web-to-li|Firecrawl Alexandria]])

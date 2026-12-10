---
type: topic
updated: 2026-12-10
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

See also: Session logs are noise until you promote them

## With the model fixed, context is the lever

**You can't change the model, so quality comes from context.** Treat prompts, skills, docs and data as
context sources, tune what reaches the model, and let evals show which layer failed.

- **Agent evals:** prompts, skills, wiki docs and MCP docs all turned out to be context sources, leaving context and tools as the only knobs. A skill is retrieval with the model as router, so most skill failures are routing failures. (yours) ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- **Meta's Muse Spark:** small and fast by design. Its edge comes from what Meta can feed it (camera, group chats, Marketplace), not model size. ([[convo-2026-10-12-meta-muse-spark-personal-ai-use-cases-learned-in|Muse Spark]])

## Session logs are noise until you promote them

**Indexing raw logs keeps dead designs alive as contradictions.** Distill decisions, constraints and
failure modes into a few files beside the work, and make promotion an explicit step.

- **Solo project brain:** a hosted governed layer solves problems one owner doesn't have. A local, version-controlled brain beside the repo, with a step that promotes what holds into files like DECISIONS.md, fits better and costs nothing. ([[clip-heybrain-vs-local-retro-for-project-brains|HeyBrain]])
- **Meko vs Atlan:** learned context (trusted after promotion) and governed context (trusted before use) are one promotion path from opposite ends. Skip the gate and one agent's mistake becomes everyone's belief. (yours) ([[convo-2026-10-11-meko-learned-vs-atlan-governed-context|Meko vs Atlan]])

## Define data per decision, not up front

**A fixed schema bakes in one decision's reading of the data.** Agents fill the gaps with guesses.
Derive the meaning when a decision is made, then cache that definition for the next decision of its kind.

- **Just-in-time ontologies:** there's no "customer" apart from the question (the payer for refunds, the legal entity for credit). Each kind of decision gets its own definitions, and reusing them for the same decision is nearly free. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Every caught failure should become a test

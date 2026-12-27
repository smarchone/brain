---
type: topic
updated: 2026-12-28
---
# Product Strategy

**What is a product really selling, and does anyone want it?** Free tiers, rented services and agent
platforms often earn from something other than what they show.

## Give it away when dependence is worth more

**Charging for something nearly free to serve caps how many depend on it.** Give the base layer away
when wide dependence is worth more than fees, and charge where that dependence lands.

- **GNSS:** nations give satellite positioning away, even to rivals, because a broadcast costs nothing per receiver and global use buys standards and chip exports. Cutting others off hurts your own ships and pushes them to rivals: India built NavIC after reportedly being refused GPS data in 1999. ([[convo-2026-11-29-gnss-open-signals-why-free|GNSS]])
- **Cloudflare:** the free plan is a sensor grid, a bargaining chip with ISPs and a test bed. Free traffic built the network that enterprises then paid for. ([[convo-2026-10-04-cloudflare-origin-story|Cloudflare origin]])
- **Vercel:** gives Next.js away and sells hosting; owning the framework lets it turn routes into infrastructure. Netlify, with no flagship framework, competes on price. ([[convo-2026-10-04-vercel-origin-story|Vercel origin]])
- **LangChain:** three agent frameworks are free, and LangSmith, which records and hosts the agents, is paid. The free code brings developers in; the bill follows their agents' traffic. ([[convo-2026-12-25-langchain-360-free-tools-paid-control-room|LangChain]])

## Each platform's agent stack is its oldest idea

**"New" agent platforms reapply their founding abstraction.** To predict where a platform's agent
stack is strong and where it strains, look at what it started from.

- **Vercel vs Cloudflare:** Vercel reused "an annotation in your code becomes infrastructure", now for waiting and durability. Cloudflare found its CDN-era isolates and actors were what agents need, and wrapped them as the Agents SDK. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- **Four clouds:** Google builds from Kubernetes, AWS from VMs and IAM, Vercel from serverless, Cloudflare from edge actors. Agent governance is IAM and API gateways again, with a new principal: an agent acting for a user. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])
- **Perplexity:** a search index that grew an agent runtime, so it suits wide work across many sources. Feature lists converge; ask which bottleneck a platform was built to remove. (yours) ([[convo-2026-12-16-perplexity-360-rented-brain-owned-stack|Perplexity]])
- **Palantir:** a decade of modelling objects, links and actions became the typed tool list its agents act through. ([[convo-2026-12-12-palantir-semantic-control-plane|Palantir]])
- **Salesforce:** it stored each customer's objects and rules as metadata to avoid changing the database per tenant. That metadata now gives its agents a ready-made tool catalogue. ([[convo-2026-12-24-salesforce-customer-state-machine|Salesforce]])

See also: The agent loop is free; operations are the product

## The agent loop is free; operations are the product

**The loop (call the model, run tools, repeat) is small and widely copied.** What costs teams time is
everything around it: sandboxes, secrets, scheduling, state, hosting, evals. Judge a platform by which
of those it takes off your hands.

- **pi harness vs SDKs:** the split is who writes the loop and who runs it. pi's four tools and ~1k-token prompt barely changed; managed agents add containers, secrets, scheduling and persistence. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- **Docker Agent:** runs any agent from a YAML file, solving the harness once. Hosting, auth, state, logs, cost and evals stay yours: it makes shipping an agent cheaper, not running one. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])
- **Leaving LangChain:** the frameworks are easy to drop, while years of recorded runs are painful to move. The lock-in is history, not code. ([[convo-2026-12-25-langchain-360-free-tools-paid-control-room|LangChain]])
- **LangChain's paid layer:** it kept moving down, from traces to hosting to its own trace database. Each step followed what agents outgrew. ([[convo-2026-12-25-langchain-evolution-free-layer-thins|LangChain evolution]])
- **LangSmith:** beyond the loop, a persistent agent needs durable runs, schedules, sandboxes, memory, traces and a kill switch. That list is what LangChain sells. ([[clip-how-to-build-persistent-agents-with-langsmith|persistent agents]])

## Rent the service, own the data

**Self-hosting a tool you don't sell costs engineers and on-call forever.** Rent the running service,
but keep the raw data and a thin wrapper of your own, so the vendor stays replaceable.

- **Mixpanel vs Confluent:** for a ~60-person company, building analytics to save $11k a year costs $110k+ of engineer time. Buy Mixpanel, but land raw events in your own storage, wrap the SDK and keep schemas in git. For Kafka, buy managed and skip Confluent's bundle. ([[convo-2026-09-22-build-vs-buy-mixpanel-confluent|Mixpanel vs Confluent]])
- **Taskade vs Lovable:** Taskade rents you a running operation; Lovable hands you code you must run. Self-hosting n8n removes run caps but means owning uptime: "rent and stay simple" vs "own it and get paged at night". ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])
- **Coding models:** renting a node for a Sonnet-tier open model costs ~$34,000 a month. It breaks even near 100 heavy developers against Claude Sonnet; against DeepSeek's prices the node fills up first. ([[clip-sonnet-tier-open-weight-model|Sonnet-tier open models]])

## Buyers pay for work done, not records kept

**A tool that only stores customers leaves the chasing to people.** Buyers want the follow-ups,
assignments and nudges done, so judge a tool by what it does with its records.

- **HubSpot:** keeps one database of contacts, deals and tickets and acts on it (sends emails, assigns reps, opens tickets). So it competes with Mailchimp and Zendesk, not just Salesforce. ([[convo-2026-10-14-hubspot-as-a-lifecycle-system-of-record-action-l|HubSpot]])
- **Agency CRM:** most people asking for "a CRM" want leads chased, not software. Taskade drafts follow-ups on day one; HubSpot Free paywalls the chasing; Lovable ships a pipeline UI that still has to be built out. ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])
- **Perplexity:** it pitches finished work, not better AI, and over half its revenue is usage-based. The weak spot: it sells outcomes but bills for effort, so users can't predict the cost. ([[convo-2026-12-16-perplexity-360-rented-brain-owned-stack|Perplexity]])
- Against: **The record is the hard part to replace.** Databricks can take Salesforce's analytics, but not easily its rules, approvals and history of what was agreed. Watch where the agent's write lands. ([[convo-2026-12-24-salesforce-customer-state-machine|Salesforce]])
- **Bustem:** about 30 brands tried its tool and none really used it. Selling the result, fake listings removed, grew to a claimed $600K a month. ([[clip-y-combinator-just-killed-the-app-economy-sell-this-instead|AI-native agencies]])
- **Open-source services:** the software is free, so a small business pays for someone to run it and own the result, like no more missed calls. ([[clip-i-investigated-43-open-source-github-repos-that-print|selling open source]])
- **Voice agents:** 56% of 70 million tracked business calls reached a person. The good ideas end with a booking in a calendar, not a transcript. ([[clip-voice-ai-is-getting-too-good|voice AI business]])

## Demand shows when people come back unasked

**Polite praise and feature requests say little about real pull.** Test the smallest core experience
and watch one thing: do people come back without being asked?

- **Browser MOBA:** the POC is one lane, 2v2 plus bots, four heroes. The only metric is whether a player hits "rematch" unasked; if 2v2 isn't fun, 5v5 won't save it. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])

## Demos are easy; landing AI is the product

**An agent demo takes a day; production takes the customer's messy reality.** Unwritten rules, stale data and trust are the slow part, so vendors now send engineers to do it on site.

- **Agentforce:** a refund agent may take an afternoon to set up. The slow part is unwritten exceptions, current order data and what it may approve alone, so Salesforce sends engineers. ([[convo-2026-12-24-salesforce-customer-state-machine|Salesforce]])
- **Palantir:** it pays a services margin early to win a customer, then earns product margin. The test is what remains when the customer leaves: Palantir keeps what it learned. ([[convo-2026-12-12-palantir-semantic-control-plane|Palantir]])
- **Forward deployed engineers:** they build inside the customer's systems and want to finish, because their company sells a product. Consultants billing by the hour earn by staying. ([[clip-palantir-research-google-ai-mode-searches|ontology research]])

## Neutral layers live on model rivalry

**A layer that works with every model is worth paying for only while no single one is enough.** Its suppliers are also its rivals, so ask what it keeps if one lab wins.

- **Perplexity:** by its CEO's account Claude Opus does 60–70% of its agent work, while Anthropic sells a competing worker. Neutrality, search depth and ready-made roles are its edge, and none is a deep moat. ([[convo-2026-12-16-perplexity-360-rented-brain-owned-stack|Perplexity]])
- **LangChain:** its bet is that companies keep using more than one model. It loses wherever one model maker's own kit is enough. ([[convo-2026-12-25-langchain-360-free-tools-paid-control-room|LangChain]])
- **Session memory:** harness vendors are building memory inside their own walls. The defensible ground is teams that use several coding agents and need one governed layer across them. ([[convo-2026-12-12-agent-memory-is-context-in-keep-out-over-one-sub|agent memory]])

## Latency is the product in live software

**In a conversation, a short delay changes how the whole thing feels.** Measure every stage, and trade other things for speed on purpose.

- **Tolan:** when replies drifted from 2 to 2.5 seconds, nearly every metric fell. It still spends 60 ms on better turn-taking, because interrupting people is worse. ([[clip-tolan-voice-first-ai-companion-paula-dozsa-tolan|Tolan]])
- **OpenAI Skydive:** the live experience is what sets it apart. The model is unchanged; replacing screenshots with a stream made it 17x faster. It also bills through silence. (yours) ([[clip-openai-skydive-works|OpenAI Skydive]])

## Accountability is what AI can't sell

**A tool can do the work but can't answer for it.** Buyers and employers keep paying for whoever carries the consequences, and that person is also what limits the margin.

- **AI-native agencies:** clients pay partly for someone to blame. The same people hold margins near 30–40%, against 70–85% for software. ([[clip-y-combinator-just-killed-the-app-economy-sell-this-instead|AI-native agencies]])
- **Developers:** nobody can fire the model when it corrupts customer data. Knowing what breaks, and owning it, is the job that's left. ([[clip-ai-writes-your-code-now-what-are-you-for|what developers are for]])
- **Agent insurance:** companies hold back for fear of what an agent might promise. The speaker expects insurance for that risk, as with driving and medicine. ([[clip-2027-predictions|2027 predictions]])

## Open the sale with their own failure

**A cold pitch asks for trust; proof earns it.** Test the prospect's own business first, then send what you found or a finished sample.

- **Voice agents:** run a missed-call audit and show a business how many callers it loses. The result is the pitch. ([[clip-voice-ai-is-getting-too-good|voice AI business]])
- **Small-business services:** call after hours and send them their own voicemail, or fill in their form and time the reply. A job ad for the task shows who already pays for it. ([[clip-i-investigated-43-open-source-github-repos-that-print|selling open source]])

---
type: topic
updated: 2026-12-10
---
# What People Really Pay For

What is a product really selling, and does anyone want it? Free tiers, rented services and agent
platforms each look like one thing and earn from another; these posts find where the money and the
dependence actually land.

## Give it away when dependence is worth more

Charging for something that costs almost nothing per extra user limits how many come to depend on it.
Give the base layer away when wide dependence buys more than fees would (data, standards, leverage, a
funnel), and charge where that dependence lands.

- Nations give satellite positioning away free, even to rivals, because a broadcast costs nothing per receiver and global dependence buys standard-setting and chip export markets; cutting others off would hurt the operator's own ships and airlines and push countries to a rival system, as India built NavIC after reportedly being refused GPS data in 1999. ([[convo-2026-11-29-gnss-open-signals-why-free|GNSS]])
- Cloudflare's free plan works as a sensor grid, a bargaining chip with ISPs and a test bed: every customer's traffic teaches the network at once, and the free traffic built the network enterprises then paid for. ([[convo-2026-10-04-cloudflare-origin-story|Cloudflare origin]])
- Vercel gives Next.js away and sells hosting: owning the framework lets it read routes and rendering modes and turn them into infrastructure, while Netlify, first with git deploys but with no flagship framework, competes on price. ([[convo-2026-10-04-vercel-origin-story|Vercel origin]])

## Platforms sell agents their oldest abstraction

Vendors present their agent offerings as new, but each is its founding abstraction reapplied to a new
workload. To predict where a platform's agent stack is strong and where it strains, look at what it
started from.

- Vercel reapplied its old idea that an annotation in your code compiles to infrastructure, now for waiting and durability instead of caching; Cloudflare found that isolates and per-entity actors, built to run a CDN better, were what agents need, and wrapped them as its Agents SDK. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- Mapping agent infrastructure, Google builds from Kubernetes, AWS from VMs and IAM, Vercel from serverless and Cloudflare from edge actors, and agent governance is IAM, API gateway and service catalog again, with a new principal: an agent acting for a user. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])

See also: The loop is free; operations are the product

## The loop is free; operations are the product

The agent loop itself is small and widely copied: call the model, run tools, repeat. What costs teams
time is everything around it: sandboxes, secrets, scheduling, persistence, hosting and evals. Judge an
agent platform by which of those it takes off your hands.

- Comparing the pi harness with agent SDKs and managed agents, the split is who writes the loop and who runs it; pi's four tools and ~1k-token prompt barely changed, and managed agents add containers, secrets, scheduling and persistence, which is what a hosted pi would sell too. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- Docker Agent runs any agent from a YAML file and ships it through registries, solving the harness once; hosting, auth, state, logs, cost and evals stay yours, so it lowers the cost of shipping an agent, not of operating one. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

## Rent the service, own the data

Building or self-hosting a tool you don't sell saves a subscription but costs engineer time and on-call
forever. Rent the running service, but keep the raw data and a thin wrapper of your own in front of it,
so the vendor stays replaceable.

- For a ~60-person company, building analytics to save $11k a year would cost $110k+ of engineer time, so buy Mixpanel but land raw events in your own storage first, wrap the SDK and keep schemas in git; for Kafka, buy a managed service and skip Confluent's bundle unless you use more than one part of it. ([[convo-2026-09-22-build-vs-buy-mixpanel-confluent|Mixpanel vs Confluent]])
- Comparing AI app builders, Taskade rents you a running operation on its runtime while Lovable hands you code you must run; self-hosting n8n removes run caps but means owning uptime and credentials: "rent and stay simple" against "own it and get paged at night". ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])

## Buyers pay for work done, not records kept

A system that only records customers leaves people to do the chasing and reporting by hand. What
buyers want is the work done (follow-ups, assignments, nudges), so judge a tool by what it does with its
records, not how it stores them.

- HubSpot keeps one database of contacts, companies, deals and tickets and acts on it (sends emails, assigns reps, opens tickets), so it competes with Mailchimp and Zendesk as well as Salesforce. ([[convo-2026-10-14-hubspot-as-a-lifecycle-system-of-record-action-l|HubSpot]])
- For a small agency's CRM, most people asking for "a CRM" want leads chased, not software shipped: Taskade drafts follow-ups and nudges on day one, HubSpot Free tracks deals but paywalls the chasing, and Lovable ships a slick pipeline UI that still has to be built out. ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])

## Demand shows when people come back unasked

Early prototypes collect polite praise and feature requests that say little about real pull. Test the
smallest version of the core experience and watch one thing: whether people return, or ask for another
round, without being prompted.

- For a browser MOBA, the POC is one lane, 2v2 plus bots and four heroes, and the only metric is whether a player hits "rematch" unasked; if 2v2 isn't fun, 5v5 won't save it. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])

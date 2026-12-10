---
type: topic
updated: 2026-12-10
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

## Each platform's agent stack is its oldest idea

**"New" agent platforms reapply their founding abstraction.** To predict where a platform's agent
stack is strong and where it strains, look at what it started from.

- **Vercel vs Cloudflare:** Vercel reused "an annotation in your code becomes infrastructure", now for waiting and durability. Cloudflare found its CDN-era isolates and actors were what agents need, and wrapped them as the Agents SDK. ([[convo-2026-10-02-vercel-vs-cloudflare-agent-stacks|Vercel vs Cloudflare]])
- **Four clouds:** Google builds from Kubernetes, AWS from VMs and IAM, Vercel from serverless, Cloudflare from edge actors. Agent governance is IAM and API gateways again, with a new principal: an agent acting for a user. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])

See also: The agent loop is free; operations are the product

## The agent loop is free; operations are the product

**The loop (call the model, run tools, repeat) is small and widely copied.** What costs teams time is
everything around it: sandboxes, secrets, scheduling, state, hosting, evals. Judge a platform by which
of those it takes off your hands.

- **pi harness vs SDKs:** the split is who writes the loop and who runs it. pi's four tools and ~1k-token prompt barely changed; managed agents add containers, secrets, scheduling and persistence. ([[convo-2026-09-27-pi-harness-vs-agent-sdks|pi harness]])
- **Docker Agent:** runs any agent from a YAML file, solving the harness once. Hosting, auth, state, logs, cost and evals stay yours: it makes shipping an agent cheaper, not running one. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

## Rent the service, own the data

**Self-hosting a tool you don't sell costs engineers and on-call forever.** Rent the running service,
but keep the raw data and a thin wrapper of your own, so the vendor stays replaceable.

- **Mixpanel vs Confluent:** for a ~60-person company, building analytics to save $11k a year costs $110k+ of engineer time. Buy Mixpanel, but land raw events in your own storage, wrap the SDK and keep schemas in git. For Kafka, buy managed and skip Confluent's bundle. ([[convo-2026-09-22-build-vs-buy-mixpanel-confluent|Mixpanel vs Confluent]])
- **Taskade vs Lovable:** Taskade rents you a running operation; Lovable hands you code you must run. Self-hosting n8n removes run caps but means owning uptime: "rent and stay simple" vs "own it and get paged at night". ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])

## Buyers pay for work done, not records kept

**A tool that only stores customers leaves the chasing to people.** Buyers want the follow-ups,
assignments and nudges done, so judge a tool by what it does with its records.

- **HubSpot:** keeps one database of contacts, deals and tickets and acts on it (sends emails, assigns reps, opens tickets). So it competes with Mailchimp and Zendesk, not just Salesforce. ([[convo-2026-10-14-hubspot-as-a-lifecycle-system-of-record-action-l|HubSpot]])
- **Agency CRM:** most people asking for "a CRM" want leads chased, not software. Taskade drafts follow-ups on day one; HubSpot Free paywalls the chasing; Lovable ships a pipeline UI that still has to be built out. ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])

## Demand shows when people come back unasked

**Polite praise and feature requests say little about real pull.** Test the smallest core experience
and watch one thing: do people come back without being asked?

- **Browser MOBA:** the POC is one lane, 2v2 plus bots, four heroes. The only metric is whether a player hits "rematch" unasked; if 2v2 isn't fun, 5v5 won't save it. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])

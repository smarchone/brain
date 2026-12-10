---
type: topic
updated: 2026-12-10
---
# Product and platform bets

What companies give away, what they rent out, and what customers actually pay for. These ideas are about
free as a lever, renting versus owning, and how to tell whether a product is wanted.

## Give it away free when the world depending on you is worth more

Charging for something that costs almost nothing per extra user limits how many come to depend on it.
The idea: give the base layer away when wide dependence buys more than fees would (data, standards,
leverage, a funnel to the paid product), and charge where that dependence lands.

- Nations give satellite positioning away free, even to rivals, because a broadcast costs nothing per receiver and global dependence buys standard-setting and chip export markets; cutting others off would hurt the operator's own ships and airlines and push countries to a rival system, as India built NavIC after reportedly being refused GPS data in 1999. ([[convo-2026-11-29-gnss-open-signals-why-free|GNSS]])
- Cloudflare's free plan works as a sensor grid, a bargaining chip with ISPs and a test bed: every customer's traffic teaches the network at once, and the free traffic built the network enterprises then paid for. ([[convo-2026-10-04-cloudflare-origin-story|Cloudflare origin]])
- Vercel gives Next.js away and sells hosting: owning the framework lets it read routes and rendering modes and turn them into infrastructure, while Netlify, first with git deploys but with no flagship framework, competes on price. ([[convo-2026-10-04-vercel-origin-story|Vercel origin]])

## Rent what you don't sell; own the data so you can leave

Building or self-hosting a tool you don't sell saves a subscription but costs engineer time and on-call
forever. The idea: rent the running service, but keep the raw data and a thin wrapper of your own in
front of it, so the vendor stays replaceable.

- For a ~60-person company, building analytics to save $11k a year would cost $110k+ of engineer time, so buy Mixpanel but land raw events in your own storage first, wrap the SDK and keep schemas in git; for Kafka, buy a managed service and skip Confluent's bundle unless you use more than one part of it. ([[convo-2026-09-22-build-vs-buy-mixpanel-confluent|Mixpanel vs Confluent]])
- Comparing AI app builders, Taskade rents you a running operation on its runtime while Lovable hands you code you must run; self-hosting n8n removes run caps but means owning uptime and credentials: "rent and stay simple" against "own it and get paged at night". ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])

## Buy a tool that acts on your records, not one that only stores them

A system that only records customers leaves people to do the chasing and the reporting by hand. The
idea: what buyers want is the work done (follow-ups, assignments, nudges), so judge a tool by what it
does with the records, not by how it stores them.

- HubSpot keeps one database of contacts, companies, deals and tickets and acts on it (sends emails, assigns reps, opens tickets), so it competes with Mailchimp and Zendesk as well as Salesforce. ([[convo-2026-10-14-hubspot-as-a-lifecycle-system-of-record-action-l|HubSpot]])
- For a small agency's CRM, most people asking for "a CRM" want leads chased, not software shipped: Taskade drafts follow-ups and nudges on day one, HubSpot Free tracks deals but paywalls the chasing, and Lovable ships a slick pipeline UI that still has to be built out. ([[convo-2026-12-05-taskade-vs-lovable-rented-running-operation-vs-o|Taskade vs Lovable]])

## Judge a prototype by whether people come back unasked

Early prototypes collect polite praise and feature requests that say little about real pull. The idea:
test the smallest version of the core experience and measure one thing: whether people return, or ask
for another round, without being prompted.

- For a browser MOBA, the POC is one lane, 2v2 plus bots and four heroes, and the only metric is whether a player hits "rematch" unasked; if 2v2 isn't fun, 5v5 won't save it. ([[convo-2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and|browser MOBA]])

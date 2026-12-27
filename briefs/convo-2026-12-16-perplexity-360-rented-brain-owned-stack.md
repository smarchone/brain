---
type: brief
source: convo
title: "Perplexity 360: built for wide work across sources, not deep work in one place"
date: 2026-12-16
cite: "[[golden-convo/2026-12/2026-12-16-perplexity-360-rented-brain-owned-stack]]"
labels: [agents, platforms, competitive-analysis, agent-runtime]
---
# Agent platforms share the same parts; what differs is the bottleneck each was built to remove

**Questions**
- What is Perplexity now, and how is it built?
- What kind of jobs is it suited for?
- How does it sell itself?
- Claude also searches the web, so what's different?

**Pitch:** Perplexity grew an agent runtime out of a search index, so it's built for wide work: the same questions over many items, with answers scattered across outside sources.

**Context:** Two reports, on the company and its architecture, were followed by your own reads: "shallow intelligence but connecting work", then "bring your source, we provide agent infra". Each was corrected: wide rather than shallow, and it brings the web as well. It landed on your frame that similar infrastructure still suits one category of work, because each platform was tuned for a different bottleneck. Most figures are Perplexity's own.

## Exec summary
- **CEO:** Strong plumbing, rented brain. By its CEO's account Claude Opus does 60–70% of its agent work, and Anthropic sells a rival worker. The bet is that models keep leapfrogging, so a neutral picker stays worth paying for.
- **PM:** Best fit: check 200 suppliers for lawsuits and breaches, with a source per cell. It sells outcomes but bills for effort, and users can't predict the cost of a run.
- **Architect:** It owns what runs on every request (index, rankers, sandbox, small models) and rents the hardest thinking. Limits are enforced outside the model.

## Concepts
- **Wide vs deep work:** many lookups joined together vs hard reasoning in one place.
- **Search as Code:** the model writes a program that searches, filters and joins, and reads only the result.
- **SPACE:** a throwaway Firecracker microVM per task, with credentials and network rules kept outside it.
- **Delegate, don't route:** a strong model plans and hands routine parts to cheap ones, instead of picking one model per request.
- **Brain:** background jobs that turn past sessions into a wiki and skills.

## Explain it to a senior engineer
Search primitives are exposed as a Python library inside a microVM, so one model turn can run thousands
of operations and return a small result. A lead model briefs cheaper helpers. Secrets and egress sit
behind a gate outside the VM, on the assumption that the model will misbehave. Sessions are logged and
distilled into memory loaded next time. The weak spots are the network edge and prompt injection.

## Aha
- Feature lists converge, so don't compare them. Ask which bottleneck a platform was built to remove and whether it's yours.
- The saving in Search as Code comes from what the model never reads: tokens fell 85% in one security case.
- Two trivial facts, a lost customer and two bad tickets, become an insight once joined.

## Learnings
- Perplexity fits when the answer exists but is scattered; it adds less when the answer must be invented.
- Quick test: could a smart intern with your logins do it in a day, and could you check it in ten minutes?
- Delegation beat routing in Perplexity's own test: 53.1% at $3.32 a task, against 41.4% at $7.06 for a router. One run each.
- Assume the model misbehaves and enforce limits outside it. In its own red-team no model escaped the VM, but some got past network rules.
- Cap what memory can add: at most 10 auto-created skills per user, because a long list clogs context.
- A neutral layer whose main supplier is also a rival has no deep moat.
- Many "LLM judge" jobs need only a yes/no probability, not generated text.

---
type: brief
source: convo
title: "Peer swarms vs verifier-anchored swarms: where neural-swarms fits"
date: 2026-12-13
cite: "[[golden-convo/2026-12/2026-12-13-peer-swarms-vs-verifier-anchored-swarms-where-ne]]"
labels: [agents, competitive-analysis, agent-runtime]
---
# Loose swarms discover things only when one hard rule remains: a verifier

**Questions**
- Is anyone else doing what neural-swarms does?
- Is it more flexible because it doesn't assume constraints?
- Doesn't Anthropic's math result show loose swarms work?

**Pitch:** What made Claude's ~60-subagent math run work was Lean and numerical checks, not loose control. A free-form swarm needs a verifier as its only hard rule.

**Context:** You were placing neural-swarms among peer-to-peer swarm tools and argued that its low control unlocks solution discovery and negotiation. The comparison corrected one premise: it does enforce rules, and its flexibility comes from an agent designing the team per problem. You then raised Anthropic's math results. They landed the thesis: a loose peer swarm with a verifier as its only hard rule.

## Exec summary
- **CEO:** Coding swarms are crowded. Agent-designed swarms for negotiation or discovery exist mostly as papers, because those fields lack a cheap check.
- **PM:** A user brings a problem and a "god" agent designs the team. The user still has to say how a good answer would be recognized.
- **Architect:** Peer agents with a central post office: the harness enforces who can message whom, which folders each can write, and token budgets.

## Concepts
- **Peer swarm:** agents that message each other with nobody in charge.
- **Verifier-anchored swarm:** agents explore freely, and a hard check decides what counts.
- **God agent:** the agent that designs the team for a given problem.

## Aha
- Looseness isn't the enabler; the verifier is. Lean let the swarm wander without drifting into nonsense.
- Peer-to-peer freedom and harness-enforced rules pull in opposite directions, and neural-swarms sits on that tension.

## Learnings
- Claude's zeta-zero run (41.6% to 67.2%) was a tree with a lead agent, so it shows swarms can discover, not that peer swarms can.
- Negotiation has no Lean. A swarm there needs a scoring function, an adversarial judge or a check against the real world.
- Benchmarks such as SwarmBench often find that a swarm doesn't beat one strong agent.
- neural-swarms is flexible because an agent designs the structure, not because there is none.

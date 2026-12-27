---
type: brief
source: clipping
title: "What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio"
date: 2026-12-13
cite: "[[Clippings/youtube/What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio]]"
url: https://www.youtube.com/watch?v=UexsaUJzmjg&t=3s
labels: [clippings]
---
# Company agents work as watchers: one per surface, and a person gets the page

**Questions**
- How do you run operations with agent swarms?
- Why is it harder than coding agents?
- How do you protect agents from what they read?

**Pitch:** Composio's security and reliability swarms share one loop: a trigger, one agent per surface, a judgment, then a message to the right person. Outside code, there are no tests and no undo.

## Exec summary
- **CEO:** Attackers already use agents and move in hours, so defence has to run all night. The speaker sells a firewall for agents.
- **PM:** Suspicious things page someone now; odd but harmless ones wait in a morning queue.
- **Architect:** A parent swarm reads outside threats every three hours, and a child swarm checks internal logs every 30 minutes against known patterns.

## Concepts
- **Surface agent:** an agent that watches one system, such as cloud logs.
- **Pattern agent:** an agent that follows one attack pattern across systems.
- **Agent firewall:** a filter on what goes into an agent and what it's about to do.

## Aha
- Coding agents work because code comes with tests, history and undo. Company work has none of them, so a person has to be the check.

## Learnings
- Give each agent one surface; several on one surface confuse each other.
- Per-surface agents miss attacks spread across systems, so add agents that follow a pattern.
- Everything a monitoring agent reads is untrusted: an advisory can carry an instruction.
- Give the narrowest access possible, and never write access to production.
- Turn anything deterministic into code.
- Swarms grow by themselves, so prune duplicate agents.

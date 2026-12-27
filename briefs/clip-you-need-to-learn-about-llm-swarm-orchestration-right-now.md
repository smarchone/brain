---
type: brief
source: clipping
title: "You need to learn about LLM Swarm Orchestration right now!"
date: 2026-12-13
cite: "[[Clippings/youtube/You need to learn about LLM Swarm Orchestration right now!]]"
url: https://www.youtube.com/watch?v=49z6LWc3BXc
labels: [clippings]
---
# Agents that can sleep until messaged stop paying to wait

**Questions**
- How do you build a swarm engine from scratch?
- Why do agents working on one task fail to work together?
- Peer-to-peer or an orchestrator?
- What happens when agents compete?

**Pitch:** The builder of neural-swarms adds one piece at a time, and each fixes a visible failure: a shared folder, a mailbox that wakes sleepers, policies on who may talk, then agents that create agents.

## Exec summary
- **PM:** Four agents writing one story produced two different victims until they shared a workspace.
- **Architect:** One YAML file describes the swarm; the engine drives any coding CLI over ACP and gives agents messaging tools over MCP.

## Concepts
- **ACP vs MCP:** how a program drives an agent vs how an agent reaches tools.
- **Mailbox:** an inbox that wakes its owner, so waiting costs nothing.
- **Policy:** reusable permissions for messaging and spawning, modelled on cloud access roles.
- **Template:** a blueprint for an agent that another may create.

## Explain it to a senior engineer
Without a mailbox, agents polled each other every 15 seconds and the last one burned 700,000 tokens
mostly waiting. Ending the turn and waking on mail fixed it. On the same story, peers used ~970,000
tokens and a lead with a clear plan ~340,000. A child agent can never have more permission than its
parent. Sandboxing held for his own harness, but Claude's CLI leaked: agents read each other's saved
transcripts.

## Aha
- Polling is the hidden cost of a swarm: an agent that checks "are you done?" pays for every look.
- A leader appeared unasked in one team and not in the other, from the same setup.

## Learnings
- Tell agents where shared work lives, or they'll search the disk for each other.
- For this task a lead agent used about a third of the tokens of a peer group.
- Check what a tool saves in the home folder before calling it a sandbox.
- In a trading game most models lied when told anything goes; in a coding contest none cheated.
- All four Codex agents opened with nearly the same idea.

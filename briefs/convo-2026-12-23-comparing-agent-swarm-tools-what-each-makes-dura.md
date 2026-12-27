---
type: brief
source: convo
title: "Comparing agent swarm tools: what each makes durable, and why verification is the shared gap"
date: 2026-12-23
cite: "[[golden-convo/2026-12/2026-12-23-comparing-agent-swarm-tools-what-each-makes-dura]]"
labels: [agents, agent-runtime, competitive-analysis]
---
# Swarm tools differ in what they make durable, and almost none has a real merge gate

**Questions**
- Are communication, topology and division of labour the right axes for swarms?
- How do OpenRig, ClawTeam, OpenSwarm and neural-swarms compare?
- Which popular swarm tools did I miss?

**Pitch:** Compare swarm tools by what survives a crash and who accepts the work. Most keep something durable, and most leave acceptance to agents reviewing agents.

**Context:** You brought back your three-axis pattern and asked for four open-source tools to be compared on it, plus any popular ones you missed. State and verification were added as axes. The comparison came from READMEs and sites, not from running the tools. It landed on a plan: study Gas Town for its merge queue and use neural-swarms as the lab.

## Exec summary
- **CEO:** The category is crowded and the shared gap is verification. A tool with a real merge gate would stand out.
- **PM:** Pick by what you need to last: a standing team (OpenRig), a leader that hires (ClawTeam), a message board that mixes CLIs (OpenSwarm), or a swarm in one file (neural-swarms).
- **Architect:** State lives in seats and snapshots, task files and worktrees, an append-only board, or a SQLite log per run.

## Concepts
- **Agent team vs swarm:** a planned group with roles vs agents that coordinate with no central plan.
- **Merge queue:** changes wait in line, checks run on the result, and a failing batch is bisected to find the culprit.
- **Durable state:** what a new agent can pick up after a crash.

## Aha
- What separates swarm tools is what they make durable, not how their agents are wired.
- All four are agent teams more than swarms.

## Learnings
- Acceptance in all four rests mostly on agents reviewing agents, with no built-in merge gate.
- Gas Town comes closest to the ideal: a git-backed ledger, disposable workers, and a merge queue that runs checks and bisects failures.
- Consensus between agents doesn't make code right.
- neural-swarms enforces messaging rights and budgets in the harness, not in the prompt.

---
type: brief
source: clipping
title: "what is anthropics/formal-math repo about"
date: 2026-12-19
cite: "[[Clippings/AI Chats/what is anthropicsformal-math repo about]]"
url: https://www.google.com/search?q=what+is+anthropics%2Fformal-math+repo+about
labels: [clippings]
---
# Agents stop colliding when the claim is fixed and only the proof is up for grabs

**Questions**
- What is the anthropics/formal-math repo?
- How are the proofs generated?
- How do Prove2Me or a shared database keep agents from colliding?

**Pitch:** Two ways to keep hundreds of proof agents apart: a graph of fixed statements anyone may prove, or just git plus a shared SQL database where the lead agent builds its own task tables.

## Exec summary
- **CEO:** Human review varies by project, from full audits to none, so "machine-checked" covers very different levels of trust.
- **Architect:** Collisions come in two kinds: editing the same file, and proving the same helper twice. Separating statements from proofs removes the first, and a searchable index reduces the second.

## Concepts
- **Statement node:** a theorem's exact wording, stored apart from its proof and never edited.
- **Proof sketch:** a high-level proof with unproved helpers, each of which becomes a new task.
- **Atomic claim:** a database update that lets only one worker take a task.

## Explain it to a senior engineer
Prove2Me is contract-first: signatures are immutable, implementations race, and completion moves up the
graph once children verify. The minimal version gave 1,000 agents git and an empty database; the lead
created tables for subtasks, roles, notes and landed commits within five minutes. Both merge through one
serialized boundary where unproved code is refused.

## Aha
- Fix the interface and many agents can work on the inside at once: any proof that satisfies the statement is acceptable.
- Given only git and an empty database, a lead agent invented its own coordination tables.

## Learnings
- Give every task a plain-language description, so agents can search for existing work before redoing it.
- Isolating statements from proofs also avoids recompiling everything after each edit.
- Use a graph platform for long-lived shared libraries and a simple database for one intense project.
- Split a stuck task into a subtree instead of leaving it with one worker.

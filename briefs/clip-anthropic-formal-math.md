---
type: brief
source: clipping
title: "Anthropic formal math"
date: 2026-12-19
cite: "[[Clippings/Anthropic formal math]]"
url: https://gemini.google.com/app/30ffa1188907c7bc?hl=en-GB
labels: [clippings]
---
# Claude's proofs scale on a compiler gate, and understanding lags far behind

**Questions**
- What has Anthropic's formal math program claimed?
- How is the agent swarm set up?
- What does a machine-checked proof leave open?

**Pitch:** Ordinary agent tooling (Claude Code, subagents, a graph of theorem statements) plus Lean as the hard gate produces large machine-checked results. Machine-checked still isn't understood.

## Exec summary
- **CEO:** The headline claim, a proof of the Riemann Hypothesis from November 2026, compiles but has no readable human proof and faces at least two years of scrutiny.
- **Architect:** One coordinator, ~60 subagents, a shared graph of statements for state, and a build that fails on any unproved step.

## Concepts
- **Lean:** a proof language whose small kernel checks every step.
- **`sorry`:** a placeholder for an unproved step; the build must contain none.
- **Statement fidelity:** whether the theorem proved is the one you meant.
- **Prove2Me:** a platform that keeps theorem statements as a graph agents work through.

## Explain it to a senior engineer
Subagents explore, referee each other and read papers to check novelty. The first large run failed on
state: parallel agents duplicated or dropped lemmas until the statements moved into a shared graph.
Continuous builds enforce that nothing is left unproved, and separate tools compare the proved statement
with the intended one. That comparison is the soft spot, because the compiler can't know what you meant.

## Aha
- The proof checker says the proof is valid, not that it proves what you meant. Fidelity needs its own check.
- Failure was the method: 650 failed ideas came before the 67.2% bound.

## Learnings
- The 11-day Fermat run worked only after its state moved out of agents and into a graph of statements.
- Models declare victory early, so the gate must be a build, not a claim.
- Dead ends still paid: about 7% of the final Fermat lines came from abandoned attempts.
- Some later results disclose no human review at all.
- The strongest models used aren't released, so outsiders can't easily reproduce the runs.

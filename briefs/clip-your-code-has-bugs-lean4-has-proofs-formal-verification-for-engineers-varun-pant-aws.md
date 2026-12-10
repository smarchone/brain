---
type: brief
source: clipping
title: "Your Code Has Bugs. Lean4 Has Proofs: Formal Verification for Engineers — Varun Pant, AWS"
date: 2026-08-28
cite: "[[Clippings/Your Code Has Bugs. Lean4 Has Proofs Formal Verification for Engineers — Varun Pant, AWS]]"
url: https://www.youtube.com/watch?v=lRa9sPaMyy4
labels: [clippings]
---
# Humans own the specification; machines own the code and the proof

**Questions**
- Why can't model grading, tests or review clear agent output?
- What does formal verification prove that tests don't?
- Where does the human fit when machines write the code and the proof?

**Pitch:** Agents produce more PRs than any check can clear: model grading is probabilistic, tests cover imagined inputs, human review doesn't scale. Formal verification in Lean proves correctness for every input, which puts all the weight on the spec.

## Exec summary
- **CEO:** Provable correctness for all inputs is the way to keep mission-critical systems safe once agents outpace review.
- **PM:** Specification-driven development: people define correct behavior, machines implement and verify it.
- **Architect:** Lean is one language for code and proof; a small independent kernel checks proofs; AWS Cedar keeps semantics in Lean and ships Rust, reconciled by nightly differential tests.

## Concepts
- **Formal verification:** a machine-checked proof that code meets its specification for every input.
- **Specification:** the human-owned definition of correctness the proof targets.
- **Lean 4:** a programming language and proof assistant in one, with no translation layer between definition and proof.
- **Tactic:** a proof step, like a chess move; a closed theorem is checkmate.
- **Proof kernel:** a small, independently rebuildable checker that verifies the final proof.
- **Differential testing:** running a spec model and the production code on the same inputs and comparing outputs.
- **Strata:** an AWS effort to map any language to a common Lean-based IR.

## Explain it to a senior engineer
The agent decomposes a goal into lemmas, closes each with tactics (backtracking when a branch won't
close) and assembles one theorem; trust rests only in the small kernel that checks it, not in the agent
that wrote it. That moves the failure mode to the spec: a proof of the wrong property is still a proof.
Where production can't be Lean, Cedar keeps the reference semantics in Lean and gates the Rust
implementation on ~100M nightly differential tests; nothing ships until they agree. Proof code and
preconditions are erased at runtime.

## Aha
- None of the usual checks clear agent output: model grading is probabilistic, tests cover the inputs someone thought of, human review doesn't scale to agent throughput.
- Division of labor: humans own the specification, machines own the code and the proof; so validate the spec before anything downstream runs.
- Trust sits in a small independent kernel you can rebuild, not in the agent that wrote the proof.

## Learnings
- An AI rewrote zlib in Lean in about a week with 32,000 lines of proof.
- Proofs work like chess: tactics are moves, a theorem is checkmate, backtrack when a branch won't close.
- AWS Cedar keeps authorization semantics in Lean and ships Rust, reconciled by ~100 million differential tests nightly; nothing ships until they agree.
- Validate a spec before anything downstream runs, by human review or by testing it against real inputs.
- Strata aims to map any language to a common Lean-based IR.
- Start formal verification with your most critical code.

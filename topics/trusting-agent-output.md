---
type: topic
updated: 2026-12-10
---
# Verification

**How do I know agent work is right?** Agents make more than anyone can review, so trust moves to a
check the agent doesn't control.

## Agents shouldn't grade their own work

**Self-checks share the producer's blind spots.** Gate output on a check the producer doesn't control,
small enough to trust and rerun.

- **Lean proofs:** trust sits in a tiny proof kernel anyone can rebuild, not in the agent that wrote the proof. AWS Cedar, still shipped in Rust, gates each release on ~100M nightly tests against its Lean model. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- **Evals:** the answer key is the end state of a replayable environment, not a stored answer. Model judges count only once they match human labels, and "pass all k tries" catches agents that "best of k" flatters. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- **Second model:** a model from another lab reran a data agent's job and agreed on 194/200; every error sat in the 6 disagreements. But 4 model families shared one wrong sign, so a hand-checked slice stays mandatory. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Swarms pay off only behind a numeric gate

## Swarms pay off only behind a numeric gate

**Most swarm output is noise.** It pays off only where a machine-checkable bar throws most of it away:
each agent in its own lane, merging only if it beats main on a fixed benchmark.

- **1,000-agent swarm:** a PR merged only if it beat main on a fixed benchmark. Agents started in waves to avoid bottlenecks and ran on open-source harnesses against a self-hosted model. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Against: **The gate misses combinations.** A ten-agent run scored 34/81 on the benchmark after merging, below its own best single change (49) and one good harness alone (51). Each change beat main; together they didn't. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- **Agent orgs:** 51 trading ideas went through a 16-test gate and 1 survived to paper trading. Open-ended bookkeeping, with no pass/fail, grew into hundreds of self-made tasks. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])

## Code is cheap; defining correct is the job

**When code and proofs are cheap, the human job is the spec.** People define what correct means;
machines build and verify against it. A proof of the wrong property is still a proof.

- **Spec-first:** agents open more PRs than review can clear, so people write the spec and machines write the code and proof. An AI rewrote zlib in Lean in about a week, with 32,000 lines of proof. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- **Solo 300k-line build:** agents handled the routine parts (site, login, payments, hosting) but piled complexity onto bugs in the novel core. They didn't make the hard part easier; they made it the only part. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

## Every caught failure should become a test

**A failure fixed once can come back.** Turn every failure caught in production or review into a
permanent check, so the checks grow from real use.

- **Eval platforms:** the real value is the pipe from a flagged trace to a dataset row. A refund agent that approved a 70-day-old order becomes a regression test. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- **Data agent:** each cross-model disagreement pointed at a meaning nobody had written down, like what a credit note is. The fix was the definitions, not the models. (yours) ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Agents shouldn't grade their own work

## Tool calls must match what the user asked

**Allow-lists miss the danger in the arguments.** A hijacked agent calls tools it's allowed to call,
with the wrong intent. Check every tool call against the user's request.

- **Google's agent gateway:** it blocks a call that doesn't match the request (the user said pay $400, the call says $40,000). Judging intent is an LLM judging an LLM, still the least mature part of the stack. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])

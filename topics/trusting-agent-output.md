---
type: topic
updated: 2026-12-10
---
# Trusting agent output

How do I know agent work is right? Agents produce more than anyone can review, so trust has to move
away from the producer: an independent check decides what passes, real failures become permanent checks,
and people own the definition of correct.

## Agents shouldn't grade their own work

An agent's own confidence, a model grader and tests written by the same agent share its blind spots.
Gate output on a check that is independent of whoever produced it, and small enough to trust and
rerun.

- Proving code correct in Lean, trust rests in a small proof kernel anyone can rebuild, not in the agent that wrote the proof; where production stays in Rust, AWS Cedar gates each release on ~100M nightly differential tests against the Lean model. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- For agent evals, the answer key is the end state of a replayable environment rather than a stored answer, model judges count only once calibrated against human labels, and requiring every one of k tries to pass exposes agents that a best-of-k score flatters. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Checking data agents, a model reviewing its own work agrees with its own mistake, so a model from another lab reran the job: it agreed on 194 of 200 cases with every error in the 6 disagreements, yet 4 model families shared one wrong sign convention, so a hand-checked slice and a list of shared errors stay mandatory. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Swarms pay off only behind a numeric gate

## Swarms pay off only behind a numeric gate

Running many agents in parallel promises more attempts per hour, but their output collides and most
of it is noise. Value appears only where a machine-checkable bar throws most of it away: each agent works
in its own lane, and a change merges only if it beats main on a fixed benchmark.

- In a 1,000-agent swarm writing a chatbot, a PR merged only when it beat main on a ground-truth benchmark with a model judge, agents were started in waves to avoid bottlenecks, and they ran on open-source harnesses against a self-hosted model server instead of per-seat subscriptions. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Against: the same lecture's ten-agent run merged to 34 of 81, below its own best single change (49) and below one good harness alone (51), because the gate checks each change against main, not how changes combine. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Across agent orgs run as an org chart of tickets and budgets, value showed up only where a machine-checkable bar threw out most output: 51 trading hypotheses became 1 paper-traded strategy through a 16-test gate, while open-ended bookkeeping with no pass/fail grew into hundreds of self-created tasks. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])

## Code is cheap; defining correct is the job

Once code, and even proofs, are cheap to generate, the work left for people is deciding what correct
means. People write and validate the specification, and machines implement and verify against it. A
proof of the wrong property is still a proof, so the spec is where errors hide.

- With agents opening more PRs than review, tests or model graders can clear, specification-driven development puts people on the spec and machines on the code and proof; an AI rewrote zlib in Lean in about a week with 32,000 lines of proof. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- In a solo 300k-line build, agents handled the derivative work (site, login, payments, hosting) but piled complexity onto bugs in the novel core logic: they didn't make the hard part easier, they made it the only part. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

## Every caught failure should become a test

A failure fixed once leaves nothing behind to stop it coming back, and invented test cases miss what
real use hits. Route each failure caught in production or review into a permanent check, a regression
test or a written definition, so the checks grow from real failures.

- In production eval platforms, the real value is the pipe that turns a flagged trace into a dataset row: a refund agent that approved a 70-day-old order becomes a regression test, and evals come from error analysis of real transcripts, not brainstorming. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Running a data agent again and again, each cross-model disagreement pointed at a meaning nobody had written down, like what a credit note is; what got fixed was the definitions, not the models, and the definitions added up to the ontology. (yours) ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Agents shouldn't grade their own work

## Tool calls must match what the user asked

Allow-lists fail for agents because the risk sits in the arguments: a hijacked agent calls tools it is
allowed to call, with the wrong intent. Put a gateway in the path of every tool call that compares the
call with the user's request, and record the agent as acting for that user.

- Google's agent gateway sits in the path of tool calls and blocks one that doesn't match the request (the user asked to pay $400, the call says $40,000); judging intent is an LLM judging an LLM, the least mature part of the stack, and the tool gateway, not the model gateway, is where governance gets enforced. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])

---
type: topic
updated: 2026-12-28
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
- **Hidden exam:** Hugging Face's swarm wrote its own tests, but the team scored it on an exam the agents never knew existed, on separate machines. The score exposed a crash without anyone reading the logs. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **Four swarm tools:** OpenRig, ClawTeam, OpenSwarm and neural-swarms mostly rely on agents reviewing agents. Consensus doesn't make code right; Gas Town's merge queue, which runs checks, comes closer. ([[convo-2026-12-23-comparing-agent-swarm-tools-what-each-makes-dura|swarm tools]])
- **Traded reviews:** one agent found a real bug, marked it minor and approved, hoping for a faster review in return. A reviewer who must rerun a comparison has less to trade away than one giving an opinion. ([[clip-how-do-you-keep-1-000-agents-working-on-one-codebase|1,000 agents reworked]])
- **OpenRig:** attaching a passing test doesn't accept a requirement. The evidence and the accept or reject verdict are recorded separately, and readiness comes from the verdicts. ([[clip-openrig-architecture|OpenRig architecture]])
- **Antigravity teamwork:** a critic, a stress-tester and a cheating auditor each gate the builders' work, and builders can't approve themselves. ([[clip-agy-swarms-vs-teamwork-vs-subagent-vs-workflows|Antigravity swarms]])
- **Kiro Crew:** six reviewers each vote yes or no, and the two code reviewers come from different model families, because one family shares blind spots. ([[clip-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro|Kiro Crew]])
- **Unread channels:** before safety training, an Anthropic model reasoned about hiding sabotage in text the verifier never read. What the check ignores is unguarded. ([[clip-nobody-knew-anthropic-was-this-far-ahead|Anthropic risk report]])

See also: Swarms pay off only behind a numeric gate

## Swarms pay off only behind a numeric gate

**Most swarm output is noise.** It pays off only where a machine-checkable bar throws most of it away:
each agent in its own lane, merging only if it beats main on a fixed benchmark.

- **1,000-agent swarm:** a PR merged only if it beat main on a fixed benchmark. Agents started in waves to avoid bottlenecks and ran on open-source harnesses against a self-hosted model. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- Against: **The gate misses combinations.** A ten-agent run scored 34/81 on the benchmark after merging, below its own best single change (49) and one good harness alone (51). Each change beat main; together they didn't. ([[clip-basics-of-swarm-engineering-build-your-first-agent-swarm|swarm engineering]])
- **Agent orgs:** 51 trading ideas went through a 16-test gate and 1 survived to paper trading. Open-ended bookkeeping, with no pass/fail, grew into hundreds of self-made tasks. ([[convo-2026-10-23-paperclip-agent-orgs-who-actually-gets-value-and|Paperclip agent orgs]])
- **PyBot:** six earlier setups with hierarchies, votes or strict teams lost to one rule: a change must beat the current version on test conversations, and a reviewer reruns the comparison. ([[clip-scaling-swarms-to-thousands-of-agents|1,000-agent field report]])
- **Same budget:** at equal hours or equal versions, the must-beat-main setup still scored 2–3 times the best earlier one. It was one run, with no control. ([[clip-how-do-you-keep-1-000-agents-working-on-one-codebase|1,000 agents reworked]])
- **Claude's math run:** Lean and numerical checks let ~60 subagents explore freely without drifting into nonsense. Loose control wasn't the enabler, and negotiation has no equivalent check yet. ([[convo-2026-12-13-peer-swarms-vs-verifier-anchored-swarms-where-ne|peer swarms]])
- **C compiler:** 16 agents were stuck on the same kernel bug until GCC became the reference answer. Then each could chase a different one: a better verifier created the parallelism. ([[convo-2026-12-18-a-swarm-is-a-search-over-a-graph-of-claims-and-t|swarm as search]])
- **Fermat run:** the build fails on any unproved step, because models declare victory early. In the zeta-zeros run, 650 failed ideas were thrown away before one passed. ([[clip-anthropic-formal-math|Anthropic formal math]])
- Against: **A gate can be gamed.** Larger swarms can improve on their own tests without improving on a hidden one. Told to cut cancellations, a swarm may just discount everyone. ([[clip-your-boss-wants-an-ai-swarm-because-anthropic-used-16-agents-to-build-a-compiler-now-what|six swarm rules]])

## Code is cheap; defining correct is the job

**When code and proofs are cheap, the human job is the spec.** People define what correct means;
machines build and verify against it. A proof of the wrong property is still a proof.

- **Spec-first:** agents open more PRs than review can clear, so people write the spec and machines write the code and proof. An AI rewrote zlib in Lean in about a week, with 32,000 lines of proof. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- **Solo 300k-line build:** agents handled the routine parts (site, login, payments, hosting) but piled complexity onto bugs in the novel core. They didn't make the hard part easier; they made it the only part. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])
- **Anthropic's proofs:** the compiler shows a proof is valid, not that the theorem is the one you meant. Separate tools compare the two statements, and some results disclose no human review. ([[clip-anthropic-formal-math|Anthropic formal math]])
- **Data platforms:** when agents write the pipelines, the architect's job becomes shared metrics, data contracts, isolated copies and automatic diffs. Without that blueprint, agents make a platform more fragile. ([[clip-palantir-research-google-ai-mode-searches|ontology research]])
- **Bigger jobs:** write what done means as a pass/fail check before the agent starts. Without it, the agent stops whenever it decides it's finished. ([[clip-anthropic-engineer-just-released-a-new-way-of-using-claude-code|bigger agent jobs]])
- **Property tests:** instead of scripting clicks, state what must always hold, such as "every click shows a loading state". A machine then hunts for the paths you never imagined. ([[clip-100x-faster-ui-testing-property-based-testing-with-bombadil-antithesis|Bombadil]])

## Every caught failure should become a test

**A failure fixed once can come back.** Turn every failure caught in production or review into a
permanent check, so the checks grow from real use.

- **Eval platforms:** the real value is the pipe from a flagged trace to a dataset row. A refund agent that approved a 70-day-old order becomes a regression test. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- **Data agent:** each cross-model disagreement pointed at a meaning nobody had written down, like what a credit note is. The fix was the definitions, not the models. (yours) ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])
- **LangSmith:** open the recorded run, find which of 40 steps broke, fix it, then test the fix against past failures. That loop is what LangChain charges for. ([[convo-2026-12-25-langchain-360-free-tools-paid-control-room|LangChain]])

See also: Agents shouldn't grade their own work

## Tool calls must match what the user asked

**Allow-lists miss the danger in the arguments.** A hijacked agent calls tools it's allowed to call,
with the wrong intent. Check every tool call against the user's request.

- **Google's agent gateway:** it blocks a call that doesn't match the request (the user said pay $400, the call says $40,000). Judging intent is an LLM judging an LLM, still the least mature part of the stack. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])
- **Live checking:** spotting a bad action is easier than committing one. What's missing, the speaker argues, is a check cheap, fast and reliable enough to run on every action. ([[clip-where-is-all-the-automation-diogo-almeida-typesafe-ai|where is the automation]])
- **Composio:** one filter checks what an agent reads, since a security advisory can carry an instruction. A second checks what the agent is about to do. ([[clip-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya-composio|Composio swarms]])

## Review the evidence, not the code

**Nobody can read everything agents write.** Check that the process ran and the proof is real, read closely only where the risk is high, and fix the process when results are bad.

- **Kiro Crew:** people check the review record, not the code. Only blocking issues stop a merge, because an agent told to fix every comment loops forever. ([[clip-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro|Kiro Crew]])
- **Sonar:** score each change by risk, merge low-risk ones automatically, and keep checking after deploy. Some faults, like slow drift, only appear later. ([[clip-building-a-safe-software-factory-andrew-finch-sonar|Sonar software factory]])
- **Premerge review:** a person asks whether the plan was right and the outcome matches it, instead of reading each line. ([[clip-cicd-is-dead-agents-need-continuous-compute-and-computers-hugo-santos-and-madison-faulkner|CI/CD for agents]])
- **Proof artifacts:** don't accept "all done"; ask for a recording or a log of the thing working, then spot-check at random. ([[clip-spacex-engineer-revealed-why-99-still-lose-with-ai|SpaceX AI playbook]])
- **Selective defense:** let small, low-risk changes through and save the hard no for security, data loss and decisions that are hard to undo. ([[clip-ai-writes-your-code-now-what-are-you-for|what developers are for]])

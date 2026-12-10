---
type: topic
updated: 2026-12-10
---
# Trusting agent output

Agents produce more than anyone can review. These ideas move trust away from the producer: plain code
gathers the data, a small independent checker decides what passes, every caught failure becomes a
check, and people own the definition of correct.

## Let a script collect the data; the model only makes the call

When a model both gathers the data and decides, cost and mistakes grow with every item it touches. The
idea: let plain code fetch and shape the data and run the fixed steps, and hand the model only the
decision, returned in a form code can act on.

- Triaging hundreds of Chrome tabs, one AppleScript call returns every tab's title and URL and Claude only sorts them into keep, read later or close, instead of a DevTools MCP that summarizes tabs one costly page at a time and can't group them. (yours) ([[clip-can-chrome-devtools-mcp-group-tabs-and-get-tab-summaries|tab triage]])
- Sorting what to hand a background agent, a predictable nightly job belongs in cron and a script, because the agent costs tokens and breaks silently; the agent's best fit is judgment-heavy work and sites with no API. ([[convo-2026-10-12-grok-bot-usecases|Grok Bot]])
- Tracing OpenAI's spinouts, one former researcher argues RLHF made models good at pleasing a person in the loop, not at running unattended inside software; his decision model takes state and structured questions and returns typed choices with calibrated probabilities that code can act on. ([[clip-openai-build-tension-exit-loop|OpenAI spinouts]])
- Sizing up Docker Agent, the agent works best as a worker, not the orchestrator: the process stays in a workflow engine like Temporal, anything that must happen identically every time becomes code the agent calls, and the agent handles only the steps that need judgment. ([[convo-2026-10-11-docker-agent-runtime-for-simple-agents|Docker Agent]])

## Check agent output with something independent of the agent

An agent's own confidence, a model grader and tests written by the same agent share its blind spots.
The idea: gate output on a check that is independent of whoever produced it, and small enough to
trust and rerun.

- Proving code correct in Lean, trust rests in a small proof kernel anyone can rebuild, not in the agent that wrote the proof; where production stays in Rust, AWS Cedar gates each release on ~100M nightly differential tests against the Lean model. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- For agent evals, the answer key is the end state of a replayable environment rather than a stored answer, model judges count only once calibrated against human labels, and requiring every one of k tries to pass exposes agents that a best-of-k score flatters. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Checking data agents, a model reviewing its own work agrees with its own mistake, so a model from another lab reran the job: it agreed on 194 of 200 cases with every error in the 6 disagreements, yet 4 model families shared one wrong sign convention, so a hand-checked slice and a list of shared errors stay mandatory. ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Run many agents, but keep only work that passes an automatic test

## People define what correct means; machines write and prove the code

Once code, and even proofs, are cheap to generate, the human work left is deciding what correct means.
The idea: people write and validate the specification first, and machines implement and verify
against it. A proof of the wrong property is still a proof, so the spec is where errors hide.

- With agents opening more PRs than review, tests or model graders can clear, specification-driven development puts people on the spec and machines on the code and proof; an AI rewrote zlib in Lean in about a week with 32,000 lines of proof. ([[clip-your-code-has-bugs-lean4-has-proofs-formal-verification-for-engineers-varun-pant-aws|Lean 4 proofs]])
- In a solo 300k-line build, agents handled the derivative work (site, login, payments, hosting) but piled complexity onto bugs in the novel core logic: they didn't make the hard part easier, they made it the only part. ([[clip-5-months-building-with-ai-both-the-doomers-hype-crowd-are-wrong|DrawSolve]])

## Turn every caught failure into a test or a written rule

A failure fixed once leaves nothing behind to stop it coming back, and invented test cases miss what
real use hits. The idea: route each failure caught in production or review into a permanent check, a
regression test or a written definition, so the checks grow from real failures.

- In production eval platforms, the real value is the pipe that turns a flagged trace into a dataset row: a refund agent that approved a 70-day-old order becomes a regression test, and evals come from error analysis of real transcripts, not brainstorming. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Running a data agent again and again, each cross-model disagreement pointed at a meaning nobody had written down, like what a credit note is; what got fixed was the definitions, not the models, and the definitions added up to the ontology. (yours) ([[convo-2026-10-14-just-in-time-ontologies-cross-family-disagreemen|just-in-time ontologies]])

See also: Check agent output with something independent of the agent

## Check each tool call against what the user actually asked

Allow-lists fail for agents because the risk sits in the arguments: a hijacked agent calls tools it is
allowed to call, with the wrong intent. The idea: put a gateway in the path of every tool call that
compares the call with the user's request, and record the agent as acting for that user.

- Google's agent gateway sits in the path of tool calls and blocks one that doesn't match the request (the user asked to pay $400, the call says $40,000); judging intent is an LLM judging an LLM, the least mature part of the stack, and the tool gateway, not the model gateway, is where governance gets enforced. ([[convo-2026-10-23-agent-governance-layers-and-the-converging-agent|agent governance]])

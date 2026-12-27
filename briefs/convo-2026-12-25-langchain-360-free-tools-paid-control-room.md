---
type: brief
source: convo
title: "LangChain 360: free tools to build agents, a paid control room to run and fix them"
date: 2026-12-25
cite: "[[golden-convo/2026-12/2026-12-25-langchain-360-free-tools-paid-control-room]]"
labels: [agents, agent-runtime, platforms, competitive-analysis]
---
# LangChain gives away the way to build agents and charges to see why they fail

**Questions**
- What is LangChain now, and how does it make money?
- What does it win on, and what threatens it?
- What would leaving it cost?

**Pitch:** The frameworks are free. LangSmith, the paid part, records every run so a team can find the step that broke, fix it and test the fix.

**Context:** You asked for a 360 report on LangChain. It was one researched report with no follow-up, written by Claude, whose maker sells competing agent tools. It landed on a neutral control room for agents: a smart position whose price can't be judged, because no 2026 revenue figure is public.

## Exec summary
- **CEO:** The bet is that companies keep using more than one model, so a neutral layer stays worth paying for. The threat is model makers building the same tools in.
- **PM:** The job is "why did my agent do that?", starting at a recorded run. The gap is three frameworks and a long list of paid parts to learn first.
- **Architect:** LangGraph (runtime), LangChain (framework) and Deep Agents (harness) are layers you can drop through; LangSmith sits under them and takes traces from other frameworks too.

## Concepts
- **LangGraph:** runs an agent step by step and saves its state, so it survives crashes and can wait for a person.
- **Deep Agents:** a harness with planning, files and helper agents.
- **LangSmith:** records, scores and hosts agent runs.
- **Engine:** an agent that reads run records and proposes fixes.

## Aha
- The lock-in is history, not code: the frameworks are easy to leave, years of recorded runs are not.
- At Stripe the value was 1,000+ skills written by 100+ teams, not the agent, whose first version took a week.

## Learnings
- A team can demo an agent in a day and then can't say which of 40 steps went wrong.
- LangChain's loop: ship, record runs, find failures, fix and test, ship again.
- A neutral layer loses when one model maker's kit is enough.
- LangChain claims 7,000+ organizations on LangSmith but doesn't say how many pay.
- "Own your intelligence" has a limit: LangSmith is closed source and self-hosting needs an Enterprise contract.

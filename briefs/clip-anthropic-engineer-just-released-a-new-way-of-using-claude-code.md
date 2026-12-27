---
type: brief
source: clipping
title: "Anthropic Engineer Just Released A New Way Of Using Claude Code"
date: 2026-12-10
cite: "[[Clippings/youtube/Anthropic Engineer Just Released A New Way Of Using Claude Code]]"
url: https://www.youtube.com/watch?v=0niAU07t8cc
labels: [clippings]
---
# Agents do small jobs because we ask for small jobs; your checks decide how big you can go

**Questions**
- Why do I get less from coding agents than I could?
- How do I get an agent to plan bigger?
- What has to be in place first?

**Pitch:** Models learned human timelines and we keep handing them easy tasks. Ask for far more, divide its estimates by 30, and use what's left standing to find your real constraints.

## Exec summary
- **PM:** Addy Osmani's sign-in example shrank from three months to about two weeks, because some constraints, such as security review, were real.
- **Architect:** Write what "done" means as a pass/fail check before the agent starts. Without a check, it stops whenever it decides to.

## Concepts
- **Inherited constraint:** a step that exists only because building used to be slow.
- **Verification gap:** work nobody has a way to check yet.
- **Slop meter:** a file that logs every undo and fix; if it grows, tighten the checks.
- **Impossible list:** failed tasks, retried with clearer requests when a new model arrives.

## Aha
- Most "impossible" tasks failed because the request was unclear or uncheckable, not because the model couldn't do them.
- Divide-by-30 is a question, not a promise: it shows where the time really goes.

## Learnings
- Have a separate agent write the tests first, then ask the builder what it's missing to check its own work.
- For design, approve a quick prototype and use it as the target to match.
- When building takes less time than planning, skip the plan and compare prototypes.
- Rerun the failed list on every new model.
- The method comes to us through a channel promoting its own paid community.

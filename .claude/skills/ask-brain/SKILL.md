---
name: ask-brain
description: Ask the brain a question and get a short cited answer from what it already holds (topics › ideas › points over clippings and golden convos). Read-only. Use when the user runs /ask-brain, or asks what their brain knows, says or thinks about something, from any project.
---

# ask-brain · answer from the brain

The brain lives at `$BRAIN_REPO` (set in `~/.claude/settings.json` → `env`). If it is unset or
missing, say so in one line and stop.

```
$BRAIN_REPO/index.md            every topic and idea with its lede: the router
$BRAIN_REPO/topics/<topic>.md   ideas › points, each point citing a brief
$BRAIN_REPO/briefs/<name>.md    one per source: Questions, Aha, Learnings
```

Read-only: never write, render or commit anything in the brain.

1. **Route.** Read `index.md`; pick the 1–3 ideas (and their topics) that answer the question.
2. **Read** those ideas' points in `topics/<topic>.md`. Open a cited brief only when a point is too
   thin to answer from.
3. **Answer** for an ADHD reader: every line starts with its payoff.
   - one bold verdict line;
   - 2–5 points, each `**<case>:** claim` then `← <brief name>`;
   - `Tension:` one line if an `Against:` point or two points disagree (else omit);
   - `→ topics/<topic>.md` for more.

Use only what the brain holds: no outside knowledge mixed in. If it holds nothing relevant, say so
in one line and name the closest idea.

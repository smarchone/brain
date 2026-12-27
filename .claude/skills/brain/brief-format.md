# Brief format (ideas)

The wiki2 brief, trimmed for the brain (`brain/briefs/`). One brief per source, written once. The intro says what the
source answers, what it found and how you got there; the sections below go deeper. Changes from
`.claude/skills/insights/brief-format.md`: Questions are new and come first, STAR becomes the Context paragraph,
Highlights and Open are gone, Aha and Learnings are capped at 8 and ranked, and the ideas a brief feeds
are listed at the end of its page by `brain.py render` (derived from the topic files, not stored).

```md
---
type: brief
source: convo                     # convo | clipping
title: <the source's title>
date: <YYYY-MM-DD>
cite: "[[golden-convo/2026-12/<id>]]"
covers: ["[[<path of another file with the same content>]]"]   # optional: repeats this brief stands for
url: <clipping source url; omit for convos>
labels: [<convo labels, or clipping tags>]
---
# <a short title saying what the source found, not what it is about>

**Questions**
- <at most 5 questions the source answers, as a reader would ask them; in a convo, your own questions first>

**Pitch:** <one line: the elevator pitch of what this source found or argues>

**Context:** <convos only, one paragraph: what you were working on, the question you came with, how it
was explored, and where it landed (your words where they exist)>

## Exec summary
- **CEO:** <the business bet, or why it matters>
- **PM:** <the user, adoption, the concrete scenario>
- **Architect:** <the system shape or mechanism>

## Concepts
- **<term>:** <what it means as this source uses it, one line>

## Explain it to a senior engineer     ← only when the source has a mechanism
<3-5 lines in systems terms: components, data flow, the trade-off, the failure mode.>

## Aha
- <at most 8, most important first: a connection that clicked, a reframe>

## Learnings
- <at most 8, most important first: something concluded or understood>
```

| part | rule |
|---|---|
| Exec summary | No length limit: as long as it takes to drive the source's point home for that role, and no longer. Concise, not clipped; skip a role with nothing to say. |
| Context | Convos only. One paragraph, not four labelled lines. Ends where the convo landed. |
| Questions | At most 5, at the top, right under the title. Each is answered by at least one Aha or Learning. A convo's are the questions you asked, lightly cleaned. |
| Aha, Learnings | At most 8 each, ranked: what changes a decision or joins an idea first, product trivia last. Over 8, drop from the bottom. |

Dropped: STAR (now Context), Highlights (verbatim quotes; the raw source keeps them, via `cite`),
Open, the `(theirs)` / `(agent)` ownership marks, and the `threads:` field (the brain derives a brief's ideas from the topic files).

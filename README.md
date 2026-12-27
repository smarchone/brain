# brain

What I keep learning, kept as **topics › ideas › points** over the articles I clip and the
conversations I've had with Claude. The conversations are the ones I saved to
[golden-convo](https://smarchone.github.io/golden-convo/), where you can read each one in full; here
they're distilled and joined with everything else I've read. Each source gets a short brief; each
brief adds a point under an idea; ideas sit in topics. Every refresh records what it added, so the brain grows by small, readable
steps instead of a pile of notes.

Read it: open [`index.md`](index.md) (the whole brain in one file), or `docs/brain.html` in a browser
for the page: it opens on the newest week (an All · Week toggle scopes everything by reading date), then a Latest map of where new briefs landed, every topic and idea, and each brief in a side
panel. It works straight from `file://`.

## Layout

```
briefs/      one brief per source: questions, context, aha, learnings
topics/      the brain: each `## ` is an idea, each `- ` one brief's point (the only hand-edited source)
runs/        what each refresh added, with a short summary
weekly/      a short summary of each week's reading, with what to reopen
index.md     generated: every topic and idea
briefs.md    generated: every brief, newest added first
docs/        generated: the rendered page
brain.md     name and stance
brain.py     render and delta (plain python3, no dependencies)
```

A point is one sentence: situation → what was done or argued → how it went, then the brief it came
from. A clipping and a conversation can sit under the same idea; that cross-linking is the point.

## Building it

The `/brain` skill in [`.claude/skills/brain/`](.claude/skills/brain/SKILL.md) maintains it with
Claude Code (workflow in `SKILL.md`, formats in `brief-format.md`, `brain-format.md` and `week-format.md`). Sources live outside
this repo: clippings in the folder above it, conversations in
[golden-convo](https://github.com/smarchone/golden-convo).

| command | does |
|---|---|
| `/brain refresh [--limit N]` | brief new sources, place their points under ideas, log the delta |
| `/brain refresh full` | regroup topics and ideas, rename what isn't plain |
| `/brain week [last \| <date>]` | write the refresher of what was read that week |
| `/brain render` | regenerate `index.md`, `briefs.md` and `docs/` |

```
python3 brain.py render      # index.md, briefs.md, docs/
python3 brain.py delta       # topics/ vs git HEAD → runs/<date>.md; then fill its summary
git add -A && git commit -m "brain: refresh <date>"   # the base for the next delta
```

Conversations labeled `private` never enter the brain: no brief, no point, no citation.

Forked from [ytb](https://github.com/smarchone/ytb)'s renderer.

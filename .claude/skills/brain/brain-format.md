# Brain format

The brain is what your saves and conversations add up to: **topic › idea › point**. It reads as plain
markdown in Obsidian and renders to a local page, where each topic reads as a blog of short posts. What each refresh added lives in `runs/`, one file
per refresh, in the same terms.

```
brief ──1:n── point ──n:1── idea ──n:1── topic        brief ↔ idea is many-to-many, through points
```

Clippings and convos share one brain and one point shape. A clipping can sit beside a convo under the
same idea; that cross-linking is the point of the brain.

## References

Every point ends with one reference: the brief's file name (Obsidian resolves it) and a short label.

```
([[convo-2026-09-27-evals-mental-models|evals mental models]])
```

The label is a few words naming the source (a product, a talk, a topic), not a date. Reuse the label
the topic files already use for that brief.

## brain/topics/<topic-slug>.md

```md
---
type: topic
updated: 2026-12-09
---
# Verification

How do I know agent work is right? Agents produce more than anyone can review, so trust moves away
from the producer: plain code gathers the data, a small independent checker decides what passes, and
people own the definition of correct.

## Agents shouldn't grade their own work

An agent's own confidence, a model grader and tests written by the same agent share its blind spots.
Gate output on a check that is independent of whoever produced it, and small enough to trust and
rerun.

- For agent evals, the answer key is the end state of a replayable environment rather than a stored answer, and requiring every one of k tries to pass exposes agents that a best-of-k score flatters. ([[convo-2026-09-27-evals-mental-models|evals mental models]])
- Against: <a point that pushes back, same shape> ([[<brief>|<label>]])

See also: The model decides; scripts fetch
```

| part | shape | rule |
|---|---|---|
| **topic** (`#`, one file) | a **standard concept name**, 1–3 words in title case, then a 2–3 sentence intro that opens with the reader's question | The term a textbook chapter or wiki page would use, so it clicks without thought: "Verification", "Context Engineering", "System Design". No wordplay, questions, claims or invented phrases ("Who Checks the Agent", "Trusting agent output", "Agents shouldn't grade their own work" all fail). It answers **one question** a reader would bring ("how do I know agent work is right?"). No count limits: a topic is as big as its question. |
| **idea** (`##`) | a short post; its title is the **claim**, ≤ 8 words, striking enough to click | Can a source be **for or against** it? ("Evals" fails, "Independent verification" is a label; "Agents shouldn't grade their own work" passes.) Plain words, no coined terms ("per-unit kernel", "merge-must-beat-main"). |
| idea paragraph | the post's lede, 2–4 sentences: the problem, the claim, how it works | A newcomer understands the idea from this alone. No examples, numbers or names: those are the points. |
| point (`- `) | **situation → what was done or argued → how it went**, 1–2 plain sentences + reference | **One point per brief per idea**, merging what serves the same argument; a second only for something unrelated. Lead with the situation (the product, company or setting), never a person's name. The outcome stays implicit: no "Result:" label. |
| `(yours)` | before the reference | Only on a point that is your own idea or frame (from a convo). Everything else is unmarked. |
| `- Against:` | a point that pushes back, same shape | Always its own point. |
| `See also:` | other idea names, ` · `-separated | Optional. Use the exact idea names. |

- **One home per claim.** Each claim in a brief feeds at most one idea; a claim that fits none stays in its brief.
- **An idea can start from one brief.** It grows when another brief adds a view.
- **Same idea = same mechanism**, not the same subject. "A script collects, the model decides" and
  "the model proposes, rules decide" are both about trusting output, but they are different ideas.
- **Idea names are stable** between full refreshes. A full refresh reclusters from the points: ideas
  split, merge and get new titles freely (no 1:1 with the old ones). A delta reads a renamed idea as new.
- Plain words. Write for someone who hasn't read the source.
- Not stored: counts, dates, status. The page derives them.

## brain/brain.md

`name:` and `stance:` (one sentence: what the whole brain says). Update the stance only when it no
longer holds.

## brain/index.md (generated)

`brain.py render` writes it from the topic files: the stance, then every topic with its intro and
every idea with its paragraph and brief count. Read it before placing new points. **Never edit it.**

## brain/runs/<date>.md (the delta, generated)

`brain.py delta` writes it by diffing `topics/` against the last snapshot (`.base/`):

```md
## 2026-12-09 · 10 new briefs

briefs: [[<brief>|<label>]] · …

summary:
- <2-4 bullets: what this run changed in the brain>

### <Topic>

#### <idea> · new idea
<its paragraph>

- <the new points>

#### <idea> · pushback
- Against: <the new point>

#### <idea> · +2 briefs, now 4
- <the new points>
```

- **summary** is the one hand-written part: replace the `TODO` bullet with 2–4 plain bullets, one per
  change in understanding (a new idea, first evidence, pushback), drawn only from the points below.
  Quote idea names exactly. `render` warns while a summary says TODO.
- A point counts as new when its brief wasn't cited under that idea before, so rewording a point
  isn't news.

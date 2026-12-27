# Weekly format · `weekly/<date>.md`

A refresher of what the reader read that week, for a weekly sit-down. They already read the sources
once; the job is to bring the useful parts back fast and point to what's worth reopening. The reference
example is `weekly/2026-12-28.md`: match its shape and tone.

```md
---
type: weekly
date: <YYYY-MM-DD>
covers: [<run file names without .md>]
---
# Week of <Mon D>: what you read

<N> sources, mostly about <subject>. The headings are the takeaways. Stop there if one is already familiar.

## 1. <the takeaway, as a plain sentence>

<what was found, with the numbers that prove it; then what to do about it, if anything>

**Reopen:** [[<source path>|<short name>]], <section, timestamp or what to look for>

## Where sources disagreed
- **<the question>** <the usual answer>. <who says otherwise, and their evidence>

## If you only reopen one
[[<source path>|<title>]]
<one or two sentences on why this one>
```

## Rules

- **Don't waste attention.** 500–800 words, at most 7 takeaways, most useful first. A quiet week is
  shorter; never pad. Leave out what doesn't matter instead of listing every source.
- **Headings carry it.** Reading only the headings must give the week. Each is a full claim, not a label.
- **Plain words.** No metaphors, scene-setting, teasers, coined names or closing questions. Say what
  happened, who found it and the number. Explain a term in a few words or don't use it.
- **Group by takeaway, not by source or refresh.** Cover the breadth of the week, not one theme.
- **One Reopen per takeaway,** linking the original clipping or convo (the brief's `cite:`), not the
  brief. Open the source to name the exact section or timestamp when it has one.
- **Honest evidence.** Attribute self-reported numbers ("says it grew to"), and say when something is
  one run, one small test or an estimate. Check the numbers you use against the original source.
- **Disagreements** only when real; drop the section if there are none.

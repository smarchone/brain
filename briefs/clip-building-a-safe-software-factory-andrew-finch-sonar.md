---
type: brief
source: clipping
title: "Building a Safe Software Factory — Andrew Finch, Sonar"
date: 2026-12-10
cite: "[[Clippings/youtube/Building a Safe Software Factory — Andrew Finch, Sonar]]"
url: https://www.youtube.com/watch?v=c3Zw3I_aowU
labels: [clippings]
---
# Merge on evidence and risk, and keep checking after the merge

**Questions**
- What does a safe software factory check, and when?
- Which merges can be automated?
- Where do engineers still step in?

**Pitch:** Generating code moved the bottleneck to trust. Sonar's answer is four connected loops: before merge, after deploy, ongoing maintenance and shared knowledge.

## Exec summary
- **CEO:** The aim is "dim, not dark": less supervision, never none.
- **Architect:** Each loop feeds the next. Incidents and review findings go into a shared store that later agents read.

## Concepts
- **Evidence-based gate:** merging on proof and risk level rather than on tests alone.
- **Dim factory:** mostly automated, with people on the risky parts.

## Aha
- Some faults only exist later: slow drift and new vulnerabilities appear in code that was fine when it merged.

## Learnings
- Score each change by risk, automate the low-risk ones and send the rest to people.
- After deploy, compare logs and metrics with what the change was meant to do.
- People keep risky changes, incidents, architecture and product intent.
- Sonar sells tools for this, and the clipping holds a summary, not the transcript.

---
type: brief
source: clipping
title: "CI/CD Is Dead, Agents Need Continuous Compute and Computers — Hugo Santos and Madison Faulkner"
date: 2026-05-13
cite: "[[Clippings/youtube/CICD Is Dead, Agents Need Continuous Compute and Computers — Hugo Santos and Madison Faulkner]]"
url: https://www.youtube.com/watch?v=VktrqzQgytY
labels: [clippings]
---
# When agents flood the pipeline, checking moves inside the loop and people review intent

**Questions**
- Why does CI/CD break when agents write the code?
- What replaces the pull request?
- What do people still review?

**Pitch:** Pipelines were built for people pushing one or two changes a week. With thousands of agent changes, the merge queue behaves like a database lock, so validation has to run while the agent works.

## Exec summary
- **CEO:** Time to commit becomes the bottleneck, not writing code. One speaker runs a company selling this infrastructure.
- **Architect:** Fast, stateful checks run in the agent's inner loop, and finished work waits in a queue where a person judges plan and outcome.

## Concepts
- **Premerge queue:** finished work waiting for a check of intent against outcome.
- **Inner loop:** the edit-and-check cycle an agent repeats before submitting.
- **Multiverse:** several attempts at one plan running in parallel.

## Aha
- A merge queue at agent scale is a serialized lock: everyone waits for one writer.

## Learnings
- Cold builds and thrashing caches cost more than the tests once every agent opens branches.
- Review "is this what we asked for, and did it work?" rather than each line.
- CI doesn't disappear; it turns from a gate at the end into a check that runs throughout.

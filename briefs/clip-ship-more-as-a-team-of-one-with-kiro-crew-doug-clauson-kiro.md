---
type: brief
source: clipping
title: "Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro"
date: 2026-12-11
cite: "[[Clippings/youtube/Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro]]"
url: https://www.youtube.com/watch?v=dhlpFrzDyoU
labels: [clippings]
---
# Each jump in agent output came from removing the human from one more loop

**Questions**
- Why do most teams get only 10–20% from coding agents?
- How does one developer run 50+ sessions?
- What do people review if not the code?

**Pitch:** Bolting AI onto the old process sped up one step. The Kiro Crew team moved through five stages, each ending when a person became the glue again.

## Exec summary
- **CEO:** Amazon teams that changed how they work saw a median 4.5x, and many slowed down first.
- **PM:** Only about one in ten merged changes is a feature; the rest are tests, fixes and polish.
- **Architect:** An orchestrator agent watches for stuck work. Six reviewers each vote yes or no, two of them from different model families.

## Concepts
- **Review record:** proof that the process ran and gave the expected result; what people check instead of code.
- **Blocking issue:** a finding that must stop the merge, unlike a naming nit.
- **Subtract role:** an agent whose job is to remove code.
- **Release gate:** installing and running the product before release.

## Explain it to a senior engineer
One session, parallel sessions, memory plus schedules, an assembly line, then an orchestrator. The line
stalled on non-standard work, which software always has. An agent that fixes every review comment loops
forever, so reviews are triaged and only blockers stop a merge. Merging isn't the end: a release gate
checks core flows, with hourly and daily security passes.

## Aha
- If you are the feedback loop, you are the bottleneck.
- An assembly line fails on software because the work isn't standard; something has to judge when a small issue has become a big one.

## Learnings
- Put confidence in tests you can rerun, not in reading code: about 20% of the team's effort goes there.
- When results are bad, fix the review process instead of the single change.
- Use reviewers from different labs, since one model family shares blind spots.
- Agents add by default, so assign one to remove.
- Saying yes to features is cheap now, so protect the product's shape.

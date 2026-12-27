---
type: brief
source: clipping
title: "OpenRig vs Paperclip — how you work with the agents"
date: 2026-12-19
cite: "[[Clippings/OpenRig vs Paperclip — how you work with the agents]]"
url: https://openrig.dev/compare/paperclip
labels: [clippings]
---
# Paperclip runs agents as a company; OpenRig gives you a team you can talk to

**Questions**
- How do OpenRig and Paperclip differ?
- Which fits my project?
- How does work move between agents?

**Pitch:** Two bets on agent coordination. Paperclip puts it in tickets, budgets and approvals; OpenRig puts it in long-lived teammates you can question directly. OpenRig's own page makes the comparison.

## Exec summary
- **PM:** Choose Paperclip to monitor autonomous work from a dashboard, OpenRig to join an ongoing coding project when it helps.
- **Architect:** Paperclip wakes agents on a heartbeat to check out tickets from Postgres. OpenRig keeps coding CLIs in tmux seats with SQLite and a task queue.

## Concepts
- **Rig:** a team of coding agents with roles, conversations and assigned tasks.
- **Heartbeat:** a scheduled wake-up that makes an agent look for work.
- **Seat handover:** a fresh agent takes a role with a recap from the last one.
- **Stuck-work sweep:** a check that notices when a task stops moving.

## Aha
- The unit of work shapes the tool: a ticket gives you governance, a teammate gives you conversation.

## Learnings
- OpenRig separates a quick question (`rig send`) from work that must get done (`rig queue`).
- A queued task stays assigned until it's done, and a sweep flags stalled ones.
- Paperclip fits work that needs budgets, approvals and an audit trail.

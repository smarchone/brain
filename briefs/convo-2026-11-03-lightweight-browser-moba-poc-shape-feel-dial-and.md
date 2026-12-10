---
type: brief
source: convo
title: "Lightweight browser MOBA: POC shape, feel dial, and buildable stack"
date: 2026-11-02
cite: "[[golden-convo/2026-11/2026-11-03-lightweight-browser-moba-poc-shape-feel-dial-and]]"
labels: [product-idea, system-design, build-vs-buy, game-dev]
---
# Shrink the session, not the feel; tune the combat-strategy dial as data

**Questions**
- Can we build a lightweight Dota 2 on the web while keeping the engagement?
- What should a POC test before extending to full 5v5?
- Can we have a dial?
- What's the effort to get Dota 2's full 5v5 experience?
- Is there an existing core we can build on?

**Pitch:** A lightweight browser Dota keeps the feeling of outplaying someone with one well-timed spell in a 12-minute match, uses one combat↔strategy dial that moves only data, and has to be assembled from pieces (Colyseus + Three.js or Phaser), because no ready-made MOBA core exists.

**Context:** On a Mac and unwilling to install 70 GB of Dota 2, you wondered whether a lightweight web version could keep the engagement. Through an intuition panel you proposed a POC-then-5v5 plan, asked "can we have a dial ?", asked what Dota's full experience would take, then asked for research on existing cores. It landed on: shrink the session, not the feel; tune a combat↔strategy dial as data; and since no ready-made core exists, assemble Colyseus with Three.js or Phaser.

## Exec summary
- **CEO:** Build an original MOBA with the Dota feel, not a replica; the hook is a shared link and a friend in the lobby 10 seconds later.
- **PM:** The POC is one lane, 2v2 plus bots, four heroes; the only metric is whether a player hits "rematch" unasked.
- **Architect:** Server-authoritative Colyseus with client prediction, netcode sized for 10 players from day one, and a dial that moves time-to-kill, cooldowns, projectile speed, hitbox and map scale.

## Concepts
- **Web-lite MOBA:** 10-12 minutes, 3v3, one lane plus jungle, ~12 sharp kits, 3 build paths, in match under 20s.
- **Combat↔strategy dial:** one knob from skill-shots, fast TTK and small maps to auto-attacks, slow TTK, items and rotations.
- **TTK:** time to kill.
- **Effort tiers:** POC 2v2 (1-2 devs, 4-8 weeks) → playable 5v5 (3-5, 6-12 months) → polished 5v5 (15-30, 2-3 years) → Dota-grade depth (100+, 10+ years).

## Explain it to a senior engineer
Treat the dial as config over one sim: it changes numeric parameters, never the sync model, so the netcode is
built once for the tightest end (combat: skill-shots need sub-100ms) and the strategy end comes free. Netcode
is the missing open-source piece (no mature JS lockstep; NetplayJS rollback only), so the POC goes
server-authoritative on Colyseus with client prediction, Nakama later for accounts and matchmaking. Failure
modes: sizing sync for 4 players and tearing it down for 10, and 3D eating a month on camera, models and pathing.

## Aha
- A browser MOBA shouldn't shrink Dota; it keeps the feeling of outplaying someone with one well-timed spell in a 12-minute browser match.
- The MOBA dial ("can we have a dial ?") works as one knob moving data (time-to-kill, cooldowns, map scale), not code; if it moves netcode it's two games.
- Players feel Dota's depth (120 kits, ten years of balance), not the 5v5, so "same experience as Dota" can't be copied.
- The browser's edge for a MOBA is instant join on any Mac, so don't spend it chasing Dota's graphics.
- Let playtesters set the MOBA dial and record where they land: veterans and newcomers clustering apart reveals the audience split for free.

## Learnings
- Browser MOBA POC: one lane, 2v2 plus bots, four heroes; if 2v2 isn't fun, 5v5 won't save it.
- Measure one thing in a game POC: does the player hit "rematch" unasked?
- Design MOBA netcode for 10 players from day one; rewriting a 2v2 sync model is a tear-down.
- No ready MOBA core exists (OpenMOBA is a design doc); copied heroes and art are a legal problem.
- Ping matters more than graphics in a MOBA: skill-shots need sub-100ms latency or they feel like mud.
- MOBA effort tiers: POC 1-2 devs 4-8 weeks; polished 5v5 15-30 people 2-3 years; Dota-grade 100+ for 10+ years.
- Browser MOBA POC stack: Three.js or Phaser, Colyseus, TypeScript everywhere; Nakama only when accounts and matchmaking matter.
- Filling 10 MOBA slots fast needs bots, a project of their own; the hard parts in order are 10-player netcode, matchmaking, bot AI.

---
type: brief
source: clipping
title: "8 Tech Giants Say Change Encryption ASAP"
date: 2026-12-03
cite: "[[Clippings/8 Tech Giants Say Change Encryption ASAP]]"
url: https://www.youtube.com/watch?v=NQruQGdaxL8
labels: [clippings]
---
# Move to post-quantum crypto now, whether or not the alarm is real

**Questions**
- Why did the NSA and eight tech giants urge a move to post-quantum cryptography now?
- Is the suspected threat a quantum computer, or something else?
- What should a team actually change?
- Is the move worth making if the alarm turns out overblown?

**Pitch:** The NSA urged an immediate move to post-quantum cryptography after disclosures from frontier AI labs, eight tech giants backed it, and even if the alarm is overblown, hybrid PQ key exchange and algorithm agility are overdue.

## Exec summary
- **CEO:** Treat the migration as cheap insurance: the downside of waiting, if the speculation is right, is HTTPS, SSH and Bitcoin keys exposed.
- **Architect:** Hybrid post-quantum key exchange for TLS, an inventory of signatures, pre-shared keys for WireGuard, and algorithm agility as an architecture property.

## Concepts
- **Post-quantum cryptography (PQC):** algorithms meant to resist attacks by quantum computers.
- **Hybrid key exchange:** a classical and a post-quantum key exchange combined, so the session holds if either survives.
- **Algorithm agility:** a system's ability to swap cryptographic algorithms without redesign.
- **256-bit elliptic curves:** the curves behind HTTPS, SSH keys and Bitcoin; the suspected target.

## Aha
- Filippo Valsorda speculates the NSA's urgency points to a classical attack on 256-bit elliptic curves found with AI help, not a quantum computer.

## Learnings
- Moving to post-quantum standards is a best practice worth doing now regardless of the threat's severity.
- Post-quantum migration steps: hybrid PQ key exchange for TLS, inventory and update signatures, pre-shared keys for WireGuard, and architecture with algorithm agility.
- Official statements deny an "immediate and widespread" threat even while urging acceleration.

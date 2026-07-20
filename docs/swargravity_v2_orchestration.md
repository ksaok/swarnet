# SwarGravity v2 + Orchestration Without an Orchestrator

*Update from 2026-07-02 — supersedes swargravity_protocol.md*

---

## SwarGravity — Attraction Protocol

### Core Idea: Weight Is Mass, Not a Ballot

In voting, weight is a discrete act: you vote, votes get counted, the decision is executed. In SwarGravity, weight is a continuous physical property. Influence works continuously and passively, through field strength.

### Two Kinds of Weight

**Node weight** — physical quality: signal (SNR against calibration sources), uptime, geography, spectral coverage, closure-phase verification history. Tied to the hardware at a specific location. On a change of ownership, it can partially carry over — the hardware is the same, and the correlation history is real.

**Participant weight** — scientific judgment: proposed targets, retrospective weight from results, contributions to code and protocols. Lives with the person, and can't be transferred or sold.

### Attractor Strength

```
Field strength of a target = Σ (participant weight × total node weight they direct at the target)
```

A consequence — a natural division of labor:
- A scientist with no nodes but a track record of accurate proposals is a strong source of field
- The owner of a perfect node in a radio-quiet zone with no scientific ambitions is a powerful conduit for other people's fields

### Condensation Mechanics

- Participants emit intentions (targets), weighted by their own weight
- Nodes drift toward the strongest attractors in their vicinity
- A target that accumulates critical mass condenses a telescope
- Once the field weakens, the telescope evaporates and the nodes drift elsewhere

Decisions aren't made — they condense.

### Rich-Get-Richer Risk

Dampers: weight decay, sublinear mass growth from results. Requires modeling in a mock simulation before implementation.

### Hybrid Mode

- **Request mode** — a reserve of resources for guaranteed observations (academic partners, planned science)
- **Gravitational mode** — the rest of the network: instant reaction to transients, aggregation of distributed interest

---

## Orchestration Without an Orchestrator

A separate execution protocol (SwarFlow) is NOT NEEDED. Orchestration is an emergent property of SwarGravity + local node rules.

### What's Determined Globally (via SwarGravity)

Only the TARGET. The attractor sets a point on the sky.

### What Every Node Does Autonomously

**Pointing** — computed from the target: target + ephemerides + own coordinates = azimuth/elevation at every moment. No one commands it — the node knows the target and computes it itself. Important: pointing can NOT be a local consensus among neighbors — all nodes in the telescope must look at the same point, or the aperture falls apart.

**Frequency** — a swarm rule: listen to neighbors over LoRa, occupy uncovered parts of the spectrum. Local duplication avoidance yields globally uniform coverage.

**Role** (antenna/compute, for hybrids) — a swarm rule: lots of antennas and few compute nodes nearby — switch to correlation.

**Correlation pairs** — negotiated directly with neighbors; closure triangles are formed locally.

### What Stays Central

Only assembling the final image from visibility — but that's a consumer of data from SwarDrift, not network management.

---

## Final Protocol Stack

| Protocol | Responsible for |
|---|---|
| SwarSense | WHO — node discovery, profiles, quality assessment |
| SwarMesh | WHEN — time synchronization |
| SwarDrift | WHERE — visibility storage and transfer |
| SwarGravity | WHAT — selecting observation targets |
| — | HOW — emergent from SwarGravity + local rules |

---

## Open Gaps (Backlog)

1. **Identity and keys** — the participant↔node link, compromise, recovery. Foundation for SwarSense.
2. **Calibration as a process** — a permanent standing "telescope" with guaranteed priority on Cas A / Cyg A.
3. **Software updates** — signed releases, staged rollout, rollback. A supply-chain attack would be a network takeover that bypasses the weight-based defenses.
4. **External triggers** — ingesting GCN/VOEvent alerts as temporary powerful attractors in SwarGravity; exporting SWARNET's own detections outward.
5. **Data export** — FITS/UVFITS for CASA, a public API. Without this, "open data" is just a slogan.
6. **Onboarding** — the newcomer path: purchase → setup → linking → probation period → full node status. UX determines retention.

Priority for the MVP: identity, calibration. Implementation starts as a monolith with clear internal boundaries — splitting into separate protocols comes later.

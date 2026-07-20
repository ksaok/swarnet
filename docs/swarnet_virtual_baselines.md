# Virtual Baselines and the Observation Relay

*Addendum from 2026-07-03 — a third layer of virtualization*

---

## Virtual Baseline (UV-Track)

A baseline isn't a pair of node names — it's a vector in the UV-plane: the projection of the distance between two nodes onto the plane perpendicular to the direction of the source. As Earth rotates, each pair's projection crawls along an arc.

**Key observation:** the projections of different physical pairs, at different moments, can pass through the very same regions of the UV-plane. Pair B-C may end up exactly where pair A-B was two hours earlier.

**Virtual baseline** — a UV-track detached from any specific hardware. It's executed by different physical pairs in turn, as Earth's rotation carries their projections through the region it needs.

### What This Enables

**Filling gaps.** If a track is interrupted (a node goes offline, the source is blocked), another pair whose projection drifts through the same region continues it. The swarm's redundancy extends into UV-space: the observation doesn't degrade when nodes drop out.

**Cross-calibration via crossing points.** Two pairs that measured the same UV point at different times must get the same visibility (the source hasn't changed). A discrepancy means an instrumental error. This is a second, independent self-verification mechanic alongside closure phase — UV-track crossings act as natural checkpoints.

### A Physical Subtlety

Every pair has its own instrumental phase offset (cables, electronics). Stitching different pairs' tracks into one seamless track is only possible after calibrating out these offsets — using those same crossing points. The mechanism is self-consistent: crossing points calibrate the pairs, and calibrated pairs stitch the tracks together.

---

## Observation Relay (SWARNET Has No Horizon)

Correlation requires simultaneous reception — signals from different moments can't be correlated. But the OBSERVATION itself is handed off between clusters:

- The source sets for the Balkans — it rises for Canada
- The Balkan cluster tracks the target for 8 hours, the Canadian cluster picks it up, then Asia
- Within each window, correlation is simultaneous; the campaign itself runs continuously, 24/7

No single fixed telescope can do this — it has a horizon. A global swarm has none. The telescope behaves like a wave, traveling across the swarm, chasing the source.

Plus, inter-cluster super-synthesis: the handoff geometry shifts from day to day and month to month, so the campaign accumulates UV coverage unattainable in a single session.

---

## Three Layers of Virtualization

```
Swarm of nodes (hardware)
  → Virtual baselines (UV-tracks, detached from physical pairs)
    → Virtual telescopes (requests, detached from baselines)
```

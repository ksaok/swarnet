# Virtual Telescope Lifetimes and Commitment Mechanics

*Addendum from 2026-07-02 to SwarGravity v2*

---

## How This Works in Professional Radio Astronomy

- **Imaging** — 4-12 hours per target. Aperture super-synthesis: as Earth rotates over the course of hours, each baseline traces an arc in the UV-plane, making coverage radically denser without adding antennas.
- **Deep integrations** — hundreds of hours across sessions spanning months. Sensitivity scales as √time.
- **Monitoring** — years (pulsar timing arrays: 15+ years to detect the gravitational-wave background).
- **Transients** — reaction time of seconds to minutes, follow-up over hours to days.

Proposals are submitted per semester, and oversubscription on top-tier instruments runs 4-8x — 80% of good proposals are rejected for lack of time. This is SWARNET's main niche.

---

## The Spectrum of SWARNET Telescope Lifetimes

| Type | Lifetime | Mechanics |
|---|---|---|
| **Burst** | minutes-hours | a transient is a sudden, powerful attractor; condensation, follow-up, evaporation |
| **Session** | hours-days | a snapshot with super-synthesis from Earth's rotation |
| **Campaign** | weeks-months | periodic re-condensation on a target; integration accumulates in SwarDrift between sessions without continuously holding resources |
| **Permanent** | years | pulsar monitoring, calibration; an immortal attractor with a guaranteed resource minimum |

Super-synthesis and integration accumulation via content-addressable storage are the two places where SWARNET's architecture gets professional-grade capability for free.

---

## Commitment Mechanics (Weight Staking Without Money)

**The problem:** long projects need a stable field, but the gravitational field is volatile — interest flows toward bright, momentary targets. The tyranny of transients kills slow science.

**The solution:** a participant can stake weight on a target for a fixed term (N months). Locked weight:
- can't be redirected to another target until the term expires
- provides a stable field component for campaigns and monitoring
- may earn a boosted retrospective multiplier on success (a reward for patience)

**Consequence — two speeds at once:**
- The locked field sustains slow science (campaigns, monitoring)
- The free field reacts to transients within minutes

A professional telescope can't drop its scheduled program for a transient. SWARNET runs both speeds in parallel — no other instrument does that.

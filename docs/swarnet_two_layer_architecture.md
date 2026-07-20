# SWARNET — Two-Layer Architecture (Manifesto Addendum)

*Addendum from 2026-07-02 — supersedes and refines the "Architecture" and "Virtual Telescope" sections of the main manifesto*

---

## Two Layers

### Layer 1 — Swarm (Physical)

Nodes. Autonomous, simple, reliable. Collect IQ data, timestamp with GPS, keep a local buffer, hand over data on request. A node doesn't know what it's observing or why.

This is pure infrastructure — like roads or the power grid. Capacity without purpose.

### Layer 2 — Virtual Telescopes (Logical)

A telescope isn't hardware. It's **a request to the swarm**:

```
telescope = {nodes: [...], interval: [t1, t2], target, correlation parameters}
```

- Created instantly, lives as long as needed, disappears without a trace
- Dozens of telescopes run at once on the same nodes
- The same raw data → different instruments, retrospectively

This is virtualization: the swarm is bare metal, telescopes are instances.

---

## Auto-Balancing: Resolution vs. Resources

Every virtual telescope faces a tradeoff:

- More baselines → higher resolution and sensitivity → more computation and traffic
- Fewer baselines → a fast, cheap result → a coarse image

**The scheduler solves an optimization problem:** hit the target resolution with the smallest possible set of baselines.

Mechanism:
1. Knows the observation's target resolution
2. Knows current UV coverage and node availability (who's free, who's busy with other telescopes)
3. Greedily picks the baselines with the highest contribution to UV coverage per unit of compute cost
4. Recomputes dynamically when nodes drop out or join

Not all baselines are equally useful — the valuable ones fill gaps in the UV-plane rather than duplicate existing coverage. This is a classic budgeted-coverage problem — NP-hard in general, but greedy heuristics get close to optimal.

---

## Consequence for the Evolutionary Model

Resource competition among swarms gets a concrete mechanism: swarms compete for nodes through the scheduler. The fitness of an observing program is expressed as priority in resource allocation.

Evolution stops being a metaphor — it's literally a scheduling algorithm.

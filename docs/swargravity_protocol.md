# SwarGravity — Attraction Protocol

*Concept from 2026-07-02 — the third protocol in the SWARNET stack*

---

## The Problem

Where do virtual telescopes come from? Three options:

1. **Request service** — people formulate requests, a scheduler executes them. Works, but requires prioritization = committees.
2. **Vote → telescope** — the community votes, a telescope is assembled for the target. Representative democracy with auto-execution. Centralized decision, distributed execution.
3. **Emergent condensation** — telescopes self-assemble. SwarGravity.

The MVP starts with option 2. SwarGravity is the target architecture, designed into the protocol from the start.

---

## Core Idea: Weight Is Mass, Not a Ballot

In voting, weight is a discrete act: you vote, votes get counted, the decision is executed. It needs a procedure and a moment of decision.

In SwarGravity, weight is a continuous physical property. Nodes with more weight create a stronger attraction field for their preferences. Influence works continuously and passively.

---

## Mechanics

- Every node emits a preference vector (the targets its owner supports). Emission strength = the node's weight.
- Free resources on neighboring nodes sense the combined field and drift toward the strongest attractors in their vicinity.
- A target whose total attracted mass crosses a critical threshold condenses a telescope — like a star forming from a gas cloud.
- The observation lives as long as the field holds. If weight is redirected to other targets, the field weakens, the telescope evaporates, and nodes drift elsewhere.

No voting as an event. No tallying. Decisions aren't made — they condense.

---

## Integration with Retrospective Weight

A target produced a scientific result — everyone who held weight on it gains mass, and their future preferences pull harder. Scientific judgment literally increases a participant's gravity.

---

## Natural Capture Resistance

- Condensing a planetary-scale telescope requires distributed support: the baselines need to be global, while one whale's field is local.
- The weight cap and geographic diversification work as before.

## Known Risk: Rich-Get-Richer

A positive feedback loop: mass → result → mass. Dampers:
- weight decay (already in the model)
- possibly sublinear mass growth from results (square root, not linear)

Requires modeling in a mock simulation before implementation.

---

## Two Operating Modes (Hybrid)

- **Request mode** — part of the network's resources is reserved for guaranteed observations (for academic partners, planned science). Predictability.
- **Gravitational mode** — the rest of the network lives in the field. Instant reaction to transients, aggregation of distributed interest, self-cleanup of dead targets.

---

## Protocol Stack

| Protocol | Responsible for |
|---|---|
| SwarMesh | WHEN — time synchronization |
| SwarDrift | WHERE — visibility storage and transfer |
| SwarGravity | WHAT — selecting observation targets |

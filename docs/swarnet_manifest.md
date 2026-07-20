# SWARNET

## Synthetic Wide Aperture Radio NETwork

*A planetary-scale distributed radio telescope, built by volunteers*

---

### The Problem

Radio astronomy is one of the most information-rich fields of science. Radio waves carry information about the structure of galaxies, pulsars, solar activity, dark matter. But professional radio telescopes cost billions of dollars, take years to build, and are accessible to only a handful of people.

Amateurs are locked out of real science. All that's left to them is watching — not participating.

---

### The Idea

A single radio node at $200-300 is just noise. A thousand such nodes, synchronized and correlated, is a telescope the size of a planet.

SWARNET is a distributed network of amateur radio nodes that uses interferometry to create a synthetic aperture at planetary scale. Each node is autonomous and unaware of the others. Aperture, wide observation bandwidth, and computing power arise emergently — like the collective vision and intelligence of a swarm.

The higher the node density, the more precise the synchronization. The wider the geography, the higher the resolution. The more nodes with different frequencies, the wider the combined observation bandwidth. The system improves itself simply by growing.

---

### Two Dimensions of the Project

SWARNET is not just a technology project. It is simultaneously a social experiment.

**Technological dimension** — a planetary-scale distributed radio telescope built from cheap amateur nodes.

**Social dimension** — testing a hypothesis: can a self-governed scientific community be built where the quality of decisions is determined by real contribution rather than money, status, or the loudness of one's voice.

Radio astronomy is an ideal proving ground. The result is objectively measurable. There is no politics or ideology. The sky is the same for everyone. If it works, it's proof of a model that can be applied more broadly.

---

### How It Works

#### Three Node Types

**Antenna Node** — a 1-3m dish, SDR receiver, single-board computer, GPS-disciplined oscillator, UWB/LoRa SX1280 module. Collects signal in its own frequency range, writes data with precise timestamps, synchronizes with neighbors. It doesn't know what it's observing — it just writes its slice of spectrum, which becomes science at the swarm level.

**Compute Node** — an ordinary computer or server. Doesn't collect signal — receives data from antenna nodes and correlates it. Can be set up in an apartment, a data center, a university. A gamer with a powerful GPU is an ideal compute node.

**Hybrid Node** — antenna + compute in one. For advanced participants.

No room for a dish — contribute compute. No powerful computer — contribute an antenna. Both contributions are equally valuable to the network.

---

#### Spectral Coverage — Emergent Wide Bandwidth

Professional VLBI systems require gigabit links because each station records a wide band — hundreds of MHz or even GHz. The Event Horizon Telescope physically shipped data on hard drives by plane — the internet wasn't fast enough.

SWARNET solves this differently. Each node records a narrow band — 1-2MHz, about 2MB/s, which ordinary home internet handles fine. But different nodes are tuned to different frequencies. A thousand nodes with different settings cover gigahertz combined.

Wide observation bandwidth arises not from expensive hardware but from swarm coordination — an aperture, only in the frequency domain.

Correlation runs as a stream — data is processed on the fly in small chunks, and results are transmitted immediately. Raw data is never routed across the whole network. Reliability comes from redundancy — if one cluster drops out, the other nine keep working.

**Coverage-gap map is two-dimensional:**

- Geographic gap — where nodes are missing
- Spectral gap — which frequencies aren't covered

The system signals not only where to place a node but also what frequency to tune it to. A node closing a spectral gap carries higher weight. A cheap $30 narrowband SDR is a full-fledged network participant.

---

#### Synchronization — Three Tiers

Timing precision is the key parameter for interferometry. SWARNET solves it without expensive atomic clocks:

**GPS (~100ns)** — a global time scale. Every node on the planet is tied to a single time source independently. Removes systematic errors between clusters. A Serbia–US baseline works without any additional synchronization between them.

**UWB DW1000/DW3000 (~0.14-3ns)** — local synchronization between neighbors up to 300m apart. Two orders of magnitude more precise than GPS. For dense urban clusters.

**LoRa SX1280 (~3ns, up to several km)** — local synchronization over longer distances. The same Semtech chip used by Meshtastic — potential compatibility in the future.

Residual synchronization errors are compensated by calibration against known point sources (quasars, pulsars) and averaging over long observation intervals.

---

#### Data Transfer

```
Antenna Node  →  raw data (2MB/s)  →  Compute Node
Compute Node  →  visibility (correlation results)  →  SwarDrift
SwarDrift     →  content-addressable storage  →  global pool
Metadata      →  SwarMesh (LoRa/UWB)   →  no internet required
```

Raw data is never carried across the whole network — only between an antenna node and its nearest compute node. Correlation results (visibility) are orders of magnitude smaller than raw data.

**Storage savings:**

| | Volume |
| --- | --- |
| Raw data, 1000 nodes | ~7TB/hour |
| Visibility (200 channels) | ~600GB/hour |
| After deduplication | substantially less |

Deduplication is built into the protocol — if a visibility value matches one already stored, only the hash and delta are kept. Stationary sources observed repeatedly take up minimal space. Variable sources and transients — the most scientifically valuable — are stored in full.

---

#### Correlation and the Visibility Database

**Baseline is the atomic unit of computation.**

Visibility for each pair of nodes is computed once and cached with a cryptographic hash. Repeated observations of the same pair on the same patch of sky pull the result from cache.

Different images can be built from cached visibilities by combining different subsets of baselines — the same raw data yields different scientific results without recomputation.

**Visibility graph** — a content-addressable store where each record contains:

- Hash of the node pair + time interval
- Correlation result (visibility)
- Cryptographic signatures of both nodes
- References to closure-phase triangles for verification

**Precision scaling** — a tradeoff between accuracy and time. More baselines in an observation means higher precision but more time. Fewer baselines means a faster result but lower precision. Managed dynamically depending on the scientific task.

**Parallel observations** — different swarms use different subsets of baselines simultaneously. Resources are allocated dynamically across observations.

---

#### Self-Verification — Built Into the Protocol

SWARNET verifies its own data without an external reference.

**Method 1 — random baseline subsampling:**
Every observation is automatically computed on two independent random subsets of baselines. Each subset builds its own image independently. The degree of agreement is a quantitative data-quality metric, published alongside the results.

**Method 2 — closure phase:**
The algorithm specifically constructs the observing strategy so that baselines form closed triangles ABC. The sum of phases around a closed triangle must equal zero:

```
φ_AB + φ_BC + φ_CA = 0
```

A deviation from zero signals an error, localized to the faulty leg of the triangle. Verification becomes a continuous property of the network rather than a one-off check.

This addresses the main skepticism from the academic community — "how do you know this isn't an artifact." Two independent sub-swarms produced the same result with probability X — a language academics understand and respect.

Professional telescopes use closure phase after the fact as a calibration tool. SWARNET builds it into the protocol as continuous self-verification. This is an architectural advantage that professional systems don't have.

---

### Architecture — an Evolving Ecosystem

SWARNET isn't just a network — it's a living system with evolutionary dynamics at every level.

#### Three Levels of Abstraction

**Hardware level — the swarm**
An individual node knows nothing about the global picture. It writes its slice of spectrum with a timestamp, synchronizes with its neighbors, and hands data to the nearest compute node. Synthetic aperture and wide bandwidth arise emergently — like collective vision from thousands of blind sensors.

**Swarm level — organisms**
Nodes dynamically form swarms — subnets working toward a single scientific goal. A single node can belong to several swarms at once. The network works toward many goals in parallel. Swarms compete for nodes as a limited resource.

**Ecosystem level — evolution**
Swarms evolve. A successful swarm attracts more nodes. An inefficient one dies out. No one manages this process centrally.

| Evolution | SWARNET |
| --- | --- |
| Population | Swarms |
| Fitness | Scientific result |
| Selection | Nodes flow toward successful swarms |
| Mutation | New goals, new configurations |
| Inheritance | Successful observation parameters get copied |

The fitness function is set by the community through weighted democracy. The system optimizes for collective scientific priorities — not for the interests of a committee or a sponsor.

---

### Governance — Weighted Democracy

SWARNET is governed by its community through a weighted voting system. A participant's influence is determined by their real contribution.

**Antenna Node weight:**

- Signal quality — SNR, noise temperature, stability
- Geography — uniqueness of position, geographic coverage gap
- Spectrum — closed spectral gaps in undercovered ranges
- Uptime — long-term reliability
- Upgrades — active investment in hardware improvements

**Compute Node weight:**

- Computing power
- Uptime
- Correlation quality

**Retrospective weight:**
If a proposed or supported target produced a scientific result, the participant gains weight. The one who proposed the target gains more; supporters gain less. The system naturally selects for people with long-term thinking and real scientific judgment.

**Weight decay** — old merits gradually lose value. The system stays open to new participants.

**Weight grants influence exclusively within the project.** It is neither money nor external status. A natural filter — the system attracts only those who care about the science.

**Founders' weight** — high at the start, decays exponentially. Half-life ~18 months. After 5 years, ~10% of the initial value. The system doesn't remember who founded it — only what you've done recently.

---

### SWARNET vs. Professional Telescopes

The standard question: can a network of $300 amateur dishes compete with a billion-dollar telescope?

Answer: not compete — complement. And in some tasks, outperform.

#### Where SWARNET Wins

**Angular resolution** — determined by the baseline between the farthest nodes. A planetary-scale baseline gives resolution better than any single telescope in the world. Physics is on the swarm's side.

**Continuous whole-sky monitoring** — no professional telescope can look everywhere at once. Observing time is divided among hundreds of research groups, with queues years long. SWARNET watches the whole sky 24/7, with no queues and no committees.

**Spectral coverage** — the swarm simultaneously covers ranges that are unavailable to professional systems in parallel.

**Reliability** — the swarm doesn't fail as a whole. One cluster drops out, nine keep working. Reliability arises emergently from quantity, not from the quality of any single node. A thousand cheap, unreliable nodes are more reliable than one expensive, perfect one.

**Flexibility** — instant retargeting of the whole network to a new goal. A gamma-ray burst, a solar flare, an unexpected transient — the swarm reacts immediately.

**Built-in self-verification** — every observation is automatically verified by two independent subsets of baselines and by closure-phase triangles. Professional telescopes have no equivalent mechanism built into their protocol.

**Cost** — a planetary radio telescope for the price of a used car per participant.

#### Where Professional Telescopes Win

**Single-node sensitivity** — the 500-meter FAST dish collects signal that a thousand two-meter dishes can't match combined. Aperture physics is unforgiving for faint point sources.

**High frequencies** — millimeter and submillimeter bands require professional hardware, cryogenic amplifiers, and ideal atmospheric conditions.

**Deep pointed observations** — when you need to stare at one point for a very long time at the sensitivity limit, a professional telescope is irreplaceable.

#### Conclusion

SWARNET and professional telescopes aren't competitors — they're partners. A professional telescope looks deep at one point. SWARNET looks wide at the whole sky at once.

SWARNET finds interesting objects and events — professional telescopes study them in detail. It's a natural division of labor that strengthens both.

---

### Capture Resistance

**Weight is tied to physical contribution** — it can't be bought without real hardware.

**A cap on any single participant's weight** — no more than X% of the network's total weight.

**Geographic diversification** — nodes in the same region have diminishing marginal value.

**A change of ownership resets history** — a purchased account gets the hardware without the reputation.

**A time barrier** — weight accrues slowly, so a fast takeover is impossible.

**Closure-phase verification** — fake nodes are exposed through inconsistencies in correlations.

---

### Engagement Roadmap

Participation psychology needs constant reinforcement — not just big discoveries, but a continuous stream of small wins.

#### Phase 1 — Drive (0-6 months, 10-50 nodes)

People join for the idea. Novelty, belonging, "I'm part of something bigger."

Milestones: first signal, first correlation, first image of the Sun. All already known to science — but for participants, it's a personal win.

#### Phase 2 — First Achievements (6-18 months, 50-200 nodes)

Milestones amateur astronomy hasn't done before: the first interferometric image from an amateur network, 30 days of continuous pulsar monitoring, solar-flare localization by triangulation.

Draws in a new wave — serious enthusiasts who care about the result.

#### Phase 3 — Real Science (18-36 months, 200-1000 nodes)

Things professionals can't do: continuous whole-sky monitoring, transient detection, measurements professionals skip because their time is too expensive. First preprint.

#### Phase 4 — Publication (36+ months, 1000+ nodes)

A paper in a peer-reviewed journal. A turning point — SWARNET becomes a legitimate scientific instrument. Influx of academic partners, grants, a new wave of participants.

**Between phases — a constant stream:**

- Weekly observation digest
- Real-time network map
- Personal stats for every participant
- Node leaderboard by quality and geography

---

### Virtual Telescope

Every node keeps a local buffer of raw IQ data. Correlation doesn't run in real time — it runs on demand: pick any nodes, any time interval, and compute visibility after the fact.

This turns SWARNET from an observing instrument into an **archive of raw radio data** from which virtual telescopes of any configuration can be constructed retrospectively. Data doesn't die after the observation — it lives on and gets reused with new algorithms, new node pairs, new scientific questions.

**Multi-tier buffer on every node:**

```
Hot buffer   — last 24-48 hours, SSD, fast access
Warm buffer  — last 30 days, HDD
Cold archive — selected observations kept forever, by community decision
```

Each participant chooses how much to store. Store more — gain more weight in the system — enable more scientific opportunities for the whole network.

**Alternative model — storage on demand:**

Nodes keep raw data in a short buffer (24-48 hours). Virtual telescopes request the nodes and intervals they need, compute visibility, and save the result to SwarDrift. After successful correlation, the raw data is deleted — only what was requested is kept. Processing priority becomes a separate dimension of weighted democracy — the community votes not only on observation targets but also on which data to correlate before the buffer is cleared.

---

### Protocols

**SwarMesh** — the time-synchronization protocol. Runs over UWB and LoRa SX1280. Decentralized, requires no central time server. Developed as an independent open standard.

**SwarDrift** — the protocol for transferring and storing visibility. A content-addressable store with built-in deduplication and cryptographic verification. Built on Delay-Tolerant Networking principles — data reaches its destination even over an unstable connection. Every record is addressed by hash; identical visibilities are stored once; repeated observations reuse the cache.

---

### Data

All data is open and free for everyone. No exceptions.

No monetization inside the system. Money inside the protocol destroys motivation — it attracts the wrong people, and the system optimizes for something other than science.

---

### Sustainability

SWARNET doesn't need money to exist:

- Correlation — distributed, computed by the nodes themselves
- Data storage — held by participants, deduplicated
- Synchronization — via GPS, UWB, and LoRa, with no central server
- Development — open source, community-driven

A system that doesn't depend on funding can't be shut down. This is a deliberate architectural decision.

Selling ready-made nodes is a separate business outside the protocol. Want to build your own — full documentation is open.

---

### First Targets

- **Galactic hydrogen mapping** — the 21cm line; every node contributes to the global map
- **Solar flares and CMEs** — real-time monitoring, localization by triangulation
- **Pulsar monitoring** — bright pulsars are accessible to small antennas
- **Meteor showers** — radio-signal reflection off meteor trails
- **Transients** — fast radio bursts, localization and monitoring

---

### Who It's For

Volunteers, radio amateurs, tech geeks, gamers, scientists, observatories, educational institutions, governance researchers.

**Volunteers** — set up a node, become part of a planet-sized telescope, vote on scientific targets in proportion to your contribution.

**Radio amateurs and tech geeks** — real science, an open protocol, interesting technical problems.

**Gamers and server owners** — a compute node, participation without a dish.

**Scientists and observatories** — access to global network data, the ability to propose scientific targets, publications with real results.

**Educational institutions** — a living tool for teaching radio astronomy, interferometry, and distributed systems.

---

### Ecosystem and Future Integration

#### Meshtastic

Meshtastic is a global LoRa-based mesh network with thousands of nodes worldwide. An open protocol, an active community — exactly the audience building SWARNET.

- **Now** — Meshtastic for service messages between nodes without internet
- **Mid-term** — existing Meshtastic nodes on SX1280 become synchronization points
- **Long-term** — extending the Meshtastic protocol with precise timestamps as an open-source contribution

#### SwarMesh and SwarDrift as Open Standards

The principles built into SWARNET apply beyond radio astronomy. Distributed sensor networks, ocean research drones, atmospheric monitoring — anywhere a swarm of autonomous devices needs precise time coordination and verifiable data without central control.

SwarMesh and SwarDrift as protocols, and SWARNET as their first implementation, form the basis for a broader ecosystem of distributed scientific instruments.

---

### Status

The project is at the concept stage. Website: **swarnet.org**. Repository: **github.com/SWARNET/swarnet**.

Looking for first participants, scientific partners, and enthusiasts ready to set up the first nodes.

---

*SWARNET — Synthetic Wide Aperture Radio NETwork*
*SwarMesh — synchronization protocol*
*SwarDrift — data transfer and storage protocol*
*Swarmer — a network participant*

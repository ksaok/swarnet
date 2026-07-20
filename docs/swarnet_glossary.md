# SWARNET — Glossary

*From signal to image. Version 2026-07-02.*

---

## Signal and Reception

**IQ samples** — a way of recording a radio signal as a pair of numbers (I and Q) at each moment in time. Together they form a complex number that carries both the amplitude and the phase of the wave.

**Amplitude** — the "swing" of an oscillation. How strong the signal is.

**Frequency (f)** — the number of oscillations per second. Hertz. The hydrogen line is 1.42 GHz.

**Phase (φ)** — where in its cycle an oscillation currently sits. An angle on the unit circle. The carrier of geometric information in interferometry.

**Wavelength (λ)** — the distance a wave travels in one cycle. λ = c/f. For 1.42 GHz — 21 cm.

**Bandwidth** — the width of the slice of spectrum a receiver records. An RTL-SDR does ~2 MHz.

**SDR** — Software Defined Radio. A receiver where all signal processing after digitization is done in software.

**LNB** — Low-Noise Block. A low-noise amplifier/converter on the antenna, the first stage to amplify the faintest signal from the sky.

**Noise temperature** — a measure of a receiver's intrinsic noise, expressed in kelvins. Lower is better.

**SNR** — signal-to-noise ratio. The primary metric of reception quality.

**RFI** — Radio Frequency Interference. Interference: WiFi, LTE, microwave ovens. Enemy #1 of urban nodes.

---

## Interferometry

**Baseline** — the vector between two antennas. The baseline length determines resolution.

**Delay (τ)** — the difference in arrival time of the same wavefront at two nodes. Depends on the geometry of the baseline relative to the source.

**Correlation** — multiplying the signals of two nodes and averaging. Pulls the common part — the source signal — out of two noise streams, along with the phase difference between the nodes.

**Visibility** — the correlation result for one pair: a single complex number (amplitude + phase) per averaging interval. The atomic unit of SWARNET data.

**UV-plane** — the space of all possible baseline projections. Every node pair, at every moment, is a point (u,v). The set of visibilities in the UV-plane is the Fourier transform of the sky image.

**Van Cittert–Zernike theorem** — the foundation: a source's brightness distribution and its visibility are related by a Fourier transform. This is what makes it possible to reconstruct an image from correlations.

**Fourier transform** — the mathematical mapping between "signal over time" and "composition by frequency" (or "image" ↔ "spatial frequencies"). The core tool.

**Spatial frequencies** — the "frequencies" of an image: low = large-scale structure, high = fine detail. Short baselines measure low spatial frequencies, long baselines measure high ones.

**Angular resolution (θ)** — the smallest angle between details a telescope can distinguish. θ = λ/B, where B is the baseline.

**Sensitivity** — the ability to detect a faint source. Grows with antenna area and with the square root of integration time.

**Aperture synthesis / super-synthesis** — building a large virtual aperture from many small antennas; as Earth rotates over the course of an observation, each baseline traces an arc in the UV-plane, densifying coverage for free.

**VLBI** — Very Long Baseline Interferometry. Interferometry with independent recording at each station and correlation after the fact.

**Fringe / fringe search** — the interference pattern; searching for the delay at which correlation is maximized. This is how unknown clock offsets are found.

**Closure phase** — the sum of visibility phases around a triangle of nodes: it must equal zero. Errors from individual nodes cancel out around the loop. The basis of self-verification.

**Dirty image** — the "dirty" picture: the result of an inverse Fourier transform from incomplete UV coverage.

**CLEAN** — an iterative deconvolution algorithm: find the brightest peak, subtract its contribution, repeat. Turns a dirty image into a faithful map of the sky.

**Calibration** — measuring and subtracting instrumental and atmospheric errors using a source with known properties.

**Integration** — accumulating signal over time to improve sensitivity.

**Coherence** — maintaining a predictable phase over time. Oscillator phase noise destroys coherence and limits useful integration time.

---

## Synchronization

**GPSDO** — GPS-Disciplined Oscillator. A quartz oscillator continuously steered by GPS. ~100ns absolute accuracy, stable frequency.

**PPS** — Pulse Per Second. A one-second pulse from a GPS module, the reference "tick" for timestamps.

**Jitter** — random wander in delay/timestamps. Systematic error can be subtracted out; jitter can only be averaged away.

**Phase noise** — fast random drift in an oscillator's phase. The main technical risk for cheap nodes.

**UWB** — Ultra-Wideband radio. Nanosecond-level timestamp accuracy, range up to ~300m.

**LoRa SX1280 ranging** — measuring distance/time between LoRa modules with ~ns accuracy over kilometers.

---

## Sources

**21cm hydrogen line (HI)** — emission from neutral hydrogen at 1420 MHz. Maps the structure of the Galaxy. Target #1 — accessible from day one with a single node.

**Cas A, Cyg A** — Cassiopeia A (a supernova remnant) and Cygnus A (a radio galaxy). The brightest radio sources in the sky, standard calibrators.

**Pulsar** — a spinning neutron star, a radio beacon with the precision of an atomic clock.

**Transient** — a short-lived event: a flare, a burst. Requires fast reaction.

**FRB** — Fast Radio Burst. Millisecond radio bursts from other galaxies, of unclear origin.

**CME** — Coronal Mass Ejection from the Sun. Space weather: a threat to satellites and power grids.

**Quasar** — the extremely bright core of a distant galaxy. Point-like and stable — an ideal VLBI phase calibrator.

---

## SWARNET Architecture

**Antenna / Compute / Hybrid Node** — node types: collects signal / computes correlations / does both.

**Swarm (layer 1)** — the physical infrastructure of autonomous nodes. Capacity without purpose.

**Virtual telescope (layer 2)** — not hardware, but a request: a subset of nodes + an interval + a target. Condenses, runs, evaporates.

**SwarSense** — the WHO protocol: node discovery, profiles, network-assessed quality (not self-declared).

**SwarMesh** — the WHEN protocol: three-tier time synchronization (GPS + UWB + LoRa).

**SwarDrift** — the WHERE protocol: content-addressable storage of visibility with signatures and deduplication.

**SwarGravity** — the WHAT protocol: target selection through an attraction field. Weight = mass, telescopes condense around attractors.

**Content-addressable storage** — storage where a data's address is its hash (as in Git/IPFS). Deduplication and immutability, for free.

**Node weight / participant weight** — the physical quality of hardware at a location / a person's scientific reputation. Attractor strength = their product.

**Retrospective weight** — a weight gain awarded for targets that produced a scientific result. A reward for good judgment.

**Commitment / staking** — locking weight onto a target for a fixed period. Protects slow science from the tyranny of transients.

**Emergence** — system properties (aperture, bandwidth, reliability) arising that no single element possesses.

**Swarmer** — a network participant.

# SWARNET Learning Roadmap

A knowledge map for understanding and building a distributed radio telescope.
You don't need to know it all — the team covers different areas. But it helps the founder to have a general understanding of each.

---

## 1. Mathematics

### 1.1 Complex Numbers
The foundation for IQ signals and the visibility function.

**Books:**
- Needham, *Visual Complex Analysis* — the best geometric introduction, no tedium
- Schaum's Outline: Complex Variables — a problem book

**Online:**
- 3Blue1Brown, "Imaginary numbers are real" (YouTube) — a visual explanation in 30 minutes

**Exercises:**
- Multiply two complex numbers geometrically
- Explain what phase means using the unit circle

---

### 1.2 Fourier Transform
The central tool of all signal processing and interferometry.

**Books:**
- Bracewell, *The Fourier Transform and Its Applications* — a classic, covers everything
- Körner, *Fourier Analysis* — mathematically rigorous but readable

**Online:**
- 3Blue1Brown, "But what is the Fourier Transform?" (YouTube) — the best visual explanation
- Paul Bourke, Fourier Transform tutorial — practical, with code

**Exercises:**
- Write an FFT from scratch in Python
- Apply the FFT to an audio file and find its main frequencies
- Explain the Nyquist theorem

---

### 1.3 Linear Algebra
Correlation matrices, image reconstruction.

**Books:**
- Strang, *Introduction to Linear Algebra* — the standard, excellent
- Strang, *Linear Algebra and Its Applications* — more applications

**Online:**
- MIT 18.06 (Gilbert Strang, YouTube/OpenCourseWare) — a full free course
- 3Blue1Brown, "Essence of Linear Algebra" (YouTube)

**Exercises:**
- The problem set for the MIT 18.06 course

---

### 1.4 Probability Theory and Statistics
Noise, averaging, confidence intervals, data-quality estimation.

**Books:**
- Jaynes, *Probability Theory: The Logic of Science* — a deep Bayesian perspective
- DeGroot & Schervish, *Probability and Statistics* — a classic textbook

**Online:**
- Khan Academy Statistics — a basic level
- StatQuest (YouTube) — visual, clear

---

### 1.5 Graph Theory
The architecture of the baseline network, closure-phase triangles, routing.

**Books:**
- Diestel, *Graph Theory* — freely available online, rigorous
- Sedgewick & Wayne, *Algorithms* (the graphs section) — practical, with code

**Online:**
- Coursera: Graph Theory (UC San Diego) — a good practical course
- Algorithms Part II (Sedgewick, Coursera) — graph algorithms

---

## 2. Physics

### 2.1 Electromagnetism
Waves, polarization, antennas — the physical foundation of everything.

**Books:**
- Griffiths, *Introduction to Electrodynamics* — the best introductory textbook
- Hayt & Buck, *Engineering Electromagnetics* — the engineering angle

**Online:**
- MIT 8.03 Physics III: Vibrations and Waves (OpenCourseWare)
- Walter Lewin's electromagnetism lectures (YouTube)

---

### 2.2 Radio Physics and Antenna Theory
Radiation patterns, noise temperature, gain, losses.

**Books:**
- Balanis, *Antenna Theory: Analysis and Design* — the industry standard
- Kraus, *Radio Astronomy* — a classic, specific to our task
- Pozar, *Microwave Engineering* — microwave circuits and components

**Online:**
- Antenna Theory (antennatheory.com) — a free online textbook
- ARRL Antenna Book — practical, for radio amateurs

---

### 2.3 Radio Astronomy
Sources, observing techniques, calibration.

**Books:**
- Wilson, Rohlfs & Hüttemeister, *Tools of Radio Astronomy* — the main textbook on the subject
- Burke, Graham-Smith & Wilkinson, *An Introduction to Radio Astronomy* — more accessible
- Condon & Ransom, *Essential Radio Astronomy* — free online on the NRAO site

**Online:**
- NRAO Essential Radio Astronomy (ERA) — a free online course with exercises
- coursera.org: Radio Astronomy (various universities)

---

### 2.4 Interferometry and VLBI
The specifics of distributed telescopes.

**Books:**
- Thompson, Moran & Swenson, *Interferometry and Synthesis in Radio Astronomy* — the bible of interferometry, 3rd edition free online
- Taylor, Carilli & Perley (eds.), *Synthesis Imaging in Radio Astronomy II* — free online

**Online:**
- NRAO Synthesis Imaging Workshop materials — lectures and exercises
- Event Horizon Telescope collaboration papers — real science

---

## 3. Digital Signal Processing (DSP)

### 3.1 DSP Fundamentals
FFT, filters, spectral analysis.

**Books:**
- Proakis & Manolakis, *Digital Signal Processing* — a classic textbook
- Smith, *The Scientist and Engineer's Guide to Digital Signal Processing* — free online, very practical
- Lyons, *Understanding Digital Signal Processing* — accessible, with illustrations

**Online:**
- dspguide.com — Smith's free book online
- DSP First (McClellan et al.) — a course with interactive demos

**Exercises:**
- Write an FIR filter in Python
- Implement a spectrogram for an audio file
- Demodulate FM radio with an RTL-SDR

---

### 3.2 IQ Signals and SDR
The architecture of software-defined radio receivers.

**Online:**
- PySDR (pysdr.org) — a free book, Python, practical, specifically about SDR
- GNU Radio tutorials — practical examples
- RTL-SDR Blog (rtl-sdr.com) — hands-on with cheap hardware

**Exercises:**
- Receive FM radio on an RTL-SDR and demodulate it in Python
- Record IQ data and analyze the spectrum
- Find the 21cm hydrogen line

---

### 3.3 Time Synchronization
GPS, GPSDO, PTP, consensus.

**Books:**
- Lombardi, *NIST Handbook of Frequency Stability* — free on the NIST site
- Vig, *Introduction to Quartz Frequency Standards* — free online

**Online:**
- IEEE 1588 PTP standard and tutorials
- GPSd documentation — working with GPS on Linux
- chrony documentation — NTP/PTP on Linux

---

## 4. Radio Engineering and Electrical Engineering

### 4.1 Circuit Design and Electronics

**Books:**
- Horowitz & Hill, *The Art of Electronics* — the electronics engineer's bible
- Sedra & Smith, *Microelectronic Circuits* — more academic

**Online:**
- All About Circuits (allaboutcircuits.com) — a free online textbook
- EEVBLOG (YouTube) — practical electronics

---

### 4.2 Microwave Engineering
LNBs, amplifiers, feed lines.

**Books:**
- Pozar, *Microwave Engineering* — the standard

**Online:**
- Microwaves101 (microwaves101.com) — a free microwave-engineering encyclopedia

---

### 4.3 Embedded Systems and Linux

**Online:**
- Raspberry Pi Foundation documentation — free online
- learn.adafruit.com — hands-on projects

**Exercises:**
- Set up GPS with PPS on a Raspberry Pi
- Configure chrony for PPS-based synchronization
- Write a watchdog to auto-restart a service

---

## 5. Computer Science

### 5.1 Algorithms and Data Structures

**Books:**
- Sedgewick & Wayne, *Algorithms* (4th ed.) — the best practical textbook
- Cormen et al., *Introduction to Algorithms* (CLRS) — the academic standard

**Online:**
- Algorithms Part I & II (Sedgewick, Coursera)
- LeetCode / HackerRank — practice problems

---

### 5.2 Distributed Systems

**Books:**
- Kleppmann, *Designing Data-Intensive Applications* — the best modern book on the subject
- Tanenbaum & Van Steen, *Distributed Systems* — a classic textbook, free online

**Online:**
- MIT 6.824 Distributed Systems (csail.mit.edu) — lectures and labs, free online
- Martin Kleppmann's lectures (YouTube)

**Exercises:**
- Implement Raft consensus (raft.github.io — visualization)
- MIT 6.824 lab assignments

---

### 5.3 Network Protocols and P2P

**Books:**
- Fall & Stevens, *TCP/IP Illustrated* — a deep dive into networking

**Online:**
- IPFS documentation — content-addressable storage
- libp2p documentation — a P2P library
- DTN/Bundle Protocol RFC 5050

---

### 5.4 Cryptography

**Books:**
- Boneh & Shoup, *A Graduate Course in Applied Cryptography* — free online
- Ferguson, Schneier & Kohno, *Cryptography Engineering* — practical

**Online:**
- Coursera: Cryptography I (Dan Boneh, Stanford) — the best online course

---

### 5.5 Databases and Storage

**Books:**
- Kleppmann (already listed above) — also covers databases

**Online:**
- CMU 15-445 Database Systems (Carnegie Mellon, YouTube)
- Git internals documentation — an example of content-addressable storage

---

## 6. Radio Astronomy in Practice

### 6.1 Amateur Radio Astronomy

**Online:**
- Society of Amateur Radio Astronomers (radio-astronomy.org)
- Radio Jove (NASA) — observing Jupiter
- SARA journal — free for members

**Starter projects:**
- A meteor detector built on RTL-SDR
- Observing the 21cm hydrogen line (minimum: RTL-SDR + horn antenna)
- Solar flare monitoring

---

### 6.2 Calibration and Data Processing

**Online:**
- CASA documentation — the standard package for radio-data processing
- DiFX documentation — an open-source VLBI correlator

---

## 7. Governance

### 7.1 Governing the Commons

**Books:**
- Ostrom, *Governing the Commons* — a classic, essential
- Ostrom, *Understanding Institutional Diversity* — a deeper dive

---

### 7.2 Game Theory and Incentives

**Books:**
- Osborne, *An Introduction to Game Theory* — free online
- Nisan et al., *Algorithmic Game Theory* — free online

**Online:**
- Coursera: Game Theory (Stanford/UBC)

---

## Learning Order

### Minimum to get started (3-6 months)
1. PySDR (pysdr.org) — IQ signals, hands-on SDR
2. NRAO Essential Radio Astronomy — radio astronomy
3. 3Blue1Brown Fourier — the Fourier transform
4. Kleppmann DDIA — distributed systems
5. Buy an RTL-SDR and start practicing

### Intermediate level (6-18 months)
1. Thompson, Moran & Swenson — interferometry
2. MIT 6.824 — distributed systems, in depth
3. Proakis DSP — signal processing
4. Griffiths — electromagnetism
5. Implement a simple correlator in Python

### Deep understanding (18+ months)
1. Balanis — antennas
2. Sedgewick — algorithms
3. Ostrom — commons governance
4. Participate in SARA, publish

---

## Tools and Languages

**Python** — the primary language for DSP, correlation, prototyping
- NumPy, SciPy — math
- Matplotlib — visualization
- PySDR — SDR processing
- Astropy — astronomical computations

**GNU Radio** — a platform for SDR signal processing

**CASA / DiFX** — professional radio-astronomy packages

**Rust / Go** — for production implementations of the protocols

**Linux** — the primary OS for all nodes

---

*Last updated: May 2026*

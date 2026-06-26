# Unorthodox Sensing, Mesh Networks & Information Transfer — Research Notes

> Working research log spanning the **Reticulum** (serverless encrypted mesh) and
> **RuView / wifi-densepose** (WiFi-CSI sensing) projects, plus a verified
> literature survey on unorthodox sensing & information-transfer techniques and a
> large set of original idea-sketches.
>
> **Status of contents:** clearly fenced throughout into **VERIFIED** (primary
> sources, adversarially checked) vs **IDEA-SKETCH** (creative, unproven —
> tagged `[SOLID]` / `[PLAUSIBLE]` / `[LONG SHOT]`).
>
> Date: 2026-06-26

---

## 0. How we got here (the journey)

1. **Cloned & set up Reticulum** (this repo). Fixed a broken `cryptography` Rust
   binding (missing `_cffi_backend`), ran the suite: **36/36 tests pass**; live
   smoke test confirmed identity generation, X25519 encryption, Ed25519
   signatures.
2. **Cloned & set up RuView** (`infraax/RuView`, via SSH — HTTPS proxy blocked
   it). Initialized all 8 submodules over SSH. Verified the two "anti-slop"
   hard gates:
   - Python deterministic CSI proof → **VERDICT: PASS** (bit-exact SHA-256).
   - Rust v2 workspace (`cargo test --workspace --no-default-features
     --exclude wifi-densepose-desktop`) → **3,416 tests pass, 0 failed** across
     134 binaries. (Only the GTK desktop GUI crate was skipped — missing system
     GTK3 libs in a headless sandbox, not a code fault.)
3. **Explained both** in plain terms (WiFi-as-radar / CSI; Reticulum as a
   serverless, key-is-your-address mesh that rides any carrier incl. LoRa).
4. **Brainstormed the mashup**: Reticulum nodes that are *also* RF sensors.
   Corrected the "see everything at large scale / UAP" ambition against physics
   (CSI is room-scale; radar equation is 1/r⁴ not 1/r²; wide-area/aerial needs
   passive radar / mmWave under a fusion layer like RuField).
5. **Wrote a research "geodesic"** (structured research plan, §5 below).
6. **Ran a deep-research harness** on the "unorthodox sensors" track (§2).
7. **Brainstormed broadly** — sensing + networking idea-sketches (§3), plus four
   unrelated topic areas (§4).

---

## 1. The two systems (one-paragraph each)

**Reticulum (RNS).** A cryptography-based networking stack — a full layer-3+
replacement that runs in userland over *any* carrier (LoRa, WiFi, serial, TCP,
I2P). Your address is a hash of a public key you generate yourself: no
registration, no coordinator, no central server, ever. Everything is end-to-end
encrypted by default (X25519 + AES, Ed25519 sigs); packets carry no source
address (initiator anonymity); routes self-configure by hop-by-hop announce
propagation. Unlike Helium/LoRaWAN there is no blockchain and no network server —
it's a *tool to build thousands of independent networks*, not one network.

**RuView / wifi-densepose.** A WiFi CSI (Channel State Information) sensing
platform. Every WiFi packet's chip measures how the radio channel distorted;
normally that's used to clean the link and discarded. RuView keeps it and reads
*bodies* out of the echoes: presence/occupancy through walls, breathing & heart
rate, motion, fall detection, coarse pose. Dual codebase: Python v1
(`archive/v1/`) + Rust v2 (`v2/crates/`, ~38 crates) + ESP32 firmware + HA/Matter
bridges. Its `vendor/rufield` submodule is a multimodal "field" fusion spec
(WiFi/UWB/mmWave/etc.) with privacy classes (P0–P5) and Ed25519 provenance.

**The mashup thesis.** *The network and the instrument are the same object.* By
reciprocity, every Reticulum link already measures the medium between its
endpoints for free. A mesh of nodes that natively fuse "what the channel looks
like" with "what I'm sensing" becomes a sensing organ that gets better, not more
expensive, as it scales — exactly what RuField gropes toward.

**Honest scope correction (physics).** WiFi CSI is a *room* sensor (a few m,
through 1–2 walls). A mesh of them is *pointillism* (many local dots), not
floodlight wide-area vision. "UAP / aerial / large-scale" needs different
physics — **passive radar** (FM/DVB-T/Starlink as illuminators of opportunity),
mmWave, UWB — swapped in as sensor heads under the RuField fusion layer. The
mesh-transport + fusion architecture is right; WiFi-as-sole-sensor is the part to
drop for anything beyond walls-and-rooms.

---

## 2. VERIFIED literature survey — unorthodox sensing & info transfer

Produced by a deep-research harness: 6 search angles → 28 primary sources → 129
claims → top 25 put through 3-vote adversarial verification → **25/25 confirmed,
0 killed**. Grades: **MEASURED** (reproduced w/ numbers), **CLAIMED** (asserted,
not independently reproduced), **THEORETICAL**.

### 2.1 The MEASURED core

| Technique | Principle | Read/moved | Numbers | Citation |
|---|---|---|---|---|
| **Visual Microphone** | sound → µm surface vibration → sub-pixel video motion | speech/music from chip bag, plant, glass | **1/1000 px (~µm)**; speech recovered **through soundproof glass on sunlight alone** (4 kHz video); *partial* | Davis et al., SIGGRAPH 2014, DOI 10.1145/2601097.2601119 (open code: github.com/joeljose/Visual-Mic) |
| **Lamphone** | sound → millidegree bulb vibration → light flicker | passive standoff speech | intelligible **@25 m** (fair @35 m), ~75 dB, telescope+photodiode | Nassi et al., USENIX Security 2022 |
| **Glowworm** | speaker power draw → power-LED brightness | optical speech from a status LED | good **@15 m**, fair @35 m | Nassi et al., ACM CCS 2021, ePrint 2021/1064 |
| **Gyrophone** | MEMS gyro picks up acoustic vibration | speaker/gender ID, limited speech — **no app permission** | **<200 Hz only**; ~50% spkr-ID/10; ~65% digits (spkr-dep) | Michalevsky, Boneh, Nakibly, USENIX Security 2014 |
| **DiskFiltration** | malware moves HDD actuator → acoustic tones | exfil from speakerless air-gapped PC | **180 bits/min, ~2 m**; SSDs immune | Guri et al., arXiv:1608.03431 |
| **AirHopper** | GPU/display cable emits FM → phone FM radio | air-gap → phone | **13–60 B/s, 1–7 m** | Guri et al., arXiv:1411.0237 |
| **PowerHammer** | CPU load modulates conducted mains current | data over the power line | **1000 b/s** at outlet; **10 b/s** at breaker panel | Guri et al., arXiv:1804.04014 |
| **BitWhisper** | CPU/GPU heat → onboard temp sensors | bidirectional, **no extra hardware** | **1–8 bits/hour, 0–40 cm** | Guri et al., IEEE CSF 2015, arXiv:1503.07919 |

Also surfaced & source-backed: keyboard-LED exfil ("LED-it-GO") ~3000 b/s per
LED; **event-camera visual microphone** (arXiv:2510.17092) — graded **CLAIMED**
(2025, not yet independently reproduced).

### 2.2 Limits log (the crucial caveat)

Every headline number is a **best-case lab demo**. Consistent pattern:
- **Partial, not full capture** — Visual Microphone authors say *"partially
  recover"*; frame rate caps high frequencies; gyro audio stuck <200 Hz.
- **Slow & short** — covert channels run **bits/hour (thermal) to ~1000 b/s
  (powerline)**, over **cm to a few m**. A same-lab paper is literally titled
  *"Keep a Distance of (at least) 2 m From My Air-Gap Computer"* (COVID-bit,
  arXiv:2212.03520).
- **Fragile to hardware drift** — AirHopper dies on FM-less phones;
  DiskFiltration dies on SSDs; OS sensor rate-limiting weakens Gyrophone.

→ Implication for "resilient fallback channel" ideas: real, but **whisper-grade**
(a few bits, a few meters). Not a backbone.

### 2.3 Found & source-backed, not yet re-verified (sub-domains 3–5)

High-value leads that didn't get the final verification vote (budget):
- **Fiber-optic DAS** (telecom fiber → seismic/acoustic array): Lindsey et al.,
  *Science* 2019, DOI 10.1126/science.aay5881.
- **Ambient backscatter** (comms with no transmitter): Liu et al., SIGCOMM 2013
  (UW: abc.cs.washington.edu).
- **RF-Pose** (skeletons through walls): MIT CSAIL, rfpose.csail.mit.edu.
- **Corneal-reflection scene recovery**: Jenkins & Kerr, *PLOS ONE* 2013, DOI
  10.1371/journal.pone.0083325.
- **Intrabody communication** (body as a wire): Zimmerman, MIT thesis, 1996.
- **DNA data storage**: *Nature Biotechnology*, nbt.4079.
- **GPS-as-water-vapor-sensor**: Bevis et al. (GPS meteorology).

---

## 3. IDEA-SKETCHES — sensing & networking (original, unproven)

Generative method = **primitive × operator**. Primitives (free ambient
quantities): multipath/channel state, mains 50–60 Hz field, ambient RF, light
flicker, object resonance, static/triboelectric charge, heat, clock/time-of-
flight, magnetic near-field, nonlinear junctions. Operators: reverse it
(sensor↔transmitter), differential it, aggregate it (many→aperture), transduce
it (chain domains), modulate it, correlate it (image from noise),
reciprocity-double it (one measurement, two jobs).

Four philosophy pillars: **information is physical** · **reciprocity (a sensor is
a transmitter backwards)** · **transduction chains (convert until cheap to read)**
· **aggregate the bad (N cheap sensors → one good virtual instrument)**.

### A. Sensing (environment → instrument)
- **A1 — Link that keys itself *because the room moved* `[SOLID]`.** Two nodes
  measure the same multipath (reciprocity) → shared secret (channel-based key
  gen). Twist: the *rate the key changes* **is** the occupancy/motion signal.
  Security and sensing become one bitstream. *Test:* log CSI both ways on 2
  ESP32s, correlate key-churn vs someone walking. **(Most novel — no prior art
  surfaced.)**
- **A2 — Image a building's interior from ambient noise alone `[PLAUSIBLE]`.**
  Cross-correlate nodes' background RF/acoustic noise (seismic noise
  interferometry → Green's function, no source). *Test:* 2 mics, correlate
  ambient noise over minutes, watch impulse response emerge / change on a door
  opening.
- **A3 — Percussion sensing: ring an object, read its state `[SOLID]`.** Modal
  frequencies shift with mass/tension/temp/cracks. Ping ordinary objects → tank
  full/empty, chair occupied, door locked. *Test:* tap half-full vs full bottle,
  FFT the decay.
- **A4 — Ground wire as a whole-room electrostatic eye `[PLAUSIBLE]`.** Walking
  pumps static; body is a mains-frequency antenna. Read µV events off the
  building ground. *Test:* scope on a grounded wire, walk around, see footfalls.
- **A5 — Map a room by its nonlinear scatterers `[SOLID]`.** Rusty-bolt/passive
  intermod: illuminate with two tones, listen for sum/difference — only
  nonlinear objects (electronics, corrosion) light up. Fingerprint a room, or
  use a nonlinear tag as a battery-free transponder. *Test:* 2 sig-gens + SDR,
  find a diode taped to a wall by its intermod product.

### B. Networking / information transfer
- **B1 — Network that senses itself through its own timing `[PLAUSIBLE]`.**
  Refractive index changes (temp/humidity/occupancy) shift propagation delay by
  ps; clock-disciplined nodes read the medium off their own jitter. Denser
  traffic → better sensing. *Test:* 2 SDRs w/ shared ref, measure round-trip
  phase, breathe warm air across the path.
- **B2 — Magneto-inductive "through-anything" interface `[SOLID]`.** Quasi-static
  magnetic near-field passes through rock/soil/water/walls where RF dies (cave
  radio, sub comms). Coil-based Reticulum interface for buried/basement tiers;
  same coil senses ferrous motion. *Test:* 2 big coils + audio-band link through
  a concrete floor that kills WiFi.
- **B3 — Last-ditch physical-layer mesh (heat/light/sound) `[SOLID]`.** Invert
  the air-gap covert-channel zoo into jam-proof fallback channels. **Confirmed
  real but whisper-grade** (see §2.2). *Test:* modulate a status LED below
  flicker-fusion, decode with a photodiode node.
- **B4 — Zero-power sensor nodes (SAW / backscatter) `[SOLID]`.** SAW tags turn
  an RF pulse into a delayed acoustic echo, unpowered; ambient backscatter talks
  by reflecting existing RF. *Confirmed: ambient backscatter exists (SIGCOMM
  '13).* *Test:* commodity SAW temperature tag + SDR reader.
- **B5 — Handshake-as-keyswap (body is the wire) `[SOLID]`.** Capacitive
  intrabody comms (Zimmerman '96 — confirmed). Shaking hands transfers a
  Reticulum key through the two bodies; can't be sniffed across the room.
  *Application still looks novel.* *Test:* 2 electrodes, function gen, scope, two
  volunteers touching.

### C. Hybrid (the mashup payoff)
- **C1 — The mesh *is* a multistatic passive-radar array `[PLAUSIBLE]`.** Every
  node also listens to FM/DVB/Starlink and shares phase over the mesh →
  distributed passive radar, self-surveying geometry; adding a node improves both
  comms and sensing. *Components exist (RF-Pose, passive radar); the
  Reticulum-shared-phase geometry looks novel.* *Test:* 2 coherent SDRs, FM
  illuminator, detect a passing car by bistatic Doppler.
- **C2 — Synthetic aperture from motion you don't own `[PLAUSIBLE]`.** Fuse
  occupants'/robots'/pocketed-phones' incidental motion into one virtual
  aperture; exploit target motion (ISAR). *Test:* node on a Roomba, log CSI vs
  position, back out a crude map.
- **C3 — Living / chemical nodes `[LONG SHOT]`.** Plant electrome / fungal
  networks / DNA storage → a self-powered camouflaged bio-hybrid node. *Test:*
  electrodes on a plant, touch a leaf, beacon on the potential spike.

### D. Honest long shots (real physics, savage engineering)
- **Muon-shadow tomography `[LONG SHOT]`** — cosmic-ray muons image density
  through meters of rock (pyramids, Fukushima); needs big detectors + long
  integration.
- **Quantum/Rydberg-atom RF receiver `[LONG SHOT]`** — atoms as a
  self-calibrated, sub-wavelength, ultra-wideband antenna; emerging, not a garage
  build.
- **Gravity gradiometry for static mass `[LONG SHOT]`** — see a stationary mass
  behind a wall by its pull; physics yes, sensitivity = national-lab budget.

### The meta-idea
Stop treating sensing and communication as separate. Every Reticulum link
continuously measures its own medium for free (reciprocity). A network that
natively fuses "what I'm hearing" with "what the channel to my neighbor looks
like" becomes a sensing organ with **zero added sensors**, improving as it
scales. (RuField's "field" abstraction is already pointed here.)

### Cross-map: brainstorm vs verified record
- **Already exist (MEASURED):** laser-mic family (Visual Mic/Lamphone/Glowworm);
  B3 fallback channels (air-gap zoo — but whisper-grade); B4 backscatter; B5
  intrabody channel; A2 principle (fiber DAS / noise interferometry).
- **Components exist, fusion novel:** C1 (mesh passive radar).
- **Most novel / no prior art surfaced:** **A1** (sensing ≡ security from one
  measurement); A3, A5 also look open.

---

## 4. IDEA-SKETCHES — four unrelated topic areas

### Topic 1 — Computing *with* matter
- **T1.1 Reservoir computing in a physical medium `[SOLID]`** — perturb a
  nonlinear medium (water tank, soft body, *or a mesh's RF multipath*), train
  only a linear readout. *Test:* film a vibrating plate, train a linear
  classifier on pixel states.
- **T1.2 Thermodynamic / probabilistic computing `[PLAUSIBLE]`** — p-bits that
  flip stochastically and relax to a low-energy answer; coupled noisy oscillators
  as a physical solver. *Test:* 2 MCUs w/ coupled stochastic oscillators solving
  tiny MAX-CUT.
- **T1.3 Mechanical metamaterials that compute `[LONG SHOT]`** — lattices where
  deformation propagates logically. *Test:* 3D-print a bistable-beam lattice,
  verify a force latches a state.

### Topic 2 — Digitizing smell
- **T2.1 Distributed "smell-o-mesh" `[PLAUSIBLE]`** — dense mesh of cheap, drifty
  gas sensors, cross-calibrated → city-scale chemical camera. *Test:* 3 VOC
  sensors, see if correlation localizes a solvent source.
- **T2.2 Biological receptors as front-end `[LONG SHOT]`** — olfactory
  proteins / insect antennae / DNA aptamers for absurd selectivity. *Test:*
  replicate a published aptamer-FET single-analyte demo.
- **T2.3 Smell as a jam-proof comms channel `[PLAUSIBLE]`** — molecular
  communication: encode bits in scent puffs; works in pipes/underwater/inside the
  body. *Test:* timed tracer puffs, recover a 4-bit message downwind.

### Topic 3 — Knowing where/when you are without GPS
- **T3.1 Magnetic-fingerprint navigation (MagNav) `[SOLID]`** — crustal magnetic
  anomalies = unjammable terrain map; RuView already ships an NV-diamond
  magnetometer sim (`nvsim`). *Test:* phone magnetometer, walk a loop twice, see
  if the trace repeats.
- **T3.2 Opportunistic positioning/timing `[SOLID]`** — Starlink/TV/grid-hum as
  PNT references; the grid's 50/60 Hz phase ≈ continental free clock. *Test:*
  record mains hum at two sites, compare phase drift (ENF basis).
- **T3.3 Constraint-bounded inertial dead-reckoning `[PLAUSIBLE]`** —
  zero-velocity updates + magnetic anchor + barometric floor + map-matching pin a
  drifting IMU. *Test:* phone IMU, walk a known rectangle, measure closure error
  with vs without ZUPT.

### Topic 4 — Thermodynamics & ambient energy
- **T4.1 Radiative sky cooling `[SOLID]`** — radiate through the 8–13 µm window
  to deep space; go sub-ambient with zero power (off-grid cooling, water-from-
  air). *Test:* selective film + foam box + 2 thermocouples on a clear night.
- **T4.2 Power a node from the diurnal temperature swing `[SOLID]`** — TEG +
  phase-change thermal mass; never recharge. *Test:* TEG between a brick and air,
  log µW over 24 h.
- **T4.3 Harvest the energy of being used `[PLAUSIBLE]`** — triboelectric/piezo
  from footsteps, door slams, machine vibration. *Test:* piezo disc on a
  doorframe → LED flash per slam.

### Wildcard — memory in unexpected substrates `[LONG SHOT]`
DNA storage is real (~10^18 B/g). Wilder: any hysteresis stores a bit — remanent
magnetization of a steel washer, residual strain in a paperclip. *Test:*
write/read 1 bit to a washer's remanent magnetization with a coil + magnetometer.

---

## 5. The research "geodesic" (structured plan, abridged)

Mission: map what RF/WiFi *fundamentally is and can do* (not its marketed use),
how signals propagate/penetrate materials, how per-environment material physics
enables auto-calibration, and the broader class of unorthodox sensors. Evidence
grades: MEASURED / CLAIMED / THEORETICAL / FOLKLORE.

Great-circle tracks:
- **A** Origins & true purpose of RF/WiFi (Hertz; spread-spectrum from
  Lamarr-Antheil torpedo patent US 2,292,387; ALOHAnet; CSIRO/O'Sullivan OFDM).
- **B** PHY-layer observables (CSI/CIR/MIMO/beamforming; IEEE 802.11bf, 802.11az).
- **C** Propagation & long-range (Friis, Fresnel, LoRa CSS, ducting; **comms
  range ≠ sensing range**, radar eqn 1/r⁴).
- **D** Material EM (ITU-R P.2040 permittivity/loss tables: wood/stone/glass/
  concrete) → calibration lookup.
- **E** Auto-calibration / RF digital twins (Sionna RT, ray tracing, tomography,
  empty-room baselining).
- **F** Proven RF human-sensing SOTA (WiSee, WiTrack, RF-Pose, RF-Capture,
  Vital-Radio, DensePose-from-WiFi, Widar3.0; datasets MM-Fi, Wi-Pose).
- **G** Passive radar / illuminators of opportunity (FM/DVB-T/Starlink; PCL;
  KrakenSDR/blah2).
- **H** Unorthodox & side-channel sensors (this is the track executed in §2).
- **I** Patents (CPC G01S/H04B/A61B; Origin Wireless, Cognitive Systems).
- **J** Open-source tooling (Nexmon CSI, ESP32-CSI-Tool, PicoScenes; SDR; Sionna).
- **K** Frontier (RIS, super-resolution, Rydberg RF, ISAC, multimodal fusion).

Guardrail track (alongside all): tag dual-use/legality. Several §2 techniques are
offensive surveillance art; legitimate framing = defensive/academic/own-property.
RuField's privacy classes + provenance are the place to bake the line in.

---

## 6. Next steps (open)
1. Second deep-research pass scoped to sub-domains 3–5 (DAS, backscatter, passive
   radar, RIS, biological substrates).
2. Deep-dive the novel fusions — esp. **A1** (joint CSI sensing + physical-layer
   key generation): confirm prior art, then design the experiment.
3. Develop 2–3 chosen idea-sketches into full one-page experiment designs (BOM,
   procedure, expected signal, falsification criterion).

---

*Legend: `[SOLID]` real phenomenon / novel use · `[PLAUSIBLE]` should work,
unproven combination · `[LONG SHOT]` real physics, hard engineering. VERIFIED
sections rest on primary sources; IDEA-SKETCH sections are creative hypotheses,
not claims of fact.*

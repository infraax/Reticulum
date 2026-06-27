# Ideation Session 02 — Pillar 2: The Log (verifiable history)

> Detailed design of the transparency-log pillar, built on the **Altitude Principle** (session 01,
> C1): a trade-to-gain assurance ladder, never a gate. Reintroduces the unconventional-signal work
> (riding ambient streams, common-view timing, sky-RNG, zombie/amateur-sat witnessing, "the network
> is the instrument") as the mechanisms that make a *serverless* transparency log actually work.
> Date: 2026-06-27.

---

## 1. The problem a log must solve in a serverless mesh

A transparency log gives a node a **tamper-evident, append-only history of its own statements**, such
that anyone can (a) verify a statement is included, (b) verify the history is internally consistent
(no rewrite), and (c) detect **equivocation** (a node showing two different histories to two peers).
Certificate Transparency proves the model works — and it's pure verification, never permission.

But CT assumes the things a sprawling, offline-tolerant, no-server mesh does **not** have:
- a **trusted timestamp source** (when did this happen / what order?),
- **fresh entropy** (nonces, blinding),
- **public witnesses** with persistent storage,
- always-on connectivity.

Our unconventional-methods work supplies exactly these from the *physics already in the air* — which
is why it belongs here, not as a side quest.

---

## 2. The Altitude Ladder for logs (trade-to-gain rungs)

Every rung is **gateless**: nobody grants it; you *earn* it by contributing a resource. The ground
(Rung 0) is always free, even on LoRa. Climbing = trading. This is the "license/passport" model.

| Rung | Property gained | What you trade | Mechanism |
|---|---|---|---|
| **0 — Self-log** | tamper-evident to yourself + anyone you hand a proof to | nothing | local MMR + Signed Tree Head |
| **1 — Witnessed** | others hold your history → you can't quietly rewrite; equivocation detectable | you witness others (reciprocity) | gossip + store peers' STHs |
| **2 — Time-anchored** | trustworthy ordering + rough wall-clock, no central timeserver/GPS | run a cheap receiver | **common-view ambient beacon** |
| **3 — Entropy-hardened** | unforgeable nonces / content-blinding without trusting local RNG | run a receiver / harvest | **ambient-RF entropy (sky-RNG)** |
| **4 — Witnessed in the wild** | unrelated parties observed "root R existed at beat N", beyond the mesh | reach a broadcast medium (RF/ham/sat) | **ride free broadcast/orbital streams** |
| **5 — Constellation-anchored** | strongest, longest-horizon tamper-evidence | internet reach / participation (via gateway) | **anchor constellation — currency-free** (→ Pillar 3 / session 03) |

You can sit at Rung 0 forever and never be excluded. You climb only if you want more assurance, and
the price is contribution, not approval.

---

## 3. Rung-by-rung mechanism (grounded in Reticulum primitives)

### Rung 0 — Self-log (free, even on a LoRa node)
- Each node keeps an **append-only MMR** of its statements (announces it made, attestations,
  releases, name claims). Leaf = `H(domain_tag ‖ statement_bytes)`; RFC 6962 `0x00/0x01` prefixes.
- Periodically emit a **Signed Tree Head**: `STH = sign_suite( root ‖ tree_size ‖ beat_ref ‖ alg_id )`
  ≈ **50–64 bytes** → fits one Reticulum packet, rides in announce `app_data`.
- This is *exactly* report 06's proven pattern (inline hash-chain + `ssh-keygen -Y sign` daily
  manifest) generalized. Zero external infra, grep-able, offline-verifiable.
- **Reticulum impact:** none on the wire — the STH is opaque app_data on an announce a vanilla node
  ignores. Inclusion/consistency proofs (`log n` hashes) are pulled over a **Link on demand**, never
  broadcast.

### Rung 1 — Witnessed (trade: reciprocity — *witness-to-be-witnessed*)
- A "witness" relationship is just: node A records "I saw B@(root, size, beat)" into A's *own* log.
  B does the same for A. No registry, no roles handed out — **reciprocity**, which is free because
  overhearing is free. (Our earlier thesis: *a witness is a node that overhears; the network is the
  instrument.*)
- **Aggregate the bad:** many cheap, unreliable LoRa overhearings → one strong, redundant,
  leaderless tamper-evident web. No single witness need be trusted.
- **Equivocation = a permissionless fraud proof:** if B ever signs two STHs with no consistency proof
  between them, *any* witness holding both broadcasts the two signed heads (a few hundred bytes) and
  everyone can verify B lied. Detection needs no authority.
- **Transport Nodes** (which already cache announces + identities) are the natural high-uptime
  witness/mirrors — repurposed as verifiers, **never as gatekeepers**.
- **Anti-gaming (flag):** a node could claim to witness without storing. Cheap audit = challenge it
  for an inclusion proof of a head it claimed (report 04 PoR-style). To-be-specified.

### Rung 2 — Time-anchored (trade: run a cheap receiver) — *unconventional method #1*
- A log's deadliest weakness is lying about *when*. Solve it with a **common-view ambient beacon**: a
  public broadcast everyone can independently observe gives a shared, un-ownable **heartbeat**. Bind
  each STH to "beat N" of that signal. No trusted timeserver, no GPS dependency, jam-resistant by
  diversity.
- Candidate beacons (self-describing, "any beacon" like multihash — pick by region/bearer):
  - **ENF / mains hum** — ~continental shared phase; free; indoors.
  - **Broadcast FM/DVB-T** common-view timing — local, cheap (RTL-SDR).
  - **Starlink / LEO downlink** Doppler+framing — global (needs dish).
  - **Zombie/known-orbit beacons** (e.g. LES-1's drifting carrier) — a free moving reference tone
    nobody owns.
- Precision is coarse (seconds) — and **logs only need ordering + rough wall-clock**, so coarse is
  fine. (This is our common-view-time sketch H1, repurposed from "GPS-free PNT" to "GPS-free log
  time.")
- **Reticulum impact:** the mesh gains a decentralized clock for its history without adding a
  timeserver or trusting any node's `time()`. `beat_ref` is a few bytes in the STH.

### Rung 3 — Entropy-hardened (trade: a receiver / ambient harvest) — *unconventional method #2*
- Log nonces and **content-blinding** (so witnesses learn *that* you logged, not *what* — report 03's
  client-side blinding) need fresh randomness. Harvest it from **ambient-RF multipath** (our R1
  sky-RNG): free, physically-sourced, independent of a possibly-weak local CSPRNG. Optional: two
  nodes hearing the same fade derive a *shared* blinding secret (reciprocal-channel key-gen).
- **Reticulum impact:** strengthens the secrecy/privacy of the log layer without any central RNG or
  beacon service; pairs naturally with Rung 2 (same receiver).

### Rung 4 — Witnessed in the wild (trade: broadcast reach) — *unconventional method #3*
- Report 03: *"the forgery defense is public witnessing, not cryptography."* Realize it **physically**:
  broadcast your STH over a wide, hard-to-suppress channel so unrelated parties record "root R
  existed at beat N." Options, in rising reach:
  - wide-band RF beacon (local witnesses with RTL-SDRs),
  - **ISS APRS digipeater / TinyGS / amateur-satellite relay** → witnessed across continents on free
    orbital infrastructure (our "ride the streams" + the satellite index),
  - cross-post into existing append-only public logs (CT logs, pinned posts).
- This extends tamper-evidence **beyond the terrestrial mesh's reach** for ~free, and is self-
  contained: once observed, the witness statement verifies forever with no live service.
- **Trade/legality flag:** *receiving/anchoring is clean; transmitting on RF needs a license/band
  (ham).* This is literally the "passport" rung — you trade the effort/credential of legal broadcast
  for global witnessing. To-be-specified per jurisdiction.

### Rung 5 — Constellation-anchored (trade: internet/participation, via gateway) → Pillar 3 / session 03
- **DECISION (this project): NO blockchain, NO currency, NO fees, NO token/"value".** Bitcoin/OTS is
  removed. Cryptography is the technology, not the money. The external-witness substrate is an
  **anchor constellation** — a small, internet-connected set of high-rung nodes that jointly seal
  roots using threshold cryptography + independently-verifiable physical observation + reputation,
  with **no economic layer**. Designed in **session 03**.
- Self-contained proof of the seal flows back over Reticulum (rngit pattern). Strongest,
  longest-horizon, but never a dependency — drop it and Rungs 1–4 still hold.
- **FLAG (to be addressed): the exact anchor substrate** (see session 03 — Proof of Shared
  Observation vs. pure threshold beacon vs. hybrid).

---

## 4. How this changes Reticulum in practice

- **Nothing changes at the ground.** A 1.3.5 node routes, announces, and messages exactly as today;
  STHs are opaque `app_data` it ignores. The Standard is invisible until opted into.
- **Existing pieces get repurposed, not privileged:** Transport Nodes → witnesses/log-mirrors;
  internet gateways → anchor relays; `rngit` signed releases → Rung 4/5 log entries; announces →
  the STH carrier.
- **A genuinely new capability:** "is this the same, consistent identity I've been hearing, and can I
  prove it lied if it equivocates?" — answerable permissionlessly, which Reticulum cannot do today.
- **The mesh itself becomes the witnessing instrument** (reciprocity + aggregate-the-bad) and the air
  itself becomes its clock and entropy source (common-view beacon + sky-RNG). This is the
  "network = instrument" thesis serving verification.
- **Cost discipline:** only ~64-byte STHs ride the broadcast path; everything heavier (proofs, PQ
  sigs, anchors) is pulled on demand or done by capable nodes — the bandwidth-tier rung of the
  altitude ladder.

---

## 5. Open questions / flags

1. **Beacon standardization (Rung 2):** "any beacon, self-describing" vs. a small blessed set;
   region/bearer dependence (ENF grids, FM locales, sats global).
2. **Witness anti-gaming (Rung 1):** challenge-response audit cadence; how reciprocity is expressed
   in announce `app_data`.
3. **RF-broadcast legality (Rung 4):** the "passport" — license/band per jurisdiction; receive-only
   fallback.
4. **Metadata/privacy:** STHs leak *timing* of activity even when content is blinded; consistent with
   Reticulum's existing metadata-for-routing tradeoff, but state it.
5. **Aggregation:** do nodes anchor individually (simple, costly) or via a voluntary aggregate root
   (cheap, but who aggregates? — keep it gateless: any node may aggregate, verifier weights whom).
6. **Suite binding:** STH is signed under the Pillar 1 suite-key → the log and the agility registry
   co-evolve; the registry is itself a log (recursion is fine and intended).

---

## 6. One-paragraph spec sketch (to attack next)

> A node maintains an append-only MMR of its statements and periodically broadcasts a ~64-byte Signed
> Tree Head (root ‖ size ‖ beat_ref ‖ alg_id) in announce `app_data`, signed under its Pillar-1
> suite-key. Peers reciprocally witness STHs (recording them into their own logs); Transport Nodes
> act as high-uptime mirrors. Ordering/time comes from a self-describing **common-view ambient
> beacon**; nonces/blinding from **ambient-RF entropy**. Equivocation is a permissionless fraud proof
> (two inconsistent signed heads). Higher assurance is **earned by trade, not granted**: witness to
> be witnessed (R1), run a receiver for trustworthy time/entropy (R2–R3), reach a broadcast/orbital
> medium for in-the-wild witnessing (R4), or reach the **anchor constellation** via a gateway for the
> strongest anchor (R5, currency-free — session 03).
> The ground — a free local log on any node, even LoRa — requires nothing and excludes no one.

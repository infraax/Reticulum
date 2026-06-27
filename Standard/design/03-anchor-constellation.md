# Ideation Session 03 — The Anchor Constellation (currency-free top rung)

> Redesign of Rung 5 (strongest tamper-evidence) **without any blockchain, currency, fee, token, or
> "value."** Cryptography is the technology, not the money. Combines the operator's "use the sky as
> the witness" idea with our unconventional-signal work and the ICP/NNS research. Builds on
> sessions 01–02. Date: 2026-06-27.

---

## 0. Decision & framing

- **DECISION:** the external-witness substrate is **NOT** a public blockchain. No BTC/OTS, no fees,
  no token, no economic security. Removed from the Standard. *(Flagged in session 02.)*
- **FLAG (to be addressed):** the precise substrate among the options below.
- The anchors sit at the **top of the altitude ladder**, so we may assume they have **internet or
  other rich connectivity** to each other. The base mesh (LoRa, offline nodes) never depends on them.

---

## 1. Honest assessment of the operator's idea (keep the gold, cut the infeasible)

The idea: *use zombie/abandoned satellites + other left/abandoned carriers as a constellation that
holds a state/key the anchors seal records with; verify via Fourier/positioning + true RNG; degrade
anchors that disagree with the majority; run a very light blockchain-like system among the anchors.*

**What does NOT work (truth-telling):**
- **You cannot store state or keys *in* abandoned satellites.** You can't command them, can't write to
  them, and transmitting to most is uncontrollable and/or illegal (the FLTSATCOM pirates *transmit
  through* open transponders — they don't store anything, and it's a crime). Treat satellites as
  **read-only**, not as writable storage. ✂️ Discard "satellites hold our key/state."
- **Orbital positions are not secret.** TLEs are public; where a satellite is at time T is
  *predictable*. So position alone is **not** an entropy/randomness source. (It's still useful — see
  below — just not as a secret.)

**What IS gold (keep and amplify):**
- The *jointly-observed sky/airwaves* is a **free, un-owned, globally/regionally observable physical
  reference** no single party controls. You don't store in it — you **witness it together.**
- The un-gameable scarce resource that replaces Bitcoin's *energy/money* is **"having actually been
  present and observed the shared physical environment at time T from a real vantage point."** Call it
  **Proof of Shared Observation (PoSO).** It costs only a receiver, involves no currency, and is hard
  to fake across many independent, geographically-distributed observers.
- **Reputation degradation by agreement** (your 10-vs-2/4 example) is a sound, currency-free
  Sybil/fault control — reputation as *consensus weight*, not coins.
- A **very light, currency-free, threshold-signed append-only log among the anchors** is the right
  shape — but it's closer to **drand + Roughtime + Certificate-Transparency + NNS-governance, minus
  the coin** than to a blockchain. (Precedents to verify: *drand* / League of Entropy = threshold-BLS
  randomness beacon, no token; *Roughtime* = signed time where servers that lie produce a
  cryptographic proof of their own misbehavior; both currency-free and directly relevant.)

---

## 2. The concept: the Anchor Constellation

A small set of high-rung, internet-connected **anchor nodes** that, each **epoch**, jointly produce a
single **seal** over the lower tiers' state — secured by threshold cryptography, an
independently-verifiable physical observation, and reputation, with **no economic layer**.

### 2.1 What an anchor does each epoch
1. **Collect** the lower-tier log heads it's anchoring (the Pillar-2 STHs) → compute a Merkle root `R`.
2. **Observe the shared environment** and produce an *observation digest* `O_i` (see §2.2).
3. **Contribute to a threshold randomness round** (drand-style) → a jointly-produced, unpredictable,
   verifiable **epoch seed** `S` that no single anchor controlled.
4. **Cross-check** peers' observation digests for co-presence/agreement (§2.2).
5. **Jointly threshold-sign** the **seal**:
   `SEAL_e = ThresholdSig( R ‖ S ‖ beat_ref ‖ membership/reputation_state ‖ prev_seal_hash )`.
6. **Append** `SEAL_e` to the constellation's tiny append-only **seal-chain**; update reputations.

The seal-chain is the "very light blockchain": append-only, threshold-signed, replicated across all
anchors, self-governing — but **no mining, no coin, no global scale** (just the anchor set).

### 2.2 Proof of Shared Observation (PoSO) — the un-gameable input
Each anchor records what it hears from **common illuminators of opportunity** (broadcast FM/DVB,
LEO downlinks, even a zombie-satellite carrier) and ambient signals. Split the signal into two roles
— *this distinction is the key to making it actually work*:

- **Coarse, predictable features** (which sources are overhead, approximate Doppler, framing) → from
  public ephemerides, these are *predictable*, so they are **NOT entropy**. They ARE a checkable
  **"were you really observing the sky at time T from roughly where you claim?"** fingerprint →
  proof-of-time + proof-of-liveness + weak proof-of-location. Anchors cross-correlate the *common*
  component (everyone in view of source X heard X) to confirm co-presence.
- **Fine, unpredictable features** (scintillation, noise floor, exact multipath, atmospheric
  perturbation) → genuinely unpredictable, BUT **location-specific** (two distant anchors do NOT see
  the same multipath). So fine signal is **per-anchor entropy**, *not* a shared value.

→ Therefore the **shared** epoch seed `S` comes from the **threshold randomness round** (guarantees
agreement + unpredictability among anchors), with each anchor's fine-observation digest **mixed in**
as extra entropy, and the **coarse common features** used for **cross-verification** (PoSO), not for
the seed. (This cleanly fixes the "use the Fourier transform as the shared key" intuition: the Fourier
agreement *proves co-presence*; the shared secret comes from the threshold round.)

### 2.3 Reputation & degradation (your 10-vs-2/4, formalized)
- Each anchor carries a **reputation weight**. Each epoch, an anchor that (a) contributed a valid
  threshold share, (b) presented an observation digest consistent with the supermajority's
  co-presence check, and (c) signed the same `R`/`S`, **gains**; one that diverges **loses**.
- **Curve (proposed):** leaky-integrator / EWMA, *asymmetric* (down faster than up — trust is hard to
  earn, easy to lose), with a **hard floor > 0** (never permanent death → a returning/offline anchor
  can climb back; gateless), and a **partition circuit-breaker**: if a *large* fraction diverge at
  once, treat it as a network partition (or a possibly-honest minority being out-voted) and **freeze**
  degradation rather than nuke a side. Membership in the "trusted" set = reputation above a line the
  **verifier chooses** (reader-local, per Pillar 4 default).
- Degradation is **weight, not exclusion** — a low-rep anchor still participates; it just counts for
  less and verifiers may ignore it. This preserves the no-gating guardrail.

---

## 3. Answers to the four key questions

### Q1 — Who stores what / where / do we even need to store it?
**Store commitments, not content. Replicate the tiny head everywhere; push self-contained proofs to
the edge.**
- **Anchors store only the seal-chain** — per epoch ≈ `R ‖ S-commitment ‖ beat ‖ membership-delta ‖
  threshold-sig ‖ prev-hash` = a few hundred bytes. Decades of epochs = megabytes. Because it's tiny,
  **every anchor holds the whole thing** → no sharding, no "where," no single store to attack.
- **Anchors do NOT store the corpus / lower-tier data.** That stays with its owners. Each anchored
  party keeps its **self-contained proof** (its leaf + Merkle path to `R` + `SEAL_e`), verifiable
  offline forever against the constellation's public key — no live anchor needed (the OTS lesson).
- **Do we even need to store it?** Barely. The constellation is a **notary, not a vault.** The only
  durable state is the kilobyte-scale seal-chain (replicated) + edge-held proofs. This matches the
  ICP finding "strong for metadata/commitments, weak for blobs."

### Q2 — What does the degradation curve look like?
- Per-anchor reputation `r ∈ [floor, 1]`, updated each epoch:
  `r ← clamp( α·r + (1−α)·agreed )`, `agreed ∈ {0,1}` (or graded), **asymmetric** (use a smaller α on
  disagreement so it drops faster than it recovers).
- **Shape:** exponential decay on faults → slow logistic recovery on sustained correctness → hard
  floor (re-joinable) → **partition circuit-breaker** that suspends updates when divergence is
  mass-simultaneous (defends an honest minority during a split — the subtle failure mode).
- **Trusted set** = `{anchors : r ≥ θ}` where θ is **reader-chosen**. The constellation's effective
  threshold (k-of-n) is computed over reputation-weighted members, re-shared when weights change.

### Q3 — How does the system verify itself like the NNS does?
- The **seal-chain IS the governance ledger** (NNS "governance as a living append-only record"):
  anchor joins/leaves and reputation updates are themselves **threshold-signed epoch records.**
- **One stable public key via chain-key resharing** (the ICP gem): the constellation has a single
  **constellation public key** that **survives membership/reputation churn** through threshold-key
  *resharing*. Any lower-tier node verifies *any* epoch seal against **one constant key**, even as
  anchors come and go — exactly chain-key's "key identity decoupled from node identity."
- **Catch-up** like ICP's Catch-Up Packages: a new/returning anchor (or any verifier) validates the
  seal-chain from a known checkpoint forward — no full replay.
- **Break-glass** like lifeline→root: a minimal, rarely-used recovery path if the threshold wedges
  (e.g., a higher reshare-threshold quorum can re-init), so a stuck epoch can't brick the chain.
- **Security source = threshold crypto + PoSO + reputation. No work, no stake, no coin.** Sybil
  resistance comes from *having to actually be present and observe the shared sky from a real vantage
  point*, plus reputation earned over epochs — not from money.

---

## 4. Honest limits (so we design with eyes open)
- **Not Bitcoin-grade irreversibility.** A well-resourced adversary with many real receivers in the
  right places could in principle participate/observe. But this constellation isn't securing a global
  economy — it's a sovereign, non-economic notary among nodes that *earned their way up the ladder*.
  The bar is "make equivocation detectable, make faking presence expensive-in-effort, let an honest
  supermajority self-police" — achievable without coins.
- **PoSO ≠ perfect proof-of-location.** It's a *cost-in-effort* and *co-presence* signal, not a
  cryptographic GPS. Strength scales with observer diversity. State it; don't oversell it.
- **Partition is the hard case.** The circuit-breaker mitigates but doesn't eliminate the "which side
  is honest?" problem; ultimately the *reader* decides (reader-local trust again).
- **Coarse vs fine signal must be kept distinct** (§2.2) or the whole thing collapses into hand-wave.

---

## 5. Open flags / what to attack next
1. **Substrate choice:** (a) pure threshold beacon (drand-style, simplest, no sky), (b) PoSO-hybrid
   (threshold beacon + sky co-presence checks, the novel option), (c) something else. *Decision
   pending.* The novelty/value is in (b); the safety floor is (a).
2. **Epoch length:** how often do anchors seal? (Trades latency-to-strong-anchor vs. overhead.)
3. **Reputation params:** α, asymmetry ratio, floor, θ default, circuit-breaker threshold.
4. **Membership entry:** how does a node *become* an anchor without a gatekeeper? (Climb the ladder +
   be reputation-accepted by existing anchors via threshold vote — itself a seal-chain record. Keep
   it gateless: rejection isn't exclusion from the mesh, only from the anchor set.)
5. **Reticulum wiring:** seal-chain distributed over Reticulum (rngit-style); constellation public key
   published as a well-known destination; lower nodes fetch the latest seal + their proof on demand.
6. **Relationship to Pillar 4:** the constellation *is* a concrete instance of role-weighted threshold
   verification — so resolving Pillar 4's "gateless trust model" and this are the same problem.

---

## 6. One-paragraph concept (to attack next)

> A small, internet-connected **anchor constellation** seals the mesh's log roots once per epoch with
> a **threshold signature**, binding the root to a jointly-produced unpredictable seed and to an
> independently-verifiable **Proof of Shared Observation** of the ambient sky/airwaves (co-presence,
> not stored state). Anchors that diverge from the supermajority lose **reputation weight** on an
> asymmetric, floored, partition-guarded curve — never excluded, just discounted. The only durable
> state is a kilobyte-scale, fully-replicated, threshold-signed **seal-chain** (a notary ledger, not a
> vault); the data stays with its owners, who hold self-contained proofs verifiable forever against
> one **chain-key-stable constellation public key** that survives membership churn. It verifies itself
> the way the NNS does — governance as a living signed ledger, catch-up from checkpoints, break-glass
> recovery — but with **no blockchain, no currency, no fees, no token**: security comes from threshold
> cryptography, physical co-presence, and earned reputation.

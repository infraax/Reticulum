# Ideation Session 01 — The Six Pillars in Detail

> First design session for the Standard. Builds on `Standard/DISTILLATION.md` §A.
> Format per pillar: **how it works · principles · impact on Reticulum in practice.**
> Date: 2026-06-27.

---

## Governing constraints (decided this session)

**C1 — The Altitude Principle (layer, never wire).** The Standard is a layer *on top of*
Reticulum, flying **as close to the wire as possible without touching it**. Touching RNS 1.0's
frozen wire would fork the network and turn an open network into a permission-based one. The wire is
**the ground**: everyone walks free, no permission, just their feet (a vanilla node routes packets
untouched). Capabilities above ground are **trade-to-gain** — like a driver's license to go fast or a
passport+ticket to fly abroad. *You are never denied the ground; higher assurance costs you something
you contribute.* It is a **trade-based capability ladder, not a gate.** Trading ≠ being granted
permission. (Layer precedents: LXMF and `rngit` already ride on top of Reticulum this way.)

**C2 — Bandwidth tiering is mandatory.** LoRa floor ≈ 250 bps, MTU 500 B. Heavy crypto/proofs ride
capable bearers (WiFi/TCP) or are amortized; LoRa nodes carry only tiny artifacts (≈64 B tree head,
2 B suite tag, conformance flag). This is itself a "rung" of the altitude ladder — capability scales
with the bearer you can afford.

**C3 — Decisions parked:** Pillar 4's *reader-local trust* model is the working default but
**FLAGGED "to be considered"** — revisit alternative gateless trust models (pure web-of-trust,
transparency-log-reputation-only) before committing.

**Order of work:** Pillar 2 (logs) first — it's the substrate Pillars 1, 3, 4 all write into, and
it's nearly free on the wire. (See session 02.)

---

## Pillar 1 — Crypto-agility via a signed suite registry
**How.** Native RNS identity (Ed25519+X25519, unchanged) keeps doing transport/routing/addressing. A
second **suite-tagged attestation key** is published in announce `app_data`/Link-identify:
`{alg_id, suite_pubkey, sig_native(suite_pubkey ‖ alg_id)}`. `alg_id` names a *full suite* resolved
against an **append-only ALG_REGISTRY** (`ALG_INTRODUCE/RETIRE_FOR_SIGNING/POLICY_EPOCH`), where
**verification is never retired** and **algorithm N is witnessed by a quorum under N−1.**
**Principles.** Full-suite `alg_id`; key-commitment binds `(pk, alg_id)`; minimum acceptable suite is
a *reader policy*, not a format rule.
**Reticulum in practice.** PQ migration becomes a non-event (publish suite, dual-sign overlap, retire
for signing) with **zero wire change**. Native identity untouched. LoRa carries only the 2-B `alg_id`
+ key hash; full PQ key/sig fetched over a Link on demand.

## Pillar 2 — Append-only transparency logs + gossip equivocation detection
**How.** Each node keeps an MMR of its own statements; periodically publishes a ~64-B Signed Tree
Head in announce `app_data`. Peers gossip STHs; inconsistent histories fail a consistency proof and
**anyone** can prove the equivocation. *(Detailed design: session 02.)*
**Principles.** Append-only; inclusion + consistency proofs; equivocation detectable by anyone
(Certificate-Transparency model = pure verification, zero gatekeeping).
**Reticulum in practice.** Reticulum already broadcasts signed announces and Transport Nodes already
cache them → they become natural **witness/log-mirrors (verifiers, not authorities)**. Enables "is
this the same, consistent identity?" Hardens against key-substitution / forged-parallel-identity.
LoRa-safe (STH = 1 packet; proofs fetched on demand). `rngit` is a special case.

## Pillar 3 — Public anchoring for tamper-evidence
**How.** Periodically anchor a log's Merkle root to an external witness (OTS→BTC, opt. ETH);
self-contained proof propagates back into the mesh.
**Principles.** Self-contained offline proofs (no live service to verify); multi-witness
orthogonality; **core verifies with no chain** — anchoring is optional strong long-horizon witness.
**Reticulum in practice.** Internet **gateway nodes anchor on behalf of the mesh**; proof flows back
over Reticulum (rngit pattern). LoRa-only nodes never touch a chain yet hold self-contained proofs.
No new privileged role; if gateways vanish, gossip verification still works.

## Pillar 4 — Role-weighted / threshold verification (no economics, no gating)
**How.** Collective claims (canonical release, name→hash, "this STH is authoritative") use a
**threshold signature** (FROST/threshold-Ed25519 today; threshold-BLS for compactness) among
co-signers; **the verifier applies its own policy on whom to weight.**
**Principles.** Weight by role/reputation, never stake; the *reader* decides the quorum; no
authority, no slashing — take ICP threshold *verifiability*, leave its permissioned set.
**⚠ FLAGGED "to be considered"** (C3): reader-local trust is the default but the gateless trust model
is not yet settled.
**Reticulum in practice.** Unlocks trustable software distribution (rngit++ k-of-n), an opt-in name
directory (solves "find my friend's hash" without a registry), community spec-version blessing — with
no foundation, because the quorum is whoever the verifier weights. Threshold-BLS ≈ 96 B → LoRa-OK.

## Pillar 5 — Conformance / continuous-validation harness (the moat)
**How.** Canonical test vectors (identity derivation, destination hashing, announce signing, Link
handshake + ratchet, resource transfer, suite-envelope) + a language-agnostic runner every
implementation runs in CI; results publishable as transparency-logged attestations.
**Principles.** Continuous deterministic/statistical cross-implementation validation (Fishtest is the
real moat); executable spec made enforceable.
**Reticulum in practice.** Structurally prevents wire-format drift across RNS-Python / reticulum-rs /
microReticulum / go-reticulum (the post-founder slow-fork risk). Nodes may advertise "passes suite
vX" and peers may *prefer* conformant peers — but nobody is blocked. Gives a new implementation
(full-stack ESP32) day-one trustworthiness.

## Pillar 6 — Graceful degradation + verification ≠ permission
**How.** Not a separate mechanism — the **invariant every pillar must satisfy**: opt-in, additive,
bearer-negotiated; failure degrades *assurance*, never *connectivity*.
**Reticulum in practice.** No registry → last-known suites. No anchor gateway → gossip verification.
No trusted quorum → verify individually. No Standard at all → route/message as today. The Standard is
**never** a precondition for joining the mesh or relaying a packet.

---

## What a node operator experiences
Nothing, until they want assurance. Vanilla 1.3.5 node works untouched. Opting in: generate a
suite-key (P1), log statements + announce a 64-B STH (P2), optionally let a gateway anchor (P3),
choose whose quorums to trust (P4), prove conformance (P5). Wire unchanged; no one gatekept; Transport
nodes became witnesses, gateways became anchors, `rngit` became one instance of a general fabric.

## Open questions carried forward
1. Altitude principle accepted as the hard frame (✔ this session).
2. Pillar 4 gateless trust model — **to be considered.**
3. Specify Pillar 2 first (✔ → session 02), reintroducing the unconventional-signal methods.

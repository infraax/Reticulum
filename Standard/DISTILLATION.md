# The Standard — Distillation of Source Reports

> **Purpose.** This is the working knowledge base for designing **"the Standard"**: a way for
> independent implementations / nodes in a sovereign, uncentralizable network (the Reticulum
> context) to **verify each other as legitimate without locking the network or gating access**.
> *Verification ≠ permission* is the load-bearing rule. The reports below were produced for a
> different project (N.A.P. — a 30-year sovereign personal archive on a forked ICP + Reticulum +
> Bitcoin/Ethereum-anchoring stack). We are **not adopting ICP or N.A.P.** — we are mining the
> *concepts, cryptographic patterns, and architectural disciplines* they discovered.
>
> **How to use.** §A = the synthesis (the spine of the Standard — read this first). §B = per-report
> distilled insights (what each report gives us). §C = reusable pattern catalog. §D = open tensions
> + the guardrail. Source reports live in `Standard/source-reports/` (10 files, deduped from 12).
>
> Status: living document. Date: 2026-06-27.

---

## §A — The synthesis (the spine of the Standard)

Reading all ten reports together, one coherent design keeps assembling itself. The Standard is
**verification-first, append-only, crypto-agile, transparency-logged, and gateless.** Six pillars,
each independently supported by multiple reports:

1. **Crypto-agility via a signed algorithm-suite registry** *(reports 02, 05)* — the single most
   important decision for anything meant to last. `alg_id` names a *full suite* (not a primitive);
   an **append-only ALG_REGISTRY** where **retirement-for-signing is policy but retirement-for-
   verification never happens**; key-commitment binds `(pubkey, alg_id)` into signed data. This is
   exactly the "capability/crypto-suite negotiation" pillar proposed earlier for Reticulum — it lets
   the network add post-quantum or new primitives **without ever forking the wire**.

2. **Append-only transparency logs + gossip equivocation detection** *(reports 03, 04, 06)* — the
   RFC 6962 / Certificate-Transparency model is the purest form of *verification without permission*:
   anyone can verify inclusion/consistency; nobody is gatekept. Merkle Mountain Ranges for the
   monotonically-growing log; nodes gossip Signed Tree Heads so a forked/equivocating log is
   **cryptographically detectable** by anyone. This is the literal answer to "how does one
   implementation verify another is legit."

3. **Public anchoring for tamper-evidence** *(report 03)* — periodic Merkle roots witnessed on an
   external, uncontrollable substrate (OpenTimestamps/BTC, optionally ETH) so existence/ordering is
   provable to any future verifier with **no trust in the operator and no live dependency on any
   calendar/service**. Multi-witness = orthogonal failure modes.

4. **Role-weighted / threshold verification — no economics, no gating** *(reports 04, 07, 08, 09)* —
   take the *cryptographic verifiability* of threshold signatures and chain-key (a group behaves as
   one verifiable party; one static public key survives membership rotation) and the *quorum
   structure* of role-weighted voting — but **leave** the permissioned node set, tokens, slashing,
   and central canisters. Weighted-by-role, not by stake; quorum, not authority.

5. **A conformance / continuous-validation harness as the real moat** *(report 10)* — Stockfish's
   actual moat isn't any algorithm, it's **Fishtest**: continuous statistical (SPRT) validation of
   every change. The Standard's analogue is a **cross-implementation conformance + interop test
   suite with canonical test vectors**, run in CI by every implementation. This is what *operationally*
   prevents silent wire-format drift across forks — the executable spec made enforceable.

6. **Graceful degradation + "verification ≠ permission"** *(reports 01, 09)* — design so failure is
   **partial, observable, recoverable**; never require every part to be trustworthy for the whole to
   be useful. And hold the guardrail: ICP's own documented weakness is a *permissioned set + powerful
   central canisters* — precisely what we must NOT import. Verification is something anyone can *do*;
   it must never be something anyone must be *granted*.

**The one-line thesis:** *The Standard is a signed, suite-versioned, append-only transparency format
plus a conformance harness, such that any node can verify any other node's outputs and any
implementation can prove its own conformance — with anchoring for tamper-evidence and threshold/role
verification for collective claims — and at no point does verifying require permission.*

---

## §B — Per-report distilled insights

### 01 — Thirty-year threat model (7 adversary classes) `source-reports/01`
*What it is:* threat model for a long-lived signed archive; 7 adversary classes with 2026 baseline + 2056 projection.
**Transferable to the Standard:**
- **"Crypto buys integrity, not truth, and only as long as primitives hold."** A signature binds bits to a key, not bits to reality. The Standard can prove *provenance + authenticity*, never *veracity*. Say so explicitly.
- **Mosca's inequality** (X secrecy-lifetime + Y migration-time > Z time-to-CRQC ⇒ already exposed). Drives the crypto-agility mandate; CRQC 10-yr probability now **28–49%** (rising).
- **Three classes are outside cryptography**: self-falsification, ingestion/semantic deception, AI-agent adversaries. The Standard must not pretend to solve these.
- **Design principle (load-bearing): degrade gracefully** — "bounded regions of corruption/compromise should be detectable, isolable, survivable without invalidating the remainder." A standard that needs every part trustworthy to be useful won't survive its horizon.
- Harvest-now-decrypt-later is the *null hypothesis*; supply-chain (xz, Juniper) and silent corruption are tractable with diversity + reproducibility.

### 02 — Post-quantum cryptographic primitives `source-reports/02`
*What it is:* primitive selection (sig/hash/KEM), hybrid construction, **crypto-agility envelope**, 30-yr key mgmt.
**Transferable to the Standard (this is the crown jewel):**
- **The crypto-agility envelope (§B.5)** ≈ the Standard's spine. Key rules:
  - `alg_id` = **full-suite identifier** (scheme + pre-hash + component order), an integer — *not* a primitive name. Kills JOSE-style `alg` ambiguity / mix-and-match.
  - **ALG_REGISTRY is append-only in the verification direction.** `ALG_INTRODUCE` / `ALG_RETIRE_FOR_SIGNING` / `POLICY_EPOCH_BUMP`. **Introduction of algorithm N is witnessed by a quorum signing under algorithm N−1** → chains forward forever.
  - **Key-commitment**: every signature input covers `H(pk ∥ alg_id)`; `key_id` includes `alg_id` (a key is a *key-in-an-algorithm*, not raw bytes).
  - **Reference implementations pinned + hashed** in the registry, so a 2055 verifier reproduces bit-exact verification of a 2028 signature.
  - **Minimum-acceptable algorithm tier is a *reader* policy, not a *format* property** — the format preserves everything; the reader chooses what to trust. (Directly serves "verification not gating.")
- **The Juniper Dual_EC lesson**: *"agility without a signed, enforced introduction/retirement policy is worse than no agility."* (ScreenOS had pluggable RNG + no policy → silent decade-long backdoor.)
- **Hybrid composite signatures**: Ed25519+ML-DSA-65 per-entry; SLH-DSA (hash-based, most conservative) primary for structural sigs; LMS/HSS (stateful, HSM) for root. A break in *either* leg leaves entries verifiable. Hybrid mandatory through ≥2035.
- Hashes: BLAKE3 (content, throughput) / SHA-512 (Merkle, collision margin) / SHA-256 (external-interop only) / SHA3 as diversity.

### 03 — Public-chain anchoring & synthesis `source-reports/03`
*What it is:* OpenTimestamps deep-dive, BTC/ETH anchoring, multi-chain threat model, crypto-agility staging, genesis irreversibles.
**Transferable to the Standard:**
- **Self-contained proofs > live services.** An upgraded OTS proof verifies forever against block headers alone — *"calendars are an availability convenience, not a trust root."* Design the Standard's proofs to be **verifiable offline with no dependency on any server.** (The deepest "no gating" pattern.)
- **Client-side blinding**: only a nonced digest leaves the node; witnesses never see content. Privacy without a privacy server.
- **Multi-witness orthogonality**: BTC (PoW capex) + ETH (PoS burnable stake) fail independently. Submit to ≥3 calendars + self-hosted + direct fallback.
- **Forgery defense is public witnessing, not cryptography** — publish roots where they can't be retroactively altered (DID doc, CT logs, pinned posts).
- **Genesis irreversibles** (decide once, locked forever): hash-composition for root commitments; the genesis key + custodian set; the **envelope schema must be maximalist & forward-compatible** ("include every field that might ever matter, even if 99% empty").
- **Append-only is sacred**: "any proposal requiring migration of historical entries is refused categorically — it would invalidate the anchored root chain. Future verifiers carry a *library* of historical verifier code, not a single current implementation."

### 04 — Network topology & distributed operation `source-reports/04`
*What it is:* transport-portability (Tailscale/Headscale/WireGuard), role taxonomy, BFT under role asymmetry, audit protocol, geo-distribution.
**Transferable to the Standard:**
- **Transport-portability as a discipline**: keep state declarative/replayable (one git repo, IaC), bind apps to stable addresses, so the substrate underneath can change in a day. Reticulum already *is* bearer-agnostic — this is the operational mirror.
- **Tailnet Lock pattern**: every new node key must carry a signature from a designated signing node; BLAKE2-chained authority-update log = tamper-evident. A **key-transparency log** for membership — verification, not a gatekeeper.
- **Role-asymmetric BFT**: nodes are *not* identical peers; roles (ingress/storage/witness/anchor/audit/...) have asymmetric authority. **Weighted quorum** (weight by role, e.g. witness 3 / anchor 3 / audit 2 / storage 2 / ingress 1; 2/3-of-weight threshold) generalizes PBFT's uniform-peer assumption.
- **Threshold-BLS aggregation** on the two consensus-critical global statements ("this STH is authoritative", "this anchor root is legitimate") → classical 1/3 Byzantine tolerance on the critical path while keeping high-volume paths lightweight.
- **Audit protocol** (4 properties): **state** (Merkle-root equivalence, pairwise compare, binary-search divergence), **retrievability** (challenge-response PoR, 1−(1−f)^c detection), **anchoring** (SPV proof), **behaviour** (availability-on-challenge SLA, not heartbeat). Randomness from drand / BTC block hash.
- **Explicitly NOT Filecoin**: no adversarial market, no Sybil economics, no slashing. Redundancy *between layers* gives "impossible to corrupt at all layers simultaneously." ← aligns with the no-gating guardrail.
- **Equivocation detection by gossiped STHs** — a forked log is caught by anyone comparing heads.

### 05 — Corpus data schema & cryptographic entry spec `source-reports/05`
*What it is:* the concrete signed-envelope/entry format, signature scope, content-addressing, Merkle/anchor binding, verification procedure.
**Transferable to the Standard (the concrete envelope design):**
- **Signature scope rules — exact and worth copying**: sign canonical bytes with post-signing fields *removed* (`entry_id`, `signature`, `merkle_proof`, `anchor_refs`, `annotations`, `state`, mutable pointers). Then content-address (`CID`/multihash over the signed envelope) so mutating/losing the signature changes the ID.
- **Canonical encoding for 30-yr durability: JCS (RFC 8785 JSON)** primary — "a forensic reader in 2056 with nothing but a JSON parser and the spec can verify a signature"; deterministic-CBOR as binary mirror. (Choose the most *survivable* encoding, not the most compact.)
- **Content addressing**: CID v1 / multihash / BLAKE3 — self-describing + algorithm-agile (swap hash code, tooling unchanged).
- **Hybrid signature blob format** (fixed-layout: magic, version, alg_id, ed25519_sig, mldsa_sig) + **AND-combiner verification** (both must pass).
- **Merkle binding (RFC 6962)** with domain-separation prefixes (`0x00` leaf / `0x01` internal) to stop second-preimage; **4-step verification** (sig → Merkle inclusion → root inscribed in named tx → block in canonical chain).
- **Supersession, not deletion**: logical retirement via forward pointer; original bytes + anchor proof preserved. "Does not delete and does not lie about history."
- **Schema additive-only**: maximalist v1, new fields nullable, never rename/retype.

### 06 — Corpus capture / data pipeline `source-reports/06`
*What it is:* practical capture daemons + tiered storage + integrity tooling (the most implementation-level report).
**Transferable to the Standard:**
- **Integrity with zero external infra**: inline `sha256` **hash-chain per line** (`prev_hash` links) + **daily Merkle-root manifest signed with `ssh-keygen -Y sign`** (verifiable offline against `allowed_signers`). Tamper-evident, grep-able, no servers. A minimal, dependency-free transparency-log primitive — good template for a low-end Reticulum node.
- **Schema-drift survival**: validate twice (write + ingest); `extra="allow"` so future fields persist before the model knows them; **additive-only within a major version.**
- **Provenance tagging**: every record carries an `ingest_provenance` tag so downstream consumers can *weight by quality* — provenance as data, not a gate.
- **Canonical time** (`t_epoch` everywhere) + ULID session ids (lexicographically sortable).
- **3-2-1 (→4-2-2)** redundancy; append-only sync (Send-Only→Receive-Only) so deletions never propagate; ZFS scrub for bit-rot self-heal.
- Rejected alternatives are instructive: git-lfs (history rewritable), sigstore (leaks filenames to public log), restic-only (opaque, kills grep-ability) — **"plain, verifiable, offline" beats "managed."**

### 07 — ICP audit-only governance & canister storage `source-reports/07`
*What it is:* how to strip NNS of economics and reuse its skeleton as an append-only audit ledger; canister storage limits & 30-yr upgrade discipline.
**Transferable to the Standard:**
- **Strip the economics, keep the skeleton**: a DAO is structurally "authenticated proposers + typed payloads + weighted voting + autonomous execution." Drop tokens/maturity/rewards/rental/KYC; keep the **typed-proposal + role-weighted-vote + append-only record**. (Methodology: separate mechanism from economics.)
- **Governance as a living append-only ledger**: every state-affecting decision is an immutable, hash-chained, witnessed record. "The audit record *is* the value; pruning it destroys what the system exists to prove." **Never prune.**
- **Role-weighted voting**: replace stake with `role_weight_for_topic(role, topic)`; per-topic followee delegation; escape-hatch where a supermajority of *all* roles can override a captured role.
- **Lifeline → Root → everything escape topology**: a minimal break-glass canister that can recover the controller if the main governance canister wedges. "The only topology that survives a catastrophic governance bug over 30 years." (Pattern: a tiny, almost-never-changed recovery root above the mutable core.)
- **Upgrade discipline for longevity**: keep all durable state in stable structures; **empty `pre_upgrade`**; **versioned schema headers + additive-only + lazy migration**; **snapshot-before-upgrade**; **Wasm-hash-attested deploys**; "**the archive archives its own reconstruction instructions**" (source + toolchain stored alongside artifacts).

### 08 — ICP identity & stack synthesis (take/leave/adapt) `source-reports/08`
*What it is:* fork Internet Identity, Motoko-vs-Rust, and the consolidated **take / leave / adapt / open** lists.
**Transferable to the Standard:**
- **The take/leave/adapt/open methodology itself** — the cleanest way to mine any system for reusable parts. Apply it to Reticulum and to these reports.
- **Chain-key is the killer "verification not permission" primitive**: one **static public key per group that survives full membership rotation** (key identity decoupled from node identity, via NIDKG + resharing). Anyone verifies the group's output against one constant key — no permissioning. *This is the single most important borrowable idea for "how one implementation verifies another."*
- **Fork, don't rebuild** security-critical machinery (WebAuthn/delegation) — reuse is cheaper than a fresh audit surface.
- **Identity continuity as a discipline, not a gadget**: maintain 3–5 concurrent authorized devices; fixed-cadence rotation; SLIP-39 M-of-N cold backup; time-locked recovery. (Continuity is structural.)
- **Hybrid language posture**: Rust for the critical/auditable path, lighter language for aux — and *"do not bet a critical component on a thing with five maintainers and a 0.x compiler."* (Maps to: build the Standard's reference verifier on the most boring, durable, widely-audited base.)

### 09 — Inside the Internet Computer (DFINITY's cryptographic bet) `source-reports/09`
*What it is:* how ICP's chain-key cryptography actually works, and where its risks lie.
**Transferable to the Standard:**
- **Chain-key family** = the deep pattern: **threshold BLS** (a subnet behaves as one party; one fixed public key; new/lagging verifiers check output with a single constant-size key via **Catch-Up Packages**), **threshold ECDSA/Schnorr** (group custodies external keys, secret never reconstructed), **vetKD** (derive keys without materializing a master secret). **Resharing rotates membership without changing the public key.**
- **Governance executes on-chain, automatically** (no hard fork / off-chain coordination) — powerful, but…
- **…the documented weakness is the lesson we invert**: liveness depends on a **permissioned node set** and a small number of **very powerful central canisters** whose compromise cascades. **This is exactly what the Standard must NOT replicate.** Take the threshold-verifiability; leave the permissioning/centralization.
- Constant-motion crypto (primitives still being redesigned under live keys) is a *risk* signal: prefer settled primitives + agility over bleeding-edge.

### 10 — Stockfish as a geodesic-finder (NNUE paradigm) `source-reports/10`
*What it is:* how Stockfish works and which of its ideas transfer cross-domain; ostensibly off-topic, but two ideas are directly load-bearing.
**Transferable to the Standard:**
- **Fishtest is the real moat** — *"build SPRT-style validation infrastructure from day one; whatever you transfer to, build the equivalent continuous-validation pipeline."* → **The Standard's conformance/interop test suite is the equivalent moat.** Continuous, statistical, automated cross-implementation validation is what actually keeps a multi-implementation ecosystem coherent. This is pillar 5 of §A.
- **The transfer-isomorphism checklist** (when does a paradigm move to a new domain?) is a reusable *methodology* for judging which report-concepts actually fit Reticulum vs. which are seductive mismatches. Most candidates fail ≥1 criterion — discipline against over-borrowing.
- **"Better features beat wider layers"** + **hybrid symbolic-neural** — meta-lesson: a small, well-chosen, *inductive-bias-rich* design beats a big undifferentiated one. For the Standard: a tight, opinionated, well-specified core beats a sprawling configurable one.
- **The tooling-gap insight**: the highest-leverage contribution is often *missing infrastructure* (a portable NNUE framework), not a new algorithm. Analogue: the missing **executable-spec + conformance harness** is the Standard's highest-leverage artifact.
- (Speculative/unorthodox bonus, parked: NNUE-as-paradigm — CPU-local, SIMD, sparse, incrementally-updatable nets — is a candidate "unorthodox sensing/compute" technique for the *other* thread, not the Standard core.)

---

## §C — Reusable pattern catalog (cross-report)

| Pattern | Source reports | Use in the Standard |
|---|---|---|
| **Suite-versioned signed envelope** (`alg_id`=full suite, key-commitment) | 02, 05 | Core record format; PQ migration without forks |
| **Append-only registry, witnessed N by N−1** | 02 | Algorithm lifecycle; never breaks old verification |
| **Append-only transparency log + MMR + gossiped STH** | 03, 04, 06 | How nodes verify each other; equivocation detection |
| **Self-contained offline proofs** (no live service to verify) | 03, 06 | "No gating" — verification needs no server |
| **Public anchoring, multi-witness, orthogonal failure** | 03 | Tamper-evidence to any future verifier |
| **Chain-key: one static pubkey survives membership rotation** | 08, 09 | Group-level verifiability without permissioning |
| **Threshold sigs + role-weighted quorum (no economics)** | 04, 07, 09 | Collective claims; Byzantine tolerance, gateless |
| **Lifeline→Root break-glass topology** | 07 | Survive a catastrophic bug in the mutable core |
| **Conformance/SPRT continuous validation harness** | 10, (04) | The moat: keep implementations interoperable |
| **Take/leave/adapt/open + isomorphism checklist** | 08, 10 | Disciplined mining of systems & reports |
| **Graceful degradation (partial/observable/recoverable)** | 01 | Survive the unknown 2041 adversary |
| **Reference-impl pinned + hashed; archive your own rebuild** | 02, 07 | 30-yr verifiability of historical outputs |
| **Canonical, survivable encoding (JCS) + domain separation** | 05 | A 2056 reader verifies with just a JSON parser |
| **Provenance as weight, not gate** | 06 | Quality signaling without exclusion |
| **Maximalist, additive-only schema; supersede ≠ delete** | 03, 05, 06 | Forward-compatibility; honest history |

---

## §D — Open tensions & the guardrail

**The guardrail (user-stated, non-negotiable):** *Do not lock the network or gate access — that's not
the way.* Every pattern above is admitted only in its **verification** form, never its **permission**
form. The recurring temptation across these reports is centralization-for-convenience (ICP's
permissioned set + central canisters, a CA that issues role certs, a registry mutation authority).
We take the cryptographic *verifiability* those provide and **leave** the gatekeeping.

**Tensions to resolve when we design:**
1. **Governance vs. uncentralizability.** Reports 07/08/09 lean on a controlling authority (root
   canister, offline CA, operator key). Reticulum's ethos forbids privileged nodes. → Resolve via
   *transparency logs + threshold quorums + public anchoring* (anyone verifies; no one rules), not a
   controller.
2. **Role-weighting needs a role assignment.** Who says a node has weight 3? In N.A.P. it's the
   operator/CA. In a gateless network it must be *self-declared + reputation/transparency-verified*,
   or per-verifier policy (the reader decides whom to weight) — echoing report 02's "min tier is a
   reader policy." Open.
3. **Anchoring depends on external chains** (BTC/ETH). Acceptable as *optional tamper-evidence*, but
   the core must verify with no external chain (self-contained proofs, report 03) so the Standard
   isn't hostage to any chain's survival.
4. **Conformance harness governance.** A test suite everyone runs is great — but who curates the
   vectors? Keep it minimal, append-only, and itself transparency-logged (don't recreate a gatekeeper
   in the QA layer).
5. **What's truly cryptographically soluble** (report 01): integrity, authenticity, timing — yes.
   Truth, intent, semantic legitimacy — no. The Standard must scope its promises honestly.

---

## §E — Candidate shape of "the Standard" (to brainstorm from)

A first sketch, assembled from §A–§C, for us to attack:

> **A signed, suite-versioned, append-only record + transparency-log format, with:**
> - a **canonical survivable encoding** (JCS/CBOR) and **content-addressed IDs** (multihash);
> - an **append-only algorithm-suite registry** (witnessed N-by-N−1) giving PQ-agility without forks;
> - **per-record hybrid signatures** with key-commitment;
> - **append-only logs** (MMR) whose heads are **gossiped** for equivocation detection and
>   **periodically anchored** to an external witness for tamper-evidence;
> - **threshold/role-weighted attestations** for collective claims (gateless, no economics);
> - a **conformance + interop test-vector suite** every implementation runs in CI (the moat);
> - **reference verifiers pinned + hashed** so any historical record verifies forever, offline;
> - and a hard **"verification ≠ permission"** invariant throughout.

That gives any Reticulum implementation a way to **prove it speaks the protocol** and any node a way
to **verify another's outputs and claims** — without a registry, a CA, a token, or a gatekeeper.

---

*Next: brainstorm against §A and §E. The crypto-agility envelope (02/05) + transparency-log
verification (03/04) + chain-key group-verifiability (08/09) + conformance moat (10) are the four
threads most likely to form the actual design.*

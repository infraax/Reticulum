# Part 4 — Identity, code generation, and the sovereign stack synthesis

Part 4 closes the N.A.P. technical reference. It treats identity as a **30-year continuity problem rather than a login problem**, evaluates DFINITY’s Motoko-plus-Caffeine pitch against a single-operator threat model, and consolidates Parts 1–3 into four cross-referenced lists the operator can hand to an implementation contractor tomorrow. The headline finding: Internet Identity is the only part of the DFINITY identity stack worth forking; Caffeine is irrelevant to any N.A.P. critical path; and the synthesis of what to take from ICP is shorter and sharper than the foundation’s marketing implies.

-----

## Section F — Internet Identity, passkeys, and authentication

### F.1 Internet Identity protocol, one layer below the spec

The II canister is not a user database. It is a **canister-signing delegation authority** that issues BLS-backed delegations from device-held WebAuthn keys to short-lived browser session keys. The entire architecture assumes a single II canister on the NNS subnet,  mutually authenticated with relying canisters through the standard IC subnet signature verification — there is no II-specific crypto at the IC boundary.

The per-dapp principal derivation, in full, is:

```
seed       = SHA-256( |salt| · salt · |anchor| · anchor · |rel_canister_id| · rel_canister_id )
user_id    = SHA-224( |ii_canister_id| · ii_canister_id · seed ) · 0x02
```

The salt is a **32-byte value** initialised via `raw_rand` on the II canister’s first call and persisted  in the header of stable memory.  The `rel_canister_id` is effectively the **frontend origin** — literally the canister ID serving the frontend, or a hostname in the `alternativeOrigins` list. Changing origin invalidates all derived principals;  the `derivationOrigin` field in the `authorize-client` postMessage exists solely to pin principals to a canonical origin across cosmetic URL changes.   **The privacy guarantee is salt-conditional and collapses against any party that holds the seed** — including any node provider on the II-hosting subnet.   That is acceptable on the public IC because the NNS subnet is large and politically stable; for a 7-node private N.A.P. subnet it is a near-total erosion of the per-dapp unlinkability story, which is one reason F.3 recommends stripping that feature outright.

The **delegation chain** is a single CBOR object containing `{ pubkey, expiration, targets? }`   signed by a device key; the relying canister’s session then signs every ingress with the session key under that delegation. The default `maxTimeToLive` the II frontend sets is **30 minutes**;  the absolute ceiling accepted by the canister is **30 days**  (the spec’s `ii-spec.mdx` is explicit; the older 8-day number some community notes cite is a stale value). Delegations are unscoped by default  — `targets` is almost never populated on the public IC. The session key itself lives only in browser storage for the II origin; II does not use `localStorage` for long-lived session material, which is why a browser restart forces WebAuthn re-tap.  

The **anchor record** (`src/internet_identity/src/anchor_management/`) carries, per device: a `pubkey` (WebAuthn credential public key in COSE), a `credential_id`, `purpose` (`authentication` or `recovery`), `key_type` (`platform`, `cross_platform`, `seed_phrase`,  `browser_storage_key`),  a `protected` flag, and metadata including `last_usage_timestamp`. The `protected` flag locks the device so that **only that device can remove itself**   — its single purpose is to prevent a hot attacker with one compromised device from burning down the recovery path. Tentative device registration has a **15-minute** verification window  (`tentative_device_registration`).

The II canister’s **stable-memory layout is hand-rolled, not `ic-stable-structures`**. Roman Kashitsyn’s write-up on mmapped.blog documents the structure: a 512-byte header (magic `IIC`, min/max anchor range, 32-byte salt, entry count) followed by 2 KiB blocks, each holding one anchor’s Candid-encoded record.  Anchors are allocated sequentially starting at **10000**.  The `pre_upgrade` hook does nothing; the `post_upgrade` hook only refreshes in-memory indexes.  This is older than `ic-stable-structures` and predates it by architectural design — the II team prioritised upgrade atomicity under time pressure when the NNS launched.  For N.A.P. this is a non-issue; a fork can be migrated to `ic-stable-structures` during stripping and will have the same semantics.

### F.2 WebAuthn reality after Internet Identity 2.0

Internet Identity 2.0 (released 2025, hard-cutover planned for **26 January 2026** at `id.ai`)  rebuilt the WebAuthn path around **discoverable credentials (resident keys)**. The frontend now calls `navigator.credentials.get` without presenting a credential ID list, so the user no longer types an anchor number.  Under the hood this means every II 2.0 credential is a discoverable passkey that lives in the platform authenticator’s keystore with its rpId, and the browser enumerates them.

The authenticator-selection policy is strict: `authenticatorAttachment: "platform"` is enforced, which deliberately excludes cross-platform Bitwarden-style entries from the selection UI on the main flow. Cross-platform YubiKeys still work, but only through a separate “add security key” path. **The “verified compatible” list as of the 2.0 rollout** is iCloud Keychain, Windows Hello, Google Password Manager, Samsung Password Manager, 1Password, Bitwarden, and YubiKey 5; Dashlane, NordPass, and Ledger devices have confirmed bugs DFINITY is still working through. 

The **sync-passkey problem** is real and unresolved at the protocol level. When Apple Safari 16.2+ generates a WebAuthn credential, the private key is synced across iCloud Keychain.  II has no way to detect or prevent this — WebAuthn offers no `isBackupEligible` gate II is currently configured to act on, and there is no remote-attestation ceremony that would reveal a credential’s synchronisation properties in a trustworthy way. The forum thread `/t/internet-identity-and-icloud-private-keys-sync/22373` is DFINITY’s public acknowledgement that **“hardware-bound” is an aspirational description, not an enforced property** for platform authenticators on Apple hardware. For a Netherlands-based operator whose family member in Poland is co-authorised, this is strictly a feature: it means a single Apple ID authorises a device at both locations without an extra registration ceremony.  For an adversarial-threat operator it would be a disqualifier. N.A.P. should choose explicitly: either accept sync-passkeys and rely on Apple ID / Google account hardening as the additional perimeter, or force cross-platform-only devices through a forked II that rejects `platform` attestations.

### F.3 Stripping II for a single operator

The single-operator case is small. There is exactly one anchor. Per-dapp unlinkability has zero value when every N.A.P. canister belongs to the same operator. The captcha-gated registration flow  is irrelevant when anchors are not publicly creatable. The anchor-range allocation logic and sharding affordances exist solely because public II must handle tens of millions of users; a N.A.P. fork can delete the entire anchor-range header and keep a single fixed anchor.

What remains after stripping is **roughly 30–40% of the II codebase** and is exactly the part that is expensive to rewrite:

- The WebAuthn registration and assertion handlers (COSE key parsing, attestation-object handling, origin checks, signature counter tracking).
- The canister-signature scheme that lets the II canister sign delegations verifiable under the IC root key,  including certified-variable plumbing for the delegation seed.
- The delegation chain construction and `prepare_delegation`/`get_delegation` pair.
- The device-management UI — the hardest thing to get right in practice because it is where cold-recovery failures originate.

The recommendation is unambiguous: **fork Internet Identity, replace the per-dapp seed derivation with a constant seed tied to the operator principal, remove captcha and anchor-allocation logic, remove the OpenID-Connect credential path entirely, and retain the full device-management and delegation machinery**. A from-scratch WebAuthn implementation is a foot-gun — the COSE-to-IC signature plumbing alone is a multi-month project and a direct audit target. Reuse is cheaper than rewrite here.

One modification is worth considering: flip the protocol defaults to favour **cross-platform-only authenticators** (YubiKey 5/6, Feitian, Nitrokey) for the primary authentication path, and allow a platform authenticator only as a convenience device that can be revoked at any time. This preserves the hardware-bound security property for the primary identity while letting the operator use Touch ID for daily operations.

### F.4 Identity continuity over 30 years

The 30-year horizon is where WebAuthn’s device-bound model breaks down most aggressively. A YubiKey 5 series  was introduced in 2018 and is still sold in 2026 — an eight-year run. At that cadence the operator will live through **three to five hardware-key generations** before 2056. Touch ID hardware is replaced every 3–6 years as the host device cycles. iCloud Keychain and Google Password Manager have no stability commitment across that horizon; both the business entities and their sync protocols will change.

The continuity strategy has to be structural, not cryptographic:

**Always maintain 3–5 concurrent authorised devices per anchor.** II permits this natively and the cost is zero.  The target mix for the N.A.P. operator is: two current-generation YubiKeys stored in two physical locations (Netherlands primary, Poland secondary), one platform authenticator on the daily-driver laptop, one platform authenticator on the phone, one cross-platform recovery YubiKey held by the designated successor. When any device ages out, register the replacement, confirm the replacement works, then remove the old device.  This is the only robust invariant; everything else is defence in depth around it.

**Rotate on a fixed cadence**, every 18–24 months, regardless of whether a device has failed. Human operators forget. A calendar-driven rotation removes the cognitive load. The rotation ceremony is standard II device management; the only discipline required is to do it.

**The II recovery phrase is the cold fallback and it is not pure BIP-39.** The II-generated phrase prefixes the mnemonic with the anchor number as its first token  — the forum thread `/t/adding-custom-recovery-phrase-using-hardware-wallet-with-ic/30667` confirms this  — and the underlying entropy appears to be 256-bit mapped to 24 BIP-39 words.   It is not interchangeable with a Ledger or Trezor BIP-39 phrase because of the anchor prefix  and because the seed is not fed through BIP-39’s PBKDF2-HMAC-SHA512 step to a 512-bit seed;   the II canister treats the entropy directly as a key.  The practical consequence is that **SLIP-39 split backup does not work off the shelf on II recovery phrases**  — SLIP-39 tools split raw entropy, but an II phrase is `anchor || words` and SLIP-39 tools will reject it or produce a split that requires bespoke reassembly.

For N.A.P., the pragmatic path is to **replace II’s recovery-phrase module with a SLIP-39-native implementation** during the fork. SLIP-39 supports M-of-N Shamir splits over 128- or 256-bit entropy   with group thresholds  (e.g. 2-of-3 geographic groups, each 2-of-3 people). A 2-of-3 split over (Netherlands safe, Poland safe, legal executor) with each group a 2-of-3 among trusted individuals is a robust cold-inheritance primitive. Steel-plate backup in each location is non-optional — paper is a 30-year failure mode.

**Time-locked recovery at the canister layer** is the complement to physical backup. A forked II can include a `request_recovery` method that, if the anchor has been inactive for N months  (the literature on dead-man switches for self-custody crypto suggests 6–12 months as a reasonable default), allows a designated successor principal to add a new device after a further waiting period. The pattern is simple canister code — the NNS’s own lifeline timer mechanics (Part 3 Section D.4) are a direct model — but the governance decision (who, how long, how to cancel) is political, not technical.

**Post-quantum migration** is now a concrete timeline rather than a distant concern. IANA added ML-DSA-44, ML-DSA-65, and ML-DSA-87 identifiers to the COSE registry  on **24 April 2025**,   providing the COSE algorithm agility WebAuthn needs to carry PQ signatures. The FIDO Alliance’s February 2024 white paper commits to a “seamless transition”   but names no dates. NIST SP 800-131A and CNSA 2.0 telegraph **2030–2035 as the phase-out window for classical asymmetric crypto**   in federal systems. Published measurements on a prototype “Qey” PQ FIDO2 token show ML-DSA-44 assertions  at ~17.8 ms versus ES-256 at ~3.2 ms — a 5× overhead that matters nothing for an interactive user flow. Hybrid classical-plus-PQ credentials (dual signature over the assertion) are the community direction;  Google’s OpenSK has had ECDSA+Dilithium since 2023. 

For a 30-year archive, the adversary model to plan against is **“harvest now, decrypt later” against anchored data, not against live sessions**. Nothing in N.A.P.‘s design needs PQ authentication today — a session key signs an ingress message whose value expires in minutes — but every Bitcoin anchor committed today embeds an ECDSA signature that a 2045 quantum computer could forge against the now-exposed public key. The mitigation is not on the identity side; it is on the anchoring side, and is covered in Part 3 Section E.4’s recommendation to accumulate hash-based commitments and treat the BTC anchor as a witness against known-good hashes rather than a signature-authenticated payload.

On the identity side, the migration path is: **monitor `ic-canister-sig-creation` and the ic-cdk for PQ-capable signature schemes, track the WebAuthn L3 specification, and plan a one-time anchor re-registration ceremony** when COSE ML-DSA algorithms hit mainstream browser support (plausibly 2028–2030). A N.A.P. anchor with three active YubiKeys when that ceremony happens will take one weekend; an operator with a single failing key and a misplaced recovery phrase will be locked out.

-----

## Section G — Caffeine.ai and the Motoko question

### G.1 What Caffeine actually is, as of April 2026

Caffeine opened to the general public in **November 2025**, six months after a mid-2025 alpha. There is no formal GA with SLA; the foundation is running a freemium tier  with paid plans reported at around $99.99/month for meaningful capacity.  The backend LLM is **Anthropic Claude Sonnet**, and Caffeine itself is a centralised SaaS — only the canisters it deploys live on the IC.

The generated stack is **fixed**: Motoko backend with orthogonal persistence,  React + TypeScript + Tailwind + shadcn/ui frontend, Internet Identity for auth, Stripe for payments, Caffeine-managed blob storage for files. The `package.json` is frozen; third-party JavaScript is injected from jsDelivr only at the model’s discretion. The frontend does not compile on-chain.  Hard exclusions include WebSockets/SSE, external LLM calls from generated apps, non-II wallets, and any social or SMS API.  The UX is conversational: users cannot edit generated code directly; all mutations happen through chat.  The foundation’s marketing headline — “mathematical guarantee of no data loss on upgrade”  — is a narrow and correct claim about **Motoko’s stable-variable subtyping check aborting incompatible upgrades**, not a guarantee of semantic correctness of schema migrations.

The forum shows typical alpha/early-public pain: `/t/caffeine-ai-go-live-failed/56937` is a user whose backend canister failed to install with no actionable error;  `/t/caffeine-ai-support/58470` is a user who shipped a product to a client and cannot locate the canister ID;  `/t/caffeine-ai-multichain-with-smart-contract-functionality/63249` documents complaints that a single-line change triggers a full app rewrite, burning cycles. No public benchmark corpus of Caffeine-generated code exists.

### G.2 Relevance to N.A.P.

Caffeine cannot generate any N.A.P. critical-path code. The system’s core canisters — audit, anchor, certification, Bitcoin outcalls, operator registry, time-locked recovery — are each a **domain that does not exist in Caffeine’s training corpus or prompt templates**. Caffeine produces CRUD applications with II login and Stripe checkout. It does not produce threshold-signature participants, or canisters that parse and verify Bitcoin transactions, or orchestrator replacements. Even if the generated Motoko compiled, the security surface of the generated code has no plausible audit path: the operator cannot sign off on code that the model rewrites on every prompt.

The narrow place Caffeine is plausibly useful is **operator-facing auxiliary UI**: a read-only dashboard that pulls query data from the N.A.P. audit canister and renders timelines of anchor submissions, a family-member interface for browsing archived photo albums, a status page for node health. These are exactly the CRUD-plus-query workloads Caffeine handles. The cost model is also workable for peripheral UI: a handful of apps at $100/month is acceptable for ephemeral operator tooling, compared with hiring a React developer.

The rational position as of April 2026: **do not use Caffeine for any canister that holds state the operator cares about**. Revisit in 2028. By then the foundation will either have shipped a self-hosting Caffeine with code-export as a first-class artefact (in which case selected non-critical surfaces can be generated and audited once, then frozen) or Caffeine will have faded and the question becomes moot.

### G.3 Motoko versus Rust for the 30-year horizon

Stripping Caffeine away from the question, the deeper decision is Motoko versus Rust for N.A.P.‘s canister code. Both languages compile to Wasm on ICP. Both support stable memory. Neither has reached 1.0 — Motoko’s compiler is at 0.16.x with breaking minor bumps  (the Jan 2025 `Keep`/`keep` casing flip is the textbook example), and `ic-cdk` is at 0.19  with a history of substantial breaking minor releases (timers extracted to a separate crate, storage APIs removed for soundness,  Call API redesigned at 0.18→0.19).

**The Motoko case**, honestly stated, rests on exactly one property: **enhanced orthogonal persistence with compiler-enforced stable-variable subtyping**. EOP became default mid-2025 on moc 0.14.4+.  In EOP, the canister’s main heap is the durable state; there is no serialisation step on upgrade,  and the compiler machine-checks that the post-upgrade code’s stable-variable types are a safe subtype of the pre-upgrade types. Rossberg’s “Motoko turns two” piece frames this as a machine-verifiable soundness property. For a canister that must survive 30 years of upgrades, the elimination of a custom serialisation layer — the single largest source of upgrade bugs in Rust canisters   — is genuinely valuable.

**The Rust case** is broader and stronger on every other axis. The Rust language has a formal editions-based stability commitment; code written against edition 2021 will still compile on rustc releases of 2045. `ic-cdk` is 0.x and churny, but `ic-cdk` is a thin layer — the hard logic sits in `candid`, `serde`, `ic-stable-structures`, and the operator’s own domain crates, and those transfer across `ic-cdk` versions with modest effort. The auditor ecosystem is orders of magnitude larger: Trail of Bits, OpenZeppelin, Sigma Prime, Halborn, and numerous independents all audit Rust canisters; the Motoko-specialist auditor list is effectively the DFINITY languages team of five engineers  plus Joachim Breitner and a handful of ICP-native boutiques. **DFINITY itself writes its high-value canisters in Rust**:  NNS governance, ICP ledger, II, ckBTC, ckETH, the CMC, and the SNS framework are all Rust. OpenChat is Rust. The Motoko production-code list of canisters with more than five years in production and meaningful state is thin — the OpenChat proposal-delegation canister (“a mere 200 lines of Motoko”)  and the Motoko Playground  are the most-cited examples.

**The hybrid recommendation for N.A.P.** follows directly:

- **Core protocol canisters in Rust**: audit, anchor, certification-witness, operator-registry, orchestrator-fork, Bitcoin-integration, threshold-signature participant. These are cryptography-heavy, security-critical, need external audit, and benefit from crates.io primitives. Pin `ic-cdk` versions; budget an annual maintenance window to absorb breaking bumps.
- **Auxiliary / operator-UI canisters in Motoko**: health dashboard, family-member read-only browsers, status pages. EOP’s upgrade-safety story earns its keep in code the operator touches frequently, and the tiny audit surface makes the thin Motoko auditor pool a non-issue.
- **Caffeine optional**, for the Motoko side only, as a scaffolding accelerator that the operator then freezes and maintains by hand.

The one hard rule: **do not bet a critical canister on a language with five maintainers and a 0.x compiler**. Motoko is likely to survive; the circular dependency on Caffeine, and Rossberg’s personal continuity, leave enough doubt that the long-lived anchor canister is the wrong place to take the risk.

-----

## Section H — Synthesis: the take, leave, adapt, and open lists

Parts 1–3 of this reference mapped the ICP machine in detail. Part 4 closes the loop. What follows are four actionable lists an implementation contractor can cross-reference directly against the code paths identified in earlier parts.

### H.1 The take list — ship as-is or with minimal modification

**Chain-key ECDSA for Bitcoin anchoring** matters because it replaces a multi-sig HSM fleet with threshold-signing participants running on the N.A.P. nodes themselves (Part 1 §A.2, Part 3 §E.4). Take the `rs/crypto/ecdsa` and `rs/consensus/src/ecdsa` modules, drop the public-IC’s payload fee accounting, keep the protocol participant code and the resharing machinery. Depends on NIDKG and consensus below.

**Threshold BLS subnet signing for state certification** matters because it is the single primitive that lets an outside verifier confirm any N.A.P. query result against a single subnet public key without trusting any individual node (Part 1 §A.2, Part 2 §C.6). Take `rs/crypto/src/sign/threshold_sig` intact. No modification; the BLS signing path is identical whether the subnet has 34 nodes or 7.

**Non-interactive DKG** matters because it is how a subnet generates and later reshares its BLS and ECDSA key material without a trusted dealer (Part 1 §A.2). Take `rs/crypto/src/sign/threshold_sig/ni_dkg/`. The small-N case (7 nodes) has not been stress-tested the way 13/28/34-node subnets have, which is Open Question H.4; assume 7 is safe based on the protocol’s security proof but validate on testnet.

**ICC consensus for N≥7 subnets** matters because it gives Byzantine-tolerant ordering without a traditional leader that a family node at 1400 km could single-point-fail (Part 1 §A.1, Part 2 §C.2). Take the block-maker, notarisation, and finalisation paths in `rs/consensus/`. Depends on threshold BLS.

**Catch-up packages** matter because they are how a node that has been offline for days rejoins without replaying every block from DKG interval zero (Part 1 §A.3, Part 2 §C.3). Take `rs/consensus/src/dkg/payload_builder` and the CUP artefact format. Critical for the Poland node on any extended outage.

**ic-stable-structures for all durable state** matters because orthogonal persistence of canister memory across upgrades is the single most-tested ICP primitive (Part 3 §E.1, §E.7). Take the crate verbatim from `rs/rust_canisters/ic-stable-structures`. Use `StableBTreeMap`, `StableLog`, `StableVec` for every audit-canister state structure. Zero modification.

**Canister snapshot API** matters because it turns the per-canister backup problem into a single management-canister call (Part 3 §E.2). Take `take_canister_snapshot`, `load_canister_snapshot`, `list_canister_snapshots`, `delete_canister_snapshot` from the management interface. Stock.

**HTTPS outcalls** matter because the Poland node needs to reach a BTC block explorer or a timestamping witness without a gateway dependency (Part 3 §E.3). Take the outcall consensus-replay mechanism in `rs/https_outcalls/`. Deterministic response transformation is non-negotiable; budget engineering time to write canister-side transforms.

**Canister Bitcoin integration** matters because it lets the audit canister construct and verify anchor transactions without an operator-intermediary (Part 3 §E.4). Take the Bitcoin canister interface and adapter from `rs/bitcoin/`. Modify to point at an operator-run full node (see adapt list).

**Lifeline → Root → Canister escape topology** matters because it is how the NNS avoids a single upgrade bug bricking the whole system (Part 3 §D.4). Take the three-canister structure. Lifeline is ~200 lines; root forwards management calls; the lifeline can upgrade root, root can upgrade anything else, and the lifeline itself is almost never upgraded. This is the safest upgrade architecture ICP has produced and it transfers wholesale.

**NNS topic system for role-scoped proposals** matters because the operator wants audit trails without economic voting (Part 3 §D.1, §D.3). Take the Topic enum and the per-topic followee mapping. Modify heavily per adapt list below.

**Orchestrator-driven replica version upgrades** matter because managing 7–20 nodes by hand across 30 years is a non-starter (Part 2 §C.1, Part 3 §D.4). Take `rs/orchestrator/`, keep the node-side upgrade-polling and blessed-version logic. Depends on registry (adapt list).

**Modified `ic-replica` binary with operator registry** matters because that is where Path B in Part 2 §C.4 becomes concrete. Take the replica, replace registry-update authentication with operator-signed manifests, keep the rest.

**WebAuthn delegation chain from Internet Identity** matters because re-implementing canister-signed delegations is multi-month work with a large audit surface (Part 4 §F.1, §F.3). Take the II codebase, fork, strip per §F.3.

**Certified variables and certified data for asset integrity** matter because they let a query response carry proof of inclusion in the latest subnet-signed state (Part 3 §E.6). Take `ic-certification`, `ic-certified-map`, and the v2 asset-canister response-verification scheme. Zero modification for the integrity layer.

### H.2 The leave list — not relevant to N.A.P.

**Cycles economy** has no place in a single-operator context with no compute marketplace.

**ICP token ledger** is non-economic and carries audit surface the operator does not want.

**Cycles Minting Canister** converts ICP to cycles; neither side applies.

**Node provider rewards** are a multi-tenant accounting system for a payroll that does not exist.

**SNS as a multi-tenant product** is governance-for-others; the operator is one person.

**NNS neuron fund and maturity mechanics** are economic incentives with no analogue.

**KYC topic** is a compliance integration for an exchange-facing ledger.

**Exchange rate oracle** supplies XDR pricing to the CMC; both are out.

**Boundary nodes as a multi-tenant gateway fleet** are a commercial CDN abstraction; replace with a single operator gateway or direct HTTPS to the nodes.

**Subnet rental** is a commercial product; the operator owns the hardware.

**Internet Identity’s per-dapp principal derivation** is unlinkability between dapps — irrelevant when one operator owns every relying canister.

**PocketIC as production runtime** is a testing tool; keep it in CI, not in the archive.

**Caffeine.ai for critical-path canister code** is disqualified on audit grounds; peripheral UI only, and not before 2028.

### H.3 The adapt list — take the shape, change the internals

**NNS governance canister**: keep the proposal lifecycle (propose, vote, execute, tally), typed payloads per topic, and the followee-based delegation system. **Replace** `staked_e8s` with a `role_weight` field that is set by operator-signed registry entries (family-member=read-only, operator=full). **Drop** maturity, rewards, neuron fund, dissolve-delay economics. Fork from SNS governance — it is the cleanest starting point because it already abstracts from ICP-specific staking (Part 3 §D.2, §D.3).

**Registry canister**: keep the schema (subnet records, node records, routing table, blessed replica versions) and the canister-signature verification on reads. **Replace** NNS-proposal-gated mutation authority with operator-signed delegations verified against a registry-embedded operator public key. **Add** a time-lock field on high-impact mutations (subnet membership changes, replica version blessing) so a compromised operator key cannot immediately re-write the cluster.

**Subnet configuration**: keep the per-subnet config record. **Modify** the round cadence from ~1 second to **5–10 seconds** to reduce CPU, I/O, and log volume on the Poland node’s DSL link (Part 2 §C.3). Modify **DKG interval from 499 rounds to ~2000 rounds** to cut checkpoint and CUP frequency by 4× — N.A.P. does not need sub-minute finality for a personal archive.

**Max subnet memory**: stay within the stock 2 TiB subnet cap. The exact constant is in `rs/config` — see Open Question H.4 — but the operator should assume it is either a hard compile-time constant or a registry-configurable ceiling bounded by node disk. **Shard across multiple canisters** rather than trying to raise the cap; N.A.P.’s archive naturally shards by year, by family member, or by media type (Part 3 §E.1).

**Internet Identity**: fork, strip per-dapp derivation, keep device management and delegation, replace the custom recovery-phrase module with a SLIP-39-native implementation, add a time-locked recovery method for cold inheritance (Part 4 §F.3, §F.4). Budget: six to eight engineer-weeks.

**Asset canister pattern**: keep the chunked upload protocol and v2 response certification (hash-tree-over-responses). **Add** a BLS witness signature from the subnet over each asset’s final hash as a secondary integrity artefact that outlives an orchestrator or certification-scheme change (Part 3 §E.6).

**Orchestrator**: fork to replace the NNS-proposal-driven “blessed version” discovery with an operator-signed version manifest stored in the registry. Keep everything else — the node-side poll loop, the Wasm fetch, the systemd restart dance (Part 2 §C.4 Path C).

**Bitcoin adapter**: keep `rs/bitcoin/adapter/` as-is, switch the peer list to a single operator-run BTC full node over WireGuard. This avoids leaking node IPs to public BTC peers and gives the operator control over which block explorer informs the audit canister (Part 3 §E.4).

### H.4 Open questions — forward to the synthesis phase

The following were not resolvable from public sources during Track 2 research and should be treated as concrete investigation tasks before implementation starts:

**Exact subnet memory cap location**: is the 2 TiB limit hard-coded in `rs/config/src/subnet_config.rs` or registry-configurable? The consequence for N.A.P. is whether sharding is strictly mandatory or merely conservative.

**BLS public-key resharing after 5+ years**: does the NIDKG resharing protocol as implemented actually work on a 7-node subnet without the signature being observably different at the IC root-key verification boundary? Open IC does resharing regularly at 34 nodes; the 7-node case is untested publicly.

**Cross-subnet BLS key discovery**: is there any mechanism for a public IC canister to discover a private N.A.P. subnet’s BLS public key without operator-managed out-of-band distribution? This matters if N.A.P. ever wants to cross-sign with a public-IC canister.

**Threshold ECDSA performance at N=7**: the public IC’s fiduciary subnet is 34 nodes; the 7-node variant’s key-generation and signing latency is unknown. Prototype before committing.

**vetKD on small subnets**: can verifiable encrypted threshold key derivation run on a 7-node subnet, or does its security argument require more participants? vetKD is an attractive primitive for encrypted-archive key derivation and the answer determines whether it is a take item or a leave item.

**Caffeine GA status through 2028**: revisit quarterly. The decision to use or ignore Caffeine is date-stamped.

**DFINITY sovereign-subnet path**: “Utopia” and related sovereign-deployment offerings have been discussed on forum but no blessed path exists as of April 2026. Track developments; a foundation-supported path is strictly cheaper than a full fork.

**Cold-inheritance ceremony**: the exact ordering of SLIP-39 shares, time-locked canister release, and successor device registration needs a written procedure and a tabletop exercise — not just a design.

**30-year ic-replica interface-spec compatibility**: historical Interface Spec changes have been additive but not guaranteed so. The operator should budget for one non-backward-compatible break per decade and preserve the original replica binary as a read-only recovery path.

**Post-quantum cutover**: WebAuthn ML-DSA is deployable around 2028–2030; IC internal signatures (BLS, threshold ECDSA) have no published PQ roadmap. Every Bitcoin anchor signed today is a signature a 2045 quantum adversary might forge against a public key the operator has revealed. The mitigation is hash-tree anchoring rather than signature anchoring; design for it now.

-----

## Conclusion — the shape of a 5-node sovereign archive

The consolidated picture across Parts 1–4 is that **roughly 25% of ICP’s codebase is directly useful to N.A.P., another 20% is useful with significant adaptation, and the remaining 55% is multi-tenant, economic, or public-internet scaffolding that should be deleted without ceremony**. The take list above is the first 25%. The adapt list is the 20%. The leave list sketches the 55%.

The three load-bearing decisions in this reference are: fork Internet Identity rather than rebuild WebAuthn from scratch; split canister code between Rust for the critical path and optional Motoko for peripheral operator UI; and treat identity continuity as a 3–5-concurrent-device discipline with SLIP-39 cold backup, not a clever cryptographic scheme. Everything else is implementation detail, and the implementation detail is now mapped.

The Netherlands-to-Poland 7-node case is well inside ICP’s designed envelope — the protocol was engineered for 13-node subnets at the bottom end and BFT holds on 7 nodes at `f=2`. Round cadence lifted to 5–10 seconds and DKG interval raised to 2000 rounds will comfortably absorb the Poland link’s latency variance. The canister Bitcoin integration gives the operator independent-witness anchoring without a custodial Lightning dependency. The II fork gives the operator 30-year identity continuity with the family’s platform authenticators as convenience devices and YubiKeys as the hardware-bound root. Cold inheritance is a SLIP-39 split plus a time-locked recovery canister, and a written ceremony.

What this reference deliberately did not produce is a line-by-line fork plan. That is the next stage. The synthesis above is the specification against which the fork plan should be written, and the open questions are the investigation docket for its first sprint.
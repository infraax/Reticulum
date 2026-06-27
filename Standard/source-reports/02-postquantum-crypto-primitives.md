# N.A.P. Track 1, Part B — Post-Quantum Cryptographic Primitives

## Introduction

Part B establishes the primitive-selection layer of the N.A.P. archive for a design horizon spanning 2026–2056. The decision space is constrained by the Part A threat model: harvest-now/decrypt-later is treated as the null hypothesis, Mosca’s inequality is already violated for any X ≥ 10 years, and the archive must remain sound against the full seven-class adversary set including nation-state PQ actors emerging after 2040. CNSA 2.0 anchors the lower bound (all-quantum-resistant NSS by 2035). Grover halves symmetric strength (AES-128 disqualified; AES-256 retained), and Shor disqualifies every classical asymmetric primitive as sole root of trust.

The selection framework is explicitly asymmetric across roles: **signing assumptions dominate because signatures are written once and verified forever**, while KEM assumptions matter primarily for replication and cold-backup wrap. Hash-based signatures are the most conservative long-term signature choice; lattice schemes are the performance backstop; hybrid composition is mandatory through at least 2035. Crypto-agility — the ability to introduce and retire primitives without invalidating historical attestations — is more important than any single primitive choice (Juniper Dual_EC 2015 as the canonical counterexample). This section specifies the six-layer primitive stack: signatures (B.1), hashes (B.2), KEMs (B.3), hybrid constructions (B.4), envelope/agility architecture (B.5), and 30-year key management (B.6).

-----

## B.1 Signature schemes for long-term archival signing

A 30-year archive signing decision has a different shape than a TLS signing decision. The private key must remain protected and operable — or retirable with a clean successor chain — across a horizon that plausibly encompasses a cryptographically-relevant quantum computer (CRQC), multiple generations of side-channel analysis, and at least one complete rotation of underlying hash primitives. Classical ECDSA/EdDSA are disqualified as primary mechanisms by Shor’s algorithm; lattice schemes offer efficient signatures but their hardness assumptions (MLWE/MSIS, NTRU-SIS) are roughly a decade old in their present form; hash-based schemes rest only on the preimage/second-preimage resistance of well-studied hashes but trade size (SLH-DSA) or operational state (XMSS/LMS) for that conservatism. The selection problem is therefore not “which is fastest” but **“which assumption is most likely to survive intact, and what is the cost of hedging.”**

### Comparison table

|Scheme (param set)            |Basis             |NIST Lvl                      |Pub key (B)|Priv key / state (B)|Sig (B)                       |Sign cycles (x86-64, ref/AVX2)|Verify cycles|Stateful?              |Standard                                |2026 library support                                                                                |Hardware (FIDO/HSM)                                        |Archival fit            |
|------------------------------|------------------|------------------------------|-----------|--------------------|------------------------------|------------------------------|-------------|-----------------------|----------------------------------------|----------------------------------------------------------------------------------------------------|-----------------------------------------------------------|------------------------|
|ML-DSA-44                     |MLWE/MSIS         |2                             |1 312      |2 560               |2 420                         |~333 k (AVX2)                 |~118 k       |No                     |FIPS 204 (2024-08-13)                   |liboqs, PQClean, OpenSSL 3.5+, AWS-LC, BoringSSL, BouncyCastle, wolfSSL, CIRCL                      |Several HSMs (Thales, Utimaco, AWS KMS); **no FIDO2 token**|Good                    |
|ML-DSA-65                     |MLWE/MSIS         |3                             |1 952      |4 032               |3 309                         |~530 k                        |~180 k       |No                     |FIPS 204                                |same as above                                                                                       |HSM only                                                   |Good                    |
|ML-DSA-87                     |MLWE/MSIS         |5                             |2 592      |4 896               |4 627                         |~730 k                        |~275 k       |No                     |FIPS 204                                |same as above                                                                                       |HSM only                                                   |**Good (backup)**       |
|FN-DSA-512 (Falcon-512)       |NTRU-SIS (GPV)    |1                             |897        |1 281               |666 (avg compressed)          |~390 k (AVX2, FPU)            |~80 k        |No                     |Draft FIPS 206 (not final, 2026-04)     |liboqs, PQClean, BouncyCastle, CIRCL, wolfSSL experimental; **not** in OpenSSL 3.5 / AWS-LC defaults|None                                                       |Cautious                |
|FN-DSA-1024 (Falcon-1024)     |NTRU-SIS          |5                             |1 793      |2 305               |1 280                         |~790 k                        |~160 k       |No                     |Draft FIPS 206                          |as above                                                                                            |None                                                       |Cautious                |
|SLH-DSA-SHA2-128s / SHAKE-128s|hash (SPR/PRF)    |1                             |32         |64                  |7 856                         |~4.0 G                        |~7 M         |No                     |FIPS 205                                |liboqs, PQClean, OpenSSL 3.5+, AWS-LC, BoringSSL, BouncyCastle, wolfSSL, CIRCL                      |HSM (several); no FIDO                                     |Excellent (conservative)|
|SLH-DSA-SHA2-128f / SHAKE-128f|hash              |1                             |32         |64                  |17 088                        |~210 M                        |~11 M        |No                     |FIPS 205                                |same                                                                                                |HSM                                                        |Excellent               |
|SLH-DSA-SHA2-192s / SHAKE-192s|hash              |3                             |48         |96                  |16 224                        |~7.3 G                        |~10 M        |No                     |FIPS 205                                |same                                                                                                |HSM                                                        |Excellent               |
|SLH-DSA-SHA2-192f / SHAKE-192f|hash              |3                             |48         |96                  |35 664                        |~390 M                        |~16 M        |No                     |FIPS 205                                |same                                                                                                |HSM                                                        |Excellent               |
|SLH-DSA-SHA2-256s / SHAKE-256s|hash              |5                             |64         |128                 |29 792                        |~7.1 G                        |~21 M        |No                     |FIPS 205                                |same                                                                                                |HSM                                                        |**Primary**             |
|SLH-DSA-SHA2-256f / SHAKE-256f|hash              |5                             |64         |128                 |49 856                        |~740 M                        |~24 M        |No                     |FIPS 205                                |same                                                                                                |HSM                                                        |**Primary (fast)**      |
|XMSS / XMSS^MT (SHA-256, h=20)|hash (SPR, PRF)   |≈2–5                          |64         |1 312 (+ state: idx)|~2 500–4 963                  |~10 M                         |~1 M         |**Yes** (2^h sigs)     |RFC 8391 + SP 800-208                   |liboqs, BouncyCastle, wolfSSL, XMSS-ref; **not** in OpenSSL 3.5 core                                |HSM (Thales, Utimaco); no FIDO                             |Root-of-trust only      |
|LMS / HSS (SHA-256/w8, h=20)  |hash (preimage)   |≈2–5                          |60         |64 (+ state: idx)   |1 776 (h=20) – 2 964 (HSS L=2)|~2–15 M                       |~100 k–1 M   |**Yes** (2^h sigs/tree)|RFC 8554 + SP 800-208; CNSA 2.0 approved|BouncyCastle, Cisco hash-sigs, wolfSSL, AWS-LC (verify), OpenJDK JEP 8303541                        |HSM (many); CNSA firmware-signing                          |**Root CA**             |
|Ed25519                       |ECDLP (Curve25519)|128-bit classical; Shor-broken|32         |32 (expanded 64)    |64                            |~54 k                         |~180 k       |No                     |RFC 8032                                |Universal                                                                                           |YubiKey 5, Nitrokey 3, FIDO2                               |Hybrid ref only         |

*Cycle figures are order-of-magnitude from SUPERCOP/eBATS, pqm4, and the FIPS 204/205 reference implementations on Skylake/Zen3-class cores; exact numbers vary by implementation and microarchitecture.*

### ML-DSA (Dilithium) — FIPS 204

ML-DSA instantiates the Fiat-Shamir-with-aborts paradigm over module lattices; security reduces to decisional MLWE and MSIS  in the ring Z_q[x]/(x^256+1) with q = 8 380 417 [FIPS204, Ducas+18]. Signing is non-constant-time in a benign sense — the rejection-sampling loop has an expected 4.25/5.1/3.85 iterations for ML-DSA-44/65/87  — but the inputs that determine iteration count are derived deterministically from the message and per-signature randomness, not from the long-term secret. FIPS 204 changed the default from the deterministic Dilithium variant to a **hedged** variant that mixes 32 bytes of fresh randomness with key-derived ρ′ on every signature; this closes the class of fault-injection attacks demonstrated by Poddebniak et al. against deterministic (EdDSA-style) derivation [Pod+18, FIPS204 §3.7]. Deterministic ML-DSA remains optional and MUST NOT be used in environments where fault injection is plausible. Public keys are 1 312/1 952/2 592 B; signatures 2 420/3 309/4 627 B; expanded private keys 2 560/4 032/4 896 B, but a 32-byte seed ξ suffices for storage. OpenSSL 3.5 (April 2025), AWS-LC, BoringSSL, BouncyCastle, liboqs, wolfSSL, and Cloudflare CIRCL all ship ML-DSA.  **As of April 2026 no commercial FIDO2 token advertises on-chip ML-DSA key operations**; AWS KMS, Thales Luna, and Utimaco HSMs do. 

### FN-DSA (Falcon) — draft FIPS 206

Falcon sits on the Gentry-Peikert-Vaikuntanathan hash-and-sign framework instantiated over NTRU lattices;   the signing trapdoor is a short basis, and signatures are discrete Gaussian samples from a coset lattice [FouqueEtAl, GPV08]. Signatures are the smallest of any standardized PQ scheme — 666 B average (compressed) for Falcon-512 and ≈1 280 B for Falcon-1024, against public keys of 897 B and 1 793 B — making Falcon attractive where bandwidth dominates (it does not for archival). The operational problem is the **trapdoor sampler**: Fast Fourier Sampling uses double-precision floating-point arithmetic and is notoriously hard to render side-channel-safe. Guerreau et al. (“The Hidden Parallelepiped Is Back Again,” CHES 2022) and Karabulut–Aysu (DAC 2021) demonstrated practical key recovery from timing and power side channels in reference implementations [Guerreau22, KA21]. Constant-time fixed-point samplers exist but are not yet the lingua franca. Falcon is in draft FIPS 206 as of April 2026 (not final);   library support is uneven — liboqs, PQClean, BouncyCastle, and CIRCL ship it, but OpenSSL 3.5 and AWS-LC did not include it in their first PQC release. There is also no intermediate (Level 3) parameter set, so a security downgrade of Falcon-512 forces a full jump to Falcon-1024. 

### SLH-DSA (SPHINCS+) — FIPS 205

SLH-DSA is stateless hash-based: a hypertree of Merkle-authenticated WOTS+ and FORS one-time/few-time key pairs is addressed pseudorandomly by message hash, so reuse of an OTS leaf is astronomically unlikely rather than catastrophically forbidden [FIPS205, BHKN+19]. Security rests only on the **second-preimage and pseudorandomness of the underlying hash** (SHA-2 or SHAKE) — the most conservative assumption available.  Twelve parameter sets span Levels 1/3/5 × SHA2/SHAKE × (s)mall / (f)ast, with signatures ranging from 7 856 B (128s) to 49 856 B (256f) and public keys of 32/48/64 B. The performance penalty is real: SLH-DSA-SHA2-256s signing requires ≈7 × 10^9 cycles on x86-64 (seconds per signature on a 4 GHz core); the 256f variant drops this by an order of magnitude at the cost of a 1.7× larger signature. Verification is much cheaper (tens of ms). Recent work (Genêt 2023, Kannwischer+24) has shown SLH-DSA signing is **fragile under fault injection** — a single flipped bit in a FORS authentication path can leak OTS material — so signing MUST be performed with redundant computation or a protected RoT.  Universal library support landed in 2024–2025; no FIDO token ships it as of April 2026.

### XMSS / XMSS^MT — RFC 8391 + SP 800-208

XMSS is a Merkle tree of WOTS+ leaves with bitmask-XOR hashing that removes the collision-resistance requirement  and reduces to second-preimage resistance [BDH11, RFC 8391]. NIST SP 800-208 profiles XMSS and XMSS^MT with SHA-256, SHA-256/192, SHAKE256/256, and SHAKE256/192;  tree heights h ∈ {5, 10, 15, 20, 25} bound the total number of signatures at 2^h per key  (XMSS^MT composes two layers for up to 2^60). Public keys are 64 B; signatures run 2 500–5 000 B at h=20 with SHA-256. The load-bearing hazard is **state**: the signing index must be persisted and monotonically incremented. A single reuse of the same one-time leaf permits forgery via classical Winternitz-chain surgery, so any backup/restore, VM snapshot, or redundant signer that re-exposes a stale index destroys the key. SP 800-208 mandates HSM-style state management or “stateful HBS modules” with hardware-enforced monotonic counters.

### LMS / HSS — RFC 8554 + SP 800-208

LMS is structurally similar to XMSS but predates it operationally — McGrew, Curcio, and Fluhrer’s scheme is the basis of NSA’s CNSA 2.0 recommendation for firmware and software signing  [RFC 8554, CNSA2.0]. A single LMS tree at H=20, w=8, SHA-256 yields 1 776-byte signatures, 60-byte public keys, and 2^20 ≈ 10^6 signatures before key exhaustion. **HSS** (RFC 8554 §6) composes L levels of LMS trees so the top-level root signs the root of level-1 trees, multiplying the signature budget to 2^(Σh_i) at O(L) signature-size cost (e.g., HSS L=2 at h=20/15 ≈ 3 492 B for 2^35 signatures). Like XMSS, LMS is **stateful and fatally so on reuse**; SP 800-208 imposes the same HSM-or-equivalent constraint. LMS is supported by BouncyCastle, Cisco’s hash-sigs, wolfSSL, AWS-LC (verification), and OpenJDK (JEP 8303541, 2025); it is the NSA-preferred stateful PQ scheme and is widely deployed in firmware PKIs. 

### Ed25519 — RFC 8032

Classical EdDSA over Curve25519 [RFC 8032, BDLSY12]. 32-byte public keys, 64-byte signatures, sub-50k-cycle signing, ubiquitous. Security rests on ECDLP, fully broken by Shor’s algorithm. Ed25519 is included **only as the classical half of a hybrid signature** in transitional deployments — useful as belt-and-braces during the period when lattice assumptions are still accumulating cryptanalytic attention, but insufficient on its own for the 30-year horizon. YubiKey 5, Nitrokey 3, and FIDO2 authenticators all support Ed25519 on-chip,  which is the only reason it enters the N.A.P. stack at all.

### Critical discussion — stateful operational semantics

The **Castryck-Decru SIKE break** (2022) — a classical polynomial-time key-recovery against SIDH/SIKE, a NIST Round-4 KEM candidate — is the cautionary tale for any long-term PQ commitment [CD22]. SIKE was isogeny-based; the attack exploited torsion-point images, which are not present in lattice, hash, or code-based schemes, so the break does not transfer to ML-DSA, Falcon, or SLH-DSA. The lesson it teaches is **assumption diversity**: a 30-year archive that signs everything with one lattice scheme is exposed to a single cryptanalytic breakthrough in MLWE or NTRU-SIS. Hash-based schemes are the natural hedge because their assumption (generic hash security) has been continuously stress-tested since 1979.

Stateful operation is the operational fault line for archive design. XMSS and LMS deliver signatures comparable in size to lattice schemes with the most conservative PQ assumption available, but a single state rollback — from a snapshot, backup restore, HA failover, or VM clone — permits key recovery because two signatures on *different* messages using the *same* WOTS+ leaf leak enough chain state for universal forgery. SP 800-208 is emphatic: state management MUST be done inside a FIPS 140-3 boundary with hardware-enforced monotonicity. For a root-of-trust that signs at most a few hundred times over 30 years this is tractable; for high-volume entry signing it is a minefield. The N.A.P. compromise is to reserve LMS for root/CA-level signing (rare, witnessed, always inside HSM) and use SLH-DSA or ML-DSA for per-entry signing.

### Archival recommendation

- **Primary (entry signing):** `SLH-DSA-SHAKE-256s` — Level 5, 29 792-B signatures, 64-B public keys, security reducible solely to SHAKE256 preimage/PRF assumptions. Stateless (no operational footgun), signed once and verified many times, verification in tens of ms — acceptable for archival retrieval patterns. Use the `-256f` fast variant (49 856 B sig) if signing throughput proves binding.
- **Performance backup / hybrid second leg:** `ML-DSA-87` (hedged signing, FIPS 204 default) — Level 5, 4 627-B signatures, mature across OpenSSL 3.5+, AWS-LC, BoringSSL, BouncyCastle. Deploy as the second leg of a composite signature (SLH-DSA ‖ ML-DSA) so a future break in either MLWE/MSIS **or** SHAKE leaves entries verifiable under the surviving leg.
- **Root / CA-level signing:** `LMS` with `LMS_SHA256_M32_H20` / `LMOTS_SHA256_N32_W8`, in a two-level `HSS (L=2, H=20/15)` to yield 2^35 signatures at ~3.5 kB each with 60-B public keys. Deploy inside an HSM with hardware-enforced state counter (SP 800-208 §7, CNSA 2.0).
- **Do NOT use** Falcon/FN-DSA as a primary archival signer until FIPS 206 is final and a constant-time, non-FP reference implementation is broadly vetted. Ed25519 only as the classical leg of a transitional hybrid.
- **Side-channel posture:** signing hosts for both SLH-DSA and LMS MUST implement redundant/robust signing (re-sign and compare, verify-after-sign) to defeat fault attacks [Genêt23, Pod+18]. Never enable deterministic ML-DSA.

-----

## B.2 Hash functions

Archival hashing in N.A.P. serves three load-bearing roles: (i) content addressing of corpus entries, (ii) Merkle-tree interior nodes binding entry sets into tamper-evident roots, and (iii) digest input to signature schemes. Over a 30-year horizon the threat model must account for improved classical cryptanalysis, Grover-style quantum search, and collision search that is inherently parallelizable classically.

### Candidate primitives

- **SHA-256 / SHA-512** — Merkle–Damgård, Davies–Meyer compression, FIPS 180-4. Ubiquitous hardware acceleration via Intel SHA-NI (since Goldmont, 2016) and ARMv8 SHA-2 crypto extensions; modern cores sustain ~2 GB/s single-threaded on SHA-256. SHA-512 uses 64-bit words and is *faster* than SHA-256 on 64-bit CPUs without SHA-NI, but slower where SHA-NI is present (SHA-NI covers only SHA-1/SHA-256).
- **SHA-3 family (Keccak)** — sponge construction over the Keccak-f[1600] permutation, FIPS 202. Provides SHA3-256, SHA3-512, and XOFs SHAKE128/SHAKE256. Security proof in the random-permutation model. **Immune to length-extension** by construction (capacity separation). ARMv8.2-SHA3 instructions exist but are rare on deployed hardware; pure-software Keccak is ~3–5× slower than SHA-NI SHA-256.
- **BLAKE3** — successor to BLAKE2; Merkle-tree internal mode (Bao) with ChaCha-permutation-derived compression, 256-bit native output and arbitrary XOF output [BLAKE3]. Reference implementation reports ~6.8 GB/s single-threaded on modern Intel, scales near-linearly with cores via tree parallelism. Supports keyed hashing and KDF modes.
- **BLAKE2b** — predecessor, still used in Argon2, libsodium, WireGuard. No tree-parallel throughput advantage; superseded by BLAKE3 for new designs.

### Grover and quantum speedup

Grover’s algorithm reduces generic preimage search from 2^n to 2^(n/2) queries, which at first glance halves effective bit-security. Two rebuttals are central for archival horizons. Bernstein’s “Grover vs. McEliece” [Bern10] argues the √-speedup is **not free**: Grover is strictly sequential within a single oracle instance and parallelizes only by running k independent Grover instances, each at a √k loss; large QRAM for the oracle and deep coherent circuits are required. Jaques–Naehrig–Roetteler–Virdia [JNRV20] gave concrete AES Grover oracle depths (~2^86 T-depth for AES-128) far above NIST’s depth-limited MAXDEPTH budgets, reinforcing NIST IR 8105’s position that symmetric primitives with ≥256-bit keys and outputs remain adequate against realistic quantum adversaries. Practical Grover against 256-bit preimages is therefore not a threat on any plausible 2055 fault-tolerant machine.

For **collisions**, the Brassard–Høyer–Tapp quantum algorithm [BHT97] gives 2^(n/3) but requires 2^(n/3) quantum memory; the best practical quantum collision attack is not significantly better than parallel classical birthday search. Bernstein’s “Cost analysis of hash collisions” [Bern09] shows classical parallel collision search is the binding bound and costs are dominated by memory/communication, not raw gate count. **Net: 2^(n/2) is the right collision-security yardstick**; SHA-256 gives only ~128 bits of classical collision security — adequate today but thin for a 30-year archive. SHA-384, SHA-512, and SHA3-384/-512 give comfortable margin.

### Known weaknesses

SHA-1 is dead for collisions: SHAttered produced identical-prefix collisions in ~2^63.1 SHA-1 evaluations [Stev17]; Leurent–Peyrin’s “SHA-1 is a Shambles” produced chosen-prefix collisions at ~2^63.4 [LP20]. NIST SP 800-131A disallows SHA-1 for all signature generation after 2030. Merkle–Damgård constructions (MD5, SHA-1, SHA-2) are subject to length-extension; SHA-2 is *vulnerable* in construction but the attack is defeated by HMAC or by using SHA-512/256, SHA-384 (which are truncated and reveal less state). SHA-3’s sponge absorbs output from a capacity that is never emitted, giving structural immunity. For SHA-2, best published cryptanalysis reaches 31 of 64 rounds with semi-free-start collisions (Mendel et al.) — substantial margin [Mend13]. SHA-3 has no published attack better than generic on the full permutation.

### Durability to 2050

Under current cryptanalytic trajectory, SHA-256/SHA-512/SHA-3 have no credible path to compromise on the 25-year horizon; SHA-3’s independent construction provides diversity insurance against a future structural break in the MD family. BLAKE3 is young (2020) but built on the well-studied ChaCha permutation and BLAKE2 lineage with no cryptanalytic red flags. **Archival rule: collision resistance is the load-bearing property for Merkle trees** (second-preimage is structurally harder given a fixed target). Prefer ≥384-bit output where tree roots are expected to survive decades.

### Comparison table

|Algorithm          |Construction            |Output sizes|Quantum collision sec. (≈n/3 upper bound)|HW accel                  |Status                           |
|-------------------|------------------------|------------|-----------------------------------------|--------------------------|---------------------------------|
|SHA-256            |MD, Davies–Meyer        |256         |~85 (practical ~128 classical)           |SHA-NI, ARMv8             |FIPS 180-4, universal            |
|SHA-512 / SHA-384  |MD, 64-bit words        |512 / 384   |~170 / ~128                              |ARMv8.2 (partial), SW fast|FIPS 180-4                       |
|SHA3-256 / -512    |Keccak sponge           |256 / 512   |~85 / ~170                               |ARMv8.2-SHA3 (rare)       |FIPS 202                         |
|SHAKE128 / SHAKE256|Keccak XOF              |arbitrary   |matches capacity                         |same                      |FIPS 202; used by SLH-DSA, ML-KEM|
|BLAKE3             |Bao tree, ChaCha-derived|256 (XOF)   |~85                                      |none (pure SW)            |Spec 2020, widely deployed       |
|BLAKE2b            |HAIFA                   |up to 512   |~170                                     |none                      |Historical; superseded           |

### N.A.P. role assignments

- **Merkle-tree interior nodes** → **SHA-512** (or SHA-384 truncated) primary; **SHA3-512** as diversity backup. Collision margin drives this.
- **Signature hash input** → match the scheme: SHA-512 for SLH-DSA-SHA2-256s; SHAKE256 for SLH-DSA-SHAKE-256s and ML-DSA-87.
- **Corpus entry content hash** → **BLAKE3** primary (throughput for bulk ingest and sub-linear verification via Bao); **SHA-256** fallback when interop with external blockchain/git/IPFS ecosystems demands ubiquity.
- **Integrity beacon / chain anchor** → **SHA-256** (RFC 3161 TSAs, OpenTimestamps, Bitcoin OP_RETURN, Certificate Transparency all assume SHA-256); BLAKE3 as secondary witness for internal audits.

-----

## B.3 KEM / key exchange

### Is KEM relevant for an archive-at-rest?

Yes, though *indirectly*. Confidentiality of entries is enforced by symmetric AEAD. KEMs matter whenever a data-encryption key must be delivered to, or reconstructable by, a party other than the original author: encrypted replication between N.A.P. nodes, encrypted off-site backups wrapped under an HSM/custodian public key, recipient-addressed entries, and successor-addressed envelopes pre-wrapped under an heir’s long-term public key. A 30-year horizon forces the question of **store-now/decrypt-later (SNDL)**: any ciphertext visible to an adversary today must survive future cryptanalysis, so all KEM use must be PQ-resistant (typically via hybrid composition with an ECDH primitive).

### Candidate schemes

- **ML-KEM (FIPS 203, 13 Aug 2024)** — module-LWE lattice KEM, the ex-Kyber winner. Parameter sets (pk / ct / ss, bytes): ML-KEM-512 (Cat 1): 800 / 768 / 32; ML-KEM-768 (Cat 3): 1184 / 1088 / 32; ML-KEM-1024 (Cat 5): 1568 / 1568 / 32. Orders of magnitude faster than RSA-2048; within ~2× of X25519 on modern x86-64 once AVX2/AVX-512 Keccak is used.
- **NTRU** — historical NTRU-family KEM; *not* selected by NIST. Reference only.
- **Classic McEliece** — binary-Goppa code-based KEM; core trapdoor unbroken since 1978. NIST Round 4 alternate (retained in IR 8545); under active ISO/IEC 18033-2 consideration. Public keys enormous (mceliece348864 ≈ 261 KB, mceliece6960119 ≈ 1.04 MB, mceliece8192128 ≈ 1.36 MB); ciphertexts tiny (~200 B); decapsulation fast. Unsuitable for interactive handshakes, **attractive where the public key is stored once and used for decades**.
- **BIKE / HQC** — QC-MDPC / quasi-cyclic Hamming code KEMs. NIST announced **HQC** on 11 March 2025 as the fifth PQC algorithm and second KEM, positioned as a *backup* to ML-KEM relying on code-based assumptions; draft standard expected 2026, final 2027 [NISTHQC25]. BIKE was not selected.

### Hybrid construction (as deployed)

Real-world transport has converged on a PQ/T hybrid: combine a classical ECDH (X25519) with an ML-KEM instance and derive the final shared secret with a KDF over both. Google shipped `X25519Kyber768Draft00` in Chrome 116 (Aug 2023) and moved to the final codepoint `X25519MLKEM768` (0x11EC) in **Chrome 131 (Nov 2024)** as the default; the enterprise override `PostQuantumKeyAgreementEnabled` is being removed. Cloudflare reports that as of late 2025 **>50% of human-sourced TLS traffic on its network uses X25519MLKEM768** [CF-PQ25]; Apple enabled PQ TLS in iOS/macOS in Oct 2025; OpenSSL 3.5 and Go 1.24 expose it natively.

**X-Wing** (Barbosa, Connolly, Duarte, Gilcher, Hülsing, Varner, Westerbaan; eprint 2024/039 [XWing24]) is a hybrid KEM specialised to X25519 + ML-KEM-768 + SHA3-256, IND-CCA secure in the ROM if either component is secure, flattening the KDF/combiner into a single SHA3-256 call. IETF draft `draft-connolly-cfrg-xwing-kem`. The more general pattern is the generic combiner `ss = KDF(ss_classical ∥ ss_pq ∥ transcript)` analysed by Bindel et al. [Bind19]; this is what TLS 1.3 `X25519MLKEM768` uses. Signal deployed **PQXDH** (X25519 + CRYSTALS-Kyber-1024) for initial key agreement in Sep 2023; Apple **iMessage PQ3** uses a similar hybrid with periodic PQ rekeying.

### Scheme comparison

|Scheme                  |Basis             |pk size           |ct size            |Status (Apr 2026)                             |Use-case fit             |
|------------------------|------------------|------------------|-------------------|----------------------------------------------|-------------------------|
|ML-KEM-512              |Module-LWE        |800 B             |768 B              |FIPS 203                                      |Constrained transport    |
|ML-KEM-768              |Module-LWE        |1184 B            |1088 B             |FIPS 203; de facto web default (hybrid)       |General TLS / replication|
|ML-KEM-1024             |Module-LWE        |1568 B            |1568 B             |FIPS 203                                      |Long-term / Cat-5 margin |
|HQC-128/192/256         |Quasi-cyclic codes|2.2 / 4.5 / 7.2 KB|4.5 / 9.0 / 14.4 KB|NIST selected Mar 2025; draft 2026, final 2027|PQ diversity backup      |
|Classic McEliece 348864 |Binary Goppa      |261 KB            |96 B               |Round-4 alt; ISO track                        |Cold-backup wrap         |
|Classic McEliece 6960119|Binary Goppa      |1040 KB           |194 B              |Round-4 alt; ISO track                        |Cold-backup wrap, Cat-5  |
|NTRU                    |NTRU lattice      |~0.9–1.2 KB       |~0.9–1.2 KB        |Not standardized                              |Reference only           |

### N.A.P. KEM recommendations

- **Replication / transport KEM** → `X25519 + ML-KEM-768` hybrid (X-Wing or TLS `X25519MLKEM768`). Matches Chrome/Cloudflare/Apple deployment.
- **Cold-backup wrap (30-year envelope)** → `Classic McEliece mceliece6960119`. The ~1 MB public key is stored once per trustee; ciphertext ~200 B; the 1978-vintage trapdoor gives the strongest “no surprises” guarantee. Combine in a KEM combiner with X25519 (and optionally ML-KEM-1024) so security holds if *any* component survives.
- **Successor-addressed envelopes** → same as cold-backup; pk written once into archive metadata.
- **Diversity backup** → plan for HQC-256 once FIPS draft (2026) and final (2027) land.

### Consolidated primitive recommendation (B.1 + B.2 + B.3)

|Role                                  |Primary choice                                    |Backup choice                   |Rationale                                                      |
|--------------------------------------|--------------------------------------------------|--------------------------------|---------------------------------------------------------------|
|Long-term archival signature (entries)|SLH-DSA-SHAKE-256s                                |ML-DSA-87                       |Hash-only assumption; minimal cryptographic surface over 30 y  |
|Short-term transport signature        |Ed25519 + ML-DSA-65 hybrid                        |ML-DSA-65 alone                 |Classical speed with PQ hedge; matches emerging PKI deployments|
|Corpus content hash                   |BLAKE3                                            |SHA-256                         |Throughput for bulk ingest vs ubiquity for external interop    |
|Merkle tree hash                      |SHA-512                                           |SHA3-512                        |≥256-bit collision margin; sponge diversity against MD break   |
|Integrity beacon anchor hash          |SHA-256                                           |BLAKE3                          |TSA/CT/blockchain ecosystem compatibility mandatory            |
|KEM for replication                   |X25519 + ML-KEM-768 hybrid                        |X25519 + ML-KEM-1024            |Deployed standard (Chrome 131, Cloudflare, Apple)              |
|KEM for cold backup                   |Classic McEliece mceliece6960119                  |ML-KEM-1024                     |1978 trapdoor; pk stored once, tiny ct, conservative           |
|Symmetric cipher                      |AES-256-GCM                                       |ChaCha20-Poly1305               |AES-NI + VAES ubiquity; ChaCha covers AES-less platforms       |
|Key commitment                        |SHA-256(alg_id ∥ pk ∥ ct) bound in signed envelope|Multihash self-describing digest|Prevents alg/ciphertext substitution and cross-scheme confusion|

-----

## B.4 Hybrid schemes

Hybrid PQ/T has become the de facto transition posture across every protocol where key agreement or signing matters for data-at-rest longevity. The design thesis is Bindel–Brendel–Fischlin–Goncalves–Stebila [Bind19] and Giacon–Heuer–Poettering “KEM Combiners” (PKC 2018): given a properly-constructed combiner, the compound KEM retains IND-CCA security as long as *either* component does — one cryptanalytic catastrophe does not compromise confidentiality. The same reasoning extends to signatures via Bindel–Herath–McKague–Stebila (2017, “Transitioning to a Quantum-Resistant PKI”) and the “parallel signing” folklore formalized in draft-ounsworth. Campagna & Crockett’s earlier CAKE combiner seeded the design space but has been superseded.

### Deployment inventory (verified April 2026)

|System                            |Construction                                                                                                                                                                                                       |Status                                                   |
|----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
|Signal **PQXDH**                  |X3DH + ML-KEM-1024 (née Kyber), KDF-concatenation combiner                                                                                                                                                         |Production since Sept 2023 whitepaper (Kret & Schmidt)   |
|Apple **iMessage PQ3**            |Hybrid ECDH(P-256) + Kyber with periodic rekey                                                                                                                                                                     |GA Feb 2024; formal verification by Stebila, Basin et al.|
|Chrome **X25519MLKEM768** (0x11EC)|Replaced X25519Kyber768Draft00 (0x6399) Chrome 131 Nov 2024; flag removed Chrome 138 (2025); enterprise override `PostQuantumKeyAgreementEnabled` removal in Chrome 147 (April 2026). **≈50% of Cloudflare TLS**   |                                                         |
|**OpenSSH**                       |`sntrup761x25519-sha512` default 9.0 (Apr 2022); `mlkem768x25519-sha256` added 9.9 (Sept 2024); default in 10.0 (Apr 2025); 10.1 warns on non-PQ KEX                                                               |                                                         |
|**AWS KMS / s2n-tls**             |Hybrid Kyber for key wrap on KMS post-quantum endpoints; s2n-tls hybrid groups in production                                                                                                                       |                                                         |
|**IKEv2**                         |draft-ietf-ipsecme-ikev2-pq-auth-kem + RFC 9370 multi-KEX; strongSwan, Cisco deployed                                                                                                                              |                                                         |
|**IETF documents**                |draft-ietf-tls-hybrid-design-16 (Sept 2025, near IESG); draft-ietf-lamps-pq-composite-sigs-16 (Apr 2026); draft-ietf-cose-dilithium-11 + sphincs-plus; draft-connolly-cfrg-xwing-kem-10 (Mar 2026), adopted for MLS|                                                         |

### KEM combiner patterns — what’s actually safe

- **KDF concatenation of shared secrets**, `H(ss_pq ∥ ss_trad ∥ transcript)`, is IND-CCA-secure if at least one component is IND-CCA **and the ciphertexts of both components are bound into the transcript** [Bind19]. This is the draft-ietf-tls-hybrid-design pattern and the draft-ounsworth-cfrg-kem-combiners pattern. **Required caveat**: without transcript binding, a mix-and-match attacker can splice a valid PQ ciphertext to a forged traditional one; this is the concrete failure the early QSH drafts suffered.
- **X-Wing** formalises the specialised version for X25519 + ML-KEM-768: `SHAKE-256(label ∥ ss_ML-KEM ∥ ss_X25519 ∥ ct_X25519 ∥ pk_X25519)`. Omits the ML-KEM ciphertext because ML-KEM’s FO-transform makes it ciphertext-collision-resistant in the ROM; IND-CCA holds in the standard model if ML-KEM is IND-CCA and SHA3-256 is a PRF [XWing24]. Recommended KEM for new construction outside TLS.
- **XOR of shared secrets** is *not* a safe generic combiner: sufficient only when both secrets are already indistinguishable from uniform and integrity-bound elsewhere. Strictly worse than KDF-concatenation.
- **Nested encapsulation** (encrypt one ss under the other’s DEM) reduces security to the weaker of the two.
- **Dual-PRF combiners** (Bellare–Lysyanskaya) underlie HKDF-based constructions in TLS 1.3 and HPKE and are the theoretical foundation for why transcript-binding produces a sound combined KDF.

### Hybrid signature patterns

- **Parallel / non-composite** (concatenate `Sig_trad(m) ∥ Sig_pq(m)` alongside both public keys, verify-both): simplest, widespread. 2× signature, 2× verification.
- **Nested** (outer signs inner’s signature bytes): reduces to outer; asymmetric. Rarely justified for archival.
- **Composite (PKIX, draft-ietf-lamps-pq-composite-sigs-16, Apr 2026)**: a single X.509 SubjectPublicKeyInfo and single `Signature` encodes both keys and both signatures under a new composite OID (`id-MLDSA44-ECDSA-P256`, `id-MLDSA65-Ed25519`, `id-MLDSA87-Ed448`, plus RSA variants). **Verification is atomic “both-or-reject”**; this is the PKIX path chosen by Entrust, Bundesdruckerei, Cisco, and intended for CMS (RFC 9882 published Oct 2025 for pure ML-DSA in CMS).
- **Chameleon / hybrid certificates** (draft-bonnell-lamps-chameleon-certs): one X.509 carries two subject public keys; verifier picks per policy. Transition aid, *not* a security combiner.

### Operational cost for archival signing

|Combination                    |Signature size|Per-record verify cost (rel. Ed25519=1)|
|-------------------------------|--------------|---------------------------------------|
|Ed25519 (baseline)             |64 B          |1×                                     |
|ML-DSA-65 alone                |≈3.3 kB       |≈2–3×                                  |
|SLH-DSA-SHA2-192f              |≈16.2 kB      |≈50–100×                               |
|Composite Ed25519 + ML-DSA-65  |≈3.4 kB       |≈2–3×                                  |
|Parallel Ed25519 + SLH-DSA-192f|≈16.3 kB      |≈50–100×                               |

For N.A.P. archival entries, verification is cold-path and these costs are tolerable. The real tax is **storage amplification**: a corpus of 10^7 entries signed with SLH-DSA-192f runs ≈160 GB in signatures alone. This argues for reserving SLH-DSA hybrids for *structural* signatures (epoch roots, registry entries, rotation ceremonies) and using ML-DSA hybrids for per-entry signing.

### When hybrid becomes unnecessary

The U.S. position (NSA CNSA 2.0 FAQ, updated 2024) is explicit: for NSS, hybrid is *permitted* but not required, and pure ML-KEM/ML-DSA/LMS/XMSS becomes mandatory for new equipment on a staged schedule culminating in 2035. NSA’s stated preference against *long-term* hybrid cites complexity and attack-surface. BSI (TR-02102-1, 2024) and ANSSI take the opposite tack: hybrid is recommended, and pure-PQ deployment is discouraged before multi-year confidence in lattice assumptions accumulates. Scholarly consensus (Bernstein, Lange, Stebila, Hülsing, NIST IR 8547 draft) splits the difference: hybrid through at least 2035, then policy-driven reassessment. **For a 30-year horizon like N.A.P., hybrid is mandatory through 2035 and almost certainly through 2040; thereafter, retirement of the classical component is a crypto-agility decision (§B.5), not a cryptographic one.**

### Concrete recommendation for N.A.P.

- **Per-entry signing**: composite Ed25519 + ML-DSA-65 via draft-ietf-lamps-pq-composite-sigs OIDs, or the JOSE/COSE parallel equivalent with both signatures in a protected header. ≈3.4 kB per entry.
- **Replication / transport KEM**: X-Wing once CFRG RFCs land (2026–2027); until then, `X25519MLKEM768` as used by Chrome/Cloudflare/OpenSSH.
- **Root / CA / registry signing**: parallel **LMS + ML-DSA-87**. LMS (RFC 8554) is stateful hash-based with only symmetric assumptions; ML-DSA provides a second leg under lattice assumptions. State management tractable at CA frequency.
- **Witness / anchoring ceremonies**: SLH-DSA-192f + Ed448 parallel — size overhead amortised across a rotation event, and assumption diversity (hash-based + EdDSA) maximises archival confidence.

-----

## B.5 Crypto-agility architecture

Crypto-agility is the single most important architectural decision in a 30-year archive. The requirement is asymmetric: the *signing* primitive must be swappable at any time without coordination, while *verification* of any historical signature must remain possible forever — using the primitive that was in force when the signature was made. Everything that follows serves those two invariants.

### Prior art — what agile formats look like

**JWT/JWS (RFC 7515, Jones–Bradley–Sakimura 2015; JWA RFC 7518)** introduced `alg` as first-class metadata in a protected header, with the IANA JOSE registry as an additive-only namespace. New algorithms are registered (ML-DSA-44/65/87 via draft-ietf-cose-dilithium-11 and the JWS registry; SLH-DSA variants via draft-ietf-cose-sphincs-plus) without touching the envelope structure. JOSE’s known weakness — unprotected `alg` in early implementations enabling `alg:none` and `HS256-with-RSA-pubkey` confusion attacks — is the canonical cautionary tale and informs the key-commitment rules below.

**COSE (RFC 9052 / RFC 9053, Schaad 2022)** is the CBOR equivalent, more compact and more disciplined: `alg` lives in the protected header map (integer label 1) and is covered by the signature by construction in `COSE_Sign1` and `COSE_Sign`. IANA’s COSE Algorithms registry is the canonical home for PQ additions. The `AKP` (Algorithm Key Pair) key type defined in draft-ietf-cose-dilithium deliberately abstracts one COSE key type to cover ML-DSA, SLH-DSA, and (pending FIPS 206) FN-DSA.

**Multihash / Multiformats** (Benet, IPFS/libp2p) provide `<varint code><varint length><digest>` self-describing hashes: `0x12` = SHA-256, `0x13` = SHA-512, `0x1b` = KECCAK-256. The prefix lets a consumer identify and dispatch without out-of-band metadata; the pattern to imitate for payload hash agility.

**W3C DID (Rec, July 2022)** addresses identity-level agility: a DID Document’s `verificationMethod` array lists (typed) public keys, and rotation is an update to the document. `did:key` encodes the key into the identifier (inflexible for rotation, fine for single-use); `did:web` externalizes resolution; `did:ion` anchors rotation events to Bitcoin for tamper-evidence. For N.A.P., identity resolution should look like `did:web` with ION-style anchoring in Part C.

**PKIX composite** (draft-ietf-lamps-pq-composite-sigs, RFC 9882 for pure ML-DSA-in-CMS) delivers agility within X.509 through new OIDs, preserving ASN.1 parsing. Necessary for X.509 interop, not the primary N.A.P. envelope.

**HPKE (RFC 9180, Barnes–Bhargavan–Lipp–Wood)** is the cleanest model for suite-ID negotiation: KEM-KDF-AEAD tuple registered as a single integer. N.A.P. envelopes adopt the same “one integer names the full suite” approach over signatures rather than encryption.

### N.A.P. envelope — CDDL sketch

```cddl
nap-envelope = {
  1: uint                 ; version (current: 1)
  2: uint                 ; alg_id — IANA-allocated or NAP-private suite integer
                          ;   (e.g. -65001 = composite Ed25519+ML-DSA-65+SHA-512,
                          ;         -65002 = parallel LMS+ML-DSA-87+SHA-512,
                          ;         -65003 = parallel Ed448+SLH-DSA-SHA2-192f)
  3: bstr .size 32        ; key_id — multihash(SHA-256, canonical CBOR of pk)
  4: uint                 ; hash_alg — multihash code for payload_hash
  5: bstr                 ; payload_hash — digest of the referenced content
  6: uint                 ; signed_at — unix seconds, SIGNED
  7: uint                 ; epoch — policy epoch id, SIGNED
  8: bstr                 ; signature bytes (concatenated components for composite)
  ? 9:  bstr              ; prev_entry_hash — hash-chain link (multihash)
  ? 10: bstr              ; anchor_proof_ref — Part C external-anchor pointer
  ? 11: [+ bstr]          ; witness_sigs — each itself a nap-envelope
  ? 12: bstr              ; canonicalization_id — CBOR deterministic encoding tag
}
sig-input = bstr .cbor [1, 2, 3, 4, 5, 6, 7, ?9, ?10, ?12]
```

Equivalent COSE rendering: protected header carries fields 1–4, 6, 7, 9, 10, 12; payload is the external digest (detached `COSE_Sign1` with `payload: nil`); signature is field 8. JSON/JOSE rendering uses a protected JWS header with identical field semantics and base64url-encoded digests.

Notes per field:

- **`alg_id` is a full-suite identifier**, not a primitive name. `composite-ed25519-mldsa65-sha512` identifies signature scheme *and* pre-hash *and* component ordering. This prevents mix-and-match and eliminates the JOSE `alg` ambiguity class.
- **`key_id`** is a multihash over the canonical CBOR encoding of the verification key, *including* the composite’s inner key encoding. The same physical key under two different `alg_id`s produces two distinct `key_id`s; a key is a *key-in-an-algorithm*, not raw bytes.
- **`payload_hash` is multihash-prefixed**: the envelope does not need re-signing when the corpus-wide default hash changes; any supported code remains verifiable.
- **`epoch`** binds the envelope to a policy version. Verification policy at a given epoch is itself a signed `ALG_REGISTRY` entry.
- **`signature`**: for composite, raw concatenation in the order dictated by `alg_id`’s suite definition; atomic verify-both is enforced by the suite definition, not by envelope logic.

### Why old signatures stay verifiable

- The IANA-style N.A.P. `ALG_REGISTRY` is **append-only in the verification direction**. An `alg_id` may be marked `retired-for-signing` but never removed. Verifiers SHOULD always support the full historical set.
- Verification keys stored in an archive-local keystore keyed by `key_id`, with `alg_id` bound in the key registration record. Same raw public-key bytes cannot be re-purposed under a different algorithm, closing the JOSE `alg`-substitution attack class.
- Retired primitives preserved as **auditable, reproducible-build reference implementations** (cf. `nacl-archive`, `oqs-archive` pattern). Dependency on the live OS crypto library is explicitly rejected for archival verification.

### Rollback defence and downgrade detection

- `alg_id` is in the **signed** portion of every envelope. This prevents presenting an old signature under a “stronger” label or vice-versa (generic key-committing failure pattern; cf. Albertini–Duong–Gueron “Invisible Salamanders” on non-committing AEAD; Bellare–Hoang 2022 “Efficient Schemes for Committing Authenticated Encryption”).
- **Epoch-based verification policy**: verifiers evaluate `epoch` against archive-local policy. If the envelope’s epoch claims weaker agility than the verifier’s current minimum, verification *can* succeed for historical entries (per append-only rule) but MUST be flagged in the provenance output. No silent accept of below-policy algorithms.
- **Key-algorithm binding**: because `key_id` includes `alg_id`, an attacker cannot re-register the same raw Ed25519 public key as an HMAC key to exploit “same bytes, different interpretation” attacks (Menda–Ristenpart on JWE; historical `alg:none` bypass).

### Key commitment

“Same message, different key, valid signature” (universal forgery via key-substitution) is the signature analogue of non-committing AEAD. For Ed25519 and ECDSA the attack is practical against naive protocol constructions, and it transfers to composite hybrids unless the construction binds `(pk, alg_id)` into signed data. **N.A.P. enforces this by requiring every `sig-input` to cover `H(pk ∥ alg_id)`** through fields 2 and 3, and by using committing AEAD (`AES-GCM-SIV` or `XChaCha20-Poly1305` with Bellare–Hoang’s CTX transform) wherever envelope payloads are also encrypted. FROST-style threshold committing variants are in scope for the root-signing ceremony but not required for per-entry signatures.

### Algorithm registry

A dedicated corpus location, `/system/alg_registry/`, holds one entry per algorithm lifecycle event:

```
ALG_INTRODUCE { alg_id, spec_uri, introduced_at_epoch,
                reference_impl_hash, witness_sigs }
ALG_RETIRE_FOR_SIGNING { alg_id, retired_at_epoch, reason, witness_sigs }
POLICY_EPOCH_BUMP { new_epoch, min_alg_tier_for_new_signatures,
                    quorum_sigs_over_prior_epoch_root }
```

Each entry is itself a `nap-envelope` signed under the **current** signing key. `ALG_INTRODUCE` requires witness signatures from a pre-declared quorum under algorithms from the *previous* epoch, so the introduction of algorithm N is attested by algorithm N−1; this chains forward forever. **No algorithm ever disappears from the verifier’s table; only its `status` changes.**

### The Juniper Dual_EC lesson

Juniper’s ScreenOS disclosure (Checkoway et al., CCS 2016, “A Systematic Analysis of the Juniper Dual EC Incident”) is the textbook counterexample: ScreenOS had *too much* agility (pluggable RNG via an opaque constant) and *no* policy constraining legitimate primitives, enabling an attacker who could overwrite one constant to retroactively break every VPN session. The lesson is not “agility is bad”; it is **“agility without a signed, enforced retirement and introduction policy is worse than no agility.”** N.A.P. is opinionated:

1. **Only retirement-for-signing is automatic from policy**; retirement-for-verification never happens.
1. **Every algorithm change is a signed, witnessed, epoched event** in the corpus itself — never by editing a config file or swapping a binary.
1. **Reference implementations pinned and hashed in `ALG_INTRODUCE`** — a future verifier can reproduce bit-exact verification of a 2028 signature in 2055 by fetching the registered implementation, verifying its hash, and running it.
1. **Minimum acceptable algorithm tier at verification time is a *reader* policy, not a *format* property**: the format preserves everything; the reader chooses what to trust.

-----

## B.6 Key management over 30 years

### B.6.1 Consumer hardware tokens — the PQC-in-hardware gap

As of April 2026, **no shipping consumer FIDO/smartcard token implements ML-DSA or SLH-DSA in its secure element**. State of the market:

- **YubiKey 5 / 5C / 5 NFC / Bio** (firmware 5.7.x) — Ed25519, ECDSA P-256/P-384, RSA-2048/4096, OpenPGP, PIV, FIDO2. Yubico published a PQC-capable prototype (RSAC 2025/2026) stating explicitly that *“new hardware will be necessary for final products using PQC algorithms, as current hardware does not have the required capacity”* [Yubico-2026].
- **Nitrokey 3** (LPC55 + SE050, Rust/Trussed) — OpenPGP smartcard, FIDO2, PIV. SandboxAQ produced a Dilithium FIDO2 prototype on the Nitrokey 3 Hacker board, but Nitrokey states *“Nitrokey 3 will [not] support post-quantum cryptography… in the near future, because the FIDO specification doesn’t cover post-quantum algorithms yet”* [Nitrokey-PQC].
- **Trezor Model T / Safe 3 / Safe 5**, **Ledger Nano S+ / X / Stax / Flex**, **SoloKey 2**, **OnlyKey** — BIP32/secp256k1 or Ed25519; no PQ.

**Implication for N.A.P.**: device-level signing must either (a) use a professional HSM, or (b) perform ML-DSA/SLH-DSA in software on an air-gapped host where the PQ private key is *wrapped* by a KEK held on a YubiKey/Nitrokey (PIV object or PGP decryption subkey) and only unwrapped into a TEE/secure-enclave region for the signing operation.

### B.6.2 Professional HSMs

- **Thales Luna Network HSM 7** — firmware 7.9.0 (GA 2025) provides **native ML-KEM (FIPS 203) and ML-DSA (FIPS 204) in firmware**, no external Functionality Module required; LMS/HSS for CNSA-2.0 code-signing is also native [Thales-LunaPQC]. FIPS 140-3 Level 3 for classical; PQ mechanism CMVP validation pending. Wrap/unwrap of ML-DSA private key objects *not yet supported* in 7.9 — relevant for backup ceremonies.
- **Thales Luna T-Series 7.15.0** (U.S. government variant) adds ML-DSA/ML-KEM plus multi-HSM LMS trees under SP 800-208.
- **Utimaco u.trust GP HSM Se-Series + “Quantum Protect”** — ML-KEM, ML-DSA, LMS, XMSS (incl. HSS, XMSS-MT); CC EAL4+ base. SLH-DSA on roadmap. CAVP validation October 2025 [Utimaco-QP].
- **Entrust nShield** — PQ via CodeSafe custom modules.
- **AWS CloudHSM / AWS KMS** — KMS GA’d ML-DSA-44/65/87 signing (June 2025) inside FIPS 140-3 Level 3 HSMs; CloudHSM direct ML-DSA access in preview. Hybrid ECDH+ML-KEM on KMS/ACM/Secrets Manager; Kyber legacy being removed 2026 [AWS-PQC].
- **Yubico YubiHSM2** — Ed25519, ECDSA, RSA; **no PQ** as of 2026.

**CMVP caveat**: FIPS 140-3 module validation of PQ algorithms lags CAVP (algorithm) validation by ~18–24 months. AWS-LC 3.0 was the first open-source module with ML-KEM *inside* a FIPS 140-3 validation; most HSM vendors currently ship PQ algorithms that are CAVP-passed but whose enclosing modules are “in process” on the CMVP MIP list. A FIPS-only procurement in 2026 should treat PQ-in-HSM as beta and dual-sign with a FIPS-validated classical algorithm until the module certificate lands.

### B.6.3 Air-gapped signing workstations

Three patterns, in increasing operational discipline:

1. **Tails** (amnesic live USB) — acceptable for quarterly archive-root operations; no persistence means keys must be re-imported from Shamir shares each ceremony.
1. **Qubes OS** with the **split-GPG** pattern — signing key isolated in an offline `vault` qube; requests marshalled via qrexec from a networked qube. Recommended for monthly operations.
1. **Dedicated cold workstation** — used ThinkPad X230/T480 with Wi-Fi/BT/camera physically removed, TPM disabled, boots Heads + Qubes from USB. Stored in a Faraday bag inside a safe. Signed entries leave via QR code or data-diode USB to online staging.

**Rule**: the Level-0 master key *never* touches a host with an active radio or a storage device that has ever been online.

### B.6.4 M-of-N secret sharing

- **Shamir’s Secret Sharing** [Shamir79] — polynomial interpolation over GF(2^8) or a prime field; information-theoretic for ≥t shares.
- **Verifiable SSS** — Feldman [Feldman87] (computational, exposes g^s); Pedersen [Pedersen91] (unconditional hiding). Use Pedersen commitments for the archive root so the public commitment leaks nothing about the secret.
- **Implementations**: B. Poettering’s `ssss` (GF(2^8)); **SLIP-0039** (SatoshiLabs) 20-word mnemonic shares, widely adopted via Trezor; HashiCorp Vault uses Shamir to seal its master key; Horcrux for file-level splitting.
- **Share lifecycle**: enforce geographic distribution (no two shares in one jurisdiction; bank deposit box + solicitor + family member + offshore custodian + personal safe is a workable 3-of-5). Perform **proactive secret refresh** [HJKY95] on a 2-year cadence: reshare without reconstructing s, invalidating any compromised share subset. Member turnover = full reshare + new threshold parameters.

### B.6.5 Threshold signatures (no trusted dealer)

- **FROST** — two-round Schnorr threshold, standardized as **RFC 9591** (IRTF CFRG, June 2024) with ciphersuites for Ed25519, Ed448, ristretto255, P-256, secp256k1. Production implementations: ZF FROST (Rust, NCC-audited), `bytemare/frost` (Go), zcashd, Helium. Distributed key generation per Pedersen; optional RTS share repair.
- **ROAST** [Ruffing22] wraps FROST with robust asynchronous signing — recommended when custodians are WAN-distributed and one may stall.
- **Threshold Ed25519**: no IETF standard; research prototypes (ZF re-randomized FROST/Ed25519 is the closest production path).
- **Threshold ML-DSA / Dilithium**: active research — Cozzo-Smart 2019 (LUOV), **Threshold Raccoon** (del Pino et al., eprint 2024/184), Espitau et al. 2024. **Not production-ready in 2026.** For PQ threshold today, use FROST(Ed25519) *in composite* with a single-signer ML-DSA held in HSM — the composite signature verifies if both components verify; PQ assurance comes from the ML-DSA leg, distributed trust from the FROST leg.

### B.6.6 Hierarchical key derivation

- **BIP32** secp256k1 HD; **SLIP-0010** extends to Ed25519 and NIST P-curves (hardened derivation only for Ed25519).
- **HKDF** (RFC 5869) extract-then-expand — canonical KDF inside ML-KEM’s post-processing and virtually every PQ protocol.
- **No lattice-native HD scheme exists.** Treat each ML-KEM/ML-DSA keypair as independent. For deterministic regeneration, hold a 256-bit master seed in HSM/Shamir; derive a per-keypair label via `HKDF(seed, "NAP/L1/device-17/2028-01")`, feed as DRBG seed into reference keygen. Document the DRBG (SHAKE-256 or AES-CTR-DRBG) explicitly — keys are not portable across DRBG choices.

### B.6.7 Hardware death and rotation

YubiKey physical MTBF is high but secure-element NAND endures ~100k write cycles; practical design-life for heavy daily use is ~10 years. Plan for token replacement every 5–7 years *regardless* of apparent health.

**Witness / countersignature pattern**: every rotation is expressed as two statements chained into the archive log:

```
{retire: fpr(K_old), at: T, reason: "scheduled"} signed by K_old
{introduce: fpr(K_new), supersedes: fpr(K_old), at: T}
    signed by K_old ∧ countersigned by M-of-N custodians via FROST
```

A future verifier walks the chain from genesis; **the retirement attestation matters as much as the introduction** — without it, a compromised old key can be silently kept alive.

### B.6.8 Forward security vs archival persistence

- **Forward-secure signatures** [BM99, AR00, IR01] update the signing key each period while public key stays fixed; compromise of K at period t cannot forge signatures from periods <t.
- For an archive this property is **asymmetric**: desirable for *future* operations (compromise in 2040 must not retroactively fake 2038 entries), but the *repudiation* side of FS is an **anti-feature** here. We never want plausible deniability of historical attestations.
- Mitigation against back-dated forgery by a compromised current key: **external anchoring** (see Part C) — every archive batch is hash-chained into a public timestamping service (OpenTimestamps/Bitcoin, ICAO, RFC 3161 TSAs). A signature whose existence is proven by the timestamp *before* the compromise date remains trusted.

### B.6.9 Rotation schedule

|Key class               |Rotation period        |Algorithm(s)                                 |Storage                                          |Ceremony                                                     |
|------------------------|-----------------------|---------------------------------------------|-------------------------------------------------|-------------------------------------------------------------|
|Archive root (L0)       |10 yr, 6-month overlap |LMS-SHA256-H25 ∥ ML-DSA-87 (hybrid composite)|Shamir 3-of-5 seed + Thales Luna / Utimaco Se HSM|Multi-party, all 5 custodians; witness countersignature      |
|Device signing (L1)     |2–3 yr or on HW replace|SLH-DSA-SHA2-192s ∥ Ed25519 composite        |YubiKey 5 (wraps SLH-DSA priv) + HSM mirror      |Signed by L0; 2-of-N witnesses                               |
|Session / ephemeral (L2)|Per-operation          |Ed25519 ∥ ML-DSA-65                          |Live RAM on cold workstation                     |Signed by L1                                                 |
|KEM-for-backup          |5 yr                   |ML-KEM-1024 ∥ Classic-McEliece-6960119       |Cold storage + successor envelope                |Pre-wrap successor material under new KEM before retiring old|

LMS is chosen at L0 because it is the only FIPS-approved (SP 800-208) signature with a 30-year security argument resting purely on hash functions — the most conservative assumption. The ML-DSA leg provides non-stateful fallback if LMS state is corrupted.

### B.6.10 Operator death / incapacitation

- **Dead-man’s switch**: operator signs a monthly liveness heartbeat into the archive. N missed heartbeats (e.g. 3) triggers the custodian protocol. Prior art: Garfinkel’s HCI-sec thesis [Garfinkel05]; ProtonMail inactivity; Signal periodic-rekey.
- **Successor envelope**: at genesis, `E = KEM.Encrypt(successor_pk, {L0_shares_recovery_instructions ∥ successor_letter ∥ legal_pointers})` is written into the archive. It remains inert until custodians publish an M-of-N FROST signature over `{operator_declared_deceased: true, at: T}`; that attestation authorises the successor to decrypt E using their own offline KEM secret and invoke the introduction ceremony for a new L0.
- Use **Classic McEliece + ML-KEM-1024 combiner** for the envelope KEM (belt-and-braces conservatism: code-based 40-year cryptanalytic track record; huge public key irrelevant for a one-shot envelope).
- **Legal mirror**: attorney-in-fact / trust instrument must name the same M custodians as the crypto layer, and include a notarised reference to the archive genesis hash. Crypto layer and legal layer must reconcile.

### B.6.11 Concrete purchase list

For a ~€3–5k individual build: **3× YubiKey 5 NFC** (one primary, one backup, one off-site) for L1 device signing and for wrapping L0 share material; **1× Nitrokey 3A NFC** as open-firmware diversity token; **Utimaco u.trust GP HSM Se-Series + Quantum Protect license** (or AWS CloudHSM/KMS with ML-DSA if cloud is acceptable) for L0 root storage — if Utimaco/Thales HSM is out of budget, a **YubiHSM 2** plus software ML-DSA inside a Qubes vault is a documented fallback; **one Qubes OS laptop** (refurbished ThinkPad X230/T480, radios physically removed) as cold signing workstation, with **Tails USBs** as secondary amnesic build; **5× metal Shamir backup plates** (Cryptosteel Capsule Solo, Blockplate 2.0, or Trezor Keep Metal — SLIP-39 compatible) stored across five jurisdictions; **1× Faraday bag** (Mission Darkness) and a **data-diode USB** (Cross Domain USB, or write-blocker + QR bridge); **successor envelope media**: 2× M-DISC BD-R burned with the ML-KEM-1024 / Classic-McEliece ciphertext, stored with solicitor + bank deposit box; **RFC 3161 TSA subscription or OpenTimestamps calendar** for external anchoring (Part C).

-----

## Bibliography

### NIST documents

- **FIPS 180-4** NIST, *Secure Hash Standard (SHS)*, 2015.
- **FIPS 202** NIST, *SHA-3 Standard: Permutation-Based Hash and Extendable-Output Functions*, 2015.
- **FIPS 203** NIST, *Module-Lattice-Based Key-Encapsulation Mechanism Standard*, 13 Aug 2024. <https://doi.org/10.6028/NIST.FIPS.203>
- **FIPS 204** NIST, *Module-Lattice-Based Digital Signature Standard*, 13 Aug 2024. <https://doi.org/10.6028/NIST.FIPS.204>
- **FIPS 205** NIST, *Stateless Hash-Based Digital Signature Standard*, 13 Aug 2024. <https://doi.org/10.6028/NIST.FIPS.205>
- **FIPS 206 (ipd)** NIST, *FN-DSA (draft)*, initial public draft (not final as of Apr 2026).
- **SP 800-131A Rev. 2** NIST, *Transitioning the Use of Cryptographic Algorithms and Key Lengths*.
- **SP 800-208** Cooper, Apon, Dang, Davidson, Dworkin, Miller, *Recommendation for Stateful Hash-Based Signature Schemes*, Oct 2020. <https://doi.org/10.6028/NIST.SP.800-208>
- **NIST IR 8105** Chen et al., *Report on Post-Quantum Cryptography*, 2016.
- **NIST IR 8413** NIST, *Status Report on the Third Round of the NIST PQC Standardization Process*, 2022.
- **NIST IR 8545** NIST, *Status Report on the Fourth Round of the NIST PQC Standardization Process*, 2025.
- **NIST IR 8547 (draft)** NIST, *Transition to Post-Quantum Cryptography Standards*, 2024.
- **NIST HQC announcement** NIST, “NIST Selects HQC as Fifth Algorithm for Post-Quantum Encryption,” 11 Mar 2025.
- **CNSA 2.0** NSA, *Commercial National Security Algorithm Suite 2.0 FAQ*, Sep 2022, updated 2024.

### RFCs and IETF drafts

- **RFC 5869** Krawczyk, Eronen, *HMAC-based Extract-and-Expand Key Derivation Function (HKDF)*.
- **RFC 7515** Jones, Bradley, Sakimura, *JSON Web Signature (JWS)*, May 2015.
- **RFC 7518** Jones, *JSON Web Algorithms (JWA)*, May 2015.
- **RFC 7748** Langley, Hamburg, Turner, *Elliptic Curves for Security (X25519)*, Jan 2016.
- **RFC 8032** Josefsson, Liusvaara, *Edwards-Curve Digital Signature Algorithm (EdDSA)*, 2017.
- **RFC 8391** Huelsing, Butin, Gazdag, Rijneveld, Mohaisen, *XMSS: eXtended Merkle Signature Scheme*, May 2018.
- **RFC 8554** McGrew, Curcio, Fluhrer, *Leighton-Micali Hash-Based Signatures*, Apr 2019.
- **RFC 9052 / 9053** Schaad, *CBOR Object Signing and Encryption (COSE)*, Aug 2022.
- **RFC 9180** Barnes, Bhargavan, Lipp, Wood, *Hybrid Public Key Encryption (HPKE)*, Feb 2022.
- **RFC 9370** Tjhai et al., *Multiple Key Exchanges in IKEv2*, May 2023.
- **RFC 9591** Connolly, Komlo, Goldberg, Wood, *The FROST Protocol for Two-Round Schnorr Signatures*, IRTF/CFRG, June 2024.
- **RFC 9708** Housley, *Use of the HSS/LMS Hash-Based Signature Algorithm in CMS*, Jan 2025.
- **RFC 9882** Salter et al., *Use of the ML-DSA Signature Algorithm in CMS*, Oct 2025.
- **draft-ietf-tls-hybrid-design-16** Stebila, Fluhrer, Gueron, *Hybrid key exchange in TLS 1.3*, Sept 2025.
- **draft-ietf-lamps-pq-composite-sigs-16** Ounsworth, Gray, Pala, Klaussner, Fluhrer, *Composite ML-DSA for use in X.509 PKI*, Apr 2026.
- **draft-ietf-cose-dilithium-11** Prorock, Steele, *ML-DSA for JOSE and COSE*.
- **draft-ietf-ipsecme-ikev2-pq-auth-kem** IKEv2 PQ authentication.
- **draft-connolly-cfrg-xwing-kem-10** Connolly, Schwabe, Westerbaan, *X-Wing: general-purpose hybrid post-quantum KEM*, Mar 2026.
- **draft-ounsworth-cfrg-kem-combiners** Ounsworth, Wussler, Kousidis.
- **draft-becker-guthrie-noncomposite-hybrid-auth** Becker, Guthrie, Jenkins.
- **draft-bonnell-lamps-chameleon-certs** Bonnell et al., chameleon certificates.

### Academic papers

- **[Ducas+18]** Ducas, Kiltz, Lepoint, Lyubashevsky, Schwabe, Seiler, Stehlé, *CRYSTALS-Dilithium*, TCHES 2018(1).
- **[FouqueEtAl]** Fouque, Hoffstein, Kirchner, Lyubashevsky, Pornin, Prest, Ricosset, Seiler, Whyte, Zhang, *Falcon*, NIST PQC Round 3 submission, 2020. <https://falcon-sign.info/>
- **[BHKN+19]** Bernstein, Hülsing, Kölbl, Niederhagen, Rijneveld, Schwabe, *The SPHINCS+ Signature Framework*, ACM CCS 2019.
- **[BDH11]** Buchmann, Dahmen, Hülsing, *XMSS — A Practical Forward Secure Signature Scheme Based on Minimal Security Assumptions*, PQCrypto 2011.
- **[GPV08]** Gentry, Peikert, Vaikuntanathan, *Trapdoors for Hard Lattices and New Cryptographic Constructions*, STOC 2008.
- **[CD22]** Castryck, Decru, *An Efficient Key Recovery Attack on SIDH*, EUROCRYPT 2023 (eprint 2022/975).
- **[Guerreau22]** Guerreau, Martinelli, Ricosset, Rossi, *The Hidden Parallelepiped Is Back Again: Power Analysis Attacks on Falcon*, CHES 2022.
- **[KA21]** Karabulut, Aysu, *FALCON Down: Breaking FALCON Post-Quantum Signature Scheme through Side-Channel Attacks*, DAC 2021.
- **[Pod+18]** Poddebniak, Somorovsky, Schinzel, Lochter, Rösler, *Attacking Deterministic Signature Schemes Using Fault Attacks*, IEEE EuroS&P 2018.
- **[Genêt23]** Genêt, *On Protecting SPHINCS+ Against Fault Attacks*, TCHES 2023(3).
- **[Bern10]** Bernstein, *Grover vs. McEliece*, PQCrypto 2010.
- **[Bern09]** Bernstein, *Cost analysis of hash collisions: Will quantum computers make SHARCS obsolete?*, SHARCS 2009.
- **[JNRV20]** Jaques, Naehrig, Roetteler, Virdia, *Implementing Grover Oracles for Quantum Key Search on AES and LowMC*, EUROCRYPT 2020.
- **[BHT97]** Brassard, Høyer, Tapp, *Quantum Cryptanalysis of Hash and Claw-Free Functions*, 1997.
- **[Stev17]** Stevens, Bursztein, Karpman, Albertini, Markov, *The First Collision for Full SHA-1 (SHAttered)*, CRYPTO 2017.
- **[LP20]** Leurent, Peyrin, *SHA-1 is a Shambles*, USENIX Security 2020.
- **[Mend13]** Mendel, Nad, Schläffer, *Improving local collisions: New attacks on reduced SHA-256*, EUROCRYPT 2013.
- **[BLAKE3]** O’Connor, Aumasson, Neves, Wilcox-O’Hearn, *BLAKE3: One Function, Fast Everywhere*, spec 2020. <https://github.com/BLAKE3-team/BLAKE3>
- **[XWing24]** Barbosa, Connolly, Duarte, Gilcher, Hülsing, Varner, Westerbaan, *X-Wing: The Hybrid KEM You’ve Been Looking For*, IACR ePrint 2024/039; *IACR Communications in Cryptology* 1(1), 2024.
- **[Bind19]** Bindel, Brendel, Fischlin, Goncalves, Stebila, *Hybrid Key Encapsulation Mechanisms and Authenticated Key Exchange*, PQCrypto 2019.
- **[Bindel17]** Bindel, Herath, McKague, Stebila, *Transitioning to a Quantum-Resistant Public Key Infrastructure*, PQCrypto 2017.
- **[GHP18]** Giacon, Heuer, Poettering, *KEM Combiners*, PKC 2018.
- **[Checkoway16]** Checkoway et al., *A Systematic Analysis of the Juniper Dual EC Incident*, ACM CCS 2016.
- **[BH22]** Bellare, Hoang, *Efficient Schemes for Committing Authenticated Encryption*, EUROCRYPT 2022.
- **[Shamir79]** Shamir, *How to Share a Secret*, CACM 22(11), 1979.
- **[Feldman87]** Feldman, *A Practical Scheme for Non-interactive Verifiable Secret Sharing*, FOCS 1987.
- **[Pedersen91]** Pedersen, *Non-Interactive and Information-Theoretic Secure Verifiable Secret Sharing*, CRYPTO 1991.
- **[HJKY95]** Herzberg, Jarecki, Krawczyk, Yung, *Proactive Secret Sharing, Or: How to Cope with Perpetual Leakage*, CRYPTO 1995.
- **[BM99]** Bellare, Miner, *A Forward-Secure Digital Signature Scheme*, CRYPTO 1999.
- **[AR00]** Abdalla, Reyzin, *A New Forward-Secure Digital Signature Scheme*, Asiacrypt 2000.
- **[IR01]** Itkis, Reyzin, *Forward-Secure Signatures with Optimal Signing and Verifying*, CRYPTO 2001.
- **[Garfinkel05]** Garfinkel, *Design Principles and Patterns for Computer Systems That Are Simultaneously Secure and Usable*, MIT PhD, 2005.
- **[Komlo20]** Komlo, Goldberg, *FROST: Flexible Round-Optimized Schnorr Threshold Signatures*, SAC 2020.
- **[Ruffing22]** Ruffing, Ronge, Jin, Schneider-Bensch, Schröder, *ROAST: Robust Asynchronous Schnorr Threshold Signatures*, CCS 2022.
- **[delPino24]** del Pino, Katsumata, Maller, Mouhartem, Prest, Saarinen, *Threshold Raccoon*, IACR eprint 2024/184.
- **[PQXDH]** Kret, Schmidt, *The PQXDH Key Agreement Protocol*, Signal, Sept 2023.
- **[PQ3]** Apple Security Engineering, *iMessage with PQ3: The New State of the Art in Quantum-Secure Messaging at Scale*, Feb 2024.

### Industry / deployment sources

- **[CF-PQ25]** Westerbaan et al., *The state of the post-quantum Internet in 2025*, Cloudflare Research blog, Oct 2025. <https://blog.cloudflare.com/pq-2025/>
- **[ChromeNotes]** Google, *Chrome Enterprise and Education release notes*, Chrome 131 ML-KEM switchover (Nov 2024).
- **[OpenSSL3.5]** OpenSSL Project, *OpenSSL 3.5 Final Release*, 8 Apr 2025.
- **[OpenSSH-PQ]** OpenSSH release notes 9.0, 9.9, 10.0, 10.1; openssh.org/pq.html.
- **[Thales-LunaPQC]** Thales, *Luna HSM v7.9 Delivers PQC Readiness at Scale*, cpl.thalesgroup.com, 2025.
- **[ThalesTCT-715]** Thales TCT, *Luna T-Series HSM 7.15.0 Release*.
- **[Utimaco-QP]** Utimaco, *Quantum Protect — PQC for u.trust GP HSM Se-Series*; CAVP validation Oct 2025.
- **[AWS-PQC]** AWS, *How to create post-quantum signatures using AWS KMS and ML-DSA*, 2025; AWS-LC FIPS 3.0 CMVP MIP.
- **[Yubico-2026]** Yubico, *Future-proofing authentication: post-quantum cryptography*, yubico.com blog, 2025–2026.
- **[Nitrokey-PQC]** Nitrokey, *FIDO’s, WebAuthn’s Post-Quantum Future*, 2023 (status unchanged 2026).
- **[SLIP39]** SatoshiLabs, *Shamir’s Secret-Sharing for Mnemonic Codes*, SLIP-0039.
- **[W3C-DID]** W3C, *Decentralized Identifiers (DIDs) v1.0*, Recommendation, July 2022.
- **[BSI-TR02102]** BSI, *Technische Richtlinie TR-02102-1: Kryptographische Verfahren*, 2024.
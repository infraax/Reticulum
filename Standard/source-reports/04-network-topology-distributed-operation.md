# N.A.P. Track 3 — Network Topology and Distributed Operation

**A role-asymmetric, transport-portable, cryptographically layered network design for a 30-year single-operator personal archive spanning the Netherlands and Poland.**

N.A.P.’s Track 3 answers one question: *what is the minimum viable network that makes corruption of this archive require the simultaneous corruption of every layer?* The recommended architecture is a four-node initial deployment — Arnhem/Rotterdam (primary), parents NL (warm replica), sister NL (witness), brother PL (cold archive) — running Tailscale with Tailnet Lock today, provisioned through infrastructure-as-code so migration to Headscale or pure WireGuard is a same-day operation. Nodes carry explicit, non-interchangeable roles (ingress, storage, witness, anchor, audit, edge, cold) with role certificates issued by an offline CA and, where hardware permits, bound to TPM 2.0 keys. Storage integrity rests on RFC 6962-style Merkle proofs over the corpus, weekly challenge-response audits, monthly OpenTimestamps anchoring to Bitcoin, and a recursively anchored audit log. The network operates on the principle the operator stated plainly: these are not peers; they are dedicated entities with exact functions that other parts see and understand.

This document is Track 3 of six. It assumes Track 4 (LoRa/edge) and Tracks 5–6 (successor protocol, data semantics) are produced separately.

-----

## Part A — Transport layer: Tailscale, Headscale, and alternatives

### A.1 Tailscale architecture, in detail

Tailscale splits cleanly into a **control plane** (Tailscale-hosted SaaS at `login.tailscale.com`) and a **data plane** (peer-to-peer WireGuard tunnels). The canonical references are Pennarun’s *How Tailscale works* (March 2020) and Anderson’s *How NAT traversal works*, both on the Tailscale blog. The data plane is a full mesh — every peer tunnelled to every other peer, not hub-and-spoke — running userspace `wireguard-go` inside `tailscaled`.  WireGuard itself uses Curve25519 ECDH, ChaCha20-Poly1305 AEAD, BLAKE2s hashing, SipHash24 for hash tables, and HKDF for key derivation: the opinionated cipher suite described in Donenfeld’s WireGuard whitepaper. **Data-plane session keys rotate approximately every two minutes** as a standard WireGuard behaviour;  this is orthogonal to node-identity rotation.

The control plane performs three roles. First, each node generates a **machine key** (Curve25519) on install and authenticates to the control server with a `crypto_box` handshake under TLS.  Second, each node generates a separate **node key** on login and uploads its public half, where it is bound to a user identity  delegated to an external OIDC/SAML IdP — Tailscale does not hold passwords.  Third, each client keeps a long-poll HTTPS connection open so key authorisations propagate near-instantaneously.  **MagicDNS** resolves `hostname.tailnet-name.ts.net` to tailnet-private addresses in the CGNAT range `100.64.0.0/10` and the ULA `fd7a:115c:a1e0::/48`; resolution happens client-side by intercepting DNS queries on the Tailscale interface. **ACLs** live in a central HuJSON policy file that the coordination server compiles into per-node packet-filter rules pushed to every peer  — enforcement is therefore distributed, but authorship is central.

**DERP** (Designated Encrypted Relay for Packets) is Tailscale’s TCP-over-HTTPS relay fleet, reachable from any network that allows outbound 443. It replaces TURN entirely  and cooperates with STUN on UDP 3478 for NAT-type discovery. Every new tunnel begins via DERP  while Tailscale races STUN/ICE candidates; per Tailscale’s own telemetry more than 90% of connections upgrade to direct UDP.  Importantly, **DERP relays see only already-sealed WireGuard frames keyed to the destination public key**; they cannot decrypt payloads.   Tailscale the company can therefore observe, for any tailnet: node public keys, the machine-key/OIDC identity binding, hostnames and OS strings, advertised and observed public IP:port candidates, DERP region selections, the full ACL policy file, and connection-up/down events. It cannot decrypt traffic, and **node private keys never leave the device**.  

The residual risk is subtle: because the coordination server distributes peer public keys, a compromised or hostile control plane could substitute attacker-controlled keys and insert itself as a man-in-the-middle peer.  This is exactly the attack addressed by **Tailnet Lock**, which forces every new node key to carry  an Ed25519 signature from a designated signing node; BLAKE2-chained authority-update messages  form a tamper-evident log. Tailnet Lock’s disablement secret is printed once  and must be kept on paper. By default, devices must re-authenticate via SSO every 180 days;  this can be disabled per-node, which matters for headless family-hosted machines.

### A.2 Threat model: the world without Tailscale

Four scenarios deserve explicit planning.

**Short coordination-server outage (hours to a day).** Existing WireGuard tunnels keep running because session state and cached peer information are node-local. New peers cannot join and ACL updates stall, but data flows normally. DERP is a separate cluster and unaffected. For an established, stable tailnet, a brief control-plane outage is invisible to applications.

**Extended outage (weeks to months).** The slow death mechanism is node-key expiry: the default 180-day SSO re-auth cycle cannot complete without a reachable control server, and nodes gradually get locked out as their individual expiry windows pass. The mitigation — disable expiry on headless nodes — is straightforward and should be a baseline N.A.P. policy.

**Tailscale acquired, hostile, or shuts down with notice.** The operational response is: immediately run `tailscale lock init` on a trusted signing node to block silent node insertion; export the policy file, device list, and preauth keys; stand up Headscale on the VPS; migrate. Total elapsed time with rehearsed procedure is hours.

**Tailscale control plane compromised.** Without Tailnet Lock, an attacker can add rogue nodes and MITM traffic. **With Tailnet Lock, an attacker’s injected keys lack a valid signature and are rejected by every already-locked node.** Tailnet Lock should therefore be enabled *before* any sensitive data traverses the N.A.P. network.

The operational rule for N.A.P. is Tailnet Lock on from day one, SSO expiry disabled on stable headless nodes, and a rehearsed migration playbook kept in source control.

### A.3 Headscale as self-hosted alternative

Headscale (`github.com/juanfont/headscale`) is an open-source reimplementation of the Tailscale coordination server.  As of April 2026 the project is on the 0.2x series with active releases through 2025, a substantial contributor base, and at least one maintainer employed by Tailscale and permitted to contribute on work hours  — which *reduces* the bus-factor risk relative to purely volunteer projects but does not eliminate it. Feature parity is high for the subset N.A.P. needs: node registration and preauth keys, MagicDNS and split-DNS, Taildrop, tags, subnet routers, exit nodes, dual-stack IPv4/IPv6, ephemeral nodes, embedded DERP, and ACLs  in Tailscale’s HuJSON format. **What Headscale does not provide is Tailnet Lock, Funnel, Serve, advanced network flow logs, multi-tailnet tenancy, and the polished Tailscale SSH session recording.** For N.A.P. these are not load-bearing: the operator does not need multi-tenancy, does not publish public services (Funnel), and already treats Tailnet Lock as a pre-migration compensator.

Standard Tailscale clients on Linux, macOS, Windows, iOS and Android connect to Headscale by overriding the login server (`tailscale up --login-server=https://headscale.example.com`). On mobile the option is reachable via a debug menu, which is workable for a single operator but slightly awkward when helping family members. 

Self-hosting requires only a small VPS, a TLS certificate, SQLite (sufficient at N.A.P. scale), and DNS. Total monthly cost on Hetzner CAX11 is about €3.79. **There is no official migration tool from Tailscale to Headscale:**  every node must log out of Tailscale and re-register with Headscale, meaning every node gets a new node key and typically a new tailnet IP. Hostnames, the HuJSON ACL (with minor user-field edits), tags, tagOwners, and split-DNS configurations port with manual re-entry. For a 5–20-node N.A.P. this is a one-to-two-evening migration, which is acceptable given that the trigger for migration is almost always a one-time event.

### A.4 Pure WireGuard without coordination

The WireGuard whitepaper describes a single-round-trip NoiseIK handshake, static Curve25519 identities, and a cryptographically opinionated design with no cipher negotiation. There is no discovery, no NAT traversal machinery, and no ACL language — just **cryptokey routing**, in which the `AllowedIPs` field on each peer doubles as source filter and destination route.

Operating pure WireGuard for 5–20 nodes is tractable. Each node holds an `[Interface]` stanza plus N-1 `[Peer]` stanzas; for ten nodes that is ninety peer entries to maintain. IP allocation is operator-chosen (e.g., `10.42.0.0/24` with stable indices per node), endpoints use DDNS for dynamic-IP residential ISPs, and `PersistentKeepalive = 25` keeps NAT mappings alive. Tooling dramatically reduces the per-node burden: **Ansible-rendered configs driven by a single `hosts.yaml` inventory** are how most operators at this scale work, producing immutable per-node `wg0.conf` files on each playbook run. `wg-quick` and `systemd-networkd` provide native up/down handling; `innernet` (Rust,  invitation-file based) automates CIDR allocation; `wgsd` uses DNS-SD for endpoint discovery.

What is lost compared to Tailscale or Headscale is automatic NAT traversal (see A.6), device discovery, sophisticated ACLs beyond cryptokey routing, and MagicDNS. What is gained is **zero vendor dependency**: every component is self-hosted, the kernel module is in mainline Linux, and the protocol is simple enough to audit end-to-end. For N.A.P., pure WireGuard is the **ultimate fallback** — the configuration the operator must be able to reach within a day if Tailscale and Headscale both become unviable.

### A.5 Hybrid, migration-ready recommendation

The operational posture that best serves a 30-year horizon is: **use Tailscale today for convenience, but keep the tailnet state declarative and replayable, and maintain a self-hosted DERP as an operational dry-run for the two fallback configurations.**

Concretely, a single git repository (`nap-infra/`) holds a canonical `hosts.yaml` inventory, an `addresses.yaml` mapping, the HuJSON policy, split-DNS records, and three Ansible roles — one each for Tailscale, Headscale, and pure WireGuard — all driven off the same inventory. The Tailscale Terraform provider manages ACL, DNS, and device-authorisation keys declaratively; the state of the tailnet lives in git, not in the Tailscale dashboard. IPv6 ULA addresses (`fd7a:115c:a1e0::/48`) are preserved across all three backends, so application-layer configuration (SSH, Syncthing, archive software) binds to stable `fd7a:…` addresses and remains untouched on migration day. A self-hosted DERP on a €4/month Hetzner VPS runs alongside Tailscale’s, both operationally proving the relay works and pre-provisioning the infrastructure that Headscale or pure WireGuard will need.

The portability contract across the three backends is:

|Artifact                           |Portable?                                   |Notes                                           |
|-----------------------------------|--------------------------------------------|------------------------------------------------|
|Hostnames                          |Yes, via `hosts.yaml`                       |Re-entered on each backend                      |
|Node identity keys                 |No; regenerated on transition               |Auth-key-driven auto-registration minimises pain|
|Tailnet IPs (100.64/10 + fd7a::/48)|ULA preserved; v4 pinnable on Headscale     |Applications bind to v6                         |
|ACL policy                         |HuJSON → HuJSON → nftables                  |Translator script for the last hop              |
|DNS / MagicDNS                     |Tailscale DNS → Headscale → self-run CoreDNS|Same naming scheme                              |
|Preauth keys                       |Scripted creation; secrets in SOPS          |—                                               |

The migration playbook: (1) *today* — Tailscale + Tailnet Lock + IaC + self-hosted DERP, (2) *Headscale path* — a few hours, register all nodes with the self-hosted control server, (3) *pure-WG path* — a day, Ansible renders wg0.conf, VPS acts as WG relay, replace MagicDNS with Unbound on VPS.

### A.6 CGNAT, IPv6, and the Dutch residential context

Dutch residential IPv6 adoption is mixed: Akamai measures approximately 36% and APNIC approximately 47% of NL users  reaching IPv6 services,  with Google’s country-level figure considered unreliable since 2022.  **The Netherlands lags France (roughly 79% per APNIC November 2025),  Germany and Belgium.** The practical situation by ISP: KPN (including former XS4ALL) has public IPv4 on most plans and widely-deployed native IPv6; Ziggo has public IPv4 on most plans and native IPv6 on DOCSIS; Odido (formerly T-Mobile/Tele2)   has dynamic IPv4 and **no IPv6 in 2024–2025**  despite a long-announced roadmap;  Delta Fiber uses CGNAT by default but customers can toggle it off in the MijnDelta portal;  Freedom Internet provides public IPv4 and native IPv6 by design.

WireGuard handles IPv6 endpoints natively — `Endpoint = [2001:db8::1]:51820` is standard — and when both ends have globally routable IPv6 the need for NAT traversal evaporates entirely. Residential IPv6 prefixes are typically delegated dynamically with a /56 or /48 that rotates on modem reboot, so DDNS per-node is still recommended even in the IPv6 case. `PersistentKeepalive = 25` remains useful to hold state through stateful firewalls.

When both endpoints are behind CGNAT and neither has usable IPv6 — a realistic case for two Odido nodes — **vanilla WireGuard cannot hole-punch**. Tailscale’s own documentation is explicit that hard-NAT scenarios force DERP fallback.   The self-hostable equivalent for pure-WireGuard mode is a VPS with public IPv4 acting as a relay: each home node opens an outbound tunnel to the VPS with `PersistentKeepalive = 25`, and all home-to-home traffic routes via the VPS. At Hetzner prices this costs €3.49–3.79 per month for 20 TB of EU traffic, which is multiple orders of magnitude more than N.A.P. will use. Running `cmd/derper` (Tailscale’s open-source DERP binary, BSD-3-Clause) on the same VPS gives an identical fallback for Headscale mode; forcing traffic through the custom region with `OmitDefaultRegions: true` exercises the relay continuously. 

-----

## Part B — Node roles: architecture of asymmetric participation

### B.1 Role taxonomy

The operator’s seven-role taxonomy is sound but has gaps when tested against mature permissioned systems (Hyperledger Fabric’s execute/order/validate split, Corda’s notary, Ethereum’s attestation committees). Four roles should be added: an **identity/CA node** that issues role certificates from an offline key, a **time-stamping/notary node** for fine-grained timestamps between anchor events, a **directory/bootstrap node** for peer-list dissemination, and a **diversity replica** — a second implementation with different filesystem, disk vendor, and erasure-coding parameters to defend against correlated failure modes documented in Facebook’s f4 retrospective and Backblaze’s drive-stats analyses.

Hard separation-of-duties rules: ingress nodes must never also audit; audit nodes must never also hold the role they audit; anchor wallet keys must be distinct from role-identity keys; cold nodes must never serve online. Anchor should be split into BTC-anchor and ETH-anchor (different chains, different wallets, uncorrelated risks); witness and directory can coexist on the same Pi because both are small append-only structures; cold archive and CA can coexist in an air-gap context provided the CA key is stored physically separately from the corpus data.

### B.2 Per-role specifications

**Ingress node.**

|Field                 |Specification                                                                                                                                                |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Inputs                |Raw corpus submissions from operator, timestamps, operator signatures                                                                                        |
|Outputs               |Canonicalised entry + manifest (content hash, length, MIME, schema version); queued messages to storage + witness; ingress-signed receipt                    |
|Integrity requirements|Signs (entry_hash, submission_time, ingress_id) with role key; publishes append-only ingress log whose Merkle root is periodically pushed to witnesses       |
|Minimum hardware      |4-core x86 or Pi 4 8 GB, 64 GB SSD scratch, TPM or signed role cert                                                                                          |
|Failure if absent     |Writes halt; read-only operation continues                                                                                                                   |
|Failure if compromised|Can forge timestamps, inject fabricated entries, drop submissions; cannot rewrite anchored history; damage bounded to window between compromise and detection|

**Storage node.**

|Field                 |Specification                                                                                                                                         |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
|Inputs                |Canonicalised entries or erasure-coded shards from ingress; repair/rebuild requests from audit                                                        |
|Outputs               |Signed “I hold shard X with hash H at time T” attestations; data on read; Merkle proofs in response to challenge                                      |
|Integrity requirements|Per-shard SHA-256/BLAKE3 hash tree; signed storage-attestations; bounded-time challenge response                                                      |
|Minimum hardware      |x86 or Pi 4 + external SSD/HDD; ≥ 2 TB usable; ECC RAM preferred; ≥ 10 Mbit/s link                                                                    |
|Failure if absent     |Reduced replica count; data loss only if replicas drop below EC threshold                                                                             |
|Failure if compromised|Can return bit-rotted data (caught by hash check), refuse to serve (liveness only), fabricate attestations until challenged; cannot forge global state|

**Witness node.**

|Field                 |Specification                                                                                                                                                                                                                   |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Inputs                |Signed hashes, manifests, Merkle roots from ingress/storage/audit; anchor receipts                                                                                                                                              |
|Outputs               |Append-only witness log (RFC 6962-style); signed STH periodically; inclusion proofs on request                                                                                                                                  |
|Integrity requirements|Tamper-evident append-only log; signs (tree_size, root_hash, timestamp); gossips STHs so split-view is detectable                                                                                                               |
|Minimum hardware      |Pi 4 2–4 GB + 32–128 GB storage; always-on preferred                                                                                                                                                                            |
|Failure if absent     |Loss of one independent attestation channel; at zero witnesses, no cross-check of anchor correctness                                                                                                                            |
|Failure if compromised|Can sign forked log head — but equivocation is cryptographically detectable when other witnesses compare STHs; most dangerous attack is colluding with ingress, defeated by requiring ≥ 2 witness signatures on ingress receipts|

**Anchor node.**

|Field                 |Specification                                                                                                                                                       |
|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Inputs                |Periodic Merkle roots from witness log (hourly to monthly)                                                                                                          |
|Outputs               |Public-chain transactions containing the root (OP_RETURN or OTS calendar); anchor receipts (txid, block height, root)                                               |
|Integrity requirements|Proves anchored root equals a root the witnesses previously signed; funded wallet key distinct from role identity; deterministic address derivation                 |
|Minimum hardware      |x86 with reliable internet, SPV or OTS client, funded wallet; HSM/TPM strongly recommended                                                                          |
|Failure if absent     |Loss of external tamper evidence; internal trust unchanged                                                                                                          |
|Failure if compromised|Can anchor wrong roots (caught at next audit cycle); can drain wallet; cannot retroactively alter historical anchors. BTC+ETH split limits single-chain blast radius|

**Audit node.**

|Field                 |Specification                                                                                                    |
|----------------------|-----------------------------------------------------------------------------------------------------------------|
|Inputs                |Role directory; witness STHs; storage attestations; anchor receipts; randomness from drand or on-chain block hash|
|Outputs               |Signed audit reports with verdict and evidence; aggregated health dashboard; alerts                              |
|Integrity requirements|Audit randomness unpredictable in advance; audit reports logged into witness; must not hold any role it audits   |
|Minimum hardware      |Pi 4 4 GB; minimal storage; reliable network                                                                     |
|Failure if absent     |Silent storage rot or witness collusion goes undetected                                                          |
|Failure if compromised|Can issue false “all good” reports; defeated by ≥ 2 independent auditors and cross-checking in witness log       |

**Edge node (LoRa / out-of-band).**

|Field                 |Specification                                                                                                      |
|----------------------|-------------------------------------------------------------------------------------------------------------------|
|Inputs                |Signed status beacons over LoRa/packet mesh (node-alive, latest witness STH, latest anchor txid)                   |
|Outputs               |Propagates beacons; optionally accepts ≤ 200-byte hash-only submissions when primary network is down               |
|Integrity requirements|Only signed beacons forwarded; rate-limited and sequence-numbered; holds no authoritative state                    |
|Minimum hardware      |Pi Zero / Pi 4 + LoRa HAT (SX1276/1262); < 1 W idle; optional solar                                                |
|Failure if absent     |Loss of out-of-band side channel; primary channels still work                                                      |
|Failure if compromised|Can replay/delay/drop beacons; cannot forge them; worst case makes edge appear silent, prompting human verification|

**Archive cold node.**

|Field                 |Specification                                                                                                                             |
|----------------------|------------------------------------------------------------------------------------------------------------------------------------------|
|Inputs                |Scheduled full or incremental sync from storage; encrypted at rest with operator-only key; signed sync manifest                           |
|Outputs               |On mount: verification report; on demand: recovery image                                                                                  |
|Integrity requirements|Hardware write-protection when idle; filesystem scrub (ZFS/btrfs); signed “last sync” record in witness log; physical fire-safe siting    |
|Minimum hardware      |x86 mini-PC + HDD array or LTO tape; offline by default; bootable from read-only medium                                                   |
|Failure if absent     |Regional disaster or cryptolocker becomes existential                                                                                     |
|Failure if compromised|Highest gravity if compromise predates last verified sync; mitigated by witnessed/anchored sync ceremony and monthly operator verification|

**Identity / CA node (added).** Offline, operator-laptop-only, issues Ed25519 role certificates binding `{role, machine_fingerprint, validity_window}`. Optional Shamir split (2-of-3) on the signing key so operator death does not destroy the trust root.

**Notary / time-stamping node (added).** Signs `(hash, RFC-3161-style TSA timestamp)` tuples with a monotonic TPM counter, filling the gaps between anchor events. Mirrors Corda’s non-validating notary model: sees only hashes, not content.

**Directory / bootstrap node (added).** Read-mostly signed peer registry. Kept on ≥ 3 machines, usually colocated with witnesses.

**Diversity replica (added).** A second storage implementation with deliberately different software (e.g., ZFS on FreeBSD instead of Linux ext4/btrfs), different disk vendor, and different erasure-coding parameters. Defends against correlated firmware and vendor-bug failure waves documented by Backblaze and Facebook’s f4.

### B.3 Role assignment, combination, and rotation

A role can coexist with others on a single machine only when separation-of-duties and resource-profile constraints both permit it. The binding compatibility matrix is:

|       |Ingress|Storage|Witness|Anchor|Audit|Edge|Cold|CA|
|-------|-------|-------|-------|------|-----|----|----|--|
|Ingress|–      |⚠      |⚠      |❌     |❌    |✓   |❌   |❌ |
|Storage|⚠      |–      |⚠      |⚠     |❌    |✓   |⚠   |❌ |
|Witness|⚠      |⚠      |–      |⚠     |⚠    |✓   |⚠   |❌ |
|Anchor |❌      |⚠      |⚠      |–     |❌    |❌   |❌   |❌ |
|Audit  |❌      |❌      |⚠      |❌     |–    |✓   |❌   |❌ |
|Cold   |❌      |⚠      |⚠      |❌     |❌    |❌   |–   |✓ |

Legend: ✓ safe · ⚠ safe if topology has ≥ 1 other independent instance · ❌ forbidden.

**Rotation.** Over 30 years each physical slot will be replaced 4–6 times, so the protocol must handle role transitions as first-class events. The mechanism, inspired by Ethereum’s beacon-chain committee shuffling: time is divided into 30-day epochs; the CA issues epoch-scoped role certificates; a shuffle function seeded by the previous epoch’s anchored Merkle root XORed with a drand pulse chooses rotations in a publicly-verifiable, unpredictable way. Anchor and cold roles do not rotate (wallet continuity, physical vaulting) but receive annual key re-issuance. Handover requires the outgoing instance to sign a transfer record in the witness log and the incoming instance’s first valid message to be its certificate plus a signed “ready” statement.

**Cryptographic binding to a machine.** Three levels of strength are available. Level 1 is a simple host Ed25519 key plus signed role certificate — cryptographic but offers no evidence the key still lives on the original hardware, adequate for edge. Level 2 is TPM 2.0-backed keys, where keys are generated inside the TPM and marked non-exportable, and quotes over PCRs attest to boot state; this is the right level for ingress, storage, witness, audit, and anchor. Level 3 adds remote attestation to every protocol message with a fresh TPM quote over a nonce; expensive but justified for high-value operations like emitting a new anchor transaction.

On x86 hardware, TPM 2.0 is usually present as firmware TPM (Intel PTT, AMD fTPM) or discrete, with kernel support via `/dev/tpm0` and `tpm2-tools`. **On Raspberry Pi 4 the SoC has no built-in TPM;** add-on modules are required, most commonly **LetsTrust** (Infineon SLB 9670/9672) at approximately €30 per Pi, GPIO-mounted, supported by mainline Linux via a `dtoverlay=tpm-slb9670` device-tree entry. An important caveat: Raspberry Pi has no secure boot in its closed-source first-stage bootloader, so PCR0 cannot be meaningfully measured back to an immutable ROM as on x86 UEFI. Measured boot is partial (U-Boot → kernel → initrd); the pre-U-Boot chain is trust-on-first-use. For this reason the highest-value roles — ingress, anchor, CA — should be placed on x86 mini-PCs with UEFI Secure Boot and discrete TPM, with Pi 4 reserved for witness, audit, and edge.

### B.4 Minimum viable role sets

At **N = 3**, strict separation of duties is impossible; the goal is to preserve tamper evidence rather than live BFT. Node A (x86 laptop) holds ingress, witness₁, anchor, and the offline CA. Node B (Pi 4 + HDD) holds storage and witness₂. Node C (Pi 4 + external disk, ideally at the Poland site) holds storage, audit, and cold. Two independent witnesses on different hardware; audit is not on the ingress machine; anchor is on the most capable box; cold is rotated on demand. This tolerates loss of any one node with a Reed-Solomon(2,1) parity arrangement. BFT is degenerate at this scale — safety relies on operator personal inspection, not automated consensus.

At **N = 10**, steady-state: 1 ingress (x86 with TPM at primary site), 4 storage (2 NL + 2 PL, RS(4,2)), 3 witness (2 NL + 1 PL, all Pi 4 with LetsTrust), 1 anchor BTC (x86, funded wallet, redundant internet), 1 audit (Pi 4, rotating among a pool of three candidates every 90 days), 1 edge (Pi Zero + LoRa), plus virtual CA and cold. Two-site diversity; 2-of-3 witness quorum; add ETH-anchor when N reaches 11.

At **N = 20**, mature: 2 ingress (primary + hot-standby, only one active at a time with witness-quorum lease), 8 storage (RS(8,3), 4 NL + 4 PL), 5 witness (odd to force majority), 2 anchor (1 BTC + 1 ETH), 3 audit (rotating randomised assignment), 2 cold (one fire-safe NL, one fire-safe PL), 2 edge (LoRa at both sites), 1 directory, 1 notary, 1 diversity replica, plus virtual CA.

**The quantitative argument for these counts.** Storage replicas plateau around 4–5. With Reed-Solomon(n,k), a 5-drive cohort at Backblaze’s fleet AFR of approximately 1.31–1.36% (2024–2025) has probability on the order of 2×10⁻⁷ of losing 3 drives in the same monthly repair window — already negligible. Going to 10 replicas buys four more orders of magnitude against independent failure but leaves correlated failure (firmware bugs, vendor defects, lightning, seizure) untouched. Facebook’s f4 moved from 3.6× replication to RS(10,4) plus cross-datacentre XOR(2,1) for an effective 2.1×; Microsoft Azure Storage uses Local Reconstruction Codes for similar efficiency. Witness and audit scale O(log N) because gossip-detected divergence requires only log N hashes. Anchor at 2 (BTC + ETH) is the knee of the curve; 3+ is diminishing.

### B.5 Byzantine fault tolerance under role asymmetry

Classical PBFT (Castro & Liskov, OSDI 1999) assumes n identical replicas and tolerates f < n/3 Byzantine faults, requiring n ≥ 3f+1. The 3f+1 bound comes from quorum-intersection in an asynchronous network. N.A.P.‘s nodes are not identical; roles differ in authority, integrity responsibility, and failure semantics, so the relevant literature generalises or refactors PBFT’s uniform-peer assumption.

**Hierarchical BFT** (Wang & Guan, *Sensors* 2022) divides nodes into layers with intra-group consensus feeding an upper layer, cutting message complexity from O(n²) to roughly O(n). Directly applicable: N.A.P. naturally forms two layers — a high-trust core of witness+audit+anchor agreeing on Merkle roots, and a capacity periphery of storage+ingress+edge passing signed messages to the core. **Stellar Consensus Protocol** (Mazières, 2015) generalises Byzantine agreement by letting each node pick its own quorum slice, with system-wide quorums emerging from the union-intersection of slices. SCP is the best formal match for the operator’s layered-trust intuition; its full machinery is overkill at N = 20 but its quorum-slice notation is the right way to express N.A.P.’s trust graph.

**Weighted BFT** (Tendermint, Algorand, Ethereum PoS) measures the 2/3 threshold in weight rather than headcount. N.A.P. should assign role weights — witness 3, audit 2, storage 2, anchor 3, ingress 1 — and set a 2/3-weighted threshold for publishing anchor roots. With the operator’s example composition of 1 ingress, 5 storage, 3 witness, 1 anchor, 2 audit, total weight is 24; a 16/24 threshold requires essentially the full witness set plus both audits plus anchor to sign, which is far above any realistic collusion set. **Hyperledger Fabric’s execute-order-validate split** is the most direct architectural template: ingress ↔ client, storage ↔ committer, witness ↔ orderer, audit ↔ endorsing peer. Fabric’s endorsement-policy language expresses “valid iff signed by ingress and 2-of-3 witnesses” as a first-class construct. **Corda’s notary service** (validating or non-validating) is the source of N.A.P.’s added notary role; using a non-validating notary for timestamping preserves archive confidentiality against even its own infrastructure. **Flexible Paxos** (Howard et al. 2016) permits phase-1 quorums to be large (rare reconfig) while phase-2 quorums are small (everyday accept); this legitimises N.A.P.’s asymmetric handling of role handover versus routine ingress. **Flexible BFT** (Malkhi et al. 2019) lets clients pick their own quorum size based on their own threat assumption, decoupling committer roles from learner roles — directly relevant because a future historian reading N.A.P. may insist on “majority of witnesses AND anchored on BTC AND 6 blocks deep” before trusting a fact. **BLS threshold signatures** (Ethereum beacon chain) aggregate hundreds of validator signatures over identical data into a single 96-byte signature; for N.A.P.’s long-horizon witness-STH and anchor-root signing, a t-of-n BLS threshold scheme provides the best storage and verification economics over a 30-year monotonically-growing log.

**A resilience model for the example mix.** Given 1 ingress + 5 storage + 3 witness + 1 anchor + 2 audit (n = 12), directional attack costs are:

|Attack objective                      |Minimum malicious set               |% of 12|
|--------------------------------------|------------------------------------|-------|
|Halt ingress (liveness)               |1 (ingress)                         |8%     |
|Corrupt a specific shard undetectably |3 storage + 1 audit                 |33%    |
|Forge a new ingest event              |1 ingress + 2 witness + 1 audit     |33%    |
|Rewrite historical anchored root      |impossible after anchor confirmation|—      |
|Halt anchoring (liveness)             |1 anchor + split-network            |8%     |
|Forge STH that survives external audit|2 witness + 1 audit + 1 anchor      |33%    |

The system tolerates 3 Byzantine nodes (25%) as long as they are not the specific 3 that constitute a collusion set. Adopting the weighted BLS-threshold aggregation on the two critical global statements — “this STH is authoritative” and “this anchor root is legitimate” — brings classical 1/3 Byzantine tolerance to the consensus-critical path while keeping the high-volume asymmetric paths lightweight.

-----

## Part C — Audit protocol

### C.1 What gets audited, and at what layer

N.A.P. audits four distinct properties. **State** is audited by Merkle-root equivalence: every node signs its current corpus-root and log-root, and pairs of nodes compare. **Retrievability** is audited by challenge-response: a verifier picks random chunk indices and demands chunks plus Merkle authentication paths. **Computation/anchoring** is audited by SPV-style inscription proof on a public chain. **Behaviour** — response timing, message-format conformance — is audited implicitly by the availability-on-challenge SLA defined in C.4.

The design philosophy is that N.A.P. is not Filecoin: no adversarial market, no Sybil threat, no economic slashing. The threat model is silent bit-rot, a single compromised node producing forged state, operator error, and long-term drift (software rot, key loss, forgotten procedures). Redundancy between layers provides the “impossible to corrupt at all layers simultaneously” property, not maximal strength at any one layer.

### C.2 Proof of retrievability

The foundational papers are **Juels & Kaliski**, *PORs: Proofs of Retrievability for Large Files* (ACM CCS 2007) and **Ateniese et al.**, *Provable Data Possession at Untrusted Stores* (ACM CCS 2007). Juels-Kaliski introduced sentinels — pseudorandom blocks embedded at secret positions — combined with an outer erasure code so that any non-trivial corruption is detectable. Ateniese PDP uses homomorphic RSA tags that let a challenger verify possession of c random blocks with a constant-size response. The detection probability for a single challenge of c random blocks against an adversary holding fraction (1−f) of blocks intact is 1 − (1 − f)^c; for f = 0.01 and c = 460, detection probability ≥ 99%.

**Filecoin’s Proof-of-Replication and Proof-of-Spacetime** (Benet et al., Protocol Labs whitepaper 2017) add two things PoR/PDP do not have: a slow non-parallelisable seal operation that forces the prover to hold a physically unique replica (defending against Sybil and outsourcing attacks), and a temporal dimension via iterated PoRep with timing bounds. **Arweave’s Proof-of-Access** (lightpaper v0.9) makes block production conditional on access to a randomly chosen historical recall block, economically compelling miners to store history. Both are massively overbuilt for N.A.P.: sealing costs 1–4 hours per 32 GiB sector, requires SNARK trusted setup, and defends against adversaries that do not exist in a single-operator context.

**Recommendation for a corpus under 1 TB.** Fixed-size 1 MiB chunks; SHA-256 Merkle tree over the chunks; root is 32 bytes. At audit time the verifier selects c chunk indices from a PRF seeded by `(date, audit-nonce)` where the nonce is public randomness (drand pulse or a Bitcoin block hash), demands each chunk plus its 20-deep authentication path (~640 B per chunk), recomputes SHA-256, and walks the path to the known root. With c = 20 per audit at corruption fraction f = 1%, one audit detects with probability ~18%; 30 daily audits detect with ~99.8%. Scaling c up to 460 still moves only ~300 KB per audit — trivial. This is **not** PoRep or PoSt: it is the simplest scheme that mathematically dominates silent bit-rot, which is the actual threat. Reed-Solomon(n,k) across storage nodes with t extra parity shards provides orthogonal recovery.

### C.3 Proof of state

The Merkle tree construction follows **RFC 6962** (Laurie, Langley, Kasper, *Certificate Transparency*, 2013) including the domain-separation bytes `0x00` for leaves and `0x01` for internal nodes. RFC 6962 provides two proof primitives — audit path (inclusion) and consistency proof (tree-at-size-n is a prefix of tree-at-size-m) — and an enormous tooling ecosystem (Go `trillian`, `ct-merkle`, `sigsum`) that N.A.P. can reuse directly.

For the append-only audit log, a **Merkle Mountain Range** (analysed optimally in Srinivasan et al., IACR ePrint 2025/234) is preferable to a classical binary tree. An MMR appends in expected O(1) time, most historical inclusion witnesses are *stable* (they change only when their mountain merges), and the provably optimal Θ(n log n) total-witness-change bound makes MMRs ideal for a 30-year monotonically-growing log. State comparison between two nodes then works pairwise: exchange signed `(state_root, tree_size)`; if different, binary-search down the tree (O(log n) round-trips); at the first diverging leaf, escalate to dispute resolution (C.5).

### C.4 Proof of anchoring

SPV proofs (Nakamoto 2008, §8) let a future verifier demonstrate transaction inclusion without a full chain: a Merkle branch to the block’s `merkle_root`, the 80-byte block header, and a chain of subsequent headers for proof-of-work depth. The Bitcoin headers chain to 2046 will be about 170 MB — trivially archivable.

Three anchoring mechanisms are practical. **Bitcoin OP_RETURN** supports one ≤ 80-byte output per transaction; a 32-byte Merkle root fits; a typical transaction is ~230 vB; at 2026 fees (average ~$0.82 per tx, median ~$0.30) a weekly anchor costs ~$0.08–$0.48. **Ethereum calldata** to a minimal contract costs ~21.5k gas (~$0.13–$0.85 at 2–10 gwei base-fee) with faster finality but less conservative long-term guarantees. **OpenTimestamps** (Todd, 2016) is the free, trust-minimised public service that does exactly this: it aggregates thousands of user hashes into a single Bitcoin transaction per calendar per day, returning `.ots` receipts that are verifiable with only Bitcoin headers and independent of the calendar’s continued existence.

**Recommendation.** Use OpenTimestamps as primary anchor (free, redundant across multiple calendars), with a self-submitted OP_RETURN path documented and rehearsed as fallback. Cadence: monthly for the combined state+log root. At 12 anchors per year × $0.50 worst case, direct anchoring costs roughly $6 per year and the OTS path costs nothing. Over 30 years the total ceiling is well under $1,000 even in pessimistic fee scenarios.

### C.5 Proof of uptime — not needed

Uptime as a continuous liveness signal conflates live-service liveness (Ethereum validator attestations every 6.4 minutes, Filecoin WindowPoSt every 24 hours, Chainlink oracles posting every block) with availability-on-demand. N.A.P. needs only the latter. A storage node powered off 340 days per year is perfectly fine as long as it responds when challenged. The recommended SLA is role-specific: anchor responds within 60 seconds, audit within 10 minutes, witness within 24 hours, storage within 7 days (boot, fetch challenge, respond). Non-response within the window triggers escalation to dispute resolution. No heartbeat, no gossip-based presence, no long-lived TCP.

### C.6 Dispute resolution

When audit produces a split — node X signs state root H1, nodes Y and Z sign H2 — the resolution protocol is role-weighted quorum voting with anchor-chain tiebreak. Weights: anchor 3, audit 2, storage 2, witness 1. With the example composition 1 anchor + 2 audit + 5 storage + 3 witness, total weight is 18; ≥ 2/3 (≥ 12) is required to decide. No single compromised node can deadlock.

When weighted votes do not reach 2/3 or are evenly split, **the latest Bitcoin-anchored state root is authoritative**. This is the core of the “cryptographically impossible to corrupt at all layers simultaneously” property: to forge N.A.P. state, an attacker must produce a forged chunk whose SHA-256 matches the anchored root, compromise enough audit-key-holders to reach 2/3 weighted quorum on the forged root, *and* rewrite Bitcoin back to the most recent anchor. The first and third are cryptographically infeasible; the second is logistically prohibitive given physically distributed nodes under separate control.

The **quarantine protocol** when a node’s claim loses: its signing key is marked revoked in the log; audit and storage flows route around it; the operator pulls its state, diffs against the consensus state, inspects hardware (SMART, ECC events, filesystem checksums); if the cause is repairable (bit-rot in a known chunk, key compromise) the node is restored from consensus state, re-keyed, and re-enrolled with a new audit key pair; if unexplained or hardware-suspect, the node is retired with its signing key permanently revoked in the anchored audit log.

FLP impossibility means strict asynchronous Byzantine agreement is unreachable with even one faulty node; N.A.P. sidesteps this the way every practical BFT system does — partial synchrony (the availability-on-challenge SLA) plus an external randomness beacon (Bitcoin block hashes) — so convergence is eventual with anchor-based tiebreakers ensuring liveness.

### C.7 Cadence and audit-log storage

The concrete 30-year schedule:

- **Every 5 minutes**: pairwise state-root gossip exchange.
- **Every hour**: pairwise log-root gossip exchange.
- **Weekly (Sunday 03:00)**: full PoR challenge with c = 460 random chunks to each storage node.
- **Monthly (1st)**: anchor the combined `(corpus_state_root, audit_log_root)` tuple to Bitcoin via OpenTimestamps.
- **Quarterly (1st of quarter)**: full sweep — every storage node streams its full corpus through SHA-256 and recomputes the state root from scratch, compared against the anchored root.
- **Annual**: operator-attended review covering key rotation, algorithm-agility, node retirement/addition.
- **Decadal (every 10 years)**: planned hash-algorithm migration with dual-hashed anchors during overlap.
- **On-demand**: triggered by node rejoin after offline period, anchor discrepancy, or operator intervention before major life events.

The **audit log is stored twice, intentionally**. The **in-corpus copy** lives as a first-class archive object; it is covered by the same PoR machinery, so corruption of the audit log triggers the same Merkle-proof failure, and a future archaeologist reading the archive finds its own audit history as an artefact. The **separate append-only MMR** contains every audit record `{timestamp, audit_type, challenger_id, responder_id, challenge_nonce, response_hash, verdict, signatures}` and may live on write-once media or object-lock storage. The MMR’s current root is included in the combined root that anchors to Bitcoin, so the audit log is anchored recursively. Retention is indefinite: entries are ~300 bytes each; across all nodes over 30 years the audit log fits in under 100 GB, and its preservation is precisely the evidence that enables a 2046 statement of the form “this photograph has been audited 1,247 times and last verified against Bitcoin block 987654.”

**Algorithm agility** is built into the log format: every record carries explicit `hash` and `sig` algorithm identifiers. On a 10-year rotation N.A.P. generates new state/log roots with the successor algorithm and anchors both the old-algorithm root and the new-algorithm root in the same OTS batch, producing a cryptographic bridge between eras.

-----

## Part D — Geographic distribution

### D.1 Threat-benefit analysis

**Natural disasters.** Fire at the building level is uncorrelated across separate buildings; any two nodes in different buildings eliminate ~100% of single-fire risk. Flood is the dominant Dutch risk: approximately 26% of the country lies below sea level and roughly 55% is flood-prone in combined coastal and river-floodplain scenarios. **Rotterdam sits behind the Maeslantkering storm-surge barrier in the Rhine-Meuse delta**; a barrier-failure scenario produces 1–5 m flood depths across much of the city. **Arnhem is on the Veluwe ridge at 15–100 m elevation and is one of the safest Dutch cities for flood risk**, though the Rhine floodplain east of the centre remains exposed. A Rotterdam + Arnhem pair gives meaningful flood decorrelation; adding a Poland node decorrelates Dutch catastrophic flood scenarios almost entirely. North Sea storms can affect all of NL simultaneously; cross-border diversity is the effective hedge.

**Legal seizure.** Any Dutch prosecutor can obtain a single warrant (Wetboek van Strafvordering Art. 96c, 110) that reaches every Dutch address linked to the operator. **Three nodes in NL are legally equivalent to one node for this threat.** Polish authorities would only act on a Dutch investigation via the **European Investigation Order** (Directive 2014/41/EU), recognised within 30 days and executed within 90. Refusal grounds (fundamental rights, ne bis in idem, immunities, territoriality, national security) exist but refusal rates are low. The practical advantage of the PL node is not immunity but **procedural friction, a second independent judicial review, and a paper trail** that gives the operator a defined window to intervene. Non-EU placement via MLAT would be slower but outside the EU legal framework entirely, introducing data-transfer complications the operator has deliberately avoided.

**Nation-state physical attack.** Extremely low probability over 30 years but non-zero; the 1,400 km NL–PL span across two NATO members with different strategic geographies decorrelates rather than eliminates.

**Accidental loss.** The single most common loss mode is operator mistake — accidental deletion, ransomware propagation, misconfiguration. Geography alone does not solve this; **write-asymmetry** does. A distant node is a natural place to park an append-only or offline copy because its physical inaccessibility enforces the asymmetry naturally.

**Political horizon.** Over 30 years EU continuity, member-state regimes, and platform continuity are all uncertain. Poland’s 2015–2023 rule-of-law concerns produced CJEU Art. 19(1) TEU case law and EIO-refusal grounds (the LM/Celmer line); the situation has moderated but remains a live monitoring item. A Polexit or Nexit would re-scope the cross-border node as a third-country transfer subject to GDPR Chapter V.

### D.2 Minimum viable distribution

|Configuration                  |Household loss|Regional disaster|Single-jurisdiction seizure|Management cost|
|-------------------------------|--------------|-----------------|---------------------------|---------------|
|1 site                         |✗             |✗                |✗                          |minimal        |
|2 sites same country           |✓             |partial          |✗                          |low            |
|3 sites same country           |✓             |✓                |✗                          |moderate       |
|**3 sites + 1 cross-border EU**|✓             |✓                |✓ (friction)               |moderate       |
|5+ sites multi-country         |✓✓            |✓✓               |✓✓                         |high           |

Marginal threat coverage peaks against operational overhead at **3 sites with 1 cross-border**. Each additional node costs ongoing electricity, ~5-year hardware refresh, software attention, key-rotation ceremony, and a maintained human relationship. Past four nodes a single operator hits realistic attention limits and incremental threat coverage is tail-probability. **Four is the correct upper end for the operator’s known locations.**

### D.3 Placement for the four known locations

|Node                                   |Role                                  |Compute   |Write mode                          |Flood exposure            |Legal exposure             |
|---------------------------------------|--------------------------------------|----------|------------------------------------|--------------------------|---------------------------|
|**Operator home (Arnhem or Rotterdam)**|Primary ingress + training            |High (GPU)|Full read/write                     |Rotterdam high; Arnhem low|Highest (operator-targeted)|
|**Parents NL**                         |Warm replica (online, delayed sync)   |Low–medium|Append-only, 7-day lag              |Town-dependent            |Moderate                   |
|**Sister NL**                          |Witness (Merkle-root attester)        |Minimal   |Read-only from sister’s side        |Town-dependent            |Low                        |
|**Brother PL**                         |Cold archive (offline, quarterly sync)|Minimal   |Append-only, offline between updates|Very low (continental)    |Lowest                     |

**If the operator has genuine choice of primary location, Arnhem is materially safer than Rotterdam; if the primary must live in Rotterdam it should be placed on ≥ 2nd storey with FDE and a UPS.** The parents’ warm replica runs with a deliberate 7-day sync delay so that operator-side corruption or ransomware does not propagate instantly. The sister’s witness node holds only signed Merkle roots and hash manifests, attests to the other nodes’ integrity, and imposes minimal hosting burden (a Pi-class device). The Poland cold archive is offline between quarterly update cycles, updated either by operator travel or by encrypted drives shipped and verified against hashes held by the witness — this node is the insurance policy against single-jurisdiction legal action, Dutch-wide natural disaster, and operator-propagated compromise.

### D.4 GDPR and cross-border legal analysis

**Pure self-data is out of GDPR scope.** Article 2(2)(c) excludes processing by a natural person in the course of purely personal or household activity, and Recital 18 clarifies the exclusion covers activities with no connection to a professional or commercial activity.

**The critical caveat is third-party data.** CJEU case law — *Lindqvist* (C-101/01), *Ryneš* (C-212/13), *Jehovan todistajat* (C-25/17) — narrows the household exemption whenever processing leaves the purely private sphere. The N.A.P. records conversations with others; every such recording contains third-party personal data (voice is biometric-capable, content identifies speakers). Those operations are **not** covered by the household exemption, and the operator is a data controller under Art. 4(7) for that subset. The resulting obligations — lawful basis (Art. 6, most realistically explicit consent under Art. 6(1)(a) or legitimate interest under Art. 6(1)(f)), transparency (Arts. 13–14), data-subject rights including erasure (best implemented as tombstoning on read rather than cryptographic removal from an append-only archive), Art. 32 security, and Art. 9 special categories (health, political opinion, etc., which conversation contents commonly touch) — apply to the third-party subset.

**Family members hosting equipment are best treated as out-of-scope physical-infrastructure providers**, not processors or joint controllers. CJEU joint-controller doctrine (*Wirtschaftsakademie* C-210/16, *Fashion ID* C-40/17) has expanded broadly but consistently requires that the joint controller *derive a purpose or benefit* from the processing. A family member passively hosting a sealed appliance with no credentials derives no purpose and exerts no influence over means or ends; the cleanest analysis is Recital 18’s last-sentence carve-out for commercial providers does not stretch to cover private unpaid favours. The defensible practical posture is a **one-page Hosting Memorandum per host** specifying: no access, no operation, physical hosting only, no derived purpose, no inspection or connection. This documents the factual basis for the out-of-scope position and — if a regulator disagreed — the memorandum’s content would substantially satisfy Art. 28(3) processor-contract requirements.

**Cross-border NL → PL is legally frictionless for data.** Art. 1(3) GDPR forbids member-state restrictions on personal-data movement within the Union; Regulation 2018/1807 forbids data-localisation requirements for non-personal data. No SCCs, no TIA, no Chapter V mechanism. The **EU Data Act** (Reg. 2023/2854, applicable from 12 September 2025) targets commercial data holders and cloud providers and does not impose substantive obligations on a non-commercial personal archive; it gives the operator useful *rights* (cloud-switching under Chapter VI) if commercial cloud is ever added. **Polish home IT has no registration or notification obligation** under the Polish PDPA (Ustawa z 10 maja 2018); Art. 35 DPIA thresholds are not crossed. Intra-EU hardware shipping is VAT- and customs-free for personal used goods; consumer cryptography is intra-EU uncontrolled under the Cat. 5 Part 2 mass-market exemption (Dual-Use Reg. 2021/821).

### D.5 Physical security baseline per node

|Requirement     |Primary                                        |Warm (parents)                                 |Witness (sister)                   |Cold (brother PL)                                                  |
|----------------|-----------------------------------------------|-----------------------------------------------|-----------------------------------|-------------------------------------------------------------------|
|FDE             |LUKS/BitLocker — mandatory                     |LUKS — mandatory                               |LUKS — mandatory                   |LUKS, passphrase only with operator — mandatory                    |
|Tamper-evidence |Nail-polish-on-screws photo, epoxied unused USB|+ locked enclosure                             |Tamper stickers                    |Epoxy-sealed case, photo-documented state, seal check on each visit|
|UPS             |Required                                       |Required                                       |Optional                           |Required during sync windows                                       |
|Household access|Locked room                                    |Locked cabinet                                 |Out-of-sight sufficient            |Locked cabinet separate from daily-life rooms                      |
|Environmental   |Dry, < 27 °C, away from kitchen                |Same                                           |Same                               |Fire-rated safe, 30–50% RH                                         |
|Network         |Tailscale-only; no inbound ports; SSH key-only |Tailscale-only, outbound pull-sync, 7-day delay|Tailscale-only, outbound hash-fetch|Air-gapped between sync windows; Ethernet-only when online         |
|Keys            |Primary holds all; YubiKey + passphrase        |Operator’s YubiKey; parents hold no key        |No key beyond LUKS passphrase      |LUKS key with operator; Shamir split with notary/lawyer/successor  |
|Verification    |Continuous ZFS scrub; monthly integrity test   |Monthly hash compare against witness           |Monthly STH attestation            |Quarterly full-archive hash compare on visit                       |

**FDE is mandatory with no exceptions.** A non-encrypted node in a family home is a personal-data incident waiting to happen through theft, burglary, or repair-shop visit.

### D.6 Operational relationship with family hosts

The Hosting Memorandum with each host says: don’t touch the device, don’t log in, leave power and network as installed, notify operator before electrical or ISP work, call the operator on physical damage / suspected tampering / law-enforcement visit / any third-party request, say “it’s a family member’s personal property” if asked, no photographs, hosting is indefinite and terminable on 30 days notice. The **successor protocol** (detailed in Track 5/6) relies on a sealed envelope with recovery instructions and a Shamir share held by a named successor; two other shares are held by a lawyer/notary and a second trusted party. **If a host moves, divorces, becomes uncomfortable, or dies, the device is retrieved promptly**; the operator should not leave a node in an unstable household, and for the Poland node in particular should maintain an extraction plan recoverable in about 72 hours under normal conditions, two weeks under stress.

-----

## Part E — Sync protocol

### E.1 State sync after downtime

The reference design is **ICP’s Catch-Up Package**: a CUP is a special message, not part of the blockchain, containing a Merkle root over full replicated state, the epoch summary block, the random beacon, and a threshold signature by ≥ 2/3 of subnet nodes under a constant subnet public key. A joining replica pulls the CUP, verifies one signature, and enters the state-sync subprotocol to fetch blobs keyed by Merkle root — no blockchain replay from genesis required.

**N.A.P. adapts this as follows.** Snapshot cadence is **weekly**, with forced on-demand snapshots on role changes, peer additions or revocations, and anchor events. A rolling 24-month window of weekly snapshots (~104) lives on storage nodes; older snapshots thin to quarterly then annual. Each snapshot contains the corpus Merkle root, the role-assignment table, the peer list (including public keys and supported protocol version ranges), the audit-log Merkle root, the anchor history, and the previous-snapshot hash with a sequence number. Snapshots are signed by an m-of-n quorum of witness + audit nodes with m = ⌈2n/3⌉; signatures are individual Ed25519 (and later ML-DSA), not threshold-aggregated — at this scale, DKG complexity is not justified. Returning nodes discover the current snapshot head, verify the chain of snapshot signatures back to their last-known snapshot, pull the corpus delta by Merkle-tree diffing against the new root, and replay audit-log entries from their last-known audit root.

### E.2 Gossip, broadcast, or pull

**Gossip** (Demers et al., *Epidemic Algorithms for Replicated Database Maintenance*, PODC 1987) converges in O(log n) rounds with low per-round traffic; push-pull is the most robust variant and is what Dynamo, Cassandra, and Serf use at 10³–10⁶ nodes. **Structured broadcast** from the ingress to all peers is simple and predictable but halts on ingress failure. **Pull-based sync**, modelled on `git-upload-pack` and **Syncthing’s Block Exchange Protocol v1**, has each peer periodically ask others “send me your index since my last-known index_id” and transfers only deltas.

For 5–20 nodes, gossip’s O(log n) advantage is academic — log₂(20) ≈ 4.3 versus n−1 = 19 for direct broadcast. Gossip’s real value is robustness under heavy churn, which N.A.P. does not have. The recommended combination is **ingress-initiated structured broadcast for new entries** (low latency, simple) plus **pull-based periodic reconciliation** modelled on Syncthing BEP (each node asks its peers hourly for their index since last-known id). Nightly **anti-entropy** over the corpus Merkle root acts as the safety net: two nodes compare roots, if different drill down into the tree to identify divergent subtrees, and transfer only missing leaves.

### E.3 Cold-node sync

The cold node is powered on briefly — monthly — and must absorb a month of updates while accepting only a new snapshot that chains back to its last-known one via unbroken witness-quorum signatures. On wake the cold node advertises its last-known sequence number; a storage peer returns the header chain from that sequence to the current head (typically 4–5 weekly snapshots; headers a few kilobytes each); the cold node verifies prev-hash continuity and signatures; then it pulls the content delta, validates each entry against the corpus root in the latest snapshot, and inspects any anchor-era boundaries (witness key rotations, external anchors) for validity against the chain of signed rotation events. The cold node trusts only the genesis witness set as a root of trust; everything after genesis is verified by chain.

### E.4 Bandwidth budget

Typical NL residential uplink in 2026 delivers 20–500 Mbps; even a conservative 50 Mbps gives roughly 6.25 MB/s sustained. Latency NL↔PL is 20–30 ms, irrelevant for throughput. Corpus growth is about **10 MB/day typical, 100 MB/day heavy, 3.5 GB/year typical, 20–50 GB over five years including snapshots and audit history**. Daily incremental sync pushes about 10 MB corpus plus ~200 KB metadata; monthly cold-node sync is about 306 MB (30 × 10 MB corpus + 5 MB chain metadata + 1 MB audit delta), transferring in under a minute at 50 Mbps; full resync of a 50 GB five-year corpus at 50 Mbps takes ~2.2 hours and is acceptable for drills or new-node bootstrap. Gossip-style state-hash exchange across 20 nodes at one round per hour is under 1 MB per day aggregate. **Bandwidth is never the binding constraint**; protocol design should optimise for simplicity, verifiability, and long-horizon auditability.

### E.5 Conflict resolution

Two ingress nodes independently accepting entries with the same ID is almost always a misconfiguration for a single-operator system, not a genuine feature request. The protocol therefore has two layers of defence. **Enforce single-ingress-at-a-time via a role lock**: the witness quorum signs a short-lived (15-minute) ingress lease; only the lease-holder may admit new entries; renewal requires majority witness signature, preventing split-brain acceptance. **Deterministic tiebreaker as fallback** for the clock-skew overlap window: `(earlier Lamport timestamp, lexicographically smaller ingress node-id, lexicographically smaller content-hash)`; both entries are retained in the corpus with a canonicalness flag and the audit log records the conflict. The corpus is modelled as an append-only **OR-Set** CRDT (Shapiro, Preguiça, Baquero, Zawirski, *Conflict-free Replicated Data Types*, 2011/2018) at the data layer so reconciling two branches never loses data; only the canonicalness flag is subject to tiebreak.

-----

## Part F — Evolution and upgrade path

### F.1 Crypto-agility over 30 years

Baseline 2026 primitives are SHA-256 for content addressing, Ed25519 for node-identity and witness signatures, and secp256k1 only at anchor boundaries. Over a 30-year horizon:

- **SHA-256** remains usable. Grover’s algorithm halves effective security to 128 bits, which stays workable; NIST IR 8547 explicitly does not target symmetric and hash primitives for PQC migration.
- **Ed25519 and secp256k1** are broken by cryptographically-relevant quantum computers via Shor’s algorithm. NIST IR 8547 deprecates 112-bit classical public-key on an aggressive timeline with removal of quantum-vulnerable algorithms from standards targeted by 2035.

NIST finalised three post-quantum FIPS on 14 August 2024: **FIPS 203 ML-KEM** for key establishment (from CRYSTALS-Kyber), **FIPS 204 ML-DSA** for general-purpose signatures (from CRYSTALS-Dilithium), and **FIPS 205 SLH-DSA** for conservative hash-based signatures (from SPHINCS+). A fourth, FN-DSA from FALCON, is expected as FIPS 206. In March 2025 NIST selected **HQC** as a second, code-based KEM alongside ML-KEM. Stateful hash-based schemes LMS and XMSS are specified in NIST SP 800-208.

**N.A.P.’s strategy.** Content addressing uses **IPFS-style multihash** with SHA-256 at bootstrap; add BLAKE3 and SHA3-256 as alternative algorithm tags for dual-referencing during future migration. Signatures adopt a **hybrid scheme during 2026–2035**: every witness-quorum signature is `Ed25519 || ML-DSA-65` concatenated, with verification requiring both. Around 2035, Ed25519 drops and ML-DSA stands alone. For long-term archival signatures that must remain verifiable to 2046, add an **SLH-DSA co-signature** whose security rests only on hash-function assumptions — the most conservative long-term option. Every corpus entry stores the full cryptographic envelope (signature bytes, signer public key, algorithm tag, signature time, witness-quorum membership at time of signing) so a 2046 verifier can re-execute verification even when the original algorithm is deprecated.

### F.2 Backward compatibility

A 2046 node must be able to verify a 2026 entry. Three layered strategies, all adopted:

**Signed Primitive Registry.** A separate append-only registry of `(algorithm-id, validity-window, deprecation-date, successor-algorithm)` tuples, each update signed by the then-current witness quorum and externally anchored. A 2046 verifier dispatches on algorithm tag: “This 2026 entry used Ed25519; the registry says Ed25519 was valid 2026–2035; the registry tuple is signed by the 2026 quorum whose keys chain back to genesis through signed rotations; therefore I treat the Ed25519 signature as historically valid.” This is exactly the IPFS multihash dispatch pattern, which explicitly acknowledges that MD4, MD5, and SHA-1 should no longer be used but must still be identifiable.

**Periodic Re-Attestation.** Every 5 years, the final snapshot of the period is co-signed with next-era primitives, producing a signature chain across generations. Individual entries do not need re-signing — re-signing millions of entries each cycle would be wasteful; entries inherit authentication from the snapshot-root Merkle proof. In 2046 a verifier trusting only then-current primitives walks the signature chain backward: 2046-era signature over 2041 snapshot → 2041 over 2036 → … → 2026 genesis.

**Anchor-Chain Proofs.** If Bitcoin survives to 2046 — a reasonable central-case assumption — and even if secp256k1 itself is broken by then, Bitcoin’s block timestamps up to the break point remain trusted history, so a 2046 verifier can confirm that the 2026 corpus root was committed on or before a specific Bitcoin block height independent of N.A.P.’s internal signatures. This is the last-resort authenticator.

### F.3 Hardware churn

**New physical machine equals new identity keypair.** Identity keys never leave their originating machine; the new machine generates a fresh keypair in hardware-backed storage (TPM, secure enclave, YubiKey-class device where feasible); the old key is retired, not exported. Copying a key across machines fuzzes the forensic trail and invites theft during transfer.

**Rotation ceremony.** The new machine generates its keypair; the operator issues a signed peer-registry update `{add: new_pubkey, role: X, effective: T+24h}` requiring m-of-n witness-quorum signatures; the update propagates; existing nodes accept the new key as authoritative for role X from T+24h; the old machine is demoted to cold standby for 30 days of observation, then wiped with its key marked revoked in the registry. **Historical signatures by the old key remain valid** because the registry records which key was authoritative for which role in which time window. Expected lifetimes: Raspberry Pi 5–7 years, laptop 7–10, desktop/NAS 8–12, cold-offline HDD powered-off 5–10, LTO tape 15–30. Over 30 years each slot turns over 4–6 times; the archive must tolerate 50–100 total identity-key rotations across its lifetime.

**Re-signing versus chaining.** Chain-of-custody is strongly preferred: when an old key retires the witness quorum signs a handover record `{old_pubkey → new_pubkey, role X, effective T}`, and a 2046 verifier examining a 2028 signature by the old key verifies with the old key and confirms it was in the active registry at 2028 via the signed peer-registry chain. This is structurally identical to CA cross-signing in the Web PKI and is O(1) verification overhead rather than O(corpus size) re-signing work.

### F.4 Migration rehearsals

A disaster-recovery plan never exercised is a belief, not a plan. N.A.P. runs scheduled **node-nuke drills**: **semi-annual for the first two years, annual thereafter**, never skipping two consecutive years. Selection rules: never nuke an ingress (halts writes), never nuke the only anchor (interrupts timestamping), never nuke cold (defeats its purpose as survival fallback); rotate the drill target across storage, witness, audit, and edge; drill the Poland node at least every three years because cross-border rebuild tests the WAN path and regulatory assumptions.

The procedure is: T−7 days schedule the drill and take an extra off-site snapshot; T+0 wipe the target (LUKS keyslot destruction or SSD secure-erase, identity key destroyed, OS reinstalled from known-good image); T+30 min generate new identity keypair, register as bootstrap candidate; T+1 h witness quorum signs peer-registry update with effective time T+2h; T+2 h new node pulls the latest signed snapshot CUP-style, verifies signatures, pulls corpus delta via BEP-style index exchange from 2–3 peers in parallel; T+2–4 h corpus reconciliation, new node’s computed Merkle root must match the snapshot’s declared root, audit node independently verifies; T+24 h success criterion — state matches, audit log reconciles, bandwidth and time are logged; T+24 h to T+7 days observation period. **Every 2 years, a drill simulates a concurrent failure**: at T+2h while the new node is pulling corpus, the operator powers down a second non-critical node. This tests whether the remaining witness quorum holds, whether pull resumes from alternate peers, and whether rebuild still completes. Every drill produces a signed report entered into the archive’s own audit log — 30 years of maintenance history that becomes part of the archive’s provenance.

### F.5 Protocol version negotiation

Each node advertises supported protocol version range `[v_min, v_max]` plus a feature-flags bitmap on first handshake, following Syncthing BEP’s Cluster Config pattern. Two peers negotiate `v = min(v_max₁, v_max₂)`; if `v < max(v_min₁, v_min₂)` the connection is rejected with a clear error. Breaking changes follow a five-phase rollout: **Propose** (signed proposal in audit log with rationale and target dates, referencing external standards where relevant), **Test** (deployment to a single non-critical node, usually edge, both code paths running in parallel), **Vote** (witness quorum signs adoption decision), **Adopt** (all nodes upgrade within 90 days, `v_min` held at old version for interop), **Deprecate** (after 180-day observation, second signed decision bumps `v_min`, unupgraded nodes refused). An emergency path compresses phases 2–5 to 30 days if a primitive is catastrophically broken, with the audit log recording the emergency invocation and justification.

-----

## Part G — Synthesis and recommendations

### G.1 Initial N.A.P. network for the operator

The minimum-viable deployment assigns roles to the four known locations as follows.

**Operator home (Arnhem preferred; Rotterdam only with ≥ 2nd-storey placement).** x86 laptop or mini-PC with discrete TPM 2.0 and UEFI Secure Boot, ≥ 16 GB RAM, ≥ 2 TB encrypted SSD, GPU for eventual training runs. **Roles**: ingress, primary storage, anchor (BTC via OpenTimestamps), and the offline CA signing key (used with the machine air-gapped briefly for each rotation). Tailnet Lock signing node; holds the YubiKey and the Shamir primary share. UPS mandatory.

**Parents NL.** Raspberry Pi 4 8 GB with LetsTrust TPM 2.0 module, 2 TB external SSD, LUKS FDE, Tailscale-only ingress. **Roles**: second storage node (warm replica, 7-day delayed pull-sync from primary), witness₁, directory/bootstrap. Operator holds all credentials; parents hold none; Hosting Memorandum in place. UPS. Outbound Tailscale only; no inbound ports.

**Sister NL.** Raspberry Pi 4 4 GB with LetsTrust TPM, 32 GB internal storage only. **Role**: witness₂ (no corpus data, only signed STHs and log entries). Smallest footprint, minimal hosting burden, out-of-sight placement. Tailscale-only outbound; no UPS required. Hosting Memorandum.

**Brother PL.** x86 mini-PC with discrete TPM 2.0, 4 TB encrypted HDD, LUKS FDE with operator-only passphrase, network interface disabled by default, Tailscale activated only during scheduled sync windows. **Roles**: cold archive (offline between quarterly syncs), audit (during online windows performs PoR challenges against NL storage). Shamir secondary share with the brother in a sealed envelope, unsealed only with operator instruction or on operator’s legal incapacitation. UPS during online windows; fire-rated cabinet. Quarterly in-person visit or encrypted-drive courier update.

**Supporting infrastructure.** Hetzner CAX11 VPS at ~€4/month running self-hosted DERP (for Tailscale and Headscale modes) and pure-WireGuard relay (for fallback mode). Single `nap-infra/` git repository with Ansible roles for all three transport backends, HuJSON ACL, IPv6 ULA address mapping, and inventory. Tailnet Lock enabled from day one; disablement secret on paper in operator’s possession. SSO expiry disabled on the three headless nodes (parents, sister, brother). Protocol primitives: SHA-256 multihash, Ed25519 + ML-DSA-65 hybrid signatures on all witness-quorum statements, OpenTimestamps for monthly anchoring, RFC 6962 Merkle structure with MMR for the audit log.

**What this initial topology delivers.** Four sites across two EU jurisdictions; flood-decorrelated if Arnhem is chosen, partially so if Rotterdam; 2-of-3 witness quorum (operator + parents + sister); audit on an out-of-band site; a cold node that is legally and physically firebreaked; an anchor wallet at the primary; infrastructure-as-code that can migrate to Headscale or pure WireGuard in hours. The operator can implement this topology from this document alone.

### G.2 Growth path

**At 5 nodes** (add one). The natural addition is a second NL storage node (e.g., a friend’s apartment or a colocation cage), configured as RS(3,2) parity against the primary and parents. This increases the storage quorum from ad-hoc replication to a formal erasure code, and adds a second audit candidate to rotate with the Poland node.

**At 10 nodes.** Split anchor into BTC + ETH; promote the witness cluster to 3 (NL, NL, PL); add a dedicated notary node (time-stamping between anchor windows, colocated with a witness); add a second cold node in NL (fire-rated cabinet at a location distinct from the primary and parents); add a LoRa edge node (Track 4) at the primary site. Storage replicas settle at 4 with RS(4,2).

**At 20 nodes.** Mature topology per Part B.4: 2 ingress with witness-quorum lease, 8 storage RS(8,3) split NL/PL, 5 witness, 2 anchor (BTC + ETH), 3 audit rotating, 2 cold (NL + PL), 2 edge, 1 directory, 1 notary, 1 diversity replica running a different OS and filesystem family. At this scale BFT math becomes meaningful; adopt the weighted-threshold BLS aggregation scheme for the two critical global statements (authoritative STH, anchor root) while keeping the lightweight asymmetric paths for everything else.

### G.3 Open questions for the synthesis phase

Several questions require decisions that depend on later tracks or on operator preference and are deliberately left open here.

**The operator’s successor model** (Track 5/6) determines how Shamir shares are distributed, who holds the operator’s second YubiKey, and under what legal instruments the inheritance of the archive is effected. The network topology in this document is compatible with multiple successor models (dead-man-switch, lawyer-held envelope, designated trustee) but the exact share distribution waits on that decision.

**The corpus data model** (Track 5) determines canonicalisation rules for entries, the schema version semantics, and the specific form of the content hash (whether voice is hashed pre- or post-normalisation, whether photo EXIF is included, whether derived artefacts are in-corpus or out-of-corpus). The Merkle structure in Part C is agnostic to this choice but the ingress canonicalisation rules in Part B.2 need Track 5 specifics.

**Track 4’s LoRa edge protocol** determines the on-air format for the signed beacons that edge nodes propagate. This document assumes a sub-200-byte signed beacon format compatible with SX1276/1262 link budgets but leaves the exact serialisation to Track 4.

**The Tailscale-versus-Headscale commitment timeline.** The hybrid recommendation in Part A.5 keeps both options open, but at some point (perhaps when the archive reaches sufficient sensitivity or when Tailscale’s commercial trajectory becomes clearer) the operator will choose a definitive backend. The document is neutral on when that commitment is made; it should be a deliberate, witnessed, audit-logged decision.

**The diversity-replica question at N = 20.** Running a genuinely different implementation stack (ZFS on FreeBSD versus btrfs on Linux, or Nix-based reproducible builds versus traditional packaging) is expensive in operator attention. The benefit — protection against correlated software failure — is real but hard to quantify. Deferring the diversity replica to N = 20 is a deliberate trade; the operator may decide on operational evidence to bring it in earlier.

**Post-quantum migration timing.** The hybrid Ed25519 + ML-DSA signature scheme is the 2026 baseline; the decision point for dropping the classical half depends on NIST’s deprecation timeline, the emergence of cryptographically-relevant quantum computers, and operator risk tolerance. The document recommends ~2035 as the central-case migration year and SLH-DSA co-signatures as the conservative long-term choice; both are revisable on new information at any annual review.

The design principle that governs all of these open questions is the one the operator stated: *these are not peers; they are dedicated entities with exact functions that other parts see and understand.* Every future elaboration of N.A.P. should preserve that legibility. A node that does not know its role is a node that cannot be audited, cannot be rotated, cannot be recovered, and cannot survive the 30 years this archive is meant to live.
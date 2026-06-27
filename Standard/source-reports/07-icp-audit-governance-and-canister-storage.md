# N.A.P. ICP Technical Reference — Part 3 of 4

## Sections D–E: Audit-Only Governance and Canister Storage

This part covers how to strip the NNS of its economic skin and reuse its skeleton as an audit ledger for a single-operator sovereign network, and how far canister technology can be pushed as a corpus storage primitive before hybridization with a filesystem becomes mandatory. The operator should treat everything below as load-bearing for a 30+ year deployment.

-----

## D. NNS stripped to audit-only governance

The NNS is marketed as a DAO. Structurally it is a **state machine with authenticated proposers, typed proposal payloads, weighted voting, followee delegation, and autonomous execution against a controlled canister set**. For a single-operator archive, everything token-related is ballast. What remains — the proposal type system, the neuron identity model, the root/lifeline escape topology, and the registry-driven replica upgrade pipeline — is exactly the audit primitive N.A.P. needs.

### D.1 Topic taxonomy and what survives a de-economization

NNS proposals are partitioned into `Topic` variants (`rs/nns/governance/proto/ic_nns_governance/pb/v1/governance.proto`) with typed payloads dispatched through the `NnsFunction` enum to target canisters via the root canister. The 2024 reorganization split management into four distinct topics (`ProtocolCanisterManagement`, `ServiceNervousSystemManagement`, `NetworkCanisterManagement`, `ApiBoundaryNodeManagement`) precisely to make role-scoped followee delegation tractable   — which happens to be what N.A.P. needs for role-weighted voting. 

The current full topic set with N.A.P. disposition:

|Topic                           |Purpose                                                                                                                                   |N.A.P.                                                         |
|--------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
|`Governance`                    |Motion proposals, SetDefaultFollowees, KnownNeuron, UninstallCode                                                                         |**Keep** — motion = audit record, KnownNeuron = role identity  |
|`NeuronManagement`              |Per-neuron manage_neuron proposals (hot keys, disbursement)                                                                               |**Keep structure, strip disbursement**                         |
|`SubnetManagement`              |Create/update subnets, change membership, reshare chain keys                                                                              |**Keep** — core operational primitive                          |
|`NetworkCanisterManagement`     |NNS-controlled canisters not covered elsewhere (`BitcoinSetConfig` etc.)                                                                  |Keep selectively                                               |
|`ProtocolCanisterManagement`    |Install/upgrade the NNS canisters themselves (`InstallCode`, `UpdateCanisterSettings`, `StopOrStartCanister`, `HardResetNnsRootToVersion`)|**Keep** — how operator rolls forward own code                 |
|`ServiceNervousSystemManagement`|Upgrade SNS canisters on behalf of tenant DAOs                                                                                            |**Drop** — not multi-tenant                                    |
|`NodeAdmin`                     |OS/VM/replica configuration on node machines                                                                                              |**Keep** — node-role config changes                            |
|`ParticipantManagement`         |Onboard node providers, data centers                                                                                                      |**Keep, repurpose** — registers N.A.P. node identities         |
|`IcOsVersionElection`           |Bless/revoke GuestOS & HostOS replica versions                                                                                            |**Keep** — 30-year upgrade hygiene lives here                  |
|`IcOsVersionDeployment`         |Assign an elected version to specific nodes/subnets                                                                                       |**Keep**                                                       |
|`ApiBoundaryNodeManagement`     |Add/remove API boundary nodes, assign versions                                                                                            |Keep if N.A.P. exposes any external API surface; otherwise drop|
|`SubnetRental`                  |Lease a subnet to a tenant                                                                                                                |**Drop** — no tenants                                          |
|`NodeProviderRewards`           |Monthly ICP minting for node providers                                                                                                    |**Drop** — no economics                                        |
|`NetworkEconomics`              |Reject cost, neuron minimum stake, maturity modulation, reward rate                                                                       |**Drop entire topic**                                          |
|`Kyc`                           |Genesis KYC records                                                                                                                       |**Drop** — artifact of token launch                            |
|`ExchangeRate`                  |ICP/XDR rate from CMC oracle for cycles pricing                                                                                           |**Drop** — irrelevant without paid cycles                      |
|`SnsAndCommunityFund`           |SNS swap, community fund                                                                                                                  |**Drop**                                                       |

The survivors collapse into three functional clusters: **node and subnet operation** (SubnetManagement, NodeAdmin, IcOsVersion*, ParticipantManagement, ApiBoundaryNodeManagement), **canister fleet lifecycle** (ProtocolCanisterManagement, NetworkCanisterManagement), and **record-keeping** (Governance motions, KnownNeuron). These are the only topics that produce state changes N.A.P. actually needs to audit. Everything else references a token economy or a multi-tenant product surface that the operator is removing by construction.

`NnsFunction` — the enum carried inside `ExecuteNnsFunction` payloads  — has ~50 variants mapping to registry mutations (`AddNodeOperator`, `AddOrRemoveDataCenters`, `CreateSubnet`, `RemoveNodesFromSubnet`, `ReviseElectedGuestOsVersions`, `DeployGuestOsToAllSubnetNodes`, `UpdateApiBoundaryNodesVersion`, `BitcoinSetConfig`, `SubnetRentalRequest`, etc.).  For a fork, the minimum viable set is roughly ten: create/destroy/reconfigure subnet, add/remove node from subnet, elect/deploy GuestOS and HostOS versions, add/remove node operator, plus `InstallCode` and `UpdateCanisterSettings` against the N.A.P. canister fleet.

### D.2 Neurons without tokens

A `Neuron` in `rs/nns/governance/src/neuron/` is a record, not fundamentally a token holder.  The fields that persist across all neuron implementations: `id`, `controller` (principal that can manage it), `hot_keys` (additional principals with restricted authority — typically allowed to vote but not to disburse),  `followees` keyed by `Topic`, `recent_ballots`, `created_timestamp_seconds`, `voting_power_refreshed_timestamp_seconds`, and `cached_neuron_stake_e8s`. The token-coupled fields are `cached_neuron_stake_e8s`, `maturity_e8s_equivalent`, `staked_maturity_e8s_equivalent`, `dissolve_state`, `aging_since_timestamp_seconds`, `spawn_at_timestamp_seconds`, and the `neuron_fund_joined_timestamp_seconds` / `kyc_verified` / `not_for_profit` flags.

The voting power formula, per the public documentation and mirrored in `Neuron::voting_power()`, is:

```
voting_power = (staked_icp_e8s + staked_maturity_e8s)
             × dissolve_delay_bonus        // 1.0 at 6mo → 2.0 at 8y, linear
             × age_bonus                   // 1.0 at 0 → 1.25 at 4y, linear
             × voting_power_adjustment     // 1.0 fresh → 0 after 7mo inactivity
```

For N.A.P., every multiplicative factor above is unwanted.  The stake gating is the wrong primitive (nobody owns tokens), the dissolve delay is meaningless (nothing is locked), age bonus rewards inertia rather than correctness, and voting_power_adjustment is a sybil-resistance mechanic for an open DAO. Replace the whole expression with a single lookup: `voting_power = role_weight_for_topic(neuron.role, proposal.topic)`. The `cached_neuron_stake_e8s` field is the natural carrier — rename semantically to `role_weight_bp` (basis points) and initialize from the operator-maintained node registry. Keep everything else in the struct unchanged; followees, hot keys, recent ballots, and controller all transfer directly to N.A.P. semantics without modification.

Methods that survive the strip: `manage_neuron` (Configure, Follow, RegisterVote, MakeProposal, AddHotKey, RemoveHotKey), `cast_vote`, the followee cascade in `cast_vote_and_cascade_follow`, proposal authoring in `make_proposal`, and the ballot persistence machinery. Methods that go: `DisburseToNeuron`, `DisburseMaturity`, `Spawn`, `StakeMaturity`, `ClaimOrRefresh`, `MergeMaturity` (already deprecated), `Merge`, `Split`, and the entire reward distribution loop (`distribute_rewards`, `settle_neurons_fund_participation`). The periodic tasks that run `spawn_neurons`, `compute_cached_metrics`, and `unstake_maturity_of_dissolved_neurons` can be deleted outright.

**SNS as the better fork base.** The operator should fork `rs/sns/governance` rather than `rs/nns/governance`. SNS governance is already a stripped-down NNS designed for a single DAO per dapp: the `NervousSystemParameters` struct makes every economic constant configurable (rather than baked into `NetworkEconomics`), there is no Neurons’ Fund coupling, no SNS-W/SNS swap entanglement in the governance canister itself (those live in separate canisters), and the proposal type system is open via `GenericNervousSystemFunction` — custom proposal types with operator-defined validation and execution targets. Critically, SNS already supports voting with stake that is not ICP (any ICRC-1 token), which means the “stake” field is already semantically decoupled from the NNS ledger. Setting all stakes to constants and disabling the swap gives a governance canister that votes on typed proposals with role-weighted neurons and executes against a controlled canister set — exactly the N.A.P. audit model. The cost is losing direct access to registry mutation payloads (which are NNS-specific), but those payloads are small and can be re-introduced as `GenericNervousSystemFunction` entries pointing at an N.A.P.-owned registry canister.

### D.3 Role-weighted voting over asymmetric nodes

N.A.P. node roles — ingress, storage, witness, anchor, audit — have asymmetric authority over different proposal classes. A storage-role rotation should not be decided by audit nodes that never touch the blob layer; a BTC anchoring interval change should not be decided by ingress nodes. The NNS topic system and followee graph already express this exactly.

The design, grounded in primitives that already exist:

1. **One neuron per (node, role) pair**, controller principal = the node’s identity, hot keys = the node’s operational signing keys. For 5–20 nodes with up to 5 roles each, this is at most 100 neurons — trivial storage.
1. **Per-topic weighting**. In the forked governance canister, `voting_power(neuron, topic) = neuron.role_weights[topic]` rather than a scalar stake. Storage-topic proposals give storage-role neurons weight 100, witnesses weight 10 (tiebreaker), others weight 0. This is a 5-line edit to `Neuron::voting_power()` and the ballot tallying in `cast_vote_and_cascade_follow`.
1. **Role-coordinator followees**. Create one `KnownNeuron` per (role, topic) pair — “storage-coordinator for SubnetManagement” — and have every node’s role-neuron follow that coordinator for its topic. The existing `Followees` map (`HashMap<i32, Followees>` keyed by topic number) already supports this without modification;  this is what DFINITY introduced the 2024 topic reorganization for.
1. **Quorum rules per topic**. NNS uses an immediate-accept threshold (majority of registered voting power) and a standard-accept threshold with Wait-for-Quiet. For N.A.P., replace with “unanimous among participating role neurons, ≥2/3 of role neurons must participate” for safety-critical topics; keep the Wait-for-Quiet machinery unchanged for less critical motions — it is battle-tested dynamic extension under controversy.
1. **Escape hatch for role capture**. A `Governance`-topic motion can override any role-restricted topic’s outcome, with the escape authorized by a supermajority of all role neurons (not just the narrow role). This preserves the audit property: any single role can be challenged by the rest of the federation.

The change surface is small: modify `Neuron::voting_power()`, add a role field to the neuron struct (put it in a protobuf extension field so old state deserializes), and change the ballot tallying pass. Everything else — proposal submission, voting UI, followee cascade, execution — is reused as-is.

### D.4 Proposal execution and the root/lifeline escape

NNS canister upgrade topology is a three-tier inversion of control: **`lifeline` → `root` → everything else**. Governance decisions never directly call `install_code`; they route through root, which holds controller-ship of the NNS canister set, and root is itself controlled by lifeline — a minimal canister whose sole purpose is to be the break-glass upgrader of root in case root becomes wedged. This pattern is in `rs/nns/handlers/root` and `rs/nns/handlers/lifeline`.

Root’s responsibilities, relevant to N.A.P.:

- Holds `controllers` on every NNS canister  (ledger, governance, registry, cycles-minting, SNS-W, lifeline-root relationship aside). 
- Receives `ChangeCanisterRequest` messages from governance after a `ProtocolCanisterManagement` proposal executes and performs the stop/upgrade/start dance against the target.
- Contains `HardResetNnsRootToVersion` as the last-resort recovery action  if root’s own pre_upgrade traps: governance proposes a hard reset, lifeline performs the reinstall.

For N.A.P. the operator should keep this exact three-tier structure because it is the only topology that survives a catastrophic governance-canister bug over 30 years. The governance canister will at some point hit a pre-upgrade trap, a state format regression, or a deserialization failure. Without lifeline, recovery requires subnet-level intervention (i.e., a replica-level hack on the operator’s own nodes, which defeats the audit trail). With lifeline, recovery is still a signed, proposal-style transaction — just one issued against a different controller.

**Replica upgrade flow** (still current as of 2026):

1. `IcOsVersionElection` proposal (typed `ReviseElectedGuestOsVersions` or `ReviseElectedHostOsVersions`) — introduces a new blessed version hash to the registry,  identified by `replica_version_id`.  GuestOS (the replica VM) and HostOS (the bare-metal OS) are independently elected since the HostOS/GuestOS split.
1. `IcOsVersionDeployment` proposal (typed `DeployGuestOsToAllSubnetNodes` / `DeployHostOsToSomeNodes`) — assigns an elected version to a target subnet or node set via a registry mutation. 
1. The orchestrator process on each node polls the registry, detects the version delta, downloads the new binary (hash-verified against the registry record), swaps it in, and restarts the replica on its subnet’s next checkpoint boundary.

For N.A.P., this is **the mechanism that keeps the archive running for 30 years without bit-rot of the runtime**. When rust or wasmtime or the replica’s HTTP outcall stack acquires a CVE in 2037, the operator doesn’t edit files on 20 nodes — they issue an IcOsVersionElection proposal, watch it execute, and every node pulls the patched binary on its own. The same mechanism upgrades the N.A.P. application canisters without rebuilding the corpus (see E.7).

### D.5 Governance as a living record

Every NNS proposal, vote, and outcome is permanent state in the governance canister,  preserved across upgrades via stable memory (governance uses the split-storage pattern: active neurons + recent proposals in heap for query speed, historical data migrated to stable memory, with `ic-stable-structures`-backed `NeuronStore` and a `StableBTreeMap<ProposalId, ProposalData>` for closed proposals — this migration was completed in 2023–2024 to escape pre-upgrade serialization limits). The `ProposalInfo` record carries proposer, topic, payload, votes cast (per neuron, with timestamp), final tally, decision, execution status,  and failure reason if any.

For N.A.P., every audit decision becomes a proposal: *“node X produced corpus-segment hash Y at time T; witnesses A, B, C attested; tally was unanimous; anchor tx anchored at BTC block height H”*. This is not a metaphor — it is literally a `MakeProposal` call into the forked governance canister, followed by `RegisterVote` from each witness, followed by execution that writes a record into a downstream audit canister. **The governance canister becomes the single append-only ledger of every state-affecting decision in the archive**, with the full NNS primitive set (hash-chained proposal IDs, immutable ballots, signed controller actions, stable-memory durability) reused unchanged.

**Volume.** The live NNS has surpassed 137,000 adopted proposals as of mid-2025 (dashboard.internetcomputer.org, proposal IDs observed in July 2025 forum posts exceeding 137,499).   This is entirely manageable: typical `ProposalData` is on the order of a few kilobytes (payload-dominated — an IcOsVersion deployment is small; a `ReviseElectedGuestOsVersions` carrying a release-package URL and hash is slightly larger). 100,000 proposals at 5 KiB each is ~500 MiB, well under the 500 GiB per-canister stable memory  ceiling. For N.A.P., a realistic load is ~1 audit proposal per corpus ingestion event plus ~1 per anchor cycle plus operational motions — at, say, 10,000 corpus entries per year and an hourly anchor, the annual proposal volume is ~20k, which is an order of magnitude below current NNS rate. **At this rate the governance canister will not hit stable-memory pressure in 30 years.**

**Pruning is unnecessary and should be avoided.** The NNS has garbage-collection paths for transient state — `settle_neurons_fund_participation`, closed-proposal migration from heap to stable memory, maturity reward reconciliation — but closed `ProposalData` is never deleted. For an audit ledger this is exactly the right default: the audit record is the value, and pruning it destroys what the system exists to prove. The operator should disable any migration step that discards historical proposals. If cost ever becomes a concern (it won’t on a self-operated subnet where storage is effectively free — see E.1 and E.6), the mitigation is to offload proposals older than N years to a sibling archive canister that exposes a read-only Candid interface, keyed by proposal ID, preserving the hash chain. Do not compress in place; do not alter the governance canister’s internal schema for storage savings — that is the kind of optimization that breaks auditability decades later.

-----

## E. Canister technology for corpus storage

### E.1 State model: what the canister actually holds

A canister’s state is partitioned into **Wasm heap memory** (ephemeral across upgrades unless serialized in `pre_upgrade`) and **stable memory** (a separate byte-addressable region that survives upgrades).  As of early 2026 the authoritative limits (per internetcomputer.org/docs/building-apps/canister-management/resource-limits, last revised March 2026):

|Resource                       |Limit                                          |
|-------------------------------|-----------------------------------------------|
|Wasm heap per canister (Wasm32)|4 GiB                                          |
|Wasm heap per canister (Wasm64)|4 GiB enforced (roadmap to 6/8 GiB then higher)|
|Stable memory per canister     |500 GiB                                        |
|Subnet total memory capacity   |2 TiB                                          |
|Max ingress payload            |2 MiB                                          |
|Max XNet inter-canister request|2 MiB                                          |
|Replicated (update) response   |2 MiB                                          |
|Non-replicated (query) response|3 MiB                                          |
|Stable read/write per message  |2 GiB each                                     |

**Wasm64 status.** Wasm64 landed on mainnet end of 2024  and is generally available for canister developers, but the effective heap ceiling remained 4 GiB through 2025  — the addressing change is live, the memory ceiling lift is still being rolled out.   The Wasm 3.0 specification (W3C, September 2025) formally completes 64-bit memory/table addressing, which is the upstream dependency. Practical guidance for a 30-year horizon: **don’t plan around Wasm64 heap growth; plan around stable memory**.  Heap is a working buffer; anything the archive promises to retain lives in stable memory, period.

**Per-subnet memory is a hard ceiling, not a soft one.** The 2 TiB subnet  cap is enforced by the execution environment; you cannot exceed it by raising a config knob. However, it is not registered in the NNS registry — it is a constant compiled into `SubnetConfig`/`SchedulerConfig` in the replica binary (`rs/config` and `rs/execution_environment`). On a private N.A.P. subnet running a forked replica, the operator *can* raise this constant in source and deploy via their own IcOsVersionElection proposal. This is a legitimate lever for the sovereign-network case, but it comes with two caveats: (1) the 500 GiB per-canister cap is enforced separately in the execution layer and has its own constants; (2) Wasm engine memory management, page tables, and checkpoint file layout were all sized against the stock constants — raising them without recompiling/retesting the sandbox layer invites obscure correctness bugs. The ICP codebase has not, to this author’s knowledge, been rigorously tested at >2 TiB per subnet. **Recommendation: stay within stock limits and shard across canisters (and, if needed, across subnets) rather than patch constants.**

The **reserved-cycles mechanic** matters here: when subnet usage exceeds 750 GiB, every newly allocated byte prepays up to 10 years of storage linearly scaling as the subnet fills toward 2 TiB.  On a private subnet where cycles are notional, this is a non-event; in a public-subnet hosted scenario it’s significant.

**`ic-stable-structures`** (github.com/dfinity/stable-structures) is the only correct way to use stable memory.  It provides `BTreeMap`,  `BTreeSet`, `Vec`, `Cell`, `Log`, and `MinHeap`  over a `Memory` trait  (backed by `Ic0StableMemory` in canisters, a byte-array in tests).  The `MemoryManager` interleaves up to **255 virtual memories** over a single  contiguous stable memory,  with default bucket size of 128 pages  (8 MiB).   Each  stable structure owns exactly one virtual memory — they cannot share.   The memory manager reserves the first page for its own allocation table. 

For N.A.P., the memory-manager layout is load-bearing: `MemoryId(0)` = corpus entry index (BTreeMap keyed by content hash), `MemoryId(1)` = metadata blobs (keyed by entry id), `MemoryId(2)` = anchor log (stable Log), `MemoryId(3)` = audit proposal references, `MemoryId(4..)` reserved for future schemas. Once assigned, never renumber — that is a one-way door; the on-disk layout depends on it.

### E.2 The canister as a stored document

For corpus queries within the canister’s footprint:

- **Query calls** (`#[query]`) are replicated by default (every replica recomputes); recent updates added non-replicated/certified query modes. Query latency is sub-second — typically 50–200 ms via boundary nodes. Single-entry retrieval from a stable `BTreeMap` is trivial; aggregation across the full map requires walking nodes and is bounded by the per-message instruction limit (on the order of 40 billion instructions with deterministic time slicing, ~5 billion per round without). On a 13-node subnet, query calls are currently free (no cycles charged).
- **Update calls** (`#[update]`) go through consensus. End-to-end latency is ~2 seconds (block time + notarization + finalization). Cost breakdown: 5M cycles base fee + 1M cycles per 10 executed instructions + inter-canister 260K base + 1K/byte; ingress messages 1.2M base + 2K/byte. Entry insertion into a stable BTreeMap is a few tens of kilocycles of work plus the ingress cost — roughly $0.0000015 per insertion at public-subnet rates.
- **Memory cost**: 127,000 cycles per GiB per second on a 13-node app subnet ≈ **4.0 T cycles ≈ $5.43 per GiB-year** at mid-2025 XDR rates. Fiduciary (34-node) subnets are ~2.6× more expensive (~$14.20/GiB-year). System subnets (NNS) charge zero storage. **On a single-operator private subnet the cycles balance is a bookkeeping fiction** — the operator pays electricity and hardware, not cycles — so storage cost is not a binding constraint in this deployment model.

**Snapshots** (`take_canister_snapshot`, `load_canister_snapshot`, `list_canister_snapshots`, `delete_canister_snapshot`) landed in management API and dfx 0.23 in 2024, stabilized through 2025. A snapshot captures the complete canister state: Wasm module, heap, stable memory, certified data, and Wasm chunk store. The canister must be stopped to take or load a snapshot. `download_canister_snapshot` and `upload_canister_snapshot` shipped in 2025 as part of the subnet-migration workflow (Feb 2025 weekly update, DFINITY roadmap “Compute Platform”): a snapshot can be exported to an opaque binary blob, re-imported into a different canister (including a different subnet), and loaded. Only controllers can download, and the downloaded blob is **unencrypted plaintext** — the on-chain encryption (AMD SEV on eligible subnets) is stripped at export. For N.A.P. this is the backup primitive: weekly full-canister snapshot, off-subnet cold storage of the blob, cross-verification that snapshot hash matches the canister state hash (`compute_state_hash`, exposed by the asset canister and similar tools).

A canister can hold up to **10 snapshots** by default (controller-configurable). Size is bounded by canister footprint, not by an additional cap. Taking a snapshot bills against reserved cycles (same mechanic as `memory.grow`).

### E.3 HTTPS outcalls

`http_request` on the management canister lets a canister issue outbound HTTPS and safely use the result in state transitions. Replicas each issue the request independently, feed the response through a canister-provided `transform` function (strips nondeterministic headers, server timestamps, request-ids), and consensus agrees on the post-transform bytes. **2/3 of replicas must produce identical post-transform responses** for the call to succeed.

Status and capability updates relevant to 2026 N.A.P. design:

- **IPv4 destinations are live**. A 2025 forum announcement confirmed IPv4 support rolled out via IC-managed proxy infrastructure (t/54580, “Announcing Two Major Upgrades for HTTPS Outcalls: IPv4 Support + Non-Replicated Calls”). Nodes themselves remain IPv6-only; IPv4 is reached via a proxy that cannot tamper (responses still go through replica-level consensus) but can block. For N.A.P. calling OpenTimestamps, Arweave gateways, Blockstream Esplora, or any service that is IPv4-only, this unblocks the architecture.
- **Non-replicated outcalls** landed in the same release. The canister requests the outcall on a single replica’s behalf; the response is not consensus-agreed. This is unsuitable for anything state-affecting but very useful for non-critical telemetry (e.g., asking a public status endpoint “is this mirror up?”).
- **Transform function is mandatory in practice** for any third-party service that sets `Date`, ETag, `X-Request-Id`, or similar per-response nondeterminism.
- **Cost**: ~49.14M cycles base per call + ~5,200 cycles/request byte + ~10,400 cycles/reserved-response byte on a 13-node subnet, scaling linearly by replication factor. At 2 MiB max response, a worst-case call is ~22B cycles ≈ $0.03.
- **Response size default 2 MiB**, configurable via `max_response_bytes`. Beyond that, chunk with ranged HTTP requests.
- **Rate limiting is the real operational concern**. Every replica issues the outcall, so an n-node subnet amplifies the apparent request rate by n against the target server. Servers rate-limiting per IP or per IPv6 /64 will see the subnet as a 13–34× amplifier and may throttle. For N.A.P. calling an upstream service repeatedly, either configure the upstream to allow-list the subnet’s IPv6 prefixes, run through a proxy the operator controls, or use non-replicated outcalls where appropriate.

For N.A.P., HTTPS outcalls enable: fetching block headers from a public Bitcoin explorer (cross-check of the subnet’s BTC adapter view), posting `SHA-256(corpus_merkle_root)` to OpenTimestamps calendar servers, querying sibling archival mirrors for availability heartbeat, and pulling HTTPS-served blobs from operator-chosen external storage (IPFS gateways, institutional archives) with in-canister content-hash verification.

### E.4 Bitcoin integration — the anchor primitive

ICP has a direct Bitcoin integration: a `bitcoin_adapter` process (running alongside the replica, networking-layer component) that connects to Bitcoin nodes as a peer, a `bitcoin` canister on the Bitcoin-activated subnet that holds the UTXO set, unstable (recent) block headers, and outgoing transactions in replicated state, and management-canister endpoints that canisters on any subnet can call (routed XNet to the Bitcoin-activated subnet).

**API surface** (management canister):

- `bitcoin_get_utxos(address)` — returns the UTXO set for a Bitcoin address. Cost depends on address size, UTXO set size, and Wasm instructions consumed by the Bitcoin canister; minimum cycles attached.
- `bitcoin_get_utxos_query` — non-replicated query variant, cheaper.
- `bitcoin_get_balance(address)` — shortcut for balance.
- `bitcoin_get_current_fee_percentiles()` — fee-rate quantiles for recent confirmed blocks, for transaction fee selection.
- `bitcoin_get_block_headers(start_height, end_height)` — for SPV-style proofs inside a canister.
- `bitcoin_send_transaction(raw_tx)` — submits a fully-signed raw tx to the adapter, which relays to the Bitcoin P2P network. Cost is independent of subnet size (flat).

**Signing path.** A canister does not have a private key. It calls `sign_with_ecdsa({message_hash, derivation_path, key_id: {curve: secp256k1, name: "key_1"}})` on the management canister. `key_1` is the production secp256k1 key; the shared secret lives on the **34-node fiduciary subnet** (`pzp6e`), never reconstructed. The signature comes back after ~2–7 seconds depending on subnet load and the signing queue. The cost is approximately **26.153 billion cycles per signature** (~$0.035) at current fiduciary-subnet pricing (the exact number has been the subject of forum threads proposing 50× reductions that have not been adopted as of late 2025). **Threshold Schnorr is GA** since 2024 for BIP-340 (Taproot) and Ed25519; the management canister exposes `sign_with_schnorr` and `schnorr_public_key` with the same subnet-routing model.

**Failure modes** the operator must plan for:

- Signing queue is capped per-subnet (~20 concurrent `sign_with_ecdsa` calls, seen in forum diagnostics); higher call rates return “Signature queue for key ecdsa:Secp256k1:key_1 is full”. Serialize N.A.P. anchoring; do not batch into parallel calls.
- The fiduciary subnet is a single point of failure for ECDSA signing. If it is compromised or offline, no canister anywhere can sign. Mitigation: tECDSA keys can be reshared to additional subnets via NNS proposals; DFINITY has done this historically for test keys. For a sovereign operator, provisioning an additional signing subnet is a governance proposal in the forked NNS.
- Bitcoin adapter can lag behind the public Bitcoin network; UTXO view may be stale by a few blocks during reorgs. Use `bitcoin_get_block_headers` to cross-check against externally-sourced headers (via HTTPS outcalls to a public explorer) before relying on recent state.
- BTC transaction fees are unpredictable. Budget on worst-case fee-percentile 95 for anchor transactions that must land.

**Anchoring design for N.A.P.** Every anchor cycle (suggested: daily, hourly if the operator prefers finer granularity):

1. Compute `merkle_root` over the corpus state at cycle boundary.
1. Build an OP_RETURN-carrying BTC transaction with `OP_RETURN <merkle_root>`.
1. Call `sign_with_ecdsa` to sign each input.
1. `bitcoin_send_transaction(raw_tx)`.
1. Write the txid into the anchor log (stable Log in the corpus canister) and into a governance motion for audit-trail purposes.
1. After ~6 confirmations (~1 hour), query `bitcoin_get_block_headers` to capture the inclusion proof and write it to the anchor log.

**OpenTimestamps as complementary, not alternative.** OpenTimestamps works via HTTPS outcalls to calendar servers (e.g., alice.btc.calendar.opentimestamps.org). It is effectively free (no tECDSA cost), produces a timestamp proof that ultimately lands on BTC through the calendar’s own aggregation, and is suitable for **high-frequency micro-anchoring** — every corpus ingestion event can be OTS-timestamped at zero cost. The tradeoff: OTS introduces a third-party calendar in the trust chain (the calendar operator could deny a timestamp, though they cannot forge one), and final BTC confirmation takes hours.

**Recommended pattern:** OTS-timestamp every corpus entry at write time (micro-anchor, high-frequency, third-party-dependent); native BTC-anchor the Merkle root of the whole corpus state periodically (macro-anchor, low-frequency, trustless). The union gives both fine-grained and coarse-grained provenance, with independent trust models.

### E.5 Ethereum integration — peripheral but useful

Native Ethereum integration is delivered by the **EVM RPC canister** (a DFINITY-maintained NNS-managed canister on the fiduciary subnet) plus `sign_with_ecdsa` for transaction signing. A canister calls the EVM RPC canister’s Candid interface, which fans out to multiple external Ethereum JSON-RPC providers (Alchemy, Ankr, BlockPI, Cloudflare, LlamaNodes, PublicNode, LavaNet) via HTTPS outcalls with multi-provider consensus — typically 3-of-N agreement — before returning a result. Methods include `eth_getBlockByNumber`, `eth_getTransactionReceipt`, `eth_getLogs`, `eth_call`, `eth_sendRawTransaction`, plus the fee-history helpers. Costs are HTTPS-outcall-dominated and visible in cycles.

For N.A.P., Ethereum is less useful than BTC as a timestamp anchor — Ethereum’s finality is still weaker than Bitcoin’s for multi-decade archival, and its cost surface is more volatile. The legitimate Ethereum use cases are **ENS name resolution** (anchoring a human-readable identifier to the archive’s canister principal), **contract-based attestations** (e.g., EAS schemas for third-party endorsements of corpus entries), and integration with Ethereum-native provenance ecosystems that the archive might want to publish into. For pure timestamping, stay on BTC.

### E.6 Large file handling — the hybrid boundary

Canisters are not designed for large blob storage. The binding constraints in ascending order of severity:

- **2 MiB ingress message cap** means any blob must be uploaded in ≤2 MiB chunks. The asset canister and dfx’s asset upload (`icx-asset sync`, `@dfinity/assets` JS AssetManager) handle chunking transparently for files up to arbitrary size, but each chunk is an ingress message with its own cost.
- **3 MiB query response cap** means any download >3 MiB requires the **streaming callback pattern** (see below).
- **500 GiB stable memory cap per canister** is not a limit you want to approach: ingestion time scales with chunk count; a 500 GiB canister is on the order of 250,000 ingress messages to populate.
- **Per-message stable memory read/write limit** of 2 GiB bounds how much of a blob a single query can return to the streaming machinery.
- **Cost**, even on public subnets, is non-trivial: ~$5.43/GiB-year on a 13-node app subnet, ~$14.20/GiB-year on fiduciary. An archive of 1 TiB of raw audio/video is $5,430/year minimum — non-prohibitive but an order of magnitude more expensive than filesystem-resident storage.

**Verdict for N.A.P.**: canister-resident storage is the right primitive for **metadata, hashes, cryptographic attestations, anchor records, audit ledger entries, and small (<1 MiB) text/document corpus entries**. It is the wrong primitive for **audio, video, images above ~10 MiB, dataset archives, and any blob the archive does not query frequently**.

**The hybrid pattern.** Split the corpus into two layers:

1. **Canister layer** — holds `(content_id, sha256, size, mime, ingestion_time, provenance_signature, anchor_tx_ref, storage_pointers[])` for every entry. This is the authoritative registry: if the canister says entry X has hash Y, that is the ground truth. This layer is ~1 KiB per entry; 10M entries fit comfortably in a single canister.
1. **Blob layer** — filesystem on operator hardware (ZFS with scrubs for bit-rot detection), optionally replicated to IPFS (for content-addressed redundancy) and/or Arweave (for third-party permanence). `storage_pointers[]` is a list of retrieval hints: local paths on N.A.P. nodes, IPFS CIDs, Arweave txids, HTTPS URLs on operator-run mirrors. Retrieval protocol: resolve pointer, fetch blob, verify `sha256(blob) == registry.sha256`, return to caller. A tampered blob layer cannot forge content — the canister-layer hash is the commitment.

**Streaming response pattern** for medium-sized blobs served through the canister (e.g., front-end-rendered documents up to a few hundred MiB): the canister exports `http_request(HttpRequest) -> HttpResponse` as a query, returning `HttpResponse` with `streaming_strategy = Callback { callback: http_request_streaming_callback, token: initial_token }`. The HTTP gateway (boundary node) follows the callback chain, each call returning up to 3 MiB plus the next token; terminal token is `null`. Reference implementation: `sdk/src/canisters/frontend/ic-certified-assets/src/lib.rs`, asset chunk size ~2 MiB. The asset canister also emits **v1 and v2 response certification** (`ic-response-verification`, `ic-asset-certification` crates); v2 is preferred and handles ranged requests for large assets with certified headers, but v1 is still emitted for compatibility with older boundary nodes and service workers. For N.A.P., canister-served blobs should use v2 certification by default — this gives the archive’s HTTP endpoints cryptographic integrity guarantees end-to-end.

**IPFS fetch-and-verify pattern.** A canister can HTTPS-outcall to an IPFS gateway (`https://cloudflare-ipfs.com/ipfs/<CID>`, `https://dweb.link/ipfs/<CID>`, `https://delegated-ipfs.dev/...`), receive the bytes (≤2 MiB default, extendable with `max_response_bytes`), and verify locally by re-hashing the bytes and comparing to the CID’s embedded digest (for CIDv1 raw codec, that is SHA-256 of the raw bytes — trivial). For larger blobs, loop with ranged HTTP requests and reassemble. **Caveat:** verifying arbitrary UnixFS DAGs in-canister (for directory-style CIDs) requires decoding the Merkle-DAG structure, and no shipped ICP library does this as of 2026. Stick to CIDv1 raw-codec blocks ≤2 MiB per outcall, chunk your own content if you need larger, and store the content-addressing map in the canister registry.

**No official “storage subnet”** exists as of 2026. Fiduciary subnets (34 nodes) and application subnets (13 nodes) have identical per-canister caps (500 GiB) and per-message caps (2 MiB); the fiduciary subnet costs more per byte and hosts tECDSA keys but is not a storage-optimized subnet. Community libraries like motoko-cdn, motoko-ICSP, Juno, and various “infinite storage” PoCs implement multi-canister sharding on top of standard subnets — useful patterns if N.A.P. corpus metadata outgrows a single canister, but none has become a battle-tested first-party standard.

### E.7 Canister upgrades over a 30-year horizon

This is the subsection most likely to determine whether N.A.P. is still running in 2056.

**The upgrade protocol.** `canister_install_code` has four modes: `install` (fresh), `reinstall` (wipe + install, destroys state), `upgrade` (preserves stable memory, re-runs hooks), and the recent `upgrade` variant with `skip_pre_upgrade` flag. The upgrade flow: controller sends `install_code(mode=upgrade)` → replica calls the **old** canister’s `pre_upgrade` → heap is discarded, stable memory preserved → new Wasm module installed → replica calls the **new** canister’s `post_upgrade`. Any trap in `pre_upgrade` leaves the canister in its old state (safe but stuck); any trap in `post_upgrade` after the new module is installed leaves the canister in a broken state requiring either re-upgrade or snapshot rollback.

**The classic failure modes** (see Roman Kashitsyn, mmapped.blog, *stable-structures* and canister upgrade posts):

1. **`pre_upgrade` instruction limit.** The pre-upgrade hook runs with a bounded instruction budget (on the order of ~200 billion instructions with DTS, subject to per-round caps; practically, canisters with large heap-resident state routinely trap trying to serialize). If pre_upgrade serializes the entire heap to stable memory, growth past a threshold makes upgrades impossible.
1. **Heap-out-of-memory in pre_upgrade.** Serialization temporarily allocates memory to hold the encoded output before writing to stable memory; near the 4 GiB heap limit, this fails.
1. **State format mismatch** between old `pre_upgrade` writer and new `post_upgrade` reader. The new code deserializes stable memory assuming a schema; if the schema changed incompatibly, it traps.
1. **Stable memory layout changes** in `ic-stable-structures` between versions. Historically, the library has made breaking on-disk format changes between major versions; migrating requires an intermediate upgrade that reads the old format and writes the new.
1. **Controller loss.** If the canister’s controller set is accidentally reduced to a revoked principal, the canister becomes un-upgradeable forever.

**The strategies that work over decades:**

- **Keep all durable state in stable memory using `ic-stable-structures`.** Eliminate `pre_upgrade` entirely if possible (empty body, or at most a version tag write). This makes upgrades O(1) regardless of corpus size. This is the most important single rule for N.A.P.
- **Version every stable-memory schema.** Reserve `MemoryId(0)` or the first page of a dedicated memory for a version header (`{schema_version: u32, feature_flags: u64, reserved: [u8; N]}`). On `post_upgrade`, read the version, branch on it for migration, write the new version. Never delete old fields — only add new ones with defaulted readers.
- **Dual-read/dual-write transition periods.** For non-trivial schema migrations, ship an intermediate version that reads old format, writes new format. Run it long enough to migrate the corpus, then ship a version that only reads new format.
- **Lazy migration.** Don’t migrate everything at once in `post_upgrade`. Migrate on access. This bounds upgrade time.
- **Snapshot before every upgrade.** `dfx canister snapshot create` → stop → upgrade → verify → start. If post_upgrade traps, `dfx canister snapshot load` rolls back. This is a policy, not a primitive — enforce it in the operator’s deployment scripts.
- **Separate controller principal per canister, managed by a governance proposal.** Never give an individual key unilateral control over a load-bearing canister. Route every `install_code` through the forked NNS root. Revocation of a single key does not brick the canister.
- **Wasm module hash attestation.** Before upgrading, compute and record `sha256(wasm_module)` as a governance proposal payload. The upgrade proposal references the hash. Every upgrade is permanently auditable.
- **Keep a local build chain pinned for 10+ years of Rust versions.** Not ICP-specific but matters: to rebuild the canister from source in 2040 you need 2026-era `rustc`, `wasm32-unknown-unknown` target, and `dfx`. Version-pin aggressively; archive toolchain tarballs alongside source.

**What N.A.P. should do on a 30-year horizon** summed:

1. No heap-resident state beyond ephemeral working buffers.
1. Stable-structures layout frozen at v1; schema evolution via additive version headers and lazy migration.
1. Every deploy is: snapshot → governance proposal (typed `ProtocolCanisterManagement::InstallCode` with Wasm hash) → execute → verify state hash → release. Rollback = load snapshot.
1. Controller set = `[root_canister_principal]` exclusively. All changes through governance.
1. Test every upgrade path in a shadow canister on a separate subnet with a copy of production state (via `download_canister_snapshot` + `upload_canister_snapshot`) before applying to primary.
1. Retain source and build toolchain alongside the Wasm artifact in the archive’s own corpus — the archive archives itself.

-----

## Conclusion

**The NNS primitives are exactly right for N.A.P.’s audit layer once the economic skin is cut away.** Fork SNS governance (not NNS), replace token-weighted voting power with role-weighted voting, keep the followee/cascade machinery unchanged, preserve the three-tier lifeline→root→everything controller topology, and route every state-affecting decision through a typed proposal. The result is a cryptographically-verifiable append-only ledger of every operational change to the archive, with 30 years of DFINITY’s hardening of proposal serialization, stable memory preservation, and replica-upgrade orchestration inherited for free.

**Canisters are a strong primitive for metadata and a weak primitive for blobs.** The 500 GiB stable memory ceiling and 2 MiB message cap are not negotiable at the application layer; stay within them and shard. Store hashes, signatures, anchors, and small content in the canister layer; keep large blobs on operator-controlled filesystem with content-addressed redundancy (IPFS/Arweave as mirrors, not primaries). Bitcoin anchoring via native `sign_with_ecdsa` + `bitcoin_send_transaction` gives trustless macro-timestamping at ~$0.035 per anchor; OpenTimestamps via HTTPS outcalls gives near-zero-cost micro-timestamping. Run both.

**The upgrade horizon dominates the design.** Every architectural decision must be evaluated against “will this survive the next 100 canister upgrades over 30 years?” The answer drives: all durable state in `ic-stable-structures`, empty `pre_upgrade`, versioned schemas with additive-only changes, mandatory snapshot-before-upgrade, Wasm-hash-attested deploys routed through governance, and an archived build toolchain colocated with the canister source in the corpus itself. The archive must be capable of archiving the instructions for its own reconstruction — that is the 30-year test, and the primitives described here are sufficient to meet it.
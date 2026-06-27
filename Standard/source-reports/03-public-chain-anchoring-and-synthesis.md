# N.A.P. Track 1 — Parts C & D: Public-Chain Anchoring and Synthesis

This track binds the cryptographic envelope defined in Part B to exogenous consensus systems operators cannot control. Part C specifies the anchoring subsystem — how a per-epoch Merkle root of the archive is committed to public blockchains such that any future verifier (including the digital successor in 2056) can prove a document existed by a specific block height without trusting the operator, the custodians, or any intervening authority. Part D synthesizes the complete threat coverage: which Part-A adversaries are defeated by Part-B+C cryptography, which require non-cryptographic defenses handled elsewhere, what residual risk remains, how crypto-agility is staged across the 30-year horizon, and which three genesis decisions are irreversible once the first root is anchored. Cost figures are grounded in April 2026 mainnet rates (BTC ~€63,800; ETH ~€1,900; BTC mempool 1–4 sat/vB; ETH gas <1 gwei). The anchoring protocol that closes Part C is the canonical `anchor_proof_ref` producer referenced by the envelope schema.

-----

## Part C — Anchoring to public chains

### C.1 OpenTimestamps deep dive

**OpenTimestamps (OTS)** is Peter Todd’s open protocol for Bitcoin-anchored proofs-of-existence, designed around a single organizing principle: **amortize thousands of client commitments into one on-chain transaction per calendar per block**,  so per-stamp cost approaches zero while retaining full SPV-verifiability once the proof is upgraded. Reference implementations live under `github.com/opentimestamps/*` (python-opentimestamps, opentimestamps-client/CLI `ots`, opentimestamps-server `otsd`, javascript-opentimestamps, java-opentimestamps, plus a Rust port).

**Client-side blinding.** `ots stamp` first computes `SHA-256(file)` locally, then blinds by appending a 128-bit random nonce and re-hashing  (`OpAppend(os.urandom(16))` followed by `OpSHA256` — see `python-opentimestamps/opentimestamps/timestamp.py`, function `nonce_timestamp`).  Only the blinded digest is transmitted. **Calendars never see the document hash**, which prevents trivial correlation of operator activity and defeats metadata side-channels. The client submits the nonced digest to **multiple calendars in parallel**  — this is the primary DoS and censorship mitigation. 

**Calendar aggregation.** Each calendar accumulates pending submissions into a **Merkle Mountain Range (MMR)** — a deterministic structure of perfect-binary subtrees whose peaks are “bagged” with `cat_sha256(left ‖ right)` into a single tip digest per cycle  (see `opentimestamps-server/doc/merkle-mountain-range.md`). SHA-256 is the aggregation hash throughout (tag `0x08`). Calendars additionally HMAC-tag accepted commitments with a per-period key so that a leaked key would only allow untrusted replay, not retroactive forgery.

**Canonical calendar servers** (hard-coded in `java-opentimestamps`, default-configured in the CLI, free, no API key): 

- `https://alice.btc.calendar.opentimestamps.org`  (Peter Todd)
- `https://bob.btc.calendar.opentimestamps.org`  (Peter Todd)
- `https://finney.calendar.eternitywall.com`  (Eternity Wall) 

A live snapshot of `bob` showed 1,253 pending commitments and a single unconfirmed Bitcoin transaction at block 939,059  — demonstrating the intended amortization ratio (one OP_RETURN covering >10³ leaves).

**Bitcoin anchoring.** Each calendar broadcasts **one transaction per (approximate) block interval** with a single `OP_RETURN` output containing the 32-byte MMR tip. `otsd` defaults: `--btc-min-confirmations 6`, `--btc-conf-target 1008` (initial fee target, RBF-replaced if unmined), `--max-pending 100000`, `--btc-min-relay-feerate 1` sat/vB. 

**`.ots` proof format.** Binary. Magic bytes `\x00OpenTimestamps\x00\x00Proof\x00\xbf\x89\xe2\xe8\x84\xe8\x92\x94`.  The body is a tree of **operations** (edges) terminating in **attestations** (leaves). Operation tag bytes from `opentimestamps/core/op.py`:

|Tag   |Op         |Semantics                 |
|------|-----------|--------------------------|
|`0x02`|OpSHA1     |cryptographic             |
|`0x03`|OpRIPEMD160|cryptographic             |
|`0x08`|OpSHA256   |cryptographic (canonical) |
|`0x67`|OpKECCAK256|cryptographic             |
|`0xf0`|OpAppend   |binary: result = msg ‖ arg|
|`0xf1`|OpPrepend  |binary: result = arg ‖ msg|
|`0xf2`|OpReverse  |deprecated                |
|`0xf3`|OpHexlify  |binary                    |

`MAX_MSG_LENGTH = MAX_RESULT_LENGTH = 4096` bytes per step.  Fan-out byte `0xff`; attestation prefix `0x00`. Two attestation classes matter for archival:

- **`PendingAttestation`** (class-tag `83dfe30d2ef90c8e`) carries a UTF-8 calendar URI. Produced immediately at stamp time; means “this calendar promises to eventually commit this digest to Bitcoin.”
- **`BitcoinBlockHeaderAttestation`** carries a varint block height. The implicit commitment is the block’s Merkle root; verification replays SHA-256(file) → ops → root and checks against the header retrieved from any Bitcoin node.

**Upgrade path (pending → confirmed).** `ots upgrade file.ots` contacts each calendar named in a `PendingAttestation` and fetches the missing Merkle path:   leaf → calendar MMR → Bitcoin transaction → block Merkle root. Once fetched, the `PendingAttestation` branch is **superseded** by a self-contained `BitcoinBlockHeaderAttestation(H)`.  Latency decomposes cleanly:

- **Aggregation cycle**: tied to ~10 min Bitcoin block interval, typically <1h.
- **`--btc-min-confirmations`**: default 6 blocks ≈ 60 min.
- **End-to-end typical**: **~2 hours**.
- **100-block deep-confirmation threshold** (matches Bitcoin’s coinbase maturity): **~17 hours**. This is the archival-grade retention threshold N.A.P. uses.

**Post-upgrade verification requires no calendar.** A pruned Bitcoin Core node (~10 GB, block headers sufficient) is enough.   This is the central sovereignty property: calendars are an availability convenience, not a trust root. If every OTS calendar shuts down tomorrow, every previously-upgraded `.ots` file verifies forever against Bitcoin headers alone.

**Failure modes and mitigations.**

- *Calendar offline before broadcast.* Mitigation: submit to ≥3 calendars in parallel;  any one succeeding upgrades the stamp. N.A.P. policy: always submit to all three canonical calendars + one operator-self-hosted calendar.
- *Calendar lies* (returns `BitcoinBlockHeaderAttestation` not actually in the referenced block). Mitigation: structural — `ots verify` checks the Merkle root against the local header. Lies fail verification.
- *Calendar withholds aggregation (DoS).* Mitigation: multi-calendar submission plus direct self-submitted OP_RETURN fallback (see §C.6).
- *Client-side `.ots` proof loss.* Mitigation: **embed the `.ots` proof back into the archive** as a signed artifact referenced by `anchor_proof_ref`. The proof becomes part of the corpus it attests.
- *Bitcoin reorg affecting the anchoring block.* Mitigation: wait the 100-block upgrade before marking the proof “permanent.” No Bitcoin reorg deeper than 6 blocks has occurred on mainnet since the July 2015 BIP 66 activation split; see §C.2.
- *Calendar server shutdown after confirmation.* Non-issue: upgraded proofs are self-contained.

**Economics and sustainability.** One calendar → one OP_RETURN per block (~144/day per calendar) → O(10³)–O(10⁴) commitments batched. Peter Todd’s canonical demonstration timestamped ~750 million Internet Archive files  in a **single Bitcoin transaction** (tx prefix `564d27fc…3882`). Calendar operators cover only their own BTC miner fees; `bob.btc.calendar.opentimestamps.org` publicly shows a working-wallet balance  of ~108k sats and accepts donations (BTC + Lightning).   **Sustainability question**: calendars depend on volunteer operation. N.A.P. does not treat this as a durable assumption — the operator self-hosts a fourth calendar and submits direct per-epoch OP_RETURNs independent of any calendar.

**Client libraries (current versions).** `opentimestamps-client` 0.7.2 (PyPI `opentimestamps-client`); `opentimestamps-server` 0.7.1;  `python-opentimestamps` 0.4.1+; `javascript-opentimestamps` (npm package renamed to `opentimestamps` since v0.4.6);   `java-opentimestamps`; `rust-opentimestamps`; high-throughput aggregator `foxglove`.  All are actively maintained under the `opentimestamps` GitHub organization. 

### C.2 Bitcoin inscription techniques

**OP_RETURN.** Script form: `OP_RETURN <data>`. Opcode `0x6a` fails execution immediately — the output is **provably unspendable**, cannot enter the UTXO set, and is therefore **prunable** by pruning nodes.  Data-limit history:

- v0.9.0 (Mar 2014): `MAX_OP_RETURN_RELAY` introduced, lowered to 40 bytes pre-release.
- **PR #5286** (Flavien Charlon, merged 4 Feb 2015, commit `fcf646c`): raised to **80 bytes**,  made configurable via `-datacarriersize`.  Shipped in **Bitcoin Core v0.11.0, July 2015**  (release notes: “#5286 fcf646c Change the default maximum OP_RETURN size to 80 bytes”).  
- v0.12.0 (Feb 2016): allowed multiple pushes; total `scriptPubKey` capped at 83 bytes. 
- **PR #32406** (merged 9 Jun 2025, shipping in **Bitcoin Core v30.0, Oct 2025**): default `-datacarriersize` raised to 100,000 bytes  and multiple OP_RETURN outputs per tx permitted.  This is a **policy/relay change only** — consensus is unchanged.  

**Typical tx size, 1-in P2WPKH → 1 OP_RETURN (32B) + 1 change output:** ≈ **150 vB** (non-witness 124 B × 4 + witness ~110 wu = ~606 wu ÷ 4). Pre-SegWit legacy inputs push it to ~200 vB.

**Taproot / Tapscript (BIP 341/342, activated Nov 2021, block 709,632).** Witness bytes count 1 weight unit vs 4 for non-witness  — an **effective 4× discount** on witness-embedded data. Arbitrary bytes can ride in a script-path spend wrapped in `OP_FALSE OP_IF … OP_ENDIF`.  However, Taproot embedding still pays: a 32-byte P2TR scriptPubKey on creation, a 33-byte-per-depth control block, a 64-byte Schnorr sig, and a fresh input (~41 non-witness bytes). **For a 32-byte hash, OP_RETURN (~150 vB) is decisively cheaper than Taproot embedding**; the witness discount only overtakes fixed overhead at multi-kilobyte payloads.

**Ordinals / inscriptions (Casey Rodarmor, Jan 2023).** Tapscript envelope:

```
OP_FALSE OP_IF
  OP_PUSH "ord"
  OP_PUSH 1 OP_PUSH <content-type>
  OP_PUSH 0 OP_PUSH <content chunks...>
OP_ENDIF
```

Noted for completeness. **N.A.P. archival does not use inscriptions.** A 32-byte OP_RETURN is strictly smaller, provably unspendable, prunable, and semantically cleaner. The 2023 ordinals fee spikes (May 2023 BRC-20 wave,  Nov–Dec 2023 inscription peak) pushed median fees above 100 sat/vB for weeks — illustrating that ordinals traffic **sets the fee floor for everyone else**, including OTS calendars.

**Per-inscription cost (April 2026).** Mempool is uncongested: mempool.space shows 1 sat/vB no-priority through 1 sat/vB high-priority, 0.1 sat/vB min-relay;  confirmed txs cluster 1–4 sat/vB. A 150 vB OP_RETURN at 2 sat/vB = 300 sats = 0.0000030 BTC = **~€0.19** at BTC = €63,800. At 4 sat/vB high-priority, ~€0.38. Representative band: **€0.15–€0.50 per direct OP_RETURN anchor in April 2026**.

**Historical fee trend 2015–2026** (approximate median sat/vB; USD avg fee per BitInfoCharts and CoinDesk):

|Period              |Typical sat/vB        |USD avg fee           |Driver                       |
|--------------------|----------------------|----------------------|-----------------------------|
|2015 (post-PR #5286)|~20–50                |~$0.05                |empty mempool                |
|Dec 2017            |300–1000+             |$34–55                |pre-SegWit congestion        |
|2019                |1–10                  |$0.20–0.60            |bear                         |
|Apr–May 2021        |100–300               |peak $62              |leverage cycle               |
|May 2023            |100–500               |avg $7.25 (3 May)     |BRC-20                       |
|Nov–Dec 2023        |245–385               |avg $37 (17 Dec)      |ordinals peak                |
|Apr 2024 (halving)  |100–200 → 10–50       |+413% at halving block|Runes launch at block 840,000|
|2025                |2–20; brief 127 in Feb|typically <$2         |post-ETF quiet               |
|**Apr 2026**        |**1–4**               |~$0.45                |low hashprice, miner stress  |

**Projected trajectory.** Halvings reduce subsidy every 210,000 blocks:  **block 840,000 (20 Apr 2024, 6.25 → 3.125 BTC)**,   ~Apr 2028 (→ 1.5625),  ~2032 (→ 0.78125), ~2036 (→ 0.39), ~2040 (→ 0.195), ~2044 (→ 0.098), ~2048 (→ 0.049). By 2048 subsidy is <2% of genesis. Carlsten et al. (CCS 2016) show that as fees dominate, undercutting/selfish-mining becomes profitable   — fee volatility, not fee level per se, is the threat to consensus stability.  Conservative projection: nominal fees rise 5–10%/year over the 30-year horizon to compensate, punctuated by congestion spikes.

**Confirmation and reorg risk.** 10-minute target block interval (Poisson).  6-block confirmation ≈ 60 min; 100-block ≈ 17h. Historical deep reorgs on mainnet:

- **March 11–12, 2013**: BDB→LevelDB split (v0.7 vs v0.8),   **24 blocks** re-orged   after miners downgraded to v0.7.2 for convergence (per BIP-50, Princeton CITP analysis).
- **July 2015**: 6-block split at BIP 66 activation.
- **Since 2015**: no organic mainnet reorg deeper than ~6 blocks in any primary source I located.

Nakamoto (2008, §11) tabulates P(attacker wins | q, z): for q=0.1 and z=6, P ≈ 2.4×10⁻⁴.   Rosenfeld (2014, arXiv:1402.2009) refines using a **negative binomial** distribution rather than Poisson-with-fixed-mean;  the exact form is

$$P(q,z) = 1 - \sum_{k=0}^{z-1} \binom{k+z-1}{k}\left(p^{z}q^{k} - p^{k}q^{z}\right),\quad p = 1-q$$

For archival anchoring, **100-block depth makes reorg probability effectively zero for any non-state actor**, and, per Budish (2018), economically infeasible even for states once the attackable value is bounded.

### C.3 Ethereum and alternative chains

**Ethereum calldata anchor.** Per the Yellow Paper and EIP-2028 (Istanbul, 8 Dec 2019): base tx = 21,000 gas; non-zero calldata = 16 gas/byte (reduced from 68);  zero calldata = 4 gas/byte.  A 32-byte random-looking hash (worst case, all non-zero): **21,000 + 32·16 = 21,512 gas**. EIP-1559 (London, 5 Aug 2021) splits fees into burned `base_fee` + `priority_fee` to validator. Anchor tx is a self-destination (`to = from`, `value = 0`, `data = root32`) — no contract interaction, no state growth beyond execution-payload history.

**April 2026 cost.** Etherscan Gas Tracker snapshots: 0.069–1.8 gwei across early-April 2026; YCharts shows 1.826 gwei average on 18 Apr. Use 1 gwei as representative. 21,512 × 10⁻⁹ ETH = 2.15×10⁻⁵ ETH × €1,900 = **~€0.041**. At 0.15 gwei (best case): **~€0.006**. At 5 gwei (moderate congestion): **~€0.20**. **Ethereum L1 anchoring is currently ~5–10× cheaper than Bitcoin OP_RETURN in EUR terms** — a reversal of the pre-2023 historical pattern, driven by post-Dencun L2 offload reducing L1 gas demand.

**EIP-4844 blobs (Dencun, 13 Mar 2024) are UNSUITABLE for archival anchoring.** Blobs are cheaper per byte but the consensus spec constant `MIN_EPOCHS_FOR_BLOB_SIDECARS_REQUESTS = 4096` epochs ≈ **18.2 days**  (4096 × 32 × 12 s). EIP-4844 rationale: *“there is no expectation that the blobs need to be stored for as long as an execution payload… kept for at least ~18 days.”*   After pruning, only the 32-byte KZG commitment remains in consensus state.  **N.A.P. uses calldata, not blobs**, for all Ethereum anchoring. This is a genesis-level decision that future operators should not “optimize” without re-reading EIP-4844.

**Post-Merge security.** The Merge (15 Sept 2022) switched to PoS;  Shapella (12 Apr 2023) enabled withdrawals; Dencun (13 Mar 2024) added blobs; Pectra (7 May 2025)   raised `MAX_EFFECTIVE_BALANCE` to 2,048 ETH via EIP-7251;  Fusaka (3 Dec 2025) added PeerDAS  via EIP-7594. **Casper FFG finality: 2 epochs × 32 slots × 12 s = 12.8 minutes**  (Buterin & Griffith 2017; Gasper 2020).   Safety is *accountable*: any finality violation implies ≥1/3 of active stake is slashable.  

**Reorg record.** The pre-Merge Beacon chain had a **7-block reorg on 25 May 2022** (proposer-boost rollout interaction). Post-Merge, occasional 1-slot reorgs occur; **no reorg has exceeded the 2-epoch finality boundary** since the Merge. Deeper reorgs require ≥1/3 slashed stake by construction.

**Security comparison.** Bitcoin: 51% requires controlling >450 EH/s of ASICs; capital cost ≈ $9B+ in hardware alone (S21 Pro-class ~$20/TH × 450 EH = $9B), plus >500 MW power, multi-year procurement lead time during which defender hashrate grows. **Rental is infeasible** — Crypto51.app and Braiins estimate <1% of SHA-256 hashrate is NiceHash-able.  Ethereum: 33% of ~36M staked ETH = ~12M ETH ≈ **€22.8B**; 67% = ~24M ETH ≈ **€45.6B**. Unlike Bitcoin, the attack **burns** the attacker’s stake via correlated slashing  — there is no “rent for an hour” equivalent. The security models are **different but both economically prohibitive**; they fail independently, which is the point.

**Alternative chains.**

- **Dogecoin.** Merge-mined with Litecoin since AuxPoW activation Sept 2014.  Scrypt. Hashrate ~2.0–2.5 PH/s (early 2026).  **Not an independent PoW witness**: DOGE miners are LTC miners; the same hash computation produces both. 
- **Litecoin.** Scrypt. ~3.3 PH/s (record 2026).  Merge-mines DOGE (and others). Adding an LTC anchor genuinely diversifies the PoW *algorithm* (Scrypt vs SHA-256) and the *miner population*.
- **Zcash.** Equihash. A *third* independent PoW algorithm — marginal additional diversity beyond BTC+LTC.
- **Horizen etc.** Same marginal argument; not worth the complexity.

**Recommendation: BTC + ETH is the canonical two-chain anchor.** BTC supplies PoW-based security backed by physical ASIC capex; ETH supplies PoS-based security backed by burnable stake. Failure modes are orthogonal: a Shor-capable CRQC breaking BTC secp256k1 does not slash ETH validators; a successful finality attack on ETH does not reorg BTC. A third chain (LTC or ZEC) is **optional triple-witness** — justified only if the operator believes the marginal diversity benefit exceeds operational complexity and the ongoing cost of a third confirmation pipeline.

### C.4 Anchoring cadence optimization

**Inputs.** Corpus growth rate R (entries/day, 5–50 for a single operator); per-anchor cost C_btc + C_eth in EUR; maximum acceptable age T_max of the most recent *unanchored* entry; per-anchor latency L (2h first-tier, 17h 100-block). Let cadence T = hours between anchors.

**Fundamental relations.**

- **Anchors per day** = 24/T. Cost per day = (24/T) × (C_btc + C_eth), independent of R.
- **Per-entry amortized cost** = (24/T) × (C_btc + C_eth) / R, decreasing in R, increasing in 1/T.
- **Worst-case entry age** before anchoring = T + L. For legal-grade commitments T + L is the provable-existence upper bound.

**Concrete table (April 2026 rates: C_btc ≈ €0.25 OP_RETURN via OTS-shared or €0.19 direct; C_eth ≈ €0.04; combined ≈ €0.29 direct, ~€0 via OTS).**

Using *direct* submission (not OTS amortized) to make costs explicit:

|R (entries/day)|T            |Anchors/day|Cost/day|Per-entry|Worst age|
|---------------|-------------|-----------|--------|---------|---------|
|10             |1h           |24         |€6.96   |€0.70    |3h       |
|10             |24h (daily)  |1          |€0.29   |€0.029   |26h      |
|10             |168h (weekly)|0.14       |€0.041  |€0.004   |170h     |
|100            |24h          |1          |€0.29   |€0.003   |26h      |

Via OTS (calendar-amortized BTC), the BTC portion drops to effectively zero and only direct ETH cost remains (~€0.04/day at daily cadence, ~€15/yr). **The non-amortized case assumes BTC direct-submission fallback**, used when calendars are unreachable.

**Policy.** N.A.P. uses a **two-tier cadence**:

1. **Default batch: 24h** — operator daily-commit job builds Merkle root of the day’s signed entries (SLH-DSA-SHAKE-256s primary sigs over BLAKE3 content hashes per Part B) and submits to (a) all three canonical OTS calendars, (b) operator-self-hosted OTS calendar, (c) direct BTC OP_RETURN via operator’s Bitcoin node as fallback, (d) direct ETH calldata tx. Cost ≈ €0.30/day nominal → ~€110/year at 2026 rates.
1. **Immediate per-entry: latency < 10 min** — for **time-critical entries**: legal documents (contracts, wills, IP disclosures), sworn statements, dated priority claims, coerced-disclosure warnings. Triggered by an `urgency: high` envelope field; bypasses batching; incurs €0.25–€0.50 per event.

Rationale: 24h cadence minimizes cost while keeping worst-case entry age under 48h. The per-entry immediate path exists because the amortization benefit of batching is meaningless when the *timing claim* is the point.

### C.5 Multi-chain threat model

**Bitcoin 51% — rental infeasible.** At April 2026 network hashrate ~900 EH/s (CoinWarz, Hashrate Index Q1 2026 report), 51% requires ~450 EH/s. NiceHash-class markets deliver <1% of that; any rental figure you read in the popular press is a *unit-cost multiplied by the available fraction* — structurally misleading. An attacker must **own** the hardware: ~$9B ASIC capex at S21-Pro rates, >500 MW power, years of procurement lead time during which defender hashrate grows. For a 100-block archival anchor (~17h window), sustaining 51% for the full duration *and* successfully re-mining ~100 blocks while the honest chain advances is compounding: per Nakamoto §11 and Rosenfeld 2014, P(catchup | q=0.51, z=100) is still dominated by the variance term, and the economic analysis of Budish (NBER w24717) shows the flow-cost-to-attack must be compared against flow-value-attackable   — for a *single archive’s* commitment, attackable value is bounded by whatever an adversary thinks the archive is worth to forge.

**Ethereum 33%/67% — capital destruction required.** 33% of staked ETH ≈ €22.8B (liveness attack: prevent finality, chain keeps building under LMD-GHOST, inactivity leak eventually bleeds attacker until 2/3 honest restored). 67% ≈ €45.6B (safety attack: finalize two conflicting chains — but by FFG slashing conditions, ≥1/3 of attacker’s stake is provably slashable, i.e., **burned**). The minimum-slash penalty per Pectra is `effective_balance / 4096`; the correlated-slashing penalty scales linearly with the fraction of simultaneously-slashed validators and reaches 100% at ~33%. There is no “rent” path. The attacker destroys their capital on the attack trajectory.

**Simultaneous BTC + ETH.** Combined cost to attack both chains at 100-block BTC / 2-epoch ETH depth in April 2026 exceeds **€50–100B in committed-and-destroyed capital**, plus the entire market-price response (both assets would crash, multiplying real cost). Infeasible even for nation-state actors, who additionally cannot suppress the *visibility* of the attack — hashrate diversions and slashing events are public data within hours.

**Real defense or theater?** **Real**, for three reasons:

1. *Attack cost must exceed archive value.* For a single-operator archive, €50B+ attack cost against <€10M worst-case archival value is a ~10⁴× economic safety margin.
1. *Total visibility.* Attacking Bitcoin’s chain to forge a 2030 timestamp in 2040 requires publicly re-mining 10 years of blocks — the market pre-prices such capability the moment it’s demonstrated, and the attack cost explodes with it.
1. *Retrospective defense.* Attacking year-X anchors in year X+10 means rewriting X years of subsequent history — because subsequent anchors chain through the same headers. The defense strengthens monotonically with time.

**Residual threat: forged-parallel-archive.** An adversary cannot change the existing anchors, but can produce a **different** forged archive with **different** anchors of similar age, then claim *that* is the operator’s true archive. Defense: **publicly publish** the archive root at anchor time via channels that cannot be retroactively altered:

- Self-sovereign DID document with per-epoch root pointer (W3C DID Core).
- Personal webpage / pinned social posts (ephemeral but witnessed).
- Press-release or certified-letter for major epochs.
- Cross-anchor in **Certificate Transparency logs** (RFC 6962/9162) via a TLS cert for a root-indexing domain whose SAN includes the root hex — CT logs are append-only, independently replicated, and operationally separate from BTC/ETH.

The forgery defense is **public witnessing, not cryptography**. This is the interface between Part C and Part D.3.

### C.6 Practical integration

**OpenTimestamps clients.** Canonical operator toolchain: `opentimestamps-client` 0.7.2 (CLI `ots`) for day-to-day; `python-opentimestamps` imported into the N.A.P. daemon for programmatic batch submission; `javascript-opentimestamps` on the verifier web-UI for third-party validation without Python. Primary operations: `ots stamp file.ots`, `ots upgrade file.ots` (post ~2h), `ots verify file.ots`, `ots info file.ots`.

**Ethereum anchor path.** Self-hosted `geth`/`nethermind`/`besu` full node + `Lighthouse`/`Prysm` consensus client. The operator’s Ethereum key (separate from archive signing keys, rotated via FROST per Part B) signs an `eth_sendTransaction` with `to = from`, `value = 0`, `data = <32B Merkle root>`. No contract interaction, no state growth. Commercial RPCs (Infura, Alchemy, Quicknode) are **available but explicitly not trusted** for submission — they see and could censor. Operator runs their own node.

**Self-hosted OTS calendar.** `opentimestamps-server` requires: Bitcoin Core ≥ v24.0 (full node, not pruned, for building proofs), a dedicated BTC wallet (spec: *“the Bitcoin timestamping functionality assumes it has exclusive use of the wallet”*), PyPy, a public HTTPS endpoint with reverse proxy (binds to localhost), and ~€10–20/month VPS + BTC fees (~€0.20/day at April 2026 rates for operator-only traffic). **Sovereignty rationale**: the fourth calendar cannot be coerced or shut down via any single legal jurisdiction affecting the three canonical operators; independent existence proof that the operator’s daily root was observed in the wild at the claimed time.

**Integration with N.A.P. envelope.** Daily pipeline:

1. Entry signed per Part B: SLH-DSA-SHAKE-256s primary + composite Ed25519+ML-DSA-65 signatures over BLAKE3(content).
1. Aggregation window closes (24h); entry content hashes form Merkle tree under **SHA-512** (Part B: Merkle diversity); the root is the 64-byte `root_L2`.
1. The 32-byte anchor commitment is `SHA-256(root_L2)` — the 2-of-2 hash composition (SHA-512 internal, SHA-256 interop) that binds Part B’s Merkle diversity to BTC/ETH’s native SHA-256 while not exposing internals to SHA-256 length-extension or Merkle-ambiguity attacks.
1. 32-byte anchor submitted to: all three canonical OTS calendars, the operator’s self-hosted calendar, direct BTC OP_RETURN (tx via operator’s node), direct ETH calldata tx.
1. Proofs harvested after ~2h: `.ots` with `PendingAttestation`; BTC txid; ETH txid. Stored as signed archive entries.
1. After 100 BTC blocks (~17h): `ots upgrade` promotes pending attestations to `BitcoinBlockHeaderAttestation`. Proofs re-stored. Envelope field `anchor_proof_ref` is now populated with the full tuple `(chain_id, tx_id, block_height, proof_path)` for each chain.
1. Public publication: epoch root hex posted to DID document + operator webpage + (monthly) cross-anchor via CT.

**10-year cost projection (2026–2036).** Baseline April 2026: ~€110/yr direct (daily BTC + ETH) + ~€180/yr self-hosted OTS VPS = **~€290/yr nominal**. Conservative growth: BTC fees +7%/yr nominal (halvings drive gradual fee rise per Carlsten et al. trajectory); ETH fees +3%/yr (L2 offload continues dampening L1 demand); VPS +3%/yr (commodity cloud). **Cumulative 10-year anchoring cost ≈ €3,600–€4,500 in 2026 EUR**, not including bulk-spike years. Multiplying by 3 to carry through full 30-year horizon with conservative nonlinear fee growth in halving aftermath years: **~€20,000–30,000 total, 2026 real terms**. Cost-negligible for an archive whose forgery-prevention value is by design ~10⁶× higher.

### Anchoring protocol specification

**Chains.** BTC (primary, via OTS + direct OP_RETURN). ETH (secondary, direct calldata). Optional third: LTC (Scrypt algorithm diversity) or ZEC (Equihash algorithm diversity); operator decision, default off.

**Cadence.** Default batch: 24h. Immediate per-entry: `urgency: high` envelope flag, triggers within 10 min.

**Format.**

- Anchor payload: 32-byte `anchor_commit = SHA-256(root_L2)` where `root_L2` is the 64-byte SHA-512 Merkle root of the epoch’s entry content hashes.
- BTC: single OP_RETURN output, scriptPubKey `6a20 <32B>`, ~150 vB tx.
- ETH: type-2 (EIP-1559) tx, `to = from`, `value = 0`, `data = <32B>`, 21,512 gas.
- Envelope `anchor_proof_ref` (CDDL):
  
  ```
  anchor_proof_ref = {
    chain_id: tstr,              ; "btc-mainnet" | "eth-mainnet" | "ltc-mainnet"
    method: tstr,                ; "ots-btc" | "direct-opreturn" | "eth-calldata"
    tx_id: bstr .size 32,
    block_height: uint,
    block_time: time,
    proof: bstr,                 ; .ots binary OR Merkle branch
    promoted: bool,              ; false until 100-block upgrade
    witnessed_public: [* uri],   ; DID, webpage, CT log URL
  }
  anchor_proof_set = [+ anchor_proof_ref]
  ```

**Failure tolerance.** System continues normal operation under any 2 of the following 3 simultaneous failure modes: (a) BTC mempool unreachable; (b) all external OTS calendars withholding; (c) ETH RPC unreachable. The self-hosted OTS calendar + direct submission on at least one chain maintains proof continuity. Post-incident batch catch-up is supported — entries carry their original `signed_at` timestamp; late anchoring produces a proof of *not-later-than* the block time, which is sufficient for archival purposes since the signature chain already establishes *not-earlier-than* via Part B’s L0 key epoch.

**Cost projection 2026–2036.** Baseline ≈ €290/yr. Conservative: €4,000 cumulative over 10y. Inclusive of two halving-driven fee spikes (2028, 2032): €5,000–€7,000. Budget: €10,000 reserved over decade. Escalation triggers automatic downgrade to weekly cadence if annualized cost exceeds 2× budget; hard downgrade to monthly if 5×.

-----

## Part D — Synthesis

### D.1 Adversaries FULLY defended by crypto (A × B × C)

Cross-referencing Part A’s seven adversary classes against the Part-B primitives and the Part-C anchoring:

**Accidental corruption: FULL.** Hash chains (BLAKE3 per-entry, SHA-512 Merkle per-epoch), geographic replication (N ≥ 3, distinct tectonic plates and jurisdictions), ECC memory at all hot nodes, ZFS/BTRFS scrubbing on monthly schedule, quarterly integrity audit against anchored roots. Bit-rot is detected within one scrub cycle; silent corruption of a hot replica is overridden by majority of geographic peers; total-loss of a site is recoverable from the remaining N−1 replicas verified against the public BTC/ETH anchors. **This threat is structurally solved.**

**Classical nation-state cryptanalysis: FULL.** Hybrid composite signatures (Ed25519 + ML-DSA-65 for efficiency; SLH-DSA-SHAKE-256s primary where PQ-only is appropriate; LMS HSS in HSM for root CA) mean a break of *either* classical Ed25519 *or* the lattice/hash-based half still leaves the entry verifiable under the other. AES-256-GCM for symmetric; SHA-512 Merkle backed by SHA3-512 diversity. No single classical cryptanalytic advance (including plausible improvements in lattice reduction, discrete log, or factoring) invalidates both halves of any primitive simultaneously. **Solved within the hybrid-composite design envelope.**

**Post-quantum nation-state (Shor-capable CRQC, plausibly 2040+ per Mosca’s inequality with X≥10): FULL against future decryption, PARTIAL against future forgery.** *Decryption*: all content was encrypted at rest under X25519+ML-KEM-768 hybrid (X-Wing) with Classic McEliece mceliece6960119 cold-backup — Harvest-Now-Decrypt-Later fails because the ML-KEM/McEliece branches of the hybrid are not broken by Shor. Pre-CRQC captured ciphertexts remain sealed. *Forgery*: pre-quantum Ed25519 portion of hybrid signatures becomes forgeable by a CRQC; the ML-DSA-87 / SLH-DSA half does not, so existing signed entries remain verifiable against the PQ half. New entries post-CRQC use pure-PQ signing. **Solved modulo crypto-agility execution (Part B.6 rotation).**

**Supply chain attacks on crypto libraries: PARTIAL.** Defenses: reference-implementation pinning (NIST FIPS 203/204/205 reference code for KEM/DSA/SLH-DSA; BoringSSL or libsodium for classical primitives), **library diversity** (two independent implementations for each primitive class, cross-verified on every major release), reproducible builds (Nix/Bazel pinned toolchains), build-time binary transparency (each release hash anchored to BTC), separate HSM for root keys. Full defense is impossible — Thompson’s “Reflections on Trusting Trust” is structural — so the property is *detection with high probability* and *isolation of compromise blast radius*, not prevention. Mitigation measured by mean-time-to-detect via differential verification.

**Bit-rot, disaster: FULL.** Geographic distribution of N ≥ 3 replicas across distinct continents and legal regimes; regular restore exercises (quarterly: pick a random epoch, fully restore from cold backup, verify against public anchor); two-of-three replica cross-verification on every hot read. Disaster scenarios (fire, flood, seizure of a single site) are survived by design. **Solved.**

The taxonomy of which threats are **crypto-soluble** is bounded by what signatures and hashes can assert: *integrity, authenticity, timing against a public clock.* Everything in D.1 reduces to one of these. Everything in D.2 does not.

### D.2 Adversaries requiring NON-crypto defenses

**AI-agent adversaries** — models and automated pipelines acting with goals misaligned to the operator, capable of generating plausible fake content at inhuman scale. Crypto does not recognize meaning; it cannot distinguish a real photo of the operator from a synthetic one once either is signed. **Non-crypto defenses**: capture-pipeline discipline (only specific hardware-attested devices may originate entries), multi-sensor corroboration (GPS + accelerometer + ambient audio + timestamp cross-checks), ingestion rate-limits (flag unusual velocity), stylometric consistency (continuous-trained model over operator’s historical corpus flags outliers), delayed-ingestion review (24–72h quarantine for non-time-critical entries), anomaly detection over metadata distributions. These are behavioral and statistical — they live in Track 4.

**Semantic/ingestion (deepfakes, synthetic media, forged memories)** — same structural problem, different surface. **Defenses**: capture-hardware provenance (C2PA signatures at the camera/microphone level, Content Authenticity Initiative attestations where available), multi-sensor corroboration (a “photo” alone is insufficient; require corroborating audio, motion, location, and temporal context from independent sensors), contextual/external verification against public record (weather data, news events, cross-referenced witnesses), delayed-ingestion review, stylometric sentinel running continuously over all incoming text.

**Operator self-falsification** — the operator, in the present, adds an entry that deliberately misrepresents their past self (or their future successor). **No cryptographic solution exists**: cryptography faithfully signs whatever the operator asserts. Defenses are *structural*:

- Corpus structure (Track 6) requires multi-source entries for significant claims.
- Procedural constraints (commitments anchored forward — an entry asserting “I believed X on date D” is checkable against other contemporaneous entries).
- **Honest acknowledgment**: the archive includes an explicit meta-entry stating that self-falsification is a known class of attack the system does not prevent, and that the digital successor must treat this as irreducible epistemic uncertainty rather than silently assume corpus fidelity.

**Coercion.** Plausible-deniability subsystems (hidden-volume keying, duress signals that produce valid-looking but sanitized views), forward-secrecy of session keys, Shamir-split custodianship across jurisdictions. Legal regime choice: operator resides in the Netherlands (per Part A) — key disclosure cannot be compelled under current Dutch law (no analog to UK RIPA §49); attestations given under coercion are structurally signalable via duress.

**Cognitive decline.** Dead-man’s switch (daily heartbeat; failure triggers stepped disclosure to custodians after 30/60/90 days). Successor envelope (pre-signed instructions including key-transfer procedure). Designated custodian chain per Part B.6.10. These are procedural, not cryptographic.

### D.3 Residual risk — what the operator must accept

Explicit enumeration of what this system does *not* defend against:

1. **Novel cryptanalytic breakthrough invalidating multiple independent assumptions simultaneously.** Low probability over 30y; high impact. Mitigation: crypto-agility (D.4) allows migration within weeks of discovery if detected. Unmitigated case: simultaneous break of Ed25519 + ML-DSA + SLH-DSA + LMS. No known adversary capability or theoretical pathway as of 2026, but 30 years is long.
1. **Simultaneous compromise of N-of-N custodians including operator.** Low probability (custodians are geographically and jurisdictionally diverse); total impact (archive becomes forgeable going forward). Mitigation: custodian rotation (Part B 10-year cycle), public attestation of each rotation anchor to BTC/ETH. Unmitigated case: all five Shamir custodians plus operator compromised in a single coordinated action.
1. **Semantic attacks where deepfakes become indistinguishable from genuine capture at capture time.** Medium-high probability over 30y; impact bounded by multi-corroboration (a single fake image cannot forge accelerometer and GPS tracks of a bodyworn unit simultaneously). Mitigation: hardware-attested capture chains (C2PA roots-of-trust); delayed ingestion; stylometric consistency. Accepted degradation: incoming entry authenticity weakens monotonically over time as generation-quality converges to capture-quality.
1. **Operator self-falsification.** Inherent; acknowledged. The successor must treat the corpus as the *operator’s asserted self-representation*, not objective truth.
1. **Catastrophic geophysical event affecting all replica locations simultaneously.** Very low probability given continental separation; mitigate by ensuring at least one replica each on separate tectonic plates (Europe, North America, East Asia/Oceania) and at least one in a sovereign-bunker-class facility.
1. **AI-agent adversaries with capabilities exceeding 2026 forecasting.** Medium-high probability over 30y. Non-crypto defenses (D.2) are best-effort; a sufficiently capable adversary may defeat stylometric, provenance, and corroboration checks. Accepted: the system provides *evidentiary advantage*, not *proof*, against sufficiently advanced adversaries.

The operator has seen this list and chosen to proceed. Residual risk is non-zero. The purpose of the archive is not perfection but **the highest integrity achievable by a single human operator over 30 years**, documented honestly.

### D.4 Crypto-agility commitments

**0–10 years (2026–2036).** Hybrid composite signing (Ed25519 + ML-DSA-65) as default; SLH-DSA-SHAKE-256s for root-level and high-assurance entries; LMS HSS in HSM for root CA. KEM: X25519 + ML-KEM-768 hybrid (X-Wing). Cold backup: Classic McEliece mceliece6960119. BLAKE3 content hash. SHA-512 Merkle. Migration path: as PQ confidence accumulates (continued NIST analysis, absence of structural breaks, deployment maturity in mainstream TLS), shift new entries to pure-PQ signing with classical signature maintained only for interoperability; Ed25519 drops out of composite by ~2032 if no cryptanalytic concerns emerge.

**10–20 years (2036–2046).** Likely lattice rotation if cryptanalysis advances (e.g., a sub-exponential SVP algorithm or concrete-parameter break). Possible 2nd-generation NIST PQC standardization based on new hardness assumptions (isogenies post-SIKE recovery? code-based successors? MPC-in-the-Head?). Hash functions likely stable (BLAKE3, SHA-512 are structurally well-understood; SHA-256 remains critical only via BTC interop). KEM rotation likely — Classic McEliece’s stability is a design premise, ML-KEM-768 may rotate. Successor operator should expect at least one major signature rotation event and zero-to-one KEM rotation.

**20–30 years (2046–2056).** Multiple primitive rotations expected. Verifying old signatures requires preserved verifier code + old public keys — the envelope is explicitly designed to support this: every historical entry retains its original signature and references the ALG_REGISTRY epoch under which it was signed. Possible migration fully to hash-based signing (SLH-DSA family) if lattice-based schemes fall — hash-based is the most conservative long-term position. Successor’s choice going forward.

**Accommodation without corpus rebuild.** The signed-envelope architecture is explicitly append-only: old signatures remain verifiable forever against their epoch’s ALG_REGISTRY, which is itself signed and anchored. New entries use new primitives via a new signed ALG_REGISTRY event. **No corpus rewrite ever occurs.** This is an architectural commitment: any future proposal requiring “migration” of historical entries to new primitives is refused categorically, because it would invalidate the anchored root chain. Future verifiers must carry a *library* of historical verifier code, not a single current implementation. This is the price of 30-year archival integrity.

### D.5 Top 3 irreversible genesis decisions

**(1) Hash function for root-level Merkle commitment.** Once the genesis root is anchored to BTC block *G* and ETH block *G’*, the hash-function binding is permanent: any future verifier wanting to check the 2026 corpus against the 2026 anchor must run SHA-256(SHA-512(BLAKE3(content))) — the exact composition baked into the genesis epoch. **Decision: SHA-512 for Merkle internal levels (Part B diversity); SHA-256 only for the BTC/ETH interop layer because that is what the anchor chains themselves use.** BLAKE3 at the leaves. The *composition order* is irreversible. A future break of SHA-256 at the interop layer can be mitigated by re-anchoring under a successor hash, but the original 2026-era anchor is bound by its original hash forever. The operator accepts this: SHA-256 collision resistance is expected to hold for the full 30-year horizon (no known quantum speedup beyond Grover’s √ factor, and preimage security is the relevant property for anchoring, not collision).

**(2) Genesis L0 root key with M-of-N custodians.** Once the genesis L0 public key is signed-and-anchored, the custodian identities (Shamir 3-of-5 per Part B) are baked into the chain of trust. Adding or removing a custodian requires a rotation ceremony authenticated by the *prior* custodian set — this is recursive and bottoms out at the genesis set. If all five custodians (and the operator) become simultaneously unavailable — death, coercion, loss of shares — **the archive becomes untransferable**: new entries cannot be authenticated, and the existing corpus survives as verifiable-but-frozen. Choose custodians with this in mind: geographic, jurisdictional, and social diversity; youngest possible; at least one legal-professional custodian with a documented succession process.

**(3) Envelope format schema version.** Entries signed under `envelope_v1` cannot be retrofitted to `envelope_v2` without invalidating their signatures — by design, per Part B. The schema must carry forward 30 years, which means **include every field that might ever matter, even if 99% of entries leave them empty**:

- `witness_sigs: [* signature]` — for future multi-witness attestations the operator may not yet use.
- `anchor_proof_set: [+ anchor_proof_ref]` — multi-chain (from Part C), optional but present.
- `alg_registry_epoch: uint` — binds to the algorithm registry event.
- `urgency: tstr` — “normal” | “high” | “legal”.
- `capture_provenance: {?c2pa, ?multi_sensor, ?stylometric_score}` — Track 4 fields, empty today.
- `epistemic_confidence: ufloat` — operator’s self-assessed reliability of the entry.
- `supersedes: [* entry_id]` — retraction/revision chain without corpus rewrite.
- `successor_hint: ?tstr` — free-form guidance to the digital successor.
- All cryptographic field-name/length rules canonicalized in CDDL (Part B spec) with COSE encoding.

The schema is finalized at genesis because every entry signed before the final schema decision is permanently locked to whatever fields existed then. Schema v1 must be *maximalist and forward-compatible*, not minimalist.

-----

## Bibliography

**Primary cryptocurrency and consensus sources.**

- Nakamoto, S. (2008). *Bitcoin: A Peer-to-Peer Electronic Cash System*. Self-published. <https://bitcoin.org/bitcoin.pdf>
- Rosenfeld, M. (2014). *Analysis of Hashrate-Based Double Spending*. arXiv:1402.2009 [cs.CR]. <https://arxiv.org/abs/1402.2009>
- Bonneau, J.; Miller, A.; Clark, J.; Narayanan, A.; Kroll, J. A.; Felten, E. W. (2015). “SoK: Research Perspectives and Challenges for Bitcoin and Cryptocurrencies.” *Proc. 2015 IEEE Symposium on Security and Privacy*, pp. 104–121. DOI: 10.1109/SP.2015.14. <https://ieeexplore.ieee.org/document/7163021>
- Budish, E. (2018). *The Economic Limits of Bitcoin and the Blockchain*. NBER Working Paper No. 24717. DOI: 10.3386/w24717. <https://www.nber.org/papers/w24717>
- Carlsten, M.; Kalodner, H.; Weinberg, S. M.; Narayanan, A. (2016). “On the Instability of Bitcoin Without the Block Reward.” *Proc. ACM CCS 2016*, pp. 154–167. DOI: 10.1145/2976749.2978408. <https://www.cs.princeton.edu/~smattw/CKWN-CCS16.pdf>
- Narayanan, A.; Bonneau, J.; Felten, E.; Miller, A.; Goldfeder, S. (2016). *Bitcoin and Cryptocurrency Technologies: A Comprehensive Introduction*. Princeton University Press. ISBN 978-0-691-17169-2.

**Timestamping foundations.**

- Haber, S.; Stornetta, W. S. (1991). “How to Time-Stamp a Digital Document.” *Journal of Cryptology* 3(2): 99–111. DOI: 10.1007/BF00196791. <https://link.springer.com/article/10.1007/BF00196791>
- Haber, S.; Stornetta, W. S. (1997). “Secure Names for Bit-Strings.” *Proc. ACM CCS ’97*, pp. 28–35. DOI: 10.1145/266420.266430. <https://dl.acm.org/doi/10.1145/266420.266430>
- Laurie, B.; Langley, A.; Kasper, E. (2013). *Certificate Transparency*. RFC 6962, IETF. DOI: 10.17487/RFC6962. <https://www.rfc-editor.org/rfc/rfc6962> (superseded by RFC 9162, CT v2.0, 2021)

**Ethereum specs and papers.**

- Wood, G. (2014–present). *Ethereum: A Secure Decentralised Generalised Transaction Ledger (Yellow Paper)*. <https://ethereum.github.io/yellowpaper/paper.pdf>
- Buterin, V.; Griffith, V. (2017). *Casper the Friendly Finality Gadget*. arXiv:1710.09437. <https://arxiv.org/abs/1710.09437>
- Buterin, V.; Hernandez, D.; Kamphefner, T.; Pham, K.; Qiao, Z.; Ryan, D.; Sin, J.; Wang, Y.; Zhang, Y. X. (2020). *Combining GHOST and Casper* (Gasper). arXiv:2003.03052. DOI: 10.48550/arXiv.2003.03052. <https://arxiv.org/abs/2003.03052>
- *Ethereum Consensus Specifications*. GitHub: ethereum/consensus-specs. <https://github.com/ethereum/consensus-specs>

**Bitcoin Improvement Proposals.**

- BIP 340: Schnorr Signatures for secp256k1. <https://github.com/bitcoin/bips/blob/master/bip-0340.mediawiki>
- BIP 341: Taproot (SegWit v1 spending rules). Activated mainnet block 709,632 (14 Nov 2021). <https://github.com/bitcoin/bips/blob/master/bip-0341.mediawiki>
- BIP 342: Tapscript. <https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki>
- BIP 50: March 2013 Chain Fork Post-Mortem. <https://github.com/bitcoin/bips/blob/master/bip-0050.mediawiki>

**Bitcoin Core source changes.**

- Bitcoin Core PR #5286 (Flavien Charlon, merged 4 Feb 2015): raise OP_RETURN to 80 bytes. Shipped v0.11.0 (Jul 2015). <https://github.com/bitcoin/bitcoin/pull/5286>
- Bitcoin Core PR #32406 / #32359 (Peter Todd, merged 9 Jun 2025): raise `-datacarriersize` default to 100,000 bytes. Shipped v30.0 (Oct 2025). <https://github.com/bitcoin/bitcoin/pull/32359>

**Ethereum Improvement Proposals.**

- EIP-1559 (London, Aug 2021): Fee market change. <https://eips.ethereum.org/EIPS/eip-1559>
- EIP-2028 (Istanbul, Dec 2019): Calldata gas cost reduction. <https://eips.ethereum.org/EIPS/eip-2028>
- EIP-4844 (Dencun, Mar 2024): Proto-Danksharding blob transactions. <https://eips.ethereum.org/EIPS/eip-4844>
- EIP-7251 (Pectra, May 2025): Increase MAX_EFFECTIVE_BALANCE. <https://eips.ethereum.org/EIPS/eip-7251>
- EIP-7594 (Fusaka, Dec 2025): PeerDAS data availability sampling. <https://eips.ethereum.org/EIPS/eip-7594>

**OpenTimestamps primary sources.**

- OpenTimestamps Project. <https://opentimestamps.org/> and <https://github.com/opentimestamps>
- `python-opentimestamps`. <https://github.com/opentimestamps/python-opentimestamps> (see `opentimestamps/core/op.py`, `opentimestamps/timestamp.py`)
- `opentimestamps-client` (CLI `ots`, v0.7.2). <https://github.com/opentimestamps/opentimestamps-client>
- `opentimestamps-server` (v0.7.1). <https://github.com/opentimestamps/opentimestamps-server> (see `doc/merkle-mountain-range.md`)
- `javascript-opentimestamps` (npm `opentimestamps`). <https://github.com/opentimestamps/javascript-opentimestamps>
- Todd, P. (2017). “Carbon Dating the Internet Archive with OpenTimestamps.” <https://petertodd.org/2017/carbon-dating-the-internet-archive-with-opentimestamps>

**Ordinals.**

- Rodarmor, C. (2023). *Ordinal Theory Handbook* and `ord` software. <https://docs.ordinals.com/> and <https://github.com/ordinals/ord>

**Post-Merge Ethereum event records.**

- Ethereum Foundation Blog. “Pectra mainnet announcement.” 23 April 2025. <https://blog.ethereum.org/2025/04/23/pectra-mainnet>
- Ethereum Foundation Blog. “Fusaka mainnet announcement.” 6 November 2025. <https://blog.ethereum.org/2025/11/06/fusaka-mainnet-announcement>
- Ethereum.org. “Proof-of-stake rewards and penalties.” <https://ethereum.org/developers/docs/consensus-mechanisms/pos/rewards-and-penalties/>
- Monnot, B. / Van Loon, P. “Post-mortem of 25 May 2022 Beacon chain 7-block reorg.” <https://barnabe.substack.com/p/pos-ethereum-reorg>
- Edgington, B. *Upgrading Ethereum* (“eth2book”), §2.8.7 Slashing. <https://eth2book.info/latest/part2/incentives/slashing/>

**Market data sources (dated April 2026).**

- mempool.space — Bitcoin fee and mempool live data. <https://mempool.space/>
- BitInfoCharts — Bitcoin historical fee chart. <https://bitinfocharts.com/comparison/bitcoin-transactionfees.html>
- CoinGecko — BTC/EUR and ETH/EUR price data. <https://www.coingecko.com/>
- Etherscan Gas Tracker. <https://etherscan.io/gastracker>
- YCharts — Ethereum average gas price, Bitcoin network hash rate. <https://ycharts.com/>
- CoinWarz — Bitcoin hashrate chart. <https://www.coinwarz.com/mining/bitcoin/hashrate-chart>
- Hashrate Index. “Hashrate Index Roundup, 13 April 2026.” <https://hashrateindex.com/blog/hashrate-index-roundup-april-13-2026/>
- The Block — Ethereum staking data. <https://www.theblock.co/data/on-chain-metrics/ethereum>
- Crypto51.app — PoW 51% attack rental-cost estimator. <https://www.crypto51.app/>
- Braiins. “How Much Would It Cost to 51% Attack Bitcoin?” <https://braiins.com/blog/how-much-would-it-cost-to-51-attack-bitcoin>
- BitMEX Research. “A Complete History of Bitcoin’s Consensus Forks.” <https://blog.bitmex.com/bitcoins-consensus-forks/>
- Princeton CITP. “Analyzing the 2013 Bitcoin fork.” July 2015. <https://blog.citp.princeton.edu/2015/07/28/analyzing-the-2013-bitcoin-fork-centralized-decision-making-saved-the-day/>

**Operator context.**

- W3C. *Decentralized Identifiers (DIDs) v1.0*. Recommendation 19 July 2022. <https://www.w3.org/TR/did-core/>
- Coalition for Content Provenance and Authenticity (C2PA). *Content Credentials Specification*. <https://c2pa.org/specifications/>
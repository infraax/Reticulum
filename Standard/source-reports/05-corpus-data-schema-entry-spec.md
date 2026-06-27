# N.A.P. Track 6 — Data Schema and Corpus Entry Structure

**Status:** Implementation specification, v1.0
**Scope:** Per-entry schema, corpus-level invariants, cryptographic binding, query surface, evolution, bootstrap
**Target lifetime:** 30+ years (1M–10M entries)
**Reader:** Implementer writing the ingester, verifier, and query stack from this document alone

-----

## Part A — The layered corpus model

The corpus encodes **five orthogonal layers of the operator’s cognition**, not five folders. Every entry declares `layer` at ingest; the layer determines which supplementary fields are required and how the entry is weighted at training time.

### Layer 1 — Outputs

**What:** Finished artifacts. Docs, code commits, sent emails, published posts, shipped designs.
**Typical types:** `document.final`, `commit.merged`, `message.sent`, `publication`.
**Media:** `text/markdown`, `text/plain`, `application/pdf`, `image/*`, source code mime types.
**Metadata beyond universal:** `audience`, `venue`, `publication_status`, `downstream_references[]`.
**Training value:** **High for style and finished reasoning.** Low for how-it-was-built signal.
**Capture friction:** Low — artifacts already exist as files; ingestion is opportunistic scrape + sign.

### Layer 2 — Process

**What:** How the output was produced. Drafts, edits, chat transcripts with AI tools, branch diffs, rejected wordings, discarded screenshots.
**Typical types:** `draft.revision`, `ai_session.turn`, `commit.amended`, `diff.wip`, `thought.note`.
**Media:** text, diff, transcript JSON, voice memos, screen recordings.
**Metadata:** `parent_entry_id` (to the artifact this draft became), `session_entries[]`, `revision_index`, `ai_model_id`, `tool_invocations[]`.
**Training value:** **Highest for reasoning-trace signal** — this is the layer lilDex trains on to think, not just to write.
**Capture friction:** Medium-high. Needs daemons, hotkeys, editor integrations. Operator won’t back-fill manually; must be passive.

### Layer 3 — Stance

**What:** Opinions, judgements, preferences, refusals, commitments. Explicit position-taking.
**Typical types:** `stance.opinion`, `stance.commitment`, `stance.refusal`, `decision_record` (ADR-shaped).
**Media:** short text, voice memo, structured decision record (Nygard ADR format).
**Metadata:** `target_entry_id` (what the stance is about), `motivation` (from W3C Web Annotation: `assessing`, `questioning`, `commenting`, `moderating`, `classifying`), `confidence_self_reported`, `revocability` enum.
**Training value:** **Critical for alignment** — without stance layer, the successor is a stylistic clone without a spine.
**Capture friction:** Medium. One-button capture (“mark stance”). Voice memo with a verb tag.

### Layer 4 — Phenomenal texture

**What:** Embodied context. Video, audio, biometrics, location, co-presence, physiological state concurrent with other layers.
**Typical types:** `media.egocentric_video`, `media.voice`, `bio.stream`, `location.track`.
**Media:** `video/mp4`, `audio/*`, sensor JSON streams (Open mHealth schemas), GPS traces.
**Metadata:** `device_id`, `sensor_modality`, `sample_rate_hz`, `colocated_entry_ids[]` (other entries captured in the same window), `effective_time_frame` (interval, not instant).
**Training value:** **Grounding signal.** Keeps lilDex from being a disembodied text predictor. Rarely trained on directly; used at inference time as retrieval context.
**Capture friction:** Highest. Requires hardware. Storage cost dominates the archive. Privacy hazard largest here.

### Layer 5 — Counterfactuals

**What:** Paths not taken. Explicitly rejected drafts, revoked commitments, abandoned branches, “I considered X and chose not to.” Decisions about what is *not* part of the operator.
**Typical types:** `counterfactual.rejected`, `counterfactual.revoked`, `counterfactual.abandoned`.
**Media:** usually text, often wrapping a pointer to the rejected entry.
**Metadata:** `alternative_to[]` (what this was the alternative to), `rejection_reason`, `retained_for` (audit / training-as-negative / provenance-only).
**Training value:** **Negative-signal and alignment.** Tells the model what the operator is *not*. Rare in other corpora — this is a differentiator.
**Capture friction:** Medium. Requires conscious authorship at the moment of rejection.

### Layer invariants

|Layer           |Required                   |Typical size  |Sign cadence|Anchor cadence|
|----------------|---------------------------|--------------|------------|--------------|
|1 Outputs       |yes                        |1 KB – 10 MB  |at publish  |daily batch   |
|2 Process       |yes                        |100 B – 100 KB|daily batch |daily batch   |
|3 Stance        |yes                        |200 B – 10 KB |at capture  |daily batch   |
|4 Phenomenal    |conditional (privacy-gated)|1 MB – 10 GB  |at seal     |weekly batch  |
|5 Counterfactual|yes                        |200 B – 10 KB |at capture  |daily batch   |

-----

## Part B — Universal entry schema

Every entry, regardless of layer, conforms to this schema. Layer-specific required fields are in Part E.

### B.1 — Identity fields

|Field           |Type                                                           |Required|Rationale                                                               |
|----------------|---------------------------------------------------------------|--------|------------------------------------------------------------------------|
|`entry_id`      |string, **CID v1, base32 lowercase**                           |yes     |Content-address. See below.                                             |
|`schema_version`|string, semver `"1.0.0"`                                       |yes     |Pinned at write time. Never mutated.                                    |
|`layer`         |enum `outputs | process | stance | phenomenal | counterfactual`|yes     |Determines Part E supplementary fields.                                 |
|`entry_type`    |string, dotted namespace                                       |yes     |e.g. `ai_session.turn`, `media.voice_memo`. Controlled vocab, versioned.|
|`media_type`    |string, RFC 6838 MIME                                          |yes     |e.g. `text/markdown; charset=utf-8`.                                    |

**`entry_id` — content-address decision: CID v1 / multicodec `dag-cbor` (0x71) or `raw` (0x55) / multihash `blake3` (0x1e) / 32-byte digest / multibase `base32` lowercase (prefix `b`).**

Comparison:

- **Git SHA-1**: broken (chosen-prefix collision at ~$45k as of 2020;  trivial by 2056). Rejected.
- **Raw SHA-256 / BLAKE3**: not self-describing. Reject — no migration path.
- **IPFS CID v1**: wraps a multihash with a multibase prefix, a version byte, and a content-type multicodec.  Self-describing, algorithm-agile, case-insensitive in base32, DNS-safe.

**BLAKE3 over SHA-256** because: 5–10× faster (≥3 GB/s single-thread on commodity),  same 128-bit collision / 256-bit preimage security,  parallel-tree structure supports verified streaming  (important for 10 GB video entries), mature in Rust/Go/Python/JS/C as of 2026. Caveat: not FIPS 140-3 approved.  If FIPS becomes a requirement, swap multihash code `0x1e` → `0x12` (sha2-256);  all other tooling unchanged.

Construction:

```
entry_id = CID( v1, codec=0x71|0x55, multihash( code=0x1e, length=0x20, BLAKE3(canonical_bytes) ) )
string form: "b" || base32_lower(binary_cid)   // ≈ 59 chars
```

The content hashed is the **canonical deterministic-CBOR encoding of the entry with the signature scope fields present but `signature`, `annotations`, `merkle_proof`, `anchor_references`, and `state_transitions` removed** (Part D.2).

### B.2 — Temporal fields

Time precision is **explicit**, not implied. Encoded with three parallel values per temporal attribute so readers can index without parsing EDTF.

|Field                     |Type                         |Required                                  |Notes                                                                                           |
|--------------------------|-----------------------------|------------------------------------------|------------------------------------------------------------------------------------------------|
|`timestamp_captured_utc`  |RFC 3339 datetime Z          |yes                                       |When the event happened. Epoch ms also stored for indexing.                                     |
|`timestamp_captured_edtf` |EDTF string (ISO 8601-2:2019)|yes                                       |Authoritative for imprecise/historical. E.g. `2015~`, `199X`, `2020-03/2020-05`.                |
|`time_precision`          |enum                         |yes                                       |`second | minute | hour | day | month | year | decade | century | range | unknown`              |
|`time_uncertain`          |bool                         |no, default false                         |Orthogonal to precision. Marks EDTF `?` modifier.                                               |
|`timestamp_ingested_utc`  |RFC 3339 datetime Z          |yes                                       |When the archive accepted the entry. Never equals `captured` except for real-time capture.      |
|`timestamp_anchored_utc`  |RFC 3339 datetime Z          |no                                        |Set when the entry’s batch is inscribed on a chain. Added post-signing (not in signature scope).|
|`timezone_local`          |IANA zone string             |no                                        |e.g. `America/New_York`. Captures lived-experience time.                                        |
|`time_precision_rationale`|string                       |no, required if `time_precision != second`|Why we’re imprecise.                                                                            |

### B.3 — Source fields

|Field              |Type  |Required         |Values                                                                      |
|-------------------|------|-----------------|----------------------------------------------------------------------------|
|`source_type`      |enum  |yes              |`direct_capture | derived | imported_legacy | external_received | synthetic`|
|`source_device`    |object|recommended      |`{ device_id, model, os, os_version, firmware }`                            |
|`source_app`       |object|recommended      |`{ app_id, name, version, build }`                                          |
|`source_session_id`|string|no               |Groups entries from a single application session.                           |
|`pre_genesis`      |bool  |no, default false|True for anything ingested before the genesis entry (Part H).               |

### B.4 — Content fields

**Principle: the entry record is *about* content; the content bytes live at `content_uri` in a content-addressed object store.** Inline only for small (<4 KB) text.

|Field               |Type                                             |Required|Rationale                                                                 |
|--------------------|-------------------------------------------------|--------|--------------------------------------------------------------------------|
|`content_uri`       |URI                                              |yes     |`cas://blake3/<multihash>` or `file://...` or inline `data:` URI          |
|`content_hash`      |object `{ algorithm, digest_hex, multihash_b32 }`|yes     |`algorithm` enum: `blake3 | sha2-256`. Both digest forms for redundancy.  |
|`content_size_bytes`|uint64                                           |yes     |                                                                          |
|`content_format`    |object                                           |yes     |`{ mime, charset?, encoding?, format_version?, representation_info_uri? }`|
|`content_inline`    |string (base64url)                               |no      |For bodies ≤ 4 KB. MUST equal decode of the bytes the hash covers.        |
|`content_language`  |string BCP 47                                    |no      |`en-US`, `und`.                                                           |

### B.5 — Context fields

|Field             |Type  |Required   |Notes                                                                                       |
|------------------|------|-----------|--------------------------------------------------------------------------------------------|
|`physical_context`|object|recommended|See below.                                                                                  |
|`cognitive_state` |enum  |recommended|`focused | flowing | scattered | fatigued | anxious | upbeat | numb | unknown`              |
|`capture_intent`  |enum  |yes        |`reference | reasoning_trace | stance | texture | counterfactual | administrative | unknown`|
|`social_context`  |object|no         |`{ alone: bool, present_people: [pseudonym], communication_mode }`                          |

`physical_context`:

```json
{
  "location": { "lat": 40.7128, "lon": -74.0060, "precision_m": 50, "geohash": "dr5r7p" },
  "venue_name": "home_office",
  "altitude_m": 15,
  "ambient": { "temp_c": 22, "light_lux": 450, "noise_db": 38 },
  "posture": "seated",
  "device_motion": "stationary"
}
```

All fields optional. Populate whatever sensors provide.

### B.6 — Relational fields

|Field            |Type      |Required              |Notes                                                                                                                                       |
|-----------------|----------|----------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
|`parent_entry_id`|entry_id  |no                    |Draft → artifact, reply → original.                                                                                                         |
|`session_entries`|[entry_id]|no                    |Ordered list of entries in a session (AI chat, writing session).                                                                            |
|`references`     |[object]  |no                    |`{ entry_id, rel_type }`. `rel_type` controlled vocab: `cites`, `derived_from`, `revision_of`, `replies_to`, `about`, `refutes`, `supports`.|
|`supersedes`     |entry_id  |no                    |Single predecessor. State machine forces `superseded` on target.                                                                            |
|`superseded_by`  |entry_id  |no, populated post-hoc|Mirror pointer. Not in signature scope (Part D.2).                                                                                          |

### B.7 — Derivation fields

Derivations (transcript, OCR, extracted text, embeddings) are either (a) their own entries with `source_type: derived` and `parent_entry_id` set, or (b) references on the origin entry. **Always record the method so the derivation is reproducible.**

```json
"derivations": {
  "transcript":   { "uri": "cas://blake3/...", "method": "whisper-large-v3-turbo@2025-01", "confidence": 0.93, "created_at": "...", "derivation_entry_id": "bafy..." },
  "ocr":          { "uri": "cas://...", "method": "tesseract-5.5.0+llama-ocr-3b@2026-02", "confidence": 0.88 },
  "extracted_text": { "uri": "cas://...", "method": "pdfplumber@0.11" },
  "embeddings":   [
    { "uri": "cas://...", "model": "bge-m3@2025-06", "dim": 1024, "chunks": 3 },
    { "uri": "cas://...", "model": "voyage-3-large@2026-01", "dim": 2048, "chunks": 3 }
  ]
}
```

### B.8 — Annotation fields

**Annotations are additive, never modify signed content, and are outside signature scope.** Each annotation is itself signable.

```json
"annotations": [
  {
    "annotation_id": "bafy...",
    "created_at": "2026-07-02T14:30:00Z",
    "author_key_id": "ARCHIVE-KID-ABCDEFGHIJKLMNOP",
    "kind": "tag | retrospective_note | correction | confidence",
    "body": "...",
    "signature": { ... }        // optional; recommended
  }
]
```

Tags are a flat namespace of lowercase hyphenated strings. Corrections do not alter original content; they point at it. Retrospective notes are operator-added context years later.

### B.9 — Cryptographic fields

Fields **in** signature scope:

- `entry_id`? No — entry_id is a function of canonical bytes including these fields, so entry_id is assigned *after* signing. Actually: we compute entry_id over the signed envelope (Part D.2).

|Field                |Type                                  |In signature scope             |Notes                                             |
|---------------------|--------------------------------------|-------------------------------|--------------------------------------------------|
|`signing_key_id`     |string, base32-nopad of truncated hash|yes                            |Short ID derived from both public keys (Part D.3).|
|`signature_algorithm`|const `"ed25519_mldsa65_hybrid_v1"`   |yes                            |                                                  |
|`signature`          |object `{ alg, kid, blob_b64url }`    |**no — excluded by definition**|                                                  |
|`merkle_proof`       |object                                |**no — added after batching**  |Part D.4.                                         |
|`anchor_references`  |[object]                              |**no — added after anchoring** |Part D.5.                                         |

### B.10 — Lifecycle state

```json
"state": "signed",
"state_transitions": [
  { "from": null, "to": "draft", "at": "2026-04-19T10:00:00Z", "actor": "device:mbp-dex" },
  { "from": "draft", "to": "signed", "at": "2026-04-19T10:00:05Z", "actor": "key:KID-..." },
  { "from": "signed", "to": "sealed", "at": "2026-04-19T10:00:06Z", "actor": "key:KID-..." },
  { "from": "sealed", "to": "anchored", "at": "2026-04-20T02:13:44Z", "actor": "anchor:btc:mainnet:892345:0" }
]
```

State and state_transitions are **outside signature scope**. The transition log is append-only and itself signed separately on each append (signatures stored within each transition record).

### B.11 — Full JSON Schema skeleton

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://nap.archive/schemas/entry/1.0.0.json",
  "title": "NAP Corpus Entry",
  "type": "object",
  "required": [
    "entry_id", "schema_version", "layer", "entry_type", "media_type",
    "timestamp_captured_utc", "timestamp_captured_edtf", "time_precision",
    "timestamp_ingested_utc", "source_type", "capture_intent",
    "content_uri", "content_hash", "content_size_bytes", "content_format",
    "signing_key_id", "signature_algorithm", "signature", "state"
  ],
  "properties": {
    "entry_id":               { "type": "string", "pattern": "^b[a-z2-7]{58,}$" },
    "schema_version":         { "type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$" },
    "layer":                  { "enum": ["outputs","process","stance","phenomenal","counterfactual"] },
    "entry_type":             { "type": "string", "pattern": "^[a-z][a-z0-9_]*(\\.[a-z][a-z0-9_]*)*$" },
    "media_type":             { "type": "string" },

    "timestamp_captured_utc": { "type": "string", "format": "date-time" },
    "timestamp_captured_edtf":{ "type": "string" },
    "time_precision":         { "enum": ["second","minute","hour","day","month","year","decade","century","range","unknown"] },
    "time_uncertain":         { "type": "boolean", "default": false },
    "timestamp_ingested_utc": { "type": "string", "format": "date-time" },
    "timestamp_anchored_utc": { "type": "string", "format": "date-time" },
    "timezone_local":         { "type": "string" },

    "source_type":            { "enum": ["direct_capture","derived","imported_legacy","external_received","synthetic"] },
    "source_device":          { "type": "object" },
    "source_app":             { "type": "object" },
    "source_session_id":      { "type": "string" },
    "pre_genesis":            { "type": "boolean", "default": false },

    "content_uri":            { "type": "string", "format": "uri" },
    "content_hash":           {
      "type": "object",
      "required": ["algorithm","digest_hex"],
      "properties": {
        "algorithm":  { "enum": ["blake3","sha2-256"] },
        "digest_hex": { "type": "string", "pattern": "^[0-9a-f]{64}$" },
        "multihash_b32": { "type": "string" }
      }
    },
    "content_size_bytes":     { "type": "integer", "minimum": 0 },
    "content_format":         { "type": "object", "required": ["mime"] },
    "content_inline":         { "type": "string", "contentEncoding": "base64url" },
    "content_language":       { "type": "string" },

    "physical_context":       { "type": "object" },
    "cognitive_state":        { "enum": ["focused","flowing","scattered","fatigued","anxious","upbeat","numb","unknown"] },
    "capture_intent":         { "enum": ["reference","reasoning_trace","stance","texture","counterfactual","administrative","unknown"] },
    "social_context":         { "type": "object" },

    "parent_entry_id":        { "type": "string" },
    "session_entries":        { "type": "array", "items": { "type": "string" } },
    "references":             { "type": "array", "items": {
        "type": "object",
        "required": ["entry_id","rel_type"],
        "properties": {
          "entry_id": { "type": "string" },
          "rel_type": { "enum": ["cites","derived_from","revision_of","replies_to","about","refutes","supports"] }
        }
    }},
    "supersedes":             { "type": "string" },
    "superseded_by":          { "type": "string" },

    "derivations":            { "type": "object" },

    "annotations":            { "type": "array" },

    "signing_key_id":         { "type": "string" },
    "signature_algorithm":    { "const": "ed25519_mldsa65_hybrid_v1" },
    "signature":              {
      "type": "object",
      "required": ["alg","kid","blob_b64url"],
      "properties": {
        "alg":          { "const": "ed25519_mldsa65_hybrid_v1" },
        "kid":          { "type": "string" },
        "blob_b64url":  { "type": "string" },
        "canonical_form": { "const": "jcs-rfc8785" }
      }
    },
    "merkle_proof":           { "type": "object" },
    "anchor_references":      { "type": "array" },

    "state":                  { "enum": ["draft","signed","sealed","anchored","superseded","archived_cold"] },
    "state_transitions":      { "type": "array" },

    "layer_payload":          { "type": "object", "description": "layer-specific fields, see Part E" }
  },
  "additionalProperties": false
}
```

### B.12 — Example: minimal outputs-layer entry

```json
{
  "entry_id": "bafyr4ihbvk7tq3z5kq2p4kqhqkx7qhsq5qh7sqhk5qhqsk5qhqsk5qhqsk5q",
  "schema_version": "1.0.0",
  "layer": "outputs",
  "entry_type": "document.final",
  "media_type": "text/markdown; charset=utf-8",
  "timestamp_captured_utc": "2026-04-19T14:22:05Z",
  "timestamp_captured_edtf": "2026-04-19T14:22:05Z",
  "time_precision": "second",
  "timestamp_ingested_utc": "2026-04-19T14:22:06Z",
  "timezone_local": "America/New_York",
  "source_type": "direct_capture",
  "source_device": { "device_id": "mbp-dex-01", "model": "MacBookPro18,3", "os": "macOS", "os_version": "26.3" },
  "source_app": { "app_id": "obsidian", "name": "Obsidian", "version": "1.9.4" },
  "content_uri": "cas://blake3/1e2044f8c3a9...",
  "content_hash": { "algorithm": "blake3", "digest_hex": "44f8c3a9...", "multihash_b32": "uhcqets..." },
  "content_size_bytes": 3142,
  "content_format": { "mime": "text/markdown", "charset": "utf-8" },
  "content_language": "en",
  "cognitive_state": "focused",
  "capture_intent": "reference",
  "signing_key_id": "ARCHIVE-KID-ABCDEFGHIJKLMNOP",
  "signature_algorithm": "ed25519_mldsa65_hybrid_v1",
  "signature": {
    "alg": "ed25519_mldsa65_hybrid_v1",
    "kid": "ARCHIVE-KID-ABCDEFGHIJKLMNOP",
    "blob_b64url": "SFNHMQAB...<3383 bytes base64url>...",
    "canonical_form": "jcs-rfc8785"
  },
  "state": "signed",
  "state_transitions": [
    { "from": null, "to": "draft", "at": "2026-04-19T14:22:05Z", "actor": "device:mbp-dex-01" },
    { "from": "draft", "to": "signed", "at": "2026-04-19T14:22:06Z", "actor": "key:ARCHIVE-KID-ABCDEFGHIJKLMNOP" }
  ]
}
```

-----

## Part C — Entry lifecycle states

Six states. Transitions are **monotone except for `superseded`** (which is retrospectively applied to an already-anchored predecessor when a successor exists).

### C.1 — State definitions

**draft**

- Invariants: entry exists on the capturing device. No signature. `entry_id` is provisional (recomputed at signing).
- Required metadata: all of Part B §B.1–B.5 except `signature` and `entry_id`.
- Allowed transitions: → `signed`, → (delete, no state record).
- Purpose: local scratchpad. Never leaves the capturing device.

**signed**

- Invariants: signature over canonical bytes is valid. `entry_id` is assigned and immutable. Content bytes exist in local CAS.
- Required metadata: full Part B §B.1–B.10 plus `signature`.
- Allowed transitions: → `sealed`, → `superseded` (rare — pre-seal supersession).
- Purpose: commits the entry’s identity. Content and metadata are now immutable.

**sealed**

- Invariants: entry has been replicated to ≥ 2 archive locations (e.g. primary drive + Hetzner + offline backup — see Track 3). Leaf hash computed and queued for next batch.
- Required metadata: `leaf_hash` populated; `batch_id` assigned.
- Allowed transitions: → `anchored`, → `superseded`.
- Purpose: durability checkpoint. Sealed entries survive single-device loss.

**anchored**

- Invariants: entry’s leaf is in a Merkle tree whose root was inscribed on at least one chain with ≥ 6 confirmations (BTC) or finality (ETH). `merkle_proof` and ≥ 1 `anchor_references` populated.
- Required metadata: `merkle_proof`, `anchor_references[]`, `timestamp_anchored_utc`.
- Allowed transitions: → `superseded`, → `archived_cold`.
- Purpose: **non-repudiable existence proof**. The entry existed no later than the anchor block’s timestamp.

**superseded**

- Invariants: a different entry with `supersedes = this_entry_id` exists and is itself ≥ `signed`. Mirror pointer `superseded_by` populated (outside signature scope).
- Required metadata: `superseded_by`.
- Allowed transitions: → `archived_cold`.
- Purpose: logical retirement. Original bytes preserved; readers by default follow the forward pointer. **Supersession does not delete and does not lie about history** — the original anchor proof remains valid.

**archived_cold**

- Invariants: entry is on offline media (optical, tape, offline drives). Still verifiable but not indexed for live query.
- Required metadata: `cold_storage_manifest_uri`.
- Allowed transitions: → `anchored` (re-warmed).
- Purpose: cost management for old/rarely-accessed phenomenal-layer media.

### C.2 — Transition diagram

```
           +---------+    sign     +---------+   replicate   +---------+
  create → |  draft  | ──────────► | signed  | ────────────► | sealed  |
           +---------+             +---------+               +---------+
                                      │  ▲                       │
                                      │  │  (never — signed      │ batch +
                                      │  │   is terminal for     │ anchor
                                      │  │   content immutability)│
                                      ▼  │                       ▼
                                   (delete pre-sign)          +----------+
                                                              | anchored |
                                                              +----------+
                                                                │      ▲
                                                                │      │ re-warm
                                                                ▼      │
        supersession  ┌────────────────────────────────┐     +------------+
        (any state    │       superseded               │◄────| archived_  |
        ≥ signed)     └────────────────────────────────┘     |   cold     |
                              │                              +------------+
                              └─────────────────────────────►     ▲
                                                                  │
                                                         cold-tier policy
```

### C.3 — Required sequencing

- `sealed` **must** be reached before `anchored` — anchoring an unreplicated entry creates a single-point-of-failure proof (chain commitment to bytes that may have already been lost).
- `superseded` is reachable from `signed`, `sealed`, or `anchored`. It is **not** reachable from `draft` (no identity yet) or `archived_cold` (must re-warm first).

-----

## Part D — Cryptographic binding

### D.1 — Canonical encoding choice

**Decision: JCS (RFC 8785) is the primary canonical form for signing.** Deterministic CBOR (RFC 8949 §4.2.1) is the optional binary mirror for large binary-heavy entries (phenomenal layer).

Rationale:

|Format                 |Human-readable        |Self-describing         |Binary native|2026 tooling                |Verdict          |
|-----------------------|----------------------|------------------------|-------------|----------------------------|-----------------|
|**JCS**                |**Excellent**         |Yes                     |No (base64)  |Mature                      |✅ Primary        |
|**Deterministic CBOR** |Poor (needs diag tool)|Yes                     |Yes          |Mature                      |✅ Optional mirror|
|Protobuf + strict rules|Poor                  |**No — schema required**|Yes          |Mature; canonical impls rare|❌                |
|Cap’n Proto            |Poor                  |No — schema required    |Yes          |Moderate                    |❌                |

JCS over CBOR for the *primary* because:

- A forensic reader in 2056 with nothing but a JSON parser and the spec can verify a signature. CBOR needs a CBOR library (STD 94 makes this likely survivable, but JSON is the more durable bet).
- Entries are inspected and debugged by humans routinely.
- The size penalty (~2× vs CBOR) is absorbed because large binary content lives in CAS, not in the signed record.

**Protobuf/Cap’n Proto rejected**: both require a schema to decode, making a standalone verifier impossible without preserving `.proto`/`.capnp` files forever. Google’s own documentation states protobuf is not canonical.

### D.2 — Signature scope — the exact rule

Given an entry record `E` (all of Part B), the **signed bytes** `S(E)` are:

```
S(E) = JCS( E  with these keys removed:
              entry_id,
              signature,
              merkle_proof,
              anchor_references,
              annotations,
              timestamp_anchored_utc,
              superseded_by,
              state,
              state_transitions )
```

Removed because:

- `entry_id` — derived from S(E), chicken-and-egg.
- `signature` — tautological.
- `merkle_proof`, `anchor_references`, `timestamp_anchored_utc` — added after signing.
- `annotations` — author may add years later; each annotation has its own signature.
- `superseded_by` — added when a successor is created.
- `state`, `state_transitions` — mutate over lifecycle; each transition has its own signature.

`entry_id` is then:

```
entry_id = CID_v1( codec=dag-cbor or raw, multihash=blake3-256(canonical_signed_envelope) )
canonical_signed_envelope = JCS( E ∪ { signature } with the post-signing keys still removed )
```

In other words: sign first, then the content-address covers both the signed payload and the signature itself. This means mutating the signature (or losing it) changes the `entry_id`.

### D.3 — Hybrid signature: Ed25519 + ML-DSA-65

**Scheme: `ed25519_mldsa65_hybrid_v1`** — concatenation with explicit domain separation, following the IETF LAMPS Composite-ML-DSA pattern.

**Message to sign (both algorithms see identical bytes):**

```
M' = "ARCHIVE-HYBRID-SIG-v1\x00"           // 22-byte domain tag
   || uint32_be(len(S(E)))                 // 4-byte length prefix
   || S(E)                                 // JCS canonical bytes
```

**Sign both independently**:

- `ed_sig    = Ed25519.Sign(ed_sk, M')`                       → 64 B (deterministic, RFC 8032)
- `mldsa_sig = ML_DSA_65.Sign_det(mldsa_sk, M', rnd=0^32)`    → 3,309 B (FIPS 204, deterministic mode)

**Signature blob (3,383 bytes fixed):**

```
Offset  Len    Field
0x0000    4    magic              = "HSG1" (0x48 53 47 31)
0x0004    2    version            = 0x0001 (big-endian u16)
0x0006    2    alg_id             = 0x0001 (ed25519+mldsa65)
0x0008   64    ed25519_sig        = R(32) || S(32)
0x0048 3309    mldsa65_sig
0x0D45   10    reserved           = zero
Total:  3383
```

**Public-key blob (1,990 bytes):**

```
Offset  Len    Field
0x0000    4    magic              = "HPK1"
0x0004    2    version            = 0x0001
0x0006    2    alg_id             = 0x0001
0x0008   32    ed25519_pk
0x0028 1952    mldsa65_pk
Total:  1990
```

**Key ID derivation:**

```
key_id_full    = SHA-256( "ed25519_mldsa65_hybrid_v1\x00" || ed25519_pk(32) || mldsa65_pk(1952) )
signing_key_id = "ARCHIVE-KID-" || base32_nopad( key_id_full[0:10] )   // 16-char tail
```

**Verification** (AND combiner — both must pass):

```python
def verify(pk_blob, sig_blob, S_E):
    M_prime = b"ARCHIVE-HYBRID-SIG-v1\x00" + len(S_E).to_bytes(4,"big") + S_E
    assert sig_blob[0:4] == b"HSG1" and sig_blob[4:6] == b"\x00\x01"
    ok1 = ed25519.verify(pk_blob.ed, M_prime, sig_blob[8:72])
    ok2 = mldsa65.verify(pk_blob.mldsa, M_prime, sig_blob[72:72+3309])
    return ok1 and ok2
```

Why hybrid:

- **Quantum**: a CRQC breaks Ed25519 via Shor’s. ML-DSA-65 is lattice-based and believed quantum-resistant. Defense against *harvest-signatures-now, forge-later*.
- **Lattice novelty hedge**: ML-DSA is ~7 years old as of 2026. A surprise break would be catastrophic without Ed25519 fallback.
- **Implementation hedge**: a bug in one library doesn’t compromise the other.

### D.4 — Merkle tree construction

**Per RFC 6962 §2.1** with archive-specific leaf domain tag.

**Leaf input:**

```
leaf_bytes = "ARCHIVE-LEAF-v1\x00" || entry_id_binary(36 B) || SHA-256( signed_envelope_bytes )
leaf_hash  = SHA-256( 0x00 || leaf_bytes )     // RFC 6962 leaf prefix
```

**Internal node:**

```
internal_hash = SHA-256( 0x01 || left_child_hash || right_child_hash )
```

The `0x00`/`0x01` prefixes prevent second-preimage attacks that treat an internal hash’s preimage as a fake leaf.

**Batch size**: daily anchor cadence, one batch per 24 h, unbounded N. At 10–100 entries/day, proof size is 7–14 hashes × 32 B = 224–448 B — negligible. A “flush now” override produces a single-leaf batch (proof = 0 siblings) for operator-critical entries.

**Audit path**: RFC 6962 §2.1.1. A list of sibling hashes with explicit direction markers, leaf → root.

**Proof format** (stored in `merkle_proof` field of the entry *after* anchoring):

```json
{
  "proof_version": "merkle-rfc6962-v1",
  "hash_algorithm": "SHA-256",
  "leaf_domain_tag": "ARCHIVE-LEAF-v1",
  "leaf_hash_hex": "a3f5...e21c",
  "leaf_index": 42,
  "tree_size": 128,
  "audit_path": [
    { "direction": "right", "hash_hex": "9c4e..." },
    { "direction": "right", "hash_hex": "5a11..." },
    { "direction": "left",  "hash_hex": "d7bb..." }
  ],
  "batch_root_hex": "4b7c...f9d0",
  "batch_id": "batch-2026-04-19",
  "anchor_ref_ids": ["anchor:btc:mainnet:892345:0"]
}
```

### D.5 — Anchor event record schema

Anchor events are themselves corpus entries, `layer = outputs`, `entry_type = anchor.event`, with the payload below.

```json
{
  "$id": "https://nap.archive/schemas/anchor_event.1.0.0.json",
  "type": "object",
  "required": [
    "anchor_id","anchor_version","chain_id","network",
    "anchor_method","merkle_root_hex","merkle_algorithm",
    "batch_id","entries_included_count","tree_size",
    "anchored_at","confirmations_at_record"
  ],
  "properties": {
    "anchor_id":               { "type": "string", "pattern": "^anchor:(btc|eth|ots):[a-z]+:[0-9]+:[0-9]+$" },
    "anchor_version":          { "const": "anchor-v1" },
    "chain_id":                { "enum": ["btc","eth","ots"] },
    "network":                 { "enum": ["mainnet","testnet","signet","sepolia"] },
    "block_height":            { "type": "integer", "minimum": 0 },
    "block_hash_hex":          { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "block_time_unix":         { "type": "integer" },
    "tx_id_hex":               { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "tx_index_in_block":       { "type": "integer" },
    "output_index":            { "type": "integer" },
    "anchor_method":           { "enum": ["btc_op_return","btc_taproot_commit","btc_ots_calendar","eth_event_log","eth_calldata"] },
    "merkle_root_hex":         { "type": "string", "pattern": "^[0-9a-f]{64}$" },
    "merkle_algorithm":        { "const": "SHA-256-RFC6962" },
    "merkle_leaf_domain_tag":  { "const": "ARCHIVE-LEAF-v1" },
    "batch_id":                { "type": "string" },
    "entries_included_count":  { "type": "integer", "minimum": 1 },
    "tree_size":               { "type": "integer", "minimum": 1 },
    "anchored_at":             { "type": "string", "format": "date-time" },
    "confirmations_at_record": { "type": "integer", "minimum": 0 },
    "ots_proof_uri":           { "type": "string", "format": "uri" }
  }
}
```

**Anchoring strategy**: primary = OpenTimestamps (free, Bitcoin-backed, calendar aggregator); secondary = self-funded BTC OP_RETURN (direct, ~$0.15 median in 2026); tertiary = Ethereum event log via `emit Anchor(bytes32 root, uint64 batchId)` (~$0.15–0.50). Record **multiple anchor events per batch** when possible. Chain redundancy is the long-tail survival bet.

### D.6 — Four-step verification procedure

Given an entry `E`, its signed envelope, its `merkle_proof`, and an `anchor_event` record, a verifier in year Y (Y ≤ 2056) runs:

```python
def verify_entry(E, pk_blob, anchor_event, chain_client):
    # Step 1 — signature valid over canonical bytes
    S_E = jcs_canonicalize(strip_post_signing_fields(E))
    sig_blob = b64url_decode(E["signature"]["blob_b64url"])
    M_prime = b"ARCHIVE-HYBRID-SIG-v1\x00" + len(S_E).to_bytes(4,"big") + S_E
    assert ed25519.verify(pk_blob.ed, M_prime, sig_blob[8:72])
    assert mldsa65.verify(pk_blob.mldsa, M_prime, sig_blob[72:3381])

    # Step 2 — Merkle inclusion to batch root
    leaf_bytes = b"ARCHIVE-LEAF-v1\x00" + entry_id_binary(E["entry_id"]) \
                 + sha256(signed_envelope_bytes(E))
    h = sha256(b"\x00" + leaf_bytes)
    for step in E["merkle_proof"]["audit_path"]:
        sib = bytes.fromhex(step["hash_hex"])
        h = sha256(b"\x01" + (sib + h if step["direction"] == "left" else h + sib))
    assert h.hex() == E["merkle_proof"]["batch_root_hex"]
    assert E["merkle_proof"]["batch_root_hex"] == anchor_event["merkle_root_hex"]

    # Step 3 — batch root inscribed at named tx in named block
    tx = chain_client.get_tx(anchor_event["tx_id_hex"])
    if anchor_event["anchor_method"] == "btc_op_return":
        payload = tx.outputs[anchor_event["output_index"]].op_return_payload()
        assert anchor_event["merkle_root_hex"] in payload.hex()
    elif anchor_event["anchor_method"] == "eth_event_log":
        log = chain_client.get_receipt(anchor_event["tx_id_hex"]).logs[anchor_event["output_index"]]
        assert log.topics[0] == keccak256(b"Anchor(bytes32,uint64)")
        assert log.data[0:32].hex() == anchor_event["merkle_root_hex"]
    elif anchor_event["anchor_method"] == "btc_ots_calendar":
        assert ots_verify_file(anchor_event["ots_proof_uri"],
                               anchor_event["merkle_root_hex"], tx)

    # Step 4 — block is in canonical chain
    header = chain_client.get_header(anchor_event["block_height"])
    assert header.hash_hex == anchor_event["block_hash_hex"]
    if anchor_event["chain_id"] == "btc":
        assert chain_client.validate_pow_chain_to(anchor_event["block_height"])
        assert chain_client.tip_height() - anchor_event["block_height"] >= 100  # archival depth
    elif anchor_event["chain_id"] == "eth":
        assert chain_client.is_finalized(header.hash_hex)

    return True   # entry existed no later than header.time, signed by pk_blob's operator
```

All four must pass. Failure at any step → reject.

-----

## Part E — Special entry types

Each type below adds a `layer_payload` block on top of the universal schema.

### E.1 — AI session transcript turn

`entry_type`: `ai_session.turn`. `layer`: `process`.

```json
"layer_payload": {
  "session": {
    "session_id": "claude-2026-04-19T14:00:00Z-01",
    "provider": "anthropic",
    "model_id": "claude-sonnet-4.7",
    "model_version": "2026-03-12",
    "system_prompt_hash": "blake3:..."
  },
  "turn_index": 7,
  "role": "assistant",          // user | assistant | system | tool
  "content_blocks": [
    { "type": "text", "text": "..." },
    { "type": "tool_use", "tool_name": "web_fetch", "tool_input": {...}, "tool_use_id": "tu_01" },
    { "type": "tool_result", "tool_use_id": "tu_01", "content": "...", "is_error": false }
  ],
  "usage": { "input_tokens": 1422, "output_tokens": 318 },
  "turn_timestamp_utc": "2026-04-19T14:03:22Z"
}
```

Each turn is a **separate entry**, linked via `session_entries` on a session-root entry of type `ai_session.root`. This lets individual turns be anchored, referenced, and quoted without re-materialising the whole session.

### E.2 — Voice memo

`entry_type`: `media.voice_memo`. `layer`: usually `process` or `stance`; `phenomenal` if biometric context included.

```json
"layer_payload": {
  "audio": {
    "duration_s": 147.3,
    "sample_rate_hz": 48000,
    "channels": 1,
    "codec": "opus",
    "bitrate_bps": 32000
  },
  "affect_markers": [
    { "t_s": 12.4, "kind": "laugh" },
    { "t_s": 45.1, "kind": "pause_long", "duration_s": 2.8 },
    { "t_s": 88.0, "kind": "emphasis" },
    { "t_s": 102.7, "kind": "uncertain" }
  ],
  "transcripts": [
    {
      "transcript_entry_id": "bafy...",
      "method": "whisper-large-v3-turbo@2025-01",
      "confidence": 0.94,
      "created_at": "2026-04-19T14:22:10Z"
    },
    {
      "transcript_entry_id": "bafy...",
      "method": "operator-retranscription",
      "confidence": 1.00,
      "created_at": "2028-11-02T09:00:00Z",
      "notes": "Corrected names Whisper mangled."
    }
  ]
}
```

Multiple transcripts over time is explicit. The original audio is immutable; transcripts accrete. Each transcript is itself a corpus entry with `source_type: derived`.

### E.3 — Letter to successor

`entry_type`: `letter.to_successor`. `layer`: `stance`.

```json
"layer_payload": {
  "addressed_to_successor": true,
  "intended_use": "training",          // training | contemplation_only | both
  "readable_from_year": 2040,          // optional embargo
  "tone": "instructive",
  "topic_tags": ["values","work-ethic","relationship-to-work"]
}
```

`intended_use: contemplation_only` is a training-time filter flag. The training pipeline MUST exclude entries where this flag is set. Enforce at two points: (a) at corpus-to-training-set projection, (b) as a retrieval-context filter during inference. See Track 5 for how lilDex honours this.

### E.4 — Anchor event record

`entry_type`: `anchor.event`. `layer`: `outputs`. Payload is the anchor schema from Part D.5 placed under `layer_payload`.

### E.5 — Audit event (from Track 3)

`entry_type`: `audit.event`. `layer`: `outputs`.

```json
"layer_payload": {
  "claim": {
    "node_id": "hetzner-primary-01",
    "claim_type": "holds_entry_set",
    "claim_entry_ids_merkle_root": "blake3:...",
    "claim_entry_count": 147823
  },
  "auditors": [
    { "node_id": "offline-vault-01", "attestation_sig_b64url": "..." },
    { "node_id": "family-backup-03", "attestation_sig_b64url": "..." }
  ],
  "result": "verified",        // verified | partial | failed
  "failure_details": null,
  "audit_protocol": "nap-track3-audit-v1",
  "audited_at": "2026-04-19T12:00:00Z"
}
```

### E.6 — Media with embodiment context

`entry_type`: `media.egocentric_video` | `media.body_stream`. `layer`: `phenomenal`.

```json
"layer_payload": {
  "media": {
    "duration_s": 3610,
    "codec": "h.265",
    "resolution": "1920x1080",
    "fps": 30,
    "container": "mp4"
  },
  "biometric_streams": [
    {
      "modality": "heart_rate",
      "uri": "cas://blake3/...",
      "sample_rate_hz": 1,
      "schema": "open_mhealth.heart-rate.2.0",
      "effective_time_frame": { "start": "...", "end": "..." }
    },
    {
      "modality": "accelerometer_3axis",
      "uri": "cas://blake3/...",
      "sample_rate_hz": 50,
      "schema": "open_mhealth.acceleration.1.0"
    },
    {
      "modality": "gps_track",
      "uri": "cas://blake3/...",
      "sample_rate_hz": 1
    }
  ],
  "colocated_entry_ids": ["bafy...","bafy..."],
  "privacy_gate": {
    "contains_third_parties": true,
    "consent_obtained": false,
    "access": "operator_only_until_2056"
  }
}
```

Phenomenal-layer entries often have **multiple content streams** (video + several sensor streams). Each stream is its own CAS object; the entry record binds them into one temporally-coherent event.

-----

## Part F — Query and retrieval

### F.1 — Index topology

- **Archive of truth**: content-addressed blob store on disk (`cas://blake3/<multihash>`). Sharded 2-level by first 4 hex chars. Immutable.
- **Entry records**: signed JCS envelopes stored as blobs in the same CAS, plus a copy as JSON files under `archive/entries/<year>/<month>/<entry_id>.json` for human inspection.
- **Live index**: single SQLite DB (`nap.db`) — rebuildable from CAS.
- **Vector index**: USearch single-file (`nap.hnsw`) — rebuildable from SQLite + embedding CAS objects.
- **Anchor data**: `archive/anchors/<anchor_id>.json` + optional `.ots` file.

### F.2 — SQLite schema

```sql
PRAGMA journal_mode = WAL;
PRAGMA foreign_keys = ON;
PRAGMA synchronous = NORMAL;

CREATE TABLE entries (
  entry_id              TEXT    PRIMARY KEY,
  rowid_int             INTEGER UNIQUE NOT NULL,         -- for FTS external content
  schema_version        TEXT    NOT NULL,
  layer                 TEXT    NOT NULL,
  entry_type            TEXT    NOT NULL,
  media_type            TEXT    NOT NULL,
  timestamp_captured_ms INTEGER NOT NULL,
  timestamp_captured_edtf TEXT  NOT NULL,
  time_precision        TEXT    NOT NULL,
  timestamp_ingested_ms INTEGER NOT NULL,
  timestamp_anchored_ms INTEGER,
  source_type           TEXT    NOT NULL,
  capture_intent        TEXT    NOT NULL,
  cognitive_state       TEXT,
  content_uri           TEXT    NOT NULL,
  content_hash_hex      TEXT    NOT NULL,
  content_size_bytes    INTEGER NOT NULL,
  parent_entry_id       TEXT    REFERENCES entries(entry_id),
  supersedes            TEXT    REFERENCES entries(entry_id),
  superseded_by         TEXT    REFERENCES entries(entry_id),
  signing_key_id        TEXT    NOT NULL,
  state                 TEXT    NOT NULL,
  lat                   REAL,
  lon                   REAL,
  geohash               TEXT,
  pre_genesis           INTEGER NOT NULL DEFAULT 0,
  envelope_json         TEXT    NOT NULL                 -- full record, as JCS
) STRICT;

CREATE INDEX idx_entries_layer_time    ON entries(layer, timestamp_captured_ms);
CREATE INDEX idx_entries_type_time     ON entries(entry_type, timestamp_captured_ms);
CREATE INDEX idx_entries_parent        ON entries(parent_entry_id);
CREATE INDEX idx_entries_supersedes    ON entries(supersedes);
CREATE INDEX idx_entries_state         ON entries(state);
CREATE INDEX idx_entries_geohash       ON entries(geohash);
CREATE INDEX idx_entries_content_hash  ON entries(content_hash_hex);

CREATE TABLE tags (
  entry_id TEXT NOT NULL REFERENCES entries(entry_id) ON DELETE CASCADE,
  tag      TEXT NOT NULL COLLATE NOCASE,
  PRIMARY KEY (entry_id, tag)
) WITHOUT ROWID, STRICT;
CREATE INDEX idx_tags_tag ON tags(tag, entry_id);

CREATE TABLE links (
  src_entry_id TEXT NOT NULL REFERENCES entries(entry_id) ON DELETE CASCADE,
  rel_type     TEXT NOT NULL,
  dst_entry_id TEXT NOT NULL,
  PRIMARY KEY (src_entry_id, rel_type, dst_entry_id)
) WITHOUT ROWID, STRICT;
CREATE INDEX idx_links_dst ON links(dst_entry_id, rel_type);

CREATE TABLE entry_text (
  entry_id       TEXT PRIMARY KEY REFERENCES entries(entry_id) ON DELETE CASCADE,
  rowid_int      INTEGER UNIQUE NOT NULL,
  title          TEXT,
  extracted_text TEXT,
  tags_denorm    TEXT
) STRICT;

CREATE VIRTUAL TABLE fts_entries USING fts5(
  title, extracted_text, tags,
  content       = 'entry_text',
  content_rowid = 'rowid_int',
  tokenize      = 'porter unicode61 remove_diacritics 2',
  prefix        = '2 3 4'
);

CREATE VIRTUAL TABLE fts_entries_tri USING fts5(
  extracted_text,
  content       = 'entry_text',
  content_rowid = 'rowid_int',
  tokenize      = 'trigram',
  detail        = 'none'
);

CREATE TABLE embeddings_meta (
  entry_id         TEXT NOT NULL REFERENCES entries(entry_id) ON DELETE CASCADE,
  model            TEXT NOT NULL,
  dim              INTEGER NOT NULL,
  vector_store_id  INTEGER NOT NULL,
  vector_store_uri TEXT NOT NULL,
  chunk_ix         INTEGER NOT NULL DEFAULT 0,
  created_at_ms    INTEGER NOT NULL,
  PRIMARY KEY (entry_id, model, chunk_ix)
) STRICT;
CREATE UNIQUE INDEX idx_emb_store_id ON embeddings_meta(model, vector_store_id);

CREATE TABLE anchors (
  anchor_id      TEXT    PRIMARY KEY,
  chain_id       TEXT    NOT NULL,
  network        TEXT    NOT NULL,
  block_height   INTEGER,
  block_hash_hex TEXT,
  tx_id_hex      TEXT,
  merkle_root_hex TEXT   NOT NULL,
  inscribed_at_ms INTEGER NOT NULL,
  confirmed_at_ms INTEGER,
  proof_uri      TEXT,
  manifest_uri   TEXT    NOT NULL
) STRICT;
CREATE INDEX idx_anchors_chain_height ON anchors(chain_id, block_height);

CREATE TABLE entry_anchors (
  entry_id    TEXT NOT NULL REFERENCES entries(entry_id) ON DELETE CASCADE,
  anchor_id   TEXT NOT NULL REFERENCES anchors(anchor_id) ON DELETE CASCADE,
  leaf_index  INTEGER NOT NULL,
  audit_path_json TEXT NOT NULL,
  PRIMARY KEY (entry_id, anchor_id)
) WITHOUT ROWID, STRICT;

CREATE TABLE state_transitions (
  transition_id INTEGER PRIMARY KEY AUTOINCREMENT,
  entry_id      TEXT    NOT NULL REFERENCES entries(entry_id) ON DELETE CASCADE,
  from_state    TEXT,
  to_state      TEXT    NOT NULL,
  at_ms         INTEGER NOT NULL,
  actor         TEXT,
  reason        TEXT,
  sig_b64url    TEXT
) STRICT;
CREATE INDEX idx_trans_entry ON state_transitions(entry_id, at_ms);

CREATE TABLE schema_migrations (
  from_version    TEXT PRIMARY KEY,
  to_version      TEXT NOT NULL,
  migration_entry_id TEXT NOT NULL REFERENCES entries(entry_id),
  applied_at_ms   INTEGER NOT NULL
) STRICT;
```

### F.3 — Vector index

USearch single-file index, one file per embedding model:

- `nap.bge-m3.hnsw` — BGE-M3 (1024-d), primary semantic index
- `nap.voyage-3-large.hnsw` — optional second-opinion index

Parameters (1M–10M vectors, 1024-d):

- **M = 32**
- **ef_construction = 200**
- **ef_search = 64–128** (tune per query)
- **quantization = int8** (~2–4× memory savings, <1% recall loss)

Expected: 0.95 recall@10 at 300–600 µs/query single-thread; 10k–50k QPS multi-thread.

### F.4 — Query patterns

**1. Time range + tag:**

```sql
SELECT e.entry_id, e.entry_type, e.timestamp_captured_ms
FROM entries e JOIN tags t ON t.entry_id = e.entry_id
WHERE t.tag = ?tag
  AND e.timestamp_captured_ms BETWEEN ?from AND ?to
  AND e.state IN ('signed','sealed','anchored')
ORDER BY e.timestamp_captured_ms DESC;
```

**2. Semantic similar + layer filter:**

```sql
WITH hits AS (SELECT * FROM vec_search(?query_vec, 200, 128))
SELECT e.entry_id, h.distance
FROM hits h JOIN entries e ON e.entry_id = h.entry_id
WHERE e.layer = ?layer AND e.state = 'anchored'
ORDER BY h.distance LIMIT 10;
```

**3. Full-text (BM25) + source filter:**

```sql
SELECT e.entry_id,
       snippet(fts_entries, 1, '<b>','</b>',' … ', 16) AS excerpt,
       bm25(fts_entries, 2.0, 1.0, 0.5) AS score
FROM fts_entries f
JOIN entry_text x ON x.rowid_int = f.rowid
JOIN entries    e ON e.entry_id  = x.entry_id
WHERE fts_entries MATCH ?q AND e.entry_type LIKE ?type_prefix
ORDER BY score LIMIT 20;
```

**4. Relational traversal (draft→artifact chain):**

```sql
WITH RECURSIVE chain(entry_id, parent_entry_id, depth) AS (
  SELECT entry_id, parent_entry_id, 0 FROM entries WHERE entry_id = ?start
  UNION ALL
  SELECT e.entry_id, e.parent_entry_id, c.depth+1
  FROM entries e JOIN chain c ON e.parent_entry_id = c.entry_id
  WHERE c.depth < 64
) SELECT * FROM chain;
```

**5. Hybrid (FTS × vector, reciprocal rank fusion k=60):**

```sql
WITH
 fts AS (SELECT x.entry_id AS eid, ROW_NUMBER() OVER (ORDER BY bm25(fts_entries)) r
         FROM fts_entries f JOIN entry_text x ON x.rowid_int = f.rowid
         WHERE fts_entries MATCH ?q LIMIT 200),
 vec AS (SELECT em.entry_id AS eid, ROW_NUMBER() OVER (ORDER BY v.distance) r
         FROM vec_search(?qvec, 200, 128) v
         JOIN embeddings_meta em ON em.vector_store_id = v.id
         WHERE em.model = ?model LIMIT 200)
SELECT COALESCE(f.eid, v.eid) eid,
       (CASE WHEN f.r IS NULL THEN 0 ELSE 1.0/(60+f.r) END) +
       (CASE WHEN v.r IS NULL THEN 0 ELSE 1.0/(60+v.r) END) rrf
FROM fts f FULL OUTER JOIN vec v ON v.eid = f.eid
ORDER BY rrf DESC LIMIT 20;
```

**6. Geographic:** bbox prefilter + inline Haversine (see research report) or R*Tree virtual table for heavy geo workloads.

### F.5 — Reindex protocol

Rebuild `nap.db` + `nap.*.hnsw` from CAS alone:

```
1. Walk archive/entries/**.json
2. For each entry file:
     a. Load JCS envelope; strip post-signing fields; recompute S(E); verify signature
     b. Recompute entry_id; assert match
     c. Fetch content_uri bytes; assert hash match
     d. INSERT into entries, entry_text, tags, links
     e. If embeddings CAS objects exist: load → HNSW.add
3. Walk archive/anchors/*.json → anchors + entry_anchors
4. Walk archive/transitions/*.jsonl → state_transitions
5. INSERT INTO fts_entries(fts_entries) VALUES('rebuild'); (same for tri)
6. HNSW.save()
```

**Timing (single-threaded, NVMe, no re-embedding):**

|Entries|Duration|
|-------|--------|
|100 K  |~40 s   |
|1 M    |~7 min  |
|10 M   |~70 min |

With re-embedding on CPU: add ~10 ms/doc. On GPU: ~1 ms/doc.

### F.6 — Query-time integrity envelope

Responses to external callers (including lilDex itself when running in restricted mode) may wrap entries in an envelope with optional proof components:

```json
{
  "version": "1",
  "entry": { ... full Part B record ... },
  "signer_pubkey_blob_b64url": "...",
  "merkle_proof": { ... },
  "anchor_event": { ... },
  "verification_hints": {
    "verify_order": ["content_hash","signature","merkle_proof","anchor"],
    "trust_roots": ["blockstream.info","mempool.space","local-btc-node"]
  }
}
```

The envelope is self-contained: the caller can run all four verification steps with no further archive access. Reserve this for entries leaving the trust boundary (Track 3 federation sync, external disclosures).

-----

## Part G — Schema evolution

**Principle: original signed bytes are eternal; readers adapt.**

### G.1 — Versioning

- Every entry carries `schema_version`. Pinned at write. **Never rewritten.**
- New entries use `schema_version = latest_known_at_write_time`.
- Readers support a **version window**: every reader ≥ schema_version `X` MUST read entries back to schema_version `X.ORIG`, where `X.ORIG` is the earliest schema declared compatible by the ingester spec.

### G.2 — Additive vs breaking

**Additive change (minor version bump, e.g. 1.0.0 → 1.1.0):**

- New optional fields.
- New enum values.
- New `entry_type` namespaces.
- New layer_payload shapes.

Old entries remain valid under new schema. Readers ignore unknown fields gracefully when marked `additionalProperties: true` at the new-field’s nesting level. Signature verification unchanged.

**Breaking change (major version bump, 1.x.y → 2.0.0):**

- Field removed or semantically redefined.
- Required field added.
- Canonicalization rule changed.

Breaking changes require a **migration record** (see G.3) and **do not modify existing entries.** Old entries keep `schema_version: 1.x.y`, keep their signatures, keep their anchors.

### G.3 — Migration records

A migration is itself a corpus entry, `entry_type: schema.migration`, `layer: outputs`. Signed by the operator.

```json
"layer_payload": {
  "from_version": "1.3.2",
  "to_version": "2.0.0",
  "rationale": "Deprecated cognitive_state enum; new 'affect_vector' 4-tuple replaces it.",
  "field_changes": [
    { "op": "remove", "path": "/cognitive_state", "in_version": "2.0.0" },
    { "op": "add",    "path": "/affect_vector",   "type": "object" }
  ],
  "upcast_rule_uri": "cas://blake3/...",
  "downcast_rule_uri": "cas://blake3/...",
  "effective_from_utc": "2030-01-01T00:00:00Z"
}
```

The upcast rule is executable code (a pure function from `v1-entry → v2-entry`) stored in CAS. A reader at v2 can upcast v1 entries on the fly for query-time normalisation.

### G.4 — Ingester compatibility

A 2026 ingester writing v1.0.0 entries must be readable by a 2045 verifier knowing only the v1.0.0 schema. Guarantees:

- **Canonical form is JCS (RFC 8785)** — defined in perpetuity by an RFC.
- **Signature algorithm tag `ed25519_mldsa65_hybrid_v1`** — immutable. If we ever rotate to `v2` (e.g., ML-DSA-87 + Ed448), old entries keep `v1` and verifiers implement both.
- **Hash algorithm is in multihash code** — verifiers decode the code, not a hardcoded assumption.
- **Schema JSON document is itself a corpus entry** — stored at a well-known content-address, anchored. Verifier fetches schema by `schema_version`.

### G.5 — lilDex-era normalization

At query time, the retrieval layer upcasts all entries to the **current reader’s expected schema version** in memory, using the migration chain (v1.0.0 → v1.1.0 → … → vN.0.0). The **original signed bytes are never mutated** — they remain the source of truth for signature verification.

Two channels:

- **Canonical channel**: returns original bytes + proofs. Used for verification, disclosure, audit.
- **Normalized channel**: returns upcasted record. Used for training, RAG, UX.

A reader in 2056 who encounters schema_version 1.0.0 entries:

1. Fetch the 1.0.0 schema entry (content-addressed, still resolvable).
1. Fetch the chain of migration entries 1.0.0 → … → current.
1. Apply upcast rules for the normalized channel; serve original for canonical.

-----

## Part H — Bootstrap: initial corpus and genesis

### H.1 — Genesis entry

`entry_type: corpus.genesis`. `layer: outputs`. **Self-timestamped and self-signed.** No `parent_entry_id`.

```json
{
  "entry_id": "bafy...<computed after signing>...",
  "schema_version": "1.0.0",
  "layer": "outputs",
  "entry_type": "corpus.genesis",
  "media_type": "application/nap-genesis+json",
  "timestamp_captured_utc": "2026-04-19T00:00:00Z",
  "timestamp_captured_edtf": "2026-04-19T00:00:00Z",
  "time_precision": "second",
  "timestamp_ingested_utc": "2026-04-19T00:00:00Z",
  "source_type": "direct_capture",
  "capture_intent": "administrative",
  "content_uri": "data:application/json;base64,...",
  "content_hash": { "algorithm": "blake3", "digest_hex": "..." },
  "content_size_bytes": 1024,
  "content_format": { "mime": "application/nap-genesis+json" },
  "signing_key_id": "ARCHIVE-KID-<root>",
  "signature_algorithm": "ed25519_mldsa65_hybrid_v1",
  "signature": { ... },
  "state": "signed",
  "state_transitions": [
    { "from": null, "to": "draft",  "at": "2026-04-19T00:00:00Z", "actor": "root" },
    { "from": "draft", "to": "signed", "at": "2026-04-19T00:00:00Z", "actor": "key:ARCHIVE-KID-<root>" }
  ],
  "layer_payload": {
    "operator_identity": {
      "handle": "Dex",
      "successor_designation": "Λ Vector Dexter Bitel 2nd (lilDex)",
      "purpose": "Host a faithful digital successor trained on this corpus."
    },
    "root_public_keys": [
      {
        "purpose": "corpus_signing",
        "alg": "ed25519_mldsa65_hybrid_v1",
        "key_id": "ARCHIVE-KID-<root>",
        "ed25519_pk_hex": "...",
        "mldsa65_pk_hex": "..."
      },
      {
        "purpose": "anchoring",
        "alg": "ed25519",
        "key_id": "ARCHIVE-KID-ANCHOR-01",
        "ed25519_pk_hex": "..."
      }
    ],
    "schema_version_at_birth": "1.0.0",
    "canonical_form": "jcs-rfc8785",
    "content_hash_algorithm": "blake3",
    "signature_algorithm": "ed25519_mldsa65_hybrid_v1",
    "merkle_leaf_domain_tag": "ARCHIVE-LEAF-v1",
    "hybrid_sig_domain_tag": "ARCHIVE-HYBRID-SIG-v1",
    "proclamation": "This archive exists to preserve the operator's cognitive substrate with sufficient fidelity, provenance, and verifiability that a successor system trained on it remains recognisably continuous with the operator."
  }
}
```

The genesis entry is **anchored alone as batch-0000** within 24 h of creation. All subsequent entries trace their trust to it.

### H.2 — Pass-1 import of existing data

Pre-genesis data (Claude sessions, Perplexity threads, VRCM document, shadow reconstruction logs, ~N years of assorted files) is imported as follows:

**Per imported item:**

```json
{
  "entry_type": "<best-fit type, e.g. ai_session.root>",
  "source_type": "imported_legacy",
  "pre_genesis": true,
  "timestamp_captured_utc": "<from file mtime / archive metadata>",
  "timestamp_captured_edtf": "<EDTF with uncertainty marker>",
  "time_precision": "<honest — usually day or hour>",
  "time_uncertain": true,
  "timestamp_ingested_utc": "2026-04-19T01:00:00Z",
  "signing_key_id": "ARCHIVE-KID-<root>",
  "signature": { ... signed at import time, NOT at original creation ... },
  "layer_payload": {
    "import_provenance": {
      "import_batch_id": "pass1-2026-04-19",
      "original_path": "/Users/dex/Documents/archive/2023/claude_logs/...",
      "original_size_bytes": 482109,
      "original_mtime_utc": "2023-08-14T19:22:03Z",
      "recovery_method": "filesystem_scan",
      "integrity_at_import": "file_hash_only",
      "honesty_note": "Signature covers import-time state, NOT original authorship time."
    }
  }
}
```

**Explicit honesty rules:**

- `pre_genesis: true` is queryable; training code can weight these entries differently.
- The signature attests to **what the file looked like at import time**, not to its original authenticity.
- `timestamp_captured_*` carries the best-known-but-untrusted original creation time; `time_uncertain: true` is mandatory.
- Original file is stored byte-exact in CAS; the entry record is metadata around it.

### H.3 — Pass-2 enrichment

After pass-1, operator adds retrospective annotations (tags, notes, corrections). These are stored as **annotations on the imported entries** — they do not modify the original content or its import-time signature.

```json
"annotations": [
  {
    "annotation_id": "bafy...",
    "created_at": "2026-05-02T21:14:00Z",
    "author_key_id": "ARCHIVE-KID-<root>",
    "kind": "retrospective_note",
    "body": "This session was the one where I figured out the VRCM seed idea. Important for lineage of ideas about successor architecture.",
    "signature": { ... }
  }
]
```

Annotations are themselves signed. A reader in 2045 can distinguish:

1. Original bytes (signed at import 2026-04-19).
1. Retrospective operator note (signed 2026-05-02).
1. Later correction by operator (signed 2028-11-02).

-----

## Part I — Synthesis and reference

### I.1 — Consolidated file layout

```
archive/
├── cas/                          # content-addressed blob store
│   └── <first-4-hex>/<remaining>/<full-multihash>
├── entries/                      # JSON mirrors for human inspection
│   └── <YYYY>/<MM>/<entry_id>.json
├── anchors/
│   └── <anchor_id>.json
│   └── <anchor_id>.ots           # OpenTimestamps proofs when applicable
├── transitions/
│   └── <YYYY-MM>.jsonl           # append-only state transition log
├── schemas/                      # versioned JSON Schema documents
│   └── entry.1.0.0.json
│   └── entry.1.1.0.json
│   └── ...
├── migrations/                   # migration record entries
├── keys/
│   └── public/                   # public key blobs
│   └── private/                  # air-gapped (see Track 1)
└── nap.db                        # SQLite live index (rebuildable)
└── nap.bge-m3.hnsw               # USearch vector index (rebuildable)
```

### I.2 — Field-category summary table

|Group     |Fields                                                                                                                                         |In sig scope                                         |
|----------|-----------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|
|Identity  |entry_id, schema_version, layer, entry_type, media_type                                                                                        |entry_id no; others yes                              |
|Temporal  |timestamp_captured_utc, timestamp_captured_edtf, time_precision, time_uncertain, timestamp_ingested_utc, timestamp_anchored_utc, timezone_local|all except `timestamp_anchored_utc`                  |
|Source    |source_type, source_device, source_app, source_session_id, pre_genesis                                                                         |all                                                  |
|Content   |content_uri, content_hash, content_size_bytes, content_format, content_inline, content_language                                                |all                                                  |
|Context   |physical_context, cognitive_state, capture_intent, social_context                                                                              |all                                                  |
|Relational|parent_entry_id, session_entries, references, supersedes, superseded_by                                                                        |all except `superseded_by`                           |
|Derivation|derivations.{transcript, ocr, extracted_text, embeddings}                                                                                      |optional; when present, covered                      |
|Annotation|annotations[]                                                                                                                                  |**no** — each has own signature                      |
|Crypto    |signing_key_id, signature_algorithm, signature, merkle_proof, anchor_references                                                                |`signing_key_id` + `signature_algorithm` yes; rest no|
|Lifecycle |state, state_transitions                                                                                                                       |**no** — each transition signed separately           |
|Layer     |layer_payload                                                                                                                                  |yes                                                  |

### I.3 — Example: stance entry with layer payload

```json
{
  "entry_id": "bafyr4i...",
  "schema_version": "1.0.0",
  "layer": "stance",
  "entry_type": "stance.commitment",
  "media_type": "text/markdown; charset=utf-8",
  "timestamp_captured_utc": "2026-04-19T17:45:00Z",
  "timestamp_captured_edtf": "2026-04-19T17:45:00Z",
  "time_precision": "second",
  "timestamp_ingested_utc": "2026-04-19T17:45:01Z",
  "source_type": "direct_capture",
  "source_app": { "app_id": "nap-cli", "version": "0.3.1" },
  "content_uri": "cas://blake3/1e20aabb...",
  "content_hash": { "algorithm": "blake3", "digest_hex": "aabb..." },
  "content_size_bytes": 412,
  "content_format": { "mime": "text/markdown" },
  "cognitive_state": "focused",
  "capture_intent": "stance",
  "references": [
    { "entry_id": "bafy...previous-decision...", "rel_type": "revision_of" }
  ],
  "signing_key_id": "ARCHIVE-KID-ABCDEFGHIJKLMNOP",
  "signature_algorithm": "ed25519_mldsa65_hybrid_v1",
  "signature": { "alg": "ed25519_mldsa65_hybrid_v1", "kid": "ARCHIVE-KID-ABCDEFGHIJKLMNOP", "blob_b64url": "...", "canonical_form": "jcs-rfc8785" },
  "state": "signed",
  "state_transitions": [ ... ],
  "layer_payload": {
    "motivation": "commitment",
    "target_entry_id": null,
    "position": "Will not train lilDex on contemplation-only letters.",
    "confidence_self_reported": 0.95,
    "revocability": "revocable_with_successor_record"
  }
}
```

### I.4 — Example: counterfactual entry

```json
{
  "entry_id": "bafy...",
  "schema_version": "1.0.0",
  "layer": "counterfactual",
  "entry_type": "counterfactual.rejected",
  "media_type": "text/markdown; charset=utf-8",
  "timestamp_captured_utc": "2026-04-19T18:12:00Z",
  "timestamp_captured_edtf": "2026-04-19T18:12:00Z",
  "time_precision": "second",
  "timestamp_ingested_utc": "2026-04-19T18:12:01Z",
  "source_type": "direct_capture",
  "capture_intent": "counterfactual",
  "content_uri": "cas://blake3/...",
  "content_hash": { "algorithm": "blake3", "digest_hex": "..." },
  "content_size_bytes": 1847,
  "content_format": { "mime": "text/markdown" },
  "references": [
    { "entry_id": "bafy...draft-that-was-picked...", "rel_type": "refutes" }
  ],
  "signing_key_id": "ARCHIVE-KID-ABCDEFGHIJKLMNOP",
  "signature_algorithm": "ed25519_mldsa65_hybrid_v1",
  "signature": { ... },
  "state": "signed",
  "state_transitions": [ ... ],
  "layer_payload": {
    "alternative_to": ["bafy...chosen-path..."],
    "rejection_reason": "Tone too defensive; undercuts the commitment.",
    "retained_for": "training_as_negative",
    "rejected_at_utc": "2026-04-19T18:12:00Z"
  }
}
```

### I.5 — Cryptographic field specification, consolidated

|Field                            |Scope      |Algorithm                                      |Size                  |When populated      |
|---------------------------------|-----------|-----------------------------------------------|----------------------|--------------------|
|`content_hash`                   |in-sig     |BLAKE3-256 (or SHA-256)                        |32 B                  |at draft            |
|`entry_id`                       |post-sig   |CID v1 / multicodec / BLAKE3(multihash)        |~36 B binary, 59 B b32|after sign          |
|`signing_key_id`                 |in-sig     |base32-nopad( SHA-256(hybrid_pk)[0:10] )       |16 chars              |stable per key      |
|`signature.blob`                 |post-sig   |Ed25519(64B) + ML-DSA-65(3309B) hybrid         |3,383 B               |at sign             |
|`merkle_proof.leaf_hash`         |post-anchor|SHA-256 RFC 6962 leaf, `ARCHIVE-LEAF-v1` domain|32 B                  |at batch            |
|`merkle_proof.batch_root`        |post-anchor|SHA-256 RFC 6962 root                          |32 B                  |at batch close      |
|`anchor_references[].merkle_root`|post-anchor|same                                           |32 B                  |at chain inscription|

### I.6 — Verification checklist (copy-paste for implementers)

```
[ ] JCS canonicalization library passes RFC 8785 test vectors
[ ] Ed25519 implementation passes RFC 8032 test vectors
[ ] ML-DSA-65 implementation passes FIPS 204 KATs
[ ] Hybrid signature round-trips on test corpus
[ ] BLAKE3 implementation passes official test vectors
[ ] CID v1 encoder matches multiformats reference
[ ] RFC 6962 Merkle inclusion verifier passes CT test vectors
[ ] OpenTimestamps client round-trips on known-good .ots file
[ ] Bitcoin header chain validator accepts mainnet genesis→tip
[ ] Full four-step verifier rejects every class of tampered entry:
    [ ] mutated content bytes
    [ ] mutated metadata field
    [ ] forged signature
    [ ] valid signature with wrong signing_key_id
    [ ] valid signature but entry not in Merkle tree
    [ ] entry in tree but tree not anchored
    [ ] tree anchored but block not in canonical chain
    [ ] stale block (reorg orphan)
[ ] Schema v1.0.0 reader round-trips every example entry in Part I
[ ] Reindex from bare CAS reproduces SQLite + HNSW bit-exactly
```

-----

## Conclusion

**The corpus is a signed, content-addressed, chain-anchored log with a five-layer cognitive taxonomy and a schema designed to outlive its toolchain.** Every entry is individually verifiable from cryptographic primitives alone; every batch is chain-witnessed; every bit is bytewise reproducible from the archive without the live index.

Three choices carry the most 30-year weight:

1. **JCS for signing over deterministic CBOR** — a human with a JSON parser in 2056 can still verify an entry.
1. **CID v1 / multihash wrapping** — hash-algorithm agility without identifier format change; the only regretless long-term choice.
1. **Hybrid Ed25519 + ML-DSA-65 with AND combiner** — survives the break of either component.

The spec keeps **original signed bytes immutable forever** while letting readers upcast, re-embed, re-derive, and re-index freely. Annotations accrete; content does not mutate. Supersession retires without erasing. Migration records are themselves corpus entries. The genesis entry is the root of trust and the root of the training substrate — and every entry downstream explains itself to a reader who knows only this document and an RFC shelf.

Track 6 converges with the other five tracks at these seams: Track 1 supplies the root key infrastructure and the hybrid signature primitives; Track 2 feeds ICP learnings into process-layer capture; Track 3 consumes the anchor events and audit records and produces the federation sync envelopes; Track 4 provides LoRa-era out-of-band delivery for small-footprint entries (where 3,383-byte signatures are a hard budget); Track 5 consumes the normalized channel for training and the canonical channel for provenance. The entry schema is the contract between all six.
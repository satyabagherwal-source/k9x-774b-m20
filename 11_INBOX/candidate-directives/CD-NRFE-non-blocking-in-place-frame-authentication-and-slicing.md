# Candidate Directive: [CD-NRFE] Non-Blocking In-Place Frame Authentication and Slicing

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:30:38.809Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:30:38.809Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
High-throughput network packet processing pipelines MUST execute cryptographic encryption/decryption in-place on pre-allocated contiguous buffers, and MUST yield packet slices using ref-counted slice wrappers (`bytes::Bytes`) rather than mutating vectors via `Vec::split_off`.

**WHY**:
`Vec::split_off` forces a separate heap allocation and buffer copy for every single protocol fragment generated during stream chunking. In high-bandwidth peer-to-peer transfers, splitting a 1MB stream into ~720 UDP packets creates 720 dynamic heap allocations and frees per message. Using `Bytes::slice` performs zero allocation, incrementing an atomic reference count on the underlying shared buffer, preventing allocator fragmentation and stabilizing p99 latency.

**WHEN TO APPLY**:
- Network transport layers, framing, and packet chunking.
- Encryption layers operating over MTU-bounded UDP/TCP frames.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/benches/transport/allocation_overhead.rs
use bytes::Bytes;
use aes_gcm::{Aes128Gcm, aead::{AeadInPlace, KeyInit}};

const FRAGMENT_SIZE: usize = 1130;

pub struct StreamFragmenter;

impl StreamFragmenter {
    /// Zero-copy slicing of a pre-allocated stream buffer
    pub fn fragment_stream(stream: Bytes) -> Vec<Bytes> {
        let mut fragments = Vec::with_capacity(stream.len().div_ceil(FRAGMENT_SIZE));
        let mut offset = 0;

        while offset < stream.len() {
            let end = (offset + FRAGMENT_SIZE).min(stream.len());
            // Zero-copy slice: increments atomic ref-counter on existing backing buffer
            fragments.push(stream.slice(offset..end));
            offset = end;
        }
        fragments
    }

    /// Encrypts message payload directly in-place without re-allocating
    pub fn encrypt_frame_in_place(
        cipher: &Aes128Gcm,
        nonce: &[u8; 12],
        buffer: &mut [u8],
        payload_offset: usize,
        payload_len: usize,
    ) -> Result<[u8; 16], ()> {
        let payload_range = payload_offset..payload_offset + payload_len;
        let tag = cipher
            .encrypt_in_place_detached(
                nonce.into(),
                &[], // Additional authenticated data
                &mut buffer[payload_range],

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:30:39.002Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194639002",
    "title": "Non-Blocking In-Place Frame Authentication and Slicing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet-freenet-core-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b7c23999189b93d0140b2335286504ab80b3baa669974a7b431664a424555d4c"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T10:30:39.002Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "0c0b95c9006c04fed2bf81351e267dcfca431e7b5e15365bf96a14df0eeacc18"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

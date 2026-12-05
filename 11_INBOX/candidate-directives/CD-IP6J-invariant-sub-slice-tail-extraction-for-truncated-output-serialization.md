# Candidate Directive: [CD-IP6J] Invariant Sub-Slice Tail Extraction for Truncated Output Serialization

<!-- PROVENANCE_START
{
  "source_repository": "rustcrypto-hashes-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:49:17.397Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rustcrypto-hashes-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rustcrypto-hashes-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:49:17.397Z`  
> **Learning ID**: `LEARN-EVO-rustcrypto-hashes-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When serializing word-based internal state (`[u64; N]`) into an output buffer (`&mut [u8]`) whose total byte capacity is not guaranteed to be an exact multiple of the word size (e.g. 28 bytes for SHA-224 or Skein-224), you **MUST NOT** rely exclusively on non-remainder-checked `chunks_exact_mut(8)`. You **MUST** capture and slice the remainder byte array, or compute minimum length copies per chunk via `chunks_mut(size_of::<W>())`.

**WHY**: `chunks_exact_mut(8)` leaves the trailing `len % 8` remainder unvisited in `.into_remainder()`. If an algorithm produces non-standard digest lengths (e.g. 28 bytes = 224 bits, 48 bytes = 384 bits), the final 1 to 7 bytes in the destination slice remain uninitialized or filled with default zero bytes, while the cryptographic hash state for those bytes is discarded.

**WHEN TO APPLY**: In any serialization, deserialization, or output extraction routine in network protocols, serialization engines, and cryptographic primitives where internal state words (32-bit, 64-bit, 128-bit) map to variable-length or sub-word slice destinations.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified safe pattern from sha3/src/utils.rs and bash-hash/src/block_api.rs
use core::mem::size_of;

#[inline(always)]
pub fn extract_state_words_to_variable_slice(state: &[u64], mut dst: &mut [u8]) {
    assert!(dst.len() <= state.len() * size_of::<u64>());

    // chunks_mut handles arbitrary slice sizes; trailing chunk has len < 8
    let chunks = dst.chunks_mut(size_of::<u64>());
    for (src, chunk) in state.iter().zip(chunks) {
        let n = chunk.len();
        chunk.copy_from_slice(&src.to_le_bytes()[..n]);
    }
}

// Alternative for exact full-word buffers verifying zero-remainder invariant:
#[inline(always)]
pub fn serialize_exact_state(state: &[u64], dst: &mut [u8]) {
    let mut chunks = dst.chunks_exact_mut(size_of::<u64>());
    for (src, chunk) in state.iter().zip(&mut chunks) {
        chunk.copy_from_slice(&src.to_le_bytes());
    }
    // Explicit invariant check against truncation bugs
    assert!(chunks.into_remainder().is_empty(), "Destination buffer is not a multiple of word size");
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Silent truncation and uninitialized trailing bytes
pub fn extract_state_buggy(state: &[u64], dst: &mut [u8]) {
    // If dst.len() == 28 (e.g. 224-bit output), chunks_exact_mut processes 
    // only 3 words (24 bytes). The remaining 4 bytes are SILENTLY IGNORED,
    // leaving dst[24..28] as all zeros!
    for (src, chunk) in state.iter().zip(dst.chunks_exact_mut(8)) {
        chunk.copy_from_slice(&src.to_le_bytes());
    }
}
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:49:17.560Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467757560",
    "title": "Invariant Sub-Slice Tail Extraction for Truncated Output Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustcrypto-hashes-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3b56db7afb65bd9f52233ba4b1a94d3c9a0b6c0e0c51b1671e8f99ae617d8ed7"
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
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-05T10:49:17.560Z"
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
  "auth_token": "3d42bbb49c2a1340aa60a19ef79e5e39786eed10f65f37354f379bad7acf3f67"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-HUD5] Invariant Sub-Slice Tail Extraction for Truncated Output Serialization

<!-- PROVENANCE_START
{
  "source_repository": "RustCrypto/hashes",
  "source_url": "https://github.com/RustCrypto/hashes",
  "source_version": "5f186a8d",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-05T10:48:37.625Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustcrypto-hashes",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [RustCrypto/hashes](https://github.com/RustCrypto/hashes) (Revision: `5f186a8d`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-05T10:48:37.625Z`  
> **Learning ID**: `learn-github-rustcrypto-hashes`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
Implement property tests using arbitrary destination buffer sizes:
```rust
#[test]
fn test_output_extraction_tail_bytes() {
    let state = [0x0102030405060708u64, 0x090A0B0C0D0E0F10u64, 0x1112131415161718u64, 0x191A1B1C1D1E1F20u64];
    let mut out = [0u8; 28]; // 28 bytes: 3 full 8-byte words + 4-byte remainder
    extract_state_words_to_variable_slice(&state, &mut out);
    
    // Invariant: The 4 remainder bytes must strictly match the lower 4 bytes of state[3]
    assert_eq!(&out[24..28], &state[3].to_le_bytes()[..4]);
    assert_ne!(&out[24..28], &[0u8, 0u8, 0u8, 0u8]);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:48:37.623Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467717623",
    "title": "Invariant Sub-Slice Tail Extraction for Truncated Output Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "RustCrypto/hashes",
    "source_uri": "https://github.com/RustCrypto/hashes",
    "source_version": "HEAD",
    "content_hash": "75fd42e9eb0336f04bc24be71a478b28fe1a6c300effb452840956ec3f5731fe"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/2)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:48:37.623Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4ff10ad4122870970019ea8e468af21df4e54830fac030cba04f6dc3bf29e090"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

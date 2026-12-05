# Candidate Directive: [CD-IP6K] Endian-Safe Wire/State Boundary Translation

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
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: Internal computation state **MUST NEVER** cast byte pointers to word slices (`&[u8]` as `&[u64]`) or rely on native-endian integer conversions (`u64::from_ne_bytes`). All block ingestion and state serialization **MUST** explicitly state endianness (`from_le_bytes`, `to_le_bytes`, `from_be_bytes`, `to_be_bytes`) on fixed array slices.

**WHY**: Casting or native-endian parsing works on developer workstations (`x86_64`, `aarch64` in LE mode) but silently flips byte orders when compiled on big-endian architectures (PowerPC, s390x, MIPS, SPARC), causing silent cryptographic divergence, invalid signatures, and corrupt authentication tokens in production.

**WHEN TO APPLY**: All serialization layers, hardware-register interaction routines, cryptographic hash blocks, network framing, and binary protocol parsers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified safe pattern from kupyna/src/utils.rs and sha3/src/utils.rs
use core::array;

#[inline(always)]
pub fn read_u64s_be<const N: usize, const M: usize>(block: &[u8; N]) -> [u64; M] {
    assert_eq!(N, 8 * M, "Buffer size must match target array byte footprint");
    array::from_fn(|i| {
        let chunk = block[8 * i..][..8]
            .try_into()
            .expect("slice invariant: chunk length is guaranteed to be 8");
        u64::from_be_bytes(chunk)
    })
}

#[inline(always)]
pub fn write_u64s_le(src: &[u64], dst: &mut [u8]) {
    assert_eq!(8 * src.len(), dst.len(), "Buffer length mismatch");
    for (src_val, dst_chunk) in src.iter().zip(dst.chunks_exact_mut(8)) {
        dst_chunk.copy_from_slice(&src_val.to_le_bytes());
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Native transmutation or cast leading to Big-Endian / Little-Endian discrepancy
pub unsafe fn read_words_native<const M: usize>(block: &[u8]) -> [u64; M] {
    // FATAL: On Big-Endian (PowerPC/s390x), byte order is inverted compared to Little-Endian (x86_64)
    let ptr = block.as_ptr() as *const [u64; M];
    *ptr
}
```

**VERIFICATION METHOD**:
Enforce cross-architecture CI testing utilizing `cross` or QEMU user emulation:
```bash
cross test --target powerpc-unknown-linux-gnu
cross test --target s390x-unknown-linux-gnu
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:49:17.563Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467757563",
    "title": "Endian-Safe Wire/State Boundary Translation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rustcrypto-hashes-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "67176c8509231b155f2559de18845a98d9ab4350e1ea4183c518f9a3734332a0"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:49:17.563Z"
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
  "auth_token": "16bf81ad0c73330ef3f02bfd9f4cfdd3f2e3e899e511edf7214aa49ddaad7d65"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

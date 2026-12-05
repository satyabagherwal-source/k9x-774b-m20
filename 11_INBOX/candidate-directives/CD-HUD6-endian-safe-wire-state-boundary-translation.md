# Candidate Directive: [CD-HUD6] Endian-Safe Wire/State Boundary Translation

<!-- PROVENANCE_START
{
  "source_repository": "RustCrypto/hashes",
  "source_url": "https://github.com/RustCrypto/hashes",
  "source_version": "5f186a8d",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-05T10:48:37.626Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rustcrypto-hashes",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [RustCrypto/hashes](https://github.com/RustCrypto/hashes) (Revision: `5f186a8d`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-05T10:48:37.626Z`  
> **Learning ID**: `learn-github-rustcrypto-hashes`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-05T10:48:37.625Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467717625",
    "title": "Endian-Safe Wire/State Boundary Translation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "RustCrypto/hashes",
    "source_uri": "https://github.com/RustCrypto/hashes",
    "source_version": "HEAD",
    "content_hash": "67176c8509231b155f2559de18845a98d9ab4350e1ea4183c518f9a3734332a0"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:48:37.625Z"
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
  "auth_token": "46f089c8450646b893bc114da238b6dee2c0dc31de39b125ef8d273cf9d4dda2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

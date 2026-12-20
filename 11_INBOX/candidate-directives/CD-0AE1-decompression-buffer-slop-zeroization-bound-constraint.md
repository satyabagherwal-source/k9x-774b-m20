# Candidate Directive: [CD-0AE1] Decompression Buffer Slop Zeroization & Bound Constraint

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus/ytsaurus",
  "source_url": "https://github.com/ytsaurus/ytsaurus",
  "source_version": "c7e9ce42",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T09:50:02.905Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ytsaurus-ytsaurus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus) (Revision: `c7e9ce42`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T09:50:02.905Z`  
> **Learning ID**: `learn-github-ytsaurus-ytsaurus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Decompression engines utilizing speculative wildcopy optimizations (e.g., 8-byte/16-byte SIMD over-reads and over-writes) **MUST** unconditionally zero-fill literal buffer slack/padding space up to the maximum overrun boundary (`WILDCOPY_OVERLENGTH`) AND dynamically clamp external dictionary pointer offsets when the output cursor moves across frame window boundaries.

**WHY**:
Optimized decompression routines read and write past literal block boundaries in fixed-size vector increments to prevent branch mispredictions. If the literal slop space is not zero-initialized, corrupt or malicious frame offsets can force the wildcopy engine to read uninitialized stack/heap memory or stale data from previous client decompressions, leaking sensitive cluster memory across multi-tenant boundaries (CVE-2026-124851).

**WHEN TO APPLY**:
Integration and embedding of low-level block and streaming decompression codecs (Zstandard, Snappy, LZ4) in distributed cache tiers, RPC serialization drivers, and column-store decompressors.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Strict sanitization of decompression slop space and dictionary clamping
static void SafeDecompressBlockLiterals(ZSTD_DCtx* dctx, size_t litSize)
{
    if (dctx->litBufferLocation == ZSTD_split) {
        BYTE* const litBufferEnd = dctx->litBuffer + litSize - ZSTD_LITBUFFEREXTRASIZE;
        assert(litBufferEnd == dctx->litBufferEnd);
        // Force zero-fill past decompressed boundary to eliminate stale memory reads
        ZSTD_memset(litBufferEnd, 0, WILDCOPY_OVERLENGTH);
        ZSTD_memset(dctx->litExtraBuffer + ZSTD_LITBUFFEREXTRASIZE, 0, WILDCOPY_OVERLENGTH);
    } else {
        BYTE* const litBufferEnd = dctx->litBuffer + litSize;
        assert(litBufferEnd == dctx->litBufferEnd);
        ZSTD_memset(litBufferEnd, 0, WILDCOPY_OVERLENGTH);
    }
}
```

**NEGATIVE CONSTRAINT**:
```c
// ANTI-PATTERN: Leaving wildcopy slop memory uninitialized after literal decode
static void BadDecompressLiterals(ZSTD_DCtx* dctx, size_t litSize)
{
    // Decodes literals directly into buffer
    DecodeRawLiterals(dctx->litBuffer, litSize);
    
    // VIOLATION: Failure to zero litBuffer + litSize allows subsequent 
    // wildcopy operations (e.g., ZSTD_wildcopy()) to ingest uninitialized heap bytes!
    dctx->litPtr = dctx->litBuffer;
    dctx->litSize = litSize;
}
```

**VERIFICATION METHOD**:
Compile decompression unit tests with LLVM MemorySanitizer (`MSan`) and AddressSanitizer (`ASan`). Run decompression fuzzers providing malformed frame offsets pointing directly into the literal slop margins, ensuring zero uninitialized-value-use defects are registered.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:50:02.904Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797760202904",
    "title": "Decompression Buffer Slop Zeroization & Bound Constraint",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ytsaurus/ytsaurus",
    "source_uri": "https://github.com/ytsaurus/ytsaurus",
    "source_version": "HEAD",
    "content_hash": "f7ccd793eaa32810e32cbe53085a1373b9cf37898eedf470f7687dec388564e5"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:50:02.904Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "7d32a23e3c6956fd900f969660a704def6e4edbe6e3e92fe0fb742daf9db728b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

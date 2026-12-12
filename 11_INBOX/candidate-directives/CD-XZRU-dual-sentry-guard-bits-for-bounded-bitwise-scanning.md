# Candidate Directive: [CD-XZRU] Dual-Sentry Guard Bits for Bounded Bitwise Scanning

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine-vespa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:10:55.005Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vespa-engine-vespa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine-vespa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:10:55.005Z`  
> **Learning ID**: `LEARN-EVO-vespa-engine-vespa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Bit arrays and vectorized bitsets using sentinel guard bits for branchless loops MUST define distinct sentinels matching the inversion polarity of the search (`1` for `getNextBit` / finding set bits; `0` for `getNextFalseBit` / finding cleared bits) OR verify loop bounds before reading the guard word. Code MUST NOT use a single `1`-bit guard as a universal termination condition when searching for false bits (`0`).

**WHY**:
When scanning memory-mapped or heap-allocated bit vectors with vectorized instructions (AVX-512/NEON/64-bit words), setting a `1` bit past the vector end allows zero-check loops (`word != 0`) to terminate without boundary checks. If `getNextFalseBit` searches for zero-bits (`~word != 0`), a trailing `1` guard bit behaves like regular data, failing to trigger the termination condition. The loop reads past allocated memory bounds, causing memory corruption or segmentation faults (`SIGSEGV`).

**WHEN TO APPLY**:
Low-level bitset implementations, indexing engines, document allocation bitmaps, inverted list scanners in C, C++, Rust, and Zig.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Searchlib / BitVector bounded scanning invariant
uint32_t BitVector::getNextFalseBit(uint32_t startBit) const noexcept {
    if (startBit >= _size) {
        return _size;
    }
    
    const uint32_t startWord = startBit / 64;
    const uint32_t bitOffset = startBit % 64;
    const uint32_t numWords  = (_size + 63) / 64;
    
    // Mask out bits preceding startBit in the first word
    uint64_t word = ~_words[startWord] & (~0ULL << bitOffset);
    if (word != 0) {
        uint32_t res = startWord * 64 + __builtin_ctzll(word);
        return (res < _size) ? res : _size;
    }
    
    // Explicitly clamp word traversal to allocated words.
    // CANNOT rely on a 1-guard bit because we inverted the word (~word)!
    for (uint32_t w = startWord + 1; w < numWords; ++w) {
        word = ~_words[w];
        if (word != 0) {
            uint32_t res = w * 64 + __builtin_ctzll(word);
            return (res < _size) ? res : _size;
        }
    }
    
    return _size;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Assuming a sentinel 1-bit terminates both positive and negative bit scans!
uint32_t BitVector::getNextFalseBitUnsafe(uint32_t startBit) const noexcept {
    uint32_t w = startBit / 64;
    // BUG: If guard bit at _words[numWords] is 0xFFFFFFFFFFFFFFFF,
    // ~_words[w] is 0, so loop blows past memory bound into unmapped memory!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:10:55.193Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797063055193",
    "title": "Dual-Sentry Guard Bits for Bounded Bitwise Scanning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine-vespa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6d26793267e0148ca51ae3eb808c794f6ba6d7f8f8fcf27dc282554207cf11af"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:10:55.193Z"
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
  "auth_token": "582a7b5656b36145f8cb1c5ff764d2dbb65e79d1e76c6d15a1e6eb450051e0d1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

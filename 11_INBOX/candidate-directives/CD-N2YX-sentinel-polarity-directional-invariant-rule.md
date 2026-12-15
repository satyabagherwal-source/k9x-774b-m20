# Candidate Directive: [CD-N2YX] Sentinel Polarity & Directional Invariant Rule

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine-vespa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:21:26.424Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vespa-engine-vespa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine-vespa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:21:26.424Z`  
> **Learning ID**: `LEARN-EVO-vespa-engine-vespa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Memory guard bits (sentinels) allocated at buffer endpoints MUST match the scan polarity of the iteration algorithm, OR the search loop MUST be bounded by an explicit hardware/word-length invariant. A sentinel set to bit value `1` MUST NOT be used as the termination condition for zero-bit (`getNextFalseBit`) searches.

**WHY**:
Bit-scanning optimizations (such as `__builtin_ctz` or `ffs` loops) rely on memory guard bits to terminate scans without per-word bounds checks. If a sentinel is set to `1` to stop `getNextTrueBit`, calling `getNextFalseBit` on a buffer saturated with `1`s will blow past the guard bit, causing out-of-bounds pointer reads, AddressSanitizer (ASan) crashes, or silent memory corruption.

**WHEN TO APPLY**:
Low-level bitmap indexing, dense document ID filters, SIMD bit-parallel searches, and memory-mapped columnar stores in C/C++, Rust, and Go.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Production-grade invariant-checked BitVector scan
uint32_t BitVector::getNextFalseBit(uint32_t startIdx) const noexcept {
    if (startIdx >= _size) return _size;

    const uint32_t startWord = startIdx / kBitsPerWord;
    const uint32_t bitOffset = startIdx % kBitsPerWord;
    const uint32_t numWords = (_size + kBitsPerWord - 1) / kBitsPerWord;

    // Mask out bits before startIdx in first word
    WordType word = ~_words[startWord] & (~WordType(0) << bitOffset);

    for (uint32_t i = startWord; i < numWords; ++i) {
        if (word != 0) {
            uint32_t idx = i * kBitsPerWord + __builtin_ctzll(word);
            return (idx < _size) ? idx : _size;
        }
        if (i + 1 < numWords) {
            word = ~_words[i + 1];
        }
    }
    return _size; // Explicit bound termination independent of guard bit
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Blindly trusting guard bit polarity for asymmetric operations
uint32_t BitVector::getNextFalseBitUnsafe(uint32_t startIdx) const noexcept {
    // Memory guard bit at _words[last] is set to 1.
    // Inverting word turns guard bit into 0. A vector of all 1s will NEVER terminate!
    uint32_t idx = startIdx;
    while ((_words[idx / 64] & (1ULL << (idx % 64))) != 0) {
        idx++; // Segfault / heap buffer overflow past guard bit
    }
    return idx;
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:21:26.600Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322886600",
    "title": "Sentinel Polarity & Directional Invariant Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine-vespa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e3e2f7bdafdab3de3e6559acb7459f77531512bf8f6dee64ba55cfd79ec73ee0"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:21:26.600Z"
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
  "auth_token": "f9a98065b2570b70695d178f13b6944ddfc2748da8354e2d8f48ab5281039817"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

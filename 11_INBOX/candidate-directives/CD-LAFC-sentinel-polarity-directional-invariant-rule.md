# Candidate Directive: [CD-LAFC] Sentinel Polarity & Directional Invariant Rule

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine/vespa",
  "source_url": "https://github.com/vespa-engine/vespa",
  "source_version": "2158bdfb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T08:20:02.952Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vespa-engine-vespa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine/vespa](https://github.com/vespa-engine/vespa) (Revision: `2158bdfb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T08:20:02.952Z`  
> **Learning ID**: `learn-github-vespa-engine-vespa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
AddressSanitizer-instrumented unit test allocating an aligned buffer filled with all ones, ensuring `getNextFalseBit(0)` returns the exact vector size without out-of-bounds reads:
```cpp
TEST(BitVectorTest, GuardBitWithNextFalse) {
    constexpr size_t kBitSize = 63;
    auto bv = BitVector::create(kBitSize);
    for (size_t i = 0; i < kBitSize; ++i) bv->setBit(i);
    EXPECT_EQ(bv->getNextFalseBit(0), kBitSize);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:20:02.951Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322802951",
    "title": "Sentinel Polarity & Directional Invariant Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine/vespa",
    "source_uri": "https://github.com/vespa-engine/vespa",
    "source_version": "HEAD",
    "content_hash": "ce2b26fb8d9f8bd98012d1d800bac2fddeabfd5c91e22816fd7358bb4bfe1577"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:20:02.951Z"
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
  "auth_token": "5fb03e7b604f270b6e3add546d41af9099cf3d9923a32df3962ef1beaf7da247"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

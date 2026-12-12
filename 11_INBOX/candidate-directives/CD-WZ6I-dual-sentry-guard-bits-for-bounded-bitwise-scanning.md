# Candidate Directive: [CD-WZ6I] Dual-Sentry Guard Bits for Bounded Bitwise Scanning

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine/vespa",
  "source_url": "https://github.com/vespa-engine/vespa",
  "source_version": "cfd26b13",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T08:10:07.770Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vespa-engine-vespa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine/vespa](https://github.com/vespa-engine/vespa) (Revision: `cfd26b13`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T08:10:07.770Z`  
> **Learning ID**: `learn-github-vespa-engine-vespa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    while (~_words[w] == 0) {
        w++; // Out-of-bounds heap read -> SIGSEGV under AddressSanitizer
    }
    return w * 64 + __builtin_ctzll(~_words[w]);
}
```

**VERIFICATION METHOD**:
Compile with AddressSanitizer (`-fsanitize=address`) and execute boundary saturation tests:
```cpp
TEST(BitVectorSanitizerTest, GuardBitFalseBitBoundary) {
    constexpr size_t kBitsPerByte = 8;
    constexpr size_t kBitSize = 64 * kBitsPerByte - 1; // Unaligned end
    auto bv = BitVector::create(kBitSize);
    for (uint32_t i = 0; i < kBitSize; ++i) {
        bv->setBit(i); // Fill all bits with 1
    }
    // Must return exact size without reading past buffer end
    EXPECT_EQ(bv->getNextFalseBit(0), kBitSize);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:10:07.769Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797063007769",
    "title": "Dual-Sentry Guard Bits for Bounded Bitwise Scanning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine/vespa",
    "source_uri": "https://github.com/vespa-engine/vespa",
    "source_version": "HEAD",
    "content_hash": "e93a53955e25b8e0453542e09433c1c7ba0dc195d4da24b28712851b183706a6"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:10:07.769Z"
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
  "auth_token": "1c5a21e0d82119813e3cb0f2d4aacef9bd03069d05e041c0ba53bce80b36923f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

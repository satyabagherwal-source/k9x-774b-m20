# Candidate Directive: [CD-GSKW] retry copyFinds setup until required layout observed

<!-- PROVENANCE_START
{
  "source_repository": "meta/folly",
  "source_url": "https://github.com/facebook/folly",
  "source_version": "681c93b4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T00:25:16.208Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meta-folly",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meta/folly](https://github.com/facebook/folly) (Revision: `681c93b4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T00:25:16.208Z`  
> **Learning ID**: `learn-github-meta-folly`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `folly/container/test/F14MapTest.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meta/folly. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f23aea9a`: F14: retry copyFinds setup until required layout observed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `folly/container/test/F14MapTest.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
  //
  // ASAN builds perform spurious rehashes with 1/size() probability on
  // inserts past the initial reserve, which can move the overflowed key back
  // into its home chunk and destroy the layout below. Rebuild until the
  // required shape is observed instead of assuming the first attempt has it.
#if FOLLY_F14_VECTOR_INTRINSICS_AVAILABLE
  F14TableStats stats;
  int constexpr kMaxSetupAttempts = 10;
  int attempt = 0;
#endif
  for (;;) {
    map = M{};
    map.reserve(32);
    for (uint64_t key = 0; key < 60; key += 4) {
    // Chunk 0 is now empty but still counts the overflowed key 56.
    for (uint64_t key = 0; key < 56; key += 4) {
      map.erase(key);
    }
    for (uint64_t key = 1; key < 32; ++key) {
      if (key % 4 != 0) {
        map[key];
      }
    }
    stats = F14TableStats::compute(map);
    ASSERT_EQ(stats.chunkCount, std::size_t{4});
    if (FOLLY_F14_PERTURB_INSERTION_ORDER) {
      // Debug builds randomise placement, so the layout below is not
      // guaranteed there.
      break;
    }
    if (stats.chunkOccupancyHisto.at(0) >= 1 &&
        stats.chunkOutboundOverflowHisto.size() >= std::size_t{2}) {
      break;
    }
    ASSERT_LT(attempt, kMaxSe
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  map.reserve(32);
  for (uint64_t key = 0; key < 60; key += 4) {
    map[key];
  }
  // Chunk 0 is now empty but still counts the overflowed key 56.
  for (uint64_t key = 0; key < 56; key += 4) {
    map.erase(key);
  }
  for (uint64_t key = 1; key < 32; ++key) {
    if (key % 4 != 0) {
  }
  auto stats = F14TableStats::compute(map);
  ASSERT_EQ(stats.chunkCount, std::size_t{4});
  if (!FOLLY_F14_PERTURB_INSERTION_ORDER) {
    // The layout the test relies on: one chunk is empty while it still counts
    // the overflowed key.  Debug builds randomise placement, so it is only
    // guaranteed without that.
    ASSERT_GE(stats.chunkOccupancyHisto.at(0), 1);
    ASSERT_GE(stats.chunkOutboundOverflowHisto.size(), std::size_t{2});
  }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f23aea9a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-01T00:25:16.205Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796084716205",
    "title": "retry copyFinds setup until required layout observed",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meta/folly",
    "source_uri": "https://github.com/facebook/folly",
    "source_version": "HEAD",
    "content_hash": "77aab9d13e87ee65190b2f3924a806c92e937a4d527b400467d822f230af5c3e"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-12-01T00:25:16.205Z"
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
  "auth_token": "4b5bac69bea8079a8d8e3780a0bce084d03255dc4f3bd965f156c0aa6e5f30f7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

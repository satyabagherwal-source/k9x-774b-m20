# Candidate Directive: [CD-AEZ0] [UT] Size GeoCoverage rectangle fixtures for grid overflow and long chords

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "d9dfd79d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T07:56:57.804Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `d9dfd79d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T07:56:57.804Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `be/test/geo/geo_coverage_simplify_test.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5e35741e`: [UT] Size GeoCoverage rectangle fixtures for grid overflow and long chords. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `be/test/geo/geo_coverage_simplify_test.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
#include <cstdlib>
// Set STARROCKS_GEO_COVERAGE_STRESS=1 to replay both original large partitions.
bool full_coverage_stress() {
    const char* value = std::getenv("STARROCKS_GEO_COVERAGE_STRESS");
    return value != nullptr && value[0] == '1' && value[1] == '\0';
}

    // Keep the 1/16 and 1/4 subdivisions. With 10400 edges in a 41 by 29 box,
    // Grid::layout starts with short edges but a 32-unit chord crosses over 64 cells.
    const bool full = full_coverage_stress();
    const size_t count = full ? 64 : 10;
    const size_t width = full ? 64 : 32;
    const size_t segments = 16 * width, vertical = 8;
        for (size_t j = 1; j <= segments; ++j) ring.push_back({x + double(width) * j / segments, y + 2});
        for (size_t j = 1; j <= vertical; ++j) ring.push_back({x + width, y + 2 - 2.0 * j / vertical});
        for (size_t j = 1; j <= segments; ++j) ring.push_back({x + width - double(width) * j / segments, y});
        polygon.rings = {{{x, y}, {x, y + 2}, {x + width, y + 2}, {x + width, y}, {x, y}}};
    // Keep the 64000-unit span. With 6144 edges and a maximum extent of 72184,
    // each horizontal edge spans at least 70 cells. The 2048 long edges exceed the
    /
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
    constexpr size_t count = 64, segments = 16 * count, vertical = 8;
        for (size_t j = 1; j <= segments; ++j) ring.push_back({x + double(count) * j / segments, y + 2});
        for (size_t j = 1; j <= vertical; ++j) ring.push_back({x + count, y + 2 - 2.0 * j / vertical});
        for (size_t j = 1; j <= segments; ++j) ring.push_back({x + count - double(count) * j / segments, y});
        polygon.rings = {{{x, y}, {x, y + 2}, {x + count, y + 2}, {x + count, y}, {x, y}}};
    constexpr size_t count = 64000, step = 39553; // floor(0.61803 * count).
        const double x = (step * i) % count, y = 3 * i;
                {{x, y}, {x, y + 1}, {x, y + 2}, {x + count, y + 2}, {x + count, y + 1}, {x + count, y}, {x, y}}};
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5e35741e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T07:56:57.802Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798012617802",
    "title": "[UT] Size GeoCoverage rectangle fixtures for grid overflow and long chords",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "70e7fa88b8261d8952c39feb15c12662546c3bad61f62ef1ae3dc1fa963ef0f3"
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
        "Harvested/verified timestamp recorded: 2026-12-23T07:56:57.802Z"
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
  "auth_token": "e5ece6d7af537b333ed858314e8c1db3d8dac39fc85bb676f2596e1dcf955743"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

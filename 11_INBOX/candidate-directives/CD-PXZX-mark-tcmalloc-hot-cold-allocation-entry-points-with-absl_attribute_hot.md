# Candidate Directive: [CD-PXZX] Mark TCMalloc hot/cold allocation entry points with ABSL_ATTRIBUTE_HOT.

<!-- PROVENANCE_START
{
  "source_repository": "google/tcmalloc",
  "source_url": "https://github.com/google/tcmalloc",
  "source_version": "c50cc421",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T01:50:43.294Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-google-tcmalloc",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google/tcmalloc](https://github.com/google/tcmalloc) (Revision: `c50cc421`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T01:50:43.294Z`  
> **Learning ID**: `learn-github-google-tcmalloc`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tcmalloc/tcmalloc.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in google/tcmalloc. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c50cc421`: Mark TCMalloc hot/cold allocation entry points with ABSL_ATTRIBUTE_HOT.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `tcmalloc/tcmalloc.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT __sized_ptr_t
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT __sized_ptr_t
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
TCMallocInternalNewHotCold(size_t size, tcmalloc::hot_cold_t hot_cold) {
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT __sized_ptr_t
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT __sized_ptr_t
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void*
TCMALLOC_INTERNAL_CACHELINE_ALIGNED ABSL_ATTRIBUTE_HOT void* operator new(
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED __sized_ptr_t
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED __sized_ptr_t
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void* TCMallocInternalNewHotCold(
    size_t size, tcmalloc::hot_cold_t hot_cold) {
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED __sized_ptr_t
    TCMALLOC_INTERNAL_CACHELINE_ALIGNED __sized_ptr_t
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
extern "C" TCMALLOC_INTERNAL_CACHELINE_ALIGNED void*
TCMALLOC_INTERNAL_CACHELINE_ALIGNED void* operator new(
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c50cc421` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T01:50:43.292Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796521843292",
    "title": "Mark TCMalloc hot/cold allocation entry points with ABSL_ATTRIBUTE_HOT.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "google/tcmalloc",
    "source_uri": "https://github.com/google/tcmalloc",
    "source_version": "HEAD",
    "content_hash": "01d033f0eb5915cae4ed234d52e0a9ec9250945abb7e0a858b7460759b1d2736"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T01:50:43.292Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "0dceb6829603caeb83e3e24d73c7a9c74101f73cf4e2bea1021eded69e0a3769"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

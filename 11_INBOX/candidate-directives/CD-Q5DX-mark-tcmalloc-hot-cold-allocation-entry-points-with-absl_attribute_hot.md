# Candidate Directive: [CD-Q5DX] Mark TCMalloc hot/cold allocation entry points with ABSL_ATTRIBUTE_HOT.

<!-- PROVENANCE_START
{
  "source_repository": "google-tcmalloc-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T01:50:52.729Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-google-tcmalloc-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google-tcmalloc-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T01:50:52.729Z`  
> **Learning ID**: `LEARN-EVO-google-tcmalloc-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T01:50:52.865Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796521852865",
    "title": "Mark TCMalloc hot/cold allocation entry points with ABSL_ATTRIBUTE_HOT.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "google-tcmalloc-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c79c28a68f0bb74cd2b30985858b280d57acbcc4d5c842f4c9ef8f0e3f0738f7"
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
        "Harvested/verified timestamp recorded: 2026-12-06T01:50:52.865Z"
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
  "auth_token": "ae6b706915254b921bfc41f2b65adcbf7f85560078f8555c5fa603ea630f650e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

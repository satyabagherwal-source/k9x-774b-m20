# Candidate Directive: [CD-BCF0] Unify the max capacity and slab resizing timers.

<!-- PROVENANCE_START
{
  "source_repository": "google/tcmalloc",
  "source_url": "https://github.com/google/tcmalloc",
  "source_version": "32b8883e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T13:28:11.676Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-google-tcmalloc",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [google/tcmalloc](https://github.com/google/tcmalloc) (Revision: `32b8883e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T13:28:11.676Z`  
> **Learning ID**: `learn-github-google-tcmalloc`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tcmalloc/background.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in google/tcmalloc. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `32b8883e`: Unify the max capacity and slab resizing timers.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `tcmalloc/background.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:

    // See if we should resize max capacities and/or the entire slab
    // once per size_class_max_capacity_resize_period. This period is
    // coprime to cpu_cache_shuffle_period and cpu_cache_shuffle_period.
      // See if we want to grow the slab and/or resize max capacities.
      if (now - last_size_class_max_capacity_resize >=
          size_class_max_capacity_resize_period) {
        if (Parameters::resize_size_class_max_capacity()) {
          tc_globals.cpu_cache().ResizeSizeClassMaxCapacities();
        }
        if (Parameters::per_cpu_caches_dynamic_slab_enabled()) {
          tc_globals.cpu_cache().ResizeSlabIfNeeded();
        }
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  absl::Time last_slab_resize_check = prev_time;
    // See if we should resize the slab once per cpu_cache_slab_resize_period.
    // This period is coprime to cpu_cache_shuffle_period and
    // cpu_cache_shuffle_period.
    const absl::Duration cpu_cache_slab_resize_period = 29 * sleep_time;

      if (Parameters::resize_size_class_max_capacity() &&
          now - last_size_class_max_capacity_resize >=
              size_class_max_capacity_resize_period) {
        tc_globals.cpu_cache().ResizeSizeClassMaxCapacities();
      // See if we need to grow the slab once every kCpuCacheSlabResizePeriod
      // when enabled.
      if (Parameters::per_cpu_caches_dynamic_slab_enabled() &&
          now - last_slab_resize_check >= cpu_cache_slab_resize_period) {
        tc_globals.cpu_cache().ResizeSlabIfNeeded();
        last_slab_resize_check = now;
      }

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `32b8883e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T13:28:11.674Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796304491674",
    "title": "Unify the max capacity and slab resizing timers.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "google/tcmalloc",
    "source_uri": "https://github.com/google/tcmalloc",
    "source_version": "HEAD",
    "content_hash": "bfabbc9b90519b82b4b520009d36c9b62b3226ed439b29ca5de1f93936ccdc4f"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-03T13:28:11.674Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "52b436cd50d85bed4c997734c2fa24c2888cedec41451e6eb5e23ad78e317849"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

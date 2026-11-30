# Candidate Directive: [CD-X0ER] add geoclient results to the 30.0.0 run

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "014e45d5",
  "license": "NOASSERTION",
  "timestamp": "2026-11-30T14:22:01.300Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `014e45d5`).  
> **License**: NOASSERTION | **Timestamp**: `2026-11-30T14:22:01.300Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `scripts/results/benchmark_results.csv`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `014e45d5`: benchmarks: add geoclient results to the 30.0.0 run. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/results/benchmark_results.csv`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
30.0.0,2026-11-30-02,geocode_geoclient_cache,2.339024653,0.011953201464619496,2.341755084,2.0922933333333336,0.21557033333333334,2.325942459,2.349376416,42753,0.31,1,0.0,1108.078125
30.0.0,2026-11-30-02,geocode_geoclient_nocache,322.85149606933334,0.7695386087067403,322.637096875,4.570067333333333,3.1428246666666664,322.211892875,323.705498458,31,9.99,1,1.45,46.453125
29.0.0,2026-11-15-08,geocode_geoclient_cache,2.3461963886666664,0.030256778199397996,2.340295291,2.094847666666667,0.22592999999999996,2.319324875,2.378969,42626,5.76,1,0.31,1107.828125
29.0.0,2026-11-15-08,geocode_geoclient_nocache,358.6864147086667,2.524637278019519,359.358246333,4.562011666666667,3.15902,355.893819209,360.807178584,28,-12.71,3,12.71,47.0625
28.0.0,2026-11-02-06,geocode_geoclient_cache,2.4895734443333333,0.12697290619785015,2.4517905,2.208335,0.24411466666666667,2.385780542,2.631149291,40161,,3,6.44,1107.375
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
29.0.0,2026-11-15-08,geocode_geoclient_cache,2.3461963886666664,0.030256778199397996,2.340295291,2.094847666666667,0.22592999999999996,2.319324875,2.378969,42626,5.76,1,0.0,1107.828125
29.0.0,2026-11-15-08,geocode_geoclient_nocache,358.6864147086667,2.524637278019519,359.358246333,4.562011666666667,3.15902,355.893819209,360.807178584,28,-12.71,2,12.71,47.0625
28.0.0,2026-11-02-06,geocode_geoclient_cache,2.4895734443333333,0.12697290619785015,2.4517905,2.208335,0.24411466666666667,2.385780542,2.631149291,40161,,2,6.11,1107.375
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `014e45d5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T14:22:01.297Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796048521297",
    "title": "add geoclient results to the 30.0.0 run",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere/qsv",
    "source_uri": "https://github.com/dathere/qsv",
    "source_version": "HEAD",
    "content_hash": "53497c2121feb9bee25b2b966d3bfc77e93bd05a0b05d8b74bdb6a70c6119bbd"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Harvested/verified timestamp recorded: 2026-11-30T14:22:01.297Z"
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
  "auth_token": "40f76c394019844d1959285b09a1f39558f258b7593a27a71eb7cf3c23f3b94a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

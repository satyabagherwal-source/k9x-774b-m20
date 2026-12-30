# Candidate Directive: [CD-4G27] tolerate dropped apps and bound throttle test keys

<!-- PROVENANCE_START
{
  "source_repository": "apache/incubator-pegasus",
  "source_url": "https://github.com/apache/incubator-pegasus",
  "source_version": "54cf831f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T17:37:52.975Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-incubator-pegasus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/incubator-pegasus](https://github.com/apache/incubator-pegasus) (Revision: `54cf831f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T17:37:52.975Z`  
> **Learning ID**: `learn-github-apache-incubator-pegasus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/meta/meta_split_service.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/incubator-pegasus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `54cf831f`: test): tolerate dropped apps and bound throttle test keys. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/meta/meta_split_service.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore register child request", app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore add child reply", app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore notify stop split request", request.app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore query child state request", app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    CHECK(app, "app({}) is not existed", app_name);
    CHECK(app, "app({}) is not existed", app_name);
    CHECK(app, "app({}) is not existed", request.app_name);
    CHECK(app, "app({}) is not existed", app_name);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `54cf831f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T17:37:52.973Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798652272973",
    "title": "tolerate dropped apps and bound throttle test keys",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/incubator-pegasus",
    "source_uri": "https://github.com/apache/incubator-pegasus",
    "source_version": "HEAD",
    "content_hash": "acf4a03d1db008f92af67ec35c176e249d63ac831a5beb9f765a11418c7f9353"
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
        "Harvested/verified timestamp recorded: 2026-12-30T17:37:52.973Z"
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
  "auth_token": "59605c0539a7c932a5bd8017fa9eeafa084da41de794a399b613bb9259519f55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

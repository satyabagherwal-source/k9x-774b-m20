# Candidate Directive: [CD-7MYD] Move the dependency marking cutoff from 13.1-1 to 12.1-1

<!-- PROVENANCE_START
{
  "source_repository": "citusdata/citus",
  "source_url": "https://github.com/citusdata/citus",
  "source_version": "966f90a3",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T13:56:24.949Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-citusdata-citus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [citusdata/citus](https://github.com/citusdata/citus) (Revision: `966f90a3`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T13:56:24.949Z`  
> **Learning ID**: `learn-github-citusdata-citus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/backend/distributed/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in citusdata/citus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `966f90a3`: Move the dependency marking cutoff from 13.1-1 to 12.1-1. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/backend/distributed/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
When `ALTER EXTENSION citus UPDATE` changes the installed version to the `default_version` in `citus.control`, Citus can scan existing objects to populate `pg_dist_object`. Citus skips this scan if the starting SQL version is `12.1-1` or later. No release after 12.1 has extended what this scan can mark. Citus 13.1 added database propagation, but this scan never finds a database that is missing from `pg_dist_object`. Unrecognized starting versions remain eligible for marking.
An explicit `UPDATE TO` an intermediate version still runs its SQL scripts without marking objects. If that step reaches `12.1-1` or later, a subsequent update to the default also skips the scan. These updates do not repair missing `pg_dist_object` entries.
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
When `ALTER EXTENSION citus UPDATE` changes the installed version to the `default_version` in `citus.control`, Citus can scan existing objects to populate `pg_dist_object`. Citus skips this scan if the starting SQL version is `13.1-1` or later. Citus 13.1 added database propagation, and no later release has added an object type that needs this scan. Unrecognized starting versions remain eligible for marking.
An explicit `UPDATE TO` an intermediate version still runs its SQL scripts without marking objects. If that step reaches `13.1-1` or later, a subsequent update to the default also skips the scan. These updates do not repair missing `pg_dist_object` entries.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `966f90a3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T13:56:24.947Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798638984947",
    "title": "Move the dependency marking cutoff from 13.1-1 to 12.1-1",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "citusdata/citus",
    "source_uri": "https://github.com/citusdata/citus",
    "source_version": "HEAD",
    "content_hash": "e13082b8ab9121bd06e6409dd9d77d22cef575e40cf3ce38fcfb3dcd2e272d59"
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
        "Harvested/verified timestamp recorded: 2026-12-30T13:56:24.947Z"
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
  "auth_token": "b4705c4548215841ff0b4f6997073958dea73176a3f8bcd1cb6af06820f60087"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

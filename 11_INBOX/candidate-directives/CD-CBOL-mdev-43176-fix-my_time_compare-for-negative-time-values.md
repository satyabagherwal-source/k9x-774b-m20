# Candidate Directive: [CD-CBOL] MDEV-43176 Fix my_time_compare() for negative TIME values

<!-- PROVENANCE_START
{
  "source_repository": "MariaDB/server",
  "source_url": "https://github.com/MariaDB/server",
  "source_version": "1ef842e9",
  "license": "GPL-2.0",
  "timestamp": "2026-12-12T07:54:04.197Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mariadb-server",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MariaDB/server](https://github.com/MariaDB/server) (Revision: `1ef842e9`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-12T07:54:04.197Z`  
> **Learning ID**: `learn-github-mariadb-server`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `mysql-test/main/type_temporal_innodb.result`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MariaDB/server. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1ef842e9`: MDEV-43176 Fix my_time_compare() for negative TIME values. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `mysql-test/main/type_temporal_innodb.result`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#
# MDEV-43176 TIME range scan: my_time_compare() compared signed packed values as
# unsigned, so a negative constant truncated to 00:00:00 made the range
# open and lost the row equal to the truncated bound.
#
CREATE TABLE t1 (id INT PRIMARY KEY, a TIME(0), KEY ka (a)) ENGINE=InnoDB;
INSERT INTO t1 VALUES (1,'00:00:01'), (2,'00:00:00'), (3,'-00:00:01'), (4,'12:00:00');
SELECT id FROM t1 IGNORE INDEX (ka) WHERE a >= '-00:00:00.000001' ORDER BY id;
id
1
2
4
SELECT id FROM t1 FORCE INDEX (ka) WHERE a >= '-00:00:00.000001' ORDER BY id;
id
1
2
4
SELECT id FROM t1 FORCE INDEX (ka) WHERE a > '-00:00:00.000001' ORDER BY id;
id
1
2
4
SELECT id FROM t1 FORCE INDEX (ka) WHERE a >= '-00:00:00' ORDER BY id;
id
1
2
4
DROP TABLE t1;
#
# Negative stored values against negative constants, hours > 24
#
CREATE TABLE t1 (id INT PRIMARY KEY, a TIME(1), KEY ka (a)) ENGINE=InnoDB;
INSERT INTO t1 VALUES (1,'-100:00:00'), (2,'-00:00:05'), (3,'-00:00:01'),
(4,'-00:00:00.5'), (5,'00:00:00'), (6,'00:00:01'),
(7,'100:00:00');
SELECT id FROM t1 IGNORE INDEX (ka) WHERE a >= '-00:00:00.5' ORDER BY id;
id
4
5
6
7
SELECT id FROM t1 FORCE INDEX (ka) WHERE a >= '-00:00:00.5' ORDER BY id;
id
4
5
6
7
SELECT id FROM t1
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1ef842e9` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T07:54:04.195Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797062044195",
    "title": "MDEV-43176 Fix my_time_compare() for negative TIME values",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MariaDB/server",
    "source_uri": "https://github.com/MariaDB/server",
    "source_version": "HEAD",
    "content_hash": "7269341fddb2f71400d6fd41ccfa7a14026f6dc3a6ee9815ad0f1953cf3298ff"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T07:54:04.195Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b305a7c0ccbbbf0d535d77711e9e802eaadc60ea1c57c41150eac4aec0160177"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

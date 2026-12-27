# Candidate Directive: [CD-08QL] [#41701] DocDB: Fix DISTINCT with a pushed-down hash column IN list

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte/yugabyte-db",
  "source_url": "https://github.com/yugabyte/yugabyte-db",
  "source_version": "e0f0b4f3",
  "license": "NOASSERTION",
  "timestamp": "2026-12-27T11:39:40.989Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yugabyte-yugabyte-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db) (Revision: `e0f0b4f3`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-27T11:39:40.989Z`  
> **Learning ID**: `learn-github-yugabyte-yugabyte-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/postgres/src/test/regress/expected/yb.orig.hash_in_queries.out`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `21381243`: [#41701] DocDB: Fix DISTINCT with a pushed-down hash column IN list. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/postgres/src/test/regress/expected/yb.orig.hash_in_queries.out`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
-- GHI #41701
-- DISTINCT on a prefix that includes range columns, with an IN list on the hash
-- columns and no other condition. The error needs two listed keys in one tablet,
-- so the indexes have one tablet. Both settings must return the same rows.
CREATE TABLE test_distinct_hash_in (h1 int, h2 int, r1 int, r2 int, r3 int);
CREATE INDEX test_distinct_hash_in_h1 ON test_distinct_hash_in (h1 HASH, r1 ASC, r2 DESC, r3 ASC) SPLIT INTO 1 TABLETS;
CREATE INDEX test_distinct_hash_in_h1_h2 ON test_distinct_hash_in ((h1, h2) HASH, r1 ASC) SPLIT INTO 1 TABLETS;
INSERT INTO test_distinct_hash_in SELECT i % 4, i % 3, (i / 4) % 2, i % 5, i % 7 FROM generate_series(1, 840) i;
CREATE TABLE test_distinct_hash_in_outer (k int);
INSERT INTO test_distinct_hash_in_outer VALUES (1), (2), (9);
\set H1 '/*+ IndexOnlyScan(test_distinct_hash_in test_distinct_hash_in_h1) */'
\set H2 '/*+ IndexOnlyScan(test_distinct_hash_in test_distinct_hash_in_h1_h2) */'
\set BNL '/*+ Leading((o i)) YbBatchedNL(o i) IndexOnlyScan(i test_distinct_hash_in_h1) */'
\set Q1 'SELECT DISTINCT h1, r1 FROM test_distinct_hash_in WHERE h1 IN (1, 2, 3) ORDER BY h1, r1;'
\set Q2 'SELECT count(*), sum(h1 * 1000 + r1 * 100 + r2 * 10 
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `21381243` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T11:39:40.987Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798371580987",
    "title": "[#41701] DocDB: Fix DISTINCT with a pushed-down hash column IN list",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte/yugabyte-db",
    "source_uri": "https://github.com/yugabyte/yugabyte-db",
    "source_version": "HEAD",
    "content_hash": "451b9efec4f015ca05de12408fdee6a645ffc90580189b58f03d3136fce90b03"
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
        "Harvested/verified timestamp recorded: 2026-12-27T11:39:40.987Z"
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
  "auth_token": "ba542318e6d66c807b52fff662d76df8fc6156d50590f1425ea9b3cc0fe135ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

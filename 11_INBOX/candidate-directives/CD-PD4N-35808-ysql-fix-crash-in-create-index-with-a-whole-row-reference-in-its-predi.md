# Candidate Directive: [CD-PD4N] [#35808] YSQL: Fix crash in CREATE INDEX with a whole-row reference in its predi

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte/yugabyte-db",
  "source_url": "https://github.com/yugabyte/yugabyte-db",
  "source_version": "0075e7df",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T12:50:49.656Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yugabyte-yugabyte-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db) (Revision: `0075e7df`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T12:50:49.656Z`  
> **Learning ID**: `learn-github-yugabyte-yugabyte-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/postgres/src/backend/access/yb_scan/yb_scan_core.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fdac1dd3`: [#35808] YSQL: Fix crash in CREATE INDEX with a whole-row reference in its predicate or expressions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/postgres/src/backend/access/yb_scan/yb_scan_core.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
		if (attnum == InvalidAttrNumber)
		{
			/*
			 * A whole-row reference in the index expressions or predicate.
			 * ybcBuildRequiredAttrs fetches every column for a varattno 0
			 * target.
			 */
			var = makeVar(varno,
						  InvalidAttrNumber,
						  RelationGetForm(relation)->reltype,
						  -1,		/* typmod */
						  InvalidOid,	/* collation */
						  0);		/* varlevelsup */
		}
		else
		{
			/*
			 * Only non-system columns should be in required_attrs. ybctid is
			 * handled separately above, and other system columns cannot be
			 * indexed.
			 */
			Assert(attnum > 0);
			/*
			 * Verify the column exists and is not dropped. The parser should
			 * have already rejected any attempt to create an index on a
			 * dropped or non-existent column, so this is just a sanity check.
			 */
			Assert(attnum <= tupdesc->natts);
			attr = TupleDescAttr(tupdesc, attnum - 1);
			Assert(!attr->attisdropped);

			var = makeVar(varno,
						  attnum,
						  attr->atttypid,
						  attr->atttypmod,
						  attr->attcollation,
						  0);	/* varlevelsup */
		}
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
		/*
		 * Only non-system columns should be in required_attrs. ybctid is
		 * handled separately above, and other system columns cannot be indexed.
		 */
		Assert(attnum > 0);
		/*
		 * Verify the column exists and is not dropped. The parser should have
		 * already rejected any attempt to create an index on a dropped or
		 * non-existent column, so this is just a sanity check.
		 */
		Assert(attnum <= tupdesc->natts);
		attr = TupleDescAttr(tupdesc, attnum - 1);
		Assert(!attr->attisdropped);

		var = makeVar(varno,
					  attnum,
					  attr->atttypid,
					  attr->atttypmod,
					  attr->attcollation,
					  0);	/* varlevelsup */
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fdac1dd3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:50:49.654Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797425449654",
    "title": "[#35808] YSQL: Fix crash in CREATE INDEX with a whole-row reference in its predi",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte/yugabyte-db",
    "source_uri": "https://github.com/yugabyte/yugabyte-db",
    "source_version": "HEAD",
    "content_hash": "f2daa473b7ff852eddda0266ba2c635a50032eb85328c42486c1e301ed313435"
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
        "Harvested/verified timestamp recorded: 2026-12-16T12:50:49.654Z"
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
  "auth_token": "9ba271774fc52d70a194a596ea55067b1b536a0d8125200a54d962e168a617a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

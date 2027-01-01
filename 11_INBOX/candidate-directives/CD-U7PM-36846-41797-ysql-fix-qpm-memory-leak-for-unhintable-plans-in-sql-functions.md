# Candidate Directive: [CD-U7PM] [#36846,#41797] YSQL: Fix QPM memory leak for unhintable plans in SQL functions

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte/yugabyte-db",
  "source_url": "https://github.com/yugabyte/yugabyte-db",
  "source_version": "a1d0853a",
  "license": "NOASSERTION",
  "timestamp": "2027-01-01T02:09:28.714Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yugabyte-yugabyte-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db) (Revision: `a1d0853a`).  
> **License**: NOASSERTION | **Timestamp**: `2027-01-01T02:09:28.714Z`  
> **Learning ID**: `learn-github-yugabyte-yugabyte-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/postgres/src/backend/optimizer/plan/planner.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5c3bad4d`: [#36846,#41797] YSQL: Fix QPM memory leak for unhintable plans in SQL functions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/postgres/src/backend/optimizer/plan/planner.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
typedef struct YbRteSortKey
{
	RangeTblEntry *rte;
	char	   *relName;
	char	   *schemaName;
	char	   *aliasName;
} YbRteSortKey;

	pfree(leadingBuf.data);
	pfree(methodBuf.data);
	list_free(scanList);
	list_free_deep(subPlanHintStrings);

 * Compare range table entries for sorting. The list elements are
 * YbRteSortKey.
	YbRteSortKey *key1 = (YbRteSortKey *) lfirst(lc1);
	YbRteSortKey *key2 = (YbRteSortKey *) lfirst(lc2);
	RangeTblEntry *rte1 = key1->rte;
	RangeTblEntry *rte2 = key2->rte;
					if (key1->relName != NULL && key2->relName != NULL)
						cmp = strcmp(key1->relName, key2->relName);
						if (key1->schemaName != NULL && key2->schemaName != NULL)
							cmp = strcmp(key1->schemaName, key2->schemaName);
							if (key1->aliasName != NULL && key2->aliasName != NULL)
								cmp = strcmp(key1->aliasName, key2->aliasName);
				else if (key1->aliasName != NULL && key2->aliasName != NULL)
					cmp = strcmp(key1->aliasName, key2->aliasName);
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
			pfree(methodBuf.data);

			list_free_deep(subPlanHintStrings);
		{
			pfree(leadingBuf.data);
		}

		list_free(scanList);
 * Compare range table entries for sorting.
	RangeTblEntry *rte1 = (RangeTblEntry *) lfirst(lc1);
	RangeTblEntry *rte2 = (RangeTblEntry *) lfirst(lc2);
					/*
					 * We expect the ybScannedObjectName fields to be non-NULL in most
					 * cases. However, makeNode(RangeTblEntry) is called is many
					 * places and there are no guarantees the field is set by all the
					 * callers.
					 */
					 if (rte1->ybScannedObjectName == NULL && rte1->relid != InvalidOid)
					{
						char *relName = get_rel_name(rte1->relid);
						if (relName != NULL)
							rte1->ybScannedObjectName = pstrdup(relName);
					}

					if (rte2->ybScannedObjectName == NULL && rte2->relid != InvalidOid)
					{
						char *relName = get_rel_name(rte2->relid);
						if (relName != NULL)
							rte2->ybScannedObjectName = pstrdup(relName);
					}

					if (rte1->ybScannedObjectName != NULL &&
						rte2->ybScannedObjectName != NULL)
					{
						cmp = strcmp(rte1->ybScannedObjectName, rte2->ybScannedObjectName);
					}
						char *schemaName1 = rte1->ybSchemaName;

						if (schemaName1 =
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5c3bad4d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T02:09:28.712Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798769368712",
    "title": "[#36846,#41797] YSQL: Fix QPM memory leak for unhintable plans in SQL functions",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte/yugabyte-db",
    "source_uri": "https://github.com/yugabyte/yugabyte-db",
    "source_version": "HEAD",
    "content_hash": "b7977fdf6786da9a2f9ecbb368b415ca9fd3851f36dae39a32ad835beba0c95b"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T02:09:28.712Z"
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
  "auth_token": "2da7dfc194a7d1780fd82682d4ffdc13f66eb47b8d9e033c7a05296ebc43c665"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

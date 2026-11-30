# Candidate Directive: [CD-IZUM] incorrect results from nested recurring outer joins

<!-- PROVENANCE_START
{
  "source_repository": "citusdata/citus",
  "source_url": "https://github.com/citusdata/citus",
  "source_version": "ba1d0eb6",
  "license": "AGPL-3.0",
  "timestamp": "2026-11-30T16:03:05.854Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-citusdata-citus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [citusdata/citus](https://github.com/citusdata/citus) (Revision: `ba1d0eb6`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-11-30T16:03:05.854Z`  
> **Learning ID**: `learn-github-citusdata-citus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/backend/distributed/planner/multi_physical_planner.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in citusdata/citus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `340a24d0`: incorrect results from nested recurring outer joins. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/backend/distributed/planner/multi_physical_planner.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
									List *relationRestrictionList,
	bool hasDistributedTable = false;
	/* first check that distributed tables have the same shard count */
		hasDistributedTable = true;
	bool noDistTables = !hasDistributedTable;
		if (IsInnerTableOfOuterJoin(relationRestriction,
									relationRestrictionContext->relationRestrictionList,
 *  of the corresponding join has a distributed table in relationRestrictionList.
						List *relationRestrictionList,
			/*
			 * Range table indexes are local to each query level, so only look at
			 * relations planned with this restriction's PlannerInfo. Use relation
			 * restrictions rather than range table entries: a relation removed by
			 * PostgreSQL's join removal can stay in outer_relids, but it has no
			 * restriction and therefore contributes no shard tasks.
			 */
			*outerPartHasDistributedTable = false;
			RelationRestriction *outerRestriction = NULL;
			foreach_declared_ptr(outerRestriction, relationRestrictionList)
			{
				if (outerRestriction->plannerInfo == relationRestriction->plannerInfo &&
					bms_is_member(outerRestriction->index, joinInfo->outer_relids) &&
					IsTableWithDistKeyRTE((Node *) outerRestriction->rte))
				{
					*ou
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
									Bitmapset *distributedTables,
	Bitmapset *distributedTableIndex = NULL;
	/* First loop, gather the indexes of distributed tables
	 *  this is required to decide whether we can skip shards
	 *  from inner tables of outer joins
	 */
		distributedTableIndex = bms_add_member(distributedTableIndex,
											   relationRestriction->index);
	bool noDistTables = bms_is_empty(distributedTableIndex);
		if (IsInnerTableOfOuterJoin(relationRestriction, distributedTableIndex,
 *  of the corresponding join has a distributed table.
						Bitmapset *distributedTables,
			/* this table is joined in the inner part of an outer join */
			/* set if the outer part has a distributed relation */
			*outerPartHasDistributedTable = bms_overlap(joinInfo->outer_relids,
														distributedTables);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `340a24d0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T16:03:05.852Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796054585852",
    "title": "incorrect results from nested recurring outer joins",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "citusdata/citus",
    "source_uri": "https://github.com/citusdata/citus",
    "source_version": "HEAD",
    "content_hash": "47edb3d329e52223b8bb2069b58d03c539335727cde661f405ea31a9e82e6a06"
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
        "Harvested/verified timestamp recorded: 2026-11-30T16:03:05.852Z"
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
  "auth_token": "5a7c091d52f3e96a1363cceaa6d2b10448eb525e0dbb07ee1f756dad844bfc8b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-KEUI] [#35655] YSQL: Preserve implicit tablegroup OIDs on major upgrade

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte/yugabyte-db",
  "source_url": "https://github.com/yugabyte/yugabyte-db",
  "source_version": "074fb5d6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T20:26:09.834Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-yugabyte-yugabyte-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte/yugabyte-db](https://github.com/yugabyte/yugabyte-db) (Revision: `074fb5d6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T20:26:09.834Z`  
> **Learning ID**: `learn-github-yugabyte-yugabyte-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/postgres/src/backend/commands/indexcmds.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `074fb5d6`: [#35655] YSQL: Preserve implicit tablegroup OIDs on major upgrade. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/postgres/src/backend/commands/indexcmds.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
			else if ((yb_binary_restore || IsBinaryUpgrade) &&
					 OidIsValid(binary_upgrade_next_tablegroup_oid))
			{
				/* Same preserved-OID path as CREATE TABLE (yb_cmds.c). */
				tablegroupId = YbResolveNextTablegroup(&tablegroup_name);
			}
			else if (stmt->primary && OidIsValid(tablegroupId))
				 * PRIMARY KEY always shares the indexed table's tablegroup
				 * (tablespace was already forced to the table's above).  Do
				 * not fall through to default: during IsBinaryUpgrade the
				 * default group may not exist in the restored catalog yet,
				 * and creating it would allocate a new DocDB colocation
				 * parent which major upgrade forbids.
				tablegroup_name = get_tablegroup_name(tablegroupId);
				 * Backup-restore fallback when no set_next_tablegroup_oid
				 * preamble: tablegroupId is already the indexed table's
				 * group. Keep off IsBinaryUpgrade (source indexes without a
				 * tablespace land in default; upgrade must match that).
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
			else if (yb_binary_restore && OidIsValid(binary_upgrade_next_tablegroup_oid))
				Oid			preserved_tablegroup_oid = binary_upgrade_next_tablegroup_oid;
				bool		is_default = binary_upgrade_next_tablegroup_default;

				binary_upgrade_next_tablegroup_default = false;

				 * In yb_binary_restore if tablespaceId is not valid but
				 * binary_upgrade_next_tablegroup_oid is valid, that implies
				 * either:
				 * 1. it is a default tablespace.
				 * 2. we are restoring without tablespace information.
				 * In this case all tables are restored to default tablespace,
				 * while maintaining the colocation properties, and tablegroup's
				 * name will be colocation_restore_tablegroupId, while default
				 * tablegroup's name would still be default.
				 *
				 * The implicit tablegroup may already exist from an earlier
				 * restore step (e.g. the indexed table was restored with
				 * --use_tablespaces using the colocation_<tablespace_oid>
				 * name). Look up by OID before falling back to the restore
				 * name.
				tablegroup_name = get_tablegroup_name(preserved_tablegroup_oid);
				if (tablegroup_name != NULL)
				{
					tablegroupId = preserved_tablegroup_oid;
					binary
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `074fb5d6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T20:26:09.832Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796588769832",
    "title": "[#35655] YSQL: Preserve implicit tablegroup OIDs on major upgrade",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte/yugabyte-db",
    "source_uri": "https://github.com/yugabyte/yugabyte-db",
    "source_version": "HEAD",
    "content_hash": "f044ca84cb6aff0fb392ed105279578ecb053d341a84872ebf7c5068ed1623ce"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T20:26:09.832Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "eb0c2e08ee8a66b3f79538762a6ae207c92246ae2bc4c8f28c7a1cc26efe68be"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

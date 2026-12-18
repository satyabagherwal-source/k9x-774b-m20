# Candidate Directive: [CD-2ML0] Preserve dlt staging and sync cursors on upgrade (SDK-999 follow-up

<!-- PROVENANCE_START
{
  "source_repository": "topoteretes/cognee",
  "source_url": "https://github.com/topoteretes/cognee",
  "source_version": "6608d434",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T05:08:35.412Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-topoteretes-cognee",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [topoteretes/cognee](https://github.com/topoteretes/cognee) (Revision: `6608d434`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T05:08:35.412Z`  
> **Learning ID**: `learn-github-topoteretes-cognee`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cognee/infrastructure/databases/postgres/admin.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in topoteretes/cognee. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `db0c405b`: migrations): Preserve dlt staging and sync cursors on upgrade (SDK-999 follow-up). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `cognee/infrastructure/databases/postgres/admin.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
# Ends the sessions connected to a database that this role may signal: DROP DATABASE and
# ALTER DATABASE ... RENAME both refuse a database another session is connected to.
_TERMINATE_PERMITTED_SESSIONS = (
    "SELECT pg_terminate_backend(pid) "
    "FROM pg_stat_activity AS activity "
    "JOIN pg_roles AS target_role ON target_role.oid = activity.usesysid "
    "WHERE datname = :db AND pid <> pg_backend_pid() "
    "AND (current_setting('is_superuser')::boolean OR "
    "(NOT target_role.rolsuper AND "
    "(pg_has_role(activity.usesysid, 'USAGE') OR "
    "pg_has_role('pg_signal_backend', 'USAGE'))))"
)
class RenameDatabase(DDLElement):
    def __init__(self, db_name: str, new_name: str) -> None:
        self.db_name = _validate_database_identifier(db_name)
        self.new_name = _validate_database_identifier(new_name)


@compiles(RenameDatabase)
def _compile_rename_database(element: RenameDatabase, compiler, **kwargs) -> str:
    quote = compiler.preparer.quote
    return f"ALTER DATABASE {quote(element.db_name)} RENAME TO {quote(element.new_name)}"


            await connection.execute(text(_TERMINATE_PERMITTED_SESSIONS), {"db": db_name})


async def rename_pg_database(
   
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
            await connection.execute(
                text(
                    "SELECT pg_terminate_backend(pid) "
                    "FROM pg_stat_activity AS activity "
                    "JOIN pg_roles AS target_role ON target_role.oid = activity.usesysid "
                    "WHERE datname = :db AND pid <> pg_backend_pid() "
                    "AND (current_setting('is_superuser')::boolean OR "
                    "(NOT target_role.rolsuper AND "
                    "(pg_has_role(activity.usesysid, 'USAGE') OR "
                    "pg_has_role('pg_signal_backend', 'USAGE'))))"
                ),
                {"db": db_name},
            )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `db0c405b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T05:08:35.410Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797570515410",
    "title": "Preserve dlt staging and sync cursors on upgrade (SDK-999 follow-up",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "topoteretes/cognee",
    "source_uri": "https://github.com/topoteretes/cognee",
    "source_version": "HEAD",
    "content_hash": "e10b070b4184caeb22b1220fcf6ca7bf93cfb7d6273eff933e23d6daec13445a"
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
        "Harvested/verified timestamp recorded: 2026-12-18T05:08:35.410Z"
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
  "auth_token": "82ff8cf0346e4cdee2d3181cdfdcc80cbe22ca4420a5594045410125da21f127"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

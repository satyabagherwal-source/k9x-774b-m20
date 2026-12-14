# Candidate Directive: [CD-M3EU] Skip old dlt staging that cannot be deleted (SDK-910)

<!-- PROVENANCE_START
{
  "source_repository": "topoteretes/cognee",
  "source_url": "https://github.com/topoteretes/cognee",
  "source_version": "e05a87be",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T11:20:57.798Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-topoteretes-cognee",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [topoteretes/cognee](https://github.com/topoteretes/cognee) (Revision: `e05a87be`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T11:20:57.798Z`  
> **Learning ID**: `learn-github-topoteretes-cognee`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `cognee/modules/migrations/versions/drop_name_keyed_dlt_staging.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in topoteretes/cognee. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `acb5bc68`: migrations): Skip old dlt staging that cannot be deleted (SDK-910). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `cognee/modules/migrations/versions/drop_name_keyed_dlt_staging.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:

The cleanup is not needed for anything to work: nothing reads the old staging. So a name
whose staging cannot be deleted (a permission, a session that cannot be ended) is logged
and skipped, and the entry carries on and completes. A failed entry would block every
write to the dataset over leftovers, and what is skipped stays on disk.
        try:
            if relational_config.db_provider == "postgres":
                if await _staging_database_exists(db_name):
                    await drop_pg_database_if_exists(
                        db_name=db_name,
                        host=relational_config.db_host,
                        port=relational_config.db_port,
                        username=relational_config.db_username,
                        password=relational_config.db_password,
                    )
                    deleted.append(db_name)
            elif relational_config.db_provider == "sqlite":
                deleted += await asyncio.to_thread(
                    _delete_staging_files, relational_config.db_path, db_name, safe_name
            deleted += await asyncio.to_thread(_delete_pipeline_dirs, safe_name)
        except Exception:
            # Leftove
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        if relational_config.db_provider == "postgres":
            if await _staging_database_exists(db_name):
                await drop_pg_database_if_exists(
                    db_name=db_name,
                    host=relational_config.db_host,
                    port=relational_config.db_port,
                    username=relational_config.db_username,
                    password=relational_config.db_password,
                deleted.append(db_name)
        elif relational_config.db_provider == "sqlite":
            deleted += await asyncio.to_thread(
                _delete_staging_files, relational_config.db_path, db_name, safe_name
        deleted += await asyncio.to_thread(_delete_pipeline_dirs, safe_name)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `acb5bc68` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T11:20:57.796Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797247257796",
    "title": "Skip old dlt staging that cannot be deleted (SDK-910)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "topoteretes/cognee",
    "source_uri": "https://github.com/topoteretes/cognee",
    "source_version": "HEAD",
    "content_hash": "c529db42e66719f97d0ea23e598716d93f0fe6cf77f8cd694b3b2985be20ee3b"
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
        "Harvested/verified timestamp recorded: 2026-12-14T11:20:57.796Z"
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
  "auth_token": "b069946935d369a6704e9ba839be5e862ba579cfe201eaa3a974de2d8312a979"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

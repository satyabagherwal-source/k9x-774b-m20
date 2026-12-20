# Candidate Directive: [CD-D6W9] Two-Phase DDL Recovery Non-Regression Invariant

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:08:06.227Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:08:06.227Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing durable, multi-step asynchronous catalog procedures with two-phase execution (Validation/Prepare $\to$ Distributed Remote Alteration $\to$ Metadata Commit), recovery replay branches MUST NOT re-evaluate business semantic validations that can fail against post-alter physical states. Validations MUST execute strictly during the initial pre-alter phase.

**WHY**:
In a distributed database, if the coordinator crashes after issuing physical alteration commands to storage nodes (e.g., region splits, column additions, compaction option updates) but before updating the persistent catalog schema, the procedure engine resumes from the last persistent checkpoint (`UpdateMetadata`). If the recovery path re-runs semantic validation against the partially committed or newly locked catalog state, the validation can fail. This aborts the procedure, leaving the physical storage engine and the central catalog in an unrecoverable, out-of-sync split-brain state.

**WHEN TO APPLY**:
Apply to any distributed orchestrator, consensus-backed workflow engine (Temporal, Raft state machines, DB DDL coordinators), or transactional multi-service saga executing split-phase commits across heterogeneous storage layers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Metasrv DDL Procedure Engine: Two-Phase Metadata Update Replay
impl AlterTableProcedure {
    pub async fn on_prepare(&mut self, ctx: &mut Context) -> Result<Status> {
        // Phase 1: STRICT VALIDATION run exactly once on procedure admission
        let table_info = self.load_locked_table_info(ctx).await?;
        
        // Semantic validation checks invariants (e.g., rejecting non-null tag defaults)
        let validated_new_info = AlterTableExecutor::validate_and_build_new_table_info(
            &table_info,
            self.data.task.alter_table.clone(),
        )?;
        
        self.new_table_info = Some(validated_new_info);
        // Persist checkpoint to state store before dispatching physical mutations
        Ok(Status::executing(true))
    }

    pub async fn on_update_metadata(&mut self, ctx: &mut Context) -> Result<Status> {
        let table_info_value = self.data.table_info_value.as_ref().unwrap();

        let new_info = match &self.new_table_info {
            Some(cached) => cached.clone(),
            // Recovery branch: When metasrv crashed and recovered at this step,
            // the datanodes HAVE ALREADY altered their regions on disk.
            // DO NOT re-run validation here; build unconditionally to avoid catalog desync.
            None => AlterTableExecutor::build_new_table_info(
                &table_info_value.table_info,
                self.data.task.alter_table.clone(),
            )
            .inspect_err(|e| {
                error!(e; "Failed to rebuild metadata during WAL replay for table {}", self.table_id());
            })?,
        };

        self.commit_catalog_update(ctx, new_info).await?;
        Ok(Status::Done)
    }
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:08:06.438Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754086438",
    "title": "Two-Phase DDL Recovery Non-Regression Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "greptimeteam-greptimedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "34ba30f20afd913d95c44fd9af3e0a6156e944f2f363f20529e6d6b62688d1f3"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-20T08:08:06.439Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "0bc8d617b1675fa988319fc97e14c71182cc62393d0c30fcb49a832dc47379a1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

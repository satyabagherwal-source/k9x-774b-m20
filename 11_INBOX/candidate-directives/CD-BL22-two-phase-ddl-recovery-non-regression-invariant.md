# Candidate Directive: [CD-BL22] Two-Phase DDL Recovery Non-Regression Invariant

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "d737a5ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T08:06:51.482Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `d737a5ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T08:06:51.482Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Re-running validation during the recovery/commit phase
pub async fn on_update_metadata(&mut self, ctx: &mut Context) -> Result<Status> {
    // CRITICAL BUG: If validation fails here during crash-recovery, datanodes remain altered
    // while the catalog update is rejected, creating permanent state divergence.
    let new_info = AlterTableExecutor::validate_and_build_new_table_info(
        &table_info_value.table_info,
        self.data.task.alter_table.clone(),
    )?; // <-- NEVER execute semantic rejection logic in post-alter commit steps
    self.commit_catalog_update(ctx, new_info).await?;
    Ok(Status::Done)
}
```

**VERIFICATION METHOD**:
Inject a kill signal (`SIGKILL`) or simulate a crash after physical region alteration completes but prior to catalog commit. Verify via automated integration test that the recovery loop resumes and drives the procedure to `Status::Done` without throwing semantic validation errors:
```rust
#[tokio::test]
async fn test_on_update_metadata_resumes_without_revalidation() {
    let ddl_context = new_ddl_context(mock_datanodes());
    let mut procedure = AlterTableProcedure::new_at_state(
        TableState::UpdateMetadata,
        sparse_tag_default_task()
    );
    // Must complete successfully without calling check_sparse_mito_alter_tag_defaults
    assert!(procedure.execute(&ddl_context).await.is_ok());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:06:51.480Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754011480",
    "title": "Two-Phase DDL Recovery Non-Regression Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GreptimeTeam/greptimedb",
    "source_uri": "https://github.com/GreptimeTeam/greptimedb",
    "source_version": "HEAD",
    "content_hash": "ec3061d1ecc689a8f41739f167f2b8174eebdc58be9df86042d23d62ff16f1e1"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:06:51.480Z"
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
  "auth_token": "ddbf20ce9e424375a3a4b205d92109f6f3f0300ff1a3ee30cd9e6c1db83bebf0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

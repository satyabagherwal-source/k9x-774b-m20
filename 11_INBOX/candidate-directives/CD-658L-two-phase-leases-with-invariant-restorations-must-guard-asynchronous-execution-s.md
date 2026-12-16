# Candidate Directive: [CD-658L] Two-Phase Leases with Invariant Restorations Must Guard Asynchronous Execution Starts

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:51:55.862Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:51:55.862Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an entity claims an exclusive lease or increments an attempt counter over a persisted resource before executing an asynchronous operation, the lease reservation MUST remain tentative. If the asynchronous operation fails to start, the system MUST verify that no intervening state transitions occurred and transactionally withdraw the lease, restoring previous status, exact attempt counters, and execution timestamps. Systems MUST NOT allow unconfirmed attempt increments to persist across initiation failures.

**WHY**:
Incrementing attempt counters or mutating ledger states prior to confirming thread execution breaks downstream idempotent task tracking. Build artifacts, cached diffs, and verification receipts keyed by attempt ID become orphaned. Subsequent builds fail or miss recent workspace edits because the attempt sequence was incremented despite zero compute having occurred.

**WHEN TO APPLY**:
Apply to any distributed or local actor orchestration engine, distributed lock manager, task queue consumer, or state machine where lease acquisition precedes long-running process spawning.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone)]
pub struct LeaseReservation<T> {
    pub resource_id: String,
    pub attempt: u32,
    pub expected_sequence: u64,
    pub rollback_state: Option<T>,
}

pub struct TransactionalTaskManager<L: TaskLedger> {
    ledger: Arc<Mutex<L>>,
}

impl<L: TaskLedger> TransactionalTaskManager<L> {
    pub async fn execute_task_turn(
        &self,
        resource_id: &str,
        spawner: impl std::future::Future<Output = Result<ProcessHandle, SpawnError>>,
    ) -> Result<ExecutionReceipt, TaskError> {
        // Phase 1: Begin lease reservation under ledger lock
        let reservation = {
            let mut ledger = self.ledger.lock().await;
            ledger.reserve_lease(resource_id)?
        };

        // Asynchronous Initiation Window (Outside Ledger Lock)
        let process_result = spawner.await;

        match process_result {
            Ok(handle) => {
                // Phase 2: Confirm lease into Running status
                let mut ledger = self.ledger.lock().await;
                ledger.confirm_lease(&reservation)?;
                Ok(ExecutionReceipt::from(handle))
            }
            Err(spawn_err) => {
                // Rollback Phase: Restore previous state iff no race intervened
                let mut ledger = self.ledger.lock().await;
                let active = ledger.has_active_process(resource_id, reservation.attempt);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:56.033Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411116033",
    "title": "Two-Phase Leases with Invariant Restorations Must Guard Asynchronous Execution Starts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hmbown-codewhale-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3df07e7952649369b0c0007237cbe0b9272e95abe398acdd3bb5637ce9d37230"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:56.034Z"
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
  "auth_token": "95ec85ceb52e023594cb4383b9545a113ad9130b35e2d39753044727a3858a84"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

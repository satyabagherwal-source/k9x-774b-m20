# Candidate Directive: [CD-56US] Two-Phase Leases with Invariant Restorations Must Guard Asynchronous Execution Starts

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "0ce734e6",
  "license": "MIT",
  "timestamp": "2026-12-16T08:51:11.476Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `0ce734e6`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:51:11.476Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                if !active {
                    if let Err(rollback_err) = ledger.rollback_lease(&reservation) {
                        tracing::error!(
                            %resource_id,
                            %rollback_err,
                            "Failed to restore task state following spawn failure"
                        );
                    }
                }
                Err(TaskError::SpawnFailed(spawn_err))
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Committing state changes before proving process launch
pub async fn execute_task_leaky(ledger: &mut Ledger, task_id: &str) -> Result<()> {
    // Attempt counter permanently incremented in persistence
    ledger.record_task_running(task_id)?; // Mutates attempt: N -> N + 1
    
    // If this fails, N+1 is now locked or corrupt; prior result lost
    let process = launch_process(task_id).await?; 
    Ok(())
}
```

**VERIFICATION METHOD**:
Implement a failure injection harness where the process launcher returns `Err(SpawnError)` on turn start. Assert that:
1. `ledger.rebuild_state()?.tasks[id].status` matches its pre-invocation state (`Completed` or `Failed`, never `Leased`).
2. `task.attempts` is identical to pre-call attempt count.
3. Subsequent retry succeeds with identical attempt metadata.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:11.474Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411071474",
    "title": "Two-Phase Leases with Invariant Restorations Must Guard Asynchronous Execution Starts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "09156c72aed3bb38515b62b66bf5a52b9f1355ef2ab64e4f649a0215a9919bcf"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:11.474Z"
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
  "auth_token": "febef30edf4faa7f28f1927ad43cd64f3fc07c0abd1c6424d13bd7ed2128a61c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

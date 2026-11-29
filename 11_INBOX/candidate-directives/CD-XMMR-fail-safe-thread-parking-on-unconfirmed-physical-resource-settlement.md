# Candidate Directive: [CD-XMMR] Fail-Safe Thread Parking on Unconfirmed Physical Resource Settlement

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:30:54.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:30:54.528Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an actor or coordinator responsible for an external transactional physical resource (e.g., SQLite WAL, raw window handle, hardware audio/input stream) experiences a panic, unexpected channel drop, or unconfirmed worker state during teardown, it MUST NOT cleanly exit or drop remaining authority locks. 
Instead, it MUST mark the receipt as `Unconfirmed`/`RetainedWork` and explicitly park or quarantine the execution thread (`loop { std::thread::park(); }`), preventing subsequent tasks from acquiring conflicting locks on unsettled hardware or files.

**WHY**:
If a process teardown routine proceeds to drop mutexes or close file descriptors after an unconfirmed worker failure or thread panic, other concurrent tasks assume the resource was gracefully released. On SQLite databases, closing connections while unconfirmed physical writers are active corrupts the WAL ledger. On OS window/input hooks (Win32/CUA), dropping owner records without input retirement leaves simulated keys/mouse captures locked on the host machine.

**WHEN TO APPLY**:
Subsystem lifecycles managing OS-level input hardware, external storage engines with write-ahead logs, or IPC workers holding exclusive OS system handles.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Derived from platform/event-log/src/root_store/lifecycle.rs
pub fn run_lifecycle_owner(
    gates: Arc<LifecycleGates>, 
    log: Arc<EventStore>
) {
    let result = std::panic::catch_unwind(AssertUnwindSafe(|| {
        // Attempt deterministic draining of all accepted physical work
        gates.drain_active_transactions()
    }));

    match result {
        Ok(DrainStatus::Clean) => {
            log.shutdown_sync();
            drop(gates);
            // Graceful exit permitted
        }
        Ok(DrainStatus::UnconfirmedWorkRemaining) | Err(_) => {
            // CRITICAL INVARIANT: The physical work did not confirm settlement.
            // Authority MUST NOT be released. Do not drop logs or clean lockfiles.
            eprintln!("CRITICAL: Physical settlement unconfirmed. Quarantining thread.");
            gates.quarantine_store();
            loop {
                // Permanently park the thread to hold lock authority and prevent re-admission
                std::thread::park();
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use clean RAII drop or unwinding when external state is uncertain
fn drop_anti_pattern(worker: &mut ExternalPhysicalWorker) {
    // BUG: If child process crashed midway through a frame write, drop() blindly 
    // deletes the lockfile and notifies waiting threads that the resource is ready.
    worker.lockfile.delete().ok();

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:30:54.674Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941054674",
    "title": "Fail-Safe Thread Parking on Unconfirmed Physical Resource Settlement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-maka-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "04d6d3548985547c26988347c504df9d6ea73d9335f481b2f4a014ddb6f9aa0e"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:30:54.674Z"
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
  "auth_token": "4a90e9a3e181998d1396ccea5e5321a38ad1a8db18ef100f1fb8c0ae21e67361"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

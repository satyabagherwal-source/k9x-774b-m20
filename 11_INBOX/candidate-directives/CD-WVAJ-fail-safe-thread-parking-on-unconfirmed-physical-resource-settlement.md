# Candidate Directive: [CD-WVAJ] Fail-Safe Thread Parking on Unconfirmed Physical Resource Settlement

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "0c53b2a5",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:30:19.243Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `0c53b2a5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:30:19.243Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    worker.done_signal.notify_all();
}
```

**VERIFICATION METHOD**:
Inject a forced panic or socket abort during a high-throughput SQLite transaction; assert that the process emits an unconfirmed receipt error, does NOT delete the `.lock`/WAL file, and preserves state without re-leasing the storage root.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:30:19.242Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941019242",
    "title": "Fail-Safe Thread Parking on Unconfirmed Physical Resource Settlement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "06f4525f9b196e942977c3deb92384cdb79152fb1215ed50ccc4aab70880cb86"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:30:19.243Z"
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
  "auth_token": "5f9a9a8c875e11ffcfabdda61583cc864f23fd1e562a1b90864c70dbcb972f36"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

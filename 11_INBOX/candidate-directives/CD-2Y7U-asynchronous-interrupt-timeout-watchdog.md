# Candidate Directive: [CD-2Y7U] Asynchronous Interrupt Timeout Watchdog

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo/askgit",
  "source_url": "https://github.com/patrickdevivo/askgit",
  "source_version": "cd0d10e7",
  "license": "MIT",
  "timestamp": "2026-12-28T09:37:29.274Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-patrickdevivo-askgit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo/askgit](https://github.com/patrickdevivo/askgit) (Revision: `cd0d10e7`).  
> **License**: MIT | **Timestamp**: `2026-12-28T09:37:29.274Z`  
> **Learning ID**: `learn-github-patrickdevivo-askgit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When providing timeout bounds on foreign embedded C/C++ analytical engines (such as DuckDB or SQLite) from a Rust runtime, the timeout MUST be implemented via an out-of-band watchdog thread triggering the native engine interruption handle (`interrupt_handle().interrupt()`), combined with a synchronized atomic flag to distinguish between user cancellations and runtime timeout events.

**WHY**:
Embedded analytical query execution engines run synchronous CPU-bound loops across foreign threads. Relying on simple thread termination or runtime drops causes undefined behavior, leaks C++ allocators, or deadlocks locks held inside the engine. The engine must be signalled to abort cooperatively via its thread-safe cancellation token. Checking an atomic flag ensures that if the foreign engine returns an `Interrupt` error code, the driver distinguishes an intentional timeout from an external SIGINT.

**WHEN TO APPLY**:
Embedded analytical runtimes (DuckDB, SQLite, RocksDB) invoked synchronously from host CLI or daemon processes supporting client timeouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::{Arc, atomic::{AtomicBool, Ordering}, mpsc};
use std::thread::{self, JoinHandle};
use std::time::Duration;
use duckdb::{Connection, Error as DuckDbError};

pub struct QueryTimeoutWatchdog {
    tx: Option<mpsc::Sender<()>>,
    handle: Option<JoinHandle<()>>,
    timed_out: Arc<AtomicBool>,
    timeout_seconds: f64,
}

impl QueryTimeoutWatchdog {
    pub fn start(db: &Connection, seconds: Option<f64>) -> anyhow::Result<Option<Self>> {
        let Some(secs) = seconds else { return Ok(None); };
        anyhow::ensure!(secs.is_finite() && secs > 0.0, "Timeout must be positive and finite");

        let interrupt = db.interrupt_handle();
        let (tx, rx) = mpsc::channel();
        let timed_out = Arc::new(AtomicBool::new(false));
        let flag = Arc::clone(&timed_out);
        let duration = Duration::from_secs_f64(secs);

        let handle = thread::spawn(move || {
            if matches!(rx.recv_timeout(duration), Err(mpsc::RecvTimeoutError::Timeout)) {
                flag.store(true, Ordering::SeqCst);
                interrupt.interrupt();
            }
        });

        Ok(Some(Self {
            tx: Some(tx),
            handle: Some(handle),
            timed_out,
            timeout_seconds: secs,
        }))
    }

    pub fn wrap_error(&self, err: DuckDbError) -> anyhow::Error {
        if self.timed_out.load(Ordering::SeqCst) {
            anyhow::anyhow!("Query aborted: exceeded timeout of {} seconds", self.timeout_seconds)
        } else {
            anyhow::Error::new(err)
        }
    }
}

impl Drop for QueryTimeoutWatchdog {
    fn drop(&mut self) {
        if let Some(tx) = self.tx.take() {
            let _ = tx.send(());
        }
        if let Some(handle) = self.handle.take() {
            let _ = handle.join();
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Thread termination or uncoordinated interrupts
pub fn execute_with_timeout_unsafe<F>(f: F, dur: Duration) {
    // Spawning a thread and abandoning it when timeout expires leaks resources
    // and leaves C++ virtual table scans running in the background indefinitely.
    let h = std::thread::spawn(f);
    // Dropping or forgetting 'h' doesn't kill the underlying git process or DuckDB scan.
}
```

**VERIFICATION METHOD**:
Execute an infinite query (`WITH RECURSIVE t(n) AS (VALUES (1) UNION ALL SELECT n+1 FROM t) SELECT count(*) FROM t;`) configured with a timeout of 0.25 seconds. Assert that the execution halts within 300ms and returns the wrapped error containing `"Query aborted: exceeded timeout"`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:37:29.274Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798450649274",
    "title": "Asynchronous Interrupt Timeout Watchdog",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo/askgit",
    "source_uri": "https://github.com/patrickdevivo/askgit",
    "source_version": "HEAD",
    "content_hash": "2186a1be6e4d0862bf67f4ef59523c664e1149e4df06dbb7b9d060eaac88faae"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:37:29.274Z"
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
  "auth_token": "030521f600dd755e49810a70fafe96f4f5cfacd23cc9ef34aeaa4b5dcb2efdd6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

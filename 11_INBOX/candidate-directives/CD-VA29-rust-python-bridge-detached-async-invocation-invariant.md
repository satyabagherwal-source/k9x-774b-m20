# Candidate Directive: [CD-VA29] Rust-Python Bridge Detached Async Invocation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "dc443680",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:29:05.073Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `dc443680`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:29:05.073Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When invoking asynchronous Rust futures or long-running blocking runtimes from within CPython C-extension bindings (PyO3), the caller MUST release the Python Global Interpreter Lock (GIL) via `py.detach` / `py.allow_threads` BEFORE blocking on or driving the Tokio runtime (`runtime.block_on(f)`).

**WHY**:
Driving Tokio's multi-threaded executor while retaining the Python GIL induces global deadlocks. If the future dispatched to the Tokio worker thread pool attempts to allocate Python objects, acquire a Python lock, log through Python callbacks, or if another OS thread tries to acquire the GIL while Tokio worker threads await completion, both runtimes freeze indefinitely.

**WHEN TO APPLY**:
Any PyO3 binding, FFI boundary, or native extension interacting with Tokio or native async channels inside Python worker runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::future::Future;
use pyo3::prelude::*;
use tokio::runtime::Runtime;

pub fn wait_for_future_safe<F>(py: Python, f: F) -> F::Output
where
    F: Future + Send,
    F::Output: Send,
{
    // Release the GIL completely during block_on execution
    py.detach(|| {
        RUNTIME.block_on(f)
    })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER DO THIS: Holding GIL while blocking Tokio
pub fn wait_for_future_deadlock<F>(_py: Python, f: F) -> F::Output
where
    F: Future + Send,
    F::Output: Send,
{
    // CRITICAL BUG: Retains GIL while blocking on Tokio executor.
    // Any cross-thread synchronization requiring GIL deadlocks.
    RUNTIME.block_on(f)
}
```

**VERIFICATION METHOD**:
Run concurrent integration tests invoking PyO3 extension methods simultaneously across multiple Python native threads; verify that Tokio runtime tasks complete without process-level hang (deadlock detection timeout on CI via `cargo-nextest` or Python `concurrent.futures.ThreadPoolExecutor`).

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:29:05.073Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795940945073",
    "title": "Rust-Python Bridge Detached Async Invocation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "0d3a2c4f7062a688f87c54bfb367e7447fcb55757214164e71b5d4cd9e0eb9cd"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:29:05.073Z"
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
  "auth_token": "f3430f67660877baed96b92500ff5a4688f12f14a5d8d8ad7a81d58489429c7f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

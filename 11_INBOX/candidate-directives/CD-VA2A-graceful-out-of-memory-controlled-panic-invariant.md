# Candidate Directive: [CD-VA2A] Graceful Out-of-Memory Controlled Panic Invariant

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "dc443680",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:29:05.074Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `dc443680`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:29:05.074Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Analytical query engines enforcing per-query or per-thread memory budgets MUST install a custom memory allocation error hook (`std::alloc::set_alloc_error_hook`) that sets a thread-local panic marker, disables active tracking guards (`LimitMemGuard::enter_unlimited()`), and converts an abrupt process `abort()` into a catchable, recoverable panic.

**WHY**:
Default Rust behavior on allocation failure or custom allocator limit exhaustion is an immediate, unrecoverable `process::abort()`. In a multi-tenant database node servicing hundreds of concurrent queries, a single query exceeding its tenant budget must terminate gracefully with an error code (e.g., `ErrorCode::TenantMemoryLimitExceeded`), returning HTTP/TCP errors to the client while keeping the shared server instance running.

**WHEN TO APPLY**:
Multi-tenant server kernels, analytical engines, and embedded allocators where thread pools service independent customer tasks subject to memory quotas.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::cell::Cell;

thread_local! {
    static ALLOC_ERROR_PANIC: Cell<bool> = const { Cell::new(false) };
}

pub fn mark_alloc_error() {
    ALLOC_ERROR_PANIC.with(|flag| flag.set(true));
}

pub fn take_alloc_error() -> bool {
    ALLOC_ERROR_PANIC.with(|flag| flag.replace(false))
}

pub fn set_alloc_error_hook() {
    std::alloc::set_alloc_error_hook(|layout| {
        // Step 1: Temporarily disable memory limits to allow panic unwinding allocations
        let _guard = LimitMemGuard::enter_unlimited();

        // Step 2: Extract query context or error description
        let out_of_limit_desc = ThreadTracker::replace_error_message(None);
        mark_alloc_error();

        // Step 3: Trigger panic rather than immediate abort
        panic!(
            "{}",
            out_of_limit_desc
                .unwrap_or_else(|| format!("memory allocation of {} bytes failed", layout.size()))
        );
    });
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER DO THIS: Allowing default OS abort or allocating inside OOM hook without unlimited guard
pub fn set_alloc_error_hook_broken() {
    std::alloc::set_alloc_error_hook(|layout| {
        // BUG 1: Allocating a String without suspending memory tracking will trigger 
        // a secondary OOM hook recursion, producing an instantaneous hard crash.
        // BUG 2: Aborting kills the entire query server.
        eprintln!("OOM on {}", layout.size());
        std::process::abort();
    });
}
```

**VERIFICATION METHOD**:
Spawn a worker thread wrapped in `std::panic::catch_unwind`, configure a thread-local allocation cap (e.g., 10 KB), allocate 10 MB, and assert that the panic is caught and `take_alloc_error()` returns `true`, without terminating the host process.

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
    "title": "Graceful Out-of-Memory Controlled Panic Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "8f4594fe4954a9030ed7a80e88577dfc0abaf579e77d6b21d37eac89d5faac83"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
  "auth_token": "4bd4f88d82bf258bbf70f983820da7a3887c43960266b9fbd2d3feb621d0daca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

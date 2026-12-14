# Candidate Directive: [CD-FDHF] Asynchronous Caller-Tracking Hygiene Across Combinator Closures

<!-- PROVENANCE_START
{
  "source_repository": "tokio-rs-tokio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:47:44.463Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tokio-rs-tokio-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tokio-rs-tokio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:47:44.463Z`  
> **Learning ID**: `LEARN-EVO-tokio-rs-tokio-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: Functions that spawn tasks or register diagnostics on behalf of their callers MUST be annotated with `#[track_caller]` AND MUST NOT delegate the terminal spawn call inside non-inlined iteration closures (e.g., `Iterator::for_each`). Spawning iterations MUST use direct `for` loops.

**WHY**: Rust’s `#[track_caller]` tracks call sites via the standard implicit caller location mechanism. When code spawns a task inside a closure passed to `.for_each(|task| { set.spawn(task); })`, the `#[track_caller]` on the parent outer function does not cross the closure body boundary unless the closure itself propagates caller tracking (which standard iterator closures cannot do). Consequently, tracing telemetry, task dumps, and `tokio-console` report the location inside the library file (`join_queue.rs`) instead of the user's call site where the collection was constructed, blinding production observability.

**WHEN TO APPLY**: All utility libraries, wrappers, trackers, thread pools, and actor runtimes that offer higher-order APIs (`FromIterator`, `batch_spawn`, `spawn_all`) wrapping task spawning or allocation logic.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct TaskSet<T> {
    tasks: Vec<tokio::task::JoinHandle<T>>,
}

impl<T: Send + 'static> std::iter::FromIterator<tokio::task::JoinHandle<T>> for TaskSet<T> {
    #[track_caller]
    fn from_iter<I: IntoIterator<Item = tokio::task::JoinHandle<T>>>(iter: I) -> Self {
        let mut set = Self { tasks: Vec::new() };
        // INVARIANT: Use direct 'for' loop to preserve caller tracking frame
        for task in iter {
            set.tasks.push(task);
        }
        set
    }
}

pub struct DynamicQueue;

impl DynamicQueue {
    #[track_caller]
    pub fn spawn_all<F, T, I>(&mut self, iter: I)
    where
        F: std::future::Future<Output = T> + Send + 'static,
        T: Send + 'static,
        I: IntoIterator<Item = F>,
    {
        // Must use explicit for loop to inherit #[track_caller] from spawn_all
        for fut in iter {
            tokio::spawn(fut);
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Delegating spawn to an untracked closure
impl<F, T> FromIterator<F> for JoinQueue<T>
where
    F: Future<Output = T> + Send + 'static,
    T: Send + 'static,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:47:44.642Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245264642",
    "title": "Asynchronous Caller-Tracking Hygiene Across Combinator Closures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tokio-rs-tokio-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fd8ce2affe3b686616f1c8656a9944e84b26415eac03e25a0cdce05bc55ad846"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:47:44.642Z"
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
  "auth_token": "414a956041ef1953d6abe9d5913293fd095301e92b15b366908e3a847051a114"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

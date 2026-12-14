# Candidate Directive: [CD-CY4X] Asynchronous Caller-Tracking Hygiene Across Combinator Closures

<!-- PROVENANCE_START
{
  "source_repository": "tokio-rs/tokio",
  "source_url": "https://github.com/tokio-rs/tokio",
  "source_version": "c0187b1b",
  "license": "MIT",
  "timestamp": "2026-12-14T10:45:51.441Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tokio-rs-tokio",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tokio-rs/tokio](https://github.com/tokio-rs/tokio) (Revision: `c0187b1b`).  
> **License**: MIT | **Timestamp**: `2026-12-14T10:45:51.441Z`  
> **Learning ID**: `learn-github-tokio-rs-tokio`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
{
    // MISSING #[track_caller]
    fn from_iter<I: IntoIterator<Item = F>>(iter: I) -> Self {
        let mut set = Self::new();
        // HAZARD: Closure creates an anonymous call frame!
        // Telemetry frames record file "join_queue.rs" at closure offset,
        // completely destroying caller provenance.
        iter.into_iter().for_each(|task| {
            set.spawn(task);
        });
        set
    }
}
```

**VERIFICATION METHOD**:
Location introspection test using `tracing-mock` / `std::panic::Location::caller`:
```rust
#[test]
fn test_spawn_caller_location_is_preserved() {
    let caller_line = line!() + 2;
    let futs = vec![async { 1 }, async { 2 }];
    let queue: JoinQueue<i32> = JoinQueue::from_iter(futs);

    // Verify task span records the exact line where from_iter was invoked
    let recorded_location = queue.first_task_spawn_location().unwrap();
    assert_eq!(recorded_location.line(), caller_line);
    assert_eq!(recorded_location.file(), file!());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:45:51.440Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245151440",
    "title": "Asynchronous Caller-Tracking Hygiene Across Combinator Closures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tokio-rs/tokio",
    "source_uri": "https://github.com/tokio-rs/tokio",
    "source_version": "HEAD",
    "content_hash": "60ee5e88f10d223915aaf33cb0bb59a9125688f2ad92be2924bdef955f521135"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:45:51.440Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "dabba82e13738ad297650c599ac7dfc0babfafa9f049462800da93e5daf42aa8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

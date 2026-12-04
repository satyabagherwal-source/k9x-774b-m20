# Candidate Directive: [CD-P111] pruned scans select the rows where the filter is true

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "748c1af6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T04:34:37.813Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `748c1af6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T04:34:37.813Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/common/base/src/runtime/runtime.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `538e4dfa`: query): pruned scans select the rows where the filter is true. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/common/base/src/runtime/runtime.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::future::poll_fn;
use std::pin::pin;
use std::task::Waker;
        block_in_place_on(&self.handle, future)
            .with_context(|| "failed to block on future".to_string())
            .flatten()
    block_in_place_on(&tokio::runtime::Handle::current(), future)
    block_in_place_on(handle, future)
            Ok(block_in_place_on(&handler, future))
        }
    }
}

/// Blocks the thread on `future`, on the runtime of `handle`.
///
/// The thread may already be blocked on an outer future by a `block_on`, which parks the
/// thread on the same parker as this nested one. The nested `block_on` then consumes a wake of
/// the outer future that arrives before the nested future is done, and the outer future is
/// never polled again. So the parker is notified once more when the nested future is done:
/// the outer `block_on` polls its future again, which changes nothing if no wake was lost.
fn block_in_place_on<F: Future>(handle: &Handle, future: F) -> F::Output {
    struct Parker(Option<Waker>);

    impl Drop for Parker {
        fn drop(&mut self) {
            if let Some(waker) = self.0.take() {
                waker.wake();
            }

    let mut parker = Parker(
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        #[allow(clippy::disallowed_methods)]
        tokio::task::block_in_place(|| {
            self.handle
                .block_on(future)
                .with_context(|| "failed to block on future".to_string())
                .flatten()
        })
    #[expect(clippy::disallowed_methods)]
    tokio::task::block_in_place(|| tokio::runtime::Handle::current().block_on(future))
    #[expect(clippy::disallowed_methods)]
    tokio::task::block_in_place(|| handle.block_on(future))
            #[expect(clippy::disallowed_methods)]
            Ok(tokio::task::block_in_place(|| handler.block_on(future)))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `538e4dfa` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T04:34:37.811Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796358877811",
    "title": "pruned scans select the rows where the filter is true",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "505afab4c9165cf5e93647aefa19563a53734dfddea95008ea5b14f6d3b65a7e"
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
        "Harvested/verified timestamp recorded: 2026-12-04T04:34:37.811Z"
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
  "auth_token": "04199000149c44c49b214aef7b1d1fe62988bda10669c1f771bcc3550caf5169"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

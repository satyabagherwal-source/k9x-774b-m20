# Candidate Directive: [CD-2YQW] fix flaky tests performing channel warmup with a paused clock

<!-- PROVENANCE_START
{
  "source_repository": "grpc/grpc-rust",
  "source_url": "https://github.com/grpc/grpc-rust",
  "source_version": "b3b7fa6e",
  "license": "MIT",
  "timestamp": "2026-12-20T06:36:10.472Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-grpc-grpc-rust",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [grpc/grpc-rust](https://github.com/grpc/grpc-rust) (Revision: `b3b7fa6e`).  
> **License**: MIT | **Timestamp**: `2026-12-20T06:36:10.472Z`  
> **Learning ID**: `learn-github-grpc-grpc-rust`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `grpc/src/client/transport/tonic/test.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in grpc/grpc-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `80c8f34c`: grpc: fix flaky tests performing channel warmup with a paused clock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `grpc/src/client/transport/tonic/test.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// it, which is expected to be from [`warm_up_unpaused`].  Later requests are
/// delivered via [`RawH2Server::next_request`].
/// RPCs later in a test do not race with connection establishment.
///
/// The caller must ensure the clock is not paused when calling this.  With a
/// paused clock, tokio may auto-advance time to a pending timer (e.g. the
/// subchannel's connect timeout) while waiting on real I/O, failing the RPC.
async fn warm_up_unpaused(channel: &Channel) {
/// Runs `f` with tokio's clock unpaused, then pauses the clock again, so that
/// `f` can wait on real I/O without tokio auto-advancing the clock to pending
/// timers.  The clock must be paused when this is called.
///
/// tokio's timers have millisecond granularity, and auto-advancing a paused
/// clock preserves its sub-millisecond offset from the timer wheel's
/// boundaries.  Running in real time leaves that offset arbitrary, which would
/// make every later sleep overshoot by 1ms, so this restores the offset the
/// clock had before `f` was called.
// TODO: clean up the above when switching to a tokio version that includes the
// fix to https://github.com/tokio-rs/tokio/issues/8678, and sleep(1ms) after
//
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// it, which is expected to be from [`warm_up`].  Later requests are delivered
/// via [`RawH2Server::next_request`].
/// RPCs later in a test do not race with connection establishment.  (With a
/// paused clock, tokio may advance time to the RPC's deadline while waiting on
/// real I/O.)
async fn warm_up(channel: &Channel) {
    warm_up(&channel).await;
    warm_up(&channel).await;
    warm_up(&channel).await;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `80c8f34c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T06:36:10.470Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797748570470",
    "title": "fix flaky tests performing channel warmup with a paused clock",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "grpc/grpc-rust",
    "source_uri": "https://github.com/grpc/grpc-rust",
    "source_version": "HEAD",
    "content_hash": "d56678705d8eb8a85c50ba20a53482f2aac535744f3cbae38ed381f7cd76bfd9"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T06:36:10.470Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "fbfcee8732d2a86d8da82ecb2fdb228a93d0b3afefae20ff6aee91ce0565b24e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

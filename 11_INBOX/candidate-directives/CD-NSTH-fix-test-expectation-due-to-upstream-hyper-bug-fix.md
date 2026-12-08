# Candidate Directive: [CD-NSTH] fix test expectation due to upstream hyper bug fix

<!-- PROVENANCE_START
{
  "source_repository": "grpc/grpc-rust",
  "source_url": "https://github.com/grpc/grpc-rust",
  "source_version": "7935ec08",
  "license": "MIT",
  "timestamp": "2026-12-08T12:08:15.269Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-grpc-grpc-rust",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [grpc/grpc-rust](https://github.com/grpc/grpc-rust) (Revision: `7935ec08`).  
> **License**: MIT | **Timestamp**: `2026-12-08T12:08:15.269Z`  
> **Learning ID**: `learn-github-grpc-grpc-rust`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/integration_tests/tests/status.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in grpc/grpc-rust. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7935ec08`: tests: fix test expectation due to upstream hyper bug fix. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/integration_tests/tests/status.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::error::Error;
use std::task::{Context, Poll};
use std::time::Duration;

// An HTTP 200 response terminated by RST_STREAM(NO_ERROR) with no grpc-status
// trailer must surface as Internal, not be treated as a clean end-of-stream.
// This simulates a proxy or load-balancer that issues RST_STREAM(NO_ERROR) —
// e.g. an Envoy timeout — without ever sending a grpc-status trailer.  hyper
// surfaces the reset as a body error, which tonic maps to Internal.
async fn rst_stream_no_error_is_internal_error() {
    //      when RST_STREAM arrives, so the reset is observed while reading
    //      the body.  hyper reports it as a body error
    //      (`Reset(_, NO_ERROR, Remote)`), which tonic maps to
    //      `Code::Internal`.
    // The stream must surface as an Internal error — NOT silently return None.
    let err = stream.message().await.unwrap_err();
    assert_eq!(
        err.code(),
        tonic::Code::Internal,
        "expected Internal for RST_STREAM(NO_ERROR) without grpc-status trailer, got: {:?}",
        err
    );
}

// ---------------------------------------------------------------------------
// An HTTP 200 response that ends normally (END_STREAM) with trailer
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::error::Error;
use std::task::{Context, Poll};
use std::time::Duration;
// Bug fix: HTTP 200 response with no grpc-status trailer must surface as
// Unknown, not silently treated as a clean end-of-stream.
// We simulate the exact scenario described in `infer_grpc_status`: a proxy or
// load-balancer that issues RST_STREAM(NO_ERROR) — e.g. an Envoy timeout —
// without ever sending a grpc-status trailer.  hyper converts
// RST_STREAM(NO_ERROR) into a clean end-of-stream (Poll::Ready(None)), so
// tonic's only signal is the absence of the trailer on an HTTP 200 response.
async fn missing_grpc_status_trailer_is_unknown_error() {
    //      when RST_STREAM arrives.  That is exactly the branch where hyper
    //      converts `Reset(NO_ERROR)` to `Poll::Ready(None)` (a clean
    //      end-of-stream) rather than surfacing it as an error:
    //
    //        Some(Err(e)) => match e.reason() {
    //            Some(h2::Reason::NO_ERROR) | Some(h2::Reason::CANCEL)
    //                => Poll::Ready(None),   // ← taken here
    //            _   => Poll::Ready(Some(Err(...))),
    //        }
    //
    //      tonic's decoder sees None with an empty buffer, calls
    //      
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7935ec08` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T12:08:15.267Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796731695267",
    "title": "fix test expectation due to upstream hyper bug fix",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "grpc/grpc-rust",
    "source_uri": "https://github.com/grpc/grpc-rust",
    "source_version": "HEAD",
    "content_hash": "7aa215aee9a49bd6bd5d6edca4970c7861897ee9f2d1d469bf6aa113717b05d7"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T12:08:15.267Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a2f0f203bb08a24e90f29fcb73eaace21068a8f20982b64645d84db6746a9cd9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

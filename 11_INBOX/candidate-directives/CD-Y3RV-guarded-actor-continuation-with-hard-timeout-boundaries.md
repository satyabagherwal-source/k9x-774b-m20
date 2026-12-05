# Candidate Directive: [CD-Y3RV] Guarded Actor Continuation with Hard Timeout Boundaries

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi/hermex",
  "source_url": "https://github.com/uzairansaruzi/hermex",
  "source_version": "c6ffcabd",
  "license": "MIT",
  "timestamp": "2026-12-05T08:13:18.619Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-uzairansaruzi-hermex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex) (Revision: `c6ffcabd`).  
> **License**: MIT | **Timestamp**: `2026-12-05T08:13:18.619Z`  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In asynchronous testing harnesses and production async bridge primitives, every continuation (`CheckedContinuation` / `UnsafeContinuation`) MUST be bounded by an absolute hardware/clock starvation deadline and MUST NOT rely on implicit callback arrival. Fixture synchronizers MUST wrap continuations in an expectation or multi-path race that resumes exactly once with a concrete timeout error upon deadline expiration.

**WHY**:
Unbounded continuations inside test suites or production event loops freeze the executing actor thread indefinitely if the expected signal is dropped due to race conditions or silent actor cancellation. In CI environments, this results in jobs hanging until the runner times out (e.g., 6 hours), yielding zero diagnostic traces as to which test held the lock.

**WHEN TO APPLY**:
Every test fixture synchronization primitive (mock WebSocket sockets, draft storage sweeps, multi-actor coordinator handoffs) and any Swift Concurrency production bridge that converts delegate patterns into `async/await`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Derived from HermesMobileTests/TestWaits.swift and ChatDraftStoreTests.swift
import XCTest

actor BoundedContinuationSignal {
    private let expectation: XCTestExpectation
    private var isResumed = false
    
    init(description: String) {
        self.expectation = XCTestExpectation(description: description)
        self.expectation.assertForOverFulfill = true
    }
    
    func signal() {
        guard !isResumed else { return }
        isResumed = true
        expectation.fulfill()
    }
    
    func wait(timeout: TimeInterval = 30.0, file: StaticString = #filePath, line: UInt = #line) async {
        let result = await XCTWaiter.fulfillment(of: [expectation], timeout: timeout)
        if result != .completed {
            XCTFail("Continuation deadline exceeded (\(timeout)s) waiting for: \(expectation.description)", file: file, line: line)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Unbounded manual checked continuation in test fixture
final class FixtureSpy {
    var waiter: CheckedContinuation<Void, Never>?
    
    func waitForSignal() async {
        // VIOLATION: If trigger() never executes due to upstream exception,
        // this continuation hangs the entire test runner process without a timeout error.
        await withCheckedContinuation { continuation in
            self.waiter = continuation
        }
    }
    
    func trigger() {
        waiter?.resume()
        waiter = nil
    }
}
```

**VERIFICATION METHOD**:
Execute test suites under synthetic deadlocks where `signal()` is intentionally never fired. Verify that the test runner asserts with `XCTFail` at precisely the timeout threshold (e.g., 30s) and identifies the failed expectation by name.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:18.618Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458398618",
    "title": "Guarded Actor Continuation with Hard Timeout Boundaries",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi/hermex",
    "source_uri": "https://github.com/uzairansaruzi/hermex",
    "source_version": "HEAD",
    "content_hash": "ba771847d1fd7f61632cb5fb2dff12627ad9c3b6af2a507781182e83ea65cb55"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:18.618Z"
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
  "auth_token": "1422eb0836edb1f75c0b66ab9bb34bfa9b7d58610754dcea5525c97fb1d500e5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

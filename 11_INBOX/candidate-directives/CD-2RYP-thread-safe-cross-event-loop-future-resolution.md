# Candidate Directive: [CD-2RYP] Thread-Safe Cross-Event-Loop Future Resolution

<!-- PROVENANCE_START
{
  "source_repository": "scrapy-plugins-scrapy-playwright-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:05:39.046Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-scrapy-plugins-scrapy-playwright-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [scrapy-plugins-scrapy-playwright-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:05:39.046Z`  
> **Learning ID**: `LEARN-EVO-scrapy-plugins-scrapy-playwright-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When bridging tasks between two distinct event loops running on separate OS threads, completion states (results or exceptions) MUST be dispatched using thread-safe callback hooks provided by the target loop (`loop.call_soon_threadsafe` or `reactor.callFromThread`). A coroutine or task running in Thread B MUST NOT directly touch or resolve a `Future` or `Deferred` owned by Thread A.

**WHY**:
Asyncio `Future` and Twisted `Deferred` instances are explicitly **not thread-safe**. Mutating their internal callbacks, states, or result pointers across thread boundaries causes race conditions, corrupted internal callback chains, and missed event loop ticks, leading to silent unhandled exceptions or hung coroutines.

**WHEN TO APPLY**:
Cross-engine integrations: Twisted + Asyncio, Qt (QEventLoop) + Asyncio, or multi-threaded asyncio architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import asyncio
from typing import Any, Awaitable
from twisted.internet import reactor
from twisted.internet.defer import Deferred
from twisted.python.failure import Failure

async def cross_thread_worker(
    coro: Awaitable[Any],
    target_deferred: Deferred,
) -> None:
    """
    Safely executes an Awaitable on Thread B and resolves a Twisted Deferred on Thread A.
    """
    try:
        result = await coro
    except Exception as exc:
        # Thread-safe dispatch back to Twisted Reactor on Thread A
        reactor.callFromThread(target_deferred.errback, Failure(exc))
    else:
        # Thread-safe dispatch back to Twisted Reactor on Thread A
        reactor.callFromThread(target_deferred.callback, result)
```

**NEGATIVE CONSTRAINT**:
```python
# Non-Compliant: Direct resolution across thread boundaries
async def unsafe_worker(coro: Awaitable[Any], target_deferred: Deferred) -> None:
    try:
        result = await coro
        # FATAL: Calling deferred.callback directly from Thread B corrupts
        # Twisted's internal state on Thread A.
        target_deferred.callback(result)
    except Exception as exc:
        target_deferred.errback(exc)
```

**VERIFICATION METHOD**:
Run multi-threaded loop integration tests under Python's thread sanitizer or stress test harness with 1,000 rapid concurrent dispatches, verifying no `RuntimeError: Non-thread-safe operation invoked on an event loop other than the current one`.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:05:39.217Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797321939217",
    "title": "Thread-Safe Cross-Event-Loop Future Resolution",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "scrapy-plugins-scrapy-playwright-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "97980b7bc71d94b129f0c0e73815e345a896faf00a4fc1849b364c1d2fe19c2c"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:05:39.217Z"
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
  "auth_token": "292a3637c09ee2f33571823a7248dd08f72935cb6865c307f37bf32ba62d9130"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

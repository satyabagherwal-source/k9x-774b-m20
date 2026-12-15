# Candidate Directive: [CD-1104] Thread-Safe Cross-Event-Loop Future Resolution

<!-- PROVENANCE_START
{
  "source_repository": "scrapy-plugins/scrapy-playwright",
  "source_url": "https://github.com/scrapy-plugins/scrapy-playwright",
  "source_version": "dd0fd459",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-15T08:04:17.620Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-scrapy-plugins-scrapy-playwright",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [scrapy-plugins/scrapy-playwright](https://github.com/scrapy-plugins/scrapy-playwright) (Revision: `dd0fd459`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-15T08:04:17.620Z`  
> **Learning ID**: `learn-github-scrapy-plugins-scrapy-playwright`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:04:17.619Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797321857619",
    "title": "Thread-Safe Cross-Event-Loop Future Resolution",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "scrapy-plugins/scrapy-playwright",
    "source_uri": "https://github.com/scrapy-plugins/scrapy-playwright",
    "source_version": "HEAD",
    "content_hash": "340f5259f5af3e9f1f8ed79fe7211e24571216b0799602718158aef9823ed676"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:04:17.619Z"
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
  "auth_token": "6763aef03bead9a2ccb03b7589e64f85c61c803c7f894873d860cde9baeab59c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

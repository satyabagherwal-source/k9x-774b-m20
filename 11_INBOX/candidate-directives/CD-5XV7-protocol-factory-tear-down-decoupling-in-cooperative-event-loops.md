# Candidate Directive: [CD-5XV7] Protocol Factory Tear-Down Decoupling in Cooperative Event Loops

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs/aiohttp",
  "source_url": "https://github.com/aio-libs/aiohttp",
  "source_version": "511f6675",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T12:02:05.107Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aio-libs-aiohttp",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) (Revision: `511f6675`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T12:02:05.107Z`  
> **Learning ID**: `learn-github-aio-libs-aiohttp`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In event-loop protocol drivers managing concurrent request processing tasks, callbacks executing state cleanup during disconnection (`connection_lost`) **MUST NOT** mutate factory callables or dependency references to `None` if an in-flight consumer task can wake in the same event-loop tick. The consumer loop **MUST** verify connection validity immediately after awaiting an internal waiter queue before accessing any teardown-sensitive dependencies.

**WHY**:
In Python `asyncio` (and similar cooperative loops), `transport.data_received()` appends an item to a queue and marks a waiter future as resolved. If the remote peer drops connection immediately after, `connection_lost()` is scheduled and can execute in the *exact same loop iteration* before the worker task resumes from `await waiter`. If `connection_lost()` eagerly sets `self._request_factory = None`, the worker task wakes, pops the pending message, calls `self._request_factory(...)`, and crashes with `TypeError: 'NoneType' object is not callable`, logging unhandled exceptions.

**WHEN TO APPLY**:
Any event-loop protocol implementation maintaining an independent worker task that pulls parsed messages from a protocol buffer via futures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
async def start(self) -> None:
    while not self._force_close:
        while not self._messages:
            if self._force_close:
                return
            await self._waiter  # Woken by data_received or connection_lost

        # Invariant Guard: connection_lost may have executed while we awaited
        if self._force_close or self._request_factory is None:
            return

        message = self._messages.popleft()
        # Safe execution: factory guaranteed callable
        request = self._request_factory(message)
        await self.handle_request(request)
```

**NEGATIVE CONSTRAINT**:
```python
# RACE DEFECT: Only checking force_close at top of while loop
async def start_defective(self) -> None:
    while not self._force_close:
        if not self._messages:
            await self._waiter
        # If connection_lost ran during await, _force_close is True
        # and _request_factory is None, but code proceeds to call it!
        message = self._messages.popleft()
        request = self._request_factory(message)  # CRASH: TypeError
```

**VERIFICATION METHOD**:
Mock an asyncio transport that queues a complete request in `data_received()`, immediately triggers `connection_lost()`, and then allows the event loop to yield to the running request task. Assert that the request task cleanly terminates without throwing `TypeError`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:02:05.106Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797854525106",
    "title": "Protocol Factory Tear-Down Decoupling in Cooperative Event Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs/aiohttp",
    "source_uri": "https://github.com/aio-libs/aiohttp",
    "source_version": "HEAD",
    "content_hash": "78ef7b409df1c89719ce67f26033c524570f60fb8a4454c9a52bc1f7758ba041"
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
        "Harvested/verified timestamp recorded: 2026-12-21T12:02:05.106Z"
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
  "auth_token": "7d6b8aedb9158689bb28b0e375dcfdad0497f7511c28103fe0f8c0adddfcb477"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

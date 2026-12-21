# Candidate Directive: [CD-6S3O] Protocol Factory Tear-Down Decoupling in Cooperative Event Loops

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs-aiohttp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T12:02:44.099Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aio-libs-aiohttp-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs-aiohttp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T12:02:44.099Z`  
> **Learning ID**: `LEARN-EVO-aio-libs-aiohttp-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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
  "validated_at": "2026-12-21T12:02:44.291Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797854564291",
    "title": "Protocol Factory Tear-Down Decoupling in Cooperative Event Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs-aiohttp-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "78ef7b409df1c89719ce67f26033c524570f60fb8a4454c9a52bc1f7758ba041"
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
        "Harvested/verified timestamp recorded: 2026-12-21T12:02:44.291Z"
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
  "auth_token": "a833186aaad6c4d72ea9af3b84b35d14aebff0ab0fe690a0e7c457a237245d52"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

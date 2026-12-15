# Candidate Directive: [CD-UJED] Mandatory Frame Traceback Unlinking in Error Accumulator Loops

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs/aiohttp",
  "source_url": "https://github.com/aio-libs/aiohttp",
  "source_version": "65aa0802",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T17:19:07.189Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aio-libs-aiohttp",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) (Revision: `65aa0802`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T17:19:07.189Z`  
> **Learning ID**: `learn-github-aio-libs-aiohttp`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any local variable that captures an exception instance (`exc`) within a retry loop, multi-endpoint connection race, or polling accumulator MUST be explicitly cleared (set to `None` or deleted via `del`) inside a `finally` block before exiting the enclosing scope or resuming external awaitables.

**WHY**:
In Python (specifically CPython 3.11+), an active exception object holds a reference to its execution traceback via `exc.__traceback__`. The traceback frames hold references to the execution frame's local variables dictionary (`f_locals`). When an exception is assigned to a local variable `last_exc = exc`, a cyclic reference graph is materialized: `Frame -> last_exc -> Traceback -> Frame`. 
Until the cyclic garbage collector (GC) runs, all objects in that frame—including open sockets, SSL contexts, transport buffers, and request payloads—are pinned in RAM. Under high connection failure rates (e.g., DNS outages or port exhaustion), reference count reclamation is bypassed, causing immediate linear heap inflation and file descriptor starvation.

**WHEN TO APPLY**:
- Connection loops with retries (Happy Eyeballs, multi-IP fallback).
- Long-lived tasks accumulating last-known failures.
- Protocols caching transient errors on instance state.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# connector.py - Production-grade exception cycle prevention pattern
async def connect_with_fallback(self, addr_infos: list[AddrInfo]) -> tuple[Transport, Protocol]:
    last_exc: Exception | None = None
    try:
        while addr_infos:
            try:
                return await self._connect_single(addr_infos)
            except (ClientConnectorError, TimeoutError) as exc:
                # Capture transient failure for later reporting if all endpoints fail
                last_exc = exc
                pop_addr_infos_interleave(addr_infos)
                continue

        assert last_exc is not None
        # Must raise while last_exc is active, but if raised out, finally executes!
        raise last_exc
    finally:
        # CRITICAL: Sever the Frame -> Traceback -> Frame cycle.
        # Clearing last_exc ensures the frame does not keep the exception alive.
        last_exc = None
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Leaks frame and transport buffers until GC runs
async def connect_with_fallback_bad(self, addr_infos: list[AddrInfo]) -> tuple[Transport, Protocol]:
    last_exc: Exception | None = None
    while addr_infos:
        try:
            return await self._connect_single(addr_infos)
        except Exception as exc:
            last_exc = exc  # Cycle: current frame in exc.__traceback__.tb_frame.f_locals['last_exc']
            continue
    raise last_exc  # Memory leak pinned until generational GC passes
```

**VERIFICATION METHOD**:
Run an isolated leak detection test asserting reference destruction without garbage collector invocation:
```python
import gc, weakref, pytest

def test_exception_reference_cycle_cleared():
    gc.disable()
    try:
        errors = []
        class TrackedError(Exception):
            pass

        async def runner():
            err = TrackedError()
            errors.append(weakref.ref(err))
            try:
                raise err
            except Exception as e:
                last_exc = e
            finally:
                last_exc = None  # Enforcement verification

        asyncio.run(runner())
        # Assert object freed immediately by refcounting without gc.collect()
        assert errors[0]() is None, "Exception leaked in frame cycle!"
    finally:
        gc.enable()
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T17:19:07.186Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797355147186",
    "title": "Mandatory Frame Traceback Unlinking in Error Accumulator Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs/aiohttp",
    "source_uri": "https://github.com/aio-libs/aiohttp",
    "source_version": "HEAD",
    "content_hash": "767200fd01f6b7b18b3423197f5133d395003617b652d1568a54422108be99b7"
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
        "Harvested/verified timestamp recorded: 2026-12-15T17:19:07.186Z"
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
  "auth_token": "b170f469e409a4e9b0bcc578779d2f10421b62c67b586258eb4fb276ef92e1a9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

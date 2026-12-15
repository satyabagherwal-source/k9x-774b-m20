# Candidate Directive: [CD-VLFS] Mandatory Frame Traceback Unlinking in Error Accumulator Loops

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs-aiohttp-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T17:19:56.280Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aio-libs-aiohttp-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs-aiohttp-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T17:19:56.280Z`  
> **Learning ID**: `LEARN-EVO-aio-libs-aiohttp-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T17:19:56.483Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797355196483",
    "title": "Mandatory Frame Traceback Unlinking in Error Accumulator Loops",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs-aiohttp-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e39c9d9271998d10e687dc77e32b52ba219fd48773066d0a7ae50344295d112f"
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
        "Harvested/verified timestamp recorded: 2026-12-15T17:19:56.484Z"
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
  "auth_token": "1f2a15464fa0f091150be25e2968339ecdfba01cb64e462269a4d7348fea8a18"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-GS09] Dual-Mode Stream Consumption Mutual Exclusion Invariant

<!-- PROVENANCE_START
{
  "source_repository": "vectifyai-pageindex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:48:49.958Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vectifyai-pageindex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vectifyai-pageindex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:48:49.958Z`  
> **Learning ID**: `LEARN-EVO-vectifyai-pageindex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When exposing an asynchronous or streaming iterator that can project its underlying event stream into multiple structural modalities (e.g., raw text deltas vs. typed structured tool events), the stream abstraction **MUST** enforce atomic, single-consumer claim invariants. Accessing an alternate modality on an already-claimed or actively-consumed stream **MUST** raise a distinct domain error. Debugger property probing or attribute reflection **MUST NOT** inadvertently claim the consumption state.

**WHY**:
Streaming network protocols (SSE, HTTP chunked transfer, WebSockets) provide a forward-only, unbuffered generator pipeline. If a consumer begins consuming a stream as plain text, and another component attempts to read structured JSON-RPC / tool-call events from the same stream instance, reading from the underlying iterator will drop frames or corrupt the parsing frame boundary for both consumers. Furthermore, if attribute properties evaluate the iterator upon access, inspecting the stream in IDE debuggers or logging frameworks (`getattr(stream, "events")`) will prematurely lock or advance the stream, causing userland execution to fail with missing tokens.

**WHEN TO APPLY**:
Apply to any streaming client interface in LLM gateways, agentic tool harnesses, or real-time event proxies where responses can be consumed as either consolidated display text or structured protocol events.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Iterator, Optional, Any, Callable
from dataclasses import dataclass

class StreamConsumptionViolation(Exception):
    """Raised when an active stream is consumed via multiple conflicting modalities."""
    pass

class SafeMultimodalStream:
    """Guarantees mutually exclusive consumption of text vs event stream projections."""
    def __init__(self, raw_generator_factory: Callable[[], Iterator[dict[str, Any]]]):
        self._generator_factory = raw_generator_factory
        self._active_iterator: Optional[Iterator[dict[str, Any]]] = None
        self._claimed_view: Optional[str] = None
        self._closed: bool = False

    def _claim(self, requested_view: str) -> None:
        if self._claimed_view is not None and self._claimed_view != requested_view:
            raise StreamConsumptionViolation(
                f"Stream already locked to '{self._claimed_view}' view; "
                f"cannot consume as '{requested_view}'."
            )
        self._claimed_view = requested_view

    def __iter__(self) -> Iterator[str]:
        return self

    def __next__(self) -> str:
        self._claim("text")
        if self._active_iterator is None:
            if self._closed:
                raise StopIteration
            self._active_iterator = self._generator_factory()
        
        while True:
            chunk = next(self._active_iterator)
            if chunk.get("type") == "text_delta":
                return chunk["delta"]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:48:50.120Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245330120",
    "title": "Dual-Mode Stream Consumption Mutual Exclusion Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vectifyai-pageindex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2c9ce3dbb177bda7563c9ad820b3eec05e54475c2aac56743403ff11ba440133"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T10:48:50.120Z"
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
  "auth_token": "617b18807f47951f836eb0c29259334edaf192af4adf7d2c5acabf8428ab0ffc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

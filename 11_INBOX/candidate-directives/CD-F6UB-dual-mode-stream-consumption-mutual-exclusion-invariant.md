# Candidate Directive: [CD-F6UB] Dual-Mode Stream Consumption Mutual Exclusion Invariant

<!-- PROVENANCE_START
{
  "source_repository": "VectifyAI/PageIndex",
  "source_url": "https://github.com/VectifyAI/PageIndex",
  "source_version": "7fd90cb3",
  "license": "MIT",
  "timestamp": "2026-12-14T10:47:36.035Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vectifyai-pageindex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [VectifyAI/PageIndex](https://github.com/VectifyAI/PageIndex) (Revision: `7fd90cb3`).  
> **License**: MIT | **Timestamp**: `2026-12-14T10:47:36.035Z`  
> **Learning ID**: `learn-github-vectifyai-pageindex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

    @property
    def events(self) -> Iterator[dict[str, Any]]:
        """Consuming the returned generator claims the view. 
        Evaluating this property alone DOES NOT claim it."""
        def _consume() -> Iterator[dict[str, Any]]:
            self._claim("events")
            if self._active_iterator is None:
                if self._closed:
                    return
                self._active_iterator = self._generator_factory()
            for event in self._active_iterator:
                yield event

        return _consume()

    def close(self) -> None:
        self._closed = True
        if hasattr(self._active_iterator, "close"):
            self._active_iterator.close()
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Property access immediately consumes or binds the generator
class LeakyStream:
    def __init__(self, raw_stream):
        self.raw_stream = raw_stream
        self.mode = None

    @property
    def events(self):
        # BUG: Merely evaluating obj.events in a debugger claims mode!
        self.mode = "events"
        return self.raw_stream

    def __iter__(self):
        # BUG: If debugger touched .events, user code fails here!
        if self.mode == "events":
            raise RuntimeError("Already consumed as events")
        return self.raw_stream
```

**VERIFICATION METHOD**:
Test that accessing the `.events` property without iterating does not lock the text view, but iterating both causes an explicit `StreamConsumptionViolation`:
```python
def test_stream_view_mutual_exclusion():
    def mock_gen():
        yield {"type": "text_delta", "delta": "hello"}
        yield {"type": "tool_call", "name": "search"}

    stream = SafeMultimodalStream(mock_gen)
    
    # Assert property inspection is side-effect free
    _ = stream.events
    assert stream._claimed_view is None, "Accessing property must not claim stream view"
    
    # Assert text consumption works
    first_chunk = next(stream)
    assert first_chunk == "hello"
    assert stream._claimed_view == "text"
    
    # Assert conflicting consumption raises violation
    import pytest
    with pytest.raises(StreamConsumptionViolation):
        for _ in stream.events:
            pass
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:47:36.034Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245256034",
    "title": "Dual-Mode Stream Consumption Mutual Exclusion Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "VectifyAI/PageIndex",
    "source_uri": "https://github.com/VectifyAI/PageIndex",
    "source_version": "HEAD",
    "content_hash": "9f1573cda1a38746e31079c1bb1a0a500260d9f7ddd018528aadb63c1463f1bf"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:47:36.034Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e5d18613d1f143d186719696029bb9e70dad4f31e5e586c5c173735d8292deba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

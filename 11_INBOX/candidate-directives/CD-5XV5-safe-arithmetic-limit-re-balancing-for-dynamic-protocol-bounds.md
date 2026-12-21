# Candidate Directive: [CD-5XV5] Safe Arithmetic Limit Re-Balancing for Dynamic Protocol Bounds

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs/aiohttp",
  "source_url": "https://github.com/aio-libs/aiohttp",
  "source_version": "511f6675",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T12:02:05.105Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aio-libs-aiohttp",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) (Revision: `511f6675`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T12:02:05.105Z`  
> **Learning ID**: `learn-github-aio-libs-aiohttp`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When validating an incoming data stream's combined size against a dynamically adjustable upper bound where components are represented as signed or architecture-dependent integers (e.g., C `Py_ssize_t` or signed 32/64-bit integers), you **MUST NOT** perform addition of the constituent parts prior to comparison (`A + B + C >= Limit`). You **MUST** check existing consumed buffers first (`A >= Limit`), and then evaluate incoming deltas against the remaining headroom via subtraction (`B >= Limit - A`).

**WHY**:
On 32-bit platforms or architectures where chunk lengths approach maximum addressable memory boundaries (`sys.maxsize`, `2**31 - 1`), computing `frame_len + unread_bytes + len(partial)` can overflow the underlying integer type into negative numbers or trigger an arithmetic overflow exception before the threshold guard runs. Re-balancing the equation to `incoming >= limit - consumed` mathematically eliminates overflow and underflow vulnerabilities.

**WHEN TO APPLY**:
Apply in any transport-level framing reader (WebSockets, HTTP/2 frames, gRPC, custom binary protocols) where limits can be mutated mid-stream or mid-frame while previous fragments remain buffered in memory.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
def set_max_msg_size(self, max_msg_size: int) -> None:
    self._max_msg_size = max_msg_size
    if not max_msg_size or self._exc is not None:
        return

    # Invariant Guard 1: Validate buffered segments independently
    consumed = len(self._partial)
    if consumed >= self._max_msg_size:
        self._set_msg_size_error(consumed)
        return

    # Invariant Guard 2: If inside an in-flight frame, calculate remaining headroom
    # Prevents integer overflow: incoming >= (Limit - Consumed)
    if self._state in {READ_PAYLOAD_MASK, READ_PAYLOAD} and self._frame_opcode in {
        OP_CODE_TEXT,
        OP_CODE_BINARY,
        OP_CODE_CONTINUATION,
    }:
        incoming = self._frame_payload_len + self._payload_bytes_to_read
        if incoming >= (self._max_msg_size - consumed):
            self._set_msg_size_error(incoming + consumed)
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: Addition can exceed INT_MAX / Py_ssize_t Max or overflow
# on 32-bit systems, causing bypass or unexpected crashes.
def set_max_msg_size_flawed(self, max_msg_size: int) -> None:
    self._max_msg_size = max_msg_size
    # DANGEROUS: frame_payload_len + payload_bytes_to_read + len(_partial)
    # wraps to negative or crashes when frame_payload_len is sys.maxsize
    msg_size = self._frame_payload_len + self._payload_bytes_to_read + len(self._partial)
    if msg_size >= self._max_msg_size:
        self._set_msg_size_error(msg_size)
```

**VERIFICATION METHOD**:
Inject a frame header advertising `sys.maxsize` payload length following a non-empty partial buffer. Verify that an immediate `MESSAGE_TOO_BIG` error is raised without arithmetic overflow, integer truncation, or memory allocation:
```python
def test_overflow_protection(parser, queue):
    parser._feed_data(build_frame(b"a", WSMsgType.TEXT, is_fin=False))
    # Send frame header claiming sys.maxsize continuation bytes
    parser._feed_data(PACK_LEN3(0x80 | WSMsgType.CONTINUATION, 127, sys.maxsize))
    parser.set_max_msg_size(256)
    exc = queue.exception()
    assert isinstance(exc, WebSocketError)
    assert exc.code == WSCloseCode.MESSAGE_TOO_BIG
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:02:05.103Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797854525103",
    "title": "Safe Arithmetic Limit Re-Balancing for Dynamic Protocol Bounds",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs/aiohttp",
    "source_uri": "https://github.com/aio-libs/aiohttp",
    "source_version": "HEAD",
    "content_hash": "dbcbba1e55336ab87173dd4e0afbee7efbea0f6c1b66899df4fc584e37aedf67"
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
        "Harvested/verified timestamp recorded: 2026-12-21T12:02:05.103Z"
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
  "auth_token": "d0099221c98e35fa173787211582a457214278a580d55d6c0b152aae2315340c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

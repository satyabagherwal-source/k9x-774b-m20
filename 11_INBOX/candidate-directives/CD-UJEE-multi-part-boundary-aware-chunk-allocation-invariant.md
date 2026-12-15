# Candidate Directive: [CD-UJEE] Multi-Part Boundary-Aware Chunk Allocation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs/aiohttp",
  "source_url": "https://github.com/aio-libs/aiohttp",
  "source_version": "65aa0802",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T17:19:07.190Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aio-libs-aiohttp",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) (Revision: `65aa0802`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T17:19:07.190Z`  
> **Learning ID**: `learn-github-aio-libs-aiohttp`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When consuming a framed, delimited stream (such as MIME multipart bodies), the read chunk allocation size `read_chunk(size)` MUST be dynamically clamped such that `size >= len(boundary_delimiter)`. Systems MUST NOT use a static read buffer smaller than the framing delimiter. Furthermore, variable-length metadata header fields (e.g., `_charset_`, character encodings) MUST be consumed in an incremental accumulator loop bounded by strict upper-bound byte checks until EOF or delimiter encounter.

**WHY**:
Framed multipart parsing algorithms search for delimiter strings (`--{boundary}`) in their read buffers. If the underlying stream driver enforces an invariant where chunk requests cannot be smaller than the boundary sequence, passing a smaller arbitrary constant (e.g., `read_chunk(32)` when the MIME boundary is 70 characters) triggers an unrecoverable `AssertionError` or halts the parser. Conversely, if an intermediate chunk boundary splits a short metadata field (e.g., `_charset_ = "utf-8"` arriving as `b"utf-"` and `b"8"`), a single `read_chunk()` call truncates the token, defaulting or corrupting parser encoding contexts.

**WHEN TO APPLY**:
- MIME multipart and multipart/form-data decoders.
- Chunked transfer-encoding framing readers.
- Boundary-delimited protocol decoders (SMTP, HTTP multi-part).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# multipart.py - Production-grade boundary-bounded accumulation pattern
async def parse_charset_field(part: BodyPartReader) -> str:
    # 1. Enforce chunk size invariant: must accommodate at least boundary length
    size = max(32, part._boundary_len)
    charset_buffer = bytearray()
    
    # 2. Loop until EOF or bound exceeded; do not assume single read completes token
    while not part.at_eof():
        chunk = await part.read_chunk(size)
        charset_buffer += chunk
        
        # 3. Defensive security check against resource exhaustion (zip-bomb style header)
        # WHATWG spec max encoding length is 19 chars; 31 bytes absolute hard ceiling.
        if len(charset_buffer) > 31:
            raise RuntimeError("Invalid default charset: Token exceeds security bounds")
            
    return charset_buffer.strip().decode("ascii")
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Crashes on long boundaries and truncates split packets
async def parse_charset_field_bad(part: BodyPartReader) -> str:
    # Crashes with AssertionError if part._boundary_len > 32!
    # Truncates if network packet splits charset across reads!
    charset = await part.read_chunk(32)
    if len(charset) > 31:
        raise RuntimeError("Invalid default charset")
    return charset.strip().decode()
```

**VERIFICATION METHOD**:
Execute reader test across arbitrary small transport chunking:
```python
async def test_multipart_split_read_boundary():
    class TwoByteStream:
        def __init__(self, data: bytes):
            self.data = data
            self.pos = 0
        async def read(self, size: int) -> bytes:
            assert size >= 70, f"Violation: Read size {size} is smaller than boundary 70!"
            chunk = self.data[self.pos:self.pos + 2]
            self.pos += len(chunk)
            return chunk

    # Must parse successfully without AssertionError or truncated character sets
    reader = MultipartReader(headers, TwoByteStream(payload))
    part = await reader.next()
    assert part.get_charset("default") == "iso-8859-1"
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T17:19:07.189Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797355147189",
    "title": "Multi-Part Boundary-Aware Chunk Allocation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs/aiohttp",
    "source_uri": "https://github.com/aio-libs/aiohttp",
    "source_version": "HEAD",
    "content_hash": "5dfafb3c508b027a6cc6519262aab8eda4f2cd5aefa27a9ec870f75f8f5cabb0"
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
        "Harvested/verified timestamp recorded: 2026-12-15T17:19:07.189Z"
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
  "auth_token": "203b19de6702a1ee2f28db6defaa606b04a041f2270a289229e1980df8472e61"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

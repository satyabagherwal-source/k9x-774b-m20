# Candidate Directive: [CD-VLFT] Multi-Part Boundary-Aware Chunk Allocation Invariant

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T17:19:56.488Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797355196488",
    "title": "Multi-Part Boundary-Aware Chunk Allocation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs-aiohttp-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "050d7739430a1b434c24cb9a695a6d4f4f812ea253cadf9c531ca89e6bb23f39"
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
        "Harvested/verified timestamp recorded: 2026-12-15T17:19:56.488Z"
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
  "auth_token": "4c4e889f37463874c26ebb347a29ab445fdb56d5518a4f94a46320e8613d0c7e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

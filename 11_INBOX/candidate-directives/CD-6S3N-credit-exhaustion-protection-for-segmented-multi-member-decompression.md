# Candidate Directive: [CD-6S3N] Credit-Exhaustion Protection for Segmented/Multi-Member Decompression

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
When decompressing unbounded streams that support concatenated independent archive members or frames (e.g., concatenated gzip/deflate, multi-frame zstandard RFC 8878), the decompressor **MUST** implement a cost-credit amortization system that bounds the minimum byte size per member, and it **MUST** process trailing unused bytes using a progressively doubling window rather than re-slicing entire buffer remnants on every boundary.

**WHY**:
Malicious compressed streams can concatenate thousands of tiny 20-to-30 byte valid compression members ("gzip bombs" / "member bombs"). Because each boundary transitions `eof=True`, creates a brand new decompressor instance, and copies trailing data into `unused_data`, feeding the whole remaining buffer into each fresh instance causes $O(N^2)$ quadratic memory copying and CPU exhaustion.

**WHEN TO APPLY**:
Any stream decompression pipeline supporting multi-member gzip/deflate or multi-frame zstd decoding over non-trusted client connections.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
class ConcatDecompressionHandler:
    MEMBER_WINDOW_MIN = 64
    MEMBER_WINDOW_MAX = 65536
    MEMBER_COST = 32
    MAX_DECOMPRESS_MEMBERS = 1024
    MAX_MEMBER_CREDIT = MAX_DECOMPRESS_MEMBERS * MEMBER_COST

    def __init__(self):
        self._member_credit = self.MAX_MEMBER_CREDIT
        self._member_input: int | None = None
        self._decompressor = self._new_decompressor()

    def _start_member(self, unread_bytes: int) -> None:
        credit = self.MAX_MEMBER_CREDIT
        if self._member_input is not None:
            # Credit back actual payload consumed by previous member
            credit = min(credit, self._member_credit + self._member_input - unread_bytes)
        credit -= self.MEMBER_COST
        if credit < 0:
            raise TooManyMembersError("Compressed stream has too many small members")
        self._member_credit = credit
        self._member_input = unread_bytes
        self._decompressor = self._new_decompressor()

    def decompress_members(self, remaining: memoryview, max_length: int) -> bytes:
        pos = 0
        window = self.MEMBER_WINDOW_MIN
        parts = []
        while pos < len(remaining):
            if self._decompressor.eof:
                self._start_member(len(remaining) - pos)
                window = self.MEMBER_WINDOW_MIN  # Reset window on member transition
            end = min(pos + window, len(remaining))
            chunk = self._decompressor.decompress(remaining[pos:end])
            if chunk:
                parts.append(chunk)
            pos = end
            window = min(window * 2, self.MEMBER_WINDOW_MAX)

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
    "title": "Credit-Exhaustion Protection for Segmented/Multi-Member Decompression",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs-aiohttp-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f374f88485c074a1c9713f368ecfbe69690cda6c48a706ce9a3d794bd8b83d8e"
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
  "auth_token": "9b2f63c02d4218055ecdf369c1f152d5adc1d1c4ecfafff667198421ce15d643"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

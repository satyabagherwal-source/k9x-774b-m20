# Candidate Directive: [CD-5XV6] Credit-Exhaustion Protection for Segmented/Multi-Member Decompression

<!-- PROVENANCE_START
{
  "source_repository": "aio-libs/aiohttp",
  "source_url": "https://github.com/aio-libs/aiohttp",
  "source_version": "511f6675",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T12:02:05.106Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aio-libs-aiohttp",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aio-libs/aiohttp](https://github.com/aio-libs/aiohttp) (Revision: `511f6675`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T12:02:05.106Z`  
> **Learning ID**: `learn-github-aio-libs-aiohttp`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        return b"".join(parts)
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL SECURITY FLAW: $O(N^2)$ quadratic copying and unconstrained member allocation
def decompress_members_naive(decompressor, raw_bytes):
    while raw_bytes:
        chunk = decompressor.decompress(raw_bytes)
        if decompressor.eof:
            # Passing raw_bytes directly copies entire tail buffer repeatedly
            raw_bytes = decompressor.unused_data
            decompressor = zlib.decompressobj()  # Unbounded instance creation
```

**VERIFICATION METHOD**:
Synthesize a payload containing 2,000 concatenated valid 10-byte gzip streams. Assert that decompression halts with `TooManyMembersError` well before allocating 2,000 internal decompressors or quadratic CPU spikes.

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
    "title": "Credit-Exhaustion Protection for Segmented/Multi-Member Decompression",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aio-libs/aiohttp",
    "source_uri": "https://github.com/aio-libs/aiohttp",
    "source_version": "HEAD",
    "content_hash": "fdc3347b5541b5e76c5edb69a47c850fee39e9a5ac74812393a9577ef22c4d1a"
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
  "auth_token": "d4b9dc74f7a72f50257ab609bc5ce2246f19893902fce91b61acd8055e518eee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

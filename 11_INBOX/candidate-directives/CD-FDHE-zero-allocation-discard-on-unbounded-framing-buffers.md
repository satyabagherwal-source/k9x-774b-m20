# Candidate Directive: [CD-FDHE] Zero-Allocation Discard on Unbounded Framing Buffers

<!-- PROVENANCE_START
{
  "source_repository": "tokio-rs-tokio-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:47:44.463Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tokio-rs-tokio-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tokio-rs-tokio-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:47:44.463Z`  
> **Learning ID**: `LEARN-EVO-tokio-rs-tokio-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: Any streaming protocol decoder processing untrusted, variable-length, delimited inputs MUST accept an explicit maximum length bound (`max_length`) and implement a two-phase discarding drain state (`is_discarding = true`). Decoders MUST NOT accumulate unbounded bytes in dynamic buffers while searching for non-existent delimiters.

**WHY**: Failure to limit incoming frame chunks allows malicious or broken peers to stream infinite byte sequences devoid of delimiters, linearly inflating the capacity of the consumer's `BytesMut` buffer until process termination via Out-Of-Memory (OOM) or complete executor memory exhaustion. If a decoder emits an error upon exceeding `max_length` but fails to actively discard incoming bytes until the next delimiter arrives, subsequent reads will repeatedly hit the length ceiling on the same malformed chunk, locking the stream into an unrecoverable failure loop.

**WHEN TO APPLY**: All stateful network decoders, streaming parsers (JSON streams, CSV chunks, HTTP chunked-encoding, custom binary framing), and message bus ingesters handling unbounded I/O streams across unauthenticated boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use bytes::{Buf, Bytes, BytesMut};
use std::cmp;

pub struct BoundedDelimiterCodec {
    next_index: usize,
    max_length: usize,
    is_discarding: bool,
    delimiter: u8,
}

impl BoundedDelimiterCodec {
    pub fn new(delimiter: u8, max_length: usize) -> Self {
        Self {
            next_index: 0,
            max_length,
            is_discarding: false,
            delimiter,
        }
    }

    pub fn decode(&mut self, buf: &mut BytesMut) -> Result<Option<Bytes>, CodecError> {
        loop {
            // Invariant: Clamp search horizon to max_length + 1 or current buffer length
            let read_to = cmp::min(self.max_length.saturating_add(1), buf.len());
            let haystack = &buf[self.next_index..read_to];
            let found_offset = haystack.iter().position(|&b| b == self.delimiter);

            match (self.is_discarding, found_offset) {
                (true, Some(offset)) => {
                    // Delimiter reached while discarding: purge up to delimiter and reset state
                    buf.advance(offset + self.next_index + 1);
                    self.is_discarding = false;
                    self.next_index = 0;
                }
                (true, None) => {
                    // Delimiter not found: discard everything inspected so far
                    buf.advance(read_to);
                    self.next_index = 0;
                    if buf.is_empty() {
                        return Ok(None);
                    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:47:44.638Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245264638",
    "title": "Zero-Allocation Discard on Unbounded Framing Buffers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tokio-rs-tokio-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e430a8a40b080e9c75270f04eacf57217f6b92fdc2aaf45de8650d3e4f51eb8d"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:47:44.639Z"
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
  "auth_token": "d3f754befcd089d9c5e899c759e62f48753c9386522091d5fd374e0e43331e5f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

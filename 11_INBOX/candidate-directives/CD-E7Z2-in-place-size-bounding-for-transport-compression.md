# Candidate Directive: [CD-E7Z2] In-Place Size Bounding for Transport Compression

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs-ntex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T10:56:51.979Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ntex-rs-ntex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs-ntex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T10:56:51.979Z`  
> **Learning ID**: `LEARN-EVO-ntex-rs-ntex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When applying streaming compression codecs (e.g., Gzip, Deflate, Zstd) to network message bodies, the system MUST inspect if the body is fully contiguous in memory AND below a deterministic size threshold (e.g., $\le 16\text{ KiB}$ for Deflate/Gzip, $\le 128\text{ KiB}$ for Zstd). If both conditions hold, the system MUST compress synchronously during response frame construction, write the exact compressed byte count into `Content-Length`, and emit a sized body. The system MUST NOT wrap the body in a streaming chunked encoder (`Transfer-Encoding: chunked`) when the payload is already materialized in memory.

**WHY**:
Framing in-memory data as chunked HTTP responses incurs protocol overhead: chunk size hex encodings, chunk delimiters (`\r\n`), and terminal zero-chunks (`0\r\n\r\n`), combined with repeated async task polling cycles across driver wakeups. In microbenchmarks, bypassing chunk framing for in-memory responses eliminates ~0.5% CPU instructions per HTTP request and prevents downstream client pipeline stalls caused by chunk reassembly.

**WHEN TO APPLY**:
- HTTP/1.1 and HTTP/2 response compression layers.
- RPC message serialization layers where in-memory buffers are transformed before network socket ingestion.
- Gateways and reverse proxies performing transparent edge compression.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::any::Any;
use ntex_bytes::{Bytes, BytesMut};

pub enum ResponseBody<B> {
    Body(B),
    Other(Body),
}

pub enum Body {
    None,
    Empty,
    Bytes(Bytes),
    Message(Box<dyn MessageBodyStream>),
}

pub trait MessageBody: 'static {}

/// Returns the data of a body if and only if it is already contiguous in memory.
fn in_memory<B: MessageBody>(body: &ResponseBody<B>) -> Option<&Bytes> {
    let body = match body {
        ResponseBody::Body(b) => (b as &dyn Any).downcast_ref::<Body>()?,
        ResponseBody::Other(b) => b,
    };
    if let Body::Bytes(data) = body {
        Some(data)
    } else {
        None
    }
}

pub fn apply_compression<B: MessageBody>(
    encoding: ContentEncoding,
    head: &mut ResponseHead,
    body: ResponseBody<B>,
    mut encoder: ContentEncoder,
) -> ResponseBody<B> {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:56:52.186Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797764212185",
    "title": "In-Place Size Bounding for Transport Compression",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs-ntex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e30e0dfb5ca9be87783d0eb58592ee9cf59fa2f7fc771f56cf6f713b4d2e7082"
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:56:52.186Z"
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
  "auth_token": "6d8c2e1238ea09d05474e69d29fb614122ac2fe8455c6103d9748b4c7029ba2b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

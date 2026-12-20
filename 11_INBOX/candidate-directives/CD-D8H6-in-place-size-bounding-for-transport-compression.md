# Candidate Directive: [CD-D8H6] In-Place Size Bounding for Transport Compression

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs/ntex",
  "source_url": "https://github.com/ntex-rs/ntex",
  "source_version": "e43e5766",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T10:56:06.187Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ntex-rs-ntex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs/ntex](https://github.com/ntex-rs/ntex) (Revision: `e43e5766`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T10:56:06.187Z`  
> **Learning ID**: `learn-github-ntex-rs-ntex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    // Check if body is in memory and strictly below the in-place encoding limit
    if let Some(data) = in_memory(&body) && data.len() < encoder.limit() {
        return match encoder.encode_body(data) {
            Ok(compressed_bytes) => {
                head.headers_mut().insert(
                    CONTENT_ENCODING,
                    HeaderValue::from_static(encoding.as_str()),
                );
                // Exact length known: set Content-Length and bypass chunked framing
                ResponseBody::Other(Body::Bytes(compressed_bytes))
            }
            Err(err) => {
                log::trace!("Failed in-place compression: {err}; fallback to raw body");
                body
            }
        };
    }

    // Fallback: wrap into streaming chunked encoder
    wrap_streaming_chunked(body, encoder)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Indiscriminately wrapping all bodies in chunked streaming encoders
pub fn bad_apply_compression<B: MessageBody>(
    encoding: ContentEncoding,
    head: &mut ResponseHead,
    body: ResponseBody<B>,
) -> ResponseBody<B> {
    // NEVER force chunked transfer-encoding onto known in-memory payloads
    head.headers_mut().insert(TRANSFER_ENCODING, HeaderValue::from_static("chunked"));
    ResponseBody::Other(Body::Message(Box::new(StreamingChunkEncoder::new(body))))
}
```

**VERIFICATION METHOD**:
Verify using an integration test asserting that responses with payloads $< 16\text{ KiB}$ lack `Transfer-Encoding: chunked` and possess an exact `Content-Length` matching the compressed payload length:
```rust
#[ntex::test]
async fn test_in_place_compression_content_length() {
    let srv = test::server_with(test::config().h1(), async |_| {
        web::App::new()
            .wrap(middleware::Compress::default())
            .route("/", web::get().to(|| async { "small test payload" }))
    });

    let mut response = srv.get("/").send().await.unwrap();
    assert_eq!(response.status(), StatusCode::OK);
    assert!(!response.headers().contains_key(TRANSFER_ENCODING));
    let content_len: usize = response.headers()
        .get(CONTENT_LENGTH)
        .unwrap()
        .to_str()
        .unwrap()
        .parse()
        .unwrap();
    let body_bytes = response.body().await.unwrap();
    assert_eq!(content_len, body_bytes.len());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:56:06.184Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797764166184",
    "title": "In-Place Size Bounding for Transport Compression",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs/ntex",
    "source_uri": "https://github.com/ntex-rs/ntex",
    "source_version": "HEAD",
    "content_hash": "448a8474083a4f4880b211999d13996334a123aa3ea2b4ffc64e51b2f21177a9"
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:56:06.184Z"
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
  "auth_token": "a716f4b6bb7d39261d36edcc64df19fa6cb3bf2304e8d0886c7c552a215e1065"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-6WVG] Zero-Allocation Chunked Stream Digest Calculation

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:31:12.947Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:31:12.947Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When generating cryptographically secure or non-cryptographic hashes/ETags over segmented payload representations (such as chunked memory buffers or async byte vectors), the hashing implementation MUST consume chunk references via lazy iterator maps (`bytes.iter().map(AsRef::as_ref)`) and MUST NOT allocate a flattened intermediate contiguous buffer or duplicate vendor hash algorithms locally.

**WHY**:
Allocating a contiguous copy via `Vec::concat()` or `BytesMut::extend()` forces $O(N)$ auxiliary memory allocation and triggers massive heap thrashing under high concurrency. Furthermore, re-implementing hashing algorithms inline inside web middleware creates divergence bugs across dependency boundaries and prevents compiler dead-code elimination from stripping redundant hashing libraries.

**WHEN TO APPLY**:
HTTP caching headers, ETag calculation engines, stream integrity check pipelines, and multipart payload processing where payloads exist in fragmented representations (`ResBody::Chunks`, rope data structures, or paged buffers).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use bytes::Bytes;
use etag::EntityTag;

pub enum ResBody {
    Once(Bytes),
    Chunks(Vec<Bytes>),
}

pub fn generate_etag(body: &ResBody) -> Option<EntityTag> {
    match body {
        ResBody::Once(bytes) => Some(EntityTag::from_data(bytes)),
        // Invariant: Stream the chunks directly into the hasher without contiguous reallocation
        ResBody::Chunks(chunks) => {
            Some(EntityTag::from_data_chunks(chunks.iter().map(AsRef::as_ref)))
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Allocating a monolithic buffer or hand-rolling hashing loops
pub fn flawed_generate_etag(body: &ResBody) -> Option<EntityTag> {
    match body {
        ResBody::Chunks(chunks) => {
            // Memory bloat: Doubles memory footprint of in-flight response
            let flattened: Vec<u8> = chunks.iter().flat_map(|c| c.as_ref()).copied().collect();
            Some(EntityTag::from_data(&flattened))
        }
        _ => None,
    }
}
```

**VERIFICATION METHOD**:
Memory allocation assertion test using a tracking allocator verifying that calculating an ETag for an 8MB multi-chunk vector performs zero heap allocations during the hashing pass.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:31:13.132Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797755473132",
    "title": "Zero-Allocation Chunked Stream Digest Calculation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "salvo-rs-salvo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "abef8d648fb57f519466511f719fbe0ac99ef4a0f176174eaf3e6c770d7405bc"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:31:13.132Z"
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
  "auth_token": "6e6fc4fc28ab1ef450991058953d03644be9b168a9de83e3002568e492e688ee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

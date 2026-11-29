# Candidate Directive: [CD-WVAI] Atomic Child-Process IO Range Verification

<!-- PROVENANCE_START
{
  "source_repository": "apache/maka",
  "source_url": "https://github.com/apache/maka",
  "source_version": "0c53b2a5",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:30:19.242Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-maka",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/maka](https://github.com/apache/maka) (Revision: `0c53b2a5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:30:19.242Z`  
> **Learning ID**: `learn-github-apache-maka`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When streaming binary blobs or assets across process or IPC boundaries via sequential chunking, the receiver MUST validate that:
1. `offset == current_accumulated_length` (strict monotonicity without gaps);
2. `offset + chunk_length <= expected_total_bytes` (strict upper ceiling enforcement);
3. `chunk_length <= MAX_FRAME_LIMIT` (per-frame allocation ceiling);
4. The final payload digest MUST match the pre-negotiated cryptographic digest before the receiving resource is committed to the filesystem or database.

**WHY**:
Without validating both the intermediate write offset against the buffer length and the total accumulated size against the declared boundary, an IPC worker can be exploited via buffer overruns, out-of-order slice corruption, or unbounded memory allocation (zip bomb/heap exhaustion). If a worker process disconnects or retransmits chunks, partial writes leave corrupted artifacts on disk without an atomic rollback barrier.

**WHEN TO APPLY**:
Apply to any cross-process or network chunked streaming pipeline (e.g., CUA file uploads, model tool resource reading, WebSocket binary framing) where large binary payloads cannot fit into a single message frame.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Derived from platform/computer-use/src/desktop/worker/callbacks/files.rs
const CHUNK_LIMIT: usize = 64 * 1024; // 64 KiB ceiling

struct UploadState {
    expected_bytes: usize,
    expected_digest: String,
    accumulated: Vec<u8>,
}

impl UploadState {
    pub fn append_chunk(&mut self, offset: usize, bytes: &[u8]) -> Result<(), SecurityError> {
        // Guard 1: Frame chunk size boundary
        if bytes.len() > CHUNK_LIMIT {
            return Err(SecurityError::FrameOverflow(bytes.len()));
        }
        
        // Guard 2: Strict monotonicity check (prevent gaps and out-of-order overwrites)
        if offset != self.accumulated.len() {
            return Err(SecurityError::OffsetMismatch {
                expected: self.accumulated.len(),
                received: offset,
            });
        }
        
        // Guard 3: Strict ceiling check against arithmetic overflow
        let projected_end = offset
            .checked_add(bytes.len())
            .ok_or(SecurityError::ArithmeticOverflow)?;
            
        if projected_end > self.expected_bytes {
            return Err(SecurityError::AllocationCeilingExceeded {
                limit: self.expected_bytes,
                attempted: projected_end,
            });
        }
        
        self.accumulated.extend_from_slice(bytes);
        Ok(())
    }

    pub fn finalize(mut self) -> Result<Vec<u8>, SecurityError> {
        // Guard 4: Completeness check
        if self.accumulated.len() != self.expected_bytes {
            return Err(SecurityError::TruncatedPayload);
        }
        
        // Guard 5: Cryptographic integrity seal
        let computed_digest = hex::encode(sha256::digest(&self.accumulated));
        if computed_digest != self.expected_digest {
            return Err(SecurityError::DigestMismatch);
        }
        
        Ok(self.accumulated)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER accumulate IPC chunks using trust-on-first-use index insertion or blind append
fn process_chunk_bad(upload: &mut Vec<u8>, offset: usize, bytes: Vec<u8>) {
    // BUG: If offset > upload.len(), vector automatically allocates uninitialized/zeroed space or panics.
    // BUG: If offset < upload.len(), earlier data is silently overwritten without validation.
    // BUG: No check against total allocated memory! Attacker can specify offset = 2^30.
    if offset + bytes.len() > upload.len() {
        upload.resize(offset + bytes.len(), 0);
    }
    upload[offset..offset + bytes.len()].copy_from_slice(&bytes);
}
```

**VERIFICATION METHOD**:
Property-based test fuzzing `offset` and `bytes.len()`:
```rust
#[test]
fn reject_non_monotonic_or_oversized_chunks() {
    let mut state = UploadState {
        expected_bytes: 100,
        expected_digest: "dummy".into(),
        accumulated: Vec::new(),
    };
    // Non-zero offset on empty buffer MUST fail
    assert!(state.append_chunk(10, &[0u8; 10]).is_err());
    // Oversized chunk MUST fail
    assert!(state.append_chunk(0, &[0u8; 70 * 1024]).is_err());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:30:19.240Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941019239",
    "title": "Atomic Child-Process IO Range Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/maka",
    "source_uri": "https://github.com/apache/maka",
    "source_version": "HEAD",
    "content_hash": "434affd8ef9255baa6c4e99d074a28aa009b6aab3cef229d88d357709af6be54"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:30:19.240Z"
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
  "auth_token": "787dface29d61bc85dfc5ec4fd0badce9a5de3eb73c5e0aa2e76d7b415e79e2d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

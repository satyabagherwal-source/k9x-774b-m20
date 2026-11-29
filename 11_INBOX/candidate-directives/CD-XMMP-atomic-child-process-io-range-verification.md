# Candidate Directive: [CD-XMMP] Atomic Child-Process IO Range Verification

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:30:54.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:30:54.528Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:30:54.670Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941054670",
    "title": "Atomic Child-Process IO Range Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-maka-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fd49b8e9979635b4e723962d454778851cf90e920419795914593c4e12c26c82"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:30:54.670Z"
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
  "auth_token": "3320435f2f1c18294bf7083608f8f2ee0c4cd7708eaa8d91a1ec2a68cf9821c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

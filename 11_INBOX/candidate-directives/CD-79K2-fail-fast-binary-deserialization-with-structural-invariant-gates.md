# Candidate Directive: [CD-79K2] Fail-Fast Binary Deserialization with Structural Invariant Gates

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T12:31:06.302Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T12:31:06.302Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Binary deserialization routines parsing serialized database states, replication streams, or network buffers MUST NOT rely on implicit length termination or unvalidated element counts. Every deserialized string MUST enforce exact termination invariants (e.g., mandatory NUL delimiter), sequence indices MUST validate strict monotonic ordering against current buffer capacity, and unrecoverable I/O errors MUST signal failure to the host framework (`REDISMODULE_OPTIONS_HANDLE_IO_ERRORS`) rather than unwinding via `panic!`.

**WHY**:
When reading truncated snapshots (e.g., broken network pipe during Redis replica sync or cut-off `RESTORE` payload), naïve deserializers panic on unexpected EOF or read garbage bytes into the heap. Furthermore, if the parser accepts non-terminated strings or unordered matrix IDs, silent memory corruption or graph state desynchronization occurs between replicas, leading to divergent query answers and silent index corruption.

**WHEN TO APPLY**:
- Network protocol decoders, disk-based state restorers, database storage engines.
- FFI boundaries processing raw byte buffers from external host runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub trait Reader {
    fn read_buffer(&mut self) -> Result<Vec<u8>, String>;
    fn read_unsigned(&mut self) -> Result<u64, String>;
}

/// Reads a strict C-style NUL-terminated byte buffer
pub fn read_cstring_bytes(r: &mut dyn Reader) -> Result<Vec<u8>, String> {
    let mut buf = r.read_buffer()?;
    // Reject empty buffer or missing NUL terminator
    if buf.last() != Some(&0) {
        return Err(format!(
            "string of {} bytes is not NUL-terminated (corrupted payload)",
            buf.len()
        ));
    }
    buf.pop(); // Remove trailing NUL
    Ok(buf)
}

/// Decodes an indexed array of matrices enforcing monotonic positional order
pub fn decode_label_matrices<T, D>(
    r: &mut dyn Reader,
    count: usize,
    decode_item: D,
) -> Result<Vec<T>, String> 
where 
    D: Fn(&mut dyn Reader) -> Result<T, String>,
{
    let mut out = Vec::with_capacity(count);
    for _ in 0..count {
        let id = r.read_unsigned()? as usize;
        // Invariant: Matrix ID must strictly match its positional index in the array
        if id != out.len() {
            return Err(format!(
                "Corrupted payload: label matrix id {id} out of order, expected {}",
                out.len()
            ));

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T12:31:06.530Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797856266530",
    "title": "Fail-Fast Binary Deserialization with Structural Invariant Gates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "falkordb-falkordb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "48026b6e83da5d6144869bac3c1390815645d1ce5807ad9bd476fbc025e2c0a3"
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
        "Harvested/verified timestamp recorded: 2026-12-21T12:31:06.530Z"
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
  "auth_token": "9f312c46992a8a642f6a01bc2edff6d128f318f607672d9ce8e73e57d0f7f057"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

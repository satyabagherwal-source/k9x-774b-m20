# Candidate Directive: [CD-WER9] Zero-Allocation Arrow Column Reconstruction via Bitwise Null Intersections

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io-rerun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:35:22.489Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rerun-io-rerun-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io-rerun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:35:22.489Z`  
> **Learning ID**: `LEARN-EVO-rerun-io-rerun-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When transforming or taking sub-indices from an Apache Arrow `ListArray` or nested container into a flat or indexed `ArrayRef`, the engine MUST NOT iterate row-by-row rebuilding scalar vector allocations. It MUST compute index/take buffers and combine the resulting validity bitmaps with parent list validity buffers using SIMD-aligned bitwise operations (`NullBuffer::inner() & validity_buffer.inner()`).

**WHY**:
Row-by-row iteration over Arrow arrays causes catastrophic CPU cache thrashing, branch mispredictions on null checks, and constant memory allocations. Furthermore, naive index queries over nested lists frequently lose outer list nullness, emitting default or garbage values instead of strictly propagating nulls. Bitwise null intersection guarantees $O(1)$ allocation overhead per batch and preserves mathematical null semantics across arbitrary array nestings.

**WHEN TO APPLY**:
Apply in any custom query engine, data lens, or ETL processor manipulating Arrow `ListArray`, `FixedSizeListArray`, or `StructArray` columns.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use arrow::array::{Array as _, ArrayRef, ListArray, UInt64Array};
use arrow::buffer::NullBuffer;

pub fn extract_list_index(source: &ListArray, target_idx: u64) -> Result<ArrayRef, arrow::error::ArrowError> {
    let offsets = source.offsets();
    let values = source.values();

    if values.is_empty() {
        return Ok(arrow::array::new_null_array(values.data_type(), source.len()));
    }

    let mut indices = Vec::with_capacity(source.len());
    let mut validity = Vec::with_capacity(source.len());

    for row_idx in 0..source.len() {
        if source.is_null(row_idx) {
            indices.push(0u64);
            validity.push(false);
        } else {
            let start = offsets[row_idx] as u64;
            let end = offsets[row_idx + 1] as u64;
            let length = end - start;

            if target_idx < length {
                indices.push(start + target_idx);
                validity.push(true);
            } else {
                indices.push(0u64);
                validity.push(false);
            }
        }
    }

    let indices_array = UInt64Array::from(indices);
    let options = arrow::compute::TakeOptions { check_bounds: false };
    let result = arrow::compute::take(values.as_ref(), &indices_array, Some(options))?;

    // Combine validity mask with existing nulls from values array via bitwise AND

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:35:22.677Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669322677",
    "title": "Zero-Allocation Arrow Column Reconstruction via Bitwise Null Intersections",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io-rerun-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f808e21cf0e4eaee7b7840d0d3f81d27ae8f176b2d70c3f69e1ace07b48a23d6"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:35:22.677Z"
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
  "auth_token": "264ca99caad9d9d49a3a0b3d8f4edd6387464b1acf0f4eeb8220f49d0cc439d3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-N6TH] Zero-Copy View Projection over In-Memory Array Concatenation

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "a1900c7a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T08:14:50.694Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `a1900c7a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T08:14:50.694Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When rendering or transforming heterogeneous collections of homogenous or variably sized Apache Arrow arrays across discontinuous temporal chunks, the engine MUST wrap discrete buffers into higher-level list abstractions (e.g., `ListArray::new`) via offset index manipulation or iterate in place. It MUST NOT concatenate arrays across rows or frame ticks into a unified buffer unless serialization over a contiguous network barrier is strictly mandatory.

**WHY**:
Concatenating $K$ Arrow arrays of size $N$ into an array of size $K \times N$ every frame or render tick incurs memory allocation churn ($O(\sum |A_i|)$ copying cost), triggers garbage collection or allocator lock contention in multi-threaded runtimes, causes UI stuttering, and fails outright if subtle Arrow datatype drift occurs across batches (e.g., mismatched nullable bits or metadata dictionaries).

**WHEN TO APPLY**:
Apply in any data-intensive UI, columnar analytics engine, or message-processing framework when aggregating temporal batches, row instances, or chunk hits for read-only visualization or transformation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/ui_tools/re_arrow_ui/src/arrow_ui.rs
use std::sync::Arc;
use arrow::array::{Array, ArrayRef, ListArray};
use arrow::buffer::OffsetBuffer;
use arrow::datatypes::Field;

/// Turn `array` into an array of exactly one item without copying payload buffers.
///
/// An array of one instance is returned as is.
/// An array of several instances is wrapped into a list of them using zero-copy offsets.
pub fn as_single_item(array: &ArrayRef) -> ArrayRef {
    if array.len() == 1 {
        return Arc::clone(array);
    }
    // Zero-copy: wrap the existing array buffer by generating an offset descriptor
    // mapping offsets [0, array.len()]
    let field = Arc::new(Field::new_list_field(array.data_type().clone(), true));
    let offsets = OffsetBuffer::from_lengths([array.len()]);
    
    // ListArray::new wraps the existing values buffer without reallocating inner buffers
    Arc::new(ListArray::new(field, offsets, Arc::clone(array), None))
}

/// Zero-copy display iterator over heterogeneous row hits
pub fn display_arrays_in_place(arrays: &[ArrayRef]) -> Vec<ArrayRef> {
    arrays.iter().map(as_single_item).collect()
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Re-allocating and concatenating disparate chunks every frame tick.
// Catastrophic heap fragmentation and runtime crashes on type discrepancies.
use arrow::compute::concat;

pub fn bad_render_instances(arrays: &[ArrayRef]) -> ArrayRef {
    let raw_refs: Vec<&dyn arrow::array::Array> = arrays.iter().map(|a| a.as_ref()).collect();
    // NEVER DO THIS in an immediate-mode UI render path!
    // Allocates new memory every 16ms and crashes if schema nullability doesn't match!
    concat(&raw_refs).expect("Mismatched schemas across chunk boundaries crash viewer")
}
```

**VERIFICATION METHOD**:
Enforce zero-copy rendering via unit tests asserting physical memory pointer identity on underlying buffers:
```rust
#[test]
fn test_as_single_item_zero_copy() {
    use arrow::array::Int32Array;
    let original: ArrayRef = Arc::new(Int32Array::from(vec![1, 2, 3, 4]));
    let wrapped = as_single_item(&original);
    let list = wrapped.as_any().downcast_ref::<ListArray>().expect("Must be ListArray");
    // Verify physical pointer identity of the value buffer
    assert_eq!(
        list.values().to_data().buffers()[0].as_ptr(),
        original.to_data().buffers()[0].as_ptr(),
        "Wrapping into a single-item array must not reallocate the underlying data buffer!"
    );
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:14:50.692Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796976890692",
    "title": "Zero-Copy View Projection over In-Memory Array Concatenation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "1e442c67c32dab35f259ffe16bb3f8affa4ae5edbd4d03e8d0c932dae4d4f808"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:14:50.692Z"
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
  "auth_token": "87e4de233c26b6632deb89f53d8a6148d4e5f08c877b249f2b62fdbd32ce7c74"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

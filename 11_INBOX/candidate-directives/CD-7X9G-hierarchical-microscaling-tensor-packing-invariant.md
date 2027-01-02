# Candidate Directive: [CD-7X9G] Hierarchical Microscaling Tensor Packing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-jesdga-mistral-5-nano-basalt-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T12:23:40.166Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-jesdga-mistral-5-nano-basalt-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-jesdga-mistral-5-nano-basalt-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T12:23:40.166Z`  
> **Learning ID**: `LEARN-EVO-hf-jesdga-mistral-5-nano-basalt-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing or operating on OCP Microscaling tensors (MXFP4, MXFP8, MXINT8) targeting Blackwell (sm_120+) hardware, the underlying tensor buffer MUST store the raw mantissa nibbles/bytes packed contiguously in row-major tiles matching hardware tensor core fragment dimensions, while all block scaling factors MUST be segregated into an independent contiguous scaling table quantized to power-of-two (E8M0) or block-32 floating-point values aligned to 128-byte cache lines. Kernels MUST NOT interleave scales with mantissas inside the inner GEMM/GEMV stride.

**WHY**:
Interleaving scaling factors inside weight matrices introduces branch divergence and misaligned memory access patterns on Blackwell Tensor Cores, which process 32-element micro-vectors natively in parallel. Storing scales separately aligned to 128-byte boundaries allows the L1/L2 cache prefetchers to stream scale factors directly into register files while the Tensor Core async-copy units (`cuda::memcpy_async` / TMA) stream raw 4-bit mantissas into Shared Memory (SMem) without packing-stride arithmetic overhead.

**WHEN TO APPLY**:
Apply to all model serialization formats, weight packers, and custom low-bit inference engines targeting NVIDIA sm_120+ architectures, specifically when handling sub-byte quantized weights (MXFP4/E2M1, MXFP6, MXFP8).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Production-grade Rust struct representing an aligned MXFP4 tensor container for Blackwell
use std::alloc::{alloc_zeroed, Layout};

pub const MX_BLOCK_SIZE: usize = 32;
pub const TMA_ALIGNMENT: usize = 128;

#[repr(C, align(128))]
pub struct Mxfp4WeightMatrix {
    pub rows: usize,
    pub cols: usize,
    pub num_blocks: usize,
    /// Packed mantissas: 2 nibbles per byte. Shape: [rows, cols / 2]
    pub mantissas: *mut u8,
    /// Contiguous scales: 1 scale per 32 elements. Shape: [rows, cols / 32]
    /// Quantized as E8M0 (power-of-two scale) or standard E8M0/FP8.
    pub scales: *mut u8,
}

impl Mxfp4WeightMatrix {
    pub fn allocate(rows: usize, cols: usize) -> Result<Self, &'static str> {
        if cols % MX_BLOCK_SIZE != 0 {
            return Err("Columns must be an exact multiple of MX block size (32)");
        }
        let total_elements = rows * cols;
        let mantissa_bytes = total_elements / 2;
        let scale_bytes = total_elements / MX_BLOCK_SIZE;

        unsafe {
            let mantissa_layout = Layout::from_size_align(mantissa_bytes, TMA_ALIGNMENT)
                .map_err(|_| "Invalid mantissa memory layout")?;
            let scale_layout = Layout::from_size_align(scale_bytes, TMA_ALIGNMENT)
                .map_err(|_| "Invalid scale memory layout")?;

            let mantissas = alloc_zeroed(mantissa_layout);
            let scales = alloc_zeroed(scale_layout);

            if mantissas.is_null() || scales.is_null() {
                return Err("Failed to allocate pinned/aligned memory for MXFP4 weights");

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T12:23:40.321Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798892620321",
    "title": "Hierarchical Microscaling Tensor Packing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-jesdga-mistral-5-nano-basalt-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5b8cc3c9cbb4a4547b23154fd3d6c15cdb7c26804c38f68d8e06b35e4c537185"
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
        "Harvested/verified timestamp recorded: 2027-01-02T12:23:40.321Z"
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
  "auth_token": "9139384d3f8800c8dcec3cc87802270dc72564b1e961cb049718fad75fa651cc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-M2I7] Zero-DRAM-Expansion Invariant for Extreme Quantization

<!-- PROVENANCE_START
{
  "source_repository": "hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:56.574Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:56.574Z`  
> **Learning ID**: `LEARN-EVO-hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When executing inference or tensor algebra on sub-4-bit weights (such as ternary $\{-1, 0, +1\}$ or binary $\{-1, +1\}$ formats), runtime kernels MUST unpack packed bitstreams directly into register files or tile-local shared memory and execute fused accumulation. Software MUST NOT materialize dequantized high-precision floating-point arrays (`FP32`/`FP16`/`BF16`) into DRAM, Global Memory, or Threadgroup-accessible intermediate buffers.

**WHY**:
At extreme quantization levels ($\le 2$ bits per parameter), arithmetic compute is memory-bandwidth bound. Materializing FP16 weights from packed bits in DRAM increases memory bus traffic by $800\%$ to $930\%$, entirely canceling the throughput advantages of low-bit models, while causing immediate L2 cache eviction and memory starvation on concurrent execution streams.

**WHEN TO APPLY**:
Apply to any quantization inference engine, tensor compilation pipeline (CUDA, Metal Shading Language, WebGPU, Vulkan, CPU AVX-512/AMX), and kernel loader targeting $\le 4\text{-bit}$ numeric representations.

**VERIFIED IMPLEMENTATION PATTERN**:
```metal
// Metal Shading Language (MSL) threadgroup register-level ternary GEMV inner loop
// Dense radix-3 packing: 5 trits per uint8_t (3^5 = 243)
#include <metal_stdlib>
using namespace metal;

struct block_ptq1_0 {
    half d;              // 16-bit block scale factor
    uint8_t qs[7];       // 7 bytes pack 35 trits (32 used per block)
};

kernel void kernel_gemv_ptq1_0(
    device const block_ptq1_0 * x      [[buffer(0)]],
    device const half         * y      [[buffer(1)]],
    device float              * dst    [[buffer(2)]],
    constant uint             & ncols  [[buffer(3)]],
    uint2                       pos    [[thread_position_in_grid]],
    uint                        tiisg  [[thread_index_in_simdgroup]])
{
    const uint row = pos.y;
    const uint num_blocks_per_row = ncols / 32;
    const uint block_idx_start = row * num_blocks_per_row;

    float acc = 0.0f;

    // Process blocks cooperatively in SIMD lane
    for (uint b = tiisg; b < num_blocks_per_row; b += 32) {
        device const block_ptq1_0 & blk = x[block_idx_start + b];
        device const half * y_ptr = y + (b * 32);

        float block_acc = 0.0f;
        uint weight_idx = 0;

        // Direct register-level decoding: NO DRAM / LDS intermediate allocation
        #pragma unroll
        for (int byte_i = 0; byte_i < 7 && weight_idx < 32; ++byte_i) {
            uint32_t val = blk.qs[byte_i];
            
            #pragma unroll

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:56.718Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459516718",
    "title": "Zero-DRAM-Expansion Invariant for Extreme Quantization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ef43064e1cc2d4e7ae9ecd5dbff9c6fc152ca2049a7022cf5b96b95d94dfa8ef"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:56.718Z"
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
  "auth_token": "946f6260dbbdff6a48aecfb64173a005c96b82e0526974e45f3640a785d08d3f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

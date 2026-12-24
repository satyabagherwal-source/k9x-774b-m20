# Candidate Directive: [CD-3ZWW] Dual-Tier Group-Gated Sparse Key Compression

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy4.1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T11:23:35.494Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy4.1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy4.1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T11:23:35.494Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy4.1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing sub-quadratic attention over ultra-long contexts ($>128\text{k}$ tokens), key vectors MUST be pooled through a gated Triton reduction kernel before computing candidate affinity indices, and query routing MUST operate on fixed macro-blocks (query block size $\ge 4096$) selecting from pre-filtered candidate groups. Key pooling operations MUST NOT evaluate fine-grained token-level cross-attention before hierarchical candidate pruning.

**WHY**:
Computing dense cross-attention at $1\text{M}$ tokens requires evaluating $10^{12}$ scalar operations per layer per head. Standard sparse flash attention fails if queries must dynamically compare against all raw uncompressed keys, thrashing GPU shared memory and stalling SRAM-to-HBM transfers. Gated key pooling compresses key sequences by a factor of 4 into macro-groups; hierarchical stage-2 filtering limits cross-attention to exactly top-2048 candidate keys per 8192-query block, achieving an $O(N \cdot K_{\text{cand}})$ compute profile with bounded GPU memory footprint.

**WHEN TO APPLY**:
Apply to transformer attention layers processing sequence lengths $>32,768$ tokens where global token routing is required and standard FlashAttention memory bandwidth consumption degrades end-to-end token generation latency.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import triton
import triton.language as tl

@triton.jit
def _gated_key_pooling_kernel(
    keys_ptr, gate_ptr, pooled_out_ptr,
    stride_k_b, stride_k_s, stride_k_h, stride_k_d,
    stride_g_b, stride_g_s, stride_g_h,
    stride_o_b, stride_o_s, stride_o_h, stride_o_d,
    compress_ratio: tl.constexpr,
    dim: tl.constexpr,
    BLOCK_DIM: tl.constexpr
):
    pid_s = tl.program_id(0) # Block index along compressed sequence
    pid_h = tl.program_id(1) # Head index
    pid_b = tl.program_id(2) # Batch index

    offs_d = tl.arange(0, BLOCK_DIM)
    mask_d = offs_d < dim

    # Accumulator for pooled key vector
    pooled_acc = tl.zeros([BLOCK_DIM], dtype=tl.float32)
    gate_norm = 0.0

    # Pool over compress_ratio window
    for i in range(compress_ratio):
        cur_token_idx = pid_s * compress_ratio + i
        k_ptr = keys_ptr + (pid_b * stride_k_b + cur_token_idx * stride_k_s +
                            pid_h * stride_k_h + offs_d * stride_k_d)
        g_ptr = gate_ptr + (pid_b * stride_g_b + cur_token_idx * stride_g_s + pid_h * stride_g_h)
        
        gate_val = tl.load(g_ptr)
        gate_exp = tl.exp(gate_val)
        key_val = tl.load(k_ptr, mask=mask_d, other=0.0).to(tl.float32)
        
        pooled_acc += key_val * gate_exp
        gate_norm += gate_exp

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T11:23:35.692Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798111415692",
    "title": "Dual-Tier Group-Gated Sparse Key Compression",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-tencent-hy4.1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2b83d8f11e2a382b34c7039d19c14296876604bb6d74125d8a98c5360ed7be60"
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
        "Harvested/verified timestamp recorded: 2026-12-24T11:23:35.693Z"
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
  "auth_token": "d32af15b2992c75c4c0f761f11a72c7b614ffda2542b5597f220ce7a57b04278"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

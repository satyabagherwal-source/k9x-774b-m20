# Candidate Directive: [CD-JROU] NVFP4 Quantized MoE Routing and Scale Invariant Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T11:15:48.667Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T11:15:48.667Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or pruning an MoE architecture with NVFP4 quantized weights across high-degree expert layers, the gating router routing logits MUST be evaluated in high precision (FP32/BF16) prior to token-to-expert permutation, and expert weight scaling factors ($E4M3$ / $E2M1$ scaling blocks) MUST be packed with 16-byte alignment per expert tensor chunk. Quantizing the routing network or dropping routing scale factors across pruned expert indices MUST NOT occur.

**WHY**:
Pruning MoE experts via Neural Architecture Search (e.g., from 288 down to 224) disrupts contiguous weight strides. In NVFP4, weights are packed two 4-bit nibbles per byte, with interleaved micro-scaling factors every 16 or 32 elements. If the index tensor is modified without re-indexing the scale tensor metadata, the Grouped GEMM kernel reads desynchronized exponent scales, leading to silent numerical corruption ($\text{NaN}$ activations or sudden sequence degeneration into repeating padding tokens `154820`).

**WHEN TO APPLY**:
Apply in any Blackwell (GB10, B200) or Hopper deployment using TensorRT-ModelOpt, vLLM, or custom Triton/CUDA kernels where MoE weights are quantized to NVFP4 and expert matrices are pruned or sliced across Tensor Parallel (TP) or Expert Parallel (EP) ranks.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def slice_nvfp4_expert_weights(
    packed_weights: torch.Tensor,      # Shape: [num_experts, intermediate_dim, hidden_dim // 2] (uint8)
    scales: torch.Tensor,              # Shape: [num_experts, intermediate_dim, hidden_dim // block_size] (fp8/bf16)
    active_expert_indices: torch.Tensor # Shape: [kept_experts] (int64) e.g., 224 out of 288
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Safely slices NVFP4 expert weights and corresponding scale factors
    preserving 16-byte alignment and preventing scale desynchronization.
    """
    # Invariant assertion: Verify contiguous packing and expert dimensions
    assert packed_weights.is_contiguous(), "packed_weights must be contiguous"
    assert scales.is_contiguous(), "scales must be contiguous"
    assert active_expert_indices.ndim == 1, "active_expert_indices must be 1D"
    
    kept_experts = active_expert_indices.size(0)
    total_experts = packed_weights.size(0)
    assert kept_experts <= total_experts, "Cannot slice more experts than exist"

    # Verify device boundary
    device = packed_weights.device
    active_indices = active_expert_indices.to(device=device, dtype=torch.long)

    # Slice expert dimension atomically
    sliced_weights = torch.index_select(packed_weights, dim=0, index=active_indices).contiguous()
    sliced_scales = torch.index_select(scales, dim=0, index=active_indices).contiguous()

    # Memory stride and byte alignment check (16-byte alignment required by NVFP4 tensor cores)
    assert sliced_weights.data_ptr() % 16 == 0, (
        f"Memory misaligned: Weight pointer {sliced_weights.data_ptr()} is not 16-byte aligned"
    )
    assert sliced_scales.data_ptr() % 16 == 0, (
        f"Memory misaligned: Scale pointer {sliced_scales.data_ptr()} is not 16-byte aligned"
    )
    
    return sliced_weights, sliced_scales
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:15:48.843Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797074148842",
    "title": "NVFP4 Quantized MoE Routing and Scale Invariant Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c76e3bc61da6945a43e7b5f0262b267679dd401f96c080adbc23f38b4ef885e7"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:15:48.843Z"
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
  "auth_token": "accded1bc3ce639db5947d4055cb270d69d0698e6b823448893d7fe9097556f5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

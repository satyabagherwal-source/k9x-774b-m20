# Candidate Directive: [CD-OYI6] Hybrid SSM-Transformer Layer Quantization Segregation

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-qwen3.8-27b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T05:40:34.959Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-qwen3.8-27b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T05:40:34.959Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing or exporting hybrid recurrent-attention architectures (interleaved SSM/Linear Attention and Full Attention), the engine **MUST NOT** assign uniform quantization scales to recurrent state projections ($W_{conv}$, $W_{gate}$, $\Delta$, $A, B$) and dense attention projections ($W_q, W_k, W_v, W_o$). The engine **MUST** isolate 1D convolution kernels and recurrent state update tensors into non-destructive numerical formats ($\ge 8$-bit integer or 16-bit floating point), while restricting low-bit aggressive quantization ($\le 4$-bit) exclusively to standard Multi-Head Attention Feed-Forward Network (FFN) blocks.

**WHY**:
In linear attention and SSM blocks, state transitions propagate sequentially across long horizons:
$$h_t = \bar{A} h_{t-1} + \bar{B} x_t$$
Quantization noise injected into $\bar{A}$ or the continuous convolution kernel (`linear_conv_kernel_dim: 4`) accumulates exponentially along the sequence length $L$ ($262,144$ tokens). Low-bit precision errors ($<8$ bits) in state matrices induce numerical saturation or gradient vanishing/exploding within the recurrent carry-over, degrading needle-in-a-haystack retrieval and causing catastrophic reasoning divergence.

**WHEN TO APPLY**:
Apply during model quantization, GGUF conversion, or runtime memory packing for any model interleaving SSM/Linear Attention with Full Attention (e.g., Qwen 3.5/3.8, Mamba-Transformer, Jamba, StripedHyena).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any

def assign_gguf_tensor_precision(
    tensor_name: str, 
    tensor_shape: tuple, 
    layer_type: str
) -> str:
    """
    Enforces asymmetric quantization bitwidth across hybrid linear-attention
    and full-attention layers.
    """
    # Invariant: Recurrent 1D convolution weights and state matrices MUST be >= 8-bit
    if "conv1d" in tensor_name or "ssm" in tensor_name or "linear_conv" in tensor_name:
        return "Q8_0"
    
    # Invariant: Attention output gates and normalization scales MUST be high precision
    if "attn_output_gate" in tensor_name or "norm" in tensor_name or "bias" in tensor_name:
        return "F32"
    
    # Invariant: MTP (Multi-Token Prediction) heads dictate speculative accuracy; preserve Q6_K
    if "mtp" in tensor_name:
        return "Q6_K"

    # Hybrid layer check
    if layer_type == "linear_attention":
        # Linear attention key/value projections require strict fidelity to avoid state decay
        if any(proj in tensor_name for proj in ("in_proj", "out_proj", "x_proj")):
            return "Q6_K"
        return "Q5_K_M"
    elif layer_type == "full_attention":
        # Dense FFNs in full attention consume highest memory, safe for Q4_K_M
        if "mlp" in tensor_name or "down_proj" in tensor_name:
            return "Q4_K_M"
        return "Q5_K_M"

    return "Q4_K_M"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T05:40:35.114Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796881235114",
    "title": "Hybrid SSM-Transformer Layer Quantization Segregation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-qwen3.8-27b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e008552ca3022974dc6113321eb3925f390bdc10d8bad071c6f50d98a75fbe50"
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
        "Harvested/verified timestamp recorded: 2026-12-10T05:40:35.115Z"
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
  "auth_token": "94e527e6e153c56c87b10b95a56dffb2c075f3949163bca92c29cc15b658123b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-5C0A] Static LoRA Weight Fusion Invariant with High-Precision Accumulation

<!-- PROVENANCE_START
{
  "source_repository": "hf-akhaliq-minimax-h3-image-character-swap-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T15:10:53.015Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-akhaliq-minimax-h3-image-character-swap-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-akhaliq-minimax-h3-image-character-swap-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T15:10:53.015Z`  
> **Learning ID**: `LEARN-EVO-hf-akhaliq-minimax-h3-image-character-swap-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When fusing Low-Rank Adaptation (LoRA) weights into a base Transformer/DiT checkpoint for deployment, weight accumulation MUST be computed in high-precision float32 or float64 before downcasting to the target inference precision (bfloat16/float16). Systems MUST NEVER compute `W_fused = W_base + scale * (B @ A)` directly in low-precision floating point.

**WHY**: Performing low-rank matrix multiplication and addition directly in float16/bfloat16 causes catastrophic cancellation, subnormal underflow in small singular values, and clipping of extreme weight deviations. Over thousands of attention projections in large models, accumulated truncation error shifts the attention distribution variance, degrading high-frequency textures and causing facial artifacts or color banding.

**WHEN TO APPLY**: Any offline adapter fusion, model merging, or compilation pipeline (Diffusers, PEFT, vLLM, TensorRT-LLM) where adapters are statically absorbed into base weights.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict

def fuse_lora_into_base_linear(
    base_linear: nn.Linear,
    lora_A: torch.Tensor,
    lora_B: torch.Tensor,
    alpha: float,
    rank: int
) -> None:
    """
    Statically fuses LoRA decomposition matrices into an nn.Linear weight matrix
    with strict numerical precision preservation.
    """
    scale = alpha / rank
    original_dtype = base_linear.weight.dtype
    original_device = base_linear.weight.device

    with torch.no_grad():
        # Step 1: Upcast base weights to float32 to prevent mantissa truncation
        base_w_f32 = base_linear.weight.to(device="cpu", dtype=torch.float32)
        lora_A_f32 = lora_A.to(device="cpu", dtype=torch.float32)
        lora_B_f32 = lora_B.to(device="cpu", dtype=torch.float32)

        # Step 2: Compute low-rank delta product in high precision
        # B: (out_features, rank), A: (rank, in_features) -> (out_features, in_features)
        delta_w = torch.matmul(lora_B_f32, lora_A_f32) * scale

        # Step 3: In-place high-precision accumulation
        fused_w_f32 = base_w_f32 + delta_w

        # Step 4: Validate numerical integrity prior to downcasting
        if torch.isnan(fused_w_f32).any() or torch.isinf(fused_w_f32).any():
            raise FloatingPointError("Numerical instability detected: NaN/Inf generated during LoRA fusion.")

        # Step 5: Cast back to target execution dtype and write to parameter
        base_linear.weight.data.copy_(fused_w_f32.to(dtype=original_dtype, device=original_device))
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T15:10:53.193Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797520253193",
    "title": "Static LoRA Weight Fusion Invariant with High-Precision Accumulation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-akhaliq-minimax-h3-image-character-swap-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "df77b763358d8e5b3b5fc8f329d3d3c57049cff73fdd91e125d62994af1227ee"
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
        "Harvested/verified timestamp recorded: 2026-12-17T15:10:53.193Z"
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
  "auth_token": "4e01e8d46b589aad52bf958db0ea725d7dd0a492f2c87f96d2650ad37461f078"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

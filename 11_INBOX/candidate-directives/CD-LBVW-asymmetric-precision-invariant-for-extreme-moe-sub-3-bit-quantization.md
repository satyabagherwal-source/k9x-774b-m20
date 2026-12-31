# Candidate Directive: [CD-LBVW] Asymmetric Precision Invariant for Extreme MoE Sub-3-Bit Quantization

<!-- PROVENANCE_START
{
  "source_repository": "hf-angelslim-hy4-flash-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T23:14:36.277Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-angelslim-hy4-flash-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-angelslim-hy4-flash-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T23:14:36.277Z`  
> **Learning ID**: `LEARN-EVO-hf-angelslim-hy4-flash-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing an MoE (Mixture of Experts) model where routed expert parameters undergo sub-3-bit quantization ($\le 3.0 \text{ bpw}$, such as `IQ2_XXS`, `IQ2_XS`, `IQ1_S`), the engineering pipeline **MUST NOT** downscale non-expert shared tensors (Self-Attention $W_q, W_k, W_v, W_o$, Router Gating Networks, and LayerNorm scales) to intermediate integer formats (e.g., `Q8_0` or `Q4_0`). Non-expert tensors **MUST** remain pinned in 16-bit precision (`BF16` or `FP16`).

**WHY**:
In an MoE architecture with dozens or hundreds of routed experts, non-expert dense layers constitute less than $5\text{--}12\%$ of total parameter volume, yet they act as the information routing and attention synchronization backbone. At sub-3-bit expert quantization, quantization noise across the FFN blocks is extremely high. Compounding this error by quantizing the attention projections or the routing network leads to catastrophic routing collapse (where the router continuously assigns tokens to the wrong experts or uncalibrated fallback experts), degrading token generation into deterministic repetitive loops or degenerate perplexity ($PPL \to \infty$). Preserving attention and routing weights in uncompressed `BF16` costs negligible memory overhead ($\approx 4\text{--}8 \text{ GiB}$) but maintains baseline representation fidelity.

**WHEN TO APPLY**:
- In any MoE model quantization pipeline (e.g., DeepSeek-V2/V3, Mixtral, Hy4-flash, Qwen-MoE).
- Whenever target routed expert bitwidth drops below $3.5 \text{ bpw}$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import Dict, Any

def assign_moe_tensor_quantization_type(
    tensor_name: str,
    tensor_shape: tuple,
    target_bpw_profile: str
) -> str:
    """
    Enforces the Asymmetric Precision Invariant:
    If profile is extreme sub-3-bit (e.g., IQ2_AH), expert projections take
    IQ2_XXS/Q4_K, but non-expert weights MUST strictly retain BF16.
    """
    # Identify whether tensor belongs to MoE routed experts
    is_routed_expert = bool(re.search(r"layers\.\d+\.feed_forward\.experts\.\d+\.", tensor_name))
    is_router_gate = bool(re.search(r"layers\.\d+\.feed_forward\.gate\.", tensor_name))
    is_attention = bool(re.search(r"layers\.\d+\.attention\.", tensor_name))
    is_norm_or_embed = bool(re.search(r"(norm|embedding|output)\.", tensor_name))

    if target_bpw_profile == "IQ2_AH":
        if is_routed_expert:
            if "down_proj" in tensor_name:
                # Down-projection is the bottleneck for expert signal reconstruction
                return "GGML_TYPE_Q4_K"
            elif any(proj in tensor_name for proj in ["gate_proj", "up_proj"]):
                # High-dimensional up/gate projections can tolerate 2.0625 bpw
                return "GGML_TYPE_IQ2_XXS"
            else:
                return "GGML_TYPE_Q4_K"
        elif is_router_gate or is_attention or is_norm_or_embed:
            # NON-EXPERT INVARIANT: Pin strictly to BF16 to prevent routing collapse
            return "GGML_TYPE_BF16"
        else:
            return "GGML_TYPE_BF16"

    elif target_bpw_profile == "Q4_K_M":
        if is_routed_expert:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T23:14:36.520Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798758876519",
    "title": "Asymmetric Precision Invariant for Extreme MoE Sub-3-Bit Quantization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-angelslim-hy4-flash-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ced5d97b1a8975484fac7101e1fc2809740be06488645a19a69f61f789b83669"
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
        "Harvested/verified timestamp recorded: 2026-12-31T23:14:36.520Z"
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
  "auth_token": "5827ca4049606546b46dfc6f716731c4772c68443fe90aa3ef2bf7160af95c66"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

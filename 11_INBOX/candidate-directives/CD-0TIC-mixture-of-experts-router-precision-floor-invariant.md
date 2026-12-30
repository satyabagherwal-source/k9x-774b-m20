# Candidate Directive: [CD-0TIC] Mixture-of-Experts Router Precision Floor Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-flint-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T09:11:10.497Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-flint-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-flint-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T09:11:10.497Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-flint-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing or casting weights in Sparse Mixture-of-Experts (SMoE) architectures, the gating/routing projection weights (`gate_inp` or `router.weight`) MUST NEVER be quantized below 8-bit precision (Q8_0 or FP16/BF16). Only expert FFN tensors (up/down/gate) MAY undergo sub-8-bit non-linear quantization.

**WHY**:
In SMoE models (such as Flint's 39.8B/2.5B architecture), routing decisions use top-$k$ softmax normalization over linear projections. Quantization noise (such as high Kullback-Leibler Divergence introduced by 3-bit or 4-bit quantization) on router logits alters the relative rankings of expert scores. This causes the token to be assigned to the wrong expert entirely, leading to catastrophic degradation in agentic code generation and formal syntax generation, even if the expert weights themselves are minimally quantized.

**WHEN TO APPLY**:
Apply during any post-training quantization (PTQ), GGUF conversion, AWQ, or FP8/NVFP4 matrix preparation of MoE architectures across PyTorch, Hugging Face `transformers`, `llama.cpp`, and custom CUDA kernels.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import re
from typing import Dict, Any

def assign_gguf_moe_quant_types(
    tensor_name: str, 
    tensor_shape: tuple, 
    target_quant_level: str = "Q4_K_M"
) -> str:
    """
    Enforces architectural router precision floor:
    - Routers/Gates: FP16 or Q8_0 (non-negotiable invariant)
    - Attention Layers (k, q, v, o): Q5_K / Q6_K
    - Experts (ffn_up, ffn_down, ffn_gate): target_quant_level
    """
    # Pattern identifying gating/routing tensors across LLM MoE implementations
    ROUTER_PATTERN = re.compile(r"(ffn_gate_inp|block_sparse_moe\.gate|router\.weight|moe\.gate)")
    ATTENTION_PATTERN = re.compile(r"(self_attn|attention\.(wq|wk|wv|wo))")
    
    if ROUTER_PATTERN.search(tensor_name):
        # Router must maintain mathematical routing fidelity
        return "Q8_0"
    
    if ATTENTION_PATTERN.search(tensor_name):
        # Preserve multi-query/grouped-query attention fidelity for long-context SWE-bench codebases
        return "Q5_K"
        
    # Expert feed-forward blocks take the aggressive compression
    return target_quant_level

# Invariant Verification Assertion
def validate_quantization_manifest(manifest: Dict[str, str]) -> None:
    for name, quant_type in manifest.items():
        if ("gate_inp" in name or "router.weight" in name) and quant_type not in ("FP16", "BF16", "Q8_0"):
            raise ValueError(
                f"FATAL MOE INVARIANT VIOLATION: Router tensor {name} "
                f"quantized to unsafe type {quant_type}. Minimum required: Q8_0."
            )
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T09:11:10.690Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798621870690",
    "title": "Mixture-of-Experts Router Precision Floor Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-flint-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "15a6b1ceeba4512e8959af4edaa8c5276e057693c8b591ce42c3fd4b7582da1b"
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
        "Harvested/verified timestamp recorded: 2026-12-30T09:11:10.690Z"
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
  "auth_token": "98a53596b75bbf3f93602d7e764c8c972ab386d277033bf95d0e04c66155478b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

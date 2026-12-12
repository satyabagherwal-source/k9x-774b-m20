# Candidate Directive: [CD-T08P] Hybrid MoE Selective Quantization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T12:18:58.891Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T12:18:58.891Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing high-capacity Mixture-of-Experts (MoE) architectures with dynamic top-k routing ($N_{\text{experts}} \ge 64$, $k \le 8$) to sub-8-bit floating-point representations (such as NVFP4 or FP4 E2M1), the routing gate projections, attention layers, layer normalizations, and output classification heads MUST remain in 16-bit precision (`bfloat16` or `float16`). Under no circumstances may router weight tensors or normalization scales be quantized below 16 bits.

**WHY**:
Top-k expert routing relies on delicate softmax distributions over high-dimensional expert spaces. Quantizing router projections to 4-bit formats introduces truncation errors that collapse the routing entropy, causing token starvation across 90%+ of experts and saturating a tiny subset of experts. Furthermore, 4-bit layer norms cause severe activation variance explosion, leading to infinite `NaN` propagation through residual connections.

**WHEN TO APPLY**:
Apply to any quantization pipeline (e.g., AutoFP8, ModelOpt, TensorRT-LLM, vLLM, BitsAndBytes) targeting MoE models where the ratio of active parameters to total parameters is low ($< 15\%$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any, List
import torch
import torch.nn as nn

class MoESelectiveQuantizer:
    """
    Enforces selective NVFP4/FP4 quantization rules across an MoE transformer.
    Ensures routers, norms, attention, and decision heads remain untouched.
    """
    EXCLUDED_MODULE_SUBSTRINGS: List[str] = [
        "router",
        "gate_network",
        "input_layernorm",
        "post_attention_layernorm",
        "pre_feedforward_layernorm",
        "post_feedforward_layernorm",
        "self_attn",
        "score_head",
        "lm_head",
        "embed_tokens"
    ]

    @classmethod
    def should_quantize_module(cls, module_name: str, module: nn.Module) -> bool:
        # Rule Invariant: Only expert MLPs (gate_proj, up_proj, down_proj) may be 4-bit
        if not isinstance(module, nn.Linear):
            return False
            
        for exclusion in cls.EXCLUDED_MODULE_SUBSTRINGS:
            if exclusion in module_name:
                return False
                
        # Must be explicitly within an expert block
        if "experts" in module_name or "block_sparse_moe" in module_name:
            return True
            
        return False

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T12:18:59.061Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797077939061",
    "title": "Hybrid MoE Selective Quantization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea0380da42d37207e88b5860a48da45aa9a868129bbeca51b35b47e63ec2cb09"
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
        "Harvested/verified timestamp recorded: 2026-12-12T12:18:59.062Z"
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
  "auth_token": "6983a4bb23ecd7fc0e4f0893b6ab7b27c17ebae7b72706db012a56e20c3ca93f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

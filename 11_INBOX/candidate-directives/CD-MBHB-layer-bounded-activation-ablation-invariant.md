# Candidate Directive: [CD-MBHB] Layer-Bounded Activation Ablation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T09:40:27.023Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T09:40:27.023Z`  
> **Learning ID**: `LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When performing weight-space feature ablation (such as refusal or bias orthogonalization) on multi-layer transformer architectures, the ablation transformation MUST be constrained to intermediate representations ($0.35 \cdot N_{\text{layers}} \le L \le 0.85 \cdot N_{\text{layers}}$) and MUST NOT mutate initial token embedding projections ($L < 0.25 \cdot N_{\text{layers}}$) or terminal output normalization/head projections ($L > 0.90 \cdot N_{\text{layers}}$).

**WHY**:
Early layers encode low-level lexical, syntactic, and sensory (multimodal projector) tokens; modifying early layers destabilizes feature grounding and causes perplexity divergence. Final layers compute logit distributions over vocabulary tokens; orthogonal projection near logits leads to degenerative token repetition and loss of syntax control. Ablating intermediate layers isolates semantic intent decisions without destroying structural linguistics.

**WHEN TO APPLY**:
Applies to representation steering, refusal removal, zero-shot task pruning, and watermark neutralization on any Transformer decoder architecture (PyTorch, SafeTensors, or GGUF).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Dict, List, Set

def apply_selective_ablation(
    model_weights: Dict[str, torch.Tensor],
    refusal_vector: torch.Tensor,
    total_layers: int = 64,
    start_layer: int = 22,
    end_layer: int = 52,
    target_tensor_names: Set[str] = {"down_proj.weight", "o_proj.weight"}
) -> Dict[str, torch.Tensor]:
    """
    Applies orthogonal projection strictly within [start_layer, end_layer].
    Ensures early perceptual and terminal projection layers remain strictly unmodified.
    """
    assert 0 <= start_layer < end_layer <= total_layers, "Invalid layer boundaries"
    assert refusal_vector.ndim == 1, "Refusal vector must be 1D normalized direction"
    
    # Normalize steering vector to unit length
    norm_factor = torch.norm(refusal_vector, p=2)
    assert norm_factor > 1e-8, "Degenerate zero-magnitude refusal vector"
    v = refusal_vector / norm_factor
    
    modified_tensors: Dict[str, torch.Tensor] = {}
    
    for layer_idx in range(total_layers):
        if not (start_layer <= layer_idx <= end_layer):
            continue  # Absolute invariant: skip out-of-boundary layers
            
        for tensor_suffix in target_tensor_names:
            key = f"model.layers.{layer_idx}.mlp.{tensor_suffix}"
            if key not in model_weights:
                key = f"model.layers.{layer_idx}.self_attn.{tensor_suffix}"
            if key not in model_weights:
                continue
                
            w = model_weights[key].to(torch.float32)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T09:40:27.163Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796377227163",
    "title": "Layer-Bounded Activation Ablation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fd5be94e53187db7b280a6bfec52555eeee5175af3aa84f84b833ce441d61c82"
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
        "Harvested/verified timestamp recorded: 2026-12-04T09:40:27.164Z"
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
  "auth_token": "fa8e56d518ddccd595726c189549154882bddacf8e6fb764701032461434d130"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

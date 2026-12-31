# Candidate Directive: [CD-Z1NQ] [Bounded Residual Stream Directional Orthogonalization Rule]

<!-- PROVENANCE_START
{
  "source_repository": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T11:45:25.858Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T11:45:25.858Z`  
> **Learning ID**: `LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When computing or modifying directional refusal or feature representations within deep transformer architectures, weight transformations MUST be bounded exclusively to the intermediate functional layers ($L_{\text{start}} = \lfloor 0.35 \times L_{\text{total}} \rfloor$ to $L_{\text{end}} = \lfloor 0.85 \times L_{\text{total}} \rfloor$). Transformations MUST NOT mutate token embedding projections (`embed_tokens`), multimodal adapter projections (`mmproj` / `cross_attn`), or final normalization and language modeling heads (`norm`, `lm_head`).

**WHY**:
Mutating early layers (< 0.35 depth) destroys low-level token syntactic embeddings and disrupts the spatial-channel alignment established by multimodal projection matrices, resulting in catastrophic visual token degradation. Mutating terminal layers (> 0.85 depth) destabilizes output distribution entropy, producing repetitive generation loops, token stuttering, or NaN values during logit softmax computation.

**WHEN TO APPLY**:
Apply in any representation engineering, steering vector modification, safety abliteration, or adapter-free model merging across LLMs and Vision-Language Models (VLMs) (e.g., Llama, Qwen, Mistral families).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Dict, List, Set

def orthogonalize_matrix_weights(
    weights: torch.Tensor,
    refusal_vector: torch.Tensor
) -> torch.Tensor:
    """
    Project out the refusal direction from a weight tensor using Gram-Schmidt orthogonalization.
    Invariant: refusal_vector must be normalized and detached.
    """
    assert refusal_vector.dim() == 1, "Refusal vector must be 1D"
    v = refusal_vector / torch.norm(refusal_vector, p=2)
    v = v.to(dtype=weights.dtype, device=weights.device)
    
    # weights shape: [out_features, in_features]
    # For down_proj / attn_output: input residual stream is dimension 1
    if weights.shape[1] == v.shape[0]:
        projection = torch.matmul(weights, torch.outer(v, v))
        return weights - projection
    # For gate_proj / up_proj / qk_proj: output matches residual stream
    elif weights.shape[0] == v.shape[0]:
        projection = torch.matmul(torch.outer(v, v), weights)
        return weights - projection
    else:
        raise ValueError(f"Dimension mismatch: weights {weights.shape} vs vector {v.shape}")

def ablate_model_layers_safe(
    model: torch.nn.Module,
    refusal_dirs: Dict[int, torch.Tensor],
    total_layers: int,
    start_ratio: float = 0.35,
    end_ratio: float = 0.85
) -> Set[str]:
    """
    Enforces layer boundaries and explicitly guards against modifying embedding,
    multimodal, and logit normalization heads.
    """

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T11:45:26.050Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798717526050",
    "title": "[Bounded Residual Stream Directional Orthogonalization Rule]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2acbd19b95dae1aa3e854e495514bc8513dce44f4ec36b8f90807e633941d4f8"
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
        "Harvested/verified timestamp recorded: 2026-12-31T11:45:26.050Z"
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
  "auth_token": "0c0a53f1446e5b84a0bfe208dd875b5ee6ae6e5e91ad4293b4905ea8781a1114"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

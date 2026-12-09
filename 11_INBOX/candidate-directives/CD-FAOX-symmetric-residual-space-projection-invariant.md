# Candidate Directive: [CD-FAOX] Symmetric Residual Space Projection Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:57:20.301Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:57:20.301Z`  
> **Learning ID**: `LEARN-EVO-hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When orthogonalizing or abliterating directional features from autoregressive transformer weights ($W \in \mathbb{R}^{d_{out} \times d_{in}}$), the transformation MUST ONLY project out the activation directional vector $\mathbf{v} \in \mathbb{R}^{d_{in}}$ along the input activation dimension:
$$W_{projected} = W \left(I - \frac{\mathbf{v}\mathbf{v}^T}{\|\mathbf{v}\|_2^2}\right)$$
The transformation MUST NOT modify output projections across cross-layer residual accumulators, and MUST NOT be applied to layer normalization scales or non-linear gating tensors ($W_{gate}$).

**WHY**:
Applying orthogonal projections along the output dimension ($d_{out}$) or onto tied token embeddings collapses the rank of the linear projection, permanently attenuating the output variance. When downstream layers receive activations with suppressed norm, the subsequent RMSNorm layers amplify floating-point noise, causing severe token degradation, perplexity explosion ($PPL > 10^4$), and repetitive degenerative token emission (`! ! ! !`).

**WHEN TO APPLY**:
Apply in any representation engineering, model abliteration, or concept unlearning pipeline operating on transformer feed-forward output matrices ($W_{down}$) or self-attention projection matrices ($W_o$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def orthogonalize_weight_tensor(
    weight: torch.Tensor, 
    direction_vector: torch.Tensor, 
    eps: float = 1e-12
) -> torch.Tensor:
    """
    Orthogonalizes weight matrix W against a target activation direction v.
    Ensures input subspace projection: W_new = W - (W @ v_hat) @ v_hat.T
    
    Invariant: Weight shape is [d_out, d_in], direction shape is [d_in].
    """
    assert weight.ndim == 2, f"Weight must be 2D matrix, got shape {weight.shape}"
    assert direction_vector.ndim == 1, f"Direction must be 1D vector, got shape {direction_vector.shape}"
    assert weight.shape[1] == direction_vector.shape[0], (
        f"Dimension mismatch: weight input dim {weight.shape[1]} != direction dim {direction_vector.shape[0]}"
    )
    
    # Compute normalized vector using FP64 to prevent cancellation errors
    v = direction_vector.to(torch.float64)
    v_norm_sq = torch.dot(v, v)
    assert v_norm_sq > eps, "Direction vector has near-zero energy; cannot project"
    v_hat = v / torch.sqrt(v_norm_sq)
    
    # Project in double precision to preserve low-magnitude singular values
    w_fp64 = weight.to(torch.float64)
    # projection = (W @ v_hat) outer v_hat
    w_proj = torch.matmul(w_fp64, v_hat) # [d_out]
    w_sub = torch.outer(w_proj, v_hat)   # [d_out, d_in]
    
    w_orthogonal = w_fp64 - w_sub
    return w_orthogonal.to(weight.dtype)
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:57:20.479Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796810240479",
    "title": "Symmetric Residual Space Projection Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6fa77b9664b82ee142267cf5249acea8cfb8b6bdc9f7274d64ea094121ce77ad"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:57:20.479Z"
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
  "auth_token": "30484abb0127fa329a424428db867e4e30eefaf86e85587cdba2f32f9d2e35c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

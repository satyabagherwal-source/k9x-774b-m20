# Candidate Directive: [CD-JO8R] Residual Stream Directional Orthogonalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-qwen-image-2.1-turbo-uncensored-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:23:05.418Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-qwen-image-2.1-turbo-uncensored-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-qwen-image-2.1-turbo-uncensored-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:23:05.418Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-qwen-image-2.1-turbo-uncensored-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When abliterating or pruning a latent behavioral direction $\mathbf{v}$ from a transformer model, the modification MUST be applied as an orthogonal projection $W' = W - \mathbf{\hat{v}}\mathbf{\hat{v}}^T W$ strictly to the output projections ($W_{\text{out}}$, $W_{\text{down}}$) of the specific layers where the activation separation metric (AUROC or Fisher discriminant ratio) exceeds a defined statistical threshold ($\ge 0.95$). It MUST NOT be applied globally across all layers, and unit norm $\|\mathbf{\hat{v}}\|_2 = 1.0 \pm 1e-6$ MUST be validated prior to projection.

**WHY**:
Applying unconstrained rank-1 updates or global projection across early perceptual layers damages the fundamental token embedding and syntax parsing space, causing catastrophic perplexity degradation, corrupted attention norms, and loss of benchmark performance (e.g., MMLU degradation). Restricting projections to late-stage intermediate residual writes isolates the semantic refusal circuit without destabilizing upstream contextual representations.

**WHEN TO APPLY**:
Apply when modifying model alignment, uncensoring open-weight vision/text models, eliminating refusal vectors for local pipeline runtimes (`stable-diffusion.cpp`, `llama.cpp`), or stripping guardrail artifacts from encoder backbones without retraining.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def orthogonalize_weight_matrix(
    weight: torch.Tensor, 
    refusal_dir: torch.Tensor, 
    tolerance: float = 1e-6
) -> torch.Tensor:
    """
    Applies rank-1 projection out of the weight tensor: W' = (I - v v^T) W.
    Handles both 2D Linear layers (d_out, d_in) and quantized scale buffers.
    """
    assert refusal_dir.ndim == 1, f"Direction must be 1D, got {refusal_dir.ndim}"
    assert weight.ndim == 2, f"Weight must be 2D, got {weight.ndim}"
    assert weight.shape[0] == refusal_dir.shape[0], (
        f"Dimension mismatch: weight rows {weight.shape[0]} != vector {refusal_dir.shape[0]}"
    )
    
    # 1. Normalize refusal direction with zero-division safeguard
    norm = torch.linalg.vector_norm(refusal_dir, ord=2)
    assert norm > tolerance, f"Refusal direction norm is near zero: {norm}"
    v = refusal_dir / norm
    
    # 2. Compute projection: v v^T W = v (v^T W)
    # v^T W is (1, d_out) @ (d_out, d_in) -> (1, d_in)
    v_col = v.unsqueeze(1) # (d_out, 1)
    vt_w = torch.matmul(v.unsqueeze(0), weight.to(dtype=torch.float32)) # (1, d_in)
    projection = torch.matmul(v_col, vt_w) # (d_out, d_in)
    
    # 3. Orthogonalize in FP32 to prevent numerical precision drift
    orig_dtype = weight.dtype
    weight_projected = weight.to(dtype=torch.float32) - projection
    
    # 4. Invariant Assertion: Projection of weight_projected along v must be ~0
    residual_check = torch.matmul(v.unsqueeze(0), weight_projected)
    max_drift = torch.max(torch.abs(residual_check)).item()
    assert max_drift < 1e-4, f"Orthogonality check failed! Max residual drift: {max_drift}"
    
    return weight_projected.to(dtype=orig_dtype)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:23:05.594Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797243785594",
    "title": "Residual Stream Directional Orthogonalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-qwen-image-2.1-turbo-uncensored-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c1c3bfd5728c678d9ad3814502b0dff5e4c54293c9a322bb3d8b894927a289ff"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:23:05.594Z"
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
  "auth_token": "61ee9fd9b05d64c36010e5105663f2f88942447cf46d5dc2b4a64935e6f5df6f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-4Z5R] Numerical Invariant Preservation During Refusal Orthogonalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-orcarouter-deepseek-v4.1-flash-1017-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T11:38:59.056Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-orcarouter-deepseek-v4.1-flash-1017-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-orcarouter-deepseek-v4.1-flash-1017-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T11:38:59.056Z`  
> **Learning ID**: `LEARN-EVO-hf-orcarouter-deepseek-v4.1-flash-1017-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When orthogonalizing neural network weight matrices ($W \in \mathbb{R}^{d_\text{out} \times d_\text{in}}$) to eliminate refusal directions, the transformation MUST normalize the projection vector $\vec{v}$ to unit norm ($||\vec{v}||_2 = 1.0$), MUST preserve spectral scale via dynamic Frobenius-norm rescaling, and MUST NOT zero out activation channels without verifying cross-entropy divergence on a validation corpus.

**WHY**: Subtracting an unnormalized or over-scaled directional vector alters the singular value spectrum of projection matrices. If the Frobenius norm $\|W'\|_F$ drops significantly below $\|W\|_F$, downstream activations collapse into degenerative attractors (producing repetitive null-tokens, punctuation loops, or catastrophic degradation of general reasoning capability).

**WHEN TO APPLY**: Model alignment ablation, linear representation steering, task arithmetic, model merging, and activation patching scripts.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def orthogonalize_matrix_weight(
    weight: torch.Tensor, 
    refusal_vector: torch.Tensor, 
    preserve_norm: bool = True
) -> torch.Tensor:
    """
    Surgically removes the projection of refusal_vector from weight matrix.
    weight shape: (out_features, in_features)
    refusal_vector shape: (in_features,) or (out_features,)
    """
    assert weight.ndim == 2, f"Weight must be 2D, got shape {weight.shape}"
    assert refusal_vector.ndim == 1, f"Vector must be 1D, got shape {refusal_vector.shape}"
    
    in_features = weight.shape[1]
    out_features = weight.shape[0]

    # Device & dtype synchronization
    refusal_vector = refusal_vector.to(device=weight.device, dtype=torch.float32)
    original_dtype = weight.dtype
    w_fp32 = weight.to(torch.float32)
    
    # 1. Enforce strict unit norm invariant
    v_norm = torch.norm(refusal_vector, p=2)
    if v_norm < 1e-8:
        raise ValueError("Degenerate refusal vector: L2 norm is zero.")
    v_unit = refusal_vector / v_norm

    original_frobenius = torch.linalg.norm(w_fp32, ord="fro")

    # 2. Orthogonalize based on input vs output projection dimension
    if refusal_vector.shape[0] == in_features:
        # Removing input sensitivity: W_new = W - W * (v * v^T)
        # Efficient computation: (W @ v) outer v
        projection = torch.outer(torch.matmul(w_fp32, v_unit), v_unit)
        w_ablated = w_fp32 - projection
    elif refusal_vector.shape[0] == out_features:
        # Removing output direction: W_new = W - (v * v^T) * W
        projection = torch.outer(v_unit, torch.matmul(v_unit, w_fp32))
        w_ablated = w_fp32 - projection

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T11:38:59.199Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797421139199",
    "title": "Numerical Invariant Preservation During Refusal Orthogonalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-orcarouter-deepseek-v4.1-flash-1017-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7cf7ecb09cb222965ebb2b93feb030358ba24cb848030ec2d7963429c5b66426"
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
        "Harvested/verified timestamp recorded: 2026-12-16T11:38:59.199Z"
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
  "auth_token": "427a9d8ba6b5c61a239ebb3237329487e268c55c99f4acd735eae23d17dd0b7f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

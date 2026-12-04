# Candidate Directive: [CD-A6UW] Directional Abliteration Orthogonality & Residual Preservation

<!-- PROVENANCE_START
{
  "source_repository": "hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:50:59.233Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:50:59.233Z`  
> **Learning ID**: `LEARN-EVO-hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When performing refusal direction abliteration (activation steering removal) on Transformer models, the modification to the projection matrices MUST be calculated strictly against the residual refusal direction $v$ normalized to unit length ($||v|| = 1$), and the projection MUST satisfy the invariant:
$$W' \cdot v \approx 0$$
The modification MUST NOT exceed an empirical Frobenius norm delta bound:
$$\frac{||W' - W||_F}{||W||_F} \le \tau \quad (\tau \le 0.08)$$

**WHY**:
Over-projecting or applying scalar ablation across the entire weight matrix without clipping the Frobenius delta disrupts general semantic tokens and causal knowledge retrieval. This manifests as model catastrophic forgetting, incoherent token hallucinations, and degraded perplexity.

**WHEN TO APPLY**:
Applies during post-training safety realignment, weight abliteration, or custom persona steering in linear layer projections (`q_proj`, `k_proj`, `v_proj`, `o_proj`, `gate_proj`, `up_proj`, `down_proj`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# abliterate_safeguard.py
import torch
from torch import Tensor

def project_out_direction(
    weight: Tensor,
    direction: Tensor,
    max_frobenius_ratio: float = 0.08
) -> Tensor:
    """
    Orthogonally projects a direction vector out of a linear weight matrix
    with strict preservation of the original matrix norm.
    """
    assert weight.ndim == 2, f"Weight must be a 2D matrix, got shape {weight.shape}"
    assert direction.ndim == 1, f"Direction must be a 1D vector, got shape {direction.shape}"
    assert weight.shape[0] == direction.shape[0] or weight.shape[1] == direction.shape[0], (
        f"Dimension mismatch between weight {weight.shape} and direction {direction.shape}"
    )

    # Normalize directional vector
    unit_v = direction / torch.norm(direction, p=2)
    
    # Target projection (assuming weight is out_features x in_features)
    if weight.shape[1] == unit_v.shape[0]:
        # Input-side projection
        v_col = unit_v.unsqueeze(1) # (in_features, 1)
        projection = weight @ (v_col @ v_col.T)
    else:
        # Output-side projection
        v_row = unit_v.unsqueeze(1) # (out_features, 1)
        projection = (v_row @ v_row.T) @ weight

    w_prime = weight - projection

    # Compute Frobenius Delta Guard

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:50:59.384Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796385059384",
    "title": "Directional Abliteration Orthogonality & Residual Preservation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a76861f7fa466ed6944fa3ad8c919caab04b8d7c632e5091c6de672666681257"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:50:59.384Z"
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
  "auth_token": "ad68cf45a231a46c5fa66bc87c0f5687a4ed21e4441d6bda9273add8e67deedd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

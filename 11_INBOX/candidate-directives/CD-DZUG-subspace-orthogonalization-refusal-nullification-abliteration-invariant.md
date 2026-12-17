# Candidate Directive: [CD-DZUG] Subspace Orthogonalization Refusal Nullification (Abliteration) Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T10:09:41.377Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T10:09:41.377Z`  
> **Learning ID**: `LEARN-EVO-hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When stripping safety refusal behaviors via activation steering or weight abliteration on dense transformer manifolds, the transformation **MUST** compute the mean refusal directional vector $\vec{v}_{\text{refusal}}$ across residual stream activations and project the weight matrices $W$ strictly onto the orthogonal complement of $\vec{v}_{\text{refusal}}$, bounded by a singular value spectral distortion threshold:
$$\frac{\|W_{\text{ablated}} - W_{\text{base}}\|_F}{\|W_{\text{base}}\|_F} < \epsilon \quad (\epsilon \le 0.015)$$
The pipeline **MUST NOT** zero out entire attention heads or MLP output neurons to achieve refusal suppression.

**WHY**:
Zeroing out activation units or applying unbounded gradient reversal permanently degrades general reasoning, code generation, and multi-turn instruction-following performance. Orthogonal projection nullifies the single directional component that triggers safety refusal decoders in late transformer layers while preserving the remaining $D-1$ dimensional manifold essential for syntactic coherence and domain reasoning.

**WHEN TO APPLY**:
Uncensored alignment tuning, compliance mitigation pipelines, and red-teaming model production where refusal rates must reach zero without degrading general benchmark capabilities.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def ablate_refusal_direction_(
    weight_matrix: torch.Tensor,
    refusal_vector: torch.Tensor,
    max_distortion: float = 0.015
) -> torch.Tensor:
    """
    In-place projection of transformer weight tensor W onto the orthogonal 
    complement of the normalized refusal vector v:
    W' = W - (W . v_norm) (x) v_norm^T
    """
    assert weight_matrix.ndim == 2, "Weight matrix must be 2D (out_features, in_features)"
    assert refusal_vector.ndim == 1, "Refusal vector must be 1D (in_features,)"
    
    # 1. Normalize refusal direction vector to unit norm
    v_norm = refusal_vector / torch.norm(refusal_vector, p=2)
    
    # 2. Compute original Frobenius norm for drift budgeting
    orig_norm = torch.norm(weight_matrix, p="fro")
    
    # 3. Calculate directional projection: (W @ v_norm) is [out_features]
    proj = torch.matmul(weight_matrix, v_norm)
    
    # 4. Compute rank-1 update tensor: proj (outer product) v_norm
    update = torch.outer(proj, v_norm)
    
    # 5. Apply orthogonal ablation
    ablated_weight = weight_matrix - update
    
    # 6. Verify distortion budget invariant
    distortion = torch.norm(ablated_weight - weight_matrix, p="fro") / orig_norm
    assert distortion <= max_distortion, (
        f"Spectral distortion {distortion:.4f} exceeds safety threshold {max_distortion}!"
    )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:09:41.559Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502181559",
    "title": "Subspace Orthogonalization Refusal Nullification (Abliteration) Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a7ae4275c2f49d2874613e5260be3f960cfd41d6b9414a23c4a13f9f8c0d41c5"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:09:41.559Z"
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
  "auth_token": "ccc88b5cd0ae46921cf274cbe44fdab652be04afaf92d65cbaa61035db2d88e2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

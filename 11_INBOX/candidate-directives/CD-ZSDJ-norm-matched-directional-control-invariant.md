# Candidate Directive: [CD-ZSDJ] Norm-Matched Directional Control Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-conceptcountry-qwen-concept-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:34:39.648Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-conceptcountry-qwen-concept-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-conceptcountry-qwen-concept-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:34:39.648Z`  
> **Learning ID**: `LEARN-EVO-hf-conceptcountry-qwen-concept-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any weight-space modification (activation edit, LoRA merge, pruning, or zero-gradient weight compilation) intended to steer reasoning or benchmark accuracy MUST be evaluated alongside a **Norm-Matched Random Edit Control**. The control edit MUST apply an identical layer distribution and matrix-wise Frobenius norm ($\|\Delta W_{control}\|_F = \|\Delta W_{concept}\|_F$) along a randomly sampled orthogonal direction. The hypothesis of causal directionality MUST be rejected if the control edit achieves statistically significant divergence from the baseline ($p < 0.05$).

**WHY**:
Model performance changes following weight edits can be artifacts of magnitude perturbation (regularization, breaking symmetry, or shifting layer scale balances) rather than true concept steering. Without a norm-matched random baseline, performance jumps can be falsely attributed to the specific concept vector when the same gain could be unlocked by stochastic noise.

**WHEN TO APPLY**:
All direct parameter editing, activation steering compilation, low-rank concept adaptation, and neural surgical procedures on transformer weights.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
"""
Invariant enforcement: Compute exact Frobenius norm matching for weight updates
and generate strict orthogonal control delta matrices.
"""
import torch

@torch.no_grad()
def compile_concept_and_control_deltas(
    target_weights: torch.Tensor,
    concept_direction: torch.Tensor,
    scale_factor: float
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Args:
        target_weights: Target weight tensor W_l of shape [D_out, D_in]
        concept_direction: Unit direction matrix V of shape [D_out, D_in]
        scale_factor: Edit scaling constant alpha
    Returns:
        delta_concept: Validated directional concept delta
        delta_control: Norm-matched random orthogonal delta
    """
    assert target_weights.shape == concept_direction.shape, "Shape mismatch between target and direction"
    
    # 1. Compute concept delta
    delta_concept = scale_factor * concept_direction
    target_frob_norm = torch.linalg.norm(delta_concept, ord="fro")
    
    # 2. Generate random perturbation matrix
    random_matrix = torch.randn_like(target_weights, dtype=torch.float32)
    
    # 3. Project random matrix to be orthogonal to concept direction: <R, V> = 0
    inner_prod = torch.sum(random_matrix * concept_direction)
    dir_norm_sq = torch.sum(concept_direction * concept_direction)
    orthogonal_random = random_matrix - (inner_prod / (dir_norm_sq + 1e-12)) * concept_direction
    
    # 4. Scale orthogonal matrix to precisely match target Frobenius norm
    rand_frob_norm = torch.linalg.norm(orthogonal_random, ord="fro")
    assert rand_frob_norm > 1e-12, "Degenerate random orthogonal matrix"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:34:39.847Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496479847",
    "title": "Norm-Matched Directional Control Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-conceptcountry-qwen-concept-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "873d2d96114527f99d7e4a93644e411401137aac60f37d344a30b59bfc4f8e7c"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:34:39.847Z"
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
  "auth_token": "b2f3dcdbc361caa0fe526f0d415da1dd7738b66893fed96dab3319133edcc19b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

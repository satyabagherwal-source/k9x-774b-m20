# Candidate Directive: [CD-W6P9] Multi-Directional CoT-Shielded Subspace Orthogonalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-obliteratus-qwen4-35b-a3b-obliterated-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T10:39:30.064Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-obliteratus-qwen4-35b-a3b-obliterated-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-obliteratus-qwen4-35b-a3b-obliterated-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T10:39:30.064Z`  
> **Learning ID**: `LEARN-EVO-hf-obliteratus-qwen4-35b-a3b-obliterated-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before eliminating behavioral feature directions (e.g., refusal subspaces) from intermediate model weights, the steering operator MUST project the candidate direction onto the orthogonal complement of the activation subspace spanned by Reasoning/Chain-of-Thought (CoT) components:
$$\hat{v}_{\text{refusal}} = \left(I - \sum_{k=1}^K u_k u_k^T\right) v_{\text{refusal}}$$
where $\{u_1, \ldots, u_K\}$ are the top-$K$ principal components extracted from verified reasoning and STEM problem-solving trajectories.

**WHY**:
Refusal features and analytical problem-solving features share high cosine similarity in deep residual layers (e.g., mathematical bounding, problem constraint checking, and moral refusal share semantic classification manifolds). Erasing an un-orthogonalized refusal vector inadvertently degrades reasoning tokens (`<think>`, logical deduction steps), triggering catastrophic drops in STEM benchmarks (e.g., dropping GPQA and HumanEval precision).

**WHEN TO APPLY**:
Apply when conducting representation surgery, directional weight steering, or concept erasing in Large Language Models with internal reasoning traces (e.g., DeepSeek-R1, Qwen-2.5/Qwen-4 thinking models).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def orthogonalize_against_reasoning_basis(
    refusal_vector: torch.Tensor,
    reasoning_activations: torch.Tensor,
    top_k_components: int = 24
) -> torch.Tensor:
    """
    Shields reasoning manifolds by projecting the refusal vector onto the null-space
    of the top-K principal components of Chain-of-Thought (CoT) activations.
    
    Args:
        refusal_vector: [D] Candidate direction vector.
        reasoning_activations: [N, D] Activation matrix from valid STEM/AIME thinking traces.
        top_k_components: Number of dominant reasoning eigenvectors to preserve.
        
    Returns:
        shielded_vector: [D] Purified refusal direction guaranteed orthogonal to reasoning.
    """
    assert refusal_vector.dim() == 1
    assert reasoning_activations.dim() == 2
    assert refusal_vector.size(0) == reasoning_activations.size(1)
    
    # 1. Center activations and compute SVD to extract dominant reasoning basis
    mean_centered = reasoning_activations - reasoning_activations.mean(dim=0, keepdim=True)
    # Using low-rank SVD for numerical stability in high dimensions
    _, _, Vh = torch.linalg.svd(mean_centered, full_matrices=False)
    reasoning_basis = Vh[:top_k_components, :] # Shape: [K, D]
    
    # 2. Construct projector matrix P_cot = sum(u_k * u_k^T)
    # Project candidate vector onto reasoning subspace: v_parallel = (v @ U^T) @ U
    cot_projection = (refusal_vector @ reasoning_basis.T) @ reasoning_basis
    
    # 3. Compute orthogonal complement
    purified_refusal = refusal_vector - cot_projection
    norm = torch.linalg.norm(purified_refusal)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T10:39:30.284Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797590370284",
    "title": "Multi-Directional CoT-Shielded Subspace Orthogonalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-obliteratus-qwen4-35b-a3b-obliterated-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "93b5e6a094f4ae7a118897004e75dceecd4a5322bc8b496c87104c89f8fb90f9"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-18T10:39:30.284Z"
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
  "auth_token": "d39c8c2fe4329e0e007c9c49948d3184d0165f31b8c4800ede7881e0fbf8309c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

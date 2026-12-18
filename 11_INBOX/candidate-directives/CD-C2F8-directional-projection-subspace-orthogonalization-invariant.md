# Candidate Directive: [CD-C2F8] Directional Projection Subspace Orthogonalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:31:52.943Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:31:52.943Z`  
> **Learning ID**: `LEARN-EVO-hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When abliterating or pruning behavioral features (such as safety refusals or specific style attributes) via hidden-state activation subtraction, the projection operation MUST be executed across the output weights of intermediate projection matrices ($W_{\text{gate}}, W_{\text{down}}$ or $W_{\text{out}}$) using a unit-normalized direction vector, AND the modified weight matrix MUST NOT deviate from the Frobenius norm of the original matrix by more than an empirical threshold ($\epsilon = \frac{\|W' - W\|_F}{\|W\|_F} \le 0.05$).

**WHY**:
Naive modification of weight matrices using unnormalized activation difference vectors introduces scale distortion into the residual stream. This corrupts layer normalization invariants ($\text{RMSNorm}(x)$), triggers catastrophic numerical saturation in downstream attention softmax calculations ($\text{Softmax}(QK^T / \sqrt{d_k})$), and produces repetitive or nonsensical generation loops.

**WHEN TO APPLY**:
Apply during model ablation, refusal bypass, fine-tuning-free debiasing, or linear representation editing across LLM transformer architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def abliterate_layer_weights(
    weight_matrix: torch.Tensor, 
    refusal_vector: torch.Tensor, 
    max_norm_delta: float = 0.05
) -> torch.Tensor:
    """
    Applies orthogonal projection to eliminate refusal vector components from weights.
    
    Invariant 1: refusal_vector must be 1D unit tensor.
    Invariant 2: weight_matrix norm deviation must not exceed max_norm_delta.
    """
    assert refusal_vector.dim() == 1, "Refusal vector must be rank 1"
    assert weight_matrix.shape[0] == refusal_vector.shape[0] or weight_matrix.shape[1] == refusal_vector.shape[0], \
        "Dimension mismatch between weight matrix and projection vector"
    
    # Normalize the ablation direction to unit length
    unit_v = refusal_vector / torch.norm(refusal_vector, p=2)
    original_norm = torch.norm(weight_matrix, p="fro")
    
    with torch.no_grad():
        if weight_matrix.shape[0] == unit_v.shape[0]:
            # Weight is [hidden_dim, intermediate_dim]
            # Projection: W_new = W - (v * (v^T * W))
            projection = torch.outer(unit_v, torch.matmul(unit_v, weight_matrix))
        else:
            # Weight is [intermediate_dim, hidden_dim]
            # Projection: W_new = W - ((W * v) * v^T)
            projection = torch.outer(torch.matmul(weight_matrix, unit_v), unit_v)
            
        modified_weight = weight_matrix - projection
        
        # Verify Frobenius norm preservation constraint
        new_norm = torch.norm(modified_weight, p="fro")
        delta = torch.abs(new_norm - original_norm) / original_norm
        if delta > max_norm_delta:
            raise ValueError(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:53.156Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582713156",
    "title": "Directional Projection Subspace Orthogonalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f251b4fc395e641f4bcaa173affc40d0e162c1f81beb238a7cd07ac8a4d05c60"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:53.156Z"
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
  "auth_token": "be713cc6a5f5977b1ce9379f446984554501a953cb9b1ee1f1553ee85ecd0402"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

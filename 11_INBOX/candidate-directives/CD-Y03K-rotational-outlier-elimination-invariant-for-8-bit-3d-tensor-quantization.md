# Candidate Directive: [CD-Y03K] Rotational Outlier Elimination Invariant for 8-Bit 3D Tensor Quantization

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-direct3d-v3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T09:27:59.505Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-direct3d-v3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-direct3d-v3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T09:27:59.505Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-direct3d-v3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing 3D geometry diffusion decoders to 8-bit integers (`int8`), the serialization pipeline MUST apply orthogonal randomized Hadamard/rotation transformations (`convrot`) to weights and linear projections before quantizing. Quantization pipelines MUST NOT apply naive per-tensor or per-channel min-max symmetric quantization to 3D triplane/voxel attention heads.

**WHY**:
In 3D diffusion transformers, intermediate feature maps in cross-attention mechanisms develop extreme numerical channel outliers (magnitudes > 100x the median activation). Naive INT8 quantization rounds low-magnitude spatial frequency channels to zero, which destroys high-frequency geometry. In 3D space, this manifests as disconnected mesh topologies, "flying floaters", and severe mesh surface non-manifoldness. Orthogonal rotation spreads outlier variance uniformly across all channels without changing the vector inner products:
$$\mathbf{X} \mathbf{W} = (\mathbf{X} \mathbf{R})(\mathbf{R}^T \mathbf{W}) = \mathbf{\tilde{X}} \mathbf{\tilde{W}}$$
This preserves numerical fidelity in INT8.

**WHEN TO APPLY**:
Applies to any INT8 weight and activation quantization pipeline targeting continuous volumetric, triplane, or signed-distance-field (SDF) generative models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

def apply_hadamard_convrot_quantization(
    weight: torch.Tensor,
    hadamard_matrix: torch.Tensor
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Transforms weight matrix using orthogonal Hadamard rotation to suppress outliers
    before integer quantization.
    weight: [Out_features, In_features]
    hadamard_matrix: [In_features, In_features] where R^T @ R = I
    """
    assert weight.shape[1] == hadamard_matrix.shape[0], "Dimension mismatch for rotation"
    
    # Invariant: Hadamard matrix must be strictly orthogonal
    eye_check = torch.matmul(hadamard_matrix.T, hadamard_matrix)
    identity = torch.eye(hadamard_matrix.shape[0], device=hadamard_matrix.device, dtype=hadamard_matrix.dtype)
    assert torch.allclose(eye_check, identity, atol=1e-3), "Rotation matrix must be orthogonal"

    # Rotate weight tensor into balanced domain
    rotated_weight = torch.matmul(weight, hadamard_matrix)

    # Calculate symmetric per-channel scale
    max_val = torch.max(torch.abs(rotated_weight), dim=-1, keepdim=True)[0]
    scales = torch.clamp(max_val / 127.0, min=1e-8)

    # Symmetric INT8 quantization
    quantized_weight = torch.clamp(
        torch.round(rotated_weight / scales),
        min=-128,
        max=127
    ).to(torch.int8)

    return quantized_weight, scales
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T09:27:59.744Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798882079744",
    "title": "Rotational Outlier Elimination Invariant for 8-Bit 3D Tensor Quantization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-direct3d-v3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "97776680002dc1dc9e29aa89146d5028e6aa66b6456fda283989a2a7583e1b4f"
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
        "Harvested/verified timestamp recorded: 2027-01-02T09:27:59.744Z"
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
  "auth_token": "f184b5cd8e99c0105cc8ec87beca715a5825e07dd01441e01a964afdde69e8ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

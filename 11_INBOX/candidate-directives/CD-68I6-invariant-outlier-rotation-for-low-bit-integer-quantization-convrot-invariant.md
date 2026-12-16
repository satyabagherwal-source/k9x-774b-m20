# Candidate Directive: [CD-68I6] Invariant Outlier Rotation for Low-Bit Integer Quantization (ConvRot Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-z-image-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:52:00.098Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-z-image-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-z-image-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:52:00.098Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-z-image-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing linear or convolutional projection weights for low-bit integer inference ($\le 8\text{-bit}$), model exporters MUST apply a randomized orthogonal rotation matrix (e.g., Walsh-Hadamard or randomized orthogonal transformation) across the channel dimension IF AND ONLY IF channel outlier kurtosis exceeds $\kappa > 3.0$, and MUST bake the corresponding inverse rotation into the preceding operation or activation scale layer.

**WHY**:
In modern multi-billion parameter diffusion and LLM architectures (like Z-Image-Turbo and Qwen-3.4B), high-magnitude outlier activations concentrate along a tiny subset of channel coordinates. Standard min-max INT8 quantization rounds these outliers poorly, collapsing small dynamic ranges to zero and producing catastrophic inference artifacts (e.g., black square patches or saturated colors). Orthogonal transformation spreads outlier energy uniformly across all channels without altering the underlying inner products.

**WHEN TO APPLY**:
Apply when compiling diffusion or LLM transformer layers to integer formats (`int8`, `int4`) where activation-weight outliers would otherwise cause catastrophic degradation.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def apply_hadamard_rotation(
    weight: torch.Tensor,
    hadamard_matrix: torch.Tensor
) -> torch.Tensor:
    """
    Applies orthogonal Walsh-Hadamard rotation to channel dimension
    to disperse kurtotic activation outliers prior to INT8 quantization.
    
    Invariant: W_rot = W @ H, where H^T @ H = I (scaled).
    """
    assert weight.ndim >= 2, f"Expected >= 2D tensor, got {weight.ndim}"
    out_dim, in_dim = weight.shape[0], weight.shape[1]
    h_dim = hadamard_matrix.shape[0]
    assert in_dim == h_dim, f"Dimension mismatch: in_dim={in_dim} != h_dim={h_dim}"
    
    # Verify orthogonality invariant: H @ H.T == I * scale
    identity_check = torch.matmul(hadamard_matrix, hadamard_matrix.T)
    scale = identity_check[0, 0]
    expected_identity = torch.eye(h_dim, dtype=weight.dtype, device=weight.device) * scale
    torch.testing.assert_close(identity_check, expected_identity, rtol=1e-3, atol=1e-3)

    # Rotate weight matrix across input channels
    with torch.no_grad():
        rotated_weight = torch.matmul(weight.to(torch.float32), hadamard_matrix.to(torch.float32))
        rotated_weight = (rotated_weight / torch.sqrt(scale)).to(weight.dtype)
        
    return rotated_weight
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER directly truncate or min-max quantize outlier-heavy tensor channels
def bad_int8_quantization(weight: torch.Tensor) -> torch.Tensor:
    # Catastrophic: A single 100.0 activation crushes all 0.01 weights to zero
    scale = weight.abs().max() / 127.0
    return torch.clamp(torch.round(weight / scale), -128, 127).to(torch.int8)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:52:00.269Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411120269",
    "title": "Invariant Outlier Rotation for Low-Bit Integer Quantization (ConvRot Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-z-image-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4e77be30d9e64e5297c9744f1f6996de4eb9dfd5d4d0cd3902a9c7d5bdf0faad"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:52:00.269Z"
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
  "auth_token": "007f9414ab7d74ef65d2a330e1e1539a2f6d40ca39462403011badd22d47e928"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-3QTZ] Flow-Matching Numerical Stability Invariant for Scaled FP8 Latents

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-minimax-h3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T08:40:02.524Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-minimax-h3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-minimax-h3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:40:02.524Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-minimax-h3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running scaled FP8 (`fp8_scaled`) flow-matching diffusion backbones, dynamic activation scale updates MUST be computed per tensor tile using a numerically clamped absolute-maximum reduction (`clamp(min=1e-8)`), and MUST NOT share a static FP8 exponent bias across both spatial and temporal attention heads.

**WHY**:
Flow-matching velocity vectors ($v_t$) vary by orders of magnitude across Euler sampling steps $t \in [0, 1]$. Near $t \to 0$ and $t \to 1$, velocity predictions develop steep local gradients. Static scaling or unclamped dynamic scaling causes underflow to `0.0` or mantissa overflow to `NaN` in E4M3 tensors (max representable value 448.0), resulting in immediate black frames, exploded latents, and execution failure.

**WHEN TO APPLY**:
All flow-matching video diffusion inference operations (`minimax_h3_fl2va_pruned_fp8_scaled.safetensors`) operating on CUDA devices lacking CUDA 13.0 / `int8_convrot` kernel support.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def quantize_to_fp8_scaled(
    tensor: torch.Tensor, 
    fp8_max: float = 448.0, 
    eps: float = 1e-8
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Safely quantizes a float tensor to FP8 E4M3 with dynamic scale clamping.
    Guarantees no NaN, Inf, or zero-division scale degeneration.
    """
    abs_max = torch.amax(torch.abs(tensor), dim=-1, keepdim=True)
    # Clamp minimum scale to avoid division by zero and extreme float amplification
    safe_abs_max = torch.clamp(abs_max, min=eps)
    
    scale = fp8_max / safe_abs_max
    scaled_tensor = tensor * scale
    
    # Clamp to valid E4M3 range [-448.0, 448.0] before casting
    clamped_tensor = torch.clamp(scaled_tensor, min=-fp8_max, max=fp8_max)
    fp8_tensor = clamped_tensor.to(dtype=torch.float8_e4m3fn)
    
    inverse_scale = safe_abs_max / fp8_max
    return fp8_tensor, inverse_scale

def dequantize_from_fp8_scaled(fp8_tensor: torch.Tensor, inverse_scale: torch.Tensor) -> torch.Tensor:
    return fp8_tensor.to(dtype=inverse_scale.dtype) * inverse_scale
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unscaled direct cast or unclamped global scale division
def bad_fp8_conversion(latents: torch.Tensor):
    # DANGEROUS: Outliers > 448.0 saturate to NaN/Inf in E4M3; values < 0.00195 underflow to 0
    return latents.to(dtype=torch.float8_e4m3fn)
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:40:02.711Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796892002711",
    "title": "Flow-Matching Numerical Stability Invariant for Scaled FP8 Latents",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-minimax-h3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8925e4ae9feaee918bd78f96956be46fcd3c843a50fc7fd07829d380296a659d"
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:40:02.711Z"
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
  "auth_token": "beee08d0f6185ab8c2579a022b0e7a6b21518ca0d185331caafa84a752a61476"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

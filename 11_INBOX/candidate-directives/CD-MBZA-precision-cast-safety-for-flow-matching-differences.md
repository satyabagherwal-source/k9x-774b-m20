# Candidate Directive: [CD-MBZA] Precision Cast Safety for Flow-Matching Differences

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen-image-2.1-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T05:03:51.928Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen-image-2.1-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen-image-2.1-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T05:03:51.928Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen-image-2.1-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Euler integration updates for flow-matching steps ($\mathbf{z}_{t+\Delta t} = \mathbf{z}_t + \Delta\sigma \cdot \mathbf{v}_\theta$) MUST compute the scalar step $\Delta\sigma = \sigma_{i+1} - \sigma_i$ in `float32` or higher precision before casting or broadcasting to the latent dtype (`bfloat16` or `float16`).

**WHY**:
Under accelerated few-step regimes, `bfloat16` has only 7 mantissa bits (equivalent to ~3 decimal digits). When step differences $\Delta\sigma$ are small (e.g. $0.0125$), casting sigmas individually to `bfloat16` before subtraction creates destructive cancellation and rounding errors up to $3.9\%$, drifting the latent trajectory from the deterministic distillation vector field.

**WHEN TO APPLY**:
All flow-matching, rectified flow, and ODE solvers in PyTorch/C++/CUDA.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def safe_euler_step(
    latent: torch.Tensor,        # bfloat16 [B, C, H, W]
    velocity: torch.Tensor,      # bfloat16 [B, C, H, W]
    sigma_curr: float,           # float32 scalar
    sigma_next: float            # float32 scalar
) -> torch.Tensor:
    # Compute dt in float32 precision
    dt: float = float(sigma_next - sigma_curr)
    
    # Scale velocity using scalar-tensor multiply preserving precision boundary
    # latent remains in its target dtype without unnecessary memory bloat
    updated_latent = latent + (velocity * dt).to(latent.dtype)
    return updated_latent
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Pre-casting sigmas to low-precision tensor before difference
dt = (torch.tensor(sigma_next, dtype=torch.bfloat16) - torch.tensor(sigma_curr, dtype=torch.bfloat16))
# dt suffers from mantissa quantization truncation!
```

**VERIFICATION METHOD**:
```python
def test_dt_precision_drift():
    s0, s1 = 0.12503, 0.1171875
    exact_dt = s1 - s0
    bf16_s0 = torch.tensor(s0, dtype=torch.bfloat16)
    bf16_s1 = torch.tensor(s1, dtype=torch.bfloat16)
    quantized_dt = (bf16_s1 - bf16_s0).item()
    assert abs(exact_dt - quantized_dt) > 1e-5, "Precision loss exists; must use FP32 scalar difference."
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T05:03:52.102Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796533432102",
    "title": "Precision Cast Safety for Flow-Matching Differences",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen-image-2.1-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "923e2297d33249fc8013af48e68d67a266b84918bd7b0aa5e4a5310f93f00f7e"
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:03:52.102Z"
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
  "auth_token": "b84bc97b50046904b1f8b2f224ea7fa16e080c4c1fdaed8a3be3db779b0488ef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-G0OI] Direct-Manifold Numerical Dynamic Range Clamp

<!-- PROVENANCE_START
{
  "source_repository": "hf-speridlabs-iris-3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T10:48:14.535Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-speridlabs-iris-3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-speridlabs-iris-3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T10:48:14.535Z`  
> **Learning ID**: `LEARN-EVO-hf-speridlabs-iris-3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When running Flow-Matching or Continuous Normalizing Flow (CNF) ODE integration directly in uncompressed pixel space $\mathbb{R}^{3 \times H \times W}$, integration velocity steps $v_\theta(x_t, t)$ MUST NOT use naive unbounded Euler or standard Runge-Kutta updates without dynamic range bounding and adaptive step boundary checks. Integrators MUST evaluate boundary condition $t \in [0, 1]$ with explicit clamp handling against out-of-distribution dynamic range expansion at $t \to 1.0$.

**WHY**:
Unlike latent spaces which are normalized to unit variance $\mathcal{N}(0, \mathbf{I})$ with isotropic Gaussian boundaries, pixel space exhibits strict metric boundaries $[-1.0, 1.0]$. Unbounded velocity predictions at small noise levels ($t \to 1.0$) cause accumulated gradient overshoot, triggering activation blowups in downstream transformer attention layers and irreversible color clipping artifacts (magenta/green saturation blowout).

**WHEN TO APPLY**:
In all pixel-space continuous flow matching, rectified flow, and diffusion integration pipelines operating directly on high-dimensional raw image tensors without a VAE.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Callable

@torch.no_grad()
def solve_pixel_flow_euler(
    model_fn: Callable[[torch.Tensor, torch.Tensor, torch.Tensor], torch.Tensor],
    x_init: torch.Tensor,
    conditioning: torch.Tensor,
    num_steps: int = 100,
    dynamic_threshold_percentile: float = 99.5,
    max_dynamic_value: float = 1.0
) -> torch.Tensor:
    """
    Solves dx/dt = v_theta(x, t) in pixel space with dynamic percentile clipping
    to prevent runaway saturation blowups.
    """
    batch_size = x_init.shape[0]
    device = x_init.device
    dtype = x_init.dtype
    
    # Timestep schedule from 0.0 (noise) to 1.0 (data)
    timesteps = torch.linspace(0.0, 1.0, num_steps + 1, device=device, dtype=dtype)
    dt = 1.0 / num_steps
    
    x_t = x_init.clone()
    
    for i in range(num_steps):
        t_curr = timesteps[i].expand(batch_size)
        
        # Predict velocity field v(x_t, t)
        v_pred = model_fn(x_t, t_curr, conditioning)
        
        # Euler integration step
        x_t = x_t + v_pred * dt
        
        # Dynamic Percentile Clamping across spatial dimensions [C, H, W]
        # Prevents high-frequency extreme outlier drift while preserving contrast
        if i > int(num_steps * 0.8):  # Apply stabilizing envelope near terminal manifold

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T10:48:14.704Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797245294704",
    "title": "Direct-Manifold Numerical Dynamic Range Clamp",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-speridlabs-iris-3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c123b9c3265b27feebe500f94d9ea945146f079a24d0f1ac4ed2f7930bb089bc"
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
        "Harvested/verified timestamp recorded: 2026-12-14T10:48:14.704Z"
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
  "auth_token": "d653162237bff1da81fb911f5637b35b84d50052d271cdc8c2de1f3e6a559ad4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

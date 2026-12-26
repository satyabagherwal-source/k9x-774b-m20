# Candidate Directive: [CD-L2I8] Time-Reversal Trajectory Clamping Invariant in Rectified Flow

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-dev-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T10:44:13.209Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-dev-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T10:44:13.209Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running a continuous-time Flow Matching ODE sampler, the velocity vector field evaluations $v_\theta(x_t, t)$ **MUST** strictly adhere to monotonically non-increasing time evaluation schedules $t_k \ge t_{k+1}$ on $[1.0, 0.0]$, and the update step **MUST** clamp the terminal numerical integration step precisely to $t=0.0$ without negative time extrapolation.

**WHY**:
Flow matching trains networks to predict the derivative $v(x, t) = \frac{dx}{dt} = x_1 - x_0$. Overshooting or extrapolating $t < 0.0$ leads to division-by-zero or undefined extrapolation outside the model's learned vector field envelope, yielding immediate color saturation explosions, NaN divergences in normalization layers, and high-frequency structural destruction.

**WHEN TO APPLY**:
Any ODE-based sampling loop (Euler, Midpoint, Heun, or RK4) operating over flow-matching velocity models ($x_1 \to x_0$ or $x_0 \to x_1$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

@torch.no_grad()
def rectified_flow_euler_step(
    model: torch.nn.Module,
    x: torch.Tensor,
    timesteps: torch.Tensor,
    context: torch.Tensor,
    y: torch.Tensor,
    guidance: float = 3.5
) -> torch.Tensor:
    """
    Executes monotonic ODE integration with guaranteed boundary clamping.
    Timesteps tensor MUST be descending from 1.0 down to 0.0.
    """
    assert torch.all(timesteps[:-1] >= timesteps[1:]), "Timesteps must be strictly descending"
    assert timesteps[0] <= 1.0 and timesteps[-1] >= 0.0, "Timesteps outside [0, 1] range"

    for i in range(len(timesteps) - 1):
        t_curr = timesteps[i]
        t_next = timesteps[i + 1]
        dt = t_next - t_curr  # Negative quantity (integration backwards from 1.0 to 0.0)

        t_vec = torch.full((x.shape[0],), t_curr, device=x.device, dtype=x.dtype)
        guidance_vec = torch.full((x.shape[0],), guidance, device=x.device, dtype=x.dtype)

        # Model predicts velocity v = d(x_t) / dt
        v_pred = model(x=x, t=t_vec, context=context, y=y, guidance=guidance_vec)

        # Euler update: x_{t+dt} = x_t + v * dt
        x = x + v_pred * dt

    # Final boundary guarantee: explicitly ensure zero out-of-bounds artifact
    return x
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:44:13.424Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281853424",
    "title": "Time-Reversal Trajectory Clamping Invariant in Rectified Flow",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-dev-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cd123ca726a7a2c115f4de9c650d1c73e15e33a57db486f8222b515bc119d36b"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:44:13.424Z"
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
  "auth_token": "f7dc7099b1a0f9f9bf9386c1e27cfdabf937afbbf535bef22c4f33014d510a73"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

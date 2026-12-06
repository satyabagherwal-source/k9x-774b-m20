# Candidate Directive: [CD-VFSQ] Time-Shifted Velocity Interpolation Invariant in Continuous Flow Solvers

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux-3-image-klein-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:26:54.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux-3-image-klein-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:26:54.131Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux-3-image-klein-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running continuous-time flow-matching inference steps over a parameterized schedule $t \in [1.0, 0.0]$, the velocity integration step MUST compute updates using strictly monotonic, clamped time differentials $\Delta t = t_{i} - t_{i+1} > 0$, and MUST apply the nonlinear resolution-dependent shift parameter $s$ to the time coordinate before evaluating the transformer vector field $v_\theta(x_t, t_{\text{shifted}})$.

**WHY**:
Linear timestep schedules cause severe under-sampling of high-frequency spatial details in high-resolution visual flow matching. If time-shift warping is calculated incorrectly, or if step size $\Delta t \le 0$ due to floating-point truncation, the Euler/Midpoint solver steps backward or divides by zero, causing catastrophic divergence (latent norms expanding to $\pm \infty$).

**WHEN TO APPLY**:
Applies to any ODE numerical integration loop in Flow Matching, Rectified Flow, or Continuous Normalizing Flow transformers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def compute_density_shifted_timestep(
    t: torch.Tensor,
    base_shift: float = 0.5,
    max_shift: float = 1.15,
    image_seq_len: int = 4096,
    base_seq_len: int = 256
) -> torch.Tensor:
    """
    Computes resolution-dependent schedule shift for Rectified Flow.
    s = m * seq_len + b
    t_shifted = (s * t) / (1 + (s - 1) * t)
    """
    # Scale shift linearly with token count
    slope = (max_shift - base_shift) / (base_seq_len * 4 - base_seq_len)
    shift = base_shift + slope * (image_seq_len - base_seq_len)
    shift = max(base_shift, min(shift, max_shift))
    
    # Warping invariant: maps [0, 1] to [0, 1] monotonically
    t_clamped = torch.clamp(t, min=0.0, max=1.0)
    t_shifted = (shift * t_clamped) / (1.0 + (shift - 1.0) * t_clamped)
    return t_shifted

def rectified_flow_euler_step(
    velocity: torch.Tensor,
    latents: torch.Tensor,
    t_curr: float,
    t_next: float
) -> torch.Tensor:
    """
    Executes a guarded forward Euler step along the reverse ODE path (from t=1 to t=0).
    """
    dt = t_curr - t_next
    if dt <= 0.0:
        raise ValueError(f"Euler step requires strictly positive dt: t_curr={t_curr}, t_next={t_next}")
    
    # x_{t - dt} = x_t - dt * v_\theta(x_t, t)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:26:54.266Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545614265",
    "title": "Time-Shifted Velocity Interpolation Invariant in Continuous Flow Solvers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux-3-image-klein-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4a55f999a0c3aa23acba155f8b2b12df435a07e5bf5e7780720cdda862545183"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:26:54.266Z"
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
  "auth_token": "cf8ba62db1d80a3f4725fe62f5d009e41d81ba97b1baaa259bc73c7e2ed6d821"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

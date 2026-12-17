# Candidate Directive: [CD-VX0O] Upper-Layer SwiGLU Activation Clamping for Deep MoE Networks

<!-- PROVENANCE_START
{
  "source_repository": "hf-inclusionai-lingsante-3.1-air-vl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T22:59:27.155Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-inclusionai-lingsante-3.1-air-vl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-inclusionai-lingsante-3.1-air-vl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T22:59:27.155Z`  
> **Learning ID**: `LEARN-EVO-hf-inclusionai-lingsante-3.1-air-vl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
In deep transformer networks (>36 layers) employing SwiGLU activations within fine-grained MoE blocks, activations in the upper layers MUST be constrained by an explicit, layer-indexed ceiling (`clamping_limit`). Layers below the transition threshold MUST execute unconstrained (limit `0`), while upper layers MUST clamp the elementwise product before down-projection.

**WHY**:
In deep hybrid dense-MoE architectures, residual stream norm accumulates variance as depth increases. In upper layers, outliers in the gate and up-projection matrices compound exponentially through the non-linear SiLU multiplication:
$$\text{SwiGLU}(x) = (xW_{gate} \cdot \text{SiLU}(xW_{gate})) \odot (xW_{up})$$
Without an activation ceiling, extreme intermediate tokens blow up the FP16/BF16 dynamic range, saturating downstream LayerNorm/RMSNorm scales and corrupting medical report generation with repetitive token loops.

**WHEN TO APPLY**:
Mandatory for transformer architectures with depth $\ge 40$, intermediate MoE layers, and context windows exceeding 32,768 tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class ClampedSwiGLU(nn.Module):
    def __init__(self, hidden_dim: int, intermediate_dim: int, layer_idx: int, clamp_limits: list[float]):
        super().__init__()
        self.layer_idx = layer_idx
        self.clamp_limit = clamp_limits[layer_idx] if layer_idx < len(clamp_limits) else 0.0
        
        self.w_gate = nn.Linear(hidden_dim, intermediate_dim, bias=False)
        self.w_up = nn.Linear(hidden_dim, intermediate_dim, bias=False)
        self.w_down = nn.Linear(intermediate_dim, hidden_dim, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Compute standard SwiGLU projections
        gate = F.silu(self.w_gate(x))
        up = self.w_up(x)
        activated = gate * up
        
        # Apply layer-specific ceiling invariant
        if self.clamp_limit > 0.0:
            # Clamping prevents extreme outlier activations in top layers
            activated = torch.clamp(activated, min=-self.clamp_limit, max=self.clamp_limit)
            
        return self.w_down(activated)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Uniform unconstrained activation or unbounded custom float scaling
def forward(self, x):
    # In upper layers (e.g., layer 38+), intermediate activations exceed BF16 max (65504)
    # producing NaN / Inf during 128k long-sequence clinical document processing
    return self.w_down(F.silu(self.w_gate(x)) * self.w_up(x))
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T22:59:27.336Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797548367336",
    "title": "Upper-Layer SwiGLU Activation Clamping for Deep MoE Networks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-inclusionai-lingsante-3.1-air-vl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5df3d8c6dba2cf7f102e1ef1eb7aa0cc20f85a25ef6b0f866c2766e885d1d63d"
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
        "Harvested/verified timestamp recorded: 2026-12-17T22:59:27.336Z"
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
  "auth_token": "0c52677d5c3758262dd799b85a3b44b1ba04aacfddd881b78c8cfbcdc4628211"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

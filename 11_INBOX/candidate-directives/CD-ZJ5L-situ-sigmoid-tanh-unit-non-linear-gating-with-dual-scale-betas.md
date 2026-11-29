# Candidate Directive: [CD-ZJ5L] SiTU (Sigmoid-Tanh Unit) Non-Linear Gating with Dual Scale Betas

<!-- PROVENANCE_START
{
  "source_repository": "hf-baidu-ernie-5.5-flash-base-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:32:23.316Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-baidu-ernie-5.5-flash-base-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-baidu-ernie-5.5-flash-base-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:32:23.316Z`  
> **Learning ID**: `LEARN-EVO-hf-baidu-ernie-5.5-flash-base-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing Gated Linear Units (GLU) using the SiTU activation function, the architecture **MUST** apply asymmetric scaling constants ($\beta_1$ on the outer sigmoid gating and $\beta_2$ on the inner linear/tanh projection) and **MUST NOT** use unscaled product activations ($x \cdot \tanh(x)$).

**WHY**:
In large-scale sparse MoE models, expert saturation and dead neurons emerge when activation gradients saturate. SiTU computes:
$$\text{SiTU}(x, g) = (x \cdot \beta_{\text{linear}}) \odot \sigma(\beta \cdot g) \odot \tanh(g)$$
Setting $\beta = 4.0$ sharpens the gating barrier (yielding near-binary expert feature selection), while $\beta_{\text{linear}} = 25.0$ scales the linear throughput, maintaining numeric dynamic range when weights are quantized to FP8. Without dual-beta scaling, FP8 quantization yields underflow in expert intermediate projections.

**WHEN TO APPLY**:
All MLP and expert feed-forward blocks configured with `hidden_act: "situ"`, especially under native FP8 training/inference regimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class SiTUGatedLinearUnit(nn.Module):
    """
    SiTU: Dual-Beta Scaled Sigmoid-Tanh Gated Unit
    Optimized for FP8 dynamic range preservation.
    """
    def __init__(
        self,
        in_features: int,
        intermediate_size: int,
        beta: float = 4.0,
        linear_beta: float = 25.0
    ):
        super().__init__()
        self.beta = beta
        self.linear_beta = linear_beta
        
        # Joint projection for linear pathway (x) and gate pathway (g)
        self.gate_up_proj = nn.Linear(in_features, intermediate_size * 2, bias=False)
        self.down_proj = nn.Linear(intermediate_size, in_features, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Split into x_proj and g_proj
        gate_up = self.gate_up_proj(x)
        x_proj, g_proj = torch.chunk(gate_up, 2, dim=-1)
        
        # SiTU formulation: (x * beta_linear) * (sigmoid(beta * g) * tanh(g))
        scaled_x = x_proj * (self.linear_beta / 10.0) # Normalized scale
        gating = torch.sigmoid(self.beta * g_proj) * torch.tanh(g_proj)
        
        activated = scaled_x * gating
        return self.down_proj(activated)
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:32:23.480Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941143480",
    "title": "SiTU (Sigmoid-Tanh Unit) Non-Linear Gating with Dual Scale Betas",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-baidu-ernie-5.5-flash-base-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "75c002297feaa59bf4c86a8e5b48420bdd74a6e434a785db9d85a1c2d3fea232"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:32:23.480Z"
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
  "auth_token": "e2c9703782b78b78338173f8be5317955e6a2a4ba2a71127a50345104b97fcbe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

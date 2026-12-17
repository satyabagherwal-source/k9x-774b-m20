# Candidate Directive: [CD-VX0O] Group-Constrained Sigmoid MoE Routing with FP32 Normalization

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
When implementing fine-grained Mixture-of-Experts (>128 experts) with group-limited routing, the router gating logic MUST execute its scoring function, bias additions, and softmax/sigmoid calculations strictly in `float32`. Furthermore, when using Sigmoid scoring instead of Softmax, token routing probabilities MUST be explicitly normalized over the selected top-k set prior to multiplying by the scaling factor.

**WHY**:
Sigmoid-based expert gating decouples competition between experts, avoiding the winner-take-all pathologies of Softmax in sparse systems. However, Sigmoid scores for non-selected experts do not sum to 1. If unselected tail weights are simply truncated without re-normalizing the top-k subset, token representation magnitudes fluctuate wildly across layers, triggering gradient underflow or hidden state explosion in downstream RMSNorm layers.

**WHEN TO APPLY**:
Apply to any MoE architecture utilizing `n_group > 1`, `num_experts >= 64`, and non-softmax routing policies (e.g., Sigmoid, Top-K Gated Linear).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupConstrainedSigmoidRouter(nn.Module):
    def __init__(
        self,
        hidden_dim: int,
        num_experts: int = 512,
        num_groups: int = 8,
        topk_groups: int = 4,
        num_experts_per_tok: int = 8,
        routed_scaling_factor: float = 2.5,
        eps: float = 1e-9,
    ):
        super().__init__()
        self.num_experts = num_experts
        self.num_groups = num_groups
        self.topk_groups = topk_groups
        self.num_experts_per_tok = num_experts_per_tok
        self.routed_scaling_factor = routed_scaling_factor
        self.eps = eps
        
        self.experts_per_group = num_experts // num_groups
        self.gate_proj = nn.Linear(hidden_dim, num_experts, bias=False)
        self.expert_bias = nn.Parameter(torch.zeros(num_experts, dtype=torch.float32))

    def forward(self, x: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor]:
        # Enforce FP32 router execution context regardless of input dtype
        input_dtype = x.dtype
        x_fp32 = x.to(torch.float32)
        
        # Raw logits + expert bias in FP32
        logits = self.gate_proj(x_fp32) + self.expert_bias  # [Batch, Seq, Num_Experts]
        scores = torch.sigmoid(logits)
        
        # Group aggregation: find the topk groups
        scores_grouped = scores.view(*scores.shape[:-1], self.num_groups, self.experts_per_group)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T22:59:27.334Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797548367334",
    "title": "Group-Constrained Sigmoid MoE Routing with FP32 Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-inclusionai-lingsante-3.1-air-vl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2683251af25c7d3bace48268525c664b2df6fc12442f1fb91195b2008166ab51"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-17T22:59:27.334Z"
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
  "auth_token": "a8c0caa42fd5954e5fb112893b109ef4a8b48283022900714d038cef48f8f920"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

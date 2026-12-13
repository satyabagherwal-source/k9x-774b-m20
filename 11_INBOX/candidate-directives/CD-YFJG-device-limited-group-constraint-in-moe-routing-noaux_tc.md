# Candidate Directive: [CD-YFJG] Device-Limited Group Constraint in MoE Routing (`noaux_tc`)

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-r1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:26:55.495Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-r1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:26:55.495Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In distributed mixture-of-experts (MoE) networks exceeding 64 routed experts, the expert gating system MUST constrain routing choices hierarchically: first partition experts into $G$ disjoint device groups and enforce a strict group-level top-$M$ filter ($M < G$) before selecting individual top-$K$ experts. Gating probabilities across the final chosen experts MUST be renormalized to prevent gradient shrinkage or variance explosion.

**WHY**:
Without device-limited grouping, an unconstrained top-$K$ router will dispatch tokens across arbitrary experts hosted on different physical NUMA nodes or remote NVLink domains. This turns communication into an all-to-all communication barrier across the entire cluster, causing interconnect pipeline stalls. Furthermore, standard auxiliary load-balancing losses artificially penalize model expressivity, lowering benchmark reasoning scores.

**WHEN TO APPLY**:
Any MoE architecture with $\ge 64$ routed experts running across distributed tensor-parallel (TP) or expert-parallel (EP) nodes (such as DeepSeek-V3 / DeepSeek-R1 with 256 routed experts).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class DeviceLimitedTopKRouter(nn.Module):
    def __init__(
        self,
        hidden_dim: int = 7168,
        n_routed_experts: int = 256,
        n_group: int = 8,
        topk_group: int = 4,
        num_experts_per_tok: int = 8,
        routed_scaling_factor: float = 2.5,
        norm_topk_prob: bool = True
    ):
        super().__init__()
        assert n_routed_experts % n_group == 0, "Experts must divide equally into groups"
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.experts_per_group = n_routed_experts // n_group  # 32
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.routed_scaling_factor = routed_scaling_factor
        self.norm_topk_prob = norm_topk_prob
        
        self.weight = nn.Parameter(torch.empty(n_routed_experts, hidden_dim))
        self.register_buffer("bias", torch.zeros(n_routed_experts))  # dynamic bias for aux-loss-free balancing

    def forward(self, x: torch.Tensor):
        # x: [batch_size * seq_len, hidden_dim]
        # 1. Compute raw gating scores using Sigmoid scoring
        logits = F.linear(x, self.weight)  # [N, 256]
        scores = torch.sigmoid(logits)     # [N, 256]
        
        # Add dynamic load-balancing bias without backprop gradient
        scores_for_routing = scores + self.bias.detach()
        
        # 2. Group-level score aggregation

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:55.660Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150415660",
    "title": "Device-Limited Group Constraint in MoE Routing (`noaux_tc`)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-r1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5a4dfc9a779a0e8065e542fb12e0614a040be3d9850bb81327253cdbeb8e07e0"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:55.660Z"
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
  "auth_token": "5f4b5946953c3a1c6fbff42d31f53d27f5f0f6b53fb86144f63fffbf1188720e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

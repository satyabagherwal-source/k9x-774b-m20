# Candidate Directive: [CD-C74G] Dual-Path MoE Routing Invariant: Sigmoid Gating with Affine Bias and FP32 Dispatch Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy-memory-30b-a3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:07:19.871Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy-memory-30b-a3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy-memory-30b-a3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:07:19.871Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy-memory-30b-a3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing high-expert-count Sparse Mixture-of-Experts (MoE where $N_{\text{experts}} \ge 64$ and $k \ge 4$), the routing system **MUST NOT** use uncalibrated competitive Softmax over raw logits. The router **MUST** use independent Sigmoid activations with per-expert learned bias terms, followed by Top-$k$ gating, L1 weight re-normalization (`route_norm`), and explicit FP32 accumulation during the tensor dispatch combine step (`enable_moe_fp32_combine`).

**WHY**:
Standard Softmax routing enforces an artificial zero-sum competition across large expert pools ($N=128$). In long-context streaming tasks, this induces router collapse (expert starvation) where a small subset of experts captures high routing probabilities, while tail experts suffer zero gradient updates. Softmax is also highly sensitive to logit drift at sequence positions $> 100\text{k}$. Independent Sigmoid gating decouples the viability score of expert $e_i$ from expert $e_j$. Normalizing only the top-$k$ selected scores guarantees convex weight blending without numerical underflow. Accumulating expert outputs in FP16/BF16 induces loss of precision and gradient instability during backward passes when blending $k=8$ expert tensors; FP32 accumulation eliminates this failure mode.

**WHEN TO APPLY**:
Apply to any Transformer architecture with $\ge 32$ routed experts, particularly models processing long contexts ($> 32\text{k}$ tokens) or multi-domain agents requiring modular specialization.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class HunyuanV3Router(nn.Module):
    """
    Production-grade MoE Router implementing:
    - Sigmoid gating with learnable expert bias
    - Router scaling factor (2.826)
    - Top-k selection
    - Post-selection Route Normalization
    - FP32 dispatch combination
    """
    def __init__(
        self,
        hidden_size: int = 2048,
        num_experts: int = 128,
        top_k: int = 8,
        router_scaling_factor: float = 2.826,
        enable_expert_bias: bool = True,
        route_norm: bool = True
    ):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.scaling_factor = router_scaling_factor
        self.route_norm = route_norm

        self.gate = nn.Linear(hidden_size, num_experts, bias=False)
        if enable_expert_bias:
            self.expert_bias = nn.Parameter(torch.zeros(num_experts))
        else:
            self.register_parameter("expert_bias", None)

    def forward(self, hidden_states: torch.Tensor):
        # hidden_states: [batch_size * seq_len, hidden_size]
        orig_shape = hidden_states.shape
        flat_hidden = hidden_states.view(-1, orig_shape[-1])

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:07:20.075Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754040074",
    "title": "Dual-Path MoE Routing Invariant: Sigmoid Gating with Affine Bias and FP32 Dispatch Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-tencent-hy-memory-30b-a3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "163e00d1b71133e38548fb7c6ae25d741629c3b5602d8fb728feb3ac68059415"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:20.075Z"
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
  "auth_token": "8afe49dd997cc2c7822906127ab6f12306cb4072d5f4b3b5d0a339395e559dc0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

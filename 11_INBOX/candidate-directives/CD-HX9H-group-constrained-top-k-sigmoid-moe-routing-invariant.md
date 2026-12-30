# Candidate Directive: [CD-HX9H] Group-Constrained Top-K Sigmoid MoE Routing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-burner22-numbat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T22:00:18.144Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-burner22-numbat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-burner22-numbat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T22:00:18.144Z`  
> **Learning ID**: `LEARN-EVO-hf-burner22-numbat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing group-limited sparse Mixture-of-Experts routing with independent sigmoid gating, the router MUST:
1. Compute group scores via bounded aggregation across group members.
2. Mask out non-selected groups prior to individual expert top-k selection.
3. Compute expert probabilities using sigmoid activations scaled by persistent FP32 correction biases:
   $$S_i = \sigma(\text{logits}_i + \text{bias}_i)$$
4. Renormalize the selected active experts across the chosen top-$K$ probabilities such that:
   $$\sum_{j \in \text{TopK}} \tilde{S}_j = 1.0$$
Models MUST NOT apply Softmax across the global unmasked 1,224-expert set, as doing so destroys sparse group separation and dilutes router gradients.

**WHY**:
Global Softmax introduces long-tail probability mass leakage over 1,224 experts. Under FP16/BF16, non-selected experts accumulate tiny probabilities that skew gradient backpropagation. Sigmoid-based scoring ensures that each expert's selection probability is decoupled, while group-limiting guarantees memory locality during distributed all-to-all tensor dispatch.

**WHEN TO APPLY**:
Any Mixture-of-Experts implementation where total routed experts $N \ge 128$ and distributed communication requires grouping (e.g., DeepSeek-V3, Mythos/Numbat architectures).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupLimitedSigmoidRouter(nn.Module):
    def __init__(
        self,
        hidden_dim: int,
        n_routed_experts: int = 1224,
        n_group: int = 72,
        topk_group: int = 8,
        num_experts_per_tok: int = 48,
        norm_topk_prob: bool = True,
        routed_scaling_factor: float = 1.0,
    ):
        super().__init__()
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.experts_per_group = n_routed_experts // n_group
        self.norm_topk_prob = norm_topk_prob
        self.routed_scaling_factor = routed_scaling_factor

        self.weight = nn.Parameter(torch.empty(n_routed_experts, hidden_dim, dtype=torch.bfloat16))
        self.register_buffer(
            "e_score_correction_bias", 
            torch.zeros(n_routed_experts, dtype=torch.float32)
        )

    def forward(self, x: torch.Tensor):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T22:00:18.341Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798668018341",
    "title": "Group-Constrained Top-K Sigmoid MoE Routing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-burner22-numbat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "97fe12a7fffafd74cef490038208cfe6084ac6f0553dd2fda59f301e1d741c66"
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
        "Harvested/verified timestamp recorded: 2026-12-30T22:00:18.341Z"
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
  "auth_token": "33c0a6364983df6fca75833b1b6c1afdf42c425f10d69c70b5b7e31f1f140c66"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

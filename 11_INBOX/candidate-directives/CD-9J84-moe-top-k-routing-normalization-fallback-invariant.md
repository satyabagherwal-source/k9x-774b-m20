# Candidate Directive: [CD-9J84] MoE Top-K Routing Normalization & Fallback Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-models-muse-spark-open-816b-a42b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T09:05:51.323Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-models-muse-spark-open-816b-a42b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-models-muse-spark-open-816b-a42b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T09:05:51.323Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-models-muse-spark-open-816b-a42b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In any Mixture-of-Experts (MoE) dispatch kernel (such as an 816B-A42B gating layer), the router MUST enforce three mathematical invariants on expert selection probabilities before token dispatch:
1. Gating logits MUST have an explicit `nan_to_num` or clamped mask applied prior to `softmax`.
2. Renormalization: The sum of probabilities assigned to the top-$k$ selected experts MUST be strictly normalized to $1.0$ via $\bar{p}_i = \frac{p_i}{\sum_{j \in \text{TopK}} p_j}$.
3. Dead Expert Fallback: If routing probabilities collapse (all logits $\le -\infty$ or NaN), the router MUST deterministically route tokens to a default shared expert or expert index 0 with uniform weight, NEVER producing all-zero or unassigned token routes.

**WHY**:
When routing in ultra-deep MoE networks (816B scale), FP16 or BF16 underflows/overflows in routing gates cause unselected or zero-weight routing vectors. Without top-$k$ weight renormalization, the magnitude of downstream token activations shrinks proportionally to dropped weights, causing catastrophic representation degradation across layers. If router weights collapse to zero without fallback, tokens become dropped, leaving tensors uninitialized in downstream All-to-All communication primitives, leading to memory corruptions or NaN gradients.

**WHEN TO APPLY**:
All Sparse MoE transformer feed-forward blocks, router dispatch kernels, and custom CUDA/Triton routing implementations.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SafeMoETopKRouter(nn.Module):
    def __init__(self, hidden_dim: int, num_experts: int, top_k: int):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = min(top_k, num_experts)
        self.gate = nn.Linear(hidden_dim, num_experts, bias=False)
        self.eps = 1e-6

    def forward(self, hidden_states: torch.Tensor):
        # hidden_states: [batch_size * seq_len, hidden_dim]
        # Invariant 1: Ensure input is clean and compute gating logits
        router_logits = self.gate(hidden_states) # [num_tokens, num_experts]
        
        # Clamp logits to prevent extreme exponentiation underflow/overflow
        router_logits = torch.clamp(router_logits, min=-50.0, max=50.0)
        
        # Sanitize against any existing NaNs
        router_logits = torch.nan_to_num(router_logits, nan=-1e4)

        # Invariant 2: Calculate full softmax over experts in FP32
        routing_weights = F.softmax(router_logits.float(), dim=-1) # [num_tokens, num_experts]

        # Select Top-K experts
        topk_weights, topk_indices = torch.topk(routing_weights, self.top_k, dim=-1)

        # Invariant 3: Calculate sum and renormalize top-k weights
        weights_sum = topk_weights.sum(dim=-1, keepdim=True)
        
        # Fallback guard: detect degenerate zero-sum tokens
        is_zero = weights_sum <= self.eps
        # If sum is zero, provide uniform fallback to top_k indices

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T09:05:51.507Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796547951507",
    "title": "MoE Top-K Routing Normalization & Fallback Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-models-muse-spark-open-816b-a42b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "05432fff9633f21a7e63b2d8b519d112592d536d2e65200246c39d965e539869"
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
        "Harvested/verified timestamp recorded: 2026-12-06T09:05:51.507Z"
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
  "auth_token": "f84060a5025a6aa55d0d9953a1a7aaabbbe4d6c82855fc47b61f2d9becef98ce"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

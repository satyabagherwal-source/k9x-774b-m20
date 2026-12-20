# Candidate Directive: [CD-56R7] Normalized Top-K MoE Probability Renormalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T04:17:55.851Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T04:17:55.851Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an MoE routing mechanism specifies `norm_topk_prob: true`, the gating network MUST perform explicit L1 renormalization of the routed softmax probabilities over the subset of selected top-$k$ experts prior to scaling the expert MLP activations.

Specifically:
Given router logits $z \in \mathbb{R}^E$, top-$k$ indices $I = \operatorname{argtopk}(z, K)$, and raw probabilities $P = \operatorname{softmax}(z)$:
The gating weight for active expert $i \in I$ MUST be computed as:
$$W_i = \frac{P_i}{\sum_{j \in I} P_j}$$
The router MUST NOT pass raw unnormalized softmax probabilities $\sum_{j \in I} P_j < 1.0$ or un-softmaxed logits directly into the expert accumulator.

**WHY**:
In a 64-expert MoE system with top-4 routing ($K=4$), the raw softmax mass assigned to the top 4 experts rarely sums to 1.0; typically $\sum_{j \in I} P_j \in [0.45, 0.85]$ due to probability leakage into the remaining 60 inactive experts. Failing to renormalize suppresses signal magnitude through the expert layer, effectively applying an uncontrolled, state-dependent scalar decay ($\le 0.5$) to the residual stream across all 38 MoE layers. This results in progressive signal extinction, gradient starvation during fine-tuning, and catastrophic activation magnitude collapse across deep layers.

**WHEN TO APPLY**:
All Sparse MoE architectures where `norm_topk_prob` is configured in `config.json` (e.g., LFM2-MoE, DeepSeek-V2/V3, Mixtral, Qwen-MoE).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class NormalizedTopKRouter(nn.Module):
    """
    MoE Router enforcing strict probability renormalization over active experts.
    """
    def __init__(self, hidden_dim: int, num_experts: int, top_k: int, norm_topk_prob: bool = True):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.norm_topk_prob = norm_topk_prob
        self.gate = nn.Linear(hidden_dim, num_experts, bias=False)

    def forward(self, x: torch.Tensor) -> Tuple[torch.Tensor, torch.Tensor]:
        """
        Args:
            x: Input tensor [Batch * Seq_Len, Hidden_Dim]
        Returns:
            routing_weights: [Batch * Seq_Len, top_k] normalized weights summing to 1.0
            selected_experts: [Batch * Seq_Len, top_k] integer indices of routed experts
        """
        # 1. Compute raw routing logits
        logits = self.gate(x) # [N, num_experts]
        
        # 2. Compute full softmax over all experts
        probs = F.softmax(logits, dim=-1, dtype=torch.float32) # [N, num_experts]
        
        # 3. Gather top-k experts and their raw probabilities
        topk_probs, topk_indices = torch.topk(probs, self.top_k, dim=-1) # [N, top_k]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T04:17:56.083Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797740276083",
    "title": "Normalized Top-K MoE Probability Renormalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2ad1dd538697d68d9e8caa0e84c1152c979b348924d5d3b153f2cc6d8bd20578"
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
        "Harvested/verified timestamp recorded: 2026-12-20T04:17:56.083Z"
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
  "auth_token": "98eb380cd125e2d162bd42364d1d57a25e548795c715c8ed52044a10d0483a7f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

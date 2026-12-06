# Candidate Directive: [CD-Z2GP] MoE Independent Sigmoid Routing with Bias Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy-memory-30b-a3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T12:13:40.373Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy-memory-30b-a3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy-memory-30b-a3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T12:13:40.373Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy-memory-30b-a3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When training an MoE model with high expert capacity ($N \ge 64$), routers MUST compute raw routing scores via independently activated Sigmoid gates paired with per-expert learnable bias terms, normalized only after Top-K selection:
$$g_i = \frac{\sigma(W_i x + b_i)}{\sum_{j \in \text{TopK}} \sigma(W_j x + b_j)} \times \gamma$$
Routers MUST NOT use unbounded Softmax before selection if expert specialization balance is required across distinct domains.

**WHY**:
Standard Softmax couples routing logits across all $N$ experts. Under Softmax, a single high-magnitude logit reduces all other expert logits to zero, driving expert collapse. Independent Sigmoids evaluate each expert's relevance strictly on its own semantic merits. The learnable bias term ($b_i$) acts as a load-balancing lever that adjusts independently of token features.

**WHEN TO APPLY**:
MoE routing architectures in multi-task, long-horizon memory banks where heterogeneous knowledge types (e.g., Code, Chat, System State) must be partitioned across non-overlapping experts.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SigmoidBiasedMoERouter(nn.Module):
    def __init__(self, hidden_dim: int, num_experts: int, top_k: int, scaling_factor: float = 2.826):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.scaling_factor = scaling_factor
        
        self.gate_proj = nn.Linear(hidden_dim, num_experts, bias=False)
        self.expert_bias = nn.Parameter(torch.zeros(num_experts))

    def forward(self, hidden_states: torch.Tensor):
        # Shape: [batch * seq_len, hidden_dim]
        logits = self.gate_proj(hidden_states) + self.expert_bias
        
        # Independent activation per expert
        scores = torch.sigmoid(logits)
        
        # Select top-k experts based on sigmoid probabilities
        topk_scores, topk_indices = torch.topk(scores, self.top_k, dim=-1)
        
        # Normalize dynamically over selected top_k set
        denominator = topk_scores.sum(dim=-1, keepdim=True) + 1e-6
        routing_weights = (topk_scores / denominator) * self.scaling_factor
        
        return routing_weights, topk_indices
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Standard Softmax routing without bias in sparse 128-expert MoE
class BrokenSoftmaxRouter(nn.Module):
    def __init__(self, hidden_dim: int, num_experts: int, top_k: int):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T12:13:40.537Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796559220537",
    "title": "MoE Independent Sigmoid Routing with Bias Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-tencent-hy-memory-30b-a3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "52f1c29cb57802ce4cd3881bdbeccc14e4212b7294e99fd183a1194813e032f4"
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
        "Harvested/verified timestamp recorded: 2026-12-06T12:13:40.537Z"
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
  "auth_token": "0bacd9c7f91bd88155ef7a14e270ad13807ed24efa82d1f5579278cab1f0c6e3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

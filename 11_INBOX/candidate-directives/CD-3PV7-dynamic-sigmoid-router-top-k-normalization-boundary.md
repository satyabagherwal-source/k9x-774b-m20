# Candidate Directive: [CD-3PV7] Dynamic Sigmoid Router Top-K Normalization Boundary

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T20:04:11.654Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.1-preview-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T20:04:11.654Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When utilizing Sigmoid-based gating for Mixture of Experts (`scoring_func: "sigmoid"`) without softmax competition, routing probabilities across the selected top-$k$ experts MUST be explicitly renormalized (`norm_topk_prob: true`) and scaled by a calibrated routing scaling factor ($\gamma > 1.0$) prior to expert output reduction.

**WHY**:
Unlike Softmax, which enforces $\sum_{i} P_i = 1.0$, independent Sigmoid activation functions output probabilities in the range $(0, 1)$ without competition. When selecting the top-$k$ experts, the unnormalized sum $\sum_{j \in \text{top-k}} \sigma(g_j)$ fluctuates wildly based on token ambiguity. Failing to normalize this sum creates token-level hidden state variance shifts, leading to downstream layer norm saturation and NaN gradient propagation in deep architectures (45+ layers).

**WHEN TO APPLY**:
Any MoE layer utilizing `noaux_tc` (No-Auxiliary Loss Tensor Co-design) and sigmoid gating routing algorithms.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SigmoidTopKRouter(nn.Module):
    def __init__(
        self,
        hidden_size: int = 4096,
        n_routed_experts: int = 256,
        num_experts_per_tok: int = 8,
        routed_scaling_factor: float = 2.5,
        norm_topk_prob: bool = True
    ):
        super().__init__()
        self.num_experts_per_tok = num_experts_per_tok
        self.routed_scaling_factor = routed_scaling_factor
        self.norm_topk_prob = norm_topk_prob
        self.gate = nn.Linear(hidden_size, n_routed_experts, bias=False)

    def forward(self, hidden_states: torch.Tensor) -> Tuple[torch.Tensor, torch.Tensor]:
        # [Batch * Seq, Hidden]
        flat_hidden = hidden_states.view(-1, hidden_states.shape[-1])
        logits = self.gate(flat_hidden) # [N, 256]
        
        # 1. Independent Sigmoid Activation
        scores = torch.sigmoid(logits.float()) # Compute in FP32 for numerical stability
        
        # 2. Top-k Expert Selection
        topk_weights, topk_indices = torch.topk(scores, k=self.num_experts_per_tok, dim=-1)
        
        # 3. Mandatory Normalization Invariant
        if self.norm_topk_prob:
            denominator = topk_weights.sum(dim=-1, keepdim=True) + 1e-20
            topk_weights = (topk_weights / denominator) * self.routed_scaling_factor
        else:
            topk_weights = topk_weights * self.routed_scaling_factor
            
        return topk_weights.to(hidden_states.dtype), topk_indices

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T20:04:11.826Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796846651826",
    "title": "Dynamic Sigmoid Router Top-K Normalization Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0af58651fce6c46b88d6e53e0a315c5b483efd929eafdfa71eb4831a373cd32b"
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
        "Harvested/verified timestamp recorded: 2026-12-09T20:04:11.826Z"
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
  "auth_token": "ca22f15114641e5ecee9c616ea8397c2084c60f08a8ebdb92ce7d1ddf54f3d67"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

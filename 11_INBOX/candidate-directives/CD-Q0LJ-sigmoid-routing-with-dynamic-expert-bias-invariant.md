# Candidate Directive: [CD-Q0LJ] Sigmoid Routing with Dynamic Expert Bias Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-maxwell-model-maxwell-v1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T15:47:14.543Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-maxwell-model-maxwell-v1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T15:47:14.543Z`  
> **Learning ID**: `LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing auxiliary-loss-free Mixture of Experts (`router_aux_loss_coef: 0.0`), expert selection probabilities MUST be computed via independent element-wise Sigmoids over affinity logits rather than a global Softmax. Expert selection MUST evaluate top-$k$ over the affine sum $(s_{i} + b_{i})$, where $b_{i}$ is a dynamic, trainable/tracked bias vector updated to compensate for load imbalance, while token gate weights MUST be computed strictly from the unbiased affinity $s_i$.

**WHY**:
Softmax router competition forces a zero-sum game across experts, causing representation collapse where a small cluster of experts monopolize tokens. Adding an auxiliary loss penalizes model perplexity. Sigmoid gating isolates each expert's selection decision. The dynamic bias adjusts expert load without distorting the semantic routing weights passed into the expert computation.

**WHEN TO APPLY**:
In fine-grained MoE setups (large expert counts, e.g., $\ge 64$ experts, top-$k \ge 8$) operating with 0 auxiliary loss.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class AuxLossFreeSigmoidRouter(nn.Module):
    """
    Sigmoid-based MoE router with dynamic expert load bias correction.
    Maintains zero auxiliary loss while preventing expert starvation.
    """
    def __init__(self, hidden_size: int, num_experts: int = 256, top_k: int = 12):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.weight = nn.Parameter(torch.empty(num_experts, hidden_size))
        self.expert_bias = nn.Parameter(torch.zeros(num_experts))
        nn.init.normal_(self.weight, std=0.008)

    def forward(self, x: torch.Tensor):
        # x: [batch_size * seq_len, hidden_size]
        # Compute pure router affinity logits
        logits = F.linear(x, self.weight)  # [N, num_experts]
        
        # Selection is modulated by dynamic expert bias
        selection_scores = logits + self.expert_bias
        
        # Determine Top-K based on biased scores
        topk_indices = torch.topk(selection_scores, k=self.top_k, dim=-1).indices # [N, top_k]
        
        # Calculate gating weights via Sigmoid on ORIGINAL UNBIASED logits
        # Gather original logits corresponding to topk
        topk_logits = torch.gather(logits, -1, topk_indices)
        topk_weights = torch.sigmoid(topk_logits)
        
        # Normalize weights across selected top-k experts to conserve energy
        topk_weights = topk_weights / (topk_weights.sum(dim=-1, keepdim=True) + 1e-8)
        
        return topk_indices, topk_weights
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T15:47:14.695Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796399234695",
    "title": "Sigmoid Routing with Dynamic Expert Bias Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-maxwell-model-maxwell-v1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fa1ad566fde0ec5cccc19f0638ce46e883fe0f4388a363843ae8ad7cef44f272"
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
        "Harvested/verified timestamp recorded: 2026-12-04T15:47:14.695Z"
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
  "auth_token": "44d5f88e7c96b32f47fd8652d205997853e1f3e55ce3d37de91187254113a8ff"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

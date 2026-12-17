# Candidate Directive: [CD-6UNH] Auxiliary-Loss-Free MoE Router Sigmoid-with-Bias Equilibrium Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-maxwell-model-maxwell-v1-flash-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T11:28:06.894Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-maxwell-model-maxwell-v1-flash-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T11:28:06.894Z`  
> **Learning ID**: `LEARN-EVO-hf-maxwell-model-maxwell-v1-flash-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When training an MoE model with zero auxiliary load-balancing loss (`router_aux_loss_coef: 0.0`), token-to-expert routing MUST use unnormalized sigmoid gating paired with a running, dynamic expert bias vector $\mathbf{b} \in \mathbb{R}^E$ updated exclusively based on empirical expert capacity violations. The expert assignment MUST evaluate $\text{TopK}(\sigma(\mathbf{W}_r x + \mathbf{b}), k)$ where gradients are detached from $\mathbf{b}$ during backpropagation, and router probability weights applied to expert outputs MUST be normalized over the selected Top-$k$ subset only.

**WHY**:
Classical Softmax MoE routing forces competition between experts via normalization over the entire set ($E=256$). This introduces gradient cross-talk and requires auxiliary loss penalties that degrade model perplexity. Relying on zero auxiliary loss without dynamic bias causes catastrophic routing collapse, where 5% of experts receive 99% of tokens. Detached dynamic bias correction decouples token selection mechanics from parameter gradients, enforcing uniform hardware load balancing without distorting semantic feature learning.

**WHEN TO APPLY**:
All fine-grained MoE networks with total experts $E \ge 64$ and active routed experts $k \ge 4$ operating under high-throughput batching regimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class AuxiliaryLossFreeMoERouter(nn.Module):
    """
    Sigmoid-based MoE router with detached dynamic bias compensation.
    Guarantees load balancing without auxiliary loss penalties.
    """
    def __init__(self, hidden_size: int, num_experts: int = 256, top_k: int = 12):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.router_linear = nn.Linear(hidden_size, num_experts, bias=False)
        
        # Dynamic routing correction bias (Not updated by backprop!)
        self.register_buffer("expert_bias", torch.zeros(num_experts, dtype=torch.float32))

    def forward(self, hidden_states: torch.Tensor) -> Tuple[torch.Tensor, torch.Tensor]:
        """
        hidden_states: (batch_size * seq_len, hidden_size)
        Returns:
            routing_weights: (N, top_k) normalized weights
            selected_experts: (N, top_k) indices
        """
        # 1. Compute raw affinity logits: (N, E)
        logits = self.router_linear(hidden_states)
        
        # 2. Add detached dynamic bias for token selection routing only
        selection_scores = torch.sigmoid(logits.float()) + self.expert_bias.detach()
        
        # 3. Select Top-K experts based on biased scores
        _, selected_experts = torch.topk(selection_scores, k=self.top_k, dim=-1)
        
        # 4. Extract unbiased logits for selected experts and compute output scale
        # Gather original un-biased logits to prevent bias from corrupting downstream magnitudes
        gathered_logits = torch.gather(logits, -1, selected_experts)
        unnormalized_weights = torch.sigmoid(gathered_logits.float())

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T11:28:07.084Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797506887084",
    "title": "Auxiliary-Loss-Free MoE Router Sigmoid-with-Bias Equilibrium Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-maxwell-model-maxwell-v1-flash-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "98970b534b986e18d8b99cd865f8c5f1c2c8cc27bcb35b92f107b93e3ac02783"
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
        "Harvested/verified timestamp recorded: 2026-12-17T11:28:07.084Z"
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
  "auth_token": "f420ac921bf336cb65016e1faa52fa9c361ba859cd49249da5e9cc21ace9d527"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

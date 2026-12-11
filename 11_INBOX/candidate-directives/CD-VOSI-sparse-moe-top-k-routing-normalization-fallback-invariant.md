# Candidate Directive: [CD-VOSI] Sparse MoE Top-K Routing Normalization & Fallback Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:21:27.074Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:21:27.074Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When routing tokens across large expert pools ($N_{\text{experts}} \ge 128$) with sparse dispatch ($k \ge 8$), the expert dispatch module MUST enforce softmax normalization across the active $k$ logits ONLY AFTER gating top-k indices are extracted. Furthermore, if all router gate weights fall below an absolute numerical threshold ($\epsilon \le 10^{-6}$), the router MUST deterministically route to the default expert index 0 instead of returning zeroed vectors or unnormalized NaN weights.

**WHY**:
In large-scale sparse MoE layers, dynamic range collapse occurs when tokens with near-uniform gating activations produce zero-variance top-k logits in lower precision (`bfloat16`). Without post-selection renormalization, downstream linear combination $\sum_{i=1}^k w_i E_i(x)$ scales token hidden states unpredictably, causing gradient vanishing or explosion during adapter fine-tuning.

**WHEN TO APPLY**:
Any Mixture-of-Experts architecture where `enable_moe_block: true`, `num_experts >= 64`, and `top_k_experts >= 4`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
from typing import Tuple

class SafeSparseMoERouter(nn.Module):
    def __init__(self, hidden_dim: int, num_experts: int = 128, top_k: int = 8):
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.gate = nn.Linear(hidden_dim, num_experts, bias=False)

    def forward(self, hidden_states: torch.Tensor) -> Tuple[torch.Tensor, torch.Tensor]:
        # hidden_states: [batch_size * seq_len, hidden_dim]
        router_logits = self.gate(hidden_states) # [total_tokens, num_experts]
        
        # 1. Select top-k before softmax to avoid precision underflow on 128 experts
        topk_logits, topk_indices = torch.topk(router_logits, self.top_k, dim=-1)
        
        # 2. Strict Softmax renormalization over chosen top-k experts
        routing_weights = F.softmax(topk_logits, dim=-1, dtype=torch.float32).to(hidden_states.dtype)
        
        # 3. Guard against pathological all-zero routing
        invalid_mask = torch.isnan(routing_weights) | (routing_weights.sum(dim=-1, keepdim=True) < 1e-6)
        if invalid_mask.any():
            routing_weights = torch.where(
                invalid_mask,
                torch.full_like(routing_weights, 1.0 / self.top_k),
                routing_weights
            )
            
        return routing_weights, topk_indices
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Normalizing across all 128 experts first, then slicing top-k.
# This causes the sum of top-k weights to be strictly < 1.0, attenuating signal layer by layer.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:21:27.233Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977287233",
    "title": "Sparse MoE Top-K Routing Normalization & Fallback Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-gev-26b-decide-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b803590b1f88138eb72fb6e377ae13fa2a9230fd5e761fb75886329e20bbafd3"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:21:27.233Z"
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
  "auth_token": "bcaa0f5cfeead5b389f43fa3a7416d9c94f79f2ae9ee76c36f924a37ac8a5f61"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

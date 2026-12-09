# Candidate Directive: [CD-T33I] Sparse Indexing Boundary Alignment with Normalized Routing Probability

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigachat4-708b-a41b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T18:59:56.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigachat4-708b-a41b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigachat4-708b-a41b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T18:59:56.392Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigachat4-708b-a41b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching tokens across high-cardinality routed experts ($E = 256$) with grouped or sparse indexing (DSA top-$k$), the gating router MUST compute top-$k$ selection using float32 logits, apply softmax solely over the top-$k$ elements, and multiply the selected routing weights by an explicit scaling factor (`routed_scaling_factor: 2.5` in GigaChat 4) before accumulation. The router MUST normalize top-$k$ probabilities such that:
$$\sum_{j \in \text{TopK}} w_j = 1.0$$
prior to applying the scaling factor.

**WHY**:
Evaluating softmax over 256 experts directly in half-precision introduces rounding errors that sum to $< 0.96$ or $> 1.04$. If routing probabilities are unnormalized, token representations experience uneven gradient scaling, leading to "expert starvation" where 90% of tokens route to 4 "celebrity" experts, causing severe GPU worker imbalance. Multiplying by `routed_scaling_factor` (2.5) compensates for the signal attenuation caused by routing sparsity (dropping 248 out of 256 experts), preserving hidden representation variance across deep MoE layers.

**WHEN TO APPLY**:
Universal invariant for all MoE architectures utilizing large expert pools ($E \ge 64$, top-$k \le 8$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F


class RobustMoERouter(nn.Module):

    def __init__(
        self,
        hidden_size: int,
        n_routed_experts: int = 256,
        top_k: int = 8,
        routed_scaling_factor: float = 2.5,
        norm_topk_prob: bool = True,
    ):
        super().__init__()
        self.top_k = top_k
        self.n_routed_experts = n_routed_experts
        self.routed_scaling_factor = routed_scaling_factor
        self.norm_topk_prob = norm_topk_prob
        self.gate_proj = nn.Linear(hidden_size, n_routed_experts, bias=False)

    def forward(
        self, hidden_states: torch.Tensor
    ) -> tuple[torch.Tensor, torch.Tensor]:
        # hidden_states: [num_tokens, hidden_size]
        # Invariant 1: Gate computation upcast to float32 for stable top-k sorting
        router_logits = self.gate_proj(hidden_states).to(torch.float32)

        # Invariant 2: Find top-k expert indices
        topk_logits, topk_indices = torch.topk(
            router_logits, k=self.top_k, dim=-1
        )

        # Invariant 3: Compute softmax over top-k only
        topk_probs = F.softmax(topk_logits, dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T18:59:56.526Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796842796526",
    "title": "Sparse Indexing Boundary Alignment with Normalized Routing Probability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigachat4-708b-a41b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "832ec03c3f347b2c1ed403994851d3236d79d09096d12e4c73f2deaaeb8befa8"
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
        "Harvested/verified timestamp recorded: 2026-12-09T18:59:56.526Z"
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
  "auth_token": "c8edf617a4dab62a8b4a89e31d5f6e30c806fedccf768b0b783372bdacda2ed7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

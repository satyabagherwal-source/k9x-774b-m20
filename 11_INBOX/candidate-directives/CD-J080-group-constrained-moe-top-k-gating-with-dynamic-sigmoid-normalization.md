# Candidate Directive: [CD-J080] Group-Constrained MoE Top-K Gating with Dynamic Sigmoid Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-r1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T11:10:36.576Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-r1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T11:10:36.576Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching tokens across ultra-large expert pools ($N \ge 64$), routers MUST partition experts into disjoint affinity groups, select a subset of highest-scoring groups, and normalize only the surviving intra-group sigmoid logits. Routers MUST NOT use global unconstrained Softmax over the full expert dimension.

**WHY**:
Unconstrained Softmax across large expert pools ($N = 256$) suffers from severe gradient vanishing for mid-tier experts, forcing routing collapse onto a tiny subset of experts (over-specialization) or inducing excessive cross-node inter-process communication (all-to-all thrashing). Partitioning into $G$ groups and computing routing scores via independent sigmoid activations followed by group-level top-$k$ selection guarantees bounded communication overhead and prevents dominant experts from starving niche experts.

**WHEN TO APPLY**:
Apply in any distributed MoE inference or training engine where total routed experts $N \ge 64$, pipeline parallel/expert parallel ranks $> 1$, and GPU cluster interconnect bandwidth is a bottleneck.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupConstrainedNoAuxRouter(nn.Module):
    """
    Implements DeepSeek-V3/R1 group-limited top-k routing (`noaux_tc`).
    - Expert count: 256
    - Group count: 8 (32 experts per group)
    - Group selection: top-4 groups selected per token
    - Expert selection: top-2 experts selected per chosen group (total top-8)
    - Normalization: Sigmoid scoring followed by L1-normalization over top-k
    """
    def __init__(
        self,
        hidden_size: int = 7168,
        n_routed_experts: int = 256,
        n_group: int = 8,
        topk_group: int = 4,
        num_experts_per_tok: int = 8,
        routed_scaling_factor: float = 2.5
    ):
        super().__init__()
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.experts_per_group = n_routed_experts // n_group
        self.routed_scaling_factor = routed_scaling_factor
        
        # Router projection weights
        self.weight = nn.Parameter(torch.empty(n_routed_experts, hidden_size))
        # Learnable expert routing bias for auxiliary-loss-free balancing
        self.bias = nn.Parameter(torch.zeros(n_routed_experts))
        nn.init.kaiming_uniform_(self.weight, a=5**0.5)

    def forward(self, x: torch.Tensor):
        # x shape: [batch_size * seq_len, hidden_size]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:10:36.767Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283436767",
    "title": "Group-Constrained MoE Top-K Gating with Dynamic Sigmoid Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-r1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ba95749f1ea4f8b6340a39da483bbdc2add247541d6c028b6cdf6c0532a2416b"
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:10:36.767Z"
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
  "auth_token": "de63c6e81aaed18a526afc2d68e9960b4054a21516ca440af8c9677fe520a1e1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

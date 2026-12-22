# Candidate Directive: [CD-3874] Group-Limited Expert Routing Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-burner22-numbat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T17:51:33.742Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-burner22-numbat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-burner22-numbat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T17:51:33.742Z`  
> **Learning ID**: `LEARN-EVO-hf-burner22-numbat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In high-expert-count Mixture-of-Experts architectures ($N_{routed} \ge 256$), top-$k$ expert selection MUST partition the total expert pool into disjoint equal-sized groups and enforce a two-stage hierarchical selection: tokens first select at most $G_{topk}$ groups by aggregate group affinity, and only experts belonging to those selected groups can enter the final token-expert selection pool. The router logit calculations MUST be evaluated in `float32`, and the gating probabilities across the chosen $k$ experts MUST be explicitly normalized to sum to $1.0$.

**WHY**:
Selecting $k=48$ unconstrained experts across 1,224 targets across distributed nodes causes all-to-all communication crossbar collapse ($O(B \cdot S \cdot k)$ disparate memory transactions). Group-limiting restricts node-to-node communication volume to at most $G_{topk}=8$ distributed nodes/clusters per token. Evaluating router logits in lower precision (BF16/FP16) with 1,224 experts induces catastrophic vanishing gradients via the softmax/sigmoid tail, causing token drops and cluster-wide expert starvation.

**WHEN TO APPLY**:
Universal invariant for all sparse MoE deployments where total experts $E \ge 128$ and distributed expert parallelism spans multiple interconnect domains (PCIe/NVLink/Infiniband switches).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupLimitedMoERouter(nn.Module):
    def __init__(
        self,
        hidden_dim: int,
        n_routed_experts: int = 1224,
        n_group: int = 72,
        topk_group: int = 8,
        num_experts_per_tok: int = 48,
        norm_topk_prob: bool = True
    ):
        super().__init__()
        assert n_routed_experts % n_group == 0, "Experts must evenly divide across groups"
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.experts_per_group = n_routed_experts // n_group  # 17
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.norm_topk_prob = norm_topk_prob

        self.gate_weight = nn.Parameter(torch.empty(n_routed_experts, hidden_dim, dtype=torch.bfloat16))
        self.register_buffer(
            "e_score_correction_bias", 
            torch.zeros(n_routed_experts, dtype=torch.float32)
        )

    def forward(self, x: torch.Tensor):
        # x: [B * S, H]
        B_S, H = x.shape
        
        # 1. Router logits computed with router_dtype bfloat16, accumulated in float32
        logits = F.linear(x, self.gate_weight.to(x.dtype)).float()
        
        # 2. Add correction bias in float32 for load balancing
        scores = torch.sigmoid(logits) + self.e_score_correction_bias

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T17:51:33.951Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797961893951",
    "title": "Group-Limited Expert Routing Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-burner22-numbat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8d61876beeaf27bfe134d5e1a4ca9d8b99f4a65090092f24cf9947f9aa696617"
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
        "Harvested/verified timestamp recorded: 2026-12-22T17:51:33.951Z"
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
  "auth_token": "5036b5f217ad51bb81b67d5bda10c93bac13e1bad8d9425b4fa4c5a9497ce396"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

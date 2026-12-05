# Candidate Directive: [CD-L3MN] Auxiliary-Loss-Free Expert Gating with Sigmoid Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:59:11.020Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.0-29b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:59:11.020Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring top-k MoE routing without auxiliary load-balancing loss (`topk_method == "noaux_tc"`), routing logits MUST be evaluated via token-wise `sigmoid` activations instead of global softmax across the expert set, and normalized ONLY over the selected top-k slice (`norm_topk_prob == true`) with a dedicated affine scale factor (`routed_scaling_factor`). Unselected expert logits MUST NOT leak gradients into selected probability masses.

**WHY**:
Standard `softmax` routing across large expert sets ($n=64$) forces competitive inhibition: an update to a non-routed expert alters the gradient denominators for the active top-$k$ experts. In auxiliary-loss-free training, this coupling leads to expert collapse or chaotic load swings. Sigmoid routing decouples expert affinities into independent Bernoulli likelihoods. Normalizing only the top-k subset ensures $\sum_{e \in \text{top-k}} p_e = 1.0$ while preserving individual expert gradient autonomy, preventing routing starvation.

**WHEN TO APPLY**:
Sparse MoE networks with $\ge 32$ routed experts operating without auxiliary balance losses (e.g., DeepSeek-V2/V3, Xing4.0).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class NoAuxTopKGating(nn.Module):
    def __init__(
        self, 
        hidden_size: int, 
        n_routed_experts: int = 64, 
        top_k: int = 4, 
        routed_scaling_factor: float = 2.0,
        norm_topk_prob: bool = True
    ):
        super().__init__()
        self.n_routed_experts = n_routed_experts
        self.top_k = top_k
        self.routed_scaling_factor = routed_scaling_factor
        self.norm_topk_prob = norm_topk_prob
        self.gate_proj = nn.Linear(hidden_size, n_routed_experts, bias=False)

    def forward(self, x: torch.Tensor):
        # x: [B, S, D]
        logits = self.gate_proj(x) # [B, S, n_routed_experts]
        
        # Independent affinity scoring via Sigmoid
        scores = torch.sigmoid(logits)
        
        # Select top-k experts per token
        topk_scores, topk_indices = torch.topk(scores, self.top_k, dim=-1, sorted=True)
        
        if self.norm_topk_prob:
            # Denominator clamped with eps to avoid div-by-zero
            denom = topk_scores.sum(dim=-1, keepdim=True) + 1e-20
            topk_weights = (topk_scores / denom) * self.routed_scaling_factor
        else:
            topk_weights = topk_scores * self.routed_scaling_factor
            
        return topk_weights, topk_indices

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:59:11.135Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796461151135",
    "title": "Auxiliary-Loss-Free Expert Gating with Sigmoid Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "02895bbd6835be053a389024aa3b697ad7a73636267c4e84e178c4f01ff452b6"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:59:11.135Z"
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
  "auth_token": "f261e78b82a0ca89fff0f06baba068bef9f7ccd10922851c69401ebab02576c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

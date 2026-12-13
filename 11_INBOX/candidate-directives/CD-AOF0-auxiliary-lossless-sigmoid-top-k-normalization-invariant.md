# Candidate Directive: [CD-AOF0] Auxiliary-Lossless Sigmoid Top-K Normalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T11:24:24.561Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.0-29b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T11:24:24.561Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When utilizing Sigmoid-based gating for top-$k$ routing without auxiliary load-balancing loss (`scoring_func == "sigmoid"`, `topk_method == "noaux_tc"`), the router MUST compute top-$k$ selection across the raw sigmoid affinities, compute intermediate routing probabilities via token-level softmax or explicit normalization (`norm_topk_prob == True`), and scale the resulting dispatch weights by an explicit routing hyperparameter (`routed_scaling_factor`). The shared expert output MUST NOT be passed through the router gating; it MUST be added via a parallel, unrouted identity branch.

**WHY**:
Sigmoid scoring decouples expert selection from softmax competition, preventing routing collapse where dominant experts starve others early in training. However, because raw sigmoid outputs do not sum to 1 ($\sum \sigma(s_i) \neq 1$), failure to normalize selected top-$k$ probabilities causes unbounded dynamic scale variations at every layer. This degrades gradient flow. Furthermore, routing the shared expert through the top-k router defeats its architectural purpose: providing an invariant dense representation across all tokens.

**WHEN TO APPLY**:
All MoE gating networks implementing No-Auxiliary Loss (NoAux) routing schemes with sigmoid scoring functions and shared expert architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class NoAuxSigmoidMoERouter(nn.Module):
    def __init__(self, hidden_size: int, n_routed: int = 64, top_k: int = 4, 
                 norm_topk: bool = True, scaling_factor: float = 2.0):
        super().__init__()
        self.gate = nn.Linear(hidden_size, n_routed, bias=False)
        self.top_k = top_k
        self.norm_topk = norm_topk
        self.scaling_factor = scaling_factor

    def forward(self, x: torch.Tensor):
        # x: (B, S, D)
        logits = self.gate(x) # (B, S, n_routed)
        scores = torch.sigmoid(logits.float()) # Sigmoid activation
        
        # Select top-k experts per token
        topk_weights, topk_indices = torch.topk(scores, self.top_k, dim=-1)
        
        if self.norm_topk:
            # Re-normalize probabilities across the selected top-k
            topk_weights = topk_weights / (topk_weights.sum(dim=-1, keepdim=True) + 1e-12)
            
        # Apply routing scaling factor
        topk_weights = topk_weights * self.scaling_factor
        
        return topk_weights.to(x.dtype), topk_indices
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER use softmax prior to top-k selection when using sigmoid scoring,
# and NEVER omit the epsilon-protected normalization denominator.
def bad_router(x, gate, top_k):
    # Fails: Applies softmax instead of sigmoid, reintroducing gradient competition collapse.
    # Fails: Divides by sum without epsilon; tokens with zero-activations yield NaNs.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:24:24.731Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797161064731",
    "title": "Auxiliary-Lossless Sigmoid Top-K Normalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "511e1f9a057cfcd436c4b11b681eb746361dcd2edb350b0f7807cf13b2f56a90"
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:24:24.731Z"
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
  "auth_token": "6421f4254d0abc5473e41158885813fb52f657daab02725255161cb618afceb3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

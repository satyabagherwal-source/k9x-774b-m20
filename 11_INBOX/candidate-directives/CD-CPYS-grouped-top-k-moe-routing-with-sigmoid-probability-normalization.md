# Candidate Directive: [CD-CPYS] Grouped Top-K MoE Routing with Sigmoid Probability Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v3.2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T12:48:56.568Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v3.2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T12:48:56.568Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain M

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing high-capacity mixture-of-experts with grouped selection (`topk_group < n_group`), routers MUST compute affinity scores via per-expert Sigmoid gating rather than global Softmax, MUST enforce group-level isolation during selection, and MUST renormalize top-k probabilities to sum to 1 before multiplying by `routed_scaling_factor`. Routers MUST NOT apply Softmax across the global unpartitioned pool of $E$ experts.

**WHY**:
Global Softmax over hundreds of experts ($E=256$) produces vanishing gradients for non-top-k experts and enforces an artificial competitive negative-coupling across disjoint domains. Sigmoid scoring treats expert utility independently. Grouped selection ensures hardware-efficient routing across distributed nodes (limiting inter-node cross-bar all-to-all communication), while subsequent top-k probability normalization stabilizes post-gating gradient scale regardless of whether token affinity scores are uniformly high or low.

**WHEN TO APPLY**:
Mandatory for any MoE model where $N_{routed} \ge 64$ and $K_{active} \ge 4$, particularly when deployed across multi-node or multi-accelerator clusters utilizing group-based communication topologies.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GroupedSigmoidTopKRouter(nn.Module):
    """
    Implements DeepSeek-V3.2 'noaux_tc' MoE router invariant:
    Group-isolated selection, Sigmoid scoring, probability renormalization,
    and routing scaling factor.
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
        assert n_routed_experts % n_group == 0, "Experts must evenly divide across groups"
        self.n_routed_experts = n_routed_experts
        self.n_group = n_group
        self.experts_per_group = n_routed_experts // n_group
        self.topk_group = topk_group
        self.num_experts_per_tok = num_experts_per_tok
        self.routed_scaling_factor = routed_scaling_factor
        
        self.gate = nn.Linear(hidden_size, n_routed_experts, bias=False)

    def forward(self, hidden_states: torch.Tensor):
        # hidden_states: [B * S, hidden_size]
        logits = self.gate(hidden_states) # [N, n_routed_experts]
        scores = torch.sigmoid(logits)    # [N, n_routed_experts]
        
        N, E = scores.shape
        # Group scores: [N, n_group, experts_per_group]
        grouped_scores = scores.view(N, self.n_group, self.experts_per_group)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T12:48:56.691Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796388536691",
    "title": "Grouped Top-K MoE Routing with Sigmoid Probability Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-v3.2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ed27230bdcf56279335f0423a2e8497437a132d830cf4141856d1f9d0626e2c2"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T12:48:56.691Z"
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
  "auth_token": "6ba080def479096425738ac2d3f2c5edf02d23683d0a963080a1820b9452c62e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-WVK3] Isolated Shared Expert Normalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigachat4-37b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:15:27.724Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigachat4-37b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigachat4-37b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:15:27.724Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigachat4-37b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In high-count MoE architectures ($N_{\text{routed}} \ge 64$), the shared expert output MUST NOT be passed through the routing softmax gating function or modulated by routing scale factors (`routed_scaling_factor`), and routing probabilities MUST be normalized strictly over the selected $k$ routed experts (`norm_topk_prob: true`).

**WHY**:
Including shared experts within top-$k$ competitive routing degrades shared parameters into specialist experts, eliminating their role as an invariant base representation reservoir. Furthermore, if top-$k$ routing probabilities are not renormalized after gating selection ($\sum_{i=1}^k p_i = 1.0$), unselected expert probability mass leaks into magnitude attenuation, causing token-to-token variance collapse when combined with post-FFN `GatedNorm`.

**WHEN TO APPLY**:
All MoE decoders utilizing split routed/shared expert topologies (e.g., DeepSeek-MoE, GigaChat-MoE) executing in low-bitwidth (FP8/BF16) regimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class IsolatedSharedMoE(nn.Module):
    def __init__(
        self,
        hidden_size: int = 2560,
        moe_intermediate_size: int = 768,
        num_routed_experts: int = 192,
        num_shared_experts: int = 1,
        top_k: int = 8,
        routed_scaling_factor: float = 2.5,
        norm_topk_prob: bool = True
    ):
        super().__init__()
        self.num_routed_experts = num_routed_experts
        self.top_k = top_k
        self.routed_scaling_factor = routed_scaling_factor
        self.norm_topk_prob = norm_topk_prob
        
        # Router gate
        self.router = nn.Linear(hidden_size, num_routed_experts, bias=False)
        
        # Shared expert (evaluated unconditionally)
        self.shared_experts = nn.ModuleList([
            nn.Sequential(
                nn.Linear(hidden_size, moe_intermediate_size, bias=False),
                nn.SiLU(),
                nn.Linear(moe_intermediate_size, hidden_size, bias=False)
            ) for _ in range(num_shared_experts)
        ])
        
        # Routed experts
        self.routed_experts = nn.ModuleList([
            nn.Sequential(
                nn.Linear(hidden_size, moe_intermediate_size, bias=False),
                nn.SiLU(),

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:15:27.938Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791327938",
    "title": "Isolated Shared Expert Normalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigachat4-37b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1edf7b3e7b3db2e51212b63b2fcaf8261d9459db59d39bb3288cf95670173f6f"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:15:27.938Z"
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
  "auth_token": "079aa1dea6d6ed99aaab1998c506e441436d49eecf29c6f530d1049d0ca2455b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

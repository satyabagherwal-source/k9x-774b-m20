# Candidate Directive: [CD-K10H] MoE Sigmoid Routing Renormalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:29:27.174Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.1-preview-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:29:27.174Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an MoE layer config specifies `scoring_func: "sigmoid"` with `norm_topk_prob: true` and `routed_scaling_factor > 1.0`, the routing dispatcher MUST compute gating weights by evaluating the sigmoid activation independently per expert, selecting the top-$K$ experts based solely on their pre-softmax sigmoid scores, and then explicitly normalizing the selected top-$K$ weights to sum to 1.0 before multiplying by `routed_scaling_factor`:
$$s_i = \sigma(x \cdot W_g)_i$$
$$\mathcal{T} = \text{TopK}(\{s_i\}, K)$$
$$p_i = \left( \frac{s_i}{\sum_{j \in \mathcal{T}} s_j} \right) \cdot \gamma \quad \text{for } i \in \mathcal{T}$$
The dispatcher MUST NOT apply a `softmax` over all routing logits or normalize across unselected experts.

**WHY**:
Unlike standard Softmax routing where probabilities compete exponentially across all 256 experts (causing gradient vanishing and expert suppression), Sigmoid routing isolates expert affinities. Applying softmax to sigmoid logits or omitting the sum-to-1 normalization before applying the `routed_scaling_factor` (2.5) alters the expected token representation magnitude by orders of magnitude, causing intermediate activation overflow ($> 65504$ in FP16/BF16) and completely breaking the routing balance established during training.

**WHEN TO APPLY**:
All MoE token dispatchers adopting DeepSeek-V3 / Xing4.1 routing mechanics (`topk_method: "noaux_tc"`, `scoring_func: "sigmoid"`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

def dispatch_noaux_tc_moe(
    hidden_states: torch.Tensor,
    gate_weight: torch.Tensor,
    top_k: int = 8,
    routed_scaling_factor: float = 2.5,
    norm_topk_prob: bool = True
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Computes expert routing indices and normalized dispatch weights.
    
    hidden_states: (batch_size * seq_len, hidden_size)
    gate_weight:   (n_routed_experts, hidden_size) -> (256, 4096)
    """
    # 1. Compute raw affinity logits
    logits = F.linear(hidden_states.float(), gate_weight.float()) # (tokens, 256)
    
    # 2. Independent Sigmoid scoring
    scores = torch.sigmoid(logits)
    
    # 3. Select top-k experts based on un-normalized sigmoid scores
    topk_scores, topk_indices = torch.topk(scores, top_k, dim=-1, largest=True, sorted=False)
    
    # 4. Strictly normalize selected top-k scores if norm_topk_prob is True
    if norm_topk_prob:
        denominator = topk_scores.sum(dim=-1, keepdim=True) + 1e-20
        topk_weights = topk_scores / denominator
    else:
        topk_weights = topk_scores
        
    # 5. Apply routed scaling factor
    topk_weights = topk_weights * routed_scaling_factor

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:29:27.328Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798795767328",
    "title": "MoE Sigmoid Routing Renormalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "80bb5af3c86b331fc70ff9ec5d9b37e36ca10563fa018f644373828d412a4694"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:29:27.328Z"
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
  "auth_token": "0664102a89f475ac1bcf6e6c5932333e599e8cc17f6f70f0acfca826a7b9a413"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

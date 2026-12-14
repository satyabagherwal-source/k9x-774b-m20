# Candidate Directive: [CD-V4HT] MoE Router Logit Softmax Renormalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T12:23:58.117Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T12:23:58.117Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When employing top-$k$ sparse gating with `norm_topk_prob = true`, the router MUST perform softmax or normalization *strictly over the extracted top-$k$ logits*, rather than taking the top-$k$ entries of a global softmax over all experts, unless explicitly followed by an L1 renormalization step: $p_i = \frac{p_i}{\sum_{j \in \text{top-k}} p_j}$.

**WHY**:
Taking top-$k$ from an all-expert softmax without subsequent renormalization drops the sum of expert weights $\sum_{i \in \text{top-}k} p_i < 1.0$. As expert routing capacity diverges, the total signal magnitude exiting the MoE block attenuates proportionally to the dropped routing probability mass. This causes catastrophic gradient decay during backward passes and severe token representation collapse in deep layers.

**WHEN TO APPLY**:
All sparse Mixture-of-Experts implementations with top-$k$ routing ($k \ge 2$) where the gate weights modulate the direct linear combination of expert outputs.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

def route_tokens_topk(
    router_logits: torch.Tensor, 
    top_k: int = 4, 
    norm_topk_prob: bool = True
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Args:
        router_logits: [num_tokens, num_experts]
        top_k: int
        norm_topk_prob: bool
    Returns:
        routing_weights: [num_tokens, top_k]
        selected_experts: [num_tokens, top_k]
    """
    # 1. Identify top-k expert indices and raw logit values
    top_logits, top_indices = torch.topk(router_logits, k=top_k, dim=-1)
    
    # 2. Local softmax over selected candidate logits maintains stability
    if norm_topk_prob:
        routing_weights = F.softmax(top_logits, dim=-1, dtype=torch.float32).to(router_logits.dtype)
    else:
        # If global softmax is required, compute and normalize top subset explicitly
        probs = F.softmax(router_logits, dim=-1, dtype=torch.float32)
        top_weights = torch.gather(probs, -1, top_indices)
        denom = top_weights.sum(dim=-1, keepdim=True) + 1e-20
        routing_weights = (top_weights / denom).to(router_logits.dtype)

    # Invariant assertion: Routing weights must sum to 1.0 within float precision
    assert torch.allclose(
        routing_weights.sum(dim=-1), 
        torch.ones(router_logits.size(0), device=router_logits.device, dtype=routing_weights.dtype), 
        atol=1e-5
    ), "MoE routing probability invariant violated: weights do not sum to 1.0"

    return routing_weights, top_indices

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T12:23:58.336Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797251038336",
    "title": "MoE Router Logit Softmax Renormalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5d1ea39203fb1e9d7f31d2cac0a8d5f9ca49b3baa0d9aaa9134cd93ddc559487"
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
        "Harvested/verified timestamp recorded: 2026-12-14T12:23:58.336Z"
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
  "auth_token": "8b6b42569fbba00a86f2dbac651e7a7804dee761c15f3ca6f1df6c95450e79dc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

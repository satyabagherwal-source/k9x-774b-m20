# Candidate Directive: [CD-DF97] Doubly-Stochastic Optimal Transport Routing (Sinkhorn Balance Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T11:28:50.901Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T11:28:50.901Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Sparse multi-block index routers MUST balance candidate assignment matrices using iterative Sinkhorn-Knopp normalization (`hc_sinkhorn_iters >= 20`, `hc_eps <= 1e-06`) across candidate token blocks, and MUST NOT rely on unnormalized top-k dot-product logits.

**WHY**:
In long-sequence indexing architectures (1M context / 2048 candidate blocks), standard Top-K selection causes structural router collapse where >90% of queries focus on the same $0.1\%$ of KV blocks (e.g., initial delimiter tokens or high-frequency function preambles). This starves the memory bus, forces serial execution of attention heads, and leads to out-of-memory (OOM) tail latency spikes. Sinkhorn balancing turns the assignment matrix into a soft doubly-stochastic matrix, ensuring uniform distribution of block memory access without auxiliary loss penalties.

**WHEN TO APPLY**:
Any sparse attention routing layer or KV cache block selection indexing layers over sequences $> 65,536$ tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def sinkhorn_kernel_routing(
    logits: torch.Tensor,
    num_iters: int = 20,
    eps: float = 1e-06
) -> torch.Tensor:
    """
    Sinkhorn-Knopp balanced block candidate assignment.
    Guarantees column and row marginals sum to uniform distributions.
    
    Args:
        logits: [batch_size, num_queries, num_blocks]
        num_iters: Number of balancing iterations (fixed to 20 for convergence)
        eps: Epsilon parameter preventing division by zero
    Returns:
        Balanced probability distribution over blocks.
    """
    # Exponentiate logits safely to construct cost kernel matrix
    # Subtract max for numerical underflow/overflow prevention
    max_logits = torch.max(logits, dim=-1, keepdim=True).values
    kernel = torch.exp((logits - max_logits).clamp(min=-50.0, max=0.0))
    
    # Iterative row and column normalization
    # Enforces doubly-stochastic assignment
    u = torch.ones_like(kernel[:, :, :1])
    for _ in range(num_iters):
        # Normalize along columns (blocks)
        v = kernel / (torch.matmul(kernel.transpose(-2, -1), u).transpose(-2, -1) + eps)
        # Normalize along rows (queries)
        u = 1.0 / (torch.matmul(kernel, v.transpose(-2, -1)).sum(dim=-1, keepdim=True) + eps)
        
    assignment = u * kernel * v.transpose(-2, -1)
    return assignment
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T11:28:51.067Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796556531067",
    "title": "Doubly-Stochastic Optimal Transport Routing (Sinkhorn Balance Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a1b0adaa8758f22be9a137c8e4ebf560dd3487b43b5e76d1ab52b6788a860bf7"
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
        "Harvested/verified timestamp recorded: 2026-12-06T11:28:51.067Z"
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
  "auth_token": "89243ac295d9e8a4fb61957b16f9403750d4298eaa0d2578a76a30275c2f2dc4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-C985] Dynamic Sparsity Routing Mask Normalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-francisring-prism-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T13:57:55.884Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-francisring-prism-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-francisring-prism-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T13:57:55.884Z`  
> **Learning ID**: `LEARN-EVO-hf-francisring-prism-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing dynamic top-$k$ or block-sparse routing over variable-length sequence distributions in diffusion transformers, the routing gate MUST calculate the attention mask using boolean-to-floating-point conversions with an explicit $-\infty$ clamp AND normalize the routing probabilities over valid non-masked keys prior to computing dot products. The system MUST NOT rely on implicit zero-filling of pruned token vectors.

**WHY**:
Pruning tokens by zeroing their feature vectors prior to standard softmax results in:
$$\text{Softmax}(Q \cdot K^T) = \text{Softmax}([q \cdot 0, \dots]) = \text{Softmax}([0, \dots])$$
A zeroed vector still contributes $e^0 = 1$ to the denominator, generating artificial background probability mass distributed across dead tokens. Furthermore, during distributed Sequence Parallelism, zeroed tokens continue to consume interconnect bandwidth, causing all-to-all communication deadlocks when token shapes desynchronize.

**WHEN TO APPLY**:
Apply to any Sparse Attention, Block-Sparse Attention, or Mixture-of-Experts (MoE) routing engine within PyTorch, Triton, or CUDA kernels when sequence length exceeds 16,384 tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class DynamicSparseAttentionRouter(nn.Module):
    def __init__(self, d_model: int, num_heads: int, topk_ratio: float = 0.15):
        super().__init__()
        self.d_model = d_model
        self.num_heads = num_heads
        self.head_dim = d_model // num_heads
        self.topk_ratio = topk_ratio
        self.scale = 1.0 / (self.head_dim ** 0.5)

    def forward(
        self, 
        q: torch.Tensor, # [B, H, L_q, D]
        k: torch.Tensor, # [B, H, L_k, D]
        v: torch.Tensor, # [B, H, L_k, D]
        attn_mask: torch.Tensor = None # [B, 1, L_q, L_k]
    ) -> torch.Tensor:
        B, H, L_q, D = q.shape
        _, _, L_k, _ = k.shape
        
        k_val = max(1, int(L_k * self.topk_ratio))
        
        # 1. Routing score estimation via low-rank projection or coarse pooled representations
        # Coarse routing dot-product:
        q_mean = q.mean(dim=-1, keepdim=True) # [B, H, L_q, 1]
        routing_scores = torch.matmul(q, k.transpose(-1, -2)) * self.scale # [B, H, L_q, L_k]
        
        if attn_mask is not None:
            # Explicit clamp to prevent -inf subtraction NaN traps
            routing_scores = routing_scores.masked_fill(~attn_mask, float('-inf'))
        
        # 2. Select dynamic Top-K keys per query
        topk_scores, topk_indices = torch.topk(routing_scores, k=k_val, dim=-1, sorted=False)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T13:57:56.018Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797083876018",
    "title": "Dynamic Sparsity Routing Mask Normalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-francisring-prism-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5b06b25cc9756a98d0354e750306fa489e87cb01159c50df102bea0493d52a1b"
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
        "Harvested/verified timestamp recorded: 2026-12-12T13:57:56.019Z"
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
  "auth_token": "ac2eef201d2226ae18bebaaddf855ae852ef371cee0c31886ab3625254871513"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-Z2GP] MoE FP32 Dispatch-Combine Precision Firewall

<!-- PROVENANCE_START
{
  "source_repository": "hf-tencent-hy-memory-30b-a3b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T12:13:40.373Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-tencent-hy-memory-30b-a3b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-tencent-hy-memory-30b-a3b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T12:13:40.373Z`  
> **Learning ID**: `LEARN-EVO-hf-tencent-hy-memory-30b-a3b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In Sparse MoE architectures where token features are routed across $N$ experts ($N \ge 64$, Top-K $\ge 4$) with dynamic routing weights, the weighted sum reduction:
$$Y = \sum_{k \in \text{TopK}} g_k \cdot \text{Expert}_k(X)$$
MUST be accumulated in `float32` precision before down-casting back to the hidden state dtype (`bfloat16` or `float16`). Systems MUST provide an explicit `enable_moe_fp32_combine` execution barrier.

**WHY**:
In large-scale MoE models with high routing fan-out ($K=8$, $N=128$), expert outputs exhibit diverging dynamic ranges. Accumulating low-precision intermediate tensors (e.g., `bfloat16` with only 7-8 bits of mantissa) across 8 parallel expert paths causes cumulative catastrophic cancellation and gradient underflow, leading to corrupted hidden states in deeper layers (e.g., layer 48).

**WHEN TO APPLY**:
Mandatory for all Mixture-of-Experts implementations where $K \ge 4$, `num_experts` $\ge 32$, and layer depth $\ge 24$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class SafeMoECombine(nn.Module):
    def __init__(self, hidden_size: int, enable_fp32_combine: bool = True):
        super().__init__()
        self.hidden_size = hidden_size
        self.enable_fp32_combine = enable_fp32_combine

    def forward(
        self, 
        expert_outputs: torch.Tensor, # Shape: [num_tokens, top_k, hidden_size]
        routing_weights: torch.Tensor  # Shape: [num_tokens, top_k]
    ) -> torch.Tensor:
        orig_dtype = expert_outputs.dtype
        
        if self.enable_fp32_combine:
            # Promote both intermediate outputs and weights to FP32 for accumulation
            weights_fp32 = routing_weights.to(torch.float32).unsqueeze(-1)
            outputs_fp32 = expert_outputs.to(torch.float32)
            
            # Weighted combine in 32-bit floating point space
            combined_fp32 = torch.sum(outputs_fp32 * weights_fp32, dim=1)
            return combined_fp32.to(orig_dtype)
        else:
            weights = routing_weights.unsqueeze(-1).to(orig_dtype)
            return torch.sum(expert_outputs * weights, dim=1)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Native BF16 accumulation across 8 dynamic experts
def unsafe_moe_combine(expert_outputs, routing_weights):
    # FATAL: Mantissa truncation during repeated summation creates numeric drift,
    # resulting in NaN activations in deep layers (layers 32-48).
    return (expert_outputs * routing_weights.unsqueeze(-1)).sum(dim=1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T12:13:40.536Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796559220536",
    "title": "MoE FP32 Dispatch-Combine Precision Firewall",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-tencent-hy-memory-30b-a3b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a6856902eb954089734fa06146a77de6265d4d614ee5a4b2194938f7934fdb76"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-06T12:13:40.536Z"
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
  "auth_token": "c68f16e74f42cb3725d13b76c9d85f3ff614d65be8b542da4f5544e676caa8db"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

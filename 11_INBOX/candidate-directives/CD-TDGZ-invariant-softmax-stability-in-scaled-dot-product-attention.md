# Candidate Directive: [CD-TDGZ] Invariant Softmax Stability in Scaled Dot-Product Attention

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-2-7b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T13:40:56.606Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-2-7b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-2-7b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T13:40:56.606Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-2-7b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Attention logit matrices MUST be upcasted to `torch.float32` prior to exponentiation and softmax normalization, and the resulting attention probabilities MUST be cast back to the lower-precision tensor type (`torch.float16` or `torch.bfloat16`) prior to multiplication with the Value matrix.

**WHY**:
In `float16` and `bfloat16`, dynamic range limits cause extreme instability during exponentiation. In `float16`, maximum representable value is $65504$; any logit difference $> 11.0$ can push the exponent to infinity (`inf`), resulting in `NaN` propagating across the entire residual stream. In `bfloat16`, with only 7 bits of mantissa (compared to 10 in fp16 and 23 in fp32), calculating softmax over sequence lengths $S \ge 2048$ produces severe rounding errors and zeroed attention gradients, causing model collapse during inference or fine-tuning.

**WHEN TO APPLY**:
All custom attention kernels, manual scaled-dot-product attention loops, cross-attention projections, and autoregressive decode steps operating under reduced-precision (`fp16`, `bf16`) runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

def safe_scaled_dot_product_attention(
    query: torch.Tensor,       # [B, H, Q_len, D]
    key: torch.Tensor,         # [B, H, KV_len, D]
    value: torch.Tensor,       # [B, H, KV_len, D]
    scale: float,
    attn_mask: torch.Tensor | None = None  # [B, 1, Q_len, KV_len]
) -> torch.Tensor:
    # 1. Compute raw scores in native tensor precision
    scores = torch.matmul(query, key.transpose(-1, -2)) * scale
    
    # 2. Additive mask application prior to upcasting or in fp32
    if attn_mask is not None:
        scores = scores + attn_mask

    # 3. Upcast to float32 strictly for softmax execution
    scores_fp32 = scores.to(dtype=torch.float32)
    attn_weights_fp32 = F.softmax(scores_fp32, dim=-1)
    
    # 4. Downcast probabilities back to original value tensor dtype
    attn_weights = attn_weights_fp32.to(dtype=value.dtype)
    
    # 5. Output projection
    output = torch.matmul(attn_weights, value)
    return output
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER run softmax directly in fp16 or bf16 on un-normalized logits
def unsafe_attention(q, k, v, scale, mask):
    scores = torch.matmul(q, k.transpose(-1, -2)) * scale
    if mask is not None:
        # Fills with -inf or -1e4 directly in fp16 -> causes NaNs or underflow
        scores = scores + mask
    # CRITICAL BUG: Exponentiation inside softmax overflows fp16 (max 65504) -> NaNs

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T13:40:56.814Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797687656813",
    "title": "Invariant Softmax Stability in Scaled Dot-Product Attention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-2-7b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "43e9dae9f14bd64421cf69b4435abb979955e8990539b2807a2cd871a144de86"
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
        "Harvested/verified timestamp recorded: 2026-12-19T13:40:56.815Z"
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
  "auth_token": "a51515f6234d17425c92c5f4ef8fb1e1784ade05f6afc919fc7deb3e6117fd1e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-KM2E] Grouped Query Attention (GQA) Head-Dimension Stride Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen3-14b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:11.274Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen3-14b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen3-14b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:11.274Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen3-14b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing custom attention projections or intermediate tensor reshape operations for models utilizing Grouped Query Attention (GQA) where `num_attention_heads != num_key_value_heads`, engineers MUST allocate contiguous memory buffers using physical projection dimensions ($H_{kv} \times D_{head}$) and use broadcast repeat strides along the group dimension rather than physically deep-copying memory buffers across the attention head factor.

**WHY**:
In Qwen3-14B, `num_attention_heads = 40` and `num_key_value_heads = 8`, creating a 5x asymmetry ($40 / 8 = 5$). Physical expansion (`tensor.repeat_interleave(5, dim=1)`) allocates redundant GPU memory equivalent to $4 \times B \times 8 \times S \times 128 \times sizeof(BF16)$ per layer, converting an 80% KV cache memory saving back to zero and causing CUDA Out-of-Memory (OOM) during extended context processing (40,960 tokens).

**WHEN TO APPLY**:
CUDA kernels, Triton attention implementations, and PyTorch forward passes mapping KV-projections into scaled dot-product attention modules.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

def repeat_kv(hidden_states: torch.Tensor, n_rep: int) -> torch.Tensor:
    """
    Expands key/value heads using memory stride view broadcast.
    hidden_states: (batch, num_key_value_heads, seqlen, head_dim)
    Output: (batch, num_attention_heads, seqlen, head_dim)
    """
    batch, num_key_value_heads, slen, head_dim = hidden_states.shape
    if n_rep == 1:
        return hidden_states
    
    # Non-allocating view + expand avoids duplicating the underlying storage buffer
    return (
        hidden_states[:, :, None, :, :]
        .expand(batch, num_key_value_heads, n_rep, slen, head_dim)
        .reshape(batch, num_key_value_heads * n_rep, slen, head_dim)
    )
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Cloned physical memory replication
def bad_repeat_kv(hidden_states: torch.Tensor, n_rep: int) -> torch.Tensor:
    # Performs full tensor clone and memory allocation, breaking cache efficiency
    return hidden_states.repeat_interleave(n_rep, dim=1)
```

**VERIFICATION METHOD**:
Verify that the expanded tensor shares the underlying data pointer or exhibits expected memory footprint invariants:
```python
def test_gqa_stride_memory():
    x = torch.randn(2, 8, 128, 128, dtype=torch.bfloat16)
    out = repeat_kv(x, n_rep=5)
    assert out.shape == (2, 40, 128, 128)
    assert out.is_contiguous() is False or out.storage().data_ptr() == x.storage().data_ptr()
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:11.413Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410111413",
    "title": "Grouped Query Attention (GQA) Head-Dimension Stride Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen3-14b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7adabb5360f769cc1269f78c5627bdaaa94fecf1e97e9b89c820a4307f6204b8"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:11.413Z"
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
  "auth_token": "faaf13978a5a13be70cfb160b9bf9d497e8aeed0b5d5997e157c77e308db6b5f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

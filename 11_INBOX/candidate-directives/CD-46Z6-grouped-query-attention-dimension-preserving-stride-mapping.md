# Candidate Directive: [CD-46Z6] Grouped-Query Attention Dimension-Preserving Stride Mapping

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-meta-llama-3-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T11:29:23.367Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-meta-llama-3-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-meta-llama-3-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T11:29:23.367Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-meta-llama-3-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When expanding Key-Value attention projections across grouped queries ($N_{heads\_q} \ne N_{heads\_kv}$), systems MUST use stride-aware zero-copy memory views (`torch.repeat_interleave` or broadcast views) over the KV head dimension and MUST NOT perform physical memory flattening or dimensional permutes prior to head replication.

**WHY**:
Llama 3 8B enforces 32 Query heads and 8 Key-Value heads (group ratio = 4). Performing eager tensor copies or non-strided transpositions before expanding heads disrupts continuous memory alignment in CUDA caches, degrades FlashAttention kernel launch parameters, and causes catastrophic shape divergence in the Scaled Dot-Product Attention (SDPA) calculation, resulting in runtime CUDA illegal memory access or matrix dimension mismatch faults.

**WHEN TO APPLY**:
Every custom attention mechanism, quantization kernel (AWQ, GPTQ, GGUF), or CPU/GPU fallback runtime implementing GQA.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def expand_kv_heads(x: torch.Tensor, n_rep: int) -> torch.Tensor:
    """
    Expands Key/Value heads using contiguous stride views.
    Input Shape: (batch_size, seq_len, num_kv_heads, head_dim)
    Output Shape: (batch_size, seq_len, num_query_heads, head_dim)
    """
    batch_size, seq_len, num_kv_heads, head_dim = x.shape
    if n_rep == 1:
        return x
    
    # Zero-copy view expansion followed by continuous reshape
    return (
        x[:, :, :, None, :]
        .expand(batch_size, seq_len, num_kv_heads, n_rep, head_dim)
        .reshape(batch_size, seq_len, num_kv_heads * n_rep, head_dim)
    )
```

**NEGATIVE CONSTRAINT**:
```python
# FAILS: Unaligned memory copies, high memory overhead, broken batch strides
def bad_repeat_kv(x: torch.Tensor, n_rep: int) -> torch.Tensor:
    # BUG: Eager concatenation creates fragmented allocations on GPU
    # and corrupts stride ordering required by optimized attention kernels.
    return torch.cat([x] * n_rep, dim=-1)
```

**VERIFICATION METHOD**:
Assert memory address contiguousness and shape preservation under SDPA:
```python
def test_gqa_stride_correctness():
    bs, seq, n_kv, h_dim, n_rep = 2, 64, 8, 128, 4
    kv_tensor = torch.randn(bs, seq, n_kv, h_dim, device="cpu")
    expanded = expand_kv_heads(kv_tensor, n_rep)
    assert expanded.shape == (bs, seq, 32, h_dim)
    assert expanded.is_contiguous() is True

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:29:23.538Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797679763538",
    "title": "Grouped-Query Attention Dimension-Preserving Stride Mapping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-meta-llama-3-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "edf3dcbee1da20f944a491d48bbb3d7a44b28d96e936aca4ed166c85ab57fd57"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:29:23.538Z"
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
  "auth_token": "becc3ba0e2073a1b30b571b53b97c43176c959b2b363dad09099cb0cb372cf8e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

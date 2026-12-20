# Candidate Directive: [CD-32DT] Strict KV-Cache Stride Invariant for Extreme Grouped-Query Attention (GQA)

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T11:16:11.118Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T11:16:11.118Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When the Query-to-KeyValue head ratio exceeds 8:1 (e.g., 16:1 with 32 Q heads and 2 KV heads), the inference engine MUST maintain separate continuous memory strides for the KV buffer and MUST NOT broadcast or repeat KV heads in global GPU VRAM prior to the attention kernel. Head replication MUST occur strictly inside shared memory or registers within the flash-attention kernel.

**WHY**:
In 16:1 GQA with 52 layers and 1M context, materializing repeated KV heads ($2 \to 32$) in VRAM expands the KV cache memory footprint from 8.32 GB to 133.12 GB (assuming FP16), exceeding all single-GPU physical limits. Furthermore, naive broadcasting before kernel launch introduces severe memory bandwidth saturation ($O(B \times H_Q \times L \times D)$ memory reads instead of $O(B \times H_{KV} \times L \times D)$).

**WHEN TO APPLY**:
All memory allocation, tensor descriptor setup, and kernel dispatch logic for models where $N_{\text{head\_q}} / N_{\text{head\_kv}} \ge 8$.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// KV-Cache allocation and Flash-Attention dispatch configuration
void configure_gqa_kv_strides(
    struct kv_cache_layer* cache,
    const int32_t n_head_q,
    const int32_t n_head_kv,
    const int32_t head_dim,
    const int32_t max_seq_len)
{
    assert(n_head_q % n_head_kv == 0);
    const int32_t gqa_ratio = n_head_q / n_head_kv; // 32 / 2 = 16

    // Allocate STRICTLY for n_head_kv. Zero broadcast in physical storage.
    cache->k_stride_head = head_dim * sizeof(uint16_t); // FP16
    cache->k_stride_seq  = n_head_kv * cache->k_stride_head;
    
    // Total layer storage footprint per token: n_head_kv * head_dim * 2 bytes * 2 (K and V)
    const size_t bytes_per_token = (size_t)n_head_kv * head_dim * 2 * sizeof(uint16_t);
    cache->buffer_size = bytes_per_token * max_seq_len;
    
    // Kernel dispatch passes gqa_ratio to instruction registers:
    // The CUDA/Metal kernel performs online tiling:
    // head_kv_idx = head_q_idx / gqa_ratio;
}
```

**NEGATIVE CONSTRAINT**:
```c
// ANTI-PATTERN: Materializing tiled KV cache tensors in VRAM
struct ggml_tensor* bad_kv_setup(struct ggml_context* ctx, struct ggml_tensor* k_raw, int gqa_ratio) {
    // FATAL: ggml_repeat causes physical allocation and memory replication in VRAM,
    // immediately triggering OOM on 1M token contexts.
    return ggml_repeat(ctx, k_raw, ggml_new_tensor_4d(ctx, GGML_TYPE_F16, 128, 32, seq_len, batch));
}
```

**VERIFICATION METHOD**:
Enforce KV memory budget validation:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:16:11.344Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765371344",
    "title": "Strict KV-Cache Stride Invariant for Extreme Grouped-Query Attention (GQA)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "009e4db8e1fc6de9cf214442540f3e1540efb7576273f91d2ccf2ebb8836c2a0"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:16:11.344Z"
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
  "auth_token": "cd0dcf6a28154dc814e35848ea712705ab610e42cd4deeac57c53cdaa6fb0aaf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-M2I8] Context Length Projection Parity Invariant under Hybrid Attention

<!-- PROVENANCE_START
{
  "source_repository": "hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:56.574Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:56.574Z`  
> **Learning ID**: `LEARN-EVO-hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running multi-hundred-thousand context windows ($\ge 128\text{K}$) with mixed hybrid-attention architectures (e.g., linear recurrence heads interleaved with softmax attention heads), KV-cache allocation subsystems MUST decouple state allocation schemes:
1. Linear attention recurrent states MUST be maintained in fixed-size, ring-buffered state matrices ($O(1)$ memory relative to sequence length $L$).
2. Softmax attention KV matrices MUST utilize strict paged virtual memory chunking (e.g., PagedAttention) with token indices masked dynamically past the sequence limit.
3. Quantization scales for attention projection heads MUST NOT share scales with recurrent decay parameters or linear state transition vectors.

**WHY**:
Linear attention layers maintain recurrent memory tensors across context tokens. Conflating recurrent state allocation with standard quadratic KV token caches results in catastrophic memory leaks ($O(N)$ growth applied to recurrent state buffers) and precision collapse if linear dynamic scaling vectors are quantized down to ternary precision alongside static linear weight tensors.

**WHEN TO APPLY**:
Models with hybrid architectural layers (e.g., Qwen3.8, Hawk/Griffin, Mamba-Transformer hybrids, Jamba) deployed in edge inference frameworks (`llama.cpp`, `MLX`).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Architectural decoupling of KV-Cache for Hybrid Linear Attention
struct HybridAttentionLayerState {
    // Recurrent state: constant memory allocation regardless of context size (e.g. 262k)
    // Dimension: [batch_size, num_linear_heads, state_dim_k, state_dim_v]
    float* recurrent_state; 
    size_t recurrent_state_bytes;

    // Softmax KV-cache: paged block allocation, grows with sequence length
    struct PagedKVCache {
        int32_t** page_table;
        size_t block_size;
        size_t allocated_pages;
    } softmax_kv;

    bool is_linear_attention_layer;
};

void allocate_hybrid_layer_state(HybridAttentionLayerState& state, 
                                 bool is_linear, 
                                 size_t max_seq_len, 
                                 size_t d_k, 
                                 size_t d_v) {
    state.is_linear_attention_layer = is_linear;
    
    if (is_linear) {
        // O(1) allocation: Independent of max_seq_len!
        state.recurrent_state_bytes = d_k * d_v * sizeof(float);
        state.recurrent_state = (float*)aligned_alloc(64, state.recurrent_state_bytes);
        memset(state.recurrent_state, 0, state.recurrent_state_bytes);
        state.softmax_kv.page_table = nullptr;
    } else {
        // Paged quadratic cache initialized for softmax layer
        state.recurrent_state = nullptr;
        state.recurrent_state_bytes = 0;
        initialize_paged_kv_cache(&state.softmax_kv, max_seq_len);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:56.719Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459516719",
    "title": "Context Length Projection Parity Invariant under Hybrid Attention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-prism-ml-ternary-bonsai-2-27b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "682684430407464055e35492ce01b1d3eac74508c8df8b0fc1abb85bcf016730"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:56.719Z"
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
  "auth_token": "3690d4c01cf6ba62d3af38cf5efd8f045a9ff724daa7251c4873e65e99270406"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

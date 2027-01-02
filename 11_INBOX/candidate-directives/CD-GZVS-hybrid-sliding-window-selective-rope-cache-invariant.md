# Candidate Directive: [CD-GZVS] Hybrid Sliding-Window Selective RoPE Cache Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T12:02:43.788Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T12:02:43.788Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid attention topologies interleaving sliding-window attention ($W$) with global attention, the inference runtime MUST maintain decoupled KV-cache indexing: local attention layers MUST use cyclic ring buffers capped at $W$ slots with token-relative RoPE shifts ($\text{pos} \pmod W$ or absolute $\text{pos}$ bounded by RoPE $\theta$), whereas global layers MUST NEVER purge historic keys/values and MUST suppress RoPE phase rotation if flagged as local-only.

**WHY**:
Applying standard global RoPE $(\theta = 500{,}000)$ across all 52 layers corrupts global associative recall on layers where positional embeddings were omitted during pre-training. Conversely, failing to truncate KV tensors on local layers causes $O(N)$ memory growth instead of $O(W)$, exhausting VRAM during long-context processing ($1\text{M}+$ tokens) and causing CUDA out-of-memory panics.

**WHEN TO APPLY**:
In all causal transformer inference runtimes (C++, Rust, CUDA, Triton) implementing mixed-attention patterns (e.g., `[Local, Local, Local, Global]`) with non-uniform RoPE configurations.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Production C++ Tensor/KV Management Engine for Hybrid Attention
#include <cstdint>
#include <stdexcept>
#include <vector>

enum class LayerAttentionType {
    LOCAL_SLIDING_WINDOW,
    GLOBAL_FULL_CONTEXT
};

struct LayerConfig {
    LayerAttentionType type;
    uint32_t window_size;
    float rope_theta;
    bool enable_rope;
};

class HybridKVCacheManager {
private:
    const uint32_t total_layers_;
    const uint32_t head_dim_;
    const uint32_t n_kv_heads_;
    std::vector<LayerConfig> layer_configs_;
    
public:
    HybridKVCacheManager(uint32_t total_layers, uint32_t head_dim, uint32_t n_kv_heads)
        : total_layers_(total_layers), head_dim_(head_dim), n_kv_heads_(n_kv_heads) {
        layer_configs_.reserve(total_layers_);
        for (uint32_t i = 0; i < total_layers_; ++i) {
            if ((i % 4) == 3) {
                // Every 4th layer is Global Attention with RoPE disabled
                layer_configs_.push_back({LayerAttentionType::GLOBAL_FULL_CONTEXT, 0, 0.0f, false});
            } else {
                // 3 Local layers with Sliding Window W=2048 and RoPE theta=500000
                layer_configs_.push_back({LayerAttentionType::LOCAL_SLIDING_WINDOW, 2048, 500000.0f, true});
            }
        }
    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T12:02:44.004Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798891364004",
    "title": "Hybrid Sliding-Window Selective RoPE Cache Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "de666404545dbe94d7d8432f7c9bb4d7f7ab637467d0d7611666553e21ffda92"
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
        "Harvested/verified timestamp recorded: 2027-01-02T12:02:44.005Z"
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
  "auth_token": "a10504afa19b60146297cde134d07697efff10071a7a63415d026a5a70ef9928"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

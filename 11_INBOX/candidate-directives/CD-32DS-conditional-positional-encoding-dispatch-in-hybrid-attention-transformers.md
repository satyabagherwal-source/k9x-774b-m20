# Candidate Directive: [CD-32DS] Conditional Positional Encoding Dispatch in Hybrid Attention Transformers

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
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid local/global transformer backbones, the inference runtime MUST conditionally dispatch Rotary Position Embeddings (RoPE) based on explicit layer-index modulo invariants. Global full-context layers MUST NOT execute positional rotation kernels when RoPE is architecturally scoped to local sliding windows.

**WHY**:
Applying RoPE rotations universally across all layers in a hybrid model destroys cross-window associative retrieval in global layers. In the Muse-Glimmer architecture, local sliding windows rely on $\theta = 500,000$ to maintain relative positions within a 2048-token neighborhood, whereas global layers utilize absolute relative position bias or learned position manifolds. Executing RoPE on global layers rotates token queries and keys through high-frequency phases, causing severe perplexity spikes ($PPL > 10^4$) and context collapse beyond the sliding-window boundary.

**WHEN TO APPLY**:
In any transformer runtime (C++, CUDA, Metal, PyTorch) loading architectures with repeating $[L, L, \dots, G]$ attention schemes (e.g., Muse-Glimmer, Gemma-2 hybrid variants).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Production C++ GGUF tensor computation graph construction
struct ggml_tensor* build_hybrid_attention_layer(
    struct ggml_context* ctx,
    struct ggml_tensor* cur_q,
    struct ggml_tensor* cur_k,
    const int32_t layer_idx,
    const int32_t sliding_window_size,
    const float rope_theta,
    struct ggml_tensor* pos_tensor) 
{
    const bool is_global_layer = ((layer_idx + 1) % 4 == 0);

    if (!is_global_layer) {
        // Enforce Local RoPE: Rotate Q and K within sliding window horizon
        cur_q = ggml_rope_ext(
            ctx, cur_q, pos_tensor, nullptr,
            128,              // n_dims: head dimension
            0,                // mode: normal RoPE
            0,                // n_ctx_orig
            rope_theta,       // freq_base: 500,000.0f
            1.0f,             // freq_scale
            0.0f, 1.0f, 0.0f, 0.0f // ext factors
        );
        cur_k = ggml_rope_ext(
            ctx, cur_k, pos_tensor, nullptr,
            128, 0, 0, rope_theta, 1.0f, 0.0f, 1.0f, 0.0f, 0.0f
        );
    } else {
        // Global Layer: Bypass RoPE completely to preserve un-rotated semantic coordinates
        // Explicit identity cast ensures computational graph integrity
        cur_q = ggml_identity(ctx, cur_q);
        cur_k = ggml_identity(ctx, cur_k);
    }
    return cur_q;
}
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:16:11.339Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765371339",
    "title": "Conditional Positional Encoding Dispatch in Hybrid Attention Transformers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-models-muse-glimmer-1.5-30b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "660ebcae206bc1be96cf566bbbe316a1c11a71b987c80a1f739e33b255f8ce88"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:16:11.340Z"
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
  "auth_token": "159a7b0eed139f59561e08c632055c9272af4aab225fa728e3badc423e338d48"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

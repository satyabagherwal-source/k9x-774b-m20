# Candidate Directive: [CD-KVE7] RoPE Frequency Scaling Boundary Invariant for Million-Token Contexts

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T10:13:46.179Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T10:13:46.179Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When running or quantizing models with context windows exceeding $131,072$ tokens ($2^{17}$) up to $1,048,576$ tokens ($2^{20}$), runtime configurations **MUST** compute the RoPE base frequency scaling factor ($\theta$) using double-precision float (`float64`) and **MUST NOT** truncate or round the base frequency parameter below integer-level precision in GGUF metadata. Furthermore, the runtime context allocator **MUST** allocate the attention KV slot table with 64-bit integer indexing (`int64_t`) to prevent 32-bit signed integer overflow in byte offsets:
$$\text{Offset} = \text{batch\_idx} \times \text{stride}_{\text{batch}} + \text{seq\_idx} \times \text{stride}_{\text{seq}} + \dots$$

**WHY**:
At $N = 1,048,576$ tokens, using 32-bit floating-point math to calculate Rotary Position Embedding (RoPE) phase angles ($\theta_i = \text{base}^{-2i/d}$) introduces accumulated phase jitter. Over long sequences, token representations lose all distance discriminability and self-attention degenerates into uniform random noise. Additionally, calculating tensor buffer offsets for a $1\text{M}$ KV cache using `int32_t` overflows at $\approx 2.14 \times 10^9$ bytes ($\sim 2.14\text{ GB}$), causing segmentation faults or silent memory corruption during inference.

**WHEN TO APPLY**:
All inference engines, GGUF conversion scripts, and attention kernel backends managing sequences $\ge 131,072$ tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Complete, working, production-grade C pattern for 1M RoPE buffer indexing
#include <stdint.h>
#include <stddef.h>
#include <math.h>
#include <assert.h>

typedef struct {
    double rope_freq_base;      // MUST be double precision (e.g., 50000000.0)
    double rope_freq_scale;     // YaRN or linear scale factor
    int64_t max_seq_len;        // MUST be 64-bit int (1048576)
    int64_t head_dim;
} rope_params_t;

int64_t compute_kv_cache_byte_offset(
    int64_t layer_idx,
    int64_t seq_pos,
    int64_t head_idx,
    int64_t n_heads,
    int64_t head_dim,
    size_t element_size_bytes
) {
    assert(seq_pos >= 0 && seq_pos < 1048576);
    // Explicit 64-bit promotion across every term prevents 32-bit signed overflow
    int64_t stride_head = (int64_t)element_size_bytes;
    int64_t stride_dim = head_dim * stride_head;
    int64_t stride_seq = n_heads * stride_dim;
    
    // Explicit int64_t computation
    int64_t byte_offset = (seq_pos * stride_seq) + (head_idx * stride_dim);
    return byte_offset;
}

double compute_rope_phase(int64_t pos, int64_t dim_idx, const rope_params_t *params) {
    // Phase calculation strictly executed in double precision
    double exponent = (double)(2 * (dim_idx / 2)) / (double)params->head_dim;
    double inv_freq = 1.0 / pow(params->rope_freq_base, exponent);
    return (double)pos * inv_freq * params->rope_freq_scale;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T10:13:46.350Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798884826350",
    "title": "RoPE Frequency Scaling Boundary Invariant for Million-Token Contexts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d93b7ce5f6dd4f2d9f38d0dda315b21c80f37149895c7902b42280575d61f8f8"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-02T10:13:46.350Z"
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
  "auth_token": "79380e62bc646df4a78fde23dd9839d5ff5c3b5b3e4567e83323a62061002d67"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-7DIN] Strict Projector-Backbone Decoupling in Multimodal MoE Deployments

<!-- PROVENANCE_START
{
  "source_repository": "hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:00:09.889Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:00:09.889Z`  
> **Learning ID**: `LEARN-EVO-hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In multimodal GGUF architectures utilizing shared vision projectors (`mmproj`), the vision encoder/projector weights MUST remain strictly decoupled in an unquantized or minimally quantized format (F16/BF16) and MUST NOT contain text tokenizer metadata, embedded chat templates, or vocabulary tables. The language model backbone GGUF MUST maintain all tokenizer invariants and MoE routing matrices.

**WHY**:
Vision projectors operate with continuous-domain spatial feature maps that exhibit extreme sensitivity to non-linear quantization. Compressing `mmproj` to 4-bit (e.g., Q4_K_M) causes catastrophic degradation in spatial grounding, OCR token parsing, and high-resolution patch stitching. Furthermore, coupling chat templates into `mmproj` causes template collisions in `llama.cpp` when switching language quantization backbones (e.g., switching from Q4_K_M to IQ4_XS).

**WHEN TO APPLY**:
- Packaging any multimodal pipeline (LLaVA, MiniCPM-V, Qwen-VL) for `llama.cpp` or edge execution.
- Managing memory budgets where the language model needs dynamic quantization levels (Q8 down to IQ3) but vision processing must maintain high dynamic range.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// C++ verification harness inside multimodal loader
// Ensures mmproj only contains vision tensors and lacks chat_template / vocab tables
#include "ggml.h"
#include "llama.h"
#include <string>
#include <stdexcept>

void verify_multimodal_projection_invariants(const struct gguf_context * ctx_mmproj) {
    // 1. Invariant: Chat template MUST NOT exist on projector
    int chat_template_idx = gguf_find_key(ctx_mmproj, "tokenizer.chat_template");
    if (chat_template_idx >= 0) {
        throw std::runtime_error("INVARIANT VIOLATION: mmproj contains embedded chat_template!");
    }

    // 2. Invariant: Projector tensors MUST be F16 or BF16 to prevent visual feature collapse
    int n_tensors = gguf_get_n_tensors(ctx_mmproj);
    for (int i = 0; i < n_tensors; ++i) {
        const char * name = gguf_get_tensor_name(ctx_mmproj, i);
        enum ggml_type type = gguf_get_tensor_type(ctx_mmproj, i);
        
        if (type != GGML_TYPE_F16 && type != GGML_TYPE_BF16 && type != GGML_TYPE_F32) {
            throw std::runtime_error(
                std::string("INVARIANT VIOLATION: Tensor ") + name + 
                " in mmproj has lossy quantization type " + ggml_type_name(type)
            );
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Merging vision projector into language model GGUF file with unified quantizer
# This forcibly quantizes vision weights with the text iMatrix, degrading visual embeddings.
convert_hf_to_gguf.py --model minicpm-v --quantize q4_k_m --include-vision-encoder  # WRONG
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:00:10.031Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796551210031",
    "title": "Strict Projector-Backbone Decoupling in Multimodal MoE Deployments",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "09c7b1216e13366d21801a11173e23ea138b4a222ff49f804adfef898ed8c93d"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:00:10.031Z"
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
  "auth_token": "2b841e3011e9c5d03e89d95394da3f54cd7a20d225f7370b3069e4d3b2d6a52e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

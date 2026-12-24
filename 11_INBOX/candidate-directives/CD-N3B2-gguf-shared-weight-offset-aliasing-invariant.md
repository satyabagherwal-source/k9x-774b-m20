# Candidate Directive: [CD-N3B2] GGUF Shared-Weight Offset Aliasing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T10:14:27.480Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T10:14:27.480Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing or exporting a GGUF file featuring shared recurrent blocks, the inference loader MUST alias tensor pointers to identical physical memory allocations rather than allocating redundant weight buffers per logical pass. Furthermore, weight gradient/scratch metadata MUST NOT mark weight buffers as mutable when execution loops are scheduled concurrently.

**WHY**:
Duplicating a 24-layer shared block 4 times in VRAM during inference expands a 4B parameter footprint (~8GB in BF16) into an effective 10B+ allocation (~20GB), completely breaking the low-memory edge-device deployment guarantee of GGUF and causing out-of-memory (OOM) failures on standard consumer GPUs.

**WHEN TO APPLY**:
Low-level GGUF compute graph builders (`ggml`, `llama.cpp`, `vLLM`, custom C++/CUDA tensor engines) loading recurrent or looped network topologies.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// ggml-loop-builder.c
#include <ggml.h>
#include <assert.h>

struct ggml_tensor* build_recurrent_loop_graph(
    struct ggml_context* ctx,
    struct ggml_tensor* h_in,
    struct ggml_tensor** shared_weights_w1, // 24 layer weights
    struct ggml_tensor** shared_weights_w2,
    int num_shared_layers,
    int k_loops
) {
    assert(k_loops >= 1 && k_loops <= 4);
    assert(h_in != NULL);

    struct ggml_tensor* h_cur = h_in;

    for (int loop = 0; loop < k_loops; ++loop) {
        if (loop > 0) {
            // Strictly reinject input representation h_in
            h_cur = ggml_add(ctx, h_cur, h_in);
        }

        for (int l = 0; l < num_shared_layers; ++l) {
            // CRITICAL: We pass the EXACT SAME pointer to shared_weights.
            // Under NO circumstance allocate new ggml_tensor for the weights here.
            struct ggml_tensor* w1 = shared_weights_w1[l];
            struct ggml_tensor* w2 = shared_weights_w2[l];
            
            // Forward pass through layer using aliased weights
            struct ggml_tensor* act = ggml_mul_mat(ctx, w1, h_cur);
            h_cur = ggml_mul_mat(ctx, w2, act);
        }
    }
    return h_cur;
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T10:14:27.710Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798107267710",
    "title": "GGUF Shared-Weight Offset Aliasing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-nvidia-nemotron-labs-dory2.0-4b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "92f484f7f8d3f3f1a6d335fe9a20f2c2f092ce9e8c3df9243af6a2f2d06d3c56"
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
        "Harvested/verified timestamp recorded: 2026-12-24T10:14:27.710Z"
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
  "auth_token": "5857790a90c360f1d51b413d609d0797a1eea8ad2551cc60f23d9feb90ce68b9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

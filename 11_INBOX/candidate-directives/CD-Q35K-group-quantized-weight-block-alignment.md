# Candidate Directive: [CD-Q35K] Group-Quantized Weight Block Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-cactus-compute-whistle-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T11:48:43.120Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-cactus-compute-whistle-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-cactus-compute-whistle-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T11:48:43.120Z`  
> **Learning ID**: `LEARN-EVO-hf-cactus-compute-whistle-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Matrix vector multiplication (GEMV) kernels operating on block-quantized weights (e.g., `cactus-quants` with `group_size = 128`) MUST enforce memory alignment on 64-byte boundaries (cache-line alignment) and tensor dimension padding to integer multiples of the quantization group size. Inner loops MUST compute dot products in SIMD accumulators without branch conditions inside block boundaries.

**WHY**:
Unaligned memory reads across SIMD register boundaries (AVX-512 or ARM NEON) trigger CPU execution split-lock exceptions, high bus penalties, and performance degradation. If weight dimensions are not integral multiples of the group size (128), tail-handling logic introduces branching hazards inside innermost GEMV loops, or causes out-of-bounds heap reads when vector registers load past the allocated tensor buffer.

**WHEN TO APPLY**:
All edge inference engines implementing low-bit weight representation (INT8, INT4, sub-byte FP) running on consumer CPUs or Wasm runtime targets.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
#include <cstdint>
#include <cstddef>
#include <cstdlib>
#include <memory>
#include <new>

struct QuantizedBlock128 {
    float scale;              // Scale factor for the block
    float zero_point;         // Zero point offset
    int8_t weights[128];      // Quantized values
};
static_assert(sizeof(QuantizedBlock128) == 136, "Layout check");

// Enforce 64-byte aligned allocation for quantized weight buffers
inline void* aligned_weight_alloc(size_t bytes) {
    void* ptr = nullptr;
#if defined(_MSC_VER)
    ptr = _aligned_malloc(bytes, 64);
#else
    if (posix_memalign(&ptr, 64, bytes) != 0) {
        ptr = nullptr;
    }
#endif
    if (!ptr) throw std::bad_alloc();
    return ptr;
}

inline void aligned_weight_free(void* ptr) {
#if defined(_MSC_VER)
    _aligned_free(ptr);
#else
    free(ptr);
#endif
}

// Invariant: Tensor dimension MUST be padded to multiples of 128
inline size_t compute_padded_dimension(size_t dim, size_t group_size = 128) {
    return ((dim + group_size - 1) / group_size) * group_size;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:48:43.256Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797076123256",
    "title": "Group-Quantized Weight Block Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cactus-compute-whistle-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "609ad4941c2b13d18de957fe45a965e172b837e0463786c63785891bd634c856"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:48:43.256Z"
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
  "auth_token": "1fc628133ec690fc946ca85c22c52bcdc4e828eab5981d10c01da816f4848b90"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

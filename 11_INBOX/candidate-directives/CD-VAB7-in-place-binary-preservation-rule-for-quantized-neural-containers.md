# Candidate Directive: [CD-VAB7] In-Place Binary Preservation Rule for Quantized Neural Containers

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:42:13.136Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:42:13.136Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When modifying quantized neural network weights (GGUF, Safetensors, AWQ, GPTQ) to alter model alignment or representation subspace, the transformation MUST be executed strictly in-place on discrete code indices, and MUST NOT modify container byte offsets, alignment boundaries, or adjacent block-scale floating-point parameters unless the entire quantization table is explicitly recalculated.

**WHY**:
Modifying floating-point scales or re-packing tensors with dynamic byte layouts shifts downstream tensor byte offsets. In memory-mapped runtime loaders (like `llama.cpp` using `mmap(2)`), modifying header sizes or changing tensor block dimensions breaks SIMD memory alignment guarantees (e.g., AVX-512 / ARM NEON require 32-byte or 64-byte aligned addresses). Furthermore, recalculating FP16 scales across quantized blocks introduces floating-point rounding cascades, destabilizing baseline perplexity and degrading benchmark performance (e.g., MMLU regressions).

**WHEN TO APPLY**:
Apply when modifying quantized weights, performing direct weight editing (representation surgery, refusal ablation, watermarking) on GGUF files, or distributing localized weight patches for quantized inference runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import struct
import numpy as np

def bake_ternary_ablation_inplace(
    gguf_filepath: str,
    target_tensor_offset: int,
    tensor_byte_length: int,
    refusal_vector: np.ndarray,
    block_size: int = 32,
    codes_per_byte: int = 4
) -> int:
    """
    Modifies ternary codes directly in place within the GGUF binary container.
    Preserves FP16 block scales and ensures zero byte-shift across the file.
    """
    flipped_codes = 0
    # PTQ1_0 block structure: 2 bytes FP16 scale + (block_size // codes_per_byte) bytes
    bytes_per_block = 2 + (block_size // codes_per_byte)
    num_blocks = tensor_byte_length // bytes_per_block

    with open(gguf_filepath, "r+b") as f:
        f.seek(target_tensor_offset)
        tensor_bytes = bytearray(f.read(tensor_byte_length))

        for b in range(num_blocks):
            block_offset = b * bytes_per_block
            # 1. Read FP16 scale without mutating it
            scale_bytes = tensor_bytes[block_offset : block_offset + 2]
            scale = np.frombuffer(scale_bytes, dtype=np.float16)[0]

            if scale == 0.0:
                continue

            # 2. Extract ternary codes (2-bits per code: 00 -> 0, 01 -> +1, 10 -> -1)
            code_offset = block_offset + 2
            code_bytes = tensor_bytes[code_offset : code_offset + (block_size // codes_per_byte)]

            for byte_idx in range(len(code_bytes)):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:42:13.357Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798792933357",
    "title": "In-Place Binary Preservation Rule for Quantized Neural Containers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-ternary-bonsai-2.5-27b-uncensored-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e6ea455b01dd1926120d0c8222139c2f246e80a896ef0e5189813ecebfc69736"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:42:13.358Z"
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
  "auth_token": "b4ba93f7e6580149352d384f4a5a394844e172f8d9282cb4de665e7ee5da7630"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

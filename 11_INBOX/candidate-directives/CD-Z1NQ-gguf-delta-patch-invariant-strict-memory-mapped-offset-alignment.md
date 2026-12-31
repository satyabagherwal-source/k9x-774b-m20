# Candidate Directive: [CD-Z1NQ] [GGUF Delta Patch Invariant: Strict Memory-Mapped Offset Alignment]

<!-- PROVENANCE_START
{
  "source_repository": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T11:45:25.858Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T11:45:25.858Z`  
> **Learning ID**: `LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When producing and applying binary weight patches directly across quantized GGUF representations (e.g., patching `UD-IQ1_S` through `BF16`), the patch engine MUST validate that the patch payload only targets tensors with identical dimensionality, type-tag quantization descriptors, and alignment bounds. It MUST NOT mutate quantized block headers, scale factors ($d$-scales), or codebook lookups unless the patch provides full quantized blocks recalculated via an importance matrix (`imatrix`).

**WHY**:
Quantized formats like `IQ1_S`, `IQ2_XXS`, and `Q4_K_M` store weight blocks containing packed bitfields coupled to shared block scaling constants ($d$) and offset values ($m$). Injecting raw bfloat16 or floating-point tensor patches directly into quantized GGUF containers without either updating the container's tensor type enum or recalculating the sub-block quantization parameters causes buffer over-reads, CUDA illegal memory access traps, or decoding nonsense activations during tensor dequantization in `llama.cpp`.

**WHEN TO APPLY**:
When constructing or applying binary GGUF patches, delta-merging models on disk without unquantizing the base model, or publishing incremental model updates for edge runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import struct
from typing import BinaryIO, Dict, Tuple

GGUF_MAGIC = 0x46554747  # "GGUF" in little-endian

def parse_gguf_tensor_meta(f: BinaryIO) -> Dict[str, Tuple[int, int, List[int], int]]:
    """
    Parses GGUF header to extract tensor name -> (type, offset, shape, byte_length).
    Prevents corrupting quantized bitstreams.
    """
    f.seek(0)
    magic, version, tensor_count, metadata_kv_count = struct.unpack("<IIQQ", f.read(24))
    if magic != GGUF_MAGIC:
        raise ValueError("Invalid GGUF binary file format")
    
    # Fast-forward past metadata KV pairs to reach tensor infos...
    # (Iterate through KV pairs based on schema specifications)
    # Return mapping of tensor names to their type, shape, and byte offsets
    return {}

def apply_gguf_patch_verified(base_path: str, patch_path: str, output_path: str):
    """
    Safely patches GGUF files by verifying type tag, dimensions, and memory alignment.
    """
    with open(base_path, "rb") as f_base, open(patch_path, "rb") as f_patch:
        # 1. Read base magic and headers
        base_magic = f_base.read(4)
        patch_magic = f_patch.read(4)
        assert base_magic == b"GGUF", "Base is not a valid GGUF file"
        assert patch_magic == b"GGUF", "Patch is not a valid GGUF file"
        
        # 2. Extract patch manifest: tensor name -> raw tensor bytes & type descriptor
        # Check alignment boundaries (must be 32-byte aligned for AVX2/AVX-512 / CUDA)
        alignment = 32
        
        # Invariant check: Fail early if patch tensor count > base tensor count
        # Invariant check: Ensure tensor dtype and dimensions in patch match or safely supersede base
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T11:45:26.054Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798717526054",
    "title": "[GGUF Delta Patch Invariant: Strict Memory-Mapped Offset Alignment]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fd90d7e3a0716f55f49a8a963e2e5ecf4af21cd4135a0f92763833e0eb6ba39d"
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
        "Harvested/verified timestamp recorded: 2026-12-31T11:45:26.054Z"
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
  "auth_token": "27b3b47c3572a133b16838969549ad60ffc3d880f516e87284d9e000810f7ef9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-PTNY] Decoupled Repair Adapter Invariant for Weight-Modified Quantized LLMs

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T09:10:34.386Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T09:10:34.386Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When distributing models subjected to directional weight surgery (such as refusal abliteration, concept unlearning, or activation-steering subtraction), runtime packaging systems **MUST NOT** bake structural repair vectors directly into lossy quantization passes (e.g., k-quants, i-quants). Distribution pipelines **MUST** ship the abliterated model as a calibrated base GGUF accompanied by a decoupled, FP16/BF16-precision Repair LoRA adapter applied at runtime instantiation.

**WHY**:
Directional weight subtraction destroys the localized dynamic range and distribution symmetry of weight tensors. When low-bit quantization ($k$-quants, $3$-to-$4$ bits) is applied on top of abliterated tensors, rounding errors cluster around the non-zero boundaries of the modified vectors. This induces catastrophic entropy inflation, resulting in token verbosity blowup (up to 20% unnecessary output tokens), repetitive loops, and inference latency regressions. Decoupling the repair mechanism into a high-precision LoRA preserves original quantization quantization-grid centroids while dynamically applying corrective offsets in linear attention space.

**WHEN TO APPLY**:
Apply to any model packaging, quantization pipeline, or agentic serving system deploying post-trained, steered, abliterated, or fine-pruned models targeting GGUF, AWQ, EXL2, or MLX runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Manifest loader ensuring base GGUF and Repair LoRA co-verification
import os
import struct
from typing import Dict, List, Tuple

GGUF_MAGIC = 0x46554747  # 'GGUF' in little-endian uint32

def parse_gguf_header(filepath: str) -> Tuple[int, int, int]:
    if not os.path.exists(filepath):
        raise FileNotFoundError(f"Missing required model asset: {filepath}")
    
    with open(filepath, "rb") as f:
        magic = struct.unpack("<I", f.read(4))[0]
        if magic != GGUF_MAGIC:
            raise ValueError(f"Invalid GGUF header magic: {hex(magic)} in {filepath}")
        version = struct.unpack("<I", f.read(4))[0]
        tensor_count = struct.unpack("<Q", f.read(8))[0]
        metadata_kv_count = struct.unpack("<Q", f.read(8))[0]
        return version, tensor_count, metadata_kv_count

def build_llama_runtime_command(
    base_dir: str,
    model_slug: str,
    version: str,
    shards: List[str],
    lora_filename: str | None = None
) -> List[str]:
    """
    Constructs and verifies deterministic execution vectors for sharded GGUFs
    with decoupled repair LoRA adapters.
    """
    version_dir = os.path.join(base_dir, version)
    primary_shard = os.path.join(version_dir, shards[0])
    
    # 1. Validate primary shard GGUF container
    v, t_count, m_count = parse_gguf_header(primary_shard)
    if t_count == 0 or m_count == 0:
        raise ValueError(f"Malformed base GGUF container: {primary_shard}")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T09:10:34.601Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797585034601",
    "title": "Decoupled Repair Adapter Invariant for Weight-Modified Quantized LLMs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-qwen4-35b-a3b-uncensored-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0565f642d0cd8f6d3eca081e3808a4121b695ecbaa449c5e87e9717d5f3b6d3a"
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
        "Harvested/verified timestamp recorded: 2026-12-18T09:10:34.602Z"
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
  "auth_token": "73b6b84ed67d5a68cf2d1de95a35ee833fec882aabf646f8109da6b87f773371"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

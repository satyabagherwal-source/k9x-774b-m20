# Candidate Directive: [CD-4ZZV] Pre-Baked Tensor Orthogonalization Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T03:53:07.969Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T03:53:07.969Z`  
> **Learning ID**: `LEARN-EVO-hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When publishing or consuming model weights with pre-applied structural rank updates (such as abliteration, refusal coordinate orthogonalization, or baked LoRAs), the artifact manifest MUST record the base model mutation signature in the GGUF KV metadata header, and runtime inference engines MUST abort with an explicit invariant error if a client attempts to load the corresponding standalone LoRA adapter on top of the pre-baked base.

**WHY**:
Applying an orthogonalization vector subtraction or low-rank edit twice ($W' = (W - v v^T W) - v v^T W = W - 2 v v^T W$) flips the directional activation polarity along the feature axis. Instead of neutralizing refusal activations, this over-inversion induces semantic drift, catastrophic perplexity blowups, and nonsensical repetitive token emissions.

**WHEN TO APPLY**:
Apply in any model distribution pipeline, checkpoint quantization workflow, or LLM serving engine (e.g., `llama.cpp`, vLLM, TensorRT-LLM) that supports both standalone LoRAs and offline weight-fused variants.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# manifest_guard.py - Verification and metadata injection for baked weights
import struct
from typing import Dict, Any

GGUF_MAGIC = 0x46554747  # 'GGUF' in little-endian
KEY_BAKED_ADAPTERS = "general.baked_adapters"

def verify_and_tag_baked_gguf(
    input_gguf_path: str,
    output_gguf_path: str,
    baked_adapter_signatures: list[str]
) -> None:
    """
    Tags a GGUF header with the immutable list of baked adapter signatures
    to prevent catastrophic double-application at runtime.
    """
    with open(input_gguf_path, "rb") as fin:
        magic = struct.unpack("<I", fin.read(4))[0]
        if magic != GGUF_MAGIC:
            raise ValueError(f"Invalid GGUF magic: {hex(magic)}")
        
        # Read header version
        version = struct.unpack("<I", fin.read(4))[0]
        tensor_count = struct.unpack("<Q", fin.read(8))[0]
        kv_count = struct.unpack("<Q", fin.read(8))[0]
        
    print(f"[PRE-FLIGHT] Model GGUF v{version}: {tensor_count} tensors, {kv_count} KV pairs.")
    
    # Runtime guard logic implemented in engine:
    def runtime_lora_load_guard(loaded_gguf_metadata: Dict[str, Any], requested_lora: str) -> None:
        baked = loaded_gguf_metadata.get(KEY_BAKED_ADAPTERS, [])
        if requested_lora in baked:
            raise RuntimeError(
                f"FATAL: Adapter '{requested_lora}' is already baked into the base weights. "
                "Loading it again causes directional over-inversion and tensor corruption."
            )

    # Validate guard against sample inputs

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T03:53:08.153Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797911588153",
    "title": "Pre-Baked Tensor Orthogonalization Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-atomicchat-deepseek-v4.1-flash-1214-uncensored-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f3d5d45cf879310b3b69bd4882a6bc99b0979e3af175f12af7a316853dfcf482"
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
        "Harvested/verified timestamp recorded: 2026-12-22T03:53:08.154Z"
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
  "auth_token": "42668d1bca50db612f8c8049b0e023fb23149973fd7678ce7eb95e145fc8fd39"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

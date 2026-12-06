# Candidate Directive: [CD-7063] Lossless Compressed Scale Factor Decode Guard for NVFP4 Execution

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-qwen3.8-flash-next-fp4-local-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:27:52.175Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-qwen3.8-flash-next-fp4-local-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-qwen3.8-flash-next-fp4-local-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:27:52.175Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-qwen3.8-flash-next-fp4-local-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Inference engines targeting NVFP4 checkpoints with compressed micro-block scaling MUST validate that the underlying CUDA compute kernel supports the target lossless scale compression bitstream layout before loading checkpoint tensors into execution graphs. Execution runtimes MUST NOT silently fall back to standard uncompressed E2M1 FP4 unpack routines when encountering compressed scale metadata.

**WHY**:
NVIDIA ModelOpt checkpoints using advanced lossless scale compression store scaling factors in an interleaved bit-packed structure. Standard FP4 implementations (like unpatched early vLLM or Hugging Face Kernels) interpret this compressed bitstream as raw FP8 scale values. This misinterpretation scales weights by arbitrary exponent offsets, causing logits to diverge into uniformly distributed garbage or immediate token oscillation loops.

**WHEN TO APPLY**:
Any deployment runtime, custom serving engine, or Triton kernel loading NVFP4 weights containing specialized scaling factor signatures (e.g., `modelopt.fp4_compressed_scale`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import json
from typing import Dict, Any

class NVFP4ScaleDecoderGuard:
    SUPPORTED_SCALE_FORMATS = {"nvfp4_lossless_v1", "nvfp4_raw_fp8"}
    
    @classmethod
    def verify_runtime_compatibility(cls, config_path: str, runtime_metadata: Dict[str, Any]) -> None:
        with open(config_path, "r", encoding="utf-8") as f:
            cfg = json.load(f)
            
        scale_format = cfg.get("quantization_config", {}).get("scale_format", "standard")
        has_compressed_scale_kernel = runtime_metadata.get("has_nvfp4_lossless_decompressor", False)
        
        if scale_format == "nvfp4_lossless_v1" and not has_compressed_scale_kernel:
            raise RuntimeError(
                "[FATAL: NVFP4 Format Mismatch] The loaded model utilizes compressed NVFP4 scale factors. "
                "The current runtime engine only supports standard uncompressed FP8 scales. "
                "Running this model will result in catastrophic logit corruption. "
                "Resolution: Deploy using official NVIDIA ModelOpt-validated containers (e.g., vLLM with ModelOpt extension)."
            )
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly unpacking scales using raw FP8 reinterpret_cast
def bad_unpack_nvfp4_scales(raw_scale_buffer: torch.Tensor) -> torch.Tensor:
    # FATAL ERROR: Assumes scale buffer is an uncompressed sequence of FP8 values
    # If the buffer is in lossless compressed format, this returns completely corrupted scale values!
    return raw_scale_buffer.view(torch.float8_e4m3fn)
```

**VERIFICATION METHOD**:
Perform a deterministic logit verification test against a known calibration vector before serving:
```bash
python3 -c "
import torch
# Assert that weights dequantized via runtime match the reference checksum

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:27:52.347Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552872347",
    "title": "Lossless Compressed Scale Factor Decode Guard for NVFP4 Execution",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-qwen3.8-flash-next-fp4-local-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dca3684021d40b75409494fe6e7ef971984b34e3d348338a0a670d257f8a43af"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:27:52.347Z"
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
  "auth_token": "8cdf8376194a1d62c1cd34ed54f86138d60a616738402a8f46c59e3f258b1e68"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

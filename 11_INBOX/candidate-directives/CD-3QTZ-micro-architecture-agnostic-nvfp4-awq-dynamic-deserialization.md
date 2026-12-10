# Candidate Directive: [CD-3QTZ] Micro-Architecture Agnostic NVFP4 AWQ Dynamic Deserialization

<!-- PROVENANCE_START
{
  "source_repository": "hf-comfy-org-minimax-h3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T08:40:02.524Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-comfy-org-minimax-h3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-comfy-org-minimax-h3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T08:40:02.524Z`  
> **Learning ID**: `LEARN-EVO-hf-comfy-org-minimax-h3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When packaging and executing NVFP4 (NVIDIA 4-bit Floating Point) quantized LLM/VL backbones for heterogeneous GPU clusters, weight-loading runtimes MUST NOT assume hardware-native FP4 tensor core instructions (`ptx` instructions for SM 10.0+). The loader MUST verify CUDA compute capability, and if compute capability is `< 10.0`, load packed 4-bit AWQ scales and route through an on-the-fly dequantization kernel unpacking NVFP4 values directly into BF16/FP16 vector registers during linear projections.

**WHY**:
Native NVFP4 instructions trigger hardware-level invalid opcode traps (`CUDA illegal instruction`) on Ampere (RTX 3090, A100), Ada Lovelace (RTX 4090), and Hopper (H100). Packaging weights strictly for Blackwell bricks execution on 99% of current inference nodes. Dynamic AWQ unpacking decouples memory footprint reduction from hardware compute instruction set dependencies.

**WHEN TO APPLY**:
Text encoder loading in visual diffusion pipelines (e.g., `Qwen3-VL-32B` in ComfyUI) where large parameter weight matrices must fit in <= 16GB-24GB VRAM without hardware-exclusive FP4 tensor cores.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class HardwareAgnosticNVFP4Linear(nn.Module):
    """
    Unpacks NVFP4 packed nibbles to BF16/FP16 when running on Compute Capability < 10.0
    """
    def __init__(self, in_features: int, out_features: int, packed_weights: torch.Tensor, scales: torch.Tensor):
        super().__init__()
        self.in_features = in_features
        self.out_features = out_features
        
        # packed_weights stores two 4-bit NVFP4 indices per byte (uint8)
        self.register_buffer("packed_weights", packed_weights)
        self.register_buffer("scales", scales)
        
        # Determine device capability
        self.native_fp4_supported = False
        if torch.cuda.is_available():
            major, _ = torch.cuda.get_device_capability()
            if major >= 10:  # Blackwell+
                self.native_fp4_supported = True

    def _unpack_nvfp4_to_target_dtype(self, target_dtype: torch.dtype) -> torch.Tensor:
        # NVFP4 lookup table: Sign (1-bit), Exponent (2-bit), Mantissa (1-bit)
        # Mapping 4-bit values [0..15] to floating point values
        NVFP4_LUT = torch.tensor([
            0.0, 0.5, 1.0, 1.5, 2.0, 3.0, 4.0, 6.0,
            -0.0, -0.5, -1.0, -1.5, -2.0, -3.0, -4.0, -6.0
        ], dtype=target_dtype, device=self.packed_weights.device)
        
        low_nibble = (self.packed_weights & 0x0F).long()
        high_nibble = ((self.packed_weights >> 4) & 0x0F).long()
        
        unpacked_low = NVFP4_LUT[low_nibble]
        unpacked_high = NVFP4_LUT[high_nibble]
        
        # Interleave to restore original tensor shape (out_features, in_features)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T08:40:02.710Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796892002710",
    "title": "Micro-Architecture Agnostic NVFP4 AWQ Dynamic Deserialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-comfy-org-minimax-h3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0a0cd10a72fc1dfdc15ae546defc09f0fb876d749725e9019d391c20055d53b4"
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
        "Harvested/verified timestamp recorded: 2026-12-10T08:40:02.710Z"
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
  "auth_token": "f17b0c73fd74e1e64e432960639dd867661b1dbf760fb01ac76993a447162abe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

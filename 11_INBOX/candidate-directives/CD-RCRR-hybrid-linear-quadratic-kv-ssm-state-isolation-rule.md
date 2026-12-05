# Candidate Directive: [CD-RCRR] Hybrid Linear-Quadratic KV/SSM State Isolation Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-qwen3.8-27b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T14:11:58.524Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-qwen3.8-27b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T14:11:58.524Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In hybrid architectures alternating between Linear State-Space recurrent layers (`linear_attention`) and Quadratic Softmax layers (`full_attention`), inference engines and quantization runtimes MUST decouple the rolling recurrent state buffer from the causal KV cache ring buffer. The linear SSM recurrent state MUST maintain `float32` precision throughout all quantization schemas, and quantization kernels MUST NOT quantize recurrent hidden states into sub-8-bit integer formats.

**WHY**:
Linear attention recurrence accumulates numerical errors multiplicatively across time steps:
$$h_t = \bar{A}_t h_{t-1} + \bar{B}_t x_t$$
Quantizing the recurrent state $h$ to integer types (`int8` or `int4`) or truncating down to `bfloat16`/`float16` introduces directional catastrophic drift over long context windows (e.g., $>32\text{k}$ tokens). This manifests as sudden loss of reasoning coherence, NaN cascades in attention output gating (`attn_output_gate: true`), and silent output corruption.

**WHEN TO APPLY**:
Apply to any model architecture exhibiting `mamba_ssm_dtype: "float32"` alongside `full_attention_interval` configurations (e.g., Qwen3.5, Qwen3.8, Jamba, Falcon-Mamba, recurrent hybrid LLMs) when generating GGUF metadata, tensor mappings, and runtime execution graphs in C++/CUDA/Metal engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production GGUF Invariant Validator for Hybrid SSM/Attention
import struct
from typing import Dict, Any, List

class HybridModelTensorContractValidator:
    def __init__(self, config: Dict[str, Any]):
        self.text_config = config.get("text_config", {})
        self.layer_types: List[str] = self.text_config.get("layer_types", [])
        self.full_attn_interval: int = self.text_config.get("full_attention_interval", 4)
        self.ssm_dtype: str = self.text_config.get("mamba_ssm_dtype", "float32")

    def validate_tensor_allocation_plan(self, layer_idx: int, tensor_name: str, dtype: str) -> None:
        layer_type = self.layer_types[layer_idx]
        
        if layer_type == "linear_attention":
            # Invariant 1: Linear layers do not instantiate dynamic KV sequence caches
            if "k_cache" in tensor_name or "v_cache" in tensor_name:
                raise ValueError(
                    f"[CONTRACT VIOLATION] Layer {layer_idx} is 'linear_attention'. "
                    f"Must not allocate dynamic quadratic KV cache '{tensor_name}'."
                )
            
            # Invariant 2: Recurrent hidden states must remain float32
            if "ssm_state" in tensor_name or "recurrent_state" in tensor_name:
                if dtype.lower() not in ("float32", "fp32", "f32"):
                    raise TypeError(
                        f"[DRIFT HAZARD] Layer {layer_idx} recurrent state '{tensor_name}' "
                        f"allocated as {dtype}. Contract mandates float32 to prevent catastrophic compounding drift."
                    )

        elif layer_type == "full_attention":
            # Invariant 3: Full attention layers must align with full_attention_interval
            if (layer_idx + 1) % self.full_attn_interval != 0:
                raise AssertionError(
                    f"[TOPOLOGY MISMATCH] Layer {layer_idx} configured as 'full_attention', "
                    f"violating interval {self.full_attn_interval}."

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T14:11:58.692Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796479918692",
    "title": "Hybrid Linear-Quadratic KV/SSM State Isolation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-qwen3.8-27b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0ca5a58572832102d70f5fd10995e3f40f201d0e286a53984129edeac2ec62fe"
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
        "Harvested/verified timestamp recorded: 2026-12-05T14:11:58.693Z"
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
  "auth_token": "c08d559de8d627bc3b1885ed7f78b1437c14c8441110954600ac78211a7501d0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

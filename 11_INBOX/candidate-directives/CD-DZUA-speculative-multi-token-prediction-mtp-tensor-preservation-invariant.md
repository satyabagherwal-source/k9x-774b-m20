# Candidate Directive: [CD-DZUA] Speculative Multi-Token Prediction (MTP) Tensor Preservation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T10:09:41.377Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T10:09:41.377Z`  
> **Learning ID**: `LEARN-EVO-hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing or converting autoregressive models containing auxiliary speculative heads (e.g., NextN, MTP, Medusa, or Eagle heads) into binary inference formats (e.g., GGUF, AWQ, EXL2), the conversion pipeline **MUST NOT** discard, rename, or quantize auxiliary prediction heads below a minimum precision threshold of 8-bit (`Q8_0` or `FP8_E4M3`), regardless of the base model's target quantization tier (`Q3`, `Q4`, `Q5`).

**WHY**:
Speculative prediction heads operate on high-entropy output states where residual activations have already passed through final normalization layers. Applying aggressive low-bit non-linear quantization (`Q4_K`, `Q3_K`, `IQ2`) to speculative heads causes logit variance divergence, driving speculative acceptance rates ($\alpha$) below the critical mathematical threshold ($\alpha < \frac{1}{\gamma + 1}$, where $\gamma$ is the speculative lookahead length). Under this failure condition, speculative decoding becomes slower than standard autoregressive generation due to the compute penalty of redundant verification passes.

**WHEN TO APPLY**:
In any model transformation, quantization script, or compilation graph (e.g., `llama.cpp/convert_hf_to_gguf.py`, TensorRT-LLM, vLLM) targeting architectures equipped with integrated speculative decoding or multi-token prediction heads (Qwen-MTP, DeepSeek-V3/R1 MTP).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np
from typing import Dict, Any

# Quantization type constants matching GGUF / llama.cpp specs
GGML_TYPE_Q8_0 = 8
GGML_TYPE_Q4_K = 12

def determine_tensor_quant_type(
    tensor_name: str,
    tensor_data: np.ndarray,
    target_base_quant: int
) -> int:
    """
    Enforces minimum Q8_0 precision for speculative MTP/NextN auxiliary heads
    while allowing target aggressive quantization for core transformer layers.
    """
    # Canonical identifying patterns for auxiliary prediction heads
    MTP_HEAD_IDENTIFIERS = (
        "mtp_head",
        "nextn_head",
        "speculative_head",
        "model.layers.aux",
        "eh_proj"
    )

    is_mtp_tensor = any(ident in tensor_name.lower() for ident in MTP_HEAD_IDENTIFIERS)
    
    if is_mtp_tensor:
        # Speculative heads must NEVER drop below 8-bit precision
        if target_base_quant not in (GGML_TYPE_Q8_0, 0): # 0 = FP32/FP16
            return GGML_TYPE_Q8_0
        return target_base_quant

    # Fall back to base quantization profile (e.g., Q4_K_P, IQ4_XS)
    return target_base_quant

def validate_tensor_manifest(tensor_registry: Dict[str, Dict[str, Any]]) -> None:
    for name, meta in tensor_registry.items():

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:09:41.552Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502181551",
    "title": "Speculative Multi-Token Prediction (MTP) Tensor Preservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-hauhaucs-qwen3.8-27b-uncensored-hauhaucs-aggressive-mtp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3420fc4bdf70e9dab8c155fe6707ea68a961eaaf0cfabe04361d0d9e957a2e36"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:09:41.552Z"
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
  "auth_token": "e54d4517d506efe81a80f89d6bd563374b26b6b08c6d5f5d0ca37442bdb2ede0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

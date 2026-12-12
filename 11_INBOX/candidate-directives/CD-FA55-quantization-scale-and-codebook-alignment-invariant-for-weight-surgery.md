# Candidate Directive: [CD-FA55] Quantization Scale and Codebook Alignment Invariant for Weight Surgery

<!-- PROVENANCE_START
{
  "source_repository": "hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T12:36:18.116Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T12:36:18.116Z`  
> **Learning ID**: `LEARN-EVO-hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: Any directional projection or ablation performed on quantized weights **MUST** be calculated in continuous float space ($\mathbb{R}^{d_{out} \times d_{in}}$), followed by strict projection onto the original quantization codebook grid or re-quantization with local block scales $d$ recalculated *strictly* for the mutated block, without modifying the global block-group structural parameters.

**WHY**: In modern low-bit block quantizations (`IQ3_S`, `IQ2_XS`, `Q2_0`), weights are represented as:
$$W_{ij} = d \cdot \left( q_{ij} + s_{g} \right)$$
where $d$ is a sub-block scale and $q_{ij}$ indexes an irregular vector-quantization (VQ) codebook or integer lattice. Direct perturbation of quantized indices induces non-linear step shifts, producing catastrophic activation explosions in subsequent RMSNorm blocks.

**WHEN TO APPLY**: All weight modification pipelines altering transformer weights post-quantization (safety abliteration, watermarking, pruning, LoRA baking).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np

def abliterate_quantized_projection_block(
    quantized_block_bytes: bytes,
    scale_factor: float,
    refusal_dir: np.ndarray,
    block_type: str
) -> bytes:
    """
    Safely decompresses a quantized block to float32, applies orthogonal projection,
    re-quantizes strictly within local bounds, and ensures scale preservation.
    """
    assert refusal_dir.ndim == 1, "Refusal vector must be 1D unit vector"
    norm = np.linalg.norm(refusal_dir)
    assert np.isclose(norm, 1.0, atol=1e-5), f"Refusal vector not normalized: {norm}"
    
    # 1. Decode quantized block to full-precision FP32
    fp32_weights = dequantize_block(quantized_block_bytes, block_type)
    
    # 2. Compute orthogonal projection: W' = W - (W . r) (x) r
    # Refusal direction acts on activation hidden state
    projection = np.outer(fp32_weights @ refusal_dir, refusal_dir)
    abliterated_fp32 = fp32_weights - projection
    
    # 3. Re-quantize to identical target layout using local block-optimal scales
    re_quantized_bytes = quantize_block_preserve_layout(abliterated_fp32, block_type)
    return re_quantized_bytes
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct bitwise or integer arithmetic manipulation on raw quantized buffers
def corrupt_quantized_buffer(raw_buffer: bytearray, refusal_index: int):
    # NEVER apply raw integer shifts to quantized bytes; codebook indices are non-linear
    for i in range(0, len(raw_buffer), 4):
        raw_buffer[i] = (raw_buffer[i] ^ 0x0F) # CORRUPTS CODEBOOK INDICES & SCALES
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T12:36:18.329Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797078978329",
    "title": "Quantization Scale and Codebook Alignment Invariant for Weight Surgery",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-sc117-qwen3.8-flash-next-gsq-rco-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8f6d376b8fc65e9af46df8fad569941a9cf392077944db1e468ba94f6c80bd41"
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
        "Harvested/verified timestamp recorded: 2026-12-12T12:36:18.329Z"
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
  "auth_token": "ed14d6e83d942fb49b8228b10e90cbd41ecaad188807eda06e35d00cd20fc8a0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

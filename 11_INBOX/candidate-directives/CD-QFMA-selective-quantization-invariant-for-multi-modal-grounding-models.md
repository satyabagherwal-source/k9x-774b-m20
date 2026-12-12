# Candidate Directive: [CD-QFMA] Selective Quantization Invariant for Multi-Modal Grounding Models

<!-- PROVENANCE_START
{
  "source_repository": "hf-mudler-locate-anything.cpp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T09:29:01.187Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-mudler-locate-anything.cpp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-mudler-locate-anything.cpp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T09:29:01.187Z`  
> **Learning ID**: `LEARN-EVO-hf-mudler-locate-anything.cpp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In multi-modal vision-language architectures performing spatial grounding or coordinate regression, the engineer MUST NOT quantize the visual encoder (patch projection, vision transformer attention, spatial positional embeddings), multi-modal projection adapters, or layer normalizations below `f32`. Quantization MUST be strictly confined to the autoregressive language decoder's large matrix multiplications (`attn_qkv`, `attn_out`, `ffn_gate_up_down`).

**WHY**:
Vision token representations are dense, continuous spatial manifolds where minute quantization perturbations (e.g., truncation error from `f32` to `q4_k` in vision convolutions or positional grids) amplify exponentially across deep transformer layers. This causes spatial degradation, yielding coordinate drift, degraded intersection-over-union (IoU), and complete bounding box collapse. Confining quantization to the LM feed-forward and attention projections preserves spatial fidelity while capturing 60-70% memory reduction and 3.9x-4.1x compute acceleration.

**WHEN TO APPLY**:
Apply to any multi-modal vision-language architecture (e.g., LocateAnything, LLaVA, Florence-2, Qwen-VL) being adapted to GGML/GGUF, TensorRT-LLM, ONNX Runtime, or llama.cpp quantization pipelines targeting object detection, segmentation, or visual point tracking.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Pattern: GGUF Model Conversion & Selective Quantization Filter
# Path: scripts/convert_locateanything_to_gguf.py

from typing import Set
import numpy as np

# Invariant: Names of tensor families that MUST stay unquantized (F32)
F32_PRESERVED_TENSOR_PATTERNS: Set[str] = {
    "vit.",             # Entire MoonViT vision tower
    "vision_tower.",    # Alternate vision prefix
    "mm_projector.",    # Multi-modal vision-to-language projection
    "projector.",       # Linear/MLP projection layers
    "pos_emb",          # Spatial positional encodings
    "tok_embd",         # Language token embedding table (host-indexed)
    "_norm",            # LayerNorm, RMSNorm parameters
    "bias",             # Additive bias vectors
}

def determine_target_quantization(tensor_name: str, target_quant: str) -> str:
    """
    Enforces the heterogeneous quantization invariant.
    Decides whether a tensor is safe to quantize or MUST remain F32.
    """
    # Check if tensor falls under the unquantized vision or normalization invariant
    for pattern in F32_PRESERVED_TENSOR_PATTERNS:
        if pattern in tensor_name:
            return "F32"
    
    # Only LM backbone dense linear transformations are allowed to quantize
    if any(lm_sub in tensor_name for lm_sub in ["attn_q", "attn_k", "attn_v", "attn_output", 
                                                "ffn_gate", "ffn_up", "ffn_down", "lm.output"]):
        return target_quant
    
    # Default fail-safe fallback: retain full precision
    return "F32"
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:29:01.326Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067741326",
    "title": "Selective Quantization Invariant for Multi-Modal Grounding Models",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-mudler-locate-anything.cpp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e09c09e3685c94f000f77b780cc97bf203263a692d57ced95f36bf9424bb89ac"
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:29:01.327Z"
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
  "auth_token": "7e29bfa4e37c069077d549ca61560e86d1a17d9fe748f2b189abb6d25af9f6c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-KVE6] Mixed-Precision Multimodal Block Preservation Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T10:13:46.179Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T10:13:46.179Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing or quantizing multimodal foundation models containing shared or interleaved text-vision backbones into GGUF or edge runtimes, the quantizer **MUST NOT** apply sub-8-bit uniform quantization to the multimodal projection matrix (`mm_projector`, `vision_tower`, and cross-attention adapters). Vision encoders and projection adapter tensors **MUST** remain pinned to at least 16-bit float (`BF16`/`FP16`) or hybrid 8-bit (`Q8_0`/`Q8_K`), while aggressive sub-4-bit quantization (`Q4_K_XL`, `NVFP4`, `IQ2_XXS`) is restricted strictly to hidden self-attention feed-forward networks (FFN).

**WHY**:
Vision token representations exhibit high dynamic range and localized spatial variance. Quantizing the multimodal adapter to 4-bit or 2-bit introduces severe rounding errors and coordinate shift artifacts that disproportionately destroy visual grounding, OCR capability, and frame-level video sequencing, causing downstream hallucination rates on image-text alignment to exceed 40%, even if text-only perplexity appears stable.

**WHEN TO APPLY**:
Apply to any quantization, pruning, or serialization pipeline converting Vision-Language Models (VLMs) or Multimodal LLMs (e.g., Muse-Glimmer, LLaVA, Qwen-VL) to low-bit execution formats (GGUF, EXL2, AWQ, GPTQ).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# verified_quant_filter.py
from typing import Dict, Any

class MultimodalQuantizationRouter:
    """
    Enforces architectural invariants during GGUF dynamic tensor quantization.
    Pins high-variance vision projections and attention heads while routing
    bulk FFN weights to extreme low-bit blocks.
    """
    PROTECTED_SUBSTRINGS = (
        "vision_tower",
        "mm_projector",
        "vision_model",
        "multi_modal_projector",
        "visual",
        "v_head",
    )
    
    CRITICAL_TRANSFORMS = (
        "token_embd.weight",
        "output.weight",
        "lm_head.weight"
    )

    def route_tensor_quant_type(self, tensor_name: str, default_quant: str) -> str:
        # INVARIANT: Multimodal and output layers must never drop below 8-bit/16-bit
        if any(match in tensor_name for match in self.PROTECTED_SUBSTRINGS):
            return "FP16"  # Preserves spatial projection vectors without degradation
        
        if any(match in tensor_name for match in self.CRITICAL_TRANSFORMS):
            return "Q8_0"  # Embeddings and final logit head require high precision

        # FFN layers (dense layers) handle sub-4-bit well
        if "ffn_down" in tensor_name or "ffn_up" in tensor_name:
            return default_quant  # e.g., "Q4_K_XL" or "NVFP4"
            
        # Attention QKV remains slightly higher to preserve reasoning bounds
        if "attn_k" in tensor_name or "attn_v" in tensor_name or "attn_q" in tensor_name:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T10:13:46.347Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798884826346",
    "title": "Mixed-Precision Multimodal Block Preservation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-muse-glimmer-1.5-30b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "178239f3498f4d28cfe9b69da8fa52321f0a5ce814c3fc2fa75505d78022bb34"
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
        "Harvested/verified timestamp recorded: 2027-01-02T10:13:46.347Z"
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
  "auth_token": "bfd1d06cda1341ddd3c008344790a59d1b159fc98dc1012d43f118392ac403cb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

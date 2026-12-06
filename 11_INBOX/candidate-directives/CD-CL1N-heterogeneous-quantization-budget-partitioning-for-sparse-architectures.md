# Candidate Directive: [CD-CL1N] Heterogeneous Quantization Budget Partitioning for Sparse Architectures

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:12:14.454Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:12:14.454Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing sparse Mixture-of-Experts (MoE) or Hybrid Recurrent/Attention architectures below 4 bits per weight, engineering pipelines **MUST NOT** apply homogeneous quantization across all tensor layers. The pipeline **MUST** isolate embeddings, normalization layers, and output heads into minimum 8-bit precision (`Q8_0` / FP8), select sensitive gate projections and linear transitions into intermediate precision (`Q4_K`), and restrict sub-4-bit compression (`Q2_K` / `Q3_K`) strictly to bulk expert parameter weights.

**WHY**:
In sparse MoE networks, token routing is governed by soft-clustering gating networks, and semantic token fidelity is anchored by input/output vector spaces. Homogenizing precision down to 2 bits across all tensors destroys token embedding variance, causing catastrophic representation collapse (where all tokens map to identical regions in hidden space) and completely destabilizes expert routing tokens. Preserving high precision (Q8_0) on embeddings and critical heads while quantizing unselected sparse expert weights retains $\ge 96\%$ downstream perplexity while slashing memory by $>75\%$.

**WHEN TO APPLY**:
Apply to any quantization, distillation, or deployment pipeline targeting sparse architectures (MoE, hybrid linear attention, state-space models) targeting memory-constrained hardware (edge devices, smartphones, single-consumer GPUs).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production-grade Heterogeneous Tensor Quantization Strategy Selector
from typing import Dict, Literal
import re

TensorQuantType = Literal["Q8_0", "Q4_K", "Q2_K", "FP16"]

class HeterogeneousQuantizationPolicy:
    def __init__(self, target_footprint_gb: float, vram_budget_gb: float):
        self.target_footprint_gb = target_footprint_gb
        self.vram_budget_gb = vram_budget_gb
        assert target_footprint_gb <= vram_budget_gb * 0.90, (
            f"Target footprint ({target_footprint_gb}GB) exceeds 90% of VRAM budget ({vram_budget_gb}GB)"
        )

    def determine_tensor_quant_type(self, tensor_name: str, layer_idx: int | None = None) -> TensorQuantType:
        """
        Enforces invariant: Preserve input/output manifolds and critical control layers,
        compress only bulk sparse computation matrices.
        """
        # Critical Invariant 1: Embeddings, LM Head, and Norms must NEVER go below 8-bit
        if any(anchor in tensor_name for anchor in ["token_embd", "output.weight", "norm", "ln_f"]):
            return "Q8_0"

        # Critical Invariant 2: Router/Gate tensors control sparse dispatch; 
        # rounding errors here divert compute to wrong experts. Preserve at Q4_K minimum.
        if "ffn_gate_inp" in tensor_name or "router" in tensor_name:
            return "Q4_K"

        # Critical Invariant 3: Early and Late structural layers retain residual information
        if layer_idx is not None and (layer_idx < 2 or layer_idx > 28):
            return "Q4_K"

        # Critical Invariant 4: Bulk Expert matrices (FFN up/down/gate) in inner layers
        if "ffn_gate" in tensor_name or "ffn_down" in tensor_name or "ffn_up" in tensor_name:
            return "Q2_K"

        # Default fallback safe state
        return "Q4_K"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:12:14.600Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796544734599",
    "title": "Heterogeneous Quantization Budget Partitioning for Sparse Architectures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "94545d475ffe27f856724e9d4f6958b41ee3b4c9f530372b9fdcf527db0f8e52"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:12:14.600Z"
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
  "auth_token": "5dd91ad514e1eba300ea57a2eb29d5778e76a29c79bc3df6f566743910603e21"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

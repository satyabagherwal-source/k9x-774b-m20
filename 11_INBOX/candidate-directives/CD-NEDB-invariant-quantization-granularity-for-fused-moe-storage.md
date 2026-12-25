# Candidate Directive: [CD-NEDB] Invariant Quantization Granularity for Fused MoE Storage

<!-- PROVENANCE_START
{
  "source_repository": "hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T08:38:23.379Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T08:38:23.379Z`  
> **Learning ID**: `LEARN-EVO-hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing sparse Mixture-of-Experts (MoE) weight tensors to binary container formats (such as GGUF) that bind tensor metadata to 3D/4D contiguous memory blocks, quantization precision MUST be uniform across all experts within a single tensor block (`[num_experts, in_dim, out_dim]`). Per-expert non-uniform precision MUST NOT be attempted unless the engine explicitly unpacks experts into discrete, individually keyed tensor symbols within the serialization header.

**WHY**:
In standard GGML runtimes, a tensor descriptor (`ggml_tensor`) defines a single `type` (enum `ggml_type`) governing the stride and block-byte unpack math for the entire contiguous buffer. Attempting to assign heterogeneous quantization types across different experts packed into the same tensor causes immediate pointer miscalculations during strided matrix multiplication (`ggml_mul_mat`), resulting in catastrophic memory corruption (reading Q2 block headers as Q1 bitstreams) and SIGSEGV faults.

**WHEN TO APPLY**:
Any post-training quantization pipeline, GGUF exporter, or memory layout compiler targeting routed MoE architectures (DeepSeek, Mixtral, Qwen-MoE) where parameter count exceeds container-level descriptor limits.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import struct
from typing import Dict, List, Tuple
import torch

class MoEQuantizationPlan:
    def __init__(self, target_budget_bytes: int):
        self.target_budget_bytes = target_budget_bytes
        self.layer_quant_assignments: Dict[str, str] = {}

    def allocate_layerwise_precision(
        self, 
        layer_sensitivities: Dict[int, float], 
        expert_tensor_shapes: Dict[int, Tuple[int, int, int]]
    ) -> Dict[str, str]:
        """
        Enforces invariant: All 384 experts in a single layer share an identical 
        quantization format because GGUF binds ggml_type at the tensor symbol level.
        """
        # Sort layers by sensitivity computed via Riemannian gradient flow
        sorted_layers = sorted(layer_sensitivities.keys(), key=lambda l: layer_sensitivities[l], reverse=True)
        
        allocated_bytes = 0
        plan = {}
        
        # IQ1_S: 1.50 bpw (approx 0.1875 bytes/param), IQ2_XXS: 2.06 bpw (approx 0.2575 bytes/param)
        BPW_MAP = {
            "IQ1_S": 1.50 / 8.0,
            "IQ1_M": 1.75 / 8.0,
            "IQ2_XXS": 2.06 / 8.0
        }

        for layer_idx in sorted_layers:
            num_experts, in_dim, out_dim = expert_tensor_shapes[layer_idx]
            total_params = num_experts * in_dim * out_dim
            
            # Sensitive layers receive higher bit-width; all experts in layer inherit it identically
            selected_type = "IQ2_XXS" if layer_sensitivities[layer_idx] > 0.65 else (
                "IQ1_M" if layer_sensitivities[layer_idx] > 0.35 else "IQ1_S"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T08:38:23.609Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798187903609",
    "title": "Invariant Quantization Granularity for Fused MoE Storage",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "92b61b81e0a2c59a65010f467dfcaac9a39d51a66634148dd8f8a851ba6a0769"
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
        "Harvested/verified timestamp recorded: 2026-12-25T08:38:23.610Z"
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
  "auth_token": "56c7a9d1a9a1093b14ac1ceb9411a6f9058455c3e87512eba1f7d6e7b2a6935a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

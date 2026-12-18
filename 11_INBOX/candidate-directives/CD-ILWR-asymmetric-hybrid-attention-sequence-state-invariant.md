# Candidate Directive: [CD-ILWR] Asymmetric Hybrid Attention Sequence-State Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-blackfrost-ai-cyber-frost-35b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T12:48:54.713Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-blackfrost-ai-cyber-frost-35b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T12:48:54.713Z`  
> **Learning ID**: `LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In hybrid neural architectures that interleave linear-attention/SSM state-space layers with quadratic full-attention layers (e.g., `full_attention_interval: 4`), the inference engine KV-cache manager MUST allocate separate, non-overlapping state stores:
1. Recurrent constant-size hidden states ($O(1)$ memory per token) for linear-attention layers.
2. Expanding key-value memory blocks ($O(L)$ memory per token) ONLY for layers designated as `full_attention`.
Engines MUST NOT allocate empty KV-cache slots for linear layers or pass SSM states through KV-cache attention kernels.

**WHY**:
In a 1,048,576 (1M) context window, allocating traditional KV-cache tensors for all 40 layers of a 35B model requires terabytes of VRAM, making inference impossible. The architecture intentionally uses 30 linear-attention layers with fixed-size rolling conv/SSM buffers (`linear_conv_kernel_dim: 4`, `mamba_ssm_dtype: float32`) and only 10 full-attention layers. Allocating KV-cache buffers for the 30 linear layers causes out-of-memory (OOM) allocation panics at context depths exceeding 32k tokens.

**WHEN TO APPLY**:
Any runtime serving hybrid SSM/Transformer architectures (Mamba-Transformer, Qwen-Hybrid, Linear-Attention MoE) on vLLM, SGLang, or custom CUDA runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Dict, Optional
import torch

class HybridLayerCachePlan:
    def __init__(self, layer_types: List[str], max_context_len: int, head_dim: int, num_kv_heads: int):
        self.layer_types = layer_types
        self.total_layers = len(layer_types)
        self.kv_allocations: Dict[int, str] = {}
        
        for idx, ltype in enumerate(layer_types):
            if ltype == "full_attention":
                self.kv_allocations[idx] = "DYNAMIC_KV_BUFFER"
            elif ltype == "linear_attention":
                self.kv_allocations[idx] = "FIXED_RECURRENT_SSM_STATE"
            else:
                raise ValueError(f"Unsupported layer type: {ltype}")

    def allocate_layer_state(
        self, 
        layer_idx: int, 
        batch_size: int, 
        device: torch.device,
        dtype: torch.dtype
    ) -> Optional[torch.Tensor]:
        allocation_type = self.kv_allocations[layer_idx]
        
        if allocation_type == "FIXED_RECURRENT_SSM_STATE":
            # SSM state: O(1) memory irrespective of sequence length (e.g., conv state + SSM matrix)
            # Shape: [Batch, Hidden, State_Dim]
            conv_dim = 4
            ssm_dim = 128
            return torch.zeros((batch_size, ssm_dim, conv_dim), device=device, dtype=torch.float32)
            
        elif allocation_type == "DYNAMIC_KV_BUFFER":
            # Full attention KV allocation: Managed by paged block allocator

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T12:48:54.891Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797598134891",
    "title": "Asymmetric Hybrid Attention Sequence-State Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-blackfrost-ai-cyber-frost-35b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9f01b5d16e6627a1a66e417b2bfb49d0a6affca6fd05a59b84a3838659ffbb2b"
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
        "Harvested/verified timestamp recorded: 2026-12-18T12:48:54.891Z"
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
  "auth_token": "64134e97e87049ed391b594c1c3fe5235b3f707f8ec776f1df5cb2718ff6dcdb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-79HH] Hybrid Linear-Attention State Serialization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-jev-27b-vl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:02:27.479Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-jev-27b-vl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-jev-27b-vl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:02:27.479Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-jev-27b-vl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or checkpointing hybrid models with interleaved linear-attention (state-space/convolutional recurrent state) and quadratic full-attention layers, the inference engine MUST maintain separate, strictly typed memory arenas for (1) the continuous recurrent state tensor (fixed shape $(B, H, D_{state}, D_{key})$) and (2) the dynamic PagedAttention KV-cache. The inference engine MUST NOT attempt to merge linear-attention layers into standard multi-query or grouped-query KV allocation blocks.

**WHY**:
Linear attention layers maintain recurrent internal states that advance step-by-step ($O(1)$ memory consumption per token) rather than growing with sequence length $S$. Allocating standard sequence-length-dependent KV memory pages to linear attention layers causes memory fragmentation, invalid pointer indexing during context swaps, and complete exhaustion of GPU VRAM under high-concurrency requests.

**WHEN TO APPLY**:
Any inference server (e.g., vLLM, TensorRT-LLM, Hugging Face Transformers) deploying hybrid architectures such as Qwen3.5, Mamba-Transformer hybrids, Griffin, or RecurrentGemma.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, List, Optional, Tuple

class HybridAttentionKVCacheManager:
    """
    Manages dual-arena memory allocation for interleaved Linear and Full Attention layers.
    Guarantees zero-copy step advances for linear states and dynamic paging for quadratic layers.
    """
    def __init__(
        self,
        num_layers: int,
        layer_types: List[str],
        batch_size: int,
        max_seq_len: int,
        hidden_size: int,
        head_dim: int,
        linear_key_head_dim: int,
        linear_conv_dim: int,
        device: torch.device,
        dtype: torch.dtype = torch.bfloat16
    ) -> None:
        self.num_layers = num_layers
        self.layer_types = layer_types
        self.device = device
        self.dtype = dtype
        
        # Arena 1: Constant-shape Linear Recurrent States
        # Shape: [num_linear_layers, batch_size, num_heads, linear_key_head_dim, head_dim]
        self.linear_layer_indices = [
            i for i, lt in enumerate(layer_types) if lt == "linear_attention"
        ]
        self.num_linear = len(self.linear_layer_indices)
        self.linear_state_arena: Optional[torch.Tensor] = None
        self.linear_conv_arena: Optional[torch.Tensor] = None
        
        if self.num_linear > 0:
            self.linear_state_arena = torch.zeros(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:02:27.649Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796976147649",
    "title": "Hybrid Linear-Attention State Serialization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-jev-27b-vl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "10fde2fb4f161d0df1ddf5e0e9c46dc9107c12f85d24c5678c225ad512bb9ea1"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:02:27.650Z"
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
  "auth_token": "020ef096ea0c6bb847ece4e66f31e53038e29d1e968b5107963d1d44dac883b3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

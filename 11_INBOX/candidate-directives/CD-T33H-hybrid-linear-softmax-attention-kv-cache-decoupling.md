# Candidate Directive: [CD-T33H] Hybrid Linear-Softmax Attention KV-Cache Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigachat4-708b-a41b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T18:59:56.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigachat4-708b-a41b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigachat4-708b-a41b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T18:59:56.392Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigachat4-708b-a41b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid architectures combining recurrent linear-attention (e.g., Gated DeltaNet, Mamba, RWKV) with sparse or full softmax attention (e.g., MLA, DSA, FlashAttention), the runtime engine MUST allocate and track two distinct, decoupled state tensors per stream: a fixed-size recurrent hidden state matrix $\mathbf{S} \in \mathbb{R}^{B \times H \times D_k \times D_v}$ for linear layers, and a dynamic block-paged KV buffer $\mathbf{K}, \mathbf{V}$ allocated strictly for the sparse full-attention layer indices. The inference engine MUST NOT allocate traditional KV cache pages for linear-attention layers.

**WHY**:
Linear attention updates an internal matrix state iteratively token-by-token:
$$\mathbf{S}_t = \beta_t \mathbf{S}_{t-1} + \mathbf{k}_t^\top \mathbf{v}_t$$
Allocating standard key-value sequence buffers for these layers wastes memory proportional to sequence length $N \times L_{linear} \times H \times D$, inducing catastrophic Out-Of-Memory (OOM) failures at 1M tokens ($10^6 \times 48 \times 64 \times 128 \times 2 \text{ bytes} \approx 786\text{ GB}$ per concurrent user request). Decoupling linear recurrent state from sparse KV pages bounds linear memory to a constant $\mathcal{O}(1)$ footprint per layer regardless of whether context length is 1,000 or 1,048,576 tokens.

**WHEN TO APPLY**:
Apply to any inference runtime, kernel dispatch pipeline, or serving framework (e.g., SGLang, vLLM, TensorRT-LLM) executing hybrid models (GigaChat 4, Jamba, Zamba, Qwen2.5-Turbo) with mixed recurrent/sliding-window and full attention layers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass
from typing import Dict, List, Optional
import torch


@dataclass(frozen=True)
class HybridAttentionState:
    # Bounded O(1) recurrent matrix states for GatedDeltaNet layers
    recurrent_states: Dict[int, torch.Tensor]  # layer_idx -> [B, Num_Heads, D_k, D_v]
    # Bounded O(1) convolution state buffer for short 1D conv (kernel_size=4)
    conv_states: Dict[int, torch.Tensor]  # layer_idx -> [B, Channels, Kernel_Dim - 1]
    # Paged KV memory pointers ONLY for full/sparse attention layers (indices 3, 7, 11, ...)
    paged_kv_block_tables: Optional[torch.Tensor]  # [B, Max_Blocks]


class HybridStateAllocator:

    def __init__(
        self,
        full_attention_layer_indices: List[int],
        total_layers: int,
        hidden_size: int,
        num_key_heads: int,
        key_head_dim: int,
        val_head_dim: int,
        conv_kernel_dim: int = 4,
    ):
        self.full_attn_set = set(full_attention_layer_indices)
        self.total_layers = total_layers
        self.linear_layer_indices = [
            i for i in range(total_layers) if i not in self.full_attn_set
        ]
        self.num_key_heads = num_key_heads
        self.key_head_dim = key_head_dim
        self.val_head_dim = val_head_dim
        self.conv_kernel_dim = conv_kernel_dim

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T18:59:56.524Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796842796524",
    "title": "Hybrid Linear-Softmax Attention KV-Cache Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigachat4-708b-a41b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a12eac8318a14f0b4094676af84350395735f42a3351991bda29caf29edf8968"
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
        "Harvested/verified timestamp recorded: 2026-12-09T18:59:56.524Z"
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
  "auth_token": "08660e3d4c6799dfe363cb9e0a86a43a3b687b4e4102cfe4c17c0de60befc95f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

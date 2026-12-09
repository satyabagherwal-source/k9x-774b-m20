# Candidate Directive: [CD-UZDC] Heterogeneous Hybrid Attention State Synchronization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-radixark-daisyrose-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:17:33.688Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-radixark-daisyrose-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-radixark-daisyrose-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:17:33.688Z`  
> **Learning ID**: `LEARN-EVO-hf-radixark-daisyrose-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning models with heterogeneous layer topologies (e.g., alternating Linear Attention/SSM and Full Softmax Attention), inference engines and training harnesses **MUST NOT** allocate a monolithic, uniform Key-Value (KV) cache buffer across all layers. Engines **MUST** isolate linear recurrent state buffers (fixed shape $[B, H_{linear}, D_{key}, D_{value}]$ plus $K_{conv}$ causal history) from dynamic quadratic KV caches (shape $[B, H_{full}, L, D_{head}]$), and update them under strict topological barriers.

**WHY**:
Linear attention layers compress past context into an $O(1)$ constant-memory hidden state matrix; full attention layers accumulate tokens linearly over context length $L$. Allocating standard quadratic KV cache tensors for linear layers produces multi-gigabyte memory leaks ($O(N \cdot L)$ allocation for states that only require $O(N)$), causing OOM crashes at $L = 256\text{K}$ tokens. Conversely, failing to reset the causal convolution state on non-contiguous batching triggers cross-request token contamination.

**WHEN TO APPLY**:
- Runtimes (vLLM, TensorRT-LLM, SGLang, HuggingFace Transformers) loading models where `layer_types` is non-uniform.
- Architectures configured with `linear_attention` and `full_attention` interleaving (e.g., Qwen-3.5/3.8, Mamba-Transformer hybrids, GLA).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import List, Dict, Tuple, Optional

class HybridKVCacheManager:
    """
    Guarantees strict structural separation between linear recurrent/convolutional
    state buffers and dynamic quadratic full-attention KV caches.
    """
    def __init__(
        self,
        batch_size: int,
        layer_types: List[str],
        linear_num_heads: int,
        linear_key_dim: int,
        linear_val_dim: int,
        linear_conv_dim: int,
        full_num_heads: int,
        full_head_dim: int,
        device: torch.device,
        dtype: torch.dtype = torch.bfloat16
    ):
        self.layer_types = layer_types
        self.batch_size = batch_size
        self.device = device
        self.dtype = dtype

        # 1. State allocations partitioned by layer archetype
        self.linear_recurrent_states: Dict[int, torch.Tensor] = {}
        self.linear_conv_states: Dict[int, torch.Tensor] = {}
        self.full_k_caches: Dict[int, torch.Tensor] = {}
        self.full_v_caches: Dict[int, torch.Tensor] = {}

        for idx, ltype in enumerate(layer_types):
            if ltype == "linear_attention":
                # Fixed O(1) state: [B, H, D_k, D_v]
                self.linear_recurrent_states[idx] = torch.zeros(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:33.837Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804253836",
    "title": "Heterogeneous Hybrid Attention State Synchronization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-radixark-daisyrose-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7845d6a422450c82810c0649b7a4a0a43984fdd7c250b453ad007276b840851e"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:33.837Z"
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
  "auth_token": "20549ce81857c93c401fdc1e59110f4c9063b7497d4a384b6557865928be6075"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

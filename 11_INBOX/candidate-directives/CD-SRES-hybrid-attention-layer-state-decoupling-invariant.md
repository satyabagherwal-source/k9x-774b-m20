# Candidate Directive: [CD-SRES] Hybrid Attention Layer-State Decoupling Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-autotrust-decider-pro-vision-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T13:57:24.140Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-autotrust-decider-pro-vision-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-autotrust-decider-pro-vision-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T13:57:24.140Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-autotrust-decider-pro-vision-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any inference server, KV-cache manager, or state-space driver serving hybrid architectures (e.g., 3:1 linear-to-full attention ratios) MUST maintain distinct cache structures for recurrent linear state buffers ($O(B \times H \times D_k \times D_v)$) and standard quadratic attention KV-caches ($O(B \times H \times S \times D_{head})$). Full-attention caches MUST ONLY allocate memory for layers where `layer_type == "full_attention"`.

**WHY**:
Allocating standard sequence-length KV-caches for all 64 layers when 48 of them are recurrent linear attention layers (such as DeltaNet/RWKV/Mamba variants) wastes up to 75% of high-bandwidth memory (HBM). Conversely, attempting to pass a standard continuous transformer cache pointer into a 1D convolution layer (`linear_conv_kernel_dim: 4`) causes out-of-bounds memory overwrites and segmentation faults in GPU kernels.

**WHEN TO APPLY**:
C++ / CUDA / PyTorch inference execution kernels for Qwen 3.5, hybrid SSM-Transformers, and hybrid Linear-Attention architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import List, Dict, Optional, Tuple

class HybridAttentionCache:
    def __init__(
        self,
        batch_size: int,
        layer_types: List[str],
        max_seq_len: int,
        full_num_heads: int,
        full_head_dim: int,
        linear_num_heads: int,
        linear_key_dim: int,
        linear_val_dim: int,
        conv_kernel_dim: int,
        device: torch.device,
        dtype: torch.dtype = torch.bfloat16
    ):
        self.layer_types = layer_types
        self.full_attn_kv: Dict[int, Tuple[torch.Tensor, torch.Tensor]] = {}
        self.linear_recurrent_state: Dict[int, torch.Tensor] = {}
        self.linear_conv_state: Dict[int, torch.Tensor] = {}

        for idx, ltype in enumerate(layer_types):
            if ltype == "full_attention":
                # Standard sequence-length KV cache: (B, H, S, D)
                k_cache = torch.zeros((batch_size, full_num_heads, max_seq_len, full_head_dim), device=device, dtype=dtype)
                v_cache = torch.zeros((batch_size, full_num_heads, max_seq_len, full_head_dim), device=device, dtype=dtype)
                self.full_attn_kv[idx] = (k_cache, v_cache)
            elif ltype == "linear_attention":
                # Fixed recurrent state: (B, H, Dk, Dv) - NO sequence length dependency!
                rec_state = torch.zeros((batch_size, linear_num_heads, linear_key_dim, linear_val_dim), device=device, dtype=dtype)
                # Convolution sliding window: (B, Dim, Conv_Kernel - 1)
                conv_state = torch.zeros((batch_size, linear_num_heads * linear_key_dim, conv_kernel_dim - 1), device=device, dtype=dtype)
                self.linear_recurrent_state[idx] = rec_state
                self.linear_conv_state[idx] = conv_state
            else:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:57:24.292Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392644292",
    "title": "Hybrid Attention Layer-State Decoupling Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-autotrust-decider-pro-vision-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d4f8a7cc80c6137a4fb9669550fa7f689e23fca570a206f82b461b8dc07b7227"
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:57:24.292Z"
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
  "auth_token": "dd39af052531d275949c0020b83e3c8429a0541acdba4519dc918a01b91dc1c2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

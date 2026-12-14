# Candidate Directive: [CD-V4HS] Heterogeneous Layer State Cache Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T12:23:58.117Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T12:23:58.117Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid architectures combining linear/convolutional recurrence and grouped-query attention, the runtime state manager MUST decouple the attention KV cache from the convolutional shift-register cache. Conv-state caches MUST maintain a fixed token ring-buffer of length $K-1$ (where $K$ is the convolution kernel size), and MUST NOT be indexed by sequence length or allocated along the temporal sequence axis.

**WHY**:
Treating all layer states uniformly as standard transformers causes continuous re-allocation of KV tensors for convolutional layers. This leaks memory, degrades GPU memory bandwidth via unbounded tensor concatenation, and triggers invalid tensor shapes in downstream attention operators during token-by-token decoding.

**WHEN TO APPLY**:
Any hybrid neural architecture combining State-Space Models (SSM), short 1D depthwise convolutions, linear RNNs (e.g., Mamba, Griffin, Liquid LFM), and standard Multi-Head/Grouped-Query Attention.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Optional, Tuple

class HybridModelStateCache:
    def __init__(self, batch_size: int, hidden_size: int, conv_kernel_size: int, device: torch.device, dtype: torch.dtype):
        # Ring buffer for convolution: fixed shape [B, C, K - 1]
        self.conv_cache_len = conv_kernel_size - 1
        self.conv_states: Dict[int, torch.Tensor] = {}
        # Attention KV caches: dynamically extended [B, num_kv_heads, S, head_dim]
        self.key_cache: Dict[int, torch.Tensor] = {}
        self.value_cache: Dict[int, torch.Tensor] = {}
        self.batch_size = batch_size
        self.hidden_size = hidden_size
        self.device = device
        self.dtype = dtype

    def update_conv_state(self, layer_idx: int, x_new: torch.Tensor) -> torch.Tensor:
        """
        x_new: [Batch, Hidden, Current_Tokens]
        Returns: concatenated context for 1D convolution [Batch, Hidden, Context_Tokens]
        """
        B, C, L = x_new.shape
        if layer_idx not in self.conv_states:
            # Initialize zero-padded state
            self.conv_states[layer_idx] = torch.zeros(
                (B, C, self.conv_cache_len), device=self.device, dtype=self.dtype
            )
        
        prev_state = self.conv_states[layer_idx]
        if L >= self.conv_cache_len:
            # Suffix covers full cache; store last (K-1) tokens
            self.conv_states[layer_idx] = x_new[:, :, -self.conv_cache_len:].detach()
            return torch.cat([prev_state, x_new], dim=-1)
        else:
            # Shift ring buffer left and append new tokens
            num_keep = self.conv_cache_len - L
            new_buffer = torch.cat([prev_state[:, :, -num_keep:], x_new], dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T12:23:58.331Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797251038331",
    "title": "Heterogeneous Layer State Cache Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f02855436eadf034a898c5ddd5ea2e0af39029befc9ad61d92943173f7f98eb0"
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
        "Harvested/verified timestamp recorded: 2026-12-14T12:23:58.332Z"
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
  "auth_token": "0df9b80ad283b1a95207fbf242296bb246ec258de5ed690752f00b74fc56c104"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

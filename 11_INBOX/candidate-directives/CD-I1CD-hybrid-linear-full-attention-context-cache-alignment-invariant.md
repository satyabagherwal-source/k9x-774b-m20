# Candidate Directive: [CD-I1CD] Hybrid Linear-Full Attention Context Cache Alignment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-taichuai-zdtaichu5.0-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:48:46.512Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-taichuai-zdtaichu5.0-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-taichuai-zdtaichu5.0-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:48:46.512Z`  
> **Learning ID**: `LEARN-EVO-hf-taichuai-zdtaichu5.0-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning hybrid sequence models combining sub-quadratic recurrent/linear attention layers with full softmax attention layers, the inference engine **MUST** maintain dual-state tracking in `past_key_values`: a persistent fixed-size recurrent hidden state (e.g., $O(1)$ size per token step for linear attention/causal 1D convolution) alongside a dynamically expanding KV-cache buffer restricted solely to layers marked as `"full_attention"`. Systems **MUST NOT** allocate KV-cache memory blocks for linear attention layers.

**WHY**:
In a 32-layer model like `ZDTaichu5.0-9B` with 24 linear attention layers and 8 full attention layers at 262,144 context length, naive allocation of traditional KV caches across all 32 layers requires $32 \times 2 \times 4 \times 256 \times 262,144 \times 2 \text{ bytes} \approx 34.36\text{ GB}$ of VRAM solely for KV storage. Under hybrid management, only 8 layers require sequence-length dependent KV allocation ($8.59\text{ GB}$), while 24 layers require fixed recurrent state buffers ($24 \times (16 \times 128 \times 128 + 4 \times 4096) \times 2 \text{ bytes} \approx 13.5\text{ MB}$). Allocating full KV memory to linear layers triggers silent out-of-memory (OOM) faults or catastrophic GPU memory fragmentation.

**WHEN TO APPLY**:
Apply to any inference runtime, vLLM / SGLang / TensorRT-LLM custom kernels, or custom Hugging Face modeling scripts serving models containing `layer_types` heterogeneous configurations (`linear_attention` vs `full_attention`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Optional, Tuple, Dict, Any
import torch
import torch.nn as nn

class HybridDynamicCache:
    """Dual-state cache maintaining fixed recurrent state for linear layers

    and dynamic KV tensors exclusively for full-attention layers.
    """
    def __init__(self, layer_types: List[str], conv_kernel_dim: int = 4):
        self.layer_types = layer_types
        self.conv_kernel_dim = conv_kernel_dim
        # Dynamic KV for full_attention: layer_idx -> (key_cache, value_cache)
        self.full_kv_cache: Dict[int, Tuple[torch.Tensor, torch.Tensor]] = {}
        # Fixed state for linear_attention: layer_idx -> (recurrent_state, conv_buffer)
        self.linear_state_cache: Dict[int, Tuple[torch.Tensor, torch.Tensor]] = {}
        self.seen_tokens = 0

    def update(
        self,
        layer_idx: int,
        k_proj: torch.Tensor,
        v_proj: torch.Tensor,
        conv_state: Optional[torch.Tensor] = None
    ) -> Tuple[torch.Tensor, torch.Tensor]:
        layer_type = self.layer_types[layer_idx]
        
        if layer_type == "full_attention":
            if layer_idx not in self.full_kv_cache:
                self.full_kv_cache[layer_idx] = (k_proj, v_proj)
            else:
                prev_k, prev_v = self.full_kv_cache[layer_idx]
                self.full_kv_cache[layer_idx] = (
                    torch.cat([prev_k, k_proj], dim=-2),
                    torch.cat([prev_v, v_proj], dim=-2)
                )
            return self.full_kv_cache[layer_idx]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:48:46.665Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796467726665",
    "title": "Hybrid Linear-Full Attention Context Cache Alignment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-taichuai-zdtaichu5.0-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c4f2df0a91b083bf2cada0e69c51b83417dd0ee015624656b7c3349d3aaf1a85"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:48:46.666Z"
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
  "auth_token": "0fe1bc4b9ad3b941107143cdc0a6596f825af7bc635949d4df4b1be82ed44a01"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

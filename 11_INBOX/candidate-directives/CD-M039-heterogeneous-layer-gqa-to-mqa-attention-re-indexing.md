# Candidate Directive: [CD-M039] Heterogeneous Layer GQA-to-MQA Attention Re-indexing

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-embeddinggemma-2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:41:54.779Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-embeddinggemma-2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-embeddinggemma-2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:41:54.779Z`  
> **Learning ID**: `LEARN-EVO-hf-google-embeddinggemma-2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: When implementing alternating local-sliding and global-attention transformer layers with heterogeneous head geometries (varying `head_dim` or `num_key_value_heads` per layer index), the KV-cache allocation and attention kernel dispatch MUST NOT assume uniform tensor strides across the network depth. Cache buffers MUST either be pre-allocated to the maximum head dimension or dynamically strided using a per-layer stride descriptor table.

**WHY**: Uniform KV-cache assumptions cause fatal tensor shape mismatch crashes or silent buffer overwrites. In `embeddinggemma-2`, layer $4$ executes with $2$ KV heads at `head_dim = 256` (total KV dim = $512$), whereas layer $5$ immediately executes with $1$ KV head at `head_dim = 512` (total KV dim = $512$). While total projection bytes match in this specific configuration, naive memory layouts that index cache as `[B, max_kv_heads, S, head_dim]` will corrupt token states on subsequent transformer layer lookups when `head_dim` scales from $256$ to $512$.

**WHEN TO APPLY**: Multi-scale transformer architectures, deep hybrid embeddings, on-device models with alternating sliding/full attention patterns (e.g., Gemma 2/4 variants, Mamba-Transformer hybrids).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Any

class HeterogeneousKVCacheManager:
    """
    Manages non-uniform per-layer KV cache allocations for hybrid GQA/MQA backbones.
    Guarantees zero-copy slicing and prevents memory corruption across heterogeneous head dimensions.
    """
    def __init__(self, layer_configs: Dict[int, Dict[str, int]], max_batch_size: int, max_seq_len: int, dtype: torch.dtype, device: torch.device):
        self.k_caches: Dict[int, torch.Tensor] = {}
        self.v_caches: Dict[int, torch.Tensor] = {}
        
        for layer_idx, cfg in layer_configs.items():
            kv_heads = cfg["num_key_value_heads"]
            head_dim = cfg["head_dim"]
            # Enforce continuous, dedicated allocations matched to exact layer invariants
            self.k_caches[layer_idx] = torch.empty(
                (max_batch_size, kv_heads, max_seq_len, head_dim),
                dtype=dtype,
                device=device
            )
            self.v_caches[layer_idx] = torch.empty(
                (max_batch_size, kv_heads, max_seq_len, head_dim),
                dtype=dtype,
                device=device
            )

    def update_and_fetch(
        self, 
        layer_idx: int, 
        key_states: torch.Tensor, 
        value_states: torch.Tensor, 
        offset: int
    ) -> tuple[torch.Tensor, torch.Tensor]:
        batch_size, kv_heads, seq_len, head_dim = key_states.shape
        k_target = self.k_caches[layer_idx]
        v_target = self.v_caches[layer_idx]
        
        # Micro-assertion: Assert exact shape invariants per layer
        assert head_dim == k_target.shape[3], (

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:41:54.929Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796978514928",
    "title": "Heterogeneous Layer GQA-to-MQA Attention Re-indexing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-embeddinggemma-2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2ccedad145b869523b2d239492dc2698c12dfc339dd48a6da2b8424b032e4b45"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:41:54.929Z"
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
  "auth_token": "b2088dc27a2b8e634404eefb70245e3ef593d06b11341f63b0cb543e8172d04f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

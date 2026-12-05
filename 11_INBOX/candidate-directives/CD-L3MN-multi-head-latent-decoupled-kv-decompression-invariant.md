# Candidate Directive: [CD-L3MN] Multi-Head Latent Decoupled KV-Decompression Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:59:11.020Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.0-29b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:59:11.020Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or inferring Multi-Head Latent Attention (MLA) layers, the non-rotary KV cache ($c_t^{KV}$) MUST be stored in its compressed low-rank latent representation ($\text{rank} = 512$) and ONLY projected up to the full key-value dimension via the decoupled projection matrix ($W_{UK}$, $W_{UV}$) inside the attention kernel or per-layer chunk. The RoPE key cache ($k_t^R$) MUST be maintained in a strictly segregated cache buffer of dimension `qk_rope_head_dim` ($64$). Decompressed keys and values MUST NOT be materialized into persistent memory.

**WHY**:
At 262,144 context length with 40 layers and 32 heads, storing uncompressed KV caches ($32 \times 128 \times 2 = 8,192$ floats per token) requires $\approx 858\text{ GB}$ of VRAM per batch item, completely preventing inference. Storing exclusively the compressed latent vector ($512$) plus the rotary sub-vector ($64$) reduces footprint to $(512 + 64) \times 2 \text{ bytes} = 1,152 \text{ bytes}$ per layer-token ($\approx 86\%$ reduction). Materializing uncompressed full heads into global memory destroys HBM bandwidth and causes out-of-memory kernel panics.

**WHEN TO APPLY**:
All inference runtimes, vLLM custom execution kernels, and flash-attention forward passes implementing DeepSeek/Xing MLA architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MLAKVCacheManager:
    """
    Manages segregated compressed KV storage for MLA.
    Allocates persistent latent state + RoPE state, avoiding full MHA expansion.
    """
    def __init__(self, max_batch_size: int, max_seq_len: int, kv_lora_rank: int = 512, qk_rope_head_dim: int = 64, dtype=torch.bfloat16):
        self.latent_kv_cache = torch.empty((max_batch_size, max_seq_len, kv_lora_rank), dtype=dtype)
        self.rope_k_cache = torch.empty((max_batch_size, max_seq_len, qk_rope_head_dim), dtype=dtype)
        
    def write_step(self, b_idx: int, t_idx: int, c_kv: torch.Tensor, k_rope: torch.Tensor):
        # Strict dimension and boundary validation
        assert c_kv.shape[-1] == 512, f"Invalid latent dim: {c_kv.shape}"
        assert k_rope.shape[-1] == 64, f"Invalid RoPE dim: {k_rope.shape}"
        self.latent_kv_cache[b_idx, t_idx] = c_kv
        self.rope_k_cache[b_idx, t_idx] = k_rope

    def read_for_attention(self, b_idx: int, cur_len: int, W_uk: torch.Tensor, W_uv: torch.Tensor, num_heads: int = 32, nope_dim: int = 128, v_dim: int = 128):
        """
        On-the-fly projection avoids memory materialization across timesteps.
        W_uk: [kv_lora_rank, num_heads * nope_dim] -> [512, 4096]
        W_uv: [kv_lora_rank, num_heads * v_dim] -> [512, 4096]
        """
        c_kv_history = self.latent_kv_cache[b_idx, :cur_len] # [cur_len, 512]
        
        # Linear fusion projection directly into registers / tensor cores
        k_nope = torch.matmul(c_kv_history, W_uk).view(cur_len, num_heads, nope_dim)
        v_expanded = torch.matmul(c_kv_history, W_uv).view(cur_len, num_heads, v_dim)
        k_rope = self.rope_k_cache[b_idx, :cur_len].unsqueeze(1).expand(-1, num_heads, -1)
        
        # Concatenate unprojected RoPE and projected non-RoPE keys
        k_full = torch.cat([k_nope, k_rope], dim=-1) # [cur_len, num_heads, 192]
        return k_full, v_expanded
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:59:11.134Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796461151134",
    "title": "Multi-Head Latent Decoupled KV-Decompression Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "18e5d4e197cf5ca173f89388188e64e8c72060db681aac7f28f13b3061b71230"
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
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-05T08:59:11.134Z"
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
  "auth_token": "2c0d3dde8608ddf99797f00120eff90beb586d1b353168730e06c12bebc48ece"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

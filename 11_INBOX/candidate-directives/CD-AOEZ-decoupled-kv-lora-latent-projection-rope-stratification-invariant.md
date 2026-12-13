# Candidate Directive: [CD-AOEZ] Decoupled KV-LoRA Latent Projection & RoPE Stratification Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T11:24:24.561Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.0-29b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T11:24:24.561Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.0-29b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing low-rank Key-Value compression (Multi-Head Latent Attention), the rotary positional embedding (RoPE) MUST NOT be applied to the compressed latent vector $c_t^{KV}$ or to the content-bearing non-positional projection (`qk_nope_head_dim`). Rotary encoding MUST be applied exclusively to a dedicated, decoupled sub-head vector (`qk_rope_head_dim`), which MUST be concatenated to the content vector strictly prior to scaled dot-product attention calculation.

**WHY**:
Applying RoPE directly inside the low-rank latent subspace breaks the linearity of the projection matrix: $\mathbf{W}_{UK} \operatorname{RoPE}(c_t^{KV}) \neq \operatorname{RoPE}(\mathbf{W}_{UK} c_t^{KV})$. This prevents the server from collapsing Key-Value states into cached low-rank latent vectors during generation. Furthermore, mixing positional frequencies into the latent bottleneck corrupts semantic retrieval across long sequence lengths (e.g., 256K context), destroying the attention mechanism's ability to locate tokens via pure semantic similarity.

**WHEN TO APPLY**:
Applies to any low-rank compressed attention implementation (DeepSeek-V2/V3/V4 architectures, Xing4.0, or MLA variants) where KV cache reduction is required for ultra-long context inference (64K+ tokens).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MultiHeadLatentAttentionEngine(nn.Module):
    def __init__(self, hidden_size: int = 3584, kv_lora_rank: int = 512, 
                 qk_nope_head_dim: int = 128, qk_rope_head_dim: int = 64, 
                 v_head_dim: int = 128, num_heads: int = 32):
        super().__init__()
        self.num_heads = num_heads
        self.kv_lora_rank = kv_lora_rank
        self.qk_nope_head_dim = qk_nope_head_dim
        self.qk_rope_head_dim = qk_rope_head_dim
        self.v_head_dim = v_head_dim
        
        # Low rank down-projections
        self.w_dkv = nn.Linear(hidden_size, kv_lora_rank + qk_rope_head_dim, bias=False)
        self.w_uk = nn.Linear(kv_lora_rank, num_heads * qk_nope_head_dim, bias=False)
        self.w_uv = nn.Linear(kv_lora_rank, num_heads * v_head_dim, bias=False)

    def extract_and_split_kv(self, hidden_states: torch.Tensor, rope_embed_fn):
        # Shape: (B, S, D) -> (B, S, kv_lora_rank + qk_rope_head_dim)
        compressed_kv = self.w_dkv(hidden_states)
        c_kv, k_rope = torch.split(
            compressed_kv, [self.kv_lora_rank, self.qk_rope_head_dim], dim=-1
        )
        
        # Rotary is strictly applied ONLY to k_rope
        k_rope = rope_embed_fn(k_rope)
        
        # Broadcast k_rope across attention heads
        B, S, _ = k_rope.shape
        k_rope = k_rope.view(B, S, 1, self.qk_rope_head_dim).expand(-1, -1, self.num_heads, -1)
        
        # Decompress c_kv into NoPE content keys
        k_nope = self.w_uk(c_kv).view(B, S, self.num_heads, self.qk_nope_head_dim)
        
        # Invariant: Concat decoupled content key and rotary positional key
        full_keys = torch.cat([k_nope, k_rope], dim=-1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:24:24.731Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797161064731",
    "title": "Decoupled KV-LoRA Latent Projection & RoPE Stratification Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.0-29b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2102bd6558a3f32c4b65107a6f764459921ad0557be41e67b49df9ecb54510ae"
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:24:24.731Z"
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
  "auth_token": "fc757dee0eda105c72d4764aea1037520de07e05ad25771339202e347b85c665"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

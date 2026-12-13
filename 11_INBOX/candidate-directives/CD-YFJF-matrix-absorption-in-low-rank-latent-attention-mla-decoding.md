# Candidate Directive: [CD-YFJF] Matrix Absorption in Low-Rank Latent Attention (MLA) Decoding

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-r1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:26:55.495Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-r1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:26:55.495Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-r1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing low-rank Key-Value compression (e.g., DeepSeek MLA), the inference runtime MUST NEVER materialize or store the uncompressed Key and Value states ($d_{\text{heads}} \times d_{\text{head}}$) in the persistent KV-cache. The runtime MUST store solely the compressed latent vector $\mathbf{c}^{KV} \in \mathbb{R}^{d_{kv\_lora\_rank}}$ and the decoupled RoPE key $\mathbf{k}^{R} \in \mathbb{R}^{d_{qk\_rope\_head\_dim}}$. Projection matrices for keys and values MUST be mathematically absorbed into the query projection ($W^Q$) and out projection ($W^O$) during prefill/decoding initialization.

**WHY**:
Materializing uncompressed KV vectors invalidates the 5.3x to 8x memory bandwidth reduction provided by MLA. In DeepSeek-V3/R1 ($128 \text{ heads} \times 128 \text{ dim} = 16,384$ floats per token for standard KV vs. $512 + 64 = 576$ floats for MLA), failing to absorb projection weights causes excessive High Bandwidth Memory (HBM) bandwidth saturation, slashing token generation throughput by $>75\%$ and causing out-of-memory (OOM) failures at 160k context windows.

**WHEN TO APPLY**:
Apply to all inference engines, serving backends (vLLM, SGLang, TensorRT-LLM), and training kernels supporting low-rank KV architectures (DeepSeek-V2, DeepSeek-V3, DeepSeek-R1) during decoding phases.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class MultiHeadLatentAttentionDecoded(nn.Module):
    def __init__(
        self,
        hidden_size: int = 7168,
        num_heads: int = 128,
        kv_lora_rank: int = 512,
        qk_nope_head_dim: int = 128,
        qk_rope_head_dim: int = 64,
        v_head_dim: int = 128,
    ):
        super().__init__()
        self.num_heads = num_heads
        self.kv_lora_rank = kv_lora_rank
        self.qk_nope_head_dim = qk_nope_head_dim
        self.qk_rope_head_dim = qk_rope_head_dim
        self.v_head_dim = v_head_dim
        
        # Raw projection weights
        self.w_uk = nn.Parameter(torch.empty(kv_lora_rank, num_heads * qk_nope_head_dim))
        self.w_uv = nn.Parameter(torch.empty(kv_lora_rank, num_heads * v_head_dim))
        self.w_o = nn.Parameter(torch.empty(num_heads * v_head_dim, hidden_size))
        
        # Pre-absorbed matrices for decoding
        self.register_buffer("w_q_absorbed", None, persistent=False)
        self.register_buffer("w_o_absorbed", None, persistent=False)

    def absorb_matrices_for_decoding(self, w_q_nope: torch.Tensor):
        """
        Fold W_UK into W_Q and W_UV into W_O to avoid decompressing KV cache.
        w_q_nope: [hidden_size, num_heads, qk_nope_head_dim]
        self.w_uk: [kv_lora_rank, num_heads * qk_nope_head_dim]
        """
        # Reshape W_UK: [kv_lora_rank, num_heads, qk_nope_head_dim]
        w_uk_reshaped = self.w_uk.view(self.kv_lora_rank, self.num_heads, self.qk_nope_head_dim)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:55.658Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150415658",
    "title": "Matrix Absorption in Low-Rank Latent Attention (MLA) Decoding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-r1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "848c1a4421e2438db093d1b635e6e80b68115ed6341b3cb87dbbec2b0035f7f0"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:55.658Z"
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
  "auth_token": "6128e62335f0112d6aca30459ebce52a5d3679b846da8f088398aafb95e8aafc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

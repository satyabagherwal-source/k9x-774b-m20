# Candidate Directive: [CD-CPYS] Decoupled Rotary-Latent Key-Value Projection Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v3.2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T12:48:56.568Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v3.2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T12:48:56.568Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v3.2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When utilizing Multi-Head Latent Attention (MLA), the key projection MUST be split into a compressed non-rotary latent vector $c_t^{KV} \in \mathbb{R}^{d_{c}}$ and a shared rotary vector $k_t^{ROPE} \in \mathbb{R}^{d_r}$. Systems MUST NOT apply Rotary Position Embeddings (RoPE) directly to the compressed latent space $c_t^{KV}$, nor multiply RoPE matrices onto values. Rotary position transformation MUST be applied strictly to decoupled single-head or sub-head rotary slices ($q_t^{ROPE}, k_t^{ROPE}$) before inner-product calculation.

**WHY**:
RoPE operations are non-commutative with low-rank linear matrix multiplication ($R_{\Theta}(W x) \neq W R_{\Theta}(x)$). If RoPE were injected into compressed latent dimension $c_t^{KV}$, the key-value weights $W_K, W_V$ could not be folded into the query projection matrix $W_Q$ during inference generation, eliminating matrix absorption optimization and forcing full expansion of uncompressed $K, V$ matrices into memory, destroying the $93\%$ KV cache saving.

**WHEN TO APPLY**:
Applies to all transformer attention implementations employing low-rank KV cache compression combined with position embeddings (MLA architectures).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MLADecoupledCacheProjection(nn.Module):
    """
    Enforces decoupling of Rotary and Non-Rotary projections
    to ensure latent KV-cache persistence compatibility.
    """
    def __init__(
        self,
        hidden_size: int = 7168,
        kv_lora_rank: int = 512,
        qk_nope_head_dim: int = 128,
        qk_rope_head_dim: int = 64,
        v_head_dim: int = 128,
        num_heads: int = 128
    ):
        super().__init__()
        self.kv_lora_rank = kv_lora_rank
        self.qk_nope_head_dim = qk_nope_head_dim
        self.qk_rope_head_dim = qk_rope_head_dim
        self.v_head_dim = v_head_dim
        self.num_heads = num_heads
        
        # KV compression down-projection
        self.w_dkv = nn.Linear(hidden_size, kv_lora_rank, bias=False)
        # Decoupled RoPE Key projection (Shared across heads or single vector)
        self.w_kr = nn.Linear(hidden_size, qk_rope_head_dim, bias=False)
        # KV up-projection (Only utilized during training or prefill, folded during decode)
        self.w_ukv = nn.Linear(kv_lora_rank, num_heads * (qk_nope_head_dim + v_head_dim), bias=False)

    def forward(self, h_t: torch.Tensor):
        # h_t: [Batch, SeqLen, HiddenSize]
        
        # 1. Compress KV to position-independent latent vector
        c_kv = self.w_dkv(h_t) # [B, S, kv_lora_rank]
        
        # 2. Project decoupled rotary key component

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T12:48:56.692Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796388536692",
    "title": "Decoupled Rotary-Latent Key-Value Projection Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-v3.2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1f13adb28aa866336e1cc299fa64c93ff98c0ac3247f3c36a985d91b334a85aa"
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
        "Harvested/verified timestamp recorded: 2026-12-04T12:48:56.692Z"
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
  "auth_token": "e6ea9330651db65f01910a2fbacc910c93b78ea17a55232b5c0a716a0181018e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

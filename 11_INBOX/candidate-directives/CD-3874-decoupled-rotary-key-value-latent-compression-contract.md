# Candidate Directive: [CD-3874] Decoupled Rotary Key-Value Latent Compression Contract

<!-- PROVENANCE_START
{
  "source_repository": "hf-burner22-numbat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T17:51:33.742Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-burner22-numbat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-burner22-numbat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T17:51:33.742Z`  
> **Learning ID**: `LEARN-EVO-hf-burner22-numbat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Multi-Head Latent Attention (MLA) layers MUST partition the projected Key states into two orthogonal vector spaces: a position-invariant compressed content key $K^{C} \in \mathbb{R}^{d_{C}}$ derived strictly from a low-rank compressed latent vector $c_{KV} \in \mathbb{R}^{d_{c}}$, and an uncompressed, position-aware decoupled rotary key $K^{R} \in \mathbb{R}^{d_{R}}$ derived directly from the uncompressed token representation. Rotary Position Embeddings (RoPE) MUST ONLY be applied to $K^{R}$ and the corresponding query partition $Q^{R}$, and MUST NOT touch the compressed latent space $c_{KV}$ or content keys $K^{C}$.

**WHY**:
Applying RoPE inside or before the latent compression bottleneck $c_{KV}$ destroys matrix associative properties, making cache compression during generation impossible. During inference, if RoPE is decoupled, the content projection matrices $W_{UK}$ and $W_{UV}$ can be absorbed directly into the query projection matrix $W_{UQ}$ ($W_{Q} W_{UK}^T$), reducing the per-token KV cache storage to just the low-rank latent vector $c_{KV}$ (rank 512) and the decoupled rotary key $K^{R}$ (dim 64), rather than storing full multi-head keys and values ($96 \times 128 = 12,288$).

**WHEN TO APPLY**:
Applies to any attention architecture deploying MLA (DeepSeek-style or Numbat-style) targeting long-context serving ($>32k$ tokens) where KV-cache bandwidth dominates token generation latency.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Tuple

class DecoupledMLAttention(nn.Module):
    def __init__(
        self,
        hidden_size: int = 12288,
        num_heads: int = 96,
        q_lora_rank: int = 1536,
        kv_lora_rank: int = 512,
        qk_nope_head_dim: int = 128,
        qk_rope_head_dim: int = 64,
        v_head_dim: int = 128
    ):
        super().__init__()
        self.num_heads = num_heads
        self.qk_nope_head_dim = qk_nope_head_dim
        self.qk_rope_head_dim = qk_rope_head_dim
        self.v_head_dim = v_head_dim
        
        # Query down-up projections
        self.q_down = nn.Linear(hidden_size, q_lora_rank, bias=False)
        self.q_up = nn.Linear(q_lora_rank, num_heads * (qk_nope_head_dim + qk_rope_head_dim), bias=False)
        
        # KV down-up projections
        self.kv_down = nn.Linear(hidden_size, kv_lora_rank, bias=False)
        self.kv_up = nn.Linear(kv_lora_rank, num_heads * (qk_nope_head_dim + v_head_dim), bias=False)
        
        # Decoupled RoPE Key projection (directly from hidden state to preserve RoPE decoupling)
        self.k_rope = nn.Linear(hidden_size, qk_rope_head_dim, bias=False)

    def forward(
        self, 
        x: torch.Tensor, 
        rotary_fn
    ) -> Tuple[torch.Tensor, torch.Tensor, torch.Tensor]:
        B, S, _ = x.shape

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T17:51:33.952Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797961893952",
    "title": "Decoupled Rotary Key-Value Latent Compression Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-burner22-numbat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bb9f9936d4e281a916809b2d1d2a51f774da7b243fcb88357e5b1d8e1f683a74"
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
        "Harvested/verified timestamp recorded: 2026-12-22T17:51:33.952Z"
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
  "auth_token": "2f14160f882ed4577109bc22fc0f6ad5189fc67a52cc9b28dbab08af5e9dec14"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

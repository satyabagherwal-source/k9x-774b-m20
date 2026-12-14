# Candidate Directive: [CD-RYC4] Hybrid Linear-Recurrence SSM Numerical Precision Isolation

<!-- PROVENANCE_START
{
  "source_repository": "hf-microsoft-frognano-4b-2609-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:05:32.893Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-microsoft-frognano-4b-2609-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-microsoft-frognano-4b-2609-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:05:32.893Z`  
> **Learning ID**: `LEARN-EVO-hf-microsoft-frognano-4b-2609-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid linear-attention or State Space Models (e.g., Gated DeltaNet, Mamba, RWKV) with sequence lengths exceeding $32,768$ tokens, the recurrent hidden state update matrix and delta update gates MUST be cast and accumulated in `float32`, even if the surrounding Transformer trunk, feed-forward networks, and KV projections are operating in `bfloat16` or `float16`.

**WHY**:
In linear recurrent attention, state updates follow an associative scan or sequential accumulator:
$$S_t = \alpha_t \odot S_{t-1} + \beta_t (K_t^T V_t)$$
In `bfloat16` (which provides only 7 bits of mantissa precision), iterative compounding of decayed matrices over hundreds of thousands of steps causes catastrophic cancellation: when decay factor $\alpha_t \to 1.0 - \epsilon$, $(1 - \alpha_t)$ underflows to zero, or recurrent state updates suffer destructive truncation. This destroys long-range token retrieval beyond 16K tokens. Maintaining $S_t \in \mathbb{R}^{\text{heads} \times d_k \times d_v}$ in `float32` guarantees numerical stability while consuming negligible extra VRAM relative to full quadratic KV caching.

**WHEN TO APPLY**:
Apply in any hybrid transformer/SSM kernel implementation, custom Triton linear attention decoders, or agent runtime engines processing contexts $>16\text{k}$ tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GatedDeltaNetRecurrentChunk(nn.Module):
    """
    Numerically isolated recurrent state accumulator for Gated DeltaNet.
    Ensures float32 accumulation while taking bfloat16 input projections.
    """
    def __init__(self, num_heads: int, key_dim: int, val_dim: int):
        super().__init__()
        self.num_heads = num_heads
        self.key_dim = key_dim
        self.val_dim = val_dim

    def forward(
        self,
        q: torch.Tensor,       # [B, H, L, D_k] in bfloat16
        k: torch.Tensor,       # [B, H, L, D_k] in bfloat16
        v: torch.Tensor,       # [B, H, L, D_v] in bfloat16
        decay: torch.Tensor,   # [B, H, L, 1] log-decay in bfloat16
        beta: torch.Tensor,    # [B, H, L, 1] learning rate gate in bfloat16
        prev_state: torch.Tensor = None # [B, H, D_k, D_v] in float32
    ) -> tuple[torch.Tensor, torch.Tensor]:
        batch_size, heads, seq_len, _ = q.shape

        # CRITICAL INVARIANT: Upcast inputs involved in state accumulation to float32
        k_f32 = k.to(torch.float32)
        v_f32 = v.to(torch.float32)
        q_f32 = q.to(torch.float32)
        alpha_f32 = torch.exp(-F.softplus(decay.to(torch.float32))) # Strictly in (0, 1)
        beta_f32 = torch.sigmoid(beta.to(torch.float32))

        if prev_state is None:
            state_f32 = torch.zeros(
                batch_size, heads, self.key_dim, self.val_dim,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:05:33.075Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239133075",
    "title": "Hybrid Linear-Recurrence SSM Numerical Precision Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-microsoft-frognano-4b-2609-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "42de9dc3d67d6963ae9631822558acb42f4eb69defdedc62edbc2a4c69d7f906"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:05:33.076Z"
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
  "auth_token": "1bd6fe2301a88caebfaa7ff6d9a88c95ab4c50754aaea244167f5f809e0640ba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

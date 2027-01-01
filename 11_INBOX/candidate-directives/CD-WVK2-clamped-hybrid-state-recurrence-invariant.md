# Candidate Directive: [CD-WVK2] Clamped Hybrid State Recurrence Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigachat4-37b-a4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T08:15:27.724Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigachat4-37b-a4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigachat4-37b-a4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T08:15:27.724Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigachat4-37b-a4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid linear-attention recurrent states (DeltaNet, RWKV, Mamba) alongside deep sparse attention, the linear recurrent update state MUST be strictly bounded via pre-activation clamping (SwiGLU threshold) and gated output normalization, and the recurrent state tensor MUST be decoupled from gradient backpropagation paths across chunk boundaries during streaming inference.

**WHY**:
Without clamping (`swiglu_limit: 10.0`) and gating scale invariants (`linear_sigmoid_gate_scale: 2.0`), linear recurrent states experience exponential eigenvalue drift during sequence lengths exceeding $65,536$ tokens. In FP8/BF16 mixed precision, recurrent delta updates $S_t = S_{t-1} + \beta_t (v_t - S_{t-1}k_t) \otimes k_t^T$ accumulate rounding errors that cause magnitude explosion ($NaN$/$\pm\infty$), corrupting downstream shared MoE routing logits.

**WHEN TO APPLY**:
Apply in any transformer-recurrent hybrid architecture processing sequence lengths $\ge 32,768$ tokens where linear state updates are combined with MoE feed-forward layers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class ClampedGatedDeltaNetState(nn.Module):
    def __init__(
        self,
        hidden_size: int = 2560,
        num_v_heads: int = 32,
        num_k_heads: int = 16,
        head_dim: int = 128,
        swiglu_limit: float = 10.0,
        gate_scale: float = 2.0,
        eps: float = 1e-6
    ):
        super().__init__()
        self.num_v_heads = num_v_heads
        self.num_k_heads = num_k_heads
        self.head_dim = head_dim
        self.swiglu_limit = swiglu_limit
        self.gate_scale = gate_scale
        self.eps = eps
        
        self.norm = nn.RMSNorm(head_dim, eps=eps)

    def forward(
        self,
        q: torch.Tensor,       # [B, H_v, L, D]
        k: torch.Tensor,       # [B, H_k, L, D]
        v: torch.Tensor,       # [B, H_v, L, D]
        beta: torch.Tensor,    # [B, H_v, L, 1]
        gate: torch.Tensor,    # [B, H_v, L, D]
        prev_state: torch.Tensor | None = None # [B, H_v, D_k, D_v]
    ) -> tuple[torch.Tensor, torch.Tensor]:
        batch_size, num_heads, seq_len, dim = q.shape
        
        # Invariant 1: Multi-query key broadcast to match value head counts
        if self.num_v_heads != self.num_k_heads:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T08:15:27.934Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798791327934",
    "title": "Clamped Hybrid State Recurrence Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigachat4-37b-a4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d923718dc3393d5114546f7037497a8734bb774d7639464ce0d364a33cbf55d5"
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
        "Harvested/verified timestamp recorded: 2027-01-01T08:15:27.935Z"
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
  "auth_token": "756e79836cacc12e93e01caf10e99b5159924b45c73e0d9e91082bf4d2b01312"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

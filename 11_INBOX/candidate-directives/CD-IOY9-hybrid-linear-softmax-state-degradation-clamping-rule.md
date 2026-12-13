# Candidate Directive: [CD-IOY9] Hybrid Linear-Softmax State Degradation Clamping Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-moonshotai-kimi-k3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:42:40.850Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-moonshotai-kimi-k3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-moonshotai-kimi-k3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:42:40.850Z`  
> **Learning ID**: `LEARN-EVO-hf-moonshotai-kimi-k3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hybrid recurrent linear attention (such as Delta Rule, Mamba, or RWKV) interleaved with periodic full softmax attention, the linear attention decay gate logits MUST be lower-bounded by a negative saturation clamp ($\kappa_{\text{min}} \le -5.0$), and the recurrence state update MUST employ numerically stable cancellation subtraction ($I - \beta_t k_t k_t^T$) with positive-definite preservation checks.

**WHY**:
Unconstrained delta-rule recurrence ($S_t = S_{t-1} + \beta_t (v_t - S_{t-1}k_t)k_t^T$) suffers from floating-point catastrophic cancellation and eigenvalues exceeding unity when accumulated over sequences of $L > 10^5$. Clamping the lower bound of the gate logits to $-5.0$ prevents numerical underflow in FP16/BF16, while ensuring that the forgetting rate $\beta_t = \sigma(\text{logit}_t)$ remains strictly inside $(0, 1)$, preventing the recurrent state norm from exploding to $\text{NaN}$ over long context iterations.

**WHEN TO APPLY**:
Apply to any linear RNN, State Space Model (SSM), or linear recurrent attention implementation processing sequences $\ge 32,768$ tokens where recurrent hidden states are carried across sequence chunks.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class KimiDeltaAttentionRecurrence(nn.Module):
    def __init__(self, hidden_size: int, head_dim: int, gate_lower_bound: float = -5.0):
        super().__init__()
        self.head_dim = head_dim
        self.gate_lower_bound = gate_lower_bound
        self.scale = 1.0 / (head_dim ** 0.5)

    def forward(
        self,
        q: torch.Tensor,         # [B, H, L, D]
        k: torch.Tensor,         # [B, H, L, D]
        v: torch.Tensor,         # [B, H, L, D]
        gate_logits: torch.Tensor, # [B, H, L, 1]
        state: torch.Tensor | None = None # [B, H, D, D]
    ) -> tuple[torch.Tensor, torch.Tensor]:
        B, H, L, D = q.shape
        
        # Invariant 1: Key normalization prevents unbounded outer products
        k = F.normalize(k, p=2, dim=-1, eps=1e-6)
        
        # Invariant 2: Lower-bound gate logits to prevent underflow / zero-gradient dead zones
        clamped_gate = torch.clamp(gate_logits, min=self.gate_lower_bound)
        beta = torch.sigmoid(clamped_gate) # Shape: [B, H, L, 1]
        
        if state is None:
            state = torch.zeros(B, H, D, D, device=q.device, dtype=q.dtype)
            
        outputs = []
        for t in range(L):
            q_t = q[:, :, t : t + 1, :]       # [B, H, 1, D]
            k_t = k[:, :, t : t + 1, :]       # [B, H, 1, D]
            v_t = v[:, :, t : t + 1, :]       # [B, H, 1, D]
            beta_t = beta[:, :, t : t + 1, :] # [B, H, 1, 1]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:42:40.974Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797151360974",
    "title": "Hybrid Linear-Softmax State Degradation Clamping Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-moonshotai-kimi-k3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "31da1a3c3307b5c903103ecd11742e497e5c151022bce4c9e6d1a0b8b18319e9"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:42:40.975Z"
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
  "auth_token": "e514d3bec3ddcdf748b951d034c91aaa348468177e4cea5b285f3a69b040a352"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

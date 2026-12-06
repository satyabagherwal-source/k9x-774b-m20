# Candidate Directive: [CD-7062] Recurrent Attention Linear State Numerical Preservation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-qwen3.8-flash-next-fp4-local-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:27:52.175Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-qwen3.8-flash-next-fp4-local-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-qwen3.8-flash-next-fp4-local-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:27:52.175Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-qwen3.8-flash-next-fp4-local-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
In hybrid architectures combining linear recurrence (e.g., Gated DeltaNet, Mamba) with sub-byte quantized feed-forward or projection weights, the hidden state tensor of the recurrent cell MUST be maintained and accumulated in full IEEE 754 `float32` precision. Recurrent state tensors MUST NOT be cast or accumulated down to `float16`, `bfloat16`, or any `fp4`/`fp8` format during state transitions.

**WHY**:
Sub-byte quantized inputs ($X \in \text{FP4}$) projected into linear recurrent cells induce high dynamic range variations. When accumulating across sequences exceeding $32,768$ tokens, the iterative operation $S_t = \alpha S_{t-1} + \beta (K^T V)$ in `bfloat16` (7-bit mantissa) causes severe gradient vanishing or numerical saturation, resulting in `NaN` state vectors that destroy autoregressive generation continuity.

**WHEN TO APPLY**:
Applies to all linear attention layers, state-space models (SSMs), DeltaNet variants, and RWKV blocks embedded within quantized LLM pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def gated_deltanet_step(
    x_t: torch.Tensor,             # Shape: [B, H, D_in] - Quantized dequant to BF16
    state: torch.Tensor,           # Shape: [B, H, D_k, D_v] - MUST BE FLOAT32
    beta_gate: torch.Tensor,       # Shape: [B, H, D_v] - BF16
    decay_alpha: torch.Tensor      # Shape: [B, H, 1, 1] - BF16
) -> tuple[torch.Tensor, torch.Tensor]:
    # Invariant: State tensor MUST be float32
    assert state.dtype == torch.float32, f"Recurrent state must be float32, got {state.dtype}"
    
    # Cast incoming inputs to float32 specifically for recurrent accumulation
    k_t = x_t[..., :state.shape[2]].to(torch.float32) # [B, H, D_k]
    v_t = x_t[..., state.shape[2]:].to(torch.float32) # [B, H, D_v]
    alpha = decay_alpha.to(torch.float32)
    beta = beta_gate.unsqueeze(-2).to(torch.float32)
    
    # Delta rule update in float32 space
    # S_t = alpha * S_{t-1} + beta * (k_t^T * v_t)
    kv_outer = torch.matmul(k_t.unsqueeze(-1), v_t.unsqueeze(-2)) # [B, H, D_k, D_v]
    new_state = (alpha * state) + (beta * kv_outer)
    
    # Compute output in float32, then cast back to model working dtype (bfloat16)
    out_t = torch.matmul(k_t.unsqueeze(-2), new_state).squeeze(-2) # [B, H, D_v]
    
    return out_t.to(dtype=torch.bfloat16), new_state
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Truncating recurrent state to bfloat16 to "save memory"
def bad_deltanet_step(x_t, state, beta_gate, decay_alpha):
    # DANGEROUS: Mantissa truncation leads to silent underflow
    # Across 262k context length, state norm degrades to 0 or explodes to inf
    state = state.to(torch.bfloat16)
    new_state = decay_alpha * state + beta_gate * torch.matmul(x_t.transpose(-1, -2), x_t)
    return new_state.to(torch.bfloat16), new_state
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:27:52.335Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796552872335",
    "title": "Recurrent Attention Linear State Numerical Preservation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-qwen3.8-flash-next-fp4-local-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bb2c3fe1090a64a672d642fd5591ed9055ab161ab9c78662f9c1408699f80a01"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:27:52.335Z"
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
  "auth_token": "26216432c410d382113dc567dfc4123a25a479cfaf0b63b2c536f9918bce6785"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

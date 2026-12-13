# Candidate Directive: [CD-ESYF] Time-Step Modulation Precision Preservation Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-dev-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:11:39.801Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-dev-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:11:39.801Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Adaptive Layer Normalization (AdaLN-Zero) and modulation parameters derived from continuous timesteps ($t$) or guidance scale embeddings **MUST** compute intermediate scale and shift projections in `float32` prior to casting down to lower-precision storage formats (`bfloat16` or `float8_e4m3fn`). Furthermore, the scaling factors (`scale`, `shift`, `gate`) **MUST NOT** be applied via in-place mutation (`*=`, `+=`) on shared residual hidden state tensors.

**WHY**:
In flow-matching architectures, $t$ scales monotonically over $[0, 1]$. In the low-noise regime ($t \to 0$) and high-noise regime ($t \to 1$), modulation weights often collapse or spike exponentially. Computing AdaLN modulation vectors in `fp16` or `fp8` induces numerical underflow in scale calculation and destroys gate gradients ($gate \approx 0$). In-place mutations on the residual stream overwrite activation snapshots needed for gradient checkpointing during backprop, causing silent backward graph corruption.

**WHEN TO APPLY**:
All diffusion and flow-matching backbones utilizing AdaLN-Zero or FiLM conditioning (FLUX.1, DiT, Stable Diffusion 3) running inference or fine-tuning in mixed precision (`bfloat16`, `fp16`, `fp8`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class AdaLNModulation(nn.Module):
    def __init__(self, hidden_dim: int, conditioning_dim: int):
        super().__init__()
        # Modulation projections: scale, shift, gate (x2 for image/txt streams)
        self.proj = nn.Linear(conditioning_dim, 6 * hidden_dim, bias=True)
        
    def forward(self, x: torch.Tensor, cond: torch.Tensor) -> Tuple[torch.Tensor, ...]:
        # cond: [B, conditioning_dim] (float32 or bfloat16)
        # Compute projection in float32 for extreme value stability
        cond_f32 = cond.to(dtype=torch.float32)
        proj_weights = self.proj.weight.to(dtype=torch.float32)
        proj_bias = self.proj.bias.to(dtype=torch.float32) if self.proj.bias is not None else None
        
        mod_params = torch.nn.functional.linear(cond_f32, proj_weights, proj_bias)
        
        # Split into scale, shift, gate chunks along last dimension
        shift, scale, gate, shift_mlp, scale_mlp, gate_mlp = mod_params.chunk(6, dim=-1)
        
        # Target precision cast back to activation dtype
        target_dtype = x.dtype
        return (
            shift.to(dtype=target_dtype).unsqueeze(1),
            scale.to(dtype=target_dtype).unsqueeze(1),
            gate.to(dtype=target_dtype).unsqueeze(1),
            shift_mlp.to(dtype=target_dtype).unsqueeze(1),
            scale_mlp.to(dtype=target_dtype).unsqueeze(1),
            gate_mlp.to(dtype=target_dtype).unsqueeze(1),
        )

def apply_modulation(x: torch.Tensor, scale: torch.Tensor, shift: torch.Tensor) -> torch.Tensor:
    # Explicit out-of-place calculation preserving residual safety
    return x * (1.0 + scale) + shift
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:11:39.927Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797149499927",
    "title": "Time-Step Modulation Precision Preservation Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-dev-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9d6cc1d470f6f73257fe0f13e10c558bd4be4089b09ce0db74f297ab39849ab1"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:11:39.927Z"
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
  "auth_token": "df7679afd5c30e2ef95ffc8251ab4bd21a8305668e3a7b4c54393c5308da5f86"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

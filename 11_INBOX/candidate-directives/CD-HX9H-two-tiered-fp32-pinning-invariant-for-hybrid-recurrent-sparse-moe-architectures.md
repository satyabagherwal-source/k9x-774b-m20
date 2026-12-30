# Candidate Directive: [CD-HX9H] Two-Tiered FP32 Pinning Invariant for Hybrid Recurrent & Sparse MoE Architectures

<!-- PROVENANCE_START
{
  "source_repository": "hf-burner22-numbat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T22:00:18.144Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-burner22-numbat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-burner22-numbat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T22:00:18.144Z`  
> **Learning ID**: `LEARN-EVO-hf-burner22-numbat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In hybrid neural architectures combining linear recurrence (e.g., DeltaNet, SSM, RWKV) with sparse group-limited MoE, models running in half-precision or sub-8-bit formats (e.g., `bfloat16`, `fp8`, `nvfp4`) MUST pin all recurrent decay coefficients (`A_log`, `dt_bias`), router logit generation layers, and router load-balancing bias corrections (`e_score_correction_bias`) strictly to `float32` storage and execution. They MUST NOT undergo low-bit truncation or non-identity casting.

**WHY**:
1. Recurrent decay parameters ($A = -\exp(\text{A\_log})$) operate across long sequences ($131\text{k+}$ tokens). In `bfloat16` or `float16`, exponent underflow collapses continuous-time state decay to either absolute retention ($A=0 \implies \exp(0)=1$) or zero-state wiping ($\exp(-\infty) \to 0$), inducing gradient explosions and associative recall loss.
2. Sparse MoE expert routing using independent sigmoid functions over 1,224 experts suffers from catastrophic load imbalance if dynamic correction biases underflow or saturate. Casting correction biases to sub-FP32 causes rounding errors that exceed the gating margin between top-k expert boundaries.

**WHEN TO APPLY**:
Apply to any model training or inference runtime loading checkpoints with recurrent attention mechanisms, state-space blocks, or sparse MoE routers with static/dynamic auxiliary balancing terms.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, List, Set

class HybridParameterPrecisionEnforcer:
    """
    Enforces strict FP32 storage and computation boundaries for critical 
    recurrent SSM parameters and MoE gating bias buffers.
    """
    FP32_PARAM_PATTERNS: Set[str] = {
        "self_attn.A_log",
        "self_attn.dt_bias",
    }
    FP32_BUFFER_PATTERNS: Set[str] = {
        "mlp.gate.e_score_correction_bias",
    }

    @classmethod
    def enforce_precision(cls, model: nn.Module) -> None:
        for name, param in model.named_parameters():
            if any(pattern in name for pattern in cls.FP32_PARAM_PATTERNS):
                if param.dtype != torch.float32:
                    param.data = param.data.to(torch.float32)
                # Mark parameter to prohibit downstream casting loops
                setattr(param, "_is_fp32_invariant", True)

        for name, buf in model.named_buffers():
            if any(pattern in name for pattern in cls.FP32_BUFFER_PATTERNS):
                if buf.dtype != torch.float32:
                    buf.data = buf.data.to(torch.float32)
                setattr(buf, "_is_fp32_invariant", True)

def safe_cast_module(module: nn.Module, target_dtype: torch.dtype) -> nn.Module:
    """
    Selectively casts module parameters, strictly preserving FP32 invariant tensors.
    """
    for name, child in module.named_children():

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T22:00:18.337Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798668018337",
    "title": "Two-Tiered FP32 Pinning Invariant for Hybrid Recurrent & Sparse MoE Architectures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-burner22-numbat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "049d7851c2d8df886ca81081d2c10324beceb1b675f6a19dedafda7457cd0f61"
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
        "Harvested/verified timestamp recorded: 2026-12-30T22:00:18.338Z"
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
  "auth_token": "54d87d3fcd10d307b69f9693c358af1ce82fb8c940f36a462c838368c64d3676"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-3873] Heterogeneous Mixed-Precision Sub-Layer Buffering Rule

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing recurrent state-space models (SSMs/GDN) or extreme-scale MoE architectures to sub-8-bit representations (e.g., NVFP4, FP8, INT4), all state decay multipliers, step-size biases, recurrent hidden accumulators, and router score correction vectors MUST remain strictly in IEEE 754 `float32` storage and execution. They MUST NOT be cast to low-precision types (`bfloat16`, `fp16`, or `fp4`) during parameter serialization, shard deserialization, or dynamic state forward updates.

**WHY**:
Linear recurrence updates in DeltaNet/SSM rely on continuous compounding transformations ($S_t = S_{t-1}(I - \beta_t K_t^T K_t) + \beta_t V_t K_t$). Sub-normal values or precision truncation in log-space decay parameters (`A_log`, `dt_bias`) cause catastrophic eigenvalue drift: eigenvalues exit the unit disk, causing runaway activation explosions, or collapse to zero, eliminating long-context recall. In MoE routing, casting `e_score_correction_bias` to FP4 or BF16 induces zero-gradient deadlocks where unselected experts remain permanently unselected due to underflow in routing sigmoid probabilities across 1,200+ candidates.

**WHEN TO APPLY**:
Apply in any hybrid transformer/SSM, Gated DeltaNet, Mamba, or MoE network where parameter counts exceed 1B or sequence length exceeds 8,192 tokens, specifically during model serialization, safetensors loading, and optimizer parameter group initialization.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, List, Set

class PrecisionAwareParameterBinder:
    """
    Enforces invariant storage dtypes across heterogeneous numerical boundaries
    within hybrid linear-attention / MoE trunks.
    """
    FP32_BUFFER_SUFFIXES: Set[str] = {
        "mlp.gate.e_score_correction_bias",
    }
    FP32_PARAMETER_SUFFIXES: Set[str] = {
        "self_attn.A_log",
        "self_attn.dt_bias",
    }

    @classmethod
    def enforce_state_dict_precision(
        cls, 
        model: nn.Module, 
        state_dict: Dict[str, torch.Tensor]
    ) -> Dict[str, torch.Tensor]:
        for name, tensor in state_dict.items():
            if any(name.endswith(sfx) for sfx in cls.FP32_PARAMETER_SUFFIXES):
                if tensor.dtype != torch.float32:
                    state_dict[name] = tensor.to(dtype=torch.float32)
            elif any(name.endswith(sfx) for sfx in cls.FP32_BUFFER_SUFFIXES):
                if tensor.dtype != torch.float32:
                    state_dict[name] = tensor.to(dtype=torch.float32)
        return state_dict

    @classmethod
    def register_guarded_parameters(cls, module: nn.Module, prefix: str = ""):
        for name, param in module.named_parameters(recurse=False):
            full_name = f"{prefix}.{name}" if prefix else name
            if any(full_name.endswith(sfx) for sfx in cls.FP32_PARAMETER_SUFFIXES):
                assert param.dtype == torch.float32, (

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T17:51:33.950Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797961893950",
    "title": "Heterogeneous Mixed-Precision Sub-Layer Buffering Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-burner22-numbat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "26575c42faf27f58fdd212527c29fac4afc55d76e81000e5d4d55403cca74878"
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
        "Harvested/verified timestamp recorded: 2026-12-22T17:51:33.950Z"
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
  "auth_token": "1d3e663b0632a8bd1d2bd435bed85adeac6f051e888162fe90fa7d5ea5657cfd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

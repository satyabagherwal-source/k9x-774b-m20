# Candidate Directive: [CD-9EEK] Selective FP8 Precision Exclusion for Hybrid SSM/Attention Architectures

<!-- PROVENANCE_START
{
  "source_repository": "hf-nex-agi-nex-n2.6-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T17:01:24.707Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nex-agi-nex-n2.6-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nex-agi-nex-n2.6-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T17:01:24.707Z`  
> **Learning ID**: `LEARN-EVO-hf-nex-agi-nex-n2.6-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing hybrid state-space/transformer architectures (e.g., Mamba/GLM-Next) to 8-bit floating point (FP8 `e4m3` or `e5m2`), the quantization pipeline MUST explicitly exempt all temporal convolution kernels, step-size discretization projections (`dt_bias`, `A_log`), hyper-connection scaling tensors, and RMS/layer normalizations from quantization. These modules MUST remain in `bfloat16` or `float32`.

**WHY**:
Discretization parameters ($A$, $\Delta t$) in continuous-time state space layers and normalization gains exhibit hyper-sensitive gradient dynamics and small dynamic ranges. Quantizing $A_{\text{log}}$ or $\Delta t$ into 8 bits with only 3 or 4 mantissa bits induces numerical underflow and zero-clipping of decay rates, leading to unbounded hidden state divergence, catastrophic reasoning loops, and complete failure of multi-step tool call generation.

**WHEN TO APPLY**:
Any deployment, export, or fine-tuning workflow involving hybrid SSM-attention, linear-attention, or hyper-connected neural architectures targeted for low-precision (FP8/INT8/FP4) execution runtimes (vLLM, SGLang, TensorRT-LLM).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, List, Set, Any
import torch
import torch.nn as nn

class DynamicFP8QuantizationEnforcer:
    """
    Guarantees architectural invariance by enforcing unquantized precision
    on sensitive SSM discretization, hyper-connections, and normalizations.
    """
    CRITICAL_EXCLUSION_PATTERNS: Set[str] = {
        "A_log",
        "dt_bias",
        "conv1d",
        "hc_attn",
        "hc_ffn",
        "layernorm",
        "o_norm",
        "embed_tokens",
        "lm_head",
        "mapping_proj"
    }

    @classmethod
    def filter_quantization_manifest(
        cls, 
        named_modules: Dict[str, nn.Module],
        base_quant_config: Dict[str, Any]
    ) -> Dict[str, Any]:
        modules_to_exclude: List[str] = []
        
        for name, module in named_modules.items():
            # Invariant: Match exact name or parameter-level sensitivity tags
            is_excluded = any(pattern in name for pattern in cls.CRITICAL_EXCLUSION_PATTERNS)
            if is_excluded:
                modules_to_exclude.append(name)
                # Pin runtime dtype to bfloat16 explicitly
                module.to(dtype=torch.bfloat16)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T17:01:24.905Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798736484904",
    "title": "Selective FP8 Precision Exclusion for Hybrid SSM/Attention Architectures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nex-agi-nex-n2.6-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7a5c254a97a389132e7243a9c92a48163618c80e83cd8c1f8df13f1a925abcb5"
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
        "Harvested/verified timestamp recorded: 2026-12-31T17:01:24.905Z"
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
  "auth_token": "867dd4bc2d933bb899e8ff1b19ee8232614614adc06f1197b1325902ce95e8c0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-3PV5] Selective Heterogeneous FP4 Quantization Masking for MoE

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T20:04:11.654Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.1-preview-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T20:04:11.654Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing fine-grained MoE models (expert count $\ge 64$, activated tokens $\le 8$) to sub-8-bit representations (NVFP4, FP4 E2M1, or INT4), the routing gating tensors (`gate`), shared expert projections (`shared_experts`), and the first $K$ boundary dense layers MUST NOT be quantized below 16-bit floating point (BF16/FP16). Furthermore, FP4 block quantization MUST enforce a block group size no greater than 16 ($G \le 16$).

**WHY**:
Routing distribution matrices have high dynamic range and sensitivity to outliers. Quantizing the gating network causes categorical classification collapse, where tokens misroute to degraded expert paths, causing irrecoverable perplexity explosion. In fine-grained MoE (e.g., 256 experts), shared experts capture the common semantic distribution across all tokens; compressing shared experts into 4 bits destroys foundational grammar and numerical precision.

**WHEN TO APPLY**:
Apply to any quantization pipeline (e.g., AutoFP8, TensorRT-LLM, SGLang, vLLM, Marlin) targeting MoE models with high routing granularity ($N \ge 64$) and context lengths $> 32k$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, List, Set
import re
import torch
import torch.nn as nn

class MoEQuantizationPolicy:
    def __init__(self, first_k_dense: int = 3, group_size: int = 16):
        self.first_k_dense = first_k_dense
        self.group_size = group_size
        self.ignored_patterns: Set[str] = {
            r"lm_head$",
            r"model\.embed_tokens$",
            r"model\.layers\.[0-" + str(first_k_dense - 1) + r"]\..*",
            r".*\.mlp\.gate$",
            r".*\.mlp\.shared_experts\..*",
            r".*\.self_attn\..*"
        }

    def should_quantize_module(self, module_name: str, module: nn.Module) -> bool:
        if not isinstance(module, nn.Linear):
            return False
            
        for pattern in self.ignored_patterns:
            if re.search(pattern, module_name):
                return False
        return True

    def quantize_nvfp4_block(self, weight: torch.Tensor) -> Dict[str, torch.Tensor]:
        """
        Quantizes a 2D weight matrix to block-scaled NVFP4 (group_size=16).
        Ensures strict division of columns by group_size.
        """
        assert weight.ndim == 2, f"Expected 2D matrix, got shape {weight.shape}"
        rows, cols = weight.shape
        assert cols % self.group_size == 0, (
            f"Columns ({cols}) must be divisible by group_size ({self.group_size})"
        )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T20:04:11.822Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796846651822",
    "title": "Selective Heterogeneous FP4 Quantization Masking for MoE",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7a1a2dfeb39d8f5550b908224400fe39e47271e3f7d5f52f6be2c322ca5daa93"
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
        "Harvested/verified timestamp recorded: 2026-12-09T20:04:11.823Z"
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
  "auth_token": "1aad7e839bc660a4625df8040503f916fddc918199e85bfbbf7d6a80304c198d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

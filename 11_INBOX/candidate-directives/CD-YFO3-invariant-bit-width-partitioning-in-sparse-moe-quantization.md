# Candidate Directive: [CD-YFO3] Invariant Bit-Width Partitioning in Sparse MoE Quantization

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-flint-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T09:13:55.752Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-flint-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-flint-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T09:13:55.752Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-flint-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing Sparse Mixture-of-Experts (MoE) architectures to block-quantized formats (such as GGUF or AWQ), the router gating matrices (`gate_proj`, `router.weight`, or `gating_network`) and attention layer normalization layers **MUST NEVER** be quantized below 8-bit precision (`Q8_0` or unquantized `FP16`/`BF16`). Dynamic quantization **MUST** assign lower bit-widths (`Q4_K`, `Q3_K`, or `NVFP4`) strictly to the decoupled Feed-Forward Network (FFN) expert tensor blocks.

**WHY**:
The router determines the conditional dynamic execution graph for every token. Quantization noise in router matrices distorts expert assignment probabilities. Because MoE architectures route only a sparse subset (e.g., ~2.5B parameters out of 39.8B in Flint), misrouting a single token produces an entirely incorrect activation pattern, leading to syntax degeneration and agentic tool-loop failure. Attention normalization layers preserve the scale invariants required by multi-head attention; truncating them introduces catastrophic downstream activation drift.

**WHEN TO APPLY**:
Any deployment, serialization, or quantization pipeline targeting sparse MoE models (DeepSeek-V2/V3, Mixtral, Flint, Grok) targeted for local inference runtimes (`llama.cpp`, vLLM, SGLang, ExLlamaV2).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Complete, production-grade dynamic MoE tensor quantization classifier
from typing import Dict, Any

class MoEDynamicQuantRuleset:
    ROUTER_IDENTIFIERS = ("router", "gate.weight", "gating_network", "expert_gate")
    ATTENTION_CRITICAL = ("self_attn.k_proj", "self_attn.q_proj", "self_attn.v_proj", "self_attn.o_proj")
    NORM_IDENTIFIERS = ("layernorm", "rms_norm", "norm.weight")

    def __init__(self, target_quant_tier: str = "dynamic_medium"):
        self.target_quant_tier = target_quant_tier

    def determine_tensor_quant_type(self, tensor_name: str, tensor_shape: tuple) -> str:
        """
        Classifies tensor to its mandatory precision format, enforcing MoE routing invariants.
        """
        name_lower = tensor_name.lower()

        # Invariant 1: Normalization layers must preserve full floating-point representation
        if any(norm_token in name_lower for norm_token in self.NORM_IDENTIFIERS):
            return "FP32" if len(tensor_shape) == 1 else "BF16"

        # Invariant 2: Router matrices must retain at least 8-bit precision to prevent routing collapse
        if any(router_token in name_lower for router_token in self.ROUTER_IDENTIFIERS):
            return "Q8_0"

        # Invariant 3: Attention projection matrices require high precision to prevent context degeneration
        if any(attn_token in name_lower for attn_token in self.ATTENTION_CRITICAL):
            if self.target_quant_tier in ("dynamic_high", "dynamic_medium"):
                return "Q6_K"
            return "Q5_K_M"

        # Invariant 4: Expert FFN layers (sparse compute path) accept lower precision dynamic schemes
        if "expert" in name_lower or "block_sparse_moe" in name_lower:
            if "down_proj" in name_lower:
                return "Q5_K_M"  # Down-projections are sensitive to output truncation
            if self.target_quant_tier == "dynamic_aggressive":
                return "Q3_K_M"
            return "Q4_K_M"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T09:13:55.918Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797412435918",
    "title": "Invariant Bit-Width Partitioning in Sparse MoE Quantization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-flint-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3e36af932aab5a9ecb71b8836015e4da3d8877060a7675705074183e5b1fffd2"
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
        "Harvested/verified timestamp recorded: 2026-12-16T09:13:55.919Z"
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
  "auth_token": "cb2a626b43c196d86012056dd3ca2ac24e808817857c2f6a4c158250be9b5cc8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-XINU] Hybrid Linear-Full Attention Context Ingestion Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-internscience-sage-a1.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:17:13.734Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-internscience-sage-a1.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-internscience-sage-a1.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:17:13.734Z`  
> **Learning ID**: `LEARN-EVO-hf-internscience-sage-a1.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or executing an interleaved linear-attention/full-attention model (where `full_attention_interval > 1`), the runtime engine MUST preserve state-space recurrence states across prompt prefill and generation chunks separately from the standard KV cache, and the SSM recurrent state tensor MUST be computed and stored in `float32` precision regardless of the base model weight dtype (`bfloat16`).

**WHY**:
Linear attention kernels accumulate token transitions sequentially:
$$S_t = A_t \odot S_{t-1} + B_t K_t^T V_t$$
In recurrent state-space formulations, accumulating values over sequences up to 262,144 tokens in `bfloat16` triggers catastrophic numerical drift (underflow in decaying transitions and overflow in unbounded accumulations). If the runtime engine handles linear attention states using standard KV-cache paging mechanisms without a dedicated persistent float32 recurrent state buffer, cross-token contextual memory collapses, degrading long-context retrieval accuracy.

**WHEN TO APPLY**:
Apply in any custom inference server, vLLM worker, SGLang scheduler, or PyTorch inference loop loading models declaring `layer_types` containing `linear_attention` alongside `mamba_ssm_dtype: "float32"`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Optional, Tuple

class HybridStateCache:
    """
    Dual-state cache managing discrete KV-tensors for full attention layers
    and continuous float32 recurrent state buffers for linear attention layers.
    """
    def __init__(
        self,
        num_layers: int,
        layer_types: list[str],
        batch_size: int,
        linear_num_value_heads: int,
        linear_key_head_dim: int,
        linear_value_head_dim: int,
        device: torch.device
    ):
        self.layer_types = layer_types
        self.full_attn_kv: Dict[int, Tuple[torch.Tensor, torch.Tensor]] = {}
        self.linear_recurrent_state: Dict[int, torch.Tensor] = {}
        
        for layer_idx, layer_type in enumerate(layer_types):
            if layer_type == "linear_attention":
                # SSM State shape: [Batch, Value_Heads, Key_Dim, Value_Dim]
                # MUST be float32 to prevent catastrophic drift over long horizons
                self.linear_recurrent_state[layer_idx] = torch.zeros(
                    (batch_size, linear_num_value_heads, linear_key_head_dim, linear_value_head_dim),
                    dtype=torch.float32,
                    device=device,
                    requires_grad=False
                )
            elif layer_type == "full_attention":
                # Placeholder for standard paged or concatenated KV
                self.full_attn_kv[layer_idx] = (

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:17:13.912Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409033912",
    "title": "Hybrid Linear-Full Attention Context Ingestion Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-internscience-sage-a1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "68e54e0ee81eb05da36523904f669f2f464f48e25599e42d0821bf5b2c82a2c8"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:17:13.912Z"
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
  "auth_token": "2f366225ce903fe49e71400d5d505793a5e9177257028d4538fc37b4d6a01a08"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-IF16] Hybrid Linear-Attention / Full-Attention KV-State Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T13:50:23.709Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T13:50:23.709Z`  
> **Learning ID**: `LEARN-EVO-hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning hybrid architectures containing both linear-recurrent (SSM) and quadratic/GQA layers, runtime execution engines MUST decouple the KV cache into two distinct memory buffers: an $O(1)$ recurrent rolling state matrix for linear layers (enforcing `float32` precision) and an $O(N)$ dynamic ring buffer for full-attention layers. Runtimes MUST NOT execute contiguous KV allocation across interleaved layer types.

**WHY**:
Linear attention recurrence accumulates numerical errors over sequence lengths $> 32\text{k}$ tokens if stored in `bfloat16`. If recurrent states and standard GQA keys/values are flattened into a single contiguous cache structure, memory allocators will either allocate full quadratic buffers for the linear layers (wasting gigabytes of VRAM) or truncate SSM rolling states during token-eviction passes, resulting in catastrophic model perplexity degradation.

**WHEN TO APPLY**:
Apply to hybrid architectures (e.g., Qwen3.5 hybrid, Mamba-Transformer, Griffin, Jamba) across inference serving engines (SGLang, vLLM, TensorRT-LLM) and training loops where context length exceeds $8\text{k}$ tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Optional, Tuple

class HybridKVCacheManager:
    """
    Manages dual-state allocations:
    1. Linear Attention: Fixed-size recurrent state tensors in float32.
    2. Full Attention: Dynamically expanding KV cache in bfloat16.
    """
    def __init__(
        self,
        num_layers: int,
        layer_types: list[str],
        batch_size: int,
        max_seq_len: int,
        num_kv_heads: int,
        head_dim: int,
        linear_val_heads: int,
        linear_val_dim: int,
        conv_kernel_dim: int,
        device: torch.device
    ):
        self.layer_types = layer_types
        self.full_attn_kv: Dict[int, Tuple[torch.Tensor, torch.Tensor]] = {}
        self.linear_ssm_states: Dict[int, torch.Tensor] = {}
        self.linear_conv_states: Dict[int, torch.Tensor] = {}
        
        for layer_idx, ltype in enumerate(layer_types):
            if ltype == "full_attention":
                # Allocated lazily or paged; represented here as pre-reserved bfloat16
                k_cache = torch.zeros((batch_size, num_kv_heads, max_seq_len, head_dim), 
                                      dtype=torch.bfloat16, device=device)
                v_cache = torch.zeros((batch_size, num_kv_heads, max_seq_len, head_dim), 
                                      dtype=torch.bfloat16, device=device)
                self.full_attn_kv[layer_idx] = (k_cache, v_cache)
            elif ltype == "linear_attention":
                # Recurrent SSM state MUST strictly be float32 to prevent catastrophic drift

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T13:50:23.893Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797169823893",
    "title": "Hybrid Linear-Attention / Full-Attention KV-State Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xiaomimimo-mimo-v2.6-distill-qwen-9b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c7f4d4b54467b951ccdb2fbd165eed44601f66dcf11856a00eaf9845b00e2159"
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
        "Harvested/verified timestamp recorded: 2026-12-13T13:50:23.894Z"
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
  "auth_token": "9ce8ace92676645a090c395c757d1595b8768c5af312b8e166ad42e413fddb54"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

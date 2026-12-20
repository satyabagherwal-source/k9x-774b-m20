# Candidate Directive: [CD-56R7] Hybrid State Cache Dual-Pointer Decoupling Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-liquidai-lfm2.5-24b-a2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T04:17:55.851Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-liquidai-lfm2.5-24b-a2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T04:17:55.851Z`  
> **Learning ID**: `LEARN-EVO-hf-liquidai-lfm2.5-24b-a2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When building hybrid models that interleave finite-memory state space operators (short convolutions, linear attention, or state-space models with kernel window $K$) and global quadratic attention (Grouped Query Attention), the inference runtime MUST manage two physically distinct and decoupled cache state allocators:
1. A static, non-growing rolling circular ring buffer of shape `[Batch, Hidden_Dim, K]` for convolution layers.
2. A dynamically growing or block-paged key-value cache of shape `[Batch, Num_KV_Heads, Seq_Len, Head_Dim]` allocated strictly for full attention layers.

The cache manager MUST NOT allocate KV-cache memory tensors for convolution layers, and MUST NOT route sequential token step indices into the convolution ring buffer beyond $K-1$.

**WHY**:
Convolution state requires only the preceding $K-1$ token activations to compute the next output token $y_t = \sum_{j=0}^{K-1} W_j x_{t-j}$. Allocating standard linear sequence buffers for all 40 layers causes a $4\times$ memory footprint explosion at context lengths up to $131,072$. Furthermore, attempting to use sequence index $t$ directly to index into convolution state causes $O(T)$ buffer allocations or out-of-bounds pointer crashes instead of an $O(1)$ cyclic sliding shift.

**WHEN TO APPLY**:
Applies to inference runtimes, vLLM/TGI kernels, TensorRT-LLM plugins, and PyTorch causal decoders implementing hybrid models (e.g., LFM, Mamba-Transformer hybrids, Griffin, Jamba, Hawk).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, List, Optional, Tuple

class HybridStateCache:
    """
    Decoupled Dual-State Cache for Hybrid Short-Conv / GQA Architectures.
    Enforces O(1) static convolution buffer memory while allowing
    linear/paged expansion only on designated attention layers.
    """
    def __init__(
        self,
        batch_size: int,
        layer_types: List[str],
        hidden_size: int,
        num_kv_heads: int,
        head_dim: int,
        conv_kernel_size: int = 3,
        device: torch.device = torch.device("cuda"),
        dtype: torch.dtype = torch.bfloat16
    ):
        self.conv_kernel_size = conv_kernel_size
        self.conv_states: Dict[int, torch.Tensor] = {}
        self.kv_caches: Dict[int, Tuple[torch.Tensor, torch.Tensor]] = {}

        for layer_idx, ltype in enumerate(layer_types):
            if ltype == "conv":
                # Static rolling ring buffer: [B, Hidden, K - 1]
                # conv_L_cache = 3 requires history of length (3 - 1) = 2 tokens
                self.conv_states[layer_idx] = torch.zeros(
                    (batch_size, hidden_size, conv_kernel_size - 1),
                    device=device,
                    dtype=dtype
                )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T04:17:56.077Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797740276077",
    "title": "Hybrid State Cache Dual-Pointer Decoupling Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-liquidai-lfm2.5-24b-a2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8da14f1b3ccb0e7d4ea9d313d2e17ff181325c7ebc6a3ba59407886ea4f91089"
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
        "Harvested/verified timestamp recorded: 2026-12-20T04:17:56.078Z"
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
  "auth_token": "aac55789deca1341c76f56834854a735e84bd191822675e0db6552eba1280769"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

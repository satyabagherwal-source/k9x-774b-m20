# Candidate Directive: [CD-ZJ50] Periodic Full-Attention Anchoring in KV-Compressed Long-Context Systems

<!-- PROVENANCE_START
{
  "source_repository": "hf-baidu-ernie-5.5-flash-base-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:32:23.316Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-baidu-ernie-5.5-flash-base-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-baidu-ernie-5.5-flash-base-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:32:23.316Z`  
> **Learning ID**: `LEARN-EVO-hf-baidu-ernie-5.5-flash-base-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing hierarchical or lossy KV cache compression ratios ($R > 1$) for ultra-long context sequences ($S \ge 128\text{K}$), the architecture **MUST NOT** apply uniform compression across all layers. The system **MUST** interleave uncompressed full-attention anchor layers (ratio token `-2` or $R = 1$) at fixed periodic intervals (at least one uncompressed anchor every 8 layers) and allocate dedicated attention sink biases.

**WHY**:
Uniform lossy compression over deep transformer stacks causes progressive loss of high-frequency positional information and fine-grained token identity (the "needle-in-a-haystack" failure mode). Tokens compressed at layer $L$ compound retrieval inaccuracies through subsequent compressed projections. An uncompressed layer resets the precision floor, re-anchoring query-key inner products against uncompressed positional rotary embeddings (`compress_rope_theta: 160000.0`), preventing attention entropy divergence.

**WHEN TO APPLY**:
Any LLM or MoE serving engine handling context windows $\ge 128\text{K}$ tokens utilizing multi-scale latent attention (MLA), streaming window attention, or sequence downsampling.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class HierarchicalKVCompressionAttention(nn.Module):
    """
    Enforces periodic full-attention anchors within a lossy compressed KV hierarchy.
    compress_ratio: integer compression factor (> 1), or -2 for uncompressed anchor.
    """
    def __init__(
        self,
        layer_idx: int,
        hidden_size: int,
        num_heads: int,
        head_dim: int,
        compress_ratio: int,
        rope_theta: float = 160000.0,
        add_full_attention_sink_bias: bool = True
    ):
        super().__init__()
        self.layer_idx = layer_idx
        self.hidden_size = hidden_size
        self.num_heads = num_heads
        self.head_dim = head_dim
        self.compress_ratio = compress_ratio
        self.is_anchor = (compress_ratio == -2)
        
        # Dedicated attention sink parameter to absorb unbounded softmax energy
        if add_full_attention_sink_bias:
            self.sink_bias = nn.Parameter(torch.zeros(1, num_heads, 1, 1))
        else:
            self.sink_bias = None

        if not self.is_anchor:
            assert compress_ratio > 1 and (compress_ratio & (compress_ratio - 1)) == 0, \
                f"Layer {layer_idx}: compress_ratio must be power-of-two, got {compress_ratio}"
            # 1D Convolution downsampler for KV reduction
            self.kv_compressor = nn.Conv1d(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:32:23.458Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795941143458",
    "title": "Periodic Full-Attention Anchoring in KV-Compressed Long-Context Systems",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-baidu-ernie-5.5-flash-base-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2d82bdf02939d888d0f866e62debd9852d8dc3fe8463fc2a492ca7d8df048844"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:32:23.458Z"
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
  "auth_token": "0dddc04c07d92411d25bd3f4748fc0ef23209d61f005bceb766c880ac852489a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

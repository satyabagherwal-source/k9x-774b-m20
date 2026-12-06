# Candidate Directive: [CD-MBZA] Zero-Redundancy Single-Stream KV Cache Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen-image-2.1-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T05:03:51.928Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen-image-2.1-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen-image-2.1-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T05:03:51.928Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen-image-2.1-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When running transformer-based diffusion models where Guidance Scale $\equiv 1.0$, the model runner MUST allocate and compute conditioning cross-attention keys and values $\mathbf{K}_{ctx}, \mathbf{V}_{ctx}$ exactly ONCE per inference request and pass cached pointers across all denoising iterations.

**WHY**:
At `CFG > 1.0`, systems alternate or combine positive and negative condition tokens, requiring branch logic or batch-doubled memory. At `CFG = 1.0`, cross-attention context is strictly static. Recomputing $\mathbf{W}_k \mathbf{C}$ and $\mathbf{W}_v \mathbf{C}$ on every step introduces $O(S \cdot L_{ctx} \cdot D_{model})$ computational waste and risks VRAM allocator thrashing.

**WHEN TO APPLY**:
Diffusion Transformers (DiT), MM-DiT, and Cross-Attention pipelines operating under single-stream or guidance-free modes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass
from typing import Optional
import torch

@dataclass
class ConditioningKVCache:
    key_states: torch.Tensor
    value_states: torch.Tensor
    is_frozen: bool = False

class CrossAttentionWithPrefixCache(torch.nn.Module):
    def __init__(self, dim: int, num_heads: int):
        super().__init__()
        self.num_heads = num_heads
        self.head_dim = dim // num_heads
        self.to_q = torch.nn.Linear(dim, dim, bias=False)
        self.to_k = torch.nn.Linear(dim, dim, bias=False)
        self.to_v = torch.nn.Linear(dim, dim, bias=False)
        self.to_out = torch.nn.Linear(dim, dim, bias=False)

    def forward(
        self, 
        hidden_states: torch.Tensor, 
        context: Optional[torch.Tensor] = None,
        cache: Optional[ConditioningKVCache] = None
    ) -> tuple[torch.Tensor, Optional[ConditioningKVCache]]:
        b, seq_len, _ = hidden_states.shape
        q = self.to_q(hidden_states).view(b, seq_len, self.num_heads, self.head_dim).transpose(1, 2)

        if cache is not None and cache.is_frozen:
            k = cache.key_states
            v = cache.value_states
        else:
            if context is None:
                raise ValueError("Context must be provided if KV cache is uninitialized or not frozen.")
            ctx_len = context.shape[1]
            k = self.to_k(context).view(b, ctx_len, self.num_heads, self.head_dim).transpose(1, 2)
            v = self.to_v(context).view(b, ctx_len, self.num_heads, self.head_dim).transpose(1, 2)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T05:03:52.085Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796533432085",
    "title": "Zero-Redundancy Single-Stream KV Cache Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen-image-2.1-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "764da457778f6640eb89201056b7919f48d16bb5be44321cc3070ed6b910e059"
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:03:52.085Z"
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
  "auth_token": "247e0ca4d918f42d94abaf662b1484933d0fd5624f15684ce7a9562856ea5004"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

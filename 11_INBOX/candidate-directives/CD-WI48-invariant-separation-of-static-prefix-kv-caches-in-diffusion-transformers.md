# Candidate Directive: [CD-WI48] Invariant Separation of Static Prefix KV Caches in Diffusion Transformers

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen-image-2.1-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:49:20.493Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen-image-2.1-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen-image-2.1-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:49:20.493Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen-image-2.1-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing single-stream or joint-stream Diffusion Transformers (DiTs) with static context (text prompts, system instructions, or fixed image references), the inference engine **MUST** partition the sequence into `[static_prefix, dynamic_latent]` and freeze the static Keys and Values across all sampling timesteps $t \in [T, 0]$. Dynamic latents **MUST NOT** back-propagate attention into mutated prefix cache allocations; cache tensors for static prefixes **MUST** be explicitly marked non-differentiable and allocated in contiguous, non-fragmented VRAM.

**WHY**:
Recomputing attention keys and values for unchanging text prompts and up to 10 reference images at every denoising iteration consumes up to 65% of the total forward pass FLOPS. Conversely, naively mutating an in-place KV cache during diffusion sampling corrupts the static token states when timesteps change, causing semantic drift, spatial warping, and out-of-memory (OOM) fragmentation on long sequences.

**WHEN TO APPLY**:
Apply to any iterative diffusion pipeline (T2I, I2I, video diffusion) utilizing transformer backbones (DiT, UViT, MMDiT) where a subset of the input sequence tokens remains time-invariant across the denoising loop.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Optional, Tuple

class PrefixKVCacheDiTBlock(nn.Module):
    """
    Production-grade single-stream DiT block with zero-copy prefix KV cache reuse.
    Ensures static text/reference tokens are projected once per diffusion trajectory.
    """
    def __init__(self, dim: int, num_heads: int):
        super().__init__()
        self.dim = dim
        self.num_heads = num_heads
        self.head_dim = dim // num_heads
        assert dim % num_heads == 0, "Dimension must be divisible by head count"
        
        self.q_proj = nn.Linear(dim, dim, bias=False)
        self.k_proj = nn.Linear(dim, dim, bias=False)
        self.v_proj = nn.Linear(dim, dim, bias=False)
        self.out_proj = nn.Linear(dim, dim, bias=False)
        
    def forward(
        self,
        hidden_states: torch.Tensor,
        prefix_kv: Optional[Tuple[torch.Tensor, torch.Tensor]] = None,
        is_prefix_step: bool = False
    ) -> Tuple[torch.Tensor, Optional[Tuple[torch.Tensor, torch.Tensor]]]:
        """
        Args:
            hidden_states: [B, Seq_Len, Dim]
            prefix_kv: Optional tuple of (cached_K, cached_V) where shape is [B, Num_Heads, Prefix_Len, Head_Dim]
            is_prefix_step: True during t=T initial pass when computing prefix tokens.
        """
        B, S, D = hidden_states.shape
        
        # Project queries across the full active sequence
        q = self.q_proj(hidden_states).view(B, S, self.num_heads, self.head_dim).transpose(1, 2)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:49:24.525Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155364525",
    "title": "Invariant Separation of Static Prefix KV Caches in Diffusion Transformers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen-image-2.1-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "48f38ac058822a0e6ca8e940bf2618c7c4642bcd8241bc026d9e592e8503841c"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:49:24.533Z"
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
  "auth_token": "1475b2fe3c798d13ba9501f426d0d4b3f6bec2ed771871686f5d10d8576cf514"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

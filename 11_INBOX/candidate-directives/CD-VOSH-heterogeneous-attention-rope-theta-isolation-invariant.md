# Candidate Directive: [CD-VOSH] Heterogeneous Attention RoPE Theta Isolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:21:27.074Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:21:27.074Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning transformer architectures that interleave local windowed attention (`sliding_attention`) with global attention (`full_attention`), the inference engine MUST instantiate and compute separate positional embedding frequencies ($\Theta$) per layer type. Implementations MUST NOT share a singular rotary cache or global $\theta$ parameter across alternating layers.

**WHY**:
Applying a high base theta ($\theta = 1,000,000.0$ with `partial_rotary_factor = 0.25`) to short local sliding windows ($W = 1024$) compresses local positional distance representations into near-orthogonal high-dimensional null spaces, causing severe high-frequency query-key phase mismatch and attention dispersion within local windows. Conversely, applying a low base theta ($\theta = 10,000.0$) across full global layers collapses long-range context (>8k tokens) through catastrophic phase wrapping.

**WHEN TO APPLY**:
Applies to any hybrid multi-stage attention backbone (such as Gemma-4, Qwen-Next, or custom dense/sparse architectures with alternating sliding/full attention blocks) handling sequence lengths up to 256k tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from typing import Dict, Tuple

class HeterogeneousRotaryEmbedding(nn.Module):
    """
    Guarantees strict layer-type parameter isolation for Rotary Position Embeddings.
    Prevents cross-contamination of frequency bases between local sliding windows
    and long-context global attention layers.
    """
    def __init__(
        self,
        dim_sliding: int,
        dim_full: int,
        sliding_theta: float = 10000.0,
        full_theta: float = 1000000.0,
        partial_rotary_factor: float = 0.25,
        max_position_embeddings: int = 262144
    ):
        super().__init__()
        # Isolated configuration for sliding attention
        self.dim_sliding = dim_sliding
        self.sliding_inv_freq = 1.0 / (
            sliding_theta ** (torch.arange(0, dim_sliding, 2).float() / dim_sliding)
        )
        
        # Isolated configuration for global full attention with partial factor
        self.dim_full_rotary = int(dim_full * partial_rotary_factor)
        self.dim_full_pass = dim_full - self.dim_full_rotary
        self.full_inv_freq = 1.0 / (
            full_theta ** (torch.arange(0, self.dim_full_rotary, 2).float() / self.dim_full_rotary)
        )
        self.max_position_embeddings = max_position_embeddings

    def get_cos_sin(
        self, 
        seq_len: int, 
        layer_type: str,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:21:27.230Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796977287230",
    "title": "Heterogeneous Attention RoPE Theta Isolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-gev-26b-decide-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "438376a6ebabc72924af1d98dd3c4009ed827a191760a41087a322caf70f813e"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:21:27.231Z"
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
  "auth_token": "2336b27ce0169fd2a6193d97ff193db3031606d1829037a8a568e6e1eddd4f4a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

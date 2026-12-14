# Candidate Directive: [CD-RYC6] Partial Rotary Embedding (RoPE) Invariant Preservation Under Multimodal Extension

<!-- PROVENANCE_START
{
  "source_repository": "hf-microsoft-frognano-4b-2609-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:05:32.893Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-microsoft-frognano-4b-2609-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-microsoft-frognano-4b-2609-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:05:32.893Z`  
> **Learning ID**: `LEARN-EVO-hf-microsoft-frognano-4b-2609-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing or serving multimodal models with partial rotary embeddings (such as FrogNano's `partial_rotary_factor: 0.25` with `head_dim: 256`), Rotary Position Embeddings MUST be applied ONLY to the leading fraction of the query/key head vectors ($d_{\text{rotary}} = d_{\text{head}} \times \text{factor} = 64$). The remaining subspace ($d_{\text{pass}} = 192$) MUST be preserved bit-for-bit without transformation. Furthermore, during interleaved M-RoPE calculations across multimodal coordinates, rotary application MUST be vectorized along contiguous memory boundaries.

**WHY**:
Applying RoPE to all dimensions when the checkpoint was trained with a `partial_rotary_factor: 0.25` corrupts the non-rotary feature representations, causing complete destruction of perplexity and degenerating agent tool generation into infinite token loops. If dimension splitting is performed with non-contiguous indexing or strided views without proper tensor layouts, PyTorch/Triton kernels will introduce silent memory aliasing bugs across batches.

**WHEN TO APPLY**:
All attention layer implementations handling architectures with `partial_rotary_factor < 1.0` (Qwen-VL, Qwen3.5, FrogNano, ChatGLM).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def apply_partial_rope(
    x: torch.Tensor,       # [Batch, SeqLen, Heads, HeadDim]
    cos: torch.Tensor,     # [Batch, SeqLen, 1, RotaryDim]
    sin: torch.Tensor,     # [Batch, SeqLen, 1, RotaryDim]
    rotary_dim: int        # HeadDim * partial_rotary_factor (e.g. 256 * 0.25 = 64)
) -> torch.Tensor:
    # 1. Contiguous slice partitioning
    x_rotary = x[..., :rotary_dim]
    x_pass = x[..., rotary_dim:]

    # 2. Vectorized rotary transformation on x_rotary
    # Standard rotary: [-x2, x1] formulation
    d = x_rotary.shape[-1]
    x1 = x_rotary[..., : d // 2]
    x2 = x_rotary[..., d // 2 :]
    x_rotated = torch.cat((-x2, x1), dim=-1)

    # 3. Apply phase modulation
    x_rotary_out = (x_rotary * cos) + (x_rotated * sin)

    # 4. Recombine along head_dim axis with exact memory alignment
    return torch.cat((x_rotary_out, x_pass), dim=-1)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly applying RoPE across full head_dim
def unsafe_apply_rope(x, cos, sin):
    # Fails when partial_rotary_factor is 0.25!
    # Destroys identity subspace learned by remaining 75% of head features
    return (x * cos) + (rotate_half(x) * sin)
```

**VERIFICATION METHOD**:
Unit test: Pass a random tensor $X \in \mathbb{R}^{1 \times 16 \times 4 \times 256}$ through `apply_partial_rope`. Assert:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:05:33.077Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239133077",
    "title": "Partial Rotary Embedding (RoPE) Invariant Preservation Under Multimodal Extension",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-microsoft-frognano-4b-2609-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b5f924a2a0bf02fe3a14fff1a367c15e0b71fd55dc9e031e34092aecc4553292"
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
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-14T09:05:33.077Z"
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
  "auth_token": "4306334cb3efcd4797a549935d836954f426968a4e3577e92c674d47400368dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

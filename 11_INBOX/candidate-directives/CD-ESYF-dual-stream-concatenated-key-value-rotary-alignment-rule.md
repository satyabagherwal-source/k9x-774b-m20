# Candidate Directive: [CD-ESYF] Dual-Stream Concatenated Key-Value Rotary Alignment Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-dev-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:11:39.801Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-dev-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:11:39.801Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When computing cross-attention across heterogeneous token sequences (e.g., text tokens $L_{txt}$ and image tokens $L_{img}$) that utilize multi-axis Rotary Position Embeddings (RoPE), implementations **MUST** apply RoPE rotations to each sequence's query and key tensors individually according to their domain-specific coordinate spaces **BEFORE** sequence concatenation along the sequence dimension. Implementations **MUST NOT** concatenate queries or keys prior to RoPE evaluation unless a zero-padded unified coordinate tensor is explicitly materialized.

**WHY**:
Concatenating $K_{txt}$ and $K_{img}$ prior to rotary embedding calculation causes spatial coordinate indices $(h, w)$ to bleed into text 1D coordinate indices, or truncates text coordinates into non-existent 2D spatial patches. This corrupts query-key dot products ($Q K^T$), destroying cross-attention alignments and yielding structural artifacts, text degradation, or complete NaN divergence in downstream layers.

**WHEN TO APPLY**:
Any multimodal transformer model (FLUX, MMDiT, SD3, Chameleon) where text and vision tokens share an attention operator but exist in topologically distinct dimensional coordinate systems (1D linear text vs. 2D/3D grid latents).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from typing import Tuple

def apply_rope_1d(x: torch.Tensor, freqs: torch.Tensor) -> torch.Tensor:
    # x: [B, H, L, D] where D is even
    x_real, x_imag = x.float().reshape(*x.shape[:-1], -1, 2).unbind(-1)
    cos = freqs.cos()
    sin = freqs.sin()
    out = torch.stack([
        x_real * cos - x_imag * sin,
        x_real * sin + x_imag * cos
    ], dim=-1).flatten(-2)
    return out.to(dtype=x.dtype)

def apply_rope_nd(x: torch.Tensor, grid_freqs: torch.Tensor) -> torch.Tensor:
    # grid_freqs precomputed according to explicit (h, w) coordinates
    return apply_rope_1d(x, grid_freqs)

def flux_dual_stream_rope_projection(
    q_img: torch.Tensor, k_img: torch.Tensor,
    q_txt: torch.Tensor, k_txt: torch.Tensor,
    freqs_img: torch.Tensor, freqs_txt: torch.Tensor
) -> Tuple[torch.Tensor, torch.Tensor, torch.Tensor, torch.Tensor]:
    # Invariant: Project independently in respective coordinate frames
    q_img_rot = apply_rope_nd(q_img, freqs_img)
    k_img_rot = apply_rope_nd(k_img, freqs_img)
    q_txt_rot = apply_rope_1d(q_txt, freqs_txt)
    k_txt_rot = apply_rope_1d(k_txt, freqs_txt)
    
    # Safe to concatenate keys along sequence dimension for joint attention
    return q_img_rot, k_img_rot, q_txt_rot, k_txt_rot
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Concatenating keys before RoPE, applying uniform 1D RoPE
k_joint = torch.cat([k_txt, k_img], dim=2) # [B, H, L_txt + L_img, D]
# Catastrophic: 1D RoPE assigns continuous sequence IDs to spatial patches

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:11:39.923Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797149499923",
    "title": "Dual-Stream Concatenated Key-Value Rotary Alignment Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-dev-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ec964feffd7e308a23f687850cc0bdb4504ce6c9e57de84e3751019115b9255d"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:11:39.923Z"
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
  "auth_token": "077745c2bc4355b43d5fb0736d39b3cb61a2f550df069885fd69df5fbd584618"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

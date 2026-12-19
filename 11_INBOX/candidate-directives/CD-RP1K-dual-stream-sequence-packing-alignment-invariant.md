# Candidate Directive: [CD-RP1K] Dual-Stream Sequence Packing Alignment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-schnell-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:59:42.135Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-schnell-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-schnell-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:59:42.135Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-schnell-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing asymmetric multi-modal attention where distinct modality streams merge into a single sequence, systems MUST compute and cache rotary positional embeddings (RoPE) per modality independently based on spatial coordinate grids before tensor concatenation, and MUST NOT compute RoPE on contiguous linear indices of the concatenated sequence.

**WHY**:
Linear RoPE computation over concatenated multimodal sequences $[T_{\text{text}} \,\|\, I_{\text{img}}]$ corrupts spatial periodicity. If image tokens inherit positional offsets shifted by the dynamic length of text tokens ($L_{\text{txt}}$), spatial self-attention collapses. This causes structural smearing, severe aspect ratio drift, and phase-cancellation in cross-attention projections.

**WHEN TO APPLY**:
Apply to any Transformer architecture consuming heterogeneous modalities with non-congruent topologies (e.g., 1D discrete text tokens concatenated with 2D/3D continuous spatial patch tokens).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from einops import rearrange

def apply_multimodal_rope(
    q_txt: torch.Tensor,       # [B, H, L_txt, D]
    k_txt: torch.Tensor,       # [B, H, L_txt, D]
    q_img: torch.Tensor,       # [B, H, L_img, D]
    k_img: torch.Tensor,       # [B, H, L_img, D]
    txt_coords: torch.Tensor,  # [L_txt, 3] -> (temporal, y, x)
    img_coords: torch.Tensor,  # [L_img, 3] -> (temporal, y, x)
    freqs: torch.Tensor        # Frequency basis
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Computes RoPE across orthogonal 3D spatial grids independently for each modality
    prior to key/value sequence concatenation.
    """
    # Compute rotary frequencies for text (1D sequential topology)
    txt_cos, txt_sin = compute_rope_freqs_nd(txt_coords, freqs)
    q_txt_rot = rotate_half_embedding(q_txt, txt_cos, txt_sin)
    k_txt_rot = rotate_half_embedding(k_txt, txt_cos, txt_sin)

    # Compute rotary frequencies for image (2D spatial topology)
    img_cos, img_sin = compute_rope_freqs_nd(img_coords, freqs)
    q_img_rot = rotate_half_embedding(q_img, img_cos, img_sin)
    k_img_rot = rotate_half_embedding(k_img, img_cos, img_sin)

    # Concatenate post-rotation along sequence dimension (dim=2)
    q_joint = torch.cat([q_txt_rot, q_img_rot], dim=2)
    k_joint = torch.cat([k_txt_rot, k_img_rot], dim=2)
    
    return q_joint, k_joint
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Merging tokens first and computing sequential 1D positional encodings.
# Completely breaks 2D geometry and injects text-length-dependent spatial shifts.
tokens = torch.cat([txt_tokens, img_tokens], dim=1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:59:42.340Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670782340",
    "title": "Dual-Stream Sequence Packing Alignment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-schnell-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c1934a70020178b24d6df2b510cf8b51e9c6b5ca2db409935cba6612fc9c6055"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:59:42.341Z"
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
  "auth_token": "8edfc68fc47ecff2824067db002e168e350040afc2eafd7ca3977eab0cd39d47"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

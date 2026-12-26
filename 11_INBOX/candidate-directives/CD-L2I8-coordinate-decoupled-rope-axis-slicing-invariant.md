# Candidate Directive: [CD-L2I8] Coordinate-Decoupled RoPE Axis Slicing Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-black-forest-labs-flux.1-dev-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T10:44:13.209Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-black-forest-labs-flux.1-dev-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T10:44:13.209Z`  
> **Learning ID**: `LEARN-EVO-hf-black-forest-labs-flux.1-dev-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing multidimensional Rotary Position Embeddings (RoPE) across heterogeneous modalities (e.g., spatial image coordinates vs. 1D tokenized text sequences), the system **MUST NOT** assign intersecting coordinate manifolds across modalities, and **MUST** slice coordinate query/key tensors into disjoint frequency bands per dimension, ensuring $\sum_{k=1}^m \text{dim}_k = \frac{d_{\text{head}}}{2}$.

**WHY**:
Assigning overlapping positional coordinate frames or concatenating positions directly before rotary frequency modulation causes cross-modal attention maps to artificially bias image patches toward text positions that share coordinate integers. This produces severe artifacts, including prompt-token geometric ghosts (text leaking visually into image coordinates) and attention weight collapse on sequence boundaries.

**WHEN TO APPLY**:
Apply to any multi-modal DiT, hybrid text-to-audio/video architecture, or unified transformer that mixes 1D sequences with 2D/3D spatial grids under rotary positional attention.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from einops import rearrange

def apply_multimodal_rope(
    q: torch.Tensor,
    k: torch.Tensor,
    pe_image: torch.Tensor,  # Shape: [B, H_img, W_img, 3, D_head // 2]
    pe_text: torch.Tensor    # Shape: [B, L_txt, 3, D_head // 2]
) -> tuple[torch.Tensor, torch.Tensor]:
    """
    Applies 3D rotary embeddings to image and text QK tensors across disjoint coordinate bands.
    pe_image coords: (0, y, x) -> [frame, vertical, horizontal]
    pe_text coords:  (seq_idx, 0, 0) -> distinct non-overlapping axis
    """
    def rotate_half(x: torch.Tensor) -> torch.Tensor:
        x1, x2 = x.chunk(2, dim=-1)
        return torch.cat((-x2, x1), dim=-1)

    def apply_rope_to_stream(x: torch.Tensor, freqs_cos: torch.Tensor, freqs_sin: torch.Tensor) -> torch.Tensor:
        # x: [B, Num_Heads, Seq_Len, Head_Dim]
        # freqs: [B, 1, Seq_Len, Head_Dim]
        return (x * freqs_cos) + (rotate_half(x) * freqs_sin)

    # Invariant: Ensure frequency allocation matches head dimension exactly
    d_head = q.shape[-1]
    assert pe_image.shape[-1] * 2 == d_head, f"RoPE head dim mismatch: {pe_image.shape[-1]*2} != {d_head}"

    # Precomputed complex exponentials decomposed into cos/sin components
    cos_img, sin_img = pe_image.cos(), pe_image.sin()
    cos_txt, sin_txt = pe_text.cos(), pe_text.sin()

    q_img, q_txt = q[:, :, :cos_img.shape[2]], q[:, :, cos_img.shape[2]:]
    k_img, k_txt = k[:, :, :cos_img.shape[2]], k[:, :, cos_img.shape[2]:]

    q_img_rot = apply_rope_to_stream(q_img, cos_img, sin_img)
    k_img_rot = apply_rope_to_stream(k_img, cos_img, sin_img)
    q_txt_rot = apply_rope_to_stream(q_txt, cos_txt, sin_txt)
    k_txt_rot = apply_rope_to_stream(k_txt, cos_txt, sin_txt)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T10:44:13.419Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798281853418",
    "title": "Coordinate-Decoupled RoPE Axis Slicing Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-black-forest-labs-flux.1-dev-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6959c099aa5c840fa02723d45578404757bc873f9245cad357ceb39fa1ae2902"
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
        "Harvested/verified timestamp recorded: 2026-12-26T10:44:13.419Z"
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
  "auth_token": "d4133912f0e955aeafa3c07c9e93ba43116adb860780bef1dc13953b5473c9cf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

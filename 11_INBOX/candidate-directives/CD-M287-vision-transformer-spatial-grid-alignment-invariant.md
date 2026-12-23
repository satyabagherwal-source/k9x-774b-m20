# Candidate Directive: [CD-M287] Vision Transformer Spatial Grid Alignment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T04:22:04.004Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T04:22:04.004Z`  
> **Learning ID**: `LEARN-EVO-hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any Vision Transformer spatial preprocessing pipeline MUST ensure that input tensor dimensions $H$ and $W$ are strictly divisible by the patch kernel size $P$ ($H \pmod P == 0 \land W \pmod P == 0$). If arbitrary dimensions are supplied, the preprocessor MUST apply deterministic padding or fixed spatial re-sampling before tensor tensorization, and positional embedding interpolation MUST be computed in floating-point float32 coordinates to prevent numerical drift across devices.

**WHY**:
In Vision Transformers (specifically ViT-Large with $P=16$), the 2D spatial patch projection layer (`nn.Conv2d(in_channels, embed_dim, kernel_size=16, stride=16)`) discards non-conforming edge pixels if implicit floor rounding occurs, or raises tensor shape mismatch errors when reshaping flattened patch tokens into spatial grids for 2D position embedding or multi-scale attention. Furthermore, interpolating position embeddings with float16 precision yields rounding instabilities that cause catastrophic degradation in attention map entropy.

**WHEN TO APPLY**:
Mandatory for all ViT patch projection layers, dynamic resolution image inference engines, multi-crop data loaders (DINO/iBOT style), and vision-language model (VLM) vision encoders.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F
import math

class PatchGridAligner:
    """
    Enforces spatial dimension divisibility by patch size P and
    computes deterministic bicubic position embedding interpolation.
    """
    def __init__(self, patch_size: int = 16):
        if patch_size <= 0:
            raise ValueError(f"Patch size must be positive, got {patch_size}")
        self.patch_size = patch_size

    def align_tensor_dimensions(self, x: torch.Tensor) -> torch.Tensor:
        """
        Pads input tensor (B, C, H, W) symmetrically or via reflection to
        ensure H % patch_size == 0 and W % patch_size == 0.
        """
        if x.dim() != 4:
            raise ValueError(f"Expected 4D tensor (B, C, H, W), got shape {x.shape}")

        _, _, h, w = x.shape
        pad_h = (self.patch_size - (h % self.patch_size)) % self.patch_size
        pad_w = (self.patch_size - (w % self.patch_size)) % self.patch_size

        if pad_h == 0 and pad_w == 0:
            return x

        # Pad right and bottom to preserve top-left coordinate origin
        return F.pad(x, (0, pad_w, 0, pad_h), mode="reflect")

    @staticmethod
    def interpolate_pos_encoding(
        pos_embed: torch.Tensor,
        num_patches_new_h: int,
        num_patches_new_w: int,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T04:22:04.231Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797999724231",
    "title": "Vision Transformer Spatial Grid Alignment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-facebook-dinov3-vitl16-pretrain-lvd1689m-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0dfcd1adb4c1a6a1d6ee35538249ebe109b06bb25cee3834458acbd39954e81e"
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
        "Harvested/verified timestamp recorded: 2026-12-23T04:22:04.231Z"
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
  "auth_token": "448cc476308af0fe4f354cc95f1b209d231440bc7aef1310f6534e0c527f03ce"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-E9UI] Preprocessor Pipeline Invariant: Image Ingestion Normalization Contract

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-vit-base-patch16-224-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T16:30:31.573Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-vit-base-patch16-224-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-vit-base-patch16-224-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T16:30:31.573Z`  
> **Learning ID**: `LEARN-EVO-hf-google-vit-base-patch16-224-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Every image inference ingestion boundary for ViT **MUST** enforce the following transformation sequence in lockstep:
1. Decode to RGB color space (stripping alpha channels or converting grayscale via luminance preservation).
2. Cast to a continuous floating-point interval $[0.0, 1.0]$.
3. Apply standard-score channel normalization using pre-computed dataset parameters:
   $$\mu = [0.5, 0.5, 0.5], \quad \sigma = [0.5, 0.5, 0.5]$$
   (for JAX original checkpoints) OR ImageNet default:
   $$\mu = [0.485, 0.456, 0.406], \quad \sigma = [0.229, 0.224, 0.225]$$
The preprocessor **MUST NOT** accept raw uint8 $[0, 255]$ arrays directly into tensor projection layers without explicitly scaling by $1/255$.

**WHY**:
Convolutional and linear patch projection layers compute dot products against learned weights calibrated to inputs centered at mean 0 with unit variance. Ingesting $[0, 255]$ unscaled floats drives the activation magnitude into the saturation tails of subsequent operations, inducing catastrophic LayerNorm variance explosion and float16 underflow/overflow.

**WHEN TO APPLY**:
All computer vision ingestion entry points, REST API model serving handlers, batch inference loops, and real-time webcam frame processors.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np
import torch
from PIL import Image

class CanonicalViTPreprocessor:
    def __init__(
        self,
        target_size: tuple[int, int] = (224, 224),
        mean: tuple[float, float, float] = (0.5, 0.5, 0.5),
        std: tuple[float, float, float] = (0.5, 0.5, 0.5),
    ):
        self.target_size = target_size
        self.mean = torch.tensor(mean, dtype=torch.float32).view(3, 1, 1)
        self.std = torch.tensor(std, dtype=torch.float32).view(3, 1, 1)

    def __call__(self, image: Image.Image | np.ndarray) -> torch.Tensor:
        # Step 1: Ensure RGB PIL Image
        if isinstance(image, np.ndarray):
            if image.ndim == 2:  # Grayscale
                image = np.stack([image] * 3, axis=-1)
            elif image.shape[-1] == 4:  # RGBA
                image = image[:, :, :3]
            image = Image.fromarray(image)
        elif image.mode != "RGB":
            image = image.convert("RGB")

        # Step 2: Bicubic Resampling with Anti-Aliasing
        image = image.resize(self.target_size, resample=Image.Resampling.BICUBIC)

        # Step 3: Array conversion & Range normalization to [0.0, 1.0]
        img_np = np.array(image, dtype=np.float32) / 255.0

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T16:30:31.770Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798389031770",
    "title": "Preprocessor Pipeline Invariant: Image Ingestion Normalization Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-vit-base-patch16-224-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6c9c943ad344f762271e7723ef7410a64710cf366e9e71ba33f2897380718572"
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
        "Harvested/verified timestamp recorded: 2026-12-27T16:30:31.770Z"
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
  "auth_token": "2e902e70999c525f9bfda4f28375e974bde352d5cc0d0d723c0e187a62e6d75f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

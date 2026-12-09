# Candidate Directive: [CD-ON58] OKLab Perceptual Loss Smoothing for Discrete Image Tokens

<!-- PROVENANCE_START
{
  "source_repository": "hf-thejagstudio-tessera-small-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:40:37.545Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-thejagstudio-tessera-small-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-thejagstudio-tessera-small-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:40:37.545Z`  
> **Learning ID**: `LEARN-EVO-hf-thejagstudio-tessera-small-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When training categorical cross-entropy objectives over discrete visual palettes, models MUST NOT use uniform or one-hot label smoothing. Target distributions MUST be smoothed using continuous perceptual Euclidean distance ($\Delta E_{\text{OKLab}}$) calculated in the linear-luminance OKLab color space:
$$y_i \propto \exp\left(-\frac{\Delta E_{\text{OKLab}}(c_i, c_{\text{target}})^2}{2\sigma^2}\right)$$
Tokens with $\Delta E > \tau_{\text{cutoff}}$ MUST be assigned zero probability mass.

**WHY**:
Uniform label smoothing treats all palette errors identically: confusing Navy Blue (`#000080`) with Ultramarine (`#040084`) is penalized identically to confusing Navy Blue with Canary Yellow (`#FFEF00`). This causes noisy, desaturated pixel art with hyper-sensitive classification gradients on boundary pixels. OKLab smoothing enforces that perceptual neighbors receive proportional ground-truth probability, stabilizing cross-entropy training and eliminating dithering sparkle artifacts.

**WHEN TO APPLY**:
All discrete representation training regimes for images, video palettes, normal map indices, or UI theme tokenizers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class OKLabPerceptualSmoothingLoss(nn.Module):
    def __init__(self, palette_oklab: torch.Tensor, sigma: float = 0.05, max_neighbors: int = 8):
        super().__init__()
        # palette_oklab: [512, 3] float32 tensor of L, a, b coordinates
        self.num_classes = palette_oklab.shape[0]
        
        # Precompute pair-wise Delta E distance matrix in OKLab space: [512, 512]
        dist_matrix = torch.cdist(palette_oklab, palette_oklab, p=2.0)
        
        # Compute smooth probability distribution for each palette token
        weights = torch.exp(- (dist_matrix ** 2) / (2 * (sigma ** 2)))
        
        # Keep only top-k nearest neighbors to maintain sparse, sharp targets
        topk_weights, topk_indices = torch.topk(weights, k=max_neighbors, dim=-1)
        sparse_targets = torch.zeros_like(weights)
        sparse_targets.scatter_(-1, topk_indices, topk_weights)
        
        # Normalize rows to sum to 1.0 (valid probability distribution)
        self.register_buffer("target_distribution", sparse_targets / sparse_targets.sum(dim=-1, keepdim=True))

    def forward(self, logits: torch.Tensor, targets: torch.Tensor) -> torch.Tensor:
        """
        logits: [B, N, V] where V = 513 (512 colors + 1 mask)
        targets: [B, N] ground truth color token IDs [0..511]
        """
        # Exclude mask token from color palette smoothing
        color_logits = logits[..., :self.num_classes] # [B, N, 512]
        
        # Soft targets: [B, N, 512]
        smooth_targets = self.target_distribution[targets]
        
        # Cross-entropy with soft targets: - sum(q * log_softmax(p))

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:40:37.676Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805637676",
    "title": "OKLab Perceptual Loss Smoothing for Discrete Image Tokens",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-thejagstudio-tessera-small-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6eb8a5ad7d313b6ac2e2fac0ce0a780df509871bbd2f366ddee6aee7f2d8d25f"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:40:37.676Z"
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
  "auth_token": "1663551f505be91db80edda00ecef59579a6cc0491178750aa8c8682a1441c8c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

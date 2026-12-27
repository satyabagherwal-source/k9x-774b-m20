# Candidate Directive: [CD-T0W5] Dual-Tower Representation Normalization & Clamped Scale Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-clip-vit-base-patch32-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T10:10:05.168Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-clip-vit-base-patch32-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T10:10:05.168Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Every multi-modal or dual-tower embedding alignment system MUST apply strict $L_2$ normalization across the feature projection dimension immediately prior to computing cross-attention or dot-product similarity, and MUST enforce an upper saturation bound (clamping) on the inverse temperature logit scale factor ($\tau \le \ln(100)$).

**WHY**:
Without immediate $L_2$ normalization, magnitude variance in unbounded vector spaces dominates directional similarity, causing dot-product logits to scale proportionally to tensor $L_2$ norms rather than semantic congruence. Unclamped exponential scale factors ($e^\tau$) amplify numerical precision overflow in FP16/BF16 pipelines, saturating softmax cross-entropy gradients to zero and causing catastrophic divergence.

**WHEN TO APPLY**:
Apply to any dual-encoder neural architecture (text-vision, text-audio, query-document dense retrieval) computing contrastive loss or cosine distance matrices.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SymmetricContrastiveEmbeddingHead(nn.Module):
    def __init__(self, embed_dim: int, projection_dim: int, logit_scale_init: float = 2.6592):
        super().__init__()
        self.visual_projection = nn.Linear(embed_dim, projection_dim, bias=False)
        self.text_projection = nn.Linear(embed_dim, projection_dim, bias=False)
        # Store logit_scale as learnable parameter in log space
        self.logit_scale = nn.Parameter(torch.ones([]) * logit_scale_init)

    def forward(self, visual_features: torch.Tensor, text_features: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor]:
        # 1. Project to shared metric latent space
        v_proj = self.visual_projection(visual_features)
        t_proj = self.text_projection(text_features)

        # 2. Enforce strict L2 normalization along final dimension
        v_norm = F.normalize(v_proj, p=2, dim=-1, eps=1e-12)
        t_norm = F.normalize(t_proj, p=2, dim=-1, eps=1e-12)

        # 3. Clamp scale factor to prevent exp() overflow and gradient vanishing (max exp(4.6052) = 100)
        with torch.no_grad():
            self.logit_scale.clamp_(max=4.6052)
        
        logit_scale = self.logit_scale.exp()

        # 4. Compute cosine similarity logits
        logits_per_image = torch.matmul(v_norm, t_norm.t()) * logit_scale
        logits_per_text = logits_per_image.t()

        return logits_per_image, logits_per_text
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Calculating similarity on raw unnormalized outputs with unconstrained scale
class BrokenContrastiveHead(nn.Module):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T10:10:05.377Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798366205377",
    "title": "Dual-Tower Representation Normalization & Clamped Scale Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-clip-vit-base-patch32-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f902e72334c866c1e478275877f999528d357e0df8cba0852197a5f29c1c92b2"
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
        "Harvested/verified timestamp recorded: 2026-12-27T10:10:05.378Z"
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
  "auth_token": "4d88beac6af0004a0e127bf40f677ef4b194ed8672ef5d7e4b1c1f376376e479"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

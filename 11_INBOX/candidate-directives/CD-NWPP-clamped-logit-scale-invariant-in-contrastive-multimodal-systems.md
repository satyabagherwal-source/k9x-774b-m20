# Candidate Directive: [CD-NWPP] Clamped Logit Scale Invariant in Contrastive Multimodal Systems

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-clip-vit-base-patch32-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T05:15:06.801Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-clip-vit-base-patch32-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T05:15:06.801Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When computing contrastive cross-entropy loss over normalized embeddings scaled by an exponential parameter $\exp(S_{\text{logit}})$, the exponent $S_{\text{logit}}$ MUST be clamped to a maximum value $\le \ln(100) \approx 4.60517$ (or equivalent upper bound), and the input tensors MUST be cast to `torch.float32` before computing cross-entropy. Systems MUST NOT allow unconstrained gradient updates on exponential scale parameters in mixed-precision (`fp16`/`bf16`) runtimes.

**WHY**:
Unconstrained optimization of `logit_scale` causes numerical instability. In FP16, maximum representable value is $65,504$. If $S_{\text{logit}} > \ln(65504) \approx 11.09$, $\exp(S_{\text{logit}})$ overflows to `+inf`, causing dot products to evaluate to `inf * 1.0 = inf`, propagating `NaN` through the softmax denominator. Furthermore, values of $\exp(S_{\text{logit}}) > 100$ result in peaky distributions where cross-entropy gradients saturate and explode.

**WHEN TO APPLY**:
Any multimodal, metric-learning, or bi-encoder architecture (CLIP, ALIGN, SigLIP, contrastive audio-text models) utilizing exponential learnable temperatures during training or dynamic batch inference.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class NumericallyStableContrastiveLoss(nn.Module):
    def __init__(self, init_logit_scale: float = 2.6592, max_scale: float = 100.0):
        super().__init__()
        self.max_logit_scale = float(torch.log(torch.tensor(max_scale)))
        # Store as parameter initialized to 2.6592 (OpenAI default)
        self.logit_scale = nn.Parameter(torch.tensor(init_logit_scale))

    def forward(self, image_features: torch.Tensor, text_features: torch.Tensor) -> torch.Tensor:
        # 1. Invariant: Guarantee unit vectors
        image_embeds = F.normalize(image_features, p=2, dim=-1, eps=1e-7)
        text_embeds = F.normalize(text_features, p=2, dim=-1, eps=1e-7)

        # 2. Invariant: Clamp logit scale exponent to prevent FP16 overflow
        clamped_scale = torch.clamp(self.logit_scale, max=self.max_logit_scale).exp()

        # 3. Invariant: Compute similarity in float32 precision
        logits_per_image = torch.matmul(image_embeds.float(), text_embeds.float().t()) * clamped_scale.float()
        logits_per_text = logits_per_image.t()

        # 4. Generate symmetric ground-truth targets
        batch_size = image_embeds.size(0)
        labels = torch.arange(batch_size, device=image_embeds.device, dtype=torch.long)

        loss_i = F.cross_entropy(logits_per_image, labels)
        loss_t = F.cross_entropy(logits_per_text, labels)
        return (loss_i + loss_t) / 2.0
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Unclamped scale in mixed precision
class BuggyContrastiveLoss(nn.Module):
    def __init__(self):
        super().__init__()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T05:15:06.969Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797052506969",
    "title": "Clamped Logit Scale Invariant in Contrastive Multimodal Systems",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-clip-vit-base-patch32-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7ea0cf43fc0736ac4f7976b8bc4869b661572eca87b0817322f5b1635a2076bf"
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
        "Harvested/verified timestamp recorded: 2026-12-12T05:15:06.970Z"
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
  "auth_token": "39eb69da573fc96a7165a45554148ed1c56fb43676fb1929baaf3fae96d11c37"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-I5I0] Multi-Modal Cross-Attention Invariant in LoRA Weight Scaling

<!-- PROVENANCE_START
{
  "source_repository": "hf-ashmotv-h3-style-transfer-lora-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:20:52.287Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ashmotv-h3-style-transfer-lora-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ashmotv-h3-style-transfer-lora-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:20:52.287Z`  
> **Learning ID**: `LEARN-EVO-hf-ashmotv-h3-style-transfer-lora-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When injecting low-rank adapters into diffusion pipelines that mix heterogeneous conditioning streams (e.g., text tokens concatenated with visual reference tokens), the adapter forward hook MUST apply separate alpha-scaling factors ($\frac{\alpha_{\text{vis}}}{r}$ vs $\frac{\alpha_{\text{txt}}}{r}$) or normalize token embeddings before projection; it MUST NOT apply an unweighted uniform LoRA delta across the combined sequence without sequence-mask partitioning.

**WHY**:
Visual reference tokens exhibit an $L_2$ norm distribution significantly higher than standard text embeddings (CLIP/T5). Applying a uniform low-rank weight delta $(W + \Delta W)$ indiscriminately across the fused sequence causes the visual token gradients/activations to saturate the cross-attention softmax, causing visual identity leakage (over-conditioning on reference subject morphology) and catastrophic suppression of the text prompt.

**WHEN TO APPLY**:
Applies to any multimodal diffusion transformer (DiT) architecture (MiniMax H3, Wan2.1, CogVideoX, HunyuanVideo) utilizing reference-to-video (Ref2VA) conditioning with LoRA fine-tuning.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MaskedMultimodalLoRALinear(nn.Module):
    """
    Production-grade LoRA injection for fused Multimodal Cross-Attention
    ensuring style transfer does not bleed subject geometry.
    """
    def __init__(
        self,
        base_layer: nn.Linear,
        rank: int = 16,
        alpha_text: float = 16.0,
        alpha_visual: float = 8.0,
    ):
        super().__init__()
        self.base_layer = base_layer
        self.rank = rank
        self.scaling_text = alpha_text / rank
        self.scaling_visual = alpha_visual / rank

        in_features = base_layer.in_features
        out_features = base_layer.out_features

        self.lora_A = nn.Parameter(torch.empty((rank, in_features)))
        self.lora_B = nn.Parameter(torch.zeros((out_features, rank)))

        # Kaiming uniform init for A, zeros for B (yields identity at t=0)
        nn.init.kaiming_uniform_(self.lora_A, a=5 ** 0.5)
        nn.init.zeros_(self.lora_B)

        # Freeze base parameters
        self.base_layer.weight.requires_grad = False
        if self.base_layer.bias is not None:
            self.base_layer.bias.requires_grad = False

    def forward(self, x: torch.Tensor, is_visual_mask: torch.Tensor) -> torch.Tensor:
        """

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:20:52.436Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796466052436",
    "title": "Multi-Modal Cross-Attention Invariant in LoRA Weight Scaling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ashmotv-h3-style-transfer-lora-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a15b3ec60b946807a9b1f92d34b56c1978772794c68e3e774d3f981355f02945"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:20:52.437Z"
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
  "auth_token": "c3b9ace8244618651cf4e171bf95064247f852c06da0f5be8fca4fefb4efbaed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

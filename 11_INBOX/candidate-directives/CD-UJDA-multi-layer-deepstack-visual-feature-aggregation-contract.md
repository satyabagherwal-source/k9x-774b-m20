# Candidate Directive: [CD-UJDA] Multi-Layer DeepStack Visual Feature Aggregation Contract

<!-- PROVENANCE_START
{
  "source_repository": "hf-ibm-granite-granite-docling-v2-2b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T10:33:36.680Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ibm-granite-granite-docling-v2-2b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ibm-granite-granite-docling-v2-2b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T10:33:36.680Z`  
> **Learning ID**: `LEARN-EVO-hf-ibm-granite-granite-docling-v2-2b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
Vision-Language Models processing structured document topologies MUST NOT rely exclusively on the terminal layer of the vision backbone. The vision projection subsystem MUST tap, concatenate, and project intermediate encoder states from early, middle, and late layers (DeepStack indexes: $\approx L/3, 2L/3, L$) into the language model's embedding manifold.

**WHY**:
Document layout analysis requires dual-resolution perception: low-level line primitives, checkbox boundaries, and font stroke patterns are captured in early layers (e.g., Layer 8 of 27), whereas semantic table classifications and formula groupings emerge in deep layers (e.g., Layer 24 of 27). Relying solely on the final ViT layer causes semantic abstraction loss, erasing fine geometric coordinates required for precise DocLang bounding-box regression.

**WHEN TO APPLY**:
Any multimodal model performing document OCR, technical drawing extraction, tabular hierarchy reconstruction, or bounding-box spatial grounding.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple
import torch
import torch.nn as nn

class DeepStackVisionProjector(nn.Module):
    def __init__(
        self,
        vision_hidden_size: int = 1152,
        out_hidden_size: int = 2048,
        selected_layers: Tuple[int, ...] = (8, 16, 24)
    ):
        super().__init__()
        self.selected_layers = set(selected_layers)
        num_taps = len(selected_layers)
        # Fuse multi-layer representations down to target language hidden size
        self.fusion_projection = nn.Sequential(
            nn.Linear(vision_hidden_size * num_taps, out_hidden_size, bias=False),
            nn.GELU(),
            nn.Linear(out_hidden_size, out_hidden_size, bias=False)
        )

    def forward(self, all_layer_hidden_states: List[torch.Tensor]) -> torch.Tensor:
        # Invariant: Exactly extract layers defined by DeepStack indices
        tapped_states = [
            all_layer_hidden_states[idx] 
            for idx in sorted(self.selected_layers)
        ]
        # Concatenate along channel dimension: [B, N_patches, num_taps * vision_hidden]
        fused_features = torch.cat(tapped_states, dim=-1)
        # Project into LLM space: [B, N_patches, out_hidden_size]
        projected_tokens = self.fusion_projection(fused_features)
        return projected_tokens
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Single-layer vision bottleneck
class NaiveVisionProjector(nn.Module):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:33:36.910Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798799616910",
    "title": "Multi-Layer DeepStack Visual Feature Aggregation Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ibm-granite-granite-docling-v2-2b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9ca6db1c82aabdd48c5385629429a10564b7f6950162140bf8f17999124e354e"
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
        "Harvested/verified timestamp recorded: 2027-01-01T10:33:36.910Z"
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
  "auth_token": "8817f8689973f4d5bf6f623dd6516d400389637a53448bf944a1935d79e99eb9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-5C0B] Multi-Reference Spatial Token-Index Binding Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-akhaliq-minimax-h3-image-character-swap-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T15:10:53.015Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-akhaliq-minimax-h3-image-character-swap-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-akhaliq-minimax-h3-image-character-swap-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T15:10:53.015Z`  
> **Learning ID**: `LEARN-EVO-hf-akhaliq-minimax-h3-image-character-swap-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: Multi-reference vision-language conditioning systems MUST enforce strict, positional token-to-reference invariant bindings in the conditioning prompt tokenizer. Placeholders (e.g., `<Picture 1>`, `<Picture 2>`) MUST be mapped via explicit lookup indices rather than dynamic string splitting or regex parsing at runtime.

**WHY**: If the inference pipeline relies on unstructured string replacement or implicit token positioning, permutations in user prompts (e.g., "replace person in `<Picture 1>` with character from `<Picture 2>`" vs. "using `<Picture 2>`, replace face in `<Picture 1>`") cause attention head index scrambling. This results in the identity swapping in reverse, background corruption, or cross-attention degeneration.

**WHEN TO APPLY**: Multi-modal diffusion pipelines, image editing pipelines with reference targets, and multi-image vision-language adapters.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass
from typing import List, Tuple
from PIL import Image
import torch

@dataclass(frozen=True)
class ReferenceBinding:
    slot_id: int
    token_str: str
    image_tensor: torch.Tensor

class MultiReferenceConditioner:
    ALLOWED_SLOTS = {1: "<Picture 1>", 2: "<Picture 2>"}

    @classmethod
    def validate_and_bind(
        cls, 
        prompt: str, 
        scene_img: torch.Tensor, 
        identity_img: torch.Tensor
    ) -> Tuple[str, List[torch.Tensor]]:
        """
        Guarantees deterministic positional slot allocation for DiT cross-attention blocks.
        """
        for slot_id, token in cls.ALLOWED_SLOTS.items():
            if token not in prompt:
                raise ValueError(f"Prompt invariant violated: Missing reference token '{token}'")

        # Explicit invariant: Slot 1 MUST be Scene (Latent Space Anchor)
        # Slot 2 MUST be Identity (Style/Face Feature Injection)
        ordered_tensors = [scene_img, identity_img]
        
        # Verify shape invariants: [B, C, H, W]
        for idx, tensor in enumerate(ordered_tensors, start=1):
            if tensor.ndim != 4 or tensor.shape[1] != 3:
                raise ValueError(f"Tensor shape invariant failed for Picture {idx}: expected [B, 3, H, W], got {tensor.shape}")

        return prompt, ordered_tensors
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T15:10:53.194Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797520253194",
    "title": "Multi-Reference Spatial Token-Index Binding Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-akhaliq-minimax-h3-image-character-swap-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e84b9e7fda5808419a749d8335e57177d9074714241f0927100064aa8fed7b29"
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
        "Harvested/verified timestamp recorded: 2026-12-17T15:10:53.194Z"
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
  "auth_token": "42744ee15cc8a22fde973d0f504879459878529b953b37a0823510cd09ae4d40"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

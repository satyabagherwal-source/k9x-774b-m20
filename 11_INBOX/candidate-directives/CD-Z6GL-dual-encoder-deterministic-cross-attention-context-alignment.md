# Candidate Directive: [CD-Z6GL] Dual-Encoder Deterministic Cross-Attention Context Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:55:29.992Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-stabilityai-stable-diffusion-xl-base-1.0-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:55:29.992Z`  
> **Learning ID**: `LEARN-EVO-hf-stabilityai-stable-diffusion-xl-base-1.0-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In multi-encoder cross-attention architectures, prompt embeddings MUST NOT be concatenated along the feature dimension without explicit assertion of identical context lengths and strict adherence to individual encoder pooling contracts. Secondary pooled representations MUST be verified as 1D feature vectors per batch element and concatenated exclusively into the timestep/micro-conditioning vector pipeline.

**WHY**:
SDXL couples CLIP ViT-L/14 ($d=768$) with OpenCLIP ViT-bigG/14 ($d=1280$). ViT-L emits hidden states from `layer[-2]` while ViT-bigG emits hidden states from `layer[-2]` and its `text_projection` pooled output from `layer[-1]`. Concatenating pooled vectors into the sequence tokens, or omitting end-of-text (EOT) token alignment, desynchronizes cross-attention key-value projection matrices, causing severe semantic drift or matrix multiplication dimensionality exceptions at runtime.

**WHEN TO APPLY**:
Multi-modal pipelines, dual-encoder vision-language architectures, and hybrid diffusion backbones where heterogeneous tokenizers feed a unified cross-attention backbone.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Tuple
import torch

def encode_prompts_sdxl(
    tokenizer_one,
    tokenizer_two,
    text_encoder_one,
    text_encoder_two,
    prompt: str,
    device: torch.device
) -> Tuple[torch.Tensor, torch.Tensor]:
    """
    Safely encodes prompts using dual CLIP encoders enforcing context boundary invariants.
    Returns:
      prompt_embeds: [B, 77, 2048]
      pooled_prompt_embeds: [B, 1280]
    """
    tokenizers = [tokenizer_one, tokenizer_two]
    text_encoders = [text_encoder_one, text_encoder_two]
    prompt_embeds_list = []

    for tokenizer, text_encoder in zip(tokenizers, text_encoders):
        text_inputs = tokenizer(
            prompt,
            padding="max_length",
            max_length=tokenizer.model_max_length,
            truncation=True,
            return_tensors="pt",
        )
        text_input_ids = text_inputs.input_ids.to(device)
        
        # Enforce exact sequence length invariant
        assert text_input_ids.shape[-1] == 77, f"Context mismatch: expected 77, got {text_input_ids.shape[-1]}"

        encoder_output = text_encoder(
            text_input_ids,
            output_hidden_states=True,
        )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:55:30.165Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797152130165",
    "title": "Dual-Encoder Deterministic Cross-Attention Context Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-stabilityai-stable-diffusion-xl-base-1.0-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ca02a9da48d182377f33d0e8efbd249bf73069f1443a6906afee8b2f45b5a677"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:55:30.165Z"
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
  "auth_token": "7ecc67d9f4b2fef48baa8f08afaf8f34bda99f3e0c3e59fb0cc6983d77e52c78"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

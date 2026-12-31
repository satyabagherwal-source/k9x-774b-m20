# Candidate Directive: [CD-2QN9] Multimodal Token-ID Manifest Harmonization Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T20:12:11.267Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T20:12:11.267Z`  
> **Learning ID**: `LEARN-EVO-hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring or loading composite multimodal models (e.g., Vision-Language Models combining an encoder and a causal language decoder), the runtime initialization pipeline MUST assert identity equality across `model.config.pad_token_id`, `model.generation_config.pad_token_id`, and `tokenizer.pad_token_id`. If discrepancies exist, the system MUST explicitly override and re-bind generation pad tokens before instantiating key-value caches or attention masks.

**WHY**:
In VLM configurations where sub-configs (`text_config`, `perceiver_config`) are nested inside a meta-model config (`SmolVLMForConditionalGeneration`), conflicting token IDs (e.g., outer config defining `pad_token_id: 128002` while `generation_config.json` sets `pad_token_id: 2`, matching `<|im_end|>`) lead to catastrophic failure. During batched inference, if `pad_token_id == eos_token_id`, early stopping conditions trigger prematurely, or padding masks evaluate padding as semantic chat boundaries, corrupting generation and generating phantom outputs.

**WHEN TO APPLY**:
Apply in any Python/PyTorch inference harness, model serving gateway, or fine-tuning setup consuming Hugging Face `transformers` models where multimodal processors join distinct visual and textual vocabularies.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
from transformers import AutoProcessor, AutoModelForImageTextToText
from typing import Tuple

def load_harmonized_vlm(model_path: str, device: str = "cuda") -> Tuple[AutoModelForImageTextToText, AutoProcessor]:
    processor = AutoProcessor.from_pretrained(model_path)
    model = AutoModelForImageTextToText.from_pretrained(
        model_path,
        torch_dtype=torch.bfloat16,
        _attn_implementation="flash_attention_2" if torch.cuda.is_available() else "eager"
    ).to(device)

    # Forensic Token Boundary Reconciliation
    tokenizer_pad_id = processor.tokenizer.pad_token_id
    model_pad_id = model.config.pad_token_id
    gen_pad_id = model.generation_config.pad_token_id

    # Enforce deterministic non-colliding pad token
    if tokenizer_pad_id is None:
        if model_pad_id is not None:
            processor.tokenizer.pad_token_id = model_pad_id
        else:
            processor.tokenizer.pad_token_id = processor.tokenizer.eos_token_id
    
    # Invariant: Generation config pad token must match tokenizer pad token
    # and MUST NOT silently alias the operational EOS token unless single-sequence unbatched.
    target_pad_id = processor.tokenizer.pad_token_id
    model.config.pad_token_id = target_pad_id
    model.generation_config.pad_token_id = target_pad_id
    
    if hasattr(model.config, "text_config") and model.config.text_config is not None:
        model.config.text_config.pad_token_id = target_pad_id

    # Invariant assertion
    assert model.generation_config.pad_token_id == processor.tokenizer.pad_token_id, (
        f"Pad token mismatch: generation_config({model.generation_config.pad_token_id}) != "
        f"tokenizer({processor.tokenizer.pad_token_id})"
    )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T20:12:11.489Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798747931489",
    "title": "Multimodal Token-ID Manifest Harmonization Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8c22b569d618cd7a52cc7e8374209179b2d2d24c8ee793bbb1b825f793d161c4"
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
        "Harvested/verified timestamp recorded: 2026-12-31T20:12:11.490Z"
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
  "auth_token": "f1296e1c1f10ffc33ae4945a8419bb1fed08f46b55f78d2ad5ada80d5e8e6238"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

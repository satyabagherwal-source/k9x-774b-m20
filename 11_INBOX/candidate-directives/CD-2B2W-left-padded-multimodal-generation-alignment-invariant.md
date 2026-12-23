# Candidate Directive: [CD-2B2W] Left-Padded Multimodal Generation Alignment Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T12:02:35.865Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T12:02:35.865Z`  
> **Learning ID**: `LEARN-EVO-hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring generation parameters for causal autoregressive models utilizing Multimodal Interleaved RoPE (`mrope_section`), the tokenizer padding side MUST be explicitly configured to `left` (`padding_side: "left"`), and all special vision/audio pad tokens (`<|vision_pad|>`, `<|image_pad|>`) MUST maintain decoupled distinct integer IDs from the causal generation end-of-sequence (`eos_token_id`) and sequence padding (`pad_token_id`) tokens.

**WHY**:
In batched autoregressive inference, right-padding introduces padding tokens into the sequence history prior to completion generation. For standard RoPE, position IDs can be shifted, but for 3D Multimodal RoPE (`mrope_interleaved: true`), the position coordinates are vectors $(t, h, w)$. Right-padding offsets the 3D grid alignment, causing positional interpolation corruption. Furthermore, conflating `pad_token_id` with `eos_token_id` causes premature termination during speculative decoding lookahead in Multi-Token Prediction (MTP).

**WHEN TO APPLY**:
All autoregressive batch generation inference engines using Qwen-VL, DeepSeek-VL, or M-RoPE positional backbones with MTP heads.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from transformers import AutoTokenizer, GenerationConfig

def configure_inference_runtime(
    tokenizer_path: str,
    eos_id: int = 248044,
    pad_id: int = 248055,
    vision_pad_id: int = 248055
) -> tuple[AutoTokenizer, GenerationConfig]:
    tokenizer = AutoTokenizer.from_pretrained(tokenizer_path)
    
    # Enforce strict left padding for batched causal decoding
    tokenizer.padding_side = "left"
    tokenizer.clean_up_tokenization_spaces = False
    
    # Invariant: Disjoint token IDs
    assert eos_id != pad_id, "EOS token ID must not collide with PAD token ID"
    
    generation_config = GenerationConfig(
        eos_token_id=eos_id,
        pad_token_id=pad_id,
        use_cache=True,
        pad_token="<|vision_pad|>"
    )
    
    return tokenizer, generation_config
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL ANTI-PATTERN: Right padding on M-RoPE breaks batch spatial grids
def broken_tokenizer_setup(tokenizer):
    # FORBIDDEN: Default right padding corrupts mrope_section 3D temporal offsets
    tokenizer.padding_side = "right"
    # Setting pad_token equal to eos_token breaks early stopping vs padding differentiation
    tokenizer.pad_token_id = tokenizer.eos_token_id 
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T12:02:36.056Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798027356056",
    "title": "Left-Padded Multimodal Generation Alignment Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "672bfe2347f4e02d862f383a1b9f5022d8574bac5d9771769270fc61b8920262"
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
        "Harvested/verified timestamp recorded: 2026-12-23T12:02:36.056Z"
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
  "auth_token": "75af5f956061ccfaebace1dabb97a43d877111f898abe9c9f3729db2fe69a558"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

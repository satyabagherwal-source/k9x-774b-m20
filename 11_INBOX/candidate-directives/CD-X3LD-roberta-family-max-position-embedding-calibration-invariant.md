# Candidate Directive: [CD-X3LD] RoBERTa-Family Max Position Embedding Calibration Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:10:13.293Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:10:13.293Z`  
> **Learning ID**: `LEARN-EVO-hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When defining or ingesting positional embedding tables for RoBERTa and XLM-RoBERTa architectures, runtime engines MUST set `max_position_embeddings = model_max_length + pad_token_id + 1` (typically $512 + 1 + 1 = 514$) while enforcing sequence token truncation at `model_max_length` (512). Inference wrappers MUST NOT pass sequence tensors of length $> 512$ directly to embedding lookup tables expecting 514 absolute positions without offsetting padding tokens.

**WHY**:
Unlike original BERT which indexes token positions starting at index 0, RoBERTa/XLM-RoBERTa offsets positional indices by `pad_token_id + 1` (position index 0 is reserved for padding tokens; active tokens occupy indices 2 through 513). Passing an un-truncated input of length 513 or 514 creates an effective positional index of $514 + 2 = 516$, causing an immediate CUDA kernel out-of-bounds assertion or memory access violation: `IndexError: index out of range in self`.

**WHEN TO APPLY**:
Whenever initializing custom transformer backends, configuring ONNX exports, writing C++ LibTorch inference runners, or validating Hugging Face configurations for any model inheriting from `xlm-roberta` or `roberta`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from transformers import AutoTokenizer, PretrainedConfig

def validate_roberta_position_invariants(config: PretrainedConfig, tokenizer: AutoTokenizer) -> None:
    """
    Validates the strict positional embedding configuration invariant for RoBERTa architectures.
    """
    expected_pad_offset = config.pad_token_id + 1
    max_context_window = config.max_position_embeddings - expected_pad_offset
    
    # Assert model configuration enforces positional offset logic
    assert config.max_position_embeddings == 514, (
        f"Invalid max_position_embeddings: expected 514, got {config.max_position_embeddings}"
    )
    assert config.pad_token_id == 1, (
        f"Invalid pad_token_id: expected 1 for XLM-RoBERTa, got {config.pad_token_id}"
    )
    assert tokenizer.model_max_length == 512, (
        f"Tokenizer model_max_length must match context window: expected 512, got {tokenizer.model_max_length}"
    )
    
    # Invariant holds: max_context_window == 512
    assert max_context_window == tokenizer.model_max_length, (
        f"Positional mismatch: max position capacity {max_context_window} != tokenizer {tokenizer.model_max_length}"
    )
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER configure tokenizer model_max_length directly equal to max_position_embeddings
tokenizer.model_max_length = config.max_position_embeddings # 514
# When sequence of length 514 is processed, RoBERTa internally computes positions:
# pos = [2, 3, 4, ..., 515] -> Position 514 and 515 exceed embedding weight matrix size 514!
# Results in: RuntimeError: CUDA error: device-side assert triggered
```

**VERIFICATION METHOD**:
Execute sequence boundary verification testing token length limits:
```bash

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:10:13.488Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797063013488",
    "title": "RoBERTa-Family Max Position Embedding Calibration Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "def6bbf6503cbecf6868207c83c96b88f00c638c564a230b6e046e029666b4b1"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:10:13.488Z"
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
  "auth_token": "bab46d7fdb5cbb01f93c4f62b6c854d236023683d06d7b9c0503fedaa0c9591c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-DGRN] Dual EOS-Token Normalization in Multi-Modal Decoders

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-teleocr-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:34:36.127Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-teleocr-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-teleocr-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:34:36.127Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-teleocr-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning Vision-Language Models configured with multiple distinct end-of-sequence token IDs (e.g., `<|im_end|>` and `<|endoftext|>`), generation runtimes MUST register an explicit `StoppingCriteria` list containing all valid terminal token IDs and MUST NOT rely on single-scalar `model.config.eos_token_id` evaluation during inference loop condition checks.

**WHY**:
In `generation_config.json`, TeleOCR explicitly sets `"eos_token_id": [151645, 151643]`. If an inference framework (e.g., custom vLLM runner, ONNX engine, or llama.cpp conversion) extracts `eos_token_id` as an integer scalar (`int(config.eos_token_id)`), it either triggers a runtime `TypeError: int() argument must be a string or a real number, not 'list'`, or silently extracts only the first token (`151645`). If the model hits token `151643` (`<|endoftext|>`), the generation loop fails to terminate, leading to infinite decoding loops, memory exhaustion (OOM), and repetitive token hallucinations up to `max_position_embeddings` (128,000 tokens).

**WHEN TO APPLY**:
Applies to all multi-modal Transformer decoders (specifically Qwen-VL, LLaVA, and DeepSeek architectures) deployed in Python, C++, Rust, or Go serving engines where `eos_token_id` is defined as a sequence or set.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Union, Set
import torch
from transformers import PreTrainedModel, PreTrainedTokenizer, StoppingCriteria, StoppingCriteriaList

class MultiTokenEOSStoppingCriteria(StoppingCriteria):
    """
    Guarantees deterministic termination when a model possesses multiple EOS tokens.
    Extracts and flattens scalar or array-like eos_token_id definitions.
    """
    def __init__(self, stop_token_ids: Union[int, List[int], Set[int]]):
        if isinstance(stop_token_ids, int):
            self.stop_token_ids: Set[int] = {stop_token_ids}
        else:
            self.stop_token_ids: Set[int] = set(stop_token_ids)

    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor, **kwargs) -> bool:
        # Inspect the terminal token generated for each batch entry
        last_tokens = input_ids[:, -1].tolist()
        return all(token in self.stop_token_ids for token in last_tokens)

def resolve_stopping_criteria(
    config_eos_id: Union[int, List[int], None],
    tokenizer_eos_id: Union[int, None]
) -> StoppingCriteriaList:
    extracted_stops: Set[int] = set()
    
    if config_eos_id is not None:
        if isinstance(config_eos_id, list):
            extracted_stops.update(config_eos_id)
        elif isinstance(config_eos_id, int):
            extracted_stops.add(config_eos_id)
            
    if tokenizer_eos_id is not None:
        extracted_stops.add(tokenizer_eos_id)
        
    if not extracted_stops:
        raise ValueError("CRITICAL: Failed to resolve any valid EOS token IDs from model/tokenizer configuration.")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:34:36.320Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797154476320",
    "title": "Dual EOS-Token Normalization in Multi-Modal Decoders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-teleocr-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a6f046b80a59b7a73b1a2e40b65b299cb5aaba218552173e459737ed6cc1ce62"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:34:36.321Z"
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
  "auth_token": "45640989dbbc85b5dd37491fa987944997dfb903a6aafc32a78a3c83bdd042df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

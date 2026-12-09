# Candidate Directive: [CD-FAOZ] Special Token Vocabulary Invariant for Chat-Trained Architectures

<!-- PROVENANCE_START
{
  "source_repository": "hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:57:20.301Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:57:20.301Z`  
> **Learning ID**: `LEARN-EVO-hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When quantizing or repackaging a ChatML-aligned model (such as the Qwen family) into GGUF format, the tokenizer metadata MUST explicitly preserve and declare the exact control token IDs for `<|im_start|>`, `<|im_end|>`, `<|endoftext|>`, and padding tokens. Serializers MUST NOT map `<|im_end|>` to generic EOS (`</s>`) unless the underlying tokenizer configuration expressly marks them as identical token IDs.

**WHY**:
ChatML models are fine-tuned to rely on `<|im_end|>` as the boundary condition for turn completion. If GGUF metadata omits `<|im_end|>` or conflates it with `<|endoftext|>`, the generation loop will fail to match the stopping condition. In an abliterated model where refusal safeguards are absent, the model will hallucinate arbitrary multi-turn dialogues, generate fake user prompts, or exhaust the context window in an infinite generation cycle.

**WHEN TO APPLY**:
Universal invariant for all GGUF conversions of multi-turn chat architectures (Qwen, Yi, DeepSeek, Mistral/Mixtral).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Dict, Any

def validate_qwen_chatml_metadata(tokenizer_config: Dict[str, Any], added_tokens: Dict[str, int]) -> None:
    """
    Enforces tokenizer boundary tokens for Qwen/ChatML GGUF exports.
    """
    required_tokens = ["<|im_start|>", "<|im_end|>", "<|endoftext|>"]
    for token in required_tokens:
        if token not in added_tokens:
            raise KeyError(f"Missing mandatory ChatML control token '{token}' in vocabulary metadata")
    
    # Ensure im_end and endoftext have distinct, non-zero IDs
    im_end_id = added_tokens["<|im_end|>"]
    eos_id = added_tokens["<|endoftext|>"]
    
    if im_end_id == eos_id:
        raise ValueError(
            f"Control token collision: <|im_end|> ({im_end_id}) matches <|endoftext|> ({eos_id}). "
            "Chat boundaries will be corrupted."
        )
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Fallback to default llama-style EOS token
def extract_eos_fallback(tokenizer):
    # BUG: Setting tokenizer.eos_token = "</s>" for Qwen
    # Qwen does not use </s>. This results in missing stop tokens!
    return tokenizer.get("eos_token", "</s>")
```

**VERIFICATION METHOD**:
```python
def test_chatml_stop_token_contract():
    dummy_vocab = {"<|im_start|>": 151644, "<|im_end|>": 151645, "<|endoftext|>": 151643}
    # Should pass without assertion
    validate_qwen_chatml_metadata({}, dummy_vocab)
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:57:20.482Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796810240482",
    "title": "Special Token Vocabulary Invariant for Chat-Trained Architectures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-orcarouter-qwen4-35b-a3b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "edca876daf5673a481d91ffbb2957715dc35278d0ddf4f1a241004070b0e8090"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:57:20.482Z"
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
  "auth_token": "087b496934553a49dc56e39cc3daca52edeb3553723b16ec68ec1f3389d6758c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

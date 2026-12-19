# Candidate Directive: [CD-4AJF] Special-Token Vocabulary Sanitization and EOT Masking

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-meta-llama-3-8b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:13:30.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-meta-llama-3-8b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-meta-llama-3-8b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:13:30.617Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-meta-llama-3-8b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Autoregressive token generation engines MUST enforce explicit, multi-token termination detection across both `<|end_of_text|>` (token ID `128001`) and `<|eot_id|>` (token ID `128009`) during sequence generation, and MUST configure tokenizers to refuse unescaped literal injections of reserved control strings (`<|...|>`) from untrusted user inputs.

**WHY**:
Llama 3 employs distinct structural boundaries for general text completion (`<|end_of_text|>`) versus turn termination (`<|eot_id|>`). Ignoring `<|eot_id|>` results in runaway text generation where the model simulates future conversational rounds or outputs gibberish until context limits are reached. Conversely, failing to sanitize reserved tokens permits prompt injection attacks where user prompts spoof end-of-turn or header tags (`<|start_header_id|>`).

**WHEN TO APPLY**:
All token generation pipelines, inference harness wrappers, and prompt formatters interfacing with Llama 3 models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, List

class Llama3StoppingCriteria:
    def __init__(self, stop_token_ids: Set[int] = None):
        # Explicitly enforce both End-of-Text and End-of-Turn token IDs
        self.stop_token_ids = stop_token_ids or {128001, 128009}
        
    def should_terminate(self, next_token_id: int) -> bool:
        """Evaluates whether the newly generated token triggers stop condition."""
        return next_token_id in self.stop_token_ids

def sanitize_llama3_input(raw_user_input: str) -> str:
    """
    Prevents token-splitting attacks and control-token injection 
    prior to invoking the tokenizer.
    """
    # Escape any literal occurrences of special token syntax
    forbidden_tokens = [
        "<|begin_of_text|>",
        "<|end_of_text|>",
        "<|reserved_special_token_",
        "<|start_header_id|>",
        "<|end_header_id|>",
        "<|eot_id|>"
    ]
    sanitized = raw_user_input
    for token in forbidden_tokens:
        if token in sanitized:
            sanitized = sanitized.replace(token, f"\\{token}")
    return sanitized
```

**NEGATIVE CONSTRAINT**:
```python
# DO NOT USE: Single-token stop criteria relying solely on EOS
def bad_generate_loop(model, tokenizer, prompt_ids, max_tokens=256):
    current_ids = prompt_ids
    for _ in range(max_tokens):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:13:30.842Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797668010842",
    "title": "Special-Token Vocabulary Sanitization and EOT Masking",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-meta-llama-3-8b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c9933ba13532e97a86ede3971dc5c95628db67020c4929151de08690c9ef4f32"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:13:30.842Z"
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
  "auth_token": "983b50c9b535339d067486799f1bdfbe902f1d1a690a8912c2442586948cb049"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

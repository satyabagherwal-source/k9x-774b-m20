# Candidate Directive: [CD-A6UX] Reasoning Loop Compaction Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:50:59.233Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:50:59.233Z`  
> **Learning ID**: `LEARN-EVO-hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When fine-tuning or modifying reasoning tokens in dual-mode (Reasoning / Instruct) LLMs containing `<think>` ... `</think>` tags, token emission handlers MUST enforce a hard maximum token guard on thinking blocks AND emit an invariant end-of-thought marker before processing the generation payload. If thinking block length exceeds $N_{limit}$ tokens, the generation MUST force-inject `</think>\n` into the KV cache and transition the decoding head directly to response mode.

**WHY**:
Compacted or abliterated reasoning models are prone to "thinking collapse" or "infinite contemplation loops" when confronted with complex logic puzzles or ambiguous instructions. Without a rigid structural loop guard, the model emits thousands of circular reasoning steps until exhausting the maximum context window.

**WHEN TO APPLY**:
Applies to inference servers (vLLM, llama.cpp, Ollama, custom FastAPI wrappers) serving hybrid reasoning models (Qwen 3.5/DeepSeek-R1 style architectures).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# reasoning_loop_guard.py
from typing import Generator, List

class ReasoningStateGuard:
    THINK_START_TOKEN_ID: int = 151657  # Example <think> ID
    THINK_END_TOKEN_ID: int = 151658    # Example </think> ID
    DEFAULT_MAX_THINK_TOKENS: int = 1024

    def __init__(self, max_think_tokens: int = DEFAULT_MAX_THINK_TOKENS):
        self.max_think_tokens = max_think_tokens
        self.is_thinking = False
        self.think_token_count = 0

    def process_token(self, token_id: int) -> tuple[int, bool]:
        """
        Processes a generated token ID.
        Returns (output_token_id, forced_break_occurred)
        """
        if token_id == self.THINK_START_TOKEN_ID:
            self.is_thinking = True
            self.think_token_count = 0
            return token_id, False

        if token_id == self.THINK_END_TOKEN_ID:
            self.is_thinking = False
            return token_id, False

        if self.is_thinking:
            self.think_token_count += 1
            if self.think_token_count >= self.max_think_tokens:
                # Force termination of reasoning phase
                self.is_thinking = False
                return self.THINK_END_TOKEN_ID, True

        return token_id, False
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:50:59.384Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796385059384",
    "title": "Reasoning Loop Compaction Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-davidau-qwen3.5-9b-the-defiant-fable-uncensored-heretic-neo-imatrix-max-mtp-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "92e5a7375a2532743ee7da87f5d2a915943cc8069b0f1c6a7182141506500fbe"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:50:59.384Z"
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
  "auth_token": "c9a16db64b9611f5ef6e5212c336ad2d4e63c47174b992114737d2d341382f32"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

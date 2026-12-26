# Candidate Directive: [CD-E1XN] Strict Deterministic End-of-Turn Parsing In Multi-Agent Interleaved Protocols

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T12:30:44.337Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-3.1-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T12:30:44.337Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In tokenizers executing multi-message orchestration with separate header and message boundaries (e.g., Llama-3.1 Instruct Chat template), the generation pipeline **MUST** terminate on the exact token ID representing End-Of-Turn (`<|eot_id|>`, ID: `128009`) or End-Of-Message (`<|eom_id|>`, ID: `128008`), and **MUST NOT** rely on raw whitespace stripping, generic `<|end_of_text|>` (`128001`), or string pattern matching on string-decoded tokens.

**WHY**:
In Llama-3.1, `<|eot_id|>` signals the end of a conversational speaker turn, whereas `<|eom_id|>` signals that the assistant has emitted a tool call payload and expects execution results while retaining conversational ownership. If the generation engine only checks for `<|end_of_text|>`, the model enters an infinite tool execution loop or emits hallucinated tool responses as the user role. Relying on string-based decoding `tokenizer.decode()` introduces race conditions and Unicode partial-byte slicing where token delimiters spanning sub-token boundaries are skipped or corrupted.

**WHEN TO APPLY**:
Every serving runtime, batch inference engine, or proxy agent loop intercepting Llama-3.1 generation output.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, Tuple
import torch

class Llama31StoppingCriteria:
    """
    Deterministic Token-Level Stopping Criteria enforcing EOT / EOM separation.
    """
    def __init__(
        self,
        eot_token_id: int = 128009,   # <|eot_id|>
        eom_token_id: int = 128008,   # <|eom_id|>
        eos_token_id: int = 128001,   # <|end_of_text|>
    ):
        self.stop_token_ids: Set[int] = {eot_token_id, eom_token_id, eos_token_id}
        self.eom_token_id = eom_token_id
        self.eot_token_id = eot_token_id

    def should_terminate(
        self,
        input_ids: torch.LongTensor,
        current_step: int
    ) -> Tuple[bool, str]:
        """
        Evaluates the tail token without string decoding overhead.
        """
        if input_ids.shape[-1] == 0:
            return False, "CONTINUE"
            
        last_token = input_ids[0, -1].item()
        
        if last_token == self.eom_token_id:
            # Yield execution back to tool runner; turn is not finished
            return True, "DISPATCH_TOOL_CALL"
            
        if last_token == self.eot_token_id or last_token in self.stop_token_ids:
            # Full turn ended; yield to user input
            return True, "TURN_COMPLETED"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T12:30:44.554Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798288244554",
    "title": "Strict Deterministic End-of-Turn Parsing In Multi-Agent Interleaved Protocols",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a1ab6c8e984238859331abd150f88e1d7d31c89922243e90ebfc499b724337b6"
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
        "Harvested/verified timestamp recorded: 2026-12-26T12:30:44.554Z"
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
  "auth_token": "377350ed6a228f200954809ab21ac104e37c8e3685a13db8287a8302bc1ff9b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-OAQK] Multi-Sentinel Token Stream Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:15:01.942Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-3.1-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:15:01.942Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Autoregressive inference loops serving structured instruct/chat models **MUST NOT** rely on a singular `model.config.eos_token_id`. The inference runtime **MUST** evaluate termination against an explicit set of Sentinel Stop IDs containing:
1. The global document terminator (`<|end_of_text|>`).
2. The turn terminator (`<|eot_id|>`).
3. Tool execution delimiters (e.g., `<|python_tag|>` or custom tool execution markers) when operating in tool-calling dispatch modes.

Generation loops **MUST** halt on the first emitted token present in this sentinel set:
$$t_{\text{emitted}} \in S_{\text{stop}}, \quad S_{\text{stop}} = \{ \text{id}(\text{EOS}), \text{id}(\text{EOT}), \dots \}$$

**WHY**:
In Llama-3.1, conversational turns terminate with `<|eot_id|>` (`128009`), while `<|end_of_text|>` (`128001`) marks the termination of an entire multi-turn document. If a runtime only halts on `eos_token_id` (`128001`), the model generates past the turn boundary, synthesizes fake user turns, leaks hidden system prompts, hallucinating both sides of the dialogue until the context limit runs out.

**WHEN TO APPLY**:
All inference servers, agent execution loops, and token streaming processors handling Llama-3.1 Instruct models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, Iterable, Generator

class StopSentinelChecker:
    def __init__(self, stop_token_ids: Iterable[int]):
        self._stop_token_ids: Set[int] = set(stop_token_ids)
        if not self._stop_token_ids:
            raise ValueError("stop_token_ids must not be empty")

    def should_terminate(self, token_id: int) -> bool:
        """Evaluates whether the newly decoded token ID triggers an invariant halt."""
        return token_id in self._stop_token_ids

def decode_token_stream(
    token_generator: Generator[int, None, None],
    stop_checker: StopSentinelChecker
) -> Generator[int, None, None]:
    """
    Safely yields generated tokens, terminating execution before
    yielding any token that belongs to the stop sentinel set.
    """
    for token_id in token_generator:
        if stop_checker.should_terminate(token_id):
            return
        yield token_id
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Halting solely on model.generation_config.eos_token_id
def unsafe_inference_loop(model, tokenizer, prompt_ids):
    # If eos_token_id defaults to 128001 (<|end_of_text|>), the generation
    # will run past 128009 (<|eot_id|>), hallucinating conversational turns.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:15:02.107Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797153302107",
    "title": "Multi-Sentinel Token Stream Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "878bf8a84a6a8985c9bb3e1b1dad9fbbb18482442a57c2dbbfdbc5a34c953460"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:15:02.107Z"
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
  "auth_token": "11a91856001de4981c86f535e019c6ecc16da40b04658109318742012fcd7ef5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-373R] Strict Type-Safe Boolean-to-Integer Coercion Rejection in LLM Output Parsers

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T02:21:04.140Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T02:21:04.140Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing structured scoring, token counts, or metric objects returned by LLMs (e.g., OpenAI, Qwen, GLM JSON outputs), parser implementations MUST verify `not isinstance(val, bool)` BEFORE verifying `isinstance(val, (int, float))`. Parsers MUST fail explicitly and trigger structured retries if a boolean primitive is supplied for a numeric field.

**WHY**:
In Python, `bool` is a direct subclass of `int` (`issubclass(bool, int) is True`). Consequently, `isinstance(True, int)` evaluates to `True`, and `isinstance(False, int)` evaluates to `True`. Furthermore, `True == 1` and `False == 0`.
When LLM JSON outputs contain boolean values (e.g., `{"correctness": true}` instead of `{"correctness": 20}`), standard integer validation passes. The downstream pipeline silently converts `true` to `1` out of `20`, artificially cratering the benchmark score or corrupting usage metric tallies without throwing a parsing error.

**WHEN TO APPLY**:
Apply in all benchmark harnesses, LLM output validators, agent tool input parsers, and evaluation pipelines where JSON payloads from LLMs are coerced into numerical domains.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Python: Strict score validation rejecting boolean masquerading as integers
from typing import Any

SCORE_KEYS = ("correctness", "completeness", "relevance", "clarity", "coherence")

class MetricValidationError(ValueError):
    """Raised when an LLM produces non-conformant numeric metrics."""

def parse_llm_scores(payload: dict[str, Any]) -> dict[str, int]:
    if not isinstance(payload, dict) or set(payload.keys()) != set(SCORE_KEYS):
        raise MetricValidationError(f"Payload keys must exactly match {SCORE_KEYS}")

    validated_scores: dict[str, int] = {}
    for key in SCORE_KEYS:
        score = payload.get(key)
        # CRITICAL INVARIANT: Explicitly exclude bool before checking int
        if isinstance(score, bool) or not isinstance(score, int):
            raise MetricValidationError(
                f"Field '{key}' must be a strict integer, got {type(score).__name__}: {score!r}"
            )
        # Domain bounds invariant (Rubric requires 1 through 20)
        if not (1 <= score <= 20):
            raise MetricValidationError(
                f"Field '{key}' out of rubric bounds [1, 20]: {score}"
            )
        validated_scores[key] = score

    return validated_scores
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER do this: Python's bool inheritance allows True -> 1 and False -> 0 silently!
def parse_scores_vulnerable(payload: dict[str, Any]) -> dict[str, int]:
    scores = {}
    for key in ("correctness", "completeness"):
        val = payload[key]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T02:21:04.310Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797560464310",
    "title": "Strict Type-Safe Boolean-to-Integer Coercion Rejection in LLM Output Parsers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai-zvec-grep-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "999d6fae2d3fea36bac30c64a3fdca88ba68cc22b0f8a695b54e6228a40f69cc"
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
        "Harvested/verified timestamp recorded: 2026-12-18T02:21:04.310Z"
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
  "auth_token": "3ec9ea87baa311efa9bae3bad9c34a9fa027d52362b0208e73f65cf102298b16"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

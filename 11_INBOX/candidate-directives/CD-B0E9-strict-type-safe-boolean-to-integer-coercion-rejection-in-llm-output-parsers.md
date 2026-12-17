# Candidate Directive: [CD-B0E9] Strict Type-Safe Boolean-to-Integer Coercion Rejection in LLM Output Parsers

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai/zvec-grep",
  "source_url": "https://github.com/zvec-ai/zvec-grep",
  "source_version": "de5d591b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T10:07:22.305Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-zvec-ai-zvec-grep",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep) (Revision: `de5d591b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T10:07:22.305Z`  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        # VULNERABILITY: If LLM returns {"correctness": True}, isinstance(True, int) is TRUE!
        # Result: score is set to 1, corrupting metrics.
        if isinstance(val, int) and 1 <= val <= 20:
            scores[key] = val
        else:
            raise ValueError("Not an integer")
    return scores
```

**VERIFICATION METHOD**:
Automated unit test with negative and boundary assertions:
```python
import pytest

def test_reject_boolean_scores():
    malformed_llm_response = {
        "correctness": True, # Must be rejected
        "completeness": 18,
        "relevance": 20,
        "clarity": 15,
        "coherence": 17,
    }
    with pytest.raises(MetricValidationError, match="must be a strict integer, got bool"):
        parse_llm_scores(malformed_llm_response)
        
    zero_response = malformed_llm_response | {"correctness": 0}
    with pytest.raises(MetricValidationError, match="out of rubric bounds"):
        parse_llm_scores(zero_response)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:07:22.304Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502042304",
    "title": "Strict Type-Safe Boolean-to-Integer Coercion Rejection in LLM Output Parsers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "zvec-ai/zvec-grep",
    "source_uri": "https://github.com/zvec-ai/zvec-grep",
    "source_version": "HEAD",
    "content_hash": "b6b840ff4ccf139906b6dcbbcda0f48d50c61ce6016b83c6b7d71870c6e0a429"
  },
  "evidence_fingerprint": "94110ab92c61e587",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/2)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:07:22.304Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "f23478b3a06a77d60e2cecebddcecde1d52e346183a61bc1a1da0be85a3b2126"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

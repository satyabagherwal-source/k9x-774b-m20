# Candidate Directive: [CD-ZY5O] skip LLM extraction when the final answer is valid JSON (DRO

<!-- PROVENANCE_START
{
  "source_repository": "droidrun/mobilerun",
  "source_url": "https://github.com/droidrun/mobilerun",
  "source_version": "5b93756c",
  "license": "MIT",
  "timestamp": "2026-12-11T21:28:35.244Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-droidrun-mobilerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [droidrun/mobilerun](https://github.com/droidrun/mobilerun) (Revision: `5b93756c`).  
> **License**: MIT | **Timestamp**: `2026-12-11T21:28:35.244Z`  
> **Learning ID**: `learn-github-droidrun-mobilerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `mobilerun/agent/oneflows/structured_output_agent.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in droidrun/mobilerun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6fe345a4`: structured-output): skip LLM extraction when the final answer is valid JSON (DRO-4207). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `mobilerun/agent/oneflows/structured_output_agent.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
"""Validate whole-answer JSON before asking the LLM to extract it.
Fall back on errors, non-finite output, or unmatched containers (lists match by position).
Nonempty model objects need a recognized field, validation alias, or retained extra;
if any keys are discarded, at least one recognized input value must be non-null.
from math import isfinite
from pydantic import AliasChoices, AliasPath, BaseModel, RootModel, ValidationError
from pydantic_core import PydanticUndefined, from_json
def _has_non_finite_float(value: object) -> bool:
    if isinstance(value, float):
        return not isfinite(value)
    if isinstance(value, dict):
        return any(_has_non_finite_float(item) for item in value.values())
    if isinstance(value, list):
        return any(_has_non_finite_float(item) for item in value)
    return False

class StructuredOutputAgent(Workflow):
    """Extract structured output from a final answer."""
    @classmethod
    def _recognizes_input_objects(cls, answer: object, validated: object) -> bool:
        if isinstance(validated, RootModel):
            return cls._recognizes_input_objects(answer, validated.root)
        if isinstance(answer, list):
            if not 
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
"""
StructuredOutputAgent - Extract structured data from final answers.

Takes a raw text answer and a Pydantic model, uses structured_predict()
to extract structured data from the text.
from pydantic import BaseModel
class StructuredOutputAgent(Workflow):
    """
    Agent that extracts structured output from text answers.
    Uses LLM.structured_predict() to parse text into Pydantic models.
    """
        """
        Extract structured output using structured_predict().
        """
            # Create prompt for extraction
            prompt = PromptTemplate(
                "Extract structured information from the f
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6fe345a4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T21:28:35.242Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797024515242",
    "title": "skip LLM extraction when the final answer is valid JSON (DRO",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "droidrun/mobilerun",
    "source_uri": "https://github.com/droidrun/mobilerun",
    "source_version": "HEAD",
    "content_hash": "66cbee4a782a7cdbff763b0dd1d3b43ca1afbb3afa9e5fc7b718ad644744842c"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T21:28:35.242Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "2c4a816a6aa4c86be248bb7a4f5b21aa0a1bd8a6fb611be7558627e8a04923de"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

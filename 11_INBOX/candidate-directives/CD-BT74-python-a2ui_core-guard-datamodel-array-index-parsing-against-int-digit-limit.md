# Candidate Directive: [CD-BT74] python/a2ui_core): guard DataModel array index parsing against int digit limit

<!-- PROVENANCE_START
{
  "source_repository": "a2ui-project-a2ui-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T04:16:24.028Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-a2ui-project-a2ui-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [a2ui-project-a2ui-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T04:16:24.028Z`  
> **Learning ID**: `LEARN-EVO-a2ui-project-a2ui-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `python/a2ui_core/src/a2ui/core/state/data_model.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in a2ui-project/a2ui. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `da6f3016`: python/a2ui_core): guard DataModel array index parsing against int digit limit. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/a2ui_core/src/a2ui/core/state/data_model.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import sys
NUMERIC_PATTERN = re.compile(r"^(?:0|[1-9][0-9]*)\Z")
# Upper bound on decimal digits for any valid in-memory Python list index.
_MAX_LIST_INDEX_DIGITS: Final[int] = len(str(sys.maxsize))

def _try_parse_list_index(token: str, list_len: int) -> int | None:
    """Parses a numeric array index within ``[0, list_len)``, or returns None."""
    if len(token) > _MAX_LIST_INDEX_DIGITS or not NUMERIC_PATTERN.fullmatch(token):
        return None
    idx = int(token)
    return idx if idx < list_len else None


    if not NUMERIC_PATTERN.fullmatch(token):
    # A canonical index (no leading zeros) with more digits than MAX_ARRAY_INDEX
    # is out of range. Skipping int() avoids CPython's int_max_str_digits ValueError.
    index = (
        MAX_ARRAY_INDEX + 1 if len(token) > len(str(MAX_ARRAY_INDEX)) else int(token)
    )
            current = [] if NUMERIC_PATTERN.fullmatch(tokens[i + 1]) else {}
            elif isinstance(current, list):
                idx = _try_parse_list_index(token, len(current))
                if idx is not None:
            elif isinstance(current, list):
                idx = _try_parse_list_index(token, len(current))
                if idx is not N
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
NUMERIC_PATTERN = re.compile(r"^(?:0|[1-9][0-9]*)$")
    if not NUMERIC_PATTERN.match(token):
    index = int(token)
            current = [] if NUMERIC_PATTERN.match(tokens[i + 1]) else {}
            elif isinstance(current, list) and NUMERIC_PATTERN.match(token):

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T04:16:24.202Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797394584202",
    "title": "python/a2ui_core): guard DataModel array index parsing against int digit limit",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "a2ui-project-a2ui-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "528d16b1fc4971d5c5c392fe70101537b55c6caa7bfdab8163e76a35aa8616d4"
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
        "Harvested/verified timestamp recorded: 2026-12-16T04:16:24.203Z"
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
  "auth_token": "773fdde413d9bbd8787fdabe408f5c5dc540ff9f8e5fb623002ef2d4be92bd45"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

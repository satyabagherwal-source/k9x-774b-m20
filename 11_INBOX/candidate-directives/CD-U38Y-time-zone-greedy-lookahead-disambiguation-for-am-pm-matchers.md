# Candidate Directive: [CD-U38Y] Time-Zone Greedy Lookahead Disambiguation for AM/PM Matchers

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-sleepytoken-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T08:28:57.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-sleepytoken-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-sleepytoken-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T08:28:57.730Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-sleepytoken-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing civil clock times accompanied by alphanumeric timezone identifiers using regular expressions, an ambiguous period token (e.g., `am` or `pm`) MUST NOT match against the prefix of an alphanumeric timezone or continent name (such as `America/New_York` or `amendments`). The regex MUST enforce boundary constraints where `am` followed by five or more characters is treated as an arbitrary identifier rather than an ante-meridiem marker.

**WHY**:
Without boundary length caps or strict negative lookahead, a non-delimited or weakly delimited regex will match the `Am` of `America` as the period `am`. In 24-hour time notations (e.g., `12:30 America/New_York`), `12:30` combined with the falsely matched `am` causes 12:30 PM to be transformed into `00:30`, corrupting scheduler timelines by exactly 12 hours.

**WHEN TO APPLY**:
Natural language and unstructured log parsers extracting timestamp/duration resets from free-form LLM error output.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use regex::Regex;

// Matches 12-hour or 24-hour times followed by optional zone designations.
// `am` is constrained: either `p.m.`/`a.m.`, non-word-boundary `\Bam`, or `am` followed by at most
// 4 characters (allowing timezone tags like `amCEST`, but rejecting `America/New_York`).
pub fn construct_clock_regex() -> Result<Regex, regex::Error> {
    Regex::new(
        r"(?i)(?:resets?|reset at|retry at)\s+(\d{1,2})(?::(\d{2}))?(?:\s*(p\.?m\.?|\Ba\.?m\.?|a\.?m(?:\.|[a-z]{0,4}\b)))?(?:\s*\(?([a-z]+/[a-z0-9_+\-/]+|[a-z]{1,5}(?:[+-]\d{1,2}(?::?\d{2})?)?)\)?)?"
    )
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Greedy period matcher capturing prefixes of timezones.
// Here `([ap]\.?m\.?)?` lazily or greedily matches `Am` in `America/New_York`.
let bad_re = Regex::new(
    r"(?i)resets? at (\d{1,2})(?::(\d{2}))?\s*([ap]\.?m\.?)?\s*([a-z]+/[a-z0-9_+\-/]+)?"
).unwrap();
let caps = bad_re.captures("resets at 12:30 America/New_York").unwrap();
// caps[3] incorrectly yields "Am"!
// 12:30 parsed with "am" becomes 00:30 (midnight instead of noon).
```

**VERIFICATION METHOD**:
Property test asserting that `12:30 America/New_York` never produces an hour component of `0`:
```rust
#[test]
fn test_no_america_am_collision() {
    let re = construct_clock_regex().unwrap();
    let text = "resets at 12:30 America/New_York";
    let caps = re.captures(text).expect("Must match input");
    let period = caps.get(3).map(|m| m.as_str());
    assert_eq!(period, None, "Prefix of 'America' must not be captured as 'am'");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:28:57.970Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798878537970",
    "title": "Time-Zone Greedy Lookahead Disambiguation for AM/PM Matchers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman-sleepytoken-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "93fc2799f454d0947254c846af3d26ed904fa0b92f30c9e04c378bef65bb404b"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:28:57.970Z"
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
  "auth_token": "440b324405135b7ed172ef0337a6a90d02790d22043d9294ae7b8f6e0e74215b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

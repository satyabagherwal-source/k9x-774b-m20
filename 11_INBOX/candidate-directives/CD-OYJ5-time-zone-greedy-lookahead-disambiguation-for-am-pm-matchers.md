# Candidate Directive: [CD-OYJ5] Time-Zone Greedy Lookahead Disambiguation for AM/PM Matchers

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/sleepytoken",
  "source_url": "https://github.com/erkamyaman/sleepytoken",
  "source_version": "53d09fa0",
  "license": "MIT",
  "timestamp": "2027-01-02T08:24:58.577Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-sleepytoken",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken) (Revision: `53d09fa0`).  
> **License**: MIT | **Timestamp**: `2027-01-02T08:24:58.577Z`  
> **Learning ID**: `learn-github-erkamyaman-sleepytoken`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2027-01-02T08:24:58.576Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798878298576",
    "title": "Time-Zone Greedy Lookahead Disambiguation for AM/PM Matchers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/sleepytoken",
    "source_uri": "https://github.com/erkamyaman/sleepytoken",
    "source_version": "HEAD",
    "content_hash": "93fc2799f454d0947254c846af3d26ed904fa0b92f30c9e04c378bef65bb404b"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:24:58.576Z"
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
  "auth_token": "3ab599ec7cb92f086df318b7232daa26feb1b397325c36d80e834622f848a317"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

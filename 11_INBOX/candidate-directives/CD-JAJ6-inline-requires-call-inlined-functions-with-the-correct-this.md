# Candidate Directive: [CD-JAJ6] Inline requires: Call inlined functions with the correct `this`

<!-- PROVENANCE_START
{
  "source_repository": "react-metro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T10:39:29.870Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-metro-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-metro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T10:39:29.870Z`  
> **Learning ID**: `LEARN-EVO-react-metro-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/metro-transform-plugins/src/__tests__/__snapshots__/inline-requires-plugin-test.js.snap`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react/metro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2abd17d5`: Inline requires: Call inlined functions with the correct `this`. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/metro-transform-plugins/src/__tests__/__snapshots__/inline-requires-plugin-test.js.snap`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
  return (0, require(\\"foo\\").a)() + (0, require(\\"foo\\").b)();
  if ((0, require(\\"foo\\").b)()) {
    (0, require(\\"foo\\").a)();
(0, require(\\"foo\\").a)();
(0, require(\\"foo\\")[\\"d-e\\"])();
    c ? (0, require(\\"./a\\").a)(c.toString()) : (0, require(\\"./a\\").a)(\\"No c!\\");
(0, require(require.resolve(\\"Foo\\")).bar)();
  return (0, (_foo || (_foo = require(\\"foo\\"))).a)() + (0, _foo.b)();
  if ((0, (_foo || (_foo = require(\\"foo\\"))).b)()) {
    (0, (_foo || (_foo = require(\\"foo\\"))).a)();
(0, (_foo || (_foo = require(\\"foo\\"))).a)();
(0, _foo[\\"d-e\\"])();
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
  return require(\\"foo\\").a() + require(\\"foo\\").b();
  if (require(\\"foo\\").b()) {
    require(\\"foo\\").a();
require(\\"foo\\").a();
require(\\"foo\\")[\\"d-e\\"]();
    c ? require(\\"./a\\").a(c.toString()) : require(\\"./a\\").a(\\"No c!\\");
require(require.resolve(\\"Foo\\")).bar();
  return (_foo || (_foo = require(\\"foo\\"))).a() + _foo.b();
  if ((_foo || (_foo = require(\\"foo\\"))).b()) {
    (_foo || (_foo = require(\\"foo\\"))).a();
(_foo || (_foo = require(\\"foo\\"))).a();
_foo[\\"d-e\\"]();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2abd17d5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T10:39:30.065Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798108770065",
    "title": "Inline requires: Call inlined functions with the correct `this`",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-metro-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3dbf0081941102e155a3619501994542d4cdaea0072cd3dd252cc8f1bc64d5b5"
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
        "Harvested/verified timestamp recorded: 2026-12-24T10:39:30.065Z"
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
  "auth_token": "67dec908ed9781fc77365848e641006cb9df09d962accf392354b96e714b3c53"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

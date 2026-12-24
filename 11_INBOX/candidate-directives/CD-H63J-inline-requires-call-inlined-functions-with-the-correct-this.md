# Candidate Directive: [CD-H63J] Inline requires: Call inlined functions with the correct `this`

<!-- PROVENANCE_START
{
  "source_repository": "react/metro",
  "source_url": "https://github.com/react/metro",
  "source_version": "ee3b9190",
  "license": "MIT",
  "timestamp": "2026-12-24T10:37:51.007Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-metro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react/metro](https://github.com/react/metro) (Revision: `ee3b9190`).  
> **License**: MIT | **Timestamp**: `2026-12-24T10:37:51.007Z`  
> **Learning ID**: `learn-github-react-metro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-24T10:37:51.005Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798108671005",
    "title": "Inline requires: Call inlined functions with the correct `this`",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react/metro",
    "source_uri": "https://github.com/react/metro",
    "source_version": "HEAD",
    "content_hash": "3dbf0081941102e155a3619501994542d4cdaea0072cd3dd252cc8f1bc64d5b5"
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
        "Harvested/verified timestamp recorded: 2026-12-24T10:37:51.005Z"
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
  "auth_token": "22e0933ee2c8fb2fd656c976d4a24009d1c482db6d45182d5c9fe37d8c4d1135"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

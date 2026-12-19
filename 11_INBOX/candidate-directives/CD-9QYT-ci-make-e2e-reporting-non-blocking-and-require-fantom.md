# Candidate Directive: [CD-9QYT] [CI] Make E2E reporting non-blocking and require Fantom

<!-- PROVENANCE_START
{
  "source_repository": "react-react-native-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T21:21:34.477Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-react-react-native-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react-react-native-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T21:21:34.477Z`  
> **Learning ID**: `LEARN-EVO-react-react-native-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflow-scripts/__tests__/release-ci-test.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in react/react-native. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0b614430`: [CI] Make E2E reporting non-blocking and require Fantom. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflow-scripts/__tests__/release-ci-test.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
  it('has no per-suite reporting jobs in the expanded Test All graph', () => {
const fantomAttempts = {
  FANTOM: 'run_fantom_tests',
  FANTOM_RETRY_1: 'run_fantom_tests_retry_1',
  FANTOM_RETRY_2: 'run_fantom_tests_retry_2',
};

describe('native builds gate', () => {
  const gateJob = workflow.jobs.native_builds_gate;
  const [releaseStep, fantomStep] = gateJob.steps;
  it('waits for release prerequisites and Fantom but not E2E', () => {
      HERMES_RESULT: 'resolve_hermes_version',
    expect([...gateJob.needs].sort()).toEqual(
      [...Object.values(jobs), ...Object.values(fantomAttempts)].sort(),
    );
      expect(releaseStep.env[variable]).toBe(`\${{ needs.${job}.result }}`);
    expect(releaseStep.env.ANY_CODE_CHANGE).toBe(
    expect(fantomStep.env.SHOULD_TEST_FANTOM).toBe(
      '${{ needs.check_code_changes.outputs.should_test_fantom }}',
    );
    for (const [variable, job] of Object.entries(fantomAttempts)) {
      expect(fantomStep.env[`${variable}_RESULT`]).toBe(
        `\${{ needs.${job}.result }}`,
      );
      expect(fantomStep.env[`${variable}_STATUS`]).toBe(
        `\${{ needs.${job}.outputs.status }}`,
      );
    }
    return spawnSync('/bin/bash', ['-
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  it('has no reporting jobs in the complete expanded Test All graph', () => {
describe('release build gate', () => {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T21:21:34.658Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797715294658",
    "title": "[CI] Make E2E reporting non-blocking and require Fantom",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react-react-native-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e6537b884ce1be191c080818a782f474f6a401c1f96079c808ceac2bfe2a7fc7"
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
        "Harvested/verified timestamp recorded: 2026-12-19T21:21:34.659Z"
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
  "auth_token": "192227cea7e69cc06a6d3f62a1742cba12c8ec46d9e34ee782663826474b1b91"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

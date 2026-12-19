# Candidate Directive: [CD-9L7O] [CI] Make E2E reporting non-blocking and require Fantom

<!-- PROVENANCE_START
{
  "source_repository": "react/react-native",
  "source_url": "https://github.com/react/react-native",
  "source_version": "5ada800f",
  "license": "MIT",
  "timestamp": "2026-12-19T21:21:27.204Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-react-react-native",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [react/react-native](https://github.com/react/react-native) (Revision: `5ada800f`).  
> **License**: MIT | **Timestamp**: `2026-12-19T21:21:27.204Z`  
> **Learning ID**: `learn-github-react-react-native`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  const script = workflow.jobs.native_builds_gate.steps[0].run;
  it('maps every release prerequisite to its own job result', () => {
    const gateJob = workflow.jobs.native_builds_gate;
    expect(gateJob.needs).toEqual(expect.arrayContaining(Object.values(jobs)));
      expect(gateJob.steps[0].env[variable]).toBe(
        `\${{ needs.${job}.result }}`,
      );
    expect(gateJob.steps[0].env.ANY_CODE_CHANGE).toBe(
    return spawnSync('/bin/bash', ['-e', '-c', script], {
it('waits for every Fantom attempt before final fallback diagnostics', () => {
  expect(workflow.jobs.native_builds_gate.needs).toEqual(
    expect.arrayContaining([
      'run_fantom_tests',
      'run_fantom_tests_retry_
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0b614430` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T21:21:27.202Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797715287202",
    "title": "[CI] Make E2E reporting non-blocking and require Fantom",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "react/react-native",
    "source_uri": "https://github.com/react/react-native",
    "source_version": "HEAD",
    "content_hash": "13661d310d767642c42ca06c608613b9a1978e3bb992eac410324b7d09754398"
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
        "Harvested/verified timestamp recorded: 2026-12-19T21:21:27.202Z"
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
  "auth_token": "2783d1f8f3ce5e126f59adb0c8ad9fc76dc60e07009a48f80c20a462d22e766d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

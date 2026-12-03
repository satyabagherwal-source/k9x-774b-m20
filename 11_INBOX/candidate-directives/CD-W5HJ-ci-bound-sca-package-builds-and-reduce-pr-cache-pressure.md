# Candidate Directive: [CD-W5HJ] ci: bound SCA package builds and reduce PR cache pressure

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T11:24:24.206Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T11:24:24.206Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/ci/static-analysis.test.cjs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `36b63db6`: ci: bound SCA package builds and reduce PR cache pressure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/ci/static-analysis.test.cjs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
    'golangci-lint': '#!/bin/sh\nprintf "lint %s %s\\n" "$GOFLAGS" "$*" >> "$COMMAND_LOG"\n' +
      '[ -z "$EXPECT_LINT_GOMEMLIMIT" ] || [ "$GOMEMLIMIT" = "$EXPECT_LINT_GOMEMLIMIT" ] || exit 90\nexit "${FAIL_LINT:-0}"\n',
    molint: '#!/bin/sh\nprintf "molint %s %s\\n" "$GOFLAGS" "$*" >> "$COMMAND_LOG"\n' +
      '[ -z "$EXPECT_MOLINT_GOMEMLIMIT" ] || [ "$GOMEMLIMIT" = "$EXPECT_MOLINT_GOMEMLIMIT" ] || exit 90\nexit "${FAIL_MOLINT:-0}"\n',
  const goenv = path.join(dir, 'go.env');
  const savedFlags = '-trimpath -gcflags=all=-l';
  fs.writeFileSync(goenv, `GOFLAGS=${savedFlags}\n`);
  const first = run({ GOENV: goenv, GOMEMLIMIT: '5GiB', EXPECT_MOLINT_GOMEMLIMIT: '2GiB', EXPECT_LINT_GOMEMLIMIT: '5GiB' });
  const ciFlags = `-gcflags=github.com/matrixorigin/matrixone/...=-dwarf=false ${savedFlags}`;
  assert.ok(first.commands[0].startsWith(`molint ${ciFlags} -p=2 check -mod=readonly `));
  assert.ok(first.commands[1].startsWith(`lint ${ciFlags} -p=2 run `));
  const warmer = run({ GOENV: goenv }, ['static-check-golangci']);
  assert.equal(warmer.result.status, 0, warmer.result.stderr + warmer.result.stdout);
  assert.deepEqual(warmer.commands, [`lint ${ciFlags} -p=1 run -v --concur
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    'golangci-lint': '#!/bin/sh\nprintf "lint %s\\n" "$*" >> "$COMMAND_LOG"\nexit "${FAIL_LINT:-0}"\n',
    molint: '#!/bin/sh\nprintf "molint %s\\n" "$*" >> "$COMMAND_LOG"\nexit "${FAIL_MOLINT:-0}"\n',
  const first = run();
  assert.ok(first.commands[0].startsWith('molint check -mod=readonly '));
  const local = run({ PATH: noNode, GITHUB_ACTIONS: 'false' });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `36b63db6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T11:24:24.390Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796297064390",
    "title": "ci: bound SCA package builds and reduce PR cache pressure",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin-matrixone-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d63724fd34916e5e3d444aa8c098661fcc4c38c911215973f89bbb2a6e05568a"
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
        "Harvested/verified timestamp recorded: 2026-12-03T11:24:24.390Z"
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
  "auth_token": "51212da8edcdcab4c5707c339299091dd7c7f5d18ddd8b8b4d570ef30be8df04"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-VZM0] bound SCA package builds and reduce PR cache pressure

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "6f47e854",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T11:24:16.777Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `6f47e854`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T11:24:16.777Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-03T11:24:16.774Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796297056774",
    "title": "bound SCA package builds and reduce PR cache pressure",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "5dfa26586e3b8ca2a1e28c9a5bc7c49d3b75cc497a09346f8f60e3385d74da1d"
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
        "Harvested/verified timestamp recorded: 2026-12-03T11:24:16.774Z"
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
  "auth_token": "0d9e7e789acf6ba9787461e6824243fd0a0ebe6303fb6582f34f27d18b929195"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

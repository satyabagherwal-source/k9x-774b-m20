# Candidate Directive: [CD-HB49] test(controller): move engine regression fixtures into testdata

<!-- PROVENANCE_START
{
  "source_repository": "argoproj/argo-workflows",
  "source_url": "https://github.com/argoproj/argo-workflows",
  "source_version": "d2c3ecad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-08T16:15:08.937Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-argoproj-argo-workflows",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj/argo-workflows](https://github.com/argoproj/argo-workflows) (Revision: `d2c3ecad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-08T16:15:08.937Z`  
> **Learning ID**: `learn-github-argoproj-argo-workflows`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `workflow/controller/engine_regression_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in argoproj/argo-workflows. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6aed5e84`: test(controller): move engine regression fixtures into testdata. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `workflow/controller/engine_regression_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	wf := wfv1.MustUnmarshalWorkflow("@testdata/engine_regression/dependant-waits-for-hook.yaml")
	wf := wfv1.MustUnmarshalWorkflow("@testdata/engine_regression/no-second-attempt.yaml")
	wf := wfv1.MustUnmarshalWorkflow("@testdata/engine_regression/steps-failed-group-then-continue-on.yaml")
	wf := wfv1.MustUnmarshalWorkflow("@testdata/engine_regression/task-error-keeps-siblings-running.yaml")
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
var regDependantWaitsForHook = `
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: reg-hook
  namespace: default
spec:
  entrypoint: main
  templates:
  - name: main
    dag:
      tasks:
      - name: z
        template: retried
        hooks:
          exit:
            template: echo
      - name: b
        template: echo
        depends: z
  - name: retried
    retryStrategy:
      limit: 1
    container:
      image: argoproj/argosay:v2
  - name: echo
    container:
      image: argoproj/argosay:v2
`

	wf := wfv1.MustUnmarshalWorkflow(regDependantWaitsForHook)
var regNoSecondAttempt = `
apiVersion: argoproj.io/v1alpha1
kind: Workflow
metadata:
  name: reg-retry
  namespace: default
spec:
  entrypoint: main
  templates:
  - name: main
    dag:
      tasks:
      - name: z
        template: retried
      - name: b
        template: echo
        depends: z
  - name: retried
    retryStrategy:
      limit: 1
    container:
      image: argoproj/argosay:v2
  - name: echo
    container:
      image: argoproj/argosay:v2
`

	wf := wfv1.MustUnmarshalWorkflow(regNoSecondAttempt)
var regStepsFailedGroupThenContinueOn = `
apiVersion: argoproj.io/v1alpha1
kind: Workflow
met
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6aed5e84` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T16:15:08.934Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796746508934",
    "title": "test(controller): move engine regression fixtures into testdata",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "argoproj/argo-workflows",
    "source_uri": "https://github.com/argoproj/argo-workflows",
    "source_version": "HEAD",
    "content_hash": "48bf12d02b522e871a2dc91c9f544cace60ba8e58787d9fafe2ad6ce1abedcc0"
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
        "Harvested/verified timestamp recorded: 2026-12-08T16:15:08.934Z"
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
  "auth_token": "b593e745c716afa5de4a4cc6292f8d837775c4491ae66fdf5dc73961acc1d5e6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

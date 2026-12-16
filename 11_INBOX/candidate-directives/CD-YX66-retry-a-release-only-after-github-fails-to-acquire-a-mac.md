# Candidate Directive: [CD-YX66] Retry a release only after GitHub fails to acquire a Mac

<!-- PROVENANCE_START
{
  "source_repository": "abue-ammar-tinycast-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T06:26:20.704Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-abue-ammar-tinycast-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [abue-ammar-tinycast-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T06:26:20.704Z`  
> **Learning ID**: `LEARN-EVO-abue-ammar-tinycast-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/macos-fallback.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in abue-ammar/tinycast. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e3343352`: Retry a release only after GitHub fails to acquire a Mac. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/macos-fallback.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    types: [completed]
  retry:
      github.event_name == 'workflow_run' && github.run_attempt == '1' &&
      vars.MACOS_FALLBACK == 'groundbox-macos' &&
      github.event.workflow_run.conclusion == 'failure'
      checks: read
    timeout-minutes: 2
            const { data } = await actions.listJobsForWorkflowRunAttempt({ ...params, attempt_number: 1 })
            const [job] = data.jobs
            if (data.total_count !== 1 || job?.name !== 'build' || job.labels?.join() !== 'xcode-27') return
            if (job.head_sha !== run.head_sha || job.status !== 'completed' || job.conclusion !== 'cancelled') return
            if (![0, null].includes(job.runner_id) || !['', null].includes(job.runner_name) || job.steps?.length !== 0) return
            // GitHub marks the job cancelled even though the workflow failed to acquire a runner.
            const { data: annotations } = await github.rest.checks.listAnnotations({ ...context.repo, check_run_id: job.id })
            const noRunner = 'The job was not acquired by Runner of type hosted even after multiple attempts'
            if (!annotations.some(a => a.annotation_level === 'failure' && a.message === noRunner)) return
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    types: [requested, completed]
  watch:
      github.event_name == 'workflow_run' && vars.MACOS_FALLBACK == 'groundbox-macos' &&
      (github.event.action == 'requested' || github.event.workflow_run.conclusion == 'failure')
    timeout-minutes: 11
            const sleep = ms => new Promise(resolve => setTimeout(resolve, ms))
            const queueLimit = 3 * 60 * 1000
            async function unassignedJob() {
              const { data } = await actions.listJobsForWorkflowRunAttempt({ ...params, attempt_number: 1 })
              if (data.total_count === 0) return null
              const [job] = data.jobs
              if (data.total_count !== 1 || job?.name !== 'build' || job.labels?.join() !== 'xcode-27') return
              // GitHub can populate started_at even when no runner ever picked up the job.
              if (![0, null].includes(job.runner_id) || !['', null].includes(job.runner_name)) return
              if (job.steps?.length !== 0) return

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T06:26:20.901Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797402380901",
    "title": "Retry a release only after GitHub fails to acquire a Mac",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "abue-ammar-tinycast-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "48db1de7a0e02759e6751d68cf6edc84e6a4ead909210e91fb49811c95d48d2c"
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
        "Harvested/verified timestamp recorded: 2026-12-16T06:26:20.902Z"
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
  "auth_token": "b904e90af5c2fd0b7dceffa9eba91ba0777809dc1b7b418ad2eb41c9dc533eb8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

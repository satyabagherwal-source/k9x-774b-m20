# Candidate Directive: [CD-YOSD] Retry a release only after GitHub fails to acquire a Mac

<!-- PROVENANCE_START
{
  "source_repository": "abue-ammar/tinycast",
  "source_url": "https://github.com/abue-ammar/tinycast",
  "source_version": "ec1dd17d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T06:26:10.045Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-abue-ammar-tinycast",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [abue-ammar/tinycast](https://github.com/abue-ammar/tinycast) (Revision: `ec1dd17d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T06:26:10.045Z`  
> **Learning ID**: `learn-github-abue-ammar-tinycast`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
              return job
            }
            async function currentRun() {
              const { data } = await actions.getWorkflowRun(params)
              if (data.run_attempt === 1 && data.head_sha === run.head_sh
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e3343352` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T06:26:10.043Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797402370043",
    "title": "Retry a release only after GitHub fails to acquire a Mac",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "abue-ammar/tinycast",
    "source_uri": "https://github.com/abue-ammar/tinycast",
    "source_version": "HEAD",
    "content_hash": "6917843475e2ae0e87502d89ed3319d0b45c7a83ba0302a4502bcc5f9f6d66ce"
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
        "Harvested/verified timestamp recorded: 2026-12-16T06:26:10.043Z"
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
  "auth_token": "6d720a23e3b190313ce0ab62d66455d8ec6cea4cfc944fdde4018d14b7e755d4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

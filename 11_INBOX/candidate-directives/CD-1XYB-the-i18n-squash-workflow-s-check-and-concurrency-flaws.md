# Candidate Directive: [CD-1XYB] the i18n squash workflow's check and concurrency flaws

<!-- PROVENANCE_START
{
  "source_repository": "linkwarden-linkwarden-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T12:03:34.891Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-linkwarden-linkwarden-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkwarden-linkwarden-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T12:03:34.891Z`  
> **Learning ID**: `LEARN-EVO-linkwarden-linkwarden-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/locale-action.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in linkwarden/linkwarden. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a244b74b`: the i18n squash workflow's check and concurrency flaws. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/locale-action.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
#
# There's deliberately no concurrency group: group names are shared across the
# repository, so a fork's pull request could use the same name to cancel these
# runs. Each run checks instead whether it's still for the latest push.
    # edited covers a pull request whose base branch is changed to dev.
    types: [opened, reopened, synchronize, ready_for_review, edited]
          elif [ "$HEAD" = "$GITHUB_REPOSITORY:i18n" ] && [ "$BASE" != dev ]; then
            # Its head is the same commit as Crowdin's pull request, so a
            # passing check here would also pass that one.
            echo "Crowdin's i18n branch should only go into dev."
            exit 1
          elif [ "$HEAD" != "$GITHUB_REPOSITORY:i18n" ]; then
        env:
          EVENT_SHA: ${{ github.event.pull_request.head.sha }}

          # Crowdin pushes one commit per language within about half a minute,
          # and each push starts a run. Only the run for the last one squashes.
          if [ -n "$EVENT_SHA" ] && [ "$head" != "$EVENT_SHA" ]; then
            echo "i18n has changed since this run started, the run for the newer push handles it."
            exit 0
          fi

            # --allow-empt
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    types: [opened, reopened, synchronize, ready_for_review]
  actions: write
# Crowdin pushes one commit per language within about half a minute. Each push
# cancels the run before it, so only the last one squashes. Manual runs share
# the group with Crowdin's pull request.
concurrency:
  group: ${{ github.workflow }}-${{ (github.event_name == 'workflow_dispatch' || (github.event.pull_request.head.ref == 'i18n' && github.event.pull_request.head.repo.full_name == github.repository)) && 'i18n' || github.event.pull_request.number }}
  cancel-in-progress: true

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T12:03:35.073Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796645015073",
    "title": "the i18n squash workflow's check and concurrency flaws",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkwarden-linkwarden-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b9b60c634c21294dbbc3379505740b60717a0e866f05eba261ee6ec79a203374"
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
        "Harvested/verified timestamp recorded: 2026-12-07T12:03:35.073Z"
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
  "auth_token": "635bb4b02f022028c564d8c8586a8fcb1a21ad5a021b473337df56defcf59176"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-JR8X] [CI] Address UI bundle size review comments

<!-- PROVENANCE_START
{
  "source_repository": "meshery/meshery",
  "source_url": "https://github.com/meshery/meshery",
  "source_version": "de803a1f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T15:53:26.193Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meshery-meshery",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshery/meshery](https://github.com/meshery/meshery) (Revision: `de803a1f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T15:53:26.193Z`  
> **Learning ID**: `learn-github-meshery-meshery`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/ui-bundle-size-comment.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshery/meshery. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `974bfc3f`: [CI] Address UI bundle size review comments. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ui-bundle-size-comment.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
# default branch's audit-bundle.js validates it, renders only its numbers and
# checks them against the default branch's budget. The pull request is looked up
# from the triggering run, not read from the report.
       github.event.workflow_run.conclusion == 'timed_out' ||
            core.setOutput('measured', data.artifacts.length > 0);
      - name: Check out the audit script and budget from the default branch
        if: steps.find.outputs.measured == 'true'
          sparse-checkout: |
            /ui/scripts/
            /ui/bundle-budget.json
          sparse-checkout-cone-mode: false
        if: steps.find.outputs.measured == 'true'
          MEASURED: ${{ steps.find.outputs.measured }}
          CONCLUSION: ${{ github.event.workflow_run.conclusion }}
        # A run that stopped before measuring (for example, a failed build) still
        # replaces the comment, so it never shows an earlier commit's result.
            if [ "$MEASURED" = 'true' ]; then
              node ui/scripts/audit-bundle.js --render "$REPORT" --budget ui/bundle-budget.json
            else
              echo '### UI Bundle Size Audit'
              echo
              echo 'Status: **NOT MEASURED**'

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
# default branch's audit-bundle.js validates it and renders only its numbers, and
# the pull request is looked up from the triggering run, not read from the report.
            if (data.artifacts.length === 0) {
              core.notice(`Run ${run.id} stopped before measuring the bundle; not commenting on #${pr.number}.`);
              return;
            }
      - name: Check out the audit script from the default branch
        if: steps.find.outputs.pr-number != ''
          sparse-checkout: ui/scripts
        if: steps.find.outputs.pr-number != ''
            node ui/scripts/audit-bundle.js --render "$REPORT"
            echo "Measured at ${HEAD_SHA} ([workflow run](${RUN_URL})). [What to do when this fails](https://docs.meshery.io/project/contributing/ui/ui/#ui-bundle-size-audit)."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `974bfc3f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T15:53:26.190Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797695606190",
    "title": "[CI] Address UI bundle size review comments",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshery/meshery",
    "source_uri": "https://github.com/meshery/meshery",
    "source_version": "HEAD",
    "content_hash": "e0efb4687c8dcd2c88242006ea0f307817a8c45d9a34813a91c098a8c8378f4e"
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
        "Harvested/verified timestamp recorded: 2026-12-19T15:53:26.190Z"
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
  "auth_token": "b33595d75b3689f9293847cadfc1b96e1e38e2d56e3d00eba7d86278bbc6408e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

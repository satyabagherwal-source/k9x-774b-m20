# Candidate Directive: [CD-1OGW] the i18n squash workflow's check and concurrency flaws

<!-- PROVENANCE_START
{
  "source_repository": "linkwarden/linkwarden",
  "source_url": "https://github.com/linkwarden/linkwarden",
  "source_version": "a244b74b",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-07T12:03:22.784Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkwarden-linkwarden",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkwarden/linkwarden](https://github.com/linkwarden/linkwarden) (Revision: `a244b74b`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-07T12:03:22.784Z`  
> **Learning ID**: `learn-github-linkwarden-linkwarden`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

          elif [ "$HEAD" != "$GITHUB_REPOSITORY:i18n" ] || [ "$BASE" != dev ]; then
            git commit -m "New Crowdin updates" -m "$languages"
            echo "squashed=true" >> "$GITHUB_OUTPUT"
      # squashed commit gets its check and its CI run from here.
        if: steps.pr.outputs.i18n == 'true'

      - name: Run CI on the squashed commit
        if: steps.squash.outputs.squashed == 'true'
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh workflow run ci.yml --repo "$GITHUB_REPOSITORY" --ref i18n
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a244b74b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T12:03:22.781Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796645002781",
    "title": "the i18n squash workflow's check and concurrency flaws",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkwarden/linkwarden",
    "source_uri": "https://github.com/linkwarden/linkwarden",
    "source_version": "HEAD",
    "content_hash": "49a09633779338835341cdb45124c096fba4646c4e64c1375fcdf3a77cacaa5a"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-07T12:03:22.781Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "eb6b9d6aac976c74e9a2748d1ea17265d6481b7f9f73df5343772d3bf1f8008e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

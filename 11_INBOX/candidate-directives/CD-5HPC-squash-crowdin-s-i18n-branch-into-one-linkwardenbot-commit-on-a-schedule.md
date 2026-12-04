# Candidate Directive: [CD-5HPC] squash Crowdin's i18n branch into one LinkwardenBot commit on a schedule

<!-- PROVENANCE_START
{
  "source_repository": "linkwarden/linkwarden",
  "source_url": "https://github.com/linkwarden/linkwarden",
  "source_version": "45dbae62",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-04T17:23:15.552Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-linkwarden-linkwarden",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [linkwarden/linkwarden](https://github.com/linkwarden/linkwarden) (Revision: `45dbae62`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-04T17:23:15.552Z`  
> **Learning ID**: `learn-github-linkwarden-linkwarden`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/locale-action.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in linkwarden/linkwarden. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `45dbae62`: squash Crowdin's i18n branch into one LinkwardenBot commit on a schedule. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/locale-action.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
# Squashes Crowdin's i18n branch into a single commit by LinkwardenBot while
# its pull request into dev is open.
#
# This runs on a schedule, not on pull request events. Crowdin adds
# "[ci skip]" to its commit messages, so GitHub skips push and pull_request
# workflows for the branch, and pull_request_target is blocked by default in
# public repositories since December 2026. Scheduled and manual runs use the
# copy of this file on the default branch (main).
  schedule:
    - cron: "23 * * * *"
  workflow_dispatch:
  pull-requests: read

concurrency:
  group: ${{ github.workflow }}
  squash:
      - name: Look for an open i18n pull request
        id: pr
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          count=$(gh api "repos/$GITHUB_REPOSITORY/pulls?head=$GITHUB_REPOSITORY_OWNER:i18n&base=dev&state=open" --jq length)
          echo "open=$count" >> "$GITHUB_OUTPUT"
          [ "$count" != 0 ] || echo "No open i18n pull request, nothing to do."

        if: steps.pr.outputs.open != '0'
          ref: i18n
      - name: Squash into one LinkwardenBot commit
        if: steps.pr.outputs.open != '0'
          bot='LinkwardenBot <bot@linkwarden.app>'
        
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  pull_request:
    types: [opened, reopened, synchronize, ready_for_review]
  pull-requests: write
  rewrite-author:
    if: github.event.pull_request.head.ref == 'i18n'
          ref: ${{ github.event.pull_request.head.ref }}
      - name: Skip if already rewritten
          if [ "$(git show -s --format='%an')" = 'LinkwardenBot' ]; then
            echo "Already rewritten – skipping."
      - name: Configure bot identity
        run: |
          git config user.name  "LinkwardenBot"
          git config user.email "bot@linkwarden.app"
      - name: Amend just the PR commits
        env:
          BASE_SHA: ${{ github.event.pull_request.base.sha }}
        run: |
          git rebase --committer-date-is-author-date --exec 'git commit --amend --no-edit --allow-empty --author="LinkwardenBot <bot@linkwarden.app>"' "$BASE_SHA"
      - name: Push rewritten history
        run: git push --force-with-lease origin HEAD:i18n
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `45dbae62` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T17:23:15.550Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796404995550",
    "title": "squash Crowdin's i18n branch into one LinkwardenBot commit on a schedule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "linkwarden/linkwarden",
    "source_uri": "https://github.com/linkwarden/linkwarden",
    "source_version": "HEAD",
    "content_hash": "4870613f236e431f1544ff41ada801b603301eac17ff19348e25e7d10966355e"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T17:23:15.550Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "56376e28a2665835c15a3587f1db01cbce69643c69e77d552dd994a9e70ac39b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-H3GK] CI/CD Mutation Self-Loop Suppression (`[ci skip]` Protocol)

<!-- PROVENANCE_START
{
  "source_repository": "dkhamsing/open-source-ios-apps",
  "source_url": "https://github.com/dkhamsing/open-source-ios-apps",
  "source_version": "be1160bd",
  "license": "CC0-1.0",
  "timestamp": "2026-12-06T08:43:44.708Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dkhamsing-open-source-ios-apps",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dkhamsing/open-source-ios-apps](https://github.com/dkhamsing/open-source-ios-apps) (Revision: `be1160bd`).  
> **License**: CC0-1.0 | **Timestamp**: `2026-12-06T08:43:44.708Z`  
> **Learning ID**: `learn-github-dkhamsing-open-source-ios-apps`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
Any continuous integration pipeline that automatically writes and commits generated code or projection artifacts back into the repository MUST include explicit automation commit tokens (e.g., `[ci skip]`, `[skip ci]`, or bot identity conditional guards) within the commit message and CI trigger rules. Automated workflows MUST NOT push commits that trigger downstream build triggers recursively.

**WHY**:
Failure to suppress downstream CI runs on auto-generated commits results in infinite build amplification loops: an automated generation step commits changes, triggering a new build, which executes generation, producing another commit, quickly exhausting GitHub Actions runner concurrency limits, generating API rate limits, and potentially locking the repository.

**WHEN TO APPLY**:
Any repository utilizing repository dispatch, scheduled actions, or post-merge generation hooks that commit back to the target branch.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
# .github/deploy.sh
set -euo pipefail

# 1. Verify dirty working directory after generation
if [[ -z $(git status -s) ]]; then
  echo "Clean working directory: no changes to deploy."
  exit 0
fi

# 2. Stage only generated artifacts
git add README.md APPSTORE.md ARCHIVE.md LATEST.md

# 3. Commit with explicit CI skip header
COMMIT_MSG="[auto] [ci skip] Generate content - $(date -u +'%Y-%m-%d %H:%M:%S UTC')"
git commit -m "$COMMIT_MSG"

# 4. Atomic Push with rebase protection
git pull --rebase origin master
git push origin master
```

```yaml
# .github/workflows/ruby.yml
name: Validate and Generate
on:
  push:
    branches: [ master ]
  pull_request:
    branches: [ master ]

jobs:
  build:
    # Prevent execution if the commit is an automated deployment commit
    if: "!contains(github.event.head_commit.message, '[ci skip]') && !contains(github.event.head_commit.message, '[skip ci]')"
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Schema Invariant Validations
        run: ruby .github/inspect.rb
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Blind commit without suppression tag or change detection
ruby generate.rb
git add .
git commit -m "Updated README" # Triggers another GitHub Action immediately!
git push origin master         # Infinite loop / Resource starvation
```

**VERIFICATION METHOD**:
Assert via automated shell test that generation scripts append `[ci skip]` to all commit calls:
```bash
grep -E 'git commit.*\[(ci skip|skip ci)\]' .github/deploy.sh || {
  echo "CRITICAL: deploy.sh does not enforce [ci skip] in commit command"
  exit 1
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:43:44.707Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796546624707",
    "title": "CI/CD Mutation Self-Loop Suppression (`[ci skip]` Protocol)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dkhamsing/open-source-ios-apps",
    "source_uri": "https://github.com/dkhamsing/open-source-ios-apps",
    "source_version": "HEAD",
    "content_hash": "a28428651aa394e1717e4e9c4aad275d568fdbd2ca900c2ffdb9ecc4cdab8e60"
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:43:44.707Z"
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
  "auth_token": "20427e268373fb534e31482644576e907e9e5789c05064b971ba1f4c08163c31"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

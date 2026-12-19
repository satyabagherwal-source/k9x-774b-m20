# Candidate Directive: [CD-WZMH] Aggregation Barrier Invariant for Distributed CI Matrices

<!-- PROVENANCE_START
{
  "source_repository": "callstack/react-native-builder-bob",
  "source_url": "https://github.com/callstack/react-native-builder-bob",
  "source_version": "ac4eae08",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-19T09:59:48.569Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-react-native-builder-bob",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/react-native-builder-bob](https://github.com/callstack/react-native-builder-bob) (Revision: `ac4eae08`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-19T09:59:48.569Z`  
> **Learning ID**: `learn-github-callstack-react-native-builder-bob`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In distributed GitHub Actions workflows executing dynamic or multi-dimensional matrix jobs, downstream branch protection rules MUST NOT bind directly to individual matrix cells. Instead, you MUST implement a terminal, non-matrix aggregation gate job that depends on the matrix via `needs: [matrix-job]`, runs unconditionally using `if: always()`, and explicitly asserts `test "${{ needs.matrix-job.result }}" = success`.

**WHY**:
GitHub Actions matrix configurations can dynamically change dimensions, platforms, or skip jobs. If a branch protection rule requires `build (ubuntu-latest, node-18)` and the matrix drops Node 18, PR merges become permanently blocked. Conversely, if individual matrix steps fail while an overall pipeline does not collect status, broken code leaks into `main`. Direct string evaluation of `needs.job.result` inside an `always()` runner guarantees failure propagation while presenting a single immutable gate name to GitHub branch protection settings.

**WHEN TO APPLY**:
All CI/CD matrix setups building native libraries across platforms (Android, iOS, Web, macOS, Windows) or multi-runtime versions (Node, Java).

**VERIFIED IMPLEMENTATION PATTERN**:
```yaml
jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-14, windows-latest]
    steps:
      - uses: actions/checkout@v4
      - run: yarn build

  result:
    name: Build Verification Gate
    needs: build
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Validate Matrix Execution Results
        shell: bash
        run: |
          if [ "${{ needs.build.result }}" != "success" ]; then
            echo "CI Matrix failed with status: ${{ needs.build.result }}"
            exit 1
          fi
```

**NEGATIVE CONSTRAINT**:
```yaml
# ANTI-PATTERN: Omission of aggregation job forces repo admins to track
# every individual OS/Runtime permutation in branch protection rules.
jobs:
  build:
    strategy:
      matrix:
        app: [community-cli, expo, test-app]
    steps:
      - run: yarn test
# No aggregated 'result' job; if branch protection specifies one cell and matrix changes, CI locks up.
```

**VERIFICATION METHOD**:
Execute workflow linting and run dry runs validating exit status on simulated matrix failure:
```bash
# Validated via GitHub Actions execution step:
test "${{ needs.build.result }}" = success
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:59:48.568Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797674388568",
    "title": "Aggregation Barrier Invariant for Distributed CI Matrices",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "callstack/react-native-builder-bob",
    "source_uri": "https://github.com/callstack/react-native-builder-bob",
    "source_version": "HEAD",
    "content_hash": "d296943ebbe8af6c3d253ee2ed46550c44396738dbd6a6d2e02d29817d15102a"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:59:48.568Z"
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
  "auth_token": "b516ba337364ec08ef482bb7f49f3232b71af1fc83771de6ac3939e171193cb3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

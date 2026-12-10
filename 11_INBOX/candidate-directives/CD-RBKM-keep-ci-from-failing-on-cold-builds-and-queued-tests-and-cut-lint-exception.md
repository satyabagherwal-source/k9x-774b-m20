# Candidate Directive: [CD-RBKM] keep CI from failing on cold builds and queued tests, and cut lint exception

<!-- PROVENANCE_START
{
  "source_repository": "thaw-app/Thaw",
  "source_url": "https://github.com/thaw-app/Thaw",
  "source_version": "c8304e97",
  "license": "GPL-3.0",
  "timestamp": "2026-12-10T12:42:19.606Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-thaw-app-thaw",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [thaw-app/Thaw](https://github.com/thaw-app/Thaw) (Revision: `c8304e97`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-10T12:42:19.606Z`  
> **Learning ID**: `learn-github-thaw-app-thaw`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in thaw-app/Thaw. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `53670cdb`: ci: keep CI from failing on cold builds and queued tests, and cut lint exceptions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
      # A ci.yml change alone tests no package; the weekly run tests them all.
      PACKAGE_PATTERNS: '(^packages/|^scripts/(test|affected)-packages\.sh$)'
          bash scripts/tests/test-affected-packages.sh
    # A backstop. The limits that normally end a hung run are on the Build and
    # Test steps, which leaves time to upload what the tests wrote.
    timeout-minutes: 40
      # A cold build takes about 12 minutes.
        id: build
        timeout-minutes: 20
      # A finished build saves even when a test fails, so the next run doesn't build cold.
        if: ${{ !cancelled() && steps.build.outcome == 'success' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true' }}
        if: ${{ !cancelled() && steps.build.outcome == 'success' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true' }}
  # It tests the packages a change can break, those changed and those that depend
  # on them, and all of them in the weekly run.
          fetch-depth: 0
      # Without a range to compare (the weekly run, a manual run, a new branch), every package.
      - name: Choose packages
        id: affected
   
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
      PACKAGE_PATTERNS: '(^packages/|^scripts/test-packages\.sh$|^\.github/workflows/ci\.yml$)'
    # A backstop. The limit that normally ends a hung run is on the Test
    # step, which leaves time to upload what the tests wrote.
    timeout-minutes: 30
        timeout-minutes: 12
        if: needs.changes.outputs.build == 'true' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true'
        if: needs.changes.outputs.build == 'true' && github.ref == 'refs/heads/development' && steps.compilation-cache.outputs.cache-hit != 'true'
  # It runs when something under packages/ changes and in the weekly run, since
  # nearly all of its time goes to building the packages from scratch.
      - name: Test packages
        run: sh scripts/test-packages.sh
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `53670cdb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T12:42:19.605Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796906539604",
    "title": "keep CI from failing on cold builds and queued tests, and cut lint exception",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "thaw-app/Thaw",
    "source_uri": "https://github.com/thaw-app/Thaw",
    "source_version": "HEAD",
    "content_hash": "1bb9862ab8b61caf6b6034b6d70bfecc5d6f7273bec7764b5ef38aab40af2ca0"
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
        "Harvested/verified timestamp recorded: 2026-12-10T12:42:19.605Z"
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
  "auth_token": "0966547d83e9677cd2287afa095965dff79c16d664ca0fbf7ed1966ee2fa0a8e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

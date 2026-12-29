# Candidate Directive: [CD-B5K0] Recover durable work after Redis loss and exercise replica crashes under load ac

<!-- PROVENANCE_START
{
  "source_repository": "dosco/deeporg",
  "source_url": "https://github.com/dosco/deeporg",
  "source_version": "8faae1b3",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T04:51:36.288Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dosco-deeporg",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dosco/deeporg](https://github.com/dosco/deeporg) (Revision: `8faae1b3`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T04:51:36.288Z`  
> **Learning ID**: `learn-github-dosco-deeporg`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/build.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dosco/deeporg. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bb7a2615`: Recover durable work after Redis loss and exercise replica crashes under load across four stores. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/build.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
        run: go test -race -count=1 -run '^(TestSameOwnerAfterColdRestart|TestRecurringFailoverAndIndependentDelegates|TestTaskDispatch.*|TestRedisCacheReplicaRefresh|TestDiscoveryUnchangedRefreshProducesNoNewGeneration|TestDiscoveryRedis.*|TestSemanticRedisGenerationHandoffBuildsDocumentsOnce)$' ./serv ./serv/internal/taskqueue
        run: go test -race -count=1 -parallel 3 -timeout 10m -v -run '^(TestChatSIGKILL|TestChatRedisRecoveryLoad|TestChatUsageCheckpointCommitsWithLedger|TestBackgroundTaskHandoff|TestInstallationStoreMigrations|TestStoreDefinitionComparison|TestStoreMigrationPlanning|TestStoreVersionedMigration|TestStoreMigrationSIGKILL)$' ./serv
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
        run: go test -race -count=1 -run '^(TestRecurringFailoverAndIndependentDelegates|TestTaskDispatch.*|TestRedisCacheReplicaRefresh|TestDiscoveryUnchangedRefreshProducesNoNewGeneration|TestDiscoveryRedis.*|TestSemanticRedisGenerationHandoffBuildsDocumentsOnce)$' ./serv ./serv/internal/taskqueue
        run: go test -race -count=1 -parallel 3 -timeout 10m -v -run '^(TestChatSIGKILL|TestBackgroundTaskHandoff|TestInstallationStoreMigrations|TestStoreDefinitionComparison|TestStoreMigrationPlanning|TestStoreVersionedMigration|TestStoreMigrationSIGKILL)$' ./serv
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bb7a2615` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T04:51:36.285Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798519896285",
    "title": "Recover durable work after Redis loss and exercise replica crashes under load ac",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dosco/deeporg",
    "source_uri": "https://github.com/dosco/deeporg",
    "source_version": "HEAD",
    "content_hash": "23836bc145ac7595f5b6e59990d2770ff9033df49b17391da9082368127987f8"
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
        "Harvested/verified timestamp recorded: 2026-12-29T04:51:36.285Z"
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
  "auth_token": "f9c4ccb3b6fa8c884e225d1f821eaa09ccc32acace881f7104de54e8bf9b6adf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

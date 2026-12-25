# Candidate Directive: [CD-YANV] restore COMPARE MATERIALIZED VIEW snapshots in memory

<!-- PROVENANCE_START
{
  "source_repository": "pingcap/tidb",
  "source_url": "https://github.com/pingcap/tidb",
  "source_version": "e25fbf9a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T00:50:58.555Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pingcap-tidb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pingcap/tidb](https://github.com/pingcap/tidb) (Revision: `e25fbf9a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T00:50:58.555Z`  
> **Learning ID**: `learn-github-pingcap-tidb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/executor/mview_compare.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pingcap/tidb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3bd81a56`: executor: restore COMPARE MATERIALIZED VIEW snapshots in memory. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/executor/mview_compare.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	release   func()
	defer cleanup()
	sctx, cleanupSnapshot, err := e.openCompareMaterializedViewSnapshotSession(ctx, snapshotTS)
		cleanupSnapshot()
	cleanup := func() {
		cleanupSnapshot()
		cleanup()
		cleanup()
		cleanup()
) (sessionctx.Context, func(), error) {
	restore := sctx.GetSessionVars().SaveSnapshotState()
	cleanup := func() {
		restore()
	}
	if err := setCompareMaterializedViewSnapshot(sctx, snapshotTS); err != nil {
		cleanup()
	return sctx, cleanup, nil
		if e.release != nil {
			defer e.release()
		}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	release   func() error
	defer func() { _ = cleanup() }()
	sctx, cleanup, err := e.openCompareMaterializedViewSnapshotSession(ctx, snapshotTS)
		_ = cleanup()
	snapshotCleanup := cleanup
	cleanup = func() error {
		return snapshotCleanup()
		_ = cleanup()
		_ = cleanup()
		_ = cleanup()
) (sessionctx.Context, func() error, error) {
	restore, err := prepareCompareMaterializedViewSnapshotSession(sctx, snapshotTS)
	if err != nil {
	return sctx, func() error {
		restoreErr := restore()
		e.ReleaseSysSession(ctx, sctx)
		return restoreErr
	}, nil
func prepareCompareMaterializedViewSnapshotSession(
	sctx sessionctx.Context,
	snapshotTS uint64,
) (func() error, error) {
	sessVars := sctx.GetSessionVars()
	origSnapshotTS := sessVars.SnapshotTS

	if err := setCompareMaterializedViewSnapshot(sctx, snapshotTS); err != nil {
		return nil, err
	}

	return func() error {
		return setCompareMaterializedViewSnapshot(sctx, origSnapshotTS)
	}, nil
}

		defer func() {
			if e.release != nil {
				if releaseErr := e.release(); e.closeErr == nil {
					e.closeErr = releaseErr
				}
			}
		}()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3bd81a56` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T00:50:58.553Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798159858553",
    "title": "restore COMPARE MATERIALIZED VIEW snapshots in memory",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pingcap/tidb",
    "source_uri": "https://github.com/pingcap/tidb",
    "source_version": "HEAD",
    "content_hash": "38b7b149b85c539534a1e42f20542316e6fb545589d016a67b89e436cf00882d"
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
        "Harvested/verified timestamp recorded: 2026-12-25T00:50:58.553Z"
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
  "auth_token": "e238b12a48f349a9a7e561c52a5318f55070f2b95a7e75e4e680bd7a5c9f1d76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

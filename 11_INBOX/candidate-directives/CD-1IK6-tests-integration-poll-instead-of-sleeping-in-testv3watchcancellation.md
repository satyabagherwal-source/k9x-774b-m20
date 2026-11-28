# Candidate Directive: [CD-1IK6] tests/integration: poll instead of sleeping in TestV3WatchCancellation

<!-- PROVENANCE_START
{
  "source_repository": "etcd-io/etcd",
  "source_url": "https://github.com/etcd-io/etcd",
  "source_version": "84a45138",
  "license": "Apache-2.0",
  "timestamp": "2026-11-28T21:50:04.854Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-etcd-io-etcd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [etcd-io/etcd](https://github.com/etcd-io/etcd) (Revision: `84a45138`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-28T21:50:04.854Z`  
> **Learning ID**: `learn-github-etcd-io-etcd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/integration/clientv3/watch/v3_watch_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in etcd-io/etcd. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `84a45138`: tests/integration: poll instead of sleeping in TestV3WatchCancellation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/integration/clientv3/watch/v3_watch_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	expected := "1"
	// Cancelled watchers are cleaned up asynchronously, so poll the metric until
	// it settles rather than waiting a fixed amount of time. A fixed wait is both
	// slower than necessary and flaky: on a loaded runner the cleanup can take
	// longer than the wait and spuriously fail the test.
	var minWatches string
	var lastErr error
	require.Eventuallyf(t, func() bool {
		minWatches, lastErr = clus.Members[0].Metric("etcd_debugging_mvcc_watcher_total")
		return lastErr == nil && minWatches == expected
	}, 10*time.Second, 10*time.Millisecond,
		"expected %s watch, got %s (last err: %v)", expected, minWatches, lastErr)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	// Wait a little for cancellations to take hold
	time.Sleep(3 * time.Second)

	minWatches, err := clus.Members[0].Metric("etcd_debugging_mvcc_watcher_total")
	require.NoError(t, err)

	var expected string
	} else {
		expected = "1"
	if minWatches != expected {
		t.Fatalf("expected %s watch, got %s", expected, minWatches)
	}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `84a45138` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-28T21:50:04.852Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795902604852",
    "title": "tests/integration: poll instead of sleeping in TestV3WatchCancellation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "etcd-io/etcd",
    "source_uri": "https://github.com/etcd-io/etcd",
    "source_version": "HEAD",
    "content_hash": "b0da722be8917023be7c600f01fc9bb7b658846afd07e734bc5d924586c7d56d"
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
        "Harvested/verified timestamp recorded: 2026-11-28T21:50:04.852Z"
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
  "auth_token": "542a21e80f98586bb1441bcfef6f6e9eb1926cfe9e757cab47a29cf9be21927f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

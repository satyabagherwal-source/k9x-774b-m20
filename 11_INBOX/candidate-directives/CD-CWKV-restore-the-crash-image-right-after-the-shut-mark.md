# Candidate Directive: [CD-CWKV] Restore the crash image right after the shut mark

<!-- PROVENANCE_START
{
  "source_repository": "weaviate/weaviate",
  "source_url": "https://github.com/weaviate/weaviate",
  "source_version": "d2e4c93d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-15T18:29:23.311Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-weaviate-weaviate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [weaviate/weaviate](https://github.com/weaviate/weaviate) (Revision: `d2e4c93d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-15T18:29:23.311Z`  
> **Learning ID**: `learn-github-weaviate-weaviate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `adapters/repos/db/shard_lazyloader_unload_crash_integration_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in weaviate/weaviate. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0e7acfda`: Restore the crash image right after the shut mark. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `adapters/repos/db/shard_lazyloader_unload_crash_integration_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// shutFlushVectorIndex takes the crash image in Flush once the shard is marked shut, so a put's queue flush never takes it.
type shutFlushVectorIndex struct {
	VectorIndex
	shard *Shard
	image func()
}

func (s shutFlushVectorIndex) Flush() error {
	if s.shard.shut.Load() {
		s.image()
	}
	return s.VectorIndex.Flush()
}

// onTeardownQueueFlush wraps the index the vector queue flushes itself, which the teardown flushes first.
func onTeardownQueueFlush(t *testing.T, s *Shard, image func()) {
	t.Helper()
	slot, ok := s.vectors.get("")
	require.True(t, ok)
	q := slot.queue
	require.False(t, q.asyncEnabled, "only a synchronous queue flushes its own index")
	orig := q.vectorIndex
	q.vectorIndex = shutFlushVectorIndex{VectorIndex: orig, shard: s, image: image}
	t.Cleanup(func() { q.vectorIndex = orig })
}

		{name: "shut marked, before the vector queue flush", arm: func(t *testing.T, lazy *LazyLoadShard, image func()) {
			onTeardownQueueFlush(t, lazy.currentShard(), image)
		}},
		{name: "after the vector queue flush, before the vector index flush", arm: func(t *testing.T, lazy *LazyLoadShard, image func()) {
		{name: "teardown finished"},
			if tt.arm != nil {
				tt.arm(t, lazy, imag
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		{name: "before the vector index flush", arm: func(t *testing.T, lazy *LazyLoadShard, image func()) {
		{name: "teardown finished", arm: func(t *testing.T, lazy *LazyLoadShard, image func()) {}},
			tt.arm(t, lazy, image)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0e7acfda` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T18:29:23.309Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797359363309",
    "title": "Restore the crash image right after the shut mark",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "weaviate/weaviate",
    "source_uri": "https://github.com/weaviate/weaviate",
    "source_version": "HEAD",
    "content_hash": "c8e6e70f5e4c3dd2fbddcc8d0142472676b25a392135db2f488e14a40d9d2b3a"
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
        "Harvested/verified timestamp recorded: 2026-12-15T18:29:23.309Z"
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
  "auth_token": "1d994a32478b50710d1b0b0853214a6b9341264898c3786245b0f50003315f1f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

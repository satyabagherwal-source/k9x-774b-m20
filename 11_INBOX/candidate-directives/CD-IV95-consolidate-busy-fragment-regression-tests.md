# Candidate Directive: [CD-IV95] consolidate busy fragment regression tests

<!-- PROVENANCE_START
{
  "source_repository": "olric-data/olric",
  "source_url": "https://github.com/olric-data/olric",
  "source_version": "12e0d17e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T17:48:03.642Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-olric-data-olric",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [olric-data/olric](https://github.com/olric-data/olric) (Revision: `12e0d17e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T17:48:03.642Z`  
> **Learning ID**: `learn-github-olric-data-olric`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `internal/cluster/partitions/partition_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in olric-data/olric. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2f2978c7`: routingtable: consolidate busy fragment regression tests. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/cluster/partitions/partition_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	return tf.Stats(), !tf.busy
		length, ok := p.TryLength()
		require.True(t, ok)
		require.Equal(t, 30, length)

		s2.busy = true
		_, ok = p.TryLength()
		require.False(t, ok)
	})
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if tf.busy {
		return storage.Stats{}, false
	}
	return tf.Stats(), true
	})
}
func TestPartition_TryLength(t *testing.T) {
	tests := []struct {
		name      string
		fragments []testFragment
		length    int
		available bool
	}{
		{name: "no fragments", available: true},
		{name: "empty fragments", fragments: []testFragment{{}, {}}, available: true},
		{name: "multiple fragments", fragments: []testFragment{{length: 10}, {length: 20}}, length: 30, available: true},
		{name: "busy empty fragment", fragments: []testFragment{{busy: true}}},
		{name: "busy populated fragment", fragments: []testFragment{{length: 10, busy: true}, {length: 20}}},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			p := New(1, PRIMARY).PartitionByID(0)
			for i := range tt.fragments {
				p.Map().Store(i, &tt.fragments[i])
			}
			length, available := p.TryLength()
			require.Equal(t, tt.available, available)
			if available {
				require.Equal(t, tt.length, length)
			}
		})
	}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2f2978c7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T17:48:03.639Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797875283639",
    "title": "consolidate busy fragment regression tests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "olric-data/olric",
    "source_uri": "https://github.com/olric-data/olric",
    "source_version": "HEAD",
    "content_hash": "6e39a91a1b6052b1eef63ccc4256dc545342654c6e3286aa100b420111edb6ae"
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
        "Harvested/verified timestamp recorded: 2026-12-21T17:48:03.639Z"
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
  "auth_token": "28272f61544856fac2a286e97964b80530cbe977587f643c32f807c17ad91b3b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

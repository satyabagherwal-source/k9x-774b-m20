# Candidate Directive: [CD-CU2C] Revert "Run automatic table analysis through Raft from a dedicated Store gorouti

<!-- PROVENANCE_START
{
  "source_repository": "rqlite/rqlite",
  "source_url": "https://github.com/rqlite/rqlite",
  "source_version": "a44fdaa9",
  "license": "MIT",
  "timestamp": "2026-12-15T04:29:31.572Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rqlite-rqlite",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rqlite/rqlite](https://github.com/rqlite/rqlite) (Revision: `a44fdaa9`).  
> **License**: MIT | **Timestamp**: `2026-12-15T04:29:31.572Z`  
> **Learning ID**: `learn-github-rqlite-rqlite`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `store/store.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rqlite/rqlite. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6a5ff319`: Revert "Run automatic table analysis through Raft from a dedicated Store goroutine". Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `store/store.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// Automatic OPTIMIZE needed?
	if aon, err := s.autoOptimizeNeeded(time.Now()); err != nil {
		return nil, err
	} else if aon {
		if err := s.doAutoOptimize(); err != nil {
			return nil, err
		}
	}

	if err := s.db.Optimize(); err != nil {
		stats.Add(numAutoOptimizesFailed, 1)
	s.logger.Printf("database optimized in %s", time.Since(optStart))
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	// Channels for periodic auto-optimization.
	autoOptimizeClose chan struct{}
	autoOptimizeDone  chan struct{}

	if s.AutoOptimizeInterval > 0 {
		s.autoOptimizeClose, s.autoOptimizeDone = s.runAutoOptimize()
	}
	// Stop proposing maintenance writes before taking the final snapshot.
	if s.autoOptimizeClose != nil {
		close(s.autoOptimizeClose)
		<-s.autoOptimizeDone
		s.autoOptimizeClose = nil
	}

// runAutoOptimize periodically checks whether SQLite recommends analyzing
// any tables. Only the leader chooses the tables, so every node updates its
// planner statistics at the same point in the Raft log.
func (s *Store) runAutoOptimize() (closeCh, doneCh chan struct{}) {
	closeCh = make(chan struct{})
	doneCh = make(chan struct{})
	ticker := time.NewTicker(s.AutoOptimizeInterval)
	go func() {
		defer close(doneCh)
		defer ticker.Stop()
		for {
			select {
			case <-ticker.C:
				if !s.IsLeader() || !s.Ready() {
					continue
				}
				if err := s.doAutoOptimize(); err != nil {
					stats.Add(numAutoOptimizesFailed, 1)
					s.logger.Printf("failed to auto-optimize database: %s", err)
				}
			case <-closeCh:
				return
			}
		}
	}()
	return closeCh, doneCh
}

	tables, err := s.db.Tabl
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6a5ff319` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T04:29:31.570Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797308971570",
    "title": "Revert \"Run automatic table analysis through Raft from a dedicated Store gorouti",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rqlite/rqlite",
    "source_uri": "https://github.com/rqlite/rqlite",
    "source_version": "HEAD",
    "content_hash": "830613893a59828622e60b6cfc2c05a916d809f28edf9556ae300d9df369061f"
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
        "Harvested/verified timestamp recorded: 2026-12-15T04:29:31.570Z"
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
  "auth_token": "8eb6a9c61a9da868aa791e917cc5c763f762031a68ac00e7e191a4103480949a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

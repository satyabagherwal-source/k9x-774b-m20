# Candidate Directive: [CD-PUJG] enforce aggregate TN-memory headroom at admission

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "6302cd4e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T14:47:47.164Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `6302cd4e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T14:47:47.164Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/common/rscthrottler/admission_concurrency_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0f2e1996`: merge): enforce aggregate TN-memory headroom at admission. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/common/rscthrottler/admission_concurrency_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			admissionAvailable := tc.avail
			if tc.merge {
				headroom := max(int64(0), tc.limit-tc.rss)
				admissionAvailable = max(int64(0), headroom/3*2+(headroom%3)*2/3-tc.reserved)
			}
			for _, ask := range []int64{0, max(0, admissionAvailable-1), admissionAvailable, admissionAvailable + 1} {
				if ask <= admissionAvailable {
					require.Equal(t, admissionAvailable-ask, left)
					require.Equal(t, admissionAvailable, left)
			initialAsk := int64(math.MaxInt64)
			if merge {
				initialAsk = initialAsk/3*2 + (initialAsk%3)*2/3
			}
			_, ok := m.Acquire(initialAsk)
				if ok || left != 0 || m.reserved.Load() != initialAsk {
			require.Zero(t, m.Release(initialAsk))
			if merge {
				// Two bytes of headroom admit one byte after the margin.
				m.rss.Store(98)
			} else {
				m.rss.Store(99)
			}
			wantAvailable := int64(1)
			if merge {
				wantAvailable = 2 // Available reports raw headroom, not admission margin.
			}
			require.Equal(t, wantAvailable, m.Release(2))
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			for _, ask := range []int64{0, max(0, tc.avail-1), tc.avail, tc.avail + 1} {
				if ask <= tc.avail {
					require.Equal(t, tc.avail-ask, left)
					require.Equal(t, tc.avail, left)
			_, ok := m.Acquire(math.MaxInt64)
				if ok || left != 0 || m.reserved.Load() != math.MaxInt64 {
			require.Zero(t, m.Release(math.MaxInt64))
			m.rss.Store(99)
			require.Equal(t, int64(1), m.Release(2))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0f2e1996` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T14:47:47.163Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796222867163",
    "title": "enforce aggregate TN-memory headroom at admission",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "334f5e15bf10b75dc7f5786f2feca415f3e8df564bad72abbc7902b22e717699"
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
        "Harvested/verified timestamp recorded: 2026-12-02T14:47:47.163Z"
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
  "auth_token": "7d687d00d07921d6091f8c00598167f58629ac059f3542cd6434448fca509e05"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

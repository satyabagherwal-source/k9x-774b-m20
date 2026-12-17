# Candidate Directive: [CD-NS7P] Zero-Allocation In-Place Slice Filtering with Capacity Retention

<!-- PROVENANCE_START
{
  "source_repository": "gravitl-netmaker-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T09:21:18.790Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-gravitl-netmaker-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl-netmaker-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T09:21:18.790Z`  
> **Learning ID**: `LEARN-EVO-gravitl-netmaker-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When stripping or filtering items from a Go slice in high-frequency control loops, developers MUST use the zero-allocation, two-pointer slice expression idiom (`out := s[:0]`) over index-splicing (`append(s[:i], s[i+1:]...)`).

**WHY**:
The common pattern `append(slice[:i], slice[i+1:]...)` has two distinct bugs:
1. When iterating with `for i := range slice`, mutating the slice inline invalidates subsequent indices and can cause an `index out of range` panic or skip elements.
2. Slicing with `append` can corrupt the underlying backing array if references to the original slice persist elsewhere, causing shared memory state corruption. 
Using `out := s[:0]` retains the underlying backing memory buffer (0 allocations, $O(N)$ run-time), guarantees item order stability, and eliminates index shifting bugs.

**WHEN TO APPLY**:
Subsystems running synchronization cycles, routing table generation, ACL evaluations, and node-peer list purges where slices are repeatedly filtered.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// RemoveAllFromSlice removes every occurrence of target from s using zero allocations
func RemoveAllFromSlice[T comparable](s []T, target T) []T {
	if len(s) == 0 {
		return s
	}
	// Re-slice to length 0 while retaining original capacity
	out := s[:0]
	for _, item := range s {
		if item != target {
			out = append(out, item)
		}
	}
	// Zero out vacated elements to prevent GC memory leaks for pointers
	var zero T
	for i := len(out); i < len(s); i++ {
		s[i] = zero
	}
	return out
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Mutating slice in-place with append during iteration or element removal
func BuggyRemoveStringSlice(slice []string, i int) []string {
	// Modifies backing array; if caller keeps original slice reference,
	// elements shift unexpectedly, leading to corrupted shared state!
	return append(slice[:i], slice[i+1:]...)
}
```

**VERIFICATION METHOD**:
Enforce test suites using `testing.AllocsPerRun(100, func() { ... })` guaranteeing 0 allocations during filtering operations. Run static analysis via `govet` and `golangci-lint` to reject loops modifying slice length while indexing over it.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T09:21:18.996Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797499278996",
    "title": "Zero-Allocation In-Place Slice Filtering with Capacity Retention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gravitl-netmaker-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e8aca3c58ac5982240c33e6b5d3d4db8e3c731c236ce902514c53092716e2223"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-17T09:21:18.996Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "f169c59433d02278cc1c4fe9860fc3baa9c3053c37f9677364bf04d6d3628680"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

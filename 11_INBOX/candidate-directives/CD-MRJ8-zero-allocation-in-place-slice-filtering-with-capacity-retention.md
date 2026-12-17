# Candidate Directive: [CD-MRJ8] Zero-Allocation In-Place Slice Filtering with Capacity Retention

<!-- PROVENANCE_START
{
  "source_repository": "gravitl/netmaker",
  "source_url": "https://github.com/gravitl/netmaker",
  "source_version": "ff83827f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T09:20:31.460Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-gravitl-netmaker",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [gravitl/netmaker](https://github.com/gravitl/netmaker) (Revision: `ff83827f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T09:20:31.460Z`  
> **Learning ID**: `learn-github-gravitl-netmaker`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-17T09:20:31.459Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797499231459",
    "title": "Zero-Allocation In-Place Slice Filtering with Capacity Retention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "gravitl/netmaker",
    "source_uri": "https://github.com/gravitl/netmaker",
    "source_version": "HEAD",
    "content_hash": "e8aca3c58ac5982240c33e6b5d3d4db8e3c731c236ce902514c53092716e2223"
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
        "Harvested/verified timestamp recorded: 2026-12-17T09:20:31.459Z"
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
  "auth_token": "6f8321b26ff2b0bd2ff27c8c41ccdb178d28ad34ab79e16e39c5a3ac1e22813d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-QSTP] system,fulltext2): harden load budget, V6 decode bounds, INCLUDE metadata, datal

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "f0266339",
  "license": "Apache-2.0",
  "timestamp": "2027-01-02T01:26:30.253Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `f0266339`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-02T01:26:30.253Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/common/system/init_output_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `70e3b3c6`: system,fulltext2): harden load budget, V6 decode bounds, INCLUDE metadata, datalink errors, and deep pagination. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/common/system/init_output_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		initMem uint64
			name:    "container without controllers or host stats",
			initMem: 0,
			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: failHost},
			wantMem: 0,
		},
		{
			name:    "container without controllers falls back to host memory at init",
			initMem: 0,
			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
			want: "matrixone: failed to get cgroup cpu stats: no cgroup controller\n" +
				"matrixone: failed to get cgroup mem limit: no cgroup controller\n",
			wantCPU: 3,
			wantMem: NormalizeMemoryCapacity(hostTotal),
			name:    "container preserves known quota on transient cgroup read error",
			initMem: 4 << 30,
			src:     quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
			wantMem: 4 << 30,
		},
		{
			name:    "container preserves known quota on zero cgroup reading",
			initMem: 4 << 30,
			src: quotaSources{
				inContainer: true,
				cpuStats:    failCPU,
				memLimit:    func(int) (int64, error) { return 0, nil },
				hostMemory:  host,
			},
			want:    "matrixone: failed to get cgroup cpu stats: no cgroup controller\n",
			want
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			name: "container without controllers or host stats",
			src:  quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: failHost},
			wantMem: 5,
			name: "container without controllers falls back to host memory",
			src:  quotaSources{inContainer: true, cpuStats: failCPU, memLimit: failMem, hostMemory: host},
			memoryTotal.Store(5)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `70e3b3c6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T01:26:30.251Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798853190251",
    "title": "system,fulltext2): harden load budget, V6 decode bounds, INCLUDE metadata, datal",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "0a0e6bf9158caa8061cb2b9cdebef4a4d82a18a204948ac0b3f2ba6ebb6c5dd2"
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
        "Harvested/verified timestamp recorded: 2027-01-02T01:26:30.251Z"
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
  "auth_token": "4e970c3bf9a6d8a95e9876f42979a83df839f7c341c9152b01ae50cdebe2d3c6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

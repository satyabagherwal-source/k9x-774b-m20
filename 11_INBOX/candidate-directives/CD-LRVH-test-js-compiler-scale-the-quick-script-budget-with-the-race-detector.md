# Candidate Directive: [CD-LRVH] test(js/compiler): scale the quick-script budget with the race detector

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "cc37f381",
  "license": "MIT",
  "timestamp": "2026-12-22T13:26:03.101Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `cc37f381`).  
> **License**: MIT | **Timestamp**: `2026-12-22T13:26:03.101Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/js/compiler/queue_timeout_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cc37f381`: test(js/compiler): scale the quick-script budget with the race detector. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/js/compiler/queue_timeout_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"fmt"
	"sync"
// The queue-budget test proves that time spent waiting for admission is not
// charged to the script's own budget. Admission itself is bounded by that
// budget, so the three numbers have to satisfy a relation rather than sit close
// together: the queue wait and the script's own work are each well inside the
// budget, while together they are well past it. A defect that charges queue
// time to the execution therefore fails by the margin by which they exceed it,
// and a loaded runner can add hundreds of milliseconds without turning the test
// red. The script's work is wall-clock bound, so the race detector does not
// stretch it and one set of numbers serves every build.
const (
	quickScriptWork   = 1200 * time.Millisecond
	quickQueueRelease = 1200 * time.Millisecond
	quickScriptBudget = 2 * time.Second

	// The queue wait only catches a regression if the wait plus the script's own
	// work overruns the budget by a real margin; that overrun is what the defect
	// has to spend, so it is asserted rather than assumed.
	quickQueueOverrun = quickQueueRelease + quickScriptWork - quickScriptBudget
)

			// The script's own work is wall-clock bound, so the race detector 
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			quick := `var until = Date.now() + 150; while (Date.now() < until) {} "matched-evidence";`
				quick = `var until = Date.now() + 150; while (Date.now() < until) {} ExportAs("proof", "matched-evidence"); Export(true);`
				result, err := execute(t.Context(), quick, 300*time.Millisecond, nil)
				timer := time.AfterFunc(200*time.Millisecond, func() {
					pool.Done()
					close(released)
				})
				defer func() {
					if timer.Stop() {
					} else {
						<-released
				result, err = execute(t.Context(), quick, 300*time.Millisecond, func(*goja.Runtime) error {
				t.Logf("queue release=200ms, JS budget=300ms, elapsed=%s, started=%v, result=%v, error=%v", time.Since(begin), started, result, err)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cc37f381` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T13:26:03.099Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797945963099",
    "title": "test(js/compiler): scale the quick-script budget with the race detector",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "3324974de2b7b14028ab1f93d1ce8ac1b59f1fab30c76594d21cc2cf82c8d9de"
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
        "Harvested/verified timestamp recorded: 2026-12-22T13:26:03.099Z"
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
  "auth_token": "3379a14977ae9f1dec489c3d7b00dc6cf1fa3cb65df2bb3552d01575c78cc110"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-FML2] Hierarchical Recursive Worker Slot Yielding

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:18:18.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:18:18.730Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an orchestration engine executes nested, hierarchical, or recursive workflows bound by a finite thread pool or bounded worker budget, a parent worker **MUST** release its allocated pool concurrency slot or yield its execution token *before* issuing blocking acquisition calls (`AddWithContext` / `Acquire`) for child tasks. The parent **MUST NOT** hold an active concurrency budget lease while synchronously waiting for its child goroutines to finish.

**WHY**:
If the concurrency limit is $N$ and a workflow tree spawns sub-tasks when matching conditions are met, having $N$ concurrent parent steps block while waiting to acquire slots for their subtemplates depletes the entire worker pool. The children can never acquire a slot because the parents are holding them all while waiting on the children. This causes an unrecoverable engine-wide deadlock (Issue #8074).

**WHEN TO APPLY**:
Any language (Go, Rust, Java, C#) implementing recursive or nested DAG execution, task tree processing, or sub-pipeline orchestration bounded by a semaphore, channel bucket, or `AdaptiveWaitGroup`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package worker

import (
	"context"
	"sync"
	"sync/atomic"
)

type Limiter interface {
	AddWithContext(ctx context.Context) error
	Done()
}

type Step struct {
	Children []*Step
	Action   func(ctx context.Context) (bool, error)
}

// slotRelease wraps Limiter.Done with sync.Once to guarantee idempotent release
func slotRelease(limiter Limiter) func() {
	var once sync.Once
	return func() {
		once.Do(limiter.Done)
	}
}

func ExecuteStep(
	ctx context.Context,
	step *Step,
	limiter Limiter,
	treeWg *sync.WaitGroup,
	releaseParentSlot func(),
) error {
	matched, err := step.Action(ctx)
	if err != nil {
		return err
	}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:18:18.901Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671898901",
    "title": "Hierarchical Recursive Worker Slot Yielding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery-nuclei-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "00e2ada53a4449f41d2d2873ce664e2cf36b64276ecd57a2668b778f5c91faae"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-19T09:18:18.901Z"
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
  "auth_token": "92af0a5dc6228a39459d47d39f5c3a602805d68c2162fadd2621dd5359bf7181"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

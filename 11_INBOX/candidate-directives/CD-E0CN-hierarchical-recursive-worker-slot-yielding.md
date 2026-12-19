# Candidate Directive: [CD-E0CN] Hierarchical Recursive Worker Slot Yielding

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "54543f75",
  "license": "MIT",
  "timestamp": "2026-12-19T09:17:03.431Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `54543f75`).  
> **License**: MIT | **Timestamp**: `2026-12-19T09:17:03.431Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

	if matched && len(step.Children) > 0 {
		// CRITICAL INVARIANT: Release parent worker slot BEFORE child acquisition
		// This prevents pool exhaustion deadlocks when tree depth >= pool size.
		if releaseParentSlot != nil {
			releaseParentSlot()
		}

		for _, child := range step.Children {
			if err := limiter.AddWithContext(ctx); err != nil {
				return err
			}
			treeWg.Add(1)

			go func(c *Step) {
				defer treeWg.Done()
				childRelease := slotRelease(limiter)
				defer childRelease()

				_ = ExecuteStep(ctx, c, limiter, treeWg, childRelease)
			}(child)
		}
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Holding parent slot while blocking on child slot acquisition
func BadExecuteStep(ctx context.Context, step *Step, limiter Limiter, wg *sync.WaitGroup) {
	matched, _ := step.Action(ctx)
	if matched {
		for _, child := range step.Children {
			// DEADLOCK HAZARD: If all limiter slots are consumed by parent tasks,
			// this call blocks forever. The children never start, and parents never finish.
			limiter.AddWithContext(ctx) 
			go func(c *Step) {
				defer limiter.Done()
				BadExecuteStep(ctx, c, limiter, wg)
			}(child)
		}
	}
}
```

**VERIFICATION METHOD**:
Execute an integration test with `limiter.Size = 2` and a 3-tier deep workflow chain where each step triggers at least 2 children. The test must complete within a strict timeout (e.g., 5 seconds) without hanging:
```go
func TestWorkflowNestedDeadlock(t *testing.T) {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	// Initialize tree depth 5 with concurrency pool size 2
	// Verify ExecuteStep finishes cleanly without timeout expiration
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:17:03.429Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671823429",
    "title": "Hierarchical Recursive Worker Slot Yielding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "projectdiscovery/nuclei",
    "source_uri": "https://github.com/projectdiscovery/nuclei",
    "source_version": "HEAD",
    "content_hash": "57a15e1be9c327f905a7502b448b32740519e58c1762bca9643a6002fa84ed00"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:17:03.430Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "1ea6b1011fc0b06472f1bf2dd33a38366195405da28be75f9786bf6b43cab553"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

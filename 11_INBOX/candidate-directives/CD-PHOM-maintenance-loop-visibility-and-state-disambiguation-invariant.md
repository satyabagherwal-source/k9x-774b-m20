# Candidate Directive: [CD-PHOM] Maintenance-Loop Visibility and State Disambiguation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "PeerDB-io/peerdb",
  "source_url": "https://github.com/PeerDB-io/peerdb",
  "source_version": "30619301",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T09:36:00.454Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-peerdb-io-peerdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [PeerDB-io/peerdb](https://github.com/PeerDB-io/peerdb) (Revision: `30619301`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T09:36:00.454Z`  
> **Learning ID**: `learn-github-peerdb-io-peerdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Long-running background operations that alter worker or workflow operational states (e.g., maintenance pauses, rolling restarts, catalog migrations) MUST emit customer-visible log events at state transition boundaries immediately upon status verification, and MUST NOT rely exclusively on internal status polling loops.

**WHY**:
When an automated maintenance routine pauses a pipeline via an internal orchestrator, users and downstream observability agents observe the workflow as `PAUSED` or `IDLE` with zero progress. Without boundary transition logs emitted to customer-facing channels, planned maintenance is indistinguishable from infrastructure stalls, deadlocks, or replication slot failures, triggering false-positive incident responses.

**WHEN TO APPLY**:
Apply to any distributed worker system, Temporal/Cadence activity, Kubernetes operator, or background scheduler that programmatically suspends streaming ingestion, database mirrors, or consumer groups.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package activities

import (
	"context"
	"fmt"
	"time"
)

type Alerter interface {
	LogFlowInfo(ctx context.Context, flowName string, msg string)
	LogFlowError(ctx context.Context, flowName string, err error) error
}

type MaintenanceActivity struct {
	Alerter Alerter
}

func (a *MaintenanceActivity) PauseMirrorIfRunning(
	ctx context.Context,
	flowName string,
	pollStatusFn func(context.Context) (isPaused bool, err error),
) (bool, error) {
	// Await state convergence deterministically
	paused, err := RunUntilCondition(ctx, 10*time.Second, 30*time.Second, func() (bool, error) {
		return pollStatusFn(ctx)
	})
	if err != nil {
		return false, fmt.Errorf("failed waiting for mirror %s to pause: %w", flowName, err)
	}

	// CRITICAL INVARIANT: Emit human-readable boundary state to tenant-visible event stream
	a.Alerter.LogFlowInfo(
		ctx,
		flowName,
		"Mirror paused for maintenance, it will resume automatically once maintenance completes",
	)
	return paused, nil
}

func (a *MaintenanceActivity) ResumeMirror(ctx context.Context, flowName string, resumeSignalFn func(context.Context) error) error {
	if err := resumeSignalFn(ctx); err != nil {
		return fmt.Errorf("failed to signal resume for mirror %s: %w", flowName, err)
	}
	// CRITICAL INVARIANT: Clear operator ambiguity immediately upon resume confirmation
	a.Alerter.LogFlowInfo(ctx, flowName, "Mirror resume signaled after maintenance")
	return nil
}

func RunUntilCondition(ctx context.Context, interval, timeout time.Duration, condition func() (bool, error)) (bool, error) {
	deadline := time.Now().Add(timeout)
	for {
		ok, err := condition()
		if err != nil {
			return false, err
		}
		if ok {
			return true, nil
		}
		if time.Now().After(deadline) {
			return false, fmt.Errorf("timed out after %v", timeout)
		}
		select {
		case <-ctx.Done():
			return false, ctx.Err()
		case <-time.After(interval):
		}
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Polling for pause completion and returning silently without customer-visible
// logging. External consumers cannot distinguish administrative pause from fatal hang.
func (a *MaintenanceActivity) UnsafePause(ctx context.Context, mirrorName string) (bool, error) {
	return RunUntilCondition(ctx, 10*time.Second, 30*time.Second, func() (bool, error) {
		return checkStatus(ctx, mirrorName)
	})
	// Silent exit leaves user interface displaying "PAUSED" with zero contextual logs.
}
```

**VERIFICATION METHOD**:
Implement a mock `Alerter` in the test suite and verify that `PauseMirrorIfRunning` asserts:
`alerter.AssertCalled(t, "LogFlowInfo", ctx, mirrorName, mock.MatchedBy(func(s string) bool { return strings.Contains(s, "maintenance") }))`

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:00.453Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191360453",
    "title": "Maintenance-Loop Visibility and State Disambiguation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "PeerDB-io/peerdb",
    "source_uri": "https://github.com/PeerDB-io/peerdb",
    "source_version": "HEAD",
    "content_hash": "dc7a76002403232e42e9a4b1895e5920a89e35a46ffd84f2240212adfe88d5ba"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:00.453Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "c7c51d27b3a0cb68406bf819d39d69591b761125d6dbfc239e990b4593c487e2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

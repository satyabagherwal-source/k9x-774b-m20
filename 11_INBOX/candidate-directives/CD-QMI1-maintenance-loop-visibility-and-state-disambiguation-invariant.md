# Candidate Directive: [CD-QMI1] Maintenance-Loop Visibility and State Disambiguation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "peerdb-io-peerdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:53.077Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-peerdb-io-peerdb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [peerdb-io-peerdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:53.077Z`  
> **Learning ID**: `LEARN-EVO-peerdb-io-peerdb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:36:53.352Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798191413352",
    "title": "Maintenance-Loop Visibility and State Disambiguation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "peerdb-io-peerdb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ab2c540ca51f716b83c655948ab68629467c1ee215ce366ed3e552d06ebad8fd"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:36:53.352Z"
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
  "auth_token": "3d63d67e7a28c2a489effa1376921b1df57c2739041262717f529885a86fa731"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

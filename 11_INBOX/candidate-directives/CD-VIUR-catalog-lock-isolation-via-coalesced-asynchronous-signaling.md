# Candidate Directive: [CD-VIUR] Catalog Lock Isolation via Coalesced Asynchronous Signaling

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin-matrixone-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T08:26:58.113Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-matrixorigin-matrixone-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin-matrixone-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T08:26:58.113Z`  
> **Learning ID**: `LEARN-EVO-matrixorigin-matrixone-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an internal subsystem (e.g., catalog, lock manager, memory registry) holds critical data structure locks during transaction commit, rollback, or object publication, it **MUST NOT** synchronously push notifications into bounded channels consumed by background work schedulers. It **MUST** mutate an atomically/mutex-protected aggregation struct (such as coalesced pending counts) and trigger an unblocking, non-blocking single-capacity wake signal (`select { case wake <- struct{}{}: default: }`).

**WHY**:
Synchronous or bounded channel sends under catalog or table locks cause transitive deadlocks:
1. Thread A holds Catalog Write Lock $\rightarrow$ attempts send to full `msgChan` (blocked on Scheduler).
2. Scheduler loop processing `msgChan` $\rightarrow$ requires Catalog Read Lock to inspect table metadata $\rightarrow$ **Deadlock**.
3. Dropping table operations concurrently causes abandoned objects or resurrected operations if uncommitted/rolled-back table IDs are not explicitly pruned from the aggregation map before dispatch.

**WHEN TO APPLY**:
Apply in multi-threaded storage engines, transaction coordinators, and event-driven schedulers where metadata modifications trigger background tasks (compaction, garbage collection, merge, flush) and background processors must query catalog metadata.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Package merge: Non-blocking coalesced notification with terminal rollback reclamation

type pendingObjectOps struct {
	table catalog.MergeTable
	count int
}

type MergeScheduler struct {
	objectOpsMu      sync.Mutex
	pendingObjectOps map[uint64]pendingObjectOps
	objectWake       chan struct{} // Capacity must be exactly 1
	msgChan          chan *MMsg
}

func (s *MergeScheduler) OnCreateNonAppendObject(table catalog.MergeTable) {
	// Guard against rolled back tables immediately
	if table.IsCreateRolledBack() {
		return
	}

	s.objectOpsMu.Lock()
	if s.pendingObjectOps == nil {
		s.pendingObjectOps = make(map[uint64]pendingObjectOps)
	}
	pending := s.pendingObjectOps[table.ID()]
	pending.table = table
	pending.count++
	s.pendingObjectOps[table.ID()] = pending
	s.objectOpsMu.Unlock()

	// Capacity-1 non-blocking wake: Coalesces N object events into 1 scheduler wake-up
	select {
	case s.objectWake <- struct{}{}:
	default:
	}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:26:58.225Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545618225",
    "title": "Catalog Lock Isolation via Coalesced Asynchronous Signaling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin-matrixone-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "07df3d1399a4acb503e9eb5f29b26dfb20cb75a8c7e4dadf492335ee12bd1bef"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:26:58.226Z"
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
  "auth_token": "1b6d7039ce074af988fa304d3e0ab18382455d067771b03f167b97b328d5151a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

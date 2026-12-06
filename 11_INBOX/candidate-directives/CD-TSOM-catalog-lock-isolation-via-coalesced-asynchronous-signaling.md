# Candidate Directive: [CD-TSOM] Catalog Lock Isolation via Coalesced Asynchronous Signaling

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "38db73c9",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T08:25:37.654Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `38db73c9`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T08:25:37.654Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
}

func (s *MergeScheduler) OnCreateTableRollback(table catalog.MergeTable) {
	s.objectOpsMu.Lock()
	delete(s.pendingObjectOps, table.ID())
	s.objectOpsMu.Unlock()

	// Wake scheduler to ensure in-flight loops do not process stale references
	select {
	case s.objectWake <- struct{}{}:
	default:
	}
}

func (s *MergeScheduler) drainPendingObjectOps() {
	s.objectOpsMu.Lock()
	if len(s.pendingObjectOps) == 0 {
		s.objectOpsMu.Unlock()
		return
	}
	snapshot := s.pendingObjectOps
	s.pendingObjectOps = make(map[uint64]pendingObjectOps)
	s.objectOpsMu.Unlock()

	for tableID, pending := range snapshot {
		// Recheck terminal state under lock or via immutable flag
		if pending.table.IsCreateRolledBack() {
			continue
		}
		s.handleObjectOpsN(pending.table, pending.count)
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Direct synchronous or bounded channel push inside metadata critical section
func (s *MergeScheduler) BadOnCreateObject(table catalog.MergeTable) {
	// If msgChan fills (e.g. 4096 capacity exhausted under high ingest),
	// this blocks holding the Catalog Table Lock.
	// Scheduler cannot drain msgChan because its worker needs the Catalog Lock -> SYSTEM HALT.
	s.msgChan <- &MMsg{Kind: MMsgKindTableChange, Table: table}
}
```

**VERIFICATION METHOD**:
Verify using a concurrent stress harness running with Go's race detector (`go test -race -count=1`):
1. Spawn 64 concurrent goroutines creating objects in uncommitted transactions while exhausting the scheduler queue.
2. Induce concurrent `PrepareRollback` invocations.
3. Assert that zero goroutines block longer than 100ms and no rolled-back table operations survive in `pendingObjectOps`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T08:25:37.652Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796545537652",
    "title": "Catalog Lock Isolation via Coalesced Asynchronous Signaling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "67cb8e1241f23ee741b36cec5180a34db792d880c6d0bbe18d6ff33bfea8bae6"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T08:25:37.652Z"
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
  "auth_token": "01ab065645203636c35d9c4eebb4c43a84ffe77fb943cb9c9b28001b32e81667"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

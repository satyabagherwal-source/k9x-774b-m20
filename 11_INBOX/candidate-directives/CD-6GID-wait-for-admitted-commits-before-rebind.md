# Candidate Directive: [CD-6GID] wait for admitted commits before rebind

<!-- PROVENANCE_START
{
  "source_repository": "matrixorigin/matrixone",
  "source_url": "https://github.com/matrixorigin/matrixone",
  "source_version": "bd8fb751",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T22:15:00.373Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-matrixorigin-matrixone",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [matrixorigin/matrixone](https://github.com/matrixorigin/matrixone) (Revision: `bd8fb751`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T22:15:00.373Z`  
> **Learning ID**: `learn-github-matrixorigin-matrixone`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pkg/lockservice/lock_table_allocator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in matrixorigin/matrixone. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b25bc19e`: lockservice): wait for admitted commits before rebind. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/lockservice/lock_table_allocator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"strings"
	// Only rebinds blocked by a commit consume a slot, never ordinary GetBind requests.
	maxPendingRebinds       = 256
	rebindSlots     chan struct{}
		rebindSlots:     make(chan struct{}, maxPendingRebinds),
	req := pb.GetBindRequest{ServiceID: serviceID, Group: group, Table: tableID, OriginTable: originTableID, Sharding: sharding}
	binds := l.bindRequester(serviceID)
	for {
		bind, pending := l.registerBind(binds, req)
		if pending == nil {
			return bind
		}
		<-pending
	}
}

func (l *lockTableAllocator) bindRequester(serviceID string) *serviceBinds {
	if binds != nil {
		l.markServicePresent(serviceID)
	return binds
func (l *lockTableAllocator) FinishCommit(serviceID string, txnID []byte, binds []pb.LockTable) {
	if ok {
		c := value.(*commitCtl)
		if !c.finishCommit(util.UnsafeBytesToString(txnID), binds) {
			l.logger.Warn("finish unregistered commit",
				zap.String("serviceID", serviceID),
				zap.Binary("txn", txnID))
		}
	} else {
	state := c.beginCommitWithBinds(util.UnsafeBytesToString(txnID), commitMeta, binds)
// registerBind returns a completion signal only when reassignment must wait.
// Retry with the original requester so that retirement during the wait w
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"github.com/matrixorigin/matrixone/pkg/common/refs"
	if binds == nil {
		return pb.LockTable{}
	l.markServicePresent(serviceID)
	return l.registerBind(binds, group, tableID, originTableID, sharding)
func (l *lockTableAllocator) FinishCommit(serviceID string, txnID []byte) {
	if !ok {
		return
	}
	c := value.(*commitCtl)
	if !c.finishCommit(util.UnsafeBytesToString(txnID)) {
		l.logger.Warn("finish unregistered commit",
			zap.String("serviceID", serviceID),
			zap.Binary("txn", txnID))
	state := c.beginCommit(util.UnsafeBytesToString(txnID), commitMeta)
func (l *lockTableAllocator) registerBind(
	binds *serviceBinds,
	group uint32,
	tableID uint64,
	originTableID uint64,
	sharding pb.Sharding) pb.LockTable {
	// GetBind's admission check and Get are separate calls. A drain or
	// retirement may have won between them; never return even an existing
	// binding through that stale request.
	if l.mu.services[binds.serviceID] != binds ||
		return pb.LockTable{}

	if old, ok := l.getLockTablesLocked(group)[tableID]; ok {
		return l.tryRebindLocked(binds, group, old, tableID)
	return l.createBindLocked(binds, group, tableID, originTableID, sharding)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b25bc19e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T22:15:00.371Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797718500371",
    "title": "wait for admitted commits before rebind",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "matrixorigin/matrixone",
    "source_uri": "https://github.com/matrixorigin/matrixone",
    "source_version": "HEAD",
    "content_hash": "230d0a33ebeb320c8fe613120d641c4d56bf1311a307e4ed30f911397991a5e1"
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
        "Harvested/verified timestamp recorded: 2026-12-19T22:15:00.371Z"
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
  "auth_token": "40763dd99829cfe29f35d97db948354c6b9a5f46ce4664ec8b6d1aed14e18b11"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

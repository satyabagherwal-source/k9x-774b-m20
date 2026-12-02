# Candidate Directive: [CD-8P67] Empirical Invariant Guard in TLogServer.cpp

<!-- PROVENANCE_START
{
  "source_repository": "apple/foundationdb",
  "source_url": "https://github.com/apple/foundationdb",
  "source_version": "25d8e2c0",
  "license": "Apache-2.0",
  "timestamp": "2026-12-02T20:38:22.063Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apple-foundationdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apple/foundationdb](https://github.com/apple/foundationdb) (Revision: `25d8e2c0`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-02T20:38:22.063Z`  
> **Learning ID**: `learn-github-apple-foundationdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `fdbserver/tlog/TLogServer.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apple/foundationdb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `25d8e2c0`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `fdbserver/tlog/TLogServer.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
// LogData::removed can outlive the shared TLog. Own the state needed across suspension points.
Future<Void> rejoinClusterController(Reference<AsyncVar<ServerDBInfo> const> dbInfo,
                                     UID tlogDataId,
                                     Future<Void> terminated,
	while (!terminated.isReady()) {
		auto const& inf = dbInfo->get();
			if (buggify()) {
				co_await race(delay(SERVER_KNOBS->BUGGIFY_WORKER_REMOVED_MAX_LAG * deterministicRandom()->random01()),
				              terminated);
			}
			TraceEvent("StoppingTLog", tlogDataId)
			if (terminated.isReady()) {
				break;
			}
			if (!lastMasterLifetime.isEqual(dbInfo->get().masterLifetime)) {
				    .detail("ClusterController", dbInfo->get().clusterInterface.id())
				    .detail("DbInfoMasterLifeTime", dbInfo->get().masterLifetime.toString())
				auto res = co_await race(brokenPromiseToNever(dbInfo->get().clusterInterface.tlogRejoin.getReply(req)),
				                         dbInfo->onChange(),
				                         terminated);
						lastMasterLifetime = dbInfo->get().masterLifetime;
				co_await race(dbInfo->onChange(), terminated);
			co_await race(registerWithCC, dbInfo->onChange(), t
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// send stopped promise instead of LogData* to avoid reference cycles
Future<Void> rejoinClusterController(TLogData* self,
	while (true) {
		auto const& inf = self->dbInfo->get();
			if (buggify())
				co_await delay(SERVER_KNOBS->BUGGIFY_WORKER_REMOVED_MAX_LAG * deterministicRandom()->random01());
			TraceEvent("StoppingTLog", self->dbgid)
		}

		if (self->terminated.isSet()) {
			co_return;
			if (!lastMasterLifetime.isEqual(self->dbInfo->get().masterLifetime)) {
				    .detail("ClusterController", self->dbInfo->get().clusterInterface.id())
				    .detail("DbInfoMasterLifeTime", self->dbInfo->get().masterLifetime.toString())
				auto res =
				    co_await race(brokenPromiseToNever(self->dbInfo->get().clusterInterface.tlogRejoin.getReply(req)),
				                  self->dbInfo->onChange());
						lastMasterLifetime = self->dbInfo->get().masterLifetime;
				} else {
					ASSERT(res.index() == 1);
				co_await self->dbInfo->onChange();
			co_await (registerWithCC || self->dbInfo->onChange());
		logData->removed = rejoinClusterController(
		    self, recruited, logData->recoveryCount, logData->stoppedPromise, registerWithCC.getFuture(), false);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `25d8e2c0` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T20:38:22.061Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796243902061",
    "title": "Empirical Invariant Guard in TLogServer.cpp",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apple/foundationdb",
    "source_uri": "https://github.com/apple/foundationdb",
    "source_version": "HEAD",
    "content_hash": "c2219594011eb7ac019389c0be12b07de8d1c3b643b9fc80c56a2706277bc7ea"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T20:38:22.061Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "1cc0b7bd58acbb8da30aa74e44dc4e83325b6954fd4b8bd426d132c711c6dffa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

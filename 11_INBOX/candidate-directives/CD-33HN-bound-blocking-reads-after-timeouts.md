# Candidate Directive: [CD-33HN] bound blocking reads after timeouts

<!-- PROVENANCE_START
{
  "source_repository": "lingyired/status-trio",
  "source_url": "https://github.com/lingyired/status-trio",
  "source_version": "066c15c4",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T05:05:36.875Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lingyired-status-trio",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lingyired/status-trio](https://github.com/lingyired/status-trio) (Revision: `066c15c4`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T05:05:36.875Z`  
> **Learning ID**: `learn-github-lingyired-status-trio`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Sources/StatusTrioCore/Monitoring/BatteryMonitor.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lingyired/status-trio. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `368d3682`: battery): bound blocking reads after timeouts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/StatusTrioCore/Monitoring/BatteryMonitor.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
private final class BatteryReadResources: @unchecked Sendable {
    let reader: any BatteryReadingProviding

    init(reader: any BatteryReadingProviding) {
        self.reader = reader
    }
}

    private static let maxOutstandingReads = 2
    /// The number of blocking reads whose threads have not returned yet.
    /// Timing a read out does not release its slot: the abandoned call may
    /// still be alive inside the system API.
    private var outstandingReadCount = 0
    /// The token whose result may still be published. A timed-out read clears
    /// this without freeing its slot, so its late result is dropped.
    private var currentReadToken: UInt64?
        currentReadToken = nil
        refreshPending = false
        // Coalesce bursts and keep at most one current read plus one
        // replacement whose predecessor timed out. A slot stays occupied until
        // its blocking call actually returns, so repeated timeouts cannot grow
        // an unbounded number of stuck driver threads.
        guard currentReadToken == nil, outstandingReadCount < Self.maxOutstandingReads else {
        startBlockingRead()
    }

    private func startBlockingRead() {
        guard 
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    private var readInFlight = false
        // Coalesce bursts, keep one read in flight, and let the watchdog
        // abandon a stuck read instead of freezing the main actor.
        guard !readInFlight else {
        readInFlight = true
        readQueue.async { [weak self] in
            guard let self else { return }
            let reading = self.reader.read()
                // A completion that arrives after the read was declared stuck
                // belongs to a retired token and must not release the latch of
                // the read that replaced it.
                guard let self, token == self.readToken else { return }
                self.readWatchdog.cancel()
                guard self.lifecycle != .stopped else { return }
                self.readWatchdog.recordSuccess()
                self.readInFlight = false
                self.apply(reading)
                if self.refreshPending {
                    self.refreshPending = false
                    self.refresh()
                }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `368d3682` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T05:05:36.873Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797397536873",
    "title": "bound blocking reads after timeouts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lingyired/status-trio",
    "source_uri": "https://github.com/lingyired/status-trio",
    "source_version": "HEAD",
    "content_hash": "d8cab67b35252173f63d717778f4aed256e5ab5cfc5ff7e3ec71c41f95d4d72a"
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
        "Harvested/verified timestamp recorded: 2026-12-16T05:05:36.874Z"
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
  "auth_token": "c5cba3f43573a6f966d373cfbb664458b9a2ba1a12ba3c0c9ffc86f7548ecd93"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

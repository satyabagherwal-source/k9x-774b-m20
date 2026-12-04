# Candidate Directive: [CD-FXKI] apply simulation faults (crash, partition, loss, latency) on every runner

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "014f59e9",
  "license": "NOASSERTION",
  "timestamp": "2026-12-04T09:35:29.202Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `014f59e9`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-04T09:35:29.202Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/node/network_bridge/in_memory.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5242dc5e`: apply simulation faults (crash, partition, loss, latency) on every runner. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/node/network_bridge/in_memory.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Messages that passed every drop rule and were given a latency drawn
    /// from `FaultConfig::latency_range`
    /// Messages delivered by `FaultInjectorState::advance_time` (the
    /// `QueuedDelivery` path, which no runner uses today)
    /// Total latency drawn from `latency_range` (in nanoseconds), summed over
    /// the `messages_queued` messages
    /// Returns the average latency drawn from `latency_range` per message
    /// that received one (`total_latency_nanos / messages_queued`).
            .checked_div(self.messages_queued)
            messages_queued: 20,
            messages_delayed_delivered: 0,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Messages queued for delayed delivery (VirtualTime mode)
    /// Messages delivered after delay
    /// Total latency added (in nanoseconds) across all delayed messages
    /// Returns the average latency added per delayed message.
            .checked_div(self.messages_delayed_delivered)
    /// Opt-in: when true, the network's packet-delivery callback DROPS every
    /// packet to/from a crashed node (`config.crashed_nodes`, counted in
    /// `stats.messages_dropped_crash`) OR blocked by an active partition
    /// (`config.partitions`, counted in `stats.messages_dropped_partition`).
    /// Off by default so merely installing the callback does not silently
    /// change fault behavior for networks that never opted in. Both
    /// `SimNetwork::run_controlled_simulation` (scripted `CrashNode`, #4642 piece F)
    /// and `SimNetwork::run_simulation_direct` (churn driver crashes, #4694) set it
    /// so their injected faults are real packet drops rather than silent no-ops.
    pub enforce_fault_drops: bool,
            enforce_fault_drops: false,
            messages_queued: 0,
            messages_delayed_delivered: 20,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5242dc5e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T09:35:29.200Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796376929200",
    "title": "apply simulation faults (crash, partition, loss, latency) on every runner",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "42bffd97744baa281eb3ab14d206bfa07af10a433ce1d02181ca492bc5a4f950"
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
        "Harvested/verified timestamp recorded: 2026-12-04T09:35:29.200Z"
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
  "auth_token": "27d509fcaaafaecbac9d4430a55b1638c5673d3045e81ec4f347ca25cd8346f7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

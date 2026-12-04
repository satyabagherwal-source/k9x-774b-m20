# Candidate Directive: [CD-MY1J] coalesce 1 Hz telemetry loops, batch neighbor hosting broadcasts, and dro

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "9ed58f07",
  "license": "NOASSERTION",
  "timestamp": "2026-12-04T04:05:01.015Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `9ed58f07`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-04T04:05:01.015Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.claude/rules/transport.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9ed58f07`: node): coalesce 1 Hz telemetry loops, batch neighbor hosting broadcasts, and drop duplicate listener span. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/transport.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
`node/p2p_impl.rs` runs a single coalesced 1 Hz task
(`telemetry_and_bandwidth_sampler`, registered with `BackgroundTaskMonitor`)
that always drives `transport/bandwidth_history.rs` (reading
`TRANSPORT_METRICS.cumulative_bytes_sent/received` into a fixed-size,
one-minute rate buffer for the local dashboard's Data Transfer chart) and
feeds per-node persisted daily/monthly totals (`transport/transfer_totals.rs`,
`SharedTransferTotals`) via a `Weak` handle so node teardown drops the store
cleanly. When telemetry is enabled outside test environments, the same 1 Hz
loop also ticks the three shadow telemetry aggregators (`RttAggregator`,
`DemandAggregator`, `OutboundClassAggregator`). `SharedTransferTotals` skips
`Local::now()` wall-clock lookups while counters are idle (except once per
`PRUNE_INTERVAL`) and flushes atomically to `transfer_totals.json` in the
node's data directory via `spawn_blocking` serialized by `io_lock` and tracked
under `FlushSlot` so shutdown drains any in-flight flush without blocking
Tokio workers. Neither the bandwidth history nor `SharedTransferTotals` emits
telemetry or is read on the data path. The history (`BANDWIDTH_HISTORY`) is
process-global like the cou
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
`transport/bandwidth_history.rs` runs one more always-on 1 Hz task
(`bandwidth_history_sampler`), separate from the shadow telemetry
above: it reads `TRANSPORT_METRICS.cumulative_bytes_sent/received` into
a fixed-size, one-minute rate buffer that only the local dashboard's
Data Transfer chart reads, and feeds per-node persisted daily/monthly
totals (`transport/transfer_totals.rs`, `SharedTransferTotals`) via a
`Weak` handle so node teardown drops the store cleanly. `SharedTransferTotals`
flushes atomically to `transfer_totals.json` in the node's data directory via
`spawn_blocking` serialized by `io_lock` and tracked under `FlushSlot` so
shutdown drains any in-flight flush without blocking Tokio workers. Neither
the sampler nor `SharedTransferTotals` emits telemetry or is read on the data
path. The sampler is registered with `BackgroundTaskMonitor`, and the history
(`BANDWIDTH_HISTORY`) is process-global like the counters, so several nodes in
one test process share it: `MIN_SAMPLE_SPACING` and reading the counters under
the history lock keep two samplers from double-counting or wiping the series.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9ed58f07` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T04:05:01.013Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796357101013",
    "title": "coalesce 1 Hz telemetry loops, batch neighbor hosting broadcasts, and dro",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "5cd1e7ea5f3182044d021bdbd11d6e896ae83cd65887f4483ab87476651a3d71"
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
        "Harvested/verified timestamp recorded: 2026-12-04T04:05:01.013Z"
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
  "auth_token": "a77bb7507fcd6fe58738dae703c4fe8effe579f53dbc06b2ff1dcaedd3292929"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

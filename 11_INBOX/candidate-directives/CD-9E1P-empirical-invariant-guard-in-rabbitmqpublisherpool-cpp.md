# Candidate Directive: [CD-9E1P] Empirical Invariant Guard in RabbitMQPublisherPool.cpp

<!-- PROVENANCE_START
{
  "source_repository": "ClickHouse/ClickHouse",
  "source_url": "https://github.com/ClickHouse/ClickHouse",
  "source_version": "d6555ae3",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T18:14:19.741Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clickhouse-clickhouse",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) (Revision: `d6555ae3`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T18:14:19.741Z`  
> **Learning ID**: `learn-github-clickhouse-clickhouse`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/Storages/RabbitMQ/RabbitMQPublisherPool.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6e02d07e`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Storages/RabbitMQ/RabbitMQPublisherPool.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <base/scope_guard.h>
            idle_publishers.push_back({std::move(publisher), std::chrono::steady_clock::now(), {}});

            /// `acquire` may be waiting for a publisher that is being checked, and can take this one instead.
            pool_changed.notify_one();
    /// The publishers released after this moment have just been used, so they are not checked.
    const auto cleanup_start = std::chrono::steady_clock::now();
    /// Closing a connection may take a while, so it is done at the end.
    std::vector<IdlePublisher> publishers_to_disconnect;

    while (true)
        /// Only one publisher at a time is taken out of the pool: an `INSERT` can use the other ones meanwhile,
        /// and waits for this one only if there are no other ones.
        std::optional<IdlePublisher> idle;
            std::lock_guard lock(mutex);
            auto it = std::find_if(idle_publishers.begin(), idle_publishers.end(), [&](const IdlePublisher & candidate)
            {
                return candidate.released_at < cleanup_start && candidate.checked_at < cleanup_start;
            });
            if (it == idle_publishers.end())
                break;

            idle.emplac
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
#include <iterator>
            idle_publishers.push_back({std::move(publisher), std::chrono::steady_clock::now()});
    std::vector<IdlePublisher> publishers_to_check;
    {
        std::lock_guard lock(mutex);
        publishers_to_check.swap(idle_publishers);
    }
    std::vector<IdlePublisher> usable_publishers;
    for (auto & idle : publishers_to_check)
        if (!idle.publisher->isReusable())
            idle.publisher->disconnect();
            ++num_discarded;
        else
            usable_publishers.push_back(std::move(idle));
    }
    if (num_discarded)
        LOG_DEBUG(log, "Discarded {} idle producer connections, which are no longer usable", num_discarded);
    std::vector<IdlePublisher> excess_publishers;
    {
        if (is_shutdown)
            excess_publishers.swap(usable_publishers);
        }
        else
        {
            /// Publishers released in the meantime are more recent, so the checked ones go to the front.
            idle_publishers.insert(
                idle_publishers.begin(), std::make_move_iterator(usable_publishers.begin()), std::make_move_iterator(usable_publishers.end()));
            /// The released ones may have filled the pool 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6e02d07e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T18:14:19.739Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797444859739",
    "title": "Empirical Invariant Guard in RabbitMQPublisherPool.cpp",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ClickHouse/ClickHouse",
    "source_uri": "https://github.com/ClickHouse/ClickHouse",
    "source_version": "HEAD",
    "content_hash": "3d73dd87bcea9a39323e6ceb24390bf171fb131756b8fd5be09a2c7195f923b1"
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
        "Harvested/verified timestamp recorded: 2026-12-16T18:14:19.739Z"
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
  "auth_token": "64fdc597f21bea2e5db93c70ae7bef50def3dc5c361bf13af375c1988b6ab882"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

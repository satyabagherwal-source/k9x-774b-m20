# Candidate Directive: [CD-05PC] [BugFix] Fix IO reads stalling on the StarOSWorker shard lock

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "1db6fb2d",
  "license": "Apache-2.0",
  "timestamp": "2026-11-30T16:16:26.592Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `1db6fb2d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-30T16:16:26.592Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `be/src/compute_env/staros/staros_worker.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1060b369`: [BugFix] Fix IO reads stalling on the StarOSWorker shard lock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `be/src/compute_env/staros/staros_worker.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
#include <algorithm>

        : _cache_mtx(),
void StarOSWorker::update_shard_count(int64_t delta) {
    std::lock_guard l(_shard_count_mtx);
    const int64_t count = _shard_count.fetch_add(delta, std::memory_order_relaxed) + delta;
    StarOSWorkerMetrics::instance()->staros_shard_count.set_value(count);
}

    // Copied before taking the lock, so the lock only covers the map update.
    ShardInfoDetails details(shard);
    absl::Status st;
    const bool inserted = _shards.lazy_emplace_l(
            shard.id,
            [&](ShardInfoDetails& existing) {
                const auto& old_info = existing.shard_info;
                if (old_info.path_info.has_fs_info() && shard.path_info.has_fs_info() &&
                    old_info.path_info.fs_info().version() < shard.path_info.fs_info().version()) {
                    st = invalidate_fs(old_info);
                    if (!st.ok()) {
                        return;
                    }
                }
                existing = std::move(details);
            },
            [&](const auto& construct) {
                construct(shard.id, std::move(details));
                update_shard_count(1);
            });
    if (!st.o
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
        : _mtx(),
          _cache_mtx(),
          _shards(),
    std::unique_lock l(_mtx);
    auto it = _shards.find(shard.id);
    if (it != _shards.end() && it->second.shard_info.path_info.has_fs_info() && shard.path_info.has_fs_info() &&
        it->second.shard_info.path_info.fs_info().version() < shard.path_info.fs_info().version()) {
        auto st = invalidate_fs(it->second.shard_info);
        if (!st.ok()) {
            return st;
        }
    auto ret = _shards.insert_or_assign(shard.id, ShardInfoDetails(shard));
    StarOSWorkerMetrics::instance()->staros_shard_count.set_value(_shards.size());
    l.unlock();
    if (ret.second) {
    std::unique_lock l(_mtx);
    auto iter = _shards.find(id);
    if (iter != _shards.end()) {
        if (_table_metrics_mgr != nullptr) {
            if (auto table_id = get_table_id(iter->second.shard_info); table_id.has_value()) {
                _table_metrics_mgr->unregister_table(*table_id);
        }
        _shards.erase(iter);
        StarOSWorkerMetrics::instance()->staros_shard_count.set_value(_shards.size());
    std::shared_lock l(_mtx);
    auto it = _shards.find(id);
    if (it == _shards.end()) {
    return it->second.sh
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1060b369` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T16:16:26.590Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796055386590",
    "title": "[BugFix] Fix IO reads stalling on the StarOSWorker shard lock",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "4c68434548f86ec8c7a80aa296c3a9167280e463a08a120506172719f9e22888"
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
        "Harvested/verified timestamp recorded: 2026-11-30T16:16:26.590Z"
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
  "auth_token": "4a4944004b148988730c9311f711b753c1408a9e6854d32dcab63e27d0626a1e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

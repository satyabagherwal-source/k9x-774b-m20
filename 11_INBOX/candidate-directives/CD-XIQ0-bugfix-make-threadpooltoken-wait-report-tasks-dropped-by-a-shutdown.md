# Candidate Directive: [CD-XIQ0] [BugFix] Make ThreadPoolToken::wait() report tasks dropped by a shutdown

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "cb4c6cc6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-10T02:59:16.872Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `cb4c6cc6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-10T02:59:16.872Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `be/src/common/thread/threadpool.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in StarRocks/starrocks. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b0a2175f`: [BugFix] Make ThreadPoolToken::wait() report tasks dropped by a shutdown. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `be/src/common/thread/threadpool.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:

// What a finished wait reports when a shutdown discarded 'num_dropped_tasks' queued tasks. Built after the pool lock
// is released, since a non-OK status allocates.
Status dropped_tasks_status(int64_t num_dropped_tasks) {
    if (num_dropped_tasks > 0) {
        return Status::Aborted(strings::Substitute(
                "$0 queued tasks were dropped by a thread pool shutdown without running", num_dropped_tasks));
    }
    return Status::OK();
}
Status ThreadPoolToken::wait() {
    int64_t num_dropped_tasks = 0;
    {
        std::unique_lock l(_pool->_lock);
        _pool->check_not_pool_thread_unlocked();
        _not_running_cond.wait(l, [&]() { return !is_active(); });
        num_dropped_tasks = _num_dropped_tasks;
    return dropped_tasks_status(num_dropped_tasks);
ThreadPoolToken::WaitResult ThreadPoolToken::wait_for(const MonoDelta& delta) {
    int64_t num_dropped_tasks = 0;
    {
        std::unique_lock l(_pool->_lock);
        _pool->check_not_pool_thread_unlocked();
        if (!_not_running_cond.wait_for(l, std::chrono::nanoseconds(delta.ToNanoseconds()),
                                        [&]() { return !is_active(); })) {
            return WaitResult{false
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
void ThreadPoolToken::wait() {
    std::unique_lock l(_pool->_lock);
    _pool->check_not_pool_thread_unlocked();
    _not_running_cond.wait(l, [&]() { return !is_active(); });
}

Status ThreadPoolToken::wait_and_check_dropped() {
    std::unique_lock l(_pool->_lock);
    _pool->check_not_pool_thread_unlocked();
    _not_running_cond.wait(l, [&]() { return !is_active(); });
    if (_num_dropped_tasks > 0) {
        return Status::Aborted(Substitute("$0 queued tasks were dropped by a thread pool shutdown without running",
                                          _num_dropped_tasks));
    return Status::OK();
bool ThreadPoolToken::wait_for(const MonoDelta& delta) {
    std::unique_lock l(_pool->_lock);
    _pool->check_not_pool_thread_unlocked();
    return _not_running_cond.wait_for(l, std::chrono::nanoseconds(delta.ToNanoseconds()),
                                      [&]() { return !is_active(); });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b0a2175f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T02:59:16.870Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796871556870",
    "title": "[BugFix] Make ThreadPoolToken::wait() report tasks dropped by a shutdown",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "32f2f09a1cf740285d964f2f5c17428f45b7959f9d7283bfb9066acbcde14620"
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
        "Harvested/verified timestamp recorded: 2026-12-10T02:59:16.870Z"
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
  "auth_token": "9bda5ddf357bf73bfbdfaa85af77a39187e088a0bc603737ac40a570709f746f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

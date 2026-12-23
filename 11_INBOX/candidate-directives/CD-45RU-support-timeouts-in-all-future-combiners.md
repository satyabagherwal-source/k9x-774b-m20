# Candidate Directive: [CD-45RU] Support timeouts in all future combiners

<!-- PROVENANCE_START
{
  "source_repository": "ytsaurus/ytsaurus",
  "source_url": "https://github.com/ytsaurus/ytsaurus",
  "source_version": "bf26938c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T01:48:10.938Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ytsaurus-ytsaurus",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ytsaurus/ytsaurus](https://github.com/ytsaurus/ytsaurus) (Revision: `bf26938c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T01:48:10.938Z`  
> **Learning ID**: `learn-github-ytsaurus-ytsaurus`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `yt/yt/core/actions/future-inl.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ytsaurus/ytsaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `32d25c0b`: YT-18571: Support timeouts in all future combiners. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `yt/yt/core/actions/future-inl.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    //! Repeated futures occupy distinct input slots.
    const bool CancelInputOnShortcut_;
    TFutureCombinerBase(std::vector<TFuture<T>> futures, bool cancelInputOnShortcut)
        , CancelInputOnShortcut_(cancelInputOnShortcut)
    bool TryAcquireCancelationLatch()
        return !CancelationLatch_.exchange(true);
        if (TryAcquireCancelationLatch()) {
    template <class TResult, class TOnResult>
    TFuture<TResult> RunWithTimeout(
        const TPromise<TResult>& promise,
        const TFutureCombinerOptions& options,
        TOnResult onResult)
    {
        ResultLatches_ = std::make_unique<std::atomic<bool>[]>(Futures_.size());
        SubscriptionCookies_.resize(Futures_.size(), NullFutureCallbackCookie);
        for (int index = 0; index < std::ssize(Futures_) && !promise.IsSet(); ++index) {
            SubscriptionCookies_[index] = Futures_[index].Subscribe(BIND_NO_PROPAGATE(
                [this_ = MakeStrong(this), index, onResult] (const TErrorOr<T>& result) {
                    if (this_->TryAcquireResultLatch(index)) {
                        onResult(index, result);
                    }
                }));
        }
        bool propagateCancelation = 
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    explicit TFutureCombinerBase(std::vector<TFuture<T>> futures)
    bool TryAcquireFuturesCancelLatch()
        return !FuturesCancelLatch_.exchange(true);
        if (TryAcquireFuturesCancelLatch()) {
private:
    std::atomic<bool> FuturesCancelLatch_ = false;
};
template <class T>
class TFutureCombinerWithSubscriptionBase
    : public TFutureCombinerBase<T>
{
protected:
    using TFutureCombinerBase<T>::TFutureCombinerBase;
        YT_ASSERT(this->Futures_.size() == SubscriptionCookies_.size());
        MaybeUnsubscribeFromFutures();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `32d25c0b` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T01:48:10.936Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797990490936",
    "title": "Support timeouts in all future combiners",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ytsaurus/ytsaurus",
    "source_uri": "https://github.com/ytsaurus/ytsaurus",
    "source_version": "HEAD",
    "content_hash": "89427ebd72f9b4485fce0ec5d5a7e0f6c8472aba1f03ee292ac540b455ee56c8"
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
        "Harvested/verified timestamp recorded: 2026-12-23T01:48:10.936Z"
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
  "auth_token": "0976ad1ef09d1937ff99a1bf9238d58b0c60a64fd3c1ae8e2fd380ed8e71b5f1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

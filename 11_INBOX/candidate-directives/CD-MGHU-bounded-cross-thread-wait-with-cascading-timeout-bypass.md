# Candidate Directive: [CD-MGHU] Bounded Cross-Thread Wait with Cascading Timeout Bypass

<!-- PROVENANCE_START
{
  "source_repository": "wcandillon/react-native-skia",
  "source_url": "https://github.com/Shopify/react-native-skia",
  "source_version": "8fae13fa",
  "license": "MIT",
  "timestamp": "2026-12-20T10:35:16.866Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wcandillon-react-native-skia",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wcandillon/react-native-skia](https://github.com/Shopify/react-native-skia) (Revision: `8fae13fa`).  
> **License**: MIT | **Timestamp**: `2026-12-20T10:35:16.866Z`  
> **Learning ID**: `learn-github-wcandillon-react-native-skia`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When a thread running critical platform lifecycle callbacks (such as UI threads or OS-mediated surface destruction hooks) must synchronize synchronously with a GPU/presentation worker thread, it **MUST NOT** use an unbounded `wait()`, and **MUST NOT** execute redundant waits once a timeout occurs. The caller **MUST** execute a bounded wait (`postAndWait(bound)`) that flags an atomic state variable (`_heldUp`) on timeout. Subsequent sync requests **MUST** bypass waiting immediately and queue asynchronously until the worker catches up and resets the flag.

**WHY**:
On platforms like Android, `surfaceDestroyed()` runs on the main thread and demands surface destruction. However, GPU pipeline compilation (e.g., Vulkan pipeline creation in Dawn/Graphite) can take hundreds of milliseconds. If multiple canvases unmount concurrently while the render thread is compiling shaders, executing individual 50ms waits for each canvas cascades into an aggregate delay exceeding 5000ms, triggering an Android ANR crash.

**WHEN TO APPLY**:
Any cross-thread synchronization pattern where an operating-system UI thread must block on an asynchronous graphics or I/O worker thread.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Pattern derived from packages/skia/cpp/rnsurface/RenderThread.h
#include <atomic>
#include <chrono>
#include <condition_variable>
#include <functional>
#include <memory>
#include <mutex>

class SafeRenderSync {
public:
  bool postAndWait(std::function<void()> task, std::chrono::nanoseconds bound) {
    if (isCurrent()) {
      post(std::move(task));
      return false; // Prevent self-deadlock
    }
    // Fast-path bypass: if already held up, drop synchronous wait immediately
    if (_heldUp.load(std::memory_order_acquire)) {
      post(std::move(task));
      return false;
    }

    struct WaitState {
      std::mutex mtx;
      std::condition_variable cv;
      bool done{false};
      std::atomic<bool> settled{false};
    };

    auto wait = std::make_shared<WaitState>();
    post([this, wait, task = std::move(task)]() {
      // If caller already timed out and settled, this task clears the held-up mark
      if (wait->settled.exchange(true, std::memory_order_acq_rel)) {
        _heldUp.store(false, std::memory_order_release);
      }
      task();
      {
        std::lock_guard<std::mutex> lock(wait->mtx);
        wait->done = true;
      }
      wait->cv.notify_all();
    });

    std::unique_lock<std::mutex> lock(wait->mtx);
    const bool ran = wait->cv.wait_for(lock, bound, [&]() { return wait->done; });
    if (ran) {
      return true;
    }

    // Mark held-up to shield following canvases from ANR
    _heldUp.store(true, std::memory_order_release);
    if (wait->settled.exchange(true, std::memory_order_acq_rel)) {
      // Race check: task completed during timeout handling
      _heldUp.store(false, std::memory_order_release);
    }
    return false;
  }

  void post(std::function<void()> task);
  bool isCurrent() const;

private:
  std::atomic<bool> _heldUp{false};
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// CRITICAL DEFECT: Unbounded or naive linear waiting on GPU thread
void onSurfaceDestroyedBad(std::function<void()> cleanupTask) {
  // ANTI-PATTERN: If GPU worker is locked compiling shaders, main thread
  // hangs forever -> OS kills app via Watchdog / ANR.
  std::mutex m;
  std::condition_variable cv;
  bool done = false;
  
  worker.post([&]() {
    cleanupTask();
    std::lock_guard<std::mutex> lock(m);
    done = true;
    cv.notify_one();
  });
  
  std::unique_lock<std::mutex> lock(m);
  cv.wait(lock, [&]() { return done; }); // FATAL DEADLOCK RISK
}
```

**VERIFICATION METHOD**:
Run unit tests simulating a slow worker (e.g., sleep 200ms) with multiple concurrent calls to `postAndWait(..., 50ms)`. Assert that the first invocation times out after 50ms, while subsequent calls return immediately (`false`), resulting in an aggregate blocking time strictly under 60ms across all callers.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:35:16.864Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797762916864",
    "title": "Bounded Cross-Thread Wait with Cascading Timeout Bypass",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wcandillon/react-native-skia",
    "source_uri": "https://github.com/Shopify/react-native-skia",
    "source_version": "HEAD",
    "content_hash": "71746673ae7de298148ae3bfc2575b46c8d831e2cb72589ff5052234d7060606"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:35:16.864Z"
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
  "auth_token": "707d0954b174df7d9a41201762e8b117d6c3245746e28ec37b7e5c88605ca4c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

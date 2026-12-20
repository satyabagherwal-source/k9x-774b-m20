# Candidate Directive: [CD-NAL4] Bounded Cross-Thread Wait with Cascading Timeout Bypass

<!-- PROVENANCE_START
{
  "source_repository": "shopify-react-native-skia-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T10:35:55.644Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shopify-react-native-skia-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shopify-react-native-skia-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T10:35:55.644Z`  
> **Learning ID**: `LEARN-EVO-shopify-react-native-skia-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:35:55.860Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797762955859",
    "title": "Bounded Cross-Thread Wait with Cascading Timeout Bypass",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "shopify-react-native-skia-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "05923f01124f3b4acd57cc01e52fd332ac7e30f1142324b6519a59efd6d847cd"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-20T10:35:55.860Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "884514e721008a84d84ddd66b9d55d55a2b23d068a8a84a5d694fbb8ebb3f9a7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

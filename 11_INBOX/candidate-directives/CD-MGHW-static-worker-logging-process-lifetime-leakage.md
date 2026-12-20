# Candidate Directive: [CD-MGHW] Static Worker / Logging Process-Lifetime Leakage

<!-- PROVENANCE_START
{
  "source_repository": "wcandillon/react-native-skia",
  "source_url": "https://github.com/Shopify/react-native-skia",
  "source_version": "8fae13fa",
  "license": "MIT",
  "timestamp": "2026-12-20T10:35:16.868Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-wcandillon-react-native-skia",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wcandillon/react-native-skia](https://github.com/Shopify/react-native-skia) (Revision: `8fae13fa`).  
> **License**: MIT | **Timestamp**: `2026-12-20T10:35:16.868Z`  
> **Learning ID**: `learn-github-wcandillon-react-native-skia`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Background worker loops and native logging aggregators that run continuously for the entire application lifecycle **MUST** be allocated on the heap via `new` and explicitly detached or leaked. They **MUST NOT** rely on C++ standard static destruction (`static RNSkWorker instance;`).

**WHY**:
During application termination on POSIX/Android/Darwin, the runtime executes static destructors in arbitrary order. If a static background worker tries to join its thread in its destructor, but other interdependent subsystems (allocators, condition variables, logging primitives) have already been torn down, the process deadlocks on exit or crashes with a segmentation violation (`SEGV_MAPERR`).

**WHEN TO APPLY**:
C++ singleton background worker threads, thread pools, and crash/warning ring buffers across shared dynamic libraries (`.so` / `.dylib`).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Pattern derived from packages/skia/cpp/rnskia/RNSkWorker.h and RNDawnUtils.h
class RNSkWorker {
public:
  static RNSkWorker &getInstance() {
    // Intentionally leaked: process termination reclaims memory cleanly,
    // avoiding static destructor join hangs on app exit.
    static auto *instance = new RNSkWorker();
    return *instance;
  }

  RNSkWorker(const RNSkWorker &) = delete;
  RNSkWorker &operator=(const RNSkWorker &) = delete;

private:
  RNSkWorker() {
    std::thread([this]() { run(); }).detach();
  }

  void run() {
    // Thread loop
  }
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Automatic static destruction joining background thread
class BadWorker {
public:
  static BadWorker &getInstance() {
    static BadWorker instance; // Invokes ~BadWorker() at exit
    return instance;
  }
  ~BadWorker() {
    _running = false;
    _cv.notify_all();
    if (_thread.joinable()) {
      _thread.join(); // FATAL: Deadlocks on OS shutdown if dependencies are dead
    }
  }
};
```

**VERIFICATION METHOD**:
Run address sanitizer / thread sanitizer regression tests with rapid `exit(0)` calls immediately after dispatching tasks to `RNSkWorker`. Confirm no aborts or deadlock timeouts during process shutdown.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T10:35:16.867Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797762916867",
    "title": "Static Worker / Logging Process-Lifetime Leakage",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "wcandillon/react-native-skia",
    "source_uri": "https://github.com/Shopify/react-native-skia",
    "source_version": "HEAD",
    "content_hash": "e1aa003d9120ca9652266170748d09507ab9daa15723635ee04b0044ae9c144c"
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
        "Harvested/verified timestamp recorded: 2026-12-20T10:35:16.867Z"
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
  "auth_token": "cde41aaad67b8702de87f9886ee1afaad94c7006837f1f7dacb78ac6a1af5097"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

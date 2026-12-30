# Candidate Directive: [CD-O12Y] Atomic Phase CAS with Worker Quiescence Guard (`Pausing` vs `Paused` Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao/MusicFree",
  "source_url": "https://github.com/maotoumao/MusicFree",
  "source_version": "c7ba2797",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T18:49:05.914Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maotoumao-musicfree",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao/MusicFree](https://github.com/maotoumao/MusicFree) (Revision: `c7ba2797`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T18:49:05.914Z`  
> **Learning ID**: `learn-github-maotoumao-musicfree`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any multithreaded task management state machine handling file I/O MUST differentiate between a "pausing requested" state and a "worker fully quiescent" state. State transitions MUST proceed through an atomic `Phase` state machine via Compare-And-Swap (CAS), and resume operations MUST be rejected until the active worker thread exits and confirms the `Paused` state.

**WHY**:
If a resume operation starts immediately after a user issues a pause command while the background HTTP/disk worker is still flushing bytes, two concurrent workers will write to the same `.part` file simultaneously. This causes `IOException: File locked`, byte corruption, invalid HTTP range offsets, and broken downloads.

**WHEN TO APPLY**:
Thread-pool file downloaders, background disk persistence workers, database replication pipelines, and audio recording state machines.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified in DownloadEngine.kt
private sealed interface Phase {
    object Active : Phase
    object Pausing : Phase // Worker cancellation requested, worker still unwinding
    object Paused : Phase  // Worker exited run loop; fully quiescent
    object Finalizing : Phase
    data class Done(val outcome: Outcome) : Phase
}

class DownloadTask(...) {
    val phase = AtomicReference<Phase>(Phase.Active)
    @Volatile var call: Call? = null

    fun requestPause(): Boolean {
        // Only Active can transition to Pausing
        if (phase.compareAndSet(Phase.Active, Phase.Pausing)) {
            call?.cancel() // Break network socket read
            return true
        }
        return false
    }

    fun workerExecutionLoop() {
        try {
            // Worker reading stream...
        } finally {
            // Invariant: Atomically transition Pausing -> Paused upon true worker exit
            if (phase.compareAndSet(Phase.Pausing, Phase.Paused)) {
                listener?.onPaused(taskId, attemptId)
            }
        }
    }

    fun resume(newAttemptId: Int, newUrl: String): Boolean {
        // Invariant: STRICTLY forbid resume unless the worker is verifiably Paused
        if (!phase.compareAndSet(Phase.Paused, Phase.Active)) {
            return false // Reject resume; worker is still Pausing or already Finalizing
        }
        this.attemptId = newAttemptId
        this.url = newUrl
        dispatchWorker()
        return true
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Single boolean pause flag with immediate resume capability
class NaiveDownloadTask {
    @Volatile var isPaused = false
    fun pause() {
        isPaused = true
        call?.cancel()
    }
    fun resume() {
        isPaused = false
        // CRITICAL BUG: Previous thread might still be inside OkHttp stream reader,
        // resulting in dual-write byte interleaving on partFile.
        threadPool.execute { doDownload() }
    }
}
```

**VERIFICATION METHOD**:
Implement a stress test invoking `task.pause()` immediately followed by `task.resume()` in alternating threads at 1ms intervals during an active 100MB download. Assert that no two execution threads ever hold open file descriptors or active network streams to the same target `.part` file at any given timestamp.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:49:05.914Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656545914",
    "title": "Atomic Phase CAS with Worker Quiescence Guard (`Pausing` vs `Paused` Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao/MusicFree",
    "source_uri": "https://github.com/maotoumao/MusicFree",
    "source_version": "HEAD",
    "content_hash": "9c774c5ca65bbd296219cbc32050b141c62032f93a2a69db2cbf775984efc38a"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:49:05.914Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "403dbe084acf38c8cffa0aa62acbd2d9dc9db5ce270c8f42660929f73277fc13"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

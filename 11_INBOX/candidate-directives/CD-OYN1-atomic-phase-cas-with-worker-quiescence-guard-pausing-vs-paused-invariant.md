# Candidate Directive: [CD-OYN1] Atomic Phase CAS with Worker Quiescence Guard (`Pausing` vs `Paused` Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao-musicfree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T18:49:49.207Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maotoumao-musicfree-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao-musicfree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T18:49:49.207Z`  
> **Learning ID**: `LEARN-EVO-maotoumao-musicfree-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:49:49.405Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656589405",
    "title": "Atomic Phase CAS with Worker Quiescence Guard (`Pausing` vs `Paused` Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao-musicfree-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8e9dba7753ad71ea821a7101b59d1e2e93a6f7399244aa9f3ec9509b8e9cb101"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:49:49.405Z"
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
  "auth_token": "c2380a4bc7bc71790fed92c719338f9223dd763a1b2aae2493eab28f1ead8cde"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

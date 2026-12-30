# Candidate Directive: [CD-O12X] Two-Phase Asynchronous Bridge Semaphore with Occurrence Tracking (`slotId` Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao/MusicFree",
  "source_url": "https://github.com/maotoumao/MusicFree",
  "source_version": "c7ba2797",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T18:49:05.913Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maotoumao-musicfree",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao/MusicFree](https://github.com/maotoumao/MusicFree) (Revision: `c7ba2797`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T18:49:05.913Z`  
> **Learning ID**: `learn-github-maotoumao-musicfree`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an asynchronous native subsystem relies on an external runtime (such as JavaScript, Lua, or WebAssembly) to resolve streaming media resources or mutate volatile state, every task boundary MUST be tagged with a strictly monotonic generation identifier (`slotId` / `occurrenceId`). The native engine MUST reject late-arriving responses whose generation token does not match the live slot, and it MUST NOT invalidate pending tasks on simple metadata updates when the persistent resource identity (`cacheKey`) remains unmodified.

**WHY**:
Network latency variations across asynchronous bridge boundaries create race conditions where a previous media track’s resolution callback finishes *after* the user has already skipped to the next track. Without monotonic generation tagging, the late resolution overrides the new item, loading the incorrect audio stream. Furthermore, blindly canceling pending resolutions upon metadata updates (such as updating artist tags or cover art) causes unnecessary network re-fetches and audio dropouts.

**WHEN TO APPLY**:
Cross-runtime asynchronous delegations (React Native TurboModules, Flutter Platform Channels, Tauri IPC, WebAssembly bridge calls) involving long-running network resolutions and rapid user state transitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified in AudioEngine.kt
@Volatile private var slots: List<SlotItem> = emptyList()
private val pending = ConcurrentHashMap<Int, PendingResolve>()
private val requestSeq = AtomicInteger(0)

fun resolveSourceAsync(slot: SlotItem): ResolvedSource? {
    val reqId = requestSeq.incrementAndGet()
    val latch = CountDownLatch(1)
    val pendingResolve = PendingResolve(slot.cacheKey)
    pending[reqId] = pendingResolve

    // Dispatch resolution to JS runtime across bridge
    listener?.onResolveSource(reqId, slot)

    try {
        val resolved = latch.await(15, TimeUnit.SECONDS)
        if (!resolved) throw ResolveException("Timeout waiting for source", slot)
    } finally {
        pending.remove(reqId)
    }

    // Invariant: Verify the slot still exists in the active slots by cacheKey
    val currentSlots = slots
    val isStillValid = currentSlots.any { it.cacheKey == slot.cacheKey && it.slotId == slot.slotId }
    if (!isStillValid) {
        throw CancelledResolveException("Slot became stale during resolution")
    }

    return pendingResolve.result ?: throw ResolveException("Empty resolution", slot)
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly accepting resolution by requestId or cacheKey alone
fun provideSource(requestId: Int, url: String) {
    val req = pending.remove(requestId)
    // BAD: Assumes whatever was resolving still belongs to the active audio pipeline
    player.setMediaItem(MediaItem.fromUri(url)) 
}
```

**VERIFICATION METHOD**:
Execute an automated concurrency test that fires `setAudio(SongA, slotId=1)` followed immediately (<10ms) by `setAudio(SongB, slotId=2)`. Simulate a slow response (500ms) for `SongA` and a fast response (50ms) for `SongB`. Assert that `SongA`'s resolution payload is dropped with `CancelledResolveException` and `SongB` plays without interruption.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:49:05.911Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656545911",
    "title": "Two-Phase Asynchronous Bridge Semaphore with Occurrence Tracking (`slotId` Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao/MusicFree",
    "source_uri": "https://github.com/maotoumao/MusicFree",
    "source_version": "HEAD",
    "content_hash": "3241dd9222032ac3dc62567b0d0c8691d2ee09ab3a7cd5a50c3f6cdec7388b3c"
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:49:05.911Z"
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
  "auth_token": "f86815126a7fa511cbb1c031e741edadf65558858c113c35e26fc57e733d71c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

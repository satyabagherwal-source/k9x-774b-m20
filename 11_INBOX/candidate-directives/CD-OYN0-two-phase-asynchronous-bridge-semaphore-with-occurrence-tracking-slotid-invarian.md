# Candidate Directive: [CD-OYN0] Two-Phase Asynchronous Bridge Semaphore with Occurrence Tracking (`slotId` Invariant)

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T18:49:49.401Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798656589400",
    "title": "Two-Phase Asynchronous Bridge Semaphore with Occurrence Tracking (`slotId` Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao-musicfree-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "726ce1b4c5776763138317e8f03d86aec290d5c56c97db473948b09bc0c8fe78"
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
        "Harvested/verified timestamp recorded: 2026-12-30T18:49:49.401Z"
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
  "auth_token": "383fd9b34ca84898236100461f4fbf77f1f409a8830b8fcef8f21782b6b98c9b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

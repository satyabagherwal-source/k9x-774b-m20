# Candidate Directive: [CD-Z03N] Hardware Attribute Mutation Validation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "komi-store/komi-store",
  "source_url": "https://github.com/komi-store/komi-store",
  "source_version": "efda5302",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T08:34:03.203Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-komi-store-komi-store",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store/komi-store](https://github.com/komi-store/komi-store) (Revision: `efda5302`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T08:34:03.203Z`  
> **Learning ID**: `learn-github-komi-store-komi-store`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Before applying any hardware-level display or system attribute (such as display refresh rate, preferred display mode, resolution, or orientation) via platform window managers, the application MUST query the active hardware capabilities, match the requested ID against the active enumerated set, and fall back to a system default constant. The application MUST NOT assign a cached or persisted hardware identifier directly to window attributes without validating that the ID exists in the current session's hardware profile.

**WHY**:
External displays, dynamic refresh rate panels (VRR/LTPO), docking stations, and OS updates frequently invalidate display mode IDs across boots or plug/unplug events. Supplying a stale or unregistered display mode ID directly to the platform Window Manager (e.g., `window.attributes.preferredDisplayModeId`) causes silent display mode drops, visual tearing, or native window server exceptions (`IllegalArgumentException` or `DeadObjectException`). Checking identity (`if (window.attributes.preferredDisplayModeId == target) return`) avoids triggering redundant platform window layout recalculations.

**WHEN TO APPLY**:
Apply in any cross-platform or mobile application interacting directly with display refresh rates, display modes, native window resolution buffers, or platform-level display manager APIs.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified from zed.rainxch.githubstore.utils.DisplayModePreference
internal const val SYSTEM_DEFAULT_DISPLAY_MODE_ID = 0

data class DisplayModeOption(val id: Int, val width: Int, val height: Int, val refreshRate: Float)

fun Activity.displayModes(): List<DisplayModeOption> = displayModeOptions(this)

internal fun Activity.applyDisplayModePreference(persistedModeId: Int) {
    // 1. Query live system modes; fallback to system default if persisted ID disappeared
    val availableModes = displayModes()
    val targetModeId = availableModes.firstOrNull { it.id == persistedModeId }?.id
        ?: SYSTEM_DEFAULT_DISPLAY_MODE_ID

    // 2. Prevent window attribute dirtying if already in desired state
    val currentAttrs = window.attributes
    if (currentAttrs.preferredDisplayModeId == targetModeId) return

    // 3. Atomically assign validated mode
    window.attributes = currentAttrs.apply {
        preferredDisplayModeId = targetModeId
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly assigning persisted display preference to window attributes
fun Activity.unsafeApplyDisplayMode(persistedModeId: Int) {
    // VIOLATION: If the user changes display, switches HDMI output, or reboots on a
    // different panel, persistedModeId becomes an invalid hardware enum ID.
    val attrs = window.attributes
    attrs.preferredDisplayModeId = persistedModeId
    window.attributes = attrs // Triggers platform WindowManager crash or ignores silently
}
```

**VERIFICATION METHOD**:
Run automated UI integration tests mocking `displayModes()`:
1. Provide a mocked `persistedModeId = 999` where `displayModes()` returns only `[id=1, id=2]`.
2. Assert that `window.attributes.preferredDisplayModeId` is asserted to equal `SYSTEM_DEFAULT_DISPLAY_MODE_ID`.
3. Provide `persistedModeId = 2`. Assert that `window.attributes.preferredDisplayModeId` is set to `2`.
4. Call `applyDisplayModePreference(2)` a second time; verify `window.attributes` setter is never invoked.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:34:03.201Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496443201",
    "title": "Hardware Attribute Mutation Validation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "komi-store/komi-store",
    "source_uri": "https://github.com/komi-store/komi-store",
    "source_version": "HEAD",
    "content_hash": "ce1a819158663aeaa456795b2f24e88f25a07246ef7019fa994bbeab92126838"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:34:03.201Z"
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
  "auth_token": "dd0507e0bf90c80e82e879be702ca4f4dcfae753340e5420fdd587c8fe912859"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

# Candidate Directive: [CD-0P3D] Hardware Attribute Mutation Validation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "komi-store-komi-store-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:35:22.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-komi-store-komi-store-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store-komi-store-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:35:22.043Z`  
> **Learning ID**: `LEARN-EVO-komi-store-komi-store-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:35:22.248Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496522248",
    "title": "Hardware Attribute Mutation Validation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "komi-store-komi-store-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "51ca7b79d303d5c3a0910767b52bad87d91b709dc2f439499eeff251e64a0f7a"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:35:22.248Z"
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
  "auth_token": "c992bc331845c2dc68fbae794481ce50c164e22e329c78bb573bdcd6c5d5b4bb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

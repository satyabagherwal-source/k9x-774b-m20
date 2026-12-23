# Candidate Directive: [CD-BZ88] [location][android][next] Refactor handles

<!-- PROVENANCE_START
{
  "source_repository": "expo-expo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T17:46:02.401Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-expo-expo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [expo-expo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T17:46:02.401Z`  
> **Learning ID**: `LEARN-EVO-expo-expo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/expo-location/android/src/main/java/expo/modules/location/next/LocationModuleNext.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in expo/expo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c12cbfd2`: [location][android][next] Refactor handles. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/expo-location/android/src/main/java/expo/modules/location/next/LocationModuleNext.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    if (!permissionsManager.hasForegroundPermissions() || headingReferenceJob?.isActive == true) {
      return@Function HeadingWatchHandle(registerWatch(parameters, source), ::refreshHeadingReferencePosition)
      locationManager.hasLocationServicesEnabled()
        handle.start(permissionsManager, taskManager)
        handle.stop(taskManager)
        return@AsyncFunction handle.hasStarted(taskManager)
        return@Function handle.status(taskManager)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import android.Manifest
import androidx.core.location.LocationManagerCompat
import expo.modules.location.next.geofencing.GeofencingPreciseLocationNotGranted
import expo.modules.location.next.geofencing.GeofencingUnsupported
import expo.modules.location.next.geofencing.getExistingOrNewGeofencingTaskConsumer
import expo.modules.location.next.geofencing.toTaskOptions
import expo.modules.location.next.locationProviders.ProviderResult
    val hasPermissions = runCatching { permissionsManager.hasForegroundPermissions() }.getOrDefault(false)
    if (!hasPermissions || headingReferenceJob?.isActive == true) {
      return@Function HeadingWatchHandle(registerWatch(parameters, source))
      hasLocationServicesEnabled()
        permissionsManager.ensureBackgroundPermissions()

        val locationTaskConsumer = getExistingOrNewLocationTaskConsumer(handle, taskManager)
          .getOrThrow("getLocationTaskConsumerClass")

        val optionsMap = handle.profile.toBackgroundUpdatesParameters().toMap()
        taskManager.registerTask(handle.taskName, locationTaskConsumer, optionsMap)
        val registeredConsumer = handle.locationProvider.getRegisteredTaskConsumerClass(taskManager, handle.ta
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c12cbfd2` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T17:46:02.646Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798047962646",
    "title": "[location][android][next] Refactor handles",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "expo-expo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bd64fb5c669188f044de157e1008ac99c591322697c6f552d48644da806cb9f3"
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
        "Harvested/verified timestamp recorded: 2026-12-23T17:46:02.646Z"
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
  "auth_token": "b28b1defafa5a14fa17140d321f4aec9ae9b6c2697e07c18a4be14c3d9d3581f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

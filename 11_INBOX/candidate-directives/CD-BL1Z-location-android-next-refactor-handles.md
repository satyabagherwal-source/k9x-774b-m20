# Candidate Directive: [CD-BL1Z] [location][android][next] Refactor handles

<!-- PROVENANCE_START
{
  "source_repository": "expo/expo",
  "source_url": "https://github.com/expo/expo",
  "source_version": "c12cbfd2",
  "license": "MIT",
  "timestamp": "2026-12-23T17:45:44.279Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-expo-expo",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [expo/expo](https://github.com/expo/expo) (Revision: `c12cbfd2`).  
> **License**: MIT | **Timestamp**: `2026-12-23T17:45:44.279Z`  
> **Learning ID**: `learn-github-expo-expo`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-23T17:45:44.277Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798047944277",
    "title": "[location][android][next] Refactor handles",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "expo/expo",
    "source_uri": "https://github.com/expo/expo",
    "source_version": "HEAD",
    "content_hash": "bd64fb5c669188f044de157e1008ac99c591322697c6f552d48644da806cb9f3"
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
        "Harvested/verified timestamp recorded: 2026-12-23T17:45:44.277Z"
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
  "auth_token": "7281a36380d38275de28dd4ef623015680d384d67b28f83033883c0821042349"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

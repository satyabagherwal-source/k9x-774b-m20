# Candidate Directive: [CD-UWDB] Dual-Path Lifecycle Synchronization for Background Native-to-JS Bridges

<!-- PROVENANCE_START
{
  "source_repository": "invertase-react-native-firebase-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T17:18:21.627Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-invertase-react-native-firebase-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase-react-native-firebase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T17:18:21.627Z`  
> **Learning ID**: `LEARN-EVO-invertase-react-native-firebase-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an OS runtime passes application launch metadata asynchronously via divergent lifecycle models (such as iOS `UIApplicationDelegate` vs. `UIWindowSceneDelegate`, or Android `Activity` vs. `Service` intents), the native bridge MUST NOT assume launch options exist during initial property construction. Instead, the bridge MUST implement an opt-in deferred lifecycle observer that dynamically mutates root view properties and flushes deferred events upon scene connection and foreground transition.

**WHY**:
In modern mobile operating systems (iOS 13+ with UIScene, Android 12+ Trampoline restrictions), OS push notifications waking an app do not pass remote notification payloads into the scene connection options (`scene(_:willConnectTo:options:)`). Relying solely on cold-start launch options causes the background JS engine to execute in a foreground visual state (or conversely, never detect that it was woken headlessly), causing full UI tree re-renders in background, memory spikes, and watchdog terminations (e.g., iOS 0x8badf00d crashes).

**WHEN TO APPLY**:
Apply to all React Native, Flutter, or native cross-platform bridges handling silent notifications, background geofencing, VoIP pushes, or multi-window UI states where the native host lifecycle can connect windows after process initialization.

**VERIFIED IMPLEMENTATION PATTERN**:
```objective-c
// Objective-C implementation handling both UIApplicationDelegate and UISceneDelegate
- (BOOL)isHeadlessForInitialPropsWithLaunchOptions:(NSDictionary *_Nullable)launchOptions {
  // Legacy / Non-Scene lifecycle path: launchOptions contains the notification key
  if (launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]) {
    return [RNFBMessagingHelper isApplicationInBackground];
  }

  // UIScene lifecycle path: Scene apps receive no launch options at willConnectToSession.
  // Validate opt-in configuration, background state, and active lifecycle history.
  if (![self isSceneHeadlessDetectionActive] || hasBeenActive ||
      ![RNFBMessagingHelper isApplicationInBackground]) {
    return NO;
  }

  // Mark headless and observe UIWindowScene transitions to reset the property
  isHeadless = YES;
  return YES;
}

- (void)scene_onWillEnterForeground:(NSNotification *)notification {
  if (![self isSceneHeadlessDetectionActive] ||
      ![notification.object isKindOfClass:[UIWindowScene class]]) {
    return;
  }
  isHeadless = NO;
  // Traverse and update only the windows owned by this specific UIWindowScene
  UIWindowScene *scene = (UIWindowScene *)notification.object;
  [self syncRootViewHeadlessPropertyInWindows:scene.windows];
}

- (void)syncRootViewHeadlessPropertyInWindows:(NSArray<UIWindow *> *)windows {
  for (UIWindow *window in windows) {
    UIViewController *rootVC = window.rootViewController;
    [self updateRootViewPropertiesInController:rootVC isHeadless:isHeadless];
  }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T17:18:21.787Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796577501787",
    "title": "Dual-Path Lifecycle Synchronization for Background Native-to-JS Bridges",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "invertase-react-native-firebase-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2cf9459b0803636facfcd9327919f0910ae550a8d27d7f6f75ed06706c8424ac"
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
        "Harvested/verified timestamp recorded: 2026-12-06T17:18:21.788Z"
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
  "auth_token": "db1b3d99c4aa48a28d6751ff61876a1fcffd2ae194741f33db08158ad6c63da5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

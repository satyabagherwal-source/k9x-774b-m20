# Candidate Directive: [CD-T87S] Dual-Path Lifecycle Synchronization for Background Native-to-JS Bridges

<!-- PROVENANCE_START
{
  "source_repository": "invertase/react-native-firebase",
  "source_url": "https://github.com/invertase/react-native-firebase",
  "source_version": "a7d90e4d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T17:17:03.832Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-invertase-react-native-firebase",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase/react-native-firebase](https://github.com/invertase/react-native-firebase) (Revision: `a7d90e4d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T17:17:03.832Z`  
> **Learning ID**: `learn-github-invertase-react-native-firebase`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```objective-c
// ANTI-PATTERN: Direct inspection of launchOptions alone without Scene lifecycle fallback
+ (NSDictionary *)addCustomPropsToUserProps:(NSDictionary *_Nullable)userProps
                          withLaunchOptions:(NSDictionary *_Nullable)launchOptions {
  NSMutableDictionary *appProperties = [userProps mutableCopy] ?: [NSMutableDictionary dictionary];
  // BUG: If the app uses SceneDelegate, launchOptions is nil on background notification wakeups!
  // isHeadless remains FALSE, causing the entire UI to mount, reflow, and leak memory in background.
  if (launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]) {
    appProperties[@"isHeadless"] = @YES;
  } else {
    appProperties[@"isHeadless"] = @NO;
  }
  return appProperties;
}
```

**VERIFICATION METHOD**:
Verify with an XCTest integration test using a stubbed `UIWindowScene` and `NSNotificationCenter`:
1. Initialize `RNFBMessagingNSNotificationCenter` with scene detection enabled.
2. Assert `isHeadlessForInitialPropsWithLaunchOptions:nil` evaluates to `YES` when application state is `UIApplicationStateBackground` and `hasBeenActive == NO`.
3. Post `UISceneWillEnterForegroundNotification` with target scene.
4. Assert root view properties update `isHeadless` to `NO` within the affected window hierarchy.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T17:17:03.825Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796577423825",
    "title": "Dual-Path Lifecycle Synchronization for Background Native-to-JS Bridges",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "invertase/react-native-firebase",
    "source_uri": "https://github.com/invertase/react-native-firebase",
    "source_version": "HEAD",
    "content_hash": "6a79cdd20d829a66ddd3c3d698e42908639e266d1b83acfdcd50adb3e91206be"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T17:17:03.825Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "61a412b5cf8192af5f1439e7e29e73ef9de6aaca216855602dcaa46f883bae57"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.

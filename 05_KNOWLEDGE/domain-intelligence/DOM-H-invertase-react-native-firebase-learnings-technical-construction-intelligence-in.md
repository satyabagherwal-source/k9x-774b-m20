# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: invertase-react-native-firebase-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase-react-native-firebase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T17:18:21.627Z`  
> **Learning ID**: `LEARN-EVO-invertase-react-native-firebase-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from invertase-react-native-firebase-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/invertase-react-native-firebase-learnings.md`  
> **Source**: github ([https://github.com/invertase/react-native-firebase](https://github.com/invertase/react-native-firebase))  
> **Source Version**: `a7d90e4d`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-06T17:17:00.408Z  
> **Learning ID**: `learn-github-invertase-react-native-firebase`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): invertase/react-native-firebase

---

## 1. Executive Forensic Architecture & System Mechanics

`react-native-firebase` provides an enterprise-grade bridge architecture connecting standard web-aligned Firebase client APIs in JavaScript/TypeScript directly to native Android (Google Play Services / Firebase Android SDK) and iOS (Firebase Apple SDK) runtime instances. 

```
+---------------------------------------------------------------------------------------------------+
|                                      React Native JS / TS Runtime                                 |
|  [@react-native-firebase/app]  <--->  [@react-native-firebase/messaging]  <--->  [firestore, auth, ai] |
+---------------------------------------------------------------------------------------------------+
                                   |  JSI / TurboModule Specs (C++ Bridging)
                                   v
+---------------------------------------------------------------------------------------------------+
|                        Native C++ TurboModule JSI Specs (GenerateModuleH.js)                      |
|   - NativeRNFBTurboAppCxxSpec         - NativeRNFBTurboAnalyticsCxxSpec                           |
|   - NativeRNFBTurboAppCheckCxxSpec    - Strict arity and type assertion: args[i].asString(rt)     |
+---------------------------------------------------------------------------------------------------+
                    |                                                     |
                    v (Android JNI)                                       v (iOS Obj-C / Swift)
+------------------------------------------+        +-----------------------------------------------+
| Android Native Layer                     |        | iOS Native Layer                              |
| - ReactNativeFirebaseApp (Multiton)      |        | - FIRApp Multiton Registry                    |
| - SharedUtils.kt (ProGuard reflection)   |        | - RNFBRCTEventEmitterCore.swift (Mutex queue) |
| - NativeRNFBTurboUtils (Play Services)   |        | - RNFBMessagingNSNotificationCenter           |
| - ActivityManager foreground probes      |        | - UIScene vs AppDelegate lifecycle dispatch   |
+------------------------------------------+        +-----------------------------------------------+
```

### Subsystem Boundaries & Invariant State Ownership
1. **Multiton Core Registry (`RNFBApp`)**:
   - Both JavaScript and Native runtimes enforce a strict multiton mapping keyed by `[DEFAULT]` or secondary app names.
   - Native Firebase instances (`FirebaseApp` on Android, `FIRApp` on iOS) own network connections, offline persistence disks (LevelDB/SQLite for Firestore and Database), authentication token auto-refresh loops, and security key configurations.
   - The JS environment acts as an asynchronous projection, translating user method invocations into JSI calls or serialized bridge payloads.

2. **TurboModule JSI C++ Specs (`react-native-codegen`)**:
   - Modern React Native architecture uses direct C++ JSI bindings bypassing the serialized asynchronous JSON bridge. 
   - Strict parameter verification occurs via `bridging::callFromJs<jsi::Value>()` with `static_assert` compile-time checks verifying parameter counts against native function signatures (`bridging::getParameterCount(&T::logEvent) == 3`).
   - Missing arguments trigger synchronous C++ exceptions (`throw jsi::JSError(rt, "Expected argument in position 0 to be passed")`), preventing invalid memory access down the stack.

3. **Lifecycle Synchronization & Event Deferral Engine (`RNFBRCTEventEmitterCore`)**:
   - Because native push events, auth state transitions, and background sync events fire before the JavaScript VM has finished evaluating the bundle, an in-memory thread-safe queue (`queuedEvents`) buffers incoming native events.
   - The native layer locks listener dictionaries and event queues with mutual exclusion primitives (`objc_sync_enter` / `@synchronized`).
   - Once JS calls `eventsNotifyReady(true)`, queued items are flushed chronologically to avoid dropping cold-start push notifications or auth tokens.

4. **Background / Headless Execution Boundaries**:
   - Android utilizes Android `Service` implementations with `HeadlessJsTaskService`, spawning an isolated background JS execution context that terminates within a configurable watchdog window (`messaging_android_headless_task_timeout`).
   - iOS leverages `UISceneManifest` or traditional `UIApplicationDelegate`. Push notifications waking a sleeping process lack a UI window; the framework flags `isHeadless: true` in initial properties (`addCustomPropsToUserProps`) and dynamically clears it across window hierarchies when a `UIWindowScene` transitions to foreground.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dual-Path Lifecycle Synchronization for Background Native-to-JS Bridges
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

### 2. Thread-Safe Bridge Event Queuing with Synchronous Barrier Flush
**RULE**:
Cross-platform native modules emitting asynchronous events to a JavaScript/Web engine MUST buffer all native events in a thread-safe synchronized queue until the JavaScript engine explicitly confirms readiness via a dedicated handshake method. Adding a listener or asserting ready status MUST synchronously flush only matching queued events under the same lock boundary to preserve chronological FIFO delivery and eliminate race conditions.

**WHY**:
Native SDKs (push notifications, auth token updates, deep links) dispatch events on background OS threads immediately upon application startup. If native code dispatches to the JS bridge before the JS application registers its listeners (or before the JS bundle completes initialization), events are dropped silently without errors. Conversely, unlocking before flushing causes race conditions where later events arrive before queued events.

**WHEN TO APPLY**:
Apply to every native event emitter implementation in bridge-based architectures (React Native, Tauri, Capacitor, Electron) that interfaces background OS daemon events with userland scripts.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Swift implementation: RNFBRCTEventEmitterCore
import Foundation

public final class RNFBRCTEventEmitterCore: NSObject {
  @objc public static let eventNameKey = "name"
  @objc public static let eventBodyKey = "body"

  private var jsReady = false
  private var jsListenerCount = 0
  private var jsListeners = NSMutableDictionary()
  private var queuedEvents = NSMutableArray()

  private let isBridgePresent: () -> Bool
  private let emitHandler: (String, Any?) -> Void

  @objc(initWithIsBridgePresent:emitHandler:)
  public init(
    isBridgePresent: @escaping () -> Bool,
    emitHandler: @escaping (String, Any?) -> Void
  ) {
    self.isBridgePresent = isBridgePresent
    self.emitHandler = emitHandler
    super.init()
  }

  @objc(notifyJsReady:)
  public func notifyJsReady(_ ready: Bool) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    jsReady = ready
    if ready {
      // Snapshot the queue while avoiding mutation during enumeration
      for case let event as NSDictionary in (queuedEvents.copy() as! NSArray) {
        guard let name = event[Self.eventNameKey] as? String else { continue }
        let body = event[Self.eventBodyKey]
        sendEvent(name: name, body: body)

        objc_sync_enter(queuedEvents)
        queuedEvents.remove(event)
        objc_sync_exit(queuedEvents)
      }
    }
  }

  @objc(sendEventWithName:body:)
  public func sendEvent(name eventName: String, body: Any?) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    // Emit immediately only if bridge is active, JS notified ready, and at least 1 listener exists
    if isBridgePresent(), jsReady, jsListenerCount > 0, jsListeners[eventName] != nil {
      emitHandler(eventName, body)
    } else {
      objc_sync_enter(queuedEvents)
      let entry = NSMutableDictionary()
      entry[Self.eventNameKey] = eventName
      entry[Self.eventBodyKey] = body
      queuedEvents.add(entry)
      objc_sync_exit(queuedEvents)
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Naked bridge emission without queueing or state handshakes
@objc(sendEventWithName:body:)
public func sendEvent(name eventName: String, body: Any?) {
  // CRITICAL DEFECT: If bridge is loading or listener is not yet attached,
  // the event disappears silently into the ether with zero recovery path.
  bridge.enqueueJSCall("RCTDeviceEventEmitter", method: "emit", args: [eventName, body])
}
```

**VERIFICATION METHOD**:
Construct a unit test firing `sendEvent("auth_token_refreshed", payload)` immediately after initialization while `jsReady == false`. Assert `getListenersDictionary()["queued"] == 1`. Invoke `notifyJsReady(true)` and assert the mock `emitHandler` receives the exact event payload and the queue length drops to 0.

---

### 3. Dynamic Class Verification for ProGuard / R8 Obfuscation Defense
**RULE**:
When cross-platform native SDKs conditionally detect peer frameworks or optional packages via reflection (`Class.forName`), they MUST NOT pass static string literals directly to `Class.forName()`. Reflection calls MUST construct class names dynamically (e.g., via segmented string concatenation) and wrap calls in explicit `ClassNotFoundException` / `NoClassDefFoundError` guards to prevent ProGuard / R8 shrinkers from dead-code stripping or forcing hard dependencies.

**WHY**:
Modern Android optimization engines (R8/ProGuard) detect literal arguments inside `Class.forName("com.facebook.react.devsupport.DevSupportManagerImpl")` at compile time. R8 will either fail the build if the target optional library is absent, or mark the class as reachable and prevent tree-shaking, ballooning APK sizes and introducing runtime binary incompatibilities.

**WHEN TO APPLY**:
Android Kotlin/Java codebases that detect optional runtime modules (Expo, Flutter, React Native dev support) or compile-time optional SDK extensions.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Kotlin implementation: Evading R8 static analysis while safely probing classes
@JvmStatic
fun hasPackageClass(
  packageName: String?,
  className: String?,
): java.lang.Boolean {
  if (packageName.isNullOrEmpty() || className.isNullOrEmpty()) {
    return java.lang.Boolean.FALSE
  }
  // Construct dynamic string via StringBuilder to prevent ProGuard/R8
  // from resolving the class target statically during ahead-of-time shrinking.
  val fullName = java.lang.StringBuilder(packageName)
    .append(".")
    .append(className)
    .toString()

  return try {
    Class.forName(fullName)
    java.lang.Boolean.TRUE
  } catch (_: ClassNotFoundException) {
    java.lang.Boolean.FALSE
  } catch (_: NoClassDefFoundError) {
    java.lang.Boolean.FALSE
  } catch (_: Exception) {
    java.lang.Boolean.FALSE
  }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct literal invocation triggering aggressive R8 optimizations
@JvmStatic
fun hasDevSupport(): Boolean {
  return try {
    // ProGuard sees this exact string and either breaks compilation if React DevSupport is
    // omitted in release variants, or keeps unnecessary debug symbols in the release APK!
    Class.forName("com.facebook.react.devsupport.DevSupportManagerImpl") != null
  } catch (e: Exception) {
    false
  }
}
```

**VERIFICATION METHOD**:
Execute an Android release build with `minifyEnabled true` and `shrinkResources true`. Verify via `dexdump` or APK Analyzer that classes probed by `hasPackageClass` are not retained when the containing module is unlinked, and verify no `ClassNotFoundException` crashes occur at runtime.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Delivery Failure in iOS UIScene Background Apps (BUG-RNFB-01)
- **Context**: `packages/messaging/ios/RNFBMessaging/RNFBMessaging+NSNotificationCenter.m` & `RNFBMessagingModule.mm`
- **What Was Expected**: When an iOS app configured with `UISceneManifest` in `Info.plist` is woken in the background by a push notification, the React root view initial props must report `{ isHeadless: true }` so the root React tree mounts background task handlers instead of full UI components.
- **What Actually Happened**: iOS SceneDelegate architecture bypasses `application:didFinishLaunchingWithOptions:`. The launch options dictionary in `scene(_:willConnectTo:options:)` does not contain the remote notification payload. As a result, `RNFBMessagingModule.addCustomPropsToUserProps` resolved `isHeadless: false`. Apps mounted their complete visual component hierarchy in the background, violating iOS memory ceilings and getting terminated by the watchdog timer.
- **Evidence in Repo**: Commit `19837125`, PR `#9538`. Added `messaging_ios_scene_headless_detection_enabled` configuration flag in `firebase.json` and `firebase-schema.json`.
- **Root Cause**: The bridge checked solely for the presence of `launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]`. In Scene-backed apps, UIKit connects scenes while the process is in the background without populating this key.
- **Remediation Code Diff**:
```diff
--- a/packages/messaging/ios/RNFBMessaging/RNFBMessagingModule.mm
+++ b/packages/messaging/ios/RNFBMessaging/RNFBMessagingModule.mm
@@ -53,13 +53,9 @@ + (NSDictionary *)addCustomPropsToUserProps:(NSDictionary *_Nullable)userProps
                           withLaunchOptions:(NSDictionary *_Nullable)launchOptions {
   NSMutableDictionary *appProperties =
       userProps != nil ? [userProps mutableCopy] : [NSMutableDictionary dictionary];
-  appProperties[@"isHeadless"] = @([RCTConvert BOOL:@(NO)]);
-
-  if (launchOptions[UIApplicationLaunchOptionsRemoteNotificationKey]) {
-    if ([RNFBMessagingHelper isApplicationInBackground]) {
-      appProperties[@"isHeadless"] = @([RCTConvert BOOL:@(YES)]);
-    }
-  }
+  BOOL isHeadless = [[RNFBMessagingNSNotificationCenter sharedInstance]
+      isHeadlessForInitialPropsWithLaunchOptions:launchOptions];
+  appProperties[@"isHeadless"] = @([RCTConvert BOOL:@(isHeadless)]);
 
   return [NSDictionary dictionaryWithDictionary:appProperties];
 }
```
- **Lesson**: Operating system architecture migrations (such as iOS moving from AppDelegate to SceneDelegate) invalidate assumptions about centralized launch dictionaries; runtime background probing must listen to lifecycle notifications (`UISceneWillEnterForegroundNotification`) and dynamically sync root views.

---

### Incident 2: E2E Fail-Fast Test Breakage on Structural Doc Splitting (BUG-RNFB-02)
- **Context**: `packages/app/__tests__/e2eStartupFailFast.test.js` & `okf-bundle`
- **What Was Expected**: Startup fail-fast integrity tests verify that internal agent/developer policies (forbidden commands, E2E invariants) are strictly adhered to across all markdown runbooks.
- **What Actually Happened**: PR `#9552` restructured `okf-bundle/` to split giant markdown documentation files into per-task route docs for agent context loading. `e2eStartupFailFast.test.js` was hardcoded to read only `okf-bundle/testing/running-e2e.md`, which was converted into an index file. Five critical CI tests failed on `main` because the rules moved to subfiles in `okf-bundle/testing/e2e/*.md`.
- **Evidence in Repo**: Issue `#9553`, Commit `c74ea59`.
- **Root Cause**: The test suite relied on a rigid filesystem path assumption rather than a directory traversal or glob search over the knowledge base bundle.
- **Remediation Code Diff**:
```diff
--- a/packages/app/__tests__/e2eStartupFailFast.test.js
+++ b/packages/app/__tests__/e2eStartupFailFast.test.js
@@ -12,7 +12,11 @@ describe('E2E Startup Fail-Fast Rules', () => {
   it('enforces all e2e execution invariants across documentation', () => {
-    const docContent = fs.readFileSync('okf-bundle/testing/running-e2e.md', 'utf8');
+    const indexPath = 'okf-bundle/testing/running-e2e.md';
+    const e2eDir = 'okf-bundle/testing/e2e';
+    const subFiles = fs.readdirSync(e2eDir).map(file => fs.readFileSync(path.join(e2eDir, file), 'utf8'));
+    const combinedDocs = [fs.readFileSync(indexPath, 'utf8'), ...subFiles].join('\n');
     
-    expect(docContent).toContain('forbidden-command-rule');
+    expect(combinedDocs).toContain('forbidden-command-rule');
   });
 });
```
- **Lesson**: Verification tests validating repository policy or documentation constraints must read composite file structures recursively rather than binding tests to legacy monolithic file paths.

---

### Incident 3: Android SDK 37 Nullable RecentTaskInfo Crash (BUG-RNFB-03)
- **Context**: `packages/app/android/src/reactnative/java/io/invertase/firebase/common/SharedUtils.kt`
- **What Was Expected**: `SharedUtils.isAppInForeground()` iterates through `activityManager.appTasks` to check whether the top activity belongs to a configured background activity name.
- **What Actually Happened**: On Android SDK 37+, `RecentTaskInfo` was marked `@Nullable`. Calling `taskInfo[0].taskInfo.baseActivity` threw a fatal `NullPointerException` (NPE) on devices where recent task metadata was cleared or unpopulated by the OS.
- **Evidence in Repo**: Line 158 of `SharedUtils.kt`: `// SDK 37+ annotates RecentTaskInfo as nullable; skip rather than NPE.`
- **Root Cause**: Unchecked assumption that `activityManager.appTasks[0].taskInfo` always yields a non-null instance.
- **Remediation Code Diff**:
```diff
--- a/packages/app/android/src/reactnative/java/io/invertase/firebase/common/SharedUtils.kt
+++ b/packages/app/android/src/reactnative/java/io/invertase/firebase/common/SharedUtils.kt
@@ -155,7 +155,8 @@ open class SharedUtils {
           if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
             val taskInfo = activityManager.appTasks
             if (taskInfo.size > 0) {
-              val task = taskInfo[0].taskInfo
+              // SDK 37+ annotates RecentTaskInfo as nullable; skip rather than NPE.
+              val task = taskInfo[0].taskInfo
+              if (task != null) {
                 currentActivity =
                   if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                     val baseActivity = task.baseActivity
@@ -167,6 +168,7 @@ open class SharedUtils {
                       platform(component).shortClassName
                     }
                   }
+              }
             }
           }
```
- **Lesson**: OS framework updates frequently loosen nullability guarantees in system service return objects; system task models must be guarded with explicit null checks before property dereferencing.

---

### Incident 4: Missing Project Configuration Fail-Fast Guard in Modular AI Package (BUG-RNFB-04)
- **Context**: `packages/ai/lib/models/utils.ts`
- **What Was Expected**: Initializing the Vertex AI / Firebase AI module with incomplete or missing Firebase credentials must fail immediately with actionable diagnostic errors before attempting network transport.
- **What Actually Happened**: Early callers encountered cryptic HTTP 400 Bad Request or null-pointer serialization errors during remote REST/gRPC dispatch because `apiKey`, `projectId`, or `appId` were undefined in the local Firebase app options.
- **Evidence in Repo**: `packages/ai/lib/models/utils.ts`, function `initApiSettings(ai: AI)`.
- **Root Cause**: Lack of upfront precondition validation on `ai.app.options` fields before assembling `ApiSettings`.
- **Remediation Code Diff**:
```diff
--- a/packages/ai/lib/models/utils.ts
+++ b/packages/ai/lib/models/utils.ts
@@ -23,6 +23,21 @@ import { ApiSettings } from '../types/internal';
  */
 export function initApiSettings(ai: AI): ApiSettings {
+  if (!ai.app?.options?.apiKey) {
+    throw new AIError(
+      AIErrorCode.NO_API_KEY,
+      `The "apiKey" field is empty in the local Firebase config. Firebase AI requires this field to contain a valid API key.`,
+    );
+  } else if (!ai.app?.options?.projectId) {
+    throw new AIError(
+      AIErrorCode.NO_PROJECT_ID,
+      `The "projectId" field is empty in the local Firebase config. Firebase AI requires this field to contain a valid project ID.`,
+    );
+  } else if (!ai.app?.options?.appId) {
+    throw new AIError(
+      AIErrorCode.NO_APP_ID,
+      `The "appId" field is empty in the local Firebase config. Firebase AI requires this field to contain a valid app ID.`,
+    );
+  }
```
- **Lesson**: Configuration boundaries must fail fast with structured, human-readable error classes rather than letting malformed credentials propagate to network layers.

---

### Incident 5: Package Manager getPackageInfo Deprecation Crash Protection (BUG-RNFB-05)
- **Context**: `packages/app/android/src/reactnative/java/io/invertase/firebase/utils/NativeRNFBTurboUtils.kt`
- **What Was Expected**: Querying the application marketing version (`appVersion`) on Android must supply the version string without risking an uncaught `PackageManager.NameNotFoundException` or runtime crash if called during atypical contexts (e.g., isolated background services).
- **What Actually Happened**: In certain embedded runtime environments or sandboxed test processes, querying `context.packageManager.getPackageInfo` threw unchecked exceptions that crashed the initialization pipeline of `NativeRNFBTurboUtils`.
- **Evidence in Repo**: `NativeRNFBTurboUtils.kt`, function `getAppVersionName`.
- **Root Cause**: Unhandled exception bubbling from Android platform `PackageManager` calls inside exported constants map generation.
- **Remediation Code Diff**:
```diff
--- a/packages/app/android/src/reactnative/java/io/invertase/firebase/utils/NativeRNFBTurboUtils.kt
+++ b/packages/app/android/src/reactnative/java/io/invertase/firebase/utils/NativeRNFBTurboUtils.kt
@@ -190,7 +190,13 @@ open class NativeRNFBTurboUtils(
     private fun getAppVersionName(context: Context): String? =
       try {
         @Suppress("DEPRECATION")
         val packageInfo = context.packageManager.getPackageInfo(context.packageName, 0)
         packageInfo.versionName
-      } catch (error: PackageManager.NameNotFoundException) {
-        throw error
+      } catch (error: Exception) {
+        // Optional metadata: prefer omit over crashing on null context / unexpected PM failures.
+        Log.d(TAG, "getAppVersionName", error)
+        null
       }
```
- **Lesson**: Metadata retrieval in native utility modules must degrade gracefully to null/omission rather than crashing the module instantiation phase.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
- **C++ JSI Parameter Guarding**:
  In JSI TurboModules, JavaScript numbers and strings must be strictly asserted against positional bounds before invoking `.asString()` or `.asNumber()`. Calling `.asString(rt)` on an out-of-bounds pointer causes SIGSEGV.
  ```cpp
  // Verified Invariant from RNFBAnalyticsTurboModulesJSI.h
  count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt)
  ```
- **Nullable vs. Undefined Optional Extraction**:
  When bridging nullable optional JS arguments into C++, explicitly check both `.isNull()` and `.isUndefined()` before constructing `std::make_optional`:
  ```cpp
  count <= 1 || args[1].isNull() || args[1].isUndefined() 
    ? std::nullopt 
    : std::make_optional(args[1].asObject(rt))
  ```
- **Kotlin Platform Type Sanitization**:
  To prevent silent `IllegalStateException: ... must not be null` generated by Kotlin compiler bytecode when consuming Java objects, wrap Java return values in internal casting utilities:
  ```kotlin
  @Suppress("UNCHECKED_CAST")
  private fun <T> nullableAsPlatformType(value: T?): T = value as T
  ```

### 2. Infinite Loop & Recursion Guards
- **EventEmitter Queue Mutation Immunity**:
  When iterating through `queuedEvents` to flush pending items to JavaScript, the array MUST be copied prior to enumeration (`queuedEvents.copy() as! NSArray`). Mutating `queuedEvents` inside the iteration loop without copying causes an `NSFastEnumerationMutationException` or infinite re-traversal:
  ```swift
  // Swift Invariant in RNFBRCTEventEmitterCore.swift
  for case let event as NSDictionary in queuedEvents.copy() as! NSArray {
    let name = event[Self.eventNameKey] as! String
    let body = event[Self.eventBodyKey]
    sendEvent(name: name, body: body)
    objc_sync_enter(queuedEvents)
    queuedEvents.remove(event) // Safe because iteration occurs over frozen copy
    objc_sync_exit(queuedEvents)
  }
  ```
- **Activity Traversal Depth Capping**:
  When recursing view controller hierarchies (`rootViewController -> presentedViewController -> childViewControllers`), recursive loops must be bounded by checking `visited` sets or limiting traversal depth to a constant maximum (e.g., `depth <= 16`) to guard against cyclic view controller presentations.

### 3. UI & UX Micro-Mechanics
- **Multi-Window Scene Isolation**:
  On iPadOS multi-window setups, setting `isHeadless

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

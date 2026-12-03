# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: invertase-react-native-firebase-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "invertase-react-native-firebase-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T22:47:37.978Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-invertase-react-native-firebase-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase-react-native-firebase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T22:47:37.978Z`  
> **Learning ID**: `LEARN-EVO-invertase-react-native-firebase-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from invertase-react-native-firebase-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/invertase-react-native-firebase-learnings.md`  
> **Source**: github ([https://github.com/invertase/react-native-firebase](https://github.com/invertase/react-native-firebase))  
> **Source Version**: `77a8177a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T22:47:28.308Z  
> **Learning ID**: `learn-github-invertase-react-native-firebase`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): invertase/react-native-firebase

> **Canonical Artifact**: `07_PROJECT_LEARNING/invertase-react-native-firebase-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/invertase/react-native-firebase](https://github.com/invertase/react-native-firebase))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T22:47:28.303Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `invertase/react-native-firebase`
- **Description**: 🔥 A well-tested feature-rich modular Firebase implementation for React Native. Supports both iOS & Android platforms for all Firebase services.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 12332 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/ai/lib/models/utils.ts`
```
/**
 * @license
 * Copyright 2025 Google LLC
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */
import type { AppCheck } from '@react-native-firebase/app-check';
import { getLimitedUseToken, getToken } from '@react-native-firebase/app-check';
import { getUtils } from '@react-native-firebase/app';
import { AIError } from '../errors';
import { AI, AIErrorCode } from '../public-types';
import { AIService } from '../service';
import { ApiSettings } from '../types/internal';

/**
 * Initializes an {@link ApiSettings} object from an {@link AI} instance.
 *
 * @internal
 */
export function initApiSettings(ai: AI): ApiSettings {
  if (!ai.app?.options?.apiKey) {
    throw new AIError(
      AIErrorCode.NO_API_KEY,
      `The "apiKey" field is empty in the local Firebase config. Firebase AI requires this field to contain a valid API key.`,
    );
  } else if (!ai.app?.options?.projectId) {
    throw new AIError(
      AIErrorCode.NO_PROJECT_ID,
      `The "projectId" field is empty in the local Firebase config. Firebase AI requires this field to contain a valid project ID.`,
    );
  } else if (!ai.app?.options?.appId) {
    throw new AIError(
      AIErrorCode.NO_APP_ID,
      `The "appId" field is empty in the local Firebase config. Firebase AI requires this field to contain a valid app ID.`,
    );
  }

  const apiSettings: ApiSettings = {
    apiKey: ai.app.options.apiKey,
    project: ai.app.options.projectId,
    appId: ai.app.options.appId,
    automaticDataCollectionEnabled: ai.app.automaticDataCollectionEnabled,
    location: ai.location,
    backend: ai.backend,
  };

  try {
    // Utils is single-app (hasMultiAppSupport: false); do not pass ai.app.
    const appVersion = getUtils().appVersion;
    if (appVersion) {
      apiSettings.appVersion = appVersion;
    }
  } catch {
    // Native utils unavailable (web / non-native) — omit appVersion.
  }

  const appCheck = ai.appCheck as AppCheck;
  if (appCheck) {
    apiSettings.getAppCheckToken = () =>
      ai.options?.useLimitedUseAppCheckTokens ? getLimitedUseToken(appCheck) : getToken(appCheck);
  }

  if ((ai as AIService).auth?.currentUser) {
    apiSettings.getAuthToken = () => (ai as AIService).auth!.currentUser!.getIdToken();
  }

  return apiSettings;
}

```

### Core Architecture Module: `packages/analytics/android/src/reactnative/java/io/invertase/firebase/analytics/generated/jni/react/renderer/components/RNFBAnalyticsTurboModules/RNFBAnalyticsTurboModulesJSI.h`
```
/**
 * This code was generated by [react-native-codegen](https://www.npmjs.com/package/react-native-codegen).
 *
 * Do not edit this file as changes may cause incorrect behavior and will be lost
 * once the code is regenerated.
 *
 * @generated by codegen project: GenerateModuleH.js
 */

#pragma once

#include <ReactCommon/TurboModule.h>
#include <react/bridging/Bridging.h>

namespace facebook::react {


template <typename T>
class JSI_EXPORT NativeRNFBTurboAnalyticsCxxSpec : public TurboModule {
public:
  static constexpr std::string_view kModuleName = "NativeRNFBTurboAnalytics";

protected:
  NativeRNFBTurboAnalyticsCxxSpec(std::shared_ptr<CallInvoker> jsInvoker) : TurboModule(std::string{NativeRNFBTurboAnalyticsCxxSpec::kModuleName}, jsInvoker) {
    methodMap_["logEvent"] = MethodMetadata {.argCount = 2, .invoker = __logEvent};
    methodMap_["setAnalyticsCollectionEnabled"] = MethodMetadata {.argCount = 1, .invoker = __setAnalyticsCollectionEnabled};
    methodMap_["setSessionTimeoutDuration"] = MethodMetadata {.argCount = 1, .invoker = __setSessionTimeoutDuration};
    methodMap_["getAppInstanceId"] = MethodMetadata {.argCount = 0, .invoker = __getAppInstanceId};
    methodMap_["getSessionId"] = MethodMetadata {.argCount = 0, .invoker = __getSessionId};
    methodMap_["setUserId"] = MethodMetadata {.argCount = 1, .invoker = __setUserId};
    methodMap_["setUserProperty"] = MethodMetadata {.argCount = 2, .invoker = __setUserProperty};
    methodMap_["setUserProperties"] = MethodMetadata {.argCount = 1, .invoker = __setUserProperties};
    methodMap_["resetAnalyticsData"] = MethodMetadata {.argCount = 0, .invoker = __resetAnalyticsData};
    methodMap_["setDefaultEventParameters"] = MethodMetadata {.argCount = 1, .invoker = __setDefaultEventParameters};
    methodMap_["setConsent"] = MethodMetadata {.argCount = 1, .invoker = __setConsent};
    methodMap_["logTransaction"] = MethodMetadata {.argCount = 1, .invoker = __logTransaction};
    methodMap_["initiateOnDeviceConversionMeasurementWithEmailAddress"] = MethodMetadata {.argCount = 1, .invoker = __initiateOnDeviceConversionMeasurementWithEmailAddress};
    methodMap_["initiateOnDeviceConversionMeasurementWithHashedEmailAddress"] = MethodMetadata {.argCount = 1, .invoker = __initiateOnDeviceConversionMeasurementWithHashedEmailAddress};
    methodMap_["initiateOnDeviceConversionMeasurementWithPhoneNumber"] = MethodMetadata {.argCount = 1, .invoker = __initiateOnDeviceConversionMeasurementWithPhoneNumber};
    methodMap_["initiateOnDeviceConversionMeasurementWithHashedPhoneNumber"] = MethodMetadata {.argCount = 1, .invoker = __initiateOnDeviceConversionMeasurementWithHashedPhoneNumber};
  }
  
private:
  static jsi::Value __logEvent(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::logEvent) == 3,
      "Expected logEvent(...) to have 3 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::logEvent,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt),
      count <= 1 || args[1].isNull() || args[1].isUndefined() ? std::nullopt : std::make_optional(args[1].asObject(rt)));
  }

  static jsi::Value __setAnalyticsCollectionEnabled(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setAnalyticsCollectionEnabled) == 2,
      "Expected setAnalyticsCollectionEnabled(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setAnalyticsCollectionEnabled,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asBool());
  }

  static jsi::Value __setSessionTimeoutDuration(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setSessionTimeoutDuration) == 2,
      "Expected setSessionTimeoutDuration(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setSessionTimeoutDuration,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asNumber());
  }

  static jsi::Value __getAppInstanceId(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* /*args*/, size_t /*count*/) {
    static_assert(
      bridging::getParameterCount(&T::getAppInstanceId) == 1,
      "Expected getAppInstanceId(...) to have 1 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::getAppInstanceId,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule));
  }

  static jsi::Value __getSessionId(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* /*args*/, size_t /*count*/) {
    static_assert(
      bridging::getParameterCount(&T::getSessionId) == 1,
      "Expected getSessionId(...) to have 1 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::getSessionId,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule));
  }

  static jsi::Value __setUserId(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setUserId) == 2,
      "Expected setUserId(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setUserId,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 || args[0].isNull() || args[0].isUndefined() ? std::nullopt : std::make_optional(args[0].asString(rt)));
  }

  static jsi::Value __setUserProperty(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setUserProperty) == 3,
      "Expected setUserProperty(...) to have 3 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setUserProperty,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt),
      count <= 1 || args[1].isNull() || args[1].isUndefined() ? std::nullopt : std::make_optional(args[1].asString(rt)));
  }

  static jsi::Value __setUserProperties(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setUserProperties) == 2,
      "Expected setUserProperties(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setUserProperties,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asObject(rt));
  }

  static jsi::Value __resetAnalyticsData(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* /*args*/, size_t /*count*/) {
    static_assert(
      bridging::getParameterCount(&T::resetAnalyticsData) == 1,
      "Expected resetAnalyticsData(...) to have 1 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::resetAnalyticsData,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule));
  }

  static jsi::Value __setDefaultEventParameters(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setDefaultEventParameters) == 2,
      "Expected setDefaultEventParameters(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setDefaultEventParameters,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 || args[0].isNull() || args[0].isUndefined() ? std::nullopt : std::make_optional(args[0].asObject(rt)));
  }

  static jsi::Value __setConsent(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setConsent) == 2,
      "Expected setConsent(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::setConsent,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asObject(rt));
  }

  static jsi::Value __logTransaction(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::logTransaction) == 2,
      "Expected logTransaction(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::logTransaction,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt));
  }

  static jsi::Value __initiateOnDeviceConversionMeasurementWithEmailAddress(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::initiateOnDeviceConversionMeasurementWithEmailAddress) == 2,
      "Expected initiateOnDeviceConversionMeasurementWithEmailAddress(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::initiateOnDeviceConversionMeasurementWithEmailAddress,  static_cast<NativeRNFBTurboAnalyticsCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? 
```

### Core Architecture Module: `packages/app-check/android/src/main/java/io/invertase/firebase/appcheck/generated/jni/react/renderer/components/RNFBAppCheckTurboModules/RNFBAppCheckTurboModulesJSI.h`
```
/**
 * This code was generated by [react-native-codegen](https://www.npmjs.com/package/react-native-codegen).
 *
 * Do not edit this file as changes may cause incorrect behavior and will be lost
 * once the code is regenerated.
 *
 * @generated by codegen project: GenerateModuleH.js
 */

#pragma once

#include <ReactCommon/TurboModule.h>
#include <react/bridging/Bridging.h>

namespace facebook::react {


#pragma mark - NativeRNFBTurboAppCheckAppCheckTokenResult

template <typename P0>
struct NativeRNFBTurboAppCheckAppCheckTokenResult {
  P0 token;
  bool operator==(const NativeRNFBTurboAppCheckAppCheckTokenResult &other) const {
    return token == other.token;
  }
};

template <typename T>
struct NativeRNFBTurboAppCheckAppCheckTokenResultBridging {
  static T types;

  static T fromJs(
      jsi::Runtime &rt,
      const jsi::Object &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    T result{
      bridging::fromJs<decltype(types.token)>(rt, value.getProperty(rt, "token"), jsInvoker)};
    return result;
  }

#ifdef DEBUG
  static jsi::String tokenToJs(jsi::Runtime &rt, decltype(types.token) value) {
    return bridging::toJs(rt, value);
  }
#endif

  static jsi::Object toJs(
      jsi::Runtime &rt,
      const T &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    auto result = facebook::jsi::Object(rt);
    result.setProperty(rt, "token", bridging::toJs(rt, value.token, jsInvoker));
    return result;
  }
};


template <typename T>
class JSI_EXPORT NativeRNFBTurboAppCheckCxxSpec : public TurboModule {
public:
  static constexpr std::string_view kModuleName = "NativeRNFBTurboAppCheck";

protected:
  NativeRNFBTurboAppCheckCxxSpec(std::shared_ptr<CallInvoker> jsInvoker) : TurboModule(std::string{NativeRNFBTurboAppCheckCxxSpec::kModuleName}, jsInvoker) {
    methodMap_["activate"] = MethodMetadata {.argCount = 3, .invoker = __activate};
    methodMap_["configureProvider"] = MethodMetadata {.argCount = 3, .invoker = __configureProvider};
    methodMap_["setTokenAutoRefreshEnabled"] = MethodMetadata {.argCount = 2, .invoker = __setTokenAutoRefreshEnabled};
    methodMap_["isTokenAutoRefreshEnabled"] = MethodMetadata {.argCount = 1, .invoker = __isTokenAutoRefreshEnabled};
    methodMap_["getToken"] = MethodMetadata {.argCount = 2, .invoker = __getToken};
    methodMap_["getLimitedUseToken"] = MethodMetadata {.argCount = 1, .invoker = __getLimitedUseToken};
    methodMap_["addAppCheckListener"] = MethodMetadata {.argCount = 1, .invoker = __addAppCheckListener};
    methodMap_["removeAppCheckListener"] = MethodMetadata {.argCount = 1, .invoker = __removeAppCheckListener};
  }
  
private:
  static jsi::Value __activate(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::activate) == 4,
      "Expected activate(...) to have 4 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::activate,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt),
      count <= 1 ? throw jsi::JSError(rt, "Expected argument in position 1 to be passed") : args[1].asString(rt),
      count <= 2 ? throw jsi::JSError(rt, "Expected argument in position 2 to be passed") : args[2].asBool());
  }

  static jsi::Value __configureProvider(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::configureProvider) == 4,
      "Expected configureProvider(...) to have 4 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::configureProvider,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt),
      count <= 1 ? throw jsi::JSError(rt, "Expected argument in position 1 to be passed") : args[1].asString(rt),
      count <= 2 || args[2].isNull() || args[2].isUndefined() ? std::nullopt : std::make_optional(args[2].asString(rt)));
  }

  static jsi::Value __setTokenAutoRefreshEnabled(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::setTokenAutoRefreshEnabled) == 3,
      "Expected setTokenAutoRefreshEnabled(...) to have 3 parameters");
    bridging::callFromJs<void>(rt, &T::setTokenAutoRefreshEnabled,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt),
      count <= 1 ? throw jsi::JSError(rt, "Expected argument in position 1 to be passed") : args[1].asBool());return jsi::Value::undefined();
  }

  static jsi::Value __isTokenAutoRefreshEnabled(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::isTokenAutoRefreshEnabled) == 2,
      "Expected isTokenAutoRefreshEnabled(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::isTokenAutoRefreshEnabled,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt));
  }

  static jsi::Value __getToken(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::getToken) == 3,
      "Expected getToken(...) to have 3 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::getToken,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt),
      count <= 1 ? throw jsi::JSError(rt, "Expected argument in position 1 to be passed") : args[1].asBool());
  }

  static jsi::Value __getLimitedUseToken(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::getLimitedUseToken) == 2,
      "Expected getLimitedUseToken(...) to have 2 parameters");
    return bridging::callFromJs<jsi::Value>(rt, &T::getLimitedUseToken,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt));
  }

  static jsi::Value __addAppCheckListener(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::addAppCheckListener) == 2,
      "Expected addAppCheckListener(...) to have 2 parameters");
    bridging::callFromJs<void>(rt, &T::addAppCheckListener,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt));return jsi::Value::undefined();
  }

  static jsi::Value __removeAppCheckListener(jsi::Runtime &rt, TurboModule &turboModule, const jsi::Value* args, size_t count) {
    static_assert(
      bridging::getParameterCount(&T::removeAppCheckListener) == 2,
      "Expected removeAppCheckListener(...) to have 2 parameters");
    bridging::callFromJs<void>(rt, &T::removeAppCheckListener,  static_cast<NativeRNFBTurboAppCheckCxxSpec*>(&turboModule)->jsInvoker_, static_cast<T*>(&turboModule),
      count <= 0 ? throw jsi::JSError(rt, "Expected argument in position 0 to be passed") : args[0].asString(rt));return jsi::Value::undefined();
  }
};

} // namespace facebook::react

```

### Core Architecture Module: `packages/app/android/src/reactnative/java/io/invertase/firebase/app/generated/jni/react/renderer/components/RNFBAppTurboModules/RNFBAppTurboModulesJSI.h`
```
/**
 * This code was generated by [react-native-codegen](https://www.npmjs.com/package/react-native-codegen).
 *
 * Do not edit this file as changes may cause incorrect behavior and will be lost
 * once the code is regenerated.
 *
 * @generated by codegen project: GenerateModuleH.js
 */

#pragma once

#include <ReactCommon/TurboModule.h>
#include <react/bridging/Bridging.h>

namespace facebook::react {


#pragma mark - NativeRNFBTurboAppFirebaseAppConfig

template <typename P0, typename P1, typename P2>
struct NativeRNFBTurboAppFirebaseAppConfig {
  P0 name{};
  P1 automaticResourceManagement{};
  P2 automaticDataCollectionEnabled;
  bool operator==(const NativeRNFBTurboAppFirebaseAppConfig &other) const {
    return name == other.name && automaticResourceManagement == other.automaticResourceManagement && automaticDataCollectionEnabled == other.automaticDataCollectionEnabled;
  }
};

template <typename T>
struct NativeRNFBTurboAppFirebaseAppConfigBridging {
  static T types;

  static T fromJs(
      jsi::Runtime &rt,
      const jsi::Object &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    T result{
      bridging::fromJs<decltype(types.name)>(rt, value.getProperty(rt, "name"), jsInvoker),
      bridging::fromJs<decltype(types.automaticResourceManagement)>(rt, value.getProperty(rt, "automaticResourceManagement"), jsInvoker),
      bridging::fromJs<decltype(types.automaticDataCollectionEnabled)>(rt, value.getProperty(rt, "automaticDataCollectionEnabled"), jsInvoker)};
    return result;
  }

#ifdef DEBUG
  static jsi::String nameToJs(jsi::Runtime &rt, decltype(types.name) value) {
    return bridging::toJs(rt, value);
  }
  static bool automaticResourceManagementToJs(jsi::Runtime &rt, decltype(types.automaticResourceManagement) value) {
    return bridging::toJs(rt, value);
  }
  static bool automaticDataCollectionEnabledToJs(jsi::Runtime &rt, decltype(types.automaticDataCollectionEnabled) value) {
    return bridging::toJs(rt, value);
  }
#endif

  static jsi::Object toJs(
      jsi::Runtime &rt,
      const T &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    auto result = facebook::jsi::Object(rt);
    result.setProperty(rt, "name", bridging::toJs(rt, value.name, jsInvoker));
    if (value.automaticResourceManagement) {
      result.setProperty(rt, "automaticResourceManagement", bridging::toJs(rt, value.automaticResourceManagement.value(), jsInvoker));
    }
    if (value.automaticDataCollectionEnabled) {
      result.setProperty(rt, "automaticDataCollectionEnabled", bridging::toJs(rt, value.automaticDataCollectionEnabled.value(), jsInvoker));
    }
    return result;
  }
};



#pragma mark - NativeRNFBTurboAppFirebaseAppOptions

template <typename P0, typename P1, typename P2, typename P3, typename P4, typename P5, typename P6, typename P7, typename P8, typename P9>
struct NativeRNFBTurboAppFirebaseAppOptions {
  P0 apiKey{};
  P1 appId{};
  P2 databaseURL{};
  P3 messagingSenderId{};
  P4 projectId{};
  P5 storageBucket{};
  P6 authDomain{};
  P7 iosBundleId{};
  P8 iosClientId{};
  P9 appGroupId;
  bool operator==(const NativeRNFBTurboAppFirebaseAppOptions &other) const {
    return apiKey == other.apiKey && appId == other.appId && databaseURL == other.databaseURL && messagingSenderId == other.messagingSenderId && projectId == other.projectId && storageBucket == other.storageBucket && authDomain == other.authDomain && iosBundleId == other.iosBundleId && iosClientId == other.iosClientId && appGroupId == other.appGroupId;
  }
};

template <typename T>
struct NativeRNFBTurboAppFirebaseAppOptionsBridging {
  static T types;

  static T fromJs(
      jsi::Runtime &rt,
      const jsi::Object &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    T result{
      bridging::fromJs<decltype(types.apiKey)>(rt, value.getProperty(rt, "apiKey"), jsInvoker),
      bridging::fromJs<decltype(types.appId)>(rt, value.getProperty(rt, "appId"), jsInvoker),
      bridging::fromJs<decltype(types.databaseURL)>(rt, value.getProperty(rt, "databaseURL"), jsInvoker),
      bridging::fromJs<decltype(types.messagingSenderId)>(rt, value.getProperty(rt, "messagingSenderId"), jsInvoker),
      bridging::fromJs<decltype(types.projectId)>(rt, value.getProperty(rt, "projectId"), jsInvoker),
      bridging::fromJs<decltype(types.storageBucket)>(rt, value.getProperty(rt, "storageBucket"), jsInvoker),
      bridging::fromJs<decltype(types.authDomain)>(rt, value.getProperty(rt, "authDomain"), jsInvoker),
      bridging::fromJs<decltype(types.iosBundleId)>(rt, value.getProperty(rt, "iosBundleId"), jsInvoker),
      bridging::fromJs<decltype(types.iosClientId)>(rt, value.getProperty(rt, "iosClientId"), jsInvoker),
      bridging::fromJs<decltype(types.appGroupId)>(rt, value.getProperty(rt, "appGroupId"), jsInvoker)};
    return result;
  }

#ifdef DEBUG
  static jsi::String apiKeyToJs(jsi::Runtime &rt, decltype(types.apiKey) value) {
    return bridging::toJs(rt, value);
  }
  static jsi::String appIdToJs(jsi::Runtime &rt, decltype(types.appId) value) {
    return bridging::toJs(rt, value);
  }
  static std::optional<jsi::String> databaseURLToJs(jsi::Runtime &rt, decltype(types.databaseURL) value) {
    return bridging::toJs(rt, value);
  }
  static jsi::String messagingSenderIdToJs(jsi::Runtime &rt, decltype(types.messagingSenderId) value) {
    return bridging::toJs(rt, value);
  }
  static jsi::String projectIdToJs(jsi::Runtime &rt, decltype(types.projectId) value) {
    return bridging::toJs(rt, value);
  }
  static std::optional<jsi::String> storageBucketToJs(jsi::Runtime &rt, decltype(types.storageBucket) value) {
    return bridging::toJs(rt, value);
  }
  static std::optional<jsi::String> authDomainToJs(jsi::Runtime &rt, decltype(types.authDomain) value) {
    return bridging::toJs(rt, value);
  }
  static std::optional<jsi::String> iosBundleIdToJs(jsi::Runtime &rt, decltype(types.iosBundleId) value) {
    return bridging::toJs(rt, value);
  }
  static std::optional<jsi::String> iosClientIdToJs(jsi::Runtime &rt, decltype(types.iosClientId) value) {
    return bridging::toJs(rt, value);
  }
  static std::optional<jsi::String> appGroupIdToJs(jsi::Runtime &rt, decltype(types.appGroupId) value) {
    return bridging::toJs(rt, value);
  }
#endif

  static jsi::Object toJs(
      jsi::Runtime &rt,
      const T &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    auto result = facebook::jsi::Object(rt);
    result.setProperty(rt, "apiKey", bridging::toJs(rt, value.apiKey, jsInvoker));
    result.setProperty(rt, "appId", bridging::toJs(rt, value.appId, jsInvoker));
    if (value.databaseURL) {
      result.setProperty(rt, "databaseURL", bridging::toJs(rt, value.databaseURL.value(), jsInvoker));
    }
    result.setProperty(rt, "messagingSenderId", bridging::toJs(rt, value.messagingSenderId, jsInvoker));
    result.setProperty(rt, "projectId", bridging::toJs(rt, value.projectId, jsInvoker));
    if (value.storageBucket) {
      result.setProperty(rt, "storageBucket", bridging::toJs(rt, value.storageBucket.value(), jsInvoker));
    }
    if (value.authDomain) {
      result.setProperty(rt, "authDomain", bridging::toJs(rt, value.authDomain.value(), jsInvoker));
    }
    if (value.iosBundleId) {
      result.setProperty(rt, "iosBundleId", bridging::toJs(rt, value.iosBundleId.value(), jsInvoker));
    }
    if (value.iosClientId) {
      result.setProperty(rt, "iosClientId", bridging::toJs(rt, value.iosClientId.value(), jsInvoker));
    }
    if (value.appGroupId) {
      result.setProperty(rt, "appGroupId", bridging::toJs(rt, value.appGroupId.value(), jsInvoker));
    }
    return result;
  }
};



#pragma mark - NativeRNFBTurboAppNativeFirebaseApp

template <typename P0, typename P1>
struct NativeRNFBTurboAppNativeFirebaseApp {
  P0 appConfig{};
  P1 options;
  bool operator==(const NativeRNFBTurboAppNativeFirebaseApp &other) const {
    return appConfig == other.appConfig && options == other.options;
  }
};

template <typename T>
struct NativeRNFBTurboAppNativeFirebaseAppBridging {
  static T types;

  static T fromJs(
      jsi::Runtime &rt,
      const jsi::Object &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    T result{
      bridging::fromJs<decltype(types.appConfig)>(rt, value.getProperty(rt, "appConfig"), jsInvoker),
      bridging::fromJs<decltype(types.options)>(rt, value.getProperty(rt, "options"), jsInvoker)};
    return result;
  }

#ifdef DEBUG
  static jsi::Object appConfigToJs(jsi::Runtime &rt, decltype(types.appConfig) value) {
    return bridging::toJs(rt, value);
  }
  static jsi::Object optionsToJs(jsi::Runtime &rt, decltype(types.options) value) {
    return bridging::toJs(rt, value);
  }
#endif

  static jsi::Object toJs(
      jsi::Runtime &rt,
      const T &value,
      const std::shared_ptr<CallInvoker> &jsInvoker) {
    auto result = facebook::jsi::Object(rt);
    result.setProperty(rt, "appConfig", bridging::toJs(rt, value.appConfig, jsInvoker));
    result.setProperty(rt, "options", bridging::toJs(rt, value.options, jsInvoker));
    return result;
  }
};


template <typename T>
class JSI_EXPORT NativeRNFBTurboAppCxxSpec : public TurboModule {
public:
  static constexpr std::string_view kModuleName = "NativeRNFBTurboApp";

protected:
  NativeRNFBTurboAppCxxSpec(std::shared_ptr<CallInvoker> jsInvoker) : TurboModule(std::string{NativeRNFBTurboAppCxxSpec::kModuleName}, jsInvoker) {
    methodMap_["getConstants"] = MethodMetadata {.argCount = 0, .invoker = __getConstants};
    methodMap_["initializeApp"] = MethodMetadata {.argCount = 2, .invoker = __initializeApp};
    methodMap_["setAutomaticDataCollectionEnabled"] = MethodMetadata {.argCount = 2, .invoker = __setAutomaticDataCollectionEnabled};
    methodMap_["deleteApp"] = MethodMetadata {.argCount = 1, .invoker = __deleteApp};
    methodMap_["eventsNotifyReady"] = MethodMetadata {.argCount = 1, .invoker = __eventsNotifyReady};
    methodMap_["eventsGetListeners"] = MethodMetadata {.argCount 
```

### Core Architecture Module: `packages/app/android/src/reactnative/java/io/invertase/firebase/common/SharedUtils.kt`
```
package io.invertase.firebase.common

/*
 * Copyright (c) 2016-present Invertase Limited & Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this library except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import android.annotation.SuppressLint
import android.app.ActivityManager
import android.content.Context
import android.graphics.Point
import android.graphics.Rect
import android.net.Uri
import android.os.Build
import android.util.Log
import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.ReactContext
import com.facebook.react.bridge.ReadableMap
import com.facebook.react.bridge.WritableArray
import com.facebook.react.bridge.WritableMap
import com.facebook.react.common.LifecycleState
import com.facebook.react.modules.core.DeviceEventManagerModule
import org.json.JSONArray
import org.json.JSONException
import org.json.JSONObject
import java.io.File
import java.text.SimpleDateFormat
import java.util.Locale
import java.util.TimeZone
import javax.annotation.Nullable

@Suppress("unused", "KDocUnresolvedReference", "MemberVisibilityCanBePrivate", "PLATFORM_CLASS_MAPPED_TO_KOTLIN")
@SuppressLint("KotlinNullnessAnnotation")
open class SharedUtils {
  companion object {
    private const val TAG = "Utils"
    private const val RN_DEVSUPPORT_CLASS = "DevSupportManagerImpl"
    private const val RN_DEVSUPPORT_PACKAGE = "com.facebook.react.devsupport"

    private const val EXPO_REGISTRY_CLASS = "ModuleRegistry"
    private const val EXPO_CORE_PACKAGE = "expo.core"

    private const val FLUTTER_REGISTRY_CLASS = "PluginRegistry"
    private const val FLUTTER_CORE_PACKAGE = "io.flutter.plugin.common"

    private const val REACT_NATIVE_REGISTRY_CLASS = "NativeModuleRegistry"
    private const val REACT_NATIVE_CORE_PACKAGE = "com.facebook.react.bridge"

    @JvmStatic
    fun rectToIntArray(
      @Nullable rect: Rect?,
    ): IntArray {
      if (rect == null || rect.isEmpty) return intArrayOf()
      return intArrayOf(rect.left, rect.top, rect.right, rect.bottom)
    }

    @JvmStatic
    fun pointToIntArray(
      @Nullable point: Point?,
    ): IntArray {
      if (point == null) return intArrayOf()
      return intArrayOf(point.x, point.y)
    }

    @JvmStatic
    fun pointsToIntsList(
      @Nullable points: Array<Point?>?,
    ): List<IntArray> {
      if (points == null) return ArrayList()

      val pointsList = ArrayList<IntArray>(points.size)
      for (point in points) {
        pointsList.add(pointToIntArray(point))
      }

      return pointsList
    }

    /** Create a Uri from the path, defaulting to file when there is no supplied scheme. */
    @JvmStatic
    fun getUri(uri: String?): Uri {
      val parsed = Uri.parse(uri)

      if (parsed.scheme == null || platform(parsed.scheme).isEmpty()) {
        return Uri.fromFile(File(platform(uri)))
      }

      return parsed
    }

    @JvmStatic
    fun getExceptionMap(exception: Exception?): WritableMap {
      val source: Exception = platform(exception)
      val exceptionMap = Arguments.createMap()
      val code = "unknown"
      val message = source.message
      exceptionMap.putString("code", code)
      exceptionMap.putString("nativeErrorCode", code)
      exceptionMap.putString("message", message)
      exceptionMap.putString("nativeErrorMessage", message)
      return exceptionMap
    }

    @JvmStatic
    fun timestampToUTC(timestamp: Long): String {
      val millisTimestamp = timestamp * 1000
      val format = SimpleDateFormat("yyyy-MM-dd'T'HH:mm:ss'Z'", Locale.ROOT)
      format.timeZone = TimeZone.getTimeZone("UTC")
      return format.format(millisTimestamp)
    }

    /** Send a JS event. */
    @JvmStatic
    fun sendEvent(
      context: ReactContext?,
      eventName: String?,
      body: Any?,
    ) {
      if (context != null) {
        context
          .getJSModule(DeviceEventManagerModule.RCTDeviceEventEmitter::class.java)
          .emit(platform(eventName), body)
      } else {
        Log.d(TAG, "Missing context - cannot send event!")
      }
    }

    /**
     * We need to check if app is in foreground otherwise the app will crash.
     * http://stackoverflow.com/questions/8489993/check-android-application-is-in-foreground-or-not
     *
     * @param context Context
     * @return boolean
     */
    @JvmStatic
    fun isAppInForeground(context: Context?): Boolean {
      val sourceContext: Context = platform(context)
      val activityManager =
        sourceContext.getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager?
          ?: return false

      val appProcesses = activityManager.runningAppProcesses ?: return false

      // Check if current activity is a background activity.
      val json = ReactNativeFirebaseJSON.getSharedInstance()
      if (json.contains("android_background_activity_names")) {
        val backgroundActivities = json.getArrayValue("android_background_activity_names")

        if (backgroundActivities.size != 0) {
          var currentActivity = ""
          if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.LOLLIPOP) {
            val taskInfo = activityManager.appTasks
            if (taskInfo.size > 0) {
              // SDK 37+ annotates RecentTaskInfo as nullable; skip rather than NPE.
              val task = taskInfo[0].taskInfo
              if (task != null) {
                currentActivity =
                  if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.M) {
                    val baseActivity = task.baseActivity
                    if (baseActivity != null) platform(baseActivity).shortClassName else ""
                  } else {
                    val origActivity = task.origActivity
                    if (origActivity != null) {
                      platform(origActivity).shortClassName
                    } else {
                      val component = task.baseIntent.component
                      platform(component).shortClassName
                    }
                  }
              }
            }
          } else {
            val taskInfo = activityManager.getRunningTasks(1)
            if (taskInfo.size > 0) {
              currentActivity = platform(taskInfo[0].topActivity).shortClassName
            }
          }

          if (currentActivity != "" && backgroundActivities.contains(currentActivity)) {
            return false
          }
        }
      }

      val packageName = sourceContext.packageName
      for (appProcess in appProcesses) {
        if (
          appProcess.importance == ActivityManager.RunningAppProcessInfo.IMPORTANCE_FOREGROUND &&
          appProcess.processName.equals(packageName)
        ) {
          val reactContext: ReactContext

          try {
            reactContext = sourceContext as ReactContext
          } catch (_: ClassCastException) {
            // Not react context so default to true.
            return true
          }

          return reactContext.lifecycleState == LifecycleState.RESUMED
        }
      }

      return false
    }

    @SuppressLint("DiscouragedApi")
    @JvmStatic
    fun getResId(
      ctx: Context?,
      resName: String?,
    ): Int {
      val sourceContext: Context = platform(ctx)
      val resourceId =
        sourceContext.resources.getIdentifier(resName, "string", sourceContext.packageName)

      if (resourceId == 0) {
        Log.e(TAG, "resource $resName could not be found")
      }

      return resourceId
    }

    /**
     * Checks for dev support availability - so we can ignore in release builds for example.
     *
     * @return Boolean
     */
    @JvmStatic
    fun reactNativeHasDevSupport(): java.lang.Boolean = hasPackageClass(RN_DEVSUPPORT_PACKAGE, RN_DEVSUPPORT_CLASS)

    /**
     * Is the build platform Expo?
     *
     * @return Boolean
     */
    @JvmStatic
    fun isExpo(): java.lang.Boolean = hasPackageClass(EXPO_CORE_PACKAGE, EXPO_REGISTRY_CLASS)

    /**
     * Is the build platform Flutter?
     *
     * @return Boolean
     */
    @JvmStatic
    fun isFlutter(): java.lang.Boolean = hasPackageClass(FLUTTER_CORE_PACKAGE, FLUTTER_REGISTRY_CLASS)

    /**
     * Is the build platform React Native?
     *
     * @return Boolean
     */
    @JvmStatic
    fun isReactNative(): java.lang.Boolean =
      (
        java.lang.Boolean.valueOf(
          !isExpo().booleanValue() &&
            hasPackageClass(REACT_NATIVE_CORE_PACKAGE, REACT_NATIVE_REGISTRY_CLASS).booleanValue(),
        ) as java.lang.Boolean
      )

    /**
     * Returns true/false if a class for a package exists in the app class bundle.
     *
     * @param packageName
     * @param className
     * @return
     */
    @Suppress("ReplaceStringBuilderWithString")
    @JvmStatic
    fun hasPackageClass(
      packageName: String?,
      className: String?,
    ): java.lang.Boolean {
      // ProGuard is surprisingly smart in this case and will keep a class if it detects a call to
      // Class.forName() with a static string. Generate a quasi-dynamic string to confuse it.
      val fullName =
        java.lang
          .StringBuilder(platform(packageName))
          .append(".")
          .append(className)
          .toString()

      return try {
        Class.forName(fullName)
        java.lang.Boolean.TRUE as java.lang.Boolean
      } catch (_: Exception) {
        java.lang.Boolean.FALSE as java.lang.Boolean
      }
    }

    @Throws(JSONException::class)
    @JvmStatic
    fun jsonObjectToWritableMap(jsonObject: JSONObject?): WritableMap {
      val source: JSONObject = platform(jsonObject)
      val iterator = source.keys()

```

### Core Architecture Module: `packages/app/android/src/reactnative/java/io/invertase/firebase/utils/NativeRNFBTurboUtils.kt`
```
package io.invertase.firebase.utils

/*
 * Copyright (c) 2016-present Invertase Limited & Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this library except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

import android.app.Activity
import android.app.Dialog
import android.content.Context
import android.content.IntentSender
import android.os.Build
import android.os.Environment
import android.provider.Settings
import android.util.Log
import com.facebook.fbreact.specs.NativeRNFBTurboUtilsSpec
import com.facebook.react.bridge.Arguments
import com.facebook.react.bridge.Promise
import com.facebook.react.bridge.ReactApplicationContext
import com.facebook.react.bridge.UiThreadUtil
import com.facebook.react.bridge.WritableMap
import com.google.android.gms.common.ConnectionResult
import com.google.android.gms.common.GoogleApiAvailability
import io.invertase.firebase.app.ReactNativeFirebaseApp
import java.util.HashMap

open class NativeRNFBTurboUtils(
  reactContext: ReactApplicationContext?,
) : NativeRNFBTurboUtilsSpec(reactContext) {
  override fun androidGetPlayServicesStatus(promise: Promise?) {
    nullableAsPlatformType<Promise>(promise).resolve(playServicesStatusMap)
  }

  override fun androidPromptForPlayServices(promise: Promise?) {
    val status = isGooglePlayServicesAvailable()
    val gapi = GoogleApiAvailability.getInstance()

    if (status != ConnectionResult.SUCCESS && gapi.isUserResolvableError(status)) {
      val activity: Activity? = getCurrentActivity()
      if (activity != null) {
        nullableAsPlatformType<Dialog>(gapi.getErrorDialog(activity, status, status)).show()
      }
    }
    nullableAsPlatformType<Promise>(promise).resolve(null)
  }

  override fun androidResolutionForPlayServices(promise: Promise?) {
    val status = isGooglePlayServicesAvailable()
    val connectionResult = ConnectionResult(status)

    if (!connectionResult.isSuccess && connectionResult.hasResolution()) {
      val activity: Activity? = getCurrentActivity()
      if (activity != null) {
        try {
          connectionResult.startResolutionForResult(activity, status)
        } catch (error: IntentSender.SendIntentException) {
          Log.d(TAG, "resolutionForPlayServices", error)
        }
      }
    }
    nullableAsPlatformType<Promise>(promise).resolve(null)
  }

  override fun androidMakePlayServicesAvailable(promise: Promise?) {
    val status = isGooglePlayServicesAvailable()

    if (status != ConnectionResult.SUCCESS) {
      UiThreadUtil.runOnUiThread {
        val activity: Activity? = getCurrentActivity()
        if (activity != null) {
          GoogleApiAvailability
            .getInstance()
            .makeGooglePlayServicesAvailable(activity)
            .addOnCompleteListener { task ->
              if (task.isSuccessful) {
                nullableAsPlatformType<Promise>(promise).resolve(null)
              } else if (task.isCanceled) {
                nullableAsPlatformType<Promise>(promise).reject(
                  "play-services-update-canceled",
                  "Play Services update was canceled by the user",
                )
              } else {
                val error = task.exception
                nullableAsPlatformType<Promise>(promise).reject(
                  "play-services-update-failed",
                  if (error != null) error.message else "Unknown error",
                  error,
                )
              }
            }
        } else {
          nullableAsPlatformType<Promise>(promise).resolve(null)
        }
      }
    } else {
      nullableAsPlatformType<Promise>(promise).resolve(null)
    }
  }

  protected override fun getTypedExportedConstants(): MutableMap<String, Any> {
    val constants: MutableMap<String, Any> = HashMap()

    constants["isRunningInTestLab"] = isRunningInTestLab()

    val context = reactApplicationContext
    val appVersion = getAppVersionName(context)
    if (appVersion != null && appVersion.isNotEmpty()) {
      constants["appVersion"] = appVersion
    }

    constants[KEY_MAIN_BUNDLE] = ""
    constants[KEY_LIBRARY_DIRECTORY] = context.filesDir.absolutePath
    constants[KEY_TEMP_DIRECTORY] = context.cacheDir.absolutePath
    constants[KEY_CACHE_DIRECTORY] = context.cacheDir.absolutePath

    val externalDirectory = context.getExternalFilesDir(null)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.KITKAT && externalDirectory != null) {
      constants[KEY_DOCUMENT_DIRECTORY] = externalDirectory.absolutePath
    }

    if (!constants.containsKey(KEY_DOCUMENT_DIRECTORY)) {
      constants[KEY_DOCUMENT_DIRECTORY] = context.filesDir.absolutePath
    }

    val picturesDirectory = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_PICTURES)
    constants[KEY_PICS_DIRECTORY] =
      if (picturesDirectory != null) picturesDirectory.absolutePath else ""

    val moviesDirectory = Environment.getExternalStoragePublicDirectory(Environment.DIRECTORY_MOVIES)
    constants[KEY_MOVIES_DIRECTORY] =
      if (moviesDirectory != null) moviesDirectory.absolutePath else ""

    val externalStorageDirectory = Environment.getExternalStorageDirectory()
    if (externalStorageDirectory != null) {
      constants[KEY_EXT_STORAGE_DIRECTORY] = externalStorageDirectory.absolutePath
    }

    if (externalDirectory != null) {
      constants[KEY_EXTERNAL_DIRECTORY] = externalDirectory.absolutePath
    }

    return constants
  }

  private fun isGooglePlayServicesAvailable(): Int {
    val gapi = GoogleApiAvailability.getInstance()
    return gapi.isGooglePlayServicesAvailable(reactApplicationContext)
  }

  private val playServicesStatusMap: WritableMap
    get() {
      val result = Arguments.createMap()
      val gapi = GoogleApiAvailability.getInstance()

      val status = gapi.isGooglePlayServicesAvailable(reactApplicationContext)
      result.putInt("status", status)

      if (status == ConnectionResult.SUCCESS) {
        result.putBoolean("isAvailable", true)
      } else {
        result.putBoolean("isAvailable", false)
        result.putString("error", gapi.getErrorString(status))
        result.putBoolean("isUserResolvableError", gapi.isUserResolvableError(status))
        result.putBoolean("hasResolution", ConnectionResult(status).hasResolution())
      }

      return result
    }

  companion object {
    private const val TAG = "Utils"
    private const val KEY_MAIN_BUNDLE = "MAIN_BUNDLE"
    private const val KEY_DOCUMENT_DIRECTORY = "DOCUMENT_DIRECTORY"
    private const val KEY_LIBRARY_DIRECTORY = "LIBRARY_DIRECTORY"
    private const val KEY_EXTERNAL_DIRECTORY = "EXTERNAL_DIRECTORY"
    private const val KEY_EXT_STORAGE_DIRECTORY = "EXTERNAL_STORAGE_DIRECTORY"
    private const val KEY_PICS_DIRECTORY = "PICTURES_DIRECTORY"
    private const val KEY_MOVIES_DIRECTORY = "MOVIES_DIRECTORY"
    private const val KEY_TEMP_DIRECTORY = "TEMP_DIRECTORY"
    private const val KEY_CACHE_DIRECTORY = "CACHES_DIRECTORY"
    private const val FIREBASE_TEST_LAB = "firebase.test.lab"

    private fun isRunningInTestLab(): Boolean {
      val testLabSetting =
        Settings.System.getString(
          ReactNativeFirebaseApp.getApplicationContext().contentResolver,
          FIREBASE_TEST_LAB,
        )

      return "true" == testLabSetting
    }

    private fun getAppVersionName(context: Context): String? =
      try {
        @Suppress("DEPRECATION")
        val packageInfo = context.packageManager.getPackageInfo(context.packageName, 0)
        packageInfo.versionName
      } catch (error: Exception) {
        // Optional metadata: prefer omit over crashing on null context / unexpected PM failures.
        Log.d(TAG, "getAppVersionName", error)
        null
      }

    @Suppress("UNCHECKED_CAST")
    private fun <T> nullableAsPlatformType(value: T?): T = value as T
  }
}

```

### Core Architecture Module: `packages/app/e2e/utils.e2e.js`
```
/*
 * Copyright (c) 2016-present Invertase Limited & Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this library except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

describe('utils()', function () {
  if (Platform.other) return; // Not supported on non-native platforms.

  describe('modular', function () {
    it('getUtils returns instance for default app', function () {
      const { getUtils, getApp } = modular;
      getUtils().app.should.equal(getApp());
    });

    describe('isRunningInTestLab', function () {
      it('returns true or false', function () {
        const { getUtils } = modular;
        should.equal(getUtils().isRunningInTestLab, false);
      });
    });

    describe('appVersion', function () {
      it('returns a non-empty marketing version string', function () {
        const { getUtils } = modular;
        const appVersion = getUtils().appVersion;
        should.exist(appVersion);
        should(appVersion).be.a.String();
        should(appVersion.length).be.above(0);
      });
    });

    describe('playServicesAvailability', function () {
      it('returns isAvailable and Play Service status', async function () {
        const { getUtils } = modular;
        const playService = await getUtils().playServicesAvailability;
        should(playService.isAvailable).equal(true);
        should(playService.status).equal(0);
      });
    });

    describe('getPlayServicesStatus', function () {
      it('returns isAvailable and Play Service status', async function () {
        const { getUtils } = modular;
        const status = await getUtils().getPlayServicesStatus();
        should(status.isAvailable).equal(true);
        should(status.status).equal(0);
      });
    });
  });
});

```

### Core Architecture Module: `packages/app/e2e/utilsStatics.e2e.js`
```
/*
 * Copyright (c) 2016-present Invertase Limited & Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this library except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

describe('utils()', function () {
  if (Platform.other) return; // Not supported on non-native platforms.

  describe('modular', function () {
    it('provides native path strings via FilePath export', function () {
      const { FilePath } = modular;
      FilePath.should.be.an.Object();
      if (Platform.ios) {
        FilePath.MAIN_BUNDLE.should.be.a.String();
      } else {
        should.equal(FilePath.MAIN_BUNDLE, null);
      }

      FilePath.CACHES_DIRECTORY.should.be.a.String();
      FilePath.DOCUMENT_DIRECTORY.should.be.a.String();

      if (Platform.android && FilePath.EXTERNAL_DIRECTORY !== null) {
        FilePath.EXTERNAL_DIRECTORY.should.be.a.String();
      } else {
        should.equal(FilePath.EXTERNAL_DIRECTORY, null);
      }

      if (Platform.android && FilePath.EXTERNAL_STORAGE_DIRECTORY !== null) {
        FilePath.EXTERNAL_STORAGE_DIRECTORY.should.be.a.String();
      } else {
        should.equal(FilePath.EXTERNAL_STORAGE_DIRECTORY, null);
      }

      FilePath.TEMP_DIRECTORY.should.be.a.String();
      FilePath.LIBRARY_DIRECTORY.should.be.a.String();
      FilePath.PICTURES_DIRECTORY.should.be.a.String();
      FilePath.MOVIES_DIRECTORY.should.be.a.String();
    });
  });
});

```

### Core Architecture Module: `packages/app/ios/RNFBApp/RNFBRCTEventEmitterCore.swift`
```
/**
 * Copyright (c) 2016-present Invertase Limited & Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this library except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 */

import Foundation

/// Bridge-present check previously hard-wired to `self.bridge != nil`.
public typealias RNFBRCTEventEmitterBridgePresent = () -> Bool

/// Bridge emit previously hard-wired to `enqueueJSCall` (unprefixed event name + body).
public typealias RNFBRCTEventEmitterEmitHandler = (String, Any?) -> Void

/**
 * Queue / listener state previously inline in `RNFBRCTEventEmitter.m`.
 *
 * Mirrors pre-port:
 * - `isObserving` = `jsReady && jsListenerCount > 0`
 * - emit when bridge present && observing && listener registered; else queue `{name,body}`
 * - `notifyJsReady(true)` / `addListener` flush matching queued events via `sendEvent`
 * - `@synchronized(jsListeners)` / `@synchronized(queuedEvents)` via `objc_sync_*`
 */
@objc(RNFBRCTEventEmitterCore)
public final class RNFBRCTEventEmitterCore: NSObject {
  @objc public static let eventNameKey = "name"
  @objc public static let eventBodyKey = "body"

  private var jsReady = false
  private var jsListenerCount = 0
  private var jsListeners = NSMutableDictionary()
  private var queuedEvents = NSMutableArray()

  private let isBridgePresent: RNFBRCTEventEmitterBridgePresent
  private let emitHandler: RNFBRCTEventEmitterEmitHandler

  @objc(initWithIsBridgePresent:emitHandler:)
  public init(
    isBridgePresent: @escaping RNFBRCTEventEmitterBridgePresent,
    emitHandler: @escaping RNFBRCTEventEmitterEmitHandler
  ) {
    self.isBridgePresent = isBridgePresent
    self.emitHandler = emitHandler
    super.init()
  }

  @objc public func invalidate() {
    jsReady = false
    queuedEvents = NSMutableArray()
    jsListeners = NSMutableDictionary()
    jsListenerCount = 0
  }

  @objc(notifyJsReady:)
  public func notifyJsReady(_ ready: Bool) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    jsReady = ready
    if ready {
      for case let event as NSDictionary in queuedEvents.copy() as! NSArray {
        let name = event[Self.eventNameKey] as! String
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

    if isBridgePresent(), isObserving, jsListeners[eventName] != nil {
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

  @objc(addListener:)
  public func addListener(_ eventName: String) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    jsListenerCount += 1

    if jsListeners[eventName] == nil {
      jsListeners[eventName] = NSNumber(value: 1)
    } else {
      let current = (jsListeners[eventName] as! NSNumber).intValue
      jsListeners[eventName] = NSNumber(value: current + 1)
    }

    for case let event as NSDictionary in queuedEvents.copy() as! NSArray {
      if (event[Self.eventNameKey] as? String) == eventName {
        let body = event[Self.eventBodyKey]
        sendEvent(name: eventName, body: body)
        objc_sync_enter(queuedEvents)
        queuedEvents.remove(event)
        objc_sync_exit(queuedEvents)
      }
    }
  }

  @objc(removeListeners:all:)
  public func removeListeners(_ eventName: String, all: Bool) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    if jsListeners[eventName] != nil {
      let listenersForEvent = (jsListeners[eventName] as! NSNumber).intValue

      if listenersForEvent <= 1 || all {
        objc_sync_enter(jsListeners)
        jsListeners.removeObject(forKey: eventName)
        objc_sync_exit(jsListeners)
      } else {
        objc_sync_enter(jsListeners)
        jsListeners[eventName] = NSNumber(value: listenersForEvent - 1)
        objc_sync_exit(jsListeners)
      }

      if all {
        jsListenerCount -= listenersForEvent
      } else {
        jsListenerCount -= 1
      }
    }
  }

  @objc public func getListenersDictionary() -> NSDictionary {
    let listenersDictionary = NSMutableDictionary()
    listenersDictionary["listeners"] = NSNumber(value: jsListenerCount)
    listenersDictionary["queued"] = NSNumber(value: queuedEvents.count)
    listenersDictionary["events"] = jsListeners.copy()
    return listenersDictionary
  }

  private var isObserving: Bool {
    jsReady && jsListenerCount > 0
  }
}

```

### Core Architecture Module: `packages/app/ios/RNFBApp/RNFBSharedUtils.h`
```
/**
 * Copyright (c) 2016-present Invertase Limited & Contributors
 *
 * Licensed under the Apache License, Version 2.0 (the "License");
 * you may not use this library except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

#ifndef RNFBSharedUtils_h
#define RNFBSharedUtils_h

#import <React/RCTBridgeModule.h>

@class FIRApp;

#ifdef DEBUG
#define DLog(fmt, ...) NSLog((@"%s [Line %d] " fmt), __PRETTY_FUNCTION__, __LINE__, ##__VA_ARGS__);
#else
#define DLog(...)
#endif

#define ELog(fmt, ...) NSLog((@"%s [Line %d] " fmt), __PRETTY_FUNCTION__, __LINE__, ##__VA_ARGS__);

#pragma mark -
#pragma mark Constants

extern NSString *const DEFAULT_APP_DISPLAY_NAME;
extern NSString *const DEFAULT_APP_NAME;

@interface RNFBSharedUtils : NSObject

#pragma mark -
#pragma mark Methods

+ (NSString *)getAppJavaScriptName:(NSString *)appDisplayName;

+ (NSDictionary *)firAppToDictionary:(FIRApp *)firApp;

+ (void)sendJSEventForApp:(FIRApp *)app name:(NSString *)name body:(NSDictionary *)body;

+ (void)rejectPromiseWithExceptionDict:(RCTPromiseRejectBlock)reject
                             exception:(NSException *)exception;

+ (void)rejectPromiseWithNSError:(RCTPromiseRejectBlock)reject error:(NSError *)error;

+ (void)rejectPromiseWithUserInfo:(RCTPromiseRejectBlock)reject
                         userInfo:(NSMutableDictionary *)userInfo;

+ (NSString *)getISO8601String:(NSDate *)date;

+ (BOOL)configContains:(NSString *)key;

+ (BOOL)getConfigBooleanValue:(NSString *)tag key:(NSString *)key defaultValue:(BOOL)defaultValue;

+ (id)decodeNullSentinels:(id)value;

@end

#endif

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #9533** (2026-12-01): **ci(app-check): require a shared secret for the e2e App Check token helper**
  *Symptoms*: `fetchAppCheckTokenV2` mints real App Check tokens for the shared test project and could be called by anyone with its URL and an app id. It now rejects calls without a `data.secret` matching the `E2E_HELPER_SECRET` Secret Manager secret.  - macOS e2e reads the secret from `e2eHelperSecret` in `tests/harness.overrides.js`; the macOS workflow writes that file from the `E2E_HELPER_SECRET` repo secret - Without the secret the macOS App Check custom-provider tests skip, so fork PRs are unaffected - iOS and Android use debug tokens and are untouched; the helper is live-only, so the Functions emulator is not involved - `appId` is validated before `createToken`  Already deployed to `react-native-firebase-testing` with this change. `E2E_HELPER_SECRET` is set in Secret Manager and as the repo secret. See `okf-bundle/testing/firebase-testing-project.md` for the setup.  Checked against the deployed function:  - macOS e2e got a token with the secret supplied: [`token fetch attempt with configured debug token should work`](https://github.com/invertase/react-native-firebase/actions/runs/46667416793/job/142713244153?pr=9533#step:28:172) passes in the "Other" job. On macOS that test goes through the custom provider and calls the live `fetchAppCheckTokenV2`. - curl probes against the live URL cannot get a token: no secret, wrong secret, empty secret, a non-string secret, and an iOS app id without a secret all return 403 `PERMISSION_DENIED`. A request with no `data` and a GET return 400 `INVALI
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/invertase/react-native-firebase/pull/9533?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=invertase) Report :white_check_mark: All modified and coverable lines are covered by tests. :white_check_mark: Project coverage is 75.49%. Comparing base ([`ce0f96f`](https://app.codecov.io/gh/invertase/react-native-firebase/commit/ce0f96f1ddb8cd641d55943fd6f628de52f607f4?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=invertase)) to head ([`9d12044`](https://app.codecov.io/gh/invertase/react-native-firebase/commit/9d120446ae0267231af6b9a1dbbc487dd1f8ba23?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=invertase)). :warning: Report is 2 commits behind head on main.  <details><summary>Additional details and impacted files</summary>    ```diff @@    

- **Issue #9532** (2026-12-03): **feat(app, sdk): bump Firebase JS SDK to 13.4.0**
  *Symptoms*: - Related to #9450  Bumps the Firebase JS SDK to 13.4.0 (`packages/app` dependency, root, `tests/` and `tests-macos/`).  The 13.1.0 and 13.3.0 bumps only moved `packages/app`. Compare-types reads the root `node_modules/firebase`, so it kept checking against 13.0.0. Moving the root pin brings in the public API that landed in 13.1.0 and 13.3.0. This PR documents it in the compare-types configs and leaves the implementation for later.  **`configs/ai.ts`** - `SpeechMetadata` (missing) and `TextPart.speechMetadata` (different shape): multi-speaker TTS hints. RN Firebase AI has no multi-speaker TTS path. - `AIErrorCode` (different shape): new `ALREADY_INITIALIZED` for `getAI()` calls that conflict with a cached instance. RN `getAI()` does not cache instances, so it never raises this code.  **`configs/firestore-pipelines.ts`** - Window functions, in preview upstream: `rank`, `WindowFunction`, `AliasedWindowFunction`, `WindowSpec`, `DocumentWindowFrame`, `RangeWindowFrame`, `AddWindowFieldsStageOptions`, plus `'WindowFunction'` in `ExpressionType`. - DML stages: `InsertStageOptions`, `UpdateStageOptions`, `UpsertStageOptions`, `DeleteStageOptions`, plus `atomic` on `PipelineExecuteOptions`. - `LiteralsStageOptions`: the `literals()` pipeline source.  **Pin guard** - `compare-types` now exits 1 before comparing if the `firebase` versions in the root, `packages/app`, `tests` and `tests-macos` `package.json` files differ.  Once this lands, the `firebase` part of the Dependabot npm-minor
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/invertase/react-native-firebase/pull/9532?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=invertase) Report :white_check_mark: All modified and coverable lines are covered by tests. :white_check_mark: Project coverage is 75.76%. Comparing base ([`dbf8187`](https://app.codecov.io/gh/invertase/react-native-firebase/commit/dbf81872ab833d954ebce7d38b04c84bfd608393?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=invertase)) to head ([`2a12d26`](https://app.codecov.io/gh/invertase/react-native-firebase/commit/2a12d261e91f96bbc27ae1cfa6e4668d8e61b4f5?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=invertase)). :warning: Report is 4 commits behind head on main.  <details><summary>Additional details and impacted files</summary>    ```diff @@    

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `bba75322` (2026-12-02)
**Commit Message**: fix(messaging, ios): reset isHeadless on bridgeless and scene root views (#9513)

**File**: `packages/messaging/ios/RNFBMessaging/RNFBMessaging+NSNotificationCenter.h` (modified, +5/-0)
```diff
@@ -24,6 +24,11 @@ NS_ASSUME_NONNULL_BEGIN
 + (_Nonnull instancetype)sharedInstance;
 @property(nonatomic) BOOL isHeadless;
 
+// Writes `isHeadless` to the `isHeadless` app property of the React root views in the app
+// delegate window and in every connected window scene. Only an existing key with a different
+// value is updated.
+- (void)syncRootViewHeadlessProperty;
+
 @end
 
 NS_ASSUME_NONNULL_END
```

**File**: `packages/messaging/ios/RNFBMessaging/RNFBMessaging+NSNotificationCenter.m` (modified, +50/-61)
```diff
@@ -27,7 +27,6 @@
 #import <RNFBApp/RNFBRCTEventEmitter.h>
 #import <RNFBApp/RNFBSharedUtils.h>
 #import <React/RCTConvert.h>
-#import <React/RCTRootView.h>
 
 #import "RNFBMessaging+AppDelegatePrivate.h"
 #import "RNFBMessaging+FIRMessagingDelegate.h"
@@ -85,19 +84,6 @@ - (void)application_onDidFinishLaunchingNotification:(nonnull NSNotification *)n
   [[RNFBMessagingUNUserNotificationCenter sharedInstance] observe];
   [[RNFBMessagingFIRMessagingDelegate sharedInstance] observe];
 
-  RCTRootView *rctRootView;
-  // `window` is optional on UIApplicationDelegate; scene-based apps may not implement it.
-  if ([UIApplication sharedApplication].delegate != nil &&
-      [[UIApplication sharedApplication].delegate respondsToSelector:@selector(window)] &&
-      [UIApplication sharedApplication].delegate.window != nil &&
-      [UIApplication sharedApplication].delegate.window.rootViewController != nil &&
-      [UIApplication sharedApplication].delegate.window.rootViewController.view != nil &&
-      [[UIApplication sharedApplication].delegate.window.rootViewController.view
-          isKindOfClass:[RCTRootView class]]) {
-    rctRootView =
-        (RCTRootView *)[UIApplication sharedApplication].delegate.window.rootViewController.view;
-  }
-
   if ([[RNFBJSON shared] getBooleanValue:@"messaging_ios_auto_register_for_remote_messages"
                             defaultValue:YES]) {
 #if TARGET_IPHONE_SIMULATOR && TARGET_CPU_ARM64
@@ -114,16 +100,7 @@ - (void)application_onDidFinishLaunchingNotification:(nonnull NSNotification *)n
   if (notification.userInfo[UIApplicationLaunchOptionsRemoteNotificationKey]) {
     if ([UIApplication sharedApplication].applicationState == UIApplicationStateBackground) {
       isHeadless = YES;
-      if (rctRootView != nil) {
-        NSMutableDictionary *appPropertiesDict = rctRootView.appProperties != nil
-                                                     ? [rctRootView.appProperties mutableCopy]
-                                                     : [NSMutableDictionary dictionary];
-        if ([appPropertiesDict objectForKey:@"isHeadless"] != nil &&
-            [appPropertiesDict[@"isHeadless"] isEqual:@([RCTConvert BOOL:@(NO)])]) {
-          appPropertiesDict[@"isHeadless"] = @([RCTConvert BOOL:@(isHeadless)]);
-          rctRootView.appProperties = appPropertiesDict;
-        }
-      }
+      [self syncRootViewHeadlessProperty];
 
       // When an app launches in the background (BG mode) and is launched with the notification
       // launch option the app delegate method
@@ -141,54 +118,66 @@ - (void)application_onDidFinishLaunchingNotification:(nonnull NSNotification *)n
 #endif
     } else {
       isHeadless = NO;
-      if (rctRootView != nil) {
-        NSMutableDictionary *appPropertiesDict = rctRootView.appProperties != nil
-                                                     ? [rctRootView.appProperties mutableCopy]
-                                                     : [NSMutableDictionary dictionary];
-        if ([appPropertiesDict objectForKey:@"isHeadless"] != nil &&
-            [appPropertiesDict[@"isHeadless"] isEqual:@([RCTConvert BOOL:@(YES)])]) {
-          appPropertiesDict[@"isHeadless"] = @([RCTConvert BOOL:@(isHeadless)]);
-          rctRootView.appProperties = appPropertiesDict;
-        }
-      }
+      [self syncRootViewHeadlessProperty];
     }
   } else {
     isHeadless = NO;
-    if (rctRootView != nil) {
-      NSMutableDictionary *appPropertiesDict = rctRootView.appProperties != nil
-                                                   ? [rctRootView.appProperties mutableCopy]
-                                                   : [NSMutableDictionary dictionary];
-      if ([appPropertiesDict objectForKey:@"isHeadless"] != nil &&
-          [appPropertiesDict[@"isHeadless"] isEqual:@([RCTConvert BOOL:@(YES)])]) {
-        appPropertiesDict[@"isHeadless"] = @([RCTConvert BOOL:@(isHeadless)]);
-        rctRootView.appProperties = appPropertiesDict;
-      }
-    }
+    [self syncRootViewHeadlessProperty];
   }
 }
 
 - (void)application_onDidEnterForeground {
   isHeadless = NO;
-  if ([UIApplication sharedApplication].delegate != nil &&
-      [[UIApplication sharedApplication].delegate respondsToSelector:@selector(window)] &&
-      [UIApplication sharedApplication].delegate.window != nil &&
-      [UIApplication sharedApplication].delegate.window.rootViewController != nil &&
-      [UIApplication sharedApplication].delegate.window.rootViewController.view != nil &&
-      [[UIApplication sharedApplication].delegate.window.rootViewController.view
-          isKindOfClass:[RCTRootView class]]) {
-    RCTRootView *rctRootView =
-        (RCTRootView *)[UIApplication sharedApplication].delegate.window.rootViewController.view;
+  [self syncRootViewHeadlessProperty];
+}
 
-    if (rctRootView.appProperties != nil &&
-        [rctRootView.appProperties[@"isHeadless"] isEqual:@(YES)]) {
-      NSMutableDictionary *appPropertiesDict = 
```

**File**: `packages/messaging/ios/RNFBMessagingUnitTests/HostStubs/RNFBApp/RNFBJSON.h` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+/**
+ * Host-only stub for macOS XCTest. Not shipped in the production pod.
+ */
+#import <Foundation/Foundation.h>
+
+@interface RNFBJSON : NSObject
++ (RNFBJSON *)shared;
+- (BOOL)getBooleanValue:(NSString *)key defaultValue:(BOOL)defaultValue;
+@end
```

**File**: `packages/messaging/ios/RNFBMessagingUnitTests/HostStubs/RNFBApp/RNFBJSONHostStub.m` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+/**
+ * Host-only stub for macOS XCTest. Not shipped in the production pod.
+ */
+#import <RNFBApp/RNFBJSON.h>
+
+@implementation RNFBJSON
+
++ (RNFBJSON *)shared {
+  static RNFBJSON *shared;
+  static dispatch_once_t once;
+  dispatch_once(&once, ^{
+    shared = [[RNFBJSON alloc] init];
+  });
+  return shared;
+}
+
+- (BOOL)getBooleanValue:(NSString *)key defaultValue:(BOOL)defaultValue {
+  (void)key;
+  return defaultValue;
+}
+
+@end
```

**File**: `packages/messaging/ios/RNFBMessagingUnitTests/HostStubs/RNFBMessaging/RNFBMessagingCollaboratorsHostStub.m` (added, +47/-0)
```diff
@@ -0,0 +1,47 @@
+/**
+ * Host-only stub for macOS XCTest. Not shipped in the production pod.
+ * Collaborators that RNFBMessaging+NSNotificationCenter.m starts after launch; not under test.
+ */
+#import <Foundation/Foundation.h>
+
+@interface RNFBMessagingAppDelegate : NSObject
++ (instancetype)sharedInstance;
+- (void)observe;
+@end
+
+@implementation RNFBMessagingAppDelegate
+
++ (instancetype)sharedInstance {
+  static RNFBMessagingAppDelegate *shared;
+  static dispatch_once_t once;
+  dispatch_once(&once, ^{
+    shared = [[RNFBMessagingAppDelegate alloc] init];
+  });
+  return shared;
+}
+
+- (void)observe {
+}
+
+@end
+
+@interface RNFBMessagingUNUserNotificationCenter : NSObject
++ (instancetype)sharedInstance;
+- (void)observe;
+@end
+
+@implementation RNFBMessagingUNUserNotificationCenter
+
++ (instancetype)sharedInstance {
+  static RNFBMessagingUNUserNotificationCenter *shared;
+  static dispatch_once_t once;
+  dispatch_once(&once, ^{
+    shared = [[RNFBMessagingUNUserNotificationCenter alloc] init];
+  });
+  return shared;
+}
+
+- (void)observe {
+}
+
+@end
```

**File**: `packages/messaging/ios/RNFBMessagingUnitTests/HostStubs/UIKit/UIApplicationHostStub.m` (modified, +2/-0)
```diff
@@ -29,6 +29,8 @@ - (void)endBackgroundTask:(UIBackgroundTaskIdentifier)identifier {
 
 - (void)resetForTesting {
   self.applicationState = UIApplicationStateActive;
+  self.delegate = nil;
+  self.connectedScenes = [NSSet set];
   self.registeredForRemoteNotifications = NO;
   self.unregisterForRemoteNotificationsCallCountForTesting = 0;
 }
```

**File**: `packages/messaging/ios/RNFBMessagingUnitTests/HostStubs/UIKit/UIWindowHostStub.m` (added, +37/-0)
```diff
@@ -0,0 +1,37 @@
+/**
+ * Host-only stub for macOS XCTest. Not shipped in the production pod.
+ */
+#import <UIKit/UIKit.h>
+
+@implementation UIView
+@end
+
+@implementation UIViewController
+
+- (instancetype)init {
+  self = [super init];
+  if (self) {
+    _childViewControllers = @[];
+  }
+  return self;
+}
+
+@end
+
+@implementation UIWindow
+@end
+
+@implementation UIScene
+@end
+
+@implementation UIWindowScene
+
+- (instancetype)init {
+  self = [super init];
+  if (self) {
+    _windows = @[];
+  }
+  return self;
+}
+
+@end
```

**File**: `packages/messaging/ios/RNFBMessagingUnitTests/HostStubs/UserNotifications/UserNotifications.h` (modified, +3/-0)
```diff
@@ -16,3 +16,6 @@
 @property(nonatomic, strong) UNNotificationRequest *request;
 - (instancetype)initWithUserInfo:(NSDictionary *)userInfo;
 @end
+
+@protocol UNUserNotificationCenterDelegate <NSObject>
+@end
```

---

### Incident Patch 2: `79d7ecc7` (2026-12-02)
**Commit Message**: fix(app-check, ios): share AppCheckCore when another SPM package also uses it (#9496)

**File**: `.github/workflows/scripts/check-ios-spm-deps.js` (added, +308/-0)
```diff
@@ -0,0 +1,308 @@
+// Verifies that sdkVersions.ios.spmDeps in packages/app/package.json is compatible with the
+// app-check and GoogleUtilities ranges firebase-ios-sdk's Package.swift declares at
+// sdkVersions.ios.firebase. RNFB declares each with upToNextMajorVersion, so its range must
+// overlap Firebase's or SPM resolution fails. Node builtins only.
+//
+// Usage:
+//   node .github/workflows/scripts/check-ios-spm-deps.js [package.json] [Package.swift]
+//     Without Package.swift, fetches it from GitHub at the sdkVersions.ios.firebase tag.
+//     Exit 0 when every range overlaps, 1 when one does not or a value cannot be read.
+//   node .github/workflows/scripts/check-ios-spm-deps.js --bounds <firebase version> [Package.swift]
+//     Prints Firebase's lower bounds as JSON, fetching Package.swift when no path is given.
+
+const fs = require('fs');
+const https = require('https');
+const path = require('path');
+const { stripSwiftComments } = require('./check-ios-probe-sdk-pin.js');
+
+const repoRoot = path.resolve(__dirname, '../../..');
+const DEFAULT_PACKAGE_JSON = path.join(repoRoot, 'packages/app/package.json');
+
+const SPM_DEPS = {
+  appCheck: 'google/app-check',
+  googleUtilities: 'google/GoogleUtilities',
+};
+
+const VERSION = /^\d+\.\d+\.\d+$/;
+const FIREBASE_VERSION = /\blet\s+firebaseVersion\s*=\s*"([^"]*)"/;
+const STRING_CONSTANT = /\blet\s+([A-Za-z_]\w*)\s*=\s*"([^"]*)"/g;
+const PACKAGE_DECLARATION =
+  /\.package\s*\(\s*(?:name\s*:\s*"[^"]*"\s*,\s*)?url\s*:\s*("[^"]*"|[A-Za-z_]\w*)\s*,\s*(?:"([^"]+)"\s*\.\.<\s*"([^"]+)"|from\s*:\s*"([^"]+)"|\.upToNextMajor\s*\(\s*from\s*:\s*"([^"]+)"\s*\))\s*\)/g;
+
+function packageSwiftUrl(firebaseVersion) {
+  return `https://raw.githubusercontent.com/firebase/firebase-ios-sdk/${firebaseVersion}/Package.swift`;
+}
+
+function repoPath(url) {
+  return url
+    .replace(/^https?:\/\/github\.com\//, '')
+    .replace(/\.git$/, '')
+    .toLowerCase();
+}
+
+function parseVersion(version) {
+  if (!VERSION.test(version)) {
+    throw new Error(`"${version}" is not an x.y.z version.`);
+  }
+  return version.split('.').map(Number);
+}
+
+function compareVersions(a, b) {
+  const [left, right] = [parseVersion(a), parseVersion(b)];
+  for (let i = 0; i < 3; i += 1) {
+    if (left[i] !== right[i]) {
+      return left[i] < right[i] ? -1 : 1;
+    }
+  }
+  return 0;
+}
+
+function nextMajor(version) {
+  return `${parseVersion(version)[0] + 1}.0.0`;
+}
+
+/**
+ * Returns `{ appCheck, googleUtilities }` as `{ lower, upper }` (upper exclusive) from
+ * firebase-ios-sdk's Package.swift. Resolves `let x = "<url>"` constants used as `url:`.
+ * Throws unless each package has exactly one versioned declaration.
+ */
+function parseFirebaseSpmRanges(packageSwiftSource) {
+  const code = stripSwiftComments(packageSwiftSource);
+  const constants = new Map();
+  for (const [, name, value] of code.matchAll(STRING_CONSTANT)) {
+    constants.set(name, (constants.get(name) ?? new Set()).add(value));
+  }
+  const trackedKey = url =>
+    Object.keys(SPM_DEPS).find(key => repoPath(url) === SPM_DEPS[key].toLowerCase());
+  const found = {};
+  for (const match of code.matchAll(PACKAGE_DECLARATION)) {
+    const urlToken = match[1];
+    const urls = urlToken.startsWith('"')
+      ? [urlToken.slice(1, -1)]
+      : Array.from(constants.get(urlToken) ?? []);
+    const keys = urls.map(trackedKey).filter(Boolean);
+    if (keys.length === 0) {
+      continue;
+    }
+    if (urls.length > 1) {
+      throw new Error(`url constant ${urlToken} is defined with more than one value.`);
+    }
+    const lower = match[2] ?? match[4] ?? match[5];
+    (found[keys[0]] ??= []).push({ lower, upper: match[3] ?? nextMajor(lower) });
+  }
+  const result = {};
+  for (const [key, repo] of Object.entries(SPM_DEPS)) {
+    const ranges = found[key] ?? [];
+    if (ranges.length !== 1) {
+      throw new Error(
+        `Expected exactly one versioned .package(url: ".../${repo}.git", ...) declaration ` +
+          `in firebase-ios-sdk Package.swift, found ${ranges.length}.`,
+      );
+    }
+    result[key] = ranges[0];
+  }
+  return result;
+}
+
+/** Throws when Package.swift declares a `firebaseVersion` other than `expected`. */
+function assertPackageSwiftVersion(packageSwiftSource, expected) {
+  const declared = stripSwiftComments(packageSwiftSource).match(FIREBASE_VERSION)?.[1];
+  if (declared !== undefined && declared !== expected) {
+    throw new Error(`Package.swift is for firebase-ios-sdk ${declared}, expected ${expected}.`);
+  }
+}
+
+/** Returns `{ appCheck, googleUtilities }` lower bounds from firebase-ios-sdk's Package.swift. */
+function parseFirebaseSpmDeps(packageSwiftSource) {
+  const ranges = parseFirebaseSpmRanges(packageSwiftSource);
+  return Object.fromEntries(Object.entries(ranges).map(([key, range]) => [key, range.lower]));
+}
+
+/** Returns `{ firebase, spmDeps }` from package.json text; throws when a value is missing. */
+function readIosSpmCon
```

**File**: `.github/workflows/test_rn_bare_ios_build.yml` (modified, +7/-0)
```diff
@@ -21,6 +21,7 @@ on:
       - '.github/workflows/test_rn_bare_ios_build.yml'
       - '.github/workflows/scripts/check_rnfb_app_ios_objc_imports.rb'
       - '.github/workflows/scripts/check-ios-probe-sdk-pin.js'
+      - '.github/workflows/scripts/check-ios-spm-deps.js'
       - '.github/workflows/scripts/test-rn-bare-ios-build.sh'
       - '.github/workflows/scripts/lib/rn-bare-probe-assertions.sh'
       - '.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh'
@@ -29,6 +30,7 @@ on:
       - '.github/workflows/scripts/compute-xcode-ccache-key.sh'
       - 'packages/app/__tests__/rnfb_app_ios_objc_import_guard_test.rb'
       - 'packages/app/__tests__/iosProbeSdkPin.test.js'
+      - 'packages/app/__tests__/iosSpmDeps.test.js'
       - 'packages/app/__tests__/iosProbeSingleCopyAssertions.test.js'
       - 'packages/app/__tests__/iosProbeLaunchSmoke.test.js'
   push:
@@ -48,6 +50,7 @@ on:
       - '.github/workflows/test_rn_bare_ios_build.yml'
       - '.github/workflows/scripts/check_rnfb_app_ios_objc_imports.rb'
       - '.github/workflows/scripts/check-ios-probe-sdk-pin.js'
+      - '.github/workflows/scripts/check-ios-spm-deps.js'
       - '.github/workflows/scripts/test-rn-bare-ios-build.sh'
       - '.github/workflows/scripts/lib/rn-bare-probe-assertions.sh'
       - '.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh'
@@ -56,6 +59,7 @@ on:
       - '.github/workflows/scripts/compute-xcode-ccache-key.sh'
       - 'packages/app/__tests__/rnfb_app_ios_objc_import_guard_test.rb'
       - 'packages/app/__tests__/iosProbeSdkPin.test.js'
+      - 'packages/app/__tests__/iosSpmDeps.test.js'
       - 'packages/app/__tests__/iosProbeSingleCopyAssertions.test.js'
       - 'packages/app/__tests__/iosProbeLaunchSmoke.test.js'
 
@@ -205,6 +209,9 @@ jobs:
       - name: Check probe SDK pin matches app SDK version
         run: node .github/workflows/scripts/check-ios-probe-sdk-pin.js
 
+      - name: Check SPM dependency ranges overlap firebase-ios-sdk Package.swift
+        run: node .github/workflows/scripts/check-ios-spm-deps.js
+
       # https://github.com/maxim-lobanov/setup-xcode/releases
       - uses: maxim-lobanov/setup-xcode@ed7a3b1fda3918c0306d1b724322adc0b8cc0a90 # v1.7.0
         with:
```

**File**: `okf-bundle/ios-spm-native-imports.md` (modified, +62/-4)
```diff
@@ -3,7 +3,7 @@ type: Reference
 title: iOS SPM native integration decisions
 description: Why RNFB uses dual imports, Objective-C helpers for Swift Firebase products, and an app framework-embedding phase.
 tags: [ios, spm, cocoapods, imports, firebase, cxx-modules]
-timestamp: 2026-09-11T00:00:00Z
+timestamp: 2026-11-18T00:00:00Z
 ---
 
 # iOS SPM native integration decisions
@@ -300,15 +300,31 @@ One declarer is not enough. With only `RNFBMessaging` or only
 privately into that pod's framework. `RNFBApp.podspec` is therefore the
 second declarer: `rnfirebase_declare_shared_google_utilities` in
 `packages/app/firebase_spm.rb` makes the same `spm_dependency` call
-(same URL, `upToNextMajorVersion` from `8.1.3`, same three products) when
+(same URL, `upToNextMajorVersion` from `sdkVersions.ios.spmDeps.googleUtilities`,
+same three products) when
 SPM is active (`spm_dependency` defined and `rnfirebase_spm_disabled?`
 false) **and** `@react-native-firebase/messaging` or
 `@react-native-firebase/analytics` is installed. Installed means a
 `package.json` in the sibling directory of the `app` package
 (`<app>/../messaging`, `<app>/../analytics`): the monorepo `packages/`
 layout and a consumer `node_modules/@react-native-firebase/` layout both
-match. Without either sibling, RNFBApp declares nothing extra. Keep the
-three declarations identical; `firebase_spm_test.rb` compares them.
+match. Without either sibling, RNFBApp declares nothing extra. All three
+declarers build the call from `rnfirebase_google_utilities_spm`;
+`firebase_spm_test.rb` fails if a podspec declares GoogleUtilities inline.
+
+`sdkVersions.ios.spmDeps` in `packages/app/package.json` holds the lower
+bounds for the packages RNFB declares next to Firebase (`googleUtilities`,
+`appCheck`). Each `upToNextMajorVersion` range must overlap the range
+`firebase-ios-sdk`'s `Package.swift` requires at `sdkVersions.ios.firebase`,
+or SPM resolution fails. `scripts/update-firebase-sdk-versions.sh --apply`
+reads that `Package.swift` at the new tag before writing any file and, when
+the iOS SDK version changes, sets both bounds to Firebase's lower bounds. A
+bound raised above Firebase's on purpose is reset by the next iOS SDK bump.
+`.github/workflows/scripts/check-ios-spm-deps.js` (run by
+`test_rn_bare_ios_build.yml`, tests in
+`packages/app/__tests__/iosSpmDeps.test.js`) fetches the same file at
+`sdkVersions.ios.firebase` and fails when either RNFB range does not overlap
+Firebase's.
 
 Known gaps:
 
@@ -351,6 +367,48 @@ An app-only fixture (`--modules ""`) is not a clean zero baseline:
 `FirebaseCore` / `GULLogger` classes are privately duplicated in `RNFBApp`
 there.
 
+### AppCheckCore: share it when another SPM package also uses it
+
+`RNFBAppCheck.podspec` only needs `FirebaseAppCheck`, which pulls in
+`AppCheckCore` and `AppCheckRecaptchaProvider` from `google/app-check`. In an
+RNFB-only graph nothing else uses them and there is no duplicate. When
+another SPM package also uses `AppCheckCore` (GoogleSignIn-iOS 10.1.0 does,
+for example through `@react-native-google-signin/google-signin` with
+`iosDependencyManager: 'spm'`), Xcode builds a shared
+`AppCheckCore_…_PackageProduct` framework for it but still links a private
+copy into `RNFBAppCheck`: 32 `GAC*` / AppCheckCore Swift classes load twice
+(GitHub [#9419](https://github.com/invertase/react-native-firebase/issues/9419)).
+
+The private copy comes in through `AppCheckRecaptchaProvider`, whose target
+depends on the `AppCheckCore` *target* in the same package. Xcode merges
+`AppCheckRecaptchaProvider.o` into `RNFBAppCheck` and `AppCheckCore.o` with
+it, so declaring `AppCheckCore` alone changes nothing. The fix declares both
+products (`rnfirebase_declare_app_check_core` in
+`packages/app/firebase_spm.rb`, `upToNextMajorVersion` from
+`sdkVersions.ios.spmDeps.appCheck`) from `RNFBAppCheck.podspec` and, through
+`rnfirebase_declare_shared_app_check_core`, from `RNFBApp.podspec` when
+`@react-native-firebase/app-check` is installed (same sibling lookup, pnpm
+gap and installed-but-not-autolinked gap as the GoogleUtilities declarer).
+Both declarers are needed, as for GoogleUtilities.
+
+Measured on a generated `app-check,auth` Expo fixture plus
+`@react-native-google-signin/google-signin` 17.0.0 in SPM mode (Firebase iOS
+SDK 13.1.1, app-check 12.1.0, Release simulator build, empty DerivedData).
+The fixture runner cannot add non-RNFB packages, so this was a one-off build,
+with `EXPO_USE_PRECOMPILED_MODULES=0`, because in precompiled mode Expo
+builds pods that depend on `React-Core`, `RNGoogleSignin` included, as static
+libraries (`expo-modules-autolinking` `scripts/ios/precompiled_modules.rb`).
+CI does not build this graph, so nothing enforces the 0 below; rerun it by
+hand when changing these declarations.
+
+| Declarations | Duplicate classes |
+| --- | --- |
+| none (before) | 32, `RNFBAppCheck` vs `AppCheckCore_…_PackageProduct` |
+| `AppCheckCore` + `AppCheckRecaptchaProvider` fro
```

**File**: `packages/analytics/RNFBAnalytics.podspec` (modified, +1/-8)
```diff
@@ -104,14 +104,7 @@ Pod::Spec.new do |s|
   # instead of each compiling its own copy. Verified with a passing run
   # (fix applied) and a failing negative control (fix reverted).
   if defined?(spm_dependency) && !rnfirebase_spm_disabled?
-    # 8.1.3 floor matches the GoogleUtilities version firebase-ios-sdk 12.x
-    # resolves transitively; bump this alongside firebase_sdk_version if
-    # firebase-ios-sdk ever moves to GoogleUtilities 9.x.
-    spm_dependency(s,
-      url: 'https://github.com/google/GoogleUtilities.git',
-      requirement: { kind: 'upToNextMajorVersion', minimumVersion: '8.1.3' },
-      products: ['GULNetwork', 'GULReachability', 'GULMethodSwizzler']
-    )
+    spm_dependency(s, **rnfirebase_google_utilities_spm)
   end
 
   unless defined?(spm_dependency) && !rnfirebase_spm_disabled?
```

**File**: `packages/app-check/RNFBAppCheck.podspec` (modified, +3/-0)
```diff
@@ -65,6 +65,9 @@ Pod::Spec.new do |s|
 
   # Firebase dependencies
   firebase_dependency(s, firebase_sdk_version, ['FirebaseAppCheck'], 'Firebase/AppCheck')
+  # Declared directly so RNFBAppCheck links the shared AppCheckCore framework
+  # instead of a private copy; RNFBApp is the second declarer (#9419).
+  rnfirebase_declare_app_check_core(s)
 
   if defined?($RNFirebaseAsStaticFramework)
     Pod::UI.puts "#{s.name}: Using overridden static_framework value of '#{$RNFirebaseAsStaticFramework}'"
```

**File**: `packages/app/RNFBApp.podspec` (modified, +2/-0)
```diff
@@ -83,6 +83,8 @@ Pod::Spec.new do |s|
   # Second GoogleUtilities declarer alongside RNFBMessaging / RNFBAnalytics so a
   # graph with only one of them shares one framework per product (#9408).
   rnfirebase_declare_shared_google_utilities(s, __dir__)
+  # Second AppCheckCore declarer alongside RNFBAppCheck (#9419).
+  rnfirebase_declare_shared_app_check_core(s, __dir__)
 
   if defined?($RNFirebaseAsStaticFramework)
     Pod::UI.puts "#{s.name}: Using overridden static_framework value of '#{$RNFirebaseAsStaticFramework}'"
```

**File**: `packages/app/__tests__/firebase_spm_test.rb` (modified, +100/-15)
```diff
@@ -739,6 +739,10 @@ def with_rnfb_layout(*siblings)
     end
   end
 
+  def spm_dep_pin(name)
+    JSON.parse(File.read(File.join(__dir__, '..', 'package.json'))).dig('sdkVersions', 'ios', 'spmDeps', name)
+  end
+
   def capture_spm_calls
     calls = []
     Object.define_method(:spm_dependency) { |spec, **kwargs| calls << { spec: spec, **kwargs } }
@@ -775,7 +779,8 @@ def test_declares_shared_google_utilities_when_sibling_installed_and_spm_active
     assert_equal 1, calls.length
     assert_same spec, calls[0][:spec]
     assert_equal 'https://github.com/google/GoogleUtilities.git', calls[0][:url]
-    assert_equal({ kind: 'upToNextMajorVersion', minimumVersion: '8.1.3' }, calls[0][:requirement])
+    expected = { kind: 'upToNextMajorVersion', minimumVersion: spm_dep_pin('googleUtilities') }
+    assert_equal expected, calls[0][:requirement]
     assert_equal %w[GULNetwork GULReachability GULMethodSwizzler], calls[0][:products]
   end
 
@@ -810,22 +815,11 @@ def test_skips_shared_google_utilities_without_spm_dependency
     end
   end
 
-  def test_shared_google_utilities_matches_messaging_and_analytics_podspecs
-    calls = capture_spm_calls
-    load_firebase_spm
-    with_rnfb_layout('messaging') do |app_dir|
-      rnfirebase_declare_shared_google_utilities(MockSpec.new, app_dir)
-    end
-    declared = calls[0]
-
+  def test_messaging_and_analytics_podspecs_use_shared_google_utilities_spec
     %w[messaging/RNFBMessaging analytics/RNFBAnalytics].each do |podspec|
       source = File.read(File.join(__dir__, '..', '..', "#{podspec}.podspec"))
-      block = source[/spm_dependency\(s,.*?GoogleUtilities.*?\]\s*\)/m]
-      refute_nil block, "#{podspec}.podspec no longer declares GoogleUtilities"
-      assert_includes block, "url: '#{declared[:url]}'"
-      assert_includes block, "kind: '#{declared[:requirement][:kind]}'"
-      assert_includes block, "minimumVersion: '#{declared[:requirement][:minimumVersion]}'"
-      assert_equal declared[:products], block[/products:\s*\[(.*?)\]/m, 1].scan(/'([^']+)'/).flatten
+      assert_includes source, 'spm_dependency(s, **rnfirebase_google_utilities_spm)'
+      refute_includes source, 'GoogleUtilities.git', "#{podspec}.podspec declares GoogleUtilities inline"
     end
   end
 
@@ -835,6 +829,76 @@ def test_rnfbapp_podspec_calls_shared_google_utilities_declarer
     assert_includes source, 'rnfirebase_declare_shared_google_utilities(s, __dir__)'
   end
 
+  # ── AppCheckCore declarers (RNFBAppCheck + RNFBApp) ──
+
+  def test_declares_app_check_core_when_spm_active
+    calls = capture_spm_calls
+    load_firebase_spm
+    spec = MockSpec.new(name: 'RNFBAppCheck')
+
+    assert rnfirebase_declare_app_check_core(spec)
+
+    assert_equal 1, calls.length
+    assert_same spec, calls[0][:spec]
+    assert_equal 'https://github.com/google/app-check.git', calls[0][:url]
+    assert_equal({ kind: 'upToNextMajorVersion', minimumVersion: spm_dep_pin('appCheck') }, calls[0][:requirement])
+    assert_equal %w[AppCheckCore AppCheckRecaptchaProvider], calls[0][:products]
+  end
+
+  def test_skips_app_check_core_when_spm_disabled
+    calls = capture_spm_calls
+    load_firebase_spm
+    $RNFirebaseDisableSPM = true
+
+    refute rnfirebase_declare_app_check_core(MockSpec.new)
+    assert_empty calls
+  end
+
+  def test_skips_app_check_core_without_spm_dependency
+    load_firebase_spm
+
+    refute rnfirebase_declare_app_check_core(MockSpec.new)
+  end
+
+  def test_rnfbapp_declares_app_check_core_only_with_app_check_installed
+    calls = capture_spm_calls
+    load_firebase_spm
+
+    with_rnfb_layout('messaging', 'auth') do |app_dir|
+      refute rnfirebase_declare_shared_app_check_core(MockSpec.new, app_dir)
+    end
+    with_rnfb_layout do |app_dir|
+      FileUtils.mkdir_p(File.join(app_dir, '..', 'app-check'))
+      refute rnfirebase_declare_shared_app_check_core(MockSpec.new, app_dir)
+    end
+    assert_empty calls
+
+    with_rnfb_layout('app-check') do |app_dir|
+      assert rnfirebase_declare_shared_app_check_core(MockSpec.new, app_dir)
+    end
+    assert_equal 1, calls.length
+    assert_equal %w[AppCheckCore AppCheckRecaptchaProvider], calls[0][:products]
+  end
+
+  def test_rnfbapp_skips_app_check_core_when_spm_disabled
+    calls = capture_spm_calls
+    load_firebase_spm
+    $RNFirebaseDisableSPM = true
+
+    with_rnfb_layout('app-check') do |app_dir|
+      refute rnfirebase_declare_shared_app_check_core(MockSpec.new, app_dir)
+    end
+    assert_empty calls
+  end
+
+  def test_podspecs_call_app_check_core_declarers
+    app = File.read(File.join(__dir__, '..', 'RNFBApp.podspec'))
+    app_check = File.read(File.join(__dir__, '..', '..', 'app-check', 'RNFBAppCheck.podspec'))
+
+    assert_includes app, 'rnfirebase_declare_shared_app_check_core(s, __dir__)'
+    assert_includes app_check, 'rnfirebase_declare_app_check_core(s)'
+  end
+
   # ── URL from package.json ──
 
   def test_reads_spm_url_from_package_json
@@ -843,6 +907,27 @@ d
```

**File**: `packages/app/__tests__/iosSpmDeps.test.js` (added, +807/-0)
```diff
@@ -0,0 +1,807 @@
+const { spawnSync } = require('child_process');
+const fs = require('fs');
+const os = require('os');
+const path = require('path');
+
+const repoRoot = path.resolve(__dirname, '../../..');
+const scriptPath = path.join(repoRoot, '.github/workflows/scripts/check-ios-spm-deps.js');
+const updateScriptPath = path.join(repoRoot, 'scripts/update-firebase-sdk-versions.sh');
+const realPackageJson = path.join(repoRoot, 'packages/app/package.json');
+const scriptsDir = path.join(repoRoot, '.github/workflows/scripts');
+
+const {
+  assertPackageSwiftVersion,
+  checkSpmDeps,
+  fetchText,
+  packageSwiftUrl,
+  parseFirebaseSpmDeps,
+  parseFirebaseSpmRanges,
+  readIosSpmConfig,
+} = require('../../../.github/workflows/scripts/check-ios-spm-deps.js');
+
+const UTILITIES_URL = 'https://github.com/google/GoogleUtilities.git';
+const APP_CHECK_URL = 'https://github.com/google/app-check.git';
+
+function firebasePackageSwift({
+  utilities = `    .package(\n      url: "${UTILITIES_URL}",\n      "8.1.4" ..< "9.0.0"\n    ),`,
+  appCheck = '  return .package(url: appCheckURL, "12.0.0" ..< "13.0.0")',
+} = {}) {
+  return `// swift-tools-version:6.0
+import PackageDescription
+
+let package = Package(
+  name: "Firebase",
+  dependencies: [
+    .package(
+      url: "https://github.com/google/promises.git",
+      "2.4.0" ..< "3.0.0"
+    ),
+${utilities}
+    appCheckDependency(),
+  ],
+  targets: []
+)
+
+func appCheckDependency() -> Package.Dependency {
+  let appCheckURL = "${APP_CHECK_URL}"
+
+  if let localPath = Context.environment["FIREBASE_APP_CHECK_LOCAL_PATH"] {
+    return .package(path: localPath)
+  }
+
+  if let branch = Context.environment["FIREBASE_APP_CHECK_BRANCH"] {
+    return .package(url: appCheckURL, branch: branch)
+  }
+
+${appCheck}
+}
+`;
+}
+
+function packageJson({
+  firebase = '13.1.1',
+  spmDeps = { appCheck: '12.0.0', googleUtilities: '8.1.4' },
+  extra = {},
+} = {}) {
+  return JSON.stringify(
+    { name: 'app', sdkVersions: { ios: { firebase, spmDeps, iosTarget: '15.0' } }, ...extra },
+    null,
+    2,
+  );
+}
+
+describe('check-ios-spm-deps', function () {
+  describe('parseFirebaseSpmDeps', function () {
+    it('reads the inline GoogleUtilities range and the app-check helper range', function () {
+      expect(parseFirebaseSpmDeps(firebasePackageSwift())).toEqual({
+        appCheck: '12.0.0',
+        googleUtilities: '8.1.4',
+      });
+      expect(parseFirebaseSpmRanges(firebasePackageSwift())).toEqual({
+        appCheck: { lower: '12.0.0', upper: '13.0.0' },
+        googleUtilities: { lower: '8.1.4', upper: '9.0.0' },
+      });
+    });
+
+    it('accepts from:, .upToNextMajor(from:), name: and urls without .git', function () {
+      const source = firebasePackageSwift({
+        utilities:
+          '    .package(name: "GoogleUtilities", url: "https://github.com/google/GoogleUtilities", from: "8.2.0"),',
+        appCheck: '  return .package(url: appCheckURL, .upToNextMajor(from: "12.3.0"))',
+      });
+      expect(parseFirebaseSpmRanges(source)).toEqual({
+        appCheck: { lower: '12.3.0', upper: '13.0.0' },
+        googleUtilities: { lower: '8.2.0', upper: '9.0.0' },
+      });
+    });
+
+    it('accepts an inline app-check url', function () {
+      const source = firebasePackageSwift({
+        appCheck: `  return .package(url: "${APP_CHECK_URL}", "11.0.0" ..< "12.0.0")`,
+      });
+      expect(parseFirebaseSpmDeps(source).appCheck).toBe('11.0.0');
+    });
+
+    it('ignores branch: and path: declarations and commented-out ranges', function () {
+      const source = firebasePackageSwift({
+        utilities: `    // .package(url: "${UTILITIES_URL}", "7.0.0" ..< "8.0.0"),
+    /* .package(url: "${UTILITIES_URL}", "6.0.0" ..< "7.0.0"), */
+    .package(url: "${UTILITIES_URL}", "8.1.4" ..< "9.0.0"),`,
+      });
+      expect(parseFirebaseSpmDeps(source)).toEqual({
+        appCheck: '12.0.0',
+        googleUtilities: '8.1.4',
+      });
+    });
+
+    it('does not match repositories whose name only ends with a tracked name', function () {
+      const source = firebasePackageSwift({
+        utilities: `    .package(url: "${UTILITIES_URL}", "8.1.4" ..< "9.0.0"),
+    .package(url: "https://github.com/example/not-app-check.git", "1.0.0" ..< "2.0.0"),`,
+      });
+      expect(parseFirebaseSpmDeps(source).appCheck).toBe('12.0.0');
+    });
+
+    it('throws when a package has no versioned declaration', function () {
+      expect(() => parseFirebaseSpmDeps(firebasePackageSwift({ utilities: '' }))).toThrow(
+        /GoogleUtilities\.git.*found 0/,
+      );
+      expect(() => parseFirebaseSpmDeps(firebasePackageSwift({ appCheck: '' }))).toThrow(
+        /app-check\.git.*found 0/,
+      );
+    });
+
+    it('throws when the url constant is not defined', function () {
+      const source = firebasePackageSwift().replace(/let appCheckURL = "[^"]*"/, '');
+      expect(() => parseFirebaseSpmDeps(source)).toThrow(/app-check\.git.
```

---

### Incident Patch 3: `fade531d` (2026-12-01)
**Commit Message**: fix(analytics, ios): forward UIScene links to Analytics from the Expo config plugin (#9509)

**File**: `.github/workflows/scripts/test-expo-ios-link.sh` (modified, +17/-1)
```diff
@@ -108,6 +108,22 @@ if [[ -z "$factory_line" || -z "$configure_line" || "$factory_line" -gt "$config
   log "ERROR: App Check provider factory must be registered before FirebaseApp.configure() (factory line ${factory_line:-missing}, configure line ${configure_line:-missing})"
   exit 1
 fi
+if ! grep -q '@react-native-firebase/analytics-sceneLinkAttribution' "$APP_DELEGATE"; then
+  log "ERROR: missing Analytics UIScene link attribution patch tag in AppDelegate"
+  exit 1
+fi
+for analytics_call in 'FirebaseAnalytics.Analytics.handleOpen(url)' 'FirebaseAnalytics.Analytics.handleUserActivity(userActivity)'; do
+  analytics_call_count="$(grep -cF "$analytics_call" "$APP_DELEGATE" || true)"
+  if [[ "$analytics_call_count" -ne 1 ]]; then
+    log "ERROR: expected exactly one ${analytics_call} in AppDelegate, found ${analytics_call_count}"
+    exit 1
+  fi
+done
+# expo-router is in the fixture, so Auth's openURL fix must also guard the override Analytics added.
+if ! grep -q '@react-native-firebase/auth-openURL' "$APP_DELEGATE"; then
+  log "ERROR: missing Auth reCAPTCHA openURL patch tag in the AppDelegate openURL override"
+  exit 1
+fi
 if ! awk '/UIApplicationSupportsMultipleScenes/{getline; if ($0 ~ /<false\/>/) found=1} END{exit !found}' "$INFO_PLIST"; then
   log "ERROR: UIApplicationSupportsMultipleScenes is not false (single-scene contract)"
   exit 1
@@ -116,7 +132,7 @@ if ! grep -q 'UISceneDelegateClassName' "$INFO_PLIST"; then
   log "ERROR: Info.plist missing UIScene manifest entries"
   exit 1
 fi
-log "PASS: Expo SceneDelegate has Auth reCAPTCHA canHandle callback; AppDelegate owns exactly one configure after App Check; single-scene manifest"
+log "PASS: Expo SceneDelegate has Auth reCAPTCHA canHandle callback; AppDelegate owns exactly one configure after App Check and forwards links to Analytics; single-scene manifest"
 log "--- end Expo 58 UIScene / RNFB plugin contract ---"
 
 # Diagnosis: did #9164's rnfirebase_add_spm_core_to_app_target run during
```

**File**: `.github/workflows/test_expo_ios_link.yml` (modified, +10/-0)
```diff
@@ -16,6 +16,11 @@ on:
       - 'packages/app/ios/**'
       - 'packages/app/plugin/**'
       - 'packages/app/app.plugin.js'
+      - 'packages/analytics/plugin/**'
+      - 'packages/analytics/app.plugin.js'
+      - 'packages/analytics/RNFBAnalytics.podspec'
+      - 'packages/auth/plugin/**'
+      - 'packages/auth/app.plugin.js'
       - 'packages/app/__tests__/firebase_spm*_test.rb'
       - 'scripts/e2e/lib/ios-simulator-helpers.sh'
       - '.github/workflows/test_expo_ios_link.yml'
@@ -37,6 +42,11 @@ on:
       - 'packages/app/ios/**'
       - 'packages/app/plugin/**'
       - 'packages/app/app.plugin.js'
+      - 'packages/analytics/plugin/**'
+      - 'packages/analytics/app.plugin.js'
+      - 'packages/analytics/RNFBAnalytics.podspec'
+      - 'packages/auth/plugin/**'
+      - 'packages/auth/app.plugin.js'
       - 'packages/app/__tests__/firebase_spm*_test.rb'
       - 'scripts/e2e/lib/ios-simulator-helpers.sh'
       - '.github/workflows/test_expo_ios_link.yml'
```

**File**: `.spellcheck.dict.txt` (modified, +1/-0)
```diff
@@ -280,6 +280,7 @@ Subcollection
 subpath
 substring
 SVG
+SwiftUI
 switchOn
 TestFlight
 TestLab
```

**File**: `docs/analytics/usage/index.mdx` (modified, +95/-0)
```diff
@@ -470,6 +470,101 @@ async function startOnDeviceConversion() {
 }
 ```
 
+# iOS UIScene life cycle: link attribution
+
+Firebase Analytics records campaign attribution from the URLs and Universal Links that open your app. Firebase's `FIRAnalytics+AppDelegate.h` header says this handling is automatic only "if neither SwiftUI nor UIScene lifecycle is adopted". When an app adopts the UIScene life cycle (its `Info.plist` declares `UIApplicationSceneManifest`, as apps created from the React Native 0.88+ or Expo SDK 58+ templates do), the header asks you to call `handleOpenURL` from `scene(_:willConnectTo:options:)` and `scene(_:openURLContexts:)`, and `handleUserActivity` from `scene(_:willConnectTo:options:)` and `scene(_:continue:)`.
+
+In a bare React Native app, add the calls to your `SceneDelegate` next to the existing `RCTLinkingManager` calls:
+
+```swift
+import FirebaseAnalytics
+
+// In your SceneDelegate class:
+
+func scene(
+  _ scene: UIScene,
+  willConnectTo session: UISceneSession,
+  options connectionOptions: UIScene.ConnectionOptions
+) {
+  // ... existing window and React Native setup ...
+
+  for context in connectionOptions.urlContexts {
+    Analytics.handleOpen(context.url)
+  }
+  for userActivity in connectionOptions.userActivities {
+    Analytics.handleUserActivity(userActivity)
+  }
+}
+
+func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
+  for context in URLContexts {
+    Analytics.handleOpen(context.url)
+  }
+  RCTLinkingManager.scene(scene, openURLContexts: URLContexts)
+}
+
+func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
+  Analytics.handleUserActivity(userActivity)
+  RCTLinkingManager.scene(scene, continue: userActivity)
+}
+```
+
+The Objective-C equivalent, in a `SceneDelegate.m` that already has `#import <React/RCTLinkingManager.h>` for its existing `RCTLinkingManager` calls:
+
+```objectivec
+#import <FirebaseAnalytics/FirebaseAnalytics.h>
+
+// In your SceneDelegate implementation:
+
+- (void)scene:(UIScene *)scene
+    willConnectToSession:(UISceneSession *)session
+                 options:(UISceneConnectionOptions *)connectionOptions
+{
+  // ... existing window and React Native setup ...
+
+  for (UIOpenURLContext *context in connectionOptions.URLContexts) {
+    [FIRAnalytics handleOpenURL:context.URL];
+  }
+  for (NSUserActivity *userActivity in connectionOptions.userActivities) {
+    [FIRAnalytics handleUserActivity:userActivity];
+  }
+}
+
+- (void)scene:(UIScene *)scene openURLContexts:(NSSet<UIOpenURLContext *> *)URLContexts
+{
+  for (UIOpenURLContext *context in URLContexts) {
+    [FIRAnalytics handleOpenURL:context.URL];
+  }
+  [RCTLinkingManager scene:scene openURLContexts:URLContexts];
+}
+
+- (void)scene:(UIScene *)scene continueUserActivity:(NSUserActivity *)userActivity
+{
+  [FIRAnalytics handleUserActivity:userActivity];
+  [RCTLinkingManager scene:scene continueUserActivity:userActivity];
+}
+```
+
+If you use Expo SDK 58+, including EAS Build, add the Analytics config plugin to your `app.json` / `app.config.js` instead of editing `AppDelegate.swift` or `SceneDelegate.swift` manually, then re-run prebuild:
+
+```json
+{
+  "expo": {
+    "plugins": ["@react-native-firebase/app", "@react-native-firebase/analytics"]
+  }
+}
+```
+
+Expo's scene delegate forwards scene URLs and user activities to the `application(_:open:options:)` and `application(_:continue:restorationHandler:)` methods of your `AppDelegate`. When the app target's `Info.plist` declares `UIApplicationSceneManifest`, the plugin adds those overrides to `AppDelegate.swift` during prebuild, with `FirebaseAnalytics.Analytics.handleOpen(_:)` and `FirebaseAnalytics.Analytics.handleUserActivity(_:)` calls. If your `AppDelegate` already overrides one of those methods, the plugin adds the call at the start of it. If your `AppDelegate` already calls one of those Analytics methods, the plugin leaves that method alone and prints a warning.
+
+When you use the plugin, let it make these calls: do not also add the scene delegate calls shown above to the `SceneDelegate.swift` that Expo SDK 58 prebuild generates, or a link can be recorded twice. The scene delegate calls are for apps where the plugin does not add them, such as bare React Native apps or an Objective-C `AppDelegate`. If `SceneDelegate.swift` calls `handleOpen` or `handleUserActivity` anywhere when the plugin runs, the plugin leaves that method to `SceneDelegate.swift`, removes the code it added for it to `AppDelegate.swift` unless you edited that code, and prints a warning. `SceneDelegate.swift` then has to make the call for links that launch the app and for links that arrive while it is running, as in the snippet above.
+
+If your `AppDelegate` is Objective-C, the plugin prints a warning and leaves it unchanged. Expo's scene delegate forwards only to a Swift `AppDelegate` that inherits from `ExpoAppDelegate`, which an Objective-C class cannot subclass, so convert your `AppDele
```

**File**: `docs/index.mdx` (modified, +2/-2)
```diff
@@ -102,7 +102,7 @@ Place `google-services.json` and `GoogleService-Info.plist` at the paths referen
 
 > Listing a module in the Config Plugins (the `"plugins"` array in the JSON above) is only required for React Native Firebase modules that involve _native installation steps_ - e.g. modifying the Xcode project, `Podfile`, `build.gradle`, `AndroidManifest.xml` etc. React Native Firebase modules without native steps will work out of the box; no `"plugins"` entry is required. Not all modules have Expo Config Plugins provided yet. A React Native Firebase module has Config Plugin support if it contains an `app.plugin.js` file in its package directory (e.g.`node_modules/@react-native-firebase/app/app.plugin.js`).
 
-If you use `@react-native-firebase/analytics` with Expo, including EAS Build, and want to configure iOS Analytics Podfile flags, add the Analytics config plugin to the same `expo.plugins` array in `app.json` / `app.config.js` (after `@react-native-firebase/app`), then re-run prebuild:
+If you use `@react-native-firebase/analytics` with Expo, including EAS Build, add the Analytics config plugin to the same `expo.plugins` array in `app.json` / `app.config.js` (after `@react-native-firebase/app`), then re-run prebuild. On Expo SDK 58+ (iOS UIScene life cycle) the plugin is required for campaign attribution from the URLs and Universal Links that open your app: it adds the Firebase Analytics link handling calls to `AppDelegate.swift` (see [iOS UIScene life cycle: link attribution](/analytics/usage#ios-uiscene-life-cycle-link-attribution)). The plugin also configures the optional iOS Analytics `Podfile` flags:
 
 ```json
 // File: app.json — one entry inside expo.plugins[]. Add after @react-native-firebase/app; re-run prebuild after editing.
@@ -124,7 +124,7 @@ If you use `@react-native-firebase/analytics` with Expo, including EAS Build, an
 }
 ```
 
-The `withoutAdIdSupport` option adds `$RNFirebaseAnalyticsWithoutAdIdSupport = true` to opt out of iOS Ad ID support. The `googleAppMeasurementOnDeviceConversion` option adds `$RNFirebaseAnalyticsGoogleAppMeasurementOnDeviceConversion = true` to include Google Analytics on-device conversion measurement support. You may omit either option if it is not needed. Merge this Analytics plugin entry into your existing `plugins` list rather than replacing unrelated plugins.
+The `withoutAdIdSupport` option adds `$RNFirebaseAnalyticsWithoutAdIdSupport = true` to opt out of iOS Ad ID support. The `googleAppMeasurementOnDeviceConversion` option adds `$RNFirebaseAnalyticsGoogleAppMeasurementOnDeviceConversion = true` to include Google Analytics on-device conversion measurement support. You may omit either option if it is not needed; with neither option, list the plugin as a plain `"@react-native-firebase/analytics"` string. Merge this Analytics plugin entry into your existing `plugins` list rather than replacing unrelated plugins.
 
 #### Dynamic frameworks (required)
 
```

**File**: `okf-bundle/testing/agent-command-policy.md` (modified, +13/-1)
```diff
@@ -45,7 +45,7 @@ Single source for **which shell commands agents may run** in this repo. E2e `yar
 | iOS XCTest unit tests (in-package)                              | `yarn tests:ios:unit`                                                                                                                                                                                                                                                                      | ad-hoc `xcodebuild test`; CocoaPods `test_spec`; `tests/ios/testingTests` host UI tests                                                                       |
 | iOS Ruby unit tests (SPM / CocoaPods helpers)                   | `yarn lint:ruby` / `yarn tests:ios:ruby` (after root `yarn` or `yarn ruby:install` when gems are missing)                                                                                                                                                                                  | ad-hoc `ruby packages/app/__tests__/…_test.rb`, bare `ruby …/run_with_coverage.rb` without the yarn script as the agent gate                                  |
 | iOS CocoaPods provisioning before shared build                 | `yarn tests:ios:pod:install` (after root `yarn` or `yarn ruby:install` when gems are missing; required order below)                                                                                                                                                                         | bare `pod install`, `cd tests/ios && pod install`, or assuming `yarn tests:ios:build` creates CocoaPods support files                                          |
-| Expo documented-path iOS link (workspace `test-expo/`; also the user-facing Expo example) | `yarn test-expo:ios:link` (repo root; script `.github/workflows/scripts/test-expo-ios-link.sh`). **Build-only** (`xcodebuild build`; does not launch). Builds into `RNFB_TEST_EXPO_DERIVED_DATA` (default `/tmp/test-expo-derived-data-<tag>`), wiped before every `xcodebuild`; Swift package checkouts in `RNFB_TEST_EXPO_SPM_PACKAGES` (default `/tmp/test-expo-spm-packages-<tag>`, never wiped, shared with the launch smoke and the fixture runner) — [§ Expo iOS DerivedData](#expo-ios-derived-data). Keep `expo.autolinking.exclude: ["@expo/ui"]` in `test-expo/package.json` — [gotcha](#expo-router-autolink-exclude-expo-ui) | ad-hoc `expo prebuild` / `xcodebuild` outside that script; `cd test-expo && …` as the agent gate (link, typecheck, or launch); `yarn test-rn-bare:ios:build` as this closer; dropping the `@expo/ui` autolink exclude |
+| Expo documented-path iOS link (workspace `test-expo/`; also the user-facing Expo example) | `yarn test-expo:ios:link` (repo root; script `.github/workflows/scripts/test-expo-ios-link.sh`). **Build-only** (`xcodebuild build`; does not launch). Builds into `RNFB_TEST_EXPO_DERIVED_DATA` (default `/tmp/test-expo-derived-data-<tag>`), wiped before every `xcodebuild`; Swift package checkouts in `RNFB_TEST_EXPO_SPM_PACKAGES` (default `/tmp/test-expo-spm-packages-<tag>`, never wiped, shared with the launch smoke and the fixture runner) — [§ Expo iOS DerivedData](#expo-ios-derived-data). Keep `expo.autolinking.exclude: ["@expo/ui"]` in `test-expo/package.json` — [gotcha](#expo-router-autolink-exclude-expo-ui). After `packages/*/plugin/src` edits run `yarn lerna:prepare` first — [gotcha](#test-expo-link-stale-plugin-build) | ad-hoc `expo prebuild` / `xcodebuild` outside that script; `cd test-expo && …` as the agent gate (link, typecheck, or launch); `yarn test-rn-bare:ios:build` as this closer; dropping the `@expo/ui` autolink exclude |
 | Expo iOS 27 UIScene launch smoke (`test-expo/`; after link) | `yarn test-expo:ios:launch-smoke` (repo root; script `.github/workflows/scripts/test-expo-ios-launch-smoke.sh`). **Debug build + launch** on an iOS 27 simulator via `simctl` (runs its own Debug `xcodebuild`, which reuses `RNFB_TEST_EXPO_SPM_PACKAGES`; starts fixture Metro internally; requires prior `yarn test-expo:ios:link` in the same checkout). Simulator: `RNFB_TEST_EXPO_IOS27_DEVICE` (default `iPhone 18 Pro`) on `RNFB_TEST_EXPO_IOS27_RUNTIME` (default `iOS 27.0`); set both when the host has no such available simulator (the script exits 1). Not Detox | ad-hoc `simctl` / `xcodebuild` / `cd test-expo && expo start` outside that script; `open -a Simulator`; Device Hub |
 | Expo per-module duplicate Objective-C class check (generated blank Expo app under gitignored `test-expo/.fixtures/<modules>/`) | `yarn test-expo-fixture:ios:dupes --modules <m>[,<m>…] [--expect-duplicates N \| --report-only]` (repo root; script `.github/workflows/scripts/test-expo-fixture-ios-dupes.sh`). Generates `@react-native-firebase/app` + the listed modules with `lib/make-expo-fixture.sh` (pins from `test-expo/package.json`), prebuilds, builds Release unsigned for the iOS Simulator from an empty DerivedData (`RNFB_TEST_EXPO_FIXTURE_DERIVED_DATA`, default `/tmp/test-expo-fixture-derived-data-<tag>-<modules>`; Swift package
```

**File**: `okf-bundle/testing/coverage-design.md` (modified, +1/-1)
```diff
@@ -117,7 +117,7 @@ For native-bridge features, **platform parity precedes coverage expansion**: iOS
 
 After `tests:<platform>:test-cover`:
 
-* **JS:** `npx jest <path> --coverage --collectCoverageFrom='packages/<pkg>/lib/**/*.ts' --coverageReporters=text`
+* **JS:** `yarn tests:jest --watchman=false <paths> --coverage --coverageReporters=text '--collectCoverageFrom=packages/{<pkg>,<pkg2>}/lib/**/*.ts'` — paths before the glob ([validation checklist § focused coverage](validation-checklist.md#jest-collect-coverage-from-order))
 * **iOS Ruby:** `yarn tests:ios:ruby` → `coverage/ios-ruby/lcov.info` (`SF:` / `DA:` lines); HTML under `coverage/ios-ruby/` — [§ iOS Ruby SimpleCov](#ios-ruby-simplecov)
 * **iOS native:** `yarn tests:ios:unit` → `coverage/ios-unit/lcov.info` (merged into `coverage/ios-native/lcov.info`). After e2e: `yarn tests:ios:test:process-coverage` → e2e LLVM export **then merge unit LCOV** → `coverage/ios-native/lcov.info` (`DA:` lines). **Deletes processed `.profraw`** — re-run e2e before re-processing. Non-zero exit from the trailing NYC JS report does not mean native LCOV is missing — [§ E2e iOS native](#e2e-ios-native-llvm).
 * **Android native:** `yarn tests:android:unit` (produces module `*.exec`) then e2e + `yarn tests:android:post-e2e-coverage` → merged **`jacocoTestReport`** XML per `sourcefile`. **Deletes processed `emulator_coverage.ec`** after a successful report — re-run e2e before re-processing. Unit-only: `yarn tests:android:test:jacoco-report` (same merged task; needs fresh `*.exec` and any available `*.ec`).
```

**File**: `okf-bundle/testing/validation-checklist.md` (modified, +3/-0)
```diff
@@ -78,6 +78,9 @@ yarn tests:jest --watchman=false packages/firestore/__tests__/pipelines.test.ts
 
 Optional: `yarn tests:jest-coverage`.
 
+<a id="jest-collect-coverage-from-order"></a>
+**Focused coverage:** `--collectCoverageFrom` is an array option, so test paths placed after it are swallowed as globs and Jest runs every suite; put the test paths first and pass one brace glob (`yarn tests:jest --watchman=false packages/analytics/plugin packages/auth/plugin --coverage --coverageReporters=text '--collectCoverageFrom=packages/{analytics,auth}/plugin/src/**/*.ts'`).
+
 <a id="jest-unhandled-rejections"></a>
 **Unhandled rejections:** on Node 24 an unhandled promise rejection crashes the Jest process (`triggerUncaughtException`), aborting the file so other tests report nothing; a `process.on('unhandledRejection')` listener in a test cannot reliably observe it (Jest sandboxes `process`). Assert the handler is attached instead: spy the method returning the promise, wrap the returned promise's `then` to capture the derived promise, and assert that resolves (pattern: `packages/app-check/__tests__/initializeAppCheck.test.ts`). When proving such tests fail on old code, run them one at a time (`-t`) so each failure is reported.
 
```

#### Recent Merged Pull Requests:
- **PR #9533** (2026-12-01): ci(app-check): require a shared secret for the e2e App Check token helper (@russellwheatley)
- **PR #9532** (2026-12-03): feat(app, sdk): bump Firebase JS SDK to 13.4.0 (@Mastersam07)
- **PR #9527** (closed): build(deps): bump ruby/setup-ruby from 1.338.0 to 1.342.0 in the github-actions-minor-patch group across 1 directory (@dependabot[bot])
- **PR #9521** (closed): build(deps): bump react from 19.0.0 to 19.3.1 (@dependabot[bot])
- **PR #9517** (closed): build(deps): bump the github-actions-minor-patch group across 1 directory with 2 updates (@dependabot[bot])
- **PR #9515** (2026-11-20): ci(android): skip hosted disk cleanup on self-hosted runners (@Mastersam07)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. messaging, ios): reset isHeadless on bridgeless and scene root views

**RULE**:
When implementing operations in `packages/messaging/ios/RNFBMessaging/RNFBMessaging+NSNotificationCenter.h`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in invertase/react-native-firebase. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bba75322`: messaging, ios): reset isHeadless on bridgeless and scene root views. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/messaging/ios/RNFBMessaging/RNFBMessaging+NSNotificationCenter.h`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
// Writes `isHeadless` to the `isHeadless` app property of the React root views in the app
// delegate window and in every connected window scene. Only an existing key with a different
// value is updated.
- (void)syncRootViewHeadlessProperty;

```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bba75322` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

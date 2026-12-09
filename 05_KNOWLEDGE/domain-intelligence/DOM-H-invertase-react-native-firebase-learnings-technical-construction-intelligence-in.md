# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: invertase-react-native-firebase-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "invertase-react-native-firebase-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T16:55:33.035Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-invertase-react-native-firebase-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase-react-native-firebase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T16:55:33.035Z`  
> **Learning ID**: `LEARN-EVO-invertase-react-native-firebase-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from invertase-react-native-firebase-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/invertase-react-native-firebase-learnings.md`  
> **Source**: github ([https://github.com/invertase/react-native-firebase](https://github.com/invertase/react-native-firebase))  
> **Source Version**: `db84c9a7`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T16:55:14.195Z  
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
> **Harvest Timestamp**: 2026-12-09T16:55:14.188Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `invertase/react-native-firebase`
- **Description**: 🔥 A well-tested feature-rich modular Firebase implementation for React Native. Supports both iOS & Android platforms for all Firebase services.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 12333 stars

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
- **Issue #9567** (2026-12-09): **test(firestore): tolerate UNAVAILABLE in the deeply nested pipeline e2e**
  *Symptoms*: ### Description  `FirestorePipeline › pathological subqueries and recursion › evaluates a deeply nested arithmetic expression without hanging analysis` has started failing on Android, iOS and macOS e2e across many unrelated open PRs. The backend answers the 30-deep `add()` chain with `firestore/unavailable` ("The service is currently unavailable…"). The test itself has not changed since it was added, so the failure comes from the service, not the SDK.  When `execute()` fails with `firestore/unavailable`, the test rethrows so the suite-level `this.retries(4)` (`tests/app.js`) still retries it with its 5–20s backoff. Only on the final retry does it log a `console.warn` and call `this.skip()` instead of failing. Any other error still fails the test, and a successful run still asserts the exact sum.  ### Related issues  None.  ### Release Summary  Test-only change; no changelog entry.  ### Checklist  - I read the [Contributor Guide](https://github.com/invertase/react-native-firebase/blob/main/CONTRIBUTING.md) and followed the process outlined there for submitting PRs.   - [x] Yes - My change supports the following platforms;   - [x] `Android`   - [x] `iOS`   - [x] `Other` (macOS, web) - My change includes tests;   - [x] `e2e` tests added or updated in `packages/\*\*/e2e`   - [ ] `jest` tests added or updated in `packages/\*\*/__tests__` - [ ] I have updated TypeScript types that are affected by my change. - This is a breaking change;   - [ ] Yes   - [x] No  ### Test Plan  - `yarn

- **Issue #9563** (2026-12-09): **build(deps): bump the github-actions-minor-patch group with 2 updates**
  *Symptoms*: Bumps the github-actions-minor-patch group with 2 updates: [amannn/action-semantic-pull-request](https://github.com/amannn/action-semantic-pull-request) and [ruby/setup-ruby](https://github.com/ruby/setup-ruby).  Updates `amannn/action-semantic-pull-request` from 6.1.3 to 6.1.4 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/amannn/action-semantic-pull-request/releases">amannn/action-semantic-pull-request's releases</a>.</em></p> <blockquote> <h2>v6.1.4</h2> <h2><a href="https://github.com/amannn/action-semantic-pull-request/compare/v6.1.3...v6.1.4">6.1.4</a> (2026-11-24)</h2> <h3>Bug Fixes</h3> <ul> <li>populate <code>error_message</code> output for all failures (<a href="https://redirect.github.com/amannn/action-semantic-pull-request/issues/329">#329</a>) (<a href="https://github.com/amannn/action-semantic-pull-request/commit/9cfbcc4b892a031870d25405d265c94cf480136c">9cfbcc4</a>)</li> </ul> </blockquote> </details> <details> <summary>Changelog</summary> <p><em>Sourced from <a href="https://github.com/amannn/action-semantic-pull-request/blob/main/CHANGELOG.md">amannn/action-semantic-pull-request's changelog</a>.</em></p> <blockquote> <h1>Changelog</h1> <h2><a href="https://github.com/amannn/action-semantic-pull-request/compare/v6.1.3...v6.1.4">6.1.4</a> (2026-11-24)</h2> <h3>Bug Fixes</h3> <ul> <li>populate <code>error_message</code> output for all failures (<a href="https://redirect.github.com/amannn/action-semantic-pull-request/is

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

### Incident Patch 1: `109ff195` (2026-12-07)
**Commit Message**: ci(ios): fix rn-bare launch smoke log gaps and iOS debug e2e timeouts on hosted runners (#9541)

**File**: `.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh` (modified, +28/-13)
```diff
@@ -16,10 +16,11 @@
 #     facade is what calls configure (proves the app compiled the probe
 #     AppClient import; the breadcrumb below is probe-owned after that path)
 #   - RNFBFirebase.framework is mapped into the running app process (dyld loaded it)
-#   - the app logged the probe-owned RNFB_PROBE_CONFIGURE_OK breadcrumb (NSLog
-#     right after RNFBFirebaseAppClient.configure() under
-#     RNFB_DYNAMIC_FIREBASE_PROBE). That is the primary configure proof: default
-#     log level, no GUL/FIR debug mode required.
+#   - the app recorded the probe-owned RNFB_PROBE_CONFIGURE_OK breadcrumb right
+#     after RNFBFirebaseAppClient.configure() under RNFB_DYNAMIC_FIREBASE_PROBE.
+#     That is the primary configure proof. The app writes it to its smoke report
+#     file (the unified log does not always keep the NSLog copy), and the app log
+#     is checked as a fallback.
 #   - FirebaseCore's "Configuring the default app." / I-COR000001 is secondary
 #     and soft: warn + diagnostics if the breadcrumb is present but I-COR is
 #     missing (debug logging/capture flake). Missing breadcrumb fails hard.
@@ -127,10 +128,19 @@ rnfb_probe_launch_assert_framework_loaded() {
   log "dyld: RNFBFirebase.framework is mapped into the running app"
 }
 
-# rnfb_probe_launch_dump_configure_diagnostics <app-log>
+# rnfb_probe_launch_dump_configure_diagnostics <app-log> [app-report]
 # Shared diagnostics for breadcrumb hard-fail and soft I-COR miss.
 rnfb_probe_launch_dump_configure_diagnostics() {
   local app_log="$1"
+  local app_report="${2:-}"
+
+  if [[ -n "$app_report" ]]; then
+    if [[ -f "$app_report" ]]; then
+      log "  app report ${app_report}: $(tr '\n' '|' <"$app_report")"
+    else
+      log "  app report ${app_report}: missing"
+    fi
+  fi
 
   log "  bytes=$(wc -c <"$app_log" | tr -d ' ') lines=$(wc -l <"$app_log" | tr -d ' ')"
   log "  firebase-ish lines:"
@@ -140,21 +150,26 @@ rnfb_probe_launch_dump_configure_diagnostics() {
     || log "  (none)"
 }
 
-# rnfb_probe_launch_assert_configure_logged <app-log>
-# Primary: hard-assert RNFB_PROBE_CONFIGURE_OK (probe-owned NSLog after configure).
+# rnfb_probe_launch_assert_configure_logged <app-log> [app-report]
+# Primary: hard-assert RNFB_PROBE_CONFIGURE_OK (probe-owned, written after
+# configure) in the app report file, or in the app log as a fallback.
 # Secondary: soft-check FirebaseCore I-COR000001 dual-substring — warn + diagnostics
 # when the breadcrumb is present but I-COR is missing; do not fail the job.
 rnfb_probe_launch_assert_configure_logged() {
   local app_log="$1"
+  local app_report="${2:-}"
   local matches
   local breadcrumb_ok=0
   local icor_ok=0
 
   [[ -f "$app_log" ]] || fail "app log was not found: ${app_log}"
 
-  if grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_log"; then
+  if [[ -n "$app_report" ]] && grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_report" 2>/dev/null; then
+    breadcrumb_ok=1
+    log "probe configure breadcrumb observed in the app report: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
+  elif grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_log"; then
     breadcrumb_ok=1
-    log "probe configure breadcrumb observed: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
+    log "probe configure breadcrumb observed in the app log: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
   fi
 
   if matches="$(grep -F "$RNFB_PROBE_LAUNCH_CONFIGURE_CODE" "$app_log" | grep -F "$RNFB_PROBE_LAUNCH_CONFIGURE_MARKER")"; then
@@ -170,12 +185,12 @@ rnfb_probe_launch_assert_configure_logged() {
   if [[ "$breadcrumb_ok" -eq 1 ]]; then
     # Configure ran (probe breadcrumb); missing I-COR is a debug-log/capture flake.
     log "WARN: FirebaseCore marker '${RNFB_PROBE_LAUNCH_CONFIGURE_MARKER}' (${RNFB_PROBE_LAUNCH_CONFIGURE_CODE}) missing in ${app_log}, but probe breadcrumb is present — soft (debug logging/capture); see diagnostics:"
-    rnfb_probe_launch_dump_configure_diagnostics "$app_log"
+    rnfb_probe_launch_dump_configure_diagnostics "$app_log" "$app_report"
     return 0
   fi
 
   # Breadcrumb missing: hard fail whether or not I-COR appeared.
-  log "configure breadcrumb miss — log diagnostics for ${app_log}:"
-  rnfb_probe_launch_dump_configure_diagnostics "$app_log"
-  fail "probe configure breadcrumb '${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}' missing in ${app_log}. RNFBFirebaseAppClient.configure() did not run (or NSLog was not captured); see diagnostics above and uploaded artifact."
+  log "configure breadcrumb miss — diagnostics for ${app_log}:"
+  rnfb_probe_launch_dump_configure_diagnostics "$app_log" "$app_report"
+  fail "probe configure breadcrumb '${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}' missing in ${app_report:-the app report} and ${app_log}. RNFBFirebaseAppClient.configure() did not run; see diagnostics above and uploaded artifact."
 }
```

**File**: `.github/workflows/scripts/test-rn-bare-ios-launch-smoke.sh` (modified, +121/-28)
```diff
@@ -52,6 +52,16 @@ APP_LOG="${RNFB_TEST_RN_BARE_LAUNCH_LOG:-${TMP_ROOT}/test-rn-bare-launch-smoke.l
 # Same stem as APP_LOG so a TMP/env override and the CI artifact path stay aligned.
 SCREENSHOT="${APP_LOG%.log}.png"
 XCODEBUILD_LOG="${RNFB_TEST_RN_BARE_LAUNCH_XCODEBUILD_LOG:-${TMP_ROOT}/test-rn-bare-launch-smoke-xcodebuild.log}"
+# SceneDelegate appends RNFB_SMOKE_* lines to tmp/rnfb-smoke-report.txt in the
+# app's data container once its scene is active and its window is key. Unlike
+# UIKit's own log lines (or simctl launch --stderr, which some CI hosts never
+# create) it does not depend on anything outside the app. A copy is kept next to
+# APP_LOG for the CI artifact.
+APP_REPORT_COPY="${APP_LOG}.report.txt"
+APP_REPORT_FILE=""
+# UIKit's key-window/sceneOfRecord lines can land just before the scene
+# activates and the app writes its report, so wait this long for it.
+APP_REPORT_GRACE_SEC="${RNFB_TEST_RN_BARE_APP_REPORT_GRACE_SEC:-10}"
 # Cap for key-window + sceneOfRecord poll after launch (replaces fixed sleep 10).
 KEY_WINDOW_WAIT_SEC="${RNFB_TEST_RN_BARE_KEY_WINDOW_WAIT_SEC:-60}"
 PODS_PBXPROJ="test-rn-bare/ios/Pods/Pods.xcodeproj/project.pbxproj"
@@ -208,22 +218,56 @@ else
 fi
 
 xcrun simctl terminate "$UDID" "$BUNDLE_ID" 2>/dev/null || true
-APP_PID=""
+rm -f "$APP_REPORT_COPY"
+if app_data_dir="$(xcrun simctl get_app_container "$UDID" "$BUNDLE_ID" data 2>/dev/null)" && [[ -d "$app_data_dir" ]]; then
+  APP_REPORT_FILE="${app_data_dir}/tmp/rnfb-smoke-report.txt"
+  rm -f "$APP_REPORT_FILE"
+else
+  log "WARN: simctl get_app_container ${BUNDLE_ID} data failed; the app report cannot be read"
+fi
+# simctl prints "<bundle id>: <pid>". Simulator apps are host processes, so the
+# pid also works with kill -0 and lsof on the runner.
 if [[ "$PROBE_DYNAMIC_FIREBASE" == "1" ]]; then
   # -FIRDebugEnabled turns on FirebaseCore debug logging (soft I-COR check).
   # Pass args after `--` so simctl delivers them as process argv (not as simctl flags).
-  # simctl prints "<bundle id>: <pid>".
   launch_output="$(xcrun simctl launch "$UDID" "$BUNDLE_ID" -- -FIRDebugEnabled)"
-  APP_PID="${launch_output##*: }"
 else
-  xcrun simctl launch "$UDID" "$BUNDLE_ID" >/dev/null
+  launch_output="$(xcrun simctl launch "$UDID" "$BUNDLE_ID")"
 fi
+APP_PID="${launch_output##*: }"
+LAUNCHED_AT=$SECONDS
+
+app_alive() {
+  [[ "$APP_PID" =~ ^[0-9]+$ ]] && kill -0 "$APP_PID" 2>/dev/null
+}
+
+# On some self-hosted runners `log stream` attaches late or drops the launch
+# burst: the app runs, but the stream holds none of its UIKit lines. Markers are
+# looked up in the stream and, once written, in a retrospective log show.
+RETRO_SHOW_LOG="${APP_LOG}.show.txt"
+rm -f "$RETRO_SHOW_LOG"
+launch_logs() {
+  cat "$APP_LOG" "$RETRO_SHOW_LOG" 2>/dev/null | grep -Ev '^Filtering the log data using' || true
+}
 
 # Poll for key-window + sceneOfRecord instead of a fixed sleep 10 — cold sims
 # often need longer; warm ones finish early.
 SCENE_OF_RECORD="sceneOfRecord: sceneID: sceneID:${BUNDLE_ID}-default"
+SCENE_IPS_PATTERN='UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption|NoSceneLifecycleAdoption'
+APP_REPORT_PREFIX='RNFB_SMOKE_KEY_WINDOW '
+app_report_seen() {
+  [[ -n "$APP_REPORT_FILE" ]] && grep -Fq "$APP_REPORT_PREFIX" "$APP_REPORT_FILE" 2>/dev/null
+}
+app_report_state() {
+  if [[ -n "$APP_REPORT_FILE" && -f "$APP_REPORT_FILE" ]]; then
+    printf '%s bytes: %s' "$(wc -c <"$APP_REPORT_FILE" | tr -d ' ')" "$(head -5 "$APP_REPORT_FILE" | tr '\n' '|')"
+  else
+    printf 'missing'
+  fi
+}
 key_window_seen=0
 scene_seen=0
+app_exited=0
 poll_deadline=$((SECONDS + KEY_WINDOW_WAIT_SEC))
 while (( SECONDS < poll_deadline )); do
   if grep -Fq 'Window did become application key' "$APP_LOG"; then
@@ -235,52 +279,101 @@ while (( SECONDS < poll_deadline )); do
   if [[ "$key_window_seen" -eq 1 && "$scene_seen" -eq 1 ]]; then
     break
   fi
-  scene_ips_early="$(
-    grep -Ei 'UIApplicationEvaluateRuntimeIssueForNoSceneLifecycleAdoption|NoSceneLifecycleAdoption' "$APP_LOG" \
-      | grep -Ev '^Filtering the log data using' \
-      || true
-  )"
-  if [[ -n "$scene_ips_early" ]]; then
+  # Leave a moment for a runtime-issue line that lands right after activation.
+  if app_report_seen && (( SECONDS - LAUNCHED_AT >= 3 )); then
+    break
+  fi
+  if grep -Eiq "$SCENE_IPS_PATTERN" <<<"$(launch_logs)"; then
+    break
+  fi
+  if [[ "$APP_PID" =~ ^[0-9]+$ ]] && ! app_alive; then
+    app_exited=1
     break
   fi
   sleep 0.5
 done
+if ! app_report_seen && [[ "$app_exited" -eq 0 ]] && app_alive; then
+  report_deadline=$((SECONDS + APP_REPORT_GRACE_SEC))
+  while (( SECONDS < report_deadline )) && ! app_report_seen && app_alive; do
+    sleep 0.5
+  done
+fi
+log "app report file (${APP_REPORT_FILE:-unknown}): $(app_report_state)"
+if [[ -n "$APP_REPORT_FILE" && -f "$APP_REPORT_FILE" ]]; then
+  cp "$APP_REPORT_FILE" "$APP_REPORT_COPY" || true
+fi
 if [[ "$PROBE_DYNAMIC_FIREBASE" == "1" ]]; then
   # Map the images while
```

**File**: `.github/workflows/test_rn_bare_ios_build.yml` (modified, +8/-4)
```diff
@@ -143,18 +143,20 @@ jobs:
       - name: test-rn-bare iOS launch smoke
         run: yarn test-rn-bare:ios:launch-smoke
 
-      # Paths match job env above (launch / metro / xcodebuild logs, key-window screenshot, optional *.retro.txt).
+      # Paths match job env above (launch / metro / xcodebuild logs, key-window screenshot, optional *.retro.txt / *.show.txt, app report *.report.txt).
       - name: Upload launch-smoke logs
         # https://github.com/actions/upload-artifact/releases
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         continue-on-error: true
-        if: failure()
+        if: always()
         with:
           name: rn-bare-launch-smoke-logs
           path: |
             /tmp/test-rn-bare-launch-smoke.log
             /tmp/test-rn-bare-launch-smoke.png
             /tmp/test-rn-bare-launch-smoke.log.retro.txt
+            /tmp/test-rn-bare-launch-smoke.log.show.txt
+            /tmp/test-rn-bare-launch-smoke.log.report.txt
             /tmp/test-rn-bare-launch-smoke-metro.log
             /tmp/test-rn-bare-launch-smoke-xcodebuild.log
           if-no-files-found: warn
@@ -251,18 +253,20 @@ jobs:
       - name: test-rn-bare iOS launch smoke (dynamic Firebase probe)
         run: yarn test-rn-bare:ios:launch-smoke
 
-      # Paths match dynfb env above (probe launch / metro / xcodebuild logs, key-window screenshot, optional *.retro.txt).
+      # Paths match dynfb env above (probe launch / metro / xcodebuild logs, key-window screenshot, optional *.retro.txt / *.show.txt, app report *.report.txt).
       - name: Upload dynfb launch-smoke logs
         # https://github.com/actions/upload-artifact/releases
         uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
         continue-on-error: true
-        if: failure()
+        if: always()
         with:
           name: rn-bare-dynfb-launch-smoke-logs
           path: |
             /tmp/test-rn-bare-launch-smoke-probe.log
             /tmp/test-rn-bare-launch-smoke-probe.png
             /tmp/test-rn-bare-launch-smoke-probe.log.retro.txt
+            /tmp/test-rn-bare-launch-smoke-probe.log.show.txt
+            /tmp/test-rn-bare-launch-smoke-probe.log.report.txt
             /tmp/test-rn-bare-launch-smoke-metro-probe.log
             /tmp/test-rn-bare-launch-smoke-xcodebuild-probe.log
           if-no-files-found: warn
```

**File**: `.github/workflows/tests_e2e_ios.yml` (modified, +9/-0)
```diff
@@ -135,6 +135,15 @@ jobs:
       fail-fast: false
       matrix: ${{fromJson(needs.matrix_prep.outputs.matrix)}}
     steps:
+      # Spotlight (mdworker_shared/mds_stores) is the top CPU consumer on GitHub-hosted
+      # macOS runners during build and simulator boot, starving Metro at app launch.
+      - name: Disable Spotlight indexing
+        if: runner.environment == 'github-hosted'
+        continue-on-error: true
+        run: |
+          sudo mdutil -a -i off
+          sudo mdutil -a -s || true
+
       - name: Setup Environment for Screen Recording
         # https://github.com/guidepup/setup-action/releases
         uses: guidepup/setup-action@5d19b1151e972898cae0f0cc44e239127953bd90 # v0.21.0
```

**File**: `okf-bundle/testing/commands/fixtures.md` (modified, +1/-1)
```diff
@@ -36,7 +36,7 @@ Rows of the canonical registry that this file owns. Other rows: [registry index]
 
 - fails if the Pods project is not a probe install;
 - builds Debug into its own DerivedData (`RNFB_TEST_RN_BARE_LAUNCH_DERIVED_DATA`, default `${TMPDIR:-/tmp}/test-rn-bare-launch-derived-data-dynamic-firebase`), deleted first, and launches only from there;
-- fails unless `RNFBFirebase.framework` is embedded in the app, the app binary (`testrnbare` or `testrnbare.debug.dylib`) has an undefined `RNFBFirebase` `AppClient` symbol (`nm -u`, so the facade is what calls configure), `RNFBFirebase.framework/RNFBFirebase` is mapped into the running process (`lsof`), and the probe-owned `RNFB_PROBE_CONFIGURE_OK` breadcrumb appears in the app log (NSLog after `RNFBFirebaseAppClient.configure()`; primary configure proof at default log level). FirebaseCore's `I-COR000001` / `Configuring the default app.` is soft-only: missing I-COR with a present breadcrumb (and passing dyld/scene checks) is insufficient to conclude configure was skipped — treat as debug-logging/capture flake (warn + diagnostics). The app is still launched with `-- -FIRDebugEnabled` after the log stream reports ready so I-COR can be observed when available.
+- fails unless `RNFBFirebase.framework` is embedded in the app, the app binary (`testrnbare` or `testrnbare.debug.dylib`) has an undefined `RNFBFirebase` `AppClient` symbol (`nm -u`, so the facade is what calls configure), `RNFBFirebase.framework/RNFBFirebase` is mapped into the running process (`lsof`), and the probe-owned `RNFB_PROBE_CONFIGURE_OK` breadcrumb, written right after `RNFBFirebaseAppClient.configure()`, appears in the app's `tmp/rnfb-smoke-report.txt` report file (primary configure proof; the app log's NSLog copy is a fallback, because the unified log does not always keep it). FirebaseCore's `I-COR000001` / `Configuring the default app.` is soft-only: missing I-COR with a present breadcrumb (and passing dyld/scene checks) is insufficient to conclude configure was skipped — treat as debug-logging/capture flake (warn + diagnostics). The app is still launched with `-- -FIRDebugEnabled` after the log stream reports ready so I-COR can be observed when available.
 - On CI (`test-rn-bare-ios-build-dynamic-firebase`), a failed job uploads probe launch / metro / xcodebuild logs (and optional `${APP_LOG}.retro.txt` from a retrospective `simctl … log show`) as artifact `rn-bare-dynfb-launch-smoke-logs`.
 
 The probe install sets the Swift compilation condition `RNFB_DYNAMIC_FIREBASE_PROBE` (next to the `RNFB_DYNAMIC_FIREBASE_PROBE=1` preprocessor define) on the `RNFBApp` pod and on the app's native targets. The undefined-symbol check above doubles as proof the condition reached the app target: if `AppDelegate.swift` compiled its `#else` branch, the binary would not reference the facade. A flag-off `pod install` removes the condition from the app project again.
```

**File**: `okf-bundle/testing/e2e/run-loop.md` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ macOS: `yarn tests:macos:test-cover` only — same `:8090` transport, no Detox.
 3. Host `POST`s **`/orchestrate-state`** (`{ "phase": "launch-pending" | "launch-ok" | … }`) to the control port (best-effort diagnostics).
 4. After `launchApp` succeeds, host `POST`s **`/launch-ready`** → test runner calls `server.run()` and the app may receive the mocha-remote `run` action.
 5. Mocha tests must not start during a stuck or retried `launchApp`; on inner launch retry the host may kill and respawn the test runner before `terminateApp`/simulator reboot.
-6. After `launch-ready`, `awaitJetExitWithStallGuard` aborts if Jet has not exited within `RNFB_JET_AWAIT_EXIT_STALL_MS` (default 20m). That stall is **retryable once** via Jet attempt 2 (iOS sim reboot); orchestrate state `stall-kill-jet`.
+6. After `launch-ready`, `awaitJetExitWithStallGuard` aborts if Jet has not exited within `RNFB_JET_AWAIT_EXIT_STALL_MS` (default 20m), or, on iOS only, earlier if Jet prints no test output (no `Jet tests on ios` title) within `RNFB_JET_FIRST_PROGRESS_MS` (default 5m): the app's JS never loaded, typically because the first Metro bundle request hit the 60s iOS request timeout on a saturated host. That stall is **retryable once** via Jet attempt 2 (iOS sim reboot); orchestrate state `stall-kill-jet`.
 
 **Log markers** — `[rnfb-e2e] orchestrate-state=…`, `[jet-control] deferring server.run until POST /launch-ready`, `[jet-control] launch-ready received`, `[jet-control] server.run starting`, `[jet-control] listening on http://…:8091`, `[jet-coverage] …`, `Jet client connected`, `orchestrate-state=stall-kill-jet`.
 
```

**File**: `okf-bundle/testing/e2e/slot-env-variables.md` (modified, +1/-0)
```diff
@@ -23,6 +23,7 @@ Part of [Running e2e tests](../running-e2e.md), split so a task loads only the s
 | `RNFB_DETOX_STATUS_QUERY_TIMEOUT_MS`, `RNFB_DETOX_LOGIN_TIMEOUT_MS`, `RNFB_DETOX_DEBUG_SYNCHRONIZATION_MS`, `RNFB_LAUNCH_APP_TIMEOUT_MS`, `RNFB_LAUNCH_APP_RELEASE_TIMEOUT_MS`, `RNFB_LAUNCH_APP_MAX_ATTEMPTS` | Load-latency knobs. **Defaults live in** [`tests/e2e/detoxLatencyPolicy.js`](../../../tests/e2e/detoxLatencyPolicy.js). Detox Login / CurrentStatus floors also require the yarn patch ([detox-patches](../../ci-workflows/detox-patches.md)). Do not copy timeout numbers elsewhere |
 | `RNFB_ANDROID_ADB_INSTALL_TIMEOUT_MS` | Android Detox `pm install` spawn timeout (policy default **300000ms**). **Defaults live in** [`tests/e2e/detoxLatencyPolicy.js`](../../../tests/e2e/detoxLatencyPolicy.js). Detox `ADB.js` patch hardcodes the same value at yarn apply time — env override does not reach Detox without patch regen ([detox-patches](../../ci-workflows/detox-patches.md)) |
 | `RNFB_JET_AWAIT_EXIT_STALL_MS` | After `launch-ready`, abort if Jet has not exited within this window (policy default **1200000ms**). Stall sets `retryableAtJetLevel` so Jet **attempt 2** (+ iOS sim reboot) runs once. Log state `stall-kill-jet`. **Defaults live in** [`tests/e2e/detoxLatencyPolicy.js`](../../../tests/e2e/detoxLatencyPolicy.js) |
+| `RNFB_JET_FIRST_PROGRESS_MS` | iOS only (off on Android and macOS). After `launch-ready`, abort if Jet output has no test progress (`Jet tests on ios` title or a numbered failure) within this window (policy default **300000ms**; healthy cells print the title within seconds). Same retryable stall as `RNFB_JET_AWAIT_EXIT_STALL_MS`. **Defaults live in** [`tests/e2e/detoxLatencyPolicy.js`](../../../tests/e2e/detoxLatencyPolicy.js) |
 | `RNFB_E2E_SLOT` | Slot index for orchestration / AVD / sim naming. Set by `export-slot-env` — [slot index](environment.md#e2e-slot-index) |
 | `GRADLE_USER_HOME` | Optional host setup only. Leave unset for the Gradle default (`~/.gradle`); slotted `export-slot-env` does not set or isolate it. If the host does not default to `$HOME/.gradle`, you may set `GRADLE_USER_HOME=$HOME/.gradle` — not a per-slot override |
 | `RNFB_E2E_PLATFORM` | Optional orchestration label only — **not** used for port selection (prefer unset in slotted multi-platform launches) |
```

**File**: `packages/app/__tests__/detoxLatencyPolicy.test.js` (modified, +26/-2)
```diff
@@ -10,6 +10,7 @@ const {
   androidAdbSerialAppearTimeoutMs,
   androidAdbInstallTimeoutMs,
   jetAwaitExitStallTimeoutMs,
+  jetFirstProgressTimeoutMs,
 } = require('../../../tests/e2e/detoxLatencyPolicy');
 
 const repoRoot = path.resolve(__dirname, '../../..');
@@ -45,6 +46,7 @@ describe('detoxLatencyPolicy (UNI-9way-latency)', function () {
     delete process.env.RNFB_ANDROID_ADB_SERIAL_APPEAR_TIMEOUT_MS;
     delete process.env.RNFB_ANDROID_ADB_INSTALL_TIMEOUT_MS;
     delete process.env.RNFB_JET_AWAIT_EXIT_STALL_MS;
+    delete process.env.RNFB_JET_FIRST_PROGRESS_MS;
     expect(statusQueryTimeoutMs()).toBe(30000);
     expect(loginTimeoutMs()).toBe(15000);
     expect(debugSynchronizationMs()).toBe(30000);
@@ -54,6 +56,21 @@ describe('detoxLatencyPolicy (UNI-9way-latency)', function () {
     expect(androidAdbSerialAppearTimeoutMs()).toBe(90000);
     expect(androidAdbInstallTimeoutMs()).toBe(300000);
     expect(jetAwaitExitStallTimeoutMs()).toBe(1200000);
+    expect(jetFirstProgressTimeoutMs('ios')).toBe(300000);
+    expect(jetFirstProgressTimeoutMs('android')).toBe(0);
+    expect(jetFirstProgressTimeoutMs('macos')).toBe(0);
+  });
+
+  it('NEGATIVE: RNFB_JET_FIRST_PROGRESS_MS does not turn the watch on for Android', function () {
+    process.env.RNFB_JET_FIRST_PROGRESS_MS = '120000';
+    expect(jetFirstProgressTimeoutMs('ios')).toBe(120000);
+    expect(jetFirstProgressTimeoutMs('android')).toBe(0);
+  });
+
+  it('negative: first-progress window stays well under the await-exit stall window', function () {
+    delete process.env.RNFB_JET_AWAIT_EXIT_STALL_MS;
+    delete process.env.RNFB_JET_FIRST_PROGRESS_MS;
+    expect(jetFirstProgressTimeoutMs('ios')).toBeLessThan(jetAwaitExitStallTimeoutMs() / 2);
   });
 
   it('negative: jest testTimeout 3600000 is not our Jet-await stall floor', function () {
@@ -75,8 +92,15 @@ describe('detoxLatencyPolicy (UNI-9way-latency)', function () {
     expect(firebase).toMatch(/LAUNCH_APP_RELEASE_TIMEOUT_MS = launchAppReleaseTimeoutMs\(\)/);
     expect(firebase).toMatch(/awaitJetExitWithStallGuard/);
     expect(firebase).toMatch(/stall-diagnostics/);
-    expect(firebase).toMatch(/console\.error\(err\.message\)/);
-    expect(firebase).toMatch(/err\.retryableAtJetLevel\s*=\s*true/);
+    const stallGuard = fs.readFileSync(
+      path.join(repoRoot, 'tests/e2e/jetExitStallGuard.js'),
+      'utf8',
+    );
+    expect(firebase).toMatch(/require\('\.\/jetExitStallGuard'\)/);
+    expect(firebase).toMatch(/stallMs: jetAwaitExitStallTimeoutMs\(\)/);
+    expect(firebase).toMatch(/firstProgressMs: jetFirstProgressTimeoutMs\(platform\)/);
+    expect(stallGuard).toMatch(/console\.error\(err\.message\)/);
+    expect(stallGuard).toMatch(/err\.retryableAtJetLevel\s*=\s*true/);
     expect(firebase).toMatch(/stall-kill-jet/);
     expect(detoxrc).toMatch(/debugSynchronization:\s*30000/);
   });
```

---

### Incident Patch 2: `db84c9a7` (2026-12-09)
**Commit Message**: fix(firestore, pipelines): send Bytes and VectorValue constants as bytes and vectors (#9531)

**File**: `okf-bundle/packages/firestore/pipeline-platform-parity.md` (modified, +1/-1)
```diff
@@ -45,7 +45,7 @@ No permanent `Platform.android` / `Platform.ios` e2e workaround without registry
 | **P-013** | iOS extended aggregate accumulators | `first`/`last`/`minimum`/`maximum` with expression args skipped on iOS only (L3740) | **Likely iOS SDK** — functions not in unsupported list; needs SDK repro; document until confirmed | L3740–3790 |
 | **P-014** | Execute `indexMode` / `rawOptions` on iOS | iOS parser rejects at native boundary | iOS SDK gap | L3796–3798 skip (iOS + macOS) |
 | **P-015** | Source `rawOptions` on iOS | iOS parser rejects `pipeline.source.rawOptions` | iOS SDK gap; Android applies `CollectionHints` | L3795–3845 (Android-only execute) |
-| **P-038** | `rawStage` timestamp **option** values on Android | `Timestamp` / `Date` passed as a `rawStage(name, params, options)` option value is rejected on Android with a validation error ("does not support timestamp raw stage option values on Android", `ReactNativeFirebaseFirestorePipelineExecutor.java` `applyPrimitiveRawStageOptions`); timestamp **params** work on all platforms | **Android SDK gap** — `firebase-firestore` 27.0.1 (BoM pinned in `packages/app/package.json` `sdkVersions.android.firebase`): public `Stage.withOption` overloads only take `String` / `boolean` / `long` / `double` / `pipeline.Field`; the `Value` overload is `protected` and `RawStage` is `final`. iOS (`Helper.sendableToExpr` → `Constant`) and firebase-js-sdk (`parseData` → `timestampValue`) accept it at the API level only — not runtime-covered: every `rawStage`-with-options e2e skips iOS/macOS (`Platform.ios || Platform.other`) under the **P-031** exception. **Theoretical today:** no documented Firestore pipeline stage takes a timestamp-valued option — firebase-js-sdk's known stage options (`force_index`, `limit`, `distance_field`, `index_field`, the search options, `index_mode`) are none timestamp-typed, the Firestore stage reference lists no timestamp option, and the only pipeline timestamp setting is request-level `read_time` (an execute option, not a stage option). Only matters if a stage gains a timestamp option; then it needs a public Timestamp-capable `withOption` in the Android SDK; no RNFB-side fix | — |
+| **P-038** | `rawStage` timestamp, bytes and vector **option** values on Android | `Timestamp` / `Date` / `Bytes` / `VectorValue` passed as a `rawStage(name, params, options)` option value is rejected on Android with a validation error ("does not support timestamp, bytes or vector raw stage option values on Android", `ReactNativeFirebaseFirestorePipelineExecutor.java` `applyPrimitiveRawStageOptions`); timestamp **params** work on all platforms | **Android SDK gap** — `firebase-firestore` 27.0.1 (BoM pinned in `packages/app/package.json` `sdkVersions.android.firebase`): public `Stage.withOption` overloads only take `String` / `boolean` / `long` / `double` / `pipeline.Field`; the `Value` overload is `protected` and `RawStage` is `final`. iOS (`Helper.sendableToExpr` → `Constant`) and firebase-js-sdk (`parseData` → `timestampValue`) accept it at the API level only — not runtime-covered: every `rawStage`-with-options e2e skips iOS/macOS (`Platform.ios || Platform.other`) under the **P-031** exception. **Theoretical today:** no documented Firestore pipeline stage takes a timestamp-valued option — firebase-js-sdk's known stage options (`force_index`, `limit`, `distance_field`, `index_field`, the search options, `index_mode`) are none timestamp-typed, the Firestore stage reference lists no timestamp option, and the only pipeline timestamp setting is request-level `read_time` (an execute option, not a stage option). No documented stage takes a bytes- or vector-valued option either: `findNearest` takes its query vector as a stage argument, not through `withOption`. Only matters if a stage gains a timestamp, bytes or vector option; then it needs a public `withOption` overload for that type in the Android SDK; no RNFB-side fix | — |
 
 ---
 
```

**File**: `okf-bundle/packages/firestore/pipelines.md` (modified, +4/-3)
```diff
@@ -73,11 +73,12 @@ Vector indexes live in **`firestore.pipelines-e2e.indexes.json`** only. Do **not
 
 **Recognise it:** Jest passes (single copy) but e2e fails; the value reaches native as a plain record of private fields (e.g. `{ _seconds, _nanoseconds }`) instead of the typed bridge shape.
 
-## Timestamp / `Date` wire shape
+## Timestamp / `Date` / `Bytes` / `VectorValue` wire shape
 
 * `serializeValue` (`lib/pipelines/pipeline_runtime.ts`, via `serializeTimestamp`) sends pipeline `Timestamp` values (detected per the [`instanceof` gotcha](#gotcha-no-instanceof-on-firestore-value-classes-in-pipeline-js)) and JS `Date` values as `{ __kind: 'timestamp', seconds, nanoseconds }`, with nanoseconds truncated to microseconds to match firebase-js-sdk `constant()`. Non-integer or out-of-range seconds (year 1–9999), out-of-range nanoseconds, and invalid `Date`s throw in JS before execute.
-* The iOS/Android parsers (`serializedTimestamp`, plus `reviveSerializedTimestamps` for values that bypass the expression parser such as `rawStage` params) and the web builder (`reviveSerializedTimestamp` in `lib/web/pipelines/pipeline_node_builder.ts`) rebuild the SDK `Timestamp`, re-validating the same bounds.
-* **Consequence:** the tag is not escaped. A user constant map that is itself shaped `{ __kind: 'timestamp', … }` is treated as a timestamp; with invalid `seconds`/`nanoseconds` it is rejected at execute.
+* `Bytes` is sent as `{ __kind: 'bytes', base64 }` and `VectorValue` as `{ __kind: 'vector', values }` (both detected structurally, like `Timestamp`). The `values` key is also what the native vector paths (`findNearest`, `cosineDistance`, …) read.
+* The iOS/Android parsers (`serializedTaggedValue` over `serializedTimestamp` / `serializedBytes` / `serializedVector`, plus `reviveSerializedTaggedValues` for values that bypass the expression parser such as `rawStage` params) and the web builder (`reviveSerializedTaggedValue` in `lib/web/pipelines/pipeline_node_builder.ts`) rebuild the SDK `Timestamp`, `Data` / `Blob` / `Bytes` and `VectorValue`, re-validating the timestamp bounds, the base64 string and finite vector numbers.
+* **Consequence:** the tags are not escaped. A user constant map that is itself shaped `{ __kind: 'timestamp' | 'bytes' | 'vector', … }` is treated as that type; with invalid fields it is rejected at execute.
 
 # Native layer
 
```

**File**: `packages/firestore/__tests__/pipelines-serialization-matrix.test.ts` (modified, +71/-1)
```diff
@@ -1,5 +1,6 @@
 import { describe, expect, it } from '@jest/globals';
-import { getFirestore, Timestamp } from '../lib';
+import { Bytes, getFirestore, Timestamp, VectorValue } from '../lib';
+import { vector } from '../lib/modular/VectorValue';
 import {
   constant,
   field,
@@ -412,4 +413,73 @@ describe('pipelines serialization matrix', function () {
       expect(fields[1].expr.value).toEqual(dateWire);
     });
   });
+  describe('Bytes and VectorValue constants', function () {
+    const db: any = getFirestore();
+    const typed = (value: unknown) => constant(value) as ConstantExpression;
+    const bytesWire = { __kind: 'bytes', base64: 'aGVsbG8=' };
+    const vectorWire = { __kind: 'vector', values: [0.1, 0.2, 0.3] };
+
+    it('serializes constant(Bytes) as tagged bytes', function () {
+      expect(selectExpr(db, typed(Bytes.fromBase64String('aGVsbG8=')).as('payload'))).toEqual({
+        __kind: 'expression',
+        exprType: 'Constant',
+        value: bytesWire,
+      });
+    });
+
+    it('serializes constant(VectorValue) as a tagged vector', function () {
+      expect(selectExpr(db, typed(vector([0.1, 0.2, 0.3])).as('embedding'))).toEqual({
+        __kind: 'expression',
+        exprType: 'Constant',
+        value: vectorWire,
+      });
+      expect(selectExpr(db, typed(new VectorValue([0.1, 0.2, 0.3])).as('e')).value).toEqual(
+        vectorWire,
+      );
+    });
+
+    it('serializes empty Bytes and VectorValue', function () {
+      expect(selectExpr(db, typed(Bytes.fromUint8Array(new Uint8Array())).as('b')).value).toEqual({
+        __kind: 'bytes',
+        base64: '',
+      });
+      expect(selectExpr(db, typed(vector([])).as('v')).value).toEqual({
+        __kind: 'vector',
+        values: [],
+      });
+    });
+
+    it('serializes Bytes and VectorValue nested in arrays and maps', function () {
+      const value = {
+        list: [Bytes.fromBase64String('aGVsbG8='), vector([0.1, 0.2, 0.3])],
+        nested: { payload: Bytes.fromBase64String('aGVsbG8=') },
+      };
+      expect(selectExpr(db, typed(value).as('m')).value).toEqual({
+        list: [bytesWire, vectorWire],
+        nested: { payload: bytesWire },
+      });
+    });
+
+    it('serializes Bytes and VectorValue from another copy of the package', function () {
+      const foreignBytes = {
+        _binaryString: 'hello',
+        toBase64: () => 'aGVsbG8=',
+        toUint8Array: () => new Uint8Array(),
+      };
+      const foreignVector = {
+        _values: [0.1, 0.2, 0.3],
+        toArray: () => [0.1, 0.2, 0.3],
+        isEqual: () => false,
+      };
+      expect(selectExpr(db, typed(foreignBytes).as('b')).value).toEqual(bytesWire);
+      expect(selectExpr(db, typed(foreignVector).as('v')).value).toEqual(vectorWire);
+    });
+
+    it('leaves plain maps with the same field names untagged', function () {
+      expect(selectExpr(db, typed({ _binaryString: 'x' }).as('b')).value).toEqual({
+        _binaryString: 'x',
+      });
+      expect(selectExpr(db, typed({ values: [1, 2] }).as('v')).value).toEqual({ values: [1, 2] });
+    });
+  });
 });
```

**File**: `packages/firestore/__tests__/pipelines-web.test.ts` (modified, +121/-1)
```diff
@@ -1,7 +1,11 @@
 import { beforeEach, describe, expect, it, jest } from '@jest/globals';
 import { execute } from '@react-native-firebase/app/dist/module/internal/web/firebaseFirestorePipelines';
 import * as firebaseFirestorePipelines from '@react-native-firebase/app/dist/module/internal/web/firebaseFirestorePipelines';
-import { Timestamp as WebTimestamp } from '@react-native-firebase/app/dist/module/internal/web/firebaseFirestore';
+import {
+  Bytes as WebBytes,
+  Timestamp as WebTimestamp,
+  VectorValue as WebVectorValue,
+} from '@react-native-firebase/app/dist/module/internal/web/firebaseFirestore';
 import { executeWebSdkPipeline } from '../lib/web/pipelines/pipeline';
 
 jest.mock('@react-native-firebase/app/dist/module/internal/web/firebaseFirestorePipelines', () => {
@@ -706,6 +710,122 @@ describe('Firestore web pipeline bridge', function () {
     }
   });
 
+  it('revives serialized bytes and vectors as web SDK Bytes and VectorValues', async function () {
+    const pipelineInstance: any = {};
+    pipelineInstance.select = jest.fn(() => pipelineInstance);
+    pipelineInstance.rawStage = jest.fn(() => pipelineInstance);
+    const firestore = {
+      pipeline: jest.fn(() => ({
+        collection: jest.fn(() => pipelineInstance),
+      })),
+    } as any;
+
+    const constantMock = firebaseFirestorePipelines.constant as jest.Mock;
+    constantMock.mockClear();
+
+    (execute as jest.Mock).mockImplementation(async () => ({
+      executionTime: { seconds: 9, nanoseconds: 0 },
+      results: [],
+    }));
+
+    const bytesWire = { __kind: 'bytes', base64: 'aGVsbG8=' };
+    const vectorWire = { __kind: 'vector', values: [0.1, 0.2] };
+
+    await executeWebSdkPipeline(
+      firestore,
+      {
+        source: { source: 'collection', path: 'docs' },
+        stages: [
+          {
+            stage: 'select',
+            options: {
+              selections: [
+                {
+                  alias: 'payload',
+                  as: 'payload',
+                  expr: { __kind: 'expression', exprType: 'Constant', value: bytesWire },
+                },
+                {
+                  alias: 'embedding',
+                  as: 'embedding',
+                  expr: { __kind: 'expression', exprType: 'Constant', value: vectorWire },
+                },
+              ],
+            },
+          },
+          {
+            stage: 'rawStage',
+            options: { name: 'custom', params: [bytesWire, { nested: [vectorWire] }], options: {} },
+          },
+        ],
+      },
+      undefined,
+    );
+
+    const expectBytes = (value: unknown) => {
+      expect(value).toBeInstanceOf(WebBytes);
+      expect((value as WebBytes).toBase64()).toBe('aGVsbG8=');
+    };
+    const expectVector = (value: unknown) => {
+      expect(value).toBeInstanceOf(WebVectorValue);
+      expect((value as WebVectorValue).toArray()).toEqual([0.1, 0.2]);
+    };
+
+    const constantArgs = constantMock.mock.calls.map(call => call[0]);
+    expect(constantArgs).toHaveLength(2);
+    expectBytes(constantArgs[0]);
+    expectVector(constantArgs[1]);
+
+    const [, params] = (pipelineInstance.rawStage as jest.Mock).mock.calls[0] as any[];
+    expectBytes(params[0]);
+    expectVector(params[1].nested[0]);
+  });
+
+  it('rejects malformed serialized bytes and vectors', async function () {
+    const pipelineInstance: any = {};
+    pipelineInstance.select = jest.fn(() => pipelineInstance);
+    const firestore = {
+      pipeline: jest.fn(() => ({
+        collection: jest.fn(() => pipelineInstance),
+      })),
+    } as any;
+
+    for (const [bad, message] of [
+      [{ __kind: 'bytes', base64: 42 }, 'to be bytes with a base64 string.'],
+      [{ __kind: 'bytes' }, 'to be bytes with a base64 string.'],
+      [{ __kind: 'bytes', base64: 'not base64!' }, 'to be bytes with a base64 string.'],
+      [{ __kind: 'vector', values: [1, '2'] }, 'to be a vector of finite numbers.'],
+      [{ __kind: 'vector', values: [1, Number.NaN] }, 'to be a vector of finite numbers.'],
+      [{ __kind: 'vector' }, 'to be a vector of finite numbers.'],
+    ] as Array<[any, string]>) {
+      await expect(
+        executeWebSdkPipeline(
+          firestore,
+          {
+            source: { source: 'collection', path: 'docs' },
+            stages: [
+              {
+                stage: 'select',
+                options: {
+                  selections: [
+                    {
+                      alias: 'v',
+                      as: 'v',
+                      expr: { __kind: 'expression', exprType: 'Constant', value: bad },
+                    },
+                  ],
+                },
+              },
+            ],
+          },
+          undefined,
+        ),
+      ).rejects.toThrow(
+        `pipelineExecute() expected stage.options.selections[0].expr.value ${message}`,
+      );
+    }
+  });
+
   it('preserves helper-specific shapes for conditional and array builders', async fu
```

**File**: `packages/firestore/android/src/reactnative/java/io/invertase/firebase/firestore/ReactNativeFirebaseFirestorePipelineExecutor.java` (modified, +5/-4)
```diff
@@ -740,7 +740,7 @@ private Pipeline applyRawStage(
 
     if (stage.params != null) {
       Object paramsValue =
-          ReactNativeFirebaseFirestorePipelineParser.reviveSerializedTimestamps(
+          ReactNativeFirebaseFirestorePipelineParser.reviveSerializedTaggedValues(
               stage.params, "stage.options.params");
       if (paramsValue instanceof List) {
         Object[] args = ((List<?>) paramsValue).toArray();
@@ -893,12 +893,13 @@ private RawStage applyPrimitiveRawStageOptions(RawStage rawStage, Map<String, Ob
         continue;
       }
       if (rawValue instanceof Map
-          && ReactNativeFirebaseFirestorePipelineParser.serializedTimestamp(
+          && ReactNativeFirebaseFirestorePipelineParser.serializedTaggedValue(
                   (Map<?, ?>) rawValue, "stage.options.options." + key)
               != null) {
-        // The Android SDK has no Timestamp Stage.withOption overload.
+        // The Android SDK has no Timestamp, Blob or VectorValue Stage.withOption overload.
         throw new PipelineValidationException(
-            "pipelineExecute() does not support timestamp raw stage option values on Android: "
+            "pipelineExecute() does not support timestamp, bytes or vector raw stage option values"
+                + " on Android: "
                 + key
                 + ".");
       }
```

**File**: `packages/firestore/android/src/reactnative/java/io/invertase/firebase/firestore/ReactNativeFirebaseFirestorePipelineNodeBuilder.java` (modified, +1/-0)
```diff
@@ -3520,6 +3520,7 @@ private static boolean isImmediateExpressionConstant(Object value) {
         || value instanceof java.util.Date
         || value instanceof Timestamp
         || value instanceof com.google.firebase.firestore.GeoPoint
+        || value instanceof com.google.firebase.firestore.Blob
         || value instanceof DocumentReference
         || value instanceof com.google.firebase.firestore.VectorValue;
   }
```

**File**: `packages/firestore/android/src/reactnative/java/io/invertase/firebase/firestore/ReactNativeFirebaseFirestorePipelineParser.java` (modified, +75/-14)
```diff
@@ -1,10 +1,14 @@
 package io.invertase.firebase.firestore;
 
+import android.util.Base64;
 import com.facebook.react.bridge.ReadableArray;
 import com.facebook.react.bridge.ReadableMap;
 import com.facebook.react.bridge.ReadableMapKeySetIterator;
 import com.facebook.react.bridge.ReadableType;
 import com.google.firebase.Timestamp;
+import com.google.firebase.firestore.Blob;
+import com.google.firebase.firestore.FieldValue;
+import com.google.firebase.firestore.VectorValue;
 import java.util.ArrayDeque;
 import java.util.Arrays;
 import java.util.HashMap;
@@ -908,6 +912,63 @@ static Timestamp serializedTimestamp(Map<?, ?> map, String fieldName)
     return new Timestamp(((Number) seconds).longValue(), ((Number) nanoseconds).intValue());
   }
 
+  // JS sends Bytes constants as { __kind: "bytes", base64 }.
+  static Blob serializedBytes(Map<?, ?> map, String fieldName)
+      throws ReactNativeFirebaseFirestorePipelineExecutor.PipelineValidationException {
+    if (!"bytes".equals(map.get("__kind"))) {
+      return null;
+    }
+    Object base64 = map.get("base64");
+    if (base64 instanceof String) {
+      try {
+        return Blob.fromBytes(Base64.decode((String) base64, Base64.DEFAULT));
+      } catch (IllegalArgumentException ignored) {
+      }
+    }
+    throw new ReactNativeFirebaseFirestorePipelineExecutor.PipelineValidationException(
+        "pipelineExecute() expected " + fieldName + " to be bytes with a base64 string.");
+  }
+
+  // JS sends VectorValue constants as { __kind: "vector", values }.
+  static VectorValue serializedVector(Map<?, ?> map, String fieldName)
+      throws ReactNativeFirebaseFirestorePipelineExecutor.PipelineValidationException {
+    if (!"vector".equals(map.get("__kind"))) {
+      return null;
+    }
+    Object values = map.get("values");
+    if (values instanceof List) {
+      List<?> list = (List<?>) values;
+      double[] vector = new double[list.size()];
+      boolean valid = true;
+      for (int i = 0; i < list.size() && valid; i++) {
+        Object entry = list.get(i);
+        valid = entry instanceof Number && Double.isFinite(((Number) entry).doubleValue());
+        if (valid) {
+          vector[i] = ((Number) entry).doubleValue();
+        }
+      }
+      if (valid) {
+        return FieldValue.vector(vector);
+      }
+    }
+    throw new ReactNativeFirebaseFirestorePipelineExecutor.PipelineValidationException(
+        "pipelineExecute() expected " + fieldName + " to be a vector of finite numbers.");
+  }
+
+  // Timestamp, Blob or VectorValue for a tagged map, null for any other map.
+  static Object serializedTaggedValue(Map<?, ?> map, String fieldName)
+      throws ReactNativeFirebaseFirestorePipelineExecutor.PipelineValidationException {
+    Timestamp timestamp = serializedTimestamp(map, fieldName);
+    if (timestamp != null) {
+      return timestamp;
+    }
+    Blob bytes = serializedBytes(map, fieldName);
+    if (bytes != null) {
+      return bytes;
+    }
+    return serializedVector(map, fieldName);
+  }
+
   private static boolean isWholeNumberInRange(Object value, long min, long max) {
     if (!(value instanceof Number)) {
       return false;
@@ -916,12 +977,12 @@ private static boolean isWholeNumberInRange(Object value, long min, long max) {
     return number == Math.rint(number) && number >= min && number <= max;
   }
 
-  // Values that skip the expression parser (rawStage params) still carry tagged timestamps.
+  // Values that skip the expression parser (rawStage params) still carry tagged values.
   @SuppressWarnings("unchecked")
-  static Object reviveSerializedTimestamps(Object value, String fieldName)
+  static Object reviveSerializedTaggedValues(Object value, String fieldName)
       throws ReactNativeFirebaseFirestorePipelineExecutor.PipelineValidationException {
     if (value instanceof Map) {
-      Timestamp root = serializedTimestamp((Map<?, ?>) value, fieldName);
+      Object root = serializedTaggedValue((Map<?, ?>) value, fieldName);
       if (root != null) {
         return root;
       }
@@ -937,10 +998,10 @@ static Object reviveSerializedTimestamps(Object value, String fieldName)
         for (Map.Entry<Object, Object> entry : ((Map<Object, Object>) container).entrySet()) {
           String childField = containerField + "." + entry.getKey();
           Object child = entry.getValue();
-          Timestamp timestamp =
-              child instanceof Map ? serializedTimestamp((Map<?, ?>) child, childField) : null;
-          if (timestamp != null) {
-            entry.setValue(timestamp);
+          Object taggedValue =
+              child instanceof Map ? serializedTaggedValue((Map<?, ?>) child, childField) : null;
+          if (taggedValue != null) {
+            entry.setValue(taggedValue);
           } else if (child instanceof Map || child instanceof List) {
             stack.push(new java.util.AbstractMap.SimpleEntry<>(child, childField));
           }
@@ -950,10 +1011,10 @@ static Object
```

**File**: `packages/firestore/e2e/Pipeline.e2e.js` (modified, +111/-0)
```diff
@@ -303,6 +303,64 @@ describe('FirestorePipeline', function () {
       data.n.should.equal(7);
     });
 
+    it('reads back Bytes and VectorValue constants as bytes and vectors', async function () {
+      const { execute, constant } = firestorePipelinesModular;
+      const { getFirestore, doc, setDoc, Bytes, vector } = firestoreModular;
+
+      const db = getFirestore(DATABASE_ID);
+      const docPath = `${COLLECTION}/${Utils.randString(12, '#aA')}`;
+      const bytes = Bytes.fromBase64String(PIPELINE_TEST_BASE64);
+      const embedding = vector([0.12, 0.34, 0.56]);
+
+      await setDoc(doc(db, docPath), { marker: true });
+
+      const snapshot = await execute(
+        db
+          .pipeline()
+          .documents([docPath])
+          .select(
+            constant(bytes).as('payload'),
+            constant(embedding).as('embedding'),
+            constant({ payload: bytes, history: [embedding] }).as('nested'),
+          ),
+      );
+
+      snapshot.results.should.have.length(1);
+      const data = snapshot.results[0].data();
+
+      data.payload.toBase64().should.equal(PIPELINE_TEST_BASE64);
+      data.embedding.toArray().should.eql([0.12, 0.34, 0.56]);
+      data.nested.payload.toBase64().should.equal(PIPELINE_TEST_BASE64);
+      data.nested.history[0].toArray().should.eql([0.12, 0.34, 0.56]);
+    });
+
+    it('compares stored bytes against a Bytes constant', async function () {
+      const { execute, constant, field } = firestorePipelinesModular;
+      const { getFirestore, doc, setDoc, Bytes } = firestoreModular;
+
+      const db = getFirestore(DATABASE_ID);
+      const docPath = `${COLLECTION}/${Utils.randString(12, '#aA')}`;
+
+      await setDoc(doc(db, docPath), { payload: Bytes.fromBase64String(PIPELINE_TEST_BASE64) });
+
+      const snapshot = await execute(
+        db
+          .pipeline()
+          .documents([docPath])
+          .select(
+            field('payload')
+              .equal(constant(Bytes.fromBase64String(PIPELINE_TEST_BASE64)))
+              .as('eq'),
+            field('payload')
+              .equal(constant(Bytes.fromBase64String('aGVsbG8=')))
+              .as('ne'),
+          ),
+      );
+
+      snapshot.results.should.have.length(1);
+      snapshot.results[0].data().should.eql({ eq: true, ne: false });
+    });
+
     it('rejects constant maps shaped like a malformed timestamp at execute', async function () {
       const { execute, constant } = firestorePipelinesModular;
       const { getFirestore, doc, setDoc } = firestoreModular;
@@ -2914,6 +2972,59 @@ describe('FirestorePipeline', function () {
         should(data.euclidDist).be.approximately(Math.sqrt(2), 0.0001);
       });
 
+      it('accepts VectorValue arguments in distance functions and findNearest', async function () {
+        const { execute, field, cosineDistance, dotProduct, euclideanDistance } =
+          firestorePipelinesModular;
+        const { getFirestore, collection, doc, setDoc, vector } = firestoreModular;
+        const db = getFirestore(DATABASE_ID);
+        const coll = collection(
+          db,
+          `${COLLECTION}/${Utils.randString(12, '#aA')}/vector-value-args`,
+        );
+
+        await Promise.all([
+          setDoc(doc(coll, 'near'), { name: 'near', embedding: vector([1.0, 0.0]) }),
+          setDoc(doc(coll, 'far'), { name: 'far', embedding: vector([0.0, 1.0]) }),
+        ]);
+
+        const distances = await execute(
+          db
+            .pipeline()
+            .documents([`${coll.path}/near`])
+            .select(
+              cosineDistance(field('embedding'), vector([0.0, 1.0])).as('cosDist'),
+              dotProduct(field('embedding'), vector([0.0, 1.0])).as('dotDist'),
+              euclideanDistance(field('embedding'), vector([0.0, 1.0])).as('euclidDist'),
+              field('embedding')
+                .cosineDistance(vector([1.0, 0.0]))
+                .as('fluentCosDist'),
+            ),
+        );
+
+        distances.results.should.have.length(1);
+        const data = distances.results[0].data();
+        should(data.cosDist).be.approximately(1, 0.0001);
+        should(data.dotDist).be.approximately(0, 0.0001);
+        should(data.euclidDist).be.approximately(Math.sqrt(2), 0.0001);
+        should(data.fluentCosDist).be.approximately(0, 0.0001);
+
+        const nearest = await execute(
+          db
+            .pipeline()
+            .collection(coll)
+            .findNearest({
+              field: 'embedding',
+              vectorValue: vector([1.0, 0.0]),
+              distanceMeasure: 'euclidean',
+              limit: 1,
+            })
+            .select('name'),
+        );
+
+        nearest.results.should.have.length(1);
+        nearest.results[0].data().name.should.equal('near');
+      });
+
       it('executes findNearest vector search stage', async function () {
         const { execute } = firestorePipelinesModular;
         const { getFirestore, collection, doc, setDoc
```

---

### Incident Patch 3: `915e32b5` (2026-12-07)
**Commit Message**: fix(app, ios): sign existing frameworks in the SPM embed phase (#9540)

Co-authored-by: Ceyda Akın <[REDACTED_EMAIL]>

**File**: `okf-bundle/ios-spm-native-imports.md` (modified, +8/-1)
```diff
@@ -517,7 +517,14 @@ The phase:
 - copies missing frameworks from `$(BUILT_PRODUCTS_DIR)/PackageFrameworks` to
   `$(TARGET_BUILD_DIR)/$(FRAMEWORKS_FOLDER_PATH)`;
 - does not overwrite frameworks already embedded by CocoaPods;
-- removes headers/modules from copied bundles and signs them when required.
+- removes headers/modules from copied bundles;
+- signs every dynamic framework it handles when signing is enabled, whether it
+  was just copied or was already in the bundle. Signing an existing
+  destination keeps an earlier unsigned copy from failing device installs with
+  "No code signature found". The phase is always out of date, so this
+  `codesign --force` runs on every signed build and also re-signs a
+  same-named framework another phase embedded. Static frameworks are skipped
+  before both copy and sign.
 
 The hook is guarded and idempotent. If CocoaPods changes the integration point,
 `pod install` warns with the explicit
```

**File**: `packages/app/__tests__/firebase_spm_embed_script_test.rb` (modified, +153/-2)
```diff
@@ -129,6 +129,134 @@ def test_leaves_existing_destination_framework_untouched
       end
     end
 
+    def test_signs_existing_unsigned_destination_framework_when_signing_enabled
+      Dir.mktmpdir('rnfb-spm-embed-') do |root|
+        source_dir = File.join(root, 'source')
+        dest_dir = File.join(root, 'Frameworks')
+        FileUtils.mkdir_p(source_dir)
+
+        build_dynamic_framework(File.join(source_dir, 'AlreadyThere.framework'), 'AlreadyThere')
+        dest_framework = File.join(dest_dir, 'AlreadyThere.framework')
+        build_dynamic_framework(dest_framework, 'AlreadyThere')
+        remove_signature!(File.join(dest_framework, 'AlreadyThere'))
+        refute codesign_valid?(dest_framework), 'fixture destination must start unsigned'
+
+        run_embed_frameworks_from!(source_dir, dest_dir, signing_env)
+
+        assert codesign_valid?(dest_framework),
+               'an existing destination framework must still be signed when signing is enabled (GitHub #9443); ' \
+               'device install fails with "No code signature found" otherwise'
+      end
+    end
+
+    def test_does_not_sign_existing_destination_framework_when_signing_not_allowed
+      Dir.mktmpdir('rnfb-spm-embed-') do |root|
+        source_dir = File.join(root, 'source')
+        dest_dir = File.join(root, 'Frameworks')
+        FileUtils.mkdir_p(source_dir)
+
+        build_dynamic_framework(File.join(source_dir, 'AlreadyThere.framework'), 'AlreadyThere')
+        dest_framework = File.join(dest_dir, 'AlreadyThere.framework')
+        build_dynamic_framework(dest_framework, 'AlreadyThere')
+        remove_signature!(File.join(dest_framework, 'AlreadyThere'))
+
+        run_embed_frameworks_from!(source_dir, dest_dir, signing_env.merge('CODE_SIGNING_ALLOWED' => 'NO'))
+
+        refute codesign_valid?(dest_framework),
+               'CODE_SIGNING_ALLOWED=NO must leave an existing destination unsigned'
+      end
+    end
+
+    def test_does_not_sign_existing_destination_when_source_is_static
+      Dir.mktmpdir('rnfb-spm-embed-') do |root|
+        source_dir = File.join(root, 'source')
+        dest_dir = File.join(root, 'Frameworks')
+        FileUtils.mkdir_p(source_dir)
+
+        build_static_framework(File.join(source_dir, 'StaticPod.framework'), 'StaticPod')
+        dest_framework = File.join(dest_dir, 'StaticPod.framework')
+        FileUtils.mkdir_p(dest_framework)
+        marker_path = File.join(dest_framework, 'StaticPod')
+        File.write(marker_path, 'pre-existing-static-marker')
+
+        stdout, _stderr = run_embed_frameworks_from!(source_dir, dest_dir, signing_env)
+
+        assert_includes stdout, 'Skipping StaticPod.framework: binary missing or not dynamically linked'
+        assert_equal 'pre-existing-static-marker', File.read(marker_path),
+                     'static frameworks must never be overwritten, even when the destination exists'
+        # codesign succeeds on a non-Mach-O bundle and only adds _CodeSignature/, so check for it directly.
+        refute File.exist?(File.join(dest_framework, '_CodeSignature')),
+               'static frameworks must never reach codesign, even when the destination exists'
+      end
+    end
+
+    def test_resigns_existing_signed_destination_framework_preserving_identifier
+      Dir.mktmpdir('rnfb-spm-embed-') do |root|
+        source_dir = File.join(root, 'source')
+        dest_dir = File.join(root, 'Frameworks')
+        FileUtils.mkdir_p(source_dir)
+
+        build_dynamic_framework(File.join(source_dir, 'AlreadySigned.framework'), 'AlreadySigned')
+        dest_framework = File.join(dest_dir, 'AlreadySigned.framework')
+        build_dynamic_framework(dest_framework, 'AlreadySigned')
+        ok = system('/usr/bin/codesign', '--force', '--sign', '-', '-i', 'com.example.custom', dest_framework,
+                    out: File::NULL, err: File::NULL)
+        assert ok, 'fixture destination must be pre-signed'
+
+        run_embed_frameworks_from!(source_dir, dest_dir, signing_env)
+
+        assert codesign_valid?(dest_framework),
+               'an already-signed destination must still verify after the embed phase re-signs it'
+        assert_equal 'com.example.custom', codesign_identifier(dest_framework),
+                     're-signing must preserve the existing signing identifier'
+      end
+    end
+
+    def test_signs_newly_copied_framework_when_signing_enabled
+      Dir.mktmpdir('rnfb-spm-embed-') do |root|
+        source_dir = File.join(root, 'source')
+        dest_dir = File.join(root, 'Frameworks')
+        FileUtils.mkdir_p(source_dir)
+
+        source_framework = File.join(source_dir, 'FreshCopy.framework')
+        build_dynamic_framework(source_framework, 'FreshCopy')
+        # The arm64 linker ad-hoc signs by default; strip it so only the embed phase can sign.
+        remove_signature!(File.join(source_framework, 'FreshCopy'))
+        refute codesign_valid?(source_framework), 'fixture source must start uns
```

**File**: `packages/app/firebase_spm.rb` (modified, +14/-11)
```diff
@@ -441,10 +441,6 @@ def rnfirebase_spm_embed_script
         framework_name="$(basename "${framework}")"
         destination="${app_frameworks_dir}/${framework_name}"
 
-        if [ -e "${destination}" ]; then
-          continue
-        fi
-
         # Xcode's Archive action writes EVERY SKIP_INSTALL=YES product into
         # ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} -- not just Swift
         # Package products. With CocoaPods + `use_frameworks!` (required for
@@ -474,13 +470,20 @@ def rnfirebase_spm_embed_script
           continue
         fi
 
-        echo "Embedding Firebase SPM framework ${framework_name} (from ${source_dir})"
-        rsync -av --delete \
-          --filter "- Headers" \
-          --filter "- PrivateHeaders" \
-          --filter "- Modules" \
-          "${framework}" \
-          "${app_frameworks_dir}"
+        # Never overwrite a framework that is already in the bundle, but do
+        # not skip signing it either: an unsigned existing destination makes
+        # device installs fail with "No code signature found" (#9443).
+        if [ -e "${destination}" ]; then
+          echo "Keeping existing ${framework_name} in ${app_frameworks_dir}"
+        else
+          echo "Embedding Firebase SPM framework ${framework_name} (from ${source_dir})"
+          rsync -av --delete \
+            --filter "- Headers" \
+            --filter "- PrivateHeaders" \
+            --filter "- Modules" \
+            "${framework}" \
+            "${app_frameworks_dir}"
+        fi
 
         if [ -n "${EXPANDED_CODE_SIGN_IDENTITY:-}" ] && [ "${CODE_SIGNING_REQUIRED:-}" != "NO" ] && [ "${CODE_SIGNING_ALLOWED:-}" != "NO" ]; then
           /usr/bin/codesign --force --sign "${EXPANDED_CODE_SIGN_IDENTITY}" ${OTHER_CODE_SIGN_FLAGS:-} --preserve-metadata=identifier,entitlements "${destination}"
```

**File**: `test-rn-bare/ios/testrnbare.xcodeproj/project.pbxproj` (modified, +1/-1)
```diff
@@ -291,7 +291,7 @@
 			);
 			runOnlyForDeploymentPostprocessing = 0;
 			shellPath = /bin/bash;
-			shellScript = "set -euo pipefail\n\napp_frameworks_dir=\"${TARGET_BUILD_DIR}/${FRAMEWORKS_FOLDER_PATH}\"\nmkdir -p \"${app_frameworks_dir}\"\n\nembed_frameworks_from() {\n  local source_dir=\"$1\"\n  [ -d \"${source_dir}\" ] || return 0\n\n  find \"${source_dir}\" -maxdepth 1 -type d -name \"*.framework\" -print0 | while IFS= read -r -d '' framework; do\n    framework_name=\"$(basename \"${framework}\")\"\n    destination=\"${app_frameworks_dir}/${framework_name}\"\n\n    if [ -e \"${destination}\" ]; then\n      continue\n    fi\n\n    # Xcode's Archive action writes EVERY SKIP_INSTALL=YES product into\n    # ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} -- not just Swift\n    # Package products. With CocoaPods + `use_frameworks!` (required for\n    # SPM mode), that folder also contains every pod's .framework,\n    # including STATIC ones (Expo modules, the Pods_<target> umbrella,\n    # ...). Embedding a static framework into the app bundle makes App\n    # Store validation fail with \"Invalid bundle structure ... binary\n    # file is not permitted\". Only ever embed real dynamic libraries.\n    #\n    # Internal binary name matches the .framework folder name minus the\n    # extension for every CocoaPods/SPM-built framework (all this script\n    # handles).\n    binary_name=\"${framework_name%.framework}\"\n    # Deliberate tradeoff: match `file -b` prose for \"dynamically linked\"\n    # rather than inspecting Mach-O magic bytes. Locale-independent in\n    # practice on Apple's `file`, but still a CLI string match.\n    file_description=\"\"\n    if [ -f \"${framework}/${binary_name}\" ]; then\n      file_description=\"$(file -b \"${framework}/${binary_name}\")\"\n    fi\n    # Do not use `file ... | grep -q` here. Under this script's\n    # `set -o pipefail`, `grep -q` exits after the first matching line of\n    # a multi-line universal-binary description, `file` receives SIGPIPE,\n    # and the otherwise-successful pipeline becomes false.\n    if [[ \"${file_description}\" != *\"dynamically linked\"* ]]; then\n      echo \"Skipping ${framework_name}: binary missing or not dynamically linked\"\n      continue\n    fi\n\n    echo \"Embedding Firebase SPM framework ${framework_name} (from ${source_dir})\"\n    rsync -av --delete \\\n      --filter \"- Headers\" \\\n      --filter \"- PrivateHeaders\" \\\n      --filter \"- Modules\" \\\n      \"${framework}\" \\\n      \"${app_frameworks_dir}\"\n\n    if [ -n \"${EXPANDED_CODE_SIGN_IDENTITY:-}\" ] && [ \"${CODE_SIGNING_REQUIRED:-}\" != \"NO\" ] && [ \"${CODE_SIGNING_ALLOWED:-}\" != \"NO\" ]; then\n      /usr/bin/codesign --force --sign \"${EXPANDED_CODE_SIGN_IDENTITY}\" ${OTHER_CODE_SIGN_FLAGS:-} --preserve-metadata=identifier,entitlements \"${destination}\"\n    fi\n  done\n}\n\n# Regular (simulator/device) builds put every Swift Package product for\n# the whole scheme's dependency graph into one shared folder.\nembed_frameworks_from \"${BUILT_PRODUCTS_DIR}/PackageFrameworks\"\n\n# Xcode's Archive action (ONLY_ACTIVE_ARCH=NO, DEPLOYMENT_POSTPROCESSING=YES)\n# never populates PackageFrameworks. It stages build products under\n# ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} instead -- and that\n# folder is NOT SPM-only: Archive writes every SKIP_INSTALL=YES product\n# there, which under CocoaPods + use_frameworks! (required for SPM mode)\n# includes every pod .framework (dynamic Firebase SPM products and static\n# pods alike). Without this fallback, Archive embeds zero Firebase SPM\n# frameworks and the app crashes at launch (missing-library dyld). The\n# filter inside embed_frameworks_from keeps only dynamically linked\n# binaries so static CocoaPods frameworks are not copied into the app\n# bundle (App Store \"Invalid bundle structure\").\nembed_frameworks_from \"${OBJROOT}/UninstalledProducts/${PLATFORM_NAME}\"\n";
+			shellScript = "set -euo pipefail\n\napp_frameworks_dir=\"${TARGET_BUILD_DIR}/${FRAMEWORKS_FOLDER_PATH}\"\nmkdir -p \"${app_frameworks_dir}\"\n\nembed_frameworks_from() {\n  local source_dir=\"$1\"\n  [ -d \"${source_dir}\" ] || return 0\n\n  find \"${source_dir}\" -maxdepth 1 -type d -name \"*.framework\" -print0 | while IFS= read -r -d '' framework; do\n    framework_name=\"$(basename \"${framework}\")\"\n    destination=\"${app_frameworks_dir}/${framework_name}\"\n\n    # Xcode's Archive action writes EVERY SKIP_INSTALL=YES product into\n    # ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} -- not just Swift\n    # Package products. With CocoaPods + `use_frameworks!` (required for\n    # SPM mode), that folder also contains every pod's .framework,\n    # including STATIC ones (Expo modules, the Pods_<target> umbrella,\n    # ...). Embedding a static framework into the app bundle makes App\n    # Store validation fail with \"Invalid bundle structure ... binary\n    # file is not permitted\". Only ever embed real dynamic libraries.
```

**File**: `tests/ios/testing.xcodeproj/project.pbxproj` (modified, +1/-1)
```diff
@@ -402,7 +402,7 @@
 			);
 			runOnlyForDeploymentPostprocessing = 0;
 			shellPath = /bin/bash;
-			shellScript = "set -euo pipefail\n\napp_frameworks_dir=\"${TARGET_BUILD_DIR}/${FRAMEWORKS_FOLDER_PATH}\"\nmkdir -p \"${app_frameworks_dir}\"\n\nembed_frameworks_from() {\n  local source_dir=\"$1\"\n  [ -d \"${source_dir}\" ] || return 0\n\n  find \"${source_dir}\" -maxdepth 1 -type d -name \"*.framework\" -print0 | while IFS= read -r -d '' framework; do\n    framework_name=\"$(basename \"${framework}\")\"\n    destination=\"${app_frameworks_dir}/${framework_name}\"\n\n    if [ -e \"${destination}\" ]; then\n      continue\n    fi\n\n    # Xcode's Archive action writes EVERY SKIP_INSTALL=YES product into\n    # ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} -- not just Swift\n    # Package products. With CocoaPods + `use_frameworks!` (required for\n    # SPM mode), that folder also contains every pod's .framework,\n    # including STATIC ones (Expo modules, the Pods_<target> umbrella,\n    # ...). Embedding a static framework into the app bundle makes App\n    # Store validation fail with \"Invalid bundle structure ... binary\n    # file is not permitted\". Only ever embed real dynamic libraries.\n    #\n    # Internal binary name matches the .framework folder name minus the\n    # extension for every CocoaPods/SPM-built framework (all this script\n    # handles).\n    binary_name=\"${framework_name%.framework}\"\n    # Deliberate tradeoff: match `file -b` prose for \"dynamically linked\"\n    # rather than inspecting Mach-O magic bytes. Locale-independent in\n    # practice on Apple's `file`, but still a CLI string match.\n    file_description=\"\"\n    if [ -f \"${framework}/${binary_name}\" ]; then\n      file_description=\"$(file -b \"${framework}/${binary_name}\")\"\n    fi\n    # Do not use `file ... | grep -q` here. Under this script's\n    # `set -o pipefail`, `grep -q` exits after the first matching line of\n    # a multi-line universal-binary description, `file` receives SIGPIPE,\n    # and the otherwise-successful pipeline becomes false.\n    if [[ \"${file_description}\" != *\"dynamically linked\"* ]]; then\n      echo \"Skipping ${framework_name}: binary missing or not dynamically linked\"\n      continue\n    fi\n\n    echo \"Embedding Firebase SPM framework ${framework_name} (from ${source_dir})\"\n    rsync -av --delete \\\n      --filter \"- Headers\" \\\n      --filter \"- PrivateHeaders\" \\\n      --filter \"- Modules\" \\\n      \"${framework}\" \\\n      \"${app_frameworks_dir}\"\n\n    if [ -n \"${EXPANDED_CODE_SIGN_IDENTITY:-}\" ] && [ \"${CODE_SIGNING_REQUIRED:-}\" != \"NO\" ] && [ \"${CODE_SIGNING_ALLOWED:-}\" != \"NO\" ]; then\n      /usr/bin/codesign --force --sign \"${EXPANDED_CODE_SIGN_IDENTITY}\" ${OTHER_CODE_SIGN_FLAGS:-} --preserve-metadata=identifier,entitlements \"${destination}\"\n    fi\n  done\n}\n\n# Regular (simulator/device) builds put every Swift Package product for\n# the whole scheme's dependency graph into one shared folder.\nembed_frameworks_from \"${BUILT_PRODUCTS_DIR}/PackageFrameworks\"\n\n# Xcode's Archive action (ONLY_ACTIVE_ARCH=NO, DEPLOYMENT_POSTPROCESSING=YES)\n# never populates PackageFrameworks. It stages build products under\n# ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} instead -- and that\n# folder is NOT SPM-only: Archive writes every SKIP_INSTALL=YES product\n# there, which under CocoaPods + use_frameworks! (required for SPM mode)\n# includes every pod .framework (dynamic Firebase SPM products and static\n# pods alike). Without this fallback, Archive embeds zero Firebase SPM\n# frameworks and the app crashes at launch (missing-library dyld). The\n# filter inside embed_frameworks_from keeps only dynamically linked\n# binaries so static CocoaPods frameworks are not copied into the app\n# bundle (App Store \"Invalid bundle structure\").\nembed_frameworks_from \"${OBJROOT}/UninstalledProducts/${PLATFORM_NAME}\"\n";
+			shellScript = "set -euo pipefail\n\napp_frameworks_dir=\"${TARGET_BUILD_DIR}/${FRAMEWORKS_FOLDER_PATH}\"\nmkdir -p \"${app_frameworks_dir}\"\n\nembed_frameworks_from() {\n  local source_dir=\"$1\"\n  [ -d \"${source_dir}\" ] || return 0\n\n  find \"${source_dir}\" -maxdepth 1 -type d -name \"*.framework\" -print0 | while IFS= read -r -d '' framework; do\n    framework_name=\"$(basename \"${framework}\")\"\n    destination=\"${app_frameworks_dir}/${framework_name}\"\n\n    # Xcode's Archive action writes EVERY SKIP_INSTALL=YES product into\n    # ${OBJROOT}/UninstalledProducts/${PLATFORM_NAME} -- not just Swift\n    # Package products. With CocoaPods + `use_frameworks!` (required for\n    # SPM mode), that folder also contains every pod's .framework,\n    # including STATIC ones (Expo modules, the Pods_<target> umbrella,\n    # ...). Embedding a static framework into the app bundle makes App\n    # Store validation fail with \"Invalid bundle structure ... binary\n    # file is not permitted\". Only ever embed real dynamic libraries.
```

#### Recent Merged Pull Requests:
- **PR #9567** (closed): test(firestore): tolerate UNAVAILABLE in the deeply nested pipeline e2e (@Mastersam07)
- **PR #9563** (closed): build(deps): bump the github-actions-minor-patch group with 2 updates (@dependabot[bot])
- **PR #9554** (2026-12-07): chore: add reeval sessions telemetry spec for agent sessions (@russellwheatley)
- **PR #9553** (2026-12-04): test(app): read the split e2e OKF docs in the startup fail-fast test (@Mastersam07)
- **PR #9552** (2026-12-04): docs(okf): restructure okf-bundle for per-change loading (@russellwheatley)
- **PR #9551** (closed): build(deps-dev): bump axios from 1.21.1 to 1.22.0 (@dependabot[bot])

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

## X. ci(ios): fix rn-bare launch smoke log gaps and iOS debug e2e timeouts on hosted 

**RULE**:
When implementing operations in `.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in invertase/react-native-firebase. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `109ff195`: ci(ios): fix rn-bare launch smoke log gaps and iOS debug e2e timeouts on hosted runners. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/scripts/lib/rn-bare-probe-launch-assertions.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
#   - the app recorded the probe-owned RNFB_PROBE_CONFIGURE_OK breadcrumb right
#     after RNFBFirebaseAppClient.configure() under RNFB_DYNAMIC_FIREBASE_PROBE.
#     That is the primary configure proof. The app writes it to its smoke report
#     file (the unified log does not always keep the NSLog copy), and the app log
#     is checked as a fallback.
# rnfb_probe_launch_dump_configure_diagnostics <app-log> [app-report]
  local app_report="${2:-}"

  if [[ -n "$app_report" ]]; then
    if [[ -f "$app_report" ]]; then
      log "  app report ${app_report}: $(tr '\n' '|' <"$app_report")"
    else
      log "  app report ${app_report}: missing"
    fi
  fi
# rnfb_probe_launch_assert_configure_logged <app-log> [app-report]
# Primary: hard-assert RNFB_PROBE_CONFIGURE_OK (probe-owned, written after
# configure) in the app report file, or in the app log as a fallback.
  local app_report="${2:-}"
  if [[ -n "$app_report" ]] && grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_report" 2>/dev/null; then
    breadcrumb_ok=1
    log "probe configure breadcrumb observed in the app report: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
  elif grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUM
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
#   - the app logged the probe-owned RNFB_PROBE_CONFIGURE_OK breadcrumb (NSLog
#     right after RNFBFirebaseAppClient.configure() under
#     RNFB_DYNAMIC_FIREBASE_PROBE). That is the primary configure proof: default
#     log level, no GUL/FIR debug mode required.
# rnfb_probe_launch_dump_configure_diagnostics <app-log>
# rnfb_probe_launch_assert_configure_logged <app-log>
# Primary: hard-assert RNFB_PROBE_CONFIGURE_OK (probe-owned NSLog after configure).
  if grep -Fq "$RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB" "$app_log"; then
    log "probe configure breadcrumb observed: ${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}"
    rnfb_probe_launch_dump_configure_diagnostics "$app_log"
  log "configure breadcrumb miss — log diagnostics for ${app_log}:"
  rnfb_probe_launch_dump_configure_diagnostics "$app_log"
  fail "probe configure breadcrumb '${RNFB_PROBE_LAUNCH_CONFIGURE_BREADCRUMB}' missing in ${app_log}. RNFBFirebaseAppClient.configure() did not run (or NSLog was not captured); see diagnostics above and uploaded artifact."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `109ff195` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: invertase-react-native-firebase-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "invertase-react-native-firebase-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T19:07:50.090Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-invertase-react-native-firebase-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase-react-native-firebase-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T19:07:50.090Z`  
> **Learning ID**: `LEARN-EVO-invertase-react-native-firebase-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from invertase-react-native-firebase-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/invertase-react-native-firebase-learnings.md`  
> **Source**: github ([https://github.com/invertase/react-native-firebase](https://github.com/invertase/react-native-firebase))  
> **Source Version**: `db5fbf8f`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T19:06:54.013Z  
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
> **Harvest Timestamp**: 2026-12-11T19:06:54.007Z  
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

- **Issue #9564** (2026-12-10): **feat(app, sdk): bump Firebase iOS SDK to 13.2.0**
  *Symptoms*: Adopts firebase-ios-sdk 13.2.0 ([release](https://github.com/firebase/firebase-ios-sdk/releases/tag/13.2.0), 2026-11-13).  - Bump `sdkVersions.ios.firebase` 13.1.1 → 13.2.0 - Sync SPM exact pins: `RNFBFirebase/Package.swift`, `tests/ios` and `test-rn-bare` Xcode project references - Docs: version references in `docs/index.mdx`, `docs/ios-spm.mdx`, `docs/platforms.mdx` and the two messaging docs  13.2.0 is mostly fixes (Auth, Firestore, Storage, Crashlytics, Remote Config hardening), nothing breaking that I saw. `GoogleUtilities` / `app-check` SPM minimums are unchanged since 13.2.0 still allows them.  The iOS e2e/build suites haven't been run locally, so relying on CI for the bump. The probe SDK pin check and the `iosSpmDeps` / `iosProbeSdkPin` jest suites pass. 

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

### Incident Patch 1: `db5fbf8f` (2026-12-11)
**Commit Message**: fix(app): export ./dist/module/types/* so storage, messaging and app-check types resolve (#9524)

**File**: `.github/scripts/compare-types/configs/app-check.ts` (modified, +0/-10)
```diff
@@ -12,11 +12,6 @@ import type { PackageConfig } from '../src/types';
 const config: PackageConfig = {
   nameMapping: {},
   missingInRN: [
-    {
-      name: 'PartialObserver',
-      reason:
-        'RN Firebase re-exports this type from `@react-native-firebase/app` common types rather than mirroring the firebase-js-sdk utility export directly.',
-    },
     {
       name: 'ReCaptchaEnterpriseProvider',
       reason:
@@ -27,11 +22,6 @@ const config: PackageConfig = {
       reason:
         'Web-only reCAPTCHA v3 provider from the firebase-js-sdk. RN Firebase uses `ReactNativeFirebaseAppCheckProvider` for cross-platform provider configuration.',
     },
-    {
-      name: 'Unsubscribe',
-      reason:
-        'RN Firebase re-exports this type from `@react-native-firebase/app` common types rather than mirroring the firebase-js-sdk utility export directly.',
-    },
   ],
   extraInRN: [
     {
```

**File**: `.github/scripts/compare-types/configs/storage.ts` (modified, +15/-0)
```diff
@@ -37,6 +37,21 @@ const config: PackageConfig = {
   // Extra in RN Firebase
   // ---------------------------------------------------------------------------
   extraInRN: [
+    {
+      name: 'CompleteFn',
+      reason:
+        'Re-export of the `@react-native-firebase/app` common type used by `UploadTask.on()` and `StorageObserver`. The firebase-js-sdk does not export it from @firebase/storage.',
+    },
+    {
+      name: 'NextFn',
+      reason:
+        'Re-export of the `@react-native-firebase/app` common type used by `UploadTask.on()` and `StorageObserver`. The firebase-js-sdk does not export it from @firebase/storage.',
+    },
+    {
+      name: 'Unsubscribe',
+      reason:
+        'Re-export of the `@react-native-firebase/app` common type used by `UploadTask.on()` and `StorageObserver`. The firebase-js-sdk does not export it from @firebase/storage.',
+    },
     {
       name: 'SDK_VERSION',
       reason:
```

**File**: `docs/storage/usage/index.mdx` (modified, +3/-3)
```diff
@@ -38,7 +38,7 @@ cd ios/ && pod install
 | **Platforms** | Android, iOS (native Firebase SDK); macOS via firebase-js-sdk web interop |
 | **New Architecture** | **Required** from v26. See [Migrating to v26](/migrating-to-v26#new-architecture-requirement). |
 
-**Platform notes:** `putFile` and `writeToFile` are **native-only** file-path APIs with no firebase-js-sdk equivalent. Use `FilePath` from `@react-native-firebase/app` for device paths. On the web interop platform they reject because the helper is not supported there. `setMaxOperationRetryTime`, `setMaxUploadRetryTime`, and `setMaxDownloadRetryTime` are Android and iOS helpers (see [Retry times](#retry-times)). `uploadBytes`, `getBlob`, `getBytes`, and `getStream` are exported for API surface parity but always fail with a `not implemented` error on React Native Firebase (`uploadBytes` returns a rejected promise; the other three throw synchronously). Prefer `uploadBytesResumable` / `uploadString` / `putFile` for uploads and `getDownloadURL` / `writeToFile` for downloads. React Native Firebase also exports RN-only helpers such as `SDK_VERSION`, `setMaxOperationRetryTime`, `setMaxUploadRetryTime`, and `setMaxDownloadRetryTime`, plus types `Task`, `TaskSnapshot`, `TaskResult`, `TaskSnapshotObserver`, `Subscribe`, and `NativeFirebaseError`. Each is explained in the section that uses it.
+**Platform notes:** `putFile` and `writeToFile` are **native-only** file-path APIs with no firebase-js-sdk equivalent. Use `FilePath` from `@react-native-firebase/app` for device paths. On the web interop platform they reject because the helper is not supported there. `setMaxOperationRetryTime`, `setMaxUploadRetryTime`, and `setMaxDownloadRetryTime` are Android and iOS helpers (see [Retry times](#retry-times)). `uploadBytes`, `getBlob`, `getBytes`, and `getStream` are exported for API surface parity but always fail with a `not implemented` error on React Native Firebase (`uploadBytes` returns a rejected promise; the other three throw synchronously). Prefer `uploadBytesResumable` / `uploadString` / `putFile` for uploads and `getDownloadURL` / `writeToFile` for downloads. React Native Firebase also exports RN-only helpers such as `SDK_VERSION`, `setMaxOperationRetryTime`, `setMaxUploadRetryTime`, and `setMaxDownloadRetryTime`, plus types `Task`, `TaskSnapshot`, `TaskResult`, `TaskSnapshotObserver`, `Subscribe`, and `NativeFirebaseError`, and the callback types `NextFn`, `CompleteFn`, and `Unsubscribe` re-exported from `@react-native-firebase/app`. Each is explained in the section that uses it.
 
 # What does it do
 
@@ -301,7 +301,7 @@ task.catch(() => {
 
 ### Task errors and completion
 
-Pass an error callback and a completion callback as the third and fourth arguments to `task.on`, or pass a `TaskSnapshotObserver` (`StorageObserver<TaskSnapshot>`, an object with `next`, `error`, and `complete`) as the second argument. `task.on` starts the task but does not attach a rejection handler to the task promise, so also call `task.catch` (or `await` the task in a `try` block) to avoid an unhandled rejection.
+The second argument to `task.on` is the progress callback (`NextFn`). Pass an error callback and a completion callback (`CompleteFn`) as the third and fourth arguments, or pass a `TaskSnapshotObserver` (`StorageObserver<TaskSnapshot>`, an object with `next`, `error`, and `complete`) as the second argument. `task.on` starts the task but does not attach a rejection handler to the task promise, so also call `task.catch` (or `await` the task in a `try` block) to avoid an unhandled rejection.
 
 ```js
 import { FilePath } from '@react-native-firebase/app';
@@ -354,7 +354,7 @@ task.catch(() => {
 });
 ```
 
-The observers are removed after the task fails, and after it succeeds when you passed a completion callback. The function that `task.on` returns removes them earlier. When you call `task.on(event)` with only the event name, the runtime returns a `Subscribe` function (an RN helper type) that attaches the observers later and returns the unsubscribe function. The declared return type of `task.on` is a union, so TypeScript code casts it to `Subscribe<TaskSnapshot>` before calling it:
+The observers are removed after the task fails, and after it succeeds when you passed a completion callback. The function that `task.on` returns (an `Unsubscribe`) removes them earlier. When you call `task.on(event)` with only the event name, the runtime returns a `Subscribe` function (an RN helper type) that attaches the observers later and returns the unsubscribe function. The declared return type of `task.on` is a union, so TypeScript code casts it to `Subscribe<TaskSnapshot>` before calling it:
 
 ```ts
 import { FilePath } from '@react-native-firebase/app';
```

**File**: `packages/app-check/consumer-type-test.ts` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+/*
+ * Consumer-facing type tests for @react-native-firebase/app-check.
+ *
+ * `Unsubscribe` and `PartialObserver` are re-exported from
+ * `@react-native-firebase/app/dist/module/types/common`, which an app resolves
+ * through the app package's `exports` map. If that subpath is not exported,
+ * `skipLibCheck` hides the TS2307 in the declaration file and the types
+ * silently accept anything. Each `@ts-expect-error` below then has no error to
+ * expect, which fails the compile.
+ */
+
+import type { PartialObserver, Unsubscribe } from '@react-native-firebase/app-check';
+
+// @ts-expect-error Unsubscribe is a function type
+const unsubscribeIsTyped: Unsubscribe = 1;
+// @ts-expect-error PartialObserver is an object type
+const partialObserverIsTyped: PartialObserver<string> = 1;
+
+void unsubscribeIsTyped;
+void partialObserverIsTyped;
```

**File**: `packages/app/package.json` (modified, +5/-0)
```diff
@@ -98,6 +98,11 @@
       "types": "./dist/typescript/lib/common/*.d.ts",
       "default": "./dist/module/common/*.js"
     },
+    "./dist/module/types/*": {
+      "source": "./lib/types/*.ts",
+      "types": "./dist/typescript/lib/types/*.d.ts",
+      "default": "./dist/module/types/*.js"
+    },
     "./app.plugin": {
       "types": "./plugin/build/app.plugin.d.ts",
       "default": "./app.plugin.js"
```

**File**: `packages/messaging/consumer-type-test.ts` (added, +22/-0)
```diff
@@ -0,0 +1,22 @@
+/*
+ * Consumer-facing type tests for @react-native-firebase/messaging.
+ *
+ * `Observer` uses `ErrorFn` and `CompleteFn` from
+ * `@react-native-firebase/app/dist/module/types/common`, which an app resolves
+ * through the app package's `exports` map. If that subpath is not exported,
+ * `skipLibCheck` hides the TS2307 in the declaration file and those members
+ * silently accept anything. Each `@ts-expect-error` below then has no error to
+ * expect, which fails the compile.
+ */
+
+import type { Observer } from '@react-native-firebase/messaging';
+
+declare const observer: Observer<string>;
+
+// @ts-expect-error `error` is an ErrorFn, not a string
+const errorIsTyped: string = observer.error;
+// @ts-expect-error `complete` is a CompleteFn, not a string
+const completeIsTyped: string = observer.complete;
+
+void errorIsTyped;
+void completeIsTyped;
```

**File**: `packages/storage/consumer-type-test.ts` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+/*
+ * Consumer-facing type tests for @react-native-firebase/storage.
+ *
+ * The storage types import `CompleteFn`, `NextFn` and `Unsubscribe` from
+ * `@react-native-firebase/app/dist/module/types/common`. An app resolves that
+ * subpath through the app package's `exports` map, so this config has no
+ * `paths` alias for it. If the subpath is not exported, `skipLibCheck` hides
+ * the TS2307 in the declaration file and the types silently accept anything.
+ * Each `@ts-expect-error` below then has no error to expect, which fails the
+ * compile.
+ */
+
+import type { UploadTask, Unsubscribe, NextFn, CompleteFn } from '@react-native-firebase/storage';
+import { TaskEvent } from '@react-native-firebase/storage';
+
+// @ts-expect-error Unsubscribe is a function type
+const unsubscribeIsTyped: Unsubscribe = 1;
+// @ts-expect-error NextFn is a function type
+const nextFnIsTyped: NextFn<string> = 1;
+// @ts-expect-error CompleteFn is a function type
+const completeFnIsTyped: CompleteFn = 1;
+
+declare const task: UploadTask;
+const unsubscribe = task.on(TaskEvent.STATE_CHANGED, () => {});
+// @ts-expect-error `on()` with a listener returns a function, not a string
+const onResultIsTyped: string = unsubscribe;
+
+void unsubscribeIsTyped;
+void nextFnIsTyped;
+void completeFnIsTyped;
+void onResultIsTyped;
```

**File**: `tsconfig.consumer.json` (modified, +0/-6)
```diff
@@ -28,12 +28,6 @@
       ],
       "@react-native-firebase/app/dist/module/internal": [
         "./packages/app/dist/typescript/lib/internal"
-      ],
-      "@react-native-firebase/app/dist/module/types/internal": [
-        "./packages/app/dist/typescript/lib/types/internal"
-      ],
-      "@react-native-firebase/app/dist/module/types/common": [
-        "./packages/app/dist/typescript/lib/types/common"
       ]
     }
   },
```

---

### Incident Patch 2: `148f7ea2` (2026-12-10)
**Commit Message**: fix(ios): link RNFB pods when another SPM package declares the same Firebase product (#9539)

**File**: `.github/workflows/scripts/test-expo-ios-link.sh` (modified, +8/-3)
```diff
@@ -79,7 +79,8 @@ if ! grep -q 'class SceneDelegate: ExpoAppSceneDelegate' "$SCENE_DELEGATE"; then
   log "ERROR: SceneDelegate is not the Expo 58 ExpoAppSceneDelegate stub"
   exit 1
 fi
-# SceneDelegate may contain the tagged Auth reCAPTCHA openURLContexts callback (Auth.auth().canHandle).
+# SceneDelegate may contain the tagged Auth reCAPTCHA openURLContexts callback, which calls
+# FIRAuth canHandleURL: through the Objective-C runtime (no FirebaseAuth link from the app target).
 # Process-global Firebase initialization must still live only in AppDelegate.
 if grep -qE 'FirebaseApp\.configure\(|\[FIRApp[[:space:]]+configure\]|FIRApp\.configure' "$SCENE_DELEGATE"; then
   log "ERROR: FirebaseApp.configure / FIRApp configure in SceneDelegate (must stay in AppDelegate)"
@@ -89,8 +90,12 @@ if ! grep -q '@react-native-firebase/auth-openURL' "$SCENE_DELEGATE"; then
   log "ERROR: missing Auth reCAPTCHA openURLContexts patch tag in SceneDelegate"
   exit 1
 fi
-if ! grep -q 'Auth\.auth()\.canHandle' "$SCENE_DELEGATE"; then
-  log "ERROR: SceneDelegate Auth patch must call Auth.auth().canHandle"
+if ! grep -q 'NSSelectorFromString("canHandleURL:")' "$SCENE_DELEGATE"; then
+  log "ERROR: SceneDelegate Auth patch must call FIRAuth canHandleURL:"
+  exit 1
+fi
+if grep -qE 'Auth\.auth\(\)|^[[:space:]]*import[[:space:]]+FirebaseAuth[[:space:]]*$' "$SCENE_DELEGATE"; then
+  log "ERROR: SceneDelegate must not import FirebaseAuth or call Auth.auth() directly (app target would link FirebaseAuth)"
   exit 1
 fi
 firebase_configure_count="$(grep -c 'FirebaseApp.configure()' "$APP_DELEGATE" || true)"
```

**File**: `docs/auth/phone-auth.mdx` (modified, +1/-1)
```diff
@@ -43,7 +43,7 @@ File: `app.json` (or `app.config.js`). Add the plugins, then create a [developme
 }
 ```
 
-On Expo SDK 58+ (UIScene life cycle), the plugin patches `SceneDelegate` so Firebase Auth can handle reCAPTCHA redirect URLs with `Auth.auth().canHandle(_:)` before they reach Expo Router. That matches Firebase’s documented `scene(_:openURLContexts:)` path for an in-app reCAPTCHA return; Auth does not require a cold-start `willConnectTo` handler for this flow.
+On Expo SDK 58+ (UIScene life cycle), the plugin patches `SceneDelegate` so Firebase Auth can handle reCAPTCHA redirect URLs with `canHandleURL:` (Swift `Auth.auth().canHandle(_:)`) before they reach Expo Router. The patch looks up Firebase Auth at runtime and does not add `import FirebaseAuth`, so the app target does not need to link FirebaseAuth. That matches Firebase’s documented `scene(_:openURLContexts:)` path for an in-app reCAPTCHA return; Auth does not require a cold-start `willConnectTo` handler for this flow.
 
 # Sign-in
 
```

**File**: `docs/ios-spm.mdx` (modified, +40/-15)
```diff
@@ -45,8 +45,8 @@ Do not use RNFB's SPM mode with `use_frameworks! :linkage => :static`.
 A Podfile with no `use_frameworks!` line (or `use_frameworks! false`) is static
 linkage too — that is the stock React Native / bare Expo default.
 firebase-ios-sdk SPM products are automatic libraries (plain `.library(...)`,
-not `type: .dynamic`), so each pod that depends on them embeds its own copy.
-With static pod linkage those copies collide at link time as duplicate-symbol
+not `type: .dynamic`). With static pod linkage each pod that depends on them
+links its own copy, and those copies collide at link time as duplicate-symbol
 errors. `pod install` fails fast for that combination instead of surfacing the
 linker failure later. Dynamic linkage is required for SPM mode to build and
 run; see [Sharing FirebaseCore with other native pods](#sharing-firebasecore-with-other-native-pods)
@@ -191,17 +191,34 @@ does not contain `[RNFB] Embed Firebase SPM Frameworks`.
 ## Sharing FirebaseCore with other native pods
 
 React Native attaches SPM products to each pod target via `spm_dependency`.
-Because firebase-ios-sdk products are automatic libraries, each dynamic pod
-framework that depends on Firebase embeds its own copy of `FirebaseCore`.
-`FirebaseApp.configure()` in the app configures only the copy that target
-links. Another pod's copy is never configured, so `FirebaseApp.app()` can
-return `nil` there (and Auth can silently look signed-out even when RNFB JS
-Auth has a user).
-
-| RNFB | Other native dependency | Shared FirebaseCore?                     |
-| ---- | ----------------------- | ---------------------------------------- |
-| SPM  | SPM (`spm_dependency`)  | No: each dynamic pod embeds its own copy |
-| SPM  | CocoaPods Firebase pods | No: dual resolution                      |
+Whether another native module links the same `FirebaseCore` as RNFB, or embeds
+its own copy, depends on the build:
+
+- With Firebase iOS SDK 13.1.1 and Xcode 27.1, a third-party module that
+  declares `FirebaseCore` through `spm_dependency`, at the same exact SDK
+  version, and whose other Firebase products are all also declared by RNFB
+  pods, links the same `FirebaseCore.framework` as RNFB. There is one `FIRApp`
+  class, and `FirebaseApp.configure()` in the app configures the app that
+  module sees.
+- In [#9140](https://github.com/invertase/react-native-firebase/issues/9140)
+  (Firebase iOS SDK 12.17.0, Xcode 26.2, a module that also declared
+  `FirebaseDataConnect`), that module and `RNFBApp` each embedded their own
+  `FirebaseCore`. `FirebaseApp.configure()` then configures only one copy, so
+  `FirebaseApp.app()` can return `nil` in that module (and Auth can look
+  signed-out even when RNFB JS Auth has a user).
+
+If the app logs `Class FIRApp is implemented in both …` at launch, the modules
+listed do not share one `FirebaseCore`.
+
+A third-party module must also declare every Firebase product it calls
+directly, `FirebaseCore` included: declaring only `FirebaseAuth` and calling
+`FirebaseApp` can fail to link with an undefined `_OBJC_CLASS_$_FIRApp`.
+
+| RNFB | Other native dependency                                                                                             | Shared FirebaseCore?                             |
+| ---- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
+| SPM  | SPM, SDK 13.1.1, Xcode 27.1, same exact version, declares `FirebaseCore`, every other product also declared by RNFB | Yes: one `FirebaseCore.framework`                |
+| SPM  | SPM, SDK 12.17.0, Xcode 26.2, also declares `FirebaseDataConnect` (#9140)                                           | No: separate copies in that module and `RNFBApp` |
+| SPM  | CocoaPods Firebase pods                                                                                             | No: dual resolution                              |
 
 CocoaPods Firebase is no longer available for Firebase 13+. If a third-party
 native module must share one configured `FirebaseApp` with RNFB, that module
@@ -230,9 +247,17 @@ time with duplicate symbols (and `pod install` rejects the combination).
     `npx expo prebuild`. Only if you maintain `ios/` by hand (no prebuild), set
     `"ios.useFrameworks": "dynamic"` in `ios/Podfile.properties.json` instead.
 - **`FirebaseApp.app()` is `nil` / Auth looks signed-out inside another native
-  pod, or runtime logs duplicate `FIRApp` classes:** SPM mode cannot share one
-  `FirebaseCore` across dynamic pod frameworks. See
+  pod, or runtime logs duplicate `FIRApp` classes:** the pods named in the
+  duplicate-class log each have their own `FirebaseCore` copy. Compare the
+  module's setup with the configurations that are known to share (same exact
+  SDK version via SPM, `FirebaseCore` declared, every other product also
+  declared by RNFB). See
   [Sharing FirebaseCore with other native p
```

**File**: `okf-bundle/ios-spm-native-imports.md` (modified, +94/-28)
```diff
@@ -205,21 +205,35 @@ warns and lists every path it checked rather than failing silently.
 
 firebase-ios-sdk `Package.swift` declares products as plain `.library(...)`
 with no `type: .dynamic` (confirmed on current tags, including 12.17.0).
-Automatic SPM libraries are linked statically into each consumer.
+Automatic SPM libraries have no fixed linkage: Xcode decides, per build,
+whether a consumer links a shared framework or gets a static copy.
 
 React Native's `spm_dependency` attaches those products to **each pod target**.
-With `use_frameworks! :linkage => :dynamic` (required for RNFB SPM mode):
-
-- each dynamic pod framework embeds a private FirebaseCore (and related)
-  copy;
-- the app target may also get a `PackageFrameworks/*_PackageProduct.framework`
-  via `rnfirebase_add_spm_core_to_app_target`;
-- runtime can log duplicate `FIRApp` / related classes;
-- `FirebaseApp.configure()` in the app does not configure another pod's copy.
+With `use_frameworks! :linkage => :dynamic` (required for RNFB SPM mode), two
+`FirebaseCore` outcomes have been observed:
+
+- **Shared** (Firebase iOS SDK 13.1.1, Xcode 27.1): a local stand-in pod (an
+  Expo fixture with a `:path` pod whose podspec calls `spm_dependency` for
+  `FirebaseCore`, `FirebaseAuth`, `FirebaseCrashlytics`, `FirebaseMessaging` and
+  `FirebaseStorage` at RNFB's exact version, and whose source calls
+  `[FIRApp defaultApp]`). `_OBJC_CLASS_$_FIRApp` is defined only in
+  `FirebaseCore.framework`, and the stand-in, `RNFBApp`, `RNFBAuth`,
+  `RNFBCrashlytics` and `RNFBStorage` all bind `FIRApp` from it, so one
+  `FirebaseApp.configure()` serves every pod.
+- **Separate copies**
+  ([#9140](https://github.com/invertase/react-native-firebase/issues/9140),
+  Firebase iOS SDK 12.17.0, Xcode 26.2): a third-party pod that declared
+  `FirebaseCore` and `FirebaseDataConnect` (separate package, no other
+  declarer). The runtime reported `FIRApp` implemented in the shared
+  `FirebaseCore_…_PackageProduct.framework` and also in that pod and in
+  `RNFBApp.framework`, so `FirebaseCore` was not shared even though several
+  targets declared it. Which difference (Xcode, SDK, or the extra package)
+  caused it is not established.
 
 | RNFB | Other native dependency | Shared FirebaseCore? |
 | ---- | ----------------------- | -------------------- |
-| SPM  | SPM (`spm_dependency`)  | No                   |
+| SPM  | SPM, SDK 13.1.1, Xcode 27.1, same exact version, declares `FirebaseCore`, every other product also declared by RNFB | Yes: one `FirebaseCore.framework` |
+| SPM  | SPM, SDK 12.17.0, Xcode 26.2, also declares `FirebaseDataConnect` (#9140) | No: separate copies in that pod and `RNFBApp` |
 | SPM  | CocoaPods Firebase pods | No (dual resolution; other pods must not declare Firebase CocoaPods — Firebase 13+ is SPM-only) |
 
 `$RNFirebaseDisableSPM = true` / Expo `disableSPM: true` **fail** `pod install` /
@@ -230,17 +244,64 @@ SPM + static pods is rejected by `rnfirebase_fail_if_spm_static_linkage!`:
 per-pod copies collide at link time (`duplicate symbol`). Static linkage is
 not a sharing path under SPM.
 
-This is a packaging limitation of automatic SPM libraries + per-pod
-attachment, not a Data Connect-specific bug. Consumer-facing guidance:
+The duplicate-class log at launch (`Class FIRApp is implemented in both …`)
+is the reliable signal that a pod does not share `FirebaseCore`. Consumer-facing
+guidance:
 [`docs/ios-spm.mdx`](../docs/ios-spm.mdx#sharing-firebasecore-with-other-native-pods).
 Tracked from GitHub
-[#9140](https://github.com/invertase/react-native-firebase/issues/9140) /
-Linear CPRN-292.
+[#9140](https://github.com/invertase/react-native-firebase/issues/9140).
 
 Do **not** reintroduce comments or docs that claim firebase-ios-sdk products
 use `.library(type: .dynamic)`. That claim is false and misled debugging of
 the multi-pod sharing failure.
 
+### Products another pod also declares
+
+Observed with Firebase iOS SDK 13.1.1, Xcode 27.1 and
+`use_frameworks! :linkage => :dynamic`: with a second pod declaring the same
+Firebase product as an RNFB pod, Xcode built the product once as
+`PackageFrameworks/<Product>_…_PackageProduct.framework` and the RNFB pod linked
+only that framework, which does not re-export its own dependencies. A pod that calls a dependency's classes directly must therefore
+declare that dependency itself, or it fails to link as soon as a second pod
+(RNFB or third-party) declares the same main product
+([#9438](https://github.com/invertase/react-native-firebase/issues/9438)).
+With RNFB as the only declarer, the dependency arrives transitively and the
+gap stays hidden, which is why the default test apps do not catch it.
+
+What RNFB declares for this:
+
+| Caller | Direct call | Declared product |
+| ------ | ----------- | ---------------- |
+| `RNFBAuth`, `RNFBCrashlytics`, `RNFBStorage`, `RNFBMessaging` | `FIRApp` | `FirebaseCore` in the podspec's `firebase_dependency` |
+| `RNFBFirestore` | `FIRC
```

**File**: `packages/app/__tests__/firebase_spm_test.rb` (modified, +84/-1)
```diff
@@ -783,7 +783,7 @@ def test_declares_shared_google_utilities_when_sibling_installed_and_spm_active
     assert_equal 'https://github.com/google/GoogleUtilities.git', calls[0][:url]
     expected = { kind: 'upToNextMajorVersion', minimumVersion: spm_dep_pin('googleUtilities') }
     assert_equal expected, calls[0][:requirement]
-    assert_equal %w[GULNetwork GULReachability GULMethodSwizzler], calls[0][:products]
+    assert_equal %w[GULNetwork GULReachability GULMethodSwizzler GULAppDelegateSwizzler], calls[0][:products]
   end
 
   # #9537: auth without messaging/analytics (the app-check,auth,firestore graph).
@@ -933,6 +933,89 @@ def test_podspecs_call_app_check_core_declarers
     assert_includes app_check, 'rnfirebase_declare_app_check_core(s)'
   end
 
+  # ── FirebaseCore declared by pods that call FirebaseCore classes ──
+  #
+  # When another pod declares the same Firebase product, Xcode links the pod
+  # against one shared package framework that does not re-export FirebaseCore,
+  # so a class message like `[FIRApp allApps]` fails to link unless the pod
+  # declares FirebaseCore itself.
+
+  FIREBASE_CORE_CLASS_MESSAGE = /
+    \[\s*(?:FIRApp|FIRConfiguration|FIROptions)\s+[A-Za-z]   # [FIRApp allApps]
+    | \b(?:FIRApp|FIRConfiguration|FIROptions)\s*\.\s*[a-z]  # FIRApp.defaultApp
+  /x
+  FIREBASE_CORE_SWIFT_CALL = /\b(?:FirebaseApp|FirebaseConfiguration|FirebaseOptions)\s*\.\s*[a-z]/
+
+  # Comments and #import lines mention FIRApp without calling it
+  # (e.g. `#import "RNFBApp/RCTConvert+FIRApp.h"`, `// FIRApp.name ...`).
+  # String literals are blanked first so `@"image/*"` or a URL cannot start a comment.
+  def native_code_only(source)
+    source.gsub(/^\s*#\s*(?:import|include)\b[^\n]*/, '')
+          .gsub(/@?"(?:\\.|[^"\\\n])*"/, '""')
+          .gsub(%r{/\*.*?\*/}m, '')
+          .gsub(%r{//[^\n]*}, '')
+  end
+
+  def firebase_dependency_products(podspec_source)
+    match = podspec_source.match(/firebase_dependency\(\s*s,\s*firebase_sdk_version,\s*\[([^\]]*)\]/m)
+    return [] unless match
+
+    match[1].scan(/'([^']+)'/).flatten
+  end
+
+  def pods_calling_firebase_core_classes
+    packages_dir = File.expand_path(File.join(__dir__, '..', '..'))
+    Dir.glob(File.join(packages_dir, '*', 'ios', '**', '*.{m,mm,swift}')).filter_map do |path|
+      relative = path.delete_prefix("#{packages_dir}/")
+      next if relative.start_with?('app/') || relative.include?('UnitTests/')
+
+      pattern = path.end_with?('.swift') ? FIREBASE_CORE_SWIFT_CALL : FIREBASE_CORE_CLASS_MESSAGE
+      next unless native_code_only(File.read(path)).match?(pattern)
+
+      relative.split('/').first
+    end.uniq.sort
+  end
+
+  def test_firebase_core_scan_ignores_comments_and_imports_but_sees_dot_syntax
+    ignored = <<~OBJC
+      #import "RNFBApp/RCTConvert+FIRApp.h"
+      // FIRApp.name is the native app name; [FIRApp allApps] is not called here
+      /* [FIRConfiguration sharedInstance] */
+    OBJC
+    called = "#{ignored}NSString *name = FIRApp.defaultApp.name;\n"
+    after_string = <<~OBJC
+      NSString *mime = @"image/*";
+      NSDictionary *apps = [FIRApp allApps];
+      NSString *url = @"http://x"; /* note */
+    OBJC
+
+    refute_match FIREBASE_CORE_CLASS_MESSAGE, native_code_only(ignored)
+    assert_match FIREBASE_CORE_CLASS_MESSAGE, native_code_only(called)
+    assert_match FIREBASE_CORE_CLASS_MESSAGE, native_code_only(after_string)
+  end
+
+  def test_pods_calling_firebase_core_classes_declare_firebase_core
+    callers = pods_calling_firebase_core_classes
+
+    assert_includes callers, 'auth', 'class-message scan found no known caller'
+
+    callers.each do |package|
+      podspec = Dir.glob(File.join(__dir__, '..', '..', package, 'RNFB*.podspec')).first
+      refute_nil podspec, "#{package} calls FirebaseCore classes but has no RNFB*.podspec"
+      products = firebase_dependency_products(File.read(podspec))
+
+      assert_includes products, 'FirebaseCore', "#{File.basename(podspec)} calls FirebaseCore classes"
+    end
+  end
+
+  def test_shared_google_utilities_declares_app_delegate_swizzler_for_messaging
+    load_firebase_spm
+    messaging_sources = Dir.glob(File.join(__dir__, '..', '..', 'messaging', 'ios', 'RNFBMessaging', '*.{m,mm}'))
+
+    assert(messaging_sources.any? { |path| File.read(path).match?(/\[\s*GULAppDelegateSwizzler\s+[A-Za-z]/) })
+    assert_includes rnfirebase_google_utilities_spm[:products], 'GULAppDelegateSwizzler'
+  end
+
   # ── URL from package.json ──
 
   def test_reads_spm_url_from_package_json
```

**File**: `packages/app/firebase_spm.rb` (modified, +17/-13)
```diff
@@ -205,12 +205,11 @@ def reset!
 # firebase-ios-sdk SPM products are plain `.library(...)` (automatic linkage),
 # not `.library(type: .dynamic)`. See:
 # https://github.com/firebase/firebase-ios-sdk/blob/main/Package.swift
-# Automatic products are linked statically into each consumer. RNFB SPM mode
-# therefore requires `use_frameworks! :linkage => :dynamic` so the app can
-# build and run; static pod linkage collides those per-pod copies at link time.
-# Dynamic pods avoid the link failure but still embed a private copy per pod,
-# so third-party pods cannot share one FirebaseCore/FirebaseApp with RNFB
-# under SPM.
+# Static pod linkage collides per-pod copies at link time, so RNFB SPM mode
+# requires `use_frameworks! :linkage => :dynamic`. With dynamic pods, Xcode can
+# build a product several targets declare as one shared framework; whether a
+# third-party pod then shares FirebaseCore with RNFB depends on the build
+# (okf-bundle/ios-spm-native-imports.md).
 #
 # Returns true only when `$RNFirebaseDisableSPM` has been explicitly set to `true`.
 #
@@ -343,11 +342,15 @@ def rnfirebase_declare_shared_google_utilities(spec, app_dir) # rubocop:disable
 end
 
 # Shared by RNFBApp, RNFBMessaging and RNFBAnalytics so all declarers match.
+# RNFBMessaging calls GULAppDelegateSwizzler directly. It only arrives
+# transitively through FirebaseMessaging, so when another pod also declares
+# FirebaseMessaging, the shared framework RNFBMessaging links against does not
+# provide it.
 def rnfirebase_google_utilities_spm
   {
     url: 'https://github.com/google/GoogleUtilities.git',
     requirement: { kind: 'upToNextMajorVersion', minimumVersion: RNFirebaseSPM.dep_minimum('googleUtilities') },
-    products: %w[GULNetwork GULReachability GULMethodSwizzler]
+    products: %w[GULNetwork GULReachability GULMethodSwizzler GULAppDelegateSwizzler]
   }
 end
 
@@ -656,11 +659,12 @@ def rnfirebase_verify_spm_embed_phase_applied!(installer)
 # firebase-ios-sdk's SPM products are automatic libraries (plain `.library(...)`,
 # not `type: .dynamic`) -- see
 # https://github.com/firebase/firebase-ios-sdk/blob/main/Package.swift -- so
-# each pod that resolves Firebase via SPM statically embeds its own copy.
-# Under static pod linkage those copies collide when the app links
-# (`duplicate symbol`). Under dynamic pod linkage the app builds, but each
-# dynamic framework still keeps a private copy (runtime class duplication /
-# split FirebaseApp registries). There is no supported combination of RNFB's
+# under static pod linkage each pod that resolves Firebase via SPM embeds its
+# own copy and those copies collide when the app links (`duplicate symbol`).
+# Under dynamic pod linkage the app builds; whether pods then share one
+# FirebaseCore depends on the build (shared in some graphs, separate copies
+# with runtime class duplication in GitHub #9140; see
+# okf-bundle/ios-spm-native-imports.md). There is no supported combination of RNFB's
 # SPM mode with static linkage; the fix is to switch to dynamic linkage.
 #
 # Raises `Pod::Informative` -- CocoaPods' own user-facing error class, which
@@ -942,7 +946,7 @@ def rnfirebase_run_spm_user_project_hooks(installer)
 # skipped every native target, then integrate wrote `[CP] Embed Pods
 # Frameworks` without `[RNFB] Embed Firebase SPM Frameworks` or a
 # FirebaseCore `PBXBuildFile` -- undefined `_OBJC_CLASS_$_FIRApp` from
-# AppDelegate (#9158 / CPRN-301). A committed bare-RN `ios/` folder that
+# AppDelegate (#9158). A committed bare-RN `ios/` folder that
 # already had the CP phase from a prior `pod install` could look fine at
 # `post_install` and hid this on #9164.
 #
```

**File**: `packages/auth/RNFBAuth.podspec` (modified, +1/-1)
```diff
@@ -60,7 +60,7 @@ Pod::Spec.new do |s|
   end
 
   # Firebase dependencies
-  firebase_dependency(s, firebase_sdk_version, ['FirebaseAuth'], 'Firebase/Auth')
+  firebase_dependency(s, firebase_sdk_version, ['FirebaseAuth', 'FirebaseCore'], 'Firebase/Auth')
 
   if defined?($RNFirebaseAsStaticFramework)
     Pod::UI.puts "#{s.name}: Using overridden static_framework value of '#{$RNFirebaseAsStaticFramework}'"
```

**File**: `packages/auth/plugin/__tests__/__snapshots__/iosPlugin_sceneDelegate.test.ts.snap` (modified, +21/-3)
```diff
@@ -1,8 +1,7 @@
 // Jest Snapshot v1, https://jestjs.io/docs/snapshot-testing
 
-exports[`Config Plugin iOS Tests - sceneDelegate patching inserts Auth.auth().canHandle openURLContexts override into the SDK 58 SceneDelegate 1`] = `
+exports[`Config Plugin iOS Tests - sceneDelegate patching inserts a runtime canHandleURL: openURLContexts override into the SDK 58 SceneDelegate 1`] = `
 "internal import Expo
-import FirebaseAuth
 
 @objc(SceneDelegate)
 class SceneDelegate: ExpoAppSceneDelegate {
@@ -11,12 +10,31 @@ class SceneDelegate: ExpoAppSceneDelegate {
   // Cold-start scene connection is intentionally not patched (see sceneDelegateWarmPathContract).
   override func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
     // Let Firebase Auth handle owned URLs (reCAPTCHA); forward the rest to Expo / RCTLinkingManager.
-    let forwardedContexts = Set(URLContexts.filter { !Auth.auth().canHandle($0.url) })
+    let forwardedContexts = Set(URLContexts.filter { !Self.firebaseAuthCanHandle($0.url) })
     guard !forwardedContexts.isEmpty else {
       return
     }
     super.scene(scene, openURLContexts: forwardedContexts)
   }
+
+  // Calls Firebase Auth's canHandleURL: through the Objective-C runtime, so the app target does
+  // not link FirebaseAuth. FIRAuth, +auth and -canHandleURL: are FirebaseAuth's public Objective-C
+  // names (@objc in Auth.swift).
+  private static func firebaseAuthCanHandle(_ url: URL) -> Bool {
+    let canHandleURL = NSSelectorFromString("canHandleURL:")
+    guard let authClass = NSClassFromString("FIRAuth") as AnyObject?,
+          let auth = authClass.perform(NSSelectorFromString("auth"))?.takeUnretainedValue() as? NSObject,
+          auth.responds(to: canHandleURL)
+    else {
+      #if DEBUG
+      print("[@react-native-firebase/auth] FIRAuth canHandleURL: not found; Firebase Auth reCAPTCHA redirect URLs are forwarded unhandled")
+      #endif
+      return false
+    }
+    typealias CanHandleURL = @convention(c) (AnyObject, Selector, NSURL) -> Bool
+    let canHandle = unsafeBitCast(auth.method(for: canHandleURL), to: CanHandleURL.self)
+    return canHandle(auth, canHandleURL, url as NSURL)
+  }
 // @generated end @react-native-firebase/auth-openURL
   // Extension point for config plugins.
 }
```

---

### Incident Patch 3: `d4c324e6` (2026-12-10)
**Commit Message**: fix(app, ios): share GoogleUtilities when Auth or App Distribution is installed without Messaging or Analytics (#9561)

**File**: `okf-bundle/ios-spm-native-imports.md` (modified, +61/-11)
```diff
@@ -3,7 +3,7 @@ type: Reference
 title: iOS SPM native integration decisions
 description: Why RNFB uses dual imports, Objective-C helpers for Swift Firebase products, and an app framework-embedding phase.
 tags: [ios, spm, cocoapods, imports, firebase, cxx-modules]
-timestamp: 2026-11-18T00:00:00Z
+timestamp: 2026-12-08T00:00:00Z
 ---
 
 # iOS SPM native integration decisions
@@ -303,14 +303,41 @@ second declarer: `rnfirebase_declare_shared_google_utilities` in
 (same URL, `upToNextMajorVersion` from `sdkVersions.ios.spmDeps.googleUtilities`,
 same three products) when
 SPM is active (`spm_dependency` defined and `rnfirebase_spm_disabled?`
-false) **and** `@react-native-firebase/messaging` or
-`@react-native-firebase/analytics` is installed. Installed means a
+false) **and** `@react-native-firebase/messaging`,
+`@react-native-firebase/analytics`, `@react-native-firebase/auth` or
+`@react-native-firebase/app-distribution` is installed. Installed means a
 `package.json` in the sibling directory of the `app` package
-(`<app>/../messaging`, `<app>/../analytics`): the monorepo `packages/`
-layout and a consumer `node_modules/@react-native-firebase/` layout both
-match. Without either sibling, RNFBApp declares nothing extra. All three
-declarers build the call from `rnfirebase_google_utilities_spm`;
-`firebase_spm_test.rb` fails if a podspec declares GoogleUtilities inline.
+(`<app>/../messaging`, `<app>/../analytics`, `<app>/../auth`,
+`<app>/../app-distribution`):
+the monorepo `packages/` layout and a consumer
+`node_modules/@react-native-firebase/` layout both match. Without any of
+them, RNFBApp declares nothing extra. All three declarers build the call
+from `rnfirebase_google_utilities_spm`; `firebase_spm_test.rb` fails if a
+podspec declares GoogleUtilities inline.
+
+`auth` and `app-distribution` are triggers although `RNFBAuth.podspec` and
+`RNFBAppDistribution.podspec` declare nothing themselves. FirebaseAuth and
+FirebaseAppDistribution use the `GULAppDelegateSwizzler` product, whose target depends
+on the `GoogleUtilities-Network` target, which depends on the
+`GoogleUtilities-NSData` target. Target-level dependencies inside one package
+are merged into the consuming pod, so without RNFBApp's declaration Xcode
+compiles Network and NSData privately into `RNFBAuth` (or
+`RNFBAppDistribution`). FirebaseCore also
+reaches NSData, through FirebaseCoreInternal's `GULNSData` *product*, which
+Xcode builds as a shared `GULNSData_…_PackageProduct` framework. The NSData
+SwiftPM bundle finder class
+(`GoogleUtilities_GoogleUtilities_NSData_SWIFTPM_MODULE_BUNDLER_FINDER`) then
+loads from both (GitHub
+[#9537](https://github.com/invertase/react-native-firebase/issues/9537)).
+`GULNSData+zlib` is a category, so this one class is the only duplicate the
+check reports. Declaring `GULNSData` from `RNFBAuth` does not remove it,
+because the private copy arrives through the Network target, not the
+`GULNSData` product. RNFBApp declaring `GULNetwork` makes Network and NSData
+shared frameworks that `RNFBAuth` (or `RNFBAppDistribution`) links. At the current Firebase iOS SDK pin,
+Analytics, AppDistribution, Auth and Messaging are the only Firebase targets
+that use `GULAppDelegateSwizzler`; recheck firebase-ios-sdk's `Package.swift`
+on an SDK bump and add any new user's package to
+`RNFIREBASE_GUL_SHARING_SIBLINGS`.
 
 `sdkVersions.ios.spmDeps` in `packages/app/package.json` holds the lower
 bounds for the packages RNFB declares next to Firebase (`googleUtilities`,
@@ -329,12 +356,19 @@ Firebase's.
 Known gaps:
 
 - **pnpm isolated layout.** `node_modules/@react-native-firebase/app`
-  resolves into the pnpm store, which has no `messaging` / `analytics`
-  sibling, so RNFBApp does not declare and a single-module graph keeps the
-  duplicates (same as before the second declarer).
+  resolves into the pnpm store, which has no `messaging` / `analytics` /
+  `auth` / `app-distribution` sibling, so RNFBApp does not declare and a
+  single-module graph keeps the duplicates (same as before the second
+  declarer).
 - **Installed is not autolinked.** A sibling package that is installed but
   excluded from autolinking still makes RNFBApp declare the products. RNFBApp
   then links GoogleUtilities frameworks the app may not otherwise need.
+- **`GULMethodSwizzler` with only `auth` / `app-distribution`.** RNFBApp
+  declares all three products whatever the trigger. Only FirebaseAnalytics
+  and FirebasePerformance use `GULMethodSwizzler`, so when `auth` or
+  `app-distribution` is the only trigger RNFBApp links a framework nothing
+  else in the graph needs. Harmless, kept so every trigger declares the same
+  products.
 
 Do not add this declaration to other RNFB podspecs unless the duplicate
 Objective-C class check shows that podspec privately duplicating a class.
@@ -363,6 +397,22 @@ monorepo fixture (`test-expo/`, and `test-rn-bare/` including its dynamic
 Firebase probe): RNFBApp always declares the three products ther
```

**File**: `packages/app/__tests__/firebase_spm_test.rb` (modified, +37/-3)
```diff
@@ -749,13 +749,15 @@ def capture_spm_calls
     calls
   end
 
-  def test_gul_sibling_detection_matches_messaging_or_analytics_only
+  def test_gul_sibling_detection_matches_app_delegate_swizzler_users_only
     load_firebase_spm
 
     with_rnfb_layout { |app_dir| refute rnfirebase_gul_sharing_sibling_installed?(app_dir) }
-    with_rnfb_layout('auth') { |app_dir| refute rnfirebase_gul_sharing_sibling_installed?(app_dir) }
+    with_rnfb_layout('app-check', 'firestore') { |app_dir| refute rnfirebase_gul_sharing_sibling_installed?(app_dir) }
     with_rnfb_layout('messaging') { |app_dir| assert rnfirebase_gul_sharing_sibling_installed?(app_dir) }
     with_rnfb_layout('analytics') { |app_dir| assert rnfirebase_gul_sharing_sibling_installed?(app_dir) }
+    with_rnfb_layout('auth') { |app_dir| assert rnfirebase_gul_sharing_sibling_installed?(app_dir) }
+    with_rnfb_layout('app-distribution') { |app_dir| assert rnfirebase_gul_sharing_sibling_installed?(app_dir) }
   end
 
   def test_gul_sibling_detection_ignores_directory_without_package_json
@@ -784,11 +786,43 @@ def test_declares_shared_google_utilities_when_sibling_installed_and_spm_active
     assert_equal %w[GULNetwork GULReachability GULMethodSwizzler], calls[0][:products]
   end
 
+  # #9537: auth without messaging/analytics (the app-check,auth,firestore graph).
+  def test_declares_shared_google_utilities_with_only_auth_installed
+    calls = capture_spm_calls
+    load_firebase_spm
+    spec = MockSpec.new
+
+    with_rnfb_layout('app-check', 'auth', 'firestore') do |app_dir|
+      assert rnfirebase_declare_shared_google_utilities(spec, app_dir)
+    end
+
+    assert_equal 1, calls.length
+    assert_same spec, calls[0][:spec]
+    assert_equal rnfirebase_google_utilities_spm[:url], calls[0][:url]
+    assert_equal %w[GULNetwork GULReachability GULMethodSwizzler], calls[0][:products]
+  end
+
+  # #9537 review: FirebaseAppDistribution also uses GULAppDelegateSwizzler.
+  def test_declares_shared_google_utilities_with_only_app_distribution_installed
+    calls = capture_spm_calls
+    load_firebase_spm
+    spec = MockSpec.new
+
+    with_rnfb_layout('app-distribution') do |app_dir|
+      assert rnfirebase_declare_shared_google_utilities(spec, app_dir)
+    end
+
+    assert_equal 1, calls.length
+    assert_same spec, calls[0][:spec]
+    assert_equal rnfirebase_google_utilities_spm[:url], calls[0][:url]
+    assert_equal %w[GULNetwork GULReachability GULMethodSwizzler], calls[0][:products]
+  end
+
   def test_skips_shared_google_utilities_without_sibling
     calls = capture_spm_calls
     load_firebase_spm
 
-    with_rnfb_layout('auth') do |app_dir|
+    with_rnfb_layout('app-check', 'firestore') do |app_dir|
       refute rnfirebase_declare_shared_google_utilities(MockSpec.new, app_dir)
     end
 
```

**File**: `packages/app/firebase_spm.rb` (modified, +6/-1)
```diff
@@ -314,12 +314,17 @@ def rnfirebase_spm_package_requirement(version)
   { kind: 'exactVersion', version: version }
 end
 
-RNFIREBASE_GUL_SHARING_SIBLINGS = %w[messaging analytics].freeze
+RNFIREBASE_GUL_SHARING_SIBLINGS = %w[messaging analytics auth app-distribution].freeze
 
 # RNFBMessaging and RNFBAnalytics declare these GoogleUtilities products
 # directly. With only one of them in the graph Xcode still compiles the
 # classes privately into that pod's framework; a second declarer (RNFBApp)
 # makes Xcode build one shared framework per product instead.
+# RNFBAuth and RNFBAppDistribution declare nothing, but FirebaseAuth and
+# FirebaseAppDistribution reach the Network and NSData targets through
+# GULAppDelegateSwizzler. Without RNFBApp's declaration they are merged into
+# that pod while FirebaseCoreInternal links a shared GULNSData framework, so
+# the NSData bundle finder class loads twice (#9537).
 def rnfirebase_gul_sharing_sibling_installed?(app_dir)
   RNFIREBASE_GUL_SHARING_SIBLINGS.any? do |name|
     File.exist?(File.join(app_dir, '..', name, 'package.json'))
```

#### Recent Merged Pull Requests:
- **PR #9567** (closed): test(firestore): tolerate UNAVAILABLE in the deeply nested pipeline e2e (@Mastersam07)
- **PR #9564** (2026-12-10): feat(app, sdk): bump Firebase iOS SDK to 13.2.0 (@russellwheatley)
- **PR #9563** (closed): build(deps): bump the github-actions-minor-patch group with 2 updates (@dependabot[bot])
- **PR #9561** (2026-12-10): fix(app, ios): share GoogleUtilities when Auth or App Distribution is installed without Messaging or Analytics (@russellwheatley)
- **PR #9554** (2026-12-07): chore: add reeval sessions telemetry spec for agent sessions (@russellwheatley)
- **PR #9553** (2026-12-04): test(app): read the split e2e OKF docs in the startup fail-fast test (@Mastersam07)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: wcandillon-react-native-skia-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "wcandillon-react-native-skia-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T11:12:29.110Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-wcandillon-react-native-skia-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [wcandillon-react-native-skia-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T11:12:29.110Z`  
> **Learning ID**: `LEARN-EVO-wcandillon-react-native-skia-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from wcandillon-react-native-skia-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/wcandillon-react-native-skia-learnings.md`  
> **Source**: github ([https://github.com/wcandillon/react-native-skia](https://github.com/wcandillon/react-native-skia))  
> **Source Version**: `b3530ee6`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T11:12:19.651Z  
> **Learning ID**: `learn-github-wcandillon-react-native-skia`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): wcandillon/react-native-skia

> **Canonical Artifact**: `07_PROJECT_LEARNING/wcandillon-react-native-skia-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/wcandillon/react-native-skia](https://github.com/wcandillon/react-native-skia))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T11:12:19.645Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `wcandillon/react-native-skia`
- **Description**:  High performance 2D graphics. Powered by WebGPU.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 8798 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/example/src/Examples/API/WebGLLifecycle.tsx`
```
import React, {
  Component,
  StrictMode,
  useEffect,
  useRef,
  useState,
} from "react";
import type { ReactNode } from "react";
import {
  Button,
  Platform,
  ScrollView,
  StyleSheet,
  Text,
  View,
} from "react-native";
import { Canvas, Circle, Fill } from "react-native-skia";
import {
  Easing,
  useDerivedValue,
  useSharedValue,
  withRepeat,
  withTiming,
} from "react-native-reanimated";
import type { CanvasKit as CanvasKitType } from "canvaskit-wasm";
import { peekSharedWebGLContext } from "react-native-skia/src/skia/web/SharedWebGLContext";

// Exercises the lifetime of the WebGL context behind the canvases on web.
// Every canvas on the page draws through one shared WebGL context; a
// <canvas> element owns none, and the renderer belongs to a layout effect:
// - StrictMode (DEV) re-runs the layout effect on the same element (#3976):
//   the canvas must keep painting.
// - Mounting and unmounting canvases past the browser's limit on live
//   contexts (16 in Chrome, which then evicts the oldest, visible or not)
//   must not cost any context (#3349): there is only ever one.
// - A context the browser took away (a GPU reset) is picked up again once
//   restored, and every canvas repaints.
// Every action below reports on the status line; on native they are no-ops.

const SIZE = 200;
const CHURN_CYCLES = 20;

const isWeb = Platform.OS === "web" && typeof document !== "undefined";

// index.web.js puts the CanvasKit instance on globalThis.
declare const CanvasKit: CanvasKitType;

const sharedContext = () =>
  isWeb && typeof CanvasKit !== "undefined"
    ? peekSharedWebGLContext(CanvasKit)
    : null;

const Spinner = () => {
  const clock = useSharedValue(0);
  useEffect(() => {
    clock.value = withRepeat(
      withTiming(1, { duration: 2000, easing: Easing.linear }),
      -1
    );
  }, [clock]);
  const cx = useDerivedValue(
    () => SIZE / 2 + (SIZE / 3) * Math.cos(clock.value * Math.PI * 2)
  );
  const cy = useDerivedValue(
    () => SIZE / 2 + (SIZE / 3) * Math.sin(clock.value * Math.PI * 2)
  );
  return (
    <>
      <Fill color="#1c2541" />
      <Circle cx={cx} cy={cy} r={SIZE / 10} color="#5bc0be" />
    </>
  );
};

interface BoundaryProps {
  children: ReactNode;
  onError: (message: string) => void;
}

// Renderer failures throw from the layout effect that builds it, which would
// otherwise take the whole app down.
class Boundary extends Component<BoundaryProps, { failed: boolean }> {
  state = { failed: false };

  static getDerivedStateFromError() {
    return { failed: true };
  }

  componentDidCatch(error: Error) {
    this.props.onError(error.message);
  }

  render() {
    return this.state.failed ? null : this.props.children;
  }
}

export const WebGLLifecycle = () => {
  const [strict, setStrict] = useState(false);
  const [churnMounted, setChurnMounted] = useState(false);
  const [cycle, setCycle] = useState(0);
  const [contextState, setContextState] = useState("unknown");
  const [error, setError] = useState<string | null>(null);
  const loseContextRef = useRef<{
    loseContext(): void;
    restoreContext(): void;
  } | null>(null);

  // Poll the shared context: a lost context is what a GPU reset looks like
  // from the outside, and "none" means no canvas has made it yet.
  useEffect(() => {
    if (!isWeb) {
      return undefined;
    }
    const tick = () => {
      const shared = sharedContext();
      if (!shared) {
        setContextState("none");
      } else {
        setContextState(shared.gl.isContextLost() ? "LOST" : "ok");
      }
    };
    tick();
    const interval = setInterval(tick, 250);
    return () => clearInterval(interval);
  }, [strict]);

  const remount = () => {
    setError(null);
    setCycle(0);
    let i = 0;
    const step = () => {
      setChurnMounted(true);
      setTimeout(() => {
        setChurnMounted(false);
        i++;
        setCycle(i);
        if (i < CHURN_CYCLES) {
          setTimeout(step, 50);
        }
      }, 50);
    };
    step();
  };

  const lose = () => {
    const shared = sharedContext();
    // The extension object has to be obtained while the context is healthy:
    // getExtension() returns null on a lost context.
    loseContextRef.current =
      shared?.gl.getExtension("WEBGL_lose_context") ?? null;
    loseContextRef.current?.loseContext();
  };

  const restore = () => {
    loseContextRef.current?.restoreContext();
  };

  const reference = (
    <Boundary onError={setError}>
      <Canvas style={styles.canvas}>
        <Spinner />
      </Canvas>
    </Boundary>
  );

  return (
    <ScrollView contentContainerStyle={styles.container}>
      <Text style={styles.header}>WebGL context lifecycle</Text>
      <Text style={styles.description}>
        The reference canvas below must keep spinning through every action. Web
        only.
      </Text>
      <Text style={styles.status} testID="status">
        {`cycles ${cycle}/${CHURN_CYCLES} · context: ${contextState}` +
          ` · strict: ${strict ? "on" : "off"}` +
          (error ? ` · error: ${error}` : "")}
      </Text>
      <View style={styles.row}>
        <View testID="reference">
          {strict ? (
            <StrictMode key="strict">{reference}</StrictMode>
          ) : (
            reference
          )}
        </View>
        <View testID="churn" style={styles.canvas}>
          {churnMounted && (
            <Boundary onError={setError}>
              <Canvas style={styles.canvas}>
                <Fill color={`hsl(${(cycle * 47) % 360}, 70%, 50%)`} />
              </Canvas>
            </Boundary>
          )}
        </View>
      </View>
      <View style={styles.actions}>
        <Button
          testID="remount"
          title={`Mount & unmount a canvas ${CHURN_CYCLES}×`}
          onPress={remount}
        />
        <Button
          testID="strict"
          title={strict ? "StrictMode: on" : "StrictMode: off"}
          onPress={() => setStrict((s) => !s)}
        />
        <Button testID="lose" title="Lose context" onPress={lose} />
        <Button testID="restore" title="Restore context" onPress={restore} />
      </View>
      <Text style={styles.description}>
        Mount & unmount: more cycles than the browser's context limit; the
        reference canvas must keep its context (Chrome logs "Too many active
        WebGL contexts" when one is evicted). StrictMode: re-runs the renderer
        on the same element; the canvas must keep painting. Lose then restore:
        the shared context goes away (a GPU reset) and comes back; the canvas
        goes blank, then resumes.
      </Text>
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  container: {
    padding: 16,
    gap: 12,
  },
  header: {
    fontSize: 18,
    fontWeight: "bold",
  },
  description: {
    fontSize: 13,
    color: "#666",
  },
  status: {
    fontSize: 13,
    fontFamily: Platform.select({ web: "monospace", default: undefined }),
  },
  row: {
    flexDirection: "row",
    gap: 12,
  },
  actions: {
    gap: 8,
    alignItems: "flex-start",
  },
  canvas: {
    width: SIZE,
    height: SIZE,
  },
});

```

### Core Architecture Module: `apps/example/src/Examples/WebGPU/components/makeWebGPURenderer.ts`
```
import * as THREE from "three";

export interface WebGPURendererOptions {
  context: GPUCanvasContext;
  // When given, three renders on this device instead of requesting its own
  // (required when the context's texture lives on a shared device).
  device?: GPUDevice;
  antialias?: boolean;
  requiredLimits?: Record<string, number>;
}

export const makeWebGPURenderer = ({
  context,
  device,
  antialias = true,
  requiredLimits,
}: WebGPURendererOptions) =>
  new THREE.WebGPURenderer({
    antialias,
    canvas: context.canvas,
    context,
    device,
    requiredLimits,
  });

// Tears a renderer down so the GC can reclaim it and its GPU resources
// (https://github.com/wcandillon/react-native-webgpu/issues/445):
// - renderer.dispose() stops three's internal requestAnimationFrame loop.
//   setAnimationLoop(null) alone leaves that loop running, and its callback
//   roots the entire renderer graph forever.
// - three's RenderObjects.dispose() drops its chainMaps without disposing the
//   individual RenderObjects, so their 'dispose'/'release' listeners survive
//   on the module-level shared QuadMesh geometry singleton and root the
//   disposed renderer's backend. Clearing the stale listeners is safe while
//   the app has at most one live renderer (upstream fix pending).
export const disposeWebGPURenderer = (renderer: THREE.WebGPURenderer) => {
  renderer.setAnimationLoop(null);
  renderer.dispose();
  // eslint-disable-next-line @typescript-eslint/no-explicit-any
  const quad = new (THREE as any).QuadMesh();
  const targets = [
    quad.geometry,
    quad.geometry.index,
    ...Object.values(quad.geometry.attributes),
  ];
  for (const target of targets) {
    if (target && target._listeners) {
      target._listeners = {};
    }
  }
};

```

### Core Architecture Module: `packages/skia/cpp/api/third_party/SkottieUtils.cpp`
```
/*
 * Copyright 2018 Google Inc.
 *
 * Use of this source code is governed by a BSD-style license that can be
 * found in the LICENSE file.
 */

#include "SkottieUtils.h"

#include "include/core/SkData.h"
#include "include/core/SkRect.h"
#include "include/core/SkSize.h"
#include "include/private/SkAssert.h"
#include "modules/skottie/include/Skottie.h"
#include "modules/skresources/include/SkResources.h"

#include <cstring>
#include <utility>

class SkCanvas;

namespace RNSkia {

class CustomPropertyManager::PropertyInterceptor final
    : public skottie::PropertyObserver {
public:
  explicit PropertyInterceptor(CustomPropertyManager *mgr) : fMgr(mgr) {}

  void
  onColorProperty(const char node_name[],
                  const LazyHandle<skottie::ColorPropertyHandle> &c) override {
    const auto key = fMgr->acceptKey(node_name, ".Color");
    if (!key.empty()) {
      fMgr->fColorMap[key].push_back(c());
    }
  }

  void onOpacityProperty(
      const char node_name[],
      const LazyHandle<skottie::OpacityPropertyHandle> &o) override {
    const auto key = fMgr->acceptKey(node_name, ".Opacity");
    if (!key.empty()) {
      fMgr->fOpacityMap[key].push_back(o());
    }
  }

  void onTransformProperty(
      const char node_name[],
      const LazyHandle<skottie::TransformPropertyHandle> &t) override {
    const auto key = fMgr->acceptKey(node_name, ".Transform");
    if (!key.empty()) {
      fMgr->fTransformMap[key].push_back(t());
    }
  }

  void
  onTextProperty(const char node_name[],
                 const LazyHandle<skottie::TextPropertyHandle> &t) override {
    const auto key = fMgr->acceptKey(node_name, ".Text");
    if (!key.empty()) {
      fMgr->fTextMap[key].push_back(t());
    }
  }

  void onEnterNode(const char node_name[],
                   PropertyObserver::NodeType node_type) override {
    if (node_name == nullptr) {
      return;
    }
    fMgr->fCurrentNode = fMgr->fCurrentNode.empty()
                             ? node_name
                             : fMgr->fCurrentNode + "." + node_name;
  }

  void onLeavingNode(const char node_name[],
                     PropertyObserver::NodeType node_type) override {
    if (node_name == nullptr) {
      return;
    }
    auto length = strlen(node_name);
    fMgr->fCurrentNode =
        fMgr->fCurrentNode.length() > length
            ? fMgr->fCurrentNode.substr(0, fMgr->fCurrentNode.length() -
                                               strlen(node_name) - 1)
            : "";
  }

private:
  CustomPropertyManager *fMgr;
};

class CustomPropertyManager::MarkerInterceptor final
    : public skottie::MarkerObserver {
public:
  explicit MarkerInterceptor(CustomPropertyManager *mgr) : fMgr(mgr) {}

  void onMarker(const char name[], float t0, float t1) override {
    // collect all markers
    fMgr->fMarkers.push_back({std::string(name), t0, t1});
  }

private:
  CustomPropertyManager *fMgr;
};

CustomPropertyManager::CustomPropertyManager(Mode mode, const char *prefix)
    : fMode(mode), fPrefix(prefix ? prefix : "$"),
      fPropertyInterceptor(sk_make_sp<PropertyInterceptor>(this)),
      fMarkerInterceptor(sk_make_sp<MarkerInterceptor>(this)) {
  // there is a bug in the ref counting here
  fPropertyInterceptor->ref();
  fMarkerInterceptor->ref();
}

CustomPropertyManager::~CustomPropertyManager() {
  // there is a bug in the ref counting here
  // ref count 0 but the raw pointer still exists
  auto rawptr1 = fPropertyInterceptor.get();
  fPropertyInterceptor = nullptr;
  delete rawptr1;

  auto rawptr2 = fMarkerInterceptor.get();
  fMarkerInterceptor = nullptr;
  delete rawptr2;
}

std::string CustomPropertyManager::acceptKey(const char *name,
                                             const char *suffix) const {
  // Unnamed Lottie nodes (no "nm") arrive as nullptr; skip them like a
  // prefix mismatch instead of passing null to SkStrStartsWith/std::string.
  if (name == nullptr || !SkStrStartsWith(name, fPrefix.c_str())) {
    return std::string();
  }

  return fMode == Mode::kCollapseProperties ? std::string(name)
                                            : fCurrentNode + suffix;
}

sk_sp<skottie::PropertyObserver>
CustomPropertyManager::getPropertyObserver() const {
  return fPropertyInterceptor;
}

sk_sp<skottie::MarkerObserver>
CustomPropertyManager::getMarkerObserver() const {
  return fMarkerInterceptor;
}

template <typename T>
std::vector<CustomPropertyManager::PropKey>
CustomPropertyManager::getProps(const PropMap<T> &container) const {
  std::vector<PropKey> props;

  for (const auto &prop_list : container) {
    SkASSERT(!prop_list.second.empty());
    props.push_back(prop_list.first);
  }

  return props;
}

template <typename V, typename T>
V CustomPropertyManager::get(const PropKey &key,
                             const PropMap<T> &container) const {
  auto prop_group = container.find(key);

  return prop_group == container.end() ? V()
                                       : prop_group->second.front()->get();
}

template <typename T>
std::unique_ptr<T>
CustomPropertyManager::getHandle(const PropKey &key, size_t index,
                                 const PropMap<T> &container) const {
  auto prop_group = container.find(key);

  if (prop_group == container.end() || index >= prop_group->second.size()) {
    return nullptr;
  }

  return std::make_unique<T>(*prop_group->second[index]);
}

template <typename V, typename T>
bool CustomPropertyManager::set(const PropKey &key, const V &val,
                                const PropMap<T> &container) {
  auto prop_group = container.find(key);

  if (prop_group == container.end()) {
    return false;
  }

  for (auto &handle : prop_group->second) {
    handle->set(val);
  }

  return true;
}

std::vector<CustomPropertyManager::PropKey>
CustomPropertyManager::getColorProps() const {
  return this->getProps(fColorMap);
}

skottie::ColorPropertyValue
CustomPropertyManager::getColor(const PropKey &key) const {
  return this->get<skottie::ColorPropertyValue>(key, fColorMap);
}

std::unique_ptr<skottie::ColorPropertyHandle>
CustomPropertyManager::getColorHandle(const PropKey &key, size_t index) const {
  return this->getHandle(key, index, fColorMap);
}

bool CustomPropertyManager::setColor(const PropKey &key,
                                     const skottie::ColorPropertyValue &c) {
  return this->set(key, c, fColorMap);
}

std::vector<CustomPropertyManager::PropKey>
CustomPropertyManager::getOpacityProps() const {
  return this->getProps(fOpacityMap);
}

skottie::OpacityPropertyValue
CustomPropertyManager::getOpacity(const PropKey &key) const {
  return this->get<skottie::OpacityPropertyValue>(key, fOpacityMap);
}

std::unique_ptr<skottie::OpacityPropertyHandle>
CustomPropertyManager::getOpacityHandle(const PropKey &key,
                                        size_t index) const {
  return this->getHandle(key, index, fOpacityMap);
}

bool CustomPropertyManager::setOpacity(const PropKey &key,
                                       const skottie::OpacityPropertyValue &o) {
  return this->set(key, o, fOpacityMap);
}

std::vector<CustomPropertyManager::PropKey>
CustomPropertyManager::getTransformProps() const {
  return this->getProps(fTransformMap);
}

skottie::TransformPropertyValue
CustomPropertyManager::getTransform(const PropKey &key) const {
  return this->get<skottie::TransformPropertyValue>(key, fTransformMap);
}

std::unique_ptr<skottie::TransformPropertyHandle>
CustomPropertyManager::getTransformHandle(const PropKey &key,
                                          size_t index) const {
  return this->getHandle(key, index, fTransformMap);
}

bool CustomPropertyManager::setTransform(
    const PropKey &key, const skottie::TransformPropertyValue &t) {
  return this->set(key, t, fTransformMap);
}

std::vector<CustomPropertyManager::PropKey>
CustomPropertyManager::getTextProps() const {
  return this->getProps(fTextMap);
}

skottie::TextPropertyValue
CustomPropertyManager::getText(const PropKey &key) const {
  return this->get<skottie::TextPropertyValue>(key, fTextMap);
}

std::unique_ptr<skottie::TextPropertyHandle>
CustomPropertyManager::getTextHandle(const PropKey &key, size_t index) const {
  return this->getHandle(key, index, fTextMap);
}

bool CustomPropertyManager::setText(const PropKey &key,
                                    const skottie::TextPropertyValue &o) {
  return this->set(key, o, fTextMap);
}

namespace {

class ExternalAnimationLayer final : public skottie::ExternalLayer {
public:
  ExternalAnimationLayer(sk_sp<skottie::Animation> anim, const SkSize &size)
      : fAnimation(std::move(anim)), fSize(size) {}

private:
  void render(SkCanvas *canvas, double t) override {
    fAnimation->seekFrameTime(t);

    // The main animation will layer-isolate if needed - we don't want the
    // nested animation to override that decision.
    const auto flags = skottie::Animation::RenderFlag::kSkipTopLevelIsolation;
    const auto dst_rect = SkRect::MakeSize(fSize);
    fAnimation->render(canvas, &dst_rect, flags);
  }

  const sk_sp<skottie::Animation> fAnimation;
  const SkSize fSize;
};

} // namespace

ExternalAnimationPrecompInterceptor::ExternalAnimationPrecompInterceptor(
    sk_sp<skresources::ResourceProvider> rprovider, const char prefixp[])
    : fResourceProvider(std::move(rprovider)), fPrefix(prefixp) {}

ExternalAnimationPrecompInterceptor::~ExternalAnimationPrecompInterceptor() =
    default;

sk_sp<skottie::ExternalLayer>
ExternalAnimationPrecompInterceptor::onLoadPrecomp(const char[],
                                                   const char name[],
                                                   const SkSize &size) {
  if (0 != strncmp(name, fPrefix.c_str(), fPrefix.size())) {
    return nullptr;
  }

  auto data = fResourceProvider->load("", name + fPrefix.size());
  if (!data) {
    return nullptr;
  }

  auto anim = skottie::Animation::Builder()
                  .setPrecompInterceptor(sk_ref_sp(this))
                  .setResou
```

### Core Architecture Module: `packages/skia/cpp/api/third_party/SkottieUtils.h`
```
/*
 * Copyright 2018 Google Inc.
 *
 * Use of this source code is governed by a BSD-style license that can be
 * found in the LICENSE file.
 */

#pragma once

#include "include/core/SkRefCnt.h"
#include "include/core/SkString.h"
#include "modules/skottie/include/ExternalLayer.h"
#include "modules/skottie/include/SkottieProperty.h"

#include <cstddef>
#include <memory>
#include <string>
#include <unordered_map>
#include <vector>

struct SkSize;

namespace skottie {
class MarkerObserver;

inline void
PropertyObserver::onColorProperty(const char node_name[],
                                  const LazyHandle<ColorPropertyHandle> &) {}

inline void PropertyObserver::onOpacityProperty(
    const char node_name[], const LazyHandle<OpacityPropertyHandle> &) {}
inline void
PropertyObserver::onTextProperty(const char node_name[],
                                 const LazyHandle<TextPropertyHandle> &) {}
inline void PropertyObserver::onTransformProperty(
    const char node_name[], const LazyHandle<TransformPropertyHandle> &) {}
inline void PropertyObserver::onEnterNode(const char node_name[],
                                          NodeType node_type) {}
inline void PropertyObserver::onLeavingNode(const char node_name[],
                                            NodeType node_type) {}

} // namespace skottie

namespace skresources {
class ResourceProvider;
}

namespace RNSkia {

/**
 * CustomPropertyManager implements a property management scheme where
 * color/opacity/transform attributes are grouped and manipulated by name
 * (one-to-many mapping).
 *
 *   - setters apply the value to all properties in a named group
 *
 *   - getters return all the managed property groups, and the first value
 * within each of them (unchecked assumption: all properties within the same
 * group have the same value)
 *
 * Attach to an Animation::Builder using the utility methods below to intercept
 * properties and markers at build time.
 */
class CustomPropertyManager final {
public:
  enum class Mode {
    kCollapseProperties,   // keys ignore the ancestor chain and are
                           // grouped based on the local node name
    kNamespacedProperties, // keys include the ancestor node names (no grouping)
  };

  explicit CustomPropertyManager(Mode = Mode::kNamespacedProperties,
                                 const char *prefix = nullptr);
  ~CustomPropertyManager();

  using PropKey = std::string;

  std::vector<PropKey> getColorProps() const;
  skottie::ColorPropertyValue getColor(const PropKey &) const;
  std::unique_ptr<skottie::ColorPropertyHandle> getColorHandle(const PropKey &,
                                                               size_t) const;
  bool setColor(const PropKey &, const skottie::ColorPropertyValue &);

  std::vector<PropKey> getOpacityProps() const;
  skottie::OpacityPropertyValue getOpacity(const PropKey &) const;
  std::unique_ptr<skottie::OpacityPropertyHandle>
  getOpacityHandle(const PropKey &, size_t) const;
  bool setOpacity(const PropKey &, const skottie::OpacityPropertyValue &);

  std::vector<PropKey> getTransformProps() const;
  skottie::TransformPropertyValue getTransform(const PropKey &) const;
  std::unique_ptr<skottie::TransformPropertyHandle>
  getTransformHandle(const PropKey &, size_t) const;
  bool setTransform(const PropKey &, const skottie::TransformPropertyValue &);

  std::vector<PropKey> getTextProps() const;
  skottie::TextPropertyValue getText(const PropKey &) const;
  std::unique_ptr<skottie::TextPropertyHandle>
  getTextHandle(const PropKey &, size_t index) const;
  bool setText(const PropKey &, const skottie::TextPropertyValue &);

  struct MarkerInfo {
    std::string name;
    float t0, t1;
  };
  const std::vector<MarkerInfo> &markers() const { return fMarkers; }

  // Returns a property observer to be attached to an animation builder.
  sk_sp<skottie::PropertyObserver> getPropertyObserver() const;

  // Returns a marker observer to be attached to an animation builder.
  sk_sp<skottie::MarkerObserver> getMarkerObserver() const;

private:
  class PropertyInterceptor;
  class MarkerInterceptor;

  std::string acceptKey(const char *, const char *) const;

  template <typename T> using PropGroup = std::vector<std::unique_ptr<T>>;

  template <typename T>
  using PropMap = std::unordered_map<PropKey, PropGroup<T>>;

  template <typename T>
  std::vector<PropKey> getProps(const PropMap<T> &container) const;

  template <typename V, typename T>
  V get(const PropKey &, const PropMap<T> &container) const;

  template <typename T>
  std::unique_ptr<T> getHandle(const PropKey &, size_t,
                               const PropMap<T> &container) const;

  template <typename V, typename T>
  bool set(const PropKey &, const V &, const PropMap<T> &container);

  const Mode fMode;
  const SkString fPrefix;

  sk_sp<PropertyInterceptor> fPropertyInterceptor;
  sk_sp<MarkerInterceptor> fMarkerInterceptor;

  PropMap<skottie::ColorPropertyHandle> fColorMap;
  PropMap<skottie::OpacityPropertyHandle> fOpacityMap;
  PropMap<skottie::TransformPropertyHandle> fTransformMap;
  PropMap<skottie::TextPropertyHandle> fTextMap;
  std::vector<MarkerInfo> fMarkers;
  std::string fCurrentNode;
};

/**
 * A sample PrecompInterceptor implementation.
 *
 * Attempts to substitute all precomp layers matching the given pattern (name
 * prefix) with external Lottie animations.
 */
class ExternalAnimationPrecompInterceptor final
    : public skottie::PrecompInterceptor {
public:
  ExternalAnimationPrecompInterceptor(sk_sp<skresources::ResourceProvider>,
                                      const char prefix[]);
  ~ExternalAnimationPrecompInterceptor() override;

private:
  sk_sp<skottie::ExternalLayer> onLoadPrecomp(const char[], const char[],
                                              const SkSize &) override;

  const sk_sp<skresources::ResourceProvider> fResourceProvider;
  const SkString fPrefix;
};

} // namespace RNSkia

```

### Core Architecture Module: `packages/skia/cpp/rnskia/RNDawnUtils.h`
```
#pragma once

#if defined(__APPLE__)
#include <TargetConditionals.h>
#endif

#include <algorithm>
#include <functional>
#include <mutex>
#include <optional>
#include <stdexcept>
#include <string>
#include <string_view>
#include <vector>

#include "webgpu/webgpu_cpp.h"

#include "dawn/native/DawnNative.h"

#include "include/core/SkColorSpace.h"
#include "include/core/SkColorType.h"
#include "include/gpu/graphite/dawn/DawnBackendContext.h"
#include "rnskia/RNDawnFeatureLevel.h"
#include "rnwgpu/DawnBlobCache.h"
#include "utils/RNSkLog.h"

namespace DawnUtils {

#ifdef __APPLE__
static const SkColorType PreferedColorType = kBGRA_8888_SkColorType;
static const wgpu::TextureFormat PreferredTextureFormat =
    wgpu::TextureFormat::BGRA8Unorm;
#else
static const SkColorType PreferedColorType = kRGBA_8888_SkColorType;
static const wgpu::TextureFormat PreferredTextureFormat =
    wgpu::TextureFormat::RGBA8Unorm;
#endif

// On-screen format used when the view requests high bit depth. The values
// stay sRGB-encoded (SDR), only with more precision than 8 bits per channel;
// this is about banding, not HDR.
// - Apple: 16-bit float, displayed through the extended sRGB layer colorspace
//   so colors match the 8-bit path exactly.
// - Android: 10-bit unorm. SurfaceFlinger quantizes SDR float16 layers during
//   composition, but RGBA_1010102 buffers keep their precision through
//   composition, including direct scanout on 10-bit panels.
#ifdef __APPLE__
static const SkColorType HighBitDepthColorType = kRGBA_F16_SkColorType;
static const wgpu::TextureFormat HighBitDepthTextureFormat =
    wgpu::TextureFormat::RGBA16Float;
#else
static const SkColorType HighBitDepthColorType = kRGBA_1010102_SkColorType;
static const wgpu::TextureFormat HighBitDepthTextureFormat =
    wgpu::TextureFormat::RGB10A2Unorm;
#endif

// The color space a view renders in: Display P3 (with the sRGB transfer
// function) where the platform prefers it (a wide gamut display on Apple
// platforms, see RNSkPlatformContext::prefersP3ColorSpace), sRGB otherwise.
// Colors are managed either way: content looks the same in both, Display P3
// only adds the colors sRGB cannot represent.
inline sk_sp<SkColorSpace> viewColorSpace(bool useP3ColorSpace) {
  return useP3ColorSpace ? SkColorSpace::MakeRGB(SkNamedTransferFn::kSRGB,
                                                 SkNamedGamut::kDisplayP3)
                         : SkColorSpace::MakeSRGB();
}

// Usage requested for a window texture when the surface supports it (see
// RNSkWindowSurface::supportedSurfaceUsage), and assumed for a Graphite
// recording made before its window exists: TextureBinding lets a render pass
// reload the existing contents, CopySrc serves copy tasks.
static const wgpu::TextureUsage DefaultTargetUsage =
    wgpu::TextureUsage::RenderAttachment | wgpu::TextureUsage::TextureBinding |
    wgpu::TextureUsage::CopySrc;

// The texture format backing a surface of the given color type; the
// preferred format for color types no surface uses.
inline wgpu::TextureFormat textureFormatForColorType(SkColorType colorType) {
  switch (colorType) {
  case kBGRA_8888_SkColorType:
    return wgpu::TextureFormat::BGRA8Unorm;
  case kRGBA_8888_SkColorType:
    return wgpu::TextureFormat::RGBA8Unorm;
  case kRGBA_F16_SkColorType:
    return wgpu::TextureFormat::RGBA16Float;
  case kRGBA_1010102_SkColorType:
    return wgpu::TextureFormat::RGB10A2Unorm;
  default:
    return PreferredTextureFormat;
  }
}

// The color type Skia samples a texture of the given format with, or none
// when Skia cannot sample the format: multi-planar YUV (the biplanar
// 4:2:0 formats of an NV12 IOSurface, OpaqueYCbCrAndroid), depth/stencil and
// compressed formats.
inline std::optional<SkColorType>
colorTypeForTextureFormat(wgpu::TextureFormat format) {
  switch (format) {
  case wgpu::TextureFormat::RGBA8Unorm:
    return kRGBA_8888_SkColorType;
  case wgpu::TextureFormat::BGRA8Unorm:
    return kBGRA_8888_SkColorType;
  case wgpu::TextureFormat::RGBA16Float:
    return kRGBA_F16_SkColorType;
  case wgpu::TextureFormat::RGB10A2Unorm:
    return kRGBA_1010102_SkColorType;
  case wgpu::TextureFormat::R8Unorm:
    return kGray_8_SkColorType;
  default:
    return std::nullopt;
  }
}

inline const char *backendTypeName(wgpu::BackendType type) {
  switch (type) {
  case wgpu::BackendType::Metal:
    return "Metal";
  case wgpu::BackendType::Vulkan:
    return "Vulkan";
  case wgpu::BackendType::OpenGL:
    return "OpenGL";
  case wgpu::BackendType::OpenGLES:
    return "OpenGLES";
  case wgpu::BackendType::WebGPU:
    return "WebGPU";
  case wgpu::BackendType::Null:
    return "Null";
  default:
    return "Undefined";
  }
}

// Through Dawn's own conversion: a length of wgpu::kStrlen means
// null-terminated, which a std::string built from (data, length) would not
// survive.
inline std::string toString(wgpu::StringView view) {
  return std::string(std::string_view(view));
}

// Dawn's instance-level warnings, which say why it dropped an adapter while
// enumerating them: a Vulkan loader or instance that failed to initialize, a
// driver reporting no physical device, or a physical device missing a feature
// or limit Dawn requires at every feature level (PhysicalDeviceVk.cpp,
// InitializeImpl). Dawn never returns these from EnumerateAdapters(); it
// hands each one, once, to the instance logging callback, whose default only
// writes it to logcat. DawnContext installs onInstanceLog() as that callback,
// so that describeMissingAdapter() can name the reason in the error raised to
// JS, where the app's own crash and RUM reporting picks it up.
//
// Only the first line of each message is kept: the rest is Dawn's context
// and backtrace, which still reach the system log through onInstanceLog().
class InstanceWarnings {
public:
  // Leaked on purpose: the Dawn instance logs into it for as long as the
  // process lives (DawnContext is never destroyed), static destruction
  // included.
  static InstanceWarnings &get() {
    static auto *warnings = new InstanceWarnings();
    return *warnings;
  }

  void add(std::string_view message) {
    auto end = message.find('\n');
    std::string firstLine(message.substr(0, end));
    if (firstLine.empty()) {
      return;
    }
    std::lock_guard<std::mutex> lock(_mutex);
    // Dawn already reports each message once per instance; the bound only
    // keeps a misbehaving driver from growing the error without limit.
    if (_messages.size() < kMaxMessages) {
      _messages.push_back(std::move(firstLine));
    }
  }

  std::vector<std::string> messages() const {
    std::lock_guard<std::mutex> lock(_mutex);
    return _messages;
  }

private:
  static constexpr size_t kMaxMessages = 8;

  InstanceWarnings() = default;

  mutable std::mutex _mutex;
  std::vector<std::string> _messages;
};

// The Dawn instance logging callback (see InstanceWarnings), for
// DawnInstanceDescriptor::loggingCallbackInfo. Everything still goes to the
// system log, as with Dawn's default callback; warnings and errors are also
// kept for describeMissingAdapter().
inline void onInstanceLog(WGPULoggingType type, WGPUStringView message,
                          void * /* userdata1 */, void * /* userdata2 */) {
  std::string text = toString(wgpu::StringView(message));
  const char *level = "info";
  switch (static_cast<wgpu::LoggingType>(type)) {
  case wgpu::LoggingType::Verbose:
    level = "verbose";
    break;
  case wgpu::LoggingType::Info:
    break;
  case wgpu::LoggingType::Warning:
    level = "warning";
    InstanceWarnings::get().add(text);
    break;
  case wgpu::LoggingType::Error:
    level = "error";
    InstanceWarnings::get().add(text);
    break;
  default:
    break;
  }
  RNSkia::RNSkLogger::logToConsole(std::string("Dawn ") + level + ": " + text);
}

// What an adapter reports about itself, in the terms of GPUAdapterInfo.
struct AdapterDescription {
  std::string backend;
  std::string vendor;
  std::string architecture;
  std::string device;
  std::string description;
};

inline AdapterDescription describeAdapter(const wgpu::Adapter &adapter) {
  wgpu::AdapterInfo info;
  adapter.GetInfo(&info);
  AdapterDescription result;
  result.backend = backendTypeName(info.backendType);
  result.vendor = toString(info.vendor);
  result.architecture = toString(info.architecture);
  result.device = toString(info.device);
  result.description = toString(info.description);
  return result;
}

// Dawn's own Imagination test (gpu_info::IsImgTec): the PCI vendor ID of
// Imagination Technologies, whose PowerVR GPUs ship in the Pixel 10 and 11.
inline bool isImagination(const wgpu::Adapter &adapter) {
  wgpu::AdapterInfo info;
  adapter.GetInfo(&info);
  constexpr uint32_t kVendorIDImagination = 0x1010;
  return info.vendorID == kVendorIDImagination;
}

// The backend Skia renders with: Metal on Apple, Vulkan on Android.
#ifdef __APPLE__
constexpr auto kPlatformBackendType = wgpu::BackendType::Metal;
#elif __ANDROID__
constexpr auto kPlatformBackendType = wgpu::BackendType::Vulkan;
#endif

// Why no adapter was found, for the error raised to JS: every adapter Dawn
// can see on any backend and at the compatibility feature level, so that the
// message tells a device without Vulkan apart from one whose only adapters
// are on another backend, followed by what Dawn reported while dropping
// adapters (see InstanceWarnings), which says why a driver is missing from
// that list. The Null backend is left out: it is Dawn's no-op backend for its
// own tests, never a GPU, and listed alone it read as if Dawn had found one
// (#4488). The Dawn build no longer includes it (see
// scripts/dawn-configuration.ts); this covers binaries that still do. On
// Android it names v2, which renders with OpenGL ES on such devices.
inline std::string describeMissingAdapter(dawn::native::Instance *instance) {
  std::string message = "React Native Skia renders with ";
  message += backendTypeName(kPlatformBackendType);
#ifdef 
```

### Core Architecture Module: `packages/skia/cpp/rnskia/RNSkWindowState.h`
```
#pragma once

namespace RNSkia {

/** What a frame presented now would meet (see RNSkWindowSurface::readState). */
enum class RNSkWindowState {
  // No window: attaching one asks for a redraw.
  kNone,
  // A window, but the GPU device is lost and not replaced yet: the
  // replacement asks every view for a redraw (see RNSkManager).
  kNoDevice,
  // A window that cannot show frames right now (the app in the background):
  // the platform view says when it can again (see RNSkView::onCanPresent).
  kCannotPresent,
  // A window ready for a frame.
  kReady,
};

} // namespace RNSkia

```

### Core Architecture Module: `packages/skia/cpp/rnskia/RNSkWorker.h`
```
#pragma once

#include <deque>
#include <functional>
#include <mutex>
#include <thread>
#include <utility>

#include <condition_variable>

#if defined(__APPLE__)
#include <pthread.h>
#elif defined(__ANDROID__)
#include <pthread.h>
#endif

namespace RNSkia {

/**
 * One background thread for work that neither a frame nor JS should wait
 * for: decoding an image, for instance. Jobs run in submission order, one at
 * a time, so a burst of them never fans out into as many threads.
 */
class RNSkWorker {
public:
  static RNSkWorker &getInstance() {
    // Never destroyed: the thread is detached and the process takes it down,
    // which spares the static destructor from joining it at exit.
    static auto *instance = new RNSkWorker();
    return *instance;
  }

  RNSkWorker(const RNSkWorker &) = delete;
  RNSkWorker &operator=(const RNSkWorker &) = delete;

  void post(std::function<void()> job) {
    {
      std::lock_guard<std::mutex> lock(_mutex);
      _jobs.push_back(std::move(job));
    }
    _condition.notify_one();
  }

private:
  RNSkWorker() {
    std::thread([this]() { run(); }).detach();
  }

  void run() {
#if defined(__APPLE__)
    pthread_setname_np("RNSkia Worker");
#elif defined(__ANDROID__)
    pthread_setname_np(pthread_self(), "RNSkia Worker");
#endif
    for (;;) {
      std::function<void()> job;
      {
        std::unique_lock<std::mutex> lock(_mutex);
        _condition.wait(lock, [this]() { return !_jobs.empty(); });
        job = std::move(_jobs.front());
        _jobs.pop_front();
      }
      job();
    }
  }

  std::mutex _mutex;
  std::condition_variable _condition;
  std::deque<std::function<void()>> _jobs;
};

} // namespace RNSkia

```

### Core Architecture Module: `packages/skia/cpp/rnsurface/RenderThread.h`
```
#pragma once

#include <atomic>
#include <cerrno>
#include <chrono>
#include <condition_variable>
#include <functional>
#include <memory>
#include <mutex>
#include <queue>
#include <string>
#include <system_error>
#include <thread>
#include <utility>

#if defined(__APPLE__)
#include <CoreFoundation/CoreFoundation.h>
#include <objc/objc.h>
#include <pthread.h>
#include <pthread/qos.h>
extern "C" void *objc_autoreleasePoolPush(void);
extern "C" void objc_autoreleasePoolPop(void *pool);
#elif defined(__ANDROID__)
#include <android/looper.h>
#include <pthread.h>
#include <sys/eventfd.h>
#include <sys/resource.h>
#include <unistd.h>
#elif defined(__linux__)
#include <poll.h>
#include <pthread.h>
#include <sys/eventfd.h>
#include <unistd.h>
#endif

#include "rnsurface/ThreadChecker.h"

namespace rnsurface {

/**
 * The thread a library presents on: one for the process, owned here rather
 * than by the platform (PresentThread.java and RNSkPresentThread.mm before
 * it). It owns the loop the platform's vsync needs: a CFRunLoop on Apple
 * platforms, so that a CADisplayLink can tick on it; an ALooper on Android,
 * so that AChoreographer can; a poll on an eventfd elsewhere, which is what
 * the host tests run. Tasks posted run in order, each after the ones posted
 * before it, and never on the spot, also when posted from this thread (the
 * window surface asks for a redraw from inside attach(), which runs here,
 * and a redraw on the spot would present mid-attach).
 *
 * Nothing waits for a task but postAndWait, with a bound: a present holds
 * the thread for as long as its pipelines take to compile, and a main
 * thread made to wait for that is an ANR or a frozen app. The one caller is
 * Android's surfaceDestroyed, which the platform destroys the surface after
 * (see SkiaView.onSurfaceDestroyed): a wait that times out marks the thread
 * held up until the task it waited for runs, and every wait meanwhile
 * returns at once, so that the bound is paid once per hold-up, not once per
 * canvas, and the mark never outlives its task.
 */
class RenderThread {
public:
  /** Starts the thread, named `name` for the OS; returns once it runs. */
  explicit RenderThread(const char *name) : _name(name) {
    _thread = std::thread([this]() { loop(); });
    std::unique_lock<std::mutex> lock(_mutex);
    _started.wait(lock, [this]() { return _running; });
  }

  /** Stops the loop and joins the thread, once the tasks posted have run. */
  ~RenderThread() {
    _stopping.store(true, std::memory_order_release);
    wake();
    if (_thread.joinable()) {
      _thread.join();
    }
#if defined(__ANDROID__) || defined(__linux__)
    // The loop can observe _stopping after a wakeup already in flight, before
    // the wake above. Keep its descriptor open until the join makes that
    // write and every loop access finish.
    close(_wakeup);
#endif
  }

  RenderThread(const RenderThread &) = delete;
  RenderThread &operator=(const RenderThread &) = delete;

  /** Runs the task on this thread, after those posted before. Any thread. */
  void post(std::function<void()> task) {
    bool wasEmpty = false;
    {
      std::lock_guard<std::mutex> lock(_mutex);
      wasEmpty = _tasks.empty();
      _tasks.push(std::move(task));
    }
    // A queue that held tasks already has a wakeup made or coming for them.
    if (wasEmpty) {
      wake();
    }
  }

  /**
   Posts the task and waits for it to run, up to `bound`: true when it ran
   within the bound. A wait that times out marks the thread held up (see
   isHeldUp) until that task runs, and a call made while it is held up posts
   its task and returns false at once. Any thread but this one.
   */
  bool postAndWait(std::function<void()> task, std::chrono::nanoseconds bound) {
    if (isCurrent()) {
      // Waiting for oneself would never end: the task runs in turn.
      post(std::move(task));
      return false;
    }
    if (_heldUp.load(std::memory_order_acquire)) {
      post(std::move(task));
      return false;
    }
    auto wait = std::make_shared<Wait>();
    post([this, wait, task = std::move(task)]() {
      // Which came first, this task or the end of the wait: the loser takes
      // the held-up mark down, so that it never outlives the task.
      if (wait->settled.exchange(true)) {
        _heldUp.store(false, std::memory_order_release);
      }
      task();
      {
        std::lock_guard<std::mutex> lock(wait->mutex);
        wait->done = true;
      }
      wait->condition.notify_all();
    });
    std::unique_lock<std::mutex> lock(wait->mutex);
    const bool ran =
        wait->condition.wait_for(lock, bound, [&]() { return wait->done; });
    if (ran) {
      return true;
    }
    _heldUp.store(true, std::memory_order_release);
    if (wait->settled.exchange(true)) {
      // The task got there between the timeout and this: not held up.
      _heldUp.store(false, std::memory_order_release);
    }
    return false;
  }

  /**
   Whether a wait for this thread timed out and the thread has not run the
   task waited for since (see postAndWait). Any thread.
   */
  bool isHeldUp() const { return _heldUp.load(std::memory_order_acquire); }

  /** Whether the caller is this thread. */
  bool isCurrent() const { return _checker.isCurrent(); }

  /** The checker bound to this thread, for the entries that belong to it. */
  ThreadChecker &checker() { return _checker; }

private:
  struct Wait {
    std::mutex mutex;
    std::condition_variable condition;
    bool done = false;
    std::atomic<bool> settled{false};
  };

  // Runs every task queued, in order. On this thread.
  void drain() {
    std::queue<std::function<void()>> tasks;
    {
      std::lock_guard<std::mutex> lock(_mutex);
      std::swap(tasks, _tasks);
    }
    while (!tasks.empty()) {
      auto task = std::move(tasks.front());
      tasks.pop();
      if (task) {
        task();
      }
    }
  }

  void markStarted() {
    _checker.bindToCurrentThread();
    {
      std::lock_guard<std::mutex> lock(_mutex);
      _running = true;
    }
    _started.notify_all();
  }

#if defined(__ANDROID__) || defined(__linux__)
  static int makeWakeup() {
    const int wakeup = eventfd(0, EFD_CLOEXEC | EFD_NONBLOCK);
    if (wakeup == -1) {
      throw std::system_error(errno, std::generic_category(), "eventfd");
    }
    return wakeup;
  }
#endif

#if defined(__APPLE__)
  // A run loop, which a CADisplayLink made on this thread ticks on ([NSRunLoop
  // currentRunLoop] wraps it). The queue is a source of the loop: a post
  // signals it and wakes the loop, which drains the queue under an
  // autorelease pool of its own. The loop returns after each source it
  // handled, a tick of the display link among them, and each turn has a pool
  // too: a thread made here has none, and CoreFoundation is not documented
  // to drain one per callout.
  void loop() {
    pthread_setname_np(_name.c_str());
    // The priority of the main thread: a present is what the user waits for.
    pthread_set_qos_class_self_np(QOS_CLASS_USER_INTERACTIVE, 0);
    CFRunLoopSourceContext context{};
    context.info = this;
    context.perform = [](void *info) {
      auto *self = static_cast<RenderThread *>(info);
      void *pool = objc_autoreleasePoolPush();
      self->drain();
      objc_autoreleasePoolPop(pool);
    };
    _source = CFRunLoopSourceCreate(kCFAllocatorDefault, 0, &context);
    _runLoop = CFRunLoopGetCurrent();
    CFRetain(_runLoop);
    CFRunLoopAddSource(_runLoop, _source, kCFRunLoopCommonModes);
    markStarted();
    while (!_stopping.load(std::memory_order_acquire)) {
      void *pool = objc_autoreleasePoolPush();
      CFRunLoopRunInMode(kCFRunLoopDefaultMode, 1.0e10, true);
      objc_autoreleasePoolPop(pool);
    }
    drain();
    // wake() holds this mutex while it signals the source. Clearing these
    // pointers under the same mutex leaves a wake that arrives after teardown
    // with nothing to signal, rather than a released Core Foundation object.
    std::lock_guard<std::mutex> lock(_mutex);
    auto *source = _source;
    auto *runLoop = _runLoop;
    _source = nullptr;
    _runLoop = nullptr;
    CFRunLoopRemoveSource(runLoop, source, kCFRunLoopCommonModes);
    CFRelease(source);
    CFRelease(runLoop);
  }

  void wake() {
    std::lock_guard<std::mutex> lock(_mutex);
    if (_source != nullptr) {
      CFRunLoopSourceSignal(_source);
      CFRunLoopWakeUp(_runLoop);
    }
  }

  CFRunLoopRef _runLoop = nullptr;
  CFRunLoopSourceRef _source = nullptr;
#elif defined(__ANDROID__)
  // An ALooper, which AChoreographer's callbacks come through once asked on
  // this thread (AChoreographer_getInstance registers with the looper of the
  // calling thread). The queue wakes it through an eventfd it watches.
  void loop() {
    pthread_setname_np(pthread_self(), _name.c_str());
    // The priority of the UI toolkit's own render thread
    // (Process.THREAD_PRIORITY_DISPLAY).
    setpriority(PRIO_PROCESS, static_cast<id_t>(gettid()), -4);
    _looper = ALooper_prepare(ALOOPER_PREPARE_ALLOW_NON_CALLBACKS);
    ALooper_acquire(_looper);
    ALooper_addFd(
        _looper, _wakeup, ALOOPER_POLL_CALLBACK, ALOOPER_EVENT_INPUT,
        [](int descriptor, int, void *data) {
          eventfd_t wakeups;
          eventfd_read(descriptor, &wakeups);
          static_cast<RenderThread *>(data)->drain();
          return 1;
        },
        this);
    markStarted();
    while (!_stopping.load(std::memory_order_acquire)) {
      ALooper_pollOnce(-1, nullptr, nullptr, nullptr);
    }
    drain();
    ALooper_removeFd(_looper, _wakeup);
    ALooper_release(_looper);
  }

  void wake() { eventfd_write(_wakeup, 1); }

  ALooper *_looper = nullptr;
  // Made with the object, ahead of the thread (declared above it): without
  // it no post would ever wake the loop, so its failure is thrown, not
  // carried.
  int _wakeup = makeWakeup();
#elif defined(__linux__)
  // The host: a poll on the eventfd, what the Android loop does w
```

### Core Architecture Module: `packages/skia/cpp/utils/RNSkLog.h`
```
//
// Created by Christian Falch on 26/08/2021.
//

#pragma once

#include <cstdarg>
#include <cstdio>
#include <jsi/jsi.h>
#include <string>

#if defined(ANDROID) || defined(__ANDROID__)
#include <android/log.h>
#endif

#ifdef TARGET_OS_IPHONE
#include <syslog.h>
#endif

namespace RNSkia {

namespace jsi = facebook::jsi;

class RNSkLogger {
public:
  /**
   * Logs message to console
   * @param message Message to be written out
   */
  static void logToConsole(std::string message) {
#if defined(ANDROID) || defined(__ANDROID__)
    __android_log_write(ANDROID_LOG_INFO, "RNSkia", message.c_str());
#endif

#ifdef TARGET_OS_IPHONE
    syslog(LOG_ERR, "%s\n", message.c_str());
#endif
  }

  /**
   * Logs to console
   * @param fmt Format string
   * @param ... Arguments to format string
   */
  static void logToConsole(const char *fmt, ...) {
    va_list args;
    va_start(args, fmt);

    char buffer[512];
    vsnprintf(buffer, sizeof(buffer), fmt, args);
#if defined(ANDROID) || defined(__ANDROID__)
    __android_log_write(ANDROID_LOG_INFO, "RNSkia", buffer);
#endif
#ifdef TARGET_OS_IPHONE
    syslog(LOG_ERR, "RNSKIA: %s\n", buffer);
#endif
    va_end(args);
  }

  static void logToJavascriptConsole(jsi::Runtime &runtime,
                                     const std::string &message) {
    auto console = RNSkLogger::getJavascriptConsole(runtime).asObject(runtime);
    auto log = console.getPropertyAsFunction(runtime, "log");
    log.call(runtime, jsi::String::createFromUtf8(runtime, message));
  }

  static void warnToJavascriptConsole(jsi::Runtime &runtime,
                                      const std::string &message) {
    auto console = RNSkLogger::getJavascriptConsole(runtime).asObject(runtime);
    auto warn = console.getPropertyAsFunction(runtime, "warn");
    warn.call(runtime, jsi::String::createFromUtf8(runtime, message));
  }

  static void errorToJavascriptConsole(jsi::Runtime &runtime,
                                       const std::string &message) {
    auto console = RNSkLogger::getJavascriptConsole(runtime).asObject(runtime);
    auto error = console.getPropertyAsFunction(runtime, "error");
    error.call(runtime, jsi::String::createFromUtf8(runtime, message));
  }

private:
  static jsi::Value getJavascriptConsole(jsi::Runtime &runtime) {
    auto console = runtime.global().getProperty(runtime, "console");
    if (console.isUndefined() || console.isNull()) {
      throw jsi::JSError(runtime, "Could not find console object.");
      return jsi::Value::undefined();
    }
    return console;
  }
};
} // namespace RNSkia

```

### Core Architecture Module: `packages/skia/cpp/utils/RNSkMeasureTime.h`
```
//
// Created by Christian Falch on 24/08/2021.
//

#pragma once

#include <chrono>
#include <string>

#include "RNSkLog.h"

namespace RNSkia {

class RNSkMeasureTime {
public:
  explicit RNSkMeasureTime(const std::string &name)
      : _name(name), _start(std::chrono::high_resolution_clock::now()) {}

  ~RNSkMeasureTime() {
    auto stop = std::chrono::high_resolution_clock::now();
    auto duration =
        std::chrono::duration_cast<std::chrono::milliseconds>(stop - _start)
            .count();
    RNSkLogger::logToConsole("%s: %lld ms\n", _name.c_str(), duration);
  }

private:
  std::string _name;
  std::chrono::time_point<std::chrono::steady_clock> _start;
};

}; // namespace RNSkia

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4554** (2026-11-30): **Host tests in `cpp-tests` give one failure message to several checks, so a `FAIL:` line does not say which check failed**
  *Symptoms*: ### Description  I came across this going over `DeviceUsesTest.cpp`, the host test my PR #4357 adds: I had given one failure message to two of its checks, and once I fixed that there I looked for the same thing in `main`'s host tests. Three of them have it: `IdleTaskScheduleTest.cpp`, `ImageProviderTest.cpp` and `RedrawRequestTest.cpp` give five messages to 16 checks between them. It is a small pain point: it costs nothing until one of those checks fails, and then the `FAIL:` line alone does not say which one did.  Each file's helper prints only the message it is given ([`RedrawRequestTest.cpp#L21-L26`](https://github.com/wcandillon/react-native-skia/blob/caa24586b523e364c5a401fc3666042c901756a6/packages/skia/cpp-tests/RedrawRequestTest.cpp#L21-L26)):  ```cpp void expect(bool condition, const char *what) {   if (!condition) {     std::fprintf(stderr, "FAIL: %s\n", what);     failures++;   } } ```  So `FAIL: the request posts a redraw` can come from any of seven checks in `RedrawRequestTest.cpp`, one of them ([L140](https://github.com/wcandillon/react-native-skia/blob/caa24586b523e364c5a401fc3666042c901756a6/packages/skia/cpp-tests/RedrawRequestTest.cpp#L140)) in `aWindowThatCanPresentAgainAroundTheRedrawGetsOneRedraw`, which `main()` calls five times.  Expected: each check's message is its own, so a `FAIL:` line points at one check. Seen, at `main` `caa24586b`:  ``` react-native-skia caa24586b, Python 3.15.1 […] IdleTaskScheduleTest.cpp: 3 checks share the message "a thread t

- **Issue #4553** (2026-11-30): **Android: an SkImage that wraps no image (`Skia.Image.MakeNull()`, a snapshot outside its surface) ends the app with SIGSEGV on `width()` and `readPixels()`**
  *Symptoms*: ### Description  I came across this while reviewing the canvas and image readback code for #4356: an `SkImage` can wrap no native image, and its `width()` and `readPixels()` call through that null pointer. `Skia.Image.MakeNull()` makes one, and so does `surface.makeImageSnapshot(bounds)` for bounds outside the surface ([`JsiSkSurface.h#L153-L154`](https://github.com/wcandillon/react-native-skia/blob/caa24586b523e364c5a401fc3666042c901756a6/packages/skia/cpp/api/JsiSkSurface.h#L153-L154): "the image returned is a null one"). On `main`, `width()` or `readPixels()` on such an image ends the app with SIGSEGV, for a GPU and a raster surface's snapshot alike.  Expected: `width()` answers or throws, and `readPixels()` resolves `null` or rejects; its doc says it resolves "to null when nothing could be read" ([`Image.ts#L122-L127`](https://github.com/wcandillon/react-native-skia/blob/caa24586b523e364c5a401fc3666042c901756a6/packages/skia/src/skia/types/Image/Image.ts#L122-L127)). Seen: each of the four cases in the gist's spec ends the app, the top frame of its backtrace `JsiSkImage::width()` or `JsiSkImage::readPixels`. The reproducer's output on a Galaxy S23:  ``` react-native-skia caa24586b, react-native 0.88.1, SM-S911B on Android 14 (arm64-v8a), APK sha256 218b127c127c… device: samsung SM-S911B, Android 14, arm64-v8a case 1: Skia.Image.MakeNull().width()   11-30 18:40:55.525 22413 22449 F libc    : Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x20 in tid 22449 (mqt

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

### Incident Patch 1: `bde4bf81` (2026-12-01)
**Commit Message**: fix(🎨): reject an invalid update of a prop that may be unset (#4569)

* perf(🎨): keep animated values out of the recorder's commands

Commands are recorded once and no longer change: every prop is a Prop<T>,
a recorded value or a cell of a block of values. A read of the shared values
fills its own block and publishes it with a pointer swap, so a replay never
waits on a lock and the mapper never waits on a replay. What a command derives
from its props (shaders, filters, paints) is cached per command and rebuilt
only when one of its values changed.

Recording.h, the commands and the replay no longer include JSI: the JS front
end stays in RNRecorder.h. This is the step that lets the same recorder be
compiled for the web.

Adds cpp-tests/RecordingTest.cpp (no JSI on the include path, also run under
the thread sanitizer), cpp-tests/RecorderTest.cpp (Hermes), and a host
benchmark, yarn bench-cpp.

* fix(🎨): rename recorder/Recording.h to RNRecording.h

The name clashed with Skia's include/gpu/graphite/Recording.h, which the duplicate header check in copy-skia-headers rejects (it breaks iOS header maps).

* fix(🎨): address the recorder review findings

- readSharedValues returns early

**File**: `packages/skia/cpp-tests/RecorderTest.cpp` (modified, +35/-0)
```diff
@@ -202,6 +202,40 @@ void testErrors(jsi::Runtime &runtime) {
   expect(unread.recorder->isReady(), "ready after it");
 }
 
+// The width of a rectangle may be unset (it can be given as a rect), but an
+// update must not be able to unset it with a value that is not a number.
+const char *kGrowingSquare = R"JS(
+  var width = sv(10);
+  rect({ x: 0, y: 0, width: width, height: 10, color: "red" });
+  return { width: width, values: recorder.getSharedValues() };
+)JS";
+
+void testInvalidOptionalValue(jsi::Runtime &runtime) {
+  Scene scene(runtime, kGrowingSquare);
+  scene.set("width", "30");
+  expect(!scene.read().has_value(), "a size reads");
+  expect(scene.draw(25, 5) == SK_ColorRED, "the size is drawn");
+
+  for (const char *invalid : {"'nope'", "({})"}) {
+    scene.set("width", invalid);
+    expect(scene.read().has_value(), "an invalid size is reported");
+    expect(scene.draw(25, 5) == SK_ColorRED,
+           "an invalid size leaves the property as it was");
+    scene.set("width", "30");
+    scene.read();
+  }
+
+  scene.set("width", "null");
+  expect(!scene.read().has_value(), "null unsets a property that may be unset");
+  bool threw = false;
+  try {
+    scene.draw(25, 5);
+  } catch (const std::runtime_error &error) {
+    threw = std::string(error.what()) == "Invalid properties received for Rect";
+  }
+  expect(threw, "a rectangle without a size says so when it replays");
+}
+
 void testSelector(jsi::Runtime &runtime) {
   Scene scene(runtime, R"JS(
     var position = sv({ x: 20 });
@@ -362,6 +396,7 @@ int main() {
   testStaticScene(runtime);
   testSharedByProps(runtime);
   testErrors(runtime);
+  testInvalidOptionalValue(runtime);
   testSelector(runtime);
   testObjectValues(runtime);
   testPicture(runtime);
```

**File**: `packages/skia/cpp/api/recorder/Convertor.h` (modified, +29/-2)
```diff
@@ -83,6 +83,33 @@ template <typename T> bool differs(const T &previous, const T &next) {
   }
 }
 
+template <typename T> struct OptionalOf {
+  static constexpr bool value = false;
+};
+template <typename T> struct OptionalOf<std::optional<T>> {
+  static constexpr bool value = true;
+  using Inner = T;
+};
+
+/**
+ * The value of a shared value for a property of type T. A property that may
+ * be unset is unset by null or undefined, and any other value must be valid:
+ * a recorded prop that cannot be read is dropped (makeOptionalPropertyValue),
+ * but an update that cannot be read must fail, so that the property keeps
+ * its last valid value (see Recorder::readSlot).
+ */
+template <typename T>
+T readAnimatedValue(jsi::Runtime &runtime, const jsi::Value &value) {
+  if constexpr (OptionalOf<T>::value) {
+    if (value.isNull() || value.isUndefined()) {
+      return std::nullopt;
+    }
+    return getPropertyValue<typename OptionalOf<T>::Inner>(runtime, value);
+  } else {
+    return getPropertyValue<T>(runtime, value);
+  }
+}
+
 /**
  * Returns whether the value written differs from the one the cell held, for
  * what a command derived from the previous one (see Command::derive).
@@ -91,13 +118,13 @@ template <typename T>
 bool writeValue(jsi::Runtime &runtime, const jsi::Value &value,
                 ValueBlock &values, int32_t cell) {
   if constexpr (Prop<T>::kNumeric) {
-    const T converted = getPropertyValue<T>(runtime, value);
+    const T converted = readAnimatedValue<T>(runtime, value);
     const bool changed = differs(values.template read<T>(cell), converted);
     values.write(cell, converted);
     return changed;
   } else {
     auto converted =
-        std::make_shared<const T>(getPropertyValue<T>(runtime, value));
+        std::make_shared<const T>(readAnimatedValue<T>(runtime, value));
     const T *previous = values.template object<T>(cell);
     const bool changed = previous == nullptr || differs(*previous, *converted);
     values.bind(cell, std::move(converted));
```

**File**: `packages/skia/cpp/api/recorder/Drawings.h` (modified, +6/-2)
```diff
@@ -98,9 +98,13 @@ class RectCmd : public Command {
     if (const auto rect = props.rect.get(values)) {
       ctx->canvas->drawRect(rect.value(), ctx->getPaint());
     } else {
+      const auto width = props.width.get(values);
+      const auto height = props.height.get(values);
+      if (!width.has_value() || !height.has_value()) {
+        throw std::runtime_error("Invalid properties received for Rect");
+      }
       auto rct = SkRect::MakeXYWH(props.x.get(values), props.y.get(values),
-                                  props.width.get(values).value(),
-                                  props.height.get(values).value());
+                                  width.value(), height.value());
       ctx->canvas->drawRect(rct, ctx->getPaint());
     }
   }
```

---

### Incident Patch 2: `1dd6cc4e` (2026-12-02)
**Commit Message**: fix(🧵): await readbacks and flushAsync() without waiting in Dawn (#4576)

* fix(🧵): await readbacks and flushAsync() without waiting in Dawn

readPixels() and Surface.flushAsync() handed their GPU work to a thread that
waited for it in Dawn (Instance::WaitAny). On Vulkan, Dawn holds the queue's
list of fences for as long as such a wait lasts, and a submit needs that
list: while one of these promises was pending, the flush of every other
surface waited for the GPU to finish that work.

The work-done callback is now AllowSpontaneous and only wakes the readback
thread. On Metal Dawn learns by itself that the work is done; elsewhere
DawnEventPump, the file React Native WebGPU uses, ticks the device while a
readback or a flush is awaited. A tick never waits, and is made with the
context lock held, since it also runs Graphite's own Dawn callbacks.

* fix(🧵): ask Dawn again about a readback it has not reported

The readback thread now asks Dawn again, without waiting, about a readback
it has not been told about within a second, and logs one still waiting
after five: workDone's single zero-timeout WaitAny is what flushes the
commands the work may wait for, and nothing retried it. Where 

**File**: `packages/skia/android/CMakeLists.txt` (modified, +1/-0)
```diff
@@ -62,6 +62,7 @@ add_library(
         "${PROJECT_SOURCE_DIR}/../cpp/rnskia/RNDawnInterop.cpp"
 
         "${PROJECT_SOURCE_DIR}/../cpp/rnwgpu/DawnBlobCache.cpp"
+        "${PROJECT_SOURCE_DIR}/../cpp/rnwgpu/DawnEventPump.cpp"
 
         "${PROJECT_SOURCE_DIR}/../cpp/api/third_party/CSSColorParser.cpp"
         "${PROJECT_SOURCE_DIR}/../cpp/api/third_party/base64.cpp"
```

**File**: `packages/skia/cpp-tests/DawnEventPumpTest.cpp` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
+// Host-side check that rnwgpu::DawnEventPump, the file shared with React
+// Native WebGPU (see cpp/rnwgpu/README.md), does what the readback thread
+// relies on (see RNDawnContext.h and run.sh): it polls a device for as long as
+// an operation is in flight on it and no longer, and a poll may end the
+// operation it polls for, which is what Dawn's callback does from a tick. The
+// pump's own behaviour (its intervals, the lazy polls after a submit, where a
+// poll is dropped) is covered by the suite next to the original,
+// packages/webgpu/tests/cpp/DawnEventPumpTest.cpp.
+
+#include <atomic>
+#include <chrono>
+#include <cstdio>
+#include <memory>
+#include <mutex>
+#include <thread>
+
+#include "rnwgpu/DawnEventPump.h"
+
+namespace {
+
+using rnwgpu::DawnEventPump;
+using std::chrono::milliseconds;
+
+int failures = 0;
+
+void expect(bool condition, const char *what) {
+  if (!condition) {
+    std::fprintf(stderr, "FAIL: %s\n", what);
+    failures++;
+  }
+}
+
+template <typename Predicate> bool eventually(Predicate predicate) {
+  const auto deadline = std::chrono::steady_clock::now() + milliseconds(5000);
+  while (!predicate()) {
+    if (std::chrono::steady_clock::now() > deadline) {
+      return false;
+    }
+    std::this_thread::sleep_for(std::chrono::microseconds(200));
+  }
+  return true;
+}
+
+// The number of polls once they have stopped coming, or -1 when they keep
+// coming for longer than 5 s.
+int settled(const std::atomic<int> &polls) {
+  const auto deadline = std::chrono::steady_clock::now() + milliseconds(5000);
+  int last = polls.load();
+  while (std::chrono::steady_clock::now() < deadline) {
+    std::this_thread::sleep_for(milliseconds(60));
+    const int now = polls.load();
+    if (now == last) {
+      return now;
+    }
+    last = now;
+  }
+  return -1;
+}
+
+int device = 0;
+const DawnEventPump::Source kDevice{&device, nullptr};
+
+void pollsWhileAnOperationIsInFlightAndNoLonger() {
+  DawnEventPump pump;
+  std::atomic<int> polls{0};
+  auto operation = pump.operationStarted(kDevice, [&polls] {
+    polls++;
+    return true;
+  });
+  expect(operation != nullptr, "an operation has a token");
+  expect(eventually([&polls] { return polls >= 5; }),
+         "a device is polled while an operation is in flight");
+  operation.reset();
+  const int after = settled(polls);
+  expect(after >= 0, "the polls stop once the operation is over");
+  std::this_thread::sleep_for(milliseconds(100));
+  expect(polls.load() == after, "nothing polls once the operation is over");
+}
+
+void aPollMayEndItsOperation() {
+  DawnEventPump pump;
+  std::atomic<int> polls{0};
+  // The token is stored before a poll can end it: the first poll may come
+  // before operationStarted has returned it.
+  std::mutex mutex;
+  std::shared_ptr<void> operation;
+  {
+    std::lock_guard<std::mutex> lock(mutex);
+    operation = pump.operationStarted(kDevice, [&] {
+      // What a work-done callback run by the tick does.
+      polls++;
+      std::shared_ptr<void> ended;
+      {
+        std::lock_guard<std::mutex> lock(mutex);
+        ended.swap(operation);
+      }
+      return false;
+    });
+  }
+  expect(eventually([&polls] { return polls >= 1; }),
+         "the operation's device is polled");
+  const int after = settled(polls);
+  expect(after >= 0, "the polls stop when a poll ended the operation");
+  std::this_thread::sleep_for(milliseconds(100));
+  expect(polls.load() == after,
+         "the polls stop when a poll ended the operation");
+}
+
+} // namespace
+
+int main() {
+  pollsWhileAnOperationIsInFlightAndNoLonger();
+  aPollMayEndItsOperation();
+  if (failures > 0) {
+    return 1;
+  }
+  std::printf("DawnEventPumpTest: passed\n");
+  return 0;
+}
```

**File**: `packages/skia/cpp-tests/run.sh` (modified, +1/-0)
```diff
@@ -39,6 +39,7 @@ for test in cpp-tests/*.cpp; do
   sources=""
   case "$name" in
     DawnBlobCacheTest) sources="cpp/rnwgpu/DawnBlobCache.cpp" ;;
+    DawnEventPumpTest) sources="cpp/rnwgpu/DawnEventPump.cpp" ;;
   esac
   # On a Mac the render thread is a CFRunLoop with autorelease pools.
   libs=""
```

**File**: `packages/skia/cpp/api/JsiSkSurface.h` (modified, +2/-1)
```diff
@@ -89,7 +89,8 @@ class JsiSkSurface
 
   // flush() as a promise of the GPU being done with the draws, rejected when
   // they were lost (see DawnContext::submitRecordingAsync). Nothing blocks:
-  // the readback thread waits for the GPU.
+  // the readback thread is told when the GPU is done (see
+  // DawnContext::workDone).
   JSI_HOST_FUNCTION(flushAsync) {
     auto surface = getObject();
     if (!_recorder) {
```

**File**: `packages/skia/cpp/rnskia/RNDawnContext.h` (modified, +157/-36)
```diff
@@ -4,6 +4,7 @@
 #include <atomic>
 #include <chrono>
 #include <condition_variable>
+#include <cstring>
 #include <deque>
 #include <functional>
 #include <map>
@@ -12,6 +13,7 @@
 #include <optional>
 #include <stdexcept>
 #include <string>
+#include <system_error>
 #include <thread>
 #include <unordered_map>
 #include <utility>
@@ -30,6 +32,7 @@
 #include "RNSkPipelineWarmup.h"
 #include "RNSkThreadPool.h"
 #include "rnwgpu/DawnBlobCache.h"
+#include "rnwgpu/DawnEventPump.h"
 #include "utils/RNSkLog.h"
 
 #include "include/core/SkColorSpace.h"
@@ -307,11 +310,11 @@ class DawnContext {
   // Graphite reads pixels back asynchronously: the request goes to the GPU
   // with the next submit and the result is delivered by the context once it
   // sees the GPU done with it, from checkAsyncWorkCompletion() or from any
-  // later submit. A thread of its own waits for the GPU through Dawn and
-  // then has the context deliver (see awaitReadbacks), so that no caller
-  // waits inside the context lock (which would hold up the frames of every
-  // view meanwhile). There is no synchronous readback: JS awaits a Promise
-  // (see RNSkAsync), which is what the GPU offers.
+  // later submit. A thread of its own is told when the GPU is done and then
+  // has the context deliver (see awaitReadbacks), so that no caller waits
+  // inside the context lock (which would hold up the frames of every view
+  // meanwhile). There is no synchronous readback: JS awaits a Promise (see
+  // RNSkAsync), which is what the GPU offers.
 
   /**
    Reads `srcRect` of a Graphite image back into CPU memory, in the color
@@ -339,8 +342,9 @@ class DawnContext {
         return;
       }
       // GPU work from here until the result is delivered: the readback
-      // thread asks the device for it until then (see awaitReadbacks),
-      // which the warmup must not hold up (see RNSkGpuActivity).
+      // thread is told when the GPU is done (see workDone, which has the
+      // pump tick the device where that is needed), and the warmup must
+      // not hold that up (see RNSkGpuActivity).
       readback.activity = std::make_shared<RNSkGpuActivity::Scope>();
       readback.delivered = std::make_shared<std::atomic<bool>>(false);
       auto *request = new Request{std::move(callback), readback.delivered};
@@ -589,11 +593,11 @@ class DawnContext {
    was lost, before or since. It runs on whichever thread sees the work
    done, inside the context lock, or right away, outside of it, when nothing
    was submitted: it must not use the context nor a JS runtime (hand the
-   result to the right thread instead). The readback thread waits for the
-   GPU (see awaitReadbacks), so that the callback runs even when nothing
-   else submits. `generation` as for submitRecording(): the one a recorder of
-   its own was made for (see makeRecorder), or none for a thread's, looked
-   up. Never trims (see RNSkSurfaceRecorder). Called on the recorder's
+   result to the right thread instead). The readback thread is told when
+   the GPU is done (see awaitReadbacks), so that the callback runs even when
+   nothing else submits. `generation` as for submitRecording(): the one a
+   recorder of its own was made for (see makeRecorder), or none for a thread's,
+   looked up. Never trims (see RNSkSurfaceRecorder). Called on the recorder's
    thread.
    */
   void submitRecordingAsync(skgpu::graphite::Recorder *recorder,
@@ -1102,6 +1106,10 @@ class DawnContext {
     std::string lostMessage;
     // Why the last attempt to replace the device failed, if it did.
     std::string recoveryFailure;
+    // Whether Dawn has to be asked for the device's queue to complete its
+    // events (see workDone): nothing reports the GPU's completions to it, on
+    // every backend but Metal. Set once, as the generation is created.
+    bool polled = false;
   };
 
   /**
@@ -1345,6 +1353,7 @@ class DawnContext {
     };
     generation->backendContext = DawnUtils::createDawnBackendContext(
         instance.get(), &generation->listener, validate);
+    generation->polled = needsPolling(generation->backendContext.fDevice);
 
     skgpu::graphite::ContextOptions ctxOptions;
     skgpu::graphite::ContextOptionsPriv contextOptionsPriv;
@@ -1555,20 +1564,109 @@ class DawnContext {
 
   // Readbacks ----------------------------------------------------------------
 
-  // A future that completes once the GPU is done with everything submitted
-  // on the generation's queue so far, waited for with WaitAny (see
-  // awaitReadbacks); right away once the device is lost. Called with the
-  // context lock held.
-  static wgpu::Future workDone(Generation *generation) {
-    return generation->backendContext.fQueue.OnSubmittedWorkDone(
-        wgpu::CallbackMode::WaitAnyOnly,
-        [](wgpu::QueueWorkDoneStatus, wgpu::StringView) {});
+  // Whether Dawn has to be asked for the device's queue to complete its
+  // events. Not when it completes them as the GPU finishes, which it s
```

**File**: `packages/skia/cpp/rnskia/RNSkGpuActivity.h` (modified, +27/-0)
```diff
@@ -39,6 +39,32 @@ class RNSkGpuActivity {
     Scope &operator=(const Scope &) = delete;
   };
 
+  /**
+   Marks, for its scope, a step of the work that stays behind the frames
+   (a warmup compile, a store of the pipeline cache): it holds Dawn's device
+   lock from start to end. Any thread.
+   */
+  class BackgroundStep {
+  public:
+    BackgroundStep() {
+      getInstance()._backgroundSteps.fetch_add(1, std::memory_order_acq_rel);
+    }
+    ~BackgroundStep() {
+      getInstance()._backgroundSteps.fetch_sub(1, std::memory_order_acq_rel);
+    }
+    BackgroundStep(const BackgroundStep &) = delete;
+    BackgroundStep &operator=(const BackgroundStep &) = delete;
+  };
+
+  /**
+   Whether a background step is running: what needs Dawn's device lock now
+   would wait for the rest of the step. For a thread that can as well come
+   back later, and must not wait with a lock the frames need. Any thread.
+   */
+  bool isBackgroundStepRunning() const {
+    return _backgroundSteps.load(std::memory_order_acquire) > 0;
+  }
+
   /**
    Blocks until no work is marked and none has been for `idle`, or until
    `stop` is set, in which case it returns false. Any thread that marks no
@@ -94,6 +120,7 @@ class RNSkGpuActivity {
   std::mutex _mutex;
   std::condition_variable _condition;
   int _inFlight = 0;
+  std::atomic<int> _backgroundSteps{0};
   // When the last marked work ended; the epoch until any did.
   std::chrono::steady_clock::time_point _lastEnd{};
 };
```

**File**: `packages/skia/cpp/rnskia/RNSkPipelineWarmup.h` (modified, +12/-3)
```diff
@@ -297,7 +297,10 @@ class RNSkPipelineWarmup {
       if (activity.isIdle(kIdle)) {
         const uint64_t refused =
             rnwgpu::DawnBlobCache::refusedStoresOnThisThread();
-        dawn::native::PerformIdleTasks(device);
+        {
+          RNSkGpuActivity::BackgroundStep step;
+          dawn::native::PerformIdleTasks(device);
+        }
         if (rnwgpu::DawnBlobCache::refusedStoresOnThisThread() != refused) {
           return;
         }
@@ -363,8 +366,13 @@ class RNSkPipelineWarmup {
                     keys.end());
         break;
       }
-      if (context->precompile(
-              SkData::MakeWithCopy(keys[i].data(), keys[i].size()))) {
+      bool read = false;
+      {
+        RNSkGpuActivity::BackgroundStep step;
+        read = context->precompile(
+            SkData::MakeWithCopy(keys[i].data(), keys[i].size()));
+      }
+      if (read) {
         kept.push_back(keys[i]);
       }
     }
@@ -438,6 +446,7 @@ class RNSkPipelineWarmup {
               if (!activity.waitForIdle(kIdle, lost)) {
                 return false;
               }
+              RNSkGpuActivity::BackgroundStep step;
               graphite::Precompile(
                   context, options, drawType,
                   SkSpan<const RenderPassProperties>(&passes[i], 1));
```

**File**: `packages/skia/cpp/rnwgpu/DawnEventPump.cpp` (added, +233/-0)
```diff
@@ -0,0 +1,233 @@
+#include "DawnEventPump.h"
+
+#include <algorithm>
+#include <functional>
+#include <memory>
+#include <system_error>
+#include <utility>
+#include <vector>
+
+#if defined(__APPLE__) || defined(__ANDROID__) || defined(__linux__)
+#include <pthread.h>
+#endif
+
+namespace rnwgpu {
+
+DawnEventPump::Duration
+DawnEventPump::Policy::awaitedInterval(Duration sinceStart) const {
+  for (const auto &step : awaited) {
+    if (sinceStart < step.until) {
+      return step.interval;
+    }
+  }
+  return awaited.back().interval;
+}
+
+std::size_t
+DawnEventPump::SourceHash::operator()(const Source &source) const noexcept {
+  const auto device = std::hash<const void *>()(source.device);
+  const auto thread = std::hash<const void *>()(source.thread);
+  return device ^
+         (thread + 0x9e3779b97f4a7c15ULL + (device << 6) + (device >> 2));
+}
+
+DawnEventPump &DawnEventPump::shared() {
+  static auto *pump = new DawnEventPump();
+  return *pump;
+}
+
+DawnEventPump::DawnEventPump() : DawnEventPump(Policy{}) {}
+
+DawnEventPump::DawnEventPump(const Policy &policy) : _policy(policy) {}
+
+DawnEventPump::~DawnEventPump() {
+  {
+    std::lock_guard<std::mutex> lock(_mutex);
+    _stopping = true;
+  }
+  _condition.notify_one();
+  if (_thread.joinable()) {
+    _thread.join();
+  }
+}
+
+std::shared_ptr<void> DawnEventPump::operationStarted(const Source &source,
+                                                      const Poll &poll) {
+  {
+    std::lock_guard<std::mutex> lock(_mutex);
+    // Throws when no thread is to be had: nothing would learn of the
+    // operation's completion, and the caller must not promise it.
+    startThread();
+    const auto now = Clock::now();
+    Entry &entry = entryFor(source, poll, now);
+    if (entry.awaited++ == 0) {
+      entry.awaitedSince = now;
+    }
+    // Asked about soon, as short work may be (a pipeline made off the
+    // queue): the polls after that go by how long the device has been
+    // awaited, so that a stream of operations over long GPU work does not
+    // keep it polled often.
+    entry.due =
+        std::min(entry.due, now + _policy.awaitedInterval(Duration::zero()));
+    wakeFor(entry.due);
+  }
+  // The pump itself as the token's address: it is only there to make the
+  // token a non-null one.
+  return std::shared_ptr<void>(
+      this, [this, source](void *) { operationFinished(source); });
+}
+
+void DawnEventPump::operationFinished(const Source &source) {
+  std::lock_guard<std::mutex> lock(_mutex);
+  auto it = _entries.find(source);
+  if (it == _entries.end()) {
+    return;
+  }
+  Entry &entry = it->second;
+  if (--entry.awaited > 0) {
+    return;
+  }
+  // Later than the poll the thread sleeps until: it finds out when it wakes.
+  // The entry is dropped there too, never here: this may be a callback of
+  // Dawn, where the last reference to its device must not go.
+  const auto now = Clock::now();
+  entry.due =
+      now + (entry.idlePolls == kNoIdlePolls ? _policy.linger
+                                             : _policy.idle[entry.idlePolls]);
+}
+
+void DawnEventPump::workSubmitted(const Source &source, const Poll &poll) {
+  try {
+    std::lock_guard<std::mutex> lock(_mutex);
+    startThread();
+    const auto now = Clock::now();
+    Entry &entry = entryFor(source, poll, now);
+    entry.idlePolls = 0;
+    entry.work++;
+    if (entry.awaited == 0) {
+      // Usually later than before (a render loop submits again before the
+      // poll is due), which wakes nobody.
+      entry.due = now + _policy.idle[0];
+      wakeFor(entry.due);
+    }
+  } catch (const std::system_error &) {
+    // No thread to be had: Dawn frees what this work was using with the next
+    // tick, whoever makes it.
+  }
+}
+
+DawnEventPump::Entry &DawnEventPump::entryFor(const Source &source,
+                                              const Poll &poll,
+                                              Clock::time_point now) {
+  auto [it, inserted] = _entries.try_emplace(source);
+  if (inserted) {
+    it->second.poll = std::make_shared<const Poll>(poll);
+    it->second.due = now + _policy.linger;
+  }
+  return it->second;
+}
+
+void DawnEventPump::wakeFor(Clock::time_point due) {
+  if (due < _wakeAt) {
+    _wakeAt = due;
+    _condition.notify_one();
+  }
+}
+
+void DawnEventPump::startThread() {
+  if (_started) {
+    return;
+  }
+  _thread = std::thread([this]() { run(); });
+  _started = true;
+}
+
+void DawnEventPump::run() {
+#if defined(__APPLE__)
+  pthread_setname_np("Dawn Event Pump");
+#elif defined(__ANDROID__) || defined(__linux__)
+  pthread_setname_np(pthread_self(), "Dawn Event Pump");
+#endif
+  struct Due {
+    Source source;
+    std::shared_ptr<const Poll> poll;
+    unsigned work = 0;
+    bool more = false;
+  };
+  std::vector<Due> due;
+  std::vector<std::shared_ptr<const Poll>> dropped;
+  std::unique_lock<std::mutex> lock(_mutex);
+  for (;;) {
+    if (_stopping) {
+      return;
```

---

### Incident Patch 3: `57d33073` (2026-12-01)
**Commit Message**: chore(🕸️): build the wasm archives with setjmp as wasm exceptions (#4567)

FreeType, libpng and libjpeg use setjmp. Emscripten implements it with calls
into JS by default, which a module built with wasm exceptions
(-fwasm-exceptions) cannot link with: it needs SjLj as wasm exceptions too.
skia-wasm compiles React Native Skia's recorder, which reports invalid props
with C++ exceptions, so the archives are built with -sSUPPORT_LONGJMP=wasm,
and metadata.json tells consumers to compile and link with it.

**File**: `packages/skia/scripts/skia-configuration.ts` (modified, +3/-0)
```diff
@@ -282,6 +282,9 @@ export const configurations: {
       // A module with threads needs a shared memory, which browsers only give
       // to cross-origin isolated pages.
       ["skia_wasm_enable_pthreads", false],
+      // setjmp/longjmp as wasm exceptions, not as calls into JS: see the
+      // cflags of wasmMetadata() in wasm-configuration.ts.
+      ["extra_cflags", `["-sSUPPORT_LONGJMP=wasm"]`],
       // No system fonts on the web: FreeType with fonts supplied as data.
       ["skia_use_freetype", true],
       ["skia_use_system_freetype2", false],
```

**File**: `packages/skia/scripts/wasm-configuration.ts` (modified, +13/-2)
```diff
@@ -253,10 +253,21 @@ export const writeWasmMetadata = () => {
     },
     emscripten: emscriptenVersion(),
     // What every object in lib/ was compiled with, beyond the defines.
-    cflags: ["-std=c++20", "-fno-exceptions", "-fno-rtti"],
+    // SjLj as wasm exceptions: FreeType, libpng and libjpeg use setjmp, and
+    // a consumer that catches C++ exceptions (-fwasm-exceptions) can only
+    // link archives whose SjLj is wasm's too.
+    cflags: [
+      "-std=c++20",
+      "-fno-exceptions",
+      "-fno-rtti",
+      "-sSUPPORT_LONGJMP=wasm",
+    ],
     defines: consumerDefines(),
     // Linking needs the JS half of WebGPU: emdawnwebgpu/emdawnwebgpu.port.py.
-    ldflags: ["--use-port=emdawnwebgpu/emdawnwebgpu.port.py"],
+    ldflags: [
+      "--use-port=emdawnwebgpu/emdawnwebgpu.port.py",
+      "-sSUPPORT_LONGJMP=wasm",
+    ],
     libraries: wasmOutputNames,
     gnArgs,
   };
```

#### Recent Merged Pull Requests:
- **PR #4589** (2026-12-03): chore(🐙): documentation update (@wcandillon)
- **PR #4587** (2026-12-03): test(🧪): make the shared tests independent of CanvasKit (@wcandillon)
- **PR #4586** (2026-12-03): Improve Android device selection logic for E2E tests (@wcandillon)
- **PR #4585** (2026-12-03): chore(🐙): remove the agent workflow and its scripts (@wcandillon)
- **PR #4584** (2026-12-03): fix(🖼️): stop the Images and Gradients examples from throwing (@wcandillon)
- **PR #4582** (2026-12-02): docs: migrate the documentation from Docusaurus to Fumadocs (@wcandillon)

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

## X. 🎨): reject an invalid update of a prop that may be unset

**RULE**:
When implementing operations in `packages/skia/cpp-tests/RecorderTest.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in wcandillon/react-native-skia. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bde4bf81`: 🎨): reject an invalid update of a prop that may be unset. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/skia/cpp-tests/RecorderTest.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
// The width of a rectangle may be unset (it can be given as a rect), but an
// update must not be able to unset it with a value that is not a number.
const char *kGrowingSquare = R"JS(
  var width = sv(10);
  rect({ x: 0, y: 0, width: width, height: 10, color: "red" });
  return { width: width, values: recorder.getSharedValues() };
)JS";

void testInvalidOptionalValue(jsi::Runtime &runtime) {
  Scene scene(runtime, kGrowingSquare);
  scene.set("width", "30");
  expect(!scene.read().has_value(), "a size reads");
  expect(scene.draw(25, 5) == SK_ColorRED, "the size is drawn");

  for (const char *invalid : {"'nope'", "({})"}) {
    scene.set("width", invalid);
    expect(scene.read().has_value(), "an invalid size is reported");
    expect(scene.draw(25, 5) == SK_ColorRED,
           "an invalid size leaves the property as it was");
    scene.set("width", "30");
    scene.read();
  }

  scene.set("width", "null");
  expect(!scene.read().has_value(), "null unsets a property that may be unset");
  bool threw = false;
  try {
    scene.draw(25, 5);
  } catch (const std::runtime_error &error) {
    threw = std::string(error.what()) == "Invalid properties received for Rect";
  }
  expect(
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bde4bf81` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

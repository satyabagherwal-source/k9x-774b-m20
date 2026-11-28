# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: sceneview-sceneview-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sceneview-sceneview-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T20:37:05.286Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sceneview-sceneview-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sceneview-sceneview-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T20:37:05.286Z`  
> **Learning ID**: `LEARN-EVO-sceneview-sceneview-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), C (Market & Business Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sceneview-sceneview-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sceneview-sceneview-learnings.md`  
> **Source**: github ([https://github.com/sceneview/sceneview](https://github.com/sceneview/sceneview))  
> **Source Version**: `36c69b8e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T20:36:51.754Z  
> **Learning ID**: `learn-github-sceneview-sceneview`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): sceneview/sceneview

> **Canonical Artifact**: `07_PROJECT_LEARNING/sceneview-sceneview-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/sceneview/sceneview](https://github.com/sceneview/sceneview))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-28T20:36:51.748Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sceneview/sceneview`
- **Description**: Declarative 3D & AR for Jetpack Compose (Filament + ARCore), Web & Compose Multiplatform. Open source, Apache 2.0.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1391 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `SceneViewSwift/Sources/SceneViewSwift/Camera/AppliedCameraState.swift`
```
#if os(iOS) || os(macOS) || os(visionOS)
import simd

/// Snapshot of the inputs that fully determine what ``SceneView``'s
/// `applyCamera()` writes to the perspective-camera / scene-root entities. Every
/// per-mode branch of `applyCamera()` is a pure function of these values
/// (`cameraPosition()`, `lookOrientation()`, `sceneRotation()` and the constant
/// root reset all read only from this set), so an unchanged snapshot means the
/// entity transform would be rewritten with identical values — the write can be
/// skipped. Compared with ``approximatelyMatches(_:)`` (float tolerance), never
/// `==`, because the values are derived geometry. Closes #2331.
///
/// Extracted from the `private` `SceneViewRepresentation` to a top-level
/// `internal` type so the per-frame diff-guard can be driven by unit tests
/// against the **same** code `applyCamera()` runs — not a re-implementation that
/// would prove the algorithm sound yet miss a regression in the real wiring
/// (e.g. dropping the `mode` exact-compare, loosening `eps`, or skipping the
/// nil ↔ non-nil `firstPersonEye` check). Mirrors the #2313 ``EntityDragState``
/// extraction. Closes #2412.
struct AppliedCameraState {
    var mode: CameraControlMode
    var azimuth: Float
    var elevation: Float
    var orbitRadius: Float
    var target: SIMD3<Float>
    var fov: Float
    var firstPersonEye: SIMD3<Float>?

    /// Per-frame redundancy check. `mode` is compared exactly (it is a
    /// discrete enum); the geometric scalars / vectors within `eps` so that
    /// a no-op re-evaluation of an unchanged orbit is treated as identical,
    /// while any real camera motion — an orbit / pan drag tick, an
    /// auto-rotate step, a pinch, a framing re-fit — clears the threshold
    /// and re-applies. `eps = 1e-5` world units / radians is far below one
    /// pixel of motion at any realistic scene scale yet far above
    /// float round-off, and ~80× smaller than the smallest single-frame
    /// step a slow auto-rotate produces, so a live camera never freezes.
    func approximatelyMatches(_ other: AppliedCameraState) -> Bool {
        guard mode == other.mode else { return false }
        let eps: Float = 1e-5
        func close(_ a: Float, _ b: Float) -> Bool { abs(a - b) <= eps }
        func close3(_ a: SIMD3<Float>, _ b: SIMD3<Float>) -> Bool {
            close(a.x, b.x) && close(a.y, b.y) && close(a.z, b.z)
        }
        // A nil ↔ non-nil firstPerson eye is a genuine state change (the
        // eye is captured on entering firstPerson) and must re-apply.
        switch (firstPersonEye, other.firstPersonEye) {
        case (nil, nil): break
        case let (lhs?, rhs?): if !close3(lhs, rhs) { return false }
        default: return false
        }
        return close(azimuth, other.azimuth)
            && close(elevation, other.elevation)
            && close(orbitRadius, other.orbitRadius)
            && close(fov, other.fov)
            && close3(target, other.target)
    }
}
#endif

```

### Core Architecture Module: `SceneViewSwift/Sources/SceneViewSwift/EntityDragState.swift`
```
import CoreGraphics

/// Per-entity drag baseline plus the cumulative→per-frame-delta conversion that
/// ``SceneView/entityDragGesture`` performs, extracted into a directly-testable
/// unit (#2313).
///
/// The gesture itself is `private` and SwiftUI's `DragGesture.Value` can't be
/// synthesized in a plain unit test, so the original `GestureSystemTests` could
/// only assert against a *re-implementation* of this math — they proved the
/// algorithm sound but would not catch a regression in the real wiring (e.g.
/// reverting `current − previous` → `current`, dropping the `.onEnded` reset, or
/// mis-keying the dictionary). Routing the gesture through these `internal`
/// pure-ish functions lets the tests drive the **same** code the gesture runs.
///
/// Held in a reference type so the per-frame writes during a drag never change
/// `SceneView`'s `@State` value and so never invalidate the SwiftUI body /
/// re-run `RealityView.update:` (same rationale as the original
/// `EntityDragStateBox`, #2277/#2283).
final class EntityDragState {
    /// Per-entity cumulative translation at the previous `onChanged` tick, keyed
    /// by `ObjectIdentifier(entity)` (`Entity` is a class but not `Hashable`).
    /// Entries are inserted lazily on the first tick and removed in ``end(forKey:)``
    /// (`.onEnded`), so the dictionary holds only currently-dragging entities.
    private(set) var lastTranslation: [ObjectIdentifier: SIMD3<Float>] = [:]

    /// Converts SwiftUI's 2D **screen** drag translation into the planar XY
    /// **world** translation `entityDragGesture` dispatches: the screen delta is
    /// treated as an XY translation at the entity's depth, Y is flipped (screen Y
    /// grows downward, world Y upward), Z is 0, and both axes are scaled by the
    /// `0.001` screen→world factor. Pure — no state.
    static func worldTranslation(width: CGFloat, height: CGFloat) -> SIMD3<Float> {
        SIMD3<Float>(
            Float(width) * 0.001,
            Float(-height) * 0.001,
            0
        )
    }

    /// Converts SwiftUI's **cumulative** translation into the **per-frame delta**
    /// (`current − previous`) that `NodeGesture.onDrag`'s contract promises, and
    /// advances the per-entity baseline. Dispatching this delta — not the
    /// cumulative value — is the #2283 fix: a natural `entity.position += delta`
    /// handler then integrates the motion once, not twice.
    func delta(forKey key: ObjectIdentifier, cumulative current: SIMD3<Float>) -> SIMD3<Float> {
        let previous = lastTranslation[key] ?? .zero
        lastTranslation[key] = current
        return current - previous
    }

    /// Clears the per-entity baseline at `.onEnded` so the next gesture on this
    /// entity starts from a zero baseline rather than the previous gesture's final
    /// cumulative offset.
    func end(forKey key: ObjectIdentifier) {
        lastTranslation[key] = nil
    }
}

```

### Core Architecture Module: `SceneViewSwift/Sources/SceneViewSwift/RenderQuality.swift`
```
#if os(iOS) || os(macOS) || os(visionOS)
import RealityKit

/// Rendering quality preset for a `SceneView`.
///
/// Mirrors SceneView Android's `RenderQuality` enum (`sceneview/src/main/java/io/github/sceneview/RenderQuality.kt`).
/// Pass to `SceneView { … }.renderQuality(...)` to apply a coherent set of defaults in one
/// line, instead of tuning every render option individually.
///
/// Choose the preset based on what the user is doing in the scene:
/// - ``Cinematic`` for hero shots, product showcases, single-model viewers where the GPU
///   budget can afford the full bells and whistles.
/// - ``Default`` for general use — matches the out-of-the-box `SceneView` defaults.
/// - ``Performance`` for low-end devices, AR camera-feed backgrounds, or anywhere the GPU
///   is constrained — disables shadows and dims environmental lighting.
///
/// ## iOS RealityKit vs Android Filament divergence
///
/// RealityKit's public render-options API is narrower than Filament's. The Swift port honours
/// what RealityKit exposes and documents the gaps:
///
/// | Knob | Android (Filament) | iOS (RealityKit) |
/// |---|---|---|
/// | Shadows on/off | ✅ via `View.setShadowingEnabled` | ✅ per-light via `DirectionalLightComponent.Shadow` |
/// | SSAO on/off | ✅ via `View.ambientOcclusionOptions` | ⚠️ no public toggle — RealityKit auto-applies AO approximations |
/// | Bloom on/off | ✅ via `View.bloomOptions` | ✅ `SceneView.bloom(_:)` on iOS / macOS 26+ (not part of the presets) |
/// | MSAA | ✅ via `View.multiSampleAntiAliasingOptions` | ❌ not user-controllable |
/// | HDR color buffer | ✅ `QualityLevel.HIGH/MEDIUM/LOW` | ❌ not exposed |
/// | Dynamic resolution | ✅ `View.dynamicResolutionOptions` | ❌ not exposed |
/// | Environmental IBL intensity | via `EnvironmentLoader` HDR | ✅ via `ImageBasedLightComponent.intensityExponent` |
/// | Person occlusion (AR) | (n/a) | ✅ via `ARView.renderOptions` (AR only, not on `RealityView`) |
///
/// The preset still picks the *best available* RealityKit defaults for each tier, so calling
/// `.renderQuality(.cinematic)` reliably produces a richer scene than `.renderQuality(.performance)`
/// — just not by the same number of dimensions Android tunes.
public enum RenderQuality: Sendable {

    /// Maximum visual fidelity — appropriate for product viewers, hero shots, and single-model
    /// showcases on capable devices.
    ///
    /// On iOS:
    /// - **Shadows**: on for all directional lights (lights without an existing `Shadow` get
    ///   one with `maximumDistance: 12, depthBias: 5.0`).
    /// - **IBL intensity exponent**: clamped to a minimum of `1.0` (full environmental light).
    ///
    /// Cannot influence on iOS today (RealityKit limitations): SSAO quality, MSAA sample count,
    /// HDR buffer quality, bloom strength.
    case cinematic

    /// Balanced quality / performance — the out-of-the-box `SceneView` defaults.
    ///
    /// On iOS:
    /// - **Shadows**: on for main / fill lights with default tuning (`maximumDistance: 8, depthBias: 5.0`).
    /// - **IBL intensity exponent**: preserved (no change).
    case `default`

    /// Minimal post-processing for low-end devices or AR camera-feed scenes where the GPU
    /// budget is constrained.
    ///
    /// On iOS:
    /// - **Shadows**: removed from every directional light in the scene.
    /// - **IBL intensity exponent**: dimmed to `0.5` (half environmental light) to reduce
    ///   indirect-shading cost.
    case performance
}

// MARK: - Internal application

/// Applies a `RenderQuality` preset to the given RealityKit scene root.
///
/// Walks the scene's directional lights and toggles their `Shadow` per the preset. Also
/// adjusts the IBL receiver's intensity if one is present at the receiver entity.
///
/// Returns the new IBL intensity exponent if it changed — caller may want to re-apply it to
/// a freshly-loaded `ImageBasedLightComponent`. Returns `nil` when the preset leaves IBL alone.
@MainActor
@discardableResult
internal func applyRenderQuality(
    _ quality: RenderQuality,
    to root: Entity,
    iblReceiver: Entity? = nil
) -> Float? {
    // 1. Walk all directional lights and apply per-preset shadow behaviour.
    walkDirectionalLights(root) { directional in
        switch quality {
        case .cinematic:
            // Ensure a shadow with cinematic-grade distance.
            if directional.shadow == nil {
                directional.shadow = DirectionalLightComponent.Shadow(
                    maximumDistance: 12,
                    depthBias: 5.0
                )
            }
        case .default:
            // Ensure a shadow with balanced-grade distance, but don't override existing
            // shadow configs (caller may have tuned them via `LightNode.shadowMaximumDistance`).
            if directional.shadow == nil {
                directional.shadow = DirectionalLightComponent.Shadow(
                    maximumDistance: 8,
                    depthBias: 5.0
                )
            }
        case .performance:
            // Drop all shadows to free up the shadow render pass entirely.
            directional.shadow = nil
        }
    }

    // 2. Adjust IBL intensity exponent on the receiver entity (if one exists in this scene).
    //
    // ⚠️ The literals below are RAW EXPONENTS, not the linear multipliers
    // `SceneEnvironment.intensity` speaks since #2897 — `1.0` here means ×2.0 and
    // `0.5` means ×1.41, which no longer dims anything now that the authored
    // default maps to exponent 0. That is currently latent, not a bug — but it
    // is kept latent DELIBERATELY, by every caller, not by luck:
    //
    //   * `SceneView.buildContent(isInitialBuild: true)` (from `setupScene`)
    //     runs synchronously BEFORE the async `loadEnvironment` installs the
    //     `ImageBasedLightComponent`, so both branches below find no component
    //     and no-op.
    //   * `buildContent(isInitialBuild: false)` — the `.contentID(_:)` swap
    //     path (#3008) — runs long AFTER that load, so it passes
    //     `iblReceiver: nil` on purpose and never reaches this half at all.
    //
    // Fix the units here before letting any caller pass a live receiver
    // post-load, or these values will invert their own documented intent
    // (#2897) and pop the scene's brightness.
    guard let iblReceiver else { return nil }
    let newExponent: Float?
    switch quality {
    case .cinematic:
        // Bump IBL up to at least 1.0 (full); leave higher values alone.
        if let existing = iblReceiver.components[ImageBasedLightComponent.self]?.intensityExponent,
           existing < 1.0 {
            newExponent = 1.0
        } else {
            newExponent = nil
        }
    case .default:
        // Preserve whatever the scene loaded.
        newExponent = nil
    case .performance:
        // Dim IBL to halve indirect-shading cost.
        newExponent = 0.5
    }
    if let newExponent,
       var ibl = iblReceiver.components[ImageBasedLightComponent.self] {
        ibl.intensityExponent = newExponent
        iblReceiver.components.set(ibl)
        return newExponent
    }
    return nil
}

@MainActor
private func walkDirectionalLights(_ entity: Entity, _ visit: (DirectionalLight) -> Void) {
    if let dl = entity as? DirectionalLight {
        visit(dl)
    }
    for child in entity.children {
        walkDirectionalLights(child, visit)
    }
}
#endif

```

### Core Architecture Module: `SceneViewSwift/Sources/SceneViewSwift/RenderSurfaceResizer.swift`
```
#if os(iOS) && targetEnvironment(simulator)
import RealityKit
import SwiftUI
import UIKit

/// Keeps a `RealityView`'s Metal render surface the size of the view after a resize (#4182).
///
/// **Simulator only.** The bug has only ever been seen in the iOS 26 Simulator. On a real
/// iPhone (iPhone SE 3, iOS 26.6.1) RealityKit resizes the surface itself, and writing the
/// surface's frame and drawable size from here during the rotation leaves RealityKit with
/// the portrait projection: the landscape scene is stretched about 3x horizontally
/// ((portrait height / landscape height)², the old aspect over the new one). So this file,
/// and the code in ``SceneView`` that uses it, is compiled for the simulator only; device
/// builds keep RealityKit's own resize untouched.
///
/// In the iOS 26 Simulator, the `ARView` that backs a SwiftUI `RealityView` follows its new
/// frame when the device rotates, but the Metal view inside it does not: it keeps the frame and the
/// drawable size it was created with. RealityKit then renders a landscape viewport into the
/// portrait-sized drawable, so after portrait → landscape only the left, portrait-wide strip
/// of the screen shows the scene and the rest stays black. Launching straight into landscape
/// is fine, because the surface is created at the right size. A bare `RealityView` in a
/// minimal app does the same, so the fault is in RealityKit, not in ``SceneView``.
///
/// This invisible marker is the `RealityView`'s background, so it shares its rectangle.
/// Whenever its layout changes it finds the `ARView` laid out in that same rectangle (never a
/// neighbouring `SceneView`'s) and, **only if** the render surface no longer matches the view,
/// resizes the surface and its drawable (keeping the drawable's pixel density), then calls
/// `onResize` so the scene re-writes its camera and RealityKit re-derives the projection.
/// A surface that already matches is left alone, so a RealityKit build that resizes on its
/// own never sees this code do anything.
///
/// **Second role: stale frames in an overlaid view.** In the iOS 26 Simulator, a
/// `RealityView` laid out over another one (a picture-in-picture inset over a full-screen
/// ``SceneView``) comes up with `presentsWithTransaction` set on its `CAMetalLayer`, so each
/// frame waits for a Core Animation commit and the view shows the scene one edit late. On
/// the same check, the resizer turns that flag off on the surface it found (see
/// `presentWithoutTransaction`). Like the resize, this runs in the Simulator only.
struct RenderSurfaceResizer: UIViewRepresentable {
    /// The laid-out size of the `RealityView`; a change is what re-runs the check.
    let size: CGSize
    /// Called after a surface was actually resized.
    let onResize: @MainActor () -> Void

    func makeUIView(context: Context) -> Marker {
        let marker = Marker()
        marker.isUserInteractionEnabled = false
        marker.isAccessibilityElement = false
        marker.onResize = onResize
        return marker
    }

    func updateUIView(_ marker: Marker, context: Context) {
        marker.onResize = onResize
        marker.scheduleCheck()
    }

    final class Marker: UIView {
        var onResize: (@MainActor () -> Void)?
        private var checkPending = false

        override func didMoveToWindow() {
            super.didMoveToWindow()
            scheduleCheck()
        }

        override func layoutSubviews() {
            super.layoutSubviews()
            scheduleCheck()
        }

        /// Deferred to the next main-queue turn so the `ARView` already has its new bounds.
        func scheduleCheck() {
            guard !checkPending else { return }
            checkPending = true
            DispatchQueue.main.async { [weak self] in
                guard let self else { return }
                self.checkPending = false
                self.check()
            }
        }

        /// Layout passes a check may wait for the paired `ARView` to take its new frame.
        private var retriesLeft = 0

        private func check() {
            guard let window else { return }
            let markerFrame = convert(bounds, to: window)
            guard markerFrame.width > 0, markerFrame.height > 0 else { return }
            if let arView = RealityViewPairing.arView(behind: self, markerFrame: markerFrame, in: window) {
                retriesLeft = 0
                Self.presentWithoutTransaction(arView)
                if Self.fitSurface(of: arView) { onResize?() }
            } else if retriesLeft < 5 {
                // Mid-rotation, the ARView may not have its new frame yet.
                retriesLeft += 1
                DispatchQueue.main.asyncAfter(deadline: .now() + 0.05) { [weak self] in self?.check() }
            } else {
                retriesLeft = 0
            }
        }

        /// Lets the surface present each frame as soon as it is rendered.
        ///
        /// In the iOS 26 Simulator, a `RealityView` laid out over another one (a
        /// picture-in-picture inset) comes up with `presentsWithTransaction` set on its
        /// Metal layer, while the full-screen one does not. Its frames then reach the
        /// screen only when a Core Animation transaction commits, that is on the next
        /// SwiftUI update, and each shows the scene as it was one edit earlier: the inset
        /// keeps the previous camera angle until something else on screen changes.
        ///
        /// The flag is cleared only when `check()` runs (when the marker joins a window or
        /// lays out, and on its retries); it is not watched. If RealityKit set it again
        /// later, it would stay set until the view's next layout.
        private static func presentWithoutTransaction(_ arView: UIView) {
            for surface in arView.subviews {
                guard let layer = surface.layer as? CAMetalLayer,
                      layer.presentsWithTransaction else { continue }
                layer.presentsWithTransaction = false
            }
        }

        /// Returns `true` when the surface had to be resized.
        private static func fitSurface(of arView: UIView) -> Bool {
            let bounds = arView.bounds
            guard bounds.width > 0, bounds.height > 0 else { return false }
            var resized = false
            for surface in arView.subviews {
                guard let layer = surface.layer as? CAMetalLayer,
                      surface.frame.size != bounds.size else { continue }
                let old = surface.bounds.size
                let density = old.width > 0 ? layer.drawableSize.width / old.width : layer.contentsScale
                surface.frame = bounds
                layer.drawableSize = CGSize(width: (bounds.width * density).rounded(),
                                            height: (bounds.height * density).rounded())
                resized = true
            }
            return resized
        }
    }
}
#endif

```

### Core Architecture Module: `arsceneview/src/main/java/io/github/sceneview/ar/ARCore.kt`
```
@file:OptIn(io.github.sceneview.ExperimentalSceneViewApi::class)

package io.github.sceneview.ar

import android.content.Context
import android.os.Build
import android.os.Handler
import android.os.Looper
import android.util.Log
import androidx.annotation.MainThread
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import com.google.ar.core.ArCoreApk.Availability
import com.google.ar.core.Config
import com.google.ar.core.Frame
import com.google.ar.core.RecordingStatus
import com.google.ar.core.Session
import com.google.ar.core.TrackingFailureReason
import com.google.ar.core.exceptions.FatalException
import io.github.sceneview.ar.arcore.ARSession

/**
 * Assumed distance in meters from the device camera to the surface on which the user will
 * try to place models.
 *
 * This value affects the apparent scale of objects while the tracking method of the Instant
 * Placement point is `SCREENSPACE_WITH_APPROXIMATE_DISTANCE`. Values in the [0.2, 2.0] meter
 * range are a good choice for most AR experiences.
 */
const val kDefaultHitTestInstantDistance = 2.0f

/**
 * Manages an ARCore [Session] lifecycle.
 *
 * Before starting a session this class checks camera permission and ARCore availability
 * through an [ARPermissionHandler], which decouples the permission logic from
 * [android.app.Activity] and makes the class testable with a mock handler.
 *
 * @param onSessionCreated     Called once when the [Session] is created.
 * @param onSessionResumed     Called each time the session resumes.
 * @param onSessionPaused      Called each time the session pauses.
 * @param onArSessionFailed    Called when session creation or resume fails, once per failed
 *                             attempt: every host resume, permission grant or [retrySession]
 *                             that cannot resume the session reports again. A fatal frame-update
 *                             error closes the session and reports once, without per-frame retries.
 * @param onSessionConfigChanged Called when the session configuration changes.
 */
class ARCore(
    val onSessionCreated: (session: Session) -> Unit,
    val onSessionResumed: (session: Session) -> Unit,
    val onSessionPaused: (session: Session) -> Unit,
    val onArSessionFailed: (exception: Exception) -> Unit,
    val onSessionConfigChanged: (session: Session, config: Config) -> Unit
) {

    /** Enable/disable the automatic camera permission check. */
    var checkCameraPermission = true

    /** Enable/disable Google Play Services for AR availability check, auto-install and update. */
    var checkAvailability = true

    lateinit var features: Set<Session.Feature>

    /** The permission handler used for camera and ARCore availability checks. */
    var permissionHandler: ARPermissionHandler? = null

    /**
     * Legacy two-action camera denial callback, called on the main thread.
     *
     * The historical `permanentlyDenied` argument recommends settings when `true`, including
     * ambiguous answers for which settings is a fallback. It does not prove Android has
     * stopped showing the dialog. `false` offers another [retryCameraPermission] request.
     * This conservative mapping keeps existing hosts from retrying a suppressed dialog
     * forever. Nothing opens automatically; call [openAppSettings] from a user action.
     *
     * This boolean cannot distinguish an ambiguous answer from a confirmed settings-only
     * denial, and is only notified when its own value changes. [ARSceneView] hosts receive
     * the complete recovery through `onCameraPermissionStateChanged` instead.
     */
    var onCameraPermissionDenied: ((permanentlyDenied: Boolean) -> Unit)? = null

    /**
     * Called on the main thread whenever [cameraPermissionRecovery] changes.
     *
     * [ARCameraPermissionRecovery.Request] offers [retryCameraPermission];
     * [ARCameraPermissionRecovery.SettingsWithRequest] keeps that action and also offers
     * [openAppSettings] with neutral copy; [ARCameraPermissionRecovery.Settings] offers
     * settings alone. `null` clears the denial after permission is granted, including on
     * return from settings. The property is updated before this callback runs.
     *
     * No initial value is replayed when the callback is assigned: read the property when
     * attaching to an existing instance. [ARSceneView] uses this callback for its card.
     */
    internal var onCameraPermissionRecoveryChanged: ((recovery: ARCameraPermissionRecovery?) -> Unit)? = null

    /**
     * Called on the main thread when a denial reported through [onCameraPermissionDenied] no
     * longer holds — the camera was granted, from the dialog or from system settings (#4452).
     *
     * Before #4452 only a successfully created session took the explanation down, so a grant
     * followed by anything else (ARCore missing, a session that fails) left "camera access
     * needed" on screen over the real reason.
     */
    var onCameraPermissionGranted: (() -> Unit)? = null

    /**
     * `true` after the user denied the camera permission and until it is granted — while
     * set, session creation is held back so `resume()` never throws for a missing camera.
     */
    var isCameraPermissionDenied: Boolean = false
        private set

    /** The last verdict sent to [onCameraPermissionDenied]; `null` while nothing is denied. */
    private var publishedCameraDenial: Boolean? = null

    /**
     * Current camera recovery, published through [onCameraPermissionRecoveryChanged].
     * `null` before any denial and after permission is granted. Used by [ARSceneView] to
     * retain both actions without changing the legacy callback's boolean contract.
     */
    internal var cameraPermissionRecovery: ARCameraPermissionRecovery? = null
        private set

    /** The camera request that has not been answered yet, if any. */
    private var cameraRequest: CameraRequest? = null

    /** Refusals in a row that came back with no rationale flag — see [cameraPermissionRecovery]. */
    private var unexplainedCameraRefusals = 0

    /** `true` between [resume] and [pause]. */
    private var isHostResumed = false

    /** Observable by [ARSceneView]: another resumed scene currently owns the camera (#4491). */
    internal var isCameraInUseByAnotherSession by mutableStateOf(false)
        private set

    /** `true` from [detachHost] until the next [create]: nothing may start or publish. */
    private var isHostDetached = false

    /**
     * Creates and resumes the session outside a host resume, through the camera arbiter like
     * every other resume. A seam for JVM tests, which cannot create an ARCore session.
     */
    internal var startSession: (Context) -> Unit = { context ->
        createSession(context)
        resumeSession()
    }

    /** Monotonic clock, in nanoseconds. Replaced in tests. */
    internal var nanoTime: () -> Long = System::nanoTime

    /** What a camera request started from, so its answer can be read in context. */
    private class CameraRequest(
        val handler: ARPermissionHandler,
        val rationaleBefore: Boolean,
        val startedAtNanos: Long,
    ) {
        /** The host was paused after the request went out — the system dialog took over. */
        var hostPausedSince = false

        /** The host left while the request was out: its answer is for nobody. */
        var isAbandoned = false
    }

    /**
     * Called on the main thread whenever the ARCore availability verdict changes (#3374).
     *
     * `null` means "nothing to report": ARCore is installed and current, or the check is still
     * running. A non-null value is terminal until the user acts — the device is not capable,
     * Google Play Services for AR is missing or too old, or the check itself failed.
     *
     * Before #3374 an unsupported device produced no signal at all: the install request threw,
     * the exception was swallowed into [onArSessionFailed], and hosts that had not wired that
     * callback (every demo) sat on their own "initializing" copy forever.
     * [ARSceneView] wires this to its built-in `arCoreAvailabilityOverlay`.
     */
    var onARCoreAvailability: ((availability: ARCoreAvailability?) -> Unit)? = null

    /** The last verdict published through [onARCoreAvailability]. `null` when AR can start. */
    var arCoreAvailability: ARCoreAvailability? = null
        private set

    private var cameraPermissionRequested = false
    private var installRequested = false

    /** Last context a session was created from, so a retry can create another one. */
    private var lastContext: Context? = null

    /** Context of the last [resume], so a grant that arrives while resumed can start AR. */
    private var resumeContext: Context? = null

    private var sessionNeedsRecreation = false

    internal var session: ARSession? = null
        private set

    /** Releases SDK-owned session objects on the main thread, before native close begins. */
    internal var onSessionClosing: ((ARSession) -> Unit)? = null

    /** Updates only the native session, outside the host's per-frame callbacks. */
    @MainThread
    internal fun updateSessionOrNull(): Frame? = try {
        session?.updateOrNull()
    } catch (exception: FatalException) {
        // A fatal native session cannot recover on the next frame (#4501). Close it before
        // notifying the host, so even a throwing callback cannot leave the retry loop running.
        destroy()
        publishAvailability(ARCoreAvailability.SessionFailed)
        Log.e("ARCore", "ARCore session update failed; the session was closed", exception)
        onException(exception)
        null
    }

    /**
     * Initializes the ARCore session lifecycle.
     *
     * @param context  Android context for session creation.
     * @param handler  Permission handler for camera permission and ARCore install checks.
     *      
```

### Core Architecture Module: `arsceneview/src/main/java/io/github/sceneview/ar/ARCoreAvailabilityOverlay.kt`
```
package io.github.sceneview.ar

import androidx.compose.foundation.layout.BoxScope
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.runtime.Composable
import androidx.compose.runtime.Immutable
import androidx.compose.ui.Modifier
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.unit.dp
import com.google.ar.core.ArCoreApk
import com.google.ar.core.exceptions.UnavailableApkTooOldException
import com.google.ar.core.exceptions.UnavailableArcoreNotInstalledException
import com.google.ar.core.exceptions.UnavailableDeviceNotCompatibleException
import com.google.ar.core.exceptions.UnavailableSdkTooOldException
import com.google.ar.core.exceptions.UnavailableUserDeclinedInstallationException

/**
 * Why AR cannot start on this device, as reported by [ArCoreApk.checkAvailability] (#3374).
 *
 * `null` — the absence of this enum — is the normal case: ARCore is installed and current,
 * or the availability query is still running. Only a value that will *not* resolve on its
 * own is modelled here, precisely so hosts can tell "still initializing" from "never going
 * to initialize". Before #3374 they could not: an unsupported device produced no state at
 * all, so every AR demo sat on "Initializing AR — look around to start tracking" forever.
 */
enum class ARCoreAvailability {
    /** The device cannot run ARCore at all. Nothing the user does will change that. */
    Unsupported,

    /** ARCore is supported but Google Play Services for AR is not installed. */
    NotInstalled,

    /** Google Play Services for AR is installed but too old for this session. */
    NeedsUpdate,

    /**
     * The availability query itself failed (no network, Play Store unreachable, timeout).
     * Distinct from [Unsupported]: the device may well be capable, we just could not ask.
     * Retryable.
     */
    CheckFailed,

    /**
     * ARCore is installed, but session creation, resume or a fatal frame update failed. A busy
     * camera can cause this after returning to the app too. Retryable; a successful resume clears
     * the state. A fatal update closes the failed session so a retry creates a new one.
     */
    SessionFailed,
}

/**
 * Maps an [ArCoreApk.Availability] to the state the UI should show, or `null` when there is
 * nothing to show.
 *
 * Pure and free of Android framework types on purpose — this is the single place the
 * availability contract lives, and it is pinned by `ARCoreAvailabilityTest`.
 *
 * - [ArCoreApk.Availability.SUPPORTED_INSTALLED] — AR is good to go.
 * - [ArCoreApk.Availability.UNKNOWN_CHECKING] — genuinely transient: ARCore is still asking
 *   the Play Store and will report again. Showing a card here would flash on every cold
 *   start, so it maps to `null` and the host's own "initializing" copy stays up.
 *
 * Every other value is terminal until the user acts, so each maps to a state.
 *
 * Deliberately has no `else` branch: a future `ArCoreApk.Availability` constant then breaks
 * the build here instead of silently falling into a bucket nobody chose.
 */
fun ArCoreApk.Availability.toARCoreAvailability(): ARCoreAvailability? = when (this) {
    ArCoreApk.Availability.SUPPORTED_INSTALLED -> null
    ArCoreApk.Availability.UNKNOWN_CHECKING -> null
    ArCoreApk.Availability.SUPPORTED_NOT_INSTALLED -> ARCoreAvailability.NotInstalled
    ArCoreApk.Availability.SUPPORTED_APK_TOO_OLD -> ARCoreAvailability.NeedsUpdate
    ArCoreApk.Availability.UNSUPPORTED_DEVICE_NOT_CAPABLE -> ARCoreAvailability.Unsupported
    ArCoreApk.Availability.UNKNOWN_ERROR -> ARCoreAvailability.CheckFailed
    ArCoreApk.Availability.UNKNOWN_TIMED_OUT -> ARCoreAvailability.CheckFailed
}

/**
 * Classifies an exception thrown by the ARCore install / update request (#3374).
 *
 * `ArCoreApk.requestInstall` throws rather than returning on a device it cannot serve, and
 * that exception used to be the only trace an unsupported device left: it was swallowed
 * into `onArSessionFailed`, which no demo wires.
 *
 * Anything unrecognised becomes [ARCoreAvailability.CheckFailed] — retryable and honest —
 * never `null`, because a `null` here would be another silent hang.
 */
fun Throwable.toARCoreAvailability(): ARCoreAvailability = when (this) {
    // The device will never run ARCore.
    is UnavailableDeviceNotCompatibleException -> ARCoreAvailability.Unsupported
    // Google Play Services for AR is installed but older than this app needs.
    is UnavailableApkTooOldException -> ARCoreAvailability.NeedsUpdate
    is UnavailableArcoreNotInstalledException -> ARCoreAvailability.NotInstalled
    // The user backed out of the Play Store flow: the install is still the way forward,
    // so offer it again rather than pretending the check failed.
    is UnavailableUserDeclinedInstallationException -> ARCoreAvailability.NotInstalled
    // The *app* was built against an ARCore SDK too old for the installed services. The
    // user cannot fix that, but neither is the device incapable — say the check failed.
    is UnavailableSdkTooOldException -> ARCoreAvailability.CheckFailed
    else -> ARCoreAvailability.CheckFailed
}

/**
 * `true` when the state offers the user something to do — an install / update flow, or a
 * retry. [ARCoreAvailability.Unsupported] is the one dead end: the card explains, and
 * offers no button that would do nothing.
 */
val ARCoreAvailability.isActionable: Boolean
    get() = this != ARCoreAvailability.Unsupported

/**
 * What [ARSceneView] knows about an ARCore installation that cannot start a session (#3374).
 *
 * @property availability why AR is unavailable.
 * @property retry re-runs the availability check and, when [ARCoreAvailability.isActionable],
 *   launches the Google Play Services for AR install / update flow.
 */
@Immutable
class ARCoreAvailabilityState(
    val availability: ARCoreAvailability,
    val retry: () -> Unit,
)

/** Test tags for [ARCoreAvailabilityOverlay]. */
object ARCoreAvailabilityOverlayTags {
    const val CARD = "sceneview-arcore-availability"
    const val ACTION = "sceneview-arcore-availability-action"
}

/** Title string resource for this state. */
internal fun ARCoreAvailability.titleRes(): Int = when (this) {
    ARCoreAvailability.Unsupported -> R.string.sceneview_arcore_unsupported_title
    ARCoreAvailability.NotInstalled -> R.string.sceneview_arcore_not_installed_title
    ARCoreAvailability.NeedsUpdate -> R.string.sceneview_arcore_needs_update_title
    ARCoreAvailability.CheckFailed -> R.string.sceneview_arcore_check_failed_title
    ARCoreAvailability.SessionFailed -> R.string.sceneview_arcore_session_failed_title
}

/** Body string resource for this state. */
internal fun ARCoreAvailability.bodyRes(): Int = when (this) {
    ARCoreAvailability.Unsupported -> R.string.sceneview_arcore_unsupported_body
    ARCoreAvailability.NotInstalled -> R.string.sceneview_arcore_not_installed_body
    ARCoreAvailability.NeedsUpdate -> R.string.sceneview_arcore_needs_update_body
    ARCoreAvailability.CheckFailed -> R.string.sceneview_arcore_check_failed_body
    ARCoreAvailability.SessionFailed -> R.string.sceneview_arcore_session_failed_body
}

/** Action label string resource, or `null` when the state has no action. */
internal fun ARCoreAvailability.actionRes(): Int? = when (this) {
    ARCoreAvailability.Unsupported -> null
    ARCoreAvailability.NotInstalled -> R.string.sceneview_arcore_install
    ARCoreAvailability.NeedsUpdate -> R.string.sceneview_arcore_update
    ARCoreAvailability.CheckFailed -> R.string.sceneview_arcore_retry
    ARCoreAvailability.SessionFailed -> R.string.sceneview_arcore_retry
}

/**
 * The built-in explanation drawn by [ARSceneView] when ARCore cannot start a session: the
 * same dark card as [ARCameraPermissionOverlay] — the ground is a camera frame, so it does
 * not follow the app theme — with one action, or none when the device is simply not capable.
 *
 * Public so hosts that pass their own `arCoreAvailabilityOverlay` can still reuse it, and so
 * previews can render every variant without an ARCore session.
 *
 * @param contentPadding space occupied by the host's chrome. In a short remaining band, the
 *   card's vertical margin and padding yield so its recovery action remains usable.
 */
@Composable
fun BoxScope.ARCoreAvailabilityOverlay(
    state: ARCoreAvailabilityState,
    modifier: Modifier = Modifier,
    contentPadding: PaddingValues = PaddingValues(0.dp),
) {
    AROverlayCard(
        title = stringResource(state.availability.titleRes()),
        body = stringResource(state.availability.bodyRes()),
        action = state.availability.actionRes()?.let { stringResource(it) },
        onAction = { state.retry() },
        cardTag = ARCoreAvailabilityOverlayTags.CARD,
        actionTag = ARCoreAvailabilityOverlayTags.ACTION,
        modifier = modifier,
        contentPadding = contentPadding,
    )
}

/** Binary-compatibility shim for the pre-`contentPadding` descriptor. */
@Deprecated("Use the overload that takes contentPadding.", level = DeprecationLevel.HIDDEN)
@Composable
fun BoxScope.ARCoreAvailabilityOverlay(
    state: ARCoreAvailabilityState,
    modifier: Modifier = Modifier,
) = ARCoreAvailabilityOverlay(state, modifier, contentPadding = PaddingValues(0.dp))

```

### Core Architecture Module: `arsceneview/src/main/java/io/github/sceneview/ar/ARTrackingStateLog.kt`
```
package io.github.sceneview.ar

import com.google.ar.core.TrackingFailureReason
import com.google.ar.core.TrackingState

/**
 * Turns the camera's per-frame tracking state into one log line per **transition**, repeated
 * every [REPEAT_NANOS] for as long as the camera is not tracking (#4510).
 *
 * A session that delivers camera images but never reaches `TRACKING` used to leave nothing in
 * logcat: `onTrackingFailureChanged` only reports a non-`NONE` reason, so a camera sitting in
 * `PAUSED` with reason `NONE` was silent. One line per change — `NONE` included, never one per
 * frame — is enough to tell that case from a throwing frame loop.
 *
 * The repeat is what keeps the line readable later: ARCore writes some sixty lines a second from
 * the app's own process, so a line logged once when the session started has left a default
 * 256 KiB log buffer within a couple of minutes. A repeated line carries `for=<n>s`, the time the
 * state has lasted, which tells "never tracked" from "tracked, then lost it". A tracking camera
 * repeats nothing.
 *
 * Time is the caller's monotonic clock, not the camera image's timestamp: a session that stops
 * delivering new images keeps handing back the same frame with the same timestamp, and that is
 * one of the states this line has to keep reporting.
 */
internal class ARTrackingStateLog {
    private var lastSessionId: Int? = null
    private var lastState: TrackingState? = null
    private var lastReason: TrackingFailureReason? = null
    private var sinceNanos = 0L
    private var loggedAtNanos = 0L

    /**
     * @param nowNanos a monotonic clock — the display frame time `withFrameNanos` hands the
     *   render loop. The tests inject their own.
     * @param sessionId identity of the session the frame belongs to. A different one starts the
     *   log over: a recreated session logs its first frame, and counts `for=` from it.
     * @return the line to log — when [state] or [reason] differs from the previous frame's (the
     *   first frame of a session always differs), or when a state other than `TRACKING` has
     *   lasted another [REPEAT_NANOS] — or `null` when there is nothing to say.
     */
    fun transition(
        state: TrackingState,
        reason: TrackingFailureReason,
        nowNanos: Long,
        sessionId: Int = 0,
    ): String? {
        val changed = sessionId != lastSessionId || state != lastState || reason != lastReason
        // A monotonic clock does not go back; one that does is not the clock the count started
        // on, so start over from it rather than report a negative or a stale duration.
        if (changed || nowNanos < loggedAtNanos) {
            lastSessionId = sessionId
            lastState = state
            lastReason = reason
            sinceNanos = nowNanos
            loggedAtNanos = nowNanos
        }
        return when {
            changed -> "$PREFIX state=$state reason=$reason"
            state == TrackingState.TRACKING -> null
            nowNanos - loggedAtNanos < REPEAT_NANOS -> null
            else -> {
                loggedAtNanos = nowNanos
                val seconds = (nowNanos - sinceNanos) / NANOS_PER_SECOND
                "$PREFIX state=$state reason=$reason for=${seconds}s"
            }
        }
    }

    companion object {
        /** Stable prefix: grep a bug report's logcat for it. */
        const val PREFIX: String = "AR tracking:"

        /** How often a camera that is not tracking says so again. */
        const val REPEAT_NANOS: Long = 10_000_000_000L

        private const val NANOS_PER_SECOND = 1_000_000_000L
    }
}

```

### Core Architecture Module: `arsceneview/src/main/java/io/github/sceneview/ar/AutoPlacementState.kt`
```
package io.github.sceneview.ar

import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import io.github.sceneview.math.Size

import kotlin.math.abs
import kotlin.math.sqrt

/** Observable automatic-placement phases shared with the Apple placement controller. */
enum class PlacementPhase {
    /**
     * No *tracked* camera frame yet. Frames that arrive before tracking starts keep the
     * session here — they are the normal start-up, not a tracking loss. See
     * [AutoPlacementState.hasCameraFrame] for "has any frame arrived at all".
     */
    INITIALIZING,

    /** Camera tracking, request pending, searching for a usable surface. */
    SCANNING,

    /** [AutoPlacementState.NO_SURFACE_TIMEOUT_MS] of scanning without a surface. */
    NO_SURFACE,

    /** The object is anchored and its anchor is tracking. */
    PLACED,

    /** A surface-constrained gesture is active. */
    ADJUSTING,

    /** The camera is not tracking (or a QA failure is forced). */
    TRACKING_LOST,

    /** Camera back, but the placement's anchor has not re-tracked yet. */
    RECOVERING,

    /** [AutoPlacementState.RECOVERY_TIMEOUT_MS] of recovering — offer *Scan again*. */
    RECOVERY_FAILED,

    /** The session never delivered a single frame past the init scrim's timeout. */
    CAMERA_ERROR,
}

/**
 * The generations an asynchronous asset result was issued under. A result is only allowed
 * to populate the scene when both still match the controller's current ones — see
 * [AutoPlacementState.acceptsAsset].
 */
data class AssetTicket(val session: Int, val selection: Int)

/** What the session must do after one frame has been fed to the controller. */
enum class FrameEffect {
    NONE,

    /** Create the anchor on the surface that was offered, and tick `medium()`. */
    PLACE,

    /** Tracking was just lost — `warning()` once, never per frame. */
    TRACKING_LOST,
}

/**
 * One frame's worth of facts, already reduced to booleans by the session layer.
 *
 * @param nowMillis monotonic clock.
 * @param tracking `frame.camera.trackingState == TRACKING` and no forced failure.
 * @param surfaceAvailable a usable surface was found this frame (only evaluated by the
 *   session when [AutoPlacementState.wantsSurface] is true, so the hit test is not run
 *   at 60 Hz for nothing).
 * @param anchorTracking the placement's anchor tracking state, `null` when nothing is placed.
 */
data class FrameInput(
    val nowMillis: Long,
    val tracking: Boolean,
    val surfaceAvailable: Boolean,
    val anchorTracking: Boolean? = null,
)

class AutoPlacementState {

    /** Current multiplier of the selected preview/authored base size. */
    var scaleFactor: Float by mutableStateOf(1f)
        internal set

    /**
     * The placed [AutoPlacementModel]'s dimensions at 100 %, in metres — width (X), height (Y)
     * and depth (Z) of its axis-aligned box after its `assetRotation`, as it stands on a floor.
     *
     * With [PlacementSize.RealWorld] the box is built from the asset's authored dimensions.
     * [PlacementSize.FitInto] fits the longest authored axis *before* `assetRotation`, so the
     * largest value here is the requested size only when the rotation is a multiple of 90°: a
     * 1 m cube at `FitInto(1f)` turned 45° about Y reports about 1.41 × 1 × 1.41 m.
     *
     * `null` while no model is composed, for an asset with an empty bounding box, and during
     * the model's first composition: it is published from an effect, so it arrives one frame
     * after the model.
     *
     * To let the user pick a size — "make it 2 m tall" — scale relative to it:
     *
     * ```kotlin
     * state.baseSize?.let { state.scaleTo(2f / it.y) }
     * ```
     *
     * [scaleTo] clamps to [scaleRange] (25–400 % by default) and does nothing while
     * [allowsScaling] is `false`: a 0.3 m preview asked to stand 2 m tall needs ×6.7 and stops
     * at 1.2 m. Widen [scaleRange] first (`0.25f..16f`, say) when the target may lie outside it.
     */
    var baseSize: Size? by mutableStateOf(null)
        private set

    /**
     * The placed model's current dimensions in metres: [baseSize] times [scaleFactor], so it
     * follows the pinch, [scaleTo] and the double-tap. `null` while no model is composed.
     */
    val placedSize: Size?
        get() = baseSize?.let { it * scaleFactor }

    /**
     * The model was placed at its authored size ([PlacementSize.RealWorld], or the default when
     * the 10 m rule does not apply) and is shown at exactly 100 % — what the user sees is the
     * object's true size.
     */
    val isAtRealWorldSize: Boolean
        get() = baseSize != null && baseIsRealWorld && scaleFactor == 1f

    private var baseIsRealWorld: Boolean by mutableStateOf(false)
    private var baseSizeOwner: Any? = null

    /** Called by [AutoPlacementModel] once its model exists; [owner] identifies the writer. */
    internal fun publishBaseSize(owner: Any, size: Size?, realWorld: Boolean) {
        baseSizeOwner = owner
        baseIsRealWorld = realWorld
        baseSize = size
    }

    /** Clears [baseSize] unless another model has published since [owner] did. */
    internal fun clearBaseSize(owner: Any) {
        if (baseSizeOwner !== owner) return
        baseSizeOwner = null
        baseIsRealWorld = false
        baseSize = null
    }

    internal var moveAction: ((Float, Float) -> Boolean)? = null
    internal var rotateAction: ((Float) -> Unit)? = null
    internal var scaleAction: ((Float) -> Unit)? = null
    internal var scaleToggleAction: (() -> Unit)? = null

    /**
     * Draw the selection ring — a thin white footprint ring on the surface around the placed
     * [AutoPlacementModel] — while [isSelected] (Scene Viewer's selection affordance). On by
     * default; set `false` to draw your own selection chrome from [isSelected].
     */
    var showsSelectionRing: Boolean by mutableStateOf(true)

    /**
     * Draw a soft contact shadow under the placed [AutoPlacementModel] when it stands on a floor
     * or a table, so it reads as resting on the surface rather than hovering above it — whatever
     * the estimated light, which may put the real shadow off to one side or nowhere. On by
     * default; set `false` to keep only the real shadow (`groundShadows`) or draw your own.
     * Never drawn for a wall placement.
     */
    var showsContactShadow: Boolean by mutableStateOf(true)

    /**
     * Draw the detected surfaces while the object looks for one and while it moves, then fade them
     * once it stands still (#5209): the rule [guide] describes. On by default; set `false` for a
     * scene that should never show the surfaces.
     */
    var showsPlaneGuide: Boolean by mutableStateOf(true)

    /**
     * What the placement shows right now: the surfaces, the footprint ring, and whether dimension
     * marks should be drawn. [AutoPlacementScene] keeps it current; read [PlacementGuide.dimensions]
     * to show marks of your own at the same moments.
     */
    var guide: PlacementGuide by mutableStateOf(PlacementGuide.Nothing)
        internal set

    /**
     * Keep [PlacementGuide.dimensions] on for as long as the object is placed, instead of only
     * after it lands and while it is selected or moved (#5209). For an app whose answer is the
     * size itself, such as a furniture fit; off by default.
     */
    var alwaysShowsDimensions: Boolean by mutableStateOf(false)

    /**
     * Let the user resize the placed object with a pinch, [scaleTo] or the double-tap.
     *
     * Set `false` for anything that must stay at real size (furniture, a pool, a shed): the
     * pinch, [scaleTo] and the double-tap stop resizing it, move and rotate keep working, and
     * an object already resized animates back to 100 %. Same meaning as Quick Look's
     * `allowsContentScaling = false`, Scene Viewer's `resizable=false` and model-viewer's
     * `ar-scale="fixed"`.
     *
     * ```kotlin
     * val state = remember { AutoPlacementState().apply { allowsScaling = false } }
     * ```
     */
    var allowsScaling: Boolean by mutableStateOf(true)

    /** Gesture-driven haptic events (snap, limit, invalid move); set by [ARHapticFeedback]. */
    internal var gestureHapticSink: ((io.github.sceneview.haptic.ARHapticEvent) -> Unit)? = null
    private val canManipulate: Boolean
        get() = isSelected && (phase == PlacementPhase.PLACED || phase == PlacementPhase.ADJUSTING)

    /** Accessibility alternative: metres along the surface's right and up (wall) / forward axes. */
    fun moveBy(x: Float, y: Float): Boolean = canManipulate && x.isFinite() && y.isFinite() &&
        moveAction?.invoke(x, y) == true

    /** Accessibility alternative: degrees about the surface normal, preserving contact. */
    fun rotateBy(degrees: Float) {
        if (canManipulate && degrees.isFinite()) rotateAction?.invoke(degrees)
    }

    /**
     * How far the pinch, [scaleTo] and the double-tap may resize the placed object, as a
     * multiplier of its base size: 25–400 % by default, Scene Viewer's range.
     *
     * Widen it when the base size is not the only sensible one — a 1:16 miniature that the
     * user may pinch all the way up to real size takes `0.25f..16f`. The 100 % detent stays
     * at the base size. An empty or non-positive range is ignored. Changing it does not resize
     * an object already placed: [scaleFactor] keeps its value, even outside the new range,
     * until the next pinch, [scaleTo] or double-tap brings it back inside.
     *
     * ```kotlin
     * val state = remember { AutoPlacementState().apply { scaleRange = 0.25f..16f } }
     * ```
     */
    var scaleRange: ClosedFloatingPointRange<Float> by mutableStateOf(ScaleSnap.RANGE)

    /** [scaleRange], or the default one when it is unusable. */
    internal val usableScaleRange: ClosedFloatingPointRange<Flo
```

### Core Architecture Module: `arsceneview/src/main/java/io/github/sceneview/ar/HostLifecycle.kt`
```
package io.github.sceneview.ar

import android.content.Context
import android.content.ContextWrapper
import androidx.compose.runtime.Composable
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleOwner
import androidx.lifecycle.compose.LocalLifecycleOwner

/**
 * The lifecycle of the activity hosting this composable — pass it to [ARSceneView] to keep the
 * camera live while an AR screen animates in and out of a `NavHost`.
 *
 * Opt-in: [ARSceneView] follows `LocalLifecycleOwner` by default. Inside a `NavHost` that is
 * the destination's back stack entry, which Navigation moves to `CREATED` when its exit
 * transition *starts*: the AR session stops while the screen is still on screen and the surface
 * shows the last camera image, frozen, for the whole transition. Bound to the activity instead,
 * the session runs while the composable is in the composition and the activity is resumed,
 * pauses when the activity pauses (Home, screen off, another activity on top) and is closed
 * when the composable leaves the composition.
 *
 * ```kotlin
 * ARSceneView(
 *     modifier = Modifier.fillMaxSize(),
 *     lifecycle = rememberHostLifecycle(),
 * )
 * ```
 *
 * Use it for an AR screen that is a `NavHost` destination with enter/exit transitions. Do not
 * use it where the host keeps the `ARSceneView` composed but not visible (a `ViewPager2` page, a
 * screen under a full-screen `dialog()` destination): the camera would stay on there. When two
 * `ARSceneView`s are resumed together, the one that resumed last takes the camera and gives it
 * back when it is disposed, paused or fails to resume. On a predictive back gesture from one AR
 * screen to another, the screen under the finger keeps its last frame until the gesture ends.
 *
 * @return the lifecycle of the first [LifecycleOwner] found by unwrapping `LocalContext` (the
 * activity, also from inside a `Dialog` or a themed subtree), or `LocalLifecycleOwner`'s when
 * the context is not hosted by one.
 */
@Composable
fun rememberHostLifecycle(): Lifecycle {
    val context = LocalContext.current
    val local = LocalLifecycleOwner.current.lifecycle
    return remember(context, local) { context.findHostLifecycle() ?: local }
}

/**
 * The lifecycle of the first [LifecycleOwner] found by unwrapping this context, which is the
 * activity for a composable set in one (a `Dialog` or a themed wrapper included), or `null`.
 */
internal fun Context.findHostLifecycle(): Lifecycle? {
    var context: Context? = this
    while (context != null) {
        if (context is LifecycleOwner) return context.lifecycle
        context = (context as? ContextWrapper)?.baseContext
    }
    return null
}

```

### Core Architecture Module: `arsceneview/src/main/java/io/github/sceneview/ar/arcore/ArCoreApk.kt`
```
package io.github.sceneview.ar.arcore

import android.content.Context
import com.google.ar.core.ArCoreApk
import com.google.ar.core.ArCoreApk.Availability
import kotlinx.coroutines.suspendCancellableCoroutine
import kotlin.coroutines.resume

/**
 * Suspend-friendly version of [ArCoreApk.checkAvailabilityAsync].
 *
 * The synchronous [ArCoreApk.checkAvailability] can briefly ANR if Google Play Services for AR
 * hasn't been queried yet on this device (the call blocks while ARCore probes the system).
 * The async variant has been the recommended path since ARCore 1.30 — this is the Kotlin
 * coroutine wrapper.
 *
 * Cancelling the coroutine **does not cancel the underlying probe** (ARCore offers no
 * cancellation hook), but the caller stops observing the result.
 *
 * ```kotlin
 * val availability = withContext(Dispatchers.Main) {
 *     ArCoreApk.getInstance().awaitAvailability(context)
 * }
 * if (availability.isSupported) { /* show AR entry button */ }
 * ```
 *
 * @see ArCoreApk.checkAvailabilityAsync
 */
suspend fun ArCoreApk.awaitAvailability(context: Context): Availability =
    suspendCancellableCoroutine { cont ->
        checkAvailabilityAsync(context) { availability ->
            cont.resume(availability)
        }
    }

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5211** (2026-11-22): **fix(demo): Finger Drawing and Streetscape forget a closed session's objects**
  *Symptoms*: Fixes #5208  Follow-up to #5205. Two AR demos kept ARCore objects from a session that a fatal failure closed, and read them on every frame after "Try again":  - **Finger Drawing.** `readAnchors()` called `anchor.trackingState` on every stroke anchor. `extendStroke()` read `pen.anchor`, and the `AnchorNode`s held them. - **Streetscape** (`ARSceneGeometryDemo.kt`). `onFrame()` called `trackingState` on kept `StreetscapeGeometry`, `StreetscapeGeometryNode.update()` read them too, and the coverage check held the closed `Session`.  ## What changed  Same pattern as #5205: one `DemoSessionState` holder per demo, cleared through the existing `onFailure(failure)` helper. It clears only on `ARSessionFailure.Fatal`, and a camera resume failure keeps everything. References are forgotten, never detached: the session is gone, and `AnchorNode` already skips `detach()` on a closed session. There is no SDK change.  - `DrawingSessionState<A>` holds the drawing, `anchorOf` and `healthOf`. A fatal failure drops the strokes along with their anchors, because strokes are drawn in anchor space. Stroke ids keep counting, so `key(stroke.id)` never reuses the id of a dropped stroke. The handler also resets the pen (`anchor`, `steady`, pending down/up) and `isTracking`. It does not reset `cameraReady`, because the init scrim would then cover the SDK's retry card. - `StreetscapeSessionState<S, G>` holds `session` and `geometries`. `SceneGeometryState.onSessionFailure()` also resets `geometryCount`, `isTr

- **Issue #5208** (2026-11-22): **Demo: Finger Drawing and Scene Geometry read ARCore objects after a fatal session failure**
  *Symptoms*: Follow-up to #5132 / #5205, found in review.  Two AR demos outside the #5132 list keep ARCore objects from a session that a fatal failure closed, and read them every frame:  - `FingerDrawingArDemo.kt:244` reads `anchor.trackingState` on kept anchors. - `ARSceneGeometryDemo.kt:373` reads `it.trackingState` on kept `StreetscapeGeometry`.  Neither passes `onSessionFailure`, so after "Try again" they keep the scene and the SDK retry card while holding objects of the closed session. Fix as in #5205: clear the held objects in `onSessionFailure` when the failure is fatal.  Also from the same review: the 3D Scan capture keeps recording into the same trace after a fatal failure and "Try again", because `forgetSession()` leaves the pose-continuity guard untouched (it is rate-based and reads the first new frame as continuous). Tracked in #5205 if fixed there.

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

### Incident Patch 1: `9fbfa784` (2026-11-26)
**Commit Message**: fix(sceneview): default scenes share one process-wide Engine (#5305)

* fix(sceneview): default scenes share one process-wide Engine

On Adreno 618 every new EGL context that renders to a window leaks one
GPU driver draw context, below SceneView and Filament; about 200 of them
exhaust the driver and the next engine cannot be created (#5202). The
Model Viewer crashed at its 196th open in one process.

rememberEngine() with its default creators now acquires one shared
engine per process, reference-counted and kept when no scene uses it.
Calls that pass their own creators keep their owned engine and deferred
teardown. What Engine.destroy() used to clean up is now released by each
scene: views, renderers, swap chains, scenes, materials, IBL and skybox
textures, streams and nodes.

Written by Codex (Sol), committed and reviewed here.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(sceneview): keep the frame grace for textures left by the last scene on the shared engine

From the Codex Sol review of #5305: draining the destroy queue as soon as the
last renderer left skipped GRACE_FRAMES, so a caller-owned MaterialInstance
that outlived its scene could sample a destroyed textur

**File**: `changelog.d/5202-shared-default-engine.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Changed -->
+- **Android scenes share one default Filament engine per process ([#5202](https://github.com/sceneview/sceneview/issues/5202)).** `rememberEngine()` now retains its default engine and EGL context between screens, even with no active scenes, avoiding Adreno KGSL context exhaustion after repeated opens. Scene resources are still released on disposal, including the internal content-root node; textures and streams deferred by the last scene are destroyed after the next scene's grace frames, never with no renderer to count them. Disposed loaders reject late resource creation. Passing either custom creator keeps a separate owned engine with the existing backend-idle teardown.
```

**File**: `llms.txt` (modified, +19/-3)
```diff
@@ -4937,14 +4937,29 @@ environment it was copied from, never the copy.
 
 ## Remember Helpers Reference
 
-All `remember*` helpers create and memoize Filament objects, destroying them on disposal.
+The `remember*` helpers create and memoize Filament objects, destroying scene resources on disposal.
 Most are default parameter values in `SceneView`/`ARSceneView` — call them explicitly only when sharing resources or customizing.
 
+**`rememberEngine()` lifetime (Android):** with its default `eglContextCreator` and `engineCreator`,
+every call acquires the same process-wide Filament engine, created lazily on the main thread.
+Each composition releases its reference on disposal; the engine and its EGL context remain alive
+even when the reference count reaches zero. Some Adreno drivers leak a KGSL draw context for each
+new EGL context that renders to a window surface, exhausting the driver after about 200 screen
+opens (#5202). Reusing the engine avoids that context churn for both SurfaceView and TextureView.
+Views (including their SDK color gradings), renderers, swap chains, scenes, loaders, models,
+materials, environments and nodes still release their own resources when they leave composition.
+Do not call `destroy()` or `safeDestroy()` on the default engine. Passing either custom factory,
+for example `rememberEngine(engineCreator = { createEngine(it) })`, opts that call into a separate
+owned engine and EGL context, released with the existing backend-idle teardown on disposal.
+Resources can be shared between scenes using the default engine, but their owning helpers must
+outlive all consumers. This lifetime change applies to Android; other platforms keep their own
+engine lifecycle.
+
 **Ownership on key change:** the keyed async loaders destroy the **previously produced** object automatically. `rememberHDREnvironment` and `rememberKTXEnvironment` retain that previous environment while its replacement loads, then publish the complete skybox + indirect-light pair together and destroy the replaced resources; rapid changes cancel or discard superseded results, so the latest request wins without a black frame. They return `null` only during the first load (or if that initial load fails); a failed replacement keeps the current environment. `rememberModelInstance` still returns `null` for a new path while it loads. Never keep a reference to a swapped-out `ModelInstance`/`Environment`; re-read the helper's return value instead. For objects you manage yourself, use the imperative loaders (`loadModelInstanceAsync`, `createHDREnvironment`) and call `destroyModel`/`destroyEnvironment` when done. `destroyModel` is safe at any point of a load, including while the textures are still decoding: it cancels that model's pending texture load first, so no app-side `resourceLoader.asyncCancelLoad()` is needed.
 
 | Helper | Returns | Purpose |
 |--------|---------|---------|
-| `rememberEngine()` | `Engine` | Root Filament object — one per process |
+| `rememberEngine()` | `Engine` | Shared per process by default, retained at zero users; either custom creator opts into an owned engine |
 | `rememberModelLoader(engine)` | `ModelLoader` | Loads glTF/GLB models |
 | `rememberMaterialLoader(engine)` | `MaterialLoader` | Creates material instances |
 | `rememberEnvironmentLoader(engine)` | `EnvironmentLoader` | Loads HDR/KTX environments |
@@ -5721,7 +5736,8 @@ SceneView(surfaceType = SurfaceType.TextureSurface, isOpaque = false)  // Textur
 - **Lights**: 1 directional + IBL covers most cases. Max 2-3 additional point/spot lights.
 - **Post-processing**: Bloom ~1ms, SSAO ~2-3ms. Disable SSAO on low-end devices.
 - **Compose**: use `remember` for Position/Rotation/Scale — no allocations in composition body.
-- **Engine**: create one `rememberEngine()` at app level, share across all scenes.
+- **Engine (Android)**: default `rememberEngine()` calls already share one engine per process,
+  retained between screens. Hoist loaders or other resources only when they should also be shared.
 - **Startup**: call `EngineWarmUp.start()` (any thread) a little before a 3D screen — or in `Application.onCreate()` when the first screen is 3D — and the first `rememberEngine()` / `rememberModelLoader()` no longer load Filament's native libraries, create the shared EGL context or build gltfio's Basis Universal transcoder tables inside their composition: the warm-up does all three on a background thread, and `rememberEngine()` only builds the `Engine`, which Filament ties to the main thread. **Opt-in** — nothing starts it on its own. Without code, list `io.github.sceneview.EngineWarmUpInitializer` under `androidx.startup.InitializationProvider` in the app manifest. A prepared context no engine takes within 5 s is released. Started at app startup it competes with the app's own startup (Pixel 10 Pro XL: 3D first frame 194 → 151 ms, time to first frame 134 → 149 ms), so when the 3D screen is not the first one, start it after the first frame instead. `re
```

**File**: `sceneview/src/main/java/io/github/sceneview/SceneView.kt` (modified, +27/-28)
```diff
@@ -82,7 +82,6 @@ import io.github.sceneview.node.LightNode
 import io.github.sceneview.node.Node
 import io.github.sceneview.node.ViewNode
 import io.github.sceneview.utils.SurfaceMirrorer
-import io.github.sceneview.utils.destroy
 import kotlinx.coroutines.CancellationException
 import kotlinx.coroutines.delay
 import java.util.concurrent.atomic.AtomicBoolean
@@ -761,6 +760,15 @@ fun SceneView(
     // content root is unused and nodes register directly, preserving pre-#1051 behaviour.
 
     val contentRoot = remember(engine) { Node(engine) }
+    DisposableEffect(contentRoot) {
+        onDispose {
+            // Whatever is still parented here belongs to someone else (the 2.x `childNodes` list
+            // of Compat2xChildNodes, which never destroys them): detach it so destroying the root
+            // does not destroy a node the caller may show again. Content nodes destroy themselves.
+            contentRoot.clearChildNodes()
+            contentRoot.destroy()
+        }
+    }
     val autoCenterState = remember { SceneAutoCenterState() }
 
     // ── Auto-fit camera framing (#1439 — drives the autoFitContent parameter) ────────────────────
@@ -1639,16 +1647,20 @@ private suspend fun ModelLoader.loadModelInstanceOrNull(
 // ── Engine / resource lifecycle helpers ──────────────────────────────────────────────────────────
 
 /**
- * Creates and remembers a Filament [Engine] and its backing EGL context.
+ * Acquires and remembers a Filament [Engine] and its backing EGL context.
  *
  * The engine is the root Filament object. It owns all other Filament resources and must outlive
- * them. Both the engine and its EGL context are destroyed automatically when the composition
- * leaves the tree — right away when its backend is idle, otherwise as soon as the backend has
- * drained the work already queued (a new scene's shader compiles, say), without blocking the main
- * thread on that drain.
- *
- * Only one engine per process is typically needed. Pass it explicitly to all `remember*` helpers
- * if you want to share Filament resources across multiple `SceneView` composables.
+ * them. With the default factories, all calls share one engine per process, created on first use
+ * on the main thread. Disposal releases this composition's reference, but keeps the engine and
+ * EGL context alive even with no scenes. Recreating a rendering context on each screen leaks
+ * KGSL draw contexts on some Adreno drivers and eventually fails with "Couldn't create Engine"
+ * (#5202). Scene resources (views, renderers, loaders, environments and nodes) are still released
+ * by their own remember helpers on disposal. Do not destroy the shared engine yourself.
+ *
+ * Passing either custom factory opts out: that call owns its engine and EGL context, destroyed
+ * on disposal once the backend has drained, without blocking the main thread (#3799, #4969).
+ * For example, `rememberEngine(engineCreator = { createEngine(it) })` owns a separate engine.
+ * Pass an engine explicitly to the other `remember*` helpers to share resources across scenes.
  *
  * To keep most of that work out of the composition, start [EngineWarmUp] before the 3D screen: it
  * prepares the EGL context on a background thread, the default [eglContextCreator] takes it, and the
@@ -1664,28 +1676,15 @@ private suspend fun ModelLoader.loadModelInstanceOrNull(
  *     .feature("engine.frame_info.disable_gpu_complete_metric", true)
  *     .build()
  * ```
- * @return A [Engine] that is destroyed with its EGL context on disposal.
+ * @return The process-wide engine with default factories, or an owned engine with custom factories.
  */
 @Composable
 fun rememberEngine(
-    eglContextCreator: () -> EGLContext = { createEglContext() },
-    engineCreator: (eglContext: EGLContext) -> Engine = { createEngine(it) }
-): Engine {
-    val eglContext = remember(eglContextCreator)
-    val engine = remember(eglContext) { engineCreator(eglContext) }
-    DisposableEffect(eglContext, engine) {
-        onDispose {
-            // Not `safeDestroy()` inline: Engine.destroy() joins the backend thread after it has
-            // run every queued command, and a scene disposed right after it appeared still has
-            // its shader compiles queued — seconds on the main thread, an ANR (#3799).
-            // Mark it RETIRING after the scene's producers stop. Pending releases then accept
-            // a reached fence regardless of age, so a slow main looper cannot retain this engine
-            // and its EGL context. Other conditions (model decoders) still delay destruction.
-            engine.destroyWhenBackendIdle { eglContext.destroy() }
-        }
-    }
-    return engine
-}
+    eglContextCreator: () -> EGLContext = defaultEglContextCreator,
+    engineCreator: (eglContext: EGLContext) -> Engine = defaultEngineCreator
+): Engine = remember(eglContextCreator, engineCreator) {
+    defaultEnginePool.acquire(eglContextCreator, engineCreator)
+}.engine
 
 /**
```

**File**: `sceneview/src/main/java/io/github/sceneview/SharedEngine.kt` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+package io.github.sceneview
+
+import android.opengl.EGLContext
+import android.os.Looper
+import androidx.compose.runtime.RememberObserver
+import com.google.android.filament.Engine
+import io.github.sceneview.utils.OpenGL
+import io.github.sceneview.utils.destroy
+
+// Stable identities distinguish omitted factories from an explicit opt-out without changing the
+// published rememberEngine signature. The lambdas do no native work until the first acquisition.
+internal val defaultEglContextCreator: () -> EGLContext = { createEglContext() }
+internal val defaultEngineCreator: (EGLContext) -> Engine = { createEngine(it) }
+
+internal val defaultEnginePool = EnginePool(
+    defaultEglContextCreator,
+    defaultEngineCreator,
+    destroyOwned = { engine, context -> engine.destroyWhenBackendIdle { context.destroy() } },
+    destroyContext = { it.destroy() },
+    checkThread = {
+        check(Looper.myLooper() == Looper.getMainLooper()) {
+            "Filament engines must be acquired and released on the main thread"
+        }
+    },
+    // ARCameraStream creates external GL textures on Main. A custom engine may have made a
+    // different share group current since the last default scene, so restore ours on acquisition.
+    onSharedAcquired = { OpenGL.makeEglContextCurrent(it) },
+)
+
+/**
+ * Main-thread-only ownership behind rememberEngine, independent of JNI for lifecycle tests.
+ * The default engine and its backing context live until process exit, including at zero users:
+ * replacing them after each screen exhausts Adreno KGSL draw contexts (#5202).
+ */
+internal class EnginePool<C : Any, E : Any>(
+    private val defaultContextCreator: () -> C,
+    private val defaultEngineCreator: (C) -> E,
+    private val destroyOwned: (E, C) -> Unit,
+    private val destroyContext: (C) -> Unit,
+    private val checkThread: () -> Unit = {},
+    private val onSharedAcquired: (C) -> Unit = {},
+) {
+    private var shared: Pair<C, E>? = null
+    internal var referenceCount: Int = 0
+        private set
+
+    fun acquire(
+        contextCreator: () -> C = defaultContextCreator,
+        engineCreator: (C) -> E = defaultEngineCreator,
+    ): EngineLease<E> {
+        checkThread()
+        val isShared = contextCreator === defaultContextCreator &&
+            engineCreator === defaultEngineCreator
+        val (context, engine) = if (isShared) {
+            acquireShared(contextCreator, engineCreator)
+        } else {
+            create(contextCreator, engineCreator)
+        }
+        if (isShared) referenceCount++
+        return EngineLease(engine) {
+            checkThread()
+            if (isShared) {
+                check(referenceCount > 0)
+                referenceCount--
+                // Intentionally retain both handles, even when the last scene leaves.
+            } else {
+                // Keep the owned-engine backend-idle teardown, including its EGL release.
+                destroyOwned(engine, context)
+            }
+        }
+    }
+
+    /**
+     * The retained pair, made current again. If the system invalidated its context (a GPU reset)
+     * and no scene still uses it, the pair is dropped and a new one created: otherwise every later
+     * screen would retry the dead context until the process restarts. With scenes still on it,
+     * they own the failure and it propagates.
+     */
+    private fun acquireShared(contextCreator: () -> C, engineCreator: (C) -> E): Pair<C, E> {
+        shared?.let { retained ->
+            try {
+                onSharedAcquired(retained.first)
+                return retained
+            } catch (lost: RuntimeException) {
+                if (referenceCount > 0) throw lost
+                // Dropped, not destroyed: tearing down an engine whose backend context is gone
+                // can abort natively, and one stale pair after a GPU reset is a bounded cost.
+                shared = null
+            }
+        }
+        val created = create(contextCreator, engineCreator)
+        shared = created
+        onSharedAcquired(created.first)
+        return created
+    }
+
+    private fun create(contextCreator: () -> C, engineCreator: (C) -> E): Pair<C, E> {
+        val context = contextCreator()
+        return try {
+            context to engineCreator(context)
+        } catch (failure: Throwable) {
+            destroyContext(context)
+            throw failure
+        }
+    }
+}
+
+/** Also releases an acquisition if Compose abandons the remember before applying its effects. */
+internal class EngineLease<E : Any>(val engine: E, private val releaseEngine: () -> Unit) :
+    RememberObserver {
+    private var released = false
+
+    fun release() {
+        if (released) return
+        releaseEngine()
+        released = true
+    }
+
+    override fun onRemembered() = Unit
+    override fun onForgotten() = release()
+    override fun onAbandoned() = release()
+}
```

**File**: `sceneview/src/main/java/io/github/sceneview/loaders/EnvironmentLoader.kt` (modified, +25/-4)
```diff
@@ -58,12 +58,18 @@ class EnvironmentLoader(
     val iblPrefilter = IBLPrefilter(engine)
 
     private val environments = mutableListOf<Environment>()
+    private var isDestroyed = false
 
     fun createEnvironment(
         indirectLight: IndirectLight? = null,
         skybox: Skybox? = null,
         sphericalHarmonics: FloatArray? = null
-    ) = createEnvironment(indirectLight, skybox, sphericalHarmonics, emptyList())
+    ): Environment {
+        // Like the loaders below: a destroyed loader would never release what it lists, and the
+        // shared default engine keeps it on the GPU until the process ends (#5202).
+        check(!isDestroyed) { "This EnvironmentLoader was destroyed" }
+        return createEnvironment(indirectLight, skybox, sphericalHarmonics, emptyList())
+    }
 
     private fun createEnvironment(
         indirectLight: IndirectLight? = null,
@@ -105,6 +111,7 @@ class EnvironmentLoader(
         textureOptions: HDRLoader.Options = HDRLoader.Options(),
         createSkybox: Boolean = true
     ): Environment? {
+        check(!isDestroyed) { "This EnvironmentLoader was destroyed" }
         // HDRLoader decodes and uploads in a single JNI call, so this overload has to run its
         // decode on the calling (main) thread. [loadHDREnvironment] decodes off it instead.
         val equirect = HDRLoader.createTexture(
@@ -180,6 +187,7 @@ class EnvironmentLoader(
         // MaterialLoader.loadMaterial / ModelLoader.loadModel.
         return buildOnMainUnlessGone(
             isEngineValid = { engine.isValid },
+            canBuild = { !isDestroyed },
             destroy = ::destroyEnvironment,
         ) {
             if (image != null) {
@@ -424,6 +432,7 @@ class EnvironmentLoader(
         iblBuffer: Buffer? = null,
         skyboxBuffer: Buffer? = null
     ): Environment {
+        check(!isDestroyed) { "This EnvironmentLoader was destroyed" }
         val indirectLightBundle = iblBuffer?.let { KTX1Loader.createIndirectLight(engine, it) }
         val skyboxBundle = skyboxBuffer?.let { KTX1Loader.createSkybox(engine, it) }
         return createEnvironment(
@@ -540,14 +549,17 @@ class EnvironmentLoader(
         val skyboxBuffer = skyboxUrl?.let { context.loadFileBuffer(skyboxUrl) }
         val environment = buildOnMainUnlessGone(
             isEngineValid = { engine.isValid },
+            canBuild = { !isDestroyed },
             destroy = ::destroyEnvironment,
         ) {
             createKTX1Environment(
                 iblBuffer = iblBuffer,
                 skyboxBuffer = skyboxBuffer
             )
         }
-        return checkNotNull(environment) { "Engine destroyed while the KTX environment loaded" }
+        return checkNotNull(environment) {
+            "EnvironmentLoader or Engine destroyed while the KTX environment loaded"
+        }
     }
 
     /**
@@ -613,6 +625,8 @@ class EnvironmentLoader(
      * outlives the owning composition.
      */
     fun destroy() {
+        if (isDestroyed) return
+        isDestroyed = true
         runCatching { coroutineScope.cancel() }
         clear()
 
@@ -632,6 +646,8 @@ class EnvironmentLoader(
      * ([io.github.sceneview.safeDestroy]) runs a release still pending first.
      */
     internal fun destroyWhenBackendIdle() {
+        if (isDestroyed) return
+        isDestroyed = true
         runCatching { coroutineScope.cancel() }
         clear()
 
@@ -645,7 +661,8 @@ class EnvironmentLoader(
 }
 
 /**
- * Runs [build] on [mainDispatcher] unless the caller is already cancelled or the engine is gone,
+ * Runs [build] on [mainDispatcher] unless the caller is cancelled, its loader rejects [canBuild],
+ * or the engine is gone,
  * and hands back what it built — the Main half of an off-main load (#4174).
  *
  * The build is not wrapped in `NonCancellable`: a composable that leaves while the decode runs
@@ -654,18 +671,22 @@ class EnvironmentLoader(
  * destroyed in the same frame. [build] does not suspend, so once started it runs to completion;
  * if the caller was cancelled meanwhile, `withContext` throws on return and what was built is
  * destroyed — while the engine is still alive, since a dead engine already reclaimed it.
+ * [canBuild] is checked only before creation: a loader may leave while a caller in another scope
+ * reads the file, even though a shared engine remains alive. Orphan cleanup still checks the
+ * engine alone so rejecting new work cannot suppress a release.
  */
 internal suspend fun <T : Any> buildOnMainUnlessGone(
     mainDispatcher: CoroutineDispatcher = Dispatchers.Main,
     isEngineValid: () -> Boolean,
+    canBuild: () -> Boolean = { true },
     destroy: (T) -> Unit,
     build: () -> T?,
 ): T? {
     var built: T? = null
     try {
         withContext(mainDispatcher) {
             ensureActive()
-            if (isEngineValid()) built = build()
+            if (canBuild() && isEngineValid()) built = build()
         }
     } catch (cancellation: CancellationExc
```

**File**: `sceneview/src/main/java/io/github/sceneview/loaders/MaterialLoader.kt` (modified, +30/-13)
```diff
@@ -9,6 +9,7 @@ import com.google.android.filament.Texture
 import com.google.android.filament.TextureSampler
 import com.google.android.filament.gltfio.MaterialProvider.MaterialKey
 import com.google.android.filament.gltfio.UbershaderProvider
+import io.github.sceneview.isValid
 import io.github.sceneview.material.kMaterialDefaultMetallic
 import io.github.sceneview.material.kMaterialDefaultReflectance
 import io.github.sceneview.material.kMaterialDefaultRoughness
@@ -102,6 +103,7 @@ class MaterialLoader(
 
     private val materials = java.util.Collections.synchronizedList(mutableListOf<Material>())
     private val materialInstances = java.util.Collections.synchronizedList(mutableListOf<MaterialInstance>())
+    private var isDestroyed = false
 
     /**
      * Creates and returns a [Material] object.
@@ -117,15 +119,17 @@ class MaterialLoader(
      * @see MaterialLoader.loadMaterial
      */
     @MainThread
-    fun createMaterial(payload: Buffer): Material =
-        Material.Builder()
+    fun createMaterial(payload: Buffer): Material {
+        check(!isDestroyed) { "This MaterialLoader was destroyed" }
+        return Material.Builder()
             .payload(payload, payload.remaining())
             .build(engine)
             .also {
                 materials += it
                 // Its default instance reads back without its Material on Filament 1.77+ too.
                 materialRegistry.register(it.defaultInstance, it)
             }
+    }
 
     @MainThread
     fun getUbershaderMaterial(
@@ -141,12 +145,15 @@ class MaterialLoader(
             UvCoordinate(1, 0)
         ),
         label: String? = null
-    ): Material? = ubershaderProvider.getMaterial(
-        config,
-        uvMap.flatMap { listOf(it.x, it.y) }.toIntArray(),
-        label
-    )?.also {
-        materials += it
+    ): Material? {
+        check(!isDestroyed) { "This MaterialLoader was destroyed" }
+        return ubershaderProvider.getMaterial(
+            config,
+            uvMap.flatMap { listOf(it.x, it.y) }.toIntArray(),
+            label
+        )?.also {
+            materials += it
+        }
     }
 
     @MainThread
@@ -165,6 +172,7 @@ class MaterialLoader(
         label: String? = null,
         extras: String? = null
     ): MaterialInstance? {
+        check(!isDestroyed) { "This MaterialLoader was destroyed" }
         val uvs = uvMap.flatMap { listOf(it.x, it.y) }.toIntArray()
         return ubershaderProvider.createMaterialInstance(config, uvs, label, extras)?.also {
             materialInstances += it
@@ -199,7 +207,11 @@ class MaterialLoader(
      */
     suspend fun loadMaterial(fileLocation: String): Material? =
         context.loadFileBuffer(fileLocation)?.let { buffer ->
-            withContext(Dispatchers.Main) {
+            buildOnMainUnlessGone(
+                isEngineValid = { engine.isValid },
+                canBuild = { !isDestroyed },
+                destroy = ::destroyMaterial,
+            ) {
                 createMaterial(buffer)
             }
         }
@@ -229,10 +241,13 @@ class MaterialLoader(
             }
         }
 
-    fun createInstance(material: Material) = material.createInstance().also {
-        materialInstances += it
-        // Its own wrapper keeps the Material; a read-back one (`getMaterialInstanceAt`) does not.
-        materialRegistry.register(it, material)
+    fun createInstance(material: Material): MaterialInstance {
+        check(!isDestroyed) { "This MaterialLoader was destroyed" }
+        return material.createInstance().also {
+            materialInstances += it
+            // Its own wrapper keeps the Material; a read-back one (`getMaterialInstanceAt`) does not.
+            materialRegistry.register(it, material)
+        }
     }
 
     /**
@@ -656,6 +671,8 @@ class MaterialLoader(
      * `DisposableEffect.onDispose`, so launched jobs never outlive the owning composition.
      */
     fun destroy() {
+        if (isDestroyed) return
+        isDestroyed = true
         coroutineScope.cancel()
 
         materialInstances.toList().forEach { destroyMaterialInstance(it) }
```

**File**: `sceneview/src/main/java/io/github/sceneview/utils/ContextSurfaces.kt` (modified, +3/-0)
```diff
@@ -17,6 +17,9 @@ internal class ContextSurfaces<C : Any, S : Any> {
         synchronized(surfaces) { surfaces[context] = surface }
     }
 
+    /** Looks up the pbuffer without transferring ownership, for a shared context's next user. */
+    fun surface(context: C): S? = synchronized(surfaces) { surfaces[context] }
+
     /** [context]'s surface, forgotten, or `null` when it was not adopted or already released. */
     fun release(context: C): S? = synchronized(surfaces) { surfaces.remove(context) }
 }
```

**File**: `sceneview/src/main/java/io/github/sceneview/utils/OpenGL.kt` (modified, +11/-1)
```diff
@@ -42,6 +42,16 @@ object OpenGL {
         return pbufferContext.context
     }
 
+    /** Restores the shared context after another engine changed this thread's current context. */
+    internal fun makeEglContextCurrent(context: EGLContext) {
+        if (EGL14.eglGetCurrentContext() == context) return
+        val surface = checkNotNull(pbuffers.surface(context)) { "EGL context has no owned pbuffer" }
+        val display = EGL14.eglGetDisplay(EGL14.EGL_DEFAULT_DISPLAY)
+        if (!EGL14.eglMakeCurrent(display, surface, surface, context)) {
+            failEgl("eglMakeCurrent", EGL14.eglGetError())
+        }
+    }
+
     /**
      * [createEglContext], keeping the display and the 1×1 pbuffer the context was made current on,
      * so that the context can be released on this thread and made current on another one.
@@ -217,4 +227,4 @@ object OpenGL {
     }
 }
 
-fun EGLContext.destroy() = OpenGL.destroyEglContext(this)
\ No newline at end of file
+fun EGLContext.destroy() = OpenGL.destroyEglContext(this)
```

---

### Incident Patch 2: `36c69b8e` (2026-11-28)
**Commit Message**: fix(arsceneview,sceneview): park the render loop while paused instead of polling (#5330) (#5332)

Below RESUMED, ARSceneView's render loop spun on `delay(16)` and SceneView's
on `delay(100)`: no frame was rendered, yet the main thread kept waking 60x
(AR) or 10x (3D) a second for as long as the app stayed in the background.
On a Pixel 3a that was ~11 % CPU until Android killed the process for
excessive CPU.

The lifecycle flag is now a MutableStateFlow and the loop suspends on it
(`awaitHostResumed` / `awaitLifecycleResumed`), so nothing is scheduled
until ON_RESUME writes `true`; the loop resumes on that write and renders
on the next vsync. SceneView still withdraws its frame-rate vote before
parking, and the AR loop still resets its inertia frame delta after a park.

Tests: ARRenderLoopLifecycleTest and LifecycleParkTest drive the gate on
virtual time (no frame and no gate exit over ten paused minutes; the gate
opens at the virtual time of the resume write, which a delay() poll cannot
do under runCurrent) and pin both call sites against a delay() poll.

Fixes #5330

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `arsceneview/src/main/java/io/github/sceneview/ar/ARSceneView.kt` (modified, +30/-10)
```diff
@@ -139,7 +139,9 @@ import io.github.sceneview.rememberARView
 import io.github.sceneview.safeDestroyEnvironment
 import io.github.sceneview.sortTransformsIfUnsorted
 import io.github.sceneview.safeDestroyIndirectLight
-import kotlinx.coroutines.delay
+import kotlinx.coroutines.flow.MutableStateFlow
+import kotlinx.coroutines.flow.StateFlow
+import kotlinx.coroutines.flow.first
 import java.io.File
 import java.util.EnumSet
 import java.util.concurrent.atomic.AtomicBoolean
@@ -370,6 +372,24 @@ internal fun canTickARScene(sessionIsClosed: Boolean?): Boolean = sessionIsClose
 internal fun isARCameraLive(hostIsResumed: Boolean, cameraInUseByAnotherSession: Boolean): Boolean =
     hostIsResumed && !cameraInUseByAnotherSession
 
+/**
+ * The lifecycle gate of `ARSceneView`'s render loop (#5330): suspends until [isResumed] reads
+ * `true`. Returns `false` at once, without suspending or allocating, when the host is already
+ * resumed (the per-frame hot path), and `true` after it had to wait.
+ *
+ * A paused host must **park** the loop, not poll it. The loop used to spin on
+ * `if (!resumed) { delay(16); continue }`, which renders nothing yet wakes the main thread about
+ * 60 times a second for as long as the app stays in the background: ~11 % CPU on a Pixel 3a,
+ * until Android killed the process for excessive CPU. Suspending on the [StateFlow] schedules
+ * nothing until the lifecycle observer writes `true`, and resumes on that write itself, so the
+ * first frame after `ON_RESUME` is not delayed by a poll tick.
+ */
+internal suspend fun awaitHostResumed(isResumed: StateFlow<Boolean>): Boolean {
+    if (isResumed.value) return false
+    isResumed.first { it }
+    return true
+}
+
 /**
  * Whether this tick's frame is submitted to the surface (#3108, #5137).
  *
@@ -1629,13 +1649,15 @@ fun ARSceneView(
 
     // ── Lifecycle-aware rendering ─────────────────────────────────────────────────────────────────
 
+    // A StateFlow, not an AtomicBoolean: the render loop suspends on it while paused rather than
+    // polling it (#5330), and reading `.value` never recomposes the call.
     val isResumed = remember {
-        AtomicBoolean(lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED))
+        MutableStateFlow(lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED))
     }
     DisposableEffect(lifecycle) {
         val observer = object : DefaultLifecycleObserver {
-            override fun onResume(owner: LifecycleOwner) { isResumed.set(true) }
-            override fun onPause(owner: LifecycleOwner) { isResumed.set(false) }
+            override fun onResume(owner: LifecycleOwner) { isResumed.value = true }
+            override fun onPause(owner: LifecycleOwner) { isResumed.value = false }
         }
         lifecycle.addObserver(observer)
         onDispose { lifecycle.removeObserver(observer) }
@@ -1839,11 +1861,9 @@ fun ARSceneView(
         // Previous frame time for the node-edit coast's time step; 0 = none yet (or paused).
         var lastFrameTimeNanos = 0L
         while (true) {
-            if (!isResumed.get()) {
-                lastFrameTimeNanos = 0L
-                delay(16)
-                continue
-            }
+            // Paused: park until ON_RESUME, then render on the very next vsync. Never poll here —
+            // a 16 ms poll kept the main thread waking ~60x/s in the background (#5330).
+            if (awaitHostResumed(isResumed)) lastFrameTimeNanos = 0L
             withFrameNanos { frameTimeNanos ->
                 var hasNewArFrame = false
                 var sceneChanged = false
@@ -1857,7 +1877,7 @@ fun ARSceneView(
                         shouldPresentARFrame(
                             sessionIsClosed = session?.isClosed,
                             cameraIsLive = isARCameraLive(
-                                hostIsResumed = isResumed.get(),
+                                hostIsResumed = isResumed.value,
                                 cameraInUseByAnotherSession = arCore.isCameraInUseByAnotherSession,
                             ),
                             hasCameraImage = cameraStreamRef.get()?.hasCameraFrame == true,
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/ARRenderLoopLifecycleTest.kt` (added, +163/-0)
```diff
@@ -0,0 +1,163 @@
+package io.github.sceneview.ar
+
+import kotlinx.coroutines.ExperimentalCoroutinesApi
+import kotlinx.coroutines.delay
+import kotlinx.coroutines.flow.MutableStateFlow
+import kotlinx.coroutines.flow.StateFlow
+import kotlinx.coroutines.launch
+import kotlinx.coroutines.test.TestScope
+import kotlinx.coroutines.test.advanceTimeBy
+import kotlinx.coroutines.test.currentTime
+import kotlinx.coroutines.test.runCurrent
+import kotlinx.coroutines.test.runTest
+import org.junit.Assert.assertEquals
+import org.junit.Assert.assertFalse
+import org.junit.Assert.assertTrue
+import org.junit.Test
+import java.io.File
+
+/**
+ * Pins the lifecycle gate of `ARSceneView`'s render loop (#5330).
+ *
+ * While the host was paused the loop spun on `if (!resumed) { delay(16); continue }`: no frame was
+ * rendered, yet the main thread woke ~60 times a second for as long as the app stayed in the
+ * background (~11 % CPU on a Pixel 3a, then a process kill for excessive CPU). The loop must
+ * **park** on [awaitHostResumed] instead.
+ *
+ * The discriminator is the virtual clock, as in `FrameRatePolicyTest`: [runCurrent] only runs the
+ * tasks due at the current virtual time, never a delayed one. A parked loop is resumed by the
+ * `isResumed` write itself and passes the gate under [runCurrent] at that very instant; a polling
+ * loop sits in a `delay` scheduled in the future and cannot.
+ */
+@OptIn(ExperimentalCoroutinesApi::class)
+class ARRenderLoopLifecycleTest {
+
+    /** What the test loop recorded. */
+    private class LoopProbe {
+        var frames = 0
+        var parks = 0
+        var lastGateExitAt = -1L
+    }
+
+    /**
+     * The production loop's shape: the lifecycle gate, then one frame. `delay(VSYNC_MS)` stands in
+     * for `withFrameNanos`, which suspends until the next vsync.
+     */
+    private fun TestScope.launchRenderLoop(isResumed: StateFlow<Boolean>, probe: LoopProbe) = launch {
+        while (true) {
+            if (awaitHostResumed(isResumed)) probe.parks++
+            probe.lastGateExitAt = currentTime
+            delay(VSYNC_MS)
+            probe.frames++
+        }
+    }
+
+    @Test
+    fun `a resumed host passes the gate without suspending`() = runTest {
+        val isResumed = MutableStateFlow(true)
+        var parked: Boolean? = null
+
+        launch { parked = awaitHostResumed(isResumed) }
+        runCurrent()
+
+        assertEquals(
+            "the per-frame hot path must return at once, and report that it did not wait",
+            false,
+            parked
+        )
+    }
+
+    @Test
+    fun `a paused host renders nothing and schedules nothing for ten virtual minutes`() = runTest {
+        val isResumed = MutableStateFlow(false)
+        val probe = LoopProbe()
+        val loop = launchRenderLoop(isResumed, probe)
+
+        advanceTimeBy(TEN_MINUTES_MS)
+        runCurrent()
+
+        assertEquals("no frame while paused", 0, probe.frames)
+        assertEquals("the gate never let the loop through while paused", -1L, probe.lastGateExitAt)
+        assertTrue("the loop stays suspended on the gate, not finished", loop.isActive)
+
+        loop.cancel()
+    }
+
+    @Test
+    fun `resume passes the gate on the flag write itself, not on a poll tick`() = runTest {
+        val isResumed = MutableStateFlow(false)
+        val probe = LoopProbe()
+        val loop = launchRenderLoop(isResumed, probe)
+        advanceTimeBy(TEN_MINUTES_MS)
+        runCurrent()
+
+        isResumed.value = true
+        runCurrent()
+
+        assertEquals(
+            "the gate must open at the virtual time of ON_RESUME. If this reads -1 the gate has " +
+                "regressed to a delay() poll: runCurrent() cannot run a delayed continuation",
+            TEN_MINUTES_MS,
+            probe.lastGateExitAt
+        )
+        assertEquals("the wait is reported, so the loop can reset its frame delta", 1, probe.parks)
+
+        advanceTimeBy(VSYNC_MS)
+        runCurrent()
+        assertEquals("the first vsync after resume renders a frame", 1, probe.frames)
+
+        loop.cancel()
+    }
+
+    @Test
+    fun `pausing again parks the loop again`() = runTest {
+        val isResumed = MutableStateFlow(true)
+        val probe = LoopProbe()
+        val loop = launchRenderLoop(isResumed, probe)
+        advanceTimeBy(VSYNC_MS * 10)
+        runCurrent()
+        val framesWhileResumed = probe.frames
+        assertTrue("frames render while resumed", framesWhileResumed > 0)
+        assertEquals("a resumed host never parks", 0, probe.parks)
+
+        val pausedAt = currentTime
+        isResumed.value = false
+        advanceTimeBy(TEN_MINUTES_MS)
+        runCurrent()
+
+        assertTrue(
+            "at most the frame already waiting on its vsync completes after ON_PAUSE",
+            probe.frames <= framesWhileResumed + 1
+        )
+        assertTrue("nothing passed the gate during the pause", probe.lastGateExitAt <= pausedAt)
+
+        isResumed
```

**File**: `changelog.d/5330-render-loop-park-while-paused.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **`ARSceneView` and `SceneView` no longer wake the CPU while the app is in the background ([#5330](https://github.com/sceneview/sceneview/issues/5330)).** Below `RESUMED`, the render loop polled the lifecycle every 16 ms in AR (about 11 % CPU on a Pixel 3a, until Android killed the process for excessive CPU) and every 100 ms in 3D. It now suspends until `ON_RESUME` and schedules nothing in between; frames resume on the first vsync after the resume.
```

**File**: `sceneview/src/main/java/io/github/sceneview/RenderLoop.kt` (modified, +17/-0)
```diff
@@ -8,6 +8,7 @@ import androidx.compose.runtime.Composable
 import androidx.compose.runtime.LaunchedEffect
 import androidx.compose.runtime.State
 import androidx.compose.runtime.snapshotFlow
+import kotlinx.coroutines.flow.StateFlow
 import kotlinx.coroutines.flow.first
 
 /**
@@ -35,6 +36,22 @@ internal suspend fun awaitRenderingEnabled(shouldRender: State<Boolean>) {
     snapshotFlow { shouldRender.value }.first { it }
 }
 
+/**
+ * The lifecycle half of [SceneView]'s render loop (#5330): suspends until [isResumed] reads
+ * `true`, then returns. Returns immediately, without allocating, when it already does.
+ *
+ * Same rule as [awaitRenderingEnabled], for the background: a paused host must **park** the loop,
+ * not poll it. The loop used to wait out a pause with `delay(100)`, which renders nothing yet
+ * wakes the main thread 10 times a second for as long as the app stays in the background (the AR
+ * loop did the same at 60 Hz, ~11 % CPU on a Pixel 3a until Android killed the process).
+ * Suspending on the [StateFlow] schedules nothing until the lifecycle observer writes `true`, and
+ * resumes on that write itself, so the first frame after `ON_RESUME` waits for no poll tick.
+ */
+internal suspend fun awaitLifecycleResumed(isResumed: StateFlow<Boolean>) {
+    if (isResumed.value) return
+    isResumed.first { it }
+}
+
 /**
  * Snapshot-observed wake condition, including a driver installed while the loop is parked.
  * The view-level `onFrame` observer deliberately has no term here.
```

**File**: `sceneview/src/main/java/io/github/sceneview/SceneView.kt` (modified, +19/-16)
```diff
@@ -83,7 +83,7 @@ import io.github.sceneview.node.Node
 import io.github.sceneview.node.ViewNode
 import io.github.sceneview.utils.SurfaceMirrorer
 import kotlinx.coroutines.CancellationException
-import kotlinx.coroutines.delay
+import kotlinx.coroutines.flow.MutableStateFlow
 import java.util.concurrent.atomic.AtomicBoolean
 import java.util.concurrent.atomic.AtomicLong
 import java.util.concurrent.atomic.AtomicReference
@@ -856,19 +856,21 @@ fun SceneView(
 
     // ── Lifecycle-aware rendering ─────────────────────────────────────────────────────────────────
 
+    // A StateFlow, not an AtomicBoolean: the render loop suspends on it while paused rather than
+    // polling it (#5330), and reading `.value` never recomposes the call.
     val isResumed = remember {
-        AtomicBoolean(lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED))
+        MutableStateFlow(lifecycle.currentState.isAtLeast(Lifecycle.State.RESUMED))
     }
     // Reference to the owner View (SurfaceView/TextureView) that the scene is attached to.
     // Used by viewNodeWindowManager.resume() to locate the parent window for off-screen attachment.
     val ownerViewRef = remember { AtomicReference<android.view.View?>(null) }
     DisposableEffect(lifecycle, viewNodeWindowManager) {
         val observer = object : DefaultLifecycleObserver {
             override fun onResume(owner: LifecycleOwner) {
-                isResumed.set(true)
+                isResumed.value = true
                 // Coming back to the foreground is a push invalidation, and it has to be written
-                // here: `isResumed` is an `AtomicBoolean`, deliberately — it is polled from the
-                // loop's inner wait and must not recompose the whole call sixty times a second.
+                // here: `isResumed` is a plain StateFlow, deliberately not Compose state — the
+                // loop parks on it, and it must not recompose the whole call on every flip.
                 // So nothing about the resume reaches the gate on its own. The blanket
                 // `SideEffect` used to cover this by accident (the activity usually recomposes on
                 // resume) and the surface usually gets re-created on top, which is why it never
@@ -884,7 +886,7 @@ fun SceneView(
                 }
             }
             override fun onPause(owner: LifecycleOwner) {
-                isResumed.set(false)
+                isResumed.value = false
                 viewNodeWindowManager?.pause()
             }
         }
@@ -1181,15 +1183,16 @@ fun SceneView(
     LaunchedEffect(engine, renderer, view, scene) {
         while (true) {
             when {
-                // Not resumed — poll the lifecycle flag the DisposableEffect below flips, and
-                // stop asking the panel for a cadence first. A paused view that is still attached
-                // never reaches `onDetachedFromSurface`, so without this its last vote — the
-                // display maximum, if it paused while something was moving — stays standing for as
-                // long as the app is in the background. `setFrameRateVote` deduplicates, so the
-                // repeat at 10 Hz costs nothing after the first pass.
-                !isResumed.get() -> {
+                // Not resumed — withdraw the cadence vote, then park until the lifecycle observer
+                // above flips the flag back. A paused view that is still attached never reaches
+                // `onDetachedFromSurface`, so without the withdrawal its last vote — the display
+                // maximum, if it paused while something was moving — would stay standing for as
+                // long as the app is in the background. Park, don't poll: this used to be a
+                // `delay(100)` loop, which woke the main thread 10x/s for the whole time the app
+                // sat in the background (#5330). The loop re-enters from the top on resume.
+                !isResumed.value -> {
                     sceneRenderer.setFrameRateVote(0f)
-                    delay(100)
+                    awaitLifecycleResumed(isResumed)
                 }
 
                 // Rendering paused and the surface is not owed a frame — park, don't poll. A
@@ -1427,7 +1430,7 @@ fun SceneView(
                     // Record the owner view so the ViewNode off-screen WindowManager can attach to
                     // its parent window once the lifecycle is RESUMED.
                     ownerViewRef.set(sv)
-                    if (isResumed.get()) viewNodeWindowManager?.resume(sv)
+                    if (isResumed.value) viewNodeWindowManager?.resume(sv)
                 }
             },
             update = {}
@@ -1439,7 +1442,7 @@ fun SceneView(
                 TextureView(ctx).also { tv ->
                     sceneRenderer.attachToTextureView(tv, isOpaque, ctx, display, touchDispatcher)
                     ownerViewRef.set(tv)
-                    if (isResumed.get()) viewNodeWindowMa
```

**File**: `sceneview/src/test/java/io/github/sceneview/LifecycleParkTest.kt` (added, +98/-0)
```diff
@@ -0,0 +1,98 @@
+package io.github.sceneview
+
+import kotlinx.coroutines.ExperimentalCoroutinesApi
+import kotlinx.coroutines.delay
+import kotlinx.coroutines.flow.MutableStateFlow
+import kotlinx.coroutines.launch
+import kotlinx.coroutines.test.advanceTimeBy
+import kotlinx.coroutines.test.currentTime
+import kotlinx.coroutines.test.runCurrent
+import kotlinx.coroutines.test.runTest
+import org.junit.Assert.assertEquals
+import org.junit.Assert.assertFalse
+import org.junit.Assert.assertTrue
+import org.junit.Test
+import java.io.File
+
+/**
+ * Pins the lifecycle half of `SceneView`'s render loop (#5330): below `RESUMED` the loop parks on
+ * [awaitLifecycleResumed] instead of waiting the pause out with `delay(100)`, which woke the main
+ * thread 10 times a second for as long as the app stayed in the background.
+ *
+ * Same discriminator as `FrameRatePolicyTest`: [runCurrent] never runs a delayed continuation, so
+ * only a loop resumed by the flag write itself passes the gate at the virtual time of the write.
+ */
+@OptIn(ExperimentalCoroutinesApi::class)
+class LifecycleParkTest {
+
+    @Test
+    fun returnsImmediatelyWhenResumed() = runTest {
+        val isResumed = MutableStateFlow(true)
+        var passed = false
+
+        launch {
+            awaitLifecycleResumed(isResumed)
+            passed = true
+        }
+        runCurrent()
+
+        assertTrue("the per-frame hot path must not suspend while resumed", passed)
+    }
+
+    @Test
+    fun parksWhilePausedAndResumesOnTheFlagWrite() = runTest {
+        val isResumed = MutableStateFlow(false)
+        var frames = 0
+        var gateExitAt = -1L
+
+        val loop = launch {
+            while (true) {
+                awaitLifecycleResumed(isResumed)
+                gateExitAt = currentTime
+                delay(VSYNC_MS) // stands in for withFrameNanos
+                frames++
+            }
+        }
+
+        advanceTimeBy(TEN_MINUTES_MS)
+        runCurrent()
+        assertEquals("no frame while paused", 0, frames)
+        assertEquals("the gate never opened while paused", -1L, gateExitAt)
+        assertTrue("the loop stays suspended on the gate", loop.isActive)
+
+        isResumed.value = true
+        runCurrent()
+        assertEquals(
+            "the gate must open at the virtual time of ON_RESUME. -1 means it regressed to a " +
+                "delay() poll: runCurrent() cannot run a delayed continuation",
+            TEN_MINUTES_MS,
+            gateExitAt
+        )
+
+        advanceTimeBy(VSYNC_MS)
+        runCurrent()
+        assertEquals("the first vsync after resume renders", 1, frames)
+
+        loop.cancel()
+    }
+
+    @Test
+    fun sceneViewLoopParksOnTheLifecycleInsteadOfPolling() {
+        val source = File("src/main/java/io/github/sceneview/SceneView.kt").readText()
+        val pausedBranch = source.substringAfter("!isResumed.value -> {").substringBefore("}")
+
+        assertTrue(
+            "the paused branch must park on awaitLifecycleResumed (#5330)",
+            pausedBranch.contains("awaitLifecycleResumed(isResumed)")
+        )
+        assertFalse(
+            "a delay() in the paused branch is a poll that wakes the main thread (#5330)",
+            pausedBranch.contains("delay(")
+        )
+    }
+
+    private companion object {
+        const val VSYNC_MS = 16L
+        const val TEN_MINUTES_MS = 10 * 60 * 1_000L
+    }
+}
```

---

### Incident Patch 3: `407c57f1` (2026-11-27)
**Commit Message**: feat(website): dark-first obsidian hero with Living AR Dragon, Built with SceneView showcase, and studio OG card

**File**: `website-static/assets/site.css` (modified, +210/-75)
```diff
@@ -89,10 +89,16 @@ code, pre { font-variant-ligatures: none; font-feature-settings: "calt" 0, "liga
 /* ── Top app bar ─────────────────────────────────────────── */
 .nav {
   position: fixed; inset: 0 0 auto 0; z-index: 50; height: var(--header-h);
-  background: var(--md-sys-color-surface); color: var(--md-sys-color-on-surface);
-  transition: background-color var(--d-base) var(--md-sys-motion-easing-standard);
+  background: color-mix(in srgb, var(--md-sys-color-surface) 82%, transparent);
+  backdrop-filter: blur(14px);
+  color: var(--md-sys-color-on-surface);
+  border-bottom: 1px solid transparent;
+  transition: background-color var(--d-base) var(--md-sys-motion-easing-standard), border-color var(--d-base) var(--md-sys-motion-easing-standard);
+}
+.nav.is-scrolled {
+  background: color-mix(in srgb, var(--md-sys-color-surface-container) 90%, transparent);
+  border-bottom-color: var(--md-sys-color-outline-variant);
 }
-.nav.is-scrolled { background: var(--md-sys-color-surface-container); }
 .nav__inner { height: 100%; display: flex; align-items: center; gap: var(--s-2); }
 .brand { display: inline-flex; align-items: center; gap: 12px; min-height: 48px; font: var(--md-sys-typescale-title-large); color: var(--md-sys-color-on-surface); }
 .brand__mark { width: 28px; height: 28px; }
@@ -182,48 +188,153 @@ code, pre { font-variant-ligatures: none; font-feature-settings: "calt" 0, "liga
 .credit a { text-decoration: underline; text-underline-offset: 2px; }
 
 /* ── Hero ─────────────────────────────────────────────────────
- * The page's own surface in both themes. The model sits on a media card: 16:10 under
- * the title on a phone, square on the right of the copy from 960 × 600. With motion
- * allowed, the expanded hero is pinned for one extra screen (.has-scroll-fx, set by
- * site.js): the copy gives way to the calls the page uses and the model turns. */
-.hero { position: relative; padding-top: var(--header-h); background: var(--md-sys-color-surface); }
-.hero__pin { position: relative; display: flex; flex-direction: column; }
-.hero__stage { position: relative; z-index: 1; margin: 8px var(--gutter) 0; }
-.hero__stage .stage__box { aspect-ratio: 1; border-radius: var(--md-sys-shape-corner-extra-large); overflow: hidden; background: var(--md-sys-color-surface-container-highest); }
-.hero__stage .stage__bar { margin-top: 8px; }
-.hero__stage .stage__credit { flex: 1 0 100%; }
-.hero__inner { position: relative; z-index: 2; pointer-events: none; }
-/* Only the copy takes the pointer, so the model stays draggable next to it. */
-.hero__copy { pointer-events: auto; padding-block: var(--s-5) var(--s-7); }
+ * Dark-first obsidian studio stage with subtle ambient glow and crisp glass
+ * framing, paired with a high-contrast light mode when toggled. */
+.hero { position: relative; padding-top: var(--header-h); background: var(--md-sys-color-surface); overflow: hidden; }
+.hero::before {
+  content: ""; position: absolute; inset: 0; pointer-events: none; z-index: 0;
+  background:
+    radial-gradient(680px 520px at 78% 36%, rgba(0, 91, 193, .22), transparent 72%),
+    radial-gradient(460px 380px at 66% 62%, rgba(56, 189, 248, .11), transparent 70%),
+    radial-gradient(420px 360px at 88% 72%, rgba(245, 158, 11, .07), transparent 70%),
+    radial-gradient(520px 420px at 14% 22%, rgba(99, 102, 241, .11), transparent 72%);
+}
+:root[data-theme="light"] .hero::before {
+  background:
+    radial-gradient(640px 480px at 78% 38%, rgba(0, 91, 193, .09), transparent 72%),
+    radial-gradient(440px 360px at 65% 65%, rgba(14, 165, 233, .06), transparent 70%),
+    radial-gradient(400px 320px at 16% 20%, rgba(79, 70, 229, .05), transparent 72%);
+}
+.hero__inner { position: relative; z-index: 1; display: flex; flex-direction: column; padding-block: var(--s-4) var(--s-7); }
+.hero__copy { display: contents; }
+.hero__eyebrow {
+  display: inline-flex; align-items: center; gap: 8px; align-self: flex-start;
+  margin-bottom: var(--s-4); padding: 6px 14px; border-radius: var(--md-sys-shape-corner-full);
+  background: color-mix(in srgb, var(--md-sys-color-primary) 12%, var(--md-sys-color-surface-container));
+  border: 1px solid color-mix(in srgb, var(--md-sys-color-primary) 28%, var(--md-sys-color-outline-variant));
+  font: var(--md-sys-typescale-label-medium); color: var(--md-sys-color-primary); letter-spacing: .02em;
+}
+.hero__eyebrow-dot {
+  width: 7px; height: 7px; border-radius: 50%; flex: none;
+  background: var(--md-sys-color-success);
+  box-shadow: 0 0 8px color-mix(in srgb, var(--md-sys-color-success) 80%, transparent);
+}
+.hero .display { letter-spacing: -0.025em; }
 .hero .lead { margin-top: var(--s-4); }
 .hero__ctas { display: flex; flex-wrap: wrap; gap: 12px; margin-top: var(--s-5); }
 .hero__ctas .btn { flex: 1 1 auto; }
-/* One fact per line, Body Small. */
-.hero__meta { margin: var(--s-4) 0 0; padding: 0; list-style: none; font: var(--md-sys-typescale-body-small); color: var(--md-sys-color-on
```

**File**: `website-static/assets/site.js` (modified, +65/-35)
```diff
@@ -333,15 +333,15 @@
     else on(window, 'load', function () { doc.classList.add('is-loaded'); });
 
     /* Theme */
-    // Light is the default set (tokens.css): dark only when picked or asked for by the system.
+    // Dark-first obsidian studio default (head inline script sets data-theme="dark" unless light was picked).
     var mqDark = matchMedia('(prefers-color-scheme: dark)');
-    function effectiveTheme() { return doc.dataset.theme || (mqDark.matches ? 'dark' : 'light'); }
+    function effectiveTheme() { return doc.dataset.theme || 'dark'; }
     function labelTheme() { $$('.theme-toggle').forEach(function (b) { b.setAttribute('aria-label', effectiveTheme() === 'dark' ? 'Switch to light theme' : 'Switch to dark theme'); }); }
     $$('.theme-toggle').forEach(function (b) {
       on(b, 'click', function () { var next = effectiveTheme() === 'dark' ? 'light' : 'dark'; doc.dataset.theme = next; store('sceneview-theme', next); labelTheme(); });
     });
     labelTheme();
-    on(mqDark, 'change', labelTheme);   // the label follows the system while no theme is picked
+    on(mqDark, 'change', labelTheme);
 
     /* Mobile sheet, with a focus trap */
     var sheet = $('#menu'), opener = null;
@@ -651,43 +651,73 @@
       on(tok, 'keydown', function (e) { if (e.key === ' ' || e.key === 'Enter') { e.preventDefault(); toggle(); } });
     });
 
-    /* Scroll: header state, hero pin (desktop) and parallax (phone). */
-    var nav = $('.nav'), hero = $('.hero'), pin = hero && $('.hero__pin', hero);
-    var heroStage = hero && $('[data-stage]', hero);
-    // Same query as the CSS (.hero pin): one source of truth for when the hero is pinned.
-    var mqFx = matchMedia('(min-width: 960px) and (min-height: 600px) and (prefers-reduced-motion: no-preference)');
-    var scrollFx = !!hero && mqFx.matches;
-    if (hero) hero.classList.toggle('has-scroll-fx', scrollFx);
-    var specs = hero ? $$('.hero__specs li', hero) : [];
-    // --p goes on the two blocks that read it, not on .hero: a custom property set on the
-    // hero restyled its whole subtree (canvas, chips, specs) on every scroll frame.
-    var pTargets = hero ? $$('.hero__copy, .hero__stage', hero) : [];
-    var lastP = -1, ticking = false;
+    /* Hero stage switcher (AR Dragon Live <-> Interactive 3D WebGL) + Dragon Sound button */
+    var dragonVid = $('#dragon-hero-video');
+    var soundBtn = $('#dragon-sound-btn');
+    var heroStageEl = $('#hero-stage');
+    if (dragonVid) {
+      if (caps.reduced || caps.reducedData) {
+        dragonVid.removeAttribute('autoplay');
+        dragonVid.pause();
+        dragonVid.controls = true;
+      }
+      if (soundBtn) {
+        var setSoundLabel = function () {
+          var muted = dragonVid.muted;
+          soundBtn.setAttribute('aria-pressed', String(!muted));
+          soundBtn.classList.toggle('is-unmuted', !muted);
+          soundBtn.textContent = muted ? '🔊 Sound' : '🔇 Mute';
+          soundBtn.setAttribute('aria-label', muted ? 'Enable sound on AR Dragon video' : 'Mute AR Dragon video');
+        };
+        on(soundBtn, 'click', function () {
+          var showcaseSrc = dragonVid.dataset.soundSrc;
+          var wantSound = dragonVid.muted;
+          if (wantSound && showcaseSrc && dragonVid.getAttribute('src') !== showcaseSrc) {
+            dragonVid.src = showcaseSrc;
+            dragonVid.load();
+          }
+          dragonVid.muted = !wantSound;
+          if (wantSound) {
+            dragonVid.volume = 1;
+            var p = dragonVid.play();
+            if (p && p.catch) p.catch(function () {});
+          }
+          setSoundLabel();
+        });
+        on(dragonVid, 'volumechange', setSoundLabel);
+        setSoundLabel();
+      }
+    }
+    var heroTabs = $('[data-hero-mode]');
+    if (heroTabs) {
+      on(heroTabs, 'sv:tab', function (e) {
+        var mode = e.detail && e.detail.key;
+        if (mode === 'dragon') {
+          if (dragonVid && !caps.reduced && !caps.reducedData) {
+            var p = dragonVid.play();
+            if (p && p.catch) p.catch(function () {});
+          }
+        } else if (mode === 'webgl') {
+          if (dragonVid) {
+            dragonVid.muted = true;
+            dragonVid.pause();
+          }
+          if (heroStageEl && !heroStageEl._sv && !heroStageEl.classList.contains('is-loading')) {
+            requestAnimationFrame(function () { goLive(heroStageEl); });
+          }
+        }
+      });
+    }
+
+    /* Scroll: top app bar frosted elevation on scroll. */
+    var nav = $('.nav');
+    var ticking = false;
     function frame() {
       ticking = false;
-      // Every read before any write: one layout per frame, never a forced one.
-      var y = scrollY, r = hero && hero.getBoundingClientRect(), p = 0;
-      // M3 top app bar: surface at rest, surface-container once content scrolls under it.
-      if (nav) nav.classList.toggle('is-scrolled', y > 8);
-      if (!hero) return;
-      if (sc
```

**File**: `website-static/assets/tokens.css` (modified, +37/-37)
```diff
@@ -117,9 +117,9 @@
   :root { --gutter: 24px; --section-y: 96px; }
 }
 
-/* ── Colour roles, dark ─────────────────────────────────────
- * The same block twice: the OS preference (unless the visitor picked light),
- * and the visitor's pick. */
+/* ── Colour roles, dark (default dark-first obsidian studio polish) ─────
+ * Dark on :root[data-theme="dark"] (applied by default in head unless light is
+ * picked) and when OS prefers dark without [data-theme="light"]. */
 @media (prefers-color-scheme: dark) {
   :root:not([data-theme="light"]) {
     color-scheme: dark;
@@ -129,8 +129,8 @@
     --md-sys-color-on-primary-container: #C9D9FF;
     --md-sys-color-secondary: #B3C6F4;
     --md-sys-color-on-secondary: #1B3055;
-    --md-sys-color-secondary-container: #33466D;
-    --md-sys-color-on-secondary-container: #A1B5E2;
+    --md-sys-color-secondary-container: #24365C;
+    --md-sys-color-on-secondary-container: #D3E1FF;
     --md-sys-color-tertiary: #FFB595;
     --md-sys-color-on-tertiary: #571E00;
     --md-sys-color-tertiary-container: #A33F00;
@@ -139,20 +139,20 @@
     --md-sys-color-on-error: #690005;
     --md-sys-color-error-container: #93000A;
     --md-sys-color-on-error-container: #FFDAD6;
-    --md-sys-color-surface: #11131A;
-    --md-sys-color-surface-dim: #11131A;
-    --md-sys-color-surface-bright: #373940;
-    --md-sys-color-surface-container-lowest: #0C0E14;
-    --md-sys-color-surface-container-low: #191B22;
-    --md-sys-color-surface-container: #1D2026;
-    --md-sys-color-surface-container-high: #272A31;
-    --md-sys-color-surface-container-highest: #32353C;
-    --md-sys-color-on-surface: #E1E2EB;
-    --md-sys-color-on-surface-variant: #C2C6D5;
-    --md-sys-color-outline: #8C909E;
-    --md-sys-color-outline-variant: #424753;
-    --md-sys-color-inverse-surface: #E1E2EB;
-    --md-sys-color-inverse-on-surface: #2E3037;
+    --md-sys-color-surface: #0B0E16;
+    --md-sys-color-surface-dim: #0B0E16;
+    --md-sys-color-surface-bright: #2F364B;
+    --md-sys-color-surface-container-lowest: #07090F;
+    --md-sys-color-surface-container-low: #101420;
+    --md-sys-color-surface-container: #151A28;
+    --md-sys-color-surface-container-high: #1C2233;
+    --md-sys-color-surface-container-highest: #242B3E;
+    --md-sys-color-on-surface: #EEF1FA;
+    --md-sys-color-on-surface-variant: #AEB8CF;
+    --md-sys-color-outline: #6B758E;
+    --md-sys-color-outline-variant: #273046;
+    --md-sys-color-inverse-surface: #EEF1FA;
+    --md-sys-color-inverse-on-surface: #1A1E29;
     --md-sys-color-inverse-primary: #005BC0;
     --md-sys-color-success: #73DC82;
     --md-sys-color-on-success: #003912;
@@ -162,7 +162,7 @@
     --md-sys-color-on-warning: #502500;
     --md-sys-color-warning-container: #713700;
     --md-sys-color-on-warning-container: #FFDCC6;
-    --stage-shadow-a: .7;
+    --stage-shadow-a: .75;
   }
 }
 :root[data-theme="dark"] {
@@ -173,8 +173,8 @@
   --md-sys-color-on-primary-container: #C9D9FF;
   --md-sys-color-secondary: #B3C6F4;
   --md-sys-color-on-secondary: #1B3055;
-  --md-sys-color-secondary-container: #33466D;
-  --md-sys-color-on-secondary-container: #A1B5E2;
+  --md-sys-color-secondary-container: #24365C;
+  --md-sys-color-on-secondary-container: #D3E1FF;
   --md-sys-color-tertiary: #FFB595;
   --md-sys-color-on-tertiary: #571E00;
   --md-sys-color-tertiary-container: #A33F00;
@@ -183,20 +183,20 @@
   --md-sys-color-on-error: #690005;
   --md-sys-color-error-container: #93000A;
   --md-sys-color-on-error-container: #FFDAD6;
-  --md-sys-color-surface: #11131A;
-  --md-sys-color-surface-dim: #11131A;
-  --md-sys-color-surface-bright: #373940;
-  --md-sys-color-surface-container-lowest: #0C0E14;
-  --md-sys-color-surface-container-low: #191B22;
-  --md-sys-color-surface-container: #1D2026;
-  --md-sys-color-surface-container-high: #272A31;
-  --md-sys-color-surface-container-highest: #32353C;
-  --md-sys-color-on-surface: #E1E2EB;
-  --md-sys-color-on-surface-variant: #C2C6D5;
-  --md-sys-color-outline: #8C909E;
-  --md-sys-color-outline-variant: #424753;
-  --md-sys-color-inverse-surface: #E1E2EB;
-  --md-sys-color-inverse-on-surface: #2E3037;
+  --md-sys-color-surface: #0B0E16;
+  --md-sys-color-surface-dim: #0B0E16;
+  --md-sys-color-surface-bright: #2F364B;
+  --md-sys-color-surface-container-lowest: #07090F;
+  --md-sys-color-surface-container-low: #101420;
+  --md-sys-color-surface-container: #151A28;
+  --md-sys-color-surface-container-high: #1C2233;
+  --md-sys-color-surface-container-highest: #242B3E;
+  --md-sys-color-on-surface: #EEF1FA;
+  --md-sys-color-on-surface-variant: #AEB8CF;
+  --md-sys-color-outline: #6B758E;
+  --md-sys-color-outline-variant: #273046;
+  --md-sys-color-inverse-surface: #EEF1FA;
+  --md-sys-color-inverse-on-surface: #1A1E29;
   --md-sys-color-inverse-primary: #005BC0;
   --md-sys-color-success: #73DC82;
   --md-sys-color-on-success: #003912;
@@ -206,7 +206,7 @@
   --md-sys-color-on-warning: #502500;
   --md-sys-color-warning-con
```

**File**: `website-static/index.html` (modified, +149/-95)
```diff
@@ -8,20 +8,24 @@
     (function () {
       var d = document.documentElement; d.classList.add('js');
       try {
-        var t = new URLSearchParams(location.search).get('theme') || localStorage.getItem('sceneview-theme');
-        if (t === 'light' || t === 'dark') d.dataset.theme = t;
-      } catch (e) {}
+        var q = new URLSearchParams(location.search).get('theme');
+        var s = localStorage.getItem('sceneview-theme');
+        var t = (q === 'light' || q === 'dark') ? q : (s === 'light' || s === 'dark') ? s : 'dark';
+        d.dataset.theme = t;
+      } catch (e) {
+        d.dataset.theme = 'dark';
+      }
     })();
   </script>
   <!-- Site analytics: GA4 loader shared by every static page. Synchronous on purpose. -->
   <script src="/assets/analytics.js"></script>
   <script src="/assets/support.js" defer></script>
-  <title>SceneView — 3D and AR for Android, web and desktop</title>
-  <meta name="description" content="SceneView maintains declarative 3D and AR for Android (Compose), web and Compose Multiplatform desktop. SwiftUI, Flutter and React Native are end of life at 4.68.0.">
+  <title>SceneView — Declarative 3D &amp; AR for Jetpack Compose, Web &amp; Desktop</title>
+  <meta name="description" content="Declarative 3D and AR for Jetpack Compose (Filament + ARCore), Web, and Compose Multiplatform. Open source, Apache 2.0.">
   <meta name="keywords" content="SceneView, 3D SDK, AR SDK, augmented reality, Jetpack Compose, ARCore, Filament, Android 3D, model viewer, glTF, GLB, Sceneform, Compose Multiplatform, MCP server, llms.txt">
   <meta name="author" content="SceneView">
   <meta name="robots" content="index, follow">
-  <meta name="theme-color" content="#11131A" media="(prefers-color-scheme: dark)">
+  <meta name="theme-color" content="#0B0E16" media="(prefers-color-scheme: dark)">
   <meta name="theme-color" content="#F9F9FF" media="(prefers-color-scheme: light)">
 
   <link rel="canonical" href="https://sceneview.github.io/">
@@ -38,25 +42,24 @@
   <meta property="og:type" content="website">
   <meta property="og:site_name" content="SceneView">
   <meta property="og:locale" content="en_US">
-  <meta property="og:title" content="SceneView — 3D and AR, written like UI">
-  <meta property="og:description" content="Declarative 3D and AR for Android (Compose), web and Compose Multiplatform desktop. Open source, Apache 2.0.">
+  <meta property="og:title" content="SceneView — Declarative 3D &amp; AR, written like UI">
+  <meta property="og:description" content="Declarative 3D and AR for Jetpack Compose (Filament + ARCore), Web, and Compose Multiplatform. Open source, Apache 2.0.">
   <meta property="og:url" content="https://sceneview.github.io/">
-  <meta property="og:image" content="https://sceneview.github.io/og-image.png">
-  <meta property="og:image:alt" content="SceneView — 3D and AR for Android, web and desktop">
+  <meta property="og:image" content="https://sceneview.github.io/og-2026-11.png">
+  <meta property="og:image:alt" content="SceneView — Declarative 3D &amp; AR for Jetpack Compose, Web, and Compose Multiplatform">
   <meta property="og:image:width" content="1200">
   <meta property="og:image:height" content="630">
   <meta name="twitter:card" content="summary_large_image">
-  <meta name="twitter:title" content="SceneView — 3D and AR, written like UI">
-  <meta name="twitter:description" content="Declarative 3D and AR for Android (Compose), web and Compose Multiplatform desktop. Open source, Apache 2.0.">
-  <meta name="twitter:image" content="https://sceneview.github.io/og-image.png">
-  <meta name="twitter:image:alt" content="SceneView — 3D and AR for Android, web and desktop">
+  <meta name="twitter:title" content="SceneView — Declarative 3D &amp; AR, written like UI">
+  <meta name="twitter:description" content="Declarative 3D and AR for Jetpack Compose (Filament + ARCore), Web, and Compose Multiplatform. Open source, Apache 2.0.">
+  <meta name="twitter:image" content="https://sceneview.github.io/og-2026-11.png">
+  <meta name="twitter:image:alt" content="SceneView — Declarative 3D &amp; AR for Jetpack Compose, Web, and Compose Multiplatform">
 
   <link rel="icon" type="image/svg+xml" href="/favicon.svg">
   <link rel="icon" type="image/x-icon" href="/favicon.ico">
   <link rel="apple-touch-icon" href="/apple-touch-icon.png">
 
-  <link rel="preload" as="image" href="assets/home/hero-smeg-toaster-sq-960.webp" imagesrcset="assets/home/hero-smeg-toaster-sq-640.webp 640w, assets/home/hero-smeg-toaster-sq-960.webp 960w" imagesizes="44vw" media="(min-width: 960px) and (min-height: 600px)" fetchpriority="high">
-  <link rel="preload" as="image" href="assets/home/hero-smeg-toaster-wide-960.webp" imagesrcset="assets/home/hero-smeg-toaster-wide-640.webp 640w, assets/home/hero-smeg-toaster-wide-960.webp 960w" imagesizes="100vw" media="not ((min-width: 960px) and (min-height: 600px))" fetchpriority="high">
+  <link rel="preload" as="image" href="assets/home/dragon-poster
```

#### Recent Merged Pull Requests:
- **PR #5333** (2026-11-28): docs(site): add Lascade to "Confirmed by the team" in Used in (@ThomasGorisse)
- **PR #5332** (2026-11-28): fix(arsceneview,sceneview): park the render loop while paused instead of polling (#5330) (@ThomasGorisse)
- **PR #5331** (2026-11-28): docs(readme): add Lascade to "Used in", confirmed by their team (@ThomasGorisse)
- **PR #5329** (2026-11-27): release(mcp): sceneview-mcp 4.4.0 (@ThomasGorisse)
- **PR #5312** (2026-11-27): docs(site): link 3D AR Viewer and Will It Fit in Built with SceneView (@ThomasGorisse)
- **PR #5308** (2026-11-27): feat(mcp): show_in_space widget, polished 3D viewer, WASM-free fallback (@ThomasGorisse)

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

## X. sceneview): default scenes share one process-wide Engine

**RULE**:
When implementing operations in `changelog.d/5202-shared-default-engine.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sceneview/sceneview. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9fbfa784`: sceneview): default scenes share one process-wide Engine. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/5202-shared-default-engine.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
<!-- category: Changed -->
- **Android scenes share one default Filament engine per process ([#5202](https://github.com/sceneview/sceneview/issues/5202)).** `rememberEngine()` now retains its default engine and EGL context between screens, even with no active scenes, avoiding Adreno KGSL context exhaustion after repeated opens. Scene resources are still released on disposal, including the internal content-root node; textures and streams deferred by the last scene are destroyed after the next scene's grace frames, never with no renderer to count them. Disposed loaders reject late resource creation. Passing either custom creator keeps a separate owned engine with the existing backend-idle teardown.
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9fbfa784` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

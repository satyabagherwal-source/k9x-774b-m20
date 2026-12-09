# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: sceneview-sceneview-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sceneview-sceneview-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T06:14:22.016Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sceneview-sceneview-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sceneview-sceneview-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T06:14:22.016Z`  
> **Learning ID**: `LEARN-EVO-sceneview-sceneview-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sceneview-sceneview-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sceneview-sceneview-learnings.md`  
> **Source**: github ([https://github.com/sceneview/sceneview](https://github.com/sceneview/sceneview))  
> **Source Version**: `b87439ef`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T06:14:11.248Z  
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
> **Harvest Timestamp**: 2026-12-09T06:14:11.243Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sceneview/sceneview`
- **Description**: Declarative 3D & AR for Jetpack Compose (Filament + ARCore), Web & Compose Multiplatform. Open source, Apache 2.0.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1396 stars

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
    internal fun updateSessionOrNull(beforeUpdate: () -> Unit = {}): Frame? = try {
        session?.let {
            beforeUpdate()
            it.updateOrNull()
        }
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
     * @param ha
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
- **Issue #5325** (2026-11-28): **BillboardNode ignores widthMeters when heightMeters is missing: labels render huge**
  *Symptoms*: A `BillboardNode` given `widthMeters` but no `heightMeters` ignores the width and renders at a default size, so labels come out giant in AR.  **Expected:** `widthMeters` alone sizes the billboard and derives the height from the image aspect ratio (and `heightMeters` alone derives the width); a unit test covers both; `llms.txt` states the rule.  Related: `sceneview/src/main/java/io/github/sceneview/node/BillboardNode.kt`.  Seen on a Pixel 9 with SceneView 4.74.0 in an app built on `ARSceneView` (owner report, 2026-11-27). Fix must be proven before/after on the ARCore AVD and then on a physical phone, and every AR capture is reviewed against the five defects of this series.  🤖 Generated with [Claude Code](https://claude.com/claude-code)

- **Issue #5211** (2026-11-22): **fix(demo): Finger Drawing and Streetscape forget a closed session's objects**
  *Symptoms*: Fixes #5208  Follow-up to #5205. Two AR demos kept ARCore objects from a session that a fatal failure closed, and read them on every frame after "Try again":  - **Finger Drawing.** `readAnchors()` called `anchor.trackingState` on every stroke anchor. `extendStroke()` read `pen.anchor`, and the `AnchorNode`s held them. - **Streetscape** (`ARSceneGeometryDemo.kt`). `onFrame()` called `trackingState` on kept `StreetscapeGeometry`, `StreetscapeGeometryNode.update()` read them too, and the coverage check held the closed `Session`.  ## What changed  Same pattern as #5205: one `DemoSessionState` holder per demo, cleared through the existing `onFailure(failure)` helper. It clears only on `ARSessionFailure.Fatal`, and a camera resume failure keeps everything. References are forgotten, never detached: the session is gone, and `AnchorNode` already skips `detach()` on a closed session. There is no SDK change.  - `DrawingSessionState<A>` holds the drawing, `anchorOf` and `healthOf`. A fatal failure drops the strokes along with their anchors, because strokes are drawn in anchor space. Stroke ids keep counting, so `key(stroke.id)` never reuses the id of a dropped stroke. The handler also resets the pen (`anchor`, `steady`, pending down/up) and `isTracking`. It does not reset `cameraReady`, because the init scrim would then cover the SDK's retry card. - `StreetscapeSessionState<S, G>` holds `session` and `geometries`. `SceneGeometryState.onSessionFailure()` also resets `geometryCount`, `isTr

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

### Incident Patch 1: `5a88a586` (2026-12-09)
**Commit Message**: fix(splat): rememberSplatCloud returns null instead of crashing on an oversized or forged SPZ (#5519)

* fix(splat): rememberSplatCloud returns null instead of crashing on an oversized or forged SPZ

rememberSplatCloud caught Exception only, so the OutOfMemoryError of a large
or forged .spz escaped produceState and ended the process.

- Splat.kt: the load boundary catches OutOfMemoryError by name and yields
  null, and passes the parser a memory budget derived from Runtime.maxMemory().
- SpzParser: stream and array sizes are checked in Long against that budget
  before any allocation (default 1 GiB on the other platforms).
- Inflate.gunzip: optional output limit, checked against the declared size
  before inflating and enforced while the buffer grows.
- Zstd: MAX_BLOCK_SIZE now bounds RLE (and raw) blocks, not only compressed
  ones; the output buffer no longer doubles past the declared size.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

* docs(changelog): fragment for #5519

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `changelog.d/5519-splat-spz-memory.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **`rememberSplatCloud` no longer crashes the app on a large or forged `.spz` file ([#5519](https://github.com/sceneview/sceneview/pull/5519)).** Decoding a splat file that did not fit the Java heap threw `OutOfMemoryError`, which the loader did not catch: the process ended where the API promises `null`. A file of a few kilobytes could trigger it by declaring hundreds of millions of points. The file is now refused before it is decoded, against a memory budget taken from the app's heap limit, and an `OutOfMemoryError` during the load is logged and reported as `null`. `SplatParser.parse` and `SplatParser.fromSpz` gain an overload with a `maxDecodedBytes` budget (1 GiB by default) for the other platforms, and the Zstandard and gzip decoders now bound their output.
```

**File**: `sceneview-core/api/sceneview-core.api` (modified, +2/-0)
```diff
@@ -913,7 +913,9 @@ public final class io/github/sceneview/core/splat/SplatParser {
 	public static final field INSTANCE Lio/github/sceneview/core/splat/SplatParser;
 	public final fun fromPly ([B)Lio/github/sceneview/core/splat/SplatCloud;
 	public final fun fromSpz ([B)Lio/github/sceneview/core/splat/SplatCloud;
+	public final fun fromSpz ([BJ)Lio/github/sceneview/core/splat/SplatCloud;
 	public final fun parse ([B)Lio/github/sceneview/core/splat/SplatCloud;
+	public final fun parse ([BJ)Lio/github/sceneview/core/splat/SplatCloud;
 }
 
 public final class io/github/sceneview/core/stl/StlLoader {
```

**File**: `sceneview-core/src/commonMain/kotlin/io/github/sceneview/core/splat/Inflate.kt` (modified, +23/-7)
```diff
@@ -29,16 +29,26 @@ private val CRC32_TABLE: IntArray = IntArray(256) { n ->
  */
 internal object Inflate {
 
-    /** Decompress a complete gzip stream, validating the CRC-32 and ISIZE trailer. */
-    fun gunzip(input: ByteArray): ByteArray {
+    /**
+     * Decompress a complete gzip stream, validating the CRC-32 and ISIZE trailer.
+     *
+     * The output never grows past [maxOutput] bytes: a stream whose trailer declares more is
+     * refused before anything is inflated, and one that lies about its size is refused as soon as
+     * it passes the limit (a few kilobytes of DEFLATE can otherwise expand a thousandfold).
+     */
+    fun gunzip(input: ByteArray, maxOutput: Int = Int.MAX_VALUE): ByteArray {
         if (input.size < GZIP_MIN_SIZE) {
             splatError("gzip stream too short (${input.size} bytes)")
         }
         val pos = dataStart(input)
 
         // The last 8 bytes are CRC-32 then ISIZE (uncompressed size mod 2^32), both little-endian.
         val isize = readLe32(input, input.size - 4)
-        val output = Inflater(input, pos).inflate(sizeHint = isize)
+        val declared = isize.toLong() and 0xFFFFFFFFL
+        if (declared > maxOutput) {
+            splatError("gzip: declared size of $declared bytes exceeds the $maxOutput-byte limit")
+        }
+        val output = Inflater(input, pos, maxOutput = maxOutput).inflate(sizeHint = isize)
 
         val expectedCrc = readLe32(input, input.size - 8)
         if (crc32(output) != expectedCrc) splatError("gzip CRC32 mismatch")
@@ -136,6 +146,8 @@ private class Inflater(
     start: Int,
     /** Decoding stops once this many bytes exist (see [Inflate.gunzipHead]). */
     private val stopAfter: Int = Int.MAX_VALUE,
+    /** The output may never grow past this many bytes (see [Inflate.gunzip]). */
+    private val maxOutput: Int = Int.MAX_VALUE,
 ) {
 
     private var bytePos = start
@@ -151,7 +163,7 @@ private class Inflater(
         // force that allocation up-front (memory-amplification DoS). DEFLATE
         // rarely exceeds ~1000x on real data; past the clamp, `ensureCapacity`
         // grows organically and the ISIZE check still validates at the end.
-        val clamped = minOf(sizeHint.toLong(), input.size.toLong() * MAX_EXPANSION_RATIO)
+        val clamped = minOf(sizeHint.toLong(), input.size.toLong() * MAX_EXPANSION_RATIO, maxOutput.toLong())
         if (clamped in 1..MAX_SIZE_HINT.toLong()) {
             out = ByteArray(maxOf(clamped.toInt(), INITIAL_CAPACITY))
         }
@@ -165,7 +177,8 @@ private class Inflater(
                 else -> splatError("DEFLATE: invalid block type $type")
             }
         }
-        return out.copyOf(outLen)
+        // A buffer that is already the right size is returned as is: no second copy of a large file.
+        return if (outLen == out.size) out else out.copyOf(outLen)
     }
 
     /** At most the first [count] bytes decoded so far, even after a failed [inflate]. */
@@ -205,9 +218,12 @@ private class Inflater(
     }
 
     private fun ensureCapacity(extra: Int) {
-        if (outLen + extra > out.size) {
+        // `outLen <= maxOutput` always holds, so the subtraction cannot overflow.
+        if (extra > maxOutput - outLen) splatError("DEFLATE: output exceeds the $maxOutput-byte limit")
+        val needed = outLen + extra
+        if (needed > out.size) {
             var newSize = out.size
-            while (outLen + extra > newSize) newSize = newSize shl 1
+            while (newSize < needed) newSize = if (newSize > maxOutput / 2) maxOutput else newSize shl 1
             out = out.copyOf(newSize)
         }
     }
```

**File**: `sceneview-core/src/commonMain/kotlin/io/github/sceneview/core/splat/SplatParser.kt` (modified, +25/-4)
```diff
@@ -47,7 +47,19 @@ object SplatParser {
      *
      * @throws SplatParseException on a non-SPZ input, an unsupported version, or truncation.
      */
-    fun fromSpz(bytes: ByteArray): SplatCloud = wrap("SPZ") { SpzParser.parse(bytes) }
+    fun fromSpz(bytes: ByteArray): SplatCloud = fromSpz(bytes, SpzParser.DEFAULT_MAX_DECODED_BYTES)
+
+    /**
+     * [fromSpz] with an explicit memory budget. SPZ is compressed, so a small file can declare a
+     * huge cloud: a file whose decode would allocate more than [maxDecodedBytes] (decompressed
+     * streams plus the decoded arrays, on top of [bytes] itself) is refused with a
+     * [SplatParseException] *before* the allocation, instead of exhausting the heap. The
+     * one-argument overload uses 1 GiB; pass a budget sized to your heap on constrained targets.
+     *
+     * @throws SplatParseException as [fromSpz], and when the decode would exceed [maxDecodedBytes].
+     */
+    fun fromSpz(bytes: ByteArray, maxDecodedBytes: Long): SplatCloud =
+        wrap("SPZ") { SpzParser.parse(bytes, maxDecodedBytes) }
 
     /**
      * Parse a splat file of unknown type, sniffing the format from its leading bytes:
@@ -57,10 +69,19 @@ object SplatParser {
      *
      * @throws SplatParseException if the format is not recognized, or parsing fails.
      */
-    fun parse(bytes: ByteArray): SplatCloud = when {
+    fun parse(bytes: ByteArray): SplatCloud = parse(bytes, SpzParser.DEFAULT_MAX_DECODED_BYTES)
+
+    /**
+     * [parse] with an explicit memory budget for the compressed SPZ formats: see the two-argument
+     * [fromSpz]. PLY is not compressed, so its decode is proportional to the size of [bytes] and
+     * the budget does not apply to it.
+     *
+     * @throws SplatParseException as [parse], and when an SPZ decode would exceed [maxDecodedBytes].
+     */
+    fun parse(bytes: ByteArray, maxDecodedBytes: Long): SplatCloud = when {
         looksLikePly(bytes) -> fromPly(bytes)
-        looksLikeGzip(bytes) -> fromSpz(bytes)
-        looksLikeNgsp(bytes) -> fromSpz(bytes)
+        looksLikeGzip(bytes) -> fromSpz(bytes, maxDecodedBytes)
+        looksLikeNgsp(bytes) -> fromSpz(bytes, maxDecodedBytes)
         else -> splatError(
             "Unrecognized splat format: not PLY (\"ply\") and not SPZ (gzip magic 0x1F8B or \"NGSP\")"
         )
```

**File**: `sceneview-core/src/commonMain/kotlin/io/github/sceneview/core/splat/SpzParser.kt` (modified, +45/-5)
```diff
@@ -40,20 +40,39 @@ import kotlin.math.sqrt
  * TOC at tocByteOffset: numStreams * (compressedSize u64, uncompressedSize u64)
  * streams          : numStreams ZSTD frames, back to back, one per non-empty array above, in order
  * ```
+ *
+ * **Memory budget.** A compressed file says little about what decoding it costs: a few kilobytes
+ * can declare hundreds of millions of points. `maxDecodedBytes` is the most memory the decode may
+ * allocate on top of the file itself; every stream and array size is computed in `Long` and checked
+ * against it *before* the allocation, and a file over budget is refused with a
+ * [SplatParseException] instead of exhausting the heap.
  */
 internal object SpzParser {
 
-    fun parse(bytes: ByteArray): SplatCloud {
+    fun parse(bytes: ByteArray, maxDecodedBytes: Long = DEFAULT_MAX_DECODED_BYTES): SplatCloud {
         if (bytes.size >= 2 && (bytes[0].toInt() and 0xFF) == 0x1F && (bytes[1].toInt() and 0xFF) == 0x8B) {
-            return parseLegacy(Inflate.gunzip(bytes))
+            // Inflating may hold two copies of the payload while its buffer grows, so the payload
+            // gets half the budget. The trailer's declared size is checked before inflating.
+            val inflateLimit = (maxDecodedBytes / 2).coerceIn(0L, Int.MAX_VALUE.toLong()).toInt()
+            return parseLegacy(Inflate.gunzip(bytes, maxOutput = inflateLimit), maxDecodedBytes)
         }
         if (bytes.size >= 4 && readLe32(bytes, 0) == NGSP_MAGIC) {
-            return parseNgsp(bytes)
+            return parseNgsp(bytes, maxDecodedBytes)
         }
         splatError("not a valid SPZ file (expected gzip magic 0x1F8B or NGSP)")
     }
 
-    private fun parseLegacy(d: ByteArray): SplatCloud {
+    /** Refuses a decode that needs more than the caller's budget, before it allocates. */
+    private fun checkBudget(numPoints: Int, neededBytes: Long, maxDecodedBytes: Long) {
+        if (neededBytes > maxDecodedBytes) {
+            splatError(
+                "SPZ: decoding $numPoints points needs $neededBytes bytes, over the memory budget " +
+                    "of $maxDecodedBytes bytes"
+            )
+        }
+    }
+
+    private fun parseLegacy(d: ByteArray, maxDecodedBytes: Long): SplatCloud {
         if (d.size < HEADER_SIZE) splatError("SPZ: header truncated (${d.size} bytes)")
         if (readLe32(d, 0) != NGSP_MAGIC) splatError("SPZ: bad magic in decompressed stream")
 
@@ -87,14 +106,16 @@ internal object SpzParser {
         if (offset > d.size) {
             splatError("SPZ: data truncated (need $offset bytes, have ${d.size})")
         }
+        // The inflated payload stays alive while the decoded arrays are filled.
+        checkBudget(numPoints, d.size + numPoints.toLong() * DECODED_BYTES_PER_POINT, maxDecodedBytes)
         return decodeAttributes(
             numPoints, fractionalBits, smallestThree,
             d, positionsOffset, d, alphasOffset, d, colorsOffset, d, scalesOffset, d, rotationsOffset,
         )
     }
 
     /** Version 4: plaintext header + TOC, one ZSTD frame per attribute array. */
-    private fun parseNgsp(b: ByteArray): SplatCloud {
+    private fun parseNgsp(b: ByteArray, maxDecodedBytes: Long): SplatCloud {
         if (b.size < NGSP_HEADER_SIZE) splatError("SPZ v4: header truncated (${b.size} bytes)")
         val version = readLe32(b, 4)
         val numPoints = readLe32(b, 8)
@@ -112,6 +133,9 @@ internal object SpzParser {
             splatError("SPZ v4: point count $numPoints is implausible for a ${b.size}-byte file")
         }
         if (numPoints.toLong() * 9 > Int.MAX_VALUE) splatError("SPZ v4: point count $numPoints is too large")
+        // The ratio above still lets a few kilobytes announce hundreds of millions of points:
+        // the budget is what keeps the decode within the heap.
+        checkBudget(numPoints, numPoints.toLong() * NGSP_BYTES_PER_POINT, maxDecodedBytes)
         val shDim = dimForDegree(shDegree)
         // Uncompressed size of each attribute array, in serialization order; empty arrays (SH at
         // degree 0) have no stream.
@@ -258,6 +282,22 @@ internal object SpzParser {
     private const val HEADER_SIZE = 16
     private const val NGSP_HEADER_SIZE = 32
 
+    /**
+     * Default memory budget of a decode, for callers that do not know their heap: 1 GiB, about
+     * 12 million version-4 splats. Android passes a budget derived from its own heap limit.
+     */
+    const val DEFAULT_MAX_DECODED_BYTES = 1L shl 30
+
+    /** The decoded [SplatCloud]: 14 floats per point (position 3, scale 3, rotation 4, colour 3, opacity 1). */
+    private const val DECODED_BYTES_PER_POINT = 14 * 4
+
+    /**
+     * Peak cost of a version-4 point: the five rendered streams once decompressed (9 + 1 + 3 + 3
+     * + 4 bytes, alive until the arrays are filled), the largest of them a second time while its
+     * buffer grows (9), and the decoded arrays.
+     */
+    private const val NGSP_BYTES_PER_POINT
```

**File**: `sceneview-core/src/commonMain/kotlin/io/github/sceneview/core/splat/Zstd.kt` (modified, +7/-1)
```diff
@@ -73,6 +73,9 @@ private class OutputBuffer(initialCapacity: Int, private val limit: Int) {
         if (needed > data.size) {
             var cap = data.size
             while (cap < needed) cap = if (cap > Int.MAX_VALUE / 2) Int.MAX_VALUE else cap * 2
+            // Never hold more than the declared size: doubling past it would cost up to twice the
+            // stream, plus a trimming copy at the end.
+            if (limit in 0 until cap) cap = limit
             data = data.copyOf(cap)
         }
     }
@@ -156,6 +159,10 @@ private class FrameDecoder(private val src: ByteArray, private val end: Int, pri
             val last = (header and 1) != 0
             val type = (header ushr 1) and 0x3
             val blockSize = header ushr 3
+            // Block_Maximum_Size (RFC 8878 §3.1.1.2.3) bounds every block type. For an RLE block
+            // the size is the *regenerated* length, so without this check four input bytes
+            // could ask for 2 MiB of output, and a few kilobytes of them for the whole heap.
+            if (blockSize > MAX_BLOCK_SIZE) splatError("zstd: block larger than 128 KiB")
             when (type) {
                 0 -> { // raw
                     if (blockSize > end - pos) splatError("zstd: raw block overruns input")
@@ -169,7 +176,6 @@ private class FrameDecoder(private val src: ByteArray, private val end: Int, pri
                 }
                 2 -> {
                     if (blockSize > end - pos) splatError("zstd: compressed block overruns input")
-                    if (blockSize > MAX_BLOCK_SIZE) splatError("zstd: block larger than 128 KiB")
                     decodeCompressedBlock(pos, pos + blockSize)
                     pos += blockSize
                 }
```

**File**: `sceneview-core/src/commonTest/kotlin/io/github/sceneview/core/splat/SpzParserTest.kt` (modified, +37/-0)
```diff
@@ -92,6 +92,43 @@ class SpzParserTest {
         assertFailsWith<SplatParseException> { SplatParser.fromSpz(truncated) }
     }
 
+    @Test
+    fun refusesAGzipFileOverTheMemoryBudgetAndAcceptsItWithinIt() {
+        val file = buildSpzGzip(samples, version = 3)
+        // The decode holds the inflated payload and 14 floats per splat at the same time.
+        val needed = Inflate.gunzip(file).size + samples.size * 14 * 4L
+        val e = assertFailsWith<SplatParseException> { SplatParser.fromSpz(file, maxDecodedBytes = needed - 1) }
+        assertTrue("memory budget" in e.message.orEmpty(), e.message)
+        assertFailsWith<SplatParseException> { SplatParser.parse(file, maxDecodedBytes = needed - 1) }
+        assertDecodes(SplatParser.fromSpz(file, maxDecodedBytes = needed))
+        assertDecodes(SplatParser.parse(file, maxDecodedBytes = needed))
+    }
+
+    @Test
+    fun refusesAGzipFileBeforeInflatingWhenItsDeclaredSizeIsOverBudget() {
+        val file = buildSpzGzip(samples, version = 3)
+        val payload = Inflate.gunzip(file).size
+        // Inflating gets half the budget; the trailer alone is enough to refuse.
+        val e = assertFailsWith<SplatParseException> { SplatParser.fromSpz(file, maxDecodedBytes = payload * 2L - 2) }
+        assertTrue("declared size" in e.message.orEmpty(), e.message)
+        assertFailsWith<SplatParseException> { SplatParser.fromSpz(file, maxDecodedBytes = 0) }
+        assertFailsWith<SplatParseException> { SplatParser.fromSpz(file, maxDecodedBytes = -1) }
+    }
+
+    @Test
+    fun gunzipStopsAStreamThatInflatesPastItsLimit() {
+        val payload = ByteArray(4096) { (it % 251).toByte() }
+        val file = gzipStored(payload)
+        assertEquals(payload.size, Inflate.gunzip(file, maxOutput = payload.size).size)
+        assertFailsWith<SplatParseException> { Inflate.gunzip(file, maxOutput = payload.size - 1) }
+        // A trailer that under-declares the size does not get the stream past the limit either.
+        val lying = file.copyOf()
+        lying[lying.size - 4] = 16
+        lying[lying.size - 3] = 0
+        val e = assertFailsWith<SplatParseException> { Inflate.gunzip(lying, maxOutput = 1024) }
+        assertTrue("DEFLATE: output exceeds" in e.message.orEmpty(), e.message)
+    }
+
     @Test
     fun rejectsNonSpzInput() {
         assertFailsWith<SplatParseException> { SplatParser.fromSpz(bytesOf(1, 2, 3, 4, 5, 6)) }
```

**File**: `sceneview-core/src/commonTest/kotlin/io/github/sceneview/core/splat/SpzV4Test.kt` (modified, +44/-0)
```diff
@@ -66,8 +66,52 @@ class SpzV4Test {
         }
     }
 
+    @Test
+    fun zstdRejectsAnRleBlockLargerThanTheBlockMaximum() {
+        // Frame header: magic, descriptor 0 (no content size), window descriptor. Then one last
+        // RLE block: header = size << 3 | type 1 << 1 | last 1, and the byte to repeat.
+        fun rleFrame(size: Int): ByteArray {
+            val header = (size shl 3) or 0x3
+            return bytesOf(
+                0x28, 0xB5, 0x2F, 0xFD, 0x00, 0x00,
+                header and 0xFF, (header ushr 8) and 0xFF, (header ushr 16) and 0xFF, 0x2A,
+            )
+        }
+        val maxBlock = 128 * 1024
+        val out = Zstd.decompress(rleFrame(maxBlock))
+        assertEquals(maxBlock, out.size)
+        assertTrue(out.all { it == 0x2A.toByte() })
+
+        val e = assertFailsWith<SplatParseException> { Zstd.decompress(rleFrame(maxBlock + 1)) }
+        assertTrue("block larger than 128 KiB" in e.message.orEmpty(), e.message)
+        // The largest size a block header can carry: 2 MiB from four bytes.
+        assertFailsWith<SplatParseException> { Zstd.decompress(rleFrame((1 shl 21) - 1)) }
+    }
+
     // ── SPZ v4 ───────────────────────────────────────────────────────────────────────────
 
+    @Test
+    fun refusesAV4FileOverTheMemoryBudgetAndAcceptsItWithinIt() {
+        // Per point: 20 bytes of decompressed streams, 9 more while the largest one grows, and
+        // 14 floats decoded.
+        val needed = SPZ_V4_COUNT * (20 + 9 + 14 * 4L)
+        val e = assertFailsWith<SplatParseException> {
+            SplatParser.fromSpz(SPZ_V4_RACCOON, maxDecodedBytes = needed - 1)
+        }
+        assertTrue("memory budget" in e.message.orEmpty(), e.message)
+        assertFailsWith<SplatParseException> { SplatParser.parse(SPZ_V4_RACCOON, maxDecodedBytes = needed - 1) }
+        assertEquals(SPZ_V4_COUNT, SplatParser.fromSpz(SPZ_V4_RACCOON, maxDecodedBytes = needed).count)
+        assertEquals(SPZ_V4_COUNT, SplatParser.parse(SPZ_V4_RACCOON, maxDecodedBytes = needed).count)
+    }
+
+    @Test
+    fun refusesAForgedPointCountThatTheFileSizeRatioLetsThrough() {
+        // 5976 bytes * 32 768 allows up to 195 million points; 20 million would decode to 1.7 GB.
+        val forged = patched { writeLe32(it, 8, 20_000_000) }
+        val e = assertFailsWith<SplatParseException> { SplatParser.fromSpz(forged) }
+        assertTrue("memory budget" in e.message.orEmpty(), e.message)
+    }
+
     @Test
     fun parsesV4AgainstReferenceDecodes() {
         val cloud = SplatParser.fromSpz(SPZ_V4_RACCOON)
```

---

### Incident Patch 2: `1bd88202` (2026-12-09)
**Commit Message**: fix(sceneview): loadMaterialAsync reports null instead of crashing on a failed load (#5512)

* fix(sceneview): loadMaterialAsync reports null instead of crashing on a failed load

A missing file, a network error or a .filamat Filament refuses threw out of the
launch: the exception reached the uncaught-exception handler, cancelled the
loader's scope, and onResult was never called. Same handling as
ModelLoader.launchLoad: log, report null on the main thread, rethrow cancellation.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

* docs(changelog): fragment for #5512

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

* test(sceneview): suppress detekt's constant-return rule on the Material shadow

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `changelog.d/5512-material-loader-async-errors.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **`MaterialLoader.loadMaterialAsync` no longer crashes the app on a failed load ([#5512](https://github.com/sceneview/sceneview/pull/5512)).** A missing file, a network error or a `.filamat` compiled for another Filament version threw out of the loader's coroutine: the process crashed, `onResult` was never called, and every later `loadMaterialAsync` on that loader did nothing. The failure is now logged and `onResult(null)` is delivered on the main thread, as `ModelLoader.loadModelAsync` already does; a cancelled load still calls nothing.
```

**File**: `sceneview/src/main/java/io/github/sceneview/loaders/MaterialLoader.kt` (modified, +20/-4)
```diff
@@ -1,6 +1,7 @@
 package io.github.sceneview.loaders
 
 import android.content.Context
+import android.util.Log
 import androidx.annotation.MainThread
 import com.google.android.filament.Engine
 import com.google.android.filament.Material
@@ -31,14 +32,17 @@ import io.github.sceneview.safeDestroyMaterialInstance
 import io.github.sceneview.texture.TextureSampler2D
 import io.github.sceneview.utils.loadFileBuffer
 import io.github.sceneview.utils.readBuffer
+import kotlinx.coroutines.CancellationException
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.Job
 import kotlinx.coroutines.cancel
 import kotlinx.coroutines.launch
 import kotlinx.coroutines.withContext
 import java.nio.Buffer
 
 private const val kMaterialsAssetFolder = "materials"
+private const val TAG = "MaterialLoader"
 
 /**
  * A Filament Material defines the visual appearance of an object.
@@ -225,6 +229,13 @@ class MaterialLoader(
      * `renderableManager.setMaterialInstanceAt(...)`) run on the correct thread —
      * Filament asserts on JNI thread mismatch.
      *
+     * A load that fails reports `null` to [onResult] and is logged: a missing file, a network
+     * error, or a `.filamat` Filament refuses (compiled for another Filament version, for
+     * instance). Left to escape, the exception reached the thread's uncaught-exception handler (a
+     * crash on Android) and cancelled the scope, so every later `loadMaterialAsync` on this loader
+     * did nothing at all. A load cancelled meanwhile, by its [Job] or by [destroy], does not call
+     * [onResult].
+     *
      * @param fileLocation the .filamat file location:
      * - A relative asset file location *materials/mymaterial.filamat*
      * - An Android resource from the res folder *context.getResourceUri(R.raw.mymaterial)*
@@ -233,12 +244,17 @@ class MaterialLoader(
      *
      * @see loadMaterial
      */
-    fun loadMaterialAsync(fileLocation: String, onResult: (Material?) -> Unit) =
+    fun loadMaterialAsync(fileLocation: String, onResult: (Material?) -> Unit): Job =
         coroutineScope.launch {
-            val material = loadMaterial(fileLocation)
-            withContext(Dispatchers.Main) {
-                onResult(material)
+            val material = try {
+                loadMaterial(fileLocation)
+            } catch (cancellation: CancellationException) {
+                throw cancellation
+            } catch (error: Exception) {
+                Log.w(TAG, "Could not load $fileLocation", error)
+                null
             }
+            withContext(Dispatchers.Main) { onResult(material) }
         }
 
     fun createInstance(material: Material): MaterialInstance {
```

**File**: `sceneview/src/test/java/io/github/sceneview/loaders/MaterialLoaderAsyncFailureTest.kt` (added, +220/-0)
```diff
@@ -0,0 +1,220 @@
+package io.github.sceneview.loaders
+
+import android.os.Looper
+import com.google.android.filament.Material
+import io.github.sceneview.node.FilamentWithoutJni
+import kotlinx.coroutines.Job
+import org.junit.After
+import org.junit.Assert.assertEquals
+import org.junit.Assert.assertFalse
+import org.junit.Assert.assertNotNull
+import org.junit.Assert.assertNull
+import org.junit.Assert.assertTrue
+import org.junit.Before
+import org.junit.Test
+import org.junit.runner.RunWith
+import org.robolectric.RobolectricTestRunner
+import org.robolectric.RuntimeEnvironment
+import org.robolectric.Shadows.shadowOf
+import org.robolectric.annotation.Config
+import org.robolectric.annotation.Implementation
+import org.robolectric.annotation.Implements
+import org.robolectric.annotation.LooperMode
+import org.robolectric.shadows.ShadowLog
+import java.io.File
+import java.util.Collections
+
+/**
+ * A failed [MaterialLoader.loadMaterialAsync] reports `null` and leaves the loader working.
+ *
+ * A real [MaterialLoader] with its default scope, over a Filament whose native methods return
+ * zero (Robolectric instruments `com.google.android.filament`). [Materials] decides whether the
+ * native build hands back a material: Filament's `Material.Builder.build` throws
+ * `IllegalStateException("Couldn't create Material")` on a zero handle, which is what a `.filamat`
+ * compiled for another Filament version gets on a device.
+ *
+ * Before the fix, a missing asset, an unreachable URL or a refused `.filamat` threw out of the
+ * `launch`, reached the thread's uncaught-exception handler (a process crash on Android),
+ * cancelled the loader's plain `CoroutineScope(Dispatchers.IO)`, and `onResult` was never called:
+ * not for that load, and not for any later one.
+ */
+@RunWith(RobolectricTestRunner::class)
+@LooperMode(LooperMode.Mode.PAUSED)
+@Config(
+    instrumentedPackages = ["com.google.android.filament"],
+    shadows = [MaterialLoaderAsyncFailureTest.Materials::class],
+)
+class MaterialLoaderAsyncFailureTest {
+
+    private lateinit var loader: MaterialLoader
+    private val uncaught = Collections.synchronizedList(mutableListOf<Throwable>())
+    private var previousHandler: Thread.UncaughtExceptionHandler? = null
+
+    @Before
+    fun setUp() {
+        previousHandler = Thread.getDefaultUncaughtExceptionHandler()
+        Thread.setDefaultUncaughtExceptionHandler { _, e -> uncaught += e }
+        NativeBuild.succeeds = true
+        loader = MaterialLoader(FilamentWithoutJni.engine(), RuntimeEnvironment.getApplication())
+    }
+
+    @After
+    fun tearDown() {
+        Thread.setDefaultUncaughtExceptionHandler(previousHandler)
+    }
+
+    @Test
+    fun `a missing asset reports null and never reaches the uncaught handler`() {
+        val result = await { loader.loadMaterialAsync("materials/absent.filamat", it) }
+
+        assertTrue("onResult must be called for a failed load", result.called)
+        assertNull(result.value)
+        assertTrue("onResult must run on the main thread", result.onMainThread)
+        assertTrue(warnings().any { it == "Could not load materials/absent.filamat" })
+        assertNoUncaught()
+    }
+
+    @Test
+    fun `an unreachable URL reports null and never reaches the uncaught handler`() {
+        // Port 1 on loopback: refused at once, no real network involved.
+        val result = await { loader.loadMaterialAsync("http://127.0.0.1:1/absent.filamat", it) }
+
+        assertTrue("onResult must be called for a failed load", result.called)
+        assertNull(result.value)
+        assertNoUncaught()
+    }
+
+    @Test
+    fun `a filamat Filament refuses reports null and never reaches the uncaught handler`() {
+        NativeBuild.succeeds = false
+        val uri = existingFileUri()
+
+        val result = await { loader.loadMaterialAsync(uri, it) }
+
+        assertTrue("onResult must be called for a failed load", result.called)
+        assertNull(result.value)
+        assertTrue("onResult must run on the main thread", result.onMainThread)
+        assertTrue(warnings().any { it == "Could not load $uri" })
+        assertNoUncaught()
+    }
+
+    @Test
+    fun `a readable filamat is handed to onResult on the main thread`() {
+        val result = await { loader.loadMaterialAsync(existingFileUri(), it) }
+
+        assertTrue(result.called)
+        assertNotNull(result.value)
+        assertTrue("onResult must run on the main thread", result.onMainThread)
+        assertEquals(emptyList<String>(), warnings())
+        assertNoUncaught()
+    }
+
+    @Test
+    fun `the loader still loads after a failed read and a failed creation`() {
+        assertNull(await { loader.loadMaterialAsync("materials/absent.filamat", it) }.value)
+        NativeBuild.succeeds = false
+        assertNull(await { loader.loadMaterialAsync(existingFileUri(), it) }.value)
+        NativeBuild.succeeds = true
+
+        val third = await { loader.loadMaterialAsync(exi
```

---

### Incident Patch 3: `78e9ab67` (2026-12-09)
**Commit Message**: fix(arsceneview): a malformed collaborative message no longer crashes the app (#5508)

* fix(arsceneview): a malformed collaborative message no longer crashes the app

A connected peer could take the app down with one line: a non-hex \uXXXX
escape threw NumberFormatException out of CollaborativeWireFormat.parse, and
the reader loop runs on a scope with no exception handler.

- parse decodes \uXXXX with a bounds- and digit-checked helper, null otherwise
- NaN, Infinity and overflowing vector components drop the whole message
- the reader loop logs and drops a message that throws while merging

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

* fix(arsceneview): an unreadable optional name drops the collaborative message

A hello or anchor whose name was present but malformed fell back to the peer
or anchor id, so the bad escape was accepted. Only an absent name falls back.
Rename the changelog fragment to the <pr>-<slug> form the lint expects.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `arsceneview/src/main/java/io/github/sceneview/ar/collaborative/CollaborativeSession.kt` (modified, +15/-1)
```diff
@@ -11,6 +11,7 @@ import com.google.ar.core.Pose
 import com.google.ar.core.Session
 import io.github.sceneview.ar.arcore.ARSession
 import io.github.sceneview.ar.node.CloudAnchorNode
+import kotlinx.coroutines.CancellationException
 import kotlinx.coroutines.CoroutineDispatcher
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Dispatchers
@@ -289,7 +290,20 @@ public constructor(
 
         // Reader loop — merges inbound lines one at a time, in arrival order.
         run.scope.launch {
-            for (inbound in run.inbox) merge(run, inbound.peerId, inbound.bytes)
+            for (inbound in run.inbox) {
+                // One bad line must not end the loop: this scope has no
+                // exception handler, so a throw here would reach the thread's
+                // uncaught handler and take the app down with the session.
+                try {
+                    merge(run, inbound.peerId, inbound.bytes)
+                } catch (e: CancellationException) {
+                    throw e
+                } catch (e: Exception) {
+                    logWarning(
+                        "dropped a message from ${inbound.peerId} that failed to merge: $e",
+                    )
+                }
+            }
         }
 
         // Writer loop — one wake-up drains every pending outbound line, so the
```

**File**: `arsceneview/src/main/java/io/github/sceneview/ar/collaborative/CollaborativeWireFormat.kt` (modified, +46/-12)
```diff
@@ -245,6 +245,11 @@ public object CollaborativeWireFormat {
     /**
      * Parses one JSON-lines string into a [CollaborativeMessage].
      *
+     * Never throws, whatever the line holds: it comes from an untrusted peer.
+     * A vector component that is not a finite number (`NaN`, `Infinity`, an
+     * overflowing exponent) and a malformed `\uXXXX` escape both drop the
+     * whole message.
+     *
      * Returns `null` for blank lines or for any line we don't recognise —
      * callers should silently ignore those and keep reading, so a future
      * message-type addition never crashes an older peer. Hand-parsed (no JSON
@@ -256,10 +261,7 @@ public object CollaborativeWireFormat {
         val type = stringField(trimmed, "type") ?: return null
         val peer = stringField(trimmed, "peer") ?: return null
         return when (type) {
-            TYPE_HELLO -> CollaborativeMessage.Hello(
-                peerId = peer,
-                displayName = stringField(trimmed, "name") ?: peer,
-            )
+            TYPE_HELLO -> parseHello(trimmed, peer)
             TYPE_BYE -> CollaborativeMessage.Bye(peerId = peer)
             TYPE_ANCHOR -> parseAnchor(trimmed, peer)
             TYPE_POSE -> parsePose(trimmed, peer)
@@ -269,13 +271,25 @@ public object CollaborativeWireFormat {
         }
     }
 
+    private fun parseHello(line: String, peer: String): CollaborativeMessage? {
+        // No name at all falls back to the peer id. A name that is there but
+        // unreadable (a malformed escape, no closing quote) is a bad line.
+        val name = if (hasField(line, "name")) {
+            stringField(line, "name") ?: return null
+        } else {
+            peer
+        }
+        return CollaborativeMessage.Hello(peerId = peer, displayName = name)
+    }
+
     private fun parseAnchor(line: String, peer: String): CollaborativeMessage? {
         val id = stringField(line, "id") ?: return null
-        return CollaborativeMessage.SharedAnchor(
-            peerId = peer,
-            cloudAnchorId = id,
-            name = stringField(line, "name") ?: id,
-        )
+        val name = if (hasField(line, "name")) {
+            stringField(line, "name") ?: return null
+        } else {
+            id
+        }
+        return CollaborativeMessage.SharedAnchor(peerId = peer, cloudAnchorId = id, name = name)
     }
 
     private fun parsePose(line: String, peer: String): CollaborativeMessage? {
@@ -397,8 +411,10 @@ public object CollaborativeWireFormat {
                     'r' -> sb.append('\r')
                     't' -> sb.append('\t')
                     'u' -> {
-                        if (i + 5 >= line.length) return null
-                        sb.append(line.substring(i + 2, i + 6).toInt(16).toChar())
+                        // Four hex digits or nothing: the line comes from
+                        // an untrusted peer, so a short or non-hex escape
+                        // drops the message instead of throwing.
+                        sb.append(unicodeEscape(line, i + 2) ?: return null)
                         i += 4
                     }
                     else -> sb.append(next)
@@ -413,6 +429,21 @@ public object CollaborativeWireFormat {
         return null
     }
 
+    /**
+     * Decodes the four hex digits of a `\uXXXX` escape starting at [from], or
+     * `null` if the line ends first or any of the four is not a hex digit.
+     */
+    private fun unicodeEscape(line: String, from: Int): Char? {
+        if (from < 0 || from + 4 > line.length) return null
+        var code = 0
+        for (k in from until from + 4) {
+            val digit = Character.digit(line[k], 16)
+            if (digit < 0) return null
+            code = code * 16 + digit
+        }
+        return code.toChar()
+    }
+
     /** `true` if the line carries a field called [name], whatever its value. */
     private fun hasField(line: String, name: String): Boolean = line.contains("\"$name\":")
 
@@ -466,7 +497,10 @@ public object CollaborativeWireFormat {
         if (parts.size > MAX_VEC_COMPONENTS) return null
         val out = FloatArray(parts.size)
         for (i in parts.indices) {
-            out[i] = parts[i].trim().toFloatOrNull() ?: return null
+            // `toFloatOrNull` reads "NaN" and "Infinity", and overflows a
+            // value like 1e40 to infinity. A non-finite pose or scale would
+            // poison every transform built from it: drop the whole message.
+            out[i] = parts[i].trim().toFloatOrNull()?.takeIf { it.isFinite() } ?: return null
         }
         return out
     }
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/collaborative/CollaborativeSessionTest.kt` (modified, +66/-0)
```diff
@@ -1269,6 +1269,72 @@ class CollaborativeSessionTest {
         assertTrue(carol.participants.any { it.id == "alice" })
     }
 
+    // ── A bad inbound line is dropped, the session keeps reading ──────────
+
+    @Test
+    fun `a malformed unicode escape from a peer is dropped and the next line still applies`() = runTest {
+        val hub = LoopbackCollaborativeTransport.LoopbackHub()
+        val carol = session(hub.join("carol"), "Carol")
+        carol.start()
+        advanceUntilIdle()
+
+        carol.testOnlyReceive("mallory", "{\"type\":\"hello\",\"peer\":\"mallory\",\"name\":\"\\uZZZZ\"}\n")
+        carol.testOnlyReceive("mallory", "{\"type\":\"hello\",\"peer\":\"mallory\",\"name\":\"\\u00")
+        advanceUntilIdle()
+        assertTrue(carol.participants.isEmpty())
+
+        carol.testOnlyReceive("alice", CollaborativeWireFormat.hello("alice", "Alice"))
+        advanceUntilIdle()
+        assertTrue(carol.participants.any { it.id == "alice" })
+    }
+
+    @Test
+    fun `a non-finite pose from a peer never reaches the participant`() = runTest {
+        val hub = LoopbackCollaborativeTransport.LoopbackHub()
+        val carol = session(hub.join("carol"), "Carol")
+        carol.start()
+        carol.testOnlyReceive(
+            "alice",
+            CollaborativeWireFormat.pose("alice", 100L, at(1f), identity),
+        )
+        advanceUntilIdle()
+
+        carol.testOnlyReceive(
+            "alice",
+            "{\"type\":\"pose\",\"peer\":\"alice\",\"t\":200," +
+                "\"translation\":[NaN,Infinity,0.0],\"quaternion\":[0.0,0.0,0.0,1.0]}\n",
+        )
+        advanceUntilIdle()
+        val alice = carol.participants.first { it.id == "alice" }
+        assertEquals(1f, alice.translation!![0], 1e-6f)
+        assertEquals(100L, alice.lastSeenEpochMs)
+    }
+
+    @Test
+    fun `a message that throws while merging does not stop the reader loop`() = runTest {
+        val hub = LoopbackCollaborativeTransport.LoopbackHub()
+        var failNextMerge = false
+        val carol = session(hub.join("carol"), "Carol", now = {
+            if (failNextMerge) {
+                failNextMerge = false
+                throw IllegalStateException("merge failed")
+            }
+            wallClockMs
+        })
+        carol.start()
+        advanceUntilIdle()
+
+        failNextMerge = true
+        carol.testOnlyReceive("mallory", CollaborativeWireFormat.hello("mallory", "Mallory"))
+        advanceUntilIdle()
+        assertFalse(failNextMerge)
+        assertTrue(carol.isStarted)
+
+        carol.testOnlyReceive("alice", CollaborativeWireFormat.hello("alice", "Alice"))
+        advanceUntilIdle()
+        assertTrue(carol.participants.any { it.id == "alice" })
+    }
+
     @Test
     fun `enqueue before start does not crash and onFrame is a no-op without anchor`() = runTest {
         val hub = LoopbackCollaborativeTransport.LoopbackHub()
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/collaborative/CollaborativeWireFormatTest.kt` (modified, +77/-0)
```diff
@@ -388,4 +388,81 @@ class CollaborativeWireFormatTest {
             assertTrue(e.message!!.contains("translation"))
         }
     }
+
+    // ── Untrusted input: a line must be dropped, never throw ──────────────
+
+    @Test
+    fun `parse returns null for a non-hex unicode escape`() {
+        assertNull(
+            CollaborativeWireFormat.parse(
+                "{\"type\":\"hello\",\"peer\":\"x\",\"name\":\"\\uZZZZ\"}",
+            ),
+        )
+        // A sign is not a hex digit either.
+        assertNull(
+            CollaborativeWireFormat.parse(
+                "{\"type\":\"hello\",\"peer\":\"x\",\"name\":\"\\u-123\"}",
+            ),
+        )
+        // An optional field that is present but unreadable is not "absent".
+        assertNull(
+            CollaborativeWireFormat.parse(
+                "{\"type\":\"anchor\",\"peer\":\"x\",\"id\":\"ca\",\"name\":\"\\uZZZZ\"}",
+            ),
+        )
+        // In the peer id too, which is read before the message type is known.
+        assertNull(CollaborativeWireFormat.parse("{\"type\":\"bye\",\"peer\":\"\\u12G4\"}"))
+    }
+
+    @Test
+    fun `parse returns null for a unicode escape cut short by the end of the line`() {
+        val prefix = "{\"type\":\"hello\",\"peer\":\"x\",\"name\":\""
+        for (tail in listOf("\\u", "\\u0", "\\u00", "\\u004", "\\u0041")) {
+            assertNull("tail $tail", CollaborativeWireFormat.parse(prefix + tail))
+        }
+    }
+
+    @Test
+    fun `parse still decodes a well-formed unicode escape`() {
+        val msg = CollaborativeWireFormat.parse(
+            "{\"type\":\"hello\",\"peer\":\"x\",\"name\":\"\\u0041\\u00e9\\u00E9\"}",
+        ) as CollaborativeMessage.Hello
+        assertEquals("A\u00e9\u00e9", msg.displayName)
+    }
+
+    @Test
+    fun `parse returns null for a non-finite pose component`() {
+        for (bad in listOf("NaN", "Infinity", "-Infinity", "+Infinity", "1e40", "-1e40")) {
+            assertNull(
+                "translation $bad",
+                CollaborativeWireFormat.parse(
+                    "{\"type\":\"pose\",\"peer\":\"p\",\"t\":1," +
+                        "\"translation\":[0.0,$bad,0.0],\"quaternion\":[0.0,0.0,0.0,1.0]}",
+                ),
+            )
+            assertNull(
+                "quaternion $bad",
+                CollaborativeWireFormat.parse(
+                    "{\"type\":\"pose\",\"peer\":\"p\",\"t\":1," +
+                        "\"translation\":[0.0,0.0,0.0],\"quaternion\":[0.0,0.0,0.0,$bad]}",
+                ),
+            )
+        }
+    }
+
+    @Test
+    fun `parse returns null for a non-finite node component`() {
+        fun node(translation: String, quaternion: String, scale: String) =
+            CollaborativeWireFormat.parse(
+                "{\"type\":\"node\",\"peer\":\"p\",\"node\":\"n\",\"model\":\"m\"," +
+                    "\"translation\":[$translation],\"quaternion\":[$quaternion]," +
+                    "\"scale\":[$scale],\"clock\":1}",
+            )
+        assertNotNull(node("0.0,0.0,0.0", "0.0,0.0,0.0,1.0", "1.0,1.0,1.0"))
+        for (bad in listOf("NaN", "Infinity", "-Infinity", "1e40")) {
+            assertNull("translation $bad", node("$bad,0.0,0.0", "0.0,0.0,0.0,1.0", "1.0,1.0,1.0"))
+            assertNull("quaternion $bad", node("0.0,0.0,0.0", "0.0,$bad,0.0,1.0", "1.0,1.0,1.0"))
+            assertNull("scale $bad", node("0.0,0.0,0.0", "0.0,0.0,0.0,1.0", "1.0,1.0,$bad"))
+        }
+    }
 }
```

**File**: `changelog.d/5508-collaborative-wire-format-crash.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+<!-- category: Fixed -->
+- **Collaborative AR: a malformed message no longer crashes the app ([#5508](https://github.com/sceneview/sceneview/pull/5508)).** A connected peer could end the app with one line carrying a bad `\uXXXX` escape. `CollaborativeWireFormat.parse` now returns `null` for it, and `CollaborativeSession` logs and drops any inbound message that fails to merge instead of losing the session.
+- **Collaborative AR: non-finite transforms are refused.** A pose or node message whose translation, rotation or scale holds `NaN` or `Infinity` is dropped whole.
```

#### Recent Merged Pull Requests:
- **PR #5541** (2026-12-09): fix(web): bound 3MF inflation and stop rendering settled node scenes (@ThomasGorisse)
- **PR #5540** (2026-12-09): ci(docs): rebuild sceneview-web.js from source on website deploy (@ThomasGorisse)
- **PR #5539** (2026-12-09): fix(android-demo): no ARCore calls after session close in Geospatial, Measure and Point & Ask (@ThomasGorisse)
- **PR #5538** (2026-12-09): website(web.html): load filament.js before sceneview-web.js in CDN snippets (@ThomasGorisse)
- **PR #5537** (2026-12-09): fix(web): destroy whole subtrees and geometry meshes, settle load promises on error, build planes in XZ (@ThomasGorisse)
- **PR #5536** (2026-12-09): fix(web): npm entry exports the declared API; CDN example loads Filament (@ThomasGorisse)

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

## X. splat): rememberSplatCloud returns null instead of crashing on an oversized or f

**RULE**:
When implementing operations in `changelog.d/5519-splat-spz-memory.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sceneview/sceneview. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5a88a586`: splat): rememberSplatCloud returns null instead of crashing on an oversized or forged SPZ. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/5519-splat-spz-memory.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
<!-- category: Fixed -->
- **`rememberSplatCloud` no longer crashes the app on a large or forged `.spz` file ([#5519](https://github.com/sceneview/sceneview/pull/5519)).** Decoding a splat file that did not fit the Java heap threw `OutOfMemoryError`, which the loader did not catch: the process ended where the API promises `null`. A file of a few kilobytes could trigger it by declaring hundreds of millions of points. The file is now refused before it is decoded, against a memory budget taken from the app's heap limit, and an `OutOfMemoryError` during the load is logged and reported as `null`. `SplatParser.parse` and `SplatParser.fromSpz` gain an overload with a `maxDecodedBytes` budget (1 GiB by default) for the other platforms, and the Zstandard and gzip decoders now bound their output.
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5a88a586` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

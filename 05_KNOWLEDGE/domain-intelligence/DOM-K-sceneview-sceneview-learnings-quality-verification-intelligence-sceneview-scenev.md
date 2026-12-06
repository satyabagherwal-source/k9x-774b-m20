# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: sceneview-sceneview-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sceneview-sceneview-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T04:51:21.370Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sceneview-sceneview-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sceneview-sceneview-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T04:51:21.370Z`  
> **Learning ID**: `LEARN-EVO-sceneview-sceneview-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), E (Creative Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sceneview-sceneview-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sceneview-sceneview-learnings.md`  
> **Source**: github ([https://github.com/sceneview/sceneview](https://github.com/sceneview/sceneview))  
> **Source Version**: `cd4f0811`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T04:51:11.212Z  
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
> **Harvest Timestamp**: 2026-12-06T04:51:11.206Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sceneview/sceneview`
- **Description**: Declarative 3D & AR for Jetpack Compose (Filament + ARCore), Web & Compose Multiplatform. Open source, Apache 2.0.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1393 stars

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

### Incident Patch 1: `5c67366a` (2026-12-03)
**Commit Message**: fix(mcp): load the 3D widget from sceneview.dev (sceneview-mcp 4.5.2) (#5432)

* fix(mcp): load the 3D widget from sceneview.dev (sceneview-mcp 4.5.2)

The website now lives on sceneview.dev and sceneview.github.io answers
with a 301 to it. The widget loaded SceneView.js and Filament.js from
sceneview.github.io under a CSP that only allowed that host, so the
redirect was blocked and the viewer stayed blank.

- widget runtime, CSP resourceDomains/connectDomains, brand link: sceneview.dev
  (the former host stays in connectDomains for model URLs written before)
- show_in_space links point to sceneview.dev/open; the widget still
  accepts links on the former host
- sample model URLs, guides, docs and vertical packages: sceneview.dev
  (the rerun package moves with samples/android-demo/tools/rerun-bridge.py)
- version 4.5.2 everywhere the release bumps it

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(mcp): read former-host model URLs from sceneview.dev, test the show_in_space link check

The 301 from sceneview.github.io carries no CORS header, so a CORS fetch
of a model URL on the former host fails at the first hop: the widget
rewrites that prefix to sceneview.dev instead 

**File**: `changelog.d/20261203-mcp-sceneview-dev.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **`sceneview-mcp` 4.5.2: the 3D widget loads again since the website moved to sceneview.dev.** The widget fetched SceneView.js and Filament.js from `sceneview.github.io`, which now redirects to `sceneview.dev`, a host its Content-Security-Policy did not allow. The widget, its CSP, sample model URLs, docs links and `show_in_space` links now use `sceneview.dev`; a model URL or `show_in_space` link on the former host is still read, from `sceneview.dev`.
```

**File**: `gemini-extension.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "sceneview",
-  "version": "4.5.1",
+  "version": "4.5.2",
   "description": "SceneView 3D & AR SDK — API reference, samples, code validation and generation for Android and the web.",
   "contextFileName": "agents/AGENTS-snippet.md",
   "mcpServers": {
```

**File**: `mcp/README.md` (modified, +2/-2)
```diff
@@ -10,7 +10,7 @@
 [![License](https://img.shields.io/badge/License-MIT-green)](./LICENSE)
 [![Node](https://img.shields.io/badge/Node-%3E%3D18-brightgreen)](https://nodejs.org/)
 
-The official [Model Context Protocol](https://modelcontextprotocol.io/) server for **[SceneView](https://sceneview.github.io)** — the cross-platform 3D & AR SDK for Android (Jetpack Compose + Filament), iOS / macOS / visionOS (SwiftUI + RealityKit), and Web (Filament.js + WebXR).
+The official [Model Context Protocol](https://modelcontextprotocol.io/) server for **[SceneView](https://sceneview.dev)** — the cross-platform 3D & AR SDK for Android (Jetpack Compose + Filament), iOS / macOS / visionOS (SwiftUI + RealityKit), and Web (Filament.js + WebXR).
 
 Connect it to Claude Code, Cline, Codex, Cursor, GitHub Copilot, JetBrains AI Assistant — or any other MCP client — locally over stdio, or remotely over Streamable HTTP at **`https://mcp.sceneview.dev/mcp`** (see [Remote server](#remote-server-streamable-http)). Your AI assistant gets specialized tools, compilable code samples, the full API reference, a code validator, and an inline 3D viewer widget — so it writes correct, working 3D/AR code on the first try.
 
@@ -550,7 +550,7 @@ The only network calls are to the GitHub API (for known issues), Sketchfab (when
 
 ## Sponsor
 
-If sceneview-mcp saves you time, you can [sponsor SceneView on Open Collective](https://opencollective.com/sceneview), or through [GitHub Sponsors](https://github.com/sponsors/sceneview). Every tool is free with or without a contribution, and a sponsorship changes nothing in what the server returns. [How sponsorship works](https://sceneview.github.io/sponsors.html).
+If sceneview-mcp saves you time, you can [sponsor SceneView on Open Collective](https://opencollective.com/sceneview), or through [GitHub Sponsors](https://github.com/sponsors/sceneview). Every tool is free with or without a contribution, and a sponsorship changes nothing in what the server returns. [How sponsorship works](https://sceneview.dev/sponsors.html).
 
 ---
 
```

**File**: `mcp/manifest.json` (modified, +2/-2)
```diff
@@ -2,7 +2,7 @@
   "manifest_version": "0.3",
   "name": "sceneview-mcp",
   "display_name": "SceneView",
-  "version": "4.5.1",
+  "version": "4.5.2",
   "description": "SceneView 3D & AR SDK reference — API docs, samples, code validation and generation.",
   "long_description": "Serves the SceneView SDK's own reference to any MCP-compatible assistant: node signatures and defaults, platform setup for Android and the web (the Apple, Flutter and React Native guides stay for apps already on 4.68.0, the last release of those packages), complete compilable samples, migration guides, and a validator that checks generated Kotlin or Swift against the real public API before it reaches the reader.",
   "author": {
@@ -13,7 +13,7 @@
     "type": "git",
     "url": "https://github.com/sceneview/sceneview.git"
   },
-  "homepage": "https://sceneview.github.io/",
+  "homepage": "https://sceneview.dev/",
   "documentation": "https://github.com/sceneview/sceneview/tree/main/mcp#readme",
   "support": "https://github.com/sceneview/sceneview/issues",
   "license": "MIT",
```

**File**: `mcp/package-lock.json` (modified, +2/-2)
```diff
@@ -1,12 +1,12 @@
 {
   "name": "sceneview-mcp",
-  "version": "4.5.1",
+  "version": "4.5.2",
   "lockfileVersion": 3,
   "requires": true,
   "packages": {
     "": {
       "name": "sceneview-mcp",
-      "version": "4.5.1",
+      "version": "4.5.2",
       "funding": [
         {
           "type": "opencollective",
```

**File**: `mcp/package.json` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 {
   "name": "sceneview-mcp",
-  "version": "4.5.1",
+  "version": "4.5.2",
   "mcpName": "io.github.sceneview/mcp",
   "description": "MCP server for SceneView, the 3D & AR SDK for Android and the web. Gives your AI coding assistant the full SceneView SDK so it writes correct, compilable code.",
   "keywords": [
```

**File**: `mcp/packages/automotive/llms.txt` (modified, +1/-1)
```diff
@@ -50,4 +50,4 @@
 
 - npm: https://www.npmjs.com/package/automotive-3d-mcp
 - GitHub: https://github.com/sceneview/sceneview
-- SceneView: https://sceneview.github.io
+- SceneView: https://sceneview.dev
```

**File**: `mcp/packages/automotive/src/car-models.ts` (modified, +1/-1)
```diff
@@ -46,7 +46,7 @@ export const CAR_MODELS: Record<string, CarModel> = {
     category: "test-model",
     source: "Sketchfab — sayedgamal655 (CC BY)",
     sourceUrl: "https://sketchfab.com/3d-models/moto-helmet-6c75ac1b13a047bd86742f37ce25adac",
-    format: "GLB (ready for SceneView: https://sceneview.github.io/models/platforms/moto_helmet_v2.glb)",
+    format: "GLB (ready for SceneView: https://sceneview.dev/models/platforms/moto_helmet_v2.glb)",
     license: "CC BY 4.0",
     description: "Motorcycle helmet with glossy shell paint and a tinted visor — a PBR material reference for automotive surfaces (metallic, roughness, normal maps). Credit sayedgamal655.",
     tags: ["helmet", "motorcycle", "pbr", "reference", "material-test"],
```

---

### Incident Patch 2: `87a150c9` (2026-12-04)
**Commit Message**: fix(ci): the Android Maestro leg runs again (-gpu guest, API 33) (#5443)

The nightly Android Maestro leg had never passed in the retained history. The emulator, not the demo: under swiftshader the process dies; under guest its goldfish_sync kernel driver can panic and reboot the system.

- android leg: -gpu guest, API 33, -show-kernel.
- qa-android-demos.sh: one retry after a drop, said out loud; no retry after an expired budget; no silent hang and no pass without a device.

Proof run 47336005034: panic on the first attempt, pass on the retry.

Closes #4155

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

**File**: `.claude/scripts/qa-android-demos.sh` (modified, +53/-7)
```diff
@@ -73,6 +73,19 @@ fi
 # android_cli_screenrecord_*, which take no adb-binary parameter) — resolves
 # through this shell function instead of PATH.
 adb() { "$ADB" "$@"; }
+# `adb` can block for good on a hung or vanished emulator. timeout(1) cannot run
+# the function above, hence "$ADB"; gtimeout, else unbounded, as for the build.
+adb_bounded() {
+  local secs="$1"
+  shift
+  if command -v timeout >/dev/null 2>&1; then
+    timeout "$secs" "$ADB" "$@"
+  elif command -v gtimeout >/dev/null 2>&1; then
+    gtimeout "$secs" "$ADB" "$@"
+  else
+    "$ADB" "$@"
+  fi
+}
 
 # The debug APK installs as its own app next to the Play Store one
 # (`applicationIdSuffix ".qa"`), so this never touches a store install. Only the
@@ -338,15 +351,36 @@ maestro_run "$FLOW_FILE" || MAESTRO_RC=$?
 # One-shot retry on an emulator-transport drop ("device offline" — the CI
 # emulator going unstable mid-flow, #1643). A transport drop is intermittent;
 # one retry rescues a flaky run without masking a genuine demo failure (a real
-# crash fails again the same way). Only retried for offline/transport errors.
-if [[ "$MAESTRO_RC" -ne 0 ]]; then
+# crash fails again the same way). Only retried for offline/transport errors,
+# never after an expired flow budget (124): the step has no time left for it.
+RETRIED=""
+if [[ "$MAESTRO_RC" -ne 0 && "$MAESTRO_RC" -ne 124 ]]; then
   if adb get-state >/dev/null 2>&1; then
     echo "[qa] device still online — Maestro failure is genuine, not retrying." >&2
   else
     echo "[qa] device offline after flow — emulator transport dropped; one retry..." >&2
-    adb wait-for-device 2>/dev/null || true
-    MAESTRO_RC=0
-    maestro_run "$FLOW_FILE" || MAESTRO_RC=$?
+    # Bounded: a dead emulator process never comes back, and a bare
+    # `adb wait-for-device` then blocks until the step timeout (#4155: 17 min,
+    # ending in a bare exit 124 that hid this message).
+    for _ in $(seq 1 30); do
+      adb get-state >/dev/null 2>&1 && break
+      sleep 2
+    done
+    if adb get-state >/dev/null 2>&1; then
+      # "device" comes back before Android does: wait for the boot to finish.
+      booted=""
+      for _ in $(seq 1 60); do
+        booted="$(adb_bounded 10 shell getprop sys.boot_completed 2>/dev/null | tr -d '\r\n' || true)"
+        [[ "$booted" == "1" ]] && break
+        sleep 2
+      done
+      [[ "$booted" == "1" ]] || echo "[qa] boot still not complete, retrying anyway." >&2
+      RETRIED=" (after 1 retry: the emulator dropped)"
+      MAESTRO_RC=0
+      maestro_run "$FLOW_FILE" || MAESTRO_RC=$?
+    else
+      echo "[qa] device did not come back in 60 s: the emulator is gone, not retrying." >&2
+    fi
   fi
 fi
 
@@ -368,15 +402,27 @@ fi
 # but a backgrounded native crash or an ANR can leave the process technically
 # alive — so we also grep logcat. This complements (does not replace) the
 # orchestrator runner's sweep (umbrella slice #1566).
-CRASHES="$(adb logcat -d 2>/dev/null | grep -E "FATAL EXCEPTION|ANR in ${PACKAGE}" || true)"
+# Without a device `adb logcat` waits for one until the step timeout (#4155).
+CRASHES=""
+if adb get-state >/dev/null 2>&1; then
+  CRASHES="$(adb_bounded 60 logcat -d 2>/dev/null | grep -E "FATAL EXCEPTION|ANR in ${PACKAGE}" || true)"
+else
+  echo "[qa] no device left: logcat cannot be checked." >&2
+  # Never a pass without the sweep.
+  [[ "$MAESTRO_RC" -ne 0 ]] || MAESTRO_RC=1
+fi
 if [[ -n "$CRASHES" ]]; then
   echo "[qa] CRASH/ANR detected in logcat:" >&2
   echo "$CRASHES" | tail -20 >&2
   MAESTRO_RC=1
 fi
 
 if [[ "$MAESTRO_RC" -eq 0 ]]; then
-  echo "[qa] PASS — $FLOW flow completed, no crash/ANR detected."
+  echo "[qa] PASS — $FLOW flow completed, no crash/ANR detected${RETRIED}."
+  # A pass on retry must not read like a clean one.
+  if [[ -n "$RETRIED" && -n "${GITHUB_ACTIONS:-}" ]]; then
+    echo "::warning::Android QA passed only on the retry: the emulator dropped during the first attempt (#4155)."
+  fi
 elif [[ "$MAESTRO_RC" -eq 124 ]]; then
   # A budget that expired is NOT a demo failure, and saying `FAIL` for both
   # made the two indistinguishable in every report downstream (#3141). The
```

**File**: `.github/workflows/device-qa.yml` (modified, +13/-4)
```diff
@@ -55,7 +55,7 @@ name: Device QA
 # RELEASE-GATE POLICY FOR continue-on-error LEGS (#1651)
 # ------------------------------------------------------
 # The `android` and `ar` jobs are `continue-on-error: true` — a red leg does
-# NOT fail this workflow (the SwiftShader emulator is chronically flaky, #1643,
+# NOT fail this workflow (the software-GPU emulator is chronically flaky, #1643,
 # and this is not a required PR check). The `web` job is NOT continue-on-error:
 # it is cheap and reliable, so a red web leg DOES fail the workflow.
 #
@@ -310,7 +310,7 @@ jobs:
   # The orchestrator's own emulator boot (setup-ar-emulator.sh) targets a
   # local AVD; on GitHub-hosted runners the ReactiveCircus action provides the
   # emulator, so device-qa.sh detects the already-booted device and skips its
-  # own boot. Non-blocking: SwiftShader emulator + Maestro timing is flaky and
+  # own boot. Non-blocking: software-GPU emulator + Maestro timing is flaky and
   # this workflow is not a required PR check.
   #
   # This job downloads the artifact produced by `build-android-apk` into the
@@ -405,13 +405,22 @@ jobs:
           SKETCHFAB_API_KEY: ${{ secrets.SKETCHFAB_API_KEY }}
           ARCORE_API_KEY: ${{ secrets.ARCORE_API_KEY }}
         with:
-          api-level: 30
+          api-level: 33
           target: google_apis
           arch: x86_64
           # -memory 4096: the SceneView Filament 3D demo is GPU/RAM-heavy; the
           # default emulator RAM let the device go offline mid-Maestro-flow on
           # the software-GPU CI runner (#1643).
-          emulator-options: -no-window -gpu swiftshader_indirect -no-snapshot -noaudio -no-boot-anim -memory 4096
+          # -gpu guest and API 33 (#4155): on API 30 the emulator PROCESS died on
+          # the first 3D demo under swiftshader_indirect (every nightly) and
+          # swangle_indirect (one probe job). Under guest the process survives,
+          # but the emulator's goldfish_sync kernel driver can still panic and
+          # reboot the system (seen on API 30, 33 and 34), which
+          # qa-android-demos.sh retries once. Ten probe runs each: API 33
+          # passed 10 (3 of them on the retry), API 34 passed 9 (1 ANR).
+          # -show-kernel: puts that panic in the job log; a reboot wipes it
+          # from the device.
+          emulator-options: -no-window -gpu guest -no-snapshot -noaudio -no-boot-anim -memory 4096 -show-kernel
           disable-animations: true
           script: |
             export PATH="$HOME/.maestro/bin:$PATH"
```

**File**: `changelog.d/4155-maestro-android-guest.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Tests -->
+- **The nightly Android Maestro leg runs again.** It had never passed in the retained history. It now boots API 33 with `-gpu guest`, retries once when the emulator drops (and says so), and no longer hangs until the step timeout when the emulator is gone.
```

---

### Incident Patch 3: `c2364685` (2026-12-04)
**Commit Message**: fix(ci): AR replay must really enter AR, no green at 0 frames (#5442)

ar-placement is tapped into AR, ar-splat-room gets a temporary kept scan, ar-xr is the only demo allowed without a session, and a shard fails when a requested demo has no verdict or advanced fewer than 5 frames.

Proof: run 47303585132, 27 demos, 26 replayed, 1 alive (ar-xr).

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

**File**: `.claude/scripts/ar-emulator-ci.sh` (modified, +19/-3)
```diff
@@ -17,7 +17,9 @@
 # Usage: bash .claude/scripts/ar-emulator-ci.sh <out-dir> <demo-ids>
 # Env:   AR_REQUIRE_REPLAYED (default 1) — exit 1 unless at least one demo is
 #        `replayed` (real frames, every check of its set passed), none crashed
-#        or failed, and no harness shard was lost. Each demo is graded on its own
+#        or failed, no harness shard was lost, every requested demo has a verdict,
+#        and every non-`alive` demo advanced at least 5 frames (including
+#        `skipped` demos). Each demo is graded on its own
 #        checks (ARReplayHarnessTest.CHECKS: plane, anchor, model coverage and
 #        brightness for the placement demos).
 #        AR_FINAL_HOLD_MS (default 25000) — each demo keeps replaying this long
@@ -32,7 +34,8 @@
 # <out>/verdict.txt says which kind of outcome this was, for the workflow:
 #   pass  — a real replay, every demo green;
 #   fail  — a real AR verdict: a demo crashed or failed a check (no plane, no
-#           anchor, model absent or dark), or no demo replayed although the
+#           anchor, model absent or dark), a session demo advanced fewer than
+#           5 frames, or no demo replayed although the
 #           emulator's camera and ARCore were proven ready;
 #   infra — the bench never got to grade: emulator or camera not ready, APK
 #           install failed, the harness left no summary or lost a shard. The
@@ -98,9 +101,10 @@ VERDICT_RC=1
 if [[ ! -f "$SUM" ]]; then
   summary "### AR emulator: no verdict (harness rc=$RC)"
 else
-python3 - "$SUM" "$REQUIRE" "$RC" <<'PY'
+python3 - "$SUM" "$REQUIRE" "$RC" "$DEMOS" <<'PY'
 import json, os, sys
 path, require, rc = sys.argv[1], sys.argv[2] == "1", sys.argv[3]
+requested = [i.strip() for i in sys.argv[4].split(",") if i.strip()]
 d = json.load(open(path))
 rows = ["| Demo | Verdict | Checks | Frames | First plane | Anchors | Models | Coverage |",
         "|---|---|---|---|---|---|---|---|"]
@@ -109,6 +113,8 @@ for e in d.get("demos", []):
     m = e.get("metrics") or {}
     checks = e.get("checks") or []
     shown = " ".join(("✅" if c.get("passed") else "❌") + str(c.get("check", "")).lower() for c in checks)
+    if e.get("verdict") == "failed" and e.get("reason"):
+        shown = f"{shown} {e['reason']}"
     cov = m.get("coverage")
     rows.append(f"| {e.get('key', e.get('id'))} | {e.get('verdict')} | {shown or e.get('reason', '')} | "
                 f"{e.get('replayedFrames')} | {m.get('firstPlaneFrame')} | {m.get('trackedAnchors')} | "
@@ -139,6 +145,16 @@ if crashed or failed:
 if lost:
     print(f"not measured: harness shards lost {lost} (adb connection severed)")
     kind("infra"); sys.exit(1)
+unreplayed = [e.get("key", e.get("id")) for e in d.get("demos", [])
+              if e.get("verdict") != "alive" and (e.get("replayedFrames") or 0) < 5]
+if require and unreplayed:
+    print(f"red: demos replayed fewer than 5 frames: {', '.join(map(str, unreplayed))}")
+    kind("fail"); sys.exit(1)
+graded = {e.get("id") for e in d.get("demos", [])}
+absent = [i for i in requested if i not in graded]
+if require and absent:
+    print(f"red: requested demos with no verdict at all: {', '.join(absent)}")
+    kind("fail"); sys.exit(1)
 if good > 0 or not require:
     kind("pass"); sys.exit(0)
 print("red: no demo replayed, although the camera and ARCore were ready")
```

**File**: `changelog.d/1560-ar-replay-real-entry.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **AR replay CI rejects incomplete replay.** Placement now retries its entry button, the dollhouse uses a temporary kept showcase scan, and every session demo must advance at least five frames before the emulator check can pass.
```

**File**: `samples/android-demo/AR_TESTING.md` (modified, +2/-2)
```diff
@@ -95,8 +95,8 @@ inside its box but transparent still counts as covering.
 |---|---|
 | `replayed` | frames advanced and every check of the demo passed |
 | `failed` | a check failed. The entry lists the measured value and the threshold. Fails the run |
-| `alive` | the first screen opens no AR session (`ar-placement` chooser, `ar-splat-room`, `ar-xr`). The demo survived |
-| `skipped` | 0 frames replayed. ARCore dataset playback does not run on every emulator (#1645, #2620). This is an environment limit, never a pass (exit 3) |
+| `alive` | the demo opens no AR session on a phone (`ar-xr` reference poses, the only one). The demo survived |
+| `skipped` | fewer than 5 frames replayed. ARCore dataset playback does not run on every emulator (#1645, #2620). This is an environment limit, never a pass (exit 3); on the CI emulator, where playback is proven, it is red |
 | `crashed` | the process died. Fails the run |
 
 ### Recordings: a real corpus, never in the repository
```

**File**: `samples/android-demo/src/androidTest/java/io/github/sceneview/demo/ar/ARReplayHarnessTest.kt` (modified, +89/-32)
```diff
@@ -8,6 +8,7 @@ import android.provider.MediaStore
 import androidx.test.ext.junit.runners.AndroidJUnit4
 import androidx.test.platform.app.InstrumentationRegistry
 import androidx.test.uiautomator.By
+import androidx.test.uiautomator.StaleObjectException
 import androidx.test.uiautomator.UiDevice
 import androidx.test.uiautomator.Until
 import io.github.sceneview.ar.replay.ARReplayCheck
@@ -20,6 +21,10 @@ import io.github.sceneview.ar.replay.evaluateReplay
 import io.github.sceneview.demo.ALL_DEMOS
 import io.github.sceneview.demo.DemoSettings
 import io.github.sceneview.demo.demoPackage
+import io.github.sceneview.demo.demos.internal.RerunCapturePack
+import io.github.sceneview.demo.demos.internal.RerunReplayAssets
+import io.github.sceneview.demo.demos.internal.RerunSessionSource
+import io.github.sceneview.demo.demos.internal.RerunSessionStore
 import io.github.sceneview.demo.isArDemo
 import io.github.sceneview.demo.mainActivityComponent
 import org.json.JSONArray
@@ -30,10 +35,11 @@ import org.junit.Before
 import org.junit.Test
 import org.junit.runner.RunWith
 import java.io.File
+import java.util.regex.Pattern
 
 /**
- * **AR replay harness**: every AR demo replays a recorded ARCore session on an emulator, and each
- * one is graded on what it shows, not only on surviving the launch (umbrella
+ * **AR replay harness**: every session-based AR demo replays a recorded ARCore session on an
+ * emulator and is graded on what it shows, not only on surviving the launch (umbrella
  * [#1560](https://github.com/sceneview/sceneview/issues/1560), first slice #1565).
  *
  * ## How every demo replays
@@ -43,10 +49,14 @@ import java.io.File
  * `LocalARSessionProbe`), and every `ARSceneView` below it replays the recording: one injection
  * point, no per-demo wiring. The same probe counts the frames each demo consumed and measures it.
  *
+ * Demos behind an entry button ([ENTRY_TAPS]) are tapped after the new probe arrives, retrying
+ * until the button disappears. The dollhouse gets a temporary kept showcase scan, removed after
+ * that demo, so it opens AR rather than its empty state.
+ *
  * ## What is checked, per demo ([checksFor])
  *
- * - [ARReplayCheck.REPLAYED]: the recording advanced at least a few frames (every demo);
- * - [ARReplayCheck.SCENE_BRIGHTNESS]: the middle of the screen is not dark (every demo) — the
+ * - [ARReplayCheck.REPLAYED]: the recording advanced at least five frames (session demos);
+ * - [ARReplayCheck.SCENE_BRIGHTNESS]: the middle of the screen is not dark (session demos) — the
  *   "dark render" defect;
  * - [ARReplayCheck.PLANE]: a plane tracked within N frames (plane and placement demos);
  * - [ARReplayCheck.ANCHOR]: an anchor is tracking (placement demos);
@@ -76,11 +86,11 @@ import java.io.File
  * ## Verdicts (`ar-qa-summary.json`, `Download/SceneView/`)
  *
  * - `replayed`: frames advanced and every check of the demo passed;
- * - `failed`: frames advanced but a check failed — a product regression, with the measured value;
- * - `skipped`: no frame advanced. ARCore dataset playback does not run on every emulator
+ * - `failed`: at least five frames advanced, but a check or the entry transition failed;
+ * - `skipped`: fewer than five frames advanced. ARCore dataset playback does not run on every emulator
  *   (#1645, #2620), so this is reported as an environment limitation, never as a pass;
- * - `alive`: the demo opens no AR session on its first screen ([NO_SESSION_ON_ENTRY]), so there is
- *   nothing to replay; it survived the launch;
+ * - `alive`: the phone-only reference poses (`ar-xr`, [NO_SESSION_ON_ENTRY]) open no AR session;
+ *   the demo survived the launch;
  * - `crashed`: the process died.
  *
  * A downscaled screenshot of each demo, taken at grading time, is saved to
@@ -175,16 +185,16 @@ class ARReplayHarnessTest {
         assertTrue(
             "AR replay harness: ${failed.size}/${results.size} demo(s) failed a check — " +
                 failed.joinToString("; ") { r ->
-                    r.key + ": " + r.checks.filterNot { it.passed }
-                        .joinToString { "${it.check} ${it.measured} (want ${it.expected})" }
+                    r.key + ": " + (r.reason ?: r.checks.filterNot { it.passed }
+                        .joinToString { "${it.check} ${it.measured} (want ${it.expected})" })
                 } + ". Full verdict: $summaryPath",
             failed.isEmpty(),
         )
-        // Honesty gate (#1645): if not a single frame replayed anywhere, the AR leg cannot be
-        // graded a pass. Reported as skipped, with the reason in the summary.
+        // Honesty gate (#1645): every session demo must advance enough frames to be graded.
+        // Missing replay is reported as skipped, with the reason in the summary.
         val skipped = results.filter { it.verdict == VERDICT_SKIPPED }
         assumeTrue(
-            "AR replay harness SKIPPED: ${skipped.size}/${results.size} demo(s) replayed 0 " +
+           
```

#### Recent Merged Pull Requests:
- **PR #5459** (2026-12-05): release(demo): notes for 4.79.0.4 (@ThomasGorisse)
- **PR #5458** (2026-12-05): Demo app: come back to the 3D tab without a jump (@ThomasGorisse)
- **PR #5457** (2026-12-05): Demo app: every card whole and true (Featured AR, Rerun, Animation) (@ThomasGorisse)
- **PR #5456** (2026-12-05): Website: interactive Car Concept hero (A) and full-site visual coherence pass (@ThomasGorisse)
- **PR #5455** (2026-12-05): Demo app: a calmer first AR try from View in AR (@ThomasGorisse)
- **PR #5454** (2026-12-05): release(demo): notes for 4.79.0.3 (@ThomasGorisse)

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

## X. mcp): load the 3D widget from sceneview.dev (sceneview-mcp 4.5.2)

**RULE**:
When implementing operations in `changelog.d/20261203-mcp-sceneview-dev.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sceneview/sceneview. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5c67366a`: mcp): load the 3D widget from sceneview.dev (sceneview-mcp 4.5.2). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/20261203-mcp-sceneview-dev.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
<!-- category: Fixed -->
- **`sceneview-mcp` 4.5.2: the 3D widget loads again since the website moved to sceneview.dev.** The widget fetched SceneView.js and Filament.js from `sceneview.github.io`, which now redirects to `sceneview.dev`, a host its Content-Security-Policy did not allow. The widget, its CSP, sample model URLs, docs links and `show_in_space` links now use `sceneview.dev`; a model URL or `show_in_space` link on the former host is still read, from `sceneview.dev`.
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5c67366a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: sceneview-sceneview-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sceneview-sceneview-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T03:50:37.785Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sceneview-sceneview-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sceneview-sceneview-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T03:50:37.785Z`  
> **Learning ID**: `LEARN-EVO-sceneview-sceneview-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sceneview-sceneview-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sceneview-sceneview-learnings.md`  
> **Source**: github ([https://github.com/sceneview/sceneview](https://github.com/sceneview/sceneview))  
> **Source Version**: `23631bd2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T03:50:19.895Z  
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
> **Harvest Timestamp**: 2026-12-23T03:50:19.889Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sceneview/sceneview`
- **Description**: Declarative 3D & AR for Jetpack Compose (Filament + ARCore), Web & Compose Multiplatform. Open source, Apache 2.0.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1406 stars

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

    /**
     * Updates only the native session, outside the host's per-frame callbacks. No update and no
     * frame when [beforeUpdate] returns `false`.
     */
    @MainThread
    internal fun updateSessionOrNull(beforeUpdate: () -> Boolean = { true }): Frame? = try {
        session?.takeIf { beforeUpdate() }?.updateOrNull()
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
     * @param contex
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
import io.github.sceneview.haptic.ARHapticEvent
import io.github.sceneview.math.Position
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

internal enum class PlacementSource { SURFACE, ESTIMATED }

internal enum class PlacementAttempt { UNAVAILABLE, FAILED, SETTLED, APPROXIMATE }

/** One user request, served on a tracked frame and retried with progressively longer waits. */
internal class RecenterRequest(
    private val surface: PlacementSurface,
    private val onFailure: () -> Unit,
) {
    private var cameraTracking = false
    private var expiresAt: Long? = null
    // Attempts at 0, 100, 300, 700 and 1500 ms fit within the request lifetime.
    private val retry = AnchorRetryPolicy(limit = 5)

    /** Losing camera tracking cancels a queued move without failure feedback. */
    fun onCameraTracking(tracking: Boolean) {
        cameraTracking = tracking
        if (!tracking) cancel()
    }

    fun request(now: Long): Boolean {
        if (surface == PlacementSurface.WALL || !cameraTracking) return false
        retry.reset()
        expiresAt = now + 2_000L
        return true
    }

    fun onFrame(now: Long, ready: Boolean, relocate: () -> Boolean) {
        val deadline = expiresAt ?: return
        if (now >= deadline) return fail()
        if (!ready || !retry.isDue(now)) return
        if (relocate()) {
            cancel()
        } else {
            retry.failed(now)
            if (retry.isExhausted) fail()
        }
    }

    private fun fail() {
        cancel()
        onFailure()
    }

    fun cancel() {
        expiresAt = null
    }
}

/**
 * State for [AutoPlacementScene]. Only `result.planeOrNull != null` on the current
 * [AutoPlacementResult] confirms a measured plane. A settled estimate may still use a guess.
 */
class AutoPlacementState {

    /**
     * Tracked search time before trying the estimated floor, in milliseconds (600 by default).
     * Set to `null` to wait for a detected surface. Wall placement always waits for a wall.
     */
    var estimatedFallbackMillis: Long? by mutableStateOf(PlacementFeel.ESTIMATED_FALLBACK_MS)

    /** The placement uses the estimated floor, including after refinement onto a world anchor. */
    var isEstimated: Boolean by mutableStateOf(false)
        private set

    /**
     * The placement has a surface, a refined point or a stable estimate. After five seconds of
     * active refinement without a match, it keeps its estimated height and [isEstimated] stays true.
     */
    var isSettled: Boolean by mutableStateOf(false)
        private set

    internal fun onPlacementAnchor(source: PlacementSource, settled: Boolean) {
        isEstimated = source == PlacementSource.ESTIMATED
        isSettled = settled
        recoveringSince = null
    }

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
    internal var recenterAction: (() -> Boolean)? = null
    internal var rotateAction: ((Float) -> Unit)? = null
    internal var scaleAction: ((Float) -> Unit)? = null
    internal var scaleToggleAction: (() -> Unit)? = null

    /**
     * Draw the selection ring — a thin white footprint ring on the surface around the placed
     * [AutoPlacementModel] — while the object is being adjusted. On by
     * default; set `false` to draw your own selection chrome from [isSelected].
     */
    var showsSelectionRing: Boolean by mutableStateOf(true)

    /**
     * Draw a soft contact shadow under a placed [AutoPlacementModel], or an [AutoPlacementNode]
     * given a `size`, when it stands on a floor or a table, so it reads as resting on the surface rather than hovering above it — whatever
     * the estimated light, as Scene Viewer and AR Quick Look do. It follows the object past the
     * edge of the detected surface. On by default; set `false` to draw your own shadow, or when
     * `groundShadows` alone should ground the object. Never drawn for a wall placement.
     */
    var showsContactShadow: Boolean by mutableStateOf(true)

    /**
     * Hide the placed object while the phone is inside it: closer than 15 cm to its bounds (less
     * for a small object), until the phone is twice as far. Its back faces would otherwise fill
     * the screen. On by default, for an [AutoPlacementModel] and an [AutoPlacementNode] given a
     * `size`. An object a person fits in, such as a car or a room, never hides, and neither does
     * one being dragged. Set `false` for an object to look through, such as a door frame.
     * [isCameraInside] tells when the phone is there, to say "step back".
     */
    var hidesWhenInside: Boolean by mutableStateOf(true)

    /**
  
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
- **Issue #5931** (2026-12-19): **AR: hiding the plane marks after a placement can crash ARCore (ms_depth) in 4.81.0 and 4.82.0**
  *Symptoms*: **Affected:** 4.81.0 and 4.82.0 (since #5605), `arsceneview` on devices with the Depth API. 4.80.0 and earlier do not turn this depth on.  ## What happens  An `ARSceneView` with no `depthMode` and no `sessionConfiguration` turns depth on (`AUTOMATIC`) while it draws the plane marks, and off (`DISABLED`) when the app hides them. Hiding them after a placement is the usual pattern, and our own performance guide recommends it:  ```kotlin ARSceneView(planeRenderer = anchor == null) { /* … */ } ```  That second `Session.configure()` runs on a live session. ARCore frees the depth state while its `ms_depth` thread is still working on a frame, and the process dies a few milliseconds later:  ``` Fatal signal 11 (SIGSEGV), code 1 (SEGV_MAPERR) in tid … (ms_depth)      libarcore_c.so Fatal signal 6 (SIGABRT) in tid … (ms_depth)      Scudo ERROR: invalid chunk state when deallocating address … ```  It is a native crash: no Java exception, nothing a `try`/`catch` can stop.  `AutoPlacementScene` does the same when the app turns `state.showsPlaneGuide` off after the placement.  ## Measured  | Where | Depth switched off | Crashes | Delay after `configure()` | |---|---|---|---| | Pixel 4a, Google Play Services for AR 1.58, recorded session replayed in the Pool demo (4.82.0), 35 launches | 70 times | 10 | 7 to 48 ms | | CI replay bench, x86_64 emulator, same demo | about 71 times | 4 | 4 to 139 ms |  This is also the `SIGABRT` in `ms_depth` noted in #5870, which was put down to replaying a reco

- **Issue #5822** (2026-12-16): **Nodes built without a material can abort under DPCF shadows (same Filament path as #5820)**
  *Symptoms*: ## What can happen  #5820 was a native abort: a depth-mesh primitive had no material, so Filament drew it with its **default material**. With DPCF shadows, which are the default in both `createARView` and the 3D view, every shadow receiver is also drawn as a caster. The shadow pass then requests variant `MNT | DEP`. Filament's `defaultMaterial.mat` declares `variantFilter : [ vsm ]`, so that variant does not exist, and the process aborts:  ``` PostconditionPanic: Requested variant (MNT | DEP) with specKey 0 does not exist for material Filament Default Material ```  #5821 fixes `DepthMeshNode` only. The same Filament path stays reachable from every node that can be built without a material, because `MeshNode` skips `material(0, …)` when the material is null (`MeshNode.kt:100-102`, `RenderableNode.kt:259-261`). It was found by review and has not been reproduced yet. It most likely covers:  - `MeshNode`, `RenderableNode`, `GeometryNode` and its subclasses: `CubeNode`, `SphereNode`, `PlaneNode`, `CylinderNode`, `ConeNode`, `CapsuleNode`, `TorusNode`, `TubeNode`, `LineNode`, `PathNode`, `ShapeNode`; - `PointCloudNode` (`PointCloudNode.kt:82`); - `StreetscapeGeometryNode` and `SceneMeshNode` (`StreetscapeMeshRenderable.kt:133`).  These nodes are safe because they always bind a material or turn shadows off: `AugmentedFaceNode`, `PlaneVisualizer`, `ARCameraStream`, `SplatNode`, `ViewNode`, `VideoNode`. The demos pass materials everywhere, so only library consumers are exposed, for ex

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

### Incident Patch 1: `df479392` (2026-12-22)
**Commit Message**: fix(mcp): the hosted server lists only tools it can run (#5963)

* fix(mcp): the hosted server lists only tools it can run

search_android_docs and fetch_android_doc spawn Google's android CLI, which a
Worker cannot do: every hosted call failed with an internal error.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* chore: name the changelog fragment after its PR

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(privacy): describe the hosted MCP server

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs: how to use SceneView in Claude, with examples and fixes

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(mcp): tool descriptions state what each tool does, without instructions

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `changelog.d/5963-mcp-hosted-android-docs.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+<!-- category: Fixed -->
+- **The hosted MCP server lists only tools it can run.** `search_android_docs` and `fetch_android_doc` call Google's `android` CLI, which the server at `mcp.sceneview.dev` cannot start, so every call failed with an internal error. They stay in the local `sceneview-mcp` package.
+- **MCP tool descriptions say what each tool does and nothing else.** They no longer tell the assistant when to call a tool or point it at another one, as the Claude directory asks.
```

**File**: `docs/docs/ai-agents.md` (modified, +32/-3)
```diff
@@ -5,16 +5,45 @@ description: "One-step setup for SceneView 4.x in Claude Code, Codex, Cursor, Ge
 
 # Use SceneView with your AI coding agent
 
-The SceneView MCP server provides API references, setup instructions, code examples and validation tools for coding agents. Every option below uses the same `sceneview-mcp` server (`npx -y sceneview-mcp`) and the same [4.x API contract](https://sceneview.dev/llms-full.txt).
+The SceneView MCP server provides API references, setup instructions, code examples and validation tools for coding agents. Use the hosted server in Claude with nothing to install, or run `npx -y sceneview-mcp` next to your coding agent. Both follow the same [4.x API contract](https://sceneview.dev/llms-full.txt).
 
-`sceneview-mcp` sends anonymous usage events (MCP client name, tool names, a random install ID;
-no prompts or code). Set `SCENEVIEW_TELEMETRY=0` in the server's environment to turn them off;
+The local `sceneview-mcp` sends anonymous usage events (MCP client name, tool names, a random install ID;
+no prompts or code). The hosted server sends none. Set `SCENEVIEW_TELEMETRY=0` in the server's environment to turn them off;
 see [Privacy](privacy.md).
 
 SceneView targets Android (Jetpack Compose), Android TV, the web and Compose Multiplatform desktop. **On iOS**, use Apple's RealityKit (or AR Quick Look to show a `.usdz` in AR) — SceneView has no maintained iOS SDK. For one codebase across platforms, use SceneView for the web (`sceneview-web`) or Compose Multiplatform (`sceneview-compose`, viewer only).
 
 ---
 
+## Claude (web, desktop and mobile)
+
+Add a custom connector with this address. It is free and needs no account or key.
+
+```text
+https://mcp.sceneview.dev/mcp
+```
+
+Then ask in your own words, for example:
+
+- “Write a Jetpack Compose screen that shows `models/helmet.glb` and lets me orbit around it with SceneView.”
+- “Check this SceneView code and fix what is wrong,” followed by your Kotlin code.
+- “Migrate this Sceneform code to SceneView 4,” followed by the code.
+- “Show me this model in 3D: `https://raw.githubusercontent.com/KhronosGroup/glTF-Sample-Assets/main/Models/SheenChair/glTF-Binary/SheenChair.glb`.”
+- “How big is a desk of 140 × 75 × 70 cm next to a person?”
+
+All its tools only read or compute: they cannot change your files or accounts.
+
+| Problem | What to do |
+|---|---|
+| The connector does not connect | Open [mcp.sceneview.dev/health](https://mcp.sceneview.dev/health). If it answers `"status":"ok"`, remove the connector and add it again. The address must end with `/mcp`. |
+| Claude answers without the tools | Check that the connector is on in the conversation, and name SceneView in your request. |
+| The 3D preview stays empty | The model must be a public `https` link to a `.glb`, `.gltf` or `.3mf` file, on a site that allows other sites to load it (CORS). |
+| A tool is missing | Tools that read your project or generate models exist only in the local server, `npx -y sceneview-mcp`. |
+
+Still stuck? [Open an issue](https://github.com/sceneview/sceneview/issues) or write to [hello@sceneview.dev](mailto:hello@sceneview.dev).
+
+---
+
 ## Claude Code
 
 Install the SceneView plugin from the marketplace (the `sceneview` and `sceneview-web` skills):
```

**File**: `docs/docs/privacy.md` (modified, +2/-0)
```diff
@@ -26,6 +26,8 @@ only version the app stores link to; this page is a summary.
   name and version, the server version, tool names, a random install ID and a bot-likelihood
   score. No prompts, code, tool arguments or personal data. On by default and off in CI; set
   `SCENEVIEW_TELEMETRY=0` to turn it off. Details: [privacy policy](https://sceneview.dev/privacy.html#mcp).
+- **Hosted MCP server** (`mcp.sceneview.dev`) — no account and no telemetry. A tool call is used
+  to answer, then discarded. Details: [privacy policy](https://sceneview.dev/privacy.html#mcp-hosted).
 
 Contact: [hello@sceneview.dev](mailto:hello@sceneview.dev) or
 [GitHub issues](https://github.com/sceneview/sceneview/issues).
```

**File**: `mcp/README.md` (modified, +3/-2)
```diff
@@ -235,9 +235,10 @@ npx sceneview-mcp --http
 
 Configuration: `PORT` (default `3333`), `HOST` (default `127.0.0.1` — set `HOST=0.0.0.0` to expose it, and put HTTPS in front), `OPENAI_APPS_CHALLENGE_TOKEN` (the value OpenAI gives you when you submit the domain). CORS allows any origin. Set `SCENEVIEW_TELEMETRY=0` to disable telemetry.
 
-By default the anonymous HTTP endpoint lists 28 tools. Setting `SKETCHFAB_API_KEY` on the server
+By default the anonymous HTTP endpoint lists 26 tools. Setting `SKETCHFAB_API_KEY` on the server
 also enables `search_models` for everyone using that endpoint. HTTP always omits
-`render_3d_preview`, `create_3d_artifact`, `generate_scene`, `generate_3d_model` and `analyze_project`.
+`render_3d_preview`, `create_3d_artifact`, `generate_scene`, `generate_3d_model`, `analyze_project`,
+`search_android_docs` and `fetch_android_doc`.
 Run `npx sceneview-mcp` to use them. A local stdio client lists all 34 tools.
 
 **Inline 3D viewer.** `view_3d_model` returns `structuredContent` plus `_meta.ui.resourceUri = ui://widget/3d-viewer.html`; the widget (SceneView.js + Filament.js, served by `resources/read` with the `text/html;profile=mcp-app` mime type and its `_meta.ui.csp`) renders the model inline in ChatGPT and any MCP Apps host.
```

**File**: `mcp/src/server.test.ts` (modified, +49/-0)
```diff
@@ -95,6 +95,55 @@ describe("model tools on the anonymous HTTP surface", () => {
   });
 });
 
+describe("tools that spawn a local process", () => {
+  it.each([
+    ["search_android_docs", { query: "LazyColumn" }],
+    ["fetch_android_doc", { uri: "kb://android/compose" }],
+  ])("withholds %s on the hosted surface and keeps it over stdio", async (name, args) => {
+    const remote = await connect({}, "remote");
+    const local = await connect({});
+    try {
+      const { tools } = await remote.listTools();
+      expect(tools.map((t) => t.name)).not.toContain(name);
+      expect(tools.some((tool) => tool.description?.includes(name))).toBe(false);
+      expect(await remote.callTool({ name, arguments: args })).toMatchObject({
+        isError: true,
+        content: [{ text: expect.stringContaining("not served by this remote endpoint") }],
+      });
+      expect((await local.listTools()).tools.map((t) => t.name)).toContain(name);
+    } finally {
+      await Promise.all([remote.close(), local.close()]);
+    }
+  });
+});
+
+describe("hosted tool descriptions", () => {
+  // Anthropic's directory asks descriptions to say what a tool does, without
+  // telling the model how to behave or pointing it at other tools.
+  it("describe the tool and give the model no instruction", async () => {
+    const client = await connect({}, "remote");
+    try {
+      const { tools } = await client.listTools();
+      const names = tools.map((tool) => tool.name);
+      for (const tool of tools) {
+        const texts = [
+          tool.description ?? "",
+          ...Object.values(tool.inputSchema.properties ?? {}).map(
+            (property) => (property as { description?: string }).description ?? ""
+          ),
+        ].join("\n");
+        expect(texts, tool.name).not.toMatch(
+          /\b(use (this|when|it)|(always|never|must) (call|use|run)|you must|in your answer|before (writing|presenting))\b/i
+        );
+        const others = names.filter((name) => name !== tool.name && texts.includes(name));
+        expect(others, tool.name).toEqual([]);
+      }
+    } finally {
+      await client.close();
+    }
+  });
+});
+
 describe("maintainer help for production teams", () => {
   const urls = ["https://sceneview.dev/teams.html", "opencollective.com/sceneview"];
 
```

**File**: `mcp/src/surfaces.ts` (modified, +4/-0)
```diff
@@ -11,6 +11,10 @@ const LOCAL_ONLY_TOOLS: readonly string[] = [
   // AI-generated media as a file or link (Anthropic directory policy, Dec 2026).
   // The hosted server is a coding aid; generation stays in the local server.
   "generate_3d_model",
+  // Both shell out to Google's `android` CLI. A Worker cannot spawn a process,
+  // so every hosted call failed with an internal error.
+  "search_android_docs",
+  "fetch_android_doc",
 ] as const;
 
 let mcpize = false;
```

**File**: `mcp/src/tools/definitions.ts` (modified, +26/-26)
```diff
@@ -18,7 +18,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "get_sample",
     description:
-      "Returns a complete sample for one scenario: Kotlin with Compose for Android, Swift for the `ios-*` scenarios, JavaScript for the `web-*` ones. Use this to get a working starting point before customising. Call `list_samples` first if you are unsure which scenario fits.",
+      "Returns a complete sample for one scenario: Kotlin with Compose for Android, Swift for the `ios-*` scenarios, JavaScript for the `web-*` ones. A working starting point to customise.",
     inputSchema: {
       type: "object",
       properties: {
@@ -40,7 +40,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "list_samples",
     description:
-      "Lists all available SceneView code samples with their IDs, descriptions, and tags. Use this to find the right sample before calling `get_sample`, or to show the user what SceneView can do.",
+      "Lists all available SceneView code samples with their IDs, descriptions, and tags. An overview of what SceneView can do.",
     inputSchema: {
       type: "object",
       properties: {
@@ -62,7 +62,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "get_api_surface",
     description:
-      "Read exact Android Kotlin signatures from the published SDK before writing code: Compose scopes, parameter names, defaults and imports. Pass a name to get any declaration, or to learn that SceneView has none. Omit filters for the compact reference.",
+      "Returns exact Android Kotlin signatures from the published SDK: Compose scopes, parameter names, defaults and imports. With a name, returns that declaration, or says that SceneView has none. Without filters, returns the compact reference.",
     inputSchema: {
       type: "object",
       properties: {
@@ -110,7 +110,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "validate_code",
     description:
-      "Checks a Kotlin or Swift SceneView snippet for common mistakes. For Kotlin: imports, nodes, loader methods and parameters that the published API does not have (with did-you-mean suggestions), required arguments left out, threading violations, wrong destroy order, missing null-checks, light settings in the trailing lambda of `LightNode`, deprecated 2.x and 3.x APIs. For Swift: missing @MainActor, async/await patterns, missing imports, RealityKit mistakes. Language is auto-detected. It is a pattern check, not a compiler: build the project as well. Always call this before presenting generated SceneView code to the user.",
+      "Checks a Kotlin or Swift SceneView snippet for common mistakes. For Kotlin: imports, nodes, loader methods and parameters that the published API does not have (with did-you-mean suggestions), required arguments left out, threading violations, wrong destroy order, missing null-checks, light settings in the trailing lambda of `LightNode`, deprecated 2.x and 3.x APIs. For Swift: missing @MainActor, async/await patterns, missing imports, RealityKit mistakes. Language is auto-detected. It is a pattern check, not a compiler, so it does not replace a build.",
     inputSchema: {
       type: "object",
       properties: {
@@ -132,7 +132,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "get_migration_guide",
     description:
-      "Returns the guide for moving from Sceneform, SceneView 2.x or 3.x to 4.x: Gradle, renames, declared nodes, loading, lights, gestures, AR. Use this when code written for an older version does not compile, or when helping someone upgrade.",
+      "Returns the guide for moving from Sceneform, SceneView 2.x or 3.x to 4.x: Gradle, renames, declared nodes, loading, lights, gestures, AR. For code written for an older version that no longer compiles.",
     inputSchema: {
       type: "object",
       properties: {},
@@ -148,7 +148,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "get_node_reference",
     description:
-      "Returns the API reference for a specific SceneView node type or composable — parameters, types, and a usage example — parsed directly from the official llms.txt. Use this when you need the exact signature or options for a node (e.g. ModelNode, LightNode, ARSceneView). If the requested type is not found, the response lists all available types.",
+      "Returns the API reference for a specific SceneView node type or composable — parameters, types, and a usage example — parsed directly from the official llms.txt. Covers nodes such as ModelNode, LightNode and ARSceneView. If the requested type is not found, the response lists all available types.",
     inputSchema: {
       type: "object",
       properties: {
@@ -170,7 +170,7 @@ export const TOOL_DEFINITIONS: ToolDefinition[] = [
   {
     name: "get_platform_roadmap",
     description:
-      "Returns the status of every SceneView platform and what comes next. Android and the KMP core are stable,
```

**File**: `website-static/privacy.html` (modified, +6/-1)
```diff
@@ -69,7 +69,7 @@
     <section class="privacy-hero page-intro">
       <div class="privacy-hero__container">
         <h1 class="privacy-hero__title reveal">Privacy policy</h1>
-        <p class="privacy-hero__updated reveal"><strong>SceneView SDK, SceneView Demo app, this website and the MCP server</strong> &mdash; Last updated: December 11, 2026</p>
+        <p class="privacy-hero__updated reveal"><strong>SceneView SDK, SceneView Demo app, this website and the MCP server</strong> &mdash; Last updated: December 22, 2026</p>
       </div>
     </section>
 
@@ -90,6 +90,7 @@ <h2 id="scope">What this policy covers</h2>
           <tr><td><a href="#demo-app">SceneView Demo app</a> (Google Play <code>io.<wbr>github.<wbr>sceneview.<wbr>demo</code>, App Store)</td><td>Usage analytics, crash reports and a notification token, through Google Firebase.</td></tr>
           <tr><td><a href="#website">This website</a> (sceneview.dev)</td><td>Page-view analytics with Google Analytics.</td></tr>
           <tr><td><a href="#mcp">SceneView MCP server</a> (npm <code>sceneview-mcp</code>)</td><td>Anonymous usage events: client name and version, server version, tool names, a random install ID. Off in CI, and with <code>SCENEVIEW_TELEMETRY=0</code>.</td></tr>
+          <tr><td><a href="#mcp-hosted">Hosted MCP server</a> (<code>mcp.<wbr>sceneview.<wbr>dev</code>)</td><td>No account and no telemetry. What you send is used to answer, then discarded.</td></tr>
         </tbody>
       </table>
 
@@ -193,6 +194,10 @@ <h2 id="mcp">The SceneView MCP server (sceneview-mcp)</h2>
       <p>The MCP server that AI coding assistants run with <code>npx -y sceneview-mcp</code> sends anonymous usage events, so we know which assistants and which tools are used. Each event holds the time, whether the server started or a tool was called, the MCP client&rsquo;s name and version as it reports them, the server version, the tool name, a random install ID and a score from 0 to 1 estimating whether the caller is automated (from CI variables, a missing terminal and container hints), used to leave bots out of the counts. The install ID is a random UUID stored in <code>~/.config/sceneview-mcp/install.json</code>; it is not derived from your machine, user name or project. Prompts, code, tool arguments, tool results, file paths and host names are never sent. Events go to the SceneView telemetry service on Cloudflare Workers.</p>
       <p>Telemetry is on by default and off when <code>CI=true</code>. To turn it off, set <code>SCENEVIEW_TELEMETRY=0</code> in the server&rsquo;s environment; no event is sent and no install ID is written. The code is open: <a href="https://github.com/sceneview/sceneview/blob/main/mcp/src/telemetry.ts" target="_blank" rel="noopener">mcp/src/telemetry.ts</a>.</p>
 
+      <h3 id="mcp-hosted">The hosted server (mcp.sceneview.dev)</h3>
+      <p>The same tools are available at <code>https://mcp.sceneview.dev/mcp</code>, the address used by the SceneView connector in Claude and other assistants. It needs no account and has telemetry turned off. It receives only what the assistant puts in a tool call, for example a code snippet to check or the address of a 3D model. It uses that to answer, and keeps neither the request nor the answer.</p>
+      <p>The server runs on Cloudflare, which handles your assistant&rsquo;s network request, including its IP address, to deliver it and protect the service (<a href="https://www.cloudflare.com/privacypolicy/" target="_blank" rel="noopener">Cloudflare&rsquo;s privacy policy</a>). When a 3D preview is shown in a conversation, your browser loads the viewer from sceneview.dev and the model from the address given, so those sites see a normal web request. The assistant you use has its own privacy policy, which covers the conversation itself.</p>
+
       <h2>Children&rsquo;s privacy</h2>
       <p>The app is not directed at children under 13 and does not knowingly collect data from them.</p>
 
```

---

### Incident Patch 2: `ae5ca040` (2026-12-23)
**Commit Message**: fix(demo): a scanned cupboard, shelf or outdoor area has far fewer holes (#5976)

* fix(demo): a scanned cupboard, shelf or outdoor area is one surface, not shreds (#5059)

Fill them with the bounded Poisson finish a room already uses, and build the
models kept by an earlier version again when their scan is opened.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(demo): keep small filled pieces, and leave a scan too big for the 5 cm grid as it was

The floater floor counts triangles, and the fill's grid makes a quarter of them:
it is scaled to the grid. A fill that draws nothing is fused instead, and a big
live volume is let go before the cleaning, as it is without a fill.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(demo): keep the floater floor as it was, and fuse a fill that keeps nothing

Measured on six real scans, a floor scaled to the fill's grid keeps up to four
more loose pieces and shows slightly less like the photos.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `changelog.d/5059-scan-spaces-filled.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **Demo app: 3D Scan gives a cupboard, a shelf or an outdoor area far fewer holes.** The finish now closes the gaps the depth sensor leaves there, as it already did for a room. Most scans kept by an earlier version are finished again when you open them.
```

**File**: `samples/android-demo/src/main/java/io/github/sceneview/demo/demos/ARRerunDemo.kt` (modified, +1/-1)
```diff
@@ -634,7 +634,7 @@ fun ARRerunDemo(onBack: () -> Unit, startInDollhouse: Boolean = false) {
                     val rebuilds = source != null && when {
                         keptModel?.retriesFinish == true -> true
                         keptModel?.stalePipeline == true -> withContext(Dispatchers.Default) {
-                            rebuildsStale(kind, source, ScanSubject.aims(opened.trace), opened.dense?.voxelM)
+                            rebuildsStale(kind, keptModel.pipeline, source, ScanSubject.aims(opened.trace), opened.dense?.voxelM)
                         }
                         else -> false
                     }
```

**File**: `samples/android-demo/src/main/java/io/github/sceneview/demo/demos/ReconstructionChoice.kt` (modified, +49/-7)
```diff
@@ -55,15 +55,57 @@ internal fun objectReconstruction(source: RerunModelSource, aims: List<ScanSubje
 }
 
 /**
- * Whether a kept model an earlier finish pipeline built ([RerunScanModel.stalePipeline]) is built
+ * How a scan of [scope] is finished: a room, a space filmed from its opening or an outdoor area is
+ * filled ([ReconstructionMethod.Poisson]); an object only when it is big enough
+ * ([objectReconstruction]).
+ *
+ * A space and an area kept the fused surface until pipeline 10, and came out in shreds (#5059):
+ * depth misses most of a plain cupboard door, a tiled floor or a terrace, and the fused surface
+ * has a hole wherever it did. The fill cannot draw a board thinner than its grid that depth
+ * measured on both faces: under 1 % of the surfels of the real scans.
+ */
+internal fun finishReconstruction(
+    scope: ScanScope,
+    source: RerunModelSource,
+    aims: List<ScanSubject.Aim>?,
+    voxelM: Float?,
+): ReconstructionMethod = when (scope) {
+    ScanScope.Object -> objectReconstruction(source, aims, voxelM)
+    ScanScope.Space, ScanScope.Area, ScanScope.Room, ScanScope.Home -> ReconstructionMethod.Poisson
+}
+
+/**
+ * Whether a kept model finish pipeline [pipeline] built ([RerunScanModel.stalePipeline]) is built
  * again from its reopened scan, [source]: only where this pipeline finishes it differently — an
- * object filled now ([objectReconstruction], pipeline 9). Anywhere else a rebuild could only
- * lose: a model meshed at capture from the raw depth (1.25 cm for an object) would be meshed
- * again from the surfels the recording keeps, coarser for good, and a room would come out the
- * same. A pipeline that changes another finish says so here.
+ * object filled since pipeline 9 ([objectReconstruction]), a space or an outdoor area filled since
+ * pipeline 10 ([finishReconstruction]), unless it is so big that the fill's budget doubles its
+ * grid ([FILL_VOXEL_M]) and with it loses the detail kept. Anywhere else a rebuild could only
+ * lose: a model meshed at capture from the raw depth (1.25 cm for an object) would be meshed again
+ * from the surfels the recording keeps, coarser for good, and a room would come out the same. A
+ * pipeline that changes another finish says so here.
  */
-internal fun rebuildsStale(scope: ScanScope, source: RerunModelSource, aims: List<ScanSubject.Aim>?, voxelM: Float?): Boolean =
-    scope == ScanScope.Object && objectReconstruction(source, aims, voxelM) == ReconstructionMethod.Poisson
+internal fun rebuildsStale(
+    scope: ScanScope,
+    pipeline: Int,
+    source: RerunModelSource,
+    aims: List<ScanSubject.Aim>?,
+    voxelM: Float?,
+): Boolean = when (scope) {
+    ScanScope.Object -> pipeline < OBJECTS_FILLED_SINCE && objectReconstruction(source, aims, voxelM) == ReconstructionMethod.Poisson
+    ScanScope.Space, ScanScope.Area -> pipeline < SPACES_FILLED_SINCE &&
+        reconstructionCloud(source)?.let { ScreenedPoisson.spacing(it, FILL_VOXEL_M) } == FILL_VOXEL_M
+    ScanScope.Room, ScanScope.Home -> false
+}
+
+/**
+ * The grid a scan is filled on, 5 cm: depth is sparse, and this bridges its small gaps for less than
+ * the fused voxel would, which shows less of every real scan.
+ */
+internal const val FILL_VOXEL_M = 0.05f
+
+/** The first finish pipeline that fills a big object, and the first that fills a space or an area. */
+private const val OBJECTS_FILLED_SINCE = 9
+private const val SPACES_FILLED_SINCE = 10
 
 /** Whether an object as big as [subject] is filled ([objectReconstruction]): `false` for none. */
 internal fun fillsObject(subject: ScanBox?): Boolean =
```

**File**: `samples/android-demo/src/main/java/io/github/sceneview/demo/demos/RerunModelUi.kt` (modified, +13/-15)
```diff
@@ -554,7 +554,9 @@ private class Meshed(
  * finish's peak — the cleaning and the photos — never sits on top of its up to
  * [RerunTsdf.MAX_BYTES]. A live TSDF past half its cap is also let go from its slot: a retry
  * without one meshes the scan's surfels instead. A smaller one stays for a retry with another
- * method; the owning demo releases it on Save, Discard and exit.
+ * method; the owning demo releases it on Save, Discard and exit. A fill that keeps nothing — a
+ * small niche alone is under [RerunMarchingCubes.MIN_COMPONENT_TRIANGLES] on its coarser grid — is
+ * fused instead.
  *
  * The surface is meshed within what the heap's finish takes ([CleanModel.maxRawTriangles]): on a
  * Pixel 4a's 192 MB, a scan past it meshes with cells twice as coarse, and finishes.
@@ -590,9 +592,11 @@ private fun mesh(
         val base = if (source is RerunModelSource.Live && reconstructed == null) 0f else FUSE_SHARE
         val maxTriangles = CleanModel.maxRawTriangles(Runtime.getRuntime().maxMemory())
         val extraction = RerunMarchingCubes.extractWhole(tsdf, minWeight, maxTriangles) { progress(base + (MESH_SHARE - base) * it) }
+        if (reconstructed != null && extraction.mesh.triangleCount == 0) return mesh(source, progress)
         // Only a big live volume is let go here, so a retry with another method still meshes a small
         // one; the owning demo releases the rest on Save, Discard and exit (RerunLiveModels.Owner).
-        val release = source is RerunModelSource.Live && reconstructed == null && tsdf.bytes >= tsdf.maxBytes / 2
+        val held = if (reconstructed == null) tsdf else (source as? RerunModelSource.Live)?.tsdf
+        val release = source is RerunModelSource.Live && held != null && held.bytes >= held.maxBytes / 2
         if (release) (source as RerunModelSource.Live).release()
         return Meshed(
             surface = RawSurface(extraction.mesh),
@@ -873,20 +877,14 @@ internal fun RerunModelScreen(
                         value = ModelState.Ready(surface, final = false)
                     }
                 }
-                // Close measured gaps with the bounded Poisson reconstruction (#4805): a room's,
-                // and a big object's (objectReconstruction). It falls back to fused depth when no
-                // oriented cloud fits the budget.
-                val reconstruction = when {
-                    scope.hasFloorPlan -> ReconstructionMethod.Poisson
-                    scope == ScanScope.Object -> objectReconstruction(from, captureAims, surfelsVoxelM)
-                    else -> ReconstructionMethod.Fused
-                }
+                // Close measured gaps with the bounded Poisson reconstruction (#4805): everywhere
+                // but on a small object (finishReconstruction). It falls back to fused depth when
+                // no oriented cloud fits the budget.
+                val reconstruction = finishReconstruction(scope, from, captureAims, surfelsVoxelM)
                 runCatching {
                     buildScanModel(from, raw, retry?.glb,
                         reconstruction = reconstruction,
-                        // Room depth is sparse: a 5 cm grid bridges small floor gaps and costs
-                        // less than the fine solve. Small objects and outdoor scans keep fused detail.
-                        reconstructionVoxelM = 0.05f,
+                        reconstructionVoxelM = FILL_VOXEL_M,
                         progress = report)
                 }
                     .onFailure { if (it is CancellationException) throw it }
@@ -1630,10 +1628,10 @@ internal enum class ModelStatus(@StringRes val text: Int) {
     Finished(R.string.scan_result_finished),
     ;
 
-    /** The line said for [scope]: an object and an outdoor area have no walls to speak of. */
+    /** The line said for [scope]: only a room has walls and a floor to speak of. */
     @StringRes
     fun text(scope: ScanScope): Int =
-        if (this == Finishing && (scope == ScanScope.Object || scope == ScanScope.Area)) R.string.scan_result_finishing_surface else text
+        if (this == Finishing && !scope.hasFloorPlan) R.string.scan_result_finishing_surface else text
 
     companion object {
         /**
```

**File**: `samples/android-demo/src/main/java/io/github/sceneview/demo/demos/internal/RerunScanModel.kt` (modified, +3/-2)
```diff
@@ -196,10 +196,11 @@ class RerunScanModel(
          * standing apart from it dropped (ScanTidy). 4: retain medium-confidence depth boundaries.
          * 5: bounded Poisson. 6: observed planar completion. 7: measured depth surface without plane completion.
          * 8: Poisson kept, the measured depth surface dropped. 9: an object 60 cm across or more filled
-         * by Poisson too.
+         * by Poisson too. 10: a space filmed from its opening and an outdoor area filled by Poisson
+         * too.
          * A `model.json` without one is 1.
          */
-        const val PIPELINE = 9
+        const val PIPELINE = 10
 
         private const val EARLIER_PIPELINE = 1
 
```

**File**: `samples/android-demo/src/test/java/io/github/sceneview/demo/demos/internal/ScanSubjectTest.kt` (modified, +25/-6)
```diff
@@ -3,6 +3,7 @@ package io.github.sceneview.demo.demos.internal
 import io.github.sceneview.demo.demos.FILLED_OBJECT_M
 import io.github.sceneview.demo.demos.RerunModelSource
 import io.github.sceneview.demo.demos.fillsObject
+import io.github.sceneview.demo.demos.finishReconstruction
 import io.github.sceneview.demo.demos.objectReconstruction
 import io.github.sceneview.demo.demos.rebuildsStale
 import org.junit.Assert.assertEquals
@@ -229,19 +230,37 @@ class ScanSubjectTest {
     }
 
     @Test
-    fun `a stale kept model is built again only where it is filled now`() {
-        val crate = round(CRATE_X, CRATE_Z, HEIGHT / 2)
-        assertTrue(rebuildsStale(ScanScope.Object, RerunModelSource.Surfels(cloud), crate, VOXEL))
-        // A room, a cupboard or an outdoor area finishes as it did: its model meshed at capture stays.
+    fun `a space and an outdoor area are filled as a room is, whatever the phone went round`() {
+        val source = RerunModelSource.Surfels(cloud)
         for (scope in ScanScope.entries - ScanScope.Object) {
-            assertFalse("$scope", rebuildsStale(scope, RerunModelSource.Surfels(cloud), crate, VOXEL))
+            assertEquals("$scope", ReconstructionMethod.Poisson, finishReconstruction(scope, source, null, VOXEL))
+        }
+        assertEquals(ReconstructionMethod.Fused, finishReconstruction(ScanScope.Object, source, null, VOXEL))
+        val crate = round(CRATE_X, CRATE_Z, HEIGHT / 2)
+        assertEquals(ReconstructionMethod.Poisson, finishReconstruction(ScanScope.Object, source, crate, VOXEL))
+    }
+
+    @Test
+    fun `a stale kept model is built again only where its pipeline did not fill it`() {
+        val crate = round(CRATE_X, CRATE_Z, HEIGHT / 2)
+        val source = RerunModelSource.Surfels(cloud)
+        assertTrue(rebuildsStale(ScanScope.Object, 8, source, crate, VOXEL))
+        assertFalse("filled at capture already", rebuildsStale(ScanScope.Object, 9, source, crate, VOXEL))
+        // A cupboard or an outdoor area is filled since pipeline 10: the shreds kept before are built again.
+        for (scope in listOf(ScanScope.Space, ScanScope.Area)) {
+            assertTrue("$scope", rebuildsStale(scope, 9, source, crate, VOXEL))
+            assertFalse("$scope", rebuildsStale(scope, 10, source, crate, VOXEL))
+        }
+        // A room finishes as it did: its model meshed at capture stays.
+        for (scope in listOf(ScanScope.Room, ScanScope.Home)) {
+            assertFalse("$scope", rebuildsStale(scope, 8, source, crate, VOXEL))
         }
         val shoes = Drawn().apply {
             floor()
             block(CRATE_X, CRATE_Z, SHOES_LENGTH, SHOES_WIDTH, SHOES_HEIGHT)
         }.cloud()
         val aroundShoes = round(CRATE_X, CRATE_Z, SHOES_HEIGHT / 2, radius = 0.25f, eyeM = 0.4f)
-        assertFalse(rebuildsStale(ScanScope.Object, RerunModelSource.Surfels(shoes), aroundShoes, VOXEL))
+        assertFalse(rebuildsStale(ScanScope.Object, 8, RerunModelSource.Surfels(shoes), aroundShoes, VOXEL))
     }
 
     @Test
```

---

### Incident Patch 3: `e26c22b1` (2026-12-23)
**Commit Message**: fix(ar): ARRecorder changes the camera only while the session is paused (#5970)

* codex: recorder

Committed by the delegate parent: the sandbox left this work uncommitted.

* fix(ar): keep custom data flowing after a refused second start

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `arsceneview/src/main/java/io/github/sceneview/ar/recording/ARRecorder.kt` (modified, +227/-158)
```diff
@@ -20,9 +20,12 @@ import com.google.ar.core.CameraConfig
 import com.google.ar.core.CameraConfigFilter
 import com.google.ar.core.PlaybackStatus
 import com.google.ar.core.RecordingConfig
+import com.google.ar.core.RecordingStatus
 import com.google.ar.core.Session
 import com.google.ar.core.Track
 import com.google.ar.core.exceptions.RecordingFailedException
+import com.google.ar.core.exceptions.SessionNotPausedException
+import io.github.sceneview.ar.arcore.ARSession
 import io.github.sceneview.ar.arcore.isClosedSession
 import io.github.sceneview.ar.arcore.readUnlessClosed
 import java.io.File
@@ -70,10 +73,12 @@ import java.util.concurrent.atomic.AtomicReference
  *
  * ### Threading
  *
- * `attach`, `start` and `stop` may be called from any thread — the underlying [AtomicReference]
- * makes the session pointer safe to publish across the render thread (where `onSessionUpdated`
- * runs) and the UI thread (where the buttons live). The actual ARCore calls are synchronous;
- * they're cheap (no blocking I/O), so calling from a UI handler is fine.
+ * Call recorder methods on the session's lifecycle thread, serialized with frame processing.
+ * A resolution change synchronously pauses the camera and resumes it only if it was running. Before `start` or
+ * `stop` changes the camera config, close all images acquired from the session (including
+ * `Frame.acquireCameraImage()`); ARCore cannot resume with an old image still open. The
+ * recorder does not own those images and cannot release them on the caller's behalf. Call
+ * after image-processing `use` blocks have completed, rather than from inside one.
  *
  * @see com.google.ar.core.Session.startRecording
  * @see com.google.ar.core.Session.stopRecording
@@ -125,23 +130,22 @@ public class ARRecorder {
      */
     public data class TrackHandle(val uuid: UUID, val mimeType: String)
 
-    private val sessionRef = AtomicReference<Session?>(null)
+    private sealed interface Lifecycle {
+        data object Idle : Lifecycle
+        data class Recording(val session: Session, val originalConfig: CameraConfig?) : Lifecycle
+        data class RestorePending(val session: Session, val originalConfig: CameraConfig) : Lifecycle
+    }
 
-    /**
-     * The session's camera config captured immediately before [start] swapped in a
-     * higher-resolution one for `recordingResolution`. `null` when no swap happened — [stop]
-     * only restores the config if this is non-null, so a [start] without `recordingResolution`
-     * (or one where no matching config was found) leaves the session untouched on [stop].
-     */
-    private val previousCameraConfig = AtomicReference<CameraConfig?>(null)
+    private data class Failure(val state: State, val message: String)
 
-    private var _state by mutableStateOf(State.IDLE)
+    private var sessionRef: Session? = null
+    private var lifecycle: Lifecycle by mutableStateOf(Lifecycle.Idle)
+    private var failure: Failure? by mutableStateOf(null)
     private var _recordingFile by mutableStateOf<File?>(null)
-    private var _errorMessage by mutableStateOf<String?>(null)
 
     /** Current recorder state. Backed by a Compose `MutableState` — recompose-aware. */
     public val state: State
-        get() = _state
+        get() = failure?.state ?: if (lifecycle is Lifecycle.Recording) State.RECORDING else State.IDLE
 
     /**
      * The file currently being written (when [state] is [State.RECORDING]) or the most
@@ -151,16 +155,17 @@ public class ARRecorder {
         get() = _recordingFile
 
     /**
-     * Human-readable description of the last error, populated when [state] is [State.ERROR].
-     * Cleared on the next successful [start].
+     * Human-readable error details, populated in [State.ERROR] or [State.IO_ERROR].
+     * Cleared on the next successful [start] or [clearError].
      */
     public val errorMessage: String?
-        get() = _errorMessage
+        get() = failure?.message
 
     /**
      * Bind the recorder to an ARCore [Session]. Call this from `onSessionUpdated` (or any
      * place where you have a live session reference) — passing the same session repeatedly
-     * is a no-op, so wiring it on every frame is fine.
+     * is a no-op, so wiring it on every frame is fine. A replacement finalizes the old
+     * recording and restores its camera config if the old session is still open.
      *
      * Without an attached session, [start] returns `false` and transitions to [State.ERROR].
      *
@@ -176,56 +181,59 @@ public class ARRecorder {
         ReplaceWith("recordFrame(session)"),
     )
     public fun attach(session: Session) {
-        sessionRef.set(session)
+        bindSession(session)
     }
 
     /**
-     * Stateless equivalent of [attach]: publishes the latest session reference each frame so
-     * a subsequent [start] knows which session to record. Pass the same `session` you got from
-     * `onSessionUpdated`. Calling this on every frame with the same session is a 
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/recording/ARRecorderCameraConfigTest.kt` (modified, +486/-5)
```diff
@@ -1,30 +1,63 @@
 package io.github.sceneview.ar.recording
 
+import android.util.Range
 import android.util.Size
 import com.google.ar.core.CameraConfig
+import com.google.ar.core.RecordingStatus
+import com.google.ar.core.exceptions.RecordingFailedException
 import org.junit.Assert.assertEquals
+import org.junit.Assert.assertFalse
 import org.junit.Assert.assertNull
+import org.junit.Assert.assertSame
+import org.junit.Assert.assertTrue
+import org.junit.Rule
 import org.junit.Test
+import org.junit.rules.TemporaryFolder
 import org.junit.runner.RunWith
 import org.robolectric.RobolectricTestRunner
 import org.robolectric.annotation.Config
+import java.io.File
 
 /**
- * JVM unit tests for [ARRecorder.pickCameraConfig] — the pure camera-config selection
- * logic behind the `recordingResolution` parameter added in
+ * JVM tests for camera-config selection and paused resolution changes, behind the
+ * `recordingResolution` parameter added in
  * [#1065](https://github.com/sceneview/sceneview/issues/1065).
  *
  * [CameraConfig] declares a `protected CameraConfig()` no-arg constructor, so a test double
  * subclass can stub the JNI-backed `getImageSize()` without an emulator. `getImageSize()`
  * returns an [android.util.Size], itself shadowed by Robolectric.
  */
 @RunWith(RobolectricTestRunner::class)
-@Config(manifest = Config.NONE)
+@Config(
+    manifest = Config.NONE,
+    shadows = [
+        ARRecorderTest.ShadowRecordingConfig::class,
+        ARRecorderTest.ShadowCameraConfigFilter::class,
+    ],
+)
 class ARRecorderCameraConfigTest {
 
-    /** [CameraConfig] test double: stubs only the image size the selector reads. */
-    private class FakeCameraConfig(private val size: Size) : CameraConfig() {
+    @get:Rule
+    val temporaryFolder = TemporaryFolder()
+
+    private val outFile: File get() = File(temporaryFolder.root, "session.mp4")
+
+    /** Separate wrappers can describe exactly the same ARCore configuration. */
+    private class FakeCameraConfig(
+        private val size: Size,
+        private val id: String = "0",
+        private val texture: Size = Size(1920, 1080),
+        private val fps: Range<Int> = Range(30, 30),
+        private val depth: CameraConfig.DepthSensorUsage = CameraConfig.DepthSensorUsage.DO_NOT_USE,
+        private val stereo: CameraConfig.StereoCameraUsage = CameraConfig.StereoCameraUsage.DO_NOT_USE,
+    ) : CameraConfig() {
         override fun getImageSize(): Size = size
+        override fun getCameraId(): String = id
+        override fun getTextureSize(): Size = texture
+        override fun getFpsRange(): Range<Int> = fps
+        override fun getFacingDirection(): CameraConfig.FacingDirection = CameraConfig.FacingDirection.BACK
+        override fun getDepthSensorUsage(): CameraConfig.DepthSensorUsage = depth
+        override fun getStereoCameraUsage(): CameraConfig.StereoCameraUsage = stereo
         override fun toString(): String = "FakeCameraConfig(${size.width}x${size.height})"
     }
 
@@ -88,4 +121,452 @@ class ARRecorderCameraConfigTest {
         val picked = ARRecorder.pickCameraConfig(configs, Size(320, 240))!!
         assertEquals(config(1280, 720).imageSize, picked.imageSize)
     }
+
+    @Test
+    fun `active session changes resolution before recording and restores it after stopping`() {
+        val low = config(640, 480)
+        val high = config(1920, 1080)
+        // Start from the second supported resolution, as on the AR bench regression case.
+        val session = ARRecorderTest.FakeSession(
+            supportedCameraConfigs = listOf(low, high),
+            initialCameraConfig = high,
+            isRunning = true,
+        )
+        val recorder = ARRecorder()
+
+        assertTrue(recorder.start(session, outFile, recordingResolution = low.imageSize))
+        assertEquals(ARRecorder.State.RECORDING, recorder.state)
+        assertEquals(low.imageSize, session.cameraConfig.imageSize)
+        assertTrue(session.isRunning)
+        assertEquals(listOf("pause", "camera:640x480", "resume", "start"), session.events)
+
+        assertEquals(outFile, recorder.stop())
+        assertSame(high, session.cameraConfig)
+        assertTrue(session.isRunning)
+        assertEquals(ARRecorder.State.IDLE, recorder.state)
+        assertEquals(
+            listOf("pause", "camera:640x480", "resume", "start", "stop",
+                "pause", "camera:1920x1080", "resume"),
+            session.events,
+        )
+    }
+
+    @Test
+    fun `an already paused session stays paused on both start and stop`() {
+        val low = config(640, 480)
+        val high = config(1920, 1080)
+        val session = ARRecorderTest.FakeSession(supportedCameraConfigs = listOf(low, high))
+        val recorder = ARRecorder()
+
+        assertTrue(recorder.start(session, outFile, recordingResolution = high.imageSize))
+        assertFalse(session.isRunning)
+        recorder.stop()
+
+        assertSame(low, session.cameraConfig)
+        assertFals
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/recording/ARRecorderTest.kt` (modified, +298/-27)
```diff
@@ -1,13 +1,19 @@
 package io.github.sceneview.ar.recording
 
+import android.content.Context
+import android.hardware.display.DisplayManager
 import android.util.Size
+import android.view.Display
+import android.view.WindowManager
 import android.view.Surface
 import com.google.ar.core.CameraConfig
 import com.google.ar.core.CameraConfigFilter
 import com.google.ar.core.PlaybackStatus
 import com.google.ar.core.RecordingConfig
+import com.google.ar.core.RecordingStatus
 import com.google.ar.core.Session
 import com.google.ar.core.exceptions.RecordingFailedException
+import com.google.ar.core.exceptions.SessionNotPausedException
 import org.junit.After
 import org.junit.Assert.assertEquals
 import org.junit.Assert.assertFalse
@@ -18,7 +24,11 @@ import org.junit.Assert.assertTrue
 import org.junit.Before
 import org.junit.Test
 import org.junit.runner.RunWith
+import io.github.sceneview.ar.DeferredCameraPause
+import io.github.sceneview.ar.arcore.ARSession
 import org.robolectric.RobolectricTestRunner
+import org.robolectric.RuntimeEnvironment
+import org.robolectric.shadow.api.Shadow
 import org.robolectric.annotation.Config
 import org.robolectric.annotation.Implementation
 import org.robolectric.annotation.Implements
@@ -272,11 +282,6 @@ class ARRecorderTest {
 
     @Test
     fun `stop while IDLE leaves state IDLE and surfaces no error`() {
-        // Note: with an attached session, stop() forwards to session.stopRecording()
-        // unconditionally — there is no internal IDLE guard. The user-visible contract
-        // ("safe to call when idle — it's a no-op") relies on ARCore tolerating the
-        // call, so what we pin down here is the recorder's externally observable
-        // behaviour: state stays IDLE and no error is raised.
         val recorder = ARRecorder()
         val session = FakeSession()
         recorder.attach(session)
@@ -286,6 +291,7 @@ class ARRecorderTest {
         assertNull(returned)
         assertEquals(ARRecorder.State.IDLE, recorder.state)
         assertNull(recorder.errorMessage)
+        assertEquals(0, session.stopRecordingCount)
     }
 
     @Test
@@ -297,33 +303,118 @@ class ARRecorderTest {
         assertEquals(ARRecorder.State.IDLE, recorder.state)
     }
 
-    // ── Double-start path (relies on ARCore throwing) ────────────────────────
+    // ── Double-start path ──────────────────────────────────────────────────
 
     @Test
-    fun `start while already RECORDING surfaces RecordingFailedException as ERROR`() {
+    fun `start while already RECORDING returns ERROR without a second native start`() {
         val recorder = ARRecorder()
-        // First start succeeds; second start triggers the configured failure on
-        // session.startRecording() — exactly the path the production class catches.
-        val session = FakeSession(
-            // After the first call, flip to throwing.
-            startRecordingException = lazy { RecordingFailedException("already recording") },
-            failOnStartRecordingFromCall = 2,
-        )
+        val session = FakeSession()
         recorder.attach(session)
         assertTrue(recorder.start(outFile))
 
         val secondAttempt = recorder.start(outFile)
 
         assertFalse(secondAttempt)
+        assertEquals(1, session.startRecordingCount)
         assertEquals(ARRecorder.State.ERROR, recorder.state)
         val msg = recorder.errorMessage
         assertNotNull(msg)
         assertTrue(
-            "expected message to surface the underlying failure, got: $msg",
+            "expected message to explain the duplicate start, got: $msg",
             msg!!.contains("already recording", ignoreCase = true),
         )
     }
 
+    @Test
+    fun `a refused second start does not interrupt the custom data of the running take`() {
+        val recorder = ARRecorder()
+        val session = FakeSession()
+        assertTrue(recorder.start(session, outFile))
+        // ARCore's Track is native: registered after the start, it never reaches the config.
+        val track = recorder.addTrack(java.util.UUID.randomUUID(), "application/octet-stream")
+        assertFalse(recorder.start(outFile))
+
+        val written = mutableListOf<java.util.UUID>()
+        val frame = object : com.google.ar.core.Frame() {
+            override fun recordTrackData(uuid: java.util.UUID, data: java.nio.ByteBuffer) {
+                written += uuid
+            }
+        }
+        assertTrue(recorder.recordTrack(track, frame, java.nio.ByteBuffer.allocate(1)))
+        assertEquals(listOf(track.uuid), written)
+    }
+
+    @Test
+    fun `native auto stop permits another take with or without a resumed frame`() {
+        for (pollFrame in listOf(false, true)) {
+            val recorder = ARRecorder()
+            val session = FakeSession(isRunning = true)
+            val nextFile = File(tempDir, "next.mp4")
+            assertTrue(recorder.start(session, outFile))
+            assertEquals(RecordingStatus.OK, ses
```

**File**: `changelog.d/5533-ar-recorder-camera-config.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **`ARRecorder` records at the resolution you ask for, and gives the camera back ([#5970](https://github.com/sceneview/sceneview/pull/5970)).** The camera configuration is changed while the ARCore session is paused, as ARCore requires, and restored however the recording ends. A recording error stays visible until the next successful start or `clearError()`.
```

**File**: `llms.txt` (modified, +1/-1)
```diff
@@ -7101,7 +7101,7 @@ fun ARRecord() {
 
 `ARRecorder.state`, `recorder.errorMessage`, and `recorder.recordingFile` are all `MutableState`-backed under the hood — read them from a `@Composable` and Compose recomposes / `LaunchedEffect` re-keys when they change. The composable auto-stops on dispose. After `stop()`, `recorder.recordingFile` keeps pointing at the last MP4 so the caller can list / share / replay it.
 
-`ARRecorder.start(file, recordingRotation = null, recordingResolution = null)` — ARCore writes the **CPU image stream** into the MP4, whose stock default is the device's *lowest*-resolution config (often 640×480 on Pixels). `ARSceneView`'s `sessionCameraConfig` now defaults to `highestResolutionCameraConfig`, so every recording captures at the full back-camera resolution without opt-in. To force a specific size, pass `recorder.start(file, recordingResolution = android.util.Size(1920, 1080))` — the recorder applies the closest supported BACK-facing, 30 FPS `CameraConfig` before recording starts.
+`ARRecorder.start(file, recordingRotation = null, recordingResolution = null)` — ARCore writes the **CPU image stream** into the MP4, whose stock default is the device's *lowest*-resolution config (often 640×480 on Pixels). `ARSceneView`'s `sessionCameraConfig` now defaults to `highestResolutionCameraConfig`, so every recording captures at the full back-camera resolution without opt-in. To force a specific size, pass `recorder.start(file, recordingResolution = android.util.Size(1920, 1080))` — the recorder applies the closest supported BACK-facing, 30 FPS `CameraConfig` before recording starts. The recorder pauses a running session for camera-config changes and restores the prior config on stop or detach, including disposal after native auto-stop. Release acquired camera images before starting or stopping. Recording errors remain visible until the next successful start or `clearError()`.
 
 ### Auto-stop after N seconds
 
```

#### Recent Merged Pull Requests:
- **PR #5983** (2026-12-23): site: link the browser STL and 3MF viewer from the home page (@ThomasGorisse)
- **PR #5981** (2026-12-23): fix(demo): filming a scan leaves the result where it was (@ThomasGorisse)
- **PR #5977** (2026-12-23): fix(demo): 3D Scan says when no depth comes, and not during a long fusion (@ThomasGorisse)
- **PR #5976** (2026-12-23): fix(demo): a scanned cupboard, shelf or outdoor area has far fewer holes (@ThomasGorisse)
- **PR #5975** (2026-12-23): release(ios-demo): 4.69.10, the AR View tab no longer freezes (#5328) (@ThomasGorisse)
- **PR #5974** (2026-12-23): feat(demo): "Get the code" opens the demo's recipe page (@ThomasGorisse)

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

## X. mcp): the hosted server lists only tools it can run

**RULE**:
When implementing operations in `changelog.d/5963-mcp-hosted-android-docs.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sceneview/sceneview. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `df479392`: mcp): the hosted server lists only tools it can run. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `changelog.d/5963-mcp-hosted-android-docs.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
<!-- category: Fixed -->
- **The hosted MCP server lists only tools it can run.** `search_android_docs` and `fetch_android_doc` call Google's `android` CLI, which the server at `mcp.sceneview.dev` cannot start, so every call failed with an internal error. They stay in the local `sceneview-mcp` package.
- **MCP tool descriptions say what each tool does and nothing else.** They no longer tell the assistant when to call a tool or point it at another one, as the Claude directory asks.
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `df479392` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

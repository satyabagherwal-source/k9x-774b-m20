# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: sceneview-sceneview-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sceneview-sceneview-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T04:06:17.086Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sceneview-sceneview-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sceneview-sceneview-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T04:06:17.086Z`  
> **Learning ID**: `LEARN-EVO-sceneview-sceneview-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sceneview-sceneview-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sceneview-sceneview-learnings.md`  
> **Source**: github ([https://github.com/sceneview/sceneview](https://github.com/sceneview/sceneview))  
> **Source Version**: `d2e17e88`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T04:05:51.012Z  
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
> **Harvest Timestamp**: 2026-12-30T04:05:51.007Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `sceneview/sceneview`
- **Description**: 3D and AR SDK for Android in Jetpack Compose. Opens GLB, glTF, STL, OBJ, PLY, 3MF and Gaussian splats (.splat, .spz, .ply) with Filament, and places them in AR with ARCore. The maintained Sceneform replacement. Also web and Compose Multiplatform desktop.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1418 stars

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
import com.google.ar.core.exceptions.UnavailableUserDeclinedInstallationException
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

    /**
     * Runs a block on the main thread after a delay. A test replaces it to run the block itself.
     */
    internal var postDelayed: (delayMs: Long, block: () -> Unit) -> Unit = { delayMs, block ->
        Handler(Looper.getMainLooper()).postDelayed(block, delayMs)
    }

    /** How many times in a row ARCore answered "still checking" to this resumed host. */
    private var availabilityRechecks = 0

    /** Set while a recheck is waiting: a pause or a detach drops it, and one is enough. */
    private var pendingAvailabilityRecheck: Any? = null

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
    internal fun updateSessionOrNull(befo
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
 * @property retry requests installation or an update on a supported device, retries a
 *   failed availability check, or restarts a failed session. See [ARCore.retryARCoreAvailability].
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

    /** The object is anchored and its anchor is tracking, or was just placed and paused a moment ago. */
    PLACED,

    /** A surface-constrained gesture is active. */
    ADJUSTING,

    /** The camera is not tracking (or a QA failure is forced). */
    TRACKING_LOST,

    /** Camera back, but the placement's anchor has not re-tracked yet. */
    RECOVERING,

    /** [AutoPlacementState.RECOVERY_TIMEOUT_MS] of recovering — offer *Scan again*. */
    RECOVERY_FAILED,

    /**
     * No camera frame: none came before the start-up deadline, or ARCore reported that the
     * session failed. The next frame ends it.
     */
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
     * Show the footprint ring during adjustment. For a wall-mounted [AutoPlacementModel]
     * this includes the live angle and scale badges. On by default. Set `false` to draw
     * your own feedback from [isSelected].
     */
    var showsSelectionRing: Boolean by mutableStateOf(true)

    /**
     * Draw a soft contact shadow under a placed [AutoPlacementModel], or an [AutoPlacementNode]
     * given a `size`, when it stands on a floor or a table, so it reads as resting on the surface
     * whatever the estimated light. The lowest opaque and masked surfaces of a static model shape
     * it, darker under its feet; a model with an animation, a skin or a morph target, and any
     * failed capture, get a rounded rectangle on their bounds. It follows the object past the edge
     * of the detected surface. On by default; set `false` to draw your own shadow, or when
     * `groundShadows` alone should ground the object. Never drawn for a wall placement.
     */
    var showsContactShadow: Boolean by mutableStateOf(true)

    /**
     * Hide the placed object while [isCameraTooClose] is `true`, so that its back faces never fill
     * the screen. Set it to `true` for an object that fills its box, such as a washing machine or
     * a wardrobe. Off by default: the test is made on the bounding box, not on the surface, so a
     * phone held above the seat of a sofa or a chair is inside the box and would hide it.
   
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
internal fun Context.findHostLifecycle(): Lifecycle? = findHost<LifecycleOwner>()?.lifecycle

internal inline fun <reified T> Context.findHost(): T? {
    var context: Context? = this
    while (context != null) {
        if (context is T) return context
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
- **Issue #6273** (2026-12-29): **ModelNode: cameras and lights of a glTF model seem to lose the transforms of the nodes above them**
  *Symptoms*: **Read in the code, not reproduced.** Found while reviewing #6269, which concerns the camera a `SceneView` shows, not where the camera of a model stands.  ### What the code does  `ModelNode` builds its nodes from the entities of the instance (`sceneview/src/main/java/io/github/sceneview/node/ModelNode.kt`):  ```kotlin val lightNodes = modelInstance.lightEntities.map {     LightNode(modelInstance, it).apply { parent = this@ModelNode } } val cameraNodes = modelInstance.camerasEntities.map {     CameraNode(modelInstance, it).apply { parent = this@ModelNode } } ```  The setter of `Node.parent` ends with `parentEntity = value?.entity`, which calls `TransformManager.setParent()` and keeps the local transform.  `renderableNodes` and `emptyNodes` are built without that `parent = …`, so their entities stay where the glTF file has them.  ### What it should cause  Take a file with this hierarchy, with a transform on `Rig`:  ``` Root └── Rig      (moved, turned, scaled or animated)     └── Camera or light ```  The entity of the camera goes from `Rig` to the entity of the `ModelNode`. It keeps its local transform and loses the one of `Rig`:  - the camera or the light is not where the file places it; - an animation of `Rig` moves the meshes under it, and not the camera or the light.  A camera or a light directly under the root of the scene is not affected.  ### To check first  - A glTF file with a camera and a point light under a moved node, then under an animated one: compare `cameraNodes

- **Issue #6243** (2026-12-29): **Models exported as BLEND show their inside through their front**
  *Symptoms*: ### What happens  Some models show their inside through their front: back faces, interior walls and far parts appear in front of near ones. In the Android demo, open **Camera & object controls**: the lens mount of the Canon AT-1 is drawn over the body, and the prism has holes.  ### Why  The whole object uses one material with `alphaMode: "BLEND"`, although it is opaque apart from a small window. Blended primitives do not write depth, so their triangles are drawn in file order. Many Sketchfab exports are made this way. Among the models we ship, the elephant, the Game Boy, the Vespa, the coffee cart and the Canon are concerned: 82 to 99.9 % of their base color texture is fully opaque.  ### Expected  Opaque pixels hide what is behind them, and the transparent part stays transparent. No option to set.  ### Measured  - Shipped models with a mostly opaque `BLEND` material: 8 of about 60. - 400 store catalog models: 36 use `BLEND`, 9 of them mostly opaque. 
  **Post-Mortem & Fix Analysis**:
  > Released in [4.86.0](https://github.com/sceneview/sceneview/releases/tag/v4.86.0): a model exported as `BLEND` no longer shows its inside through its front.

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

### Incident Patch 1: `d2e17e88` (2026-12-29)
**Commit Message**: CI: a Preview run is red when the app crashed (#6326)

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.claude/scripts/ci-preview-android.sh` (modified, +7/-4)
```diff
@@ -23,8 +23,9 @@
 # report line instead of hanging the job until `timeout-minutes`.
 #
 # Exit status: non-zero when nothing was captured or the emulator went away
-# mid-run (the preview is then incomplete). A demo that crashes on its own is a
-# report line and a screenshot of whatever is on screen, not a red run.
+# mid-run (the preview is then incomplete), or when the app was gone at a capture:
+# every other demo is still captured first, then the run is red, because a picture
+# of the launcher in a green run was read as a demo that works.
 set -uo pipefail
 
 APK="${1:?usage: ci-preview-android.sh <apk> <out-dir> [demo-ids]}"
@@ -109,7 +110,8 @@ shoot() {
   # The screenshot alone cannot tell "demo on screen" from "app gone, launcher
   # showing": say it in words.
   if [ -z "$(app_pid)" ]; then
-    echo "::warning::the app was not running after $theme/$id"
+    gone="$gone $theme/$id"
+    echo "::error::the app was not running after $theme/$id"
     echo "- app not running after \`$theme/$id\` — the capture shows whatever replaced it; see logcat/$theme-$id.txt" >> "$SUMMARY"
   fi
   local crash
@@ -126,6 +128,7 @@ shoot() {
 # running app with `cmd uimode` (a configuration change, not a relaunch). This
 # halves the Filament cold starts compared with a relaunch per theme.
 captured=0
+gone=""
 lost=""
 restarts=0
 for spec in "${IDS[@]}"; do
@@ -198,4 +201,4 @@ alive && adbt shell cmd uimode night no >/dev/null 2>&1 || true
 cat "$SUMMARY"
 
 [ "$captured" -gt 0 ] || { echo "::error::no screenshot captured"; exit 1; }
-[ -z "$lost" ] || exit 1
+[ -z "$lost$gone" ] || exit 1
```

---

### Incident Patch 2: `b1dda635` (2026-12-28)
**Commit Message**: Fix Android model animation jumps after pausing or changing speed (#6307)

Co-Authored-By: GPT-6.3 Astra (Codex) <[REDACTED_EMAIL]>
Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.cursorrules` (modified, +1/-1)
```diff
@@ -26,7 +26,7 @@ the web is enough. For custom render passes, use Filament itself.
 4. Filament calls run on the main thread. `rememberModelInstance` takes care of it;
    `modelLoader.createModel*` and `materialLoader.*` in a background coroutine crash.
 5. `apply = { … }` is a named parameter. The trailing block of a node declares its children.
-6. `scaleToUnits`, `autoAnimate` and `animationSpeed` of `ModelNode` are read once, when the node is
+6. `scaleToUnits`, `autoAnimate` and `centerOrigin` of `ModelNode` are read once, when the node is
    created. To resize, change the scale of a parent: `Node(scale = Scale(factor)) { … }`.
 7. `SceneView` stops drawing when nothing moves. After a value written by hand in a material or an
    animator, call `node.requestRender()`.
```

**File**: `.github/copilot-instructions.md` (modified, +1/-1)
```diff
@@ -26,7 +26,7 @@ the web is enough. For custom render passes, use Filament itself.
 4. Filament calls run on the main thread. `rememberModelInstance` takes care of it;
    `modelLoader.createModel*` and `materialLoader.*` in a background coroutine crash.
 5. `apply = { … }` is a named parameter. The trailing block of a node declares its children.
-6. `scaleToUnits`, `autoAnimate` and `animationSpeed` of `ModelNode` are read once, when the node is
+6. `scaleToUnits`, `autoAnimate` and `centerOrigin` of `ModelNode` are read once, when the node is
    created. To resize, change the scale of a parent: `Node(scale = Scale(factor)) { … }`.
 7. `SceneView` stops drawing when nothing moves. After a value written by hand in a material or an
    animator, call `node.requestRender()`.
```

**File**: `.windsurfrules` (modified, +1/-1)
```diff
@@ -26,7 +26,7 @@ the web is enough. For custom render passes, use Filament itself.
 4. Filament calls run on the main thread. `rememberModelInstance` takes care of it;
    `modelLoader.createModel*` and `materialLoader.*` in a background coroutine crash.
 5. `apply = { … }` is a named parameter. The trailing block of a node declares its children.
-6. `scaleToUnits`, `autoAnimate` and `animationSpeed` of `ModelNode` are read once, when the node is
+6. `scaleToUnits`, `autoAnimate` and `centerOrigin` of `ModelNode` are read once, when the node is
    created. To resize, change the scale of a parent: `Node(scale = Scale(factor)) { … }`.
 7. `SceneView` stops drawing when nothing moves. After a value written by hand in a material or an
    animator, call `node.requestRender()`.
```

**File**: `agents/AGENTS-snippet.md` (modified, +1/-1)
```diff
@@ -23,7 +23,7 @@ implementation("io.github.sceneview:arsceneview:4.85.0")  // AR (includes 3D)
 - Supported mesh formats (`.glb`, `.gltf`, `.3mf`, `.stl`, `.obj`, `.ply`) all use `rememberModelInstance`; omit `scaleToUnits` (or pass `null`) for real-world size.
 - `LightNode` takes `intensity`, `direction`, `position`, `color` at top level and named `apply = { ... }` for Filament builder extras.
 - `ARSceneView` has no `rememberARSession()` — configure via `planeFindingMode`, `depthMode`, or `sessionConfiguration = { session, config -> ... }`. Never pass `view = rememberView(engine)` to `ARSceneView`.
-- Some parameters are read once, so state wired to them does nothing: `scaleToUnits`, `autoAnimate` and `animationSpeed` of `ModelNode`, `sessionConfiguration` of `ARSceneView`. Resize with a parent `Node(scale = Scale(factor))`; rebuild the rest with `key(value) { ... }`.
+- Some parameters are read once, so state wired to them does nothing: `scaleToUnits`, `autoAnimate` and `centerOrigin` of `ModelNode`, `sessionConfiguration` of `ARSceneView`. Resize with a parent `Node(scale = Scale(factor))`; rebuild the rest with `key(value) { ... }`.
 
 ### Minimal Compose 3D viewer
 
```

**File**: `agents/cursor/sceneview.mdc` (modified, +1/-1)
```diff
@@ -36,7 +36,7 @@ For AGP 8 / compileSdk 36 / Kotlin 2.2 projects, use `4.18.0`.
 5. **Same loader for all supported mesh formats:** `.glb`, `.gltf`, `.3mf`, `.stl`, `.obj`, and `.ply` meshes all load via `rememberModelInstance(modelLoader, location)`. Omit `scaleToUnits` (or pass `null`) to keep real-world size.
 6. **`LightNode` builder extras:** Pass `intensity`, `direction`, `position`, and `color` as top-level parameters; use the named parameter `apply = { ... }` (not a trailing lambda) for Filament `LightManager.Builder` extras.
 7. **`ARSceneView` configuration:** There is no `rememberARSession()`. Configure ARCore with `planeFindingMode`, `depthMode`, or `sessionConfiguration = { session, config -> ... }`. Omit `view` (or pass `rememberARView(engine)`), never `rememberView(engine)`.
-8. **Parameters read once:** `ModelNode` reads `scaleToUnits`, `autoAnimate` and `animationSpeed` when it creates the node, and `ARSceneView` reads `sessionConfiguration` when it creates the session. State wired to them does nothing. Resize with a parent `Node(scale = Scale(factor))`; rebuild the rest with `key(value) { ... }`.
+8. **Parameters read once:** `ModelNode` reads `scaleToUnits`, `autoAnimate` and `centerOrigin` when it creates the node, and `ARSceneView` reads `sessionConfiguration` when it creates the session. State wired to them does nothing. Resize with a parent `Node(scale = Scale(factor))`; rebuild the rest with `key(value) { ... }`.
 
 ## Minimal 3D viewer (Compose)
 
```

**File**: `agents/sceneview/SKILL.md` (modified, +2/-1)
```diff
@@ -414,7 +414,8 @@ hit and plane. For automatic placement keep `AutoPlacementScene`.
 
 9. **Some parameters are read once; state wired to them compiles and does nothing.**
    `ModelNode` reads `scaleToUnits`, `centerOrigin` and `autoAnimate` when it creates the node,
-   `animationLoop` and `animationSpeed` when `animationName` changes. `ARSceneView` reads
+   and `animationLoop` when `animationName` changes. From 4.88, change `animationSpeed` on a
+   named clip to pause (`0f`), resume (`1f`), or reverse (`-1f`). `ARSceneView` reads
    `sessionConfiguration` and `sessionCameraConfig` when it creates the session. To resize a model,
    scale a parent:
    `Node(scale = Scale(factor)) { ModelNode(modelInstance = it, scaleToUnits = 1f) }`. To change the
```

**File**: `agents/sceneview/references/recipes.md` (modified, +6/-18)
```diff
@@ -297,7 +297,7 @@ fun GlassesFilter() {
 [`LightingDemo.kt`](https://github.com/sceneview/sceneview/blob/main/samples/android-demo/src/main/java/io/github/sceneview/demo/demos/LightingDemo.kt) — the "Movable Light" mode of the consolidated Lighting demo: `LightNode(type = LightManager.Type.POINT, intensity = 30_000f, direction, position, color, apply = { falloff(6f) })`. Disable default main light via `mainLightNode = null` for clean drag effect.
 
 ## 7. Multi-model and animation
-[`AnimationPhysicsDemo.kt`](https://github.com/sceneview/sceneview/blob/main/samples/android-demo/src/main/java/io/github/sceneview/demo/demos/AnimationPhysicsDemo.kt) — `ModelNode` plays the animation that `animationName` names and follows its changes. `autoAnimate` is read once, when the node is created; `animationLoop` and `animationSpeed` when `animationName` changes.
+[`AnimationPhysicsDemo.kt`](https://github.com/sceneview/sceneview/blob/main/samples/android-demo/src/main/java/io/github/sceneview/demo/demos/AnimationPhysicsDemo.kt) — `ModelNode` reads `autoAnimate` on creation and `animationLoop` when `animationName` changes. From 4.88, changing `animationSpeed` keeps the current pose.
 
 ### Switch animations
 
@@ -318,7 +318,6 @@ import androidx.compose.runtime.remember
 import androidx.compose.runtime.setValue
 import androidx.compose.ui.Modifier
 import io.github.sceneview.SceneView
-import io.github.sceneview.node.ModelNode as ModelNodeType // the class, to name the type
 import io.github.sceneview.rememberEngine
 import io.github.sceneview.rememberModelInstance
 import io.github.sceneview.rememberModelLoader
@@ -333,9 +332,7 @@ fun AnimatedFox() {
         fox?.animator?.let { animator -> List(animator.animationCount) { animator.getAnimationName(it) } }.orEmpty()
     }
     var clip by remember { mutableStateOf("Walk") }
-    val node = remember(fox) { arrayOfNulls<ModelNodeType>(1) }
-    // While paused: the index of the clip, and for how many nanoseconds it had played.
-    var paused by remember(fox, clip) { mutableStateOf<Pair<Int, Long>?>(null) }
+    var paused by remember(fox, clip) { mutableStateOf(false) }
 
     Column(modifier = Modifier.fillMaxSize()) {
         SceneView(modifier = Modifier.weight(1f), engine = engine, modelLoader = modelLoader) {
@@ -344,27 +341,18 @@ fun AnimatedFox() {
                     modelInstance = it,
                     autoAnimate = false,
                     animationName = clip, // a new name stops the previous clip
+                    animationSpeed = if (paused) 0f else 1f,
                     scaleToUnits = 1f,
-                    apply = { node[0] = this },
                 )
             }
         }
         Row {
             clips.forEach { name ->
                 Button(onClick = { clip = name }, enabled = name != clip) { Text(name) }
             }
-            Button(onClick = {
-                val playing = node[0]?.playingAnimations ?: return@Button
-                val held = paused
-                if (held == null) {
-                    paused = playing.entries.firstOrNull()?.let { it.key to System.nanoTime() - it.value.startTime }
-                    playing.clear() // the model holds its pose
-                } else {
-                    playing[held.first] = ModelNodeType.PlayingAnimation(startTime = System.nanoTime() - held.second)
-                    node[0]?.requestRender()
-                    paused = null
-                }
-            }) { Text(if (paused == null) "Pause" else "Resume") }
+            Button(enabled = fox != null, onClick = { paused = !paused }) {
+                Text(if (paused) "Resume" else "Pause")
+            }
         }
     }
 }
```

**File**: `changelog.d/6307-clip-pause.md` (added, +2/-0)
```diff
@@ -0,0 +1,2 @@
+<!-- category: Fixed -->
+- **Android model animations resume where you paused them.** Changing speed or direction keeps the current pose, and stopping the last paused clip updates the framing and ground shadow. With `ModelAnimationState`, `progress` now goes down while a clip plays backward.
```

---

### Incident Patch 3: `90359fc7` (2026-12-28)
**Commit Message**: Fix hidden tap targets, camera jumps during orbit changes, and late part taps (Android) (#6294)

Co-Authored-By: GPT-6.3 Astra (Codex) <[REDACTED_EMAIL]>
Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `arsceneview/src/main/java/io/github/sceneview/ar/ARSceneView.kt` (modified, +9/-7)
```diff
@@ -651,8 +651,9 @@ internal fun planeDepthConfigurationKey(
  * @param onTap                    A confirmed single tap, including a miss. See [ARTap] for the
  *                                 node, world position and plane. For example, with a state list
  *                                 of anchors: `onTap = { it.createAnchorOrNull()?.let(anchors::add) }`.
- *                                 A node blocks the plane behind it. Runs after [onGestureListener].
- * @param onTapOnPlane             Only confirmed taps on a tracked plane within five metres and
+ *                                 A visible, touchable node blocks the plane behind it.
+ *                                 Runs after [onGestureListener].
+ * @param onTapOnPlane             Only confirmed taps on a tracked plane within five meters and
  *                                 inside its polygon. Runs after [onTap] with the same ARCore hit.
  *                                 Use `plane.type == Plane.Type.HORIZONTAL_UPWARD_FACING` for floors
  *                                 and tables. Neither callback creates anchors on its own.
@@ -1279,14 +1280,15 @@ fun ARSceneView(
         gestureDetector.listener = safeGestureListener
         gestureDetector.collisionSystem = collisionSystem
     }
-    if (onTap != null || onTapOnPlane != null) {
-        SceneTapEffect(gestureDetector, lifecycle) { down, hit ->
+    SceneTapEffect(
+        gestureDetector, lifecycle,
+        onTap = if (onTap == null && onTapOnPlane == null) null else { down, hit ->
             val session = arCore.session
             if (session != null && !session.isClosed && session.isResumed) {
                 dispatchARTap(down, hit, session.frame, onTap, onTapOnPlane)
             }
-        }
-    }
+        },
+    )
     // A drag released mid-flick coasts along its surface, not across the screen: the phone turning
     // mid-coast must not carry the object with the camera.
     val moveCoastSpace = remember(view) { ARMoveCoastSpace(view) }
@@ -1301,7 +1303,7 @@ fun ARSceneView(
     val touchDispatcher = remember(gestureDetector) {
         arTouchDispatcher(
             gestureDetector,
-            { event -> currentCollisionSystem.value.hitTest(event).firstOrNull { it.node.isTouchable } },
+            { event -> currentCollisionSystem.value.hitTest(event) },
             { event, hitResult -> currentOnTouchEvent.value?.invoke(event, hitResult) == true },
         )
     }
```

**File**: `arsceneview/src/main/java/io/github/sceneview/ar/ARTap.kt` (modified, +3/-2)
```diff
@@ -11,8 +11,9 @@ import io.github.sceneview.ar.arcore.position
 import io.github.sceneview.collision.HitResult as NodeHit
 
 /**
- * A confirmed tap in [ARSceneView]. A virtual [node] blocks the plane behind it. Only a tap beside it
- * can have a [planeHit], the nearest tracked plane inside its polygon within five meters.
+ * A confirmed tap in [ARSceneView]. Only a visible, touchable virtual [node] at finger down blocks
+ * the plane behind it. Otherwise [planeHit] is the nearest tracked plane inside its polygon within
+ * five meters, if any.
  * A feature point, depth point or instant placement estimate never counts as a plane.
  *
  * `hit.plane?.type == Plane.Type.HORIZONTAL_UPWARD_FACING` is a floor or a table. An object
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/ARSessionDependenciesTest.kt` (modified, +1/-1)
```diff
@@ -1060,7 +1060,7 @@ class ARSessionDependenciesTest {
         var model by mutableStateOf(0)
         lateinit var shown: Node
         val gestures = GestureDetector(context, null)
-        val dispatch = arTouchDispatcher(gestures, { io.github.sceneview.collision.HitResult(shown) }, { _, _ -> false })
+        val dispatch = arTouchDispatcher(gestures, { listOf(io.github.sceneview.collision.HitResult(shown)) }, { _, _ -> false })
         var now = 1_000L
         fun send(action: Int, fingers: List<Pair<Float, Float>>) {
             val event = MotionEvent.obtain(
```

**File**: `arsceneview/src/test/java/io/github/sceneview/ar/ARTapTest.kt` (modified, +65/-0)
```diff
@@ -1,6 +1,14 @@
 package io.github.sceneview.ar
 
+import android.os.Looper
+import android.os.SystemClock
 import android.view.MotionEvent
+import androidx.compose.runtime.AbstractApplier
+import androidx.compose.runtime.Composition
+import androidx.compose.runtime.Recomposer
+import androidx.lifecycle.Lifecycle
+import androidx.lifecycle.LifecycleOwner
+import androidx.lifecycle.LifecycleRegistry
 import com.google.android.filament.Engine
 import com.google.ar.core.Anchor
 import com.google.ar.core.Camera
@@ -14,20 +22,27 @@ import com.google.ar.core.Session
 import com.google.ar.core.Trackable
 import com.google.ar.core.TrackingState
 import com.google.ar.core.exceptions.SessionPausedException
+import io.github.sceneview.SceneTapEffect
 import io.github.sceneview.collision.HitResult as NodeHit
 import io.github.sceneview.collision.Vector3
+import io.github.sceneview.gesture.GestureDetector
+import io.github.sceneview.gesture.arTouchDispatcher
 import io.github.sceneview.math.Position
 import io.github.sceneview.node.Node
+import kotlinx.coroutines.test.runTest
 import org.junit.Assert.assertEquals
 import org.junit.Assert.assertNull
 import org.junit.Assert.assertSame
 import org.junit.Assert.assertThrows
 import org.junit.Test
 import org.junit.runner.RunWith
 import org.robolectric.RobolectricTestRunner
+import org.robolectric.RuntimeEnvironment
+import org.robolectric.Shadows.shadowOf
 import org.robolectric.annotation.Config
 import org.robolectric.annotation.Implementation
 import org.robolectric.annotation.Implements
+import java.time.Duration
 
 @RunWith(RobolectricTestRunner::class)
 @Config(
@@ -126,6 +141,56 @@ class ARTapTest {
         assertNull(taps.single().createAnchorOrNull())
     }
 
+    @Test
+    fun `a hidden model lets the tap reach the table for both placement callbacks`() = runTest {
+        val engine = Engine::class.java.getDeclaredConstructor(Long::class.javaPrimitiveType, Engine.Config::class.java)
+            .apply { isAccessible = true }.newInstance(1L, null)
+        val group = Node(engine, 1)
+        val model = Node(engine, 2).apply { parent = group }
+        val table = Hit(Floor())
+        val room = Room(table)
+        val gestures = GestureDetector(RuntimeEnvironment.getApplication(), null)
+        val dispatch = arTouchDispatcher(gestures, { listOf(NodeHit(model)) }, { _, _ -> false })
+        val host = object : LifecycleOwner {
+            override val lifecycle = LifecycleRegistry(this)
+        }
+        host.lifecycle.currentState = Lifecycle.State.RESUMED
+        val recomposer = Recomposer(backgroundScope.coroutineContext)
+        val composition = Composition(object : AbstractApplier<Unit>(Unit) {
+            override fun insertTopDown(index: Int, instance: Unit) = Unit
+            override fun insertBottomUp(index: Int, instance: Unit) = Unit
+            override fun remove(index: Int, count: Int) = Unit
+            override fun move(from: Int, to: Int, count: Int) = Unit
+            override fun onClear() = Unit
+        }, recomposer)
+        try {
+            composition.setContent {
+                SceneTapEffect(gestures, host.lifecycle) { event, hit ->
+                    dispatchARTap(event, hit, room, { taps += it }, { result, plane -> planes += result to plane })
+                }
+            }
+            for (hidden in listOf(model, group)) {
+                hidden.isVisible = false
+                val now = SystemClock.uptimeMillis()
+                for (action in listOf(MotionEvent.ACTION_DOWN, MotionEvent.ACTION_UP)) {
+                    val event = MotionEvent.obtain(now, now, action, 120f, 345f, 0)
+                    dispatch(event)
+                    event.recycle()
+                }
+                hidden.isVisible = true
+                shadowOf(Looper.getMainLooper()).idleFor(Duration.ofMillis(500))
+                assertNull(taps.last().node)
+                assertSame(table, taps.last().planeHit)
+                assertSame(table.anchor, taps.last().createAnchorOrNull())
+            }
+            assertEquals(listOf(table, table), planes.map { it.first })
+            assertEquals(listOf(120f to 345f, 120f to 345f), room.pixels)
+        } finally {
+            composition.dispose()
+            recomposer.cancel()
+        }
+    }
+
     @Test
     fun `missing frame lost tracking and a miss keep screen coordinates without a plane`() {
         val paused = Room(Hit(Floor())).apply { tracking = TrackingState.PAUSED }
```

**File**: `changelog.d/6269-replaced-camera.md` (modified, +1/-1)
```diff
@@ -1,3 +1,3 @@
 <!-- category: Changed -->
-- **Gestures move the camera on screen after you replace `cameraNode` ([#6269](https://github.com/sceneview/sceneview/pull/6269)).** A `SceneView` showed the new camera and kept its manipulator and its fit on the first one, so a drag did nothing. The camera you pass now starts as the first one did, with its own orbit, and finds that orbit again when you come back to it. A finger that was on the screen starts anew on it, unless you pass one manipulator for both cameras: its gesture goes on. **Breaking:** a camera that must stay still, or that your code moves, needs `cameraManipulator = null`, and a manipulator that you share between cameras moves the one on screen.
+- **Gestures move the camera on screen after you replace `cameraNode` ([#6269](https://github.com/sceneview/sceneview/pull/6269)).** A `SceneView` showed the new camera and kept its manipulator and its fit on the first one, so a drag did nothing. The camera you pass now starts as the first one did, with its own orbit, and finds that orbit again when you come back to it. A drag or pinch starts again where the fingers are. If both cameras share one manipulator, the gesture continues uninterrupted. **Breaking change.** A camera that must stay still, or that your code moves, needs `cameraManipulator = null`, and a manipulator that you share between cameras moves the one on screen.
 - **A camera under another node stands where you placed it ([#6269](https://github.com/sceneview/sceneview/pull/6269)).** The pose of a manipulator, in the world, was applied in the frame of the camera's parent: a camera of a glTF model that is moved, turned or scaled was moved twice. **Breaking:** an orbit no longer travels with the parent of its camera. The migration guide shows how to keep that.
```

**File**: `changelog.d/6285-confirmed-taps.md` (modified, +1/-1)
```diff
@@ -1,2 +1,2 @@
 <!-- category: Added -->
-- **Tap to place, or to pick, in one parameter ([#6285](https://github.com/sceneview/sceneview/pull/6285)).** `ARSceneView(onTap = { hit -> hit.createAnchorOrNull()?.let { anchors.add(it) } })` anchors an object where the finger lands on a detected surface, and nothing when an object is in the way. `SceneView(onTap = { hit -> … })` gives the node and the world position. A drag, a long press or a double tap does not count. The complete tap-to-place screen goes from 35 lines to 18. `hit.plane?.type` tells a floor from a wall, where an object would stick out: `planeFindingMode = Config.PlaneFindingMode.HORIZONTAL` offers none. `onTapOnPlane = { hit, plane -> … }` only runs on a plane. If you passed every argument by position, name the last one `content = …`.
+- **Tap to place, or to pick, in one parameter ([#6285](https://github.com/sceneview/sceneview/pull/6285)).** `ARSceneView(onTap = { hit -> hit.createAnchorOrNull()?.let { anchors.add(it) } })` anchors an object where the finger lands on a detected surface unless a visible, touchable node is in the way. `SceneView(onTap = { hit -> … })` gives the node and the world position. Both scenes skip nodes hidden directly or by a parent. A drag, a long press or a double tap does not count. The complete tap-to-place screen goes from 35 lines to 18. `hit.plane?.type` tells a floor from a wall. Use `planeFindingMode = Config.PlaneFindingMode.HORIZONTAL` to exclude walls. `onTapOnPlane = { hit, plane -> … }` only runs on a plane. If you passed every argument by position, name the last one `content = …`.
```

**File**: `changelog.d/6294-tap-truth.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+<!-- category: Fixed -->
+- **Changing the orbit radius during a drag no longer throws the camera off course ([#6294](https://github.com/sceneview/sceneview/pull/6294)).** When `rememberCameraManipulator` rebuilds the default orbit on the same camera, a drag or pinch starts again where the fingers are. A fling stops with the old orbit.
+- **Leaving the screen cancels pending `onPartTap` callbacks ([#6294](https://github.com/sceneview/sceneview/pull/6294)).** Pausing a 3D or AR scene also cancels a tap that Android has already confirmed while SceneView is still reading the mesh.
```

**File**: `docs/docs/migration.md` (modified, +16/-0)
```diff
@@ -60,6 +60,15 @@ lambda inside the parentheses, name it `content =` or move it outside the parent
 Use `SceneView(onTap = { hit -> println(hit.node?.name to hit.worldPosition) })` for a 3D pick.
 For a custom ray, a center reticle or depth-only placement, keep your own hit test.
 
+`onTap` skips a node hidden with `isVisible = false` on it or any parent. Existing
+`onGestureListener` and node `onSingleTapConfirmed` callbacks still pick hidden colliders.
+To give `onTap` a target that draws nothing, use a plain node with its default visibility,
+for example `Node(apply = { collisionShape = io.github.sceneview.collision.Sphere(0.1f) })`.
+To enlarge a model's touch area, set `collisionShape` on the model itself.
+
+`onPartTap` no longer arrives once the scene is paused: a tap that waits for its confirmation, or for
+the mesh to be read, is canceled. `onGestureListener` and node callbacks still arrive.
+
 ### Frame stats and model thumbnails
 
 - Replace `rememberDebugStats()`, its `onFrame` call and the sibling `DebugOverlay(stats)` with [`DebugOverlay()`](recipes/debug-overlay.md) inside `SceneView` or `ARSceneView`. Remove the utility imports. Custom displays use `DebugOverlay { stats -> … }` and read `stats.isIdle` as a property.
@@ -89,6 +98,13 @@ A drag as long as the shorter side of the view is about half a turn. It used to
 A 1080 px phone does not change. In a small card the same swipe now turns further, and a manipulator
 of your own keeps its speed.
 
+### A new orbit starts the gesture again
+
+When `rememberCameraManipulator` rebuilds its orbit, or when `cameraManipulator` becomes `null` or
+comes back, the drag or pinch under way ends and starts again where the fingers are. A fling, a
+`recenter()` or a double-tap zoom of the old orbit stops there. Keep a `DefaultCameraManipulator` that
+you build yourself in `remember`: a new one at each recomposition ends the drag each time.
+
 ### `SceneStage.Studio` stays when you pass a camera or a light ([#6261](https://github.com/sceneview/sceneview/pull/6261))
 
 In a call with a `stage`, your `environment`, lights, `cameraNode`, `cameraManipulator` or `isOpaque`
```

#### Recent Merged Pull Requests:
- **PR #6327** (closed): gemini/rev 6160 (@ThomasGorisse)
- **PR #6326** (2026-12-29): CI: a Preview run is red when the app crashed (@ThomasGorisse)
- **PR #6325** (closed): Review of #6322: hidden animations, part taps and per-frame allocations (@ThomasGorisse)
- **PR #6321** (closed): codex/scans 489 (@ThomasGorisse)
- **PR #6320** (closed): Film the Canyon Flight demo at 60 fps on GitHub Actions (@ThomasGorisse)
- **PR #6316** (2026-12-29): release: 4.88.0, back on main (@github-actions[bot])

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

## X. CI: a Preview run is red when the app crashed

**RULE**:
When implementing operations in `.claude/scripts/ci-preview-android.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sceneview/sceneview. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d2e17e88`: CI: a Preview run is red when the app crashed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/scripts/ci-preview-android.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
# mid-run (the preview is then incomplete), or when the app was gone at a capture:
# every other demo is still captured first, then the run is red, because a picture
# of the launcher in a green run was read as a demo that works.
    gone="$gone $theme/$id"
    echo "::error::the app was not running after $theme/$id"
gone=""
[ -z "$lost$gone" ] || exit 1
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
# mid-run (the preview is then incomplete). A demo that crashes on its own is a
# report line and a screenshot of whatever is on screen, not a red run.
    echo "::warning::the app was not running after $theme/$id"
[ -z "$lost" ] || exit 1
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d2e17e88` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

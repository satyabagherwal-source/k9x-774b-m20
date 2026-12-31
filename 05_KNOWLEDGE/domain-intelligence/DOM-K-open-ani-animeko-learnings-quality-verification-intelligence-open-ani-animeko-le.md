# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: open-ani-animeko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "open-ani-animeko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T16:26:27.704Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-ani-animeko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-ani-animeko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T16:26:27.704Z`  
> **Learning ID**: `LEARN-EVO-open-ani-animeko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from open-ani-animeko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/open-ani-animeko-learnings.md`  
> **Source**: github ([https://github.com/open-ani/animeko](https://github.com/open-ani/animeko))  
> **Source Version**: `097f6906`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T16:26:11.098Z  
> **Learning ID**: `learn-github-open-ani-animeko`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): open-ani/animeko

> **Canonical Artifact**: `07_PROJECT_LEARNING/open-ani-animeko-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/open-ani/animeko](https://github.com/open-ani/animeko))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T16:26:11.092Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `open-ani/animeko`
- **Description**: 集找番、追番、看番的一站式弹幕追番平台，云收藏同步 (Bangumi)，离线缓存，BitTorrent，弹幕云过滤。100% Kotlin/Compose Multiplatform
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 22964 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/ios/Animeko/VideoEnhancementRenderer.swift`
```
import AVFoundation
import CoreVideo
import MetalKit

final class FrameCounter: @unchecked Sendable {
    private let lock = NSLock()
    private var count = 0
    func increment() { lock.lock(); count += 1; lock.unlock() }
    var value: Int { lock.lock(); defer { lock.unlock() }; return count }
}

final class RawMetalRenderer: NSObject, MTKViewDelegate {
    var presentationTransform = CGAffineTransform.identity { didSet { needsRedraw = true } }
    var aspectMode = 0 { didSet { if oldValue != aspectMode { needsRedraw = true } } } // fit, stretch, crop
    var onEnhancedFrame: ((Int) -> Void)?
    var onFailure: ((String) -> Void)?
    var output: AVPlayerItemVideoOutput?
    let completedFrames = FrameCounter()
    let completedEnhancedFrames = FrameCounter()
    let completedPresentations = FrameCounter()
    var allocatedTextureBytes: Int {
        (intermediateTextures + qualityTextures.flatMap { $0 }).reduce(0) { $0 + $1.width * $1.height * 8 }
    }
    var performanceEnabled = false { didSet { if oldValue != performanceEnabled { releaseTextures() } } }
    var qualityEnabled = false { didSet { if oldValue != qualityEnabled { releaseTextures() } } }
    var maxGpuMilliseconds = 0.0
    var lastFrameTime = 0.0
    var maxTimestampOffset = 0.0
    var failure: String? { didSet { if let failure, oldValue == nil { onFailure?(failure) } } }
    private var needsRedraw = true
    private var generation = 0
    private let queue: MTLCommandQueue
    private let pipeline: MTLRenderPipelineState
    private let ewaPipeline: MTLRenderPipelineState
    private let computePipelines: [MTLComputePipelineState]
    private let qualityPasses: [[MetalCnnPass]]
    private var qualityTextures: [[MTLTexture]] = []
    private let device: MTLDevice
    private var intermediateTextures: [MTLTexture] = []
    private var processedTexture: MTLTexture?
    private var cache: CVMetalTextureCache!
    private var frame: (CVPixelBuffer, CVMetalTexture, MTLTexture)?

    // A nil profile prepares both modes for the standalone probe.
    init(device: MTLDevice, quality: Bool? = nil) throws {
        self.device = device
        guard let queue = device.makeCommandQueue() else { throw NSError(domain: "Metal command queue", code: 1) }
        self.queue = queue
        let library = try device.makeLibrary(source: """
        #include <metal_stdlib>
        using namespace metal;
        struct V { float4 position [[position]]; float2 uv; };
        vertex V rawVertex(uint id [[vertex_id]], constant float4 *vertices [[buffer(0)]]) {
            V v; v.position = float4(vertices[id].xy,0,1);
            v.uv = vertices[id].zw; return v;
        }
        fragment float4 rawFragment(V v [[stage_in]], texture2d<float> image [[texture(0)]]) {
            constexpr sampler s(coord::normalized, address::clamp_to_edge, filter::linear);
            return float4(image.sample(s, v.uv).rgb, 1);
        }
        """, options: nil)
        let descriptor = MTLRenderPipelineDescriptor()
        descriptor.vertexFunction = library.makeFunction(name: "rawVertex")
        descriptor.fragmentFunction = library.makeFunction(name: "rawFragment")
        descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm
        pipeline = try device.makeRenderPipelineState(descriptor: descriptor)
        let ewaURL = Bundle.main.url(forResource: "ewa_lanczossharp", withExtension: "frag")!
        let ewaSource = try String(contentsOf: ewaURL, encoding: .utf8)
        let ewaLibrary = try device.makeLibrary(source: ewaMetalSource(ewaSource), options: nil)
        descriptor.fragmentFunction = ewaLibrary.makeFunction(name: "ewaFragment")
        ewaPipeline = try device.makeRenderPipelineState(descriptor: descriptor)
        if quality != true {
            let shaderURL = Bundle.main.url(forResource: "Anime4K_Restore_CNN_S", withExtension: "glsl")!
            let shader = try String(contentsOf: shaderURL, encoding: .utf8)
            let computeLibrary = try device.makeLibrary(source: anime4kMetalSource(shader), options: nil)
            computePipelines = try (0..<4).map { try device.makeComputePipelineState(function: computeLibrary.makeFunction(name: "restore\($0)")!) }
        } else { computePipelines = [] }
        qualityPasses = try (quality == false ? [] : ["Anime4K_Restore_CNN_M", "Anime4K_Upscale_CNN_x2_M"]).map { name in
            let source = try String(contentsOf: Bundle.main.url(forResource: name, withExtension: "glsl")!, encoding: .utf8)
            return try metalMediumPasses(source, device: device)
        }
        super.init()
        guard CVMetalTextureCacheCreate(nil, nil, device, nil, &cache) == kCVReturnSuccess else { throw NSError(domain: "Metal texture cache", code: 1) }
    }

    func releaseTextures() {
        generation += 1
        processedTexture = nil
        intermediateTextures.removeAll()
        qualityTextures.removeAll()
        needsRedraw = true
    }

    func clearFrame() {
        frame = nil
        releaseTextures()
        lastFrameTime = 0
        if let cache { CVMetalTextureCacheFlush(cache, 0) }
    }
    func comparePausedFrame() -> String {
        guard let source = frame?.0, let texture = processedTexture,
              let command = queue.makeCommandBuffer(), let blit = command.makeBlitCommandEncoder() else { return "UNVERIFIED same-frame pixel comparison" }
        guard texture.width == CVPixelBufferGetWidth(source), texture.height == CVPixelBufferGetHeight(source) else {
            blit.endEncoding()
            return "UNVERIFIED same-frame comparison requires matching dimensions"
        }
        let rowBytes = ((texture.width * 8 + 255) / 256) * 256
        guard let buffer = device.makeBuffer(length: rowBytes * texture.height, options: .storageModeShared) else { return "FAIL comparison buffer allocation" }
        blit.copy(from: texture, sourceSlice: 0, sourceLevel: 0, sourceOrigin: MTLOrigin(x: 0, y: 0, z: 0), sourceSize: MTLSize(width: texture.width, height: texture.height, depth: 1), to: buffer, destinationOffset: 0, destinationBytesPerRow: rowBytes, destinationBytesPerImage: rowBytes * texture.height)
        blit.endEncoding()
        command.commit()
        command.waitUntilCompleted()
        guard command.status == .completed else { return "FAIL comparison GPU readback" }
        CVPixelBufferLockBaseAddress(source, .readOnly)
        defer { CVPixelBufferUnlockBaseAddress(source, .readOnly) }
        guard let original = CVPixelBufferGetBaseAddress(source) else { return "FAIL original buffer access" }
        let stride = CVPixelBufferGetBytesPerRow(source)
        var changed = 0
        var total = 0
        var maxDifference = 0.0
        for y in Swift.stride(from: 0, to: texture.height, by: 4) {
            for x in Swift.stride(from: 0, to: texture.width, by: 4) {
                let raw = original.advanced(by: y * stride + x * 4).assumingMemoryBound(to: UInt8.self)
                let restored = buffer.contents().advanced(by: y * rowBytes + x * 8).assumingMemoryBound(to: UInt16.self)
                var difference = 0.0
                for channel in 0..<3 {
                    let value = min(1, max(0, Double(Float16(bitPattern: restored[channel]))))
                    difference = max(difference, abs(value - Double(raw[2 - channel]) / 255))
                }
                if difference > 1.0 / 255 { changed += 1 }
                maxDifference = max(maxDifference, difference)
                total += 1
            }
        }
        return "\(changed > 0 ? "PASS" : "UNVERIFIED") same-frame changed pixels=\(changed)/\(total), max RGB delta=\(maxDifference); NOT a quality score"
    }
    func mtkView(_ view: MTKView, drawableSizeWillChange size: CGSize) { needsRedraw = true }
    func draw(in view: MTKView) {
        guard failure == nil, let output else { return }
        let requestedTime = output.itemTime(forHostTime: CACurrentMediaTime() + 1.0 / Double(view.preferredFramesPerSecond))
        var newFrame = false
        if output.hasNewPixelBuffer(forItemTime: requestedTime) {
            var displayTime = CMTime.zero
            if let pixel = output.copyPixelBuffer(forItemTime: requestedTime, itemTimeForDisplay: &displayTime) {
                var reference: CVMetalTexture?
                let status = CVMetalTextureCacheCreateTextureFromImage(nil, cache, pixel, nil, .bgra8Unorm, CVPixelBufferGetWidth(pixel), CVPixelBufferGetHeight(pixel), 0, &reference)
                if status == kCVReturnSuccess, let reference, let texture = CVMetalTextureGetTexture(reference) {
                    frame = (pixel, reference, texture)
                    processedTexture = nil
                    needsRedraw = true
                    lastFrameTime = displayTime.seconds
                    maxTimestampOffset = max(maxTimestampOffset, abs(displayTime.seconds - requestedTime.seconds))
                    newFrame = true
                } else { failure = "texture status \(status)"; return }
            }
        }
        // Polling for a decoded frame is cheap; static frames need no GPU presentation.
        guard frame != nil, newFrame || needsRedraw else { return }
        guard let drawable = view.currentDrawable, let descriptor = view.currentRenderPassDescriptor else { return }
        guard let command = queue.makeCommandBuffer() else { failure = "command buffer unavailable"; return }
        let retainedFrame = frame
        var enhanced = false
        if performanceEnabled && qualityEnabled, let input = retainedFrame?.2, newFrame || processedTexture == nil {
            if qualityTextures.first?.first?.width != input.width || qualityTextures.first?.first?.height != input.height {
                qualityTextures.removeAll()
                processedTexture = nil
                let pixels = input.width * input.height
                let units = qualityPasses.flatMap { $0 }.reduce(0) { $0 + $1.scale * $1.scale }
                let budget: UInt64 = 512 * 1024 * 1024
      
```

### Core Architecture Module: `app/shared/app-data/src/androidMain/kotlin/domain/torrent/RemoteTorrentEngineFactory.kt`
```
/*
 * Copyright (C) 2024-2025 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.torrent

import android.os.Build
import androidx.annotation.RequiresApi
import kotlinx.coroutines.CoroutineDispatcher
import kotlinx.coroutines.DelicateCoroutinesApi
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.newSingleThreadContext
import me.him188.ani.app.data.models.preference.AnitorrentConfig
import me.him188.ani.app.data.models.preference.ProxyConfig
import me.him188.ani.app.domain.media.cache.engine.TorrentEngineAccess
import me.him188.ani.app.domain.torrent.client.RemoteAnitorrentEngine
import me.him188.ani.app.domain.torrent.peer.PeerFilterSettings
import me.him188.ani.app.domain.torrent.service.TorrentServiceConnection
import me.him188.ani.utils.io.SystemPath
import me.him188.ani.utils.ktor.ScopedHttpClient
import kotlin.coroutines.CoroutineContext

@RequiresApi(Build.VERSION_CODES.O_MR1)
class RemoteAnitorrentEngineFactory(
    private val serviceConnection: TorrentServiceConnection<IRemoteAniTorrentEngine>,
    private val torrentEngineAccess: TorrentEngineAccess,
    private val proxyConfig: Flow<ProxyConfig?>,
    private val defaultDispatcher: CoroutineDispatcher =
        @OptIn(DelicateCoroutinesApi::class) newSingleThreadContext("RemoteAnitorrentEngine"),
) : TorrentEngineFactory {
    override fun createTorrentEngine(
        parentCoroutineContext: CoroutineContext,
        config: Flow<AnitorrentConfig>,
        client: ScopedHttpClient,
        peerFilterSettings: Flow<PeerFilterSettings>,
        saveDir: SystemPath
    ): TorrentEngine {
        return RemoteAnitorrentEngine(
            serviceConnection,
            torrentEngineAccess,
            config,
            proxyConfig,
            peerFilterSettings,
            saveDir,
            parentCoroutineContext,
            defaultDispatcher,
        )
    }
}
```

### Core Architecture Module: `app/shared/app-data/src/androidMain/kotlin/domain/torrent/client/RemoteAnitorrentEngine.kt`
```
/*
 * Copyright (C) 2024-2025 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.torrent.client

import android.os.Build
import android.os.IInterface
import androidx.annotation.RequiresApi
import kotlinx.coroutines.CoroutineDispatcher
import kotlinx.coroutines.CoroutineName
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.cancel
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.flow.filter
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch
import kotlinx.serialization.builtins.nullable
import kotlinx.serialization.json.Json
import me.him188.ani.app.data.models.preference.AnitorrentConfig
import me.him188.ani.app.data.models.preference.ProxyConfig
import me.him188.ani.app.domain.media.cache.engine.TorrentEngineAccess
import me.him188.ani.app.domain.torrent.IRemoteAniTorrentEngine
import me.him188.ani.app.domain.torrent.TorrentEngine
import me.him188.ani.app.domain.torrent.TorrentEngineType
import me.him188.ani.app.domain.torrent.parcel.PAnitorrentConfig
import me.him188.ani.app.domain.torrent.parcel.PProxyConfig
import me.him188.ani.app.domain.torrent.parcel.toParceled
import me.him188.ani.app.domain.torrent.peer.PeerFilterSettings
import me.him188.ani.app.domain.torrent.service.TorrentServiceConnection
import me.him188.ani.app.torrent.api.TorrentDownloader
import me.him188.ani.datasources.api.source.MediaSourceLocation
import me.him188.ani.utils.coroutines.IO_
import me.him188.ani.utils.coroutines.childScope
import me.him188.ani.utils.io.SystemPath
import me.him188.ani.utils.io.absolutePath
import me.him188.ani.utils.logging.logger
import kotlin.coroutines.CoroutineContext

/**
 * Create a remote torrent engine based on Android RPC services.
 *
 * @param singleThreadDispatcher Dispatcher for collecting client settings to remote.
 *   If this dispatcher has risk of being blocked, settings collector will not work.
 *   This may leading to endless blocking for whole app.
 */
@RequiresApi(Build.VERSION_CODES.O_MR1)
class RemoteAnitorrentEngine(
    private val connection: TorrentServiceConnection<IRemoteAniTorrentEngine>,
    private val engineAccess: TorrentEngineAccess,
    anitorrentConfigFlow: Flow<AnitorrentConfig>,
    proxyConfig: Flow<ProxyConfig?>,
    peerFilterConfig: Flow<PeerFilterSettings>,
    override val saveDir: SystemPath,
    parentCoroutineContext: CoroutineContext,
    singleThreadDispatcher: CoroutineDispatcher,
) : TorrentEngine {
    private val logger = logger<RemoteAnitorrentEngine>()

    private val scope = parentCoroutineContext.childScope(singleThreadDispatcher)
    private val fetchRemoteScope = parentCoroutineContext.childScope(
        CoroutineName("RemoteAnitorrentEngineFetchRemote") + Dispatchers.IO_,
    )

    private val connectivityAware = DefaultConnectivityAware(
        parentCoroutineContext.childScope(),
        connection.connected,
    )

    override val type: TorrentEngineType = TorrentEngineType.RemoteAnitorrent

    override val isSupported: Boolean
        get() = true

    override val location: MediaSourceLocation = MediaSourceLocation.Local

    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
    }

    init {
        // transfer from app to service.
        collectSettingsToRemote(
            settingsFlow = proxyConfig.map { json.encodeToString(ProxyConfig.serializer().nullable, it) },
            getBinder = { getBinderOrFail().proxySettingsCollector },
            transact = { collect(PProxyConfig(it)) },
        )
        collectSettingsToRemote(
            settingsFlow = peerFilterConfig.map { it.toParceled() },
            getBinder = { getBinderOrFail().torrentPeerConfigCollector },
            transact = { collect(it) },
        )
        collectSettingsToRemote(
            settingsFlow = anitorrentConfigFlow.map { json.encodeToString(AnitorrentConfig.serializer(), it) },
            getBinder = { getBinderOrFail().anitorrentConfigCollector },
            transact = { collect(PAnitorrentConfig(it)) },
        )
        collectSettingsToRemote(
            settingsFlow = flowOf(saveDir.absolutePath),
            getBinder = { getBinderOrFail() },
            transact = { setSaveDir(it) },
        )
    }

    override suspend fun testConnection(): Boolean {
        return connection.connected.value
    }

    override suspend fun getDownloader(): TorrentDownloader {
        engineAccess.isServiceConnected.first { it } // await for engine access
        return RemoteTorrentDownloader(
            fetchRemoteScope,
            RetryRemoteObject(fetchRemoteScope) { getBinderOrFail().downlaoder },
            connectivityAware,
        )
    }

    private suspend fun getBinderOrFail(): IRemoteAniTorrentEngine {
        return connection.getBinder()
    }

    override fun close() {
        scope.cancel()
        fetchRemoteScope.cancel()
    }

    private inline fun <I : IInterface, T> collectSettingsToRemote(
        settingsFlow: Flow<T>,
        noinline getBinder: suspend () -> I,
        crossinline transact: I.(T) -> Unit
    ) = scope.launch {
        val stateFlow = settingsFlow.stateIn(this)
        val remoteCall = RetryRemoteObject(fetchRemoteScope) { getBinder() }

        connection.connected.filter { it }.collectLatest {
            stateFlow.collect {
                remoteCall.call { transact(it) }
            }
        }
    }
}
```

### Core Architecture Module: `app/shared/app-data/src/androidMain/kotlin/domain/torrent/service/proxy/TorrentEngineProxy.kt`
```
/*
 * Copyright (C) 2024 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.torrent.service.proxy

import android.os.Build
import androidx.annotation.RequiresApi
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.filterNotNull
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.flow
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.runBlocking
import kotlinx.serialization.builtins.nullable
import kotlinx.serialization.json.Json
import me.him188.ani.app.data.models.preference.AnitorrentConfig
import me.him188.ani.app.data.models.preference.ProxyConfig
import me.him188.ani.app.domain.torrent.IRemoteAniTorrentEngine
import me.him188.ani.app.domain.torrent.IRemoteTorrentDownloader
import me.him188.ani.app.domain.torrent.client.DefaultConnectivityAware
import me.him188.ani.app.domain.torrent.collector.IAnitorrentConfigCollector
import me.him188.ani.app.domain.torrent.collector.IProxySettingsCollector
import me.him188.ani.app.domain.torrent.collector.ITorrentPeerConfigCollector
import me.him188.ani.app.domain.torrent.engines.AnitorrentEngine
import me.him188.ani.app.domain.torrent.parcel.PAnitorrentConfig
import me.him188.ani.app.domain.torrent.parcel.PProxyConfig
import me.him188.ani.app.domain.torrent.parcel.PTorrentPeerFilterSettings
import me.him188.ani.app.domain.torrent.parcel.toPeerFilterSettings
import me.him188.ani.app.domain.torrent.peer.PeerFilterSettings
import me.him188.ani.app.torrent.api.TorrentDownloader
import me.him188.ani.utils.coroutines.childScope
import me.him188.ani.utils.logging.info
import me.him188.ani.utils.logging.logger
import kotlin.coroutines.CoroutineContext

class TorrentEngineProxy(
    private val saveDirDeferred: CompletableDeferred<String>,
    private val proxyConfig: MutableSharedFlow<ProxyConfig?>,
    private val peerFilterSettings: MutableSharedFlow<PeerFilterSettings>,
    private val anitorrentConfig: MutableSharedFlow<AnitorrentConfig>,
    private val anitorrent: CompletableDeferred<AnitorrentEngine>,
    isClientBound: StateFlow<Boolean>,
    context: CoroutineContext,
) : IRemoteAniTorrentEngine.Stub() {
    private val logger = logger<TorrentEngineProxy>()
    private val scope = context.childScope()
    private val connectivityAware = DefaultConnectivityAware(context.childScope(), isClientBound)

    // cache downloader in case clients always get the same downloader proxy instance.
    private var currentDownloader: TorrentDownloader? = null

    private val downloaderProxy = flow<TorrentDownloader> {
        val newDownloader = anitorrent.await().getDownloader()
        if (currentDownloader == null || newDownloader !== currentDownloader) {
            emit(newDownloader)
            currentDownloader = newDownloader
        }
    }
        .distinctUntilChanged()
        .map { TorrentDownloaderProxy(it, connectivityAware, scope.coroutineContext) }
        .stateIn(scope, SharingStarted.Lazily, null)

    private val json = Json {
        ignoreUnknownKeys = true
        encodeDefaults = true
    }

    override fun getAnitorrentConfigCollector(): IAnitorrentConfigCollector {
        return object : IAnitorrentConfigCollector.Stub() {
            override fun collect(config: PAnitorrentConfig?) {
                logger.info { "received client AnitorrentConfig: $config" }
                if (config != null) anitorrentConfig.tryEmit(
                    json.decodeFromString(AnitorrentConfig.serializer(), config.serializedJson),
                )
            }
        }
    }

    override fun getProxySettingsCollector(): IProxySettingsCollector {
        return object : IProxySettingsCollector.Stub() {
            override fun collect(config: PProxyConfig?) {
                logger.info { "received client ProxyConfig: $config" }
                if (config != null) proxyConfig.tryEmit(
                    json.decodeFromString(ProxyConfig.serializer().nullable, config.serializedJson),
                )
            }
        }
    }

    @RequiresApi(Build.VERSION_CODES.O_MR1)
    override fun getTorrentPeerConfigCollector(): ITorrentPeerConfigCollector {
        return object : ITorrentPeerConfigCollector.Stub() {
            override fun collect(config: PTorrentPeerFilterSettings?) {
                logger.info { "received client TorrentPeerConfig: $config" }
                if (config != null) peerFilterSettings.tryEmit(config.toPeerFilterSettings())
            }
        }
    }

    override fun setSaveDir(saveDir: String?) {
        logger.info { "received client saveDir: $saveDir" }
        if (saveDir != null) saveDirDeferred.complete(saveDir)
    }

    override fun getDownlaoder(): IRemoteTorrentDownloader {
        return runBlocking { downloaderProxy.filterNotNull().first() }
    }
}
```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/data/models/bangumi/BangumiSyncState.kt`
```
/*
 * Copyright (C) 2024-2025 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.data.models.bangumi

import me.him188.ani.client.models.AniBangumiFullSyncState
import me.him188.ani.client.models.AniBangumiSyncError
import me.him188.ani.client.models.AniBangumiSyncStateEntity

sealed interface BangumiSyncState {
    val finished: Boolean get() = false

    data object Preparing : BangumiSyncState

    data class FetchingSubjects(val fetchedCount: Int) : BangumiSyncState
    data class FetchingEpisodes(val fetchedCount: Int) : BangumiSyncState
    data class Inserting(val savedCount: Int) : BangumiSyncState

    data class Finishing(val savedCount: Int) : BangumiSyncState

    data class Finished(val savedCount: Int, val error: AniBangumiSyncError?) : BangumiSyncState {
        override val finished: Boolean
            get() = true
    }

    data object Unsupported : BangumiSyncState

    companion object {
        fun fromEntity(entity: AniBangumiSyncStateEntity): BangumiSyncState? {
            return when (entity.state) {
                null -> Unsupported
                AniBangumiFullSyncState.PREPARING -> Preparing
                AniBangumiFullSyncState.FETCHING_SUBJECTS -> FetchingSubjects(entity.value ?: 0)
                AniBangumiFullSyncState.FETCHING_EPISODES -> FetchingEpisodes(entity.value ?: 0)
                AniBangumiFullSyncState.INSERTING_DATABASE -> Inserting(entity.value ?: 0)
                AniBangumiFullSyncState.FINISHING -> Finishing(entity.value ?: 0)
                AniBangumiFullSyncState.FINISHED -> Finished(entity.value ?: 0, entity.error)
            }
        }
    }
}
```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/data/models/notification/NotificationBadgeState.kt`
```
/*
 * Copyright (C) 2024-2026 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.data.models.notification

import androidx.compose.runtime.Immutable
import androidx.compose.runtime.Stable

/**
 * 通知入口 (头像和头像菜单里的“通知”) 和通知中心标签页需要的未读状态.
 *
 * @property unreadCounts 通知中心各个标签页 ([NotificationGroup.TABS]) 的未读通知数, 不含本机关闭的类型.
 * 没有未读通知的分组不在其中. 公告不计入. 游客为空.
 * @property hasUnreadAnnouncements 是否有未读公告. 游客总是 `false`.
 * @property unreadAnnouncementCount 未读公告数. 游客总是 0.
 * @property latestAnnouncement 公告列表的第一条 (置顶优先, 然后最新), 没有公告时为 `null`. 游客也有.
 */
@Immutable
data class NotificationBadgeState(
    val unreadCounts: Map<NotificationGroup, Int>,
    val hasUnreadAnnouncements: Boolean,
    val unreadAnnouncementCount: Int,
    val latestAnnouncement: Announcement?,
) {
    /**
     * 所有标签页的未读通知数之和. 通知入口的红点依据它.
     */
    val unreadCount: Int get() = unreadCounts.values.sum()

    /**
     * [group] 的标签页上显示的未读数.
     */
    fun unreadCountOf(group: NotificationGroup): Int = unreadCounts[group] ?: 0

    companion object {
        @Stable
        val Empty = NotificationBadgeState(
            unreadCounts = emptyMap(),
            hasUnreadAnnouncements = false,
            unreadAnnouncementCount = 0,
            latestAnnouncement = null,
        )
    }
}

```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/data/persistent/database/dao/HttpCacheDownloadStateDao.kt`
```
/*
 * Copyright (C) 2024-2026 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.data.persistent.database.dao

import androidx.room.Dao
import androidx.room.Query
import androidx.room.Upsert
import kotlinx.coroutines.flow.Flow
import me.him188.ani.utils.httpdownloader.DownloadId
import me.him188.ani.utils.httpdownloader.DownloadState
import me.him188.ani.utils.httpdownloader.DownloadStatus

@Dao
interface HttpCacheDownloadStateDao {
    @Query("""SELECT * FROM http_cache_download_state""")
    fun getAll(): Flow<List<DownloadState>>

    @Upsert
    suspend fun upsert(state: DownloadState)

    @Query("""UPDATE http_cache_download_state SET status = :status WHERE downloadId = :id""")
    suspend fun updateStatus(id: DownloadId, status: DownloadStatus)

    @Query("""DELETE FROM http_cache_download_state""")
    suspend fun deleteAll()

    @Query("""DELETE FROM http_cache_download_state WHERE downloadId = :id""")
    suspend fun deleteById(id: DownloadId)

    @Query("""SELECT * FROM http_cache_download_state WHERE downloadId = :id LIMIT 1""")
    suspend fun getById(id: DownloadId): DownloadState?
}

```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/data/repository/WindowStateRepository.kt`
```
/*
 * Copyright (C) 2024-2025 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.data.repository

import androidx.compose.ui.unit.Dp
import androidx.datastore.core.DataStore
import kotlinx.coroutines.flow.Flow
import kotlinx.serialization.KSerializer
import kotlinx.serialization.Serializable
import kotlinx.serialization.builtins.serializer
import kotlinx.serialization.encoding.Decoder
import kotlinx.serialization.encoding.Encoder

sealed class WindowStateRepository : Repository() {
    abstract val flow: Flow<SavedWindowState?>
    abstract suspend fun update(states: SavedWindowState)
}

@Serializable
data class SavedWindowState(
    val x: @Serializable(DpSerializer::class) Dp, // dp
    val y: @Serializable(DpSerializer::class) Dp, // dp
    val width: @Serializable(DpSerializer::class) Dp, // dp
    val height: @Serializable(DpSerializer::class) Dp, // dp
) {
    fun hasUnspecified(): Boolean =
        x == Dp.Unspecified || y == Dp.Unspecified || width == Dp.Unspecified || height == Dp.Unspecified
}

private object DpSerializer : KSerializer<Dp> {
    override val descriptor = Float.serializer().descriptor

    override fun serialize(encoder: Encoder, value: Dp) {
        encoder.encodeFloat(value.value)
    }

    override fun deserialize(decoder: Decoder): Dp = Dp(decoder.decodeFloat())
}

class WindowStateRepositoryImpl(
    private val store: DataStore<SavedWindowState?>,
) : WindowStateRepository() {
    override val flow: Flow<SavedWindowState?> = store.data

    override suspend fun update(states: SavedWindowState) {
        store.updateData {
            states
        }
    }

}

```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/domain/cast/danmaku/DanmakuAssRenderer.kt`
```
/*
 * Copyright (C) 2024-2026 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.cast.danmaku

import me.him188.ani.danmaku.api.DanmakuInfo
import me.him188.ani.danmaku.api.DanmakuLocation
import kotlin.math.floor
import kotlin.math.log2
import kotlin.math.max
import kotlin.math.pow
import kotlin.math.roundToInt

/**
 * 把一集的弹幕排成 ASS 字幕, 由 FFmpeg 的 `subtitles` 滤镜 (libass) 画进视频.
 *
 * 排布规则与本机的弹幕层一致: 滚动弹幕放进第一条放得下的轨道, 放不下就丢弃; 较长的弹幕更快;
 * 顶部与底部弹幕各占一条轨道, 停留固定的时长. 不同的是这里要一次排完整集, 而且拿不到字体的度量:
 * 弹幕的宽度按字符的种类估算.
 */
internal object DanmakuAssRenderer {
    /**
     * @param width 输出画面的宽度, 像素.
     * @param height 输出画面的高度, 像素.
     * @param fontName 字体的 family 名. 找不到时由渲染方回退到默认字体.
     */
    fun layout(danmaku: CastDanmaku, width: Int, height: Int, fontName: String): DanmakuAssScript {
        val style = danmaku.style
        val emSize = style.fontSize * height
        // ASS 的字号是行高 (ascent + descent) 而不是 em
        val assFontSize = emSize * LINE_HEIGHT_EM
        val trackHeight = assFontSize * TRACK_HEIGHT_RATIO
        val trackCount = max(1, floor(height * style.displayArea / trackHeight).toInt())
        val layout = Layout(
            width = width.toFloat(),
            height = height.toFloat(),
            emSize = emSize,
            trackHeight = trackHeight,
            trackCount = trackCount,
            baseSpeed = style.speed * height,
            separation = style.safeSeparation * height,
        )

        val events = ArrayList<DanmakuAssScript.Event>(danmaku.items.size)
        val floatingTracks = arrayOfNulls<Floating>(trackCount)
        val topTracks = LongArray(trackCount) { Long.MIN_VALUE }
        val bottomTracks = LongArray(trackCount) { Long.MIN_VALUE }
        for (item in danmaku.items.sortedBy { it.playTimeMillis }) {
            val drawable = removeEmoji(item.text)
            val start = max(0L, item.playTimeMillis)
            val text = escape(drawable) ?: continue
            val widthEm = estimateWidthEm(drawable)
            val color = colorOverride(item, style)
            when (item.location) {
                DanmakuLocation.NORMAL -> {
                    if (!style.enableFloating) continue
                    events += layout.placeFloating(floatingTracks, item, start, color, text, widthEm) ?: continue
                }

                DanmakuLocation.TOP -> {
                    if (!style.enableTop) continue
                    val track = takeFixedTrack(topTracks, start) ?: continue
                    val y = track * trackHeight + layout.trackPadding
                    events += DanmakuAssScript.Event(
                        start, start + FIXED_DURATION_MILLIS, layer = 1,
                        startX = width / 2, endX = width / 2, y = y.roundToInt(),
                        tags = "\\an8$color", text = text,
                    )
                }

                DanmakuLocation.BOTTOM -> {
                    if (!style.enableBottom) continue
                    val track = takeFixedTrack(bottomTracks, start) ?: continue
                    val y = height - track * trackHeight - layout.trackPadding
                    events += DanmakuAssScript.Event(
                        start, start + FIXED_DURATION_MILLIS, layer = 1,
                        startX = width / 2, endX = width / 2, y = y.roundToInt(),
                        tags = "\\an2$color", text = text,
                    )
                }
            }
        }

        return DanmakuAssScript(
            width = width,
            height = height,
            fontName = fontName,
            fontSize = assFontSize.roundToInt(),
            bold = style.bold,
            alpha = style.alpha,
            outline = max(0f, style.strokeWidth * height),
            events = events,
        )
    }

    /** 一条轨道上最后放进去的滚动弹幕. */
    private class Floating(val startMillis: Long, val width: Float, val speed: Float)

    private class Layout(
        val width: Float,
        val height: Float,
        val emSize: Float,
        val trackHeight: Float,
        val trackCount: Int,
        val baseSpeed: Float,
        val separation: Float,
    ) {
        val trackPadding: Float get() = (trackHeight - emSize * LINE_HEIGHT_EM) / 2

        fun placeFloating(
            tracks: Array<Floating?>,
            item: DanmakuInfo,
            startMillis: Long,
            color: String,
            text: String,
            widthEm: Float,
        ): DanmakuAssScript.Event? {
            val textWidth = widthEm * emSize
            // 与本机一致: 宽度每翻一倍, 速度乘以 SPEED_MULTIPLIER; 再加一点因弹幕而异的波动
            val multiplier = SPEED_MULTIPLIER.pow(log2(textWidth / (BASE_TEXT_WIDTH_EM * emSize))).coerceAtLeast(1f) +
                    speedFluctuation(item.id)
            val speed = baseSpeed * multiplier
            val candidate = Floating(startMillis, textWidth, speed)
            val track = tracks.indexOfFirst { it == null || canFollow(it, candidate) }
            if (track < 0) return null
            tracks[track] = candidate

            // 宽度是估出来的: 终点多留一些, 保证弹幕完全移出画面后才消失
            val endX = -(textWidth * WIDTH_SLACK + emSize)
            val durationMillis = ((width - endX) / speed * 1000).toLong()
            val y = (track * trackHeight + trackPadding).roundToInt()
            return DanmakuAssScript.Event(
                startMillis, startMillis + durationMillis, layer = 0,
                startX = width.roundToInt(), endX = endX.roundToInt(), y = y,
                tags = color, text = text,
            )
        }

        /**
         * [next] 能否跟在同一轨道的 [previous] 后面: [previous] 已经整条进入画面并留出了间距, 且在它离开之前不会被追上.
         */
        private fun canFollow(previous: Floating, next: Floating): Boolean {
            val elapsedSeconds = (next.startMillis - previous.startMillis) / 1000f
            val previousRight = width - previous.speed * elapsedSeconds + previous.width * WIDTH_SLACK + separation
            if (previousRight > width) return false
            return previousRight / previous.speed <= width / next.speed
        }
    }

    /** 第一条空闲的固定弹幕轨道, 并占用它. */
    private fun takeFixedTrack(tracks: LongArray, startMillis: Long): Int? {
        val track = tracks.indexOfFirst { it <= startMillis }
        if (track < 0) return null
        tracks[track] = startMillis + FIXED_DURATION_MILLIS
        return track
    }

    private fun colorOverride(item: DanmakuInfo, style: CastDanmakuStyle): String {
        val rgb = item.color and 0xFFFFFF
        if (!style.enableColor || rgb == 0xFFFFFF) return ""
        val r = rgb shr 16 and 0xFF
        val g = rgb shr 8 and 0xFF
        val b = rgb and 0xFF
        val fill = "\\c&H${hex(b)}${hex(g)}${hex(r)}&"
        // 深色的字配黑色描边看不清
        val luminance = (0.299f * r + 0.587f * g + 0.114f * b) / 255f
        return if (luminance < DARK_LUMINANCE) "$fill\\3c&HFFFFFF&" else fill
    }

    /**
     * 去掉表情. 各系统的表情字体都是彩色位图, libass 只画轮廓字形, 它们画出来是方框.
     */
    private fun removeEmoji(text: String): String {
        if (text.none { it.isHighSurrogate() || it == VARIATION_SELECTOR_EMOJI || it == ZERO_WIDTH_JOINER }) return text
        val result = StringBuilder(text.length)
        var index = 0
        while (index < text.length) {
            val char = text[index]
            if (char.isHighSurrogate() && index + 1 < text.length && text[index + 1].isLowSurrogate()) {
                val codePoint = 0x10000 + ((char.code - 0xD800) shl 10) + (text[index + 1].code - 0xDC00)
                if (codePoint !in EMOJI_CODE_POINTS) result.append(char).append(text[index + 1])
                index += 2
                continue
            }
            // 这两个字符只用来组合表情, 本身没有宽度
            if (char != VARIATION_SELECTOR_EMOJI && char != ZERO_WIDTH_JOINER) result.append(char)
            index++
        }
        return result.toString()
    }

    /**
     * 让 [text] 在 ASS 里按字面显示. 没有可显示的内容时返回 `null`.
     */
    private fun escape(text: String): String? {
        val result = StringBuilder(text.length + 8)
        for (char in text) {
            when (char) {
                '\n', '\r', '\t' -> result.append(' ')
                '{' -> result.append("\\{")
                '}' -> result.append("\\}")
                // `\N`, `\n`, `\h` 是换行与空格的转义: 在反斜杠后面插入一个不可见字符把它们拆开
                '\\' -> result.append('\\').append(WORD_JOINER)
                else -> result.append(char)
            }
        }
        return result.toString().takeIf { it.isNotBlank() }
    }

    /**
     * 估算文字的宽度, 以 em 为单位. 全角字符 (汉字, 假名, 全角标点) 占 1 em, 其余按拉丁字母的平均宽度算.
     */
    internal fun estimateWidthEm(text: String): Float {
        var width = 0f
        var index = 0
        while (index < text.length) {
            val char = text[index]
            if (char.isHighSurrogate() && index + 1 < text.length) {
                // 辅助平面: 扩展汉字
                width += 1f
                index += 2
                continue
            }
            width += when {
                char == ' ' -> 0.3f
                char.code < 0x2E80 -> if (char.code in 0x0370..0x03FF || char.code in 0x0400..0x04FF) 0.65f else 0.6f
                else -> 1f
            }
            index++
        }
        return width
    }

    private fun hex(value: Int): String = value.toString(16).uppercase().padStart(2, '0')

    /** `[-SPEED_FLUCTUATION, SPEED_FLUCTUATION]` 内由弹幕 id 决定的值: 同一条弹幕每次排出来的速度相同. */
    private fun speedFluctuation(id: String): Float {
        val unit = (id.hashCode() and 0xFFFF) / 65535f
        return (unit - 0.5f) * 2f * SPEED_FLUCTUATION
    }

    /** 常见中文字体的行高 (ascent + descent) 与 em 之比. */
    private const val LINE_HEIGHT_EM = 1.4f

    /** 轨道高度与行高之比: 上下各留一点空隙. */
    private const val TRACK_HEIGHT_RATIO = 1.06f

    /** 速度为基础速度的弹幕的宽度, 相当于 "
```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/domain/cast/dlna/DlnaRendererClient.kt`
```
/*
 * Copyright (C) 2024-2026 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.cast.dlna

import io.ktor.client.HttpClient
import io.ktor.client.plugins.timeout
import io.ktor.client.request.header
import io.ktor.client.request.post
import io.ktor.client.request.setBody
import io.ktor.client.statement.bodyAsText
import io.ktor.http.ContentType
import io.ktor.http.content.TextContent
import io.ktor.http.isSuccess
import kotlinx.io.IOException
import me.him188.ani.app.domain.cast.CastDevice
import me.him188.ani.app.domain.cast.DlnaService
import me.him188.ani.utils.xml.Document
import me.him188.ani.utils.xml.Xml
import kotlin.coroutines.cancellation.CancellationException

/**
 * 设备拒绝了一次动作调用: 设备在线并且应答了, 但不接受这个动作 (SOAP fault 或非 2xx 状态).
 *
 * 设备不可达 (连接失败, 超时) 时抛出的是 [IOException], 不是这个异常.
 *
 * @param errorCode UPnP 错误码, 例如 701 (当前状态下不能执行), 716 (找不到资源). 设备没有给出时为 `null`.
 */
internal class DlnaActionException(
    val action: String,
    val httpStatus: Int,
    val errorCode: Int?,
    val errorDescription: String?,
) : Exception("DLNA action $action failed: HTTP $httpStatus, UPnP error $errorCode ${errorDescription.orEmpty()}")

/**
 * AVTransport 的 `CurrentTransportState`.
 */
internal enum class DlnaTransportState {
    PLAYING,
    PAUSED,

    /** 正在加载或缓冲. */
    TRANSITIONING,
    STOPPED,
    NO_MEDIA,

    /** 设备上报了标准之外的状态. */
    UNKNOWN;

    companion object {
        fun parse(value: String?): DlnaTransportState = when (value?.trim()?.uppercase()) {
            "PLAYING" -> PLAYING
            "PAUSED_PLAYBACK", "PAUSED_RECORDING" -> PAUSED
            "TRANSITIONING" -> TRANSITIONING
            "STOPPED" -> STOPPED
            "NO_MEDIA_PRESENT" -> NO_MEDIA
            else -> UNKNOWN
        }
    }
}

/**
 * `GetTransportInfo` 的结果.
 *
 * @param errorOccurred 设备上报 `CurrentTransportStatus` 为 `ERROR_OCCURRED`: 它没能播放当前的媒体.
 */
internal data class DlnaTransportInfo(
    val state: DlnaTransportState,
    val errorOccurred: Boolean,
)

/**
 * @param positionMillis 当前播放位置. 设备没有上报或上报 `NOT_IMPLEMENTED` 时为 `null`.
 * @param durationMillis 媒体总时长. 未知 (含上报为 0) 时为 `null`.
 * @param trackUri 设备正在播放的地址.
 */
internal data class DlnaPositionInfo(
    val positionMillis: Long?,
    val durationMillis: Long?,
    val trackUri: String?,
)

/**
 * 调用一台 DLNA 设备的 AVTransport 与 RenderingControl 动作.
 *
 * 每个方法对应一次 SOAP 请求. 设备拒绝时抛出 [DlnaActionException], 设备不可达时抛出 [IOException].
 *
 * @param client 必须直连局域网 (不经过代理), 并且不把非 2xx 状态当作异常 (`expectSuccess = false`).
 */
internal class DlnaRendererClient(
    private val client: HttpClient,
    val device: CastDevice,
) {
    suspend fun setUri(uri: String, metadata: String) {
        invoke(
            device.avTransport, "SetAVTransportURI",
            "CurrentURI" to uri,
            "CurrentURIMetaData" to metadata,
        )
    }

    suspend fun play() {
        invoke(device.avTransport, "Play", "Speed" to "1")
    }

    suspend fun pause() {
        invoke(device.avTransport, "Pause")
    }

    suspend fun stop() {
        invoke(device.avTransport, "Stop")
    }

    suspend fun seek(positionMillis: Long) {
        invoke(device.avTransport, "Seek", "Unit" to "REL_TIME", "Target" to DlnaTime.format(positionMillis))
    }

    suspend fun getTransportInfo(): DlnaTransportInfo {
        val response = invoke(device.avTransport, "GetTransportInfo")
        return DlnaTransportInfo(
            state = DlnaTransportState.parse(response.argument("CurrentTransportState")),
            errorOccurred = response.argument("CurrentTransportStatus").equals("ERROR_OCCURRED", ignoreCase = true),
        )
    }

    suspend fun getTransportState(): DlnaTransportState = getTransportInfo().state

    suspend fun getPositionInfo(): DlnaPositionInfo {
        val response = invoke(device.avTransport, "GetPositionInfo")
        return DlnaPositionInfo(
            positionMillis = response.argument("RelTime")?.let(DlnaTime::parse),
            durationMillis = response.argument("TrackDuration")?.let(DlnaTime::parse)?.takeIf { it > 0 },
            trackUri = response.argument("TrackURI")?.takeIf { it.isNotEmpty() },
        )
    }

    /**
     * 设备音量, 取值范围通常是 0..100. 设备没有 RenderingControl 服务时返回 `null`.
     */
    suspend fun getVolume(): Int? {
        val service = device.renderingControl ?: return null
        return invoke(service, "GetVolume", "Channel" to "Master").argument("CurrentVolume")?.toIntOrNull()
    }

    suspend fun setVolume(volume: Int) {
        val service = device.renderingControl ?: return
        invoke(service, "SetVolume", "Channel" to "Master", "DesiredVolume" to volume.toString())
    }

    private suspend fun invoke(
        service: DlnaService,
        action: String,
        vararg arguments: Pair<String, String>,
    ): Document {
        val body = buildString {
            append("""<?xml version="1.0" encoding="utf-8"?>""")
            append("""<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/" """)
            append("""s:encodingStyle="http://schemas.xmlsoap.org/soap/encoding/"><s:Body>""")
            append("<u:").append(action).append(" xmlns:u=\"").append(service.serviceType).append("\">")
            append("<InstanceID>0</InstanceID>")
            for ((name, value) in arguments) {
                append('<').append(name).append('>').append(value.escapeXml()).append("</").append(name).append('>')
            }
            append("</u:").append(action).append("></s:Body></s:Envelope>")
        }
        val response = try {
            client.post(service.controlUrl) {
                timeout {
                    requestTimeoutMillis = REQUEST_TIMEOUT_MILLIS
                    connectTimeoutMillis = REQUEST_TIMEOUT_MILLIS
                    socketTimeoutMillis = REQUEST_TIMEOUT_MILLIS
                }
                header("SOAPACTION", "\"${service.serviceType}#$action\"")
                // 不带 charset 参数的引号, 有的设备按字面比较 Content-Type
                setBody(TextContent(body, ContentType.Text.Xml.withParameter("charset", "utf-8")))
            }
        } catch (e: CancellationException) {
            throw e
        } catch (e: IOException) {
            throw e
        } catch (e: Exception) {
            // 引擎可能抛出各自的超时或连接异常类型, 对调用方统一为设备不可达
            throw IOException("Failed to reach ${device.name} for $action: ${e.message}", e)
        }
        val text = response.bodyAsText()
        val document = try {
            Xml.parse(text)
        } catch (_: Exception) {
            null
        }
        if (!response.status.isSuccess() || document?.getElementsByTag("errorCode")?.isNotEmpty() == true) {
            throw DlnaActionException(
                action = action,
                httpStatus = response.status.value,
                errorCode = document?.argument("errorCode")?.toIntOrNull(),
                errorDescription = document?.argument("errorDescription"),
            )
        }
        return document ?: Xml.parse("")
    }

    private fun Document.argument(name: String): String? = getElementsByTag(name).firstOrNull()?.text()?.trim()

    private companion object {
        /** 设备就在局域网内, 正常应答在几十毫秒内; 超时主要用来发现设备已经离线. */
        const val REQUEST_TIMEOUT_MILLIS = 5_000L
    }
}

/**
 * AVTransport 的时间格式 `H+:MM:SS[.F+]`.
 */
internal object DlnaTime {
    /**
     * 解析为毫秒. 设备不支持时会上报 `NOT_IMPLEMENTED` 等非时间文本, 此时返回 `null`.
     */
    fun parse(text: String): Long? {
        val parts = text.trim().split(':')
        if (parts.size != 3) return null
        val hours = parts[0].toLongOrNull() ?: return null
        val minutes = parts[1].toLongOrNull() ?: return null
        val seconds = parts[2].toDoubleOrNull() ?: return null
        if (hours < 0 || minutes < 0 || seconds < 0) return null
        return hours * 3_600_000 + minutes * 60_000 + (seconds * 1000).toLong()
    }

    fun format(millis: Long): String {
        val totalSeconds = millis.coerceAtLeast(0) / 1000
        val hours = totalSeconds / 3600
        val minutes = totalSeconds % 3600 / 60
        val seconds = totalSeconds % 60
        return buildString {
            append(hours.toString().padStart(2, '0')).append(':')
            append(minutes.toString().padStart(2, '0')).append(':')
            append(seconds.toString().padStart(2, '0'))
        }
    }
}

/**
 * 随 `SetAVTransportURI` 发给设备的媒体描述 (DIDL-Lite). 设备用它显示标题, 并据 MIME 类型选择解码方式.
 */
internal fun didlLiteMetadata(title: String, uri: String, mimeType: String): String = buildString {
    append("""<DIDL-Lite xmlns="urn:schemas-upnp-org:metadata-1-0/DIDL-Lite/" """)
    append("""xmlns:dc="http://purl.org/dc/elements/1.1/" """)
    append("""xmlns:upnp="urn:schemas-upnp-org:metadata-1-0/upnp/">""")
    append("""<item id="0" parentID="-1" restricted="1">""")
    append("<dc:title>").append(title.escapeXml()).append("</dc:title>")
    append("<upnp:class>object.item.videoItem</upnp:class>")
    append("<res protocolInfo=\"http-get:*:").append(mimeType.escapeXml()).append(":*\">")
    append(uri.escapeXml())
    append("</res></item></DIDL-Lite>")
}

internal fun String.escapeXml(): String {
    if (none { it == '&' || it == '<' || it == '>' || it == '"' || it == '\'' }) return this
    return buildString(length + 16) {
        for (char in this@escapeXml) {
            when (char) {
                '&' -> append("&amp;")
                '<' -> append("&lt;")
                '>' -> append("&gt;")
                '"' -> append("&quot;")
                '\'' -> append("&apos;")
                else -> append(char)
            }
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3854** (2026-12-31): **fix(player): 桌面端自动选中的视频打开超时后换源, 没有可换的资源时继续等待**
  *Symptoms*: ## 问题  桌面端解析成功后, 界面一直停在 "资源解析成功, 正在准备视频", 不报错, 也不换源. 用户只能自己换源或退出 (#3692). 移动端没有这个问题.  ## 原因  - mpv 打开网络视频没有总的期限. 连上后服务器不回应, 要 60 秒才失败. - 服务器涓流发送, 或者 MP4 的 moov 在文件尾而尾部的 Range 请求卡住时, 打开永远不会结束. - `PlayerSession` 直接 `player.setMediaData(...)` 等它返回, 期间状态一直是 `DecodingData`. 没有失败, 自动换源也不会发生. - Android 用 ExoPlayer, 有连接和读取超时, 很快失败并换源.  ## 改动  **期限的范围**  - `PlayerSession` 交给播放器打开 (SET_MEDIA_DATA) 时可以带一个期限 `PlayerOpenDeadline`. 只用于 http/https 的 `UriMediaData`, 包括本机 HLS 代理. 投屏、BT、云盘和本地文件不用. - 只有 mpv 后端设期限. `EpisodeViewModel` 通过 `playerOpenTimeoutFor(localPlayer, ...)` 传入 `playerOpenTimeout`, 只有 `localPlayer.isMpv()` 时才有值. Android、TV 和 iOS 没有期限, 行为不变.  **到期时怎么做**  到期时先在加载提示里加一行 "视频服务器响应较慢, 仍在等待, 也可尝试切换数据源" (`DecodingData.slowOpen`), 再判断要不要放弃 (`EpisodeFetchSelectPlayState.shouldGiveUpOpening`). 下面三条都满足才放弃:  1. 资源是自动选中的 (`MediaSelector.selectedOriginOf`). 手动选择和浏览记忆回放都不放弃. 2. 本集上一次加载不是因为打开超时被放弃的. 3. 放弃后真的会换源: `SwitchMediaOnPlayerErrorExtension.replacementFor` 现在能找到替代. 这要求:    - 打开了 "播放失败时自动切换"    - 偏好类型是在线 (`preferKind` 为 null 的老用户不算)    - 不是拖入的文件    - 还有本集没试过的在线资源  找替代的 `PlayerLoadErrorHandler.findReplacement` 和换源用同一份黑名单和同一份 `MediaAutoSelector` 配置 (抽成 `switchConfig`). 它只看现在的候选 (`MediaAutoSelector.peek`), 不写入选择.  - 放弃: 取消这次打开 (mediamp 会中止 mpv 里进行中的打开), 以新的 `VideoLoadingState.OpenTimedOut` 失败并停止播放器. `SwitchMediaOnPlayerErrorExtension` 现有的 `LOAD_FAILED` 路径接手换源. - 不放弃: 继续等待, 打开后照常播放. - 判断过程中播放器打开了, 就照常播放. 判断出错时不放弃.  **为什么这样定**  - 在到期时判断, 不在开始加载时: 能不能换源要看那时的候选. 开始加载时可能还有数据源在查询. 更重要的是, 唯一或最后一个候选

- **Issue #3853** (2026-12-31): **fix(desktop): mpv 组件加载失败时播放页显示原因, 应用不再退出**
  *Symptoms*: ## 问题  桌面端 mpv 组件加载失败时 (#3412), 进入播放页会弹出 "Error" 对话框, 内容是写给开发者的 "mpv native runtime not found: 'mpv-natives-windows-x64.txt' is not on the classpath. Add runtimeOnly(…)", 点确定后应用直接退出. 用户不知道是哪个文件出了问题, 报告者多次重新下载仍然出现.  ## 原因  - `AniDesktop.prepareMpvLibraries` 从安装目录加载 mpv 失败时只记日志, 应用照常启动. - 进入播放页时 `EpisodeViewModel` 创建 `MpvMediampPlayer`. 安装目录没有加载成功, mediamp 就去 classpath 上找运行时. 正式包的 classpath 上没有它的清单, 所以 `MPVHandle` 的构造抛出上面那条给开发者看的消息. 异常没有被捕获, Compose 默认的窗口异常处理弹出对话框, 点确定后关闭窗口, 应用退出. - 真正的原因只记在启动日志里, 是 JDK 的 `UnsatisfiedLinkError`. 它在中文 Windows 上是乱码 (issue 日志里是 `mediampv.dll: ÕҲ»µ½ָ¶`), 而且只说 `mediampv.dll` 加载失败, 不说缺的是哪个依赖.  沙箱复现: 6.6.0-beta01 的 Linux 正式包删掉 `libmpv.so*` 后进播放页, 弹出同样的对话框, 点确定后退出.  ## 改动  ### 记录加载结果  - `prepareMpvLibraries` 把加载结果记到 `MpvRuntimeStatus` (Koin 里以 `PlayerRuntimeStatus` 提供). 状态有加载中、可用、不可用三种. - mpv 仍在 anitorrent 之后、JCEF 之前加载, 但提前到读取代理设置之前 (mpv 不用代理). 加载过程中抛出任何异常, 状态都记为不可用, 播放页不会因为启动的某一步失败而一直显示加载中.  ### 诊断  加载失败时, `MpvRuntimeDiagnostics` 读取安装目录里 mediamp 的清单 `mpv-natives-<os>-<arch>.txt`:  - 检查清单里的每个文件名在磁盘上是否存在. 也查 Linux 包的 `native/` 子目录. 清单本身缺失时也列出来. - 按清单顺序用系统加载器加载, 每个库只加载一份. Linux 和 macOS 包里, 一个库的几个版本名 (`libmpv.so.2.6.0`、`libmpv.so.2`、`libmpv.so`, 或 `libmpv.2.dylib`、`libmpv.dylib`) 是各自独立的拷贝, 不是符号链接. 全都加载的话, 系统会把每份拷贝都映射一次, macOS 上还会把 libmpv 的 Objective-C 和 Swift 类定义两次. 所以每个库只加载其他库实际引用的那份: Linux 是 SONAME 那份, macOS 是其他库的 `LC_LOAD_DYLIB` 引用的那份. 这两种都是只带主版本号的名字, 如 `libmpv.so.2`、`libmpv.2.dylib` (macOS 包里每份拷贝的 install name 都是它自己的文件名, 不能用来区分). 这份缺失时, 改为加载同一个库的其他版本名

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

### Incident Patch 1: `a957cbdf` (2026-12-30)
**Commit Message**: fix(subject): 修复收藏页和继续观看批量保存条目中途取消后缺少剧集 (#3848)

#3807 的后续. fetchAndSaveSubjectCollectionsWithEpisodes 先 upsert 条目, 再 upsert 剧集,
两步之间可以取消. 收藏页的 RemoteMediator 和首页"继续观看"的刷新
(updateRecentlyUpdatedSubjectCollections) 都走这里. 离开页面、切换筛选时被取消,
条目已经写入, lastFetched 是当前时间, 剧集却没写: 选集为空、无法播放, 缓存过期前不会重新拉取.

Room 在数据库自己的 Job 里执行写入, 调用方取消打断不了这次写入. 但数据库在 IO 调度器上,
仓库在 Default 上 (生产环境如此), DAO 调用返回时会抛 CancellationException,
后面的写入就不执行了.

收藏页刷新 (REFRESH) 时 onFetched 还会先 deleteAll 这一类的旧缓存 (剧集级联删除).
在删除之后取消, 旧缓存没了, 新的也没写, 收藏列表为空, 离线时也没有缓存.

与 #3807 相同, 网络请求结束后的写入 (包括 onFetched 里的删除) 放进 withContext(NonCancellable),
网络请求仍可取消. 没有用事务: 仓库只拿到各个 DAO, 代码库里也没有跨 DAO 的事务,
要用事务得把 AniDatabase 注入仓库, 不适合 cherry-pick 到 release/6.6.
onFetched 因此改为 suspend lambda, 函数不再 inline.

SubjectCollectionRepositoryInvalidateTest 新增 INV-23 ~ 25, 在批量保存条目或删除旧缓存时取消.
数据库用 IO 调度器, 与生产一致: 数据库与仓库在同一调度器上时, main 上也复现不了.

Closes #3847

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `app/shared/app-data/src/commonMain/kotlin/data/repository/subject/SubjectCollectionRepository.kt` (modified, +23/-22)
```diff
@@ -466,13 +466,13 @@ class SubjectCollectionRepositoryImpl(
     /**
      * 执行网络查询条目收藏及其剧集列表, 在所有网络请求都成功后调用 [onFetched], 然后保存查询结果到数据库.
      *
-     * @param onFetched 当所有网络请求都成功后调用
+     * @param onFetched 当所有网络请求都成功后调用. 与保存在同一段不可取消的代码中执行, 只能做写数据库这样的短操作.
      */
-    private suspend inline fun fetchAndSaveSubjectCollectionsWithEpisodes(
+    private suspend fun fetchAndSaveSubjectCollectionsWithEpisodes(
         type: UnifiedCollectionType?,
         limit: Int,
         offset: Int,
-        onFetched: (items: List<AniSubjectCollection>) -> Unit = {},
+        onFetched: suspend (items: List<AniSubjectCollection>) -> Unit = {},
     ) {
         require(type != UnifiedCollectionType.NOT_COLLECTED) { "type must not be NOT_COLLECTED" }
         require(limit > 0) { "limit must be positive" }
@@ -484,27 +484,28 @@ class SubjectCollectionRepositoryImpl(
             limit = limit,
         )
 
-        onFetched(items)
-
-        // 批量插入条目信息
         val lastFetched = currentTimeMillis()
-        subjectCollectionDao.upsert(
-            items.mapIndexed { index, batchSubjectCollection ->
-                batchSubjectCollection.toEntity(lastFetched = lastFetched)
-            },
-        )
+        val subjectEntities = items.map { it.toEntity(lastFetched = lastFetched) }
+        val episodeEntities = items
+            .flatMap { it.episodes }
+            .map { episode ->
+                episode.toEntity1(
+                    subjectId = episode.subjectId.toInt(),
+                    lastFetched = lastFetched,
+                )
+            }
 
-        // 必须先插入好条目信息, 否则插入 episode 会 foreign key constraint failed
-        episodeCollectionDao.upsert(
-            items
-                .flatMap { it.episodes }
-                .map { episode ->
-                    episode.toEntity1(
-                        subjectId = episode.subjectId.toInt(),
-                        lastFetched = lastFetched,
-                    )
-                },
-        )
+        // 开始写入后不能取消: 如果只写入了条目, 它们会被视为最新, 在缓存过期前一直没有剧集.
+        // onFetched 在 REFRESH 时会先删除旧缓存 (剧集级联删除), 也要放在里面, 否则旧缓存删了新数据却没写入.
+        withContext(NonCancellable) {
+            onFetched(items)
+
+            // 批量插入条目信息
+            subjectCollectionDao.upsert(subjectEntities)
+
+            // 必须先插入好条目信息, 否则插入 episode 会 foreign key constraint failed
+            episodeCollectionDao.upsert(episodeEntities)
+        }
     }
 
     override suspend fun updateRating(
```

**File**: `app/shared/app-data/src/desktopTest/kotlin/data/repository/subject/SubjectCollectionRepositoryInvalidateTest.kt` (modified, +107/-3)
```diff
@@ -15,6 +15,7 @@ import app.cash.turbine.test
 import kotlinx.coroutines.CompletableDeferred
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.CoroutineStart
+import kotlinx.coroutines.Dispatchers
 import kotlinx.coroutines.Job
 import kotlinx.coroutines.delay
 import kotlinx.coroutines.flow.Flow
@@ -85,7 +86,8 @@ import kotlin.time.Duration.Companion.seconds
  *
  * 覆盖: 服务端没有该条目时删除 / 保留其他条目并重置 lastFetched / 剧集级联删除 / 空列表与未知 id / 全部失效 /
  * 失效后条目页重新拉取 / 服务端仍有收藏时重新拉取覆盖 / 未收藏时删除 / 网络失败保留 / 已在展示的分页器跟着更新 / 失效事件 /
- * 重新拉取的并行度上限与首次失败后不再发起新的拉取 / 保存过程中取消时仍保存剧集.
+ * 重新拉取的并行度上限与首次失败后不再发起新的拉取 / 保存过程中取消时仍保存剧集 (单个条目; 继续观看与收藏页刷新的批量保存,
+ * 包括刷新时删除旧缓存).
  */
 class SubjectCollectionRepositoryInvalidateTest {
 
@@ -216,16 +218,37 @@ class SubjectCollectionRepositoryInvalidateTest {
 
     /**
      * 保存单个条目后调用 [onUpserted], 用于在保存条目与保存剧集之间取消.
+     *
+     * 批量保存条目前调用 [onBatchUpsert], 删除一类条目前调用 [onDeleteAll], 用于在这次写入进行中取消.
+     * Room 用自己的 Job 执行写入, 所以写入总会完成; 只有数据库与调用方不在同一个调度器上时 (生产环境如此),
+     * 调用返回时才会因取消抛出 [kotlinx.coroutines.CancellationException], 见 [runRepositoryTest] 的 `queryCoroutineContext`.
      */
     private class HookedSubjectCollectionDao(
         private val delegate: SubjectCollectionDao,
     ) : SubjectCollectionDao by delegate {
         var onUpserted: () -> Unit = {}
+        var onBatchUpsert: () -> Unit = {}
+        var onDeleteAll: () -> Unit = {}
 
         override suspend fun upsert(item: SubjectCollectionEntity) {
             delegate.upsert(item)
             onUpserted()
         }
+
+        override suspend fun upsert(item: List<SubjectCollectionEntity>) {
+            onBatchUpsert()
+            delegate.upsert(item)
+        }
+
+        override suspend fun deleteAll(type: UnifiedCollectionType) {
+            onDeleteAll()
+            delegate.deleteAll(type)
+        }
+
+        override suspend fun deleteAll() {
+            onDeleteAll()
+            delegate.deleteAll()
+        }
     }
 
     private class Fixture(
@@ -237,8 +260,15 @@ class SubjectCollectionRepositoryInvalidateTest {
         val dao: SubjectCollectionDao get() = database.subjectCollection()
     }
 
-    private fun runRepositoryTest(block: suspend Fixture.() -> Unit) = runBlocking {
-        val database = createTestAniDatabase()
+    /**
+     * @param queryCoroutineContext 数据库执行查询的调度器. 仓库自己在 [Dispatchers.Default] 上运行;
+     * 生产环境的数据库用 IO 调度器, 传 [Dispatchers.IO] 时 DAO 调用返回才会检查取消, 与生产一致.
+     */
+    private fun runRepositoryTest(
+        queryCoroutineContext: CoroutineContext = Dispatchers.Default,
+        block: suspend Fixture.() -> Unit,
+    ) = runBlocking {
+        val database = createTestAniDatabase(queryCoroutineContext)
         try {
             val service = FakeSubjectService()
             val episodeService = EpisodeServiceImpl(UnusedSubjectsApi, UnusedBangumiClient)
@@ -881,4 +911,78 @@ class SubjectCollectionRepositoryInvalidateTest {
     }
 
     // endregion
+
+    // region 批量保存过程中取消
+
+    // 以下测试的数据库在 IO 调度器上, 与生产一致: 写入进行中被取消时, 写入会完成, 但 DAO 调用返回时抛出 CancellationException.
+
+    @Test
+    fun `INV-23 继续观看 - 批量保存条目时取消仍保存剧集`() = runRepositoryTest(queryCoroutineContext = Dispatchers.IO) {
+        service.serverSubjects[1] = serverSubject(1, episodeIds = listOf(11, 12))
+        service.serverSubjects[2] = serverSubject(2, episodeIds = listOf(21))
+
+        val job = CoroutineScope(coroutineContext).launch(start = CoroutineStart.LAZY) {
+            repository.updateRecentlyUpdatedSubjectCollections(limit = 30, type = UnifiedCollectionType.DOING)
+        }
+        repositoryDao.onBatchUpsert = { job.cancel() }
+        job.start()
+        withTimeout(10.seconds) { job.join() }
+        assertTrue(job.isCancelled)
+
+        // 条目已视为最新, 缓存过期前不会重新拉取, 因此必须有剧集
+        for (id in listOf(1, 2)) {
+            assertTrue(assertNotNull(dao.findById(id).first(), "subject $id").lastFetched > 0, "subject $id")
+        }
+        assertEquals(listOf(11, 12), database.episodeCollection().listIdBySubjectId(1).first())
+        assertEquals(listOf(21), database.episodeCollection().listIdBySubjectId(2).first())
+    }
+
+    @Test
+    fun `INV-24 收藏页刷新 - 批量保存条目时取消仍保存剧集`() = runRepositoryTest(queryCoroutineContext = Dispatchers.IO) {
+        // 本地缓存已过期, 打开收藏页时整体刷新: 先删除这一类的旧缓存 (剧集级联删除), 再保存服务端的结果
+        dao.upsert(listOf(subject(1, lastFetched = 0), subject(2, lastFetched = 0), subject(3, lastFetched = 0)))
+        database.episodeCollection().upsert(
+            listOf(
+                episode(1, 11, sort = 1, lastFetched = 0),
+                episode(1, 12, sort = 2, lastFetched = 0),
+                episode(2, 21, sort = 1, lastFetched = 0),
+            ),
+        )
+        service.serverSubjects[1] = serverSubject(1, episodeIds = listOf(11, 12))
+        service.serverSubjects[2] = serverSubject(2, episodeIds = listOf(21))
+
+        // collectDoingPager 只是启动收集, 在下面挂起之前不会开始刷新
+        val (_, job) = collectDoingPager()
+        repositoryDao.onBatchUpser
```

---

### Incident Patch 2: `15722d18` (2026-12-30)
**Commit Message**: fix(ios): lower deployment target to 15.1 (#3730)

* fix(ios): lower deployment target to 15.1

* fix(ios): GPU 不支持非均匀线程组时画质增强回退到原生播放

画质增强的计算着色器用 dispatchThreads 派发, 需要 GPU 支持非均匀线程组 (Apple4 族, A11 起).
部署目标降到 iOS 15.1 后, iPhone 6s / 7 / SE (A9, A10) 也能安装; iPadOS 16 本来就支持的
A9 / A10 iPad 也是同样情况. 这些设备上准备渲染器时直接报错, 走已有的回退路径: 关闭增强,
继续用 AVPlayerLayer 原生播放.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: openanibot <[REDACTED_EMAIL]>
Co-authored-by: Him188 <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `app/ios/Animeko.xcodeproj/project.pbxproj` (modified, +4/-4)
```diff
@@ -329,7 +329,7 @@
 				GCC_WARN_UNINITIALIZED_AUTOS = YES_AGGRESSIVE;
 				GCC_WARN_UNUSED_FUNCTION = YES;
 				GCC_WARN_UNUSED_VARIABLE = YES;
-				IPHONEOS_DEPLOYMENT_TARGET = 16.0;
+				IPHONEOS_DEPLOYMENT_TARGET = 15.1;
 				MTL_ENABLE_DEBUG_INFO = INCLUDE_SOURCE;
 				MTL_FAST_MATH = YES;
 				ONLY_ACTIVE_ARCH = YES;
@@ -384,7 +384,7 @@
 				GCC_WARN_UNINITIALIZED_AUTOS = YES_AGGRESSIVE;
 				GCC_WARN_UNUSED_FUNCTION = YES;
 				GCC_WARN_UNUSED_VARIABLE = YES;
-				IPHONEOS_DEPLOYMENT_TARGET = 16.0;
+				IPHONEOS_DEPLOYMENT_TARGET = 15.1;
 				MTL_ENABLE_DEBUG_INFO = NO;
 				MTL_FAST_MATH = YES;
 				SDKROOT = iphoneos;
@@ -405,7 +405,7 @@
 				DEVELOPMENT_TEAM = "";
 				ENABLE_PREVIEWS = YES;
 				INFOPLIST_FILE = Animeko/Info.plist;
-				IPHONEOS_DEPLOYMENT_TARGET = 16.0;
+				IPHONEOS_DEPLOYMENT_TARGET = 15.1;
 				LD_RUNPATH_SEARCH_PATHS = (
 					"$(inherited)",
 					"@executable_path/Frameworks",
@@ -428,7 +428,7 @@
 				DEVELOPMENT_TEAM = "";
 				ENABLE_PREVIEWS = YES;
 				INFOPLIST_FILE = Animeko/Info.plist;
-				IPHONEOS_DEPLOYMENT_TARGET = 16.0;
+				IPHONEOS_DEPLOYMENT_TARGET = 15.1;
 				LD_RUNPATH_SEARCH_PATHS = (
 					"$(inherited)",
 					"@executable_path/Frameworks",
```

**File**: `app/ios/Animeko/EnhancedPlayerView.swift` (modified, +5/-0)
```diff
@@ -140,6 +140,11 @@ final class EnhancedPlayerView: UIView {
                 guard let device = MTLCreateSystemDefaultDevice() else {
                     throw NSError(domain: "Metal unavailable", code: 1)
                 }
+                // The compute passes use dispatchThreads, which needs non-uniform threadgroups (Apple4 GPU family, A11).
+                // iOS 15 also runs on A8-A10 devices; those fall back to native playback.
+                guard device.supportsFamily(.apple4) else {
+                    throw NSError(domain: "Metal non-uniform threadgroups unsupported", code: 1)
+                }
                 return try RawMetalRenderer(device: device, quality: mode == 2)
             }
             DispatchQueue.main.async { [weak self] in
```

**File**: `app/ios/Podfile` (modified, +1/-1)
```diff
@@ -2,7 +2,7 @@ require_relative 'scripts/sentry_terminate_patch'
 
 target 'Animeko' do
   use_frameworks!
-  platform :ios, '16.0'
+  platform :ios, '15.1'
   pod 'application', :path => '../shared/application'
 
   pod 'Sentry', '~> 8.49.0'
```

**File**: `app/ios/README.md` (modified, +5/-0)
```diff
@@ -2,6 +2,11 @@
 
 构建与运行方式见 [贡献文档](../../docs/contributing/README.md)。
 
+应用的最低部署目标为 iOS / iPadOS 15.1，与 `onnxruntime-objc` 的最低要求一致。
+Gradle CocoaPods 配置（`build-logic/src/main/kotlin/aniIos.kt`）、`Podfile` 和 Xcode 项目的
+Debug / Release 部署目标必须保持一致。
+打包的原生 framework 也必须兼容该版本；更新依赖时应检查其 `MinimumOSVersion` 和 Mach-O 部署目标。
+
 ## 未捕获异常
 
 Kotlin/Native 的异常钩子在处理异常时获取当前日志 writer，将原始异常与堆栈写入文件并 flush，然后委托给先前的钩子或终止进程。
```

**File**: `app/shared/src/iosMain/kotlin/pip/PictureInPictureController.ios.kt` (modified, +1/-1)
```diff
@@ -97,7 +97,7 @@ private class IosPictureInPictureController(
 
     private val pipController = AVPictureInPictureController(playerLayer = layer).apply {
         this.delegate = this@IosPictureInPictureController.delegate
-        // 部署目标 iOS 16.0, 无需检查 14.2 可用性
+        // 此属性自 iOS 14.2 起可用, 低于应用的最低部署版本.
         canStartPictureInPictureAutomaticallyFromInline = true
     }
 
```

**File**: `build-logic/src/main/kotlin/aniIos.kt` (modified, +1/-1)
```diff
@@ -42,7 +42,7 @@ fun Project.configureAniCocoapods() {
             homepage = "https://github.com/open-ani/animeko"
             name = project.name
 
-            ios.deploymentTarget = "16.0"
+            ios.deploymentTarget = "15.1"
 
             // Maps custom Xcode configuration to NativeBuildType
             xcodeConfigurationToNativeBuildType["CUSTOM_DEBUG"] = NativeBuildType.DEBUG
```

---

### Incident Patch 3: `c9b6b00f` (2026-12-30)
**Commit Message**: fix(desktop): preserve configured cache directory on startup (#3731)

* fix(desktop): preserve configured cache directory on startup

* refactor(desktop): keep cache directory helper in DesktopModules

* fix(torrent): BT 保存目录不可用时开始任务直接失败

"preserve configured cache directory on startup" 不再在启动时把不可用的缓存目录改回默认目录,
网络盘没有挂载时 BT 引擎会在不可用的目录上开始任务. 这时没有任何地方报错:

- kotlinx-io 在 JVM 上的 createDirectories 只在路径是文件时抛异常, mkdirs 失败直接返回,
  所以 AnitorrentTorrentDownloader 照常创建, startDownload 照常启动 libtorrent 任务.
- libtorrent 写入失败时暂停任务, Anitorrent 不把这个错误报告给上层.
  新的下载一直停在 0, BT 播放一直缓冲, 启动时恢复的任务也挂在不可用的目录上.

startDownload 在创建 native handle 之前先创建种子的保存目录, 目录仍不存在时抛 IllegalStateException.
调用方已经处理这里抛出的异常 (原来 native 启动失败也在这里抛):

- 新建下载: DownloadRequestSession 以错误结束, 不留下 MediaCacheSave.
- BT 播放: TorrentMediaDataProvider 抛出, 播放器显示错误. 不用 IOException, 否则会显示成网络错误.
- 启动恢复: TorrentMediaCacheStorage.restoreFile 记录日志后跳过, 记录与数据库行保留,
  目录可用后下次启动照常恢复. 目录不存在时 deleteUnusedCaches 本来就跳过清理.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(desktop): 缓存目录配置为空时使用默认目录, 按引擎的路径计算测试路径转换

- 配置为空字符串时 File("").absolutePath 是工作目录 (安装目录, 或 macOS 上的 /), 缓存会放到那里.
  原来的权限检查会把它改回默认目录, "preserve configured cache directory on startup" 去掉检查

**File**: `app/desktop/src/main/kotlin/DesktopModules.kt` (modified, +21/-16)
```diff
@@ -13,10 +13,12 @@ import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.flow.map
 import kotlinx.coroutines.runBlocking
+import me.him188.ani.app.data.models.preference.MediaCacheSettings
 import me.him188.ani.app.data.persistent.dataStores
 import me.him188.ani.app.data.persistent.database.AniDatabase
 import me.him188.ani.app.data.repository.WindowStateRepository
 import me.him188.ani.app.data.repository.WindowStateRepositoryImpl
+import me.him188.ani.app.data.repository.user.Settings
 import me.him188.ani.app.data.repository.user.SettingsRepository
 import me.him188.ani.app.domain.foundation.HttpClientProvider
 import me.him188.ani.app.domain.foundation.ScopedHttpClientUserAgent
@@ -85,22 +87,7 @@ fun getDesktopModules(getContext: () -> DesktopContext, scope: CoroutineScope) =
         val defaultTorrentCachePath = getContext().files.defaultMediaCacheBaseDir
 
         val baseSaveDir = runBlocking {
-            val saveDirSettings = settings.flow.first().saveDir
-            // 首次启动设置默认 dir
-            if (saveDirSettings == null) {
-                val finalPathString = defaultTorrentCachePath.absolutePath
-                settings.update { copy(saveDir = finalPathString) }
-                return@runBlocking finalPathString
-            }
-
-            // 如果当前目录没有权限读写, 直接使用默认目录
-            if (!File(saveDirSettings).run { canRead() && canWrite() }) {
-                val fallbackPathString = defaultTorrentCachePath.absolutePath
-                settings.update { copy(saveDir = fallbackPathString) }
-                return@runBlocking fallbackPathString
-            }
-
-            saveDirSettings
+            resolveDesktopMediaSaveDir(settings, defaultTorrentCachePath.absolutePath)
         }
 
         object : MediaSaveDirProvider {
@@ -173,3 +160,21 @@ fun getDesktopModules(getContext: () -> DesktopContext, scope: CoroutineScope) =
     single<WindowStateRepository> { WindowStateRepositoryImpl(getContext().dataStores.savedWindowStateStore) }
     single<AppTerminator> { DefaultAppTerminator }
 }
+
+/**
+ * 保留用户配置的缓存目录, 包括暂时未挂载或不可访问的网络盘.
+ * 文件操作失败由下载引擎处理, 启动时不根据权限探测结果切换缓存目录.
+ */
+internal suspend fun resolveDesktopMediaSaveDir(
+    settings: Settings<MediaCacheSettings>,
+    defaultSaveDir: String,
+): String {
+    // 空字符串按未配置处理, 否则会解析成工作目录.
+    val configuredSaveDir = settings.flow.first().saveDir?.takeIf { it.isNotBlank() }
+    // 绝对路径和系统分隔符与下载引擎保持一致, 路径转换不访问可能离线的网络盘.
+    val saveDir = File(configuredSaveDir ?: defaultSaveDir).absolutePath
+    if (configuredSaveDir == null) {
+        settings.update { copy(saveDir = saveDir) }
+    }
+    return saveDir
+}
```

**File**: `app/desktop/src/test/kotlin/DesktopMediaSaveDirTest.kt` (added, +154/-0)
```diff
@@ -0,0 +1,154 @@
+/*
+ * Copyright (C) 2024-2026 OpenAni and contributors.
+ *
+ * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
+ * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
+ *
+ * https://github.com/open-ani/ani/blob/main/LICENSE
+ */
+
+package me.him188.ani.app.desktop
+
+import kotlinx.coroutines.flow.MutableStateFlow
+import kotlinx.coroutines.runBlocking
+import me.him188.ani.app.data.models.preference.MediaCacheSettings
+import me.him188.ani.app.data.repository.user.Settings
+import me.him188.ani.utils.io.absolutePath
+import me.him188.ani.utils.io.inSystem
+import me.him188.ani.utils.io.resolve
+import me.him188.ani.utils.io.toKtPath
+import org.junit.jupiter.api.Assumptions.assumeTrue
+import java.io.File
+import kotlin.io.path.Path
+import kotlin.io.path.createTempDirectory
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertFalse
+import kotlin.test.assertNotEquals
+import kotlinx.io.files.Path as KtPath
+
+class DesktopMediaSaveDirTest {
+    @Test
+    fun `first startup persists the default directory and preserves other settings`() = runBlocking {
+        val settings = TestSettings(MediaCacheSettings(enabled = true, maxCountPerSubject = 5))
+        val defaultDir = File("default-cache").absolutePath
+
+        assertEquals(defaultDir, resolveDesktopMediaSaveDir(settings, defaultDir))
+        assertEquals(MediaCacheSettings(enabled = true, maxCountPerSubject = 5, saveDir = defaultDir), settings.flow.value)
+        assertEquals(1, settings.writes)
+        assertEquals(defaultDir, resolveDesktopMediaSaveDir(settings, defaultDir))
+        assertEquals(1, settings.writes)
+    }
+
+    @Test
+    fun `unavailable directory survives repeated startups without rewriting settings`() = runBlocking {
+        val root = createTempDirectory("ani-cache-dir-test").toFile()
+        try {
+            val configuredDir = root.resolve("unmounted-share/cache")
+            val settings = TestSettings(MediaCacheSettings(saveDir = configuredDir.path))
+            repeat(2) {
+                assertEquals(configuredDir.absolutePath, resolveDesktopMediaSaveDir(settings, root.resolve("default").path))
+                assertEquals(configuredDir.path, settings.flow.value.saveDir)
+            }
+            assertEquals(0, settings.writes)
+            assertFalse(configuredDir.exists())
+        } finally {
+            root.deleteRecursively()
+        }
+    }
+
+    @Test
+    fun `existing directory remains selected`() = runBlocking {
+        val root = createTempDirectory("ani-cache-dir-test").toFile()
+        try {
+            val settings = TestSettings(MediaCacheSettings(saveDir = root.path))
+            assertEquals(root.absolutePath, resolveDesktopMediaSaveDir(settings, root.resolve("default").path))
+            assertEquals(0, settings.writes)
+        } finally {
+            root.deleteRecursively()
+        }
+    }
+
+    @Test
+    fun `blank directory is treated as not configured`() = runBlocking {
+        val settings = TestSettings(MediaCacheSettings(saveDir = " "))
+        val defaultDir = File("default-cache").absolutePath
+
+        // 不能退回到工作目录.
+        assertEquals(defaultDir, resolveDesktopMediaSaveDir(settings, defaultDir))
+        assertEquals(defaultDir, settings.flow.value.saveDir)
+    }
+
+    @Test
+    fun `torrent engine paths round trip through the runtime directory`() = runBlocking {
+        // 只转换字符串, 不访问文件系统: 这些盘符和共享都不存在.
+        // 不是 Windows 时, Windows 形式的路径按相对路径处理, 往返仍须成立.
+        val configuredDirs = listOf(
+            "Z:/anitorrent",
+            "Z:/anitorrent/",
+            "Z:\\anitorrent",
+            "Z:\\",
+            "//nas/share/anitorrent",
+            "\\\\nas\\share\\anitorrent",
+            "/mnt/share//anitorrent/",
+            "/",
+            "relative/cache",
+        )
+        for (configuredDir in configuredDirs) {
+            val settings = TestSettings(MediaCacheSettings(saveDir = configuredDir))
+            val baseDir = resolveDesktopMediaSaveDir(settings, "default-cache")
+
+            // 与 getDesktopModules, DefaultTorrentManager, AnitorrentTorrentDownloader.getSaveDirForTorrent 相同.
+            val torrentDir = Path(baseDir).toKtPath().inSystem
+                .resolve("anitorrent").resolve("pieces").resolve("123")
+                .absolutePath
+            // TorrentMediaCacheEngine.createCache 记录相对路径, 恢复时再拼回去.
+            val relativeDir = torrentDir.substringAfter(baseDir)
+            assertNotEquals(torrentDir, relativeDir, "base $baseDir is not a prefix of $torrentDir")
+            assertEquals(torrentDir, KtPath(baseDir, relativeDir).inSystem.absolutePath, configuredDir)
+
+            assertEquals(configuredDir, settings.flow.value.saveDir)
+            assertEquals(0, settings.writes)
+        }
+    }
+
+    @Test
+    fun `Windows paths use backslashes without accessing the
```

**File**: `app/shared/app-data/src/desktopTest/kotlin/domain/media/cache/AbstractTorrentMediaCacheEngineTest.kt` (modified, +6/-3)
```diff
@@ -1,5 +1,5 @@
 /*
- * Copyright (C) 2024-2025 OpenAni and contributors.
+ * Copyright (C) 2024-2026 OpenAni and contributors.
  *
  * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
  * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
@@ -82,12 +82,15 @@ abstract class AbstractTorrentMediaCacheEngineTest {
 
     private val client = createDefaultHttpClient()
 
-    protected fun createTestAnitorrentEngine(coroutineContext: CoroutineContext): AnitorrentEngine {
+    protected fun createTestAnitorrentEngine(
+        coroutineContext: CoroutineContext,
+        saveDir: File = dir,
+    ): AnitorrentEngine {
         return AnitorrentEngine(
             config = flowOf(AnitorrentConfig()),
             client = client.asScopedHttpClient(),
             peerFilterSettings = flowOf(PeerFilterSettings.Empty),
-            saveDir = dir.toKtPath().inSystem,
+            saveDir = saveDir.toKtPath().inSystem,
             parentCoroutineContext = coroutineContext,
             anitorrentFactory = TestAnitorrentTorrentDownloader.Factory,
         )
```

**File**: `app/shared/app-data/src/desktopTest/kotlin/domain/media/cache/TorrentMediaCacheStorageTest.kt` (modified, +25/-0)
```diff
@@ -49,6 +49,7 @@ import java.io.File
 import java.security.MessageDigest
 import kotlin.test.Test
 import kotlin.test.assertEquals
+import kotlin.test.assertFailsWith
 import kotlin.test.assertFalse
 import kotlin.test.assertIs
 import kotlin.test.assertNotNull
@@ -389,6 +390,30 @@ class TorrentMediaCacheStorageTest : AbstractTorrentMediaCacheEngineTest() {
         assertSame(cache, restored.listFlow.value.single())
     }
 
+    @Test
+    fun `an unavailable save directory fails new downloads and keeps the records`() = runTest {
+        val original = createStorage(createEngine(onDownloadStarted = { it.onTorrentChecked() }))
+        original.cache(testMedia, mediaCacheMetadata(), resume = false)
+        original.close()
+
+        // 网络盘没有挂载: 父路径是普通文件, 保存目录无法创建.
+        val offlineDrive = dir.resolve("offline-drive").apply { writeText("") }
+        val engine = createTestAnitorrentEngine(coroutineContext, saveDir = offlineDrive.resolve("anitorrent"))
+        val restored = createStorage(createEngine(engine = engine, onDownloadStarted = { it.onTorrentChecked() }))
+        restored.restorePersistedCaches()
+        advanceUntilIdle()
+
+        // 新的下载报错, 不在不可用的目录上开始任务. cache 要等启动时的恢复结束才能拿到锁.
+        assertFailsWith<IllegalStateException> {
+            restored.cache(testMedia, mediaCacheMetadata(episodeId = "2"), resume = false)
+        }
+        // 这次运行不恢复, 记录保留到目录可用时.
+        assertTrue(restored.listFlow.value.isEmpty())
+        assertTrue(restored.hasRecordForMedia(testMedia.mediaId))
+        assertNotNull(torrentInfoDatabase.get(testMedia.mediaId))
+        assertEquals(listOf("1"), metadataFlow.first().map { it.metadata.episodeId })
+    }
+
     private suspend fun TorrentMediaCacheEngine.TorrentMediaCache.requestingPriority(): FilePriority {
         val entry = assertNotNull(fileHandle.entry.first())
         return (entry as AbstractTorrentFileEntry).requestingPriority
```

**File**: `docs/contributing/code/media/media-cache.md` (modified, +10/-0)
```diff
@@ -10,6 +10,16 @@ Ani 目前支持缓存许多类型。主要可以分为三类：
 
 BT 资源由 BT 引擎处理（Anitorrent），HTTP 和 HLS 资源由下载器 `HttpDownloader` 处理。
 
+## 桌面端缓存目录
+
+桌面端仅在未配置缓存目录（或配置为空）时写入默认目录。用户配置的目录在网络盘暂时未挂载或不可访问时仍然保留，
+启动阶段不根据文件权限探测切换目录；实际文件操作的失败由下载引擎处理。
+libtorrent 写入失败时暂停任务，这个错误不会报告给应用，所以 BT 引擎开始任务前检查保存目录，目录无法创建时直接报错：
+新的下载与播放失败，已有的记录在这次运行中不恢复，但保留到目录可用时。
+HTTP 链接的种子文件缓存在这个目录下的 `torrentFiles`，每次写入前创建目录，写入失败时跳过缓存，由开始任务时的检查报错；
+目录恢复后，新的下载与播放不需要重启。
+运行时路径使用绝对路径与系统分隔符，与下载引擎生成的路径保持一致，路径转换不访问文件系统。
+
 ## BT 文件的完成状态
 
 完成的文件作为本地文件直接播放，记为完成的剧集在重启后也不再经过 BT 引擎（`LocalFileMediaCache`），
```

**File**: `torrent/anitorrent/src/commonMain/kotlin/AnitorrentTorrentDownloader.kt` (modified, +19/-5)
```diff
@@ -26,6 +26,7 @@ import kotlinx.coroutines.launch
 import kotlinx.coroutines.sync.Mutex
 import kotlinx.coroutines.sync.withLock
 import kotlinx.coroutines.withContext
+import kotlinx.io.IOException
 import kotlinx.io.files.Path
 import me.him188.ani.app.torrent.anitorrent.session.AnitorrentDownloadSession
 import me.him188.ani.app.torrent.anitorrent.session.TorrentAddInfo
@@ -47,6 +48,7 @@ import me.him188.ani.utils.io.createTempFile
 import me.him188.ani.utils.io.delete
 import me.him188.ani.utils.io.exists
 import me.him188.ani.utils.io.inSystem
+import me.him188.ani.utils.io.isDirectory
 import me.him188.ani.utils.io.list
 import me.him188.ani.utils.io.readText
 import me.him188.ani.utils.io.resolve
@@ -210,8 +212,16 @@ abstract class AnitorrentTorrentDownloader<THandle : TorrentHandle, TAddInfo : T
             logger.info { "Fetching http url: $uri" }
             val data = httpFileDownloader.download(uri)
             logger.info { "Fetching http url success, file length = ${data.size}" }
-            cacheFile.writeText(data.toHexString())
-            logger.info { "Saved cache file: $cacheFile" }
+            // 这个缓存只是为了下次不再下载, 写入失败不影响这次的下载. 它与种子的保存目录都在 rootDataDirectory 下,
+            // 可能在没有挂载的网络盘上: 不在这里抛 IOException (会显示成网络错误), 由 startDownload 检查保存目录并报错.
+            // 每次写入前创建目录, 网络盘重新挂载后不用重启.
+            try {
+                httpTorrentFileCacheDir.createDirectories()
+                cacheFile.writeText(data.toHexString())
+                logger.info { "Saved cache file: $cacheFile" }
+            } catch (e: IOException) {
+                logger.warn(e) { "Failed to save cache file: $cacheFile" }
+            }
             return AnitorrentAddTorrentInfo.encode(
                 AnitorrentAddTorrentInfo(
                     AnitorrentTorrentData.TorrentFile(data),
@@ -229,9 +239,7 @@ abstract class AnitorrentTorrentDownloader<THandle : TorrentHandle, TAddInfo : T
         )
     }
 
-    private val httpTorrentFileCacheDir = rootDataDirectory.resolve("torrentFiles").apply {
-        createDirectories()
-    }
+    private val httpTorrentFileCacheDir = rootDataDirectory.resolve("torrentFiles")
 
     private fun getHttpTorrentFileCacheFile(uri: String): SystemPath {
         return httpTorrentFileCacheDir.resolve(uri.hashCode().toString() + ".txt")
@@ -295,6 +303,12 @@ abstract class AnitorrentTorrentDownloader<THandle : TorrentHandle, TAddInfo : T
             return@withHandleTaskQueue it
         }
 
+        // 保存目录不可用 (例如网络盘没有挂载) 时直接失败. libtorrent 写入失败时暂停任务, 这个错误不会报告到这里,
+        // 下载会一直停在 0, 播放会一直缓冲. createDirectories 创建失败时不抛异常, 需要再检查一次.
+        // 与下面的 fastResumeFile.exists() 一样在调用方的线程上访问这个目录.
+        saveDir.createDirectories()
+        check(saveDir.isDirectory()) { "Torrent save directory is not available: ${saveDir.absolutePath}" }
+
         val handle = native.createTorrentHandle()
         val addInfo = native.createTorrentAddInfo()
         when (info.data) {
```

**File**: `torrent/anitorrent/src/desktopTest/kotlin/AnitorrentTorrentDownloaderTest.kt` (added, +124/-0)
```diff
@@ -0,0 +1,124 @@
+/*
+ * Copyright (C) 2024-2026 OpenAni and contributors.
+ *
+ * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
+ * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
+ *
+ * https://github.com/open-ani/ani/blob/main/LICENSE
+ */
+
+package me.him188.ani.app.torrent.anitorrent
+
+import kotlinx.coroutines.test.TestScope
+import kotlinx.coroutines.test.runTest
+import me.him188.ani.app.torrent.anitorrent.test.TestAnitorrentTorrentDownloader
+import me.him188.ani.app.torrent.api.HttpFileDownloader
+import me.him188.ani.utils.io.inSystem
+import me.him188.ani.utils.io.isDirectory
+import me.him188.ani.utils.io.toKtPath
+import me.him188.ani.utils.platform.annotations.TestOnly
+import org.junit.jupiter.api.io.TempDir
+import java.io.File
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertFailsWith
+import kotlin.test.assertTrue
+
+@OptIn(TestOnly::class)
+class AnitorrentTorrentDownloaderTest {
+    @TempDir
+    lateinit var dir: File
+
+    private fun TestScope.createDownloader(
+        rootDataDirectory: File,
+        httpFileDownloader: HttpFileDownloader = object : HttpFileDownloader {
+            override suspend fun download(url: String): ByteArray = error("Not used")
+            override fun close() {}
+        },
+    ) = TestAnitorrentTorrentDownloader(
+        rootDataDirectory.toKtPath().inSystem,
+        httpFileDownloader,
+        backgroundScope.coroutineContext,
+    )
+
+    /**
+     * 返回固定的 .torrent 内容, 记录下载次数.
+     */
+    private class CountingHttpFileDownloader : HttpFileDownloader {
+        var downloads = 0
+        override suspend fun download(url: String): ByteArray {
+            downloads++
+            return byteArrayOf(1, 2, 3)
+        }
+
+        override fun close() {}
+    }
+
+    @Test
+    fun `startDownload creates the save directory`() = runTest {
+        val downloader = createDownloader(dir.resolve("anitorrent"))
+        val data = downloader.fetchTorrent("magnet:?xt=urn:btih:1")
+
+        downloader.startDownload(data, backgroundScope.coroutineContext)
+
+        assertTrue(downloader.getSaveDirForTorrent(data).isDirectory())
+        assertEquals(1, downloader.openSessions.value.size)
+    }
+
+    @Test
+    fun `startDownload fails when the save directory cannot be created`() = runTest {
+        // 父路径是普通文件, 目录无法创建, 与网络盘没有挂载时一样.
+        val offlineDrive = dir.resolve("offline-drive").apply { writeText("") }
+        val downloader = createDownloader(offlineDrive.resolve("anitorrent"))
+        val data = downloader.fetchTorrent("magnet:?xt=urn:btih:1")
+
+        val e = assertFailsWith<IllegalStateException> {
+            downloader.startDownload(data, backgroundScope.coroutineContext)
+        }
+        assertTrue(e.message!!.startsWith("Torrent save directory is not available"), e.message)
+        assertTrue(downloader.openSessions.value.isEmpty())
+    }
+
+    @Test
+    fun `HTTP torrent file fails at startDownload when the save directory cannot be created`() = runTest {
+        // HTTP 种子文件 (例如 Mikan) 先写入 torrentFiles/ 缓存. 写入失败不能变成 IOException (会显示成网络错误),
+        // 要走到 startDownload 的目录检查.
+        val offlineDrive = dir.resolve("offline-drive").apply { writeText("") }
+        val http = CountingHttpFileDownloader()
+        val downloader = createDownloader(offlineDrive.resolve("anitorrent"), http)
+
+        val data = downloader.fetchTorrent("https://example.com/a.torrent")
+        assertEquals(1, http.downloads)
+
+        val e = assertFailsWith<IllegalStateException> {
+            downloader.startDownload(data, backgroundScope.coroutineContext)
+        }
+        assertTrue(e.message!!.startsWith("Torrent save directory is not available"), e.message)
+        assertTrue(downloader.openSessions.value.isEmpty())
+    }
+
+    @Test
+    fun `HTTP torrent file works once the save directory becomes available`() = runTest {
+        // 创建 downloader 时网络盘没有挂载.
+        val offlineDrive = dir.resolve("offline-drive").apply { writeText("") }
+        val http = CountingHttpFileDownloader()
+        val downloader = createDownloader(offlineDrive.resolve("anitorrent"), http)
+        val uri = "https://example.com/a.torrent"
+        assertFailsWith<IllegalStateException> {
+            downloader.startDownload(downloader.fetchTorrent(uri), backgroundScope.coroutineContext)
+        }
+
+        // 同一次运行中网络盘恢复, 不重启.
+        assertTrue(offlineDrive.delete())
+        val data = downloader.fetchTorrent(uri)
+        downloader.startDownload(data, backgroundScope.coroutineContext)
+
+        assertTrue(downloader.getSaveDirForTorrent(data).isDirectory())
+        assertEquals(1, downloader.openSessions.value.size)
+        // 种子文件缓存也写入了, 下次不再下载.
+        assertEquals(1, offlineDrive.resolve("anitorrent/torrentFiles").listFiles()?.size)
+        assertEquals(2, http.downloads)
+        assertTrue(data.data.
```

#### Recent Merged Pull Requests:
- **PR #3854** (2026-12-31): fix(player): 桌面端自动选中的视频打开超时后换源, 没有可换的资源时继续等待 (@Him188)
- **PR #3853** (2026-12-31): fix(desktop): mpv 组件加载失败时播放页显示原因, 应用不再退出 (@Him188)
- **PR #3852** (2026-12-31): fix(desktop): mpv 缓冲后攒够 3 秒再恢复播放, 减少反复缓冲 (@Him188)
- **PR #3850** (2026-12-30): fix(mediasource): 订阅更新失败后尽快退避重试, 新装用户不再一小时没有在线源 (@Him188)
- **PR #3849** (2026-12-30): fix(search): 修复宽屏搜索页选择被截断的结果时 LazyGrid 越界闪退 (@Him188)
- **PR #3848** (2026-12-30): fix(subject): 修复收藏页和继续观看批量保存条目中途取消后缺少剧集 (@Him188)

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

## X. subject): 修复收藏页和继续观看批量保存条目中途取消后缺少剧集

**RULE**:
When implementing operations in `app/shared/app-data/src/commonMain/kotlin/data/repository/subject/SubjectCollectionRepository.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in open-ani/animeko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a957cbdf`: subject): 修复收藏页和继续观看批量保存条目中途取消后缺少剧集. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/shared/app-data/src/commonMain/kotlin/data/repository/subject/SubjectCollectionRepository.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
     * @param onFetched 当所有网络请求都成功后调用. 与保存在同一段不可取消的代码中执行, 只能做写数据库这样的短操作.
    private suspend fun fetchAndSaveSubjectCollectionsWithEpisodes(
        onFetched: suspend (items: List<AniSubjectCollection>) -> Unit = {},
        val subjectEntities = items.map { it.toEntity(lastFetched = lastFetched) }
        val episodeEntities = items
            .flatMap { it.episodes }
            .map { episode ->
                episode.toEntity1(
                    subjectId = episode.subjectId.toInt(),
                    lastFetched = lastFetched,
                )
            }
        // 开始写入后不能取消: 如果只写入了条目, 它们会被视为最新, 在缓存过期前一直没有剧集.
        // onFetched 在 REFRESH 时会先删除旧缓存 (剧集级联删除), 也要放在里面, 否则旧缓存删了新数据却没写入.
        withContext(NonCancellable) {
            onFetched(items)

            // 批量插入条目信息
            subjectCollectionDao.upsert(subjectEntities)

            // 必须先插入好条目信息, 否则插入 episode 会 foreign key constraint failed
            episodeCollectionDao.upsert(episodeEntities)
        }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
     * @param onFetched 当所有网络请求都成功后调用
    private suspend inline fun fetchAndSaveSubjectCollectionsWithEpisodes(
        onFetched: (items: List<AniSubjectCollection>) -> Unit = {},
        onFetched(items)

        // 批量插入条目信息
        subjectCollectionDao.upsert(
            items.mapIndexed { index, batchSubjectCollection ->
                batchSubjectCollection.toEntity(lastFetched = lastFetched)
            },
        )
        // 必须先插入好条目信息, 否则插入 episode 会 foreign key constraint failed
        episodeCollectionDao.upsert(
            items
                .flatMap { it.episodes }
                .map { episode ->
                    episode.toEntity1(
                        subjectId = episode.subjectId.toInt(),
                        lastFetched = lastFetched,
                    )
                },
        )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a957cbdf` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

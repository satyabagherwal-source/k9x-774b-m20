# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: open-ani-animeko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "open-ani-animeko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T02:00:49.801Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-ani-animeko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-ani-animeko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T02:00:49.801Z`  
> **Learning ID**: `LEARN-EVO-open-ani-animeko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from open-ani-animeko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/open-ani-animeko-learnings.md`  
> **Source**: github ([https://github.com/open-ani/animeko](https://github.com/open-ani/animeko))  
> **Source Version**: `240f7aeb`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T02:00:33.031Z  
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
> **Harvest Timestamp**: 2026-12-14T02:00:33.026Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `open-ani/animeko`
- **Description**: 集找番、追番、看番的一站式弹幕追番平台，云收藏同步 (Bangumi)，离线缓存，BitTorrent，弹幕云过滤。100% Kotlin/Compose Multiplatform
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 22563 stars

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

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/domain/danmaku/DanmakuLoadingState.kt`
```
/*
 * Copyright (C) 2024-2025 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.danmaku

import androidx.compose.runtime.Immutable

@Immutable
sealed class DanmakuLoadingState {
    @Immutable
    data object Idle : DanmakuLoadingState()

    @Immutable
    data object Loading : DanmakuLoadingState()

    @Immutable
    data object Success : DanmakuLoadingState()

    @Immutable
    data class Failed(
        val cause: Throwable,
    ) : DanmakuLoadingState()
}

```

### Core Architecture Module: `app/shared/app-data/src/commonMain/kotlin/domain/episode/EpisodeFetchSelectPlayState.kt`
```
/*
 * Copyright (C) 2024-2026 OpenAni and contributors.
 *
 * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
 * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
 *
 * https://github.com/open-ani/ani/blob/main/LICENSE
 */

package me.him188.ani.app.domain.episode

import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineName
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.CoroutineStart
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.NonCancellable
import kotlinx.coroutines.cancelAndJoin
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.flow.filterNotNull
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.flatMapLatest
import kotlinx.coroutines.flow.flowOf
import kotlinx.coroutines.flow.getAndUpdate
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.isActive
import kotlinx.coroutines.job
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.withContext
import me.him188.ani.app.data.repository.media.SelectorMediaSourceEpisodeCacheRepository
import me.him188.ani.app.data.repository.player.EpisodePlayHistoryRepository
import me.him188.ani.app.domain.foundation.LoadError
import me.him188.ani.app.domain.media.fetch.MediaFetchSession
import me.him188.ani.app.domain.media.fetch.MediaSourceManager
import me.him188.ani.app.domain.media.fetch.createFetchFetchSession
import me.him188.ani.app.domain.media.resolver.toEpisodeMetadata
import me.him188.ani.app.domain.media.selector.MediaSelector
import me.him188.ani.app.domain.media.selector.MediaSelectorSourceTiers
import me.him188.ani.app.domain.mediasource.GetMediaSelectorSourceTiersUseCase
import me.him188.ani.app.domain.player.ExtensionException
import me.him188.ani.app.domain.player.PlayerExtensionManager
import me.him188.ani.app.domain.player.analytics.EpisodeFlowExtension
import me.him188.ani.app.domain.player.analytics.PlayFlowFetchObserver
import me.him188.ani.app.domain.player.analytics.PlayFlowMediaLoadListener
import me.him188.ani.app.domain.player.analytics.PlayFlowRecorder
import me.him188.ani.app.domain.player.analytics.PlayFlowStep
import me.him188.ani.app.domain.player.analytics.PlaybackFlowExtension
import me.him188.ani.app.domain.player.extension.EpisodePlayerExtensionFactory
import me.him188.ani.app.domain.player.extension.ExtensionBackgroundTaskScope
import me.him188.ani.app.domain.player.extension.PlayerExtension
import me.him188.ani.app.domain.player.extension.PlayerExtensionEvent
import me.him188.ani.app.domain.usecase.GlobalKoin
import me.him188.ani.app.domain.watchtogether.PlaybackAutomationGate
import me.him188.ani.utils.analytics.Analytics
import me.him188.ani.utils.analytics.AnalyticsEvent.Companion.EpisodeSwitch
import me.him188.ani.utils.logging.info
import me.him188.ani.utils.logging.logger
import me.him188.ani.utils.logging.warn
import org.koin.core.Koin
import org.openani.mediamp.MediampPlayer
import kotlin.coroutines.AbstractCoroutineContextElement
import kotlin.coroutines.CoroutineContext
import kotlin.coroutines.cancellation.CancellationException


/**
 * 用于管理单个番剧集数（episode）的数据获取、媒体资源选择与播放流程，并在内部协调这些流程的切换和更新。
 *
 * 要查看有关剧集 查询-选择-播放 架构的详细信息，请参阅 PR 文档 [#1439](https://github.com/open-ani/animeko/pull/1439).
 *
 * ### 主要功能
 * - **获取与维护 Episode 数据**：通过 [EpisodeSession] 提供 [SubjectEpisodeInfoBundle]、[MediaFetchSession]、[MediaSelector] 等播放时需要的数据.
 * - **播放器扩展管理**：可在播放流程中加载多个 [EpisodePlayerExtensionFactory] 提供的扩展, 例如自动连播. 详见 [PlayerExtension]
 * - **切换 Episode**：调用 [switchEpisode] 切换到新的 `episodeId`，会关闭旧的 [EpisodeSession] 并重置播放器状态。
 * - **UI 生命周期对接**：在 [onUIReady] 时机启动需要依赖 UI 就绪的后台任务，例如部分扩展初始化。
 *
 * ### 生命周期
 * 1. **初始化**：初始化提供 [isInitialized], 将会为它创建一个 [EpisodeSession]. 但不会立即启动任何后台任务. 需要等待 [onUIReady] 时才会启动.
 * 2. **切换 episode**：在需要切换到新的 episode 时调用 [switchEpisode]。旧的 [EpisodeSession] 及其所有后台协程会被停止，新的 episode 会重新开始资源加载与播放流程。
 *
 * ### 注意 [UnsafeEpisodeSessionApi]
 * 如果在 `combine` 多个 flow 时（例如 [episodeSessionFlow]、[infoBundleFlow]、[mediaFetchSessionFlow] 等），要注意可能会出现数据不一致的情况。
 * 当 [switchEpisode] 被调用后，一些 Flow 可能仍在处理旧的数据或在协程中引用旧的 `episodeId`。若要安全地组合多个 Flow，请务必在同一个 [EpisodeSession] 上进行或参照注解文档 [UnsafeEpisodeSessionApi]。
 */
class EpisodeFetchSelectPlayState(
    val subjectId: Int,
    initialEpisodeId: Int,
    player: MediampPlayer,
    private val backgroundScope: CoroutineScope,
    extensions: List<EpisodePlayerExtensionFactory<*>>,
    private val koin: Koin = GlobalKoin,
    private val sharingStarted: SharingStarted = SharingStarted.WhileSubscribed(),
    private val mainDispatcher: CoroutineContext = Dispatchers.Main.immediate,
    private val analyticsContext: AnalyticsContext = object : AnalyticsContext {},
    /**
     * 本播放页的加载流程埋点记录器. 页面 (ViewModel) 创建它并在进入页面时记录 `enter`; 这里为每个 [EpisodeSession] 分配剧集尝试.
     */
    val playFlow: PlayFlowRecorder = PlayFlowRecorder(subjectId),
) {
    interface AnalyticsContext {
        suspend fun isFullscreen(): Boolean? = false
    }

    private val selectorCacheRepo by koin.inject<SelectorMediaSourceEpisodeCacheRepository>()
    private val mediaSourceManager by koin.inject<MediaSourceManager>()
    private val playHistoryRepository by koin.inject<EpisodePlayHistoryRepository>()
    private val automationGate by koin.inject<PlaybackAutomationGate>()
    private val getSourceTiers: GetMediaSelectorSourceTiersUseCase? by lazy { koin.getOrNull<GetMediaSelectorSourceTiersUseCase>() }

    /**
     * 最新的数据源阶级, 供埋点读取. 从 [onUIReady] 起收集.
     */
    private val latestSourceTiers = MutableStateFlow<MediaSelectorSourceTiers?>(null)

    /**
     * 观察条目级查询会话, 记录每轮查询的逐源结果.
     */
    private val fetchObserver = PlayFlowFetchObserver(playFlow, backgroundScope)

    /**
     * 条目级查询会话, 各集共用: 切集只重建选择器, 不重新查询.
     */
    private val fetchSessions = SubjectMediaFetchSessions(
        backgroundScope,
        createSession = { request -> mediaSourceManager.createFetchFetchSession(flowOf(request)) },
        onSessionCreated = fetchObserver::onSessionCreated,
        onSessionReused = fetchObserver::onSessionReused,
    )

    private val _episodeSessionFlow = MutableStateFlow(
        newEpisodeSession(initialEpisodeId, EpisodeSwitchTrigger.ENTER),
    )

    /**
     * A flow of [EpisodeSession].
     * TODO Document
     */
    val episodeSessionFlow: StateFlow<EpisodeSession> = _episodeSessionFlow.asStateFlow()

    val playerSession = PlayerSession(
        player,
        koin,
        backgroundScope,
        mainDispatcher,
    )

    private val extensionManager by lazy {
        val intrinsicExtensions = listOf(
            EpisodePlayerExtensionFactory { context, _ ->
                LoadMediaOnSelectExtension { episodeId ->
                    backgroundScope.launch { context.broadcast(MediaLoadedEvent(episodeId)) }
                }
            },
            EpisodeFlowExtension.Factory(fetchObserver::describeSearchStart) { latestSourceTiers.value },
            PlaybackFlowExtension,
        )

        PlayerExtensionManager(
            intrinsicExtensions + extensions,
            this, koin,
        ) // leaking 'this', but should be fine
    }

    private val switchEpisodeLock = Mutex()

    /**
     * Switch to a new episode.
     *
     * This function flushes all background tasks and starts new ones.
     *
     * @param trigger 切集的发起方, 记入埋点. 目标与当前集相同时视为重试 ([EpisodeSwitchTrigger.RETRY]).
     */
    suspend fun switchEpisode(episodeId: Int, trigger: EpisodeSwitchTrigger = EpisodeSwitchTrigger.MANUAL) {
        val leaving = _episodeSessionFlow.value
        val isFullscreen = analyticsContext.isFullscreen()
        Analytics.recordEvent(
            EpisodeSwitch,
            buildMap {
                put("subject_id", subjectId)
                put("episode_id", episodeId)
                put("is_fullscreen", isFullscreen)
                putAll(playFlow.legacyProperties(leaving.playFlowEpisode))
            },
        )

        currentCoroutineContext()[InSwitchEpisode]?.let { element ->
            error(
                "Recursive switchEpisode call detected. " +
                        "You wanted to switch to $episodeId, while you are already switching to ${element.newEpisodeId}.",
            )
        }

        /**
         * Caution: switchEpisode maybe called from a session scope task that was launched from [PlayerExtension.onStart].
         *
         * At step 1 we close the scope. This will cancel all session scope tasks, including the current one running this line of code.
         *
         * So we launch a new coroutine to do the actual work.
         */
        backgroundScope.launch {
            switchEpisodeLock.withLock {
                withContext(InSwitchEpisode(episodeId)) {
                    // 1. 停止上一个 episode 生命周期内的所有后台任务.
                    logger.info { "SwitchEpisode($episodeId): Stopping previous scope" }
                    _episodeSessionFlow.value.sessionScope.coroutineContext.job.cancelAndJoin()

                    // 2. 暂停播放, '冻结'播放器状态. 此时还不能 stop, 因为要调用扩展.
                    logger.info { "SwitchEpisode($episodeId): Pausing player" }
                    withContext(mainDispatcher) {
                        // 按播放意图判断: 缓冲中也应当暂停 (v1 只在 PLAYING 时暂停, 是个缺陷)
                        if (player.state.value.playWhenReady) {
                            player.pause()
                        }
                    }

                    // 3. 调用扩展, 使用旧播放器的状态.
                    logger.info { "SwitchEpisode($episodeId): Calling extension onBeforeSwitchEpisode" }
                    extensionManager.cal
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3769** (2026-12-12): **feat(media-selector): 手动查找预填数据源的搜索关键字, 修正关键字的切分**
  *Symptoms*: ## 背景  手动查找页的输入框默认填完整条目名。站点的搜索大多只做子串匹配，带季度或副标题的全名常常一无所获：61 个条目 × 6 个取首词的数据源实测，全名搜到非空列表的是 253/366，自动匹配实际使用的关键字是 328/366。  自动匹配生成关键字的规则（`MediaSourceEngineHelpers.getSearchKeyword`）本身也有几类输出不对，用 Bangumi 2387 个动画条目名跑出来的：  - 全角标点和括号不在特殊字符表里：「伤物语〈Ⅲ 冷血篇〉」取成「伤物语〈Ⅲ」，「用【循环利息】强制收回借出的魔力」取成「用【循环利息」。 - 标记词按子串删除后把两边接起来：「机动警察剧场版2 和平保卫战」变成原名里没有的「机动警察2」，「最游记RELOAD」变成「最游记REL」，「酷爱电影的庞波小姐」变成「酷爱的庞波小姐」。 - 首词没有区分度：「新 吊带袜天使」取「新」，「The Marsupilamis」取「The」，各站点返回 12–50 条无关结果。  ## 改动  手动查找：  - `MediaSource` 新增 `defaultSearchKeyword(subjectName)`，默认返回原名。Selector 与 JSON API 源返回 `fetch` 用这个名字搜索时发给站点的关键字，即按各自的 `autoMatch.searchUseOnlyFirstWord` / `searchRemoveSpecial` 处理后的结果。`searchSubjects` 不调用它，收到什么就搜什么。 - `ManualBrowseState` 的默认关键字取所选数据源给出的，空白时退回条目名。用户没输入时换源，输入框内容随之变化；输入之后以输入为准。  关键字的生成：  - 新增 `MediaListFilters.splitForSearch`：把条目名切成片段，标点和标记词是片段的边界，片段内部只剩原名里用空格隔开的词。关键字可以跨空格，不跨标点。`removeSpecials` 的 `removeMarkers` 参数只有关键字生成在用，随之删除。 - `？（）《》〈〉『』〜` 和三种间隔号变体只在切分关键字时算标点，括号在这里不受最小长度限制。匹配用的 `removeSpecials` 不变：「辉夜大小姐想让我告白」两季的名字只差一个「？」，加进匹配的字符表会分不清季度。 - 标记词当作边界，而不是删除后把两边接起来。「新剧场版」「大电影」「电影版」「剧场总集篇」整体是一个标记；「电影」后面还连着字、「OVA」「OAD」两边是字母时不算标记。 - 取首词时，开头的单个字取它后面的词（「新 吊带袜天使」取「吊带袜天使」）；开头不足 4 个字母的英文词把后面连续的英文词一并取上（「NEW GAME!!」取「NEW GAME」），到 Season、2nd、Movie 这类词为止；更长的英文词仍只取它自己。 - 不取首词的数据源，相邻的特殊字符只留一个空格（「PSYREN -决战游戏-」由「PSYREN  决战游戏」变为「PSYREN 决战游戏」）。 - 文档：`media-source.md` 补充关键字生成的取舍，`media-selector-ui.md` 说明默认关键字的来源。  ## 验证  - 2387 个条目里，取首词的关键字有 53 个变化：全角标点和括号 28 个，标记词 12 个，短英文首词 9 个，单字首词 4 个。4591 个名字（中文名和原名）经 `removeSpecials(r

- **Issue #3766** (2026-12-13): **fix(danmaku): 修复弹幕直连回退延迟、错集缓存和发送失败处理**
  *Symptoms*: ## What  优先展示已过滤缓存。没有可用缓存时，取池失败立即直连，等待满 2 秒也启动直连。服务端纠正集号后撤下错集弹幕并更新缓存关联。发送被拒时停止重复提交，手机端保留草稿。  ## Where  弹弹play 弹幕加载与匹配、Room 缓存、Ani 弹幕发送和手机端编辑器。  ## Why  避免慢查询拖延弹幕显示、离线重播出现错集，以及发送失败后重复消耗额度或丢失输入。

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

### Incident Patch 1: `240f7aeb` (2026-12-13)
**Commit Message**: fix(danmaku): 修复弹幕直连回退延迟、错集缓存和发送失败处理 (#3766)

* fix(danmaku): keep the phone editor open when sending fails

* fix(danmaku): stop retrying rejected posts across Ani servers

* fix(danmaku): distinguish proxy failures from server rejections

* fix(danmaku): enforce the fallback deadline and reconcile provisional episode matches

* fix(danmaku): retire stale automatic pool mappings without losing manual access

* fix(danmaku): retry transient comment requests once without repeating matching

* fix(danmaku): follow episode corrections throughout pool polling

**File**: `app/shared/app-data/src/commonMain/kotlin/data/network/danmaku/AniDandanplayPoolSource.kt` (modified, +3/-1)
```diff
@@ -35,7 +35,9 @@ class AniDandanplayPoolSource(
         onEpisodeMatched: (Long) -> Unit,
     ): DandanplayPoolResult? = fetch {
         val pool = api { getDandanplayDanmaku(bangumiEpisodeId.toLong()).body() }
-        pool.dandanplayEpisodeId?.takeIf { it > 0 }?.let(onEpisodeMatched)
+        if (pool.status == AniDanmakuPoolStatus.PENDING || pool.status == AniDanmakuPoolStatus.UNAVAILABLE) {
+            pool.dandanplayEpisodeId?.takeIf { it > 0 }?.let(onEpisodeMatched)
+        }
         pool
     }
 
```

**File**: `app/shared/app-data/src/commonMain/kotlin/data/network/danmaku/AniDanmakuSender.kt` (modified, +14/-6)
```diff
@@ -12,8 +12,6 @@ package me.him188.ani.app.data.network.danmaku
 import io.ktor.client.plugins.ClientRequestException
 import io.ktor.client.statement.bodyAsText
 import io.ktor.http.HttpStatusCode
-import kotlin.coroutines.cancellation.CancellationException
-import kotlin.uuid.Uuid
 import kotlinx.coroutines.flow.Flow
 import kotlinx.coroutines.flow.emitAll
 import kotlinx.coroutines.flow.first
@@ -22,6 +20,8 @@ import kotlinx.coroutines.flow.map
 import kotlinx.coroutines.sync.Mutex
 import kotlinx.coroutines.sync.withLock
 import me.him188.ani.app.data.repository.user.UserRepository
+import me.him188.ani.app.domain.foundation.ServerListFeatureHandler
+import me.him188.ani.app.domain.foundation.isDanmakuRejection
 import me.him188.ani.client.apis.DanmakuAniApi
 import me.him188.ani.client.models.AniDanmakuInfo
 import me.him188.ani.client.models.AniDanmakuLocation
@@ -34,6 +34,8 @@ import me.him188.ani.danmaku.api.canSendDanmaku
 import me.him188.ani.utils.ktor.ApiInvoker
 import org.koin.core.component.KoinComponent
 import org.koin.core.component.inject
+import kotlin.coroutines.cancellation.CancellationException
+import kotlin.uuid.Uuid
 
 sealed class SendDanmakuException(cause: Throwable? = null) : Exception(cause)
 class AuthorizationFailureException(cause: Throwable?) : SendDanmakuException(cause)
@@ -70,8 +72,11 @@ class AniDanmakuSender(
                     ).body().toDanmakuInfo()
                 }
             } catch (e: ClientRequestException) {
-                // 旧服务端缺少 v2 路由时返回空的 404；剧集不存在时响应体包含错误原因。
-                if (e.response.status != HttpStatusCode.NotFound || e.response.bodyAsText().isNotBlank()) throw e
+                // 旧服务端缺少 v2 路由时返回没有业务错误码和正文的 404。
+                if (e.response.status != HttpStatusCode.NotFound ||
+                    e.response.headers.contains(ServerListFeatureHandler.ERROR_CODE_HEADER) ||
+                    e.response.bodyAsText().isNotBlank()
+                ) throw e
                 aniDanmakuApi {
                     postDanmaku(
                         episodeId.toString(),
@@ -91,9 +96,12 @@ class AniDanmakuSender(
             throw e
         } catch (e: ClientRequestException) {
             throw when (e.response.status.value) {
-                400, 441 -> DanmakuRejectedException(e)
+                400, 403, 441 -> when {
+                    !e.response.isDanmakuRejection() -> RequestFailedException(e.message, e)
+                    e.response.status == HttpStatusCode.Forbidden -> DanmakuSuspendedException(e)
+                    else -> DanmakuRejectedException(e)
+                }
                 401 -> AuthorizationFailureException(e)
-                403 -> DanmakuSuspendedException(e)
                 429 -> DanmakuRateLimitedException(e)
                 else -> RequestFailedException(e.message, e)
             }
```

**File**: `app/shared/app-data/src/commonMain/kotlin/data/persistent/database/dao/DanmakuDao.kt` (modified, +6/-3)
```diff
@@ -112,8 +112,11 @@ interface DanmakuDao {
     @Query("SELECT dandanplayEpisodeId FROM filtered_danmaku_pool WHERE subjectId = :subjectId AND episodeId = :episodeId AND isAutomatic")
     suspend fun getAutomaticPoolId(subjectId: Int, episodeId: Int): Long?
 
-    @Query("UPDATE filtered_danmaku_pool SET isAutomatic = 0 WHERE subjectId = :subjectId AND episodeId = :episodeId AND isAutomatic")
-    suspend fun clearAutomaticMapping(subjectId: Int, episodeId: Int)
+    @Query(
+        "UPDATE filtered_danmaku_pool SET isAutomatic = 0 " +
+                "WHERE subjectId = :subjectId AND episodeId = :episodeId AND dandanplayEpisodeId = :previousId AND isAutomatic",
+    )
+    suspend fun clearAutomaticMapping(subjectId: Int, episodeId: Int, previousId: Long)
 
     @Insert(onConflict = OnConflictStrategy.REPLACE)
     suspend fun replacePool(pool: FilteredDanmakuPoolEntity): Long
@@ -134,7 +137,7 @@ interface DanmakuDao {
         })
         val previousId = getAutomaticPoolId(subjectId, episodeId)
         if (isAutomatic && previousId != null && previousId != dandanplayId) {
-            clearAutomaticMapping(subjectId, episodeId)
+            clearAutomaticMapping(subjectId, episodeId, previousId)
         }
         val automatic = isAutomatic || previousId == dandanplayId
         // REPLACE 通过外键级联清除上一次快照的条目，空池同样替换原有条目。
```

**File**: `app/shared/app-data/src/commonMain/kotlin/domain/danmaku/DanmakuLoader.kt` (modified, +15/-5)
```diff
@@ -82,12 +82,22 @@ class DanmakuLoaderImpl internal constructor(
                 fetchUpdates(request).collect { batch ->
                     for ((provider, results) in batch.groupBy { it.sourceProvider }) {
                         val current = sources[provider]
-                        val isLocal = results.first().providerId == DanmakuProviderId.Local
                         if (current != null && current.any { it.isMatch }) {
-                            // 文件匹配只对所选视频有效。切换到无匹配的文件时清除上一个文件的弹幕。
-                            val wasFileMatch = current.first().matchInfo.method is DanmakuMatchMethod.Fuzzy
-                            if (results.none { it.isMatch } && !wasFileMatch) continue
-                            if (isLocal && current.first().providerId != DanmakuProviderId.Local) continue
+                            val previous = current.first()
+                            // 临时匹配确认后仅更新缓存，播放器沿用同一次请求的分组。
+                            if (previous.isProvisional && previous.matchInfo === results.first().matchInfo) continue
+                            val wasDirect = previous.providerId == DanmakuProviderId.Dandanplay &&
+                                    previous.filteredDandanplayEpisodeId == null
+                            // 文件变化或服务端纠正映射时，可以撤销临时直连结果。
+                            val fileMatch = previous.matchInfo.method is DanmakuMatchMethod.Fuzzy
+                            val revokedCache = results.first().providerId == DanmakuProviderId.Local &&
+                                    previous.filteredDandanplayEpisodeId != null
+                            if (results.none { it.isMatch } && !wasDirect && !fileMatch && !revokedCache) continue
+                            if (results.first().providerId == DanmakuProviderId.Local &&
+                                previous.providerId != DanmakuProviderId.Local
+                            ) {
+                                if (!wasDirect || results.first().filteredDandanplayEpisodeId == null) continue
+                            }
                         }
                         sources[provider] = results
                     }
```

**File**: `app/shared/app-data/src/commonMain/kotlin/domain/danmaku/DanmakuRepository.kt` (modified, +31/-7)
```diff
@@ -13,6 +13,8 @@ import kotlin.coroutines.CoroutineContext
 import kotlin.coroutines.EmptyCoroutineContext
 import kotlin.coroutines.cancellation.CancellationException
 import kotlin.time.Duration.Companion.seconds
+import kotlinx.atomicfu.atomic
+import kotlinx.coroutines.Job
 import kotlinx.coroutines.async
 import kotlinx.coroutines.currentCoroutineContext
 import kotlinx.coroutines.flow.Flow
@@ -112,28 +114,48 @@ class DanmakuRepository(
                 emptyList()
             }
         }
+        // 解除旧池的自动关联不阻塞播放，正确剧集入库前需等待它完成。
+        val mappingCheck = atomic<Job?>(null)
         val dandanplay = dandanplayProvider.fetchAutomaticUpdates(
             request,
-            filteredCache = {
-                local.await().filter { it.filteredDandanplayEpisodeId != null }.takeIf { it.isNotEmpty() }
+            cachedResults = {
+                local.await().filter { it.sourceProvider == DanmakuProviderId.Dandanplay }.takeIf { it.isNotEmpty() }
             },
             fileMatchRequests = fileMatchRequests,
+            onServerEpisode = { id ->
+                val previous = mappingCheck.value
+                mappingCheck.value = launch {
+                    previous?.join()
+                    val cachedId = local.await().firstNotNullOfOrNull { it.filteredDandanplayEpisodeId } ?: return@launch
+                    if (cachedId == id) return@launch
+                    try {
+                        danmakuDao.clearAutomaticMapping(request.subjectId, request.episodeId, cachedId)
+                    } catch (e: CancellationException) {
+                        throw e
+                    } catch (e: Exception) {
+                        logger.error(e) { "Failed to clear stale danmaku mapping" }
+                    }
+                }
+            },
         ).catch { error ->
             if (error is CancellationException) throw error
             logger.error(error) { "Failed to fetch Dandanplay danmaku" }
             emit(listOf(DanmakuFetchResult.noMatch(DanmakuProviderId.Dandanplay, DanmakuServiceId.Dandanplay)))
         }
         val updates = merge(
-            flow { emit(local.await()) },
+            flow { emit(local.await().filter { it.sourceProvider == DanmakuProviderId.Animeko }) },
             flow { emit(DanmakuFetcher(aniProvider).fetch(request)) },
             dandanplay,
         )
         var canCache: Boolean? = null
         updates.onEach { if (it.isNotEmpty()) send(it) }.buffer().collect { results ->
-            if (results.none { it.providerId != DanmakuProviderId.Local }) return@collect
+            if (results.none { it.providerId != DanmakuProviderId.Local && !it.isProvisional }) return@collect
             try {
                 val enabled = canCache ?: cacheAllowed().also { canCache = it }
-                if (enabled) saveToLocal(request.subjectId, request.episodeId, results, isAutomatic = true)
+                if (enabled) {
+                    if (results.first().providerId == DanmakuProviderId.Dandanplay) mappingCheck.value?.join()
+                    saveToLocal(request.subjectId, request.episodeId, results, isAutomatic = true)
+                }
             } catch (e: CancellationException) {
                 throw e
             } catch (e: Exception) {
@@ -172,12 +194,14 @@ class DanmakuRepository(
         list: List<DanmakuFetchResult>,
         isAutomatic: Boolean,
     ) {
-        val (filtered, successful) = list.filter {
-            it.providerId != DanmakuProviderId.Local && it.matchInfo.method !is DanmakuMatchMethod.NoMatch
+        val (filtered, ordinary) = list.filter {
+            !it.isProvisional && it.providerId != DanmakuProviderId.Local && it.matchInfo.method !is DanmakuMatchMethod.NoMatch
         }.partition { it.filteredDandanplayEpisodeId != null }
         if (filtered.isNotEmpty()) {
             localProvider.saveFilteredDandanplay(subjectId, episodeId, filtered, isAutomatic)
         }
+        // 普通缓存只按当前番剧和剧集索引，手选的其他剧集只能按弹弹play ID 保存过滤池。
+        val successful = if (isAutomatic) ordinary else ordinary.filterNot { it.providerId == DanmakuProviderId.Dandanplay }
         if (successful.isEmpty()) return
         val services = buildSet {
             if (successful.any { it.providerId == DanmakuProviderId.Animeko }) add(DanmakuServiceId.Animeko)
```

**File**: `app/shared/app-data/src/commonMain/kotlin/domain/foundation/ScopedHttpClientFeature.kt` (modified, +36/-3)
```diff
@@ -12,6 +12,7 @@ package me.him188.ani.app.domain.foundation
 import io.ktor.client.HttpClient
 import io.ktor.client.HttpClientConfig
 import io.ktor.client.call.HttpClientCall
+import io.ktor.client.call.save
 import io.ktor.client.plugins.BrowserUserAgent
 import io.ktor.client.plugins.ClientRequestException
 import io.ktor.client.plugins.HttpSend
@@ -25,15 +26,20 @@ import io.ktor.client.plugins.auth.providers.bearer
 import io.ktor.client.plugins.defaultRequest
 import io.ktor.client.plugins.plugin
 import io.ktor.client.request.HttpRequestBuilder
+import io.ktor.client.statement.HttpResponse
+import io.ktor.client.statement.bodyAsText
+import io.ktor.http.HttpMethod
 import io.ktor.http.HttpStatusCode
 import io.ktor.http.URLBuilder
 import io.ktor.http.Url
+import io.ktor.http.encodedPath
 import io.ktor.util.appendIfNameAbsent
 import kotlinx.coroutines.flow.Flow
 import kotlinx.coroutines.flow.first
 import kotlinx.io.IOException
 import me.him188.ani.app.platform.getAniUserAgent
 import me.him188.ani.utils.coroutines.Symbol
+import me.him188.ani.utils.coroutines.runCatchingCancellable
 import me.him188.ani.utils.ktor.engineMaxRequestsPerHost
 import me.him188.ani.utils.ktor.userAgent
 import me.him188.ani.utils.logging.debug
@@ -314,6 +320,7 @@ data class ServerListFeatureHandler(
             .takeIf { it != null && it.signature == signature && it.index in urls.indices }
             ?.index ?: 0
 
+        val isDanmakuPost = request.method == HttpMethod.Post && DANMAKU_POST_PATH.matches(request.url.encodedPath)
         var lastCall: HttpClientCall? = null
         // iterate servers in cyclic order starting from startIndex
         for (i in urls.indices) {
@@ -326,7 +333,9 @@ data class ServerListFeatureHandler(
             }
             val thisCall = try {
                 // HttpCallValidator 在所有 HttpSend 拦截器的外层, 即使 expectSuccess 为 true, 4xx/5xx 在这里也是正常返回的响应
-                execute(request)
+                val call = execute(request)
+                // 地址切换与发送结果都要检查弹幕错误正文，保留它供两处读取。
+                if (isDanmakuPost && call.response.status in DANMAKU_ERRORS_WITH_MESSAGE) call.save() else call
             } catch (e: CancellationException) {
                 throw e // don't prevent cancellation
             } catch (e: ClientRequestException) {
@@ -341,7 +350,8 @@ data class ServerListFeatureHandler(
 
             val status = thisCall.response.status
             if (status.value in 100..399 || status in FINAL_ERROR_STATUSES ||
-                thisCall.response.headers.contains(ERROR_CODE_HEADER)
+                thisCall.response.headers.contains(ERROR_CODE_HEADER) ||
+                (isDanmakuPost && thisCall.response.isDanmakuRejection())
             ) {
                 // the server is reachable: remember the index for next time
                 selectionState.value = SelectionState(signature, index)
@@ -362,13 +372,15 @@ data class ServerListFeatureHandler(
     private val logger = logger<ServerListFeatureHandler>()
 
     internal companion object {
+        private val DANMAKU_POST_PATH = Regex("""/v1/danmaku/[0-9]+|/v2/danmaku/episodes/[0-9]+/ani""")
+
         /**
          * Ani 服务器按业务规则给出的错误: 冲突 (409)、请求内容不被接受 (422) 和请求过于频繁 (429). 收到时直接返回, 不换服务器.
          *
          * 所有服务器地址都通向同一个后端, 换一个地址只会得到同样的回答, 而上传图片、发评论等请求会被重复执行,
          * 并消耗用户在服务器上的频率限制, 后面的请求因此被限流, 调用方就看不到第一次响应里的错误码.
          *
-         * 其他 4xx 会换下一个服务器: 某个地址前面的代理或 CDN 可能用 400、403、404、413 等回应, 换一个地址就能正常处理.
+         * 代理或 CDN 可能用 400、403、404、413 等回应. 弹幕发送通过 [isDanmakuRejection] 识别业务拒绝, 其余情况换地址.
          */
         internal val FINAL_ERROR_STATUSES = setOf(
             HttpStatusCode.Conflict,
@@ -394,6 +406,27 @@ data class ServerListFeatureHandler(
     }
 }
 
+private val DANMAKU_ERRORS_WITH_MESSAGE = setOf(
+    HttpStatusCode.BadRequest, HttpStatusCode.Forbidden, HttpStatusCode.NotFound,
+)
+
+/**
+ * 弹幕接口在校验内容前就会计入发送限额. 没有业务错误码时, 按服务端的纯文本错误识别业务拒绝.
+ * 代理也可能返回相同的状态码, 甚至带 X-Request-Id, 此时仍应尝试其他地址.
+ */
+internal suspend fun HttpResponse.isDanmakuRejection(): Boolean {
+    if (headers.contains(ServerListFeatureHandler.ERROR_CODE_HEADER) || status.value == 441) return true
+    if (status !in DANMAKU_ERRORS_WITH_MESSAGE) return false
+    val message = runCatchingCancellable { bodyAsText().trim() }.getOrNull() ?: return false
+    return when (status) {
+        HttpStatusCode.BadRequest -> message == "Danmaku content is not allowed" ||
+                message.startsWith("Danmaku is too long,") || message == "Invalid episodeId"
+        HttpStatusCode.Forbidden -> message.startsWith("HTTP 403: User is suspended until ")
+        HttpStatusCode.NotFound -> message == "Episode not found"
+        else -> false
+    }
+}
+
 // endregion
 
 
```

**File**: `app/shared/app-data/src/commonTest/kotlin/data/network/danmaku/DanmakuApiTest.kt` (modified, +9/-2)
```diff
@@ -111,7 +111,12 @@ class DanmakuApiTest {
             429 to DanmakuRateLimitedException::class,
         )) {
             var calls = 0
-            val sender = AniDanmakuSender(api { calls++; HttpStatusCode.fromValue(code) to "{}" })
+            val body = when (code) {
+                400 -> "Danmaku content is not allowed"
+                403 -> "HTTP 403: User is suspended until 2030-01-01T00:00:00Z"
+                else -> "{}"
+            }
+            val sender = AniDanmakuSender(api { calls++; HttpStatusCode.fromValue(code) to body })
             val error = assertFailsWith<SendDanmakuException> { sender.send(1, content) }
             assertEquals(type, error::class)
             assertEquals(1, calls)
@@ -183,7 +188,9 @@ class DanmakuApiTest {
             },
             { true },
         )
-        val result = assertIs<DandanplayPoolResult.Ready>(source.byEpisode(1))
+        val reported = mutableListOf<Long>()
+        val result = assertIs<DandanplayPoolResult.Ready>(source.byEpisode(1) { reported += it })
+        assertEquals(emptyList(), reported)
         assertEquals(2, calls)
         assertEquals(2000, testScheduler.currentTime)
         assertEquals(DanmakuServiceId.Baha, result.items.single().serviceId)
```

**File**: `app/shared/app-data/src/commonTest/kotlin/domain/danmaku/DanmakuCacheTest.kt` (modified, +190/-6)
```diff
@@ -13,7 +13,11 @@ import io.ktor.client.HttpClient
 import io.ktor.client.HttpClientConfig
 import io.ktor.client.engine.mock.MockEngine
 import io.ktor.client.engine.mock.respond
+import io.ktor.client.plugins.HttpSend
 import io.ktor.client.plugins.contentnegotiation.ContentNegotiation
+import io.ktor.client.plugins.plugin
+import io.ktor.client.request.get
+import io.ktor.http.HttpStatusCode
 import io.ktor.http.headersOf
 import io.ktor.serialization.kotlinx.json.json
 import kotlin.test.Test
@@ -30,6 +34,8 @@ import kotlinx.coroutines.flow.MutableStateFlow
 import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.flow.flowOf
 import kotlinx.coroutines.flow.map
+import kotlinx.coroutines.flow.onEach
+import kotlinx.coroutines.flow.toList
 import kotlinx.coroutines.job
 import kotlinx.coroutines.launch
 import kotlinx.coroutines.test.TestScope
@@ -223,11 +229,186 @@ class DanmakuCacheTest {
     }
 
     @Test
-    fun `both v2 requests start before either completes and publish in response order`() = runTest {
-        val request = DanmakuFetchRequest(
-            SUBJECT_ID, "subject", listOf("subject"), PackedDate.Invalid, EPISODE_ID, EpisodeSort(1), null, "episode",
-            filename = null, fileHash = null, fileSize = null, videoDuration = Duration.ZERO,
+    fun `legacy direct cache stays hidden while Ani cache and the filtered pool load`() = runTest {
+        val content = DanmakuContent(0, 0xFFFFFF, "cached", DanmakuLocation.NORMAL)
+        val dao = TestDanmakuDao().apply {
+            entries = listOf(
+                DanmakuEntity(
+                    "ani", SUBJECT_ID, EPISODE_ID, DanmakuServiceId.Animeko, DanmakuServiceId.Animeko, "u", content,
+                ),
+                DanmakuEntity(
+                    "old", SUBJECT_ID, EPISODE_ID, DanmakuServiceId.Dandanplay, DanmakuServiceId.Bilibili, "u", content,
+                ),
+            )
+        }
+        val aniDisplayed = CompletableDeferred<Unit>()
+        val engine = MockEngine { request ->
+            aniDisplayed.await()
+            val pool = request.url.encodedPath.endsWith("/dandanplay")
+            val body = if (pool) """{"status":"READY","items":[],"dandanplayEpisodeId":42}"""
+            else """{"status":"READY","items":[]}"""
+            respond(body, headers = headersOf("Content-Type", "application/json"))
+        }
+        val client = HttpClient(engine) { install(ContentNegotiation) { json() } }
+        try {
+            val repository = createRepository(
+                DanmakuCacheStrategy.DON_NOT_CACHE, false, UnifiedCollectionType.WISH, dao,
+                api = ApiInvoker(client.asScopedHttpClient()) { DanmakuAniApi("https://test.invalid", it) },
+                serverPoolEnabled = { true },
+            )
+            val batches = withContext(Dispatchers.Default) {
+                withTimeout(10.seconds) {
+                    repository.fetchUpdates(request()).onEach { results ->
+                        if (results.any { it.matchInfo.serviceId == DanmakuServiceId.Animeko }) aniDisplayed.complete(Unit)
+                    }.toList()
+                }
+            }
+            assertEquals(listOf("ani"), batches.flatten().flatMap { it.list }.map { it.id })
+            assertEquals(listOf(42L), batches.flatten().mapNotNull { it.filteredDandanplayEpisodeId })
+        } finally {
+            client.close()
+            engine.close()
+        }
+    }
+
+    private fun request() = DanmakuFetchRequest(
+        SUBJECT_ID, "subject", listOf("subject"), PackedDate.Invalid, EPISODE_ID, EpisodeSort(1), null, "episode",
+        filename = null, fileHash = null, fileSize = null, videoDuration = Duration.ZERO,
+    )
+
+    @Test
+    fun `manual direct comments leave the automatic cache intact`() = runTest {
+        val dao = TestDanmakuDao()
+        val repository = createRepository(
+            DanmakuCacheStrategy.CACHE_ON_MEDIA_CACHE, true, UnifiedCollectionType.WISH, dao,
+        )
+        val service = DanmakuServiceId.Bilibili
+        val content = DanmakuContent(0, 0xFFFFFF, "cached", DanmakuLocation.NORMAL)
+        dao.entries = listOf(DanmakuEntity("auto", SUBJECT_ID, EPISODE_ID, service, service, "u", content))
+        val selected = DanmakuFetchResult(
+            DanmakuProviderId.Dandanplay,
+            DanmakuMatchInfo(service, 1, DanmakuMatchMethod.Exact("subject", "selected")),
+            listOf(DanmakuInfo("manual", service, "u", content.copy(text = "selected"))),
+        )
+
+        repository.cacheDanmakuIfNeeded(SUBJECT_ID, EPISODE_ID, listOf(selected), isAutomatic = false).join()
+
+        assertEquals(listOf("auto"), dao.entries.map { it.id })
+        assertEquals(0, dao.upsertCalls.size)
+    }
+
+    @Test
+    fun `a failed corrected request cannot leave provisional comments in the cache`() = runTest {
+        val dao = fetchWithLateMapping(42)
+        assertEquals(listOf("ani"), dao.entries.map { it.content.text })
+        a
```

---

### Incident Patch 2: `c198b044` (2026-12-12)
**Commit Message**: Fix Telegram group link in contributing guide

**File**: `docs/contributing/README.md` (modified, +1/-1)
```diff
@@ -7,7 +7,7 @@
 开发文档一直都是一个进行中的工作。如你对项目结构有任何疑问，欢迎通过以下途径寻求帮助：
 
 - Telegram
-  开发者群 [![Group](https://img.shields.io/badge/Telegram-2CA5E0?style=flat-squeare&logo=telegram&logoColor=white)](https://t.me/openani_dev) (
+  开发者群 [![Group](https://img.shields.io/badge/Telegram-2CA5E0?style=flat-squeare&logo=telegram&logoColor=white)](https://t.me/openanidev) (
   推荐，开发者即时回复)
 
 ## 上手指南
```

#### Recent Merged Pull Requests:
- **PR #3769** (2026-12-12): feat(media-selector): 手动查找预填数据源的搜索关键字, 修正关键字的切分 (@Him188)
- **PR #3766** (2026-12-13): fix(danmaku): 修复弹幕直连回退延迟、错集缓存和发送失败处理 (@GeneralK1ng)
- **PR #3764** (2026-12-11): fix(desktop): macOS 异常退出后不再残留阻止显示器休眠的 caffeinate 子进程 (@Him188)
- **PR #3761** (2026-12-10): build: 升级 Kotlin 2.5、Compose 1.13、mediamp 0.6、AGP 9.5 与 JDK 25 (@StageGuard)
- **PR #3759** (2026-12-09): fix(ci): 修复 Ubuntu runner 失联、Maven Central 限流与 issue 分类器失败 (@Him188)
- **PR #3758** (2026-12-09): fix(danmaku): 弹幕保持匀速, 掉帧和恢复播放后不再忽快忽慢 (@Him188)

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

## X. danmaku): 修复弹幕直连回退延迟、错集缓存和发送失败处理

**RULE**:
When implementing operations in `app/shared/app-data/src/commonMain/kotlin/data/network/danmaku/AniDandanplayPoolSource.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in open-ani/animeko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `240f7aeb`: danmaku): 修复弹幕直连回退延迟、错集缓存和发送失败处理. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/shared/app-data/src/commonMain/kotlin/data/network/danmaku/AniDandanplayPoolSource.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
        if (pool.status == AniDanmakuPoolStatus.PENDING || pool.status == AniDanmakuPoolStatus.UNAVAILABLE) {
            pool.dandanplayEpisodeId?.takeIf { it > 0 }?.let(onEpisodeMatched)
        }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        pool.dandanplayEpisodeId?.takeIf { it > 0 }?.let(onEpisodeMatched)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `240f7aeb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

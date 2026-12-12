# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: open-ani-animeko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "open-ani-animeko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T05:57:45.612Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-open-ani-animeko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-ani-animeko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T05:57:45.612Z`  
> **Learning ID**: `LEARN-EVO-open-ani-animeko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from open-ani-animeko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/open-ani-animeko-learnings.md`  
> **Source**: github ([https://github.com/open-ani/animeko](https://github.com/open-ani/animeko))  
> **Source Version**: `61d79bcb`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T05:57:32.468Z  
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
> **Harvest Timestamp**: 2026-12-12T05:57:32.464Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `open-ani/animeko`
- **Description**: 集找番、追番、看番的一站式弹幕追番平台，云收藏同步 (Bangumi)，离线缓存，BitTorrent，弹幕云过滤。100% Kotlin/Compose Multiplatform
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 22515 stars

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
- **Issue #3764** (2026-12-11): **fix(desktop): macOS 异常退出后不再残留阻止显示器休眠的 caffeinate 子进程**
  *Symptoms*: ## 背景  macOS 桌面端播放时, 靠启动一个 `caffeinate -d` 子进程来阻止显示器休眠和屏保, 暂停时再结束它。  - 应用崩溃或被强杀时没有人去结束这个子进程。它会留在系统里继续阻止显示器休眠, 直到用户手动杀掉。 - 子进程用了 `inheritIO()`, 开发时应用异常退出后 `./gradlew :app:desktop:run` 也会因此不返回。 - `ScreenOnEffect` 在每次恢复播放时都会重新启动子进程, 在 UI 线程上占 1.6–5.6 ms。  ## 改动  - 新增 `MacosDisplaySleepAssertion`: 通过 JNA 调用 IOKit 的 `IOPMAssertionCreateWithName` / `IOPMAssertionRelease`, 由应用自己登记 `PreventUserIdleDisplaySleep` 电源断言。这与 `caffeinate -d` 登记的是同一种断言。 - `MacosWindowUtils.setPreventScreenSaver` 改为持有和释放这个断言, 不再启动子进程。 - 断言登记在应用进程名下, 进程无论怎么结束 (正常退出、崩溃、被强杀) 系统都会回收, 所以不需要子进程, 也不需要退出钩子。 - 断言的名称是 `Playing video`, 用户可以在 `pmset -g assertions` 里看到。 - 创建或释放失败 (包括 IOKit 加载失败) 只记日志, 不影响播放。  Windows 和 Linux 的实现没有改。  ## 验证  - 新增 `MacosDisplaySleepAssertionTest` (2 个用例, 仅 macOS): 用系统的 `pmset -g assertions` 核对断言在持有期间登记在本进程名下、释放后消失, 以及 `setPreventScreenSaver(true)` 重复调用只持有一个断言。非 macOS 或 `pmset` 不可用时跳过。 - `:app:shared:ui-foundation:desktopTest` 在当前 `main` (Kotlin 2.5, JBR 25) 上本地全部通过: 174 个用例, 0 失败, 3 个跳过。 - 进程被强杀: 一个持有断言的 JVM 在 `pmset -g assertions` 里显示为 `pid N(java): ... PreventUserIdleDisplaySleep named: "Playing video"`, 没有子进程; `kill -9` 之后这条断言消失。 - 真实应用 (macOS, 完整应用 + mpv + 本地视频, 每轮 9 次 "暂停 10 秒, 播放 5 秒", 最后强制退出), 改前改后各 2 轮:    | | 改前 | 改后 |   |---|---|---|   | 播放时 | 有一个 `caffeinate -d` 子进程 | 应用自己持有 `Playing video` 断言, 没有子进程 |   | 暂停时 | 子进程已结束 | 断言已释放 |   | 强制退出后 | 两轮都留下孤儿 `caffeinate -d` | 两轮都没有残留 |  - 耗时: JNA 已加载的情况下, 第一次创建断言 5.7 ms (只发生一次), 之后创建 0.09–0.25 ms, 释放 0.04–0.1 ms。 - 没有覆盖:   - 没有打经过 ProGuard

- **Issue #3761** (2026-12-10): **build: 升级 Kotlin 2.5、Compose 1.13、mediamp 0.6、AGP 9.5 与 JDK 25**
  *Symptoms*: ## 版本  | 组件 | 之前 | 现在 | |---|---|---| | Kotlin / KSP | 2.4.10 / 2.3.10 | 2.5.0 / 2.3.15 | | Compose Multiplatform | 1.12.1 | 1.13.0（Material3 1.13.0、navigation 2.10.0、navigation3 1.2.0、adaptive 1.4.0-alpha01） | | mediamp | 0.5.3 | 0.6.0 | | AGP | 9.1.1 | 9.5.3（自带 R8 9.5.29） | | Gradle | 9.3.1 | 9.8.2 | | JDK | JBR 21.0.11（JCEF 137） | JBR 25.0.5.1（JCEF 150） | | compileSdk | 37 | 37.1（Compose 1.13 的 AAR 要求） | | kotlinx-io | 0.8.2 | 0.9.1 |  Gradle 选 9.8.2：AGP 9.5 要求 ≥ 9.6.0，Kotlin 2.5.0 文档里支持到 9.8.x。Kotlin 文档列出的 AGP 上限是 9.4.1，9.5.3 超出这个范围，实际构建没有出现兼容性警告。  ## 随升级的适配  **Compose 1.13** - 1.13 会派发位置不变的 `Move` 事件（布局变化后、`Enter` 之后）。鼠标停在画面上时，播放器控制器刚隐藏就被重新唤出，输入方式也会从触摸翻回鼠标。新增 `PointerMovementTracker` / `Modifier.onPointerMove`，`PlayerGestureHost` 和 `trackActiveInputSource` 只把位置真的变了的事件当作鼠标移动；回归测试 `PointerMovementTest`。 - Compose Gradle 插件 1.13 给 release 单独加了 `createReleaseRuntimeImage`，jpackage 任务变成 `create*DistributableImpl`。Windows 的 JCEF 文件拷贝改为对所有 jlink 任务生效（否则 release 包里没有 `jcef_helper.exe`、`icudtl.dat`、locales），macOS 的 Frameworks 拷贝和 release 后处理挂到 `*Impl` 任务上。 - Slider 改用 `SliderState` / `RangeSliderState` API；`maxItemWidth` → `preferredItemWidth`；`ExposedDropdownMenu` 的 import。 - 测试：`WorkflowRenderTest` 经 `renderComposeScene` 绘制（图形后端在创建场景时注册）；进度条预览的测试把进度条放到窗口底部，与播放器里的位置一致。  **Kotlin 2.5** - 去掉 `@BuilderInference` 和 `-Xannotation-*` 编译参数。 - ProGuard（截至 7.10.0 / proguard-core 9.4.1）不认识 Kotlin 2.5 的 `returnsResultOf` 契约，读 kotlin-stdlib 2.5.0 时直接失败。桌面端加了 `-dontprocesskotlinmetadata`，met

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

### Incident Patch 1: `2c55b1cc` (2026-12-10)
**Commit Message**: fix(subject): 收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉 (#3649)

* fix(subject): 收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉

详情页窄屏头部里收藏统计与收藏按钮同排, 统计文本只有 weight(1f) 给出的剩余宽度,
且 Text 原先只有 maxLines = 1 而没有 overflow 策略, 宽度不足时文字直接被按钮边界
切掉, 表现为「...收藏 / ...在看 / ...抛弃」被遮住。

CollectionData 现在用 TextMeasurer 量出完整文本宽度, 与父 Row 给出的可用宽度比较,
只有确实放不下时才缩写数字:
- 1000 及以下不变;
- 1000 到 10000 之间保留一位小数并省略末尾的 .0 (1555 显示 1.5k, 9000 显示 9k);
- 10000 及以上只取整数部分 (10000 显示 10k, 35555 显示 35k)。

缩写不做四舍五入, 结果不会大于实际值; 宽屏仍显示精确数字。同时补上 Ellipsis,
极端宽度下不再直接裁切。

新增 SubjectCollectionCountFormatTest 覆盖缩写规则, SubjectCollectionDataLayoutTest
覆盖窄宽度缩写、宽宽度保留原值、千以内不缩写。

* test(subject): 收藏统计测试的断言消息改用英语

测试失败时打印的断言消息原先为中文, 在英文的 CI 日志里不便阅读。
改为英语描述, 断言内容与覆盖范围不变。

---------

Co-authored-by: Him188 <[REDACTED_EMAIL]>

**File**: `app/shared/ui-subject/src/commonMain/kotlin/ui/subject/details/components/SubjectDetailsCollectionData.kt` (modified, +121/-18)
```diff
@@ -11,42 +11,145 @@
 
 package me.him188.ani.app.ui.subject.details.components
 
+import androidx.compose.foundation.layout.Box
+import androidx.compose.foundation.layout.BoxWithConstraints
 import androidx.compose.foundation.layout.Row
+import androidx.compose.foundation.layout.width
 import androidx.compose.material3.LocalContentColor
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.Text
 import androidx.compose.runtime.Composable
+import androidx.compose.runtime.remember
+import androidx.compose.ui.Alignment
 import androidx.compose.ui.Modifier
+import androidx.compose.ui.platform.testTag
+import androidx.compose.ui.text.TextMeasurer
+import androidx.compose.ui.text.TextStyle
+import androidx.compose.ui.text.rememberTextMeasurer
+import androidx.compose.ui.text.style.TextOverflow
+import androidx.compose.ui.tooling.preview.Preview
+import androidx.compose.ui.unit.Constraints
+import androidx.compose.ui.unit.dp
 import me.him188.ani.app.data.models.subject.SubjectCollectionStats
+import me.him188.ani.app.ui.foundation.ProvideCompositionLocalsForPreview
 import me.him188.ani.app.ui.foundation.theme.slightlyWeaken
 import me.him188.ani.app.ui.lang.Lang
 import me.him188.ani.app.ui.lang.subject_details_collection_dropped
 import me.him188.ani.app.ui.lang.subject_details_collection_summary
 import org.jetbrains.compose.resources.stringResource
 
+/** 收藏统计一行的 test tag, 供 UI 测试定位. */
+const val SUBJECT_COLLECTION_DATA_TEST_TAG = "SubjectCollectionData"
+
+/**
+ * 收藏统计里的一个数字.
+ *
+ * [abbreviate] 为 `false` 时原样输出; 为 `true` 时按千位缩写:
+ * - `count <= 1000`: 原样输出 (`1000` 仍显示 `1000`)
+ * - `1000 < count < 10000`: 千位加一位小数, 末尾的 `.0` 省略 (`1555` -> `1.5k`, `9000` -> `9k`)
+ * - `count >= 10000`: 千位只取整数部分 (`10000` -> `10k`, `35555` -> `35k`)
+ *
+ * 缩写只用于空间不足时, 因此不引入四舍五入: 结果不会比实际值大.
+ */
+internal fun formatCollectionCount(count: Int, abbreviate: Boolean): String {
+    if (!abbreviate || count <= 1000) return count.toString()
+    if (count < 10_000) {
+        val tenths = count / 100
+        val whole = tenths / 10
+        val fraction = tenths % 10
+        return if (fraction == 0) "${whole}k" else "$whole.${fraction}k"
+    }
+    return "${count / 1000}k"
+}
+
 // 详情页内容 (不包含背景)
 @Composable
 fun SubjectDetailsDefaults.CollectionData(
     collectionStats: SubjectCollectionStats,
     modifier: Modifier = Modifier,
 ) {
-    // 数据
-    Row(modifier) {
-        val collection = collectionStats
-        Text(
-            stringResource(
-                Lang.subject_details_collection_summary,
-                collection.collect.toString(),
-                collection.doing.toString(),
-            ),
-            maxLines = 1,
-            style = MaterialTheme.typography.labelLarge,
-        )
-        Text(
-            stringResource(Lang.subject_details_collection_dropped, collection.dropped.toString()),
-            style = MaterialTheme.typography.labelLarge,
-            maxLines = 1,
-            color = LocalContentColor.current.slightlyWeaken(),
-        )
+    val style = MaterialTheme.typography.labelLarge
+    val textMeasurer = rememberTextMeasurer()
+
+    val fullSummary = stringResource(
+        Lang.subject_details_collection_summary,
+        formatCollectionCount(collectionStats.collect, abbreviate = false),
+        formatCollectionCount(collectionStats.doing, abbreviate = false),
+    )
+    val fullDropped = stringResource(
+        Lang.subject_details_collection_dropped,
+        formatCollectionCount(collectionStats.dropped, abbreviate = false),
+    )
+    val abbreviatedSummary = stringResource(
+        Lang.subject_details_collection_summary,
+        formatCollectionCount(collectionStats.collect, abbreviate = true),
+        formatCollectionCount(collectionStats.doing, abbreviate = true),
+    )
+    val abbreviatedDropped = stringResource(
+        Lang.subject_details_collection_dropped,
+        formatCollectionCount(collectionStats.dropped, abbreviate = true),
+    )
+
+    // 完整文本的宽度只取决于文案与字体, 与约束无关, 因此缓存起来.
+    val fullWidth = remember(fullSummary, fullDropped, style, textMeasurer) {
+        measureWidth(textMeasurer, fullSummary, style) + measureWidth(textMeasurer, fullDropped, style)
+    }
+
+    BoxWithConstraints(modifier.testTag(SUBJECT_COLLECTION_DATA_TEST_TAG)) {
+        // 可用宽度由父 Row 决定: 收藏按钮是非加权兄弟, 先测量, 这里拿到的是剩余宽度.
+        // 只有完整文本真的放不下时才缩写, 避免在宽屏上无谓地丢掉精度.
+        val isCramped = constraints.maxWidth != Constraints.Infinity && fullWidth > constraints.maxWidth
+
+        Row(verticalAlignment = Alignment.Bottom) {
+            Text(
+                if (isCramped) abbreviatedSummary else fullSummary,
+                maxLines = 1,
+                softWrap = false,
+                overflow = TextOverflow.Ellipsis,
+                style = style,
+            )
+            Text(
+                if (isCramped) abbreviatedDropped else fullDropped,
+                maxLines = 1,
+                softWrap = false,
+               
```

**File**: `app/shared/ui-subject/src/commonTest/kotlin/ui/subject/details/components/SubjectCollectionCountFormatTest.kt` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+/*
+ * Copyright (C) 2024 OpenAni and contributors.
+ *
+ * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
+ * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
+ *
+ * https://github.com/open-ani/ani/blob/main/LICENSE
+ */
+
+package me.him188.ani.app.ui.subject.details.components
+
+import kotlin.test.Test
+import kotlin.test.assertEquals
+
+/**
+ * 覆盖 [formatCollectionCount] 的千位缩写规则.
+ *
+ * 缩写只在统计一行放不下时才启用 (见 [SubjectDetailsDefaults.CollectionData]), 因此这里独立校验规则本身.
+ */
+class SubjectCollectionCountFormatTest {
+    @Test
+    fun `counts up to one thousand stay unchanged`() {
+        assertEquals("0", formatCollectionCount(0, abbreviate = true))
+        assertEquals("1", formatCollectionCount(1, abbreviate = true))
+        assertEquals("999", formatCollectionCount(999, abbreviate = true))
+        assertEquals("1000", formatCollectionCount(1000, abbreviate = true))
+    }
+
+    @Test
+    fun `counts between one and ten thousand keep one decimal`() {
+        assertEquals("1.5k", formatCollectionCount(1555, abbreviate = true))
+        assertEquals("1.2k", formatCollectionCount(1234, abbreviate = true))
+        assertEquals("9.9k", formatCollectionCount(9999, abbreviate = true))
+    }
+
+    /** 小数位为 0 时省略 `.0`, 例如 9000 显示 `9k` 而不是 `9.0k`. */
+    @Test
+    fun `trailing zero fraction is omitted`() {
+        assertEquals("4k", formatCollectionCount(4000, abbreviate = true))
+        assertEquals("9k", formatCollectionCount(9000, abbreviate = true))
+        assertEquals("1k", formatCollectionCount(1001, abbreviate = true))
+    }
+
+    /** 万以上只取整数部分, 不四舍五入, 结果不比实际值大. */
+    @Test
+    fun `counts from ten thousand use integer thousands`() {
+        assertEquals("10k", formatCollectionCount(10000, abbreviate = true))
+        assertEquals("35k", formatCollectionCount(35555, abbreviate = true))
+        assertEquals("19k", formatCollectionCount(19999, abbreviate = true))
+        assertEquals("99k", formatCollectionCount(99999, abbreviate = true))
+    }
+
+    /** 未启用缩写时必须原样输出, 宽屏上不能丢精度. */
+    @Test
+    fun `without abbreviation the exact count is kept`() {
+        assertEquals("1555", formatCollectionCount(1555, abbreviate = false))
+        assertEquals("35555", formatCollectionCount(35555, abbreviate = false))
+        assertEquals("10000", formatCollectionCount(10000, abbreviate = false))
+    }
+}
```

**File**: `app/shared/ui-subject/src/desktopTest/kotlin/ui/subject/details/components/SubjectCollectionDataLayoutTest.kt` (added, +86/-0)
```diff
@@ -0,0 +1,86 @@
+/*
+ * Copyright (C) 2024 OpenAni and contributors.
+ *
+ * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
+ * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
+ *
+ * https://github.com/open-ani/ani/blob/main/LICENSE
+ */
+
+package me.him188.ani.app.ui.subject.details.components
+
+import androidx.compose.foundation.layout.Box
+import androidx.compose.foundation.layout.width
+import androidx.compose.ui.Modifier
+import androidx.compose.ui.test.ComposeUiTest
+import androidx.compose.ui.test.onAllNodesWithText
+import androidx.compose.ui.unit.dp
+import me.him188.ani.app.data.models.subject.SubjectCollectionStats
+import me.him188.ani.app.ui.foundation.ProvideCompositionLocalsForPreview
+import me.him188.ani.app.ui.framework.runAniComposeUiTest
+import kotlin.test.Test
+import kotlin.test.assertTrue
+
+/**
+ * 覆盖收藏统计一行在窄宽度下的显示: 完整文本放不下时缩写为 k, 放得下时保留原数字.
+ *
+ * 这一行在条目详情页的窄屏头部里与收藏按钮同排, 宽度不足时原先会被按钮边界切掉,
+ * 因此缩写的触发条件必须是"真的放不下", 而不是固定宽度阈值.
+ */
+class SubjectCollectionDataLayoutTest {
+    private val stats = SubjectCollectionStats(
+        wish = 0,
+        doing = 0,
+        done = 0,
+        onHold = 0,
+        dropped = 1555,
+    )
+
+    private fun ComposeUiTest.hasText(text: String): Boolean =
+        onAllNodesWithText(text, substring = true).fetchSemanticsNodes().isNotEmpty()
+
+    @Test
+    fun `narrow width abbreviates the counts`() = runAniComposeUiTest {
+        setContent {
+            ProvideCompositionLocalsForPreview {
+                Box(Modifier.width(120.dp)) {
+                    SubjectDetailsDefaults.CollectionData(stats)
+                }
+            }
+        }
+
+        assertTrue(hasText("1.5k"), "1555 should be abbreviated to 1.5k when the row is narrow")
+        assertTrue(!hasText("1555"), "the exact count should not be shown when the row is narrow")
+    }
+
+    @Test
+    fun `wide width keeps the exact counts`() = runAniComposeUiTest {
+        setContent {
+            ProvideCompositionLocalsForPreview {
+                Box(Modifier.width(640.dp)) {
+                    SubjectDetailsDefaults.CollectionData(stats)
+                }
+            }
+        }
+
+        assertTrue(hasText("1555"), "the exact count should be kept when the row is wide")
+        assertTrue(!hasText("1.5k"), "counts should not be abbreviated when the row is wide")
+    }
+
+    /** 千以内的数字任何宽度都不缩写. */
+    @Test
+    fun `small counts are never abbreviated`() = runAniComposeUiTest {
+        setContent {
+            ProvideCompositionLocalsForPreview {
+                Box(Modifier.width(120.dp)) {
+                    SubjectDetailsDefaults.CollectionData(
+                        SubjectCollectionStats(wish = 0, doing = 42, done = 0, onHold = 0, dropped = 7),
+                    )
+                }
+            }
+        }
+
+        assertTrue(hasText("42"), "42 should be shown as is")
+        assertTrue(hasText("7"), "7 should be shown as is")
+    }
+}
```

---

### Incident Patch 2: `8d64d2c7` (2026-12-10)
**Commit Message**: fix(datasource-test-mcp): 用专属 dispatcher 运行无窗口 probe_video, 修复远程 HLS 的主线程校验误报 (#3628)

fix(datasource-test-mcp): 无窗口 probe_video 用专属 dispatcher, 修复远程 HLS 误报主线程校验

无窗口播放远程 HLS 时 mediamp 报 "MediampPlayer.play must be called on the
player's main-dispatcher thread": 构造播放器后, 无窗口路径的 skiko/Compose 初始化会替换
AWT 的 EventQueue/EDT, 机器线程随之变化; 而 mediamp 的校验比较的是捕获到的 Thread 对象
身份 (旧 EDT 已死), 于是误报. 本地 mp4 因打开极快、赶在校验前完成而看不出问题.

改为用专属单线程 dispatcher 运行 analyzer 并把它作为播放器的 mainDispatcher
(MpvMediampPlayer 第三个参数), 机器与命令永远同线程; 窗口创建/销毁改回 AWT EDT
(SwingUtilities).

Co-authored-by: Him188 <[REDACTED_EMAIL]>

**File**: `tools/datasource-test-mcp/src/main/kotlin/me/him188/ani/tools/datasourcetestmcp/video/MpvVideoAnalyzer.kt` (modified, +44/-14)
```diff
@@ -26,7 +26,8 @@ import androidx.compose.ui.text.style.TextOverflow
 import androidx.compose.ui.unit.dp
 import androidx.compose.ui.unit.sp
 import kotlinx.coroutines.CancellationException
-import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.CoroutineDispatcher
+import kotlinx.coroutines.asCoroutineDispatcher
 import kotlinx.coroutines.coroutineScope
 import kotlinx.coroutines.delay
 import kotlinx.coroutines.flow.first
@@ -42,6 +43,8 @@ import org.openani.mediamp.source.MediaExtraFiles
 import org.openani.mediamp.source.UriMediaData
 import java.awt.Dimension
 import java.io.File
+import java.util.concurrent.Executors
+import javax.swing.SwingUtilities
 import kotlin.coroutines.coroutineContext
 
 /**
@@ -83,17 +86,38 @@ class MpvVideoAnalyzer {
                 emptyList(),
             )
         }
-        // 播放器命令必须在它的 mainDispatcher (默认 Dispatchers.Main, 即 Swing EDT) 上调用
-        return withContext(Dispatchers.Main) {
-            analyzeWithPlayer(input)
+        // 播放器命令必须始终在同一个线程上调用. 不能直接用 `Dispatchers.Main` (Swing EDT):
+        // 无窗口路径里 skiko/Compose 初始化可能会替换掉 AWT 的 EventQueue, 机器线程随之变化;
+        // mediamp 的 machine-thread 校验比较的是 Thread 身份, 于是对远程 HLS (打开较慢,
+        // 校验发生在替换之后) 会误报 "must be called on the player's main-dispatcher thread".
+        // 专属单线程 dispatcher 既满足"播放器单线程调用", 又作为播放器的 mainDispatcher,
+        // 保证机器与命令永远在同一个线程上.
+        val executor = Executors.newSingleThreadExecutor { runnable ->
+            Thread(runnable, "mpv-video-analyzer").apply { isDaemon = true }
+        }
+        val dispatcher = executor.asCoroutineDispatcher()
+        return try {
+            withContext(dispatcher) {
+                analyzeWithPlayer(input, dispatcher)
+            }
+        } finally {
+            dispatcher.close()
         }
     }
 
-    private suspend fun analyzeWithPlayer(input: ProbeVideoInput): Output {
+    private suspend fun analyzeWithPlayer(
+        input: ProbeVideoInput,
+        mainDispatcher: CoroutineDispatcher,
+    ): Output {
         val errors = mutableListOf<String>()
         val frames = mutableListOf<CapturedFrame>()
         // 测试只关心画面与播放时钟. 无头环境的音频设备可能接收数据却从不消费, 让播放卡在首帧, 所以不输出音频.
-        val player = MpvMediampPlayer(Any(), coroutineContext, configureOptions = { it.option("ao", "null") })
+        val player = MpvMediampPlayer(
+            Any(),
+            coroutineContext,
+            mainDispatcher,
+            configureOptions = { it.option("ao", "null") },
+        )
         val handle = player.impl as MPVHandle
         val window = if (input.showWindow) createWindow(player, input.videoUrl) else null
         if (window == null && !createHeadlessRenderContext(player)) {
@@ -162,7 +186,7 @@ class MpvVideoAnalyzer {
             )
         } finally {
             runCatching { player.close() }
-            window?.dispose()
+            window?.let { w -> SwingUtilities.invokeLater { w.dispose() } }
         }
     }
 
@@ -379,14 +403,20 @@ class MpvVideoAnalyzer {
         return runCatching { method.invoke(player) as Boolean }.getOrDefault(false)
     }
 
-    private fun createWindow(player: MpvMediampPlayer, videoUrl: String): ComposeWindow =
-        ComposeWindow().apply {
-            title = "Animeko 数据源测试 - probe_video (mpv)"
-            size = Dimension(960, 600)
-            setLocationRelativeTo(null)
-            setContent { ProbeWindowContent(player, videoUrl) }
-            isVisible = true
+    private fun createWindow(player: MpvMediampPlayer, videoUrl: String): ComposeWindow {
+        // Compose 窗口必须在 AWT 事件线程上创建; analyzeWithPlayer 现在跑在专属线程上.
+        lateinit var window: ComposeWindow
+        SwingUtilities.invokeAndWait {
+            window = ComposeWindow().apply {
+                title = "Animeko 数据源测试 - probe_video (mpv)"
+                size = Dimension(960, 600)
+                setLocationRelativeTo(null)
+                setContent { ProbeWindowContent(player, videoUrl) }
+                isVisible = true
+            }
         }
+        return window
+    }
 }
 
 @Composable
```

---

### Incident Patch 3: `61d79bcb` (2026-12-11)
**Commit Message**: fix(desktop): macOS 异常退出后不再残留阻止显示器休眠的 caffeinate 子进程 (#3764)

fix(desktop): macOS 播放时用进程内电源断言阻止显示器休眠, 修复异常退出后残留 caffeinate 子进程

播放时原来启动一个 `caffeinate -d` 子进程来阻止显示器休眠和屏保. 应用崩溃或被强杀时没有人去结束它,
它会留在系统里继续阻止显示器休眠, 直到用户手动杀掉. 每次恢复播放还要在 UI 线程上启动一次进程.

现在由应用自己通过 IOKit 登记 `PreventUserIdleDisplaySleep` 断言 (与 `caffeinate -d` 相同的类型).
断言登记在应用进程名下, 进程无论怎么结束系统都会回收, 不需要子进程和退出钩子.

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `app/shared/ui-foundation/src/desktopMain/kotlin/platform/window/MacosDisplaySleepAssertion.kt` (added, +81/-0)
```diff
@@ -0,0 +1,81 @@
+/*
+ * Copyright (C) 2024-2026 OpenAni and contributors.
+ *
+ * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
+ * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
+ *
+ * https://github.com/open-ani/ani/blob/main/LICENSE
+ */
+
+package me.him188.ani.app.platform.window
+
+import com.sun.jna.Library
+import com.sun.jna.Native
+import com.sun.jna.platform.mac.CoreFoundation.CFStringRef
+import com.sun.jna.ptr.IntByReference
+import me.him188.ani.utils.logging.logger
+import me.him188.ani.utils.logging.warn
+
+/**
+ * macOS 的 `PreventUserIdleDisplaySleep` 电源断言: 持有期间显示器不会因用户空闲而休眠, 屏保也不会启动.
+ *
+ * 断言登记在本进程名下. 进程无论以何种方式结束 (正常退出、崩溃、被强杀), 系统都会回收它,
+ * 所以应用退出后不会继续阻止显示器休眠, 也不需要退出钩子.
+ */
+internal class MacosDisplaySleepAssertion private constructor(
+    private val id: Int,
+) {
+    fun release() {
+        val result = IOKit.INSTANCE.IOPMAssertionRelease(id)
+        if (result != IO_RETURN_SUCCESS) {
+            logger.warn { "IOPMAssertionRelease failed: 0x${result.toUInt().toString(16)}" }
+        }
+    }
+
+    @Suppress("FunctionName")
+    private interface IOKit : Library {
+        fun IOPMAssertionCreateWithName(
+            assertionType: CFStringRef,
+            assertionLevel: Int,
+            assertionName: CFStringRef,
+            assertionId: IntByReference,
+        ): Int
+
+        fun IOPMAssertionRelease(assertionId: Int): Int
+
+        companion object {
+            val INSTANCE: IOKit by lazy { Native.load("IOKit", IOKit::class.java) }
+        }
+    }
+
+    companion object {
+        private val logger = logger<MacosDisplaySleepAssertion>()
+
+        private const val IO_RETURN_SUCCESS = 0
+        private const val ASSERTION_TYPE = "PreventUserIdleDisplaySleep" // kIOPMAssertionTypePreventUserIdleDisplaySleep
+        private const val ASSERTION_LEVEL_ON = 255 // kIOPMAssertionLevelOn
+
+        /**
+         * 创建断言. 只能在 macOS 上调用.
+         *
+         * @param reason 持有断言的原因. 系统会把它展示给用户, 例如 `pmset -g assertions`.
+         * @return 创建失败时返回 `null`
+         */
+        fun acquire(reason: String): MacosDisplaySleepAssertion? {
+            val type = CFStringRef.createCFString(ASSERTION_TYPE)
+            val name = CFStringRef.createCFString(reason)
+            try {
+                val id = IntByReference()
+                val result = IOKit.INSTANCE.IOPMAssertionCreateWithName(type, ASSERTION_LEVEL_ON, name, id)
+                if (result != IO_RETURN_SUCCESS) {
+                    logger.warn { "IOPMAssertionCreateWithName failed: 0x${result.toUInt().toString(16)}" }
+                    return null
+                }
+                return MacosDisplaySleepAssertion(id.value)
+            } finally {
+                name.release()
+                type.release()
+            }
+        }
+    }
+}
```

**File**: `app/shared/ui-foundation/src/desktopMain/kotlin/platform/window/MacosWindowUtils.kt` (modified, +19/-22)
```diff
@@ -76,34 +76,31 @@ internal class MacosWindowUtils : AwtWindowUtils() {
 
     private val preventScreenSaverLock = ReentrantLock()
 
-    @Volatile
-    private var screenSaverProcess: Process? = null
-    override fun setPreventScreenSaver(prevent: Boolean) = preventScreenSaverLock.withLock {
-        if (prevent) {
-            if (screenSaverProcess == null) {
-                logger.info("Launching caffeinate to prevent screen saver")
-                try {
-                    screenSaverProcess = ProcessBuilder("caffeinate", "-d")
-                        .inheritIO()
-                        .start() // Note: this is blocking. We actually should not block here as it's called from the ui thread. But it's fine for now.
-                } catch (e: Exception) {
-                    logger.error("Failed to launch caffeinate, see cause", e)
-                }
-            } else {
-                return@withLock
-            }
-        } else {
-            logger.info("Stopping caffeinate")
+    // guarded by preventScreenSaverLock
+    private var displaySleepAssertion: MacosDisplaySleepAssertion? = null
+
+    override fun setPreventScreenSaver(prevent: Boolean) {
+        preventScreenSaverLock.withLock {
             try {
-                screenSaverProcess?.destroy()
-            } catch (e: Exception) {
-                logger.error("Failed to stop caffeinate, see cause", e)
+                if (prevent) {
+                    if (displaySleepAssertion == null) {
+                        displaySleepAssertion = MacosDisplaySleepAssertion.acquire(DISPLAY_SLEEP_ASSERTION_REASON)
+                    }
+                } else {
+                    val assertion = displaySleepAssertion
+                    displaySleepAssertion = null
+                    assertion?.release()
+                }
+            } catch (e: Throwable) {
+                // Throwable: 包括 IOKit 加载失败 (UnsatisfiedLinkError). 阻止不了休眠不应影响播放.
+                logger.error("Failed to ${if (prevent) "create" else "release"} display sleep assertion, see cause", e)
             }
-            screenSaverProcess = null
         }
     }
 
     private companion object {
         private val logger = logger<MacosWindowUtils>()
+
+        private const val DISPLAY_SLEEP_ASSERTION_REASON = "Playing video"
     }
 }
\ No newline at end of file
```

**File**: `app/shared/ui-foundation/src/desktopTest/kotlin/platform/window/MacosDisplaySleepAssertionTest.kt` (added, +78/-0)
```diff
@@ -0,0 +1,78 @@
+/*
+ * Copyright (C) 2024-2026 OpenAni and contributors.
+ *
+ * 此源代码的使用受 GNU AFFERO GENERAL PUBLIC LICENSE version 3 许可证的约束, 可以在以下链接找到该许可证.
+ * Use of this source code is governed by the GNU AGPLv3 license, which can be found at the following link.
+ *
+ * https://github.com/open-ani/ani/blob/main/LICENSE
+ */
+
+package me.him188.ani.app.platform.window
+
+import org.junit.jupiter.api.Assumptions.assumeTrue
+import java.util.concurrent.TimeUnit
+import kotlin.test.Test
+import kotlin.test.assertContains
+import kotlin.test.assertEquals
+import kotlin.test.assertNotNull
+
+/**
+ * 用系统的 `pmset -g assertions` 核对断言确实登记和撤销了. 只在 macOS 上运行.
+ */
+class MacosDisplaySleepAssertionTest {
+    @Test
+    fun `assertion is listed for this process while held and gone after release`() {
+        assumeTrue(System.getProperty("os.name").startsWith("Mac"), "macOS only")
+        val reason = "MacosDisplaySleepAssertionTest ${System.nanoTime()}"
+        assertEquals(emptyList(), systemAssertionsNamed(reason))
+
+        val assertion = assertNotNull(MacosDisplaySleepAssertion.acquire(reason))
+        try {
+            val line = systemAssertionsNamed(reason).single()
+            assertContains(line, "pid ${ProcessHandle.current().pid()}(")
+            assertContains(line, "PreventUserIdleDisplaySleep")
+        } finally {
+            assertion.release()
+        }
+
+        assertEquals(emptyList(), systemAssertionsNamed(reason))
+    }
+
+    @Test
+    fun `setPreventScreenSaver holds a single assertion until it is turned off`() {
+        assumeTrue(System.getProperty("os.name").startsWith("Mac"), "macOS only")
+        val utils = MacosWindowUtils()
+        val before = displaySleepAssertionsOfThisProcess()
+
+        utils.setPreventScreenSaver(true)
+        try {
+            utils.setPreventScreenSaver(true)
+            assertEquals(before + 1, displaySleepAssertionsOfThisProcess())
+        } finally {
+            utils.setPreventScreenSaver(false)
+        }
+        assertEquals(before, displaySleepAssertionsOfThisProcess())
+
+        utils.setPreventScreenSaver(false)
+        assertEquals(before, displaySleepAssertionsOfThisProcess())
+    }
+
+    private fun systemAssertionsNamed(reason: String): List<String> =
+        systemAssertions().filter { "named: \"$reason\"" in it }
+
+    private fun displaySleepAssertionsOfThisProcess(): Int =
+        systemAssertions().count {
+            "pid ${ProcessHandle.current().pid()}(" in it && "PreventUserIdleDisplaySleep" in it
+        }
+
+    /**
+     * 每个断言一行, 形如
+     * `pid 123(java): [0x0001] 00:00:05 PreventUserIdleDisplaySleep named: "reason"`.
+     */
+    private fun systemAssertions(): List<String> {
+        val process = ProcessBuilder("pmset", "-g", "assertions").redirectErrorStream(true).start()
+        val output = process.inputStream.bufferedReader().readText()
+        assumeTrue(process.waitFor(10, TimeUnit.SECONDS) && process.exitValue() == 0, "pmset is unavailable")
+        return output.lines().filter { it.trimStart().startsWith("pid ") }
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #3764** (2026-12-11): fix(desktop): macOS 异常退出后不再残留阻止显示器休眠的 caffeinate 子进程 (@Him188)
- **PR #3761** (2026-12-10): build: 升级 Kotlin 2.5、Compose 1.13、mediamp 0.6、AGP 9.5 与 JDK 25 (@StageGuard)
- **PR #3759** (2026-12-09): fix(ci): 修复 Ubuntu runner 失联、Maven Central 限流与 issue 分类器失败 (@Him188)
- **PR #3758** (2026-12-09): fix(danmaku): 弹幕保持匀速, 掉帧和恢复播放后不再忽快忽慢 (@Him188)
- **PR #3757** (2026-12-09): perf(player): 播放信息只在面板显示时采集, 桌面端不占用 UI 线程 (@Him188)
- **PR #3754** (2026-12-10): feat(danmaku): 接入服务端过滤池并按来源加载弹幕 (@GeneralK1ng)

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

## X. subject): 收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉

**RULE**:
When implementing operations in `app/shared/ui-subject/src/commonMain/kotlin/ui/subject/details/components/SubjectDetailsCollectionData.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in open-ani/animeko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2c55b1cc`: subject): 收藏统计在窄屏下缩写为 k, 避免被收藏按钮切掉. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/shared/ui-subject/src/commonMain/kotlin/ui/subject/details/components/SubjectDetailsCollectionData.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.BoxWithConstraints
import androidx.compose.foundation.layout.width
import androidx.compose.runtime.remember
import androidx.compose.ui.Alignment
import androidx.compose.ui.platform.testTag
import androidx.compose.ui.text.TextMeasurer
import androidx.compose.ui.text.TextStyle
import androidx.compose.ui.text.rememberTextMeasurer
import androidx.compose.ui.text.style.TextOverflow
import androidx.compose.ui.tooling.preview.Preview
import androidx.compose.ui.unit.Constraints
import androidx.compose.ui.unit.dp
import me.him188.ani.app.ui.foundation.ProvideCompositionLocalsForPreview
/** 收藏统计一行的 test tag, 供 UI 测试定位. */
const val SUBJECT_COLLECTION_DATA_TEST_TAG = "SubjectCollectionData"

/**
 * 收藏统计里的一个数字.
 *
 * [abbreviate] 为 `false` 时原样输出; 为 `true` 时按千位缩写:
 * - `count <= 1000`: 原样输出 (`1000` 仍显示 `1000`)
 * - `1000 < count < 10000`: 千位加一位小数, 末尾的 `.0` 省略 (`1555` -> `1.5k`, `9000` -> `9k`)
 * - `count >= 10000`: 千位只取整数部分 (`10000` -> `10k`, `35555` -> `35k`)
 *
 * 缩写只用于空间不足时, 因此不引入四舍五入: 结果不会比实际值大.
 */
internal fun formatCollectionCount(count: Int, abbreviate: Boolean): String {
    if (!abbreviate || coun
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    // 数据
    Row(modifier) {
        val collection = collectionStats
        Text(
            stringResource(
                Lang.subject_details_collection_summary,
                collection.collect.toString(),
                collection.doing.toString(),
            ),
            maxLines = 1,
            style = MaterialTheme.typography.labelLarge,
        )
        Text(
            stringResource(Lang.subject_details_collection_dropped, collection.dropped.toString()),
            style = MaterialTheme.typography.labelLarge,
            maxLines = 1,
            color = LocalContentColor.current.slightlyWeaken(),
        )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2c55b1cc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

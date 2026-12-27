# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: webrtc-rs-webrtc-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "webrtc-rs-webrtc-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T06:06:11.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrtc-rs-webrtc-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrtc-rs-webrtc-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T06:06:11.730Z`  
> **Learning ID**: `LEARN-EVO-webrtc-rs-webrtc-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), B (Product Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from webrtc-rs-webrtc-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/webrtc-rs-webrtc-learnings.md`  
> **Source**: github ([https://github.com/webrtc-rs/webrtc](https://github.com/webrtc-rs/webrtc))  
> **Source Version**: `5c59549b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T06:05:58.444Z  
> **Learning ID**: `learn-github-webrtc-rs-webrtc`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): webrtc-rs/webrtc

> **Canonical Artifact**: `07_PROJECT_LEARNING/webrtc-rs-webrtc-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/webrtc-rs/webrtc](https://github.com/webrtc-rs/webrtc))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-27T06:05:58.435Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `webrtc-rs/webrtc`
- **Description**: Async-friendly WebRTC implementation in Rust
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 5219 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/bandwidth-estimation-from-disk/bandwidth-estimation-from-disk.rs`
```
//! bandwidth-estimation-from-disk: switch between three pre-encoded renditions as the estimate moves.
//!
//! A port of pion's `bandwidth-estimation-from-disk`. Send-side congestion control produces one
//! number — how many bits per second the path looks willing to carry — and it is the sender's job
//! to meet it. This example meets it the crudest way that works: three IVF files encoded at 300
//! kbps, 1 Mbps and 2.5 Mbps, and a switch to whichever one fits.
//!
//! # Getting the estimate out
//!
//! The estimator is a plain object behind [`BandwidthEstimator`], but `configure_congestion_control`
//! takes it by value and it ends up boxed inside the interceptor chain, where the application
//! cannot reach it. So the number has to be pushed rather than pulled: [`ReportingEstimator`] wraps
//! the real estimator, delegates every call, and publishes the target where the streaming task can
//! read it.
//!
//! That wrapper is the whole of the integration, and it is worth noticing what it is *not*. There
//! is no callback registration, no event variant, no new peer-connection API — a
//! `BandwidthEstimator` is a function from acknowledgements to a number, and anything that wants to
//! observe that number can sit in the same place the algorithm does.
//!
//! The handoff is an `AtomicU64` holding `f64::to_bits`, not a `watch` channel. These examples are
//! runtime-agnostic — the same source runs under `runtime-tokio` and `runtime-smol` — so reaching
//! for `tokio::sync::watch` would tie the example to one of them. A relaxed atomic is enough for a
//! value that is written by one task and sampled by another, where a reader that misses an update
//! simply uses the previous estimate for one more frame.

use anyhow::Result;
use clap::Parser;
use env_logger::Target;
use futures::FutureExt;
use std::io::{Seek, SeekFrom};
use std::path::Path;
use std::sync::Arc;
use std::sync::atomic::{AtomicU64, Ordering};
use std::time::{Duration, Instant};
use std::{
    fs,
    fs::{File, OpenOptions},
    io::{BufReader, Write as IoWrite},
    str::FromStr,
};
use webrtc::error::Error;
use webrtc::interceptor::{BandwidthEstimator, EstimatorStats, Gcc, PacketReport};
use webrtc::media_stream::track_local::TrackLocal;
use webrtc::media_stream::track_local::static_sample::TrackLocalStaticSample;
use webrtc::media_stream::{MediaStreamTrack, Sample, Track};
use webrtc::peer_connection::{
    CongestionFeedback, MIME_TYPE_VP8, MediaEngine, PeerConnection, PeerConnectionBuilder,
    PeerConnectionEventHandler, RTCConfigurationBuilder, RTCIceGatheringState, RTCIceServer,
    RTCPeerConnectionState, RTCSessionDescription, Registry, SettingEngineBuilder,
    configure_congestion_control, register_default_interceptors,
};
use webrtc::rtc::media::io::ivf_reader::{IVFFrameHeader, IVFReader};
use webrtc::rtp_transceiver::{
    PayloadType, RTCRtpCodec, RTCRtpCodecParameters, RTCRtpCodingParameters,
    RTCRtpEncodingParameters, RtpCodecKind, RtpSender, SSRC,
};
use webrtc::runtime::{Sender, channel};

#[path = "../common/mod.rs"]
mod common;
use common::{block_on, interval, runtime};

/// The IVF file header, which `reset_reader` does not re-parse — a reader handed to it must
/// already be positioned past it.
const IVF_HEADER_SIZE: u64 = 32;

/// The renditions, cheapest first. Each entry is the file and the bitrate it was encoded at; the
/// estimate is compared against these numbers to decide which one to send.
const QUALITY_LEVELS: [(&str, f64); 3] = [
    ("low.ivf", 300_000.0),
    ("med.ivf", 1_000_000.0),
    ("high.ivf", 2_500_000.0),
];

/// Where the estimator starts. The lowest rendition, so the first seconds of the call are
/// deliverable on a path that turns out to be poor, and probing climbs from there. Starting at the
/// highest instead would open the call by congesting the path it is still measuring.
const INITIAL_BITRATE: f64 = 300_000.0;
const MIN_BITRATE: f64 = 100_000.0;
const MAX_BITRATE: f64 = 5_000_000.0;

// ── CLI ───────────────────────────────────────────────────────────────────────

#[derive(Parser)]
#[command(name = "bandwidth-estimation-from-disk")]
#[command(author = "Rain Liu <yliu@webrtc.rs>")]
#[command(version = "0.1.0")]
#[command(about = "An example of bandwidth estimation driving quality selection.")]
struct Cli {
    #[arg(short, long)]
    debug: bool,
    #[arg(short, long, default_value_t = format!("INFO"))]
    log_level: String,
    #[arg(short, long, default_value_t = format!(""))]
    input_sdp_file: String,
    #[arg(short, long, default_value_t = format!(""))]
    output_log_file: String,
    /// Directory holding `low.ivf`, `med.ivf` and `high.ivf`.
    #[arg(short, long, default_value_t = format!("."))]
    video_dir: String,
    /// The versions of DTLS to allow.
    #[arg(long, value_enum, default_value_t)]
    dtls: signal::DtlsVersions,
}

// ── Estimator ─────────────────────────────────────────────────────────────────

/// Delegates to `inner` and publishes its target bitrate after every update.
///
/// The estimator is where an application belongs if it wants to watch the estimate: it is the one
/// object in the congestion control loop that is application-supplied, so wrapping it costs nothing
/// and reaches into no internals. Every method forwards; the only addition is the store after each
/// call that can move the number.
///
/// `target_bitrate` takes `&self`, so publishing cannot happen there. It happens after
/// [`on_reports`](BandwidthEstimator::on_reports) and
/// [`handle_timeout`](BandwidthEstimator::handle_timeout), which the interceptor's own contract
/// names as the two points where the estimate can change.
struct ReportingEstimator<E: BandwidthEstimator> {
    inner: E,
    target: Arc<AtomicU64>,
}

impl<E: BandwidthEstimator> ReportingEstimator<E> {
    fn new(inner: E) -> (Self, Arc<AtomicU64>) {
        let target = Arc::new(AtomicU64::new(inner.target_bitrate().to_bits()));
        let handle = Arc::clone(&target);
        (Self { inner, target }, handle)
    }

    fn publish(&self) {
        self.target
            .store(self.inner.target_bitrate().to_bits(), Ordering::Relaxed);
    }
}

impl<E: BandwidthEstimator> BandwidthEstimator for ReportingEstimator<E> {
    fn on_reports(&mut self, now: Instant, reports: &[PacketReport]) {
        self.inner.on_reports(now, reports);
        self.publish();
    }

    fn target_bitrate(&self) -> f64 {
        self.inner.target_bitrate()
    }

    fn handle_timeout(&mut self, now: Instant) {
        self.inner.handle_timeout(now);
        self.publish();
    }

    fn poll_timeout(&self) -> Option<Instant> {
        self.inner.poll_timeout()
    }

    fn stats(&self) -> EstimatorStats {
        self.inner.stats()
    }
}

// ── Event handler ─────────────────────────────────────────────────────────────

#[derive(Clone)]
struct Handler {
    gather_complete_tx: Sender<()>,
    done_tx: Sender<()>,
    connected_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for Handler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("Peer Connection State has changed: {state}");
        match state {
            RTCPeerConnectionState::Connected => {
                let _ = self.connected_tx.try_send(());
            }
            RTCPeerConnectionState::Failed | RTCPeerConnectionState::Closed => {
                let _ = self.done_tx.try_send(());
            }
            _ => {}
        }
    }
}

// ── Entry point ───────────────────────────────────────────────────────────────

fn main() -> Result<()> {
    block_on(async_main())
}

async fn async_main() -> Result<()> {
    let cli = Cli::parse();
    let log_level = log::LevelFilter::from_str(&cli.log_level)?;
    let video_dir = cli.video_dir.clone();

    if cli.debug {
        env_logger::Builder::new()
            .target(if !cli.output_log_file.is_empty() {
                Target::Pipe(Box::new(
                    OpenOptions::new()
                        .create(true)
                        .write(true)
                        .truncate(true)
                        .open(&cli.output_log_file)?,
                ))
            } else {
                Target::Stdout
            })
            .format(|buf, record| {
                writeln!(
                    buf,
                    "{}:{} [{}] {} - {}",
                    record.file().unwrap_or("unknown"),
                    record.line().unwrap_or(0),
                    record.level(),
                    chrono::Local::now().format("%H:%M:%S.%6f"),
                    record.args()
                )
            })
            .filter(None, log_level)
            .init();
    }

    // All three renditions have to exist before the call starts: discovering a missing file at the
    // moment the estimate says to switch would fail mid-stream, long after the mistake was made.
    for (file_name, _) in QUALITY_LEVELS {
        let path = Path::new(&video_dir).join(file_name);
        if !path.exists() {
            return Err(anyhow::anyhow!("video file '{}' not found", path.display()));
        }
    }

    // Everything below is the WebRTC-rs API! Thanks for using it ❤️.

    // Create a MediaEngine object to configure the supported codec
    let mut media_engine = MediaEngine::default();

    let video_codec = RTCRtpCodecParameters::default()
        .with_rtp_codec(
            RTCRtpCodec::default()
                .with_mime_type(MIME_TYPE_VP8.to_owned())
                .with_clock_rate(90000)
                .with_channels(0),
        )
        .with_payload_type(96);
    media_engine.register_codec(video_codec.clone(), RtpCodecKind::Video)?;

    // Send-side congestion control, around Google Congestion Control. `co
```

### Core Architecture Module: `examples/broadcast/broadcast.rs`
```
use anyhow::Result;
use clap::Parser;
use env_logger::Target;
use futures::FutureExt;
use std::sync::Arc;
use std::{fs::OpenOptions, io::Write, str::FromStr};
use webrtc::error::Result as WebRtcResult;
use webrtc::media_stream::MediaStreamTrack;
use webrtc::media_stream::track_local::TrackLocal;
use webrtc::media_stream::track_local::static_rtp::TrackLocalStaticRTP;
use webrtc::media_stream::track_remote::{TrackRemote, TrackRemoteEvent};
use webrtc::peer_connection::{
    MediaEngine, PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler,
    RTCConfigurationBuilder, RTCIceGatheringState, RTCIceServer, RTCPeerConnectionState,
    RTCSessionDescription, Registry, SettingEngineBuilder, register_default_interceptors,
};
use webrtc::rtcp::payload_feedbacks::picture_loss_indication::PictureLossIndication;
use webrtc::rtp;
use webrtc::rtp_transceiver::{
    RTCRtpCodec, RTCRtpCodingParameters, RTCRtpEncodingParameters, RTCRtpTransceiverDirection,
    RTCRtpTransceiverInit, RtpCodecKind,
};
use webrtc::runtime::{BroadcastSender, Runtime, Sender, broadcast_channel, channel};

#[path = "../common/mod.rs"]
mod common;
use common::{block_on, runtime, sleep};

// ── Broadcaster handler ───────────────────────────────────────────────────────

#[derive(Clone)]
struct BroadcastHandler {
    runtime: Arc<dyn Runtime>,
    gather_complete_tx: Sender<()>,
    done_tx: Sender<()>,
    // Sends the broadcaster's codec once when on_track fires
    codec_tx: Sender<RTCRtpCodec>,
    // Broadcast sender: each viewer subscribes to get its own receiver
    broadcast_tx: BroadcastSender<rtp::Packet>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for BroadcastHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("Broadcaster Peer Connection State: {state}");
        if state == RTCPeerConnectionState::Failed || state == RTCPeerConnectionState::Closed {
            let _ = self.done_tx.try_send(());
        }
    }

    async fn on_track(&self, track: Arc<dyn TrackRemote>) {
        let media_ssrc = *track.ssrcs().await.first().unwrap();
        let codec = track.codec(media_ssrc).await.unwrap().clone();
        println!(
            "Broadcaster received track: {} ssrc={}",
            codec.mime_type, media_ssrc
        );

        // Publish codec so main loop can create matching viewer tracks
        let _ = self.codec_tx.try_send(codec);

        // Send PLI periodically so the broadcaster keeps pushing keyframes
        let pli_track = track.clone();
        self.runtime.spawn(Box::pin(async move {
            let mut result = WebRtcResult::<()>::Ok(());
            while result.is_ok() {
                let timeout = sleep(std::time::Duration::from_secs(3));
                futures::pin_mut!(timeout);
                futures::select! {
                    _ = timeout.fuse() => {
                        result = pli_track.write_rtcp(vec![Box::new(PictureLossIndication::default()
.with_sender_ssrc(0)
.with_media_ssrc(media_ssrc))]).await;
                    }
                };
            }
        }));

        // Forward RTP packets to all subscribers via broadcast channel
        let broadcast_tx = self.broadcast_tx.clone();
        self.runtime.spawn(Box::pin(async move {
            while let Some(evt) = track.poll().await {
                if let TrackRemoteEvent::OnRtpPacket(packet) = evt {
                    let _ = broadcast_tx.send(packet);
                }
            }
        }));
    }
}

// ── Viewer handler ────────────────────────────────────────────────────────────

#[derive(Clone)]
struct ViewerHandler {
    gather_complete_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for ViewerHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("Viewer Peer Connection State: {state}");
    }
}

// ── CLI ───────────────────────────────────────────────────────────────────────

#[derive(Parser)]
#[command(name = "broadcast")]
#[command(author = "Rain Liu <yliu@webrtc.rs>")]
#[command(version = "0.1.0")]
#[command(about = "An example of broadcast: one sender, multiple viewers.")]
struct Cli {
    #[arg(short, long)]
    debug: bool,
    #[arg(short, long, default_value_t = format!("INFO"))]
    log_level: String,
    #[arg(short, long, default_value_t = format!(""))]
    output_log_file: String,
    #[arg(long, default_value_t = 8080)]
    port: u16,
    /// The versions of DTLS to allow.
    #[arg(long, value_enum, default_value_t)]
    dtls: signal::DtlsVersions,
}

// ── Entry point ───────────────────────────────────────────────────────────────

fn main() -> Result<()> {
    block_on(async_main())
}

async fn async_main() -> Result<()> {
    let cli = Cli::parse();
    let log_level = log::LevelFilter::from_str(&cli.log_level)?;

    if cli.debug {
        env_logger::Builder::new()
            .target(if !cli.output_log_file.is_empty() {
                Target::Pipe(Box::new(
                    OpenOptions::new()
                        .create(true)
                        .write(true)
                        .truncate(true)
                        .open(&cli.output_log_file)?,
                ))
            } else {
                Target::Stdout
            })
            .format(|buf, record| {
                writeln!(
                    buf,
                    "{}:{} [{}] {} - {}",
                    record.file().unwrap_or("unknown"),
                    record.line().unwrap_or(0),
                    record.level(),
                    chrono::Local::now().format("%H:%M:%S.%6f"),
                    record.args()
                )
            })
            .filter(None, log_level)
            .init();
    }

    let runtime = runtime();

    let mut sdp_chan_rx = signal::http_sdp_server(cli.port).await;
    println!("Waiting for broadcaster offer on port {}", cli.port);

    // First SDP = broadcaster offer
    let line = sdp_chan_rx
        .recv()
        .await
        .ok_or_else(|| anyhow::anyhow!("SDP channel closed"))?;
    let desc_data = signal::decode(line.as_str())?;
    let offer = serde_json::from_str::<RTCSessionDescription>(&desc_data)?;

    // ── Broadcaster peer connection ──────────────────────────────────────────

    let (done_tx, mut done_rx) = channel::<()>(1);
    let (broadcast_gather_tx, mut broadcast_gather_rx) = channel::<()>(1);
    let (codec_tx, mut codec_rx) = channel::<RTCRtpCodec>(1);
    let (ctrlc_tx, mut ctrlc_rx) = channel::<()>(1);
    ctrlc::set_handler(move || {
        let _ = ctrlc_tx.try_send(());
    })?;

    // Broadcast sender: each viewer will subscribe to get its own receiver
    let broadcast_tx = broadcast_channel::<rtp::Packet>(256);

    let broadcast_handler = Arc::new(BroadcastHandler {
        runtime: runtime.clone(),
        gather_complete_tx: broadcast_gather_tx,
        done_tx: done_tx.clone(),
        codec_tx,
        broadcast_tx: broadcast_tx.clone(),
    });

    let mut broadcaster_media_engine = MediaEngine::default();
    broadcaster_media_engine.register_default_codecs()?;
    let broadcaster_registry =
        register_default_interceptors(Registry::new(), &mut broadcaster_media_engine)?;
    let broadcaster_config = RTCConfigurationBuilder::new()
        .with_ice_servers(vec![
            RTCIceServer::default().with_urls(vec!["stun:stun.l.google.com:19302".to_string()]),
        ])
        .build();

    let broadcaster_pc: Arc<dyn PeerConnection> = Arc::new(
        PeerConnectionBuilder::new()
            .with_setting_engine(
                SettingEngineBuilder::new()
                    .with_dtls_version_range(cli.dtls.min_version(), cli.dtls.max_version())
                    .build(),
            )
            .with_configuration(broadcaster_config)
            .with_media_engine(broadcaster_media_engine)
            .with_interceptor_registry(broadcaster_registry)
            .with_handler(broadcast_handler as Arc<dyn PeerConnectionEventHandler>)
            .with_runtime(runtime.clone())
            .with_udp_addrs(vec![format!("{}:0", signal::get_local_ip())])
            .build()
            .await?,
    );

    broadcaster_pc
        .add_transceiver_from_kind(
            RtpCodecKind::Video,
            Some(
                RTCRtpTransceiverInit::default()
                    .with_direction(RTCRtpTransceiverDirection::Recvonly),
            ),
        )
        .await?;

    broadcaster_pc.set_remote_description(offer).await?;
    let answer = broadcaster_pc.create_answer(None).await?;
    broadcaster_pc.set_local_description(answer).await?;

    let _ = broadcast_gather_rx.recv().await;

    if let Some(local_desc) = broadcaster_pc.local_description().await {
        let json_str = serde_json::to_string(&local_desc)?;
        let b64 = signal::encode(&json_str);
        println!("Broadcaster answer:\n{b64}");
    } else {
        anyhow::bail!("generate local_description failed!");
    }

    println!("Waiting for broadcaster track...");
    let broadcaster_codec = codec_rx
        .recv()
        .await
        .ok_or_else(|| anyhow::anyhow!("codec channel closed"))?;
    println!(
        "Broadcaster codec: {}, ready for viewers.",
        broadcaster_codec.mime_type
    );

    // ── Viewer loop ──────────────────────────────────────────────────────────

    let mut viewer_pcs: Vec<Arc<dyn PeerConnection>> = Vec::new();

    loop {
        println!("\nCurl a base64 SDP to start a viewer peer connection");

        futures::select! {
   
```

### Core Architecture Module: `examples/common/mod.rs`
```
//! Shared runtime helpers for the examples.
//!
//! The examples are runtime-agnostic: the same sources run under `runtime-tokio` and under
//! `runtime-smol`, selected by Cargo feature. These helpers resolve
//! [`webrtc::runtime::default_runtime`] — the compiled-in built-in — so an example stays
//! focused on WebRTC rather than runtime plumbing.
//!
//! Included by each example with `#[path = "../common/mod.rs"] mod common;`.
//!
//! The library itself has **no** ambient runtime: every internal call site takes an explicit
//! `&dyn Runtime`, and a `PeerConnection`'s runtime is injected per connection via
//! `with_runtime`. An application wanting a custom runtime passes it there — see
//! `examples/custom-runtime`.

#![allow(dead_code)]

use std::future::Future;
use std::sync::{Arc, OnceLock};
use std::time::Duration;
use webrtc::runtime::{Elapsed, Runtime, default_runtime};

/// The one runtime instance shared by every helper in this module.
///
/// `default_runtime()` *constructs* a runtime on each call, so resolving it per operation
/// would allocate a fresh `Arc<dyn Runtime>` for every `sleep` / `timeout` / `interval` /
/// `yield_now`. Beyond the waste, that is semantically wrong: it hands out a distinct
/// runtime each time, which is harmless for the stateless built-ins but would silently
/// break any runtime carrying state (a `MockRuntime` would get a different virtual clock
/// per call). Resolve once, then clone the handle.
static RUNTIME: OnceLock<Arc<dyn Runtime>> = OnceLock::new();

/// The runtime used by the examples, i.e. whichever built-in the enabled feature provides.
///
/// Cheap to call repeatedly: clones a shared `Arc` rather than building a new runtime.
/// **Every example should obtain its runtime from here** rather than calling
/// `default_runtime()` directly, so a single process-wide instance backs both the timer
/// helpers and each `PeerConnection`.
pub fn runtime() -> Arc<dyn Runtime> {
    Arc::clone(RUNTIME.get_or_init(|| {
        default_runtime().expect("no runtime feature enabled (runtime-tokio or runtime-smol)")
    }))
}

/// Drive `future` to completion on the example runtime, returning its output.
///
/// [`Runtime::block_on`] is restricted to a `()` output so the trait stays object-safe;
/// this helper recovers the generic form for tests by moving the value out through a
/// local slot, as the trait documentation suggests.
pub fn block_on<F, T>(future: F) -> T
where
    F: Future<Output = T>,
{
    let mut out: Option<T> = None;
    {
        let slot = &mut out;
        runtime().block_on(Box::pin(async move {
            *slot = Some(future.await);
        }));
    }
    out.expect("block_on future did not run to completion")
}

/// Sleep on the example runtime.
pub async fn sleep(duration: Duration) {
    runtime().sleep(duration).await;
}

/// Cooperatively yield on the example runtime.
pub async fn yield_now() {
    runtime().yield_now().await;
}

/// Run `future` with a deadline on the example runtime.
pub async fn timeout<T>(duration: Duration, future: impl Future<Output = T>) -> Result<T, Elapsed> {
    webrtc::runtime::timeout(&*runtime(), duration, future).await
}

/// A repeating timer on the example runtime.
pub fn interval(period: Duration) -> Box<dyn webrtc::runtime::AsyncInterval> {
    runtime().interval(period)
}

```

### Core Architecture Module: `examples/common/mux.rs`
```
//! Shared HTTP signaling and peer lifecycle for the UDP and TCP mux demos.

use crate::common::{runtime, timeout};
use crate::{DEMO_HTML, GREETING};
use anyhow::Result;
use futures::FutureExt;
use hyper::service::{make_service_fn, service_fn};
use hyper::{Body, Method, Request, Response, Server, StatusCode};
use log::{error, info};
use std::collections::HashMap;
use std::net::SocketAddr;
use std::sync::{Arc, Mutex};
use std::time::{Duration, Instant};
use webrtc::data_channel::{DataChannel, DataChannelEvent};
use webrtc::peer_connection::{PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler};
use webrtc::peer_connection::{
    RTCIceCandidateInit, RTCIceGatheringState, RTCPeerConnectionState, RTCSessionDescription,
};
use webrtc::runtime::{Runtime, Sender, channel};

const MAX_PENDING_CANDIDATES: usize = 256;
const DISCONNECTED_TIMEOUT: Duration = Duration::from_secs(60);
const PENDING_CANDIDATE_TTL: Duration = Duration::from_secs(30);
const INVALID_SESSION_ID: &str = "session_id must contain 1 to 128 bytes and no control characters";

fn valid_session_id(id: &str) -> bool {
    !id.is_empty() && id.len() <= 128 && !id.chars().any(char::is_control)
}

#[derive(Default)]
struct DisconnectWatchdog {
    since: Mutex<Option<Instant>>,
}

impl DisconnectWatchdog {
    fn update(&self, state: RTCPeerConnectionState, now: Instant) {
        let mut since = self.since.lock().unwrap();
        if state == RTCPeerConnectionState::Disconnected {
            since.get_or_insert(now);
        } else {
            *since = None;
        }
    }

    fn expired(&self, now: Instant) -> bool {
        self.since
            .lock()
            .unwrap()
            .is_some_and(|since| now.duration_since(since) >= DISCONNECTED_TIMEOUT)
    }
}

struct Session {
    generation: u64,
    pc: Arc<dyn PeerConnection>,
    watchdog: Arc<DisconnectWatchdog>,
}

type PendingCandidates = HashMap<String, Vec<(Instant, RTCIceCandidateInit)>>;

fn prune_pending(candidates: &mut PendingCandidates, now: Instant) {
    candidates.retain(|_, entries| {
        entries.retain(|(received, _)| now.duration_since(*received) < PENDING_CANDIDATE_TTL);
        !entries.is_empty()
    });
}

// ── Shared state for HTTP handlers ─────────────────────────────────────────────

/// A session's offer on its way to the WebRTC loop: session id, the offer, and where to send
/// the answer (or the error).
type OfferJob = (
    String,
    RTCSessionDescription,
    Sender<Result<RTCSessionDescription, String>>,
);

#[derive(Clone)]
struct AppState {
    offer_tx: Sender<OfferJob>,
    candidate_tx: Sender<(String, RTCIceCandidateInit)>,
}

#[derive(serde::Deserialize)]
struct OfferRequest {
    session_id: String,
    offer: RTCSessionDescription,
}

#[derive(serde::Deserialize)]
struct CandidateRequest {
    session_id: String,
    candidate: RTCIceCandidateInit,
}

// ── WebRTC event handler ───────────────────────────────────────────────────────

struct Handler {
    id: String,
    generation: u64,
    stopped_tx: async_channel::Sender<(String, u64)>,
    watchdog: Arc<DisconnectWatchdog>,
    gather_complete_tx: Sender<()>,
    runtime: Arc<dyn Runtime>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for Handler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        self.watchdog.update(state, Instant::now());
        info!("[session {}] connection state: {}", self.id, state);
        if matches!(
            state,
            RTCPeerConnectionState::Failed | RTCPeerConnectionState::Closed
        ) {
            let _ = self.stopped_tx.try_send((self.id.clone(), self.generation));
        }
    }

    async fn on_data_channel(&self, dc: Arc<dyn DataChannel>) {
        let id = self.id.clone();
        self.runtime.spawn(Box::pin(async move {
            let label = dc.label().await.unwrap_or_default();
            info!("[session {id}] data channel '{label}' open");
            while let Some(event) = dc.poll().await {
                match event {
                    DataChannelEvent::OnOpen => {
                        if let Err(e) = dc.send_text(GREETING).await {
                            error!("[session {id}] failed to greet: {e}");
                        }
                    }
                    DataChannelEvent::OnMessage(msg) => {
                        info!(
                            "[session {id}] '{label}': {}",
                            String::from_utf8_lossy(&msg.data)
                        );
                    }
                    DataChannelEvent::OnClose => break,
                    _ => {}
                }
            }
            info!("[session {id}] data channel '{label}' closed");
        }));
    }
}

// ── Entry point ────────────────────────────────────────────────────────────────

pub async fn serve(
    endpoint: String,
    configure: impl Fn(PeerConnectionBuilder) -> PeerConnectionBuilder,
) -> Result<()> {
    let (ctrlc_tx, mut ctrlc_rx) = channel::<()>(1);
    ctrlc::set_handler(move || {
        let _ = ctrlc_tx.try_send(());
    })?;
    let runtime = runtime();

    let (offer_tx, mut offer_rx) = channel::<OfferJob>(8);
    let (candidate_tx, mut candidate_rx) = channel::<(String, RTCIceCandidateInit)>(64);
    let (stopped_tx, stopped_rx) = async_channel::unbounded::<(String, u64)>();

    let state = Arc::new(AppState {
        offer_tx,
        candidate_tx,
    });

    let addr: SocketAddr = "127.0.0.1:8080".parse()?;
    info!("Signaling server on http://{addr} — open it in several tabs and connect them all");

    {
        let server = Server::try_bind(&addr)?;
        let state = state.clone();
        runtime.spawn(Box::pin(async move {
            let make_svc = make_service_fn(move |_| {
                let state = state.clone();
                async move {
                    Ok::<_, hyper::Error>(service_fn(move |req| handle_request(req, state.clone())))
                }
            });
            if let Err(e) = server.serve(make_svc).await {
                error!("HTTP server error: {e}");
            }
        }));
    }

    // Every peer connection is built on the same mux. Candidates are routed by the client
    // supplied session ID, so concurrent sessions cannot steal each other's candidates.
    let mut peers: HashMap<String, Session> = HashMap::new();
    let mut pending_candidates = PendingCandidates::new();
    let mut cleanup = runtime.interval(Duration::from_secs(1));
    let mut next_generation = 0u64;

    loop {
        futures::select! {
            _ = ctrlc_rx.recv().fuse() => break,

            msg = offer_rx.recv().fuse() => {
                let Some((id, offer, response_tx)) = msg else { break };

                if peers.contains_key(&id) {
                    let _ = response_tx.try_send(Err("session ID already exists".to_owned()));
                    continue;
                }

                let generation = next_generation;
                next_generation += 1;
                let (gather_tx, mut gather_rx) = channel::<()>(1);
                let watchdog = Arc::new(DisconnectWatchdog::default());
                let handler = Arc::new(Handler {
                    id: id.clone(),
                    generation,
                    stopped_tx: stopped_tx.clone(),
                    watchdog: watchdog.clone(),
                    gather_complete_tx: gather_tx,
                    runtime: runtime.clone(),
                });

                let result = async {
                    let builder = PeerConnectionBuilder::new()
                        .with_handler(handler)
                        .with_runtime(runtime.clone());
                    let pc = configure(builder).build().await?;
                    let result = async {
                        pc.set_remote_description(offer).await?;
                        let answer = pc.create_answer(None).await?;
                        pc.set_local_description(answer).await?;
                        let _ = timeout(Duration::from_secs(5), gather_rx.recv()).await;
                        pc.local_description()
                            .await
                            .ok_or_else(|| anyhow::anyhow!("no local description"))
                    }
                    .await;
                    match result {
                        Ok(answer) => Ok::<(Arc<dyn PeerConnection>, RTCSessionDescription), anyhow::Error>((Arc::new(pc), answer)),
                        Err(e) => {
                            if let Err(close_error) = pc.close().await {
                                error!("[session {id}] failed to close peer after setup error: {close_error}");
                            }
                            Err(e)
                        }
                    }
                }
                .await;

                match result {
                    Ok((pc, answer)) => {
                        info!("[session {id}] answered; {} session(s) on {endpoint}", peers.len() + 1);
                        peers.insert(id.clone(), Session { generation, pc: pc.clone(), watchdog });
                        prune_pending(&mut pending_candidates, Instant::now());
                        if let Some(candidates) = pending_candidates.remove(&id) {
                            for (_, candidate) in candidates {
                                if let Err(e) = pc.add_ice_candidate(candidate).await {
                                    error!("[session {id}] failed to add pending ICE candidate: {e}");
                                }
                            }
                        }
                        response_tx.try_send(Ok(answer)).ok();
                    }
                    Err(e) => {
                        error!("[ses
```

### Core Architecture Module: `examples/custom-runtime/custom-runtime.rs`
```
//! A third-party async runtime plugged into `webrtc`.
//!
//! This example implements [`webrtc::runtime::Runtime`] over `async-executor` +
//! `async-io` — neither tokio nor smol — to demonstrate that the runtime abstraction is
//! genuinely pluggable. It is the acceptance test for that design:
//!
//! ```text
//! cargo run --no-default-features --example custom-runtime
//! ```
//!
//! Building with **neither** `runtime-tokio` nor `runtime-smol` proves nothing in the
//! library is hard-wired to a built-in runtime. All that is required is:
//!
//! * one `impl Runtime` (8 methods), plus
//! * the three socket traits, then
//! * `PeerConnectionBuilder::with_runtime(Arc::new(MyRuntime::new()))`
//!
//! No `#[cfg]` edits, no fork, and no changes to library internals. Because the runtime is
//! injected per connection, a process can run some connections on this runtime and others
//! on a different one.
//!
//! With `--answer`, the example then answers a base64 offer read from stdin with a peer
//! connection on the custom runtime, prints its base64 answer, and echoes every data channel
//! message back until the remote peer closes the connection. The connection needs a crypto
//! provider, so this mode needs one of the `crypto-*` features (the default build has one).
//! `--dtls dtls12|dtls13|both` sets the versions of DTLS to allow, both by default.

mod my_runtime;

use clap::Parser;
use std::sync::Arc;
use std::time::Duration;
use webrtc::data_channel::{DataChannel, DataChannelEvent};
use webrtc::peer_connection::{
    PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler, RTCIceGatheringState,
    RTCPeerConnectionState, RTCSessionDescription, SettingEngineBuilder,
};
use webrtc::runtime::{Runtime, Sender, channel};

// ── Answering a remote peer ───────────────────────────────────────────────────

struct EchoHandler {
    runtime: Arc<dyn Runtime>,
    gather_tx: Sender<()>,
    done_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for EchoHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("peer connection state: {state}");
        if matches!(
            state,
            RTCPeerConnectionState::Failed | RTCPeerConnectionState::Closed
        ) {
            let _ = self.done_tx.try_send(());
        }
    }

    async fn on_data_channel(&self, dc: Arc<dyn DataChannel>) {
        let name = self.runtime.name();
        // Echo on the custom runtime, like everything else this connection does.
        self.runtime.spawn(Box::pin(async move {
            let label = dc.label().await.unwrap_or_default();
            while let Some(event) = dc.poll().await {
                match event {
                    DataChannelEvent::OnOpen => {
                        println!("data channel '{label}' open on {name}");
                    }
                    DataChannelEvent::OnMessage(msg) => {
                        let text = String::from_utf8_lossy(&msg.data).into_owned();
                        println!("data channel '{label}' got '{text}'");
                        let echo = format!("echo from {name}: {text}");
                        if let Err(err) = dc.send_text(&echo).await {
                            println!("data channel '{label}' echo failed: {err}");
                        }
                    }
                    DataChannelEvent::OnClose => break,
                    _ => {}
                }
            }
            println!("data channel '{label}' closed");
        }));
    }
}

/// Answer the offer on stdin with a peer connection on `runtime`, and run until it ends.
async fn answer(runtime: Arc<dyn Runtime>, dtls: signal::DtlsVersions) -> anyhow::Result<()> {
    let (gather_tx, mut gather_rx) = channel::<()>(1);
    let (done_tx, mut done_rx) = channel::<()>(1);
    let pc = PeerConnectionBuilder::new()
        .with_setting_engine(
            SettingEngineBuilder::new()
                .with_dtls_version_range(dtls.min_version(), dtls.max_version())
                .build(),
        )
        .with_handler(Arc::new(EchoHandler {
            runtime: runtime.clone(),
            gather_tx,
            done_tx,
        }))
        .with_runtime(runtime)
        .with_udp_addrs(vec!["0.0.0.0:0".to_string()])
        .build()
        .await?;

    let line = signal::must_read_stdin()?;
    let offer: RTCSessionDescription = serde_json::from_str(&signal::decode(&line)?)?;
    pc.set_remote_description(offer).await?;
    let answer = pc.create_answer(None).await?;
    pc.set_local_description(answer).await?;
    gather_rx.recv().await;
    let local = pc
        .local_description()
        .await
        .ok_or_else(|| anyhow::anyhow!("no local description"))?;
    println!("{}", signal::encode(&serde_json::to_string(&local)?));

    done_rx.recv().await;
    pc.close().await?;
    println!("answer done");
    Ok(())
}

// ── Demonstration ─────────────────────────────────────────────────────────────

#[derive(Parser)]
#[command(name = "custom-runtime")]
#[command(about = "A third-party async runtime plugged into webrtc")]
struct Cli {
    /// Answer an offer from stdin on the custom runtime.
    #[arg(long)]
    answer: bool,
    /// The versions of DTLS to allow.
    #[arg(long, value_enum, default_value_t)]
    dtls: signal::DtlsVersions,
}

fn main() {
    let cli = Cli::parse();
    env_logger::init();

    let runtime: Arc<dyn Runtime> = Arc::new(my_runtime::MyRuntime::new());
    println!("running on a custom runtime: {}", runtime.name());

    // Every capability the WebRTC stack needs now comes from `runtime`.
    runtime.block_on(Box::pin(async {
        // Timers.
        let started = std::time::Instant::now();
        runtime.sleep(Duration::from_millis(50)).await;
        println!("sleep(50ms) took {:?}", started.elapsed());

        // Repeating timer.
        let mut ticker = runtime.interval(Duration::from_millis(20));
        for n in 0..3 {
            ticker.tick().await;
            println!("tick {n}");
        }

        // Timeout, derived generically from `Runtime::sleep`.
        let timed_out = webrtc::runtime::timeout(
            &*runtime,
            Duration::from_millis(30),
            std::future::pending::<()>(),
        )
        .await;
        println!("timeout on a pending future => {timed_out:?}");

        // Task spawning.
        let (tx, rx) = async_channel::bounded::<&str>(1);
        let handle = runtime.spawn(Box::pin(async move {
            let _ = tx.send("hello from a spawned task").await;
        }));
        println!("{}", rx.recv().await.expect("task sent a value"));
        drop(handle);

        // UDP round-trip through the custom socket wrapper. Binding can be denied by a
        // sandbox, so treat failure as "skipped" rather than aborting the demo.
        match (
            std::net::UdpSocket::bind("127.0.0.1:0"),
            std::net::UdpSocket::bind("127.0.0.1:0"),
        ) {
            (Ok(sa), Ok(sb)) => {
                let a = runtime.wrap_udp_socket(sa).expect("wrap a");
                let b = runtime.wrap_udp_socket(sb).expect("wrap b");
                let b_addr = b.local_addr().expect("b addr");

                a.send_to(b"ping", b_addr).await.expect("send");
                let mut buf = [0u8; 16];
                let (n, from) = b.recv_from(&mut buf).await.expect("recv");
                println!(
                    "udp: received {:?} from {from}",
                    std::str::from_utf8(&buf[..n]).unwrap_or("<invalid utf8>")
                );
            }
            _ => println!("udp: skipped (socket binding not permitted in this environment)"),
        }

        // DNS.
        match runtime.resolve_host("localhost:3478").await {
            Ok(addrs) => println!("resolved localhost:3478 -> {addrs:?}"),
            Err(err) => println!("resolve failed (may be sandboxed): {err}"),
        }
    }));

    println!(
        "\nAll runtime capabilities exercised without tokio or smol.\n\
         To use it for a connection:\n\
         \n    PeerConnectionBuilder::new()\n\
         \x20       .with_runtime(runtime.clone())\n\
         \x20       .with_udp_addrs(vec![\"0.0.0.0:0\"])\n\
         \x20       .build()\n\
         \x20       .await?;\n"
    );

    if cli.answer {
        let rt = runtime.clone();
        runtime.block_on(Box::pin(async move {
            if let Err(err) = answer(rt, cli.dtls).await {
                eprintln!("answer failed: {err}");
                std::process::exit(1);
            }
        }));
    }
}

```

### Core Architecture Module: `examples/custom-runtime/my_runtime.rs`
```
//! A third-party async runtime for `webrtc`, over `async-executor` + `async-io`.
//!
//! Implements [`webrtc::runtime::Runtime`] using neither Tokio nor smol, demonstrating that
//! the runtime abstraction is genuinely pluggable: supply this type to
//! `PeerConnectionBuilder::with_runtime` and the whole stack — timers, task spawning,
//! sockets, DNS — runs on it.
//!
//! Kept in its own module so it has a single definition shared by two consumers:
//!
//! * `custom-runtime.rs`, the runnable example, and
//! * `tests/custom_runtime_interop.rs`, which drives a real peer connection on it alongside
//!   a second connection on the built-in runtime.

use std::io;
use std::net::SocketAddr;
use std::pin::Pin;
use std::sync::Arc;
use std::time::Duration;

use futures::Future;
use std::io::IoSliceMut;
use std::task::{Context, Poll};
use webrtc::runtime::{
    AsyncInterval, AsyncTcpListener, AsyncTcpStream, AsyncUdpSocket, JoinHandle, RecvMeta, Runtime,
    Transmit,
};

// ── The runtime ───────────────────────────────────────────────────────────────

/// A minimal runtime over `async-executor` (task scheduling) and `async-io` (reactor).
#[derive(Debug)]
pub struct MyRuntime {
    executor: Arc<async_executor::Executor<'static>>,
}

impl MyRuntime {
    pub fn new() -> Self {
        let executor = Arc::new(async_executor::Executor::new());

        // Drive the executor on a small pool of threads. `async-io` runs its own reactor
        // thread on demand, so timers and socket readiness work without further setup.
        for i in 0..2 {
            let ex = Arc::clone(&executor);
            std::thread::Builder::new()
                .name(format!("my-rt-{i}"))
                .spawn(move || {
                    futures_lite::future::block_on(ex.run(std::future::pending::<()>()));
                })
                .expect("failed to spawn executor thread");
        }

        Self { executor }
    }
}

/// Handle wrapping an `async-task` so it can be aborted or polled for completion.
struct MyJoinHandle {
    task: std::sync::Mutex<Option<async_executor::Task<()>>>,
}

/// `async_executor::Task` cancels on drop, but `JoinHandle` requires drop to *detach*.
/// Omitting this is the classic way to make a custom runtime silently kill its own drivers.
impl Drop for MyJoinHandle {
    fn drop(&mut self) {
        self.detach();
    }
}

impl JoinHandle for MyJoinHandle {
    fn detach(&self) {
        if let Some(task) = self.task.lock().unwrap().take() {
            task.detach();
        }
    }

    fn abort(&self) {
        // Dropping an `async-executor` Task cancels it at its next await point.
        self.task.lock().unwrap().take();
    }

    fn is_finished(&self) -> bool {
        self.task
            .lock()
            .unwrap()
            .as_ref()
            .is_none_or(|t| t.is_finished())
    }
}

impl Runtime for MyRuntime {
    fn spawn(&self, future: Pin<Box<dyn Future<Output = ()> + Send>>) -> Box<dyn JoinHandle> {
        let task = self.executor.spawn(future);
        Box::new(MyJoinHandle {
            task: std::sync::Mutex::new(Some(task)),
        })
    }

    fn wrap_udp_socket(&self, socket: std::net::UdpSocket) -> io::Result<Arc<dyn AsyncUdpSocket>> {
        socket.set_nonblocking(true)?;
        Ok(Arc::new(MyUdpSocket {
            io: async_io::Async::new(socket)?,
        }))
    }

    fn wrap_tcp_listener(
        &self,
        listener: std::net::TcpListener,
    ) -> io::Result<Arc<dyn AsyncTcpListener>> {
        listener.set_nonblocking(true)?;
        Ok(Arc::new(MyTcpListener {
            io: async_io::Async::new(listener)?,
        }))
    }

    fn connect_tcp<'a>(
        &'a self,
        remote_addr: SocketAddr,
    ) -> Pin<Box<dyn Future<Output = io::Result<Arc<dyn AsyncTcpStream>>> + Send + 'a>> {
        Box::pin(async move {
            let stream = async_io::Async::<std::net::TcpStream>::connect(remote_addr).await?;
            let local_addr = stream.get_ref().local_addr()?;
            let peer_addr = stream.get_ref().peer_addr()?;
            Ok(Arc::new(MyTcpStream {
                io: stream,
                local_addr,
                peer_addr,
            }) as Arc<dyn AsyncTcpStream>)
        })
    }

    fn resolve_host<'a>(
        &'a self,
        host: &'a str,
    ) -> Pin<Box<dyn Future<Output = io::Result<Vec<SocketAddr>>> + Send + 'a>> {
        // `std`'s resolver blocks, so run it off the executor threads.
        let host = host.to_owned();
        Box::pin(async move {
            blocking_task(move || {
                use std::net::ToSocketAddrs;
                host.to_socket_addrs().map(|it| it.collect::<Vec<_>>())
            })
            .await
        })
    }

    fn sleep(&self, duration: Duration) -> Pin<Box<dyn Future<Output = ()> + Send + 'static>> {
        Box::pin(async move {
            async_io::Timer::after(duration).await;
        })
    }

    fn interval(&self, period: Duration) -> Box<dyn AsyncInterval> {
        Box::new(MyInterval {
            period,
            first: true,
        })
    }

    fn block_on(&self, future: Pin<Box<dyn Future<Output = ()> + '_>>) {
        futures_lite::future::block_on(future);
    }

    fn name(&self) -> &'static str {
        "my-runtime"
    }
}

/// Run a blocking closure on its own thread and await the result.
async fn blocking_task<T, F>(f: F) -> T
where
    F: FnOnce() -> T + Send + 'static,
    T: Send + 'static,
{
    let (tx, rx) = async_channel::bounded(1);
    std::thread::spawn(move || {
        let _ = tx.send_blocking(f());
    });
    rx.recv().await.expect("blocking task panicked")
}

/// Repeating timer. The first tick fires immediately, matching the built-in runtimes.
struct MyInterval {
    period: Duration,
    first: bool,
}

impl AsyncInterval for MyInterval {
    fn tick(&mut self) -> Pin<Box<dyn Future<Output = ()> + Send + '_>> {
        if self.first {
            self.first = false;
            return Box::pin(std::future::ready(()));
        }
        let period = self.period;
        Box::pin(async move {
            async_io::Timer::after(period).await;
        })
    }
}

// ── Sockets ───────────────────────────────────────────────────────────────────

#[derive(Debug)]
struct MyUdpSocket {
    io: async_io::Async<std::net::UdpSocket>,
}

impl AsyncUdpSocket for MyUdpSocket {
    fn local_addr(&self) -> io::Result<SocketAddr> {
        self.io.get_ref().local_addr()
    }

    fn poll_send(&self, cx: &mut Context<'_>, transmit: &Transmit<'_>) -> Poll<io::Result<usize>> {
        // No GSO here: `max_gso_segments` stays at its default of 1, so the caller never
        // hands us a multi-segment buffer, and ECN marking is not applied. A production
        // runtime would batch via `webrtc::runtime::UdpSocketState`, handing it the whole
        // `Transmit`.
        debug_assert!(
            transmit
                .segment_size
                .is_none_or(|seg| seg >= transmit.contents.len())
        );
        loop {
            match self.io.poll_writable(cx) {
                Poll::Pending => return Poll::Pending,
                Poll::Ready(Err(e)) => return Poll::Ready(Err(e)),
                Poll::Ready(Ok(())) => {}
            }
            match self
                .io
                .get_ref()
                .send_to(transmit.contents, transmit.destination)
            {
                Err(ref e) if e.kind() == io::ErrorKind::WouldBlock => continue,
                other => return Poll::Ready(other),
            }
        }
    }

    fn poll_recv(
        &self,
        cx: &mut Context<'_>,
        bufs: &mut [IoSliceMut<'_>],
        meta: &mut [RecvMeta],
    ) -> Poll<io::Result<usize>> {
        // The minimal shape the trait allows: fill one buffer per call and return `Ok(1)`,
        // as a platform without `recvmmsg` would. A production runtime would hand `bufs`
        // and `meta` straight to `UdpSocketState::recv`, which fills up to `BATCH_SIZE` of
        // them in one syscall.
        loop {
            match self.io.poll_readable(cx) {
                Poll::Pending => return Poll::Pending,
                Poll::Ready(Err(e)) => return Poll::Ready(Err(e)),
                Poll::Ready(Ok(())) => {}
            }
            match self.io.get_ref().recv_from(&mut bufs[0]) {
                Err(ref e) if e.kind() == io::ErrorKind::WouldBlock => continue,
                Err(e) => return Poll::Ready(Err(e)),
                // No GRO: exactly one datagram, so `stride == len`. `RecvMeta` is
                // `#[non_exhaustive]`, so assign fields rather than using a literal.
                Ok((len, peer_addr)) => {
                    meta[0] = RecvMeta::default();
                    meta[0].len = len;
                    meta[0].stride = len.max(1);
                    meta[0].addr = peer_addr;
                    return Poll::Ready(Ok(1));
                }
            }
        }
    }
}

#[derive(Debug)]
struct MyTcpListener {
    io: async_io::Async<std::net::TcpListener>,
}

impl AsyncTcpListener for MyTcpListener {
    fn accept<'a>(
        &'a self,
    ) -> Pin<Box<dyn Future<Output = io::Result<(Arc<dyn AsyncTcpStream>, SocketAddr)>> + Send + 'a>>
    {
        Box::pin(async move {
            let (stream, peer_addr) = self.io.accept().await?;
            let local_addr = stream.get_ref().local_addr()?;
            Ok((
                Arc::new(MyTcpStream {
                    io: stream,
                    local_addr,
                    peer_addr,
                }) as Arc<dyn AsyncTcpStream>,
                peer_addr,
            ))
        })
    }

    fn local_addr(&self) -> io::Result<SocketAddr> {
        self.io.get_ref().local_addr()
    }
}

#[derive(Debug)]
struct MyTcpStream {
    io: async_io::Async<std::net::TcpStream>,
    local_addr: SocketAddr,
    peer_addr: SocketAddr,
}

impl AsyncTcpStream for MyTcpStream {
    fn read<'a, 'b>(
        &'a self,
        buf: &'b mut [u8]
```

### Core Architecture Module: `examples/data-channels-close/data-channels-close.rs`
```
use clap::Parser;
use env_logger::Target;
use futures::FutureExt;
use std::fs::OpenOptions;
use std::sync::Arc;
use std::time::Duration;
use std::{fs, io::Write, str::FromStr};
use webrtc::data_channel::{DataChannel, DataChannelEvent};
use webrtc::error::Result;
use webrtc::peer_connection::{
    MediaEngine, PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler,
    RTCConfigurationBuilder, RTCIceGatheringState, RTCIceServer, RTCPeerConnectionState,
    RTCSessionDescription, Registry, SettingEngineBuilder, register_default_interceptors,
};
use webrtc::runtime::{Notify, Runtime, Sender, channel};

#[path = "../common/mod.rs"]
mod common;
use common::{block_on, runtime, sleep};

#[derive(Parser)]
#[command(name = "data-channels")]
#[command(author = "Rusty Rain <y@liu.mx>")]
#[command(version = "0.0.0")]
#[command(about = "An example of Data-Channels", long_about = None)]
struct Cli {
    #[arg(short, long)]
    debug: bool,
    #[arg(short, long, default_value_t = format!("INFO"))]
    log_level: String,
    #[arg(short, long, default_value_t = format!(""))]
    input_sdp_file: String,
    #[arg(short, long, default_value_t = format!(""))]
    output_log_file: String,
    #[arg(long, default_value_t = format!("0.0.0.0"))]
    host: String,
    #[arg(long, default_value_t = 0)]
    port: u16,
    /// The versions of DTLS to allow.
    #[arg(long, value_enum, default_value_t)]
    dtls: signal::DtlsVersions,
}

#[derive(Clone)]
struct TestHandler {
    runtime: Arc<dyn Runtime>,
    gather_complete_tx: Sender<()>,
    done_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for TestHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        println!("ICE gathering state: {:?}", state);
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("Peer Connection State has changed: {state}");
        if state == RTCPeerConnectionState::Failed {
            println!("Peer Connection has gone to failed exiting");
            let _ = self.done_tx.try_send(());
        }
    }

    async fn on_data_channel(&self, data_channel: Arc<dyn DataChannel>) {
        let runtime = self.runtime.clone();
        let pc_done_tx = self.done_tx.clone();
        self.runtime.spawn(Box::pin(async move {
            let label = match data_channel.label().await {
                Ok(l) => l,
                Err(e) => {
                    eprintln!("Failed to get data channel label: {e}");
                    return;
                }
            };
            let id = data_channel.id();
            println!("New DataChannel {label} {id:?}");

            let done = Notify::new();
            while let Some(event) = data_channel.poll().await {
                match event {
                    DataChannelEvent::OnOpen => {
                        println!("Data channel '{label}'-'{id:?}' open. Random messages will now be sent to any connected DataChannels every 5 seconds");
                        let data_channel = data_channel.clone();
                        let done_rx = done.clone();
                        runtime.spawn(Box::pin(async move {
                            let id2 = data_channel.id();
                            let mut result = Result::<()>::Ok(());
                            let mut close_after = 5;
                            while result.is_ok() {
                                let timeout = sleep(Duration::from_secs(5));
                                futures::pin_mut!(timeout);

                                futures::select! {
                                    _ = done_rx.notified().fuse() => {
                                        break;
                                    }
                                    _ = timeout.fuse() =>{
                                        let message = webrtc::rtc::shared::util::math_rand_alpha(15);
                                        println!("Sending '{message}' - {close_after}/5");
                                        result = data_channel.send_text(message.as_str()).await;

                                        close_after-=1;
                                        if close_after <= 0 {
                                            println!("Sent times out. Closing data channel '{id2:?}'.");
                                            let _ = data_channel.close().await;
                                            break;
                                        }
                                    }
                                }
                            }
                        }));
                    }
                    DataChannelEvent::OnClose => {
                        println!("Data channel '{label}'-'{id:?}' closed.");
                        done.notify_waiters();
                        let _ = pc_done_tx.try_send(());
                        break;
                    }
                    DataChannelEvent::OnMessage(msg) => {
                        let msg_str = String::from_utf8(msg.data.to_vec()).unwrap();
                        println!("Message from DataChannel '{label}': '{msg_str}'");
                    }
                    _ => {}
                }
            }
        }));
    }
}

fn main() -> anyhow::Result<()> {
    block_on(async_main())
}

async fn async_main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    let host = cli.host;
    let port = cli.port;
    let input_sdp_file = cli.input_sdp_file;
    let output_log_file = cli.output_log_file;
    let log_level = log::LevelFilter::from_str(&cli.log_level)?;
    if cli.debug {
        env_logger::Builder::new()
            .target(if !output_log_file.is_empty() {
                Target::Pipe(Box::new(
                    OpenOptions::new()
                        .create(true)
                        .write(true)
                        .truncate(true)
                        .open(output_log_file)?,
                ))
            } else {
                Target::Stdout
            })
            .format(|buf, record| {
                writeln!(
                    buf,
                    "{}:{} [{}] {} - {}",
                    record.file().unwrap_or("unknown"),
                    record.line().unwrap_or(0),
                    record.level(),
                    chrono::Local::now().format("%H:%M:%S.%6f"),
                    record.args()
                )
            })
            .filter(None, log_level)
            .init();
    }

    // Everything below is the WebRTC-rs API! Thanks for using it ❤️.

    let (done_tx, mut done_rx) = channel::<()>(1);
    let (gather_complete_tx, mut gather_complete_rx) = channel(1);
    let (ctrlc_tx, mut ctrlc_rx) = channel::<()>(1);
    ctrlc::set_handler(move || {
        let _ = ctrlc_tx.try_send(());
    })?;
    let runtime = runtime();

    let handler = Arc::new(TestHandler {
        runtime: runtime.clone(),
        gather_complete_tx,
        done_tx,
    });

    let mut media_engine = MediaEngine::default();
    media_engine.register_default_codecs()?;

    let registry = Registry::new();
    // Use the default set of Interceptors
    let registry = register_default_interceptors(registry, &mut media_engine)?;

    let config = RTCConfigurationBuilder::new()
        .with_ice_servers(vec![
            RTCIceServer::default().with_urls(vec!["stun:stun.l.google.com:19302".to_string()]),
        ])
        .build();

    let peer_connection = PeerConnectionBuilder::new()
        .with_setting_engine(
            SettingEngineBuilder::new()
                .with_dtls_version_range(cli.dtls.min_version(), cli.dtls.max_version())
                .build(),
        )
        .with_configuration(config)
        .with_media_engine(media_engine)
        .with_interceptor_registry(registry)
        .with_handler(handler)
        .with_runtime(runtime)
        .with_udp_addrs(vec![format!("{host}:{port}")])
        .build()
        .await?;

    // Wait for the offer to be pasted
    let line = if input_sdp_file.is_empty() {
        println!("Please paste offer here:");
        signal::must_read_stdin()?
    } else {
        fs::read_to_string(&input_sdp_file)?
    };
    let desc_data = signal::decode(line.as_str())?;
    let offer = serde_json::from_str::<RTCSessionDescription>(&desc_data)?;
    println!("offer: {}", offer);

    // Set the remote SessionDescription
    peer_connection.set_remote_description(offer).await?;

    // Create an answer
    let answer = peer_connection.create_answer(None).await?;

    // Sets the LocalDescription, and starts our UDP listeners
    peer_connection.set_local_description(answer).await?;

    // Block until ICE Gathering is complete, disabling trickle ICE
    // we do this because we only can exchange one signaling message
    // in a production application you should exchange ICE Candidates via OnICECandidate
    let _ = gather_complete_rx.recv().await;

    // Output the answer in base64 so we can paste it in browser
    if let Some(local_desc) = peer_connection.local_description().await {
        println!("answer: {}", local_desc);
        let json_str = serde_json::to_string(&local_desc)?;
        let b64 = signal::encode(&json_str);
        println!("{b64}");
    } else {
        println!("generate local_description failed!");
    }

    println!("Press ctrl-c to stop");
    futures::select! {
        _ = done_rx.recv().fuse() => {
            println!("received done signal!");
        }
        _ = ctrlc_rx.recv().fuse() => {
            println!("received ctrl-c signal!");
        }
    };

    peer_connection.close().await?;

    Ok(())
}

```

### Core Architecture Module: `examples/data-channels-create/data-channels-create.rs`
```
use clap::Parser;
use env_logger::Target;
use futures::FutureExt;
use std::fs::OpenOptions;
use std::sync::Arc;
use std::time::Duration;
use std::{fs, io::Write, str::FromStr};
use webrtc::data_channel::DataChannelEvent;
use webrtc::error::Result;
use webrtc::peer_connection::{
    MediaEngine, PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler,
    RTCConfigurationBuilder, RTCIceGatheringState, RTCIceServer, RTCPeerConnectionState,
    RTCSessionDescription, Registry, SettingEngineBuilder, register_default_interceptors,
};
use webrtc::runtime::{Sender, channel};

#[path = "../common/mod.rs"]
mod common;
use common::{block_on, runtime, sleep};

#[derive(Parser)]
#[command(name = "data-channels")]
#[command(author = "Rusty Rain <y@liu.mx>")]
#[command(version = "0.0.0")]
#[command(about = "An example of Data-Channels", long_about = None)]
struct Cli {
    #[arg(short, long)]
    debug: bool,
    #[arg(short, long, default_value_t = format!("INFO"))]
    log_level: String,
    #[arg(short, long, default_value_t = format!(""))]
    input_sdp_file: String,
    #[arg(short, long, default_value_t = format!(""))]
    output_log_file: String,
    #[arg(long, default_value_t = format!("0.0.0.0"))]
    host: String,
    #[arg(long, default_value_t = 0)]
    port: u16,
    /// The versions of DTLS to allow.
    #[arg(long, value_enum, default_value_t)]
    dtls: signal::DtlsVersions,
}

#[derive(Clone)]
struct TestHandler {
    gather_complete_tx: Sender<()>,
    done_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for TestHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        println!("ICE gathering state: {:?}", state);
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("Peer Connection State has changed: {state}");
        if state == RTCPeerConnectionState::Failed {
            println!("Peer Connection has gone to failed exiting");
            let _ = self.done_tx.try_send(());
        }
    }
}

fn main() -> anyhow::Result<()> {
    block_on(async_main())
}

async fn async_main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    let host = cli.host;
    let port = cli.port;
    let input_sdp_file = cli.input_sdp_file;
    let output_log_file = cli.output_log_file;
    let log_level = log::LevelFilter::from_str(&cli.log_level)?;
    if cli.debug {
        env_logger::Builder::new()
            .target(if !output_log_file.is_empty() {
                Target::Pipe(Box::new(
                    OpenOptions::new()
                        .create(true)
                        .write(true)
                        .truncate(true)
                        .open(output_log_file)?,
                ))
            } else {
                Target::Stdout
            })
            .format(|buf, record| {
                writeln!(
                    buf,
                    "{}:{} [{}] {} - {}",
                    record.file().unwrap_or("unknown"),
                    record.line().unwrap_or(0),
                    record.level(),
                    chrono::Local::now().format("%H:%M:%S.%6f"),
                    record.args()
                )
            })
            .filter(None, log_level)
            .init();
    }

    // Everything below is the WebRTC-rs API! Thanks for using it ❤️.

    let (done_tx, mut done_rx) = channel::<()>(1);
    let (gather_complete_tx, mut gather_complete_rx) = channel(1);
    let (ctrlc_tx, mut ctrlc_rx) = channel::<()>(1);
    ctrlc::set_handler(move || {
        let _ = ctrlc_tx.try_send(());
    })?;
    let runtime = runtime();

    let handler = Arc::new(TestHandler {
        gather_complete_tx,
        done_tx,
    });

    let mut media_engine = MediaEngine::default();
    media_engine.register_default_codecs()?;

    let registry = Registry::new();
    // Use the default set of Interceptors
    let registry = register_default_interceptors(registry, &mut media_engine)?;

    let config = RTCConfigurationBuilder::new()
        .with_ice_servers(vec![
            RTCIceServer::default().with_urls(vec!["stun:stun.l.google.com:19302".to_string()]),
        ])
        .build();

    let peer_connection = PeerConnectionBuilder::new()
        .with_setting_engine(
            SettingEngineBuilder::new()
                .with_dtls_version_range(cli.dtls.min_version(), cli.dtls.max_version())
                .build(),
        )
        .with_configuration(config)
        .with_media_engine(media_engine)
        .with_interceptor_registry(registry)
        .with_handler(handler)
        .with_runtime(runtime.clone())
        .with_udp_addrs(vec![format!("{host}:{port}")])
        .build()
        .await?;

    // Create a datachannel with label 'data'
    let data_channel = peer_connection.create_data_channel("data", None).await?;

    let runtime_clone = runtime.clone();
    runtime.spawn(Box::pin(async move {
        let label = match data_channel.label().await {
            Ok(l) => l,
            Err(e) => {
                eprintln!("Failed to get data channel label: {e}");
                return;
            }
        };
        let id = data_channel.id();

        while let Some(event) = data_channel.poll().await {
            match event {
                DataChannelEvent::OnOpen => {
                    println!("Data channel '{label}'-'{id:?}' open. Random messages will now be sent to any connected DataChannels every 5 seconds");

                    let data_channel = data_channel.clone();
                    runtime_clone.spawn(Box::pin(async move {
                        let mut result = Result::<()>::Ok(());
                        while result.is_ok() {
                            let timeout = sleep(Duration::from_secs(5));
                            futures::pin_mut!(timeout);

                            futures::select! {
                                    _ = timeout.fuse() =>{
                                        let message = webrtc::rtc::shared::util::math_rand_alpha(15);
                                        println!("Sending '{message}'");
                                        result = data_channel.send_text(message.as_str()).await;
                                    }
                                }
                        }
                    }));
                }
                DataChannelEvent::OnClose => {
                    println!("Data channel {id:?} is closed");
                    break;
                }
                DataChannelEvent::OnMessage(msg) => {
                    let msg_str = String::from_utf8(msg.data.to_vec()).unwrap();
                    println!("Message from DataChannel '{label}': '{msg_str}'");
                }
                _ => {}
            }
        }
    }));

    // Create an offer to send to the browser
    let offer = peer_connection.create_offer(None).await?;

    // Sets the LocalDescription, and starts our UDP listeners
    peer_connection.set_local_description(offer).await?;

    // Block until ICE Gathering is complete, disabling trickle ICE
    // we do this because we only can exchange one signaling message
    // in a production application you should exchange ICE Candidates via OnICECandidate
    let _ = gather_complete_rx.recv().await;

    // Output the answer in base64 so we can paste it in browser
    if let Some(local_desc) = peer_connection.local_description().await {
        println!("offer: {}", local_desc);
        let json_str = serde_json::to_string(&local_desc)?;
        let b64 = signal::encode(&json_str);
        println!("{b64}");
    } else {
        println!("generate local_description failed!");
    }

    // Wait for the answer to be pasted
    let line = if input_sdp_file.is_empty() {
        println!("Please paste offer here:");
        signal::must_read_stdin()?
    } else {
        fs::read_to_string(&input_sdp_file)?
    };
    let desc_data = signal::decode(line.as_str())?;
    let answer = serde_json::from_str::<RTCSessionDescription>(&desc_data)?;
    println!("answer: {}", answer);
    // Apply the answer as the remote description
    peer_connection.set_remote_description(answer).await?;

    println!("Press ctrl-c to stop");
    futures::select! {
        _ = done_rx.recv().fuse() => {
            println!("received done signal!");
        }
        _ = ctrlc_rx.recv().fuse() => {
            println!("received ctrl-c signal!");
        }
    }

    peer_connection.close().await?;

    Ok(())
}

```

### Core Architecture Module: `examples/data-channels-flow-control-multi/data-channels-flow-control-multi.rs`
```
//! Multi-pair data-channel flow-control bench for a single-`poop` N-connection run.
//!
//! Spawns `FLOW_PAIRS` in-process connection pairs, each running the unordered/no-retransmit,
//! 1 KB / 512 KB-1 MB-watermark, `bufferedAmount`-flow-controlled transfer of the stock
//! `data-channels-flow-control` example. Each pair skips `FLOW_WARMUP_MB` of ramp, then
//! measures per-interval steady-state throughput over `FLOW_STOP_MB`; once every pair has
//! finished its measured window the process prints an aggregate `FINAL` line and exits.
//! Fixed work per run ⇒ a clean `poop` command:
//!
//!   FLOW_PAIRS=10 FLOW_WARMUP_MB=64 FLOW_STOP_MB=128 FLOW_DEDICATED_REACTOR=1 \
//!     poop ./multi-master ./multi-backpressure ./pion-multi
//!
//! Uses ONLY public APIs, so the same source builds on upstream master and on the
//! send-back-pressure branch (no `outstanding_bytes()` dependency).
//!
//! `FLOW_ROLE=requester` or `FLOW_ROLE=responder` runs only that side of every pair, so a remote
//! peer such as a browser takes the other. Each pair's SDP is exchanged as one base64 line: the
//! requester prints an offer and reads an answer, the responder reads an offer and prints an
//! answer. A requester runs until the remote peer closes every channel.
//!
//! `--dtls dtls12|dtls13|both` sets the versions of DTLS to allow, both by default.

use bytes::BytesMut;
use clap::Parser;
use futures::FutureExt;
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, Ordering};
use std::time::Instant;
use webrtc::data_channel::{DataChannel, DataChannelEvent, RTCDataChannelInit};
use webrtc::peer_connection::{
    MediaEngine, RTCConfigurationBuilder, RTCIceGatheringState, Registry,
    register_default_interceptors,
};
use webrtc::peer_connection::{
    PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler, RTCSessionDescription,
    SettingEngineBuilder,
};
use webrtc::runtime::{Runtime, Sender, channel};

#[path = "../common/mod.rs"]
mod common;
use common::block_on;
use common::runtime;

const BUFFERED_LOW: u32 = 512 * 1024; // 512 KB
const BUFFERED_HIGH: u32 = 1024 * 1024; // 1 MB
// Application message size is set at runtime via FLOW_MSG_KB (default 1 KB).

fn env_usize(key: &str, default: usize) -> usize {
    std::env::var(key)
        .ok()
        .and_then(|v| v.parse().ok())
        .unwrap_or(default)
}

#[derive(Clone)]
struct GatherHandler {
    gather_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for GatherHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_tx.try_send(());
        }
    }
}

#[derive(Clone)]
struct ResponderHandler {
    runtime: Arc<dyn Runtime>,
    gather_tx: Sender<()>,
    warmup_bytes: usize,
    stop_bytes: usize,
    stop: Arc<AtomicBool>,
    mbps_tx: Sender<f64>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for ResponderHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_tx.try_send(());
        }
    }

    async fn on_data_channel(&self, dc: Arc<dyn DataChannel>) {
        let warmup = self.warmup_bytes;
        let stop_bytes = self.stop_bytes;
        let stop = self.stop.clone();
        let mbps_tx = self.mbps_tx.clone();
        // Must spawn: returning from on_data_channel unblocks the driver.
        self.runtime.spawn(Box::pin(async move {
            let mut got = 0usize;
            let mut measure_start: Option<Instant> = None;
            let mut measure_start_bytes = 0usize;
            while let Some(event) = dc.poll().await {
                match event {
                    DataChannelEvent::OnMessage(msg) => {
                        got += msg.data.len();
                        // Start the clock once past the warmup threshold.
                        if measure_start.is_none() && got >= warmup {
                            measure_start = Some(Instant::now());
                            measure_start_bytes = got;
                        }
                        if let Some(start) = measure_start
                            && got - measure_start_bytes >= stop_bytes
                        {
                            let secs = start.elapsed().as_secs_f64();
                            let measured = got - measure_start_bytes;
                            let mbps = (measured * 8) as f64 / secs / (1024.0 * 1024.0);
                            let _ = mbps_tx.try_send(mbps);
                            stop.store(true, Ordering::Relaxed);
                            break;
                        }
                    }
                    DataChannelEvent::OnClose | DataChannelEvent::OnError(_) => break,
                    _ => {}
                }
            }
        }));
    }
}

/// Which side of every pair this process runs.
#[derive(Clone, Copy, PartialEq)]
enum Role {
    Both,
    Requester,
    Responder,
}

fn role(var: &str) -> anyhow::Result<Role> {
    match std::env::var(var).as_deref() {
        Err(_) => Ok(Role::Both),
        Ok("requester") => Ok(Role::Requester),
        Ok("responder") => Ok(Role::Responder),
        Ok(other) => anyhow::bail!("{var}={other}: expected requester or responder"),
    }
}

/// Print a local description as one base64 line.
fn print_description(desc: &RTCSessionDescription) -> anyhow::Result<()> {
    println!("{}", signal::encode(&serde_json::to_string(desc)?));
    Ok(())
}

/// Read a base64 remote description from stdin.
fn read_description() -> anyhow::Result<RTCSessionDescription> {
    let line = signal::must_read_stdin()?;
    Ok(serde_json::from_str(&signal::decode(&line)?)?)
}

/// What every pair shares.
#[derive(Clone)]
struct Bench {
    runtime: Arc<dyn Runtime>,
    dedicated: bool,
    dtls: signal::DtlsVersions,
    /// Loopback for in-process pairs; every interface when the other side is remote.
    udp_addr: &'static str,
    warmup_bytes: usize,
    stop_bytes: usize,
    chunk_bytes: usize,
    ordered: bool,
    mbps_tx: Sender<f64>,
    /// One message per send loop when it ends.
    ended_tx: Sender<()>,
}

async fn build_pc(
    bench: &Bench,
    handler: Arc<dyn PeerConnectionEventHandler>,
) -> anyhow::Result<Arc<dyn PeerConnection>> {
    let mut media = MediaEngine::default();
    media.register_default_codecs()?;
    let registry = register_default_interceptors(Registry::new(), &mut media)?;
    let dedicated_reactor_pool_size = if bench.dedicated { 1 } else { 0 };

    let pc = PeerConnectionBuilder::new()
        .with_setting_engine(
            SettingEngineBuilder::new()
                .with_dtls_version_range(bench.dtls.min_version(), bench.dtls.max_version())
                .build(),
        )
        .with_configuration(RTCConfigurationBuilder::new().build())
        .with_media_engine(media)
        .with_interceptor_registry(registry)
        .with_handler(handler)
        .with_runtime(bench.runtime.clone())
        .with_udp_addrs(vec![bench.udp_addr.to_string()])
        .with_dedicated_reactor_pool_size(dedicated_reactor_pool_size)
        .build()
        .await?;
    Ok(Arc::new(pc) as Arc<dyn PeerConnection>)
}

/// Build the requester and spawn its flow-controlled send loop. Returns it with its offer.
async fn start_requester(
    bench: &Bench,
    stop: Arc<AtomicBool>,
) -> anyhow::Result<(Arc<dyn PeerConnection>, RTCSessionDescription)> {
    let (req_gather_tx, mut req_gather_rx) = channel::<()>(1);
    let requester = build_pc(
        bench,
        Arc::new(GatherHandler {
            gather_tx: req_gather_tx,
        }),
    )
    .await?;

    // Default: unordered / no-retransmit (matches the stock data-channels-flow-control
    // example and pion's). FLOW_ORDERED=1 switches to ordered + reliable (no
    // max_retransmits), matching the batch-drain issue-101 comment's harness.
    let dc_init = if bench.ordered {
        RTCDataChannelInit::default().with_ordered(true)
    } else {
        RTCDataChannelInit::default()
            .with_ordered(false)
            .with_max_retransmits(0)
    };
    let dc = requester.create_data_channel("data", Some(dc_init)).await?;
    dc.set_buffered_amount_low_threshold(BUFFERED_LOW).await?;
    dc.set_buffered_amount_high_threshold(BUFFERED_HIGH).await?;

    // Flow-controlled send loop (single-task; mirrors data-channels-flow-control).
    {
        let chunk_bytes = bench.chunk_bytes;
        let ended_tx = bench.ended_tx.clone();
        bench.runtime.spawn(Box::pin(async move {
            let buf = BytesMut::from(vec![0u8; chunk_bytes].as_slice());
            let mut dc_open = false;
            let mut paused = false;
            loop {
                if stop.load(Ordering::Relaxed) {
                    break;
                }
                if dc_open && !paused {
                    futures::select! {
                        maybe_event = dc.poll().fuse() => match maybe_event {
                            Some(DataChannelEvent::OnBufferedAmountHigh) => paused = true,
                            Some(DataChannelEvent::OnBufferedAmountLow) => paused = false,
                            Some(DataChannelEvent::OnClose) | None => break,
                            _ => {}
                        },
                        result = dc.send(buf.clone()).fuse() => { let _ = result; }
                    }
                } else {
                    match dc.poll().await {
                        Some(DataChannelEvent::OnOpen) => dc_open = true,
                        Some(DataChannelEvent::OnBufferedAmountHigh) => paused = true,
                        Some(DataChannelEvent::OnBufferedAmountLow) => paused = false,
                        Some(DataChannelEvent::OnClose) | None => break,
                        _ => {}
                    }
                }
            }
            let _ = ended_tx.tr
```

### Core Architecture Module: `examples/data-channels-flow-control/data-channels-flow-control.rs`
```
//! Data Channels Flow Control Example
//!
//! Demonstrates flow control via `OnBufferedAmountHigh` / `OnBufferedAmountLow` events.
//! Two in-process peer connections are created: a requester that sends data as fast as
//! possible and a responder that measures throughput.
//!
//! When the send buffer exceeds MAX_BUFFERED_AMOUNT the sender pauses; it resumes once
//! the buffer drains below BUFFERED_AMOUNT_LOW_THRESHOLD.
//!
//! `--role requester` or `--role responder` runs only that side and exchanges its SDP as
//! base64 through stdin and stdout, so another peer, such as a browser, takes the other side.

use bytes::BytesMut;
use clap::Parser;
use env_logger::Target;
use futures::FutureExt;
use std::fs::OpenOptions;
use std::io::Write;
use std::str::FromStr;
use std::sync::Arc;
use std::time::{Duration, Instant};
use webrtc::data_channel::{DataChannel, DataChannelEvent, RTCDataChannelInit};
use webrtc::peer_connection::{
    MediaEngine, RTCConfigurationBuilder, RTCIceGatheringState, RTCPeerConnectionState,
    RTCSessionDescription, Registry, register_default_interceptors,
};
use webrtc::peer_connection::{
    PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler, SettingEngineBuilder,
};
use webrtc::runtime::{Receiver, Runtime, Sender, channel};

#[path = "../common/mod.rs"]
mod common;
use common::block_on;
use common::runtime;

// Match pion's data-channels-flow-control example so throughput is comparable:
// pause the sender once ~1 MB is buffered, resume below 512 KB. (The previous
// 100 MB high-water mark let a fast sender flood the SCTP send buffer and starve
// the driver on cooperatively-scheduled runtimes such as smol.)
const BUFFERED_AMOUNT_LOW_THRESHOLD: u32 = 512 * 1024; // 512 KB
const BUFFERED_AMOUNT_HIGH_THRESHOLD: u32 = 1024 * 1024; // 1 MB

// ── Requester handler ────────────────────────────────────────────────────────

#[derive(Clone)]
struct RequesterHandler {
    gather_complete_tx: Sender<()>,
    done_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for RequesterHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("[requester] Connection state: {state}");
        if state == RTCPeerConnectionState::Failed {
            let _ = self.done_tx.try_send(());
        }
    }
}

// ── Responder handler ────────────────────────────────────────────────────────

#[derive(Clone)]
struct ResponderHandler {
    runtime: Arc<dyn Runtime>,
    gather_complete_tx: Sender<()>,
    done_tx: Sender<()>,
}

#[async_trait::async_trait]
impl PeerConnectionEventHandler for ResponderHandler {
    async fn on_ice_gathering_state_change(&self, state: RTCIceGatheringState) {
        if state == RTCIceGatheringState::Complete {
            let _ = self.gather_complete_tx.try_send(());
        }
    }

    async fn on_connection_state_change(&self, state: RTCPeerConnectionState) {
        println!("[responder] Connection state: {state}");
        if state == RTCPeerConnectionState::Failed {
            let _ = self.done_tx.try_send(());
        }
    }

    async fn on_data_channel(&self, data_channel: Arc<dyn DataChannel>) {
        let done_tx = self.done_tx.clone();
        // Must spawn: returning from on_data_channel unblocks the driver;
        // awaiting poll() here would stall it.
        self.runtime.spawn(Box::pin(async move {
            // ── perf harness (env-controlled, off by default) ─────────────────
            // FLOW_WARMUP_MB: don't start the clock until N MB have arrived (skip ramp).
            // FLOW_STOP_MB:   after N measured MB, print a FINAL line and exit so
            //                 `perf stat` gets a clean, deterministic, bounded run.
            let warmup_bytes = std::env::var("FLOW_WARMUP_MB")
                .ok()
                .and_then(|v| v.parse::<usize>().ok())
                .map(|mb| mb * 1024 * 1024);
            let stop_bytes = std::env::var("FLOW_STOP_MB")
                .ok()
                .and_then(|v| v.parse::<usize>().ok())
                .map(|mb| mb * 1024 * 1024);
            let mut measure_start: Option<Instant> = None;
            let mut measure_start_bytes: usize = 0;
            // ──────────────────────────────────────────────────────────────────

            let mut total_bytes: usize = 0;
            let mut last_bytes: usize = 0;
            let mut period_start = Instant::now();

            while let Some(event) = data_channel.poll().await {
                match event {
                    DataChannelEvent::OnOpen => {
                        println!("[responder] Data channel open — measuring throughput...");
                        period_start = Instant::now();
                    }
                    DataChannelEvent::OnMessage(msg) => {
                        total_bytes += msg.data.len();

                        // Start the measurement clock once past the warmup threshold.
                        if measure_start.is_none() && warmup_bytes.is_none_or(|w| total_bytes >= w)
                        {
                            let now = Instant::now();
                            measure_start = Some(now);
                            measure_start_bytes = total_bytes;
                            last_bytes = total_bytes;
                            period_start = now;
                        }

                        // Deterministic stop for `perf stat`: exit after N measured MB.
                        if let (Some(start), Some(stop)) = (measure_start, stop_bytes)
                            && total_bytes - measure_start_bytes >= stop
                        {
                            let secs = start.elapsed().as_secs_f64();
                            let measured = total_bytes - measure_start_bytes;
                            let mbps = (measured * 8) as f64 / secs / (1024.0 * 1024.0);
                            println!(
                                "FINAL {:.3} Mbps over {} MB in {:.3}s",
                                mbps,
                                measured / (1024 * 1024),
                                secs
                            );
                            let _ = done_tx.try_send(());
                            break;
                        }

                        // Print once per second (only while measuring).
                        if measure_start.is_some() {
                            let now = Instant::now();
                            if now.duration_since(period_start) >= Duration::from_secs(1) {
                                let elapsed = now.duration_since(period_start);
                                let bps =
                                    ((total_bytes - last_bytes) * 8) as f64 / elapsed.as_secs_f64();
                                println!(
                                    "Throughput is about {:.03} Mbps",
                                    bps / (1024.0 * 1024.0)
                                );
                                last_bytes = total_bytes;
                                period_start = now;
                            }
                        }
                    }
                    DataChannelEvent::OnClose => {
                        let _ = done_tx.try_send(());
                        break;
                    }
                    _ => {}
                }
            }
        }));
    }
}

// ── Entry point ──────────────────────────────────────────────────────────────

#[derive(Parser)]
#[command(name = "data-channels")]
#[command(author = "Rusty Rain <y@liu.mx>")]
#[command(version = "0.0.0")]
#[command(about = "An example of Data-Channels", long_about = None)]
struct Cli {
    #[arg(short, long)]
    debug: bool,
    #[arg(short, long, default_value_t = format!("INFO"))]
    log_level: String,
    #[arg(short, long, default_value_t = format!(""))]
    output_log_file: String,
    /// Run only one side and exchange its SDP as base64 through stdin and
    /// stdout, so another peer can take the other side. Both sides run in
    /// this process by default.
    #[arg(long, value_parser = ["requester", "responder"])]
    role: Option<String>,
    /// The versions of DTLS to allow.
    #[arg(long, value_enum, default_value_t)]
    dtls: signal::DtlsVersions,
}

fn main() -> anyhow::Result<()> {
    let cli = Cli::parse();
    let output_log_file = cli.output_log_file;
    let log_level = log::LevelFilter::from_str(&cli.log_level)?;
    if cli.debug {
        env_logger::Builder::new()
            .target(if !output_log_file.is_empty() {
                Target::Pipe(Box::new(
                    OpenOptions::new()
                        .create(true)
                        .write(true)
                        .truncate(true)
                        .open(output_log_file)?,
                ))
            } else {
                Target::Stdout
            })
            .format(|buf, record| {
                writeln!(
                    buf,
                    "{}:{} [{}] {} - {}",
                    record.file().unwrap_or("unknown"),
                    record.line().unwrap_or(0),
                    record.level(),
                    chrono::Local::now().format("%H:%M:%S.%6f"),
                    record.args()
                )
            })
            .filter(None, log_level)
            .init();
    }

    block_on(async_main(cli.role, cli.dtls))
}

/// Print a local description as one base64 line.
fn print_description(desc: &RTCSessionDescription) -> anyhow::Result<()> {
    println!("{}", signal::encode(&serde_json::to_string(desc)?));
    Ok(())
}

/// Read a base64 remote description from stdin.
fn read_description() -> anyhow::Result<RTCSessionDescription> {
    let line = signal::must_read_stdin()?;
    
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #985** (2026-12-21): **`with_nat_1to1_ips()` does not replace private IPs with public IPs for Host candidates**
  *Symptoms*: ## Description I'm having an issue with `SettingEngineBuilder::with_nat_1to1_ips()`.  According to the documentation: ``` RTCIceCandidateType::Host: Replace private IP with public IP (mDNS disabled). ```  This functionality worked as expected in version `0.17`, where the configured public IP address was advertised as a host ICE candidate.  However, when using the current version (commit `2092861`), only private interface IP addresses are advertised.  Downstream issue: https://github.com/MrCreativ3001/moonlight-web-stream/issues/202  ## Example  `Cargo.toml`: ```toml [package] name = "webrtc-rs-issue" version = "0.1.0" edition = "2024"  [dependencies] async-trait = "0.1.92" tokio = { version = "1.54.1", features = ["full"] } webrtc = { git = "https://github.com/webrtc-rs/webrtc.git", rev = "20928618886b26b77c30a9c9d6bb1dbd7bd69eb8" } ``` `src/main.rs`: ```rust use std::{sync::Arc, time::Duration};  use async_trait::async_trait; use tokio::time::sleep; use webrtc::peer_connection::{     PeerConnection, PeerConnectionBuilder, PeerConnectionEventHandler, RTCConfigurationBuilder,     RTCIceCandidateType, RTCIceGatheringState, RTCPeerConnectionIceEvent, SettingEngineBuilder, };  #[tokio::main] async fn main() {     let nat_1to1_addr = "8.8.8.8".to_string();     let ice_servers = vec![];      let settings = SettingEngineBuilder::new()         .with_nat_1to1_ips(vec![nat_1to1_addr], RTCIceCandidateType::Host)         .build();      let configuration = RTCConfigurationBuilder::new()  

- **Issue #958** (2026-12-21): **Data channel: Message sent in response to OnOpen on negotiated channel is lost**
  *Symptoms*: If both peers create a negotiated data channel before exchanging the offer and answer, and the peer that sends the offer sends a message on the data channel when it receives the OnOpen event, the message is often lost and not delivered to the peer. The peer that was supposed to receive the message logs a warning:  ``` [2026-11-19T10:17:10Z WARN  rtc::peer_connection::handler] DataChannelHandler.handle_read got error: data channel not existed ```  The attached program reproduces the issue.  [main.rs.gz](https://github.com/user-attachments/files/35080101/main.rs.gz)
  **Post-Mortem & Fix Analysis**:
  > The cause of this appears to be that the UDP packet that completes the SCPT handshake and the packet containing the message are read from the UDP socket at the same time and passed to `PeerConnectionDriver::deliver_udp_batch` in one call. When the message is delivered, the `SCTPHandshakeComplete` event hasn't yet been processed, so `data_channel_internal.data_channel` is still `None`.  Adding a call to `self.poll_events()` at the end of `PeerConnectionDriver::handle_read` causes the `SCTPHandshakeComplete` event to be processed before the message is handled, and makes the test case run successfully.
  > Issue #958 is no longer valid: current webrtc master no longer loses the message.  This was fixed in rtc, not by the workaround the reporter suggested in webrtc's driver:  - rtc #292 (2b251cfa, Nov 11): until that event has been handed on, the SCTP handler holds back data for the new association, and the data follows the event straight after. It came with an rtc test, tests/data_channels_negotiated_first_message_rtc2rtc.rs. - webrtc #963 (Nov 29) was the first webrtc commit whose rtc submodule includes the fix. That was 10 days after the issue was filed on Nov 19, so the reporter's build didn't have it.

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

### Incident Patch 1: `b17dc640` (2026-12-27)
**Commit Message**: fix(rtp_transceiver): unbind the sender's track when the transceiver stops (#1070)

* fix(rtp_transceiver): unbind the sender's track when the transceiver stops

* fix(rtp_transceiver)!: unbind a track only from what it is bound to

A track that was added again lost its new binding when its former transceiver stopped or its former sender was removed.

TrackLocalContext includes the receiver of the track's events, which identifies the binding. TrackLocal::bind takes only the context, and unbind takes the same one.

* fix(rtp_transceiver): complete an unbinding that was cancelled

A cancelled stop() was taken for a completed one, so that the track stayed bound.

* fix(peer_connection): unbind the track of a stopped transceiver before forgetting it

get_transceivers() could drop it while the description that stopped it was still being applied, and its track stayed bound.

* fix(rtp_transceiver): do not bind the sender of a transceiver that is being stopped

stop() could come between the check of a new sender and the binding of its track, which then stayed bound.

---------

Co-authored-by: Rusty Rain <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +8/-0)
```diff
@@ -93,6 +93,8 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Changed
 
+- **Breaking:** `TrackLocal::bind` takes only a `TrackLocalContext`, which includes the receiver of the track's events, and
+  `TrackLocal::unbind` takes the one that the track was bound with. It does nothing if the track has been bound again since.
 - The driver takes up to 64 queued RTP and RTCP packets per pass instead of one, so that they are sent
   together. This saves CPU time when many tracks are sent at once.
 - A UDP GSO batch is at most 65507 bytes, the most that IPv4 allows. Linux refused larger ones, up to 65535 bytes, so
@@ -257,6 +259,12 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
   gathering before it had made the offer.
 - Packets dropped because the application does not poll a track are counted and logged at most every
   10 seconds per track, and when it ends or is unbound. Every one of them was logged as an error, with its payload.
+- A transceiver that stops unbinds the track of its sender, whether the application stopped it or a
+  description rejected its media section. `write_rtp` kept returning `Ok` for packets that were then
+  dropped with an error in the log, and `TrackLocal::poll` never ended.
+- A track that has been added again, or to another connection, stays bound when its former transceiver
+  stops or its former sender is removed. `remove_track` with the sender of a stopped transceiver does nothing,
+  as in W3C webrtc-pc.
 - ICE-TCP works without a TCP listener ([webrtc#1038](https://github.com/webrtc-rs/webrtc/issues/1038)): a
   connection without `with_tcp_addrs` dials the remote's passive TCP candidates, so that it reaches a public
   server when UDP is blocked. **Behavior change:** every connection now gathers an active TCP candidate for
```

**File**: `src/media_stream/track_local/mod.rs` (modified, +17/-7)
```diff
@@ -67,12 +67,21 @@ pub mod static_rtp;
 /// Local track implementation that accepts raw media samples and packetizes them.
 pub mod static_sample;
 
-/// TrackLocalContext is the Context passed when a TrackLocal has been Binded/Unbinded from a PeerConnection, and used
-/// in Interceptors.
+/// What binds a [`TrackLocal`] to a sender of a peer connection: where the track writes to, and where
+/// its events come from. Each binding has its own.
 #[derive(Clone)]
 pub struct TrackLocalContext {
     pub(crate) rtp_sender_id: RTCRtpSenderId,
     pub(crate) driver_event_tx: Sender<PeerConnectionDriverEvent>,
+    /// Delivers RTCP feedback received about the track.
+    pub(crate) evt_rx: Receiver<TrackLocalEvent>,
+}
+
+impl TrackLocalContext {
+    /// Whether both are of the same binding.
+    pub(crate) fn is_same_binding(&self, other: &Self) -> bool {
+        self.evt_rx.same_channel(&other.evt_rx)
+    }
 }
 
 /// A local media track that can be sent to a remote peer.
@@ -88,12 +97,13 @@ pub trait TrackLocal: Track {
     /// Binds the track to the peer connection context.
     ///
     /// This will be called internally after signaling is complete and the list of available
-    /// codecs has been determined. `evt_rx` delivers events for this track (see
-    /// [`TrackLocal::poll`]).
-    async fn bind(&self, ctx: TrackLocalContext, evt_rx: Receiver<TrackLocalEvent>);
+    /// codecs has been determined. It takes the track away from the context that it was bound to
+    /// before, whose events end (see [`TrackLocal::poll`]).
+    async fn bind(&self, ctx: TrackLocalContext);
 
-    /// Unbinds the track from the peer connection context, cleaning up any resources.
-    async fn unbind(&self);
+    /// Unbinds the track from the peer connection context that it was bound to with
+    /// [`bind`](Self::bind). Does nothing if it has been bound to another one since.
+    async fn unbind(&self, ctx: &TrackLocalContext);
 
     /// Writes an RTP packet to the track.
     ///
```

**File**: `src/media_stream/track_local/static_rtp.rs` (modified, +13/-15)
```diff
@@ -42,7 +42,7 @@ use crate::error::{Error, Result};
 use crate::media_stream::Track;
 use crate::media_stream::track_local::{TrackLocal, TrackLocalContext, TrackLocalEvent};
 use crate::peer_connection::driver::PeerConnectionDriverEvent;
-use crate::runtime::{Mutex, Receiver};
+use crate::runtime::Mutex;
 use bytes::{Bytes, BytesMut};
 use rtc::media_stream::{
     MediaStreamId, MediaStreamTrack, MediaStreamTrackId, MediaStreamTrackState,
@@ -61,8 +61,6 @@ use std::borrow::Cow;
 pub struct TrackLocalStaticRTP {
     pub(crate) track: Mutex<MediaStreamTrack>,
     pub(crate) ctx: Mutex<Option<TrackLocalContext>>,
-    /// Delivers RTCP feedback received about this sent track (set on bind).
-    pub(crate) evt_rx: Mutex<Option<Receiver<TrackLocalEvent>>>,
 }
 
 impl TrackLocalStaticRTP {
@@ -71,7 +69,6 @@ impl TrackLocalStaticRTP {
         Self {
             track: Mutex::new(track),
             ctx: Mutex::new(None),
-            evt_rx: Mutex::new(None),
         }
     }
 
@@ -242,14 +239,17 @@ impl TrackLocal for TrackLocalStaticRTP {
         track.clone()
     }
 
-    async fn bind(&self, ctx: TrackLocalContext, evt_rx: Receiver<TrackLocalEvent>) {
-        *self.ctx.lock().await = Some(ctx);
-        *self.evt_rx.lock().await = Some(evt_rx);
+    async fn bind(&self, ctx: TrackLocalContext) {
+        if let Some(old) = self.ctx.lock().await.replace(ctx) {
+            old.evt_rx.close();
+        }
     }
 
-    async fn unbind(&self) {
-        *self.ctx.lock().await = None;
-        *self.evt_rx.lock().await = None;
+    async fn unbind(&self, ctx: &TrackLocalContext) {
+        self.ctx
+            .lock()
+            .await
+            .take_if(|current| current.is_same_binding(ctx));
     }
 
     async fn write_rtp(&self, packet: rtp::Packet) -> Result<()> {
@@ -275,10 +275,8 @@ impl TrackLocal for TrackLocalStaticRTP {
     }
 
     async fn poll(&self) -> Option<TrackLocalEvent> {
-        let mut guard = self.evt_rx.lock().await;
-        match guard.as_mut() {
-            Some(rx) => rx.recv().await,
-            None => None,
-        }
+        // Not under the lock, for which `bind`, `unbind` and the writes would wait.
+        let mut evt_rx = self.ctx.lock().await.as_ref()?.evt_rx.clone();
+        evt_rx.recv().await
     }
 }
```

**File**: `src/media_stream/track_local/static_sample.rs` (modified, +4/-5)
```diff
@@ -66,7 +66,6 @@
 use crate::error::{Error, Result};
 use crate::media_stream::track_local::static_rtp::TrackLocalStaticRTP;
 use crate::media_stream::track_local::{TrackLocal, TrackLocalContext, TrackLocalEvent};
-use crate::runtime::Receiver;
 use rtc::media::Sample;
 use rtc::media_stream::{
     MediaStreamId, MediaStreamTrack, MediaStreamTrackId, MediaStreamTrackState,
@@ -321,12 +320,12 @@ impl TrackLocal for TrackLocalStaticSample {
         self.rtp_track.track().await
     }
 
-    async fn bind(&self, ctx: TrackLocalContext, evt_rx: Receiver<TrackLocalEvent>) {
-        self.rtp_track.bind(ctx, evt_rx).await;
+    async fn bind(&self, ctx: TrackLocalContext) {
+        self.rtp_track.bind(ctx).await;
     }
 
-    async fn unbind(&self) {
-        self.rtp_track.unbind().await;
+    async fn unbind(&self, ctx: &TrackLocalContext) {
+        self.rtp_track.unbind(ctx).await;
     }
 
     async fn write_rtp(&self, packet: rtp::Packet) -> Result<()> {
```

**File**: `src/peer_connection/driver.rs` (modified, +1/-1)
```diff
@@ -2330,7 +2330,7 @@ impl PeerConnectionDriver {
                 drop(track_remotes);
 
                 let mut track_locals = self.inner.track_local_events_tx.lock().await;
-                if let Some(events) = track_locals.get_mut(&track_id) {
+                if let Some((_, events)) = track_locals.get_mut(&track_id) {
                     // overflow: DROPS — inherent; counted by E3-01. The only send site on
                     // the track-local channel, and `OnRtcpPacket` is that event type's only
                     // variant, so this queue has no lifecycle traffic to starve.
```

**File**: `src/peer_connection/mod.rs` (modified, +92/-8)
```diff
@@ -95,7 +95,7 @@ use rtc::ice::tcp_type::TcpType;
 use rtc::peer_connection::RTCPeerConnectionBuilder;
 use rtc::peer_connection::configuration::setting_engine::{IceCandidateFilters, MulticastDNS};
 use rtc::rtp_transceiver::rtp_sender::RtpCodecKind;
-use rtc::rtp_transceiver::{RTCRtpTransceiverId, RTCRtpTransceiverInit};
+use rtc::rtp_transceiver::{RTCRtpSenderId, RTCRtpTransceiverId, RTCRtpTransceiverInit};
 use rtc::sansio::Protocol;
 use rtc::sdp::description::media::MediaDescription;
 use rtc::sdp::description::session::SessionDescription;
@@ -949,9 +949,10 @@ pub(crate) struct PeerConnectionRef {
     #[allow(clippy::type_complexity)]
     pub(crate) track_remote_events_tx:
         Mutex<HashMap<MediaStreamTrackId, (TrackEvents<TrackRemoteEvent>, Arc<dyn TrackRemote>)>>,
-    /// Channels for delivering RTCP feedback to local (sent) tracks, keyed by track id.
+    /// Channels for delivering RTCP feedback to local (sent) tracks, keyed by track id, with the
+    /// sender that the track is bound to.
     pub(crate) track_local_events_tx:
-        Mutex<HashMap<MediaStreamTrackId, TrackEvents<TrackLocalEvent>>>,
+        Mutex<HashMap<MediaStreamTrackId, (RTCRtpSenderId, TrackEvents<TrackLocalEvent>)>>,
     /// Set while the driver is holding data-channel events the application's queue had no room
     /// for. Read by [`DataChannel::poll`] to decide whether draining is worth a wake.
     ///
@@ -1128,6 +1129,15 @@ impl PeerConnectionRef {
         self.track_local_events_tx.lock().await.clear();
     }
 
+    /// Unbinds the tracks of the transceivers that a description has stopped by rejecting their
+    /// media section, so that their writes fail and their event streams end.
+    pub(crate) async fn unbind_stopped_tracks(&self) {
+        let rtp_transceivers = self.rtp_transceivers.lock().await;
+        for rtp_transceiver in rtp_transceivers.values() {
+            rtp_transceiver.unbind_if_stopped(self).await;
+        }
+    }
+
     /// Marks that the next gathering pass must rebind the UDP sockets.
     ///
     /// A no-op unless the application asked for it through
@@ -1442,6 +1452,8 @@ impl PeerConnection for PeerConnectionImpl {
             }
         }
 
+        self.inner.unbind_stopped_tracks().await;
+
         // Wake the driver with MessageInner::IceGathering. Without this
         // notify the driver would sleep until its previous (possibly 1-day default)
         // timer expired and never send STUN binding requests.
@@ -1493,6 +1505,7 @@ impl PeerConnection for PeerConnectionImpl {
             };
             tcp_passive = remote_tcp_passive_candidates(&desc, &after.or(new));
         }
+        self.inner.unbind_stopped_tracks().await;
         if remote_restarted || !tcp_passive.is_empty() {
             // overflow: awaited — producer is the application in `set_remote_description`. One
             // event per description; see `RemoteIceTcpPassiveCandidates`.
@@ -1693,7 +1706,17 @@ impl PeerConnection for PeerConnectionImpl {
         let current_ids: HashSet<_> = ids.iter().copied().collect();
 
         let mut rtp_transceivers = self.inner.rtp_transceivers.lock().await;
-        rtp_transceivers.retain(|id, _| current_ids.contains(id));
+        // A description may have stopped one just now, without its track being unbound yet. And one
+        // that is not stopped has been added since the ids were read.
+        let mut stopped_ids = vec![];
+        for (id, rtp_transceiver) in rtp_transceivers.iter() {
+            if !current_ids.contains(id) && rtp_transceiver.unbind_if_stopped(&self.inner).await {
+                stopped_ids.push(*id);
+            }
+        }
+        for id in stopped_ids {
+            rtp_transceivers.remove(&id);
+        }
         ids.into_iter()
             .map(|id| {
                 let rtp_transceiver = rtp_transceivers.entry(id).or_insert_with(|| {
@@ -1740,10 +1763,11 @@ impl PeerConnection for PeerConnectionImpl {
         }
 
         let rtp_transceivers = self.inner.rtp_transceivers.lock().await;
-        let rtp_transceiver = rtp_transceivers
-            .get(&sender.id().into())
-            .ok_or(Error::ErrRTPTransceiverNotExisted)?;
-        rtp_transceiver.set_sender(None).await?;
+        // Without one the transceiver has stopped, which leaves nothing to do (W3C webrtc-pc,
+        // `removeTrack`). The core knows the sender.
+        if let Some(rtp_transceiver) = rtp_transceivers.get(&sender.id().into()) {
+            rtp_transceiver.set_sender(None).await?;
+        }
 
         Ok(())
     }
@@ -1931,6 +1955,66 @@ mod tests {
         (inner, driver_event_rx)
     }
 
+    /// `get_transceivers` may be the first to find that a description has stopped a transceiver, while
+    /// the task that applies the description has yet to unbind the track.
+    #[test]
+    fn get_transceivers_unbinds_the_track_of_a_stopped_one() {
+        use rtc::media_stream::MediaStreamTrack;
+        use rtc::rtp_transceiver:
```

**File**: `src/rtp_transceiver/mod.rs` (modified, +114/-24)
```diff
@@ -284,6 +284,8 @@ pub(crate) struct RtpTransceiverImpl {
     /// Lock order: this one, then the core's or the sender's track. Neither of those is held
     /// while waiting for this one.
     sender: Mutex<Option<Arc<RtpSenderImpl>>>,
+    /// The track that is bound, and what to. Changes only while `sender` is locked.
+    binding: Mutex<Option<(Arc<dyn TrackLocal>, TrackLocalContext)>>,
     receiver: Mutex<Option<Arc<dyn RtpReceiver>>>,
 }
 
@@ -300,6 +302,7 @@ impl RtpTransceiverImpl {
             id,
             inner: Arc::downgrade(&inner),
             sender: Mutex::new(None),
+            binding: Mutex::new(None),
             receiver: Mutex::new(None),
         }
     }
@@ -314,14 +317,14 @@ impl RtpTransceiverImpl {
     ///   keeps the sender it had rather than being left with none.
     pub(crate) async fn set_sender(&self, rtp_sender: Option<Arc<RtpSenderImpl>>) -> Result<()> {
         let pc = self.peer_connection()?;
+        let mut sender = self.sender.lock().await;
+        // Under the lock, for which `stop()` waits before it unbinds the track.
         if let Some(rtp_sender) = &rtp_sender {
             rtp_sender.get_parameters().await?;
         }
 
-        let mut sender = self.sender.lock().await;
-        if let Some(old_sender) = sender.take() {
-            Self::unbind_track(&pc, &old_sender.track().await).await;
-        }
+        self.unbind_track(&pc).await;
+        *sender = None;
 
         if let Some(rtp_sender) = rtp_sender {
             self.bind_track(&pc, &rtp_sender.track().await).await;
@@ -353,7 +356,7 @@ impl RtpTransceiverImpl {
                 .replace_track(media_stream_track)?;
         }
 
-        Self::unbind_track(&pc, &sender.track().await).await;
+        self.unbind_track(&pc).await;
         self.bind_track(&pc, &track).await;
         sender.set_track(track).await;
         Ok(())
@@ -365,31 +368,60 @@ impl RtpTransceiverImpl {
     async fn bind_track(&self, pc: &PeerConnectionRef, track: &Arc<dyn TrackLocal>) {
         let track_id = track.track_id().await;
         let (evt_tx, evt_rx) = channel(DRIVER_TO_TRACK_LOCAL_EVENT_CHANNEL_CAPACITY);
+        let ctx = TrackLocalContext {
+            rtp_sender_id: self.id.into(),
+            driver_event_tx: pc.driver_event_tx.clone(),
+            evt_rx,
+        };
+        *self.binding.lock().await = Some((Arc::clone(track), ctx.clone()));
         {
             let mut track_locals = pc.track_local_events_tx.lock().await;
             // Checked under the map's lock; see `PeerConnectionRef::end_event_streams`.
             if !pc.is_closing() {
                 let events = TrackEvents::new(track_id.clone(), evt_tx);
-                track_locals.insert(track_id, events);
+                track_locals.insert(track_id, (self.id.into(), events));
             }
         }
-        track
-            .bind(
-                TrackLocalContext {
-                    rtp_sender_id: self.id.into(),
-                    driver_event_tx: pc.driver_event_tx.clone(),
-                },
-                evt_rx,
-            )
-            .await;
+        track.bind(ctx).await;
     }
 
     /// Undoes [`bind_track`](Self::bind_track): the track can no longer write, and its event
-    /// stream ends.
-    async fn unbind_track(pc: &PeerConnectionRef, track: &Arc<dyn TrackLocal>) {
+    /// stream ends. A track that is bound to another sender by now stays so.
+    async fn unbind_track(&self, pc: &PeerConnectionRef) {
+        let mut binding = self.binding.lock().await;
+        let Some((track, ctx)) = binding.as_ref() else {
+            return;
+        };
         let track_id = track.track_id().await;
-        pc.track_local_events_tx.lock().await.remove(&track_id);
-        track.unbind().await;
+        {
+            let mut track_locals = pc.track_local_events_tx.lock().await;
+            if track_locals
+                .get(&track_id)
+                .is_some_and(|(sender_id, _)| *sender_id == self.id.into())
+            {
+                track_locals.remove(&track_id);
+            }
+        }
+        track.unbind(ctx).await;
+        // Last, so that a call that is cancelled can be repeated.
+        *binding = None;
+    }
+
+    /// Unbinds the sender's track if the transceiver has stopped: nothing it writes can be sent any
+    /// more. It can be called again, also to complete a call that was cancelled. Returns whether the
+    /// transceiver has stopped.
+    pub(crate) async fn unbind_if_stopped(&self, pc: &PeerConnectionRef) -> bool {
+        let _sender = self.sender.lock().await;
+        let stopped = pc
+            .core
+            .lock()
+            .await
+            .rtp_transceiver(self.id)
+            .is_none_or(|transceiver| transceiver.stopped());
+        if stopped {
+            self.unbind_track(pc).await;
+        }
+        stopped
     }
 
     pub(crate) async fn set_receiver(&self, rtp_receiver: Option<Arc<dyn RtpReceiver>>) {
@@ -484,
```

**File**: `src/runtime/primitives.rs` (modified, +10/-0)
```diff
@@ -284,6 +284,16 @@ impl<T> Receiver<T> {
     pub fn is_closed(&self) -> bool {
         self.0.is_closed()
     }
+
+    /// Closes the channel for all of its senders and receivers.
+    pub(crate) fn close(&self) {
+        self.0.close();
+    }
+
+    /// Whether both receive from the same channel.
+    pub(crate) fn same_channel(&self, other: &Self) -> bool {
+        self.0.same_channel(&other.0)
+    }
 }
 
 /// Create a bounded channel with room for `capacity` messages.
```

---

### Incident Patch 2: `165bd0fe` (2026-12-27)
**Commit Message**: fix(driver): count packets dropped for an unread track instead of logging each one (#1069)

* fix(driver): count packets dropped for an unread track instead of logging each one

* fix(driver): count dropped packets per binding of a track, and log the rest at its end

The count of a local track stayed after it was removed, and a new track with its id went on with it.
A burst of drops was only ever logged as one packet.

---------

Co-authored-by: Rusty Rain <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -248,6 +248,8 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- Packets dropped because the application does not poll a track are counted and logged at most every
+  10 seconds per track, and when it ends or is unbound. Every one of them was logged as an error, with its payload.
 - ICE-TCP works without a TCP listener ([webrtc#1038](https://github.com/webrtc-rs/webrtc/issues/1038)): a
   connection without `with_tcp_addrs` dials the remote's passive TCP candidates, so that it reaches a public
   server when UDP is blocked. **Behavior change:** every connection now gathers an active TCP candidate for
```

**File**: `src/peer_connection/driver.rs` (modified, +66/-42)
```diff
@@ -16,6 +16,7 @@ use crate::media_stream::track_remote::static_rtp::TrackRemoteStaticRTP;
 use crate::media_stream::track_remote::{TrackRemote, TrackRemoteEvent};
 use crate::peer_connection::PeerConnectionRef;
 use crate::peer_connection::ice_credentials;
+use crate::peer_connection::track_events::TrackEvents;
 use crate::peer_connection::transport::tcp_mux::{TcpMux, TcpMuxConnHandle, TcpMuxedConn};
 use crate::peer_connection::transport::tcp_transport::{
     self, ActiveTcp, RTCTcpTransport, TcpPassiveDialer,
@@ -2159,7 +2160,10 @@ impl PeerConnectionDriver {
                                 if !self.inner.is_closing() {
                                     track_remotes.insert(
                                         track_id.clone(),
-                                        (evt_tx, Arc::clone(&track_remote)),
+                                        (
+                                            TrackEvents::new(track_id.clone(), evt_tx),
+                                            Arc::clone(&track_remote),
+                                        ),
                                     );
                                     pending_on_track = Some(track_remote);
                                 }
@@ -2174,7 +2178,7 @@ impl PeerConnectionDriver {
                     .lock()
                     .await
                     .get(track_id)
-                    .map(|(evt_tx, track_remote)| (evt_tx.clone(), Arc::clone(track_remote)));
+                    .map(|(events, track_remote)| (events.tx.clone(), Arc::clone(track_remote)));
 
                 if let Some((evt_tx, track_remote)) = track_remote_entry {
                     // overflow: DROPS — four lifecycle sends. This is the *accepted residual*:
@@ -2280,22 +2284,17 @@ impl PeerConnectionDriver {
                 .await;
             }
             RTCMessage::RtpPacket(track_id, packet) => {
-                let track_remotes = self.inner.track_remote_events_tx.lock().await;
-                if let Some(evt_tx) = track_remotes.get(&track_id) {
+                let mut track_remotes = self.inner.track_remote_events_tx.lock().await;
+                if let Some((events, _)) = track_remotes.get_mut(&track_id) {
                     // overflow: DROPS — inherent, not a bug. UDP has no flow control, so
                     // there is nothing upstream to push back to; refusing to drop would
                     // mean buffering until the process dies. E3-01 makes the loss *counted*
                     // (`RTCInboundRtpStreamStats::packets_discarded`) rather than merely
-                    // logged, and E3-02 rate-limits the log. The eviction *policy* — which
-                    // packet to shed — belongs in the jitter buffer (#846), which knows
-                    // playout deadlines; deciding it here would discard packets NACK had
-                    // just recovered.
-                    if let Err(err) = evt_tx.0.try_send(TrackRemoteEvent::OnRtpPacket(packet)) {
-                        error!(
-                            "Failed to send RtpPacket to track remote {}: {:?}",
-                            track_id, err
-                        );
-                    }
+                    // logged. The eviction *policy* — which packet to shed — belongs in the
+                    // jitter buffer (#846), which knows playout deadlines; deciding it here
+                    // would discard packets NACK had just recovered.
+                    let now = self.inner.runtime.now();
+                    events.send_packet(TrackRemoteEvent::OnRtpPacket(packet), now);
                 } else {
                     error!("Failed to get track_remote: {} for RtpPacket", track_id);
                 }
@@ -2304,41 +2303,21 @@ impl PeerConnectionDriver {
                 // RTCP about a *received* track goes to its TrackRemote; RTCP about a *sent*
                 // track (feedback from the remote — RR/PLI/FIR — tagged with the sender's
                 // track id) goes to its TrackLocal.
-                let remote_tx = self
-                    .inner
-                    .track_remote_events_tx
-                    .lock()
-                    .await
-                    .get(&track_id)
-                    .map(|(evt_tx, _)| evt_tx.clone());
-                if let Some(evt_tx) = remote_tx {
+                let now = self.inner.runtime.now();
+                let mut track_remotes = self.inner.track_remote_events_tx.lock().await;
+                if let Some((events, _)) = track_remotes.get_mut(&track_id) {
                     // overflow: DROPS — inherent, as for RTP above; counted by E3-01.
-                    if let Err(err) = evt_tx.try_send(TrackRemoteEvent::OnRtcpPacket(packets)) {
-                        error!(
-                            "Failed to send RtcpPacket to track remote {}: {:?}",
-                            track_id, err
-                        );
-                    }
+                    events.send_packet(Tra
```

**File**: `src/peer_connection/mod.rs` (modified, +7/-4)
```diff
@@ -65,6 +65,7 @@
 //! connection uses.
 
 pub(crate) mod driver;
+pub(crate) mod track_events;
 pub mod transport;
 
 use crate::peer_connection::transport::{SctpTransport, SctpTransportImpl};
@@ -86,6 +87,7 @@ use driver::{
     DRIVER_TO_DATA_CHANNEL_EVENT_CHANNEL_CAPACITY, DriverTask, PeerConnectionDriver,
     is_polling_driver,
 };
+use track_events::TrackEvents;
 
 use rtc::data_channel::{RTCDataChannelId, RTCDataChannelInit};
 use rtc::ice::candidate::Candidate;
@@ -946,9 +948,10 @@ pub(crate) struct PeerConnectionRef {
     /// Channels for incoming track remote events
     #[allow(clippy::type_complexity)]
     pub(crate) track_remote_events_tx:
-        Mutex<HashMap<MediaStreamTrackId, (Sender<TrackRemoteEvent>, Arc<dyn TrackRemote>)>>,
+        Mutex<HashMap<MediaStreamTrackId, (TrackEvents<TrackRemoteEvent>, Arc<dyn TrackRemote>)>>,
     /// Channels for delivering RTCP feedback to local (sent) tracks, keyed by track id.
-    pub(crate) track_local_events_tx: Mutex<HashMap<MediaStreamTrackId, Sender<TrackLocalEvent>>>,
+    pub(crate) track_local_events_tx:
+        Mutex<HashMap<MediaStreamTrackId, TrackEvents<TrackLocalEvent>>>,
     /// Set while the driver is holding data-channel events the application's queue had no room
     /// for. Read by [`DataChannel::poll`] to decide whether draining is worth a wake.
     ///
@@ -1110,15 +1113,15 @@ impl PeerConnectionRef {
         // Closing the connection ends every remote track (W3C webrtc-pc, "stop sending and
         // receiving", which fires an event); the driver stops before it would relay the core's
         // `OnClose`, so say it here. Best effort, as for the driver's own lifecycle sends.
-        for (evt_tx, _) in self
+        for (events, _) in self
             .track_remote_events_tx
             .lock()
             .await
             .drain()
             .map(|(_, v)| v)
         {
             // overflow: DROPS — best effort on the way out; the stream ends either way.
-            let _ = evt_tx.try_send(TrackRemoteEvent::OnEnded);
+            let _ = events.tx.try_send(TrackRemoteEvent::OnEnded);
         }
         self.track_local_events_tx.lock().await.clear();
     }
```

**File**: `src/peer_connection/track_events.rs` (added, +155/-0)
```diff
@@ -0,0 +1,155 @@
+//! The queue that hands the events of one track to the application.
+
+use crate::runtime::{Sender, TrySendError};
+use log::warn;
+use rtc::media_stream::MediaStreamTrackId;
+use std::time::{Duration, Instant};
+
+/// How often the packets dropped for one track are logged.
+const DROPPED_PACKETS_LOG_INTERVAL: Duration = Duration::from_secs(10);
+
+/// The driver's side of a track's event queue. It is dropped when the track ends or is unbound.
+pub(crate) struct TrackEvents<E> {
+    pub(crate) tx: Sender<E>,
+    dropped: DroppedPackets,
+}
+
+impl<E> TrackEvents<E> {
+    pub(crate) fn new(track_id: MediaStreamTrackId, tx: Sender<E>) -> Self {
+        Self {
+            tx,
+            dropped: DroppedPackets {
+                track_id,
+                count: 0,
+                logged: 0,
+                logged_at: None,
+            },
+        }
+    }
+
+    /// Queues the event of a received packet, or drops it if the application is too slow.
+    pub(crate) fn send_packet(&mut self, event: E, now: Instant) {
+        // overflow: DROPS — counted. A disconnected queue belongs to a track being unbound.
+        if let Err(TrySendError::Full(_)) = self.tx.try_send(event) {
+            self.dropped.add(now);
+        }
+    }
+}
+
+/// Counts the packets that the queue had no room for, and logs the count at most once per
+/// [`DROPPED_PACKETS_LOG_INTERVAL`] and at the end: a track that the application does not poll
+/// drops every packet from then on.
+struct DroppedPackets {
+    track_id: MediaStreamTrackId,
+    count: u64,
+    /// The count that was logged last, and when.
+    logged: u64,
+    logged_at: Option<Instant>,
+}
+
+impl DroppedPackets {
+    fn add(&mut self, now: Instant) {
+        self.count += 1;
+        if self
+            .logged_at
+            .is_none_or(|at| now.duration_since(at) >= DROPPED_PACKETS_LOG_INTERVAL)
+        {
+            self.logged = self.count;
+            self.logged_at = Some(now);
+            warn!(
+                "Dropped {} RTP/RTCP packets of track {} so far: \
+                 the application does not poll the track fast enough",
+                self.count, self.track_id
+            );
+        }
+    }
+}
+
+impl Drop for DroppedPackets {
+    fn drop(&mut self) {
+        if self.count > self.logged {
+            warn!(
+                "Dropped {} RTP/RTCP packets of track {} in all: \
+                 the application did not poll the track fast enough",
+                self.count, self.track_id
+            );
+        }
+    }
+}
+
+#[cfg(test)]
+pub(crate) mod tests {
+    use super::*;
+    use crate::runtime::channel;
+    use std::sync::{Mutex, Once};
+
+    static LINES: Mutex<Vec<String>> = Mutex::new(Vec::new());
+
+    struct Log;
+
+    impl log::Log for Log {
+        fn enabled(&self, _: &log::Metadata<'_>) -> bool {
+            true
+        }
+        fn log(&self, record: &log::Record<'_>) {
+            let line = record.args().to_string();
+            if line.starts_with("Dropped ") {
+                LINES.lock().unwrap().push(line);
+            }
+        }
+        fn flush(&self) {}
+    }
+
+    /// Starts to keep the lines about dropped packets. There is one logger for all tests.
+    pub(crate) fn keep_log() {
+        static ONCE: Once = Once::new();
+        ONCE.call_once(|| {
+            log::set_logger(&Log).unwrap();
+            log::set_max_level(log::LevelFilter::Warn);
+        });
+    }
+
+    /// The counts logged for a track since the last call, each with whether it is the final one.
+    /// The id has to be one that no other test uses.
+    pub(crate) fn take_logged(track_id: &str) -> Vec<(u64, bool)> {
+        let track = format!(" of track {track_id} ");
+        let mut lines = LINES.lock().unwrap();
+        lines
+            .extract_if(.., |line| line.contains(&track))
+            .map(|line| {
+                assert!(line.len() < 200, "the line has no payload: {line}");
+                let count = line.split(' ').nth(1).unwrap().parse().unwrap();
+                (count, line.contains(" in all"))
+            })
+            .collect()
+    }
+
+    #[test]
+    fn dropped_packets_are_logged_at_intervals_and_at_the_end() {
+        const ID: &str = "interval-track";
+        keep_log();
+        let (tx, _rx) = channel(1);
+        let mut events = TrackEvents::new(ID.to_owned(), tx);
+        let start = Instant::now();
+        events.send_packet((), start);
+        assert_eq!(take_logged(ID), []);
+        for ms in [0, 1, 9_999, 10_000, 10_001] {
+            events.send_packet((), start + Duration::from_millis(ms));
+        }
+        assert_eq!(take_logged(ID), [(1, false), (4, false)]);
+        drop(events);
+        assert_eq!(take_logged(ID), [(5, true)]);
+
+        // Nothing is left to say if the last one was logged, or nothing was dropped.
+        let (tx, _rx) = channel(1);
+        let mut events = TrackEvents::new(ID.to_owned(), tx)
```

**File**: `src/rtp_transceiver/mod.rs` (modified, +51/-1)
```diff
@@ -45,6 +45,7 @@ use crate::media_stream::track_local::TrackLocalContext;
 use crate::media_stream::{track_local::TrackLocal, track_remote::TrackRemote};
 use crate::peer_connection::PeerConnectionRef;
 use crate::peer_connection::driver::DRIVER_TO_TRACK_LOCAL_EVENT_CHANNEL_CAPACITY;
+use crate::peer_connection::track_events::TrackEvents;
 use crate::peer_connection::transport::DtlsTransport;
 use crate::rtp_transceiver::rtp_sender::RtpSenderImpl;
 use crate::runtime::Mutex;
@@ -368,7 +369,8 @@ impl RtpTransceiverImpl {
             let mut track_locals = pc.track_local_events_tx.lock().await;
             // Checked under the map's lock; see `PeerConnectionRef::end_event_streams`.
             if !pc.is_closing() {
-                track_locals.insert(track_id, evt_tx);
+                let events = TrackEvents::new(track_id.clone(), evt_tx);
+                track_locals.insert(track_id, events);
             }
         }
         track
@@ -625,6 +627,54 @@ mod tests {
         }));
     }
 
+    // The count of a local track's unread feedback belongs to one binding: it goes with it, and the
+    // same track, or another with its id, starts anew.
+    #[test]
+    fn dropped_feedback_is_counted_per_binding() {
+        use crate::media_stream::track_local::TrackLocalEvent;
+        use crate::peer_connection::track_events::tests::{keep_log, take_logged};
+        const ID: &str = "unread-local-track";
+        keep_log();
+        let rt = default_runtime().expect("test requires a runtime feature");
+        rt.block_on(Box::pin(async {
+            let (inner, _driver_event_rx) = new_test_peer_connection().await;
+            let (id, track) = core_transceiver(&inner).await;
+            let transceiver = RtpTransceiverImpl::new(id, Arc::clone(&inner));
+            let track = MediaStreamTrack::new(
+                "stream".to_owned(),
+                ID.to_owned(),
+                "label".to_owned(),
+                RtpCodecKind::Video,
+                track.codings().to_vec(),
+            );
+            let new_track = || Arc::new(TrackLocalStaticRTP::new(track.clone()));
+            let overflow_by = async |dropped| {
+                let mut track_locals = inner.track_local_events_tx.lock().await;
+                let events = track_locals.get_mut(ID).expect("the track is bound");
+                for _ in 0..DRIVER_TO_TRACK_LOCAL_EVENT_CHANNEL_CAPACITY + dropped {
+                    events.send_packet(TrackLocalEvent::OnRtcpPacket(vec![]), Instant::now());
+                }
+            };
+
+            let sender = RtpSenderImpl::new(id.into(), Arc::clone(&inner), new_track());
+            transceiver
+                .set_sender(Some(Arc::new(sender)))
+                .await
+                .unwrap();
+            overflow_by(3).await;
+            assert_eq!(take_logged(ID), [(1, false)]);
+
+            transceiver.replace_track(new_track()).await.unwrap();
+            assert_eq!(take_logged(ID), [(3, true)]);
+            overflow_by(2).await;
+            assert_eq!(take_logged(ID), [(1, false)]);
+
+            transceiver.set_sender(None).await.unwrap();
+            assert_eq!(take_logged(ID), [(2, true)]);
+            assert!(inner.track_local_events_tx.lock().await.is_empty());
+        }));
+    }
+
     // The back-reference is `Weak` (webrtc#906): once the connection is gone, attaching or
     // detaching a sender is an error rather than a silent no-op.
     #[test]
```

---

### Incident Patch 3: `92c6dfb5` (2026-12-25)
**Commit Message**: Include loopback when a wildcard is bound, if configured (#1060)

* Include loopback when a wildcard is bound, if configured (#1040)

with_include_loopback_candidate(true) did nothing, because the addresses that
a wildcard stands for always left out loopback. Filters still apply to it.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* Do not use loopback for a remote STUN or TURN server

A loopback socket cannot send to a remote server, so gathering reported error 701
for a TURN server that another address reached. Loopback is still tried if no other
address of the family is bound.

* Update rtc to the merged commit

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>
Co-authored-by: Rusty Rain <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -248,6 +248,10 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- `SettingEngineBuilder::with_include_loopback_candidate(true)` makes a wildcard address include the
+  loopback interface. It did nothing ([webrtc#1040](https://github.com/webrtc-rs/webrtc/issues/1040)).
+- A loopback address is not used to reach a remote STUN or TURN server if another address of its family
+  is bound. It cannot, and `on_ice_candidate_error` reported a TURN server that worked.
 - The H.265 payloader skips a NAL unit that is shorter than its two-byte header. It panicked.
 - `apply_constraints(None)` of a track removes the constraints. It did nothing.
 - In the statistics, `jitter` is in seconds, `packets_received` of `remote-inbound-rtp` is the number of
```

**File**: `rtc` (modified, +1/-1)
```diff
@@ -1 +1 @@
-Subproject commit 766fb40ddeee1bbb589e3c7cf4865ac4497abe59
+Subproject commit e8b888735aab6520d2885b846c8fbb3d43502163
```

**File**: `src/peer_connection/driver.rs` (modified, +38/-1)
```diff
@@ -488,7 +488,7 @@ fn select_bind_addrs(
             // A wildcard means every usable host address of its family.
             // Link-local IPv6 addresses would lose their scope ID in SDP.
             if local.is_ipv4() != addr.is_ipv4()
-                || ip.is_loopback()
+                || (ip.is_loopback() && !filters.includes_loopback())
                 || ip.is_unspecified()
                 || is_link_local(&ip)
                 || !filters.allows_interface(&interface.name)
@@ -3984,6 +3984,43 @@ mod tests {
         );
     }
 
+    #[test]
+    fn wildcard_includes_loopback_only_if_asked_to() {
+        use rtc::peer_connection::configuration::setting_engine::SettingEngineBuilder;
+        use rtc::shared::ifaces::Kind;
+        let interfaces = [
+            ("lo", Kind::Ipv4, "127.0.0.1:0"),
+            ("lo", Kind::Ipv6, "[::1]:0"),
+            ("eth0", Kind::Ipv4, "192.0.2.1:0"),
+        ]
+        .map(|(name, kind, addr)| {
+            Interface::new(name.into(), kind, Some(addr.parse().unwrap()), None, None)
+        });
+        let wildcards = ["0.0.0.0:4000", "[::]:5000"].map(|a| a.parse().unwrap());
+        let select = |settings: SettingEngineBuilder| {
+            let settings = settings.build();
+            select_bind_addrs(&wildcards, &interfaces, settings.ice_candidate_filters())
+                .iter()
+                .map(|bind| bind.addr.to_string())
+                .collect::<Vec<_>>()
+        };
+
+        assert_eq!(
+            select(SettingEngineBuilder::new()),
+            ["192.0.2.1:4000", "[::]:5000"]
+        );
+        let included = || SettingEngineBuilder::new().with_include_loopback_candidate(true);
+        assert_eq!(
+            select(included()),
+            ["127.0.0.1:4000", "192.0.2.1:4000", "[::1]:5000"]
+        );
+        assert_eq!(
+            select(included().with_interface_filter(|name| name != "lo")),
+            ["192.0.2.1:4000"],
+            "the filters still apply to loopback"
+        );
+    }
+
     #[test]
     fn resolve_bind_addrs_keeps_concrete_addresses_and_deduplicates() {
         let resolved = resolve_bind_addrs(
```

**File**: `src/peer_connection/mod.rs` (modified, +2/-1)
```diff
@@ -318,7 +318,8 @@ impl PeerConnectionBuilder {
     ///
     /// A wildcard address (`0.0.0.0:port`, `[::]:port`) is not bound verbatim: it means *every
     /// local interface of that family*, and one socket is bound per interface address that
-    /// exists at bind time, skipping loopback and link-local. This is what produces usable host
+    /// exists at bind time, skipping link-local, and loopback unless the setting engine has
+    /// `with_include_loopback_candidate(true)`. This is what produces usable host
     /// candidates — a wildcard socket's local address is `0.0.0.0`, which no peer can dial — and
     /// what lets an ICE restart after a network handover pick up the interfaces the device has
     /// *now* rather than the ones it had when the connection was built. Pass a concrete address
```

**File**: `src/peer_connection/transport/mod.rs` (modified, +11/-0)
```diff
@@ -261,6 +261,17 @@ pub(crate) fn is_retryable_socket_recv_error(err: &io::Error) -> bool {
     )
 }
 
+/// Whether gathering from `server` skips `local`: a loopback socket cannot send to a remote
+/// server, and its failure would be reported as the server's. It is still tried if no other
+/// address of the family is bound, as this host may be the server.
+pub(crate) fn skips_server(local: SocketAddr, server: SocketAddr, bound: &[SocketAddr]) -> bool {
+    local.ip().is_loopback()
+        && !server.ip().is_loopback()
+        && bound
+            .iter()
+            .any(|addr| addr.is_ipv4() == local.is_ipv4() && !addr.ip().is_loopback())
+}
+
 #[cfg(test)]
 mod gro_buf_tests {
     use super::{GRO_RECV_SEGMENT_LEN, MAX_GRO_SEGMENTS, UDP_RECV_BUF_LEN, gro_recv_buf_len};
```

**File**: `src/peer_connection/transport/stun_gatherer.rs` (modified, +45/-5)
```diff
@@ -280,6 +280,7 @@ impl RTCStunGatherer {
                 match RTCStunGatherer::gather_from_stun_server(
                     &*runtime,
                     *local_addr,
+                    &self.local_addrs,
                     &resolved_addrs,
                 ) {
                     Ok(Some(stun_client)) => {
@@ -341,6 +342,7 @@ impl RTCStunGatherer {
     fn gather_from_stun_server(
         runtime: &dyn Runtime,
         local_addr: SocketAddr,
+        bound_addrs: &[SocketAddr],
         resolved_addrs: &[SocketAddr],
     ) -> Result<Option<StunClient>, Error> {
         let Some(stun_server_addr) = resolved_addrs
@@ -350,6 +352,9 @@ impl RTCStunGatherer {
         else {
             return Ok(None);
         };
+        if super::skips_server(local_addr, stun_server_addr, bound_addrs) {
+            return Ok(None);
+        }
 
         debug!(
             "STUN server {} selected for {}",
@@ -539,8 +544,9 @@ mod tests {
             (local_v4, vec![server_v6, server_v4], Some(server_v4)),
             (local_v6, vec![server_v4, server_v6], Some(server_v6)),
         ] {
-            let client = RTCStunGatherer::gather_from_stun_server(&runtime, local, &servers)
-                .expect("an unavailable address family is not an error");
+            let client =
+                RTCStunGatherer::gather_from_stun_server(&runtime, local, &[local], &servers)
+                    .expect("an unavailable address family is not an error");
             assert_eq!(client.as_ref().map(|client| client.peer_addr()), expected);
             if let Some(mut client) = client {
                 assert_eq!(client.local_addr(), local);
@@ -558,9 +564,10 @@ mod tests {
         let server: SocketAddr = "192.0.2.2:3478".parse().unwrap();
 
         let transaction_id = || {
-            let mut client = RTCStunGatherer::gather_from_stun_server(&runtime, local, &[server])
-                .unwrap()
-                .expect("STUN client created");
+            let mut client =
+                RTCStunGatherer::gather_from_stun_server(&runtime, local, &[local], &[server])
+                    .unwrap()
+                    .expect("STUN client created");
             let request = client.poll_write().expect("binding request queued");
             // RFC 8489 section 5: the 96-bit transaction ID follows the 4-byte magic cookie.
             request.message[8..20].to_vec()
@@ -617,6 +624,39 @@ mod tests {
         }
     }
 
+    #[test]
+    fn loopback_is_not_used_for_a_remote_server_if_another_address_is_bound() {
+        let clients = |local_addrs: &[&str], url: &str| {
+            let mut gatherer = RTCStunGatherer::new(
+                local_addrs.iter().map(|a| a.parse().unwrap()).collect(),
+                vec![RTCIceServer::default().with_urls(vec![url.to_owned()])],
+                RTCIceTransportPolicy::All,
+                Arc::new(MockRuntime::new()),
+            );
+            futures::executor::block_on(gatherer.gather()).unwrap();
+            let mut used: Vec<_> = gatherer
+                .stun_clients
+                .keys()
+                .map(|key| key.local_addr.to_string())
+                .collect();
+            used.sort();
+            used
+        };
+        let (loopback, lan) = ("127.0.0.1:5000", "192.0.2.1:5000");
+        let remote = "stun:192.0.2.2:3478";
+        assert_eq!(clients(&[loopback, lan], remote), [lan]);
+        assert_eq!(clients(&[loopback], remote), [loopback]);
+        assert_eq!(
+            clients(&[loopback, "[2001:db8::1]:5000"], remote),
+            [loopback],
+            "an address of the other family cannot take its place"
+        );
+        assert_eq!(
+            clients(&[loopback, lan], "stun:127.0.0.1:3478"),
+            [loopback, lan]
+        );
+    }
+
     #[test]
     fn unmatched_server_completes_without_transactions() {
         let mut gatherer = RTCStunGatherer::new(
```

**File**: `src/peer_connection/transport/turn_relayer.rs` (modified, +23/-0)
```diff
@@ -797,6 +797,9 @@ impl RTCTurnRelayer {
                     );
                     continue;
                 };
+                if super::skips_server(local_addr, peer_addr, &self.local_addrs) {
+                    continue;
+                }
 
                 let key = FiveTuple::new(local_addr, peer_addr, TransportProtocol::UDP);
                 if self.clients.contains_key(&key) {
@@ -3080,6 +3083,26 @@ pub(crate) mod tests {
         SocketAddr::new(IpAddr::V4(Ipv4Addr::LOCALHOST), 50000)
     }
 
+    /// A loopback socket cannot send to a remote server, which would be reported as an error of
+    /// the server although another address reaches it.
+    #[test]
+    fn loopback_is_not_used_for_a_remote_server_if_another_address_is_bound() {
+        let lan: SocketAddr = "192.0.2.1:50001".parse().unwrap();
+        let remote = || Resolution::Resolved(vec!["192.0.2.2:3478".parse().unwrap()]);
+        let clients = |local_addrs: Vec<SocketAddr>, server: fn() -> Resolution| {
+            let mut relayer = turn_relayer_with(local_addrs, &[&udp_url()]);
+            gather_resolving_to(&mut relayer, server);
+            let mut used: Vec<_> = relayer.clients.keys().map(|key| key.local_addr).collect();
+            used.sort();
+            used
+        };
+        let loopback = local_udp_addr();
+        assert_eq!(clients(vec![loopback, lan], remote), [lan]);
+        assert_eq!(clients(vec![loopback], remote), [loopback]);
+        let local = || Resolution::Resolved(vec![turn_server()]);
+        assert_eq!(clients(vec![loopback, lan], local), [loopback, lan]);
+    }
+
     fn turn_relayer_with(local_addrs: Vec<SocketAddr>, urls: &[&str]) -> RTCTurnRelayer {
         RTCTurnRelayer::new(
             local_addrs,
```

**File**: `tests/wildcard_bind_expands_interfaces.rs` (modified, +32/-2)
```diff
@@ -21,7 +21,7 @@ use webrtc::peer_connection::{
 };
 use webrtc::runtime::{Sender, channel};
 
-use rtc::peer_connection::configuration::setting_engine::SettingEngineBuilder;
+use rtc::peer_connection::configuration::setting_engine::{SettingEngine, SettingEngineBuilder};
 use rtc::shared::ifaces::ifaces;
 
 mod common;
@@ -95,12 +95,17 @@ fn udp_host_candidates(sdp: &str) -> Vec<(IpAddr, u16)> {
 
 /// Gather on a wildcard and return the UDP host candidate addresses it produced.
 async fn gather_on(udp_addr: &str) -> Result<BTreeSet<IpAddr>> {
+    gather_with(udp_addr, SettingEngineBuilder::new().build()).await
+}
+
+/// [`gather_on`] with the given settings.
+async fn gather_with(udp_addr: &str, settings: SettingEngine) -> Result<BTreeSet<IpAddr>> {
     let (gather_tx, mut gather_rx) = channel::<()>(1);
 
     let pc = PeerConnectionBuilder::new()
         .with_handler(Arc::new(Handler { gather_tx }))
         .with_runtime(runtime())
-        .with_setting_engine(SettingEngineBuilder::new().build())
+        .with_setting_engine(settings)
         .with_udp_addrs(vec![udp_addr.to_string()])
         .build()
         .await?;
@@ -240,6 +245,26 @@ async fn concrete_address_binds_only_itself() -> Result<()> {
     Ok(())
 }
 
+/// `with_include_loopback_candidate(true)` makes a wildcard gather loopback too (webrtc#1040).
+async fn wildcard_gathers_loopback_if_included() -> Result<()> {
+    let loopback: IpAddr = "127.0.0.1".parse().unwrap();
+    let included = || SettingEngineBuilder::new().with_include_loopback_candidate(true);
+
+    let gathered = gather_with("0.0.0.0:0", included().build()).await?;
+    assert!(gathered.contains(&loopback), "no loopback in {gathered:?}");
+    assert!(
+        gathered.is_superset(&usable_ipv4_interfaces()),
+        "loopback comes on top of the other interfaces: {gathered:?}"
+    );
+
+    let only_loopback = included().with_ip_filter(move |ip| ip == loopback).build();
+    assert_eq!(
+        gather_with("0.0.0.0:0", only_loopback).await?,
+        BTreeSet::from([loopback])
+    );
+    Ok(())
+}
+
 #[test]
 fn test_wildcard_gathers_interface_host_candidates() {
     block_on(wildcard_gathers_interface_host_candidates()).unwrap();
@@ -250,6 +275,11 @@ fn test_ice_restart_re_enumerates_interfaces() {
     block_on(ice_restart_re_enumerates_interfaces()).unwrap();
 }
 
+#[test]
+fn test_wildcard_gathers_loopback_if_included() {
+    block_on(wildcard_gathers_loopback_if_included()).unwrap();
+}
+
 #[test]
 fn test_concrete_address_binds_only_itself() {
     block_on(concrete_address_binds_only_itself()).unwrap();
```

#### Recent Merged Pull Requests:
- **PR #1071** (2026-12-27): perf(driver): send the RTP packets that are queued together (@patrick-immometrica)
- **PR #1070** (2026-12-27): fix(rtp_transceiver): unbind the sender's track when the transceiver stops (@patrick-immometrica)
- **PR #1069** (2026-12-27): fix(driver): count packets dropped for an unread track instead of logging each one (@patrick-immometrica)
- **PR #1068** (2026-12-27): [v0.17.x] sctp: refuse a write that the reset of its stream overtook (@matmen)
- **PR #1067** (2026-12-27): [v0.17.x] sctp: follow a held stream reset with this side's own reset (@matmen)
- **PR #1066** (2026-12-25): Open ICE-TCP connections without a TCP listener (@rainliu)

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

## X. rtp_transceiver): unbind the sender's track when the transceiver stops

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in webrtc-rs/webrtc. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b17dc640`: rtp_transceiver): unbind the sender's track when the transceiver stops. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- **Breaking:** `TrackLocal::bind` takes only a `TrackLocalContext`, which includes the receiver of the track's events, and
  `TrackLocal::unbind` takes the one that the track was bound with. It does nothing if the track has been bound again since.
- A transceiver that stops unbinds the track of its sender, whether the application stopped it or a
  description rejected its media section. `write_rtp` kept returning `Ok` for packets that were then
  dropped with an error in the log, and `TrackLocal::poll` never ended.
- A track that has been added again, or to another connection, stays bound when its former transceiver
  stops or its former sender is removed. `remove_track` with the sender of a stopped transceiver does nothing,
  as in W3C webrtc-pc.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b17dc640` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

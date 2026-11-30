# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "5e3351a8",
  "license": "NOASSERTION",
  "timestamp": "2026-11-30T02:54:48.654Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `5e3351a8`).  
> **License**: NOASSERTION | **Timestamp**: `2026-11-30T02:54:48.654Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-30T02:54:46.891Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3137 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/benches/transport/allocation_overhead.rs`
```
//! Allocation overhead microbenchmarks
//!
//! Measures the specific allocation patterns we're optimizing:
//! 1. Arc<[u8]> vs Box<[u8]> for packet data
//! 2. Vec::split_off vs Bytes::slice for stream fragmentation

use bytes::Bytes;
use criterion::{BenchmarkId, Criterion, Throughput};
use std::hint::black_box;
use std::sync::Arc;

/// Maximum packet data size (same as transport layer MAX_PACKET_SIZE)
const MAX_PACKET_SIZE: usize = 1200;

/// Largest payload one packet carries: MAX_PACKET_SIZE minus the packet-type
/// byte, the 12-byte nonce and the 16-byte tag (the transport's MAX_DATA_SIZE).
const MAX_PAYLOAD_SIZE: usize = MAX_PACKET_SIZE - 1 - 12 - 16;

/// Fragment size for stream tests (same as MAX_DATA_SIZE - overhead)
const FRAGMENT_SIZE: usize = 1130;

/// Benchmark Arc<[u8]> vs Box<[u8]> creation from a buffer
///
/// This simulates what happens in `prepared_send()`:
/// - Current: `self.data[..self.size].into()` creates Arc<[u8]>
/// - Proposed: Same but creates Box<[u8]>
pub fn bench_packet_allocation(c: &mut Criterion) {
    let mut group = c.benchmark_group("allocation/packet_data");

    // Pre-allocate a buffer like PacketData does
    let buffer: [u8; MAX_PACKET_SIZE] = [0xAB; MAX_PACKET_SIZE];
    let sizes = [64, 256, 1024, MAX_PACKET_SIZE];

    for &size in &sizes {
        group.throughput(Throughput::Elements(1));

        // Current: Arc<[u8]>
        group.bench_with_input(BenchmarkId::new("arc", size), &size, |b, &sz| {
            b.iter(|| {
                let arc: Arc<[u8]> = buffer[..sz].into();
                black_box(arc)
            });
        });

        // Proposed: Box<[u8]>
        group.bench_with_input(BenchmarkId::new("box", size), &size, |b, &sz| {
            b.iter(|| {
                let boxed: Box<[u8]> = buffer[..sz].into();
                black_box(boxed)
            });
        });

        // Alternative: Vec<u8>
        group.bench_with_input(BenchmarkId::new("vec", size), &size, |b, &sz| {
            b.iter(|| {
                let vec: Vec<u8> = buffer[..sz].to_vec();
                black_box(vec)
            });
        });
    }

    group.finish();
}

/// Benchmark Vec::split_off vs Bytes::slice for stream fragmentation
///
/// This simulates what happens in send_stream():
/// - Current: `stream_to_send.split_off(MAX_DATA_SIZE)` allocates a new Vec
/// - Proposed: `stream_to_send.slice(..MAX_DATA_SIZE)` is zero-copy
pub fn bench_fragmentation(c: &mut Criterion) {
    let mut group = c.benchmark_group("allocation/fragmentation");

    // Test with various stream sizes (number of fragments)
    let stream_sizes: [(usize, &str); 4] = [
        (4 * 1024, "4KB"),     // ~3 fragments
        (64 * 1024, "64KB"),   // ~45 fragments
        (256 * 1024, "256KB"), // ~180 fragments
        (1024 * 1024, "1MB"),  // ~720 fragments
    ];

    for (size, label) in stream_sizes {
        let num_fragments = size.div_ceil(FRAGMENT_SIZE);
        group.throughput(Throughput::Elements(num_fragments as u64));

        // Current: Vec::split_off (allocates per fragment)
        group.bench_with_input(BenchmarkId::new("vec_split_off", label), &size, |b, &sz| {
            b.iter(|| {
                let mut stream = vec![0xABu8; sz];
                let mut fragments = Vec::new();

                while !stream.is_empty() {
                    let split_at = stream.len().min(FRAGMENT_SIZE);
                    let rest = if stream.len() > split_at {
                        let mut rest = stream.split_off(split_at);
                        std::mem::swap(&mut stream, &mut rest);
                        rest
                    } else {
                        std::mem::take(&mut stream)
                    };
                    fragments.push(rest);
                }

                black_box(fragments)
            });
        });

        // Proposed: Bytes::slice (zero-copy)
        group.bench_with_input(BenchmarkId::new("bytes_slice", label), &size, |b, &sz| {
            b.iter(|| {
                let stream = Bytes::from(vec![0xABu8; sz]);
                let mut fragments = Vec::new();
                let mut offset = 0;

                while offset < stream.len() {
                    let end = (offset + FRAGMENT_SIZE).min(stream.len());
                    fragments.push(stream.slice(offset..end));
                    offset = end;
                }

                black_box(fragments)
            });
        });

        // Also test pre-allocated Bytes (simulates if caller provides Bytes)
        group.bench_with_input(
            BenchmarkId::new("bytes_slice_preallocated", label),
            &size,
            |b, &sz| {
                // Pre-allocate outside the benchmark loop
                let stream = Bytes::from(vec![0xABu8; sz]);

                b.iter(|| {
                    let mut fragments = Vec::new();
                    let mut offset = 0;

                    while offset < stream.len() {
                        let end = (offset + FRAGMENT_SIZE).min(stream.len());
                        fragments.push(stream.slice(offset..end));
                        offset = end;
                    }

                    black_box(fragments)
                });
            },
        );
    }

    group.finish();
}

/// Benchmark the full packet preparation path
///
/// Simulates the complete flow: serialize -> encrypt -> prepare for send
/// This helps measure the relative contribution of allocation overhead.
pub fn bench_packet_preparation(c: &mut Criterion) {
    use aes_gcm::{Aes128Gcm, KeyInit, aead::AeadInPlace};

    let mut group = c.benchmark_group("allocation/packet_preparation");

    let key: [u8; 16] = [0x42u8; 16];
    let cipher = Aes128Gcm::new(&key.into());
    let nonce: [u8; 12] = [0u8; 12];

    let sizes = [64, 256, 1024, MAX_PAYLOAD_SIZE];

    for &size in &sizes {
        group.throughput(Throughput::Bytes(size as u64));

        // Current path: encrypt in place, then create Arc
        group.bench_with_input(
            BenchmarkId::new("encrypt_then_arc", size),
            &size,
            |b, &sz| {
                let mut buffer = [0u8; MAX_PACKET_SIZE];
                buffer[12..12 + sz].fill(0xAB);

                b.iter(|| {
                    // Reset buffer
                    buffer[12..12 + sz].fill(0xAB);

                    // Encrypt in place
                    let tag = cipher
                        .encrypt_in_place_detached((&nonce).into(), &[], &mut buffer[12..12 + sz])
                        .unwrap();

                    // Copy nonce and tag
                    buffer[..12].copy_from_slice(&nonce);
                    buffer[12 + sz..12 + sz + 16].copy_from_slice(&tag);

                    // Create Arc (current behavior)
                    let packet_size = 12 + sz + 16;
                    let arc: Arc<[u8]> = buffer[..packet_size].into();
                    black_box(arc)
                });
            },
        );

        // Proposed path: encrypt in place, then create Box
        group.bench_with_input(
            BenchmarkId::new("encrypt_then_box", size),
            &size,
            |b, &sz| {
                let mut buffer = [0u8; MAX_PACKET_SIZE];
                buffer[12..12 + sz].fill(0xAB);

                b.iter(|| {
                    // Reset buffer
                    buffer[12..12 + sz].fill(0xAB);

                    // Encrypt in place
                    let tag = cipher
                        .encrypt_in_place_detached((&nonce).into(), &[], &mut buffer[12..12 + sz])
                        .unwrap();

                    // Copy nonce and tag
                    buffer[..12].copy_from_slice(&nonce);
                    buffer[12 + sz..12 + sz + 16].copy_from_slice(&tag);

                    // Create Box (proposed behavior)
                    let packet_size = 12 + sz + 16;
                    let boxed: Box<[u8]> = buffer[..packet_size].into();
                    black_box(boxed)
                });
            },
        );
    }

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/blackbox.rs`
```
//! Transport Layer Benchmarks (Blackbox) with VirtualTime
//!
//! These benchmarks test the actual Freenet transport code (PeerConnection,
//! connection_handler, encryption) with mock sockets and VirtualTime.
//!
//! Uses VirtualTime for instant execution of network operations.
//! Expected runtime: ~30 seconds (vs ~5-10 minutes with real time)
//!
//! What's measured:
//! - Message throughput: Full pipeline (serialize → encrypt → channel → decrypt)
//! - Connection establishment: Full handshake timing

use criterion::{BenchmarkId, Criterion, Throughput};
use dashmap::DashMap;
use freenet::simulation::{TimeSource, VirtualTime};
use freenet::transport::mock_transport::{Channels, PacketDelayPolicy, PacketDropPolicy};
use std::hint::black_box as std_black_box;
use std::sync::Arc;
use std::time::Duration;

use super::common::create_peer_pair_with_virtual_time;

/// Benchmark connection establishment between two mock peers with VirtualTime.
///
/// This measures the full handshake: key exchange, encryption setup, etc.
/// With VirtualTime, handshakes complete instantly while tracking virtual elapsed time.
pub fn bench_connection_establishment(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(2)
        .enable_all()
        .build()
        .unwrap();

    let time_source = VirtualTime::new();

    let mut group = c.benchmark_group("transport/connection");
    group.sample_size(10);

    let ts = time_source.clone();
    group.bench_function("establish", |b| {
        b.to_async(&rt).iter_custom(|iters| {
            let ts = ts.clone();
            async move {
                let mut total_virtual_time = Duration::ZERO;

                for _ in 0..iters {
                    let channels: Channels = Arc::new(DashMap::new());

                    // Create peers with VirtualTime
                    let (peer_a_pub, mut peer_a, peer_a_addr) =
                        match freenet::transport::mock_transport::create_mock_peer_with_virtual_time(
                            PacketDropPolicy::ReceiveAll,
                            PacketDelayPolicy::NoDelay,
                            channels.clone(),
                            ts.clone(),
                        )
                        .await
                        {
                            Ok(p) => p,
                            Err(e) => {
                                eprintln!("establish peer_a creation failed: {:?}", e);
                                continue;
                            }
                        };

                    let (peer_b_pub, mut peer_b, peer_b_addr) =
                        match freenet::transport::mock_transport::create_mock_peer_with_virtual_time(
                            PacketDropPolicy::ReceiveAll,
                            PacketDelayPolicy::NoDelay,
                            channels,
                            ts.clone(),
                        )
                        .await
                        {
                            Ok(p) => p,
                            Err(e) => {
                                eprintln!("establish peer_b creation failed: {:?}", e);
                                continue;
                            }
                        };

                    let start_virtual = ts.now_nanos();

                    // Establish connection from both sides
                    let (conn_a_inner, conn_b_inner) = futures::join!(
                        peer_a.connect(peer_b_pub, peer_b_addr),
                        peer_b.connect(peer_a_pub, peer_a_addr),
                    );
                    let (conn_a, conn_b) = futures::join!(conn_a_inner, conn_b_inner);

                    let end_virtual = ts.now_nanos();
                    total_virtual_time +=
                        Duration::from_nanos(end_virtual.saturating_sub(start_virtual));

                    // Connection established - drop the connections
                    drop(conn_a.ok());
                    drop(conn_b.ok());
                }

                total_virtual_time
            }
        });
    });

    group.finish();
}

/// Benchmark message throughput between two connected mock peers with VirtualTime.
///
/// This measures the full pipeline: serialize → encrypt → channel → decrypt → deserialize
/// With VirtualTime, all operations complete instantly while tracking virtual elapsed time.
pub fn bench_message_throughput(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();

    let time_source = VirtualTime::new();

    let mut group = c.benchmark_group("transport/throughput");
    group.sample_size(10);

    // Test different message sizes
    for &size in &[64, 256, 1024, 1364] {
        group.throughput(Throughput::Bytes(size as u64));

        let ts = time_source.clone();
        group.bench_with_input(BenchmarkId::new("bytes", size), &size, |b, &sz| {
            b.to_async(&rt).iter_custom(|iters| {
                let ts = ts.clone();
                async move {
                    let mut total_virtual_time = Duration::ZERO;

                    for _ in 0..iters {
                        let channels: Channels = Arc::new(DashMap::new());
                        let message = vec![0xABu8; sz];

                        // Create peers with VirtualTime
                        let mut peers = create_peer_pair_with_virtual_time(
                            channels,
                            Duration::ZERO,
                            ts.clone(),
                        )
                        .await
                        .connect()
                        .await;

                        let start_virtual = ts.now_nanos();

                        // Send and receive message
                        if let Err(e) = peers.conn_a.send(message).await {
                            eprintln!("throughput send failed: {:?}", e);
                            continue;
                        }
                        match peers.conn_b.recv().await {
                            Ok(received) => {
                                std_black_box(received);
                            }
                            Err(e) => {
                                eprintln!("throughput recv failed: {:?}", e);
                                continue;
                            }
                        }

                        let end_virtual = ts.now_nanos();
                        total_virtual_time +=
                            Duration::from_nanos(end_virtual.saturating_sub(start_virtual));
                    }

                    total_virtual_time
                }
            });
        });
    }

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/common.rs`
```
//! Common utilities for transport benchmarks
//!
//! This module provides shared helpers to reduce duplication across benchmark files.
//! Key abstractions:
//! - `ConnectedPeerPair`: Encapsulates peer creation + connection establishment
//! - Runtime/throughput/formatting utilities
//!
//! ## Usage
//!
//! ```rust,ignore
//! use common::{create_connected_peers, ConnectedPeerPair};
//!
//! // Simple case - instant connection
//! let ConnectedPeerPair { mut conn_a, mut conn_b, .. } = create_connected_peers().await;
//!
//! // With delay
//! let mut peers = create_connected_peers_with_delay(Duration::from_millis(2)).await;
//! peers.warmup(5, 1024).await; // 5 warmup transfers of 1KB each
//! ```

use criterion::measurement::{Measurement, ValueFormatter};
use dashmap::DashMap;
use freenet::simulation::{RealTime, TimeSource, VirtualTime};
use freenet::transport::congestion_control::{CongestionControlAlgorithm, CongestionControlConfig};
use freenet::transport::mock_transport::{
    Channels, MockSocket, PacketDelayPolicy, PacketDropPolicy, create_mock_peer,
    create_mock_peer_with_congestion_config, create_mock_peer_with_delay,
    create_mock_peer_with_virtual_time,
};
use freenet::transport::{OutboundConnectionHandler, PeerConnection, TransportPublicKey};
use std::net::SocketAddr;
use std::sync::Arc;
use std::time::Duration;

// =============================================================================
// Runtime Creation
// =============================================================================

/// Create a multi-threaded tokio runtime for benchmarks
///
/// Uses 4 worker threads which is suitable for most benchmark scenarios.
pub fn create_benchmark_runtime() -> tokio::runtime::Runtime {
    tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .expect("Failed to create benchmark runtime")
}

// =============================================================================
// Congestion Control Configuration
// =============================================================================

/// Get the congestion control algorithm from environment variable.
///
/// Set `FREENET_CONGESTION_ALGO` to:
/// - `fixedrate` or `fixed` - Use FixedRate (10 Mbps per connection)
/// - `bbr` or `BBR` - Use BBR (Bottleneck Bandwidth and RTT)
/// - `ledbat` or `LEDBAT` - Use LEDBAT++ (Low Extra Delay Background Transport)
///
/// If not set, defaults to `CongestionControlAlgorithm::default()` (production default).
///
/// ## Example
///
/// ```bash
/// # Run benchmarks with BBR for comparison
/// FREENET_CONGESTION_ALGO=bbr cargo bench --bench transport_ci
///
/// # Run benchmarks with production default
/// cargo bench --bench transport_ci
/// ```
pub fn get_congestion_algorithm() -> CongestionControlAlgorithm {
    match std::env::var("FREENET_CONGESTION_ALGO")
        .unwrap_or_default()
        .to_lowercase()
        .as_str()
    {
        "ledbat" => CongestionControlAlgorithm::Ledbat,
        "bbr" => CongestionControlAlgorithm::Bbr,
        "fixedrate" | "fixed" | "" => CongestionControlAlgorithm::default(),
        other => {
            eprintln!(
                "Warning: Unknown FREENET_CONGESTION_ALGO value '{}', using default",
                other
            );
            CongestionControlAlgorithm::default()
        }
    }
}

/// Get the congestion control configuration from environment variable.
///
/// Returns the appropriate `CongestionControlConfig` based on `FREENET_CONGESTION_ALGO`.
/// This is a convenience wrapper around `get_congestion_algorithm()`.
pub fn get_congestion_config() -> CongestionControlConfig {
    CongestionControlConfig::new(get_congestion_algorithm())
}

/// Print the current congestion control configuration.
///
/// Call this at the start of benchmark runs to show which algorithm is being tested.
pub fn print_congestion_config() {
    let algo = get_congestion_algorithm();
    eprintln!(
        "Benchmark congestion control: {} (set FREENET_CONGESTION_ALGO to switch)",
        algo
    );
}

// =============================================================================
// Peer Creation & Connection
// =============================================================================

/// Unconnected peer pair
///
/// Created by `create_peer_pair()` functions. Call `.connect()` to establish
/// bidirectional connections and get a `ConnectedPeerPair`.
///
/// Generic over `TS: TimeSource` to support both RealTime (wall-clock) and
/// VirtualTime (instant simulation) timing modes.
pub struct PeerPair<TS: TimeSource = RealTime> {
    pub peer_a_pub: TransportPublicKey,
    pub peer_a: OutboundConnectionHandler<MockSocket, TS>,
    pub peer_a_addr: SocketAddr,
    pub peer_b_pub: TransportPublicKey,
    pub peer_b: OutboundConnectionHandler<MockSocket, TS>,
    pub peer_b_addr: SocketAddr,
    /// Keep channels alive - dropping this closes MockSocket inbound channels
    #[allow(dead_code)]
    channels: Channels,
}

/// Connected peer pair ready for data transfer
///
/// Encapsulates both connections and their peer handlers. The channels map
/// MUST be kept alive - dropping it closes the MockSocket inbound channels
/// which causes the listener tasks to exit and `ConnectionClosed` errors.
///
/// Generic over `TS: TimeSource` to support both RealTime (wall-clock) and
/// VirtualTime (instant simulation) timing modes.
///
/// ## Example
///
/// ```rust,ignore
/// let ConnectedPeerPair { mut conn_a, mut conn_b, .. } = create_connected_peers().await;
/// conn_a.send(message).await.unwrap();
/// let received: Vec<u8> = conn_b.recv().await.unwrap();
/// ```
pub struct ConnectedPeerPair<TS: TimeSource = RealTime> {
    pub conn_a: PeerConnection<MockSocket, TS>,
    pub conn_b: PeerConnection<MockSocket, TS>,
    /// Must keep peer_a alive for send_queue channel
    #[allow(dead_code)]
    peer_a: OutboundConnectionHandler<MockSocket, TS>,
    /// Must keep peer_b alive for send_queue channel
    #[allow(dead_code)]
    peer_b: OutboundConnectionHandler<MockSocket, TS>,
    /// Keep channels alive - dropping this closes MockSocket inbound channels
    #[allow(dead_code)]
    channels: Channels,
}

impl PeerPair<RealTime> {
    /// Establish bidirectional connections between peers (RealTime variant)
    ///
    /// This performs the connection handshake and returns a `ConnectedPeerPair`
    /// ready for data transfer.
    pub async fn connect(mut self) -> ConnectedPeerPair<RealTime> {
        let (conn_a_inner, conn_b_inner) = futures::join!(
            self.peer_a.connect(self.peer_b_pub, self.peer_b_addr),
            self.peer_b.connect(self.peer_a_pub, self.peer_a_addr),
        );
        let (conn_a, conn_b) = futures::join!(conn_a_inner, conn_b_inner);
        let (conn_a, conn_b) = (conn_a.expect("connect A"), conn_b.expect("connect B"));

        ConnectedPeerPair {
            conn_a,
            conn_b,
            peer_a: self.peer_a,
            peer_b: self.peer_b,
            channels: self.channels,
        }
    }
}

impl PeerPair<VirtualTime> {
    /// Establish bidirectional connections between peers (VirtualTime variant)
    ///
    /// This performs the connection handshake and returns a `ConnectedPeerPair`
    /// ready for data transfer. Uses VirtualTime for instant delay simulation.
    pub async fn connect(mut self) -> ConnectedPeerPair<VirtualTime> {
        let (conn_a_inner, conn_b_inner) = futures::join!(
            self.peer_a.connect(self.peer_b_pub, self.peer_b_addr),
            self.peer_b.connect(self.peer_a_pub, self.peer_a_addr),
        );
        let (conn_a, conn_b) = futures::join!(conn_a_inner, conn_b_inner);
        let (conn_a, conn_b) = (conn_a.expect("connect A"), conn_b.expect("connect B"));

        ConnectedPeerPair {
            conn_a,
            conn_b,
            peer_a: self.peer_a,
            peer_b: self.peer_b,
            channels: self.channels,
        }
    }
}

impl<TS: TimeSource> ConnectedPeerPair<TS> {
    /// Warmup the connection with N transfers to stabilize LEDBAT cwnd
    ///
    /// Performs `iterations` send/receive cycles to allow LEDBAT congestion
    /// control to reach steady state before measurements begin.
    ///
    /// Returns the number of successful warmup iterations. If warmup fails
    /// early, benchmarks can still proceed (the connection may be less stable).
    ///
    /// ## Example
    ///
    /// ```rust,ignore
    /// let mut peers = create_connected_peers().await;
    /// let completed = peers.warmup(5, 65536).await; // 5 x 64KB warmup transfers
    /// ```
    pub async fn warmup(&mut self, iterations: usize, message_size: usize) -> usize {
        let mut completed = 0;
        for i in 0..iterations {
            let msg = vec![0xABu8; message_size];
            if let Err(e) = self.conn_a.send(msg).await {
                eprintln!("Warmup send {} failed: {:?}", i, e);
                break;
            }
            match self.conn_b.recv().await {
                Ok(_) => completed += 1,
                Err(e) => {
                    eprintln!("Warmup recv {} failed: {:?}", i, e);
                    break;
                }
            }
        }
        completed
    }

    /// Get mutable references to both connections
    ///
    /// Useful when you need to pass connections separately to different tasks.
    pub fn connections_mut(
        &mut self,
    ) -> (
        &mut PeerConnection<MockSocket, TS>,
        &mut PeerConnection<MockSocket, TS>,
    ) {
        (&mut self.conn_a, &mut self.conn_b)
    }
}

/// Create a new pair of mock peers with no delay
pub async fn create_peer_pair(channels: Channels) -> PeerPair {
    let (peer_a_pub, peer_a, peer_a_addr) =
        create_mock_peer(PacketDropPolicy::ReceiveAll, channels.clone())
            .await
            .expect("create peer A");

    let (peer_b_pub, peer_b, peer_b_addr) =
        create_mock_peer(PacketDropPolicy::ReceiveAll, channels.clon
```

### Core Architecture Module: `crates/core/benches/transport/ledbat_validation.rs`
```
//! LEDBAT Validation Benchmarks with VirtualTime
//!
//! These benchmarks test LEDBAT congestion control behavior with separate
//! cold start and warm connection measurements.
//!
//! Uses VirtualTime for instant execution of network operations.
//! Expected runtime: ~30 seconds (vs ~5-10 minutes with real time)
//!
//! **Design principles:**
//! - Cold start: Create new connection per iteration (measures connection + transfer)
//! - Warm connection: Reuse connection across iterations (measures pure transfer)
//! - Keep OutboundConnectionHandler alive to prevent channel closure

use criterion::{Criterion, Throughput};
use dashmap::DashMap;
use freenet::simulation::{TimeSource, VirtualTime};
use freenet::transport::mock_transport::Channels;
use std::hint::black_box as std_black_box;
use std::sync::Arc;
use std::time::Duration;

use super::common::{SMALL_SIZES, create_peer_pair_with_virtual_time, spawn_auto_advance_task};

/// Cold start benchmark with VirtualTime: measures connection establishment + transfer
///
/// Each iteration creates a fresh connection, measuring real cold-start behavior.
/// With VirtualTime, connection handshakes complete instantly.
pub fn bench_large_transfer_validation(c: &mut Criterion) {
    // Use multi-threaded runtime to allow packet delivery to proceed concurrently
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();

    let mut group = c.benchmark_group("ledbat/cold_start");
    group.sample_size(10);

    // Test multiple sizes: 1KB, 4KB, 16KB
    for &(size, name) in SMALL_SIZES {
        group.throughput(Throughput::Bytes(size as u64));

        group.bench_function(name, |b| {
            b.to_async(&rt).iter_custom(|iters| {
                async move {
                    // Create FRESH VirtualTime for each iter_custom call
                    let ts = VirtualTime::new();

                    // Spawn auto-advance task BEFORE connection - handshake has
                    // VirtualTime-dependent timeouts that require time to advance
                    let auto_advance = spawn_auto_advance_task(ts.clone());

                    let channels: Channels = Arc::new(DashMap::new());
                    let mut peers =
                        create_peer_pair_with_virtual_time(channels, Duration::ZERO, ts.clone())
                            .await
                            .connect()
                            .await;

                    let mut total_virtual_time = Duration::ZERO;

                    for _ in 0..iters {
                        let message = vec![0xABu8; size];
                        let start_virtual = ts.now_nanos();

                        // Transfer
                        if let Err(e) = peers.conn_a.send(message).await {
                            eprintln!("ledbat_cold send failed: {:?}", e);
                            continue;
                        }
                        match peers.conn_b.recv().await {
                            Ok(received) => {
                                std_black_box(received);
                            }
                            Err(e) => {
                                eprintln!("ledbat_cold recv failed: {:?}", e);
                                continue;
                            }
                        }

                        let end_virtual = ts.now_nanos();
                        total_virtual_time +=
                            Duration::from_nanos(end_virtual.saturating_sub(start_virtual));
                    }

                    // Stop the auto-advance task
                    auto_advance.abort();

                    total_virtual_time
                }
            });
        });
    }

    group.finish();
}

/// Warm connection benchmark with VirtualTime: measures pure transfer throughput
///
/// Connection is established once with warmup, then measures steady-state throughput.
/// With VirtualTime, all operations complete instantly while tracking virtual elapsed time.
pub fn bench_1mb_transfer_validation(c: &mut Criterion) {
    // Use multi-threaded runtime to allow packet delivery to proceed concurrently
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(4)
        .enable_all()
        .build()
        .unwrap();

    let mut group = c.benchmark_group("ledbat/warm_connection");
    group.sample_size(10);

    // Test multiple sizes: 1KB, 4KB, 16KB
    for &(size, name) in SMALL_SIZES {
        group.throughput(Throughput::Bytes(size as u64));

        group.bench_function(name, |b| {
            b.to_async(&rt).iter_custom(|iters| {
                async move {
                    // Create FRESH VirtualTime for each iter_custom call
                    let ts = VirtualTime::new();

                    // Spawn auto-advance task BEFORE connection - handshake has
                    // VirtualTime-dependent timeouts that require time to advance
                    let auto_advance = spawn_auto_advance_task(ts.clone());

                    let channels: Channels = Arc::new(DashMap::new());
                    let mut peers =
                        create_peer_pair_with_virtual_time(channels, Duration::ZERO, ts.clone())
                            .await
                            .connect()
                            .await;

                    let mut total_virtual_time = Duration::ZERO;

                    // Warmup: 5 transfers to stabilize LEDBAT cwnd
                    for i in 0..5 {
                        let warmup_msg = vec![0xABu8; size];
                        if let Err(e) = peers.conn_a.send(warmup_msg).await {
                            eprintln!("ledbat warmup send {} failed: {:?}", i, e);
                            break;
                        }
                        match peers.conn_b.recv().await {
                            Ok(_) => {}
                            Err(e) => {
                                eprintln!("ledbat warmup recv {} failed: {:?}", i, e);
                                break;
                            }
                        }
                    }

                    // Measured iterations
                    for _ in 0..iters {
                        let message = vec![0xABu8; size];
                        let start_virtual = ts.now_nanos();

                        if let Err(e) = peers.conn_a.send(message).await {
                            eprintln!("ledbat_warm send failed: {:?}", e);
                            continue;
                        }
                        match peers.conn_b.recv().await {
                            Ok(received) => {
                                std_black_box(received);
                            }
                            Err(e) => {
                                eprintln!("ledbat_warm recv failed: {:?}", e);
                                continue;
                            }
                        }

                        let end_virtual = ts.now_nanos();
                        total_virtual_time +=
                            Duration::from_nanos(end_virtual.saturating_sub(start_virtual));
                    }

                    // Stop the auto-advance task
                    auto_advance.abort();

                    total_virtual_time
                }
            });
        });
    }

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/level0.rs`
```
//! Level 0: Pure Logic - ZERO noise path
//!
//! These benchmarks have:
//! - No async runtime
//! - No tracing (even disabled tracing has macro overhead)
//! - No allocation in hot path
//! - Pre-computed inputs
//! - Deterministic operations

use criterion::{BenchmarkId, Criterion, Throughput};
use std::hint::black_box as std_black_box;

use aes_gcm::{
    Aes128Gcm,
    aead::{AeadInPlace, KeyInit},
};

/// Payload sizes to benchmark (bytes)
const PAYLOAD_SIZES: &[usize] = &[
    64,   // Tiny message
    256,  // Small message
    1024, // 1KB
    1171, // Max single-packet payload: 1200 - type byte - nonce - tag
];

/// AES-GCM encryption - the core crypto operation
///
/// This measures ONLY the AES-GCM encrypt operation with:
/// - Pre-allocated buffer (reused)
/// - Pre-computed key and nonce
/// - No allocation, no branching, no logging
pub fn bench_aes_gcm_encrypt(c: &mut Criterion) {
    let mut group = c.benchmark_group("level0/crypto/encrypt");

    // Pre-compute cipher once
    let key: [u8; 16] = [
        0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0a, 0x0b, 0x0c, 0x0d, 0x0e,
        0x0f,
    ];
    let cipher = Aes128Gcm::new(&key.into());

    // Fixed nonce (in real code this would be random, but we're measuring encrypt speed)
    let nonce: [u8; 12] = [0u8; 12];

    for &size in PAYLOAD_SIZES {
        group.throughput(Throughput::Bytes(size as u64));

        // Pre-allocate buffer with extra space for in-place encryption
        let mut buffer = vec![0xABu8; size];

        group.bench_with_input(BenchmarkId::new("aes128gcm", size), &size, |b, &_size| {
            b.iter(|| {
                // Reset buffer (minimal overhead - just memset)
                buffer.fill(0xAB);

                // The actual operation we're measuring
                let tag = cipher
                    .encrypt_in_place_detached(
                        (&nonce).into(),
                        &[], // No AAD
                        &mut buffer,
                    )
                    .expect("encryption failed");

                // Prevent dead code elimination without adding overhead
                std_black_box(&tag);
                std_black_box(&buffer);
            });
        });
    }

    group.finish();
}

/// AES-GCM decryption
pub fn bench_aes_gcm_decrypt(c: &mut Criterion) {
    let mut group = c.benchmark_group("level0/crypto/decrypt");

    let key: [u8; 16] = [
        0x00, 0x01, 0x02, 0x03, 0x04, 0x05, 0x06, 0x07, 0x08, 0x09, 0x0a, 0x0b, 0x0c, 0x0d, 0x0e,
        0x0f,
    ];
    let cipher = Aes128Gcm::new(&key.into());
    let nonce: [u8; 12] = [0u8; 12];

    for &size in PAYLOAD_SIZES {
        group.throughput(Throughput::Bytes(size as u64));

        // Pre-encrypt data to create valid ciphertext
        let mut plaintext = vec![0xABu8; size];
        let tag = cipher
            .encrypt_in_place_detached((&nonce).into(), &[], &mut plaintext)
            .unwrap();
        let ciphertext_template = plaintext.clone();

        // Working buffer for decryption
        let mut buffer = vec![0u8; size];

        group.bench_with_input(BenchmarkId::new("aes128gcm", size), &size, |b, &_size| {
            b.iter(|| {
                // Copy ciphertext (simulates receiving packet)
                buffer.copy_from_slice(&ciphertext_template);

                // The actual operation
                cipher
                    .decrypt_in_place_detached((&nonce).into(), &[], &mut buffer, &tag)
                    .expect("decryption failed");

                std_black_box(&buffer);
            });
        });
    }

    group.finish();
}

/// Nonce generation comparison: random vs counter
///
/// Counter-based nonces are much faster and equally secure for our use case
pub fn bench_nonce_generation(c: &mut Criterion) {
    use std::sync::atomic::{AtomicU64, Ordering};

    let mut group = c.benchmark_group("level0/crypto/nonce");

    // Random nonce generation
    group.bench_function("random", |b| {
        b.iter(|| {
            let nonce: [u8; 12] = rand::random();
            std_black_box(nonce);
        });
    });

    // Counter-based nonce (much faster)
    let counter = AtomicU64::new(0);
    group.bench_function("counter", |b| {
        b.iter(|| {
            let val = counter.fetch_add(1, Ordering::Relaxed);
            let mut nonce = [0u8; 12];
            nonce[..8].copy_from_slice(&val.to_le_bytes());
            std_black_box(nonce);
        });
    });

    // Counter with additional entropy (connection ID in upper bytes)
    group.bench_function("counter_with_connid", |b| {
        let conn_id: u32 = 0x12345678;
        b.iter(|| {
            let val = counter.fetch_add(1, Ordering::Relaxed);
            let mut nonce = [0u8; 12];
            nonce[..8].copy_from_slice(&val.to_le_bytes());
            nonce[8..].copy_from_slice(&conn_id.to_le_bytes());
            std_black_box(nonce);
        });
    });

    group.finish();
}

/// Bincode serialization - measures pure serialization overhead
pub fn bench_serialization(c: &mut Criterion) {
    use serde::{Deserialize, Serialize};

    // Simplified message structure matching SymmetricMessage
    #[derive(Serialize, Deserialize, Clone)]
    struct BenchMessage {
        packet_id: u32,
        confirm_receipt: Vec<u32>,
        payload_type: u8, // Discriminant
        payload: Vec<u8>,
    }

    let mut group = c.benchmark_group("level0/serialization");

    for &size in PAYLOAD_SIZES {
        group.throughput(Throughput::Bytes(size as u64));

        // Pre-create message
        let msg = BenchMessage {
            packet_id: 12345,
            confirm_receipt: vec![1, 2, 3, 4, 5],
            payload_type: 1,
            payload: vec![0xABu8; size],
        };

        // Pre-allocate output buffer
        let mut output_buf = vec![0u8; size + 100]; // Extra for headers

        group.bench_with_input(BenchmarkId::new("serialize", size), &msg, |b, msg| {
            b.iter(|| {
                // Serialize into pre-allocated buffer
                let written = bincode::serialize_into(output_buf.as_mut_slice(), msg).is_ok();
                std_black_box(written);
                std_black_box(&output_buf);
            });
        });

        // Pre-serialize for deserialization bench
        let serialized = bincode::serialize(&msg).unwrap();

        group.bench_with_input(
            BenchmarkId::new("deserialize", size),
            &serialized,
            |b, data| {
                b.iter(|| {
                    let msg: BenchMessage = bincode::deserialize(data).unwrap();
                    std_black_box(msg);
                });
            },
        );
    }

    group.finish();
}

/// Combined encrypt + serialize (full packet creation path)
pub fn bench_packet_creation(c: &mut Criterion) {
    use serde::{Deserialize, Serialize};

    #[derive(Serialize, Deserialize)]
    struct BenchMessage {
        packet_id: u32,
        confirm_receipt: Vec<u32>,
        payload: Vec<u8>,
    }

    let mut group = c.benchmark_group("level0/packet_creation");

    let key: [u8; 16] = [0x42u8; 16];
    let cipher = Aes128Gcm::new(&key.into());
    let nonce: [u8; 12] = [0u8; 12];

    for &size in PAYLOAD_SIZES {
        group.throughput(Throughput::Bytes(size as u64));

        let msg = BenchMessage {
            packet_id: 12345,
            confirm_receipt: vec![1, 2, 3],
            payload: vec![0xABu8; size],
        };

        // Max packet buffer
        let mut packet_buf = vec![0u8; 1500];

        group.bench_with_input(
            BenchmarkId::new("serialize_then_encrypt", size),
            &msg,
            |b, msg| {
                b.iter(|| {
                    // Step 1: Serialize
                    let serialized_len = bincode::serialized_size(msg).unwrap() as usize;
                    bincode::serialize_into(&mut packet_buf[..serialized_len], msg).unwrap();

                    // Step 2: Encrypt in place
                    let tag = cipher
                        .encrypt_in_place_detached(
                            (&nonce).into(),
                            &[],
                            &mut packet_buf[..serialized_len],
                        )
                        .unwrap();

                    std_black_box(&tag);
                    std_black_box(&packet_buf);
                });
            },
        );
    }

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/level1.rs`
```
//! Level 1: Mock I/O - Protocol logic without syscalls
//!
//! Uses tokio channels to simulate network I/O without actual syscalls.
//! Measures: async overhead, channel throughput, protocol state machines

use criterion::{BatchSize, BenchmarkId, Criterion, Throughput};
use std::hint::black_box as std_black_box;
use std::sync::Arc;
use tokio::sync::mpsc;

/// Channel throughput - critical path for packet routing
///
/// Tests different buffer sizes to find optimal configuration
pub fn bench_channel_throughput(c: &mut Criterion) {
    // Create runtime ONCE, outside benchmark
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(2)
        .enable_all()
        .build()
        .unwrap();

    let mut group = c.benchmark_group("level1/channel/throughput");
    group.throughput(Throughput::Elements(1000));

    // Test various buffer sizes
    for buffer_size in [1, 10, 100, 1000] {
        // Pre-create packet data outside the benchmark loop
        let packet: Arc<[u8]> = vec![0u8; 1200].into();

        group.bench_with_input(
            BenchmarkId::new("buffer", buffer_size),
            &buffer_size,
            |b, &buf_size| {
                let packet = packet.clone();
                b.to_async(&rt).iter_batched(
                    // Setup: create channel and clone packet (not measured)
                    || {
                        let p = packet.clone();
                        (mpsc::channel::<Arc<[u8]>>(buf_size), p)
                    },
                    // Routine: send 1000 packets (measured)
                    |((tx, mut rx), packet)| async move {
                        // Spawn receiver
                        let receiver = tokio::spawn(async move {
                            let mut count = 0;
                            while rx.recv().await.is_some() {
                                count += 1;
                            }
                            count
                        });

                        // Send packets
                        for _ in 0..1000 {
                            tx.send(packet.clone()).await.unwrap();
                        }
                        drop(tx); // Close channel

                        let count = receiver.await.unwrap();
                        std_black_box(count);
                    },
                    BatchSize::SmallInput,
                );
            },
        );
    }

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/level2.rs`
```
//! Level 2: Loopback - Real sockets, kernel involved
//!
//! WARNING: Results vary significantly based on:
//! - Kernel version and configuration
//! - CPU frequency scaling
//! - Other system load
//! - Socket buffer sizes

use criterion::{BenchmarkId, Criterion, Throughput};

/// Raw UDP syscall overhead
pub fn bench_udp_syscall(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(1)
        .enable_all()
        .build()
        .unwrap();

    let mut group = c.benchmark_group("level2/udp/syscall");

    // Pre-create socket outside the benchmark
    let socket = rt.block_on(async {
        let socket = tokio::net::UdpSocket::bind("127.0.0.1:0").await.unwrap();
        let addr = socket.local_addr().unwrap();
        socket.connect(addr).await.unwrap();
        socket
    });
    let socket = std::sync::Arc::new(socket);

    // Single send syscall
    let socket_clone = socket.clone();
    group.bench_function("send_1400b", |b| {
        let socket = socket_clone.clone();
        b.to_async(&rt).iter(|| {
            let socket = socket.clone();
            async move {
                let buf = [0u8; 1400];
                socket.send(&buf).await.unwrap();
            }
        });
    });

    // Send + recv roundtrip
    group.bench_function("roundtrip_1400b", |b| {
        let socket = socket.clone();
        b.to_async(&rt).iter(|| {
            let socket = socket.clone();
            async move {
                let send_buf = [0u8; 1400];
                let mut recv_buf = [0u8; 1500];
                socket.send(&send_buf).await.unwrap();
                socket.recv(&mut recv_buf).await.unwrap();
            }
        });
    });

    group.finish();
}

/// Burst send performance (no batching, sequential sends)
pub fn bench_udp_burst(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(1)
        .enable_all()
        .build()
        .unwrap();

    let mut group = c.benchmark_group("level2/udp/burst");

    // Pre-create socket
    let socket = rt.block_on(async {
        let socket = tokio::net::UdpSocket::bind("127.0.0.1:0").await.unwrap();
        let addr = socket.local_addr().unwrap();
        socket.connect(addr).await.unwrap();
        socket
    });
    let socket = std::sync::Arc::new(socket);

    for count in [10, 100, 1000] {
        group.throughput(Throughput::Elements(count as u64));

        let socket = socket.clone();
        group.bench_with_input(BenchmarkId::new("packets", count), &count, |b, &n| {
            let socket = socket.clone();
            b.to_async(&rt).iter(move || {
                let socket = socket.clone();
                async move {
                    let buf = [0u8; 1400];
                    for _ in 0..n {
                        socket.send(&buf).await.unwrap();
                    }
                }
            });
        });
    }

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/level3.rs`
```
//! Level 3: Stress Tests

use criterion::Criterion;
use std::time::Duration;

/// Maximum sustainable send rate
pub fn bench_max_send_rate(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_multi_thread()
        .worker_threads(2)
        .enable_all()
        .build()
        .unwrap();

    let mut group = c.benchmark_group("level3/stress/send_rate");
    group.sample_size(10);
    group.measurement_time(Duration::from_secs(10));

    // Pre-create socket
    let socket = rt.block_on(async {
        let socket = tokio::net::UdpSocket::bind("127.0.0.1:0").await.unwrap();
        let addr = socket.local_addr().unwrap();
        socket.connect(addr).await.unwrap();
        socket
    });
    let socket = std::sync::Arc::new(socket);

    group.bench_function("10k_packets", |b| {
        let socket = socket.clone();
        b.to_async(&rt).iter(|| {
            let socket = socket.clone();
            async move {
                let buf = [0u8; 1400];
                for _ in 0..10_000 {
                    let _sent = socket.send(&buf).await;
                }
            }
        });
    });

    group.finish();
}

```

### Core Architecture Module: `crates/core/benches/transport/manual_throughput.rs`
```
//! Manual Throughput Benchmarks
//!
//! Custom harness for testing large transfer throughput without criterion.
//! Criterion's warmup phase hangs with 16KB+ transfers, so we use
//! manual timing instead.
//!
//! Tests:
//! - Cold start vs warm connection throughput (1KB, 4KB, 16KB)
//! - Connection reuse speedup (warm connection should be 5-25x faster)
//!
//! Run with: `cargo test --release --bench transport_manual --features bench -- --nocapture`
//!
//! **Expected runtime: ~3-5 minutes**
//!
//! Use when:
//! - Testing congestion control changes
//! - Validating slow start behavior
//! - Measuring cold-start vs steady-state performance

use std::time::{Duration, Instant};

use super::common::{
    calculate_throughput_mbps, create_connected_peers, create_connected_peers_with_delay,
    format_duration, format_throughput, new_channels,
};

/// Run a manual throughput benchmark with specified parameters
async fn bench_throughput(
    message_size: usize,
    iterations: usize,
    rtt_delay: Option<Duration>,
    warmup_iterations: usize,
) -> (Duration, f64) {
    eprintln!("  [DEBUG] Creating channels...");

    let mut peers = if let Some(delay) = rtt_delay {
        create_connected_peers_with_delay(delay).await
    } else {
        create_connected_peers().await
    };

    eprintln!(
        "  [DEBUG] Running {} warmup iterations...",
        warmup_iterations
    );
    // Warmup phase
    for i in 0..warmup_iterations {
        let msg = vec![0xABu8; message_size];
        peers.conn_a.send(msg).await.unwrap();
        let _: Vec<u8> = peers.conn_b.recv().await.unwrap();
        if i == 0 {
            eprintln!("  [DEBUG] First warmup iteration complete");
        }
    }

    eprintln!("  [DEBUG] Running {} benchmark iterations...", iterations);
    // Benchmark phase
    let start = Instant::now();
    for i in 0..iterations {
        let msg = vec![0xABu8; message_size];
        peers.conn_a.send(msg).await.unwrap();
        let _: Vec<u8> = peers.conn_b.recv().await.unwrap();
        if i == 0 {
            eprintln!("  [DEBUG] First benchmark iteration complete");
        }
    }
    let elapsed = start.elapsed();
    eprintln!("  [DEBUG] Benchmark complete");

    // Calculate throughput
    let total_bytes = message_size * iterations;
    let throughput_mbps = calculate_throughput_mbps(total_bytes, elapsed);

    // Peers kept alive until function completes
    (elapsed, throughput_mbps)
}

#[tokio::test]
async fn manual_throughput_single_test() {
    println!("\n=== Simple Single Test ===\n");
    eprintln!("[DEBUG] Starting simple 1KB test");
    let (elapsed, mbps) = bench_throughput(1024, 5, None, 1).await;
    println!("1 KB: time={:?} throughput={:.2} Mbps", elapsed, mbps);
    println!("\n=== Test Complete ===\n");
}

#[tokio::test]
async fn manual_throughput_benchmarks() {
    println!("\n=== Manual Throughput Benchmarks ===\n");
    println!("Testing large transfers with warm connection (reused)\n");

    // Limited sizes due to timeout issues with 64KB+
    // 64KB+ appears to hang even on single iteration (likely in cleanup/teardown)
    let test_configs = vec![
        (1024, "1 KB"),
        (4 * 1024, "4 KB"),
        (16 * 1024, "16 KB"),
        (32 * 1024, "32 KB"),
    ];

    // Test with instant RTT (0ms) - single iteration only due to timeout issues
    println!("--- Instant RTT (0ms) ---\n");
    println!(
        "NOTE: Using single iteration per size due to hang issues with 16KB+ on second iteration\n"
    );
    for (size, label) in &test_configs {
        eprintln!("[DEBUG] Starting benchmark for {}", label);
        let (elapsed, mbps) = bench_throughput(*size, 1, None, 0).await;
        println!(
            "{:>8}: time={:>12} throughput={:>12}",
            label,
            format_duration(elapsed),
            format_throughput(mbps)
        );
    }

    // Test with LAN RTT (2ms) - single iteration only
    println!("\n--- LAN RTT (2ms) ---\n");
    println!("NOTE: Using single iteration per size due to timeout issues\n");
    for (size, label) in &test_configs {
        eprintln!("[DEBUG] Starting benchmark for {} with 2ms RTT", label);
        let (elapsed, mbps) = bench_throughput(*size, 1, Some(Duration::from_millis(2)), 0).await;
        println!(
            "{:>8}: time={:>12} throughput={:>12}",
            label,
            format_duration(elapsed),
            format_throughput(mbps)
        );
    }

    println!("\n=== Benchmark Complete ===\n");
}

/// Test continuous message sending (sustained throughput)
#[tokio::test]
async fn manual_sustained_throughput() {
    println!("\n=== Sustained Throughput Test ===\n");
    println!("Sending multiple messages continuously on same connection\n");

    let test_configs = vec![
        (1024, 100, "1 KB × 100"),
        (1024, 500, "1 KB × 500"), // Test more iterations with size that works
        (4096, 10, "4 KB × 10"),   // Reduce iterations for larger sizes
    ];

    for (size, iterations, label) in test_configs {
        eprintln!("[DEBUG] Starting sustained test: {}", label);

        let mut peers = create_connected_peers().await;

        eprintln!(
            "  [DEBUG] Sending {} messages of {} bytes...",
            iterations, size
        );
        let start = Instant::now();
        for i in 0..iterations {
            let msg = vec![0xABu8; size];
            peers.conn_a.send(msg).await.unwrap();
            let _: Vec<u8> = peers.conn_b.recv().await.unwrap();
            if i == 0 {
                eprintln!("  [DEBUG] First message complete");
            }
        }
        let elapsed = start.elapsed();

        let total_bytes = size * iterations;
        let throughput_mbps = calculate_throughput_mbps(total_bytes, elapsed);

        println!(
            "{:>12}: total_time={:>10} aggregate_throughput={:>12}",
            label,
            format_duration(elapsed),
            format_throughput(throughput_mbps)
        );
    }

    println!("\n=== Sustained Test Complete ===\n");
}

/// Test multiple concurrent streams
#[tokio::test]
async fn manual_concurrent_streams() {
    println!("\n=== Concurrent Streams Test ===\n");
    println!("Multiple peer pairs sending simultaneously\n");

    let num_streams = 4;
    let message_size = 1024; // 1KB (4KB causes hangs)
    let iterations = 25;

    eprintln!("[DEBUG] Creating {} concurrent streams", num_streams);

    let channels = new_channels();

    // Create multiple peer pairs
    let mut tasks = Vec::new();

    for stream_id in 0..num_streams {
        let channels_clone = channels.clone();

        let task = tokio::spawn(async move {
            eprintln!("  [DEBUG] Stream {} starting...", stream_id);

            // Create connected peers for this stream
            use super::common::create_peer_pair;
            let mut peers = create_peer_pair(channels_clone).await.connect().await;

            // Send messages
            let start = Instant::now();
            for _ in 0..iterations {
                let msg = vec![0xABu8; message_size];
                peers.conn_a.send(msg).await.unwrap();
                let _: Vec<u8> = peers.conn_b.recv().await.unwrap();
            }
            let elapsed = start.elapsed();

            eprintln!("  [DEBUG] Stream {} complete in {:?}", stream_id, elapsed);
            (stream_id, elapsed)
        });

        tasks.push(task);
    }

    // Wait for all streams to complete
    let start = Instant::now();
    let results = futures::future::join_all(tasks).await;
    let total_elapsed = start.elapsed();

    // Calculate aggregate throughput
    let total_bytes = message_size * iterations * num_streams;
    let aggregate_mbps = calculate_throughput_mbps(total_bytes, total_elapsed);

    println!("Streams: {}", num_streams);
    println!("Message size: {} KB", message_size / 1024);
    println!("Messages per stream: {}", iterations);
    println!("Total data: {:.2} MB", total_bytes as f64 / 1_000_000.0);
    println!("Total time: {}", format_duration(total_elapsed));
    println!(
        "Aggregate throughput: {}",
        format_throughput(aggregate_mbps)
    );

    println!("\nPer-stream times:");
    for (stream_id, elapsed) in results.into_iter().flatten() {
        println!("  Stream {}: {}", stream_id, format_duration(elapsed));
    }

    println!("\n=== Concurrent Test Complete ===\n");
}

/// Test maximum bandwidth utilization
#[tokio::test]
async fn manual_bandwidth_saturation() {
    println!("\n=== Bandwidth Saturation Test ===\n");
    println!("Sending messages as fast as possible\n");

    let message_size = 1024; // 1KB messages
    let duration_secs = 2; // Send for 2 seconds

    eprintln!("[DEBUG] Creating connection...");
    let mut peers = create_connected_peers().await;

    eprintln!("[DEBUG] Sending messages for {} seconds...", duration_secs);
    let start = Instant::now();
    let deadline = start + Duration::from_secs(duration_secs);
    let mut count = 0;

    while Instant::now() < deadline {
        let msg = vec![0xABu8; message_size];
        peers.conn_a.send(msg).await.unwrap();
        let _: Vec<u8> = peers.conn_b.recv().await.unwrap();
        count += 1;

        if count == 1 {
            eprintln!("[DEBUG] First message complete");
        }
    }

    let elapsed = start.elapsed();
    let total_bytes = message_size * count;
    let throughput_mbps = calculate_throughput_mbps(total_bytes, elapsed);

    println!("Duration: {}", format_duration(elapsed));
    println!("Messages sent: {}", count);
    println!("Total data: {:.2} MB", total_bytes as f64 / 1_000_000.0);
    println!("Throughput: {}", format_throughput(throughput_mbps));
    println!("Messages/sec: {:.2}", count as f64 / elapsed.as_secs_f64());

    println!("\n=== Saturation Test Complete ===\n");
}

```

### Core Architecture Module: `crates/core/benches/transport/mod.rs`
```
//! Transport benchmark modules
//!
//! This module re-exports all transport benchmark functions from their
//! respective submodules for use in benchmark binaries.
//!
//! Note: dead_code and unused_imports warnings are expected since each
//! benchmark binary only uses a subset of these functions.

#![allow(dead_code)]
#![allow(unused_imports)]

pub mod allocation_overhead;
pub mod blackbox;
pub mod common; // Shared utilities for reducing duplication
pub mod ledbat_validation;
pub mod level0;
pub mod level1;
pub mod level2;
pub mod level3;
pub mod manual_throughput;
pub mod slow_start;
pub mod streaming;
pub mod streaming_buffer;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6463** (2026-11-30): **perf(hosting): proactive idle-contract TTL eviction with closer co-host quorum**
  *Symptoms*: ## Summary  Adds proactive idle-contract TTL eviction for zero-subscriber contracts so transit and relay peers (especially gateways) stop accumulating stale contracts that generate unbounded `InterestSync`, `NeighborHosting`, and `UPDATE` fan-out traffic, while keeping the closest home replicas durable.  - **Idle-TTL policy (`HostingCache::evict_idle_ttl_confirmed`)**:   - Sheds contracts with `(local, downstream) == (0, 0)` subscribers, expired local-client renewal lease, and idle age `>= 24h` (`IDLE_CONTRACT_TTL`) even when under byte and resident-overhead budgets, running after `refresh_interest_bytes()` and before `evict_over_budget()` so over-budget peers shed confirmed-replicated idle contracts first.   - Enforces a 15-minute post-startup grace (`IDLE_EVICTION_STARTUP_GRACE`, 3x `INTEREST_HEARTBEAT_INTERVAL`) and a 64-contract per-sweep cap (`MAX_IDLE_EVICTIONS_PER_SWEEP`), evicting oldest-idle first with deterministic ascending key-byte tiebreak. - **Replica safety & strict total order (`NeighborHostingManager::contracts_with_closer_co_host_quorum`, `is_strictly_closer_peer`)**:   - Requires at least `MIN_CLOSER_CO_HOSTS_FOR_IDLE_EVICTION = 2` strictly closer connected neighbors advertising the contract, using address-derived `own_location().location()` (matching routing and neighbors' `Location::from_address`) and exact `Distance::cmp` (`f64::total_cmp`) with `pub_key` tiebreak so two peers can never mutually count each other as closer across wrap-around or 1-ULP boun

- **Issue #6462** (2026-11-30): **fix(put): resolve related-contract state from the node's own store or its own fetch**
  *Symptoms*: ## Problem  Contracts can depend on related contracts: `validate_state` asks for them, and the node supplies their states. In network mode, the node now takes those states only from its own store or from a fetch it makes itself, never from related states carried with a PUT or UPDATE request. Queued-operation replay and corrupted-state recovery follow the same rule.  That changes how a relayed PUT behaves at a hop that does not hold the related contract, so this PR also adjusts PUT routing and hosting to keep PUTs succeeding and hosting placement intact.  ## Approach  - **Validation inputs.** Every validation goes through `fetch_related_for_validation`, which resolves related states from the local store or the node's own sub-op GET (followed by a store re-read). A request's related map reaches the executor only as `update_state` merge input, and the merged result is validated against the node's own copies. Local mode (`OperationMode::Local`, no peers) is unchanged and still uses the caller's map; `contracts.md` says so. - **Relayed PUT, middle hop.** A hop without the related contract skips its store, forwards at once and keeps only the key. After the downstream reports success it starts one ordinary GET of the contract (single-flight per key), so it ends up hosting the contract through the existing GET cache, deferred related fetch and host formation (hosting invariant 4: every hop on the route may host). - **Relayed PUT, chain end and storer arms.** The hop where the chain e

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

### Incident Patch 1: `61802d7f` (2026-11-30)
**Commit Message**: fix(put): resolve related-contract state from the node's own store or its own fetch (#6462)

**File**: `.claude/rules/contracts.md` (modified, +46/-2)
```diff
@@ -657,6 +657,28 @@ MUST:
     parked by `deferral_id`), and the resume re-reads CURRENT state, so
     concurrent same-key deferrals reconcile via the contract's CRDT merge
     exactly as two concurrent same-key UPDATEs would — no lost update.
+
+  * RELAYED PUT vs RELAYED UPDATE needing related state. Both fetch only
+    what THIS node resolves (its store, or its own sub-op GET) and neither
+    applies a peer-supplied related map to validation. They differ in
+    shape: a relayed UPDATE defers on the node's own fetch and applies the
+    result in place (`refuse_related_deferral == false`), because it has no
+    downstream forward to protect and a contract already hosted here. A
+    relayed PUT refuses the deferral (`PutOrigin::RelayedPutStore`): the
+    hop skips its first store and forwards at once, keeping only the key;
+    after the downstream reports success it starts one ordinary GET of the
+    contract (`RelayPutTerminusStore::get_after_success`). At the chain's
+    end, and wherever such a hop would answer as the storer (a lost
+    forward, an overloaded or wrong-key next hop), it fetches and stores
+    synchronously before answering, and answers a retryable cause if it
+    cannot. Every
+    related-contract fetch for other work, deferral or hop, draws on one
+    node-wide cap (`contract/related_fetch.rs`): a per-source share
+    (IPv4 address / IPv6 /64) for fetches caused by a peer's PUT, a
+    reserve (`LOCAL_RESERVE`) only the node's own client's PUT/UPDATE may
+    use, one GET per related id shared by concurrent callers, and a slot
+    held until its GET ends. A deferral does not know which peer caused it,
+    so it counts as unattributed unless the event ran on the client lane.
 ```
 
 ### WHEN a contract's validate_state returns RequestRelated
@@ -665,17 +687,31 @@ MUST:
 The fetch_related_for_validation helper handles this:
   1. Reject empty request, self-reference, >10 contracts
   2. Dedup requested IDs
-  3. Try local lookup first (lookup_key + state_store.get); on
+  3. Try the local store first (lookup_key + state_store.get); on
      miss, escalate via fetch_related_via_network → start_sub_op_get
      when op_manager is wired (production Executor<Runtime>).
      op_manager == None paths (mock executors, local-only test
      harnesses) surface MissingRelated synchronously as before.
+     In network mode, caller-supplied related states are never used
+     for validation, whether they came from a peer or from this node's
+     own client: the first validate_state call sees an empty map, and
+     the states for the second call come only from the local store or
+     this node's own fetch (`resolve_related_verified`). A fetched
+     state is a store re-read: the sub-op GET stores the contract
+     before it answers, and an id absent from the store after a
+     successful fetch is MissingRelated. (OperationMode::Local, the
+     `fetch_related_for_validation_network` helper in contract_ops.rs,
+     has no peers and still validates with the map its caller passes.)
   4. Re-call validate_state with populated RelatedContracts
   5. If second call returns RequestRelated → error (depth>1)
 
-This helper is used in:
+The network-mode helper is used in:
   - bridged_upsert_contract_state (new PUT validation)
   - bridged_upsert_contract_state (post-merge validation)
+  - replay_queued_ops (queued UPDATEs replayed after initialization;
+    deferring mode, so related state not held locally drops the
+    operation with a warning)
+and the Local-mode helper (`fetch_related_for_validation_network`) in:
   - perform_contract_put (existing contract merge validation)
   - get_updated_state (post-update validation)
   - verify_and_store_contract (depth=1 simplified)
@@ -688,6 +724,14 @@ appends RelatedState entries to the update slice, and re-attempts
 the merge. Depth-1 limit applies to both branches (a second
 RequestRelated/requires after the retry is rejected). See
 PR #4006 / #4008 / freenet/mail#80.
+
+Corrupted-state recovery (a failed merge of a full incoming state) replaces
+the stored state only on a definite verdict from `classify_local_for_recovery`:
+`Invalid` (including a guest-side `validate_state` error on the stored bytes).
+Related state for that check is resolved from the local store only and never
+fetched. An unresolved `RequestRelated`, a malformed request, a depth>1 request,
+or a host timeout / scheduler overload is `Unknown`, and the merge error is
+returned without replacing anything.
 ```
 
 ### Abuse prevention
```

**File**: `.claude/rules/operations.md` (modified, +5/-0)
```diff
@@ -307,6 +307,11 @@ streaming PUT ends as `exhausted_attempt_is_local_success` decides, which is
 never a success when the last attempt was undelivered. A relay further along
 that stored and then hears the cause from its next hop reports success
 upstream (it holds a copy), and an overload reply labels no route failure.
+The chain's end answers the same way (`PUT_RELATED_UNAVAILABLE_CAUSE`, handled
+everywhere `PUT_RELAY_OVERLOADED_CAUSE` is, via `is_retryable_put_cause`) when
+the contract needs related state it could not fetch before the driver's
+absolute deadline (taken at driver entry, 40 s): a plain error there would end
+the client's PUT while other hops hold copies.
 The node's own PUT whose client-lane store is refused fails at once with
 `ContractQueueFull`. No path reports success without a stored copy.
 
```

**File**: `crates/core/src/contract.rs` (modified, +557/-59)
```diff
@@ -26,6 +26,7 @@ pub(crate) use fair_queue::Priority;
 pub(crate) use fair_queue::{FairQueueStats, global_stats as fair_queue_stats};
 pub(crate) mod governance;
 mod handler;
+pub(crate) mod related_fetch;
 mod state_size_metrics;
 pub mod storages;
 pub(crate) mod user_input;
@@ -43,9 +44,9 @@ pub use executor::mock_runtime::{clear_crdt_contracts, is_crdt_contract, registe
 pub(crate) use handler::{
     BundleKeyKind, ClientResponsesReceiver, ClientResponsesSender, ContractHandler,
     ContractHandlerChannel, ContractHandlerEvent, ImportBundle, ImportTargetScope,
-    NetworkContractHandler, RedactedToken, SenderHalve, SessionMessage, StashedResponder,
-    StoreResponse, WaitingResolution, WaitingTransaction, client_responses_channel,
-    contract_handler_channel,
+    NetworkContractHandler, PutOrigin, RedactedToken, SenderHalve, SessionMessage,
+    StashedResponder, StoreResponse, WaitingResolution, WaitingTransaction,
+    client_responses_channel, contract_handler_channel,
     in_memory::{
         MemoryContractHandler, MockWasmContractHandler, MockWasmHandlerBuilder,
         SimulationContractHandler, SimulationHandlerBuilder,
@@ -176,13 +177,16 @@ const MAX_DELEGATE_DRAIN_BATCH: usize = 16;
 /// Upper bound on the OFF-LOOP related-contract fetch. The fetch runs in a
 /// spawned waiter task (NOT on the serial `contract_handling` loop), so it does
 /// not block other contract ops — there is therefore no reason to cut it shorter
-/// than the GET sub-op's own budget. `start_sub_op_get` self-terminates at
-/// `OPERATION_TTL` (60s); this is that budget plus a small margin so the GET's
-/// own outcome (including a successful late Found) wins over this backstop. An
+/// than one GET attempt. Each attempt of `start_sub_op_get` is bounded by
+/// `OPERATION_TTL` (60s), but the whole GET can run longer (retries, stream
+/// assembly); this is one attempt plus a small margin, so a GET that answers
+/// within its first attempt (including a late Found) wins over this backstop.
+/// The related-fetch slot is held until the GET itself ends
+/// (`related_fetch::run_get`), not until this deadline. An
 /// earlier 10s value (inherited from the inline-fetch era, where a shorter cap
 /// kept the loop from stalling) prematurely failed slow-but-successful related
 /// GETs on lossy/cross-node paths — the exact #4391 / freenet-mail scenario.
-const DEFERRED_RELATED_FETCH_TIMEOUT: std::time::Duration =
+pub(crate) const DEFERRED_RELATED_FETCH_TIMEOUT: std::time::Duration =
     std::time::Duration::from_secs(crate::config::OPERATION_TTL.as_secs() + 2);
 
 /// Maximum number of PUT/UPDATE operations that may have an in-flight
@@ -477,6 +481,10 @@ struct DeferralCtx {
     /// loop here (#4531 / #4381 P5). Separate from `resume_tx` because the export
     /// resume carries an executor + precomputed bytes, not an upsert to re-run.
     export_resume_tx: tokio::sync::mpsc::UnboundedSender<ExportResume>,
+    /// The event being handled came from this node's own client (the
+    /// `ClientLocal` lane). Set by the loop before each event, and read to
+    /// decide which related-fetch slots the event's deferral may take.
+    event_is_client_local: bool,
 }
 
 impl DeferralCtx {
@@ -489,6 +497,18 @@ impl DeferralCtx {
             stashed: std::collections::HashMap::new(),
             next_deferral_id: 0,
             export_resume_tx,
+            event_is_client_local: false,
+        }
+    }
+
+    /// Which related-fetch slots the event being handled may take: the
+    /// reserve is for the node's own client only. A deferral does not know
+    /// which peer caused it, so every other event is unattributed.
+    fn fetch_class(&self) -> related_fetch::FetchClass {
+        if self.event_is_client_local {
+            related_fetch::FetchClass::Local
+        } else {
+            related_fetch::FetchClass::Unattributed
         }
     }
 
@@ -529,21 +549,16 @@ pub(crate) fn set_off_loop_fetch_override(stub: Option<OffLoopFetchStub>) {
     *OFF_LOOP_FETCH_OVERRIDE.lock().unwrap() = stub;
 }
 
-/// Map a sub-op GET outcome to a related-contract fetch result: `Found` yields
-/// the fetched state; `NotFound`/`Infra` map to `MissingRelated` for `id`.
-/// Factored out so the mapping is unit-testable without an `OpManager`.
-fn map_sub_op_outcome(
-    outcome: crate::operations::get::op_ctx_task::SubOpGetOutcome,
-    id: ContractInstanceId,
-) -> Result<WrappedState, ExecutorError> {
-    use crate::operations::get::op_ctx_task::SubOpGetOutcome;
-    match outcome {
-        SubOpGetOutcome::Found(get_result) => {
-            Ok(WrappedState::from(get_result.state.as_ref().to_vec()))
-        }
-        SubOpGetOutcome::NotFound(_) | SubOpGetOutcome::Infra(_) => {
-            Err(ExecutorError::missing_related(id))
-        }
+/// Take the per-deferral slot of `class`. `Ok(None)` when there is no
+/// `OpManager` (nothing to count against); `Err(())` when the class's limit
+/// is reached.
+fn take_deferr
```

**File**: `crates/core/src/contract/executor.rs` (modified, +27/-0)
```diff
@@ -42,6 +42,7 @@ pub(crate) mod mock_wasm_runtime;
 #[cfg(test)]
 mod pool_tests;
 pub(super) mod runtime;
+pub(crate) use runtime::MAX_RELATED_CONTRACTS_PER_REQUEST;
 
 /// Notification sent when a subscribed contract's state changes.
 ///
@@ -706,6 +707,32 @@ impl ExecutorError {
         }
     }
 
+    /// Returns true if this error is the typed `MissingRelated` request error:
+    /// related contract state the operation needs is not available here.
+    pub fn is_missing_related(&self) -> bool {
+        matches!(
+            &self.inner,
+            Either::Left(req)
+                if matches!(
+                    req.as_ref(),
+                    RequestError::ContractError(StdContractError::MissingRelated { .. })
+                )
+        )
+    }
+
+    /// The id named by a typed `MissingRelated` request error, if this is one.
+    pub(crate) fn missing_related_id(&self) -> Option<ContractInstanceId> {
+        let Either::Left(req) = &self.inner else {
+            return None;
+        };
+        if let RequestError::ContractError(StdContractError::MissingRelated { key }) = req.as_ref()
+        {
+            Some(*key)
+        } else {
+            None
+        }
+    }
+
     /// Returns true if this error is the typed [`ExportTooLarge`] marker (a
     /// hosted-mode export rejected for exceeding the per-user export bound).
     /// The hosted-export HTTP handler gates a 413 response on this. See #4381 P5.
```

**File**: `crates/core/src/contract/executor/mock_wasm_runtime.rs` (modified, +130/-1)
```diff
@@ -28,6 +28,45 @@ pub(crate) enum ValidateOverride {
     /// the calling thread until then, the way a long contract WASM call holds
     /// the contract loop.
     Block(std::sync::Arc<BlockingGate>),
+    /// Return `RequestRelated(ids)` while no related state is populated; once
+    /// populated, `Valid` exactly when `valid` holds for the bytes of the first
+    /// populated related state, else `Invalid`. Models a contract whose
+    /// validity depends on another contract's state.
+    ValidWhenRelated {
+        ids: Vec<ContractInstanceId>,
+        valid: fn(&[u8]) -> bool,
+    },
+    /// Like `RequestRelated(ids)`, additionally recording how many related
+    /// states each `validate_state` call was given.
+    RequestRelatedRecording {
+        ids: Vec<ContractInstanceId>,
+        seen: std::sync::Arc<std::sync::Mutex<Vec<usize>>>,
+    },
+    /// The host's compute deadline fires during `validate_state`
+    /// (`ContractExecError::MaxComputeTimeExceeded`) for states the predicate
+    /// accepts; other states are `Valid`.
+    HostTimeoutWhen(fn(&[u8]) -> bool),
+    /// The guest's `validate_state` returns an error (a deserialization
+    /// failure) for states the predicate accepts; other states are `Valid`.
+    GuestErrorWhen(fn(&[u8]) -> bool),
+    /// Like `ValidWhenRelated`, but `valid` also sees the state being
+    /// validated: `Valid` exactly when `valid(state, first related state)`.
+    ValidWhenStateAndRelated {
+        ids: Vec<ContractInstanceId>,
+        valid: fn(&[u8], &[u8]) -> bool,
+    },
+    /// `validate_state` fails with `error()` for states the predicate accepts;
+    /// other states are `Valid`.
+    ErrorWhen {
+        when: fn(&[u8]) -> bool,
+        error: fn() -> crate::wasm_runtime::ContractError,
+    },
+    /// `RequestRelated(ids)` while no related state is populated; once one is,
+    /// `validate_state` fails with `error()`.
+    RequestRelatedThenError {
+        ids: Vec<ContractInstanceId>,
+        error: fn() -> crate::wasm_runtime::ContractError,
+    },
 }
 
 /// A synchronous gate for [`ValidateOverride::Block`].
@@ -174,6 +213,28 @@ pub(crate) mod sim_hooks {
         std::sync::Mutex::new(None);
     static NONCE: AtomicU64 = AtomicU64::new(1);
 
+    /// Contracts whose `validate_state` asks for one related contract and is
+    /// `Valid` once that contract's (non-empty) state is supplied. Keyed by the
+    /// contract's instance id, so a test arms it with ids no other simulation
+    /// in the process uses.
+    pub(crate) static RELATED_REQUIREMENTS: std::sync::Mutex<
+        Option<HashMap<ContractInstanceId, ContractInstanceId>>,
+    > = std::sync::Mutex::new(None);
+
+    /// The `validate_state` override for `key` if a test armed one.
+    pub(crate) fn related_requirement(key: &ContractInstanceId) -> Option<ValidateOverride> {
+        let related = RELATED_REQUIREMENTS
+            .lock()
+            .unwrap()
+            .as_ref()?
+            .get(key)
+            .copied()?;
+        Some(ValidateOverride::ValidWhenRelated {
+            ids: vec![related],
+            valid: |bytes| !bytes.is_empty(),
+        })
+    }
+
     /// Count the call and return the non-settling override for `key` if the
     /// hook selects it. A no-op (one atomic load) while disarmed.
     pub(crate) fn on_update_state(key: &ContractInstanceId) -> Option<UpdateOverride> {
@@ -508,7 +569,10 @@ impl ContractRuntimeInterface for MockWasmRuntime {
         related: &RelatedContracts<'_>,
     ) -> crate::wasm_runtime::RuntimeResult<ValidateResult> {
         let instance_id = key.id();
-        if let Some(override_behavior) = self.validate_overrides.get(instance_id).cloned() {
+        let armed = self.validate_overrides.get(instance_id).cloned();
+        #[cfg(any(test, feature = "testing"))]
+        let armed = armed.or_else(|| sim_hooks::related_requirement(instance_id));
+        if let Some(override_behavior) = armed {
             return Ok(match override_behavior {
                 ValidateOverride::RequestRelated(ids) => {
                     // First call (related empty) → RequestRelated.
@@ -544,6 +608,71 @@ impl ContractRuntimeInterface for MockWasmRuntime {
                     gate.wait();
                     ValidateResult::Valid
                 }
+                ValidateOverride::ValidWhenRelated { ids, valid } => {
+                    let owned = related.clone().into_owned();
+                    let first = owned.states().find_map(|(_, s)| s.as_ref());
+                    match first {
+                        None => ValidateResult::RequestRelated(ids),
+                        Some(s) if valid(s.as_ref()) => ValidateResult::Valid,
+                        Some(_) => ValidateResult::Invalid,
+                    }
+                }
+                ValidateOverride::RequestRelatedRecording { ids, seen } => {
+                    let owned = related.clone().into_owned();
+                    let n =
```

**File**: `crates/core/src/contract/executor/pool_tests/disk_budget_gate_tests.rs` (modified, +13/-6)
```diff
@@ -1107,16 +1107,23 @@ async fn v1_put_defer_related_rolls_back_wasm_and_init_tracker_and_allows_resume
         "DeferRelated must not leave an orphan params row"
     );
 
-    // Resuming with the fetched related state must now succeed cleanly.
-    let related = RelatedContracts::from(std::collections::HashMap::from([(
-        missing_related_id,
-        Some(State::from(vec![0xAAu8; 4])),
-    )]));
+    // The deferred fetch stores the related contract in this node's own
+    // store; validation reads related state from there, never from a map
+    // supplied with the request. Resuming after that must succeed cleanly.
+    executor
+        .upsert_contract_state(
+            test_contract(b"missing_related_contract").key(),
+            Either::Left(WrappedState::new(vec![0xAAu8; 4])),
+            RelatedContracts::default(),
+            Some(test_contract(b"missing_related_contract")),
+        )
+        .await
+        .expect("the fetched related contract is stored locally");
     let resumed = executor
         .upsert_contract_state_deferrable(
             key,
             Either::Left(WrappedState::new(vec![6u8; 16])),
-            related,
+            RelatedContracts::default(),
             Some(contract),
         )
         .await
```

**File**: `crates/core/src/contract/executor/pool_tests/related_contract_tests.rs` (modified, +991/-33)
```diff
@@ -706,6 +706,9 @@ async fn test_update_missing_related_escalates_to_network_when_stubbed() {
             br#"{"network_fetched":true}"#.to_vec(),
         ))
     })));
+    // The sub-op GET stores the contract before it answers; validation reads
+    // the store, so the stub must model that store write.
+    crate::contract::executor::runtime::set_test_fetch_cache(vec![related_contract.clone()]);
 
     let delta = StateDelta::from(br#"{"v":1}"#.to_vec());
     let result = executor
@@ -1107,15 +1110,11 @@ async fn test_update_state_requires_related_self_reference_rejected() {
 }
 
 // =========================================================================
-// Test (#4391 round-3.1 P2): in DEFERRABLE mode, a contract that re-requests
-// an already-SUPPLIED related contract MUST NOT trigger an inline network
-// fetch on the serial loop. The supplied state must resolve locally; a
-// misbehaving re-request hits the depth>1 cap — never `fetch_related_via_network`.
-//
-// Regression for the gap where the deferrable local-only check counted a
-// caller-supplied (but not state_store-persisted) related as "local" and fell
-// through to the join_all/network path, which checks ONLY state_store and so
-// escalated to an inline network GET — bypassing the one-deferral cap.
+// Test (#4391 round-3.1 P2): in DEFERRABLE mode a related contract that is not
+// in the local store is DEFERRED, never inline-fetched, even when the caller
+// supplied bytes for it. Related state given to `validate_state` comes only
+// from this node's store or its own fetch (the deferral resume re-reads the
+// store), so a supplied-but-unstored state is simply "not held".
 // =========================================================================
 
 #[tokio::test(flavor = "current_thread")]
@@ -1125,7 +1124,6 @@ async fn deferrable_supplied_related_never_inline_fetches() {
 
     let mut executor = create_executor().await;
 
-    // PUT the main contract A with an initial state.
     let contract_a = make_contract(b"defer_supplied_a");
     let key_a = contract_a.key();
     executor
@@ -1138,30 +1136,27 @@ async fn deferrable_supplied_related_never_inline_fetches() {
         .await
         .expect("initial PUT for A");
 
-    // A ALWAYS re-requests related B, even after B is supplied — this drives the
-    // re-request-on-resume path. B is NOT in the state_store (never PUT).
+    // A requests related B. B is NOT in the state_store (never PUT).
     let id_b = *make_contract(b"defer_supplied_b").key().id();
     executor.runtime.validate_overrides.insert(
         *key_a.id(),
         ValidateOverride::AlwaysRequestRelated(vec![id_b]),
     );
 
-    // Supply B's state via the caller-provided related map (NOT persisted).
+    // Caller-supplied bytes for B (not persisted).
     let mut supplied: std::collections::HashMap<ContractInstanceId, Option<State<'static>>> =
         std::collections::HashMap::new();
     supplied.insert(id_b, Some(State::from(br#"{"b":"supplied"}"#.to_vec())));
     let related_with_b = RelatedContracts::from(supplied);
 
-    // PANIC if the inline network fetch ever fires for the supplied id — the
-    // whole point is that deferrable mode resolves B locally and never escalates.
+    // PANIC if the inline network fetch ever fires: deferrable mode never escalates.
     let calls: Rc<RefCell<usize>> = Rc::new(RefCell::new(0));
     let calls_inner = calls.clone();
     crate::contract::executor::runtime::set_test_network_fetch_override(Some(Rc::new(move |id| {
         *calls_inner.borrow_mut() += 1;
-        panic!("deferrable mode must NOT inline-fetch a supplied related (id={id})");
+        panic!("deferrable mode must NOT inline-fetch a related (id={id})");
     })));
 
-    // Drive the DEFERRABLE path (the serial-loop entry point).
     let result = executor
         .upsert_contract_state_deferrable(
             key_a,
@@ -1173,27 +1168,14 @@ async fn deferrable_supplied_related_never_inline_fetches() {
 
     crate::contract::executor::runtime::set_test_network_fetch_override(None);
 
-    // The network override must NEVER have fired.
     assert_eq!(
         *calls.borrow(),
         0,
-        "deferrable mode must resolve a supplied related locally, never inline-fetch"
+        "deferrable mode must never inline-fetch a related contract"
     );
-
-    // B was supplied (resolved locally), so the second validate runs and
-    // AlwaysRequestRelated returns RequestRelated again → depth>1 reject, which
-    // surfaces as a plain executor `Err` (NOT a DeferRelated — the supplied
-    // related was resolved, so it must not be deferred again; and NOT a network
-    // result, since no inline fetch ran). The critical assertion is the calls==0
-    // above; this just confirms the outcome shape.
     match result {
-        Err(_) => {} // depth>1 rejection — expected, no inline fetch
-        Ok(UpsertOutcome::DeferRelated(missing)) => {
-            panic!("a SUPPLIED related m
```

**File**: `crates/core/src/contract/executor/pool_tests/update_validates_tests.rs` (modified, +17/-4)
```diff
@@ -291,14 +291,27 @@ async fn an_invalid_incoming_state_is_rejected_when_the_stored_state_changed() {
 #[tokio::test(flavor = "current_thread")]
 async fn a_stored_state_needing_related_contracts_is_not_trusted() {
     let (mut executor, key) = executor_with_stored_state("uv_related_gate", true).await;
-    let needed = ContractInstanceId::new([5; 32]);
+    // The related contract is held in this node's own store, so the full path
+    // can resolve it from there.
+    let related = container("uv_related_gate_dep");
+    let related_key = related.key();
+    executor
+        .upsert_contract_state(
+            related_key,
+            Either::Left(WrappedState::new(vec![1])),
+            RelatedContracts::default(),
+            Some(related),
+        )
+        .await
+        .expect("the related contract is stored");
+    let needed = *related_key.id();
     executor
         .runtime
         .validate_overrides
         .insert(*key.id(), ValidateOverride::RequestRelated(vec![needed]));
 
-    // The caller supplies the related state. Were it passed to the check, the
-    // stored state would validate and be trusted.
+    // The caller supplies related state as well. Were it passed to the check,
+    // the stored state would validate and be trusted.
     let supplied = RelatedContracts::from(std::collections::HashMap::from([(
         needed,
         Some(State::from(vec![1])),
@@ -547,7 +560,7 @@ fn the_skips_are_wired_to_the_trust_check() {
         "post-update validate skip and the verdict record"
     );
     assert!(
-        body.contains("let local_valid = trusted_stored || self .runtime .validate_state(&key, &params, &current_state"),
+        body.contains("let verdict = if trusted_stored { LocalVerdict::Valid } else { self.classify_local_for_recovery(&key, &params, &current_state)"),
         "merge-error path must not validate a trusted stored state"
     );
     assert_eq!(
```

#### Recent Merged Pull Requests:
- **PR #6463** (2026-11-30): perf(hosting): proactive idle-contract TTL eviction with closer co-host quorum (@sanity)
- **PR #6462** (2026-11-30): fix(put): resolve related-contract state from the node's own store or its own fetch (@sanity)
- **PR #6461** (2026-11-30): test: stop wake-up tests failing when the first fire draws early (@sanity)
- **PR #6459** (2026-11-29): perf(broadcast): lower OfferState IHAVE threshold to 8 KiB with O(1) BLAKE3 cache (@sanity)
- **PR #6458** (2026-11-29): perf(ring,broadcast): lower non-gateway max_connections to 64 and coalesce rapid broadcasts (@sanity)
- **PR #6457** (2026-11-29): fix(telemetry): read the node's peer id at emit time (@sanity)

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

## X. put): resolve related-contract state from the node's own store or its own fetch

**RULE**:
When implementing operations in `.claude/rules/contracts.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `61802d7f`: put): resolve related-contract state from the node's own store or its own fetch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/contracts.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

  * RELAYED PUT vs RELAYED UPDATE needing related state. Both fetch only
    what THIS node resolves (its store, or its own sub-op GET) and neither
    applies a peer-supplied related map to validation. They differ in
    shape: a relayed UPDATE defers on the node's own fetch and applies the
    result in place (`refuse_related_deferral == false`), because it has no
    downstream forward to protect and a contract already hosted here. A
    relayed PUT refuses the deferral (`PutOrigin::RelayedPutStore`): the
    hop skips its first store and forwards at once, keeping only the key;
    after the downstream reports success it starts one ordinary GET of the
    contract (`RelayPutTerminusStore::get_after_success`). At the chain's
    end, and wherever such a hop would answer as the storer (a lost
    forward, an overloaded or wrong-key next hop), it fetches and stores
    synchronously before answering, and answers a retryable cause if it
    cannot. Every
    related-contract fetch for other work, deferral or hop, draws on one
    node-wide cap (`contract/related_fetch.rs`): a per-source share
    (IPv4 address / IPv6 /64) for fetches caused by a peer's PUT, a
    reserve (`LOCAL_RE
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  3. Try local lookup first (lookup_key + state_store.get); on
This helper is used in:
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `61802d7f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

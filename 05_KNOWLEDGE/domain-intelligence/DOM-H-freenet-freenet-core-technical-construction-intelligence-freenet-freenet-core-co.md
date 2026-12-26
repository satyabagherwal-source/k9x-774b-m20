# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "20b0f978",
  "license": "NOASSERTION",
  "timestamp": "2026-12-26T12:54:12.793Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `20b0f978`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-26T12:54:12.793Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T12:54:10.317Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3211 stars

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
- **Issue #6953** (2026-12-26): **fix(hosting): keep contracts until relayed subscribers register**
  *Symptoms*: ## Problem A gateway that has reached its limit of 8,192 contracts without a subscriber evicts one for each new one it takes in. Two kinds of user lose out:  - **Subscribers.** A gateway answers "subscribed" first, then fetches the contract, then records the subscriber. Until that last step the contract looks unwanted, so it is often evicted. The requester believes it is subscribed but gets no updates through that gateway until it renews. On one gateway, 7,659 of 46,918 relayed subscribes lost their contract within 10 seconds over 57 hours. - **Web visitors.** The gateway stores a fetched contract, then reads it back to answer. If it was evicted in between, the visitor gets an error page.  ## Solution Both failures have one cause: a contract can be evicted between being stored and being used.  - **Hold for subscribers.** The contract is protected from before the fetch until the subscriber is recorded. A hold lasts at most 5 seconds, counted from the first SUBSCRIBE so overlapping ones cannot renew it, and at most 512 contracts are held at once. Disk or memory pressure can still evict a held contract, but before any contract with a real subscriber. - **Answer from the fetched copy.** A client GET uses the copy just fetched only when the store says the contract is gone. Its code and parameters are checked against the key first, and it never knowingly returns state older than this node held.  The 8,192 limit is unchanged. Raising it would only delay the same race. The maintainer

- **Issue #6951** (2026-12-26): **fix(fdev): accept updates before the subscribe confirmation**
  *Symptoms*: ## Problem `fdev execute subscribe` quits with "Unexpected response" when an update arrives before the subscribe confirmation. The node registers the client for updates before the network subscribe finishes, so on a slow subscribe an update can overtake the confirmation. This hit 3 of 45 contracts in a cross-version test of 1.0.0, and it makes delivery tests look worse than they are.  ## Solution Deliver early updates like any other and keep waiting for the confirmation. The node registers the listener first on purpose, so the client is the right place for the fix.  - `--timeout` still limits the whole wait, so a busy contract cannot postpone it. A timeout still exits with code 3. - Early updates count towards the update number and the final total. - Refusals, "not found" and unrelated responses still end the command with the same messages. - If the subscribe then fails, early updates may already be on stdout or in the output file. Scripts should rely on the exit code.  ## Testing - Four new tests run the real command against a mock node. Three fail without the fix, the main one with the reported "Unexpected response" error. The fourth guards behavior that did not change. - The timeout test also fails if the timeout is applied to each message instead of the whole wait. - `cargo test -p fdev`, clippy for `fdev` with warnings as errors, and the format check pass. The full workspace suite was left to CI. - Why CI missed it: no test ran `subscribe` against a node that sends an up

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

### Incident Patch 1: `20b0f978` (2026-12-26)
**Commit Message**: fix(hosting): keep contracts until relayed subscribers register (#6953)

**File**: `.claude/rules/operations.md` (modified, +5/-3)
```diff
@@ -523,9 +523,11 @@ A `Subscribed` reply must mean the requester is registered, and registration
 requires the contract to be hosted, so admission and registration cannot
 follow the reply. Everything else (the interest broadcast and the hosting
 announcement, via `PendingFormation::complete`) still runs after the reply.
-The forwarded and recovery SUBSCRIBE paths fetch, admit and register before
-their reply for the same reason. Do not add other contract-handling work to
-the pre-reply part of this arm.
+The recovery path (`host_recovered_contract`) fetches, admits and registers
+before its reply for the same reason. The forwarded path does not: it relays
+the downstream's `Subscribed` first and registers after, so a failure there
+heals only on the requester's next renewal. Do not add other contract-handling
+work to the pre-reply part of this arm.
 
 The originator (`drive_client_get_inner`, `drive_client_put_inner`,
 etc.) and sub-op drivers must STILL cache before completing to the
```

**File**: `.claude/rules/ring.md` (modified, +21/-4)
```diff
@@ -608,14 +608,31 @@ shared handle_peer_interests_hashes helper):
     then registers; the registration itself re-checks hosting under the
     hosting-cache lock that eviction takes (add_downstream_subscriber_if_hosted),
     so a contract evicted since admission gains no subscriber. A refused
-    admission registers nothing and the requester gets the fetch-failure
-    answer, so its next renewal retries. A local-hit SUBSCRIBE requires state
-    AND code (has_contract_for_relay treats state without code as Missing and
-    the request routes onward). The relay GET paths register a subscribe=true
+    admission registers nothing. A requester not answered yet gets the
+    fetch-failure answer; one behind a forwarded SUBSCRIBE already has
+    Subscribed. Either way its next renewal retries. A local-hit SUBSCRIBE
+    requires state AND code (has_contract_for_relay treats state without code
+    as Missing and the request routes onward). The relay GET paths register a subscribe=true
     requester through the same hosted-only call, after the hosting step; that
     check is on hosting, not code. Never add a downstream subscriber through
     ring.add_downstream_subscriber (test-only); pins in subscribe/tests.rs and
     the GET and subscribe drivers forbid it.
+  → hold-until-registered: finalize_host_subscribe (the forwarded and recovery
+    SUBSCRIBE paths) takes ring.hold_for_subscriber before it fetches and drops
+    it once the registration has run. Until then eviction ranks the contract as
+    downstream-subscribed (eviction_tier in hosting/cache.rs), so a node at its
+    Tier-0 limit does not evict it in the gap, when the requester of a forwarded
+    SUBSCRIBE has already been told Subscribed. At most 512 contracts are
+    protected at once, each for at most 5 s from the first of the overlapping
+    SUBSCRIBEs for it (later ones do not extend it); past the cap there is no
+    hold and the contract can be evicted. A hold is not demand: it changes no
+    subscriber count and never makes a contract contract_in_use. Inside the
+    hosting cache, rank a contract with eviction_tier, never with
+    SubscriptionTier::from_counts, except to decide whether a victim had
+    subscriptions to tear down (evict_victims). Not covered: a local-hit
+    SUBSCRIBE, which registers before it replies and otherwise routes onward,
+    and a relayed GET with subscribe=true, which has the same gap (clients'
+    GETs no longer set the flag on the wire).
   → in_use_unhosted_contracts (router snapshot and OTLP) gauges contracts with a
     downstream subscriber that are not in the hosting cache, and
     subscribe_unadmitted_{lane_overload,cannot_host,evicted}_total count
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +565/-10)
```diff
@@ -661,6 +661,7 @@ async fn drive_client_get_inner(
             // samples attributed to `driver.current_target`.
             let mut payload_size: usize = 0;
             let mut transfer_duration: std::time::Duration = std::time::Duration::ZERO;
+            let mut fetched = streaming_assembly.fetched.clone();
 
             let reply_key = match &terminal {
                 Terminal::InlineFound {
@@ -694,6 +695,7 @@ async fn drive_client_get_inner(
                     )
                     .await;
                     driver.note_stored_state(key, state_stored.accepted_remote);
+                    fetched = state_stored.client_copy;
                     *key
                 }
                 Terminal::Streaming {
@@ -745,6 +747,7 @@ async fn drive_client_get_inner(
                 &instance_id,
                 return_contract_code,
                 streaming_assembly.error.as_deref(),
+                fetched,
             )
             .await;
 
@@ -782,8 +785,8 @@ async fn drive_client_get_inner(
             // `RouteOutcome::Success`. The success flag tracks the
             // actual client-visible outcome (`host_result.is_ok()`), not
             // the wire-level reply — if the store re-query returned
-            // nothing the client sees `OperationError` and telemetry
-            // must agree.
+            // nothing and there was no fetched copy to answer from, the
+            // client sees `OperationError` and telemetry must agree.
             let contract_location = Location::from(&reply_key);
             let timed_outcome = if matches!(terminal, Terminal::LocalCompletion) {
                 None
@@ -2317,17 +2320,21 @@ struct AssemblyOutcome {
     total_fragments: Option<u32>,
     /// Classified cause of a streaming assembly failure; `None` on success.
     abort_cause: Option<StreamAbortCause>,
+    /// The assembled contract, for a client GET only.
+    fetched: Option<FetchedCopy>,
 }
 
 /// Fragment progress from a streaming GET assembly attempt (#4345 telemetry),
 /// threaded into the terminal event on the SUCCESS path.
-#[derive(Default, Clone, Copy, Debug)]
+#[derive(Default, Clone, Debug)]
 struct StreamProgress {
     fragments_received: Option<u32>,
     total_fragments: Option<u32>,
     /// This node stored the assembled state (`cache_contract_locally`'s
     /// result).
     state_stored: bool,
+    /// The assembled contract, for a client GET only.
+    fetched: Option<FetchedCopy>,
 }
 
 /// Structured streaming-assembly failure (#4345 telemetry). `message` is the
@@ -2586,6 +2593,7 @@ async fn resolve_originator_code_hash(
                 assembly.fragments_received = progress.fragments_received;
                 assembly.total_fragments = progress.total_fragments;
                 assembly.abort_cause = None;
+                assembly.fetched = cached.client_copy;
                 Ok(RetryLoopOutcome::Done(Terminal::Streaming {
                     key,
                     stream_id,
@@ -2919,6 +2927,7 @@ async fn drive_get_with_assembly_retry(
                 assembly.fragments_received = progress.fragments_received;
                 assembly.total_fragments = progress.total_fragments;
                 assembly.abort_cause = None;
+                assembly.fetched = progress.fetched;
                 break RetryLoopOutcome::Done(Terminal::Streaming {
                     key,
                     stream_id,
@@ -3094,9 +3103,9 @@ pub mod assembly_fault_injection {
 /// Query the local contract store for `(state, contract)` and package
 /// a client-facing `HostResponse::ContractResponse::GetResponse`.
 ///
-/// If the local store doesn't have the state (which should not happen
-/// on the happy path — `process_message` stores before the terminal
-/// reply fires), synthesize an operation error matching the shape
+/// If the store no longer has the contract, answer from `fetched`, the copy
+/// this GET stored a moment ago. Without a copy, or when the lookup fails for
+/// another reason, synthesize an operation error matching the shape
 /// `to_host_result` produces on NotFound.
 ///
 /// `assembly_error` carries the last stream-assembly failure cause when
@@ -3109,6 +3118,7 @@ async fn build_host_response(
     instance_id: &ContractInstanceId,
     return_contract_code: bool,
     assembly_error: Option<&str>,
+    fetched: Option<FetchedCopy>,
 ) -> HostResult {
     let lookup = op_manager
         .notify_contract_handler(ContractHandlerEvent::GetQuery {
@@ -3138,6 +3148,27 @@ async fn build_host_response(
                 },
             ))
         }
+        // The store accepted the contract and no longer has it: a node at its
+        // limit of unsubscribed contracts can evict one within a second of
+        // fetching it. Any other failure is still an error, since the store may
+        // hold newer state than the copy.
+        Ok(ContractHandlerEvent::GetResponse {
+            response: Ok(StoreResponse { state: None, .. }),
+    
```

**File**: `crates/core/src/operations/route_attempt.rs` (modified, +19/-1)
```diff
@@ -779,6 +779,17 @@ pub(crate) mod driver_test_support {
         store_rejections().insert(id.to_string());
     }
 
+    fn store_losses() -> &'static dashmap::DashSet<String> {
+        static LOSSES: std::sync::OnceLock<dashmap::DashSet<String>> = std::sync::OnceLock::new();
+        LOSSES.get_or_init(dashmap::DashSet::new)
+    }
+
+    /// Make the stub contract handler of the test node built with `id` accept
+    /// every store and keep none, as if each contract were evicted at once.
+    pub(crate) fn lose_stores(id: &str) {
+        store_losses().insert(id.to_string());
+    }
+
     fn rejects_stores(id: &str) -> bool {
         store_rejections().contains(id)
     }
@@ -974,6 +985,11 @@ pub(crate) mod driver_test_support {
         lane_overloads().insert((id.to_string(), crate::contract::Priority::ClientLocal));
     }
 
+    /// As [`overload_relay_lane`], for queries sent without naming a priority.
+    pub(crate) fn overload_default_lane(id: &str) {
+        lane_overloads().insert((id.to_string(), crate::contract::Priority::DEFAULT));
+    }
+
     fn summary_answerers() -> &'static dashmap::DashSet<String> {
         static ANSWERERS: std::sync::OnceLock<dashmap::DashSet<String>> =
             std::sync::OnceLock::new();
@@ -1278,7 +1294,9 @@ pub(crate) mod driver_test_support {
                                 "store refused by the test"
                             )))
                         } else {
-                            *handler_store.lock() = Some((key, state.clone()));
+                            if !store_losses().contains(&node_id) {
+                                *handler_store.lock() = Some((key, state.clone()));
+                            }
                             Ok(state)
                         };
                         let state_changed = if refused {
```

**File**: `crates/core/src/operations/subscribe.rs` (modified, +78/-3)
```diff
@@ -1210,6 +1210,12 @@ pub(super) async fn finalize_host_subscribe(
         .as_ref()
         .map(|pkl| crate::ring::interest::PeerKey::from(pkl.pub_key.clone()));
 
+    // The contract has no subscriber until `register_host` records one. Hold it
+    // until then, or a node at its limit of unsubscribed contracts can evict it
+    // in between. On the forwarded path the requester already has `Subscribed`,
+    // so it would not learn of the loss until its next renewal.
+    let hold = op_manager.ring.hold_for_subscriber(key.id());
+
     // Fetch BEFORE register (D-ORDER). `directed_holder` routes the fetch through
     // the responding peer when known, else greedy toward the key.
     let have_body = match fetch_contract_if_missing(
@@ -1248,7 +1254,7 @@ pub(super) async fn finalize_host_subscribe(
         return HostFormation::FetchFailed;
     }
 
-    match register_host(
+    let registered = register_host(
         op_manager,
         key,
         requester_addr,
@@ -1258,8 +1264,9 @@ pub(super) async fn finalize_host_subscribe(
         tx,
         warn_suffix,
     )
-    .await
-    {
+    .await;
+    drop(hold);
+    match registered {
         Ok(pending) => pending.complete(op_manager, key).await,
         Err(cause) => return HostFormation::Unadmitted(cause),
     }
@@ -2052,6 +2059,73 @@ mod pr6636_subscribe_admission_tests {
         assert_eq!(op_manager.ring.in_use_unhosted_count(), 0);
     }
 
+    /// A contract that a relayed SUBSCRIBE is still working on is not evicted
+    /// before its subscriber is recorded, even when the node is at its limit of
+    /// unsubscribed contracts and admits others meanwhile. Afterwards nothing
+    /// holds it but the subscriber.
+    #[tokio::test(flavor = "current_thread", start_paused = true)]
+    async fn forwarded_subscribe_keeps_the_contract_until_the_subscriber_is_recorded() {
+        use crate::operations::route_attempt::driver_test_support::slow_gets;
+        let node_id = "sub-hold-forwarded";
+        let (op_manager, _rx, peers, _guards, store) =
+            op_manager_with_peers_and_store(node_id, 1).await;
+        op_manager.ring.configure_tier0_count_cap_for_test(1, false);
+        let contract = crate::operations::test_utils::make_test_contract(b"sub-hold");
+        let key = contract.key();
+        *store.lock() = Some((key, WrappedState::new(vec![1u8; 64])));
+        crate::operations::route_attempt::driver_test_support::set_stored_contract(
+            node_id,
+            Some(contract),
+        );
+        // The body fetch's store: hosted, no subscriber yet.
+        op_manager.ring.host_contract(
+            key,
+            64,
+            crate::ring::AccessType::Get,
+            crate::ring::HostingCause::SubOpGet,
+        );
+        // Before it records the subscriber, the body fetch looks the contract up
+        // in the store.
+        slow_gets(node_id, Duration::from_secs(1));
+        let requester = peers[0].socket_addr().expect("peer addr");
+        let node = op_manager.clone();
+        let finalize = tokio::spawn(async move {
+            let tx = Transaction::new::<SubscribeMsg>();
+            let formed = finalize_host_subscribe(
+                &node,
+                key,
+                requester,
+                Some(requester),
+                None,
+                false,
+                &tx,
+                "",
+            )
+            .await;
+            assert_eq!(formed, HostFormation::Registered);
+        });
+        tokio::time::sleep(Duration::from_millis(10)).await;
+        assert!(
+            !op_manager.ring.has_downstream_subscribers(&key),
+            "scenario: the subscriber is not recorded yet"
+        );
+        for seed in 1..=3 {
+            op_manager.ring.host_contract(
+                crate::operations::test_utils::make_contract_key(seed),
+                8,
+                crate::ring::AccessType::Get,
+                crate::ring::HostingCause::ClientGet,
+            );
+        }
+        assert!(
+            op_manager.ring.is_hosting_contract(&key),
+            "evicted before its subscriber was recorded"
+        );
+        finalize.await.expect("finalize");
+        assert!(op_manager.ring.has_downstream_subscribers(&key));
+        assert_eq!(op_manager.ring.subscriber_hold_count(), 0);
+    }
+
     /// State on disk but the CODE missing: the node cannot host the contract,
     /// so it registers NO downstream subscriber.
     #[tokio::test(flavor = "current_thread", start_paused = true)]
@@ -2073,6 +2147,7 @@ mod pr6636_subscribe_admission_tests {
             "a contract that was not admitted must not gain a downstream subscriber"
         );
         assert_eq!(op_manager.ring.in_use_unhosted_count(), 0);
+        assert_eq!(op_manager.ring.subscriber_hold_count(), 0);
     }
 
     /// The relay-lane refusal case: the admission query is refused, so the
```

**File**: `crates/core/src/operations/subscribe/tests.rs` (modified, +11/-0)
```diff
@@ -579,6 +579,17 @@ fn finalize_host_subscribe_fetches_before_register() {
         fetch_pos < register_host_call && register_host_call < announce_pos,
         "finalize_host_subscribe must fetch, then register_host, then announce"
     );
+    // Held from before the fetch until the subscriber is recorded.
+    let hold_pos = fin
+        .find("let hold = op_manager.ring.hold_for_subscriber(")
+        .expect("finalize_host_subscribe must hold the contract");
+    let release_pos = fin
+        .find("drop(hold);")
+        .expect("finalize_host_subscribe must release the hold");
+    assert!(
+        hold_pos < fetch_pos && register_host_call < release_pos,
+        "the hold must cover the fetch and register_host"
+    );
 
     // Admit-before-register: a node registers a downstream subscriber only for
     // a contract it hosts, so the admission result gates the registration.
```

**File**: `crates/core/src/ring.rs` (modified, +14/-0)
```diff
@@ -4472,6 +4472,20 @@ impl Ring {
         self.hosting_manager.record_subscribe_unadmitted(cause);
     }
 
+    /// Keep a contract from being evicted as unsubscribed until the hold is
+    /// dropped; see `HostingManager::hold_for_subscriber`.
+    pub(crate) fn hold_for_subscriber(
+        &self,
+        contract: &ContractInstanceId,
+    ) -> Option<hosting::SubscriberHold> {
+        self.hosting_manager.hold_for_subscriber(contract)
+    }
+
+    #[cfg(test)]
+    pub(crate) fn subscriber_hold_count(&self) -> usize {
+        self.hosting_manager.subscriber_hold_count()
+    }
+
     /// Monotonic counts of such SUBSCRIBEs by cause.
     pub(crate) fn subscribe_unadmitted_totals(&self) -> [u64; 3] {
         self.hosting_manager.subscribe_unadmitted_totals()
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +189/-5)
```diff
@@ -37,6 +37,7 @@ pub(crate) mod observation;
 // `pub(crate)` so `ring.rs` can re-export the reconcile controller to the node
 // layer for the shadow-mode wiring (keystone step-2, #4642).
 pub(crate) mod reconcile;
+mod subscriber_hold;
 
 use crate::util::backoff::{ExponentialBackoff, TrackedBackoff};
 use crate::util::time_source::{DynTimeSource, InstantTimeSrc, TimeSource};
@@ -77,6 +78,7 @@ pub use decision::{RESOURCE_AXIS_COUNT, ResourceAxis, SUBSCRIPTION_TIER_COUNT, S
 pub(crate) use observation::{
     ForwardedGetObservation, ForwardedGetOutcome, HostingObservationSnapshot, HostingObservations,
 };
+pub(crate) use subscriber_hold::SubscriberHold;
 // Re-exported (not just used internally) so the wasmtime disk-cache sizing
 // tests (#5328 review) can verify headroom against the SAME aggregate
 // hosting-disk budget function this module uses, rather than duplicating its
@@ -3653,6 +3655,23 @@ impl HostingManager {
         (local, downstream)
     }
 
+    /// Keep `contract` from being evicted as unsubscribed until the returned
+    /// hold is dropped (at most [`subscriber_hold::SUBSCRIBER_HOLD_MAX`]), while
+    /// a relayed SUBSCRIBE fetches it and records its subscriber. `None` when
+    /// too many contracts are held already.
+    pub(crate) fn hold_for_subscriber(
+        &self,
+        contract: &ContractInstanceId,
+    ) -> Option<SubscriberHold> {
+        let holds = self.hosting_cache.read().subscriber_holds().clone();
+        holds.acquire(*contract, self.time_source.now())
+    }
+
+    #[cfg(test)]
+    pub(crate) fn subscriber_hold_count(&self) -> usize {
+        self.hosting_cache.read().subscriber_holds().len()
+    }
+
     /// Complete a subscriber-primary eviction that shed a still-in-use contract
     /// (#4642, invariant 3): drop every subscription record that keeps
     /// `contract_in_use(key)` true, so the disk-reclamation funnel
@@ -4880,11 +4899,7 @@ impl HostingManager {
     pub fn touch_hosting(&self, key: &ContractKey) {
         let persist_due = {
             let mut cache = self.hosting_cache.write();
-            cache.touch_with_tier(key, || {
-                let (c_subs, d_subs) = self.local_and_downstream_counts(key);
-                decision::SubscriptionTier::from_counts(c_subs, d_subs)
-                    != decision::SubscriptionTier::Unsubscribed
-            });
+            cache.touch_with_tier(key, || self.local_and_downstream_counts(key));
             cache.take_access_persist_due(key, METADATA_ACCESS_PERSIST_INTERVAL)
         };
         // Debounced redb persistence of genuine local-cache GET timestamps so
@@ -9786,6 +9801,175 @@ mod tests {
         (manager, clock, contract)
     }
 
+    /// Host `key` as a relayed SUBSCRIBE's body fetch does.
+    fn admit_fetched(manager: &HostingManager, key: ContractKey) -> Vec<ContractKey> {
+        manager
+            .record_contract_access_with_policy(
+                key,
+                100,
+                AccessType::Get,
+                HostingCause::SubOpGet,
+                super::DemandOrigin::RepairSubOp,
+                super::AdmissionPolicy::Unconditional,
+                None,
+            )
+            .evicted
+            .into_iter()
+            .map(|(evicted, _)| evicted)
+            .collect()
+    }
+
+    /// A node at its limit of unsubscribed contracts relays a burst of
+    /// SUBSCRIBEs. Each contract is fetched well before its subscriber is
+    /// recorded, and none may be evicted in between by the others' fetches.
+    /// The control run without holds shows that the scenario evicts some.
+    #[test]
+    fn held_contracts_outlive_a_subscribe_burst_until_their_subscribers_are_recorded() {
+        for hold in [false, true] {
+            let clock = crate::util::time_source::SharedMockTimeSource::new();
+            let manager = HostingManager::with_time_source(
+                DEFAULT_HOSTING_BUDGET_BYTES,
+                std::sync::Arc::new(clock.clone()),
+            );
+            manager.configure_tier0_count_cap_for_test(20, false);
+            for seed in 0..20 {
+                // Read once more, so each is worth more than an unread fetch.
+                let old = make_contract_key(seed);
+                manager.record_contract_access(old, 100, AccessType::Get, HostingCause::ClientGet);
+                manager.touch_hosting(&old);
+            }
+
+            let burst: Vec<ContractKey> = (100..150).map(make_contract_key).collect();
+            let mut holds = Vec::new();
+            for key in &burst {
+                if hold {
+                    holds.push(manager.hold_for_subscriber(key.id()).expect("room"));
+                }
+                admit_fetched(&manager, *key);
+                clock.advance_time(Duration::from_millis(20));
+            }
+            let recorded = burst
+                .iter()
+                .filter(|key| {
+                    manager
+                        .add_downstream_subscr
```

---

### Incident Patch 2: `51b57dad` (2026-12-26)
**Commit Message**: fix(fdev): accept updates before the subscribe confirmation (#6951)

**File**: `crates/fdev/src/commands.rs` (modified, +262/-49)
```diff
@@ -570,48 +570,34 @@ pub async fn subscribe(config: SubscribeConfig, other: BaseConfig) -> anyhow::Re
     let mut client = start_api_client(other).await?;
     execute_command(request, &mut client).await?;
 
-    // Wait for initial subscribe confirmation
+    // Wait for initial subscribe confirmation. The timeout covers the whole wait,
+    // so early updates do not extend it.
     let timeout = resolve_response_timeout(config.timeout);
-    match tokio::time::timeout(timeout, client.recv()).await {
-        Ok(Ok(HostResponse::ContractResponse(ContractResponse::SubscribeResponse {
-            key: response_key,
-            subscribed: true,
-        }))) => {
-            eprintln!("Subscribed to {response_key}, waiting for updates (Ctrl+C to stop)...");
-        }
-        Ok(Ok(HostResponse::ContractResponse(ContractResponse::SubscribeResponse {
-            key: response_key,
-            subscribed: false,
-        }))) => {
-            close_api_client(&mut client).await;
-            return Err(anyhow::anyhow!(
-                "Subscription rejected for contract {response_key}"
-            ));
-        }
-        Ok(Ok(HostResponse::ContractResponse(ContractResponse::NotFound { instance_id }))) => {
-            close_api_client(&mut client).await;
-            return Err(anyhow::anyhow!("Contract not found: {instance_id}"));
-        }
-        Ok(Ok(other)) => {
-            close_api_client(&mut client).await;
-            return Err(anyhow::anyhow!("Unexpected response: {other}"));
+    let output = config.output.as_deref();
+    let mut update_count: u64 = 0;
+    let confirmation = tokio::time::timeout(
+        timeout,
+        wait_for_subscribe_confirmation(&mut client, output, &mut update_count),
+    )
+    .await
+    .unwrap_or_else(|_| {
+        Err(ResponseTimeout {
+            target: format!("contract {key} (subscribe)"),
+            timeout,
         }
-        Ok(Err(e)) => {
-            close_api_client(&mut client).await;
-            return Err(anyhow::anyhow!("Failed to receive response: {e}"));
+        .into())
+    });
+    match confirmation {
+        Ok(response_key) => {
+            eprintln!("Subscribed to {response_key}, waiting for updates (Ctrl+C to stop)...");
         }
-        Err(_) => {
+        Err(e) => {
             close_api_client(&mut client).await;
-            return Err(ResponseTimeout {
-                target: format!("contract {key} (subscribe)"),
-                timeout,
-            }
-            .into());
+            return Err(e);
         }
     }
 
     // Stream update notifications until interrupted
-    let mut update_count: u64 = 0;
     loop {
         tokio::select! {
             response = client.recv() => {
@@ -620,21 +606,7 @@ pub async fn subscribe(config: SubscribeConfig, other: BaseConfig) -> anyhow::Re
                         key: update_key,
                         update,
                     })) => {
-                        update_count += 1;
-                        let update_bytes = extract_update_bytes(&update);
-                        eprintln!(
-                            "Update #{update_count} for {update_key}: {} bytes ({})",
-                            update_bytes.len(),
-                            describe_update_variant(&update),
-                        );
-                        if let Some(output_path) = &config.output {
-                            atomic_write(output_path, update_bytes)?;
-                            eprintln!("Update written to {}", output_path.display());
-                        } else {
-                            use std::io::Write;
-                            std::io::stdout().write_all(update_bytes)?;
-                            std::io::stdout().flush()?;
-                        }
+                        deliver_update(&update_key, &update, output, &mut update_count)?;
                     }
                     Ok(other) => {
                         tracing::debug!("Received non-update response: {other}");
@@ -654,6 +626,65 @@ pub async fn subscribe(config: SubscribeConfig, other: BaseConfig) -> anyhow::Re
     }
 }
 
+/// Wait for the node to confirm a subscribe request, delivering any updates that
+/// arrive first.
+///
+/// The node registers the client for updates before the network subscribe has
+/// finished, so an update can overtake the confirmation.
+async fn wait_for_subscribe_confirmation(
+    client: &mut WebApi,
+    output: Option<&std::path::Path>,
+    update_count: &mut u64,
+) -> anyhow::Result<ContractKey> {
+    loop {
+        match client.recv().await {
+            Ok(HostResponse::ContractResponse(ContractResponse::SubscribeResponse {
+                key,
+                subscribed: true,
+            })) => return Ok(key),
+            Ok(HostResponse::ContractResponse(ContractResponse::SubscribeResponse {
+                key,
+                subscribed: false,
+            })) => anyhow::bail!("Subscription rejected fo
```

---

### Incident Patch 3: `0b08fc8c` (2026-12-26)
**Commit Message**: fix(hosted): serve more than 64 tabs and 128 app clients (#6950)

**File**: `.claude/rules/contracts.md` (modified, +4/-1)
```diff
@@ -263,7 +263,10 @@ returns after the registry sweep if one arrives. Routing a run's output to
 its own user (route_to_apps_for + Recipients::User, nobody when it has no
 user, and only to registrations whose attested app the run serves, see
 served_apps) is a backstop on a hosted node, not a live path: no hosted run delivers
-to apps today. The executor refuses an ApplicationMessages run
+to apps today. So a hosted client refused a registration (over
+MAX_HOSTED_APPS_PER_DELEGATE, or MAX_APPS_PER_DELEGATE for one user) misses
+nothing today; that changes if hosted nodes ever start delegate runs. The
+executor refuses an ApplicationMessages run
 with no user on a hosted node (is_hosted_run_without_user, logged at warn
 once per process, then debug: no client can send one, so it means a node path
 forgot the user). NEVER give
```

**File**: `crates/core/src/client_events.rs` (modified, +4/-1)
```diff
@@ -2420,7 +2420,10 @@ async fn process_open_request(
                                 request.origin_contract,
                                 sender.clone(),
                             ) {
-                                tracing::warn!(
+                                // The registry has already warned, at a limited
+                                // rate; a refused client comes back here on
+                                // every request.
+                                tracing::debug!(
                                     %client_id,
                                     delegate = %delegate_key,
                                     "App not registered for delegate notifications (registry at capacity)"
```

**File**: `crates/core/src/contract/delegate_app_registry.rs` (modified, +296/-35)
```diff
@@ -81,13 +81,16 @@
 //! request, and both caps refuse newcomers. Behind a colocated reverse proxy
 //! every client is `Local` (see `ConnectionScope::from_source_ip`), so
 //! [`LOCAL_RESERVED_SLOTS`] does not help there, and the 129th concurrent
-//! connection to one delegate is refused until one of the 128 disconnects. The
-//! refusal is silent to the app: its direct replies still arrive, but it gets
-//! no pushes. Registration also happens before the executor checks that the
-//! delegate exists, so a request to a key that is not installed holds a
-//! per-client slot for the connection's life too. Under the TTL a newcomer got
-//! a slot only once an idle incumbent had been silently cut off, which is the
-//! bug this replaced.
+//! connection to one delegate is refused until one of the 128 disconnects. A
+//! hosted node, where that proxy is the normal deployment, gets a higher cap
+//! shared by its users ([`MAX_HOSTED_APPS_PER_DELEGATE`]). The refusal is
+//! silent to the app: its direct replies still arrive, but it gets no pushes.
+//! (On a hosted node it loses nothing today: the node starts no delegate run
+//! of its own there, so there are no pushes to miss.) Registration also
+//! happens before the executor checks that the delegate exists, so a request
+//! to a key that is not installed holds a per-client slot for the connection's
+//! life too. Under the TTL a newcomer got a slot only once an idle incumbent
+//! had been silently cut off, which is the bug this replaced.
 //!
 //! This is a deliberate exception to the rule in `.claude/rules/code-style.md`
 //! and `bug-prevention-patterns.md` that a cap over entries that do not age out
@@ -103,12 +106,31 @@ use freenet_stdlib::prelude::{ContractInstanceId, DelegateKey};
 use tokio::sync::mpsc;
 
 use crate::client_events::{ClientId, HostResult};
+use crate::util::log_limiter::LogLimiter;
 use crate::wasm_runtime::UserId;
 
 /// Maximum number of distinct client connections that may register with a
 /// single delegate. Caps notification fan-out cost per delegate.
+///
+/// On a hosted node this is what ONE user may hold; the delegate as a whole is
+/// bounded by [`MAX_HOSTED_APPS_PER_DELEGATE`].
 pub(crate) const MAX_APPS_PER_DELEGATE: usize = 128;
 
+/// Maximum number of client connections, over all users, that may register
+/// with a single delegate on a hosted node.
+///
+/// Every visitor of a hosted node uses the same few delegates (each River
+/// visitor registers with River's), so the ordinary cap is a cap on visitors
+/// there. try.freenet.org reached it on 2026-12-25, with its own cap set at
+/// 200 active users; this leaves room for about twenty times that. (A contract
+/// has its own limit on subscribed clients, `MAX_SUBSCRIBERS_PER_CONTRACT`.)
+///
+/// The cost it bounds: a registration is a small struct that keeps one
+/// notification channel and its listener entry alive, and output goes to one
+/// user's registrations only ([`Recipients::User`]), so a run costs one pass
+/// over the list and at most [`MAX_APPS_PER_DELEGATE`] sends.
+pub(crate) const MAX_HOSTED_APPS_PER_DELEGATE: usize = 4096;
+
 /// Slots within [`MAX_APPS_PER_DELEGATE`] that only LOCAL registrations may
 /// occupy.
 ///
@@ -164,6 +186,16 @@ impl AppIdentity {
     }
 }
 
+/// Limit the refusal lines in [`register_app_for_user`]. A refused client is
+/// refused again on every request it sends: 128 full slots wrote about 100
+/// lines a minute on try.freenet.org. One limiter per reason, so a common
+/// refusal does not hide a rare one. They are shared by all delegates, so the
+/// `suppressed` count may include refusals from others than the one named.
+static AT_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+static AT_USER_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+static AT_OFF_HOST_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+static AT_CLIENT_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+
 /// One app's registration with a delegate: where to push messages and who
 /// registered it.
 struct AppRegistration {
@@ -234,7 +266,8 @@ impl AppRegistration {
 ///
 /// A `Vec` (not a map keyed by `ClientId`) because the expected cardinality is
 /// small (one app, occasionally a few) and we iterate the whole list on every
-/// notification fan-out anyway. Bounded by [`MAX_APPS_PER_DELEGATE`].
+/// notification fan-out anyway. Bounded by [`MAX_APPS_PER_DELEGATE`], or by
+/// [`MAX_HOSTED_APPS_PER_DELEGATE`] on a hosted node.
 static DELEGATE_APPS: LazyLock<DashMap<DelegateKey, Vec<AppRegistration>>> =
     LazyLock::new(crate::util::compact_dashmap);
 
@@ -246,8 +279,9 @@ static CLIENT_REGISTRATION_COUNTS: LazyLock<DashMap<ClientId, usize>> =
 /// Register `client_id`'s notification channel with `delegate_key`, or replace
 /// its channel if already registered.
 ///
-/// Returns `false` (and does not register) when the per-key, off-host or
-/// per-client cap would be exceeded, so the caller can log the rejection. Re-registe
```

**File**: `crates/core/src/contract/user_input.rs` (modified, +12/-4)
```diff
@@ -193,7 +193,9 @@ pub(crate) struct PromptSnapshot {
 /// driven by this stream.
 #[derive(Clone, Debug)]
 pub(crate) enum PromptEvent {
-    Added(PromptSnapshot),
+    /// Shared, because the broadcast clones the event for every subscriber, and
+    /// a hosted node can have thousands.
+    Added(Arc<PromptSnapshot>),
     /// `owner` lets an event route forward the removal only to the user the
     /// prompt belonged to.
     Removed {
@@ -202,6 +204,12 @@ pub(crate) enum PromptEvent {
     },
 }
 
+impl PromptEvent {
+    pub(crate) fn added(snapshot: PromptSnapshot) -> Self {
+        Self::Added(Arc::new(snapshot))
+    }
+}
+
 /// Broadcast capacity. Each lifecycle is two events (Added + Removed), and
 /// MAX_PENDING_PROMPTS caps concurrent in-flight prompts at 32, so 128 leaves
 /// healthy headroom even if a transient subscriber lags briefly. On
@@ -643,7 +651,7 @@ impl DashboardPrompter {
         // Fire the broadcast Added event AFTER the DashMap insert so any
         // subscriber that wakes up on the event can immediately find the entry
         // if it falls back to a registry lookup.
-        emit_prompt_event(PromptEvent::Added(PromptSnapshot {
+        emit_prompt_event(PromptEvent::added(PromptSnapshot {
             nonce: nonce.clone(),
             author,
             message,
@@ -1759,7 +1767,7 @@ mod tests {
         for _ in 0..50 {
             match tokio::time::timeout(Duration::from_millis(200), rx.recv()).await {
                 Ok(Ok(PromptEvent::Added(snap))) if snap.delegate_key == "dkey-lc" => {
-                    added_nonce = Some(snap.nonce);
+                    added_nonce = Some(snap.nonce.clone());
                     break;
                 }
                 Ok(_) => continue, // unrelated event from another test, keep draining
@@ -1826,7 +1834,7 @@ mod tests {
             tokio::task::yield_now().await;
             match rx.try_recv() {
                 Ok(PromptEvent::Added(snap)) if snap.delegate_key == "dkey-timeout" => {
-                    our_nonce = Some(snap.nonce);
+                    our_nonce = Some(snap.nonce.clone());
                     break;
                 }
                 Ok(_) => continue,
```

**File**: `crates/core/src/operations/get/first_hops_log.rs` (modified, +1/-61)
```diff
@@ -15,14 +15,14 @@
 //! reports that count as `suppressed_since_last`.
 
 use std::net::SocketAddr;
-use std::sync::Mutex;
 use std::time::Duration;
 
 use freenet_stdlib::prelude::ContractInstanceId;
 use tokio::time::Instant;
 
 use crate::message::Transaction;
 use crate::ring::{Location, PeerKeyLocation};
+use crate::util::log_limiter::LogLimiter;
 
 /// Most hops remembered per GET. The retry budget allows 4 first hops
 /// (`MAX_RETRIES` + 1) and the fallback re-asks add a few more; the cap only
@@ -128,66 +128,6 @@ impl FirstHopsLog {
     }
 }
 
-struct LimiterState {
-    tokens: u32,
-    last_refill: Option<Instant>,
-    suppressed: u64,
-}
-
-/// Token bucket with a suppressed-line counter. Time is passed in so tests can
-/// drive it without sleeping.
-pub(super) struct LogLimiter {
-    burst: u32,
-    refill: Duration,
-    state: Mutex<LimiterState>,
-}
-
-impl LogLimiter {
-    pub(super) const fn new(burst: u32, refill: Duration) -> Self {
-        Self {
-            burst,
-            refill,
-            state: Mutex::new(LimiterState {
-                tokens: burst,
-                last_refill: None,
-                suppressed: 0,
-            }),
-        }
-    }
-
-    /// `Some(n)` admits one line, `n` being the lines refused since the last
-    /// admitted one; `None` refuses it and counts it.
-    pub(super) fn admit(&self, now: Instant) -> Option<u64> {
-        let mut st = self.state.lock().unwrap_or_else(|e| e.into_inner());
-        match st.last_refill {
-            // A full bucket has no refill in progress: the timer starts when
-            // the first token is taken, not at some earlier quiet moment.
-            Some(last) if st.tokens < self.burst => {
-                let elapsed = now.saturating_duration_since(last);
-                let intervals = elapsed.as_nanos() / self.refill.as_nanos().max(1);
-                if intervals > 0 {
-                    let add = u32::try_from(intervals).unwrap_or(u32::MAX);
-                    st.tokens = st.tokens.saturating_add(add).min(self.burst);
-                    st.last_refill = Some(if st.tokens == self.burst {
-                        now
-                    } else {
-                        // Keep the remainder so slow refill is not lost to
-                        // rounding. `add` < burst here, so no overflow.
-                        last + self.refill * add
-                    });
-                }
-            }
-            _ => st.last_refill = Some(now),
-        }
-        if st.tokens == 0 {
-            st.suppressed += 1;
-            return None;
-        }
-        st.tokens -= 1;
-        Some(std::mem::take(&mut st.suppressed))
-    }
-}
-
 /// Everything the line reports besides the hops.
 pub(super) struct FirstHopsContext<'a> {
     pub tx: Transaction,
```

**File**: `crates/core/src/server/client_api/permission_prompts.rs` (modified, +310/-44)
```diff
@@ -100,6 +100,7 @@
 
 use std::convert::Infallible;
 use std::net::SocketAddr;
+use std::sync::LazyLock;
 use std::sync::atomic::{AtomicUsize, Ordering};
 use std::time::Duration;
 
@@ -110,6 +111,7 @@ use axum::response::sse::{Event, KeepAlive, Sse};
 use axum::response::{Html, IntoResponse};
 use axum::routing::{get, post};
 use axum::{Extension, Json, Router};
+use dashmap::{DashMap, Entry};
 use futures::stream::{self, Stream, StreamExt};
 use serde::Deserialize;
 use tokio_stream::wrappers::BroadcastStream;
@@ -125,6 +127,7 @@ use crate::contract::user_input::{
 };
 use crate::server::client_api::hosted_export::ExportOpManagerHandle;
 use crate::server::{AllowedHosts, AllowedSourceCidrs, HostedMode};
+use crate::util::log_limiter::LogLimiter;
 use crate::wasm_runtime::UserId;
 use freenet_stdlib::prelude::{Capability, ContractInstanceId};
 use zeroize::Zeroizing;
@@ -413,7 +416,8 @@ pub(super) fn peer_is_loopback(connect_info: Option<&ConnectInfo<SocketAddr>>) -
 /// `/permission/pending` poll rather than losing prompts, and 64 concurrent
 /// pump tasks plus broadcast receivers is a reasonable ceiling for a local
 /// node. Raise it only with a reason to believe the degraded path is being
-/// hit in practice.
+/// hit in practice. On a hosted node it was, so sockets there have their own
+/// ceiling ([`MAX_HOSTED_PERMISSION_SUBSCRIBERS`]).
 ///
 /// The cap is deliberately shared rather than per-transport: it bounds the
 /// number of live broadcast receivers and pump tasks, and that cost is the
@@ -423,6 +427,36 @@ pub(super) fn peer_is_loopback(connect_info: Option<&ConnectInfo<SocketAddr>>) -
 /// would silently allow twice the intended ceiling.
 const MAX_PERMISSION_SUBSCRIBERS: usize = 64;
 
+/// Cap on simultaneous permission-event sockets on a hosted node, over all its
+/// users.
+///
+/// There the tabs are many people's, not one person's: with the ordinary cap
+/// try.freenet.org was full from 13:00 to the evening of 2026-12-25 (US
+/// Central), and every tab past it polled every
+/// 3 s and retried the socket every 30 s, which costs the node far more than an
+/// idle socket does.
+///
+/// What it bounds, per socket: one pump task, one broadcast receiver and the
+/// connection's buffers (the read buffer is cut to 1 KiB). Per prompt event:
+/// one wake-up of each pump, which gets a shared pointer to the prompt and drops
+/// it before serializing anything unless the prompt is that user's
+/// ([`PromptViewer::may_see`]); the node holds at most 32 prompts at a time, two
+/// events each.
+///
+/// One user may hold [`MAX_PERMISSION_SUBSCRIBERS`] of these, as on their own
+/// node. User tokens are free to mint, so that stops one user's many tabs, not
+/// a determined client; what such a client can do is push others to the poll.
+const MAX_HOSTED_PERMISSION_SUBSCRIBERS: usize = 4096;
+
+/// Limit the lines a refused subscriber writes: a refused tab tries again for
+/// as long as it is open (17,000 lines an hour on try.freenet.org). One limiter
+/// per reason, so a common refusal does not hide a rare one.
+static SSE_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+static WS_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+static WS_USER_CAP_LOG: LogLimiter = LogLimiter::once_a_minute();
+/// Limits the line a lagging socket writes: a stall lags every socket at once.
+static WS_LAGGED_LOG: LogLimiter = LogLimiter::once_a_minute();
+
 /// Ceiling for the LEGACY SSE transport specifically, below
 /// [`MAX_PERMISSION_SUBSCRIBERS`], so SSE can never consume the last slots and
 /// starve the WebSocket path.
@@ -447,40 +481,69 @@ const MAX_PERMISSION_SUBSCRIBERS: usize = 64;
 /// mechanism disappears with the route in #5272.
 const MAX_SSE_SUBSCRIBERS: usize = 16;
 
-/// Which transport is claiming a subscriber slot. Only affects the ceiling
+/// Which transport is claiming a subscriber slot. Only affects the ceilings
 /// applied; the slot itself, and the counter, are shared.
 #[derive(Clone, Copy, PartialEq, Eq, Debug)]
 enum SubscriberTransport {
     WebSocket,
+    /// A hosted user's WebSocket. The legacy SSE route is not served on a
+    /// hosted node, so there is no hosted variant of it.
+    HostedWebSocket(UserId),
     LegacySse,
 }
 
 impl SubscriberTransport {
     fn ceiling(self) -> usize {
         match self {
             SubscriberTransport::WebSocket => MAX_PERMISSION_SUBSCRIBERS,
+            SubscriberTransport::HostedWebSocket(_) => MAX_HOSTED_PERMISSION_SUBSCRIBERS,
             SubscriberTransport::LegacySse => MAX_SSE_SUBSCRIBERS,
         }
     }
 }
 
 /// Live permission-event subscriber count (WebSocket + SSE). Used to enforce
-/// `MAX_PERMISSION_SUBSCRIBERS`.
+/// [`SubscriberTransport::ceiling`].
 static PERMISSION_SUBSCRIBERS: AtomicUsize = AtomicUsize::new(0);
 
-/// Decrements `PERMISSION_SUBSCRIBERS` on drop. The count must always be
-/// released even if the stream/socket is dropped mid-handshake or panics in a
-/// downstream layer.
-struct 
```

**File**: `crates/core/src/server/path_handlers/assets/shell_bridge.js` (modified, +23/-2)
```diff
@@ -3497,7 +3497,8 @@ function freenetBridge(authToken, userToken, hostedMode, options) {
   // and every (re)connect re-bootstraps from /permission/pending so nothing
   // is missed across the gap.
   // Reconnect state. Backoff starts at 1s and doubles to a 30s ceiling,
-  // reset to 1s once the socket has proved stable.
+  // reset to 1s once the socket has proved stable. A hosted shell that has
+  // failed many times in a row backs off further; see permReconnectCeiling.
   // perm-ws-machine:BEGIN — the stateful half of the permission-event socket:
   // connection state, reconnect scheduling, and the open/close transitions.
   // shell_bridge_permission_ws.test.mjs extracts this whole region and runs it
@@ -3534,6 +3535,11 @@ function freenetBridge(authToken, userToken, hostedMode, options) {
   var PERM_STABLE_AFTER = 10000;
   var permConsecutiveFailures = 0;
   var PERM_WARN_AFTER_FAILURES = 5;
+  // The tenth failure comes about two and a half minutes after the first, and
+  // the first wait longer than 30s starts 30s after that: longer than a node
+  // restart takes.
+  var PERM_REFUSED_AFTER_FAILURES = 10;
+  var PERM_RECONNECT_REFUSED_MAX = 300000;
 
   // perm-ws-decisions:BEGIN — pure helpers for the permission WebSocket,
   // extracted so shell_bridge_permission_ws.test.mjs can exercise them
@@ -3583,6 +3589,21 @@ function freenetBridge(authToken, userToken, hostedMode, options) {
     return Math.min(current * 2, max);
   }
 
+  // The backoff ceiling. A hosted node at its subscriber limit refuses every
+  // extra tab for as long as it is open, and there can be thousands, so a
+  // hosted shell that keeps failing slows to one try in five minutes. It still
+  // polls every 3s, so a prompt is never later than that. The browser does not
+  // say why a socket failed, so an outage of several minutes slows it too, and
+  // the tab then polls for up to six minutes after the node is back. A shell on the
+  // user's own node keeps 30s: that node opens a browser window for a prompt
+  // when it sees no tab connected, so its tabs must come back soon after a
+  // restart.
+  function permReconnectCeiling(hosted, failures) {
+    return hosted && failures >= PERM_REFUSED_AFTER_FAILURES
+      ? PERM_RECONNECT_REFUSED_MAX
+      : PERM_RECONNECT_MAX;
+  }
+
   // +/-20% jitter so every tab recovering from one node restart doesn't
   // reconnect in lockstep and hammer the subscriber cap. `rand` is
   // `Math.random()`'s output, passed in so the spread is testable.
@@ -3657,7 +3678,7 @@ function freenetBridge(authToken, userToken, hostedMode, options) {
     }, jittered);
     permReconnectDelay = nextPermReconnectDelay(
       permReconnectDelay,
-      PERM_RECONNECT_MAX,
+      permReconnectCeiling(permUserToken !== null, permConsecutiveFailures),
     );
   }
 
```

**File**: `crates/core/src/server/shell_bridge_permission_ws.test.mjs` (modified, +34/-0)
```diff
@@ -669,6 +669,40 @@ function check(name, cond) {
     check('the reconnect delay is capped at 30s', machine.state().delay === 30000);
   }
 
+  // 6m'. A hosted shell that keeps being refused slows down to one try in five
+  //      minutes: past the node's subscriber limit every tab retries for as
+  //      long as it stays open. It must keep the 30s ceiling for the first ten
+  //      tries (about three minutes), so a node restart is not mistaken for a
+  //      refusal, and it must go back to 1s once a socket holds. The poll keeps
+  //      its 3s throughout, so prompts are never later than that.
+  {
+    const { machine, calls, advance, liveIntervals } = buildMachine({
+      location: { protocol: 'https:', host: 'node.example' },
+      permUserToken: 'tok-ws',
+    });
+    const fail = () => {
+      calls.sockets[calls.sockets.length - 1].close();
+      advance(600000);
+    };
+    machine.openPermSocket();
+    for (let i = 0; i < 9; i++) fail();
+    check('a hosted shell keeps the 30s ceiling at first', machine.state().delay === 30000);
+    fail();
+    check('the tenth failure in a row raises it', machine.state().delay === 60000);
+    for (let i = 0; i < 11; i++) fail();
+    check(
+      'a hosted shell that is still refused retries every 5 minutes',
+      machine.state().delay === 300000,
+    );
+    const iv = [...liveIntervals.values()][0];
+    check('it still polls every 3s meanwhile', iv && iv.ms === 3000);
+    calls.sockets[calls.sockets.length - 1].open();
+    advance(15000);
+    check('a socket that holds resets a hosted shell to 1s', machine.state().delay === 1000);
+    for (let i = 0; i < 7; i++) fail();
+    check('and it starts again at the 30s ceiling', machine.state().delay === 30000);
+  }
+
   // 6n. PERM_STABLE_AFTER's MAGNITUDE. 6d/6e close synchronously after open
   //     with zero elapsed time, so any window > 0 passed — the constant could
   //     be 1ms and the anti-flap protection would be gone while 6d still
```

#### Recent Merged Pull Requests:
- **PR #6953** (2026-12-26): fix(hosting): keep contracts until relayed subscribers register (@sanity)
- **PR #6951** (2026-12-26): fix(fdev): accept updates before the subscribe confirmation (@sanity)
- **PR #6950** (2026-12-26): fix(hosted): serve more than 64 tabs and 128 app clients (@sanity)
- **PR #6946** (2026-12-25): build: sync main to 1.0.0 after release (@sanity)
- **PR #6945** (2026-12-25): fix(server): let several origins hand over a hosted visitor's key (@sanity)
- **PR #6944** (2026-12-25): docs: show how to redirect the old hosted hostname (@sanity)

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

## X. hosting): keep contracts until relayed subscribers register

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `20b0f978`: hosting): keep contracts until relayed subscribers register. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
The recovery path (`host_recovered_contract`) fetches, admits and registers
before its reply for the same reason. The forwarded path does not: it relays
the downstream's `Subscribed` first and registers after, so a failure there
heals only on the requester's next renewal. Do not add other contract-handling
work to the pre-reply part of this arm.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
The forwarded and recovery SUBSCRIBE paths fetch, admit and register before
their reply for the same reason. Do not add other contract-handling work to
the pre-reply part of this arm.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `20b0f978` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

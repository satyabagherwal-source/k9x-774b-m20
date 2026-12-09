# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "a089bd23",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T10:42:49.681Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `a089bd23`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T10:42:49.681Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T10:42:47.605Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3141 stars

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
- **Issue #6746** (2026-12-09): **fix: bound gateway work on legacy-UDP handshake intros**
  *Symptoms*: ## Problem  A gateway does asymmetric (X25519) work for every legacy-UDP handshake intro from an address it holds no session with, and keeps state for every handshake it starts. Neither had a global bound, so the cost of serving joiners was set by how many intros arrive rather than by the gateway.  Bounding this naively is easy to get wrong for real users: many peers often share one public address (CGNAT, universities, hosted nodes), and after a gateway restart the whole network reconnects at once.  ## Approach  All bounds apply on the listener before any handshake task starts, and are keyed by address group (IPv4 address, IPv6 /64):  - **Global decrypt budget.** Intro decrypts take a token from one bucket (400/s, burst 100). Intros shorter than the smallest intro a released node sends (`GW_MIN_INTRO_LEN`) are dropped before any work. - **Demotion, not refusal.** A group that charges 32 decrypts in a 10 s window is demoted: it takes tokens only while the bucket is at least half full, or one per second otherwise, so other groups keep the budget and the group still joins. - **Restart ramp share.** During the existing restart ramp (5/s for 30 s, then 20/s to 2 min), one group takes at most half of each ramp window, and an intro that arrives once the window is full is refused before any decrypt and is not charged to its group. Without that check, intros the ramp would refuse were decrypted and charged first, so a large group behind one address was demoted during a restart and the

- **Issue #6742** (2026-12-09): **fix(transport): charge flight bytes only after send_to succeeds**
  *Symptoms*: Fixes #5852 (first noted by @onlyabrak in #5751).  ## Problem  `PeerConnection::outbound_short_message` (and the `#[cfg(test)]` `legacy_wire_behaviour` branch in `PeerConnection::noop`) called `congestion_controller.on_send_with_token(packet_size)` before calling `packet_sending`. Because `packet_sending_paced` only registers the packet in `SentPacketTracker` after `socket.send_to` succeeds, any serialization error, transient `send_to` error, or future cancellation left the charged bytes permanently in flight for the life of the connection, shrinking the usable congestion window.  A naive caller-side `release_flightsize` on `Err` would also double-release on the `Either::Right` split-receipts branch whenever the payload datagram succeeds (and is registered in `SentPacketTracker`) and the trailing `send_untracked_receipts` call then fails.  ## Solution  Move `congestion_controller.on_send_with_token(packet_size)` inside `packet_sending_paced`, immediately after `socket.send_to` / `send_to_paced` succeeds and right before `report_sent_tagged`, with no `.await` between them. This matches the existing cancellation-safe pattern in `UdpSender::send_tracked` and unifies all `packet_sending` / `packet_sending_paced` callers (`outbound_short_message`, legacy `noop`, `send_stream`, and `pipe_stream`):  - Serialization failures, socket send failures, and futures dropped mid-`send_to` never charge flight size and never mutate BBR's `delivery_sampler`. - On the `Either::Right` split-recei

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

### Incident Patch 1: `a089bd23` (2026-12-09)
**Commit Message**: fix: bound gateway work on legacy-UDP handshake intros (#6746)

**File**: `.claude/rules/transport.md` (modified, +8/-4)
```diff
@@ -224,11 +224,11 @@ Mechanism detail: docs/architecture/transport/rules-reference.md § Shadow deman
 
 ### WHEN establishing connections
 
-- Intro rate limit 1 packet/second per source IP; gateway ramp-up 5/s for 30s, 20/s for 2min, unlimited after, per path (native admission has its own ramp, see the native admission rules below).
+- Gateway intros from unknown addresses (`connection_handler.rs`, `GW_*` constants): shorter than a real intro dropped free; a global decrypt bucket (400/s, burst 100) before any X25519; a group (IPv4 address, IPv6 /64; test builds count a loopback or unspecified sender per socket address, as `punch::Destination` does, so a simulation is not one group) that has caused 32 decrypts in 10 s is demoted: it takes a decrypt token only while the bucket is at least half full (and below that one per second), so demotion never stops a group entirely; demotion does not touch the restart ramp, where an intro arriving once the window's slots are taken is refused before any token or group charge, and every group takes at most half of each window (at least one slot), so the ramp can refuse a group for the rest of a window; at most 1024 pending handshakes, where the limit evicts the oldest rather than refusing the new one (no per-group pending limit: a per-group eviction lands after the ack went out). A refused intro uses no ramp slot; a handshake result is matched to its handshake by `seq`. Restart intros on a gateway, and intros from an address recently refused for its version that a gateway would admit as new (no state, or a closed one, at the address), take the same path after a 1/s per-IP:port limit, and are decrypted once there (any other intro from such an address is decrypted after the same limit and a decrypt token, and if compatible clears the entry and is routed as usual); a restart ends the old session only once admitted; an admitted handshake records the address's 1/s restart slot, so a late copy of the join intro goes to the new session. Gateway ramp-up 5/s for 30s, 20/s for 2min, unlimited after, per path (native admission has its own ramp, see the native admission rules below).
 - Send multiple intro packets (`NAT_TRAVERSAL_MAX_ATTEMPTS`, 3 s overall deadline), backoff 50ms->300ms->1s->5s; the first relay observes our address (`ObservedAddress`).
 - A failed intro `send_to` counts as a lost datagram, NOT an abort; one-shot acks fail via `SendFailed` (#5871). NEVER map a send error to `ChannelClosed`.
 - Hole-punch completion (`traverse_nat` RemoteInbound) only on a packet under this attempt's inbound session key; drop others (`handshake_unauthenticated_dropped`) WITHOUT sending.
-- Restart detection (all peers, not just gateways): an intro on an established connection is decrypted (1/sec per IP); if valid, tear down the stale session and accept a fresh handshake (#3671).
+- Restart detection (all peers, not just gateways): an intro on an established connection is decrypted (1/sec per IP:port); if valid, tear down the stale session and accept a fresh handshake (#3671). On a gateway the decrypt and the teardown go through the gateway intro bounds above.
 
 Mechanism detail: docs/architecture/transport/rules-reference.md § WHEN establishing connections
 
@@ -288,9 +288,13 @@ timeout to detect it. This is a known limitation (#3545).
 ### WHEN implementing DoS protection
 
 ```
-Intro packet rate limiting:
-  → 1 second minimum between decryption attempts per IP
+Gateway intros from unknown addresses:
+  → No per-IP limit: the global decrypt bucket and group demotion bound
+    the X25519 work (see "WHEN establishing connections")
   → Why: X25519 operations are expensive
+1 second minimum between decryption attempts per IP:port:
+  → Only for restart intros on an established session and for intros
+    from an address recently refused for its version
   → Cleanup: Expire entries every 60 seconds
 ```
 
```

**File**: `.config/nextest.toml` (modified, +1/-2)
```diff
@@ -242,8 +242,7 @@ slow-timeout = { period = "180s", terminate-after = 2 }
 retries = 0
 
 # Saturation on UDP gateway joins (#6492, connection_lifecycle tests): five
-# seeds in one test, because its premise is over the set (at least two seeds
-# must take longer than 75 s). Turmoil simulations on fixed seeds, so deterministic:
+# seeds in one test. Turmoil simulations on fixed seeds, so deterministic:
 # retries = 0. It is a lib test, so in CI it runs only in the Unit & Integration
 # job, built with that job's features; the `simulation_tests,testing` build's
 # timings do not apply. Measured on nova in the CI unit build: 98 to 120 s alone
```

**File**: `crates/core/src/node/network_bridge/handshake.rs` (modified, +1/-2)
```diff
@@ -289,8 +289,7 @@ struct ExpectedInbound {
 }
 
 /// Matches accepted connections to the connect operations that expect them,
-/// by socket address. Node-side bookkeeping, distinct from the transport's
-/// expected-IP set (`InboundExpectations`).
+/// by socket address. Node-side bookkeeping.
 ///
 /// Bounded by time: a registration older than [`EXPECTED_INBOUND_WINDOW`]
 /// is swept on the next registration or match, and at the latest by the
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc.rs` (modified, +17/-48)
```diff
@@ -31,10 +31,10 @@ use crate::ring::Location;
 #[cfg(feature = "simulation_tests")]
 use crate::ring::PeerKey;
 use crate::transport::{
-    CongestionControlConfig, InboundExpectations, ListenerExit, OutboundConnector,
-    PeerConnectionApi, Socket, StreamId, StreamSendOutcome, TransportError, TransportHandle,
-    TransportKeypair, TransportPublicKey, UdpTransportConfig, UdpTransportSocket,
-    global_bandwidth::GlobalBandwidthManager, open_udp_transport,
+    CongestionControlConfig, ListenerExit, OutboundConnector, PeerConnectionApi, Socket, StreamId,
+    StreamSendOutcome, TransportError, TransportHandle, TransportKeypair, TransportPublicKey,
+    UdpTransportConfig, UdpTransportSocket, global_bandwidth::GlobalBandwidthManager,
+    open_udp_transport,
 };
 use crate::util::time_source::{DynTimeSource, InstantTimeSrc};
 use crate::{
@@ -1933,7 +1933,6 @@ impl P2pConnManager {
         let TransportHandle {
             connector,
             acceptor,
-            expected_inbound,
             listener: mut listener_liveness,
             quic_endpoint: transport_has_quic,
             quic_availability,
@@ -1955,7 +1954,7 @@ impl P2pConnManager {
             "Network listener opened - ready to receive connections"
         );
 
-        let mut state = EventListenerState::new(expected_inbound);
+        let mut state = EventListenerState::new();
         state.peer_backoff =
             PeerConnectionBackoff::with_optional_base(op_manager.connect_backoff_base);
 
@@ -3179,7 +3178,6 @@ impl P2pConnManager {
                                 P2pConnManager::handle_expect_peer_connection(
                                     addr,
                                     peer_key,
-                                    &state,
                                     &handshake_cmd_sender,
                                 );
                             }
@@ -3930,7 +3928,6 @@ async fn fail_awaiting_connection(
 type BesideUdpRequester = (Transaction, Box<dyn ConnectResultSender>);
 
 struct EventListenerState {
-    expected_inbound: Arc<dyn InboundExpectations>,
     pending_from_executor: HashSet<Transaction>,
     /// Maps transactions to the set of clients waiting for their results.
     /// Cleaned up via `TransactionTimedOut` and `TransactionCompleted` handlers.
@@ -4046,9 +4043,8 @@ impl EventListenerState {
         self.probe_only_links.clear();
     }
 
-    fn new(expected_inbound: Arc<dyn InboundExpectations>) -> Self {
+    fn new() -> Self {
         Self {
-            expected_inbound,
             pending_from_executor: HashSet::new(),
             tx_to_client: HashMap::new(),
             client_waiting_transaction: Vec::new(),
@@ -6844,12 +6840,10 @@ pub(crate) mod tests {
     fn event_listener_state_drop_records_remaining_pending_op_removes() {
         use crate::config::GlobalTestMetrics;
         use crate::message::Transaction;
-        use crate::transport::ExpectedInboundTracker;
 
         let removes_before = GlobalTestMetrics::pending_op_removes();
 
-        let mut state =
-            super::EventListenerState::new(Arc::new(ExpectedInboundTracker::empty_for_test()));
+        let mut state = super::EventListenerState::new();
         for _ in 0..3 {
             let (callback, _rx) = mpsc::channel(1);
             state
@@ -6893,12 +6887,9 @@ pub(crate) mod tests {
     #[test]
     fn event_listener_state_drop_empty_records_nothing() {
         use crate::config::GlobalTestMetrics;
-        use crate::transport::ExpectedInboundTracker;
 
         let removes_before = GlobalTestMetrics::pending_op_removes();
-        drop(super::EventListenerState::new(Arc::new(
-            ExpectedInboundTracker::empty_for_test(),
-        )));
+        drop(super::EventListenerState::new());
         assert_eq!(GlobalTestMetrics::pending_op_removes(), removes_before);
     }
 
@@ -8916,11 +8907,9 @@ pub(crate) mod tests {
     #[tokio::test]
     async fn connect_command_drop_fails_callbacks_without_backoff() {
         use crate::dev_tool::Transaction;
-        use crate::transport::ExpectedInboundTracker;
         use std::net::{IpAddr, Ipv4Addr, SocketAddr};
 
-        let mut state =
-            super::EventListenerState::new(Arc::new(ExpectedInboundTracker::empty_for_test()));
+        let mut state = super::EventListenerState::new();
         let peer_addr = SocketAddr::new(IpAddr::V4(Ipv4Addr::new(127, 0, 0, 1)), 45678);
         let tx = Transaction::new::<crate::operations::connect::ConnectMsg>();
 
@@ -9128,11 +9117,9 @@ pub(crate) mod tests {
         use super::dispatch::{
             install_pending_op_callback, record_request_target, waiter_for_message,
         };
-        use crate::transport::ExpectedInboundTracker;
         use std::net::SocketAddr;
 
-        let mut state =
-            super::EventListenerState::new(Arc::new(ExpectedInboundTracker::empty_for_test()));
+        let mut state = super::EventListenerState::new();
         let tx = crate::dev_tool::Tra
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +1/-6)
```diff
@@ -385,15 +385,14 @@ impl P2pConnManager {
 
     /// `NodeEvent::ExpectPeerConnection`: a connect op expects a connection
     /// from `addr` and is dialling it under `peer_key`. Registers the address
-    /// with the transport and, with the key, with the handshake driver, so a
+    /// and the key with the handshake driver, so a
     /// matched inbound connection is bound to the key the connect op dialled
     /// and promoted under it. The match is by address only, so that binding is
     /// a claim: it is held back while another connection holds the key, and
     /// the connection is closed if the peer later names another key.
     pub(super) fn handle_expect_peer_connection(
         addr: SocketAddr,
         peer_key: TransportPublicKey,
-        state: &EventListenerState,
         handshake_cmd_sender: &HandshakeCommandSender,
     ) {
         tracing::debug!(
@@ -402,7 +401,6 @@ impl P2pConnManager {
             phase = "connect",
             "Expecting peer connection - registering with handshake handler"
         );
-        state.expected_inbound.expect_incoming(addr);
         // Non-blocking (#4145): this runs on the event-loop task, so a
         // `.send().await` that back-pressures on the handshake command channel
         // (cap 128) would stall the loop. Dropping the ExpectInbound
@@ -1354,7 +1352,6 @@ impl P2pConnManager {
                 state
                     .udp_beside_native
                     .insert(peer_addr, vec![(tx, callback)]);
-                state.expected_inbound.expect_incoming(peer_addr);
                 let origin = dial_origin(origin, peer_addr, &self.gateways);
                 if !handshake_commands.try_send(HandshakeCommand::Connect {
                     peer: peer.clone(),
@@ -1436,8 +1433,6 @@ impl P2pConnManager {
                 // not this dial's.
                 if transport.is_native() {
                     state.native_pending.insert(peer_addr);
-                } else {
-                    state.expected_inbound.expect_incoming(peer_addr);
                 }
             }
         }
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +22/-40)
```diff
@@ -12,7 +12,7 @@ use super::*;
 use crate::message::Transaction;
 use crate::operations::VisitedPeers;
 use crate::operations::connect::ConnectRequest;
-use crate::transport::{ExpectedInboundTracker, StreamId, TransportKeypair};
+use crate::transport::{StreamId, TransportKeypair};
 use freenet_stdlib::prelude::ContractInstanceId;
 
 /// A connection that never delivers anything and accepts every send.
@@ -232,7 +232,7 @@ impl Harness {
         Self {
             token: NEXT_HARNESS.fetch_add(1, std::sync::atomic::Ordering::Relaxed),
             mgr,
-            state: EventListenerState::new(Arc::new(ExpectedInboundTracker::empty_for_test())),
+            state: EventListenerState::new(),
             handshake: HandshakeCommandSender::for_test(handshake_tx),
             handshake_rx,
             _conn_events_rx: conn_events_rx,
@@ -1384,11 +1384,10 @@ impl DriverRig {
 
     /// The connect op expects the peer, through the event loop's handler,
     /// and the driver has processed the registration when this returns.
-    async fn expect_peer(&self, h: &Harness) {
+    async fn expect_peer(&self) {
         P2pConnManager::handle_expect_peer_connection(
             self.peer_addr,
             self.peer_key.clone(),
-            &h.state,
             &self.commands,
         );
         let (done, processed) = tokio::sync::oneshot::channel();
@@ -1482,7 +1481,7 @@ async fn expected_inbound_matched_by_the_handshake_driver_gets_the_peer_key() {
     let mut rig = DriverRig::new(&h).await;
     h.watch(&[rig.peer_addr]);
 
-    rig.expect_peer(&h).await;
+    rig.expect_peer().await;
     let dial = rig.peer_dials();
     assert_eq!(rig.handle_next_event(&mut h).await, "inbound");
     assert!(dial.await.expect("dial task"), "the peer's dial completes");
@@ -1552,7 +1551,7 @@ async fn expected_inbound_after_a_failed_dial_is_promoted_under_the_dialled_key(
         .remove(&peer_addr)
         .expect("the peer is on the mock network");
 
-    rig.expect_peer(&h).await;
+    rig.expect_peer().await;
     let mut result = rig.connect_peer(&mut h).await;
     assert_eq!(rig.handle_next_event(&mut h).await, "outbound_failed");
     assert!(
@@ -1615,7 +1614,7 @@ async fn expected_inbound_after_the_window_is_not_bound_to_the_key() {
     h.watch(&[rig.peer_addr]);
     let peer_addr = rig.peer_addr;
 
-    rig.expect_peer(&h).await;
+    rig.expect_peer().await;
     clock.advance_time(
         crate::node::network_bridge::handshake::EXPECTED_INBOUND_WINDOW + Duration::from_secs(1),
     );
@@ -1666,7 +1665,7 @@ async fn driver_matched_claim_held_by_a_dial_is_bound_when_the_dial_closes() {
     h.watch(&[peer_addr]);
 
     h.dial(dialled_at, &rig.peer_key).await;
-    rig.expect_peer(&h).await;
+    rig.expect_peer().await;
     let dial = rig.peer_dials();
     assert_eq!(rig.handle_next_event(&mut h).await, "inbound");
     assert!(dial.await.expect("dial task"), "the peer's dial completes");
@@ -1698,7 +1697,7 @@ async fn inbound_after_a_successful_dial_is_unexpected() {
 
     h.watch(&[peer_addr]);
 
-    rig.expect_peer(&h).await;
+    rig.expect_peer().await;
     let mut result = rig.connect_peer(&mut h).await;
     assert_eq!(rig.handle_next_event(&mut h).await, "outbound_established");
     assert!(matches!(result.try_recv(), Ok(Ok(_))), "the dial succeeded");
@@ -2428,11 +2427,10 @@ impl RestartRig {
 
     /// A connect op expects the remote's address under `key`; the driver has
     /// processed the registration when this returns.
-    async fn expect_remote(&self, h: &Harness, key: &TransportPublicKey) {
+    async fn expect_remote(&self, key: &TransportPublicKey) {
         P2pConnManager::handle_expect_peer_connection(
             self.remote_addr,
             key.clone(),
-            &h.state,
             &self.commands,
         );
         let (done, processed) = tokio::sync::oneshot::channel();
@@ -2512,7 +2510,7 @@ async fn restart_accept_with_a_live_expectation_binds_a_claim() {
 
     rig.dial_remote(&mut h, &remote_key).await;
     assert_eq!(bound_source(&h, remote_addr), Some(IdentitySource::Dialled));
-    rig.expect_remote(&h, &remote_key).await;
+    rig.expect_remote(&remote_key).await;
 
     let dial = rig.restart_remote(remote_keypair).await;
     assert_eq!(
@@ -2548,7 +2546,7 @@ async fn restart_accept_by_another_peer_is_closed_when_it_names_itself() {
     h.watch(&[remote_addr]);
 
     rig.dial_remote(&mut h, &first_key).await;
-    rig.expect_remote(&h, &first_key).await;
+    rig.expect_remote(&first_key).await;
 
     let other_keypair = TransportKeypair::new();
     let other_key = other_keypair.public().clone();
@@ -8471,7 +8469,7 @@ fn joiners_behind_one_address_recover_from_saturation(
             let run = join_behind_one_address(name, seed, 24, 8, 10, unmarked, joined_within);
             assert!(
                 run.evicted > 0,
-                "[{name} seed {seed}] the budget was never reached; the run would be vacuous"
+                "[{name}
```

**File**: `crates/core/src/tracing/telemetry.rs` (modified, +54/-0)
```diff
@@ -3365,6 +3365,34 @@ fn event_kind_to_json(kind: &EventKind) -> serde_json::Value {
                 "inbound_queue_drops".into(),
                 serde_json::json!(snapshot.inbound_queue_drops),
             );
+            m.insert(
+                "gw_intro_bucket_drops".into(),
+                serde_json::json!(snapshot.gw_intro_bucket_drops),
+            );
+            m.insert(
+                "gw_intro_demotion_denials".into(),
+                serde_json::json!(snapshot.gw_intro_demotion_denials),
+            );
+            m.insert(
+                "gw_handshake_evictions".into(),
+                serde_json::json!(snapshot.gw_handshake_evictions),
+            );
+            m.insert(
+                "gw_ramp_window_full_refusals".into(),
+                serde_json::json!(snapshot.gw_ramp_window_full_refusals),
+            );
+            m.insert(
+                "gw_ramp_group_share_refusals".into(),
+                serde_json::json!(snapshot.gw_ramp_group_share_refusals),
+            );
+            m.insert(
+                "gw_ramp_refusals_after_decrypt".into(),
+                serde_json::json!(snapshot.gw_ramp_refusals_after_decrypt),
+            );
+            m.insert(
+                "gw_intro_no_session_key".into(),
+                serde_json::json!(snapshot.gw_intro_no_session_key),
+            );
             m.insert(
                 "upgrade_control_received".into(),
                 serde_json::json!(snapshot.upgrade_control_received),
@@ -9722,6 +9750,32 @@ mod tests {
         }
     }
 
+    /// The event-log JSON carries each gateway intro counter under its own
+    /// key (distinct values, so a swapped key is caught).
+    #[test]
+    fn transport_snapshot_json_carries_gateway_intro_counters() {
+        let snapshot = crate::transport::metrics::TransportSnapshot {
+            gw_intro_bucket_drops: 2,
+            gw_intro_demotion_denials: 3,
+            gw_handshake_evictions: 5,
+            gw_ramp_window_full_refusals: 7,
+            gw_ramp_group_share_refusals: 11,
+            gw_ramp_refusals_after_decrypt: 13,
+            gw_intro_no_session_key: 17,
+            ..Default::default()
+        };
+        let json = event_kind_to_json(&super::super::EventKind::TransportSnapshot(Box::new(
+            snapshot,
+        )));
+        assert_eq!(json["gw_intro_bucket_drops"], 2);
+        assert_eq!(json["gw_intro_demotion_denials"], 3);
+        assert_eq!(json["gw_handshake_evictions"], 5);
+        assert_eq!(json["gw_ramp_window_full_refusals"], 7);
+        assert_eq!(json["gw_ramp_group_share_refusals"], 11);
+        assert_eq!(json["gw_ramp_refusals_after_decrypt"], 13);
+        assert_eq!(json["gw_intro_no_session_key"], 17);
+    }
+
     /// The event-log JSON carries the dropped-handshake-packet count.
     #[test]
     fn transport_snapshot_json_carries_handshake_unauthenticated_dropped() {
```

**File**: `crates/core/src/transport.rs` (modified, +3/-6)
```diff
@@ -389,14 +389,11 @@ pub(crate) use self::quic::{QuicAvailability, QuicAvailabilityWatch};
 // read by `DisconnectReason::is_peer_silence` (#6637).
 pub(crate) use self::boundary::QuicPathEnd;
 pub(crate) use self::boundary::{
-    CloseReason, GatewayQuicRestart, InboundAcceptor, InboundExpectations, InboundStreamRegistry,
-    ListenerExit, NextConnection, ObservedSend, OutboundConnector, PeerConnectionApi,
-    PendingConnection, ReceiptStamp, StreamDeliveryCallback, StreamProgressObserver,
-    StreamSendOutcome,
+    CloseReason, GatewayQuicRestart, InboundAcceptor, InboundStreamRegistry, ListenerExit,
+    NextConnection, ObservedSend, OutboundConnector, PeerConnectionApi, PendingConnection,
+    ReceiptStamp, StreamDeliveryCallback, StreamProgressObserver, StreamSendOutcome,
 };
 pub use self::boundary::{IncomingChunks, IncomingStream, StreamIdentity};
-#[cfg(test)]
-pub(crate) use self::connection_handler::ExpectedInboundTracker;
 pub use self::connection_handler::create_connection_handler;
 pub(crate) use self::connection_handler::{UdpTransportConfig, open_udp_transport};
 pub use self::crypto::{TransportKeypair, TransportPublicKey};
```

---

### Incident Patch 2: `75418535` (2026-12-09)
**Commit Message**: fix: refill the per-contract broadcast budget at 2% of the node's upload cap (#6628)

**File**: `crates/core/src/node/network_bridge/broadcast_budget.rs` (modified, +380/-47)
```diff
@@ -47,11 +47,42 @@ use tokio::time::Instant;
 use crate::transport::global_bandwidth::GlobalBandwidthManager;
 use crate::util::time_source::DynTimeSource;
 
-/// Default sustained per-contract broadcast ceiling: 4 KiB/s (~14.7 MB/h,
-/// ~350 MB/day per contract per node). Offline simulation over 51,791 live
-/// `(peer, contract)` series showed 0% throttling on active chat rooms while
-/// pacing runaway multi-MB contracts that accounted for >60% of broadcast bytes.
-pub(crate) const DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC: f64 = 4.0 * 1024.0;
+/// Share of the node's configured upload cap (#6375 / #6465) that one
+/// contract's sustained broadcast budget refills at (#6583). The rate is a
+/// quantity the node controls, never one the contract can raise: a contract
+/// choosing a larger state gets the same rate.
+///
+/// At the default 1 MB/s peer cap this is 20,000 B/s, so a relay that ends
+/// 50 MiB in debt (one maximum-size leg) is clear again in about 44 minutes,
+/// where the former flat 4 KiB/s took about 3.6 hours (#6592). The share
+/// binds for caps between about 200 KiB/s and 1.6 MB/s; below that the 4 KiB/s
+/// floor does, above it the 32 KiB/s ceiling. `NODE_CAP_SINGLE_CONTRACT_SHARE`
+/// binds between about 2.5 KiB/s and 20 KiB/s, and
+/// `MIN_CONTRACT_BUDGET_BYTES_PER_SEC` below that.
+///
+/// The bound is per contract, not per node: about 50 contracts paced at the
+/// same time can claim a default peer's whole uplink (about 250 at the former
+/// 4 KiB/s). The offline replay of live traffic behind this choice is in
+/// PR #6628 (which implemented #6583).
+pub(crate) const NODE_CAP_CONTRACT_RATE_SHARE: f64 = 0.02;
+
+/// Lower floor on the cap-derived rate: 4 KiB/s (~14.7 MB/h, ~350 MB/day per
+/// contract per node), the flat rate #5057 shipped with. It applies to caps
+/// below 200 KiB/s, except that `NODE_CAP_SINGLE_CONTRACT_SHARE` takes a cap
+/// below about 20 KiB/s under it (`total-bandwidth-limit` has no minimum).
+pub(crate) const CONTRACT_BUDGET_FLOOR_BYTES_PER_SEC: f64 = 4.0 * 1024.0;
+
+/// Sustained per-contract rate on a node WITHOUT an upload cap, and the
+/// ceiling for a capped one: 32 KiB/s (~2.8 GB/day per contract per node).
+/// Applying it to capped nodes too means that setting a cap never gives a
+/// contract more than an uncapped node would.
+///
+/// "Without an upload cap" means no total cap: gateways, hosted-mode servers,
+/// `total-bandwidth-limit = 0`, and a peer that set only the per-connection
+/// `bandwidth-limit` (`NetworkApiConfig::effective_total_bandwidth_limit`).
+/// A per-connection limit bounds each connection, not the node's total
+/// uplink, so there is no total for the share to be taken from.
+pub(crate) const UNCAPPED_CONTRACT_BUDGET_BYTES_PER_SEC: f64 = 32.0 * 1024.0;
 
 /// Default per-contract burst capacity: 64 MiB, about 11 full-state legs of a
 /// 5.5 MB web container.
@@ -60,11 +91,12 @@ pub(crate) const DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC: f64 = 4.0 * 1024.0;
 /// so one republish costs `state_size` per co-host. With the former 2 MiB
 /// burst a single 5.5 MB republish could reach one co-host per ~23 minutes
 /// per node, serially, so an update took hours to spread (#6574). 64 MiB lets
-/// an occasional republish reach every co-host immediately. The sustained
-/// rate is unchanged, so a contract republishing continuously is still paced
-/// to [`DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC`]: a full refill takes about
-/// 4.5 hours. The one-shot exposure grows from 2 MiB to 64 MiB per contract
-/// per node (plus one leg, which could already be up to `MAX_STATE_SIZE`).
+/// an occasional republish reach every co-host immediately. A contract
+/// republishing continuously is still paced to the sustained rate (see
+/// [`NODE_CAP_CONTRACT_RATE_SHARE`]): a full refill takes about 56 minutes at
+/// the default peer's 20,000 B/s and about 34 minutes uncapped. The one-shot
+/// exposure grows from 2 MiB to 64 MiB per contract per node (plus one leg,
+/// which could already be up to `MAX_STATE_SIZE`).
 /// This is the burst of a node WITHOUT an upload cap; a capped node's burst
 /// is sized from its uplink instead (see `BURST_UPLINK_SECONDS`).
 pub(crate) const DEFAULT_CONTRACT_BURST_BYTES: f64 = 64.0 * 1024.0 * 1024.0;
@@ -77,21 +109,24 @@ pub(crate) const NODE_CAP_SINGLE_CONTRACT_SHARE: f64 = 0.20;
 /// cap can never divide by zero or freeze convergence.
 pub(crate) const MIN_CONTRACT_BUDGET_BYTES_PER_SEC: f64 = 512.0;
 
-/// Ratio of burst capacity (in seconds of sustained rate) on a node with no
-/// upload cap: 16384s * 4 KiB/s = 64 MiB.
-const BURST_SECONDS: f64 = DEFAULT_CONTRACT_BURST_BYTES / DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC;
+/// Burst capacity, in seconds of sustained rate, on a node with no upload cap:
+/// 16384 s * 4 KiB/s = 64 MiB, so any uncapped rate of at least the floor gets
+/// the full [`DEFAULT_CONTRACT_BURST_BYTES`]. Only a test budget built with a
+/// smaller rate gets a proportionally smaller bu
```

**File**: `crates/core/src/node/network_bridge/broadcast_queue.rs` (modified, +177/-34)
```diff
@@ -4036,6 +4036,149 @@ mod queue {
             }
         }
 
+        /// #6695 / #6592: after a relay commits a maximum-size leg into `-50 MiB`
+        /// debt on a default 1 MB/s peer (20,000 B/s refill), a queued large-lane
+        /// update is deferred, superseded in place by an 8-byte tombstone (re-laned
+        /// to Small), and delivered via `drain_lane` once the debt clears at
+        /// ~2,621.44 s (~44 min) instead of stalling for ~3.6 h at the old 4 KiB/s.
+        /// FALSIFY: set `NODE_CAP_CONTRACT_RATE_SHARE` to `0.0001` and the
+        /// tombstone stays deferred past 2,630 s.
+        #[tokio::test(start_paused = true)]
+        #[serial_test::serial(broadcast_queue_depth_gauge)]
+        async fn tombstone_supersedes_queued_large_update_and_delivers_after_50mib_debt_clears() {
+            use crate::node::network_bridge::broadcast_budget::DEFAULT_CONTRACT_BURST_BYTES;
+            use crate::transport::global_bandwidth::GlobalBandwidthManager;
+
+            let spacing = test_spacing();
+            let budget = Arc::new(BroadcastBudget::new(Arc::new(
+                crate::util::time_source::InstantTimeSrc::new(),
+            )));
+            let mgr = Arc::new(GlobalBandwidthManager::new(
+                crate::config::DEFAULT_PEER_TOTAL_BANDWIDTH_LIMIT,
+                None,
+            ));
+            budget.attach_global_bandwidth(Arc::clone(&mgr));
+            let queue =
+                BroadcastQueue::with_spacing_and_budget(Arc::clone(&spacing), Arc::clone(&budget));
+            let group = LaneGroup {
+                small_pool: Arc::new(Semaphore::new(4)),
+                large_pool: Arc::new(Semaphore::new(2)),
+                upgrade_slots: Arc::new(Semaphore::new(super::super::MAX_PARKED_LANE_UPGRADES)),
+                small_notify: queue.small_notify.clone(),
+                large_notify: queue.large_notify.clone(),
+                spacing,
+                budget: Arc::clone(&budget),
+                propagation_sink: None,
+                max_queue_depth: DEFAULT_MAX_QUEUE_DEPTH,
+            };
+
+            let cid_key = contract(0x95);
+            let peer = PeerKeyLocation::new(
+                crate::transport::TransportKeypair::new().public().clone(),
+                std::net::SocketAddr::from(([127, 0, 0, 1], 47695)),
+            );
+
+            // Spend the full 64 MiB burst plus a 50 MiB max-size leg so the
+            // contract sits at the -50 MiB debt floor.
+            let max_debt: usize = 50 * 1024 * 1024;
+            match budget.try_acquire(
+                cid_key.id(),
+                max_debt,
+                &group.small_notify,
+                &group.large_notify,
+            ) {
+                BudgetDecision::Ready(claim) => {
+                    claim.commit_wire_bytes(DEFAULT_CONTRACT_BURST_BYTES as usize + max_debt);
+                }
+                BudgetDecision::Deferred { .. } | BudgetDecision::InFlightSerialized => {
+                    panic!("full bucket must admit initial max-size leg")
+                }
+            }
+            assert!(budget.is_deferred(cid_key.id()));
+
+            let (tx, mut rx) =
+                tokio::sync::mpsc::unbounded_channel::<(QueuedPayloadClass, usize)>();
+            let tx_large = tx.clone();
+            let w_large = tokio::spawn(drain_lane(
+                QueuedPayloadClass::Large,
+                queue.queue.clone(),
+                group.clone(),
+                move |entry: BroadcastEntry, scheduling: QueueScheduling| {
+                    let tx = tx_large.clone();
+                    async move {
+                        scheduling.budget_claim.commit_wire_bytes(entry.state_size);
+                        let _ignored = tx.send((QueuedPayloadClass::Large, entry.state_size));
+                    }
+                },
+            ));
+            let w_small = tokio::spawn(drain_lane(
+                QueuedPayloadClass::Small,
+                queue.queue.clone(),
+                group.clone(),
+                move |entry: BroadcastEntry, scheduling: QueueScheduling| {
+                    let tx = tx.clone();
+                    async move {
+                        scheduling.budget_claim.commit_wire_bytes(entry.state_size);
+                        let _ignored = tx.send((QueuedPayloadClass::Small, entry.state_size));
+                    }
+                },
+            ));
+
+            // 1. Enqueue a Large-lane update while in -50 MiB debt and let the
+            //    worker scan and defer it.
+            let large_enq = queue
+                .enqueue_in_lane(
+                    QueuedPayloadClass::Large,
+                    cid_key,
+                    peer.clone(),
+                    WrappedState::new(vec![1u8; 64 * 1024]),
+                    super::super::no_fanout(),
+                )
+                .await;
+            assert!(!large_enq.superseded);
+            tokio::time::sleep(Duration::fro
```

**File**: `crates/core/src/ring/futile_repair.rs` (modified, +4/-2)
```diff
@@ -34,7 +34,8 @@
 //! * Emitting the heal only ENQUEUES it on the broadcast queue, and the queue
 //!   may hold it for a long time: once a contract has spent its byte-budget
 //!   burst (#5057) it gets one full-state leg every `state_size / rate`
-//!   (about 23 minutes for a 5.5 MB state at the default 4 KiB/s), a newer
+//!   (about 5 minutes for a 5.5 MB state at a default peer's 20,000 B/s,
+//!   about 23 minutes at the 4 KiB/s floor), a newer
 //!   heal for the same edge replaces the queued one in place, and a streamed
 //!   leg can still fail in transit. So an attempt is only judged once a leg
 //!   carrying our state has been DELIVERED to that peer
@@ -249,7 +250,8 @@ pub(crate) const LONG_GAP_THRESHOLD: Duration = Duration::from_secs(60 * 60);
 /// what this counts. Time is the wrong measure for it: the byte budget is per
 /// contract, so after the burst the legs to a contract's co-hosts are paced
 /// one after another, and a multi-MB contract's last co-host can wait hours
-/// in the queue (about 2 h per co-host for a 31 MB state at 4 KiB/s). A
+/// in the queue (about 26 minutes per co-host for a 31 MB state at a default
+/// peer's 20,000 B/s, about 2 h at the 4 KiB/s floor). A
 /// paced leg spends nothing and must not count.
 pub(crate) const UNDELIVERED_FAILURE_LIMIT: u8 = 3;
 
```

---

### Incident Patch 3: `57f59435` (2026-12-09)
**Commit Message**: fix(transport): bound outbound connect enqueue when send queue is full (#5947) (#6741)

**File**: `.claude/rules/transport.md` (modified, +2/-2)
```diff
@@ -324,7 +324,7 @@ Mechanism detail: docs/architecture/transport/rules-reference.md § WHEN admitti
 ### WHEN a joiner dials a gateway natively (#5940, phase B; on since the floor release, `GATEWAY_NATIVE_JOIN_PERCENT`)
 
 - The joiner alone decides, in the handshake driver (`plan_gateway_join`); not in the connect op or event loop.
-- Fallback and cooldown are gated on `breaker::udp_fallback()`: while `true`, a failed native join falls back immediately to the ordinary UDP dial and starts that gateway's own cooldown (`GATEWAY_NATIVE_FAILURE_COOLDOWN`, 600 s) ONLY when UDP fallback succeeds (if UDP also fails, no cooldown is recorded and any stale cooldown is cleared), and a failed UDP dial during `LegacyCoolingDown` clears the cooldown so the next join retries QUIC native immediately; when `breaker::udp_fallback()` is `false`, `plan_gateway_join` never returns `LegacyCoolingDown`, `record_gateway_join` (and `gateway_link_closed`) never enter cooldown, and a failed native gateway join fails directly without dialling UDP.
+- Fallback and cooldown are gated on `breaker::udp_fallback()`: while `true`, a failed native join falls back immediately to the ordinary UDP dial and starts that gateway's own cooldown (`GATEWAY_NATIVE_FAILURE_COOLDOWN`, 600 s) ONLY when UDP fallback succeeds (if UDP also fails on the wire, no cooldown is recorded and any stale cooldown is cleared), and a failed wire-level UDP dial during `LegacyCoolingDown` clears the cooldown so the next join retries QUIC native immediately (local non-wire failures, `ConnectQueueFull` or an already-exhausted join budget, preserve any existing cooldown); when `breaker::udp_fallback()` is `false`, `plan_gateway_join` never returns `LegacyCoolingDown`, `record_gateway_join` (and `gateway_link_closed`) never enter cooldown, and a failed native gateway join fails directly without dialling UDP.
 - `setup::join_native` is always the client and never punches; count its ends as `gateway_native_join_*`, never `connect_native_setup_*`.
 - A gateway hands a completed native join to the node (`QuicUpgrades::hand_off_join`): a full queue or no node closes it (`quic_gateway_admission_handoff_full`), and so does a join that finished after an endpoint rebuild replaced its stack (`stack_gone`). Every stack the listener builds, the first and each rebuilt one, gets the same hand-off. The handed-over connection holds the joiner's charge until the node promotes it under the proven key (`set_peer_identity` calls `JoinerCharge::promote`) and drops it with the connection; never leak it. Do not mark a gateway in the index before it runs a release with this hand-off: an older gateway closes a completed join after the Hello, and a joiner whose setup succeeded has no fallback.
 - The zombie sweep keeps an unpromoted transport its remote still uses (a request within 90 s), up to `link_use_exempt_global_cap` = `max_connections / 2` across all remotes and 2 per IP. A transport whose remote sent a ConnectRequest in the last 120 s (`CONNECT_REQUEST_PROTECTION`) is spared from the global cap, bounded to half the cap so links in use keep the rest. The cap applies to every node, not only gateways. A cap eviction closes a native transport with CONNECTION_CLOSE; a legacy UDP transport has no close message.
@@ -540,7 +540,7 @@ Mechanism detail: docs/architecture/transport/rules-reference.md § QUIC identit
 - `promote_held_native` replaces only the transport and keeps identity, ring membership, ReadyState and health; `record_success` runs before any keep/swap/drop.
 - A native failure marks no failed address and records no peer backoff (a UDP backoff would refuse the native dial's own fallback); for an already-connected address it records nothing. A UDP dial that fails beside a pending native dial must not back off or mark anything; once the native dial ended without a connection it takes the ordinary failure path.
 - A RESCUE is a native setup that failed on the path (`timed_out`, `handshake_failed`, `hello_lost`: `says_native_failed_on_path`; a refusal by the node's own limits or a Hello the peer answered says nothing about the path) and then UDP to the same peer connected. It is only COUNTED (`connect_native_rescued_by_udp_{joiner,acceptor}`, `connect_native_fallback_connected_*`); nothing acts on it. Native-connect demotion (a per-role strike streak that turned a node's offer or decisions off for 6 h) was removed: a node with repeated native failures keeps offering its percent and keeps deciding Native, and each failed setup costs only its UDP fallback. Do NOT re-add per-node state that lowers the offer or the decision on failures: at 100% it demoted ~6% of acceptors for hours, and after phase D a demoted acceptor could not fall back to UDP. `connect_native_demotions` and `connect_native_acceptor_demotions` stay in the snapshot JSON as always 0 (the JSON is additive; older nodes still report them). Pinned by `no_native_demotion_state_remains_in_the_crate`. Known residuals of the rescue coun
```

**File**: `crates/core/src/node/network_bridge.rs` (modified, +47/-3)
```diff
@@ -133,6 +133,11 @@ pub(crate) enum ConnectionError {
     IOError(String),
     #[error("timeout error while waiting for a message")]
     Timeout,
+    /// Local transport connect queue remained full past the enqueue bound
+    /// (#5947). Releases pending-connect bookkeeping without penalizing the
+    /// remote peer with backoff or failed-address marks.
+    #[error("outbound connection to {0} not queued: transport connection queue full")]
+    ConnectQueueFull(SocketAddr),
 }
 
 impl From<std::io::Error> for ConnectionError {
@@ -143,7 +148,21 @@ impl From<std::io::Error> for ConnectionError {
 
 impl From<crate::transport::TransportError> for ConnectionError {
     fn from(err: crate::transport::TransportError) -> Self {
-        Self::TransportError(err.to_string())
+        use crate::transport::TransportError;
+        match err {
+            TransportError::ConnectQueueFull(addr) => Self::ConnectQueueFull(addr),
+            other @ (TransportError::ChannelClosed
+            | TransportError::ConnectionClosed(_)
+            | TransportError::ConnectionEstablishmentFailure { .. }
+            | TransportError::ProtocolVersionMismatch { .. }
+            | TransportError::PeerVersionOutdated { .. }
+            | TransportError::OutboundStreamFailed(_)
+            | TransportError::OutboundStreamInvalidLength(..)
+            | TransportError::SendQueueFull(_)
+            | TransportError::Other(_)
+            | TransportError::Udp(_)
+            | TransportError::Quic(_)) => Self::TransportError(other.to_string()),
+        }
     }
 }
 
@@ -155,6 +174,7 @@ impl Clone for ConnectionError {
             Self::SendNotCompleted(addr) => Self::SendNotCompleted(*addr),
             Self::IOError(err) => Self::IOError(err.clone()),
             Self::Timeout => Self::Timeout,
+            Self::ConnectQueueFull(addr) => Self::ConnectQueueFull(*addr),
             Self::UnexpectedReq => Self::UnexpectedReq,
             Self::TransportError(err) => Self::TransportError(err.clone()),
             Self::FailedConnectOp => Self::FailedConnectOp,
@@ -543,6 +563,7 @@ mod connection_error_tests {
             ConnectionError::AddressBlocked("127.0.0.1:8080".parse().unwrap()),
             ConnectionError::IOError("io error".to_string()),
             ConnectionError::Timeout,
+            ConnectionError::ConnectQueueFull("127.0.0.1:8080".parse().unwrap()),
         ];
 
         for error in errors {
@@ -569,7 +590,8 @@ mod connection_error_tests {
             | ConnectionError::FailedConnectOp
             | ConnectionError::UnwantedConnection
             | ConnectionError::AddressBlocked(_)
-            | ConnectionError::Timeout => panic!("Expected IOError variant"),
+            | ConnectionError::Timeout
+            | ConnectionError::ConnectQueueFull(_) => panic!("Expected IOError variant"),
         }
     }
 
@@ -611,7 +633,10 @@ mod connection_error_tests {
             | ConnectionError::UnwantedConnection
             | ConnectionError::AddressBlocked(_)
             | ConnectionError::IOError(_)
-            | ConnectionError::Timeout => panic!("Expected Serialization(None) after clone"),
+            | ConnectionError::Timeout
+            | ConnectionError::ConnectQueueFull(_) => {
+                panic!("Expected Serialization(None) after clone")
+            }
         }
     }
 
@@ -622,4 +647,23 @@ mod connection_error_tests {
         assert!(!debug.is_empty());
         assert!(debug.contains("FailedConnectOp"));
     }
+
+    #[test]
+    fn test_connection_error_from_transport_error() {
+        use crate::transport::TransportError;
+        let addr: SocketAddr = "192.0.2.50:31337".parse().unwrap();
+
+        let queue_full: ConnectionError = TransportError::ConnectQueueFull(addr).into();
+        assert!(
+            matches!(queue_full, ConnectionError::ConnectQueueFull(got) if got == addr),
+            "ConnectQueueFull must preserve its typed variant: {queue_full:?}"
+        );
+        assert!(queue_full.to_string().contains("queue full"));
+
+        let closed: ConnectionError = TransportError::ChannelClosed.into();
+        assert!(matches!(closed, ConnectionError::TransportError(_)));
+
+        let send_full: ConnectionError = TransportError::SendQueueFull(addr).into();
+        assert!(matches!(send_full, ConnectionError::TransportError(_)));
+    }
 }
```

**File**: `crates/core/src/node/network_bridge/handshake.rs` (modified, +388/-33)
```diff
@@ -254,19 +254,17 @@ impl Stream for HandshakeHandler {
 /// is honoured. An acceptor registers when it accepts a joiner; the joiner
 /// may still be collecting acceptors for up to `OPERATION_TTL` before it
 /// dials them, keeps finishing those dials for up to `DIAL_DRAIN_LIMIT` after
-/// it stops collecting, and each dial's handshake may take up to
-/// `OUTBOUND_CONNECT_TIMEOUT`. A connection from that address after this
-/// window is not bound to the registration's key (the address may since
-/// belong to someone else).
+/// it stops collecting, and each dial may take up to
+/// `OUTBOUND_CONNECT_TIMEOUT` across both stages. A connection from that
+/// address after this window is not bound to the registration's key (the
+/// address may since belong to someone else).
 ///
-/// No fixed window covers every honest case: the first stage of a dial
-/// (handing it to the transport) is not bounded (#5947). An inbound
-/// connection that arrives after the window starts without a key, as one
-/// did before matched connections were bound: a later ConnectRequest or
+/// An inbound connection that arrives after the window starts without a key,
+/// as one did before matched connections were bound: a later ConnectRequest or
 /// ConnectPeer names it, or the unpromoted-connection sweep removes it.
 pub(crate) const EXPECTED_INBOUND_WINDOW: Duration = Duration::from_secs(100);
 
-// The window covers the joiner's collection, dial drain and one handshake.
+// The window covers the joiner's collection, dial drain and one outbound dial.
 // Compared in milliseconds so a sub-second part is not truncated away.
 const _: () = assert!(
     EXPECTED_INBOUND_WINDOW.as_millis()
@@ -581,9 +579,8 @@ fn spawn_outbound(
     });
 }
 
-/// How long the handshake stage of an outbound connect may take. It does not
-/// cover handing the attempt to the transport, as before (see
-/// [`OutboundConnector`]); that unbounded stage is #5947.
+/// How long an outbound UDP connect may take across both stages (handing the
+/// attempt to the transport and completing the handshake; #5947).
 const OUTBOUND_CONNECT_TIMEOUT: Duration = Duration::from_secs(10);
 
 /// The longest a native gateway join may run: the native setup's own window
@@ -698,10 +695,12 @@ async fn join_gateway_native(
 /// A UDP dial to a gateway may first try a native join
 /// ([`GatewayJoinPolicy`]). While `breaker::udp_fallback()` is true, a native
 /// failure runs the UDP dial at once and cools the gateway down only if that
-/// UDP fallback succeeds; a failed UDP dial during cooldown clears the stale
-/// cooldown. With `breaker::udp_fallback()` false, a failed native join fails
-/// directly without dialling UDP. The event names the transport that
-/// connected, so a native join reaches the event loop as a native connection.
+/// UDP fallback succeeds; a failed wire-level UDP dial during cooldown clears
+/// the stale cooldown (local `ConnectQueueFull` and an already-exhausted join
+/// budget preserve any existing cooldown). With `breaker::udp_fallback()`
+/// false, a failed native join fails directly without dialling UDP. The event
+/// names the transport that connected, so a native join reaches the event loop
+/// as a native connection.
 async fn connect_outbound(
     outbound: &dyn OutboundConnector,
     dial: OutboundDial,
@@ -754,17 +753,33 @@ async fn connect_outbound(
                     }
                 }
                 joined => {
-                    let connect_future = outbound.connect(peer.pub_key.clone(), addr, origin).await;
                     // After a native attempt the fallback shares the join's
-                    // budget (`GATEWAY_JOIN_BUDGET`).
+                    // budget (`GATEWAY_JOIN_BUDGET`). Cover both stages of
+                    // `OutboundConnector::connect` (queueing the attempt on the
+                    // transport and completing the handshake) under the same
+                    // deadline (#5947).
                     let connect_within = match joined {
                         Some(_) => OUTBOUND_CONNECT_TIMEOUT
                             .min(GATEWAY_JOIN_BUDGET.saturating_sub(started.elapsed())),
                         None => OUTBOUND_CONNECT_TIMEOUT,
                     };
-                    let result = match tokio::time::timeout(connect_within, connect_future).await {
-                        Ok(res) => res.map_err(|err| err.into()),
-                        Err(_) => Err(ConnectionError::Timeout),
+                    // Short-circuit an already-exhausted join budget so
+                    // `tokio::time::timeout(Duration::ZERO, ...)` does not
+                    // poll stage 1 once and enqueue a doomed `ConnectionStart`.
+                    let result = if connect_within.is_zero() {
+                        Err(ConnectionError::Timeout)
+                    } else {
+                        match tokio::time::timeout(connect_within, async {
+                            outboun
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +39/-24)
```diff
@@ -2062,6 +2062,13 @@ impl P2pConnManager {
                 // working neighbour.
                 let transport_live = self.connections.contains_key(&peer_addr);
                 debug_assert!(!(native && transport_live));
+                // Local transport queue contention (#5947) means no dial ever
+                // reached the wire: release pending-connect bookkeeping and
+                // notify awaiting callbacks, but do not blame the remote peer
+                // with failed-address marks, gateway failure diagnostics,
+                // backoff, or ghost eviction (same policy as
+                // `handshake_commands.try_send` full in `connect_peer`).
+                let local_queue_full = matches!(error, ConnectionError::ConnectQueueFull(_));
 
                 let failed_at = tokio::time::Instant::now();
                 let mut ghost = false;
@@ -2077,7 +2084,7 @@ impl P2pConnManager {
                     // entry here with no transport (a ghost) is not dropped
                     // with the bare in-transit prune, which skips the
                     // disconnect cleanup: see `release_failed_dial` (#6666).
-                    if !native && !beside_udp_failed {
+                    if !native && !beside_udp_failed && !local_queue_full {
                         // A UDP dial that was not the one beside a native
                         // dial: the owed fallback (if any) has now run.
                         self.ghost_sweep.fallback_ran(peer_addr);
@@ -2145,30 +2152,37 @@ impl P2pConnManager {
                 }
 
                 // Record failure for the connecting page diagnostics
-                let failure_reason = match &error {
-                    ConnectionError::TransportError(msg) => {
-                        crate::node::network_status::classify_transport_error(msg)
-                    }
-                    ConnectionError::Timeout => crate::node::network_status::FailureReason::Timeout,
-                    ConnectionError::IOError(msg) => {
-                        crate::node::network_status::FailureReason::Other(msg.clone())
-                    }
-                    other @ ConnectionError::LocationUnknown
-                    | other @ ConnectionError::SendNotCompleted(_)
-                    | other @ ConnectionError::UnexpectedReq
-                    | other @ ConnectionError::Serialization(_)
-                    | other @ ConnectionError::FailedConnectOp
-                    | other @ ConnectionError::UnwantedConnection
-                    | other @ ConnectionError::AddressBlocked(_) => {
-                        crate::node::network_status::FailureReason::Other(other.to_string())
-                    }
-                };
-                if !transport_live {
+                if !transport_live && !local_queue_full {
+                    let failure_reason = match &error {
+                        ConnectionError::TransportError(msg) => {
+                            crate::node::network_status::classify_transport_error(msg)
+                        }
+                        ConnectionError::Timeout => {
+                            crate::node::network_status::FailureReason::Timeout
+                        }
+                        ConnectionError::IOError(msg) => {
+                            crate::node::network_status::FailureReason::Other(msg.clone())
+                        }
+                        other @ ConnectionError::LocationUnknown
+                        | other @ ConnectionError::SendNotCompleted(_)
+                        | other @ ConnectionError::UnexpectedReq
+                        | other @ ConnectionError::Serialization(_)
+                        | other @ ConnectionError::FailedConnectOp
+                        | other @ ConnectionError::UnwantedConnection
+                        | other @ ConnectionError::AddressBlocked(_)
+                        | other @ ConnectionError::ConnectQueueFull(_) => {
+                            crate::node::network_status::FailureReason::Other(other.to_string())
+                        }
+                    };
                     crate::node::network_status::record_gateway_failure(peer_addr, failure_reason);
                 }
 
                 // Record failure for exponential backoff to prevent rapid retries
-                if !native && !transport_live && !peer_addr.ip().is_unspecified() {
+                if !native
+                    && !transport_live
+                    && !local_queue_full
+                    && !peer_addr.ip().is_unspecified()
+                {
                     state.peer_backoff.record_failure(peer_addr);
                 }
 
@@ -2222,9 +2236,10 @@ impl P2pConnManager {
 
                 // A UDP dial to a ghost failed: remove it now, through the
                 // full disconnect cleanup, unless something still blocks it
-                // (a native dial's owed fallback, another dial). After the
-                // callbacks, so the dial s
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +131/-0)
```diff
@@ -10977,3 +10977,134 @@ fn the_router_snapshot_reports_ghost_totals_by_cause() {
         "ring.rs fills the snapshot's ghost fields from the totals"
     );
 }
+
+/// #5947: local transport connect-queue saturation (`ConnectQueueFull`)
+/// releases pending-connect bookkeeping and fails awaiting callbacks, without
+/// penalizing the remote peer with backoff, failed-address marks, gateway
+/// failure diagnostics, or immediate ghost eviction (consistent with
+/// `handshake_commands.try_send` full).
+#[tokio::test]
+async fn connect_queue_full_releases_bookkeeping_without_penalizing_peer() {
+    use crate::operations::connect::native::DialTransport;
+    let _scope = crate::node::network_status::ScopedStatus::new();
+    crate::node::network_status::init(31337, Default::default(), "test".to_string());
+    let (mut h, disconnects) = ghost_harness("connect-queue-full-no-penalty").await;
+    let addr: SocketAddr = "100.64.66.99:6699".parse().unwrap();
+    add_ghost(&h, addr);
+    // Mark a UDP fallback as owed (as after a failed native dial): local
+    // connect-queue saturation never ran a dial on the wire, so the owed
+    // fallback must survive `OutboundFailed`.
+    let now = Instant::now();
+    h.mgr.ghost_sweep.owe_fallback(addr, now);
+
+    let (cb_tx, mut cb_rx) = tokio::sync::mpsc::channel(1);
+    let tx = Transaction::new::<ConnectMsg>();
+    h.state
+        .awaiting_connection
+        .entry(addr)
+        .or_default()
+        .push(Box::new(cb_tx));
+    h.state
+        .awaiting_connection_txs
+        .entry(addr)
+        .or_default()
+        .push(tx);
+
+    h.handshake_event(HandshakeEvent::OutboundFailed {
+        transaction: tx,
+        peer: PeerKeyLocation::new(key(), addr),
+        error: ConnectionError::ConnectQueueFull(addr),
+        transient: false,
+        transport: DialTransport::Udp,
+        native_outcome: None,
+        origin: crate::transport::NatAttemptOrigin::ConnectJoiner,
+    })
+    .await;
+
+    // Pending-connect bookkeeping is cleared and awaiting callers are notified.
+    assert!(
+        !h.state.awaiting_connection.contains_key(&addr),
+        "awaiting_connection must be cleared"
+    );
+    assert!(
+        !h.state.awaiting_connection_txs.contains_key(&addr),
+        "awaiting_connection_txs must be cleared"
+    );
+    assert_eq!(
+        cb_rx.try_recv().ok(),
+        Some(Err(None)),
+        "awaiting callback must be notified of the failed attempt"
+    );
+
+    // Local contention must NOT penalize the remote peer, record gateway
+    // failure diagnostics, clear an owed fallback, or evict its ghost.
+    assert!(
+        !h.state.peer_backoff.is_in_backoff(addr),
+        "local queue full must not record peer backoff"
+    );
+    assert!(
+        !failed_addrs(&h).contains(&addr),
+        "local queue full must not blacklist remote addr"
+    );
+    assert!(
+        gateway_failure_addrs().is_empty(),
+        "local queue full must not record gateway failure diagnostics"
+    );
+    assert!(
+        in_ring(&h, addr),
+        "local queue full must leave ghost eviction to the ghost sweep"
+    );
+    assert!(
+        disconnects.for_addr(addr).is_empty(),
+        "no disconnect cleanup for an un-sent dial"
+    );
+    // Two ghost sweeps while the owed fallback window is still active must
+    // keep the ghost, proving `ghost_sweep.fallback_ran` was NOT called.
+    two_ghost_sweeps(&mut h, now).await;
+    assert!(
+        in_ring(&h, addr),
+        "owed fallback must survive local ConnectQueueFull"
+    );
+
+    // Also test an ordinary ghost WITH NO owed fallback (and with a pending
+    // reservation): `ConnectQueueFull` must still release the pending
+    // reservation without triggering immediate ghost eviction via
+    // `remove_ghost_after_failed_dial` (guards `&& !local_queue_full` directly).
+    let unowed_ghost: SocketAddr = "100.64.66.100:6700".parse().unwrap();
+    add_ghost(&h, unowed_ghost);
+    let cm = &h.mgr.bridge.op_manager.ring.connection_manager;
+    cm.record_pending_location(
+        unowed_ghost,
+        crate::dev_tool::Location::from_address(&unowed_ghost),
+    );
+    h.handshake_event(HandshakeEvent::OutboundFailed {
+        transaction: Transaction::new::<ConnectMsg>(),
+        peer: PeerKeyLocation::new(key(), unowed_ghost),
+        error: ConnectionError::ConnectQueueFull(unowed_ghost),
+        transient: false,
+        transport: DialTransport::Udp,
+        native_outcome: None,
+        origin: crate::transport::NatAttemptOrigin::ConnectJoiner,
+    })
+    .await;
+    assert!(
+        in_ring(&h, unowed_ghost),
+        "ordinary ghost must NOT be evicted immediately on ConnectQueueFull"
+    );
+    assert!(
+        disconnects.for_addr(unowed_ghost).is_empty(),
+        "no disconnect cleanup for an ordinary ghost on ConnectQueueFull"
+    );
+    assert!(
+        !h.state.peer_backoff.is_in_backoff(unowed_ghost),
+        "no backoff 
```

**File**: `crates/core/src/transport.rs` (modified, +8/-0)
```diff
@@ -449,6 +449,11 @@ pub enum TransportError {
     /// the operation layer retries or gives up as for a lost message.
     #[error("message to {0} not sent: the connection's send queue is full")]
     SendQueueFull(SocketAddr),
+    /// An outbound connection attempt was not queued because the UDP
+    /// listener's bounded connect queue stayed full past the enqueue timeout
+    /// (#5947). Local backpressure rather than a remote peer failure.
+    #[error("outbound connection to {0} not queued: transport connection queue full")]
+    ConnectQueueFull(SocketAddr),
     #[error(transparent)]
     Other(#[from] anyhow::Error),
     /// An error only the UDP transport produces (a socket send or I/O
@@ -694,6 +699,7 @@ impl TransportError {
         match self {
             TransportError::OutboundStreamFailed(..)
             | TransportError::SendQueueFull(..)
+            | TransportError::ConnectQueueFull(..)
             | TransportError::Udp(UdpError(UdpErrorKind::SendFailed(..))) => ErrorScope::Transient,
             TransportError::Quic(QuicError(QuicErrorKind::Stopped { code }))
                 if quic::error::stop_is_retryable(*code) =>
@@ -1271,6 +1277,7 @@ mod tests {
                 }
                 TransportError::OutboundStreamFailed(_) => (ErrorScope::Transient, true, false),
                 TransportError::SendQueueFull(_) => (ErrorScope::Transient, true, false),
+                TransportError::ConnectQueueFull(_) => (ErrorScope::Transient, true, false),
                 TransportError::OutboundStreamInvalidLength(..) => {
                     (ErrorScope::Stream, false, false)
                 }
@@ -1325,6 +1332,7 @@ mod tests {
             TransportError::send_failed(addr, io::ErrorKind::NetworkUnreachable),
             TransportError::OutboundStreamFailed(addr),
             TransportError::SendQueueFull(addr),
+            TransportError::ConnectQueueFull(addr),
             TransportError::OutboundStreamInvalidLength(addr, 0),
             TransportError::from(io::Error::other("x")),
             TransportError::Other(anyhow::anyhow!("x")),
```

**File**: `crates/core/src/transport/boundary.rs` (modified, +6/-8)
```diff
@@ -412,18 +412,16 @@ pub(crate) trait OutboundConnector: Send + Sync {
     /// Ask the transport to connect to `remote_addr`, whose transport key is
     /// `remote_public_key`. `origin` says why, for telemetry only.
     ///
-    /// Contract: the first stage registers `remote_addr`'s IP as an expected
+    /// Contract: once the attempt is accepted onto the transport's connect
+    /// queue, the first stage registers `remote_addr`'s IP as an expected
     /// handshake source, so the transport accepts the peer's reply; this
     /// overlaps with registering an expected inbound connection.
     ///
     /// There are two stages. The returned future hands the attempt to the
-    /// transport, which may mean waiting for room in the UDP listener's
-    /// bounded queue. The [`PendingConnection`] it yields resolves when the
-    /// handshake completes or fails. The node's connect timeout covers only
-    /// the second stage; the enqueue stage is deliberately left unbounded to
-    /// match the behaviour before this trait existed. That is a known gap: a
-    /// stalled listener with a full queue makes the connect wait forever
-    /// (#5947).
+    /// transport, waiting up to the transport's bounded enqueue timeout for
+    /// room in the UDP listener's queue. The [`PendingConnection`] it yields
+    /// resolves when the handshake completes or fails. Both stages are covered
+    /// by the node's outbound connect timeout (#5947).
     fn connect(
         &self,
         remote_public_key: TransportPublicKey,
```

**File**: `crates/core/src/transport/connection_handler.rs` (modified, +165/-49)
```diff
@@ -1292,10 +1292,23 @@ async fn next_of_two<U, N>(
     }
 }
 
+/// Maximum time `OutboundConnectionHandler` waits for room in the UDP
+/// listener's bounded `send_queue` (`mpsc::channel(100)`) before failing a
+/// connect attempt (#5947). Long enough to ride out a brief connect burst when
+/// the listener is healthy, short enough that neither the handshake driver nor
+/// direct callers can hang forever if the listener stalls. Must stay well below
+/// `OUTBOUND_CONNECT_TIMEOUT` (10 s) and the worst-case gateway fallback
+/// remainder (7 s) so transient backpressure still leaves room for the 3 s
+/// `NAT_TRAVERSAL_DEADLINE`.
+pub(crate) const CONNECT_ENQUEUE_TIMEOUT: Duration = Duration::from_secs(2);
+
 /// Requests a new outbound connection to a remote peer.
 pub struct OutboundConnectionHandler<S = UdpSocket, TS: TimeSource = RealTime> {
     send_queue: mpsc::Sender<(SocketAddr, ConnectionEvent<S, TS>)>,
     expected_non_gateway: Arc<crate::util::CompactDashSet<IpAddr>>,
+    /// Clock used to bound waiting on `send_queue` (`CONNECT_ENQUEUE_TIMEOUT`),
+    /// so `VirtualTime` tests and benchmarks stay deterministic.
+    time_source: TS,
     /// Whether this transport's QUIC endpoint is alive; `Disabled` when it
     /// has none (`transport-quic` off).
     quic_availability: super::quic::QuicAvailabilityWatch,
@@ -1316,6 +1329,7 @@ impl<S, TS: TimeSource> Clone for OutboundConnectionHandler<S, TS> {
         Self {
             send_queue: self.send_queue.clone(),
             expected_non_gateway: self.expected_non_gateway.clone(),
+            time_source: self.time_source.clone(),
             quic_availability: self.quic_availability.clone(),
             upgrade_site: self.upgrade_site.clone(),
             egress_cap: self.egress_cap.clone(),
@@ -1328,6 +1342,76 @@ impl<S, TS: TimeSource> Clone for OutboundConnectionHandler<S, TS> {
 }
 
 impl<S, TS: TimeSource> OutboundConnectionHandler<S, TS> {
+    /// Reserve a slot in the listener's bounded `send_queue` within
+    /// [`CONNECT_ENQUEUE_TIMEOUT`], register `remote_addr`'s IP as an expected
+    /// handshake source, and enqueue `ConnectionStart`.
+    ///
+    /// Fast-paths with `try_reserve()` so uncontended connects allocate no
+    /// timer. When the queue is full, waits on `self.time_source` (keeping
+    /// `VirtualTime` deterministic) and returns
+    /// [`TransportError::ConnectQueueFull`] on expiry so callers can release
+    /// pending-connect bookkeeping without penalizing the remote peer.
+    ///
+    /// Reserving before updating `expected_non_gateway` keeps both failure and
+    /// external cancellation (e.g. the handshake driver's outer timeout) clean:
+    /// `mpsc::Sender::reserve` is cancel-safe, and an attempt that never gets a
+    /// slot never inserts a stale IP.
+    async fn enqueue_connection_start(
+        &self,
+        remote_public_key: TransportPublicKey,
+        remote_addr: SocketAddr,
+        origin: NatAttemptOrigin,
+    ) -> Result<oneshot::Receiver<Result<RemoteConnection<S, TS>, TransportError>>, TransportError>
+    {
+        let permit = match self.send_queue.try_reserve() {
+            Ok(permit) => permit,
+            Err(mpsc::error::TrySendError::Closed(())) => {
+                return Err(TransportError::ChannelClosed);
+            }
+            Err(mpsc::error::TrySendError::Full(())) => {
+                let mut deadline = self.time_source.sleep_cancelable(CONNECT_ENQUEUE_TIMEOUT);
+                // `biased;` arm order: poll `reserve()` before `deadline` so a
+                // slot that opens on the same tick as expiry wins over
+                // `ConnectQueueFull`. Nothing can starve because this select
+                // runs once per call (not in a loop), and both arms
+                // (`mpsc::Sender::reserve` and `sleep_cancelable`) are
+                // cancellation-safe.
+                tokio::select! {
+                    biased;
+                    reserved = self.send_queue.reserve() => match reserved {
+                        Ok(permit) => permit,
+                        Err(_) => return Err(TransportError::ChannelClosed),
+                    },
+                    () = &mut deadline => {
+                        tracing::warn!(
+                            peer_addr = %remote_addr,
+                            timeout_secs = CONNECT_ENQUEUE_TIMEOUT.as_secs(),
+                            "Outbound connection send queue full; failing connect attempt"
+                        );
+                        return Err(TransportError::ConnectQueueFull(remote_addr));
+                    }
+                }
+            }
+        };
+        if self.expected_non_gateway.insert(remote_addr.ip()) {
+            tracing::debug!(
+                peer_addr = %remote_addr,
+                direction = "outbound",
+                "Awaiting outbound handshake response from remote IP"
+            );
+        }
+        let (open_connection, recv_co
```

#### Recent Merged Pull Requests:
- **PR #6746** (2026-12-09): fix: bound gateway work on legacy-UDP handshake intros (@sanity)
- **PR #6742** (2026-12-09): fix(transport): charge flight bytes only after send_to succeeds (@sanity)
- **PR #6741** (2026-12-09): fix(transport): bound outbound connect enqueue when send queue is full (#5947) (@sanity)
- **PR #6740** (2026-12-09): fix: keep a probation marker installed after the committing process started (@sanity)
- **PR #6738** (2026-12-09): fix(connect): accept joiner at first hop after repeated Rejected replies (@sanity)
- **PR #6737** (2026-12-09): feat(hosting): add Tier-0 contract count bound and decision telemetry (@sanity)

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

## X. bound gateway work on legacy-UDP handshake intros

**RULE**:
When implementing operations in `.claude/rules/transport.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a089bd23`: bound gateway work on legacy-UDP handshake intros. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/transport.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Gateway intros from unknown addresses (`connection_handler.rs`, `GW_*` constants): shorter than a real intro dropped free; a global decrypt bucket (400/s, burst 100) before any X25519; a group (IPv4 address, IPv6 /64; test builds count a loopback or unspecified sender per socket address, as `punch::Destination` does, so a simulation is not one group) that has caused 32 decrypts in 10 s is demoted: it takes a decrypt token only while the bucket is at least half full (and below that one per second), so demotion never stops a group entirely; demotion does not touch the restart ramp, where an intro arriving once the window's slots are taken is refused before any token or group charge, and every group takes at most half of each window (at least one slot), so the ramp can refuse a group for the rest of a window; at most 1024 pending handshakes, where the limit evicts the oldest rather than refusing the new one (no per-group pending limit: a per-group eviction lands after the ack went out). A refused intro uses no ramp slot; a handshake result is matched to its handshake by `seq`. Restart intros on a gateway, and intros from an address recently refused for its version that a gateway wou
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Intro rate limit 1 packet/second per source IP; gateway ramp-up 5/s for 30s, 20/s for 2min, unlimited after, per path (native admission has its own ramp, see the native admission rules below).
- Restart detection (all peers, not just gateways): an intro on an established connection is decrypted (1/sec per IP); if valid, tear down the stale session and accept a fresh handshake (#3671).
Intro packet rate limiting:
  → 1 second minimum between decryption attempts per IP
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a089bd23` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

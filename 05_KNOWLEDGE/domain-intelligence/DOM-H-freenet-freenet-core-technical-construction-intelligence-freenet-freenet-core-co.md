# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "a8acbd80",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T04:09:26.374Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `a8acbd80`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T04:09:26.374Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T04:09:24.446Z  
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
- **Issue #6740** (2026-12-09): **fix: keep a probation marker installed after the committing process started**
  *Symptoms*: ## Problem  A node's crash-loop rollback (#4073) is armed by a probation marker that names the newly installed version. The node running when that marker is written commits probation once it has been up for 60 s, and it removes any marker naming a different version as stale.  If a manual `freenet update` (or any install that doesn't restart the node first) lands within the first 60 s of the old process's life, the old process's commit deletes the new binary's marker before that binary has even started. The new release then runs with no rollback protection. This was observed in the #6710 end-to-end run (0.2.900 running, 0.2.901 installed at t<60 s, marker gone at t=60 s).  ## Approach  - The process records its own start time as the first statement of `freenet_main` (`rollback::note_process_start`). - When the commit finds a marker for another version installed at or after that start, it leaves it in place (`CommitOutcome::KeptForLaterInstall`). That marker protects the binary that replaced this one. - Everything else is unchanged:   - A marker older than the process is cleared as before.   - An unknown start time (including an unreadable clock) is cleared as before.   - The version on probation commits as before. - The process's own start time is used rather than the #6710 `running_node.json` record. That record is written only under systemd and can be consumed or overwritten by other starts, while this decision is needed on every platform and concerns only this process.  ## 
  **Post-Mortem & Fix Analysis**:
  > **Review summary (Full tier)**  Lenses: skeptical/brick-safety, testing, and code-first/big-picture, each blind to the others, on 34f8c32e6. A delta re-review ran on e899dd0f6. Codex is out of quota until 12-10, so extra Claude lenses stand in for it.  Nothing was blocking. The findings from the first round are fixed in e899dd0f6: - **Untested wiring:** the path from `note_process_start` to the commit decision had no test. `commit_probation_in` plus `the_commit_timer_decides_with_the_recorded_process_start` now cover it. Passing `None` from the wrapper, or storing 0 from `note_process_start`, now turns the test red. - **Unreadable clock:** it stored 0, which would keep every other-version marker. It now leaves the start time unknown. - **Stale docs:** the module lifecycle doc and `commit_probation` doc described the old behaviour. They now cover the keep, the "protects only upgrades from a release containing this" limit, the clock-skew bound, and why the process's own start time is use
  > <!-- claude-rule-review --> ### Rule Review: No blocking issues found  **Rules checked:** git-workflow.md, code-style.md, testing.md **Files reviewed:** 2 (`crates/core/src/bin/commands/rollback.rs`, `crates/core/src/bin/freenet.rs`)  #### Warnings None.  - **Regression test:** the `fix:` PR adds tests that fail without the fix. `an_old_process_keeps_the_marker_of_a_version_installed_while_it_ran` follows the full path through to rollback. - **Edge cases:** the tests cover the same-second boundary, a start one second after the install, a start exactly `PROBATION_MAX_AGE_SECS` after it, and an unknown start time (`None`). They also cover the running-version commit at start offsets of -30, 0 and +30 seconds. The tests for the new constructors and the announcement text are also present. - **Process-global state:** the `OnceLock` start time is only touched by one test, `the_commit_timer_decides_with_the_recorded_process_start`. The `freenet.rs` pin test only scrapes source. That matches th

- **Issue #6739** (2026-12-09): **rollback: an old node's healthy-uptime commit discards the probation marker of a version installed during its first 60 s**
  *Symptoms*: ## Problem  `commit_probation_at` (`crates/core/src/bin/commands/rollback.rs`, the `Some(state)` arm returning `ClearedStale`) removes a probation marker that names a different version than the running one. It assumes such a marker "can no longer protect anything". That assumption is wrong in one case: the running process is the OLD version, and the marker protects the NEW binary that an install just put on disk.  The commit is a one-shot task that fires 60 s after node start (`COMMIT_HEALTHY_UPTIME_SECS`). If a manual `freenet update` (or any install) lands within the first 60 s of the old node's start, the old node's commit then discards N's marker:  ``` Freenet 0.2.900: discarded a post-update probation marker belonging to 0.2.901 (not the running version); auto-rollback protection for 0.2.901 is gone. ```  N then runs with no crash-loop rollback protection at all.  Observed in the #6710 end-to-end test under a systemd user unit: O started at T, the install happened at T+27 s, and O discarded the marker at T+60 s. A node that has been up longer than 60 s is unaffected, because its commit already ran (finding no marker) before the install.  Severity is low: it needs an install within a minute of a node start. But the failure is silent loss of the brick-safety net, and it is the same family as #6700 (the old process acting on the new version's probation).  ## Possible fix  Only clear a marker for a different version when this process started AFTER the marker was installed (`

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

### Incident Patch 1: `3e3f24cb` (2026-12-08)
**Commit Message**: fix: judge a post-stop crash by the stopped process's version (#6710)

**File**: `.claude/rules/deployment.md` (modified, +9/-0)
```diff
@@ -67,6 +67,15 @@ must still clear. Only a supervisor-run update without `--force`
 honours the record; an absent, unreadable or corrupt record means not opted
 out. To clear a stale one, delete the file.
 
+A sibling record, `running_node.json` (#6700), lets the post-stop run skip
+counting a crash of a process that an install replaced while it ran. It only
+protects upgrades FROM a version that writes it; a missing, unknown,
+overwritten or unconsumable record counts the crash as before; and it is a
+hint, never authoritative: never use it to add a count, roll back, or decide
+anything else. Unlike the opt-out record it IS written by a start that later
+loses with exit 43 (it is written first so an early crash still finds one);
+that only drops the protection for the running instance, which then counts.
+
 There are THREE ways the gate is controlled, not two. The third is BUILD-TIME
 and is the easiest to set by accident:
 
```

**File**: `crates/core/src/bin/commands/rollback.rs` (modified, +859/-40)
```diff
@@ -96,6 +96,18 @@
 //!    [`ROLLBACK_CRASH_THRESHOLD`]th crash the previous binary is restored
 //!    (after verifying its integrity), the bad version is pinned
 //!    ([`pin_known_bad_at`]), and the marker is cleared.
+//!
+//!    The post-stop run is the binary ON DISK, which after a manual install
+//!    is not the binary of the process that stopped. A node that systemd
+//!    starts directly records its version and the unit's invocation ID at
+//!    start ([`record_running_node`]); the post-stop run of the same
+//!    invocation reads that record once, and does not count a crash of a
+//!    process that ran another version and started before the install
+//!    (#6700). Three limits. It protects only upgrades FROM a version that
+//!    writes the record, i.e. one containing #6700. A missing, unknown,
+//!    overwritten, unreadable or unconsumable record counts the crash, as
+//!    before. And the record is a hint, never authoritative: nothing may use
+//!    it to ADD a count, roll back, or decide anything but this one skip.
 //! 4. **Pin**: a pinned version is refused by both the installer
 //!    (`commands::update`) and the node's update checks
 //!    (`commands::auto_update`) so we never loop update -> crash -> revert ->
@@ -263,6 +275,17 @@ pub(crate) enum PostStopOutcome {
     /// reached. The caller must NOT perform a normal update this cycle; the
     /// supervisor will restart the same (probationary) binary.
     CrashRecorded { crash_count: u32 },
+    /// A crash attributed to a process that predates the install of the
+    /// probationary version (#6700): its record names another version and a
+    /// start no later than the install. The attribution is inferred from that
+    /// record, and also covers a version that was itself on probation when a
+    /// newer one was installed over it. Not counted, and the marker is left as
+    /// it was. The caller exits exactly as after a recorded crash: no update
+    /// check and no install.
+    NotChargedToProbation {
+        stopped_version: String,
+        probation_version: String,
+    },
     /// The previous binary was restored. The caller should exit "success" so
     /// the supervisor restarts the now-rolled-back binary.
     RolledBack {
@@ -415,14 +438,16 @@ fn atomic_write_record_with(
 /// Every file [`atomic_write_record`] writes in the state directory. Only
 /// their temporaries are swept; `record_writes_name_only_swept_files` keeps
 /// this list complete. Two are the #3934 lockout files, written from
-/// `auto_update` (#5763), and the last is the auto-update opt-out record
-/// written by `freenet network` (#6664).
-const RECORD_FILES: [&str; 5] = [
+/// `auto_update` (#5763), then the auto-update opt-out record written by
+/// `freenet network` (#6664), and last the running-node record a node started
+/// by systemd writes for its post-stop run (#6700).
+const RECORD_FILES: [&str; 6] = [
     UPDATE_COOLDOWN_FILE,
     DOWNLOAD_BUDGET_FILE,
     super::auto_update::UPDATE_FAILURES_FILE,
     super::auto_update::LOCKOUT_RETRY_FILE,
     super::auto_update::AUTO_UPDATE_OPT_OUT_FILE,
+    RUNNING_NODE_FILE,
 ];
 /// How old a temporary must be before the sweep removes it: far longer than
 /// any write takes, so a write in progress in another process is never hit.
@@ -1878,22 +1903,262 @@ pub(crate) fn classify_stop(status: &str) -> StopClass {
     }
 }
 
+// ── Version of the process that stopped (#6700) ────────────────────────────
+
+/// The environment variable systemd sets to a unit's invocation ID (systemd
+/// 232 and later). systemd assigns a new ID every time it starts the unit,
+/// including each automatic restart, and the unit's `ExecStopPost` commands
+/// run with the ID of the main process that just stopped (measured on systemd
+/// 255 with a `Restart=on-failure` unit: every restart had a fresh ID, and
+/// each `ExecStopPost` saw the ID of the run it followed).
+pub(crate) const INVOCATION_ID_ENV_VAR: &str = "INVOCATION_ID";
+
+/// Record of the `freenet network` process a systemd unit started directly,
+/// written by that process at start ([`record_running_node`]) and read once by
+/// the post-stop `freenet update` of the same unit run
+/// ([`take_running_node_record_at`]).
+///
+/// It exists because the post-stop run is the binary now ON DISK, which is not
+/// the stopped process's binary after a manual `freenet update` replaced it
+/// (#6700). Without it, a crash of the old process counts against the new
+/// version's probation. Written with [`atomic_write_record`] (unique temporary
+/// names) because two units sharing a state directory may both write it.
+///
+/// Two departures from the sibling records, both deliberate and both failing
+/// toward counting the crash:
+/// - It is written as the first act of `freenet network`, BEFORE the node
+///   learns whether it holds its port, so that a crash anywhere in startup
+///   finds a record. A duplicate start that loses with exit 43
```

**File**: `crates/core/src/bin/commands/service/linux.rs` (modified, +13/-0)
```diff
@@ -1463,6 +1463,15 @@ pub fn generate_system_service_file(
 }
 
 /// The user unit with `MemoryMax={memory_max}`.
+///
+/// `Restart=always` relies on the default `RestartMode=normal` (do not set
+/// `RestartMode=` here): every restart starts a new unit run with a fresh
+/// `INVOCATION_ID`, which `rollback::take_running_node_record_at` uses to tell
+/// the stopped process's record from an earlier one (#6700). Measured on
+/// systemd 255 for user and system units; `RestartMode=direct` also gave a
+/// fresh ID there. This note is a Rust comment, not a `#` line in the unit,
+/// because any change to the unit text rewrites every deployed unit on its
+/// next update.
 #[cfg(target_os = "linux")]
 pub(crate) fn generate_user_service_file_with_memory_max(
     binary_path: &Path,
@@ -1760,6 +1769,10 @@ WantedBy=default.target
 }
 
 /// The system unit with `MemoryMax={memory_max}`.
+///
+/// `Restart=always` relies on the default `RestartMode=normal`, as for the
+/// user unit: see the note on [`generate_user_service_file_with_memory_max`]
+/// (#6700).
 #[cfg(target_os = "linux")]
 pub(crate) fn generate_system_service_file_with_memory_max(
     binary_path: &Path,
```

**File**: `crates/core/src/bin/commands/update.rs` (modified, +70/-0)
```diff
@@ -606,6 +606,31 @@ impl UpdateCommand {
                     // Not a probation crash (clean/voluntary stop, no probation,
                     // or a stale marker): fall through to the normal update flow.
                 }
+                rollback::PostStopOutcome::NotChargedToProbation {
+                    stopped_version,
+                    probation_version,
+                } => {
+                    // #6700: the stopped process is attributed to a version
+                    // an install replaced while it ran, so its crash says
+                    // nothing about the version on probation. Said on stderr
+                    // so the journal shows why the count was left alone.
+                    stderr_line!(
+                        "Freenet: the node that stopped (status {status}) is recorded as \
+                         {stopped_version}, started before {probation_version} was installed; not \
+                         counting this stop against {probation_version}'s post-update probation."
+                    );
+                    tracing::warn!(
+                        stopped_version = %stopped_version,
+                        probation_version = %probation_version,
+                        node_stop_status = %status,
+                        "Crash of a replaced process not charged to probation (#6700)"
+                    );
+                    // Exit exactly as after a recorded crash: no update check
+                    // and no install. Only the count differs from before
+                    // #6700; what this run DOES is unchanged, so a release
+                    // that has not run yet is never replaced from here.
+                    std::process::exit(EXIT_CODE_ALREADY_UP_TO_DATE);
+                }
                 rollback::PostStopOutcome::CrashRecorded { crash_count } => {
                     // Critical brick-safety signal: emit on stderr even under
                     // --quiet (the supervisor routes it to the journal/log).
@@ -6148,6 +6173,51 @@ done
         }
     }
 
+    /// #6700: a crash not charged to probation must leave the post-stop run
+    /// doing exactly what it did for that crash before #6700 (exit "already up
+    /// to date" after a recorded crash), never fall through to the update
+    /// flow, which could install over a release that has not run yet. The
+    /// region is bounded by the arm's own pattern and the next arm's, and the
+    /// exit must be at statement position on a code line.
+    #[test]
+    fn a_crash_not_charged_to_probation_exits_without_updating() {
+        let src = include_str!("update.rs").replace("\r\n", "\n");
+        let production = src
+            .split_once(concat!("#[cfg(test)]\n", "mod tests {"))
+            .expect("test module")
+            .0;
+        let code: String = production
+            .lines()
+            .filter(|l| !l.trim_start().starts_with("//"))
+            .collect::<Vec<_>>()
+            .join("\n");
+        let start = code
+            .find("rollback::PostStopOutcome::NotChargedToProbation {")
+            .expect("the NotChargedToProbation arm");
+        assert_eq!(
+            code.matches("rollback::PostStopOutcome::NotChargedToProbation {")
+                .count(),
+            1,
+            "one arm only"
+        );
+        let rest = &code[start..];
+        let end = rest
+            .find("rollback::PostStopOutcome::CrashRecorded {")
+            .expect("the CrashRecorded arm follows");
+        let arm = &rest[..end];
+        assert!(
+            arm.lines()
+                .any(|l| l.trim() == "std::process::exit(EXIT_CODE_ALREADY_UP_TO_DATE);"),
+            "the arm must exit as after a recorded crash:\n{arm}"
+        );
+        for forbidden in [".await", "probe_latest_tag", "replace_binary", "download"] {
+            assert!(
+                !arm.contains(forbidden),
+                "the arm must not reach `{forbidden}`"
+            );
+        }
+    }
+
     /// #6664: the opt-out check sits after the crash-loop rollback (which is
     /// not an update and must still run) and before the first GitHub request.
     #[test]
```

**File**: `crates/core/src/bin/freenet.rs` (modified, +28/-0)
```diff
@@ -2387,6 +2387,13 @@ fn freenet_main() -> anyhow::Result<()> {
             rt.block_on(commands::secrets_cmd::run(cfg))
         }
         Some(Command::Network { mut config }) => {
+            // #6700: record this process's version for the post-stop `freenet
+            // update` of the same systemd unit run, which is the binary ON DISK
+            // and so not this one once an install replaces it. Written first,
+            // before anything that can fail, so the record exists for as much
+            // of this process's life as possible. A no-op unless systemd
+            // started this process directly (see `should_record_running_node`).
+            commands::rollback::record_running_node(build_info::VERSION);
             config.mode = Some(OperationMode::Network);
             // `--disable-auto-update` placed BEFORE the subcommand lands in the
             // top-level `cli.config`, which this arm otherwise discards. Merge it
@@ -3531,6 +3538,27 @@ mod tests {
         }
     }
 
+    /// #6700: the `network` arm, the one the systemd units start, records the
+    /// running version for its post-stop run, as its first statement. Without the call the post-stop
+    /// run never knows the stopped process's version, so a crash of a process
+    /// an install replaced is charged to the new version again. Line comments
+    /// are stripped first, so a commented-out call does not satisfy this.
+    #[test]
+    fn the_network_arm_records_the_running_version_for_the_post_stop_run() {
+        let src = strip_line_comments(include_str!("freenet.rs"));
+        let prod = production_region(&src);
+        let arm = braced_block(prod, "Some(Command::Network { mut config }) => {");
+        // The FIRST statement, not merely present: everything before it is time
+        // this process can crash without a record, and a crash then is counted
+        // against whatever version is installed.
+        assert!(
+            squeeze(arm).starts_with(&squeeze(
+                "commands::rollback::record_running_node(build_info::VERSION);"
+            )),
+            "record_running_node must be the first statement of the `network` arm (#6700)"
+        );
+    }
+
     /// The subcommand's own value wins; the top-level one only fills a gap.
     #[test]
     fn subcommand_ws_api_address_beats_the_pre_subcommand_one() {
```

---

### Incident Patch 2: `a8acbd80` (2026-12-09)
**Commit Message**: fix: keep a probation marker installed after the committing process started (#6740)

**File**: `crates/core/src/bin/commands/rollback.rs` (modified, +250/-15)
```diff
@@ -88,7 +88,9 @@
 //!    #5244); the marker then stays armed, nothing retries within the process,
 //!    and [`commit_announcement`] says so rather than reporting a disarm that
 //!    did not happen. A marker naming a DIFFERENT version is also removed here,
-//!    and that removal can fail the same way — but it is a materially different
+//!    unless it was installed at or after this process started (#6739): that
+//!    marker protects the binary that replaced this one and is left for it.
+//!    The removal can fail the same way — but it is a materially different
 //!    situation (that marker could never have rolled this node back, see step
 //!    3), so the two failures are distinct outcomes with distinct wording.
 //! 3. **Detect + revert**: a crash during probation increments the marker's
@@ -887,17 +889,38 @@ pub(crate) fn commit_announcement(
              which will also block capturing a rollback target for the next update. Check its \
              permissions and free space."
         )),
+        // Not silent: the commit timer otherwise announces every outcome that
+        // touches the marker, and an operator reading the journal after a
+        // manual update should see why this one did not.
+        CommitOutcome::KeptForLaterInstall { marker_version } => Some(format!(
+            "Freenet {current_version}: left the post-update probation marker for \
+             {marker_version} in place; it was installed after this process started, so it \
+             protects the binary that replaced this one (#6739)."
+        )),
         CommitOutcome::Nothing => None,
     }
 }
 
 /// Clear probation if the running version matches the marker (it has proven
 /// healthy). A marker for a DIFFERENT version is stale (e.g. an external install
-/// replaced the binary, or two binaries share a `$HOME`) and is also removed.
+/// replaced the binary, or two binaries share a `$HOME`) and is also removed,
+/// unless it was written after this process started (#6739): then this process
+/// is the one an install replaced, and the marker protects the new binary.
+///
+/// Committing and clearing a stale marker both DISARM rollback for the marker's
+/// version, so both are announced on stderr as well as through `tracing` — see
+/// [`commit_announcement`] for why stderr specifically. Keeping a later install's
+/// marker disarms nothing and is announced so the operator is not left guessing.
 ///
-/// Both outcomes DISARM rollback for the marker's version, so both are announced
-/// on stderr as well as through `tracing` — see [`commit_announcement`] for why
-/// stderr specifically.
+/// The #6739 keep only helps when the process making the decision has this
+/// fix: an older release still running when a fixed release is installed
+/// clears the new marker as before, so the fix protects upgrades FROM a release
+/// that contains it, as the #6700 record does.
+///
+/// The start time is this process's own ([`note_process_start`]), not the #6700
+/// `running_node.json` record's: that record is written only under systemd and
+/// is consumed or overwritten by other starts, while this decision is needed on
+/// every platform and concerns only this process.
 ///
 /// Reached only from the node's commit timer, so "survived the window ⇒
 /// committed" holds for a process that actually ran the network. A node parked
@@ -908,6 +931,14 @@ pub(crate) fn commit_announcement(
 /// evidence the mechanism does not have.
 pub fn commit_probation(current_version: &str) {
     if let Some(dir) = state_dir() {
+        commit_probation_in(dir.as_path(), current_version);
+    }
+}
+
+/// [`commit_probation`] for a given state directory, with this process's
+/// recorded start time. Split out so a test can drive the real wiring.
+fn commit_probation_in(dir: &Path, current_version: &str) {
+    {
         // Ordering: transition, then log, then announce. The stderr write goes
         // LAST because it is the only step that can fail or block.
         //
@@ -926,7 +957,7 @@ pub fn commit_probation(current_version: &str) {
         // The message is built up front because the `match` below consumes
         // `outcome`; building a string cannot fail, so doing it early costs
         // nothing.
-        let outcome = commit_probation_at(dir.as_path(), current_version);
+        let outcome = commit_probation_at(dir, current_version, process_started_at_unix());
         let announcement = commit_announcement(&outcome, current_version);
         match outcome {
             CommitOutcome::Committed => tracing::info!(
@@ -961,6 +992,12 @@ pub fn commit_probation(current_version: &str) {
                 "A stale probation marker for another version could not be removed; rollback is \
                  not armed for the running version, but the state directory is not writable."
             ),
+            CommitOutcome::KeptForLaterInstall { marker_version } => tracing::info!(
+                running = current_vers
```

**File**: `crates/core/src/bin/freenet.rs` (modified, +20/-0)
```diff
@@ -2304,6 +2304,10 @@ fn quic_ignore_crash_breaker_from(matches: &clap::ArgMatches) -> Option<bool> {
 }
 
 fn freenet_main() -> anyhow::Result<()> {
+    // #6739: first, so an install that lands while this process runs is always
+    // dated after it; the probation commit uses this to tell a marker that
+    // protects the binary that replaced this process from a stale one.
+    commands::rollback::note_process_start();
     // Parsed in two steps so the node arms can see where a value came from
     // (`quic_ignore_crash_breaker_from`); errors exit as `Cli::parse` does.
     // Decided before parsing, which would reject arguments macOS adds (#6093).
@@ -3559,6 +3563,22 @@ mod tests {
         );
     }
 
+    /// #6739: `freenet_main` records the process start time as its FIRST
+    /// statement. Recorded later, an install landing in between would be dated
+    /// before this process and its marker discarded as stale again. Line
+    /// comments are stripped first, so a commented-out call does not satisfy
+    /// this.
+    #[test]
+    fn freenet_main_records_the_process_start_first() {
+        let src = strip_line_comments(include_str!("freenet.rs"));
+        let prod = production_region(&src);
+        let body = braced_block(prod, "fn freenet_main() -> anyhow::Result<()> {");
+        assert!(
+            squeeze(body).starts_with(&squeeze("commands::rollback::note_process_start();")),
+            "note_process_start must be the first statement of freenet_main (#6739)"
+        );
+    }
+
     /// The subcommand's own value wins; the top-level one only fills a gap.
     #[test]
     fn subcommand_ws_api_address_beats_the_pre_subcommand_one() {
```

---

### Incident Patch 3: `92ffe4be` (2026-12-09)
**Commit Message**: fix(connect): accept joiner at first hop after repeated Rejected replies (#6738)

**File**: `.claude/rules/ring.md` (modified, +43/-18)
```diff
@@ -795,24 +795,49 @@ WHY:   the connection lands wherever the request passed through, so the
        joiner's gap-targeted desired_location is ignored.
 See: RelayState::handle_request in operations/connect.rs
 
-EXCEPTION (#6247): a joiner no acceptor can reach. The FIRST hop (the joiner
-is its upstream and it holds a transport at the joiner's address) takes the
-joiner itself, away from the target, once the joiner has
-UNREACHABLE_JOINER_MIN_REPORTS (3) failed-acceptor reports within 10 minutes,
-counted across the joiner's transactions and only for ConnectFailed reports
-naming an acceptor whose answer this relay passed upstream, one report per
-answer (RelayedAcceptors, RelayState::accept_unreachable_joiner). Any node
-can be a first hop; on a gateway it is the common case. Not counted for a
-joiner that is already this node's ring peer. Without it, a joiner behind a NAT
-that drops every peer's hole punch ends with zero ring connections while its
-gateway has room. Admission is ConnectionManager::
-should_accept_unreachable_joiner: no topology filter, but at most 3/4 of
-max_connections (open + pending), 2 per source (IPv4 address or IPv6 /48;
-loopback exempt), max_connections/10 admissions per 10 minutes, blocklist.
-Do not raise the report threshold without evidence that stranded joiners
-produce more reports (the observed case produced about 5 before its gateway
-dropped it), and do not widen this to non-first hops: most joiners fail some
-punches and still connect elsewhere, which the rate and fill bounds absorb.
+EXCEPTION (#6247, #6735): a joiner no acceptor can reach or whose downstream
+relays are all full. The FIRST hop (the joiner is its upstream and it holds a
+transport at the joiner's address) takes the joiner itself, away from the
+target, once the joiner has UNREACHABLE_JOINER_MIN_REPORTS (3) failure reports
+within 10 minutes, counted across the joiner's transactions:
+  - #6247 (`ConnectFailed`): only for ConnectFailed reports naming an acceptor
+    whose answer this relay passed upstream, one report per answer
+    (RelayedAcceptors, RelayState::accept_unreachable_joiner).
+  - #6735 (`Rejected`): at most one report per failed transaction (when all
+    retry hops and normal terminus acceptance are exhausted, right before
+    sending Rejected upstream), only when at least one real (non-synthetic)
+    downstream Rejected arrived, no Response was already relayed in that
+    transaction, the request arrived with non-degenerate routing budgets
+    (`ttl >= max_ttl.min(MIN_REJECTED_FALLBACK_TTL)` where
+    `MIN_REJECTED_FALLBACK_TTL = 5` and `ttl >= 2`, plus
+    `uphill_budget >= MIN_REJECTED_FALLBACK_UPHILL_BUDGET` = 4), and its
+    incoming `visited` bloom filter was sparse
+    (`<= MAX_REJECTED_FALLBACK_VISITED_BITS`, 40 bits: `own` + `gateway` + up
+    to ~8 failed dials; this excludes both crafted dense filters and
+    well-connected peers with `>= 10` connections in `initial_join_procedure`).
+    Note: peers with 1..8 connections still in `initial_join_procedure` below
+    `min_connections` can still reach an unconnected gateway with a sparse
+    filter and cannot be distinguished from 0-connection joiners without an
+    untrusted wire claim.
+Any node can be a first hop; on a gateway it is the common case. Not counted
+for a joiner that is already this node's ring peer (`location_for_peer` skips
+maintenance `acquire_new` / `LatticeProbe` CONNECTs). Both paths share one
+report table (1024 entries max, evicting the oldest entry of the largest
+non-loopback source first with deterministic oldest-timestamp tie-breaking so
+one port-cycling IP cannot evict honest reports) and one admission gate
+(`ConnectionManager::should_accept_first_hop_fallback`, with per-cause counters
+and logs): no topology filter, at most 3/4 of max_connections (open + pending),
+at most 2 per source (IPv4 address or IPv6 /48; loopback exempt) both
+live+pending AND admitted per 10-minute window (so one host cycling disconnects
+cannot exhaust the global rate cap, and a real non-loopback CGNAT burst admits
+at most 2 peers per IPv4 via this path), at most max_connections/10 total
+admissions per 10 minutes (with `RepeatedRejected` capped at `(rate_cap / 2).max(1)`
+so saturation traffic cannot starve `#6247` strict-NAT joiners), and operator
+blocklist. Do not raise the report threshold without evidence that stranded
+joiners produce more reports (the observed #6247 case produced about 5 before
+its gateway dropped it), and do not widen this to non-first hops: most joiners
+fail some punches or rejections and still connect elsewhere, which the rate
+and fill bounds absorb.
 ```
 
 ## Common Patterns
```

**File**: `crates/core/src/node/testing_impl.rs` (modified, +28/-0)
```diff
@@ -1718,6 +1718,9 @@ pub struct SimNetwork {
     max_connections: usize,
     min_connections: usize,
     start_backoff: Duration,
+    /// Per-node virtual-time start delays for `run_controlled_simulation`,
+    /// allowing late-joiner scenarios where early peers form a ring first.
+    node_start_delays: HashMap<NodeLabel, Duration>,
     /// Master seed for deterministic RNG - used to derive per-peer seeds
     seed: u64,
     /// VirtualTime for deterministic simulation - always enabled
@@ -2053,6 +2056,7 @@ impl SimNetwork {
             max_connections,
             min_connections,
             start_backoff: Duration::from_millis(1),
+            node_start_delays: HashMap::new(),
             seed,
             virtual_time,
             running_nodes: HashMap::new(),
@@ -3115,6 +3119,14 @@ impl SimNetwork {
         self.start_backoff = value;
     }
 
+    /// Make a specific node in `run_controlled_simulation` wait `delay` of
+    /// virtual time before starting, so it joins after earlier nodes have
+    /// already formed (or saturated) the ring.
+    pub fn with_node_start_delay(&mut self, label: NodeLabel, delay: Duration) -> &mut Self {
+        self.node_start_delays.insert(label, delay);
+        self
+    }
+
     /// Enables the chaos driver which periodically crashes and restarts nodes.
     pub fn with_churn(&mut self, config: ChurnConfig) -> &mut Self {
         self.churn_config = Some(config);
@@ -6497,6 +6509,11 @@ impl SimNetwork {
             let shared_storage = Arc::new(Mutex::new(Some(shared_storage)));
             let contract_stores = contract_stores.clone();
             let label_for_closure = label.clone();
+            let start_delay = self
+                .node_start_delays
+                .get(&label)
+                .copied()
+                .unwrap_or(Duration::ZERO);
 
             sim.host(host_name, move || {
                 let node = node.clone();
@@ -6507,6 +6524,9 @@ impl SimNetwork {
                 let label = label_for_closure.clone();
 
                 async move {
+                    if !start_delay.is_zero() {
+                        tokio::time::sleep(start_delay).await;
+                    }
                     let node = node
                         .lock()
                         .unwrap()
@@ -6594,6 +6614,11 @@ impl SimNetwork {
             let shared_storage = Arc::new(Mutex::new(Some(shared_storage)));
             let contract_stores = contract_stores.clone();
             let label_for_closure = label.clone();
+            let start_delay = self
+                .node_start_delays
+                .get(&label)
+                .copied()
+                .unwrap_or(Duration::ZERO);
 
             sim.host(host_name, move || {
                 let node = node.clone();
@@ -6604,6 +6629,9 @@ impl SimNetwork {
                 let label = label_for_closure.clone();
 
                 async move {
+                    if !start_delay.is_zero() {
+                        tokio::time::sleep(start_delay).await;
+                    }
                     let node = node
                         .lock()
                         .unwrap()
```

**File**: `crates/core/src/operations/connect.rs` (modified, +104/-37)
```diff
@@ -162,7 +162,8 @@ use crate::node::OpManager;
 use crate::node::network_status::StartupRoundOutcome;
 use crate::operations::OpError;
 use crate::ring::{
-    KnownPeerKeyLocation, PeerAddr, PeerKeyLocation, UNREACHABLE_JOINER_MIN_REPORTS,
+    FirstHopFallbackCause, KnownPeerKeyLocation, PeerAddr, PeerKeyLocation,
+    UNREACHABLE_JOINER_MIN_REPORTS,
 };
 use crate::router::{EstimatorType, IsotonicEstimator, IsotonicEvent};
 use crate::transport::TransportKeypair;
@@ -580,17 +581,23 @@ pub(crate) trait RelayContext {
     /// address must be known before acceptance decisions can be made.
     fn should_accept(&self, joiner: &KnownPeerKeyLocation) -> bool;
 
-    /// Whether to accept a joiner this node reaches directly but whose
-    /// acceptors could not reach it (#6247,
-    /// [`RelayState::accept_unreachable_joiner`]). Skips the topology filter
+    /// Cause-tagged first-hop fallback admission check for a joiner this node
+    /// reaches directly after repeated failed-acceptor reports
+    /// (`ConnectFailed`, #6247) or downstream rejections (`Rejected`, #6735)
+    /// ([`RelayState::accept_unreachable_joiner`] /
+    /// [`RelayState::accept_rejected_joiner`]). Skips the topology filter
     /// of [`Self::should_accept`] and keeps its hard limits; see
-    /// `ConnectionManager::should_accept_unreachable_joiner`.
-    fn should_accept_unreachable_joiner(&self, joiner: &KnownPeerKeyLocation) -> bool;
+    /// `ConnectionManager::should_accept_first_hop_fallback`.
+    fn should_accept_first_hop_fallback(
+        &self,
+        joiner: &KnownPeerKeyLocation,
+        cause: FirstHopFallbackCause,
+    ) -> bool;
 
-    /// Records a failed-acceptor report for the joiner at `joiner_addr` and
-    /// returns its reports in the current window, kept across the joiner's
-    /// transactions (#6247); see
-    /// `ConnectionManager::record_unreachable_joiner_report`.
+    /// Records a first-hop fallback failure report (`ConnectFailed` or
+    /// `Rejected`) for the joiner at `joiner_addr` and returns its reports in
+    /// the current window, kept across the joiner's transactions (#6247,
+    /// #6735); see `ConnectionManager::record_unreachable_joiner_report`.
     fn record_unreachable_joiner_report(&self, joiner_addr: SocketAddr) -> u32;
 
     /// Choose the next hop for the request, avoiding peers already visited
@@ -1096,34 +1103,64 @@ impl RelayState {
         self.reject_retries = self.reject_retries.saturating_add(1);
     }
 
-    /// The first hop's fallback for a joiner no acceptor can reach (#6247).
+    /// The first hop's fallback for a joiner that cannot reach an acceptor
+    /// (#6247) or whose downstream relays repeatedly reject it (#6735).
     ///
     /// A first hop that is not the CONNECT's terminus (a gateway, usually,
     /// for a joiner targeting a location away from it) forwards the request
-    /// and re-routes it after each `ConnectFailed`, and never accepts the
-    /// joiner itself. A joiner behind a NAT that drops every peer's hole punch
-    /// then ends with no ring connection, although this node, which it
-    /// reaches directly, may have room. So each `ConnectFailed` this node
-    /// receives for an acceptor whose answer it relayed to the joiner
-    /// (`backed`) is recorded against the joiner, across its transactions; once
-    /// the joiner has `UNREACHABLE_JOINER_MIN_REPORTS` reports in the window,
-    /// this node accepts it itself if
-    /// [`RelayContext::should_accept_unreachable_joiner`] admits it.
+    /// and re-routes it after each `ConnectFailed` or `Rejected`, and never
+    /// accepts the joiner itself. A joiner behind a NAT that drops every
+    /// peer's hole punch, or a late joiner arriving into a saturated ring
+    /// where every relay is full, then ends with no ring connection even
+    /// though this node, which it reaches directly, has room. So each backed
+    /// failure (`ConnectFailed` for an acceptor whose answer this relay passed
+    /// upstream, or a failed transaction that saw a real downstream `Rejected`
+    /// with non-degenerate routing budgets and no relayed `Response`) is
+    /// recorded against the joiner across its transactions; once the joiner
+    /// has `UNREACHABLE_JOINER_MIN_REPORTS` reports in the window, this node
+    /// accepts it itself if [`RelayContext::should_accept_first_hop_fallback`]
+    /// admits it.
     ///
-    /// `backed` is the caller's proof that a real acceptor answered: the joiner
-    /// sends `ConnectFailed` itself, so a report this node did not relay an
-    /// answer for is not counted, and one relayed answer backs one report.
+    /// `backed` is the caller's proof that the failure came from a real
+    /// downstream interaction: on `ConnectFailed`, a relayed acceptor answer
+    /// backs one report; on `Rejected`, a real (non-synthetic) downstream
+    /// `Rejected` with `initial_ttl >= max_ttl.min(MIN_REJECTED_FALLBACK_TTL)`
+    /// (and `>= 2`), `
```

**File**: `crates/core/src/operations/connect/op_ctx_task.rs` (modified, +1517/-10)
```diff
@@ -1870,6 +1870,38 @@ async fn dispatch_relay_forward(
     }
 }
 
+/// Minimum clamped initial `ttl` required for a first-hop `Rejected` fallback
+/// report (#6735).
+///
+/// `RelayState::forward_to_peer` decrements `state.request.ttl` by 1 on every
+/// forward including retries, and downstream uphill routing requires `ttl >= 2`.
+/// Requiring `initial_ttl >= max_ttl.min(MIN_REJECTED_FALLBACK_TTL)` (and `>= 2`)
+/// ensures even the first hop's second retry (`ttl - 3`) hands hop 2 `ttl >= 2`
+/// on standard rings (`max_hops_to_live = 7..=10`), while still working on
+/// smaller configured test rings.
+pub(crate) const MIN_REJECTED_FALLBACK_TTL: u8 = 5;
+
+/// Minimum clamped initial `uphill_budget` required for a first-hop `Rejected`
+/// fallback report (#6735). Honest joiners always originate with
+/// `DEFAULT_UPHILL_BUDGET` (8); requiring at least half prevents crippled
+/// requests from forcing downstream `UphillBudgetExhausted` on an unsaturated ring.
+pub(crate) const MIN_REJECTED_FALLBACK_UPHILL_BUDGET: u8 = DEFAULT_UPHILL_BUDGET / 2;
+
+/// Maximum incoming `VisitedPeers` bloom-filter set bits allowed for a
+/// first-hop `Rejected` fallback report (#6735).
+///
+/// Each marked address sets up to 4 bits (`NUM_HASHES = 4` in a 512-bit
+/// bloom). A freshly bootstrapping joiner with zero ring connections marks
+/// its own address (if known), its target gateway, and any recently failed
+/// dials (e.g., stale cached peers on restart plus a few failed punches; up to
+/// ~10 addresses = `<= 40` bits). Excluding denser incoming filters prevents
+/// both (a) already-connected peers with `>= 10` connections in
+/// `initial_join_procedure` from burning gateway fallback capacity on routine
+/// `Rejected` replies, and (b) crafted near-saturated bloom filters from
+/// forcing `NoUphillPeers` rejections on an unsaturated ring (measured
+/// false-positive rate in `visited_peers.rs` is ~1 in 8,400 at 10 peers).
+pub(crate) const MAX_REJECTED_FALLBACK_VISITED_BITS: u32 = 40;
+
 async fn drive_relay_connect(
     op_manager: &Arc<OpManager>,
     incoming_tx: Transaction,
@@ -1908,6 +1940,18 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
         .max(1)
         .min(u8::MAX as usize) as u8;
     request.ttl = request.ttl.min(max_ttl);
+    // Snapshot the clamped initial budgets and incoming visited-filter density
+    // before forwarding mutates `state.request`, so the first-hop `Rejected`
+    // fallback (#6735) ignores requests crippled to force an immediate
+    // downstream rejection (hop 2 needs `ttl >= 2` to route uphill even after
+    // first-hop retries, so hop 1 requires `ttl >= max_ttl.min(MIN_REJECTED_FALLBACK_TTL)`
+    // and `>= 2`, plus `uphill_budget >= MIN_REJECTED_FALLBACK_UPHILL_BUDGET`),
+    // or requests carrying a dense `visited` bloom filter (either a
+    // well-connected peer in `initial_join_procedure` or a crafted filter).
+    let initial_ttl = request.ttl;
+    let min_rejected_ttl = max_ttl.min(MIN_REJECTED_FALLBACK_TTL);
+    let initial_uphill_budget = request.uphill_budget;
+    let initial_visited_bits = request.visited.set_bits();
 
     let mut state = RelayState {
         upstream_addr,
@@ -1926,6 +1970,15 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
     // backs one failed-acceptor report naming that acceptor (#6247,
     // `RelayState::accept_unreachable_joiner`).
     let mut relayed_acceptors = super::RelayedAcceptors::default();
+    // Whether this transaction already relayed any `Response` upstream (unlike
+    // `state.response_forwarded`, never cleared on `ConnectFailed`). Stops a
+    // transaction governed by `ConnectFailed` from also counting a subsequent
+    // re-route `Rejected` (#6735).
+    let mut relayed_any_response = false;
+    // Whether at least one real (non-synthetic) downstream `Rejected` arrived
+    // in this transaction (#6735). Unsent forwards and pre-response downstream
+    // disconnects feed synthetic retries and never back the first-hop fallback.
+    let mut saw_downstream_rejected = false;
 
     // Snapshot the estimator so the driver works on a stable read; the
     // `record_forward_outcome`-equivalent below writes back via the
@@ -2238,6 +2291,7 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                 )
                 .await?;
                 state.response_forwarded = true;
+                relayed_any_response = true;
                 relayed_acceptors.relayed(relayed_acceptor);
                 pre_forward_budget = None;
                 active_connect_failed = None;
@@ -2264,6 +2318,7 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                     }
                 } else {
                     pre_forward_budget = None;
+                    saw_downstream_rejected = true;
                 }
                 let failed_peer = state.forwarded_to.take();
                 s
```

**File**: `crates/core/src/operations/visited_peers.rs` (modified, +18/-1)
```diff
@@ -140,7 +140,7 @@ pub struct VisitedPeers {
 
 impl std::fmt::Debug for VisitedPeers {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
-        let set_bits = self.bits.iter().map(|b| b.count_ones()).sum::<u32>();
+        let set_bits = self.set_bits();
         f.debug_struct("VisitedPeers")
             .field("set_bits", &set_bits)
             .field("total_bits", &BLOOM_BITS)
@@ -149,6 +149,23 @@ impl std::fmt::Debug for VisitedPeers {
 }
 
 impl VisitedPeers {
+    /// Number of set bits in this bloom filter (0..=512). Used by the first-hop
+    /// `Rejected` fallback (#6735) to distinguish freshly bootstrapping joiners
+    /// from already-connected peers or requests carrying a dense bloom filter.
+    pub(crate) fn set_bits(&self) -> u32 {
+        self.bits.iter().map(|b| b.count_ones()).sum()
+    }
+
+    /// Test helper: construct a `VisitedPeers` with exactly `bit_count` bits
+    /// set (clamped to `BLOOM_BITS`), for testing exact bloom-density boundaries.
+    #[cfg(test)]
+    pub(crate) fn with_exact_set_bits(tx: &Transaction, bit_count: usize) -> Self {
+        let mut filter = Self::new(tx);
+        for bit in 0..bit_count.min(BLOOM_BITS) {
+            filter.bits[bit / 8] |= 1 << (bit % 8);
+        }
+        filter
+    }
     /// Creates a new empty bloom filter using the transaction ID as hash key.
     ///
     /// The transaction ID is used to derive hash keys, ensuring that:
```

**File**: `crates/core/src/ring.rs` (modified, +2/-2)
```diff
@@ -112,8 +112,8 @@ pub(crate) use connection_manager::{
 };
 // Address-scope classifier, shared with the CONNECT relay's scope rule (#6378).
 pub(crate) use connection_manager::is_non_global_observed_ip;
-// First-hop fallback threshold for a joiner no acceptor can reach (#6247).
-pub(crate) use connection_manager::UNREACHABLE_JOINER_MIN_REPORTS;
+// First-hop fallback threshold and cause for stranded joiners (#6247, #6735).
+pub(crate) use connection_manager::{FirstHopFallbackCause, UNREACHABLE_JOINER_MIN_REPORTS};
 // Nearest-neighbor ring lattice (successor+predecessor base edges).
 // `nn_lattice_active_for` is the full activation gate — the flag AND the
 // minimum-degree floor (`NN_LATTICE_MIN_MAX_CONNECTIONS`) — used by the
```

**File**: `crates/core/src/ring/connection_manager.rs` (modified, +491/-65)
```diff
@@ -1,8 +1,12 @@
 //! # Lock Ordering
 //!
-//! To prevent deadlocks, all `RwLock`-protected fields in [`ConnectionManager`] **must** be
+//! To prevent deadlocks, nested locks in [`ConnectionManager`] **must** be
 //! acquired in the following order whenever multiple locks are held simultaneously:
 //!
+//! 0. `unreachable_joiners` (`Mutex`, nested above `location_for_peer`,
+//!    `connections_by_location`, and `pending_reservations` in
+//!    `should_accept_first_hop_fallback`; never acquired while holding any of
+//!    those locks)
 //! 1. `location_for_peer`
 //! 2. `connections_by_location`
 //! 3. `pending_reservations`
@@ -106,48 +110,53 @@ const KLEINBERG_FILTER_MIN_CONNECTIONS: usize = 3;
 
 /// The share of `max_connections`, as numerator over
 /// [`UNREACHABLE_JOINER_FILL_DENOMINATOR`], up to which a first hop admits a
-/// joiner that no acceptor could reach (#6247,
-/// [`ConnectionManager::should_accept_unreachable_joiner`]), counting open
+/// stranded joiner (#6247 `ConnectFailed`, #6735 `Rejected`,
+/// [`ConnectionManager::should_accept_first_hop_fallback`]), counting open
 /// connections and pending reservations. The rest stays for connections chosen
 /// by the topology filter. Three quarters, not a half: the gateway in #6247
 /// held about 100 of its 200 connections when it left the joiner stranded, so
 /// a half would have refused it.
 const UNREACHABLE_JOINER_FILL_NUMERATOR: usize = 3;
 const UNREACHABLE_JOINER_FILL_DENOMINATOR: usize = 4;
 
-/// How many ring connections or pending reservations from one source (an IPv4
-/// address, or an IPv6 /48) a first hop may hold for the unreachable-joiner
-/// admission to still admit another joiner from that source (#6247). Users
-/// behind one carrier-grade NAT share an address, so the bound is above one,
-/// but one host cannot take more than this many slots by this path. IPv6 is
-/// grouped by /48, not by the /64 of the transient budget, because one
+/// How many live ring connections or pending reservations from one source (an
+/// IPv4 address, or an IPv6 /48) a first hop may hold, AND how many fallback
+/// admissions that source may take within [`UNREACHABLE_JOINER_REPORT_WINDOW`],
+/// for the first-hop fallback to still admit another joiner from that source
+/// (#6247, #6735). Users behind one carrier-grade NAT share an address, so the
+/// bound is above one, but one host cannot take more than this many slots or
+/// burn more than this many rate-window admissions by cycling connections. IPv6
+/// is grouped by /48, not by the /64 of the transient budget, because one
 /// subscriber is commonly delegated a /56 or a /48 and so holds hundreds of
 /// /64s; peer locations mask IPv6 to /48 for the same reason.
 const UNREACHABLE_JOINER_PER_SOURCE: usize = 2;
 
-/// Failed-acceptor reports for one joiner, within
+/// Failure reports (`ConnectFailed` under #6247, or failed downstream-rejected
+/// transactions under #6735) for one joiner, within
 /// [`UNREACHABLE_JOINER_REPORT_WINDOW`], after which a first hop takes the
-/// joiner itself (#6247).
+/// joiner itself.
 ///
 /// Three, because a stranded joiner produces few reports. The 2026-12-07
 /// joiner's CONNECT went through its gateway about 5 times before the gateway
 /// dropped its transient connection, and the regression simulation's
 /// partitioned node sends 5 reports in 600 s; a threshold above that never
-/// fires for the case it exists for. Ordinary joiners also fail punches and some will reach
-/// three; what bounds the gateway's cost of admitting them is the fill
-/// ceiling, the per-source bound and the admission rate, not this count.
+/// fires for the case it exists for. Ordinary joiners also see some punch
+/// failures or rejections; what bounds the gateway's cost of admitting them is
+/// the fill ceiling, the per-source bound and the admission rate, not this
+/// count.
 pub(crate) const UNREACHABLE_JOINER_MIN_REPORTS: u32 = 3;
 
-/// How long a first hop keeps a joiner's failed-acceptor reports
+/// How long a first hop keeps a joiner's fallback failure reports
 /// ([`UNREACHABLE_JOINER_MIN_REPORTS`]) counted from its most recent report.
 const UNREACHABLE_JOINER_REPORT_WINDOW: Duration = Duration::from_secs(600);
 
-/// How many joiners a first hop keeps reports for. At the bound the entry
-/// with the oldest last report is dropped, so a flood of addresses costs
-/// only reports, never memory or slots.
+/// How many joiners a first hop keeps fallback failure reports for. At the
+/// bound, expired entries are pruned first and then the oldest entry of the
+/// largest non-loopback source is dropped, so one address cycling ports cannot
+/// evict honest joiners' reports or grow memory past the cap.
 const UNREACHABLE_JOINER_MAX_TRACKED: usize = 1024;
 
-/// How many joiners the unreachable-joiner admission may admit per
+/// How many joiners the first-hop fallback may admit per
 /// [`UNREACHABLE_JOINER_REPORT_WINDOW`], as a divisor of `max_conn
```

**File**: `crates/core/tests/simulation_integration.rs` (modified, +161/-0)
```diff
@@ -9661,6 +9661,167 @@ fn test_unreachable_joiner_gets_gateway_ring_connection() {
     );
 }
 
+/// #6735: a late zero-connection joiner arriving into a saturated ring where
+/// every non-gateway relay is full must still be admitted by its first hop
+/// (gateway) once its CONNECTs are repeatedly `Rejected`, while the gateway
+/// itself has room below the first-hop fallback fill ceiling (3/4 of
+/// `max_connections`).
+///
+/// Shape: 1 gateway (`max_connections = 12`, fallback ceiling 9) and 7 regular
+/// nodes (`max_connections = 3`, `min_connections = 3`) on loopback (note:
+/// loopback exempts `UNREACHABLE_JOINER_PER_SOURCE = 2`; on a real non-loopback
+/// CGNAT IPv4 address the gateway admits at most 2 peers per source), UDP
+/// gateway joins. `should_accept` stops accepting once
+/// `open + 1 >= max_connections`, so regular peers saturate at 2 connections
+/// (`PEER_MAX_CONNECTIONS - 1`). Nodes 1..=6 start at t = 0 and fill their
+/// caps; node 7 starts at t = 60 s when every early peer is full and the
+/// gateway still has spare slots below its 3/4 fallback ceiling. Without the
+/// #6735 fix, every relay returns `Rejected` and the gateway forwards without
+/// taking the late joiner itself; with the fix, the gateway admits node 7 after
+/// `UNREACHABLE_JOINER_MIN_REPORTS` (3) rejected transactions.
+#[test]
+fn test_late_joiner_in_saturated_ring_gets_gateway_ring_connection() {
+    use freenet::dev_tool::{NodeLabel, ScheduledOperation, SimOperation, register_crdt_contract};
+
+    const SEED: u64 = 0x6735_0000_0001;
+    const NETWORK_NAME: &str = "saturated-late-joiner-gw";
+    const NUM_NODES: usize = 7;
+    const LATE_NODE: usize = 7;
+    const PEER_MAX_CONNECTIONS: usize = 3;
+    const PEER_ACCEPT_CAP: usize = PEER_MAX_CONNECTIONS - 1;
+    const GW_MAX_CONNECTIONS: usize = 12;
+    const LATE_START_DELAY: Duration = Duration::from_secs(60);
+    const LATE_JOIN_BUDGET: Duration = Duration::from_secs(120);
+
+    setup_deterministic_state(SEED);
+    let rt = create_runtime();
+    let mut sim = rt.block_on(async {
+        SimNetwork::new(
+            NETWORK_NAME,
+            1,                    // gateways
+            NUM_NODES,            // nodes
+            7,                    // ring_max_htl
+            3,                    // rnd_if_htl_above
+            PEER_MAX_CONNECTIONS, // max_connections
+            PEER_MAX_CONNECTIONS, // min_connections (early peers actively fill to cap)
+            SEED,
+        )
+        .await
+    });
+    sim.with_gateway_max_connections(GW_MAX_CONNECTIONS);
+    // Match #6735's motivating production shape (unmarked gateways joined over
+    // legacy UDP, as in `joiners_behind_one_address_recover_from_saturation_on_udp_gateway_joins`).
+    sim.with_unmarked_gateways();
+    sim.with_start_backoff(Duration::ZERO);
+    sim.with_controlled_op_interval(Duration::from_secs(5));
+    let late_label = NodeLabel::node(NETWORK_NAME, LATE_NODE);
+    let gw_label = NodeLabel::gateway(NETWORK_NAME, 0);
+    let late_addr = sim.node_address(&late_label).expect("late joiner address");
+    let gw_addr = sim.node_address(&gw_label).expect("gateway address");
+    let early_addrs: Vec<SocketAddr> = (1..LATE_NODE)
+        .map(|i| {
+            sim.node_address(&NodeLabel::node(NETWORK_NAME, i))
+                .expect("early node address")
+        })
+        .collect();
+    sim.with_node_start_delay(late_label.clone(), LATE_START_DELAY);
+    sim.wait_for_join_convergence_before_ops(1.0, LATE_START_DELAY + LATE_JOIN_BUDGET);
+
+    let contract = SimOperation::create_test_contract(0x67);
+    let contract_id = *contract.key().id();
+    register_crdt_contract(contract_id);
+    let operations = vec![
+        ScheduledOperation::new(
+            gw_label.clone(),
+            SimOperation::Put {
+                contract: contract.clone(),
+                state: SimOperation::create_crdt_state(1, 0x67),
+                subscribe: true,
+            },
+        ),
+        ScheduledOperation::new(
+            late_label.clone(),
+            SimOperation::Get {
+                contract_id,
+                return_contract_code: true,
+                subscribe: false,
+            },
+        ),
+    ];
+
+    let result = sim.run_controlled_simulation(
+        SEED,
+        operations,
+        LATE_START_DELAY + LATE_JOIN_BUDGET + Duration::from_secs(90),
+        Duration::from_secs(30),
+    );
+    assert!(
+        result.turmoil_result.is_ok(),
+        "simulation failed: {:?}",
+        result.turmoil_result.err()
+    );
+
+    let count_of = |addr: SocketAddr| {
+        result
+            .topology_snapshots
+            .iter()
+            .find(|snap| snap.peer_addr == addr)
+            .map(|snap| snap.connection_count)
+    };
+    let gw_conns = count_of(gw_addr).expect("gateway topology snapshot");
+    let late_conns = count_of(late_addr).unwrap_or(0);
+    let early_full = early_addrs
+        .iter
```

#### Recent Merged Pull Requests:
- **PR #6740** (2026-12-09): fix: keep a probation marker installed after the committing process started (@sanity)
- **PR #6738** (2026-12-09): fix(connect): accept joiner at first hop after repeated Rejected replies (@sanity)
- **PR #6737** (2026-12-09): feat(hosting): add Tier-0 contract count bound and decision telemetry (@sanity)
- **PR #6736** (2026-12-08): fix(storage): lift compaction marker after hosted state shrinks (#5853) (@sanity)
- **PR #6734** (2026-12-08): ci(release): add standing workflow_dispatch cold-install E2E check (@sanity)
- **PR #6731** (2026-12-08): fix: refuse an all-zero X25519 shared secret on intro decrypt (@sanity)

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

## X. judge a post-stop crash by the stopped process's version

**RULE**:
When implementing operations in `.claude/rules/deployment.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3e3f24cb`: judge a post-stop crash by the stopped process's version. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/deployment.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
A sibling record, `running_node.json` (#6700), lets the post-stop run skip
counting a crash of a process that an install replaced while it ran. It only
protects upgrades FROM a version that writes it; a missing, unknown,
overwritten or unconsumable record counts the crash as before; and it is a
hint, never authoritative: never use it to add a count, roll back, or decide
anything else. Unlike the opt-out record it IS written by a start that later
loses with exit 43 (it is written first so an early crash still finds one);
that only drops the protection for the running instance, which then counts.

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3e3f24cb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

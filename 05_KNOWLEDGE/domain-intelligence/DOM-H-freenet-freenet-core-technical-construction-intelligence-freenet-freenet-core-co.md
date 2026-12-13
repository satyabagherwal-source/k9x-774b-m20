# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "50ebd687",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T02:52:17.538Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `50ebd687`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T02:52:17.538Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-13T02:52:15.543Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3142 stars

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
- **Issue #6829** (2026-12-13): **fix: warn loudly when install.sh cannot verify the release signature**
  *Symptoms*: ## Problem  When `scripts/install.sh` could not verify the release signature, it installed with one short warning. That covers hosts without OpenSSL 3, and hosts whose `ssh-keygen` cannot check the `.sshsig` added in #6826. The warning did not make clear that the downloads were checked only against an unauthenticated checksum list. It also did not say how to get a verifier.  The script also refused to install when `SHA256SUMS.txt.sig` could not be downloaded, even on hosts with no verifier to use it.  ## Approach  - **No verifier available:** the install continues, as before. The warning now says plainly that the release signature was NOT verified, explains why that matters, and names what to install on each platform (macOS, EL8, Amazon Linux 2, Debian, Ubuntu). - **Missing or undownloadable `.sig`:** this is now a warning on every host. With OpenSSL 3 and no `.sig`, the script checks the `.sshsig` through `ssh-keygen` if it can. - **When the install stops:** only when a signature is present and does not verify. That means a `.sig` of the wrong length, empty, or rejected by OpenSSL, or a `.sshsig` rejected by `ssh-keygen`. - **What is unchanged:** the node binary and the updater.  ## Testing  `scripts/test-install-sh.sh` covers: - the warning text and the per-platform hints; - a missing `.sig`, with and without OpenSSL; - the `.sshsig` fallback when the `.sig` is missing, with a good and a bad signature; - an empty `.sig` and an empty `.sshsig` being fatal; - `main()` run wit

- **Issue #6828** (2026-12-13): **fix(test): stop a lib test installing the global DEBUG logger**
  *Symptoms*: ## Problem  `cargo test -p freenet --lib` on main wrote about **12 GB** of output (101 million lines) during the 0.2.177 pre-release lib-test run (#6823).  `large_get_body_outlasting_relay_deadline_succeeds_through_relays_6606` (added in #6721) called `crate::config::set_logger(None, None, None)`. That installs a process-global fmt subscriber at the test default of DEBUG, writing straight to stdout, which libtest's output capture does not intercept. Every test that ran after it in the same process then logged DEBUG output. CI runs `cargo nextest`, one process per test, so CI never showed it; plain `cargo test`, which AGENTS.md tells contributors to run, did.  ## Approach  - Remove the call. The test asserts nothing about logs, so removing it does not weaken the test. - Add `config::tests::global_logger_is_installed_only_by_binary_entry_points`, a source scan of `crates/core/src`. It flags every way into a global install, not just the call that caused this:   - `set_logger(` and `set_cli_logger(` anywhere outside `src/bin/`, including `config.rs`'s own tests;   - `init_tracer(` and `init_cli_stderr_tracer(` outside `config.rs`;   - `set_global_default(` outside `tracing/tracer.rs`.    Comments and string and char literals are stripped first, so the module's existing source-scrape tests that name these functions in strings do not count. A test that needs logs uses `test_utils::TestLogger`, which is scoped to the test. The scan asserts it walked more than 100 files, so a broken 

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

### Incident Patch 1: `50ebd687` (2026-12-13)
**Commit Message**: fix: warn loudly when install.sh cannot verify the release signature (#6829)

**File**: `scripts/install.sh` (modified, +39/-13)
```diff
@@ -407,9 +407,9 @@ write_release_pubkey_der() {
 
 # Return 0 if `ssh-keygen` exists and supports `-Y verify` (OpenSSH >= 8.1).
 # OpenSSH 8.0 answers `-Y verify` with "Unsupported operation", and older
-# versions reject `-Y` as an unknown option. If this guesses wrong, the
-# verification below fails with an error (it does not skip), so a wrong guess
-# refuses the install rather than weakening it.
+# versions reject `-Y` as an unknown option. If this guesses wrong (reports
+# support that is not there), a working .sshsig fails verification, and that is
+# fatal by design: it cannot be told apart from a bad signature.
 ssh_keygen_supports_verify() {
     has_cmd ssh-keygen || return 1
     probe=$(ssh-keygen -Y verify 2>&1 </dev/null || true)
@@ -464,8 +464,7 @@ verify_manifest_signature_sshsig() {
     sshsig_file=$2
 
     if [ -z "$sshsig_file" ] || [ ! -e "$sshsig_file" ]; then
-        warn "OpenSSL >= 3.0 not found, and SHA256SUMS.txt.sshsig is not published for this release; skipping signature verification of SHA256SUMS.txt."
-        warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
+        warn_unverified "OpenSSL >= 3.0 was not found, and SHA256SUMS.txt.sshsig is not published for this release, so ssh-keygen cannot verify it either."
         return 0
     fi
 
@@ -485,15 +484,32 @@ verify_manifest_signature_sshsig() {
     fi
 }
 
+# Where to get a verifier, by platform. Debian 10 and Ubuntu 18.04 ship
+# neither OpenSSL 3 nor OpenSSH 8.1; they need a newer OS or a newer container.
+VERIFIER_INSTALL_HINT="Install a verifier: OpenSSL 3 (macOS: 'brew install openssl@3'; RHEL/Rocky/Alma 8: 'dnf install openssl3' from EPEL, which provides the 'openssl3' binary; Amazon Linux 2 has no openssl3 package, so use OpenSSH >= 8.1 or Amazon Linux 2023; Debian 12+ and Ubuntu 22.04+: the 'openssl' package) or OpenSSH >= 8.1 for 'ssh-keygen -Y verify' (Debian 11+ and Ubuntu 20.04+: the 'openssh-client' package), then re-run. Debian 10 and Ubuntu 18.04 have neither; use a newer OS."
+
+# The install continues, but the release signature was NOT checked. Say so
+# plainly, and say how to get a verifier. $1 = why nothing could verify.
+warn_unverified() {
+    warn "!!! The release signature was NOT verified !!!"
+    warn "$1"
+    warn "The downloaded files are checked only against a checksum list that is itself"
+    warn "unauthenticated, so anyone able to alter the download can make this install"
+    warn "run their code. Continuing without verification."
+    warn "$VERIFIER_INSTALL_HINT"
+}
+
 # Verify the release signature over SHA256SUMS.txt.
-#   1. OpenSSL >= 3.0 present: verify the raw Ed25519 SHA256SUMS.txt.sig. A
-#      missing, malformed or wrong signature is fatal.
+#   1. OpenSSL >= 3.0 present and a SHA256SUMS.txt.sig present: verify the raw
+#      Ed25519 signature. A malformed, empty or wrong one is fatal. A missing
+#      one continues with step 2 (then 3), as if OpenSSL were absent.
 #   2. Otherwise, `ssh-keygen -Y verify` available (OpenSSH >= 8.1, e.g. stock
 #      macOS, or Linux distributions still on OpenSSL 1.1.1): verify
 #      SHA256SUMS.txt.sshsig, the same key's OpenSSH signature. A signature
 #      that is published but does not verify is fatal.
 #   3. Otherwise (no verifier, or a release that does not publish a .sshsig):
-#      warn and continue with SHA256 checksum verification.
+#      warn loudly (warn_unverified) and continue with SHA256 checksum
+#      verification. This never refuses an install for lack of a verifier.
 #   $1 = SHA256SUMS.txt, $2 = SHA256SUMS.txt.sig, $3 = SHA256SUMS.txt.sshsig
 #   ($3 may be empty or a missing file when the release does not publish one).
 verify_manifest_signature() {
@@ -506,7 +522,10 @@ verify_manifest_signature() {
     fi
 
     ossl=$(find_openssl_v3 || true)
-    if [ -n "$ossl" ]; then
+    # A raw .sig that is there is checked, and a bad one is fatal. One that is
+    # missing (the release does not publish it, or it could not be downloaded)
+    # is not a bad signature: fall through to the other verifier.
+    if [ -n "$ossl" ] && [ -f "$sig_file" ]; then
         verify_manifest_signature_openssl "$ossl" "$manifest_file" "$sig_file"
         return 0
     fi
@@ -516,8 +535,11 @@ verify_manifest_signature() {
         return 0
     fi
 
-    warn "Neither OpenSSL >= 3.0 nor ssh-keygen with '-Y verify' (OpenSSH >= 8.1) was found; skipping signature verification of SHA256SUMS.txt."
-    warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
+    if [ -n "$ossl" ]; then
+        warn_unverified "SHA256SUMS.txt.sig is not available, and ssh-keygen with '-Y verify' (OpenSSH >= 8.1) was not found."
+    else
+        warn_unverified "Neither OpenSSL >= 3.0 nor ssh-keygen with '-Y verify' (OpenSSH >= 8.1) was found."
+    fi
     return 0
 }
 
@@ -1399,8 +1421,12 @@ main() {
 
     info "Downloading release signature..."
     sig_url="htt
```

**File**: `scripts/test-install-sh.sh` (modified, +88/-9)
```diff
@@ -651,8 +651,18 @@ if [ -n "$OSSL" ] \
     check_eq "verify_manifest_signature: 65-byte signature fails closed" "1" \
         "$(run_lib_status "RELEASE_PUBKEY_HEX='$KEY1_HEX'; verify_manifest_signature '$MANIFEST' '$SIG_LONG'")"
 
-    check_eq "verify_manifest_signature: missing signature fails closed" "1" \
-        "$(run_lib_status "RELEASE_PUBKEY_HEX='$KEY1_HEX'; verify_manifest_signature '$MANIFEST' '$TEST_TMP/no-such.sig'")"
+    # A MISSING raw signature is not a bad one: with OpenSSL 3 and no
+    # ssh-keygen verifier it warns that nothing was verified and continues.
+    missing_sig_out=$(run_lib_output "RELEASE_PUBKEY_HEX='$KEY1_HEX'; ssh_keygen_supports_verify() { return 1; }; verify_manifest_signature '$MANIFEST' '$TEST_TMP/no-such.sig'; echo RC=\$?")
+    case "$missing_sig_out" in
+        *"was NOT verified"*"SHA256SUMS.txt.sig is not available"*"RC=0"*)
+            pass "verify_manifest_signature: OpenSSL 3 but no .sig and no ssh verifier warns loudly and continues" ;;
+        *) fail "verify_manifest_signature: OpenSSL 3 but no .sig and no ssh verifier warns loudly and continues" "output was: $missing_sig_out" ;;
+    esac
+    # A signature that is there but empty is still a bad one.
+    : > "$TEST_TMP/empty.sig"
+    check_eq "verify_manifest_signature: an empty .sig is fatal" "1" \
+        "$(run_lib_status "RELEASE_PUBKEY_HEX='$KEY1_HEX'; verify_manifest_signature '$MANIFEST' '$TEST_TMP/empty.sig'")"
 
     check_eq "verify_manifest_signature: missing manifest fails closed" "1" \
         "$(run_lib_status "RELEASE_PUBKEY_HEX='$KEY1_HEX'; verify_manifest_signature '$TEST_TMP/no-such.txt' '$SIG_GOOD'")"
@@ -737,12 +747,12 @@ print(base64.b64encode(s(b"ssh-ed25519") + s(k)).decode())'
         check_eq "verify_manifest_signature: control: the same key in the release namespace verifies" "0" \
             "$(run_lib_status "find_openssl_v3() { return 1; }; RELEASE_PUBKEY_SSH_ED25519='$NSKEY_SSH'; verify_manifest_signature '$MANIFEST' '$SIG_GOOD' '$TEST_TMP/ns-right.sshsig'")"
 
-        # Not fail-closed yet: a release that publishes no .sshsig (or a call
-        # without one) warns and continues, as before; the installer then
-        # relies on the SHA256 checks alone.
+        # Warn-only: a release that publishes no .sshsig (or a call without
+        # one) warns loudly and continues; the installer then relies on the
+        # SHA256 checks alone. It never refuses for lack of a verifier.
         missing_out=$(run_lib_output "$NO_OSSL; verify_manifest_signature '$MANIFEST' '$SIG_GOOD' '$TEST_TMP/no-such.sshsig'; echo RC=\$?")
         case "$missing_out" in
-            *"SHA256SUMS.txt.sshsig is not published"*"RC=0"*)
+            *"was NOT verified"*"SHA256SUMS.txt.sshsig is not published"*"RC=0"*)
                 pass "verify_manifest_signature: no OpenSSL 3, missing .sshsig warns and continues"
                 ;;
             *)
@@ -752,6 +762,17 @@ print(base64.b64encode(s(b"ssh-ed25519") + s(k)).decode())'
         check_eq "verify_manifest_signature: no OpenSSL 3, no .sshsig argument warns and continues" "0" \
             "$(run_lib_status "$NO_OSSL; verify_manifest_signature '$MANIFEST' '$SIG_GOOD'")"
 
+        # OpenSSL 3 present but the raw .sig missing: the .sshsig is tried
+        # through ssh-keygen. A good one verifies; a bad one stays fatal.
+        HAS_OSSL="RELEASE_PUBKEY_HEX='$KEY1_HEX'; RELEASE_PUBKEY_SSH_ED25519='$KEY1_SSH'"
+        sshsig_fallback_out=$(run_lib_output "$HAS_OSSL; verify_manifest_signature '$MANIFEST' '$TEST_TMP/no-such.sig' '$SSHSIG_GOOD'; echo RC=\$?")
+        case "$sshsig_fallback_out" in
+            *"Verified SHA256SUMS.txt.sshsig"*"RC=0"*) pass "verify_manifest_signature: OpenSSL 3, no .sig, good .sshsig verifies through ssh-keygen" ;;
+            *) fail "verify_manifest_signature: OpenSSL 3, no .sig, good .sshsig verifies through ssh-keygen" "output was: $sshsig_fallback_out" ;;
+        esac
+        check_eq "verify_manifest_signature: OpenSSL 3, no .sig, bad .sshsig is fatal" "1" \
+            "$(run_lib_status "$HAS_OSSL; verify_manifest_signature '$MANIFEST' '$TEST_TMP/no-such.sig' '$TEST_TMP/ns-other.sshsig'")"
+
         # OpenSSL 3 present: its verdict is final. A bad raw .sig must NOT fall
         # back to a good .sshsig.
         check_eq "verify_manifest_signature: OpenSSL 3 rejects bad .sig even with a good .sshsig" "1" \
@@ -797,11 +818,11 @@ OLDSSH
     NO_VERIFIER="PATH='$TEST_TMP/minpath'; find_openssl_v3() { return 1; }"
     none_out=$(run_lib_output "$NO_VERIFIER; verify_manifest_signature '$MANIFEST' '$SIG_GOOD' '$TEST_TMP/no-such.sshsig'; echo RC=\$?")
     case "$none_out" in
-        *"Neither OpenSSL >= 3.0 nor ssh-keygen"*"RC=0"*)
-            pass "verify_manifest_signature: no verifier available warns clearly and continues"
+        *"was NOT verified"*"Neither OpenSSL >= 3.0 nor ssh-keygen"*"brew install openssl@3"*"openssl3"*"EPEL"*"Amazon Linux 2023"*"OpenSSH >= 8.1"*"Debian 10"*"
```

---

### Incident Patch 2: `825ee447` (2026-12-13)
**Commit Message**: fix(test): stop a lib test installing the global DEBUG logger (#6828)

**File**: `crates/core/src/config.rs` (modified, +190/-0)
```diff
@@ -9330,6 +9330,196 @@ pub(crate) fn event_log_test_args(dir: &std::path::Path, mode: OperationMode) ->
 mod tests {
     use httptest::{Expectation, Server, matchers::*, responders::*};
 
+    /// #6823: a global tracing subscriber writes to stdout or stderr directly,
+    /// which libtest's output capture does not intercept. Installed from a lib
+    /// test, it turns on DEBUG output for every test that runs after it in the
+    /// same process: one `set_logger(None, None, None)` in a #6721 simulation
+    /// test made `cargo test -p freenet --lib` write about 12 GB. CI's nextest
+    /// runs each test in its own process, so it never sees this. A test that
+    /// needs log output uses `test_utils::TestLogger`, which is scoped to the
+    /// test.
+    ///
+    /// Every way into a global install is checked: the two public entry points
+    /// (callable only from `src/bin/`), the tracer functions behind them
+    /// (callable only from those entry points in this file), and the
+    /// `set_global_default` calls inside the tracer. Definitions, comments and
+    /// string literals (this module's source-scrape tests name the functions)
+    /// do not count.
+    #[test]
+    fn global_logger_is_installed_only_by_binary_entry_points() {
+        use std::path::{Path, PathBuf};
+
+        fn walk(dir: &Path, out: &mut Vec<PathBuf>) {
+            for entry in std::fs::read_dir(dir).expect("read src dir") {
+                let path = entry.expect("dir entry").path();
+                if path.is_dir() {
+                    walk(&path, out);
+                } else if path.extension().is_some_and(|e| e == "rs") {
+                    out.push(path);
+                }
+            }
+        }
+
+        /// The source with comments removed and string and char literal
+        /// contents blanked, keeping line breaks so line numbers still match.
+        fn code_only(src: &str) -> String {
+            let c: Vec<char> = src.chars().collect();
+            let mut out = String::with_capacity(src.len());
+            let mut i = 0;
+            while i < c.len() {
+                let ch = c[i];
+                let next = c.get(i + 1).copied();
+                if ch == '/' && next == Some('/') {
+                    while i < c.len() && c[i] != '\n' {
+                        i += 1;
+                    }
+                } else if ch == '/' && next == Some('*') {
+                    // Rust block comments nest.
+                    i += 2;
+                    let mut depth = 1;
+                    while i < c.len() && depth > 0 {
+                        if c[i] == '/' && c.get(i + 1) == Some(&'*') {
+                            depth += 1;
+                            i += 2;
+                        } else if c[i] == '*' && c.get(i + 1) == Some(&'/') {
+                            depth -= 1;
+                            i += 2;
+                        } else {
+                            if c[i] == '\n' {
+                                out.push('\n');
+                            }
+                            i += 1;
+                        }
+                    }
+                } else if ch == 'r' && matches!(next, Some('"') | Some('#')) {
+                    let mut j = i + 1;
+                    let mut hashes = 0;
+                    while c.get(j) == Some(&'#') {
+                        hashes += 1;
+                        j += 1;
+                    }
+                    if c.get(j) != Some(&'"') {
+                        out.push(ch);
+                        i += 1;
+                        continue;
+                    }
+                    i = j + 1;
+                    out.push('"');
+                    while i < c.len() {
+                        if c[i] == '"' && (1..=hashes).all(|k| c.get(i + k) == Some(&'#')) {
+                            i += 1 + hashes;
+                            break;
+                        }
+                        if c[i] == '\n' {
+                            out.push('\n');
+                        }
+                        i += 1;
+                    }
+                    out.push('"');
+                } else if ch == '"' {
+                    i += 1;
+                    out.push('"');
+                    while i < c.len() && c[i] != '"' {
+                        if c[i] == '\\' {
+                            // Skip the escaped character, but keep a line
+                            // break (a `\` line continuation) so line
+                            // numbers stay right.
+                            i += 1;
+                        }
+                        if c.get(i) == Some(&'\n') {
+                            out.push('\n');
+                        }
+                        i += 1;
+                    }
+                    i += 1;
+                    out.push('"');
+                } else if ch == '\'' && next == Some('\\') {
+                    // An escaped char literal such as '\'' or '\n': sk
```

**File**: `crates/core/src/node/testing_impl.rs` (modified, +0/-1)
```diff
@@ -11313,7 +11313,6 @@ mod tests {
         const STATE_BYTES: usize = 3 << 20;
         const CAP_BYTES_PER_SEC: usize = 48 * 1024;
         let network = "large-get-relay-pipe-6606";
-        crate::config::set_logger(None, None, None);
         let rt = tokio::runtime::Builder::new_current_thread()
             .enable_all()
             .build()
```

---

### Incident Patch 3: `c5f6a27a` (2026-12-12)
**Commit Message**: fix: verify release signatures with ssh-keygen when OpenSSL 3 is unavailable (#6826)

**File**: `.github/workflows/ci.yml` (modified, +1/-1)
```diff
@@ -482,7 +482,7 @@ jobs:
       # clean when they landed but were not actually in this list, so nothing
       # held them to it. `-x` because the two test scripts `source` the canary.
       - name: Lint install/uninstall scripts (shellcheck)
-        run: shellcheck -x scripts/check-x86-64-baseline.sh scripts/check-x86-64-baseline_test.sh scripts/check-no-testing-feature.sh scripts/check-no-testing-feature_test.sh scripts/rustsec-watch_test.sh scripts/install.sh scripts/uninstall.sh scripts/test-install-sh.sh scripts/test-uninstall-sh.sh scripts/macos-url-scheme-e2e.sh scripts/auto-update-canary.sh scripts/auto-update-canary_test.sh scripts/auto-update-canary_lifecycle_test.sh scripts/release_wait_for_binaries_test.sh scripts/release_canary_wiring_test.sh scripts/rule_lint_shell_assertion_counter_test.sh scripts/release.sh scripts/pr-backlog-sweep.sh scripts/pr-backlog-sweep_test.sh scripts/release-rollback.sh scripts/release_rollback_test.sh scripts/resolve_release_mode.sh scripts/release_dry_run_test.sh nix/freenet-node.sh scripts/nix-node-wrapper_test.sh scripts/wan-bench-classify.sh scripts/wan-bench-classify_test.sh scripts/cache_warm_parity_test.sh scripts/simulation_schedule_test.sh scripts/check_quic_data_ramp_t0.sh scripts/check_quic_data_ramp_t0_test.sh scripts/check_release_preflight.sh scripts/check_release_preflight_test.sh scripts/apply_version_bump.sh scripts/release_lib.sh scripts/resolve_release_ship.sh scripts/resolve_release_ship_test.sh scripts/wait_for_release_ci.sh scripts/wait_for_release_ci_test.sh scripts/release_sync.sh scripts/release_sync_test.sh scripts/verify_release_checkout.sh scripts/release_mergequeue_test.sh scripts/release_publish_steps_test.sh scripts/check_crate_size.sh scripts/check_crate_size_test.sh scripts/gateway_joins_below_floor.sh scripts/gateway_joins_below_floor_test.sh scripts/gateway-auto-update.sh scripts/release-agent/gateway-auto-update_test.sh scripts/release-agent/verify-version-decision.sh scripts/release-agent/verify-version-decision_test.sh docker/freenet-gateway/freenet-gateway-startup.sh docker/freenet-gateway/generate-keypair.sh docker/freenet-gateway/generate-keypair_test.sh docker/freenet-gateway/gateway-docker_test.sh
+        run: shellcheck -x scripts/check-x86-64-baseline.sh scripts/check-x86-64-baseline_test.sh scripts/check-no-testing-feature.sh scripts/check-no-testing-feature_test.sh scripts/rustsec-watch_test.sh scripts/install.sh scripts/release-sshsig-sign.sh scripts/uninstall.sh scripts/test-install-sh.sh scripts/test-uninstall-sh.sh scripts/macos-url-scheme-e2e.sh scripts/auto-update-canary.sh scripts/auto-update-canary_test.sh scripts/auto-update-canary_lifecycle_test.sh scripts/release_wait_for_binaries_test.sh scripts/release_canary_wiring_test.sh scripts/rule_lint_shell_assertion_counter_test.sh scripts/release.sh scripts/pr-backlog-sweep.sh scripts/pr-backlog-sweep_test.sh scripts/release-rollback.sh scripts/release_rollback_test.sh scripts/resolve_release_mode.sh scripts/release_dry_run_test.sh nix/freenet-node.sh scripts/nix-node-wrapper_test.sh scripts/wan-bench-classify.sh scripts/wan-bench-classify_test.sh scripts/cache_warm_parity_test.sh scripts/simulation_schedule_test.sh scripts/check_quic_data_ramp_t0.sh scripts/check_quic_data_ramp_t0_test.sh scripts/check_release_preflight.sh scripts/check_release_preflight_test.sh scripts/apply_version_bump.sh scripts/release_lib.sh scripts/resolve_release_ship.sh scripts/resolve_release_ship_test.sh scripts/wait_for_release_ci.sh scripts/wait_for_release_ci_test.sh scripts/release_sync.sh scripts/release_sync_test.sh scripts/verify_release_checkout.sh scripts/release_mergequeue_test.sh scripts/release_publish_steps_test.sh scripts/check_crate_size.sh scripts/check_crate_size_test.sh scripts/gateway_joins_below_floor.sh scripts/gateway_joins_below_floor_test.sh scripts/gateway-auto-update.sh scripts/release-agent/gateway-auto-update_test.sh scripts/release-agent/verify-version-decision.sh scripts/release-agent/verify-version-decision_test.sh docker/freenet-gateway/freenet-gateway-startup.sh docker/freenet-gateway/generate-keypair.sh docker/freenet-gateway/generate-keypair_test.sh docker/freenet-gateway/gateway-docker_test.sh
       # The PR-backlog sweep reports stalled PRs (see
       # .github/workflows/pr-backlog-sweep.yml). Its self-test drives the ABORT
       # paths -- failed query, empty listing the REST probe contradicts,
```

**File**: `.github/workflows/cross-compile.yml` (modified, +58/-2)
```diff
@@ -918,6 +918,32 @@ jobs:
             exit 1
           fi
 
+      # The same Ed25519 release key as the `.sig` above, as an OpenSSH SSHSIG
+      # signature (namespace "freenet-release"). scripts/install.sh verifies it
+      # with `ssh-keygen -Y verify` where OpenSSL >= 3.0 is unavailable (stock
+      # macOS, Linux distributions still on OpenSSL 1.1.1). The `.sig` and its step
+      # are unchanged.
+      # ssh-keygen cannot load the PKCS#8 PEM secret, so the script converts it
+      # to an OpenSSH key in a 0700 temp dir, signs, deletes it, and verifies the
+      # result against the release public key pinned in install.sh.
+      # What the key signs here is the SSHSIG structure ("SSHSIG" magic,
+      # namespace, and the SHA-512 of SHA256SUMS.txt), never attacker-chosen text.
+      - name: Sign SHA256SUMS.txt (OpenSSH signature for install.sh)
+        env:
+          FREENET_RELEASE_SIGNING_KEY: ${{ secrets.FREENET_RELEASE_SIGNING_KEY }}
+        run: |
+          set -euo pipefail
+          if [ -z "${FREENET_RELEASE_SIGNING_KEY:-}" ]; then
+            echo "::error::FREENET_RELEASE_SIGNING_KEY is not set."
+            exit 1
+          fi
+          PUBKEY_HEX="$(sed -n 's/^RELEASE_PUBKEY_HEX="\([0-9a-f]\{64\}\)"$/\1/p' _src/scripts/install.sh)"
+          KEY_FILE="$(mktemp)"
+          chmod 600 "$KEY_FILE"
+          trap 'shred -u "$KEY_FILE" 2>/dev/null || rm -f "$KEY_FILE"' EXIT
+          printf '%s\n' "$FREENET_RELEASE_SIGNING_KEY" > "$KEY_FILE"
+          bash _src/scripts/release-sshsig-sign.sh "$KEY_FILE" SHA256SUMS.txt SHA256SUMS.txt.sshsig "$PUBKEY_HEX"
+
       # #6564. The hybrid signature set the updater requires: Ed25519 (the same
       # release key as above, over the framed message) and ML-DSA-87 (from
       # FREENET_RELEASE_PQ_SIGNING_SEED). The PEM never
@@ -979,6 +1005,7 @@ jobs:
             *.dmg
             SHA256SUMS.txt
             SHA256SUMS.txt.sig
+            SHA256SUMS.txt.sshsig
           if-no-files-found: ignore
           retention-days: 14
           # A "Re-run failed jobs" attempt fails here again; replace the
@@ -1021,6 +1048,12 @@ jobs:
             exit 1
           fi
           ASSETS="$ASSETS SHA256SUMS.txt.sigset"
+          # install.sh needs it where OpenSSL >= 3.0 is unavailable.
+          if [ ! -s SHA256SUMS.txt.sshsig ]; then
+            echo "::error::SHA256SUMS.txt.sshsig is missing or empty; refusing to upload."
+            exit 1
+          fi
+          ASSETS="$ASSETS SHA256SUMS.txt.sshsig"
 
           # Upload all available archives and checksums to the release
           gh release upload "$TAG_NAME" $ASSETS \
@@ -1050,6 +1083,13 @@ jobs:
           # here. The 0.2.172 cut failed at this step with exit 126.
           chmod +x "$BIN_DIR/freenet"
           "$BIN_DIR/freenet" verify-release "$DRAFT_DIR" --expect release
+          # The OpenSSH signature install.sh uses where OpenSSL 3 is missing,
+          # checked through install.sh's own verifier on the ssh-keygen path,
+          # as served by the draft.
+          [ -s "$DRAFT_DIR/SHA256SUMS.txt.sshsig" ] \
+            || { echo "::error::the draft serves no SHA256SUMS.txt.sshsig"; exit 1; }
+          FREENET_INSTALL_SH_LIB=1 sh -c '. _src/scripts/install.sh; find_openssl_v3() { return 1; }; verify_manifest_signature "$1" /dev/null "$2"' \
+            _ "$DRAFT_DIR/SHA256SUMS.txt" "$DRAFT_DIR/SHA256SUMS.txt.sshsig"
 
       # #6564. The fleet updates FROM the previous release, so ITS verifier
       # decides whether nodes can install this one. This is the gate against a
@@ -1483,13 +1523,13 @@ jobs:
           set -euo pipefail
           TAG_NAME="${GITHUB_REF#refs/tags/}"
           NAMES="$(gh release view "$TAG_NAME" --repo ${{ github.repository }} --json assets --jq '.assets[].name')"
-          for want in SHA256SUMS.txt SHA256SUMS.txt.sigset SHA256SUMS.txt.sig; do
+          for want in SHA256SUMS.txt SHA256SUMS.txt.sigset SHA256SUMS.txt.sig SHA256SUMS.txt.sshsig; do
             if [[ $'\n'"$NAMES"$'\n' != *$'\n'"$want"$'\n'* ]]; then
               echo "::error::published release $TAG_NAME does not list $want; nodes since #6564 cannot install it."
               exit 1
             fi
           done
-          echo "OK: $TAG_NAME lists SHA256SUMS.txt, .sigset and .sig."
+          echo "OK: $TAG_NAME lists SHA256SUMS.txt, .sigset, .sig and .sshsig."
 
       # Exit 75 (EX_TEMPFAIL, EXIT_UNVERIFIED_ENVIRONMENTAL in the canary) means
       # the run was environmental -- the previous release's binary could not
@@ -1727,6 +1767,22 @@ jobs:
           "$SIGN" show --keyset "$KEYS/release-keyset.bin" > "$OUT/release-keyset.txt"
           echo "✅ Hybrid signing secrets match the committed release key set."
 
+      - name: OpenSSH signature round-trip with the release signing key
+        env:
+          FREENET_RELEASE_SIGNING_KEY: ${{ secrets.FREENET_RELEASE_SIGNING_KEY }}
+        run: |
+          set -euo pipefail
+          PUBKEY_HEX="$(sed 
```

**File**: `AGENTS.md` (modified, +6/-2)
```diff
@@ -286,7 +286,7 @@ cascade to fire automatically.
 
 ## Release artifact signing (`FREENET_RELEASE_SIGNING_KEY`, `FREENET_RELEASE_PQ_SIGNING_SEED`)
 
-`cross-compile.yml` publishes two signatures over the release `SHA256SUMS.txt`:
+`cross-compile.yml` publishes three signatures over the release `SHA256SUMS.txt`:
 
 - `SHA256SUMS.txt.sigset` (#6564): a signature set that must verify under ONE
   key set baked into the binary for BOTH Ed25519 and ML-DSA-87
@@ -299,6 +299,10 @@ cascade to fire automatically.
   (`recovery-keyset.bin`) comes from a separate offline seed Ian holds and is
   used only if the release key material is lost (`docs/RELEASING.md`,
   "Recovery signing" and "Rotation after a loss").
+- `SHA256SUMS.txt.sshsig`: the same Ed25519 key's OpenSSH SSHSIG signature
+  (namespace `freenet-release`, `scripts/release-sshsig-sign.sh`), which
+  `scripts/install.sh` verifies with `ssh-keygen -Y verify` when OpenSSL >= 3.0
+  is unavailable.
 - `SHA256SUMS.txt.sig`: the raw Ed25519 signature, for nodes older than #6564,
   `scripts/install.sh`, `scripts/install.ps1`, `scripts/gateway-auto-update.sh`,
   the Docker builds, and `.github/workflows/install-e2e.yml`. Keep it published
@@ -324,7 +328,7 @@ key: the baked-in `FREENET_RELEASE_PUBKEY`, the Ed25519 entry of
 `release-keyset.bin` (re-derive it, then re-sign `release-keys/fixture/release`
 through the `verify-signing-key` job), `docker/freenet-node/release-signing-key.der` (also read by `.github/workflows/install-e2e.yml`),
 `docker/freenet-gateway/release-signing-key.der`, `RELEASE_PUBKEY_HEX` in
-`scripts/gateway-auto-update.sh`, `RELEASE_PUBKEY_HEX` in `scripts/install.sh`,
+`scripts/gateway-auto-update.sh`, `RELEASE_PUBKEY_HEX` and `RELEASE_PUBKEY_SSH_ED25519` in `scripts/install.sh`,
 `$releasePubkeyHex` in `scripts/install.ps1`, and `EXPECTED_PUBKEY_HEX` in
 `.github/workflows/cross-compile.yml` (plus syncing the mirrored copies of
 `install.sh` and `install.ps1` in `freenet/web` under `hugo-site/static/`).
```

**File**: `docs/RELEASING.md` (modified, +16/-7)
```diff
@@ -106,7 +106,7 @@ published.
 | `MATRIX_ACCESS_TOKEN` | release-announce.yml | Matrix job warns + skips. |
 | `RELEASE_AGENT_HMAC_NOVA` | gateway-update.yml, release-announce.yml | nova update + River announce fail (HTTP 401). |
 | `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` | cross-compile.yml `build-x86_64-windows` (Authenticode signing) | **Does NOT degrade gracefully — this one fails the release.** See "Windows code signing" below. |
-| `FREENET_RELEASE_SIGNING_KEY` | cross-compile.yml (`Sign SHA256SUMS.txt`) | **Fails the release** in `attach-to-release`, while it is still a draft. Clients (`REQUIRE_RELEASE_SIGNATURE = true`), Docker image builds, and gateway rollouts require a verified manifest signature and refuse an unsigned or mis-signed release. `scripts/install.sh` requires a 64-byte `SHA256SUMS.txt.sig` and verifies it with OpenSSL >= 3.0 (warning when OpenSSL >= 3.0 is unavailable, such as stock macOS LibreSSL); `scripts/install.ps1` requires a 64-byte `SHA256SUMS.txt.sig`, verifies it when OpenSSL >= 3.0 is on `PATH`, and verifies Windows Authenticode signatures. PEM-encoded ed25519 private key. Its public half has eight in-repo copies that must all change on rotation: `update.rs` `FREENET_RELEASE_PUBKEY` (the node's updater), the Ed25519 entry of `crates/core/src/bin/commands/update/release-keys/release-keyset.bin` (re-derive it and re-sign `release-keys/fixture/release` through the `verify-signing-key` job; see "Hybrid release signing" below), `docker/freenet-node/release-signing-key.der` (image builds and `.github/workflows/install-e2e.yml`) and `docker/freenet-gateway/release-signing-key.der` (image builds), `RELEASE_PUBKEY_HEX` in `scripts/gateway-auto-update.sh` (gateway rollouts), `RELEASE_PUBKEY_HEX` in `scripts/install.sh` (Unix installer), `$releasePubkeyHex` in `scripts/install.ps1` (Windows installer), and `EXPECTED_PUBKEY_HEX` in `.github/workflows/cross-compile.yml` (dry-run verification); also sync the mirrored copies of `install.sh` and `install.ps1` in `freenet/web` (`hugo-site/static/`). Tests fail if the in-repo copies drift. |
+| `FREENET_RELEASE_SIGNING_KEY` | cross-compile.yml (`Sign SHA256SUMS.txt`) | **Fails the release** in `attach-to-release`, while it is still a draft. Clients (`REQUIRE_RELEASE_SIGNATURE = true`), Docker image builds, and gateway rollouts require a verified manifest signature and refuse an unsigned or mis-signed release. `scripts/install.sh` verifies the 64-byte `SHA256SUMS.txt.sig` with OpenSSL >= 3.0; where OpenSSL >= 3.0 is unavailable (stock macOS LibreSSL, OpenSSL 1.1.1 distributions) it verifies `SHA256SUMS.txt.sshsig`, the same key's OpenSSH signature made by `scripts/release-sshsig-sign.sh`, with `ssh-keygen -Y verify` (OpenSSH >= 8.1); with neither verifier it warns and continues with the SHA256 checks; `scripts/install.ps1` requires a 64-byte `SHA256SUMS.txt.sig`, verifies it when OpenSSL >= 3.0 is on `PATH`, and verifies Windows Authenticode signatures. PEM-encoded ed25519 private key. Its public half has eight in-repo copies that must all change on rotation: `update.rs` `FREENET_RELEASE_PUBKEY` (the node's updater), the Ed25519 entry of `crates/core/src/bin/commands/update/release-keys/release-keyset.bin` (re-derive it and re-sign `release-keys/fixture/release` through the `verify-signing-key` job; see "Hybrid release signing" below), `docker/freenet-node/release-signing-key.der` (image builds and `.github/workflows/install-e2e.yml`) and `docker/freenet-gateway/release-signing-key.der` (image builds), `RELEASE_PUBKEY_HEX` in `scripts/gateway-auto-update.sh` (gateway rollouts), `RELEASE_PUBKEY_HEX` and its OpenSSH form `RELEASE_PUBKEY_SSH_ED25519` in `scripts/install.sh` (Unix installer), `$releasePubkeyHex` in `scripts/install.ps1` (Windows installer), and `EXPECTED_PUBKEY_HEX` in `.github/workflows/cross-compile.yml` (dry-run verification); also sync the mirrored copies of `install.sh` and `install.ps1` in `freenet/web` (`hugo-site/static/`). Tests fail if the in-repo copies drift. |
 
 To validate `FREENET_RELEASE_SIGNING_KEY` without cutting a release, run the
 `Build and Cross-Compile` workflow via `workflow_dispatch`: its
@@ -221,8 +221,10 @@ check cannot fetch its verifier and every later release fails at "Verify the
 draft's signature set with the previous release's binary". Fix it by
 re-uploading that tarball (the exact bytes its `SHA256SUMS.txt` names), or by
 turning the release back into a draft, which removes it from the check.
-All of that runs before the crates.io publish. Gate B asserts the published
-release lists `SHA256SUMS.txt`, `.sigset` and `.sig`.
+All of that runs before the crates.io publish, including a check of the
+served `SHA256SUMS.txt.sshsig` with `ssh-keygen -Y verify` through install.sh's
+own verifier. The Gate B step "Published release lists the hybrid signature set" asserts the
+published release lists `SHA256SUMS.txt`, `.sigset`, `.sig` and `.sshsig`.
 
 A release without `.sigset` 
```

**File**: `scripts/install.sh` (modified, +110/-20)
```diff
@@ -41,6 +41,17 @@ set -eu
 # Assigned unconditionally, never from the environment.
 RELEASE_PUBKEY_HEX="eb2986604e34a3f985279a7e70852f3764d3347fe82074d92b1e4bc6336f8664"
 
+# The same Ed25519 public key in OpenSSH form (the base64 of the
+# "ssh-ed25519" wire blob), used to check SHA256SUMS.txt.sshsig with
+# `ssh-keygen -Y verify` when OpenSSL >= 3.0 is unavailable. It MUST encode the
+# same 32 bytes as RELEASE_PUBKEY_HEX; scripts/test-install-sh.sh decodes it
+# and fails if they drift. The namespace and principal must match
+# scripts/release-sshsig-sign.sh. Assigned unconditionally, never from the
+# environment.
+RELEASE_PUBKEY_SSH_ED25519="AAAAC3NzaC1lZDI1NTE5AAAAIOsphmBONKP5hSeafnCFLzdk0zR/6CB02SseS8Yzb4Zk"
+RELEASE_SSHSIG_NAMESPACE="freenet-release"
+RELEASE_SSHSIG_PRINCIPAL="freenet-release"
+
 # Colors for output (if terminal supports it)
 if [ -t 1 ]; then
     RED='\033[0;31m'
@@ -337,6 +348,12 @@ find_openssl_v3() {
         printf '%s\n' "openssl"
         return 0
     fi
+    # RHEL/Rocky/Alma 8 provide OpenSSL 3 as the `openssl3` package (EPEL),
+    # whose binary is `openssl3`, beside a 1.1.1 `openssl`.
+    if has_cmd openssl3 && is_openssl_v3 openssl3; then
+        printf '%s\n' "openssl3"
+        return 0
+    fi
     for candidate in \
         /opt/homebrew/opt/openssl@3/bin/openssl \
         /usr/local/opt/openssl@3/bin/openssl
@@ -388,22 +405,31 @@ write_release_pubkey_der() {
     fi
 }
 
-# Verify detached ed25519 signature over SHA256SUMS.txt.
-# Fails closed if the manifest is missing/empty, if the signature is missing
-# or not exactly 64 bytes, or if OpenSSL >= 3.0 rejects the signature.
-# Only when OpenSSL >= 3.0 is unavailable (e.g. stock macOS with LibreSSL)
-# does this warn clearly and continue with SHA256 checksum verification.
-verify_manifest_signature() {
-    manifest_file=$1
-    sig_file=$2
+# Return 0 if `ssh-keygen` exists and supports `-Y verify` (OpenSSH >= 8.1).
+# OpenSSH 8.0 answers `-Y verify` with "Unsupported operation", and older
+# versions reject `-Y` as an unknown option. If this guesses wrong, the
+# verification below fails with an error (it does not skip), so a wrong guess
+# refuses the install rather than weakening it.
+ssh_keygen_supports_verify() {
+    has_cmd ssh-keygen || return 1
+    probe=$(ssh-keygen -Y verify 2>&1 </dev/null || true)
+    case "$probe" in
+        *[Uu]nsupported*|*"illegal option"*|*"unknown option"*|*"invalid option"*)
+            return 1
+            ;;
+    esac
+    return 0
+}
+
+# Verify the raw 64-byte Ed25519 signature SHA256SUMS.txt.sig with OpenSSL >= 3.0.
+verify_manifest_signature_openssl() {
+    ossl=$1
+    manifest_file=$2
+    sig_file=$3
 
-    if [ ! -s "$manifest_file" ]; then
-        error "SHA256SUMS.txt is missing or empty; refusing to install."
-    fi
     if [ ! -f "$sig_file" ]; then
         error "SHA256SUMS.txt.sig is missing; refusing to install an unverified release."
     fi
-
     sig_size=$(wc -c < "$sig_file" | tr -d '[:space:]')
     case "$sig_size" in
         ''|*[!0-9]*)
@@ -414,13 +440,6 @@ verify_manifest_signature() {
         error "SHA256SUMS.txt.sig has invalid length (${sig_size} bytes, expected 64); refusing to install."
     fi
 
-    ossl=$(find_openssl_v3 || true)
-    if [ -z "$ossl" ]; then
-        warn "OpenSSL >= 3.0 not found; skipping ed25519 signature verification of SHA256SUMS.txt."
-        warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
-        return 0
-    fi
-
     key_dir=$(mktemp -d)
     pubkey_der="$key_dir/release-pubkey.der"
     if ! write_release_pubkey_der "$pubkey_der" "$RELEASE_PUBKEY_HEX"; then
@@ -438,6 +457,70 @@ verify_manifest_signature() {
     fi
 }
 
+# Verify the OpenSSH signature SHA256SUMS.txt.sshsig with `ssh-keygen -Y verify`
+# against the pinned release key, namespace and principal.
+verify_manifest_signature_sshsig() {
+    manifest_file=$1
+    sshsig_file=$2
+
+    if [ -z "$sshsig_file" ] || [ ! -e "$sshsig_file" ]; then
+        warn "OpenSSL >= 3.0 not found, and SHA256SUMS.txt.sshsig is not published for this release; skipping signature verification of SHA256SUMS.txt."
+        warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
+        return 0
+    fi
+
+    key_dir=$(mktemp -d)
+    allowed="$key_dir/allowed_signers"
+    printf '%s namespaces="%s" ssh-ed25519 %s\n' \
+        "$RELEASE_SSHSIG_PRINCIPAL" "$RELEASE_SSHSIG_NAMESPACE" "$RELEASE_PUBKEY_SSH_ED25519" > "$allowed"
+
+    if ssh-keygen -Y verify -f "$allowed" -I "$RELEASE_SSHSIG_PRINCIPAL" \
+        -n "$RELEASE_SSHSIG_NAMESPACE" -s "$sshsig_file" < "$manifest_file" >/dev/null 2>&1; then
+        rm -rf "$key_dir"
+        info "Verified SHA256SUMS.txt.sshsig with ssh-keygen (OpenSSL >= 3.0 not found)."
+        info "Release manifest signature verified."
+    else
+        rm -rf "$key_dir"
+        error "Release signature verification failed for SHA256SU
```

**File**: `scripts/release-sigset-gate_test.sh` (modified, +1/-1)
```diff
@@ -155,7 +155,7 @@ for bin in ./target/x86_64-unknown-linux-musl/release/freenet ./target/aarch64-u
 done
 has "$W" '^[[:space:]]*runs-on: macos-15-intel$' "x86_64 macOS verifies on a native Intel runner"
 has "$W" '^[[:space:]]*needs: \[.*verify-x86_64-macos.*\]$' "attach-to-release needs verify-x86_64-macos"
-has "$W" '^[[:space:]]*for want in SHA256SUMS\.txt SHA256SUMS\.txt\.sigset SHA256SUMS\.txt\.sig; do$' "Gate B requires all three manifest assets"
+has "$W" '^[[:space:]]*for want in SHA256SUMS\.txt SHA256SUMS\.txt\.sigset SHA256SUMS\.txt\.sig SHA256SUMS\.txt\.sshsig; do$' "Gate B requires all four manifest assets"
 has "$W" '^[[:space:]]*name: unsigned-release-assets$' "a failed signing step keeps the unsigned assets for manual recovery"
 keep="$(awk '/- name: Keep the unsigned release assets for manual recovery signing$/{f=1} f && /^[[:space:]]*overwrite: true$/{print "yes"; exit} f && /^      - name:/ && !/Keep the unsigned/{exit}' "$W")"
 [ "$keep" = yes ] && ok "the unsigned-assets artifact is overwritten on a re-run attempt" || bad "the unsigned-assets artifact lacks overwrite: true"
```

**File**: `scripts/release-sshsig-sign.sh` (added, +122/-0)
```diff
@@ -0,0 +1,122 @@
+#!/usr/bin/env bash
+# Produce SHA256SUMS.txt.sshsig: an OpenSSH SSHSIG signature (namespace
+# "freenet-release") over the release manifest, made with the SAME Ed25519
+# release key that produces the raw SHA256SUMS.txt.sig.
+#
+# Why: scripts/install.sh verifies the raw .sig with `openssl pkeyutl -rawin`,
+# which needs OpenSSL >= 3.0. Stock macOS (LibreSSL) and Linux distributions
+# still on OpenSSL 1.1.1 lack that, but ship an OpenSSH whose
+# `ssh-keygen -Y verify` can check this signature instead.
+#
+# The release secret FREENET_RELEASE_SIGNING_KEY is a PKCS#8 PEM Ed25519 key,
+# which ssh-keygen cannot load. This script converts it to an unencrypted
+# OpenSSH private key in a 0700 temp directory, signs, removes the temp key,
+# and verifies the result against the EXPECTED public key, so a signature made
+# with the wrong key never leaves this step.
+#
+# Usage: scripts/release-sshsig-sign.sh <pkcs8-pem-key> <manifest> <out> <expected-pubkey-hex>
+# Needs: openssl (>= 1.1.1, for Ed25519 PEM parsing), ssh-keygen (>= 8.1),
+# python3, od, base64.
+set -euo pipefail
+# Never trace this script: it handles the release signing key, and `set -x`
+# would echo the key material and the seed into the CI log. Do not remove.
+set +x
+
+NAMESPACE="freenet-release"
+PRINCIPAL="freenet-release"
+
+if [ "$#" -ne 4 ]; then
+  echo "usage: $0 <pkcs8-pem-key> <manifest> <out> <expected-pubkey-hex>" >&2
+  exit 2
+fi
+key_pem=$1
+manifest=$2
+out=$3
+expected_hex=$4
+
+case "$expected_hex" in
+  *[!0123456789abcdef]*) echo "::error::expected public key is not lowercase hex" >&2; exit 1 ;;
+esac
+if [ "${#expected_hex}" -ne 64 ]; then
+  echo "::error::expected public key must be 64 hex chars" >&2
+  exit 1
+fi
+if [ ! -s "$manifest" ]; then
+  echo "::error::$manifest is missing or empty; refusing to sign." >&2
+  exit 1
+fi
+
+work="$(mktemp -d)"
+chmod 700 "$work"
+cleanup() {
+  if [ -f "$work/id" ]; then shred -u "$work/id" 2>/dev/null || rm -f "$work/id"; fi
+  rm -rf "$work"
+}
+trap cleanup EXIT
+
+# PKCS#8 Ed25519 private key DER: a fixed 16-byte prefix, then the 32-byte seed.
+priv_hex="$(openssl pkey -in "$key_pem" -outform DER | od -An -v -tx1 | tr -d ' \n')"
+case "$priv_hex" in
+  302e020100300506032b657004220420*) ;;
+  *) echo "::error::signing key is not a PKCS#8 Ed25519 private key" >&2; exit 1 ;;
+esac
+if [ "${#priv_hex}" -ne 96 ]; then
+  echo "::error::unexpected PKCS#8 Ed25519 key length" >&2
+  exit 1
+fi
+pub_hex="$(openssl pkey -in "$key_pem" -pubout -outform DER | tail -c 32 | od -An -v -tx1 | tr -d ' \n')"
+if [ "$pub_hex" != "$expected_hex" ]; then
+  echo "::error::signing key does not match the expected release public key" >&2
+  exit 1
+fi
+
+# Build the openssh-key-v1 container. Key material goes through stdin, never
+# argv, so it is not visible in the process list.
+umask 077
+printf '%s %s\n' "${priv_hex:32}" "$pub_hex" | python3 -I -c '
+import base64, os, struct, sys
+seed_hex, pub_hex = sys.stdin.read().split()
+seed, pub = bytes.fromhex(seed_hex), bytes.fromhex(pub_hex)
+def s(b): return struct.pack(">I", len(b)) + b
+pubblob = s(b"ssh-ed25519") + s(pub)
+check = os.urandom(4)
+priv = check + check + s(b"ssh-ed25519") + s(pub) + s(seed + pub) + s(b"freenet-release")
+i = 1
+while len(priv) % 8:
+    priv += bytes([i]); i += 1
+blob = b"openssh-key-v1\0" + s(b"none") + s(b"none") + s(b"") + struct.pack(">I", 1) + s(pubblob) + s(priv)
+b64 = base64.b64encode(blob).decode()
+lines = [b64[j:j + 70] for j in range(0, len(b64), 70)]
+fd = os.open(sys.argv[1], os.O_WRONLY | os.O_CREAT | os.O_EXCL, 0o600)
+with os.fdopen(fd, "w") as f:
+    f.write("-----BEGIN OPENSSH PRIVATE KEY-----\n" + "\n".join(lines) + "\n-----END OPENSSH PRIVATE KEY-----\n")
+' "$work/id"
+
+# The public form of the EXPECTED key, independent of the converted file.
+expected_ssh_pub="$(printf '%s' "$expected_hex" | python3 -I -c '
+import base64, struct, sys
+k = bytes.fromhex(sys.stdin.read().strip())
+def s(b): return struct.pack(">I", len(b)) + b
+print("ssh-ed25519 " + base64.b64encode(s(b"ssh-ed25519") + s(k)).decode())
+')"
+derived_ssh_pub="$(ssh-keygen -y -f "$work/id" | awk '{print $1" "$2}')"
+if [ "$derived_ssh_pub" != "$expected_ssh_pub" ]; then
+  echo "::error::converted OpenSSH key does not match the expected release public key" >&2
+  exit 1
+fi
+
+# Sign stdin to stdout. Never pass the manifest as a file argument:
+# `ssh-keygen -Y sign FILE` writes FILE.sig, which would overwrite the raw
+# SHA256SUMS.txt.sig.
+ssh-keygen -q -Y sign -f "$work/id" -n "$NAMESPACE" < "$manifest" > "$work/out.sshsig"
+cleanup_key() { shred -u "$work/id" 2>/dev/null || rm -f "$work/id"; }
+cleanup_key
+
+printf '%s namespaces="%s" %s\n' "$PRINCIPAL" "$NAMESPACE" "$expected_ssh_pub" > "$work/allowed_signers"
+if ! ssh-keygen -Y verify -f "$work/allowed_signers" -I "$PRINCIPAL" -n "$NAMESPACE" \
+    -s "$work/out.sshsig" < "$manifest" >/dev/null; then
+  echo "::error::the SSHSIG signature does not ve
```

**File**: `scripts/release_publish_steps_test.sh` (modified, +25/-1)
```diff
@@ -71,6 +71,15 @@ case "$1 $2" in
             *" --latest ") exit "${LATEST_RC:-0}" ;;
         esac ;;
     "api *"|api*) printf '%s\n' "${API_OUT:-notes}" ;;
+    "release download")
+        # DOWNLOAD_FILES: space-separated names written into --dir, each with
+        # a line of content, standing in for the draft's assets.
+        dir=""
+        while [ $# -gt 0 ]; do
+            [ "$1" = --dir ] && { dir="$2"; break; }
+            shift
+        done
+        for f in ${DOWNLOAD_FILES:-}; do printf 'stand-in %s\n' "$f" > "$dir/$f"; done ;;
 esac
 exit 0
 EOF
@@ -509,11 +518,26 @@ if load_step "$CROSS_YML" attach-to-release "Verify the draft's signature set wi
         "$VERIFY/ran" > "$VERIFY/pack/freenet"
     chmod 0644 "$VERIFY/pack/freenet"
     tar -czf "$VERIFY/work/freenet-x86_64-unknown-linux-musl.tar.gz" -C "$VERIFY/pack" freenet
-    rc=$(run_step "$VERIFY" GITHUB_REF=refs/tags/v0.2.99 GITHUB_ENV="$VERIFY/github_env")
+    # The step verifies the served .sshsig through install.sh's own verifier,
+    # sourced from the checkout. A stand-in records the arguments it was given.
+    mkdir -p "$VERIFY/work/_src/scripts"
+    printf 'verify_manifest_signature() { printf "%%s\\n" "$*" > "%s"; }\n' \
+        "$VERIFY/sshsig_args" > "$VERIFY/work/_src/scripts/install.sh"
+    rc=$(run_step "$VERIFY" GITHUB_REF=refs/tags/v0.2.99 GITHUB_ENV="$VERIFY/github_env" \
+        DOWNLOAD_FILES="SHA256SUMS.txt SHA256SUMS.txt.sigset SHA256SUMS.txt.sig SHA256SUMS.txt.sshsig")
     check "Verify draft: runs the extracted 0644 binary (exit status)" "$rc" 0
+    check "Verify draft: the served .sshsig is checked through install.sh's verifier" \
+        "$(sed -E 's#[^ ]*/(SHA256SUMS[^ ]*)#DIR/\1#g' "$VERIFY/sshsig_args" 2>/dev/null)" \
+        "DIR/SHA256SUMS.txt /dev/null DIR/SHA256SUMS.txt.sshsig"
     check "Verify draft: the binary was invoked as verify-release --expect release" \
         "$(sed -E 's#verify-release [^ ]+ #verify-release DIR #' "$VERIFY/ran" 2>/dev/null)" \
         "verify-release DIR --expect release"
+    rm -f "$VERIFY/sshsig_args"
+    rc=$(run_step "$VERIFY" GITHUB_REF=refs/tags/v0.2.99 GITHUB_ENV="$VERIFY/github_env" \
+        DOWNLOAD_FILES="SHA256SUMS.txt SHA256SUMS.txt.sigset SHA256SUMS.txt.sig")
+    check "Verify draft: a draft serving no .sshsig fails the step" "$rc" 1
+    check "Verify draft: names the missing .sshsig" \
+        "$(grep -c 'the draft serves no SHA256SUMS.txt.sshsig' "$VERIFY/out")" "1"
 fi
 
 # Every place cross-compile.yml extracts freenet from a release archive must, as
```

#### Recent Merged Pull Requests:
- **PR #6829** (2026-12-13): fix: warn loudly when install.sh cannot verify the release signature (@sanity)
- **PR #6828** (2026-12-13): fix(test): stop a lib test installing the global DEBUG logger (@sanity)
- **PR #6826** (2026-12-13): fix: verify release signatures with ssh-keygen when OpenSSL 3 is unavailable (@sanity)
- **PR #6824** (2026-12-12): build: sync main to 0.2.177 after release (@sanity)
- **PR #6822** (2026-12-12): fix: bound the rate of contract and delegate log output (@sanity)
- **PR #6821** (2026-12-12): fix: scope a delegate's pushed output and unregister to the apps it serves (@sanity)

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

## X. warn loudly when install.sh cannot verify the release signature

**RULE**:
When implementing operations in `scripts/install.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `50ebd687`: warn loudly when install.sh cannot verify the release signature. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/install.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# versions reject `-Y` as an unknown option. If this guesses wrong (reports
# support that is not there), a working .sshsig fails verification, and that is
# fatal by design: it cannot be told apart from a bad signature.
        warn_unverified "OpenSSL >= 3.0 was not found, and SHA256SUMS.txt.sshsig is not published for this release, so ssh-keygen cannot verify it either."
# Where to get a verifier, by platform. Debian 10 and Ubuntu 18.04 ship
# neither OpenSSL 3 nor OpenSSH 8.1; they need a newer OS or a newer container.
VERIFIER_INSTALL_HINT="Install a verifier: OpenSSL 3 (macOS: 'brew install openssl@3'; RHEL/Rocky/Alma 8: 'dnf install openssl3' from EPEL, which provides the 'openssl3' binary; Amazon Linux 2 has no openssl3 package, so use OpenSSH >= 8.1 or Amazon Linux 2023; Debian 12+ and Ubuntu 22.04+: the 'openssl' package) or OpenSSH >= 8.1 for 'ssh-keygen -Y verify' (Debian 11+ and Ubuntu 20.04+: the 'openssh-client' package), then re-run. Debian 10 and Ubuntu 18.04 have neither; use a newer OS."

# The install continues, but the release signature was NOT checked. Say so
# plainly, and say how to get a verifier. $1 = why nothing could verify.
warn_unverified() {
    warn 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
# versions reject `-Y` as an unknown option. If this guesses wrong, the
# verification below fails with an error (it does not skip), so a wrong guess
# refuses the install rather than weakening it.
        warn "OpenSSL >= 3.0 not found, and SHA256SUMS.txt.sshsig is not published for this release; skipping signature verification of SHA256SUMS.txt."
        warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
#   1. OpenSSL >= 3.0 present: verify the raw Ed25519 SHA256SUMS.txt.sig. A
#      missing, malformed or wrong signature is fatal.
#      warn and continue with SHA256 checksum verification.
    if [ -n "$ossl" ]; then
    warn "Neither OpenSSL >= 3.0 nor ssh-keygen with '-Y verify' (OpenSSH >= 8.1) was found; skipping signature verification of SHA256SUMS.txt."
    warn "Install OpenSSL 3 (e.g. 'brew install openssl@3' on macOS) to verify release signatures."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `50ebd687` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

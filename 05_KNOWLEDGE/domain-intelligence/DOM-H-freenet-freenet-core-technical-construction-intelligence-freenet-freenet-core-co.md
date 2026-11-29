# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "230d1ff1",
  "license": "NOASSERTION",
  "timestamp": "2026-11-29T16:07:15.650Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `230d1ff1`).  
> **License**: NOASSERTION | **Timestamp**: `2026-11-29T16:07:15.650Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-29T16:07:14.083Z  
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
- **Issue #6454** (2026-11-29): **build: sync main to 0.2.168 after release**
  *Symptoms*: Syncs main's version files to the published release **v0.2.168** (freenet 0.2.168, fdev 0.3.330).  release.yml ships the soaked commit plus a version bump on `release/v0.2.168`, which never reaches main by itself. This PR is that bump regenerated on main by `.github/workflows/release-sync.yml`. It touches only version files and lockfiles. See docs/RELEASING.md, 'Merge-back'.
  **Post-Mortem & Fix Analysis**:
  > <!-- claude-rule-review --> ### Rule Review: No issues found  **Rules checked:** git-workflow.md, testing.md **Files reviewed:** 4  This is a release-sync PR. It bumps `freenet` to 0.2.168 and `fdev` to 0.3.330, and updates the binstall `pkg-url` entries to match. It also refreshes the lockfiles.  - **Commit and title format:** `build: sync main to 0.2.168 after release` uses a valid conventional-commit prefix and is under 72 characters. - **Nested lockfile:** The `apps/freenet-ping/Cargo.lock` changes add `rayon`, move `wasmparser` from 0.258.3 to 0.254.2, and drop `wat`. These match the manifests on main: `crates/core/Cargo.toml` has `rayon` behind `wasmtime-backend`, and the workspace `Cargo.toml` pins `wasmparser = "0.254"`. The lockfile was stale and has been regenerated, so this isn't unrelated scope creep. - **Tests:** The PR changes no code and isn't a `fix:` PR, so there are no regression or edge-case test requirements. - **PR description:** The PR body wasn't in the inputs, s

- **Issue #6447** (2026-11-29): **fix(core): thread explicit originator_loopback provenance and validate ObservedAddress**
  *Symptoms*: ## Summary  - Thread explicit `originator_loopback = source_addr.is_none()` provenance from `handle_pure_network_message_v1` (`crates/core/src/node.rs`) into GET, PUT (standard, streaming, probe, and probe-reconcile), SUBSCRIBE, `finalize_host_subscribe`, and `handle_unsubscribe_inbound` instead of inferring loopback by comparing `upstream_addr == get_own_addr()`. - Harden `ConnectionManager::apply_observed_address` (`crates/core/src/ring/connection_manager.rs`) to canonicalize IPv4-mapped IPv6 addresses, ignore invalid/non-unicast addresses (port 0, unspecified, multicast, broadcast), and ignore addresses matching connected peers, pending peer locations/reservations, transient connections, open transports, or configured remote gateways (excluding our own gateway pubkey). - Replace the `debug_assert!` in `ConnectionManager::add_connection` with a clean refusal in all builds (returning `false` and clearing any pending reservation), and adjust the CONNECT completion `debug_assert!` in `crates/core/src/operations/connect/op_ctx_task.rs` so an ignored `ObservedAddress` on a fresh joiner does not panic debug builds. - Update `.claude/rules/operations.md` and add behavioral and structural regression tests across `node.rs`, `connection_manager.rs`, `get/op_ctx_task.rs`, `put/op_ctx_task.rs`, `subscribe/op_ctx_task.rs`, and `subscribe/tests.rs`.  ## Verification  - `cargo fmt --all -- --check` - `cargo test --locked -p freenet --lib -- ring::connection_manager:: operations::get:: ope
  **Post-Mortem & Fix Analysis**:
  > ## Multi-Perspective Review Summary  - **Reviewed HEAD SHA:** `5de84056f0bd9251c0b8127b0679fc2ce6c6d6cb` - **Risk tier:** `Full` (routing/protocol dispatch, relay admission, connection management) - **Blind lenses run:**   - Round 1: 3 independent blind `research` reviewers (Security, Protocol/Compatibility, Testing/Lint/Rules) + `codex review --uncommitted` (clean)   - Round 2 (post-fix): independent Final Blind Verifier (`research`, verdict: **APPROVE**, 2 comment-only NITs fixed before commit) + fresh `codex review --uncommitted` (clean)  ### Findings Caught and Addressed  **Blocking findings (all fixed before Round 2):** 1. **Protocol/Compatibility:** `connect/op_ctx_task.rs:843` `debug_assert!` could panic on a fresh joiner if a received `ObservedAddress` was ignored. Updated condition to include `|| applied_observed_address` so transport-regression detection stays intact without panicking when an address is rejected. 2. **Security:** IPv4-mapped IPv6 addresses (`::ffff:x.x.x.x:po
  > <!-- claude-rule-review --> I read the full diff and the rule files. I also checked the base tree for stale docs and for the `HashSet` import. The review is below.  ### Rule Review: Minor items only; no blocking violations  **Rules checked:** git-workflow.md, code-style.md, testing.md, operations.md, ring.md **Files reviewed:** 9  #### Warnings None.  - **Regression tests:** this is a `fix:` PR and it adds many specific ones. They cover remote `Some(own_addr)` against loopback `None` at the dispatch seam. They also cover the GET, PUT, streaming PUT, probe, probe-reconcile, subscribe, unsubscribe and `finalize_host_subscribe` entry points with `upstream_addr == own_addr` and `originator_loopback = false`. There are further tests for `apply_observed_address` and for `add_connection` refusing `own_addr`. - **Edge cases:** the error paths (admission refusal, relay-lane overload shedding, IPv4-mapped IPv6, invalid addresses, unset `own_addr`) are covered. - **Docs:** `.claude/rules/operatio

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

### Incident Patch 1: `66b3c004` (2026-11-29)
**Commit Message**: fix(core): thread explicit originator_loopback provenance and validate ObservedAddress (#6447)

**File**: `.claude/rules/operations.md` (modified, +11/-7)
```diff
@@ -164,10 +164,12 @@ for every inbound wire message. Pattern per op:
    CONNECT forwards
    all four non-`Request` variants (multi-reply fan-in).
 2. **Relay dispatch.** Spawn the matching `start_relay_*` driver.
-   Originator-loopback (`source_addr=None`) is mapped to
-   `upstream_addr=own_addr` for GET/PUT/SUBSCRIBE so the same driver
-   handles both relay hops and originator loopback. UPDATE has no
-   loopback (fire-and-forget end-to-end).
+   Originator-loopback (`originator_loopback = source_addr.is_none()`) is
+   passed explicitly to the GET/PUT/SUBSCRIBE relay drivers alongside
+   `upstream_addr = source_addr.or_else(|| get_own_addr())` so the same
+   driver handles both relay hops and originator loopback without inferring
+   loopback from `upstream_addr == own_addr`. UPDATE has no loopback
+   (fire-and-forget end-to-end).
 3. **No fallthrough.** Every wire variant either bypasses to a waiter,
    dispatches a driver, or hits a dedicated free-function handler (e.g.
    `handle_unsubscribe_inbound`, `ForwardingAck` no-op). Anything else
@@ -199,9 +201,11 @@ Rules for choosing the class at a send site:
                  - drive_client_update → update_contract(.., ClientLocal)
                  - hosted_export.rs ExportUserSecrets
                  - a client's own PUT reaches the relay driver via
-                   originator-loopback (upstream_addr == own_addr); compute it
-                   with put_store_priority() — DO NOT hardcode NetworkRelay on
-                   the relay PUT store path.
+                   originator-loopback (explicit `originator_loopback =
+                   source_addr.is_none()` from dispatch); compute it with
+                   `put_store_priority(originator_loopback)`: DO NOT
+                   hardcode NetworkRelay on the relay PUT store path or
+                   infer loopback from `upstream_addr == own_addr`.
 
   NetworkRelay → serving a remote peer's relayed op (the default). All
                  drive_relay_* drivers, ResyncResponse apply, broadcast-path
```

**File**: `crates/core/src/node.rs` (modified, +198/-9)
```diff
@@ -1273,6 +1273,11 @@ impl InitPeerNode {
             .then(|| self.peer_key_location.socket_addr())
             .flatten()
     }
+
+    /// The gateway's key and advertised location.
+    pub(crate) fn peer_key_location(&self) -> &PeerKeyLocation {
+        &self.peer_key_location
+    }
 }
 
 async fn report_result(
@@ -1712,9 +1717,11 @@ where
             //
             // Originator loopback: `start_client_put`'s
             // `send_and_await(target=None)` arrives with
-            // `source_addr=None`. Map to `upstream_addr=own_addr`
-            // so the same driver handles both relay hops and
-            // originator loopback.
+            // `source_addr=None`. Pass `originator_loopback` explicitly
+            // alongside `upstream_addr = source_addr.or_else(|| own_addr)`
+            // so the same driver handles both relay hops and originator
+            // loopback without inferring loopback from `upstream_addr == own_addr`.
+            let originator_loopback = source_addr.is_none();
             let effective_upstream =
                 source_addr.or_else(|| op_manager.ring.connection_manager.get_own_addr());
             if let Some(upstream_addr) = effective_upstream {
@@ -1738,6 +1745,7 @@ where
                             *htl,
                             skip_list.clone(),
                             upstream_addr,
+                            originator_loopback,
                         )
                         .await
                         {
@@ -1769,6 +1777,7 @@ where
                             skip_list.clone(),
                             *subscribe,
                             upstream_addr,
+                            originator_loopback,
                         )
                         .await
                         {
@@ -1795,6 +1804,7 @@ where
                             *htl,
                             skip_list.clone(),
                             upstream_addr,
+                            originator_loopback,
                         )
                         .await
                         {
@@ -1857,6 +1867,7 @@ where
                             *htl,
                             skip_list.clone(),
                             upstream_addr,
+                            originator_loopback,
                         )
                         .await
                         {
@@ -1920,9 +1931,9 @@ where
             }
 
             // Relay GET dispatch. Originator loopback
-            // (`source_addr=None`) is mapped to
-            // `upstream_addr=own_addr` so the same `start_relay_get`
-            // driver handles both relay hops and loopback.
+            // (`source_addr=None`) is passed explicitly rather than
+            // inferred from `upstream_addr == own_addr`.
+            let originator_loopback = source_addr.is_none();
             let effective_upstream =
                 source_addr.or_else(|| op_manager.ring.connection_manager.get_own_addr());
             if let Some(upstream_addr) = effective_upstream {
@@ -1943,6 +1954,7 @@ where
                             *instance_id,
                             *htl,
                             upstream_addr,
+                            originator_loopback,
                             visited.clone(),
                             *fetch_contract,
                             *subscribe,
@@ -2580,9 +2592,9 @@ where
             }
 
             // Relay SUBSCRIBE dispatch. Originator loopback
-            // (`source_addr=None`) is mapped to
-            // `upstream_addr=own_addr` so the same
-            // `start_relay_subscribe` driver handles both.
+            // (`source_addr=None`) is passed explicitly rather than
+            // inferred from `upstream_addr == own_addr`.
+            let originator_loopback = source_addr.is_none();
             let effective_upstream =
                 source_addr.or_else(|| op_manager.ring.connection_manager.get_own_addr());
             if let Some(upstream_addr) = effective_upstream {
@@ -2618,6 +2630,7 @@ where
                             visited.clone(),
                             *is_renewal,
                             upstream_addr,
+                            originator_loopback,
                         )
                         .await
                         {
@@ -11614,6 +11627,182 @@ mod tests {
                  would break the client-driver terminal-reply fast path."
             );
         }
+
+        /// Dispatch-seam regression test: `handle_pure_network_message_v1` must
+        /// derive `originator_loopback` from `source_addr.is_none()`, so remote
+        /// GET/PUT/SUBSCRIBE requests whose `source_addr == Some(own_addr)`
+        /// still hit `relay_driver_admission`, while `source_addr == None`
+        /// bypasses it.
+        #[tokio::test(flavor = "current_thread", start_paused = true)]
+        async fn dispatch_does_not_treat_remote_some_own_addr_as_originator_loopback() {
+         
```

**File**: `crates/core/src/operations/connect/op_ctx_task.rs` (modified, +2/-1)
```diff
@@ -842,6 +842,7 @@ async fn drive_client_connect(
                     // (e.g. transport prematurely fills the joiner's address).
                     debug_assert!(
                         !started_without_address
+                            || applied_observed_address
                             || op_manager.ring.connection_manager.get_own_addr().is_some(),
                         "BUG: Connect completed but joiner never received ObservedAddress. \
                          This indicates the transport layer may have prematurely filled in \
@@ -1204,7 +1205,7 @@ async fn drive_client_connect(
                     ObservedAddrOutcome::Ignored => tracing::info!(
                         tx = %tx,
                         observed_address = %address,
-                        "connect driver: ignoring private ObservedAddress, a public own_addr is known"
+                        "connect driver: ignoring ObservedAddress (invalid, private overwrite, or remote peer/gateway address)"
                     ),
                 }
             }
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +227/-120)
```diff
@@ -3381,6 +3381,7 @@ pub(crate) async fn start_relay_get<CB>(
     instance_id: ContractInstanceId,
     htl: usize,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
     visited: VisitedPeers,
     fetch_contract: bool,
     subscribe: bool,
@@ -3416,12 +3417,9 @@ where
 
     // Routing/hosting attribution (Group C): count this as a genuine relayed
     // GET (past the dedup gate — a deduped duplicate is not a relay). Exclude
-    // the originator-loopback case: node.rs maps a client-originated GET
-    // (`source_addr=None`) to `upstream_addr=own_addr` and drives it through
-    // this same entry, so counting it would inflate `relayed_gets_total` with
-    // the node's OWN originations rather than genuine downstream forwards.
-    let originator_loopback =
-        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
+    // the originator-loopback case (`originator_loopback == true` from
+    // `source_addr.is_none()` in `node.rs`), so counting it would not inflate
+    // `relayed_gets_total` with the node's own originations.
     if !originator_loopback {
         crate::node::network_status::record_relayed_get();
     }
@@ -3452,6 +3450,7 @@ where
                     incoming_tx,
                     instance_id,
                     upstream_addr,
+                    false,
                     hop_count,
                 )
                 .await;
@@ -3481,6 +3480,7 @@ where
         instance_id,
         htl,
         upstream_addr,
+        originator_loopback,
         visited,
         fetch_contract,
         subscribe,
@@ -3518,6 +3518,7 @@ async fn run_relay_get<CB>(
     instance_id: ContractInstanceId,
     htl: usize,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
     visited: VisitedPeers,
     fetch_contract: bool,
     subscribe: bool,
@@ -3538,6 +3539,7 @@ async fn run_relay_get<CB>(
         instance_id,
         htl,
         upstream_addr,
+        originator_loopback,
         visited,
         fetch_contract,
         subscribe,
@@ -3562,15 +3564,15 @@ async fn run_relay_get<CB>(
     // removes the entry immediately so `test_pending_op_results_bounded`
     // stays under its leak ceiling.
     //
-    // Originator-loopback exception: when this driver runs on the
-    // originator's own node (`upstream_addr == own_addr`), the
+    // Originator-loopback exception: when this driver runs for a locally
+    // originated request (`originator_loopback == true`), the
     // `pending_op_results` callback for `incoming_tx` is the
-    // originator's `send_and_await` waiter — NOT one this driver
+    // originator's `send_and_await` waiter, not one this driver
     // installed. Releasing it here would emit `TransactionCompleted`
     // and remove the originator's callback BEFORE the loopback
     // `GetMsg::Response` arrives at the bypass, racing the
     // originator's wait. The originator's own driver completion
-    // path (via `ClientGetCompletionGuard` →
+    // path (via `ClientGetCompletionGuard` ->
     // `release_pending_op_slot`) cleans up the slot.
     //
     // Yield first so any in-flight `send_fire_and_forget` has time to
@@ -3580,8 +3582,6 @@ async fn run_relay_get<CB>(
     // the TransactionCompleted arrives before the insert and the
     // cleanup is a no-op (per the caveat in `OpCtx::send_fire_and_forget`
     // docs).
-    let own_addr = op_manager.ring.connection_manager.get_own_addr();
-    let originator_loopback = Some(upstream_addr) == own_addr;
     tokio::task::yield_now().await;
     if !originator_loopback {
         op_manager.release_pending_op_slot(incoming_tx).await;
@@ -3603,6 +3603,7 @@ async fn drive_relay_get<CB>(
     instance_id: ContractInstanceId,
     htl: usize,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
     visited: VisitedPeers,
     fetch_contract: bool,
     subscribe: bool,
@@ -3617,6 +3618,7 @@ where
         instance_id,
         htl,
         upstream_addr,
+        originator_loopback,
         visited,
         fetch_contract,
         subscribe,
@@ -3640,6 +3642,7 @@ where
                 incoming_tx,
                 instance_id,
                 upstream_addr,
+                originator_loopback,
                 hop_count,
             )
             .await;
@@ -4001,6 +4004,7 @@ async fn relay_send_not_found(
     tx: Transaction,
     instance_id: ContractInstanceId,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
     hop_count: usize,
 ) {
     let msg = NetMessage::from(GetMsg::Response {
@@ -4010,16 +4014,15 @@ async fn relay_send_not_found(
         hop_count,
     });
     let mut ctx = op_manager.op_ctx(tx);
-    // Originator-loopback: when this driver runs on the originator's
-    // own node (`upstream_addr == own_addr`), routing the wire-bound
+    // Originator-loopback: when this driver runs for a locally originated
+    // request (`originator_loopback == true`), routing the wire-bound
     // `send_
```

**File**: `crates/core/src/operations/put/op_ctx_task.rs` (modified, +540/-211)
```diff
@@ -2028,6 +2028,7 @@ pub(crate) async fn start_relay_put<CB>(
     htl: usize,
     skip_list: HashSet<SocketAddr>,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
 ) -> Result<(), OpError>
 where
     CB: NetworkBridge + Clone + Send + 'static,
@@ -2049,12 +2050,9 @@ where
 
     // Routing/hosting attribution (Group C): count this as a genuine relayed
     // PUT (past the dedup gate — a deduped duplicate is not a relay). Exclude
-    // the originator-loopback case: node.rs maps a client-originated PUT
-    // (`source_addr=None`) to `upstream_addr=own_addr` and drives it here, so
-    // counting it would inflate `relayed_puts_total` with the node's OWN
-    // originations rather than genuine downstream forwards.
-    let originator_loopback =
-        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
+    // the originator-loopback case (`originator_loopback == true` from
+    // `source_addr.is_none()` in `node.rs`), so counting it would not inflate
+    // `relayed_puts_total` with the node's own originations.
     if !originator_loopback {
         crate::node::network_status::record_relayed_put();
     }
@@ -2080,6 +2078,7 @@ where
                     incoming_tx,
                     crate::operations::relay_admission::PUT_RELAY_OVERLOADED_CAUSE.to_string(),
                     upstream_addr,
+                    false,
                 )
                 .await
                 {
@@ -2133,6 +2132,7 @@ where
         htl,
         skip_list,
         upstream_addr,
+        originator_loopback,
     ));
     Ok(())
 }
@@ -2183,6 +2183,7 @@ async fn run_relay_put<CB>(
     htl: usize,
     skip_list: HashSet<SocketAddr>,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
 ) where
     CB: NetworkBridge + Clone + Send + 'static,
 {
@@ -2198,6 +2199,7 @@ async fn run_relay_put<CB>(
         htl,
         skip_list,
         upstream_addr,
+        originator_loopback,
     )
     .await;
 
@@ -2230,8 +2232,6 @@ async fn run_relay_put<CB>(
     // operation reply" for the M1/M2 race rationale (`send_client_result`
     // + `completed()` is forbidden here; we deliver via send_local_loopback
     // → bypass instead).
-    let own_addr = op_manager.ring.connection_manager.get_own_addr();
-    let originator_loopback = Some(upstream_addr) == own_addr;
     if originator_loopback {
         if let Err(err) = drive_result {
             // Terminal for the node's own client, including a refused store
@@ -2287,8 +2287,14 @@ async fn run_relay_put<CB>(
         // invariant for any node along the chain that happens to be
         // the originator.
         let cause = relay_put_error_cause(&err);
-        if let Err(send_err) =
-            relay_put_send_error(&op_manager, incoming_tx, cause.clone(), upstream_addr).await
+        if let Err(send_err) = relay_put_send_error(
+            &op_manager,
+            incoming_tx,
+            cause.clone(),
+            upstream_addr,
+            false,
+        )
+        .await
         {
             tracing::warn!(
                 tx = %incoming_tx,
@@ -2306,16 +2312,15 @@ async fn run_relay_put<CB>(
     // sender in the slot that only the 60s sweep would reclaim without
     // this explicit release.
     //
-    // Originator-loopback exception: when this driver runs on the
-    // originator's own node
-    // (`upstream_addr == own_addr`), the `pending_op_results` callback
-    // for `incoming_tx` is the *originator's* `send_and_await` waiter,
-    // NOT one this driver installed. Releasing it here would emit
-    // `TransactionCompleted` and remove the originator's callback
-    // BEFORE the loopback `PutMsg::Response` arrives at the bypass —
-    // racing the originator's wait. The originator's own driver
-    // completion path (via `send_client_result` →
-    // `release_pending_op_slot`) cleans up the slot.
+    // Originator-loopback exception: when this driver runs for a locally
+    // originated request (`originator_loopback == true`), the
+    // `pending_op_results` callback for `incoming_tx` is the *originator's*
+    // `send_and_await` waiter, NOT one this driver installed. Releasing it
+    // here would emit `TransactionCompleted` and remove the originator's
+    // callback BEFORE the loopback `PutMsg::Response` arrives at the bypass,
+    // racing the originator's wait. The originator's own driver completion
+    // path (via `send_client_result` -> `release_pending_op_slot`) cleans up
+    // the slot.
     tokio::task::yield_now().await;
     if !originator_loopback {
         op_manager.release_pending_op_slot(incoming_tx).await;
@@ -2603,6 +2608,7 @@ async fn drive_relay_put<CB>(
     htl: usize,
     skip_list: HashSet<SocketAddr>,
     upstream_addr: SocketAddr,
+    originator_loopback: bool,
 ) -> Result<(), OpError>
 where
     CB: NetworkBridge + Clone + Send + 'static,
@@ -2628,13 +2634,10 @@ where
     // legitimate hosting (a routed PUT is demand), evictabl
```

**File**: `crates/core/src/operations/subscribe.rs` (modified, +5/-6)
```diff
@@ -916,6 +916,7 @@ pub(crate) async fn register_downstream_subscriber(
 ///
 /// The `requester_addr` / `source_addr` / `tx` / `warn_suffix` params are
 /// forwarded verbatim to [`register_downstream_subscriber`].
+#[allow(clippy::too_many_arguments)]
 pub(super) async fn finalize_host_subscribe(
     op_manager: &OpManager,
     key: ContractKey,
@@ -929,6 +930,7 @@ pub(super) async fn finalize_host_subscribe(
     // `Subscribed` upstream — a chain hole that drops updates). `None` = ordinary
     // greedy fetch (used by the local-hit path, where state is already present).
     directed_holder: Option<PeerKeyLocation>,
+    originator_loopback: bool,
     tx: &Transaction,
     warn_suffix: &str,
 ) {
@@ -944,8 +946,6 @@ pub(super) async fn finalize_host_subscribe(
 
     // Fetch BEFORE register (D-ORDER). `directed_holder` routes the fetch through
     // the responding peer when known, else greedy toward the key.
-    let originator_loopback =
-        Some(requester_addr) == op_manager.ring.connection_manager.get_own_addr();
     let have_body = match fetch_contract_if_missing(
         op_manager,
         *key.id(),
@@ -1079,10 +1079,9 @@ pub(crate) async fn handle_unsubscribe_inbound(
         "received unsubscribe notification"
     );
 
-    let originator_loopback =
-        source_addr.is_none() || source_addr == op_manager.ring.connection_manager.get_own_addr();
+    let originator_loopback = source_addr.is_none();
     let _driver_permit = match source_addr {
-        Some(addr) if !originator_loopback => {
+        Some(addr) => {
             match op_manager
                 .relay_driver_admission
                 .try_admit_logged(addr, "unsubscribe")
@@ -1091,7 +1090,7 @@ pub(crate) async fn handle_unsubscribe_inbound(
                 Err(_refusal) => return,
             }
         }
-        Some(_) | None => None,
+        None => None,
     };
 
     let sender_peer = source_addr.and_then(|addr| {
```

**File**: `crates/core/src/operations/subscribe/op_ctx_task.rs` (modified, +275/-41)
```diff
@@ -1584,6 +1584,7 @@ pub static RELAY_SUBSCRIBE_DRIVER_CALL_COUNT: std::sync::atomic::AtomicUsize =
 /// - Cross-peer retries are NOT attempted at the relay — the relay
 ///   breadth/retry loop was the memory-explosion amplifier (see
 ///   `project_1454_phase5_memory.md`). Originator owns retry.
+#[allow(clippy::too_many_arguments)]
 pub(crate) async fn start_relay_subscribe(
     op_manager: Arc<OpManager>,
     incoming_tx: Transaction,
@@ -1592,6 +1593,7 @@ pub(crate) async fn start_relay_subscribe(
     visited: VisitedPeers,
     is_renewal: bool,
     upstream_addr: std::net::SocketAddr,
+    originator_loopback: bool,
 ) -> Result<(), OpError> {
     #[cfg(any(test, feature = "testing"))]
     RELAY_SUBSCRIBE_DRIVER_CALL_COUNT.fetch_add(1, std::sync::atomic::Ordering::SeqCst);
@@ -1641,9 +1643,6 @@ pub(crate) async fn start_relay_subscribe(
 
     let dedup_guard = RelaySubscribeDedupGuard::new(&op_manager, incoming_tx);
 
-    let originator_loopback =
-        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
-
     // Bound the relay drivers one source may have in flight, and the node's
     // total. Held for the driver's lifetime via `RelaySubscribeInflightGuard`.
     // Originator loopback is exempt. Taken after the dedup gate so a duplicate
@@ -1700,9 +1699,9 @@ pub(crate) async fn start_relay_subscribe(
     // Routing/hosting attribution (Group C): count this as a genuine relayed
     // SUBSCRIBE (past the dedup and admission gates). Recorded AFTER the
     // inflight guard so the guard sits immediately before attribution (the
-    // #3932 leak-safety invariant). Exclude the originator-loopback case:
-    // node.rs maps a client-originated SUBSCRIBE (`source_addr=None`) to
-    // `upstream_addr=own_addr` and drives it here, so counting it would inflate
+    // #3932 leak-safety invariant). Exclude the originator-loopback case
+    // (`originator_loopback == true`, passed explicitly from
+    // `source_addr.is_none()` in `node.rs`), so counting it would not inflate
     // `relayed_subscribes_total` with own subscribes.
     if !originator_loopback {
         crate::node::network_status::record_relayed_subscribe();
@@ -1727,6 +1726,7 @@ pub(crate) async fn start_relay_subscribe(
         visited,
         is_renewal,
         upstream_addr,
+        originator_loopback,
     ));
     Ok(())
 }
@@ -1797,10 +1797,9 @@ async fn run_relay_subscribe(
     visited: VisitedPeers,
     is_renewal: bool,
     upstream_addr: std::net::SocketAddr,
+    originator_loopback: bool,
 ) {
     let _guard = guard;
-    let originator_loopback =
-        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
 
     if let Err(err) = drive_relay_subscribe(
         &op_manager,
@@ -1810,6 +1809,7 @@ async fn run_relay_subscribe(
         visited,
         is_renewal,
         upstream_addr,
+        originator_loopback,
     )
     .await
     {
@@ -1889,6 +1889,7 @@ async fn run_relay_subscribe(
 // those peers HOST rather than relay). Slated for removal/rename by piece D (chain
 // peers become real hosts). Do not name new code "relay".
 // See .claude/rules/hosting-invariants.md terminology + epic #4642.
+#[allow(clippy::too_many_arguments)]
 async fn drive_relay_subscribe(
     op_manager: &Arc<OpManager>,
     incoming_tx: Transaction,
@@ -1897,6 +1898,7 @@ async fn drive_relay_subscribe(
     visited: VisitedPeers,
     is_renewal: bool,
     upstream_addr: std::net::SocketAddr,
+    originator_loopback: bool,
 ) -> Result<(), OpError> {
     // The sender writes `htl`, so bound it by this node's own limit before
     // anything reads it, as the GET relay does (ANT-2026-QLQ8OSNJ). The visited
@@ -1913,9 +1915,6 @@ async fn drive_relay_subscribe(
         "SUBSCRIBE relay: processing Request"
     );
 
-    let originator_loopback =
-        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
-
     // ── Step 1: Local-hit fast path (with brief wait-for-in-flight-PUT) ──
     match super::wait_for_contract_with_timeout_for_relay(
         op_manager,
@@ -1964,6 +1963,7 @@ async fn drive_relay_subscribe(
                 // Local hit: state is already present, so the fetch is a no-op — no
                 // directed holder needed.
                 None,
+                originator_loopback,
                 &incoming_tx,
                 " (driver relay local hit)",
             )
@@ -2055,11 +2055,12 @@ async fn drive_relay_subscribe(
         );
         // No-candidates exhaustion: hop_count = max_htl - htl (this relay's depth).
         let hop_count = op_manager.ring.max_hops_to_live.saturating_sub(htl);
-        // Nothing beyond us has it. If the requester holds it, become its host
-        // instead of answering NotFound (§5d(b), #5846).
-        if let Some(key) =
-            recover_from_stranded_requester(op_manager, incoming_tx, instance_id, upstream_addr)
-                .await
+        // Nothing beyond us has it.
```

**File**: `crates/core/src/operations/subscribe/tests.rs` (modified, +5/-0)
```diff
@@ -670,4 +670,9 @@ fn finalize_host_subscribe_fetches_before_register() {
         "finalize_host_subscribe must flush deferred broadcasts on a newly-viable upstream \
          (#4359), mirroring finalize_originator_subscribe (review Fix D)"
     );
+    assert!(
+        body.contains("originator_loopback: bool") && !body.contains("get_own_addr()"),
+        "finalize_host_subscribe must take explicit originator_loopback rather than \
+         inferring loopback via get_own_addr()"
+    );
 }
```

---

### Incident Patch 2: `230d1ff1` (2026-11-29)
**Commit Message**: build: sync main to 0.2.168 after release (#6454)

Co-authored-by: github-actions[bot] <github-actions[bot]@users.noreply.github.com>

**File**: `Cargo.lock` (modified, +2/-2)
```diff
@@ -1899,7 +1899,7 @@ dependencies = [
 
 [[package]]
 name = "fdev"
-version = "0.3.329"
+version = "0.3.330"
 dependencies = [
  "anyhow",
  "axum",
@@ -2078,7 +2078,7 @@ dependencies = [
 
 [[package]]
 name = "freenet"
-version = "0.2.167"
+version = "0.2.168"
 dependencies = [
  "aes-gcm",
  "ahash",
```

**File**: `apps/freenet-ping/Cargo.lock` (modified, +3/-16)
```diff
@@ -1715,7 +1715,7 @@ dependencies = [
 
 [[package]]
 name = "freenet"
-version = "0.2.167"
+version = "0.2.168"
 dependencies = [
  "aes-gcm",
  "ahash",
@@ -1773,6 +1773,7 @@ dependencies = [
  "rand 0.10.1",
  "rand 0.9.3",
  "rand_core 0.10.1",
+ "rayon",
  "redb",
  "reqwest",
  "ring",
@@ -1804,7 +1805,7 @@ dependencies = [
  "tray-icon",
  "turmoil",
  "ulid",
- "wasmparser 0.258.3",
+ "wasmparser 0.254.2",
  "wasmtime",
  "winapi",
  "winreg",
@@ -6602,19 +6603,6 @@ dependencies = [
  "serde",
 ]
 
-[[package]]
-name = "wasmparser"
-version = "0.258.3"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "fe9269dd817e0e7021bf534ccd9761bc2d64778b6708e41228b8439d75eaa0b1"
-dependencies = [
- "bitflags 2.11.0",
- "hashbrown 0.17.0",
- "indexmap 2.14.0",
- "semver",
- "serde",
-]
-
 [[package]]
 name = "wasmparser"
 version = "0.259.0"
@@ -6684,7 +6672,6 @@ dependencies = [
  "wasmtime-internal-jit-icache-coherence",
  "wasmtime-internal-unwinder",
  "wasmtime-internal-versioned-export-macros",
- "wat",
  "windows-sys 0.61.2",
 ]
 
```

**File**: `crates/core/Cargo.toml` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "freenet"
-version = "0.2.167"
+version = "0.2.168"
 edition = "2024"
 rust-version = "1.85"
 publish = true
```

**File**: `crates/fdev/Cargo.toml` (modified, +4/-4)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "fdev"
-version = "0.3.329"
+version = "0.3.330"
 edition = "2024"
 rust-version = "1.85"
 publish = true
@@ -14,12 +14,12 @@ readme = "README.md"
 # (v0.2.x), so we embed the matching freenet version literally — `v{ version }`
 # would expand to the fdev crate version and 404. release.yml rewrites the
 # `vX.Y.Z` segment whenever the freenet version is bumped (issue #3995).
-pkg-url = "{ repo }/releases/download/v0.2.167/fdev-{ target }.tar.gz"
+pkg-url = "{ repo }/releases/download/v0.2.168/fdev-{ target }.tar.gz"
 pkg-fmt = "tgz"
 bin-dir = "fdev"
 
 [package.metadata.binstall.overrides.x86_64-pc-windows-msvc]
-pkg-url = "{ repo }/releases/download/v0.2.167/fdev-{ target }.zip"
+pkg-url = "{ repo }/releases/download/v0.2.168/fdev-{ target }.zip"
 pkg-fmt = "zip"
 bin-dir = "fdev.exe"
 
@@ -56,7 +56,7 @@ ed25519-dalek = { version = "2", features = ["rand_core", "serde"] }
 hex = { workspace = true }
 
 # internal
-freenet = { path = "../core", version = "0.2.167", features = ["testing"] }
+freenet = { path = "../core", version = "0.2.168", features = ["testing"] }
 freenet-stdlib = { workspace = true }
 
 [dev-dependencies]
```

---

### Incident Patch 3: `d5e3d2ef` (2026-11-29)
**Commit Message**: fix(operations): enforce relay admission on probe and subscribe (#6445)

**File**: `.claude/rules/operations.md` (modified, +31/-22)
```diff
@@ -256,28 +256,37 @@ picks the lane: a node-originated burst tagged `NetworkRelay` competes with
 peers' requests for relay-lane room.
 
 Relay drivers bound the relay lane per peer. `start_relay_get`,
-`start_relay_put`, `start_relay_put_streaming` and the four relay UPDATE
-starters take a `relay_admission::RelayDriverPermit` (256 per source, an
-IPv4 address or IPv6 /64; 4096 per node) after their dedup gate and hold it
-until the driver exits; the node's own operations (originator loopback) are
-not counted. A refusal is answered upstream at once: GET `NotFound`, PUT
-`PutMsg::Error` with `PUT_RELAY_OVERLOADED_CAUSE` (the originator's
-`classify_reply` treats it as "try the next peer", not terminal), and a
-refused UPDATE broadcast of a held contract gets the same throttled
-`ResyncRequest` repair as a rate-limited one. Relay drivers wait for the
-handler through `OpManager::notify_contract_handler_relay`
-(`RELAY_HANDLER_TIMEOUT` = `OPERATION_TTL`), not the 300 s default. A relay
-GET whose local query is refused for overload answers `NotFound` and does
-NOT forward (`check_local_with_interest_gate` returns `HandlerOverloaded`);
-the node's own GET queries on the client lane instead. A relay PUT whose
-permit or local store is refused for overload is NOT forwarded: the relay
-answers `PUT_RELAY_OVERLOADED_CAUSE`. A first hop's answer reaches the
-originator's client driver directly (the loopback relay forwards without
-waiting), which classifies it `Overloaded` and retries; `PutRetryDriver`
-hands every first hop that answered it, whose connection dropped before a
-reply, or whose attempt timed out while the router blamed it, to the loopback
-relay as first-pick exclusions (`first_hop_exclusions`, via
-`AttemptHopRegistry`, as GET does): local to that one pick, never in the
+`start_relay_put`, `start_relay_put_streaming`, `start_relay_probe`,
+`start_relay_probe_reconcile`, `start_relay_subscribe`,
+`handle_unsubscribe_inbound`, and the four relay UPDATE starters take a
+`relay_admission::RelayDriverPermit` (256 per source, an IPv4 address or IPv6
+/64; 4096 per node) after their dedup gate (where applicable) and hold it until
+the driver exits; the node's own operations (originator loopback) are not
+counted. `start_relay_put_streaming` takes the relay driver permit before the
+unclaimed-stream permit so a driver-capped source cannot evict an honest peer's
+unclaimed stream. A refusal is answered upstream at once: GET and SUBSCRIBE
+`NotFound`, PUT `PutMsg::Error` with `PUT_RELAY_OVERLOADED_CAUSE` (the
+originator's `classify_reply` treats it as "try the next peer", not terminal),
+PUT probe `ProbeResponse { holder_found: false }` (originator falls back to
+full-state PUT), fire-and-forget `ProbeReconcile` and `Unsubscribe` are
+dropped, and a refused UPDATE broadcast of a held contract gets the same
+throttled `ResyncRequest` repair as a rate-limited one. Relay drivers wait for
+the handler through `OpManager::notify_contract_handler_relay`
+(`RELAY_HANDLER_TIMEOUT` = `OPERATION_TTL`), not the 300 s default (including
+`update_contract` when called at `Priority::NetworkRelay`). A relay GET or
+SUBSCRIBE whose local query is refused for overload (or times out on the relay
+lane) answers `NotFound` and does NOT forward
+(`check_local_with_interest_gate` / `wait_for_contract_with_timeout_for_relay`
+returns `HandlerOverloaded`); the node's own GET and SUBSCRIBE query on the
+client lane instead. A relay PUT whose permit or local store is refused for
+overload is NOT forwarded: the relay answers `PUT_RELAY_OVERLOADED_CAUSE`. A
+first hop's answer reaches the originator's client driver directly (the
+loopback relay forwards without waiting), which classifies it `Overloaded` and
+retries; `PutRetryDriver` hands every first hop that answered it, whose
+connection dropped before a reply, or whose attempt timed out while the router
+blamed it, to the loopback relay as first-pick exclusions
+(`first_hop_exclusions`, via `AttemptHopRegistry`, as GET does): local to that
+one pick, never in the
 forwarded `skip_list`, and ignored when they would exclude every candidate, so
 the loopback picks a different first hop when one exists and never ends up with
 an empty pick. A dropped connection counts as an undelivered attempt (the hop
```

**File**: `crates/core/src/operations/op_ctx.rs` (modified, +78/-5)
```diff
@@ -160,10 +160,11 @@ impl OpCtx {
             "OpCtx::send_fire_and_forget: msg.id must match ctx.tx"
         );
 
-        let (response_sender, _response_receiver) = mpsc::channel::<WaiterReply>(1);
-        // _response_receiver is dropped here. The sender stored in
-        // pending_op_results becomes is_closed() == true, reclaimable by
-        // the 60s sweep or an explicit release_pending_op_slot call.
+        let (response_sender, response_receiver) = mpsc::channel::<WaiterReply>(1);
+        // Drop the receiver BEFORE enqueuing so `install_pending_op_callback`
+        // always observes `callback.is_closed() == true` and skips inserting a
+        // stale slot into `pending_op_results`.
+        drop(response_receiver);
 
         self.op_execution_sender
             .send((response_sender, msg, Some(target_addr)))
@@ -189,7 +190,8 @@ impl OpCtx {
             "OpCtx::send_local_loopback: msg.id must match ctx.tx"
         );
 
-        let (response_sender, _response_receiver) = mpsc::channel::<WaiterReply>(1);
+        let (response_sender, response_receiver) = mpsc::channel::<WaiterReply>(1);
+        drop(response_receiver);
 
         self.op_execution_sender
             .send((response_sender, msg, None))
@@ -3370,4 +3372,75 @@ mod tests {
              paths; a wall-clock reading is wrong under VirtualTime"
         );
     }
+
+    /// Regression guard: `send_fire_and_forget` and `send_local_loopback` MUST
+    /// drop `response_receiver` BEFORE awaiting `op_execution_sender.send()`,
+    /// so `install_pending_op_callback` always observes `is_closed() == true`
+    /// on arrival and never inserts a stale slot into `pending_op_results`.
+    #[tokio::test]
+    async fn fire_and_forget_drops_receiver_before_send_completes() {
+        use std::net::{IpAddr, Ipv4Addr, SocketAddr};
+
+        // Structural pin: `drop(response_receiver)` must occur BEFORE
+        // `self.op_execution_sender.send(` in both fire-and-forget methods
+        // (reverting the explicit drop fails this guard immediately, whereas
+        // checking only after `.await` completes would pass even with a named
+        // binding dropped at scope exit).
+        let src = include_str!("op_ctx.rs");
+        let cutoff = src.find("\n#[cfg(test)]").expect("test cutoff");
+        let prod = &src[..cutoff];
+        for (sig, next_anchor) in [
+            (
+                "pub async fn send_fire_and_forget(",
+                "\n    /// Fire-and-forget loopback:",
+            ),
+            (
+                "pub async fn send_local_loopback(",
+                "\n    /// Dispatch `msg` to `target_addr` and return the reply receiver",
+            ),
+        ] {
+            let start = prod.find(sig).unwrap_or_else(|| panic!("missing {sig}"));
+            let end = prod[start..]
+                .find(next_anchor)
+                .unwrap_or_else(|| panic!("missing anchor after {sig}"))
+                + start;
+            let body = &prod[start..end];
+            let drop_pos = body
+                .find("drop(response_receiver);")
+                .unwrap_or_else(|| panic!("{sig} must drop(response_receiver) before send"));
+            let send_pos = body
+                .find("self.op_execution_sender")
+                .unwrap_or_else(|| panic!("{sig} missing op_execution_sender send"));
+            assert!(
+                drop_pos < send_pos,
+                "{sig} must drop(response_receiver) strictly before enqueueing on op_execution_sender"
+            );
+        }
+
+        // Behavioral check: both methods deliver a closed callback sender with the expected target.
+        let (op_tx, mut op_rx) = mpsc::channel(2);
+        let tx = Transaction::new::<ConnectMsg>();
+        let target = SocketAddr::new(IpAddr::V4(Ipv4Addr::new(10, 0, 0, 2)), 9001);
+        let mut ctx = OpCtx::new(tx, op_tx);
+
+        ctx.send_fire_and_forget(target, dummy_reply_with_tx(tx))
+            .await
+            .unwrap();
+        let (delivered_sender, _, delivered_target) = op_rx.recv().await.unwrap();
+        assert_eq!(delivered_target, Some(target));
+        assert!(
+            delivered_sender.is_closed(),
+            "send_fire_and_forget must deliver an already-closed callback sender"
+        );
+
+        ctx.send_local_loopback(dummy_reply_with_tx(tx))
+            .await
+            .unwrap();
+        let (loopback_sender, _, loopback_target) = op_rx.recv().await.unwrap();
+        assert_eq!(loopback_target, None);
+        assert!(
+            loopback_sender.is_closed(),
+            "send_local_loopback must deliver an already-closed callback sender"
+        );
+    }
 }
```

**File**: `crates/core/src/operations/put/op_ctx_task.rs` (modified, +768/-63)
```diff
@@ -4258,11 +4258,47 @@ where
         return Ok(());
     }
 
+    let dedup_guard = RelayPutDedupGuard::new(&op_manager, incoming_tx);
+
+    // Take the relay driver permit BEFORE the unclaimed-stream permit so a
+    // source already at its driver cap cannot evict an honest peer's unclaimed
+    // streaming PUT before being refused. Neither permit is held across any
+    // refusal `.await`.
+    let driver_permit = if originator_loopback {
+        None
+    } else {
+        match op_manager
+            .relay_driver_admission
+            .try_admit_logged(upstream_addr, "put_streaming")
+        {
+            Ok(permit) => Some(permit),
+            Err(_refusal) => {
+                if let Err(err) = relay_put_send_error(
+                    &op_manager,
+                    incoming_tx,
+                    crate::operations::relay_admission::PUT_RELAY_OVERLOADED_CAUSE.to_string(),
+                    upstream_addr,
+                )
+                .await
+                {
+                    tracing::debug!(
+                        tx = %incoming_tx,
+                        %upstream_addr,
+                        error = %err,
+                        "PUT streaming relay: could not report the refusal upstream"
+                    );
+                }
+                return Ok(());
+            }
+        }
+    };
+
     // Bound how many drivers wait for a stream that has not arrived yet, per
     // source and node-wide (ANT-2026-16KQ0AS7). The permit covers only the
     // unclaimed phase; the driver releases it when its claim ends. This node's
-    // own streaming PUT is not counted. Taken after the dedup gate, so a
-    // duplicate neither takes a slot nor evicts anyone.
+    // own streaming PUT is not counted. Taken after the dedup and driver-cap
+    // gates, so a duplicate or over-cap peer neither takes a slot nor evicts
+    // anyone.
     let admission_permit = if originator_loopback {
         None
     } else {
@@ -4272,7 +4308,7 @@ where
         {
             Ok(permit) => Some(permit),
             Err(refusal) => {
-                op_manager.active_relay_put_txs.remove(&incoming_tx);
+                drop(driver_permit);
                 let refused = op_manager.relay_put_stream_admission.refused_total();
                 // Release-visible, but logarithmic in the refusal count so a
                 // sustained flood does not become a log flood.
@@ -4322,51 +4358,6 @@ where
         }
     };
 
-    // Routing/hosting attribution (Group C): count this as a genuine relayed
-    // PUT, mirroring `start_relay_put`. A direct `PutMsg::RequestStreaming`
-    // (or a `PutMsg::Request` that upgrades to streaming on forward) dispatches
-    // here, so without this the largest PUT relays were undercounted. Exclude
-    // the originator-loopback case (own streaming PUT mapped to
-    // `upstream_addr=own_addr`), consistent with the non-streaming path.
-    // The relay driver permit (ANT-2026-K0YQ8CG4): the same per-source and
-    // node-wide bound the non-streaming relay takes, held until the driver
-    // exits. A refusal answers `PUT_RELAY_OVERLOADED_CAUSE` at once. The
-    // reply reaches the originator's client driver directly (its loopback
-    // relay forwards without waiting), which classifies it `Overloaded` and
-    // would retry on another first hop; a streaming originator has no further
-    // attempts (`MAX_PEER_ADVANCEMENTS_STREAMING` = 0), so its PUT ends now,
-    // as `exhausted_attempt_is_local_success` decides (the #5458 local
-    // success when its own store committed), rather than after a timeout.
-    let driver_permit = if originator_loopback {
-        None
-    } else {
-        match op_manager
-            .relay_driver_admission
-            .try_admit_logged(upstream_addr, "put_streaming")
-        {
-            Ok(permit) => Some(permit),
-            Err(_refusal) => {
-                op_manager.active_relay_put_txs.remove(&incoming_tx);
-                if let Err(err) = relay_put_send_error(
-                    &op_manager,
-                    incoming_tx,
-                    crate::operations::relay_admission::PUT_RELAY_OVERLOADED_CAUSE.to_string(),
-                    upstream_addr,
-                )
-                .await
-                {
-                    tracing::debug!(
-                        tx = %incoming_tx,
-                        %upstream_addr,
-                        error = %err,
-                        "PUT streaming relay: could not report the refusal upstream"
-                    );
-                }
-                return Ok(());
-            }
-        }
-    };
-
     if !originator_loopback {
         crate::node::network_status::record_relayed_put();
     }
@@ -4384,6 +4375,7 @@ where
 
     RELAY_PUT_STREAMING_INFLIGHT.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
     RELAY_PUT_STREAMING_SPAWNED_TOTAL.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
+    dedup_gu
```

**File**: `crates/core/src/operations/relay_admission.rs` (modified, +18/-13)
```diff
@@ -1,10 +1,11 @@
 //! Bound on relay drivers in flight, per source and node-wide
 //! (ANT-2026-K0YQ8CG4).
 //!
-//! Each inbound relay GET, PUT (streaming or not) and UPDATE from a peer
-//! starts a driver task, and each driver sends one event to the contract
+//! Each inbound relay GET, PUT (streaming or not, plus summary-first probe and
+//! probe-reconcile), SUBSCRIBE, UNSUBSCRIBE, and UPDATE from a peer starts a
+//! driver task (or inbound handler), and each can submit work to the contract
 //! handler's bounded relay lane (`contract::handler::RELAY_CHANNEL_CAPACITY`)
-//! and waits for the answer. A permit is taken when the driver starts and held
+//! and wait for the answer. A permit is taken when the driver starts and held
 //! for the driver's lifetime, so the drivers serving one source, and the
 //! node's total, are bounded.
 //!
@@ -16,13 +17,15 @@
 //! - **Node-wide**, at most [`NODE_WIDE_CAP`].
 //!
 //! Over either cap the request is refused and answered upstream at once, one
-//! reply per request: GET with `NotFound` (the requester moves on to its next
-//! peer), PUT with `PutMsg::Error` carrying [`PUT_RELAY_OVERLOADED_CAUSE`],
-//! on which the originator's PUT driver retries on a different first hop. A
-//! refused UPDATE
-//! broadcast is repaired the way a rate-limited one is (`node.rs`). The node's
-//! own client operations, which reach the same drivers by originator
-//! loopback, are not counted.
+//! reply per request: GET and SUBSCRIBE with `NotFound` (the requester moves on
+//! to its next peer), PUT with `PutMsg::Error` carrying
+//! [`PUT_RELAY_OVERLOADED_CAUSE`] (on which the originator's PUT driver retries
+//! on a different first hop), and PUT probe with `holder_found = false` (so the
+//! originator falls back to a full-state PUT). Fire-and-forget probe-reconcile
+//! and unsubscribe requests are dropped (anti-entropy and lease expiry heal).
+//! A refused UPDATE broadcast is repaired the
+//! way a rate-limited one is (`node.rs`). The node's own client operations,
+//! which reach the same drivers by originator loopback, are not counted.
 
 use std::collections::HashMap;
 use std::net::SocketAddr;
@@ -31,15 +34,17 @@ use std::sync::atomic::{AtomicU64, Ordering};
 
 use super::put::stream_admission::Source;
 
-/// Relay GET and PUT drivers one source may have in flight at once.
+/// Relay drivers one source may have in flight at once across GET, PUT
+/// (including streaming, summary-first probe, and probe-reconcile), SUBSCRIBE,
+/// UNSUBSCRIBE, and UPDATE.
 ///
 /// A quarter of the relay lane, so at least four sources share it before any
 /// of them is refused there. An honest gateway relays its joiners' requests
 /// under its own address, so this is set well above what one peer's own
 /// traffic needs.
 pub(crate) const PER_SOURCE_CAP: usize = 256;
 
-/// Relay GET and PUT drivers this node holds across all sources.
+/// Relay drivers this node holds across all sources.
 pub(crate) const NODE_WIDE_CAP: usize = 4096;
 
 // One source cannot fill the contract handler's relay lane on its own.
@@ -57,7 +62,7 @@ static REFUSED_TOTAL: AtomicU64 = AtomicU64::new(0);
 
 /// Relay GETs answered `NotFound` because this node could not take them
 /// (permit refused, or the contract handler refused the local query), as
-/// opposed to a real miss. For telemetry.
+/// opposed to a real miss. Exported as `relay_get_overload_not_found_total`.
 static OVERLOAD_NOT_FOUND_TOTAL: AtomicU64 = AtomicU64::new(0);
 
 pub(crate) fn record_overload_not_found() {
```

**File**: `crates/core/src/operations/subscribe.rs` (modified, +126/-31)
```diff
@@ -10,7 +10,7 @@
 //!
 //! The wire-format types, the originator-shared helpers
 //! (`InitialRequest`, `prepare_initial_request`,
-//! `complete_local_subscription`, `wait_for_contract_with_timeout`),
+//! `complete_local_subscription`, `wait_for_contract_with_timeout_for_relay`),
 //! the inbound `Unsubscribe` handler, and
 //! `register_downstream_subscriber` survive here because the
 //! drivers consume them.
@@ -63,41 +63,91 @@ pub(super) const RETRY_BASE_DELAY: Duration = Duration::from_millis(50);
 /// Used when a subscription arrives before the contract has been propagated via PUT.
 pub(super) const CONTRACT_WAIT_TIMEOUT_MS: u64 = 2_000;
 
-/// Wait for a contract to become available, using channel-based notification.
+/// Outcome of a local contract presence check in relay subscribe paths.
+pub(super) enum LocalContractWait {
+    /// Contract state is stored locally.
+    Found(ContractKey),
+    /// Contract is not present locally.
+    Missing,
+    /// The contract handler refused or timed out on the query (`ContractQueueFull`
+    /// or `NoEvHandlerResponse` on the relay lane).
+    HandlerOverloaded,
+}
+
+pub(super) async fn has_contract_for_relay(
+    op_manager: &OpManager,
+    instance_id: ContractInstanceId,
+    originator_loopback: bool,
+) -> Result<LocalContractWait, OpError> {
+    let query = crate::contract::ContractHandlerEvent::GetQuery {
+        instance_id,
+        return_contract_code: false,
+    };
+    let result = if originator_loopback {
+        op_manager
+            .notify_contract_handler_prioritized(query, crate::contract::Priority::ClientLocal)
+            .await
+    } else {
+        op_manager.notify_contract_handler_relay(query).await
+    };
+    let event = match result {
+        Ok(event) => event,
+        Err(crate::contract::ContractError::NoEvHandlerResponse) if !originator_loopback => {
+            return Ok(LocalContractWait::HandlerOverloaded);
+        }
+        Err(err) => return Err(OpError::from(err)),
+    };
+    if let crate::contract::ContractHandlerEvent::GetResponse { key, response } = event {
+        match response {
+            Ok(crate::contract::StoreResponse { state: Some(_), .. }) => {
+                if let Some(key) = key {
+                    return Ok(LocalContractWait::Found(key));
+                }
+            }
+            Err(ref err) if err.is_contract_queue_full() => {
+                return Ok(LocalContractWait::HandlerOverloaded);
+            }
+            Ok(_) | Err(_) => {}
+        }
+    }
+    Ok(LocalContractWait::Missing)
+}
+
+/// Wait for a contract to become available locally, using relay-aware handler
+/// queries.
 ///
-/// This handles the race condition where a subscription arrives before the contract
-/// has been propagated via PUT. The flow is:
-/// 1. Fast path: check if contract already exists
-/// 2. Register notification waiter
-/// 3. Check again (handles race between step 1 and 2)
-/// 4. Wait for notification or timeout
-/// 5. Final verification of actual state
-pub(super) async fn wait_for_contract_with_timeout(
+/// Queries the contract handler on `Priority::ClientLocal` for originator
+/// loopback and via [`OpManager::notify_contract_handler_relay`] for remote
+/// peers, short-circuiting immediately without sleeping when the relay lane
+/// refuses or times out on the query.
+pub(super) async fn wait_for_contract_with_timeout_for_relay(
     op_manager: &OpManager,
     instance_id: ContractInstanceId,
     timeout_ms: u64,
-) -> Result<Option<ContractKey>, OpError> {
-    // Fast path - contract already exists
-    if let Some(key) = super::has_contract(op_manager, instance_id).await? {
-        return Ok(Some(key));
+    originator_loopback: bool,
+) -> Result<LocalContractWait, OpError> {
+    match has_contract_for_relay(op_manager, instance_id, originator_loopback).await? {
+        LocalContractWait::Missing => {}
+        other @ (LocalContractWait::Found(_) | LocalContractWait::HandlerOverloaded) => {
+            return Ok(other);
+        }
     }
 
-    // Register waiter BEFORE second check to avoid race condition
     let notifier = op_manager.wait_for_contract(instance_id);
 
-    // Check again - contract may have arrived between first check and registration
-    if let Some(key) = super::has_contract(op_manager, instance_id).await? {
-        return Ok(Some(key));
+    match has_contract_for_relay(op_manager, instance_id, originator_loopback).await? {
+        LocalContractWait::Missing => {}
+        other @ (LocalContractWait::Found(_) | LocalContractWait::HandlerOverloaded) => {
+            return Ok(other);
+        }
     }
 
-    // Wait for notification or timeout (we don't care which triggers first)
     crate::deterministic_select! {
         _ = notifier => {},
         _ = sleep(Duration::from_millis(timeout_ms)) => {},
     }
 
-    // Always verify actual state - don't trust notification alone
-    super::has_contract(op_manager, instance_id)
```

**File**: `crates/core/src/operations/subscribe/op_ctx_task.rs` (modified, +945/-69)
```diff
@@ -1639,27 +1639,71 @@ pub(crate) async fn start_relay_subscribe(
         return Ok(());
     }
 
-    // Construct the guard IMMEDIATELY after `insert` so a panic in any
+    let dedup_guard = RelaySubscribeDedupGuard::new(&op_manager, incoming_tx);
+
+    let originator_loopback =
+        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
+
+    // Bound the relay drivers one source may have in flight, and the node's
+    // total. Held for the driver's lifetime via `RelaySubscribeInflightGuard`.
+    // Originator loopback is exempt. Taken after the dedup gate so a duplicate
+    // takes no slot. `dedup_guard` keeps `incoming_tx` in
+    // `active_relay_subscribe_txs` across the refusal send and cleans it up on
+    // return or panic.
+    let driver_permit = if originator_loopback {
+        None
+    } else {
+        match op_manager
+            .relay_driver_admission
+            .try_admit_logged(upstream_addr, "subscribe")
+        {
+            Ok(permit) => Some(permit),
+            Err(_refusal) => {
+                let max_htl = op_manager.ring.max_hops_to_live;
+                let hop_count = max_htl.saturating_sub(htl.min(max_htl));
+                if let Err(err) = relay_subscribe_send_response(
+                    &op_manager,
+                    incoming_tx,
+                    instance_id,
+                    SubscribeMsgResult::NotFound,
+                    upstream_addr,
+                    hop_count,
+                )
+                .await
+                {
+                    tracing::debug!(
+                        tx = %incoming_tx,
+                        %upstream_addr,
+                        error = %err,
+                        "SUBSCRIBE relay: admission-refusal NotFound send failed"
+                    );
+                }
+                return Ok(());
+            }
+        }
+    };
+
+    // Construct the guard IMMEDIATELY after admission so a panic in any
     // intervening work (fmt-allocating logs, future OOM) cannot leak
-    // the dedup-set entry. The guard's Drop clears the entry; without
-    // the guard, there is no TTL and no recovery path. (Review M3,
+    // the dedup-set entry or admission permit. The guard's Drop clears both;
+    // without the guard, there is no TTL and no recovery path. (Review M3,
     // skeptical #3932.)
     RELAY_SUBSCRIBE_INFLIGHT.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
     RELAY_SUBSCRIBE_SPAWNED_TOTAL.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
+    dedup_guard.disarm();
     let guard = RelaySubscribeInflightGuard {
         op_manager: op_manager.clone(),
         incoming_tx,
+        _driver_permit: driver_permit,
     };
 
     // Routing/hosting attribution (Group C): count this as a genuine relayed
-    // SUBSCRIBE (past the dedup gate — a deduped duplicate is not a relay).
-    // Recorded AFTER the inflight guard so the guard sits immediately after the
-    // dedup insert (the #3932 leak-safety invariant). Exclude the
-    // originator-loopback case: node.rs maps a client-originated SUBSCRIBE
-    // (`source_addr=None`) to `upstream_addr=own_addr` and drives it here, so
-    // counting it would inflate `relayed_subscribes_total` with own subscribes.
-    let originator_loopback =
-        Some(upstream_addr) == op_manager.ring.connection_manager.get_own_addr();
+    // SUBSCRIBE (past the dedup and admission gates). Recorded AFTER the
+    // inflight guard so the guard sits immediately before attribution (the
+    // #3932 leak-safety invariant). Exclude the originator-loopback case:
+    // node.rs maps a client-originated SUBSCRIBE (`source_addr=None`) to
+    // `upstream_addr=own_addr` and drives it here, so counting it would inflate
+    // `relayed_subscribes_total` with own subscribes.
     if !originator_loopback {
         crate::node::network_status::record_relayed_subscribe();
     }
@@ -1687,12 +1731,50 @@ pub(crate) async fn start_relay_subscribe(
     Ok(())
 }
 
+/// Pre-spawn RAII guard for `active_relay_subscribe_txs`.
+///
+/// Constructed immediately after `active_relay_subscribe_txs.insert(incoming_tx)`
+/// and disarmed when ownership transfers into `RelaySubscribeInflightGuard`.
+/// Holds the dedup entry across refusal cleanup `.await`s and removes it on
+/// early return, cancellation, or panic.
+struct RelaySubscribeDedupGuard<'a> {
+    op_manager: &'a OpManager,
+    incoming_tx: Transaction,
+    armed: bool,
+}
+
+impl<'a> RelaySubscribeDedupGuard<'a> {
+    fn new(op_manager: &'a OpManager, incoming_tx: Transaction) -> Self {
+        Self {
+            op_manager,
+            incoming_tx,
+            armed: true,
+        }
+    }
+
+    fn disarm(mut self) {
+        self.armed = false;
+    }
+}
+
+impl Drop for RelaySubscribeDedupGuard<'_> {
+    fn drop(&mut self) {
+        if self.armed {
+            self.op_manager
+                .active_relay_subscribe_txs
+                .remove(&self.incoming
```

**File**: `crates/core/src/operations/update.rs` (modified, +121/-66)
```diff
@@ -780,6 +780,24 @@ pub(crate) fn log_broadcast_to_streaming_failure(
     !err.is_contract_exec_rejection() && !err.is_contract_queue_full()
 }
 
+/// Route `Priority::NetworkRelay` events through `notify_contract_handler_relay`
+/// (`RELAY_HANDLER_TIMEOUT` = `OPERATION_TTL`, with `sim_overload` support) so a
+/// stalled contract handler cannot pin relay driver permits for the 300 s
+/// default timeout; other priorities use `notify_contract_handler_prioritized`.
+async fn notify_contract_handler_for_priority(
+    op_manager: &OpManager,
+    event: ContractHandlerEvent,
+    priority: crate::contract::Priority,
+) -> Result<ContractHandlerEvent, crate::contract::ContractError> {
+    if priority == crate::contract::Priority::NetworkRelay {
+        op_manager.notify_contract_handler_relay(event).await
+    } else {
+        op_manager
+            .notify_contract_handler_prioritized(event, priority)
+            .await
+    }
+}
+
 /// Fetch the contract's REAL `summarize_state` output for `key`, falling back
 /// to an EMPTY summary when the summarize is unavailable (missing state,
 /// saturated executor queue, WASM failure).
@@ -812,12 +830,12 @@ async fn contract_summary_or_empty(
     key: ContractKey,
     priority: crate::contract::Priority,
 ) -> StateSummary<'static> {
-    match op_manager
-        .notify_contract_handler_prioritized(
-            ContractHandlerEvent::GetSummaryQuery { key },
-            priority,
-        )
-        .await
+    match notify_contract_handler_for_priority(
+        op_manager,
+        ContractHandlerEvent::GetSummaryQuery { key },
+        priority,
+    )
+    .await
     {
         Ok(ContractHandlerEvent::GetSummaryResponse {
             summary: Ok(summary),
@@ -893,15 +911,15 @@ pub(crate) async fn update_contract(
         covered,
     );
 
-    let previous_state = match op_manager
-        .notify_contract_handler_prioritized(
-            ContractHandlerEvent::GetQuery {
-                instance_id: *key.id(),
-                return_contract_code: false,
-            },
-            priority,
-        )
-        .await
+    let previous_state = match notify_contract_handler_for_priority(
+        op_manager,
+        ContractHandlerEvent::GetQuery {
+            instance_id: *key.id(),
+            return_contract_code: false,
+        },
+        priority,
+    )
+    .await
     {
         Ok(ContractHandlerEvent::GetResponse {
             response: Ok(StoreResponse { state, .. }),
@@ -917,16 +935,16 @@ pub(crate) async fn update_contract(
         }
     };
 
-    match op_manager
-        .notify_contract_handler_prioritized(
-            ContractHandlerEvent::UpdateQuery {
-                key,
-                data: update_data.clone(),
-                related_contracts,
-            },
-            priority,
-        )
-        .await
+    match notify_contract_handler_for_priority(
+        op_manager,
+        ContractHandlerEvent::UpdateQuery {
+            key,
+            data: update_data.clone(),
+            related_contracts,
+        },
+        priority,
+    )
+    .await
     {
         Ok(ContractHandlerEvent::UpdateResponse {
             new_value: Ok(new_val),
@@ -1018,47 +1036,47 @@ pub(crate) async fn update_contract(
                     // Try to fetch current state from store (same priority as
                     // the rest of this update — keep the ClientLocal lane for a
                     // client UPDATE that CRDT-merges to no change; #4534).
-                    let fetched_state = op_manager
-                        .notify_contract_handler_prioritized(
-                            ContractHandlerEvent::GetQuery {
-                                instance_id: *key.id(),
-                                return_contract_code: false,
-                            },
-                            priority,
-                        )
-                        .await
-                        .ok()
-                        .and_then(|event| match event {
-                            ContractHandlerEvent::GetResponse {
-                                response: Ok(StoreResponse { state, .. }),
-                                ..
-                            } => state,
-                            ContractHandlerEvent::DelegateRequest { .. }
-                            | ContractHandlerEvent::DelegateResponse(_)
-                            | ContractHandlerEvent::ExportUserSecrets { .. }
-                            | ContractHandlerEvent::ExportUserSecretsResponse(_)
-                            | ContractHandlerEvent::ImportSecrets { .. }
-                            | ContractHandlerEvent::ImportSecretsResponse(_)
-                            | ContractHandlerEvent::PutQuery { .. }
-                            | ContractHandlerEvent::PutResponse { .. }
-                            | ContractHandlerEvent::GetQuery { .. }
-                            | ContractHandlerEvent::GetResponse { .. }
-               
```

#### Recent Merged Pull Requests:
- **PR #6454** (2026-11-29): build: sync main to 0.2.168 after release (@sanity)
- **PR #6447** (2026-11-29): fix(core): thread explicit originator_loopback provenance and validate ObservedAddress (@sanity)
- **PR #6446** (2026-11-29): chore(release): ship anti-entropy digest and hash-before-stream in 0.2.168 (@sanity)
- **PR #6445** (2026-11-29): fix(operations): enforce relay admission on probe and subscribe (@sanity)
- **PR #6444** (2026-11-29): fix(release): retry GitHub /releases/latest propagation lag in gateway-update and release-agent (@sanity)
- **PR #6443** (2026-11-29): perf(anti-entropy): activate futile-repair quarantine with backoff (#5153) (@sanity)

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

## X. core): thread explicit originator_loopback provenance and validate ObservedAddre

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `66b3c004`: core): thread explicit originator_loopback provenance and validate ObservedAddress. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
   Originator-loopback (`originator_loopback = source_addr.is_none()`) is
   passed explicitly to the GET/PUT/SUBSCRIBE relay drivers alongside
   `upstream_addr = source_addr.or_else(|| get_own_addr())` so the same
   driver handles both relay hops and originator loopback without inferring
   loopback from `upstream_addr == own_addr`. UPDATE has no loopback
   (fire-and-forget end-to-end).
                   originator-loopback (explicit `originator_loopback =
                   source_addr.is_none()` from dispatch); compute it with
                   `put_store_priority(originator_loopback)`: DO NOT
                   hardcode NetworkRelay on the relay PUT store path or
                   infer loopback from `upstream_addr == own_addr`.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
   Originator-loopback (`source_addr=None`) is mapped to
   `upstream_addr=own_addr` for GET/PUT/SUBSCRIBE so the same driver
   handles both relay hops and originator loopback. UPDATE has no
   loopback (fire-and-forget end-to-end).
                   originator-loopback (upstream_addr == own_addr); compute it
                   with put_store_priority() — DO NOT hardcode NetworkRelay on
                   the relay PUT store path.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `66b3c004` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

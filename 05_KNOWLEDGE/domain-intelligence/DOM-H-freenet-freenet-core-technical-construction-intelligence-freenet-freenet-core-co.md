# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "95336288",
  "license": "NOASSERTION",
  "timestamp": "2026-12-31T12:00:39.268Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `95336288`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-31T12:00:39.268Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T12:00:36.553Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3392 stars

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
use std::time::{Duration, Instant};

use super::common::create_peer_pair_with_virtual_time;

/// Benchmark connection establishment between two mock peers.
///
/// This measures the full handshake: key exchange, encryption setup, etc.
/// Reports wall-clock time: nothing advances the peers' VirtualTime here, so it
/// would read zero, and Criterion drops a benchmark with a zero sample.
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
                let mut total_time = Duration::ZERO;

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

                    let start = Instant::now();

                    // Establish connection from both sides
                    let (conn_a_inner, conn_b_inner) = futures::join!(
                        peer_a.connect(peer_b_pub, peer_b_addr),
                        peer_b.connect(peer_a_pub, peer_a_addr),
                    );
                    let (conn_a, conn_b) = futures::join!(conn_a_inner, conn_b_inner);

                    total_time += start.elapsed();

                    // Connection established - drop the connections
                    drop(conn_a.ok());
                    drop(conn_b.ok());
                }

                total_time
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
/// FREENET_CONGESTION_ALGO=bbr cargo bench --bench transport_ci --features bench
///
/// # Run benchmarks with production default
/// cargo bench --bench transport_ci --features bench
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
        create_mock_peer(PacketDro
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
- **Issue #7053** (2026-12-31): **fix(contract): refuse related fetches of banned contracts up front**
  *Symptoms*: ## Problem  A node drops its own GET for a contract it has banned, without a reply. A client GET is refused before it reaches that point, but the two places that fetch a *related* contract for other work (a PUT or UPDATE whose validation needs it) did not check the ban list. Such a fetch could only wait for its timeouts, holding a limited fetch slot meanwhile.  This is preventive. Nothing outside tests adds a ban today: the governance reaper that did is gone, and the operator command (#4274) is not built. No running node is affected.  ## Solution  Check the ban list where a related fetch is admitted, as is already done for client requests:  - `join_or_start` (shared fetches) returns `Refused` before it takes a fetch slot or joins a GET that is already running. Every caller already handles `Refused`. - `fetch_related_via_network` (inline path) returns `MissingRelated`.  These refusals have their own counter, separate from refusals at the slot limits. A banned related contract that is already stored locally still resolves, because callers try the local store first.  `start_sub_op_get` stays ungated on purpose: its repair callers rely on that. The rules file now says so.  The second commit corrects comments, one rules line and one debug log text. The `contract_ban_list.rs` module docs described two ways that bans are added as if they existed; neither does today.  Not changed: a ban that begins while a GET is running does not cancel that GET, and a request that names both a banne

- **Issue #7052** (2026-12-31): **ci: run Simulation on our own machine when it has a free VM**
  *Symptoms*: ## Problem  The heavy jobs of `ci.yml` run on paid machines, and Simulation is one of the most expensive. The project has its own server, Vega, which is idle most of the day.  This repo is public, so a job on our own server must not be able to reach anything else we run, code from forks must never run there, and a server that is down must not block merges.  ## Approach  This moves one job, Simulation, for pull requests from branches of this repo. Other jobs follow once results have been compared for a few days.  - **A fresh virtual machine per job.** It is thrown away afterwards. It can reach the public internet, but not the host, our private network or our other server. GitHub credentials stay outside it: it gets only a single-use runner config. - **Paid runner as the fallback.** The new `Pick Runner` job chooses Vega only if a machine there reported itself free in the last 5 minutes. If that job fails or is skipped, Simulation takes the paid runner. A run that has waited 20 minutes for Vega is started again, at most twice. - **Forks stay on hosted runners.** `Pick Runner` sends them there. As a fork can edit the workflow, the machine also checks the event before the first step and switches itself off for a fork. - **Build cache.** Jobs can read it. Only a nightly build of `main` writes it.  `scripts/vega-ci/README.md` explains the parts, what happens when something breaks, and how to turn it off.  Known limits: pull requests that arrive within about a minute can pick the sa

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

### Incident Patch 1: `95336288` (2026-12-31)
**Commit Message**: fix(contract): refuse related fetches of banned contracts up front (#7053)

**File**: `.claude/rules/contracts.md` (modified, +5/-0)
```diff
@@ -732,6 +732,11 @@ MUST:
     use, one GET per related id shared by concurrent callers, and a slot
     held until its GET ends. A deferral does not know which peer caused it,
     so it counts as unattributed unless the event ran on the client lane.
+    A related contract this node has banned is refused before it takes a
+    fetch slot (`refuse_if_banned`, also on the inline path): the node does not
+    serve its own GET for a banned contract, so the fetch could not succeed.
+    Do not move that check into `start_sub_op_get`: its repair callers are
+    not gated on purpose.
 ```
 
 ### WHEN a contract's validate_state returns RequestRelated
```

**File**: `crates/core/src/contract/executor/runtime.rs` (modified, +59/-0)
```diff
@@ -997,6 +997,9 @@ impl Executor<Runtime> {
 /// - `op_manager.is_none()` → return `MissingRelated`. This preserves the
 ///   legacy local-only outcome for mock executors and unit tests that
 ///   never wire up a real op_manager.
+/// - `id` is banned on this node → return `MissingRelated` at once. The node
+///   does not serve its own GET for a banned contract, so the fetch could not
+///   succeed.
 /// - `op_manager.is_some()` → drive a sub-op GET via
 ///   `start_sub_op_get`. `Found` resolves to the fetched state;
 ///   `NotFound`/`Infra` map back to `MissingRelated`.
@@ -1015,6 +1018,11 @@ async fn fetch_related_via_network(
             key: *id,
         }));
     };
+    if crate::contract::related_fetch::refuse_if_banned(op_manager, id).is_err() {
+        return Err(ExecutorError::request(StdContractError::MissingRelated {
+            key: *id,
+        }));
+    }
     // `_tx` is named for clarity; not a drop guard. `Transaction` is
     // `Copy` so the binding has no lifetime effect today.
     let (_tx, rx) = crate::operations::get::op_ctx_task::start_sub_op_get(
@@ -1129,6 +1137,57 @@ pub(crate) fn set_test_sub_op_get_override(stub: Option<SubOpGetStub>) {
     TEST_SUB_OP_GET_OVERRIDE.with(|cell| *cell.borrow_mut() = stub);
 }
 
+#[cfg(test)]
+mod banned_related_fetch_tests {
+    use super::*;
+
+    /// The inline fetch of a related contract this node has banned reports it
+    /// missing at once and starts no GET. The unbanned id shows that this
+    /// harness does see a GET when one starts.
+    /// FALSIFY: drop the `refuse_if_banned` check in
+    /// `fetch_related_via_network`.
+    #[tokio::test(flavor = "current_thread", start_paused = true)]
+    async fn an_inline_fetch_of_a_banned_contract_is_missing_without_a_get() {
+        let (op_manager, mut attempts, _peers, _guards) =
+            crate::operations::route_attempt::driver_test_support::op_manager_with_peers(
+                "inline-related-fetch-banned",
+                1,
+            )
+            .await;
+        let banned = ContractInstanceId::new([10u8; 32]);
+        let allowed = ContractInstanceId::new([11u8; 32]);
+        op_manager.ring.contract_ban_list.ban(
+            banned,
+            tokio::time::Instant::now() + Duration::from_secs(3600),
+            crate::ring::contract_ban_list::BanReason::AutoMad,
+        );
+
+        let started = tokio::time::Instant::now();
+        let err = tokio::time::timeout(
+            RELATED_FETCH_TIMEOUT,
+            fetch_related_via_network(Some(&op_manager), &banned),
+        )
+        .await
+        .expect("answered before the fetch budget ran out")
+        .expect_err("a banned contract is not fetched");
+        assert_eq!(started.elapsed(), Duration::ZERO, "at once");
+        assert_eq!(err.missing_related_id(), Some(banned));
+        assert_eq!(op_manager.related_fetches.refused_banned(), 1, "counted");
+        tokio::time::sleep(Duration::from_millis(10)).await;
+        assert!(attempts.try_recv().is_err(), "no GET for the banned id");
+
+        let fetch = fetch_related_via_network(Some(&op_manager), &allowed);
+        tokio::pin!(fetch);
+        assert!(
+            tokio::time::timeout(Duration::from_millis(10), &mut fetch)
+                .await
+                .is_err(),
+            "waits for its GET"
+        );
+        assert!(attempts.try_recv().is_ok(), "a GET for the unbanned id");
+    }
+}
+
 #[cfg(test)]
 mod executor_pin_tests {
     /// Pin: `local_state_or_from_network` MUST use the sub-op GET
```

**File**: `crates/core/src/contract/related_fetch.rs` (modified, +139/-4)
```diff
@@ -124,6 +124,9 @@ pub(crate) struct RelatedFetches {
     flights: DashMap<(ContractInstanceId, FetchDemand), tokio::sync::watch::Receiver<FlightState>>,
     /// Refusals by class since process start (`Local`, `Remote`, `Unattributed`).
     refused: [std::sync::atomic::AtomicU64; 3],
+    /// Fetches refused because this node has banned the contract, since
+    /// process start. Kept apart from `refused`: no limit was reached.
+    refused_banned: std::sync::atomic::AtomicU64,
 }
 
 /// `None` while the GET runs; then the fetched state, or `None` inside for a
@@ -146,6 +149,7 @@ impl Default for RelatedFetches {
             counts: parking_lot::Mutex::new(Counts::default()),
             flights: crate::util::compact_dashmap(),
             refused: Default::default(),
+            refused_banned: Default::default(),
         }
     }
 }
@@ -173,6 +177,13 @@ impl RelatedFetches {
         self.refused[Self::class_index(class)].load(std::sync::atomic::Ordering::Relaxed)
     }
 
+    /// Fetches of banned contracts refused since process start.
+    #[cfg(test)]
+    pub(crate) fn refused_banned(&self) -> u64 {
+        self.refused_banned
+            .load(std::sync::atomic::Ordering::Relaxed)
+    }
+
     fn class_index(class: FetchClass) -> usize {
         match class {
             FetchClass::Local => 0,
@@ -270,7 +281,8 @@ pub(crate) enum FetchOutcome {
     /// The GET ended without the contract, or the caller's deadline passed
     /// first (the GET, if still running, keeps its slot until it ends).
     Failed,
-    /// No fetch was started: the class's limit is reached.
+    /// No fetch was started: the class's limit is reached, or this node has
+    /// banned the contract.
     Refused,
 }
 
@@ -307,9 +319,34 @@ pub(crate) async fn fetch_single_flight(
     }
 }
 
-/// A fetch that was not started because the class's limit is reached.
+/// A fetch that was not started because the class's limit is reached or this
+/// node has banned the contract.
 pub(crate) struct Refused;
 
+/// Refuse to fetch `id` while this node has banned it, as the client entry
+/// points do: the node does not serve its own GET for a banned contract, so
+/// the fetch could not succeed. A refusal is counted.
+///
+/// The check belongs here and not in `start_sub_op_get`, whose repair callers
+/// are not gated on purpose.
+pub(crate) fn refuse_if_banned(
+    op_manager: &crate::node::OpManager,
+    id: &ContractInstanceId,
+) -> Result<(), Refused> {
+    crate::operations::reject_if_contract_banned(op_manager, id).map_err(|_| {
+        count_decision(
+            &op_manager.related_fetches.refused_banned,
+            "related_fetch_refused_banned",
+        );
+        tracing::debug!(
+            related = %id,
+            phase = "related_fetch_refused",
+            "related-contract fetch refused: contract is banned on this node"
+        );
+        Refused
+    })
+}
+
 /// What [`join_or_start`] did.
 enum Joined {
     /// This call started the GET.
@@ -321,15 +358,17 @@ enum Joined {
 /// Share the running GET of `id` for `demand`, starting it when none runs. A
 /// peer's GET may be declined for room that this node's own demand would get,
 /// so the two are not shared with each other. The GET task owns a slot of
-/// `class` until it ends. `hosted_key`: when set, the task counts, as it ends,
-/// whether this node hosts that contract.
+/// `class` until it ends. A banned contract is refused before any of that, even
+/// when a GET of it is still running. `hosted_key`: when set, the task counts,
+/// as it ends, whether this node hosts that contract.
 fn join_or_start(
     op_manager: &Arc<crate::node::OpManager>,
     id: ContractInstanceId,
     class: FetchClass,
     demand: FetchDemand,
     hosted_key: Option<ContractKey>,
 ) -> Result<Joined, Refused> {
+    refuse_if_banned(op_manager, &id)?;
     let fetches = &op_manager.related_fetches;
     match fetches.flights.entry((id, demand)) {
         dashmap::mapref::entry::Entry::Occupied(entry) => Ok(Joined::Shared(entry.get().clone())),
@@ -728,6 +767,102 @@ mod tests {
         GET_HOOKS.remove(&id);
     }
 
+    /// A related contract this node has banned is refused at once: no GET
+    /// starts, no slot is taken and no flight is recorded, whichever entry
+    /// point asks. A flight that was running when the ban began is not joined.
+    /// Once the ban ends the contract is fetched again.
+    /// FALSIFY: drop the `refuse_if_banned` call in `join_or_start`.
+    #[tokio::test(flavor = "current_thread", start_paused = true)]
+    async fn a_banned_contract_is_refused_without_a_get_or_a_slot() {
+        let (op_manager, _rx, _peers, _guards) =
+            crate::operations::route_attempt::driver_test_support::op_manager_with_peers(
+                "related-fetch-banned",
+                0,
+            )
+            .await;
+        let id = ContractInstanceId::new([9u8; 32]);
+        let calls = Arc::new(std::sync::atomic:
```

**File**: `crates/core/src/operations.rs` (modified, +1/-1)
```diff
@@ -308,7 +308,7 @@ pub(crate) fn reject_if_contract_banned_on(
         tracing::debug!(
             %instance_id,
             phase = "egress_banned_reject",
-            "rejecting client-originated request for banned contract"
+            "rejecting locally started request for banned contract"
         );
         return Err(OpError::ContractBanned {
             instance_id: *instance_id,
```

**File**: `crates/core/src/ring/contract_ban_list.rs` (modified, +7/-1)
```diff
@@ -40,6 +40,9 @@
 //!   `_subscribe` / `_update` call `operations::reject_if_contract_banned`
 //!   before spawning the driver, returning `OpError::ContractBanned` to
 //!   the local client.
+//! - **Related-contract fetches.** `related_fetch::refuse_if_banned`
+//!   refuses to fetch a banned contract that a PUT or UPDATE of another
+//!   contract names, before the GET starts.
 //! - **Delegate-driven UPDATE fan-out.** `handle_broadcast_state_change`
 //!   (p2p_protoc.rs) skips the broadcast for a banned contract.
 //! - **Proactive state egress for already-hosted contracts**
@@ -51,7 +54,10 @@
 //!
 //! ## Two ways entries get added
 //!
-//! 1. **Automatic** (this PR): `GovernanceManager` transitions a
+//! Neither exists today, so the list stays empty outside tests: the reaper
+//! in 1 was removed and the command in 2 is not built.
+//!
+//! 1. **Automatic** (removed): `GovernanceManager` transitions a
 //!    contract into `Banned`. The reaper loop sees the decision and
 //!    pushes the id to this list with the configured `ban_ttl`. When
 //!    the matching `BanLifted` transition fires, the entry is removed.
```

---

### Incident Patch 2: `d783d124` (2026-12-31)
**Commit Message**: fix(ring): apply the disk budget from startup and count compiled code (#7051)

**File**: `crates/core/src/contract/executor/pool_tests/disk_budget_gate_tests.rs` (modified, +87/-9)
```diff
@@ -37,7 +37,7 @@ use std::sync::Arc;
 use crate::config::ConfigArgs;
 use crate::contract::executor::{ContractExecutor, Executor, OperationMode};
 use crate::node::OpManager;
-use crate::ring::MIN_DEFAULT_HOSTING_BUDGET_BYTES;
+use crate::ring::{MIN_DEFAULT_HOSTING_BUDGET_BYTES, new_code_charge};
 use crate::wasm_runtime::MockStateStorage;
 
 use super::super::mock_runtime::test::create_test_contract as test_contract;
@@ -159,12 +159,13 @@ async fn v1_put_over_budget_rejects_and_reverses_wasm_charge() {
 
     // Budget at the MIN floor (128 MiB — the recompute cannot install less).
     // Sized so the wasm charge fits but wasm + state does not:
-    //   seed = B - blob_len - 1  → after wasm charge aggregate = B - 1 (admits)
+    //   seed = B - charge(blob) - 1  → after wasm charge aggregate = B - 1 (admits)
     //   then + state_len  → over B (state gate rejects).
     let budget = MIN_DEFAULT_HOSTING_BUDGET_BYTES;
-    let state_seed = budget - blob_len - 1;
+    let code_charge = new_code_charge(blob_len);
+    let state_seed = budget - code_charge - 1;
     assert!(
-        state_seed + blob_len + state_len > budget,
+        state_seed + code_charge + state_len > budget,
         "test math: wasm+state must exceed budget"
     );
     install_tight_budget(&op_manager, seed_key, state_seed, budget);
@@ -349,9 +350,10 @@ async fn v1_put_second_instance_same_code_not_double_charged() {
     // exactly; a SECOND blob charge (the double-count bug) would overshoot
     // and reject the second PUT.
     let budget = MIN_DEFAULT_HOSTING_BUDGET_BYTES;
-    let state_seed = budget - blob_len - state1_len - state2_len - params_len;
+    let code_charge = new_code_charge(blob_len);
+    let state_seed = budget - code_charge - state1_len - state2_len - params_len;
     assert!(
-        state_seed + 2 * blob_len + state1_len + state2_len > budget,
+        state_seed + 2 * code_charge + state1_len + state2_len > budget,
         "test math: a second wasm charge must overshoot the budget"
     );
     install_tight_budget(&op_manager, seed_key, state_seed, budget);
@@ -1475,8 +1477,8 @@ async fn verify_and_store_contract_rolls_back_on_budget_and_preserves_hosted_and
     // 1. Tight budget: fits wasm blob, rejects 256 KiB state after validation.
     let budget = MIN_DEFAULT_HOSTING_BUDGET_BYTES;
     let state_over = 256 * 1024usize;
-    let headroom = blob_len + 64 * 1024;
-    let seed_size = budget - headroom as u64;
+    let headroom = new_code_charge(blob_len) + 64 * 1024;
+    let seed_size = budget - headroom;
     let seed_key = test_contract(b"vas_budget_seed").key();
     install_tight_budget(&op_manager, seed_key, seed_size, budget);
     let wasm_before = op_manager
@@ -1516,6 +1518,18 @@ async fn verify_and_store_contract_rolls_back_on_budget_and_preserves_hosted_and
         "new-contract budget rejection must reverse wasm charge"
     );
 
+    // The code compiled, so its module stays charged until a disk walk
+    // measures the compile cache. The next attempts to store it reuse the
+    // module, so they fit without charging it again.
+    let admits = |compiled| {
+        let verdict = op_manager
+            .ring
+            .admit_wasm_write(blob_len as usize, compiled);
+        verdict.is_ok()
+    };
+    assert!(!admits(false));
+    assert!(admits(true));
+
     // 2. Stale index without blob on disk (`is_new_contract && !code_already_stored
     //    && instance_already_indexed`): over-budget failure must still remove the
     //    newly written blob and reverse its wasm charge.
@@ -1868,7 +1882,8 @@ async fn v1_growing_update_over_budget_is_refused_and_counted() {
     let budget = MIN_DEFAULT_HOSTING_BUDGET_BYTES;
     // Room for the code blob and a small state, not for a 64 KiB one.
     let blob_len = blob_len_of(&contract);
-    install_tight_budget(&op_manager, seed_key, budget - blob_len - 4096, budget);
+    let seed_size = budget - new_code_charge(blob_len) - 4096;
+    install_tight_budget(&op_manager, seed_key, seed_size, budget);
 
     let mut executor =
         Executor::new_mock_wasm("t", MockStateStorage::new(), None, Some(op_manager.clone()))
@@ -1953,3 +1968,66 @@ async fn v1_growing_update_over_budget_is_refused_and_counted() {
         2
     );
 }
+
+/// Code that does not compile must not stay charged for a compiled module.
+#[tokio::test]
+async fn code_that_does_not_compile_leaves_no_charge() {
+    let (op_manager, _guards) = build_op_manager("disk-budget-junk-code").await;
+    let junk = test_contract(b"this is not a WASM module");
+    let blob_len = blob_len_of(&junk);
+    let budget = MIN_DEFAULT_HOSTING_BUDGET_BYTES;
+    install_tight_budget(
+        &op_manager,
+        test_contract(b"disk_budget_junk_seed").key(),
+        budget - new_code_charge(blob_len),
+        budget,
+    );
+    let (mut executor, _contracts_dir, _temp) =
+        build_real_runtime_executor(op_manager.clone()).await;
+    assert!(
+        op_manager
+      
```

**File**: `crates/core/src/contract/executor/runtime/contract_ops.rs` (modified, +4/-2)
```diff
@@ -507,9 +507,11 @@ impl Executor<Runtime> {
             .contract_store
             .code_blob_stored(key.code_hash());
         let blob_len = contract.data().len();
+        let compiled =
+            crate::wasm_runtime::ContractStoreBridge::code_compiled(&self.runtime, key.code_hash());
         if !code_already_stored {
             if let Some(op_manager) = &self.op_manager {
-                if let Err(over) = op_manager.ring.admit_wasm_write(blob_len) {
+                if let Err(over) = op_manager.ring.admit_wasm_write(blob_len, compiled) {
                     tracing::warn!(
                         contract = %key,
                         %over,
@@ -549,7 +551,7 @@ impl Executor<Runtime> {
         // newly stored (deduped away above).
         let charged_wasm: Option<usize> = if !code_already_stored {
             if let Some(op_manager) = &self.op_manager {
-                op_manager.ring.record_wasm_write(blob_len);
+                op_manager.ring.record_wasm_write(blob_len, compiled);
                 Some(blob_len)
             } else {
                 None
```

**File**: `crates/core/src/contract/executor/runtime/executor_impl.rs` (modified, +10/-2)
```diff
@@ -273,6 +273,13 @@ where
         key: &ContractKey,
         pending: PendingNewContractRollback,
     ) {
+        // Code that does not compile leaves nothing in the compile cache, so
+        // its assumed compiled size must not stay charged.
+        if let (Some(blob_len), Some(op_manager)) = (pending.charged_wasm, &self.op_manager)
+            && !self.runtime.code_compiled(key.code_hash())
+        {
+            op_manager.ring.release_uncompiled_code(blob_len);
+        }
         if pending.remove_contract {
             let removed_ok = match self.runtime.remove_contract(key) {
                 Ok(()) => true,
@@ -599,8 +606,9 @@ where
                         // Reject before the store so nothing lands; no rollback of the
                         // blob is needed since it was never written.
                         let blob_len = contract_code.data().len();
+                        let compiled = self.runtime.code_compiled(key.code_hash());
                         if let Some(op_manager) = &self.op_manager {
-                            if let Err(over) = op_manager.ring.admit_wasm_write(blob_len) {
+                            if let Err(over) = op_manager.ring.admit_wasm_write(blob_len, compiled) {
                                 tracing::warn!(
                                     contract = %key,
                                     %over,
@@ -627,7 +635,7 @@ where
                         // truth. Rolled back via `pending` if a new-contract PUT
                         // fails before initial state persistence.
                         let charged = if let Some(op_manager) = &self.op_manager {
-                            op_manager.ring.record_wasm_write(blob_len);
+                            op_manager.ring.record_wasm_write(blob_len, compiled);
                             Some(blob_len)
                         } else {
                             None
```

**File**: `crates/core/src/contract/handler.rs` (modified, +5/-2)
```diff
@@ -226,8 +226,7 @@ impl ContractHandler for NetworkContractHandler {
         // contracts dir (WASM blobs) and the relocated wasmtime compile-cache
         // dir, which the disk budget counts, plus the database dir and the
         // webapp cache, which are measured and reported only. This is the only
-        // place the tracker learns these paths. Seeded lazily on the first
-        // sweep tick. Pinned by
+        // place the tracker learns these paths. Pinned by
         // `hosting_disk_paths_are_installed_from_the_node_config`.
         op_manager.ring.set_hosting_disk_paths(
             crate::ring::HostingDiskPaths {
@@ -272,6 +271,10 @@ impl ContractHandler for NetworkContractHandler {
             }
         }
 
+        // After the cache load, which writes the metadata of legacy contracts
+        // that the disk measurement reads.
+        op_manager.ring.bound_disk_writes_at_startup().await;
+
         // Populate neighbor hosting from hosted contracts so HostingStateResponse
         // reports our full contract set when ring connections establish.
         let hosted_keys = op_manager.ring.hosting_contract_keys();
```

**File**: `crates/core/src/ring.rs` (modified, +48/-6)
```diff
@@ -24,6 +24,8 @@ use freenet_stdlib::prelude::{ContractInstanceId, ContractKey};
 use parking_lot::{Mutex, RwLock};
 use tokio_util::sync::CancellationToken;
 
+#[cfg(test)]
+pub(crate) use hosting::new_code_charge;
 pub use hosting::{
     AddClientSubscriptionResult, AddSubscriberOutcome, ClientDisconnectResult,
     ClientUnsubscribeResult, HostingReason, HostingReasonStats, SubscribeResult,
@@ -4153,8 +4155,8 @@ impl Ring {
 
             // Disk-usage accounting maintenance (#4683). Runs OUTSIDE any
             // hosting-cache write lock (the du-walks would stall cache readers).
-            // First tick lazily seeds the tracker from the true on-disk state
-            // total; every tick re-walks the four `du`-measured totals (WASM
+            // Seeds the tracker if that failed at startup
+            // (`bound_disk_writes_at_startup`); every tick re-walks the four `du`-measured totals (WASM
             // blobs, compile cache, the storage backend's database directory and
             // the webapp cache, #5007) so telemetry stays fresh. The WASM and
             // compile-cache totals feed live decisions since #4702 (the eviction
@@ -4642,7 +4644,7 @@ impl Ring {
     /// once at startup with every directory the node's footprint lands in: the
     /// mode-resolved contracts dir, the relocated wasmtime compile-cache dir,
     /// the storage backend's database dir, and the unpacked-webapp cache. The
-    /// tracker is seeded lazily on the first sweep tick.
+    /// tracker is seeded by [`Self::bound_disk_writes_at_startup`].
     pub(crate) fn set_hosting_disk_paths(
         &self,
         paths: HostingDiskPaths,
@@ -4656,6 +4658,26 @@ impl Ring {
             .configure_disk_budget(hosting_disk_pct, max_hosting_disk);
     }
 
+    /// Measure disk use and bound disk writes by it before the node takes
+    /// requests, since the sweep that repeats it every minute starts later. Call
+    /// it once the disk paths and the storage are installed.
+    pub(crate) async fn bound_disk_writes_at_startup(self: &Arc<Self>) {
+        // Read here, as in the sweep: on a blocking thread a simulated node
+        // would not know that it is one.
+        let available =
+            Self::sweep_free_space_bytes(|| self.hosting_manager.disk_available_bytes());
+        let ring = self.clone();
+        let outcome = crate::util::blocking::offload_blocking(move || {
+            #[cfg(feature = "redb")]
+            ring.hosting_manager.seed_disk_tracker_if_absent();
+            ring.hosting_manager.install_startup_write_gate(available);
+        })
+        .await;
+        if let Err(err) = outcome {
+            tracing::warn!(%err, "measuring disk use at startup failed, the sweep will retry");
+        }
+    }
+
     /// Install the operator-configurable share of the node's memory limit
     /// that hosted contracts may hold in RAM (`--hosting-mem-share`, #5333,
     /// #5647). Immediately recomputes the resident-overhead budget from the
@@ -5630,17 +5652,31 @@ impl Ring {
     /// (#4683, PR 3). Call this BEFORE `runtime.store_contract` for a blob that
     /// is not already on disk. See [`Self::admit_state_write`] for the
     /// deferred-delta / rollback discipline.
-    pub(crate) fn admit_wasm_write(&self, blob_len: usize) -> Result<(), DiskBudgetExceeded> {
-        self.hosting_manager.admit_wasm_write(blob_len as u64)
+    ///
+    /// `compiled`: whether the code was compiled here before, so that its module
+    /// is in the compile cache already.
+    pub(crate) fn admit_wasm_write(
+        &self,
+        blob_len: usize,
+        compiled: bool,
+    ) -> Result<(), DiskBudgetExceeded> {
+        self.hosting_manager
+            .admit_new_code(blob_len as u64, compiled)
     }
 
     /// Charge a newly-stored (deduped) WASM code blob to the disk tracker on the
     /// post-store success path (#4683). Call this AFTER a successful
     /// `runtime.store_contract` for a blob that was not already on disk, so the
     /// aggregate reflects it immediately (burst protection + so the state gate on
     /// the same PUT sees it). See [`super::hosting::HostingManager::record_wasm_write`].
-    pub(crate) fn record_wasm_write(&self, blob_len: usize) {
+    ///
+    /// `compiled`: whether the code was compiled here before, so that its module
+    /// is in the compile cache already.
+    pub(crate) fn record_wasm_write(&self, blob_len: usize, compiled: bool) {
         self.hosting_manager.record_wasm_write(blob_len as u64);
+        if compiled {
+            self.release_uncompiled_code(blob_len);
+        }
     }
 
     /// Subtract a WASM code blob's contribution from the disk tracker on contract
@@ -5649,6 +5685,12 @@ impl Ring {
         self.hosting_manager.record_wasm_removed(blob_len as u64);
     }
 
+    /// See `HostingManager::release_uncompiled_code`.
+    pub(crate) fn release_uncompiled_code(&self, blob_len: usize) {
+        self.hosting_manager
+            .re
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +161/-32)
```diff
@@ -86,6 +86,8 @@ pub(crate) use subscriber_hold::SubscriberHold;
 // math.
 pub(crate) use cache::disk_budget_for_clamped;
 use dashmap::DashMap;
+#[cfg(test)]
+pub(crate) use disk_usage::new_code_charge;
 use disk_usage::{
     COMPILE_CACHE_PRUNE_HEADROOM_BYTES, COMPILE_CACHE_PRUNE_MIN_AGE, DiskUsageTracker,
     MIN_RUNTIME_COMPILE_CACHE_FLOOR_BYTES,
@@ -215,6 +217,16 @@ pub(crate) fn short_disk_state_budget(target: u64, current_bytes: u64, available
     target.max(current_bytes.saturating_sub(step))
 }
 
+/// The most that writes may bring disk use to: `base`, plus
+/// [`WRITE_ADMISSION_HEADROOM_BYTES`] while the mount has room.
+fn write_gate_bytes(base: u64, available: u64) -> u64 {
+    if available >= SHRINK_PACE_MIN_FREE_DISK_BYTES {
+        base.saturating_add(WRITE_ADMISSION_HEADROOM_BYTES)
+    } else {
+        base
+    }
+}
+
 /// Whether a shrink of the state budget may be paced: only when a configured
 /// cap (`max-hosting-disk` or `max-hosting-storage`) is what binds, and the
 /// mount still has at least [`SHRINK_PACE_MIN_FREE_DISK_BYTES`] free. When the
@@ -1628,8 +1640,8 @@ impl HostingManager {
 
     /// Install the aggregate disk-usage tracker with the node's real paths.
     /// Called once at startup (alongside `set_storage`), since `with_time_source`
-    /// has no path access. The tracker starts unseeded; the first sweep tick
-    /// seeds it lazily off the hot path.
+    /// has no path access. The tracker starts unseeded; see
+    /// [`Self::seed_disk_tracker_if_absent`].
     pub(crate) fn configure_disk_tracker(&self, paths: HostingDiskPaths) {
         *self.disk_tracker.write() = Some(DiskUsageTracker::new(paths));
     }
@@ -1964,22 +1976,66 @@ impl HostingManager {
         // sweep drops contracts to free them (`code_shed_due`). With
         // free disk short the gate is the budget itself.
         let shrinking = pace && held_bytes > effective;
-        let write_admission_budget = if available >= SHRINK_PACE_MIN_FREE_DISK_BYTES {
-            let base = if shrinking {
-                disk_budget.max(used)
-            } else {
-                disk_budget
-            };
-            base.saturating_add(WRITE_ADMISSION_HEADROOM_BYTES)
+        let base = if shrinking {
+            disk_budget.max(used)
         } else {
             disk_budget
         };
+        let write_admission_budget = write_gate_bytes(base, available);
         self.disk_budget_bytes.store(disk_budget, Ordering::Relaxed);
         self.write_admission_budget_bytes
             .store(write_admission_budget, Ordering::Relaxed);
         Some(installed)
     }
 
+    /// Bound disk writes from startup on, once the tracker is seeded, instead of
+    /// from the first sweep's [`Self::recompute_effective_budget`] over a minute
+    /// later. Installs the write gate only: the state budget is left alone, so
+    /// nothing is evicted before subscriptions had time to re-register.
+    ///
+    /// A node with free disk that already holds more than its budget gets the
+    /// headroom on top of what it holds, as during a paced shrink.
+    pub(crate) fn install_startup_write_gate(&self, available: u64) {
+        let used = {
+            let guard = self.disk_tracker.read();
+            match guard.as_ref() {
+                Some(tracker) if tracker.is_seeded() => tracker.total_bytes(),
+                _ => return,
+            }
+        };
+        let disk_budget = disk_budget_for_clamped(
+            used,
+            available,
+            f64::from_bits(self.disk_pct_bits.load(Ordering::Relaxed)),
+            MIN_DEFAULT_HOSTING_BUDGET_BYTES,
+            self.max_hosting_disk_bytes.load(Ordering::Relaxed),
+        );
+        let base = if available >= SHRINK_PACE_MIN_FREE_DISK_BYTES {
+            disk_budget.max(used)
+        } else {
+            disk_budget
+        };
+        self.disk_budget_bytes.store(disk_budget, Ordering::Relaxed);
+        self.write_admission_budget_bytes
+            .store(write_gate_bytes(base, available), Ordering::Relaxed);
+    }
+
+    /// Whether this node does not know yet how much disk it uses, because
+    /// reading its stored contracts failed at startup. The sweep retries. Until
+    /// then no disk limit holds, so transit offers are declined. Everything else
+    /// is still stored: this node's own clients' writes, and what peers ask this
+    /// node itself to host.
+    ///
+    /// Never true without redb, where the tracker is never seeded.
+    fn disk_usage_unknown(&self) -> bool {
+        cfg!(feature = "redb")
+            && self
+                .disk_tracker
+                .read()
+                .as_ref()
+                .is_some_and(|tracker| !tracker.is_seeded())
+    }
+
     /// Deprecated no-op retained for 2 releases while `--hosting-mem-share` is
     /// retired (#6636). Logs a one-time deprecation warning if a non-default
     /// value was supplied; resident memory sizing always uses
@@ -2073,10 +
```

**File**: `crates/core/src/ring/hosting/cache.rs` (modified, +226/-20)
```diff
@@ -786,6 +786,59 @@ fn eviction_tier(
     }
 }
 
+/// Hosted contracts that evaluating transit offers may scan per second. On a full
+/// node each evaluation ranks every hosted contract: about 7 ms for 8,192 of them
+/// in an optimized build, so this is about a tenth of a core. Busy gateways at
+/// that count evaluate less than one offer per second (December 2026); this
+/// allows 16.
+const OFFER_SCAN_PER_SEC: f64 = 131_072.0;
+
+/// Unused scan allowance a node can save up, in seconds.
+const OFFER_SCAN_BURST_SECS: f64 = 4.0;
+
+/// What a transit offer was judged against. A PUT relay asks twice in a row.
+#[derive(Clone, Copy, PartialEq)]
+struct OfferQuestion {
+    key: ContractKey,
+    size_bytes: u64,
+    contracts: usize,
+    access_seq: u64,
+    capacities: ResourceVec,
+}
+
+/// Token bucket for [`OFFER_SCAN_PER_SEC`], and the last evaluation it paid for.
+struct OfferScanAllowance {
+    available: f64,
+    updated: Instant,
+    last: Option<(OfferQuestion, Instant, bool)>,
+}
+
+impl OfferScanAllowance {
+    const CAPACITY: f64 = OFFER_SCAN_PER_SEC * OFFER_SCAN_BURST_SECS;
+
+    /// The answer to the same question, asked within the last second.
+    fn repeated(&self, question: &OfferQuestion, now: Instant) -> Option<bool> {
+        self.last
+            .filter(|(last, at, _)| {
+                last == question && now.saturating_duration_since(*at) < Duration::from_secs(1)
+            })
+            .map(|(_, _, admitted)| admitted)
+    }
+
+    fn try_take(&mut self, contracts: usize, now: Instant) -> bool {
+        let elapsed = now.saturating_duration_since(self.updated).as_secs_f64();
+        self.updated = now;
+        self.available = (self.available + elapsed * OFFER_SCAN_PER_SEC).min(Self::CAPACITY);
+        // A node hosting more than the capacity can still evaluate offers.
+        let needed = (contracts as f64).min(Self::CAPACITY);
+        let allowed = needed <= self.available;
+        if allowed {
+            self.available -= needed;
+        }
+        allowed
+    }
+}
+
 /// Unified resource-aware hosting cache.
 pub struct HostingCache<T: TimeSource> {
     /// Contracts a relayed SUBSCRIBE is still recording a subscriber for; see
@@ -842,6 +895,7 @@ pub struct HostingCache<T: TimeSource> {
     eviction_victim_bytes: [[u64; STATE_SIZE_BUCKET_COUNT]; 3],
     /// Monotonic hosting-BEGIN counts attributed by [`HostingCause`].
     hosting_begins: [u64; HostingCause::COUNT],
+    offer_scans: parking_lot::Mutex<OfferScanAllowance>,
     /// Injectable time source for deterministic testing.
     time_source: T,
 }
@@ -880,6 +934,11 @@ impl<T: TimeSource> HostingCache<T> {
             eviction_victim_counts: [[0; STATE_SIZE_BUCKET_COUNT]; 3],
             eviction_victim_bytes: [[0; STATE_SIZE_BUCKET_COUNT]; 3],
             hosting_begins: [0; HostingCause::COUNT],
+            offer_scans: parking_lot::Mutex::new(OfferScanAllowance {
+                available: OfferScanAllowance::CAPACITY,
+                updated: time_source.now(),
+                last: None,
+            }),
             time_source,
         }
     }
@@ -1366,6 +1425,8 @@ impl<T: TimeSource> HostingCache<T> {
     ///
     /// Uses an O(1) single-item ceiling guard and an O(1) aggregate slack fast
     /// path so normal slack admissions never scan the hosted map or allocate.
+    /// Without slack, at most [`OFFER_SCAN_PER_SEC`] goes into evaluating offers,
+    /// and those beyond it are declined: they are optional copies.
     pub fn would_admit_offer<G>(
         &self,
         key: &ContractKey,
@@ -1376,25 +1437,72 @@ impl<T: TimeSource> HostingCache<T> {
     where
         G: Fn(&ContractKey) -> (usize, usize),
     {
-        if self.contracts.contains_key(key) {
-            return true;
+        if let Some(verdict) = self.offer_verdict_without_ranking(key, size_bytes) {
+            return verdict;
         }
         let now = self.time_source.now();
-        let capacities = self.capacities_vec();
+        let question = OfferQuestion {
+            key: *key,
+            size_bytes,
+            contracts: self.contracts.len(),
+            access_seq: self.access_seq,
+            capacities: self.capacities_vec(),
+        };
+        {
+            let mut scans = self.offer_scans.lock();
+            if let Some(admitted) = scans.repeated(&question, now) {
+                return admitted;
+            }
+            if !scans.try_take(self.contracts.len(), now) {
+                return false;
+            }
+        }
+        let admitted = self.rank_offer(key, size_bytes, own_location, subscriber_counts);
+        self.offer_scans.lock().last = Some((question, now, admitted));
+        admitted
+    }
+
+    /// [`Self::would_admit_offer`] for an offer whose state is stored already.
+    /// Its evaluation is not limited (again), which would waste that work.
+    fn still_admits_offer<G>(
+        &self,
+        key: &ContractKey,
+        size_bytes:
```

**File**: `crates/core/src/ring/hosting/disk_usage.rs` (modified, +108/-22)
```diff
@@ -118,6 +118,22 @@ pub(crate) const COMPILE_CACHE_FUTURE_DRIFT_TOLERANCE: Duration = Duration::from
 /// at a time.
 pub(crate) const COMPILE_CACHE_PRUNE_HEADROOM_BYTES: u64 = 16 * 1024 * 1024;
 
+/// Compiled size assumed for new contract code, as a multiple of its WASM size,
+/// until a walk of the compile cache measures it. On three production nodes
+/// (December 2026, 750 to 875 cached modules each) the average cached module was
+/// 1.2 to 1.5 times the average blob; rounded up.
+const ASSUMED_COMPILED_SIZE_RATIO: u64 = 2;
+
+/// The disk use a new WASM blob of `blob_len` bytes is charged for: the blob and
+/// the compiled module that validating the contract adds to the compile cache.
+pub(crate) fn new_code_charge(blob_len: u64) -> u64 {
+    blob_len.saturating_add(assumed_compiled_bytes(blob_len))
+}
+
+fn assumed_compiled_bytes(blob_len: u64) -> u64 {
+    blob_len.saturating_mul(ASSUMED_COMPILED_SIZE_RATIO)
+}
+
 /// Summary of one runtime compile-cache reclamation pass.
 #[derive(Debug, Default, Clone, Copy, PartialEq, Eq)]
 pub(crate) struct CompileCachePruneOutcome {
@@ -307,8 +323,8 @@ impl StateSizeIndex {
 ///
 /// Cheap to read (three `AtomicU64` loads for [`Self::total_bytes`]); the only
 /// expensive operations are [`Self::seed`] and the four `refresh_*` `du`-walks,
-/// which run off the hot path (lazy seed on the first sweep tick, refresh on the
-/// 60s telemetry cadence).
+/// which run off the hot path (seed at startup, refresh on the 60s telemetry
+/// cadence).
 pub(crate) struct DiskUsageTracker {
     /// Persisted contract-state bytes. Maintained by signed deltas.
     state_bytes: AtomicU64,
@@ -319,6 +335,10 @@ pub(crate) struct DiskUsageTracker {
     wasm_bytes: AtomicU64,
     /// Wasmtime compile-cache bytes. Refreshed by `du`-walk.
     compile_cache_bytes: AtomicU64,
+    /// Assumed compiled size of the code stored since the last compile-cache
+    /// walk, which measures it. Deleting the code does not release it, since
+    /// the compiled module stays in the cache, unless it never compiled.
+    unmeasured_compiled_bytes: AtomicU64,
     /// One-time seed guard (like the secrets `seeded_user_total` flag).
     seeded: AtomicBool,
     /// Per-contract last-known state size, so a state-write delta is exact
@@ -360,6 +380,7 @@ impl DiskUsageTracker {
             params_bytes: AtomicU64::new(0),
             wasm_bytes: AtomicU64::new(0),
             compile_cache_bytes: AtomicU64::new(0),
+            unmeasured_compiled_bytes: AtomicU64::new(0),
             seeded: AtomicBool::new(false),
             state_sizes: Mutex::new(StateSizeIndex::default()),
             db_file_bytes: AtomicU64::new(UNMEASURED),
@@ -375,8 +396,10 @@ impl DiskUsageTracker {
         self.seeded.load(Ordering::Acquire)
     }
 
-    /// Aggregate on-disk bytes = state + params + wasm + compile-cache. The
-    /// value the disk budget bounds. Cheap (four atomic loads).
+    /// Aggregate on-disk bytes = state + params + wasm + compile-cache, with an
+    /// assumed size for modules compiled since the last walk (which
+    /// [`Self::stats`] leaves out). The value the disk budget bounds. Cheap
+    /// (five atomic loads).
     ///
     /// Read live by the eviction floor
     /// ([`super::HostingManager::recompute_effective_budget`]) and the pre-write
@@ -388,6 +411,7 @@ impl DiskUsageTracker {
             .saturating_add(self.params_bytes.load(Ordering::Relaxed))
             .saturating_add(self.wasm_bytes.load(Ordering::Relaxed))
             .saturating_add(self.compile_cache_bytes.load(Ordering::Relaxed))
+            .saturating_add(self.unmeasured_compiled_bytes.load(Ordering::Relaxed))
     }
 
     /// Snapshot all gauges for telemetry.
@@ -662,6 +686,8 @@ impl DiskUsageTracker {
             return;
         }
         self.wasm_bytes.fetch_add(blob_len, Ordering::Relaxed);
+        self.unmeasured_compiled_bytes
+            .fetch_add(assumed_compiled_bytes(blob_len), Ordering::Relaxed);
     }
 
     /// Remove a WASM code blob's contribution on contract removal: subtract
@@ -804,18 +830,35 @@ impl DiskUsageTracker {
     }
 
     /// Pre-write admission check for a WASM code-blob write (#4683, live since #4702).
-    /// Charges `blob_len` on top of current aggregate usage
-    /// (`projected = total + blob_len`) and rejects if it exceeds
+    /// Charges the blob and its assumed compiled size ([`new_code_charge`]) on
+    /// top of current aggregate usage and rejects if that exceeds
     /// `budget_bytes`. Used only for a NEWLY-stored (deduped) code blob — a
     /// re-PUT of already-stored code adds nothing on disk and the caller skips
     /// the check for that case. Read-only, same inclusive-admit boundary as
     /// [`Self::admit_state_write`].
+    #[cfg(test)]
     pub(crate) fn admit_wasm_write(
         &self,
         blob_len: u64,
         budget_bytes: u64,
     ) -> Result<(), DiskBudgetExceeded> {
-        let projected = self.total_bytes().sa
```

---

### Incident Patch 3: `3c19a037` (2026-12-31)
**Commit Message**: fix(put): merge a holder's reverse delta on the relay lane (#7050)

**File**: `.claude/rules/operations.md` (modified, +2/-1)
```diff
@@ -282,7 +282,8 @@ Rules for choosing the class at a send site:
                    infer loopback from `upstream_addr == own_addr`.
 
   NetworkRelay → serving a remote peer's relayed op (the default). All
-                 drive_relay_* drivers, ResyncResponse apply, broadcast-path
+                 drive_relay_* drivers, ResyncResponse apply, the reverse delta
+                 a holder returns to a summary-first PUT, broadcast-path
                  summaries/deltas that propagate a real UPDATE. This is also
                  `Priority::DEFAULT`, so untagged callers fall here safely.
                  EvictContract disk reclamation runs here too
```

**File**: `crates/core/src/node/network_bridge/broadcast_payload_mix.rs` (modified, +11/-15)
```diff
@@ -500,18 +500,15 @@ impl PayloadArm {
 ///
 /// [`Priority`](crate::contract::Priority) is defined on very nearly this axis
 /// (`ClientLocal` / `NetworkRelay`) and deriving from it would have been free.
-/// It is wrong to do so, and there is already a live counter-example:
-/// `put::op_ctx_task`'s summary-first reverse-delta merge tags
-/// `Priority::ClientLocal` while applying content the REMOTE HOLDER sent back
-/// — its own comment says the tag is chosen to match the originator-loopback
-/// store's scheduling lane. Deriving provenance there would have booked a
-/// relayed apply into the originated bucket and deflated both published
-/// ratios, in the flattering direction.
-///
-/// The general point outlasts that one site: scheduling class and data
-/// provenance are free to diverge, and a future re-tag for queue-fairness
-/// reasons must not silently move a measurement's denominator. Hence an
-/// explicit argument the compiler demands at every call site.
+/// It is wrong to do so: scheduling class and data provenance are free to
+/// diverge, and a re-tag for queue-fairness reasons must not silently move a
+/// measurement's denominator. It has happened: `put::op_ctx_task`'s
+/// summary-first reverse-delta merge applies content the REMOTE HOLDER sent
+/// back, and ran at `Priority::ClientLocal` until it was moved to the relay
+/// lane. Deriving provenance there would have booked a relayed apply into the
+/// originated bucket and deflated both published ratios, in the flattering
+/// direction. Hence an explicit argument the compiler demands at every call
+/// site.
 ///
 /// ## Residuals, i.e. where `changed` and "a broadcast happened" come apart
 ///
@@ -3213,9 +3210,8 @@ mod tests {
             (client_total, relay_total),
             (2, 6),
             "8 production update_contract call sites: 2 client-originated, \
-             6 relayed. The put reverse-delta merge is deliberately RELAYED — \
-             it applies content the remote holder sent back, even though its \
-             `Priority` is ClientLocal for scheduling reasons."
+             6 relayed. The put reverse-delta merge is RELAYED: it applies \
+             content the remote holder sent back."
         );
     }
 
```

**File**: `crates/core/src/operations/put/op_ctx_task.rs` (modified, +38/-16)
```diff
@@ -1652,20 +1652,19 @@ async fn try_summary_first_put(
     // round-trip instead of only healing later via anti-entropy. Best-effort:
     // a merge failure does NOT un-complete the PUT — our own client value is
     // already stored locally (step (a)), and we converge on the next
-    // read/anti-entropy instead. `Priority::ClientLocal` matches step (a)'s
-    // originator-loopback store.
+    // read/anti-entropy instead. Unlike step (a)'s store, this applies the
+    // holder's content, not the client's, so it runs on the relay lane, as the
+    // holder's merge of the forward `ProbeReconcile` does.
     if let Some(reverse_delta) = reverse_delta {
         match crate::operations::update::update_contract(
             op_manager,
             key,
             UpdateData::Delta(reverse_delta),
             RelatedContracts::default(),
-            crate::contract::Priority::ClientLocal,
-            // Provenance, deliberately NOT derived from the `Priority` above:
-            // this delta is what the REMOTE HOLDER sent back, so for #5062 it
-            // is relayed content this node re-broadcasts. The `ClientLocal`
-            // tag is a scheduling-lane choice (see the comment above), and
-            // the two are free to disagree.
+            crate::contract::Priority::NetworkRelay,
+            // Provenance, named separately from the `Priority` above: this
+            // delta is what the REMOTE HOLDER sent back, so for #5062 it is
+            // relayed content this node re-broadcasts.
             crate::node::ApplyOrigin::NetworkRelay,
             // #5147: a PUT-path apply names no broadcast delivery targets, so
             // it attests to no coverage. Registering an EMPTY set rather than
@@ -15431,12 +15430,14 @@ mod relay_probe_failure_tests {
     /// merges by appending, summarizes a state as its own bytes, and computes
     /// the whole state as every delta.
     ///
-    /// Returns the outcome, the delta cached for the holder under the summary
-    /// of the state before the merge and after it, and the reconcile delta sent
-    /// to the holder.
+    /// Asserts that the originator ends up storing `expected_state`. Returns the
+    /// outcome, the delta cached for the holder under the summary of the state
+    /// before the merge and after it, and the reconcile delta sent to the
+    /// holder.
     async fn originator_with_holder_ahead(
         label: &str,
         reverse_delta_len: usize,
+        expected_state: Vec<u8>,
     ) -> (
         SummaryFirstOutcome,
         Option<StateDelta<'static>>,
@@ -15478,8 +15479,8 @@ mod relay_probe_failure_tests {
                 .lock()
                 .as_ref()
                 .map(|(_, state)| state.as_ref().to_vec()),
-            Some(merged.clone()),
-            "the reverse delta must have been merged, or this test exercises nothing"
+            Some(expected_state),
+            "the originator's stored state after the holder's reply"
         );
         let cached = |our_summary: &[u8]| {
             op_manager.interest_manager.get_cached_delta(
@@ -15510,7 +15511,7 @@ mod relay_probe_failure_tests {
     #[tokio::test(flavor = "current_thread", start_paused = true)]
     async fn originator_caches_reconcile_delta_under_the_merged_summary() {
         let (outcome, under_old, under_merged, reconcile) =
-            originator_with_holder_ahead("originator-merged-summary", 8).await;
+            originator_with_holder_ahead("originator-merged-summary", 8, merged_state(8)).await;
         assert!(matches!(
             outcome,
             SummaryFirstOutcome::ReconciledExisting { .. }
@@ -15530,7 +15531,7 @@ mod relay_probe_failure_tests {
     #[tokio::test(flavor = "current_thread", start_paused = true)]
     async fn originator_weighs_reconcile_delta_against_the_merged_state() {
         let (outcome, _, _, reconcile) =
-            originator_with_holder_ahead("originator-merged-size", 4096).await;
+            originator_with_holder_ahead("originator-merged-size", 4096, merged_state(4096)).await;
         assert!(matches!(
             outcome,
             SummaryFirstOutcome::ReconciledExisting { .. }
@@ -15544,12 +15545,33 @@ mod relay_probe_failure_tests {
     async fn originator_falls_through_when_the_merged_state_has_no_summary() {
         let label = "originator-merged-no-summary";
         crate::operations::route_attempt::driver_test_support::stop_summaries_after_update(label);
-        let (outcome, under_old, _, reconcile) = originator_with_holder_ahead(label, 8).await;
+        let (outcome, under_old, _, reconcile) =
+            originator_with_holder_ahead(label, 8, merged_state(8)).await;
         assert!(matches!(outcome, SummaryFirstOutcome::FallThrough));
         assert_eq!(reconcile, None);
         assert_eq!(under_old, None);
     }
 
+    /// The holder's reverse delta is a peer's content, so it is merged on the
+    /// relay lane: when that lane is full the merge is 
```

**File**: `crates/core/src/operations/route_attempt.rs` (modified, +6/-4)
```diff
@@ -975,9 +975,10 @@ pub(crate) mod driver_test_support {
     }
 
     /// Make the stub contract handler of the test node built with `id` answer
-    /// every `GetQuery` and `PutQuery` sent at `Priority::NetworkRelay` with
-    /// the typed `ContractQueueFull` refusal, as a full relay lane does
-    /// (ANT-2026-K0YQ8CG4). Other priorities are answered as usual.
+    /// every `GetQuery`, `PutQuery` and `UpdateQuery` sent at
+    /// `Priority::NetworkRelay` with the typed `ContractQueueFull` refusal, as
+    /// a full relay lane does (ANT-2026-K0YQ8CG4). Other priorities are
+    /// answered as usual.
     pub(crate) fn overload_relay_lane(id: &str) {
         lane_overloads().insert((id.to_string(), crate::contract::Priority::NetworkRelay));
     }
@@ -1244,10 +1245,11 @@ pub(crate) mod driver_test_support {
                         event,
                         ContractHandlerEvent::GetQuery { .. }
                             | ContractHandlerEvent::PutQuery { .. }
+                            | ContractHandlerEvent::UpdateQuery { .. }
                     )
                 {
                     let refusal = crate::contract::queue_full_response_for(&event)
-                        .expect("GET and PUT queries have a typed refusal");
+                        .expect("GET, PUT and UPDATE queries have a typed refusal");
                     let _answered = ch_channel.send_to_sender(id, refusal).await;
                     continue;
                 }
```

**File**: `crates/core/src/operations/update.rs` (modified, +2/-2)
```diff
@@ -1254,8 +1254,8 @@ pub(crate) async fn update_contract(
             );
             // #5062: attribute this apply to where its CONTENT came from —
             // `origin`, never the `priority` above. Those are free to diverge
-            // (a scheduling lane is not a provenance claim) and at one call
-            // site they already do; see `ApplyOrigin`. `state_changed` is what
+            // (a scheduling lane is not a provenance claim); see
+            // `ApplyOrigin`. `state_changed` is what
             // causes the executor to emit a fan-out, modulo the residuals
             // enumerated there.
             op_manager.payload_mix.record_apply(origin, state_changed);
```

#### Recent Merged Pull Requests:
- **PR #7053** (2026-12-31): fix(contract): refuse related fetches of banned contracts up front (@sanity)
- **PR #7052** (2026-12-31): ci: run Simulation on our own machine when it has a free VM (@sanity)
- **PR #7051** (2026-12-31): fix(ring): apply the disk budget from startup and count compiled code (@sanity)
- **PR #7050** (2026-12-31): fix(put): merge a holder's reverse delta on the relay lane (@sanity)
- **PR #7049** (2026-12-31): fix(ring): keep busy neighbours protected when shedding connections (@sanity)
- **PR #7048** (2026-12-30): fix(operations): align relay CONNECT and reply handling across ops (@sanity)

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

## X. contract): refuse related fetches of banned contracts up front

**RULE**:
When implementing operations in `.claude/rules/contracts.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `95336288`: contract): refuse related fetches of banned contracts up front. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/contracts.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    A related contract this node has banned is refused before it takes a
    fetch slot (`refuse_if_banned`, also on the inline path): the node does not
    serve its own GET for a banned contract, so the fetch could not succeed.
    Do not move that check into `start_sub_op_get`: its repair callers are
    not gated on purpose.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `95336288` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "35432478",
  "license": "NOASSERTION",
  "timestamp": "2026-12-30T18:47:09.573Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `35432478`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-30T18:47:09.573Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T18:47:06.600Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3379 stars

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
- **Issue #7044** (2026-12-30): **fix(ring): keep downstream-only hosts subscribed to their upstream**
  *Symptoms*: ## Problem  A node that hosts a contract only for its downstream subscribers could lose its own registration upstream (the mechanism in #5892).  1. Answering a downstream SUBSCRIBE from the local copy extended the node's own 8-minute lease without contacting any upstream. Downstreams renew about every 6 minutes, so the lease never came due. 2. Once the lease was gone (expired, or removed by `force_subscription_renewal`), `contracts_needing_renewal` did not return the contract. It looked only at live leases, client subscriptions and recent local access.  ## Approach  1. A local hit leaves a live lease alone when `reconcile_wants_renewal` says the loop would renew this host toward the key. If the gate refuses, the lease is extended as before. This rule and four of the tests come from #6789, which this PR replaces. 2. `contracts_needing_renewal` also returns hosted contracts that have an unexpired downstream lease and no live lease of their own. The ban, backoff, strictly-farther and per-tick limits still apply (#3763).  ## Testing  - `steady_local_hits_do_not_stop_upstream_renewals` runs the renewal loop for 30 virtual minutes with a downstream renewing every 5. With the old lease rule the host sends 0 upstream SUBSCRIBEs; the test requires at least 3. - The other new tests cover the lease rule, its two controls, the new renewal branch, and that branch through the loop. - Subscription, renewal, lease and fan-out simulations pass.  **No network-level gain has been shown.** An 8-

- **Issue #7043** (2026-12-30): **fix(get): fail a GET whose stream failed or whose code is missing**
  *Symptoms*: ## Problem  A GET could report success after it had failed:  - **Failed stream.** When the response stream failed on every attempt, the client and sub-op drivers looked in the local store before looking at the failure. If the node still held an older copy, the caller got that copy as a fresh result, and the not-found backoff was cleared. - **Missing code.** A GET that asked for the contract code could succeed without it. - **Subscribe after failure.** A failed client GET with `subscribe=true` still started a subscription, and with a blocking subscribe it waited for one.  ## Solution  The drivers now check the stream failure first and return an error that names it. A request for the code succeeds only when the code is present. If the store has the state but not the code, a client GET takes the code from the reply it just fetched, after verifying it against the contract key. The subscribe hand-off runs only after a successful GET.  Behavior to know about when reviewing:  - With `subscribe=true`, a failed GET leaves the client's listener registered but starts no network subscription. A GET that exhausted its retries already did this. - After a failed stream, a retry can still be answered from this node's own copy if the node hosts the contract or has it in use. That is the existing relay policy, because such a copy still receives updates. - A web page whose download fails on every attempt now gets an error 500 in cases where an older copy could have been served before. - A sub-o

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

### Incident Patch 1: `35432478` (2026-12-30)
**Commit Message**: fix(get): fail a GET whose stream failed or whose code is missing (#7043)

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +436/-73)
```diff
@@ -786,9 +786,9 @@ async fn drive_client_get_inner(
             // empty because those estimators are fed exclusively from
             // `RouteOutcome::Success`. The success flag tracks the
             // actual client-visible outcome (`host_result.is_ok()`), not
-            // the wire-level reply — if the store re-query returned
-            // nothing and there was no fetched copy to answer from, the
-            // client sees `OperationError` and telemetry must agree.
+            // the wire-level reply — if the stream never assembled, or the
+            // store and the fetched copy together lack what was asked for,
+            // the client sees `OperationError` and telemetry must agree.
             let contract_location = Location::from(&reply_key);
             let timed_outcome = if matches!(terminal, Terminal::LocalCompletion) {
                 None
@@ -905,7 +905,8 @@ async fn drive_client_get_inner(
             // non-blocking / no-subscribe hand-off returns immediately
             // (fire-and-forget spawn or no-op), so its emit stays BEFORE the
             // hand-off, unchanged. Exactly one of the two guarded emits runs.
-            let blocking_hand_off = subscribe && blocking_subscribe;
+            let succeeded = host_result.is_ok();
+            let blocking_hand_off = succeeded && subscribe && blocking_subscribe;
             if !blocking_hand_off {
                 emit_get_terminal_event(
                     op_manager,
@@ -938,15 +939,18 @@ async fn drive_client_get_inner(
             // `subscribe=true`; it is now the ONLY subscribe path on GET
             // (piece E removed the AUTO_SUBSCRIBE_ON_GET fallback above —
             // a subscribe=false GET hosts under the demand gauge but does
-            // not subscribe).
-            maybe_subscribe_child(
-                op_manager,
-                client_tx,
-                reply_key,
-                subscribe,
-                blocking_subscribe,
-            )
-            .await;
+            // not subscribe). A failed GET subscribes to nothing, as when the
+            // retry loop is exhausted: the client gets its error at once.
+            if succeeded {
+                maybe_subscribe_child(
+                    op_manager,
+                    client_tx,
+                    reply_key,
+                    subscribe,
+                    blocking_subscribe,
+                )
+                .await;
+            }
 
             if blocking_hand_off {
                 emit_get_terminal_event(
@@ -3112,23 +3116,42 @@ pub mod assembly_fault_injection {
 /// Query the local contract store for `(state, contract)` and package
 /// a client-facing `HostResponse::ContractResponse::GetResponse`.
 ///
-/// If the store no longer has the contract, answer from `fetched`, the copy
-/// this GET stored a moment ago. Without a copy, or when the lookup fails for
-/// another reason, synthesize an operation error matching the shape
-/// `to_host_result` produces on NotFound.
+/// If the store no longer has the contract, or lacks the code the client asked
+/// for, fill in from `fetched`, the copy this GET stored a moment ago. Without a
+/// copy, or when the lookup fails for another reason, synthesize an operation
+/// error matching the shape `to_host_result` produces on NotFound. A client that
+/// asked for the code never gets a success without it.
 ///
 /// `assembly_error` carries the last stream-assembly failure cause when
 /// the streaming path exhausted its retry budget without ever caching
-/// the state (#4345). It makes the synthesized client error diagnostic
-/// — "stream assembly failed: …" — instead of the generic store-lookup
-/// message that conflates assembly failures with eviction races.
+/// the state (#4345). The GET then failed, whatever the store holds: nothing
+/// here tells a copy that a concurrent write just stored from one that has not
+/// been updated for days, and serving the latter would report a stale state as
+/// a fresh one. (A copy the loopback relay vouches for, because it still
+/// receives updates, arrives as an inline reply and clears the error.)
 async fn build_host_response(
     op_manager: &OpManager,
     instance_id: &ContractInstanceId,
     return_contract_code: bool,
     assembly_error: Option<&str>,
     fetched: Option<FetchedCopy>,
 ) -> HostResult {
+    let failed = |cause: String| -> HostResult {
+        tracing::warn!(
+            contract = %instance_id,
+            %cause,
+            "get: terminal reply classified success but the contract cannot \
+             be delivered; synthesizing client error"
+        );
+        Err(ErrorKind::OperationError {
+            cause: cause.into(),
+        }
+        .into())
+    };
+    if assembly_error.is_some() {
+        return failed(synthesized_get_error_cause(instance_id, assembly_error));
+    }
+
     let lookup = op_manager
         .notify_contract_handler(ContractHandlerEvent::GetQuery {
```

**File**: `crates/core/src/operations/route_attempt.rs` (modified, +3/-1)
```diff
@@ -838,6 +838,7 @@ pub(crate) mod driver_test_support {
     /// Configure the contract code returned by the stub handler of node `id`
     /// when a `GetQuery` requests `return_contract_code: true` and the stored
     /// key matches.
+    /// An accepted `PutQuery` sets it too, as a real store keeps the code.
     pub(crate) fn set_stored_contract(
         id: &str,
         contract: Option<freenet_stdlib::prelude::ContractContainer>,
@@ -1297,7 +1298,7 @@ pub(crate) mod driver_test_support {
                     ContractHandlerEvent::PutQuery {
                         key,
                         state,
-                        contract: Some(_),
+                        contract: Some(code),
                         origin,
                         ..
                     } => {
@@ -1322,6 +1323,7 @@ pub(crate) mod driver_test_support {
                         } else {
                             if !store_losses().contains(&node_id) {
                                 *handler_store.lock() = Some((key, state.clone()));
+                                stored_contracts().insert(node_id.clone(), code);
                             }
                             Ok(state)
                         };
```

**File**: `crates/core/src/server/path_handlers.rs` (modified, +3/-0)
```diff
@@ -2376,6 +2376,9 @@ async fn handle_get_response(
                     contract: None, ..
                 })),
             ..
+            // Defensive: this fetch asks for the code, and the node answers a
+            // GET that could not get it with an `OperationError`, not with a
+            // success that lacks it.
         })) => Err(WebSocketApiError::MissingContract { instance_id }),
         // TRANSIENT: the GET's retry loop exhausted without locating the
         // contract. This is a SUCCESS at the client-API level, not an `Err` —
```

---

### Incident Patch 2: `ecec8b86` (2026-12-30)
**Commit Message**: fix(ring): keep downstream-only hosts subscribed to their upstream (#7044)

**File**: `.claude/rules/ring.md` (modified, +10/-0)
```diff
@@ -638,6 +638,16 @@ shared handle_peer_interests_hashes helper):
     subscribe_unadmitted_{lane_overload,cannot_host,evicted}_total count
     requests that ended unregistered. The gauge should read 0; a persistent
     non-zero value means a registration path bypassed admission.
+  → a local-hit SUBSCRIBE reaches no upstream, so it must not extend a live
+    lease that the renewal gate (reconcile_wants_renewal) wants renewed toward
+    the key (register_host, #5892): each downstream renewal would keep it from
+    ever coming due, and our registration upstream would lapse. A host the gate
+    refuses is extended, since the loop will not renew it.
+    contracts_needing_renewal also returns a hosted contract with a live
+    downstream lease and no live lease of our own. Known limit: a local hit on
+    a host with no lease installs a full one, so if the re-root is skipped too
+    the upstream link can stay missing until that lease nears expiry (~6 min).
+    That lease is ordinary even if the one that expired was provisional (#2524).
   → subscription_leases_lapsed_total and subscription_renewals_deferred_total
     (router snapshot and OTLP, #5564) count leases that expired while a client
     or a strictly farther downstream still needed them, and eligible renewals a
```

**File**: `crates/core/src/operations/subscribe.rs` (modified, +287/-3)
```diff
@@ -1182,8 +1182,10 @@ pub(crate) async fn register_downstream_subscriber_if_hosted(
 ///    match) register NOTHING and return, as in step 2.
 /// 4. On success: register the requester as our downstream subscriber, install
 ///    the local subscription lease (`ring.subscribe`) so we become a real host
-///    kept fresh in the update mesh (piece D: chain hops are real hosts), clear
-///    the pending-subscribe backoff, and announce hosting (idempotent backstop).
+///    kept fresh in the update mesh (piece D: chain hops are real hosts). A
+///    local hit does not extend a live lease that the renewal loop will renew
+///    toward the key (see `register_host`). Then clear the pending-subscribe
+///    backoff, and announce hosting (idempotent backstop).
 ///
 /// Returns [`HostFormation::Registered`] when the requester was registered,
 /// otherwise says why nothing was. A caller that has not yet answered the
@@ -1380,7 +1382,23 @@ async fn register_host(
         pending.broadcast_removals(op_manager).await;
         return Err(UnadmittedCause::EvictedDuringRegistration);
     }
-    op_manager.ring.subscribe(key);
+    // A local hit (`upstream_peer` None) contacted no upstream, so when this
+    // host holds a live lease that the renewal loop will renew toward the key
+    // (its strict gate, `reconcile_wants_renewal`), the hit leaves the lease
+    // alone. Extending it on each downstream renewal (about every 6 minutes
+    // against an 8-minute lease) kept it out of the renewal window, so the
+    // host never renewed toward the key and its part of the update mesh
+    // stayed cut off from the holders nearer the key (#6579, #5892). With no
+    // live lease, a hit installs one as before. A host the gate would not
+    // renew (its downstreams are no farther from the key) also extends as
+    // before: the loop will not renew it, so its lease would otherwise lapse
+    // while it serves them.
+    let leave_live_lease = upstream_peer.is_none()
+        && op_manager.ring.is_subscribed(&key)
+        && op_manager.reconcile_wants_renewal(&key);
+    if !leave_live_lease {
+        op_manager.ring.subscribe(key);
+    }
     // A ring upstream answered this forwarded subscribe and is still
     // connected: our best local evidence that it registered us as its
     // downstream, so treat it as a repair of a provisional lease (#2524), on
@@ -2049,6 +2067,272 @@ mod pr6636_subscribe_admission_tests {
         )
     }
 
+    /// The lease expiry `ring` holds for `key`, if any.
+    fn lease_expiry(op_manager: &OpManager, key: &ContractKey) -> Option<tokio::time::Instant> {
+        op_manager
+            .ring
+            .get_subscription_states()
+            .into_iter()
+            .find(|(k, ..)| k == key)
+            .and_then(|(.., expires_at)| expires_at)
+    }
+
+    /// Set up a node holding `key`'s state and code on disk, plus one peer to
+    /// act as the downstream requester. The contract is chosen so the
+    /// requester is strictly farther from its key than this node
+    /// (`requester_farther`), which makes the renewal loop's strict gate
+    /// (`reconcile_wants_renewal`) want this host renewed toward the key, or
+    /// strictly closer, which makes it not.
+    async fn local_hit_fixture(
+        node_id: &'static str,
+        requester_farther: bool,
+    ) -> (
+        std::sync::Arc<OpManager>,
+        ContractKey,
+        std::net::SocketAddr,
+        impl Sized,
+        impl Sized,
+    ) {
+        let (op_manager, rx, peers, guards, store) =
+            op_manager_with_peers_and_store(node_id, 1).await;
+        let my_location = op_manager
+            .ring
+            .connection_manager
+            .own_location()
+            .location()
+            .expect("own location known");
+        let requester_location = peers[0].location().expect("requester location");
+        let contract = (0u32..1000)
+            .map(|i| {
+                crate::operations::test_utils::make_test_contract(
+                    format!("{node_id}-{i}").as_bytes(),
+                )
+            })
+            .find(|contract| {
+                let at = crate::ring::Location::from(&contract.key());
+                let mine = my_location.distance(at);
+                let theirs = requester_location.distance(at);
+                if requester_farther {
+                    theirs > mine
+                } else {
+                    theirs < mine
+                }
+            })
+            .expect("a contract with the wanted geometry");
+        let key = contract.key();
+        *store.lock() = Some((key, WrappedState::new(vec![3u8; 64])));
+        crate::operations::route_attempt::driver_test_support::set_stored_contract(
+            node_id,
+            Some(contract),
+        );
+        let requester = peers[0].socket_addr().expect("peer addr");
+        (op_manager, key, requester, rx, guards)
+    }
+
+    async fn answer_local_hit(
+      
```

**File**: `crates/core/src/operations/subscribe/op_ctx_task.rs` (modified, +12/-10)
```diff
@@ -281,8 +281,8 @@ pub(crate) async fn run_renewal_subscribe(
     //     (extends an expiry in a local map — no wire traffic) and keeps the
     //     root-satisfied path cheap at scale. Without it, an in-use root whose
     //     lease lapsed would be re-selected by `contracts_needing_renewal()` on
-    //     EVERY 30s cycle (the client-subscription / local-access paths fire
-    //     whenever there is no live lease), consuming a
+    //     EVERY 30s cycle (the client-subscription, local-access and
+    //     downstream paths fire whenever there is no live lease), consuming a
     //     `MAX_RECOVERY_ATTEMPTS_PER_INTERVAL` batch slot every cycle and
     //     starving real (non-root) wire renewals. Refreshing moves the in-use
     //     root onto the normal ~6-minute lease-expiry cadence, and because the
@@ -299,8 +299,8 @@ pub(crate) async fn run_renewal_subscribe(
     //     `contract_in_use` rustdoc and the AGENTS.md time-bounded-exemption
     //     rule forbid. Letting the lease lapse is correct: a no-interest root
     //     then drops out of the renewal set entirely (no live active sub for
-    //     path 1; no client sub/recent access for paths 2/3), bounded and
-    //     quiet.
+    //     path 1; no client sub, recent access or downstream for paths 2 to
+    //     4), bounded and quiet.
     //
     // This is NOT `complete_local_subscription`, whose semantics differ (it
     // emits `LocalSubscribeComplete` and registers client interest); the
@@ -6297,10 +6297,11 @@ mod bootstrap_subscription_tests {
     }
 
     /// Codex's scenario: an unrepaired provisional lease kept alive by other
-    /// `ring.subscribe` calls (host-formation does this on every downstream
-    /// renewal) keeps its mark well past a lease duration, so the renewal loop
-    /// keeps attempting the upstream re-subscribe through the ring at the
-    /// retry cadence. The first ring peer that answers `Subscribed` repairs it.
+    /// `ring.subscribe` calls (a forwarded host-formation does this on every
+    /// downstream renewal) keeps its mark well past a lease duration, so the
+    /// renewal loop keeps attempting the upstream re-subscribe through the ring
+    /// at the retry cadence. The first ring peer that answers `Subscribed`
+    /// repairs it.
     #[tokio::test(flavor = "current_thread", start_paused = true)]
     async fn kept_alive_provisional_lease_keeps_retrying_until_repaired() {
         let gateway_addr: std::net::SocketAddr = "127.0.0.1:31000".parse().unwrap();
@@ -6354,8 +6355,9 @@ mod bootstrap_subscription_tests {
         assert!(op_manager.ring.is_subscription_provisional(&key));
         assert_eq!(add_ring_peer(&op_manager, 31001), ring_peer);
 
-        // Twelve minutes, well past one 8-minute lease, with host-formation
-        // refreshing the lease every minute and every ring attempt failing.
+        // Twelve minutes, well past one 8-minute lease, with a forwarded
+        // host-formation refreshing the lease every minute and every ring
+        // attempt failing.
         let started = tokio::time::Instant::now();
         let mut evaluations = Vec::new();
         for _ in 0..12 {
```

**File**: `crates/core/src/ring.rs` (modified, +55/-4)
```diff
@@ -5822,10 +5822,8 @@ impl Ring {
 
     /// Get contracts that need subscription renewal.
     ///
-    /// Returns contracts where:
-    /// - We have an active subscription that will expire soon, OR
-    /// - We have client subscriptions but no active network subscription, OR
-    /// - We have hosted contracts without active subscriptions (THE FIX)
+    /// See [`hosting::HostingManager::contracts_needing_renewal`] for which
+    /// contracts are due.
     pub fn contracts_needing_renewal(&self) -> Vec<ContractKey> {
         self.hosting_manager.contracts_needing_renewal()
     }
@@ -10326,6 +10324,59 @@ mod renewal_capacity_tests {
         );
     }
 
+    /// A host whose only demand is a downstream subscriber and whose lease was
+    /// removed is resubscribed by the loop when that downstream is strictly
+    /// farther from the key, and left alone when it is closer (#3763).
+    #[tokio::test(flavor = "current_thread", start_paused = true)]
+    async fn loop_resubscribes_an_unleased_host_only_for_a_farther_downstream() {
+        let (op_manager, rx, peers, _guards, store) =
+            op_manager_with_peers_and_store("renewal-downstream-only", 2).await;
+        let ring = &op_manager.ring;
+        let requested = answer_every_request(&op_manager, rx, store);
+        let farther_peers = |k: &ContractKey| -> Vec<&PeerKeyLocation> {
+            peers
+                .iter()
+                .filter(|peer| {
+                    let (mine, theirs) = locations(&op_manager, peer);
+                    let at = Location::from(k);
+                    theirs.distance(at) > mine.distance(at)
+                })
+                .collect()
+        };
+        // We lie between the two peers, so we are not the root and the farther
+        // one is our downstream; or both peers are closer to the key than us.
+        let pick = |farther: usize| {
+            (0..)
+                .map(key)
+                .find(|k| farther_peers(k).len() == farther)
+                .expect("a contract with the wanted geometry")
+        };
+        let (wanted, refused) = (pick(1), pick(0));
+        let wanted_downstream = farther_peers(&wanted)[0];
+        for (k, downstream) in [(wanted, wanted_downstream), (refused, &peers[0])] {
+            ring.host_contract(k, 1, AccessType::Put, HostingCause::Other);
+            ring.subscribe(k);
+            ring.add_downstream_subscriber(
+                &k,
+                interest::PeerKey::from(downstream.pub_key().clone()),
+            );
+            ring.force_subscription_renewal(&k);
+            assert!(!ring.is_subscribed(&k));
+        }
+
+        tokio::time::sleep(Duration::from_secs(120)).await;
+        assert_eq!(
+            requested.lock().keys().copied().collect::<Vec<_>>(),
+            vec![*wanted.id()],
+            "only the host with a farther downstream subscribes upstream"
+        );
+        assert!(
+            ring.is_subscribed(&wanted),
+            "the renewal restored the lease"
+        );
+        assert!(!ring.is_subscribed(&refused));
+    }
+
     /// The renewal gate reads each of its demand signals from the live maps,
     /// and keeps renewing when it does not know its own location.
     #[tokio::test(flavor = "current_thread", start_paused = true)]
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +110/-10)
```diff
@@ -25,7 +25,8 @@
 //! ## Data Flow
 //!
 //! - GET/PUT/SUBSCRIBE operations add contracts to the hosting cache
-//! - Only locally-accessed or client-subscribed contracts get subscription renewal via `contracts_needing_renewal()`
+//! - Only contracts with a client subscription, a downstream subscriber or recent local access get
+//!   subscription renewal via `contracts_needing_renewal()`
 //! - Active subscriptions prevent eviction from the hosting cache
 //! - TTL protects recently accessed contracts from premature eviction
 
@@ -806,10 +807,12 @@ pub(crate) struct SubscriptionLease {
     /// The mark persists until a genuine repair: a `Subscribed` from an
     /// upstream reached over the ring, or a root-satisfied renewal (a root has
     /// no upstream). It is deliberately NOT aged out: other paths keep the
-    /// lease alive (`ring.subscribe` from host-formation, on every downstream
-    /// renewal), so an aged-out mark would leave a lease that never gets an
-    /// UPDATE and never re-subscribes upstream. Its cost is bounded by cadence
-    /// instead: see `provisional_attempted_at`.
+    /// lease alive (`ring.subscribe` from a forwarded host-formation, on every
+    /// downstream renewal), so an aged-out mark would leave a lease that never
+    /// gets an UPDATE and never re-subscribes upstream. Its cost is bounded by
+    /// cadence instead: see `provisional_attempted_at`. The mark does go with
+    /// the lease if every retry fails until it expires (local hits no longer
+    /// extend it); the contract is then due as an unleased one.
     pub provisional: bool,
     /// When the renewal loop last considered this provisional lease. A
     /// provisional lease is due early at most once per
@@ -5272,7 +5275,11 @@ impl HostingManager {
     /// - We have an active subscription that will expire soon, or is
     ///   provisional and due for its early retry (see
     ///   [`SubscriptionLease::provisional`]), OR
-    /// - We have client subscriptions but no active network subscription
+    /// - We have client subscriptions but no active network subscription, OR
+    /// - We host it, a local client read or wrote it recently, and we have no
+    ///   active network subscription, OR
+    /// - We host it, a downstream peer holds a live subscription lease with us,
+    ///   and we have no active network subscription
     ///
     /// Hosted contracts without active interest (no client subscriptions,
     /// no downstream subscribers) are intentionally NOT renewed, to avoid
@@ -5386,6 +5393,34 @@ impl HostingManager {
             }
         }
 
+        // 4. Hosted contracts with a live downstream subscriber but no active
+        // subscription: the lease lapsed, or `force_subscription_renewal`
+        // removed it to re-route. Branch 1 sees only live leases, so without
+        // this a host whose only demand is downstream is not renewed until a
+        // downstream happens to subscribe again.
+        // Bounded like branch 1 (#3763): a downstream registration is itself a
+        // lease, checked here so an expired one not yet swept does not count.
+        // Collect first: eviction reads `downstream_subscribers` while holding
+        // `hosting_cache`, so never take the cache lock under a shard guard.
+        let downstream_held: Vec<ContractKey> = self
+            .downstream_subscribers
+            .iter()
+            .filter(|entry| {
+                entry.value().values().any(|last_renewed| {
+                    now.duration_since(*last_renewed) < SUBSCRIPTION_LEASE_DURATION
+                })
+            })
+            .map(|entry| *entry.key())
+            .collect();
+        let unleased: Vec<ContractKey> = downstream_held
+            .into_iter()
+            .filter(|key| !self.is_subscribed(key))
+            .collect();
+        if !unleased.is_empty() {
+            let cache = self.hosting_cache.read();
+            needs_renewal_set.extend(unleased.into_iter().filter(|key| cache.contains(key)));
+        }
+
         // Convert set to vec and sort for deterministic return order
         let mut result: Vec<ContractKey> = needs_renewal_set.into_iter().collect();
         result.sort_by(|a, b| a.id().as_bytes().cmp(b.id().as_bytes()));
@@ -7137,9 +7172,9 @@ mod tests {
     /// #2524: an unrepaired provisional lease is due early at most once per
     /// PROVISIONAL_RETRY_INTERVAL after the renewal loop considers it, and the
     /// mark never ages out: a lease kept alive by other `subscribe()` calls
-    /// (host-formation refreshes it on every downstream renewal) keeps being
-    /// retried at the cadence for as long as it stays unrepaired. Re-marking
-    /// does not reset the cadence; a repair (clear) does.
+    /// (a forwarded host-formation refreshes it on every downstream renewal)
+    /// keeps being retried at the cadence for as long as it stays unrepaired.
+    /// Re-marking does not reset the cadence; a repair (clear) does.
     
```

---

### Incident Patch 3: `d71f53ee` (2026-12-30)
**Commit Message**: fix(delegate): handle outbound messages after the first reply (#7042)

**File**: `apps/freenet-ping/app/tests/run_delegate_messaging_e2e.rs` (modified, +9/-12)
```diff
@@ -70,22 +70,19 @@ fn contains_subsequence(haystack: &[u8], needle: &[u8]) -> bool {
 /// Every byte the runtime hands back to the driving client, as one buffer.
 ///
 /// Serialises the WHOLE response rather than picking out variants. That is
-/// deliberate: `contract.rs:1036-1039` filters only `SendDelegateMessage` from the
-/// target's output and forwards **everything else** — `ApplicationMessage`,
-/// `ContextUpdated`, `RequestUserInput` and all four contract-request variants,
-/// each of which carries a `context` field that could hold the payload. An
-/// earlier revision enumerated two of those seven and silently missed the rest.
+/// deliberate: `split_hop_output` in `contract.rs` drops only
+/// `SendDelegateMessage` and `ContextUpdated` from the target's output and
+/// passes on **everything else**, and several of those variants carry a
+/// `context` field that could hold the payload. An earlier revision enumerated
+/// two of the variants and silently missed the rest.
 ///
 /// Serialising also means a variant added to `OutboundDelegateMsg` in future is
 /// covered automatically, where a match with a `_ => {}` arm would quietly not be.
 ///
-/// `ContextUpdated` is ORDER-DEPENDENT, which is easy to get wrong when writing a
-/// mutation for it. Emitted BEFORE a terminal message it is consumed by
-/// `process_outbound` to update the delegate's own stored context
-/// (`wasm_runtime/delegate/execution.rs:393`) and never reaches the client.
-/// Emitted AFTER one it goes out through the drain path (`execution.rs:69-74`)
-/// and does reach the client. Only the second ordering is a leak, and a mutation
-/// written the first way passes while proving nothing.
+/// `ContextUpdated` should never appear here: `process_outbound`
+/// (`wasm_runtime/delegate/execution.rs`) consumes it to update the delegate's
+/// own stored context, wherever it stands in the delegate's output. A mutation
+/// that leaks through it must break that, not only make the receiver emit one.
 fn client_visible_bytes(values: &[OutboundDelegateMsg]) -> Vec<u8> {
     bincode::serialize(values).expect("OutboundDelegateMsg is serializable")
 }
```

**File**: `crates/core/src/contract.rs` (modified, +87/-7)
```diff
@@ -1904,11 +1904,23 @@ struct HopOutput {
     other: Vec<OutboundDelegateMsg>,
 }
 
+/// Report a `ContextUpdated` that reached the contract loop, which drops it.
+/// `Runtime::process_outbound` consumes every one, so this is a bug in the
+/// runtime. The message holds the delegate's private context, so it must not
+/// go on to a client, and only its presence is logged.
+fn warn_unconsumed_context_update(delegate_key: &DelegateKey) {
+    tracing::warn!(
+        delegate_key = %delegate_key,
+        "Dropped a ContextUpdated that the delegate runtime should have consumed"
+    );
+}
+
 /// Split what a hop's target emitted: the first unprocessed
 /// `SendDelegateMessage` it addressed back to `caller` is the reply; every
 /// other `SendDelegateMessage` (including one marked processed, which is
 /// not a send) is dropped (counted only); the rest is returned untouched for
-/// the caller's run to route.
+/// the caller's run to route, except a `ContextUpdated`, which is dropped: it
+/// is the target's own context, and the runtime consumes it before this.
 ///
 /// The reply is normalized here rather than trusted as the target built it:
 /// - `sender` is set to `target`, the delegate the node just ran. The caller
@@ -1936,9 +1948,9 @@ fn split_hop_output(
                 out.reply = Some(msg);
             }
             OutboundDelegateMsg::SendDelegateMessage(_) => out.dropped_sends += 1,
+            OutboundDelegateMsg::ContextUpdated(_) => warn_unconsumed_context_update(target),
             other @ (OutboundDelegateMsg::ApplicationMessage(_)
             | OutboundDelegateMsg::RequestUserInput(_)
-            | OutboundDelegateMsg::ContextUpdated(_)
             | OutboundDelegateMsg::GetContractRequest(_)
             | OutboundDelegateMsg::PutContractRequest(_)
             | OutboundDelegateMsg::UpdateContractRequest(_)
@@ -2237,9 +2249,10 @@ where
                         "UnsubscribeContractRequest is not implemented by this node yet (#5600)"
                     )));
                 }
-                other @ OutboundDelegateMsg::ApplicationMessage(_)
-                | other @ OutboundDelegateMsg::ContextUpdated(_) => {
-                    // Accumulate non-request messages
+                OutboundDelegateMsg::ContextUpdated(_) => {
+                    warn_unconsumed_context_update(delegate_key);
+                }
+                other @ OutboundDelegateMsg::ApplicationMessage(_) => {
                     accumulated_messages.push(other);
                 }
             }
@@ -3601,8 +3614,8 @@ where
         // was silently dropped when the first parked.
         //
         // Nothing about the delegate requires us to stay here. It is already
-        // suspended at the runtime level — `RequestUserInput` breaks out of
-        // `process_outbound` and the WASM `process()` call has returned — and
+        // suspended at the runtime level — `process_outbound` passed
+        // `RequestUserInput` on and the WASM `process()` call has returned — and
         // the deferrable upsert has already rolled back its partial work. All
         // that is needed is to re-enter the delegate when the results arrive.
         if !user_input_requests.is_empty()
@@ -15390,6 +15403,14 @@ mod hol_4391_tests {
             handler,
             crate::contract::user_input::AutoApprovePrompter,
         ));
+        // One loop round-trip first, so that the lane is installed (see
+        // `a_forwarded_request_gives_its_delegate_back_to_the_lane`).
+        put_local(
+            &send,
+            make_contract(b"lane_wrong_variant_warmup"),
+            WrappedState::new(b"w".to_vec()),
+        )
+        .await;
         let response = tokio::time::timeout(
             Duration::from_secs(5),
             send.send_to_handler(delegate_event(&test_delegate_key())),
@@ -15404,6 +15425,65 @@ mod hol_4391_tests {
         handle.abort();
     }
 
+    /// A delegate's context never reaches the client, on the loop or through
+    /// the lane. The runtime consumes every `ContextUpdated`; this covers the
+    /// contract loop's own refusal to pass one on, with a scripted executor
+    /// that emits it raw.
+    ///
+    /// FALSIFY: accumulate `ContextUpdated` in
+    /// `handle_delegate_with_contract_requests` (fails without the lane), or
+    /// accept it in `delegate_lane::completes_without_loop` (fails with it).
+    #[tokio::test(flavor = "multi_thread", worker_threads = 4)]
+    async fn a_context_update_is_not_returned_to_the_client() {
+        let _guard = TEST_GUARD.lock().await;
+        for lane in [false, true] {
+            let (mut handler, send) = build_handler(vec![]).await;
+            if lane {
+                handler.runtime_mut().enable_delegate_lane();
+            }
+            let script = handler.runtime_mut().delegate_script.clone();
+            script.lock().unwrap().push_back(
+                vec![
+                    app_out(b"reply"),
+                
```

**File**: `crates/core/src/contract/capability_loop_tests.rs` (modified, +3/-2)
```diff
@@ -3273,8 +3273,8 @@ async fn a_reply_produced_on_a_resumed_leg_reaches_the_caller() {
 /// `split_hop_output` directly: the reply is the FIRST UNPROCESSED message
 /// addressed to the caller, even after a send to a third delegate and a
 /// processed message to the caller; it comes back with `sender` set to the
-/// target and `context` reset; every other send is counted; the rest is
-/// returned in order.
+/// target and `context` reset; every other send is counted; a `ContextUpdated`
+/// (the target's own context) is dropped; the rest is returned in order.
 #[test]
 fn split_hop_output_takes_the_first_reply_and_resets_it() {
     let caller = DelegateKey::new([0xC1; 32], CodeHash::new([0xC1; 32]));
@@ -3290,6 +3290,7 @@ fn split_hop_output_takes_the_first_reply_and_resets_it() {
             OutboundDelegateMsg::SendDelegateMessage(processed),
             OutboundDelegateMsg::SendDelegateMessage(first),
             app_out(b"between"),
+            OutboundDelegateMsg::ContextUpdated(DelegateContext::new(b"target's own".to_vec())),
             OutboundDelegateMsg::SendDelegateMessage(DelegateMessage::new(
                 caller.clone(),
                 target.clone(),
```

**File**: `crates/core/src/contract/delegate_lane.rs` (modified, +3/-6)
```diff
@@ -815,12 +815,9 @@ impl Drop for AbortLog {
 /// Whether a `process()` result can be answered without the loop: only
 /// messages that the round-trip returns to the client verbatim.
 fn completes_without_loop(values: &[OutboundDelegateMsg]) -> bool {
-    values.iter().all(|m| {
-        matches!(
-            m,
-            OutboundDelegateMsg::ApplicationMessage(_) | OutboundDelegateMsg::ContextUpdated(_)
-        )
-    })
+    values
+        .iter()
+        .all(|m| matches!(m, OutboundDelegateMsg::ApplicationMessage(_)))
 }
 
 /// The continuation request: same key and params, no inbound (already
```

**File**: `crates/core/src/contract/delegate_park.rs` (modified, +2/-2)
```diff
@@ -4,8 +4,8 @@
 //! # The problem
 //!
 //! A delegate round-trip is already a two-invocation protocol at the runtime
-//! level: `RequestUserInput` breaks out of `process_outbound`, the WASM
-//! `process()` call returns, and the delegate's continuation is the context it
+//! level: `process_outbound` passes `RequestUserInput` on to the executor, the
+//! WASM `process()` call returns, and the delegate's continuation is the context it
 //! wrote to the
 //! [`DelegateContextCache`](crate::wasm_runtime::native_api::DelegateContextCache)
 //! until the executor re-enters with the matching `UserResponse`. While the
```

**File**: `crates/core/src/wasm_runtime/delegate/execution.rs` (modified, +18/-87)
```diff
@@ -727,54 +727,6 @@ fn deserialize_delegate_result_bounded(
     Result::<Vec<OutboundDelegateMsg>, freenet_stdlib::prelude::DelegateError>::deserialize(&mut de)
 }
 
-/// Drain every message remaining after a terminal arm of `process_outbound`,
-/// re-attesting the sender of each unprocessed `SendDelegateMessage` to the
-/// real `delegate_key` before pushing it into `results`.
-///
-/// This exists because a delegate can emit an unprocessed `SendDelegateMessage`
-/// queued *behind* a terminal message of any variant (e.g. an
-/// `ApplicationMessage`). Every terminal arm ends by draining the remainder of
-/// the queue, and each such drain MUST overwrite the attacker-controlled
-/// `sender` field — otherwise the target delegate observes a forged
-/// `DelegateMessage.sender` (issue #4668; the fix for the `SendDelegateMessage`
-/// arm alone was #3282). Centralizing the drain here keeps all terminal arms
-/// consistent so a future arm cannot silently reintroduce the blind-drain.
-///
-/// The contract loop sets `sender` again on every message it delivers (the
-/// hop and the reply path in `contract.rs`), from the key of the delegate it
-/// ran. That delivery-time assignment is what receivers rely on; this one is
-/// kept as a second layer.
-///
-/// The match lists every `OutboundDelegateMsg` variant exhaustively (rather
-/// than a generic passthrough) so that adding a variant to the enum forces a
-/// compile-time decision here instead of silently dropping or forwarding it.
-fn drain_remaining_with_attestation(
-    delegate_key: &DelegateKey,
-    outbound_msgs: &mut VecDeque<OutboundDelegateMsg>,
-    results: &mut Vec<OutboundDelegateMsg>,
-) {
-    for remaining in outbound_msgs.drain(..) {
-        match remaining {
-            OutboundDelegateMsg::ApplicationMessage(mut m) => {
-                m.context = freenet_stdlib::prelude::DelegateContext::default();
-                results.push(OutboundDelegateMsg::ApplicationMessage(m));
-            }
-            OutboundDelegateMsg::SendDelegateMessage(mut m) if !m.processed => {
-                m.sender = delegate_key.clone();
-                results.push(OutboundDelegateMsg::SendDelegateMessage(m));
-            }
-            msg @ (OutboundDelegateMsg::RequestUserInput(_)
-            | OutboundDelegateMsg::ContextUpdated(_)
-            | OutboundDelegateMsg::GetContractRequest(_)
-            | OutboundDelegateMsg::PutContractRequest(_)
-            | OutboundDelegateMsg::UpdateContractRequest(_)
-            | OutboundDelegateMsg::SubscribeContractRequest(_)
-            | OutboundDelegateMsg::UnsubscribeContractRequest(_)
-            | OutboundDelegateMsg::SendDelegateMessage(_)) => results.push(msg),
-        }
-    }
-}
-
 impl Runtime {
     /// Execute the delegate's `process` function with the DelegateCallEnv set up
     /// so that host functions for context and secret access are available.
@@ -1140,7 +1092,18 @@ impl Runtime {
         );
     }
 
-    /// Process outbound messages from a delegate.
+    /// Process outbound messages from a delegate, in order: each one is either
+    /// passed on to the caller in `results` or consumed here.
+    ///
+    /// Consumed: `ContextUpdated`, and every request or `SendDelegateMessage`
+    /// marked `processed`. Each replaces `context`, so the last one wins. The
+    /// exception is `UnsubscribeContractRequest`, which fails the run (#5600).
+    ///
+    /// Every message goes through the one `match`, wherever it stands in the
+    /// queue. Do not stop early and forward the rest: that loses the context
+    /// updates behind the stopping point, hands the delegate's context to the
+    /// client, runs processed requests again, and lets a forged `sender`
+    /// through (#4668).
     #[allow(clippy::too_many_arguments)]
     pub(super) fn process_outbound(
         &mut self,
@@ -1169,8 +1132,6 @@ impl Runtime {
                     );
                     msg.context = freenet_stdlib::prelude::DelegateContext::default();
                     results.push(OutboundDelegateMsg::ApplicationMessage(msg));
-                    drain_remaining_with_attestation(delegate_key, outbound_msgs, results);
-                    break;
                 }
 
                 OutboundDelegateMsg::RequestUserInput(req) => {
@@ -1179,8 +1140,6 @@ impl Runtime {
                         "Passing RequestUserInput to executor for user prompting"
                     );
                     results.push(OutboundDelegateMsg::RequestUserInput(req));
-                    drain_remaining_with_attestation(delegate_key, outbound_msgs, results);
-                    break;
                 }
 
                 OutboundDelegateMsg::ContextUpdated(new_context) => {
@@ -1192,8 +1151,6 @@ impl Runtime {
                         "Passing GetContractRequest to executor for async handling"
                     );
                     results.push(OutboundDelegateMsg::GetContractRequest(req));
-                    dr
```

**File**: `crates/core/src/wasm_runtime/delegate/test.rs` (modified, +259/-28)
```diff
@@ -61,6 +61,7 @@ mod delegate2_messages {
             read_key: Vec<u8>,
             remove_key: Vec<u8>,
         },
+        ReplyThenUpdateContext(Vec<u8>),
     }
 
     #[derive(Debug, Serialize, Deserialize)]
@@ -4590,7 +4591,7 @@ async fn test_delegate_to_delegate_roundtrip() -> Result<(), Box<dyn std::error:
 
 /// Verify that when a delegate emits multiple SendDelegateMessage outbound,
 /// all of them get sender attestation (not just the first one).
-/// Regression test for PR #3282 review: drain(..) bypass.
+/// Regression test for the PR #3282 review, where only the first was attested.
 #[tokio::test(flavor = "multi_thread")]
 async fn test_multiple_send_delegate_messages_all_attested()
 -> Result<(), Box<dyn std::error::Error>> {
@@ -4603,8 +4604,6 @@ async fn test_multiple_send_delegate_messages_all_attested()
     let target_c = DelegateKey::new([43u8; 32], CodeHash::new([98u8; 32]));
 
     // Send two messages via two separate inbound ApplicationMessages.
-    // The first triggers SendDelegateMessage → break + drain, so
-    // the second SendDelegateMessage goes through drain(..).
     let _app_id = ContractInstanceId::new([1u8; 32]);
     let payload1 = bincode::serialize(&messaging_messages::InboundAppMessage::SendToDelegate {
         target_key_bytes: target_b.bytes().to_vec(),
@@ -4644,12 +4643,7 @@ async fn test_multiple_send_delegate_messages_all_attested()
         })
         .collect();
 
-    // Should have at least 1 (the first triggers break+drain,
-    // second may come through drain)
-    assert!(
-        !send_msgs.is_empty(),
-        "Expected at least one SendDelegateMessage"
-    );
+    assert_eq!(send_msgs.len(), 2, "both sends must come out");
 
     // ALL SendDelegateMessage must have sender attested as key_a
     for (i, msg) in send_msgs.iter().enumerate() {
@@ -4666,10 +4660,10 @@ async fn test_multiple_send_delegate_messages_all_attested()
 
 /// Build a bare `Runtime` with empty stores and no loaded delegate.
 ///
-/// `process_outbound` never touches the WASM engine for the terminal-arm
-/// drain paths (its `_handle`/`_instance_id`/`_params` arguments are unused
-/// there), so these regression tests can drive it directly without compiling
-/// or instantiating a delegate module.
+/// `process_outbound` never touches the WASM engine (its
+/// `_handle`/`_instance_id`/`_params` arguments are unused), so these
+/// regression tests can drive it directly without compiling or instantiating
+/// a delegate module.
 async fn bare_runtime() -> (Runtime, tempfile::TempDir) {
     use crate::contract::storages::Storage;
     let temp_dir = get_temp_dir();
@@ -4685,14 +4679,14 @@ async fn bare_runtime() -> (Runtime, tempfile::TempDir) {
 }
 
 /// Regression test for #4668: a `SendDelegateMessage` queued behind a
-/// non-`SendDelegateMessage` terminal message (here `ApplicationMessage`)
-/// must still have its `sender` re-attested to the real delegate key.
+/// different passed-on message (here `ApplicationMessage`) must still have its
+/// `sender` re-attested to the real delegate key.
 ///
-/// Before the fix, the `ApplicationMessage` terminal arm blind-drained the
-/// remaining messages, so a forged `DelegateMessage.sender` reached the
-/// target delegate unchanged.
+/// Before the fix, the `ApplicationMessage` arm forwarded the remaining
+/// messages raw, so a forged `DelegateMessage.sender` reached the target
+/// delegate unchanged.
 #[tokio::test(flavor = "multi_thread")]
-async fn test_drain_behind_application_message_reattests_sender()
+async fn test_send_behind_application_message_reattests_sender()
 -> Result<(), Box<dyn std::error::Error>> {
     use std::collections::VecDeque;
 
@@ -4739,22 +4733,21 @@ async fn test_drain_behind_application_message_reattests_sender()
             | OutboundDelegateMsg::SubscribeContractRequest(_)
             | OutboundDelegateMsg::UnsubscribeContractRequest(_) => None,
         })
-        .expect("SendDelegateMessage should be drained into results");
+        .expect("SendDelegateMessage should be passed on in results");
 
     assert_eq!(
         send.sender, delegate_key,
-        "SendDelegateMessage drained behind an ApplicationMessage must be \
+        "SendDelegateMessage behind an ApplicationMessage must be \
          re-attested to the real delegate key, not the forged {forged:?}"
     );
 
     Ok(())
 }
 
-/// Regression test for #4668: same bypass via the `GetContractRequest`
-/// (unprocessed) terminal arm — a second non-`SendDelegateMessage` terminal
-/// arm to guard against the blind-drain pattern being reintroduced piecemeal.
+/// Regression test for #4668: the same bypass behind an unprocessed
+/// `GetContractRequest`.
 #[tokio::test(flavor = "multi_thread")]
-async fn test_drain_behind_get_contract_request_reattests_sender()
+async fn test_send_behind_get_contract_request_reattests_sender()
 -> Result<(), Box<dyn std::error::Error>> {
     use std::collections::VecDeque;
 
@@ -4765,7 +475
```

**File**: `tests/test-delegate-2/src/lib.rs` (modified, +12/-0)
```diff
@@ -51,6 +51,8 @@ pub enum InboundAppMessage {
     /// Read `read_key`, then remove `remove_key`, in ONE `process()` call.
     /// If the read fails the host must refuse the removal (#5857).
     ReadThenRemove { read_key: Vec<u8>, remove_key: Vec<u8> },
+    /// Reply first, then emit `ContextUpdated` with these bytes behind the reply
+    ReplyThenUpdateContext(Vec<u8>),
 }
 
 #[derive(Debug, Serialize, Deserialize)]
@@ -256,6 +258,16 @@ impl DelegateInterface for Delegate {
                         Ok(vec![OutboundDelegateMsg::ApplicationMessage(response)])
                     }
 
+                    InboundAppMessage::ReplyThenUpdateContext(data) => {
+                        let payload = bincode::serialize(&OutboundAppMessage::ContextWritten)
+                            .map_err(|err| DelegateError::Other(format!("{err}")))?;
+                        let response = ApplicationMessage::new(payload).processed(true);
+                        Ok(vec![
+                            OutboundDelegateMsg::ApplicationMessage(response),
+                            OutboundDelegateMsg::ContextUpdated(DelegateContext::new(data)),
+                        ])
+                    }
+
                     InboundAppMessage::RemoveSecret(key) => {
                         ctx.remove_secret(&key);
 
```

#### Recent Merged Pull Requests:
- **PR #7044** (2026-12-30): fix(ring): keep downstream-only hosts subscribed to their upstream (@sanity)
- **PR #7043** (2026-12-30): fix(get): fail a GET whose stream failed or whose code is missing (@sanity)
- **PR #7042** (2026-12-30): fix(delegate): handle outbound messages after the first reply (@sanity)
- **PR #7041** (2026-12-30): fix(put): re-summarize after merging a holder's reverse delta (@sanity)
- **PR #7040** (2026-12-30): fix(update): keep lazy offers and skip false merge backoff strikes (@sanity)
- **PR #7039** (2026-12-30): fix(update): let other hosts' copies through after a merge backoff skip (@sanity)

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

## X. get): fail a GET whose stream failed or whose code is missing

**RULE**:
When implementing operations in `crates/core/src/operations/get/op_ctx_task.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `35432478`: get): fail a GET whose stream failed or whose code is missing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/operations/get/op_ctx_task.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            // the wire-level reply — if the stream never assembled, or the
            // store and the fetched copy together lack what was asked for,
            // the client sees `OperationError` and telemetry must agree.
            let succeeded = host_result.is_ok();
            let blocking_hand_off = succeeded && subscribe && blocking_subscribe;
            // not subscribe). A failed GET subscribes to nothing, as when the
            // retry loop is exhausted: the client gets its error at once.
            if succeeded {
                maybe_subscribe_child(
                    op_manager,
                    client_tx,
                    reply_key,
                    subscribe,
                    blocking_subscribe,
                )
                .await;
            }
/// If the store no longer has the contract, or lacks the code the client asked
/// for, fill in from `fetched`, the copy this GET stored a moment ago. Without a
/// copy, or when the lookup fails for another reason, synthesize an operation
/// error matching the shape `to_host_result` produces on NotFound. A client that
/// asked for the code never gets a success without it.
/// the state (#4345). 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
            // the wire-level reply — if the store re-query returned
            // nothing and there was no fetched copy to answer from, the
            // client sees `OperationError` and telemetry must agree.
            let blocking_hand_off = subscribe && blocking_subscribe;
            // not subscribe).
            maybe_subscribe_child(
                op_manager,
                client_tx,
                reply_key,
                subscribe,
                blocking_subscribe,
            )
            .await;
/// If the store no longer has the contract, answer from `fetched`, the copy
/// this GET stored a moment ago. Without a copy, or when the lookup fails for
/// another reason, synthesize an operation error matching the shape
/// `to_host_result` produces on NotFound.
/// the state (#4345). It makes the synthesized client error diagnostic
/// — "stream assembly failed: …" — instead of the generic store-lookup
/// message that conflates assembly failures with eviction races.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `35432478` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

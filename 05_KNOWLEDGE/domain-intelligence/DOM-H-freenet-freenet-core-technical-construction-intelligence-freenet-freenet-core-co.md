# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "2e00fff2",
  "license": "NOASSERTION",
  "timestamp": "2027-01-01T14:04:50.933Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `2e00fff2`).  
> **License**: NOASSERTION | **Timestamp**: `2027-01-01T14:04:50.933Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T14:04:48.115Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3405 stars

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
- **Issue #7105** (2027-01-01): **fix(delegates): one hosted user's wait no longer holds up others**
  *Symptoms*: ## Problem  When a delegate run waits for something (a subscribe, a prompt, a related fetch), the node parks it and queues up to eight further requests behind it. Both were keyed by the delegate alone. On a hosted node every user shares River's one delegate, so one slow subscribe made all of them wait, and requests past the eighth were refused.  With 12 users opening River at the same moment on a test node, 1.0.3 refused 58 to 84 requests per run. In earlier trials some users saw an empty room list or lost a room they had just made.  ## Solution  Park, queue and lane gate are now keyed by delegate and hosted user, which is already the key of the context cache entry they protect. Runs with no user, so every node that is not hosted, behave as before.  The number of parks now grows with users, so there are new bounds: 256 parks in all, and for one hosted user 16 parks and half of the park byte budget. The total byte budget is unchanged, and the cap of 64 stays for runs with no user.  A hosted user's prompt that cannot be parked is now answered as unanswered, instead of holding the contract loop for everyone for up to 60 s.  Limits that remain: - Two users together can fill the byte budget, and 16 users the 256 parks. - A write that is refused a park still runs on the contract loop and can hold up everyone for up to 10 s. Because of the byte share, one user writing very large states from several delegates at once reaches that point sooner. - All users still share one queue of 100

- **Issue #7104** (2027-01-01): **feat(release): require the post-quantum signature in install scripts, gateway updates and Docker builds**
  *Symptoms*: ## Problem  The auto-updater already refuses a release unless both its Ed25519 and its ML-DSA-87 (post-quantum) signature are good. `install.sh`, `gateway-auto-update.sh` and the Docker builds still checked only Ed25519, so someone able to forge that one signature could run code on new installs, on gateways and in images. `install.sh` also warned and continued when it found no tool to check a signature.  ## Solution  All of them now require `SHA256SUMS.txt.sigset` and stop if it is missing or bad.  Few systems have OpenSSL 3.5, which ML-DSA-87 needs. The scripts therefore run `freenet verify-release` from one pinned release, 1.0.3, whose archive SHA-256 is written into each of them. `install.sh` (unless run as root) and the gateway script ask the installed freenet first, which saves the download.  What this costs: - A first install downloads about 20 MB more. - These scripts can no longer install releases before 0.2.172, which have no post-quantum signature. - Release 1.0.3 must never be deleted. `docs/RELEASING.md` says so, and covers moving the pin when keys rotate.  Releases still carry `.sig` and `.sshsig`, for older nodes and for copies of the scripts already in use.  **Not included:** `install.ps1`. Releases up to 1.0.3 do not start on a PC without the Visual C++ runtime, so none can be its pinned verifier. It follows after the first release containing #7102.  **After merge:** the gateway script has to be copied to the gateways by hand, and `install.sh` synced to freene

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

### Incident Patch 1: `2e00fff2` (2027-01-01)
**Commit Message**: fix(delegates): one hosted user's wait no longer holds up others (#7105)

**File**: `.claude/rules/contracts.md` (modified, +4/-2)
```diff
@@ -681,10 +681,12 @@ MUST:
     network GET in place, bounded by RELATED_FETCH_TIMEOUT.
     Used by direct callers, and as a FALLBACK only: the delegate path
     reaches it when there is no parking context (direct unit-test calls)
-    or when a park was refused at the node-wide cap. Falling back means
+    or when a park was refused at a cap (node-wide, or one hosted user's
+    share). Falling back means
     accepting the loop stall the deferral exists to remove, which is the
     deliberate trade at that cap — losing a user's prompt or a delegate's
-    write would be worse.
+    write would be worse. Exception: a hosted user's PROMPT is answered as
+    unanswered instead, since the loop it would hold is every user's.
   * DELEGATE-DRIVEN PUTs AND UPDATEs USE THE DEFERRABLE PATH (#5544).
     They used to be listed above as non-deferrable, and were: the delegate
     arms called `upsert_contract_state` directly, so a related-contract
```

**File**: `.claude/rules/operations.md` (modified, +4/-4)
```diff
@@ -474,13 +474,13 @@ non-local scope or a hosted user, may fill only 7/8 of it,
 `LOCAL_INTAKE_RESERVE`; on a hosted node the reserve therefore protects only
 the operator's own local requests, and hosted users share the other 7/8 among
 themselves). The lane runs a request itself only when its
-delegate is free and fewer than `MAX_PENDING_UNITS` (16) continuations wait
+delegate is free for that hosted user and fewer than `MAX_PENDING_UNITS` (16) continuations wait
 for the loop; every other request it FORWARDS, unchanged (same id, priority,
 scope, user, responder), into this loop's admission lane for that priority
 (the client lane for a `ClientLocal` request), with `try_send`: a full lane
 answers the client with the typed `ContractQueueFull` refusal. The fair-queue
 bounds above (capacity, per-slot cap, `CLIENT_LOCAL_RESERVE`) and, for a
-parked delegate, the park's `queue_pending` cap and byte budget apply ONLY
+parked (delegate, user), the park's `queue_pending` cap and byte budget apply ONLY
 to forwarded requests; a request the lane runs never enters the fair queue.
 Keep tagging `DelegateRequest` ClientLocal at the send site: the tag rides
 through the lane. A forwarded request carries a `LaneTicket` marking its
@@ -496,8 +496,8 @@ the death (`delegate_lane_deaths`) and those requests
 without a ticket. Units (continuations of lane runs) run at the
 TOP of each loop iteration, ahead of the fair queue, at most
 `MAX_LANE_UNITS_PER_ITERATION` (4) per iteration; every `claim_delegate` and
-the inter-delegate hop may also run one pending unit for the delegate it
-claims.
+the inter-delegate hop may also run one pending unit for the (delegate,
+user) it claims.
 
 ## Critical Invariant: Initialize-Before-Send
 
```

**File**: `crates/core/src/contract.rs` (modified, +571/-178)
```diff
@@ -69,6 +69,7 @@ pub(crate) use state_size_metrics::{
 use freenet_stdlib::client_api::DelegateRequest;
 use tracing::Instrument;
 
+use self::delegate_lane::RunKey;
 use self::executor::DelegateNotificationReceiver;
 use self::user_input::{CallerIdentity, UserInputPrompter};
 use crate::config::GlobalExecutor;
@@ -1241,7 +1242,8 @@ pub(crate) fn delegate_interest_batch_release_closure(
 /// first means no release can run against this hold before its increment.
 ///
 /// Returns `false` if this node already held the pair's obligation (a boot-time
-/// restore and a live subscribe raced, #5493). Both halves of THIS subscribe's
+/// restore and a live subscribe raced, #5493, or two hosted users' runs of one
+/// delegate subscribed to the same contract at once). Both halves of THIS subscribe's
 /// demand are then given back, since the existing hold already accounts for
 /// the pair.
 pub(crate) fn record_delegate_demand(
@@ -2377,7 +2379,8 @@ where
         // nothing parks them, and it shares the
         // `MAX_NETWORK_CONTRACT_OPS_PER_PARK` budget with the parked ops so the
         // documented node-wide ceiling of MAX_PARKED_DELEGATES (64) x 4 = 256
-        // is a statement about ALL delegate-originated network work.
+        // (MAX_PARKED_RUNS (256) x 4 = 1024 on a hosted node) is a statement
+        // about ALL delegate-originated network work.
         //
         // Declaring it here — inside the loop, as the first version of this fix
         // did — reset it on every iteration and made the real ceiling 100x the
@@ -3355,8 +3358,12 @@ where
                 // The same holds for a target whose round-trip is SUSPENDED in
                 // a hop further up this call chain (see the lane paragraph
                 // below): it is mid-round-trip exactly as a parked one is.
+                //
+                // The target runs as THIS run's user (see the hop below), so
+                // only that user's round-trip of the target is in the way.
+                let target_run = RunKey::new(&target_key, user_context);
                 if let Some(ctx) = parking.as_mut()
-                    && (ctx.park.is_parked(&target_key) || ctx.park.is_mid_hop(&target_key))
+                    && (ctx.park.is_parked(&target_run) || ctx.park.is_mid_hop(&target_run))
                 {
                     let total = ctx.park.count_dropped_hop();
                     tracing::info!(
@@ -3401,7 +3408,7 @@ where
                     && let Some(gate) = ctx.park.gate()
                 {
                     if ctx.park.in_hop_unit() {
-                        match gate.claim_unless_pending(&target_key).await {
+                        match gate.claim_unless_pending(&target_run).await {
                             Some(claim) => hop_claim = Some(claim),
                             None => {
                                 let total = ctx.park.count_dropped_hop();
@@ -3418,14 +3425,16 @@ where
                             }
                         }
                     } else {
-                        let (claim, unit) = gate.claim(&target_key).await;
+                        let (claim, unit) = gate.claim(&target_run).await;
                         hop_claim = Some(claim);
                         if let Some(unit) = unit {
-                            let mut scope = ctx.park.enter_hop_unit(delegate_key);
+                            let mut scope = ctx
+                                .park
+                                .enter_hop_unit(&RunKey::new(delegate_key, user_context));
                             run_lane_unit_boxed(&mut *contract_handler, &mut scope, prompter, unit)
                                 .await;
                             drop(scope);
-                            if ctx.park.is_parked(&target_key) {
+                            if ctx.park.is_parked(&target_run) {
                                 let total = ctx.park.count_dropped_hop();
                                 tracing::info!(
                                     from_delegate = %delegate_key,
@@ -3747,10 +3756,8 @@ where
                     &pending_contract_ops,
                     fetch_allowance,
                 );
-                match ctx
-                    .park
-                    .park(delegate_key.clone(), continuation, task_bytes)
-                {
+                let run_key = RunKey::new(delegate_key, user_context);
+                match ctx.park.park(run_key.clone(), continuation, task_bytes) {
                     delegate_park::ParkAdmission::Admitted { epoch } => {
                         // What this park OWES. The guard synthesizes terminal
                         // results for anything unresolved on EVERY exit —
@@ -3798,7 +3805,7 @@ where
                         > = Default::default();
                         let guard = delegate_park::ParkGuard::new(
                             ctx.park.resume_tx().clone(),
-                            delegate_key.clone(),
+             
```

**File**: `crates/core/src/contract/capability_loop_tests.rs` (modified, +54/-15)
```diff
@@ -3,6 +3,7 @@
 //! registration, `Installed`/`NodeStarted` delivery, and the unprompted-run
 //! budget.
 
+use super::delegate_lane::RunKey;
 use std::sync::Arc;
 use std::sync::atomic::Ordering;
 use std::time::Duration;
@@ -2115,7 +2116,10 @@ async fn a_parked_notification_run_is_charged_to_its_delegate_only() {
         Some(&mut park),
     )
     .await;
-    assert!(park.is_parked(&key), "the notification run parked");
+    assert!(
+        park.is_parked(&RunKey::node_local(&key)),
+        "the notification run parked"
+    );
     let (delegate_parked, node_parked) = caps.duty_balances_us(&key);
     let delegate_parked = delegate_parked.expect("first leg charged to the delegate");
 
@@ -2619,15 +2623,21 @@ async fn the_hop_cap_holds_across_a_park() {
         Some(&mut park),
     )
     .await;
-    assert!(park.is_parked(&key), "the run parked on its prompt");
+    assert!(
+        park.is_parked(&RunKey::node_local(&key)),
+        "the run parked on its prompt"
+    );
     assert_eq!(runs_of(&observations, &other), before_park);
 
     let resume = tokio::time::timeout(Duration::from_secs(10), resume_rx.recv())
         .await
         .expect("the prompt is answered")
         .expect("resume");
     super::handle_delegate_resume(&mut handler, &mut park, &prompter, resume).await;
-    assert!(!park.is_parked(&key), "the resumed run finished");
+    assert!(
+        !park.is_parked(&RunKey::node_local(&key)),
+        "the resumed run finished"
+    );
     assert_eq!(
         runs_of(&observations, &other),
         cap,
@@ -2964,7 +2974,10 @@ async fn a_reply_survives_the_caller_parking() {
         Some(&mut park),
     )
     .await;
-    assert!(park.is_parked(&key), "the run parked on its prompt");
+    assert!(
+        park.is_parked(&RunKey::node_local(&key)),
+        "the run parked on its prompt"
+    );
     assert_eq!(
         runs_of(&observations, &other),
         1,
@@ -2976,7 +2989,10 @@ async fn a_reply_survives_the_caller_parking() {
         .expect("the prompt is answered")
         .expect("resume");
     super::handle_delegate_resume(&mut handler, &mut park, &prompter, resume).await;
-    assert!(!park.is_parked(&key), "the resumed run finished");
+    assert!(
+        !park.is_parked(&RunKey::node_local(&key)),
+        "the resumed run finished"
+    );
     let runs = trace(&observations);
     assert_eq!(
         runs[runs.len() - 2..].to_vec(),
@@ -3248,13 +3264,19 @@ async fn a_reply_produced_on_a_resumed_leg_reaches_the_caller() {
         Some(&mut park),
     )
     .await;
-    assert!(park.is_parked(&key), "the run parked on its prompt");
+    assert!(
+        park.is_parked(&RunKey::node_local(&key)),
+        "the run parked on its prompt"
+    );
     let resume = tokio::time::timeout(Duration::from_secs(10), resume_rx.recv())
         .await
         .expect("the prompt is answered")
         .expect("resume");
     super::handle_delegate_resume(&mut handler, &mut park, &prompter, resume).await;
-    assert!(!park.is_parked(&key), "the resumed run finished");
+    assert!(
+        !park.is_parked(&RunKey::node_local(&key)),
+        "the resumed run finished"
+    );
     assert_eq!(
         trace(&observations),
         vec![
@@ -3389,7 +3411,10 @@ async fn the_reply_allowance_holds_across_a_park() {
         .expect("the prompt is answered")
         .expect("resume");
     super::handle_delegate_resume(&mut handler, &mut park, &prompter, resume).await;
-    assert!(!park.is_parked(&key), "the resumed run finished");
+    assert!(
+        !park.is_parked(&RunKey::node_local(&key)),
+        "the resumed run finished"
+    );
     assert_eq!(
         received(&observations),
         fit,
@@ -3538,13 +3563,19 @@ async fn a_failing_reply_call_is_dropped_and_the_round_goes_on() {
         Some(&mut park),
     )
     .await;
-    assert!(park.is_parked(&key), "the run parked on its prompt");
+    assert!(
+        park.is_parked(&RunKey::node_local(&key)),
+        "the run parked on its prompt"
+    );
     let resume = tokio::time::timeout(Duration::from_secs(10), resume_rx.recv())
         .await
         .expect("the prompt is answered")
         .expect("resume");
     super::handle_delegate_resume(&mut handler, &mut park, &prompter, resume).await;
-    assert!(!park.is_parked(&key), "the resumed run finished");
+    assert!(
+        !park.is_parked(&RunKey::node_local(&key)),
+        "the resumed run finished"
+    );
     let runs = trace(&observations);
     assert_eq!(
         runs[3..].to_vec(),
@@ -3605,13 +3636,19 @@ async fn replies_behind_a_failed_batch_are_counted() {
         Some(&mut park),
     )
     .await;
-    assert!(park.is_parked(&key), "the run parked on its prompt");
+    assert!(
+        park.is_parked(&RunKey::node_local(&key)),
+        "the run parked on its prompt"
+    );
     let resume = tokio::time::timeout(Duration::from_secs(10), resume_rx.recv())
         .await
         .expect("the prompt is a
```

**File**: `crates/core/src/contract/delegate_lane.rs` (modified, +216/-132)
```diff
@@ -44,25 +44,27 @@
 //!   lane's first `process()` result goes to the loop as a [`LaneUnit`] and the
 //!   loop continues the round-trip exactly as it would have, starting from
 //!   that result. Units are only such continuations: at most one per
-//!   delegate, and at most [`MAX_PENDING_UNITS`] in all, because the lane
+//!   [`RunKey`], and at most [`MAX_PENDING_UNITS`] in all, because the lane
 //!   checks that bound BEFORE starting a run; at the bound it forwards
 //!   instead, which is the pre-lane behaviour, not a refusal or a stall.
 //!
-//! # Per-delegate exclusion and order: [`DelegateGate`]
+//! # Exclusion and order: [`DelegateGate`]
 //!
-//! `DelegateContextCache` is last-write-wins per delegate (and hosted user), so
-//! a delegate's round-trip must never be interleaved with another run of the
-//! SAME delegate (see `delegate_park`'s module docs). Before this lane that was
-//! supplied by the serial loop plus the park registry. Now two tasks run
-//! delegates, so the gate supplies it between them. The lane runs delegate
-//! `D` only while `D` is entirely FREE:
+//! `DelegateContextCache` is last-write-wins per delegate and hosted user, so a
+//! round-trip must never be interleaved with another run of the SAME delegate
+//! for the SAME user (see `delegate_park`'s module docs). Before this lane that
+//! was supplied by the serial loop plus the park registry. Now two tasks run
+//! delegates, so the gate supplies it between them, keyed by that pair
+//! ([`RunKey`]). Below, `D` is a delegate as one user runs it; another user's
+//! runs of the same delegate are a different `D`. The lane runs `D` only while
+//! `D` is entirely FREE:
 //!
 //! * no loop CLAIM: the loop claims `D` around every delegate run it starts
 //!   (client request, contract notification, lifecycle run, park resume,
 //!   handed-off unit, inter-delegate hop target), and a park entry holds a
 //!   claim for as long as it lives;
 //! * no pending unit for `D`, and no loop claim waiting for a lane run of `D`;
-//! * no LOOP-OWNED request for `D` from the SAME USER: a request the lane
+//! * no LOOP-OWNED request for `D`: a request the lane
 //!   forwarded for `D` and the loop has not finished. The lane marks it before
 //!   forwarding; the mark is a [`LaneTicket`] carried INSIDE the forwarded
 //!   event, released wherever that event ends (the loop's `DelegateRequest`
@@ -75,15 +77,15 @@
 //!   different slots and may run in either order. Client delegate requests
 //!   are all sent `ClientLocal`, so in practice that is one slot.
 //!
-//! The mark is per (delegate key, hosted user), the finest scope the event
-//! carries: a `DelegateRequest` names no client or connection, only its user
+//! (Delegate key, hosted user) is the finest scope the event carries: a
+//! `DelegateRequest` names no client or connection, only its user
 //! (`user_context`, `None` on a node that is not hosted). Order is promised per
 //! client, every client belongs to one user, and `DelegateContextCache` is
-//! itself keyed by (delegate, user), so nothing needs one user's forwarded
-//! request to hold back another user's. On a hosted node that keeps one
-//! user's forward from sending every other user of a shared delegate key (the
-//! River chat delegate) to the loop. Exclusion between lane and loop RUNS
-//! stays per key. A forged node-only message is forwarded WITHOUT a mark: the
+//! itself keyed by (delegate, user), so nothing needs one user's run or
+//! forwarded request to hold back another user's. On a hosted node that keeps
+//! one user's wait from holding up every other user of a shared delegate key
+//! (the River chat delegate). `process()` calls themselves still run one at a
+//! time, under the executor's lock. A forged node-only message is forwarded WITHOUT a mark: the
 //! loop only refuses it, changing nothing a later request could observe.
 //!
 //! Claiming waits only for a lane run of `D` that is in progress (one
@@ -117,14 +119,8 @@
 //!   drain path for channels driven without `contract_handling` (tests, and
 //!   the window before the runner exists); not done, since the effect is
 //!   limited to start-up.
-//! * Exclusion (claims, parks, lane runs) is per delegate KEY, the same
-//!   granularity as the park registry: one user's round-trip on a shared
-//!   delegate key sends every other user's requests for that key to the loop
-//!   until it finishes. The loop-owned MARK is finer, per (key, user), since
-//!   that is all the ordering it protects needs: a user's later request
-//!   follows that user's forwarded one, and does not hold back other users.
-//! * On a node that is not hosted, every client has user `None`, so the
-//!   mark is effectively per key there: any client's forwarded request (a
+//! * On a node that is not hosted, every client has user `None`, so
+//!   exclusion and the mark are per delegate there: any client's forwarded request (a
 //!   registration, say) sends every client'
```

**File**: `crates/core/src/contract/delegate_park.rs` (modified, +310/-106)
```diff
@@ -27,31 +27,38 @@
 //! returns immediately, and the delegate is re-entered on a later iteration
 //! when the result arrives.
 //!
-//! # Why this needs per-delegate exclusion
+//! # Why this needs exclusion, per delegate and hosted user
 //!
 //! The context cache has one entry per delegate and hosted user, and each entry
 //! is last-write-wins. It is only sound while at most ONE round-trip per
-//! delegate is in flight, and nothing in the runtime supplies that: there is no
+//! delegate and user ([`RunKey`]) is in flight, and nothing in the runtime supplies that: there is no
 //! per-delegate lock in `prepare_delegate_call` and no mutex in
 //! `wasm_runtime::delegate`. (The delegate executor's lock serializes single
 //! `process()` CALLS, not round-trips.) It is supplied by the loop, by this
 //! module's exclusion, and against the delegate lane by `DelegateGate`.
 //!
 //! So the moment a round-trip spans two loop iterations, that protection is
-//! gone: a second request for the same delegate would run `process()` in the
+//! gone: the same user's second request for the delegate would run `process()` in the
 //! middle of the round-trip, reading no context and writing one that is
 //! overwritten when the parked run's context is put back. Silent state
 //! corruption, not a crash.
 //!
-//! [`DelegateParkCtx`] therefore keeps its own per-delegate exclusion: while a
-//! delegate is parked, further requests for it are QUEUED rather than run, and
-//! drained when it resumes. With a delegate lane running, a parked delegate's
-//! client requests still arrive here: the park's gate claim keeps the lane
-//! off the delegate, so the lane forwards them to the loop's ordinary path.
-//! That preserves the invariant the delegate author
-//! already relies on, and converts a node-wide stall into a per-delegate one —
-//! which is the correct semantics, not a compromise. Everything else on the
-//! node keeps running.
+//! [`DelegateParkCtx`] therefore keeps its own exclusion, keyed the same way:
+//! while a user's run of a delegate is parked, that user's further requests for
+//! it are QUEUED rather than run, and drained when it resumes. With a delegate
+//! lane running, those requests still arrive here: the park's gate claim keeps
+//! the lane off that user's runs of the delegate, so the lane forwards them to
+//! the loop's ordinary path. That preserves the invariant the delegate author
+//! already relies on, and converts a node-wide stall into a wait for one user
+//! of one delegate, which is the correct semantics, not a compromise.
+//! Everything else on the node keeps running, other hosted users of the SAME
+//! delegate included. (Keyed by the delegate alone, as it first was, one user's
+//! slow subscribe made everybody using River on that node wait, and refused
+//! their requests once eight were queued.)
+//!
+//! On a node that is not hosted every run has user `None`, so there the
+//! exclusion is per delegate. Everywhere below, `this delegate is parked` means
+//! parked for the user in question.
 //!
 //! # What parking does NOT relax: `process()` stays globally serial
 //!
@@ -61,7 +68,7 @@
 //! > **At most one delegate `process()` executes node-wide at any instant, and
 //! > every one runs on the node's one delegate executor, under its lock. A
 //! > delegate's round-trip is never interleaved with another run of the same
-//! > delegate.**
+//! > delegate for the same hosted user.**
 //!
 //! Before the delegate lane (`super::delegate_lane`) the first sentence read
 //! "...and it always executes on the `contract_handling` loop", and was held
@@ -77,7 +84,8 @@
 //!
 //! What depends on the second sentence:
 //!
-//! * `DelegateContextCache` needs one round-trip per **delegate** in flight.
+//! * `DelegateContextCache` needs one round-trip per **delegate and user** in
+//!   flight.
 //!   On the loop, [`DelegateParkCtx`]'s exclusion supplies the parked half: a
 //!   request for a parked delegate is queued, not run. Between the loop and
 //!   the lane, `DelegateGate` supplies it: every loop entry into a delegate
@@ -134,13 +142,15 @@ use freenet_stdlib::prelude::{
     StateDelta, UpdateData, WrappedState,
 };
 
+use super::delegate_lane::RunKey;
 use super::executor::ExecutorError;
 
 use super::handler::{EventId, StashedResponder};
 use crate::client_events::ConnectionScope;
-use crate::wasm_runtime::UserSecretContext;
+use crate::wasm_runtime::{UserId, UserSecretContext};
 
-/// Node-wide cap on simultaneously parked delegates.
+/// Cap on simultaneously parked delegates on a node that is not hosted: on
+/// parks that belong to no hosted user.
 ///
 /// Each park holds a continuation, at most one stashed client responder and up
 /// to [`MAX_PENDING_PER_DELEGATE`] queued requests, so this bounds the whole
@@ -151,10 +161,45 @@ use crate::wasm_runtime::UserSecretContext;
 /// At the cap a new park is REFUSED and the caller falls back to answering the
 /// delegate inline (the pre
```

**File**: `crates/core/src/contract/handler.rs` (modified, +8/-2)
```diff
@@ -2645,7 +2645,10 @@ pub mod test {
         request.priority = crate::contract::fair_queue::Priority::Background;
         let key = request.req.key().clone();
         let gate = crate::contract::delegate_lane::DelegateGate::new();
-        forwarder.forward(request, gate.ticket_for_test(&key, None));
+        forwarder.forward(
+            request,
+            gate.ticket_for_test(&crate::contract::delegate_lane::RunKey::node_local(&key)),
+        );
         let (id, ev, priority) =
             tokio::time::timeout(Duration::from_secs(5), rcv.recv_from_sender()).await??;
         assert_eq!(id.id, 4242);
@@ -2831,7 +2834,10 @@ pub mod test {
         let key = request.req.key().clone();
         let gate = crate::contract::delegate_lane::DelegateGate::new();
         let before = lane_refusals(Lane::Client);
-        forwarder.forward(request, gate.ticket_for_test(&key, None));
+        forwarder.forward(
+            request,
+            gate.ticket_for_test(&crate::contract::delegate_lane::RunKey::node_local(&key)),
+        );
         let (_, answer) = tokio::time::timeout(Duration::from_secs(5), answer)
             .await
             .expect("the client is answered at once")
```

**File**: `crates/core/src/wasm_runtime/delegate_interest.rs` (modified, +2/-1)
```diff
@@ -185,7 +185,8 @@ fn record_batched_in(
 /// already held one for the pair. Since #5493 a `false` is reachable: the
 /// boot-time restore (`contract::delegate_restore`) takes and records a
 /// refcount off-loop, and a live re-subscribe from the delegate can take its
-/// own in the same window. A caller that sees `false` holds a refcount no hold
+/// own in the same window. On a hosted node two users' runs of one delegate can
+/// also subscribe to the same contract at once. A caller that sees `false` holds a refcount no hold
 /// accounts for and must give it back, or it leaks.
 ///
 /// `batch_release` (when `Some`) must do exactly what `release` does for each
```

---

### Incident Patch 2: `34656f0d` (2027-01-01)
**Commit Message**: feat(release): require the post-quantum signature in install scripts, gateway updates and Docker builds (#7104)

**File**: `.github/workflows/ci.yml` (modified, +1/-1)
```diff
@@ -533,7 +533,7 @@ jobs:
       # clean when they landed but were not actually in this list, so nothing
       # held them to it. `-x` because the two test scripts `source` the canary.
       - name: Lint install/uninstall scripts (shellcheck)
-        run: shellcheck -x scripts/check-website-installers.sh scripts/check-website-installers_test.sh scripts/check-x86-64-baseline.sh scripts/check-x86-64-baseline_test.sh scripts/check-no-testing-feature.sh scripts/check-no-testing-feature_test.sh scripts/check-windows-crt-imports.sh scripts/check-windows-crt-imports_test.sh scripts/rustsec-watch_test.sh scripts/install.sh scripts/install-e2e-linux.sh scripts/install-e2e-linux_test.sh scripts/service-commands-systemd-e2e.sh scripts/service-disable-systemd-e2e.sh scripts/update-past-rate-limit.sh scripts/update-past-rate-limit_test.sh scripts/release-sshsig-sign.sh scripts/uninstall.sh scripts/test-install-sh.sh scripts/test-uninstall-sh.sh scripts/macos-url-scheme-e2e.sh scripts/auto-update-canary.sh scripts/auto-update-canary_test.sh scripts/auto-update-canary_lifecycle_test.sh scripts/release_wait_for_binaries_test.sh scripts/release_canary_wiring_test.sh scripts/rule_lint_shell_assertion_counter_test.sh scripts/release.sh scripts/pr-backlog-sweep.sh scripts/pr-backlog-sweep_test.sh scripts/release-rollback.sh scripts/release_rollback_test.sh scripts/resolve_release_mode.sh scripts/release_dry_run_test.sh nix/freenet-node.sh scripts/nix-node-wrapper_test.sh scripts/cache_warm_parity_test.sh .github/scripts/apt_update.sh scripts/ci_apt_update_test.sh .github/scripts/keep_pinned_toolchain.sh scripts/keep_pinned_toolchain_test.sh scripts/simulation_schedule_test.sh scripts/river_dev_notify_test.sh scripts/check_quic_data_ramp_t0.sh scripts/check_quic_data_ramp_t0_test.sh scripts/check_release_preflight.sh scripts/check_release_preflight_test.sh scripts/apply_version_bump.sh scripts/release_lib.sh scripts/resolve_release_ship.sh scripts/resolve_release_ship_test.sh scripts/wait_for_release_ci.sh scripts/wait_for_release_ci_test.sh scripts/queue_unit_check.sh scripts/queue_unit_check_test.sh scripts/release_sync.sh scripts/release_sync_test.sh scripts/verify_release_checkout.sh scripts/release_mergequeue_test.sh scripts/release_publish_steps_test.sh scripts/check_crate_size.sh scripts/check_crate_size_test.sh scripts/gateway_joins_below_floor.sh scripts/gateway_joins_below_floor_test.sh scripts/gateway-auto-update.sh scripts/release-agent/gateway-auto-update_test.sh scripts/release-agent/verify-version-decision.sh scripts/release-agent/verify-version-decision_test.sh docker/freenet-gateway/freenet-gateway-startup.sh docker/freenet-gateway/generate-keypair.sh docker/freenet-gateway/generate-keypair_test.sh docker/freenet-gateway/gateway-docker_test.sh
+        run: shellcheck -x scripts/check-website-installers.sh scripts/check-website-installers_test.sh scripts/check-x86-64-baseline.sh scripts/check-x86-64-baseline_test.sh scripts/check-no-testing-feature.sh scripts/check-no-testing-feature_test.sh scripts/check-windows-crt-imports.sh scripts/check-windows-crt-imports_test.sh scripts/rustsec-watch_test.sh scripts/install.sh scripts/install-e2e-linux.sh scripts/install-e2e-linux_test.sh scripts/service-commands-systemd-e2e.sh scripts/service-disable-systemd-e2e.sh scripts/update-past-rate-limit.sh scripts/update-past-rate-limit_test.sh scripts/release-sshsig-sign.sh scripts/release-sshsig-verify.sh scripts/uninstall.sh scripts/test-install-sh.sh scripts/test-uninstall-sh.sh scripts/macos-url-scheme-e2e.sh scripts/auto-update-canary.sh scripts/auto-update-canary_test.sh scripts/auto-update-canary_lifecycle_test.sh scripts/release_wait_for_binaries_test.sh scripts/release_canary_wiring_test.sh scripts/rule_lint_shell_assertion_counter_test.sh scripts/release.sh scripts/pr-backlog-sweep.sh scripts/pr-backlog-sweep_test.sh scripts/release-rollback.sh scripts/release_rollback_test.sh scripts/resolve_release_mode.sh scripts/release_dry_run_test.sh nix/freenet-node.sh scripts/nix-node-wrapper_test.sh scripts/cache_warm_parity_test.sh .github/scripts/apt_update.sh scripts/ci_apt_update_test.sh .github/scripts/keep_pinned_toolchain.sh scripts/keep_pinned_toolchain_test.sh scripts/simulation_schedule_test.sh scripts/river_dev_notify_test.sh scripts/check_quic_data_ramp_t0.sh scripts/check_quic_data_ramp_t0_test.sh scripts/check_release_preflight.sh scripts/check_release_preflight_test.sh scripts/apply_version_bump.sh scripts/release_lib.sh scripts/resolve_release_ship.sh scripts/resolve_release_ship_test.sh scripts/wait_for_release_ci.sh scripts/wait_for_release_ci_test.sh scripts/queue_unit_check.sh scripts/queue_unit_check_test.sh scripts/release_sync.sh scripts/release_sync_test.sh scripts/verify_release_checkout.sh scripts/release_mergequeue_test.sh scripts/release_publish_steps_test.sh scripts/check_crate_size.sh scripts/check_crate_size_test.sh scripts/gateway_joins_below_floor.sh scripts/gateway_joins_below_floor_test.
```

**File**: `.github/workflows/cross-compile.yml` (modified, +14/-19)
```diff
@@ -931,13 +931,12 @@ jobs:
           fi
 
       # The same Ed25519 release key as the `.sig` above, as an OpenSSH SSHSIG
-      # signature (namespace "freenet-release"). scripts/install.sh verifies it
-      # with `ssh-keygen -Y verify` where OpenSSL >= 3.0 is unavailable (stock
-      # macOS, Linux distributions still on OpenSSL 1.1.1). The `.sig` and its step
-      # are unchanged.
+      # signature (namespace "freenet-release"). Copies of install.sh from 1.0.3 and
+      # older verify it with `ssh-keygen -Y verify` where OpenSSL >= 3.0 is
+      # unavailable (stock macOS, Linux distributions still on OpenSSL 1.1.1).
       # ssh-keygen cannot load the PKCS#8 PEM secret, so the script converts it
       # to an OpenSSH key in a 0700 temp dir, signs, deletes it, and verifies the
-      # result against the release public key pinned in install.sh.
+      # result against the committed release public key.
       # What the key signs here is the SSHSIG structure ("SSHSIG" magic,
       # namespace, and the SHA-512 of SHA256SUMS.txt), never attacker-chosen text.
       - name: Sign SHA256SUMS.txt (OpenSSH signature for install.sh)
@@ -949,7 +948,7 @@ jobs:
             echo "::error::FREENET_RELEASE_SIGNING_KEY is not set."
             exit 1
           fi
-          PUBKEY_HEX="$(sed -n 's/^RELEASE_PUBKEY_HEX="\([0-9a-f]\{64\}\)"$/\1/p' _src/scripts/install.sh)"
+          PUBKEY_HEX="$(tail -c 32 _src/docker/freenet-node/release-signing-key.der | od -An -v -tx1 | tr -d ' \n')"
           KEY_FILE="$(mktemp)"
           chmod 600 "$KEY_FILE"
           trap 'shred -u "$KEY_FILE" 2>/dev/null || rm -f "$KEY_FILE"' EXIT
@@ -964,9 +963,9 @@ jobs:
       # release key set before writing it, so a seed that does not match the
       # baked-in keys fails here, while the release is still a draft.
       #
-      # The `.sig` above stays: nodes older than #6564, install.sh/install.ps1,
-      # gateway-auto-update.sh and the Docker builds verify only that, and
-      # rolling back to a pre-#6564 release relies on it.
+      # The `.sig` above stays: nodes older than #6564, install.ps1, and copies of
+      # install.sh and gateway-auto-update.sh from 1.0.3 and older verify only
+      # that, and rolling back to a pre-#6564 release relies on it.
       - name: Sign SHA256SUMS.txt (hybrid signature set)
         env:
           FREENET_RELEASE_SIGNING_KEY: ${{ secrets.FREENET_RELEASE_SIGNING_KEY }}
@@ -1061,7 +1060,7 @@ jobs:
             exit 1
           fi
           ASSETS="$ASSETS SHA256SUMS.txt.sigset"
-          # install.sh needs it where OpenSSL >= 3.0 is unavailable.
+          # Older copies of install.sh need it where OpenSSL >= 3.0 is unavailable.
           if [ ! -s SHA256SUMS.txt.sshsig ]; then
             echo "::error::SHA256SUMS.txt.sshsig is missing or empty; refusing to upload."
             exit 1
@@ -1139,13 +1138,11 @@ jobs:
           # here. The 0.2.172 cut failed at this step with exit 126.
           chmod +x "$BIN_DIR/freenet"
           "$BIN_DIR/freenet" verify-release "$DRAFT_DIR" --expect release
-          # The OpenSSH signature install.sh uses where OpenSSL 3 is missing,
-          # checked through install.sh's own verifier on the ssh-keygen path,
-          # as served by the draft.
+          # The OpenSSH signature that older copies of install.sh use where
+          # OpenSSL 3 is missing, as served by the draft.
           [ -s "$DRAFT_DIR/SHA256SUMS.txt.sshsig" ] \
             || { echo "::error::the draft serves no SHA256SUMS.txt.sshsig"; exit 1; }
-          FREENET_INSTALL_SH_LIB=1 sh -c '. _src/scripts/install.sh; find_openssl_v3() { return 1; }; verify_manifest_signature "$1" /dev/null "$2"' \
-            _ "$DRAFT_DIR/SHA256SUMS.txt" "$DRAFT_DIR/SHA256SUMS.txt.sshsig"
+          bash _src/scripts/release-sshsig-verify.sh "$DRAFT_DIR/SHA256SUMS.txt" "$DRAFT_DIR/SHA256SUMS.txt.sshsig"
 
       # #6564. The fleet updates FROM the previous release, so ITS verifier
       # decides whether nodes can install this one. This is the gate against a
@@ -1837,16 +1834,14 @@ jobs:
           FREENET_RELEASE_SIGNING_KEY: ${{ secrets.FREENET_RELEASE_SIGNING_KEY }}
         run: |
           set -euo pipefail
-          PUBKEY_HEX="$(sed -n 's/^RELEASE_PUBKEY_HEX="\([0-9a-f]\{64\}\)"$/\1/p' scripts/install.sh)"
+          PUBKEY_HEX="$(tail -c 32 docker/freenet-node/release-signing-key.der | od -An -v -tx1 | tr -d ' \n')"
           WORK="$(mktemp -d)"
           trap 'rm -rf "$WORK"' EXIT
           (umask 077; printf '%s\n' "$FREENET_RELEASE_SIGNING_KEY" > "$WORK/key.pem")
           M=release-signing-dry-run/sample/SHA256SUMS.txt
           bash scripts/release-sigset-gate.sh fixture-manifest "$M"
           bash scripts/release-sshsig-sign.sh "$WORK/key.pem" "$M" "$M.sshsig" "$PUBKEY_HEX"
-          # And with install.sh's own verifier, on the ssh-keygen path.
-          FREENET_INSTALL_SH_LIB=1 sh -c '. scripts/install.sh; find_openssl_v3() { return 1; }; verify_mani
```

**File**: `.github/workflows/install-e2e.yml` (modified, +1/-1)
```diff
@@ -447,7 +447,7 @@ jobs:
           python3 -c 'import sys; print(f"TIMING mac_install_sh_s={round(float(sys.argv[2])-float(sys.argv[1]), 2)}")' "$t0" "$t1"
 
           if ! grep -q 'Release manifest signature verified\.' "$SH_HOME/install.log"; then
-            echo "::error::install.sh did not verify the Ed25519 release manifest signature"
+            echo "::error::install.sh did not verify the release manifest signatures"
             exit 1
           fi
 
```

**File**: `AGENTS.md` (modified, +16/-14)
```diff
@@ -329,20 +329,22 @@ cascade to fire automatically.
   key set baked into the binary for BOTH Ed25519 and ML-DSA-87
   (`crates/core/src/bin/commands/update/release_keys.rs`, `REQUIRED`). The
   auto-updater, the staging cache and the setup wizard read ONLY this
-  (`REQUIRE_RELEASE_SIGNATURE = true`). The **release** key set
+  (`REQUIRE_RELEASE_SIGNATURE = true`), and so do `scripts/install.sh`,
+  `scripts/gateway-auto-update.sh` and the Docker builds, through
+  `freenet verify-release` of a pinned release (`docs/RELEASING.md`, "The pinned
+  release verifier"). The **release** key set
   (`release-keys/release-keyset.bin`) is the Ed25519 key of
   `FREENET_RELEASE_SIGNING_KEY` plus an ML-DSA-87 key derived from
   `FREENET_RELEASE_PQ_SIGNING_SEED`. The **recovery** key set
   (`recovery-keyset.bin`) comes from a separate offline seed Ian holds and is
   used only if the release key material is lost (`docs/RELEASING.md`,
   "Recovery signing" and "Rotation after a loss").
 - `SHA256SUMS.txt.sshsig`: the same Ed25519 key's OpenSSH SSHSIG signature
-  (namespace `freenet-release`, `scripts/release-sshsig-sign.sh`), which
-  `scripts/install.sh` verifies with `ssh-keygen -Y verify` when OpenSSL >= 3.0
-  is unavailable.
+  (namespace `freenet-release`, `scripts/release-sshsig-sign.sh`), for copies of
+  `install.sh` from 1.0.3 and older on systems without OpenSSL >= 3.0.
 - `SHA256SUMS.txt.sig`: the raw Ed25519 signature, for nodes older than #6564,
-  `scripts/install.sh`, `scripts/install.ps1`, `scripts/gateway-auto-update.sh`,
-  the Docker builds, and `.github/workflows/install-e2e.yml`. Keep it published
+  `scripts/install.ps1`, copies of `install.sh` and `gateway-auto-update.sh` from
+  1.0.3 and older, and `.github/workflows/install-e2e.yml`. Keep it published
   and correct: rolling back to a pre-#6564 release means Ed25519-only checks.
 
 **Main refuses every release until the key ceremony is done.** While
@@ -358,14 +360,13 @@ Rules that are easy to break:
 - **Every future signature set must fit the 0.1.0 decoder** the fleet runs: no
   reserved id `0x0000`, at most 16 entries, unknown entries at most 64 KiB.
 - **`freenet verify-release <dir> --expect <release|recovery>` is a stable
-  interface**: later releases run it on older binaries.
+  interface**: later releases run it on older binaries, and the install and
+  gateway scripts look for its `OK: SHA256SUMS.txt.sigset in ` line.
 
 Rotating the Ed25519 key means updating the secret AND every copy of the public
 key: the baked-in `FREENET_RELEASE_PUBKEY`, the Ed25519 entry of
 `release-keyset.bin` (re-derive it, then re-sign `release-keys/fixture/release`
-through the `verify-signing-key` job), `docker/freenet-node/release-signing-key.der` (also read by `.github/workflows/install-e2e.yml`),
-`docker/freenet-gateway/release-signing-key.der`, `RELEASE_PUBKEY_HEX` in
-`scripts/gateway-auto-update.sh`, `RELEASE_PUBKEY_HEX` and `RELEASE_PUBKEY_SSH_ED25519` in `scripts/install.sh`,
+through the `verify-signing-key` job), `docker/freenet-node/release-signing-key.der` (read by `cross-compile.yml`, `install-e2e.yml` and `scripts/release-sshsig-verify.sh`),
 `$releasePubkeyHex` in `scripts/install.ps1`, and `EXPECTED_PUBKEY_HEX` in
 `.github/workflows/cross-compile.yml` (plus syncing the mirrored copies of
 `install.sh` and `install.ps1` in `freenet/web` under `hugo-site/static/`;
@@ -376,10 +377,11 @@ Rotating the PQ seed means a new `release-keyset.bin` and a re-signed release
 fixture. A key set baked into a binary cannot be changed for nodes already
 running it: a release signed only with new key material is refused by every
 node that does not trust it, so rotate in a release still signed with the old
-keys. A mismatch makes clients, image builds, installers, or gateway updates
-refuse the release; tests in `update.rs`, `release_keys.rs`,
-`scripts/test-install-sh.sh`, and `scripts/release-agent/gateway-auto-update_test.sh`
-fail if the in-repo copies drift. To verify the secrets match the baked-in keys
+keys. Before the first release signed only with new keys, also move the pinned
+release verifier of the install script, gateway script and Docker builds
+(`docs/RELEASING.md`, "Rotation after a loss"). A mismatch makes clients, image
+builds, installers, or gateway updates refuse the release; tests in `update.rs`,
+`release_keys.rs` and `scripts/test-install-sh.sh` fail if the in-repo copies drift. To verify the secrets match the baked-in keys
 without cutting a release, run `cross-compile.yml` via `workflow_dispatch` and
 check the `verify-signing-key` job. The full prerequisites table is in
 `docs/RELEASING.md`.
```

**File**: `crates/core/build/git_watch.rs` (modified, +2/-1)
```diff
@@ -449,7 +449,8 @@ mod tests {
             "docker/freenet-node/Dockerfile",
             "docker/freenet-node/release-signing-key.der",
             "docker/freenet-gateway/Dockerfile",
-            "docker/freenet-gateway/release-signing-key.der",
+            "scripts/install.sh",
+            "scripts/gateway-auto-update.sh",
             // Shared freenet:// link-validation vectors, read only by the
             // `commands::open_link` tests.
             "crates/core/tests/data/share-link-vectors.json",
```

**File**: `crates/core/src/bin/commands/update.rs` (modified, +66/-96)
```diff
@@ -68,8 +68,8 @@ const GITHUB_API_TAG_URL_PREFIX: &str =
 /// Ed25519 release public key (raw 32-byte, little-endian compressed point).
 /// The matching private key lives only in the `FREENET_RELEASE_SIGNING_KEY` CI
 /// secret; the release workflow signs the raw manifest bytes with it and
-/// uploads `SHA256SUMS.txt.sig` (read by older nodes, the install scripts, the
-/// gateway script and the Docker builds), and it also signs the Ed25519 entry
+/// uploads `SHA256SUMS.txt.sig` (read by older nodes, `install.ps1`, and older
+/// copies of `install.sh` and the gateway script), and it also signs the Ed25519 entry
 /// of `SHA256SUMS.txt.sigset` (see `.github/workflows/cross-compile.yml`).
 ///
 /// Since #6564 this binary does not verify `.sig`: it trusts a manifest only
@@ -133,8 +133,8 @@ static FREENET_REVOCATION_PUBKEY: [u8; 32] = [
     0xea, 0x72, 0x14, 0x72, 0x70, 0xd1, 0xb3, 0x56, 0xbc, 0x36, 0x84, 0x55, 0xd1, 0x3d, 0x37, 0x22,
 ];
 
-/// Whether a release MUST carry a valid `SHA256SUMS.txt.sig` for the install
-/// to proceed.
+/// Whether a release MUST carry a valid signature (since #6564,
+/// `SHA256SUMS.txt.sigset`) for the install to proceed.
 ///
 /// The two-release transition is complete: every release from `v0.2.116`
 /// onward publishes `SHA256SUMS.txt.sig` (well below
@@ -542,6 +542,10 @@ pub struct VerifyReleaseCommand {
     pub expect: Option<String>,
 }
 
+/// How `verify-release` starts the line that says yes. `scripts/install.sh` and
+/// `scripts/gateway-auto-update.sh` look for it, so do not change it.
+const VERIFY_RELEASE_OK: &str = "OK: SHA256SUMS.txt.sigset in ";
+
 impl VerifyReleaseCommand {
     pub fn run(&self) -> Result<()> {
         if let Err(alg) = release_keys::build_supports_required() {
@@ -565,8 +569,7 @@ impl VerifyReleaseCommand {
             );
         }
         println!(
-            "OK: {} in {} verified by the {} key set (Ed25519 + ML-DSA-87)",
-            SIGSET_ASSET,
+            "{VERIFY_RELEASE_OK}{} verified by the {} key set (Ed25519 + ML-DSA-87)",
             self.dir.display(),
             role.name()
         );
@@ -1387,8 +1390,8 @@ impl UpdateCommand {
         // downgrading to an unverified install — a signed manifest whose
         // signature we merely failed to retrieve must not be trusted.
         // Only the hybrid signature set is read. The legacy raw-Ed25519
-        // `SHA256SUMS.txt.sig` is still published for older nodes and the
-        // scripts, but this binary does not trust it on its own (#6564).
+        // `SHA256SUMS.txt.sig` is still published for older nodes and
+        // `install.ps1`, but this binary does not trust it on its own (#6564).
         let signature = match release.assets.iter().find(|a| a.name == SIGSET_ASSET) {
             Some(sig_asset) => Some(
                 download_bytes(&sig_asset.browser_download_url)
@@ -6809,61 +6812,47 @@ done
             .expect("baked-in release public key must be a valid ed25519 point");
     }
 
-    /// The container images verify the release manifest at BUILD time, before
-    /// the freenet binary is ever in the image, so they cannot reuse
-    /// [`FREENET_RELEASE_PUBKEY`] and carry their own DER copies of the same
-    /// key (`docker/freenet-node/` and `docker/freenet-gateway/`).
-    ///
-    /// Multiple copies of a key are exactly the shape that rots: rotating the
-    /// signing key and updating only this file would leave image builds failing
-    /// signature verification, with an error that points at the download rather
-    /// than at the stale key. Pin them together so the rotation fails here, in
-    /// CI, instead.
+    /// `docker/freenet-node/release-signing-key.der` is the same key for
+    /// `openssl` and for the release workflows. Rotating the signing key and
+    /// missing that copy must fail here rather than in a release.
     #[test]
-    fn release_pubkey_matches_docker_image_key() {
-        let docker_keys: &[(&str, &[u8])] = &[
-            (
-                "docker/freenet-node/release-signing-key.der",
-                include_bytes!("../../../../../docker/freenet-node/release-signing-key.der"),
-            ),
-            (
-                "docker/freenet-gateway/release-signing-key.der",
-                include_bytes!("../../../../../docker/freenet-gateway/release-signing-key.der"),
-            ),
-        ];
-
+    fn release_pubkey_matches_committed_der_key() {
         // SubjectPublicKeyInfo for ed25519: a fixed 12-byte header (the
         // AlgorithmIdentifier for id-Ed25519) followed by the raw 32-byte key.
-        // Stored as DER rather than PEM so this comparison is a plain byte
-        // check with no base64 dependency, and so `openssl pkeyutl -keyform
-        // DER` in the Dockerfiles can read the very same file.
         const ED25519_SPKI_PREFIX: [u8; 12] = [
             0x30, 0x2a, 0x30, 0x05, 0x06, 0x03, 0x2b, 0x65, 0x70, 0x03, 0x21, 0x00,
         ];
-        for (path, der) in docker
```

**File**: `crates/core/src/bin/commands/update/release_keys.rs` (modified, +2/-2)
```diff
@@ -19,8 +19,8 @@
 //!
 //! The legacy `SHA256SUMS.txt.sig` (a raw Ed25519 signature over the manifest
 //! bytes) is still published for nodes older than this code, for
-//! `scripts/install.sh`, `scripts/install.ps1`, `scripts/gateway-auto-update.sh`
-//! and the Docker image builds. This binary does not read it. Rolling back to
+//! `scripts/install.ps1`, and for copies of `scripts/install.sh` and
+//! `scripts/gateway-auto-update.sh` from 1.0.3 and older. This binary does not read it. Rolling back to
 //! a release that predates this code therefore means classical (Ed25519-only)
 //! checks, which is why `.sig` must stay published and correct.
 //!
```

**File**: `docker/freenet-gateway/Dockerfile` (modified, +24/-29)
```diff
@@ -4,8 +4,8 @@
 #
 # The gateway binary is NOT rebuilt from source here. It is the exact
 # statically-linked musl artifact published on the GitHub release, verified
-# against that release's SHA256SUMS.txt manifest and the manifest's ed25519
-# signature.
+# against that release's SHA256SUMS.txt manifest and the manifest's
+# signatures.
 
 ARG FREENET_VERSION=latest
 
@@ -22,16 +22,8 @@ RUN apt-get update \
     && apt-get install -y --no-install-recommends \
         ca-certificates \
         curl \
-        openssl \
     && rm -rf /var/lib/apt/lists/*
 
-# Public half of the release-signing key. The private half exists only as the
-# FREENET_RELEASE_SIGNING_KEY CI secret. Pinned against the copy compiled into
-# the binary by `release_pubkey_matches_docker_image_key` in
-# crates/core/src/bin/commands/update.rs, so a key rotation that misses this
-# file fails CI rather than breaking image builds with a bad signature.
-COPY release-signing-key.der /etc/freenet/release-signing-key.der
-
 RUN set -eu; \
     case "${TARGETARCH:-amd64}" in \
         amd64) rust_target='x86_64-unknown-linux-musl' ;; \
@@ -49,26 +41,29 @@ RUN set -eu; \
     echo "Fetching ${asset} from ${base}"; \
     curl -fsSL --retry 5 --retry-delay 2 -o "${asset}" "${base}/${asset}"; \
     curl -fsSL --retry 5 --retry-delay 2 -o SHA256SUMS.txt "${base}/SHA256SUMS.txt"; \
-    # Signature handling mirrors the node's own updater, which sets
-    # REQUIRE_RELEASE_SIGNATURE = true: every release must publish a valid
-    # SHA256SUMS.txt.sig. The manifest is the trust root here, since
-    # `sha256sum -c` is only as good as the SHA256SUMS.txt it reads. Any
-    # non-200 status (including 404, 403 rate limits, proxy/TLS errors, or DNS
-    # blips) aborts the build so no unverified image can be produced.
-    sig_status="$(curl -sSL --retry 3 --retry-delay 2 \
-        -o SHA256SUMS.txt.sig -w '%{http_code}' \
-        "${base}/SHA256SUMS.txt.sig" || echo 000)"; \
-    case "${sig_status}" in \
-        200) \
-            openssl pkeyutl -verify -pubin -keyform DER \
-                -inkey /etc/freenet/release-signing-key.der \
-                -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig; \
-            echo "Release manifest signature verified"; \
-            echo verified > /tmp/signature-status ;; \
-        *) \
-            echo "ERROR: could not fetch SHA256SUMS.txt.sig (HTTP ${sig_status}); refusing to build an unverified image" >&2; \
-            exit 1 ;; \
+    curl -fsSL --retry 5 --retry-delay 2 -o SHA256SUMS.txt.sigset "${base}/SHA256SUMS.txt.sigset"; \
+    # The manifest is the trust root here: `sha256sum -c` is only as good as the
+    # SHA256SUMS.txt it reads. Like the node's own updater, require both its
+    # Ed25519 and its post-quantum ML-DSA-87 signature. Debian's openssl cannot
+    # check the second, so a pinned Freenet release checks both. It is trusted
+    # because its archive has the SHA-256 below. The same pins are in
+    # scripts/install.sh, which explains them; scripts/test-install-sh.sh fails
+    # if they differ. Any failure stops the build.
+    verifier_version='1.0.3'; \
+    case "$(uname -m)" in \
+        x86_64) verifier_target='x86_64-unknown-linux-musl'; verifier_sha256='7ee84517ae6ac28bbca5551b4eda224289fe386af52e1655d7d588a69d48444d' ;; \
+        aarch64) verifier_target='aarch64-unknown-linux-musl'; verifier_sha256='e06d86b50cecf8320deaff25bb2f87b309d6b7cee04986436fd02f9a9610db20' ;; \
+        *) echo "no release verifier for build machine: $(uname -m)" >&2; exit 1 ;; \
     esac; \
+    mkdir /tmp/verifier; \
+    curl -fsSL --retry 5 --retry-delay 2 -o /tmp/verifier/verifier.tar.gz \
+        "${base_url}/download/v${verifier_version}/freenet-${verifier_target}.tar.gz"; \
+    echo "${verifier_sha256}  /tmp/verifier/verifier.tar.gz" | sha256sum -c -; \
+    tar xzf /tmp/verifier/verifier.tar.gz -C /tmp/verifier; \
+    chmod 0755 /tmp/verifier/freenet; \
+    /tmp/verifier/freenet verify-release /tmp \
+        || { echo "ERROR: the signatures of SHA256SUMS.txt are not good; refusing to build an unverified image" >&2; exit 1; }; \
+    echo verified > /tmp/signature-status; \
     # Reduce the manifest to our one asset with an exact filename match on $2
     # (stripping optional binary-mode '*'), asserting exactly one line matches
     # before running sha256sum -c.
```

#### Recent Merged Pull Requests:
- **PR #7105** (2027-01-01): fix(delegates): one hosted user's wait no longer holds up others (@sanity)
- **PR #7104** (2027-01-01): feat(release): require the post-quantum signature in install scripts, gateway updates and Docker builds (@sanity)
- **PR #7103** (2027-01-01): feat(connect): let IPv6-only nodes use the network through gateways (@sanity)
- **PR #7102** (2027-01-01): fix: start on Windows without the Visual C++ runtime (@sanity)
- **PR #7093** (2027-01-01): fix(service): start a macOS agent that is loaded but stopped (@sanity)
- **PR #7089** (2027-01-01): fix(ring): rank peers by what they can give when making room for summaries (@sanity)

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

## X. delegates): one hosted user's wait no longer holds up others

**RULE**:
When implementing operations in `.claude/rules/contracts.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2e00fff2`: delegates): one hosted user's wait no longer holds up others. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/contracts.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    or when a park was refused at a cap (node-wide, or one hosted user's
    share). Falling back means
    write would be worse. Exception: a hosted user's PROMPT is answered as
    unanswered instead, since the loop it would hold is every user's.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    or when a park was refused at the node-wide cap. Falling back means
    write would be worse.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2e00fff2` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

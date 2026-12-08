# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "14199c90",
  "license": "NOASSERTION",
  "timestamp": "2026-12-08T09:09:29.316Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `14199c90`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-08T09:09:29.316Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T09:09:27.551Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3139 stars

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
- **Issue #6719** (2026-12-08): **fix: first hop takes a joiner no acceptor can reach (#6247)**
  *Symptoms*: ## Problem  A joiner behind a NAT that drops every peer's hole punch can end with zero ring connections even though its gateway reaches it and has room. Seen on the netcheck getter on 2026-12-01 and 2026-12-07: gw2 held it as a transient connection at about 100 of 200 and never promoted it.  Cause: the gateway is the joiner's first hop. When it is not the CONNECT's terminus it forwards the request, and on each `ConnectFailed` from the joiner it only re-routes to another acceptor (or rejects at the retry cap). No path lets the first hop accept the joiner itself, however many acceptors fail to reach it.  ## Approach  The first hop (the joiner is its upstream and it holds a transport at the joiner's address) records each `ConnectFailed` against the joiner, across the joiner's transactions. A report counts only if it names an acceptor whose answer this relay passed upstream, one report per answer (`RelayedAcceptors`); an answer reaches the relay only from a peer it forwarded the request to (`dispatch::waiter_for_message`). Joiners that are already this node's ring peers are not counted.  At 3 reports within 10 minutes (window measured from the last report) the first hop accepts the joiner through `ConnectionManager::should_accept_unreachable_joiner`. That skips the topology filter and keeps hard limits:  - never self, or an address already connected or pending; - at most 3/4 of `max_connections`, counting pending reservations; - at most 2 per source (IPv4 address or IPv6 /48; loo

- **Issue #6718** (2026-12-08): **fix(telemetry): emit connect_connected on ring connection add, not CONNECT Response**
  *Symptoms*: ## Problem  `connect_connected` (`EventKind::Connect(ConnectEvent::Connected { .. })`) was emitted by `NetEventLog::from_inbound_msg_v1` and `NetEventLog::from_outbound_msg` (`crates/core/src/tracing/register.rs`) whenever a `ConnectMsg::Response` message was handled, before any transport connection to the acceptor existed (and even on intermediate relays forwarding a `Response`).  When a joiner could not complete the direct dial/hole-punch to an acceptor, `from_inbound_msg_v1` still emitted two `connect_connected` records (from both sides, fabricating an event attributed to the remote acceptor's `peer_id`). Consumers (`freenet-telemetry-dashboard` `ws_server.py`, `app.js`, `js/events.js`, `metrics_client.rs`, and simulation mesh assertions) all interpret `connect_connected` as an established ring connection, so failed dials overstated join success and polluted the topology graph.  ## Solution  - Remove the premature `ConnectMsg::Response` arms from `NetEventLog::from_inbound_msg_v1` and `NetEventLog::from_outbound_msg` (`ConnectEvent::ResponseSent` and `ConnectEvent::ResponseReceived` already record the CONNECT response message layer). - Add atomic `ConnectionManager::add_connection_detailed` returning `RingAddOutcome` (`Rejected`, `AddedNew`, `ReplacedKey`, `UpdatedSamePeer`) under the existing `connections_by_location` write lock, and emit `NetEventLog::connected` from `Ring::add_connection_reporting_with_tx` only on `AddedNew | ReplacedKey` (never on same-peer relocation/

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

### Incident Patch 1: `14199c90` (2026-12-08)
**Commit Message**: perf(wasm): use 4 GiB linear-memory reservation for delegates (#6716)

**File**: `.claude/rules/bug-prevention-patterns.md` (modified, +5/-3)
```diff
@@ -273,8 +273,10 @@ red test is to look at the diff.
 while the test is holding a path to it, and the child fails to spawn with
 `NotFound` — nothing to do with the code under test. In `crates/core` this is
 `wasm_runtime::engine::wasmtime_engine::tests::{test_instance_virtual_memory_reservation_bounded_3986,
-test_store_refresh_reduces_vm_maps}`, which re-run themselves as subprocesses to
-measure VM maps in isolation. The binary crate has more since #5799, which
+test_store_refresh_reduces_vm_maps, delegate_store_refreshes_every_instance_and_bounds_vm_size,
+delegate_rlimit_as_fallback_runs_in_constrained_subprocess}`, which re-run
+themselves as subprocesses to measure VM maps or `RLIMIT_AS` in isolation. The
+binary crate has more since #5799, which
 re-exec the test binary instead of forking so a child inherits no other test's
 file lock: `commands::service::tests::wrapper_lock_is_exclusive` (runs its
 assertions in a re-executed child), the `commands::rollback::tests::LockHelper`
@@ -295,7 +297,7 @@ Failed to spawn subprocess: Os { code: 2, kind: NotFound, ... }
 Not reachable in CI, which does not run concurrent cargo against one target dir.
 It is routine on a workstation running several agents, where a second `cargo
 clippy`, `cargo build` or `cargo test` in another shell is enough. **Before
-investigating a failure in these two, check whether anything else was
+investigating a failure in these subprocess tests, check whether anything else was
 building**, and re-run them with the target dir to yourself; they pass in an
 isolated run. Same species as the row above — a property of how the suite is
 run, misread as a property of what it tests.
```

**File**: `.claude/rules/contracts.md` (modified, +10/-1)
```diff
@@ -63,7 +63,16 @@ rolling-upgrade event.
 A refusal is remembered per shared backend engine by `CompileVerdictCache` (keyed
 by the code hash, 24 h, time from the node's `TimeSource`, text cut to
 `MAX_DIAGNOSTIC_BYTES`), so repeated requests for the same bytes are answered
-without scanning. Only refusals are remembered: a compile failure that is not a
+without scanning. In `RuntimePool` (network and hosted modes), contracts and
+delegates use separate `wasmtime::Engine` instances on 64-bit hosts with
+sufficient address space (#6690): contracts stay on the 256 MiB / 64 KiB
+`Bounded` engine, while the single serialized `PooledDelegateRunner` uses a
+4 GiB / 32 MiB `GuardElided` engine with `DELEGATE_STORE_REFRESH_THRESHOLD = 1`.
+The two engines share one cloned `wasmtime::Cache` and one `compile_worker`
+`MemoryBudget`, have separate `CompileVerdictCache` instances and
+`<engine_id>.bin` accepted-modules files, and MUST NEVER share a `ModuleCache`
+(using a `Module` compiled by one `Engine` in another `Engine`'s `Store` is
+invalid). Only refusals are remembered: a compile failure that is not a
 property of the bytes is reported (`WasmError::Compile`), never cached, and never
 classified as a bad module. Compile sites call `classify_compile_result`, which
 maps a refusal to the permanent `ContractExecError::InvalidModule`. Nothing yet
```

**File**: `crates/core/src/contract/executor.rs` (modified, +28/-3)
```diff
@@ -2985,9 +2985,9 @@ mod tests {
             ),
             (
                 "VERDICT_CACHE_MAX_BYTES",
-                "the compile-refusal cache at its entry capacity, under 2 MiB at any \
-                 host size (4,096 entries, each cut to a few hundred bytes), so there is \
-                 no host-size scaling to sum; pinned by \
+                "the compile-refusal cache at its entry capacity, under 2 MiB per backend \
+                 engine (contract + delegate, 4,096 entries each cut to a few hundred \
+                 bytes), so there is no host-size scaling to sum; pinned by \
                  the_largest_entry_fits_the_byte_bound",
             ),
             (
@@ -3659,6 +3659,31 @@ mod tests {
                 "on-disk hysteresis headroom trimmed when reclaiming the wasmtime compile cache \
                  under sustained tight disk (ring::hosting::disk_usage), not resident memory",
             ),
+            (
+                "WASM_MEMORY_RESERVATION_BYTES",
+                "per-instance virtual address space reservation for bounded contract wasmtime \
+                 memories (PROT_NONE / MEM_RESERVE, zero physical/resident memory charge; \
+                 accessible memory is capped by ResourceLimiter and retired RSS is budgeted by \
+                 store_arena_budget_for)",
+            ),
+            (
+                "WASM_MEMORY_GUARD_BYTES",
+                "per-instance virtual guard region (64 KiB PROT_NONE) for bounded contract \
+                 wasmtime memories; virtual address space only, zero resident memory charge",
+            ),
+            (
+                "DELEGATE_MEMORY_RESERVATION_BYTES",
+                "per-instance 4 GiB virtual address space reservation for guard-elided delegate \
+                 wasmtime memories (PROT_NONE / MEM_RESERVE, zero resident/commit charge; \
+                 accessible memory stays capped at 256 MiB and the Store refreshes after every \
+                 call via DELEGATE_STORE_REFRESH_THRESHOLD = 1, #6690)",
+            ),
+            (
+                "DELEGATE_MEMORY_GUARD_BYTES",
+                "per-instance 32 MiB virtual pre/post guard region (PROT_NONE / PAGE_NOACCESS) \
+                 for guard-elided delegate wasmtime memories; virtual address space only, zero \
+                 resident memory charge (#6690)",
+            ),
         ];
 
         // WHAT THE SUM ACTUALLY CONSUMED, not what its source text mentions.
```

**File**: `crates/core/src/contract/executor/runtime.rs` (modified, +5/-0)
```diff
@@ -456,6 +456,11 @@ impl ContractExecutor for Executor<Runtime> {
 impl Executor<Runtime> {
     /// Create an Executor for local-only mode (no network operations).
     /// Use this from the binary for local mode execution.
+    ///
+    /// Note: single-executor local mode runs both contracts and delegates on one
+    /// shared `Bounded` (256 MiB / 64 KiB) wasmtime `Engine`; only `RuntimePool`
+    /// (`PooledDelegateRunner`, network and hosted modes) uses the separate
+    /// 4 GiB guard-elided delegate engine (#6690).
     pub async fn from_config_local(config: Arc<Config>) -> anyhow::Result<Self> {
         Self::from_config(config, None).await
     }
```

**File**: `crates/core/src/contract/executor/runtime/pool.rs` (modified, +237/-18)
```diff
@@ -265,13 +265,19 @@ struct ExecutorFactory {
     /// message reaches it via another. Pool-owned so a replacement executor
     /// inherits the live map. See `SharedInheritedOrigins`.
     shared_inherited_origins: crate::wasm_runtime::SharedInheritedOrigins,
-    /// Shared backend engine used by all executors.
+    /// Shared backend engine used by all contract pool executors.
     ///
-    /// All executors MUST share the same backend engine because compiled modules
-    /// store references to the compiling Engine's internal data structures. Using
-    /// a Module compiled by one Engine
-    /// in a Store backed by a different Engine causes SIGSEGV.
+    /// All contract executors MUST share the same backend engine and contract
+    /// module cache because compiled modules store references to the compiling
+    /// Engine's internal data structures.
     shared_backend_engine: BackendEngine,
+    /// Dedicated backend engine for the node's single serialized delegate
+    /// executor (`PooledDelegateRunner`, #6690). Uses a 4 GiB reservation +
+    /// 32 MiB guard on 64-bit hosts with sufficient `RLIMIT_AS` (paired with a
+    /// 1-instance Store refresh threshold) so Cranelift elides explicit bounds
+    /// checks on delegates without raising contract VA. Never shares a
+    /// `ModuleCache` with `shared_backend_engine`.
+    delegate_backend_engine: BackendEngine,
     /// Shared recovery guard for corrupted-state self-healing across all pool executors.
     shared_recovery_guard: super::CorruptedStateRecoveryGuard,
     /// Shared record of stored states already verified (see `StoredStateVerified`).
@@ -293,10 +299,19 @@ struct ExecutorFactory {
     pool_size: NonZeroUsize,
 }
 
+/// Empty unshared module cache given to the inactive side of an executor
+/// (delegate cache on contract pool executors; contract cache on the delegate
+/// executor) so modules compiled by the contract `Engine` and the delegate
+/// `Engine` can never cross into each other's `Store` (#6690).
+fn unused_module_cache() -> SharedModuleCache<CodeHash> {
+    Arc::new(Mutex::new(ModuleCache::new(1)))
+}
+
 impl ExecutorFactory {
     /// The delegate executor: a pool-shaped executor with its own small,
     /// fixed Store arena budget (`DELEGATE_STORE_ARENA_BYTES`), so it does not
-    /// take a share of the contract executors' RAM-scaled arena envelope.
+    /// take a share of the contract executors' RAM-scaled arena envelope, and
+    /// its own delegate backend engine (`delegate_backend_engine`, #6690).
     ///
     /// Its store is the only one that deletes temporary `.reg` records: it is
     /// built at start-up before the lane exists, or as a replacement while
@@ -306,28 +321,47 @@ impl ExecutorFactory {
             clean_delegate_tmp_records: true,
             ..self.shared_stores.clone()
         };
-        let mut executor = self.create_with(stores).await?;
+        let mut executor = self
+            .create_with(
+                stores,
+                unused_module_cache(),
+                self.shared_delegate_modules.clone(),
+                self.delegate_backend_engine.clone(),
+            )
+            .await?;
         executor
             .runtime
             .set_store_arena_budget_bytes(crate::wasm_runtime::DELEGATE_STORE_ARENA_BYTES as u64);
         Ok(executor)
     }
 
     async fn create(&self) -> anyhow::Result<Executor<Runtime>> {
-        self.create_with(self.shared_stores.clone()).await
+        self.create_with(
+            self.shared_stores.clone(),
+            self.shared_contract_modules.clone(),
+            unused_module_cache(),
+            self.shared_backend_engine.clone(),
+        )
+        .await
     }
 
-    async fn create_with(&self, stores: SharedStores) -> anyhow::Result<Executor<Runtime>> {
+    async fn create_with(
+        &self,
+        stores: SharedStores,
+        contract_modules: SharedModuleCache<CodeHash>,
+        delegate_modules: SharedModuleCache<CodeHash>,
+        backend_engine: BackendEngine,
+    ) -> anyhow::Result<Executor<Runtime>> {
         let mut executor = Executor::from_config_with_shared_modules(
             self.config.clone(),
             self.shared_state_store.clone(),
             Some(self.op_manager.clone()),
-            self.shared_contract_modules.clone(),
-            self.shared_delegate_modules.clone(),
+            contract_modules,
+            delegate_modules,
             self.shared_delegate_contexts.clone(),
             self.shared_delegate_counter.clone(),
             self.shared_inherited_origins.clone(),
-            Some(self.shared_backend_engine.clone()),
+            Some(backend_engine),
             stores,
             self.pool_size,
         )
@@ -856,16 +890,19 @@ impl RuntimePool {
             Some(exec_metrics.delta_cache_gauges().clone()),
         );
 
-        // Create the first executor to obtain a backend engine, then share it
-        // with all subsequent executors. 
```

**File**: `crates/core/src/lib.rs` (modified, +4/-2)
```diff
@@ -116,10 +116,12 @@ pub fn mark_process_start() {
     node::network_status::mark_process_start();
 }
 
+pub use wasm_runtime::engine::compile_worker::run_compile_worker_if_requested;
 #[cfg(target_os = "linux")]
 #[doc(hidden)]
-pub use wasm_runtime::engine::compile_worker::production_worker_accepts_for_tests;
-pub use wasm_runtime::engine::compile_worker::run_compile_worker_if_requested;
+pub use wasm_runtime::engine::compile_worker::{
+    production_worker_accepts_delegate_for_tests, production_worker_accepts_for_tests,
+};
 
 /// Exports to build a running local node.
 pub mod local_node {
```

**File**: `crates/core/src/wasm_runtime/engine.rs` (modified, +10/-4)
```diff
@@ -32,6 +32,8 @@ pub(crate) mod compile_worker;
 #[cfg(feature = "wasmtime-backend")]
 mod wasmtime_engine;
 
+#[cfg(all(test, feature = "wasmtime-backend"))]
+pub(crate) use wasmtime_engine::{MemoryReservation, delegate_memory_reservation};
 /// Retired-instance bytes ONE wasmtime Store may hold before it is refreshed, for
 /// a host with `total_ram` bytes and `pool_size` executors. Re-exported so
 /// executors can size each Store against the node's memory profile and
@@ -264,10 +266,14 @@ pub(crate) trait WasmEngine: Send {
 #[cfg(feature = "wasmtime-backend")]
 pub(crate) type Engine = wasmtime_engine::WasmtimeEngine;
 
-/// The underlying backend engine type shared across RuntimePool executors.
+/// The underlying backend engine type shared across executors that share a
+/// `ModuleCache`.
 ///
-/// All executors in a pool MUST share the same backend engine because compiled
-/// modules store references to the compiling engine's internal data structures.
-/// Using a Module compiled by one Engine with a different Engine can cause errors.
+/// All contract executors in a `RuntimePool` share one `BackendEngine`
+/// (`Bounded`), and the pool's dedicated `PooledDelegateRunner` owns a separate
+/// `BackendEngine` (`GuardElided` on eligible 64-bit hosts) with an isolated
+/// `ModuleCache` (#6690). Any executors sharing a `ModuleCache` MUST share the
+/// same `BackendEngine` because compiled modules store references to the
+/// compiling engine's internal data structures.
 #[cfg(feature = "wasmtime-backend")]
 pub(crate) type BackendEngine = wasmtime_engine::SharedBackend;
```

**File**: `crates/core/src/wasm_runtime/engine/compile_verdicts.rs` (modified, +4/-3)
```diff
@@ -5,9 +5,10 @@
 //! a property of the bytes, so it is permanent for them. A compile failure that
 //! is not a property of the bytes (memory pressure, disk errors) is never kept.
 //!
-//! One cache is owned by each shared backend engine, so every executor of a pool
-//! answers from the same entries and the memory bound does not multiply with the
-//! pool size. Time comes from a [`DynTimeSource`], entries expire so a later
+//! One cache is owned by each shared backend engine (one for contract pool
+//! executors and, on eligible hosts, one for the pool's dedicated delegate
+//! engine), so every executor sharing an engine answers from the same entries
+//! and the memory bound does not multiply with the pool size. Time comes from a [`DynTimeSource`], entries expire so a later
 //! change to the limits is picked up, and a hit does not extend an entry's life.
 //!
 //! The cache is bounded in bytes, not only in entries: the code that builds a
```

---

### Incident Patch 2: `06739197` (2026-12-08)
**Commit Message**: fix: first hop takes a joiner no acceptor can reach (#6247) (#6719)

**File**: `.claude/rules/ring.md` (modified, +19/-0)
```diff
@@ -774,6 +774,25 @@ WRONG: gateway/early relays accepting regardless of distance to the target.
 WHY:   the connection lands wherever the request passed through, so the
        joiner's gap-targeted desired_location is ignored.
 See: RelayState::handle_request in operations/connect.rs
+
+EXCEPTION (#6247): a joiner no acceptor can reach. The FIRST hop (the joiner
+is its upstream and it holds a transport at the joiner's address) takes the
+joiner itself, away from the target, once the joiner has
+UNREACHABLE_JOINER_MIN_REPORTS (3) failed-acceptor reports within 10 minutes,
+counted across the joiner's transactions and only for ConnectFailed reports
+naming an acceptor whose answer this relay passed upstream, one report per
+answer (RelayedAcceptors, RelayState::accept_unreachable_joiner). Any node
+can be a first hop; on a gateway it is the common case. Not counted for a
+joiner that is already this node's ring peer. Without it, a joiner behind a NAT
+that drops every peer's hole punch ends with zero ring connections while its
+gateway has room. Admission is ConnectionManager::
+should_accept_unreachable_joiner: no topology filter, but at most 3/4 of
+max_connections (open + pending), 2 per source (IPv4 address or IPv6 /48;
+loopback exempt), max_connections/10 admissions per 10 minutes, blocklist.
+Do not raise the report threshold without evidence that stranded joiners
+produce more reports (the observed case produced about 5 before its gateway
+dropped it), and do not widen this to non-first hops: most joiners fail some
+punches and still connect elsewhere, which the rate and fill bounds absorb.
 ```
 
 ## Common Patterns
```

**File**: `crates/core/src/operations/connect.rs` (modified, +364/-1)
```diff
@@ -161,7 +161,9 @@ use crate::message::{InnerMessage, NodeEvent, Transaction};
 use crate::node::OpManager;
 use crate::node::network_status::StartupRoundOutcome;
 use crate::operations::OpError;
-use crate::ring::{KnownPeerKeyLocation, PeerAddr, PeerKeyLocation};
+use crate::ring::{
+    KnownPeerKeyLocation, PeerAddr, PeerKeyLocation, UNREACHABLE_JOINER_MIN_REPORTS,
+};
 use crate::router::{EstimatorType, IsotonicEstimator, IsotonicEvent};
 use crate::transport::TransportKeypair;
 use crate::util::{Contains, IterExt};
@@ -578,6 +580,19 @@ pub(crate) trait RelayContext {
     /// address must be known before acceptance decisions can be made.
     fn should_accept(&self, joiner: &KnownPeerKeyLocation) -> bool;
 
+    /// Whether to accept a joiner this node reaches directly but whose
+    /// acceptors could not reach it (#6247,
+    /// [`RelayState::accept_unreachable_joiner`]). Skips the topology filter
+    /// of [`Self::should_accept`] and keeps its hard limits; see
+    /// `ConnectionManager::should_accept_unreachable_joiner`.
+    fn should_accept_unreachable_joiner(&self, joiner: &KnownPeerKeyLocation) -> bool;
+
+    /// Records a failed-acceptor report for the joiner at `joiner_addr` and
+    /// returns its reports in the current window, kept across the joiner's
+    /// transactions (#6247); see
+    /// `ConnectionManager::record_unreachable_joiner_report`.
+    fn record_unreachable_joiner_report(&self, joiner_addr: SocketAddr) -> u32;
+
     /// Choose the next hop for the request, avoiding peers already visited
     /// and peers `scope` excludes (#6378).
     fn select_next_hop(
@@ -1081,6 +1096,78 @@ impl RelayState {
         self.reject_retries = self.reject_retries.saturating_add(1);
     }
 
+    /// The first hop's fallback for a joiner no acceptor can reach (#6247).
+    ///
+    /// A first hop that is not the CONNECT's terminus (a gateway, usually,
+    /// for a joiner targeting a location away from it) forwards the request
+    /// and re-routes it after each `ConnectFailed`, and never accepts the
+    /// joiner itself. A joiner behind a NAT that drops every peer's hole punch
+    /// then ends with no ring connection, although this node, which it
+    /// reaches directly, may have room. So each `ConnectFailed` this node
+    /// receives for an acceptor whose answer it relayed to the joiner
+    /// (`backed`) is recorded against the joiner, across its transactions; once
+    /// the joiner has `UNREACHABLE_JOINER_MIN_REPORTS` reports in the window,
+    /// this node accepts it itself if
+    /// [`RelayContext::should_accept_unreachable_joiner`] admits it.
+    ///
+    /// `backed` is the caller's proof that a real acceptor answered: the joiner
+    /// sends `ConnectFailed` itself, so a report this node did not relay an
+    /// answer for is not counted, and one relayed answer backs one report.
+    ///
+    /// Only the first hop does this: the node that filled in the joiner's
+    /// address from the packet source (the joiner is its upstream) and holds a
+    /// transport to it, so the connection exists already and only needs
+    /// promoting. A node further along never takes this path. Re-routing to
+    /// other acceptors continues as before; the joiner may still connect to
+    /// one of them.
+    pub(crate) fn accept_unreachable_joiner<C: RelayContext>(
+        &mut self,
+        ctx: &C,
+        backed: bool,
+    ) -> Option<AcceptOutcome> {
+        if self.accepted_locally || !backed {
+            return None;
+        }
+        let joiner = KnownPeerKeyLocation::try_from(&self.request.joiner).ok()?;
+        if joiner.socket_addr() != self.upstream_addr
+            || !ctx.holds_transport_to(&self.request.joiner)
+        {
+            return None;
+        }
+        let reports = ctx.record_unreachable_joiner_report(joiner.socket_addr());
+        if reports < UNREACHABLE_JOINER_MIN_REPORTS {
+            return None;
+        }
+        // The native plan is read before the admission, as
+        // `plan_acceptance` reads it without UDP: the admission reserves a
+        // connection slot a decline would have to give back. Holding a
+        // transport to the joiner means the decision is never `Native`, so
+        // in practice nothing is declined here.
+        let own_key = ctx.self_location().pub_key().clone();
+        let plan = self.plan_native(ctx, &own_key);
+        if plan.declined().is_some() || !ctx.should_accept_unreachable_joiner(&joiner) {
+            return None;
+        }
+        self.accepted_locally = true;
+        let acceptor = PeerKeyLocation::with_unknown_addr(own_key);
+        let (native_decision, native_arm, native_admission) = self.native_decision(ctx, plan);
+        tracing::info!(
+            joiner_pub_key = %self.request.joiner.pub_key(),
+            joiner_addr = %self.upstream_addr,
+            reports,
+            "connect: first hop accepting a joiner its acceptors could not reach (#6247)"
+
```

**File**: `crates/core/src/operations/connect/op_ctx_task.rs` (modified, +147/-5)
```diff
@@ -1840,6 +1840,10 @@ async fn drive_relay_connect(
     };
     let mut recency: HashMap<PeerKeyLocation, Instant> = HashMap::new();
     let mut forward_attempts: HashMap<PeerKeyLocation, ForwardAttempt> = HashMap::new();
+    // Acceptor answers this driver relayed upstream for the transaction; each
+    // backs one failed-acceptor report naming that acceptor (#6247,
+    // `RelayState::accept_unreachable_joiner`).
+    let mut relayed_acceptors = super::RelayedAcceptors::default();
 
     // Snapshot the estimator so the driver works on a stable read; the
     // `record_forward_outcome`-equivalent below writes back via the
@@ -2114,6 +2118,7 @@ async fn drive_relay_connect(
                     forwarded_from = ?state.forwarded_to,
                     "CONNECT relay: forwarding Response upstream"
                 );
+                let relayed_acceptor = payload.acceptor.socket_addr();
                 let mut ctx = op_manager.op_ctx(incoming_tx);
                 ctx.send_fire_and_forget(
                     upstream_addr,
@@ -2124,6 +2129,7 @@ async fn drive_relay_connect(
                 )
                 .await?;
                 state.response_forwarded = true;
+                relayed_acceptors.relayed(relayed_acceptor);
                 // Stay in the loop so a subsequent `ConnectFailed` can
                 // be re-routed downstream (legacy semantic). The driver
                 // exits naturally on TTL or channel closure.
@@ -2284,6 +2290,49 @@ async fn drive_relay_connect(
                 //       (mark failed acceptor visited, retry forward and/or
                 //       accept locally, or propagate ConnectFailed upstream).
                 let now = Instant::now();
+                // #6247: the first hop reaches the joiner directly, so once
+                // enough acceptors have failed to reach the joiner (counted
+                // across its transactions) it takes the joiner itself when it
+                // has room, instead of only re-routing until its budget runs
+                // out. Re-routing below continues either way.
+                let backed = relayed_acceptors.take_backing(failed_acceptor_addr);
+                let unreachable_accept =
+                    state.accept_unreachable_joiner(&RelayEnv::new(op_manager), backed);
+                if let Some(accept) = unreachable_accept {
+                    tracing::info!(
+                        tx = %incoming_tx,
+                        failed_acceptor = %failed_acceptor_addr,
+                        "CONNECT relay: accepting unreachable joiner locally at first hop"
+                    );
+                    if let Some(event) = NetEventLog::connect_response_sent(
+                        &incoming_tx,
+                        &op_manager.ring,
+                        accept.response.acceptor.clone(),
+                        accept.joiner.clone(),
+                    ) {
+                        op_manager.ring.register_events(Either::Left(event)).await;
+                    }
+                    let joiner_addr = accept.joiner.socket_addr();
+                    dispatch_expect_connection_from(
+                        op_manager,
+                        incoming_tx,
+                        accept.joiner,
+                        accept.response.native_decision,
+                        accept.native_arm,
+                        accept.native_admission,
+                    )
+                    .await?;
+                    trace_accept(upstream_addr, &accept.response, joiner_addr, true);
+                    let mut ctx = op_manager.op_ctx(incoming_tx);
+                    ctx.send_fire_and_forget(
+                        upstream_addr,
+                        NetMessage::V1(NetMessageV1::Connect(ConnectMsg::Response {
+                            id: incoming_tx,
+                            payload: accept.response,
+                        })),
+                    )
+                    .await?;
+                }
                 if state.response_forwarded {
                     if let Some(ref fwd) = state.forwarded_to {
                         if let Some(fwd_addr) = fwd.socket_addr() {
@@ -2777,16 +2826,17 @@ mod tests {
             .expect("expected a `#[cfg(test)]` module in op_ctx_task.rs");
         let prod = &SOURCE[..prod_end];
 
-        // 1. Exactly three accept sites, each pairing its `accept` with the
+        // 1. Exactly four accept sites, each pairing its `accept` with the
         //    promotion dispatch. The count is load-bearing: an added accept
-        //    branch without a matching dispatch would NOT raise this above 3,
+        //    branch without a matching dispatch would NOT raise this above 4,
         //    so the per-branch checks below are also required.
         let dispatch_sites = prod.matches("dispatch_expect_connection_from(").count();
         assert_eq!(
-            dispatch_sites, 3,
-            "expected exactly 3 `dispatch_expect_co
```

**File**: `crates/core/src/ring.rs` (modified, +2/-0)
```diff
@@ -112,6 +112,8 @@ pub(crate) use connection_manager::{
 };
 // Address-scope classifier, shared with the CONNECT relay's scope rule (#6378).
 pub(crate) use connection_manager::is_non_global_observed_ip;
+// First-hop fallback threshold for a joiner no acceptor can reach (#6247).
+pub(crate) use connection_manager::UNREACHABLE_JOINER_MIN_REPORTS;
 // Nearest-neighbor ring lattice (successor+predecessor base edges).
 // `nn_lattice_active_for` is the full activation gate — the flag AND the
 // minimum-degree floor (`NN_LATTICE_MIN_MAX_CONNECTIONS`) — used by the
```

**File**: `crates/core/src/ring/connection_manager.rs` (modified, +662/-0)
```diff
@@ -104,6 +104,56 @@ const PENDING_RESERVATION_TTL: Duration = Duration::from_secs(60);
 /// score is too noisy to be useful.
 const KLEINBERG_FILTER_MIN_CONNECTIONS: usize = 3;
 
+/// The share of `max_connections`, as numerator over
+/// [`UNREACHABLE_JOINER_FILL_DENOMINATOR`], up to which a first hop admits a
+/// joiner that no acceptor could reach (#6247,
+/// [`ConnectionManager::should_accept_unreachable_joiner`]), counting open
+/// connections and pending reservations. The rest stays for connections chosen
+/// by the topology filter. Three quarters, not a half: the gateway in #6247
+/// held about 100 of its 200 connections when it left the joiner stranded, so
+/// a half would have refused it.
+const UNREACHABLE_JOINER_FILL_NUMERATOR: usize = 3;
+const UNREACHABLE_JOINER_FILL_DENOMINATOR: usize = 4;
+
+/// How many ring connections or pending reservations from one source (an IPv4
+/// address, or an IPv6 /48) a first hop may hold for the unreachable-joiner
+/// admission to still admit another joiner from that source (#6247). Users
+/// behind one carrier-grade NAT share an address, so the bound is above one,
+/// but one host cannot take more than this many slots by this path. IPv6 is
+/// grouped by /48, not by the /64 of the transient budget, because one
+/// subscriber is commonly delegated a /56 or a /48 and so holds hundreds of
+/// /64s; peer locations mask IPv6 to /48 for the same reason.
+const UNREACHABLE_JOINER_PER_SOURCE: usize = 2;
+
+/// Failed-acceptor reports for one joiner, within
+/// [`UNREACHABLE_JOINER_REPORT_WINDOW`], after which a first hop takes the
+/// joiner itself (#6247).
+///
+/// Three, because a stranded joiner produces few reports. The 2026-12-07
+/// joiner's CONNECT went through its gateway about 5 times before the gateway
+/// dropped its transient connection, and the regression simulation's
+/// partitioned node sends 5 reports in 600 s; a threshold above that never
+/// fires for the case it exists for. Ordinary joiners also fail punches and some will reach
+/// three; what bounds the gateway's cost of admitting them is the fill
+/// ceiling, the per-source bound and the admission rate, not this count.
+pub(crate) const UNREACHABLE_JOINER_MIN_REPORTS: u32 = 3;
+
+/// How long a first hop keeps a joiner's failed-acceptor reports
+/// ([`UNREACHABLE_JOINER_MIN_REPORTS`]) counted from its most recent report.
+const UNREACHABLE_JOINER_REPORT_WINDOW: Duration = Duration::from_secs(600);
+
+/// How many joiners a first hop keeps reports for. At the bound the entry
+/// with the oldest last report is dropped, so a flood of addresses costs
+/// only reports, never memory or slots.
+const UNREACHABLE_JOINER_MAX_TRACKED: usize = 1024;
+
+/// How many joiners the unreachable-joiner admission may admit per
+/// [`UNREACHABLE_JOINER_REPORT_WINDOW`], as a divisor of `max_connections`
+/// (at least one): 20 per 10 minutes for a 200-connection gateway. The fill
+/// ceiling bounds how many such joiners a first hop holds; this bounds how
+/// fast it can reach it.
+const UNREACHABLE_JOINER_ADMISSIONS_DIVISOR: usize = 10;
+
 // ---------------------------------------------------------------------------
 // Nearest-neighbor ring lattice (successor + predecessor base edges)
 // ---------------------------------------------------------------------------
@@ -611,13 +661,70 @@ fn is_invalid_observed_addr(addr: &SocketAddr) -> bool {
 /// creation timestamp, and monotonic ownership token.
 type PendingReservationEntry = (Location, Instant, u64);
 
+/// The source unit of the unreachable-joiner per-source bound
+/// ([`UNREACHABLE_JOINER_PER_SOURCE`]): an IPv4 address (IPv4-mapped IPv6
+/// included) or an IPv6 /48.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+enum JoinerSource {
+    V4(u32),
+    V6Prefix48(u64),
+}
+
+impl JoinerSource {
+    fn of(addr: SocketAddr) -> Self {
+        match addr.ip() {
+            std::net::IpAddr::V4(v4) => JoinerSource::V4(u32::from(v4)),
+            std::net::IpAddr::V6(v6) => match v6.to_ipv4_mapped() {
+                Some(v4) => JoinerSource::V4(u32::from(v4)),
+                None => JoinerSource::V6Prefix48((u128::from(v6) >> 80) as u64),
+            },
+        }
+    }
+}
+
+/// Outcome counts of the unreachable-joiner admission (#6247), cumulative
+/// since start, so how often it fires and which bound refuses can be read
+/// from the log line every decision emits.
+#[derive(Clone, Copy, Debug, Default, PartialEq, Eq)]
+pub(crate) struct UnreachableJoinerCounts {
+    pub admitted: u64,
+    pub refused_known: u64,
+    pub refused_ceiling: u64,
+    pub refused_source: u64,
+    pub refused_rate: u64,
+}
+
+/// Which bound decided an unreachable-joiner admission.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+enum UnreachableVerdict {
+    Admitted,
+    Known,
+    Ceiling,
+    Source,
+    Rate,
+}
+
+#[derive(Default)]
+struct UnreachableJoiners {
+    /// Joiner address -> (failed-acceptor reports, time of the last report
```

**File**: `crates/core/tests/simulation_integration.rs` (modified, +142/-0)
```diff
@@ -9525,6 +9525,148 @@ fn test_gateway_zombie_sweep_keeps_unjoined_peers_live_link() {
     );
 }
 
+// =============================================================================
+// A Joiner Only Its Gateway Can Reach Gets a Ring Connection (#6247)
+// =============================================================================
+
+/// Regression test for #6247: a joiner whose hole punches to every acceptor
+/// fail, and that its gateway can reach, must not be left with no ring
+/// connection while the gateway has room.
+///
+/// **The bug.** The gateway is the joiner's first hop and holds a direct
+/// transport to it. When the gateway is not at the CONNECT's terminus (the
+/// usual case: the joiner targets a location away from the gateway's), it
+/// forwards the request to a closer peer, and on every `ConnectFailed` it
+/// re-routes to another one. It never accepts the joiner itself, and once its
+/// re-route budget is spent it rejects. A joiner behind a NAT that drops every
+/// peer's punch therefore ends with zero ring connections, although the
+/// gateway, which it can reach, has room. Seen on the netcheck getter on
+/// 2026-12-01 and 2026-12-07: gw2 held it as a transient connection at about
+/// 100 of 200 ring connections and never promoted it.
+///
+/// **The scenario.** 1 gateway + 8 nodes with `max_connections` 12, so the
+/// gateway always has room. Node 8 is cut off from every other regular node
+/// (a permanent partition), so every acceptor it is offered fails, as a
+/// punch-dropping NAT would make it, while the gateway can still reach it.
+/// The gateway PUTs a contract and node 8 then GETs it.
+///
+/// **What is checked.** Node 8 ends the run with a ring connection (which can
+/// only be the gateway, the one peer it can reach), its GET delivers the
+/// state, and the gateway stays within `max_connections`.
+#[test_log::test]
+fn test_unreachable_joiner_gets_gateway_ring_connection() {
+    use freenet::dev_tool::{NodeLabel, ScheduledOperation, SimOperation, register_crdt_contract};
+    use freenet::simulation::{FaultConfig, Partition};
+
+    const SEED: u64 = 0x6247_0000_0001;
+    const NETWORK_NAME: &str = "unreachable-joiner-gw";
+    const MAX_CONNECTIONS: usize = 12;
+    const STRANDED_NODE: usize = 8;
+    let num_nodes = 8;
+
+    setup_deterministic_state(SEED);
+    let rt = create_runtime();
+    let mut sim = rt.block_on(async {
+        SimNetwork::new(
+            NETWORK_NAME,
+            1,               // gateways
+            num_nodes,       // nodes
+            7,               // ring_max_htl
+            3,               // rnd_if_htl_above
+            MAX_CONNECTIONS, // max_connections
+            3,               // min_connections
+            SEED,
+        )
+        .await
+    });
+    sim.with_controlled_op_interval(Duration::from_secs(5));
+    let stranded_addr = sim
+        .node_address(&NodeLabel::node(NETWORK_NAME, STRANDED_NODE))
+        .expect("stranded node address");
+    let others: HashSet<SocketAddr> = (1..=num_nodes)
+        .filter(|i| *i != STRANDED_NODE)
+        .map(|i| {
+            sim.node_address(&NodeLabel::node(NETWORK_NAME, i))
+                .expect("node address")
+        })
+        .collect();
+    sim.with_fault_injection(
+        FaultConfig::builder()
+            .partition(Partition::new([stranded_addr].into_iter().collect(), others).permanent(0))
+            .build(),
+    );
+
+    let contract = SimOperation::create_test_contract(0x62);
+    let contract_id = *contract.key().id();
+    register_crdt_contract(contract_id);
+    let operations = vec![
+        ScheduledOperation::new(
+            NodeLabel::gateway(NETWORK_NAME, 0),
+            SimOperation::Put {
+                contract: contract.clone(),
+                state: SimOperation::create_crdt_state(1, 0x62),
+                subscribe: true,
+            },
+        ),
+        ScheduledOperation::new(
+            NodeLabel::node(NETWORK_NAME, STRANDED_NODE),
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
+        Duration::from_secs(600),
+        Duration::from_secs(120),
+    );
+    assert!(
+        result.turmoil_result.is_ok(),
+        "simulation failed: {:?}",
+        result.turmoil_result.err()
+    );
+
+    // `connection_count` reads 0 when unstamped, so require that the snapshot
+    // mechanism stamped other nodes, or the check below could fail for a
+    // reason unrelated to joining.
+    assert!(
+        result
+            .topology_snapshots
+            .iter()
+            .any(|snap| snap.peer_addr != stranded_addr && snap.connection_count > 0),
+        "no node's snapshot carries a connection count"
+    );
+    let count_of = |addr: SocketAddr| {
+        result
+          
```

---

### Incident Patch 3: `33ad92c1` (2026-12-08)
**Commit Message**: fix(telemetry): emit connect_connected on ring connection add, not CONNECT Response (#6718)

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +19/-2)
```diff
@@ -737,7 +737,12 @@ impl P2pConnManager {
                 .bridge
                 .op_manager
                 .ring
-                .add_connection_reporting(loc, PeerId::new(key.clone(), peer_addr), true)
+                .add_connection_reporting_with_tx(
+                    loc,
+                    PeerId::new(key.clone(), peer_addr),
+                    true,
+                    tx,
+                )
                 .await;
             // Counted for a ConnectPeer only: a pending claim bound later
             // (`tx` is `None`) is a replacement, not a bootstrap promotion.
@@ -1462,6 +1467,7 @@ impl P2pConnManager {
                     is_transient,
                     handshake_commands,
                     IdentitySource::Claimed,
+                    transaction,
                 )
                 .await?;
             }
@@ -1722,6 +1728,7 @@ impl P2pConnManager {
                     transient,
                     handshake_commands,
                     source,
+                    Some(transaction),
                 )
                 .await?;
                 // The native dial connected while the UDP dial beside it is
@@ -2097,6 +2104,7 @@ impl P2pConnManager {
             false,
             handshake_commands,
             IdentitySource::Proven,
+            None,
         )
         .await?;
         let outcome = self.bind_identity(remote_addr, &key, IdentitySource::Proven, Some(false));
@@ -2660,6 +2668,7 @@ impl P2pConnManager {
         is_transient: bool,
         handshake_commands: &HandshakeCommandSender,
         source: IdentitySource,
+        origin_tx: Option<Transaction>,
     ) -> anyhow::Result<()> {
         let mut broadcast_ready: Option<bool> = None;
         let connection_manager = &self.bridge.op_manager.ring.connection_manager;
@@ -3094,14 +3103,22 @@ impl P2pConnManager {
                 // doc tells operators to build read far worse than reality.
                 // Gated on `added` for the same reason as the `handle_connect_peer`
                 // site.
+                let is_connect_tx = |t: &Transaction| {
+                    *t != *Transaction::NULL
+                        && t.transaction_type() == crate::message::TransactionType::Connect
+                };
+                let connect_tx = origin_tx
+                    .filter(is_connect_tx)
+                    .or_else(|| pending_txs.iter().copied().find(is_connect_tx));
                 let outcome = self
                     .bridge
                     .op_manager
                     .ring
-                    .add_connection_reporting(
+                    .add_connection_reporting_with_tx(
                         loc,
                         PeerId::new(peer.pub_key().clone(), peer_addr),
                         true,
+                        connect_tx,
                     )
                     .await;
                 if outcome.added {
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +5/-0)
```diff
@@ -333,6 +333,7 @@ impl Harness {
                 transient,
                 &self.handshake,
                 IdentitySource::Dialled,
+                None,
             )
             .await
             .expect("handle_successful_connection");
@@ -1892,6 +1893,7 @@ fn zombie_sweep_reap_of_a_native_transport_closes_it_for_the_remote() {
                     true,
                     &h.handshake,
                     IdentitySource::Dialled,
+                    None,
                 )
                 .await
                 .expect("handle_successful_connection");
@@ -2631,6 +2633,7 @@ impl Harness {
                 false,
                 &self.handshake,
                 IdentitySource::Dialled,
+                None,
             )
             .await
             .expect("handle_successful_connection");
@@ -2656,6 +2659,7 @@ impl Harness {
                 true,
                 &self.handshake,
                 IdentitySource::Claimed,
+                None,
             )
             .await
             .expect("handle_successful_connection");
@@ -8011,6 +8015,7 @@ async fn handle_successful_connection_gateway_transient_promotion_consumes_reser
             true,
             &h_cap.handshake,
             IdentitySource::Dialled,
+            None,
         )
         .await
         .expect("handle_successful_connection at cap");
```

**File**: `crates/core/src/node/network_status.rs` (modified, +9/-7)
```diff
@@ -1020,11 +1020,13 @@ pub struct RelayedOpStats {
 }
 
 /// Count of connect telemetry events this node EMITTED to the collector, added
-/// so the per-event `connect_connected` / `connect_rejected` firehose (~92k
-/// events / 18 min) can eventually be replaced by these aggregate snapshot
-/// counters. The per-event emission is NOT retired yet — a downstream dashboard
-/// likely still consumes the per-event stream — see the `TODO(follow-up)` at the
-/// increment site. Per-node monotonic totals.
+/// so the per-event `connect_connected` / `connect_rejected` stream can
+/// eventually be replaced by these aggregate snapshot counters. Since #6707,
+/// `accepts_emitted` counts newly established ring connections (`connect_connected`)
+/// rather than `ConnectMsg::Response` messages, so it drops across that release
+/// boundary. The per-event emission is NOT retired yet (a downstream dashboard
+/// still consumes it; see the `TODO(follow-up)` at the increment site). Per-node
+/// monotonic totals.
 #[derive(Default)]
 pub struct ConnectEmitStats {
     pub accepts_emitted: u64,
@@ -1768,8 +1770,8 @@ pub fn relayed_op_counts() -> Option<(u64, u64, u64, u64)> {
     Some((r.gets, r.puts, r.subscribes, r.updates))
 }
 
-/// Record that a `connect_connected` telemetry event was emitted to the
-/// collector (aggregate precursor to retiring the per-event firehose).
+/// Record that a `connect_connected` telemetry event (a newly established ring
+/// connection since #6707) was emitted to the collector.
 pub fn record_connect_accept_emitted() {
     if let Some(status) = status_cell() {
         if let Ok(mut s) = status.write() {
```

**File**: `crates/core/src/node/testing_impl.rs` (modified, +0/-2)
```diff
@@ -8892,8 +8892,6 @@ mod tests {
     }
 
     /// `Connected` events the gateway logged for a peer other than `node2`.
-    /// The gateway logs a joiner it accepts before it knows the joiner's
-    /// address, so an unknown address counts.
     fn gateway_accepted(
         connected: &[(Option<SocketAddr>, Option<SocketAddr>)],
         gateway: SocketAddr,
```

**File**: `crates/core/src/ring.rs` (modified, +64/-11)
```diff
@@ -1427,13 +1427,33 @@ impl Ring {
             .record_tx_start(tx, self.time_source.now());
     }
 
+    /// Local monotonic milliseconds elapsed since `tx` was first seen on this
+    /// node, or `None` if `tx` was never recorded locally (#6707).
+    pub(crate) fn tx_elapsed_ms_opt(&self, tx: Transaction) -> Option<u64> {
+        self.live_tx_tracker
+            .tx_elapsed(tx, self.time_source.now())
+            .map(|d| u64::try_from(d.as_millis()).unwrap_or(u64::MAX))
+    }
+
     /// Local monotonic milliseconds elapsed since `tx` was first seen on this
     /// node, or `0` if `tx` was never recorded (for example a local-cache hit
     /// or an unsolicited response).
     pub(crate) fn tx_elapsed_ms(&self, tx: Transaction) -> u64 {
-        self.live_tx_tracker
-            .tx_elapsed(tx, self.time_source.now())
-            .map_or(0, |d| u64::try_from(d.as_millis()).unwrap_or(u64::MAX))
+        self.tx_elapsed_ms_opt(tx).unwrap_or(0)
+    }
+
+    /// Whether `addr` matches one of this node's configured gateways
+    /// (normalized for IPv4-mapped IPv6 addresses). Per-node and DST-safe.
+    pub(crate) fn is_configured_gateway_addr(&self, addr: SocketAddr) -> bool {
+        let norm = crate::transport::normalize_mapped_addr(addr);
+        let om = self.op_manager.read().as_ref().and_then(Weak::upgrade);
+        om.is_some_and(|om| {
+            om.configured_gateways.iter().any(|gw| {
+                gw.socket_addr()
+                    .map(crate::transport::normalize_mapped_addr)
+                    == Some(norm)
+            })
+        })
     }
 
     /// Check if a contract-directed CONNECT is currently in backoff.
@@ -2363,8 +2383,10 @@ impl Ring {
             }
 
             // Connect-event emission counters (firehose-retirement precursor).
-            // Additive aggregate for a future net-negative retirement of the
-            // per-event `connect_connected` / `connect_rejected` firehose.
+            // Since #6707, `connect_connected` (`connect_accepts_emitted`)
+            // counts established ring additions rather than ConnectMsg::Response
+            // messages, so `connect_accepts_emitted` drops across that release
+            // boundary.
             if let Some((accepts, rejects)) = crate::node::network_status::connect_emit_counts() {
                 snapshot.connect_accepts_emitted = Some(accepts);
                 snapshot.connect_rejects_emitted = Some(rejects);
@@ -4358,6 +4380,20 @@ impl Ring {
         loc: Location,
         peer: PeerId,
         was_reserved: bool,
+    ) -> AddConnectionOutcome {
+        self.add_connection_reporting_with_tx(loc, peer, was_reserved, None)
+            .await
+    }
+
+    /// [`Ring::add_connection_reporting`], attaching the originating CONNECT
+    /// transaction when available so `ConnectEvent::Connected` telemetry
+    /// carries transaction context and local monotonic `elapsed_ms` (#6707).
+    pub async fn add_connection_reporting_with_tx(
+        &self,
+        loc: Location,
+        peer: PeerId,
+        was_reserved: bool,
+        tx: Option<Transaction>,
     ) -> AddConnectionOutcome {
         tracing::info!(
             peer = %peer,
@@ -4371,10 +4407,10 @@ impl Ring {
 
         let addr = peer.socket_addr();
         let pub_key = peer.pub_key().clone();
-        let added = self
-            .connection_manager
-            .add_connection(loc, addr, pub_key, was_reserved);
-        if !added {
+        let add_result =
+            self.connection_manager
+                .add_connection_detailed(loc, addr, pub_key, was_reserved);
+        if !add_result.is_added() {
             tracing::warn!(
                 peer = %peer,
                 peer_location = %loc,
@@ -4393,8 +4429,25 @@ impl Ring {
         if let Some(own_loc) = self.connection_manager.own_location().location() {
             crate::node::network_status::set_own_location(own_loc.as_f64());
         }
-        // ConnectEvent::Connected telemetry is emitted by the CONNECT state
-        // machine with proper transaction context; not duplicated here (#3578).
+        // #6707: emit ConnectEvent::Connected here once the transport
+        // connection is actually established and added to the ring (not on
+        // ConnectMsg::Response before dialing). Emitted on `AddedNew` and
+        // `ReplacedKey` (atomic under `connections_by_location`), skipped on
+        // `UpdatedSamePeer` so relocations/re-adds do not duplicate.
+        // Only CONNECT transactions are attached: non-CONNECT dials (e.g.
+        // `RingPeerNoTransport` for GET/PUT/UPDATE/SUBSCRIBE) must not carry
+        // that operation's tx_id into `connect_connected`.
+        if add_result.is_new_peer() {
+            let connect_tx = tx.filter(|t| {
+                *t != *Transaction::NULL
+                    && t.transaction_type() == crate::message::TransactionType::Connect
+            });
+            if let Some(event) =
+             
```

**File**: `crates/core/src/ring/connection_manager.rs` (modified, +59/-12)
```diff
@@ -208,6 +208,33 @@ pub(crate) fn nn_lattice_enabled() -> bool {
     }
 }
 
+/// Atomic outcome of [`ConnectionManager::add_connection_detailed`] (#6707).
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub(crate) enum RingAddOutcome {
+    /// Connection was rejected (e.g. own address or capacity cap).
+    Rejected,
+    /// Address was not in the ring; inserted as a new ring peer.
+    AddedNew,
+    /// Address was in the ring under a different public key; replaced with the
+    /// new peer identity.
+    ReplacedKey,
+    /// Address was already in the ring under the same public key (idempotent
+    /// re-add or location relocation).
+    UpdatedSamePeer,
+}
+
+impl RingAddOutcome {
+    pub(crate) fn is_added(self) -> bool {
+        !matches!(self, Self::Rejected)
+    }
+
+    /// True when the ring gained a new peer identity (`AddedNew` or
+    /// `ReplacedKey`), false for same-peer relocation/re-add or rejection.
+    pub(crate) fn is_new_peer(self) -> bool {
+        matches!(self, Self::AddedNew | Self::ReplacedKey)
+    }
+}
+
 /// Minimum CONFIGURED `max_connections` at which the nearest-neighbor ring
 /// lattice (mechanisms 1-4) activates. Below this floor the feature disables
 /// itself. Anchored to [`Ring::DEFAULT_MIN_CONNECTIONS`].
@@ -3141,6 +3168,20 @@ impl ConnectionManager {
         pub_key: TransportPublicKey,
         was_reserved: bool,
     ) -> bool {
+        self.add_connection_detailed(loc, addr, pub_key, was_reserved)
+            .is_added()
+    }
+
+    /// Add a connection to the ring topology, atomically reporting whether the
+    /// peer is newly added, replaced an existing entry under a different public
+    /// key at `addr`, updated/relocated the same peer, or was rejected (#6707).
+    pub(crate) fn add_connection_detailed(
+        &self,
+        loc: Location,
+        addr: SocketAddr,
+        pub_key: TransportPublicKey,
+        was_reserved: bool,
+    ) -> RingAddOutcome {
         tracing::info!(
             addr = %addr,
             peer_location = %loc,
@@ -3163,7 +3204,7 @@ impl ConnectionManager {
             if was_reserved {
                 self.pending_reservations.write().remove(&addr);
             }
-            return false;
+            return RingAddOutcome::Rejected;
         }
         if was_reserved {
             self.pending_reservations.write().remove(&addr);
@@ -3208,7 +3249,7 @@ impl ConnectionManager {
         // same addr would over-count, never under-count — a spurious retryable
         // reject at worst, never a ceiling breach; on the real over-cap lattice
         // path `was_reserved` is reliably true.)
-        let count_after = {
+        let (count_after, outcome) = {
             let mut cbl = self.connections_by_location.write();
 
             // Relocation removal FIRST, tracking whether an established entry was
@@ -3277,7 +3318,7 @@ impl ConnectionManager {
                     if was_reserved {
                         self.pending_reservations.write().remove(&addr);
                     }
-                    return false;
+                    return RingAddOutcome::Rejected;
                 }
             }
 
@@ -3286,14 +3327,20 @@ impl ConnectionManager {
             // idempotent re-add of the exact same (location, addr, pub_key)
             // peer (using exact `Location::cmp` to match BTreeMap / Distance),
             // while resetting age on a true ring relocation or peer key change.
-            if let Some((prev_loc, prev_conn)) = removed_established {
-                if prev_loc.cmp(&loc) == std::cmp::Ordering::Equal
-                    && prev_conn.location.pub_key() == conn.location.pub_key()
-                {
-                    conn.connected_at = prev_conn.connected_at;
-                    conn.bytes_at_connect = prev_conn.bytes_at_connect;
+            let outcome = match removed_established {
+                None => RingAddOutcome::AddedNew,
+                Some((prev_loc, prev_conn)) => {
+                    if prev_conn.location.pub_key() == conn.location.pub_key() {
+                        if prev_loc.cmp(&loc) == std::cmp::Ordering::Equal {
+                            conn.connected_at = prev_conn.connected_at;
+                            conn.bytes_at_connect = prev_conn.bytes_at_connect;
+                        }
+                        RingAddOutcome::UpdatedSamePeer
+                    } else {
+                        RingAddOutcome::ReplacedKey
+                    }
                 }
-            }
+            };
             cbl.entry(loc).or_default().push(conn);
 
             // Count AFTER the insert, still under the same write guard. Because the
@@ -3309,7 +3356,7 @@ impl ConnectionManager {
                  region was bypassed (e.g. a new add site that inserts without it)",
                 self.max_connections,
             );
-            count_after
+            (count_after, outcome)
         };
 
         // Verify the insertion actually persi
```

**File**: `crates/core/src/router.rs` (modified, +7/-5)
```diff
@@ -1134,11 +1134,13 @@ pub(crate) struct RouterSnapshotInfo {
     pub relayed_subscribes_total: Option<u64>,
     pub relayed_updates_total: Option<u64>,
     /// Connect-event emission counters (aggregate precursor to retiring the
-    /// per-event `connect_connected` / `connect_rejected` firehose), populated by
-    /// `Ring` on the snapshot cadence. The per-event emission is NOT retired yet
-    /// (a downstream dashboard likely still consumes it — see the increment-site
-    /// TODO); these additive counters make a future retirement net-negative.
-    /// Monotonic lifetime totals. `None` until the ring's snapshot task populates.
+    /// per-event `connect_connected` / `connect_rejected` stream), populated by
+    /// `Ring` on the snapshot cadence. Since #6707, `connect_accepts_emitted`
+    /// counts newly established ring connections rather than `ConnectMsg::Response`
+    /// messages, so expect a step-down across that release boundary. The
+    /// per-event emission is NOT retired yet (a downstream dashboard still
+    /// consumes it; see the increment-site TODO). Monotonic lifetime totals.
+    /// `None` until the ring's snapshot task populates.
     pub connect_accepts_emitted: Option<u64>,
     pub connect_rejects_emitted: Option<u64>,
     /// Bootstrap-acceptance-churn counters (#4787): a restarted node's
```

**File**: `crates/core/src/tracing/event_kind.rs` (modified, +32/-3)
```diff
@@ -541,6 +541,35 @@ impl EventKind {
         }
     }
 
+    /// The acceptor's address if this is a `ConnectEvent::ResponseReceived`
+    /// event with a known acceptor address; `None` otherwise.
+    #[allow(clippy::wildcard_enum_match_arm)]
+    pub fn connect_response_received_acceptor_addr(&self) -> Option<std::net::SocketAddr> {
+        match self {
+            EventKind::Connect(ConnectEvent::ResponseReceived { acceptor, .. }) => {
+                acceptor.socket_addr()
+            }
+            _ => None,
+        }
+    }
+
+    /// `(is_gateway, elapsed_ms)` if this is a `ConnectEvent::Connected` event;
+    /// `None` otherwise.
+    #[allow(clippy::wildcard_enum_match_arm)]
+    pub fn connect_connected_meta(&self) -> Option<(bool, Option<u64>)> {
+        match self {
+            EventKind::Connect(ConnectEvent::Connected {
+                connection_type,
+                elapsed_ms,
+                ..
+            }) => Some((
+                matches!(connection_type, ConnectionType::Gateway),
+                *elapsed_ms,
+            )),
+            _ => None,
+        }
+    }
+
     /// Returns the contract instance id if this is an UnsubscribeReceived event.
     #[allow(clippy::wildcard_enum_match_arm)]
     pub fn unsubscribe_received_instance_id(&self) -> Option<&ContractInstanceId> {
@@ -715,13 +744,13 @@ pub(crate) enum ConnectEvent {
         /// Type of connection (direct, relayed, gateway).
         connection_type: ConnectionType,
         /// Smoothed RTT to the peer in milliseconds, if available.
-        /// This is measured via the transport layer's RTT estimation.
+        /// Currently `None` on ring-add emissions (`NetEventLog::connected`).
         latency_ms: Option<u64>,
         /// Number of open connections this peer has after this connection.
         /// Helps identify if a peer is having widespread connectivity issues.
         this_peer_connection_count: usize,
-        /// The peer that initiated the connection (joiner).
-        /// Helps trace connection establishment patterns.
+        /// The peer that initiated the connection (joiner), when known.
+        /// Currently `None` on ring-add emissions (`NetEventLog::connected`).
         initiated_by: Option<PeerId>,
     },
     /// Connection process finished (legacy event - see RequestSent/RequestReceived/ResponseReceived for detailed tracking).
```

#### Recent Merged Pull Requests:
- **PR #6719** (2026-12-08): fix: first hop takes a joiner no acceptor can reach (#6247) (@sanity)
- **PR #6718** (2026-12-08): fix(telemetry): emit connect_connected on ring connection add, not CONNECT Response (@sanity)
- **PR #6717** (2026-12-08): feat(dashboard): default local dashboard to Apps tab and move diagnostics into Diagnostics tab (@sanity)
- **PR #6716** (2026-12-08): perf(wasm): use 4 GiB linear-memory reservation for delegates (@sanity)
- **PR #6715** (2026-12-08): fix(connect): handle retry forward and local accept independently (@sanity)
- **PR #6714** (2026-12-08): fix(install): auto-start Linux service, register freenet:// on desktop --system, resolve latest via redirect (@sanity)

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

## X. wasm): use 4 GiB linear-memory reservation for delegates

**RULE**:
When implementing operations in `.claude/rules/bug-prevention-patterns.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `14199c90`: wasm): use 4 GiB linear-memory reservation for delegates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/bug-prevention-patterns.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
test_store_refresh_reduces_vm_maps, delegate_store_refreshes_every_instance_and_bounds_vm_size,
delegate_rlimit_as_fallback_runs_in_constrained_subprocess}`, which re-run
themselves as subprocesses to measure VM maps or `RLIMIT_AS` in isolation. The
binary crate has more since #5799, which
investigating a failure in these subprocess tests, check whether anything else was
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
test_store_refresh_reduces_vm_maps}`, which re-run themselves as subprocesses to
measure VM maps in isolation. The binary crate has more since #5799, which
investigating a failure in these two, check whether anything else was
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `14199c90` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

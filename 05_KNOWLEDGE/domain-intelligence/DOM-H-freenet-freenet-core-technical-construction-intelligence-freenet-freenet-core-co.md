# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "f104c1df",
  "license": "NOASSERTION",
  "timestamp": "2026-12-28T03:06:41.723Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `f104c1df`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-28T03:06:41.723Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T03:06:39.052Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3266 stars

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
- **Issue #6972** (2026-12-28): **fix(service): refuse a root uninstall with another user's HOME**
  *Symptoms*: ## Problem When root runs an uninstall with another user's `HOME` (for example after `su -m`), and root has a Freenet service of its own, `systemctl --user stop` succeeds but stops root's service. The uninstall then removed the other user's unit file and, with `--purge`, deleted that user's data while their node was running, and exited 0.  ## Solution `freenet uninstall`, `freenet service uninstall` and `scripts/uninstall.sh` (with `FREENET_ALLOW_ROOT=1`) now check who owns that home, and the service file in it, before doing anything. If that user has a Freenet service there and their systemd may be running, the uninstall refuses, and nothing is stopped or deleted. Previously the owner was compared only when the stop failed.  If that user's systemd is not running, the uninstall goes ahead and leaves root's own service alone. A node that was started by hand, with no service file, is still not detected.  ## Testing - `scripts/service-commands-systemd-e2e.sh` runs two real user services, root's and another user's, in a systemd container. With the fix both keep running and the other user's files stay. With the program from before the fix, the new step fails because `freenet uninstall --purge` claims success. - Three new cases in `scripts/test-uninstall-sh.sh` fail with the old `uninstall.sh` and pass with the new one. - New unit tests cover the ownership checks. fmt and clippy are clean, and all 1169 tests of the `freenet` program pass.  CI missed this because no test had two use

- **Issue #6971** (2026-12-28): **fix(service): as root, doctor and update pick the system-wide unit**
  *Symptoms*: ## Problem `sudo freenet service install` without `--system` fails but leaves a systemd unit in root's home. On a machine that also has a system-wide Freenet service, two commands then took root's unit for the real service:  - `freenet service doctor`, run in a root login, wrote and enabled a unit for root, restarted the system-wide service and said it had been re-templated, which was not true. Root's enabled unit could start a second node at the next boot. - `sudo freenet update` refreshed root's unit and never the system-wide one.  ## Solution Doctor now detects the kind of service once and uses that for every step. `update`, run as root, refreshes the system-wide unit first.  Doctor also keeps the account that the installed systemd service runs as. It used to take it from `SUDO_USER` or `USER`, so a root login could not repair the service, and another administrator's sudo would have moved the node to their account. If the unit names root or an account that does not exist, doctor refuses and changes nothing. Without root, doctor on a system-wide service stops and says it needs sudo.  **Not changed:** `sudo freenet update` refreshes the unit but still does not restart a system-wide service. That is older than this change and is being fixed separately. Doctor on runit and OpenRC still takes the account from the caller.  ## Testing - `scripts/service-commands-systemd-e2e.sh` (system mode) runs doctor with sudo, with another administrator's sudo and in a root login, and runs `s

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

### Incident Patch 1: `f104c1df` (2026-12-28)
**Commit Message**: fix(service): refuse a root uninstall with another user's HOME (#6972)

**File**: `crates/core/src/bin/commands/service/linux.rs` (modified, +159/-39)
```diff
@@ -84,10 +84,16 @@ fn has_system_service() -> bool {
 #[cfg(target_os = "linux")]
 fn has_user_service() -> bool {
     dirs::home_dir()
-        .map(|h| h.join(".config/systemd/user/freenet.service").exists())
+        .map(|h| user_unit(&h).exists())
         .unwrap_or(false)
 }
 
+/// The systemd unit of the per-user service of the user with this home.
+#[cfg(target_os = "linux")]
+fn user_unit(home: &Path) -> std::path::PathBuf {
+    home.join(".config/systemd/user/freenet.service")
+}
+
 /// Validate a Linux service username before using it in `getent`, systemd unit
 /// templates, or path fallbacks. Rejects empty strings, `root`, `.`/`..`,
 /// leading `-` (option injection), `:` (`chown` group separator), `/` or `\`
@@ -2181,16 +2187,29 @@ fn stop_and_remove_service(system: bool) -> Result<bool> {
     let service_path = if system_mode {
         std::path::PathBuf::from(SYSTEM_SERVICE_PATH)
     } else {
-        dirs::home_dir()
-            .context("Failed to get home directory")?
-            .join(".config/systemd/user/freenet.service")
+        user_unit(&dirs::home_dir().context("Failed to get home directory")?)
     };
+    if !system_mode && home_of_another_user().is_some() {
+        // `systemctl --user` would reach root's own service instead.
+        // `refuse_another_users_home` has checked that this one is not running.
+        return remove_unit_file(&service_path);
+    }
 
     remove_systemd_service(&service_path, system_mode, Path::new("/run"), |args| {
         systemctl(system_mode, args).ok()?.code()
     })
 }
 
+/// Returns false if there is no such file.
+#[cfg(target_os = "linux")]
+fn remove_unit_file(service_path: &Path) -> Result<bool> {
+    if !service_path.exists() {
+        return Ok(false);
+    }
+    std::fs::remove_file(service_path).context("Failed to remove service file")?;
+    Ok(true)
+}
+
 /// Exit status of `systemctl stop` for a unit that systemd has not loaded.
 #[cfg(target_os = "linux")]
 const SYSTEMCTL_NOT_LOADED: i32 = 5;
@@ -2204,8 +2223,6 @@ fn remove_systemd_service(
     run_dir: &Path,
     systemctl: impl Fn(&[&str]) -> Option<i32>,
 ) -> Result<bool> {
-    use std::os::unix::fs::MetadataExt;
-
     if !service_path.exists() {
         return Ok(false);
     }
@@ -2216,32 +2233,23 @@ fn remove_systemd_service(
     if stop != Some(0) {
         // SAFETY: `geteuid(2)` is always safe and touches no memory.
         let euid = unsafe { libc::geteuid() };
-        // Whose systemd runs the service: not the caller's under a sudo that
-        // keeps HOME.
-        let owner = if euid == 0 {
-            std::fs::symlink_metadata(service_path)
-                .context("Failed to read the owner of the service file")?
-                .uid()
-        } else {
-            euid
-        };
-        // The right systemd answered that it runs no such service, for example
-        // because the unit file is broken or not where it looks.
-        let not_loaded = stop == Some(SYSTEMCTL_NOT_LOADED) && (system_mode || owner == euid);
-        if !not_loaded && systemd_may_run(run_dir, system_mode, owner) {
-            anyhow::bail!(cannot_stop_message(system_mode, owner, euid));
+        // systemd answered that it runs no such service, for example because
+        // the unit file is broken or not where it looks.
+        let not_loaded = stop == Some(SYSTEMCTL_NOT_LOADED);
+        if !not_loaded && systemd_may_run(run_dir, system_mode, euid) {
+            anyhow::bail!(cannot_stop_message(system_mode, euid));
         }
     }
 
     // Best effort: it may already be disabled.
     systemctl(&["disable", "freenet"]);
 
-    std::fs::remove_file(service_path).context("Failed to remove service file")?;
+    let removed = remove_unit_file(service_path)?;
 
     // Best effort: not fatal during uninstall.
     systemctl(&["daemon-reload"]);
 
-    Ok(true)
+    Ok(removed)
 }
 
 /// Whether the systemd that would run the service may be up: the system's, or
@@ -2259,20 +2267,16 @@ fn systemd_may_run(run_dir: &Path, system_mode: bool, owner: u32) -> bool {
 }
 
 #[cfg(target_os = "linux")]
-fn cannot_stop_message(system_mode: bool, owner: u32, euid: u32) -> String {
+fn cannot_stop_message(system_mode: bool, euid: u32) -> String {
     let advice = if system_mode && euid != 0 {
         "Stopping a system-wide service needs root. Run this command again with sudo.".to_string()
     } else if system_mode {
         "Stop it with `systemctl stop freenet`, then run this command again.".to_string()
-    } else if owner != euid {
-        format!(
-            "It belongs to the user with ID {owner}. Run this command as that user, without sudo."
-        )
     } else {
         format!(
             "If systemctl could not connect to the bus (as after `su` or in cron), log in as \
              this user, for example over SSH, and run this command again. Or first run:\n  \
-             export XDG_RUNTIME_DIR=/run/user/{owner}"
+             export XD
```

**File**: `scripts/service-commands-systemd-e2e.sh` (modified, +46/-0)
```diff
@@ -345,6 +345,46 @@ if [ "$MODE" = user ]; then
     ok "with sudo, the user's own service is never missed"
 fi
 
+if [ "$MODE" = user ]; then
+    log "uninstalling as root with the user's HOME, as after su -m (backlog #1019)"
+    # Root has a service of its own, so that `systemctl --user stop` succeeds.
+    root_unit=/root/.config/systemd/user/freenet.service
+    as_root() { env -i HOME="$1" USER=root PATH=/usr/sbin:/usr/bin:/sbin:/bin XDG_RUNTIME_DIR=/run/user/0 "${@:2}"; }
+    root_service_pid() { as_root /root systemctl --user show -p MainPID --value freenet; }
+    loginctl enable-linger root
+    wait_for 30 test -S /run/user/0/bus || fail "root's systemd did not start"
+    mkdir -p "${root_unit%/*}"
+    printf '[Service]\nExecStart=/bin/sleep infinity\n' >"$root_unit"
+    as_root /root systemctl --user daemon-reload
+    as_root /root systemctl --user start freenet || fail "root's own service did not start"
+    root_pid=$(root_service_pid)
+    [ "$root_pid" -gt 0 ] || fail "root's own service does not run"
+    # $1: what ran; its output is in $out, its exit status in $rc.
+    must_refuse_home() {
+        printf '# %s\n%s\n(exit %s)\n' "$1" "$out" "$rc"
+        [ "$rc" -ne 0 ] || fail "$1 claims success with the HOME of $E2E_USER"
+        grep -qF "user with ID $(id -u "$E2E_USER")" <<<"$out" || fail "$1 does not say whose service it is"
+        [ "$(root_service_pid)" = "$root_pid" ] || fail "$1 stopped root's own service"
+        must_be_undisturbed "$1"
+    }
+    for command in "uninstall --purge" "service uninstall --purge" "service uninstall --keep-data"; do
+        rc=0
+        # shellcheck disable=SC2086 # the command is several words
+        out=$(as_root "$E2E_HOME" "$BIN" $command 2>&1 </dev/null) || rc=$?
+        must_refuse_home "freenet $command"
+    done
+    rc=0
+    out=$(as_root "$E2E_HOME" FREENET_ALLOW_ROOT=1 sh -s -- --purge --yes <"$SCRIPT_DIR/uninstall.sh" 2>&1) || rc=$?
+    must_refuse_home "uninstall.sh --purge"
+    # Or the files, if the unit belongs to someone else than the home directory.
+    chown nobody "$E2E_HOME"
+    rc=0
+    out=$(as_root "$E2E_HOME" "$BIN" uninstall --purge 2>&1 </dev/null) || rc=$?
+    chown "$E2E_USER" "$E2E_HOME"
+    must_refuse_home "freenet uninstall --purge, in a home that nobody owns,"
+    ok "as root with the user's HOME, neither service is touched"
+fi
+
 log "service uninstall --keep-data, and installing again"
 must_have_data "before service uninstall"
 cli_ok service uninstall --keep-data
@@ -428,6 +468,12 @@ if [ "$MODE" = user ]; then
     loginctl disable-linger "$E2E_USER"
     systemctl stop "user@$(id -u "$E2E_USER").service"
     wait_for 30 test ! -e "/run/user/$(id -u "$E2E_USER")" || fail "the user's systemd did not stop"
+    # Root can do it too then, and must leave its own service alone.
+    cp -p "$UNIT" /tmp/unit
+    as_root "$E2E_HOME" "$BIN" service uninstall --keep-data </dev/null || fail "root cannot uninstall a service that cannot run"
+    [ ! -e "$UNIT" ] || fail "service uninstall as root left $UNIT"
+    [ "$(root_service_pid)" = "$root_pid" ] || fail "service uninstall as root stopped root's own service"
+    cp -p /tmp/unit "$UNIT"
     cli_ok service uninstall --purge
     must_be_gone "after service uninstall without the user's systemd"
     [ ! -e "$UNIT" ] || fail "service uninstall left $UNIT"
```

**File**: `scripts/test-uninstall-sh.sh` (modified, +49/-0)
```diff
@@ -173,6 +173,55 @@ stop_case "failed stop: nothing is removed" 1 yes kept
 stop_case "failed stop without the user's systemd: the unit goes" 1 no removed
 stop_case "no such service loaded: the unit goes" 5 yes removed
 stop_case "successful stop: the unit goes" 0 yes removed
+
+# Regression: root with another user's HOME stopped root's own service, then
+# deleted that user's unit file and, with --purge, the data of their running node.
+# `id` is a stub, so the owner of $home is "another user" to the script.
+other_home_case() {
+    # $1: name, $2: does the user have a unit file (yes/no), $3: is their systemd
+    # running (yes/no), $4: must the script refuse, go on, or treat $home as root's
+    case_fails=0
+    home=$(mktemp -d)
+    unit="$home/.config/systemd/user/freenet.service"
+    mkdir -p "$home/.config/systemd/user" "$home/stubs" "$home/run"
+    if [ "$2" = yes ]; then echo "unit" >"$unit"; fi
+    if [ "$(id -u)" -eq 0 ]; then chown -R 12345 "$home"; fi
+    owner=$(stat -c %u "$home")
+    if [ "$3" = yes ]; then mkdir -p "$home/run/$owner/systemd"; fi
+    # Root has a service of its own, so every systemctl command succeeds.
+    printf '#!/bin/sh\necho "$*" >>"%s/systemctl.log"\n' "$home" >"$home/stubs/systemctl"
+    printf '#!/bin/sh\necho 0\n' >"$home/stubs/id"
+    chmod +x "$home/stubs/systemctl" "$home/stubs/id"
+    # shellcheck disable=SC2016  # expanded by the inner shell
+    PATH="$home/stubs:$PATH" HOME="$home" FREENET_UNINSTALL_SH_LIB=1 \
+        sh -c '. "$1"; RUN_USER_DIR="$2"; ROOT_HOME="$3"; stop_user_service; echo "went on"' _ "$UNINSTALL" "$home/run" \
+        "$(if [ "$4" = "root's" ]; then echo "$home"; else echo /root; fi)" >"$home/out.log" 2>&1
+    st=$?
+    if [ "$4" = "root's" ]; then
+        grep -qx -- "--user stop freenet.service" "$home/systemctl.log" || fail "$1" "did not stop root's service"
+    elif [ -e "$home/systemctl.log" ]; then
+        fail "$1" "touched root's own service: $(cat "$home/systemctl.log")"
+    fi
+    if [ "$4" = refuse ]; then
+        [ "$st" -ne 0 ] || fail "$1" "reported success"
+        assert_present "$1" "$unit"
+        for text in "Nothing was removed" "user with ID $owner"; do
+            grep -qF "$text" "$home/out.log" || fail "$1" "no '$text' in: $(cat "$home/out.log")"
+        done
+    else
+        grep -qx "went on" "$home/out.log" || fail "$1" "exit $st: $(cat "$home/out.log")"
+        assert_absent "$1" "$unit"
+    fi
+    [ "$case_fails" -eq 0 ] && pass "$1"
+    rm -rf "$home"
+}
+# `stat -c` is not on macOS, where this script refuses to run as root anyway.
+if [ "$(uname -s)" = Linux ]; then
+    other_home_case "root with another user's HOME: refuses" yes yes refuse
+    other_home_case "root with another user's HOME, their systemd is not running: only the unit goes" yes no "go on"
+    other_home_case "root with another user's HOME, no service there: root's is left alone" no yes "go on"
+    other_home_case "root's own home owned by another user: root's service is stopped" yes yes "root's"
+fi
 if grep -q '^    stop_user_service$' "$UNINSTALL"; then
     pass "main flow: stop_user_service"
 else
```

**File**: `scripts/uninstall.sh` (modified, +40/-17)
```diff
@@ -162,41 +162,64 @@ warn_openrc_service() {
 # Where each logged-in user's systemd keeps its files.
 RUN_USER_DIR=/run/user
 
+# Root's home directory.
+ROOT_HOME=~root
+
+# If root runs this with another user's HOME (su -m, a sudo that keeps it), print
+# the IDs of the users other than root who own it or the service unit $1 in it.
+other_users() {
+    if [ "$(id -u)" -ne 0 ] || [ "${HOME%/}" = "$ROOT_HOME" ]; then return 0; fi
+    for ou_uid in $(stat -c %u "${HOME}/." 2>/dev/null) $(stat -c %u "$1" 2>/dev/null); do
+        if [ "$ou_uid" -ne 0 ]; then echo "$ou_uid"; fi
+    done
+}
+
+# True if the systemd of the user with ID $1 may be running. Without it their
+# service does not run either. A directory we may not look into counts as running.
+user_systemd_may_run() {
+    [ -e "${RUN_USER_DIR}/$1/systemd" ] ||
+        { [ -d "${RUN_USER_DIR}/$1" ] && [ ! -x "${RUN_USER_DIR}/$1" ]; }
+}
+
 # Stop and remove the user's systemd service. Exits, with nothing removed, if
 # the service may still be running: Freenet's files must not be deleted under it.
 stop_user_service() {
     UNIT="${HOME}/.config/systemd/user/freenet.service"
+    others=$(other_users "$UNIT")
+    if [ -n "$others" ]; then
+        # `systemctl --user` would reach root's own service instead.
+        [ -f "$UNIT" ] || return 0
+        for other in $others; do
+            if user_systemd_may_run "$other"; then
+                error "HOME is ${HOME}, and the Freenet service there belongs to the user with ID ${other}.
+       Root cannot stop it from here. Nothing was removed.
+       Run this again as that user, without sudo."
+            fi
+        done
+        rm -f "$UNIT"
+        removed_service="user systemd"
+        info "Removed ${UNIT}"
+        return 0
+    fi
     # The unit file may exist even if the service never ran.
     if [ ! -f "$UNIT" ] &&
         ! { has_cmd systemctl && systemctl --user status freenet.service >/dev/null 2>&1; }; then
         return 0
     fi
     info "Stopping user systemd service..."
+    unit_uid=$(id -u)
     # This also succeeds for a service that is not running.
     stop_status=0
     stop_output=$(systemctl --user stop freenet.service 2>&1) || stop_status=$?
-    if [ "$stop_status" -ne 0 ]; then
-        # Whose systemd runs it: not ours under a sudo that keeps HOME.
-        own_uid=$(id -u)
-        unit_uid=$own_uid
-        if [ "$own_uid" -eq 0 ]; then
-            unit_uid=$(stat -c %u "$UNIT" 2>/dev/null || echo 0)
-        fi
-        user_run="${RUN_USER_DIR}/${unit_uid}"
-        if [ "$stop_status" -eq 5 ] && [ "$unit_uid" -eq "$own_uid" ]; then
-            # Our systemd answered that it has no such service loaded, for
-            # example because the unit file is broken or not where it looks.
-            :
-        # Without that systemd the service does not run either. A directory we
-        # may not look into counts as running.
-        elif [ -e "$user_run/systemd" ] || { [ -d "$user_run" ] && [ ! -x "$user_run" ]; }; then
-            error "Could not stop the Freenet service, so nothing was removed.
+    # Status 5: systemd answered that it has no such service loaded, for example
+    # because the unit file is broken or not where it looks.
+    if [ "$stop_status" -ne 0 ] && [ "$stop_status" -ne 5 ] && user_systemd_may_run "$unit_uid"; then
+        error "Could not stop the Freenet service, so nothing was removed.
        ${stop_output}
        If systemctl could not connect to the bus (as after su or in cron), log in
        as the user with ID ${unit_uid}, for example over SSH, and run this again. Or, as
        that user, first run:
          export XDG_RUNTIME_DIR=/run/user/${unit_uid}"
-        fi
     fi
     systemctl --user disable freenet.service >/dev/null 2>&1 || true
     removed_service="user systemd"
```

---

### Incident Patch 2: `807b0fe4` (2026-12-28)
**Commit Message**: fix(service): as root, doctor and update pick the system-wide unit (#6971)

**File**: `crates/core/src/bin/commands/service/linux.rs` (modified, +81/-3)
```diff
@@ -1123,7 +1123,7 @@ pub(super) fn install_service(system: bool, no_linger: bool) -> Result<()> {
     if system {
         // A system service runs at boot independent of any login session, so
         // lingering does not apply to it; `no_linger` is ignored here.
-        install_system_service()
+        install_system_service(resolve_system_service_account()?)
     } else {
         install_user_service(no_linger)
     }
@@ -1404,7 +1404,13 @@ pub(super) fn resolve_system_service_account() -> Result<(String, u32, u32, std:
         "Could not determine username. Set the USER environment variable \
          or run with sudo or doas (which set SUDO_USER or DOAS_USER).",
     )?;
+    service_account(username)
+}
 
+/// `username` with its `(uid, gid, home_dir)`, unless it is no account a
+/// system-wide service may run as.
+#[cfg(target_os = "linux")]
+fn service_account(username: String) -> Result<(String, u32, u32, std::path::PathBuf)> {
     validate_service_username(&username)?;
 
     // Resolve the service account's (uid, gid, home_dir) up front and fail
@@ -1441,11 +1447,56 @@ pub(super) fn prepare_system_log_dir(
     })
 }
 
+/// Point the service at the current binary, for `freenet service doctor`.
+/// `system_mode` is what [`use_system_mode`] detected, not the `--system` flag.
+///
+/// Unlike `service install --system`, it keeps the account an installed systemd
+/// service runs as: the caller may be another administrator, or root itself.
+#[cfg(target_os = "linux")]
+pub(super) fn retemplate_service(system_mode: bool) -> Result<()> {
+    if !system_mode || runit_host().is_some() || openrc_host().is_some() {
+        // no_linger=false: a recovered headless user install must keep
+        // auto-updating across logout (enabling lingering is idempotent).
+        return install_service(system_mode, false);
+    }
+    if !is_root() {
+        let exe = std::env::current_exe().unwrap_or_else(|_| "freenet".into());
+        anyhow::bail!(
+            "The Freenet service is system-wide, so repairing it needs root. Run:\n  {}",
+            system_service_command(&exe, "doctor")
+        );
+    }
+    let account = match installed_service_username(Path::new(SYSTEM_SERVICE_PATH))? {
+        Some(username) => service_account(username.clone()).with_context(|| {
+            let exe = std::env::current_exe().unwrap_or_else(|_| "freenet".into());
+            format!(
+                "{SYSTEM_SERVICE_PATH} runs Freenet as '{username}', which doctor cannot keep. \
+                 To run it as another user instead, run this as that user:\n  {}",
+                system_service_command(&exe, "install")
+            )
+        })?,
+        None => resolve_system_service_account()?,
+    };
+    install_system_service(account)
+}
+
+/// The `User=` of the unit at `unit_path`, or `None` if there is no unit or it
+/// names no user.
 #[cfg(target_os = "linux")]
-fn install_system_service() -> Result<()> {
+fn installed_service_username(unit_path: &Path) -> Result<Option<String>> {
+    match std::fs::read_to_string(unit_path) {
+        Ok(unit) => Ok(parse_unit_user(&unit).map(str::to_owned)),
+        Err(e) if e.kind() == std::io::ErrorKind::NotFound => Ok(None),
+        Err(e) => Err(e).with_context(|| format!("Failed to read {}", unit_path.display())),
+    }
+}
+
+#[cfg(target_os = "linux")]
+fn install_system_service(
+    (username, uid, gid, home_dir): (String, u32, u32, std::path::PathBuf),
+) -> Result<()> {
     let exe_path = std::env::current_exe().context("Failed to get current executable path")?;
 
-    let (username, uid, gid, home_dir) = resolve_system_service_account()?;
     let log_dir = prepare_system_log_dir(&home_dir, uid, gid)?;
 
     let service_content = generate_system_service_file(&exe_path, &log_dir, &username, &home_dir);
@@ -3424,6 +3475,33 @@ mod tests {
         assert_eq!(lookup_node_account("../root"), None);
     }
 
+    /// Regression: `freenet service doctor` took the account from `SUDO_USER` or
+    /// `USER`, so in a root login it could not repair a system-wide service, and
+    /// under another administrator's sudo it moved the node to their account.
+    #[test]
+    fn installed_service_username_is_the_units_user() {
+        let dir = tempfile::tempdir().unwrap();
+        let unit_path = dir.path().join("freenet.service");
+        assert_eq!(super::installed_service_username(&unit_path).unwrap(), None);
+
+        let unit = super::generate_system_service_file(
+            Path::new("/home/alice/.local/bin/freenet"),
+            Path::new("/home/alice/.local/state/freenet"),
+            "alice",
+            Path::new("/home/alice"),
+        );
+        std::fs::write(&unit_path, unit).unwrap();
+        assert_eq!(
+            super::installed_service_username(&unit_path)
+                .unwrap()
+                .as_deref(),
+            Some("alice")
+        );
+
+        // Not guessed when the unit cannot be read.
+        assert!(
```

**File**: `crates/core/src/bin/commands/service/purge.rs` (modified, +6/-3)
```diff
@@ -1178,11 +1178,11 @@ fn reap_stale_freenet_processes_escalating(log_dir: &Path) -> ReapSummary {
 /// unix reaper, so it compiles on every target.
 pub(super) fn service_doctor(system: bool) -> Result<()> {
     println!("freenet service doctor: recovering service install...");
+    // Every step must act on the same service.
+    #[cfg(target_os = "linux")]
+    let system = super::linux::use_system_mode(system);
 
     // 1. Re-template wrapper/unit to the current binary.
-    //    no_linger=false: preserve the default linger behaviour when
-    //    re-templating a user service so a recovered headless install keeps
-    //    auto-updating across logout (linger enabling is idempotent).
     //    Not for a Mac that runs Freenet.app: installing the agent there would
     //    add a second Freenet competing for the same port at every login.
     #[cfg(target_os = "macos")]
@@ -1191,6 +1191,9 @@ pub(super) fn service_doctor(system: bool) -> Result<()> {
     let app_only = false;
     if !app_only {
         println!("  - Re-templating service wrapper/unit to the current binary...");
+        #[cfg(target_os = "linux")]
+        super::linux::retemplate_service(system)?;
+        #[cfg(not(target_os = "linux"))]
         super::install_service(system, false)?;
     }
 
```

**File**: `crates/core/src/bin/commands/update.rs` (modified, +74/-32)
```diff
@@ -1236,7 +1236,8 @@ impl UpdateCommand {
             if !self.quiet {
                 stderr_line!(
                     "Warning: Failed to update service file: {}. \
-                     Run 'freenet service install' to update manually.",
+                     Run 'freenet service install' (for a system-wide service, \
+                     'sudo freenet service install --system') to update manually.",
                     e
                 );
             }
@@ -2791,9 +2792,9 @@ fn verify_binary(binary_path: &Path, expected_version: Option<&Version>) -> Resu
 }
 
 /// Check if the on-disk systemd unit has drifted from the current
-/// template and rewrite it if so. Locates the user unit first, then the
-/// system unit, and delegates the staleness decision to
-/// `update_service_file` (equality-based since #4287).
+/// template and rewrite it if so. [`refreshes_system_unit`] picks the unit;
+/// `update_service_file_with_euid` decides whether it is stale
+/// (equality-based since #4287).
 #[cfg(target_os = "linux")]
 fn ensure_service_file_updated(binary_path: &Path, quiet: bool) -> Result<()> {
     // SAFETY: `geteuid(2)` is always safe and touches no memory.
@@ -2824,37 +2825,48 @@ fn ensure_service_file_updated_at(
 ) -> Result<()> {
     use std::os::unix::fs::MetadataExt;
 
-    // Try user service first, unless running as root with a preserved non-root
-    // HOME (e.g. `sudo -E freenet update`) where we must not modify another
-    // user's unit file as root.
-    if let Some(service_path) = user_service_path {
-        if let Ok(meta) = fs::symlink_metadata(service_path) {
-            if meta.file_type().is_file() && (euid != 0 || meta.uid() == 0) {
-                return update_service_file_with_euid(
-                    binary_path,
-                    service_path,
-                    false,
-                    quiet,
-                    euid,
-                );
-            }
+    let regular_file = |path: &Path| {
+        fs::symlink_metadata(path)
+            .ok()
+            .filter(|meta| meta.file_type().is_file())
+    };
+    let user_unit_owner = user_service_path
+        .and_then(regular_file)
+        .map(|meta| meta.uid());
+    let has_system_unit = regular_file(system_service_path).is_some();
+
+    match (
+        refreshes_system_unit(euid, user_unit_owner, has_system_unit),
+        user_service_path,
+    ) {
+        (Some(true), _) => {
+            update_service_file_with_euid(binary_path, system_service_path, true, quiet, euid)
         }
-    }
-
-    // Try system service
-    if let Ok(meta) = fs::symlink_metadata(system_service_path) {
-        if meta.file_type().is_file() {
-            return update_service_file_with_euid(
-                binary_path,
-                system_service_path,
-                true,
-                quiet,
-                euid,
-            );
+        (Some(false), Some(path)) => {
+            update_service_file_with_euid(binary_path, path, false, quiet, euid)
         }
+        (Some(false), None) | (None, _) => Ok(()),
     }
+}
 
-    Ok(())
+/// Whether to refresh the system-wide unit (`Some(true)`), the one in the
+/// caller's home (`Some(false)`) or none. As in `service::linux`'s
+/// `system_mode_from`, a user's own unit comes first, but for root the
+/// system-wide one does: `sudo freenet service install` without `--system`
+/// fails and leaves a unit in root's home. Root never touches another user's
+/// unit, which it finds with a preserved HOME (`sudo -E freenet update`).
+#[cfg(target_os = "linux")]
+fn refreshes_system_unit(
+    euid: u32,
+    user_unit_owner: Option<u32>,
+    has_system_unit: bool,
+) -> Option<bool> {
+    match user_unit_owner {
+        Some(_) if euid != 0 => Some(false),
+        _ if has_system_unit => Some(true),
+        Some(0) => Some(false),
+        Some(_) | None => None,
+    }
 }
 
 /// Build the systemd unit text that `freenet` would write *right now*
@@ -3043,9 +3055,14 @@ fn update_service_file_with_euid(
                      template AND from the hash recorded in {}, suggesting it has \
                      been hand-edited. Leaving it alone. To accept the bundled \
                      unit, delete the .service.hash sidecar or reinstall via \
-                     `freenet service install`. (on-disk hash: {})",
+                     `{}`. (on-disk hash: {})",
                     service_path.display(),
                     hash_path.display(),
+                    if system_mode {
+                        "sudo freenet service install --system"
+                    } else {
+                        "freenet service install"
+                    },
                     on_disk_hash,
                 );
             }
@@ -5551,6 +5568,31 @@ done
         );
     }
 
+    /// Regression: as root, a unit that a failed `sudo freenet service install`
+    /// left in root's home was refreshed instead of the system-wide one.
+    #[cfg(target_os = "l
```

**File**: `scripts/service-commands-systemd-e2e.sh` (modified, +75/-1)
```diff
@@ -98,7 +98,7 @@ cli_ok() {
 # As sudo would run it for the user, who in `user` mode may not use sudo.
 with_sudo() {
     rc=0
-    out=$(env -i HOME=/root USER=root SUDO_USER="$E2E_USER" PATH=/usr/sbin:/usr/bin:/sbin:/bin \
+    out=$(env -i HOME=/root USER=root SUDO_USER="${SUDO_USER_NAME:-$E2E_USER}" PATH=/usr/sbin:/usr/bin:/sbin:/bin \
         "$BIN" "$@" 2>&1 </dev/null) || rc=$?
     printf '# freenet %s\n%s\n(exit %s)\n' "$*" "$out" "$rc"
 }
@@ -217,6 +217,80 @@ cli service status
 cli_ok service start
 must_serve "after service start"
 
+if [ "$MODE" = system ]; then
+    log "as root, service doctor and update act on the system-wide service (backlog #1010)"
+    # `sudo freenet service install` without --system fails and leaves this.
+    root_unit=/root/.config/systemd/user/freenet.service
+    root_wants=/root/.config/systemd/user/default.target.wants/freenet.service
+    install -D -m 0644 "$UNIT" "$root_unit"
+    cp "$UNIT" /root/unit.expected
+    # An older template, as Freenet wrote it: the hash beside it matches.
+    make_stale() {
+        printf '# e2e: older template\n' >>"$UNIT"
+        sha256sum "$UNIT" | cut -d' ' -f1 >"${UNIT%.service}.service.hash"
+        systemctl daemon-reload
+    }
+    must_be_refreshed() { # $1: what was done
+        cmp "$UNIT" /root/unit.expected || fail "$1 did not refresh $UNIT, or changed more than it should"
+        cmp "$root_unit" /root/unit.expected || fail "$1 rewrote the unit in root's home"
+        if [ -L "$root_wants" ]; then fail "$1 enabled a service for root"; fi
+        ok "$1 refreshed the system-wide unit only"
+    }
+    doctored() { # $1: how it ran; $old: the node before
+        [ "$rc" -eq 0 ] || fail "service doctor $1 exited $rc"
+        must_be_refreshed "service doctor $1"
+        must_serve "after service doctor $1"
+        [ "$(pids)" != "$old" ] || fail "service doctor $1 did not restart the node (pid $old)"
+    }
+
+    make_stale
+    old=$(pids)
+    cli service doctor
+    doctored "with sudo"
+
+    # The service must keep its user, not move to the administrator's account.
+    useradd -m "$E2E_USER-admin"
+    make_stale
+    old=$(pids)
+    systemctl reset-failed freenet 2>/dev/null || true
+    SUDO_USER_NAME="$E2E_USER-admin" with_sudo service doctor
+    doctored "with another administrator's sudo"
+    userdel -r "$E2E_USER-admin" 2>/dev/null
+
+    # Where root has a systemd of its own, and nothing names the service's user.
+    loginctl enable-linger root
+    wait_for 30 test -S /run/user/0/bus || fail "root's systemd did not start"
+    make_stale
+    old=$(pids)
+    systemctl reset-failed freenet 2>/dev/null || true
+    rc=0
+    out=$(env -i HOME=/root USER=root LOGNAME=root XDG_RUNTIME_DIR=/run/user/0 \
+        PATH=/usr/sbin:/usr/bin:/sbin:/bin "$BIN" service doctor 2>&1 </dev/null) || rc=$?
+    printf 'root# freenet service doctor\n%s\n(exit %s)\n' "$out" "$rc"
+    doctored "in a root login"
+    loginctl disable-linger root
+
+    # Without root it must not set up a second service for the user instead.
+    old=$(pids)
+    rc=0
+    out=$(as_user "$BIN" service doctor 2>&1 </dev/null) || rc=$?
+    printf '$ freenet service doctor\n%s\n(exit %s)\n' "$out" "$rc"
+    [ "$rc" -ne 0 ] || fail "service doctor without root claims success"
+    grep -qF "sudo $BIN service doctor --system" <<<"$out" || fail "service doctor does not say that it needs root"
+    [ ! -e "$E2E_HOME/.config/systemd/user/freenet.service" ] || fail "service doctor installed a user service"
+    [ "$(pids)" = "$old" ] || fail "service doctor without root disturbed the node"
+
+    # Downloads a release and puts it in place of the binary under test, which
+    # refreshes the unit after that.
+    make_stale
+    cli_ok update --force
+    must_be_refreshed "update"
+    rm "$root_unit" /root/unit.expected
+    put_binary_under_test
+    cli_ok service restart
+    must_serve "after service doctor and update"
+fi
+
 if [ "$MODE" = user ]; then
     log "disable, restart while disabled, enable"
     parked_lines() { cat "$LOGS"/*.log 2>/dev/null | grep -cF 'daemon is DISABLED' || true; }
```

---

### Incident Patch 3: `991e9c08` (2026-12-28)
**Commit Message**: fix(broadcast): let contracts in debt use idle upload capacity (#6970)

**File**: `.claude/rules/operations.md` (modified, +5/-2)
```diff
@@ -852,7 +852,8 @@ WHEN adding a way for a broadcast leg, fan-out or heal to end:
     count `sent_full` / `sent_delta` but no `wire_stream` or stream fate, since
     its `send_stream` gives no completion signal; it has no queue, so it never
     counts `skip_superseded` or `skip_evicted`; and it does not enforce the
-    per-contract byte budget (#5057), so it never counts `budget_deferred`.
+    per-contract byte budget (#5057), so it never counts `budget_deferred` or
+    `budget_idle_send`.
   → A stream's fate goes through `record_propagation_stream_fate` (or
     `PropagationSink::record_stream_fate`), which maps the completion signal
     to its `wire_stream_*` event.
@@ -868,7 +869,9 @@ state); `sent_delta` / `sent_full` (handed to the bridge); the skips
 (logged alongside `skip_pre_enqueue_converged` on `summary_broadcast_filter` and
 per-contract `summary_contract_broadcast_filter` lines when non-zero);
 `budget_deferred` (first deferral of a #5057 per-contract byte
-budget pacing episode, logged on its own `summary_budget` line when non-zero);
+budget pacing episode) and `budget_idle_send` (a leg of a contract in debt sent
+on idle upload capacity, #6854), logged together on the `summary_budget` line
+when either is non-zero;
 `send_failed`; transport `wire_short` (one packet),
 `wire_stream` and its fate `wire_stream_delivered` / `_failed` /
 `_egress_abandoned`, `wire_unobserved` (QUIC path), `wire_send_failed`;
```

**File**: `crates/core/src/node/network_bridge/broadcast_budget.rs` (modified, +579/-13)
```diff
@@ -38,6 +38,15 @@
 //!   never touches the main bucket, so large legs are paced exactly as before.
 //!   Without it, a tombstone queued behind one 5 MB leg on a 100 KB/s relay
 //!   waited out the whole debt, about 20 minutes.
+//! - Idle share (#6854): while no other queued leg may be sent and the node has
+//!   recently sent less than half its upload cap, ONE leg at a time of a
+//!   contract in debt may still go, against a single node-wide allowance that
+//!   refills at [`IDLE_UPLINK_SHARE`] of the cap. Contracts take turns. Without
+//!   it a relay with an idle uplink sat on a 5 MB leg for about 20 minutes.
+//!   The allowance is shared, so creating contracts does not enlarge it. A leg
+//!   to a slow reader stops counting as the one in progress after
+//!   `STREAM_PERMIT_HOLD`, so such legs can overlap; the allowance still bounds
+//!   their bytes. See [`IdleShare`].
 //! - When a contract has spent over half its burst (`tokens < burst / 2`) or
 //!   when admitting another leg could overshoot remaining tokens based on its
 //!   queued `state_size`, at most one un-debited leg probes at a time so a
@@ -93,7 +102,8 @@ pub(crate) const CONTRACT_BUDGET_FLOOR_BYTES_PER_SEC: f64 = 4.0 * 1024.0;
 /// Sustained per-contract rate on a node WITHOUT an upload cap, and the
 /// ceiling for a capped one: 32 KiB/s (~2.8 GB/day per contract per node).
 /// Applying it to capped nodes too means that setting a cap never gives a
-/// contract more than an uncapped node would.
+/// contract a higher rate of its own than an uncapped node would. (The idle
+/// share, [`IDLE_UPLINK_SHARE`], does grow with the cap.)
 ///
 /// "Without an upload cap" means no total cap: gateways, hosted-mode servers,
 /// `total-bandwidth-limit = 0`, and a peer that set only the per-connection
@@ -195,6 +205,35 @@ pub(crate) const SMALL_LEG_BURST_BYTES: f64 = 64.0 * 1024.0;
 /// from the overflow bucket to its own bucket can use both allowances once.
 pub(crate) const SMALL_LEG_RATE_BYTES_PER_SEC: f64 = 512.0;
 
+/// Share of the node's upload cap at which the idle share (#6854) refills, and
+/// the recent sending rate, as a share of the cap, below which the uplink
+/// counts as idle. One number for both, so the idle share plus the traffic it
+/// yields to fit in the cap.
+///
+/// This is what contracts already over their own budget can add, all together,
+/// by updating without pause: about 43 GB a day on a default 1 MB/s peer. The
+/// operator chooses the cap, so a peer with a larger one lends more.
+///
+/// Besides bytes, an idle leg occupies one of the large lane's two permits for
+/// up to `STREAM_PERMIT_HOLD`, so large legs of contracts within their budget
+/// that arrive meanwhile share the other. Turns are per leg, not per byte: a
+/// contract may wait for a maximum-size leg of each other contract in debt.
+pub(crate) const IDLE_UPLINK_SHARE: f64 = 0.5;
+
+/// Upload cap assumed for the idle share on a node without a total cap: the
+/// default peer cap. Such a node's real uplink is unknown, so it lends what a
+/// default peer lends and no more.
+const UNCAPPED_IDLE_BASIS_BYTES_PER_SEC: usize = crate::config::DEFAULT_PEER_TOTAL_BANDWIDTH_LIMIT;
+
+/// Shortest interval over which the sending rate is measured to decide whether
+/// the uplink is idle.
+const UPLINK_WINDOW: Duration = Duration::from_secs(2);
+
+/// A measurement that began longer ago than this is discarded: averaged over a
+/// long gap, a burst that is still running would look idle. Longer than
+/// [`MAX_WAKE_POLL_INTERVAL`], so a waiting lane's own polling completes one.
+const UPLINK_WINDOW_MAX: Duration = Duration::from_secs(10);
+
 /// Cap on the sleep duration returned to `drain_lane` for a paced contract.
 /// Ensures that raising or clearing the node's live upload cap in the
 /// dashboard takes effect within a few seconds without cross-module notify
@@ -241,6 +280,10 @@ struct ContractBucket {
     /// from being pruned while a leg is outstanding.
     fast_in_flight: u32,
     paced: bool,
+    /// [`BroadcastBudget::idle_turn`] when this contract last used the idle
+    /// share, or when the bucket was created. The lowest goes next, so a new
+    /// contract queues behind those already waiting.
+    last_idle_turn: u64,
     /// Set when a sibling leg was parked on `InFlightSerialized` (`wake_in: None`).
     /// Cleared and signaled on the next `finish_claim` regardless of whether
     /// tokens stay positive or go negative, so parked lanes transition promptly
@@ -259,6 +302,7 @@ impl ContractBucket {
             small_tokens: SMALL_LEG_BURST_BYTES,
             fast_in_flight: 0,
             paced: false,
+            last_idle_turn: 0,
             has_serialized_waiter: false,
         }
     }
@@ -316,14 +360,29 @@ impl ContractBucket {
         estimated_bytes: usize,
     ) -> BudgetCheck {
         self.refill(now, rate_bps, burst);
+        let check = self.verdict(rate_bps, burst, estimated_bytes);
+        match check 
```

**File**: `crates/core/src/node/network_bridge/broadcast_queue.rs` (modified, +542/-18)
```diff
@@ -233,6 +233,9 @@ pub(super) struct SendLanePermit {
     /// one-off, and only on an already-broken node. See
     /// [`Self::large_pool_closed`].)
     permit: Option<tokio::sync::OwnedSemaphorePermit>,
+    /// The node's one idle slot, for a send admitted on the idle share
+    /// (#6854). Kept while the send is parked, released with `self`.
+    idle_slot: Option<super::broadcast_budget::IdleSlot>,
     /// Which pool `permit` came from.
     lane: QueuedPayloadClass,
     /// The small-payload pool, for restoring a small-lane permit after an
@@ -311,6 +314,7 @@ impl SendLanePermit {
             small_pool,
             large_pool,
             upgrade_slots,
+            idle_slot: None,
         }
     }
 
@@ -914,7 +918,7 @@ mod queue {
     use crate::ring::{PeerKey, PeerKeyLocation};
 
     use super::super::broadcast_budget::{
-        BroadcastBudget, BudgetCheck, BudgetDecision, SMALL_LEG_BYTES,
+        BroadcastBudget, BudgetCheck, BudgetDecision, IdleCandidacy, IdleCheck, SMALL_LEG_BYTES,
     };
     use super::super::broadcast_spacing::BroadcastSpacing;
     use super::super::p2p_protoc::P2pBridge;
@@ -1051,13 +1055,26 @@ mod queue {
         /// shortest remaining spacing or budget wait among them; `None` means
         /// every blocked entry waits on an in-flight send, whose completion
         /// wakes the lane.
+        ///
+        /// `in_debt` is set if a contract's byte budget held any of them back,
+        /// so [`QueueState::pop_idle`] may find one to send.
         Blocked {
             wake_in: Option<std::time::Duration>,
             newly_paced: Vec<ContractInstanceId>,
+            in_debt: bool,
         },
         Empty,
     }
 
+    /// What [`QueueState::pop_idle`] found for a lane.
+    enum PopIdle {
+        Ready(Box<BroadcastEntry>),
+        /// `wake_in` is when the idle share may open, if a timer can tell.
+        NotNow {
+            wake_in: Option<std::time::Duration>,
+        },
+    }
+
     /// A pending broadcast entry in the queue.
     struct BroadcastEntry {
         key: ContractKey,
@@ -1296,6 +1313,7 @@ mod queue {
             let mut wake_in: Option<std::time::Duration> = None;
             let mut ready: Option<u64> = None;
             let mut newly_paced = Vec::new();
+            let mut in_debt = false;
             // Maps a budget-blocked contract to the minimum `state_size` known
             // to be blocked during this scan, so entries of that contract at
             // least that size are skipped without re-hitting DashMap. A
@@ -1339,6 +1357,7 @@ mod queue {
                         newly_paced: first_in_episode,
                     } => {
                         blocked = true;
+                        in_debt = true;
                         wake_in = Some(wake_in.map_or(wait, |w| w.min(wait)));
                         if first_in_episode {
                             newly_paced.push(*key.0.id());
@@ -1382,11 +1401,21 @@ mod queue {
                     PopReady::Blocked {
                         wake_in,
                         newly_paced,
+                        in_debt,
                     }
                 } else {
                     PopReady::Empty
                 };
             };
+            PopReady::Ready {
+                entry: Box::new(self.take(lane, seq, now)),
+                newly_paced,
+            }
+        }
+
+        /// Remove the entry queued in `lane` under `seq`, which the caller
+        /// just read from that lane's order map.
+        fn take(&mut self, lane: QueuedPayloadClass, seq: u64, now: Instant) -> BroadcastEntry {
             let key = self
                 .order_mut(lane)
                 .remove(&seq)
@@ -1399,9 +1428,74 @@ mod queue {
             if matches!(lane, QueuedPayloadClass::Small) {
                 self.set_small_queued(self.small_queued.saturating_sub(1), now);
             }
-            PopReady::Ready {
-                entry: Box::new(entry),
-                newly_paced,
+            entry
+        }
+
+        /// Pop an entry of `lane` whose contract is in debt, to be sent on the
+        /// node's idle share (#6854). Called after [`Self::pop_ready`] found
+        /// nothing in `lane`.
+        ///
+        /// Yields to any entry of EITHER lane that may be sent within its own
+        /// contract's budget. Otherwise the turn goes to the contract that
+        /// used the idle share least recently, oldest entry first, over both
+        /// lanes: if that entry is in the other lane, that lane's drain takes
+        /// it at its next poll. `has_permit` says whether a lane could start a
+        /// send now; a lane that could not does not hold the turn, so the
+        /// drain does not wait for a permit with an idle entry in hand (unless
+        /// a parked send takes the last one just then).
+        fn pop_idle(
+            &mut self,
+            lane: QueuedPayloadClass,
+            now: Instant,
+            spacing: &Bro
```

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +3/-1)
```diff
@@ -267,6 +267,7 @@ pub(crate) struct OpManager {
     /// Per-contract outbound broadcast byte budget (#5057). Bounds what any
     /// single contract can push onto the wire regardless of subscriber count,
     /// deferring and coalescing pending legs while a contract is in debt.
+    /// Contracts in debt also share one allowance of idle upload (#6854).
     pub broadcast_budget: Arc<crate::node::network_bridge::broadcast_budget::BroadcastBudget>,
     /// Verify-soon checks of this node's own originated UPDATEs (#6143),
     /// driven by `verify_soon::run_verify_soon`.
@@ -1094,7 +1095,8 @@ impl OpManager {
             broadcast_budget: Arc::new(
                 crate::node::network_bridge::broadcast_budget::BroadcastBudget::new(Arc::new(
                     InstantTimeSrc::new(),
-                )),
+                ))
+                .with_idle_share(|| crate::transport::TRANSPORT_METRICS.cumulative_bytes_sent()),
             ),
             update_propagation_stats,
             pending_broadcasts: Arc::new(
```

**File**: `crates/core/src/operations/update/propagation_stats.rs` (modified, +11/-3)
```diff
@@ -111,7 +111,7 @@ const MAX_TRACKED_CONTRACTS: usize = 4096;
 /// Upper bound on `size_of::<ContractCounters>()` and
 /// `size_of::<ContractSummary>()`, for the memory estimate above.
 #[cfg(test)]
-const MAX_COUNTERS_SIZE: usize = 464;
+const MAX_COUNTERS_SIZE: usize = 472;
 
 /// One countable thing that happened to an UPDATE's propagation for a
 /// contract, other than the fan-out target resolution `record_broadcast`
@@ -282,12 +282,15 @@ pub(crate) enum PropagationEvent {
     /// byte-identical to the fetched payload, and had no local or downstream
     /// subscribers (`!ring.contract_in_use`).
     SuppressedFreshInstallBroadcast,
+    /// A leg of a contract in debt to its #5057 byte budget was sent anyway,
+    /// on the node's idle upload capacity (#6854).
+    BudgetIdleSend,
 }
 
 impl PropagationEvent {
     /// Every event, in reporting order. Kept in lockstep with
     /// [`Self::index`] by `propagation_events_are_densely_indexed`.
-    pub(crate) const ALL: [PropagationEvent; 49] = [
+    pub(crate) const ALL: [PropagationEvent; 50] = [
         PropagationEvent::ClientOriginated,
         PropagationEvent::SentDelta,
         PropagationEvent::SentFull,
@@ -337,6 +340,7 @@ impl PropagationEvent {
         PropagationEvent::BudgetDeferred,
         PropagationEvent::SkipPreEnqueueConverged,
         PropagationEvent::SuppressedFreshInstallBroadcast,
+        PropagationEvent::BudgetIdleSend,
     ];
 
     pub(crate) const COUNT: usize = Self::ALL.len();
@@ -392,6 +396,7 @@ impl PropagationEvent {
             PropagationEvent::BudgetDeferred => 46,
             PropagationEvent::SkipPreEnqueueConverged => 47,
             PropagationEvent::SuppressedFreshInstallBroadcast => 48,
+            PropagationEvent::BudgetIdleSend => 49,
         }
     }
 
@@ -477,6 +482,7 @@ impl PropagationEvent {
             PropagationEvent::SuppressedFreshInstallBroadcast => {
                 "suppressed_fresh_install_broadcast"
             }
+            PropagationEvent::BudgetIdleSend => "budget_idle_send",
         }
     }
 }
@@ -1029,9 +1035,11 @@ impl UpdatePropagationStats {
         }
 
         let budget_deferred = e.get(PropagationEvent::BudgetDeferred);
-        if budget_deferred > 0 {
+        let budget_idle_send = e.get(PropagationEvent::BudgetIdleSend);
+        if budget_deferred > 0 || budget_idle_send > 0 {
             tracing::info!(
                 budget_deferred,
+                budget_idle_send,
                 window_s = SUMMARY_WINDOW.as_secs(),
                 phase = "summary_budget",
                 "update_propagation_summary budget"
```

**File**: `crates/core/src/ring/futile_repair.rs` (modified, +2/-1)
```diff
@@ -35,7 +35,8 @@
 //!   may hold it for a long time: once a contract has spent its byte-budget
 //!   burst (#5057) it gets one full-state leg every `state_size / rate`
 //!   (about 5 minutes for a 5.5 MB state at a default peer's 20,000 B/s,
-//!   about 23 minutes at the 4 KiB/s floor), a newer
+//!   about 23 minutes at the 4 KiB/s floor; sooner while the uplink is idle
+//!   and it is the contract's turn, #6854), a newer
 //!   heal for the same edge replaces the queued one in place, and a streamed
 //!   leg can still fail in transit. So an attempt is only judged once a leg
 //!   carrying our state has been DELIVERED to that peer
```

#### Recent Merged Pull Requests:
- **PR #6972** (2026-12-28): fix(service): refuse a root uninstall with another user's HOME (@sanity)
- **PR #6971** (2026-12-28): fix(service): as root, doctor and update pick the system-wide unit (@sanity)
- **PR #6970** (2026-12-28): fix(broadcast): let contracts in debt use idle upload capacity (@sanity)
- **PR #6969** (2026-12-27): fix(service): refuse a sudo uninstall that misses the user's service (@sanity)
- **PR #6968** (2026-12-27): fix(docker): document Kubernetes, name limits, and fix the healthcheck (@sanity)
- **PR #6967** (2026-12-27): fix(service): delete nothing when uninstall cannot stop Freenet (@sanity)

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

## X. service): refuse a root uninstall with another user's HOME

**RULE**:
When implementing operations in `crates/core/src/bin/commands/service/linux.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f104c1df`: service): refuse a root uninstall with another user's HOME. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/bin/commands/service/linux.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        .map(|h| user_unit(&h).exists())
/// The systemd unit of the per-user service of the user with this home.
#[cfg(target_os = "linux")]
fn user_unit(home: &Path) -> std::path::PathBuf {
    home.join(".config/systemd/user/freenet.service")
}

        user_unit(&dirs::home_dir().context("Failed to get home directory")?)
    if !system_mode && home_of_another_user().is_some() {
        // `systemctl --user` would reach root's own service instead.
        // `refuse_another_users_home` has checked that this one is not running.
        return remove_unit_file(&service_path);
    }
/// Returns false if there is no such file.
#[cfg(target_os = "linux")]
fn remove_unit_file(service_path: &Path) -> Result<bool> {
    if !service_path.exists() {
        return Ok(false);
    }
    std::fs::remove_file(service_path).context("Failed to remove service file")?;
    Ok(true)
}

        // systemd answered that it runs no such service, for example because
        // the unit file is broken or not where it looks.
        let not_loaded = stop == Some(SYSTEMCTL_NOT_LOADED);
        if !not_loaded && systemd_may_run(run_dir, system_mode, euid) {
            anyhow::bail!(cannot_stop_message(sy
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        .map(|h| h.join(".config/systemd/user/freenet.service").exists())
        dirs::home_dir()
            .context("Failed to get home directory")?
            .join(".config/systemd/user/freenet.service")
    use std::os::unix::fs::MetadataExt;

        // Whose systemd runs the service: not the caller's under a sudo that
        // keeps HOME.
        let owner = if euid == 0 {
            std::fs::symlink_metadata(service_path)
                .context("Failed to read the owner of the service file")?
                .uid()
        } else {
            euid
        };
        // The right systemd answered that it runs no such service, for example
        // because the unit file is broken or not where it looks.
        let not_loaded = stop == Some(SYSTEMCTL_NOT_LOADED) && (system_mode || owner == euid);
        if !not_loaded && systemd_may_run(run_dir, system_mode, owner) {
            anyhow::bail!(cannot_stop_message(system_mode, owner, euid));
    std::fs::remove_file(service_path).context("Failed to remove service file")?;
    Ok(true)
fn cannot_stop_message(system_mode: bool, owner: u32, euid: u32) -> String {
    } else if owner != euid {
        format!(
           
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f104c1df` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

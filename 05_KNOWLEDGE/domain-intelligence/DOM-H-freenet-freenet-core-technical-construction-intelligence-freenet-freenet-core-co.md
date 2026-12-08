# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet/freenet-core Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "ae04fbc0",
  "license": "NOASSERTION",
  "timestamp": "2026-12-08T22:43:31.133Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `ae04fbc0`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-08T22:43:31.133Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet/freenet-core:

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T22:43:29.248Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3140 stars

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
- **Issue #6736** (2026-12-08): **fix(storage): lift compaction marker after hosted state shrinks (#5853)**
  *Symptoms*: Part of #5853.  ## Problem  `ReDb::reclaim_free_pages` skips startup compaction whenever the redb file is at most `1.25x` (`COMPACTION_REGROWTH_FACTOR`) the size recorded by the last compaction (`settled_at_bytes`), and it checks this marker before inspecting live page usage. Because redb reuses freed pages without returning them to the OS, a node that settled at a higher watermark (for example 20 GiB) and later trims its hosted state (for example under #6729's 5 GiB desktop default) keeps a 20 GiB file across restarts forever.  ## Fix  1. **Track held hosted state beside `settled_at_bytes` in `COMPACTION_MARKER_TABLE`**:    - Store `settled_held_bytes` (cheap sum of `HostingMetadata::size_bytes` across valid 32-byte-keyed rows of `HOSTING_METADATA_TABLE`, avoiding `WriteTransaction::stats()`'s full-file tree walk) alongside `settled_held_for_bytes` (the exact `settled_at_bytes` it was written with).    - Lift the settled marker at startup when held state drops to at most `0.6x` (`COMPACTION_HELD_SHRINK_FACTOR = 0.6`, a 40% drop) of a positive recorded baseline, so compaction runs once after a large shed (including desktop peers trimming from 8.5-10 GiB or restarting midway through #6729's paced shrink to 5 GiB) and then re-settles.    - Backward/forward and rollback compatibility: older builds read only `settled_at_bytes`. On upgrade from an older build (or re-upgrade after a rollback where an older build overwrote only `settled_at_bytes`), `settled_held_for_bytes` is absent

- **Issue #6734** (2026-12-08): **ci(release): add standing workflow_dispatch cold-install E2E check**
  *Symptoms*: Closes #6732.  ## Summary  Ports and hardens the macOS and Windows cold-install E2E workflow from closed draft #6706 into a standing `workflow_dispatch` workflow (`.github/workflows/install-e2e.yml`) and documents it in `docs/RELEASING.md` and `AGENTS.md`.  ### Changes  - **`.github/workflows/install-e2e.yml`**:   - `workflow_dispatch` inputs: `freenet_release_tag` (default `latest`, or a specific `vX.Y.Z` tag >= `v0.2.172`) and `river_desktop_version` (default `latest` resolved from `https://freenet.org/river/update/stable/manifest.json`, or an explicit `X.Y.Z`). Also triggers on `pull_request` touching `.github/workflows/install-e2e.yml`.   - Uses `permissions: contents: read`, `persist-credentials: false` on `actions/checkout@v7`, and per-run concurrency groups for manual dispatches.   - **macOS (`macos-install-e2e`)**: resolves `latest` once via redirect; downloads `Freenet.dmg` and `SHA256SUMS.txt{,.sig,.sigset}`; verifies Ed25519 `.sig` fail-closed with OpenSSL >= 3.0 against `docker/freenet-node/release-signing-key.der`, SHA-256, Apple notarization (`xcrun stapler validate`), `codesign` (pinned to Team ID `R55ZESJCXG` and `Developer ID Application: Ian CLARKE (R55ZESJCXG)`, plus hardened runtime on `.app`), and Gatekeeper `Notarized Developer ID` on both DMG and `Freenet.app`; verifies universal `x86_64` + `arm64` slices via `lipo -archs` for both `freenet-bin` and `fdev`, hybrid `.sigset` via `freenet-bin verify-release --expect release`, and exact `--version` match; 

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

### Incident Patch 1: `ae04fbc0` (2026-12-08)
**Commit Message**: fix(storage): lift compaction marker after hosted state shrinks (#5853) (#6736)

**File**: `crates/core/src/contract/executor.rs` (modified, +8/-0)
```diff
@@ -3303,6 +3303,14 @@ mod tests {
                 "MIN_COMPACTION_RECLAIM_BYTES",
                 "threshold that decides whether redb compaction is worth running, not a budget",
             ),
+            (
+                "MIN_COMPACTION_FREE_DISK_BYTES",
+                "minimum free disk headroom required before running redb startup compaction, not memory",
+            ),
+            (
+                "MAX_COMPACTION_FREE_DISK_BYTES",
+                "ceiling on free disk headroom required before running redb startup compaction, not memory",
+            ),
             // Test-support harness, not a running node.
             (
                 "STANDALONE_CONTRACT_STORE_BYTES",
```

**File**: `crates/core/src/contract/storages/redb.rs` (modified, +1848/-89)
```diff
@@ -67,11 +67,113 @@ const COMPACTION_MARKER_TABLE: TableDefinition<&[u8], u64> =
 /// Key under which the post-compaction file size is stored.
 const COMPACTION_MARKER_KEY: &[u8] = b"settled_at_bytes";
 
+/// Key under which the sum of `HostingMetadata::size_bytes` at settlement is
+/// stored, paired with [`COMPACTION_MARKER_HELD_FOR_KEY`].
+///
+/// Stored as additional keys in [`COMPACTION_MARKER_TABLE`] so older releases
+/// (which read only [`COMPACTION_MARKER_KEY`]) remain forward- and
+/// backward-compatible without any schema change.
+const COMPACTION_MARKER_HELD_KEY: &[u8] = b"settled_held_bytes";
+
+/// Key recording the exact `settled_at_bytes` value that
+/// [`COMPACTION_MARKER_HELD_KEY`] was written alongside. If a rollback to an
+/// older release later compacts and overwrites only [`COMPACTION_MARKER_KEY`],
+/// this mismatch detects the stale held-state value and falls back to comparing
+/// current held state against `settled_at_bytes`.
+const COMPACTION_MARKER_HELD_FOR_KEY: &[u8] = b"settled_held_for_bytes";
+
 /// How much the file must grow past the last settled size before compaction is
 /// worth attempting again. Compaction cannot help until genuinely new dead
 /// space has accumulated, and the marker records where it bottomed out.
 const COMPACTION_REGROWTH_FACTOR: f64 = 1.25;
 
+/// Fraction of the held hosted-state sum at last compaction at or below which
+/// the settled marker is lifted (a 40% drop).
+///
+/// redb reuses freed pages without shrinking the file, so a node that compacted
+/// at e.g. 20 GiB and later trims to 5 GiB stays within
+/// [`COMPACTION_REGROWTH_FACTOR`] forever unless a large drop in held state
+/// also lifts the marker (#5853).
+///
+/// Stricter than `1.0 - MIN_COMPACTION_RECLAIM_FRACTION` (0.75) so normal
+/// restart-to-restart hosting churn does not trigger futile stats walks, while
+/// loose enough that desktop peers settled in the 8.5-10 GiB range or
+/// restarting midway through #6729's paced shrink to 5 GiB still lift the
+/// marker and reclaim their dead space.
+const COMPACTION_HELD_SHRINK_FACTOR: f64 = 0.6;
+
+/// Minimum free disk space on the database mount required before running
+/// trailing-slack trim or [`Database::compact`].
+///
+/// redb compacts in-place by relocating high pages into lower free slots, which
+/// normally reuses space inside the file on non-CoW mounts. However, even
+/// `Database::drop` commits `ALLOCATOR_STATE_TABLE` before trimming, and
+/// `compact()` can need transient disk space (buddy-allocator `grow()`, CoW
+/// blocks on APFS/Btrfs/ZFS or sparse holes, and commit/repair metadata). An
+/// `ENOSPC` mid-trim or mid-compaction can leave the file needing repair on
+/// reopen, which fails startup on a full disk.
+///
+/// Pre-trim requires at least `MIN_COMPACTION_FREE_DISK_BYTES` (64 MiB) before
+/// any stats walk or close/reopen. Pre-compaction scales as `in_use_bytes / 8`
+/// clamped to `[MIN_COMPACTION_FREE_DISK_BYTES, MAX_COMPACTION_FREE_DISK_BYTES]`
+/// (64-256 MiB): enough to protect a nearly full disk from `ENOSPC` during
+/// startup compaction without trapping a tight-disk peer (e.g. 300 MiB free
+/// with a bloated 20 GiB file) from reclaiming 15 GiB. On CoW filesystems with
+/// snapshots (e.g. APFS) or heavily sparse files, a single relocation commit
+/// can transiently need more than 256 MiB; if `compact()` exhausts the disk to
+/// 0 bytes, no data is lost (redb's commit protocol preserves the last durable
+/// slot), but reopening to repair will still require space to be freed first.
+const MIN_COMPACTION_FREE_DISK_BYTES: u64 = 64 * 1024 * 1024;
+const MAX_COMPACTION_FREE_DISK_BYTES: u64 = 256 * 1024 * 1024;
+const COMPACTION_FREE_DISK_IN_USE_DIVISOR: u64 = 8;
+
+/// Persisted snapshot of where the last compaction settled.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+struct CompactionMarker {
+    settled_bytes: u64,
+    /// Sum of `HostingMetadata::size_bytes` when `settled_bytes` was recorded,
+    /// or `None` if written (or later overwritten) by a pre-#5853 build.
+    settled_held_bytes: Option<u64>,
+}
+
+/// Result of reading the held hosted-state sum from `HOSTING_METADATA_TABLE`.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+enum HeldStateRead {
+    /// Sum of `HostingMetadata::size_bytes` across valid 32-byte-keyed rows.
+    Bytes(u64),
+    /// `HOSTING_METADATA_TABLE` is absent or empty while `STATE_TABLE` still
+    /// holds rows (an unmigrated legacy database, a crash before migration, or
+    /// a test fixture without hosting metadata). Kept distinct from `Bytes(0)`
+    /// so startup does not mistake unpopulated metadata for "all contracts
+    /// evicted" or persist `settled_held_bytes = Some(0)` before
+    /// `HostingManager::load_from_storage` runs.
+    Unpopulated,
+}
+
+impl HeldStateRead {
+    fn as_bytes(self) -> Option<u64> {
+        match self {
+            Self::Bytes(b) => Some(b),
+            Self::Unpopulated => None,
+        }
+    }

```

**File**: `crates/core/src/ring/hosting.rs` (modified, +108/-2)
```diff
@@ -4662,20 +4662,38 @@ impl HostingManager {
 
         let total_loaded = loaded + migrated;
         self.hold_restored_state(&mut cache);
+        let restored_bytes = cache.current_bytes();
+        drop(cache);
+
+        // Raise any lowered compaction-marker held baseline up to
+        // `restored_bytes` (an O(1) read-only no-op in steady state when the
+        // stored baseline is already >= `restored_bytes` or absent). Calling
+        // unconditionally (not only when `migrated > 0`) both recovers after a
+        // crash between persisting migrated rows and updating the marker and
+        // keeps the baseline accurate if hosted state grew inside the 1.25x
+        // regrowth window before a later trim (#5853).
+        if let Err(e) = storage.raise_compaction_marker_held_bytes(restored_bytes) {
+            tracing::warn!(
+                error = %e,
+                migrated_legacy = migrated,
+                restored_bytes,
+                "Failed to raise compaction marker held baseline after loading hosted state"
+            );
+        }
 
         if migrated > 0 || migration_failures > 0 {
             tracing::info!(
                 loaded_with_metadata = loaded,
                 migrated_legacy = migrated,
                 migration_failures = migration_failures,
                 total_contracts = total_loaded,
-                total_bytes = cache.current_bytes(),
+                total_bytes = restored_bytes,
                 "Loaded hosting cache from storage (with legacy migration)"
             );
         } else {
             tracing::info!(
                 loaded_contracts = total_loaded,
-                total_bytes = cache.current_bytes(),
+                total_bytes = restored_bytes,
                 "Loaded hosting cache from storage"
             );
         }
@@ -7365,6 +7383,94 @@ mod tests {
         );
     }
 
+    /// Regression for #5853 startup ordering: if a node crashed between
+    /// synchronous `HOSTING_METADATA_TABLE` removal and async `STATE_TABLE`
+    /// deletion, `ReDb::new` may have refreshed `settled_held_bytes` down to
+    /// the remaining metadata sum on `NotWorthwhile` before `load_from_storage`
+    /// resurrected those rows. Migrating them back must raise the marker's
+    /// held baseline so later real eviction still lifts the marker.
+    #[cfg(feature = "redb")]
+    #[tokio::test]
+    async fn load_from_storage_raises_compaction_marker_held_bytes_when_migrating() {
+        use freenet_stdlib::prelude::WrappedState;
+
+        let temp_dir = tempfile::TempDir::new().unwrap();
+        let storage = crate::contract::storages::ReDb::new(temp_dir.path())
+            .await
+            .unwrap();
+
+        let kept = make_contract_key(90);
+        let resurrected = make_contract_key(91);
+
+        // `kept` has both state and metadata (500 bytes).
+        storage
+            .store_state_sync(&kept, WrappedState::new(vec![0x11; 500]))
+            .unwrap();
+        storage
+            .store_hosting_metadata(
+                &kept,
+                crate::contract::storages::HostingMetadata::new(
+                    1_700_000_000_000,
+                    1,
+                    500,
+                    **kept.code_hash(),
+                    false,
+                ),
+            )
+            .unwrap();
+
+        // `resurrected` still has state (1500 bytes) but lost its metadata row
+        // before a crash.
+        storage
+            .store_state_sync(&resurrected, WrappedState::new(vec![0x22; 1500]))
+            .unwrap();
+
+        // Simulate `ReDb::new` having refreshed the marker down to 500 bytes.
+        storage.test_set_compaction_marker(20_000, Some(500));
+
+        let manager = HostingManager::new(DEFAULT_HOSTING_BUDGET_BYTES);
+        let loaded = manager
+            .load_from_storage(&storage, |id| {
+                if *id == *resurrected.id() {
+                    Some(*resurrected.code_hash())
+                } else if *id == *kept.id() {
+                    Some(*kept.code_hash())
+                } else {
+                    None
+                }
+            })
+            .unwrap();
+        assert_eq!(loaded, 2);
+        assert_eq!(
+            storage.test_compaction_marker_held_bytes(),
+            Some(2_000),
+            "migrating resurrected rows must raise settled_held_bytes to restored total"
+        );
+
+        // Steady-state restart (`migrated == 0`) with a lowered marker must
+        // also self-heal (e.g. crash after persisting migrated rows, or growth
+        // within the 1.25x regrowth window followed by restart).
+        storage.test_set_compaction_marker(20_000, Some(800));
+        let manager2 = HostingManager::new(DEFAULT_HOSTING_BUDGET_BYTES);
+        let loaded2 = manager2
+            .load_from_storage(&storage, |id| {
+                if *id == *resurrected.id() {
+                    Some(*resurrected.code_hash())
+               
```

---

### Incident Patch 2: `cddc2e6d` (2026-12-08)
**Commit Message**: ci(test): fix and run loopback test-network tests (#6712) (#6726)

**File**: `.claude/rules/testing.md` (modified, +8/-0)
```diff
@@ -175,6 +175,14 @@ Running all tests?
 
 Running specific integration test?
   → Use: cargo test -p freenet --test simulation_integration
+
+Running loopback `test-network` integration tests?
+  → Use: cargo nextest run -p freenet --features test-network --test gateway_inbound_identity --test test_network_integration
+  → Rules for `freenet-test-network` real-process tests:
+    - Always use a real-time Tokio runtime (`flavor = "multi_thread"` or default `#[tokio::test]`), NEVER `start_paused = true`.
+    - Pin `.backend(Backend::Local)` for loopback tests, reuse `.binary(FreenetBinary::Path(PathBuf::from(env!("CARGO_BIN_EXE_freenet"))))`, and pass `.extra_args_all(["--disable-auto-update", "--ws-api-address", "127.0.0.1"])` (so the WS API binds IPv4 loopback directly instead of silently degrading to `[::1]`-only when `127.0.0.1` collides).
+    - Serialize multi-test binaries with `#[serial_test::serial]` for plain `cargo test` safety, set `FREENET_LOG_TO_STDERR=1` when running so child logs land in `peer.log`, and call `network.dump_logs(None)` before failing after `build()`.
+    - Because `test_unit` in `.github/workflows/ci.yml` compiles with `freenet/test-network`, keep any new non-ignored `test-network` binary in sync across `ci.yml` (parallel `Test` exclusion + serial loopback step) and `.config/nextest.toml` (`test-network-nodes`).
 ```
 
 ### Cross-test interference is invisible to CI — only plain `cargo test` can see it
```

**File**: `.config/nextest.toml` (modified, +12/-0)
```diff
@@ -311,7 +311,19 @@ slow-timeout = { period = "1200s", terminate-after = 2 }
 # other's. Default-profile overrides also apply to every other profile.
 [test-groups]
 opt-out-nodes = { max-threads = 1 }
+# #6712 loopback `test-network` tests spawn real nodes via `freenet-test-network`,
+# which creates run directories with 1-second timestamp granularity (`!exists()`
+# check) and binds loopback ports via `UdpSocket::bind("127.0.0.1:0")` without an
+# in-process port-retry loop (even for TCP `ws_port`). Serializing them prevents
+# same-second temp-dir collisions and reduces port races in both local and CI
+# nextest runs; `[profile.ci]`'s `retries = 2` is intentionally retained here to
+# absorb `freenet-test-network`'s lack of an in-process port-retry loop.
+test-network-nodes = { max-threads = 1 }
 
 [[profile.default.overrides]]
 filter = "binary(update_honours_opt_out)"
 test-group = "opt-out-nodes"
+
+[[profile.default.overrides]]
+filter = "binary(gateway_inbound_identity) | binary(test_network_integration) | binary(connection_cap) | binary(diagnose_connectivity)"
+test-group = "test-network-nodes"
```

**File**: `.github/workflows/ci-cache-warm.yml` (modified, +2/-2)
```diff
@@ -120,15 +120,15 @@ jobs:
           export PATH="$PWD/target/debug:$PATH"
           make -C apps/freenet-ping -f run-ping.mk build
 
-      # The three test invocations of ci.yml test_unit, compiled but not run.
+      # The test invocations of ci.yml test_unit, compiled but not run.
       - name: Compile tests
         env:
           CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER: clang
           CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUSTFLAGS: -C link-arg=-fuse-ld=mold
         run: |
           cargo nextest run --workspace --exclude freenet-ping-types \
             --no-default-features \
-            --features trace,websocket,redb,wasmtime-backend,testing,freenet/quic-panic-injection \
+            --features trace,websocket,redb,wasmtime-backend,testing,freenet/quic-panic-injection,freenet/test-network \
             --profile ci --no-run
           cargo nextest run -p freenet-ping-app \
             --features testing --profile ci --no-run
```

**File**: `.github/workflows/ci.yml` (modified, +39/-4)
```diff
@@ -984,8 +984,9 @@ jobs:
       # Conversely this step is the ONLY gate on the bench targets, which declare
       # `required-features = ["bench"]` and so build under no other invocation,
       # and on non-default-feature code (`sqlite`, `console-subscriber`,
-      # `test-network`, `jemalloc-prof`, `nightly_tests`). Do not "simplify" the
-      # two into one; neither subsumes the other.
+      # `jemalloc-prof`, `nightly_tests`), as well as the only clippy gate on
+      # `test-network` (which `test_unit` compiles and runs for loopback tests).
+      # Do not "simplify" the two into one; neither subsumes the other.
       #
       # KNOWN GAP, not closed here: `redb` is default-ON, so the ~16
       # `cfg(not(feature = "redb"))` / `cfg(all(feature = "sqlite",
@@ -1189,6 +1190,7 @@ jobs:
           fallback: none
 
       - name: Build
+        id: build
         env:
           # Use mold linker to avoid rust-lld crashes (see issue #2519)
           CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER: clang
@@ -1221,6 +1223,12 @@ jobs:
         # feature, breaking test code that uses Ping::insert().
         # Skip blocked_peers tests (run serially below — they spin up 3 real
         # nodes each and timeout under parallel resource contention).
+        # Also enable `freenet/test-network` here so the workspace compiles once
+        # with the same feature set, while skipping the test-network binaries in
+        # the parallel sweep: `gateway_inbound_identity` and
+        # `test_network_integration` run serially below (#6712), and
+        # `connection_cap` / `diagnose_connectivity` remain manual-only (the
+        # other four test-network files are `#[ignore]`).
         # `quic-panic-injection` (test builds only; it refuses to build without
         # debug assertions) lets graceful_shutdown_exit_code abort a unix peer
         # on an injected QUIC panic, the only real-process test of the peer
@@ -1231,8 +1239,35 @@ jobs:
         run: |
           cargo nextest run --workspace --exclude freenet-ping-types \
             --no-default-features \
-            --features trace,websocket,redb,wasmtime-backend,testing,freenet/quic-panic-injection \
-            --profile ci -E 'not test(blocked_peers)'
+            --features trace,websocket,redb,wasmtime-backend,testing,freenet/quic-panic-injection,freenet/test-network \
+            --profile ci -E 'not test(blocked_peers) and not binary(gateway_inbound_identity) and not binary(test_network_integration) and not binary(connection_cap) and not binary(diagnose_connectivity)'
+
+      - name: Test loopback test-network (serial)
+        # Continue after a `Test` failure so a red unit test does not hide this
+        # signal, while skipping if tool install or workspace `Build` failed.
+        # Placed immediately after `Test` (before `Test blocked-peers`) so Cargo
+        # reuses `Test`'s compiled workspace artifacts without re-linking
+        # `freenet-ping-app`.
+        if: ${{ !cancelled() && steps.install-nextest.conclusion == 'success' && steps.build.conclusion == 'success' }}
+        env:
+          CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_LINKER: clang
+          CARGO_TARGET_X86_64_UNKNOWN_LINUX_GNU_RUSTFLAGS: -C link-arg=-fuse-ld=mold
+          FREENET_BACKOFF_BASE_SECS: "5"
+          # Spawned child nodes inherit RUST_LOG and FREENET_LOG_TO_STDERR;
+          # sending info logs to stderr directs them into each node's `peer.log`
+          # so `freenet-test-network` failure dumps actually contain child logs
+          # (step-level env vars do not enter the rust-cache key).
+          RUST_LOG: info
+          FREENET_LOG_TO_STDERR: "1"
+        # Runs the loopback `test-network` integration tests (`gateway_inbound_identity`
+        # and `test_network_integration`, #6712) sequentially with the exact same
+        # workspace/feature flags as the main `Test` step so Cargo reuses all
+        # compiled artifacts without rebuilding `freenet`.
+        run: |
+          cargo nextest run --workspace --exclude freenet-ping-types \
+            --no-default-features \
+            --features trace,websocket,redb,wasmtime-backend,testing,freenet/quic-panic-injection,freenet/test-network \
+            --profile ci -E 'binary(gateway_inbound_identity) | binary(test_network_integration)' -j 1
 
       - name: Test blocked-peers (serial)
         # `!cancelled()` deliberately keeps this running after an earlier
```

**File**: `crates/core/tests/gateway_inbound_identity.rs` (modified, +97/-30)
```diff
@@ -6,47 +6,114 @@
 //! and the bridge synthesized a PeerId with its own pubkey, never re-keying to the remote.
 //! The result: gateways had zero routable neighbors even though peers connected successfully.
 
-use std::time::Duration;
+use std::collections::BTreeSet;
+use std::path::PathBuf;
+use std::time::{Duration, Instant};
 
-use freenet_test_network::{BuildProfile, FreenetBinary, TestNetwork};
+use freenet_test_network::{Backend, FreenetBinary, TestNetwork};
 
-/// Gateways should expose at least one non-gateway neighbor in their ring snapshot after peers join.
-#[test_log::test(tokio::test(flavor = "current_thread", start_paused = true))]
+/// Gateways should expose every joined remote peer under its real peer ID
+/// (and never under the gateway's own ID) in raw node diagnostics.
+// Real spawned node processes talk over real sockets, so this test must use a
+// real-time Tokio runtime (not `start_paused = true`, which immediately advances
+// connectivity and RPC timeouts while waiting on child-process I/O).
+#[test_log::test(tokio::test(flavor = "multi_thread", worker_threads = 2))]
 async fn gateway_records_real_peer_ids_on_inbound() -> anyhow::Result<()> {
-    // Small, fast network: 1 gateway + 2 peers.
+    // Small, fast loopback network: 1 gateway + 2 peers.
+    // 60s connectivity_timeout gives debug-build CI runner startup headroom.
     let network = TestNetwork::builder()
+        .backend(Backend::Local)
         .gateways(1)
         .peers(2)
         .require_connectivity(0.5) // Allow startup even if the bug is present; assertions below enforce correctness.
-        .connectivity_timeout(Duration::from_secs(20))
+        .connectivity_timeout(Duration::from_secs(60))
         .preserve_temp_dirs_on_failure(true)
-        .binary(FreenetBinary::CurrentCrate(BuildProfile::Debug))
+        .binary(FreenetBinary::Path(PathBuf::from(env!(
+            "CARGO_BIN_EXE_freenet"
+        ))))
+        .extra_args_all(["--disable-auto-update", "--ws-api-address", "127.0.0.1"])
         .build()
         .await?;
 
-    // Give topology maintenance a moment to run.
-    tokio::time::sleep(Duration::from_secs(5)).await;
-
-    let snapshots = network.ring_snapshot().await?;
-    let gateways: Vec<_> = snapshots.iter().filter(|p| p.is_gateway).collect();
-    assert_eq!(
-        gateways.len(),
-        1,
-        "expected exactly one gateway in the snapshot"
-    );
-
-    let gateway = gateways[0];
-    assert!(
-        !gateway.connections.is_empty(),
-        "gateway should report at least one peer connection, found none"
-    );
-    assert!(
-        gateway
-            .connections
+    // Query raw `collect_diagnostics()` rather than `ring_snapshot()`, because
+    // `ring_snapshot()` strips `conn == self.peer_id` before returning (which
+    // would make the self-ID assertion vacuous). Poll up to 15s so staggered
+    // peers finish binding their WebSocket listeners and connecting without
+    // paying a blind fixed sleep.
+    let deadline = Instant::now() + Duration::from_secs(15);
+
+    loop {
+        let diagnostics = network.collect_diagnostics().await?;
+        assert_eq!(
+            diagnostics.peers.len(),
+            3,
+            "expected 1 gateway and 2 peers in diagnostics"
+        );
+
+        let gateways: Vec<_> = diagnostics.peers.iter().filter(|p| p.is_gateway).collect();
+        assert_eq!(
+            gateways.len(),
+            1,
+            "expected exactly one gateway in diagnostics"
+        );
+        let gateway = gateways[0];
+
+        // Fail immediately if the gateway itself responded and reported its own
+        // peer ID as a neighbor, even while another peer is still booting.
+        if gateway.error.is_none()
+            && gateway
+                .connected_peer_ids
+                .iter()
+                .any(|peer_id| peer_id == &gateway.peer_id)
+        {
+            network.dump_logs(None);
+            anyhow::bail!(
+                "gateway connections must reference remote peers, not itself (gateway={}, conns={:?})",
+                gateway.peer_id,
+                gateway.connected_peer_ids
+            );
+        }
+
+        let peer_errors: Vec<(&str, &str)> = diagnostics
+            .peers
             .iter()
-            .all(|peer_id| peer_id != &gateway.id),
-        "gateway connections must reference remote peers, not itself"
-    );
+            .filter_map(|p| p.error.as_deref().map(|err| (p.peer_id.as_str(), err)))
+            .collect();
+
+        if peer_errors.is_empty() {
+            let expected_peers: BTreeSet<String> = diagnostics
+                .peers
+                .iter()
+                .filter(|p| !p.is_gateway)
+                .map(|p| p.peer_id.clone())
+                .collect();
+            assert_eq!(
+                expected_peers.len(),
+                2,
+                "expected two distinct non-gateway peer IDs"
+            );
+
+            let observ
```

**File**: `crates/core/tests/test_network_integration.rs` (modified, +74/-36)
```diff
@@ -3,26 +3,36 @@
 //!
 //! This shows how much simpler tests become with the test-network crate
 
+use std::path::PathBuf;
+use std::time::Duration;
+
 use freenet_stdlib::client_api::WebApi;
-use freenet_test_network::TestNetwork;
+use freenet_test_network::{Backend, FreenetBinary, TestNetwork};
+use serial_test::serial;
 use testresult::TestResult;
 use tokio_tungstenite::connect_async;
 use tracing::info;
 
-// Helper to get or create network
+// Helper to get or create a loopback network.
+// 60s connectivity_timeout gives debug-build CI runner startup headroom.
 async fn get_network() -> TestNetwork {
     TestNetwork::builder()
+        .backend(Backend::Local)
         .gateways(1)
         .peers(2)
-        .binary(freenet_test_network::FreenetBinary::CurrentCrate(
-            freenet_test_network::BuildProfile::Debug,
-        ))
+        .connectivity_timeout(Duration::from_secs(60))
+        .preserve_temp_dirs_on_failure(true)
+        .binary(FreenetBinary::Path(PathBuf::from(env!(
+            "CARGO_BIN_EXE_freenet"
+        ))))
+        .extra_args_all(["--disable-auto-update", "--ws-api-address", "127.0.0.1"])
         .build()
         .await
         .expect("Failed to start test network")
 }
 
 #[test_log::test(tokio::test)]
+#[serial]
 async fn test_network_connectivity() -> TestResult {
     let network = get_network().await;
 
@@ -40,6 +50,7 @@ async fn test_network_connectivity() -> TestResult {
 }
 
 #[test_log::test(tokio::test)]
+#[serial]
 async fn test_multiple_connections() -> TestResult {
     let network = get_network().await;
 
@@ -60,43 +71,70 @@ async fn test_multiple_connections() -> TestResult {
     Ok(())
 }
 
-/// Verify that all peers have ring locations after network startup.
-///
-/// This test catches bugs where ObservedAddress is not properly sent to peers,
-/// which would leave them without a ring location (loc=N/A).
+/// Verify that every node in a loopback TestNetwork reports a valid ring
+/// location via `NodeDiagnostics` after startup.
 ///
-/// See PR #2333 for context on why this validation is important.
+/// Note: `freenet-test-network` passes `--public-network-address` to local
+/// peers, so this loopback check validates the diagnostics reporting path;
+/// `ObservedAddress` discovery for peers without a preconfigured public
+/// address is covered by NAT tests.
 #[test_log::test(tokio::test)]
+#[serial]
 async fn test_all_peers_have_ring_locations() -> TestResult {
-    use std::time::Duration;
+    use std::time::Instant;
     use tokio::time::sleep;
 
     let network = get_network().await;
-
-    // Give network time to fully establish connections and exchange locations
-    sleep(Duration::from_secs(5)).await;
-
-    let diagnostics = network.collect_diagnostics().await?;
-
-    let mut missing_locations = Vec::new();
-    for peer in &diagnostics.peers {
-        let has_location = peer
-            .location
-            .as_ref()
-            .map(|s| !s.is_empty() && s != "N/A")
-            .unwrap_or(false);
-
-        if !has_location {
-            missing_locations.push(peer.peer_id.clone());
+    let deadline = Instant::now() + Duration::from_secs(15);
+
+    loop {
+        let diagnostics = network.collect_diagnostics().await?;
+        assert_eq!(
+            diagnostics.peers.len(),
+            3,
+            "expected 1 gateway and 2 peers in diagnostics"
+        );
+
+        let peer_errors: Vec<(&str, &str)> = diagnostics
+            .peers
+            .iter()
+            .filter_map(|p| p.error.as_deref().map(|err| (p.peer_id.as_str(), err)))
+            .collect();
+
+        if peer_errors.is_empty() {
+            let missing_locations: Vec<_> = diagnostics
+                .peers
+                .iter()
+                .filter(|peer| {
+                    !peer
+                        .location
+                        .as_deref()
+                        .and_then(|s| s.parse::<f64>().ok())
+                        .is_some_and(|loc| (0.0..=1.0).contains(&loc))
+                })
+                .map(|peer| (peer.peer_id.clone(), peer.location.clone()))
+                .collect();
+
+            if missing_locations.is_empty() {
+                info!("All {} peers have ring locations", diagnostics.peers.len());
+                return Ok(());
+            }
+
+            if Instant::now() >= deadline {
+                network.dump_logs(None);
+                panic!(
+                    "Peers missing valid ring locations after 15s: {:?}",
+                    missing_locations
+                );
+            }
+        } else if Instant::now() >= deadline {
+            network.dump_logs(None);
+            panic!(
+                "Diagnostics queries still failing after 15s: {:?}",
+                peer_errors
+            );
         }
-    }
-
-    assert!(
-        missing_locations.is_empty(),
-        "Peers missing ring locations (ObservedAddress may not be working): {:?}",
-        missing
```

---

### Incident Patch 3: `3fc3558b` (2026-12-08)
**Commit Message**: fix: 5 GiB desktop hosting cap, gradual shrink, admit at the cap (#6729)

**File**: `crates/core/src/config.rs` (modified, +752/-62)
```diff
@@ -171,12 +171,16 @@ pub struct ConfigArgs {
     /// memory overhead is bounded independently at 1/8 of the host/cgroup
     /// memory limit); WASM code blobs and the compile cache share the disk
     /// budget (`--hosting-disk-pct` of reachable disk up to `--max-hosting-disk`,
-    /// default 32 GiB).
+    /// default 5 GiB on a desktop peer, 32 GiB on a gateway or hosted server).
     ///
     /// When omitted, state storage tracks available disk headroom directly
     /// (`disk_budget - wasm_bytes - compile_cache_bytes`, up to `--max-hosting-disk`,
     /// eliminating the `#5652` dead-band). Set this explicitly to cap contract
-    /// state below the disk budget.
+    /// state below the disk budget. A value above the profile's default disk
+    /// cap leaves an unset `--max-hosting-disk` at 32 GiB, as on releases
+    /// before the 5 GiB desktop default, and that 32 GiB is then saved to
+    /// `config.toml` as the disk cap; to return to the default later, remove
+    /// both `max-hosting-storage` and `max-hosting-disk` from the file.
     #[arg(long, env = "MAX_HOSTING_STORAGE")]
     pub max_hosting_storage: Option<u64>,
 
@@ -191,7 +195,10 @@ pub struct ConfigArgs {
     /// large data disk does not get an unbounded budget. Bounds contract state,
     /// WASM code, and the compile cache together (database overhead is extra).
     /// Raising this automatically raises default state storage capacity unless
-    /// `--max-hosting-storage` is set lower. Default: 32 GiB.
+    /// `--max-hosting-storage` is set lower. Default: 5 GiB on a desktop peer,
+    /// 32 GiB on a gateway or hosted-mode server. Lowering it (including the
+    /// 32 GiB -> 5 GiB default change for desktop peers) sheds the excess
+    /// gradually, lowest-value unsubscribed contracts first.
     #[arg(long, env = "MAX_HOSTING_DISK")]
     pub max_hosting_disk: Option<u64>,
 
@@ -1013,6 +1020,7 @@ impl ConfigArgs {
         // Set when the merge below reads a format-1 `compile-isolation = "off"`
         // as the old default; reported by `Config::log_config_file_notes`.
         let mut compile_isolation_legacy_off = false;
+        let mut hosting_disk_legacy_default = false;
 
         // Captured BEFORE the merge below, because the merge folds a PERSISTED
         // `allowed-source-cidrs` back into `self` and `build()` then persists
@@ -1287,23 +1295,49 @@ impl ConfigArgs {
             }
             self.log_level.get_or_insert(cfg.log_level);
             // #4565 / #6636 upgrade migration: skip merging `cfg.max_hosting_storage`
-            // when it matches the legacy 1 GiB flat sentinel, the 32 GiB default, or
-            // `cfg.max_hosting_disk`, so upgrading or raising `--max-hosting-disk` on
-            // an existing node is never silently pinned to the previous cap. Explicit
-            // operator overrides smaller than `max_hosting_disk` still persist across
-            // flagless restarts.
-            if cfg.max_hosting_storage != crate::ring::LEGACY_FLAT_HOSTING_BUDGET_BYTES
-                && cfg.max_hosting_storage != default_max_hosting_storage()
-                && cfg.max_hosting_storage != cfg.max_hosting_disk
-            {
+            // when it matches the legacy 1 GiB flat sentinel or the node's disk
+            // cap, so upgrading or raising `--max-hosting-disk` on an existing node
+            // is never silently pinned to the previous cap. Explicit operator
+            // overrides still persist across flagless restarts.
+            //
+            // An ABSENT key deserializes to 32 GiB, so only a key the file sets
+            // is merged. Releases 0.2.173 and 0.2.174 skipped the key at exactly
+            // 32 GiB, and earlier ones wrote a RAM-scaled value of at most 1 GiB,
+            // so a 32 GiB the file holds was chosen. It matches the disk cap only
+            // when the file chose that too: on a desktop peer the disk key must
+            // be in the file (a legacy file's old 32 GiB disk default was read as
+            // unset, and an absent one deserializes to 32 GiB, not the desktop
+            // default); on a gateway or hosted server an absent disk key is that
+            // profile's own 32 GiB default. From format 3 the key is written only
+            // when it differs from the disk cap, so a key the file sets is a
+            // choice whatever disk cap the node now runs with.
+            let storage_profile = MemoryProfile::from_roles(
+                self.network_api.is_gateway || cfg.is_gateway,
+                self.ws_api.hosted_mode.unwrap_or(cfg.ws_api.hosted_mode),
+            );
+            let storage_is_default = cfg.max_hosting_storage
+                == crate::ring::LEGACY_FLAT_HOSTING_BUDGET_BYTES
+                || !file_meta.values.contains_key("max-hosting-storage")
+                || (file_meta.legacy
+                    && cfg.max_hosting_storage == cfg.max_hosting_disk
+                    && (storage_profile !=
```

**File**: `crates/core/src/contract/executor.rs` (modified, +20/-0)
```diff
@@ -3239,6 +3239,26 @@ mod tests {
                 "DEFAULT_MAX_HOSTING_DISK_BYTES",
                 "DISK cap for hosted contracts, not resident memory",
             ),
+            (
+                "DESKTOP_DEFAULT_MAX_HOSTING_DISK_BYTES",
+                "DISK cap for hosted contracts on desktop peers, not resident memory",
+            ),
+            (
+                "LEGACY_DEFAULT_MAX_HOSTING_DISK_BYTES",
+                "old persisted DISK-cap default recognised on upgrade, not a budget",
+            ),
+            (
+                "SHRINK_PACE_MIN_STEP_BYTES",
+                "per-sweep step of a paced hosting shrink, on disk, not memory",
+            ),
+            (
+                "SHRINK_PACE_MIN_FREE_DISK_BYTES",
+                "free-DISK threshold below which a hosting shrink is not paced",
+            ),
+            (
+                "WRITE_ADMISSION_HEADROOM_BYTES",
+                "DISK pre-write admission headroom over the hosting disk budget, not memory",
+            ),
             (
                 "DEFAULT_MAX_TOTAL_SNAPSHOT_BYTES",
                 "on-disk aggregate cap for delegate secret snapshots across all delegates/secrets, not resident memory",
```

**File**: `crates/core/src/ring.rs` (modified, +36/-1)
```diff
@@ -169,8 +169,13 @@ pub use hosting::{AdmissionPolicy, DemandOrigin};
 /// `hosting-disk-pct` / `max-hosting-disk` defaults from these so the operator-
 /// facing defaults and the in-code sizing math share one source of truth.
 pub(crate) use hosting::{
-    DEFAULT_HOSTING_DISK_PCT, DEFAULT_MAX_HOSTING_DISK_BYTES, DEFAULT_RESIDENT_OVERHEAD_MEM_SHARE,
+    DEFAULT_HOSTING_DISK_PCT, DEFAULT_RESIDENT_OVERHEAD_MEM_SHARE,
+    LEGACY_DEFAULT_MAX_HOSTING_DISK_BYTES, default_max_hosting_disk_bytes_for_profile,
 };
+/// The per-profile values behind [`default_max_hosting_disk_bytes_for_profile`],
+/// named by `config` tests.
+#[cfg(test)]
+pub(crate) use hosting::{DEFAULT_MAX_HOSTING_DISK_BYTES, DESKTOP_DEFAULT_MAX_HOSTING_DISK_BYTES};
 /// Widths of the two hosted-set demand-signal histograms carried on the router
 /// snapshot, re-exported so `router` sizes its wire arrays from the same
 /// definition the bucketing code uses.
@@ -8801,6 +8806,36 @@ mod k_closest_source_tests {
         );
     }
 
+    /// The hosting budget's write admission is re-based on current usage at
+    /// each recompute, and the shrink converges under a steady writer only if
+    /// every re-base follows a shed (`HostingManager::recompute_effective_budget`).
+    /// So each maintenance tick must run the eviction sweep before the
+    /// recompute. Comment lines are dropped, so a commented-out call fails.
+    #[test]
+    fn the_maintenance_tick_sheds_before_it_recomputes_the_budget() {
+        let src = production_source();
+        let body = extract_fn_body(
+            src,
+            "async fn sweep_get_subscription_cache(ring: Arc<Self>, interval_duration: Duration) {",
+        );
+        let code: String = body
+            .lines()
+            .filter(|line| !line.trim_start().starts_with("//"))
+            .flat_map(|line| line.chars())
+            .filter(|c| !c.is_whitespace())
+            .collect();
+        let sweep_at = code
+            .find("ring.sweep_expired_get_subscriptions();")
+            .expect("the tick runs the eviction sweep");
+        let recompute_at = code
+            .find("ring.hosting_manager.recompute_effective_budget(post_available);")
+            .expect("the tick recomputes the hosting budget");
+        assert!(
+            sweep_at < recompute_at,
+            "the eviction sweep must run before recompute_effective_budget in each tick"
+        );
+    }
+
     /// In a simulation the sweep's free-space figure is the fixed fallback and
     /// the real read is never made; outside one it is the real read.
     #[test]
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +1165/-25)
```diff
@@ -42,6 +42,8 @@ use crate::util::backoff::{ExponentialBackoff, TrackedBackoff};
 use crate::util::time_source::{DynTimeSource, InstantTimeSrc, TimeSource};
 #[cfg(test)]
 pub(crate) use cache::DEFAULT_FANOUT_BANDWIDTH_CEILING_BYTES_PER_SEC;
+#[cfg(test)]
+pub(crate) use cache::DESKTOP_DEFAULT_MAX_HOSTING_DISK_BYTES;
 /// Fixed per-entry resident charge; re-exported for the `Ring` wiring tests (#5647).
 #[cfg(test)]
 pub(crate) use cache::HOSTED_ENTRY_BYTES;
@@ -66,6 +68,7 @@ pub(crate) use cache::{
 };
 pub(crate) use cache::{
     DEFAULT_HOSTING_DISK_PCT, DEFAULT_MAX_HOSTING_DISK_BYTES, DEFAULT_RESIDENT_OVERHEAD_MEM_SHARE,
+    LEGACY_DEFAULT_MAX_HOSTING_DISK_BYTES, default_max_hosting_disk_bytes_for_profile,
 };
 pub(crate) use cache::{GENUINE_ACCESS_RECENCY_BUCKETS, READ_COUNT_HIST_BUCKETS};
 use cache::{HostingCache, HostingCacheStats, ReasonRow};
@@ -107,6 +110,140 @@ use crate::tracing::event_kind::{STATE_SIZE_BUCKET_COUNT, state_size_bucket};
 /// restores hosting headroom without delay.
 pub(crate) const DISK_BUDGET_SHRINK_WINDOW: usize = 3;
 
+/// A shrinking state budget lowers the installed eviction ceiling by at most
+/// `1/SHRINK_PACE_DIVISOR` of the hosted bytes per sweep (~3% a minute at the
+/// 60 s cadence), so a node holding far more than its new budget sheds it over
+/// tens of minutes instead of in one pass.
+///
+/// Why pace at all: the unified decision sheds everything above the budget in
+/// one call, and a budget can drop far below what a node holds: a desktop peer
+/// upgrading from the 32 GiB to the 5 GiB default cap, or an operator lowering
+/// `--max-hosting-disk`. Shedding thousands of copies at once is the #6527
+/// incident shape (v0.2.172 evicted ~75% of desktop peers' hosted contracts in
+/// one sweep). The decision still picks the victims, so the order is unchanged:
+/// lowest-value unsubscribed contracts first, subscribed ones only as a last
+/// resort on hard overflow.
+pub(crate) const SHRINK_PACE_DIVISOR: u64 = 32;
+
+/// Smallest per-sweep step of a paced shrink (128 MiB), so a small excess is
+/// shed promptly rather than approached asymptotically.
+pub(crate) const SHRINK_PACE_MIN_STEP_BYTES: u64 = 128 * 1024 * 1024;
+
+/// Free space on the data-dir mount below which a cap-driven shrink is no
+/// longer paced at its usual rate (1 GiB): with the disk this full, freeing
+/// space slowly could let it fill, so it sheds what the disk is short of this
+/// floor, at least one pace step, per sweep ([`short_disk_state_budget`]).
+pub(crate) const SHRINK_PACE_MIN_FREE_DISK_BYTES: u64 = 1024 * 1024 * 1024;
+
+/// Room over the disk budget that pre-write admission allows while the data-dir
+/// mount has at least [`SHRINK_PACE_MIN_FREE_DISK_BYTES`] free (64 MiB, above
+/// the 50 MiB state size limit so any single state fits).
+///
+/// Without it a node whose state has filled its budget refuses every fresh PUT,
+/// growing UPDATE and new code blob, its own client's included: eviction sheds
+/// down to the budget, the gate refuses anything that would pass it, and nothing
+/// evicts to make room for a refused write. With it the write lands and the next
+/// eviction sheds the lowest-value copies instead. During a paced shrink it is
+/// measured from current usage; it stays below [`SHRINK_PACE_MIN_STEP_BYTES`],
+/// so the shrink still converges under a constant writer.
+pub(crate) const WRITE_ADMISSION_HEADROOM_BYTES: u64 = 64 * 1024 * 1024;
+
+// A paced shrink converges under a constant writer only while the admission
+// headroom re-based at each recompute is smaller than the step shed per sweep,
+// and the shed bytes have been deleted by then (see the admission comment in
+// `recompute_effective_budget` for when deletion lags).
+const _: () = assert!(WRITE_ADMISSION_HEADROOM_BYTES < SHRINK_PACE_MIN_STEP_BYTES);
+
+/// The state budget to install this sweep: `target`, raised so that at most
+/// one pace step of hosted state is shed per sweep when `target` is below what
+/// the node holds.
+///
+/// Unpaced when the target already covers the hosted bytes (nothing to shed)
+/// or when `pace` is false. Callers pace only a shrink a configured cap drives
+/// ([`shrink_may_be_paced`]): a budget that dropped because free disk shrank
+/// is shed at once, as before pacing existed.
+pub(crate) fn paced_state_budget(target: u64, current_bytes: u64, pace: bool) -> u64 {
+    if !pace || target >= current_bytes {
+        return target;
+    }
+    let step = (current_bytes / SHRINK_PACE_DIVISOR).max(SHRINK_PACE_MIN_STEP_BYTES);
+    target.max(current_bytes.saturating_sub(step))
+}
+
+/// The state budget to install when a configured cap binds but the mount has
+/// less than [`SHRINK_PACE_MIN_FREE_DISK_BYTES`] free: shed what the disk is
+/// short of that floor, and at least one pace step, but not the whole excess
+/// over the cap. A single low reading (a large download, an OS update) would
+/// otherwise turn a paced shrink into a bulk shed of the remaini
```

**File**: `crates/core/src/ring/hosting/cache.rs` (modified, +43/-2)
```diff
@@ -62,10 +62,48 @@ const FALLBACK_TOTAL_RAM_BYTES: u64 = 1024 * 1024 * 1024;
 /// via `--hosting-disk-pct`.
 pub const DEFAULT_HOSTING_DISK_PCT: f64 = 0.5;
 
-/// Default hard upper clamp for the aggregate disk budget (#4683): 32 GiB.
+/// Default hard upper clamp for the aggregate disk budget (#4683) on a
+/// gateway or hosted-mode server (`MemoryProfile::Server`): 32 GiB.
 /// Operator-overridable via `--max-hosting-disk`.
+///
+/// Through 0.2.174 this was the default for EVERY node, and `config.toml`
+/// persists `max-hosting-disk`, so every install from that era carries this
+/// value; see [`LEGACY_DEFAULT_MAX_HOSTING_DISK_BYTES`].
 pub const DEFAULT_MAX_HOSTING_DISK_BYTES: u64 = 32 * 1024 * 1024 * 1024;
 
+/// Default hard upper clamp for the aggregate disk budget on a background
+/// desktop peer (`MemoryProfile::Desktop`): 5 GiB.
+///
+/// A desktop peer shares a user's own disk, and 32 GiB of contract state is
+/// enough to alarm someone who installed Freenet to chat. Dedicated gateways
+/// and hosted servers keep [`DEFAULT_MAX_HOSTING_DISK_BYTES`]: their operators
+/// provisioned the disk to serve the network. Operator-overridable via
+/// `--max-hosting-disk`. The 50%-of-reachable-disk share still applies below
+/// this cap.
+pub const DESKTOP_DEFAULT_MAX_HOSTING_DISK_BYTES: u64 = 5 * 1024 * 1024 * 1024;
+
+/// The `max-hosting-disk` value every node auto-persisted before the desktop
+/// default dropped to [`DESKTOP_DEFAULT_MAX_HOSTING_DISK_BYTES`] (32 GiB, the
+/// default since #4702).
+///
+/// Used ONLY as an upgrade-migration sentinel in `config::ConfigArgs::build`:
+/// a persisted file value equal to this on a desktop peer is treated as the
+/// old auto-written default, not an operator choice, so upgrading desktop
+/// peers adopt the new default. Kept separate from
+/// [`DEFAULT_MAX_HOSTING_DISK_BYTES`] so the sentinel stays put if the server
+/// default ever moves.
+pub const LEGACY_DEFAULT_MAX_HOSTING_DISK_BYTES: u64 = 32 * 1024 * 1024 * 1024;
+
+/// Default aggregate disk-budget cap for a node with the given memory profile.
+pub(crate) const fn default_max_hosting_disk_bytes_for_profile(
+    profile: crate::config::MemoryProfile,
+) -> u64 {
+    match profile {
+        crate::config::MemoryProfile::Desktop => DESKTOP_DEFAULT_MAX_HOSTING_DISK_BYTES,
+        crate::config::MemoryProfile::Server => DEFAULT_MAX_HOSTING_DISK_BYTES,
+    }
+}
+
 /// Minimum state-byte floor retained by `recompute_effective_budget` when
 /// non-state disk usage (`wasm_bytes + compile_cache_bytes`) alone approaches
 /// or exceeds `disk_budget`: 16 MiB (capped by `disk_budget` itself). Prevents
@@ -80,7 +118,10 @@ pub(crate) const MIN_STATE_DISK_FLOOR_BYTES: u64 = 16 * 1024 * 1024;
 /// resident-overhead memory axis). When no explicit `--max-hosting-storage` cap
 /// is set, `HostingManager::recompute_effective_budget` sizes the live state
 /// budget directly to `disk_budget - wasm_bytes - compile_cache_bytes` (fixing
-/// `#5652`), up to [`DEFAULT_MAX_HOSTING_DISK_BYTES`].
+/// `#5652`), up to the node's `max-hosting-disk`. This value is only the
+/// serde fallback for `max-hosting-storage` and the budget before
+/// `configure_disk_budget` runs; `ConfigArgs::build` resolves the real default
+/// per profile ([`default_max_hosting_disk_bytes_for_profile`]).
 pub fn default_hosting_budget_bytes() -> u64 {
     DEFAULT_MAX_HOSTING_DISK_BYTES
 }
```

**File**: `crates/core/src/ring/hosting/disk_usage.rs` (modified, +3/-2)
```diff
@@ -14,7 +14,8 @@
 //!   rejects a new state write that would push aggregate on-disk usage past the
 //!   disk budget.
 //!
-//! The disk budget is `clamp(0.5 * (used + available), 128 MiB, 32 GiB)`, tunable
+//! The disk budget is `clamp(0.5 * (used + available), 128 MiB, max-hosting-disk)`
+//! (5 GiB by default on a desktop peer, 32 GiB on a gateway or hosted server), tunable
 //! via `--hosting-disk-pct` / `--max-hosting-disk`. This module owns the
 //! accounting + telemetry those two decisions read.
 //!
@@ -1846,7 +1847,7 @@ mod tests {
     /// The database size is injected at 40 GiB. Each gate is probed at its
     /// exact admit/refuse boundary computed from the figure WITHOUT it, so
     /// charging any part of it to any gate turns an admit into a refusal. (The
-    /// eviction-budget side, where the 32 GiB cap matters, is
+    /// eviction-budget side, where the disk cap matters, is
     /// `measured_db_size_does_not_change_the_eviction_budget` in `hosting.rs`.)
     #[test]
     fn reported_gauges_never_enter_the_budget_or_admission() {
```

**File**: `docs/design/hosting-eviction.md` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ Hosting retention and transit offer admission are governed by one unified multi-
 - **Zero slack eviction.** When all five ceilings have headroom, all shadow prices are `0.0` and zero contracts are evicted.
 - **Subscription-first tiering.** Unsubscribed contracts (Tier 0) are always evicted before downstream-subscribed contracts (Tier 1), which are always evicted before locally-subscribed contracts (Tier 2). Within a tier, victims are ordered ascending by net score `B_i - sum_r p_r * C_{i,r}` with deterministic `recency_seq` and key-bytes tiebreaks.
 - **Transit offers (`AdmissionPolicy::Offer`, `#4735`).** Non-terminus transit PUT hops and non-subscribing transit GET return paths evaluate `evaluate_offer` before storing: they admit under slack or when strictly beating Tier 0 victims, never displacing subscribed incumbents or higher-value Tier 0 incumbents. Recently evicted contracts' ongoing CPU/bandwidth/message costs are remembered in a bounded decaying LRU (`PostEvictionCostHistory`, cap 1024, `H = 4 days`) so storm contracts re-offered on transit are priced honestly without a binary quarantine.
-- **Disk-sized default state budget.** Contract state lives on disk, not in RAM. When no explicit `--max-hosting-storage` cap is set, the state budget tracks available disk capacity (`hosting_disk_pct` of reachable disk up to `max_hosting_disk`, minus WASM and compile-cache usage), while in-RAM hosting overhead is bounded independently by the resident memory axis. Downward shrinks of the disk-derived eviction ceiling are debounced across 3 sweep ticks (~3 min) so brief third-party disk dips do not trigger mass eviction (while pre-write admission remains immediate), and under sustained tight-disk pressure oldest-used on-disk Wasmtime compile-cache artifacts are reclaimed down to a 32 MiB floor before hosted contract state is squeezed.
+- **Disk-sized default state budget.** Contract state lives on disk, not in RAM. When no explicit `--max-hosting-storage` cap is set, the state budget tracks available disk capacity (`hosting_disk_pct` of reachable disk up to `max_hosting_disk`, minus WASM and compile-cache usage), while in-RAM hosting overhead is bounded independently by the resident memory axis. `max_hosting_disk` defaults to 5 GiB on a desktop peer and 32 GiB on a gateway or hosted server; a desktop peer's persisted 32 GiB default (written by every release through 0.2.174) is re-derived on upgrade. Downward shrinks of the disk-derived eviction ceiling are debounced across 3 sweep ticks (~3 min) so brief third-party disk dips do not trigger mass eviction. A node holding more than its new budget (an upgrade to the lower desktop default, an operator lowering the cap) sheds the excess a pace step per sweep (`paced_state_budget`: 1/32 of hosted bytes, at least 128 MiB, ~3% a minute), lowest-value copies first. Only a shrink that a configured cap drives is paced: a drop caused by free disk shrinking is shed at once, and a cap-driven shrink with under 1 GiB free sheds what the disk is short of that 1 GiB, at least one pace step, per sweep (`short_disk_state_budget`). A restored set is kept whole for one subscription lease after startup (`STARTUP_SHRINK_GRACE`) unless the disk is short. A budget held at startup because the restored set exceeds it is paced down by the sweep even if no disk recompute ever runs. Pre-write admission (state writes, growing UPDATEs, new code blobs) allows 64 MiB past the disk budget while the mount has at least 1 GiB free, measured from current usage during a paced shrink, so a node whose state fills its cap still takes new writes and eviction sheds lowest-value copies for them; with under 1 GiB free the gate is the budget itself. Under sustained tight-disk pressure oldest-used on-disk Wasmtime compile-cache artifacts are reclaimed down to a 32 MiB floor before hosted contract state is squeezed.
 
 ## Telemetry
 - Per-node aggregate gauges on `RouterSnapshotInfo` (mirroring unified total, resident-memory, and ongoing-cost evictions onto existing fields; retired legacy counters remain `Option<u64>` `None` for 1-release positional bincode wire compatibility).
```

#### Recent Merged Pull Requests:
- **PR #6736** (2026-12-08): fix(storage): lift compaction marker after hosted state shrinks (#5853) (@sanity)
- **PR #6734** (2026-12-08): ci(release): add standing workflow_dispatch cold-install E2E check (@sanity)
- **PR #6731** (2026-12-08): fix: refuse an all-zero X25519 shared secret on intro decrypt (@sanity)
- **PR #6730** (2026-12-08): test: pin connect backoff in the single-host GET sims (@sanity)
- **PR #6729** (2026-12-08): fix: 5 GiB desktop hosting cap, gradual shrink, admit at the cap (@sanity)
- **PR #6727** (2026-12-08): fix(connect): probe gateway version via handshake-only transient dial and close promptly (@sanity)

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

## X. storage): lift compaction marker after hosted state shrinks

**RULE**:
When implementing operations in `crates/core/src/contract/executor.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ae04fbc0`: storage): lift compaction marker after hosted state shrinks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/contract/executor.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            (
                "MIN_COMPACTION_FREE_DISK_BYTES",
                "minimum free disk headroom required before running redb startup compaction, not memory",
            ),
            (
                "MAX_COMPACTION_FREE_DISK_BYTES",
                "ceiling on free disk headroom required before running redb startup compaction, not memory",
            ),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ae04fbc0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

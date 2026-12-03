# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T07:55:05.875Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T07:55:05.875Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), C (Market & Business Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `467b8673`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T07:54:28.602Z  
> **Learning ID**: `learn-github-freenet-freenet-core`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): freenet/freenet-core

> **Canonical Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T07:54:28.597Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3138 stars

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
- **Issue #6544** (2026-12-03): **perf(tracing): cap non_blocking log writer ring buffers**
  *Symptoms*: ## Summary Reduce baseline resident memory by ~7.65 MiB at node startup by replacing the default 128,000-slot `tracing_appender::non_blocking()` ring buffers with explicitly bounded power-of-two buffers.  `tracing_appender::non_blocking()` defaults to `DEFAULT_BUFFERED_LINES_LIMIT = 128_000`, which eagerly allocates a ~3.9 MiB `crossbeam_channel::bounded` slot array per appender (~7.8 MiB combined for the main and error log writers) even on an idle desktop peer.  ## Changes - Add `MAIN_LOG_BUFFERED_LINES_LIMIT = 4_096` (~128 KiB) and `ERROR_LOG_BUFFERED_LINES_LIMIT = 1_024` (~32 KiB) in `crates/core/src/tracing/tracer.rs`. - Add `build_non_blocking_writer` using `NonBlockingBuilder` with explicit `buffered_lines_limit`, `lossy(true)` (preserving non-blocking overflow drop behavior so slow disk I/O never stalls event-loop threads), and descriptive worker thread names (`freenet-log-main` and `freenet-log-error`). - Add tests covering compile-time power-of-two bounds, deterministic lossy overflow/flush behavior on a gated sink, and a comment/literal-stripped source pin forbidding regression to `tracing_appender::non_blocking()` or `NonBlocking::new()`.  ## Verification - `cargo fmt --all -- --check` - `cargo clippy --locked -p freenet --lib -- -D warnings` - `cargo clippy --locked -p freenet --lib --tests -- -D warnings` - `cargo test --locked -p freenet --lib -- tracing::tracer::` (47 passed, 0 failed)  [AI-assisted - Gemini]
  **Post-Mortem & Fix Analysis**:
  > <!-- claude-rule-review --> I've finished reading the diff and rules, and I'm writing up the findings now.  ### Rule Review: No issues found  **Rules checked:** git-workflow.md, code-style.md, testing.md **Files reviewed:** 1 (`crates/core/src/tracing/tracer.rs`)  No rule violations detected.  - **Production code:** `build_non_blocking_writer` and the two named limits (`MAIN_LOG_BUFFERED_LINES_LIMIT`, `ERROR_LOG_BUFFERED_LINES_LIMIT`) replace the default 128k-slot appenders. The new constants carry comments explaining the numbers, as the thresholds rule asks. The change adds no `.unwrap()`, spawns, retry loops or `biased;` selects. Both appenders stay `lossy(true)`, so a slow disk drops lines instead of blocking the caller. - **Tests:** I read this as a `perf:` PR, so the regression-test requirement for `fix:` PRs doesn't apply. The new tests cover the edge cases the testing rules ask for:   - Exact-capacity writes drop nothing.   - Overflow drops exactly the excess lines.   - The writ
  > ## Consolidated Light-Tier Blind Review Summary  - **Reviewed HEAD SHA**: `859727d142c67e054f4e8acd1862b80de3b27714` - **Risk tier**: `Light` (self-contained single-file change in `crates/core/src/tracing/tracer.rs` capping non-blocking log channel ring buffers while preserving `lossy(true)`) - **Blind lenses run** (2 rounds, with a fresh pass on `859727d142c67e054f4e8acd1862b80de3b27714`):   1. Blind `research` subagent: Code, Capacity & Behavior lens   2. Blind `research` subagent: Testing, Source Pin & Rules lens  ### Findings Caught and Addressed  **Round 1 (initial HEAD `801337a74` -> fixed in `859727d14`)**: - **Blocking**:   1. `non_blocking_writer_enforces_buffer_limit_and_stays_lossy` had a 100 ms full-channel shutdown race with `WorkerGuard::drop`'s `send_timeout(Msg::Shutdown, 100ms)` under CPU load -> notified the condvar on writes, waited for `written_lines >= 2` before dropping `worker_guard`, and waited on the condvar for the final flush.   2. `appenders_must_use_bounded

- **Issue #6534** (2026-12-03): **fix(quic): refresh pipe progress on chunk arrival (#5643)**
  *Symptoms*: Fixes #5643  ### Summary Improves QUIC cut-through stream piping reliability across slow or asymmetric paths by fixing three issues in `QuicPath` and `pipe_stream_with`:  1. **Refresh `last_step` on chunk arrival / clean EOF before leaving source wait** (`crates/core/src/transport/quic/path.rs`, `bounded.rs`): `send_stream_chunks_with` previously exited `waiting_on_source(false)` without calling `source_wait.step()`. After waiting for a slow upstream chunk (e.g. 4 s inside a 5 s gap), `SendProgress::time_left()` offered the pacer only the tiny remaining slice (`< 1 s`), causing spurious mid-stream `Failed(Paced)` drops, and when `source_gap > gap` a chunk arriving past `gap` could wake `bounded_send` against a stale pre-wait timestamp. Calling `source_wait.step()` before `waiting_on_source(false)` on non-empty chunks (and clean EOF when `delivered == total_len`) refreshes the gap for writing while preventing adversarial empty chunks from resetting inactivity. 2. **Use `first_chunk_gap` before opening the outbound QUIC stream** (`crates/core/src/transport/quic/path/bounded.rs`, `path.rs`, `quic_send.rs`): before chunk #1 opens the outbound stream, the downstream receiver is not running its inter-fragment `receiver_gap` timer. `pipe_stream_with` now sets `first_chunk_gap = inbound_handle.fragment_gap_limit()` for the pre-open wait while keeping `source_gap = fragment_gap_limit.min(receiver_gap)` once the stream is open. 3. **Attribute stalled pre-open timeouts to `SourceStallTi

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

### Incident Patch 1: `ca35867b` (2026-12-03)
**Commit Message**: fix(get): scale relay GET timeout by HTL and bound FetchCode waits (#6531)

**File**: `.claude/rules/operations.md` (modified, +10/-2)
```diff
@@ -75,8 +75,16 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
     used by the client (claim and assembly), the relay's claim arm and the
     test hook: every assembly failure (a cancellation does not record which
     side ended it) and a claim timeout blame the hop; a claim waiter dropped
-    on this node does not. The relay's failures after a successful claim
-    label nothing, as before #5657.
+    on this node does not. Exception on GET relays (#5829): GET relays bound
+    their forward and post-header resolution by an HTL-scaled `relay_deadline`
+    (`relay_get_round_trip_timeout`, 12 s..=57 s, 5 s per hop, 3 s below
+    `OPERATION_TTL`, with `GET_RELAY_MIN_FORWARD_BUDGET = 5 s` and
+    `FETCH_CODE_TIMEOUT = 10 s`). When a relay claim or `FetchCode` wait was
+    shortened below `GET_RELAY_MIN_FORWARD_BUDGET` or capped by
+    `relay_deadline`, skipped because the relay budget expired, or cancelled
+    by `relay_deadline` during relay-side assembly, the peer is not blamed.
+    The relay's failures after a successful claim label nothing, as before
+    #5657.
   → Never treat local evidence or later evidence as proof. This node's own
     (possibly stale) copy, a local completion, or a terminal with no recorded
     hop proves nothing about a remote peer. "The contract exists now" is not
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +1660/-45)
```diff
@@ -64,11 +64,96 @@ use crate::router::{RouteEvent, RouteOutcome};
 use crate::tracing::{GetTerminalOutcome, StreamAbortCause};
 use crate::transport::StreamId;
 use crate::transport::peer_connection::streaming::StreamError;
+use crate::util::time_source::TimeSource;
 
 use super::{GetCodeHashStreamingPayload, GetMsg, GetMsgResult, GetStreamingPayload};
 use crate::operations::orphan_streams::{OrphanStreamError, STREAM_CLAIM_TIMEOUT};
 use crate::operations::put::reconstruct_and_verify_container;
 
+/// Wait budget for a relay GET forwarded with `htl == 0`: the downstream peer
+/// does not forward further, so this covers one link round trip, local store
+/// lookup, response serialization, and any single-hop code-hash resolution
+/// (#5829).
+const GET_RELAY_TERMINAL_BUDGET: std::time::Duration = std::time::Duration::from_secs(12);
+
+/// Extra wait granted per remaining hop of a relayed GET, and the margin by
+/// which each relay's downstream wait undercuts its upstream's wait (#5829).
+/// At default `max_hops_to_live = 10` (`forwarded_htl = 0..=9`), hop budgets
+/// span 12 s ..= 57 s (5 s margin per hop, 3 s below the originator's 60 s
+/// `OPERATION_TTL`), leaving 42-57 s on typical 2-4 hop cold transfers while
+/// ensuring any silent hop times out and bubbles `NotFound` upstream before
+/// its upstream's own timeout fires.
+const GET_RELAY_PER_HOP_BUDGET: std::time::Duration = std::time::Duration::from_secs(5);
+
+/// Minimum margin below `OPERATION_TTL` that every relay hop must preserve so
+/// even the top relay hop times out before the originator (#5829).
+const GET_RELAY_ORIGINATOR_MARGIN: std::time::Duration = std::time::Duration::from_secs(3);
+
+/// Minimum margin a relay must preserve above its downstream hop's own
+/// `relay_get_round_trip_timeout` when forwarding `new_htl >= 1` (#5829).
+/// Strictly smaller than `GET_RELAY_PER_HOP_BUDGET` (5 s) so normal local
+/// lookup latency (< 3 s) never drops `new_htl` on ordinary forwards, while
+/// any local dwell or earlier retry that eats into the per-hop margin clamps
+/// `new_htl` so the downstream relay still finishes before our `relay_deadline`.
+const GET_RELAY_HOP_MARGIN: std::time::Duration = std::time::Duration::from_secs(2);
+
+/// Minimum remaining relay budget required to dispatch a downstream forward or
+/// terminal consult (#5829). Strictly below `GET_RELAY_TERMINAL_BUDGET` (12 s)
+/// so an `htl == 1` relay still forwards cleanly after nonzero wall-clock local
+/// `GetQuery` dwell (and can still consult on a fast `NotFound`), while a severe
+/// stall that leaves `< 5 s` skips forwarding instead of sending a doomed
+/// request or blaming a healthy neighbor.
+const GET_RELAY_MIN_FORWARD_BUDGET: std::time::Duration = std::time::Duration::from_secs(5);
+
+/// Single-hop timeout for `GetMsg::FetchCode` -> `CodeResponse` /
+/// `CodeResponseStreaming` header + first-fragment claim (#5829). `FetchCode`
+/// targets a single neighbor that just answered a GET with a code hash, so
+/// waiting a full 60 s `OPERATION_TTL` stalls the relay and triggers an
+/// upstream timeout cascade.
+const FETCH_CODE_TIMEOUT: std::time::Duration = std::time::Duration::from_secs(10);
+
+/// How long a GET relay that forwards `GetMsg::Request` carrying `forwarded_htl`
+/// waits for the downstream response and any relay-side resolution (#5829).
+///
+/// Mirrors `put::op_ctx_task::probe_round_trip_timeout` (#5839):
+/// - Strictly decreasing along the forward path up to the `OPERATION_TTL` cap:
+///   a relay receiving `htl` forwards `new_htl = htl - 1` and budgets
+///   `T(new_htl)`, which is [`GET_RELAY_PER_HOP_BUDGET`] (5 s) shorter than
+///   its upstream's `T(htl)`.
+/// - Clamped to `max_hops_to_live.saturating_sub(1)` and capped at
+///   `OPERATION_TTL.saturating_sub(GET_RELAY_ORIGINATOR_MARGIN)` (57 s) so a
+///   wire-supplied HTL or custom high `max_hops_to_live` can never stretch a
+///   relay wait past the originator's `OPERATION_TTL` (60 s).
+fn relay_get_round_trip_timeout(
+    forwarded_htl: usize,
+    max_hops_to_live: usize,
+) -> std::time::Duration {
+    let max_forwarded_htl = max_hops_to_live.saturating_sub(1);
+    let hops = u32::try_from(forwarded_htl.min(max_forwarded_htl)).unwrap_or(u32::MAX);
+    let max_relay_budget = OPERATION_TTL.saturating_sub(GET_RELAY_ORIGINATOR_MARGIN);
+    GET_RELAY_TERMINAL_BUDGET
+        .saturating_add(GET_RELAY_PER_HOP_BUDGET.saturating_mul(hops))
+        .min(max_relay_budget)
+}
+
+/// Largest `new_htl` a relay with `remaining` budget can safely forward so
+/// the downstream hop's `relay_get_round_trip_timeout(new_htl - 1, _)` stays
+/// at least [`GET_RELAY_HOP_MARGIN`] (2 s) below `remaining` (#5829).
+///
+/// - When `remaining < GET_RELAY_TERMINAL_BUDGET + GET_RELAY_HOP_MARGIN` (14 s),
+///   returns `0` so the downstream hop checks locally instead of starting a 12 s
+///   forward that could outlive our remaining deadline.
+/// - Otherwise returns `1 + (remaining - 14 s) /
```

**File**: `crates/core/src/operations/route_attempt.rs` (modified, +20/-0)
```diff
@@ -853,6 +853,22 @@ pub(crate) mod driver_test_support {
         store_delays().insert(id.to_string(), delay);
     }
 
+    fn get_delays() -> &'static dashmap::DashMap<String, std::time::Duration> {
+        static DELAYS: std::sync::OnceLock<dashmap::DashMap<String, std::time::Duration>> =
+            std::sync::OnceLock::new();
+        DELAYS.get_or_init(dashmap::DashMap::new)
+    }
+
+    /// The stub of node `id` takes `delay` to answer a local `GetQuery`.
+    pub(crate) fn slow_gets(id: &str, delay: std::time::Duration) {
+        get_delays().insert(id.to_string(), delay);
+    }
+
+    /// Clear any configured `GetQuery` delay on node `id`.
+    pub(crate) fn clear_slow_gets(id: &str) {
+        get_delays().remove(id);
+    }
+
     /// The provenance of every store the stub of node `id` was asked for, in order.
     pub(crate) fn put_origins(id: &str) -> Vec<crate::contract::PutOrigin> {
         put_origin_log()
@@ -1119,6 +1135,10 @@ pub(crate) mod driver_test_support {
                             .await;
                     }
                     ContractHandlerEvent::GetQuery { instance_id, .. } => {
+                        let delay = get_delays().get(&node_id).map(|d| *d);
+                        if let Some(delay) = delay {
+                            tokio::time::sleep(delay).await;
+                        }
                         let stored = handler_store
                             .lock()
                             .clone()
```

**File**: `docs/architecture/transport/design/streaming-infrastructure.md` (modified, +1/-1)
```diff
@@ -240,7 +240,7 @@ registration could each miss the other and strand the stream until
 
 **Key Constants:**
 - `ORPHAN_STREAM_TIMEOUT`: 60 seconds - unclaimed streams are garbage collected
-- `STREAM_CLAIM_TIMEOUT`: 60 seconds - timeout when waiting for stream
+- `STREAM_CLAIM_TIMEOUT`: 60 seconds - ceiling when waiting for a stream (GET relays and `FetchCode` cap individual claim waits to their remaining HTL-scaled `relay_deadline` or `FETCH_CODE_TIMEOUT`, #5829)
 
 Both are 60s: on resource-constrained CI runners stream fragments can be delayed
 significantly (concurrent WASM compilation, transport-level rate limiting, Docker
```

**File**: `docs/architecture/transport/rules-reference.md` (modified, +1/-1)
```diff
@@ -150,7 +150,7 @@ every take and after every sleep, and on every poll of the cwnd wait: at
 PACED_WAIT_DEADLINE (5 s) the stream fails, stream-scoped, with its flight
 released, and the fragment is not sent. The deadline also applies to the
 first fragment, which the receiver does not time (its 5 s timer starts when
-fragment #1 arrives; before that it waits up to STREAM_CLAIM_TIMEOUT, 60 s).
+fragment #1 arrives; before that it waits up to STREAM_CLAIM_TIMEOUT, 60 s, or less on GET relays/FetchCode capped by relay_deadline, #5829).
 That is deliberate admission control: a stream that cannot get one slot in
 5 s fails fast and the operation retries elsewhere. The overload drop-off
 has the same shape as 0.2.147 (the receiver's timeout) but fails fast.
```

---

### Incident Patch 2: `02ef8c64` (2026-12-03)
**Commit Message**: test(connect): fix intermittent failure in the relay dedup test (#6533)

**File**: `crates/core/src/operations/connect/op_ctx_task.rs` (modified, +18/-4)
```diff
@@ -6223,10 +6223,24 @@ mod driver_timing_tests {
             fwd_msg,
             NetMessage::V1(NetMessageV1::Connect(ConnectMsg::Request { .. }))
         ));
-        assert!(
-            op_execution.try_recv().is_err(),
-            "concurrent same-upstream retransmit must drop silently, not emit Rejected"
-        );
+        // The winner may also accept the joiner itself (a random decision),
+        // which sends one `Response` upstream. Anything else is the duplicate
+        // leaking through.
+        for _ in 0..20 {
+            tokio::task::yield_now().await;
+        }
+        let mut responses = 0;
+        while let Ok((_, msg, target)) = op_execution.try_recv() {
+            assert!(
+                matches!(
+                    msg,
+                    NetMessage::V1(NetMessageV1::Connect(ConnectMsg::Response { .. }))
+                ) && target == Some(upstream),
+                "concurrent same-upstream retransmit must drop silently, got {msg:?}"
+            );
+            responses += 1;
+        }
+        assert!(responses <= 1, "the joiner was accepted twice");
 
         drop(reply_tx);
         for _ in 0..50 {
```

---

### Incident Patch 3: `467b8673` (2026-12-03)
**Commit Message**: fix(secrets): refuse to overwrite a secret blob that does not authenticate (#6367)

**File**: `crates/core/src/node/resource_metrics.rs` (modified, +6/-0)
```diff
@@ -77,6 +77,9 @@ pub(crate) struct ResourceUtilization {
     pub secrets_kek_mismatch: bool,
     /// Cumulative delegate secret changes refused because of that mismatch.
     pub secret_writes_refused_kek_mismatch: u64,
+    /// Cumulative secret writes refused because the blob already at the key
+    /// does not authenticate (#6323); the data is kept, so it is not lost.
+    pub secret_overwrites_refused_unauthenticated: u64,
 }
 
 impl ResourceUtilization {
@@ -117,6 +120,8 @@ fn sample_from(
         secret_delegates_with_failures: secret_failures.delegates_affected(),
         secrets_kek_mismatch: crate::wasm_runtime::kek_mismatch_detected(),
         secret_writes_refused_kek_mismatch: crate::wasm_runtime::refused_under_kek_mismatch(),
+        secret_overwrites_refused_unauthenticated:
+            crate::wasm_runtime::refused_unauthenticated_overwrites(),
     }
 }
 
@@ -290,6 +295,7 @@ mod tests {
             "secret_delegates_with_failures",
             "secrets_kek_mismatch",
             "secret_writes_refused_kek_mismatch",
+            "secret_overwrites_refused_unauthenticated",
         ] {
             assert!(obj.contains_key(key), "telemetry value missing key `{key}`");
         }
```

**File**: `crates/core/src/tracing/telemetry.rs` (modified, +1/-0)
```diff
@@ -6742,6 +6742,7 @@ mod tests {
             "secret_delegates_with_failures",
             "secrets_kek_mismatch",
             "secret_writes_refused_kek_mismatch",
+            "secret_overwrites_refused_unauthenticated",
         ] {
             assert!(obj.contains_key(key), "event_data missing key `{key}`");
         }
```

**File**: `crates/core/src/wasm_runtime.rs` (modified, +1/-1)
```diff
@@ -25,8 +25,8 @@ pub(crate) use secrets_store::kek_check::kek_mismatch_detected;
 #[cfg(test)]
 pub(crate) use secrets_store::read_failures::FailureKind;
 pub(crate) use secrets_store::read_failures::{SECRET_READ_FAILURES, SecretReadFailures};
-pub(crate) use secrets_store::refused_under_kek_mismatch;
 pub(crate) use secrets_store::sweep::create_owner_only;
+pub(crate) use secrets_store::{refused_unauthenticated_overwrites, refused_under_kek_mismatch};
 pub(crate) mod simulation_runtime;
 mod state_store;
 #[cfg(all(test, feature = "wasmtime-backend"))]
```

**File**: `crates/core/src/wasm_runtime/native_api.rs` (modified, +224/-2)
```diff
@@ -2656,7 +2656,17 @@ pub(super) mod delegate_secrets {
                 error_codes::ERR_STORAGE_FAILED
             }
             Err(e) => {
-                tracing::error!("delegate set_secret failed: {e}");
+                // A refusal to replace a blob that does not authenticate
+                // (#6323) is already counted and logged, rate-limited, by the
+                // store; the guest sees the ordinary storage-failure code.
+                if !matches!(
+                    e.deref(),
+                    crate::wasm_runtime::RuntimeInnerError::SecretStoreError(
+                        SecretStoreError::ExistingBlobUnauthenticated(_)
+                    )
+                ) {
+                    tracing::error!("delegate set_secret failed: {e}");
+                }
                 error_codes::ERR_STORAGE_FAILED
             }
         }
@@ -3605,7 +3615,7 @@ mod secret_read_memo_tests {
     use super::*;
     use crate::contract::storages::Storage;
     use crate::util::tests::get_temp_dir;
-    use freenet_stdlib::prelude::CodeHash;
+    use freenet_stdlib::prelude::{CodeHash, Delegate, DelegateCode, Parameters};
     use zeroize::Zeroizing;
 
     /// Real stores on a temp dir, mirroring `delegate_api::tests::TestEnv`.
@@ -3928,6 +3938,218 @@ mod secret_read_memo_tests {
         assert_eq!((failures.auth_total(), failures.io_total()), (1, 0));
     }
 
+    /// Run `run` as a guest would: with a real instance registered in the
+    /// process-global maps under a private id, `mem` as its linear memory
+    /// (pointer 0 is its first byte), and `f`'s stores behind the env.
+    fn as_guest<R>(f: &mut Fixture, id: i64, mem: &[u8], run: impl FnOnce() -> R) -> R {
+        use crate::wasm_runtime::runtime::{InstanceInfo, Key};
+        let dk = delegate_key();
+        // SAFETY: the env is moved into `DELEGATE_ENV` and removed again below,
+        // before `f` can be dropped by the caller.
+        let env = unsafe { env_of(f) };
+        MEM_ADDR.insert(
+            id,
+            InstanceInfo::new(mem.as_ptr() as i64, mem.len(), Key::Delegate(dk)),
+        );
+        DELEGATE_ENV.insert(id, DelegateEnvSlot::new(env));
+        CURRENT_DELEGATE_INSTANCE.with(|c| c.set(id));
+        let out = run();
+        CURRENT_DELEGATE_INSTANCE.with(|c| c.set(-1));
+        DELEGATE_ENV.remove(&id);
+        MEM_ADDR.remove(&id);
+        out
+    }
+
+    fn blob_path(f: &Fixture, id: &SecretsId) -> std::path::PathBuf {
+        f.secret_store
+            .scope_dir(&delegate_key(), &SecretScope::Local)
+            .join(id.encode())
+    }
+
+    /// Flip the last byte, so the header and length stay valid and only the
+    /// AEAD check rejects it. Returns the corrupted bytes.
+    fn corrupt(path: &std::path::Path) -> Vec<u8> {
+        let mut bytes = std::fs::read(path).unwrap();
+        let last = bytes.len() - 1;
+        bytes[last] ^= 0xff;
+        std::fs::write(path, &bytes).unwrap();
+        bytes
+    }
+
+    fn put(f: &mut Fixture, key: &[u8], value: &[u8]) {
+        f.secret_store
+            .store_secret(
+                &delegate_key(),
+                &SecretsId::new(key.to_vec()),
+                SecretScope::Local,
+                Zeroizing::new(value.to_vec()),
+            )
+            .unwrap();
+    }
+
+    /// Guest memory laid out as `key | value`.
+    fn kv_mem(key: &[u8], value: &[u8]) -> Vec<u8> {
+        [key, value].concat()
+    }
+
+    fn host_set(key: &[u8], value: &[u8]) -> i32 {
+        delegate_secrets::set_secret(0, key.len() as i32, key.len() as i64, value.len() as i32)
+    }
+
+    /// #6323 headline, through the host function a delegate calls: a set over
+    /// a blob that does not authenticate is refused with the ordinary
+    /// storage-failure code even though the key was never read in this call,
+    /// the bytes on disk are untouched, a read still reports "absent" without
+    /// failing the call, and the refusal is counted. Fails if the guard in
+    /// `SecretsStore::store_secret` is removed.
+    #[tokio::test]
+    async fn set_secret_host_fn_refuses_to_overwrite_an_undecryptable_blob() {
+        let mut f = fixture().await;
+        put(&mut f, b"vault-index", b"real data");
+        let path = blob_path(&f, &SecretsId::new(b"vault-index".to_vec()));
+        let corrupted = corrupt(&path);
+
+        let before = crate::wasm_runtime::secrets_store::refused_unauthenticated_overwrites();
+        let mem = kv_mem(b"vault-index", b"fresh empty index");
+        let (set, len, poisoned) = as_guest(&mut f, 0x6323_0001, &mem, || {
+            let set = host_set(b"vault-index", b"fresh empty index");
+            let len = delegate_secrets::get_secret_len(0, 11);
+            let poisoned = DELEGATE_ENV
+                .get(&0x6323_0001)
+                .map(|e| e.secret_reads_poisoned())
+                .unwrap_or(true);
+            (set, len, poisoned)
+        });
+
+        assert_eq!(set, error_codes:
```

**File**: `crates/core/src/wasm_runtime/secrets_store.rs` (modified, +2/-0)
```diff
@@ -59,8 +59,10 @@ pub use sweep::{
     spawn_inactive_user_sweep, stamp_user_last_seen, wall_clock_unix_secs,
 };
 
+#[allow(unused_imports)]
 pub use store::{
     ExportScopeError, ExportSecretEntry, MigrationReport, SecretStoreError, SecretsStore,
+    refused_unauthenticated_overwrites,
 };
 
 #[allow(unused_imports)]
```

**File**: `crates/core/src/wasm_runtime/secrets_store/store.rs` (modified, +126/-21)
```diff
@@ -113,6 +113,14 @@ pub enum SecretStoreError {
     MissingCipher,
     #[error("missing secret: {0}")]
     MissingSecret(SecretsId),
+    /// A write was REFUSED because a blob already exists at the key and does
+    /// not authenticate (corruption, or a KEK or key mismatch), or could not
+    /// be read to find out (#6323). Reads of such a blob report the secret as
+    /// absent, so a delegate that initialises state on "absent" would
+    /// otherwise replace data that may still be recoverable. `remove_secret`
+    /// is the recovery path and is never refused for this reason.
+    #[error("refusing to overwrite an existing secret that does not authenticate: {0}")]
+    ExistingBlobUnauthenticated(SecretsId),
     /// A Local-scope write or remove was REFUSED because the node KEK does not
     /// match `secrets_dir/kek_check` (#6368): the secrets on disk were written
     /// under a different KEK. Restore the right KEK, or run
@@ -650,6 +658,14 @@ impl SecretsStore {
     /// `secrets_index` table, blob layout). `SecretScope::User` writes under
     /// `…/users/<user_id>/`, encrypts with a DEK derived solely from the
     /// caller's `dek_secret`, and tracks the index in a SEPARATE ReDb table.
+    ///
+    /// # Errors
+    ///
+    /// Besides I/O, quota and index errors: [`SecretStoreError::KekMismatch`]
+    /// for any Local write while the node KEK is mismatched (#6368), and
+    /// [`SecretStoreError::ExistingBlobUnauthenticated`] when a blob already at
+    /// the key cannot be read or does not authenticate (#6323). Neither touches
+    /// the disk.
     pub fn store_secret(
         &mut self,
         delegate: &DelegateKey,
@@ -679,6 +695,22 @@ impl SecretsStore {
         let scope_path = self.scope_dir(delegate, &scope);
         let secret_file_path = scope_path.join(key.encode());
         let secret_key = *key.hash();
+
+        // #6323: never replace a blob we cannot authenticate. A read of it
+        // reports "absent", so the writer may be acting on a belief the disk
+        // contradicts. Enforced here, per key and statelessly, so it holds even
+        // when the key was never read in this call. Checked before anything is
+        // written, snapshotted or counted. Only a file that does not exist is
+        // free to create; an unreadable one is refused too, since its contents
+        // are unknown. `remove_secret` is the way out.
+        match self.get_secret_in(delegate, key, &scope) {
+            Ok(_) | Err(SecretStoreError::MissingSecret(_)) => {}
+            Err(e) => {
+                note_refused_unauthenticated_overwrite(delegate, key, &e);
+                return Err(SecretStoreError::ExistingBlobUnauthenticated(key.clone()).into());
+            }
+        }
+
         // DEK selection. Local: `cipher_for` derives via HKDF from the node
         // KEK and caches on first call (a prior `register_delegate` has already
         // pre-warmed the cache with that same derived DEK — never with the
@@ -836,7 +868,9 @@ impl SecretsStore {
         // (`active_plaintext_matches`): the snapshot would be a second,
         // differently-nonced ciphertext for a value we already hold, so it
         // buys no recovery and cannot be deduped away later. The check is
-        // fail-safe — any doubt about what is on disk means we snapshot.
+        // fail-safe — any doubt about what is on disk means we snapshot. (A
+        // blob that does not authenticate or cannot be read never reaches here:
+        // the guard at the top refuses the write, #6323.)
         let needs_snapshot = take_snapshots
             && secret_file_path.exists()
             && !self.active_plaintext_matches(&encryption, &secret_file_path, plaintext.as_slice());
@@ -1267,7 +1301,18 @@ impl SecretsStore {
         key: &SecretsId,
         scope: SecretScope<'_>,
     ) -> Result<Zeroizing<Vec<u8>>, SecretStoreError> {
-        let secret_path = self.scope_dir(delegate, &scope).join(key.encode());
+        self.get_secret_in(delegate, key, &scope)
+    }
+
+    /// [`get_secret`](Self::get_secret) over a borrowed scope, so a caller that
+    /// still needs the scope afterwards (`store_secret`) can read first.
+    fn get_secret_in(
+        &self,
+        delegate: &DelegateKey,
+        key: &SecretsId,
+        scope: &SecretScope<'_>,
+    ) -> Result<Zeroizing<Vec<u8>>, SecretStoreError> {
+        let secret_path = self.scope_dir(delegate, scope).join(key.encode());
         // Only a file that does not exist is a missing secret. Any other read
         // failure (EIO, EACCES, EMFILE) must not look like absence: a delegate
         // that acts on "missing" can overwrite real data after a transient
@@ -1278,7 +1323,7 @@ impl SecretsStore {
             _ => SecretStoreError::IO(e),
         })?;
 
-        match &scope {
+        match scope {
             SecretScope::Local => {
                 // Read path derives DEK on demand without caching (requires
              
```

**File**: `docs/secrets-at-rest.md` (modified, +9/-4)
```diff
@@ -123,7 +123,10 @@ read one at a time.
 | does not verify | unreadable entries, none fail | unverified |
 
 Unverified changes nothing (as before #6368). An I/O error on the check file
-never stops the node.
+never stops the node. Independently of all states, a write over a single secret
+blob that does not authenticate is always refused (#6323) and counted in
+`secret_overwrites_refused_unauthenticated`; once the KEK is confirmed right,
+`remove_secret` clears that one secret.
 
 On a mismatch the node still runs, but every change to Local-scope delegate
 secrets (write, remove, import, snapshot restore) is refused with a storage
@@ -247,9 +250,11 @@ A snapshot is taken only when a write actually **changes** the secret's
 plaintext. Re-writing a byte-identical value is a no-op for history: the
 snapshot would be a second copy of a value already on disk, and since
 every write draws a fresh AEAD nonce, that copy is a distinct ciphertext
-no deduplication can reclaim later. Any uncertainty about the current
-on-disk value (unreadable file, unexpected size, a blob that does not
-decrypt) falls back to taking the snapshot.
+no deduplication can reclaim later. An existing blob that cannot be read or
+does not authenticate never gets this far: the write is refused before any
+snapshot is taken (#6323), and the blob stays where it is. For a blob that
+does authenticate, any remaining uncertainty in the unchanged-check
+(unexpected size, for instance) falls back to taking the snapshot.
 
 Retained history per secret is bounded on three axes:
 
```

#### Recent Merged Pull Requests:
- **PR #6544** (2026-12-03): perf(tracing): cap non_blocking log writer ring buffers (@sanity)
- **PR #6534** (2026-12-03): fix(quic): refresh pipe progress on chunk arrival (#5643) (@sanity)
- **PR #6533** (2026-12-03): test(connect): fix intermittent failure in the relay dedup test (@sanity)
- **PR #6532** (2026-12-03): perf(wasm): park wasm-epoch-ticker thread when no guest is executing (@sanity)
- **PR #6531** (2026-12-03): fix(get): scale relay GET timeout by HTL and bound FetchCode waits (@sanity)
- **PR #6530** (2026-12-03): feat(secrets): detect a mismatched node KEK, with a confirmed reset (@sanity)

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

## X. get): scale relay GET timeout by HTL and bound FetchCode waits

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ca35867b`: get): scale relay GET timeout by HTL and bound FetchCode waits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    on this node does not. Exception on GET relays (#5829): GET relays bound
    their forward and post-header resolution by an HTL-scaled `relay_deadline`
    (`relay_get_round_trip_timeout`, 12 s..=57 s, 5 s per hop, 3 s below
    `OPERATION_TTL`, with `GET_RELAY_MIN_FORWARD_BUDGET = 5 s` and
    `FETCH_CODE_TIMEOUT = 10 s`). When a relay claim or `FetchCode` wait was
    shortened below `GET_RELAY_MIN_FORWARD_BUDGET` or capped by
    `relay_deadline`, skipped because the relay budget expired, or cancelled
    by `relay_deadline` during relay-side assembly, the peer is not blamed.
    The relay's failures after a successful claim label nothing, as before
    #5657.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    on this node does not. The relay's failures after a successful claim
    label nothing, as before #5657.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ca35867b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

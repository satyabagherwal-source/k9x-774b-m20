# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T09:32:07.915Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T09:32:07.915Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `e9524dd9`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T09:31:57.995Z  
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
> **Harvest Timestamp**: 2026-12-10T09:31:57.989Z  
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
- **Issue #6768** (2026-12-10): **fix(get): recover via another route when a streamed GET is cancelled mid-transfer (#6756)**
  *Symptoms*: ## Problem  Addresses failure mode (a) in #6756: a large streamed GET that loses a relay or peer mid-transfer (`stream assembly: stream was cancelled`) previously failed instead of re-issuing the GET via another route.  Two root causes in `crates/core/src/operations/get/op_ctx_task.rs` caused mid-stream cancellations to fail:  1. **Shared routing retry budget exhaustion**: `drive_get_with_assembly_retry` and `resolve_originator_code_hash` called `driver.advance()`, sharing `driver.retries` (`MAX_RETRIES = 3`) with the blind routing-search loop. When earlier probes spent `MAX_RETRIES` before a responder started streaming (as in #6756 Run 1), a single mid-stream cancellation exhausted immediately with zero stream-recovery attempts even when dozens of ring peers remained untried. 2. **Failed stream first hop was not excluded on retry**: Neither `drive_get_with_assembly_retry` nor `resolve_originator_code_hash` recorded the failing `peer_addr` in `first_hop_exclusions()`. On nodes where the loopback relay ranks primarily by ring distance (e.g. `prediction_active=false`), when a deeper relay dropped mid-stream while the direct link to the first-hop relay stayed connected, the retry re-selected the exact same first-hop relay instead of switching to another route. `fallback_target()` also re-pinned `asked_hops` ahead of never-asked ring peers.  ## Solution  - Added `GetRetryDriver::advance_after_stream_failure` granting a bounded stream-assembly recovery budget (`MAX_STREAM_ASSEMBLY

- **Issue #6767** (2026-12-10): **fix(test): make simulation_tests imply testing so fault injection is installed**
  *Symptoms*: ## Problem  Under plain `cargo test -p freenet --features simulation_tests --test simulation_smoke`, four tests fail every run: `test_latency_injection`, `test_fault_injection_bridge`, `test_topology_infrastructure` and `test_partition_injection_bridge`. They report that the fault injector saw no datagrams (`messages_sent: 0`) or that no topology snapshots arrived.  The simulation harness installs its packet-delivery fault callback (`SimNetwork::install_fault_delivery_callback`, `fault_injection_delivery_decision` in `testing_impl.rs`) under `cfg(any(test, feature = "testing"))`. `simulation_smoke` is gated only on `simulation_tests`, which did not imply `testing`. So with `simulation_tests` alone no callback is installed, `check_packet_delivery` falls through to `Deliver`, and fault injection silently does nothing.  CI always builds with `simulation_tests,testing`, so it never sees this. A contributor running the sims locally the obvious way does.  ## Approach  `simulation_tests` now implies `testing`. Every simulation hook (fault delivery, NAT model and the rest) lives under `testing`, so a simulation build without it is never what anyone wants.  The alternative was to add `required-features` to each sim test target. That leaves the same trap for any new target.  The feature set CI builds (`simulation_tests,testing`) is unchanged. No release build enables `simulation_tests`. If one ever did, the existing `TESTING_FEATURE_MARKER` build check would now flag it.  ## Testing  |
  **Post-Mortem & Fix Analysis**:
  > <!-- claude-rule-review --> ### Rule Review: No issues found  **Rules checked:** git-workflow.md, code-style.md, testing.md **Files reviewed:** 2  No rule violations detected.  - **Regression test:** The `fix:` PR adds `simulation_tests_feature_implies_testing_in_the_manifest`, which fails if `"testing"` is dropped from the `simulation_tests` feature list. It also adds a compile-time `const _` assertion on `freenet::TESTING_FEATURE`. That constant already exists at `crates/core/src/lib.rs:530` and `:535`. - **Test dependencies:** The manifest test uses `toml`, which is already a regular dependency of `crates/core` (`Cargo.toml:117`), so it needs no new dev-dependency. - **Test content:** The test uses no banned time, RNG or socket APIs. It has no `unwrap()`, only `expect()` with messages, and no `#[ignore]`. - **Documentation:** The testing rule still recommends `--features "simulation_tests,testing"`. That remains valid when `simulation_tests` implies `testing`, so nothing is stale. -
  > A light review of the guard tests found that the manifest check matched the whole line, so a trailing comment naming `testing` would pass. Fixed in 2e4f8a303: the check now parses `Cargo.toml` with `toml`. Verified: a manifest that names `testing` only in a comment now fails the test, and the real manifest passes. Clippy is clean.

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

### Incident Patch 1: `e9524dd9` (2026-12-10)
**Commit Message**: fix(test): make simulation_tests imply testing so fault injection is installed (#6767)

**File**: `crates/core/Cargo.toml` (modified, +5/-1)
```diff
@@ -408,7 +408,11 @@ test-network = ["dep:freenet-test-network"]
 bench = []  # Exposes internal test infrastructure for benchmarking
 bench_full = []  # Enables full benchmark suite (slow, ~78 min)
 # Feature to enable simulation integration tests (run separately with --test-threads=1)
-simulation_tests = ["dep:turmoil", "tokio/test-util"]
+# Implies `testing`: the simulation harness installs its fault-injection
+# delivery callback, NAT model and other hooks under `cfg(feature = "testing")`,
+# so with `simulation_tests` alone every fault-injection test ran against a
+# fault-free network and failed (plain `cargo test --features simulation_tests`).
+simulation_tests = ["testing", "dep:turmoil", "tokio/test-util"]
 # Feature to enable nightly-only tests (long-running, resource-intensive)
 nightly_tests = []
 # jemalloc heap profiling (unix only). Adds profiling support on top of the always-enabled jemalloc allocator.
```

**File**: `crates/core/tests/simulation_smoke.rs` (modified, +26/-0)
```diff
@@ -16,6 +16,32 @@ use freenet::dev_tool::SimNetwork;
 use std::collections::HashMap;
 use std::time::Duration;
 
+/// The simulation hooks (fault-delivery callback, NAT model and the rest) are
+/// compiled only with the library's `testing` feature. A `simulation_tests`
+/// build without it runs every fault-injection test against a fault-free
+/// network, so `simulation_tests` must imply `testing`. Checked at compile
+/// time: a build without it fails here instead of running fault-free.
+const _: () = assert!(
+    freenet::TESTING_FEATURE,
+    "simulation_tests was built without the `testing` feature"
+);
+
+/// CI always passes `simulation_tests,testing`, so the compile-time check above
+/// cannot see the implication being dropped from the manifest. Pin it there.
+#[test]
+fn simulation_tests_feature_implies_testing_in_the_manifest() {
+    let manifest = std::fs::read_to_string(concat!(env!("CARGO_MANIFEST_DIR"), "/Cargo.toml"))
+        .expect("read crates/core/Cargo.toml");
+    let manifest: toml::Table = manifest.parse().expect("parse crates/core/Cargo.toml");
+    let implied = manifest["features"]["simulation_tests"]
+        .as_array()
+        .expect("the simulation_tests feature is an array");
+    assert!(
+        implied.iter().any(|f| f.as_str() == Some("testing")),
+        "simulation_tests must list \"testing\": {implied:?}"
+    );
+}
+
 /// Helper to let tokio tasks run and process network messages.
 ///
 /// SimulationSocket uses VirtualTime internally for message delivery scheduling.
```

---

### Incident Patch 2: `e35ada17` (2026-12-10)
**Commit Message**: fix(get): recover via another route when a streamed GET is cancelled mid-transfer (#6756) (#6768)

**File**: `.claude/rules/operations.md` (modified, +32/-24)
```diff
@@ -46,9 +46,11 @@ upstream reply); GET/PUT/SUBSCRIBE share the retry driver. GET's
 client and sub-op drivers enter the loop via
 `get/op_ctx_task.rs::drive_get_with_assembly_retry`, which treats a
 post-terminal stream-assembly failure as a retryable attempt failure
-(#4345) — post-terminal side effects that can fail retryably belong in
-such a wrapper, never inside the loop's Terminal arm (pinned by
-`drive_retry_loop_terminal_arm_does_not_call_advance`).
+(#4345) and grants a bounded stream-recovery budget
+(`MAX_STREAM_ASSEMBLY_RETRIES`, `STREAM_RECOVERY_ROUTING_BUDGET`) plus
+first-hop exclusion for failed streams (#6756): post-terminal side effects
+that can fail retryably belong in such a wrapper, never inside the loop's
+Terminal arm (pinned by `drive_retry_loop_terminal_arm_does_not_call_advance`).
 
 ## Route-outcome labelling (#5657)
 
@@ -129,28 +131,33 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
     labelling, so it does not follow the kill switch: with retry diversity
     (#5660) the loopback relay's pick often differs from `current_target`, and
     the stream is registered under the hop it actually came from.
-  → GET retry diversity (#5660): the peers that answered NotFound in this
-    operation are excluded from the originator-loopback relay's own
-    first-hop pick only, handed over through `AttemptHopRegistry`, and are
-    never carried in the forwarded visited bloom. A relay also answers
-    NotFound when its own downstream send fails or its connection drops, so a
-    whole-path exclusion could cut a single-host contract off behind one
-    flapping peer. If the exclusions leave no candidate, the relay ignores
-    them. Once the driver's own guesses run out (rings of three peers or
-    fewer), `advance` chooses each remaining attempt's first hop itself and
-    pins it for the loopback relay (`fallback_target`), so the router's
-    ranking cannot reorder the choice. Every connected peer that failed once
-    without answering NotFound gets its second attempt before any
-    never-asked peer is tried, earliest-asked first: so with two such peers
-    and one attempt left the earlier-asked one wins, and with two such peers
-    a never-asked peer, even one that connected late, can go unasked. The
+  → GET retry diversity (#5660, #6756): the peers that answered NotFound in
+    this operation, as well as first hops whose streamed reply failed assembly
+    or code resolution (`failed_stream_hops`), are included in
+    `first_hop_exclusions()` (omitting an intentionally pinned fallback hop so
+    the relay's pin-not-excluded invariant holds) and handed to the
+    originator-loopback relay through `AttemptHopRegistry`; they are never
+    carried in the forwarded visited bloom. A relay also answers NotFound when
+    its own downstream send fails or its connection drops, so a whole-path
+    exclusion could cut a single-host contract off behind one flapping peer.
+    If the exclusions leave no candidate, the relay ignores them. Once the
+    driver's own guesses run out (rings of `retry_limit` peers or fewer: up to
+    3 for normal GETs, and up to 9 during bounded stream-assembly recovery),
+    `advance` chooses each remaining attempt's first hop itself and pins it
+    for the loopback relay (`fallback_target`), so the router's ranking cannot
+    reorder the choice. `fallback_target` picks in three tiers: (1) connected
+    peers that failed once without answering NotFound and without failing a
+    stream (earliest-asked first), (2) never-asked ring peers (excluding
+    `asked_hops` and `failed_stream_hops`), and (3) transient
+    `failed_stream_hops` (excluding `PayloadInvalid` and `Deserialize`) with
+    fewer than `FALLBACK_MAX_ASKS_PER_PEER` attempts as a last resort. The
     relay honours the pin only while the peer passes `first_hop_candidate`
     (connected and not transient; readiness is not enforced). A peer given
-    `FALLBACK_MAX_ASKS_PER_PEER` attempts is not chosen again and is
-    excluded from the relay's own pick, so after the guesses run out the
-    fallback re-asks each peer at most once. A local infra retry (a
-    callback dropped on this node, within `MAX_INFRA_RETRIES`) does not
-    count as an attempt on the peer; one beyond that budget does.
+    `FALLBACK_MAX_ASKS_PER_PEER` attempts is not chosen again and is excluded
+    from the relay's own pick, so after the guesses run out the fallback
+    re-asks each peer at most once. A local infra retry (a callback dropped on
+    this node, within `MAX_INFRA_RETRIES`) does not count as an attempt on the
+    peer; one beyond that budget does.
   → A client GET whose first hop's connection was closed for silence while
     it held an attempt (#6637) does not end when its retries run out.
     "Closed for silence" is recorded at the prune sites in `ring.rs`
@@ -171,7 +178,8 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
     third att
```

**File**: `.config/nextest.toml` (modified, +7/-0)
```diff
@@ -40,6 +40,13 @@ filter = "test(large_get_body_outlasting_relay_deadline_succeeds_through_relays_
 slow-timeout = { period = "300s", terminate-after = 2 }
 retries = 0
 
+# #6756: deterministic 5-node Turmoil simulation (fixed seed) cutting a relay
+# link mid-stream during a 1 MiB piped code-hash GET. No retries: deterministic
+# runs should fail immediately rather than being retried.
+[[profile.ci.overrides]]
+filter = "test(large_get_survives_mid_stream_relay_drop_6756)"
+retries = 0
+
 # #6237 merge-budget sims (non_settling_contract_is_bounded_by_merge_budget and
 # its _streaming variant): a 12-node / 2-gateway Turmoil simulation of 300
 # iterations with a quarter of contracts made non-settling, each run alone in a
```

**File**: `crates/core/src/node/testing_impl.rs` (modified, +269/-0)
```diff
@@ -11476,6 +11476,275 @@ mod tests {
         );
     }
 
+    /// #6756 (a): a large streamed GET survives a relay link going silent
+    /// mid-stream and completes via an alternative route.
+    ///
+    /// Deterministic 5-node topology (`G`, `O`, `A`, `M`, `H`):
+    /// - `O` (`+0.49`) connects only to `{A, G}` (partitioned from `M` and `H`).
+    /// - `A` (`+0.10`) connects to `{O, M, G}` (partitioned from `H`).
+    /// - `M` (`-0.04`) and `H` (`+0.01`) are closest to `key_loc`; `M` PUTs a
+    ///   1 MiB incompressible state with valid WASM code (which descends to `H`
+    ///   and stops there, so GETs use the piped `ResponseCodeHashStreaming`
+    ///   path).
+    /// - `O`'s first GET routes to its closest neighbor `A` (`0.10 < 0.30`),
+    ///   which forwards to `M` (`0.04 < 0.30`). After 256 KiB of QUIC data has
+    ///   crossed `A <-> M`, that link permanently drops all QUIC datagrams,
+    ///   cancelling `A`'s inbound stream and its piped stream to `O` while
+    ///   `O <-> A` remains connected.
+    /// - `O` must detect the cancelled stream, exclude `A` via
+    ///   `first_hop_exclusions`, re-issue the GET through `G -> H`, and store
+    ///   the full 1 MiB state.
+    #[test]
+    fn large_get_survives_mid_stream_relay_drop_6756() {
+        use crate::simulation::{FaultConfig, Partition};
+        const SEED: u64 = 0x6756_A000_0001;
+        const STATE_BYTES: usize = 1 << 20;
+        const CUT_AFTER_BYTES: u64 = 256 * 1024;
+        const NETWORK: &str = "large-get-mid-stream-drop-6756";
+
+        crate::config::GlobalRng::set_seed(SEED);
+
+        // Incompressible payload so wire compression cannot shrink it below
+        // CUT_AFTER_BYTES.
+        let mut x: u64 = 0x5EED_6756 | 1;
+        let mut state = Vec::with_capacity(STATE_BYTES + 8);
+        while state.len() < STATE_BYTES {
+            x ^= x << 13;
+            x ^= x >> 7;
+            x ^= x << 17;
+            state.extend_from_slice(&x.to_le_bytes());
+        }
+        state.truncate(STATE_BYTES);
+
+        // Valid WASM module without debug sections so holders answer with
+        // `ResponseCodeHashStreaming` piped through relays (0.2.175 path).
+        const PAD: usize = 128 * 1024;
+        let mut module = vec![0x00, 0x61, 0x73, 0x6d, 0x01, 0x00, 0x00, 0x00];
+        let name = b"pad";
+        let section_len = 1 + name.len() + PAD;
+        module.push(0x00);
+        let mut n = section_len;
+        loop {
+            let byte = (n & 0x7f) as u8;
+            n >>= 7;
+            if n == 0 {
+                module.push(byte);
+                break;
+            }
+            module.push(byte | 0x80);
+        }
+        module.push(name.len() as u8);
+        module.extend_from_slice(name);
+        module.extend(std::iter::repeat_n(0xA7u8, PAD));
+        assert!(crate::contract::wasm_is_valid_without_debug_sections(&module).is_ok());
+        let contract = ContractContainer::Wasm(ContractWasmAPIVersion::V1(WrappedContract::new(
+            Arc::new(ContractCode::from(module)),
+            Parameters::from(vec![0x56]),
+        )));
+        let key = contract.key();
+        let key_loc = Location::from(&key).as_f64();
+        let wrap = |v: f64| v.rem_euclid(1.0);
+
+        let gw_locs = [wrap(key_loc - 0.30)];
+        // 1 = Requester (O), 2 = RelayA (A), 3 = MidRelay (M), 4 = Holder (H)
+        let node_locs = [
+            wrap(key_loc + 0.49),
+            wrap(key_loc + 0.10),
+            wrap(key_loc - 0.04),
+            wrap(key_loc + 0.01),
+        ];
+
+        let rt = tokio::runtime::Builder::new_current_thread()
+            .enable_all()
+            .build()
+            .unwrap();
+        let (sim, gw, requester, relay_a, mid_relay, holder) = rt.block_on(async {
+            let mut sim = SimNetwork::new_with_peer_locations(
+                NETWORK, 10, 7, 6, 5, SEED, &gw_locs, &node_locs,
+            )
+            .await;
+            sim.with_udp_connect();
+            sim.enable_gateway_ack_version();
+            sim.with_streaming_threshold(64 * 1024);
+            sim.with_connect_backoff_base(Duration::from_secs(1));
+            sim.with_controlled_op_interval(Duration::from_secs(30));
+            sim.wait_for_join_convergence_before_ops(1.0, Duration::from_secs(120));
+
+            let labels = labels_in_order(&sim);
+            for label in &labels {
+                sim.with_node_transport_quic(label, "prefer");
+                sim.with_node_quic_data_percent(label, 100);
+            }
+            sim.with_quic_idle_timeout(Duration::from_secs(60));
+
+            let gw = NodeLabel::gateway(NETWORK, 0);
+            let requester = NodeLabel::node(NETWORK, 1);
+            let relay_a = NodeLabel::node(NETWORK, 2);
+            let mid_relay = NodeLabel::node(NETWORK, 3);
+            let holder = NodeLabel::node(NETWORK, 4);
+
+            // Prevent under-connected PUT forwarding from pushing the PUT past
+            // Mi
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +1323/-100)
```diff
@@ -560,6 +560,8 @@ async fn drive_client_get_inner(
         htl,
         tried,
         retries: 0,
+        retry_limit: MAX_RETRIES,
+        stream_assembly_retries: 0,
         current_target,
         attempt_visited: VisitedPeers::new(&client_tx),
         request_sent_at: None,
@@ -575,6 +577,7 @@ async fn drive_client_get_inner(
         ),
         terminal_hop: None,
         not_found_hops: Vec::new(),
+        failed_stream_hops: Vec::new(),
         last_reply_wrong_key: false,
         asked_hops: Vec::new(),
         guesses_exhausted: false,
@@ -1169,6 +1172,14 @@ struct GetRetryDriver<'a> {
     htl: usize,
     tried: Vec<std::net::SocketAddr>,
     retries: usize,
+    /// Current routing retry limit for `advance_to_next_peer`. Starts at
+    /// `MAX_RETRIES` (unchanged for normal GETs and absent contracts) and is
+    /// raised up to `MAX_STREAM_ASSEMBLY_RETRIES` times by
+    /// `advance_after_stream_failure` (#6756).
+    retry_limit: usize,
+    /// Number of stream-assembly failure recoveries already taken by this GET,
+    /// capped at `MAX_STREAM_ASSEMBLY_RETRIES` (#6756).
+    stream_assembly_retries: usize,
     current_target: PeerKeyLocation,
     attempt_visited: VisitedPeers,
     /// Wall-clock at the start of the most recent `build_request` call.
@@ -1227,6 +1238,14 @@ struct GetRetryDriver<'a> {
     /// exclusions (see `first_hop_exclusions`), so a retry starts from a
     /// different peer.
     not_found_hops: Vec<SocketAddr>,
+    /// First hops whose streamed reply failed assembly or code resolution,
+    /// paired with whether the hop may be re-asked as a last-resort fallback
+    /// (`false` for `PayloadInvalid` or `Deserialize`, such as corrupt bytes
+    /// or wrong key) (#6756). Included in `first_hop_exclusions()` so retries
+    /// prefer alternative routes, while kept separate from `not_found_hops` so
+    /// `fallback_target()` can still retry transient stream failures once
+    /// other routes are exhausted.
+    failed_stream_hops: Vec<(SocketAddr, bool)>,
     /// The last classified reply named a different contract than the one
     /// asked for; `retry_failure_label` consumes it. That hop is already in
     /// `not_found_hops` through `on_not_found_hop`, so retries skip it.
@@ -1632,6 +1651,7 @@ impl RetryDriver for GetRetryDriver<'_> {
             &self.instance_id,
             &mut self.tried,
             &mut self.retries,
+            self.retry_limit,
         ) {
             Ok((next_target, _next_addr)) if !self.guesses_exhausted => {
                 self.current_target = next_target;
@@ -1653,10 +1673,12 @@ impl RetryDriver for GetRetryDriver<'_> {
         // may re-ask the stalled peer while the guess moves on. So the guesses
         // can run out while a ring peer was never asked, or while a peer that
         // failed once could still answer. Guesses run out only once every ring
-        // peer was guessed, which within the retry budget means a ring of three
-        // peers or fewer. Rather than give up, spend the retry
-        // `advance_to_next_peer` already counted on one of those peers, chosen
-        // here and pinned rather than left to the relay's ranking.
+        // peer was guessed, which within `retry_limit` means rings of up to
+        // `MAX_RETRIES` peers on normal GETs (and up to `retry_limit` peers
+        // during bounded stream-assembly recovery). Rather than give up, spend
+        // the retry `advance_to_next_peer` already counted on one of those
+        // peers, chosen here and pinned rather than left to the relay's
+        // ranking.
         if matches!(
             reason,
             crate::tracing::GetExhaustionReason::NoRoutingCandidates
@@ -1758,6 +1780,13 @@ impl RetryDriver for GetRetryDriver<'_> {
     // candidate.
     fn first_hop_exclusions(&self) -> Vec<SocketAddr> {
         let mut exclusions = self.not_found_hops.clone();
+        for (addr, _) in &self.failed_stream_hops {
+            // Omit an intentionally pinned last-resort fallback hop so the
+            // loopback relay's `pin not in exclusions` invariant holds (#6756).
+            if self.first_hop_pin != Some(*addr) && !exclusions.contains(addr) {
+                exclusions.push(*addr);
+            }
+        }
         if self.guesses_exhausted {
             for (addr, asks) in &self.asked_hops {
                 if *asks >= FALLBACK_MAX_ASKS_PER_PEER && !exclusions.contains(addr) {
@@ -2005,39 +2034,125 @@ impl GetRetryDriver<'_> {
     ///
     /// A peer that has had `FALLBACK_MAX_ASKS_PER_PEER` attempts is not chosen
     /// again, which bounds how long a node whose only ring peer stalls keeps
-    /// retrying. A peer whose streamed reply then failed to assemble has had
-    /// one attempt and did not answer NotFound, so a stream-assembly retry past
-    /// this point can be pinned straight back to it (diversifying the #4345
-    /// assembly retry is out of scope here). Either way the p
```

---

### Incident Patch 3: `82bd043d` (2026-12-10)
**Commit Message**: fix(hosting): hold Tier-0 ceiling on UnregisterDelegate (#6765)

**File**: `crates/core/src/contract.rs` (modified, +129/-14)
```diff
@@ -1058,20 +1058,49 @@ fn contract_op_response_msg(
 /// `.claude/rules/bug-prevention-patterns.md`.
 ///
 /// `Weak`, not `Arc`: the hold map is a process global, and a strong reference
-/// there would keep a shut-down node's `OpManager` alive for the life of the
-/// process. In the in-process multi-node harness that means every node ever
-/// built. A hold that cannot upgrade has nothing left to release, because the
-/// `InterestManager` it would decrement went with the `OpManager`.
+/// there would keep a shut-down node alive for the life of the process. In the
+/// in-process multi-node harness that means every node ever built. Downgrading
+/// `interest_manager` and `ring` directly (both `Arc`-shared across
+/// `OpManager::clone()`) ties the closure to the node itself rather than a
+/// single `Arc<OpManager>` wrapper. A hold that cannot upgrade has nothing left
+/// to release, because the node's `InterestManager` and `Ring` are gone.
 pub(crate) fn delegate_interest_release_closure(
     op_manager: &std::sync::Arc<crate::node::OpManager>,
 ) -> crate::wasm_runtime::delegate_interest::InterestRelease {
-    let weak = std::sync::Arc::downgrade(op_manager);
+    let interest_manager = std::sync::Arc::downgrade(&op_manager.interest_manager);
+    let ring = std::sync::Arc::downgrade(&op_manager.ring);
     std::sync::Arc::new(move |key: &ContractKey| {
-        if let Some(op_manager) = weak.upgrade() {
-            op_manager.interest_manager.remove_local_client(key);
-            // The hosting half of the same demand (#4669): see
-            // `record_delegate_demand`, which registered it with the hold.
-            op_manager.ring.remove_delegate_subscription(key);
+        if let Some(interest_manager) = interest_manager.upgrade() {
+            interest_manager.remove_local_client(key);
+        }
+        // The hosting half of the same demand (#4669): see
+        // `record_delegate_demand`, which registered it with the hold.
+        if let Some(ring) = ring.upgrade() {
+            ring.remove_delegate_subscription(key);
+        }
+    })
+}
+
+/// The batch form of [`delegate_interest_release_closure`], for
+/// `UnregisterDelegate`'s discharge of every hold a delegate has (#6745).
+///
+/// Gives back the same two halves for each key, but the hosting half goes
+/// through `Ring::remove_delegate_subscriptions`, which holds the Tier-0 count
+/// ceiling once for the whole batch when more than one hosted contract becomes
+/// unsubscribed.
+pub(crate) fn delegate_interest_batch_release_closure(
+    op_manager: &std::sync::Arc<crate::node::OpManager>,
+) -> crate::wasm_runtime::delegate_interest::InterestBatchRelease {
+    let interest_manager = std::sync::Arc::downgrade(&op_manager.interest_manager);
+    let ring = std::sync::Arc::downgrade(&op_manager.ring);
+    std::sync::Arc::new(move |keys: &[ContractKey]| {
+        if let Some(interest_manager) = interest_manager.upgrade() {
+            for key in keys {
+                interest_manager.remove_local_client(key);
+            }
+        }
+        if let Some(ring) = ring.upgrade() {
+            ring.remove_delegate_subscriptions(keys);
         }
     })
 }
@@ -1109,11 +1138,12 @@ pub(crate) fn record_delegate_demand(
     key: ContractKey,
 ) -> bool {
     op_manager.ring.add_delegate_subscription(&key);
-    if crate::wasm_runtime::delegate_interest::record(
+    if crate::wasm_runtime::delegate_interest::record_batched(
         contract_id,
         delegate_key.clone(),
         key,
         delegate_interest_release_closure(op_manager),
+        Some(delegate_interest_batch_release_closure(op_manager)),
         op_manager.node_identity,
     ) {
         true
@@ -1172,7 +1202,7 @@ where
 /// would otherwise cost one permanently unreleasable refcount.
 ///
 /// Releases only for `(Subscribe, Subscribed)`, the same evidence
-/// `delegate_interest::record` gates on, so it can never decrement interest a
+/// `delegate_interest::record_batched` gates on, so it can never decrement interest a
 /// different subscriber holds. Installs no subscription-registry hook: the
 /// delegate is not told it is subscribed, and nothing advertises a delivery
 /// path that will not be served.
@@ -7185,7 +7215,7 @@ where
         //
         // Dropping the resume drops `contract_ops` with it, so
         // `apply_resolved_contract_op` never runs and
-        // `delegate_interest::record` never runs. But a `Subscribed` outcome
+        // `delegate_interest::record_batched` never runs. But a `Subscribed` outcome
         // means `run_executor_subscribe` ALREADY called `add_local_client` —
         // on the network path via `finalize_originator_subscribe`, or directly
         // on the local-hit path. With no hold recorded, `release_delegate` and
@@ -15940,6 +15970,91 @@ mod hol_4391_tests {
         released("a single release after a refused repeat");
     }
 
+    /// #6745: `UnregisterDelegate` discharges every hold a delegat
```

**File**: `crates/core/src/ring.rs` (modified, +13/-0)
```diff
@@ -4337,6 +4337,13 @@ impl Ring {
             .configure_tier0_count_cap_for_test(cap, hold_existing);
     }
 
+    /// Test helper: this node's hosting manager, for tests in other modules
+    /// that drive a path end to end and then read the hosting state.
+    #[cfg(test)]
+    pub(crate) fn hosting_manager_for_test(&self) -> &hosting::HostingManager {
+        &self.hosting_manager
+    }
+
     #[cfg(test)]
     pub(crate) fn trigger_cost_eviction_for_test(&self, key: &ContractKey) -> usize {
         let mut snap = hosting::ContractCostSnapshot {
@@ -5625,6 +5632,12 @@ impl Ring {
         self.hosting_manager.remove_delegate_subscription(contract)
     }
 
+    /// Batch form of [`Self::remove_delegate_subscription`] (#6745).
+    pub(crate) fn remove_delegate_subscriptions(&self, contracts: &[ContractKey]) {
+        self.hosting_manager
+            .remove_delegate_subscriptions(contracts)
+    }
+
     /// Remove a client from all its subscriptions (used when client disconnects).
     ///
     /// Returns a [`ClientDisconnectResult`] with:
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +314/-22)
```diff
@@ -838,7 +838,8 @@ pub struct SubscribedContractSnapshot {
 /// `ClientId`, because only it is removed by a client disconnect. The delegate
 /// half is a count, not a set of keys: it is written only by
 /// [`HostingManager::add_delegate_subscription`] and
-/// [`HostingManager::remove_delegate_subscription`], which the delegate
+/// [`HostingManager::remove_delegate_subscription`] (or its batch form
+/// `remove_delegate_subscriptions`), which the delegate
 /// interest hold calls when it is recorded and when it is released
 /// (`contract::record_delegate_demand`), so the count always equals the number
 /// of holds this node has outstanding for the contract.
@@ -2683,7 +2684,9 @@ impl HostingManager {
     ///
     /// Called only by `contract::record_delegate_demand`, paired one-for-one
     /// with the delegate interest hold it records; the hold's release calls
-    /// [`Self::remove_delegate_subscription`]. Not idempotent, deliberately: it
+    /// [`Self::remove_delegate_subscription`], or
+    /// [`Self::remove_delegate_subscriptions`] when `UnregisterDelegate`
+    /// discharges a delegate's holds together. Not idempotent, deliberately: it
     /// counts holds, and a node holds at most one per `(contract, delegate)`.
     pub(crate) fn add_delegate_subscription(&self, contract: &ContractKey) {
         let delegates = {
@@ -2703,28 +2706,82 @@ impl HostingManager {
     /// [`Self::add_delegate_subscription`]. Saturates at zero, so a release
     /// that finds nothing (an eviction teardown already cleared the entry) is a
     /// no-op.
+    ///
+    /// A caller releasing several contracts in a row (`UnregisterDelegate`, up
+    /// to `MAX_CONTRACT_SUBSCRIPTIONS_PER_DELEGATE`) must not loop over this
+    /// method: use [`Self::remove_delegate_subscriptions`], which holds the
+    /// Tier-0 ceiling once for the whole batch (#6745).
     pub(crate) fn remove_delegate_subscription(&self, contract: &ContractKey) {
-        let became_empty = match self.client_subscriptions.get_mut(contract.id()) {
-            Some(mut entry) => {
-                entry.delegates = entry.delegates.saturating_sub(1);
-                entry.is_empty()
+        // One contract is a batch of one: it drops at most one contract into
+        // Tier 0, so the `> 1` threshold in the batch path never raises
+        // `tier0_count_cap` for it. Sharing one body keeps the two from drifting.
+        self.remove_delegate_subscriptions(std::slice::from_ref(contract));
+    }
+
+    /// Release a batch of delegate subscriptions, each registered by
+    /// [`Self::add_delegate_subscription`], as ONE hosting event (#6745).
+    ///
+    /// Does what releasing each contract singly would, except that the Tier-0
+    /// count ceiling is held once for the whole batch when more than one hosted
+    /// contract became unsubscribed, the same as
+    /// `remove_client_from_all_subscriptions` and
+    /// `expire_stale_downstream_subscribers`. Without the hold, an
+    /// `UnregisterDelegate` on a node at its Tier-0 bound drops every contract
+    /// the delegate held into Tier 0 together and the next sweep sheds the
+    /// excess unpaced (the cliff #6737's batch hold prevents).
+    ///
+    /// `hosting_cache.write()` is held from the first release to the hold, so
+    /// no concurrent writer can shed the newly unsubscribed excess before the
+    /// ceiling is raised. Lock order is `hosting_cache` -> `client_subscriptions`
+    /// / `downstream_subscribers`, as in the other batch paths.
+    pub(crate) fn remove_delegate_subscriptions(&self, contracts: &[ContractKey]) {
+        if contracts.is_empty()
+            || !contracts.iter().any(|c| {
+                self.client_subscriptions
+                    .get(c.id())
+                    .is_some_and(|e| e.delegates > 0)
+            })
+        {
+            return;
+        }
+        let mut to_persist = Vec::new();
+        {
+            let mut cache = self.hosting_cache.write();
+            let mut hosted_newly_unsubscribed = 0usize;
+            for contract in contracts {
+                let became_empty = match self.client_subscriptions.get_mut(contract.id()) {
+                    Some(mut entry) if entry.delegates > 0 => {
+                        entry.delegates -= 1;
+                        entry.is_empty()
+                    }
+                    Some(_) | None => continue,
+                };
+                if became_empty {
+                    self.client_subscriptions
+                        .remove_if(contract.id(), |_, subscribers| subscribers.is_empty());
+                }
+                debug!(
+                    contract = %contract,
+                    became_empty,
+                    "remove_delegate_subscriptions: released"
+                );
+                if became_empty && !self.contract_in_use(contract) && cache.contains(contract) {
+                    hosted_newly_unsubscribed += 1;
+                    let 
```

**File**: `crates/core/src/wasm_runtime/delegate_interest.rs` (modified, +344/-62)
```diff
@@ -50,8 +50,10 @@
 //!   would release the wrong node's interest under the in-process multi-node
 //!   test harness, where these globals are already shared (#4824).
 //!
-//! The closure captures a `Weak<OpManager>`, so a hold never keeps a shut-down
-//! node's `OpManager` alive; a hold that cannot upgrade has nothing left to
+//! The closure captures `Weak<InterestManager>` and `Weak<Ring>` directly
+//! (both `Arc`-shared across `OpManager::clone()`), so a hold never keeps a
+//! shut-down node alive and cannot be invalidated by a dropped transient
+//! `Arc<OpManager>` wrapper; a hold that cannot upgrade has nothing left to
 //! release and is simply dropped.
 //!
 //! # What is recorded, and what deliberately is not
@@ -81,9 +83,20 @@ use freenet_stdlib::prelude::{ContractInstanceId, ContractKey, DelegateKey};
 /// needs no `crate::ring` or `crate::node` dependency.
 pub type InterestRelease = Arc<dyn Fn(&ContractKey) + Send + Sync>;
 
+/// Releases SEVERAL holds of one node as a single hosting event (#6745): the
+/// same two halves as [`InterestRelease`] for every key, but the hosting side
+/// treats them as a batch (one Tier-0 ceiling hold for the whole set, not one
+/// per contract). Used by [`release_delegate`], which discharges up to
+/// `MAX_CONTRACT_SUBSCRIPTIONS_PER_DELEGATE` holds in a row; see
+/// `contract::delegate_interest_batch_release_closure`.
+pub type InterestBatchRelease = Arc<dyn Fn(&[ContractKey]) + Send + Sync>;
+
 struct Hold {
     key: ContractKey,
     release: InterestRelease,
+    /// Batch form of `release`, if the recorder supplied one. A hold without
+    /// it is discharged one at a time.
+    batch_release: Option<InterestBatchRelease>,
 }
 
 /// In-process identity of the node that took a hold (#5542 findings M3/F4 and
@@ -125,46 +138,90 @@ pub(crate) type NodeIdentity = usize;
 /// exactly the door it closed. Putting the node in the VALUE keeps every
 /// pair-keyed lookup total: remove the pair and every node's hold for it is
 /// discharged.
-static DELEGATE_INTEREST_HOLDS: std::sync::LazyLock<
-    DashMap<(ContractInstanceId, DelegateKey), std::collections::HashMap<NodeIdentity, Hold>>,
-> = std::sync::LazyLock::new(crate::util::compact_dashmap);
+type HoldMap =
+    DashMap<(ContractInstanceId, DelegateKey), std::collections::HashMap<NodeIdentity, Hold>>;
+
+static DELEGATE_INTEREST_HOLDS: std::sync::LazyLock<HoldMap> =
+    std::sync::LazyLock::new(crate::util::compact_dashmap);
+
+fn record_batched_in(
+    holds_map: &HoldMap,
+    contract: ContractInstanceId,
+    delegate: DelegateKey,
+    key: ContractKey,
+    release: InterestRelease,
+    batch_release: Option<InterestBatchRelease>,
+    node: NodeIdentity,
+) -> bool {
+    let mut holds = holds_map.entry((contract, delegate)).or_default();
+    match holds.entry(node) {
+        std::collections::hash_map::Entry::Occupied(_) => false,
+        std::collections::hash_map::Entry::Vacant(slot) => {
+            slot.insert(Hold {
+                key,
+                release,
+                batch_release,
+            });
+            true
+        }
+    }
+}
 
 /// Record that one local-interest refcount was taken for
-/// `(contract, delegate)`, and how to give it back.
+/// `(contract, delegate)`, and how to give it back, with an optional batch
+/// form (`batch_release`) so [`release_delegate`] can release all of a node's
+/// holds for one delegate as a single hosting event (#6745).
 ///
 /// Idempotent per (pair, node): recording twice for the SAME node keeps ONE
 /// obligation, matching that caller's own guarantee that it increments at most
 /// once per pair (the `already_subscribed` gate plus the in-round
 /// de-duplication). A DIFFERENT node recording the same pair gets its own
-/// obligation, because it took its own refcount on its own `InterestManager` —
-/// collapsing the two is how the second one leaked. If that
-/// guarantee were ever broken, holding one obligation for two increments leaks
-/// — which is the safe direction, since the alternative is releasing interest
-/// that was never taken.
+/// obligation, because it took its own refcount on its own `InterestManager`:
+/// collapsing the two is how the second one leaked. If that guarantee were ever
+/// broken, holding one obligation for two increments leaks, which is the safe
+/// direction, since the alternative is releasing interest that was never taken.
 ///
 /// Returns `true` if this call recorded a NEW obligation, `false` if this node
 /// already held one for the pair. Since #5493 a `false` is reachable: the
 /// boot-time restore (`contract::delegate_restore`) takes and records a
 /// refcount off-loop, and a live re-subscribe from the delegate can take its
 /// own in the same window. A caller that sees `false` holds a refcount no hold
 /// accounts for and must give it back, or it leaks.
+///
+/// `batch_release` (when `Some`) must do exactly what `release` does for each
+/// key, and all `batch_release` c
```

#### Recent Merged Pull Requests:
- **PR #6768** (2026-12-10): fix(get): recover via another route when a streamed GET is cancelled mid-transfer (#6756) (@sanity)
- **PR #6767** (2026-12-10): fix(test): make simulation_tests imply testing so fault injection is installed (@sanity)
- **PR #6765** (2026-12-10): fix(hosting): hold Tier-0 ceiling on UnregisterDelegate (@sanity)
- **PR #6764** (2026-12-10): fix(transport): keep a session until a restart handshake completes (@sanity)
- **PR #6763** (2026-12-10): feat(telemetry): add GET lost-route wait counters to RouterSnapshotInfo (#6722) (@sanity)
- **PR #6762** (2026-12-10): test(sim): construct deterministic topologies for streamed-PUT stop-rule tests (@sanity)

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

## X. test): make simulation_tests imply testing so fault injection is installed

**RULE**:
When implementing operations in `crates/core/Cargo.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e9524dd9`: test): make simulation_tests imply testing so fault injection is installed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/Cargo.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Implies `testing`: the simulation harness installs its fault-injection
# delivery callback, NAT model and other hooks under `cfg(feature = "testing")`,
# so with `simulation_tests` alone every fault-injection test ran against a
# fault-free network and failed (plain `cargo test --features simulation_tests`).
simulation_tests = ["testing", "dep:turmoil", "tokio/test-util"]
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
simulation_tests = ["dep:turmoil", "tokio/test-util"]
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e9524dd9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

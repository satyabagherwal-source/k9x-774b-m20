# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T12:31:08.693Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T12:31:08.693Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `eb525848`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T12:29:20.919Z  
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
> **Harvest Timestamp**: 2026-12-21T12:29:16.214Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3148 stars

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
- **Issue #6889** (2026-12-21): **fix(installer): check for release update before stopping on exit 47**
  *Symptoms*: When another process holds the client API port (exit 47), the runit finish script and the hand-run loop printed by `install.sh` previously stopped without checking for a newer release.  - Hand-run loop: runs `freenet update --quiet` once on exit 47 and continues only if a release was installed. - runit finish script: after 50 consecutive failures, runs `freenet update --quiet` once and resets the counter if a release was installed. - Narrows exit-47 opt-out wording in docs to record the supervisor difference.  Refs freenet/freenet-core#5619, backlog #440.  [AI-assisted - Gemini]
  **Post-Mortem & Fix Analysis**:
  > ## PR Review Summary (HEAD `7f73b2a44e799db41f03a51973d20e96dbab7c01`, Full tier)  **Blind lenses run:** - `code-first-reviewer` (Claude Opus 5.5, thread #4179): `VERDICT: BLOCKING=0` - `testing-reviewer` (Claude Opus 5.5, thread #4180): `VERDICT: BLOCKING=0` - `skeptical-reviewer` (Claude Opus 5.5, thread #4181): `VERDICT: BLOCKING=0` - `big-picture-reviewer` (Claude Opus 5.5, thread #4182): `VERDICT: BLOCKING=0` - Additional Opus pass (Claude Opus 5.5, thread #4183): `VERDICT: BLOCKING=0`  Enabling auto-merge once CI passes.
  > <!-- claude-rule-review --> I've finished checking the diff against the rules and the surrounding docs. Here is the report.  ### Rule Review: Minor style notes only  **Rules checked:** git-workflow.md, code-style.md, testing.md **Files reviewed:** 5  The change is limited to the runit `finish` script, the install.sh hand-run loop, their tests, and docs. I found no `.unwrap()`, spawns, `biased;` selects, or push-before-send issues. The retry/backoff and DST rules don't apply, because the changes are shell scripts and Rust format-string templates, not `crates/core` async code.  - **Regression tests:** The `fix:` PR adds new Rust `#[test]` functions in `runit.rs`. They cover:   - the cap boundary (failures at 48 versus 49)   - update exit codes 0, 1 and 2   - the empty `FREENET_POST_STOP_EXIT_CODE` assertion   - the failure-streak reset after an update is installed    It also extends the `test-install-sh.sh` loop matrix to 47:0, 47:1 and 47:2. - **Docs:** `deployment.md`, the `auto_update

- **Issue #6888** (2026-12-21): **ci: check freenet.org installers against latest release tag**
  *Symptoms*: Adds a daily check (`scripts/check-website-installers.sh`) that compares the installers served by freenet.org (`install.sh`, `install.ps1`, `uninstall.sh`) against the latest `vX.Y.Z` release tag so stale website installers are caught promptly.  - Compares against the latest release tag rather than `main` so installers are not promoted ahead of binaries they reference. - Includes regression tests for version sorting, side-branch release tags, and fixture tag dating.  Refs backlog #437 (the freenet/web sync half is tracked in backlog #443).  [AI-assisted - Gemini]
  **Post-Mortem & Fix Analysis**:
  > ## PR Review Summary (HEAD `76c55cb11cb970e66e0481d642edfe030b3ff841`, Full tier)  **Blind lenses run:** - `code-first-reviewer` (Claude Opus 5.5, thread #4150): `VERDICT: BLOCKING=0` - `testing-reviewer` (Claude Opus 5.5, thread #4151): `VERDICT: BLOCKING=0` - `skeptical-reviewer` (Claude Opus 5.5, thread #4152): `VERDICT: BLOCKING=0` - `big-picture-reviewer` (Claude Opus 5.5, thread #4153): `VERDICT: BLOCKING=0` - Cross-model pass (Gemini 4 Neon High, thread #4154): `VERDICT: BLOCKING=0`  All blocking and non-blocking findings were addressed prior to `76c55cb11`. Enabling auto-merge once CI passes.
  > <!-- claude-rule-review --> ### Rule Review: PR title uses a prefix that is not allowed  **Rules checked:** git-workflow.md **Files reviewed:** 5  #### Warnings None.  #### Info - PR title (`ops: check freenet.org installers against latest release tag`): `ops` is not an allowed conventional-commit type. `git-workflow.md` and the `conventional_commits` job in `ci.yml:106-117` accept only feat, fix, docs, style, refactor, perf, test, build, ci, chore and revert. That CI check will fail on this title. `ci:` or `chore:` would fit, since the change is a scheduled workflow plus a script and its self-test. (rule: git-workflow.md, "WHEN creating a PR", item 1. This is INFO under the reviewer-severity note, though the CI check will still fail.) - Commit subjects: all four use valid prefixes (`test:` and `ci:`) and are under 72 characters. I couldn't check the PR description, because it isn't among the provided inputs.  The diff has no Rust code and no `#[ignore]` tests. The new script has a sel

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

### Incident Patch 1: `eb525848` (2026-12-21)
**Commit Message**: fix(installer): check for release update before stopping on exit 47 (#6889)

**File**: `.claude/rules/deployment.md` (modified, +6/-0)
```diff
@@ -36,6 +36,12 @@ The other supervisors carry the same exit-code contract in shell and must be
 updated with the unit: the runit `finish` script
 (crates/core/src/bin/commands/service/runit.rs), the macOS launchd wrapper
 (service/macos.rs), and nix/freenet-node.sh.
+
+One deliberate difference: on exit 47 the systemd unit and the other wrappers
+never run `freenet update`, but the runit `finish` script (at its give-up cap)
+and install.sh's hand-run loop (at once) run it once before giving up, with
+FREENET_POST_STOP_EXIT_CODE set but empty, because a release can cause a 47
+itself (#6842). See `auto_update::EXIT_CODE_PORT_IN_USE`.
 ```
 
 ### WHEN implementing auto-update
```

**File**: `crates/core/src/bin/commands/auto_update.rs` (modified, +8/-0)
```diff
@@ -97,6 +97,14 @@ pub const EXIT_CODE_UPDATE_TASK_ENDED: i32 = 46;
 ///   `pkill` / `kill_stale_freenet_processes` or `freenet update` on 47; they
 ///   back off with a message pointing at the conflicting non-Freenet program.
 /// - The Nix and Docker wrappers skip `freenet update` and exit 47.
+/// - The runit `finish` script (service/runit.rs) and install.sh's hand-run
+///   loop are the exception: before they give up on 47 (runit at its
+///   failure cap, the loop at once) they run `freenet update` once with
+///   `FREENET_POST_STOP_EXIT_CODE` set but empty, and restart only if it
+///   installed a release. A release
+///   can cause a 47 itself (#6842), and a node that gives up never checks
+///   for the fix. A 47 in that variable makes the updater skip the check
+///   (`rollback::PostStopOutcome::PortInUse`).
 pub const EXIT_CODE_PORT_IN_USE: i32 = 47;
 
 /// Environment variable set by every Freenet supervisor (systemd unit, macOS
```

**File**: `crates/core/src/bin/commands/service/runit.rs` (modified, +95/-6)
```diff
@@ -11,7 +11,10 @@
 //!   counterpart of the unit's `ExecStopPost`: every exit except 0, 43, 47 and
 //!   a stop signal runs `freenet update` with the stop status in
 //!   `FREENET_POST_STOP_EXIT_CODE`, so the 42 update exit is applied and
-//!   crash-loop rollback (#4073) still counts crashes. Like the unit, and
+//!   crash-loop rollback (#4073) still counts crashes. A run of 47s reaching
+//!   the give-up cap runs `freenet update` once first, with the stop status
+//!   variable empty (a 47 in it makes the updater skip the check), so a release
+//!   that itself causes the 47 does not strand the node (#6842). Like the unit, and
 //!   unlike the macOS and Windows run wrapper's `crash_update_due` schedule,
 //!   it runs the updater after every such exit. It also carries the restart
 //!   backoff and the give-up cap that systemd's `RestartSec` /
@@ -271,9 +274,10 @@ fail() {
     back_off "$1; failure $failures in a row"
 }
 
-# Apply an update or a rollback as the service account, with the stop status
-# the post-stop logic in `freenet update` classifies (#4073). Bounded, with a
-# KILL if TERM is ignored, where this host's timeout(1) supports -k.
+# Apply an update or a rollback as the service account. The arguments are
+# extra environment assignments: the post-stop runs pass the stop status that
+# `freenet update` classifies (#4073). Bounded, with a KILL if TERM is
+# ignored, where this host's timeout(1) supports -k.
 run_update() {
     t=
     if timeout -k 1 5 true >/dev/null 2>&1; then
@@ -283,7 +287,7 @@ run_update() {
     fi
     # shellcheck disable=SC2086  # $t is empty or several words
     $t chpst -u @USER@ env HOME=@HOME@ USER=@USER@ LOGNAME=@USER@ \
-        @POST_STOP@="$status" @BINARY@ update --quiet
+        "$@" @BINARY@ update --quiet
 }
 
 mkdir -p "$STATE"
@@ -359,14 +363,33 @@ case "$status" in
     @PORT_IN_USE@)
         # A non-Freenet program holds the client API port. Updating cannot
         # fix that; back off and retry.
+        # But a release can cause a 47 itself (#6842), so check for a newer
+        # one once before giving up; a node that gives up never checks
+        # again. The stop status variable is passed EMPTY: with 47 in it the
+        # updater skips the check, and an empty one still marks the run as the
+        # supervisor's, so the download budget and an auto-update opt-out
+        # (#6664) still apply; the opt-out record is written only by a start
+        # that held the port, so it covers an earlier such start. If a release went in, run it with a new streak;
+        # its own 50th 47 checks again and finds nothing newer.
+        if [ $((failures + 1)) -ge "$MAX_CONSECUTIVE_FAILURES" ]; then
+            log "the client API port is used by another program; checking for a newer release before giving up"
+            if run_update @POST_STOP@=; then
+                log "exit $status: installed a newer release; restarting"
+                failures=0
+                backoff=10
+                save
+                pause 2
+                exit 0
+            fi
+        fi
         fail "the client API port is used by another program"
         exit 0
         ;;
 esac
 
 # Every other exit: the update exit 42, the fast crash 45, panics, signals and
 # startup errors all run the updater, as the unit's ExecStopPost does.
-run_update
+run_update @POST_STOP@="$status"
 update_rc=$?
 if [ "$update_rc" -eq 0 ]; then
     log "exit $status: updated or rolled back; restarting"
@@ -1518,6 +1541,72 @@ mod tests {
         assert_eq!(rig.get("failures"), "1");
     }
 
+    /// Exit 47 never runs the post-stop updater, so before this the service
+    /// gave up after 50 of them without ever checking for a release, and a
+    /// release whose own bug causes the 47 (#6842) stranded the node on it.
+    /// At the cap it now runs `freenet update` once with the post-stop status
+    /// variable present but EMPTY: a 47 in it makes the updater skip the
+    /// check, and its absence would make the run ignore an auto-update
+    /// opt-out (#6664) and the download budget. The fake `freenet` prints an
+    /// unset and an empty variable alike, so the `chpst` command line is what
+    /// checks that it is passed.
+    #[test]
+    fn finish_exit_47_at_the_cap_checks_for_a_release_before_giving_up() {
+        for update_rc in [1, 2] {
+            let rig = Rig::new();
+            rig.started(1);
+            rig.set("failures", "49");
+            rig.set("backoff", "300");
+            let log = rig.finish("47", "0", update_rc);
+            assert_eq!(
+                updates(&log),
+                ["freenet update --quiet status= home=/home/alice user=alice"],
+                "update exit {update_rc}"
+            );
+            assert!(
+                log.contains("LOGNAME=alice FREENET_POST_STOP_EXIT_CODE= "),
+                "{log}"
+            );
+            assert!(log.lines().any(|l| l == "sv down ."), "{log}");
+            asse
```

**File**: `scripts/install.sh` (modified, +16/-5)
```diff
@@ -1029,9 +1029,17 @@ has_runit_service() {
 #   $1 = installed binary, $2 = detected init system (detect_init_system)
 # The printed loop follows the same contract as the systemd unit and
 # nix/freenet-node.sh: FREENET_SUPERVISED=1 tells the node a supervisor will
-# apply its update (#4580); exit 0, 43 (another node already holds the port)
-# or 47 (a non-Freenet process holds the client API port) stops without
-# updating, the unit's ExecStopPost skip set. The node catches TERM and INT
+# apply its update (#4580); exit 0 or 43 (another node already holds the port)
+# stops without updating, as the unit's ExecStopPost skips them. Exit 47 (a
+# non-Freenet process holds the client API port) checks for a newer release
+# and stops unless one was installed: a release can cause a 47 itself
+# (#6842), and a loop that stopped at once left the node on that release for
+# good. That update gets FREENET_POST_STOP_EXIT_CODE set but empty: with 47
+# in it the updater skips the check, and an empty one still marks the run as
+# the supervisor's, so an auto-update opt-out (#6664) recorded by an earlier
+# start that held the port still applies. The
+# runit finish script does the same at its give-up cap; the systemd unit and
+# the other wrappers still never update on 47. The node catches TERM and INT
 # and exits 0, so `kill <pid>` ends the loop too. Any other exit, including
 # a signal the node does not catch (KILL gives 137), runs `freenet update` with the stop status in FREENET_POST_STOP_EXIT_CODE so
 # crash-loop rollback still works. Ctrl-C at the terminal ends the whole loop.
@@ -1097,9 +1105,12 @@ warn_no_systemd() {
     echo "  while :; do"
     printf '    FREENET_SUPERVISED=1 %s network; s=$?\n' "$cmd"
     # shellcheck disable=SC2016  # $s is for the user's shell, not ours
-    echo '    case $s in 0|43|47) break ;; esac'
+    echo '    case $s in'
+    echo '      0|43) break ;;'
+    printf '      47) FREENET_POST_STOP_EXIT_CODE= %s update --quiet || break ;;\n' "$cmd"
     # shellcheck disable=SC2016  # $s is for the user's shell, not ours
-    printf '    FREENET_POST_STOP_EXIT_CODE=$s %s update --quiet\n' "$cmd"
+    printf '      *) FREENET_POST_STOP_EXIT_CODE=$s %s update --quiet ;;\n' "$cmd"
+    echo '    esac'
     echo "    sleep 10"
     echo "  done"
     echo "Start the loop again after a reboot; nothing restarts it for you."
```

**File**: `scripts/test-install-sh.sh` (modified, +20/-10)
```diff
@@ -2263,7 +2263,7 @@ case "$nosd_out" in
     *) fail "setup_service (no systemd): names the detected init system" "got: $nosd_out" ;;
 esac
 case "$nosd_out" in
-    *"FREENET_SUPERVISED=1 $FAKE_SVC_BIN network; s=\$?"*"0|43|47) break"*"FREENET_POST_STOP_EXIT_CODE=\$s $FAKE_SVC_BIN update --quiet"*) pass "setup_service (no systemd): shows how to run and update the node by hand" ;;
+    *"FREENET_SUPERVISED=1 $FAKE_SVC_BIN network; s=\$?"*"0|43) break"*"47) FREENET_POST_STOP_EXIT_CODE= $FAKE_SVC_BIN update --quiet || break"*"*) FREENET_POST_STOP_EXIT_CODE=\$s $FAKE_SVC_BIN update --quiet"*) pass "setup_service (no systemd): shows how to run and update the node by hand" ;;
     *) fail "setup_service (no systemd): shows how to run and update the node by hand" "got: $nosd_out" ;;
 esac
 case "$nosd_out" in
@@ -2370,7 +2370,9 @@ if [ "$1" = network ]; then
     # fails this test (an extra network line) instead of hanging it.
     case "$n" in 1) exit "${LOOP_FIRST_EXIT:-42}" ;; 2) exit 1 ;; 3) exit 43 ;; *) exit 0 ;; esac
 fi
-echo "update post=${FREENET_POST_STOP_EXIT_CODE:-} $*" >> "$d/log"
+# "unset" when the variable is absent: the update after a 47 must set it empty.
+echo "update post=${FREENET_POST_STOP_EXIT_CODE-unset} $*" >> "$d/log"
+exit "${LOOP_UPDATE_RC:-0}"
 EOF
 chmod +x "$LOOP_BIN"
 # shellcheck disable=SC2016
@@ -2380,20 +2382,28 @@ loop_src=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" sh -c '. "$INSTALL"; warn
 sh -c 'sleep() { :; }; eval "$1"' _ "$loop_src"
 expected=$(printf 'network sup=1\nupdate post=42 update --quiet\nnetwork sup=1\nupdate post=1 update --quiet\nnetwork sup=1')
 check_eq "warn_no_systemd: printed loop updates with the stop status and stops on 43" "$expected" "$(cat "$TEST_TMP/loop bin/log")"
-# A clean exit 0, or 47 (a non-Freenet process holds the client API port),
-# stops the loop without updating, as the unit's ExecStopPost skips the
-# updater for 0|43|47. A signal the node does not catch (SIGKILL, 137) is a
+# A clean exit 0 stops the loop without updating, as the unit's ExecStopPost
+# skips the updater for 0. A signal the node does not catch (SIGKILL, 137) is a
 # stop like any other: update with that status and restart. (TERM and INT are
 # caught by the node, which then exits 0.)
-for first in 0 47 137; do
+# Exit 47 (a non-Freenet process holds the client API port) checks for a
+# release before the loop gives up, without the stop status, which would make
+# the updater skip the check. If a release was installed the loop restarts
+# the node on it; otherwise (2: nothing newer, or an update error) it stops.
+# Before this the loop stopped on 47 at once, so a release whose own bug
+# caused the 47 left the node on that release for good.
+for case_ in 0:0 47:0 47:2 47:1 137:0; do
+    first=${case_%:*}
     rm -f "$TEST_TMP/loop bin/log" "$TEST_TMP/loop bin/n"
     # shellcheck disable=SC2016
-    LOOP_FIRST_EXIT=$first sh -c 'sleep() { :; }; eval "$1"' _ "$loop_src"
-    case "$first" in
-        0|47) expected='network sup=1' ;;
+    LOOP_FIRST_EXIT=$first LOOP_UPDATE_RC=${case_#*:} sh -c 'sleep() { :; }; eval "$1"' _ "$loop_src"
+    case "$case_" in
+        0:0) expected='network sup=1' ;;
+        47:0) expected=$(printf 'network sup=1\nupdate post= update --quiet\nnetwork sup=1\nupdate post=1 update --quiet\nnetwork sup=1') ;;
+        47:*) expected=$(printf 'network sup=1\nupdate post= update --quiet') ;;
         *) expected=$(printf 'network sup=1\nupdate post=137 update --quiet\nnetwork sup=1\nupdate post=1 update --quiet\nnetwork sup=1') ;;
     esac
-    check_eq "warn_no_systemd: printed loop on first exit $first" "$expected" "$(cat "$TEST_TMP/loop bin/log")"
+    check_eq "warn_no_systemd: printed loop on first exit $first, update exit ${case_#*:}" "$expected" "$(cat "$TEST_TMP/loop bin/log")"
 done
 
 # The loop is POSIX sh, which fish and csh users cannot paste as is, and
```

---

### Incident Patch 2: `af8c6057` (2026-12-21)
**Commit Message**: fix: demand-gate local-hit subscribe reroot (#6841) (#6887)

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +251/-20)
```diff
@@ -2646,29 +2646,66 @@ impl OpManager {
         wants
     }
 
-    /// Re-root a contract this peer just started hosting through a stranded-holder
-    /// recovery (#5846, design §5d(b)), so the chain toward the key keeps
-    /// forming without waiting for the lease to come due (~6 min per hop).
+    /// Re-root a contract a stranded-holder recovery just made this peer a host
+    /// of (#5846, design §5d(b)), so the chain toward the key keeps forming
+    /// without waiting for the lease to come due (~6 min per hop).
     ///
     /// The recovery made the stranded holder our downstream, so the contract is
     /// in use here; if no connected co-host is closer to the key and we are not
-    /// the root, we are now the stranded one and re-root the same way. Same
-    /// guards as [`select_prompt_reroots`](Self::select_prompt_reroots) for one
-    /// key (connections, ban, per-contract backoff and in-flight dedup, the
-    /// reconcile `ReRootSearch` gate) and the same shared spawn path, so its
-    /// jitter and outer deadline apply. One recovery spawns at most one re-root.
+    /// the root, we are now the stranded one and re-root the same way (the
+    /// reconcile `ReRootSearch` gate). Bounded by the recovery rate limit (at
+    /// most one re-root per recovery, so 20 a minute node-wide). Returns whether
+    /// a re-root was spawned; see [`spawn_host_reroot`](Self::spawn_host_reroot).
+    pub(crate) fn spawn_stranded_recovery_reroot(self: &Arc<Self>, key: ContractKey) -> bool {
+        self.spawn_host_reroot(key, None)
+    }
+
+    /// Link a host toward the key promptly after it answered a relay SUBSCRIBE
+    /// from `requester` out of its local copy (#6841).
     ///
-    /// These re-roots are bounded by the recovery rate limit (at most one per
-    /// recovery, so 20 a minute node-wide), not by the renewal loop's
-    /// per-cycle cap, and they back off under the same event-loop pressure.
+    /// That copy is often a transit PUT store with no link toward the key, and
+    /// answering stamps it subscribed with a fresh lease, so without this the
+    /// host does not subscribe anywhere until that lease comes due (~6 min).
+    /// Until then every update the requester sends stays on the requester and
+    /// this host. The requester is now our downstream, which is demand, so act
+    /// now unless we are the verified root or already hold an upstream link:
+    /// with no closer co-host we re-root (`ReRootSearch`); with a closer co-host
+    /// but no upstream interest registered (it is just another unlinked copy)
+    /// we subscribe toward it, which is a local hit there and links it the same
+    /// way, one hop at a time.
+    ///
+    /// Rate limited per requester and node-wide
+    /// ([`try_admit_local_hit_reroot`](crate::ring::stranded_recovery::StrandedRecoveryLimiter::try_admit_local_hit_reroot)),
+    /// so one peer subscribing to many cached contracts cannot fan out a re-root
+    /// per contract; a refused one waits for the lease renewal as before.
+    pub(crate) fn spawn_local_hit_reroot(
+        self: &Arc<Self>,
+        key: ContractKey,
+        requester: std::net::SocketAddr,
+    ) -> bool {
+        self.spawn_host_reroot(key, Some(requester))
+    }
+
+    /// Shared body of the two prompt host re-roots above. Same guards as
+    /// [`select_prompt_reroots`](Self::select_prompt_reroots) for one key
+    /// (connections, ban, event-loop pressure, per-contract backoff and
+    /// in-flight dedup, the reconcile gate) and the same shared spawn path, so
+    /// its jitter and outer deadline apply. Neither caller is bounded by the
+    /// renewal loop's per-cycle cap; each has its own rate limit, and the
+    /// per-contract dedup keeps a contract to one re-root at a time however many
+    /// subscribes arrive. `local_hit` is the requester of a local-hit SUBSCRIBE,
+    /// `None` for a recovery.
     ///
     /// The reconcile gate is evaluated here directly rather than through
     /// [`reconcile_wants_reroot`](Self::reconcile_wants_reroot), which records
-    /// every evaluation on the connection-drop counter. Returns whether a
-    /// re-root was spawned.
-    pub(crate) fn spawn_stranded_recovery_reroot(self: &Arc<Self>, key: ContractKey) -> bool {
+    /// every evaluation on the connection-drop counter.
+    fn spawn_host_reroot(
+        self: &Arc<Self>,
+        key: ContractKey,
+        local_hit: Option<std::net::SocketAddr>,
+    ) -> bool {
         let skip = |reason: &str| {
-            tracing::debug!(contract = %key, reason, "stranded-holder recovery: no re-root");
+            tracing::debug!(contract = %key, reason, ?local_hit, "stranded host re-root: skipped");
             false
         };
         if self.ring.open_connections() == 0 {
@@ -2694,17 +2731,49 @@ impl OpManager {
         let Some(inputs) = self.build_reconcile_inputs(&key) else {
             return skip("own location unknown");
         };
-      
```

**File**: `crates/core/src/operations/subscribe/op_ctx_task.rs` (modified, +36/-2)
```diff
@@ -2049,6 +2049,18 @@ async fn drive_relay_subscribe(
                     )
                     .await;
                     super::announce_local_host(op_manager, &key, pending).await;
+                    // The requester is now our downstream, which is demand.
+                    // Our copy may be a transit PUT store with no link toward
+                    // the key (design §5d(b)): link it now, by re-rooting or by
+                    // subscribing to a closer co-host, instead of waiting ~6 min
+                    // for this lease's renewal, during which every update the
+                    // requester sends stays on it and us (#6841). A no-op for
+                    // the root or a host that already has an upstream; rate
+                    // limited per requester and node-wide. A loopback is our
+                    // own client, handled by the client subscribe path.
+                    if !originator_loopback && send_result.is_ok() {
+                        op_manager.spawn_local_hit_reroot(key, upstream_addr);
+                    }
                     return send_result;
                 }
                 Err(cause @ super::UnadmittedCause::LaneOverload) if !originator_loopback => {
@@ -4209,6 +4221,24 @@ mod tests {
             body[local..reply].contains("Ok(pending) =>"),
             "the local-hit reply must be gated on a successful host formation"
         );
+        // #6841: a host that answers from its local copy has just gained a
+        // downstream; if it is stranded it must re-root toward the key now, not
+        // at its lease renewal ~6 min later. The call sits in the success arm,
+        // after the announce, as a statement.
+        let arm_end = body[announce..]
+            .find("Err(cause @ super::UnadmittedCause::LaneOverload)")
+            .map(|o| announce + o)
+            .expect("the local-hit failure arms follow the success arm");
+        assert!(
+            body[announce..arm_end]
+                .lines()
+                .any(|l| l.trim() == "op_manager.spawn_local_hit_reroot(key, upstream_addr);"),
+            "the local-hit success arm must link a stranded host after the announce (#6841)"
+        );
+        assert!(
+            body[announce..arm_end].contains("if !originator_loopback && send_result.is_ok() {"),
+            "the local-hit link must skip a loopback (our own client) and a failed reply"
+        );
         // Forwarded: the downstream already answered, so `Subscribed` goes
         // upstream FIRST and the (possibly network-bound) fetch follows.
         let forwarded = body
@@ -7072,16 +7102,20 @@ mod relay_subscribe_admission_tests {
         }
         let sent = Arc::new(parking_lot::Mutex::new(Vec::new()));
         let log = sent.clone();
+        let tx = Transaction::new::<SubscribeMsg>();
         tokio::spawn(async move {
             let mut held = Vec::new();
             while let Some((reply_tx, msg, target)) = rx.recv().await {
-                if matches!(msg, NetMessage::V1(NetMessageV1::Subscribe(_))) {
+                // Only this request's own messages: a local hit may also start
+                // a prompt re-root of its own (#6841), a separate transaction.
+                if matches!(msg, NetMessage::V1(NetMessageV1::Subscribe(_)))
+                    && *crate::message::MessageStats::id(&msg) == tx
+                {
                     log.lock().push((msg, target));
                 }
                 held.push(reply_tx);
             }
         });
-        let tx = Transaction::new::<SubscribeMsg>();
         start_relay_subscribe(
             op_manager.clone(),
             tx,
```

**File**: `crates/core/src/ring/stranded_recovery.rs` (modified, +53/-0)
```diff
@@ -210,6 +210,11 @@ pub(crate) struct StrandedRecoveryLimiter {
     per_requester: TokenBucketLimiter<SocketAddr>,
     per_contract: TokenBucketLimiter<ContractInstanceId>,
     global: TokenBucketLimiter<()>,
+    /// Prompt re-roots started because this node answered a relay SUBSCRIBE
+    /// from its local copy (#6841), per requester and node-wide. Separate from
+    /// the recovery buckets so neither path can starve the other.
+    local_hit_per_requester: TokenBucketLimiter<SocketAddr>,
+    local_hit_global: TokenBucketLimiter<()>,
     /// The fetches in flight, at most [`MAX_IN_FLIGHT_FETCHES`] entries.
     in_flight: Arc<parking_lot::Mutex<Vec<(SocketAddr, ContractInstanceId)>>>,
     /// Pairs whose fetch failed, with when they may be tried again.
@@ -256,6 +261,18 @@ impl StrandedRecoveryLimiter {
                 GLOBAL_REFILL_INTERVAL,
                 1,
             ),
+            local_hit_per_requester: TokenBucketLimiter::new(
+                time_source.clone(),
+                PER_REQUESTER_BURST,
+                PER_REQUESTER_REFILL_INTERVAL,
+                MAX_TRACKED_KEYS,
+            ),
+            local_hit_global: TokenBucketLimiter::new(
+                time_source.clone(),
+                GLOBAL_BURST,
+                GLOBAL_REFILL_INTERVAL,
+                1,
+            ),
             in_flight: Arc::new(parking_lot::Mutex::new(Vec::new())),
             failed: crate::util::compact_dashmap(),
             time_source,
@@ -321,11 +338,25 @@ impl StrandedRecoveryLimiter {
         })
     }
 
+    /// Admit one prompt re-root of a contract this node just answered a relay
+    /// SUBSCRIBE from `requester` for out of its local copy (#6841). Same rates
+    /// as a recovery: [`PER_REQUESTER_BURST`] per requester, refilled every
+    /// [`PER_REQUESTER_REFILL_INTERVAL`], and [`GLOBAL_BURST`] node-wide,
+    /// refilled every [`GLOBAL_REFILL_INTERVAL`], so one peer subscribing to
+    /// many cached contracts cannot fan out a re-root per contract. A refusal
+    /// costs only latency: the host re-roots at its lease renewal instead.
+    pub(crate) fn try_admit_local_hit_reroot(&self, requester: SocketAddr) -> bool {
+        self.local_hit_per_requester.check_and_record(requester)
+            && self.local_hit_global.check_and_record(())
+    }
+
     /// Drop idle, fully-refilled buckets. Called from the Ring reaper.
     pub(crate) fn cleanup(&self) {
         self.per_requester.cleanup();
         self.per_contract.cleanup();
         self.global.cleanup();
+        self.local_hit_per_requester.cleanup();
+        self.local_hit_global.cleanup();
         let now = self.time_source.now();
         self.failed.retain(|_, until| now < *until);
     }
@@ -421,6 +452,28 @@ mod tests {
         (StrandedRecoveryLimiter::new(Arc::new(clock.clone())), clock)
     }
 
+    #[test]
+    fn local_hit_reroots_are_capped_per_requester_and_node_wide() {
+        let (l, clock) = limiter();
+        let burst = PER_REQUESTER_BURST as usize;
+        let one = (0..10)
+            .filter(|_| l.try_admit_local_hit_reroot(addr(1)))
+            .count();
+        assert_eq!(one, burst, "one requester is capped at its burst");
+        // Many requesters: the node-wide bucket bounds the rest.
+        let many = (2..100u8)
+            .filter(|n| l.try_admit_local_hit_reroot(addr(*n)))
+            .count();
+        assert_eq!(many, GLOBAL_BURST as usize - burst);
+        clock.advance_time(GLOBAL_REFILL_INTERVAL);
+        let refilled = (100..200u8)
+            .filter(|n| l.try_admit_local_hit_reroot(addr(*n)))
+            .count();
+        assert_eq!(refilled, 1, "one more per node-wide refill interval");
+        // The recovery buckets are separate and still full.
+        assert!(admit(&l, addr(200), contract(1)));
+    }
+
     #[test]
     fn one_attempt_per_contract_per_cycle() {
         let (l, clock) = limiter();
```

**File**: `crates/core/tests/simulation_integration.rs` (modified, +189/-15)
```diff
@@ -15013,6 +15013,181 @@ fn stranded_recovery_totals(result: &freenet::dev_tool::ControlledSimulationResu
         })
 }
 
+// =============================================================================
+// #6841: a subscribe answered by a stranded host re-roots it promptly
+// =============================================================================
+
+/// A writer subscribes through a host that is not linked toward the key: it
+/// holds the contract (a transit PUT copy) but none of its closer neighbours
+/// host it, so it has no upstream and is not the root (§5d(b)). Answering the
+/// subscribe gives it a downstream, which is real demand, so it must re-root
+/// toward the key at once, the way a stranded-holder recovery does. Before
+/// #6841 nothing re-rooted it until its new lease came due for renewal, about
+/// six minutes later, and every update the writer sent in that window stayed
+/// on the writer and that one host: a reader subscribed near the key never
+/// saw it. This is the release large-state failure where a 50 KB update the
+/// writer sent through its first relay did not reach the reader in 600 s.
+///
+/// Layout (offsets from the key): nodes 1..=4 sit on the key and node 4 is the
+/// subscribed reader; node 5 at +0.12 relays near the key; node 6 at +0.25 is
+/// the stranded host, seeded with a demandless copy; node 7 at +0.38 is the
+/// writer; node 8 at +0.18 is node 6's closer, non-hosting neighbour; node 9
+/// is far away. Partitions keep nodes 6 and 7 off the key cluster and node 7
+/// off node 5, so the writer's nearest host is node 6 and node 6 can only
+/// reach the key through a peer that does not host the contract.
+#[test_log::test]
+fn test_subscribe_through_stranded_host_reroots_it_promptly() {
+    use freenet::dev_tool::{
+        Location, NodeLabel, ScheduledOperation, SimNetwork, SimOperation, register_crdt_contract,
+    };
+    use freenet::simulation::{FaultConfig, Partition};
+
+    const NAME: &str = "stranded-host-reroot-6841";
+    const SEED: u64 = 0x1520_0005;
+    const READER: usize = 4;
+    const STRANDED: usize = 6;
+    const WRITER: usize = 7;
+    const BRIDGE: usize = 8;
+
+    setup_deterministic_state(SEED);
+    let contract = SimOperation::create_test_contract(0x44);
+    let key = contract.key();
+    register_crdt_contract(*key.id());
+    let k = Location::from(&key).as_f64();
+    let at = |offset: f64| (k + offset).rem_euclid(1.0);
+    let locations = [
+        at(-0.010),
+        at(-0.004),
+        at(0.004),
+        at(0.010),
+        at(0.12),
+        at(0.25),
+        at(0.38),
+        at(0.18),
+        at(0.70),
+    ];
+
+    let rt = create_runtime();
+    let mut sim = rt.block_on(SimNetwork::new_with_node_locations(
+        NAME,
+        1,
+        locations.len(),
+        10,
+        7,
+        5,
+        2,
+        SEED,
+        &locations,
+    ));
+    let addr = |n: usize| {
+        sim.node_address(&NodeLabel::node(NAME, n))
+            .expect("node address")
+    };
+    let cluster: HashSet<SocketAddr> = (1..=4).map(addr).collect();
+    let off_cluster: HashSet<SocketAddr> = [addr(STRANDED), addr(WRITER)].into_iter().collect();
+    let writer_only: HashSet<SocketAddr> = [addr(WRITER)].into_iter().collect();
+    let near_relay: HashSet<SocketAddr> = [addr(5)].into_iter().collect();
+    sim.with_fault_injection(
+        FaultConfig::builder()
+            .partition(Partition::new(off_cluster, cluster).permanent(0))
+            .partition(Partition::new(writer_only, near_relay).permanent(0))
+            .build(),
+    );
+    sim.enable_seeded_host_advertisements();
+    sim.with_controlled_op_interval(Duration::from_secs(3));
+    sim.wait_for_join_convergence_before_ops(1.0, Duration::from_secs(120));
+
+    let v1 = SimOperation::create_crdt_state(1, 0x44);
+    let operations = vec![
+        ScheduledOperation::new(
+            NodeLabel::node(NAME, 1),
+            SimOperation::Put {
+                contract: contract.clone(),
+                state: v1.clone(),
+                subscribe: true,
+            },
+        ),
+        ScheduledOperation::new(
+            NodeLabel::node(NAME, READER),
+            SimOperation::Get {
+                contract_id: *key.id(),
+                return_contract_code: true,
+                subscribe: true,
+            },
+        ),
+        ScheduledOperation::new(
+            NodeLabel::node(NAME, STRANDED),
+            SimOperation::SeedDemandlessCopy {
+                contract: contract.clone(),
+                state: v1,
+            },
+        ),
+        ScheduledOperation::new(
+            NodeLabel::node(NAME, WRITER),
+            SimOperation::Get {
+                contract_id: *key.id(),
+                return_contract_code: true,
+                subscribe: true,
+            },
+        ),
+        ScheduledOperation::new(
+            NodeLabel::node(NAME, WRITER),
+            SimOperation::Update {
+     
```

**File**: `docs/design/demand-driven-hosting.md` (modified, +1/-1)
```diff
@@ -131,7 +131,7 @@ One freshness guard: C hosts (joins the mesh) but **must not serve reads until i
 
 **Why this is not the placement-push anti-pattern.** Re-rooting is **demand-gated**. It fires because real demand (a local client or a downstream on the stranded holder) needs the contract kept fresh, and it works by a SUBSCRIBE/pull toward the key, not by a peer pushing a contract outward because it happens to hold one. That demand-gating is precisely the line between this legitimate recovery and the holding-driven placement-push anti-pattern the invariants forbid (section 9): the same keyward movement of state, but the opposite trigger.
 
-*Implementation note (#5846).* As built, C is the FIRST hop of the stranded host's subscribe, the one hop connected to it and so the only peer that can become its computed upstream (§4). C bootstraps with a GET pinned to the stranded host rather than the summary/delta sync described above: C must hold the state before it answers `Subscribed` (it must not claim to host what it cannot serve), and that answer carries the contract key, which only the fetched contract supplies. It happens when C's onward search came back empty (no candidate, or every peer C asked answered a clean NotFound) and the requester is a connected peer that advertises hosting the contract and is strictly farther from the key. C then answers `Subscribed` and becomes the requester's upstream. A deeper hop's requester does not advertise the contract, so one request makes at most one new host. The new host then has demand of its own and re-roots the same way, which is the recursion above. Receiving-side limits bound it: token buckets per requester, per contract and node-wide; at most two fetches in flight, one per requester and one per contract, each cancelled after 120 s; and a pair whose fetch failed (the deadline, or the state not stored or not served) is not fetched again for ten minutes, since cancelling does not stop the sender and a retry would repeat the upload for the same result. Two accepted residuals: the advertisement is the requester's own unverified claim (bounded by those limits, and no more than the same peer could place with a PUT followed by a SUBSCRIBE); and a NotFound from deeper in the search can hide a timeout or HTL exhaustion, so C can occasionally host next to an unseen mesh component, the §5d(a) situation the commutative merge resolves once they connect. Fetching before answering upstream is a deliberate exception to the relay rule of forwarding first. It does not stack across a chain, because only one hop recovers. Code: `operations::subscribe::op_ctx_task::recover_from_stranded_requester` and `ring::stranded_recovery`.
+*Implementation note (#5846).* As built, C is the FIRST hop of the stranded host's subscribe, the one hop connected to it and so the only peer that can become its computed upstream (§4). C bootstraps with a GET pinned to the stranded host rather than the summary/delta sync described above: C must hold the state before it answers `Subscribed` (it must not claim to host what it cannot serve), and that answer carries the contract key, which only the fetched contract supplies. It happens when C's onward search came back empty (no candidate, or every peer C asked answered a clean NotFound) and the requester is a connected peer that advertises hosting the contract and is strictly farther from the key. C then answers `Subscribed` and becomes the requester's upstream. A deeper hop's requester does not advertise the contract, so one request makes at most one new host. The new host then has demand of its own and re-roots the same way, which is the recursion above. Receiving-side limits bound it: token buckets per requester, per contract and node-wide; at most two fetches in flight, one per requester and one per contract, each cancelled after 120 s; and a pair whose fetch failed (the deadline, or the state not stored or not served) is not fetched again for ten minutes, since cancelling does not stop the sender and a retry would repeat the upload for the same result. Two accepted residuals: the advertisement is the requester's own unverified claim (bounded by those limits, and no more than the same peer could place with a PUT followed by a SUBSCRIBE); and a NotFound from deeper in the search can hide a timeout or HTL exhaustion, so C can occasionally host next to an unseen mesh component, the §5d(a) situation the commutative merge resolves once they connect. Fetching before answering upstream is a deliberate exception to the relay rule of forwarding first. It does not stack across a chain, because only one hop recovers. Code: `operations::subscribe::op_ctx_task::recover_from_stranded_requester` and `ring::stranded_recovery`. The same recursion runs when a peer answers a relay SUBSCRIBE from a copy it already holds (often a transit PUT store with no link toward the key): the requester is now its downstream, so unless it is the root or already has an upstream it re-roots,
```

#### Recent Merged Pull Requests:
- **PR #6889** (2026-12-21): fix(installer): check for release update before stopping on exit 47 (@sanity)
- **PR #6888** (2026-12-21): ci: check freenet.org installers against latest release tag (@sanity)
- **PR #6887** (2026-12-21): fix: demand-gate local-hit subscribe reroot (#6841) (@sanity)
- **PR #6886** (2026-12-21): build: sync main to 0.2.179 after release (@sanity)
- **PR #6883** (2026-12-20): build: bump Rust toolchain pin to 1.100.1 (@sanity)
- **PR #6882** (2026-12-20): fix: release MEM_ADDR shard guard before host-function disk I/O (@sanity)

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

## X. installer): check for release update before stopping on exit 47

**RULE**:
When implementing operations in `.claude/rules/deployment.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `eb525848`: installer): check for release update before stopping on exit 47. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/deployment.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

One deliberate difference: on exit 47 the systemd unit and the other wrappers
never run `freenet update`, but the runit `finish` script (at its give-up cap)
and install.sh's hand-run loop (at once) run it once before giving up, with
FREENET_POST_STOP_EXIT_CODE set but empty, because a release can cause a 47
itself (#6842). See `auto_update::EXIT_CODE_PORT_IN_USE`.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `eb525848` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

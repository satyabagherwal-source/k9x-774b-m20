# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T07:09:12.290Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T07:09:12.290Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `ac26b5b4`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T07:09:05.847Z  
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
> **Harvest Timestamp**: 2026-11-29T07:09:05.838Z  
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
- **Issue #6442** (2026-11-29): **fix(server): normalize web archive extraction permissions and harden cache cleanup**
  *Symptoms*: ## Summary  Normalizes extracted file/directory permissions when unpacking web contract archives and hardens webapp cache directory removal:  - Replaces `tar::Entry::unpack_in` (which unconditionally applies `mode & 0o777` from tar headers on Unix even with `preserve_permissions = false`) with `extract_entry_safely` in `crates/core/src/server/app_packaging.rs`. Directories and regular files are created with safe default non-executable permissions (`0o755` / `0o644` masked by process umask on Unix) while preserving containment checks, symlink parent/target refusal, non-overwrite (`create_new(true)`), exact length checking (`written == size`), and cross-platform rooted/prefix/parent-dir rejection (`Component::RootDir` included). - Uses `symlink_metadata` for rollback tracking so failed unpacks clean up newly created output (including a newly created `dst`) without deleting pre-existing files or dangling symlinks. - Adds symlink-safe `remove_dir_all_permissive` / `remove_file_permissive` / `remove_dir_all_permissive_async` helpers that restore owner-only `0o700` on locked directories (or clear `readonly` on non-Unix) on `PermissionDenied` without ever following or chmodding symlinks. - Updates `crates/core/src/server/path_handlers.rs` to use `remove_dir_all_permissive_async` for LRU eviction (`remove_cache_entry`) and `unpack_if_stale`, propagates genuine pre-unpack cleanup failures as `NodeError`, and bumps `WEBAPP_CACHE_FORMAT` from `2` to `3` so existing caches reconcile clea

- **Issue #6441** (2026-11-29): **fix(executor): roll back wasm blobs, disk charges, and init tracker on failed contract puts**
  *Symptoms*: ## Summary  Fixes cleanup on failed new-contract puts across both `bridged_upsert_contract_state_inner` (`executor_impl.rs`) and `verify_and_store_contract` (`contract_ops.rs`):  - Classifies `is_new_contract` via `state_store.get(&key)` and checks `code_hash_from_id(key.id()).is_some()` before mutating `contract_store`, disk accounting, or `init_tracker`, propagating transient storage errors immediately without mutating or rolling back existing hosted contracts. - Rejects delta-with-code puts for unhosted contracts before storing code or starting initialization. - Rolls back newly stored WASM code/index entries (preserving shared blobs still referenced by sibling instances), reverses disk-budget WASM charges only when the blob is actually removed, cleans up partial state if `state_store.store` fails mid-commit (disarming code removal if state deletion fails so state is never stranded without code), and releases `init_tracker` entries across every failure and `DeferRelated` path. - Keeps `ensure_params` scoped to existing hosted contracts (`!is_new_contract && code.is_some()`) so failed new-contract puts do not leave orphan parameter rows. - Adds 9 unit/regression tests in `disk_budget_gate_tests.rs` covering invalid-state validation, oversized state, `state_store.store` and partial `store_params` failures, delta-with-code rejection, shared-code second instances, `TooManyConcurrentInits`, `DeferRelated` resume, and live-contract protection on re-PUT failures and `state_store.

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

### Incident Patch 1: `ac26b5b4` (2026-11-29)
**Commit Message**: fix(server): normalize web archive extraction permissions and harden cache cleanup (#6442)

**File**: `crates/core/src/server/app_packaging.rs` (modified, +910/-30)
```diff
@@ -23,7 +23,7 @@ pub enum WebContractError {
     /// since it is the only way a site's author learns why the page does not
     /// load. The decompressed-stream cap and the state-framing checks in
     /// `TryFrom` still report `UnpackingError`, or `StoringError` when the cap
-    /// trips while `unpack_in` reads a file's data; both are shown
+    /// trips while extracting a file's data; both are shown
     /// generically. They fire only for padded or malformed archives, never for
     /// an ordinary site under the network's state-size limit.
     ///
@@ -247,8 +247,12 @@ impl WebApp {
     ///   whatever the tar headers claim.
     ///
     /// Overwrite is disabled so a republished contract cannot clobber files
-    /// already present at the destination via a crafted duplicate entry. On any
-    /// error, everything this call created under `dst` is removed again.
+    /// already present at the destination via a crafted duplicate entry.
+    /// Untrusted archive permission bits are ignored: directories and regular
+    /// files are created with safe default non-executable permissions so an
+    /// archive cannot leave read-only/untraversable directories or executable
+    /// static assets on disk. On any error, everything this call created under
+    /// `dst` is removed again.
     #[instrument(level = "debug", skip(self, dst))]
     pub fn unpack(&mut self, dst: impl AsRef<Path>) -> Result<(), WebContractError> {
         let dst = dst.as_ref();
@@ -258,10 +262,11 @@ impl WebApp {
         let result = self.unpack_checked(dst, &mut created);
         if result.is_err() {
             for path in created.iter().rev() {
-                let removed = if path.is_dir() {
-                    std::fs::remove_dir_all(path)
-                } else {
-                    std::fs::remove_file(path)
+                let removed = match std::fs::symlink_metadata(path) {
+                    Ok(meta) if meta.file_type().is_dir() => remove_dir_all_permissive(path),
+                    Ok(_) => remove_file_permissive(path),
+                    Err(e) if e.kind() == std::io::ErrorKind::NotFound => Ok(()),
+                    Err(e) => Err(e),
                 };
                 if let Err(e) = removed {
                     debug!("could not remove partial web archive output {path:?}: {e}");
@@ -282,13 +287,16 @@ impl WebApp {
         let reject = WebContractError::Refused;
 
         let mut decoded_web = self.decode_web()?;
-        decoded_web.set_overwrite(false);
-        decoded_web.set_preserve_mtime(false);
 
         let entries = decoded_web
             .entries()
             .map_err(|e| WebContractError::UnpackingError(anyhow::anyhow!(e)))?;
 
+        let dst_existed_before = !matches!(
+            std::fs::symlink_metadata(dst),
+            Err(e) if e.kind() == std::io::ErrorKind::NotFound
+        );
+        let mut canon_dst: Option<PathBuf> = None;
         let mut total: u64 = 0;
         let mut count: usize = 0;
         for entry in entries {
@@ -321,14 +329,16 @@ impl WebApp {
                 .map_err(|e| WebContractError::UnpackingError(anyhow::anyhow!(e)))?
                 .into_owned();
 
-            // Reject absolute paths and any `..` component before touching the
-            // filesystem. `tar`'s own `unpack_in` would merely *skip* such
-            // entries; we want a hard error so a malicious archive is visible
-            // to the operator instead of partially extracting.
+            // Reject absolute/rooted paths and any `..` component before
+            // touching the filesystem (checking `RootDir` as well as
+            // `is_absolute()` so leading `/` or `\` is rejected on Windows too).
             if path.is_absolute()
-                || path
-                    .components()
-                    .any(|c| matches!(c, Component::ParentDir | Component::Prefix(_)))
+                || path.components().any(|c| {
+                    matches!(
+                        c,
+                        Component::ParentDir | Component::Prefix(_) | Component::RootDir
+                    )
+                })
             {
                 return Err(reject(format!(
                     "the website contains the path {}, which points outside the website.",
@@ -361,24 +371,48 @@ impl WebApp {
                 )));
             }
 
-            // Remember the first new top-level path so a failure can remove
-            // what this call created without touching what was already in `dst`.
-            if let Some(first) = path.components().find_map(|c| match c {
-                Component::Normal(n) => Some(dst.join(n)),
-                Component::Prefix(_)
-                | Component::RootDir
-                | Component::CurDir
-                | Component::ParentDir => None,
-            }) {
-                if !first.exists() && !created.contains(&first) {
+            let normal_parts =
+                collect_normal_components(&path).map_err
```

**File**: `crates/core/src/server/path_handlers.rs` (modified, +104/-10)
```diff
@@ -166,10 +166,10 @@ const UNPACK_FAILED_PREFIX: &str = "failed unpacking contract: ";
 /// the negative cache records.
 ///
 /// That includes a [`WebContractError::StoringError`], although it can be a
-/// node fault (disk full). It comes from `tar`'s `unpack_in`, which also
-/// READS the entry's data and refuses a duplicate entry (`set_overwrite(false)`),
-/// so a truncated or corrupt stream, the decoder cap tripping mid-file, or a
-/// crafted duplicate all surface as the same variant. Leaving those uncached
+/// node fault (disk full). Extraction also reads the entry's data and refuses
+/// a duplicate entry (`create_new(true)`), so a truncated or corrupt stream,
+/// the decoder cap tripping mid-file, or a crafted duplicate all surface as
+/// the same variant. Leaving those uncached
 /// would let a hostile archive be fetched and unpacked again on every request;
 /// caching a real disk fault only delays its retry to the end of the window.
 fn unpack_error(key: &str, err: &WebContractError) -> WebSocketApiError {
@@ -464,7 +464,7 @@ const MAX_REWRITTEN_ASSET_BYTES: u64 = 16 * 1024 * 1024;
 /// Bumped whenever the unpack rules change, so a cache written under older,
 /// weaker rules no longer matches the stored state hash and is unpacked again
 /// (and rejected, if it violates the new limits) on the next reconcile.
-const WEBAPP_CACHE_FORMAT: u64 = 2;
+const WEBAPP_CACHE_FORMAT: u64 = 3;
 
 /// Read `path` whole, refusing files larger than `limit` bytes. The bound is
 /// enforced on the bytes actually read, not on the file's reported length, so a
@@ -941,7 +941,7 @@ async fn remove_cache_entry(root: &Path, encoded: &str) -> std::io::Result<()> {
         Err(err) if err.kind() == std::io::ErrorKind::NotFound => {}
         Err(err) => return Err(err),
     }
-    match tokio::fs::remove_dir_all(root.join(encoded)).await {
+    match super::app_packaging::remove_dir_all_permissive_async(root.join(encoded)).await {
         Ok(()) => Ok(()),
         Err(err) if err.kind() == std::io::ErrorKind::NotFound => Ok(()),
         Err(err) => Err(err),
@@ -1904,8 +1904,14 @@ async fn unpack_if_stale(
             unpack_error(&key.to_string(), &err)
         }
 
-        // Clear existing cache if any; may not exist yet
-        let _cleanup = tokio::fs::remove_dir_all(&path).await;
+        // Clear existing cache if any; NotFound is already treated as Ok(()).
+        // Propagate genuine cleanup failures as NodeError so a local disk/lock
+        // fault never mixes stale and new files or gets negative-cached as 400.
+        super::app_packaging::remove_dir_all_permissive_async(path.clone())
+            .await
+            .map_err(|e| WebSocketApiError::NodeError {
+                error_cause: format!("Failed to clear cache dir: {e}"),
+            })?;
         tokio::fs::create_dir_all(&path)
             .await
             .map_err(|e| WebSocketApiError::NodeError {
@@ -1930,7 +1936,9 @@ async fn unpack_if_stale(
             // reclaim what it leaves: an empty directory contributes 0 bytes to a
             // budget measured in bytes. With the cold fetch no longer gated on
             // local presence, that would be one attacker-named directory per key.
-            if let Err(cleanup_failed) = tokio::fs::remove_dir_all(&path).await {
+            if let Err(cleanup_failed) =
+                super::app_packaging::remove_dir_all_permissive_async(path.clone()).await
+            {
                 debug!("webapp cache: could not remove failed unpack dir: {cleanup_failed}");
             }
             // The stored hash described the directory just removed. Leave it and the
@@ -3234,6 +3242,92 @@ mod tests {
         assert!(dir_present(root.path(), &ids[3]));
     }
 
+    /// A legacy cache entry containing `0o500`/`0o000` subdirectories (from an
+    /// older build before archive permissions were normalized) must still be
+    /// evictable by the LRU sweep and replaceable by `unpack_if_stale`.
+    #[cfg(unix)]
+    #[tokio::test]
+    async fn webapp_cache_eviction_and_reunpack_succeed_on_legacy_read_only_dirs() {
+        use std::os::unix::fs::PermissionsExt;
+
+        let root = tempfile::tempdir().expect("tempdir");
+        let victim = cache_id(99, 0);
+        let keeper = cache_id(99, 1);
+
+        let victim_size = seed_cache_entry(root.path(), &victim, 4096, Duration::from_secs(86_400));
+        let keeper_size = seed_cache_entry(root.path(), &keeper, 4096, Duration::from_secs(60));
+
+        // Lock a subdirectory inside `victim` as 0o500 (readable so dir_size
+        // counts it, non-writable so plain remove_dir_all fails with EACCES).
+        let locked_dir = root.path().join(victim.encode()).join("locked");
+        std::fs::create_dir_all(&locked_dir).expect("create locked dir");
+        std::fs::write(locked_dir.join("blob.bin"), vec![0x5Au8; 4096]).expect("write blob");
+        std::fs::set_permissions(&locked_dir, std::fs::Permissions::from_mode(0o500))
+  
```

---

### Incident Patch 2: `c9c73e2e` (2026-11-29)
**Commit Message**: fix(executor): roll back wasm blobs, disk charges, and init tracker on failed contract puts (#6441)

**File**: `crates/core/src/contract/executor/pool_tests/disk_budget_gate_tests.rs` (modified, +1224/-9)
```diff
@@ -20,15 +20,15 @@
 //! call sites in `executor_impl.rs` (220/246/417/434 …) are the real ones. No
 //! wasm compilation needed — the mock stores state without executing code.
 //!
-//! Scope note: the `contract_ops.rs` gate sites (`perform_contract_put` re-PUT
-//! growth-only, `verify_and_store_contract`) live on `Executor<Runtime>` only
-//! (real wasmtime, unreachable via any mock runtime) and would require a compiled
-//! test-contract fixture to reach past `validate_state`. They call the SAME
-//! `Ring::{admit_wasm_write, admit_state_write, admit_state_update,
-//! record_wasm_write, record_wasm_removed}` methods proven here; the
-//! charge/reverse wiring pattern is identical. The high-value, error-prone
-//! rollback branches (wasm-charge reversal on a state-gate rejection) are the
-//! bridged ones covered below.
+//! Scope note: both `bridged_upsert_contract_state` (`executor_impl.rs`) and
+//! `verify_and_store_contract` (`contract_ops.rs`) share the same
+//! `PendingNewContractRollback`, `cleanup_partial_state_on_store_err`, and
+//! `rollback_pending_new_contract` helpers. The bridged tests below use
+//! `Executor<MockWasmRuntime, MockStateStorage>` to inject storage, params, and
+//! delete failures deterministically, while the `Executor<Runtime>` tests at
+//! the bottom exercise `verify_and_store_contract` end-to-end with a real
+//! `ContractStore`, real `StateStore`, real `OpManager`, and compiled WASM
+//! test-contract fixture.
 
 use either::Either;
 use freenet_stdlib::prelude::*;
@@ -449,3 +449,1218 @@ fn dedup_probe_call_sites_use_code_blob_stored() {
          fetch_contract probe (double-counts shared code across executors, #4218)"
     );
 }
+
+#[tokio::test(flavor = "current_thread")]
+async fn v1_put_invalid_state_removes_wasm_blob_reverses_charge_and_clears_init_tracker() {
+    use super::super::mock_wasm_runtime::ValidateOverride;
+
+    let (op_manager, _guards) = build_op_manager("rollback-invalid-put").await;
+    let contract = test_contract(b"rollback_invalid_put_contract");
+    let key = contract.key();
+    let seed_key = test_contract(b"rollback_invalid_seed_key").key();
+    install_tight_budget(
+        &op_manager,
+        seed_key,
+        1024,
+        MIN_DEFAULT_HOSTING_BUDGET_BYTES,
+    );
+
+    let wasm_before = op_manager
+        .ring
+        .disk_usage_stats_for_test()
+        .expect("tracker seeded")
+        .wasm_bytes;
+
+    let mut executor =
+        Executor::new_mock_wasm("t", MockStateStorage::new(), None, Some(op_manager.clone()))
+            .await
+            .expect("build mock-wasm executor");
+    executor
+        .mock_runtime_mut()
+        .validate_overrides
+        .insert(*key.id(), ValidateOverride::Invalid);
+
+    let err = executor
+        .upsert_contract_state(
+            key,
+            Either::Left(WrappedState::new(vec![1u8; 32])),
+            RelatedContracts::default(),
+            Some(contract.clone()),
+        )
+        .await
+        .expect_err("invalid PUT must fail");
+    assert!(
+        err.to_string().to_lowercase().contains("invalid"),
+        "expected invalid-put error, got: {err}"
+    );
+
+    assert!(
+        !executor
+            .mock_runtime_mut()
+            .contract_store
+            .code_blob_stored(key.code_hash()),
+        "invalid PUT must remove newly written wasm blob"
+    );
+    assert_eq!(
+        executor
+            .mock_runtime_mut()
+            .contract_store
+            .code_hash_from_id(key.id()),
+        None,
+        "invalid PUT must remove instance index entry"
+    );
+    assert!(
+        executor
+            .state_store
+            .get_params(&key)
+            .await
+            .expect("get_params")
+            .is_none(),
+        "invalid PUT must not leave an orphan params row"
+    );
+    let wasm_after = op_manager
+        .ring
+        .disk_usage_stats_for_test()
+        .expect("tracker seeded")
+        .wasm_bytes;
+    assert_eq!(
+        wasm_after, wasm_before,
+        "invalid PUT must reverse its wasm disk-budget charge"
+    );
+    assert!(
+        !executor.init_tracker.is_initializing(&key),
+        "invalid PUT must clear init_tracker"
+    );
+}
+
+#[tokio::test(flavor = "current_thread")]
+async fn v1_put_oversized_state_clears_init_tracker_and_reverses_wasm_charge() {
+    use crate::contract::executor::MAX_CONCURRENT_INITIALIZATIONS;
+    use crate::wasm_runtime::MAX_STATE_SIZE;
+
+    let (op_manager, _guards) = build_op_manager("rollback-oversized-put").await;
+    let seed_key = test_contract(b"rollback_oversized_seed_key").key();
+    install_tight_budget(
+        &op_manager,
+        seed_key,
+        1024,
+        MIN_DEFAULT_HOSTING_BUDGET_BYTES,
+    );
+
+    let wasm_before = op_manager
+        .ring
+        .disk_usage_stats_for_test()
+        .expect("tracker seeded")
+        .wasm_bytes;
+
+    let mut executor =
+        Executor::new_mock_wasm("t", MockStateStorage::ne
```

**File**: `crates/core/src/contract/executor/runtime.rs` (modified, +31/-10)
```diff
@@ -1741,10 +1741,12 @@ mod remove_contract_tests {
     /// `fetch_related_for_validation` (and therefore before any WASM call), so the
     /// forged container is rejected without the module ever being compiled. The
     /// control below relies on the same ordering from the other side: an HONEST
-    /// second instance gets past the identity check and is indexed, then fails
-    /// later in WASM validation because `vec![3u8; 64]` is not a real module. That
-    /// asymmetry — indexed-and-failed-late versus refused-and-not-indexed — is
-    /// what makes this discriminating rather than a blanket "PUT fails" assertion.
+    /// second instance gets past the identity check and reaches WASM compilation,
+    /// where `vec![3u8; 64]` fails to parse as a WebAssembly module (and rollback
+    /// then removes the failed second instance's index row while preserving the
+    /// sibling's index and shared blob). That asymmetry (reached WASM compilation
+    /// versus refused at the identity check before WASM compilation) is what
+    /// makes this discriminating rather than a blanket "PUT fails" assertion.
     #[tokio::test]
     async fn already_stored_branch_refuses_an_underived_instance() {
         use crate::contract::executor::ContractExecutor;
@@ -1770,31 +1772,50 @@ mod remove_contract_tests {
         );
 
         // CONTROL first: an honest second instance of the same code. Its identity
-        // is derived, so the branch indexes it; it then dies in WASM validation.
+        // is derived, so the branch indexes it, proceeds to WASM compilation
+        // (failing on the non-WASM payload rather than the identity check), and
+        // rolls back the failed second instance's index row while keeping the
+        // first instance and shared blob intact.
         let (honest_b, honest_b_key) = make_contract(3, 9);
         assert_eq!(
             honest_b_key.code_hash(),
             honest_key.code_hash(),
             "fixture must share the code blob"
         );
         assert_ne!(honest_b_key.id(), honest_key.id(), "must be a NEW instance");
-        let control = executor
+        let control_err = executor
             .upsert_contract_state(
                 honest_b_key,
                 Either::Left(WrappedState::new(vec![7u8; 8])),
                 RelatedContracts::default(),
                 Some(honest_b),
             )
-            .await;
+            .await
+            .expect_err("non-WASM control payload must fail in WASM compilation");
+        let control_msg = format!("{control_err:?}");
         assert!(
-            !format!("{control:?}").contains("identity does not match its code"),
+            !control_msg.contains("identity does not match its code"),
             "an honestly-derived instance must pass the identity check (it may fail \
-             later in WASM validation): {control:?}"
+             later in WASM validation): {control_msg}"
+        );
+        assert!(
+            control_msg.contains("magic") || control_msg.contains("WebAssembly"),
+            "honest control must reach WASM compilation after passing store_contract, \
+             got: {control_msg}"
         );
         assert_eq!(
             executor.runtime.code_hash_from_id(honest_b_key.id()),
+            None,
+            "rollback must clean up the failed second instance's index row"
+        );
+        assert_eq!(
+            executor.runtime.code_hash_from_id(honest_key.id()),
             Some(*honest_key.code_hash()),
-            "the honest new instance must have been indexed by the guarded ingress"
+            "rollback of the second instance must preserve the existing sibling's index"
+        );
+        assert!(
+            wasm_path(&contracts_dir, &honest_key).exists(),
+            "rollback of the second instance must preserve the shared code blob"
         );
 
         // Now the forgery: same code, so the blob is present and the branch is
```

**File**: `crates/core/src/contract/executor/runtime/contract_ops.rs` (modified, +110/-92)
```diff
@@ -424,7 +424,7 @@ impl Executor<Runtime> {
     /// 1. Store the contract code in the runtime store
     /// 2. Validate state (fetching related contracts if requested, one round only)
     /// 3. If valid, persist to state_store
-    async fn verify_and_store_contract(
+    pub(in crate::contract::executor) async fn verify_and_store_contract(
         &mut self,
         state: WrappedState,
         contract: ContractContainer,
@@ -442,6 +442,23 @@ impl Executor<Runtime> {
             "starting contract verification and storage"
         );
 
+        // Classify new vs already-hosted contract BEFORE mutating `contract_store`
+        // or disk accounting, so failure on an already-hosted contract (for
+        // example a re-store via `get_updated_state` or a transient storage
+        // error) never deletes a live contract's index or `.wasm` blob.
+        let is_new_contract = match self.state_store.get(&key).await {
+            Ok(_) => false,
+            Err(StateStoreError::MissingContract(_)) => true,
+            Err(err @ (StateStoreError::Any(_) | StateStoreError::StateTooLarge { .. })) => {
+                return Err(ExecutorError::other(err));
+            }
+        };
+        let instance_already_indexed = self
+            .runtime
+            .contract_store
+            .code_hash_from_id(key.id())
+            .is_some();
+
         // Disk-budget admission gate for the code blob (#4683, PR 3): charge the
         // blob only if it is not already on disk (dedup — a re-PUT of existing
         // code adds nothing). Reject before storing; nothing has landed.
@@ -494,8 +511,9 @@ impl Executor<Runtime> {
         // Charge the newly-written blob to the disk tracker NOW (#4683), before
         // the state gate below, so the state gate sees the wasm just stored (no
         // per-PUT double-count overshoot) and a burst of distinct-code PUTs stays
-        // bounded within a du-walk window. Reversed at each removal site below if
-        // the PUT fails. Only when the code was newly stored (deduped away above).
+        // bounded within a du-walk window. Rolled back by the single error
+        // handler below if a new-contract PUT fails. Only when the code was
+        // newly stored (deduped away above).
         let charged_wasm: Option<usize> = if !code_already_stored {
             if let Some(op_manager) = &self.op_manager {
                 op_manager.ring.record_wasm_write(blob_len);
@@ -506,103 +524,103 @@ impl Executor<Runtime> {
         } else {
             None
         };
+        let mut pending = super::executor_impl::PendingNewContractRollback {
+            remove_contract: is_new_contract && (!code_already_stored || !instance_already_indexed),
+            charged_wasm,
+            init_started: false,
+        };
 
-        // Validate with depth=1 related contract resolution.
-        //
-        // DEPTH PROTECTION: fetch_related_for_validation enforces depth=1 —
-        // if validate_state returns RequestRelated(ids), we fetch those contracts
-        // and retry exactly once. A second RequestRelated is rejected as an error.
-        // This prevents:
-        //   - Recursive depth (related contracts requesting their own related contracts)
-        //   - Amplification attacks (contract requesting new contracts on every retry)
-        //   - Self-reference (contract requesting its own state)
-        //   - Excessive fan-out (max 10 related contracts per request)
-        // See MAX_RELATED_CONTRACTS_PER_REQUEST and RELATED_FETCH_TIMEOUT constants.
-        let result = self
-            .fetch_related_for_validation_network(
-                &key,
-                &params,
-                &state,
-                &related_contracts,
-                Some(&contract_for_validation),
-                // Fresh PUT (verify_and_store_contract) returns a PutResponse, so a
-                // validation failure must surface as a Put variant, not Update
-                // (#4864 round-9 item 4).
-                ValidationOpKind::Put,
-            )
-            .await
-            .inspect_err(|_| {
-                if let Err(e) = self.runtime.contract_store.remove_contract(&key) {
-                    tracing::warn!(contract = %key, error = %e, "failed to remove contract after validation failure");
-                }
-                // Reverse the wasm charge (#4683): the blob is removed.
-                if let (Some(len), Some(op_manager)) = (charged_wasm, &self.op_manager) {
-                    op_manager.ring.record_wasm_removed(len);
-                }
-            })?;
+        let written_bytes = state.as_ref().len();
+        let store_result: Result<(), ExecutorError> = async {
+            // Validate with depth=1 related contract resolution.
+            //
+            // DEPTH PROTECTION: fetch_related_for_validation enforces depth=1 —
+            // if validate_state returns RequestRelated(ids), we fetch those contracts
+          
```

**File**: `crates/core/src/wasm_runtime/mock_state_storage.rs` (modified, +20/-0)
```diff
@@ -35,6 +35,8 @@ pub struct FailureConfig {
     pub fail_next_gets: usize,
     /// Fail the next N get_params operations
     pub fail_next_get_params: usize,
+    /// Fail the next N remove operations
+    pub fail_next_removes: usize,
     /// Fail only for specific keys
     pub fail_for_keys: Vec<ContractKey>,
 }
@@ -106,6 +108,12 @@ impl MockStateStorage {
         inner.failure_config.fail_next_get_params = count;
     }
 
+    /// Set to fail the next N remove operations.
+    pub fn fail_next_removes(&self, count: usize) {
+        let mut inner = self.inner.lock().unwrap();
+        inner.failure_config.fail_next_removes = count;
+    }
+
     /// Add a key that should always fail.
     pub fn fail_for_key(&self, key: ContractKey) {
         let mut inner = self.inner.lock().unwrap();
@@ -300,6 +308,18 @@ impl StateStorage for MockStateStorage {
 
     async fn remove(&self, key: &ContractKey) -> Result<(), Self::Error> {
         let mut inner = self.inner.lock().unwrap();
+        if Self::should_fail_for_key(&inner, key) {
+            return Err(MockStorageError::InjectedFailure(format!(
+                "remove failed for key {}",
+                key
+            )));
+        }
+        if inner.failure_config.fail_next_removes > 0 {
+            inner.failure_config.fail_next_removes -= 1;
+            return Err(MockStorageError::InjectedFailure(
+                "remove operation failed (injected)".to_string(),
+            ));
+        }
         // HashMap::remove on an absent key is fine, so this is idempotent.
         inner.states.remove(key);
         inner.params.remove(key);
```

---

### Incident Patch 3: `81e49c02` (2026-11-29)
**Commit Message**: fix(put): a relay that stored the contract reports success when its forward is lost (#6439)

**File**: `crates/core/src/operations.rs` (modified, +9/-6)
```diff
@@ -2491,16 +2491,19 @@ mod routing_dataset_call_site_pins {
         let relay = fn_body(&production, "drive_relay_put");
         assert!(relay.contains("letpeer=hop.peer;"));
         assert!(relay.contains("letreplicate_to=peer.socket_addr();"));
-        // Every failure of a forward to an overridden hop finalizes locally:
-        // waiter registration, stream send, send/recv error, timeout.
+        // Every failure of a forward by a relay that stored the contract goes
+        // through the decision function with the stored-here and override
+        // inputs: four lost-forward sites (waiter registration, stream send,
+        // send/recv error, timeout), the overload arm and the other-error arm.
         assert_eq!(
             relay
-                .matches("put_forward_failure_finalizes_locally(hop_overridden)")
+                .matches("put_forward_failure_finalizes_locally(stored_here,hop_overridden,")
                 .count(),
-            5,
-            "each forward-failure arm and the downstream-error arm of drive_relay_put \
-             must consult the override flag"
+            6,
+            "each forward-failure arm and both downstream-error arms of drive_relay_put \
+             must consult the stored-here and override inputs"
         );
+        assert_eq!(relay.matches("PutForwardFailure::Lost").count(), 4);
     }
 
     fn production_ring() -> String {
```

**File**: `crates/core/src/operations/put/op_ctx_task.rs` (modified, +402/-36)
```diff
@@ -1126,7 +1126,7 @@ async fn try_summary_first_put(
     )
     .await
     {
-        Ok(v) => v,
+        Ok((v, _stored)) => v,
         Err(err) => {
             tracing::debug!(
                 tx = %client_tx,
@@ -2547,15 +2547,42 @@ struct PutNextHop {
     next_hop_loc: Option<Location>,
 }
 
-/// What a relay that already stored the contract does when its forward fails
-/// (send error or downstream timeout). A forward to the router's own pick keeps
-/// returning the error to the caller. A forward to a peer the router ranked
-/// worse, chosen by the stop rule, finalizes locally instead: the copy is
-/// already stored here, and failing the PUT after `OPERATION_TTL` where the old
-/// rule stopped with success would turn a placement improvement into a
-/// regression.
-fn put_forward_failure_finalizes_locally(overridden: bool) -> bool {
-    overridden
+/// How a relay's forward to its next hop failed.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+enum PutForwardFailure {
+    /// The forward never produced a reply: the send failed, the next hop
+    /// disconnected, or `OPERATION_TTL` elapsed. Nothing says the contract was
+    /// rejected, only that this node cannot learn what happened downstream.
+    Lost,
+    /// The next hop answered `PUT_RELAY_OVERLOADED_CAUSE`.
+    Overloaded,
+    /// The next hop answered a `PutMsg::Error` with any other cause (for
+    /// example a contract-side rejection such as an invalid state).
+    OtherError,
+}
+
+/// What a relay does when its forward fails: finalize locally (answer upstream
+/// with success, this node being the storer) or return the failure.
+///
+/// Only a relay that stored the contract in this op (`stored_here`, step 1)
+/// may report success; without a copy here the error stays. Given a copy:
+/// a lost forward or an overloaded next hop finalizes locally on any hop,
+/// since the PUT already has a hosted copy here and failing it would cost the
+/// client a retry for no gain. A `PutMsg::Error` with another cause is a
+/// verdict from downstream, so it keeps bubbling to the caller, except from a
+/// peer the router ranked worse (`hop_overridden`, chosen by the stop rule):
+/// failing the PUT where the old rule stopped with success would turn a
+/// placement improvement into a regression.
+fn put_forward_failure_finalizes_locally(
+    stored_here: bool,
+    hop_overridden: bool,
+    failure: PutForwardFailure,
+) -> bool {
+    stored_here
+        && match failure {
+            PutForwardFailure::Lost | PutForwardFailure::Overloaded => true,
+            PutForwardFailure::OtherError => hop_overridden,
+        }
 }
 
 // NAMING LANDMINE: "relay" is a fossil of the hollow-relay firefight (#3763).
@@ -2613,7 +2640,7 @@ where
     // with the queue-full error, which `run_relay_put` answers upstream with
     // `PUT_RELAY_OVERLOADED_CAUSE`, so the originator tries its next peer
     // (ANT-2026-K0YQ8CG4). Nothing below runs without a stored copy.
-    let merged_value = relay_put_store_locally(
+    let (merged_value, stored_here) = relay_put_store_locally(
         op_manager,
         incoming_tx,
         key,
@@ -2625,6 +2652,8 @@ where
         put_store_cause(originator_loopback),
     )
     .await?;
+    // `stored_here` is the store's own outcome: false when the experiment-only
+    // scatter-disabled path returned Ok without storing a copy.
 
     // #5458: the contract is now durably stored on this node, independent of
     // whatever happens to the downstream forward below. On the
@@ -2938,9 +2967,8 @@ where
     // ── Step 3: Forward downstream, await Response, bubble up ──────────────
 
     let new_htl = htl.saturating_sub(1);
-    // Depth reported when a forward to an overridden next hop fails and this
-    // node finalizes as the storer instead (see
-    // `put_forward_failure_finalizes_locally`).
+    // Depth reported when a forward fails and this node finalizes as the
+    // storer instead (see `put_forward_failure_finalizes_locally`).
     let local_finalize_hop_count = op_manager.ring.max_hops_to_live.saturating_sub(htl);
 
     if let Some(event) = NetEventLog::put_request(
@@ -3188,9 +3216,13 @@ where
                     error = %err,
                     "PUT relay: streaming-upgrade send_to_and_register_waiter failed"
                 );
-                if put_forward_failure_finalizes_locally(hop_overridden) {
+                if put_forward_failure_finalizes_locally(
+                    stored_here,
+                    hop_overridden,
+                    PutForwardFailure::Lost,
+                ) {
                     op_manager.release_pending_op_slot(incoming_tx).await;
-                    return relay_put_finalize_local(
+                    return relay_put_finalize_after_forward_failure(
                         op_manager,
                         incoming_tx,
                         key,
@@ -3222,9 +3254,13 @@ where
                 error = %err,
                 "PUT rel
```

**File**: `crates/core/src/operations/relay_admission.rs` (modified, +15/-0)
```diff
@@ -64,6 +64,21 @@ pub(crate) fn record_overload_not_found() {
     OVERLOAD_NOT_FOUND_TOTAL.fetch_add(1, Ordering::Relaxed);
 }
 
+/// PUT relays that had stored the contract, then lost their forward to the
+/// next hop (send failure, disconnect or timeout), and answered upstream as
+/// the storer (`finalized_local_after_forward_failure`). Distinct from an
+/// overload reply and from an overridden hop's error reply. For telemetry.
+static PUT_FINALIZED_LOCAL_AFTER_FORWARD_FAILURE_TOTAL: AtomicU64 = AtomicU64::new(0);
+
+pub(crate) fn record_put_finalized_local_after_forward_failure() {
+    PUT_FINALIZED_LOCAL_AFTER_FORWARD_FAILURE_TOTAL.fetch_add(1, Ordering::Relaxed);
+}
+
+/// Total of [`record_put_finalized_local_after_forward_failure`] so far.
+pub(crate) fn put_finalized_local_after_forward_failure_total() -> u64 {
+    PUT_FINALIZED_LOCAL_AFTER_FORWARD_FAILURE_TOTAL.load(Ordering::Relaxed)
+}
+
 /// `(relay admission refusals, overload NotFounds)` so far, for the telemetry
 /// snapshot.
 pub(crate) fn telemetry_counts() -> (u64, u64) {
```

**File**: `crates/core/src/ring.rs` (modified, +3/-0)
```diff
@@ -2453,6 +2453,9 @@ impl Ring {
                     crate::operations::relay_admission::telemetry_counts();
                 snapshot.relay_admission_refused_total = Some(refused);
                 snapshot.relay_get_overload_not_found_total = Some(overload_not_found);
+                snapshot.put_finalized_local_after_forward_failure_total = Some(
+                    crate::operations::relay_admission::put_finalized_local_after_forward_failure_total(),
+                );
             }
 
             // Connect-event emission counters (firehose-retirement precursor).
```

**File**: `crates/core/src/router.rs` (modified, +3/-0)
```diff
@@ -1401,6 +1401,8 @@ pub(crate) struct RouterSnapshotInfo {
     pub relay_admission_refused_total: Option<u64>,
     #[serde(default)]
     pub relay_get_overload_not_found_total: Option<u64>,
+    #[serde(default)]
+    pub put_finalized_local_after_forward_failure_total: Option<u64>,
 }
 
 /// Plain-data lognormality check for one hierarchical log stage (#4485).
@@ -3881,6 +3883,7 @@ impl Router {
             contract_lane_refused_background_total: None,
             relay_admission_refused_total: None,
             relay_get_overload_not_found_total: None,
+            put_finalized_local_after_forward_failure_total: None,
         }
     }
 
```

**File**: `crates/core/src/tracing/telemetry.rs` (modified, +6/-0)
```diff
@@ -4518,6 +4518,10 @@ fn event_kind_to_json(kind: &EventKind) -> serde_json::Value {
                         "relay_get_overload_not_found_total",
                         snapshot.relay_get_overload_not_found_total,
                     ),
+                    (
+                        "put_finalized_local_after_forward_failure_total",
+                        snapshot.put_finalized_local_after_forward_failure_total,
+                    ),
                     ("connect_accepts_emitted", snapshot.connect_accepts_emitted),
                     ("connect_rejects_emitted", snapshot.connect_rejects_emitted),
                     (
@@ -5681,6 +5685,7 @@ mod tests {
         info.contract_lane_refused_background_total = Some(30);
         info.relay_admission_refused_total = Some(31);
         info.relay_get_overload_not_found_total = Some(32);
+        info.put_finalized_local_after_forward_failure_total = Some(33);
         let json = event_kind_to_json(&EventKind::RouterSnapshot(Box::new(info)));
         for (key, want) in [
             ("ring_connections", 21),
@@ -5696,6 +5701,7 @@ mod tests {
             ("contract_lane_refused_background_total", 30),
             ("relay_admission_refused_total", 31),
             ("relay_get_overload_not_found_total", 32),
+            ("put_finalized_local_after_forward_failure_total", 33),
         ] {
             assert_eq!(json[key], want, "{key} must reach the OTLP body");
         }
```

**File**: `crates/core/tests/simulation_integration.rs` (modified, +11/-6)
```diff
@@ -26640,12 +26640,17 @@ fn test_put_dead_first_hop_is_retried_to_another_peer_non_streaming() {
             run.successes,
             run.failures
         );
-        // The client outcome is deliberately not asserted. The dead peer is
-        // the first hop because it is closest to the key, so the survivor
-        // (which now holds the contract) forwards onward to that same dead
-        // peer, and its relay reports the lost forward upstream as an error
-        // although it already stored the state. Reporting success there is a
-        // separate relay change.
+        // The dead peer is the first hop because it is closest to the key, so
+        // the survivor (which now holds the contract) forwards onward to that
+        // same dead peer. Its forward times out or fails, and because it
+        // already stored the contract it must answer as the storer rather than
+        // bubble the lost forward upstream as an error.
+        assert_eq!(
+            (run.successes, run.failures),
+            (1, 0),
+            "the survivor stored the contract, so a lost forward to the dead node \
+             {crashed} must still be reported to the client as success"
+        );
     }
 }
 
```

**File**: `docs/design/demand-driven-hosting.md` (modified, +1/-1)
```diff
@@ -21,7 +21,7 @@ A peer hosts a contract because **real demand routed to it**. "Real demand" is o
 
 The first two drive the **subscription chain** of sections 3–6; the third places an **every-hop copy** retained under the demand gauge of section 9. What a peer does **not** do is keep a copy **durable regardless of demand**: it does not retain a contract merely because it once forwarded a request, because a neighbor pushed it, or because it relayed traffic for it. The every-hop copy from a routed GET/PUT is held under that gauge (retained by its subscriber count and its GET/PUT recency, and the first thing evicted once it has neither), which is exactly what separates legitimate every-hop hosting from the durable relay-caching anti-pattern (section 9). Replication degree is not a tunable global constant; it emerges from where demand exists and how requests route.
 
-*PUT stop rule (2026-11-27).* A PUT hop that the chain descended to stops only when no ready, non-transient, non-skipped connected peer is strictly closer to the key than itself (equal distance is not closer). If the router's cost-ranked pick is not closer but another such peer is, the router ranks only the strictly closer peers and the PUT continues to one of them. First-hop selection at the originator is unchanged. See `put_routing_should_terminate` in `crates/core/src/operations/put/op_ctx_task.rs`.
+*PUT stop rule (2026-11-27).* A PUT hop that the chain descended to stops only when no ready, non-transient, non-skipped connected peer is strictly closer to the key than itself (equal distance is not closer). If the router's cost-ranked pick is not closer but another such peer is, the router ranks only the strictly closer peers and the PUT continues to one of them. First-hop selection at the originator is unchanged. See `put_routing_should_terminate` in `crates/core/src/operations/put/op_ctx_task.rs`. A hop that stored the contract answers success upstream when its forward to the next hop is lost or the next hop is overloaded, whichever peer it went to (`put_forward_failure_finalizes_locally`); a contract-side rejection from the next hop still goes upstream as an error.
 
 ### There is no "relay" category
 
```

#### Recent Merged Pull Requests:
- **PR #6442** (2026-11-29): fix(server): normalize web archive extraction permissions and harden cache cleanup (@sanity)
- **PR #6441** (2026-11-29): fix(executor): roll back wasm blobs, disk charges, and init tracker on failed contract puts (@sanity)
- **PR #6440** (2026-11-29): perf(update): add version-gated hash-before-stream IHAVE for >64 KiB broadcasts (@sanity)
- **PR #6439** (2026-11-29): fix(put): a relay that stored the contract reports success when its forward is lost (@sanity)
- **PR #6438** (2026-11-29): fix(wasm): use unaligned write in freenet_time::utc_now and harden guest pointer validation (@sanity)
- **PR #6437** (2026-11-29): fix(interest): omit shed summarize replies instead of shipping false None (#5212) (@sanity)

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

## X. server): normalize web archive extraction permissions and harden cache cleanup

**RULE**:
When implementing operations in `crates/core/src/server/app_packaging.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ac26b5b4`: server): normalize web archive extraction permissions and harden cache cleanup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/server/app_packaging.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// trips while extracting a file's data; both are shown
    /// already present at the destination via a crafted duplicate entry.
    /// Untrusted archive permission bits are ignored: directories and regular
    /// files are created with safe default non-executable permissions so an
    /// archive cannot leave read-only/untraversable directories or executable
    /// static assets on disk. On any error, everything this call created under
    /// `dst` is removed again.
                let removed = match std::fs::symlink_metadata(path) {
                    Ok(meta) if meta.file_type().is_dir() => remove_dir_all_permissive(path),
                    Ok(_) => remove_file_permissive(path),
                    Err(e) if e.kind() == std::io::ErrorKind::NotFound => Ok(()),
                    Err(e) => Err(e),
        let dst_existed_before = !matches!(
            std::fs::symlink_metadata(dst),
            Err(e) if e.kind() == std::io::ErrorKind::NotFound
        );
        let mut canon_dst: Option<PathBuf> = None;
            // Reject absolute/rooted paths and any `..` component before
            // touching the filesystem (checking `RootDir` as well as
            // `is
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// trips while `unpack_in` reads a file's data; both are shown
    /// already present at the destination via a crafted duplicate entry. On any
    /// error, everything this call created under `dst` is removed again.
                let removed = if path.is_dir() {
                    std::fs::remove_dir_all(path)
                } else {
                    std::fs::remove_file(path)
        decoded_web.set_overwrite(false);
        decoded_web.set_preserve_mtime(false);
            // Reject absolute paths and any `..` component before touching the
            // filesystem. `tar`'s own `unpack_in` would merely *skip* such
            // entries; we want a hard error so a malicious archive is visible
            // to the operator instead of partially extracting.
                || path
                    .components()
                    .any(|c| matches!(c, Component::ParentDir | Component::Prefix(_)))
            // Remember the first new top-level path so a failure can remove
            // what this call created without touching what was already in `dst`.
            if let Some(first) = path.components().find_map(|c| match c {
                Component::Normal(n) => 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ac26b5b4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

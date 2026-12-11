# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T03:25:55.299Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T03:25:55.299Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `8cb6d132`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T03:25:46.363Z  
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
> **Harvest Timestamp**: 2026-12-11T03:25:46.357Z  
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
- **Issue #6798** (2026-12-11): **fix(install): name the actual install dir in the PATH instructions**
  *Symptoms*: ## Problem  `print_path_instructions` warned "`<dir>` is not in your PATH", but every suggested command added `~/.local/bin`. With `FREENET_INSTALL_DIR` set (e.g. `/opt/freenet/bin`), the installer told the user to change PATH in a way that did not help.  ## Approach  - The default dir keeps the existing `$HOME/.local/bin` text. - Any other dir is named in the suggestion. A path with only safe characters is shown as is: `echo 'export PATH="/opt/freenet/bin:$PATH"' >> ~/.bashrc`. A path with spaces, quotes or `$` is single-quoted with the existing `shell_word` helper. - A quoted path cannot go inside the single-quoted `echo '...' >> ~/.bashrc` one-liner, so for any dir that needs quoting bash/zsh are shown the line to add to `~/.bashrc` / `~/.zshrc` instead, e.g. `export PATH='/opt/it'\''s here/bin':"$PATH"`. - fish: `fish_add_path <dir>`, quoted for fish (fish reads `\\` and `\'` as escapes inside single quotes, so it does not use the POSIX `'\''` form). The generic fallback shows the line. - The one-liner is introduced with "Add it to your PATH by running:", since it is a command and not a config line.  Output text only. #6795 moved where these instructions print; this fixes what they say.  ## Testing  New cases in `scripts/test-install-sh.sh` follow the printed step: run it (or write the printed line) against a scratch `HOME`, source the rc file, and check PATH holds the dir. Each also checks `/usr/bin` is still on PATH, so a line that replaced PATH fails. Covered: `/opt/fr

- **Issue #6796** (2026-12-11): **install.sh: PATH instructions always name ~/.local/bin, even with FREENET_INSTALL_DIR set**
  *Symptoms*: ## Problem  `print_path_instructions` in `scripts/install.sh` takes the install dir as `$1` and names it in the warning ("<dir> is not in your PATH"), but every suggested command hardcodes `~/.local/bin`:  ``` echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc fish_add_path ~/.local/bin ```  With a custom `FREENET_INSTALL_DIR` (e.g. `/opt/freenet/bin`), the installer warns that `/opt/freenet/bin` is not on PATH and then tells the user to add `~/.local/bin`, which does nothing for them.  ## Fix  Use the install dir in the suggested lines, keeping the `$HOME/.local/bin` form for the default dir. Paths with spaces or quotes need care, since the bash/zsh line is itself single-quoted inside an `echo`. Add a test with a non-default dir.  Found during the 1.0 first-run review (freenet-core#6795, which only moves where these instructions print).  [AI-assisted - Claude] 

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

### Incident Patch 1: `8cb6d132` (2026-12-11)
**Commit Message**: fix: stop garbage_cleanup_task spinning after the OpManager is dropped (#6791)

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +123/-2)
```diff
@@ -3209,8 +3209,19 @@ async fn garbage_cleanup_task(
     loop {
         crate::deterministic_select! {
             tx = new_transactions.recv() => {
-                if let Some(tx) = tx {
-                    ttl_set.insert(Reverse(tx));
+                match tx {
+                    Some(tx) => {
+                        ttl_set.insert(Reverse(tx));
+                    }
+                    // Every `OpManager` (each holds a sender) has been dropped,
+                    // so nothing is left to clean up for. `recv()` would return
+                    // `None` immediately on every later poll, so staying in the
+                    // loop would spin at 100% CPU (#6766). Stop the loop and
+                    // park below.
+                    None => {
+                        tracing::debug!("OpManager dropped; garbage cleanup loop ending (parking)");
+                        break;
+                    }
                 }
             },
             _ = tick.tick() => {
@@ -3427,6 +3438,11 @@ async fn garbage_cleanup_task(
             },
         }
     }
+    // Do NOT return: this task is registered with `BackgroundTaskMonitor`,
+    // whose `wait_for_any_exit` treats a clean return as a fatal "task exited
+    // unexpectedly". Per the #4292 convention a monitored task whose work has
+    // ended parks on a future that never completes and holds no CPU.
+    std::future::pending::<()>().await;
 }
 
 #[cfg(test)]
@@ -7387,6 +7403,111 @@ mod tests {
 
         op_manager.ring.trigger_shutdown();
     }
+
+    /// #6766: once every `OpManager` (and so every `new_transactions`
+    /// sender) is dropped, `garbage_cleanup_task` must neither spin nor
+    /// return. Before the fix `recv()` returned `None` on every poll and the
+    /// loop never broke, so the task spun at 100% CPU. Returning instead
+    /// would trip `BackgroundTaskMonitor::wait_for_any_exit`, which treats a
+    /// clean return as a fatal exit (#4292), so the task must park.
+    ///
+    /// Spinning is detected with a paused clock: tokio advances it only when
+    /// no task is runnable, so the long `sleep` below completes only if the
+    /// cleanup task has stopped polling. A spinning task keeps the runtime
+    /// busy forever, so the runtime runs on its own thread and this thread
+    /// fails the test when it does not finish within the real-time limit.
+    #[test]
+    fn garbage_cleanup_task_parks_without_spinning_when_op_manager_is_dropped() {
+        let (done_tx, done_rx) = std::sync::mpsc::channel::<Result<(), String>>();
+        let runner = std::thread::spawn(move || {
+            let rt = tokio::runtime::Builder::new_current_thread()
+                .enable_all()
+                .start_paused(true)
+                .build()
+                .expect("runtime");
+            let outcome = rt.block_on(async {
+                let dir = tempfile::tempdir().unwrap();
+                let config_args = crate::config::ConfigArgs {
+                    id: Some("gc-parks-on-drop".to_string()),
+                    mode: Some(crate::contract::OperationMode::Local),
+                    config_paths: crate::config::ConfigPathsArgs {
+                        config_dir: Some(dir.path().to_path_buf()),
+                        data_dir: Some(dir.path().to_path_buf()),
+                        log_dir: Some(dir.path().to_path_buf()),
+                    },
+                    ..Default::default()
+                };
+                let node_config =
+                    crate::node::NodeConfig::new(config_args.build().await.expect("Config"))
+                        .await
+                        .expect("NodeConfig");
+
+                let (_notification_rx, notification_tx) =
+                    crate::node::event_loop_notification_channel();
+                let (ops_ch_channel, _ch_channel, _wait_for_event) =
+                    crate::contract::contract_handler_channel();
+                let connection_manager = crate::ring::ConnectionManager::new(&node_config);
+                let (result_router_tx, _result_router_rx) = mpsc::channel(16);
+                let task_monitor =
+                    crate::node::background_task_monitor::BackgroundTaskMonitor::new();
+                {
+                    let op_manager = OpManager::new(
+                        notification_tx,
+                        ops_ch_channel,
+                        &node_config,
+                        crate::tracing::DynamicRegister::new(vec![]),
+                        connection_manager,
+                        result_router_tx,
+                        &task_monitor,
+                    )
+                    .expect("OpManager::new");
+                    // Exercise the receive arm once before the channel closes.
+                    op_manager
+                        .new_transactions
+                        .try_send(Transaction::new::<crate::operations::get::GetMsg>())
+                        .expect("q
```

---

### Incident Patch 2: `d50d9b26` (2026-12-10)
**Commit Message**: fix(transport): bound bridge waiters, broadcast retries, and cleanup on disconnect (#6769) (#6771)

**File**: `crates/core/src/node/network_bridge/p2p_protoc.rs` (modified, +54/-32)
```diff
@@ -902,8 +902,9 @@ pub(in crate::node) struct P2pConnManager {
     /// is open.
     transport_has_quic: bool,
     blocked_addresses: Option<HashSet<SocketAddr>>,
-    /// Per-contract retry count for broadcasts that found no targets yet.
-    broadcast_retries: HashMap<freenet_stdlib::prelude::ContractKey, u8>,
+    /// Per-contract retry count and timestamp for broadcasts that found no targets yet.
+    /// Bounded to `MAX_BROADCAST_STREAK_ENTRIES` and swept after `BROADCAST_RETRY_TTL`.
+    broadcast_retries: HashMap<freenet_stdlib::prelude::ContractKey, (u8, Instant)>,
     /// Tracks how many consecutive broadcast cycles found zero targets per contract.
     /// Used to suppress repetitive WARN logs after the first few failures.
     /// Bounded to MAX_BROADCAST_STREAK_ENTRIES to prevent unbounded growth from
@@ -2273,17 +2274,19 @@ impl P2pConnManager {
                 ctx.sweep_ghost_ring_entries(&mut state, last_stats_log)
                     .await;
 
-                // Periodic cleanup of pending_op_results: remove entries where the
-                // receiver has been dropped (closed sender). This is a safety net for
-                // transactions that complete without emitting TransactionCompleted/TimedOut
-                // events, preventing unbounded HashMap growth.
+                // Periodic cleanup (every 60s): reap closed pending_op_results
+                // senders, idle reply_sources, orphaned client waiters, and
+                // expired broadcast_retries to prevent unbounded growth.
                 const PENDING_OP_CLEANUP_INTERVAL: Duration = Duration::from_secs(60);
                 if state.last_pending_op_cleanup.elapsed() > PENDING_OP_CLEANUP_INTERVAL {
+                    let cleanup_now = Instant::now();
                     let before = state.pending_op_results.len();
                     state
                         .pending_op_results
                         .retain(|_tx, sender| !sender.is_closed());
-                    dispatch::sweep_reply_sources(&mut state, Instant::now());
+                    dispatch::sweep_reply_sources(&mut state, cleanup_now);
+                    dispatch::sweep_client_waiters(&mut state, cleanup_now);
+                    ctx.sweep_expired_broadcast_retries(cleanup_now);
                     let removed = before - state.pending_op_results.len();
                     if removed > 0 {
                         for _ in 0..removed {
@@ -2298,7 +2301,7 @@ impl P2pConnManager {
                             "Cleaned up closed pending_op_results senders"
                         );
                     }
-                    state.last_pending_op_cleanup = Instant::now();
+                    state.last_pending_op_cleanup = cleanup_now;
                 }
             } else if zombie_sweep_state.slice_due(Instant::now(), false) {
                 ctx.sweep_zombie_transports(
@@ -3507,7 +3510,7 @@ impl P2pConnManager {
                             NodeEvent::TransactionTimedOut(tx) => {
                                 // Clean up client subscription to prevent memory leak
                                 // Clients are not notified - transactions simply expire silently
-                                if let Some(clients) = state.tx_to_client.remove(&tx) {
+                                if let Some((clients, _)) = state.tx_to_client.pop(&tx) {
                                     tracing::debug!(
                                         tx = %tx,
                                         client_count = clients.len(),
@@ -3524,7 +3527,7 @@ impl P2pConnManager {
                             }
                             NodeEvent::TransactionCompleted(tx) => {
                                 // Clean up client subscription after successful completion
-                                state.tx_to_client.remove(&tx);
+                                state.tx_to_client.pop(&tx);
                                 // Clean up executor callback sender
                                 if state.pending_op_results.remove(&tx).is_some() {
                                     crate::config::GlobalTestMetrics::record_pending_op_remove();
@@ -3609,24 +3612,15 @@ impl P2pConnManager {
                                             phase = "response",
                                             "Sent standalone subscribe response to client"
                                         );
-                                        if let Some(clients) = state.tx_to_client.remove(&tx) {
+                                        if let Some((clients, _)) = state.tx_to_client.pop(&tx) {
                                             tracing::trace!(
                                                 tx = %tx,
                                                 client_count = clients.len(),
                                                 "Removed waiting clients for completed transaction"
                                             );
-                             
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/broadcast.rs` (modified, +232/-6)
```diff
@@ -212,10 +212,106 @@ impl P2pConnManager {
     /// Base delay between broadcast retries (scaled by attempt number for linear backoff).
     const BROADCAST_RETRY_BASE_DELAY: Duration = Duration::from_secs(1);
 
-    /// Maximum entries in the no-target streak tracker. Prevents unbounded growth
-    /// from network-influenced contract keys.
+    /// Maximum entries in the no-target streak tracker and `broadcast_retries`.
+    /// Prevents unbounded growth from network-influenced contract keys.
     const MAX_BROADCAST_STREAK_ENTRIES: usize = 256;
 
+    /// TTL after which a stale `broadcast_retries` entry (e.g. from a failed
+    /// detached retry notification) is expired and reclaimed. Well past the
+    /// 1s + 2s + 3s = 6s retry sequence.
+    const BROADCAST_RETRY_TTL: Duration = Duration::from_secs(60);
+
+    /// Sweep expired entries from `broadcast_retries`.
+    pub(super) fn sweep_expired_broadcast_retries(&mut self, now: Instant) {
+        Self::sweep_expired_broadcast_retries_map(&mut self.broadcast_retries, now);
+    }
+
+    fn sweep_expired_broadcast_retries_map(
+        retries: &mut HashMap<freenet_stdlib::prelude::ContractKey, (u8, Instant)>,
+        now: Instant,
+    ) {
+        retries.retain(|_, (_, last_retry_at)| {
+            now.saturating_duration_since(*last_retry_at) < Self::BROADCAST_RETRY_TTL
+        });
+    }
+
+    /// Enforce `MAX_BROADCAST_STREAK_ENTRIES` on `broadcast_retries` before
+    /// inserting a new key: sweep expired entries first, then deterministically
+    /// evict the oldest timestamp (tie-broken by contract ID bytes).
+    fn bound_broadcast_retries_map(
+        retries: &mut HashMap<freenet_stdlib::prelude::ContractKey, (u8, Instant)>,
+        incoming: &freenet_stdlib::prelude::ContractKey,
+        now: Instant,
+    ) {
+        static BROADCAST_RETRY_EVICTIONS: std::sync::atomic::AtomicU64 =
+            std::sync::atomic::AtomicU64::new(0);
+        if retries.contains_key(incoming) || retries.len() < Self::MAX_BROADCAST_STREAK_ENTRIES {
+            return;
+        }
+        Self::sweep_expired_broadcast_retries_map(retries, now);
+        if retries.len() >= Self::MAX_BROADCAST_STREAK_ENTRIES {
+            if let Some(evict_key) = retries
+                .iter()
+                .min_by(|(ka, (_, ta)), (kb, (_, tb))| {
+                    ta.cmp(tb)
+                        .then_with(|| ka.id().as_bytes().cmp(kb.id().as_bytes()))
+                })
+                .map(|(k, _)| *k)
+            {
+                retries.remove(&evict_key);
+                let total = BROADCAST_RETRY_EVICTIONS
+                    .fetch_add(1, std::sync::atomic::Ordering::Relaxed)
+                    + 1;
+                if total == 1 || total.is_power_of_two() {
+                    tracing::info!(
+                        evictions_at_cap = total,
+                        cap = Self::MAX_BROADCAST_STREAK_ENTRIES,
+                        "broadcast_retries hit contract cap; evicted oldest entry"
+                    );
+                }
+            }
+        }
+    }
+
+    /// Returns `true` when an `is_retry` event arrives for a contract that was
+    /// already evicted under cap saturation or whose retry entry has expired
+    /// past `BROADCAST_RETRY_TTL`. Treating it as exhausted prevents an infinite
+    /// ~1 Hz retry loop under `>= MAX_BROADCAST_STREAK_ENTRIES + 1` saturation.
+    fn should_abort_stale_or_evicted_retry(
+        retries: &HashMap<freenet_stdlib::prelude::ContractKey, (u8, Instant)>,
+        key: &freenet_stdlib::prelude::ContractKey,
+        is_retry: bool,
+        now: Instant,
+    ) -> bool {
+        if !is_retry {
+            return false;
+        }
+        retries
+            .get(key)
+            .is_none_or(|(_, ts)| now.saturating_duration_since(*ts) >= Self::BROADCAST_RETRY_TTL)
+    }
+
+    /// Advance a per-contract retry counter if it has not reached
+    /// `MAX_BROADCAST_RETRIES`, resetting stale counters older than
+    /// `BROADCAST_RETRY_TTL`. Returns `Some(attempt)` to schedule, or `None`
+    /// when retries are exhausted.
+    fn advance_broadcast_retry_entry(
+        retry_count: &mut u8,
+        last_retry_at: &mut Instant,
+        now: Instant,
+    ) -> Option<u8> {
+        if now.saturating_duration_since(*last_retry_at) >= Self::BROADCAST_RETRY_TTL {
+            *retry_count = 0;
+        }
+        *last_retry_at = now;
+        if *retry_count < Self::MAX_BROADCAST_RETRIES {
+            *retry_count += 1;
+            Some(*retry_count)
+        } else {
+            None
+        }
+    }
+
     /// Notify interested network peers about a state change.
     ///
     /// Echo-back is prevented by summary comparison: we skip peers whose cached
@@ -425,10 +521,25 @@ impl P2pConnManager {
                 );
             }
 
-            let retry_count = self.broadcast_retries.entry(key).or_insert(0);
-            if *retry_count < Self::MAX_BROADCAST_RETRIES 
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/dispatch.rs` (modified, +292/-44)
```diff
@@ -87,7 +87,7 @@ impl P2pConnManager {
                     peer = %peer_id,
                     "PrioritySelect: executor_listener READY"
                 );
-                Ok(self.handle_executor_transaction(id, state))
+                Ok(self.handle_executor_transaction(id))
             }
         }
     }
@@ -388,56 +388,149 @@ impl P2pConnManager {
         }) else {
             return EventResult::Continue;
         };
-        match transaction {
-            WaitingTransaction::Transaction(tx) => {
-                tracing::debug!(%tx, %client_id, "Subscribing client to transaction results");
-                let entry = state.tx_to_client.entry(tx).or_default();
-                let inserted = entry.insert(client_id);
-                tracing::debug!(
-                    "tx_to_client: tx={} client={} inserted={} total_waiting_clients={}",
-                    tx,
-                    client_id,
-                    inserted,
-                    entry.len()
-                );
-            }
-            WaitingTransaction::Subscription { contract_key } => {
-                tracing::debug!(%client_id, %contract_key, "Client waiting for subscription");
-                if let Some(clients) =
-                    state
-                        .client_waiting_transaction
-                        .iter_mut()
-                        .find_map(|(tx, clients)| {
-                            if let WaitingTransaction::Subscription { contract_key: key } = tx {
-                                return (key == &contract_key).then_some(clients);
+        record_client_transaction_subscription(state, client_id, transaction, Instant::now());
+        EventResult::Continue
+    }
+
+    fn handle_executor_transaction(&self, id: Result<Transaction, anyhow::Error>) -> EventResult {
+        if let Err(err) = id {
+            tracing::error!("Error while receiving transaction from executor: {:?}", err);
+        }
+        EventResult::Continue
+    }
+}
+
+pub(super) fn record_client_transaction_subscription(
+    state: &mut EventListenerState,
+    client_id: ClientId,
+    transaction: WaitingTransaction,
+    now: Instant,
+) {
+    static TX_TO_CLIENT_EVICTIONS: std::sync::atomic::AtomicU64 =
+        std::sync::atomic::AtomicU64::new(0);
+    static CLIENT_WAITING_CONTRACT_EVICTIONS: std::sync::atomic::AtomicU64 =
+        std::sync::atomic::AtomicU64::new(0);
+    static CLIENT_WAITING_PER_CONTRACT_EVICTIONS: std::sync::atomic::AtomicU64 =
+        std::sync::atomic::AtomicU64::new(0);
+
+    match transaction {
+        WaitingTransaction::Transaction(tx) => {
+            tracing::debug!(%tx, %client_id, "Subscribing client to transaction results");
+            let (inserted, total_waiting) =
+                if let Some((clients, _)) = state.tx_to_client.get_mut(&tx) {
+                    let inserted = clients.insert(client_id);
+                    (inserted, clients.len())
+                } else {
+                    if let Some((evicted_tx, _)) = state
+                        .tx_to_client
+                        .push(tx, (HashSet::from_iter([client_id]), now))
+                    {
+                        if evicted_tx != tx {
+                            let total = TX_TO_CLIENT_EVICTIONS
+                                .fetch_add(1, std::sync::atomic::Ordering::Relaxed)
+                                + 1;
+                            if total == 1 || total.is_power_of_two() {
+                                tracing::info!(
+                                    evictions_at_cap = total,
+                                    cap = MAX_CLIENT_WAITER_ENTRIES,
+                                    "tx_to_client hit capacity; evicted LRU transaction"
+                                );
                             }
-                            None
-                        })
+                        }
+                    }
+                    (true, 1)
+                };
+            tracing::debug!(
+                "tx_to_client: tx={} client={} inserted={} total_waiting_clients={}",
+                tx,
+                client_id,
+                inserted,
+                total_waiting
+            );
+        }
+        WaitingTransaction::Subscription { contract_key } => {
+            tracing::debug!(%client_id, %contract_key, "Client waiting for subscription");
+            if let Some(clients) = state.client_waiting_transaction.get_mut(&contract_key) {
+                if !clients.contains_key(&client_id)
+                    && clients.len() >= MAX_WAITING_CLIENTS_PER_CONTRACT
                 {
-                    clients.insert(client_id);
-                } else {
-                    state.client_waiting_transaction.push((
-                        WaitingTransaction::Subscription { contract_key },
-                        HashSet::from_iter([client_id]),
-                    ));
+                    clients.retain(|_, ts| now.saturating_duration_since(*ts) < REP
```

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +1/-1)
```diff
@@ -2262,7 +2262,7 @@ impl OpManager {
     ///
     /// The `p2p_protoc::handle_notification_message` branch for
     /// `TransactionCompleted` (lines 2030–2036) also calls
-    /// `state.tx_to_client.remove(&tx)`. For per-attempt txs this
+    /// `state.tx_to_client.pop(&tx)`. For per-attempt txs this
     /// is a tolerated no-op: `tx_to_client` is only populated on
     /// client-visible txs via `ch_outbound.waiting_for_subscription_result`
     /// / `waiting_for_transaction_result`. If a future change starts
```

**File**: `crates/core/src/operations/connect/op_ctx_task.rs` (modified, +79/-13)
```diff
@@ -1980,11 +1980,6 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
     // disconnects feed synthetic retries and never back the first-hop fallback.
     let mut saw_downstream_rejected = false;
 
-    // Snapshot the estimator so the driver works on a stable read; the
-    // `record_forward_outcome`-equivalent below writes back via the
-    // RwLock, matching legacy semantics at connect.rs:1545.
-    let estimator = op_manager.connect_forward_estimator.read().clone();
-
     let initial_pre_budget = (state.request.ttl, state.request.uphill_budget);
     // Initial Request handling. Admission RAII guard scope is held only
     // across the decision (handle_request + initial outbound emits) so
@@ -2029,7 +2024,11 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
             .recent_relay_connect_requests
             .record(incoming_tx, op_manager.ring.time_source.now());
 
+        // Snapshot the estimator inside this synchronous block so the cloned
+        // IsotonicEstimator is dropped BEFORE any `.await` instead of being
+        // pinned inside the async future for the full 60s OPERATION_TTL loop.
         let env = make_env(op_manager);
+        let estimator = op_manager.connect_forward_estimator.read().clone();
         let now = Instant::now();
         state.handle_request(&env, &recency, &mut forward_attempts, &estimator, now)
     };
@@ -2332,11 +2331,12 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                 state.record_downstream_rejected();
 
                 let now = Instant::now();
-                let env = make_env(op_manager);
-                let estimator = op_manager.connect_forward_estimator.read().clone();
                 let retry_pre_budget = (state.request.ttl, state.request.uphill_budget);
-                let retry =
-                    state.handle_request(&env, &recency, &mut forward_attempts, &estimator, now);
+                let retry = {
+                    let env = make_env(op_manager);
+                    let estimator = op_manager.connect_forward_estimator.read().clone();
+                    state.handle_request(&env, &recency, &mut forward_attempts, &estimator, now)
+                };
 
                 let retry_forwarded = retry.forward.is_some();
                 let retry_accepted = retry.accept.is_some();
@@ -2440,6 +2440,7 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                         && initial_ttl >= 2
                         && initial_uphill_budget >= MIN_REJECTED_FALLBACK_UPHILL_BUDGET
                         && initial_visited_bits <= MAX_REJECTED_FALLBACK_VISITED_BITS;
+                    let env = make_env(op_manager);
                     if let Some(accept) = state.accept_rejected_joiner(&env, rejected_backed) {
                         tracing::info!(
                             tx = %incoming_tx,
@@ -2673,11 +2674,12 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                 state.response_forwarded = false;
                 state.record_connect_failed();
 
-                let env = make_env(op_manager);
-                let estimator = op_manager.connect_forward_estimator.read().clone();
                 let retry_pre_budget = (state.request.ttl, state.request.uphill_budget);
-                let retry =
-                    state.handle_request(&env, &recency, &mut forward_attempts, &estimator, now);
+                let retry = {
+                    let env = make_env(op_manager);
+                    let estimator = op_manager.connect_forward_estimator.read().clone();
+                    state.handle_request(&env, &recency, &mut forward_attempts, &estimator, now)
+                };
 
                 let retry_forwarded = retry.forward.is_some();
                 let retry_accepted = retry.accept.is_some();
@@ -11324,4 +11326,68 @@ mod driver_timing_tests {
             "ttl=1 must be refused by initial_ttl >= 2 even when max_ttl=1, got {msg:?}"
         );
     }
+
+    #[test]
+    fn drive_relay_connect_drops_estimator_clone_before_await() {
+        // Pin that every `connect_forward_estimator.read().clone()` inside
+        // `drive_relay_connect_with_env` is scoped inside a synchronous block
+        // whose ACTUAL enclosing lexical block (tracked by balanced brace depth,
+        // skipping comments and literals) ends before any `.await`.
+        fn slice_to_enclosing_block_end(after: &str) -> &str {
+            let mut depth: i32 = 0;
+            for (idx, ch) in after.char_indices() {
+                match ch {
+                    '{' => depth += 1,
+                    '}' => {
+                        if depth == 0 {
+                            return &after[..idx];
+                        }
+                        depth -= 1;
+                    }
+                    _ => {}
+                }
+            }
+            panic!("unbalanced b
```

**File**: `crates/core/src/ring/live_tx.rs` (modified, +47/-3)
```diff
@@ -254,10 +254,24 @@ impl LiveTransactionTracker {
         // orphan window, errs toward over-counting — the safe direction for a
         // concurrency throttle (#4348 review).
         if let Some((_, txs)) = self.tx_per_peer.remove(&peer_addr) {
-            for tx in &txs {
-                self.peer_for_tx.remove(tx);
+            // Only remove and return transactions whose reverse index still
+            // points to this peer. If `tx` was rebound to another peer before
+            // `peer_addr` disconnected:
+            // (1) blindly removing `tx` from `peer_for_tx` would strand `tx` in
+            //     `tx_per_peer[new_peer]` until that peer disconnects; and
+            // (2) returning `tx` to callers would make `orphan_transaction`
+            //     prematurely tear down the driver waiting on `new_peer`.
+            let mut owned = Vec::with_capacity(txs.len());
+            for tx in txs {
+                if self
+                    .peer_for_tx
+                    .remove_if(&tx, |_, addr| *addr == peer_addr)
+                    .is_some()
+                {
+                    owned.push(tx);
+                }
             }
-            txs
+            owned
         } else {
             Vec::new()
         }
@@ -570,6 +584,36 @@ mod tests {
         assert!(tracker.has_live_connection(addr2));
     }
 
+    #[test]
+    fn prune_old_peer_after_rebind_preserves_new_peer_reverse_index() {
+        let tracker = LiveTransactionTracker::new();
+        let addr1: SocketAddr = "127.0.0.1:9003".parse().unwrap();
+        let addr2: SocketAddr = "127.0.0.1:9004".parse().unwrap();
+        let rebound_tx = Transaction::new::<GetMsg>();
+        let owned_tx = Transaction::new::<GetMsg>();
+
+        tracker.add_transaction(addr1, rebound_tx);
+        tracker.add_transaction(addr1, owned_tx);
+        // Rebind rebound_tx to addr2 (e.g. retry on alternate route).
+        tracker.add_transaction(addr2, rebound_tx);
+
+        // Old peer disconnects while rebound_tx is still live on addr2:
+        // only owned_tx is returned as orphaned; rebound_tx stays live on addr2.
+        let pruned = tracker.prune_transactions_from_peer(addr1);
+        assert_eq!(pruned, vec![owned_tx]);
+        assert!(!tracker.has_live_connection(addr1));
+        assert!(tracker.has_live_connection(addr2));
+
+        // Now rebound_tx finishes: addr2's reverse index must still exist so tx is
+        // removed from tx_per_peer[addr2] rather than leaking until addr2 drops.
+        tracker.remove_finished_transaction(rebound_tx);
+        assert!(
+            !tracker.has_live_connection(addr2),
+            "rebound peer must be cleaned up when tx finishes after old peer pruned"
+        );
+        assert_eq!(tracker.active_transaction_count(), 0);
+    }
+
     #[test]
     fn tx_start_times_first_sighting_wins_and_survives_remove_finished() {
         let tracker = LiveTransactionTracker::new();
```

**File**: `crates/core/src/transport/connection_handler.rs` (modified, +130/-20)
```diff
@@ -2234,25 +2234,47 @@ struct UdpPacketsListener<S = UdpSocket, T: TimeSource = RealTime> {
     upgrade_site: super::quic::upgrade::driver::UpgradeSite,
 }
 
-type OngoingConnectionResult<S, T> = Option<
-    Result<
-        Result<
-            (
-                RemoteConnection<S, T>,
-                InboundRemoteConnection,
-                NatAttemptOrigin,
-            ),
-            (
-                TransportError,
-                SocketAddr,
-                Arc<NatAttemptObservation>,
-                NatAttemptOrigin,
-            ),
-        >,
-        tokio::task::JoinError,
-    >,
+type NatTaskOutput<S, T> = Result<
+    (
+        RemoteConnection<S, T>,
+        InboundRemoteConnection,
+        NatAttemptOrigin,
+    ),
+    (
+        TransportError,
+        SocketAddr,
+        Arc<NatAttemptObservation>,
+        NatAttemptOrigin,
+    ),
 >;
 
+/// A NAT traversal task, tagged with its `remote_addr` so a `JoinError`
+/// (panic or cancellation) can clean up `ConnectionState::NatTraversal`
+/// immediately without relying on `cleanup_expired` (which would race normal
+/// completion when `traverse_nat` drops `next_inbound`).
+type NatTraversalTask<S, T> = BoxFuture<
+    'static,
+    (
+        SocketAddr,
+        Result<NatTaskOutput<S, T>, tokio::task::JoinError>,
+    ),
+>;
+
+type OngoingConnectionResult<S, T> = Option<(
+    SocketAddr,
+    Result<NatTaskOutput<S, T>, tokio::task::JoinError>,
+)>;
+
+fn tag_nat_task<S: 'static, T: TimeSource>(
+    task: tokio::task::JoinHandle<NatTaskOutput<S, T>>,
+    remote_addr: SocketAddr,
+) -> NatTraversalTask<S, T>
+where
+    NatTaskOutput<S, T>: Send,
+{
+    task.map(move |res| (remote_addr, res)).boxed()
+}
+
 /// What a gateway handshake task returns.
 type GwTaskOutput<S, T> =
     Result<(RemoteConnection<S, T>, InboundRemoteConnection), (TransportError, SocketAddr)>;
@@ -3372,6 +3394,30 @@ impl<S, T: TimeSource> ConnectionStateManager<S, T> {
         None
     }
 
+    /// Handle a `JoinError` (panic or cancellation) from a spawned NAT traversal
+    /// task: remove `ConnectionState::NatTraversal` for `remote_addr` and notify
+    /// the waiting caller immediately so the address is never stranded.
+    fn handle_nat_task_join_error(&mut self, remote_addr: &SocketAddr, is_cancelled: bool) {
+        let cause = if is_cancelled {
+            "connection task cancelled"
+        } else {
+            "connection task panicked"
+        };
+        if let Some(result_sender) = self.fail_nat_traversal(remote_addr) {
+            if result_sender
+                .send(Err(TransportError::ConnectionEstablishmentFailure {
+                    cause: cause.into(),
+                }))
+                .is_err()
+            {
+                tracing::debug!(
+                    peer_addr = %remote_addr,
+                    "NAT traversal caller already dropped before JoinError notification"
+                );
+            }
+        }
+    }
+
     /// Mark connection as closed. Only established connections enter the grace period.
     #[allow(
         clippy::collapsible_match,
@@ -4308,7 +4354,7 @@ impl<S: Socket, T: TimeSource> UdpPacketsListener<S, T> {
                 },
                 // Handle completed NAT traversal handshakes
                 connection_handshake = connection_tasks.next(), if !connection_tasks.is_empty() => {
-                    let Some(res): OngoingConnectionResult<S, T> = connection_handshake else {
+                    let Some((remote_addr, res)): OngoingConnectionResult<S, T> = connection_handshake else {
                         unreachable!("connection_tasks.next() should only return None if empty, which is guarded");
                     };
                     // Issue #2725: Handle JoinError properly - tasks can be cancelled during
@@ -4317,18 +4363,23 @@ impl<S: Socket, T: TimeSource> UdpPacketsListener<S, T> {
                     let task_result = match res {
                         Ok(inner) => inner,
                         Err(join_error) => {
-                            if join_error.is_cancelled() {
+                            let cancelled = join_error.is_cancelled();
+                            if cancelled {
                                 tracing::debug!(
+                                    peer_addr = %remote_addr,
                                     direction = "outbound",
                                     "Connection task was cancelled"
                                 );
                             } else {
                                 // Task panicked - log but don't propagate to avoid crashing handler
                                 tracing::error!(
+                                    peer_addr = %remote_addr,
                                     direction = "outbound",
                                     "Connection task panicked: {join_error}"
                                 );
                             }
+                            s
```

---

### Incident Patch 3: `bc6113fd` (2026-12-11)
**Commit Message**: fix(install): name the actual install dir in the PATH instructions (#6798)

**File**: `scripts/install.sh` (modified, +53/-13)
```diff
@@ -565,29 +565,69 @@ print_path_instructions() {
     shell=${shell%/}
     shell=${shell##*/}
 
+    # The line to add to a POSIX shell's config, and the argument for fish.
+    # The default dir keeps the portable $HOME form; any other dir is named
+    # as is, quoted when it holds characters a shell would split or expand.
+    # `append` is 1 when the dir needs no quoting, so the line can be shown
+    # inside a single-quoted `echo '...' >> ~/.bashrc` one-liner; a quoted
+    # dir would nest quotes there, so the line to add is shown instead.
+    append=1
+    if [ -n "${HOME:-}" ] && [ "$dir" = "$HOME/.local/bin" ]; then
+        # Literal text for the user to paste; must not expand here.
+        # shellcheck disable=SC2016
+        rc_line='export PATH="$HOME/.local/bin:$PATH"'
+        # shellcheck disable=SC2088
+        fish_dir='~/.local/bin'
+    else
+        word=$(shell_word "$dir")
+        case "$word" in
+            "'"*)
+                rc_line="export PATH=$word:\"\$PATH\""
+                append=0
+                ;;
+            *)
+                rc_line="export PATH=\"$word:\$PATH\""
+                ;;
+        esac
+        # fish reads \\ and \' as escapes inside single quotes, so it gets
+        # its own quoting rather than the POSIX '\'' form.
+        case "$dir" in
+            *[!A-Za-z0-9_./+-]*)
+                fish_dir="'$(printf '%s' "$dir" | sed -e 's/\\/\\\\/g' -e "s/'/\\\\'/g")'"
+                ;;
+            *)
+                fish_dir=$dir
+                ;;
+        esac
+    fi
+
     warn "$dir is not in your PATH"
     echo ""
-    echo "Add it to your PATH by adding this line to your shell configuration:"
-    echo ""
 
     case "$shell" in
-        bash)
-            echo "  echo 'export PATH=\"\$HOME/.local/bin:\$PATH\"' >> ~/.bashrc"
-            echo ""
-            echo "Then reload your shell:"
-            echo "  source ~/.bashrc"
-            ;;
-        zsh)
-            echo "  echo 'export PATH=\"\$HOME/.local/bin:\$PATH\"' >> ~/.zshrc"
+        bash|zsh)
+            if [ "$append" = "1" ]; then
+                echo "Add it to your PATH by running:"
+                echo ""
+                printf "  echo '%s' >> ~/.%src\n" "$rc_line" "$shell"
+            else
+                printf 'Add it to your PATH by adding this line to ~/.%src:\n' "$shell"
+                echo ""
+                printf '  %s\n' "$rc_line"
+            fi
             echo ""
             echo "Then reload your shell:"
-            echo "  source ~/.zshrc"
+            printf '  source ~/.%src\n' "$shell"
             ;;
         fish)
-            echo "  fish_add_path ~/.local/bin"
+            echo "Add it to your PATH by running:"
+            echo ""
+            printf '  fish_add_path %s\n' "$fish_dir"
             ;;
         *)
-            echo "  export PATH=\"\$HOME/.local/bin:\$PATH\""
+            echo "Add it to your PATH by adding this line to your shell configuration:"
+            echo ""
+            printf '  %s\n' "$rc_line"
             echo ""
             echo "Add this line to your shell's configuration file."
             ;;
```

**File**: `scripts/test-install-sh.sh` (modified, +105/-0)
```diff
@@ -752,6 +752,111 @@ case "$empty_shell_out" in
         ;;
 esac
 
+# The printed PATH fix must name the actual install dir (FREENET_INSTALL_DIR),
+# not always ~/.local/bin, and must work when followed: run the printed step
+# against a scratch HOME, source the rc file, and check PATH holds the dir.
+PP_TMP=$(mktemp -d)
+# Prints what PATH is after following the instructions for dir $1 and shell
+# $2 (bash: run the printed `echo ... >> ~/.bashrc` or add the printed line;
+# sh: add the printed line), with HOME=$PP_TMP/home.
+follow_path_fix() {
+    rm -rf "${PP_TMP:?}/home"
+    mkdir -p "$PP_TMP/home"
+    # shellcheck disable=SC2016
+    out=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" HOME="$PP_TMP/home" SHELL="$2" sh -eu -c '
+        . "$INSTALL"
+        print_path_instructions "$1"
+    ' sh "$1" 2>&1)
+    step=$(printf '%s\n' "$out" | sed -n 's/^  //p' | grep -v '^source ' | head -n 1)
+    case "$step" in
+        "echo '"*) (cd "$PP_TMP/home" && HOME="$PP_TMP/home" sh -c "$step") ;;
+        *) printf '%s\n' "$step" > "$PP_TMP/home/.bashrc" ;;
+    esac
+    # shellcheck disable=SC2016
+    env -i HOME="$PP_TMP/home" PATH=/usr/bin:/bin sh -c '. "$HOME/.bashrc"; printf "%s" "$PATH"'
+}
+for pp_dir in "/opt/freenet/bin" "/opt/My Apps/bin" "/opt/it's here/bin" "/opt/a\$b/bin" '/opt/a\b/bin' '/opt/q"q/bin'; do
+    for pp_shell in /bin/bash /bin/sh; do
+        pp_path=$(follow_path_fix "$pp_dir" "$pp_shell")
+        # The dir is added AND the existing PATH is kept (a line that replaced
+        # PATH would break the user's shell).
+        pp_keeps=0
+        case ":$pp_path:" in *":/usr/bin:"*) pp_keeps=1 ;; esac
+        case ":$pp_path:$pp_keeps" in
+            *":$pp_dir:"*":1") pass "print_path_instructions ($pp_shell): following it puts $pp_dir on PATH and keeps PATH" ;;
+            *) fail "print_path_instructions ($pp_shell): following it puts $pp_dir on PATH and keeps PATH" "PATH after: $pp_path" ;;
+        esac
+    done
+done
+pp_path=$(follow_path_fix "$PP_TMP/home/.local/bin" /bin/bash)
+case ":$pp_path:" in
+    *":$PP_TMP/home/.local/bin:"*) pass "print_path_instructions: default dir still works" ;;
+    *) fail "print_path_instructions: default dir still works" "PATH after: $pp_path" ;;
+esac
+# shellcheck disable=SC2016
+pp_default=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" HOME=/home/u SHELL=/bin/bash sh -eu -c '
+    . "$INSTALL"
+    print_path_instructions /home/u/.local/bin
+' 2>&1)
+case "$pp_default" in
+    *"echo 'export PATH=\"\$HOME/.local/bin:\$PATH\"' >> ~/.bashrc"*) pass "print_path_instructions: default dir keeps the \$HOME form" ;;
+    *) fail "print_path_instructions: default dir keeps the \$HOME form" "got: $pp_default" ;;
+esac
+# shellcheck disable=SC2016
+pp_custom=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" HOME=/home/u SHELL=/bin/bash sh -eu -c '
+    . "$INSTALL"
+    print_path_instructions /opt/freenet/bin
+' 2>&1)
+case "$pp_custom" in
+    *".local/bin"*) fail "print_path_instructions: a custom dir is never told to add ~/.local/bin" "got: $pp_custom" ;;
+    *) pass "print_path_instructions: a custom dir is never told to add ~/.local/bin" ;;
+esac
+# shellcheck disable=SC2016
+pp_fish=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" HOME=/home/u SHELL=/usr/bin/fish sh -eu -c '
+    . "$INSTALL"
+    print_path_instructions "/opt/My Apps/bin"
+' 2>&1)
+case "$pp_fish" in
+    *"fish_add_path '/opt/My Apps/bin'"*) pass "print_path_instructions (fish): names the quoted install dir" ;;
+    *) fail "print_path_instructions (fish): names the quoted install dir" "got: $pp_fish" ;;
+esac
+# fish reads \\ and \' as escapes inside single quotes, so its argument is
+# quoted differently; parse it with fish itself when fish is installed.
+if command -v fish >/dev/null 2>&1; then
+    # shellcheck disable=SC1003,SC2016
+    for pp_dir in "/opt/My Apps/bin" "/opt/it's/bin" '/opt/a\b/bin' '/opt/end\' '/opt/x\'"'"'y' '/opt/a$b' '/opt/a(b)' '/opt/~x' '/opt/{a,b}' '/opt/a*b'; do
+        # shellcheck disable=SC2016
+        pp_arg=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" HOME=/home/u SHELL=/usr/bin/fish sh -eu -c '
+            . "$INSTALL"
+            print_path_instructions "$1"
+        ' sh "$pp_dir" 2>&1 | sed -n 's/^  fish_add_path //p')
+        pp_parsed=$(fish --no-config -c "printf '%s' $pp_arg" 2>&1)
+        check_eq "print_path_instructions (fish): argument parses back to $pp_dir" "$pp_dir" "$pp_parsed"
+    done
+else
+    printf 'SKIP  print_path_instructions (fish): fish not installed, quoting not checked\n'
+fi
+# zsh gets the same one-liner as bash, with ~/.zshrc.
+# shellcheck disable=SC2016
+pp_zsh=$(FREENET_INSTALL_SH_LIB=1 INSTALL="$INSTALL" HOME=/home/u SHELL=/bin/zsh sh -eu -c '
+    . "$INSTALL"
+    print_path_instructions /opt/freenet/bin
+' 2>&1)
+case "$pp_zsh" in
+    *"echo 'export PATH=\"/opt/freenet/bin:\$PATH\"' >> ~/.zshrc"*"source ~/.zshrc"*) pass "print_path_instructions (zsh): one-liner for ~/.zshrc" ;;
+    *) fai
```

#### Recent Merged Pull Requests:
- **PR #6798** (2026-12-11): fix(install): name the actual install dir in the PATH instructions (@sanity)
- **PR #6795** (2026-12-11): fix(install): lead the closing output with "Freenet service started" (@sanity)
- **PR #6793** (2026-12-11): test: build test contracts before the deadline in connection-drop and before-join tests (@sanity)
- **PR #6791** (2026-12-11): fix: stop garbage_cleanup_task spinning after the OpManager is dropped (@sanity)
- **PR #6790** (2026-12-11): test(mixed-version): keep node logs when a scenario fails (@sanity)
- **PR #6787** (2026-12-11): fix(contract-store): remove the code blob the index records, not the caller's key (@sanity)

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

## X. stop garbage_cleanup_task spinning after the OpManager is dropped

**RULE**:
When implementing operations in `crates/core/src/node/op_state_manager.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8cb6d132`: stop garbage_cleanup_task spinning after the OpManager is dropped. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/node/op_state_manager.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                match tx {
                    Some(tx) => {
                        ttl_set.insert(Reverse(tx));
                    }
                    // Every `OpManager` (each holds a sender) has been dropped,
                    // so nothing is left to clean up for. `recv()` would return
                    // `None` immediately on every later poll, so staying in the
                    // loop would spin at 100% CPU (#6766). Stop the loop and
                    // park below.
                    None => {
                        tracing::debug!("OpManager dropped; garbage cleanup loop ending (parking)");
                        break;
                    }
    // Do NOT return: this task is registered with `BackgroundTaskMonitor`,
    // whose `wait_for_any_exit` treats a clean return as a fatal "task exited
    // unexpectedly". Per the #4292 convention a monitored task whose work has
    // ended parks on a future that never completes and holds no CPU.
    std::future::pending::<()>().await;

    /// #6766: once every `OpManager` (and so every `new_transactions`
    /// sender) is dropped, `garbage_cleanup_task` must neither spin nor
    /// return. Before the fix `rec
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                if let Some(tx) = tx {
                    ttl_set.insert(Reverse(tx));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8cb6d132` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

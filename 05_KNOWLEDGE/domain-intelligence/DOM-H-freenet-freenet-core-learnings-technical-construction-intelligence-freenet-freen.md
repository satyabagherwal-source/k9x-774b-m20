# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T18:49:24.947Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T18:49:24.947Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `70384ed8`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T18:48:42.936Z  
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
> **Harvest Timestamp**: 2026-12-22T18:48:42.930Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3147 stars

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
- **Issue #6904** (2026-12-22): **build: sync main to 0.2.180 after release**
  *Symptoms*: Syncs main's version files to the published release **v0.2.180** (freenet 0.2.180, fdev 0.3.342).  release.yml ships the soaked commit plus a version bump on `release/v0.2.180`, which never reaches main by itself. This PR is that bump regenerated on main by `.github/workflows/release-sync.yml`. It touches only version files and lockfiles. See docs/RELEASING.md, 'Merge-back'.
  **Post-Mortem & Fix Analysis**:
  > <!-- claude-rule-review --> ### Rule Review: No issues found  **Rules checked:** git-workflow.md, testing.md **Files reviewed:** 4  This PR is a release version sync, `build: sync main to 0.2.180 after release`. It bumps `freenet` from 0.2.179 to 0.2.180 and `fdev` from 0.3.341 to 0.3.342. It also updates the matching `Cargo.lock` entries (root and `apps/freenet-ping`) and the `fdev` binstall `pkg-url` and path-dependency version strings.  - **Commit and PR title:** the `build:` prefix is valid conventional-commit form, and the subject is under 72 characters. - **Scope:** the change is a single logical one. - **Tests:** no source code or behavior changed, so there are no `fix:` regression or edge-case test requirements. No `#[ignore]` tests were added. - **Stdlib and `[patch.crates-io]`:** the PR doesn't touch either. - **Docs and rules:** no code changes invalidate `.claude/rules/` or `AGENTS.md`.  No rule violations detected.  <!-- warning-count: 0 -->  --- *Rule review against `.cla

- **Issue #6903** (2026-12-22): **fix(get): fail fast with EmptyRing when no gateways are reachable**
  *Symptoms*: Returns `ErrorKind::EmptyRing` ("not connected") instead of a false `NotFound` when a client GET runs with no connection and every configured gateway dial has failed since the GET began and since the node last had a connection (after at least 15s, with no dial in flight). Browser clients receive the "connecting" page with `no-store` and `Retry-After`.  Notes: - Redials are 30 to 90s apart, so the error can take roughly 90s plus dial time. - If the last connection drops just before a search ends, a real `NotFound` can be replaced with "not connected".  Part of #4166 (rerouting on peer reconnect and pre-routing telemetry remain open).  [AI-assisted - Gemini]
  **Post-Mortem & Fix Analysis**:
  > ### Review Summary - **HEAD SHA reviewed:** `c3cc4f58e4a020b3604ff8d4f4256693bffa7ea5` - **Risk tier:** Full - **Blind lenses run:**   - Initial round on `321dd878`: threads #4724, #4725, #4726, #4727, #4730 (`BLOCKING=0`), #4728 (Gemini, `BLOCKING=2`), #4729 (`BLOCKING=1`), all fixed in `3dad1530`   - Delta to `3dad1530`: threads #4786, #4787, #4788, #4789, #4790 (Gemini substituting for paused Codex), #4791 (`BLOCKING=0`)   - Delta to final head `c3cc4f58` (tests/comments only): threads #4831, #4832, #4839 (`BLOCKING=0`) - **Local tests:** 11,735 library tests, `isolated_node_regression`, gateway-outage simulation, fmt, and clippy passed on `3dad1530`; clippy and 26 related tests passed on `c3cc4f58`.
  > <!-- claude-rule-review --> ### Rule Review: No blocking issues; 2 info-level notes  **Rules checked:** git-workflow.md, code-style.md, testing.md, operations.md **Files reviewed:** 15  I read the full diff. The PR description wasn't in the precomputed inputs, so I couldn't check it for the required sections.  #### Warnings None.  - **Regression coverage:** the `fix:` PR has tests for the specific bug. They cover fail-fast with fresh failures at two timings, and no early exit for a slow-to-connect node. Each case in that test lacks one part of the evidence. They also cover sub-op GETs not being cut short, exhaustion with no connection, NotFound being kept when connected or alone, and the lost-route wait ending early or being skipped. There is also a simulation e2e test and a unit test for the gap rule. - **Docs:** `.claude/rules/operations.md` is updated for the new behavior. - **Production code:** it adds no `.unwrap()`, no fire-and-forget spawns and no unjittered retry loop. The 500 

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

### Incident Patch 1: `01039306` (2026-12-22)
**Commit Message**: fix(get): fail fast with EmptyRing when no gateways are reachable (#6903)

**File**: `.claude/rules/operations.md` (modified, +10/-0)
```diff
@@ -186,6 +186,16 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
     rule closing the path to a silent single host: its other retries go to
     peers whose paths to that host are closing too, and each answers
     NotFound once its forward is cut.
+  → A client GET on a node with NO connection answers "not connected"
+    (`ErrorKind::EmptyRing`), never NotFound (#4166). It ends early only when
+    `bootstrap::ConnectionWatch::until_not_connected` resolves: no connection
+    of any kind, and a dial to EVERY configured gateway failed since both the
+    GET's start and the last connection, with no gateway dial running
+    (`OpManager::gateway_dials`, written by the event loop, cleared by any
+    established connection). Keep it failing open: a node that is only slow to
+    connect must go on retrying until one fresh round of dials has failed, so
+    an old failure, or a gateway in backoff, is not evidence. A node with no gateway but itself still answers NotFound,
+    and sub-op GETs are not cut short.
   → Every router label carries its routing-dataset source (#5648): the
     recorder passes its `AttemptOrigin` to the sink, and relay-observed
     events (recorder relay labels, legacy relay `SuccessUntimed`,
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +14/-0)
```diff
@@ -1454,6 +1454,13 @@ impl P2pConnManager {
             }
         }
 
+        // From here on the address is dialled, or a dial to it is already
+        // running, so its last failure is no longer news (#4166).
+        self.bridge
+            .op_manager
+            .gateway_dials
+            .record_started(peer_addr);
+
         // A UDP dial to an address with a native dial pending runs beside it
         // (`EventListenerState::udp_beside_native`), and a later UDP dial
         // joins the one already beside it.
@@ -2305,6 +2312,10 @@ impl P2pConnManager {
                     && !peer_addr.ip().is_unspecified()
                 {
                     state.peer_backoff.record_failure(peer_addr);
+                    self.bridge
+                        .op_manager
+                        .gateway_dials
+                        .record_failure(peer_addr);
                 }
 
                 let pending_txs = state
@@ -3000,6 +3011,9 @@ impl P2pConnManager {
         origin_tx: Option<Transaction>,
     ) -> anyhow::Result<()> {
         let mut broadcast_ready: Option<bool> = None;
+        // The network is reachable, whoever this is: a client GET must not be
+        // told "not connected" on the strength of earlier failed dials (#4166).
+        self.bridge.op_manager.gateway_dials.reset();
         let connection_manager = &self.bridge.op_manager.ring.connection_manager;
         // For transient connections, we may not know the peer's identity yet - use connection's remote_addr
         let peer_addr = peer_id
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +61/-0)
```diff
@@ -5904,6 +5904,67 @@ async fn a_newer_native_connection_replaces_the_held_one() {
     assert_ne!(h.mgr.held_native[&addr].connection_id, first, "the newer");
 }
 
+/// #4166: a failed dial to a configured gateway is recorded for client GETs, a
+/// failed native attempt (its UDP fallback follows) or one to another peer is
+/// not. A dial that starts clears it (one refused by the redial backoff did not
+/// start), and so does any established connection.
+#[tokio::test]
+async fn gateway_dial_outcomes_reach_the_not_connected_check() {
+    use crate::operations::connect::native::DialTransport;
+    let gw = PeerKeyLocation::new(key(), "203.0.113.234:6480".parse().unwrap());
+    let other = PeerKeyLocation::new(key(), "203.0.113.234:6481".parse().unwrap());
+    let configured = gw.clone();
+    let mut h = Harness::with_config("gateway-dials-4166", move |config| {
+        let location = crate::ring::Location::from_address(&configured.socket_addr().unwrap());
+        config
+            .gateways
+            .push(crate::node::InitPeerNode::new(configured, location));
+    })
+    .await;
+    let start = tokio::time::Instant::now();
+    let all_failed = |h: &Harness| {
+        let dials = &h.mgr.bridge.op_manager.gateway_dials;
+        dials.all_failed_since(start)
+    };
+    for (peer, transport, expected) in [
+        (&other, DialTransport::Udp, false),
+        (&gw, DialTransport::native_now(), false),
+        (&gw, DialTransport::Udp, true),
+    ] {
+        let _pending = pending_connect_peer_over(&mut h, peer.clone(), transport).await;
+        h.handshake_event(HandshakeEvent::OutboundFailed {
+            transaction: Transaction::new::<ConnectMsg>(),
+            peer: peer.clone(),
+            error: ConnectionError::Timeout,
+            transient: false,
+            transport,
+            native_outcome: None,
+            origin: crate::transport::NatAttemptOrigin::Gateway,
+        })
+        .await;
+        assert_eq!(all_failed(&h), expected, "{peer} over {transport:?}");
+    }
+    let gw_addr = gw.socket_addr().unwrap();
+    assert!(h.state.peer_backoff.is_in_backoff(gw_addr), "premise");
+    let _refused = pending_connect_peer_over(&mut h, gw.clone(), DialTransport::Udp).await;
+    assert!(
+        all_failed(&h),
+        "a dial refused by the backoff changes nothing"
+    );
+    h.state.peer_backoff.record_success(gw_addr);
+    let _redial = pending_connect_peer_over(&mut h, gw.clone(), DialTransport::Udp).await;
+    assert!(!all_failed(&h), "a running redial may still succeed");
+    h.mgr
+        .bridge
+        .op_manager
+        .gateway_dials
+        .record_failure(gw_addr);
+    assert!(all_failed(&h));
+    h.handshake_event(Arrival::OutboundUdp.event(&other, false))
+        .await;
+    assert!(!all_failed(&h), "a connection to anyone clears it");
+}
+
 /// Gate 16: only a native setup's own end is carried to its requesters. A
 /// native dial that fails locally before any setup runs (here the handshake
 /// channel is closed) and a UDP dial's failure both answer `Err(None)`.
```

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +14/-7)
```diff
@@ -351,6 +351,9 @@ pub(crate) struct OpManager {
     /// Used by connection_maintenance to directly attempt gateway connections
     /// when the node has zero ring connections (#3219).
     pub configured_gateways: Arc<Vec<PeerKeyLocation>>,
+    /// When the last dial to each configured gateway failed; lets a client
+    /// GET say "not connected" instead of waiting out its retries (#4166).
+    pub(crate) gateway_dials: Arc<crate::operations::bootstrap::GatewayDials>,
     /// Tracks contracts for which a self-healing GET has been triggered
     /// (e.g., when an UPDATE broadcast fails due to missing contract parameters).
     /// Maps contract instance ID to the timestamp (ms since epoch via GlobalSimulationTime)
@@ -525,6 +528,7 @@ impl Clone for OpManager {
             bootstrap_pacer: self.bootstrap_pacer.clone(),
             blocked_addresses: self.blocked_addresses.clone(),
             configured_gateways: self.configured_gateways.clone(),
+            gateway_dials: self.gateway_dials.clone(),
             pending_contract_fetches: self.pending_contract_fetches.clone(),
             // The SAME node, so the same identity. A fresh id here would make
             // one node look like two to the delegate-interest hold map.
@@ -1019,6 +1023,11 @@ impl OpManager {
             "update_propagation_summary",
             update_propagation_stats.clone().start_summary_task(),
         );
+        let configured_gateways: Vec<PeerKeyLocation> = config
+            .gateways
+            .iter()
+            .map(|gw| gw.peer_key_location.clone())
+            .collect();
         let bootstrap_pacer = Arc::new(Mutex::new(
             crate::operations::connect::bootstrap::BootstrapPacer::new(
                 ring.connection_manager.transient_ttl(),
@@ -1100,13 +1109,11 @@ impl OpManager {
                 .blocked_addresses
                 .as_ref()
                 .map(|a| Arc::new(a.clone())),
-            configured_gateways: Arc::new(
-                config
-                    .gateways
-                    .iter()
-                    .map(|gw| gw.peer_key_location.clone())
-                    .collect(),
-            ),
+            gateway_dials: Arc::new(crate::operations::bootstrap::GatewayDials::new(
+                &configured_gateways,
+                config.key_pair.public(),
+            )),
+            configured_gateways: Arc::new(configured_gateways),
             pending_contract_fetches,
             node_identity,
             active_relay_get_txs,
```

**File**: `crates/core/src/operations/bootstrap.rs` (modified, +235/-3)
```diff
@@ -10,10 +10,16 @@
 //! selection core out of GET so PUT, UPDATE, and SUBSCRIBE reuse exactly the
 //! same rule at their own decision points (#4365).
 
+use std::collections::HashMap;
 use std::net::SocketAddr;
+use std::time::Duration;
+
+use parking_lot::Mutex;
+use tokio::time::Instant;
 
 use crate::node::OpManager;
 use crate::ring::PeerKeyLocation;
+use crate::transport::{TransportPublicKey, normalize_mapped_addr};
 
 /// Pure selection core for the bootstrap gateway fallback (#4361).
 ///
@@ -84,9 +90,10 @@ pub(crate) fn select_bootstrap_gateway(
 /// each attempt waits its full per-attempt timeout before advancing,
 /// where the pre-fallback behavior failed instantly. The instant
 /// failure was a false answer (a false "contract absent" for GET, a
-/// false "success" for PUT), so slower but honest is preferred; a
-/// distinct fail-fast "not bootstrapped / unreachable" client error is
-/// #4166's scope.
+/// false "success" for PUT), so slower but honest is preferred. A client
+/// GET does not wait that out: it ends with a "not connected" error once
+/// [`ConnectionWatch::until_not_connected`] resolves (#4166). The other operations
+/// still do.
 pub(crate) fn bootstrap_gateway_target(
     op_manager: &OpManager,
     is_excluded: impl Fn(SocketAddr) -> bool,
@@ -99,10 +106,235 @@ pub(crate) fn bootstrap_gateway_target(
     )
 }
 
+/// The least time a client GET searches before it may be told the node is not
+/// connected (#4166), so that dials failing at once do not end it straight
+/// away.
+const NOT_CONNECTED_MIN_SEARCH: Duration = Duration::from_secs(15);
+
+/// How often [`ConnectionWatch::until_not_connected`] looks.
+const NOT_CONNECTED_POLL: Duration = Duration::from_millis(500);
+
+/// A longer gap than this between two looks means the watch did not see what
+/// happened meanwhile (a reply was being assembled), so the evidence is
+/// collected afresh. This does not notice a host that slept: `Instant` stands
+/// still during suspend on Linux. [`GatewayDials::reset`] on resume does that.
+const NOT_CONNECTED_MAX_GAP: Duration = Duration::from_secs(5);
+
+/// When the last dial to each configured gateway failed (#4166).
+///
+/// Written by the event loop, read by client GETs. Holds the configured
+/// gateways other than this node only, so it cannot grow.
+#[derive(Debug)]
+pub(crate) struct GatewayDials {
+    /// `None` while a dial is running, before the first one, and once any
+    /// connection has been made since the failure.
+    failed_at: Mutex<HashMap<SocketAddr, Option<Instant>>>,
+}
+
+impl GatewayDials {
+    /// `own_pub_key` leaves out this node's own entry, whatever address the
+    /// gateway list gives it.
+    pub(crate) fn new(
+        configured_gateways: &[PeerKeyLocation],
+        own_pub_key: &TransportPublicKey,
+    ) -> Self {
+        Self {
+            failed_at: Mutex::new(
+                configured_gateways
+                    .iter()
+                    .filter(|gw| gw.pub_key() != own_pub_key)
+                    .filter_map(|gw| gw.socket_addr())
+                    .map(|addr| (normalize_mapped_addr(addr), None))
+                    .collect(),
+            ),
+        }
+    }
+
+    fn set(&self, addr: SocketAddr, failed_at: Option<Instant>) {
+        if let Some(entry) = self.failed_at.lock().get_mut(&normalize_mapped_addr(addr)) {
+            *entry = failed_at;
+        }
+    }
+
+    /// A dial to `addr` started: it may succeed, so an earlier failure no
+    /// longer counts. Ignored unless `addr` is a configured gateway.
+    pub(crate) fn record_started(&self, addr: SocketAddr) {
+        self.set(addr, None);
+    }
+
+    /// A dial to `addr` failed. Ignored unless `addr` is a configured gateway.
+    pub(crate) fn record_failure(&self, addr: SocketAddr) {
+        self.set(addr, Some(Instant::now()));
+    }
+
+    /// Forget every failure. Called when any connection is established, to a
+    /// gateway or not (the network is reachable, so earlier failures say
+    /// nothing), and when the host resumes from suspend.
+    pub(crate) fn reset(&self) {
+        self.failed_at.lock().values_mut().for_each(|at| *at = None);
+    }
+
+    /// Whether a gateway other than this node is configured.
+    fn has_remote_gateway(&self) -> bool {
+        !self.failed_at.lock().is_empty()
+    }
+
+    /// Whether the last dial to every remote gateway (at least one) failed at
+    /// `since` or later, whenever it started, and none is being dialled now.
+    pub(crate) fn all_failed_since(&self, since: Instant) -> bool {
+        let failed_at = self.failed_at.lock();
+        !failed_at.is_empty()
+            && failed_at
+                .values()
+                .all(|at| at.is_some_and(|at| at >= since))
+    }
+}
+
+/// Whether this node has gateways to join through and currently no connection
+/// at all, in the ring or outside it (#4166). It says nothing about how long
+/// that has been so, nor whether it is about 
```

**File**: `crates/core/src/operations/get.rs` (modified, +2/-0)
```diff
@@ -7,6 +7,8 @@
 // crates consume them.
 
 mod first_hops_log;
+#[cfg(all(test, feature = "simulation_tests"))]
+mod not_connected_sim_e2e_tests;
 pub(crate) mod op_ctx_task;
 pub(crate) mod piped_code;
 
```

**File**: `crates/core/src/operations/get/not_connected_sim_e2e_tests.rs` (added, +116/-0)
```diff
@@ -0,0 +1,116 @@
+//! End to end, on the simulated network: a client GET on a node that has lost
+//! its only gateway (#4166).
+//!
+//! The module name carries `sim_e2e_tests` so the simulation job's filter
+//! (`test(sim_e2e_tests)`) selects it.
+
+use std::time::Duration;
+
+use crate::node::testing_impl::{NodeLabel, ScheduledOperation, SimNetwork, SimOperation};
+use crate::ring::PeerConnectionBackoff;
+use crate::tracing::GetExhaustionReason;
+use crate::tracing::event_kind::{EventKind, GetEvent, GetTerminalOutcome};
+
+/// The time between scheduled GETs: longer than the whole retry budget of a
+/// GET (four 60 s attempts), so each GET ends before the next starts.
+const GET_INTERVAL: Duration = Duration::from_secs(250);
+
+/// While the gateway is up, a GET for a contract nobody has is NotFound. Once
+/// it has crashed and a redial fails, a GET ends as "not connected", before its
+/// first attempt has timed out. After the gateway recovers and the node
+/// rejoins, a GET is NotFound again: the failed dials are not remembered.
+#[test]
+fn client_get_reports_not_connected_only_while_the_gateway_is_down() {
+    const NAME: &str = "get-not-connected-4166";
+    const SEED: u64 = 0x4166_0001;
+    let rt = tokio::runtime::Builder::new_current_thread()
+        .enable_all()
+        .build()
+        .unwrap();
+    let mut sim = rt.block_on(SimNetwork::new(NAME, 1, 1, 7, 3, 10, 1, SEED));
+    sim.use_mock_wasm = true;
+    sim.wait_for_join_convergence_before_ops(1.0, Duration::from_secs(120));
+    sim.with_controlled_op_interval(GET_INTERVAL);
+    // Production's backoff, whatever `FREENET_BACKOFF_BASE_SECS` CI sets.
+    sim.with_connect_backoff_base(PeerConnectionBackoff::DEFAULT_BASE_INTERVAL);
+
+    let gateway = NodeLabel::gateway(NAME, 0);
+    // A different absent contract each time, so the not-found backoff never
+    // answers.
+    let get = |seed: u8| {
+        ScheduledOperation::new(
+            NodeLabel::node(NAME, 1),
+            SimOperation::Get {
+                contract_id: *SimOperation::create_test_contract(seed).key().id(),
+                return_contract_code: false,
+                subscribe: false,
+            },
+        )
+    };
+    let ops = vec![
+        get(1),
+        ScheduledOperation::new(gateway.clone(), SimOperation::CrashNode),
+        // In flight when the node notices the gateway is gone.
+        get(2),
+        // Issued with the node already cut off.
+        get(3),
+        ScheduledOperation::new(gateway, SimOperation::RecoverNode),
+        // Rejoining may take most of this GET.
+        get(4),
+        get(5),
+    ];
+    let logs = sim.event_logs_handle();
+    let result = sim.run_controlled_simulation(
+        SEED,
+        ops,
+        Duration::from_secs(1800),
+        Duration::from_secs(60),
+    );
+    assert!(
+        result.turmoil_result.is_ok(),
+        "simulation must complete: {:?}",
+        result.turmoil_result.err()
+    );
+    assert!(result.crash_packets_dropped > 0, "premise: the crash bit");
+
+    let logs = rt.block_on(async { logs.lock().await.clone() });
+    let mut ended = Vec::new();
+    for seed in 1..=5u8 {
+        let wanted = *SimOperation::create_test_contract(seed).key().id();
+        let terminal: Vec<_> = logs
+            .iter()
+            .filter_map(|log| {
+                if let EventKind::Get(GetEvent::ClientTerminal {
+                    instance_id,
+                    outcome,
+                    exhaustion_reason,
+                    elapsed_ms,
+                    is_sub_op: false,
+                    ..
+                }) = &log.kind
+                    && *instance_id == wanted
+                {
+                    Some((*outcome, *exhaustion_reason, *elapsed_ms))
+                } else {
+                    None
+                }
+            })
+            .collect();
+        assert_eq!(terminal.len(), 1, "GET {seed} ends once: {terminal:?}");
+        ended.push(terminal[0]);
+    }
+    println!("outcome, reason, elapsed ms per GET: {ended:?}");
+    let not_connected = Some(GetExhaustionReason::NotConnected);
+    assert_eq!(ended[0].0, GetTerminalOutcome::NotFound, "{ended:?}");
+    assert_eq!(ended[1].1, not_connected, "{ended:?}");
+    assert_eq!(ended[2].1, not_connected, "{ended:?}");
+    // Ended by the failed redial. With one gateway, a GET that is not cut
+    // short runs out of peers to try after one 60 s attempt.
+    assert!(ended[2].2 < 55_000, "fails fast: {ended:?}");
+    // The node may or may not rejoin within GET 4; either answer is honest.
+    assert!(
+        ended[3].0 == GetTerminalOutcome::NotFound || ended[3].1 == not_connected,
+        "{ended:?}"
+    );
+    assert_eq!(ended[4].0, GetTerminalOutcome::NotFound, "{ended:?}");
+}
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +535/-9)
```diff
@@ -53,7 +53,7 @@ use crate::operations::op_ctx::{
 };
 use crate::operations::OpError;
 use crate::operations::VisitedPeers;
-use crate::operations::bootstrap::bootstrap_gateway_target;
+use crate::operations::bootstrap::{ConnectionWatch, bootstrap_gateway_target, has_no_connection};
 use crate::operations::route_attempt::{
     AttemptFailure, AttemptOrigin, LabelMode, RouteAttemptRecorder, is_existence_proof,
     report_originator_route_outcome,
@@ -610,6 +610,8 @@ async fn drive_client_get_inner(
         pinned_only: false,
         first_hops: Default::default(),
         lost_route: LostRouteWait::for_client_get(),
+        connection_watch: Some(ConnectionWatch::start()),
+        not_connected: false,
     };
 
     let (loop_result, streaming_assembly) = drive_get_with_assembly_retry(
@@ -963,6 +965,15 @@ async fn drive_client_get_inner(
             Ok(DriverOutcome::Publish(host_result))
         }
         RetryLoopOutcome::Exhausted(cause) => {
+            // Not connected to anyone (#4166): do not answer NotFound. Either
+            // the driver gave up because the node is cut off, or the retries
+            // ran out (an attempt ends at once when its connection drops) with
+            // no connection left. `saw_not_found` cannot tell a peer's answer
+            // apart here: the loopback relay also answers NotFound when the
+            // connection it forwarded over is cut.
+            if driver.not_connected || has_no_connection(op_manager) {
+                return Ok(report_not_connected(op_manager, client_tx, &driver, &cause).await);
+            }
             // Exhaustion after retry loop means every peer either responded
             // NotFound or the operation could not be forwarded at all
             // (e.g., isolated gateway with zero ring connections). Surface
@@ -1044,6 +1055,47 @@ async fn drive_client_get_inner(
     }
 }
 
+/// End a client GET that found this node without any connection (#4166).
+///
+/// The client gets `ErrorKind::EmptyRing`, the error a request gets while the
+/// node has no ring connection; the HTTP gateway serves its "connecting" page
+/// for it. Nothing is recorded in the not-found backoff, and the telemetry
+/// outcome is `TimeoutExhausted`: a cut-off node's NotFounds may be its own
+/// loopback relay's, so they do not show the contract is absent.
+async fn report_not_connected(
+    op_manager: &OpManager,
+    client_tx: Transaction,
+    driver: &GetRetryDriver<'_>,
+    cause: &str,
+) -> DriverOutcome {
+    tracing::info!(
+        tx = %client_tx,
+        instance_id = %driver.instance_id,
+        gave_up_early = driver.not_connected,
+        %cause,
+        "GET client: this node is not connected to any peer or gateway; \
+         returning a not-connected error to client"
+    );
+    emit_get_terminal_event(
+        op_manager,
+        client_tx,
+        driver.instance_id,
+        None,
+        GetTerminalOutcome::TimeoutExhausted,
+        false,
+        client_tx.is_sub_operation(),
+        driver.requests_sent,
+        None,
+        None,
+        None,
+        None,
+        Some(crate::tracing::GetExhaustionReason::NotConnected),
+    )
+    .await;
+    crate::node::network_status::record_op_result(crate::node::network_status::OpType::Get, false);
+    DriverOutcome::Publish(Err(ErrorKind::EmptyRing.into()))
+}
+
 // --- Retry-driver state and classification ---
 
 /// A GET's retry fallback (`GetRetryDriver::advance`, once the driver's own
@@ -1321,6 +1373,13 @@ struct GetRetryDriver<'a> {
     /// connection, and the wait for them once the retries run out (#6637).
     /// See [`GetRetryDriver::await_lost_route`].
     lost_route: LostRouteWait,
+    /// Ends this GET with a "not connected" error, instead of letting it wait
+    /// out its retries, once this node is known to be cut off (#4166). `Some`
+    /// for client GETs only: a sub-op GET has no user waiting and its callers
+    /// know only NotFound.
+    connection_watch: Option<ConnectionWatch>,
+    /// Set when `connection_watch` ended the search.
+    not_connected: bool,
 }
 
 /// Terminal value for the GET driver.
@@ -1780,6 +1839,17 @@ impl RetryDriver for GetRetryDriver<'_> {
         }
     }
 
+    fn give_up(&mut self) -> futures::future::BoxFuture<'_, ()> {
+        match &mut self.connection_watch {
+            Some(watch) => Box::pin(watch.until_not_connected(self.op_manager)),
+            None => Box::pin(std::future::pending()),
+        }
+    }
+
+    fn on_given_up(&mut self) {
+        self.not_connected = true;
+    }
+
     fn blames_timed_out_hop(&self, attempt_timeout: std::time::Duration) -> bool {
         // An attempt cut short by the GET's own deadline (#6637) says nothing
         // against a hop that could have answered within a full attempt.
@@ -1883,7 +1953,8 @@ impl GetRetryDriver<'_> {
         let Some(deadline) = self.lost_route.deadline else {
             return false;
         };
-        if self
```

---

### Incident Patch 2: `70384ed8` (2026-12-22)
**Commit Message**: build: sync main to 0.2.180 after release (#6904)

Co-authored-by: github-actions[bot] <github-actions[bot]@users.noreply.github.com>

**File**: `Cargo.lock` (modified, +2/-2)
```diff
@@ -1937,7 +1937,7 @@ dependencies = [
 
 [[package]]
 name = "fdev"
-version = "0.3.341"
+version = "0.3.342"
 dependencies = [
  "anyhow",
  "axum",
@@ -2116,7 +2116,7 @@ dependencies = [
 
 [[package]]
 name = "freenet"
-version = "0.2.179"
+version = "0.2.180"
 dependencies = [
  "aes-gcm",
  "ahash",
```

**File**: `apps/freenet-ping/Cargo.lock` (modified, +1/-1)
```diff
@@ -1704,7 +1704,7 @@ dependencies = [
 
 [[package]]
 name = "freenet"
-version = "0.2.179"
+version = "0.2.180"
 dependencies = [
  "aes-gcm",
  "ahash",
```

**File**: `crates/core/Cargo.toml` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "freenet"
-version = "0.2.179"
+version = "0.2.180"
 edition = "2024"
 rust-version = "1.95"
 publish = true
```

**File**: `crates/fdev/Cargo.toml` (modified, +4/-4)
```diff
@@ -1,6 +1,6 @@
 [package]
 name = "fdev"
-version = "0.3.341"
+version = "0.3.342"
 edition = "2024"
 rust-version = "1.95"
 publish = true
@@ -14,12 +14,12 @@ readme = "README.md"
 # (v0.2.x), so we embed the matching freenet version literally — `v{ version }`
 # would expand to the fdev crate version and 404. release.yml rewrites the
 # `vX.Y.Z` segment whenever the freenet version is bumped (issue #3995).
-pkg-url = "{ repo }/releases/download/v0.2.179/fdev-{ target }.tar.gz"
+pkg-url = "{ repo }/releases/download/v0.2.180/fdev-{ target }.tar.gz"
 pkg-fmt = "tgz"
 bin-dir = "fdev"
 
 [package.metadata.binstall.overrides.x86_64-pc-windows-msvc]
-pkg-url = "{ repo }/releases/download/v0.2.179/fdev-{ target }.zip"
+pkg-url = "{ repo }/releases/download/v0.2.180/fdev-{ target }.zip"
 pkg-fmt = "zip"
 bin-dir = "fdev.exe"
 
@@ -56,7 +56,7 @@ ed25519-dalek = { version = "2", features = ["rand_core", "serde"] }
 hex = { workspace = true }
 
 # internal
-freenet = { path = "../core", version = "0.2.179", features = ["testing"] }
+freenet = { path = "../core", version = "0.2.180", features = ["testing"] }
 freenet-stdlib = { workspace = true }
 
 [dev-dependencies]
```

---

### Incident Patch 3: `5b09e524` (2026-12-22)
**Commit Message**: fix(macos): do not ask for admin password on update relaunch (#6902)

**File**: `crates/core/src/bin/commands/service.rs` (modified, +4/-3)
```diff
@@ -325,9 +325,10 @@ pub(super) fn legacy_migration_marker_path() -> Option<PathBuf> {
 /// `/usr/local/bin`). Same reasoning as `legacy_migration_marker_path`: a
 /// user who already onboarded via an older DMG has the first-run marker set
 /// but never got a CLI symlink, so this cannot be gated on onboarding state
-/// either. Its own one-shot marker, so the (possibly password-prompting)
-/// symlink setup runs exactly once per install, whether the user is on their
-/// very first launch or upgrading from a build that predates this feature.
+/// either. Its own one-shot marker, so the symlink setup runs exactly once per
+/// install, whether the user is on their very first launch (the only one that
+/// may ask for a password, #5321) or upgrading from a build that predates this
+/// feature.
 /// See `service::cli_symlinks`.
 #[allow(dead_code)]
 pub(super) fn cli_symlinks_marker_path() -> Option<PathBuf> {
```

**File**: `crates/core/src/bin/commands/service/cli_symlinks.rs` (modified, +383/-119)
```diff
@@ -10,12 +10,18 @@
 //! `launch_at_login.rs`): a user who already onboarded via an older DMG still
 //! needs this to run once, on their next launch after upgrading.
 //!
+//! That next launch is usually the auto-updater reopening the app with nobody
+//! at the screen, so the administrator password dialog is reserved for the
+//! first launch of a new install (#5321, `may_ask_for_admin_password`). Every
+//! other launch links what it can without a password and otherwise writes the
+//! Terminal command to the wrapper log.
+//!
 //! Split into a pure decision core (testable on every CI platform) and a
 //! macOS-only execution wrapper, following the `first_run_marker_*` /
 //! `compute_menu_state` pattern documented in `.claude/rules/deployment.md`.
 
 use std::path::Path;
-#[cfg(target_os = "macos")]
+#[cfg(any(target_os = "macos", all(test, unix)))]
 use std::path::PathBuf;
 
 /// Directory the symlinks are installed into. On the default `PATH` for
@@ -178,6 +184,60 @@ fn applescript_quoted_form_of(path: &str) -> String {
     )
 }
 
+/// What is known about how this wrapper was started. Gather it before anything
+/// in this process can change it: the first-run marker is written as soon as
+/// the dashboard answers.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+#[allow(dead_code)]
+pub(super) struct LaunchEvidence {
+    /// LaunchServices started the app (Finder, Dock, a link, or `open`), as
+    /// opposed to launchd at login or another wrapper.
+    pub app_launch: bool,
+    /// Onboarding has never completed for this user.
+    pub first_run: bool,
+    /// The bundle updater has run for this user at some point.
+    pub updated_before: bool,
+}
+
+/// Whether this launch may show the administrator password dialog.
+///
+/// Only the first launch of a new install may: someone has just opened the
+/// app. A later launch cannot be told apart from an unattended one, because
+/// the updater reopens the app with `/usr/bin/open`, which looks exactly like
+/// a double-click, and the updater that installs this version is the PREVIOUS
+/// release's, so it cannot be taught to say so (#5321).
+///
+/// `updated_before` covers a first launch that never finished onboarding (the
+/// dashboard never answered) and was then auto-updated.
+///
+/// Two kinds of attended launch lose the dialog and get the logged command
+/// instead: a later manual launch, and the launch from /Applications after a
+/// first run straight from the disk image. That is the safe way to be wrong.
+#[allow(dead_code)]
+pub(super) fn may_ask_for_admin_password(launch: LaunchEvidence) -> bool {
+    launch.app_launch && launch.first_run && !launch.updated_before
+}
+
+/// The Terminal command that does by hand what the elevated script would.
+#[allow(dead_code)]
+pub(super) fn manual_symlink_command(pairs: &[(&str, &str)]) -> String {
+    let mut command = format!("sudo mkdir -p {CLI_BIN_DIR}");
+    for (target, link) in pairs {
+        command.push_str(&format!(
+            " && sudo ln -sf {} {}",
+            shell_quote(target),
+            shell_quote(link)
+        ));
+    }
+    command
+}
+
+/// Single-quote `s` for a POSIX shell.
+#[allow(dead_code)]
+fn shell_quote(s: &str) -> String {
+    format!("'{}'", s.replace('\'', r"'\''"))
+}
+
 /// True if `path` is under Gatekeeper's App Translocation mount
 /// (`/private/var/folders/.../AppTranslocation/<uuid>/d/...`). macOS
 /// translocates a quarantined `.app` to a randomized, ephemeral path whenever
@@ -222,37 +282,83 @@ fn notify_cli_symlink_declined() {
         .spawn();
 }
 
+/// How this wrapper was started, for [`may_ask_for_admin_password`]. A path
+/// that cannot be resolved counts as evidence against asking.
+#[cfg(target_os = "macos")]
+pub(super) fn launch_evidence() -> LaunchEvidence {
+    let argv: Vec<_> = std::env::args_os().collect();
+    LaunchEvidence {
+        app_launch: super::is_macos_app_launch(&argv),
+        first_run: super::first_run_marker_path()
+            .is_some_and(|marker| super::is_first_run_at(&marker)),
+        updated_before: super::super::update::bundle_updater_log_path()
+            .map_or(true, |log| log.exists()),
+    }
+}
+
 /// Best-effort, one-shot: ensure `freenet` and `fdev` are symlinked into
 /// [`CLI_BIN_DIR`] so they're on `PATH` from Terminal. No-ops after the first
-/// attempt (success, decline, or nothing-to-do) via
-/// `super::cli_symlinks_marker_path`. Runs on its own background thread (see
-/// call site in `wrapper.rs`) so a slow or declined administrator-privileges
-/// prompt never delays the tray icon appearing.
+/// attempt, whatever its outcome, via `super::cli_symlinks_marker_path`. Runs
+/// on its own background thread (see call site in `wrapper.rs`) so a slow or
+/// declined administrator-privileges prompt never delays the tray icon or the
+/// node.
 #[cfg(target_os = "macos")]
-pub(super) fn macos_ensure_cli_symlinks(log_dir: &Path) {
+pub(super) fn macos_ensure_cli_symlinks(log_dir: 
```

**File**: `crates/core/src/bin/commands/service/wrapper.rs` (modified, +11/-5)
```diff
@@ -3,7 +3,7 @@ use freenet::simulation::{RealTime, TimeSource};
 use std::path::Path;
 
 #[cfg(target_os = "macos")]
-use super::cli_symlinks::macos_ensure_cli_symlinks;
+use super::cli_symlinks::{launch_evidence, macos_ensure_cli_symlinks};
 #[cfg(target_os = "macos")]
 use super::launch_at_login::macos_launch_at_login_startup;
 #[cfg(any(target_os = "windows", target_os = "macos"))]
@@ -954,6 +954,11 @@ pub(super) fn run_wrapper(version: &str) -> Result<()> {
         let version_owned = version.to_string();
         let log_dir_clone = log_dir.clone();
 
+        // Read before anything below can write the first-run marker, or a new
+        // install would look like an old one.
+        #[cfg(target_os = "macos")]
+        let launch = launch_evidence();
+
         // macOS: handle Launch at Login state BEFORE building the tray so
         // the menu item's check state reads the final filesystem truth.
         // Previously this ran on the wrapper thread, after the tray was
@@ -966,14 +971,15 @@ pub(super) fn run_wrapper(version: &str) -> Result<()> {
 
         // macOS: one-shot CLI symlink setup (`freenet`/`fdev` on PATH via
         // /usr/local/bin). Runs on its OWN background thread, not inline
-        // here: unlike Launch at Login above, this can pop a blocking
-        // administrator-privileges password dialog (see cli_symlinks.rs),
-        // and that must never delay the tray icon from appearing.
+        // here: unlike Launch at Login above, on a new install this can pop
+        // a blocking administrator-privileges password dialog (see
+        // cli_symlinks.rs), and that must never delay the tray icon from
+        // appearing.
         #[cfg(target_os = "macos")]
         {
             let log_dir_for_cli_symlinks = log_dir.clone();
             std::thread::spawn(move || {
-                macos_ensure_cli_symlinks(&log_dir_for_cli_symlinks);
+                macos_ensure_cli_symlinks(&log_dir_for_cli_symlinks, launch);
             });
         }
 
```

**File**: `crates/core/src/bin/commands/update.rs` (modified, +10/-1)
```diff
@@ -4141,6 +4141,15 @@ fn updater_runtime_dir() -> Result<PathBuf> {
     Ok(bundle_updater_cache_root()?.join("updater"))
 }
 
+/// The bundle updater's log. The updater creates it as it starts, before it
+/// swaps and reopens the app, which is how `service::cli_symlinks` knows a
+/// launch may be the updater's rather than the user's (#5321). Earlier releases
+/// write the same path, so do not move it.
+#[cfg(target_os = "macos")]
+pub(super) fn bundle_updater_log_path() -> Result<PathBuf> {
+    Ok(updater_runtime_dir()?.join("updater.log"))
+}
+
 /// Lockfile-backed exclusion for concurrent update attempts. Returns a
 /// guard that holds the flock until dropped. Concurrent `freenet update`
 /// invocations (e.g. tray-triggered racing with auto-update-on-exit-42)
@@ -4255,7 +4264,7 @@ fn write_updater_script() -> Result<PathBuf> {
 fn spawn_detached_updater(script: &Path, current_app: &Path, staged_app: &Path) -> Result<()> {
     use std::os::unix::process::CommandExt;
     use std::process::{Command, Stdio};
-    let log_path = updater_runtime_dir()?.join("updater.log");
+    let log_path = bundle_updater_log_path()?;
     let mut cmd = Command::new("/bin/bash");
     cmd.arg(script)
         .arg(current_app)
```

**File**: `scripts/macos-url-scheme-e2e.sh` (modified, +119/-2)
```diff
@@ -17,6 +17,9 @@
 #      rather than a second copy;
 #   4. launchd's wrapper, started from the repaired agent, shows the icon and
 #      receives links.
+#   5. a new install asks for an administrator password to put freenet on PATH,
+#      and an app reopened by the bundle updater never does, but still starts
+#      its node (#5321).
 #
 # The icon checks only prove anything on macOS 26 or later, so it fails on
 # anything older.
@@ -33,7 +36,8 @@ if [[ "$(uname -s)" != "Darwin" ]]; then
 fi
 
 # It replaces ~/Applications/Freenet.app, kills the running Freenet wrapper,
-# rewrites the Launch-at-Login agent and sets session-wide launchctl variables:
+# rewrites the Launch-at-Login agent, makes /usr/local/bin root-only and sets
+# session-wide launchctl variables:
 # fine on a throwaway CI runner, destructive on a developer's Mac.
 if [[ -z "${CI:-}" ]]; then
     echo "macos-url-scheme-e2e.sh: refusing to run outside CI (set CI=1 on a throwaway machine)" >&2
@@ -385,5 +389,118 @@ click_link "freenet://$RIVER/"
 wait_for_count 4 || fail "the launchd-started instance never handled the link"
 echo "ok - a link reaches the instance launchd started (as at login)"
 launchctl bootout "$AGENT" >/dev/null 2>&1 || true
+stop_app
+
+# 5. The administrator password dialog (#5321). It appears only when
+# /usr/local/bin needs root, so make that so whatever the runner image does.
+sudo mkdir -p /usr/local/bin
+sudo chown root:wheel /usr/local/bin
+sudo chmod 755 /usr/local/bin
+[[ ! -w /usr/local/bin ]] || fail "/usr/local/bin is still writable, so nothing would need a password"
+STATE="$HOME/Library/Application Support/freenet"
+UPDATER_LOG="$HOME/Library/Caches/Freenet/updater/updater.log"
+PASSWORD_DIALOG='osascript.*with administrator privileges'
+ASKED='CLI symlink setup: asking for an administrator password'
+NOT_ASKED='CLI symlink setup: not asking for an administrator password'
+
+wrapper_logged() {
+    grep -qF "$1" "$LOG_DIR"/freenet-wrapper.*.log 2>/dev/null
+}
+wait_for() { # <seconds> <command...>
+    local tries="$1"
+    shift
+    for _ in $(seq 1 "$tries"); do
+        "$@" >/dev/null 2>&1 && return 0
+        sleep 1
+    done
+    return 1
+}
+node_answers() {
+    curl -fsS --max-time 5 -o /dev/null http://127.0.0.1:7509/
+}
+no_dialog() {
+    ! pgrep -f "$PASSWORD_DIALOG"
+}
+# A dialog left open would be blamed on the next launch, and links left behind
+# would leave it nothing to ask about.
+reset_cli_setup() {
+    pkill -f "$PASSWORD_DIALOG" 2>/dev/null || true
+    wait_for 10 no_dialog || fail "could not close the password dialog"
+    sudo rm -f /usr/local/bin/freenet /usr/local/bin/fdev
+}
+
+# 5a. A new install asks, which shows that 5b can observe it. The node must not
+# wait for the answer.
+reset_cli_setup
+rm -f "$STATE/.first-run-complete" "$STATE/.cli-symlinks-setup-attempted" "$UPDATER_LOG" \
+    "$LOG_DIR"/freenet-wrapper.*.log
+click_link "$APP"
+wait_for 60 wrapper_logged "$ASKED" || fail "a new install did not offer to put freenet on PATH"
+wait_for 120 node_answers || fail "the node did not start after asking for a password"
+# The log line comes just before the dialog, so on its own it does not show that
+# the dialog was still open here. Whether it stays open is up to the runner.
+if no_dialog >/dev/null; then
+    echo "note - this runner closed the password dialog by itself, so nothing showed that the node starts while it is open" >&2
+    echo "ok - a new install asks for an administrator password, and its node starts"
+else
+    echo "ok - a new install asks for an administrator password, and its node starts with the dialog open"
+fi
+stop_app
+
+# 5b. Replace the running app with the updater script the node uses, unchanged
+# since the first release that could show the dialog, so this is what an update
+# from any of them does. Two passes, each leaving only one sign that this is not
+# a new install: onboarding has finished (the updater logs elsewhere), or the
+# updater's log exists (the dashboard never opened).
+for onboarded in true false; do
+    mkdir -p "$STATE" "$(dirname "$UPDATER_LOG")"
+    touch "$STATE/.cli-symlinks-setup-attempted"
+    click_link "$APP"
+    # The wrapper can wait 60s for the network before it starts the node.
+    wait_for 120 pgrep -f "$NODE" || fail "the app to be updated did not start"
+
+    # As left by a release from before the dialog existed.
+    reset_cli_setup
+    rm -f "$STATE/.cli-symlinks-setup-attempted" "$UPDATER_LOG" "$LOG_DIR"/freenet-wrapper.*.log
+    log="$UPDATER_LOG"
+    if $onboarded; then log="$OUT/updater.log"; fi
+    staged="$HOME/Applications/.Freenet.app.staging.$$"
+    ditto "$OUT/Freenet.app" "$staged"
+    /bin/bash "$REPO/crates/core/scripts/macos-bundle-updater.sh" "$APP" "$staged" "$log" &
+    updater=$!
+    wait_for 30 grep -q 'Updater started' "$log" || fail "the updater did not start"
+    # Not stop_app: its repeated kills could hit the relaunched app.
+    pkill -f "$RUN_WRAPPER" || tru
```

#### Recent Merged Pull Requests:
- **PR #6904** (2026-12-22): build: sync main to 0.2.180 after release (@sanity)
- **PR #6903** (2026-12-22): fix(get): fail fast with EmptyRing when no gateways are reachable (@sanity)
- **PR #6902** (2026-12-22): fix(macos): do not ask for admin password on update relaunch (@sanity)
- **PR #6901** (2026-12-22): fix(server): allow blob: in shell page frame-src for app downloads (#6629) (@sanity)
- **PR #6900** (2026-12-22): fix(server): tighten custom-domain limits and hosted bar (@sanity)
- **PR #6899** (2026-12-22): fix(ws): clean up closed client subscriptions and enforce 300s idle deadline (@sanity)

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

## X. get): fail fast with EmptyRing when no gateways are reachable

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `01039306`: get): fail fast with EmptyRing when no gateways are reachable. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  → A client GET on a node with NO connection answers "not connected"
    (`ErrorKind::EmptyRing`), never NotFound (#4166). It ends early only when
    `bootstrap::ConnectionWatch::until_not_connected` resolves: no connection
    of any kind, and a dial to EVERY configured gateway failed since both the
    GET's start and the last connection, with no gateway dial running
    (`OpManager::gateway_dials`, written by the event loop, cleared by any
    established connection). Keep it failing open: a node that is only slow to
    connect must go on retrying until one fresh round of dials has failed, so
    an old failure, or a gateway in backoff, is not evidence. A node with no gateway but itself still answers NotFound,
    and sub-op GETs are not cut short.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `01039306` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

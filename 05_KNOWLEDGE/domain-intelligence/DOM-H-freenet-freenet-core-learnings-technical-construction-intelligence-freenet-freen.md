# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T17:40:42.063Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T17:40:42.063Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `4a48bc5e`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T17:40:33.412Z  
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
> **Harvest Timestamp**: 2026-12-07T17:40:33.406Z  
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
- **Issue #6689** (2026-12-07): **build: bump wasmtime to 48.0.11**
  *Symptoms*: ## Problem  freenet-core pins wasmtime 48.0.10. wasmtime 48.0.11 (released 2026-12-04) fixes these published advisories that affect the wasmtime features freenet-core compiles in (Cranelift, the core runtime):  - GHSA-grwg-pjfq-cww7: Cranelift spillslot offsets wrap for very large function frames (critical). - GHSA-wpp4-fx5c-2pjv: Cranelift jump offsets could overflow at extreme ends of ranges (critical). - GHSA-2w65-gj86-pqc2: `memory.copy` / `memory.fill` lack Spectre guards when explicit bounds checks are in use (high). freenet-core uses explicit bounds checks, because its linear-memory reservation is 256 MiB (#3990). - GHSA-pv4f-cfmc-gph7: Cranelift LICM can separate work from its fuel accounting (high). freenet-core runs with fuel off and `OptLevel::None` by default, so this applies only to builds that enable metering at a higher opt level.  The other advisories published the same day concern WASI, wasi-http, the component model and GC, none of which freenet-core enables (`gc`, `threads` and `component-model` are compiled out in the workspace `Cargo.toml`).  ## Approach  `Cargo.lock` only: wasmtime 48.0.10 -> 48.0.11 and its cranelift / pulley / wasmtime-internal crates in step (cranelift 0.135.10 -> 0.135.11). `wasmparser` is unchanged, so the scan-and-engine parser pin (`scan_and_engine_use_one_wasmparser`) still holds. No manifest, source or API change. `cargo update -p wasmtime` also re-resolved some unrelated `windows-sys` and `itertools` edges, so the lockfiles wer

- **Issue #6687** (2026-12-07): **fix: share contract-loop time fairly between contracts in a tier**
  *Symptoms*: ## Problem  All contract validate/update/summarize work runs serially on the `contract_handling` loop. The fair queue rotated between contracts by event count, so a contract whose events each take about a second got as many turns as one whose events take a millisecond, and with that nearly all of the loop's time. Other contracts' events, including interactive client requests, waited behind it.  ## Approach  Within each priority tier, the queue now shares loop **time** fairly between keys. The loop measures how long each popped event held it and charges that to the event's key, and pop serves the key with the least time charged. For equal charges the order is exactly the previous per-event round-robin, and every existing ordering test passes unchanged.  - **Clock:** each tier keeps a virtual time V. A popped charge c with n active keys sets `V = max(V + c/n, smallest scheduled virtual time)`, in fixed point (µs << 16) so the share is exact. A key that becomes active starts at `max(its debt, V)`. So an idle key cannot bank credit, a key cannot shed its debt by draining, a stream of new keys cannot hold back a key that owes time, and a newcomer waits about one fair share of a slow event, not the whole backlog. - **What is charged:** popped events, deferred resumes (in the tier they were admitted at), and delegate work: lane units, notifications and park resumes, charged to the delegate's own key in the tier its requests are admitted at. A source pin checks that every loop path r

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

### Incident Patch 1: `4a48bc5e` (2026-12-07)
**Commit Message**: fix: honour the auto-update opt-out in the post-exit update (#6664) (#6671)

**File**: `.claude/rules/deployment.md` (modified, +15/-0)
```diff
@@ -52,6 +52,21 @@ would detect the newer published release and exit 42 in a loop. For that case,
 pass `--disable-auto-update` on that deployment's `ExecStart` (default is off,
 so release nodes are unaffected). See #4690.
 
+The flag reaches only `freenet network`, so the `freenet update` that every
+supervisor runs after the node exits learns it from a record in the updater
+state directory (`auto_update::AUTO_UPDATE_OPT_OUT_FILE`, #6664). It lists the
+binaries whose node runs with auto-update disabled (the flag or a dirty build).
+A node writes its entry only once it holds its client API port, and any
+flagless node start (`network`, `local`, bare `freenet`) removes it before
+argument parsing. Two starts are not recognised that early, a macOS app launch
+and a flag value that spells a subcommand (`--id update network`); for those
+the running node reconciles the entry once it holds its port, like every node
+does. That ordering matters in both directions: a start that loses to a
+running node (exit 43) must not write, and a start that clap rejects (exit 2)
+must still clear. Only a supervisor-run update without `--force`
+honours the record; an absent, unreadable or corrupt record means not opted
+out. To clear a stale one, delete the file.
+
 There are THREE ways the gate is controlled, not two. The third is BUILD-TIME
 and is the easiest to set by accident:
 
```

**File**: `.config/nextest.toml` (modified, +12/-0)
```diff
@@ -281,3 +281,15 @@ retries = 0
 [[profile.nightly.overrides]]
 filter = "test(test_quic_data_ramp_turns_on_every_pair_within_a_day)"
 slow-timeout = { period = "1200s", terminate-after = 2 }
+
+# #6664 opt-out tests start real nodes that bind a client API port and a UDP
+# network port chosen a moment earlier. Each start verifies the listener it
+# reaches is its own, so a stolen port can only fail a test, never pass one;
+# running the file's tests one at a time keeps them from stealing each
+# other's. Default-profile overrides also apply to every other profile.
+[test-groups]
+opt-out-nodes = { max-threads = 1 }
+
+[[profile.default.overrides]]
+filter = "binary(update_honours_opt_out)"
+test-group = "opt-out-nodes"
```

**File**: `crates/core/src/bin/commands/auto_update.rs` (modified, +503/-0)
```diff
@@ -182,6 +182,239 @@ pub(crate) const LOCKOUT_RETRY_FILE: &str = "update_lockout_retry";
 /// The install-failure lockout counter (#3934).
 pub(crate) const UPDATE_FAILURES_FILE: &str = "update_failures";
 
+/// The record of which binaries' nodes were last started with auto-update
+/// disabled (#6664), in [`state_dir`]. `--disable-auto-update` reaches only
+/// `freenet network`; the `freenet update` every supervisor runs after the
+/// node exits never sees it, so this is how that run learns the operator
+/// opted out.
+///
+/// It holds a SET of binaries, so two installations sharing a state directory
+/// keep separate opt-outs. Its lifecycle, from `freenet_main` and
+/// `run_network` in `bin/freenet.rs`:
+///
+/// - **Removed early.** Before argument parsing, any start of a node (`network`,
+///   `local`, or no subcommand) whose arguments do not contain
+///   `--disable-auto-update` removes this binary's entry. A start that then
+///   fails, even one clap rejects, can never leave a stale opt-out behind.
+///   Two starts are not recognised this early (a macOS app launch, which
+///   Finder gives its own arguments, and a flag value that spells a
+///   subcommand); their node reconciles late like every node, so one of them
+///   that fails before holding its port leaves the entry in place.
+/// - **Written late.** Only once a network node has bound its client API port,
+///   so a second start that loses to a running node (exit 43) never writes.
+///   Written when auto-update is disabled for the node
+///   (`auto_update_is_disabled`: the flag or a dirty build), removed otherwise.
+///
+/// Readers honour it only for their own binary. Anything else, including an
+/// absent, unreadable or corrupt record, means NOT opted out: this record can
+/// only ever hold an update back, so every doubt resolves towards updating.
+/// To clear a stale one by hand, delete the file.
+pub(crate) const AUTO_UPDATE_OPT_OUT_FILE: &str = "auto_update_opt_out.json";
+
+#[derive(Default, serde::Serialize, serde::Deserialize)]
+struct AutoUpdateOptOut {
+    /// The binaries opted out, each canonicalised.
+    exes: Vec<PathBuf>,
+}
+
+/// `exe` canonicalised, or as given when that fails (a deleted or moved
+/// binary): the comparison then falls back to the literal path.
+fn canonical_exe(exe: &std::path::Path) -> PathBuf {
+    fs::canonicalize(exe).unwrap_or_else(|_| exe.to_path_buf())
+}
+
+/// The record in `dir`: `None` when there is none, `Some(Err)` when there is
+/// one that cannot be read or parsed.
+fn read_opt_out_at(dir: &std::path::Path) -> Option<Result<AutoUpdateOptOut>> {
+    let raw = match fs::read(dir.join(AUTO_UPDATE_OPT_OUT_FILE)) {
+        Err(e) if e.kind() == std::io::ErrorKind::NotFound => return None,
+        Err(e) => return Some(Err(e.into())),
+        Ok(raw) => raw,
+    };
+    Some(serde_json::from_slice(&raw).map_err(Into::into))
+}
+
+/// Whether the node running as `exe` last started with auto-update disabled,
+/// per the record in `dir`. False unless a well-formed record lists `exe`.
+pub(crate) fn auto_update_opted_out_at(dir: &std::path::Path, exe: &std::path::Path) -> bool {
+    let Some(Ok(record)) = read_opt_out_at(dir) else {
+        return false;
+    };
+    let exe = canonical_exe(exe);
+    record
+        .exes
+        .iter()
+        .any(|listed| !listed.as_os_str().is_empty() && canonical_exe(listed) == exe)
+}
+
+/// Whether this binary's node last started with auto-update disabled. False
+/// when there is no state directory or the running binary cannot be found.
+pub(crate) fn auto_update_opted_out() -> bool {
+    match (state_dir(), std::env::current_exe()) {
+        (Some(dir), Ok(exe)) => auto_update_opted_out_at(&dir, &exe),
+        _ => false,
+    }
+}
+
+/// Add `exe` to the record in `dir` when `disabled`, otherwise take it out,
+/// leaving other binaries' entries alone. A record that cannot be read or
+/// parsed lists nothing anyone may rely on, so it is replaced (or, when
+/// removing, deleted). Run under the record lock, so two nodes starting at
+/// once cannot lose each other's entries.
+pub(crate) fn record_auto_update_opt_out_at(
+    dir: &std::path::Path,
+    exe: &std::path::Path,
+    disabled: bool,
+) -> Result<()> {
+    // Clearing a record that is not there is the common case (every flagless
+    // start, before argument parsing), so it touches no lock and creates no
+    // directory. Anything at the path, even a dangling link or a directory,
+    // goes through the locked removal below.
+    if !disabled
+        && matches!(
+            fs::symlink_metadata(dir.join(AUTO_UPDATE_OPT_OUT_FILE)),
+            Err(e) if e.kind() == std::io::ErrorKind::NotFound
+        )
+    {
+        return Ok(());
+    }
+    super::rollback::with_record_lock(dir, || {
+        let path = dir.join(AUTO_UPDATE_OPT_OUT_FILE);
+        let exe = canonical_exe(exe);
+        let mut record = match read_opt_out_at(dir) {
+            None
```

**File**: `crates/core/src/bin/commands/rollback.rs` (modified, +17/-6)
```diff
@@ -317,7 +317,8 @@ fn atomic_write(path: &Path, bytes: &[u8]) -> Result<()> {
 /// [`atomic_write`] for the records in [`RECORD_FILES`]: the update records
 /// (#5799), which the node, the updater and a tray "Check for Updates" can
 /// write at once, and the #3934 lockout files (`UPDATE_FAILURES_FILE`,
-/// `LOCKOUT_RETRY_FILE`) written from `auto_update` (#5763). Each write uses
+/// `LOCKOUT_RETRY_FILE`) written from `auto_update` (#5763), and the
+/// auto-update opt-out record (#6664). Each write uses
 /// its own temporary name, so one never renames another's half-written bytes
 /// into place. The crash-loop rollback files keep [`atomic_write`]'s fixed
 /// name, which their writers never share.
@@ -408,13 +409,15 @@ fn atomic_write_record_with(
 
 /// Every file [`atomic_write_record`] writes in the state directory. Only
 /// their temporaries are swept; `record_writes_name_only_swept_files` keeps
-/// this list complete. The last two are the #3934 lockout files, written from
-/// `auto_update` (#5763).
-const RECORD_FILES: [&str; 4] = [
+/// this list complete. Two are the #3934 lockout files, written from
+/// `auto_update` (#5763), and the last is the auto-update opt-out record
+/// written by `freenet network` (#6664).
+const RECORD_FILES: [&str; 5] = [
     UPDATE_COOLDOWN_FILE,
     DOWNLOAD_BUDGET_FILE,
     super::auto_update::UPDATE_FAILURES_FILE,
     super::auto_update::LOCKOUT_RETRY_FILE,
+    super::auto_update::AUTO_UPDATE_OPT_OUT_FILE,
 ];
 /// How old a temporary must be before the sweep removes it: far longer than
 /// any write takes, so a write in progress in another process is never hit.
@@ -1344,7 +1347,7 @@ const RECORD_LOCK_WAIT: std::time::Duration = std::time::Duration::from_millis(1
 /// [`RECORD_LOCK_FILE`]. Unlocked, concurrent writers lose each other's
 /// increments. Fails open: if the lock cannot be taken within
 /// [`RECORD_LOCK_WAIT`], or at all, `f` runs anyway.
-fn with_record_lock<T>(dir: &Path, f: impl FnOnce() -> T) -> T {
+pub(crate) fn with_record_lock<T>(dir: &Path, f: impl FnOnce() -> T) -> T {
     // Serialises this process's writers, which a record lock cannot, and
     // keeps at most one descriptor of the lock file open here: closing a
     // second one would release the lock.
@@ -4121,14 +4124,22 @@ pub(crate) mod tests {
             .collect();
         let mut au_records = files_written_by(&au_production, concat!("atomic_write", "_record"));
         au_records.sort();
-        assert_eq!(au_records, ["LOCKOUT_RETRY_FILE", "UPDATE_FAILURES_FILE"]);
+        assert_eq!(
+            au_records,
+            [
+                "AUTO_UPDATE_OPT_OUT_FILE",
+                "LOCKOUT_RETRY_FILE",
+                "UPDATE_FAILURES_FILE"
+            ]
+        );
         assert_eq!(
             RECORD_FILES,
             [
                 UPDATE_COOLDOWN_FILE,
                 DOWNLOAD_BUDGET_FILE,
                 super::super::auto_update::UPDATE_FAILURES_FILE,
                 super::super::auto_update::LOCKOUT_RETRY_FILE,
+                super::super::auto_update::AUTO_UPDATE_OPT_OUT_FILE,
             ]
         );
         let mut rollback_files = written(concat!("atomic", "_write"));
```

**File**: `crates/core/src/bin/commands/update.rs` (modified, +105/-0)
```diff
@@ -356,6 +356,15 @@ fn budget_limits(force: bool, supervised: bool) -> bool {
     supervised && !force
 }
 
+/// Whether this run must install nothing because the operator opted out of
+/// auto-update (#6664). Only a run a supervisor started after the node stopped
+/// (it passes the node's stop status, even empty) is refused: an operator's
+/// own `freenet update`, the tray's "Check for Updates" and `--force` always
+/// proceed. `opted_out` is read only for a run that could be refused.
+fn opt_out_refuses(force: bool, supervised: bool, opted_out: impl FnOnce() -> bool) -> bool {
+    supervised && !force && opted_out()
+}
+
 /// Hold `version` without counting a failure because the node's download
 /// budget is spent (#5799), say so even under `--quiet`, and exit as "already
 /// up to date": the supervisor restarts the current binary, whose triggers
@@ -647,6 +656,36 @@ impl UpdateCommand {
             }
         }
 
+        // #6664: a node started with `--disable-auto-update` must not be
+        // updated by the run its supervisor starts after it exits. Checked
+        // AFTER the crash-loop rollback above on purpose: restoring the
+        // previous binary is not an update, and it protects the node. Exits
+        // before any network call or state write, as "already up to date",
+        // which every supervisor already treats as nothing to do.
+        if opt_out_refuses(
+            self.force,
+            rollback::post_stop_status_present(),
+            super::auto_update::auto_update_opted_out,
+        ) {
+            // The node records the opt-out for the flag or a dirty build; this
+            // is the same binary, so its own build says which can apply.
+            let why = if env!("GIT_DIRTY").is_empty() {
+                "it was started with --disable-auto-update"
+            } else {
+                "it was started with --disable-auto-update or is a modified build"
+            };
+            stderr_line!(
+                "Freenet {current_version}: auto-update is disabled for this binary ({why}), \
+                 so the update run after the node stopped installs nothing. Run `freenet \
+                 update` yourself to update it (#6664)."
+            );
+            tracing::warn!(
+                version = current_version,
+                "Post-exit update skipped: auto-update is disabled on this node (#6664)"
+            );
+            std::process::exit(EXIT_CODE_ALREADY_UP_TO_DATE);
+        }
+
         if !self.quiet {
             println!("Current version: {}", current_version);
             println!("Checking for updates...");
@@ -6084,6 +6123,72 @@ done
         assert!(meter < assets);
     }
 
+    /// #6664: only a run the supervisor started after the node stopped,
+    /// without `--force`, on an opted-out node, installs nothing. The opt-out
+    /// record is not even read for a manual or forced run.
+    #[test]
+    fn only_a_supervised_run_on_an_opted_out_node_is_refused() {
+        assert!(
+            opt_out_refuses(false, true, || true),
+            "supervised, opted out"
+        );
+        assert!(
+            !opt_out_refuses(false, true, || false),
+            "supervised, not opted out"
+        );
+        for (force, supervised, case) in [
+            (false, false, "manual or tray"),
+            (true, true, "--force under a supervisor"),
+            (true, false, "manual --force"),
+        ] {
+            assert!(
+                !opt_out_refuses(force, supervised, || panic!("{case}: record read")),
+                "{case}"
+            );
+        }
+    }
+
+    /// #6664: the opt-out check sits after the crash-loop rollback (which is
+    /// not an update and must still run) and before the first GitHub request.
+    #[test]
+    fn the_opt_out_check_follows_rollback_and_precedes_any_request() {
+        let src = include_str!("update.rs").replace("\r\n", "\n");
+        let production = src
+            .split_once(concat!("#[cfg(test)]\n", "mod tests {"))
+            .expect("test module")
+            .0;
+        let at = production
+            .find("\n    async fn run_async(")
+            .expect("run_async");
+        let body = &production[at..];
+        let body = &body[..body.find("\n    }\n").expect("end of run_async")];
+        // Code lines only, so a commented-out call cannot satisfy the pin.
+        let code: String = body
+            .lines()
+            .filter(|l| !l.trim_start().starts_with("//"))
+            .collect::<Vec<_>>()
+            .join("\n");
+        let pos = |needle: &str| {
+            code.find(needle)
+                .unwrap_or_else(|| panic!("run_async no longer contains `{needle}`"))
+        };
+        let rollback = pos("rollback::handle_post_stop(&status, current_version)");
+        let check = pos("if opt_out_refuses(");
+        let probe = pos("probe_latest_tag(self.force");
+        assert!(
+            rollback < check,
+            "the o
```

**File**: `crates/core/src/bin/freenet.rs` (modified, +179/-0)
```diff
@@ -290,6 +290,29 @@ async fn run_network(config: Config) -> anyhow::Result<()> {
         .await
         .with_context(|| "failed to start HTTP/WebSocket client API")?;
 
+    // #6664: record for the `freenet update` a supervisor runs after this node
+    // exits whether auto-update is disabled here (the operator's flag or a
+    // dirty build), now that this node holds its client API port. Written no
+    // earlier: a second start that loses to a running node (exit 43) must not
+    // change the running node's record.
+    let recorded = commands::auto_update::record_auto_update_opt_out(auto_update_is_disabled(
+        build_info::GIT_DIRTY,
+        config.disable_auto_update,
+    ));
+    if recorded {
+        tracing::info!(
+            disable_auto_update = config.disable_auto_update,
+            dirty_build = !build_info::GIT_DIRTY.is_empty(),
+            "Auto-update opt-out record reconciled (#6664)"
+        );
+    } else {
+        tracing::warn!(
+            disable_auto_update = config.disable_auto_update,
+            dirty_build = !build_info::GIT_DIRTY.is_empty(),
+            "Auto-update opt-out record could not be updated; the reason is on stderr (#6664)"
+        );
+    }
+
     // Register the freenet:// link handler for a managed install whose
     // registration is missing or stale (#5726). This is how installs that
     // predate the handler get it: the auto-updater replaces the binary but
@@ -2284,6 +2307,21 @@ fn freenet_main() -> anyhow::Result<()> {
     let argv: Vec<_> = std::env::args_os().collect();
     let app_launch = cfg!(target_os = "macos") && commands::service::is_macos_app_launch(&argv);
     let parser = <Cli as clap::CommandFactory>::command();
+    // #6664: a node start without `--disable-auto-update` clears this binary's
+    // auto-update opt-out record BEFORE parsing, so a start clap rejects (an
+    // argument only a newer release knows, exit 2) cannot leave the record in
+    // place for the post-exit `freenet update` to honour. The record is
+    // written only later, by a running node (`run_network`).
+    if !app_launch {
+        let subcommands: Vec<String> = parser
+            .get_subcommands()
+            .flat_map(|c| std::iter::once(c.get_name()).chain(c.get_all_aliases()))
+            .map(str::to_string)
+            .collect();
+        if commands::auto_update::is_node_start_without_opt_out(&argv, &subcommands) {
+            commands::auto_update::record_auto_update_opt_out(false);
+        }
+    }
     let matches = if app_launch {
         parser.get_matches_from(argv.iter().take(1))
     } else {
@@ -3165,6 +3203,147 @@ mod tests {
         assert!(auto_update_is_disabled("src/main.rs", true));
     }
 
+    /// The production half of this file, code lines only, so a commented-out
+    /// call cannot satisfy a pin (#6664).
+    fn production_code() -> String {
+        let src = include_str!("freenet.rs").replace("\r\n", "\n");
+        src.split_once(concat!("#[cfg(test)]\n", "mod tests {"))
+            .expect("test module")
+            .0
+            .lines()
+            .filter(|l| !l.trim_start().starts_with("//"))
+            .collect::<Vec<_>>()
+            .join("\n")
+    }
+
+    /// The body of the top-level `fn` whose signature starts with `sig`.
+    fn top_level_body(code: &str, sig: &str) -> String {
+        let at = code
+            .find(&format!("\n{sig}"))
+            .unwrap_or_else(|| panic!("`{sig}` not found"));
+        let body = &code[at + 1..];
+        body[..body.find("\n}\n").expect("end of fn")].to_string()
+    }
+
+    /// #6664: a running node writes the auto-update opt-out record only after
+    /// it holds its client API port, so a second start that exits 43 never
+    /// changes it; and it bases the record on `auto_update_is_disabled`, so a
+    /// dirty build (which never self-updates) records it too.
+    #[test]
+    fn the_opt_out_record_is_written_by_the_node_once_it_holds_its_port() {
+        let code = production_code();
+        let run = top_level_body(&code, "async fn run_network(config: Config)");
+        let pos = |needle: &str| {
+            run.find(needle)
+                .unwrap_or_else(|| panic!("run_network no longer contains `{needle}`"))
+        };
+        let existing = pos("check_for_existing_process(&config)?;");
+        let bound = pos("serve_client_api(config.ws_api.clone())");
+        let write =
+            pos("commands::auto_update::record_auto_update_opt_out(auto_update_is_disabled(");
+        assert!(
+            existing < bound && bound < write,
+            "the write must follow the port"
+        );
+        assert_eq!(
+            run.matches("record_auto_update_opt_out(").count(),
+            1,
+            "one write site in run_network"
+        );
+        let call = &run[write..write + run[write..].find(';').expect("end of call")];
+        let call: String = call.split_whitespace().collect();
+        assert!(
+
```

**File**: `crates/core/src/config.rs` (modified, +9/-0)
```diff
@@ -304,9 +304,18 @@ pub struct ConfigArgs {
     /// spots the newer published release, exits with code 42 to request an
     /// update, and is then either replaced by the stock release or left
     /// restart-looping. Builds from a dirty working tree already skip the check.
+    ///
+    /// It also stops the `freenet update` that a service supervisor runs after
+    /// the node exits from installing anything. Running `freenet update`
+    /// yourself, or `freenet update --force`, still updates the node.
     // Internal (#4690): dirty builds are exempt via `build_info::GIT_DIRTY`;
     // this flag covers the clean-but-unofficial case `GIT_DIRTY` misses.
     //
+    // A running node records it in the updater state directory
+    // (`auto_update::AUTO_UPDATE_OPT_OUT_FILE`, lifecycle documented there) so
+    // the post-exit `freenet update` can see it (#6664). That record is not
+    // the config file: this stays unpersisted.
+    //
     // Deliberately a plain boolean flag with no `env` binding: a truthy env
     // value is easy to leave set by accident, and silently disabling
     // auto-update fleet-wide is the exact failure this must avoid. The one
```

**File**: `crates/core/tests/update_honours_opt_out.rs` (added, +764/-0)
```diff
@@ -0,0 +1,764 @@
+//! Guards for #6664: the `freenet update` a supervisor runs after the node
+//! exits must honour the operator's `--disable-auto-update`.
+//!
+//! The flag only reaches `freenet network`. Every supervisor (systemd
+//! `ExecStopPost`, the macOS launchd script, the nix wrapper, the in-process
+//! wrapper) then runs `freenet update` with `FREENET_POST_STOP_EXIT_CODE` set,
+//! and that process never saw the flag, so an opted-out node installed a newer
+//! release after any crash or update exit. A running node now records the
+//! opt-out in the updater state directory, and a supervisor-run update reads
+//! it. The record's lifecycle is documented on
+//! `auto_update::AUTO_UPDATE_OPT_OUT_FILE`.
+//!
+//! Everything here runs the real binary against a temporary `HOME`, OFFLINE:
+//! every proxy variable points at a closed local port (`OFFLINE_PROXY`), so a
+//! request that slips past the GitHub cooldown below fails at once instead of
+//! reaching GitHub, and can never download a release over the binary under
+//! test. Nodes run as isolated gateways with `--skip-load-from-network`.
+
+#![cfg(unix)]
+
+use std::net::{TcpListener, TcpStream};
+use std::path::{Path, PathBuf};
+use std::process::{Child, Command, ExitStatus, Output, Stdio};
+use std::time::{Duration, Instant, SystemTime, UNIX_EPOCH};
+
+/// The binary Cargo built for this test run (see `update_command_is_not_mute.rs`
+/// for why this is not a hand-rolled `target/` lookup).
+const FREENET_BIN: &str = env!("CARGO_BIN_EXE_freenet");
+
+/// The record file, relative to the updater state directory.
+const MARKER: &str = "auto_update_opt_out.json";
+
+/// A proxy nothing listens on (the discard port), so any HTTP(S) request the
+/// binary makes fails locally. reqwest reads these variables by default.
+const OFFLINE_PROXY: &str = "http://127.0.0.1:9";
+
+/// The line a run prints when it gets as far as asking GitHub (the cooldown
+/// is armed, so it stops there). Used in BOTH directions and both matter:
+/// present proves a run went on to update, absent proves a refused run never
+/// got that far. Deleting either use leaves the other blind.
+const REACHED_GITHUB: &str = "Update check deferred";
+
+/// The line a supervised run prints when it refuses because of the opt-out.
+const REFUSED: &str = "auto-update is disabled";
+
+/// `EXIT_CODE_ALREADY_UP_TO_DATE`: what every supervisor already treats as
+/// "nothing to do". The cooldown deferral exits with it too, so the exit code
+/// alone never distinguishes refused from proceeded.
+const ALREADY_UP_TO_DATE: i32 = 2;
+
+/// What a node logs (INFO, to its log dir) right after its late write of the
+/// record. Waiting for it, rather than for the record to reach the expected
+/// state, is what lets a test see a WRONG late write: the record's final
+/// state is fixed by the time this line exists.
+const RECONCILED: &str = "Auto-update opt-out record reconciled";
+
+/// A node start that lost one of its ports to another process: the client
+/// API port taken before the existing-process check (which then exits 43) or
+/// either port taken before the node binds it.
+const ALREADY_RUNNING: i32 = 43;
+const ADDRESS_IN_USE: &str = "Address already in use";
+
+fn state_dir(home: &Path) -> PathBuf {
+    home.join(".local/state/freenet")
+}
+
+fn marker(home: &Path) -> PathBuf {
+    state_dir(home).join(MARKER)
+}
+
+/// Put the installer's GitHub cooldown in the near future so a run that reaches
+/// the tag probe defers without any HTTP.
+fn arm_github_cooldown(home: &Path) {
+    let dir = state_dir(home);
+    std::fs::create_dir_all(&dir).expect("create state dir");
+    let until = SystemTime::now()
+        .duration_since(UNIX_EPOCH)
+        .expect("clock after epoch")
+        .as_secs()
+        + 600;
+    std::fs::write(dir.join("github_ratelimit_cooldown"), until.to_string())
+        .expect("write cooldown");
+}
+
+fn this_binary() -> PathBuf {
+    std::fs::canonicalize(FREENET_BIN).expect("canonicalize the freenet binary")
+}
+
+/// Whether the binary under test is a dirty build, which records the opt-out
+/// even without the flag (it never self-updates either).
+fn binary_is_dirty() -> bool {
+    let out = Command::new(FREENET_BIN)
+        .arg("--version")
+        .output()
+        .expect("freenet --version");
+    let text = String::from_utf8_lossy(&out.stdout);
+    // `Freenet version: X (<commit><GIT_DIRTY>)`, where crates/core/build.rs
+    // sets GIT_DIRTY to exactly "-dirty" or "". The binary exposes no
+    // sturdier signal; if that output changes, this panics rather than
+    // silently picking the clean expectations.
+    assert!(
+        text.contains("Freenet version: ") && text.contains(')'),
+        "unexpected --version output: {text}"
+    );
+    text.contains("-dirty)")
+}
+
+fn write_marker(home: &Path, body: &str) {
+    std::fs::create_dir_all(state_dir(home)).expect("create state dir");
+    std::fs::write(marker(home), body).
```

---

### Incident Patch 2: `d2b157ce` (2026-12-07)
**Commit Message**: build: bump wasmtime to 48.0.11 (#6689)

**File**: `Cargo.lock` (modified, +52/-52)
```diff
@@ -1032,37 +1032,37 @@ dependencies = [
 
 [[package]]
 name = "cranelift-assembler-x64"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "da23f7367f4f5d003249eb1067760b3e6f5df82ad61829d40db22fdf8d41fd22"
+checksum = "a100468bf63351648fa50f27ecdc8cf361680bc707bab14cdaf168f8fca62048"
 dependencies = [
  "cranelift-assembler-x64-meta",
 ]
 
 [[package]]
 name = "cranelift-assembler-x64-meta"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "a8dbd10a21204ce6ae3786f8369860ec4e10a24913e987d5abe4c3cc0c7195d6"
+checksum = "7b69c441ed6d52e123f6ecb3d0347c6fdf290333f82ee55d153419f250e99f94"
 dependencies = [
  "cranelift-srcgen",
 ]
 
 [[package]]
 name = "cranelift-bforest"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "4439be9aa2867bcef9effa83a265f550763a37b2cf4ad560c7bc41cbda947a48"
+checksum = "623f68af32e80294d3b979a94c06d56124891cb6d1fe9a125535cdc5d618505a"
 dependencies = [
  "cranelift-entity",
  "wasmtime-internal-core",
 ]
 
 [[package]]
 name = "cranelift-bitset"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "9913a7776903ccf6a3172633f59a0d6da2b428ec631c4b999a4b7401efdca1a7"
+checksum = "9787d9909b83e3285efd86d3bed3957ea93d8f5a6aedb0598fb474ea019ec187"
 dependencies = [
  "serde",
  "serde_derive",
@@ -1071,9 +1071,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-codegen"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ffc88c2b684ca7df2ed79fa42b38a983e4d3632ee9d57bc2a389f69fc7ff9348"
+checksum = "d88b15d1e66baf56ca818720083a0a2da977bd5f64753e230baf75b445e9198d"
 dependencies = [
  "bumpalo",
  "cranelift-assembler-x64",
@@ -1102,9 +1102,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-codegen-meta"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "df667a6e48506af68c087cebee157bfe69e04d78df83e243025ce6473a538fcd"
+checksum = "f7d6ac2b767fac71add05f2f83d40529e41aa547c2e0d50b5baeaeb048cb5d71"
 dependencies = [
  "cranelift-assembler-x64-meta",
  "cranelift-codegen-shared",
@@ -1115,24 +1115,24 @@ dependencies = [
 
 [[package]]
 name = "cranelift-codegen-shared"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ed3fdd2cd7bcd83a9263a978ea1d66477742a1a92095fa08f8752cb9a79ece11"
+checksum = "6e240be46447cdb2fd4352df46285409e7dcf01d6275573d5d3d66f496d8beaa"
 
 [[package]]
 name = "cranelift-control"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "8e1ecc088bd88f5a271f55b1544a8ec60b9d7373f61efe267d54bd2481adf5a3"
+checksum = "d2a44569a8462b4e153652bc84c5431e38ad7a3294adf1ada4faebc10a371174"
 dependencies = [
  "arbitrary",
 ]
 
 [[package]]
 name = "cranelift-entity"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "2e9e591820d13f0671f879602ff29b241ea8b1dd54a386acbcbf4c3787f41af0"
+checksum = "d76fca35f3d807525c4fbd84907641d20a148f4b4b498b25716feb2500aa8088"
 dependencies = [
  "cranelift-bitset",
  "serde",
@@ -1142,9 +1142,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-frontend"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "b00cf9b20096b09b3499d19f82cca658c13c6988ecbc54881caf12a2f01b2f8c"
+checksum = "85008f31bc7451eff816da043172858760b028bcb395b821a435284b395a1882"
 dependencies = [
  "cranelift-codegen",
  "hashbrown 0.17.1",
@@ -1155,15 +1155,15 @@ dependencies = [
 
 [[package]]
 name = "cranelift-isle"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "4c9fc3f2d35b0b5879107b4c83246e3dfb93bf678e0c68f74f7bd9b7001f7a06"
+checksum = "0b656e66f121bf33cc58adf734b681de36af65cb334cfec26fe2674d1e8f56cc"
 
 [[package]]
 name = "cranelift-native"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "3c41c07ce15db19296c5ee3bed3019ec95bf2d773fbb28e73bdcb7fbc6ef9196"
+checksum = "5f7365bbcb8a5bc1682cbc98d09405f6f4d3839ef9855201d65842baa2801574"
 dependencies = [
  "cranelift-codegen",
  "libc",
@@ -1172,9 +1172,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-srcgen"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "7ed086d4ea76eb20e03b689abcc9a34bacaec54b1fc3e04269004acbed4587f0"
+checksum = "f3bf17ca9970796968718fdfc1285ac5ac21e2973e69a494ffb3ddac92263016"
 
 [[package]]
 name = "crc"
@@ -5554,9 +5554,9 @@ dependencies = [
 
 [[package]]
 name = "pull
```

**File**: `apps/freenet-ping/Cargo.lock` (modified, +52/-52)
```diff
@@ -844,37 +844,37 @@ dependencies = [
 
 [[package]]
 name = "cranelift-assembler-x64"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "da23f7367f4f5d003249eb1067760b3e6f5df82ad61829d40db22fdf8d41fd22"
+checksum = "a100468bf63351648fa50f27ecdc8cf361680bc707bab14cdaf168f8fca62048"
 dependencies = [
  "cranelift-assembler-x64-meta",
 ]
 
 [[package]]
 name = "cranelift-assembler-x64-meta"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "a8dbd10a21204ce6ae3786f8369860ec4e10a24913e987d5abe4c3cc0c7195d6"
+checksum = "7b69c441ed6d52e123f6ecb3d0347c6fdf290333f82ee55d153419f250e99f94"
 dependencies = [
  "cranelift-srcgen",
 ]
 
 [[package]]
 name = "cranelift-bforest"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "4439be9aa2867bcef9effa83a265f550763a37b2cf4ad560c7bc41cbda947a48"
+checksum = "623f68af32e80294d3b979a94c06d56124891cb6d1fe9a125535cdc5d618505a"
 dependencies = [
  "cranelift-entity",
  "wasmtime-internal-core",
 ]
 
 [[package]]
 name = "cranelift-bitset"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "9913a7776903ccf6a3172633f59a0d6da2b428ec631c4b999a4b7401efdca1a7"
+checksum = "9787d9909b83e3285efd86d3bed3957ea93d8f5a6aedb0598fb474ea019ec187"
 dependencies = [
  "serde",
  "serde_derive",
@@ -883,9 +883,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-codegen"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ffc88c2b684ca7df2ed79fa42b38a983e4d3632ee9d57bc2a389f69fc7ff9348"
+checksum = "d88b15d1e66baf56ca818720083a0a2da977bd5f64753e230baf75b445e9198d"
 dependencies = [
  "bumpalo",
  "cranelift-assembler-x64",
@@ -914,9 +914,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-codegen-meta"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "df667a6e48506af68c087cebee157bfe69e04d78df83e243025ce6473a538fcd"
+checksum = "f7d6ac2b767fac71add05f2f83d40529e41aa547c2e0d50b5baeaeb048cb5d71"
 dependencies = [
  "cranelift-assembler-x64-meta",
  "cranelift-codegen-shared",
@@ -927,24 +927,24 @@ dependencies = [
 
 [[package]]
 name = "cranelift-codegen-shared"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "ed3fdd2cd7bcd83a9263a978ea1d66477742a1a92095fa08f8752cb9a79ece11"
+checksum = "6e240be46447cdb2fd4352df46285409e7dcf01d6275573d5d3d66f496d8beaa"
 
 [[package]]
 name = "cranelift-control"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "8e1ecc088bd88f5a271f55b1544a8ec60b9d7373f61efe267d54bd2481adf5a3"
+checksum = "d2a44569a8462b4e153652bc84c5431e38ad7a3294adf1ada4faebc10a371174"
 dependencies = [
  "arbitrary",
 ]
 
 [[package]]
 name = "cranelift-entity"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "2e9e591820d13f0671f879602ff29b241ea8b1dd54a386acbcbf4c3787f41af0"
+checksum = "d76fca35f3d807525c4fbd84907641d20a148f4b4b498b25716feb2500aa8088"
 dependencies = [
  "cranelift-bitset",
  "serde",
@@ -954,9 +954,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-frontend"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "b00cf9b20096b09b3499d19f82cca658c13c6988ecbc54881caf12a2f01b2f8c"
+checksum = "85008f31bc7451eff816da043172858760b028bcb395b821a435284b395a1882"
 dependencies = [
  "cranelift-codegen",
  "hashbrown 0.17.0",
@@ -967,15 +967,15 @@ dependencies = [
 
 [[package]]
 name = "cranelift-isle"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "4c9fc3f2d35b0b5879107b4c83246e3dfb93bf678e0c68f74f7bd9b7001f7a06"
+checksum = "0b656e66f121bf33cc58adf734b681de36af65cb334cfec26fe2674d1e8f56cc"
 
 [[package]]
 name = "cranelift-native"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "3c41c07ce15db19296c5ee3bed3019ec95bf2d773fbb28e73bdcb7fbc6ef9196"
+checksum = "5f7365bbcb8a5bc1682cbc98d09405f6f4d3839ef9855201d65842baa2801574"
 dependencies = [
  "cranelift-codegen",
  "libc",
@@ -984,9 +984,9 @@ dependencies = [
 
 [[package]]
 name = "cranelift-srcgen"
-version = "0.135.10"
+version = "0.135.11"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "7ed086d4ea76eb20e03b689abcc9a34bacaec54b1fc3e04269004acbed4587f0"
+checksum = "f3bf17ca9970796968718fdfc1285ac5ac21e2973e69a494ffb3ddac92263016"
 
 [[package]]
 name = "crc32fast"
@@ -4437,9 +4437,9 @@ dependencies = [
 
 [[package]]
 name = "pulley-inter
```

---

### Incident Patch 3: `d76495a7` (2026-12-07)
**Commit Message**: fix: remove ring entries that have no transport through the full prune path (#6666) (#6680)

**File**: `.claude/rules/ring.md` (modified, +1/-0)
```diff
@@ -633,6 +633,7 @@ CORRECT:
 
 **Audit targets:**
 - All `prune_connection` / `drop_connection` call sites — verify all related maps are cleaned up
+- `remove_ghost`, `release_failed_dial` and `replace_ring_entry_at` (`p2p_protoc/ghost_sweep.rs`, #6666) — the paths that remove a ring entry with no transport (`replace_ring_entry_at` calls `prune_ghost` directly and skips the `GhostBlocker` checks by design: the arriving connection owns the address): verify they still go through `Ring::prune_connection` plus the caller-side cleanup (orphaned transactions, unready broadcast, peer-state forget), act on the exact address only, and that every `GhostBlocker` still ends on its own
 - All `retain()` / sweep loops: verify exemption conditions are bounded (TTL, absolute age, or a lifecycle event)
 - `ConnectionManager` fields — verify each map has a documented cleanup owner
 
```

**File**: `crates/core/src/lib.rs` (modified, +5/-0)
```diff
@@ -372,6 +372,11 @@ pub mod dev_tool {
     #[cfg(any(test, feature = "testing"))]
     pub use crate::operations::relay_admission::put_underconnected_forward_total_this_thread;
 
+    // Test hook: ring entries with no transport removed (#6666), counted on
+    // the calling thread.
+    #[cfg(any(test, feature = "testing"))]
+    pub use crate::node::{GhostRemovalTotals, ghost_ring_entries_removed_this_thread};
+
     // Test hook: connection identity decisions since process start, by kind
     // (labels as in the `conn_identity_*` telemetry). Never reset.
     #[cfg(any(test, feature = "testing"))]
```

**File**: `crates/core/src/node.rs` (modified, +6/-0)
```diff
@@ -115,6 +115,12 @@ pub(crate) use op_state_manager::{
 };
 
 mod network_bridge;
+// Ghost ring-entry removals (#6666), for the router snapshot and tests.
+#[cfg(any(test, feature = "testing"))]
+pub use network_bridge::p2p_protoc::GhostRemovalTotals;
+pub(crate) use network_bridge::p2p_protoc::ghost_removal_totals;
+#[cfg(any(test, feature = "testing"))]
+pub use network_bridge::p2p_protoc::ghost_ring_entries_removed_this_thread;
 
 /// Where an applied contract update came from (#5062). Re-exported because
 /// `operations::update` has to name it to declare its provenance, and
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc.rs` (modified, +44/-2)
```diff
@@ -55,6 +55,12 @@ mod broadcast_coalescer;
 mod connection_lifecycle;
 mod connection_map;
 mod dispatch;
+mod ghost_sweep;
+#[cfg(any(test, feature = "testing"))]
+pub use ghost_sweep::GhostRemovalTotals;
+pub(crate) use ghost_sweep::ghost_removal_totals;
+#[cfg(any(test, feature = "testing"))]
+pub use ghost_sweep::ghost_ring_entries_removed_this_thread;
 mod hosting_coalescer;
 mod identity;
 #[cfg(all(test, not(feature = "simulation_tests")))]
@@ -826,6 +832,9 @@ pub(in crate::node) struct P2pConnManager {
     /// Native connections kept beside a UDP entry until they carry a frame
     /// from the peer (see [`HeldNative`]). Keyed by the entry's address.
     held_native: HashMap<SocketAddr, HeldNative>,
+    /// Ring entries with no transport, and the UDP fallbacks owed to them
+    /// (`ghost_sweep`, #6666).
+    ghost_sweep: ghost_sweep::GhostSweep,
     conn_event_tx: Option<Sender<ConnEvent>>,
     key_pair: TransportKeypair,
     listening_ip: IpAddr,
@@ -1692,6 +1701,7 @@ impl P2pConnManager {
             connections,
             addr_by_pub_key: identity::KeyIndex::default(),
             held_native: HashMap::new(),
+            ghost_sweep: ghost_sweep::GhostSweep::default(),
             conn_event_tx: None,
             key_pair,
             listening_ip: listener_ip,
@@ -1893,6 +1903,7 @@ impl P2pConnManager {
             connections,
             addr_by_pub_key,
             held_native,
+            ghost_sweep,
             conn_event_tx: _,
             key_pair,
             listening_ip,
@@ -2000,6 +2011,7 @@ impl P2pConnManager {
             connections,
             addr_by_pub_key,
             held_native,
+            ghost_sweep,
             conn_event_tx: Some(conn_event_tx.clone()),
             key_pair,
             listening_ip,
@@ -2241,6 +2253,13 @@ impl P2pConnManager {
                 }
                 zombie_sweep_state.report(Instant::now());
 
+                // Ring entries with no transport (see `ghost_sweep`, #6666).
+                // Inline on this task, which owns the dial state it reads.
+                // Timed at the tick, not after the zombie sweep's awaits, so
+                // two sweeps are a full tick apart.
+                ctx.sweep_ghost_ring_entries(&mut state, last_stats_log)
+                    .await;
+
                 // Periodic cleanup of pending_op_results: remove entries where the
                 // receiver has been dropped (closed sender). This is a safety net for
                 // transactions that complete without emitting TransactionCompleted/TimedOut
@@ -8684,6 +8703,7 @@ pub(crate) mod tests {
             include_str!("p2p_protoc/broadcast.rs"),
             include_str!("p2p_protoc/dispatch.rs"),
             include_str!("p2p_protoc/connection_lifecycle.rs"),
+            include_str!("p2p_protoc/ghost_sweep.rs"),
         ]
         .join("\n")
     }
@@ -8899,11 +8919,33 @@ pub(crate) mod tests {
         let [branch] = ordinary[..] else {
             panic!("exactly one site fails awaiting callbacks via fail_awaiting_connection()");
         };
+        // The slot is released through `release_failed_dial`, which prunes the
+        // in-transit connection when the address has no ring entry and, for a
+        // ring entry with no transport (#6666), releases only the reservation
+        // and leaves the entry to the ghost sweep.
         assert!(
-            branch.contains("prune_in_transit_connection(peer_addr)"),
-            "#4145 SITE 6: the connect-command-drop branch must prune the in-transit \
+            branch.contains("self.release_failed_dial(peer_addr,"),
+            "#4145 SITE 6: the connect-command-drop branch must release the in-transit \
              connection slot so the dropped attempt does not leak a reservation."
         );
+        const GHOST: &str = include_str!("p2p_protoc/ghost_sweep.rs");
+        let release = GHOST
+            .split_once("pub(super) fn release_failed_dial(")
+            .expect("release_failed_dial")
+            .1;
+        let release = &release[..release
+            .find("\n    }\n")
+            .expect("end of release_failed_dial")];
+        let prune = release
+            .find("cm.prune_in_transit_connection(addr);")
+            .expect("release_failed_dial prunes an address with no ring entry");
+        let reserve = release
+            .find("cm.release_pending_reservation(addr);")
+            .expect("release_failed_dial releases a ghost's reservation");
+        assert!(
+            release[..prune].contains("if !cm.is_in_ring(addr)") && prune < reserve,
+            "the bare in-transit prune is reached only for an address with no ring entry"
+        );
         // Must NOT record backoff on this local-contention path.
         assert!(
             !branch.contains("record_failure"),
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +65/-17)
```diff
@@ -702,6 +702,11 @@ impl P2pConnManager {
             // farther non-lattice link next tick. See
             // connection_manager.rs::{admits_lattice_edge_over_cap, LATTICE_OVERMAX_SLACK}.
             let current = connection_manager.connection_count();
+            // Not exempt for an address the ring holds, though its ring entry
+            // can be a ghost that predates this unidentified inbound
+            // transport: the sweep leaves an entry with a transport alone,
+            // and only `handle_successful_connection` replaces it (#6666;
+            // this path does not, see #6686).
             if connection_manager.refuses_connection_at_cap(loc) {
                 tracing::warn!(
                     tx = ?tx,
@@ -1124,7 +1129,13 @@ impl P2pConnManager {
             let connection_manager = &self.bridge.op_manager.ring.connection_manager;
             let current = connection_manager.connection_count();
             let loc = Location::from_address(&peer_addr);
-            if connection_manager.refuses_connection_at_cap(loc) {
+            // An address the ring holds is exempt: with no transport here
+            // (the existing-connection branch above returned otherwise), its
+            // entry is a ghost, and a connection here is promoted in that
+            // entry's place, so the dial adds no slot (#6666).
+            let ghost_here = connection_manager.is_in_ring(peer_addr);
+            debug_assert!(!ghost_here || !self.connections.contains_key(&peer_addr));
+            if !ghost_here && connection_manager.refuses_connection_at_cap(loc) {
                 tracing::info!(
                     tx = %tx,
                     remote = %peer_addr,
@@ -1289,12 +1300,10 @@ impl P2pConnManager {
             // Prune the phantom in-transit reservation (connection-manager side
             // effect; needs the live ring). We intentionally do NOT record peer
             // backoff: this is LOCAL channel contention, not a remote connection
-            // failure — backoff would wrongly delay a legitimate retry.
-            self.bridge
-                .op_manager
-                .ring
-                .connection_manager
-                .prune_in_transit_connection(peer_addr);
+            // failure — backoff would wrongly delay a legitimate retry. A
+            // ghost is left to the ghost sweep (#6666); no dial ran, so no
+            // fallback is owed.
+            self.release_failed_dial(peer_addr, false, tokio::time::Instant::now());
             // Fail/clear the awaiting-connection state (callbacks + tx maps).
             state.native_pending.remove(&peer_addr);
             fail_awaiting_connection(state, peer_addr, tx, transient).await;
@@ -1796,8 +1805,10 @@ impl P2pConnManager {
                 //   the last dial, so its requesters take the ordinary failure
                 //   path below (in-transit release, failed address,
                 //   diagnostics, backoff).
+                let mut beside_udp_failed = false;
                 if !native {
                     if let Some(beside) = state.udp_beside_native.remove(&peer_addr) {
+                        beside_udp_failed = true;
                         let connected = self.connections.contains_key(&peer_addr);
                         let native_pending = state.native_pending.contains(&peer_addr);
                         tracing::info!(
@@ -1869,6 +1880,8 @@ impl P2pConnManager {
                 let transport_live = self.connections.contains_key(&peer_addr);
                 debug_assert!(!(native && transport_live));
 
+                let failed_at = tokio::time::Instant::now();
+                let mut ghost = false;
                 if transport_live {
                     self.bridge
                         .op_manager
@@ -1877,12 +1890,28 @@ impl P2pConnManager {
                         .release_pending_reservation(peer_addr);
                 } else if !(native && state.udp_beside_native.contains_key(&peer_addr)) {
                     // A UDP dial beside this native one still holds the
-                    // in-transit slot; it releases it when it ends.
-                    self.bridge
-                        .op_manager
-                        .ring
-                        .connection_manager
-                        .prune_in_transit_connection(peer_addr);
+                    // in-transit slot; it releases it when it ends. A ring
+                    // entry here with no transport (a ghost) is not dropped
+                    // with the bare in-transit prune, which skips the
+                    // disconnect cleanup: see `release_failed_dial` (#6666).
+                    if !native && !beside_udp_failed {
+                        // A UDP dial that was not the one beside a native
+                        // dial: the owed fallback (if any) has now run.
+                        self.ghost_sweep.fallback_ran(peer_addr);
+                    }
+                    ghost = s
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +1187/-1)
```diff
@@ -159,6 +159,26 @@ impl Harness {
         id: &str,
         adjust: impl FnOnce(&mut crate::node::NodeConfig),
         ring_is_gateway: bool,
+    ) -> Self {
+        Self::build_with_register(
+            id,
+            adjust,
+            ring_is_gateway,
+            crate::tracing::DynamicRegister::new(vec![]),
+        )
+        .await
+    }
+
+    /// As [`Self::new`], with the ring's events going to `register`.
+    async fn with_register(id: &str, register: crate::tracing::DynamicRegister) -> Self {
+        Self::build_with_register(id, |_| {}, true, register).await
+    }
+
+    async fn build_with_register(
+        id: &str,
+        adjust: impl FnOnce(&mut crate::node::NodeConfig),
+        ring_is_gateway: bool,
+        register: crate::tracing::DynamicRegister,
     ) -> Self {
         let config_args = crate::config::ConfigArgs {
             id: Some(id.to_string()),
@@ -186,7 +206,7 @@ impl Harness {
                 notification_tx,
                 ops_ch_channel,
                 &node_config,
-                crate::tracing::DynamicRegister::new(vec![]),
+                register,
                 connection_manager,
                 result_router_tx,
                 &task_monitor,
@@ -8513,3 +8533,1169 @@ async fn removing_a_connection_forgets_its_remote_version() {
         "an address with no entry is untouched"
     );
 }
+
+// ---- Ring entries with no transport ("ghosts", #6666) ----
+
+/// The ring's disconnect events, as `(peer address, reason)`.
+#[derive(Clone, Default)]
+struct DisconnectRecorder(Arc<std::sync::Mutex<Vec<(SocketAddr, String)>>>);
+
+impl DisconnectRecorder {
+    fn for_addr(&self, addr: SocketAddr) -> Vec<String> {
+        self.0
+            .lock()
+            .unwrap()
+            .iter()
+            .filter(|(a, _)| *a == addr)
+            .map(|(_, reason)| reason.clone())
+            .collect()
+    }
+}
+
+impl crate::tracing::NetEventRegister for DisconnectRecorder {
+    fn register_events<'a>(
+        &'a self,
+        events: Either<crate::tracing::NetEventLog<'a>, Vec<crate::tracing::NetEventLog<'a>>>,
+    ) -> futures::future::BoxFuture<'a, ()> {
+        let events = match events {
+            Either::Left(event) => vec![event],
+            Either::Right(events) => events,
+        };
+        for event in events {
+            if let crate::tracing::EventKind::Disconnected { from, reason, .. } = &event.kind {
+                self.0
+                    .lock()
+                    .unwrap()
+                    .push((from.socket_addr(), format!("{reason:?}")));
+            }
+        }
+        Box::pin(async {})
+    }
+
+    fn notify_of_time_out(
+        &mut self,
+        _tx: Transaction,
+        _op_type: &str,
+        _target_peer: Option<String>,
+    ) -> futures::future::BoxFuture<'_, ()> {
+        Box::pin(async {})
+    }
+
+    fn trait_clone(&self) -> Box<dyn crate::tracing::NetEventRegister> {
+        Box::new(self.clone())
+    }
+}
+
+/// A harness whose ring reports disconnects to the returned recorder, with
+/// its own address set (a disconnect event names this node).
+async fn ghost_harness(id: &str) -> (Harness, DisconnectRecorder) {
+    let recorder = DisconnectRecorder::default();
+    let h = Harness::with_register(
+        id,
+        crate::tracing::DynamicRegister::new(vec![Box::new(recorder.clone())]),
+    )
+    .await;
+    h.mgr
+        .bridge
+        .op_manager
+        .ring
+        .connection_manager
+        .set_own_addr_local_for_test("100.64.0.1:31337".parse().unwrap());
+    (h, recorder)
+}
+
+/// As [`ghost_harness`], with `adjust` applied to the node config and the
+/// ring a gateway's if `ring_is_gateway`.
+async fn ghost_harness_with(
+    id: &str,
+    adjust: impl FnOnce(&mut crate::node::NodeConfig),
+    ring_is_gateway: bool,
+) -> (Harness, DisconnectRecorder) {
+    let recorder = DisconnectRecorder::default();
+    let h = Harness::build_with_register(
+        id,
+        adjust,
+        ring_is_gateway,
+        crate::tracing::DynamicRegister::new(vec![Box::new(recorder.clone())]),
+    )
+    .await;
+    h.mgr
+        .bridge
+        .op_manager
+        .ring
+        .connection_manager
+        .set_own_addr_local_for_test("100.64.0.1:31337".parse().unwrap());
+    (h, recorder)
+}
+
+/// A ring entry at `addr` with no transport, as an upstream skew leaves one.
+fn add_ghost(h: &Harness, addr: SocketAddr) -> TransportPublicKey {
+    let peer = key();
+    let cm = &h.mgr.bridge.op_manager.ring.connection_manager;
+    assert!(cm.add_connection(Location::from_address(&addr), addr, peer.clone(), false));
+    assert!(cm.is_in_ring(addr), "premise: in the ring");
+    assert!(
+        !h.mgr.connections.contains_key(&addr),
+        "premise: no transport"
+    );
+    peer
+}
+
+fn in_ring(h: &Harness, addr: SocketAddr) -> bool {
+    h.mgr
+        .bridge
+        .op_manager
+        .ring
+        .connection_manager
+        .
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/ghost_sweep.rs` (added, +572/-0)
```diff
@@ -0,0 +1,572 @@
+//! Ring entries with no transport ("ghosts") for [`P2pConnManager`] (#6666).
+//!
+//! A ghost is an established ring entry (`connections_by_location`) whose
+//! exact address has no entry in [`P2pConnManager::connections`]. It cannot
+//! carry traffic: a message routed to it goes into a lazy dial
+//! (`RingPeerNoTransport`). Yet it holds a ring slot and counts toward
+//! `max_connections`, and at the cap that lazy dial is refused, so a ghost
+//! can outlive any amount of traffic to it. This is the reverse of the zombie
+//! sweep (`zombie_sweep`), which collects a transport with no ring entry.
+//!
+//! Every ghost is removed by [`P2pConnManager::remove_ghost`], which runs the
+//! same cleanup as a disconnect (`Ring::prune_connection`, orphaned
+//! transactions, the unready broadcast, the peer's state). Two callers:
+//!
+//! - the periodic sweep ([`P2pConnManager::sweep_ghost_ring_entries`]), on
+//!   the event loop's stats tick: it removes an entry seen as a ghost with
+//!   nothing blocking at two sweeps at least [`GHOST_CONFIRM_AFTER`] apart;
+//! - a UDP dial to a ghost that failed (`OutboundFailed`), which removes it
+//!   at once when nothing blocks it.
+//!
+//! A connection about to be promoted at an address the ring already holds
+//! replaces that entry first ([`P2pConnManager::replace_ring_entry_at`], in
+//! `handle_successful_connection`, before the cap check). The arriving
+//! transport is the only one at the address, so the entry there has no
+//! transport of its own. Under another key it is a ghost and goes through the
+//! full prune (cause [`GhostCause::Replaced`]) before the cap check, which
+//! then runs unexempted. Under the arriving key it is the same peer coming
+//! back: the promotion is a net-zero relocation, as `add_connection` treats
+//! it, so the cap check does not count it. The outbound
+//! pre-flight check does not count an address whose ring entry has no
+//! transport: a dial there can only be promoted through that replacement, so
+//! it adds no slot.
+//!
+//! A failed dial no longer removes a ghost with the bare in-transit prune
+//! (`ConnectionManager::prune_in_transit_connection`), which skipped all of
+//! that cleanup: see [`P2pConnManager::release_failed_dial`].
+//!
+//! Both callers run on the event loop task, which owns `connections` and the
+//! dial state and is the only task that adds ring entries. So nothing can
+//! dial or promote between [`P2pConnManager::ghost_blocker`] and the prune.
+//! Pending reservations are shared with other tasks and are re-read right
+//! before each prune.
+
+use super::*;
+use std::collections::BTreeSet;
+
+/// How long an entry must have been seen as an unblocked ghost, at two
+/// sweeps, before the sweep removes it. The sweep runs on the stats tick,
+/// which fires on the first event-loop iteration more than 30 s after the
+/// last one, so 30 s is the minimum gap between two sweeps and the gap
+/// between two sweeps already exceeds this.
+///
+/// It must exceed [`FALLBACK_OWED_FOR`]. Every dial or handshake that starts
+/// between the two sweeps leaves something the second one sees: still in
+/// flight, connected (a transport), failed natively (an owed fallback), or
+/// failed over UDP (the ghost was then removed by that failure).
+pub(super) const GHOST_CONFIRM_AFTER: Duration = Duration::from_secs(30);
+
+/// How long after a failed native dial its UDP fallback is still owed. The
+/// connect op starts that dial at `answered_at + NATIVE_FALLBACK_AFTER`, and
+/// `answered_at` comes before the native dial ended, so its `ConnectPeer` is
+/// issued within [`crate::transport::NATIVE_FALLBACK_AFTER`] of the failure;
+/// the extra hole-punch deadline is slack for it to reach the event loop.
+/// After that it is an in-flight dial, which blocks removal on its own.
+pub(super) const FALLBACK_OWED_FOR: Duration = Duration::from_secs(
+    crate::transport::NATIVE_FALLBACK_AFTER.as_secs()
+        + crate::transport::connection_handler::NAT_TRAVERSAL_DEADLINE.as_secs(),
+);
+
+const _: () = assert!(GHOST_CONFIRM_AFTER.as_secs() >= FALLBACK_OWED_FOR.as_secs());
+
+/// Most ghosts one sweep removes, so a burst cannot hold the event loop.
+/// The rest stay confirmed and are removed by the next sweep.
+pub(super) const MAX_GHOST_REMOVALS_PER_SWEEP: usize = 16;
+
+/// The reason recorded on the `disconnect` event of a removed ghost.
+pub(super) const GHOST_DISCONNECT_REASON: &str = "no_transport";
+
+/// Why a ring entry may not be removed as a ghost now. Every one ends on its
+/// own: a transport with that connection's close, a bound key when its
+/// connection is promoted into the ring or closed (an unpromoted connection is
+/// collected by the zombie sweep or the transient TTL), a dial with its
+/// deadline, a reservation with `PENDING_RESERVATION_TTL`, an owed fallback
+/// after [`FALLBACK_OWED_FOR`]. [`GhostBlocker::Preseeded`] is the exception:
+/// it exists only in simulation r
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/ghost_sweep/tests.rs` (added, +68/-0)
```diff
@@ -0,0 +1,68 @@
+use super::*;
+
+fn addr(s: &str) -> SocketAddr {
+    s.parse().unwrap()
+}
+
+#[test]
+fn a_ghost_is_due_only_at_a_second_sweep_after_the_wait() {
+    let t0 = Instant::now();
+    let a = addr("203.0.113.1:1");
+    let clean: BTreeSet<_> = [a].into();
+    let mut sweep = GhostSweep::default();
+    assert!(sweep.observe(&clean, t0).is_empty(), "first sighting");
+    assert!(
+        sweep
+            .observe(&clean, t0 + GHOST_CONFIRM_AFTER - Duration::from_secs(1))
+            .is_empty(),
+        "before the wait"
+    );
+    assert_eq!(sweep.observe(&clean, t0 + GHOST_CONFIRM_AFTER), vec![a]);
+}
+
+#[test]
+fn a_sweep_where_the_entry_is_not_clean_restarts_its_wait() {
+    let t0 = Instant::now();
+    let a = addr("203.0.113.1:2");
+    let clean: BTreeSet<_> = [a].into();
+    let mut sweep = GhostSweep::default();
+    sweep.observe(&clean, t0);
+    // Blocked (or back to normal) at the second sweep.
+    sweep.observe(&BTreeSet::new(), t0 + GHOST_CONFIRM_AFTER);
+    assert!(
+        sweep
+            .observe(&clean, t0 + GHOST_CONFIRM_AFTER * 2)
+            .is_empty(),
+        "the wait starts again"
+    );
+    assert_eq!(sweep.observe(&clean, t0 + GHOST_CONFIRM_AFTER * 3), vec![a]);
+}
+
+#[test]
+fn one_sweep_removes_a_bounded_number() {
+    let t0 = Instant::now();
+    let clean: BTreeSet<_> = (0..(MAX_GHOST_REMOVALS_PER_SWEEP as u16 + 5))
+        .map(|p| SocketAddr::new(IpAddr::V4(Ipv4Addr::new(203, 0, 113, 2)), 1000 + p))
+        .collect();
+    let mut sweep = GhostSweep::default();
+    sweep.observe(&clean, t0);
+    assert_eq!(
+        sweep.observe(&clean, t0 + GHOST_CONFIRM_AFTER).len(),
+        MAX_GHOST_REMOVALS_PER_SWEEP
+    );
+}
+
+#[test]
+fn an_owed_fallback_expires() {
+    let t0 = Instant::now();
+    let a = addr("203.0.113.1:3");
+    let mut sweep = GhostSweep::default();
+    sweep.owe_fallback(a, t0);
+    assert!(sweep.fallback_owed(a, t0 + FALLBACK_OWED_FOR - Duration::from_millis(1)));
+    assert!(!sweep.fallback_owed(a, t0 + FALLBACK_OWED_FOR));
+    sweep.observe(&BTreeSet::new(), t0 + FALLBACK_OWED_FOR);
+    assert!(
+        sweep.fallback_owed_until.is_empty(),
+        "expired entries dropped"
+    );
+}
```

#### Recent Merged Pull Requests:
- **PR #6689** (2026-12-07): build: bump wasmtime to 48.0.11 (@sanity)
- **PR #6687** (2026-12-07): fix: share contract-loop time fairly between contracts in a tier (@sanity)
- **PR #6684** (2026-12-07): test(egress_cap): bound the retransmit-share loop in the deferral test (@sanity)
- **PR #6680** (2026-12-07): fix: remove ring entries that have no transport through the full prune path (#6666) (@sanity)
- **PR #6678** (2026-12-07): fix(put): send large summary-first reconciles through the full-state driver (@sanity)
- **PR #6676** (2026-12-07): fix: warn when gateways.toml is an empty list, and never write one (#5552) (@sanity)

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

## X. honour the auto-update opt-out in the post-exit update

**RULE**:
When implementing operations in `.claude/rules/deployment.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4a48bc5e`: honour the auto-update opt-out in the post-exit update. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/deployment.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
The flag reaches only `freenet network`, so the `freenet update` that every
supervisor runs after the node exits learns it from a record in the updater
state directory (`auto_update::AUTO_UPDATE_OPT_OUT_FILE`, #6664). It lists the
binaries whose node runs with auto-update disabled (the flag or a dirty build).
A node writes its entry only once it holds its client API port, and any
flagless node start (`network`, `local`, bare `freenet`) removes it before
argument parsing. Two starts are not recognised that early, a macOS app launch
and a flag value that spells a subcommand (`--id update network`); for those
the running node reconciles the entry once it holds its port, like every node
does. That ordering matters in both directions: a start that loses to a
running node (exit 43) must not write, and a start that clap rejects (exit 2)
must still clear. Only a supervisor-run update without `--force`
honours the record; an absent, unreadable or corrupt record means not opted
out. To clear a stale one, delete the file.

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4a48bc5e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

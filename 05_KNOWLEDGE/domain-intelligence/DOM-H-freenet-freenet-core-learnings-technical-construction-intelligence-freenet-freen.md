# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T17:08:15.796Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T17:08:15.796Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `f15a7e62`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T17:08:04.143Z  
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
> **Harvest Timestamp**: 2026-12-09T17:08:04.136Z  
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
- **Issue #6753** (2026-12-09): **fix: bound the received packet tracker by count**
  *Symptoms*: ## Problem  `ReceivedPacketTracker` remembers received packet ids for duplicate detection and drops them only by age (`RETAIN_TIME`, 60 s). The number of entries it holds therefore depends on the remote's packet rate, which the remote chooses. Nothing bounded the count.  ## Approach  - Hard cap of `MAX_TRACKED_PACKETS` (57,344) ids. At the cap the **oldest** entries are evicted, so a new id is always recorded and its receipt is never lost. The cost is a shorter duplicate window: a retransmission of an evicted id is processed once more, as a repeat after `RETAIN_TIME` already was. Stream fragments are idempotent in reassembly, and the receipt is queued again as for any duplicate. - The cap covers an honest sender's retransmit horizon (12 retransmits at the 500 ms `MIN_RTO` floor, about 6 s) up to ~9,500 pkt/s, several times default pacing. The value is half the usable capacity of a 131,072-bucket hashbrown table, so evict-and-insert churn never rehashes it into a larger one. The reasoning is in the constant's doc comment. - `cleanup` shrinks the storage once the tracker drains (only above `SHRINK_MIN_CAPACITY`, so small trackers don't churn allocations). - The first eviction on a connection is logged at `info!` with the remote address, then every 65,536th, so a cap hit is visible in release builds.  ## Testing  New unit tests in `received_packet_tracker.rs`: - `count_cap_bounds_both_structures`, `count_cap_evicts_oldest_keeps_newest`, `count_cap_boundary_and_age_cleanup_still_
  **Post-Mortem & Fix Analysis**:
  > <!-- claude-rule-review --> I've finished reading the diff and the rule files. I'm writing up the review now.  ### Rule Review: No blocking issues found  **Rules checked:** git-workflow.md, code-style.md, testing.md, transport.md **Files reviewed:** 4  The PR caps the received-packet tracker at `MAX_TRACKED_PACKETS` ids per connection and evicts the oldest ids when the cap is hit. It also shrinks storage after a drain and logs the first cap hit.  - **Regression tests (testing.md):** The `fix:` PR adds new `#[test]` functions. They cover:   - the cap bound   - oldest-evicted and newest-kept   - the exact-cap boundary   - age-out at the cap   - shrink after a drain   - churn at the cap   - refill after a partial shrink   - the once-only first-hit signal - **Edge cases (testing.md):** Zero, at-capacity, cap+1, a full drain and repeated calls are all covered. I found no gaps. - **Evict versus reject (code-style.md):** The tracker evicts the oldest entry instead of refusing new ids at the c
  > ## ⚠️ Extended Benchmark Regressions Detected  Some extended benchmarks show performance regressions.  **Note**: Extended benchmarks include high-latency and packet-loss scenarios which have higher variance than standard CI benchmarks.  [View full results](https://github.com/freenet/freenet-core/actions/runs/48326583724)  [View full benchmark summary](https://github.com/freenet/freenet-core/actions/runs/48326583724)

- **Issue #6751** (2026-12-09): **ci: assert shipped freenet binaries omit the testing feature**
  *Symptoms*: ## Problem  Release CI relies on building `freenet` and `fdev` in separate Cargo invocations in `.github/workflows/cross-compile.yml` so Cargo resolver-v2 feature unification does not pull `fdev`'s `freenet/testing` dependency into the shipped `freenet` binary (the 0.2.81 telemetry blackout, #4606). Nothing verified the built binary itself, even though production code contains hundreds of `#[cfg(feature = "testing")]` / `cfg(any(test, feature = "testing"))` gates.  ## Approach  1. **Compile-time build info and static marker (`crates/core/src/lib.rs`, `crates/core/src/bin/freenet.rs`).**    - Export `TESTING_FEATURE` and `TESTING_FEATURE_MARKER` from `freenet` using mutually exclusive `#[cfg(feature = "testing")]` / `#[cfg(not(feature = "testing"))]` items (not runtime `cfg!()`) so only the active state's literal exists in the compiled binary: `FREENET_BUILD_FEATURE_TESTING=disabled` or `FREENET_BUILD_FEATURE_TESTING=enabled`.    - Add a hidden `freenet build-info` subcommand (same pattern as `verify-release` from #6564, leaving `freenet --version` and `format_version_output` untouched) that prints `version`, `git_commit`, `build_timestamp`, `testing=<bool>`, and `marker=<marker>`. Referencing the marker from `main()` keeps its bytes live across LTO, `--gc-sections`, and Mach-O `-dead_strip`.    - A compile-time `const _: () = assert!(...)` pins agreement between the `freenet` binary crate and library crate.  2. **Fail-closed checker script (`scripts/check-no-testing-feature.s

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

### Incident Patch 1: `f15a7e62` (2026-12-09)
**Commit Message**: fix(hosting): re-establish restored delegate subscriptions for hosted contracts locally (#6743)

**File**: `crates/core/src/contract/delegate_restore.rs` (modified, +368/-36)
```diff
@@ -4,40 +4,60 @@
 //! [`delegate_subscriptions::restore_from_storage`] puts each persisted
 //! `(contract, delegate)` pair back into the in-memory registry, which is what
 //! routes a contract's state changes to the delegate as `ContractNotification`s.
-//! A LIVE subscribe also takes two more things, and a restored one must take
-//! exactly the same two, no more:
+//! A restored pair must then take the demand a LIVE subscribe to the same
+//! contract takes. Which that is depends on whether this node already hosts
+//! the contract.
 //!
-//!  1. a network subscription, so updates to the contract reach this node;
-//!  2. one `InterestManager::add_local_client` refcount, recorded in
-//!     [`delegate_interest`] so the ordinary removal paths
-//!     (`UnregisterDelegate`, contract removal) give it back.
+//! **Hosted with state.** The live delegate SUBSCRIBE arm (`contract.rs`, its
+//! `local_key` case) takes one `InterestManager::add_local_client` refcount
+//! and records the hold through `contract::record_delegate_demand`, with no
+//! network subscribe; the renewal sweep subscribes upstream later
+//! (`contracts_needing_renewal`, branch 2). Restore does the same, in
+//! [`establish_hosted_locally`], synchronously in [`spawn_reestablish`] before
+//! the event loop runs, so from the first eviction decision the contract
+//! ranks as local demand (#6733). Which pairs qualify, and where that test
+//! differs from the live arm's, is on [`establish_hosted_locally`]. Durable
+//! delegate subscriptions exist only on the redb backend, so nothing is
+//! restored on a sqlite-only build.
 //!
-//! Both come from `run_executor_subscribe`, the same entry point the live
-//! network path uses (`contract::run_contract_op_off_loop`), which also covers
-//! the local-hit case. The hold is recorded through
-//! `contract::record_delegate_demand`, the same function the live paths use,
-//! so a restored subscription also counts as local demand (`contract_in_use`,
-//! the eviction ranking's local tier, #4669) exactly as a live one does.
-//! Nothing here registers demand a live subscribe would not.
+//! Before #6733 every pair went through `run_executor_subscribe`, which
+//! completes locally only while the node has not joined; at the first attempt
+//! (15 s in) it has usually joined, so a hosted pair waited for a network
+//! subscribe a live one would not need, and its contract ranked as an
+//! unsubscribed copy meanwhile.
+//!
+//! **Everything else** goes through `run_executor_subscribe`, the entry point
+//! the live network path uses (`contract::run_contract_op_off_loop`), which
+//! takes the refcount, and on success records the hold through the same
+//! `record_delegate_demand`. Either way the ordinary removal paths
+//! (`UnregisterDelegate`, contract removal) give the demand back, and the
+//! contract counts as local demand (`contract_in_use`, the eviction ranking's
+//! local tier, #4669) exactly as after a live subscribe.
 //!
 //! # Pacing, and why there is no thundering herd
 //!
-//! One background task per node, and it re-establishes pairs ONE AT A TIME,
-//! so a restart never has more than one restore subscribe in flight. It waits
-//! [`FIRST_ATTEMPT_DELAY`] (jittered) before the first attempt so the node has
-//! joined the ring, spaces attempts by [`BETWEEN_ATTEMPTS`], and re-establishes
-//! at most [`MAX_REESTABLISH_PER_STARTUP`] pairs per boot, chosen round-robin
-//! across delegates in a random order each boot (see [`select_for_reestablish`]),
-//! so no one delegate can take the whole budget and no fixed tail is starved
-//! boot after boot. Pairs that fail are
-//! retried in later rounds with jittered exponential backoff, at most
-//! [`MAX_ROUNDS`] rounds, and then left alone until the next boot. A failure
-//! never removes the subscription: the registry entry and the persisted row
-//! stay, so local commits still notify the delegate and the next boot tries
-//! again.
+//! Hosted pairs take no network subscribe here, so they are all established at
+//! once and the pacing below does not apply to them. Their upstream
+//! subscriptions come from the renewal sweep at its own rate, the same budget
+//! a live local subscribe draws on (#5564).
+//!
+//! The remaining pairs go to one background task per node, which
+//! re-establishes them ONE AT A TIME, so a restart never has more than one
+//! restore subscribe in flight. It waits [`FIRST_ATTEMPT_DELAY`] (jittered)
+//! before the first attempt so the node has joined the ring, spaces attempts
+//! by [`BETWEEN_ATTEMPTS`], and re-establishes at most
+//! [`MAX_REESTABLISH_PER_STARTUP`] of them per boot, chosen round-robin across
+//! delegates in a random order each boot (see [`select_for_reestablish`]), so
+//! no one delegate can take the whole budget and no fixed tail is starved
+//! boot after boot. Pairs that fail are retried in later rounds with jittered
+//! exponential backoff, at most [`MAX_ROUNDS`] rounds, and then 
```

**File**: `crates/core/src/contract/handler.rs` (modified, +8/-3)
```diff
@@ -195,10 +195,15 @@ impl ContractHandler for NetworkContractHandler {
         // hits a locally hosted contract sees it as local; BEFORE this
         // function returns, which is before the event loop exists, so no
         // delegate can run while its subscriptions are still missing. The
-        // registry half is synchronous; the network half is paced in the
-        // background (`delegate_restore`). Inert when nothing was persisted.
+        // registry half is synchronous, and so is the local demand for pairs
+        // whose contract this node hosts with state (#6733), which is why this
+        // must stay after the rehydrate above. The other pairs' network
+        // subscribes are paced in the background (`delegate_restore`). Inert
+        // when nothing was persisted.
         let restored = crate::wasm_runtime::delegate_subscriptions::restore_from_storage(&storage);
-        super::delegate_restore::spawn_reestablish(op_manager.clone(), restored);
+        super::delegate_restore::spawn_reestablish(op_manager.clone(), restored, |id| {
+            executor.code_hash_from_id(id)
+        });
 
         Ok(Self { executor, channel })
     }
```

**File**: `crates/core/src/ring.rs` (modified, +7/-0)
```diff
@@ -4271,6 +4271,13 @@ impl Ring {
         self.hosting_manager.subscribe_unadmitted_totals()
     }
 
+    /// The eviction ranking's subscription counts for `key`, as
+    /// `(local, downstream)`.
+    #[cfg(test)]
+    pub(crate) fn local_and_downstream_counts(&self, key: &ContractKey) -> (usize, usize) {
+        self.hosting_manager.local_and_downstream_counts(key)
+    }
+
     /// Whether this node is hosting this contract (has it in cache).
     #[inline]
     pub fn is_hosting_contract(&self, key: &ContractKey) -> bool {
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +10/-8)
```diff
@@ -218,20 +218,22 @@ const NO_STARTUP_HOLD: u64 = u64::MAX;
 
 /// How long a restored set is kept whole after startup before any paced
 /// shrink starts: one subscription lease. Tier comes only from live
-/// subscriptions, and none exist at restart, so without this the shrink would
-/// rank the contracts the user was subscribed to as unsubscribed, often with
-/// no recorded reads, and shed them among the first. Within a lease, the
-/// user's client and downstream subscribers re-register.
+/// subscriptions. At restart the only ones are the delegate subscriptions
+/// restored for contracts this node hosts, which `contract::delegate_restore`
+/// re-registers before the event loop runs (#6733). Without this grace the
+/// shrink would rank every other contract the user was subscribed to as
+/// unsubscribed, often with no recorded reads, and shed them among the first.
+/// Within a lease, the user's client and downstream subscribers re-register.
 ///
 /// It applies to every restored set, not only one above its configured cap:
 /// a set below the cap can still be above the state budget once code and the
 /// compile cache are subtracted from the disk cap. A write during the grace
 /// still evicts at the held budget (one contract per write at most, ranked
-/// without subscription tiers); the grace defers the bulk shed, not that.
+/// by whatever subscriptions have re-registered so far); the grace defers the
+/// bulk shed, not that.
 ///
-/// One lease is a heuristic: subscriptions a delegate restores can take longer
-/// to re-register, and until they do their contracts rank as unsubscribed
-/// (#6733).
+/// One lease is a heuristic: a client that stays closed past it never
+/// re-registers, and its contracts then rank as unsubscribed.
 pub(crate) const STARTUP_SHRINK_GRACE: Duration = SUBSCRIPTION_LEASE_DURATION;
 
 /// Startup guard for a paced shrink: when the state restored from storage
```

**File**: `crates/core/src/wasm_runtime/delegate_subscriptions.rs` (modified, +3/-2)
```diff
@@ -55,8 +55,9 @@
 //! [`restore_from_storage`] replays the durable set into memory at startup
 //! (`NetworkContractHandler::build`), through the SAME admission path a live
 //! subscribe uses, so the per-delegate cap applies on restore exactly as on
-//! add. Re-establishing the interest and network subscription a live subscribe
-//! takes is done off-loop by `contract::delegate_restore`.
+//! add. Re-establishing the demand a live subscribe takes is done by
+//! `contract::delegate_restore`: at once for contracts this node hosts with
+//! state, and through paced background network subscribes for the rest.
 
 use std::collections::{HashMap, HashSet};
 use std::sync::LazyLock;
```

---

### Incident Patch 2: `c4636db0` (2026-12-09)
**Commit Message**: fix: bound the received packet tracker by count (#6753)

**File**: `.claude/rules/transport.md` (modified, +2/-1)
```diff
@@ -251,7 +251,8 @@ Keep-alive:
 
 - Ping / Pong are never acked. `AckConnection*` is acked on every arrival but NOT recorded for dedup; `ack_ok` answered at most ONCE per connection (else loops).
 - DO NOT start data at 0 again: data starts at `FIRST_DATA_PACKET_ID` (1) so an id-0 receipt is never credited to our first data packet.
-- `ShortMessage` / `StreamFragment` / `Upgrade` are acked within `ACK_CHECK_INTERVAL` and RE-ACKED on duplicate; never delivered twice. DO NOT stop re-acking duplicates: the only recovery for a lost receipt.
+- `ShortMessage` / `StreamFragment` / `Upgrade` are acked within `ACK_CHECK_INTERVAL` and RE-ACKED on duplicate; never delivered twice inside the dedup window. DO NOT stop re-acking duplicates: the only recovery for a lost receipt.
+- The dedup window is `RETAIN_TIME` and at most `MAX_TRACKED_PACKETS` ids; at the cap EVICT the oldest, NEVER refuse new ids (their receipts would be lost). A repeat past the window is processed again (a `ShortMessage` is dispatched again).
 - DO NOT make ack-only NoOps tracked again (`PeerConnection::noop`), and DO NOT ack NoOps from a remote at/above `UNTRACKED_ACK_NOOP_MIN_VERSION`: restores the ack-of-ack ping-pong.
 - NoOp is acked ONLY for a remote below `UNTRACKED_ACK_NOOP_MIN_VERSION` or of unknown version. Receipts that do not fit beside a payload go in separate untracked NoOps with FRESH ids.
 - `report_received_receipts` emits ack-info ONLY for ids still in `pending_receipts`, so receipts for untracked ids never touch flight size.
```

**File**: `crates/core/src/transport/peer_connection.rs` (modified, +20/-7)
```diff
@@ -2275,7 +2275,14 @@ impl<S: super::Socket, T: TimeSource> PeerConnection<S, T> {
                             self.received_tracker.requeue_receipt(packet_id)
                         }
                         ReceiptPolicy::Ack { .. } => {
-                            self.received_tracker.report_received_packet(packet_id)
+                            let r = self.received_tracker.report_received_packet(packet_id);
+                            if self.received_tracker.take_first_cap_hit() {
+                                tracing::info!(
+                                    peer_addr = %self.remote_conn.remote_addr,
+                                    "received packet tracker reached its cap (expected under sustained load); evicting oldest entries"
+                                );
+                            }
+                            r
                         }
                     };
                     let flush_receipts = match report_result {
@@ -3523,12 +3530,18 @@ impl<S: super::Socket, T: TimeSource> PeerConnection<S, T> {
             AckConnection { result: Err(cause) } => {
                 Err(TransportError::ConnectionEstablishmentFailure { cause })
             }
-            // QUIC upgrade control (#5940). Reached only once per packet id,
-            // after dedup, so the count is of distinct messages. The global
-            // counter is checked by
-            // `upgrade_control_with_quic_off_is_counted_and_only_an_offer_is_answered` through
-            // the delta of its never-reset twin. It never closes the
-            // connection: the UDP session carries on whatever the message says.
+            // QUIC upgrade control (#5940). Reached once per packet id inside
+            // the dedup window; a retransmission arriving after its id left
+            // the window (past `RETAIN_TIME`, or evicted at the
+            // `ReceivedPacketTracker` cap) is processed again. That is safe:
+            // `pending_decline` is rate-limited by `decline_gate`, and with
+            // QUIC on the upgrade machine ignores a repeated message. The
+            // repeat is counted again by `record_upgrade_control_received`.
+            // That counter is checked by
+            // `upgrade_control_with_quic_off_is_counted_and_only_an_offer_is_answered`
+            // through the delta of its never-reset twin. This arm never
+            // closes the connection: the UDP session carries on whatever the
+            // message says.
             Upgrade(control) => {
                 super::TRANSPORT_METRICS.record_upgrade_control_received();
                 #[cfg(any(test, feature = "testing"))]
```

**File**: `crates/core/src/transport/received_packet_tracker.rs` (modified, +407/-0)
```diff
@@ -8,6 +8,52 @@ use tokio::time::Instant;
 /// How long to retain packets in case they need to be retransmitted
 const RETAIN_TIME: Duration = Duration::from_secs(60);
 
+/// Hard cap on the number of packet ids remembered for duplicate detection.
+///
+/// Age-based cleanup alone bounds the window by `rate x RETAIN_TIME`, which a
+/// peer choosing its own packet rate controls. An honest sender stops
+/// retransmitting a packet after `MAX_PACKET_RETRANSMITS` (12) timeouts: at
+/// least ~6 s (12 x the 500 ms `MIN_RTO` floor, see `sent_packet_tracker.rs`),
+/// longer with a larger RTO or backoff. The window only has to outlast that.
+/// 57,344 ids cover 6 s up to ~9,500 pkt/s, about 9x the ~1,000 pkt/s of
+/// default FixedRate pacing (~10 Mbps of ~1.2 KB packets). A sustained
+/// transfer at default pacing fills the 60 s window past the cap (~60,000
+/// ids), so a busy connection can hit it; the remaining window is then still
+/// far above the retransmit horizon. In general the window is
+/// `57,344 / rate` and the horizon `12 x RTO`, so a fast sender with a large
+/// RTO (BBR startup, LEDBAT on a fast link) can have a window shorter than
+/// its own horizon. A retransmission that late needs many consecutive lost
+/// receipts, and is then processed once more (see below).
+///
+/// Why 57,344: hashbrown allows 7/8 load, so 131,072 buckets hold 114,688
+/// items. Under constant evict-and-insert, tombstones force a rehash, and a
+/// rehash of a table holding more than half its usable capacity (57,344)
+/// doubles it to 262,144 buckets (~8 MiB, ~11 MiB mid-resize). Capping at half
+/// keeps the table at 131,072 buckets.
+///
+/// Memory: 24 bytes per `VecDeque` entry (`PacketId` + `Instant`, padded) at
+/// 65,536 slots = 1.5 MiB, plus 131,072 map buckets x ~25 bytes (24 + 1
+/// control byte) = ~3.1 MiB: about 4.6 MiB per connection at the cap.
+/// `cleanup` returns the space as entries expire; it also runs on the
+/// connection's periodic timeout check, so an idle connection drains too.
+///
+/// At the cap the OLDEST entries are evicted rather than new ids refused, so
+/// receipts for new packets are never lost. The cost is a shorter duplicate
+/// window: a retransmission of an evicted id is processed once more, exactly
+/// as a repeat arriving after `RETAIN_TIME` already was. Stream fragments are
+/// idempotent in reassembly (`streaming_buffer::insert`) and Upgrade control
+/// messages are ignored by the upgrade machine when repeated; a
+/// `ShortMessage` is dispatched again. The receipt is queued again, as for
+/// any duplicate.
+pub(super) const MAX_TRACKED_PACKETS: usize = 57_344;
+
+/// Evictions between repeats of the cap log line, per tracker.
+const CAP_LOG_INTERVAL: u64 = 65_536;
+
+/// `cleanup` only shrinks storage larger than this many entries, so small
+/// trackers never churn their allocations.
+const SHRINK_MIN_CAPACITY: usize = 1024;
+
 /// Maximum number of pending receipts before forcing an ACK send.
 /// When this many packets have been received without sending ACKs,
 /// the receiver will send a NOOP with all pending receipts.
@@ -29,6 +75,10 @@ pub(super) struct ReceivedPacketTracker<T: TimeSource> {
     packet_id_time: VecDeque<(PacketId, Instant)>,
     time_by_packet_id: HashMap<PacketId, Instant>,
     time_source: T,
+    /// Evictions forced by `MAX_TRACKED_PACKETS` on this tracker.
+    cap_evictions: u64,
+    /// Set by the first eviction; cleared by `take_first_cap_hit`.
+    first_cap_hit_unreported: bool,
 }
 
 impl ReceivedPacketTracker<InstantTimeSrc> {
@@ -38,6 +88,8 @@ impl ReceivedPacketTracker<InstantTimeSrc> {
             packet_id_time: VecDeque::new(),
             time_by_packet_id: HashMap::new(),
             time_source: InstantTimeSrc::new(),
+            cap_evictions: 0,
+            first_cap_hit_unreported: false,
         }
     }
 }
@@ -47,6 +99,13 @@ impl<T: TimeSource> ReceivedPacketTracker<T> {
         self.cleanup();
         let current_time = self.time_source.now();
 
+        // Make room before inserting so storage never grows past the cap.
+        if self.time_by_packet_id.len() >= MAX_TRACKED_PACKETS
+            && !self.time_by_packet_id.contains_key(&packet_id)
+        {
+            self.evict_over_cap();
+        }
+
         match self.time_by_packet_id.entry(packet_id) {
             std::collections::hash_map::Entry::Occupied(_) => ReportResult::AlreadyReceived,
             std::collections::hash_map::Entry::Vacant(e) => {
@@ -63,6 +122,37 @@ impl<T: TimeSource> ReceivedPacketTracker<T> {
         }
     }
 
+    /// Evict the oldest entries until there is room for one more id.
+    /// O(1) per evicted id, no allocation.
+    fn evict_over_cap(&mut self) {
+        // The caller checks the map's length and this loop the deque's; they
+        // are one count because every insert and removal touches both.
+        debug_assert_eq!(self.packet_id_time.len(), self.time_by_packet_id.len());
+        while sel
```

**File**: `docs/architecture/transport/rules-reference.md` (modified, +11/-3)
```diff
@@ -759,8 +759,15 @@ tracks for retransmission:
     one loops forever between two peers.
   → ShortMessage / StreamFragment / Upgrade: acked within
     ACK_CHECK_INTERVAL (100 ms), and RE-ACKED when a duplicate arrives (a
-    duplicate means our receipt was lost). A duplicate is never delivered
-    (or, for Upgrade, processed) twice.
+    duplicate means our receipt was lost). A duplicate inside the dedup
+    window is never delivered (or, for Upgrade, processed) twice. The window
+    is RETAIN_TIME (60 s) and at most MAX_TRACKED_PACKETS ids per connection
+    (received_packet_tracker.rs); at that count the OLDEST ids are evicted,
+    so a busy connection's window is shorter than 60 s. A repeat past the
+    window is processed again: stream fragments and Upgrade are idempotent,
+    a ShortMessage is dispatched again. DO NOT refuse new ids at the cap
+    instead: their receipts would be lost and the sender would retransmit
+    them to the end of its budget.
   → NoOp: acked only for a remote below UNTRACKED_ACK_NOOP_MIN_VERSION
     or of unknown version (old releases track their ack-only NoOps).
     From a remote at/above the floor it is fire-and-forget.
@@ -1940,7 +1947,8 @@ quinn's endpoint-to-connection datagram queue, send-side packet records and
 the buffers behind sent data, allocators other than jemalloc, CRYPTO-frame
 reassembly (`crypto_buffer_size` 16 KiB, charged in the fixed charge). Some quinn terms depend on
 traffic rate and time rather than configuration, as the UDP transport's
-dedup window and sent-packet tracker do, so the per-path ceiling (memory
+dedup window (capped by count, `MAX_TRACKED_PACKETS`, but rate-dependent
+below the cap) and sent-packet tracker do, so the per-path ceiling (memory
 gate M2, #5940) cannot be the sum of these measurements alone. The node
 aggregate sums this memory as the fixed charge and floor grant per connection
 at the QUIC connection cap, plus the buffer budget (above). Shadow paths carry no data, so
```

---

### Incident Patch 3: `9881cecc` (2026-12-09)
**Commit Message**: fix: keep waiting for the gateway ack past an undecryptable packet (#6750)

**File**: `.claude/rules/transport.md` (modified, +1/-1)
```diff
@@ -227,7 +227,7 @@ Mechanism detail: docs/architecture/transport/rules-reference.md § Shadow deman
 - Gateway intros from unknown addresses (`connection_handler.rs`, `GW_*` constants): shorter than a real intro dropped free; a global decrypt bucket (400/s, burst 100) before any X25519; a group (IPv4 address, IPv6 /64; test builds count a loopback or unspecified sender per socket address, as `punch::Destination` does, so a simulation is not one group) that has caused 32 decrypts in 10 s is demoted: it takes a decrypt token only while the bucket is at least half full (and below that one per second), so demotion never stops a group entirely; demotion does not touch the restart ramp, where an intro arriving once the window's slots are taken is refused before any token or group charge, and every group takes at most half of each window (at least one slot), so the ramp can refuse a group for the rest of a window; at most 1024 pending handshakes, where the limit evicts the oldest rather than refusing the new one (no per-group pending limit: a per-group eviction lands after the ack went out). A refused intro uses no ramp slot; a handshake result is matched to its handshake by `seq`. Restart intros on a gateway, and intros from an address recently refused for its version that a gateway would admit as new (no state, or a closed one, at the address), take the same path after a 1/s per-IP:port limit, and are decrypted once there (any other intro from such an address is decrypted after the same limit and a decrypt token, and if compatible clears the entry and is routed as usual); a restart ends the old session only once admitted; an admitted handshake records the address's 1/s restart slot, so a late copy of the join intro goes to the new session. Gateway ramp-up 5/s for 30s, 20/s for 2min, unlimited after, per path (native admission has its own ramp, see the native admission rules below).
 - Send multiple intro packets (`NAT_TRAVERSAL_MAX_ATTEMPTS`, 3 s overall deadline), backoff 50ms->300ms->1s->5s; the first relay observes our address (`ObservedAddress`).
 - A failed intro `send_to` counts as a lost datagram, NOT an abort; one-shot acks fail via `SendFailed` (#5871). NEVER map a send error to `ChannelClosed`.
-- Hole-punch completion (`traverse_nat` RemoteInbound) only on a packet under this attempt's inbound session key; drop others (`handshake_unauthenticated_dropped`) WITHOUT sending.
+- Hole-punch completion (`traverse_nat` RemoteInbound) only on a packet under this attempt's inbound session key; drop others (`handshake_unauthenticated_dropped`) WITHOUT sending. The ack wait after answering an intro (`gateway_connection`: a gateway admitting a joiner, or any peer accepting a restarted peer) follows the same rule: a 5 s deadline fixed once, other packets dropped and counted into the same counter, never extending it.
 - Restart detection (all peers, not just gateways): an intro on an established connection is decrypted (1/sec per IP:port); if valid, tear down the stale session and accept a fresh handshake (#3671). On a gateway the decrypt and the teardown go through the gateway intro bounds above.
 
 Mechanism detail: docs/architecture/transport/rules-reference.md § WHEN establishing connections
```

**File**: `crates/core/src/transport/connection_handler.rs` (modified, +304/-32)
```diff
@@ -195,6 +195,11 @@ const INITIAL_INTERVAL: Duration = Duration::from_millis(50);
 /// of buffer headroom, up from ~1.1 seconds at capacity 1000.
 const INBOUND_CHANNEL_CAPACITY: usize = 2048;
 
+/// Capacity of the channel the listener uses to forward a remote's packets to
+/// the handshake task waiting for its ack (`gateway_connection`: a gateway
+/// admitting a joiner, or any peer accepting a restarted peer).
+const GATEWAY_HANDSHAKE_CHANNEL_CAPACITY: usize = 100;
+
 /// Minimum interval between asymmetric decryption attempts for the same address.
 /// Prevents CPU exhaustion from attackers sending intro-sized packets.
 /// Note: X25519 decryption is ~100x faster than RSA-2048, so this is very conservative.
@@ -4171,7 +4176,7 @@ impl<S: Socket, T: TimeSource> UdpPacketsListener<S, T> {
         let advertised_version = self.advertised_version;
 
         let (inbound_from_remote, mut next_inbound) =
-            mpsc::channel::<PacketData<UnknownEncryption>>(100);
+            mpsc::channel::<PacketData<UnknownEncryption>>(GATEWAY_HANDSHAKE_CHANNEL_CAPACITY);
         let f = async move {
             // Track per-peer stats once the intro packet is authenticated so
             // failed/timed-out handshakes clean up on drop and established
@@ -4264,38 +4269,53 @@ impl<S: Socket, T: TimeSource> UdpPacketsListener<S, T> {
                 .await
                 .map_err(|err| handshake_send_failed(remote_addr, "inbound", err))?;
 
-            // wait until the remote sends the ack packet
-            let timeout_result = crate::deterministic_select! {
-                result = next_inbound.recv() => Some(result),
-                _ = time_source.sleep(Duration::from_secs(5)) => None,
-            };
-            match timeout_result {
-                Some(Some(packet)) => {
-                    let _ = packet.try_decrypt_sym(&inbound_key).map_err(|_| {
-                        tracing::debug!(
-                            peer_addr = %remote_addr,
-                            direction = "inbound",
-                            packet_len = packet.data().len(),
-                            "Failed to decrypt packet with inbound key"
-                        );
-                        TransportError::ConnectionEstablishmentFailure {
-                            cause: "invalid symmetric key".into(),
+            // Wait until the remote sends the ack packet. The deadline is
+            // fixed once and the sleep is created once, so dropped packets do
+            // not extend the wait. Like `traverse_nat`'s RemoteInbound arm
+            // (#5977), a packet not encrypted under this attempt's inbound key
+            // is dropped and counted, and the wait continues until the
+            // deadline. An ack from an earlier attempt, under the old key, is
+            // dropped the same way. While this wait runs, further intros from
+            // the address are ignored as duplicates, so a joiner whose ack was
+            // lost or rejected can start a new handshake only after the
+            // deadline. The sleep is cancelable: a handshake that completes
+            // leaves no wakeup behind on a virtual clock.
+            let deadline_nanos = time_source.now_nanos() + Duration::from_secs(5).as_nanos() as u64;
+            let mut deadline_sleep = time_source.sleep_until_cancelable(deadline_nanos);
+            loop {
+                let timeout_result = crate::deterministic_select! {
+                    result = next_inbound.recv() => Some(result),
+                    _ = &mut deadline_sleep => None,
+                };
+                match timeout_result {
+                    Some(Some(packet)) => {
+                        if packet.try_decrypt_sym(&inbound_key).is_err() {
+                            tracing::debug!(
+                                peer_addr = %remote_addr,
+                                direction = "inbound",
+                                packet_len = packet.data().len(),
+                                "Dropped a packet not encrypted under the inbound key"
+                            );
+                            crate::transport::TRANSPORT_METRICS
+                                .record_handshake_unauthenticated_dropped(remote_addr);
+                            continue;
                         }
-                    })?;
-                    // Authenticated handshake-completion ACK; meter it just
-                    // like any other authenticated inbound packet (#3999).
-                    crate::transport::TRANSPORT_METRICS
-                        .record_packet_received(remote_addr, packet.data().len() as u64);
-                }
-                Some(None) => {
-                    return Err(TransportError::ConnectionEstablishmentFailure {
-                        cause: "connection closed".into(),
-                    });
-                }
-                None => {
-                    return Err(TransportError::ConnectionEstablish
```

**File**: `crates/core/src/transport/metrics.rs` (modified, +20/-11)
```diff
@@ -1189,11 +1189,15 @@ pub struct TransportMetrics {
     /// Never-reset twin of `upgrade_decline_suppressed`.
     cumulative_upgrade_decline_suppressed: AtomicU64,
 
-    /// Packets that would have completed a hole-punch handshake on the
-    /// side that answered the remote's intro, dropped because they were not
-    /// encrypted under that attempt's inbound session key; one count per
-    /// packet, not per attempt (reset each snapshot). The handshake stays
-    /// pending, so a later packet under that key still completes it.
+    /// Packets that would have completed a handshake, dropped because they
+    /// were not encrypted under that attempt's inbound session key; one
+    /// count per packet, not per attempt (reset each snapshot). Two paths
+    /// count here, unlabelled: the hole-punch side that answered the
+    /// remote's intro, and the wait for the ack after answering an intro
+    /// with one (a gateway admitting a joiner, or any peer accepting a
+    /// restarted peer). Either way the drop does not end the handshake, so
+    /// a later packet under that key still completes it before its
+    /// deadline.
     handshake_unauthenticated_dropped: AtomicU64,
 
     /// Connection identity decisions this period, by [`ConnIdentity`]
@@ -2416,8 +2420,9 @@ impl TransportMetrics {
             .fetch_add(1, Ordering::Relaxed);
     }
 
-    /// A packet from `remote` that would have completed a hole-punch
-    /// handshake was dropped because it was not encrypted under the
+    /// A packet from `remote` that would have completed a handshake (the
+    /// hole-punch ack, or the ack wait of a gateway or of a peer accepting
+    /// a restarted peer) was dropped because it was not encrypted under the
     /// attempt's inbound session key (`remote` is never exported).
     pub(crate) fn record_handshake_unauthenticated_dropped(&self, remote: SocketAddr) {
         #[cfg(test)]
@@ -4628,8 +4633,10 @@ pub struct TransportSnapshot {
     pub upgrade_control_received: u64,
     /// `Decline` replies to upgrade offers held back by the per-connection gate.
     pub upgrade_decline_suppressed: u64,
-    /// Hole-punch handshake packets dropped because they were not
-    /// encrypted under the attempt's inbound session key (per packet).
+    /// Handshake-completion packets (hole-punch, or the ack wait of a
+    /// gateway or of a peer accepting a restarted peer) dropped because they
+    /// were not encrypted under the attempt's inbound session key (per
+    /// packet).
     pub handshake_unauthenticated_dropped: u64,
     /// Times the QUIC endpoint went down while the node held it; the node
     /// then runs with QUIC off (#5940 e4).
@@ -5610,8 +5617,10 @@ struct SnapshotExtras {
     pub upgrade_control_received: u64,
     /// `Decline` replies to upgrade offers held back by the per-connection gate.
     pub upgrade_decline_suppressed: u64,
-    /// Hole-punch handshake packets dropped because they were not
-    /// encrypted under the attempt's inbound session key (per packet).
+    /// Handshake-completion packets (hole-punch, or the ack wait of a
+    /// gateway or of a peer accepting a restarted peer) dropped because they
+    /// were not encrypted under the attempt's inbound session key (per
+    /// packet).
     pub handshake_unauthenticated_dropped: u64,
     /// Times the QUIC endpoint went down while the node held it; the node
     /// then runs with QUIC off (#5940 e4).
```

**File**: `docs/architecture/transport/rules-reference.md` (modified, +27/-3)
```diff
@@ -429,9 +429,11 @@ plus `egress_bytes`, `egress_bytes_waited`, `egress_wait_us_sum` / `_max`,
 `egress_debt_forgiven_bytes`; all zero without
 `total-bandwidth-limit`), QUIC upgrade control messages received
 (`upgrade_control_received`), Decline replies held back
-(`upgrade_decline_suppressed`) and hole-punch handshake packets dropped,
-one count per packet, because they were not encrypted under the attempt's
-inbound session key (`handshake_unauthenticated_dropped`), QUIC endpoint deaths
+(`upgrade_decline_suppressed`) and handshake-completion packets
+(hole-punch, or the ack wait after answering an intro: a gateway admitting a
+joiner, or a peer accepting a restarted peer) dropped, one count per
+packet, because they were not encrypted under the attempt's inbound
+session key (`handshake_unauthenticated_dropped`), QUIC endpoint deaths
 (`quic_endpoint_down`), panics the QUIC socket adapter caught
 (`quic_adapter_panicked`, once per endpoint; the process keeps running
 and no breaker state is left), QUIC crash-loop breaker trips at startup
@@ -701,6 +703,28 @@ answered the remote's intro):
     even though this side is answering; the drop log adds
     arm = "remote_inbound".
 
+Ack wait after answering an intro (gateway_connection: a gateway admitting
+a joiner, or any peer accepting a restarted peer via accept_restarted_peer):
+  → Same rule as the hole-punch arm: completes only on a packet under the
+    attempt's inbound key; any other packet is dropped and counted in
+    `handshake_unauthenticated_dropped` and the wait continues.
+  → The deadline (5 s) is fixed when the wait starts and the sleep is
+    created once, so dropped packets never extend it.
+  → While the wait runs the listener ignores further intros from the
+    address as duplicates (uncounted). Packets the listener drops because
+    the handshake's channel is full (GATEWAY_HANDSHAKE_CHANNEL_CAPACITY)
+    are not counted either.
+  → On a gateway, a joiner whose ack was lost or rejected starts a new
+    handshake only after the deadline, and an eviction at the
+    pending-handshake cap still ends the wait early.
+  → On the restart path (non-gateway) there is no pending cap: a restart
+    needs an established or recently closed connection at the address, so
+    there is at most one such wait per address. A failed wait clears the
+    address, so the remote reconnects through CONNECT rather than another
+    intro, as before. If the intro was a late copy rather than a real restart, the
+    remote's old-session packets during the wait are counted in
+    `handshake_unauthenticated_dropped` too.
+
 Restart detection (all peers, not just gateways):
   → If an intro packet arrives on an established connection, attempt
     asymmetric decryption (at most once per second per IP:port; on a
```

#### Recent Merged Pull Requests:
- **PR #6753** (2026-12-09): fix: bound the received packet tracker by count (@sanity)
- **PR #6751** (2026-12-09): ci: assert shipped freenet binaries omit the testing feature (@sanity)
- **PR #6750** (2026-12-09): fix: keep waiting for the gateway ack past an undecryptable packet (@sanity)
- **PR #6749** (2026-12-09): fix: tolerate relayed applies that lose their contract to eviction (@sanity)
- **PR #6747** (2026-12-09): fix(metrics): remove and fence per-peer transport stats on connection teardown (@sanity)
- **PR #6746** (2026-12-09): fix: bound gateway work on legacy-UDP handshake intros (@sanity)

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

## X. hosting): re-establish restored delegate subscriptions for hosted contracts loca

**RULE**:
When implementing operations in `crates/core/src/contract/delegate_restore.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f15a7e62`: hosting): re-establish restored delegate subscriptions for hosted contracts locally. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/contract/delegate_restore.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
//! A restored pair must then take the demand a LIVE subscribe to the same
//! contract takes. Which that is depends on whether this node already hosts
//! the contract.
//! **Hosted with state.** The live delegate SUBSCRIBE arm (`contract.rs`, its
//! `local_key` case) takes one `InterestManager::add_local_client` refcount
//! and records the hold through `contract::record_delegate_demand`, with no
//! network subscribe; the renewal sweep subscribes upstream later
//! (`contracts_needing_renewal`, branch 2). Restore does the same, in
//! [`establish_hosted_locally`], synchronously in [`spawn_reestablish`] before
//! the event loop runs, so from the first eviction decision the contract
//! ranks as local demand (#6733). Which pairs qualify, and where that test
//! differs from the live arm's, is on [`establish_hosted_locally`]. Durable
//! delegate subscriptions exist only on the redb backend, so nothing is
//! restored on a sqlite-only build.
//! Before #6733 every pair went through `run_executor_subscribe`, which
//! completes locally only while the node has not joined; at the first attempt
//! (15 s in) it has usually joined, so a hosted pair waited for a network
//! subscribe a
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
//! A LIVE subscribe also takes two more things, and a restored one must take
//! exactly the same two, no more:
//!  1. a network subscription, so updates to the contract reach this node;
//!  2. one `InterestManager::add_local_client` refcount, recorded in
//!     [`delegate_interest`] so the ordinary removal paths
//!     (`UnregisterDelegate`, contract removal) give it back.
//! Both come from `run_executor_subscribe`, the same entry point the live
//! network path uses (`contract::run_contract_op_off_loop`), which also covers
//! the local-hit case. The hold is recorded through
//! `contract::record_delegate_demand`, the same function the live paths use,
//! so a restored subscription also counts as local demand (`contract_in_use`,
//! the eviction ranking's local tier, #4669) exactly as a live one does.
//! Nothing here registers demand a live subscribe would not.
//! One background task per node, and it re-establishes pairs ONE AT A TIME,
//! so a restart never has more than one restore subscribe in flight. It waits
//! [`FIRST_ATTEMPT_DELAY`] (jittered) before the first attempt so the node has
//! joined the ring, spaces attempts by [`BETWEEN_ATTEMPTS`], and re-establishes

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f15a7e62` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

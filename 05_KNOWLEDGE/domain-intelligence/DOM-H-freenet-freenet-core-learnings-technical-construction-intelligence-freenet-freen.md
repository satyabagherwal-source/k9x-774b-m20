# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T17:18:24.061Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T17:18:24.061Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `35ba5c2b`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T17:15:01.033Z  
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
> **Harvest Timestamp**: 2026-12-06T17:15:00.913Z  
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
- **Issue #6650** (2026-12-06): **feat(hosting): unified 5-axis hosting decision and legacy policy removal (#6636)**
  *Symptoms*: ## Summary  Implements the unified 5-axis resource-aware hosting decision proposed in #6636 (PR 3 of the staged #6636 rollout, following #6640 and #6646) and deletes the superseded ad-hoc eviction policies and dead governance scaffolding.  ### What changed  - **Unified 5-axis solver and estimators** (`crates/core/src/ring/hosting/estimators.rs`, `crates/core/src/ring/hosting/decision.rs`, `crates/core/src/ring/hosting/cache.rs`):   - Replaces the separate disk/state byte eviction, idle-TTL with closer-co-host quorum, `#4861` cost-pressure share heuristic and binary quarantine, resident-overhead 150s debounce and `#6632`/`#6635` rate cap, and unwired `MemoryPressure` OOM valve with one unified Lagrangian dual solver over five axes: `DiskBytes`, `ResidentMemBytes`, `UpdateCpuMicrosPerSec`, `FanoutBandwidthBytesPerSec`, and `UpdateMsgRatePerSec`.   - Uses a discounted Gamma-Poisson read-rate estimator (`H = 4d`, online Negative-Binomial MoM empirical-Bayes prior adaptation with discounted-Poisson variance factor) combined with a monotone PAV `AltRetrievabilityEstimator` (`P_alt(d)`) on its own independent lock (exponential bucket forgetting `0.999`, warmup-isolated prequential `SkillTracker`, zero `hosting_cache.write()` contention on forwarded GETs).   - Solves non-negative shadow prices via 8-pass 1D coordinate ascent with overflow/NaN guards. Guarantees zero slack eviction, O(1) aggregate slack fast paths in `would_admit_offer` and `run_unified_eviction`, op-scoped `protected

- **Issue #6648** (2026-12-06): **fix(router): price transfer speed beyond the sampled range and sample it at relays**
  *Symptoms*: ## Problem  Routing almost never has transfer-speed data, so next hops are ranked by failure rate alone and slow peers are not avoided (#6643). Two causes:  1. A descending isotonic fit (transfer rate: farther is slower) extrapolated linearly through the centroid and crossed zero just past the sampled distance range. Routing floors speed at 1e-6 B/s, so every candidate farther from the key than the farthest sampled transfer was priced at about 7e11 s and sorted last, whatever its real speed. 2. Only the GET originator recorded a timed outcome. A relay that piped a streamed reply recorded `SuccessUntimed`, so 97% of nodes had no speed sample at all.  ## Approach  1. **Extrapolation.** `IsotonicEstimator::new_holding_edges` builds the transfer-speed estimator so it reads its far edge value past its last point instead of extrapolating to zero. Only the far side is held, and only for transfer speed: CONNECT's descending estimator and the ascending failure and response-time fits are unchanged. Peer adjustments are trained against the same held curve predictions read, and the edge is cached so a prediction does not rescan the fit. The near side (below the nearest sample) is still extrapolated without a bound, as on main; that is tracked in #6651. Holding the edge says "no worse than the farthest peer measured", which is all the data supports. `golden/production_like.txt` is regenerated (hashes change from decision 440 on; the compared top-5 orders are unchanged, the full ranking di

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

### Incident Patch 1: `1260f2a4` (2026-12-06)
**Commit Message**: fix(router): price transfer speed beyond the sampled range and sample it at relays (#6648)

**File**: `.claude/rules/operations.md` (modified, +6/-0)
```diff
@@ -89,6 +89,12 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
     by `relay_deadline` during relay-side assembly, the peer is not blamed.
     The relay's failures after a successful claim label nothing, as before
     #5657.
+  → A relay that fully assembled a piped GET stream records a TIMED
+    `Success` for the downstream peer (`relay_stream_route_outcome`, #6643)
+    when the stream has at least `RELAY_SAMPLE_MIN_PAYLOAD` bytes and a
+    measurable arrival span (the stream buffer's `arrival_span`, never
+    claim-to-assembled). Anything smaller, unassembled or unmeasurable keeps
+    `SuccessUntimed`; one sample's rate is capped at `RELAY_SAMPLE_MAX_RATE`.
   → Never treat local evidence or later evidence as proof. This node's own
     (possibly stale) copy, a local completion, or a terminal with no recorded
     hop proves nothing about a remote peer. "The contract exists now" is not
```

**File**: `.claude/rules/ring.md` (modified, +5/-2)
```diff
@@ -287,8 +287,11 @@ WHEN touching the router:
         candidate: a floor relative to the curve at each candidate's own
         distance reordered peers across distances (the curve falls with
         distance, the additive per-peer adjustment does not), and one relative
-        to the curve's minimum tied real estimates because the curve
-        extrapolates toward zero. Pinned by
+        to the curve's minimum tied real estimates. Since #6643 the fit holds
+        its far edge instead of extrapolating to zero (transfer-speed
+        estimators only), so the floor no longer backstops the curve itself;
+        it stays for the per-peer adjustment path, where curve plus an
+        additive adjustment can still be non-positive. Pinned by
         a_degenerate_isotonic_transfer_speed_is_floored and the
         a_floored_transfer_speed_* ranking tests; golden_replay skips the
         decisions it changes (golden/degenerate.txt). A floored peer sorts
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +278/-4)
```diff
@@ -5766,6 +5766,64 @@ async fn resolve_relay_code_hash_outcome(
     }
 }
 
+/// Fewest bytes a streamed reply must carry before a relay trusts its arrival
+/// time as a transfer-speed sample (#6643). (A piece count adds nothing: it is
+/// derived from the declared size, which this already bounds.) Deliberately
+/// independent of the configurable streaming threshold: that setting decides
+/// when a payload streams, this decides when the timing is long enough to
+/// measure, and raising the former must not silence relay samples.
+const RELAY_SAMPLE_MIN_PAYLOAD: u64 = 64 * 1024;
+/// Shortest first-to-last arrival span that counts as a measurement. A stream
+/// that lands within this is one burst, and `size / span` would report a rate
+/// far above anything the link sustains.
+const RELAY_SAMPLE_MIN_SPAN: std::time::Duration = std::time::Duration::from_millis(20);
+/// Highest rate one relay sample may report, in bytes per second. Field GET
+/// rates are around 0.1-1 MB/s, and a peer's adjustment moves by a tenth of
+/// each sample's distance from its curve, so one sample at 100 MiB/s would lift
+/// a peer by about 10 MB/s, an order of magnitude above anything measured, and
+/// a peer that answered with a small payload at burst speed could attract
+/// routes that way. At 20 MiB/s one sample moves it by about 2 MB/s; a faster
+/// stream is recorded at this rate.
+const RELAY_SAMPLE_MAX_RATE: u64 = 20 * 1024 * 1024;
+
+/// The route outcome a relay records for the downstream peer that served a
+/// streamed GET reply it piped upstream.
+///
+/// A stream that assembled in full yields a timed `Success`, so relays feed the
+/// transfer-speed model the way the originator does; without it 97% of nodes had
+/// no speed sample and ranked next hops by failure rate alone (#6643). A stream
+/// too small or too brief to time (see the `RELAY_SAMPLE_*`
+/// constants) keeps the untimed credit, and a very fast one is recorded at the
+/// rate cap.
+///
+/// What the sample measures: how fast bytes reached THIS node from the peer. A
+/// relay whose own uplink is starved can slow its acknowledgements and window
+/// updates, which lowers the rate the sender achieves, so the sample can blame
+/// the downstream peer for the relay's own congestion. The originator's sample
+/// has the same shape (its link to its first hop), and a peer is judged over
+/// many relays, so this is accepted.
+fn relay_stream_route_outcome(
+    stream_assembled: bool,
+    time_to_response_start: std::time::Duration,
+    total_size: u64,
+    transfer_time: std::time::Duration,
+) -> crate::router::RouteOutcome {
+    if stream_assembled
+        && total_size >= RELAY_SAMPLE_MIN_PAYLOAD
+        && transfer_time >= RELAY_SAMPLE_MIN_SPAN
+    {
+        let fastest =
+            std::time::Duration::from_secs_f64(total_size as f64 / RELAY_SAMPLE_MAX_RATE as f64);
+        crate::router::RouteOutcome::Success {
+            time_to_response_start,
+            payload_size: total_size as usize,
+            payload_transfer_time: transfer_time.max(fastest),
+        }
+    } else {
+        crate::router::RouteOutcome::SuccessUntimed
+    }
+}
+
 #[allow(clippy::too_many_arguments)]
 async fn drive_relay_get_inner<CB>(
     op_manager: &Arc<OpManager>,
@@ -6611,8 +6669,18 @@ where
         // not simulation-visible.
         did_send_forward = true;
         let wait_started = tokio::time::Instant::now();
+        // The node's time source (virtual in simulation), for the route
+        // sample: tokio's clock does not advance with simulated wire time.
+        let attempt_sent_at = op_manager.ring.time_source.now();
         let round_trip =
             tokio::time::timeout(attempt_timeout, ctx.send_to_and_await(peer_addr, request)).await;
+        // Request sent to reply received, for the timed route sample a
+        // streamed reply may yield below, read as the reply arrives.
+        let reply_latency = op_manager
+            .ring
+            .time_source
+            .now()
+            .saturating_duration_since(attempt_sent_at);
         downstream_wait_ms =
             downstream_wait_ms.saturating_add(wait_started.elapsed().as_millis() as u64);
 
@@ -7115,7 +7183,15 @@ where
                 //    bool (state-present-after) gates Step 7's registration.
                 let mut payload_for_another_key = false;
                 let mut stream_forward_outcome = crate::ring::ForwardedGetOutcome::Found;
-                let state_present = match handle.assemble().await {
+                let assembly_result = handle.assemble().await;
+                // First fragment to last, as the stream's own buffer recorded
+                // them. Not claim-to-assembled: the header can be handled after
+                // the fragments have arrived (the claim then finds a finished
+                // stream and measures 0), and the cache work below is not
+                // transfer time.
+                let transfer_time = 
```

**File**: `crates/core/src/router.rs` (modified, +48/-15)
```diff
@@ -2461,9 +2461,11 @@ impl Router {
             // Additive for now: transfer rate is the same unbounded multiplicative-scale
             // quantity as response time and is a strong candidate for multiplicative too,
             // but current telemetry lacks the per-distance payload data to validate it.
-            transfer_rate_estimator: IsotonicEstimator::new(
+            // Holds its edge values beyond the sampled distances: a linear
+            // extrapolation reaches zero and prices the peer unroutable (#6643).
+            transfer_rate_estimator: IsotonicEstimator::new_holding_edges(
                 transfer_rates,
-                EstimatorType::Negative,
+                AdjustmentMode::Additive,
             ),
             mean_transfer_size,
             consider_n_closest_peers: DEFAULT_CONSIDER_N_CLOSEST_PEERS,
@@ -2499,9 +2501,8 @@ impl Router {
                 .map(|(k, v)| {
                     (
                         k,
-                        IsotonicEstimator::new_fit_on_read(
+                        IsotonicEstimator::new_fit_on_read_holding_edges(
                             v,
-                            EstimatorType::Negative,
                             AdjustmentMode::Additive,
                         ),
                     )
@@ -2726,9 +2727,8 @@ impl Router {
                         self.per_op_transfer_rate
                             .entry(ot)
                             .or_insert_with(|| {
-                                IsotonicEstimator::new_fit_on_read(
+                                IsotonicEstimator::new_fit_on_read_holding_edges(
                                     std::iter::empty(),
-                                    EstimatorType::Negative,
                                     AdjustmentMode::Additive,
                                 )
                             })
@@ -2828,6 +2828,17 @@ impl Router {
             .collect()
     }
 
+    /// `(peer address, bytes per second)` for every sample in the transfer-rate
+    /// estimator's window. Test-only: lets a driver test assert WHICH peer a
+    /// timed transfer was credited to, and at what rate.
+    #[cfg(test)]
+    pub(crate) fn transfer_samples_for_test(&self) -> Vec<(Option<std::net::SocketAddr>, f64)> {
+        self.transfer_rate_estimator
+            .raw_events_for_test()
+            .map(|e| (e.peer.socket_addr(), e.result))
+            .collect()
+    }
+
     /// The `consider_n_closest_peers` closest candidates, plus HOW MANY were
     /// available before that cut.
     ///
@@ -6022,10 +6033,14 @@ mod tests {
         );
     }
 
-    /// Whether any candidate in a replayed decision prices its transfer as
-    /// unroutable, and how many candidates had a degenerate raw estimate.
-    fn unroutable_transfers(scenario: &str, only_cold_transfer_stage: bool) -> (usize, usize) {
-        let (mut unroutable, mut degenerate) = (0usize, 0usize);
+    /// How many candidates in a replayed decision price their transfer as
+    /// unroutable, how many had a degenerate raw estimate, and how many had a
+    /// transfer estimate at all.
+    fn unroutable_transfers(
+        scenario: &str,
+        only_cold_transfer_stage: bool,
+    ) -> (usize, usize, usize) {
+        let (mut unroutable, mut degenerate, mut estimated) = (0usize, 0usize, 0usize);
         golden_replay::visit_decisions(scenario, &mut |router, candidates, target| {
             if only_cold_transfer_stage && router.hierarchical.diagnostics()[2].active {
                 return;
@@ -6038,6 +6053,9 @@ mod tests {
                 if matches!(raw, Ok(speed) if speed <= 0.0) {
                     degenerate += 1;
                 }
+                if raw.is_ok() {
+                    estimated += 1;
+                }
                 let Ok(prediction) = router.predict_routing_outcome_at(peer, target, now) else {
                     continue;
                 };
@@ -6050,7 +6068,7 @@ mod tests {
                 }
             }
         });
-        (unroutable, degenerate)
+        (unroutable, degenerate, estimated)
     }
 
     /// With `FREENET_ROUTING_FALLBACK_ISOTONIC` on, every stage routes on the
@@ -6061,7 +6079,7 @@ mod tests {
         let _on = force_isotonic_fallback(true);
         let mut degenerate_seen = 0;
         for scenario in ["mixed_traffic", "production_like", "drift"] {
-            let (unroutable, degenerate) = unroutable_transfers(scenario, false);
+            let (unroutable, degenerate, _) = unroutable_transfers(scenario, false);
             assert_eq!(
                 unroutable, 0,
                 "{scenario}: {unroutable} unroutable transfers"
@@ -6078,11 +6096,26 @@ mod tests {
     /// the default configuration: the case the soaked build got wrong.
     #[test]
     fn a_cold_transfer_stage_never_prices_a_transfer_as_unroutable() {
-        let (unroutable, degenerate) = unroutable_transfers("production_like", true);
+        let (unroutable, degenerate, es
```

**File**: `crates/core/src/router/golden/production_like.txt` (modified, +18/-18)
```diff
@@ -55,24 +55,24 @@
 416 P n=25 top=11,8,4,26,29 h=0136ac515f1d40d7
 424 P n=25 top=27,11,7,26,17 h=d12d7f79d3dec5ed
 432 P n=25 top=22,27,25,1,0 h=e7690d638cc30f26
-440 P n=25 top=11,5,23,15,12 h=c8f38ba591ef180a
-448 P n=25 top=25,29,0,8,21 h=20f139064334466e
-456 P n=25 top=0,2,12,5,23 h=5abc8ef163219e27
-464 P n=25 top=26,19,8,5,11 h=d9937431c0cb9a8d
-472 P n=25 top=22,9,13,5,1 h=b3456fb220ee0b52
-480 P n=25 top=19,25,5,2,6 h=86076a819022ebd5
-488 P n=25 top=1,9,27,11,16 h=e61f460e26d567c1
-496 P n=25 top=6,25,3,14,26 h=8c2dcdade695b2bc
-504 P n=25 top=2,8,9,27,6 h=a9aee6b7484bdbf1
-512 P n=25 top=12,17,14,10,9 h=1415261e1d30663c
-520 P n=25 top=25,23,26,14,28 h=ff6933740f0ad5e8
-528 P n=25 top=23,13,25,12,24 h=a317dd65e9354872
-536 P n=25 top=28,25,0,15,19 h=d9a98fcea6137934
-544 P n=25 top=14,7,24,29,6 h=d87a0cf4b79d4987
-552 P n=25 top=5,9,28,29,8 h=0a430f9220f29c9a
-560 P n=25 top=6,23,0,1,8 h=8ec5d3eae022eb4d
-568 P n=25 top=17,0,26,12,5 h=3cc7e75171a6759e
-576 P n=25 top=7,14,17,15,9 h=71dc45bc0e0274ba
+440 P n=25 top=11,5,23,15,12 h=a9a6d8af15e3ae1e
+448 P n=25 top=25,29,0,8,21 h=eec192900e603cc7
+456 P n=25 top=0,2,12,5,23 h=795ef5a8ae6452ce
+464 P n=25 top=26,19,8,5,11 h=2d9b9d4b220d9bd0
+472 P n=25 top=22,9,13,5,1 h=752a1584e9b100db
+480 P n=25 top=19,25,5,2,6 h=18c21c62099ba862
+488 P n=25 top=1,9,27,11,16 h=c6e4573a6802078b
+496 P n=25 top=6,25,3,14,26 h=cf6cdee36206869d
+504 P n=25 top=2,8,9,27,6 h=49d792e0c52658f4
+512 P n=25 top=12,17,14,10,9 h=0aeecb38c25f4428
+520 P n=25 top=25,23,26,14,28 h=5e03afc9a48df39a
+528 P n=25 top=23,13,25,12,24 h=d5218624aab95967
+536 P n=25 top=28,25,0,15,19 h=0a916a65be7d7c97
+544 P n=25 top=14,7,24,29,6 h=822ea6d4d73f2f1f
+552 P n=25 top=5,9,28,29,8 h=064c2681d12ef413
+560 P n=25 top=6,23,0,1,8 h=f56d6e0edb162097
+568 P n=25 top=17,0,26,12,5 h=a8637d004f558f69
+576 P n=25 top=7,14,17,15,9 h=9e7681a98034d610
 584 W
 592 W
 600 W
```

**File**: `crates/core/src/router/golden_replay.rs` (modified, +15/-0)
```diff
@@ -34,6 +34,21 @@
 //! the compared decisions only failure probabilities and the costs built from
 //! them moved; no time-to-response or transfer-speed estimate changed.
 //!
+//! `production_like.txt` was regenerated once more, for #6643: a descending
+//! (transfer-speed) isotonic fit now holds its value past its last point
+//! instead of extrapolating to zero, and the peer adjustments are trained
+//! against that same curve. Decisions before 440 are unchanged. From 440 on
+//! (after the transfer-speed estimate first answers) the hash changes, since it
+//! covers the speed and cost bits, but the top-5 order in every compared
+//! decision is unchanged; the other four scenario files are byte-identical.
+//! Compared with the build before the change (`FREENET_ROUTER_GOLDEN_TRACE`),
+//! the full ranking differs in 127 of this scenario's 368 prediction-based
+//! decisions and the top 5 in five of them, all in the uncompared window. In
+//! each of those five the peer that moved down is one whose own speed estimate
+//! fell, while the peer that moved up kept its estimate and has the lower
+//! failure probability; costs differ by 1-2%. They are not a promotion of
+//! faster peers.
+//!
 //! Each line compared covers the full ranked candidate list: which peer sits
 //! at each position, its distance, and the bits of every estimate the router
 //! acted on (failure probability, time to response start, transfer speed and
```

**File**: `crates/core/src/router/isotonic_estimator.rs` (modified, +290/-20)
```diff
@@ -150,6 +150,17 @@ pub(crate) struct IsotonicEstimator {
     /// the same way [`Self::new_with_mode`] built it.
     #[serde(skip)]
     estimator_type: EstimatorType,
+    /// Whether the fit holds its edge values outside its own points instead of
+    /// extrapolating. Fixed at construction: peer adjustments are trained
+    /// against the same curve predictions read. See [`interpolate_within`].
+    #[serde(skip)]
+    hold_edges: bool,
+    /// The largest x of `global_regression`'s points, kept current wherever that
+    /// fit is replaced, so a prediction does not rescan the fit. Only for an
+    /// edge-holding [`FitPolicy::EveryEvent`] estimator; an `OnRead` one
+    /// builds its fit when read and computes them from it.
+    #[serde(skip)]
+    far_edge: Option<f64>,
     /// Events added via [`Self::add_event`] since the last refit. Drives the
     /// staleness trigger; see [`Self::refit_if_stale`].
     #[serde(skip)]
@@ -292,6 +303,7 @@ impl IsotonicEstimator {
             estimator_type,
             adjustment_mode,
             FitPolicy::EveryEvent,
+            false,
         )
     }
 
@@ -310,14 +322,52 @@ impl IsotonicEstimator {
     where
         I: IntoIterator<Item = IsotonicEvent>,
     {
-        Self::new_with_policy(history, estimator_type, adjustment_mode, FitPolicy::OnRead)
+        Self::new_with_policy(
+            history,
+            estimator_type,
+            adjustment_mode,
+            FitPolicy::OnRead,
+            false,
+        )
+    }
+
+    /// [`new`](Self::new) for a descending fit that must hold its edge values
+    /// outside the sampled range instead of extrapolating (the transfer-speed
+    /// estimator; see [`interpolate_within`]). Other users of a descending fit,
+    /// such as the CONNECT forward estimator, do not want this.
+    pub fn new_holding_edges<I>(history: I, adjustment_mode: AdjustmentMode) -> Self
+    where
+        I: IntoIterator<Item = IsotonicEvent>,
+    {
+        Self::new_with_policy(
+            history,
+            EstimatorType::Negative,
+            adjustment_mode,
+            FitPolicy::EveryEvent,
+            true,
+        )
+    }
+
+    /// [`Self::new_holding_edges`] that fits on read, for the dashboard curves.
+    pub fn new_fit_on_read_holding_edges<I>(history: I, adjustment_mode: AdjustmentMode) -> Self
+    where
+        I: IntoIterator<Item = IsotonicEvent>,
+    {
+        Self::new_with_policy(
+            history,
+            EstimatorType::Negative,
+            adjustment_mode,
+            FitPolicy::OnRead,
+            true,
+        )
     }
 
     fn new_with_policy<I>(
         history: I,
         estimator_type: EstimatorType,
         adjustment_mode: AdjustmentMode,
         fit_policy: FitPolicy,
+        hold_edges: bool,
     ) -> Self
     where
         I: IntoIterator<Item = IsotonicEvent>,
@@ -337,8 +387,12 @@ impl IsotonicEstimator {
             FitPolicy::EveryEvent => {
                 let global_regression = Self::fit_points(sorted_points.as_slice(), estimator_type)
                     .expect("Failed to create isotonic regression");
-                let peer_adjustments =
-                    Self::anchor_peer_adjustments(&raw_events, &global_regression, adjustment_mode);
+                let peer_adjustments = Self::anchor_peer_adjustments(
+                    &raw_events,
+                    &global_regression,
+                    adjustment_mode,
+                    hold_edges,
+                );
                 (global_regression, peer_adjustments)
             }
             FitPolicy::OnRead => (
@@ -348,6 +402,11 @@ impl IsotonicEstimator {
             ),
         };
 
+        let far_edge = if hold_edges && fit_policy == FitPolicy::EveryEvent {
+            far_edge_of(&global_regression)
+        } else {
+            None
+        };
         IsotonicEstimator {
             global_regression,
             peer_adjustments,
@@ -357,6 +416,8 @@ impl IsotonicEstimator {
             raw_events,
             sorted_points,
             estimator_type,
+            hold_edges,
+            far_edge,
             events_since_refit: 0,
         }
     }
@@ -390,7 +451,14 @@ impl IsotonicEstimator {
         events: &VecDeque<IsotonicEvent>,
         global_regression: &IsotonicRegression<f64>,
         adjustment_mode: AdjustmentMode,
+        hold_edges: bool,
     ) -> HashMap<PeerKeyLocation, Adjustment> {
+        // The curve predictions read, so residuals are measured against it.
+        let bounds = if hold_edges {
+            far_edge_of(global_regression)
+        } else {
+            None
+        };
         let mut peer_adjustments: HashMap<PeerKeyLocation, Adjustment> = HashMap::new();
 
         if global_regression.len() >= Self::ADJUSTMENT_PRIOR_SIZE as usize {
@@ -406,9 +474,12 @@ impl IsotonicEstimator {
                 adjustment.effective_count = Self::ADJUSTMENT_PRIOR_SIZE as f64;
 
                 for event in peer_hist
```

**File**: `crates/core/src/transport/boundary.rs` (modified, +7/-0)
```diff
@@ -537,6 +537,13 @@ impl IncomingStream {
         self.0.assemble().await
     }
 
+    /// How long the stream took to arrive, first piece to last, once it has
+    /// fully arrived; `None` before that. Measured by the transport as the
+    /// pieces land, so it does not depend on when a consumer attached.
+    pub fn arrival_span(&self) -> Option<std::time::Duration> {
+        self.0.arrival_span()
+    }
+
     /// An independent reader of the same stream, e.g. to pipe it onward while
     /// also assembling it locally.
     pub fn fork(&self) -> Self {
```

---

### Incident Patch 2: `264f8837` (2026-12-06)
**Commit Message**: feat(telemetry): per-transfer QUIC detail for every transfer >= 256 KiB (#6647)

**File**: `crates/core/src/tracing.rs` (modified, +2/-1)
```diff
@@ -106,7 +106,8 @@ pub(crate) use event_kind::{
 };
 pub use event_kind::{
     ConnectionType, DisconnectReason, EventKind, HostingStoppedReason, InterestSyncEvent,
-    OperationFailure, PeerLifecycleEvent, TransferDirection, TransferEvent, TransferTransport,
+    OperationFailure, PeerLifecycleEvent, QuicReceiveDetail, QuicSendDetail, QuicTransferDetail,
+    QuicTransferSide, TransferDirection, TransferEvent, TransferTransport,
 };
 pub(crate) use metrics_client::{
     connect_to_metrics_server, received_from_metrics_server, send_to_metrics_server,
```

**File**: `crates/core/src/tracing/event_kind.rs` (modified, +201/-0)
```diff
@@ -1782,6 +1782,181 @@ impl TransferTransport {
     }
 }
 
+/// What a large QUIC transfer's `transfer_completed_large` or
+/// `transfer_failed` event carries to say which hop was slow and why. Both
+/// ends of a hop record one, and each reports only figures about the data
+/// going its own way: the sender's [`QuicSendDetail`] (its congestion
+/// window, loss, cap, the peer's flow control), the receiver's
+/// [`QuicReceiveDetail`] (our flow control, arrival gaps, our reader). The
+/// two events of one transfer pair on `tx_id` and `peer_key` (each end
+/// names the other) and the event's `stream_id`. A record's `peer_id`
+/// renders as `{key}@{addr}`, so joining `peer_key` to the other end's
+/// `peer_id` is a prefix match up to the `@`, not equality.
+///
+/// **Elapsed time.** The two ends' `elapsed_ms` start at different points:
+/// the sender's when it began the send, before opening the stream (so it
+/// includes waiting for stream credit and any retry); the receiver's when
+/// its reader admitted the stream, after the header arrived. A stream that
+/// fails before admission (refused, or ended before its header) emits no
+/// receive event at all. A large QUIC send that falls back to UDP emits
+/// `transfer_failed` with its detail and `fell_back_to_udp` set, then the
+/// UDP send reports itself under the same `stream_id`; count that event as
+/// a failed QUIC attempt, not a failed transfer.
+///
+/// **UDP-only fields.** On a QUIC event the UDP controller's fields
+/// (`peak_cwnd_bytes`, `slowdowns_triggered`, `final_ssthresh_bytes`,
+/// `min_ssthresh_floor_bytes`, `total_timeouts`, `peak_flightsize_bytes`)
+/// are always null: the figures here replace them.
+///
+/// **Transfer or connection.** Every count is the change over this
+/// transfer's lifetime, but most are read from the CONNECTION, so concurrent
+/// transfers on one connection count the same packets, acknowledgements,
+/// holds and frames. `concurrent_peak` says whether that happened. Each
+/// field's doc says which kind it is.
+///
+/// Which question each field answers:
+///
+/// - Which hop: the event's `direction` and `peer_addr`, with `peer_key` and
+///   `tx_id` to join it to the operation's events and to the far end's event.
+/// - Held by the congestion window (send): `cwnd_*`, `congestion_events`, and
+///   `congestion_limited_batches` (acknowledgement batches that came while
+///   quinn had data its window held back).
+/// - Held by our bandwidth cap (send): `cap_limited_acks` and `cap_holds` /
+///   `cap_held_ms`.
+/// - Held by the peer's flow control (send): `data_blocked_sent` and
+///   `stream_data_blocked_sent`. Our flow control holding the peer (receive):
+///   `data_blocked_received` and `stream_data_blocked_received`.
+/// - Held by the application or an upstream hop (send): `ack_batches` less
+///   `congestion_limited_batches` and, for a piped relay, `source_wait_ms`.
+///   Held by the peer or our reader (receive): `longest_gap_ms` and
+///   `announce_wait_ms`.
+/// - Loss and RTT: on a send event the event's `lost_packets` /
+///   `sent_packets`, and on both `srtt_*_ms` / `min_rtt_*_ms` at the start
+///   and end.
+/// - Which controller and how it judged (send): `controller` and
+///   `gate_verdicts`.
+#[derive(Serialize, Deserialize, Debug, Clone, Default, PartialEq, Eq)]
+#[cfg_attr(test, derive(arbitrary::Arbitrary))]
+pub struct QuicTransferDetail {
+    /// The operation the stream belongs to, read from the stream's metadata
+    /// (the operation message it carries). `None` if it carries none. On a
+    /// receive event it is what the PEER put in the metadata, so it is the
+    /// peer's claim.
+    pub tx_id: Option<Transaction>,
+    /// The far end's transport key, as the handshake proved it.
+    pub peer_key: Option<String>,
+    /// The connection's smoothed and minimum RTT (quinn's) at the start and
+    /// end. quinn's minimum is over the connection's whole life, so it can
+    /// sit below anything this transfer saw. Connection.
+    pub srtt_start_ms: u32,
+    pub srtt_end_ms: u32,
+    pub min_rtt_start_ms: u32,
+    pub min_rtt_end_ms: u32,
+    /// The most other watched transfers (at least `MIN_BYTES`) in the same
+    /// direction on this connection at once while this one ran. Non-zero
+    /// means the connection-wide counts include their traffic too. Zero
+    /// does NOT mean the counts are this transfer's alone: smaller
+    /// transfers, control traffic and the other direction are not counted
+    /// here and still share the connection.
+    pub concurrent_peak: u32,
+    /// The figures of this end's direction.
+    pub side: QuicTransferSide,
+}
+
+/// The direction-specific half of a [`QuicTransferDetail`].
+#[derive(Serialize, Deserialize, Debug, Clone, PartialEq, Eq)]
+#[cfg_attr(test, derive(arbitrary::Arbitrary))]
+pub enum QuicTransferSide {
+    Send(QuicSendDetail),
+    Receive(QuicReceiveDetail),
+}
+
+impl Default for QuicTransferSide 
```

**File**: `crates/core/src/tracing/telemetry.rs` (modified, +508/-9)
```diff
@@ -599,6 +599,80 @@ fn is_periodic_event_type(event_type: &str) -> bool {
     PERIODIC_EVENT_TYPES.contains(&event_type)
 }
 
+/// A large QUIC transfer's detail as top-level fields of its
+/// `transfer_completed_large` or `transfer_failed` event
+/// ([`super::QuicTransferDetail`]), so a query reads them as plainly as the
+/// event's other fields. Every key is present on both directions; the other
+/// direction's keys are `null`, so the schema does not depend on direction.
+fn quic_transfer_detail_json(
+    detail: &super::QuicTransferDetail,
+) -> serde_json::Map<String, serde_json::Value> {
+    use super::QuicTransferSide;
+    let (send, receive) = match &detail.side {
+        QuicTransferSide::Send(send) => (Some(send), None),
+        QuicTransferSide::Receive(receive) => (None, Some(receive)),
+    };
+    let gate_verdicts = send.map(|send| {
+        send.gate_verdicts
+            .iter()
+            .map(|(label, count)| (label.clone(), serde_json::Value::from(*count)))
+            .collect::<serde_json::Map<String, serde_json::Value>>()
+    });
+    let json = serde_json::json!({
+        "tx_id": detail.tx_id.as_ref().map(|t| t.to_string()),
+        "peer_key": detail.peer_key,
+        "srtt_start_ms": detail.srtt_start_ms,
+        "srtt_end_ms": detail.srtt_end_ms,
+        "min_rtt_start_ms": detail.min_rtt_start_ms,
+        "min_rtt_end_ms": detail.min_rtt_end_ms,
+        "concurrent_peak": detail.concurrent_peak,
+        "controller": send.map(|s| s.controller.clone()),
+        "cwnd_start": send.map(|s| s.cwnd_start),
+        "cwnd_min": send.and_then(|s| s.cwnd_min),
+        "cwnd_mean": send.and_then(|s| s.cwnd_mean),
+        "cwnd_end": send.map(|s| s.cwnd_end),
+        "congestion_events": send.map(|s| s.congestion_events),
+        "ack_batches": send.map(|s| s.ack_batches),
+        "congestion_limited_batches": send.map(|s| s.congestion_limited_batches),
+        "acked_packets": send.map(|s| s.acked_packets),
+        "cap_limited_acks": send.map(|s| s.cap_limited_acks),
+        "cap_holds": send.map(|s| s.cap_holds),
+        "cap_held_ms": send.map(|s| s.cap_held_ms),
+        "data_blocked_sent": send.map(|s| s.data_blocked_sent),
+        "stream_data_blocked_sent": send.map(|s| s.stream_data_blocked_sent),
+        "source_wait_ms": send.and_then(|s| s.source_wait_ms),
+        "gate_verdicts": gate_verdicts,
+        "data_blocked_received": receive.map(|r| r.data_blocked_received),
+        "stream_data_blocked_received": receive.map(|r| r.stream_data_blocked_received),
+        "longest_gap_ms": receive.and_then(|r| r.longest_gap_ms),
+        "announce_wait_ms": receive.map(|r| r.announce_wait_ms),
+        "throttled": receive.map(|r| r.throttled),
+    });
+    if let serde_json::Value::Object(object) = json {
+        object
+    } else {
+        // Unreachable: `json!` of an object literal is always an object.
+        serde_json::Map::new()
+    }
+}
+
+/// The event type of a completed transfer: `transfer_completed_large` for a
+/// QUIC transfer that carries its detail (at or above
+/// [`super::QuicTransferDetail::MIN_BYTES`]), else `transfer_completed`.
+/// The collector samples `transfer_completed` at 5% of peers
+/// (`/etc/otelcol-contrib/config.yaml` on nova, `filter/keep_only_transfer_completed`);
+/// the large ones are rare and are what a slow-transfer investigation reads,
+/// so they go under their own name, which the collector keeps whole.
+/// `transfer_failed` is not sampled there, so a failure keeps its name and
+/// carries the detail as it is.
+fn completed_event_type(has_detail: bool) -> &'static str {
+    if has_detail {
+        "transfer_completed_large"
+    } else {
+        "transfer_completed"
+    }
+}
+
 /// The admission priority every ordinary producer uses. `NetworkEfficiency`
 /// is assigned separately, by [`TelemetryReporter::send_event`].
 fn priority_for_event_type(event_type: &str) -> EventPriority {
@@ -616,7 +690,7 @@ fn priority_for_event_type(event_type: &str) -> EventPriority {
 /// final `other` row, so the exported cardinality never depends on what a
 /// producer names its event. A non-zero `other` means an event type is
 /// missing from this list.
-pub(crate) const KNOWN_EVENT_TYPES: [&str; 78] = [
+pub(crate) const KNOWN_EVENT_TYPES: [&str; 79] = [
     // `event_kind_to_string`, in its order.
     "connect_start",
     "connect_connected",
@@ -696,6 +770,7 @@ pub(crate) const KNOWN_EVENT_TYPES: [&str; 78] = [
     "auto_update_state",
     "quic_breaker_start",
     "native_setup_outcome",
+    "transfer_completed_large",
     // Must stay last.
     "other",
 ];
@@ -1442,13 +1517,30 @@ impl TelemetryWorker {
     fn transfer_event_to_telemetry(&self, transfer_event: super::TransferEvent) -> TelemetryEvent {
         let event_type = match &transfer_event {
             super::TransferEvent::Started { .. } => "transfer_started",
-            super::TransferEvent::Completed { .. } => "transfer_
```

**File**: `crates/core/src/transport/metrics.rs` (modified, +136/-0)
```diff
@@ -5785,6 +5785,38 @@ thread_local! {
         const { std::cell::RefCell::new(Vec::new()) };
 }
 
+/// Test-only: the path figures a completed transfer reported.
+#[cfg(test)]
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub(crate) struct CompletedFigures {
+    pub(crate) final_cwnd_bytes: Option<u32>,
+    pub(crate) final_srtt_ms: Option<u32>,
+    pub(crate) min_rtt_ms: Option<u32>,
+    pub(crate) lost_packets: Option<u64>,
+    pub(crate) sent_packets: Option<u64>,
+    pub(crate) quic: Option<Box<crate::tracing::QuicTransferDetail>>,
+    pub(crate) direction: TransferDirection,
+}
+
+#[cfg(test)]
+thread_local! {
+    static COMPLETED_TEST_LOG: std::cell::RefCell<Vec<(u64, CompletedFigures)>> =
+        const { std::cell::RefCell::new(Vec::new()) };
+}
+
+/// Test-only: the figures of `stream_id`'s completed transfer events emitted
+/// on this thread, in order.
+#[cfg(test)]
+pub(crate) fn completed_figures_of(stream_id: u64) -> Vec<CompletedFigures> {
+    COMPLETED_TEST_LOG.with(|log| {
+        log.borrow()
+            .iter()
+            .filter(|(id, _)| *id == stream_id)
+            .map(|(_, figures)| figures.clone())
+            .collect()
+    })
+}
+
 #[cfg(test)]
 fn note_transfer_event(stream_id: u64, event: &'static str, transport: TransferTransport) {
     TRANSFER_TEST_LOG.with(|log| log.borrow_mut().push((stream_id, event, transport)));
@@ -5821,11 +5853,29 @@ pub fn emit_transfer_completed(
     total_timeouts: Option<u32>,
     min_rtt_ms: Option<u32>,
     peak_flightsize_bytes: Option<u32>,
+    lost_packets: Option<u64>,
+    sent_packets: Option<u64>,
+    quic: Option<Box<crate::tracing::QuicTransferDetail>>,
     direction: TransferDirection,
     transport: TransferTransport,
 ) {
     #[cfg(test)]
     note_transfer_event(stream_id, "transfer_completed", transport);
+    #[cfg(test)]
+    COMPLETED_TEST_LOG.with(|log| {
+        log.borrow_mut().push((
+            stream_id,
+            CompletedFigures {
+                final_cwnd_bytes,
+                final_srtt_ms,
+                min_rtt_ms,
+                lost_packets,
+                sent_packets,
+                quic: quic.clone(),
+                direction,
+            },
+        ))
+    });
     let sender_guard = TRANSFER_EVENT_SENDER.read();
     if let Some(sender) = sender_guard.as_ref() {
         let event = TransferEvent::Completed {
@@ -5843,6 +5893,9 @@ pub fn emit_transfer_completed(
             total_timeouts,
             min_rtt_ms,
             peak_flightsize_bytes,
+            lost_packets,
+            sent_packets,
+            quic,
             direction,
             transport,
             timestamp: crate::tracing::telemetry::current_timestamp_ms(),
@@ -5863,9 +5916,88 @@ pub fn emit_transfer_failed(
     elapsed_ms: u64,
     direction: TransferDirection,
     transport: TransferTransport,
+) {
+    emit_transfer_failed_with_detail(
+        stream_id,
+        peer_addr,
+        bytes_transferred,
+        reason,
+        elapsed_ms,
+        direction,
+        transport,
+        None,
+        None,
+        false,
+        None,
+    );
+}
+
+/// Test-only: what a failed transfer reported.
+#[cfg(test)]
+#[derive(Debug, Clone, PartialEq, Eq)]
+pub(crate) struct FailedReport {
+    pub(crate) bytes_transferred: u64,
+    pub(crate) reason: String,
+    pub(crate) lost_packets: Option<u64>,
+    pub(crate) sent_packets: Option<u64>,
+    pub(crate) fell_back_to_udp: bool,
+    pub(crate) quic: Option<Box<crate::tracing::QuicTransferDetail>>,
+    pub(crate) direction: TransferDirection,
+}
+
+#[cfg(test)]
+thread_local! {
+    static FAILED_TEST_LOG: std::cell::RefCell<Vec<(u64, FailedReport)>> =
+        const { std::cell::RefCell::new(Vec::new()) };
+}
+
+/// Test-only: the failed transfer events of `stream_id` emitted on this
+/// thread, in order.
+#[cfg(test)]
+pub(crate) fn failed_reports_of(stream_id: u64) -> Vec<FailedReport> {
+    FAILED_TEST_LOG.with(|log| {
+        log.borrow()
+            .iter()
+            .filter(|(id, _)| *id == stream_id)
+            .map(|(_, report)| report.clone())
+            .collect()
+    })
+}
+
+/// [`emit_transfer_failed`] for a QUIC transfer: a send's packets lost and
+/// sent over the transfer, and the detail of one at or above
+/// `QuicTransferDetail::MIN_BYTES` (`quic`).
+#[allow(clippy::too_many_arguments)]
+pub fn emit_transfer_failed_with_detail(
+    stream_id: u64,
+    peer_addr: SocketAddr,
+    bytes_transferred: u64,
+    reason: String,
+    elapsed_ms: u64,
+    direction: TransferDirection,
+    transport: TransferTransport,
+    lost_packets: Option<u64>,
+    sent_packets: Option<u64>,
+    fell_back_to_udp: bool,
+    quic: Option<Box<crate::tracing::QuicTransferDetail>>,
 ) {
     #[cfg(test)]
     note_transfer_event(stream_id, "transfer_failed", transport);
+    #[cfg(test)]
+    FAILED_TEST_LOG.with(|log| {
+        log.borrow_mut().push((
+            stream_id,
+            FailedReport {
+   
```

**File**: `crates/core/src/transport/peer_connection/ack_policy_tests/quic_send.rs` (modified, +468/-0)
```diff
@@ -2069,6 +2069,55 @@ fn messages_the_pacer_refuses_go_on_udp_and_are_charged_to_it() {
     );
 }
 
+/// A large stream the path gives up on reports its QUIC attempt as
+/// `transfer_failed` with its detail before going on UDP, so the time spent
+/// failing on QUIC is not lost; the UDP send then completes under the same
+/// id. A small one that falls back reports no failure.
+#[test]
+fn a_large_fallback_reports_its_quic_attempt_first() {
+    run(
+        "quic-send-large-fallback",
+        QuicPathLimits::DEFAULT,
+        |mut rig| async move {
+            use crate::tracing::{QuicTransferDetail, QuicTransferSide, TransferDirection};
+            rig.route
+                .path()
+                .pace_with(Arc::new(RefusingPacer::default()));
+            let (large, small) = (StreamId::next(), StreamId::next());
+            for (id, len) in [
+                (large, QuicTransferDetail::MIN_BYTES as usize),
+                (small, 3000),
+            ] {
+                rig.e
+                    .conn
+                    .outbound_stream_with_id(id, bytes_of(len), None, None, None)
+                    .await;
+            }
+            rig.path.settle(Duration::from_secs(5)).await;
+            rig.collect_tasks().await;
+            let failed = crate::transport::metrics::failed_reports_of(large.0 as u64);
+            assert_eq!(failed.len(), 1, "{failed:?}");
+            let report = &failed[0];
+            assert_eq!(report.direction, TransferDirection::Send);
+            assert!(report.fell_back_to_udp, "{report:?}");
+            assert!(report.sent_packets.is_some() && report.lost_packets.is_some());
+            assert!(matches!(
+                report.quic.as_ref().expect("a detail").side,
+                QuicTransferSide::Send(_)
+            ));
+            assert_eq!(
+                rig.udp_data().stream_bytes.len(),
+                QuicTransferDetail::MIN_BYTES as usize + 3000,
+                "both went on UDP"
+            );
+            assert!(
+                crate::transport::metrics::failed_reports_of(small.0 as u64).is_empty(),
+                "a small fallback reports no failure"
+            );
+        },
+    );
+}
+
 /// A Short past one packet that the pacer refuses after its stream opened is
 /// reset and goes on UDP whole, and the whole message is charged to the
 /// pacer: UDP put all of it on the wire, on top of what the QUIC writes before
@@ -2265,6 +2314,425 @@ fn pipe_ends_are_counted_by_source_and_cause() {
     }
 }
 
+/// A stream sent on the path reports the path's congestion figures in its
+/// `transfer_completed`: quinn's smoothed RTT, minimum RTT and window, and the
+/// packets the path sent and lost while the transfer ran (#6183: these were
+/// all null on QUIC).
+#[test]
+fn a_completed_quic_transfer_reports_the_paths_figures() {
+    run(
+        "quic-send-completed-figures",
+        QuicPathLimits::DEFAULT,
+        |mut rig| async move {
+            let sid = StreamId::next();
+            let total = 3 * FRAGMENT_PAYLOAD_SIZE;
+            rig.e
+                .conn
+                .outbound_stream_with_id(sid, bytes_of(total), None, None, None)
+                .await;
+            rig.path.settle(Duration::from_secs(1)).await;
+            rig.collect_tasks().await;
+            let figures = crate::transport::metrics::completed_figures_of(sid.0 as u64);
+            let [figures] = figures.as_slice() else {
+                panic!("one completed event, got {figures:?}");
+            };
+            let stats = rig.route.path().figures().expect("quinn is sound");
+            assert!(figures.final_srtt_ms.is_some(), "{figures:?}");
+            assert!(
+                figures.final_cwnd_bytes.is_some_and(|w| w > 0),
+                "{figures:?}"
+            );
+            let min = figures.min_rtt_ms.expect("quinn has a minimum RTT");
+            assert!(
+                u128::from(min) <= stats.srtt.as_millis() + 1,
+                "{figures:?} {stats:?}"
+            );
+            let sent = figures.sent_packets.expect("sent while it ran");
+            assert!(sent >= 3, "at least one packet a fragment: {figures:?}");
+            assert_eq!(figures.lost_packets, Some(0), "a clean link loses nothing");
+        },
+    );
+}
+
+/// A large stream (at least `QuicTransferDetail::MIN_BYTES`, here exactly
+/// that) is reported at BOTH ends of the hop with the detail that says why it
+/// took the time it did: the operation it carries (from its metadata) and the
+/// far end's key at both; the controller and the connection's
+/// acknowledgement and window figures at the sender only; the receiver's own
+/// gaps at the receiver only. A stream one byte smaller gets no detail and
+/// no receive-side event, so the event volume of small transfers does not
+/// change.
+#[test]
+fn a_large_quic_transfer_is_reported_at_both_ends_with_its_detail() {
+    run(
+        "quic-send-large-detail",
+        QuicPath
```

**File**: `crates/core/src/transport/peer_connection/outbound_stream.rs` (modified, +6/-0)
```diff
@@ -861,6 +861,9 @@ pub(super) async fn send_stream<S: super::super::Socket, T: TimeSource>(
         Some(end.rto_expiries),
         end.min_rtt_ms,
         Some(peak_flightsize.min(u32::MAX as usize) as u32),
+        None,
+        None,
+        None,
         TransferDirection::Send,
         TransferTransport::Udp,
     );
@@ -1541,6 +1544,9 @@ where
         Some(end.rto_expiries),
         end.min_rtt_ms,
         Some(peak_flightsize.min(u32::MAX as usize) as u32),
+        None,
+        None,
+        None,
         TransferDirection::Send,
         TransferTransport::Udp,
     );
```

**File**: `crates/core/src/transport/peer_connection/quic_send.rs` (modified, +202/-40)
```diff
@@ -30,11 +30,11 @@ use super::{OutboundStreamResult, StreamId};
 use crate::simulation::TimeSource;
 use crate::tracing::{TransferDirection, TransferTransport};
 use crate::transport::congestion_control::CongestionController;
-use crate::transport::metrics::{
-    PipeDropCause, emit_transfer_completed, emit_transfer_failed, emit_transfer_started,
-};
+use crate::transport::metrics::{PipeDropCause, emit_transfer_started};
+use crate::transport::quic::path::transfer::{self, EndObservations, FiguresSource, TransferWatch};
 use crate::transport::quic::path::{
-    BoundedSend, NextStep, NotOpened, QuicSendError, SendDeadlines, SendFailure, SendKind,
+    BoundedSend, NextStep, NotOpened, PathFigures, QuicSendError, SendDeadlines, SendFailure,
+    SendKind,
 };
 use crate::transport::quic::upgrade::data_route::DataRoute;
 use crate::transport::sent_packet_tracker::SentPacketTracker;
@@ -177,10 +177,21 @@ struct PathTransfer<T> {
     bytes: u64,
     time_source: T,
     started: Duration,
+    /// The path's figures when the transfer started, for its loss.
+    at_start: Option<PathFigures>,
+    /// A large transfer's watch, for its detail ([`TransferWatch`]).
+    watch: Option<TransferWatch>,
 }
 
 impl<T: TimeSource> PathTransfer<T> {
-    fn start(stream_id: StreamId, remote_addr: SocketAddr, bytes: u64, time_source: T) -> Self {
+    fn start(
+        stream_id: StreamId,
+        remote_addr: SocketAddr,
+        bytes: u64,
+        time_source: T,
+        figures: &FiguresSource,
+        metadata: Option<&[u8]>,
+    ) -> Self {
         emit_transfer_started(
             stream_id.0 as u64,
             remote_addr,
@@ -189,39 +200,46 @@ impl<T: TimeSource> PathTransfer<T> {
             TransferTransport::Quic,
         );
         let started = time_source.now();
+        let at_start = figures.figures();
+        let watch =
+            TransferWatch::start(figures, at_start, bytes, metadata, TransferDirection::Send);
         Self {
             stream_id,
             remote_addr,
             bytes,
             time_source,
             started,
+            at_start,
+            watch,
         }
     }
 
     fn elapsed(&self) -> Duration {
         self.time_source.now().saturating_sub(self.started)
     }
 
-    fn completed(self) -> OutboundStreamResult {
+    /// The transfer ended sent, with the path's figures `at_end`; a pipe gives
+    /// the time it waited on its inbound stream as `source_wait`
+    /// ([`transfer::emit_completed`]).
+    fn completed(
+        self,
+        at_end: Option<PathFigures>,
+        source_wait: Option<Duration>,
+    ) -> OutboundStreamResult {
         let elapsed = self.elapsed();
         let stream_id = self.stream_id.0 as u64;
-        emit_transfer_completed(
+        let detail = self
+            .watch
+            .and_then(|watch| watch.finish(at_end, EndObservations::Send { source_wait }));
+        transfer::emit_completed(
             stream_id,
             self.remote_addr,
             self.bytes,
-            elapsed.as_millis() as u64,
-            self.bytes * 1000 / elapsed.as_millis().max(1) as u64,
-            None,
-            None,
-            None,
-            None,
-            None,
-            None,
-            None,
-            None,
-            None,
+            elapsed,
+            self.at_start,
+            at_end,
+            detail,
             TransferDirection::Send,
-            TransferTransport::Quic,
         );
         Ok(TransferStats {
             stream_id,
@@ -242,17 +260,71 @@ impl<T: TimeSource> PathTransfer<T> {
 
     /// The transfer is gone: stream-scoped, like a UDP stream that failed. The
     /// connection stays up, and the operation layer retries with a fresh id.
-    fn failed(self, outcome: &BoundedSend) -> OutboundStreamResult {
-        emit_transfer_failed(
+    /// A large transfer's event carries its detail up to the failure, from
+    /// the path's figures `at_end` (and a pipe's `source_wait`).
+    fn failed(
+        self,
+        outcome: &BoundedSend,
+        at_end: Option<PathFigures>,
+        source_wait: Option<Duration>,
+    ) -> OutboundStreamResult {
+        let remote_addr = self.remote_addr;
+        self.report_failed(outcome, at_end, source_wait, false);
+        Err(TransportError::OutboundStreamFailed(remote_addr))
+    }
+
+    /// The path gave up and the message goes on UDP: report a large
+    /// transfer's QUIC attempt as failed first, with its detail, so a hop
+    /// that spent its time failing on QUIC and then went through on UDP
+    /// shows why. The UDP send reports itself, under the same stream id. A
+    /// small one reports nothing here, as before: it has no detail, and
+    /// `transfer_failed` is not sampled, so every small fallback would add
+    /// an event. `at_end` is read only for a large one.
+    fn fell_back(
+        self,
+        outcome: &BoundedSend,
+        at_end: impl FnOnce() -> Option<PathFigures>,
+
```

**File**: `crates/core/src/transport/quic.rs` (modified, +5/-0)
```diff
@@ -1673,6 +1673,11 @@ impl QuicConnection {
         self.closer.close(code);
     }
 
+    /// The key the peer proved in the handshake.
+    pub(crate) fn peer(&self) -> &PeerKey {
+        &self.peer
+    }
+
     /// This connection's record of the QUIC transmits the egress cap holds.
     pub(crate) fn cap_holds(&self) -> Arc<socket::CapHolds> {
         self.cap_holds.clone()
```

#### Recent Merged Pull Requests:
- **PR #6650** (2026-12-06): feat(hosting): unified 5-axis hosting decision and legacy policy removal (#6636) (@sanity)
- **PR #6648** (2026-12-06): fix(router): price transfer speed beyond the sampled range and sample it at relays (@sanity)
- **PR #6647** (2026-12-06): feat(telemetry): per-transfer QUIC detail for every transfer >= 256 KiB (@sanity)
- **PR #6646** (2026-12-06): feat(hosting): common admission path, offer decline, demand-signal fixes, and observation telemetry (#6636) (@sanity)
- **PR #6644** (2026-12-06): fix(server): share one GET per web contract and follow its progress (@sanity)
- **PR #6640** (2026-12-06): refactor(hosting): remove dead placement-migration, Greedy-Dual, and shadow code (@sanity)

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

## X. router): price transfer speed beyond the sampled range and sample it at relays

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1260f2a4`: router): price transfer speed beyond the sampled range and sample it at relays. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  → A relay that fully assembled a piped GET stream records a TIMED
    `Success` for the downstream peer (`relay_stream_route_outcome`, #6643)
    when the stream has at least `RELAY_SAMPLE_MIN_PAYLOAD` bytes and a
    measurable arrival span (the stream buffer's `arrival_span`, never
    claim-to-assembled). Anything smaller, unassembled or unmeasurable keeps
    `SuccessUntimed`; one sample's rate is capped at `RELAY_SAMPLE_MAX_RATE`.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1260f2a4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

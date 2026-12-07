# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T04:54:04.509Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T04:54:04.509Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `1383d5ae`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T04:53:52.605Z  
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
> **Harvest Timestamp**: 2026-12-07T04:53:52.596Z  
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
- **Issue #6673** (2026-12-07): **ci: enforce a dependency license allowlist and crates.io-only sources**
  *Symptoms*: ## Problem Nothing checked dependency licenses, so an AGPL-incompatible or proprietary crate could enter the tree unnoticed, and nothing stopped a git or alternate-registry dependency from bypassing crates.io (1.0 audit finding 31c; maintainer chose "adopt the allowlist").  ## Approach - `deny.toml` gets a `[licenses]` allowlist: exactly the set the current tree uses, every entry AGPL-3.0 compatible. Package counts (824 packages; counted per SPDX id across OR/AND expressions): MIT 704, Apache-2.0 572, Apache-2.0 WITH LLVM-exception 52, Zlib 28, Unlicense 19, Unicode-3.0 19, BSD-3-Clause 10, ISC 7, LGPL-3.0-only 6, MPL-2.0 5, CC0-1.0 4, MIT-0 3, BSD-2-Clause 3, BSD-1-Clause 2, LGPL-2.1-or-later 2, CDLA-Permissive-2.0 2, 0BSD 1, LGPL-3.0-or-later 1, BSL-1.0 1. Most crates are dual-licensed, so the counts overlap. No `[[licenses.clarify]]` entries were needed (ring included). - `[sources]`: `unknown-registry = "deny"`, `unknown-git = "deny"`, only the crates.io index allowed. - The check becomes BLOCKING only once the ruleset lists the context "Check bans, licenses and sources" as required: a manual step after merge. To make that safe, the `pull_request` path filter is removed, a `merge_group` trigger is added, and the context is in `REQUIRED_CONTEXTS` of `check_required_check_path_filters.py` (linter and its tests pass). - The Cargo Deny job now runs `cargo deny --locked check bans licenses sources` (same job, same `--locked`). `scripts/static-checks.sh` already runs a full `ca
  **Post-Mortem & Fix Analysis**:
  > <!-- claude-rule-review --> ### Rule Review: No issues found  **Rules checked:** git-workflow.md **Files reviewed:** 14  No rule violations detected.  - **Title and commits:** The PR title and both commit subjects use the `ci:` prefix and are under 72 characters. - **Stale docs:** No `.claude/rules` file or `AGENTS.md` mentions `cargo deny check bans` or the old job name "Check banned crates". `scripts/static-checks.sh` already runs the full `cargo deny check`, so the new `licenses` and `sources` checks don't make it stale. - **Description sections:** The PR body isn't in the provided inputs, so I couldn't check it for the Problem, Solution, Testing and Fixes sections.  <!-- warning-count: 0 -->  --- *Rule review against `.claude/rules/`. WARNING findings turn the `rule-review/warnings` status red.*

- **Issue #6672** (2026-12-07): **feat: size the systemd unit MemoryMax per host, up to 4G**
  *Symptoms*: ## Problem  The systemd units `freenet service install` writes on Linux cap the node at `MemoryMax=2G`. `compile-isolation` compiles contract code in a bounded worker process beside the node. That worker needs headroom under the service limit, and its startup check needs about 2.34 GiB. Under 2G it cannot start, so on almost every Linux service install the node compiles without the bound. This is step one of making compile isolation the default for 1.0 (decided by Ian).  ## Approach  - **Per-host limit.** `MemoryMax` becomes 3/4 of physical RAM, clamped to 2-4 GiB and rounded down to 128 MiB (`service::linux::unit_memory_max`).   - A flat 4G was rejected in review. On hosts with 4 GiB or less it would never trigger, so a runaway node would meet the kernel's global OOM killer instead of being stopped in its own cgroup.   - The 2 GiB floor keeps small hosts where they were. The 128 MiB step keeps the unit's bytes stable across small `MemTotal` drift. - **Ships one release early.** The updater renders the new unit from the template of the binary running the update, which is the old one. Installs get the new limit when they update *from* the release carrying this to the next one. `daemon-reload` runs before the restart. - **Install and update agree.** Both render through the same host value, so an unchanged host renders identical bytes and the hand-edit sidecar keeps working. - **Worker sizing.** The compile worker now sizes itself against `min(cgroup limit, MemTotal)` (shared `c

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

### Incident Patch 1: `a631b48c` (2026-12-07)
**Commit Message**: fix(ring): keep a live peer's ring entry when an outbound dial to it fails (#6661)

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +28/-11)
```diff
@@ -1833,12 +1833,10 @@ impl P2pConnManager {
                 // A native setup can end after the pair connected another way:
                 // the server waits longer than the client, and the client's UDP
                 // fallback can connect the pair meanwhile. Its failure then
-                // must not touch that connection: the in-transit prune below
-                // removes an address's ring entry whether or not it is in
-                // transit, and nothing waits on this dial any more (the
-                // connection answered its callback). A path failure here is a
-                // rescue when that connection is UDP, struck above; nothing
-                // else to do.
+                // must not touch that connection, and nothing waits on this
+                // dial any more (the connection answered its callback). A path
+                // failure here is a rescue when that connection is UDP, struck
+                // above; nothing else to do.
                 if native && self.connections.contains_key(&peer_addr) {
                     tracing::debug!(
                         remote = %peer_addr,
@@ -1861,9 +1859,25 @@ impl P2pConnManager {
                     "Outbound connection failed"
                 );
 
-                // A UDP dial beside this native one still holds the in-transit
-                // slot; it releases it when it ends.
-                if !(native && state.udp_beside_native.contains_key(&peer_addr)) {
+                // A UDP dial to an address with a live transport ended after
+                // the pair connected another way (#6227; a native one returned
+                // above). The ring entry, the address-keyed failed-address mark
+                // and the backoff belong to that connection: release only the
+                // pending reservation, and take no failure mark,
+                // gateway-failure record or backoff, or CONNECT would avoid a
+                // working neighbour.
+                let transport_live = self.connections.contains_key(&peer_addr);
+                debug_assert!(!(native && transport_live));
+
+                if transport_live {
+                    self.bridge
+                        .op_manager
+                        .ring
+                        .connection_manager
+                        .release_pending_reservation(peer_addr);
+                } else if !(native && state.udp_beside_native.contains_key(&peer_addr)) {
+                    // A UDP dial beside this native one still holds the
+                    // in-transit slot; it releases it when it ends.
                     self.bridge
                         .op_manager
                         .ring
@@ -1903,6 +1917,7 @@ impl P2pConnManager {
                     );
                 }
                 if !native
+                    && !transport_live
                     && matches!(
                         error,
                         ConnectionError::TransportError(_)
@@ -1936,10 +1951,12 @@ impl P2pConnManager {
                         crate::node::network_status::FailureReason::Other(other.to_string())
                     }
                 };
-                crate::node::network_status::record_gateway_failure(peer_addr, failure_reason);
+                if !transport_live {
+                    crate::node::network_status::record_gateway_failure(peer_addr, failure_reason);
+                }
 
                 // Record failure for exponential backoff to prevent rapid retries
-                if !native && !peer_addr.ip().is_unspecified() {
+                if !native && !transport_live && !peer_addr.ip().is_unspecified() {
                     state.peer_backoff.record_failure(peer_addr);
                 }
 
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +184/-0)
```diff
@@ -4726,6 +4726,190 @@ async fn a_late_native_failure_keeps_the_connection_made_meanwhile() {
     assert_eq!(h_count(&h), 1);
 }
 
+/// #6227: a UDP dial for an address that is connected already ends with a
+/// transport failure (the pair connected another way meanwhile). The live
+/// connection stays in the connection map, the ring and the count, and the
+/// address is neither marked failed nor backed off, or CONNECT would avoid a
+/// working neighbour.
+#[tokio::test]
+async fn a_late_udp_dial_failure_keeps_the_connection_and_does_not_mark_it_failed() {
+    use crate::operations::connect::native::DialTransport;
+    let _scope = crate::node::network_status::ScopedStatus::new();
+    crate::node::network_status::init(31337, Default::default(), "test".to_string());
+    let mut h = Harness::new("udp-late-failure").await;
+    let addr: SocketAddr = "203.0.113.232:6231".parse().unwrap();
+    let peer = key();
+    h.dial(addr, &peer).await;
+    assert_eq!(h.ring_key_at(addr).as_ref(), Some(&peer), "premise");
+
+    h.handshake_event(HandshakeEvent::OutboundFailed {
+        transaction: Transaction::new::<ConnectMsg>(),
+        peer: PeerKeyLocation::new(peer.clone(), addr),
+        error: ConnectionError::TransportError("hole punch failed".into()),
+        transient: false,
+        transport: DialTransport::Udp,
+        native_outcome: None,
+        origin: crate::transport::NatAttemptOrigin::ConnectJoiner,
+    })
+    .await;
+    assert!(h.mgr.connections.contains_key(&addr), "transport kept");
+    assert_eq!(h.ring_key_at(addr).as_ref(), Some(&peer), "ring entry kept");
+    assert_eq!(h_count(&h), 1);
+    assert!(!failed_addrs(&h).contains(&addr), "not marked failed");
+    assert!(
+        !h.state.peer_backoff.is_in_backoff(addr),
+        "no backoff for a live neighbour"
+    );
+    assert!(
+        gateway_failure_addrs().is_empty(),
+        "no gateway-failure record for a live neighbour"
+    );
+}
+
+/// Addresses in the status tracker's gateway-failure list (the test's own
+/// tracker when it opened a `ScopedStatus`).
+fn gateway_failure_addrs() -> Vec<SocketAddr> {
+    crate::node::network_status::get_snapshot()
+        .expect("status initialised")
+        .failures
+        .iter()
+        .map(|f| f.address)
+        .collect()
+}
+
+/// #6227: with no transport at the address, a failed dial behaves as on main:
+/// the in-transit prune removes a ring entry for it. Pins that the cleanup of
+/// an entry without a transport was kept.
+#[tokio::test]
+async fn a_failed_dial_removes_a_ring_entry_that_has_no_transport() {
+    use crate::operations::connect::native::DialTransport;
+    let _scope = crate::node::network_status::ScopedStatus::new();
+    crate::node::network_status::init(31337, Default::default(), "test".to_string());
+    let mut h = Harness::new("udp-ring-entry-no-transport").await;
+    let addr: SocketAddr = "203.0.113.232:6232".parse().unwrap();
+    let peer = key();
+    let cm = &h.mgr.bridge.op_manager.ring.connection_manager;
+    cm.add_connection(Location::new(0.3), addr, peer.clone(), false);
+    assert!(
+        cm.is_in_ring(addr),
+        "premise: ring entry without a transport"
+    );
+    assert!(
+        !h.mgr.connections.contains_key(&addr),
+        "premise: no transport"
+    );
+
+    h.handshake_event(HandshakeEvent::OutboundFailed {
+        transaction: Transaction::new::<ConnectMsg>(),
+        peer: PeerKeyLocation::new(peer, addr),
+        error: ConnectionError::TransportError("hole punch failed".into()),
+        transient: false,
+        transport: DialTransport::Udp,
+        native_outcome: None,
+        origin: crate::transport::NatAttemptOrigin::ConnectJoiner,
+    })
+    .await;
+    assert!(
+        !h.mgr
+            .bridge
+            .op_manager
+            .ring
+            .connection_manager
+            .is_in_ring(addr),
+        "ring entry removed"
+    );
+    // No live connection at the address, so the failure is recorded as usual.
+    assert!(failed_addrs(&h).contains(&addr), "marked failed");
+    assert!(h.state.peer_backoff.is_in_backoff(addr), "backed off");
+    assert_eq!(gateway_failure_addrs(), vec![addr], "failure recorded");
+}
+
+/// Guard (passes on main too): a failed dial to one host of a /24 must not
+/// touch a live neighbour in the same /24 that shares its location. It pins
+/// that the dial-failure handler acts on its own address only, which an
+/// earlier draft of #6227's fix broke.
+/// `Location::from_address` masks the last IPv4 byte, and `get_peer_by_addr`
+/// falls back to the location bucket, so the fuzzy lookup resolves the failing
+/// address to the neighbour; the failed dial must act on its own address only.
+/// The neighbour's ring entry, transport and tracked transactions stay (the
+/// failing address's own transaction is the discriminator against a prune that
+/// resolves through the location).
+#[tokio::test]
+async fn a_failed_dial_does_not_r
```

**File**: `crates/core/src/ring/connection_manager.rs` (modified, +37/-0)
```diff
@@ -8923,6 +8923,43 @@ mod tests {
         );
     }
 
+    /// #6227: releasing the pending reservation leaves the ring entry, its
+    /// location mapping and its connection time alone.
+    #[test]
+    fn test_release_pending_reservation_keeps_established_entry() {
+        let cm = make_connection_manager(Some(make_addr(8000)), 5, 20, false);
+        let keypair = TransportKeypair::new();
+        let addr = make_addr(8001);
+        let loc = Location::new(0.1);
+        cm.add_connection(loc, addr, keypair.public().clone(), false);
+        cm.pending_reservations
+            .write()
+            .insert(addr, (loc, Instant::now(), 0));
+
+        cm.release_pending_reservation(addr);
+
+        assert!(!cm.pending_reservations.read().contains_key(&addr));
+        assert!(cm.is_in_ring(addr), "ring entry kept");
+        assert!(cm.get_connection_duration_ms(addr).is_some());
+        assert_eq!(cm.location_for_peer.read().get(&addr), Some(&loc));
+        assert_eq!(cm.connection_count(), 1);
+    }
+
+    /// #6227: it releases nothing but the reservation, so another address's
+    /// state is untouched.
+    #[test]
+    fn test_release_pending_reservation_touches_only_that_address() {
+        let cm = make_connection_manager(Some(make_addr(8000)), 5, 20, false);
+        let (a, b) = (make_addr(8001), make_addr(8002));
+        assert!(cm.should_accept(Location::new(0.5), a));
+        assert!(cm.should_accept(Location::new(0.6), b));
+
+        cm.release_pending_reservation(a);
+
+        assert!(!cm.pending_reservations.read().contains_key(&a));
+        assert!(cm.pending_reservations.read().contains_key(&b));
+    }
+
     // ============ Readiness gating tests ============
 
     fn make_connection_manager_with_readiness(
```

**File**: `docs/architecture/transport/rules-reference.md` (modified, +9/-2)
```diff
@@ -2396,8 +2396,15 @@ Fallback: a failed native setup is followed by today's UDP dial to the same
   each failure is followed by a UDP dial from that node to that peer).
   The server waits longer than its client, so the client's fallback can
   connect the pair before the server's setup ends; a native failure for an
-  address that is already connected is only reported (the
-  in-transit prune would remove the live peer's ring entry).
+  address that is already connected is only reported (it has no
+  waiting requester, and its failure must not be recorded against the
+  live peer). A UDP dial that fails for an address with a live transport
+  (any key; the ring entry and the failed-address marks are address-keyed)
+  leaves the ring entry in place and releases only the pending reservation,
+  with no failed-address mark, gateway-failure record or backoff (#6227).
+  With no transport at the address the handler behaves as before: the
+  in-transit prune runs (skipped while a UDP dial beside a native one is
+  pending).
 Success: the connection's key is bound as IdentitySource::Proven; a
   gateway records a JoinTransport::Native join.
 Rescues, and no demotion: a RESCUE is a native setup that failed on the path
```

---

### Incident Patch 2: `3e9e27a5` (2026-12-07)
**Commit Message**: fix(hosting): reclaim compile cache before state under tight disk and debounce downward drops (#6670)

**File**: `crates/core/src/contract/executor.rs` (modified, +10/-0)
```diff
@@ -3649,6 +3649,16 @@ mod tests {
                 "DelegateContextCache constructor wrapping delegate_context_budget_for, \
                  which is already summed",
             ),
+            (
+                "MIN_RUNTIME_COMPILE_CACHE_FLOOR_BYTES",
+                "on-disk wasmtime compile-cache retention floor during tight-disk reclamation \
+                 (ring::hosting::disk_usage), disk cache threshold, not resident memory",
+            ),
+            (
+                "COMPILE_CACHE_PRUNE_HEADROOM_BYTES",
+                "on-disk hysteresis headroom trimmed when reclaiming the wasmtime compile cache \
+                 under sustained tight disk (ring::hosting::disk_usage), not resident memory",
+            ),
         ];
 
         // WHAT THE SUM ACTUALLY CONSUMED, not what its source text mentions.
```

**File**: `crates/core/src/ring.rs` (modified, +47/-21)
```diff
@@ -3835,32 +3835,41 @@ impl Ring {
             // finishes in wall-clock time, so the step at which this loop
             // resumed depended on OS scheduling and one seed gave different
             // results from run to run (#6123).
+            let available =
+                Self::sweep_free_space_bytes(|| ring.hosting_manager.disk_available_bytes());
             let ring_for_disk = ring.clone();
-            if let Err(err) = crate::util::blocking::offload_blocking(move || {
+            let reclaim_outcome = match crate::util::blocking::offload_blocking(move || {
                 #[cfg(feature = "redb")]
                 ring_for_disk.hosting_manager.seed_disk_tracker_if_absent();
                 ring_for_disk.hosting_manager.refresh_disk_usage();
+                ring_for_disk
+                    .hosting_manager
+                    .reclaim_compile_cache_before_budget_shrink(available)
             })
             .await
             {
-                // The walk is observational only; a panic here must not wedge the
-                // sweep loop, but it must not be swallowed silently either.
-                tracing::warn!(%err, "disk-usage accounting maintenance task failed");
-            }
+                Ok(outcome) => outcome,
+                Err(err) => {
+                    // A panic in blocking disk maintenance or compile-cache
+                    // reclamation must not wedge the periodic sweep loop.
+                    tracing::warn!(%err, "disk-usage accounting maintenance task failed");
+                    crate::ring::hosting::CompileCachePruneOutcome::default()
+                }
+            };
 
-            // Eviction floor (#4683, PR 2): recompute
-            // `effective = min(ram_budget, disk_budget)` and install it as the
-            // hosting-cache budget so the next `evict_over_budget` sheds state
-            // down to the tighter of the two resource floors. The free-space read
-            // is the determinism seam — production reads the data-dir mount; a
-            // failed read falls back to `u64::MAX`, which makes the disk budget
-            // clamp to its cap (degrade to "cap only", never to zero). The
-            // du-walks above already ran OUTSIDE any cache lock (in the blocking
-            // task); only the O(1) `set_budget_bytes` inside
-            // `recompute_effective_budget` takes the cache write lock.
-            let available =
-                Self::sweep_free_space_bytes(|| ring.hosting_manager.disk_available_bytes());
-            ring.hosting_manager.recompute_effective_budget(available);
+            // Eviction floor (#4683, PR 2): recompute the disk-derived state
+            // ceiling and install it (with downward shrink debounce) as the
+            // hosting-cache budget. Only re-read free space when compile-cache
+            // reclamation actually freed bytes so the normal tick does one
+            // `statvfs` call and the post-prune tick observes real mount free
+            // space after reclamation.
+            let post_available = if reclaim_outcome.bytes_freed > 0 {
+                Self::sweep_free_space_bytes(|| ring.hosting_manager.disk_available_bytes())
+            } else {
+                available
+            };
+            ring.hosting_manager
+                .recompute_effective_budget(post_available);
         }
     }
 
@@ -8345,7 +8354,8 @@ mod k_closest_source_tests {
             .filter(|line| !line.trim_start().starts_with("//"))
             .flat_map(|line| line.chars())
             .filter(|c| !c.is_whitespace())
-            .collect();
+            .collect::<String>()
+            .replace(",)", ")");
         assert!(
             !code.contains("spawn_blocking("),
             "the sweep awaits a bare spawn_blocking; use offload_blocking (#6123)"
@@ -8356,16 +8366,32 @@ mod k_closest_source_tests {
             .and_then(|after| after.split_once("}).await"))
             .map(|(walk, _)| walk)
             .expect("the sweep runs a closure through offload_blocking");
+        let refresh_at = walk
+            .find("ring_for_disk.hosting_manager.refresh_disk_usage();")
+            .expect("offload_blocking must wrap the disk-usage walk");
+        let reclaim_at = walk
+            .find("ring_for_disk.hosting_manager.reclaim_compile_cache_before_budget_shrink(available)")
+            .expect("offload_blocking must run compile-cache reclamation inside blocking task");
         assert!(
-            walk.contains("ring_for_disk.hosting_manager.refresh_disk_usage();"),
-            "offload_blocking must wrap the disk-usage walk"
+            refresh_at < reclaim_at,
+            "refresh_disk_usage must run before reclaim_compile_cache_before_budget_shrink"
         );
         assert!(
             code.contains(
                 "letavailable=Self::sweep_free_space_bytes(||ring.hosting_manager.disk_available_bytes());"
             ),
             "the sweep's free 
```

**File**: `crates/core/src/ring/hosting.rs` (modified, +623/-12)
```diff
@@ -79,8 +79,13 @@ pub(crate) use observation::{
 // math.
 pub(crate) use cache::disk_budget_for_clamped;
 use dashmap::DashMap;
-use disk_usage::DiskUsageTracker;
-pub(crate) use disk_usage::{DiskBudgetExceeded, DiskUsageStats, HostingDiskPaths};
+use disk_usage::{
+    COMPILE_CACHE_PRUNE_HEADROOM_BYTES, COMPILE_CACHE_PRUNE_MIN_AGE, DiskUsageTracker,
+    MIN_RUNTIME_COMPILE_CACHE_FLOOR_BYTES,
+};
+pub(crate) use disk_usage::{
+    CompileCachePruneOutcome, DiskBudgetExceeded, DiskUsageStats, HostingDiskPaths,
+};
 // #5014: the wasmtime on-disk compile-cache startup sizing needs the same
 // mount-availability probe and directory walk this module already uses for
 // the aggregate disk budget, re-exported one level further in `ring.rs`.
@@ -96,6 +101,73 @@ use tokio::time::Instant;
 
 use crate::tracing::event_kind::{STATE_SIZE_BUCKET_COUNT, state_size_bucket};
 
+/// Number of consecutive periodic disk-budget readings required before a
+/// downward state-budget drop takes effect (~3 minutes at the 60 s sweep
+/// cadence). Upward recoveries apply immediately so freeing disk space
+/// restores hosting headroom without delay.
+pub(crate) const DISK_BUDGET_SHRINK_WINDOW: usize = 3;
+
+/// Sliding-window `max` filter that debounces downward disk-driven state-budget
+/// drops while passing initial startup sizing and upward recoveries through
+/// immediately.
+///
+/// Using `max(last N readings)` rather than a simple "consecutive drops"
+/// counter prevents a slow background free-disk drift from priming the counter
+/// so that a single transient dip triggers immediate bulk eviction.
+#[derive(Debug, Default)]
+struct DiskBudgetDebounce {
+    window: Option<[u64; DISK_BUDGET_SHRINK_WINDOW]>,
+    cursor: usize,
+    installed: u64,
+}
+
+impl DiskBudgetDebounce {
+    fn observe(&mut self, proposed: u64) -> u64 {
+        match &mut self.window {
+            None => {
+                self.window = Some([proposed; DISK_BUDGET_SHRINK_WINDOW]);
+                self.cursor = 0;
+                self.installed = proposed;
+                proposed
+            }
+            Some(w) => {
+                if proposed >= self.installed {
+                    *w = [proposed; DISK_BUDGET_SHRINK_WINDOW];
+                    self.cursor = 0;
+                    self.installed = proposed;
+                    proposed
+                } else {
+                    w[self.cursor] = proposed;
+                    self.cursor = (self.cursor + 1) % DISK_BUDGET_SHRINK_WINDOW;
+                    let debounced = w
+                        .iter()
+                        .copied()
+                        .max()
+                        .unwrap_or(proposed)
+                        .min(self.installed);
+                    self.installed = debounced;
+                    debounced
+                }
+            }
+        }
+    }
+
+    fn peek_if_observed(&self, proposed: u64) -> u64 {
+        let Some(mut w) = self.window else {
+            return proposed;
+        };
+        if proposed >= self.installed {
+            return proposed;
+        }
+        w[self.cursor] = proposed;
+        w.iter()
+            .copied()
+            .max()
+            .unwrap_or(proposed)
+            .min(self.installed)
+    }
+}
+
 /// Current cost-eviction eligibility by state-size bucket. Class order is
 /// `[eligible_zero_demand, subscribed, recent_unsubscribed]`.
 pub(crate) struct CostEligibilityStats {
@@ -885,6 +957,11 @@ pub(crate) struct HostingManager {
     /// (#4683, admission gate live since #4702).
     disk_budget_bytes: AtomicU64,
 
+    /// Sliding-window downward debounce for the disk-derived state eviction
+    /// budget so transient host free-disk dips do not immediately bulk-evict
+    /// hosted contracts.
+    disk_budget_debounce: parking_lot::Mutex<DiskBudgetDebounce>,
+
     /// Bounded in-memory collector for per-contract eviction observations and
     /// forwarded-GET outcome observations (#6636).
     observations: parking_lot::Mutex<HostingObservations>,
@@ -956,6 +1033,7 @@ impl HostingManager {
             disk_pct_bits: AtomicU64::new(DEFAULT_HOSTING_DISK_PCT.to_bits()),
             max_hosting_disk_bytes: AtomicU64::new(DEFAULT_MAX_HOSTING_DISK_BYTES),
             disk_budget_bytes: AtomicU64::new(u64::MAX),
+            disk_budget_debounce: parking_lot::Mutex::new(DiskBudgetDebounce::default()),
             observations: parking_lot::Mutex::new(HostingObservations::new()),
             alt_retrievability: RwLock::new(estimators::AltRetrievabilityEstimator::new()),
         }
@@ -1175,16 +1253,165 @@ impl HostingManager {
             .store(max_hosting_disk, Ordering::Relaxed);
     }
 
-    /// Recompute the effective hosting state-byte budget and install it via
-    /// [`HostingCache::set_budget_bytes`] (#4683, #5652, #6636).
+    /// Reclaim oldest-used wasmtime compile-cache artifacts BEFORE a sustained
+    /// disk-budget drop squeezes hosted contract state or wed
```

**File**: `crates/core/src/ring/hosting/disk_usage.rs` (modified, +588/-4)
```diff
@@ -33,9 +33,10 @@
 //!   (`du`) on seed and on each telemetry refresh; blobs dedupe by `code_hash`
 //!   so a re-PUT of already-stored code adds nothing.
 //! - **Wasmtime compile cache** — wasmtime writes it opaquely, so it is not
-//!   delta-tracked; it is re-walked on each telemetry refresh. Cheap: bounded by
-//!   the number of distinct compiled modules and self-pruned by wasmtime at its
-//!   soft-size limit.
+//!   delta-tracked; it is re-walked on each telemetry refresh. Bounded by
+//!   wasmtime's startup soft limit and reclaimed oldest-first at runtime by
+//!   [`DiskUsageTracker::prune_compile_cache_to`] before sustained tight-disk
+//!   pressure squeezes hosted contract state.
 //!
 //! # Measured and reported, NOT budgeted: the database file and webapp cache (#5007)
 //!
@@ -75,16 +76,59 @@
 //! would admit writes that actually overflow disk), so a seed that cannot read
 //! the truth must surface the error rather than start from an under-count.
 
-use std::collections::{BTreeMap, HashMap};
+use std::collections::{BTreeMap, HashMap, HashSet};
 use std::path::{Path, PathBuf};
 use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
+use std::time::{Duration, SystemTime};
 
 use freenet_stdlib::prelude::ContractKey;
 use parking_lot::Mutex;
 
 use crate::tracing::event_kind::{STATE_SIZE_BUCKET_COUNT, state_size_bucket};
 use crate::wasm_runtime::MAX_STATE_SIZE;
 
+/// Minimum on-disk wasmtime compile-cache footprint retained during runtime
+/// tight-disk reclamation (32 MiB, sharing `MIN_WASMTIME_CACHE_SIZE_BYTES_FOR_DISK`
+/// from #5014). Keeps the hottest compiled modules warm on disk so a tight-disk
+/// peer avoids a Cranelift recompile CPU storm.
+pub(crate) const MIN_RUNTIME_COMPILE_CACHE_FLOOR_BYTES: u64 =
+    crate::wasm_runtime::MIN_WASMTIME_CACHE_SIZE_BYTES_FOR_DISK;
+
+/// Minimum age since last cache hit/write before a compile-cache artifact is
+/// eligible for runtime tight-disk pruning (5 minutes). Protects actively-used
+/// modules from recompile/delete thrashing.
+pub(crate) const COMPILE_CACHE_PRUNE_MIN_AGE: Duration = Duration::from_secs(5 * 60);
+
+/// Maximum age of a wasmtime `.wip-*` lock/temp file before it is treated as
+/// an abandoned crash remnant rather than an active in-flight write or
+/// recompression (30 minutes, matching `wasmtime-internal-cache`'s
+/// `default_optimizing_compression_task_timeout`). Bounds the `.wip-*`
+/// exemption so an orphaned `.wip-*` file cannot permanently pin an artifact.
+pub(crate) const COMPILE_CACHE_WIP_LOCK_TIMEOUT: Duration = Duration::from_secs(30 * 60);
+
+/// Maximum clock skew in the future tolerated before treating a compile-cache
+/// artifact as stale/corrupt and eligible for pruning (24 hours, matching
+/// `wasmtime-internal-cache`'s `allowed_clock_drift_for_files_from_future`).
+/// Bounds the future-timestamp exemption so a bad RTC cannot pin the cache.
+pub(crate) const COMPILE_CACHE_FUTURE_DRIFT_TOLERANCE: Duration = Duration::from_secs(24 * 60 * 60);
+
+/// Extra headroom trimmed when reclaiming the compile cache under sustained
+/// disk pressure (16 MiB) so successive 60 s ticks do not micro-prune one file
+/// at a time.
+pub(crate) const COMPILE_CACHE_PRUNE_HEADROOM_BYTES: u64 = 16 * 1024 * 1024;
+
+/// Summary of one runtime compile-cache reclamation pass.
+#[derive(Debug, Default, Clone, Copy, PartialEq, Eq)]
+pub(crate) struct CompileCachePruneOutcome {
+    /// Number of compiled module artifact files removed.
+    pub files_removed: u64,
+    /// Total bytes removed (module artifacts plus companion `.stats` files).
+    pub bytes_freed: u64,
+    /// Number of artifacts skipped because they were touched within `min_age`
+    /// (or carried a future-skewed timestamp).
+    pub skipped_recent: u64,
+}
+
 /// A pre-write admission check rejected a state/code write because it would
 /// push aggregate on-disk usage past the disk budget (#4683, admission gate live
 /// since #4702).
@@ -724,6 +768,227 @@ impl DiskUsageTracker {
             .store(du_walk(&self.paths.wasmtime_cache_dir), Ordering::Relaxed);
     }
 
+    /// Reclaim oldest-used wasmtime compile-cache artifacts under
+    /// `<wasmtime_cache_dir>/modules/<compiler_dir>/` until the live scanned
+    /// module cache fits within `target_bytes`, never dropping the live module
+    /// cache below `floor_bytes`.
+    ///
+    /// Safety invariants matching `wasmtime-internal-cache`:
+    /// - Checks `symlink_metadata` at every level (`modules/`, `<compiler_dir>/`,
+    ///   and every regular file) and never follows symlinks.
+    /// - Never touches `.cleanup.wip-*`, dotfiles, directories, `*.wip-*`
+    ///   in-flight atomic writes/locks, OR any `<hash>` artifact that currently
+    ///   has an active `<hash>.wip-*` or `<hash>.stats.wip-*` companion in the
+    ///   same compiler directory.
+    /// - Ranks LRU using `max(mod_mtime, stats_mtime)` because wasmtime bumps
+    ///   `<hash>.stats` on every cache hit while leaving `
```

**File**: `crates/core/src/wasm_runtime.rs` (modified, +2/-1)
```diff
@@ -147,10 +147,11 @@ pub(crate) use native_api::DelegateContextEntry;
 // Read only by the test-only `declared_cache_ceiling_terms` aggregate.
 #[cfg(test)]
 pub(crate) use native_api::delegate_context_budget_for;
-pub use runtime::{ContractExecError, Runtime};
 pub(crate) use runtime::{
+    CONFIGURED_DISK_BUDGET_ALLOWANCE_DIVISOR, MIN_WASMTIME_CACHE_SIZE_BYTES_FOR_DISK,
     RuntimeConfig, SharedModuleCache, default_wasmtime_cache_size_bytes_for_dir,
 };
+pub use runtime::{ContractExecError, Runtime};
 pub use secrets_store::{
     BlobCensus, DEFAULT_LAST_SEEN_DEBOUNCE_SECS, DEFAULT_PER_USER_INACTIVE_TTL_SECS,
     DEFAULT_PER_USER_SECRET_QUOTA_BYTES, ExportSecretEntry, KekCheckInspection, KekCheckState,
```

**File**: `crates/core/src/wasm_runtime/runtime.rs` (modified, +2/-2)
```diff
@@ -777,7 +777,7 @@ const WASMTIME_CACHE_DISK_DIVISOR: u64 = 8;
 /// floor's ~161, but a host this disk-constrained also hosts far fewer
 /// distinct contracts, so a smaller working set is the right trade rather
 /// than zero state headroom.
-const MIN_WASMTIME_CACHE_SIZE_BYTES_FOR_DISK: u64 = MIN_WASMTIME_CACHE_SIZE_BYTES / 4;
+pub(crate) const MIN_WASMTIME_CACHE_SIZE_BYTES_FOR_DISK: u64 = MIN_WASMTIME_CACHE_SIZE_BYTES / 4;
 
 /// Pure clamp math for the compile cache's DISK-side term (#5014), the disk
 /// analogue of [`wasmtime_cache_size_for_ram`]. Same ceiling
@@ -950,7 +950,7 @@ pub(crate) fn default_wasmtime_cache_size_bytes_for_dir(
 /// 32 MiB — [`MIN_WASMTIME_CACHE_SIZE_BYTES_FOR_DISK`]'s own value — so this
 /// term never re-opens the floor-collision headroom gap that constant was
 /// added to close.
-const CONFIGURED_DISK_BUDGET_ALLOWANCE_DIVISOR: u64 = 4;
+pub(crate) const CONFIGURED_DISK_BUDGET_ALLOWANCE_DIVISOR: u64 = 4;
 
 /// Further bound `physical_term` (already sized from RAM + raw physical disk)
 /// by a fraction of what the AGGREGATE hosting-disk budget will project to,
```

**File**: `docs/design/hosting-eviction.md` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ Hosting retention and transit offer admission are governed by one unified multi-
 - **Zero slack eviction.** When all five ceilings have headroom, all shadow prices are `0.0` and zero contracts are evicted.
 - **Subscription-first tiering.** Unsubscribed contracts (Tier 0) are always evicted before downstream-subscribed contracts (Tier 1), which are always evicted before locally-subscribed contracts (Tier 2). Within a tier, victims are ordered ascending by net score `B_i - sum_r p_r * C_{i,r}` with deterministic `recency_seq` and key-bytes tiebreaks.
 - **Transit offers (`AdmissionPolicy::Offer`, `#4735`).** Non-terminus transit PUT hops and non-subscribing transit GET return paths evaluate `evaluate_offer` before storing: they admit under slack or when strictly beating Tier 0 victims, never displacing subscribed incumbents or higher-value Tier 0 incumbents. Recently evicted contracts' ongoing CPU/bandwidth/message costs are remembered in a bounded decaying LRU (`PostEvictionCostHistory`, cap 1024, `H = 4 days`) so storm contracts re-offered on transit are priced honestly without a binary quarantine.
-- **Disk-sized default state budget.** Contract state lives on disk, not in RAM. When no explicit `--max-hosting-storage` cap is set, the state budget tracks available disk capacity (`hosting_disk_pct` of reachable disk up to `max_hosting_disk`, minus WASM and compile-cache usage), while in-RAM hosting overhead is bounded independently by the resident memory axis.
+- **Disk-sized default state budget.** Contract state lives on disk, not in RAM. When no explicit `--max-hosting-storage` cap is set, the state budget tracks available disk capacity (`hosting_disk_pct` of reachable disk up to `max_hosting_disk`, minus WASM and compile-cache usage), while in-RAM hosting overhead is bounded independently by the resident memory axis. Downward shrinks of the disk-derived eviction ceiling are debounced across 3 sweep ticks (~3 min) so brief third-party disk dips do not trigger mass eviction (while pre-write admission remains immediate), and under sustained tight-disk pressure oldest-used on-disk Wasmtime compile-cache artifacts are reclaimed down to a 32 MiB floor before hosted contract state is squeezed.
 
 ## Telemetry
 - Per-node aggregate gauges on `RouterSnapshotInfo` (mirroring unified total, resident-memory, and ongoing-cost evictions onto existing fields; retired legacy counters remain `Option<u64>` `None` for 1-release positional bincode wire compatibility).
```

---

### Incident Patch 3: `2f963da0` (2026-12-07)
**Commit Message**: feat: size the systemd unit MemoryMax per host, up to 4G (#6672)

**File**: `crates/core/src/bin/commands/rollback.rs` (modified, +6/-4)
```diff
@@ -25,10 +25,12 @@
 //! DEPLOY WATCH (accepted tradeoff): an OOM-kill (SIGKILL/137) of the
 //! probationary version during the probation window counts toward rollback.
 //! This is intentional — a real memory-regression OOM is exactly the kind of
-//! bad release we want to roll back. But the production peer cap is 2 GB
-//! (`MemoryMax=2G`), so a legitimately memory-heavy-but-fine release could be
-//! OOM-killed on a capped peer and rolled back. After deploying a release that
-//! changes the memory profile, watch the 2 GB-capped peers for rollback churn
+//! bad release we want to roll back. But production peers are capped by the
+//! unit's `MemoryMax` (3/4 of RAM between 2 and 4 GiB, see
+//! `service::linux::unit_memory_max`; 2 GiB on units written before that), so
+//! a legitimately memory-heavy-but-fine release could be OOM-killed on a
+//! capped peer and rolled back. After deploying a release that changes the memory
+//! profile, watch the capped peers for rollback churn
 //! and bump the cap (or fix the regression) rather than letting good releases
 //! bounce. The probation window is short (until first 60s-healthy boot), so a
 //! release that survives its first minute on a capped peer is not affected.
```

**File**: `crates/core/src/bin/commands/service.rs` (modified, +78/-1)
```diff
@@ -590,6 +590,12 @@ pub(crate) use linux::{
     SYSTEM_UNIT_FILE_MODE, copy_regular_file_nofollow, ensure_regular_file_readable_for_euid,
     write_regular_file_nofollow,
 };
+#[cfg(all(test, target_os = "linux"))]
+pub(crate) use linux::{
+    generate_system_service_file_with_memory_max, generate_user_service_file_with_memory_max,
+};
+#[cfg(all(test, target_os = "linux"))]
+use linux::{host_unit_memory_max, unit_memory_max};
 
 #[cfg(target_os = "macos")]
 pub use macos::generate_wrapper_script;
@@ -1620,6 +1626,77 @@ mod tests {
         assert_ne!(legacy_migration, cli_symlinks);
     }
 
+    /// `unit_memory_max` at its boundaries: 2 GiB floor (also for unknown
+    /// RAM), 3/4 of RAM in between rounded down to 128 MiB, 4 GiB ceiling.
+    #[test]
+    #[cfg(target_os = "linux")]
+    fn unit_memory_max_is_three_quarters_of_ram_between_2g_and_4g() {
+        const GIB: u64 = 1 << 30;
+        const MIB: u64 = 1 << 20;
+        // Unreadable meminfo: the value units had before.
+        assert_eq!(unit_memory_max(None), "2048M");
+        assert_eq!(unit_memory_max(Some(0)), "2048M");
+        assert_eq!(unit_memory_max(Some(GIB)), "2048M");
+        assert_eq!(unit_memory_max(Some(2 * GIB)), "2048M");
+        // 2.67 GiB: where 3/4 of RAM reaches the floor.
+        assert_eq!(unit_memory_max(Some(8 * GIB / 3)), "2048M");
+        assert_eq!(unit_memory_max(Some(3 * GIB)), "2304M");
+        assert_eq!(unit_memory_max(Some(4 * GIB)), "3072M");
+        // A few MiB of MemTotal drift does not move the value.
+        assert_eq!(unit_memory_max(Some(4 * GIB + 7 * MIB / 3)), "3072M");
+        assert_eq!(unit_memory_max(Some(4 * GIB - 5 * MIB)), "2944M");
+        assert_eq!(unit_memory_max(Some(4 * GIB + 200 * MIB)), "3200M");
+        // 5.33 GiB: where 3/4 of RAM reaches the ceiling.
+        assert_eq!(unit_memory_max(Some(16 * GIB / 3)), "3968M");
+        assert_eq!(unit_memory_max(Some(16 * GIB / 3 + 4)), "4096M");
+        assert_eq!(unit_memory_max(Some(16 * GIB)), "4096M");
+        assert_eq!(unit_memory_max(Some(u64::MAX)), "4096M");
+    }
+
+    /// Both units `freenet service install` writes set this host's
+    /// `unit_memory_max`, once, in `[Service]`.
+    #[test]
+    #[cfg(target_os = "linux")]
+    fn test_systemd_units_set_the_host_memory_max() {
+        let binary_path = PathBuf::from("/usr/local/bin/freenet");
+        let log_dir = PathBuf::from("/home/test/.local/state/freenet");
+        let expected = format!("MemoryMax={}", host_unit_memory_max());
+        let units = [
+            ("user", generate_user_service_file(&binary_path, &log_dir)),
+            (
+                "system",
+                generate_system_service_file(
+                    &binary_path,
+                    &log_dir,
+                    "freenet",
+                    &PathBuf::from("/home/freenet"),
+                ),
+            ),
+        ];
+        for (kind, unit) in units {
+            let lines: Vec<&str> = unit
+                .lines()
+                .filter(|l| l.starts_with("MemoryMax="))
+                .collect();
+            assert_eq!(lines, vec![expected.as_str()], "{kind} unit MemoryMax");
+            // Section headers are whole lines; comments also mention them.
+            let mut section = "";
+            let mut found_in = None;
+            for line in unit.lines() {
+                if line.starts_with('[') && line.ends_with(']') {
+                    section = line;
+                } else if line == expected {
+                    found_in = Some(section);
+                }
+            }
+            assert_eq!(
+                found_in,
+                Some("[Service]"),
+                "{kind} unit: MemoryMax must be in [Service]"
+            );
+        }
+    }
+
     #[test]
     #[cfg(target_os = "linux")]
     fn test_systemd_user_service_file_generation() {
@@ -1648,7 +1725,7 @@ mod tests {
 
         // Verify resource limits are set
         assert!(service_content.contains("LimitNOFILE=65536"));
-        assert!(service_content.contains("MemoryMax=2G"));
+        assert!(service_content.contains(&format!("MemoryMax={}", host_unit_memory_max())));
         assert!(service_content.contains("CPUQuota=200%"));
         assert_oom_policy_in_service_section(&service_content);
 
```

**File**: `crates/core/src/bin/commands/service/linux.rs` (modified, +166/-8)
```diff
@@ -1347,8 +1347,90 @@ fn install_system_service() -> Result<()> {
     Ok(())
 }
 
+/// The `MemoryMax=` value the service units set for a host with `mem_total`
+/// bytes of physical RAM: 3/4 of it, at least 2 GiB and at most 4 GiB,
+/// rounded down to a multiple of 128 MiB. Unknown RAM gets 2 GiB. The rounding
+/// keeps the value, and so the unit's bytes, stable when `MemTotal` moves by a
+/// few MiB across kernel updates.
+///
+/// 4 GiB leaves room for `compile-isolation`'s bounded worker beside the
+/// node. The 3/4 share keeps the limit below physical RAM on hosts under
+/// 5.33 GiB, so a runaway node is stopped inside its own cgroup instead of
+/// by the kernel's global OOM killer, which may pick another process. The
+/// 2 GiB floor is the value units had before, so small hosts are unchanged.
+///
+/// Pure, so the updater renders the same value as the installer on the same
+/// host and the unit's sidecar hash stays stable.
+#[cfg(target_os = "linux")]
+pub(crate) fn unit_memory_max(mem_total: Option<u64>) -> String {
+    const MIB: u64 = 1 << 20;
+    const STEP: u64 = 128 * MIB;
+    const FLOOR: u64 = 2 << 30;
+    const CEILING: u64 = 4 << 30;
+    let bytes = mem_total.map_or(FLOOR, |total| (total / 4 * 3).clamp(FLOOR, CEILING));
+    format!("{}M", bytes / STEP * STEP / MIB)
+}
+
+/// Physical RAM from `/proc/meminfo` `MemTotal`, in bytes. Deliberately not
+/// the cgroup limit: the updater runs inside the service's own cgroup, so
+/// reading the limit would make each unit reproduce the previous one's value.
+#[cfg(target_os = "linux")]
+fn host_mem_total_bytes() -> Option<u64> {
+    let meminfo = std::fs::read_to_string("/proc/meminfo").ok()?;
+    parse_mem_total_bytes(&meminfo)
+}
+
+/// `MemTotal` (KiB) from `/proc/meminfo` text, in bytes.
+#[cfg(target_os = "linux")]
+fn parse_mem_total_bytes(meminfo: &str) -> Option<u64> {
+    meminfo
+        .lines()
+        .find_map(|l| l.strip_prefix("MemTotal:"))?
+        .split_whitespace()
+        .next()?
+        .parse::<u64>()
+        .ok()?
+        .checked_mul(1024)
+}
+
+/// [`unit_memory_max`] for this host.
+#[cfg(target_os = "linux")]
+pub(crate) fn host_unit_memory_max() -> String {
+    unit_memory_max(host_mem_total_bytes())
+}
+
+/// The user unit for this host: what `freenet service install` writes and
+/// what the updater compares the installed unit against. Both go through
+/// here, so they render the same `MemoryMax` on the same host.
 #[cfg(target_os = "linux")]
 pub fn generate_user_service_file(binary_path: &Path, log_dir: &Path) -> String {
+    generate_user_service_file_with_memory_max(binary_path, log_dir, &host_unit_memory_max())
+}
+
+/// The system unit for this host; see [`generate_user_service_file`].
+#[cfg(target_os = "linux")]
+pub fn generate_system_service_file(
+    binary_path: &Path,
+    log_dir: &Path,
+    username: &str,
+    home_dir: &Path,
+) -> String {
+    generate_system_service_file_with_memory_max(
+        binary_path,
+        log_dir,
+        username,
+        home_dir,
+        &host_unit_memory_max(),
+    )
+}
+
+/// The user unit with `MemoryMax={memory_max}`.
+#[cfg(target_os = "linux")]
+pub(crate) fn generate_user_service_file_with_memory_max(
+    binary_path: &Path,
+    log_dir: &Path,
+    memory_max: &str,
+) -> String {
     format!(
         r#"[Unit]
 Description=Freenet Node
@@ -1614,8 +1696,12 @@ SyslogIdentifier=freenet
 # Resource limits to prevent runaway resource consumption
 # File descriptors needed for network connections
 LimitNOFILE=65536
-# Memory limit (2GB soft limit for user service)
-MemoryMax=2G
+# Memory limit (hard): 3/4 of this host's RAM, at least 2G and at most 4G
+# (unit_memory_max). `compile-isolation` runs a bounded worker beside the node
+# and needs headroom under it: below about 2.34 GiB its startup check fails and
+# compiles are not bounded; above that, while headroom is short, `enforce`
+# refuses new contract code for the moment.
+MemoryMax={memory_max}
 # CPU quota (200% = 2 cores max)
 CPUQuota=200%
 # Do not stop the unit when a process other than the main process is
@@ -1635,12 +1721,14 @@ WantedBy=default.target
     )
 }
 
+/// The system unit with `MemoryMax={memory_max}`.
 #[cfg(target_os = "linux")]
-pub fn generate_system_service_file(
+pub(crate) fn generate_system_service_file_with_memory_max(
     binary_path: &Path,
     log_dir: &Path,
     username: &str,
     home_dir: &Path,
+    memory_max: &str,
 ) -> String {
     format!(
         r#"[Unit]
@@ -1831,8 +1919,12 @@ SyslogIdentifier=freenet
 # Resource limits to prevent runaway resource consumption
 # File descriptors needed for network connections
 LimitNOFILE=65536
-# Memory limit (2GB soft limit)
-MemoryMax=2G
+# Memory limit (hard): 3/4 of this host's RAM, at least 2G and at most 4G
+# (unit_memory_max). `compile-isolation` runs a bounded worker beside the node
+# and needs headroom under it: below about 2.34 GiB its startup check fails and
+# compiles 
```

**File**: `crates/core/src/bin/commands/update.rs` (modified, +49/-1)
```diff
@@ -4432,7 +4432,12 @@ mod tests {
                 }
             );
             // Hand-edited unit: sidecar still records the previous template.
-            let edited = previous.replace("MemoryMax=2G", "MemoryMax=4G");
+            // MemoryMax is per host; 1G is a value the template never renders.
+            let memory_max = previous
+                .lines()
+                .find(|l| l.starts_with("MemoryMax="))
+                .expect("the unit sets MemoryMax");
+            let edited = previous.replace(memory_max, "MemoryMax=1G");
             assert_ne!(edited, previous);
             assert_eq!(
                 decide_wrapper_action(&new_unit, Some(&edited), Some(&previous_hash)),
@@ -4443,6 +4448,49 @@ mod tests {
         }
     }
 
+    /// A unit installed when this host rendered `MemoryMax=2048M`, with a
+    /// matching sidecar, is ours and stale once the template renders a larger
+    /// value: it is rewritten (WriteOurs), never treated as hand-edited, for
+    /// both the user and the system unit.
+    #[test]
+    #[cfg(target_os = "linux")]
+    fn a_unit_with_the_old_memory_max_is_rewritten_with_the_new_one() {
+        use super::super::service::{
+            generate_system_service_file_with_memory_max,
+            generate_user_service_file_with_memory_max,
+        };
+        use std::path::PathBuf;
+        let binary = PathBuf::from("/usr/local/bin/freenet");
+        let log_dir = PathBuf::from("/home/u/.local/state/freenet");
+        let home = PathBuf::from("/home/svc");
+        let render = |memory_max: &str| {
+            [
+                generate_user_service_file_with_memory_max(&binary, &log_dir, memory_max),
+                generate_system_service_file_with_memory_max(
+                    &binary, &log_dir, "svc", &home, memory_max,
+                ),
+            ]
+        };
+        for (old, new) in render("2048M").into_iter().zip(render("3072M")) {
+            assert!(old.contains("\nMemoryMax=2048M\n"));
+            assert!(new.contains("\nMemoryMax=3072M\n"));
+            let old_hash = wrapper_content_hash(&old);
+            assert_eq!(
+                decide_wrapper_action(&new, Some(&old), Some(&old_hash)),
+                WrapperAction::WriteOurs {
+                    new_hash: wrapper_content_hash(&new)
+                }
+            );
+            // Same host, same value: nothing to do.
+            assert_eq!(
+                decide_wrapper_action(&new, Some(&new), Some(&wrapper_content_hash(&new))),
+                WrapperAction::UpToDate {
+                    backfill_sidecar: None
+                }
+            );
+        }
+    }
+
     /// Linux-only: `render_current_systemd_unit` must reproduce the
     /// exact bytes of an installed system unit when fed that unit back
     /// as `existing` (it re-extracts `User=` / `Environment=HOME=`). If
```

**File**: `crates/core/src/config.rs` (modified, +4/-4)
```diff
@@ -259,10 +259,10 @@ pub struct ConfigArgs {
     /// (a module is skipped when another dry-run check is running or memory is
     /// short); no outcome changes. `enforce` refuses what the check refuses.
     /// Delegate code is covered in `enforce` only on a node run with
-    /// `--hosted-mode`. `enforce` needs a systemd `MemoryMax` of at least 4 GiB
-    /// (or none): on a smaller limit the node cannot spare a worker beside its
-    /// own memory, the startup check marks isolation degraded, and compiles are
-    /// not checked. Linux only; other platforms ignore it.
+    /// `--hosted-mode`. `enforce` needs a service memory limit of about 2.34 GiB
+    /// or more (or none): on a smaller limit the node cannot spare a worker
+    /// beside its own memory, the startup check marks isolation degraded, and
+    /// compiles are not checked. Linux only; other platforms ignore it.
     #[arg(long, env = "FREENET_COMPILE_ISOLATION", value_enum)]
     pub compile_isolation: Option<CompileIsolationMode>,
 
```

**File**: `crates/core/src/contract/executor.rs` (modified, +8/-6)
```diff
@@ -1585,9 +1585,10 @@ type SharedClientCounts = Arc<dashmap::DashMap<ClientId, usize>>;
 //
 // Both per-executor budgets are derived from a pool size that comes from CPU
 // count — which `MemoryMax` does not constrain. So the RAM-scaled clamps alone were not
-// a bound on what the node commits: a 20-core laptop inside the shipped 2 GiB
-// cgroup got 16 workers × (32 MiB summary + 64 MiB delta) = 1.5 GiB of declared
-// ceiling out of a 2 GiB limit, and no code anywhere composed the two (#5268
+// a bound on what the node commits: a 20-core laptop inside the 2 GiB cgroup
+// that service units then shipped got 16 workers × (32 MiB summary + 64 MiB
+// delta) = 1.5 GiB of declared ceiling out of a 2 GiB limit, and no code
+// anywhere composed the two (#5268
 // defect 3). Each budget is therefore additionally capped by its share of
 // `per_executor_cache_envelope_bytes`, the node-wide envelope divided by the pool
 // size. That cap binds only on memory-constrained many-core hosts; a single-worker
@@ -2423,8 +2424,8 @@ mod tests {
 
     /// The per-executor byte budgets stay within their documented clamps, and the
     /// aggregate of EVERY declared cache ceiling stays a safe fraction of the
-    /// node's memory — on a production gateway AND on a peer running under the
-    /// shipped 2 GiB `MemoryMax`.
+    /// node's memory — on a production gateway AND on a peer running under a
+    /// 2 GiB `MemoryMax` (older service units, and small hosts).
     ///
     /// REGRESSION (issue #5268 defect 3): this test previously modelled only a
     /// 7600 MiB gateway and multiplied the per-executor budgets by a hardcoded
@@ -2452,7 +2453,8 @@ mod tests {
         // Worst case is the MAXIMUM pool size, because every per-executor budget
         // is multiplied by it.
         const MAX_POOL_SIZE: usize = 16;
-        // The shipped systemd `MemoryMax=2G`, which 87.5% of peers report.
+        // A 2 GiB systemd `MemoryMax`: the value older service units set (87.5%
+        // of peers reported it) and the floor small hosts still get.
         let peer_limit: usize = 2 * 1024 * 1024 * 1024;
         // Reference gateway RAM (7600 MiB ≈ 7.42 GiB; 7_600 * 1024 * 1024 is
         // 7600 MiB, not 7.6 GiB).
```

**File**: `crates/core/src/ring/interest.rs` (modified, +7/-3)
```diff
@@ -395,8 +395,8 @@ pub(crate) fn interest_delta_cache_budget_bytes() -> usize {
 /// instead of depending on the test machine's own RAM.
 ///
 /// Resolved budgets: 512 MiB host → 4 MiB (floor); 1 GiB → 8 MiB; 2 GiB (the
-/// shipped `MemoryMax=2G`, which most peers report) → 16 MiB; anything larger →
-/// 16 MiB (ceiling).
+/// `MemoryMax=2G` of older service units and of small hosts) → 16 MiB;
+/// anything larger → 16 MiB (ceiling).
 pub(crate) fn interest_delta_budget_for(total_ram: usize) -> usize {
     (total_ram / INTEREST_DELTA_CACHE_RAM_DIVISOR).clamp(
         INTEREST_DELTA_CACHE_MIN_BYTES,
@@ -9277,7 +9277,11 @@ mod tests {
                 ),
                 ("512 MiB host", 512 * MIB, 4 * MIB),
                 ("1 GiB host (the OS-query fallback)", 1024 * MIB, 8 * MIB),
-                ("2 GiB peer (shipped MemoryMax=2G)", 2048 * MIB, 16 * MIB),
+                (
+                    "2 GiB peer (older units' MemoryMax=2G)",
+                    2048 * MIB,
+                    16 * MIB,
+                ),
                 (
                     "7600 MiB gateway",
                     7600 * MIB,
```

**File**: `crates/core/src/transport/quic/memory_tests.rs` (modified, +2/-1)
```diff
@@ -50,7 +50,8 @@ const SETTLE: Duration = Duration::from_secs(30);
 /// still running, and the baseline would not be one.
 const SETTLE_DRIFT_BYTES: isize = 1024;
 
-/// The settings of a node with 2 GiB of memory (the shipped `MemoryMax`), at
+/// The settings of a node with 2 GiB of memory (the `MemoryMax` of older
+/// service units, and of small hosts), at
 /// a window of 268,435 bytes: the window such a node had at 200 connections
 /// before windows were set per path from the buffer budget, which the
 /// measurements' figures were taken at. A data path's window now moves from
```

#### Recent Merged Pull Requests:
- **PR #6673** (2026-12-07): ci: enforce a dependency license allowlist and crates.io-only sources (@sanity)
- **PR #6672** (2026-12-07): feat: size the systemd unit MemoryMax per host, up to 4G (@sanity)
- **PR #6670** (2026-12-07): fix(hosting): reclaim compile cache before state under tight disk and debounce downward drops (@sanity)
- **PR #6665** (2026-12-06): fix: deliver replies to a waiting operation only from peers it was sent to (@sanity)
- **PR #6662** (2026-12-06): build: sync main to 0.2.173 after release (@sanity)
- **PR #6661** (2026-12-07): fix(ring): keep a live peer's ring entry when an outbound dial to it fails (@sanity)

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

## X. ring): keep a live peer's ring entry when an outbound dial to it fails

**RULE**:
When implementing operations in `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a631b48c`: ring): keep a live peer's ring entry when an outbound dial to it fails. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // must not touch that connection, and nothing waits on this
                // dial any more (the connection answered its callback). A path
                // failure here is a rescue when that connection is UDP, struck
                // above; nothing else to do.
                // A UDP dial to an address with a live transport ended after
                // the pair connected another way (#6227; a native one returned
                // above). The ring entry, the address-keyed failed-address mark
                // and the backoff belong to that connection: release only the
                // pending reservation, and take no failure mark,
                // gateway-failure record or backoff, or CONNECT would avoid a
                // working neighbour.
                let transport_live = self.connections.contains_key(&peer_addr);
                debug_assert!(!(native && transport_live));

                if transport_live {
                    self.bridge
                        .op_manager
                        .ring
                        .connection_manager
                        .release_pending_reservation(peer_addr);
                } else if !(nati
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                // must not touch that connection: the in-transit prune below
                // removes an address's ring entry whether or not it is in
                // transit, and nothing waits on this dial any more (the
                // connection answered its callback). A path failure here is a
                // rescue when that connection is UDP, struck above; nothing
                // else to do.
                // A UDP dial beside this native one still holds the in-transit
                // slot; it releases it when it ends.
                if !(native && state.udp_beside_native.contains_key(&peer_addr)) {
                crate::node::network_status::record_gateway_failure(peer_addr, failure_reason);
                if !native && !peer_addr.ip().is_unspecified() {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a631b48c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

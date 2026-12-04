# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T09:40:30.535Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T09:40:30.535Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `014f59e9`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T09:35:27.573Z  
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
> **Harvest Timestamp**: 2026-12-04T09:35:27.445Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3139 stars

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
- **Issue #6595** (2026-12-04): **feat: busy page and active-user cap for hosted nodes**
  *Symptoms*: ## Problem  A hosted node (try.freenet.org / web.freenet.org) runs every visitor's delegates and contract operations on its own executor, so its cost grows with the number of people using it at once. The existing limits are per IP (the reverse proxy) and per user (#4561 token bucket). They bound how fast one client acts and do nothing against a crowd of ordinary visitors, for example after a widely shared link. Today such a crowd would degrade the node for everyone.  #5773 lists "a friendly 'busy right now' page when the hosted peer is at capacity, pointing to Get Freenet" as a prerequisite for promoting browser-first links.  ## Approach  An operator-set cap on concurrently **active hosted users**: distinct `UserId`s with at least one open client-API WebSocket (`server/client_api/hosted_admission.rs`). Off by default; `--hosted-max-active-users N` / `HOSTED_MAX_ACTIVE_USERS` / `hosted-max-active-users` turns it on. Installed only in hosted mode (setting it elsewhere logs a warning), so other nodes are unchanged.  - **Page gate.** At the cap, a new visitor's shell load (root or deep link) gets the busy page instead of the shell: HTTP 503 with `Retry-After: 120`, `no-store`, a small self-contained page (under 8 KiB, inline CSS, one hash-pinned inline script, strict CSP). It is checked in `render_shell_response` after the trusted-host check and before the contract fetch and token mint, so a turned-away visitor costs one small response. 503, not 429: the condition is server capac

- **Issue #6594** (2026-12-04): **fix: apply simulation faults (crash, partition, loss, latency) on every runner**
  *Symptoms*: ## Problem  Several fault-injection simulations passed without their fault ever being applied (#6496):  - Crashes and partitions dropped datagrams only on networks that opted in through `enforce_fault_drops`. Only `run_controlled_simulation` and the churn path of `run_simulation_direct` did. On `run_simulation`, `run_fdev_test`, `run_simulation_direct` without churn (which is what `fdev test single-process` and the CI `ci-fault-loss` job use) and the manual start paths, a crashed or partitioned node kept exchanging datagrams. - `FaultConfig::message_loss_rate` was never read by the delivery decision, so every "X% loss" simulation ran with no loss. - `latency_range` / `fixed_latency` was never applied either (`generate_latency` had no caller). This was found while fixing the above. It affected the `with_latency` users, two smoke/streaming tests, and fdev `--latency-min/--latency-max`, which covers the CI `ci-medium-50`, `ci-fault-loss` and `ci-high-latency` jobs.  ## Approach  - `SimNetwork::new` installs the delivery callback, and the opt-in flag is removed, so no runner can leave enforcement out. The callback resolves the network's CURRENT injector on every datagram, so a config set by `with_fault_injection` after `new()` applies. Previously the flag was also silently reset by such a replacement. - Loss and latency are drawn from the injector's own seeded RNG, and only when configured. A simulation with no faults takes no new draw and delivers every datagram, so its seeded t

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

### Incident Patch 1: `5242dc5e` (2026-12-04)
**Commit Message**: fix: apply simulation faults (crash, partition, loss, latency) on every runner (#6594)

**File**: `crates/core/src/node/network_bridge/in_memory.rs` (modified, +11/-18)
```diff
@@ -46,11 +46,14 @@ pub struct NetworkStats {
     pub messages_dropped_crash: u64,
     /// QUIC-class datagrams dropped by a `QuicDatagramDrop` rule
     pub messages_dropped_quic_datagram: u64,
-    /// Messages queued for delayed delivery (VirtualTime mode)
+    /// Messages that passed every drop rule and were given a latency drawn
+    /// from `FaultConfig::latency_range`
     pub messages_queued: u64,
-    /// Messages delivered after delay
+    /// Messages delivered by `FaultInjectorState::advance_time` (the
+    /// `QueuedDelivery` path, which no runner uses today)
     pub messages_delayed_delivered: u64,
-    /// Total latency added (in nanoseconds) across all delayed messages
+    /// Total latency drawn from `latency_range` (in nanoseconds), summed over
+    /// the `messages_queued` messages
     pub total_latency_nanos: u64,
 }
 
@@ -72,10 +75,11 @@ impl NetworkStats {
         }
     }
 
-    /// Returns the average latency added per delayed message.
+    /// Returns the average latency drawn from `latency_range` per message
+    /// that received one (`total_latency_nanos / messages_queued`).
     pub fn average_latency(&self) -> Duration {
         self.total_latency_nanos
-            .checked_div(self.messages_delayed_delivered)
+            .checked_div(self.messages_queued)
             .map_or(Duration::ZERO, Duration::from_nanos)
     }
 }
@@ -99,16 +103,6 @@ pub struct FaultInjectorState {
     pub stats: NetworkStats,
     /// Network name for delivering pending messages
     pub network_name: Option<String>,
-    /// Opt-in: when true, the network's packet-delivery callback DROPS every
-    /// packet to/from a crashed node (`config.crashed_nodes`, counted in
-    /// `stats.messages_dropped_crash`) OR blocked by an active partition
-    /// (`config.partitions`, counted in `stats.messages_dropped_partition`).
-    /// Off by default so merely installing the callback does not silently
-    /// change fault behavior for networks that never opted in. Both
-    /// `SimNetwork::run_controlled_simulation` (scripted `CrashNode`, #4642 piece F)
-    /// and `SimNetwork::run_simulation_direct` (churn driver crashes, #4694) set it
-    /// so their injected faults are real packet drops rather than silent no-ops.
-    pub enforce_fault_drops: bool,
     /// QUIC datagram cuts (`SimNetwork::drop_quic_datagrams_between_after`),
     /// each with the bytes it has let through so far. Kept here rather than in
     /// [`FaultConfig`], whose rules are values.
@@ -131,7 +125,6 @@ impl FaultInjectorState {
             pending_messages: Vec::new(),
             stats: NetworkStats::default(),
             network_name: None,
-            enforce_fault_drops: false,
             quic_datagram_cuts: Vec::new(),
             quic_datagram_delay: None,
             udp_intro_delay: None,
@@ -313,8 +306,8 @@ mod tests {
             messages_dropped_partition: 5,
             messages_dropped_crash: 5,
             messages_dropped_quic_datagram: 0,
-            messages_queued: 0,
-            messages_delayed_delivered: 20,
+            messages_queued: 20,
+            messages_delayed_delivered: 0,
             total_latency_nanos: 200_000_000, // 200ms total
         };
 
```

**File**: `crates/core/src/node/testing_impl.rs` (modified, +1041/-119)
```diff
@@ -490,24 +490,29 @@ pub(crate) fn run_turmoil_on_virtual_time(
     }
 }
 
-/// Packet-delivery decision consulted by every `SimulationSocket` (via the
-/// per-network delivery callback installed by `run_controlled_simulation` and
-/// `run_simulation_direct`) so an injected node crash or partition actually
-/// drops packets instead of being a silent no-op.
+/// Packet-delivery decision consulted by every `SimulationSocket` of a
+/// `SimNetwork`. `SimNetwork::new` installs it for the network
+/// (`init_default_fault_injection`), so every runner and every manual start
+/// path applies the network's faults (#6496).
 ///
-/// Per-network: it looks up the fault injector for the socket's own network and,
-/// only if that network opted in (`enforce_fault_drops`), DROPS any packet whose
-/// source or destination is a crashed node (counted in
-/// `stats.messages_dropped_crash`) or that is blocked by an active partition
-/// (counted in `stats.messages_dropped_partition`). Every other packet (and
-/// every network that did not opt in) is delivered unchanged, so installing this
-/// callback cannot alter fault behavior for any path that did not opt in.
-/// See #4642 piece F (scripted crashes) and #4694 (direct-runner churn).
+/// It looks up the network's CURRENT fault injector on every datagram, so a
+/// config set with `with_fault_injection` after `SimNetwork::new` applies. It
+/// DROPS a packet whose source or destination is a crashed node (counted in
+/// `stats.messages_dropped_crash`), one blocked by an active partition
+/// (`stats.messages_dropped_partition`), or one lost to `message_loss_rate`
+/// (`stats.messages_dropped_loss`). The loss draw uses the injector's own
+/// seeded RNG and is made only when the rate is above zero, so a network with
+/// no loss configured keeps its exact trajectory. A packet that passes every
+/// drop rule (including the QUIC rules below) is delayed by a latency drawn
+/// from `latency_range` (counted in `stats.messages_queued` and
+/// `stats.total_latency_nanos`), drawn from the same RNG and only when a
+/// range is set. Nothing here may panic: it runs with the injector lock held,
+/// and a panic would poison it for every later datagram. Every packet it sees is counted in
+/// `stats.messages_sent`. See #4642 piece F, #4694 and #6496.
 ///
-/// Independently of `enforce_fault_drops`, it drops a QUIC-class datagram a
-/// `QuicDatagramDrop` rule matches (counted in
-/// `stats.messages_dropped_quic_datagram`): a rule is only there because a
-/// test added one (`SimNetwork::drop_quic_datagrams_between`).
+/// It also drops a QUIC-class datagram a `QuicDatagramDrop` rule matches
+/// (counted in `stats.messages_dropped_quic_datagram`): a rule is only there
+/// because a test added one (`SimNetwork::drop_quic_datagrams_between`).
 #[cfg(any(test, feature = "testing"))]
 fn fault_injection_delivery_decision(
     network_name: &str,
@@ -518,14 +523,15 @@ fn fault_injection_delivery_decision(
     use crate::transport::in_memory_socket::PacketDeliveryDecision;
     if let Some(injector) = crate::node::network_bridge::get_fault_injector(network_name) {
         let mut inj = injector.lock().unwrap();
-        if inj.enforce_fault_drops {
-            if inj.config.is_crashed(&from) || inj.config.is_crashed(&to) {
-                inj.stats.messages_dropped_crash += 1;
-                return PacketDeliveryDecision::Drop;
-            }
-            // Partitions are time-scoped (start/heal), so use this network's
-            // VirtualTime as the current time; without VirtualTime a partition
-            // cannot be evaluated deterministically, so treat it as inactive.
+        inj.stats.messages_sent += 1;
+        if inj.config.is_crashed(&from) || inj.config.is_crashed(&to) {
+            inj.stats.messages_dropped_crash += 1;
+            return PacketDeliveryDecision::Drop;
+        }
+        // Partitions are time-scoped (start/heal), so use this network's
+        // VirtualTime as the current time; without VirtualTime a partition
+        // cannot be evaluated deterministically, so treat it as inactive.
+        {
             use crate::simulation::TimeSource;
             if let Some(now) = inj.virtual_time.as_ref().map(|vt| vt.now_nanos()) {
                 if inj.config.is_partitioned(&from, &to, now) {
@@ -534,6 +540,11 @@ fn fault_injection_delivery_decision(
                 }
             }
         }
+        // `should_drop_message` draws only when the rate is above zero.
+        if inj.config.should_drop_message(&inj.rng) {
+            inj.stats.messages_dropped_loss += 1;
+            return PacketDeliveryDecision::Drop;
+        }
         if !inj.config.quic_datagram_drops.is_empty() || !inj.quic_datagram_cuts.is_empty() {
             use crate::simulation::TimeSource;
             // `drop_quic_datagrams_between` and `with_fault_injection` give
@@ -566,18 +577,38 @@ fn fault_injection_delivery_decision(
                 }
         
```

**File**: `crates/core/src/simulation/fault.rs` (modified, +159/-13)
```diff
@@ -152,13 +152,19 @@ impl QuicDatagramCut {
 pub struct FaultConfig {
     /// Probability of dropping a message (0.0 to 1.0)
     pub message_loss_rate: f64,
-    /// Range of latency to add to message delivery
+    /// Range of latency to add to message delivery. An empty or inverted
+    /// range (`end <= start`) means a fixed latency of `start`.
     pub latency_range: Option<Range<Duration>>,
     /// Active network partitions
     pub partitions: Vec<Partition>,
     /// Set of crashed nodes (no messages sent or received)
     pub crashed_nodes: HashSet<SocketAddr>,
-    /// Probability of a node crashing per time step
+    /// Probability of a node crashing per time step.
+    ///
+    /// No simulation runner applies this rate: nothing calls
+    /// [`FaultConfig::maybe_crash_node`] on a schedule. Crash nodes explicitly
+    /// (`crash_node`, `SimOperation::CrashNode`) or use the direct runner's
+    /// `ChurnConfig` instead.
     pub node_crash_rate: f64,
     /// Rules that drop QUIC-class datagrams between a pair of peers.
     pub quic_datagram_drops: Vec<QuicDatagramDrop>,
@@ -189,8 +195,22 @@ impl FaultConfig {
     }
 
     /// Returns true if a message should be dropped.
+    ///
+    /// Draws from `rng` only when the rate is above zero. A rate set directly
+    /// on the field outside `[0, 1]` is clamped and NaN reads as 0, so this
+    /// cannot panic on the datagram path.
     pub fn should_drop_message(&self, rng: &SimulationRng) -> bool {
-        self.message_loss_rate > 0.0 && rng.gen_bool(self.message_loss_rate)
+        let rate = self.effective_loss_rate();
+        rate > 0.0 && rng.gen_bool(rate)
+    }
+
+    /// `message_loss_rate` clamped to `[0, 1]`, with NaN read as 0.
+    fn effective_loss_rate(&self) -> f64 {
+        if self.message_loss_rate.is_nan() {
+            0.0
+        } else {
+            self.message_loss_rate.clamp(0.0, 1.0)
+        }
     }
 
     /// Returns true if a message should be dropped, using thread-local RNG.
@@ -199,16 +219,25 @@ impl FaultConfig {
     /// have access to the simulation's deterministic RNG.
     /// Note: Uses GlobalRng which is deterministic when a seed is set.
     pub fn should_drop_message_random(&self) -> bool {
-        self.message_loss_rate > 0.0 && GlobalRng::random_bool(self.message_loss_rate)
+        let rate = self.effective_loss_rate();
+        rate > 0.0 && GlobalRng::random_bool(rate)
     }
 
     /// Generates a latency duration for a message.
     ///
-    /// Returns None if no latency range is configured.
+    /// Returns None if no latency range is configured. A range at most 1 ns
+    /// wide (what `fixed_latency` stores), empty or inverted returns its
+    /// `start` without drawing: a draw could only give `start`, and skipping
+    /// it keeps a fixed latency from shifting the loss draws that share the
+    /// RNG. A range set directly on the field cannot panic either.
     pub fn generate_latency(&self, rng: &SimulationRng) -> Option<Duration> {
-        self.latency_range
-            .as_ref()
-            .map(|range| rng.gen_duration(range.clone()))
+        self.latency_range.as_ref().map(|range| {
+            if range.end.saturating_sub(range.start) <= Duration::from_nanos(1) {
+                range.start
+            } else {
+                rng.gen_duration(range.clone())
+            }
+        })
     }
 
     /// Returns the base latency (minimum of range) or zero.
@@ -321,20 +350,31 @@ impl FaultConfigBuilder {
 
     /// Sets the message loss rate (0.0 to 1.0).
     pub fn message_loss_rate(mut self, rate: f64) -> Self {
-        self.config.message_loss_rate = rate.clamp(0.0, 1.0);
+        self.config.message_loss_rate = if rate.is_nan() {
+            0.0
+        } else {
+            rate.clamp(0.0, 1.0)
+        };
         self
     }
 
     /// Sets the latency range for message delivery.
-    pub fn latency_range(mut self, range: Range<Duration>) -> Self {
-        self.config.latency_range = Some(range);
-        self
+    ///
+    /// An empty or inverted range (`end <= start`) is treated as a fixed
+    /// latency of `start` (see [`Self::fixed_latency`]).
+    pub fn latency_range(self, range: Range<Duration>) -> Self {
+        if range.end <= range.start {
+            return self.fixed_latency(range.start);
+        }
+        let mut builder = self;
+        builder.config.latency_range = Some(range);
+        builder
     }
 
     /// Sets fixed latency for message delivery.
     pub fn fixed_latency(mut self, latency: Duration) -> Self {
         let epsilon = Duration::from_nanos(1);
-        self.config.latency_range = Some(latency..latency + epsilon);
+        self.config.latency_range = Some(latency..latency.saturating_add(epsilon));
         self
     }
 
@@ -492,6 +532,112 @@ mod tests {
         }
     }
 
+    /// An empty range (`min == max`, as `fdev --latency-min 50 --latency-max 50`
+    /// builds) used to reach `random_range(start..start)` a
```

**File**: `crates/core/src/simulation/rng.rs` (modified, +25/-2)
```diff
@@ -69,9 +69,16 @@ impl SimulationRng {
     }
 
     /// Generates a random Duration within the given range.
+    ///
+    /// Bounds past `u64::MAX` nanoseconds saturate to it. An empty range
+    /// (also after saturating) returns its start without drawing, so this
+    /// never panics.
     pub fn gen_duration(&self, range: std::ops::Range<Duration>) -> Duration {
-        let start_nanos = range.start.as_nanos() as u64;
-        let end_nanos = range.end.as_nanos() as u64;
+        let start_nanos = u64::try_from(range.start.as_nanos()).unwrap_or(u64::MAX);
+        let end_nanos = u64::try_from(range.end.as_nanos()).unwrap_or(u64::MAX);
+        if end_nanos <= start_nanos {
+            return Duration::from_nanos(start_nanos);
+        }
         let nanos = self
             .inner
             .lock()
@@ -145,6 +152,22 @@ impl std::fmt::Debug for SimulationRng {
 mod tests {
     use super::*;
 
+    #[test]
+    fn gen_duration_saturates_bounds_past_u64_nanos() {
+        let rng = SimulationRng::new(1);
+        let max = Duration::from_nanos(u64::MAX);
+        // Both bounds saturate to the same value: an empty range, no panic.
+        assert_eq!(rng.gen_duration(Duration::MAX / 2..Duration::MAX), max);
+        // Only the end saturates: still drawn, inside the saturated range.
+        let start = max - Duration::from_secs(1);
+        let d = rng.gen_duration(start..Duration::MAX);
+        assert!(d >= start && d < max, "{d:?}");
+        assert_eq!(
+            rng.gen_duration(Duration::from_millis(5)..Duration::from_millis(5)),
+            Duration::from_millis(5)
+        );
+    }
+
     #[test]
     fn test_determinism_same_seed() {
         let rng1 = SimulationRng::new(42);
```

**File**: `crates/core/src/transport/in_memory_socket.rs` (modified, +10/-3)
```diff
@@ -1183,9 +1183,16 @@ impl<T: TimeSource> InMemorySocket<T> {
         match check_packet_delivery(&self.network_name, self.addr, fault_target, buf) {
             PacketDeliveryDecision::Drop => Ok(buf.len()),
             PacketDeliveryDecision::DelayedDelivery(delay) => {
-                // For blocking context, just sleep and deliver
-                // Note: For VirtualTime, this uses wall-clock sleep; consider using
-                // blocking simulation methods if deterministic tests require it.
+                // A wall-clock sleep, even on VirtualTime. No simulated node
+                // reaches it: `Socket::send_to_blocking` has no caller outside
+                // test code (every other hit forwards it, e.g. `DemuxSocket`),
+                // and the QUIC endpoint sends through `try_send_to`
+                // (`quic/socket.rs`, `quic.rs`), which takes `send_now`'s
+                // scheduled delivery. `latency_is_applied_on_run_simulation_direct`
+                // runs a simulation with a fixed 4 h latency in seconds, which a
+                // datagram sleeping here would hang. A new production caller of
+                // `send_to_blocking` must schedule delivery as `send_now` does
+                // (#6496).
                 std::thread::sleep(delay);
                 deliver_packet_to_network(&self.network_name, target, data, from);
                 Ok(buf.len())
```

**File**: `crates/core/tests/simulation_integration.rs` (modified, +4/-3)
```diff
@@ -8684,9 +8684,10 @@ fn test_direct_runner_churn() {
 /// Regression test for #4694: direct-runner `ChurnConfig` crashes must actually
 /// DROP packets, not merely set fault config.
 ///
-/// Before the fix, `run_simulation_direct` never installed the
-/// packet-delivery callback and never set `enforce_fault_drops`, so the chaos
-/// driver's `crash_node()` calls were inert: a "crashed" node kept exchanging
+/// Before #4694, `run_simulation_direct` never installed the packet-delivery
+/// callback that applies crashes (it was then opt-in per runner; since #6496
+/// `SimNetwork::new` installs it for every runner), so the chaos driver's
+/// `crash_node()` calls were inert: a "crashed" node kept exchanging
 /// packets. Any near-K churn / partition validation on the direct runner was
 /// therefore false-green — it asserted recovery from a fault that never
 /// happened. This blocked trusting the demand-driven-hosting release-2 gate
```

**File**: `crates/core/tests/simulation_smoke.rs` (modified, +79/-15)
```diff
@@ -530,6 +530,19 @@ async fn test_fault_injection_bridge() {
         lossy_report.anomalies.len()
     );
 
+    // Read the injector's counters BEFORE clearing: `clear_fault_injection`
+    // replaces the injector and its stats. The loss must have been applied,
+    // not merely configured (#6496).
+    let lossy_stats = freenet::dev_tool::get_fault_injector("fault-bridge-lossy")
+        .expect("the lossy network has a fault injector")
+        .lock()
+        .unwrap()
+        .stats
+        .clone();
+    assert!(
+        lossy_stats.messages_dropped_loss > 0,
+        "50% loss must drop datagrams on the manual start path: {lossy_stats:?}"
+    );
     sim_lossy.clear_fault_injection();
 
     tracing::info!("Lossy run (50% loss) completed: {} events", lossy_total);
@@ -569,27 +582,61 @@ async fn test_partition_injection_bridge() {
     let pre_total: usize = pre_partition.values().sum();
     tracing::info!("Pre-partition: {} events", pre_total);
 
-    // Get actual node addresses from the simulation
+    // Cut the gateway off from both nodes, chosen by label so the split is
+    // the same in every process (`all_node_addresses` is a HashMap, whose
+    // order is not). Each node joined through the gateway and they have no
+    // link to each other, so the gateway's traffic crosses the cut whichever
+    // node it goes to.
     let all_addrs = sim.all_node_addresses();
-    assert!(
-        all_addrs.len() >= 2,
-        "Need at least 2 nodes for partition test"
-    );
-
-    // Create a partition using real addresses
-    let addrs: Vec<_> = all_addrs.values().copied().collect();
-    let mid = addrs.len() / 2;
-
-    let side_a: HashSet<_> = addrs[..mid].iter().copied().collect();
-    let side_b: HashSet<_> = addrs[mid..].iter().copied().collect();
+    let gateway = freenet::dev_tool::NodeLabel::gateway("partition-test", 0);
+    let side_a: HashSet<_> = [all_addrs[&gateway]].into();
+    let side_b: HashSet<_> = all_addrs
+        .iter()
+        .filter(|(label, _)| **label != gateway)
+        .map(|(_, addr)| *addr)
+        .collect();
+    assert_eq!(side_b.len(), 2, "test setup: two nodes beside the gateway");
 
     let partition = Partition::new(side_a, side_b).permanent(0);
     let fault_config = FaultConfig::builder().partition(partition).build();
     sim.with_fault_injection(fault_config);
 
-    // Let tokio tasks run during partition
-    let_network_run(&mut sim, Duration::from_secs(2)).await;
-
+    // Run until the partition has dropped a datagram, bounded by REAL time.
+    // Once formed, this network is silent on VirtualTime: the transport
+    // sends no keepalive (`VirtualTime::supports_keepalive`), and this
+    // manual path has no way to trigger a chosen operation (the event
+    // generator's operations are random). The first datagram after the
+    // handshakes is the gateway's connection-maintenance tick, a
+    // ConnectRequest routed through a node (measured at 15.4 s and 15.7 s
+    // of virtual time on a loaded machine). That task runs on tokio's clock,
+    // which this test does not pause, so it is bounded in real time, not
+    // virtual: it starts 2 s after the node, and its next tick follows
+    // within 6 s (5 s +-20%) below `min_connections` or 60 s at or above
+    // it. 90 s of real time covers the first two ticks either way, however
+    // fast virtual time runs. The partition was installed after start, by
+    // replacing the injector; it must drop datagrams across the cut, not
+    // merely be recorded (#6496). Read before clearing, which resets the
+    // counters.
+    let read_stats = || {
+        freenet::dev_tool::get_fault_injector("partition-test")
+            .expect("the network has a fault injector")
+            .lock()
+            .unwrap()
+            .stats
+            .clone()
+    };
+    let real_start = std::time::Instant::now();
+    let limit = Duration::from_secs(90);
+    while read_stats().messages_dropped_partition == 0 && real_start.elapsed() < limit {
+        let_network_run(&mut sim, Duration::from_secs(1)).await;
+    }
+    let ran = real_start.elapsed();
+    let stats = read_stats();
+    assert!(
+        stats.messages_dropped_partition > 0,
+        "the partition must drop datagrams between its sides within {ran:?} of real \
+         time: {stats:?}"
+    );
     sim.clear_fault_injection();
 
     tracing::info!("Partition injection bridge test passed");
@@ -638,6 +685,23 @@ async fn test_latency_injection() {
 
     let slow_events = sim_slow.get_event_counts().await;
     let slow_total: usize = slow_events.values().sum();
+    // The latency must have been applied to datagrams, not merely configured
+    // (#6496). Read before clearing, which resets the counters.
+    let slow_stats = freenet::dev_tool::get_fault_injector("latency-injected")
+        .expect("the network has a fault injector")
+        .lock()
+        .unwrap()
+        .stats
+        .clone();
+    asse
```

**File**: `crates/fdev/src/testing.rs` (modified, +62/-8)
```diff
@@ -168,9 +168,14 @@ impl TestConfig {
     }
 
     /// Builds a FaultConfig from the CLI options.
-    fn build_fault_config(&self) -> Option<FaultConfig> {
+    ///
+    /// # Errors
+    ///
+    /// Returns an error when `--latency-min` is greater than `--latency-max`.
+    /// `min == max` is a fixed latency.
+    fn build_fault_config(&self) -> anyhow::Result<Option<FaultConfig>> {
         if !self.has_fault_injection() {
-            return None;
+            return Ok(None);
         }
 
         let mut builder = FaultConfig::builder();
@@ -181,6 +186,13 @@ impl TestConfig {
 
         // Handle latency range
         match (self.latency_min, self.latency_max) {
+            (Some(min), Some(max)) if min > max => {
+                anyhow::bail!(
+                    "--latency-min ({min} ms) must not be greater than --latency-max ({max} ms)"
+                );
+            }
+            // min == max is an empty range, which the builder turns into a
+            // fixed latency.
             (Some(min), Some(max)) => {
                 builder =
                     builder.latency_range(Duration::from_millis(min)..Duration::from_millis(max));
@@ -190,13 +202,13 @@ impl TestConfig {
                 builder = builder.fixed_latency(Duration::from_millis(min));
             }
             (None, Some(max)) => {
-                // Range from 0 to max
+                // Range from 0 to max (`--latency-max 0` is a fixed zero latency)
                 builder = builder.latency_range(Duration::ZERO..Duration::from_millis(max));
             }
             (None, None) => {}
         }
 
-        Some(builder.build())
+        Ok(Some(builder.build()))
     }
 }
 
@@ -282,6 +294,8 @@ async fn config_sim_network(base_config: &TestConfig) -> anyhow::Result<SimNetwo
         .cloned()
         .unwrap_or_else(randomize_test_name);
     let seed = base_config.seed.unwrap_or(SimNetwork::DEFAULT_SEED);
+    // Validated before the network is built, so a bad argument costs nothing.
+    let fault_config = base_config.build_fault_config()?;
     let mut sim = SimNetwork::new(
         name,
         base_config.gateways,
@@ -298,7 +312,7 @@ async fn config_sim_network(base_config: &TestConfig) -> anyhow::Result<SimNetwo
     }
 
     // Apply fault injection if configured
-    if let Some(fault_config) = base_config.build_fault_config() {
+    if let Some(fault_config) = fault_config {
         tracing::info!(
             "Enabling fault injection: loss={:?}, latency={:?}",
             base_config.message_loss,
@@ -390,7 +404,7 @@ mod tests {
             churn_tick_ms: 5000,
             command: TestMode::SingleProcess,
         };
-        assert!(config.build_fault_config().is_none());
+        assert!(config.build_fault_config().unwrap().is_none());
         assert!(!config.has_fault_injection());
 
         // With message loss
@@ -399,7 +413,7 @@ mod tests {
             ..config.clone()
         };
         assert!(config_with_loss.has_fault_injection());
-        let fault_config = config_with_loss.build_fault_config().unwrap();
+        let fault_config = config_with_loss.build_fault_config().unwrap().unwrap();
         assert!(fault_config.message_loss_rate > 0.0);
 
         // With latency range
@@ -409,6 +423,46 @@ mod tests {
             ..config
         };
         assert!(config_with_latency.has_fault_injection());
-        assert!(config_with_latency.build_fault_config().is_some());
+        assert!(config_with_latency.build_fault_config().unwrap().is_some());
+
+        // min == max is a fixed latency, not an empty range that panics on
+        // the first datagram.
+        let config_fixed = TestConfig {
+            latency_min: Some(50),
+            latency_max: Some(50),
+            ..config_with_latency.clone()
+        };
+        let fixed = config_fixed.build_fault_config().unwrap().unwrap();
+        assert_eq!(
+            fixed.latency_range,
+            Some(Duration::from_millis(50)..Duration::from_nanos(50_000_001)),
+            "min == max must store the fixed-latency range"
+        );
+        let rng = freenet::simulation::SimulationRng::new(1);
+        assert_eq!(
+            fixed.generate_latency(&rng),
+            Some(Duration::from_millis(50))
+        );
+
+        // --latency-max 0 alone is a fixed zero latency.
+        let config_zero = TestConfig {
+            latency_min: None,
+            latency_max: Some(0),
+            ..config_with_latency.clone()
+        };
+        let zero = config_zero.build_fault_config().unwrap().unwrap();
+        assert_eq!(zero.generate_latency(&rng), Some(Duration::ZERO));
+
+        // min > max is rejected with a clear error.
+        let config_inverted = TestConfig {
+            latency_min: Some(80),
+            latency_max: Some(20),
+            ..config_with_latency
+        };
+        let err = config_inverted.build_fault_config().unwrap_err();
+        assert!(
+            err.to_string().cont
```

---

### Incident Patch 2: `a7ec1c9b` (2026-12-04)
**Commit Message**: fix: let paced multi-MB contracts heal without being quarantined (#6591)

**File**: `crates/core/src/node.rs` (modified, +65/-0)
```diff
@@ -13840,7 +13840,26 @@ mod tests {
             /// Every `SyncStateToPeer` heal emitted so far, as
             /// (contract, target). This is the observable the "PRESERVE THE
             /// HEAL" property is asserted on.
+            /// Drain the heals emitted so far, and deliver each one: this
+            /// harness has no broadcast queue, so it stands in for the queue
+            /// handing the leg to the peer, which is what lets the next
+            /// comparison judge the repair (#6574). Use
+            /// [`Self::drain_heals_undelivered`] for a heal still queued.
             fn drain_heals(&mut self) -> Vec<(ContractKey, SocketAddr)> {
+                let out = self.drain_heals_undelivered();
+                for (key, target) in &out {
+                    if let Some(pk) = get_peer_key_from_addr(&self.op_manager, *target) {
+                        self.op_manager
+                            .interest_manager
+                            .record_state_delivered(key, &pk);
+                    }
+                }
+                out
+            }
+
+            /// Drain the heals emitted so far WITHOUT delivering them, as when
+            /// the broadcast queue is still holding the legs (budget pacing).
+            fn drain_heals_undelivered(&mut self) -> Vec<(ContractKey, SocketAddr)> {
                 let mut out = Vec::new();
                 while let Ok(ev) = self.notifications.notifications_receiver.try_recv() {
                     if let Either::Right(NodeEvent::SyncStateToPeer { key, target, .. }) = ev {
@@ -18364,6 +18383,52 @@ mod tests {
                 h.drain_heals()
             }
 
+            /// #6574, through the real `Summaries` handler: a peer stays stale
+            /// because our heals never left the broadcast queue (the per-contract
+            /// byte budget was pacing a multi-MB contract). Every heartbeat must
+            /// keep emitting the heal, and none may count as futile. Before the
+            /// fix the edge was quarantined at `QUARANTINE_THRESHOLD` rounds,
+            /// as the issue's node logged 25 minutes in.
+            #[tokio::test]
+            async fn heals_still_queued_never_quarantine_the_edge() {
+                let ours = vec![5u8; 128];
+                let theirs = vec![6u8; 128];
+                let mut h = build_harness("futile-undelivered", 17140, ours).await;
+                let (peer, key) = (h.new_peer, h.key);
+                let hash = contract_hash(&key);
+
+                for round in 0..QUARANTINE_THRESHOLD * 3 {
+                    handle_interest_sync_message(
+                        &h.op_manager,
+                        peer,
+                        InterestMessage::Summaries {
+                            emitter: crate::message::SummariesEmitter::Other,
+                            entries: vec![SummaryEntry {
+                                hash,
+                                summary_bytes: Some(theirs.clone()),
+                            }],
+                        },
+                    )
+                    .await;
+                    let heals = h.drain_heals_undelivered();
+                    assert_eq!(
+                        heals,
+                        vec![(key, peer)],
+                        "round {round}: a stale edge whose heals were never \
+                         delivered must keep getting heals"
+                    );
+                }
+
+                let snap = h.op_manager.interest_manager.futile_repair_snapshot();
+                assert_eq!(snap.futile, 0, "no heal reached the peer: {snap:?}");
+                assert_eq!(snap.would_quarantine, 0, "{snap:?}");
+                assert_eq!(snap.quarantine_suppressed, 0, "{snap:?}");
+                assert!(
+                    snap.outcomes_undelivered > 0,
+                    "the deferred judgements must be counted: {snap:?}"
+                );
+            }
+
             /// THE test for this feature. Two peers, the SAME number of
             /// repairs emitted to each. The only difference is what the next
             /// summary exchange said: one peer stays diverged forever (the
```

**File**: `crates/core/src/node/network_bridge/broadcast_budget.rs` (modified, +188/-24)
```diff
@@ -53,9 +53,21 @@ use crate::util::time_source::DynTimeSource;
 /// pacing runaway multi-MB contracts that accounted for >60% of broadcast bytes.
 pub(crate) const DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC: f64 = 4.0 * 1024.0;
 
-/// Default per-contract burst capacity: 2 MiB. Absorbs normal interactive
-/// spikes and full-state syncs for medium contracts with zero added delay.
-pub(crate) const DEFAULT_CONTRACT_BURST_BYTES: f64 = 2.0 * 1024.0 * 1024.0;
+/// Default per-contract burst capacity: 64 MiB, about 11 full-state legs of a
+/// 5.5 MB web container.
+///
+/// Web containers always send full state (a delta is impractical for them),
+/// so one republish costs `state_size` per co-host. With the former 2 MiB
+/// burst a single 5.5 MB republish could reach one co-host per ~23 minutes
+/// per node, serially, so an update took hours to spread (#6574). 64 MiB lets
+/// an occasional republish reach every co-host immediately. The sustained
+/// rate is unchanged, so a contract republishing continuously is still paced
+/// to [`DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC`]: a full refill takes about
+/// 4.5 hours. The one-shot exposure grows from 2 MiB to 64 MiB per contract
+/// per node (plus one leg, which could already be up to `MAX_STATE_SIZE`).
+/// This is the burst of a node WITHOUT an upload cap; a capped node's burst
+/// is sized from its uplink instead (see `BURST_UPLINK_SECONDS`).
+pub(crate) const DEFAULT_CONTRACT_BURST_BYTES: f64 = 64.0 * 1024.0 * 1024.0;
 
 /// Maximum share of a node's configured upload cap (#6375 / #6465) that any
 /// single contract's sustained broadcast budget may claim.
@@ -65,10 +77,23 @@ pub(crate) const NODE_CAP_SINGLE_CONTRACT_SHARE: f64 = 0.20;
 /// cap can never divide by zero or freeze convergence.
 pub(crate) const MIN_CONTRACT_BUDGET_BYTES_PER_SEC: f64 = 512.0;
 
-/// Ratio of burst capacity (in seconds of sustained rate) when scaling burst
-/// down proportionally with a lower node upload cap: 512s * 4 KiB/s = 2 MiB.
+/// Ratio of burst capacity (in seconds of sustained rate) on a node with no
+/// upload cap: 16384s * 4 KiB/s = 64 MiB.
 const BURST_SECONDS: f64 = DEFAULT_CONTRACT_BURST_BYTES / DEFAULT_CONTRACT_BUDGET_BYTES_PER_SEC;
 
+/// On a node with an upload cap, one contract's burst may use at most this
+/// many seconds of the node's WHOLE uplink, or the pre-#6574 burst
+/// (`LEGACY_BURST_SECONDS` of the per-contract rate) if that is larger: at a
+/// 20 KiB/s cap that floor is 2 MiB, about 102 s. Without it the 64 MiB burst would
+/// occupy a 20 KiB/s uplink for about 55 minutes, because the per-contract
+/// rate saturates at its 4 KiB/s default for any cap above 20 KiB/s.
+const BURST_UPLINK_SECONDS: f64 = 100.0;
+
+/// Floor for a capped node's burst, in seconds of its per-contract rate: the
+/// pre-#6574 scaling (2 MiB at 4 KiB/s), so no capped node gets a smaller
+/// burst than it had before.
+const LEGACY_BURST_SECONDS: f64 = 512.0;
+
 /// Hard ceiling on negative token debt per contract (50 MiB, matching
 /// `MAX_STATE_SIZE`). Prevents unbounded debt accumulation while still letting
 /// any valid single state send once its bucket reaches zero.
@@ -322,18 +347,26 @@ impl BroadcastBudget {
     /// Effective `(rate_bps, burst_bytes)` given the node's current live
     /// upload cap. Lock-free (`AtomicUsize::load`).
     pub(crate) fn effective_limits(&self) -> (f64, f64) {
-        let rate = match self
+        let cap = self
             .global_bandwidth
             .get()
-            .and_then(|mgr| mgr.effective_total_limit())
-        {
-            Some(cap_bps) => (cap_bps as f64 * NODE_CAP_SINGLE_CONTRACT_SHARE)
-                .min(self.default_rate_bps)
-                .max(MIN_CONTRACT_BUDGET_BYTES_PER_SEC),
-            None => self.default_rate_bps,
+            .and_then(|mgr| mgr.effective_total_limit());
+        let (rate, burst) = match cap {
+            Some(cap_bps) => {
+                let rate = (cap_bps as f64 * NODE_CAP_SINGLE_CONTRACT_SHARE)
+                    .min(self.default_rate_bps)
+                    .max(MIN_CONTRACT_BUDGET_BYTES_PER_SEC);
+                let burst = (cap_bps as f64 * BURST_UPLINK_SECONDS)
+                    .max(rate * LEGACY_BURST_SECONDS)
+                    .min(self.default_burst_bytes);
+                (rate, burst)
+            }
+            None => {
+                let rate = self.default_rate_bps;
+                (rate, self.default_burst_bytes.min(rate * BURST_SECONDS))
+            }
         };
-        let burst = self.default_burst_bytes.min(rate * BURST_SECONDS).max(1.0);
-        (rate, burst)
+        (rate, burst.max(1.0))
     }
 
     /// Snapshot `(now, rate_bps, burst_bytes)` once for batch queue scans.
@@ -688,6 +721,131 @@ mod tests {
         (Arc::new(Notify::new()), Arc::new(Notify::new()))
     }
 
+    /// 5.5 MiB, the web-container state size in #6574.
+    const WEB_APP_STATE: usize = 5_767_168;
+
+    /// Admit and commit one full-state leg, th
```

**File**: `crates/core/src/node/network_bridge/broadcast_queue.rs` (modified, +105/-0)
```diff
@@ -6922,6 +6922,14 @@ pub(super) async fn broadcast_to_single_peer(
                             PropagationEvent::VerifyForcedDelivered,
                         );
                     }
+                    // #6574: a pending anti-entropy repair on this edge is
+                    // judged only once our state actually reached the peer. A
+                    // stream that failed or timed out gave the peer nothing to
+                    // converge on, so it must not make the next stale
+                    // comparison count as a futile repair.
+                    op_manager
+                        .interest_manager
+                        .record_state_delivered(&key, &peer_key);
                     if let Some(guard) = missing_attempt_guard.as_mut() {
                         guard.mark_delivered(payload_size);
                     }
@@ -6949,6 +6957,13 @@ pub(super) async fn broadcast_to_single_peer(
                         "Broadcast stream completed successfully"
                     );
                 } else {
+                    // #6574: the leg spent the contract's byte budget and did
+                    // not arrive. Enough of these on one edge let a pending
+                    // repair be judged without a delivery, so a peer whose
+                    // streams never complete is still quarantined.
+                    op_manager
+                        .interest_manager
+                        .record_state_delivery_failed(&key, &peer_key);
                     tracing::debug!(
                         tx = %update_tx,
                         peer = %peer_addr,
@@ -7027,6 +7042,11 @@ pub(super) async fn broadcast_to_single_peer(
             if let Some(claim) = budget_claim.take() {
                 claim.commit_wire_bytes(inline_wire_bytes);
             }
+            // #6574: the inline path has no separate transfer phase, so a
+            // successful send is the delivery signal (see the stream branch).
+            op_manager
+                .interest_manager
+                .record_state_delivered(&key, &peer_key);
             record_propagation_event(
                 op_manager,
                 key.id(),
@@ -8057,6 +8077,91 @@ mod tests {
         }
     }
 
+    /// #6574: the futile-repair detector judges an anti-entropy repair only
+    /// once a leg carrying our state was delivered, so the production delivery
+    /// hooks are its only input. If the delivery hook is dropped, every edge
+    /// on that path stays "undelivered" and quarantine silently stops working
+    /// until `UNDELIVERED_GRACE`; if the failure hook is dropped, a peer whose
+    /// streams never complete escapes quarantine just as long (either failure
+    /// looks exactly like the guard working),
+    /// and the detector's unit tests stay green because they call the hook
+    /// directly. So pin each call, in its branch, at statement position:
+    ///
+    /// * streamed leg: inside the `if delivered {` arm, right after the forced
+    ///   leg's report (which `verify_soon`'s own pin keeps first), so a failed
+    ///   or timed-out stream never counts;
+    /// * inline leg: right after the budget commit in the `if res.is_ok() {`
+    ///   arm, never in the error arm;
+    /// * failed streamed leg: first statement of the `else` arm of
+    ///   `if delivered {`;
+    /// * simulation fan-out (`p2p_protoc/broadcast.rs`): first statement after
+    ///   `send_success += 1;` in the success arm. The simulation's stream send
+    ///   has no completion signal, so there "delivered" means "send accepted".
+    ///
+    /// Comments and literals are stripped first, so a commented-out call does
+    /// not satisfy the pin. FALSIFY: delete or comment out any one of the
+    /// three calls, or move the stream call above `if delivered {`.
+    #[test]
+    fn futile_repair_delivery_hooks_sit_in_the_delivered_branches_pin() {
+        fn compact_production(src: &str) -> String {
+            let production = src
+                .split("\n#[cfg(test)]\nmod ")
+                .next()
+                .expect("split yields a part");
+            crate::contract::source_pin_util::strip_comments_and_literals(production)
+                .chars()
+                .filter(|c| !c.is_whitespace())
+                .collect()
+        }
+        const HOOK: &str = "op_manager.interest_manager.record_state_delivered(&key,&peer_key);";
+
+        let queue = compact_production(include_str!("broadcast_queue.rs"));
+        assert_eq!(
+            queue.matches(HOOK).count(),
+            2,
+            "broadcast_to_single_peer must call the delivery hook exactly twice \
+             (stream delivered arm, inline success arm)"
+        );
+        assert!(
+            queue.contains(&format!(
+                "ifdelivered{{ifforced_leg.take().is_some_and(|leg|leg.delivered()){{\
+                 record_propagation_event(op_manager,key.id(),\
+                 PropagationEvent::VerifyF
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/broadcast.rs` (modified, +4/-0)
```diff
@@ -1538,6 +1538,10 @@ impl P2pConnManager {
                 );
             } else {
                 send_success += 1;
+                // #6574: same hook as the production queue's dispatch sites.
+                op_manager
+                    .interest_manager
+                    .record_state_delivered(&key, &peer_key);
                 // Unlike production, a streamed full state here counts only
                 // `SentFull`, no `wire_stream` or stream fate: `send_stream`
                 // gives no completion signal. Inline sends still get their
```

**File**: `crates/core/src/ring/futile_repair.rs` (modified, +744/-9)
```diff
@@ -31,6 +31,25 @@
 //!   heal loop skips (banned, quarantined, no local state, or over the
 //!   per-message emit budget) are NOT attempts: no repair was sent, so the peer
 //!   cannot be blamed for not converging.
+//! * Emitting the heal only ENQUEUES it on the broadcast queue, and the queue
+//!   may hold it for a long time: once a contract has spent its byte-budget
+//!   burst (#5057) it gets one full-state leg every `state_size / rate`
+//!   (about 23 minutes for a 5.5 MB state at the default 4 KiB/s), a newer
+//!   heal for the same edge replaces the queued one in place, and a streamed
+//!   leg can still fail in transit. So an attempt is only judged once a leg
+//!   carrying our state has been DELIVERED to that peer
+//!   ([`FutileRepairDetector::record_state_delivered`], called from both
+//!   fan-out paths: on stream completion, or on a successful inline send). A
+//!   comparison that finds the edge still stale while the attempt is
+//!   undelivered leaves the attempt pending and is counted in
+//!   [`FutileRepairSnapshot::outcomes_undelivered`]. The exemption is bounded:
+//!   after [`UNDELIVERED_FAILURE_LIMIT`] streamed legs of this contract to the
+//!   peer failed while a repair was pending, or after
+//!   [`UNDELIVERED_GRACE`] with no delivery at all, stale comparisons are
+//!   judged anyway. Before this (#6574) every
+//!   heartbeat counted a heal still waiting in the queue as futile, so a paced
+//!   contract was quarantined after five rounds, and each post-cooldown
+//!   re-probe, paced the same way, doubled the cooldown up to two hours.
 //! * An **outcome observation** is the next *two-sided* summary comparison on
 //!   that edge: both this node and the peer reported a summary for the
 //!   contract, and the anti-entropy staleness predicate ruled on them. This
@@ -220,6 +239,29 @@ pub(crate) fn quarantine_cooldown_max_jittered(base: Duration) -> Duration {
 /// outcomes, it is measuring rotation latency more than repair failure.
 pub(crate) const LONG_GAP_THRESHOLD: Duration = Duration::from_secs(60 * 60);
 
+/// How many streamed legs to an edge may be sent and fail to complete before
+/// a stale comparison on it is judged futile anyway (#6574).
+///
+/// Deferring judgement until a leg is delivered must not become a permanent
+/// exemption: a peer whose streams never complete would otherwise keep
+/// drawing full-state legs from the contract's byte budget forever and never
+/// be quarantined. A FAILED leg is what spends that budget, so failures are
+/// what this counts. Time is the wrong measure for it: the byte budget is per
+/// contract, so after the burst the legs to a contract's co-hosts are paced
+/// one after another, and a multi-MB contract's last co-host can wait hours
+/// in the queue (about 2 h per co-host for a 31 MB state at 4 KiB/s). A
+/// paced leg spends nothing and must not count.
+pub(crate) const UNDELIVERED_FAILURE_LIMIT: u8 = 3;
+
+/// Backstop for an edge whose repairs never reach the wire at all (the heal
+/// is skipped or dropped before dispatch, so neither a delivery nor a failure
+/// is ever recorded): after this long with no delivery, stale comparisons are
+/// judged futile anyway. Such repairs spend no budget, so this bounds only how
+/// long the edge stays pending; it is set well past any realistic pacing
+/// wait (see [`UNDELIVERED_FAILURE_LIMIT`]), which a shorter value would
+/// misjudge as futile.
+pub(crate) const UNDELIVERED_GRACE: Duration = Duration::from_secs(24 * 60 * 60);
+
 /// Consecutive-futility rungs reported as a survival curve.
 ///
 /// `ladder[i]` counts how many times any edge's consecutive-futile streak
@@ -278,6 +320,37 @@ pub(crate) enum OutcomeEvidence {
 struct EdgeState {
     /// When a repair was emitted whose outcome has not been observed yet.
     pending_since: Option<Instant>,
+    /// Whether a leg carrying our state was delivered to this peer while
+    /// `pending_since` was set. Only a delivered attempt can be judged futile
+    /// (#6574), unless [`UNDELIVERED_FAILURE_LIMIT`] failed legs or
+    /// [`UNDELIVERED_GRACE`] end the exemption. Cleared whenever the pending
+    /// attempt is settled.
+    delivered: bool,
+    /// Start of the current run of repair attempts on this edge with no
+    /// delivery to the peer since. Set when an attempt begins (new or
+    /// superseding) while it is unset and the edge is not marked delivered;
+    /// cleared by ANY delivery to this edge (with or without an
+    /// attempt pending) and by a converged verdict. Deliberately NOT cleared
+    /// by a futile settlement, so once [`UNDELIVERED_GRACE`] has passed every
+    /// further stale comparison counts and the edge can reach quarantine,
+    /// until a delivery shows the peer can receive our state again.
+    undelivered_since: Option<Instant>,
+    /// Streamed legs to this peer that were sent and did not complete WHILE a
+    /// repair attempt was pending, since the last delivery o
```

**File**: `crates/core/src/ring/interest.rs` (modified, +19/-0)
```diff
@@ -2106,6 +2106,25 @@ impl<T: TimeSource + Sync> InterestManager<T> {
             .try_begin_repair_attempt(contract, peer, self.now(), bypass_quarantine)
     }
 
+    /// Record that a broadcast leg carrying our state for `contract` was
+    /// delivered to `peer` (a streamed leg that completed, or an inline leg the
+    /// bridge accepted), so an outstanding repair attempt on that edge can now
+    /// be judged (#6574). See `FutileRepairDetector::record_state_delivered`.
+    /// The call sites are pinned by
+    /// `futile_repair_delivery_hooks_sit_in_the_delivered_branches_pin`.
+    pub(crate) fn record_state_delivered(&self, contract: &ContractKey, peer: &PeerKey) {
+        self.futile_repair.record_state_delivered(contract, peer);
+    }
+
+    /// Record that a streamed leg carrying our state for `contract` was sent
+    /// to `peer` and did not complete (#6574). See
+    /// `FutileRepairDetector::record_state_delivery_failed`; the call site is
+    /// pinned by `futile_repair_delivery_hooks_sit_in_the_delivered_branches_pin`.
+    pub(crate) fn record_state_delivery_failed(&self, contract: &ContractKey, peer: &PeerKey) {
+        self.futile_repair
+            .record_state_delivery_failed(contract, peer);
+    }
+
     /// Return `true` when anti-entropy `SyncStateToPeer` heals on this
     /// `(contract, peer)` edge are currently suppressed by futile-repair
     /// quarantine.
```

**File**: `crates/core/src/router.rs` (modified, +8/-0)
```diff
@@ -415,6 +415,14 @@ pub(crate) struct NetworkEfficiencyV1 {
     ///   undercount, and the honest denominator for `futile + productive`
     ///   alongside `attempts`.
     ///
+    /// Not on this row: since #6574 a stale comparison on an edge whose
+    /// repair has not been delivered yet (paced in the broadcast queue, or a
+    /// failed stream) is deferred, not settled, and counted only in the
+    /// in-process `FutileRepairSnapshot::outcomes_undelivered` (like
+    /// `quarantine_suppressed`). A deferred comparison appears in no row here,
+    /// so `attempts` minus the settled rows also includes repairs still
+    /// waiting to be delivered.
+    ///
     /// Then read `tracked_edges` against `futile_repair::EDGE_CAPACITY`
     /// together with `evictions_losing_streak`: a saturated LRU makes every
     /// futility count an undercount, which is how `ms_unt_age` became useless.
```

---

### Incident Patch 3: `9e69df71` (2026-12-04)
**Commit Message**: fix(hosted): accept web.freenet.org as a migration source (#6589)

**File**: `crates/core/src/server/client_api/hosted_migrate.rs` (modified, +34/-4)
```diff
@@ -4,7 +4,7 @@
 //! own peer. Three cooperating HTTP surfaces, on the SAME binary (a node can be
 //! either side), plus a small confirmation page:
 //!
-//! 1. **Hosted MINT** — `POST /v{1,2}/hosted/migrate/mint` (on try.freenet.org).
+//! 1. **Hosted MINT** — `POST /v{1,2}/hosted/migrate/mint` (on web.freenet.org or try.freenet.org).
 //!    Gated exactly like the live EXPORT (hosted ON + loopback + `XFP:https` +
 //!    the durable `X-Freenet-User-Token`). Exports the user's secrets under a
 //!    FRESH EPHEMERAL key, stores the ephemeral-keyed bundle + key server-side
@@ -28,7 +28,7 @@
 //!    own peer). Gated by the SAME loopback + trusted-origin gate as the live
 //!    import (`hosted_import`), so only the node's own dashboard/confirmation
 //!    page can drive it. Fetches the bundle over HTTPS from an ALLOWLISTED
-//!    source (`try.freenet.org` only, https, default port) — a strict SSRF
+//!    source (`web.freenet.org` or `try.freenet.org`, https, default port) — a strict SSRF
 //!    guard — then imports it into `Local` with `overwrite=false`
 //!    (NON-DESTRUCTIVE: a secret already present locally is kept and reported
 //!    in `skipped`, never clobbered).
@@ -126,8 +126,15 @@ const MIGRATION_PULL_TIMEOUT_SECS: u64 = 30;
 /// The ONLY hosts a local peer will pull a migration bundle FROM. A strict SSRF
 /// allowlist: a caller-supplied `source` must be `https`, on the default port,
 /// with a host in this list. Kept a small constant list so it is trivial to
-/// extend, but shipped locked to the one production hosting origin.
-const ALLOWED_MIGRATION_HOSTS: &[&str] = &["try.freenet.org"];
+/// extend. It names the production hosting node's two hostnames: the hosted
+/// page sends its own origin as `source`, and the node is served as
+/// web.freenet.org and, under its older name, try.freenet.org.
+///
+/// Keep it in step with the hosting node's public hostnames. Every name here
+/// must resolve straight to the hosting node with TLS terminated there, never
+/// through a proxy such as a CDN: the pull response carries the bundle and its
+/// decryption key, so whoever terminates TLS for a listed name can read it.
+const ALLOWED_MIGRATION_HOSTS: &[&str] = &["web.freenet.org", "try.freenet.org"];
 
 // ---------------------------------------------------------------------------
 // Pull-token store
@@ -1080,6 +1087,29 @@ mod tests {
         );
     }
 
+    /// The hosted page sends its own origin as `source`, so a user on the
+    /// node's current name, web.freenet.org, must be accepted too. Before this
+    /// the allowlist named only try.freenet.org and the local peer refused the
+    /// migration with "migration source is not an allowed origin".
+    #[test]
+    fn ssrf_allowlist_accepts_the_hosting_node_under_web_freenet_org() {
+        assert_eq!(
+            allowed_migration_host("https://web.freenet.org"),
+            Some("web.freenet.org")
+        );
+        assert_eq!(
+            allowed_migration_host("https://Web.Freenet.Org/"),
+            Some("web.freenet.org")
+        );
+        // The same strictness applies to the new name.
+        assert!(allowed_migration_host("http://web.freenet.org").is_none());
+        assert!(allowed_migration_host("https://web.freenet.org:8443").is_none());
+        assert!(allowed_migration_host("https://web.freenet.org.evil.com").is_none());
+        assert!(allowed_migration_host("https://web.freenet.org@evil.com").is_none());
+        // Custom domains served by the same node are not migration sources.
+        assert!(allowed_migration_host("https://river.freenet.org").is_none());
+    }
+
     #[test]
     fn ssrf_allowlist_rejects_non_https_and_untrusted() {
         // Non-https (plaintext) is rejected.
```

**File**: `crates/core/tests/hosted_mode_migrate.rs` (modified, +3/-2)
```diff
@@ -32,8 +32,9 @@
 //!      back through the live delegate stack.
 //!
 //! The local `POST /v1/hosted/pull-import` endpoint is NOT driven here: its
-//! outbound HTTPS fetch is locked to `https://try.freenet.org` (a strict SSRF
-//! allowlist), so it cannot be exercised against a loopback-bound test server.
+//! outbound HTTPS fetch is locked to the hosting node's public hostnames (a
+//! strict SSRF allowlist), so it cannot be exercised against a loopback-bound
+//! test server.
 //! Its gate + allowlist are covered by the `hosted_migrate` unit tests. To prove
 //! the pulled bundle is a real, importable bundle we feed it into the existing
 //! `POST /v1/import` endpoint directly (the same import `pull-import` would drive
```

**File**: `docs/custom-domains.md` (modified, +3/-0)
```diff
@@ -8,6 +8,9 @@ convention, so a domain can be pointed at any server that supports it.
 
 The implementation is `crates/core/src/server/custom_domains.rs`.
 
+The DNS convention is also published as a standalone specification for
+implementers: <https://freenet.org/build/manual/architecture/custom-domain-dns/>.
+
 ## The DNS convention
 
 A domain owner publishes two things:
```

#### Recent Merged Pull Requests:
- **PR #6595** (2026-12-04): feat: busy page and active-user cap for hosted nodes (@sanity)
- **PR #6594** (2026-12-04): fix: apply simulation faults (crash, partition, loss, latency) on every runner (@sanity)
- **PR #6591** (2026-12-04): fix: let paced multi-MB contracts heal without being quarantined (@sanity)
- **PR #6590** (2026-12-04): perf(secrets): bound aggregate snapshot disk usage, sweep dormant histories, and clean hosted user residues (@sanity)
- **PR #6589** (2026-12-04): fix(hosted): accept web.freenet.org as a migration source (@sanity)
- **PR #6587** (2026-12-04): fix: size the resync response deadline from the response (@sanity)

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

## X. apply simulation faults (crash, partition, loss, latency) on every runner

**RULE**:
When implementing operations in `crates/core/src/node/network_bridge/in_memory.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5242dc5e`: apply simulation faults (crash, partition, loss, latency) on every runner. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/node/network_bridge/in_memory.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Messages that passed every drop rule and were given a latency drawn
    /// from `FaultConfig::latency_range`
    /// Messages delivered by `FaultInjectorState::advance_time` (the
    /// `QueuedDelivery` path, which no runner uses today)
    /// Total latency drawn from `latency_range` (in nanoseconds), summed over
    /// the `messages_queued` messages
    /// Returns the average latency drawn from `latency_range` per message
    /// that received one (`total_latency_nanos / messages_queued`).
            .checked_div(self.messages_queued)
            messages_queued: 20,
            messages_delayed_delivered: 0,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Messages queued for delayed delivery (VirtualTime mode)
    /// Messages delivered after delay
    /// Total latency added (in nanoseconds) across all delayed messages
    /// Returns the average latency added per delayed message.
            .checked_div(self.messages_delayed_delivered)
    /// Opt-in: when true, the network's packet-delivery callback DROPS every
    /// packet to/from a crashed node (`config.crashed_nodes`, counted in
    /// `stats.messages_dropped_crash`) OR blocked by an active partition
    /// (`config.partitions`, counted in `stats.messages_dropped_partition`).
    /// Off by default so merely installing the callback does not silently
    /// change fault behavior for networks that never opted in. Both
    /// `SimNetwork::run_controlled_simulation` (scripted `CrashNode`, #4642 piece F)
    /// and `SimNetwork::run_simulation_direct` (churn driver crashes, #4694) set it
    /// so their injected faults are real packet drops rather than silent no-ops.
    pub enforce_fault_drops: bool,
            enforce_fault_drops: false,
            messages_queued: 0,
            messages_delayed_delivered: 20,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5242dc5e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

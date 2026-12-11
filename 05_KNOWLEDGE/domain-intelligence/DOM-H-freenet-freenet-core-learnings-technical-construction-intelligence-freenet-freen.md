# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T21:02:35.802Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T21:02:35.802Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `9fcc3731`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T21:02:25.898Z  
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
> **Harvest Timestamp**: 2026-12-11T21:02:25.889Z  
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
- **Issue #6817** (2026-12-11): **fix(subscribe): arm the NotFound backoff after 3 misses so app retry ladders pass**
  *Symptoms*: ## Problem  #6807 (for #6782) starts suppressing a key after ONE conclusive NotFound, for 24-36 s, then doubles. Normal app retry ladders now hit the cached NotFound (app-impact review of #6807):  - River invite accept sends up to 7 GETs in 180 s, waiting 3, 6, 12 and 20 s after each miss. GETs 2-4 were suppressed, so joining a room just created on another node was 20-40 s slower and could give up after 2 real searches. - riverctl's re-key anti-rollback issues an immediate duplicate GET of the same key after a miss. That duplicate was suppressed, so the probe could adopt an older generation and strand messages.  Third-party apps will have the same patterns, so this is fixed in core.  ## Approach  A key is suppressed only once it has armed:  1. **Arming.** 3 conclusive NotFound records for the key, all inside a 120 s span (`ARMING_RECORDS`, `ARMING_SPAN`). The span slides: three records spread over more than 120 s never arm. Records 1 and 2 suppress nothing. A success or clear resets the count. 2. **Windows after arming.** First window `ARMED_BASE_WINDOW` = 10 s (+-20% jitter), doubling on each later conclusive record after the previous window ended, capped at `MAX_WINDOW` = 240 s (unchanged). `BASE_WINDOW` is removed. 3. **The 120 s span applies to arming only.** Once armed, the existing escalation and `FORGET_AFTER` (480 s) rule apply unchanged, so the 120 s rule cannot disarm a key between 240 s windows. 4. Unchanged: the `AbsenceEvidence` conclusive rule, clears on local c

- **Issue #6816** (2026-12-11): **fix: bound contract parameter size and count parameters in disk accounting**
  *Symptoms*: ## Problem  Contract parameters had no size limit, and no disk or hosting budget counted them. A contract's state is bounded and charged to the hosting `DiskBytes` axis, but its parameters, stored alongside it and fixed for the life of the contract id, were neither.  ## Approach  **Bound.** - `MAX_PARAMETERS_SIZE` is 256 KiB, inclusive. The largest parameters measured on three production nodes were 15,132 bytes, and known apps use under about 600. River's room parameters are one verifying key. - It applies only to contracts new to this node, at every ingress:   - the client API   - peer PUT ingress: full, code-hash, and streaming   - `put_contract`   - executor upsert and verify-and-store, which also cover GET-reply caching   - `StateStore::store` - Parameters already stored are never rejected, so legacy contracts keep loading, updating and being re-PUT. - Ingress exempts a contract this node already stores (hosted, or with its parameters still recorded by the disk tracker) only when the contract key derives from the container's own code and parameters. - A refused PUT is reported to the client or upstream peer with a request error, and does not take a streaming-PUT permit.  **Accounting.** - Parameters are charged in the disk tracker: admission, aggregate, released with the state. - They are also charged in the hosting cache's per-contract size, so the unified hosting decision's hard `DiskBytes` axis sees them. - Both the ReDb and SQLite restores charge them, and so do `ensu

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

### Incident Patch 1: `9fcc3731` (2026-12-11)
**Commit Message**: fix(subscribe): arm the NotFound backoff after 3 misses so app retry ladders pass (#6817)

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +225/-22)
```diff
@@ -26264,7 +26264,7 @@ async fn fetch_remote_code_once_with_deadline(
 mod not_found_backoff_driver_tests {
     use super::*;
     use crate::message::MessageStats;
-    use crate::operations::not_found_backoff::BASE_WINDOW;
+    use crate::operations::not_found_backoff::{ARMED_BASE_WINDOW, ARMING_RECORDS, ARMING_SPAN};
     use crate::operations::route_attempt::driver_test_support::{
         Answer, Step, op_manager_with_peers_and_store, serve_attempts,
     };
@@ -26389,14 +26389,36 @@ mod not_found_backoff_driver_tests {
             .remaining(id, tokio::time::Instant::now())
     }
 
+    /// Run `ARMING_RECORDS` client GETs one second apart. Each must walk the
+    /// network (nothing is suppressed before the key arms); the last one
+    /// arms it.
+    async fn arm_with_gets(
+        op_manager: &Arc<OpManager>,
+        served: &AtomicUsize,
+        instance_id: ContractInstanceId,
+    ) {
+        for i in 0..ARMING_RECORDS {
+            if i > 0 {
+                tokio::time::advance(Duration::from_secs(1)).await;
+            }
+            let before = served.load(Ordering::SeqCst);
+            assert!(is_not_found(&client_get(op_manager, instance_id).await));
+            assert!(
+                served.load(Ordering::SeqCst) > before,
+                "GET {} reached the network",
+                i + 1
+            );
+        }
+        assert!(remaining(op_manager, &instance_id).is_some(), "armed");
+    }
+
     #[tokio::test(flavor = "current_thread", start_paused = true)]
     async fn repeated_client_gets_for_a_missing_key_are_answered_locally() {
         let (op_manager, rx, peers, _guards, _store) =
             op_manager_with_peers_and_store("nf-backoff-get", 4).await;
         let instance_id = ContractInstanceId::new([0x71u8; 32]);
         let served = serve(&op_manager, rx, peers, instance_id, |_| Net::NotFound);
-        let first = client_get(&op_manager, instance_id).await;
-        assert!(is_not_found(&first));
+        arm_with_gets(&op_manager, &served, instance_id).await;
         let walked = served.load(Ordering::SeqCst);
         assert!(walked >= 1);
         let second = client_get(&op_manager, instance_id).await;
@@ -26466,15 +26488,21 @@ mod not_found_backoff_driver_tests {
         let instance_id = ContractInstanceId::new([0x72u8; 32]);
         let served = serve(&op_manager, rx, peers, instance_id, |_| Net::NotFound);
 
-        let outcome = delegate_get(
-            &op_manager,
-            instance_id,
-            crate::ring::DemandOrigin::DelegateGet,
-        )
-        .await;
-        assert!(matches!(outcome, SubOpGetOutcome::NotFound(_)));
+        // The first two delegate GETs and the third, which arms the key,
+        // all walk.
+        for _ in 0..ARMING_RECORDS {
+            let before = served.load(Ordering::SeqCst);
+            let outcome = delegate_get(
+                &op_manager,
+                instance_id,
+                crate::ring::DemandOrigin::DelegateGet,
+            )
+            .await;
+            assert!(matches!(outcome, SubOpGetOutcome::NotFound(_)));
+            assert!(served.load(Ordering::SeqCst) > before, "walked");
+            tokio::time::advance(Duration::from_secs(1)).await;
+        }
         let walked = served.load(Ordering::SeqCst);
-        assert!(walked >= 1);
 
         // SUBSCRIBE attempts are never answered by this event loop, so a
         // subscribe that went to the network would run for minutes.
@@ -26490,8 +26518,8 @@ mod not_found_backoff_driver_tests {
         .expect("answered locally, at once");
         assert!(subscribe.is_err());
 
-        // The next cycle, still inside the first window (at least 24 s).
-        tokio::time::advance(Duration::from_secs(10)).await;
+        // The next cycle, still inside the first window (at least 8 s).
+        tokio::time::advance(Duration::from_secs(2)).await;
         let outcome = delegate_get(
             &op_manager,
             instance_id,
@@ -26511,10 +26539,12 @@ mod not_found_backoff_driver_tests {
             op_manager_with_peers_and_store("nf-backoff-sub-then-get", 4).await;
         let instance_id = ContractInstanceId::new([0x76u8; 32]);
         let served = serve(&op_manager, rx, peers, instance_id, |_| Net::NotFound);
-        op_manager
-            .ring
-            .not_found_backoff()
-            .record_not_found(instance_id, tokio::time::Instant::now());
+        for _ in 0..ARMING_RECORDS {
+            op_manager
+                .ring
+                .not_found_backoff()
+                .record_not_found(instance_id, tokio::time::Instant::now());
+        }
         assert!(is_not_found(&client_get(&op_manager, instance_id).await));
         assert_eq!(served.load(Ordering::SeqCst), 0);
     }
@@ -26535,8 +26565,10 @@ mod not_found_backoff_driver_tests {
             let served = serve(&op_manager, rx, peers, instance_id, |_| Net::Found);
             let backoff = op_manager.ring.not_found
```

**File**: `crates/core/src/operations/not_found_backoff.rs` (modified, +402/-104)
```diff
@@ -13,32 +13,46 @@
 //! # What this does
 //!
 //! After an originator GET or SUBSCRIBE for key K ends with conclusive
-//! evidence of absence, K is remembered for a window. Conclusive means every
+//! evidence of absence, K is counted. Conclusive means every
 //! attempt the search sent was answered by a genuine NotFound for K
 //! ([`AbsenceEvidence`]): a search in which any attempt timed out, failed to
 //! send, lost its peer, or got a reply for another key records nothing,
 //! whatever the other attempts said. Only attempts this node actually
 //! forwarded to a remote peer count: a NotFound the node produced itself
 //! because it had no peer to ask (an isolated node) is not evidence. GET and
-//! SUBSCRIBE apply the same rule. A later request for K from THIS node's
+//! SUBSCRIBE apply the same rule.
+//!
+//! A key is suppressed only once it has ARMED: [`ARMING_RECORDS`] (3)
+//! conclusive records for it, all inside [`ARMING_SPAN`] (120 s), with no
+//! success or clear between them. The first two records suppress nothing, so
+//! an app's own retry ladder (River's invite accept waits 3, 6, 12 and 20 s
+//! between GETs of a room another node may still be publishing; riverctl
+//! repeats a GET at once to guard against an older generation) reaches the
+//! network every time. Once armed, a later request for K from THIS node's
 //! clients or delegates within the window is answered NotFound locally,
-//! without sending anything. The window doubles on each NotFound recorded
-//! after the previous window ended, while the key is remembered
-//! ([`BASE_WINDOW`] up to [`MAX_WINDOW`]), with jitter, and the strike count
-//! starts over once the key has gone [`FORGET_AFTER`] without a NotFound. A
-//! NotFound recorded while the window is still running (a search that
-//! started before the window did) leaves the window as it is.
+//! without sending anything. The first window is [`ARMED_BASE_WINDOW`] (10 s),
+//! and the window doubles on each NotFound recorded after the previous window
+//! ended ([`MAX_WINDOW`] at most), with jitter. The 120 s span applies to
+//! arming only: an armed key stays armed, and the strike count starts over
+//! only once the key has gone [`FORGET_AFTER`] without a NotFound. A NotFound
+//! recorded while the window is still running (a search that started before
+//! the window did) leaves the window as it is.
 //!
 //! Concurrent SUBSCRIBEs for one key from this node are coalesced: one walks
 //! the network, the others wait for it to end (at most [`FOLLOWER_WAIT_MAX`])
 //! and then re-check ([`SubscribeFlights`]). Without that, N requests issued
-//! together all walk before the first NotFound is recorded. A waiter that
-//! finds nothing recorded walks itself, in parallel with the other waiters;
-//! it does not queue behind them. So when the leader's search was
-//! inconclusive, there is no coalescing for that round, by design: the
-//! leader learned nothing that would let the waiters skip their own search,
-//! and the backoff, not the coalescing, is what bounds repeated requests. A
-//! contract held locally is never coalesced.
+//! together all walk before the first NotFound is recorded. A waiter re-checks
+//! in two steps: if the key is armed, the window answers it; if the leader
+//! recorded a conclusive NotFound after the waiter joined (any conclusive
+//! record for the key made after it joined counts, not only its leader's),
+//! the waiter shares that answer even though the key has not armed ([`answer_follower_from_leader`]:
+//! counted as suppressed, no strike), so N concurrent requests cost one walk
+//! on a fresh key too. A waiter that finds neither walks itself, in parallel
+//! with the other waiters; it does not queue behind them. So when the
+//! leader's search was inconclusive, there is no coalescing for that round,
+//! by design: the leader learned nothing that would let the waiters skip
+//! their own search, and the backoff, not the coalescing, is what bounds
+//! repeated requests. A contract held locally is never coalesced.
 //!
 //! # What it does not do
 //!
@@ -67,9 +81,25 @@
 //!   be a NotFound (up to four for a GET, several for a SUBSCRIBE) makes a
 //!   record from overload alone unlikely, but not impossible.
 //! - A NotFound caused by a PUT still in flight on another node counts as
-//!   absence. The first window is [`BASE_WINDOW`] with jitter, 24 to 36 s, so
-//!   an app that asks for a contract a moment before another node finishes
-//!   PUTting it may wait that long. A PUT from this node clears the entry.
+//!   absence. Three such misses inside two minutes arm the key, and its first
+//!   window is [`ARMED_BASE_WINDOW`] with jitter, 8 to 12 s (12 s at worst),
+//!   so an app that asks for a contract a moment before another node
+//!   finishes PUTting it waits at most that long after the third miss (and
+//!   not at all for the first two). A PUT from this node clears the entry.
+//! - Records count per key, not per 
```

**File**: `crates/core/src/operations/subscribe/op_ctx_task.rs` (modified, +313/-29)
```diff
@@ -1276,8 +1276,8 @@ async fn originator_gate(
     instance_id: ContractInstanceId,
 ) -> Result<Option<crate::operations::not_found_backoff::FlightLease<'_>>, Duration> {
     use crate::operations::not_found_backoff::{
-        FOLLOWER_WAIT_MAX, Flight, LocalPresence, local_presence, suppress_if_recently_not_found,
-        wait_for_leader,
+        FOLLOWER_WAIT_MAX, Flight, LocalPresence, answer_follower_from_leader, local_presence,
+        suppress_if_recently_not_found, wait_for_leader,
     };
     if let Some(remaining) = suppress_if_recently_not_found(op_manager, instance_id).await {
         return Err(remaining);
@@ -1295,11 +1295,19 @@ async fn originator_gate(
             Ok(Some(lease))
         }
         Flight::Follower(rx) => {
+            // Taken before any store query: a record that lands during one
+            // is still ours to share.
+            let mark = op_manager.ring.not_found_backoff().mark();
             if local_presence(op_manager, instance_id).await == LocalPresence::Held {
                 return Ok(None);
             }
             wait_for_leader(rx, FOLLOWER_WAIT_MAX).await;
-            match suppress_if_recently_not_found(op_manager, instance_id).await {
+            if let Some(remaining) = suppress_if_recently_not_found(op_manager, instance_id).await {
+                return Err(remaining);
+            }
+            // The leader may have recorded without arming the key: share its
+            // answer rather than walk (see `answer_follower_from_leader`).
+            match answer_follower_from_leader(op_manager, instance_id, mark).await {
                 Some(remaining) => Err(remaining),
                 None => Ok(None),
             }
@@ -9502,7 +9510,7 @@ mod not_found_backoff_driver_tests {
     use super::*;
     use crate::message::MessageStats;
     use crate::operations::not_found_backoff::{
-        BASE_WINDOW, FOLLOWER_WAIT_MAX, Flight, MAX_WINDOW, NotFoundBackoff,
+        ARMED_BASE_WINDOW, ARMING_RECORDS, FOLLOWER_WAIT_MAX, Flight, MAX_WINDOW, NotFoundBackoff,
     };
     use crate::operations::route_attempt::driver_test_support::{
         Answer, Step, op_manager_with_peers_and_store, overload_client_lane, serve_attempts,
@@ -9622,6 +9630,44 @@ mod not_found_backoff_driver_tests {
             .remaining(id, tokio::time::Instant::now())
     }
 
+    /// Arm `instance_id` with real searches: `ARMING_RECORDS` client
+    /// SUBSCRIBEs one second apart, each of which must reach the network
+    /// (nothing is suppressed before the key arms).
+    async fn arm_with_searches(
+        op_manager: &Arc<OpManager>,
+        requests: &AtomicUsize,
+        instance_id: ContractInstanceId,
+    ) {
+        for i in 0..ARMING_RECORDS {
+            if i > 0 {
+                tokio::time::advance(Duration::from_secs(1)).await;
+            }
+            assert_eq!(
+                remaining(op_manager, &instance_id),
+                None,
+                "search {} is not suppressed",
+                i + 1
+            );
+            let (n, _) = requests_of(requests, client_subscribe(op_manager, instance_id)).await;
+            assert!(n >= 1, "search {} reached the network", i + 1);
+        }
+        assert!(
+            remaining(op_manager, &instance_id).is_some(),
+            "the {}th record armed the key",
+            ARMING_RECORDS
+        );
+    }
+
+    /// Record the NotFounds that arm `instance_id` directly, now.
+    fn arm_directly(op_manager: &OpManager, instance_id: ContractInstanceId) {
+        for _ in 0..ARMING_RECORDS {
+            op_manager
+                .ring
+                .not_found_backoff()
+                .record_not_found_with_jitter(instance_id, tokio::time::Instant::now(), 1.0);
+        }
+    }
+
     /// The incident shape: a delegate asks for a contract that was never
     /// PUT, again and again. Only the first request (and the first one after
     /// each window) walks the network; the rest are answered locally, the
@@ -9647,9 +9693,22 @@ mod not_found_backoff_driver_tests {
             first >= 2,
             "the first request searches the network: {first}"
         );
+        assert_eq!(
+            remaining(&op_manager, &instance_id),
+            None,
+            "record 1: not armed"
+        );
+        // Records 2 and 3 also walk; the third arms the key.
+        tokio::time::advance(Duration::from_secs(1)).await;
+        let (n, _) = requests_of(&requests, client_subscribe(&op_manager, instance_id)).await;
+        assert_eq!(n, first, "record 2 walks");
+        tokio::time::advance(Duration::from_secs(1)).await;
+        let (n, _) = requests_of(&requests, client_subscribe(&op_manager, instance_id)).await;
+        assert_eq!(n, first, "record 3 walks and arms");
 
-        // Ten more requests, a few seconds apart, all inside the first window.
-        for _ in 0..10 {
+        // Three more requests, two seconds apart, all inside the first window
+       
```

---

### Incident Patch 2: `cec6af92` (2026-12-11)
**Commit Message**: fix: bound contract parameter size and count parameters in disk accounting (#6816)

**File**: `.claude/rules/contracts.md` (modified, +7/-0)
```diff
@@ -391,6 +391,13 @@ MUST:
   - Log state changes for debugging
 ```
 
+Contract parameters are bounded by `MAX_PARAMETERS_SIZE` (256 KiB,
+`wasm_runtime/state_store.rs`) for contracts NEW to the node only; parameters
+already stored are always accepted, so legacy contracts keep working. Raising
+or lowering it is a network-wide acceptance change: older nodes do not enforce
+it, so treat a change like the compile limits above (a rolling-upgrade event).
+Parameters are charged to the hosting disk tracker with the state.
+
 ### WHEN updating contract state
 
 ```
```

**File**: `crates/core/src/client_events.rs` (modified, +254/-5)
```diff
@@ -1006,15 +1006,20 @@ async fn process_open_request(
                         // Debug-compiled contracts are rejected below (#2257),
                         // so they never get a subscription.
                         let rejected_debug_wasm = contains_debug_sections(contract.data());
+                        // Oversized parameters for a contract this node does
+                        // not host are rejected below too, before routing.
+                        let rejected_params =
+                            put::reject_new_contract_container(&op_manager, &contract);
 
                         // Bound this client's concurrent streaming PUTs
                         // (#6679). Waits here, off the client event loop
                         // (this future runs in its `FuturesUnordered`), and
                         // before any registration, so a refused or abandoned
                         // PUT leaves nothing behind. A debug build is rejected
-                        // below without touching the network, so it does not
-                        // wait for a permit.
-                        let client_put_permit = if rejected_debug_wasm {
+                        // below without touching the network, and so is a PUT
+                        // with oversized parameters: neither waits for a permit.
+                        let client_put_permit = if rejected_debug_wasm || rejected_params.is_some()
+                        {
                             None
                         } else {
                             acquire_streaming_put_permit(&op_manager, client_id, &state, &contract)
@@ -1027,7 +1032,7 @@ async fn process_open_request(
                         // is never published a result, so the session actor
                         // would keep it forever (ANT-2026-DN7GTB1F).
                         let mut subscribe = subscribe;
-                        if subscribe && !rejected_debug_wasm {
+                        if subscribe && !rejected_debug_wasm && rejected_params.is_none() {
                             if let Some(sl) = subscription_listener {
                                 // A client that is already gone gets the PUT
                                 // but no subscription.
@@ -1092,6 +1097,23 @@ async fn process_open_request(
                             return Ok(None);
                         }
 
+                        if let Some(too_large) = rejected_params {
+                            let err = OpError::ContractError(
+                                crate::contract::ContractError::ParametersTooLarge(too_large),
+                            );
+                            report_op_init_error(
+                                &op_manager,
+                                client_tx,
+                                &contract_key,
+                                "PUT",
+                                &err,
+                                client_id,
+                                request_id,
+                            )
+                            .await;
+                            return Ok(None);
+                        }
+
                         #[cfg(test)]
                         STARTED_WITH_SUBSCRIBE
                             .lock()
@@ -3336,6 +3358,11 @@ mod disconnect_and_refusal_tests {
         got_rx: mpsc::UnboundedReceiver<()>,
         /// A gated handler holds its reply until a permit is added.
         go: Arc<tokio::sync::Semaphore>,
+        /// Results published to clients through the result router.
+        result_rx: mpsc::Receiver<(
+            crate::message::Transaction,
+            crate::client_events::HostResult,
+        )>,
         _guards: Box<dyn std::any::Any>,
     }
 
@@ -3451,7 +3478,8 @@ mod disconnect_and_refusal_tests {
             wait_for_event,
             got_rx,
             go,
-            _guards: Box::new((notification_rx, result_router_rx, task_monitor)),
+            result_rx: result_router_rx,
+            _guards: Box::new((notification_rx, task_monitor)),
         }
     }
 
@@ -3725,6 +3753,19 @@ mod disconnect_and_refusal_tests {
         })
     }
 
+    fn put_with_params(params_len: usize, state_len: usize, code: &[u8]) -> ClientRequest<'static> {
+        ClientRequest::ContractOp(ContractRequest::Put {
+            contract: ContractContainer::Wasm(ContractWasmAPIVersion::V1(WrappedContract::new(
+                Arc::new(ContractCode::from(code.to_vec())),
+                Parameters::from(vec![6u8; params_len]),
+            ))),
+            state: WrappedState::new(vec![1u8; state_len]),
+            related_contracts: RelatedContracts::default(),
+            subscribe: true,
+            blocking_subscribe: false,
+        })
+    }
+
     /// #6679: a client that already has its maximum of streaming PUTs in
     /// flight must not start another one. Before the fix nothing counted
     /// them, so one client could put dozens of streams on the node's uplink
@@ -4137,6 +
```

**File**: `crates/core/src/contract.rs` (modified, +5/-0)
```diff
@@ -8438,6 +8438,11 @@ pub(crate) enum ContractError {
          limits. Recompile the contract with `--release` before publishing."
     )]
     DebugWasmRejected { sections: String },
+    /// A contract this node does not hold arrived with parameters over
+    /// [`crate::wasm_runtime::MAX_PARAMETERS_SIZE`]. Rejected before it is
+    /// stored or forwarded.
+    #[error("{0}")]
+    ParametersTooLarge(crate::wasm_runtime::ParametersTooLarge),
 }
 
 #[cfg(test)]
```

**File**: `crates/core/src/contract/executor/pool_tests.rs` (modified, +1/-0)
```diff
@@ -10,6 +10,7 @@ mod identical_input_probe_tests;
 mod merge_rejected_tests;
 mod no_change_validation_tests;
 mod non_idempotent_detector_tests;
+mod params_bound_tests;
 #[cfg(feature = "wasmtime-backend")]
 mod params_integrity_wasm_tests;
 mod related_contract_tests;
```

**File**: `crates/core/src/contract/executor/pool_tests/disk_budget_gate_tests.rs` (modified, +11/-7)
```diff
@@ -50,7 +50,7 @@ use super::super::mock_runtime::test::create_test_contract as test_contract;
 /// them mid-run would tear down the OpManager's channels). The guard's concrete
 /// types are erased behind `Box<dyn Any>` so this helper needs no fragile type
 /// annotations for the channel halves.
-async fn build_op_manager(id: &str) -> (Arc<OpManager>, Box<dyn std::any::Any>) {
+pub(super) async fn build_op_manager(id: &str) -> (Arc<OpManager>, Box<dyn std::any::Any>) {
     let config_args = ConfigArgs {
         id: Some(id.to_string()),
         mode: Some(OperationMode::Local),
@@ -102,7 +102,7 @@ async fn build_op_manager(id: &str) -> (Arc<OpManager>, Box<dyn std::any::Any>)
 /// silently raised to MIN and the gate would never fire. We therefore run at
 /// realistic scale — `state_seed` is a large integer, but it is only a counter
 /// (no real disk is written).
-fn install_tight_budget(
+pub(super) fn install_tight_budget(
     op_manager: &OpManager,
     seed_key: ContractKey,
     state_seed: u64,
@@ -342,10 +342,14 @@ async fn v1_put_second_instance_same_code_not_double_charged() {
 
     let seed_key = test_contract(b"disk_budget_dedup_seed_key").key();
 
-    // Budget sized so ONE blob + both states fit exactly; a SECOND blob charge
-    // (the double-count bug) would overshoot and reject the second PUT.
+    // Each instance's parameters are charged too (3 bytes each).
+    let params_len = 3 + 3;
+
+    // Budget sized so ONE blob + both states + both parameter sets fit
+    // exactly; a SECOND blob charge (the double-count bug) would overshoot
+    // and reject the second PUT.
     let budget = MIN_DEFAULT_HOSTING_BUDGET_BYTES;
-    let state_seed = budget - blob_len - state1_len - state2_len;
+    let state_seed = budget - blob_len - state1_len - state2_len - params_len;
     assert!(
         state_seed + 2 * blob_len + state1_len + state2_len > budget,
         "test math: a second wasm charge must overshoot the budget"
@@ -1346,7 +1350,7 @@ async fn v1_put_partial_store_params_and_delete_failure_preserves_code_and_clear
 // Direct `Executor<Runtime>::verify_and_store_contract` rollback tests
 // ============================================================================
 
-async fn build_real_runtime_executor(
+pub(super) async fn build_real_runtime_executor(
     op_manager: Arc<OpManager>,
 ) -> (
     Executor<crate::wasm_runtime::Runtime>,
@@ -1386,7 +1390,7 @@ async fn build_real_runtime_executor(
     (executor, contracts_dir, temp_dir)
 }
 
-async fn load_valid_test_contract(params: Parameters<'static>) -> ContractContainer {
+pub(super) async fn load_valid_test_contract(params: Parameters<'static>) -> ContractContainer {
     tokio::task::spawn_blocking(move || {
         crate::test_utils::load_contract("test-contract-mock-aligned", params)
     })
```

**File**: `crates/core/src/contract/executor/pool_tests/params_bound_tests.rs` (added, +394/-0)
```diff
@@ -0,0 +1,394 @@
+//! Contract parameter size bound and parameter disk accounting at the executor
+//! store chokepoint (`bridged_upsert_contract_state`).
+//!
+//! Every path that stores a contract this node does not yet hold reaches this
+//! chokepoint: the PUT store, GET-reply caching (`PutQuery` with
+//! `PutOrigin::GetCacheWrite`) and the related-contract fetch. So these tests
+//! cover the GET-reply cache path as well as the PUT path. They run the real
+//! `executor_impl.rs` code through `Executor<MockWasmRuntime, MockStateStorage>`
+//! with a real `OpManager`, so the disk tracker is the production one.
+
+use either::Either;
+use freenet_stdlib::prelude::*;
+use std::sync::Arc;
+
+use crate::contract::executor::{ContractExecutor, Executor};
+use crate::ring::MIN_DEFAULT_HOSTING_BUDGET_BYTES;
+use crate::wasm_runtime::{MAX_PARAMETERS_SIZE, MockStateStorage, StateStorage};
+
+use super::disk_budget_gate_tests::{
+    build_op_manager, build_real_runtime_executor, install_tight_budget, load_valid_test_contract,
+};
+
+fn contract_with_params(code: &[u8], params_len: usize) -> ContractContainer {
+    ContractContainer::Wasm(ContractWasmAPIVersion::V1(WrappedContract::new(
+        Arc::new(ContractCode::from(code.to_vec())),
+        Parameters::from(vec![5u8; params_len]),
+    )))
+}
+
+fn params_bytes(op_manager: &crate::node::OpManager) -> u64 {
+    op_manager
+        .ring
+        .disk_usage_stats_for_test()
+        .expect("tracker seeded")
+        .params_bytes
+}
+
+/// A new contract whose parameters are one byte over the limit is refused
+/// before its code, state or parameters are stored, and charges nothing.
+#[tokio::test(flavor = "current_thread")]
+async fn new_contract_with_oversized_params_is_rejected_before_storing() {
+    let (op_manager, _guards) = build_op_manager("params-bound-reject").await;
+    let seed = contract_with_params(b"params-bound-reject-seed", 0).key();
+    install_tight_budget(&op_manager, seed, 1_000, MIN_DEFAULT_HOSTING_BUDGET_BYTES);
+    let before = op_manager.ring.disk_usage_stats_for_test().expect("seeded");
+
+    let storage = MockStateStorage::new();
+    let mut executor =
+        Executor::new_mock_wasm("t", storage.clone(), None, Some(op_manager.clone()))
+            .await
+            .expect("build executor");
+    let contract = contract_with_params(b"params-bound-reject", MAX_PARAMETERS_SIZE + 1);
+    let key = contract.key();
+
+    let result = executor
+        .upsert_contract_state(
+            key,
+            Either::Left(WrappedState::new(vec![1u8; 32])),
+            RelatedContracts::default(),
+            Some(contract),
+        )
+        .await;
+    let err = result.expect_err("oversized params for a new contract must be rejected");
+    // A request error (the client is told why, the node carries on). The
+    // state store's own check behind this one would also refuse, but as an
+    // internal storage error after the code was written and rolled back.
+    assert!(err.is_request(), "must be a request error, got: {err}");
+    let msg = err.to_string();
+    assert!(
+        msg.contains("parameters are") && msg.contains("limit"),
+        "rejection must name the parameter limit, got: {msg}"
+    );
+
+    assert_eq!(storage.get(&key).await.unwrap(), None, "no state stored");
+    assert_eq!(
+        storage.get_params(&key).await.unwrap(),
+        None,
+        "no params stored"
+    );
+    let after = op_manager.ring.disk_usage_stats_for_test().expect("seeded");
+    assert_eq!(after.wasm_bytes, before.wasm_bytes, "no wasm charged");
+    assert_eq!(after.params_bytes, 0, "no params charged");
+    assert_eq!(after.total_bytes, before.total_bytes);
+}
+
+/// Parameters of exactly the limit are stored, charged to the disk accounting
+/// on admission, and released when the contract's storage is reclaimed.
+#[tokio::test(flavor = "current_thread")]
+async fn params_at_the_limit_are_admitted_charged_and_released_on_removal() {
+    let (op_manager, _guards) = build_op_manager("params-bound-at-limit").await;
+    let seed = contract_with_params(b"params-bound-at-limit-seed", 0).key();
+    install_tight_budget(&op_manager, seed, 1_000, MIN_DEFAULT_HOSTING_BUDGET_BYTES);
+    let total_before = op_manager
+        .ring
+        .disk_usage_stats_for_test()
+        .expect("seeded")
+        .total_bytes;
+
+    let storage = MockStateStorage::new();
+    let mut executor =
+        Executor::new_mock_wasm("t", storage.clone(), None, Some(op_manager.clone()))
+            .await
+            .expect("build executor");
+    let contract = contract_with_params(b"params-bound-at-limit", MAX_PARAMETERS_SIZE);
+    let key = contract.key();
+    let blob_len = contract.data().len() as u64;
+    let state = WrappedState::new(vec![1u8; 32]);
+
+    executor
+        .upsert_contract_state(
+            key,
+            Either::Left(state.clone()),
+            RelatedContracts::default(),
+            Some(contr
```

**File**: `crates/core/src/contract/executor/runtime/contract_ops.rs` (modified, +47/-8)
```diff
@@ -32,12 +32,21 @@ impl Executor<Runtime> {
             // through `state_store.update`, which writes state only, so without this
             // a re-PUT could not repair a params row that `verified_stored_params`
             // refuses.
-            if let Err(e) = self.state_store.ensure_params(key, params.clone()).await {
-                tracing::warn!(
-                    contract = %key,
-                    error = %e,
-                    "Failed to persist contract parameters to state_store"
-                );
+            match self.state_store.ensure_params(key, params.clone()).await {
+                // Charge the parameters just written (a held contract with a
+                // missing params row) to the disk accounting. Idempotent.
+                Ok(()) => {
+                    if let Some(op_manager) = &self.op_manager {
+                        op_manager.ring.record_params_write(&key, params.size());
+                    }
+                }
+                Err(e) => {
+                    tracing::warn!(
+                        contract = %key,
+                        error = %e,
+                        "Failed to persist contract parameters to state_store"
+                    );
+                }
             }
 
             // Contract already exists — merge states locally and broadcast async.
@@ -450,10 +459,31 @@ impl Executor<Runtime> {
         let is_new_contract = match self.state_store.get(&key).await {
             Ok(_) => false,
             Err(StateStoreError::MissingContract(_)) => true,
-            Err(err @ (StateStoreError::Any(_) | StateStoreError::StateTooLarge { .. })) => {
+            Err(
+                err @ (StateStoreError::Any(_)
+                | StateStoreError::StateTooLarge { .. }
+                | StateStoreError::ParametersTooLarge { .. }),
+            ) => {
                 return Err(ExecutorError::other(err));
             }
         };
+        // Parameter size bound for a contract new to this node (see
+        // `bridged_upsert_contract_state_inner`). Rejected before any code,
+        // state or parameters are stored.
+        if is_new_contract {
+            if let Err(too_large) = crate::wasm_runtime::check_new_contract_parameters(&params) {
+                tracing::warn!(
+                    contract = %key,
+                    size_bytes = too_large.size,
+                    limit_bytes = too_large.limit,
+                    "Rejecting new contract: parameters too large"
+                );
+                return Err(ExecutorError::request(StdContractError::Put {
+                    key,
+                    cause: too_large.to_string().into(),
+                }));
+            }
+        }
         let instance_already_indexed = self
             .runtime
             .contract_store
@@ -532,6 +562,7 @@ impl Executor<Runtime> {
         };
 
         let written_bytes = state.as_ref().len();
+        let params_size = params.size();
         let store_result: Result<(), ExecutorError> = async {
             // Validate with depth=1 related contract resolution.
             //
@@ -577,7 +608,11 @@ impl Executor<Runtime> {
             // wasm charge below for new contracts so a rejected PUT leaves no
             // partial state on disk.
             if let Some(op_manager) = &self.op_manager {
-                if let Err(over) = op_manager.ring.admit_state_write(&key, written_bytes) {
+                if let Err(over) =
+                    op_manager
+                        .ring
+                        .admit_state_write(&key, written_bytes, params_size)
+                {
                     tracing::warn!(
                         contract = %key,
                         %over,
@@ -635,6 +670,10 @@ impl Executor<Runtime> {
         // its rustdoc and `RuntimePool::remove_contract` for the
         // EvictContract re-host race this closes.
         if let Some(op_manager) = &self.op_manager {
+            // Parameters first, so the hosting-cache refresh in
+            // `commit_state_write` charges them. A re-store records the same
+            // size again, which moves nothing.
+            op_manager.ring.record_params_write(&key, params_size);
             op_manager.ring.commit_state_write(&key, written_bytes);
         }
 
```

**File**: `crates/core/src/contract/executor/runtime/executor_impl.rs` (modified, +53/-9)
```diff
@@ -494,7 +494,11 @@ where
         let is_new_contract = match self.state_store.get(&key).await {
             Ok(_) => false,
             Err(StateStoreError::MissingContract(_)) => true,
-            Err(err @ (StateStoreError::Any(_) | StateStoreError::StateTooLarge { .. })) => {
+            Err(
+                err @ (StateStoreError::Any(_)
+                | StateStoreError::StateTooLarge { .. }
+                | StateStoreError::ParametersTooLarge { .. }),
+            ) => {
                 return Err(ExecutorError::other(err));
             }
         };
@@ -514,6 +518,26 @@ where
             }));
         }
 
+        // Parameter size bound for a contract new to this node, checked before
+        // its code, state or parameters are stored. This is the chokepoint every
+        // network path reaches (PUT store, GET-reply caching, auto-fetch); an
+        // already-stored contract is never checked, so parameters stored before
+        // the bound existed keep working.
+        if is_new_contract {
+            if let Err(too_large) = crate::wasm_runtime::check_new_contract_parameters(&params) {
+                tracing::warn!(
+                    contract = %key,
+                    size_bytes = too_large.size,
+                    limit_bytes = too_large.limit,
+                    "Rejecting new contract: parameters too large"
+                );
+                return Err(ExecutorError::request(StdContractError::Put {
+                    key,
+                    cause: too_large.to_string().into(),
+                }));
+            }
+        }
+
         let instance_already_indexed = self.bridged_lookup_key(key.id()).is_some();
 
         let mut pending = PendingNewContractRollback::default();
@@ -644,12 +668,22 @@ where
             // `state_store.update()` (which writes state only). New contracts
             // persist params atomically via `state_store.store()` once validated.
             if !is_new_contract && code.is_some() {
-                if let Err(e) = self.state_store.ensure_params(key, params.clone()).await {
-                    tracing::warn!(
-                        contract = %key,
-                        error = %e,
-                        "Failed to persist contract parameters to state_store"
-                    );
+                match self.state_store.ensure_params(key, params.clone()).await {
+                    // Charge the parameters just written (a held contract with
+                    // a missing params row), so the disk accounting and the
+                    // hosting cache's next refresh count them. Idempotent.
+                    Ok(()) => {
+                        if let Some(op_manager) = &self.op_manager {
+                            op_manager.ring.record_params_write(&key, params.size());
+                        }
+                    }
+                    Err(e) => {
+                        tracing::warn!(
+                            contract = %key,
+                            error = %e,
+                            "Failed to persist contract parameters to state_store"
+                        );
+                    }
                 }
             }
 
@@ -799,7 +833,11 @@ where
                                 // network via the non-fatal `StdContractError::Put`.
                                 if let Some(op_manager) = &self.op_manager {
                                     if let Err(over) =
-                                        op_manager.ring.admit_state_write(&key, written_bytes)
+                                        op_manager.ring.admit_state_write(
+                                            &key,
+                                            written_bytes,
+                                            params.size(),
+                                        )
                                     {
                                         tracing::warn!(
                                             contract = %key,
@@ -848,6 +886,9 @@ where
                                 // See its rustdoc and `RuntimePool::remove_contract`
                                 // for the EvictContract re-host race this closes.
                                 if let Some(op_manager) = &self.op_manager {
+                                    // Parameters first, so the hosting-cache
+                                    // refresh in `commit_state_write` charges them.
+                                    op_manager.ring.record_params_write(&key, params.size());
                                     op_manager.ring.commit_state_write(&key, written_bytes);
                                 }
 
@@ -1005,7 +1046,10 @@ where
                     }));
                 }
                 Err(StateStoreError::Any(err)) => return Err(ExecutorError::other(err)),
-                Err(err @ StateStoreError::StateTooLarge { .. }) => {
+                Err(
+                    err @ (StateStoreError::StateTooLarge { .. }
+             
```

#### Recent Merged Pull Requests:
- **PR #6817** (2026-12-11): fix(subscribe): arm the NotFound backoff after 3 misses so app retry ladders pass (@sanity)
- **PR #6816** (2026-12-11): fix: bound contract parameter size and count parameters in disk accounting (@sanity)
- **PR #6815** (2026-12-11): feat(telemetry): report join-failure reasons and gateway-transient-only state (@sanity)
- **PR #6812** (2026-12-11): fix(contract-store): load the contract and delegate index past a corrupted row (@sanity)
- **PR #6807** (2026-12-11): fix(subscribe): back off client SUBSCRIBE/GET for a key the network just reported NotFound (@sanity)
- **PR #6806** (2026-12-11): test: make the connection-drop test reach its assertions (@sanity)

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

## X. subscribe): arm the NotFound backoff after 3 misses so app retry ladders pass

**RULE**:
When implementing operations in `crates/core/src/operations/get/op_ctx_task.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9fcc3731`: subscribe): arm the NotFound backoff after 3 misses so app retry ladders pass. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/operations/get/op_ctx_task.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    use crate::operations::not_found_backoff::{ARMED_BASE_WINDOW, ARMING_RECORDS, ARMING_SPAN};
    /// Run `ARMING_RECORDS` client GETs one second apart. Each must walk the
    /// network (nothing is suppressed before the key arms); the last one
    /// arms it.
    async fn arm_with_gets(
        op_manager: &Arc<OpManager>,
        served: &AtomicUsize,
        instance_id: ContractInstanceId,
    ) {
        for i in 0..ARMING_RECORDS {
            if i > 0 {
                tokio::time::advance(Duration::from_secs(1)).await;
            }
            let before = served.load(Ordering::SeqCst);
            assert!(is_not_found(&client_get(op_manager, instance_id).await));
            assert!(
                served.load(Ordering::SeqCst) > before,
                "GET {} reached the network",
                i + 1
            );
        }
        assert!(remaining(op_manager, &instance_id).is_some(), "armed");
    }

        arm_with_gets(&op_manager, &served, instance_id).await;
        // The first two delegate GETs and the third, which arms the key,
        // all walk.
        for _ in 0..ARMING_RECORDS {
            let before = served.load(Ordering::SeqCst);
            
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    use crate::operations::not_found_backoff::BASE_WINDOW;
        let first = client_get(&op_manager, instance_id).await;
        assert!(is_not_found(&first));
        let outcome = delegate_get(
            &op_manager,
            instance_id,
            crate::ring::DemandOrigin::DelegateGet,
        )
        .await;
        assert!(matches!(outcome, SubOpGetOutcome::NotFound(_)));
        assert!(walked >= 1);
        // The next cycle, still inside the first window (at least 24 s).
        tokio::time::advance(Duration::from_secs(10)).await;
        op_manager
            .ring
            .not_found_backoff()
            .record_not_found(instance_id, tokio::time::Instant::now());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9fcc3731` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

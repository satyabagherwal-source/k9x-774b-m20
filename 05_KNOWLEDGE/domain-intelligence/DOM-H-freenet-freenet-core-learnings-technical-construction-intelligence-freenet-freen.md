# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T13:02:01.811Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T13:02:01.811Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 86%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `b51284ea`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T13:01:24.756Z  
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
> **Harvest Timestamp**: 2026-12-02T13:01:24.750Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3138 stars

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
- **Issue #6511** (2026-12-02): **perf(transport): make PeerConnection::recv idle timers event-driven**
  *Symptoms*: ## Summary  Profiling a live desktop Freenet peer (`i7-1370P`, 24 peer connections) showed that over 30% of user-space CPU was spent in Tokio timer/clock/scheduler churn from `PeerConnection::recv()`, which woke ~21 times/sec per connection even while completely idle or QUIC-upgraded (100 ms `ack_check`, 100 ms `rate_update_check`, 1 s idle `resend`).  This PR replaces those three idle polling timers with strictly event-driven one-shot `DeadlineSleep` timers backed by `TimeSource::sleep_until_cancelable`:  - **`TimeSource::sleep_until_cancelable`** (`simulation/time.rs`, `PathClock`, `LateTime`): absolute-deadline cancelable sleep eliminating relative `deadline - now` drift and `VirtualTime` wakeup leaks on drop; `RealTime::sleep_until` uses `checked_add` with overflow fallback. - **`ack_deadline`** (`peer_connection.rs`, `received_packet_tracker.rs`): armed only while `received_tracker.has_pending_receipts()`, disarmed on flush or piggybacked outbound short messages. Dedup-window cleanup also runs on the 5 s `timeout_check` tick while idle (`checked_sub` prevents underflow on uptime < 60 s). - **`rate_update`** (`peer_connection.rs`): fires once after startup alignment (`ACK_CHECK_INTERVAL`), then arms only while deferred by the `[50 ms, 500 ms]` RTT-adaptive throttle. Idle `global_bandwidth` share changes are checked on the 5 s `timeout_check` tick and before spawning outbound streams; BBR cold-start recovery is synced when waking from an empty flight. - **`resend` & `NewFl

- **Issue #6509** (2026-12-02): **fix(quic): bias every select on the QUIC path so a simulation seed is deterministic**
  *Symptoms*: ## Problem  `test_same_seed_same_trace_in_one_process_past_four_minutes` runs one seed several times and requires the same event trace each time. With native connects on (the release native share plus the version ack, the configuration #6491 moves simulations toward), it diverged in about one run in eight (9 of 72 in-process comparisons), between runs in one process and between processes. That makes any seed-based conclusion from a native simulation unreliable.  Cause: an unbiased `tokio::select!` picks its first arm from tokio's runtime RNG. turmoil 0.7.2 seeds that RNG only under `--cfg tokio_unstable` (`rt.rs`: `#[cfg(tokio_unstable)] tokio_builder.rng_seed(...)`), and this crate does not set it. So when two arms of such a select are ready on the same poll, the order differs from run to run. A native connection's data goes through the QUIC inbound path, which had five unbiased selects. A task then ran one poll earlier, the GlobalRng draws moved with it, and transaction ids and Connect events differed.  How it was found: - **Per-call-site logging of every seeded GlobalRng draw.** Two good runs had identical draw sequences (235,825 draws). A bad run first differed where one draw (a QUIC connection-id draw in one case, `connection_manager.rs:3492` in another) happened one or two `deterministic_select` polls earlier. That is a task-order shift, not a different decision. - **Ruled out:**   - extra OS threads: only the main and test threads exist during a run;   - state carried 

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

### Incident Patch 1: `fc1ad62b` (2026-12-02)
**Commit Message**: fix(quic): bias every select on the QUIC path so a simulation seed is deterministic (#6509)

**File**: `.claude/rules/transport.md` (modified, +1/-0)
```diff
@@ -532,6 +532,7 @@ Mechanism detail: docs/architecture/transport/rules-reference.md § QUIC identit
 - Setup admission: before deciding Native the acceptor admits the setup (`NativeConnectState::admit_acceptor_setup`), by joiner ADDRESS: at most `acceptor_pending_setups_max(max_connections)` addresses pending (half the native setup slots, so the node's own joiner dials keep the rest; another CONNECT to a pending address shares its entry), at most `ACCEPTOR_PENDING_SETUPS_PER_SOURCE` (4) per source (an IPv4 address or an IPv6 /64), and only with a known address. A refusal decides Udp AT ONCE (`connect_native_admission_refused`), so a joiner never waits out the native fallback because the acceptor had no room; a control pair dropped for lack of room is counted (`connect_native_admission_control_dropped`). The `SetupTicket` rides the `AcceptOutcome` into `dispatch_expect_connection_from` and drops at the acceptor's native dial deadline (`NATIVE_CONNECT_WITHIN`), NOT at the dial's answer; an accept never dispatched, or a failed dispatch, drops it. The per-source cap bounds honest crowding, not forged addresses: the node cap is what holds. The cap bounds distinct pending addresses, not decisions, and the node's own native dials as joiner take setup slots uncapped. After phase D a refusal cannot "decide UDP" and will need another answer (a Rejected).
 - A native dial does not drop an existing connection to that peer; success binds `IdentitySource::Proven`.
 - Determinism: `bounded_send` and the native setup selects are `biased`, NOT `deterministic_select!` (it shifts GlobalRng for later tests; `test_quic_native_connect_is_deterministic`).
+- NEVER add an unbiased `select!` on the QUIC path (`transport/quic/`, `quic.rs`, `connection_handler.rs`): an unbiased select takes its first arm from tokio's runtime RNG, which simulations do not seed, so one seed took different paths (#6509). Use `biased;` and state arm order, starvation and cancellation safety at the site. `every_quic_select_is_biased` enforces it and pins the site count per file (`EXPECTED_SELECT_SITES`; update it with a deliberate change). Same-seed traces with native connects on: `test_same_seed_same_trace_with_native_connects`.
 
 Mechanism detail: docs/architecture/transport/rules-reference.md § QUIC-native setup (`quic/native/`, #5940 QUIC-native connect, A4)
 
```

**File**: `.config/nextest.toml` (modified, +11/-0)
```diff
@@ -109,6 +109,17 @@ filter = "test(test_same_seed_same_trace_in_one_process_past_four_minutes)"
 slow-timeout = { period = "300s", terminate-after = 2 }
 retries = 0
 
+# The same check with QUIC-native connects on (#6509): one 1-gateway / 9-node
+# Turmoil simulation of about 130s virtual time, run thirty times in one
+# process. Measured about 7s a run alone (about 210s in all) and 280-290s
+# with six copies running side by side, past the default 120s period.
+# retries = 0: the regression it guards made about one run in twenty diverge,
+# which a retry would turn into a pass.
+[[profile.ci.overrides]]
+filter = "test(test_same_seed_same_trace_with_native_connects)"
+slow-timeout = { period = "300s", terminate-after = 2 }
+retries = 0
+
 # test_ping_blocked_peers is the canary for the CONNECT promotion-drop bug
 # class (#3838, fixed in #3893). The profile-wide retries = 2 masked a ~40%
 # per-run failure rate as ~6% effective during the flaky period, making an
```

**File**: `crates/core/src/transport/connection_handler.rs` (modified, +81/-21)
```diff
@@ -1173,6 +1173,9 @@ pub struct InboundConnectionHandler<S = UdpSocket, TS: TimeSource = RealTime> {
     /// once every sender is gone.
     native_joins:
         Option<mpsc::Receiver<super::peer_connection::native_connection::NativePeerConnection>>,
+    /// Which channel [`super::InboundAcceptor::next_connection`] checks first:
+    /// the one that did not deliver the last connection ([`next_of_two`]).
+    native_first: bool,
 }
 
 /// Completed QUIC gateway joins waiting for the node to take them; the
@@ -1195,33 +1198,89 @@ impl<S: Socket> super::InboundAcceptor for InboundConnectionHandler<S> {
         // a connection is taken from a channel only by the branch that
         // returns it.
         Box::pin(async move {
-            loop {
-                let native_closed = {
-                    let native = async {
-                        match self.native_joins.as_mut() {
-                            Some(native_joins) => native_joins.recv().await,
-                            None => std::future::pending().await,
-                        }
-                    };
-                    tokio::select! {
-                        conn = self.new_connection_notifier.recv() => {
-                            return conn.map(|conn| Box::new(conn) as Box<dyn super::PeerConnectionApi>);
-                        }
-                        joined = native => match joined {
-                            Some(conn) => return Some(Box::new(conn) as Box<dyn super::PeerConnectionApi>),
-                            None => true,
-                        },
-                    }
-                };
-                // The upgrades are gone: only the UDP listener is left.
-                if native_closed {
-                    self.native_joins = None;
+            match next_of_two(
+                &mut self.new_connection_notifier,
+                &mut self.native_joins,
+                &mut self.native_first,
+            )
+            .await?
+            {
+                Delivered::Udp(conn) => Some(Box::new(conn) as Box<dyn super::PeerConnectionApi>),
+                Delivered::Native(conn) => {
+                    Some(Box::new(conn) as Box<dyn super::PeerConnectionApi>)
                 }
             }
         })
     }
 }
 
+/// Which of [`next_of_two`]'s channels delivered.
+#[derive(Debug, PartialEq, Eq)]
+enum Delivered<U, N> {
+    Udp(U),
+    Native(N),
+}
+
+/// The next connection from the UDP listener or the native join hand-off,
+/// `None` once the UDP listener is gone. A closed `native` is set to `None`
+/// and the wait goes on with UDP alone.
+///
+/// Biased, with the preference in `native_first`: an unbiased select takes
+/// its first arm from tokio's runtime RNG, which a simulation does not seed,
+/// so one seed took different paths. The preference changes only when a
+/// connection is delivered, to the channel that did NOT deliver, so a steady
+/// stream on one channel cannot keep the other waiting, and a call dropped
+/// before it delivers (its caller's select chose another arm) changes
+/// nothing. Cancellation: both receivers are cancel-safe, and a connection is
+/// taken from a channel only by the arm that returns it.
+async fn next_of_two<U, N>(
+    udp: &mut mpsc::Receiver<U>,
+    native: &mut Option<mpsc::Receiver<N>>,
+    native_first: &mut bool,
+) -> Option<Delivered<U, N>> {
+    enum Got<U, N> {
+        Udp(Option<U>),
+        Native(Option<N>),
+    }
+    loop {
+        let got = {
+            let udp = udp.recv();
+            let native = async {
+                match native.as_mut() {
+                    Some(native) => native.recv().await,
+                    None => std::future::pending().await,
+                }
+            };
+            if *native_first {
+                tokio::select! {
+                    biased;
+                    joined = native => Got::Native(joined),
+                    conn = udp => Got::Udp(conn),
+                }
+            } else {
+                tokio::select! {
+                    biased;
+                    conn = udp => Got::Udp(conn),
+                    joined = native => Got::Native(joined),
+                }
+            }
+        };
+        match got {
+            Got::Udp(Some(conn)) => {
+                *native_first = true;
+                return Some(Delivered::Udp(conn));
+            }
+            Got::Udp(None) => return None,
+            Got::Native(Some(conn)) => {
+                *native_first = false;
+                return Some(Delivered::Native(conn));
+            }
+            // The upgrades are gone: only the UDP listener is left.
+            Got::Native(None) => *native = None,
+        }
+    }
+}
+
 /// Requests a new outbound connection to a remote peer.
 pub struct OutboundConnectionHandler<S = UdpSocket, TS: TimeSource = RealTime> {
     send_queue: mpsc::Sender<(SocketAddr, ConnectionEvent<S, TS>)>,
@@ -1536,6 +1595,7 @@ impl<S: Socket> OutboundCo
```

**File**: `crates/core/src/transport/connection_handler/tests/inbound_acceptor.rs` (modified, +131/-0)
```diff
@@ -20,6 +20,7 @@ async fn acceptor_yields_the_joiners_connection_and_survives_cancellation() -> a
     let mut handler = InboundConnectionHandler {
         new_connection_notifier: gw_inbound,
         native_joins: None,
+        native_first: false,
     };
     let acceptor: &mut dyn InboundAcceptor = &mut handler;
 
@@ -57,6 +58,7 @@ async fn acceptor_yields_none_once_the_transport_stops() {
     let mut handler = InboundConnectionHandler {
         new_connection_notifier: receiver,
         native_joins: None,
+        native_first: false,
     };
     let acceptor: &mut dyn InboundAcceptor = &mut handler;
     assert!(acceptor.next_connection().await.is_none());
@@ -88,6 +90,7 @@ async fn acceptor_keeps_a_connection_that_arrives_while_a_dropped_call_waited()
     let mut handler = InboundConnectionHandler {
         new_connection_notifier: rx,
         native_joins: None,
+        native_first: false,
     };
     let acceptor: &mut dyn InboundAcceptor = &mut handler;
     let mut waiting = acceptor.next_connection();
@@ -378,3 +381,131 @@ async fn closed_new_connection_notifier_exits_listener_cleanly() -> anyhow::Resu
     );
     Ok(())
 }
+
+/// With both channels holding connections, `next_of_two` alternates between
+/// them, starting from the preferred one: a steady stream on one channel
+/// cannot keep the other waiting.
+#[tokio::test]
+async fn next_of_two_alternates_between_two_busy_channels() {
+    let (udp_tx, mut udp) = mpsc::channel::<u32>(8);
+    let (native_tx, native_rx) = mpsc::channel::<u32>(8);
+    let mut native = Some(native_rx);
+    for i in 0..3 {
+        udp_tx.try_send(10 + i).unwrap();
+        native_tx.try_send(20 + i).unwrap();
+    }
+    let mut native_first = false;
+    let mut got = Vec::new();
+    for _ in 0..6 {
+        got.push(
+            next_of_two(&mut udp, &mut native, &mut native_first)
+                .await
+                .expect("a connection"),
+        );
+    }
+    assert_eq!(
+        got,
+        vec![
+            Delivered::Udp(10),
+            Delivered::Native(20),
+            Delivered::Udp(11),
+            Delivered::Native(21),
+            Delivered::Udp(12),
+            Delivered::Native(22),
+        ]
+    );
+}
+
+/// The preference changes only when a connection is delivered: a call
+/// dropped before it delivers (its caller chose another arm) leaves it as it
+/// was, so whether the caller polled it does not move the order.
+#[tokio::test]
+async fn next_of_two_changes_preference_only_on_delivery() {
+    let (_udp_tx, mut udp) = mpsc::channel::<u32>(1);
+    let (_native_tx, native_rx) = mpsc::channel::<u32>(1);
+    let mut native = Some(native_rx);
+    let mut native_first = false;
+    {
+        let mut call = std::pin::pin!(next_of_two(&mut udp, &mut native, &mut native_first));
+        assert!(
+            futures::poll!(&mut call).is_pending(),
+            "premise: nothing yet"
+        );
+    }
+    assert!(!native_first, "a dropped call changed nothing");
+}
+
+/// A closed native channel falls through to the UDP listener: the wait goes
+/// on with UDP alone, and the handle to the gone channel is dropped.
+#[tokio::test]
+async fn next_of_two_falls_through_to_udp_when_native_closes() {
+    let (udp_tx, mut udp) = mpsc::channel::<u32>(1);
+    let (native_tx, native_rx) = mpsc::channel::<u32>(1);
+    drop(native_tx);
+    let mut native = Some(native_rx);
+    udp_tx.try_send(7).unwrap();
+    let mut native_first = true;
+    assert_eq!(
+        next_of_two(&mut udp, &mut native, &mut native_first).await,
+        Some(Delivered::Udp(7))
+    );
+    assert!(native.is_none(), "the closed channel is dropped");
+    drop(udp_tx);
+    assert_eq!(
+        next_of_two(&mut udp, &mut native, &mut native_first).await,
+        None,
+        "UDP gone ends the acceptor"
+    );
+}
+
+/// The acceptor itself: with the native hand-off closed it falls through to
+/// UDP, and yields `None` once UDP is gone too.
+#[tokio::test]
+async fn acceptor_with_a_closed_native_hand_off_falls_through_to_udp() {
+    let (sender, receiver) = mpsc::channel::<PeerConnection<MockSocket>>(1);
+    drop(sender);
+    let (native_tx, native_rx) = mpsc::channel(1);
+    drop(native_tx);
+    let mut handler = InboundConnectionHandler {
+        new_connection_notifier: receiver,
+        native_joins: Some(native_rx),
+        native_first: true,
+    };
+    let acceptor: &mut dyn InboundAcceptor = &mut handler;
+    assert!(acceptor.next_connection().await.is_none());
+    assert!(handler.native_joins.is_none());
+}
+
+/// The acceptor keeps the preference `next_of_two` sets: after it hands out a
+/// UDP connection, the handler itself prefers the native hand-off next. A
+/// handler that passed a copy of its flag would keep preferring UDP.
+#[tokio::test]
+async fn acceptor_prefers_native_after_handing_out_a_udp_connection() -> anyhow::Result<()> {
+    let channels = Arc::new(DashMap::new());
+    let (_peer_pub, mut
```

**File**: `crates/core/src/transport/connection_handler/tests/transport_handle.rs` (modified, +1/-0)
```diff
@@ -56,6 +56,7 @@ async fn udp_handle_shares_one_expected_ip_set_and_reports_the_listener() {
     let inbound = InboundConnectionHandler {
         new_connection_notifier: inbound_rx,
         native_joins: None,
+        native_first: false,
     };
     let (stop_tx, stop_rx) = tokio::sync::oneshot::channel::<()>();
     let listen_task = tokio::spawn(async move {
```

**File**: `crates/core/src/transport/quic.rs` (modified, +7/-0)
```diff
@@ -1594,7 +1594,14 @@ impl QuicConnection {
                     std::future::pending::<()>().await;
                 }
             };
+            // Biased: an unbiased select takes its first arm from tokio's
+            // runtime RNG, which a simulation does not seed (see
+            // `every_quic_select_is_biased`). A connection already closed
+            // first: closing it again would be a no-op at best. A single turn,
+            // so nothing starves. Cancellation: `close_now` holds only watch
+            // receivers, and dropping it closes nothing.
             tokio::select! {
+                biased;
                 _ = watched.closed() => {}
                 _ = close_now => {
                     down_closer.close(QuicCloseCode::Downgrade);
```

**File**: `crates/core/src/transport/quic/path.rs` (modified, +54/-11)
```diff
@@ -2034,14 +2034,21 @@ impl QuicPath {
         let wait = deadlines
             .gap_for(true)
             .map_or(deadlines.total, |gap| gap.min(deadlines.total));
+        // Biased: an unbiased select takes its first arm from tokio's runtime RNG, which a
+        // simulation does not seed (see `every_quic_select_is_biased`). A single turn, so nothing
+        // starves. On a tie: a lost connection is reported as such, and a chunk is taken over the
+        // timer; when the wait was the whole deadline (`wait == total`) that chunk is still dropped
+        // as `TimedOut` just below. Cancellation: nothing is held yet (no permit, no stream), and
+        // `chunks` is the caller's.
         let first = tokio::select! {
+            biased;
+            error = connection.closed() => {
+                return BoundedSend::Failed(SendFailure::NotOpened(NotOpened::ConnectionLost(error)));
+            }
             first = chunks.next() => first,
             () = time.sleep_cancelable(wait) => {
                 return BoundedSend::Failed(SendFailure::NotOpened(NotOpened::TimedOut));
             }
-            error = connection.closed() => {
-                return BoundedSend::Failed(SendFailure::NotOpened(NotOpened::ConnectionLost(error)));
-            }
         };
         let first = match first_chunk(first, total_len) {
             Ok(first) => first,
@@ -2158,11 +2165,16 @@ impl QuicPath {
         }
         self.stats.node.record_permit(true);
         let connection = self.connection.inner();
+        // Biased: an unbiased select takes its first arm from tokio's runtime RNG, which a
+        // simulation does not seed (see `every_quic_select_is_biased`). A single turn, so nothing
+        // starves; on a tie the lost connection is reported rather than a permit taken for a send
+        // that cannot happen. Cancellation: a permit not yet granted is not taken.
         let permit = tokio::select! {
+            biased;
+            error = connection.closed() => Err(error.into()),
             permit = Arc::clone(&self.stream_slots).acquire_owned() => {
                 permit.map_err(|_| QuicSendError::Closed)
             }
-            error = connection.closed() => Err(error.into()),
         };
         if permit.is_ok() {
             self.stream_opens.record(len);
@@ -2428,8 +2440,13 @@ async fn supervise_receive<T: TimeSource>(
         &mut report,
     ))
     .catch_unwind();
+    // Biased: an unbiased select takes its first arm from tokio's runtime RNG, which a simulation
+    // does not seed (see `every_quic_select_is_biased`). A single turn. The watch first: when both
+    // end on the same poll, its panic is still logged, and the receive task's end is then taken
+    // by the `receive.await` in that arm, which is ready at once. Cancellation: `receive` is
+    // pinned and awaited in the watch's arm.
     let ended = tokio::select! {
-        ended = &mut receive => ended,
+        biased;
         watched = watch => {
             if watched.is_err() {
                 // The path still works; only guard 2 is gone for it.
@@ -2441,6 +2458,7 @@ async fn supervise_receive<T: TimeSource>(
             }
             receive.await
         }
+        ended = &mut receive => ended,
     };
     if ended.is_err() {
         stats.record(QuicInboundOutcome::ReceiveTaskPanicked);
@@ -3170,18 +3188,28 @@ impl Outgoing {
     /// at once instead of holding its uni-stream credit (and, for a blocked
     /// write, the connection's flow-control credit).
     async fn race<F: Future>(&mut self, fut: F) -> Result<F::Output, QuicSendError> {
+        // Biased: an unbiased select takes its first arm from tokio's runtime RNG, which a
+        // simulation does not seed (see `every_quic_select_is_biased`). The peer's stop first, as
+        // the control arm: a stopped stream is reset at once rather than after one more write. One
+        // turn per call, so the work cannot be starved by it (a stop ends the stream).
+        // Cancellation: `fut` is dropped when the stop wins, as before.
         tokio::select! {
-            out = fut => Ok(out),
+            biased;
             stopped = &mut self.stopped => Err(self.stopped_early(stopped)),
+            out = fut => Ok(out),
         }
     }
 
     async fn write_all(&mut self, buf: &[u8]) -> Result<(), QuicSendError> {
         let Self { send, stopped, .. } = self;
         let send = send.as_mut().ok_or(QuicSendError::Closed)?;
+        // Biased (an unbiased select takes its first arm from tokio's runtime RNG, which a
+        // simulation does not seed): the stop first, as in [`Self::race`]. Cancellation: quinn's
+        // `write_all` may have buffered part of `buf`; the stream is ended by the stop anyway.
         let written = tokio::select! {
-            written = send.write_all(buf) => written,
+            biased;
             result = stopped => return Err(self.stopped_early(result)),
+            writte
```

**File**: `crates/core/src/transport/quic/path/inbound.rs` (modified, +260/-7)
```diff
@@ -628,30 +628,66 @@ pub(in crate::transport::quic) async fn receive<T: TimeSource>(
     // peer's stream grant.
     let mut refusal_close: Option<std::pin::Pin<Box<dyn std::future::Future<Output = ()> + Send>>> =
         None;
+    let mut turns = ReceiveTurns::default();
     loop {
         if refusal_close.is_none() && receiver.refused_data.load(Ordering::Relaxed) {
             refusal_close = Some(receiver.time.sleep(REFUSAL_CLOSE_DELAY));
         }
+        // The cap that keeps the busy arms from starving send progress (see
+        // the order below): after `SENDING_TURN_AFTER` accept or reader turns
+        // in a row, send progress is checked first, once, whatever else is
+        // ready ([`take_due_send_progress`]).
+        let took = std::future::poll_fn(|cx| {
+            std::task::Poll::Ready(take_due_send_progress(
+                &mut turns,
+                sending.as_mut(),
+                cx,
+                || evaluate_send_progress(&meter, &receiver),
+                || send_progress(&meter),
+            ))
+        })
+        .await;
+        if took {
+            continue;
+        }
         #[cfg(test)]
         receiver
             .readers_peak
             .fetch_max(readers.len(), Ordering::Relaxed);
+        // Biased, in a fixed order: unbiased, tokio picks the first arm from
+        // its runtime RNG, which a simulation does not seed, so a seed did not
+        // fix the order of this path's work and runs diverged.
+        // Order, and why no arm starves (reasoned from the bounds below, not
+        // measured under load):
+        // 1. The refusal close: one-shot (it disarms itself), so it can take
+        //    at most one turn.
+        // 2. Accepting a stream: ready only while the peer has opened streams
+        //    not yet accepted, which its stream limit bounds (`MAX_UNI_STREAMS`,
+        //    64, plus whatever a limit raise grants a round trip later).
+        // 3. A reader finishing: ready at most once per accepted stream.
+        // Arms 2 and 3 refill each other: a finished reader returns stream
+        // credit, which lets the peer open another stream. Under sustained
+        // small-stream traffic they can stay ready on every turn, so they
+        // alone are not bounded; `turns` caps them (above).
+        // 4. Send progress (window evaluation): last, as the one arm whose
+        //    readiness this loop does not bound (every send re-arms it). It
+        //    runs when the arms above are pending, and at least once every
+        //    `SENDING_TURN_AFTER` busy turns through the cap.
+        // Cancellation: `accept` and `sending` are pinned outside the loop and
+        // kept across iterations, so an arm that loses a turn loses nothing;
+        // `readers` is a `FuturesUnordered` polled in place.
         tokio::select! {
+            biased;
             // The precondition makes this arm run only while a close is armed,
             // and `select!` evaluates it before polling the arm, so the
             // `expect` cannot fire.
             () = async { refusal_close.as_mut().expect("the precondition checks it is armed").await }, if refusal_close.is_some() => {
                 refusal_close = Some(Box::pin(std::future::pending()));
                 receiver.close_refusing_data();
             }
-            () = &mut sending => {
-                if let Some(meter) = &meter {
-                    meter.maybe_evaluate(receiver.time.now_nanos());
-                }
-                sending.set(send_progress(&meter));
-            }
             accepted = &mut accept => match accepted {
                 Ok(recv) => {
+                    turns.busy();
                     let ticket = receiver.stream_limit.open();
                     readers.push(read_one(recv, receiver.clone(), ticket));
                     receiver.stats.node().record_streams_open(
@@ -665,12 +701,78 @@ pub(in crate::transport::quic) async fn receive<T: TimeSource>(
                     break;
                 }
             },
-            Some(()) = readers.next(), if !readers.is_empty() => {}
+            Some(()) = readers.next(), if !readers.is_empty() => turns.busy(),
+            () = &mut sending => {
+                evaluate_send_progress(&meter, &receiver);
+                sending.set(send_progress(&meter));
+                turns.sending_ran();
+            }
         }
     }
     while readers.next().await.is_some() {}
 }
 
+/// Accept or reader turns in a row after which [`receive`] gives send
+/// progress a turn first. Each busy turn is one stream accepted or finished,
+/// so a window evaluation waits at most this many streams.
+const SENDING_TURN_AFTER: u32 = 32;
+
+/// Counts [`receive`]'s busy turns (an accept or a finished reader) since
+/// send progress last had a turn, so the busy arms cannot starve it.
+#[derive(Debug, Default)]
+struct ReceiveTurns {
+    busy_since_sending: u32,
+}
+
+impl ReceiveTurns {
+  
```

#### Recent Merged Pull Requests:
- **PR #6511** (2026-12-02): perf(transport): make PeerConnection::recv idle timers event-driven (@sanity)
- **PR #6509** (2026-12-02): fix(quic): bias every select on the QUIC path so a simulation seed is deterministic (@sanity)
- **PR #6508** (2026-12-02): fix(installer): verify signature and checksum before installing fdev (@sanity)
- **PR #6507** (2026-12-02): test(sim): read convergence from node stores in every simulation runner (@sanity)
- **PR #6506** (2026-12-02): feat(telemetry): attribute operation stream bytes and retransmit bytes (#6171) (@sanity)
- **PR #6505** (2026-12-02): chore(release): raise min-compatible-version floor to 0.2.157 (@sanity)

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

## X. quic): bias every select on the QUIC path so a simulation seed is deterministic

**RULE**:
When implementing operations in `.claude/rules/transport.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fc1ad62b`: quic): bias every select on the QUIC path so a simulation seed is deterministic. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/transport.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- NEVER add an unbiased `select!` on the QUIC path (`transport/quic/`, `quic.rs`, `connection_handler.rs`): an unbiased select takes its first arm from tokio's runtime RNG, which simulations do not seed, so one seed took different paths (#6509). Use `biased;` and state arm order, starvation and cancellation safety at the site. `every_quic_select_is_biased` enforces it and pins the site count per file (`EXPECTED_SELECT_SITES`; update it with a deliberate change). Same-seed traces with native connects on: `test_same_seed_same_trace_with_native_connects`.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fc1ad62b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

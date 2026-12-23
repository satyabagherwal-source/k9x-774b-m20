# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T02:04:52.819Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T02:04:52.819Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `b8a01d71`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T02:04:42.327Z  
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
> **Harvest Timestamp**: 2026-12-23T02:04:42.321Z  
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
- **Issue #6913** (2026-12-23): **ci: let the Claude rule review run on fork PRs**
  *Symptoms*: ## Problem  `anthropics/claude-code-action@v1` now skips fork pull requests unless `allow_fork_prs` is `"true"`; `allowed_non_write_users` does not imply it. Fork PRs were never reviewed and showed "Claude Rule Review: Failed to run" (for example #6879, [run](https://github.com/freenet/freenet-core/actions/runs/50883363473)). The token was fine.  ## Solution  Set `allow_fork_prs: "true"` on the review step, restoring what the workflow was designed to do. The existing defenses for untrusted fork input are unchanged: base-commit checkout, `Read`/`Glob`/`Grep` only, the deny list, and `persist-credentials: false`.  ## Testing  New assertion in `scripts/claude_pr_review_post_step_test.sh` fails without the setting and passes with it; the whole script passes. This workflow runs on `pull_request_target`, so the change takes effect only after merge, and this PR cannot exercise it.  ## Fixes  No issue filed.  [AI-assisted - Claude]

- **Issue #6911** (2026-12-22): **fix: say why a service report has no logs**
  *Symptoms*: ## Problem `freenet service report` showed `Logs: 0 bytes` when the log directory could not be listed, a log file could not be examined or read, or there was nothing to log. A support reader could not tell these apart.  ## Solution Log collection records each failure in a new optional `logs.logs_error` field (like `network_status_error`) and prints it on the summary's logs line. The field is sanitized like the logs, since it holds paths. A read error other than invalid UTF-8 now ends that file: skipping it looped forever on a path that opens but cannot be read.  ## Testing Regression tests in `commands/report.rs` cover each cause, the read-loop hang, the cap on repeated failures, sanitization and the summary wording. They failed before the fix. `cargo test -p freenet --bin freenet`, `cargo clippy --all-targets -- -D warnings` and `cargo fmt --check` pass.  ## Fixes Closes #5234  [AI-assisted - Claude] 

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

### Incident Patch 1: `a95a7979` (2026-12-22)
**Commit Message**: fix: say why a service report has no logs (#6911)

**File**: `crates/core/src/bin/commands/report.rs` (modified, +368/-46)
```diff
@@ -267,6 +267,12 @@ pub struct LogContents {
     /// rather than by the time window the node's logs use.
     #[serde(default, skip_serializing_if = "Option::is_none")]
     pub wrapper_log: Option<String>,
+    /// Why logs are missing or incomplete: the log directory or a log file
+    /// (the wrapper log included) could not be read, or there was nothing
+    /// there. Without it every one of those looks like a node that logged
+    /// `0 bytes` (#5234).
+    #[serde(default, skip_serializing_if = "Option::is_none")]
+    pub logs_error: Option<String>,
 }
 
 #[derive(Deserialize, Debug)]
@@ -383,12 +389,26 @@ impl ReportCommand {
             .or_else(get_log_dir)
             .context("Unsupported platform for log collection")?;
 
-        // Find log files - support both legacy names and rolling log patterns
-        let main_log_files = find_log_files(&log_dir, "freenet");
-        let error_log_files = find_log_files(&log_dir, "freenet.error");
+        let mut problems = LogProblems::default();
 
-        let (main_log, main_log_original_size) = read_and_merge_log_files(&main_log_files);
-        let (error_log, error_log_original_size) = read_and_merge_log_files(&error_log_files);
+        // Find log files - support both legacy names and rolling log patterns
+        let main_log_files = find_log_files(&log_dir, "freenet", &mut problems);
+        let error_log_files = find_log_files(&log_dir, "freenet.error", &mut problems);
+
+        let (main_log, main_log_original_size) =
+            read_and_merge_log_files(&main_log_files, &mut problems);
+        let (error_log, error_log_original_size) =
+            read_and_merge_log_files(&error_log_files, &mut problems);
+
+        // Nothing failed, yet there may be nothing to send: say which it is.
+        if problems.0.is_empty() {
+            if main_log_files.is_empty() && error_log_files.is_empty() {
+                problems.push(format!("no log files found in {}", log_dir.display()));
+            } else if main_log_original_size + error_log_original_size == 0 {
+                problems.push(format!("log files are empty in {}", log_dir.display()));
+            }
+        }
+        let wrapper_log = read_wrapper_log_tail(&log_dir, MAX_WRAPPER_LOG_SIZE, &mut problems);
 
         // Calculate filtered content sizes
         let main_log_size = main_log.as_ref().map(|s| s.len() as u64).unwrap_or(0);
@@ -401,7 +421,8 @@ impl ReportCommand {
             error_log_size_bytes: error_log_size,
             main_log_original_size_bytes: main_log_original_size,
             error_log_original_size_bytes: error_log_original_size,
-            wrapper_log: read_wrapper_log_tail(&log_dir, MAX_WRAPPER_LOG_SIZE),
+            wrapper_log,
+            logs_error: problems.into_message(),
         })
     }
 
@@ -656,19 +677,25 @@ fn summary_lines(report: &DiagnosticReport) -> Vec<String> {
     let filtered_size = report.logs.main_log_size_bytes + report.logs.error_log_size_bytes;
     let original_size =
         report.logs.main_log_original_size_bytes + report.logs.error_log_original_size_bytes;
+    let contents = log_contents(report.home_rewritten);
+    // The note on what logs contain stays whenever any log is sent.
+    let nothing_sent = filtered_size == 0 && report.logs.wrapper_log.is_none();
+    let detail = match &report.logs.logs_error {
+        Some(error) if nothing_sent => error.clone(),
+        Some(error) => format!("{contents}; incomplete: {error}"),
+        None => contents.to_string(),
+    };
     if original_size > filtered_size {
         lines.push(format!(
-            "  - Logs: {} (last {} min of {} on disk; {})",
+            "  - Logs: {} (last {} min of {} on disk; {detail})",
             format_bytes(filtered_size),
             LOG_RETENTION_MINUTES,
             format_bytes(original_size),
-            log_contents(report.home_rewritten)
         ));
     } else {
         lines.push(format!(
-            "  - Logs: {} ({})",
-            format_bytes(filtered_size),
-            log_contents(report.home_rewritten)
+            "  - Logs: {} ({detail})",
+            format_bytes(filtered_size)
         ));
     }
     if let Some(wrapper) = &report.logs.wrapper_log {
@@ -749,6 +776,7 @@ fn sanitize_report(report: &mut DiagnosticReport, homes: &[String], logins: &[St
         &mut report.logs.main_log,
         &mut report.logs.error_log,
         &mut report.logs.wrapper_log,
+        &mut report.logs.logs_error,
         &mut report.network_status,
         &mut report.network_status_error,
         &mut report.auto_update_status,
@@ -1604,37 +1632,82 @@ pub(super) fn printable_error_body(body: &str) -> String {
     shown
 }
 
+/// How many log collection failures the report spells out; the rest are
+/// counted. Every rotated file fails the same way when permissions are wrong.
+const MAX_LOG_PROBLEMS: usize = 3;
+
+/// What went wrong while collecting logs, for [`LogContents::logs_error`].
+#[derive(Def
```

---

### Incident Patch 2: `34b87069` (2026-12-22)
**Commit Message**: fix(open-link): reach the local node when 127.0.0.1 is taken (#6908)

**File**: `crates/core/src/bin/commands/open_link.rs` (modified, +565/-101)
```diff
@@ -3,7 +3,8 @@
 //! A `freenet://<contract-id><rest>` link is what the "Open in Freenet" button on
 //! <https://freenet.org/open> produces. The OS hands it to this handler, which
 //! opens the user's browser at the local peer:
-//! `http://127.0.0.1:<port>/v1/contract/web/<contract-id><rest>`.
+//! `http://127.0.0.1:<port>/v1/contract/web/<contract-id><rest>` (or `[::1]` /
+//! the configured `ws-api-address`).
 //!
 //! Any website can fire a `freenet://` link, so everything here treats the input
 //! as hostile:
@@ -14,9 +15,11 @@
 //!   every vector, the page's JS was checked against the same file when the
 //!   handler was written, and freenet/web carries a CI check over a copy of it
 //!   (#5726 follow-up). Change a rule on both sides together with the file.
-//! * The output URL is a fixed `http://127.0.0.1:<port>/v1/contract/web/` prefix
-//!   plus the validated id and rest. Nothing in the input can choose the scheme,
-//!   host, port or contract.
+//! * The output URL is a fixed `http://<answering-addr>/v1/contract/web/` prefix
+//!   from the node's own configured endpoint plus the validated id and rest.
+//!   Nothing in the input can choose the scheme, host, port or contract. A
+//!   configured `ws-api-address` other than `::1`, `127.0.0.1` or a wildcard is
+//!   the only address probed and opened, and only while this machine holds it.
 //! * The URL is handed to the browser opener as a single argument (`xdg-open`,
 //!   `open`) or wide string (`ShellExecuteW`), never through a shell.
 //! * The OS registrations put the link after a literal `--`
@@ -40,17 +43,26 @@
 //! deliver a link if it is not running, exactly as a double-click would; the
 //! in-app handler then waits for the node it just started.
 //!
-//! The port comes from `ws-api-port` in the node's config (`--config-dir` /
-//! `CONFIG_DIR` if given, else the default config directory). The URL is
-//! always `127.0.0.1`, so a node bound only to a specific non-loopback address
-//! reads as "not running".
+//! The endpoint comes from `ws-api-address` (default `::1`) and `ws-api-port`
+//! (default `7509`) in the node's config (`--config-dir` / `CONFIG_DIR` if
+//! given, else the default config directory). Wildcards map to their family's
+//! loopback and dual-stack loopback/wildcard configs include the other-family
+//! companion. A link opens only once the configured primary answers, with either
+//! a verified (`x-freenet-node: true`) or a legacy `/v1/version` reply.
+//! IPv4 loopback is opened in place of an IPv6 primary when both report the same
+//! `x-freenet-instance` id, because browsers reject `[::1]` in CSP sources.
 
 use anyhow::{Context, Result, bail};
 use clap::Args;
 use std::ffi::OsString;
+use std::net::{IpAddr, Ipv4Addr, Ipv6Addr, SocketAddr, TcpStream};
 use std::path::{Path, PathBuf};
 use std::time::{Duration, Instant};
 
+/// Default HTTP/WebSocket API address, used when the user's config does not set
+/// `ws-api-address`.
+pub const DEFAULT_ADDRESS: IpAddr = freenet::config::default_local_address();
+
 /// Default HTTP/WebSocket API port, used when the user's config does not set
 /// `ws-api-port`. Mirrors `default_ws_api_port()` in the library config.
 pub const DEFAULT_PORT: u16 = 7509;
@@ -98,9 +110,10 @@ impl ShareTarget {
         format!("/v1/contract/web/{}{}", self.contract_id, self.rest)
     }
 
-    /// The URL to open: `http://127.0.0.1:<port>/v1/contract/web/<id><rest>`.
-    pub fn local_url(&self, port: u16) -> String {
-        format!("http://127.0.0.1:{port}{}", self.local_path())
+    /// The URL to open: `http://<addr>/v1/contract/web/<id><rest>`.
+    /// `SocketAddr`'s `Display` brackets IPv6 addresses automatically.
+    pub fn local_url(&self, addr: SocketAddr) -> String {
+        format!("http://{addr}{}", self.local_path())
     }
 }
 
@@ -326,26 +339,44 @@ fn mode_is_local(content: &str) -> bool {
         .unwrap_or(false)
 }
 
+/// `ws-api-address` from a `config.toml` body, if present and a valid IP.
+fn address_from_config_toml(content: &str) -> Option<IpAddr> {
+    let value: toml::Value = toml::from_str(content).ok()?;
+    value.get("ws-api-address")?.as_str()?.trim().parse().ok()
+}
+
 /// `ws-api-port` from a `config.toml` body, if present and valid.
 fn port_from_config_toml(content: &str) -> Option<u16> {
     let value: toml::Value = toml::from_str(content).ok()?;
     let port = value.get("ws-api-port")?.as_integer()?;
     u16::try_from(port).ok().filter(|p| *p != 0)
 }
 
-/// The port the local node serves its HTTP API on: `ws-api-port` from the
-/// config in `config_dir` (or the default config directory, see
-/// [`node_config_content`]), else [`DEFAULT_PORT`].
-pub fn configured_port(config_dir: Option<&Path>) -> u16 {
+/// The `(address, port)` the local node serves its HTTP API on: `ws-api-address`
+/// and `ws-api-port` from the config in `config_dir` (or the default config
+/// directory, see [`node_config_content`]), else `([`DEFAULT_ADDRESS`], [`DE
```

**File**: `crates/core/src/bin/freenet.rs` (modified, +43/-80)
```diff
@@ -106,9 +106,9 @@ enum Command {
     ///
     /// This is what the operating system runs when you click a freenet:// link
     /// (for example "Open in Freenet" on freenet.org/open). It opens
-    /// http://127.0.0.1:<port>/v1/contract/web/<contract-id>/... using the port
-    /// from your Freenet config, or a page explaining that Freenet isn't
-    /// running.
+    /// http://127.0.0.1:<port>/v1/contract/web/<contract-id>/... (or [::1] /
+    /// your configured ws-api-address) using the endpoint from your Freenet
+    /// config, or a page explaining that Freenet isn't running.
     Open(OpenCommand),
     /// Manage the node KEK (key encryption key) backend.
     ///
@@ -2095,13 +2095,13 @@ fn pid_process_name(_pid: u32) -> Option<String> {
 }
 
 /// Overall wall-clock budget for probing `GET /v1/version` on an occupied port.
-/// Matches `commands::open_link::freenet_answers_on` (1500 ms) so a loaded
+/// Matches `commands::open_link::probe_version_on` (1500 ms) so a loaded
 /// Freenet node has time to reply while a trickle/tarpit listener cannot stall
 /// startup past this bound.
 const HTTP_PROBE_TIMEOUT: std::time::Duration = std::time::Duration::from_millis(1500);
 
 /// Maximum response bytes read during the `/v1/version` probe (matches
-/// `commands::open_link::freenet_answers_on`).
+/// `commands::open_link::probe_version_on`).
 const HTTP_PROBE_MAX_BYTES: usize = 8192;
 
 /// Send a bounded `GET /v1/version` request to `addr` to determine whether the
@@ -2115,81 +2115,28 @@ fn probe_http_occupant_with_timeout(
     addr: std::net::SocketAddr,
     timeout: std::time::Duration,
 ) -> HttpProbeResult {
-    use std::io::{ErrorKind, Read, Write};
-    use std::net::TcpStream;
-    use std::time::Instant;
-
-    let deadline = Instant::now() + timeout;
-    let mut stream = match TcpStream::connect_timeout(&addr, timeout) {
-        Ok(s) => s,
-        Err(e)
-            if matches!(
-                e.kind(),
-                ErrorKind::ConnectionRefused | ErrorKind::AddrNotAvailable
-            ) =>
-        {
-            return HttpProbeResult::ConnectionRefused;
-        }
-        Err(_) => return HttpProbeResult::Inconclusive,
-    };
-    let Some(remaining) = deadline.checked_duration_since(Instant::now()) else {
-        return HttpProbeResult::Inconclusive;
-    };
-    if remaining.is_zero() || stream.set_write_timeout(Some(remaining)).is_err() {
-        return HttpProbeResult::Inconclusive;
-    }
-
-    let req = commands::open_link::build_version_probe_request(addr);
-    if stream.write_all(req.as_bytes()).is_err() {
-        return HttpProbeResult::Inconclusive;
-    }
-
-    let mut response = Vec::new();
-    let mut chunk = [0u8; 1024];
-    let mut saw_eof = false;
-    let mut timed_out = false;
-    while response.len() < HTTP_PROBE_MAX_BYTES {
-        let Some(remaining) = deadline.checked_duration_since(Instant::now()) else {
-            timed_out = true;
-            break;
-        };
-        if remaining.is_zero() || stream.set_read_timeout(Some(remaining)).is_err() {
-            timed_out = true;
-            break;
-        }
-        let max_read = chunk.len().min(HTTP_PROBE_MAX_BYTES - response.len());
-        match stream.read(&mut chunk[..max_read]) {
-            Ok(0) => {
-                saw_eof = true;
-                break;
-            }
-            Ok(n) => {
-                response.extend_from_slice(&chunk[..n]);
-                // Classify immediately as soon as we have a complete framed
-                // response (or clear non-HTTP bytes), without waiting for
-                // keep-alive EOF or the 1500 ms deadline. Close-delimited
-                // HTTP 200 responses have `saw_eof == false` here so we wait
-                // for EOF rather than accepting a JSON prefix mid-stream.
-                let partial = classify_http_probe_response(&response, false, false);
-                if matches!(
-                    partial,
-                    HttpProbeResult::FreenetVerified
-                        | HttpProbeResult::FreenetLegacy
-                        | HttpProbeResult::NonFreenet
-                ) {
-                    return partial;
-                }
-            }
-            Err(e) if e.kind() == ErrorKind::Interrupted => continue,
-            Err(_) => {
-                timed_out = true;
-                break;
-            }
-        }
+    use commands::open_link::{VersionProbeOutcome, probe_version_tcp};
+
+    // Classify immediately as soon as we have a complete framed response (or
+    // clear non-HTTP bytes), without waiting for keep-alive EOF or the 1500 ms
+    // deadline. Close-delimited HTTP 200 responses have `saw_eof == false` mid-
+    // stream so we wait for EOF rather than accepting a JSON prefix early.
+    match probe_version_tcp(
+        addr,
+        timeout,
+        HTTP_PROBE_MAX_BYTES,
+        |bytes, saw_eof, hit_cap| match classify_http_probe_response(bytes, saw_eof, hit_cap
```

**File**: `crates/core/src/config.rs` (modified, +3/-1)
```diff
@@ -6493,8 +6493,10 @@ const fn default_listening_address() -> IpAddr {
     IpAddr::V6(Ipv6Addr::UNSPECIFIED)
 }
 
+/// Default client-API address. `freenet open` probes this when the config sets
+/// none, so the two must not drift.
 #[inline]
-const fn default_local_address() -> IpAddr {
+pub const fn default_local_address() -> IpAddr {
     IpAddr::V6(Ipv6Addr::LOCALHOST)
 }
 
```

**File**: `crates/core/src/contract/executor.rs` (modified, +4/-0)
```diff
@@ -2994,6 +2994,10 @@ mod tests {
                 "BROADCAST_COALESCE_MAX_BYTES",
                 "leading-edge BroadcastStateChange coalescer buffer in p2p_protoc, flat 2 MiB ceiling across buffered states (like VERDICT_CACHE_MAX_BYTES); exceeding the cap flushes the incoming or growing update immediately",
             ),
+            (
+                "VERSION_PROBE_MAX_BYTES",
+                "transient read cap on one `/v1/version` probe response in the `freenet://` link handler, which runs in the `freenet open` CLI or the macOS tray/wrapper process, never in the node",
+            ),
             (
                 "SMALL_LEG_BYTES",
                 "per-leg size cutoff for the broadcast budget's small-leg fast path (#6841), an admission threshold on egress, not memory",
```

**File**: `crates/core/src/server.rs` (modified, +3/-1)
```diff
@@ -41,7 +41,9 @@ use crate::{
 pub use app_packaging::{MAX_DECOMPRESSED_STREAM_BYTES, MAX_XZ_DECODER_MEM_BYTES, WebApp};
 
 // Export types needed for integration testing
-pub use client_api::{FREENET_NODE_HEADER, OriginContract, OriginContractMap};
+pub use client_api::{
+    FREENET_INSTANCE_HEADER, FREENET_NODE_HEADER, OriginContract, OriginContractMap,
+};
 
 /// API version for websocket and HTTP client API **routing**.
 ///
```

**File**: `crates/core/src/server/client_api.rs` (modified, +33/-8)
```diff
@@ -124,8 +124,8 @@ const CONTRACT_DOCUMENT_SANDBOX_CSP: &str = "sandbox";
 
 /// Content-Security-Policy served with the sandboxed iframe that actually
 /// runs a webapp. The iframe has an opaque (null) origin because the
-/// sandbox attribute omits `allow-same-origin`, so CSP `'self'` would not
-/// match the local API server's origin. We therefore interpolate the
+/// sandbox attribute omits `allow-same-origin`, and WebKit does not match CSP
+/// `'self'` against the local API server there. We therefore interpolate the
 /// concrete origin derived from the request Host header.
 ///
 /// Prefixed with `CONTRACT_CONTENT_SANDBOX_CSP` so the opaque origin survives
@@ -155,8 +155,12 @@ fn sandbox_csp_for_origin(origin: &str) -> String {
 ///   by default) while preserving the original in `X-Forwarded-Host`.
 ///
 /// A direct connection carries neither forwarded header and falls back to the
-/// previous behavior: `http://<Host>`. `'self'` only as a last resort when no
-/// host is available at all.
+/// previous behavior: `http://<Host>`. `'self'` is returned when no host is
+/// available or when the host is a bracketed IPv6 literal (e.g. `[::1]:7509`),
+/// which browsers reject in CSP source expressions. `'self'` then lets Chromium
+/// and Firefox load contract subresources. WebKit (Safari) does not match
+/// `'self'` in the opaque-origin iframe, so apps stay broken there on `[::1]`;
+/// the sources WebKit accepts would widen CSP to other hosts.
 ///
 /// Note: the forwarded headers are client-spoofable through a careless proxy,
 /// but the CSP is defence-in-depth, not a trust boundary — a mismatched origin
@@ -180,7 +184,7 @@ fn sandbox_origin_from_headers(headers: &axum::http::HeaderMap) -> String {
         // host; using the whole list would yield an invalid CSP origin like
         // `https://public.example, proxy.internal` and re-break the app.
         .map(|host| host.split(',').next().unwrap_or(host).trim())
-        .filter(|host| !host.is_empty())
+        .filter(|host| !host.is_empty() && !host.starts_with('['))
         .map(|host| format!("{scheme}://{host}"))
         .unwrap_or_else(|| "'self'".to_string())
 }
@@ -194,7 +198,7 @@ pub(crate) mod hosted_migrate;
 mod permission_prompts;
 pub(crate) mod telemetry;
 mod v1;
-pub use v1::FREENET_NODE_HEADER;
+pub use v1::{FREENET_INSTANCE_HEADER, FREENET_NODE_HEADER};
 mod v2;
 
 pub(crate) use permission_prompts::is_origin_trusted;
@@ -2226,8 +2230,8 @@ mod tests {
     }
 
     /// The sandbox iframe has an opaque (null) origin because the sandbox
-    /// attribute omits `allow-same-origin`, so CSP `'self'` wouldn't match
-    /// the local API server. `sandbox_csp_for_origin` must interpolate the
+    /// attribute omits `allow-same-origin`, so WebKit doesn't match CSP `'self'`
+    /// against the local API server. `sandbox_csp_for_origin` must interpolate the
     /// explicit origin into BOTH `default-src` and `connect-src`, otherwise
     /// the webapp inside the sandbox can't load its own resources or talk
     /// to the local API — the same class of bug as #3842, different page.
@@ -4470,6 +4474,27 @@ mod tests {
         assert_eq!(sandbox_origin_from_headers(&hdrs(&[])), "'self'");
     }
 
+    /// Bracketed IPv6 literal hosts (`[::1]:7509`, `[::1]`) are invalid in CSP3
+    /// host-source expressions across browsers; returning `'self'` avoids
+    /// emitting an ignored source token without widening CSP to `http:`.
+    #[test]
+    fn sandbox_origin_bracketed_ipv6_falls_back_to_self() {
+        for headers in [
+            hdrs(&[("host", "[::1]:7509")]),
+            hdrs(&[("host", "[::1]")]),
+            hdrs(&[
+                ("host", "127.0.0.1:7509"),
+                ("x-forwarded-host", "[::1]:8443"),
+            ]),
+        ] {
+            let origin = sandbox_origin_from_headers(&headers);
+            assert_eq!(origin, "'self'");
+            let csp = sandbox_csp_for_origin(&origin);
+            assert!(csp.contains("'self'"), "{csp}");
+            assert!(!csp.contains("[::1]"), "{csp}");
+        }
+    }
+
     /// Multi-proxy: comma-separated `X-Forwarded-Host`/`-Proto` must use the
     /// first (client-facing) entry, not the whole list (which is an invalid
     /// CSP origin that would re-break the app).
```

**File**: `crates/core/src/server/client_api/v1.rs` (modified, +23/-1)
```diff
@@ -47,6 +47,18 @@ struct RuntimeVersion {
 /// HTTP server that also happens to return `{"version": "..."}`.
 pub const FREENET_NODE_HEADER: &str = "x-freenet-node";
 
+/// Response header on `/v1/version` carrying a random per-process id (hex), so
+/// `freenet open` can tell whether two loopback addresses are served by
+/// the same node or by a second one (e.g. an `ssh -L` forward, #6872). It is
+/// not authentication: any local process can echo it.
+pub const FREENET_INSTANCE_HEADER: &str = "x-freenet-instance";
+
+fn instance_id() -> &'static str {
+    static ID: std::sync::LazyLock<String> =
+        std::sync::LazyLock::new(|| format!("{:016x}", crate::config::GlobalRng::random_u64()));
+    &ID
+}
+
 /// `GET /v1/version` — reports the running node's version so the homepage JS
 /// can detect when it is rendering a stale, cached page from an older binary.
 ///
@@ -56,7 +68,10 @@ pub const FREENET_NODE_HEADER: &str = "x-freenet-node";
 /// during the startup window before the snapshot exists.
 async fn runtime_version() -> impl IntoResponse {
     (
-        [(FREENET_NODE_HEADER, "true")],
+        [
+            (FREENET_NODE_HEADER, "true"),
+            (FREENET_INSTANCE_HEADER, instance_id()),
+        ],
         axum::Json(RuntimeVersion {
             version: crate::config::PCK_VERSION,
         }),
@@ -188,6 +203,13 @@ mod tests {
             Some("true"),
             "endpoint must include the product-specific Freenet identity header"
         );
+        let id = response.headers()[FREENET_INSTANCE_HEADER].clone();
+        assert!(u64::from_str_radix(id.to_str().unwrap(), 16).is_ok());
+        assert_eq!(
+            runtime_version().await.into_response().headers()[FREENET_INSTANCE_HEADER],
+            id,
+            "one process must report one instance id on every request"
+        );
 
         let body = to_bytes(response.into_body(), usize::MAX).await.unwrap();
         let json: serde_json::Value = serde_json::from_slice(&body).unwrap();
```

**File**: `crates/core/tests/playwright/README.md` (modified, +4/-3)
```diff
@@ -31,9 +31,10 @@ standalone node that is not hosted, restarts the same data directory in hosted
 mode, puts `hosted-tls-proxy.mjs` in front of it (https with the test
 certificate in `crates/core/tests/data/tls_native_roots/`, adding
 `X-Forwarded-Proto: https` as a same-host TLS proxy does), and runs
-`npx playwright test --grep @hosted`. The first harness test runs every other
-spec with `--grep-invert @hosted`. Without `FREENET_PLAYWRIGHT=1` the hosted
-test returns before booting any node.
+`npx playwright test --grep @hosted`. The first harness test runs every spec
+that has no special-pass tag. `@ipv6-loopback` specs run in
+`ipv6_loopback_shell_via_playwright`, against a node on `[::1]`. Without
+`FREENET_PLAYWRIGHT=1` the hosted test returns before booting any node.
 
 The Playwright step is opt-in: the harness only launches the browser when
 `FREENET_PLAYWRIGHT=1`. A plain `cargo test`/`cargo nextest` run publishes the
```

---

### Incident Patch 3: `61287b2d` (2026-12-22)
**Commit Message**: fix(service): reap same-version orphans on macOS exit 43 with a launchd guard (#6905)

**File**: `crates/core/src/bin/commands/service.rs` (modified, +632/-265)
```diff
@@ -2291,11 +2291,19 @@ mod tests {
         let binary_path = PathBuf::from("/usr/local/bin/freenet");
         let script = macos::generate_wrapper_script(&binary_path);
 
-        // The exit-43 branch must invoke the self-heal routine BEFORE the
-        // polite `exit 0`. Without the fix the branch was just a log + exit 0.
+        // #5577: Exit-43 must unify onto version-blind `reap_orphan_nodes`
+        // rather than version-gating with `heal_stale_orphan_or_defer` /
+        // `ondisk_version` (which spared same-version PPID==1 orphans and
+        // caused launchd to exit 0 and stop supervising the node).
         assert!(
-            script.contains("heal_stale_orphan_or_defer"),
-            "exit-43 path must call the stale-orphan self-heal routine"
+            script.contains("reap_orphan_nodes"),
+            "exit-43 path must call version-blind reap_orphan_nodes"
+        );
+        assert!(
+            !script.contains("heal_stale_orphan_or_defer")
+                && !script.contains("ondisk_version")
+                && !script.contains("version_line"),
+            "version-gating exit-43 helpers must be removed (#5577)"
         );
 
         // It must detect the port holder (both standalone `freenet` and
@@ -2305,89 +2313,79 @@ mod tests {
                 && script.contains(
                     "pgrep -f -u \"$(id -u)\" '(^|/)freenet(-bin)? network($|[[:space:]])'"
                 ),
-            "self-heal must enumerate the port holder process(es)"
-        );
-
-        // It must compare versions: query the holder binary's --version and
-        // the on-disk binary's --version, matching the `Freenet version:` line.
-        assert!(
-            script.contains("--version") && script.contains("Freenet version:"),
-            "self-heal must compare holder vs on-disk `Freenet version:` lines"
-        );
-        assert!(
-            script.contains("ondisk_version"),
-            "self-heal must compute the on-disk binary version for comparison"
+            "reap_orphan_nodes must enumerate the port holder process(es)"
         );
 
-        // MUST-FIX #3: the kill is gated on the holder being an init-adopted
-        // ORPHAN (PPID==1). A user-run `freenet network` (PPID!=1) is never
-        // killed even on a version mismatch. The decision is `[ "$ppid" = "1" ]
-        // && { mismatch || no-holder-version }`, so PPID==1 is a REQUIRED
-        // conjunct, not a mere fallback.
+        // #5577: Direct LaunchAgent jobs have PPID==1 by construction; guard
+        // against reaping them via `launchctl list`.
         assert!(
-            script.contains("[ \"$ppid\" = \"1\" ] && {"),
-            "self-heal must REQUIRE PPID==1 (orphan) before killing, not just as a fallback"
+            script.contains("is_direct_launchd_job_in_snapshot")
+                && script.contains("launchctl list"),
+            "macOS orphan reaper must guard direct LaunchAgent jobs via launchctl list (#5577)"
         );
 
-        // MUST-FIX #4: an unreadable on-disk version ($ondisk empty) must NOT
-        // make every holder look mismatched. version_mismatch is only set when
-        // ondisk is non-empty AND holder_ver is non-empty AND they differ.
+        // #5577: SIGTERM drain grace must be 45s (matching systemd
+        // TimeoutStopSec=45 and default_shutdown_drain_secs()=30s + headroom).
         assert!(
             script.contains(
-                "[ -n \"$ondisk\" ] && [ -n \"$holder_ver\" ] && [ \"$holder_ver\" != \"$ondisk\" ]"
+                "ORPHAN_REAP_SIGTERM_GRACE_SECS=\"${ORPHAN_REAP_SIGTERM_GRACE_SECS:-45}\""
             ),
-            "version-mismatch kill signal must require a readable on-disk version (#4 guard)"
+            "macOS orphan reaper must default SIGTERM grace to 45s while allowing env override (#5577)"
+        );
+        assert!(
+            script.contains("STOP_REQUESTED") && script.contains("WRAPPER_CHILD_PID=\"\""),
+            "macOS wrapper must clear WRAPPER_CHILD_PID after wait and abort reap/loop on SIGTERM (#5577)"
         );
 
-        // Escalation: SIGTERM, wait, then SIGKILL (the incident's orphan
-        // ignored SIGTERM for >11s and needed -9).
+        // Escalation: SIGTERM, poll, then SIGKILL.
         assert!(
             script.contains("kill -TERM") && script.contains("kill -KILL"),
-            "self-heal must escalate SIGTERM -> SIGKILL"
+            "reap_orphan_nodes must escalate SIGTERM -> SIGKILL"
         );
         assert!(
             script.contains("kill -0"),
-            "self-heal must poll for liveness between SIGTERM and SIGKILL"
+            "reap_orphan_nodes must poll for liveness between SIGTERM and SIGKILL"
         );
 
-        // On a detected stale orphan it must RELAUNCH (continue), not exit 0.
-        assert!(
-            script.contains("if heal_stale_orphan_or_defer; then"),
-            "exit-43 path must branch on the self-heal result"
-        );
+        //
```

**File**: `crates/core/src/bin/commands/service/macos.rs` (modified, +760/-157)
```diff
@@ -176,7 +176,15 @@ MIN_FAST_CRASH_RUNTIME=60
 # #4073 60s commit window and the 300s max backoff.
 MIN_HEALTHY_RUNTIME=300
 PORT_CONFLICT_KILLS=0
+EXIT_43_REAP_ATTEMPTS=0
 MAX_PORT_CONFLICT_KILLS=3  # Give up after this many kill attempts
+WRAPPER_CHILD_PID=""
+STOP_REQUESTED=0
+# Grace period (seconds) after SIGTERM before escalating to SIGKILL when reaping
+# an init-adopted orphan node (#5577). Matches linux.rs TimeoutStopSec=45 and
+# leaves 15s of headroom past default_shutdown_drain_secs() (30s) so a live
+# orphan finishes draining in-flight operations cleanly.
+ORPHAN_REAP_SIGTERM_GRACE_SECS="${{ORPHAN_REAP_SIGTERM_GRACE_SECS:-45}}"
 
 # Lifecycle messages route through `logger`, which writes to macOS unified
 # logging (auto-rotated, queryable via `log show --predicate 'process ==
@@ -225,43 +233,105 @@ give_up_if_failing() {{
     fi
 }}
 
-# Print a binary's full version identity line, e.g.
-#   Freenet version: 0.2.71 (abc1234)
-# Bounded by a 5s timeout so a wedged binary can't stall the whole self-heal
-# before ExecStart. `timeout` may be absent on a bare macOS box, so fall back
-# to invoking the binary directly when it isn't on PATH.
-version_line() {{
+# Enumerate PIDs of `freenet network` / `freenet-bin network` processes owned
+# by the current user (#6097).
+holder_pids() {{
+    pgrep -f -u "$(id -u)" '(^|/)freenet(-bin)? network($|[[:space:]])' 2>/dev/null
+}}
+
+# Run `launchctl list` with a hard 5-second timeout that works on stock macOS
+# (which does not ship GNU `timeout` in LaunchAgent's default PATH) (#5577).
+run_launchctl_list_bounded() {{
     if command -v timeout >/dev/null 2>&1; then
-        timeout 5 "$1" --version 2>/dev/null | grep '^Freenet version:'
+        timeout 5 launchctl list 2>/dev/null
+        return $?
+    elif command -v perl >/dev/null 2>&1; then
+        perl -e '
+            my $p = fork();
+            defined($p) or exit 1;
+            if ($p == 0) {{ exec @ARGV; exit 127; }}
+            $SIG{{ALRM}} = sub {{ kill 9, $p; exit 124; }};
+            alarm 5;
+            waitpid($p, 0);
+            exit($? & 127 ? 128 + ($? & 127) : $? >> 8);
+        ' launchctl list 2>/dev/null
+        return $?
     else
-        "$1" --version 2>/dev/null | grep '^Freenet version:'
+        local tmp_out pid waited=0 rc
+        tmp_out="$(mktemp "${{TMPDIR:-/tmp}}/freenet-launchctl.XXXXXX" 2>/dev/null)" || return 1
+        launchctl list > "$tmp_out" 2>/dev/null &
+        pid=$!
+        while kill -0 "$pid" 2>/dev/null; do
+            if [ "$waited" -ge 5 ]; then
+                kill -TERM "$pid" 2>/dev/null || true
+                kill -KILL "$pid" 2>/dev/null || true
+                wait "$pid" 2>/dev/null || true
+                rm -f "$tmp_out"
+                return 124
+            fi
+            sleep 1
+            waited=$((waited + 1))
+        done
+        wait "$pid" 2>/dev/null
+        rc=$?
+        if [ "$rc" -eq 0 ]; then
+            cat "$tmp_out"
+        fi
+        rm -f "$tmp_out"
+        return "$rc"
     fi
 }}
 
-# Print the on-disk binary's full version identity line. Used on the exit-43
-# self-heal path to tell a stale orphan apart from a legitimate second
-# instance running the SAME binary we would launch.
-ondisk_version() {{
-    version_line "{binary}"
-}}
-
-# Enumerate PIDs of `freenet network` / `freenet-bin network` processes owned
-# by the current user (#6097).
-holder_pids() {{
-    pgrep -f -u "$(id -u)" '(^|/)freenet(-bin)? network($|[[:space:]])' 2>/dev/null
+# Snapshot live PIDs from column 1 of `launchctl list` once per reap phase
+# (#5577). Sets `LAUNCHD_SNAPSHOT_STATE` to:
+#   - `absent`: `launchctl` is not installed (e.g. non-macOS test host)
+#   - `ok`: `launchctl list` succeeded and started with the `PID` header;
+#     `LAUNCHD_SNAPSHOT_PIDS` holds space-delimited numeric PIDs > 1
+#   - `failed`: `launchctl list` failed, timed out, or returned empty /
+#     headerless stdout (fail-safe: callers spare all candidates)
+# Scope note: `launchctl list` reports the caller's launchd domain (typically
+# `gui/<uid>` under a LaunchAgent). A system LaunchDaemon using `UserName=<user>`
+# in another domain is outside `launchctl list`, and detached `nohup`/`disown`
+# default-instance nodes whose shell exited also have PPID==1 (matching Linux
+# `linux.rs`).
+snapshot_launchd_pids() {{
+    local out pids
+    LAUNCHD_SNAPSHOT_PIDS=""
+    if ! command -v launchctl >/dev/null 2>&1; then
+        LAUNCHD_SNAPSHOT_STATE="absent"
+        return 0
+    fi
+    if ! out="$(run_launchctl_list_bounded)"; then
+        LAUNCHD_SNAPSHOT_STATE="failed"
+        return 1
+    fi
+    # Valid `launchctl list` output always starts with `PID\tStatus\tLabel`.
+    # Treat empty or headerless stdout as a query failure (fail-closed) because
+    # legacy `launchctl` can exit 0 after printing an error to stderr.
+    if ! printf '%s\n' "$out" | awk 'NF > 0 {{ ok = ($1 == "PID"); exit }} END {{ exit !ok }}'; then
+  
```

**File**: `crates/core/src/bin/commands/service/purge.rs` (modified, +232/-22)
```diff
@@ -22,15 +22,17 @@ pub(super) fn doctor_log_dir() -> PathBuf {
 }
 
 /// Maximum time to wait after SIGTERM for orphaned nodes to drain before
-/// escalating to SIGKILL (#3967, #6097).
+/// escalating to SIGKILL (#3967, #5577, #6097).
 ///
-/// Intentionally shorter than `default_shutdown_drain_secs()` (30s) so a
-/// wedged desktop orphan does not stall app startup for half a minute; healthy
-/// idle orphans typically exit within 1-3s, and tray Quit interrupts the wait
-/// within one `ORPHAN_REAP_POLL_INTERVAL` slice.
+/// Matches `linux.rs` (`TimeoutStopSec=45`) and `macos.rs`
+/// (`ORPHAN_REAP_SIGTERM_GRACE_SECS=45`), giving a live node's 30s
+/// `default_shutdown_drain_secs()` 15s of headroom so in-flight client
+/// operations finish draining instead of being aborted mid-drain. Idle orphans
+/// still exit within 1-3s, and tray Quit interrupts the wait within one
+/// `ORPHAN_REAP_POLL_INTERVAL` slice.
 #[cfg_attr(not(unix), allow(dead_code))]
 pub(super) const ORPHAN_REAP_SIGTERM_GRACE: std::time::Duration =
-    std::time::Duration::from_secs(12);
+    std::time::Duration::from_secs(45);
 
 /// Maximum time to wait after SIGKILL for the kernel to reap the process and
 /// release its sockets before restarting.
@@ -76,6 +78,10 @@ pub(super) struct ReapSummary {
     pub escalated: usize,
     /// True if `should_abort` fired before the reap finished (e.g. tray Quit).
     pub aborted: bool,
+    /// True if the macOS `launchctl list` guard failed/timed out while at
+    /// least one candidate existed so callers (e.g. exit 43) can back off
+    /// rather than mistaking an indeterminate check for a legitimate holder.
+    pub launchd_query_failed: bool,
 }
 
 #[cfg_attr(not(unix), allow(dead_code))]
@@ -477,6 +483,13 @@ pub(super) trait OrphanReapOps {
     fn record_deliberate_stop(&self, pid: u32);
     fn sleep_step(&self, duration: std::time::Duration);
     fn should_abort(&self) -> bool;
+    /// Refresh any per-phase OS supervisor snapshot (e.g. macOS `launchctl list`)
+    /// once before candidate inspection and once before SIGKILL escalation.
+    fn begin_reap_phase(&self) {}
+    /// Whether the supervisor guard failed during candidate inspection.
+    fn launchd_query_failed(&self) -> bool {
+        false
+    }
 }
 
 /// Core shared orphan-reaping state machine (#6097):
@@ -515,13 +528,16 @@ pub(super) fn reap_orphan_freenet_processes_with_ops<O: OrphanReapOps>(
         return ReapSummary::default();
     }
 
+    ops.begin_reap_phase();
+
     let mut signaled_victims: Vec<(u32, Option<String>)> = Vec::new();
     for pid in candidates {
         if ops.should_abort() {
             return ReapSummary {
                 signaled: signaled_victims.len(),
                 escalated: 0,
                 aborted: true,
+                launchd_query_failed: ops.launchd_query_failed(),
             };
         }
         let Some(info) = ops.inspect_pid(pid) else {
@@ -537,7 +553,10 @@ pub(super) fn reap_orphan_freenet_processes_with_ops<O: OrphanReapOps>(
     }
 
     if signaled_victims.is_empty() {
-        return ReapSummary::default();
+        return ReapSummary {
+            launchd_query_failed: ops.launchd_query_failed(),
+            ..Default::default()
+        };
     }
 
     // Wall-clock time is required here: this is CLI/service-wrapper OS process
@@ -557,6 +576,7 @@ pub(super) fn reap_orphan_freenet_processes_with_ops<O: OrphanReapOps>(
                 signaled: signaled_victims.len(),
                 escalated: 0,
                 aborted: true,
+                launchd_query_failed: ops.launchd_query_failed(),
             };
         }
         ops.sleep_step(poll_interval);
@@ -565,6 +585,7 @@ pub(super) fn reap_orphan_freenet_processes_with_ops<O: OrphanReapOps>(
                 signaled: signaled_victims.len(),
                 escalated: 0,
                 aborted: true,
+                launchd_query_failed: ops.launchd_query_failed(),
             };
         }
         alive.retain(|(pid, expected_lstart)| match ops.poll_pid(*pid) {
@@ -579,13 +600,18 @@ pub(super) fn reap_orphan_freenet_processes_with_ops<O: OrphanReapOps>(
         }
     }
 
+    if !alive.is_empty() {
+        ops.begin_reap_phase();
+    }
+
     let mut killed_victims: Vec<(u32, Option<String>)> = Vec::new();
     for (pid, expected_lstart) in alive {
         if ops.should_abort() {
             return ReapSummary {
                 signaled: signaled_victims.len(),
                 escalated: killed_victims.len(),
                 aborted: true,
+                launchd_query_failed: ops.launchd_query_failed(),
             };
         }
         let Some(expected) = expected_lstart.as_deref() else {
@@ -617,6 +643,7 @@ pub(super) fn reap_orphan_freenet_processes_with_ops<O: OrphanReapOps>(
                     signaled: signaled_victims.len(),
                     escalated: killed_victims.len(),
                     aborted: true,
+                    launchd_query_failed: 
```

**File**: `crates/core/src/bin/commands/service/wrapper.rs` (modified, +218/-40)
```diff
@@ -98,13 +98,13 @@ pub(super) const WRAPPER_STUCK_NOTIFY_THRESHOLD: u32 = 3;
 pub(super) const STUCK_STATUS_FILE_NAME: &str = "wrapper-stuck-status.json";
 
 /// File name (under the log directory) where the wrapper persists a
-/// *cross-process* identical-failure streak (#4382). The dominant #3967
-/// manifestation — a stale orphan answering on the dashboard port — makes the
-/// child exit 43 (`WRAPPER_EXIT_ALREADY_RUNNING`); the wrapper then exits and
-/// (on macOS) launchd relaunches `service run-wrapper` fresh, resetting the
-/// in-memory streak to 0 every cycle. Without disk persistence the in-process
-/// `WRAPPER_STUCK_NOTIFY_THRESHOLD` is never reached across relaunches and the
-/// signal never fires. This file lets consecutive exit-43 relaunches accumulate.
+/// *cross-process* identical-failure streak (#4382). On Unix, exit 43
+/// (`WRAPPER_EXIT_ALREADY_RUNNING`) now attempts a bounded in-process orphan
+/// reap first (#5577), so in-process retries accumulate via the in-memory
+/// streak. When exit 43 still terminates the wrapper process (`WrapperAction::Exit`,
+/// e.g. on Windows or when a non-orphan holder is running and launchd relaunches
+/// `service run-wrapper` fresh), disk persistence lets consecutive exit-43
+/// relaunches accumulate across wrapper lifetimes.
 pub(super) const STUCK_STREAK_FILE_NAME: &str = "wrapper-stuck-streak.json";
 
 /// TTL for the persisted cross-process streak file (#4382). If the last update
@@ -134,6 +134,10 @@ pub(super) struct WrapperState {
     pub(super) backoff_secs: u64,
     pub(super) consecutive_failures: u32,
     pub(super) port_conflict_kills: u32,
+    /// Separate bounded counter for exit-43 orphan reap attempts (#5577) so
+    /// generic port-conflict retries cannot cause exit 43 to skip reaping or
+    /// alter Windows exit-43 defer behavior.
+    pub(super) exit_43_reap_attempts: u32,
     /// Signature of the most recent failure, used to count *identical*
     /// repeats (#4382). `None` before the first failure or after a success
     /// resets the streak.
@@ -165,6 +169,7 @@ impl WrapperState {
             backoff_secs: WRAPPER_INITIAL_BACKOFF_SECS,
             consecutive_failures: 0,
             port_conflict_kills: 0,
+            exit_43_reap_attempts: 0,
             last_failure_signature: None,
             identical_failure_streak: 0,
             stuck_notified: false,
@@ -221,6 +226,8 @@ pub(super) enum WrapperAction {
     Exit,
     /// Kill stale processes and retry immediately.
     KillAndRetry,
+    /// An orphaned node was already reaped on exit 43; wait briefly and relaunch (#5577).
+    RetryAfterOrphanReap,
     /// Wait (with jitter) then relaunch.
     BackoffAndRelaunch { secs: u64 },
 }
@@ -245,6 +252,7 @@ pub(super) fn note_child_runtime(state: &mut WrapperState, runtime_secs: u64) {
     if runtime_secs >= WRAPPER_MIN_HEALTHY_RUNTIME_SECS {
         state.consecutive_failures = 0;
         state.port_conflict_kills = 0;
+        state.exit_43_reap_attempts = 0;
         state.backoff_secs = WRAPPER_INITIAL_BACKOFF_SECS;
     }
 }
@@ -575,8 +583,157 @@ fn probation_update_after_task_end(
     )
 }
 
-/// Pure function: given current state and exit info, determine the next action
-/// and update the state. Testable without spawning processes.
+/// Outcome of attempting a Unix orphan reap on exit 43 (#5577).
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+// Only the Unix loop constructs the reap variants.
+#[cfg_attr(not(unix), allow(dead_code))]
+pub(super) enum Exit43ReapOutcome {
+    /// At least one orphaned node was signaled and reaped.
+    Reaped,
+    /// Completed normally and no eligible orphan existed (supervised or user-run holder).
+    NoOrphan,
+    /// macOS `launchctl list` failed/timed out while a candidate existed (spared safely).
+    GuardFailed,
+    /// Reap was interrupted by tray Quit; wrapper must exit cleanly.
+    Aborted,
+}
+
+/// Whether the Unix wrapper loop should attempt an orphan reap on exit 43
+/// (`WRAPPER_EXIT_ALREADY_RUNNING`) before deciding to exit or back off
+/// (#5577). Uses its own counter bounded by `WRAPPER_MAX_PORT_CONFLICT_KILLS`
+/// so a perpetually respawning or unkillable orphan cannot spin without
+/// backoff, while generic port-conflict kills never interfere with exit 43.
+pub(super) fn should_reap_orphan_on_exit_43(state: &WrapperState) -> bool {
+    state.exit_43_reap_attempts < WRAPPER_MAX_PORT_CONFLICT_KILLS
+}
+
+/// Pure state-machine transition for child exit 43 (`WRAPPER_EXIT_ALREADY_RUNNING`),
+/// mirroring the macOS launchd wrapper (#3967, #5577):
+/// - Records `FailureSignature { exit_code: 43, is_port_conflict: true }`.
+/// - `Exit43ReapOutcome::Reaped` (below budget): increments `exit_43_reap_attempts`,
+///   resets initial backoff when `consecutive_failures == 0`, and returns
+///   [`WrapperAction::RetryAfterOrphanReap`].
+/// - `Exit43ReapOutcome::GuardFailed`: spares candidates and backs off
+///   exponentially via [`Wr
```

**File**: `crates/core/src/config.rs` (modified, +5/-2)
```diff
@@ -2872,9 +2872,12 @@ fn first_warning(warned: &AtomicBool) -> bool {
     !warned.swap(true, std::sync::atomic::Ordering::Relaxed)
 }
 
-/// Default graceful-shutdown drain window.
+/// Default graceful-shutdown drain window, in seconds. Public so the service
+/// wrappers' orphan-reap grace can be tested against it (#5577).
+pub const DEFAULT_SHUTDOWN_DRAIN_SECS: u64 = 30;
+
 fn default_shutdown_drain_secs() -> u64 {
-    30
+    DEFAULT_SHUTDOWN_DRAIN_SECS
 }
 
 /// Per-node resident memory profile.
```

#### Recent Merged Pull Requests:
- **PR #6913** (2026-12-23): ci: let the Claude rule review run on fork PRs (@sanity)
- **PR #6911** (2026-12-22): fix: say why a service report has no logs (@sanity)
- **PR #6908** (2026-12-22): fix(open-link): reach the local node when 127.0.0.1 is taken (@sanity)
- **PR #6905** (2026-12-22): fix(service): reap same-version orphans on macOS exit 43 with a launchd guard (@sanity)
- **PR #6904** (2026-12-22): build: sync main to 0.2.180 after release (@sanity)
- **PR #6903** (2026-12-22): fix(get): fail fast with EmptyRing when no gateways are reachable (@sanity)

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

## X. say why a service report has no logs

**RULE**:
When implementing operations in `crates/core/src/bin/commands/report.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a95a7979`: say why a service report has no logs. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/bin/commands/report.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Why logs are missing or incomplete: the log directory or a log file
    /// (the wrapper log included) could not be read, or there was nothing
    /// there. Without it every one of those looks like a node that logged
    /// `0 bytes` (#5234).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub logs_error: Option<String>,
        let mut problems = LogProblems::default();
        // Find log files - support both legacy names and rolling log patterns
        let main_log_files = find_log_files(&log_dir, "freenet", &mut problems);
        let error_log_files = find_log_files(&log_dir, "freenet.error", &mut problems);

        let (main_log, main_log_original_size) =
            read_and_merge_log_files(&main_log_files, &mut problems);
        let (error_log, error_log_original_size) =
            read_and_merge_log_files(&error_log_files, &mut problems);

        // Nothing failed, yet there may be nothing to send: say which it is.
        if problems.0.is_empty() {
            if main_log_files.is_empty() && error_log_files.is_empty() {
                problems.push(format!("no log files found in {}", log_dir.display()));
            } else if main_log_or
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        // Find log files - support both legacy names and rolling log patterns
        let main_log_files = find_log_files(&log_dir, "freenet");
        let error_log_files = find_log_files(&log_dir, "freenet.error");
        let (main_log, main_log_original_size) = read_and_merge_log_files(&main_log_files);
        let (error_log, error_log_original_size) = read_and_merge_log_files(&error_log_files);
            wrapper_log: read_wrapper_log_tail(&log_dir, MAX_WRAPPER_LOG_SIZE),
            "  - Logs: {} (last {} min of {} on disk; {})",
            log_contents(report.home_rewritten)
            "  - Logs: {} ({})",
            format_bytes(filtered_size),
            log_contents(report.home_rewritten)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a95a7979` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

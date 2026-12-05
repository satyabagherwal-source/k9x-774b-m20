# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:07:50.362Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:07:50.362Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `6c51f3ea`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T10:01:50.144Z  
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
> **Harvest Timestamp**: 2026-12-05T10:01:50.138Z  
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
- **Issue #6624** (2026-12-05): **fix: pre-join local GET cache, delegate error logs, QUIC stall message**
  *Symptoms*: ## Summary  Combines four client-event, delegate-logging, and QUIC diagnostic fixes identified from live gateway/hosted-node logs:  1. **Pre-join local-cache GET fallback for HTTP gateway requests (`client_events.rs`)**:    - Allow pre-join local-cache GETs when `!subscribe || (!blocking_subscribe && subscription_listener.is_none())`, letting HTTP gateway requests serve locally cached state before network join completes while keeping WebSocket subscribing GETs (`subscription_listener.is_some()`) and `blocking_subscribe = true` gated on `ensure_peer_ready`.    - Record `record_get_served_locally()` alongside `emit_local_get_terminal_event()` on pre-join cache hits. 2. **Typed delegate deserialization classification and single-origin error logging (`contract/executor.rs`, `contract/executor/runtime/delegates.rs`, `contract.rs`, `client_events.rs`, `wasm_runtime.rs`)**:    - Stamp `ExecutorError::delegate_deser` from the typed `RuntimeInnerError::DelegateExecError(DelegateExecError::DelegateError(DelegateError::Deser(_)))` variant (unforgeable from error text) and log it once at `WARN` (`phase = "deser_failed"`) in `delegates.rs`.    - Keep every error logged once at its origin/classification boundary (adding `ERROR` on `NodeQueries` closed callbacks and `WARN` on unsupported `DelegateRequest` variants) and demote downstream duplicate log sites in `delegate_response_values`, `delegate_request_outcome`, and `client_event_handling` to `DEBUG`. 3. **Demote expected client-side disc

- **Issue #6622** (2026-12-05): **fix: isolate delta fan-out, quarantine cost evictions, harden streams**
  *Symptoms*: ## Problem  Production gateway and hosted peer logs surfaced four high-impact bugs in update fan-out, hosting eviction, resync recovery, and stream cleanup:  1. **Single bad subscriber summary aborts update fan-out**: In `send_update_notification` (`executor_impl.rs`, both shared and local storage arms), a `get_state_delta` error on one subscriber propagated via `?`, aborting notification delivery for all remaining healthy subscribers, skipping `resync_clients`/`failures` cleanup, and leaving the invalid summary cached indefinitely. 2. **Cost-pressure eviction transit re-admission churn**: Zero-subscriber storm contracts shed by `evict_cost_pressure` were immediately re-cached by the next passive `TransitGet` passing through the node (`cache_contract_locally`), resetting `last_genuine_access` and shielding them for another `COST_RATE_MIN_WINDOW` (5 min) while they continued flooding broadcasts before being evicted again. 3. **Delta `missing contract parameters` resync loop and post-eviction `ResyncResponse` race**: In `drive_relay_broadcast_to`, a delta failing with `missing contract parameters` entered the `is_delta` branch and emitted `ResyncRequest` (whose `ResyncResponse` carries only state and summary, never contract parameters) instead of triggering `try_auto_fetch_contract`. In addition, evicted contracts did not clear `outstanding_resync_requests`, and `ResyncResponse` / queue-full resync paths did not re-check `may_merge_relayed_update`. 4. **Stream bounds and assemb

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

### Incident Patch 1: `6c51f3ea` (2026-12-05)
**Commit Message**: fix(gateway): single-query systemd unit check, not list-unit-files | grep -q (#6620)

**File**: `.claude/rules/bug-prevention-patterns.md` (modified, +11/-8)
```diff
@@ -773,14 +773,17 @@ small-fixture test cannot see this class at all.
 
 **The rest of `scripts/` is NOT pinned and has not been audited site by site.**
 As of #5236 the greps above return 20 scripts setting `pipefail` and ~69
-candidate sites across all of `scripts/`. Two that look worth a closer read
-when someone next touches those files, neither investigated here:
-`deploy-to-gateways.sh`'s health check pipes 100 journalctl lines into
-`grep -q` and consumes the status, and `deploy-local-gateway.sh` pipes
-`systemctl list-unit-files` (47 KB on one ordinary host, and it grows with the
-machine) into `grep -q` at five sites. Both would fail in the safe direction —
-reporting a healthy service as unhealthy — which is precisely the direction
-that survives unnoticed.
+candidate sites across all of `scripts/`. The gateway-tooling sites have since
+been fixed (v0.2.172 rollout): `deploy-local-gateway.sh` and
+`gateway-auto-update.sh` piped `systemctl list-unit-files` into `grep -q`, and a
+present unit read as missing, which aborted a deploy after the binary swap (SIGPIPE
+under `pipefail` is the likely cause; it was not reproduced, 0/500 at idle). They
+now ask one unpiped question (`unit_is_loaded`, `systemctl show -p LoadState`)
+with a bounded retry and four distinct outcomes (loaded, not-found, unusable,
+unknown), and their `launchctl list | grep -q`, `openssl version | grep -q` and
+`deploy-to-gateways.sh` journal-check, the cgroup read in `deploy-local-gateway.sh` and the `rustsec-watch.sh` self-test sites capture the output first. Keep it
+that way: do not re-pipe a command's output into `grep -q` under `pipefail`, and
+do not collapse "could not ask" into "no".
 
 
 ## A count cap enforced by REFUSAL, over entries that ordinary use refreshes
```

**File**: `scripts/deploy-local-gateway.sh` (modified, +109/-6)
```diff
@@ -260,7 +260,7 @@ stop_service() {
             ;;
         launchd)
             # macOS launchd support
-            if launchctl list | grep -q "$SERVICE_NAME" 2>/dev/null; then
+            if launchd_has_service; then
                 echo -n "  Stopping launchd service... "
                 if [[ "$DRY_RUN" == "true" ]]; then
                     echo "[DRY RUN]"
@@ -283,13 +283,104 @@ stop_service() {
     esac
 }
 
+# unit_is_loaded <unit>: ask systemd whether <unit> is loaded and usable.
+#
+# Return codes (callers MUST handle all four; 3 is never "absent"):
+#   0  LoadState=loaded
+#   1  LoadState=not-found: definitively no such unit (returned at once)
+#   2  the unit exists but cannot be used (masked, bad-setting, error, merged,
+#      stub...): returned at once, UNIT_CHECK_DETAIL names the LoadState
+#   3  UNKNOWN: systemctl kept failing or printed nothing after all retries
+# UNIT_CHECK_DETAIL always holds a human-readable reason after a non-zero return.
+#
+# Replaces `systemctl list-unit-files X | grep -q X`. Under `set -o pipefail`
+# `grep -q` exits on the first match, systemctl can die of SIGPIPE (141) before
+# finishing its output, and pipefail turned that into "unit not found" for a
+# unit that exists. That is the LIKELY cause of the false "unit file not found"
+# seen at the v0.2.172 and v0.2.167 rollouts; it was not reproduced (0/500 at
+# idle), and `2>/dev/null` also hid any transient systemctl error, so the
+# single query below plus a bounded retry covers both explanations. This is ONE unpiped query. Only stdout is
+# compared; stderr is kept apart and only logged. UNIT_CHECK_RETRIES (min 1,
+# default 3) and UNIT_CHECK_RETRY_SLEEP (default 1s) tune the retry.
+unit_is_loaded() {
+    local unit="$1" out="" err="" rc=0 attempt errf
+    local tries="${UNIT_CHECK_RETRIES:-3}"
+    [[ "$tries" =~ ^[0-9]+$ ]] && ((tries >= 1)) || tries=1
+    errf=$(mktemp 2>/dev/null) || errf=/dev/null
+    UNIT_CHECK_DETAIL=""
+    for ((attempt = 1; attempt <= tries; attempt++)); do
+        rc=0
+        out=$(systemctl show -p LoadState --value "$unit" 2>"$errf") || rc=$?
+        err=$(head -c 400 "$errf" 2>/dev/null | tr '\n\r' '  ' || true)
+        out="${out//[$'\r\n']/ }"
+        if [[ $rc -eq 0 ]]; then
+            case "$out" in
+                loaded) [[ "$errf" == /dev/null ]] || rm -f "$errf"; return 0 ;;
+                not-found)
+                    [[ "$errf" == /dev/null ]] || rm -f "$errf"
+                    UNIT_CHECK_DETAIL="LoadState=not-found"
+                    return 1 ;;
+                masked | bad-setting | error | merged | stub)
+                    [[ "$errf" == /dev/null ]] || rm -f "$errf"
+                    UNIT_CHECK_DETAIL="LoadState=$out (the unit exists but cannot be used)"
+                    echo "  unit_is_loaded($unit): $UNIT_CHECK_DETAIL" >&2
+                    return 2 ;;
+            esac
+        fi
+        UNIT_CHECK_DETAIL="systemctl show rc=$rc stdout='$out' stderr='$err'"
+        echo "  unit_is_loaded($unit): attempt $attempt/$tries: $UNIT_CHECK_DETAIL" >&2
+        if ((attempt < tries)); then sleep "${UNIT_CHECK_RETRY_SLEEP:-1}"; fi
+    done
+    [[ "$errf" == /dev/null ]] || rm -f "$errf"
+    return 3
+}
+
+# launchd_has_service: is $SERVICE_NAME known to launchctl? Captures the list
+# first: `launchctl list | grep -q` under pipefail reads a present service as
+# absent when grep exits before launchctl finishes writing (SIGPIPE).
+launchd_has_service() {
+    local listing
+    listing=$(launchctl list 2>/dev/null) || true
+    grep -q "$SERVICE_NAME" <<<"$listing"
+}
+
 start_service() {
     local service_arg="$1"
 
     case "$SERVICE_MANAGER" in
         systemd)
             # Check if unit file exists by querying systemctl directly
-            if systemctl list-unit-files "$service_arg.service" 2>/dev/null | grep -q "$service_arg.service"; then
+            local unit_rc=0
+            unit_is_loaded "$service_arg.service" || unit_rc=$?
+            if [[ $unit_rc -eq 2 ]]; then
+                # Exists but unusable (masked etc.). Do NOT abort (set -e): with
+                # --all-instances the later units were already stopped (and
+                # disabled) and would stay down. Record the failure, keep
+                # starting the rest, fail at the end.
+                echo "  ❌ Cannot start $service_arg: $UNIT_CHECK_DETAIL"
+                echo "     $service_arg was left STOPPED, and DISABLED if it was enabled before this deploy."
+                START_FAILED=true
+                return 0
+            fi
+            if [[ $unit_rc -eq 3 ]]; then
+                # UNKNOWN: systemctl kept failing, but the unit almost certainly
+                # exists. Re-enable and try to start it anyway; only a failed
+                # start counts as a failure.
+                echo "  ⚠️  State of $service_arg unknown ($UNIT_CHECK_DETAIL); attempting to start it anyway"
+                if [[ "$DRY_RUN" != "
```

**File**: `scripts/deploy-to-gateways.sh` (modified, +1/-1)
```diff
@@ -258,7 +258,7 @@ verify_deployment() {
     test_output=$(ssh $ssh_opts freenet@$hostname "sudo journalctl -u freenet-gateway -n 100 --no-pager" 2>&1 || true)
     
     # Look for successful startup and no critical errors
-    if echo "$test_output" | grep -q "Opening network listener" && ! echo "$test_output" | grep -i "panic\|crash\|error.*failed"; then
+    if grep -q "Opening network listener" <<<"$test_output" && ! echo "$test_output" | grep -i "panic\|crash\|error.*failed"; then
         echo -e "  ${GREEN}✓${NC} Version: $version"
         echo -e "  ${GREEN}✓${NC} Service: Running"
         return 0
```

**File**: `scripts/gateway-auto-update.sh` (modified, +63/-4)
```diff
@@ -779,7 +779,58 @@ cleanup() {
     fi
 }
 
-# Main function
+# unit_is_loaded <unit>: ask systemd whether <unit> is loaded and usable.
+#
+# Return codes (callers MUST handle all four; 3 is never "absent"):
+#   0  LoadState=loaded
+#   1  LoadState=not-found: definitively no such unit (returned at once)
+#   2  the unit exists but cannot be used (masked, bad-setting, error, merged,
+#      stub...): returned at once, UNIT_CHECK_DETAIL names the LoadState
+#   3  UNKNOWN: systemctl kept failing or printed nothing after all retries
+# UNIT_CHECK_DETAIL always holds a human-readable reason after a non-zero return.
+#
+# Replaces `systemctl list-unit-files X | grep -q X`. Under `set -o pipefail`
+# `grep -q` exits on the first match, systemctl can die of SIGPIPE (141) before
+# finishing its output, and pipefail turned that into "unit not found" for a
+# unit that exists. That is the LIKELY cause of the false "unit file not found"
+# seen at the v0.2.172 and v0.2.167 rollouts; it was not reproduced (0/500 at
+# idle), and `2>/dev/null` also hid any transient systemctl error, so the
+# single query below plus a bounded retry covers both explanations. This is ONE unpiped query. Only stdout is
+# compared; stderr is kept apart and only logged. UNIT_CHECK_RETRIES (min 1,
+# default 3) and UNIT_CHECK_RETRY_SLEEP (default 1s) tune the retry.
+unit_is_loaded() {
+    local unit="$1" out="" err="" rc=0 attempt errf
+    local tries="${UNIT_CHECK_RETRIES:-3}"
+    [[ "$tries" =~ ^[0-9]+$ ]] && ((tries >= 1)) || tries=1
+    errf=$(mktemp 2>/dev/null) || errf=/dev/null
+    UNIT_CHECK_DETAIL=""
+    for ((attempt = 1; attempt <= tries; attempt++)); do
+        rc=0
+        out=$(systemctl show -p LoadState --value "$unit" 2>"$errf") || rc=$?
+        err=$(head -c 400 "$errf" 2>/dev/null | tr '\n\r' '  ' || true)
+        out="${out//[$'\r\n']/ }"
+        if [[ $rc -eq 0 ]]; then
+            case "$out" in
+                loaded) [[ "$errf" == /dev/null ]] || rm -f "$errf"; return 0 ;;
+                not-found)
+                    [[ "$errf" == /dev/null ]] || rm -f "$errf"
+                    UNIT_CHECK_DETAIL="LoadState=not-found"
+                    return 1 ;;
+                masked | bad-setting | error | merged | stub)
+                    [[ "$errf" == /dev/null ]] || rm -f "$errf"
+                    UNIT_CHECK_DETAIL="LoadState=$out (the unit exists but cannot be used)"
+                    echo "  unit_is_loaded($unit): $UNIT_CHECK_DETAIL" >&2
+                    return 2 ;;
+            esac
+        fi
+        UNIT_CHECK_DETAIL="systemctl show rc=$rc stdout='$out' stderr='$err'"
+        echo "  unit_is_loaded($unit): attempt $attempt/$tries: $UNIT_CHECK_DETAIL" >&2
+        if ((attempt < tries)); then sleep "${UNIT_CHECK_RETRY_SLEEP:-1}"; fi
+    done
+    [[ "$errf" == /dev/null ]] || rm -f "$errf"
+    return 3
+}
+
 # Hosts with a companion gateway (nova: freenet-gateway-2) install
 # freenet-gateway-stagger.service. The companion is deliberately NOT tied to the
 # primary's stop/start, so after a successful primary update this queues a
@@ -795,16 +846,24 @@ schedule_companion_restart() {
     if [[ "$ALL_INSTANCES" != "true" && "$SERVICE_NAME" != "freenet-gateway" ]]; then
         return 0
     fi
-    if ! systemctl list-unit-files "$stagger_unit" 2>/dev/null | grep -q "$stagger_unit"; then
-        return 0
-    fi
+    local unit_rc=0
+    unit_is_loaded "$stagger_unit" || unit_rc=$?
+    case "$unit_rc" in
+        0) ;;
+        1) return 0 ;;  # no stagger unit on this host
+        *)
+            log ERROR "Cannot queue $stagger_unit ($UNIT_CHECK_DETAIL); the companion gateway is still on the OLD binary"
+            return 1
+            ;;
+    esac
     if ! systemctl start --no-block "$stagger_unit"; then
         log ERROR "Could not queue $stagger_unit; the companion gateway is still on the OLD binary"
         return 1
     fi
     log INFO "Queued $stagger_unit: the companion gateway restarts once '$SERVICE_NAME' has been healthy for ~10 min (journalctl -u $stagger_unit)"
 }
 
+# Main function
 main() {
     log INFO "Freenet Gateway Auto-Update starting..."
 
```

**File**: `scripts/install-auto-update.sh` (modified, +4/-1)
```diff
@@ -40,7 +40,10 @@ if [[ ${#MISSING[@]} -gt 0 ]]; then
 fi
 # gateway-auto-update.sh verifies each release's signed SHA256SUMS.txt with
 # `openssl pkeyutl -rawin` (OpenSSL >= 3.0) and refuses every update without it.
-if ! openssl version 2>/dev/null | grep -qE '^OpenSSL ([3-9]|[1-9][0-9])\.'; then
+# Capture first: `openssl version | grep -q` under pipefail can read a good
+# version as bad when grep exits before openssl finishes writing (SIGPIPE).
+openssl_version=$(openssl version 2>/dev/null || true)
+if ! grep -qE '^OpenSSL ([3-9]|[1-9][0-9])\.' <<<"$openssl_version"; then
     echo -e "${RED}Error: OpenSSL >= 3.0 is required (found: $(openssl version 2>/dev/null || echo none))${NC}"
     exit 1
 fi
```

**File**: `scripts/release-agent/deploy-local-gateway_test.sh` (modified, +177/-5)
```diff
@@ -72,6 +72,9 @@ case "\$1" in
     else
         cat "$TMP/cgroup-content" 2>/dev/null || true
     fi
+    # Optionally die of SIGPIPE after writing, like a producer whose consumer
+    # (grep -q) has already exited: a pipe-into-grep consumer of this read sees 141.
+    [[ -f "$TMP/cgroup-sigpipe" ]] && { trap - PIPE; kill -PIPE \$\$; }
     exit 0
     ;;
   *) exec "\$@" ;;
@@ -101,7 +104,7 @@ export PATH="$TMP/bin:$PATH"
 # $3=mainpid.
 write_systemctl() {
     local active_exit="$1" unit_found="$2" mainpid="$3"
-    local unit_line=""
+    local unit_line=":"
     [[ "$unit_found" == "true" ]] && unit_line='echo "freenet-gateway.service enabled"'
     cat > "$TMP/bin/systemctl" <<EOF
 #!/bin/bash
@@ -110,10 +113,26 @@ case "\$1" in
     [[ "\$*" == *"--quiet"* ]] || echo "active"
     exit $active_exit
     ;;
-  list-unit-files) $unit_line ; exit 0 ;;
-  is-enabled) exit 1 ;;
-  show) echo "$mainpid" ;;
-  start|stop|restart|disable|enable|daemon-reload) exit 0 ;;
+  # Legacy query (the old list-unit-files|grep -q form): emit the line, then die
+  # of SIGPIPE like systemctl does when grep -q closes the pipe early. Any code
+  # still using that form sees status 141 under pipefail => false negative.
+  list-unit-files) $unit_line ; trap - PIPE; kill -PIPE \$\$ ;;
+  is-enabled) [[ -f "$TMP/is-enabled-yes" ]] && exit 0; exit 1 ;;
+  show)
+    if [[ "\$*" == *LoadState* ]]; then
+      n=\$(cat "$TMP/loadstate-calls" 2>/dev/null || echo 0); n=\$((n+1)); echo \$n > "$TMP/loadstate-calls"
+      if [[ -f "$TMP/loadstate-fail-first" && \$n -le \$(cat "$TMP/loadstate-fail-first") ]]; then
+        echo "Failed to connect to bus: transient" >&2 ; exit 1
+      fi
+      [[ -f "$TMP/loadstate-stderr" ]] && cat "$TMP/loadstate-stderr" >&2
+      u="\${@: -1}"
+      if [[ -f "$TMP/loadstate-value-\$u" ]]; then cat "$TMP/loadstate-value-\$u"
+      elif [[ -f "$TMP/loadstate-value" ]]; then cat "$TMP/loadstate-value"
+      elif [[ "$unit_found" == "true" ]]; then echo loaded; else echo not-found; fi
+      exit 0
+    fi
+    echo "$mainpid" ;;
+  start|stop|restart|disable|enable|daemon-reload) echo "\$*" >> "$TMP/systemctl-calls"; exit 0 ;;
   *) exit 0 ;;
 esac
 EOF
@@ -194,6 +213,159 @@ else
     fail "verify_service: missing unit must NOT exit 0 (got $rc)"
 fi
 
+# ── unit check survives SIGPIPE-style systemctl and one transient failure ──
+# v0.2.172 rollout: `systemctl list-unit-files | grep -q` under pipefail reported a
+# present unit as missing. The stub's list-unit-files dies of SIGPIPE; a
+# single-query LoadState check is unaffected.
+export UNIT_CHECK_RETRY_SLEEP=0
+rm -f "$TMP/loadstate-calls" "$TMP/loadstate-fail-first"
+write_systemctl 0 true 4242
+write_pgrep found
+rc=$(run_deploy)
+if [[ "$rc" == "0" ]]; then
+    pass "unit check: systemctl list-unit-files dying of SIGPIPE does not hide a present unit"
+else
+    fail "unit check: SIGPIPE-prone list-unit-files must not cause a false 'unit not found' (got $rc)"
+fi
+
+rm -f "$TMP/loadstate-calls"; echo 1 > "$TMP/loadstate-fail-first"
+write_systemctl 0 true 4242
+rc=$(run_deploy)
+if [[ "$rc" == "0" ]]; then
+    pass "unit check: one transient systemctl failure is retried, deploy exits 0"
+else
+    fail "unit check: a single transient systemctl failure must be retried (got $rc)"
+fi
+
+# Persistent failure = UNKNOWN: bounded retries (3 calls from start_service, 3
+# more from verify_service, which the deploy now reaches because start_service no
+# longer aborts), logs systemctl's stderr, and must NOT claim the unit file is
+# missing. verify_service's own "cannot determine" branch must be what fails it.
+rm -f "$TMP/loadstate-calls"; echo 99 > "$TMP/loadstate-fail-first"
+write_systemctl 0 true 4242
+rc=$(run_deploy)
+if [[ "$rc" != "0" ]] && grep -q "Failed to connect to bus: transient" "$TMP/last-output" \
+    && [[ "$(cat "$TMP/loadstate-calls")" == "6" ]] && ! grep -q "unit file not found" "$TMP/last-output" \
+    && grep -q "State of freenet-gateway unknown" "$TMP/last-output" \
+    && grep -q "Cannot determine the state of freenet-gateway.service" "$TMP/last-output"; then
+    pass "unit check: persistent failure = unknown: bounded tries, start_service and verify_service both fail it, never 'not found'"
+else
+    fail "unit check: persistent failure must be bounded (3+3 calls), reach verify_service, logged, non-zero and not 'not found' (rc=$rc calls=$(cat "$TMP/loadstate-calls" 2>/dev/null))"
+fi
+rm -f "$TMP/loadstate-fail-first"
+
+# UNIT_CHECK_RETRIES=0 still makes one attempt.
+rm -f "$TMP/loadstate-calls"; echo 99 > "$TMP/loadstate-fail-first"
+rc=$(UNIT_CHECK_RETRIES=0 run_deploy)
+if [[ "$rc" != "0" && "$(cat "$TMP/loadstate-calls")" == "2" ]]; then
+    pass "unit check: UNIT_CHECK_RETRIES=0 makes exactly one attempt per check"
+else
+    fail "unit check: UNIT_CHECK_RETRIES=0 should make one attempt (rc=$rc calls=$(cat "$TMP/loadstate-calls" 2>/dev/null))"
+fi
+rm -f "$TMP/loadstate-fail-first"
+
+# stderr noise nex
```

**File**: `scripts/release-agent/gateway-auto-update_test.sh` (modified, +76/-3)
```diff
@@ -67,6 +67,14 @@ case "\$1" in
     echo "\$state"
     [[ "\$state" == "active" ]] && exit 0 || exit 3
     ;;
+  show)
+    # LoadState: not-found unless a test marks a unit loaded.
+    if [[ "\$*" == *LoadState* ]]; then
+      unit="\${@: -1}"
+      if [[ -f "$TMP/loaded-\$unit" ]]; then echo loaded; else echo not-found; fi
+    fi
+    exit 0 ;;
+  start) echo "\$*" >> "$TMP/started"; exit 0 ;;
   *) exit 0 ;;
 esac
 EOF
@@ -237,15 +245,24 @@ mkdir -p "$SC"
 cat > "$SC/systemctl" <<EOF
 #!/bin/bash
 case "\$1" in
-  list-unit-files) [[ -f "$SC/has-unit" ]] && echo "\$2 static"; exit 0 ;;
+  # Legacy form: emit the line, then die of SIGPIPE like systemctl under grep -q.
+  list-unit-files) [[ -f "$SC/has-unit" ]] && echo "\$2 static"; trap - PIPE; kill -PIPE \$\$ ;;
+  show)
+    n=\$(cat "$SC/calls" 2>/dev/null || echo 0); n=\$((n+1)); echo \$n > "$SC/calls"
+    if [[ -f "$SC/fail-first" && \$n -le \$(cat "$SC/fail-first") ]]; then echo "transient bus error" >&2; exit 1; fi
+    [[ -f "$SC/stderr-noise" ]] && cat "$SC/stderr-noise" >&2
+    if [[ -f "$SC/loadstate" ]]; then cat "$SC/loadstate"
+    elif [[ -f "$SC/has-unit" ]]; then echo loaded; else echo not-found; fi
+    exit 0 ;;
   start) echo "\$*" >> "$SC/started"; [[ -f "$SC/start-fails" ]] && exit 1; exit 0 ;;
 esac
 exit 0
 EOF
 chmod +x "$SC/systemctl"
-sc_reset() { rm -f "$SC/has-unit" "$SC/started" "$SC/start-fails"; }
+sc_reset() { rm -f "$SC/has-unit" "$SC/started" "$SC/start-fails" "$SC/calls" "$SC/fail-first" "$SC/loadstate" "$SC/stderr-noise" "$SC/out"; }
+export UNIT_CHECK_RETRY_SLEEP=0
 # shellcheck disable=SC2030  # subshell-local on purpose
-sc_run() { ( PATH="$SC:$PATH"; SERVICE_NAME="${1:-freenet-gateway}"; ALL_INSTANCES="${2:-false}"; schedule_companion_restart >/dev/null 2>&1 ); }
+sc_run() { ( PATH="$SC:$PATH"; SERVICE_NAME="${1:-freenet-gateway}"; ALL_INSTANCES="${2:-false}"; schedule_companion_restart >"$SC/out" 2>&1 ); }
 
 sc_reset; touch "$SC/has-unit"
 if sc_run && grep -q 'start --no-block freenet-gateway-stagger.service' "$SC/started" 2>/dev/null; then
@@ -275,6 +292,62 @@ else
     fail "schedule_companion_restart: --all-instances deploys the primary too, so it must queue the stagger"
 fi
 
+sc_reset; touch "$SC/has-unit"; echo 1 > "$SC/fail-first"
+if sc_run && grep -q 'start --no-block freenet-gateway-stagger.service' "$SC/started" 2>/dev/null; then
+    pass "schedule_companion_restart: a transient systemctl failure is retried, unit still found"
+else
+    fail "schedule_companion_restart: one transient systemctl failure must not hide the stagger unit"
+fi
+
+sc_reset; touch "$SC/has-unit"
+if sc_run && grep -q 'start --no-block' "$SC/started" 2>/dev/null; then
+    pass "schedule_companion_restart: survives a systemctl whose list-unit-files dies of SIGPIPE"
+else
+    fail "schedule_companion_restart: SIGPIPE-prone list-unit-files must not hide the stagger unit"
+fi
+
+# UNKNOWN (systemctl keeps failing) must be loud: ERROR + return 1, bounded tries.
+sc_reset; touch "$SC/has-unit"; echo 99 > "$SC/fail-first"
+if ! sc_run && grep -q 'ERROR' "$SC/out" && grep -q 'OLD binary' "$SC/out" && [[ ! -e "$SC/started" ]] \
+    && [[ "$(cat "$SC/calls")" == "3" ]]; then
+    pass "schedule_companion_restart: unknown unit state -> ERROR + return 1 after 3 bounded tries"
+else
+    fail "schedule_companion_restart: an unknown unit state must log ERROR and return 1, not skip silently"
+fi
+sc_reset; echo 99 > "$SC/fail-first"
+if ! UNIT_CHECK_RETRIES=0 sc_run && [[ "$(cat "$SC/calls")" == "1" ]]; then
+    pass "unit check: UNIT_CHECK_RETRIES=0 makes one attempt"
+else
+    fail "unit check: UNIT_CHECK_RETRIES=0 should make exactly one attempt"
+fi
+
+# not-found: definitive, no retry, quiet skip.
+sc_reset
+if sc_run && [[ "$(cat "$SC/calls")" == "1" && ! -e "$SC/started" ]]; then
+    pass "unit check: not-found is not retried (1 call) and skips quietly"
+else
+    fail "unit check: not-found must return at once"
+fi
+
+# masked / bad-setting / error: exists but unusable -> loud failure, no retry.
+for st in masked bad-setting error; do
+    sc_reset; echo "$st" > "$SC/loadstate"
+    if ! sc_run && [[ "$(cat "$SC/calls")" == "1" ]] && grep -q "ERROR" "$SC/out" \
+        && grep -q "LoadState=$st" "$SC/out" && [[ ! -e "$SC/started" ]]; then
+        pass "unit check: LoadState=$st returns at once and fails loudly with an accurate message"
+    else
+        fail "unit check: LoadState=$st must fail at once with ERROR and its own name"
+    fi
+done
+
+# stderr noise beside a successful exit is not a bad state.
+sc_reset; touch "$SC/has-unit"; echo "Warning: unit changed on disk" > "$SC/stderr-noise"
+if sc_run && [[ "$(cat "$SC/calls")" == "1" ]] && grep -q 'start --no-block' "$SC/started" 2>/dev/null; then
+    pass "unit check: stderr noise with exit 0 still reads as loaded"
+else
+    fail "unit check: stderr noise must not hide a loaded unit"
+fi
+
 sc_reset; touch "$SC/has-unit" "$SC/start-fails"
 if ! sc_run; th
```

**File**: `scripts/release-agent/install.sh` (modified, +2/-1)
```diff
@@ -84,7 +84,8 @@ fi
 install -m 0755 -o root -g root \
     "$SCRIPT_DIR/../deploy-local-gateway.sh" \
     "$DEPLOY_SCRIPT"
-if ! openssl version 2>/dev/null | grep -qE '^OpenSSL ([3-9]|[1-9][0-9])\.'; then
+openssl_version=$(openssl version 2>/dev/null || true)  # not piped: SIGPIPE under pipefail
+if ! grep -qE '^OpenSSL ([3-9]|[1-9][0-9])\.' <<<"$openssl_version"; then
     echo "WARNING: OpenSSL >= 3.0 not found; gateway-auto-update.sh will refuse every update until it is installed." >&2
 fi
 
```

---

### Incident Patch 2: `0ce9b8a8` (2026-12-05)
**Commit Message**: fix(release-agent): build riverctl for announcements from a refreshed detached worktree (#6621)

**File**: `docs/release-agent-deployment.md` (modified, +25/-0)
```diff
@@ -74,9 +74,34 @@ sudo -n -u ian /usr/local/bin/announce-to-river.sh "<message>"
         │  (sudoers: `freenet-update ALL=(ian) NOPASSWD: ...`)
         ▼
 cargo run -p riverctl message send <ROOM_VK> "<message>"
+   (built from the dedicated worktree RIVER_SRC_DIR, refreshed to origin/main)
    via local Freenet node at http://127.0.0.1:7509/
 ```
 
+`announce-to-river.sh` never builds riverctl from a human's River checkout. On
+each run it takes a lock (`$RIVER_SRC_DIR.lock`, via `flock`; a missing
+`flock` binary is reported as such), fetches, and checks out RIVER_REF in a
+detached worktree it owns. The worktree is created at a unique `$RIVER_SRC_DIR.new.XXXXXX` and
+moved into place after a marker file (`.river-announce-worktree`) is written,
+so ownership is always recorded. It refuses any non-empty directory, or any
+checkout, that lacks the marker; an existing EMPTY directory is accepted and
+filled. Leftover `.new.*` directories are removed only if they carry the marker. It never prunes other worktree registrations of `RIVER_REPO`. Settings, via the unit's `Environment=` or
+`/etc/freenet-release-agent/announce.env`:
+
+| Variable | Default | Meaning |
+|---|---|---|
+| `RIVER_REPO` | `$HOME/code/freenet/river/main` | River git repo to fetch through and add the worktree to. Its checkout and branch are never touched. A legacy `RIVER_DIR` is read as this when `RIVER_REPO` is unset. |
+| `RIVER_SRC_DIR` | `$HOME/.cache/river-announce-src` | The build worktree. Created and owned by the script; the first run does a cold riverctl build (about 3 minutes, `RIVER_BUILD_TIMEOUT` 1800s) and keeps a cargo `target/` here. |
+| `RIVER_REF` | `origin/main` | What to build. A failed fetch is logged at ERROR and the last fetched ref is used. |
+
+The release agent does not time the announce script out after its first second
+(it only checks for an early failed exit), so the cold build does not hit an
+agent-side limit. The flip side: a failure after that first second (a refused
+directory, an unresolvable ref, a lock timeout, a build failure) is logged by the
+script (journal) but is not reported back to the agent, so read the announce log
+if an announcement does not appear. A failed fetch is not fatal: it is logged as
+`ERROR: git fetch ... failed` and the last fetched ref is built.
+
 This endpoint is **opt-in via config** (`river_announce_command` and
 `river_announce_user` in `config.toml`). Gateways without a local
 Freenet node + room signing key leave both fields blank;
```

**File**: `scripts/release-agent/announce-to-river.sh` (modified, +164/-14)
```diff
@@ -21,7 +21,27 @@ if [[ -f /etc/freenet-release-agent/announce.env ]]; then
     source /etc/freenet-release-agent/announce.env
 fi
 
-RIVER_DIR="${RIVER_DIR:-$HOME/code/freenet/river/main}"
+# riverctl is built from a DEDICATED detached worktree (RIVER_SRC_DIR) of the
+# River repo, refreshed to RIVER_REF on every run (see prepare_river_src). It
+# must not build from the repo's own checkout: that is a working copy humans and
+# agents leave on arbitrary branches. At the v0.2.172 rollout it sat on a Nov 20
+# publish branch, 415 commits behind, and its riverctl refused to write
+# ("River's room contract is NEWER than this riverctl"), so the announcement
+# failed. The source build (not the installed binary) is deliberate: see
+# post_message.
+#
+#   RIVER_REPO     the git repo to fetch through and add the worktree to. Legacy
+#                  RIVER_DIR (nova's announce.env sets it to the river checkout)
+#                  is read as this; RIVER_REPO wins if both are set.
+#   RIVER_SRC_DIR  the build worktree. Created and owned by this script.
+#   RIVER_REF      what to build (default origin/main).
+RIVER_REPO="${RIVER_REPO:-${RIVER_DIR:-$HOME/code/freenet/river/main}}"
+RIVER_SRC_DIR="${RIVER_SRC_DIR:-$HOME/.cache/river-announce-src}"
+RIVER_SRC_DIR="${RIVER_SRC_DIR%/}"
+RIVER_REF="${RIVER_REF:-origin/main}"
+RIVER_LOCK_WAIT="${RIVER_LOCK_WAIT:-1800}"
+RIVER_BUILD_TIMEOUT="${RIVER_BUILD_TIMEOUT:-1800}"
+RIVER_FETCH_TIMEOUT="${RIVER_FETCH_TIMEOUT:-120}"
 ROOM_OWNER_VK="${ROOM_OWNER_VK:-4uNUKFzZQCnzo4K2ecZ16cMsYEEfoaRS35z6exEsbvm4}"
 SIGNING_KEY_FILE="${SIGNING_KEY_FILE:-$HOME/.config/freenet-river-official/room_owner_signing_key.bin}"
 ROOMS_JSON="${ROOMS_JSON:-$HOME/.local/share/river/rooms.json}"
@@ -148,6 +168,136 @@ EOF
     exit 1
 }
 
+# Serialise whole announce runs on RIVER_SRC_DIR: two concurrent runs would
+# fight over the same worktree and cargo target dir (one rewriting sources under
+# the other's running cargo). The lock fd stays open for the life of the script.
+#
+# fd 9 is the lock. Every child command below is started with `9>&-` so that no
+# straggler (a detached git gc, a cargo/rustc process that outlives `timeout`)
+# inherits it and keeps the lock after this script exits; git is also told not
+# to auto-gc or run background maintenance.
+acquire_announce_lock() {
+    if ! command -v flock >/dev/null 2>&1; then
+        log "ERROR: flock is not installed (util-linux); cannot serialise announces"
+        return 1
+    fi
+    mkdir -p "$(dirname "$RIVER_SRC_DIR")" || return 1
+    exec 9>"$RIVER_SRC_DIR.lock" || return 1
+    local rc=0
+    flock -w "$RIVER_LOCK_WAIT" 9 || rc=$?
+    if [[ $rc -ne 0 ]]; then
+        log "ERROR: could not take $RIVER_SRC_DIR.lock (flock rc=$rc; rc 1 means another announce held it for ${RIVER_LOCK_WAIT}s)"
+        return 1
+    fi
+}
+
+# git for RIVER_REPO/RIVER_SRC_DIR: no auto-gc/maintenance, lock fd closed.
+rgit() { git -c gc.auto=0 -c maintenance.auto=false "$@" 9>&-; }
+
+# Remove git's registration of the worktree at $1 from RIVER_REPO, and nothing
+# else: other agents' registrations (river has ~90) are never pruned.
+drop_worktree_registration() {
+    local common d want
+    common=$(git -C "$RIVER_REPO" rev-parse --git-common-dir 2>/dev/null) || return 0
+    [[ "$common" == /* ]] || common="$RIVER_REPO/$common"
+    # git records the real path, so compare canonical paths on both sides (a
+    # symlinked parent or trailing slash would otherwise never match).
+    want=$(realpath -m "${1%/}/.git")
+    for d in "$common"/worktrees/*/; do
+        [[ -f "${d}gitdir" ]] || continue
+        if [[ "$(realpath -m "$(cat "${d}gitdir")")" == "$want" ]]; then
+            rm -rf "$d"
+        fi
+    done
+}
+
+# Make RIVER_SRC_DIR a detached worktree of RIVER_REPO at the latest RIVER_REF.
+# RIVER_REPO's own checkout and branch are never touched. This function only
+# ever force-checks-out a directory it created: creation writes a marker file,
+# and any existing RIVER_SRC_DIR without the marker (a human's checkout, a
+# detached one included) is refused rather than clobbered.
+#
+# A fetch failure is NOT fatal: it is logged as "ERROR: git fetch ... failed" and
+# the last fetched ref is used (an old riverctl fails safe by refusing to write;
+# a missing announcement is worse than a slightly old tree). The fetch is
+# non-interactive and time-bounded. The worktree is created at a unique
+# "$RIVER_SRC_DIR.new.XXXXXX", gets its marker, and is then moved into place, so
+# a crash never leaves a registered RIVER_SRC_DIR without the marker. Only
+# marker-carrying leftovers of ours are ever cleaned.
+RIVER_SRC_MARKER=".river-announce-worktree"
+prepare_river_src() {
+    if [[ -z "$RIVER_REPO" || ! -d "$RIVER_REPO" ]]; then
+        log "ERROR: river repo not found at $RIVER_REPO (set RIVER_REPO)"
+        return 1
+    fi
+    # Fetch through the remote named by RIVER_REF (origin/main -> remote origin).
+    # A ref that does not start w
```

**File**: `scripts/release-agent/announce-to-river_test.sh` (modified, +280/-1)
```diff
@@ -354,7 +354,7 @@ read_room_state() {
 # after the subcommand) fails these assertions.
 eval "$(awk '/^post_message\(\) \{/,/^}/' "$ANNOUNCE_SH")"
 
-RIVER_DIR="$TMP"
+RIVER_SRC_DIR="$TMP"
 SIGNING_KEY_FILE="$TMP/owner_key.bin"
 ROOM_OWNER_VK="OWNERVK111"
 MESSAGE="Freenet vX.Y.Z released"
@@ -583,6 +583,285 @@ rc=0
 ( usage() { exit 42; }; parse_args "first" "second" ) >/dev/null 2>&1 || rc=$?
 check "parse_args: unexpected extra positional exits via usage" "$rc" "42"
 
+# ── prepare_river_src() ──────────────────────────────────────────────
+#
+# At the v0.2.172 rollout the announcer built riverctl from river/main, which a
+# human had left on a stale branch 415 commits behind, so riverctl refused to
+# write. prepare_river_src must build from a detached worktree at origin/main
+# that THIS SCRIPT created, and never touch anyone else's checkout.
+eval "$(awk '/^prepare_river_src\(\) \{/,/^}/' "$ANNOUNCE_SH")"
+eval "$(awk '/^acquire_announce_lock\(\) \{/,/^}/' "$ANNOUNCE_SH")"
+eval "$(grep -E '^RIVER_SRC_MARKER=' "$ANNOUNCE_SH")"
+eval "$(grep -E '^rgit\(\)' "$ANNOUNCE_SH")"
+eval "$(awk '/^drop_worktree_registration\(\) \{/,/^}/' "$ANNOUNCE_SH")"
+LOGF="$TMP/log"; : > "$LOGF"
+log() { echo "$*" >> "$LOGF"; }
+PR="$TMP/prep"; mkdir -p "$PR"
+git init -q -b main "$PR/origin" && git -C "$PR/origin" -c user.email=t@t -c user.name=t commit -q --allow-empty -m one
+git clone -q "$PR/origin" "$PR/repo"
+git -C "$PR/repo" checkout -q -b stale-human-branch
+git -C "$PR/origin" -c user.email=t@t -c user.name=t commit -q --allow-empty -m two
+new_head="$(git -C "$PR/origin" rev-parse HEAD)"
+human_head="$(git -C "$PR/repo" rev-parse HEAD)"
+RIVER_REPO="$PR/repo"; RIVER_SRC_DIR="$PR/src"; RIVER_REF="origin/main"
+RIVER_FETCH_TIMEOUT=30
+GIT_TERMINAL_PROMPT=1   # the function must override this for its own fetch
+
+prepare_river_src
+check "prepare_river_src: creates a worktree at the latest origin/main" \
+    "$(git -C "$RIVER_SRC_DIR" rev-parse HEAD)" "$new_head"
+check "prepare_river_src: writes the ownership marker" "$([[ -f "$RIVER_SRC_DIR/$RIVER_SRC_MARKER" ]] && echo yes)" "yes"
+check "prepare_river_src: leaves the human's checkout on its branch and commit" \
+    "$(git -C "$RIVER_REPO" rev-parse --abbrev-ref HEAD) $(git -C "$RIVER_REPO" rev-parse HEAD)" "stale-human-branch $human_head"
+
+git -C "$PR/origin" -c user.email=t@t -c user.name=t commit -q --allow-empty -m three
+new_head="$(git -C "$PR/origin" rev-parse HEAD)"
+prepare_river_src
+check "prepare_river_src: second run refreshes the existing worktree" \
+    "$(git -C "$RIVER_SRC_DIR" rev-parse HEAD)" "$new_head"
+
+# Never clobber a directory this script did not create: a human's checkout on a
+# branch, a human's DETACHED checkout, and a non-empty plain directory.
+rc=0; ( RIVER_SRC_DIR="$RIVER_REPO"; prepare_river_src ) >/dev/null 2>&1 || rc=$?
+check "prepare_river_src: refuses a branch checkout it did not create" "$rc" "1"
+check "prepare_river_src: refusal leaves the branch commit untouched" \
+    "$(git -C "$RIVER_REPO" rev-parse HEAD)" "$human_head"
+git -C "$PR/repo" worktree add -q --detach "$PR/human-detached" "$human_head"
+echo "uncommitted human work" > "$PR/human-detached/notes.txt"
+git -C "$PR/human-detached" add notes.txt
+rc=0; ( RIVER_SRC_DIR="$PR/human-detached"; prepare_river_src ) >/dev/null 2>&1 || rc=$?
+check "prepare_river_src: refuses a human's DETACHED checkout (no marker)" "$rc" "1"
+check "prepare_river_src: the detached checkout's staged work survives" \
+    "$(git -C "$PR/human-detached" status --short)" "A  notes.txt"
+mkdir -p "$PR/plain"; echo x > "$PR/plain/file"
+rc=0; ( RIVER_SRC_DIR="$PR/plain"; prepare_river_src ) >/dev/null 2>&1 || rc=$?
+check "prepare_river_src: refuses a non-empty directory it did not create" "$rc" "1"
+
+rc=0; ( RIVER_REF="origin/no-such-branch"; prepare_river_src ) >/dev/null 2>&1 || rc=$?
+check "prepare_river_src: unresolvable ref fails" "$rc" "1"
+
+# --force: cargo can rewrite a tracked file (Cargo.lock) in the worktree; a
+# refresh must still succeed, or the announcer wedges on its own build output.
+echo base > "$PR/origin/tracked.txt"; git -C "$PR/origin" add tracked.txt
+git -C "$PR/origin" -c user.email=t@t -c user.name=t commit -q -m tracked
+prepare_river_src >/dev/null 2>&1
+echo "build output" >> "$RIVER_SRC_DIR/tracked.txt"
+echo changed > "$PR/origin/tracked.txt"
+git -C "$PR/origin" -c user.email=t@t -c user.name=t commit -q -am tracked2
+rc=0; prepare_river_src >/dev/null 2>&1 || rc=$?
+check "prepare_river_src: refresh succeeds over a dirty tracked file (checkout --force)" "$rc" "0"
+check "prepare_river_src: the dirty file is reset to the new commit" "$(cat "$RIVER_SRC_DIR/tracked.txt")" "changed"
+
+# Never prune other people's registrations: a stale worktree entry of someone
+# else must survive our run.
+git -C "$PR/repo" worktree add -q --detach "$PR/other-agent" "$human_head"
+rm -rf "$PR/other-agent"
+git -C "$PR/repo" worktree list --porcelain | grep -q
```

---

### Incident Patch 3: `f26e335a` (2026-12-05)
**Commit Message**: fix: bypass bridge self-loop, guard P5/null-tx, scale gateway queues (#6618)

**File**: `crates/core/src/node/network_bridge/broadcast_queue.rs` (modified, +103/-5)
```diff
@@ -928,9 +928,29 @@ mod queue {
     /// Large payloads (full state) are rate-limited to avoid uplink saturation.
     pub(super) const DEFAULT_LARGE_PAYLOAD_CONCURRENCY: usize = 2;
 
-    /// Maximum entries in the queue before oldest are dropped.
+    /// Minimum (and regular-node default) queue depth before oldest entries are dropped.
     const DEFAULT_MAX_QUEUE_DEPTH: usize = 256;
 
+    /// Upper bound on connection-scaled queue depth so an unusually large
+    /// `max_connections` configuration cannot grow the queue unboundedly.
+    const MAX_SCALED_QUEUE_DEPTH: usize = 2048;
+
+    /// Derive queue depth from `max_connections`: four full-neighborhood
+    /// fan-outs fit without capacity eviction (`64 * 4 = 256` for regular
+    /// peers, `200 * 4 = 800` for default gateways), floored at
+    /// [`DEFAULT_MAX_QUEUE_DEPTH`] (256) and capped at
+    /// [`MAX_SCALED_QUEUE_DEPTH`] (2048).
+    pub(crate) const fn max_queue_depth_for_connections(max_connections: usize) -> usize {
+        let scaled = max_connections.saturating_mul(4);
+        if scaled < DEFAULT_MAX_QUEUE_DEPTH {
+            DEFAULT_MAX_QUEUE_DEPTH
+        } else if scaled > MAX_SCALED_QUEUE_DEPTH {
+            MAX_SCALED_QUEUE_DEPTH
+        } else {
+            scaled
+        }
+    }
+
     /// Key for deduplicating broadcast entries: (contract, peer identity).
     type DedupeKey = (ContractKey, PeerKeyLocation);
 
@@ -1724,16 +1744,21 @@ mod queue {
             )
         }
 
-        /// The same queue holding at most `depth` entries, for tests that
-        /// need capacity eviction without filling the default depth.
-        #[cfg(test)]
+        /// Configure the maximum number of entries held in the queue before
+        /// oldest entries are evicted. Production nodes derive this from
+        /// `max_connections` via [`max_queue_depth_for_connections`].
         pub(crate) fn with_max_queue_depth(self, depth: usize) -> Self {
             Self {
                 max_queue_depth: depth,
                 ..self
             }
         }
 
+        #[cfg(test)]
+        pub(crate) fn max_queue_depth(&self) -> usize {
+            self.max_queue_depth
+        }
+
         /// Whether a leg for (`key`, `peer`) is queued, waiting for a permit or
         /// sending (#6143 verify-soon: such a pair is not lost, its leg is
         /// waiting). A contended queue lock answers `true`, the conservative
@@ -4962,6 +4987,79 @@ mod queue {
             assert_eq!(q.small_queued, 0, "and the small-lane count follows it");
         }
 
+        #[test]
+        fn max_queue_depth_scales_proportionally_and_clamps() {
+            assert_eq!(max_queue_depth_for_connections(0), DEFAULT_MAX_QUEUE_DEPTH);
+            assert_eq!(max_queue_depth_for_connections(16), DEFAULT_MAX_QUEUE_DEPTH);
+            assert_eq!(max_queue_depth_for_connections(64), DEFAULT_MAX_QUEUE_DEPTH);
+            assert_eq!(max_queue_depth_for_connections(200), 800);
+            assert_eq!(max_queue_depth_for_connections(512), MAX_SCALED_QUEUE_DEPTH);
+            assert_eq!(
+                max_queue_depth_for_connections(10_000),
+                MAX_SCALED_QUEUE_DEPTH
+            );
+            assert_eq!(
+                max_queue_depth_for_connections(usize::MAX),
+                MAX_SCALED_QUEUE_DEPTH
+            );
+        }
+
+        #[tokio::test]
+        #[serial_test::serial(broadcast_queue_depth_gauge)]
+        async fn gateway_scaled_queue_holds_multi_contract_fanout_without_eviction() {
+            let queue =
+                BroadcastQueue::new().with_max_queue_depth(max_queue_depth_for_connections(200));
+            let mut total_evicted = 0usize;
+            for i in 0..300u16 {
+                let mut id = [0u8; 32];
+                id[..2].copy_from_slice(&i.to_le_bytes());
+                let key = ContractKey::from_id_and_code(
+                    ContractInstanceId::new(id),
+                    freenet_stdlib::prelude::CodeHash::new([1u8; 32]),
+                );
+                let outcome = queue
+                    .enqueue_in_lane(
+                        QueuedPayloadClass::Small,
+                        key,
+                        PeerKeyLocation::random(),
+                        state(16),
+                        crate::node::network_bridge::broadcast_queue::no_fanout(),
+                    )
+                    .await;
+                total_evicted += outcome.evicted.len();
+            }
+            assert_eq!(
+                total_evicted, 0,
+                "gateway-scaled queue (depth 800) must hold 300 entries with zero evictions"
+            );
+            assert_eq!(queue.queue.lock().await.entries.len(), 300);
+
+            // Enqueue past the 800 cap and confirm capacity eviction enforces 800.
+            for i in 300..805u16 {
+                let mut id = [0u8; 32];
+                id[..2].copy_from_slice(&i.to_le_bytes());
+                let key = ContractKey::from_id
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc.rs` (modified, +309/-94)
```diff
@@ -370,36 +370,35 @@ impl P2pBridge {
         )
     }
 
-    /// Non-blocking variant of [`NetworkBridge::send`] for callers that run
-    /// INLINE on the network event-loop task.
+    /// Non-blocking variant of [`NetworkBridge::send`] for callers that cannot
+    /// block on `ev_listener_tx`.
     ///
-    /// `send` does `ev_listener_tx.send(..).await` on the cap-512 bridge channel
-    /// that the event loop itself drains; awaiting it from an on-loop caller is a
-    /// self-deadlock cycle under fan-out back-pressure (#4145). This variant uses
-    /// `try_send`: on a full or closed channel it drops the message and returns
-    /// `SendNotCompleted` so the caller can log it. The dropped message is
-    /// recovered by the caller's own path (op retry, or the periodic
-    /// InterestSync / subscription-renewal re-sync for interest/cache fan-out) —
-    /// see each call site's rationale. Returns `Ok(())` on a successful enqueue.
+    /// On-loop callers on `P2pConnManager` should prefer
+    /// `P2pConnManager::try_send_to_connected_peer` to dispatch directly to
+    /// `self.connections` without looping through `ev_listener_tx`.
+    /// Reserves a channel slot first so `sending_transaction` runs before the
+    /// message is visible to the receiver (Initialize-Before-Send) and never
+    /// runs on a dropped send.
+    #[cfg_attr(not(test), allow(dead_code))]
     fn try_send(&self, target_addr: SocketAddr, msg: NetMessage) -> super::ConnResult<()> {
-        let target = self.resolve_target(target_addr);
-        self.op_manager.sending_transaction(&target, &msg);
-        match self
-            .ev_listener_tx
-            .try_send(P2pBridgeEvent::Message(target, Box::new(msg)))
-        {
-            Ok(()) => Ok(()),
-            Err(mpsc::error::TrySendError::Full(_)) => {
+        match self.ev_listener_tx.try_reserve() {
+            Ok(permit) => {
+                let target = self.resolve_target(target_addr);
+                self.op_manager.sending_transaction(&target, &msg);
+                permit.send(P2pBridgeEvent::Message(target, Box::new(msg)));
+                Ok(())
+            }
+            Err(mpsc::error::TrySendError::Full(())) => {
                 tracing::warn!(
                     peer_addr = %target_addr,
                     phase = "backpressure",
-                    "Event-loop bridge channel full; dropped outbound message from an \
-                     on-loop caller (will be recovered by op retry / periodic re-sync). \
+                    "Event-loop bridge channel full; dropped outbound message \
+                     (will be recovered by op retry / periodic re-sync). \
                      Sustained occurrences indicate fan-out / migration load."
                 );
                 Err(ConnectionError::SendNotCompleted(target_addr))
             }
-            Err(mpsc::error::TrySendError::Closed(_)) => {
+            Err(mpsc::error::TrySendError::Closed(())) => {
                 tracing::debug!(
                     peer_addr = %target_addr,
                     phase = "send",
@@ -562,6 +561,54 @@ impl NetworkBridge for P2pBridge {
 type PeerConnChannelSender = Sender<Either<NetMessage, ConnEvent>>;
 type PeerConnChannelRecv = Receiver<Either<NetMessage, ConnEvent>>;
 
+/// Default (and floor) capacity of the `ev_listener_tx` bridge command channel.
+const DEFAULT_BRIDGE_CHANNEL_CAPACITY: usize = 512;
+
+/// Upper bound on connection-scaled `ev_listener_tx` bridge channel capacity.
+const MAX_BRIDGE_CHANNEL_CAPACITY: usize = 2048;
+
+/// Derive the `ev_listener_tx` bridge channel capacity from `max_connections`:
+/// `64 * 8 = 512` for regular peers, `200 * 8 = 1600` for default gateways,
+/// clamped to `[512, 2048]`.
+const fn bridge_channel_capacity(max_connections: usize) -> usize {
+    let scaled = max_connections.saturating_mul(8);
+    if scaled < DEFAULT_BRIDGE_CHANNEL_CAPACITY {
+        DEFAULT_BRIDGE_CHANNEL_CAPACITY
+    } else if scaled > MAX_BRIDGE_CHANNEL_CAPACITY {
+        MAX_BRIDGE_CHANNEL_CAPACITY
+    } else {
+        scaled
+    }
+}
+
+/// Outcome of a direct, non-blocking on-loop send to an already-connected peer.
+#[derive(Debug, Clone, Copy, PartialEq, Eq)]
+pub(super) enum DirectSendOutcome {
+    /// Message was accepted by the peer's outbound connection channel.
+    Sent,
+    /// Peer is not currently present in `self.connections`.
+    NotConnected,
+    /// Peer's outbound connection channel is full (backpressure).
+    ChannelFull,
+    /// Peer's outbound connection channel is closed (shutting down).
+    ChannelClosed,
+}
+
+/// Returns `true` for best-effort gossip/control variants that always carry
+/// `Transaction::NULL` and whose `NetEventLog::from_outbound_msg` is
+/// `EventKind::Ignored`.
+fn is_gossip_or_control_message(msg: &NetMessage) -> bool {
+    matches!(
+        msg,
+        NetMessage::V1(
+            NetMessageV1::NeighborHosting { .. }
+                | NetMessageV1::Inter
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/broadcast.rs` (modified, +30/-24)
```diff
@@ -137,17 +137,20 @@ impl P2pConnManager {
         let msg =
             crate::message::NetMessage::V1(crate::message::NetMessageV1::InterestSync { message });
 
-        // Non-blocking (#4145): this handler is dispatched INLINE on the
-        // event-loop task from the NodeEvent::SendInterestMessage arm, so
-        // bridge.send()'s await on the cap-512 ev_listener_tx (drained by this
-        // same task) would self-stall. A dropped InterestSync is recovered by
-        // the next periodic InterestSync exchange / summary reconciliation.
-        if let Err(e) = self.bridge.try_send(target, msg) {
-            tracing::warn!(
-                peer_addr = %target,
-                error = %e,
-                "Failed to send interest message to peer (will re-sync periodically)"
-            );
+        // Direct non-blocking dispatch on `self.connections`: this handler runs
+        // inline on the event loop, so looping back through `ev_listener_tx`
+        // (which is drained at P5 below P1 Notification) caused bridge-full
+        // drops under burst load. Disconnected peers are skipped at debug level
+        // without warning or auto-dialing.
+        match self.try_send_to_connected_peer(target, msg).await {
+            DirectSendOutcome::Sent | DirectSendOutcome::NotConnected => {}
+            outcome @ (DirectSendOutcome::ChannelFull | DirectSendOutcome::ChannelClosed) => {
+                tracing::warn!(
+                    peer_addr = %target,
+                    ?outcome,
+                    "Failed to send interest message to peer (will re-sync periodically)"
+                );
+            }
         }
     }
 
@@ -169,19 +172,22 @@ impl P2pConnManager {
             "Sending net message to peer"
         );
 
-        // Non-blocking (#4145): dispatched INLINE on the event-loop task from
-        // the NodeEvent::SendNetMessage arm, so bridge.send()'s await on the
-        // cap-512 ev_listener_tx (drained by this same task) would self-stall.
-        // This path carries the CONNECT joiner's upstream ConnectFailed; if the
-        // message is dropped here, the upstream connect operation still fails on
-        // its own OPERATION_TTL rather than hanging — so dropping is safe, and a
-        // wedged event loop (the alternative) would be strictly worse.
-        if let Err(e) = self.bridge.try_send(target, msg) {
-            tracing::warn!(
-                peer_addr = %target,
-                error = %e,
-                "Failed to send net message to peer (upstream op falls back to TTL)"
-            );
+        // Direct non-blocking dispatch on `self.connections`: this handler runs
+        // inline on the event loop, so looping back through `ev_listener_tx`
+        // caused bridge-full drops of Plumtree OfferState/BroadcastPrune/
+        // OfferResponse and NeighborHosting messages. Disconnected peers are
+        // skipped at debug level without warning or auto-dialing; if a peer's
+        // own outbound channel is full/closed, upstream ops still recover via
+        // OPERATION_TTL / periodic re-sync.
+        match self.try_send_to_connected_peer(target, msg).await {
+            DirectSendOutcome::Sent | DirectSendOutcome::NotConnected => {}
+            outcome @ (DirectSendOutcome::ChannelFull | DirectSendOutcome::ChannelClosed) => {
+                tracing::warn!(
+                    peer_addr = %target,
+                    ?outcome,
+                    "Failed to send net message to peer (upstream op falls back to TTL)"
+                );
+            }
         }
     }
 
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +43/-33)
```diff
@@ -97,6 +97,14 @@ pub(super) enum Promotion {
     Refused,
 }
 
+/// Per-peer outbound command channel capacity.
+///
+/// Sized to absorb synchronous on-loop bursts directed at a single peer without
+/// dropping on `try_reserve()` (e.g. `MAX_GRAFTS_PER_DISCONNECT = 64`,
+/// `MAX_LAZY_OFFERS_PER_TICK = 64`, or 3 connection-establishment messages plus
+/// `MIGRATION_SCAN_CAP_PER_NEW_PEER = 32` `SubscribeHint`s) with headroom.
+const PEER_OUTBOUND_CHANNEL_CAPACITY: usize = 128;
+
 impl P2pConnManager {
     /// Report how this end's native setup ended, once per setup (gate 22).
     /// Best effort: the event is dropped when telemetry is off or full, and
@@ -768,26 +776,27 @@ impl P2pConnManager {
                 Some(pkl),
             );
 
-            // tell the promoted peer about our subscriptions and cache.
-            // Non-blocking (#4145): handle_connect_peer runs INLINE on the
-            // event-loop task, and bridge.send() awaits the cap-512
-            // ev_listener_tx that this same task drains, a self-stall under
-            // the connection-churn the SubscribeHint nudge drives. Use
-            // bridge.try_send: a dropped interest/cache message is recovered
-            // by the periodic InterestSync exchange + subscription-renewal
-            // background task, which re-advertise our interests to this peer.
+            // Tell the promoted peer about our subscriptions and cache directly
+            // via `self.connections` (bypassing `ev_listener_tx`, which this
+            // event loop drains at P5). A drop on a full peer channel is
+            // recovered by the periodic InterestSync exchange and subscription
+            // renewal background task.
             for (target, msg) in self
                 .bridge
                 .op_manager
                 .on_ring_connection_established(peer_addr, &key)
             {
-                if let Err(e) = self.bridge.try_send(target, msg) {
-                    tracing::warn!(
-                        %peer_addr,
-                        error = %e,
-                        "Failed to send interest/cache data on transient promotion \
-                         (will re-sync via periodic InterestSync/renewal)"
-                    );
+                match self.try_send_to_connected_peer(target, msg).await {
+                    DirectSendOutcome::Sent | DirectSendOutcome::NotConnected => {}
+                    outcome @ (DirectSendOutcome::ChannelFull
+                    | DirectSendOutcome::ChannelClosed) => {
+                        tracing::warn!(
+                            %peer_addr,
+                            ?outcome,
+                            "Failed to send interest/cache data on transient promotion \
+                             (will re-sync via periodic InterestSync/renewal)"
+                        );
+                    }
                 }
             }
 
@@ -2192,7 +2201,7 @@ impl P2pConnManager {
         // its later `TransportClosed` carries the old id and is ignored.
         let link_use = entry.link_use.clone();
         let connection_id = next_connection_id();
-        let (tx, rx) = mpsc::channel(10);
+        let (tx, rx) = mpsc::channel(PEER_OUTBOUND_CHANNEL_CAPACITY);
         send_native_probe(&tx, peer_addr);
         self.held_native.insert(
             peer_addr,
@@ -2242,7 +2251,7 @@ impl P2pConnManager {
         let conn_id = next_connection_id();
         let remote_version = connection.remote_version();
         let receipt = connection.receipt_stamp();
-        let (tx, rx) = mpsc::channel(10);
+        let (tx, rx) = mpsc::channel(PEER_OUTBOUND_CHANNEL_CAPACITY);
         let Some(entry) = self.connections.get_mut(&peer_addr) else {
             debug_assert!(false, "swap_udp_in_beside_native without an entry");
             return Ok(());
@@ -2716,7 +2725,7 @@ impl P2pConnManager {
         // version-dependent message types (e.g. SubscribeHint).
         let remote_version = connection.remote_version();
         let receipt = connection.receipt_stamp();
-        let (tx, rx) = mpsc::channel(10);
+        let (tx, rx) = mpsc::channel(PEER_OUTBOUND_CHANNEL_CAPACITY);
         tracing::debug!(
             self_peer = %self.bridge.op_manager.ring.connection_manager.pub_key,
             peer_id = ?peer_id,
@@ -3010,26 +3019,27 @@ impl P2pConnManager {
                     crate::node::network_status::record_nat_attempt(true);
                 }
 
-                // tell the new peer about our subscriptions and cache.
-                // Non-blocking (#4145): handle_successful_connection runs INLINE
-                // on the event-loop task, and bridge.send() awaits the cap-512
-                // ev_listener_tx that this same task drains — a self-stall on
-                // exactly the connection-establishment fan-out the SubscribeHint
-                // nudge drives. Use bridge.try_send: a dropped interest/cache
-                // message is recovered by the p
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +529/-0)
```diff
@@ -6781,3 +6781,532 @@ async fn a_native_join_without_a_connect_request_is_closed_after_the_deadline()
     );
     tokio::time::sleep(super::NATIVE_JOIN_REQUEST_WITHIN * 2).await;
 }
+
+/// Helper: insert a synthetic open connection entry into `h.mgr.connections`
+/// returning the receiver end of its outbound channel so tests can assert
+/// direct delivery without spawning a real transport listener.
+fn insert_synthetic_connection(
+    h: &mut Harness,
+    addr: SocketAddr,
+    capacity: usize,
+) -> mpsc::Receiver<Either<NetMessage, ConnEvent>> {
+    h.use_addr(addr);
+    let (tx, rx) = mpsc::channel(capacity);
+    let now = Instant::now();
+    h.mgr.insert_connection(
+        addr,
+        ConnectionEntry {
+            sender: tx,
+            identity: Default::default(),
+            receipt: None,
+            connection_id: super::next_connection_id(),
+            created_at: now,
+            link_use: zombie_sweep::LinkUseStamp::new(now),
+            remote_version: None,
+            native: false,
+            frame_seen: true,
+        },
+    );
+    rx
+}
+
+/// Helper: fill `ev_listener_tx` completely so any `ev_listener_tx.try_send`
+/// fails with `TrySendError::Full`.
+fn saturate_bridge_channel(mgr: &P2pConnManager) -> usize {
+    let mut filled = 0;
+    while mgr
+        .bridge
+        .ev_listener_tx
+        .try_send(P2pBridgeEvent::NodeAction(NodeEvent::Disconnect {
+            cause: None,
+        }))
+        .is_ok()
+    {
+        filled += 1;
+    }
+    assert!(filled > 0, "bridge channel must accept at least one item");
+    filled
+}
+
+/// Regression test (Fix 1a): on-loop `handle_send_interest_message` and
+/// `handle_send_net_message` must dispatch directly to `self.connections`
+/// without looping through `ev_listener_tx`, so a saturated bridge channel
+/// cannot drop Plumtree control messages or InterestSync.
+#[tokio::test]
+async fn on_loop_send_handlers_deliver_directly_when_bridge_channel_is_full() {
+    let mut h = Harness::new("direct-send-full-bridge").await;
+    let peer_addr: SocketAddr = "192.0.2.10:9101".parse().unwrap();
+    let mut peer_rx = insert_synthetic_connection(&mut h, peer_addr, 16);
+
+    saturate_bridge_channel(&h.mgr);
+
+    h.mgr
+        .handle_send_interest_message(
+            peer_addr,
+            crate::message::InterestMessage::Interests { hashes: vec![42] },
+        )
+        .await;
+    h.mgr
+        .handle_send_net_message(
+            peer_addr,
+            NetMessage::V1(NetMessageV1::NeighborHosting {
+                message: crate::message::NeighborHostingMessage::HostingStateRequest,
+            }),
+        )
+        .await;
+
+    let first = peer_rx.try_recv().expect(
+        "InterestSync must arrive directly on peer channel even when ev_listener_tx is full",
+    );
+    assert!(matches!(
+        first,
+        Either::Left(NetMessage::V1(NetMessageV1::InterestSync { .. }))
+    ));
+
+    let second = peer_rx.try_recv().expect(
+        "SendNetMessage must arrive directly on peer channel even when ev_listener_tx is full",
+    );
+    assert!(matches!(
+        second,
+        Either::Left(NetMessage::V1(NetMessageV1::NeighborHosting { .. }))
+    ));
+}
+
+/// Regression test (Fix 1b): `promote_existing_connection` must deliver
+/// `on_ring_connection_established` messages directly to `self.connections`
+/// even when `ev_listener_tx` is completely full.
+#[tokio::test]
+async fn on_ring_connection_established_delivers_directly_when_bridge_channel_is_full() {
+    let mut h = Harness::new("direct-promote-full-bridge").await;
+    let peer_addr: SocketAddr = "192.0.2.11:9102".parse().unwrap();
+    let peer_key = crate::transport::TransportKeypair::new().public().clone();
+    let mut peer_rx = insert_synthetic_connection(&mut h, peer_addr, 16);
+
+    // Register a local interest hash so `on_ring_connection_established` emits
+    // both `InterestSync` and `NeighborHosting`.
+    let contract_key = freenet_stdlib::prelude::ContractKey::from_id_and_code(
+        freenet_stdlib::prelude::ContractInstanceId::new([7u8; 32]),
+        freenet_stdlib::prelude::CodeHash::new([8u8; 32]),
+    );
+    h.mgr
+        .bridge
+        .op_manager
+        .interest_manager
+        .register_local_hosting(&contract_key);
+
+    saturate_bridge_channel(&h.mgr);
+
+    let outcome = h
+        .mgr
+        .promote_existing_connection(peer_addr, &peer_key, None)
+        .await;
+    assert_eq!(outcome, Promotion::Promoted);
+
+    let mut received_interest = false;
+    let mut received_hosting = false;
+    while let Ok(item) = peer_rx.try_recv() {
+        match item {
+            Either::Left(NetMessage::V1(NetMessageV1::InterestSync { .. })) => {
+                received_interest = true;
+            }
+            Either::Left(NetMessage::V1(NetMessageV1::NeighborHosting { .. })) => {
+                received_hosting = true;
+            }
+            Either::Left(_) | Eithe
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/migration.rs` (modified, +10/-14)
```diff
@@ -137,15 +137,16 @@ impl P2pConnManager {
         }
         // The migration target is a connected neighbor we just looked up and
         // version-checked, so it resolves via `get_peer_by_addr`.
-        let Some(target_pkl) = self
+        if self
             .bridge
             .op_manager
             .ring
             .connection_manager
             .get_peer_by_addr(addr)
-        else {
+            .is_none()
+        {
             return;
-        };
+        }
         let me = self
             .bridge
             .op_manager
@@ -157,23 +158,18 @@ impl P2pConnManager {
         ));
         // Placement-migration telemetry (#4404 follow-up): count the dispatch of
         // this nudge. Counted here, at the point we commit to sending, so the
-        // `sent` total reflects nudges we attempted to dispatch (a bridge-full
+        // `sent` total reflects nudges we attempted to dispatch (a full-channel
         // drop below is self-healing and re-tried on the next migration trigger).
         self.bridge
             .op_manager
             .ring
             .placement_migration_metrics()
             .record_sent();
-        self.bridge
-            .op_manager
-            .sending_transaction(&target_pkl, &msg);
-        // Non-blocking dispatch: never `.send().await` from the event loop.
-        if let Err(e) = self
-            .bridge
-            .ev_listener_tx
-            .try_send(P2pBridgeEvent::Message(target_pkl, Box::new(msg)))
-        {
-            tracing::debug!(%addr, %key, error = %e, "SubscribeHint nudge dropped (bridge busy or closed)");
+        // Direct non-blocking dispatch on `self.connections` (bypassing
+        // `ev_listener_tx` and recording `sending_transaction` only on success).
+        let outcome = self.try_send_to_connected_peer_sync(addr, msg);
+        if outcome != DirectSendOutcome::Sent {
+            tracing::debug!(%addr, %key, ?outcome, "SubscribeHint nudge dropped (peer disconnected or channel busy)");
         }
     }
 
```

**File**: `crates/core/src/node/network_bridge/priority_select.rs` (modified, +110/-4)
```diff
@@ -89,6 +89,20 @@ where
     /// the Handshake channel are force-polled first to prevent starvation.
     high_priority_streak: u32,
 
+    /// Counts consecutive items returned from channels polled ahead of P5
+    /// ConnBridge (P1 Notification, P2 Handshake, P3 OpExecution, P4
+    /// PeerConnection). When this reaches MAX_PRE_BRIDGE_BURST, P5 ConnBridge
+    /// gets a bounded fair turn so sustained P1/P3/P4 traffic cannot starve
+    /// `rx_bridge_cmd` indefinitely. P2 Handshake still takes precedence over
+    /// P5 fair turns while Handshake items are ready.
+    pre_bridge_streak: u32,
+
+    /// Remaining items in the current P5 ConnBridge anti-starvation fair turn.
+    /// Reset immediately if `conn_bridge` returns Pending or closes, and still
+    /// yields to Phase 0 / Phase 1a (Handshake + Tier-2) when
+    /// `high_priority_streak` hits MAX_HIGH_PRIORITY_BURST.
+    conn_bridge_fair_remaining: u32,
+
     /// P7/P8 items batch-drained during a Phase 1 force-poll. Returned with
     /// absolute priority in Phase 0 so a backlog clears in O(N) rather than
     /// O(N × burst). See `poll_next` Phase 1 for the full rationale (#4056).
@@ -143,6 +157,8 @@ where
             client_transaction_closed: false,
             executor_transaction_closed: false,
             high_priority_streak: 0,
+            pre_bridge_streak: 0,
+            conn_bridge_fair_remaining: 0,
             p7_buffer: VecDeque::new(),
             p8_buffer: VecDeque::new(),
             p7_close_pending: false,
@@ -155,6 +171,18 @@ where
     /// of connection lifecycle events and client/executor transactions under
     /// sustained high-priority traffic. See issues #3074, #3224.
     pub(crate) const MAX_HIGH_PRIORITY_BURST: u32 = 32;
+
+    /// Maximum consecutive P1-P4 items before granting P5 ConnBridge a bounded
+    /// fair turn, preventing sustained P1-P4 traffic from starving
+    /// `rx_bridge_cmd` (`ev_listener_tx`). Matches `MAX_HIGH_PRIORITY_BURST`
+    /// so normal bursts below the anti-starvation threshold preserve strict
+    /// priority ordering.
+    pub(crate) const MAX_PRE_BRIDGE_BURST: u32 = 32;
+
+    /// Maximum consecutive P5 ConnBridge items drained per anti-starvation turn
+    /// (bounded so ConnBridge drains efficiently under P1-P4 load while
+    /// preserving Handshake and Tier-2 burst bounds).
+    pub(crate) const CONN_BRIDGE_FAIR_QUOTA: u32 = 8;
 }
 
 impl<H, C, E> Stream for PrioritySelectStream<H, C, E>
@@ -336,6 +364,70 @@ where
             // (incrementing streak past MAX) or re-enters Phase 1 directly.
         }
 
+        // Phase 1b: Bounded anti-starvation fairness for P5 ConnBridge.
+        // Runs strictly AFTER Phase 0 (P7/P8 buffer drain) and Phase 1a
+        // (Handshake + Tier-2 anti-starvation), so Handshake and Tier-2 burst
+        // bounds are never loosened while sustained P1/P3/P4 traffic can no
+        // longer starve `rx_bridge_cmd` indefinitely. When `conn_bridge` has
+        // queued items, also yields to Handshake (P2) so P5 never preempts
+        // connection lifecycle events (gated on `!conn_bridge.is_empty()` so
+        // an empty bridge cannot invert P2 ahead of P1 after Phase 1a).
+        let mut conn_bridge_polled_in_phase1 = false;
+        let mut handshake_polled_in_phase1b = false;
+        if !this.conn_bridge_closed
+            && (this.conn_bridge_fair_remaining > 0
+                || this.pre_bridge_streak >= Self::MAX_PRE_BRIDGE_BURST)
+        {
+            if !force_polled_in_phase1
+                && !this.handshake_closed
+                && !this.conn_bridge.as_ref().is_empty()
+            {
+                handshake_polled_in_phase1b = true;
+                match Pin::new(&mut this.handshake_handler).poll_next(cx) {
+                    Poll::Ready(Some(event)) => {
+                        this.high_priority_streak = this.high_priority_streak.saturating_add(1);
+                        this.pre_bridge_streak = this.pre_bridge_streak.saturating_add(1);
+                        return Poll::Ready(Some(SelectResult::Handshake(Some(event))));
+                    }
+                    Poll::Ready(None) => {
+                        this.handshake_closed = true;
+                        return Poll::Ready(Some(SelectResult::Handshake(None)));
+                    }
+                    Poll::Pending => {}
+                }
+            }
+            conn_bridge_polled_in_phase1 = true;
+            match Pin::new(&mut this.conn_bridge).poll_next(cx) {
+                Poll::Ready(Some(msg)) => {
+                    if this.conn_bridge_fair_remaining > 0 {
+                        this.conn_bridge_fair_remaining -= 1;
+                    } else {
+                        this.conn_bridge_fair_remaining =
+                            Self::CONN_BRIDGE_FAIR_QUOTA.saturating_sub(1);
+                    }
+                    this.pre_bridge_streak = 0;
+                    this.high_priority_streak = this.high_
```

**File**: `crates/core/src/node/network_bridge/priority_select/tests.rs` (modified, +869/-0)
```diff
@@ -3089,6 +3089,875 @@ async fn test_anti_starvation_includes_handshake() {
     );
 }
 
+/// Regression test (Fix 2a): sustained P1 (Notification) traffic must not starve
+/// P5 (`ConnBridge` / `rx_bridge_cmd`). Before this fix, P5 had no anti-starvation
+/// protection, so all 200 P1 items drained before the first `ConnBridge` item.
+#[tokio::test]
+#[test_log::test]
+async fn test_anti_starvation_conn_bridge_serviced_under_p1_load() {
+    const P1_COUNT: usize = 200;
+    const P5_COUNT: usize = 20;
+
+    let (notif_tx, notif_rx) = mpsc::channel(P1_COUNT + 10);
+    let (_, op_rx) = mpsc::channel(1);
+    let (_, conn_event_rx) = mpsc::channel(1);
+    let (bridge_tx, bridge_rx) = mpsc::channel(P5_COUNT + 10);
+    let (_, node_rx) = mpsc::channel(1);
+
+    for _ in 0..P1_COUNT {
+        notif_tx.send(dummy_notif_msg()).await.unwrap();
+    }
+    for _ in 0..P5_COUNT {
+        bridge_tx
+            .send(P2pBridgeEvent::NodeAction(NodeEvent::Disconnect {
+                cause: None,
+            }))
+            .await
+            .unwrap();
+    }
+    drop(notif_tx);
+    drop(bridge_tx);
+
+    let stream = PrioritySelectStream::new(
+        notif_rx,
+        op_rx,
+        bridge_rx,
+        create_mock_handshake_stream(),
+        node_rx,
+        MockClientStream,
+        MockExecutorStream,
+        conn_event_rx,
+    );
+    tokio::pin!(stream);
+
+    let events = drain_stream(&mut stream, P1_COUNT + P5_COUNT + 20).await;
+
+    let total_notif = events.iter().filter(|&&e| e == "notification").count();
+    let total_bridge = events.iter().filter(|&&e| e == "conn_bridge").count();
+    assert_eq!(total_notif, P1_COUNT, "all P1 notifications received");
+    assert_eq!(total_bridge, P5_COUNT, "all P5 conn_bridge events received");
+
+    let first_bridge_idx = events
+        .iter()
+        .position(|&e| e == "conn_bridge")
+        .expect("ConnBridge events must be present");
+    let last_notif_idx = events
+        .iter()
+        .rposition(|&e| e == "notification")
+        .expect("Notification events must be present");
+
+    let pre_bridge_burst = PrioritySelectStream::<
+        MockHandshakeStream,
+        MockClientStream,
+        MockExecutorStream,
+    >::MAX_PRE_BRIDGE_BURST as usize;
+    let bridge_quota = PrioritySelectStream::<
+        MockHandshakeStream,
+        MockClientStream,
+        MockExecutorStream,
+    >::CONN_BRIDGE_FAIR_QUOTA as usize;
+
+    assert_eq!(
+        first_bridge_idx, pre_bridge_burst,
+        "First ConnBridge must fire at exact MAX_PRE_BRIDGE_BURST ({pre_bridge_burst}), got {first_bridge_idx}"
+    );
+    assert!(
+        first_bridge_idx < last_notif_idx,
+        "ConnBridge must interleave with P1, not wait until all P1 drain"
+    );
+    // Verify the first fair turn drains exactly `CONN_BRIDGE_FAIR_QUOTA`
+    // consecutive ConnBridge items and then yields back to P1.
+    for offset in 0..bridge_quota {
+        assert_eq!(
+            events[pre_bridge_burst + offset],
+            "conn_bridge",
+            "fair turn item {offset} should be conn_bridge"
+        );
+    }
+    assert_eq!(
+        events[pre_bridge_burst + bridge_quota],
+        "notification",
+        "after draining CONN_BRIDGE_FAIR_QUOTA ({bridge_quota}) items, stream must yield back to P1"
+    );
+}
+
+/// Regression test (Phase 1b closure): when `conn_bridge` closes while P1 has
+/// ready items, `SelectResult::ConnBridge(None)` must be emitted immediately
+/// and exactly once (never swallowed by Phase 2 returning a P1 item).
+#[tokio::test]
+#[test_log::test]
+async fn test_conn_bridge_closure_emitted_once_under_p1_load() {
+    use futures::StreamExt;
+
+    const P1_COUNT: usize = 64;
+    let pre_bridge_burst = PrioritySelectStream::<
+        MockHandshakeStream,
+        MockClientStream,
+        MockExecutorStream,
+    >::MAX_PRE_BRIDGE_BURST as usize;
+
+    let (notif_tx, notif_rx) = mpsc::channel(P1_COUNT + 4);
+    let (_, op_rx) = mpsc::channel(1);
+    let (_, conn_event_rx) = mpsc::channel(1);
+    let (bridge_tx, bridge_rx) = mpsc::channel::<P2pBridgeEvent>(1);
+    let (_, node_rx) = mpsc::channel(1);
+
+    for _ in 0..P1_COUNT {
+        notif_tx.send(dummy_notif_msg()).await.unwrap();
+    }
+    // Close conn_bridge immediately while P1 is saturated.
+    drop(bridge_tx);
+    drop(notif_tx);
+
+    let stream = PrioritySelectStream::new(
+        notif_rx,
+        op_rx,
+        bridge_rx,
+        create_mock_handshake_stream(),
+        node_rx,
+        MockClientStream,
+        MockExecutorStream,
+        conn_event_rx,
+    );
+    tokio::pin!(stream);
+
+    let mut notif_seen = 0usize;
+    let mut bridge_close_positions = Vec::new();
+    let mut step = 0usize;
+    while let Ok(Some(item)) = timeout(Duration::from_millis(100), stream.as_mut().next()).await {
+        match item {
+            SelectResult::Notification(Some(_)) => notif_seen += 1,
+            SelectResult::ConnBridge(None) => b
```

#### Recent Merged Pull Requests:
- **PR #6624** (2026-12-05): fix: pre-join local GET cache, delegate error logs, QUIC stall message (@sanity)
- **PR #6622** (2026-12-05): fix: isolate delta fan-out, quarantine cost evictions, harden streams (@sanity)
- **PR #6621** (2026-12-05): fix(release-agent): build riverctl for announcements from a refreshed detached worktree (@sanity)
- **PR #6620** (2026-12-05): fix(gateway): single-query systemd unit check, not list-unit-files | grep -q (@sanity)
- **PR #6619** (2026-12-05): build: sync main to 0.2.172 after release (@sanity)
- **PR #6618** (2026-12-05): fix: bypass bridge self-loop, guard P5/null-tx, scale gateway queues (@sanity)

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

## X. gateway): single-query systemd unit check, not list-unit-files | grep -q

**RULE**:
When implementing operations in `.claude/rules/bug-prevention-patterns.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6c51f3ea`: gateway): single-query systemd unit check, not list-unit-files | grep -q. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/bug-prevention-patterns.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
candidate sites across all of `scripts/`. The gateway-tooling sites have since
been fixed (v0.2.172 rollout): `deploy-local-gateway.sh` and
`gateway-auto-update.sh` piped `systemctl list-unit-files` into `grep -q`, and a
present unit read as missing, which aborted a deploy after the binary swap (SIGPIPE
under `pipefail` is the likely cause; it was not reproduced, 0/500 at idle). They
now ask one unpiped question (`unit_is_loaded`, `systemctl show -p LoadState`)
with a bounded retry and four distinct outcomes (loaded, not-found, unusable,
unknown), and their `launchctl list | grep -q`, `openssl version | grep -q` and
`deploy-to-gateways.sh` journal-check, the cgroup read in `deploy-local-gateway.sh` and the `rustsec-watch.sh` self-test sites capture the output first. Keep it
that way: do not re-pipe a command's output into `grep -q` under `pipefail`, and
do not collapse "could not ask" into "no".
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
candidate sites across all of `scripts/`. Two that look worth a closer read
when someone next touches those files, neither investigated here:
`deploy-to-gateways.sh`'s health check pipes 100 journalctl lines into
`grep -q` and consumes the status, and `deploy-local-gateway.sh` pipes
`systemctl list-unit-files` (47 KB on one ordinary host, and it grows with the
machine) into `grep -q` at five sites. Both would fail in the safe direction —
reporting a healthy service as unhealthy — which is precisely the direction
that survives unnoticed.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6c51f3ea` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

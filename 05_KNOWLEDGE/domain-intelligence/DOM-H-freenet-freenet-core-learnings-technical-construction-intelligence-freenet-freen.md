# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T21:40:16.892Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T21:40:16.892Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `a57bdca7`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T21:40:08.326Z  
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
> **Harvest Timestamp**: 2026-12-05T21:40:08.320Z  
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
- **Issue #6635** (2026-12-05): **fix(hosting): rate-limit resident-overhead evictions**
  *Symptoms*: ## Problem  A drop in a peer's resident-overhead hosting budget was applied in a single eviction pass. v0.2.172 (#6527) dropped desktop budgets to their 64 MiB floor, and the largest holders deleted 4k-30k hosted copies each within minutes of upgrading, before anyone could notice. #6631 restored the budget. This PR makes sure any future budget drop, deliberate or accidental, is shed gradually instead.  ## Approach  Evictions driven by resident-overhead pressure **alone** are capped at 64 per 60-second window, **net of the contracts admitted in the same window**.  - **Net of admissions:** `evict_over_budget` also runs on every arrival. A cap on evictions alone would let a busy peer grow without bound while over budget. With the offset, each arrival is still matched by one eviction, so steady-state churn is unthrottled and only the backlog is paced. - **Not capped:** evictions where the state-byte (disk) budget is also exceeded, so disk use stays bounded; and the `Overflow` valve. - **Log volume:** while pacing, each arrival re-enters the pass. Once a window's pause has been logged, those passes log nothing. That covers the sweep-entry line, the per-victim line, and the op-scoped backstop warning, which would otherwise report every paced arrival as the pathological case. - **Telemetry:** passes stopped by the cap while still over budget are counted as `hosting_resident_overhead_eviction_deferrals_total` in the router snapshot. This is a count of passes, not contracts.  The vict

- **Issue #6634** (2026-12-05): **fix(client): fix Flatbuffers errors, delegate backoff, refusals, web cache**
  *Symptoms*: Addresses four general client, delegate, and web-archive root causes and log-cleanliness issues found in production gateway and hosted peer logs (no per-delegate or per-contract special cases):  1. **Flatbuffers `ClientError` framing and `Blocked NodeQueries` dedup** (`client_events/websocket.rs`):    - Route all remaining 7 `ClientError` Flatbuffers send sites through `encode_client_error_fbs` so every Flatbuffers error frame tags `HostResponseType::Error` (`5`) instead of `freenet-stdlib` 0.12.x's `HostResponseType::Ok` (`4`), preventing browser clients from silently dropping `onErr` and retrying indefinitely.    - Deduplicate `Blocked NodeQueries from contract web app` logs per connection (`WARN` once, `DEBUG` on repeats).  2. **`DelegateRateLimiter` correlation, 30 s cap, decay, and log dedup** (`util/backoff.rs`, `client_events.rs`, `client_events/{proxy,combinator,websocket}.rs`, `server.rs`, `server/client_api.rs`):    - Thread `delegate_origin: Option<([u8; 32], bool)>` through `ClientEventsProxy::send_with_delegate_origin` so flattened `OperationError` (`deser_failed`, `MissingSecret`, queue-full) and keyless `DelegateError::ExecutionError` responses arm backoff on the originating delegate key and lane.    - Wire `listeners.next()` `Ok(HostResponse::DelegateResponse { key, .. })` successes into `record_success` (with half-decay via `record_success_with_decay`), raise the ceiling from 5 s to 30 s without sliding active windows, use `cleanup_after_retry_grace()` so 30 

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

### Incident Patch 1: `37912044` (2026-12-05)
**Commit Message**: fix(core): curb update resync loops, fail-fast orphan waits, fix tracing (#6633)

**File**: `.claude/rules/operations.md` (modified, +3/-2)
```diff
@@ -77,8 +77,9 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
   → A failed GET stream is labelled per `stream_failure_is_peer_caused`,
     used by the client (claim and assembly), the relay's claim arm and the
     test hook: every assembly failure (a cancellation does not record which
-    side ended it) and a claim timeout blame the hop; a claim waiter dropped
-    on this node does not. Exception on GET relays (#5829): GET relays bound
+    side ended it) and peer-caused claim failures (`Timeout`, `Refused`,
+    `Disconnected`) blame the hop; a claim waiter dropped on this node
+    (`WaiterCancelled`) or already claimed (`AlreadyClaimed`) does not. Exception on GET relays (#5829): GET relays bound
     their forward and post-header resolution by an HTL-scaled `relay_deadline`
     (`relay_get_round_trip_timeout`, 12 s..=57 s, 5 s per hop, 3 s below
     `OPERATION_TTL`, with `GET_RELAY_MIN_FORWARD_BUDGET = 5 s` and
```

**File**: `crates/core/src/node.rs` (modified, +278/-11)
```diff
@@ -2499,11 +2499,14 @@ where
                             // >= 2 distinct peers reach `INCOMPAT_TRIP_THRESHOLD`
                             // and force a perfectly delta-capable contract into
                             // full-state-only fan-out for `DELTA_INCOMPAT_TTL`
-                            // (10 min).
+                            // (10 min). Wire-ambiguous resync arms stay capped
+                            // at `DELTA_INCOMPAT_TTL` and never escalate along
+                            // `DELTA_INCOMPAT_TTL_LADDER` (which is restricted
+                            // to locally-verified delta-apply rejections).
                             //
                             // The pre-existing queue-full repair (#4857) has
                             // the identical attribution, so this is not a new
-                            // defect, and it self-heals on the TTL. Fixing it
+                            // defect, and it self-heals on the 10 min TTL. Fixing it
                             // needs a reason on the wire, which means a
                             // version-gated APPEND of a new variant (never a
                             // field added to an existing one — see the repo's
@@ -6629,25 +6632,53 @@ async fn handle_interest_sync_message(
                             source,
                             crate::operations::update::AutoFetchReason::InboundRelay,
                         );
-                    } else if !op_manager.ring.may_merge_relayed_update(&key) {
-                        return None;
                     }
+                    // Do not upsert the sender's summary when apply failed.
+                    return None;
+                }
+                Ok(ContractHandlerEvent::UpdateResponse {
+                    new_value: Err(err),
+                    ..
+                }) => {
+                    if err.is_contract_exec_rejection()
+                        && !err.is_contract_queue_full()
+                        && !err.is_scheduler_timeout()
+                    {
+                        let class = if err.is_wasm_timeout() {
+                            crate::ring::merge_backoff::MergeFailureClass::Timeout
+                        } else {
+                            crate::ring::merge_backoff::MergeFailureClass::Invalid
+                        };
+                        let payload_hash =
+                            crate::ring::merge_backoff::merge_payload_hash(false, &state_bytes);
+                        op_manager.ring.merge_backoff.record_failure(
+                            key.id(),
+                            source,
+                            class,
+                            payload_hash,
+                        );
+                    }
+                    tracing::debug!(
+                        from = %source,
+                        contract = %key,
+                        event = "resync_failed",
+                        error = %err,
+                        "ResyncResponse update failed"
+                    );
+                    // Do not upsert the sender's summary when apply failed.
+                    return None;
                 }
                 Ok(other) => {
-                    // Display, not Debug, for `other` — `?other` Debug-prints
-                    // the full UpdateResponse, expands the inner
-                    // anyhow::Error, and emits a ~15-line backtrace per call
-                    // under queue saturation (issue #4251).
-                    // ContractHandlerEvent's hand-written Display
-                    // (`contract/handler.rs:706`) gives a single-line variant
-                    // summary without expanding nested anyhow chains.
+                    // Display, not Debug, for `other` so nested anyhow chains
+                    // stay single-line under saturation (issue #4251).
                     tracing::debug!(
                         from = %source,
                         contract = %key,
                         event = "resync_failed",
                         response = %other,
                         "Unexpected response to resync update"
                     );
+                    return None;
                 }
                 Err(e) => {
                     tracing::error!(
@@ -6657,6 +6688,7 @@ async fn handle_interest_sync_message(
                         error = %e,
                         "Failed to apply resync state"
                     );
+                    return None;
                 }
             }
 
@@ -10891,6 +10923,241 @@ mod tests {
         );
     }
 
+    /// Regression test: when a solicited `ResyncResponse` fails `UpdateQuery`,
+    /// it must NEVER upsert the sender's summary into `interest_manager`:
+    /// - `InvalidUpdate` exec rejection records `MergeFailureClass::Invalid` in `merge_backoff`
+    /// - `ContractQueueFull` and `SchedulerOverloaded` do NOT record `merge_backoff`
+    /// - WASM compute timeout records
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +21/-7)
```diff
@@ -1612,7 +1612,14 @@ impl AssemblyFailure {
         let (message, cause) = match failure {
             StreamFailure::Claim(e) => (
                 format!("claim_or_wait: {e}"),
-                StreamAbortCause::ClaimTimeout,
+                match e {
+                    OrphanStreamError::Disconnected | OrphanStreamError::Refused => {
+                        StreamAbortCause::Cancelled
+                    }
+                    OrphanStreamError::Timeout
+                    | OrphanStreamError::WaiterCancelled
+                    | OrphanStreamError::AlreadyClaimed => StreamAbortCause::ClaimTimeout,
+                },
             ),
             StreamFailure::Assembly(e) => (
                 format!("stream assembly: {e}"),
@@ -1654,7 +1661,11 @@ pub(crate) enum StreamFailure {
 /// claim another task already owns, are not.
 pub(crate) fn stream_failure_is_peer_caused(failure: &StreamFailure) -> bool {
     match failure {
-        StreamFailure::Claim(OrphanStreamError::Timeout) => true,
+        StreamFailure::Claim(
+            OrphanStreamError::Timeout
+            | OrphanStreamError::Refused
+            | OrphanStreamError::Disconnected,
+        ) => true,
         StreamFailure::Claim(
             OrphanStreamError::WaiterCancelled | OrphanStreamError::AlreadyClaimed,
         ) => false,
@@ -2871,11 +2882,12 @@ async fn assemble_and_cache_stream(
             return Ok(StreamProgress::default());
         }
         Err(e) => {
-            // No inbound stream was ever claimed — zero fragments observed.
-            // Recorded here (not at the transport `StreamHandle::assemble`
-            // site) because this failure is owned by the claim layer, which
-            // never reaches `assemble`.
-            crate::node::network_status::record_stream_recv_abort_claim_timeout();
+            // Only record claim-timeout when the claim actually timed out
+            // (matching the relay/code-fetch claim sites); fast-fail Refused
+            // and Disconnected aborts are not claim timeouts.
+            if matches!(e, OrphanStreamError::Timeout) {
+                crate::node::network_status::record_stream_recv_abort_claim_timeout();
+            }
             return Err(AssemblyFailure::from_failure(
                 &StreamFailure::Claim(e),
                 None,
@@ -12952,6 +12964,8 @@ mod route_attempt_driver_tests {
         use crate::operations::orphan_streams::OrphanStreamError as Claim;
         for (failure, peer_caused) in [
             (StreamFailure::Claim(Claim::Timeout), true),
+            (StreamFailure::Claim(Claim::Refused), true),
+            (StreamFailure::Claim(Claim::Disconnected), true),
             (StreamFailure::Claim(Claim::WaiterCancelled), false),
             (StreamFailure::Claim(Claim::AlreadyClaimed), false),
             (StreamFailure::Assembly(StreamError::Cancelled), true),
```

**File**: `crates/core/src/operations/orphan_streams.rs` (modified, +660/-46)
```diff
@@ -30,6 +30,7 @@
 //! - Periodic GC task cleans up expired orphans via `gc_expired()`
 
 use std::net::SocketAddr;
+use std::sync::atomic::{AtomicU64, AtomicUsize, Ordering};
 use std::time::Duration;
 use tokio::time::Instant;
 
@@ -73,8 +74,19 @@ enum Slot {
     /// The stream arrived before its metadata (RequestStreaming /
     /// ResponseStreaming): the handle and when it was registered.
     Orphan(IncomingStream, Instant),
-    /// The metadata arrived first: the claimant waiting for the stream.
-    Waiter(oneshot::Sender<IncomingStream>),
+    /// The metadata arrived first: the claimant waiting for the stream, paired
+    /// with the peer's connection generation at registration time so a dropped
+    /// older connection never cancels a waiter registered after reconnect.
+    Waiter(
+        oneshot::Sender<Result<IncomingStream, OrphanStreamError>>,
+        u64,
+    ),
+}
+
+/// Active connection tracking for one peer address.
+struct PeerConnState {
+    active_conns: usize,
+    latest_gen: u64,
 }
 
 pub struct OrphanStreamRegistry {
@@ -83,14 +95,14 @@ pub struct OrphanStreamRegistry {
     /// Both sides live in ONE map on purpose (#5731). `register_orphan`
     /// (transport task) and `claim_or_wait` (operations task) each
     /// check-then-insert under the key's entry lock, so they cannot both miss
-    /// each other. With two maps — orphans and waiters — the claim could see no
+    /// each other. With two maps (orphans and waiters) the claim could see no
     /// orphan and park a waiter while the transport saw no waiter and parked an
     /// orphan, stranding the stream until `STREAM_CLAIM_TIMEOUT`.
     slots: crate::util::DecisionDashMap<StreamKey, Slot>,
 
     /// Streams that have already been claimed. Used for deduplication when
     /// both the embedded metadata (in fragment #1) and the separate metadata
-    /// message arrive — only the first one should be processed.
+    /// message arrive (only the first one should be processed).
     claimed_streams: DashMap<StreamKey, ()>,
 
     /// Keys whose claimant gave up before the stream arrived
@@ -100,19 +112,202 @@ pub struct OrphanStreamRegistry {
     /// only hold its buffer until GC. A new claim of the key clears its mark.
     /// Bounded by [`MAX_ABANDONED_CLAIMS`] and expired by `gc_expired`.
     abandoned: DashMap<StreamKey, Instant>,
+
+    /// Short-lived tombstones for streams refused or failed by the transport
+    /// before registration ([`Self::fail_stream`]). A late companion
+    /// `ShortMessage` calling `claim_or_wait` observes the tombstone and fails
+    /// fast instead of parking for `STREAM_CLAIM_TIMEOUT`. Bounded by
+    /// [`MAX_FAILED_STREAMS`] (tracked via `failed_streams_size` to avoid
+    /// scanning all shards under a `slots` lock) and expired by `gc_expired`.
+    failed_streams: DashMap<StreamKey, (OrphanStreamError, Instant)>,
+    failed_streams_size: AtomicUsize,
+
+    /// Active connection generations per peer address, used by
+    /// [`Self::cancel_peer_waiters`] to wake waiters of a dropped connection
+    /// without cancelling waiters registered after a fast reconnect.
+    peer_conns: DashMap<SocketAddr, PeerConnState>,
+
+    /// Monotonic generator for connection generation tokens (starts at 1; 0
+    /// denotes no registered connection).
+    next_conn_gen: AtomicU64,
 }
 
 /// Most abandoned claims remembered at once. Past this an abandoned stream
 /// is parked and aged out by `gc_expired`, as before abandonment existed.
 const MAX_ABANDONED_CLAIMS: usize = 4096;
 
+/// Most failed-stream tombstones remembered at once. Entries age out via
+/// `gc_expired` and are never refreshed by ordinary use, so rejecting new
+/// tombstones at the cap bounds memory while degrading gracefully to the
+/// existing claim timeout.
+const MAX_FAILED_STREAMS: usize = 4096;
+
 impl OrphanStreamRegistry {
     /// Creates a new empty registry.
     pub fn new() -> Self {
         Self {
             slots: crate::util::compact_decision_dashmap(),
             claimed_streams: crate::util::compact_dashmap(),
             abandoned: crate::util::compact_dashmap(),
+            failed_streams: crate::util::compact_dashmap(),
+            failed_streams_size: AtomicUsize::new(0),
+            peer_conns: crate::util::compact_dashmap(),
+            next_conn_gen: AtomicU64::new(0),
+        }
+    }
+
+    /// Record a bounded fail-fast tombstone ONLY if `key` is currently vacant.
+    ///
+    /// Never overwrites an existing tombstone so repeated refused fragments
+    /// cannot refresh its timestamp past `ORPHAN_STREAM_TIMEOUT`. Uses
+    /// `failed_streams_size` instead of `DashMap::len()` so callers holding a
+    /// `slots` shard lock never lock all `failed_streams` shards.
+    fn record_failed_tombstone(&self, key: StreamKey, reason: OrphanStreamError) {
+        use dashmap::mapref::entry::Entry;
+        match self.failed_streams.entry(key) {
+            Entry::Occupied(_) 
```

**File**: `crates/core/src/operations/update.rs` (modified, +144/-8)
```diff
@@ -683,14 +683,23 @@ fn log_update_contract_failure(key: &ContractKey, err: &ExecutorError) {
         );
     } else if err.is_contract_queue_full() {
         // Issue #4251: transient backpressure, not operator-actionable. A
-        // hot contract fires this hundreds of times/sec — DEBUG keeps real
+        // hot contract fires this hundreds of times/sec; DEBUG keeps real
         // failures visible at ERROR.
         tracing::debug!(
             contract = %key,
             error = %err,
             event = "queue_full",
             "Update skipped: per-contract queue saturated"
         );
+    } else if err.is_scheduler_timeout() {
+        // Execution pool saturated before guest ran (transient load);
+        // matches `log_broadcast_to_streaming_failure`.
+        tracing::debug!(
+            contract = %key,
+            error = %err,
+            event = "scheduler_overloaded",
+            "Update skipped: execution pool saturated, guest never ran (transient)"
+        );
     } else {
         tracing::error!(
             contract = %key,
@@ -707,17 +716,18 @@ fn log_update_contract_failure(key: &ContractKey, err: &ExecutorError) {
 /// The two decisions (log severity, auto-fetch) use DIFFERENT predicates
 /// because they answer different questions:
 ///
-/// - Log severity uses `is_invalid_update_rejection` (narrow): only the
-///   contract WASM's typed "invalid contract update" rejection counts as
-///   benign. Out-of-gas, traps, timeouts stay at WARN even though the
-///   contract code is present. Issue #4251 adds a third level: queue-full
-///   logs at DEBUG (transient backpressure, not an operator-actionable
-///   fault).
+/// - Log severity separates benign rejections, transient overload, and real
+///   failures: `is_invalid_update_rejection` logs at INFO (stale rebroadcast),
+///   `is_contract_queue_full` and `is_scheduler_timeout` log at DEBUG
+///   (transient backpressure/pool saturation, not operator-actionable faults),
+///   other `is_contract_exec_rejection` failures (out-of-gas, traps, WASM
+///   timeouts) log at WARN as execution failures (without claiming the contract
+///   is missing), and non-exec failures log at WARN as not ready locally.
 ///
 /// - Auto-fetch uses `is_contract_exec_rejection` (broad) AND
 ///   `!is_contract_queue_full` (issue #4251): any time the contract code
 ///   DID execute (whether successfully rejecting a stale state or running
-///   out of gas), OR the contract's queue is just saturated, the code is
+///   out of gas), OR the contract's queue/scheduler is saturated, the code is
 ///   present locally and a self-heal GET would be wasted. Auto-fetch only
 ///   fires for failures where the contract is actually missing (e.g.,
 ///   missing parameters after restart, storage error).
@@ -769,6 +779,17 @@ pub(crate) fn log_broadcast_to_streaming_failure(
             event = "scheduler_overloaded",
             "BroadcastToStreaming update skipped: execution pool saturated, guest never ran (transient)"
         );
+    } else if err.is_contract_exec_rejection() {
+        // The contract IS ready locally and WASM ran, but execution failed
+        // (e.g. OOG, trap, timeout). Keep WARN without falsely claiming
+        // the contract is not ready locally.
+        tracing::warn!(
+            tx = %tx,
+            %key,
+            error = %err,
+            event = "contract_exec_failed",
+            "BroadcastToStreaming update failed during contract execution"
+        );
     } else {
         tracing::warn!(
             tx = %tx,
@@ -1646,6 +1667,82 @@ pub(crate) async fn send_summary_back_on_rejection(
     }
 }
 
+/// Variant of [`send_summary_back_on_rejection`] that performs a single
+/// throttled summary lookup, sends `InterestMessage::Summaries` when our local
+/// summary matches `sender_summary_bytes`, and returns whether the summaries
+/// matched.
+///
+/// Returns `false` when `sender_summary_bytes` is empty, when
+/// `should_send_summary_notification` throttles the lookup (preventing
+/// unthrottled rejection-triggered `summarize_state` floods), when no local
+/// summary is available, or when summaries differ. Callers that get `false`
+/// fall through conservatively to normal failure handling so needed resyncs
+/// are never dropped.
+pub(crate) async fn send_summary_back_on_rejection_and_check_match(
+    op_manager: &OpManager,
+    key: &ContractKey,
+    target_addr: SocketAddr,
+    sender_summary_bytes: &[u8],
+) -> bool {
+    use crate::message::{SummariesEmitter, SummaryEntry};
+    use crate::ring::interest::contract_hash;
+
+    if sender_summary_bytes.is_empty() {
+        return false;
+    }
+
+    if !op_manager
+        .interest_manager
+        .should_send_summary_notification(key)
+    {
+        return false;
+    }
+
+    let Some(our_summary) = op_manager
+        .interest_manager
+        .get_contract_summary(op_manager, key)
+        .await
+    else {
+        tracing::debug!
```

**File**: `crates/core/src/operations/update/op_ctx_task.rs` (modified, +802/-254)
```diff
@@ -528,30 +528,10 @@ async fn drive_client_update(
                         .into())));
                     }
 
-                    // Issue #4251: per-contract queue saturation is
-                    // transient backpressure, not an operator-actionable
-                    // failure. On a hot contract this fires hundreds of
-                    // times per second; ERROR-level here drowns real
-                    // failures on the originator path. Real WASM faults
-                    // (OOG, traps, missing parameters) keep the ERROR
-                    // level.
-                    if err.is_contract_queue_full() {
-                        tracing::debug!(
-                            tx = %client_tx,
-                            contract = %key,
-                            error = %err,
-                            event = "queue_full",
-                            "update: per-contract queue saturated before forwarding"
-                        );
-                    } else {
-                        tracing::error!(
-                            tx = %client_tx,
-                            contract = %key,
-                            error = %err,
-                            phase = "error",
-                            "update: failed to apply update locally before forwarding"
-                        );
-                    }
+                    // Transient load (queue full, scheduler timeout) logs at
+                    // DEBUG; benign contract invalid-update rejections log at
+                    // INFO; real WASM/storage faults keep ERROR.
+                    log_client_update_local_apply_error(&client_tx, &key, &err);
                     return Err(err);
                 }
             };
@@ -633,6 +613,118 @@ fn classify_update_outcome_for_op_stats(outcome: &DriverOutcome) -> bool {
     matches!(outcome, DriverOutcome::Publish(Ok(_)))
 }
 
+fn log_client_update_local_apply_error(tx: &Transaction, key: &ContractKey, err: &OpError) {
+    if err.is_contract_queue_full() {
+        tracing::debug!(
+            tx = %tx,
+            contract = %key,
+            error = %err,
+            event = "queue_full",
+            "update: per-contract queue saturated before forwarding"
+        );
+    } else if err.is_scheduler_timeout() {
+        tracing::debug!(
+            tx = %tx,
+            contract = %key,
+            error = %err,
+            event = "scheduler_overloaded",
+            "update: execution pool saturated before forwarding (transient)"
+        );
+    } else if err.is_invalid_update_rejection() {
+        tracing::info!(
+            tx = %tx,
+            contract = %key,
+            error = %err,
+            event = "merge_rejected_invalid_update",
+            "update: contract rejected incoming update before forwarding"
+        );
+    } else {
+        tracing::error!(
+            tx = %tx,
+            contract = %key,
+            error = %err,
+            phase = "error",
+            "update: failed to apply update locally before forwarding"
+        );
+    }
+}
+
+fn log_client_update_infrastructure_error(tx: &Transaction, err: &OpError) {
+    if err.is_contract_queue_full() {
+        tracing::debug!(
+            tx = %tx,
+            error = %err,
+            event = "queue_full",
+            "update: contract queue saturated; publishing client error"
+        );
+    } else if err.is_scheduler_timeout() {
+        tracing::debug!(
+            tx = %tx,
+            error = %err,
+            event = "scheduler_overloaded",
+            "update: execution pool saturated; publishing client error"
+        );
+    } else if err.is_invalid_update_rejection() {
+        tracing::info!(
+            tx = %tx,
+            error = %err,
+            event = "merge_rejected_invalid_update",
+            "update: contract rejected incoming update; publishing client error"
+        );
+    } else {
+        tracing::warn!(
+            tx = %tx,
+            error = %err,
+            "update: infrastructure error; publishing synthesized client error"
+        );
+    }
+}
+
+fn log_relay_update_driver_error(
+    tx: &Transaction,
+    key: &ContractKey,
+    err: &OpError,
+    phase: &'static str,
+    msg: &'static str,
+) {
+    if err.is_contract_queue_full() {
+        tracing::debug!(
+            tx = %tx,
+            %key,
+            error = %err,
+            phase,
+            event = "queue_full",
+            "{msg}"
+        );
+    } else if err.is_scheduler_timeout() {
+        tracing::debug!(
+            tx = %tx,
+            %key,
+            error = %err,
+            phase,
+            event = "scheduler_overloaded",
+            "{msg}"
+        );
+    } else if err.is_invalid_update_rejection() {
+        tracing::info!(
+            tx = %tx,
+            %key,
+            error = %err,
+            phase,
+            event = "merge_rejected_invalid_update",
+            "{msg}"
+        );
+    } els
```

**File**: `crates/core/src/ring/delta_incompat.rs` (modified, +349/-28)
```diff
@@ -55,26 +55,32 @@
 //!    executor), so it counts contract-wide with no corroboration
 //!    requirement.
 //!
-//! The memo arms for [`DELTA_INCOMPAT_TTL`] when the EFFECTIVE strike count
-//! — local strikes plus (resync strikes if corroborated by ≥2 distinct
-//! peers, else 0) — reaches [`INCOMPAT_TRIP_THRESHOLD`], with no intervening
-//! successful delta apply. Trip-at-1 would flip a healthy contract to
-//! full-state fan-out on a single benign stale-version rejection (the same
-//! rationale as `merge_backoff::INVALID_TRIP_THRESHOLD`); a delta-incapable
-//! contract fails every delta from every peer, so it trips within one or two
-//! broadcast rounds anyway.
+//! The memo arms when the EFFECTIVE strike count (local strikes plus resync
+//! strikes if corroborated by >=2 distinct peers, else 0) reaches
+//! [`INCOMPAT_TRIP_THRESHOLD`], with no intervening successful delta apply.
+//! Trip-at-1 would flip a healthy contract to full-state fan-out on a single
+//! benign stale-version rejection (the same rationale as
+//! `merge_backoff::INVALID_TRIP_THRESHOLD`); a delta-incapable contract fails
+//! every delta from every peer, so it trips within one or two broadcast rounds
+//! anyway. When armed, per-cycle strike and corroboration counters reset so
+//! each re-arm after expiry must re-prove [`INCOMPAT_TRIP_THRESHOLD`].
+//! Wire-ambiguous resync arms stay capped at [`DELTA_INCOMPAT_TTL`], while
+//! repeated locally-verified delta rejections escalate along
+//! [`DELTA_INCOMPAT_TTL_LADDER`] (`10m -> 30m -> 2h -> 12h`).
 //!
 //! While armed, [`DeltaIncompat::suppress_deltas`] tells the broadcast path
 //! (`broadcast_queue::broadcast_to_single_peer`) to skip delta computation
 //! and send full state directly.
 //!
 //! ## Self-healing
 //!
-//! - A successful delta apply for the contract clears the memo AND the
-//!   failure counter ([`DeltaIncompat::record_delta_success`]) — proof the
-//!   contract does take deltas.
-//! - Otherwise the memo expires after [`DELTA_INCOMPAT_TTL`]; the next delta
-//!   either works (memo stays clear) or re-arms it.
+//! - A successful delta apply for the contract clears the memo, failure
+//!   counters, and escalation streak ([`DeltaIncompat::record_delta_success`]),
+//!   proving the contract takes deltas.
+//! - Otherwise the memo expires after its active TTL ([`DELTA_INCOMPAT_TTL`]
+//!   for wire-ambiguous resync arms, or the current step of
+//!   [`DELTA_INCOMPAT_TTL_LADDER`] for locally-verified arms); the next delta
+//!   either succeeds (clearing the entry) or re-proves the threshold to re-arm.
 //!
 //! ## Bounded growth
 //!
@@ -96,14 +102,37 @@ use tokio::time::Instant;
 
 use crate::util::time_source::TimeSource;
 
-/// How long a contract stays in full-state-only mode once the memo arms.
+/// Base duration a contract stays in full-state-only mode once the memo arms.
 ///
 /// Long enough to kill the resync loop's steady state (~1 cycle/min per peer
 /// in the HQk7 incident); short enough that a spuriously-armed healthy
 /// contract pays at most 10 min of full-state fan-out before deltas are
-/// retried. Matches `merge_backoff::FAILED_PAYLOAD_TTL`.
+/// retried. Wire-ambiguous resync arms are always capped at this duration;
+/// only locally-verified delta rejections escalate along
+/// [`DELTA_INCOMPAT_TTL_LADDER`]. Matches `merge_backoff::FAILED_PAYLOAD_TTL`.
 pub(crate) const DELTA_INCOMPAT_TTL: Duration = Duration::from_secs(10 * 60);
 
+/// Escalating TTL ladder applied when a contract re-arms via locally-verified
+/// delta rejections (`note_delta_apply_failed`) without an intervening
+/// successful delta apply (`10m -> 30m -> 2h -> 12h` cap).
+///
+/// Contract WASM is immutable under its `ContractKey`, so a delta-incapable
+/// contract will keep rejecting deltas after the initial 10-minute window
+/// expires. Escalating the suppression window eliminates recurring resync loops
+/// while still resetting immediately on any successful delta apply. Wire-ambiguous
+/// `note_resync_request` arms never escalate past [`DELTA_INCOMPAT_TTL`].
+pub(crate) const DELTA_INCOMPAT_TTL_LADDER: [Duration; 4] = [
+    DELTA_INCOMPAT_TTL,             // 10 min (1st arm)
+    Duration::from_secs(30 * 60),   // 30 min (2nd arm)
+    Duration::from_secs(2 * 3600),  // 2 hours (3rd arm)
+    Duration::from_secs(12 * 3600), // 12 hours (4th+ arm cap)
+];
+
+/// Maximum TTL in [`DELTA_INCOMPAT_TTL_LADDER`].
+#[cfg(test)]
+pub(crate) const DELTA_INCOMPAT_MAX_TTL: Duration =
+    DELTA_INCOMPAT_TTL_LADDER[DELTA_INCOMPAT_TTL_LADDER.len() - 1];
+
 /// How long after sending a delta an incoming `ResyncRequest` from that peer
 /// is attributed to the delta failing to apply. Receivers ResyncRequest the
 /// sender immediately on a failed delta apply, so the true gap is round-trip
@@ -124,8 +153,10 @@ pub(crate) const MAX_TRACKED_CONTRACTS: usize = 8_192;
 /// Hard cap on tracked `(contract, peer)` delta-send attributions.
 pub(crate) const MAX_TRACKED_DELTA_S
```

**File**: `crates/core/src/tracing/tracer.rs` (modified, +729/-51)
```diff
@@ -670,6 +670,305 @@ where
         .and(LevelFilter::WARN)
 }
 
+thread_local! {
+    /// Per-event rate-limit decision shared across all sinks (`main`, `error`,
+    /// `console`) during one synchronous `Subscriber::event(&event)` dispatch.
+    ///
+    /// `None` means no accepting sink has evaluated the rate limiters for the
+    /// current event yet; `Some(bool)` caches the decision so sibling sinks
+    /// that also accept the same event share it without spending a second
+    /// token. Reset on exit from `EventScopeResetSubscriber::event` via a
+    /// panic-safe drop guard.
+    static EVENT_RATE_DECISION: std::cell::Cell<Option<bool>> = const { std::cell::Cell::new(None) };
+}
+
+/// Drop guard that restores the previous `EVENT_RATE_DECISION` when a
+/// `Subscriber::event` call returns (or unwinds), supporting reentrant logging.
+struct EventRateDecisionGuard {
+    prev: Option<bool>,
+}
+
+impl EventRateDecisionGuard {
+    fn enter() -> Self {
+        let prev = EVENT_RATE_DECISION.with(|cell| cell.replace(None));
+        Self { prev }
+    }
+}
+
+impl Drop for EventRateDecisionGuard {
+    fn drop(&mut self) {
+        EVENT_RATE_DECISION.with(|cell| cell.set(self.prev));
+    }
+}
+
+/// Thin wrapper `Subscriber` that brackets every `Subscriber::event` dispatch
+/// with [`EventRateDecisionGuard`] so sibling [`RateLimitedSink`] layers share
+/// one rate-limit token per emitted event.
+struct EventScopeResetSubscriber<S> {
+    inner: S,
+}
+
+impl<S> EventScopeResetSubscriber<S> {
+    fn new(inner: S) -> Self {
+        Self { inner }
+    }
+}
+
+impl<S: tracing::Subscriber> tracing::Subscriber for EventScopeResetSubscriber<S> {
+    fn on_register_dispatch(&self, subscriber: &tracing::Dispatch) {
+        self.inner.on_register_dispatch(subscriber);
+    }
+
+    fn register_callsite(
+        &self,
+        metadata: &'static tracing::Metadata<'static>,
+    ) -> tracing::subscriber::Interest {
+        self.inner.register_callsite(metadata)
+    }
+
+    fn max_level_hint(&self) -> Option<LevelFilter> {
+        self.inner.max_level_hint()
+    }
+
+    fn enabled(&self, metadata: &tracing::Metadata<'_>) -> bool {
+        self.inner.enabled(metadata)
+    }
+
+    fn new_span(&self, span: &tracing::span::Attributes<'_>) -> tracing::span::Id {
+        self.inner.new_span(span)
+    }
+
+    fn record(&self, span: &tracing::span::Id, values: &tracing::span::Record<'_>) {
+        self.inner.record(span, values);
+    }
+
+    fn record_follows_from(&self, span: &tracing::span::Id, follows: &tracing::span::Id) {
+        self.inner.record_follows_from(span, follows);
+    }
+
+    fn event_enabled(&self, event: &tracing::Event<'_>) -> bool {
+        self.inner.event_enabled(event)
+    }
+
+    fn event(&self, event: &tracing::Event<'_>) {
+        let _guard = EventRateDecisionGuard::enter();
+        self.inner.event(event);
+    }
+
+    fn enter(&self, span: &tracing::span::Id) {
+        self.inner.enter(span);
+    }
+
+    fn exit(&self, span: &tracing::span::Id) {
+        self.inner.exit(span);
+    }
+
+    fn clone_span(&self, id: &tracing::span::Id) -> tracing::span::Id {
+        self.inner.clone_span(id)
+    }
+
+    fn drop_span(&self, id: tracing::span::Id) {
+        #[allow(deprecated)]
+        self.inner.drop_span(id);
+    }
+
+    fn try_close(&self, id: tracing::span::Id) -> bool {
+        self.inner.try_close(id)
+    }
+
+    fn current_span(&self) -> tracing_core::span::Current {
+        self.inner.current_span()
+    }
+
+    unsafe fn downcast_raw(&self, id: std::any::TypeId) -> Option<*const ()> {
+        // SAFETY: delegates directly to `self.inner.downcast_raw` with the same TypeId contract.
+        unsafe { self.inner.downcast_raw(id) }
+    }
+}
+
+/// Sink-layer wrapper that enforces shared per-callsite and global event rate
+/// limiting inside `on_event`, AFTER the layer's own per-layer `EnvFilter` has
+/// accepted the event.
+///
+/// Why rate-limit inside `on_event` behind each layer's per-layer `EnvFilter`:
+/// 1. Every `EnvFilter` stays directly attached to `Registry` (no detached
+///    filters, no nested `.with_filter(...)`, no global `Layer` ahead of PLFs),
+///    so span-scoped `RUST_LOG` directives (e.g. `off,[probe]=info`) work.
+/// 2. Statically disabled spans (`debug_span!`/`trace_span!`) and suppressed
+///    events (`moka=off` INFO) cache `Interest::never()` and never reach
+///    `on_new_span` or `on_event`.
+/// 3. Enabled spans (`on_new_span`) never touch either rate limiter, so
+///    high-frequency `info_span!` creation spends zero tokens and preserves
+///    span fields on child events.
+/// 4. Events that pass any sink's `EnvFilter` evaluate `per_callsite` and
+///    `rate_limiter` once per event via `EVENT_RATE_DECISION`, so a shared
+///    `WARN`/`ERROR` written to `main`, `error`, and `console` spends exactly
+///    one token and cannot be bypassed by `Interest::always()` callsite caching
+///    (#4
```

---

### Incident Patch 2: `1f0cf96b` (2026-12-05)
**Commit Message**: fix(hosting): rate-limit resident-overhead evictions (#6635)

**File**: `crates/core/src/ring.rs` (modified, +8/-2)
```diff
@@ -2347,6 +2347,10 @@ impl Ring {
             snapshot.hosting_resident_overhead_bytes = Some(hosting.resident_overhead_bytes);
             snapshot.hosting_resident_overhead_evictions_total =
                 Some(hosting.resident_overhead_evictions_total);
+            // Rate-capped passes (#6632): climbing means the resident budget
+            // fell well below what this peer hosts and eviction is being paced.
+            snapshot.hosting_resident_overhead_eviction_deferrals_total =
+                Some(hosting.resident_overhead_eviction_deferrals_total);
             snapshot.hosting_resident_overhead_evicted_charged_bytes_total =
                 Some(hosting.resident_overhead_evicted_charged_bytes_total);
             // All neighbour-record bytes, hosted or not (#5647): compared with
@@ -13930,8 +13934,10 @@ mod hosting_stats_mirror_source_tests {
     /// scrape below can only under-count (a declaration shape it cannot parse),
     /// and a floor set below the true count lets exactly that go unnoticed.
     /// Adding a field means bumping this deliberately AND mirroring the field.
-    // 20 since idle-TTL eviction added `idle_ttl_evictions_total`.
-    const EXPECTED_HOSTING_CACHE_STATS_FIELDS: usize = 20;
+    // 20 since idle-TTL eviction added `idle_ttl_evictions_total`; 21 since
+    // the resident eviction rate cap (#6632) added
+    // `resident_overhead_eviction_deferrals_total`.
+    const EXPECTED_HOSTING_CACHE_STATS_FIELDS: usize = 21;
 
     fn production_source() -> &'static str {
         const FULL: &str = include_str!("ring.rs");
```

**File**: `crates/core/src/ring/hosting/cache.rs` (modified, +529/-28)
```diff
@@ -493,6 +493,13 @@ pub(crate) struct HostingCacheStats {
     /// [`HostingCache::resident_overhead_evictions_total`] for the exact
     /// semantics (may overlap with [`Self::budget_evictions_total`]).
     pub resident_overhead_evictions_total: u64,
+    /// Monotonic count of eviction passes that stopped while still over the
+    /// resident-overhead budget because the per-window rate cap was spent
+    /// (#6632). A pass, not a contract: a node paced through a large budget drop
+    /// counts one per arrival or sweep until it is back under budget. Nonzero
+    /// and climbing means the resident budget fell well below what the peer
+    /// hosts; see [`MAX_RESIDENT_NET_EVICTIONS_PER_WINDOW`].
+    pub resident_overhead_eviction_deferrals_total: u64,
     /// Monotonic sum of the resident bytes CHARGED to contracts at the moment
     /// resident-overhead pressure evicted them (#5647): what the accounting
     /// stopped counting, not a measurement of memory released. The
@@ -1227,6 +1234,11 @@ pub struct HostingCache<T: TimeSource> {
     /// hosted contracts hold, not just state bytes, is shaping retention. See
     /// [`HostingCacheStats::resident_overhead_evictions_total`].
     resident_overhead_evictions_total: u64,
+    /// See [`HostingCacheStats::resident_overhead_eviction_deferrals_total`].
+    resident_overhead_eviction_deferrals_total: u64,
+    /// Current window of the resident-only eviction rate cap (#6632); `None`
+    /// until the first resident-only eviction decision.
+    resident_eviction_window: Option<ResidentEvictionWindow>,
     /// Monotonic sum of the resident bytes charged to contracts evicted while
     /// resident-overhead pressure was active (#5647): [`HOSTED_ENTRY_BYTES`]
     /// plus the entry's charged interest bytes, per victim. See
@@ -1542,6 +1554,62 @@ pub(crate) const MIN_CO_HOST_CONNECTION_AGE_FOR_IDLE_EVICTION: Duration =
 /// `ChangeInterests`.
 pub(crate) const MAX_IDLE_EVICTIONS_PER_SWEEP: usize = 64;
 
+/// Most contracts that resident-overhead pressure ALONE may shed per
+/// [`RESIDENT_EVICTION_WINDOW`], NET of the contracts this peer began hosting
+/// in the same window (#6632).
+///
+/// Without a cap, a drop in the resident-overhead budget is applied in one
+/// pass: v0.2.172 (#6527) dropped desktop budgets to their 64 MiB floor and
+/// the largest holders deleted 4k-30k hosted copies each within minutes of
+/// upgrading. Paced at 64 a minute, a 30k-contract drop takes about eight
+/// hours, long enough for the post-release hosting-capacity check to see it.
+///
+/// Net of admissions, because `evict_over_budget` also runs on every arrival
+/// (`host_contract`): an eviction-only cap would let a peer admitting more than
+/// 64 contracts a minute grow without bound while over budget. Offsetting
+/// admissions keeps steady-state churn unthrottled and paces only the backlog.
+///
+/// Evictions where the state-byte (disk) axis is also over budget are not
+/// capped, so disk use stays bounded, and neither is the
+/// [`MemoryPressure::Overflow`] valve.
+///
+/// Consequences to keep in view:
+/// - The hosted set shrinks by up to the cap NET per window whatever the
+///   arrival rate: each arrival is offset by one eviction on top of the base
+///   allowance. So a backlog of B excess contracts takes about
+///   `B / MAX_RESIDENT_NET_EVICTIONS_PER_WINDOW` windows (30k: about eight
+///   hours), and the peer stays over its resident budget for that long.
+/// - Windows are fixed, not sliding, so up to twice the cap can go in quick
+///   succession across a window boundary.
+/// - Resident growth from neighbour summaries (`interest_bytes`) has no
+///   matching admission, so shedding for it is paced too. That memory is
+///   bounded by the summary trim, not by this cap.
+///
+/// Interim safeguard, not retention policy: it paces a shed without judging
+/// whether the shed is warranted. Remove it when the resident-overhead proxy
+/// stops driving eviction (the hosting-retention redesign, #6636).
+pub(crate) const MAX_RESIDENT_NET_EVICTIONS_PER_WINDOW: u64 = 64;
+
+/// Window over which [`MAX_RESIDENT_NET_EVICTIONS_PER_WINDOW`] applies. Measured
+/// in elapsed time, never in passes: `evict_over_budget` runs on every arrival
+/// as well as on the periodic sweep, so a per-pass cap would not bound the rate.
+pub(crate) const RESIDENT_EVICTION_WINDOW: Duration = Duration::from_secs(60);
+
+/// Accounting for the current [`RESIDENT_EVICTION_WINDOW`] (#6632).
+#[derive(Clone, Copy, Debug)]
+struct ResidentEvictionWindow {
+    start: Instant,
+    /// Total hosting begins (all causes) when the window opened; admissions in
+    /// the window are the difference from the current total.
+    begins_at_start: u64,
+    /// Resident-only evictions taken in this window.
+    evicted: u64,
+    /// Whether this window has already logged that the cap paused eviction.
+    /// Arrivals keep re-entering the eviction pass while the peer is over
+    //
```

**File**: `crates/core/src/router.rs` (modified, +7/-0)
```diff
@@ -683,6 +683,11 @@ pub(crate) struct RouterSnapshotInfo {
     /// collector differences to get this axis's eviction rate; it may overlap
     /// with `hosting_budget_evictions_total`. `None` until the ring is built.
     ///
+    /// `hosting_resident_overhead_eviction_deferrals_total` is a monotonic count
+    /// of eviction passes the per-window rate cap stopped while the peer was
+    /// still over its resident-overhead budget (#6632). Zero in steady state;
+    /// climbing means a budget drop is being shed at the capped rate.
+    ///
     /// `hosting_resident_overhead_evicted_charged_bytes_total` is a monotonic
     /// sum of the bytes CHARGED to each contract this axis evicted, as of the
     /// sweep before its eviction (#5647). It is what the accounting stopped
@@ -713,6 +718,7 @@ pub(crate) struct RouterSnapshotInfo {
     pub hosting_resident_overhead_budget_bytes: Option<u64>,
     pub hosting_resident_overhead_bytes: Option<u64>,
     pub hosting_resident_overhead_evictions_total: Option<u64>,
+    pub hosting_resident_overhead_eviction_deferrals_total: Option<u64>,
     pub hosting_resident_overhead_evicted_charged_bytes_total: Option<u64>,
     pub interest_resident_bytes_total: Option<u64>,
     pub interest_summary_bound_trims_total: Option<u64>,
@@ -3662,6 +3668,7 @@ impl Router {
             hosting_resident_overhead_budget_bytes: None,
             hosting_resident_overhead_bytes: None,
             hosting_resident_overhead_evictions_total: None,
+            hosting_resident_overhead_eviction_deferrals_total: None,
             hosting_resident_overhead_evicted_charged_bytes_total: None,
             interest_resident_bytes_total: None,
             interest_summary_bound_trims_total: None,
```

**File**: `crates/core/src/tracing/telemetry.rs` (modified, +6/-0)
```diff
@@ -4284,6 +4284,10 @@ fn event_kind_to_json(kind: &EventKind) -> serde_json::Value {
                     "hosting_resident_overhead_evictions_total".to_string(),
                     serde_json::json!(snapshot.hosting_resident_overhead_evictions_total),
                 );
+                obj.insert(
+                    "hosting_resident_overhead_eviction_deferrals_total".to_string(),
+                    serde_json::json!(snapshot.hosting_resident_overhead_eviction_deferrals_total),
+                );
                 obj.insert(
                     "hosting_resident_overhead_evicted_charged_bytes_total".to_string(),
                     serde_json::json!(
@@ -5379,6 +5383,7 @@ mod tests {
         info.hosting_resident_overhead_budget_bytes = Some(277);
         info.hosting_resident_overhead_bytes = Some(281);
         info.hosting_resident_overhead_evictions_total = Some(293);
+        info.hosting_resident_overhead_eviction_deferrals_total = Some(337);
         info.hosting_resident_overhead_evicted_charged_bytes_total = Some(307);
         info.interest_resident_bytes_total = Some(311);
         info.interest_summary_bound_trims_total = Some(313);
@@ -5389,6 +5394,7 @@ mod tests {
             ("hosting_resident_overhead_budget_bytes", 277),
             ("hosting_resident_overhead_bytes", 281),
             ("hosting_resident_overhead_evictions_total", 293),
+            ("hosting_resident_overhead_eviction_deferrals_total", 337),
             ("hosting_resident_overhead_evicted_charged_bytes_total", 307),
             ("interest_resident_bytes_total", 311),
             ("interest_summary_bound_trims_total", 313),
```

**File**: `docs/design/hosting-eviction.md` (modified, +1/-0)
```diff
@@ -18,6 +18,7 @@ Over-budget eviction is a single demand-ordered decision: when a peer is over by
 - **Demand signal is subscriptions AND real GET/PUT reads.** Reads and PUTs are a permanent demand signal, not merely a recency tiebreak: a contract that is only ever GET-read or PUT and never subscribed (the River UI container and web/UI container contracts are the canonical case) is kept renewed in the update mesh and retained by its GET/PUT recency, and does not fall out of the network for lack of a subscription. Subscriptions outrank reads: while a contract has an active subscription its recency clock does not tick (it is held by the subscription tier), and the clock starts only at subscription TERMINATION, after which (and for never-subscribed read-only contracts) retention is by real GET/PUT recency. Only genuine client access (a real GET or PUT) resets recency; automatic subscription-renewal traffic does not.
 - **Subscriptions are not a pin.** A subscribed contract IS evicted when the peer is over budget and holds nothing that ranks lower; lower-ranked contracts are always evicted first. A locally-subscribed contract is evicted LAST (only in the extreme where every contract the peer holds carries a local subscription and it is still over budget does the least-recently-read local one go), but it is not absolutely pinned, so there is no OOM-stuck corner.
 - **No `min_ttl` cold-start floor.** A real GET or PUT resets recency, so a freshly-accessed contract is protected simply by being the most-recently-accessed, and a fresh PUT resets recency at PUT time without waiting for a first read. Op-scoped protection is recency-reset-at-op-start plus a backstop hard guard against a recency-reset contract being evicted before its op completes; it is not a hard op-scoped pin.
+- **Resident-only shedding is paced, not reordered (#6632; interim safeguard, to be removed when the resident-overhead proxy stops driving eviction, #6636).** When only the resident-overhead budget is exceeded (the state-byte budget is not), at most 64 contracts per 60-second window are shed, net of the contracts admitted in the same window, so a budget drop is applied over hours rather than in one pass and each arrival is still offset by one eviction. The victim order above is unchanged. State-byte (disk) evictions and the `Overflow` valve are not paced. `hosting_resident_overhead_eviction_deferrals_total` counts the passes the cap stopped while still over budget.
 - **Distance is not an eviction input.** Distance's causal pull on demand already flows through subscriber count via keyward routing gravity (counting both double-counts), and locality is delivered by routing, not by eviction. The proximity-prior read-demand estimator in `demand.rs` is retained for telemetry only, not as a ranking input.
 
 ## Budget (capability-relative)
```

---

### Incident Patch 3: `fcdc9788` (2026-12-05)
**Commit Message**: fix(client): fix Flatbuffers errors, delegate backoff, refusals, web cache (#6634)

**File**: `.claude/rules/code-style.md` (modified, +1/-1)
```diff
@@ -264,7 +264,7 @@ DO NOT hand-roll exponential backoff logic.
   → See also: ConnectionBackoff (ring/), PeerConnectionBackoff (ring/)
 
 TrackedBackoff<K> provides:
-  - Per-key failure counting with record_failure(key) / record_success(key)
+  - Per-key failure counting with record_failure(key) / record_success(key) / record_success_with_decay(key)
   - Automatic exponential delay: base * 2^failures, capped at max
   - LRU eviction when max_entries exceeded
   - remaining_backoff(key) → Option<Duration>
```

**File**: `crates/core/src/client_events.rs` (modified, +99/-17)
```diff
@@ -494,43 +494,44 @@ where
                     }
                 };
                 let cli_id = req.client_id;
+                let delegate_origin = delegate_origin_for_request(&req.request);
                 let res = process_open_request(req, op_manager.clone(), request_router.clone()).await;
                 results.push(async move {
-                    match res.await {
-                        Ok(Some(Either::Left(res))) => (cli_id, Ok(Some(res))),
+                    let outcome = match res.await {
+                        Ok(Some(Either::Left(res))) => Ok(Some(res)),
                         Ok(Some(Either::Right(mut cb))) => {
                             match cb.recv().await {
-                                Some(res) => (cli_id, Ok(Some(res))),
+                                Some(res) => Ok(Some(res)),
                                 None => {
                                     tracing::error!(
                                         client_id = %cli_id,
                                         "Node query callback channel closed before response"
                                     );
-                                    (cli_id, Err(ClientError::from(ErrorKind::ChannelClosed)))
+                                    Err(ClientError::from(ErrorKind::ChannelClosed))
                                 }
                             }
                         }
-                        Ok(None) => (cli_id, Ok(None)),
+                        Ok(None) => Ok(None),
                         Err(Error::Disconnected) => {
                             tracing::debug!(client_id = %cli_id, "Client disconnected");
-                            (cli_id, Err(ClientError::from(ErrorKind::Disconnect)))
+                            Err(ClientError::from(ErrorKind::Disconnect))
                         }
                         Err(Error::PeerNotJoined) => {
                             tracing::warn!(
                                 client_id = %cli_id,
                                 "Operation rejected: peer has not joined network yet - client should retry after join"
                             );
-                            (cli_id, Err(ErrorKind::PeerNotJoined.into()))
+                            Err(ErrorKind::PeerNotJoined.into())
                         }
                         Err(Error::EmptyRing) => {
                             tracing::warn!(
                                 client_id = %cli_id,
                                 "Operation rejected: no ring connections found - client should retry after connections are established"
                             );
-                            (cli_id, Err(ErrorKind::EmptyRing.into()))
+                            Err(ErrorKind::EmptyRing.into())
                         }
                         Err(err) => match typed_delegate_client_error(err) {
-                            Ok(typed) => (cli_id, Err(typed)),
+                            Ok(typed) => Err(typed),
                             Err(
                                 err @ (Error::Executor(_)
                                 | Error::Registration(_)
@@ -543,18 +544,19 @@ where
                                     error = %err,
                                     "Operation error (already logged at origin)"
                                 );
-                                (cli_id, Err(ErrorKind::OperationError { cause: format!("{err}").into() }.into()))
+                                Err(ErrorKind::OperationError { cause: format!("{err}").into() }.into())
                             }
                             Err(err) => {
                                 tracing::error!(
                                     client_id = %cli_id,
                                     error = %err,
                                     "Operation error"
                                 );
-                                (cli_id, Err(ErrorKind::OperationError { cause: format!("{err}").into() }.into()))
+                                Err(ErrorKind::OperationError { cause: format!("{err}").into() }.into())
                             }
                         },
-                    }
+                    };
+                    (cli_id, outcome, delegate_origin)
                 });
             },
             res = client_responses.recv(), if responses_open => {
@@ -584,7 +586,7 @@ where
                     unreachable!("results.next() should only return None if results is empty, which is guarded against");
                 };
                 match f_res {
-                    (cli_id, Ok(Some(res))) => {
+                    (cli_id, Ok(Some(res)), delegate_origin) => {
                         let res = match res {
                             QueryResult::Connections(conns) => {
                                 // Connected peers must have known addresses - use type-safe conversion
@@ -640,16 +642,19 @@ where
                                 "Sending client operation res
```

**File**: `crates/core/src/client_events/combinator.rs` (modified, +107/-9)
```diff
@@ -30,11 +30,13 @@ type HostIncomingMsg = Result<OpenRequest<'static>, ClientError>;
 type ClientEventsFut =
     BoxFuture<'static, (usize, Receiver<HostIncomingMsg>, Option<HostIncomingMsg>)>;
 
+type DelegateResponseOrigin = Option<([u8; 32], bool)>;
+
 /// This type allows combining different sources of events into one and interoperation between them.
 pub struct ClientEventsCombinator<const N: usize> {
     pending_futs: FuturesUnordered<ClientEventsFut>,
     /// receiving end of the different client applications from the node
-    clients: [Sender<(ClientId, HostResult)>; N],
+    clients: [Sender<(ClientId, HostResult, DelegateResponseOrigin)>; N],
     /// a map of the individual protocols, external, sending client events ids to an internal list of ids
     external_clients: [HashMap<ClientId, ClientId>; N],
     /// a map of the external id to which protocol it belongs (represented by the index in the array)
@@ -212,10 +214,19 @@ impl<const N: usize> super::ClientEventsProxy for ClientEventsCombinator<N> {
         &mut self,
         internal: ClientId,
         response: Result<HostResponse, ClientError>,
+    ) -> BoxFuture<'_, Result<(), ClientError>> {
+        self.send_with_delegate_origin(internal, response, None)
+    }
+
+    fn send_with_delegate_origin(
+        &mut self,
+        internal: ClientId,
+        response: Result<HostResponse, ClientError>,
+        delegate_origin: Option<([u8; 32], bool)>,
     ) -> BoxFuture<'_, Result<(), ClientError>> {
         async move {
             let Some((idx, external)) = self.internal_clients.get(&internal) else {
-                // Client disconnected between request and response — this is normal,
+                // Client disconnected between request and response - this is normal,
                 // not fatal. Log and silently drop the response.
                 tracing::debug!(
                     client_id = internal.0,
@@ -227,7 +238,7 @@ impl<const N: usize> super::ClientEventsProxy for ClientEventsCombinator<N> {
             let external = *external;
 
             if self.dead_clients[idx] {
-                // Client slot is already marked dead — drop the response silently.
+                // Client slot is already marked dead - drop the response silently.
                 tracing::debug!(
                     client_id = internal.0,
                     proxy_idx = idx,
@@ -238,20 +249,20 @@ impl<const N: usize> super::ClientEventsProxy for ClientEventsCombinator<N> {
 
             // Use try_send so the host event loop never blocks on sending to a slow client.
             // This prevents the channel(1) deadlock from #2915 while keeping memory bounded.
-            if let Err(e) = self.clients[idx].try_send((external, response)) {
+            if let Err(e) = self.clients[idx].try_send((external, response, delegate_origin)) {
                 if matches!(e, tokio::sync::mpsc::error::TrySendError::Full(_)) {
                     tracing::warn!(
                         client_id = internal.0,
                         capacity = CHANNEL_CAPACITY,
-                        "Response channel full — client not consuming fast enough, dropping response"
+                        "Response channel full - client not consuming fast enough, dropping response"
                     );
                 } else {
                     tracing::debug!(
                         client_id = internal.0,
                         "Client channel closed, dropping response"
                     );
                 }
-                // Don't propagate as error — a slow/dead client should not crash the node.
+                // Don't propagate as error - a slow/dead client should not crash the node.
             }
             Ok(())
         }
@@ -271,7 +282,7 @@ impl<const N: usize> super::ClientEventsProxy for ClientEventsCombinator<N> {
 /// so it always makes progress draining this channel. No circular wait = no deadlock.
 async fn client_fn(
     mut client: BoxedClient,
-    mut rx: Receiver<(ClientId, HostResult)>,
+    mut rx: Receiver<(ClientId, HostResult, DelegateResponseOrigin)>,
     tx_host: Sender<Result<OpenRequest<'static>, ClientError>>,
 ) {
     let mut consecutive_errors: usize = 0;
@@ -283,8 +294,12 @@ async fn client_fn(
             // Ensures responses are sent to client before handling disconnect
             msg = rx.recv() => {
                 match msg {
-                    Some((client_id, response)) => {
-                        if client.send(client_id, response).await.is_err() {
+                    Some((client_id, response, delegate_origin)) => {
+                        if client
+                            .send_with_delegate_origin(client_id, response, delegate_origin)
+                            .await
+                            .is_err()
+                        {
                             break;
                         }
                     }
@@ -925,4 +940,87 @@ mod test {
         .expect("rec
```

**File**: `crates/core/src/client_events/proxy.rs` (modified, +14/-0)
```diff
@@ -17,6 +17,20 @@ pub trait ClientEventsProxy {
         response: Result<HostResponse, ClientError>,
     ) -> BoxFuture<'_, Result<(), ClientError>>;
 
+    /// Sends a response from the host to the client application, along with
+    /// optional originating delegate metadata `(delegate_key_bytes, is_register)`
+    /// when the response answers a `ClientRequest::DelegateOp`.
+    ///
+    /// Defaults to ignoring the metadata and forwarding to [`Self::send`].
+    fn send_with_delegate_origin(
+        &mut self,
+        id: ClientId,
+        response: Result<HostResponse, ClientError>,
+        _delegate_origin: Option<([u8; 32], bool)>,
+    ) -> BoxFuture<'_, Result<(), ClientError>> {
+        self.send(id, response)
+    }
+
     /// Wire this proxy's HTTP layer to the live node, so HTTP-only operations
     /// that must reach the executor (the hosted-mode export endpoint, P3-live of
     /// #4381) can route through the node's `OpManager`. Called ONCE at node
```

**File**: `crates/core/src/client_events/websocket.rs` (modified, +1080/-113)
```diff
@@ -180,27 +180,38 @@ use super::WEBSOCKET_MAX_MESSAGE_SIZE;
 /// Tracking approach:
 /// - On outgoing requests: checks for existing backoff and rejects immediately
 ///   if in backoff (returns the remaining duration so the caller can send an
-///   error response without forwarding to the node or blocking the event loop)
-/// - On incoming responses: extracts the delegate key directly from the error
-///   or success response to record backoff state (no correlation needed)
+///   error response without forwarding to the node or blocking the event loop),
+///   deduplicating the rejection WARN to once per active backoff window.
+/// - On incoming responses: extracts the delegate key from typed DelegateError
+///   variants or from the originating `delegate_origin` metadata carried on
+///   `HostCallbackResult::Result` for flattened errors, and records successes
+///   from both `listeners.next()` (`ApplicationMessages`) and
+///   `process_host_response`.
 ///
-/// Two lanes (#5727). Registration failures (`RegisterError`) back off
-/// registrations; every other delegate error backs off the other delegate
-/// operations. Since #5727 a network-mode node answers a request to an
-/// unregistered delegate with `DelegateError::Missing`, which arms the
-/// operations lane for that key. The registration that fixes it must not be
-/// refused by that, while a registration that itself keeps failing must still
-/// be throttled.
+/// Two lanes (#5727). Registration failures (`RegisterError` or any failure on
+/// a `RegisterDelegate` request) back off registrations; every other delegate
+/// error backs off the other delegate operations. Since #5727 a network-mode
+/// node answers a request to an unregistered delegate with
+/// `DelegateError::Missing`, which arms the operations lane for that key. The
+/// registration that fixes it must not be refused by that, while a registration
+/// that itself keeps failing must still be throttled.
 struct DelegateRateLimiter {
-    /// Operations lane: armed by `Missing`, `MissingSecret`, and so on.
+    /// Operations lane: armed by `Missing`, `MissingSecret`, and any
+    /// non-registration delegate failure.
     backoff: TrackedBackoff<[u8; 32]>,
-    /// Registration lane: armed only by `RegisterError`.
+    /// Registration lane: armed by `RegisterError` and any failed
+    /// `RegisterDelegate` request.
     register_backoff: TrackedBackoff<[u8; 32]>,
+    /// Tracks `(lane, key)` pairs that have already emitted a `WARN` log during
+    /// the current active backoff window so repeated in-window rejections log
+    /// at `DEBUG`. Cleared on each new failure window, on success, and on
+    /// expiry cleanup.
+    warned_in_window: std::collections::HashSet<(BackoffLane, [u8; 32])>,
 }
 
 /// Which [`DelegateRateLimiter`] lane a request is checked against, or an error
 /// is recorded into.
-#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+#[derive(Clone, Copy, Debug, PartialEq, Eq, Hash)]
 enum BackoffLane {
     Registration,
     Operations,
@@ -233,14 +244,28 @@ impl DelegateRateLimiter {
     fn new() -> Self {
         let config = ExponentialBackoff::new(
             Duration::from_millis(100), // base: 100ms after first failure
-            Duration::from_secs(5),     // max: 5s cap
+            Duration::from_secs(30),    // max: 30s cap
         );
         Self {
             backoff: TrackedBackoff::new(config.clone(), 64),
             register_backoff: TrackedBackoff::new(config, 64),
+            warned_in_window: std::collections::HashSet::new(),
         }
     }
 
+    /// Opportunistically evict idle entries whose backoff and grace period have
+    /// elapsed, and drop stale in-window warning markers.
+    fn cleanup_expired(&mut self) {
+        self.backoff.cleanup_after_retry_grace();
+        self.register_backoff.cleanup_after_retry_grace();
+        let backoff = &self.backoff;
+        let register_backoff = &self.register_backoff;
+        self.warned_in_window.retain(|(lane, key)| match lane {
+            BackoffLane::Operations => backoff.is_in_backoff(key),
+            BackoffLane::Registration => register_backoff.is_in_backoff(key),
+        });
+    }
+
     /// Check if a delegate key is currently in backoff on `lane`.
     /// Returns the remaining backoff duration, or `None` if the request can proceed.
     fn check_backoff_in(&self, delegate_key: &[u8], lane: BackoffLane) -> Option<Duration> {
@@ -251,13 +276,55 @@ impl DelegateRateLimiter {
         }
     }
 
+    /// Returns `true` on the first rejection in the current active backoff
+    /// window for `(delegate_key, lane)` so callers emit `WARN` once per
+    /// window and `DEBUG` on subsequent in-window rejections.
+    fn should_warn_backoff_rejection(&mut self, delegate_key: &[u8], lane: BackoffLane) -> bool {
+        let Some(key) = to_key_array(delegate_key) else {
+            return true;
+        };
+        if self.warned_in_window.len() >= 128 {
+          
```

**File**: `crates/core/src/contract.rs` (modified, +42/-30)
```diff
@@ -6612,17 +6612,12 @@ async fn dispatch_delegate_request<CH, P>(
                 );
             }
             delegate_park::QueueOutcome::Rejected(pending) => {
-                // A REFUSAL, and it must not render as a successful empty run.
-                //
-                // `DelegateResponse(Vec::new())` is what a delegate that ran and
-                // said nothing returns, so answering with it would report
-                // success for work `process()` never performed, and log as
-                // executed. Drop the responder instead — the client's oneshot
-                // closes and it surfaces an error, the same shape the fair
-                // queue's own rejection path produces. (code-style.md: "a
-                // refusal that is not counted renders as a clean zero".)
+                // A refusal must not render as a successful empty run, nor as a
+                // generic dropped-responder `NoEvHandlerResponse`. Return a
+                // typed `DelegateResponse(Err(...))` so the client receives an
+                // actionable error without triggering `ContractError` ERROR logs.
                 let delegate_park::PendingRun::Client { id, .. } = *pending else {
-                    // A notification never reaches this arm — `queue_pending`
+                    // A notification never reaches this arm: `queue_pending`
                     // only returns `Rejected` for what it was handed, and the
                     // notification path handles its own rejection.
                     tracing::error!(
@@ -6634,10 +6629,17 @@ async fn dispatch_delegate_request<CH, P>(
                 tracing::warn!(
                     delegate_key = %delegate_key,
                     "Refused a delegate request: the delegate is parked and its \
-                     pending queue is full. Dropping the responder so the client \
-                     sees an error rather than a successful empty response (#5544)"
+                     pending queue is full; returning typed refusal error (#5544)"
                 );
-                contract_handler.channel().drop_waiting_response(id);
+                send_delegate_response(
+                    contract_handler,
+                    id,
+                    &delegate_key,
+                    Err(ExecutorError::other(anyhow::anyhow!(
+                        "delegate parked pending queue full"
+                    ))),
+                )
+                .await;
             }
         }
         return;
@@ -8160,6 +8162,8 @@ pub(crate) enum ContractError {
     IOError(#[from] std::io::Error),
     #[error("no response received from handler")]
     NoEvHandlerResponse,
+    #[error("timed out waiting for handler response after {0:?}")]
+    HandlerTimeout(std::time::Duration),
     #[error("fatal executor error for contract {key}: {error}")]
     FatalExecutorError {
         key: ContractKey,
@@ -16385,18 +16389,20 @@ mod hol_4391_tests {
         handle.abort();
     }
 
-    /// B5: the request refused because the pending queue is full must surface an
-    /// ERROR, not a successful empty response.
+    /// B5: the request refused because the pending queue is full must surface a
+    /// typed `DelegateResponse(Err(...))`, not a successful empty response or
+    /// `NoEvHandlerResponse`.
     ///
-    /// `DelegateResponse(Vec::new())` is exactly what a delegate that ran and
-    /// said nothing returns, so answering a refusal with it reports success for
-    /// work `process()` never performed — the repo's "a refusal that is not
-    /// counted renders as a clean zero" pattern. Dropping the responder makes
-    /// the client's channel close, which surfaces as an error.
+    /// `DelegateResponse(Ok(Vec::new()))` is what a delegate that ran and said
+    /// nothing returns, so answering a refusal with it reports success for work
+    /// `process()` never performed. Answering with `DelegateResponse(Err(...))`
+    /// surfaces an error to the client without dropping the responder into
+    /// `ContractError::NoEvHandlerResponse`.
     ///
-    /// FALSIFY by restoring `send_delegate_response(.., Vec::new())` in
-    /// `dispatch_delegate_request`'s `Rejected` arm: the ninth request then
-    /// returns Ok and this fails.
+    /// FALSIFY by restoring `send_delegate_response(.., Ok(Vec::new()))` or
+    /// `drop_waiting_response(id)` in `dispatch_delegate_request`'s `Rejected`
+    /// arm: the over-cap request returns `Ok(DelegateResponse(Ok(_)))` or
+    /// `Err(NoEvHandlerResponse)` and this fails.
     #[tokio::test]
     async fn a_request_refused_behind_a_full_pending_queue_errors_not_succeeds() {
         let _guard = TEST_GUARD.lock().await;
@@ -16436,19 +16442,25 @@ mod hol_4391_tests {
             tokio::time::sleep(Duration::from_millis(20)).await;
         }
 
-        // One more than the cap: must be REFUSED with an error.
+        // One more than the cap: must be REFUSED with a typed DelegateResponse(
```

**File**: `crates/core/src/contract/handler.rs` (modified, +121/-41)
```diff
@@ -735,6 +735,12 @@ impl Stream for ContractHandlerChannel<WaitingResolution> {
     }
 }
 
+enum DelegateLaneOffer {
+    Enqueued,
+    FallbackToLoop(Box<InternalCHEvent>),
+    Refused(Box<ContractHandlerEvent>),
+}
+
 impl ContractHandlerChannel<SenderHalve> {
     // TODO: the timeout should be derived from whatever is the worst
     // case we are willing to accept for waiting out for an event;
@@ -786,40 +792,53 @@ impl ContractHandlerChannel<SenderHalve> {
         };
         // Client delegate requests go to the delegate lane when one is
         // running, so they do not wait behind contract WASM on the loop.
-        if let Some(internal) = self.offer_to_delegate_lane(internal) {
-            match self.end.event_sender.try_send(internal).map_err(|err| *err) {
-                Ok(()) => {}
-                // A full lane refuses at once, with the response the fair
-                // queue gives a refused event (ANT-2026-K0YQ8CG4), so every
-                // caller handles it on the path it already has.
-                Err(mpsc::error::TrySendError::Full(refused)) => {
-                    record_lane_refusal(Lane::of(&refused.ev, refused.priority), &refused.ev);
-                    return super::queue_full_response_for(&refused.ev)
-                        .ok_or(ContractError::NoEvHandlerResponse);
-                }
-                Err(mpsc::error::TrySendError::Closed(refused)) => {
-                    return Err(ContractError::ChannelDropped(Box::new(refused.ev)));
+        match self.offer_to_delegate_lane(internal) {
+            DelegateLaneOffer::Enqueued => {}
+            DelegateLaneOffer::Refused(response) => return Ok(*response),
+            DelegateLaneOffer::FallbackToLoop(internal) => {
+                match self
+                    .end
+                    .event_sender
+                    .try_send(*internal)
+                    .map_err(|err| *err)
+                {
+                    Ok(()) => {}
+                    // A full lane refuses at once, with the response the fair
+                    // queue gives a refused event (ANT-2026-K0YQ8CG4), so every
+                    // caller handles it on the path it already has.
+                    Err(mpsc::error::TrySendError::Full(refused)) => {
+                        record_lane_refusal(Lane::of(&refused.ev, refused.priority), &refused.ev);
+                        return super::queue_full_response_for(&refused.ev)
+                            .ok_or(ContractError::NoEvHandlerResponse);
+                    }
+                    Err(mpsc::error::TrySendError::Closed(refused)) => {
+                        return Err(ContractError::ChannelDropped(Box::new(refused.ev)));
+                    }
                 }
             }
         }
         match tokio::time::timeout(timeout, result_receiver).await {
             Ok(Ok((_, res))) => Ok(res),
-            Ok(Err(_)) | Err(_) => Err(ContractError::NoEvHandlerResponse),
+            Ok(Err(_)) => Err(ContractError::NoEvHandlerResponse),
+            Err(_) => Err(ContractError::HandlerTimeout(timeout)),
         }
     }
 
-    /// Hand a `DelegateRequest` to the delegate lane. Returns the event back
-    /// when it is not a delegate request, when no lane is installed, or when
-    /// the lane has exited, so the caller sends it to the loop as before.
+    /// Hand a `DelegateRequest` to the delegate lane.
     ///
-    /// A FULL lane refuses the request: the responder is dropped, so the
-    /// client sees an error at once, the same shape the fair queue's own
-    /// refusal produces. Falling back to the loop instead would let a later
-    /// request for the same delegate overtake it on the lane.
-    fn offer_to_delegate_lane(&self, internal: InternalCHEvent) -> Option<InternalCHEvent> {
+    /// Returns [`DelegateLaneOffer::FallbackToLoop`] when the event is not a
+    /// delegate request, when no lane is installed, or when the lane has
+    /// exited, so the caller sends it to the loop as before.
+    ///
+    /// A FULL lane (or one at `LOCAL_INTAKE_RESERVE` for non-local clients)
+    /// returns [`DelegateLaneOffer::Refused`] carrying a typed
+    /// `DelegateResponse(Err(...))` rather than dropping the responder into
+    /// `ContractError::NoEvHandlerResponse`. Falling back to the loop instead
+    /// would let a later request for the same delegate overtake it on the lane.
+    fn offer_to_delegate_lane(&self, internal: InternalCHEvent) -> DelegateLaneOffer {
         use super::delegate_lane::LaneRequest;
         let Some(lane) = self.end.delegate_lane.get() else {
-            return Some(internal);
+            return DelegateLaneOffer::FallbackToLoop(Box::new(internal));
         };
         let InternalCHEvent {
             ev,
@@ -835,12 +854,12 @@ impl ContractHandlerChannel<SenderHalve> {
             lane_ticket: _,
         } = ev
         else {
-            return Some(InternalCHEvent {
+            return DelegateLaneOf
```

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +69/-1)
```diff
@@ -2208,7 +2208,10 @@ impl OpManager {
                 );
                 LocalCodeLookup::Miss
             }
-            Err(crate::contract::ContractError::NoEvHandlerResponse) => LocalCodeLookup::Overloaded,
+            Err(
+                crate::contract::ContractError::NoEvHandlerResponse
+                | crate::contract::ContractError::HandlerTimeout(_),
+            ) => LocalCodeLookup::Overloaded,
             Err(error) => {
                 tracing::debug!(
                     code_hash = %code_hash,
@@ -7276,6 +7279,71 @@ mod tests {
         ));
     }
 
+    /// When `FetchCodeByHash` hits `ContractError::HandlerTimeout`,
+    /// `lookup_local_code` returns `LocalCodeLookup::Overloaded` rather than
+    /// misclassifying the timeout as `Miss`.
+    #[tokio::test(flavor = "current_thread", start_paused = true)]
+    async fn lookup_local_code_maps_handler_timeout_to_overloaded() {
+        let config_args = crate::config::ConfigArgs {
+            id: Some("lookup-local-code-handler-timeout".to_string()),
+            mode: Some(crate::contract::OperationMode::Local),
+            ..Default::default()
+        };
+        let node_config = crate::node::NodeConfig::new(config_args.build().await.expect("Config"))
+            .await
+            .expect("NodeConfig");
+        let (_notification_rx, notification_tx) = crate::node::event_loop_notification_channel();
+        let (ops_ch_channel, mut ch_channel, _wait_for_event) =
+            crate::contract::contract_handler_channel();
+        tokio::spawn(async move {
+            while ch_channel.recv_from_sender().await.is_ok() {
+                // Intentionally keep waiting_responses open until timeout.
+            }
+        });
+        let connection_manager = crate::ring::ConnectionManager::new(&node_config);
+        let (result_router_tx, _result_router_rx) = mpsc::channel(16);
+        let task_monitor = crate::node::background_task_monitor::BackgroundTaskMonitor::new();
+        let op_manager = OpManager::new(
+            notification_tx,
+            ops_ch_channel,
+            &node_config,
+            crate::tracing::DynamicRegister::new(vec![]),
+            connection_manager,
+            result_router_tx,
+            &task_monitor,
+        )
+        .expect("OpManager::new");
+
+        let code_hash = CodeHash::new([0xEF; 32]);
+        let start = tokio::time::Instant::now();
+        let res = op_manager
+            .lookup_local_code(code_hash, crate::contract::Priority::NetworkRelay)
+            .await;
+        let elapsed = start.elapsed();
+        assert!(
+            elapsed >= RELAY_HANDLER_TIMEOUT,
+            "relay FetchCodeByHash must hit HandlerTimeout, elapsed {elapsed:?}"
+        );
+        assert!(
+            matches!(res, LocalCodeLookup::Overloaded),
+            "HandlerTimeout on FetchCodeByHash must return Overloaded, got {res:?}"
+        );
+
+        let client_start = tokio::time::Instant::now();
+        let client_res = op_manager
+            .lookup_local_code(code_hash, crate::contract::Priority::ClientLocal)
+            .await;
+        let client_elapsed = client_start.elapsed();
+        assert!(
+            client_elapsed >= RELAY_HANDLER_TIMEOUT,
+            "client FetchCodeByHash must hit HandlerTimeout, elapsed {client_elapsed:?}"
+        );
+        assert!(
+            matches!(client_res, LocalCodeLookup::Overloaded),
+            "ClientLocal HandlerTimeout on FetchCodeByHash must return Overloaded, got {client_res:?}"
+        );
+    }
+
     #[tokio::test]
     async fn outbound_target_peer_register_peek_unregister_and_completed() {
         let config_args = crate::config::ConfigArgs {
```

#### Recent Merged Pull Requests:
- **PR #6635** (2026-12-05): fix(hosting): rate-limit resident-overhead evictions (@sanity)
- **PR #6634** (2026-12-05): fix(client): fix Flatbuffers errors, delegate backoff, refusals, web cache (@sanity)
- **PR #6633** (2026-12-05): fix(core): curb update resync loops, fail-fast orphan waits, fix tracing (@sanity)
- **PR #6631** (2026-12-05): fix(hosting): size the desktop hosting budget from host RAM, not the desktop cap (@sanity)
- **PR #6630** (2026-12-05): ci: remove the unused @claude workflow (@sanity)
- **PR #6627** (2026-12-05): fix: retry a PUT whose payload stream the transport gave up, instead of a false local success (@sanity)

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

## X. core): curb update resync loops, fail-fast orphan waits, fix tracing

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `37912044`: core): curb update resync loops, fail-fast orphan waits, fix tracing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    side ended it) and peer-caused claim failures (`Timeout`, `Refused`,
    `Disconnected`) blame the hop; a claim waiter dropped on this node
    (`WaiterCancelled`) or already claimed (`AlreadyClaimed`) does not. Exception on GET relays (#5829): GET relays bound
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    side ended it) and a claim timeout blame the hop; a claim waiter dropped
    on this node does not. Exception on GET relays (#5829): GET relays bound
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `37912044` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

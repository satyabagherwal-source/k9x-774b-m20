# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T16:13:05.924Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T16:13:05.924Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `f4091e29`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T16:12:53.563Z  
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
> **Harvest Timestamp**: 2027-01-02T16:12:53.557Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3410 stars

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
use std::time::{Duration, Instant};

use super::common::create_peer_pair_with_virtual_time;

/// Benchmark connection establishment between two mock peers.
///
/// This measures the full handshake: key exchange, encryption setup, etc.
/// Reports wall-clock time: nothing advances the peers' VirtualTime here, so it
/// would read zero, and Criterion drops a benchmark with a zero sample.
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
                let mut total_time = Duration::ZERO;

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

                    let start = Instant::now();

                    // Establish connection from both sides
                    let (conn_a_inner, conn_b_inner) = futures::join!(
                        peer_a.connect(peer_b_pub, peer_b_addr),
                        peer_b.connect(peer_a_pub, peer_a_addr),
                    );
                    let (conn_a, conn_b) = futures::join!(conn_a_inner, conn_b_inner);

                    total_time += start.elapsed();

                    // Connection established - drop the connections
                    drop(conn_a.ok());
                    drop(conn_b.ok());
                }

                total_time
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
/// FREENET_CONGESTION_ALGO=bbr cargo bench --bench transport_ci --features bench
///
/// # Run benchmarks with production default
/// cargo bench --bench transport_ci --features bench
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
        create_mock_peer(PacketDro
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
- **Issue #7156** (2027-01-02): **fix(subscribe): register the requester when a relayed body arrives late**
  *Symptoms*: ## Problem  When a node forwards a SUBSCRIBE, it relays the `Subscribed` answer and then waits up to 2 s for the contract's body before it records the requester. If the body took longer, it recorded nothing: no downstream subscriber and no lease of its own. The GET still stored the body later, but with no subscriber the contract could soon be evicted, and the relay then had no updates to pass on until the requester renewed.  On one gateway running 1.0.3, the body took more than 2 s in 1,400 of 13,450 forwarded subscribes (10.4%), mostly for large contracts. In the part of those logs still on disk, 152 of 377 such contracts (40%) were evicted before the requester asked again (or within 480 s if it never did), against 645 of 5,130 (13%) when the body came in time. This does not count updates actually missed, because a requester may also get them from another host.  ## Solution  - On the forwarded path only, a small task (`register_when_body_arrives`) keeps waiting for the body. It stops when the body is stored, when the GET ends, or after 60 s. It shares the request's relay driver permit, so the work stays counted against its source. - When the body arrives, the task takes a new eviction hold, then admits, registers and announces in the same order as the fast path. A fetch that fails still registers nothing. - Only the peer that subscribed is registered. If it has left, or another peer now has its address, nothing is registered. - If the peer that answered `Subscribed` has gone

- **Issue #7155** (2027-01-02): **perf: cut four per-packet and per-contract CPU wastes on gateways**
  *Symptoms*: ## Problem  A 300 s profile of a busy gateway showed four pieces of avoidable work that together took about 7 to 8% of its CPU:  1. `is_subscription_root` cloned the whole connection map for every hosted contract. 2. Comparing two `TransportPublicKey`s did Curve25519 field arithmetic, inside linear scans over peers. 3. The per-peer metrics table held 256 peers. Above that, each packet from an untracked peer scanned the whole table to evict one entry. This also made the dashboard's per-peer byte counts unreliable. 4. Gathering CONNECT candidates cloned keys it did not need.  ## Solution  1. `is_subscription_root` scans the live connection map under its read lock. 2. Key equality, hash and order all use one reduced 32-byte encoding. Equality and hash still match x25519-dalek. Order now agrees with them for keys that have a second encoding, which it did not before; the order of normal keys is unchanged. 3. The table holds 4096 peers and evicts 64 at a time, with one eviction running at once. Overflows are counted and logged. The list of recently closed peers stays at 256. 4. Gathering candidates allocates and clones less. Candidate order and random draws are unchanged, so seeded simulations are not affected.  **Trade-off:** the per-peer metrics table can use more memory on a node with many peers, because it holds up to 16 times as many entries.  ## Testing  - New unit tests cover key equality, hash and order against x25519-dalek at every boundary encoding, batch eviction (includ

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

### Incident Patch 1: `9ca1f852` (2027-01-02)
**Commit Message**: fix(client): free the subscription slots of a failed subscribe (#7134)

**File**: `.claude/rules/ring.md` (modified, +9/-0)
```diff
@@ -800,6 +800,15 @@ Concrete cases in this crate:
   `teardown_evicted_in_use_contract`, which clears the hold with the clients).
   The take records the hold even when `add_local_client` returns false (the
   node was already interested): the refcount was still counted.
+- A client request registers its listener before it runs, and holds a
+  `ClientSubscribeAttempt` (`client_events/subscribe_attempt.rs`) until its
+  outcome is known. Settle it before publishing the result; dropping it counts
+  as a failure. The last failed attempt removes the subscription and frees its
+  slots, unless a request has established it. A new path that registers a
+  client's listener must settle its attempt, or the subscription is removed.
+  A Subscribe whose upstream search fails on a node that hosts the contract is
+  a success (`subscribe_to_hosted_copy`): the node may be the only host or the
+  closest to the key, and renewal picks up the upstream from the client's entry.
 
 Audit grep when adding a new method that touches multiple DashMaps:
 - Identify the primary map whose presence is the source of truth for
```

**File**: `crates/core/src/client_events.rs` (modified, +740/-196)
```diff
@@ -12,6 +12,7 @@ mod integration_verification;
 pub(crate) mod proxy;
 pub(crate) mod result_router;
 pub(crate) mod session_actor;
+pub(crate) mod subscribe_attempt;
 pub(crate) mod test;
 #[cfg(test)]
 mod test_correlation;
@@ -60,6 +61,7 @@ use futures::{FutureExt, StreamExt, future::BoxFuture};
 use std::convert::Infallible;
 use tracing::Instrument;
 
+use self::subscribe_attempt::ClientSubscribeAttempt;
 use crate::contract::{ClientResponsesReceiver, ContractHandlerEvent};
 use crate::message::{NodeEvent, QueryResult};
 use crate::node::OpManager;
@@ -79,7 +81,8 @@ static STARTED_WITH_SUBSCRIBE: std::sync::Mutex<Vec<(ClientId, bool)>> =
 
 /// Per-(client, contract) locks serialising a client's subscription
 /// registration (listener, then ring entry) against its `Unsubscribe`
-/// (listener, then ring entry) for the same contract (#6685). The Subscribe
+/// (listener, then ring entry) for the same contract (#6685), and against the
+/// removal that follows a failed request (`subscribe_attempt`). The Subscribe
 /// arm holds it to the end of the arm, which also covers starting the op;
 /// GET and PUT hold it only across the registration.
 ///
@@ -128,17 +131,18 @@ async fn lock_subscription_change(
 
 /// Helper function to register a subscription listener for GET/PUT operations with auto-subscribe.
 ///
-/// Returns `Ok(false)` when the client's `Disconnect` was handled before or
+/// Returns `Ok(None)` when the client's `Disconnect` was handled before or
 /// during the registration: nothing stays registered, and the caller must not
-/// start a subscription for it.
+/// start a subscription for it. Otherwise the caller settles the returned
+/// attempt with the request's outcome.
 async fn register_subscription_listener(
     op_manager: &Arc<OpManager>,
     instance_id: ContractInstanceId,
     client_id: ClientId,
     subscription_listener: mpsc::Sender<HostNotification>,
     user: Option<crate::wasm_runtime::UserId>,
     operation_type: &str,
-) -> Result<bool, Error> {
+) -> Result<Option<ClientSubscribeAttempt>, Error> {
     // The client's `Disconnect` may already have been handled: requests run as
     // independent tasks, so one can still be in flight after it. Nothing would
     // ever clean up a subscription registered now (ANT-2026-VCHSBVO6).
@@ -149,7 +153,7 @@ async fn register_subscription_listener(
             operation = operation_type,
             "Client already disconnected, not registering subscription listener"
         );
-        return Ok(false);
+        return Ok(None);
     }
     tracing::debug!(
         client_id = %client_id,
@@ -191,13 +195,22 @@ async fn register_subscription_listener(
             let result = op_manager
                 .ring
                 .add_client_subscription(&instance_id, client_id);
+            let attempt = ClientSubscribeAttempt::new(
+                op_manager.clone(),
+                instance_id,
+                client_id,
+                result.attempt,
+            );
             // Emit telemetry if this was the first client (hosting started)
             if result.is_first_client {
                 if let Some(event) = NetEventLog::hosting_started(&op_manager.ring, instance_id) {
                     op_manager.ring.register_events(Either::Left(event)).await;
                 }
             }
-            Ok(!sweep_if_client_disconnected(op_manager, client_id).await)
+            if sweep_if_client_disconnected(op_manager, client_id).await {
+                return Ok(None);
+            }
+            Ok(Some(attempt))
         }
         // #4681: registration was rejected (e.g. subscriber-limit reached).
         // Forward the underlying RequestError so the client sees the real
@@ -226,6 +239,7 @@ async fn register_subscription_listener(
                 phase = "registration_failed",
                 "Subscriber listener registration failed"
             );
+            discard_unconfirmed_listener(op_manager, instance_id, client_id);
             Err(Error::Op(OpError::UnexpectedOpState))
         }
     }
@@ -337,6 +351,92 @@ async fn release_client_subscription(
     lost_interest
 }
 
+/// Remove one client's subscription to one contract, which frees its slots:
+/// what a disconnect does, for one contract. Returns whether there was one, or
+/// why it could not be removed.
+///
+/// The caller holds the client's subscription-change lock, so neither step
+/// interleaves with a registration's.
+async fn remove_client_subscription(
+    op_manager: &Arc<OpManager>,
+    contract: ContractInstanceId,
+    client_id: ClientId,
+) -> Result<bool, String> {
+    // 1. Drop the notification channel and free the per-client slot.
+    let listener_removed = match op_manager
+        .notify_contract_handler_prioritized(
+            ContractHandlerEvent::UnregisterSubscriberListener {
+                key: contract,
+                client_id,
+            },
+            crate::contract::Priority::ClientLocal,
```

**File**: `crates/core/src/client_events/subscribe_attempt.rs` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+//! A client request's claim on the subscription it registered.
+//!
+//! A Subscribe, or a GET or PUT with `subscribe: true`, registers its client's
+//! listener before it runs, so that no update is missed. The registration takes
+//! one of the client's and one of the contract's subscription slots. If the
+//! request then fails, its client is told so and holds no subscription, so the
+//! slots must be given back then, not when the client disconnects.
+
+use std::sync::Arc;
+use std::time::Duration;
+
+use freenet_stdlib::prelude::ContractInstanceId;
+
+use super::{ClientId, lock_subscription_change, remove_client_subscription};
+use crate::config::GlobalExecutor;
+use crate::node::OpManager;
+use crate::ring::SubscribeAttemptId;
+
+/// How long a failed request waits for its slots to be given back before its
+/// client is told, so that a client at its limit can retry at once. Normally
+/// this takes one short contract-handler event. A busy handler must not hold up
+/// the error, and the removal goes on without the request.
+const REMOVAL_WAIT: Duration = Duration::from_secs(5);
+
+/// Held by a request from registration until its outcome is known, then given
+/// to [`Self::settle`]. Dropping it unsettled (the request could not be
+/// started, or its driver panicked) counts as a failure.
+///
+/// A failure removes the subscription only if no other request of the client has
+/// established it and none is still trying: a failed repeat of a Subscribe that
+/// worked leaves it in place.
+#[must_use = "dropping an attempt removes the subscription it registered"]
+pub(crate) struct ClientSubscribeAttempt {
+    op_manager: Arc<OpManager>,
+    contract: ContractInstanceId,
+    client_id: ClientId,
+    /// `None` once settled, or if the client was already subscribed.
+    id: Option<SubscribeAttemptId>,
+}
+
+impl ClientSubscribeAttempt {
+    pub(crate) fn new(
+        op_manager: Arc<OpManager>,
+        contract: ContractInstanceId,
+        client_id: ClientId,
+        id: Option<SubscribeAttemptId>,
+    ) -> Self {
+        Self {
+            op_manager,
+            contract,
+            client_id,
+            id,
+        }
+    }
+
+    /// Record the request's outcome. Call it before publishing the result.
+    ///
+    /// Must not be awaited while holding the client's subscription-change lock
+    /// for the contract: the removal takes it.
+    pub(crate) async fn settle(mut self, succeeded: bool) {
+        if succeeded {
+            if let Some(id) = self.id.take() {
+                self.op_manager.ring.establish_client_subscription(
+                    &self.contract,
+                    self.client_id,
+                    id,
+                );
+            }
+        } else if let Some(removal) = self.spawn_removal() {
+            if tokio::time::timeout(REMOVAL_WAIT, removal).await.is_err() {
+                tracing::debug!(
+                    client_id = %self.client_id,
+                    contract = %self.contract,
+                    "Still removing a failed request's subscription; answering the client first"
+                );
+            }
+        }
+    }
+
+    /// Runs as its own task so that it completes even if the request is
+    /// cancelled, and so that `Drop` can start it.
+    fn spawn_removal(&mut self) -> Option<tokio::task::JoinHandle<()>> {
+        let id = self.id.take()?;
+        let op_manager = self.op_manager.clone();
+        let (contract, client_id) = (self.contract, self.client_id);
+        Some(GlobalExecutor::spawn(async move {
+            let _subscription_change = lock_subscription_change(client_id, contract).await;
+            if !op_manager
+                .ring
+                .abandon_subscribe_attempt(&contract, client_id, id)
+            {
+                return;
+            }
+            match remove_client_subscription(&op_manager, contract, client_id).await {
+                Ok(_) => tracing::debug!(
+                    %client_id,
+                    %contract,
+                    "Removed the subscription of a request that failed"
+                ),
+                // The client still counts as subscribed without an established
+                // subscription, so its next failed request, an Unsubscribe or
+                // its disconnect removes it.
+                Err(reason) => tracing::warn!(
+                    %client_id,
+                    %contract,
+                    reason,
+                    "Could not remove the subscription of a request that failed"
+                ),
+            }
+        }))
+    }
+}
+
+impl Drop for ClientSubscribeAttempt {
+    fn drop(&mut self) {
+        // No runtime means the node is going away, and its subscriptions too.
+        if tokio::runtime::Handle::try_current().is_ok() {
+            drop(self.spawn_removal());
+        }
+    }
+}
```

**File**: `crates/core/src/node.rs` (modified, +7/-3)
```diff
@@ -7063,7 +7063,7 @@ pub async fn subscribe(
     instance_id: ContractInstanceId,
     client_id: Option<ClientId>,
 ) -> Result<Transaction, OpError> {
-    subscribe_with_id(op_manager, instance_id, client_id, None).await
+    subscribe_with_id(op_manager, instance_id, client_id, None, None).await
 }
 
 /// Subscribe to a contract with a specific transaction ID (for
@@ -7085,11 +7085,15 @@ pub async fn subscribe(
 /// - `transaction_id`: Client-visible tx id. If `None`, a fresh one is
 ///   allocated — currently only the dead-code wrapper `subscribe()`
 ///   does this.
-pub async fn subscribe_with_id(
+/// - `subscribe_attempt`: The client's claim on the listener it registered,
+///   settled with the outcome. If the subscribe cannot be started it is
+///   dropped, which removes the registration.
+pub(crate) async fn subscribe_with_id(
     op_manager: Arc<OpManager>,
     instance_id: ContractInstanceId,
     client_id: Option<ClientId>,
     transaction_id: Option<Transaction>,
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
 ) -> Result<Transaction, OpError> {
     let client_tx = match transaction_id {
         Some(id) => id,
@@ -7115,7 +7119,7 @@ pub async fn subscribe_with_id(
     // Spawn the driver and return the client-visible tx immediately.
     // The driver owns retries, peer selection, local completion, and
     // result delivery via `result_router_tx`.
-    subscribe::start_client_subscribe(op_manager, instance_id, client_tx).await
+    subscribe::start_client_subscribe(op_manager, instance_id, client_tx, subscribe_attempt).await
 }
 
 /// The identifier of a peer in the network: a known public key and socket address.
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +110/-8)
```diff
@@ -230,6 +230,9 @@ pub(crate) async fn start_client_get(
     return_contract_code: bool,
     subscribe: bool,
     blocking_subscribe: bool,
+    // The client's claim on the listener it registered for `subscribe`, settled
+    // with the GET's outcome. Dropped, so removed, if the GET is not started.
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
 ) -> Result<Transaction, OpError> {
     // Phase 7 egress self-block (#4300): refuse to originate a GET for
     // a contract this node has banned, BEFORE spawning the driver.
@@ -283,6 +286,7 @@ pub(crate) async fn start_client_get(
                     return_contract_code,
                     subscribe,
                     blocking_subscribe,
+                    subscribe_attempt,
                 ),
             ),
         )
@@ -299,6 +303,7 @@ async fn run_client_get(
     return_contract_code: bool,
     subscribe: bool,
     blocking_subscribe: bool,
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
 ) {
     // RAII guard: clears the ops.get entry that the originator
     // loopback pushes via legacy process_message::GetMsg::Request
@@ -317,6 +322,9 @@ async fn run_client_get(
         blocking_subscribe,
     )
     .await;
+    if let Some(attempt) = subscribe_attempt {
+        attempt.settle(outcome.found_the_contract()).await;
+    }
     deliver_outcome(&op_manager, client_tx, outcome);
 }
 
@@ -343,6 +351,19 @@ enum DriverOutcome {
     InfrastructureError(OpError),
 }
 
+impl DriverOutcome {
+    /// Whether the client gets the contract. An exhausted search is published
+    /// as `Ok(NotFound)`, so `Publish(Ok(_))` alone does not say so.
+    fn found_the_contract(&self) -> bool {
+        matches!(
+            self,
+            Self::Publish(Ok(HostResponse::ContractResponse(
+                freenet_stdlib::client_api::ContractResponse::GetResponse { .. }
+            )))
+        )
+    }
+}
+
 impl std::fmt::Debug for DriverOutcome {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
         match self {
@@ -27499,10 +27520,32 @@ mod code_hash_first_get_tests {
         reject: bool,
         streamed: bool,
     ) -> (DriverOutcome, ContractContainer) {
+        let (op_manager, contract, _guards) =
+            node_that_loses_a_fetched_contract(label, reject, streamed).await;
+        let outcome = drive_client_get_inner(
+            &op_manager,
+            Transaction::new::<GetMsg>(),
+            *contract.key().id(),
+            return_code,
+            false,
+            false,
+        )
+        .await
+        .expect("driver returns an outcome");
+        (outcome, contract)
+    }
+
+    /// The node [`client_get_of_a_lost_contract`] runs on, the contract its one
+    /// peer serves, and guards to hold while using it.
+    async fn node_that_loses_a_fetched_contract(
+        label: &str,
+        reject: bool,
+        streamed: bool,
+    ) -> (Arc<OpManager>, ContractContainer, impl Sized + use<>) {
         use crate::operations::route_attempt::driver_test_support::{
             Answer, Step, lose_stores, reject_stores, serve_attempts,
         };
-        let (op_manager, rx, peers, _guards, _store) =
+        let (op_manager, rx, peers, guards, store) =
             op_manager_with_peers_and_store(label, 1).await;
         if reject {
             reject_stores(label);
@@ -27570,17 +27613,76 @@ mod code_hash_first_get_tests {
                 }
             },
         );
-        let outcome = drive_client_get_inner(
-            &op_manager,
+        (op_manager, contract, (guards, store))
+    }
+
+    /// A client GET that finds the contract establishes the subscription its
+    /// client registered for it. Otherwise the client would get the state and
+    /// then, silently, no updates.
+    #[tokio::test(flavor = "current_thread", start_paused = true)]
+    async fn a_successful_client_get_establishes_its_subscription() {
+        let (op_manager, contract, _guards) =
+            node_that_loses_a_fetched_contract("get-establishes", false, false).await;
+        let id = *contract.key().id();
+        let client = crate::client_events::ClientId::next();
+        let registered = op_manager.ring.add_client_subscription(&id, client);
+        let attempt = crate::client_events::subscribe_attempt::ClientSubscribeAttempt::new(
+            op_manager.clone(),
+            id,
+            client,
+            registered.attempt,
+        );
+        assert!(
+            op_manager
+                .ring
+                .is_client_subscription_tentative(&id, client)
+        );
+
+        run_client_get(
+            op_manager.clone(),
             Transaction::new::<GetMsg>(),
-            *key.id(),
-            return_code,
+            id,
+            true,
             false,
             false,
+            Some(attempt),
         )
-        .await
-        .expect("drive
```

**File**: `crates/core/src/operations/put/op_ctx_task.rs` (modified, +12/-0)
```diff
@@ -70,6 +70,9 @@ pub(crate) async fn start_client_put(
     htl: usize,
     subscribe: bool,
     blocking_subscribe: bool,
+    // The client's claim on the listener it registered for `subscribe`, settled
+    // with the PUT's outcome. Dropped, so removed, if the PUT is not started.
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
     client_put_permit: Option<crate::client_events::client_put_admission::ClientPutPermit>,
 ) -> Result<Transaction, OpError> {
     // Phase 7 egress self-block (#4300): refuse to originate a PUT for
@@ -146,6 +149,7 @@ pub(crate) async fn start_client_put(
                 htl,
                 subscribe,
                 blocking_subscribe,
+                subscribe_attempt,
                 Some(inflight_put_guard),
             ),
         )
@@ -165,6 +169,7 @@ async fn run_client_put(
     htl: usize,
     subscribe: bool,
     blocking_subscribe: bool,
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
     inflight_put_guard: Option<crate::node::InflightPutGuard>,
 ) {
     #[cfg(any(test, feature = "testing"))]
@@ -184,6 +189,11 @@ async fn run_client_put(
     .await;
     #[cfg(any(test, feature = "testing"))]
     client_results::record(*key.id(), classify_put_outcome_for_op_stats(&outcome));
+    if let Some(attempt) = subscribe_attempt {
+        attempt
+            .settle(classify_put_outcome_for_op_stats(&outcome))
+            .await;
+    }
     deliver_outcome(&op_manager, client_tx, outcome);
 }
 
@@ -20843,6 +20853,7 @@ mod relay_probe_admission_tests {
             3,
             false,
             false,
+            None,
             Some(permit),
         )
         .await
@@ -20981,6 +20992,7 @@ mod relay_probe_admission_tests {
             false,
             false,
             None,
+            None,
         )
         .await
         .expect("client PUT starts");
```

**File**: `crates/core/src/operations/subscribe.rs` (modified, +3/-3)
```diff
@@ -1030,9 +1030,9 @@ pub(crate) enum InterestOwner {
 /// neighbours when the node newly became interested.
 ///
 /// The clients' take is idempotent, so it runs on renewals too: a client
-/// whose own subscribe failed and whose upstream a renewal re-established, or
-/// one registered by a GET that started no op, gets the refcount from the
-/// next completion. A delegate's `add_local_client` is not idempotent
+/// whose GET or PUT succeeded but whose subscribe child failed, and whose
+/// upstream a renewal then established, gets the refcount from the next
+/// completion. A delegate's `add_local_client` is not idempotent
 /// (`ring::interest::Contract::add_client` counts every call), so renewals
 /// skip it: on every ~2-minute renewal it would leak the gauge unboundedly.
 ///
```

**File**: `crates/core/src/operations/subscribe/op_ctx_task.rs` (modified, +66/-5)
```diff
@@ -36,7 +36,7 @@ use std::sync::Arc;
 use std::time::Duration;
 
 use freenet_stdlib::client_api::{ContractResponse, ErrorKind, HostResponse};
-use freenet_stdlib::prelude::ContractInstanceId;
+use freenet_stdlib::prelude::{ContractInstanceId, ContractKey};
 
 use crate::client_events::HostResult;
 use crate::config::{GlobalExecutor, GlobalRng, OPERATION_TTL};
@@ -68,11 +68,14 @@ const TERMINAL_CONSULT_HOSTS: usize = 1;
 /// result to `result_router_tx` keyed by `client_tx`.
 ///
 /// Returns `Ok(client_tx)` once the task has been spawned. The spawned task
-/// owns the rest of the subscribe lifetime.
+/// owns the rest of the subscribe lifetime. It settles `subscribe_attempt`, the
+/// client's claim on the listener it registered, with the outcome; if the task
+/// is not spawned, dropping the attempt removes the registration.
 pub(crate) async fn start_client_subscribe(
     op_manager: Arc<OpManager>,
     instance_id: ContractInstanceId,
     client_tx: Transaction,
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
 ) -> Result<Transaction, OpError> {
     // Phase 7 egress self-block (#4300): refuse to originate a
     // SUBSCRIBE for a contract this node has banned, BEFORE spawning
@@ -141,7 +144,7 @@ pub(crate) async fn start_client_subscribe(
     };
     GlobalExecutor::spawn(async move {
         let _inflight_guard = inflight_guard;
-        run_client_subscribe(op_manager, instance_id, client_tx).await;
+        drive_and_deliver(op_manager, instance_id, client_tx, subscribe_attempt).await;
     });
 
     Ok(client_tx)
@@ -159,6 +162,18 @@ pub(crate) async fn run_client_subscribe(
     op_manager: Arc<OpManager>,
     instance_id: ContractInstanceId,
     client_tx: Transaction,
+) {
+    // No attempt to settle: a GET's or PUT's child does not decide whether its
+    // client stays subscribed. The client is told its GET or PUT succeeded, so
+    // it keeps its subscription, and renewal re-establishes the upstream.
+    drive_and_deliver(op_manager, instance_id, client_tx, None).await;
+}
+
+async fn drive_and_deliver(
+    op_manager: Arc<OpManager>,
+    instance_id: ContractInstanceId,
+    client_tx: Transaction,
+    subscribe_attempt: Option<crate::client_events::subscribe_attempt::ClientSubscribeAttempt>,
 ) {
     // `is_renewal=false` here is hard-wired: every caller of this entry
     // point is a fresh client-style subscribe (WS, sub-op fallback) that
@@ -167,7 +182,7 @@ pub(crate) async fn run_client_subscribe(
     // [`drive_client_subscribe_inner`] with `is_renewal=true` AND a
     // different delivery path (returned outcome instead of
     // `result_router_tx`).
-    let outcome = drive_client_subscribe(
+    let mut outcome = drive_client_subscribe(
         op_manager.clone(),
         instance_id,
         client_tx,
@@ -176,9 +191,53 @@ pub(crate) async fn run_client_subscribe(
         /* first_hop */ None,
     )
     .await;
+    if let Some(attempt) = subscribe_attempt {
+        if matches!(outcome, DriverOutcome::Publish(Err(_))) {
+            if let Some(key) = subscribe_to_hosted_copy(&op_manager, instance_id).await {
+                tracing::debug!(
+                    tx = %client_tx,
+                    contract = %key,
+                    "subscribe: no upstream found; serving the client from the hosted copy"
+                );
+                outcome = DriverOutcome::Publish(Ok(HostResponse::ContractResponse(
+                    ContractResponse::SubscribeResponse {
+                        key,
+                        subscribed: true,
+                    },
+                )));
+            }
+        }
+        attempt
+            .settle(classify_subscribe_outcome_for_op_stats(&outcome))
+            .await;
+    }
     deliver_outcome(&op_manager, client_tx, instance_id, outcome);
 }
 
+/// Subscribe a client to the copy this node hosts, when the search for an
+/// upstream failed. `None` if the node does not host the contract.
+///
+/// The host may be the only one, or the closest to the key, and then no peer can
+/// answer its SUBSCRIBE. The client still gets every update that reaches this
+/// node, and its subscription makes renewal look for an upstream each cycle
+/// (`contracts_needing_renewal`, which needs the contract in the hosting cache).
+/// A GET with `subscribe: true` for a hosted contract, and a Subscribe on a node
+/// without peers, succeed on the same terms.
+///
+/// Installs no subscription lease: that would stop renewal from looking.
+async fn subscribe_to_hosted_copy(
+    op_manager: &OpManager,
+    instance_id: ContractInstanceId,
+) -> Option<ContractKey> {
+    let key = crate::operations::has_contract(op_manager, instance_id)
+        .await
+        .ok()
+        .flatten()
+        .filter(|key| op_manager.ring.is_hosting_contract(key))?;
+    super::take_subscribe_interest(op_manager, key, InterestOwner::Clients, false).await;
+    Some(key)
+}
+
 /// Outcome
```

---

### Incident Patch 2: `f4091e29` (2027-01-02)
**Commit Message**: fix(subscribe): register the requester when a relayed body arrives late (#7156)

**File**: `.claude/rules/operations.md` (modified, +5/-2)
```diff
@@ -415,7 +415,8 @@ the driver exits; the node's own operations (originator loopback) are not
 counted. Work a driver starts and does not wait out must keep the permit until
 it ends, or have a bound of its own. A relay SUBSCRIBE waits up to 2 s for the
 contract's body, and the GET that fetches it (`start_relay_subscribe_get`)
-shares the driver's permit; the auto-fetch a relayed UPDATE starts
+shares the driver's permit, as does the task that registers the requester if
+the body comes later (`register_when_body_arrives`); the auto-fetch a relayed UPDATE starts
 (`try_auto_fetch_contract`) has its own per-contract cooldown instead.
 `start_relay_put_streaming` takes the relay driver permit before the
 unclaimed-stream permit so a driver-capped source cannot evict an honest peer's
@@ -601,7 +602,9 @@ announcement, via `PendingFormation::complete`) still runs after the reply.
 The recovery path (`host_recovered_contract`) fetches, admits and registers
 before its reply for the same reason. The forwarded path does not: it relays
 the downstream's `Subscribed` first and registers after, so a failure there
-heals only on the requester's next renewal. Do not add other contract-handling
+heals only on the requester's next renewal. A body that takes longer than the
+driver's 2 s wait is not a failure: `register_when_body_arrives` registers the
+requester when the GET stores it, for up to 60 s. Do not add other contract-handling
 work to the pre-reply part of this arm.
 
 The originator (`drive_client_get_inner`, `drive_client_put_inner`,
```

**File**: `.claude/rules/ring.md` (modified, +6/-2)
```diff
@@ -636,7 +636,10 @@ shared handle_peer_interests_hashes helper):
     peer forwarding a SUBSCRIBE (or a subscribe=true GET) now fetches the body
     FIRST (finalize_host_subscribe / cache-then-register) and registers the
     downstream ONLY once it holds state, becoming a real host. On fetch-fail it
-    registers NOTHING (no phantom) and the chain heals on the next renewal. The
+    registers NOTHING (no phantom) and the chain heals on the next renewal. A
+    body that is only late (over 2 s, up to 60 s) registers the requester of a
+    forwarded SUBSCRIBE when it arrives, if that requester is still a ring
+    neighbour (register_when_body_arrives, same fetch-admit-register order). The
     downstream map is still load-bearing for UPDATE forwarding through chain
     hops; the fix is fetch-then-register, not never-register and not
     repair-or-drop.
@@ -666,7 +669,8 @@ shared handle_peer_interests_hashes helper):
     Tier-0 limit does not evict it in the gap, when the requester of a forwarded
     SUBSCRIBE has already been told Subscribed. At most 512 contracts are
     protected at once, each for at most 5 s from the first of the overlapping
-    SUBSCRIBEs for it (later ones do not extend it); past the cap there is no
+    SUBSCRIBEs for it (later ones do not extend it); a body that arrives after
+    the driver stopped waiting gets a new hold; past the cap there is no
     hold and the contract can be evicted. A hold is not demand: it changes no
     subscriber count and never makes a contract contract_in_use. Inside the
     hosting cache, rank a contract with eviction_tier, never with
```

**File**: `crates/core/src/operations/get/op_ctx_task.rs` (modified, +8/-3)
```diff
@@ -4704,15 +4704,18 @@ pub(crate) fn start_targeted_sub_op_get(
 ///
 /// The subscribe driver waits only `CONTRACT_WAIT_TIMEOUT_MS` for the body, and
 /// the GET can run for minutes after that. It shares the driver's `permit`, so
-/// the request stays counted against its source until both have ended.
+/// the request stays counted against its source until both have ended. The
+/// returned receiver resolves (with an error, as nothing is sent) when the GET
+/// ends, whatever its outcome.
 pub(crate) fn start_relay_subscribe_get(
     op_manager: &OpManager,
     instance_id: ContractInstanceId,
     target: Option<PeerKeyLocation>,
     permit: Arc<crate::operations::relay_admission::RelayDriverPermit>,
-) -> Transaction {
+) -> (Transaction, tokio::sync::oneshot::Receiver<()>) {
     let op_manager = Arc::new(op_manager.clone());
     let tx = Transaction::new::<GetMsg>();
+    let (ended_tx, ended_rx) = tokio::sync::oneshot::channel();
 
     tracing::debug!(
         %tx,
@@ -4723,6 +4726,8 @@ pub(crate) fn start_relay_subscribe_get(
 
     GlobalExecutor::spawn(async move {
         let _permit = permit;
+        // Dropped when the GET ends, on a panic too.
+        let _ended = ended_tx;
         run_sub_op_get(
             op_manager,
             tx,
@@ -4736,7 +4741,7 @@ pub(crate) fn start_relay_subscribe_get(
         .await;
     });
 
-    tx
+    (tx, ended_rx)
 }
 
 /// [`start_targeted_sub_op_get`] for a caller that waits on the outcome: the
```

**File**: `crates/core/src/operations/subscribe.rs` (modified, +533/-28)
```diff
@@ -68,6 +68,13 @@ pub(super) const RETRY_BASE_DELAY: Duration = Duration::from_millis(50);
 /// and while a subscription fetches the contract with a GET.
 pub(super) const CONTRACT_WAIT_TIMEOUT_MS: u64 = 2_000;
 
+/// How long a forwarded SUBSCRIBE whose body did not arrive within
+/// [`CONTRACT_WAIT_TIMEOUT_MS`] goes on waiting for it, off the driver, to
+/// register the requester then. The wait also ends when the GET does. On a busy
+/// gateway one relayed SUBSCRIBE in ten took longer than 2 s, and nearly all
+/// of those less than 60 s (January 2027).
+const LATE_BODY_WAIT: Duration = crate::config::OPERATION_TTL;
+
 /// Why a relayed SUBSCRIBE ended with no downstream subscriber registered
 /// although this node held, or was handed, the contract. A refusal on the local
 /// hit that the forwarded path later registers is not counted. Each cause has
@@ -106,7 +113,9 @@ impl UnadmittedCause {
 pub(super) enum HostFormation {
     /// The requester was registered and the node hosts the contract.
     Registered,
-    /// The body did not arrive; nothing was registered.
+    /// The body has not arrived; nothing was registered. On the forwarded path
+    /// [`register_when_body_arrives`] still registers the requester if the body
+    /// comes later.
     FetchFailed,
     /// The contract could not be admitted; nothing was registered.
     Unadmitted(UnadmittedCause),
@@ -716,6 +725,17 @@ async fn complete_local_subscription(
     Ok(())
 }
 
+/// Result of [`fetch_contract_if_missing`].
+pub(super) enum BodyFetch {
+    /// State and code are stored here.
+    Held,
+    /// They are not, or not yet. `running` resolves when the GET fetching them
+    /// for a relayed SUBSCRIBE ends; `None` when there is no such GET.
+    Missing {
+        running: Option<tokio::sync::oneshot::Receiver<()>>,
+    },
+}
+
 /// Fetch the contract body locally if we do not already have it.
 ///
 /// Fire-and-forget GET sub-op + bounded wait for the contract to land in
@@ -727,9 +747,9 @@ async fn complete_local_subscription(
 /// installed but no contract body, so 37% of GETs that routed through a
 /// subscriber were returning NotFound.
 ///
-/// Returns `Ok(Some(key))` if the contract is locally available after the
+/// Returns [`BodyFetch::Held`] if the contract is locally available after the
 /// fetch attempt (including the case where it was already present),
-/// `Ok(None)` if it could not be obtained within `CONTRACT_WAIT_TIMEOUT_MS`
+/// [`BodyFetch::Missing`] if it could not be obtained within `CONTRACT_WAIT_TIMEOUT_MS`
 /// (the originator's subscribe still completes — the contract may arrive
 /// later via UPDATE), and `Err` only for local infrastructure failures
 /// (channel closed, etc.).
@@ -742,27 +762,30 @@ pub(super) async fn fetch_contract_if_missing(
     instance_id: ContractInstanceId,
     directed_holder: Option<PeerKeyLocation>,
     driver_permit: Option<&Arc<RelayDriverPermit>>,
-) -> Result<Option<ContractKey>, OpError> {
+) -> Result<BodyFetch, OpError> {
     let originator_loopback = driver_permit.is_none();
     match has_contract_for_relay(op_manager, instance_id, originator_loopback).await? {
-        LocalContractWait::Found(key) => return Ok(Some(key)),
-        LocalContractWait::HandlerOverloaded if !originator_loopback => return Ok(None),
+        LocalContractWait::Found(_) => return Ok(BodyFetch::Held),
+        LocalContractWait::HandlerOverloaded if !originator_loopback => {
+            return Ok(BodyFetch::Missing { running: None });
+        }
         LocalContractWait::HandlerOverloaded | LocalContractWait::Missing => {}
     }
 
     // Spawn the sub-op GET. We drop the receiver/transaction — we don't care
     // about the structured `SubOpGetOutcome`, only the side effect of caching
     // the contract locally. `wait_for_contract_with_timeout_for_relay` (storage
     // poll + wait_for_contract channel + timeout) detects arrival.
-    match (driver_permit, directed_holder) {
+    let running = match (driver_permit, directed_holder) {
         // A relayed SUBSCRIBE's fetch is the peer's demand, not this node's.
         (Some(permit), holder) => {
-            let _tx = super::get::op_ctx_task::start_relay_subscribe_get(
+            let (_tx, ended) = super::get::op_ctx_task::start_relay_subscribe_get(
                 op_manager,
                 instance_id,
                 holder,
                 permit.clone(),
             );
+            Some(ended)
         }
         // Placement nudge: fetch the body THROUGH the holder, not greedily.
         // A greedy GET toward the key could dead-end at the close non-hosting
@@ -776,6 +799,7 @@ pub(super) async fn fetch_contract_if_missing(
                 crate::ring::DemandOrigin::RepairSubOp,
                 crate::contract::PutOrigin::GetCacheWrite,
             );
+            None
         }
         (None, None) => {
             let (_tx, _rx) = super::get::op_ctx_task::start_sub_op_get(
@@ -784,8 +808,9 @@ 
```

**File**: `crates/core/src/ring.rs` (modified, +2/-1)
```diff
@@ -159,6 +159,7 @@ pub(crate) use hosting::PROVISIONAL_RETRY_INTERVAL;
 pub(crate) use hosting::ReceivingUpdatesSource;
 pub(crate) use hosting::RefusedGrowthCounts;
 pub(crate) use hosting::StateHashToken;
+pub(crate) use hosting::SubscriberHold;
 /// Single source of truth for the default hosted-contract-state budget.
 pub(crate) use hosting::default_hosting_budget_bytes;
 /// The aggregate hosting-disk budget's own pure clamp math.
@@ -4591,7 +4592,7 @@ impl Ring {
     pub(crate) fn hold_for_subscriber(
         &self,
         contract: &ContractInstanceId,
-    ) -> Option<hosting::SubscriberHold> {
+    ) -> Option<SubscriberHold> {
         self.hosting_manager.hold_for_subscriber(contract)
     }
 
```

**File**: `crates/core/src/ring/hosting/subscriber_hold.rs` (modified, +4/-2)
```diff
@@ -34,8 +34,10 @@ pub(crate) const MAX_SUBSCRIBER_HOLDS: usize = 512;
 /// Longest a hold protects its contract, counted from the first SUBSCRIBE that
 /// took one; later ones that join it do not extend it. The body fetch it covers
 /// waits at most 2 s (`CONTRACT_WAIT_TIMEOUT_MS`); the rest is for the contract
-/// handler. A handler slower than that leaves the contract evictable before its
-/// subscriber is recorded, as before holds existed.
+/// handler. A SUBSCRIBE whose body comes later takes another hold when it
+/// arrives (`register_when_body_arrives`). A handler slower than that leaves
+/// the contract evictable before its subscriber is recorded, as before holds
+/// existed.
 pub(crate) const SUBSCRIBER_HOLD_MAX: Duration = Duration::from_secs(5);
 
 struct Held {
```

---

### Incident Patch 3: `8e4d682d` (2027-01-02)
**Commit Message**: fix(node): stop one full peer queue from stalling the event loop (#7152)

**File**: `.claude/rules/channel-safety.md` (modified, +11/-5)
```diff
@@ -63,7 +63,12 @@ stalling the entire event loop. This has caused 6+ production deadlocks:
   releasing the broadcast queue's permit immediately instead of
   waiting out the stream completion wait (then a flat 120 s; since
   #6127 the permit is held for at most `STREAM_PERMIT_HOLD`, 120 s,
-  of a size-scaled wait). One emission site
+  of a size-scaled wait). The timeout in (b) was itself a stall: the one
+  event loop serves every peer, so each send to a peer with a full queue
+  held all other peers' traffic back for 500 ms. The loop now
+  hands over messages, streams and pipes from its bridge queue through
+  `P2pConnManager::queue_for_peer`, which never waits: a full queue (`PEER_OUTBOUND_CHANNEL_CAPACITY`) drops the send.
+  One emission site
   (`announce_contract_hosted`) intentionally kept the blocking variant
   because it carries a one-shot transition — see its inline
   `DELIBERATELY blocking` comment for the rationale.
@@ -111,13 +116,13 @@ deadlocks, but it does not remove the cycle.
 - **Listener <-> event loop queue cycle** (Dec 2026): two bounded channels
   whose end tasks each wait to send into the other's form a cycle.
   `peer_connection_listener` waited on `conn_events.send().await` and took
-  nothing off its outbound queue meanwhile; the event loop waits up to
-  500 ms for room in that queue on every send to the peer. With
+  nothing off its outbound queue meanwhile; the event loop then waited up
+  to 500 ms for room in that queue on every send to the peer. With
   `conn_events` full, each waited on the other, and each send to that peer
   then waited for the full timeout. Fix: a task that waits to
   send must keep servicing the queue it receives from while it waits
   (`hand_over_conn_event`: one pinned `reserve()` in a biased select with
-  `rx.recv()`).
+  `rx.recv()`). The event loop no longer waits on that queue at all.
 
 ## Exception: same-runtime internal consumers
 
@@ -145,7 +150,8 @@ fragment forwarding into `inbound_streams[stream_id]`.
 Is this inside an event loop, recv loop, or select! loop?
   → NEVER use .send().await
   → USE: try_send() and drop/log on Full
-  → OR: wrap in tokio::time::timeout()
+  → OR: wrap in tokio::time::timeout(), but only in a loop that serves one
+    peer. In the node's event loop a timeout still stalls every other peer.
 
 Is this in a spawned task where blocking is acceptable?
   → .send().await is OK, but prefer timeout protection
```

**File**: `crates/core/src/node/network_bridge/broadcast_queue.rs` (modified, +3/-3)
```diff
@@ -7087,7 +7087,7 @@ pub(super) const LARGE_LANE_PERMITS: usize = queue::DEFAULT_LARGE_PAYLOAD_CONCUR
 /// Issue #4235: the broadcast queue holds a semaphore permit for the duration
 /// of a streaming broadcast and releases it when the completion signal fires.
 /// The signal fires in *every* terminal case so the permit is never leaked —
-/// including drops (peer channel closed, congestion timeout per #4145, no
+/// including drops (peer channel closed, peer queue full per #4145, no
 /// connection, transport send error, cwnd-wait early return). Only a real
 /// [`StreamSendOutcome::Delivered`] must be treated as a send; treating
 /// a drop as a delivery refreshes the peer's interest TTL on a transfer that
@@ -8199,7 +8199,7 @@ pub(super) async fn broadcast_to_single_peer(
     // the delivery gate itself. For the non-streaming path the two coincide (a
     // successful `bridge.send` is the terminal state we can observe). For the
     // streaming path they DON'T: the stream dispatch can be enqueued
-    // successfully and then dropped (peer channel closed, congestion timeout per
+    // successfully and then dropped (peer channel closed, peer queue full per
     // #4145, no connection, transport error), and the completion oneshot fires
     // in all those cases purely to release the semaphore permit. Issue #4235:
     // only a real delivery should refresh the peer's interest TTL or cache its
@@ -9113,7 +9113,7 @@ mod tests {
             "an explicit Delivered outcome must be treated as a delivery"
         );
 
-        // Explicit drop (peer channel closed / congestion timeout #4145 /
+        // Explicit drop (peer channel closed / peer queue full #4145 /
         // no connection / transport send error) → NOT a delivery.
         assert!(
             !streaming_completion_delivered(Ok(Ok(StreamSendOutcome::Dropped))),
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc.rs` (modified, +221/-452)
```diff
@@ -641,10 +641,40 @@ fn is_gossip_or_control_message(msg: &NetMessage) -> bool {
     )
 }
 
+/// Names an item bound for a peer's outbound queue, for logs.
+fn describe_queued(item: &Either<NetMessage, ConnEvent>) -> String {
+    if let Left(msg) = item {
+        format!("{msg} (tx {})", msg.id())
+    } else if let Right(ConnEvent::StreamSend { stream_id, .. }) = item {
+        format!("stream {stream_id}")
+    } else if let Right(ConnEvent::PipeStream {
+        outbound_stream_id, ..
+    }) = item
+    {
+        format!("piped stream {outbound_stream_id}")
+    } else {
+        "connection event".to_string()
+    }
+}
+
+/// If `item` is a stream whose sender waits for its outcome, report it dropped.
+fn report_stream_dropped(item: Either<NetMessage, ConnEvent>) {
+    if let Right(ConnEvent::StreamSend {
+        completion_tx: Some(tx),
+        ..
+    }) = item
+    {
+        let _ignored = tx.send(StreamSendOutcome::Dropped);
+    }
+}
+
 /// Entry in the connections HashMap, keyed by SocketAddr.
 #[derive(Debug)]
 struct ConnectionEntry {
     sender: PeerConnChannelSender,
+    /// Sends `queue_for_peer` dropped because `sender` was full, for its log
+    /// throttle.
+    outbound_drops: u64,
     /// The peer's identity: the key dialled for an outbound connection, or
     /// the claimed key of an inbound one. Unbound for an inbound connection
     /// until it is first named. Only the `identity` module can change it
@@ -1628,6 +1658,95 @@ impl P2pConnManager {
         Ok(msg)
     }
 
+    /// Queue `msg` for the connected peer at `target_addr`, without waiting
+    /// (see [`Self::queue_for_peer`]). A message that is dropped is left to its
+    /// op's own timeout and retry, except this node's own CONNECT request: its
+    /// driver has no retry and would hold the bootstrap round, and blame the
+    /// gateway for not answering, for a request that never left. It is ended at
+    /// once, as when its connection fails (#5858).
+    fn queue_message_for_peer(
+        &mut self,
+        state: &mut EventListenerState,
+        target_addr: SocketAddr,
+        msg: NetMessage,
+    ) -> DirectSendOutcome {
+        let tx = *msg.id();
+        let own_key = &self.bridge.op_manager.ring.connection_manager.pub_key;
+        let is_own_connect_request =
+            unsent_message_notice(&msg, tx, target_addr, own_key).is_some();
+        let outcome = self.queue_for_peer(state, target_addr, Left(msg));
+        if is_own_connect_request && outcome != DirectSendOutcome::Sent {
+            orphan_transaction(
+                state,
+                &self.bridge.op_manager.ring.live_tx_tracker,
+                tx,
+                target_addr,
+            );
+        }
+        outcome
+    }
+
+    /// Queue `item` for the connection task of the peer at `target_addr`,
+    /// without waiting. This is how the event loop hands over a message, stream
+    /// or pipe that reached it through its own queue.
+    ///
+    /// The one event loop serves every peer, so it must not wait for room in
+    /// one peer's queue: each wait would hold back the traffic of all the
+    /// others. When the queue is full the peer is
+    /// `PEER_OUTBOUND_CHANNEL_CAPACITY` items behind, and `item` is dropped. A
+    /// dropped stream reports [`StreamSendOutcome::Dropped`] at once, so the
+    /// broadcast queue releases its permit and does not count a delivery
+    /// (#4145, #4235).
+    fn queue_for_peer(
+        &mut self,
+        state: &mut EventListenerState,
+        target_addr: SocketAddr,
+        item: Either<NetMessage, ConnEvent>,
+    ) -> DirectSendOutcome {
+        let Some(entry) = self.connections.get_mut(&target_addr) else {
+            tracing::warn!(
+                item = %describe_queued(&item),
+                peer_addr = %target_addr,
+                phase = "error",
+                "No connection found for outbound send target"
+            );
+            report_stream_dropped(item);
+            return DirectSendOutcome::NotConnected;
+        };
+        // Any outbound traffic sent over a connection claims it away from
+        // version-probe-only ownership (#6703).
+        state.claim_probe_only_link(target_addr);
+        match entry.sender.try_send(item) {
+            Ok(()) => DirectSendOutcome::Sent,
+            Err(mpsc::error::TrySendError::Full(item)) => {
+                entry.outbound_drops = entry.outbound_drops.saturating_add(1);
+                // A stuck peer can drop every send, so this is throttled like
+                // `warn_transient_send_failure`.
+                if transient_failure_warns(entry.outbound_drops) {
+                    tracing::warn!(
+                        item = %describe_queued(&item),
+                        peer_addr = %target_addr,
+                        drops_so_far = entry.outbound_drops,
+                        phase = "backpressure",
+                        "Peer's outbound queue is full; dropp
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle.rs` (modified, +23/-21)
```diff
@@ -102,8 +102,18 @@ pub(super) enum Promotion {
 /// Sized to absorb synchronous on-loop bursts directed at a single peer without
 /// dropping on `try_reserve()` (e.g. `MAX_GRAFTS_PER_DISCONNECT = 64`,
 /// `MAX_LAZY_OFFERS_PER_TICK = 64`, or 3 connection-establishment messages plus
-/// `MIGRATION_SCAN_CAP_PER_NEW_PEER = 32` `SubscribeHint`s) with headroom.
-const PEER_OUTBOUND_CHANNEL_CAPACITY: usize = 128;
+/// `MIGRATION_SCAN_CAP_PER_NEW_PEER = 32` `SubscribeHint`s) with headroom, and
+/// to hold a regular node's whole bridge queue
+/// (`DEFAULT_BRIDGE_CHANNEL_CAPACITY`) should all of it be for one peer. The
+/// event loop never waits for room here (`P2pConnManager::queue_for_peer`), so
+/// this is all the slack a peer that is briefly behind gets before its sends are
+/// dropped. (A gateway's bridge queue is larger, so a burst of more than this to
+/// one peer can lose its tail there.) The channel allocates in small blocks as
+/// it fills, so an idle peer pays nothing for the size. A stuck one holds up to
+/// this many items: messages are below the streaming threshold, broadcast
+/// streams each hold a permit, and served GET streams are charged to a byte
+/// budget.
+const PEER_OUTBOUND_CHANNEL_CAPACITY: usize = 512;
 
 impl P2pConnManager {
     /// Report how this end's native setup ended, once per setup (gate 22).
@@ -764,9 +774,9 @@ impl P2pConnManager {
     /// DropConnection commands while the handshake driver blocks sending
     /// InboundConnection events back to the event loop (#3519).
     ///
-    /// Unlike `drop_connection_by_addr`, this method:
-    /// - Uses `try_send` for the handshake command (skips if channel full)
-    /// - Uses a shorter timeout for the per-connection drop notification
+    /// It runs on the event loop, so nothing here waits for room in a queue: the
+    /// handshake command is skipped when its channel is full, and the notice to
+    /// the connection's own task goes through `notify_connection_dropped`.
     pub(super) async fn drop_zombie_connection(
         &mut self,
         peer_addr: SocketAddr,
@@ -820,22 +830,11 @@ impl P2pConnManager {
             self.release_identity(peer_addr, pub_key, true, state).await;
         }
         if let Some(conn) = removed {
-            // Short timeout — zombie connections may already be dead
-            match timeout(
-                Duration::from_millis(100),
-                conn.sender
-                    .send(Right(ConnEvent::NodeAction(NodeEvent::DropConnection(
-                        peer_addr,
-                        crate::tracing::DisconnectReason::Explicit("unpromoted_transport".into()),
-                    )))),
-            )
-            .await
-            {
-                Ok(Ok(())) => {}
-                Ok(Err(_)) | Err(_) => {
-                    // Expected for zombie connections — the peer task may already be gone
-                }
-            }
+            notify_connection_dropped(
+                conn.sender,
+                peer_addr,
+                crate::tracing::DisconnectReason::Explicit("unpromoted_transport".into()),
+            );
         }
     }
 
@@ -2950,6 +2949,7 @@ impl P2pConnManager {
             key,
             since: Instant::now(),
         };
+        entry.outbound_drops = 0;
         entry.native = false;
         entry.frame_seen = true;
         let link_use = entry.link_use.clone();
@@ -3004,6 +3004,7 @@ impl P2pConnManager {
         }
         let old_id = entry.connection_id;
         let old_sender = std::mem::replace(&mut entry.sender, held.sender);
+        entry.outbound_drops = 0;
         entry.connection_id = held.connection_id;
         entry.receipt = held.receipt;
         entry.remote_version = held.remote_version;
@@ -3485,6 +3486,7 @@ impl P2pConnManager {
             peer_addr,
             ConnectionEntry {
                 sender: tx,
+                outbound_drops: 0,
                 // Bound below through `bind_identity`. An unexpected inbound
                 // connection stays unbound until a ConnectPeer or the peer's
                 // first ConnectRequest names it.
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_lifecycle/tests.rs` (modified, +336/-0)
```diff
@@ -7345,6 +7345,7 @@ fn insert_synthetic_connection(
         addr,
         ConnectionEntry {
             sender: tx,
+            outbound_drops: 0,
             identity: Default::default(),
             receipt: None,
             connection_id: super::next_connection_id(),
@@ -12115,6 +12116,7 @@ async fn bind_pending_claim_at_cap_replaces_different_key_ghost() {
         holder,
         ConnectionEntry {
             sender: tx,
+            outbound_drops: 0,
             identity: Default::default(),
             receipt: None,
             connection_id: next_connection_id(),
@@ -14883,3 +14885,337 @@ mod dial_answers {
         assert_no_waiters(&h, addr);
     }
 }
+
+/// A transport that never connects to anyone and accepts no one.
+struct SilentTransport;
+
+impl crate::transport::OutboundConnector for SilentTransport {
+    // Two stages by design: see `OutboundConnector::connect`.
+    #[allow(clippy::async_yields_async)]
+    fn connect(
+        &self,
+        _remote_public_key: TransportPublicKey,
+        _remote_addr: SocketAddr,
+        _origin: crate::transport::NatAttemptOrigin,
+    ) -> std::pin::Pin<
+        Box<dyn std::future::Future<Output = crate::transport::PendingConnection> + Send + '_>,
+    > {
+        Box::pin(async {
+            let pending: crate::transport::PendingConnection = Box::pin(std::future::pending());
+            pending
+        })
+    }
+
+    fn connect_native(
+        &self,
+        _dial: crate::transport::NativeDial,
+    ) -> crate::transport::NativeConnectFuture<'_> {
+        Box::pin(std::future::pending())
+    }
+}
+
+impl crate::transport::InboundAcceptor for SilentTransport {
+    fn next_connection(&mut self) -> crate::transport::NextConnection<'_> {
+        Box::pin(std::future::pending())
+    }
+}
+
+/// The node's one event loop must not wait for room in a peer's full outbound
+/// queue: every other peer's traffic waits with it. Runs the real event loop
+/// with one peer whose queue is full and never drains, sends that peer
+/// messages, streams and pipes, and then sends a healthy peer one of each.
+#[tokio::test]
+async fn a_full_peer_queue_does_not_delay_sends_to_other_peers() {
+    let mut h = Harness::new("full-peer-queue-event-loop").await;
+    let stuck_addr: SocketAddr = "192.0.2.171:9471".parse().unwrap();
+    let healthy_addr: SocketAddr = "192.0.2.172:9472".parse().unwrap();
+    let mut stuck_rx = insert_synthetic_connection(&mut h, stuck_addr, 1);
+    let mut healthy_rx = insert_synthetic_connection(&mut h, healthy_addr, 16);
+    let message = || {
+        NetMessage::V1(NetMessageV1::Aborted(Transaction::new::<
+            crate::operations::get::GetMsg,
+        >()))
+    };
+    let filler = message();
+    let filler_tx = *filler.id();
+    h.mgr.connections[&stuck_addr]
+        .sender
+        .try_send(Left(filler))
+        .expect("fill the stuck peer's queue");
+
+    // Queued for the event loop in this order, before it starts.
+    let bridge = h.mgr.bridge.clone();
+    let stream_kind = crate::node::network_bridge::outbound_message_mix::OutboundStreamKind::Update;
+    let mut completions = Vec::new();
+    for _ in 0..3 {
+        bridge.try_send(stuck_addr, message()).unwrap();
+        let (completion_tx, completion_rx) = tokio::sync::oneshot::channel();
+        completions.push(completion_rx);
+        // channel-safety: ok, a test task queueing before the event loop starts.
+        bridge
+            .send_stream_with_completion(
+                stuck_addr,
+                StreamId::next(),
+                bytes::Bytes::from_static(b"stream"),
+                None,
+                Some(completion_tx),
+                None,
+                stream_kind,
+            )
+            .await
+            .unwrap();
+        bridge
+            .ev_listener_tx
+            .try_send(P2pBridgeEvent::PipeStream {
+                target_addr: stuck_addr,
+                outbound_stream_id: StreamId::next(),
+                inbound_handle: crate::transport::StreamHandle::new(StreamId::next(), 2048).into(),
+                metadata: None,
+                progress: None,
+                stream_kind,
+            })
+            .unwrap();
+    }
+    let wanted = message();
+    let wanted_tx = *wanted.id();
+    bridge.try_send(healthy_addr, wanted).unwrap();
+    let (wanted_stream, wanted_pipe) = (StreamId::next(), StreamId::next());
+    // channel-safety: ok, a test task queueing before the event loop starts.
+    bridge
+        .send_stream_with_completion(
+            healthy_addr,
+            wanted_stream,
+            bytes::Bytes::from_static(b"stream"),
+            None,
+            None,
+            None,
+            stream_kind,
+        )
+        .await
+        .unwrap();
+    bridge
+        .ev_listener_tx
+        .try_send(P2pBridgeEvent::PipeStream {
+            target_addr: healthy_addr,
+            outbound_stream_id: wanted_pipe,
+            inboun
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/connection_map.rs` (modified, +1/-0)
```diff
@@ -126,6 +126,7 @@ mod tests {
         let now = Instant::now();
         ConnectionEntry {
             sender,
+            outbound_drops: 0,
             identity: Default::default(),
             receipt: None,
             connection_id,
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/identity.rs` (modified, +1/-0)
```diff
@@ -533,6 +533,7 @@ mod tests {
                 at,
                 ConnectionEntry {
                     sender,
+                    outbound_drops: 0,
                     identity: IdentitySlot::default(),
                     receipt,
                     connection_id: self.next_id,
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/listener_backpressure_tests.rs` (modified, +7/-8)
```diff
@@ -1,12 +1,11 @@
 //! A connection's listener task must keep sending the connection's outbound
 //! queue while it waits for room in the event loop's queue (`conn_events`).
 //!
-//! The event loop waits for room in a connection's outbound queue (up to
-//! 500 ms per send). If the listener, at the same moment, waits for room in
-//! `conn_events` to hand over an inbound message and does nothing else, each
-//! side waits for the other: the event loop stalls for the full timeout on
-//! every such send, and the listener stops sending until the event loop gets
-//! back to its queue. These tests run the real `peer_connection_listener`
+//! The event loop drops what it sends to a connection whose outbound queue is
+//! full. If the listener waited for room in `conn_events` to hand over an
+//! inbound message and did nothing else, it would stop sending until the event
+//! loop got back to its queue, and outbound traffic would be lost meanwhile.
+//! These tests run the real `peer_connection_listener`
 //! against a stand-in connection with `conn_events` held full and check that
 //! outbound keeps flowing, while every inbound message still reaches the
 //! event loop exactly once, in order.
@@ -272,8 +271,8 @@ fn dropped_after_close() -> usize {
     DROPPED_AFTER_CLOSE.with(|count| count.get())
 }
 
-/// The event loop queues `msg`, waiting for room as the stream-send dispatch
-/// does.
+/// Queues `msg`, allowing the listener 500 ms to make room. (The event loop
+/// itself does not wait: it would drop `msg`.)
 async fn queue_outbound(commands_tx: &PeerConnChannelSender, msg: Either<NetMessage, ConnEvent>) {
     let permit = timeout(Duration::from_millis(500), commands_tx.reserve())
         .await
```

#### Recent Merged Pull Requests:
- **PR #7156** (2027-01-02): fix(subscribe): register the requester when a relayed body arrives late (@sanity)
- **PR #7155** (2027-01-02): perf: cut four per-packet and per-contract CPU wastes on gateways (@sanity)
- **PR #7154** (2027-01-02): fix(service): leave a hand-written runit service alone (@sanity)
- **PR #7153** (2027-01-02): fix: cap the shared delta cache and report allocator memory (@sanity)
- **PR #7152** (2027-01-02): fix(node): stop one full peer queue from stalling the event loop (@sanity)
- **PR #7151** (2027-01-02): perf(broadcast): summarize once per commit, skip busy full-state sends (@sanity)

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

## X. client): free the subscription slots of a failed subscribe

**RULE**:
When implementing operations in `.claude/rules/ring.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9ca1f852`: client): free the subscription slots of a failed subscribe. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/ring.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- A client request registers its listener before it runs, and holds a
  `ClientSubscribeAttempt` (`client_events/subscribe_attempt.rs`) until its
  outcome is known. Settle it before publishing the result; dropping it counts
  as a failure. The last failed attempt removes the subscription and frees its
  slots, unless a request has established it. A new path that registers a
  client's listener must settle its attempt, or the subscription is removed.
  A Subscribe whose upstream search fails on a node that hosts the contract is
  a success (`subscribe_to_hosted_copy`): the node may be the only host or the
  closest to the key, and renewal picks up the upstream from the client's entry.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9ca1f852` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

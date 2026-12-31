# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T02:49:12.673Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T02:49:12.673Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `30ee721a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T02:49:01.410Z  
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
> **Harvest Timestamp**: 2026-12-31T02:49:01.404Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3390 stars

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
- **Issue #7049** (2026-12-31): **fix(ring): keep busy neighbours protected when shedding connections**
  *Symptoms*: ## Problem  When a node has to drop a connection, connection maintenance leaves out peers with recent traffic before it works out which neighbours matter. The meter still offers those peers as candidates, so a busy nearest or topology-critical neighbour has no known distance, loses its protection and can be the one dropped. Periodic gossip counts as recent traffic, so this happens in ordinary operation.  A connected peer also loses its bandwidth history whenever the bounded transport metrics table does not list it.  ## Solution  - `adjust_topology` takes two maps. Removal works from every ring connection, so who is busy no longer affects the choice. Swaps and new targets still use only idle neighbours, or all of them when every neighbour is busy, as before. - The bandwidth meter keeps the history of every current ring connection, not only of peers in the current metrics snapshot.  One consequence: a busy peer that matters little to the topology can now be dropped before an idle one.  `LiveTransactionTracker` keeps its current semantics, because tightening them broke `test_six_peer_contract_lifecycle` in #4164.  ## Testing  - Four new regression tests fail without the fix: a busy nearest neighbour, a busy topology-critical neighbour, a victim that does not depend on who is busy, and a connected peer missing from the snapshot. Existing tests passed the topology manager a complete neighbour map, so none covered the filtering in the maintenance loop. - Two more tests guard swaps 

- **Issue #7048** (2026-12-30): **fix(operations): align relay CONNECT and reply handling across ops**
  *Symptoms*: ## Problem  The operation drivers handle the same situations in slightly different ways. Relay CONNECT keeps its own bookkeeping instead of the shared relay admission, and a reply that does not answer the request takes a different path from a reply for another key. A relay's CONNECT driver also cannot tell whether a `ConnectFailed` came from the joiner's side or from the hop it forwarded to, so its peer scores are less accurate than they could be.  ## Solution  - Relay CONNECT drivers hold a `RelayDriverAdmission` permit until they exit. They use a separate instance, so joins and contract requests are counted apart, with a higher per-source cap because a gateway relays all its joiners under one address. A refused request is answered `Rejected`, can be sent again, and is reported as a `connect_rejected` event. A driver runs for at most `OPERATION_TTL`. - The originator's GET, PUT and SUBSCRIBE drivers handle a reply that does not answer the request like a wrong-key reply: the attempt is labelled `WrongReply` and the next peer is asked. `RetryLoopOutcome::Unexpected` is no longer needed and is removed. - `waiter_for_message` passes a driver the messages of its own operation. `ConnectFailed` from the peer that sent the request arrives as the new `WaiterReply::UpstreamConnectFailed`, so the relay updates an acceptor's score on a report from the joiner's side about an answer it relayed, and reads a report from the hop as "could not re-route".  There is no wire format change.  ## T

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

### Incident Patch 1: `30ee721a` (2026-12-31)
**Commit Message**: fix(ring): keep busy neighbours protected when shedding connections (#7049)

**File**: `crates/core/src/ring.rs` (modified, +328/-65)
```diff
@@ -6350,6 +6350,50 @@ impl Ring {
     }
 }
 
+/// One topology decision for the maintenance tick, over the ring connections in
+/// `peers`.
+///
+/// Peers with a live transaction are kept out of swaps, which are optional and
+/// can wait, unless every peer has one. They still count as neighbours when a
+/// connection must go: `has_live_connection` is true after any recent message,
+/// periodic gossip included, so it says nothing about how much a peer matters
+/// to the topology.
+fn evaluate_topology(
+    connection_manager: &ConnectionManager,
+    live_tx_tracker: &LiveTransactionTracker,
+    peers: &BTreeMap<Location, Vec<Connection>>,
+    current_connections: usize,
+    at_time: Instant,
+) -> TopologyAdjustment {
+    let is_idle = |conn: &Connection| {
+        conn.location
+            .socket_addr()
+            .is_none_or(|addr| !live_tx_tracker.has_live_connection(addr))
+    };
+    let mut idle_peers = peers.clone();
+    idle_peers.retain(|_, conns| {
+        conns.retain(is_idle);
+        !conns.is_empty()
+    });
+    if idle_peers.is_empty() && !peers.is_empty() {
+        tracing::debug!(
+            current_connections,
+            live_tx_peers = live_tx_tracker.len(),
+            "Every neighbor has a live transaction; considering all of them for swaps"
+        );
+        idle_peers = peers.clone();
+    }
+
+    let own_location = connection_manager.own_location().location();
+    connection_manager.topology_manager.write().adjust_topology(
+        peers,
+        &idle_peers,
+        &own_location,
+        at_time,
+        current_connections,
+    )
+}
+
 /// Bridge the transport layer's per-peer wire-byte counters into the
 /// topology meter so `TopologyManager::adjust_topology` can make load-aware
 /// connection decisions in production (#3453).
@@ -6384,12 +6428,15 @@ impl Ring {
 ///
 /// Three things are bounded as peers churn (#3453 review):
 ///   - `prev` is pruned of peers absent from `snapshot`, so it stays bounded
-///     by the transport metrics table size (`MAX_TRACKED_PEERS`).
+///     by the transport metrics table size (`MAX_TRACKED_PEERS`). That holds
+///     for connected peers too: a counter that comes back starts from zero.
 ///   - The topology meter's per-source bandwidth meters AND
-///     `source_creation_times` are pruned to the set of peers resolved this
-///     tick via `retain_peer_sources`, so neither grows without bound (and
-///     `adjust_topology`, which iterates `source_creation_times` every tick,
-///     stays O(live peers)).
+///     `source_creation_times` are pruned to the current ring connections
+///     (plus any other peer resolved this tick) via `retain_peer_sources`, so
+///     neither grows without bound (and `adjust_topology`, which iterates
+///     `source_creation_times` every tick, stays O(live peers)). `snapshot`
+///     alone does not say who is connected: its table is bounded and shared
+///     with addresses that are not ring peers, so it can lack a connected peer.
 ///
 /// This takes the topology manager's write lock once per reported delta plus
 /// once for the retain. It performs no channel sends and no `.await`, so it is
@@ -6455,6 +6502,15 @@ fn feed_peer_bandwidth_to_meter(
         }
     }
 
+    // A ring connection is live whether or not the snapshot has it.
+    live_peers.extend(
+        connection_manager
+            .get_connections_by_location()
+            .into_values()
+            .flatten()
+            .map(|conn| conn.location),
+    );
+
     // Bound the meter / source_creation_times to the live peer set so they
     // don't accumulate departed peers forever (#3453 review). Non-Peer
     // (Contract/Delegate) sources are retained by `retain_peer_sources`.
@@ -7565,46 +7621,6 @@ impl Ring {
             let current_connections = self.connection_manager.connection_count();
             let pending_connection_targets = pending_conn_adds.len();
             let peers = self.connection_manager.get_connections_by_location();
-            let connections_considered: usize = peers.values().map(|c| c.len()).sum();
-
-            let mut neighbor_locations: BTreeMap<_, Vec<_>> = peers
-                .iter()
-                .map(|(loc, conns)| {
-                    let conns: Vec<_> = conns
-                        .iter()
-                        .filter(|conn| {
-                            conn.location
-                                .socket_addr()
-                                .map(|addr| !live_tx_tracker.has_live_connection(addr))
-                                .unwrap_or(true)
-                        })
-                        .cloned()
-                        .collect();
-                    (*loc, conns)
-                })
-                .filter(|(_, conns)| !conns.is_empty())
-                .collect();
-
-            if neighbor_locations.is_empty() && connections_considered > 0 {
-                tracing::debug!(
-                    current_connec
```

**File**: `crates/core/src/ring/lattice_degree_model.rs` (modified, +1/-0)
```diff
@@ -455,6 +455,7 @@ impl Model {
         let current = self.nodes[i].cm.connection_count();
         let neighbor_locations = self.nodes[i].cm.get_connections_by_location();
         let adjustment = self.nodes[i].cm.topology_manager.write().adjust_topology(
+            &neighbor_locations,
             &neighbor_locations,
             &Some(self.nodes[i].loc),
             Instant::now(),
```

**File**: `crates/core/src/ring/live_tx.rs` (modified, +12/-10)
```diff
@@ -292,15 +292,16 @@ impl LiveTransactionTracker {
         // `tx` against multiple peers leaves stale entries in the older
         // peers' `tx_per_peer` maps until `sweep_expired` drops them after
         // `LIVE_TX_RETENTION` (#4565), so a peer with no registration in that
-        // window drops out of `has_live_connection` and becomes a topology
+        // window drops out of `has_live_connection` and becomes a swap
         // candidate again. Rebind-safe semantics were attempted
         // in PR #4164 but interacted badly with topology maintenance:
         // the "inflated" Vec entries acted as a soft signal that masked
         // peers from neighbor consideration, and tightening that
         // semantic caused `test_six_peer_contract_lifecycle` to diverge
-        // (CRDT broadcast missed one peer). Until topology maintenance
-        // is decoupled from `has_live_connection`, keep the loose
-        // semantics here.
+        // (CRDT broadcast missed one peer). Choosing a connection to remove
+        // no longer depends on `has_live_connection`, but swaps and new
+        // connection targets still do (`evaluate_topology` in `ring.rs`).
+        // Until they are decoupled too, keep the loose semantics here.
         let now = self.time_source.now();
         self.peer_for_tx.insert(tx, (peer_addr, now));
         self.tx_per_peer
@@ -916,19 +917,20 @@ mod tests {
         assert!(pruned.is_empty());
     }
 
-    /// Pins the load-bearing invariant for `Ring::connection_maintenance`'s
-    /// `has_live_connection` neighbor filter (`crates/core/src/ring.rs:3110`):
+    /// Pins the load-bearing invariant for the `has_live_connection` filter
+    /// that `Ring::connection_maintenance` applies to swap candidates
+    /// (`evaluate_topology` in `crates/core/src/ring.rs`):
     /// once a `tx` has been
     /// registered against a peer, `has_live_connection(that_peer)` must
     /// remain `true` until the tx is explicitly cleared, even after the
     /// same `tx` is re-registered against another peer.
     ///
     /// Tightening this (`add_transaction` made rebind-safe in an earlier
     /// commit of #4164) caused `test_six_peer_contract_lifecycle` to
-    /// diverge: topology saw a wider candidate-neighbor set and made a
-    /// different RemoveConnections decision, breaking a CRDT broadcast
-    /// chain. See the topology-coupling note in
-    /// `LiveTransactionTracker::add_transaction`'s rustdoc.
+    /// diverge: topology, which then used the filter for removals too, saw a
+    /// wider candidate-neighbor set and made a different RemoveConnections
+    /// decision, breaking a CRDT broadcast chain. See the topology-coupling
+    /// note in `LiveTransactionTracker::add_transaction`'s rustdoc.
     #[test]
     fn add_transaction_rebind_preserves_old_peer_has_live_connection() {
         let tracker = LiveTransactionTracker::new();
```

**File**: `crates/core/src/topology.rs` (modified, +82/-28)
```diff
@@ -438,6 +438,15 @@ impl TopologyManager {
         self.meter.report(attribution, resource, amount, at_time);
     }
 
+    /// When `source` was first reported, if it is still tracked. Test-only.
+    #[cfg(test)]
+    pub(crate) fn source_creation_time_for_test(
+        &self,
+        source: &AttributionSource,
+    ) -> Option<Instant> {
+        self.source_creation_times.get(source).copied()
+    }
+
     /// Outbound requests recorded for `peer` in the counter's window. Test-only.
     #[cfg(test)]
     pub(crate) fn outbound_request_count_for_test(&self, peer: &PeerKeyLocation) -> usize {
@@ -561,9 +570,18 @@ impl TopologyManager {
     /// below min_connections), bootstrap targets are used instead
     /// (`bootstrap_target_locations`). When own location is unknown, random targets
     /// are used as fallback.
+    ///
+    /// `neighbors` is every ring connection and `idle_neighbors` those that a
+    /// swap may replace (the caller leaves out peers with recent traffic,
+    /// unless every peer has some).
+    /// Removal always works from `neighbors`: a peer it cannot place on the
+    /// ring has no protection and only a default score, so leaving busy peers
+    /// out would make the nearest or a topology-critical one a likely victim.
+    /// Swaps and new targets look only at `idle_neighbors`.
     pub(crate) fn adjust_topology(
         &mut self,
-        neighbor_locations: &BTreeMap<Location, Vec<Connection>>,
+        neighbors: &BTreeMap<Location, Vec<Connection>>,
+        idle_neighbors: &BTreeMap<Location, Vec<Connection>>,
         my_location: &Option<Location>,
         at_time: Instant,
         current_connections: usize,
@@ -575,7 +593,7 @@ impl TopologyManager {
             // With 5+ connections, use gap-based targeting mixed with random
             // Kleinberg samples (see sample_targets)
             if current_connections >= DENSITY_SELECTION_THRESHOLD {
-                let locations = Self::sample_targets(my_location, neighbor_locations, needed);
+                let locations = Self::sample_targets(my_location, idle_neighbors, needed);
                 return TopologyAdjustment::AddConnections(locations);
             }
 
@@ -626,12 +644,7 @@ impl TopologyManager {
                 "Above max connections, removing"
             );
             self.update_connection_acquisition_strategy(ConnectionAcquisitionStrategy::Slow);
-            Ok(self.select_connections_to_remove(
-                &resource_type,
-                at_time,
-                my_location,
-                neighbor_locations,
-            ))
+            Ok(self.select_connections_to_remove(&resource_type, at_time, my_location, neighbors))
         } else if usage_proportion < increase_usage_if_below {
             // Cap growth: low bandwidth above this threshold likely reflects low
             // demand (few contract operations), not insufficient connections.
@@ -654,7 +667,7 @@ impl TopologyManager {
                     "Resource usage below threshold, adding connection"
                 );
                 self.update_connection_acquisition_strategy(ConnectionAcquisitionStrategy::Fast);
-                let locations = Self::sample_targets(my_location, neighbor_locations, 1);
+                let locations = Self::sample_targets(my_location, idle_neighbors, 1);
                 Ok(TopologyAdjustment::AddConnections(locations))
             }
         } else if usage_proportion > decrease_usage_if_above {
@@ -676,7 +689,7 @@ impl TopologyManager {
                     &resource_type,
                     at_time,
                     my_location,
-                    neighbor_locations,
+                    neighbors,
                 ))
             }
         } else {
@@ -690,13 +703,13 @@ impl TopologyManager {
             if matches!(adj, TopologyAdjustment::NoChange) {
                 if let Some(peer) = select_fallback_peer_to_drop(
                     self.nn_lattice_active(),
-                    neighbor_locations,
+                    neighbors,
                     my_location,
                     &self.lossy_peers,
                 ) {
                     let unpreferred = select_fallback_peer_to_drop(
                         self.nn_lattice_active(),
-                        neighbor_locations,
+                        neighbors,
                         my_location,
                         &[],
                     );
@@ -729,8 +742,7 @@ impl TopologyManager {
         // override it — the node already has min_connections so the swap's
         // topology improvement is more valuable than growing beyond min.
         if !suppress_swap && !matches!(adj, TopologyAdjustment::RemoveConnections(_)) {
-            let swap =
-                self.maybe_swap_connection(my_location, neighbor_locations, current_connections);
+            let swap = self.maybe_swap_connection(my_location, idle_neighbors, current_connections);
             if !matches!(swap, TopologyAdj
```

---

### Incident Patch 2: `2b4981b2` (2026-12-30)
**Commit Message**: fix(update): share relayed states and track senders of rejected deltas (#7047)

**File**: `crates/core/src/contract.rs` (modified, +24/-15)
```diff
@@ -49,7 +49,7 @@ pub(crate) use handler::{
     BundleKeyKind, ClientResponsesReceiver, ClientResponsesSender, ContractHandler,
     ContractHandlerChannel, ContractHandlerEvent, ImportBundle, ImportTargetScope,
     NetworkContractHandler, PutOrigin, RedactedToken, SenderHalve, SessionMessage,
-    StashedResponder, StoreResponse, WaitingResolution, WaitingTransaction,
+    StashedResponder, StoreResponse, UpdateInput, WaitingResolution, WaitingTransaction,
     client_responses_channel, contract_handler_channel,
     in_memory::{
         MemoryContractHandler, MockWasmContractHandler, MockWasmHandlerBuilder,
@@ -8063,11 +8063,17 @@ where
             mut related_contracts,
         } => {
             let update_value: Either<WrappedState, StateDelta<'static>> = match data {
-                freenet_stdlib::prelude::UpdateData::State(state) => {
+                UpdateInput::State(state) => Either::Left(state),
+                UpdateInput::Other(freenet_stdlib::prelude::UpdateData::State(state)) => {
                     Either::Left(WrappedState::from(state.into_bytes()))
                 }
-                freenet_stdlib::prelude::UpdateData::Delta(delta) => Either::Right(delta),
-                freenet_stdlib::prelude::UpdateData::StateAndDelta { state, .. } => {
+                UpdateInput::Other(freenet_stdlib::prelude::UpdateData::Delta(delta)) => {
+                    Either::Right(delta)
+                }
+                UpdateInput::Other(freenet_stdlib::prelude::UpdateData::StateAndDelta {
+                    state,
+                    ..
+                }) => {
                     // Prefer the full state — it's authoritative and avoids
                     // an extra delta-merge round trip in the executor. The
                     // delta is dropped because `upsert_contract_state` only
@@ -8080,11 +8086,11 @@ where
                     // `Delta` directly.
                     Either::Left(WrappedState::from(state.into_bytes()))
                 }
-                freenet_stdlib::prelude::UpdateData::RelatedStateAndDelta {
+                UpdateInput::Other(freenet_stdlib::prelude::UpdateData::RelatedStateAndDelta {
                     related_to,
                     state,
                     delta,
-                } => {
+                }) => {
                     // Bundle the related contract's state into
                     // `related_contracts` so the executor's
                     // related-state-injection bridge surfaces it to the
@@ -8098,8 +8104,10 @@ where
                     inject_related_state(&mut related_contracts, related_to, state);
                     Either::Right(delta)
                 }
-                freenet_stdlib::prelude::UpdateData::RelatedState { .. }
-                | freenet_stdlib::prelude::UpdateData::RelatedDelta { .. } => {
+                UpdateInput::Other(
+                    freenet_stdlib::prelude::UpdateData::RelatedState { .. }
+                    | freenet_stdlib::prelude::UpdateData::RelatedDelta { .. },
+                ) => {
                     // These variants carry a payload only for a related
                     // contract, with no main-contract state or delta. The
                     // runtime's `RequestRelated → GET → re-update` flow
@@ -8132,7 +8140,7 @@ where
                 // Reject unknown future variants explicitly instead of
                 // panicking the executor task; the producer at the edge
                 // should validate variants before routing them here.
-                _ => {
+                UpdateInput::Other(_) => {
                     let err = ExecutorError::other(anyhow::anyhow!(
                         "Unknown UpdateData variant reached \
                          ContractHandlerEvent::UpdateQuery; add explicit \
@@ -11146,7 +11154,7 @@ mod tests {
             &mut rcv_halve,
             ContractHandlerEvent::UpdateQuery {
                 key,
-                data: UpdateData::Delta(StateDelta::from(vec![1])),
+                data: UpdateData::Delta(StateDelta::from(vec![1])).into(),
                 related_contracts: RelatedContracts::default(),
             },
         )
@@ -11255,7 +11263,7 @@ mod tests {
             &mut rcv_halve,
             ContractHandlerEvent::UpdateQuery {
                 key,
-                data: UpdateData::Delta(StateDelta::from(vec![1])),
+                data: UpdateData::Delta(StateDelta::from(vec![1])).into(),
                 related_contracts: RelatedContracts::default(),
             },
         )
@@ -11366,7 +11374,7 @@ mod tests {
     ) -> ContractHandlerEvent {
         let event = ContractHandlerEvent::UpdateQuery {
             key,
-            data,
+            data: data.into(),
             related_contracts,
         };
         // Run the sender concurrently with the handler-side dispatch via
@@ -13517,7 +13525,7 @@ mod hol_4391_tests {
             Duration::from_secs(5),
             send.send_to_handler(Contr
```

**File**: `crates/core/src/contract/fair_queue.rs` (modified, +2/-1)
```diff
@@ -1829,7 +1829,8 @@ mod tests {
                 "UpdateQuery",
                 ContractHandlerEvent::UpdateQuery {
                     key,
-                    data: UpdateData::Delta(freenet_stdlib::prelude::StateDelta::from(vec![2])),
+                    data: UpdateData::Delta(freenet_stdlib::prelude::StateDelta::from(vec![2]))
+                        .into(),
                     related_contracts: RelatedContracts::default(),
                 },
             ),
```

**File**: `crates/core/src/contract/handler.rs` (modified, +60/-3)
```diff
@@ -1635,6 +1635,63 @@ impl PutOrigin {
     }
 }
 
+/// What a [`ContractHandlerEvent::UpdateQuery`] applies.
+///
+/// A full state travels as a [`WrappedState`], whose bytes are shared: the
+/// operation that sent it keeps a reference (telemetry, forwarding, fallback)
+/// without a second copy of a state that can be tens of MiB. Everything else
+/// stays an [`UpdateData`].
+pub(crate) enum UpdateInput {
+    State(WrappedState),
+    Other(UpdateData<'static>),
+}
+
+impl UpdateInput {
+    /// The full state being applied, if this carries one. Shares the bytes.
+    pub(crate) fn full_state(&self) -> Option<WrappedState> {
+        match self {
+            Self::State(state) => Some(state.clone()),
+            Self::Other(_) => None,
+        }
+    }
+}
+
+impl From<WrappedState> for UpdateInput {
+    fn from(state: WrappedState) -> Self {
+        Self::State(state)
+    }
+}
+
+impl From<UpdateData<'static>> for UpdateInput {
+    /// Moves the bytes, never copies them. `StateAndDelta` becomes its state:
+    /// the handler applies only that (see its `StateAndDelta` arm).
+    fn from(data: UpdateData<'static>) -> Self {
+        #[allow(
+            clippy::wildcard_enum_match_arm,
+            reason = "`UpdateData` is #[non_exhaustive], and every variant without a full state is passed on unchanged"
+        )]
+        match data {
+            UpdateData::State(state) | UpdateData::StateAndDelta { state, .. } => {
+                Self::State(WrappedState::from(state.into_bytes()))
+            }
+            other => Self::Other(other),
+        }
+    }
+}
+
+impl std::fmt::Debug for UpdateInput {
+    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
+        use crate::util::bounded_debug::{BytesPreview, UpdateDataSummary};
+        match self {
+            Self::State(state) => f
+                .debug_tuple("State")
+                .field(&BytesPreview(state.as_ref()))
+                .finish(),
+            Self::Other(data) => UpdateDataSummary(data).fmt(f),
+        }
+    }
+}
+
 pub(crate) enum ContractHandlerEvent {
     DelegateRequest {
         req: DelegateRequest<'static>,
@@ -1738,7 +1795,7 @@ pub(crate) enum ContractHandlerEvent {
     /// Updates a supposedly existing contract in this node
     UpdateQuery {
         key: ContractKey,
-        data: UpdateData<'static>,
+        data: UpdateInput,
         related_contracts: RelatedContracts<'static>,
     },
     /// The response to an update query
@@ -1855,7 +1912,7 @@ impl std::fmt::Debug for ContractHandlerEvent {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
         use crate::util::bounded_debug::{
             BytesPreview, DelegateRequestSummary, OptBytesPreview, OptContractContainerSummary,
-            RelatedContractsSummary, SliceCount, UpdateDataSummary,
+            RelatedContractsSummary, SliceCount,
         };
         match self {
             Self::DelegateRequest {
@@ -1966,7 +2023,7 @@ impl std::fmt::Debug for ContractHandlerEvent {
             } => f
                 .debug_struct("UpdateQuery")
                 .field("key", key)
-                .field("data", &UpdateDataSummary(data))
+                .field("data", data)
                 .field(
                     "related_contracts",
                     &RelatedContractsSummary(related_contracts),
```

**File**: `crates/core/src/node.rs` (modified, +1/-1)
```diff
@@ -6192,7 +6192,7 @@ async fn handle_interest_sync_message(
             match op_manager
                 .notify_contract_handler(ContractHandlerEvent::UpdateQuery {
                     key,
-                    data: update_data,
+                    data: update_data.into(),
                     related_contracts: Default::default(),
                 })
                 .await
```

**File**: `crates/core/src/node/network_bridge/broadcast_payload_mix.rs` (modified, +1/-1)
```diff
@@ -3280,7 +3280,7 @@ mod tests {
             .find("record_apply(origin,false)")
             .expect("no-change record not found");
         let fallback_err_pos = collapsed
-            .find("Cannotextractstatefromdelta-onlyUpdateData")
+            .find("UpdateNoChange:nostoredstate")
             .expect("state-recovery fallback not found");
         assert!(
             no_change_pos < fallback_err_pos,
```

**File**: `crates/core/src/operations/route_attempt.rs` (modified, +1/-1)
```diff
@@ -1371,7 +1371,7 @@ pub(crate) mod driver_test_support {
                     }
                     ContractHandlerEvent::UpdateQuery {
                         key,
-                        data: UpdateData::Delta(delta),
+                        data: crate::contract::UpdateInput::Other(UpdateData::Delta(delta)),
                         ..
                     } if update_mergers().contains(&node_id) => {
                         let merged = {
```

**File**: `crates/core/src/operations/update.rs` (modified, +114/-121)
```diff
@@ -24,7 +24,7 @@ pub(crate) use self::messages::{
     BroadcastStreamingPayload, BroadcastStreamingPayloadRef, UpdateMsg, UpdateStreamingPayload,
 };
 use super::OpError;
-use crate::contract::{ContractHandlerEvent, ExecutorError, StoreResponse};
+use crate::contract::{ContractHandlerEvent, ExecutorError, StoreResponse, UpdateInput};
 use crate::message::{NodeEvent, Transaction};
 use crate::node::OpManager;
 use crate::ring::PeerKeyLocation;
@@ -1208,7 +1208,7 @@ async fn contract_summary_or_empty(
 pub(crate) async fn update_contract(
     op_manager: &OpManager,
     key: ContractKey,
-    update_data: UpdateData<'static>,
+    update_data: impl Into<UpdateInput>,
     related_contracts: RelatedContracts<'static>,
     priority: crate::contract::Priority,
     origin: crate::node::ApplyOrigin,
@@ -1224,35 +1224,18 @@ pub(crate) async fn update_contract(
         covered,
     );
 
-    let previous_state = match notify_contract_handler_for_priority(
-        op_manager,
-        ContractHandlerEvent::GetQuery {
-            instance_id: *key.id(),
-            return_contract_code: false,
-        },
-        priority,
-    )
-    .await
-    {
-        Ok(ContractHandlerEvent::GetResponse {
-            response: Ok(StoreResponse { state, .. }),
-            ..
-        }) => state,
-        Ok(other) => {
-            tracing::trace!(%other, %key, "Unexpected get response while preparing update summary");
-            None
-        }
-        Err(err) => {
-            tracing::debug!(%key, %err, "Failed to fetch existing contract state before update");
-            None
-        }
-    };
+    // Kept only for the `UpdateNoChange` fallback below, and shared with the
+    // query, so this adds no copy of the state. Nothing is read from the store
+    // up front either: a relay driver can wait in the handler's queue, and
+    // would hold that state for as long as it waits.
+    let update_data = update_data.into();
+    let incoming_state = update_data.full_state();
 
     match notify_contract_handler_for_priority(
         op_manager,
         ContractHandlerEvent::UpdateQuery {
             key,
-            data: update_data.clone(),
+            data: update_data,
             related_contracts,
         },
         priority,
@@ -1334,97 +1317,68 @@ pub(crate) async fn update_contract(
             // apply happened, so an early error there must not silently drop
             // this arm from the denominator.
             op_manager.payload_mix.record_apply(origin, false);
-            // Helper to extract state from UpdateData variants that contain state
-            fn extract_state_from_update_data(
-                update_data: &UpdateData<'static>,
-            ) -> Option<WrappedState> {
-                match update_data {
-                    UpdateData::State(s) => Some(WrappedState::from(s.clone().into_bytes())),
-                    UpdateData::StateAndDelta { state, .. }
-                    | UpdateData::RelatedState { state, .. }
-                    | UpdateData::RelatedStateAndDelta { state, .. } => {
-                        Some(WrappedState::from(state.clone().into_bytes()))
-                    }
-                    UpdateData::Delta(_) | UpdateData::RelatedDelta { .. } => None,
-                    // `UpdateData` is `#[non_exhaustive]` since stdlib
-                    // 0.6.0. We can't materialize state from an unknown
-                    // variant, so return None and let the caller treat
-                    // it as "no state to extract."
-                    _ => None,
-                }
-            }
+            // Try to fetch current state from store (same priority as
+            // the rest of this update — keep the ClientLocal lane for a
+            // client UPDATE that CRDT-merges to no change; #4534).
+            let fetched = notify_contract_handler_for_priority(
+                op_manager,
+                ContractHandlerEvent::GetQuery {
+                    instance_id: *key.id(),
+                    return_contract_code: false,
+                },
+                priority,
+            )
+            .await
+            .map_err(OpError::from)
+            .and_then(|event| match event {
+                ContractHandlerEvent::GetResponse {
+                    response: Ok(StoreResponse { state, .. }),
+                    ..
+                } => Ok(state),
+                ContractHandlerEvent::GetResponse {
+                    response: Err(err), ..
+                } => Err(err.into()),
+                ContractHandlerEvent::DelegateRequest { .. }
+                | ContractHandlerEvent::DelegateResponse(_)
+                | ContractHandlerEvent::ExportUserSecrets { .. }
+                | ContractHandlerEvent::ExportUserSecretsResponse(_)
+                | ContractHandlerEvent::ImportSecrets { .. }
+                | ContractHandlerEvent::ImportSecretsResponse(_)
+                | ContractHandlerEvent::PutQuery { .. }
+              
```

**File**: `crates/core/src/operations/update/op_ctx_task.rs` (modified, +413/-23)
```diff
@@ -24,7 +24,7 @@ use freenet_stdlib::prelude::*;
 
 use crate::client_events::HostResult;
 use crate::config::{GlobalExecutor, GlobalRng};
-use crate::contract::{ContractHandlerEvent, StoreResponse};
+use crate::contract::{ContractHandlerEvent, StoreResponse, UpdateInput};
 use crate::message::{DeltaOrFullState, InterestMessage, NetMessage, NodeEvent, Transaction};
 use crate::node::OpManager;
 use crate::operations::OpError;
@@ -1466,7 +1466,7 @@ async fn drive_relay_request_update(
             } = match super::update_contract(
                 op_manager,
                 key,
-                UpdateData::State(State::from(value.clone())),
+                value.clone(),
                 // A related-contract map received from a peer is forwarded onward
                 // unchanged but not applied here.
                 RelatedContracts::default(),
@@ -1653,6 +1653,9 @@ pub(crate) enum DroppedBroadcastReason {
     /// Refused by the relay driver admission (`relay_admission`,
     /// ANT-2026-K0YQ8CG4) before any driver ran.
     RelayAdmission,
+    /// The transport refused the broadcast's stream, for example because the
+    /// sender's streams already waiting here fill its inbound allowance.
+    StreamRefused,
 }
 
 impl DroppedBroadcastReason {
@@ -1664,6 +1667,7 @@ impl DroppedBroadcastReason {
             DroppedBroadcastReason::RateLimited => "rate_limited",
             DroppedBroadcastReason::MergeBudget => "merge_budget",
             DroppedBroadcastReason::RelayAdmission => "relay_admission",
+            DroppedBroadcastReason::StreamRefused => "stream_refused",
         }
     }
 }
@@ -1672,7 +1676,7 @@ impl DroppedBroadcastReason {
 /// sender so it clears its poisoned summary cache of us and re-sends the change
 /// it believes we already have (#4857, #5510).
 ///
-/// Three distinct drops land here, and the reason they need the SAME repair is
+/// Several distinct drops land here, and the reason they need the SAME repair is
 /// the reason they are handled by one helper:
 ///
 /// - `ContractQueueFull` at the executor (#4857) — the delta / full state
@@ -1681,6 +1685,9 @@ impl DroppedBroadcastReason {
 ///   never even reached a driver.
 /// - Refusal by the per-contract merge budget in `node.rs` (#6190), likewise
 ///   before any driver ran.
+/// - Refusal of the broadcast's stream by the transport. The stream stays
+///   charged to the sender until its merge ends, so a slow handler shows up
+///   here as well as in its own queue.
 ///
 /// `reason` distinguishes them in telemetry; see `DroppedBroadcastReason`.
 ///
@@ -2258,6 +2265,46 @@ fn seed_sender_summary_from_broadcast(
     )
 }
 
+/// `sender_summary_bytes` as the rest of a streamed broadcast may use it:
+/// emptied when it is longer than any summary of `key` the interest table
+/// would store for a neighbour (`contract_summary_cap`).
+///
+/// Empty already means "no usable summary" (see
+/// [`seed_sender_summary_from_broadcast`]), so the update itself still
+/// applies; only its oversized summary is not held through the merge. The
+/// interest table still sees the summary first, because refusing it there also
+/// clears the sender's previous one, which no longer describes what it holds.
+fn usable_sender_summary(
+    op_manager: &OpManager,
+    key: &ContractKey,
+    sender_summary_bytes: Vec<u8>,
+    sender_addr: SocketAddr,
+) -> Vec<u8> {
+    let cap = op_manager.interest_manager.neighbour_summary_len_cap(key);
+    if sender_summary_bytes.len() as u64 <= cap {
+        return sender_summary_bytes;
+    }
+    tracing::debug!(
+        contract = %key,
+        summary_bytes = sender_summary_bytes.len(),
+        cap,
+        "Streamed broadcast carried an oversized sender summary; ignoring the summary"
+    );
+    if let Some(sender) = op_manager
+        .ring
+        .connection_manager
+        .get_peer_by_addr(sender_addr)
+    {
+        op_manager.interest_manager.upsert_peer_summary_from(
+            key,
+            &crate::ring::PeerKey::from(sender.pub_key().clone()),
+            StateSummary::from(sender_summary_bytes),
+            crate::ring::interest::SummaryPopulationSource::InboundBroadcast,
+        );
+    }
+    Vec::new()
+}
+
 /// Count a receiver-side skip of an inbound broadcast (dedup, already
 /// applied, merge backoff) in the per-contract propagation summary (#6143),
 /// which tracks the contract only if this node hosts it.
@@ -2542,7 +2589,7 @@ async fn drive_relay_broadcast_to(
     }
 
     // ── Step 3c: telemetry (broadcast received, only after skip gates) ────
-    let state_for_telemetry = WrappedState::from(payload_bytes.clone());
+    let state_for_telemetry = WrappedState::from(payload_bytes);
     if let Some(requester_pkl) = op_manager
         .ring
         .connection_manager
@@ -2559,10 +2606,13 @@ async fn drive_relay_broadcast_to(
         }
     }
 
+    // A full state is shared with the merge, not copied.
     let update_data = if is_delta {
-  
```

---

### Incident Patch 3: `2a2601af` (2026-12-30)
**Commit Message**: fix(operations): align relay CONNECT and reply handling across ops (#7048)

**File**: `.claude/rules/operations.md` (modified, +21/-3)
```diff
@@ -114,8 +114,13 @@ WHEN adding or changing a site where a GET/PUT/SUBSCRIBE attempt resolves
     read it from the per-attempt `AttemptHopRegistry` slot (the loopback relay
     fills it). No recorded hop → no event, success or failure. The driver's
     `current_target` is a guess.
-  → A local callback drop (`NotificationError`), a disconnect of some other
-    peer, and an unexpected reply blame nobody — on originators AND relays.
+  → A local callback drop (`NotificationError`) and a disconnect of some other
+    peer blame nobody, on originators AND relays. An unexpected reply (no
+    answer to the request, e.g. a `Found` without state) counts as a failed
+    attempt: the originator labels the recorded hop `WrongReply` and tries
+    the next peer. It can blame the hop because `dispatch::waiter_for_message`
+    passes a driver only messages of its own operation from peers this node
+    asked. A relay and a `FetchCode` wait still blame nobody for one.
   → SUBSCRIBE renewals: the originator labels neither its timeouts (its
     clamped renewal budget, not the peer) nor NotFounds (structural: the
     renewer hosts the contract and sits in the visited bloom). A RELAY
@@ -350,6 +355,14 @@ relay and 64 background events, so a client event reaches the
 picks the lane: a node-originated burst tagged `NetworkRelay` competes with
 peers' requests for relay-lane room.
 
+Relay CONNECT drivers take a permit from a second instance of the same bound,
+`OpManager::relay_connect_admission`, and hold it until the driver exits (a
+refusal is answered `Rejected`). It is separate because a CONNECT driver waits
+up to `OPERATION_TTL` on its downstream hop and never uses the relay lane, and
+its per-source cap is higher (`CONNECT_PER_SOURCE_CAP`) because a gateway
+relays all its joiners under one address. The driver ends when its transaction
+times out or when it has run for `OPERATION_TTL`, whichever is first.
+
 Relay drivers bound the relay lane per peer. `start_relay_get`,
 `start_relay_put`, `start_relay_put_streaming`, `start_relay_probe`,
 `start_relay_probe_reconcile`, `start_relay_subscribe`,
@@ -812,7 +825,12 @@ Pins (source-scrape, fail the build on regression):
 
 A message for a waiting transaction reaches the waiter only if it comes from
 a peer this node sent a request awaiting a reply for that transaction to
-(`dispatch::waiter_for_message`, `EventListenerState::reply_sources`). The
+(`dispatch::waiter_for_message`, `EventListenerState::reply_sources`), and only
+if it is a message of the transaction's own operation. One exception: a relay's
+CONNECT driver also takes a `ConnectFailed` from the peer that sent it the
+request, as `WaiterReply::UpstreamConnectFailed`. Only that one may count
+against an acceptor; the same message from a downstream hop is that hop's own
+failure to re-route. The
 peers are recorded in the `OutboundMessageWithTarget` arm, which every
 outbound message passes, and kept per transaction rather than per waiter, so a
 retry that reuses the transaction for another peer still accepts a late reply
```

**File**: `crates/core/CLAUDE.md` (modified, +2/-1)
```diff
@@ -63,7 +63,8 @@ All five relay drivers share the per-node dedup gate pattern
 (`active_relay_{get,update,put,subscribe,connect}_txs`) and the
 `Relay*InflightGuard` RAII. CONNECT relay's admission RAII guard is
 scoped to the initial-actions block (NOT held across the recv loop)
-to avoid admission slot starvation under load. UPDATE is
+to avoid admission slot starvation under load; its per-source
+`relay_connect_admission` permit IS held until the driver exits. UPDATE is
 fire-and-forget end-to-end (except that a client UPDATE on a node missing
 the contract waits for the originator auto-fetch and re-applies, #5809);
 the others share `op_ctx.rs::drive_retry_loop`.
```

**File**: `crates/core/src/node.rs` (modified, +84/-4)
```diff
@@ -1666,6 +1666,26 @@ where
                     | connect::ConnectMsg::ObservedAddress { .. }
                     | connect::ConnectMsg::ConnectFailed { .. }
             ) {
+                if let connect::ConnectMsg::ConnectFailed {
+                    id,
+                    failed_acceptor_addr,
+                } = op
+                    && source_addr.is_some()
+                    && source_addr == op_manager.relay_connect_upstream(id)
+                    && let Some(driver) = pending_op_result.as_ref()
+                {
+                    let report = crate::node::WaiterReply::UpstreamConnectFailed {
+                        failed_acceptor: *failed_acceptor_addr,
+                    };
+                    if let Err(err) = driver.try_send(report) {
+                        tracing::debug!(
+                            %err,
+                            tx_id = %id,
+                            "CONNECT relay: failed-acceptor report dropped (driver gone or channel full)"
+                        );
+                    }
+                    return Ok(());
+                }
                 let forwarded_op = fill_connect_response_acceptor_addr(op.clone(), source_addr);
                 if try_forward_driver_reply(
                     pending_op_result.as_ref(),
@@ -11096,7 +11116,10 @@ mod tests {
                 .expect("helper should forward the reply to the callback");
             match received {
                 crate::node::WaiterReply::Reply(msg) => assert_eq!(*msg.id(), expected_id),
-                other => panic!("expected WaiterReply::Reply, got: {other:?}"),
+                other @ (crate::node::WaiterReply::PeerDisconnected { .. }
+                | crate::node::WaiterReply::UpstreamConnectFailed { .. }) => {
+                    panic!("expected WaiterReply::Reply, got: {other:?}")
+                }
             }
         }
 
@@ -11449,7 +11472,10 @@ mod tests {
 
             match rx.try_recv().expect("Response should be in channel") {
                 crate::node::WaiterReply::Reply(msg) => assert_eq!(*msg.id(), sub_tx),
-                other => panic!("expected WaiterReply::Reply, got: {other:?}"),
+                other @ (crate::node::WaiterReply::PeerDisconnected { .. }
+                | crate::node::WaiterReply::UpstreamConnectFailed { .. }) => {
+                    panic!("expected WaiterReply::Reply, got: {other:?}")
+                }
             }
         }
 
@@ -11631,7 +11657,10 @@ mod tests {
 
             match rx.try_recv().expect("Response should be in channel") {
                 crate::node::WaiterReply::Reply(msg) => assert_eq!(*msg.id(), put_tx),
-                other => panic!("expected WaiterReply::Reply, got: {other:?}"),
+                other @ (crate::node::WaiterReply::PeerDisconnected { .. }
+                | crate::node::WaiterReply::UpstreamConnectFailed { .. }) => {
+                    panic!("expected WaiterReply::Reply, got: {other:?}")
+                }
             }
         }
 
@@ -11655,7 +11684,10 @@ mod tests {
                 .expect("ResponseStreaming should be in channel")
             {
                 crate::node::WaiterReply::Reply(msg) => assert_eq!(*msg.id(), put_tx),
-                other => panic!("expected WaiterReply::Reply, got: {other:?}"),
+                other @ (crate::node::WaiterReply::PeerDisconnected { .. }
+                | crate::node::WaiterReply::UpstreamConnectFailed { .. }) => {
+                    panic!("expected WaiterReply::Reply, got: {other:?}")
+                }
             }
         }
 
@@ -12242,6 +12274,54 @@ mod tests {
             drop(held);
         }
 
+        /// A relay's driver is told which side a `ConnectFailed` came from: the
+        /// peer that sent the request, or the hop it was forwarded to.
+        #[tokio::test(flavor = "current_thread", start_paused = true)]
+        async fn a_connect_failed_reaches_the_relay_driver_with_its_side() {
+            use crate::message::NetMessageV1;
+            use crate::node::WaiterReply;
+            use crate::operations::connect::ConnectMsg;
+            use crate::operations::route_attempt::driver_test_support::op_manager_with_peers;
+            use crate::operations::test_utils::MockNetworkBridge;
+            use crate::tracing::NetEventRegister;
+
+            let (op_manager, _rx, peers, _guards) =
+                op_manager_with_peers("connect-failed-side", 2).await;
+            let addr = |i: usize| peers[i].socket_addr().expect("peer addr");
+            let (upstream, hop) = (addr(0), addr(1));
+            let failed: std::net::SocketAddr = "203.0.113.60:5001".parse().unwrap();
+            let tx = Transaction::new::<ConnectMsg>();
+            op_manager.active_relay_connect_txs.insert(tx, upstream);
+
+            for (source, from_upstream) in [(upstream, true), (hop, false)] {
+                let (sender, mut driver) = tokio::sync::mpsc::channel(1);
+                let mut listener: Box<d
```

**File**: `crates/core/src/node/network_bridge.rs` (modified, +6/-0)
```diff
@@ -276,6 +276,12 @@ pub(crate) enum WaiterReply {
     /// The peer this op was awaiting was pruned before it replied; the
     /// driver should advance to another route.
     PeerDisconnected { peer: SocketAddr },
+    /// Relay CONNECT only: the peer that sent this node the request reports
+    /// that the joiner could not reach `failed_acceptor`. The same message
+    /// from the hop the request was forwarded to arrives as a `Reply`: only
+    /// the joiner's side learns that an acceptor failed, so only this one
+    /// counts against the acceptor.
+    UpstreamConnectFailed { failed_acceptor: SocketAddr },
 }
 
 pub(crate) type OpExecutionPayload = (Sender<WaiterReply>, NetMessage, Option<SocketAddr>);
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc.rs` (modified, +103/-10)
```diff
@@ -9500,7 +9500,7 @@ pub(crate) mod tests {
         record_request_target(&mut state, &rejected, upstream, now);
 
         for source in [upstream, other] {
-            let cb = waiter_for_message(&state, &rejected, Some(source));
+            let cb = waiter_for_message(&state, &rejected, Some(source), None);
             assert!(cb.is_none(), "{source}: no request went there");
             assert!(!crate::node::try_forward_driver_reply(
                 cb.as_ref(),
@@ -9510,11 +9510,11 @@ pub(crate) mod tests {
         }
         assert!(rx.try_recv().is_err(), "nothing reached the waiter");
         assert!(
-            waiter_for_message(&state, &rejected, None).is_some(),
+            waiter_for_message(&state, &rejected, None, None).is_some(),
             "local"
         );
 
-        let cb = waiter_for_message(&state, &rejected, Some(downstream));
+        let cb = waiter_for_message(&state, &rejected, Some(downstream), None);
         assert!(crate::node::try_forward_driver_reply(
             cb.as_ref(),
             rejected.clone(),
@@ -9525,15 +9525,105 @@ pub(crate) mod tests {
             "the reply from the peer the request went to reached the waiter"
         );
 
-        // A joiner reports a failed acceptor upstream, from the side the
-        // request came from, so it is passed on from a peer no request went to.
+        // A joiner reports a failed acceptor along the path the request came,
+        // so it is passed on from the peer that sent this node the request, and
+        // from a peer this node asked, but from no other.
         let failed = crate::message::NetMessage::V1(crate::message::NetMessageV1::Connect(
             crate::operations::connect::ConnectMsg::ConnectFailed {
                 id: tx,
                 failed_acceptor_addr: other,
             },
         ));
-        assert!(waiter_for_message(&state, &failed, Some(upstream)).is_some());
+        let passed = |source, connect_upstream| {
+            waiter_for_message(&state, &failed, Some(source), connect_upstream).is_some()
+        };
+        assert!(passed(upstream, Some(upstream)));
+        assert!(passed(downstream, Some(upstream)));
+        assert!(!passed(other, Some(upstream)), "not on the request's path");
+        assert!(!passed(other, None), "this node relays no such CONNECT");
+        assert!(
+            waiter_for_message(&state, &rejected, Some(upstream), Some(upstream)).is_none(),
+            "only a ConnectFailed comes from upstream"
+        );
+    }
+
+    /// A waiting driver is passed the messages of its transaction's operation.
+    #[tokio::test]
+    async fn a_waiter_takes_only_messages_of_its_own_operation() {
+        use super::dispatch::{
+            install_pending_op_callback, record_request_target, waiter_for_message,
+        };
+        use crate::dev_tool::Transaction;
+        use crate::message::{NetMessage, NetMessageV1, TransactionType};
+        use crate::operations::connect::ConnectMsg;
+        use crate::operations::get::{GetMsg, GetMsgResult};
+        use crate::operations::put::PutMsg;
+        use crate::operations::subscribe::{SubscribeMsg, SubscribeMsgResult};
+
+        let peer: std::net::SocketAddr = "203.0.113.53:5001".parse().unwrap();
+        let instance_id = freenet_stdlib::prelude::ContractInstanceId::new([7u8; 32]);
+        let replies = |id: Transaction| {
+            [
+                (
+                    TransactionType::Get,
+                    NetMessage::from(GetMsg::Response {
+                        id,
+                        instance_id,
+                        result: GetMsgResult::NotFound,
+                        hop_count: 1,
+                    }),
+                ),
+                (
+                    TransactionType::Put,
+                    NetMessage::from(PutMsg::Error {
+                        id,
+                        cause: "no".to_string(),
+                    }),
+                ),
+                (
+                    TransactionType::Subscribe,
+                    NetMessage::from(SubscribeMsg::Response {
+                        id,
+                        instance_id,
+                        result: SubscribeMsgResult::NotFound,
+                        hop_count: 1,
+                    }),
+                ),
+                (
+                    TransactionType::Connect,
+                    connect_request_and_rejection(id).1,
+                ),
+                (
+                    TransactionType::Connect,
+                    NetMessage::V1(NetMessageV1::Connect(ConnectMsg::ConnectFailed {
+                        id,
+                        failed_acceptor_addr: peer,
+                    })),
+                ),
+            ]
+        };
+        for tx in [
+            Transaction::new::<GetMsg>(),
+            Transaction::new::<PutMsg>(),
+            Transaction::new::<SubscribeMsg>(),
+            Transaction::new::<ConnectMsg>(),
+        ] {
+  
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/dispatch.rs` (modified, +48/-15)
```diff
@@ -144,7 +144,8 @@ impl P2pConnManager {
             tx_type = %msg.id().transaction_type()
         );
 
-        let pending_op_result = waiter_for_message(state, &msg, source_addr);
+        let connect_upstream = op_manager.relay_connect_upstream(msg.id());
+        let pending_op_result = waiter_for_message(state, &msg, source_addr, connect_upstream);
 
         GlobalExecutor::spawn(
             process_message_decoupled(
@@ -538,23 +539,39 @@ pub(super) fn sweep_client_waiters(state: &mut EventListenerState, now: Instant)
 /// The waiting driver `msg` from `source` is passed to, if any.
 ///
 /// A reply from a remote peer reaches the driver only if this node sent a
-/// request for the transaction to that peer ([`ReplySources`]). Anything else
-/// for the transaction is handled as if no driver were waiting. A message with
-/// no source was produced by this node; a transaction no request was recorded
-/// for is not checked; nor is a message that does not answer a request this
-/// node sent (see [`answers_a_sent_request`]).
+/// request for the transaction to that peer ([`ReplySources`]). One message also
+/// comes from the other side: a joiner reports an acceptor it could not reach
+/// (`ConnectMsg::ConnectFailed`) along the path its request came, so a relay's
+/// driver takes that from `connect_upstream`, the peer that sent this node the
+/// CONNECT request (`None`: this node is not relaying the transaction).
+/// Anything else for the transaction is handled as if no driver were waiting. A
+/// message with no source was produced by this node; a transaction no request
+/// was recorded for is not checked.
+///
+/// Every driver waits on a transaction of its own operation, so only messages of
+/// that operation are passed on.
 pub(super) fn waiter_for_message(
     state: &EventListenerState,
     msg: &NetMessage,
     source: Option<SocketAddr>,
+    connect_upstream: Option<SocketAddr>,
 ) -> Option<Sender<WaiterReply>> {
     let tx = msg.id();
     let sender = state.pending_op_results.get(tx)?;
-    if !answers_a_sent_request(msg) {
-        return Some(sender.clone());
+    if !operation_matches_transaction(msg) {
+        tracing::debug!(
+            %tx,
+            ?source,
+            tx_type = ?tx.transaction_type(),
+            %msg,
+            "Message for a waiting transaction of another operation; not passed \
+             to the waiting driver"
+        );
+        return None;
     }
     if let (Some(source), Some(sources)) = (source, state.reply_sources.get(tx)) {
-        if !sources.contains(&source) {
+        let from_upstream = is_connect_failed(msg) && connect_upstream == Some(source);
+        if !from_upstream && !sources.contains(&source) {
             tracing::debug!(
                 %tx,
                 %source,
@@ -567,12 +584,28 @@ pub(super) fn waiter_for_message(
     Some(sender.clone())
 }
 
-/// Whether `msg` comes back from a peer this node sent a request to. A
-/// `ConnectMsg::ConnectFailed` does not: a joiner sends it upstream, along the
-/// path its request came, to report an acceptor it could not reach, so it
-/// reaches a relay's waiter from the peer that sent the relay the request.
-fn answers_a_sent_request(msg: &NetMessage) -> bool {
-    !matches!(
+/// Whether `msg` belongs to the operation its transaction id was made for.
+fn operation_matches_transaction(msg: &NetMessage) -> bool {
+    let NetMessage::V1(v1) = msg;
+    let operation = match v1 {
+        NetMessageV1::Connect(_) => TransactionType::Connect,
+        NetMessageV1::Put(_) => TransactionType::Put,
+        NetMessageV1::Get(_) => TransactionType::Get,
+        NetMessageV1::Subscribe(_) => TransactionType::Subscribe,
+        NetMessageV1::Update(_) => TransactionType::Update,
+        // Carries nothing but the transaction.
+        NetMessageV1::Aborted(_) => return true,
+        // Belong to no transaction.
+        NetMessageV1::NeighborHosting { .. }
+        | NetMessageV1::InterestSync { .. }
+        | NetMessageV1::ReadyState { .. }
+        | NetMessageV1::SubscribeHint(_) => return false,
+    };
+    msg.id().transaction_type() == operation
+}
+
+fn is_connect_failed(msg: &NetMessage) -> bool {
+    matches!(
         msg,
         NetMessage::V1(NetMessageV1::Connect(
             crate::operations::connect::ConnectMsg::ConnectFailed { .. }
```

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +19/-0)
```diff
@@ -429,6 +429,13 @@ pub(crate) struct OpManager {
     /// [`crate::operations::relay_admission`].
     pub(crate) relay_driver_admission:
         Arc<crate::operations::relay_admission::RelayDriverAdmission>,
+    /// The bound on relay CONNECT drivers (`CONNECT_PER_SOURCE_CAP` per
+    /// source), counted apart from [`Self::relay_driver_admission`]: one lives up
+    /// to `OPERATION_TTL` waiting on its downstream hop and submits nothing to
+    /// the contract handler, so joins and contract requests must not use up
+    /// each other's share.
+    pub(crate) relay_connect_admission:
+        Arc<crate::operations::relay_admission::RelayDriverAdmission>,
     /// Same role as `active_relay_get_txs` but for PUT relay. PUT
     /// relay has req/response semantics like GET (but forwards once
     /// — no per-hop retry), so amplification risk is comparable.
@@ -557,6 +564,7 @@ impl Clone for OpManager {
             recent_relay_update_requests: self.recent_relay_update_requests.clone(),
             relay_put_stream_admission: self.relay_put_stream_admission.clone(),
             relay_driver_admission: self.relay_driver_admission.clone(),
+            relay_connect_admission: self.relay_connect_admission.clone(),
             active_relay_put_txs: self.active_relay_put_txs.clone(),
             related_fetches: self.related_fetches.clone(),
             active_relay_subscribe_txs: self.active_relay_subscribe_txs.clone(),
@@ -572,6 +580,14 @@ impl Clone for OpManager {
     }
 }
 
+impl OpManager {
+    /// The peer that sent this node the CONNECT request `tx`, while a relay
+    /// driver runs for it.
+    pub(crate) fn relay_connect_upstream(&self, tx: &Transaction) -> Option<SocketAddr> {
+        self.active_relay_connect_txs.get(tx).map(|addr| *addr)
+    }
+}
+
 /// RAII guard counting client-originated drivers in flight.
 ///
 /// Construct via [`OpManager::client_op_guard`] at the start of each
@@ -1154,6 +1170,9 @@ impl OpManager {
             relay_driver_admission: Arc::new(
                 crate::operations::relay_admission::RelayDriverAdmission::new(),
             ),
+            relay_connect_admission: Arc::new(
+                crate::operations::relay_admission::RelayDriverAdmission::for_connect(),
+            ),
             active_relay_put_txs,
             related_fetches: Arc::new(crate::contract::related_fetch::RelatedFetches::default()),
             active_relay_subscribe_txs,
```

**File**: `crates/core/src/operations/connect.rs` (modified, +3/-0)
```diff
@@ -1729,6 +1729,9 @@ impl<'a> RelayEnv<'a> {
 /// itself. What this cannot stop is a joiner that lies about a punch to an
 /// acceptor that really answered, or a downstream peer that invents answers;
 /// the admission's own limits bound both.
+///
+/// Only a report from the joiner's side uses an answer up
+/// (`WaiterReply::UpstreamConnectFailed`), since that side made the punch.
 #[derive(Debug, Default)]
 pub(crate) struct RelayedAcceptors {
     addrs: Vec<SocketAddr>,
```

#### Recent Merged Pull Requests:
- **PR #7049** (2026-12-31): fix(ring): keep busy neighbours protected when shedding connections (@sanity)
- **PR #7048** (2026-12-30): fix(operations): align relay CONNECT and reply handling across ops (@sanity)
- **PR #7047** (2026-12-31): fix(update): share relayed states and track senders of rejected deltas (@sanity)
- **PR #7046** (2026-12-30): fix(ring): give peer-requested hosting its own admission policy (@sanity)
- **PR #7045** (2026-12-30): fix: check neighbour summary and interest limits on arrival (@sanity)
- **PR #7044** (2026-12-30): fix(ring): keep downstream-only hosts subscribed to their upstream (@sanity)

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

## X. ring): keep busy neighbours protected when shedding connections

**RULE**:
When implementing operations in `crates/core/src/ring.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `30ee721a`: ring): keep busy neighbours protected when shedding connections. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/ring.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// One topology decision for the maintenance tick, over the ring connections in
/// `peers`.
///
/// Peers with a live transaction are kept out of swaps, which are optional and
/// can wait, unless every peer has one. They still count as neighbours when a
/// connection must go: `has_live_connection` is true after any recent message,
/// periodic gossip included, so it says nothing about how much a peer matters
/// to the topology.
fn evaluate_topology(
    connection_manager: &ConnectionManager,
    live_tx_tracker: &LiveTransactionTracker,
    peers: &BTreeMap<Location, Vec<Connection>>,
    current_connections: usize,
    at_time: Instant,
) -> TopologyAdjustment {
    let is_idle = |conn: &Connection| {
        conn.location
            .socket_addr()
            .is_none_or(|addr| !live_tx_tracker.has_live_connection(addr))
    };
    let mut idle_peers = peers.clone();
    idle_peers.retain(|_, conns| {
        conns.retain(is_idle);
        !conns.is_empty()
    });
    if idle_peers.is_empty() && !peers.is_empty() {
        tracing::debug!(
            current_connections,
            live_tx_peers = live_tx_tracker.len(),
            "Every neighbor has a live transaction
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
///     by the transport metrics table size (`MAX_TRACKED_PEERS`).
///     `source_creation_times` are pruned to the set of peers resolved this
///     tick via `retain_peer_sources`, so neither grows without bound (and
///     `adjust_topology`, which iterates `source_creation_times` every tick,
///     stays O(live peers)).
            let connections_considered: usize = peers.values().map(|c| c.len()).sum();

            let mut neighbor_locations: BTreeMap<_, Vec<_>> = peers
                .iter()
                .map(|(loc, conns)| {
                    let conns: Vec<_> = conns
                        .iter()
                        .filter(|conn| {
                            conn.location
                                .socket_addr()
                                .map(|addr| !live_tx_tracker.has_live_connection(addr))
                                .unwrap_or(true)
                        })
                        .cloned()
                        .collect();
                    (*loc, conns)
                })
                .filter(|(_, conns)| !conns.is_empty())
                .collect();

            if neighbor_locations.is_empty() && connections_considered > 0
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `30ee721a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

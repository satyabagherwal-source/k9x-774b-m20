# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T06:22:33.772Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T06:22:33.772Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 85%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `057dc9c7`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-02T06:22:21.595Z  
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
> **Harvest Timestamp**: 2027-01-02T06:22:21.589Z  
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
- **Issue #7141** (2027-01-02): **fix(broadcast): keep the idle upload share open during its own sends**
  *Symptoms*: ## Problem  When a contract has used up its own broadcast budget, a node sends its updates from the idle upload allowance, one send at a time, while other traffic is below half the upload cap. Two faults made that allowance close when it should have been open:  - It counted its own sends as other traffic. In a round longer than 2 seconds it then closed for 2 seconds after every 2 seconds of use, which halved its speed. - After any gap of more than 10 seconds between measurements it waited 2 seconds before opening, even if the node had been quiet.  For a busy chat room this delayed each message. On a private 25-node network, the last neighbour got a message from the node in the middle after a median of 5.3 s.  ## Solution  - Leave the allowance's own sends, plus 5% for packet headers, out of the measurement of other traffic. - After a long gap, open at once if the other traffic in the whole gap was less than one busy window's worth. - Settle a streamed send when it ends, and give it credit only for bytes sent since it started. A stream that failed, stalled or was compressed then does not hide other traffic for longer than it was being sent.  Other traffic still closes the allowance when it reaches half the cap. The allowance's rate, its one-send-at-a-time rule and the node's upload cap are unchanged.  **Known limit:** while a stream that fails or shrinks when compressed is being sent, it can hide some other traffic. The upload cap still holds.  ## Testing  - `idle_legs_alone_n

- **Issue #7139** (2027-01-02): **fix(transport): deliver the message that completes a handshake**
  *Symptoms*: ## Problem  The last packet of a legacy UDP handshake, the final ack, is sent once. If it is lost or arrives after the remote's first real message (a ConnectRequest, say), that message completes the handshake on our side and was then thrown away. The new connection's first message had to wait for a retransmit.  Review of the fix found a second fault at the same point: a refusal that arrived there counted as success. It left a dead session until the idle timeout (up to two minutes), or replaced a working session when a peer restarted.  ## Approach  - The packet that completes the handshake is handed to the new session, ahead of the packets queued behind it (#7067 already forwards those). This covers `gateway_connection`, which also serves restart handshakes, and the `RemoteInbound` arm of `traverse_nat`. - A refusal now fails the handshake. On the accepting side its text is not read as a version mismatch, because anyone can send an intro and a mismatch can trigger an update check. - The ack that completes a hole punch is now included in the received-bytes count, as on the other two paths. - `StartOutbound` does not hold early data. A remote can send data only after receiving a packet under its own key, which we do not have in that phase. The exception is an acceptor older than 0.2.164 that gets a stray packet from an earlier session the same day; that data still waits for a retransmit, as before. The code comment and docs say so.  ## Testing  - New unit tests drive both comple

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

### Incident Patch 1: `500cf684` (2027-01-02)
**Commit Message**: fix(connect): score the hop that supplied a failed acceptor (#7138)

**File**: `.claude/rules/operations.md` (modified, +8/-3)
```diff
@@ -376,7 +376,9 @@ refusal is answered `Rejected`). It is separate because a CONNECT driver waits
 up to `OPERATION_TTL` on its downstream hop and never uses the relay lane, and
 its per-source cap is higher (`CONNECT_PER_SOURCE_CAP`) because a gateway
 relays all its joiners under one address. The driver ends when its transaction
-times out or when it has run for `OPERATION_TTL`, whichever is first.
+times out or when it has run for `OPERATION_TTL`, whichever is first. Keep both:
+a transaction's age is read from its id, which the peer that made it stamped
+with its own clock, so it does not bound how long this node's driver runs.
 
 Relay drivers bound the relay lane per peer. `start_relay_get`,
 `start_relay_put`, `start_relay_put_streaming`, `start_relay_probe`,
@@ -859,11 +861,14 @@ Pins (source-scrape, fail the build on regression):
 A message for a waiting transaction reaches the waiter only if it comes from
 a peer this node sent a request awaiting a reply for that transaction to
 (`dispatch::waiter_for_message`, `EventListenerState::reply_sources`), and only
-if it is a message of the transaction's own operation. One exception: a relay's
+if it is a message of the transaction's own operation (a GET, PUT or SUBSCRIBE
+driver would end its attempt on any other message). One exception: a relay's
 CONNECT driver also takes a `ConnectFailed` from the peer that sent it the
 request, as `WaiterReply::UpstreamConnectFailed`. Only that one may count
 against an acceptor; the same message from a downstream hop is that hop's own
-failure to re-route. The
+failure to re-route. A failed acceptor counts against the hop that answered with
+it (`RelayedAcceptors`), which need not be the hop the relay is on now; if it
+is, that hop is first asked to re-route, and is not charged if it does. The
 peers are recorded in the `OutboundMessageWithTarget` arm, which every
 outbound message passes, and kept per transaction rather than per waiter, so a
 retry that reuses the transaction for another peer still accepts a late reply
```

**File**: `crates/core/src/node/network_bridge/p2p_protoc/dispatch.rs` (modified, +2/-1)
```diff
@@ -569,7 +569,8 @@ pub(super) fn sweep_client_waiters(state: &mut EventListenerState, now: Instant)
 /// was recorded for is not checked.
 ///
 /// Every driver waits on a transaction of its own operation, so only messages of
-/// that operation are passed on.
+/// that operation are passed on. To a GET, PUT or SUBSCRIBE driver any other
+/// message is an answer that does not fit its request, which ends the attempt.
 pub(super) fn waiter_for_message(
     state: &EventListenerState,
     msg: &NetMessage,
```

**File**: `crates/core/src/operations/connect.rs` (modified, +64/-29)
```diff
@@ -833,6 +833,12 @@ impl ConnectForwardEstimator {
             .map(|p| p.clamp(0.0, 1.0))
     }
 
+    /// The outcomes in the window recorded for the peer at `addr`, oldest first.
+    #[cfg(test)]
+    fn results_for(&self, addr: SocketAddr) -> Vec<f64> {
+        self.estimator.results_for(addr)
+    }
+
     /// Return the sampled PAV curve, data range, event count, and peer adjustment count.
     #[allow(clippy::type_complexity)]
     pub(crate) fn snapshot(&self) -> (Vec<(f64, f64)>, (f64, f64), usize, usize) {
@@ -1641,35 +1647,46 @@ impl<'a> RelayEnv<'a> {
 ///
 /// Only a report from the joiner's side uses an answer up
 /// (`WaiterReply::UpstreamConnectFailed`), since that side made the punch.
+///
+/// Each answer is kept with the hop that supplied it, so that the report counts
+/// against that hop even if the relay has moved on to another one since.
 #[derive(Debug, Default)]
 pub(crate) struct RelayedAcceptors {
-    addrs: Vec<SocketAddr>,
+    answers: Vec<RelayedAnswer>,
+}
+
+/// One acceptor answer a relay passed upstream.
+#[derive(Debug, PartialEq)]
+pub(crate) struct RelayedAnswer {
+    acceptor: SocketAddr,
+    /// The hop the relay was forwarding to when the answer came. A reply does
+    /// not say which hop sent it, so a late one from an earlier hop is taken
+    /// for the current hop's. `None` if the relay had no hop then.
+    pub(crate) hop: Option<PeerKeyLocation>,
 }
 
 impl RelayedAcceptors {
     /// More answers than any transaction's acceptor budget; a downstream peer
     /// sending more cannot grow this.
     const MAX: usize = 64;
 
-    /// Record an acceptor answer relayed upstream.
-    pub(crate) fn relayed(&mut self, acceptor: Option<SocketAddr>) {
-        if let Some(addr) = acceptor {
-            if self.addrs.len() < Self::MAX && !self.addrs.contains(&addr) {
-                self.addrs.push(addr);
+    /// Record an acceptor answer from `hop` relayed upstream. An acceptor that
+    /// is already recorded stays with the hop that named it first.
+    pub(crate) fn relayed(&mut self, acceptor: Option<SocketAddr>, hop: Option<PeerKeyLocation>) {
+        if let Some(acceptor) = acceptor {
+            if self.answers.len() < Self::MAX
+                && !self.answers.iter().any(|a| a.acceptor == acceptor)
+            {
+                self.answers.push(RelayedAnswer { acceptor, hop });
             }
         }
     }
 
-    /// Whether a report of `failed` is backed by a relayed answer, consuming
-    /// that answer so it backs no other report.
-    pub(crate) fn take_backing(&mut self, failed: SocketAddr) -> bool {
-        match self.addrs.iter().position(|a| *a == failed) {
-            Some(i) => {
-                self.addrs.swap_remove(i);
-                true
-            }
-            None => false,
-        }
+    /// The relayed answer that backs a report of `failed`, if there is one. It
+    /// is removed, so it backs no other report.
+    pub(crate) fn take_backing(&mut self, failed: SocketAddr) -> Option<RelayedAnswer> {
+        let i = self.answers.iter().position(|a| a.acceptor == failed)?;
+        Some(self.answers.swap_remove(i))
     }
 }
 
@@ -5706,19 +5723,37 @@ mod tests {
         let b: SocketAddr = "198.51.100.31:5000".parse().unwrap();
         let never: SocketAddr = "198.51.100.32:5000".parse().unwrap();
         let mut relayed = RelayedAcceptors::default();
-        assert!(!relayed.take_backing(a), "nothing relayed yet");
-        relayed.relayed(Some(a));
-        relayed.relayed(Some(a));
-        relayed.relayed(None);
-        relayed.relayed(Some(b));
-        assert!(!relayed.take_backing(never));
-        assert!(relayed.take_backing(a));
-        assert!(
-            !relayed.take_backing(a),
+        assert_eq!(relayed.take_backing(a), None, "nothing relayed yet");
+        relayed.relayed(Some(a), None);
+        relayed.relayed(Some(a), None);
+        relayed.relayed(None, None);
+        relayed.relayed(Some(b), None);
+        assert_eq!(relayed.take_backing(never), None);
+        assert!(relayed.take_backing(a).is_some());
+        assert_eq!(
+            relayed.take_backing(a),
+            None,
             "one answer must not back a second (echoed) report"
         );
-        assert!(relayed.take_backing(b));
-        assert!(!relayed.take_backing(b));
+        assert!(relayed.take_backing(b).is_some());
+        assert_eq!(relayed.take_backing(b), None);
+    }
+
+    /// An answer is returned with the hop that supplied it: the first one to name
+    /// the acceptor, until a report has used that answer up.
+    #[test]
+    fn relayed_acceptors_keep_the_hop_that_answered_first() {
+        let a: SocketAddr = "198.51.100.30:5000".parse().unwrap();
+        let b: SocketAddr = "198.51.100.31:5000".parse().unwrap();
+        let (first, second) = (make_peer(5101), make_peer(5102));
+        let mut relayed = RelayedAcceptors::default();
+        relayed.relayed(Some(a), Some(first.clone()
```

**File**: `crates/core/src/operations/connect/op_ctx_task.rs` (modified, +162/-22)
```diff
@@ -1989,9 +1989,9 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
     // Acceptor answers this driver relayed upstream for the transaction; each
     // backs one failed-acceptor report naming that acceptor.
     let mut relayed_acceptors = super::RelayedAcceptors::default();
-    // The failed acceptor this driver last passed down to `forwarded_to` for
-    // re-routing. A report naming it from that hop is its answer that it could
-    // not re-route.
+    // The failed acceptor this driver last passed down for re-routing to
+    // `forwarded_to`, the hop that had answered with it. A report naming it from
+    // that hop is its answer that it could not re-route.
     let mut reroute_asked: Option<SocketAddr> = None;
 
     let initial_pre_budget = (state.request.ttl, state.request.uphill_budget);
@@ -2195,6 +2195,10 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
 
     // Drain re-entry replies (and any synthetic retry from an unsent or
     // disconnected forward) until terminal-or-TTL.
+    //
+    // The transaction's age alone does not bound this driver: it is read from
+    // the id, which the peer that made the transaction stamped with its own
+    // clock. The driver therefore also counts the time it has run itself.
     loop {
         if should_exit_for_ttl(&incoming_tx) || started.elapsed() >= crate::config::OPERATION_TTL {
             tracing::debug!(
@@ -2317,7 +2321,7 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                 )
                 .await?;
                 state.response_forwarded = true;
-                relayed_acceptors.relayed(relayed_acceptor);
+                relayed_acceptors.relayed(relayed_acceptor, state.forwarded_to.clone());
                 pre_forward_budget = None;
                 active_connect_failed = None;
                 // Stay in the loop so a subsequent `ConnectFailed` can
@@ -2519,10 +2523,16 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                 //       accept locally, or propagate ConnectFailed upstream).
                 let now = Instant::now();
                 active_connect_failed = Some(failed_acceptor_addr);
-                // Whether the joiner's side reports an acceptor whose answer
-                // this driver relayed. Any other report re-routes and scores at
-                // most the hop itself.
-                let backed = from_upstream && relayed_acceptors.take_backing(failed_acceptor_addr);
+                // The answer behind a report from the joiner's side of an
+                // acceptor whose answer this driver relayed. Any other report
+                // re-routes and scores at most the hop itself.
+                let backing = from_upstream
+                    .then(|| relayed_acceptors.take_backing(failed_acceptor_addr))
+                    .flatten();
+                let backed = backing.is_some();
+                let answered_by = backing.and_then(|answer| answer.hop);
+                let current_hop_answered =
+                    answered_by.is_some() && answered_by == state.forwarded_to;
                 let hop_gave_up = !from_upstream
                     && !is_synthetic_retry
                     && reroute_asked == Some(failed_acceptor_addr);
@@ -2533,6 +2543,16 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                         now,
                     );
                 }
+                // A hop the relay has moved on from will not be asked to
+                // re-route, so its failed acceptor counts against it now. The
+                // current hop is charged below, unless it re-routes.
+                if let Some(earlier_hop) = answered_by.filter(|_| !current_hop_answered) {
+                    op_manager.connect_forward_estimator.write().record(
+                        &earlier_hop,
+                        desired_location,
+                        false,
+                    );
+                }
                 if from_upstream
                     && !downstream_receiver
                         .as_ref()
@@ -2559,7 +2579,8 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                                 )
                                 .await?;
                                 state.response_forwarded = false;
-                                reroute_asked = backed.then_some(failed_acceptor_addr);
+                                reroute_asked =
+                                    current_hop_answered.then_some(failed_acceptor_addr);
                                 pre_forward_budget = None;
                                 continue;
                             }
@@ -2579,10 +2600,10 @@ async fn drive_relay_connect_with_env<'a, C: super::RelayContext + 'a>(
                 } else {
                     pre_forward_budget = None;
                 }
-                // The hop is charged
```

**File**: `crates/core/src/operations/relay_admission.rs` (modified, +4/-0)
```diff
@@ -58,6 +58,10 @@ pub(crate) const NODE_WIDE_CAP: usize = 4096;
 /// (a gateway forwards all its joiners under one address). It is higher than
 /// [`PER_SOURCE_CAP`] because these drivers do not use the contract handler;
 /// at least four sources still share [`NODE_WIDE_CAP`].
+///
+/// In the first 28 hours of 1.0.3, the busiest node in telemetry relayed about
+/// 970 joins a minute from all its sources together (its highest half-hour
+/// average), and no join was seen refused.
 pub(crate) const CONNECT_PER_SOURCE_CAP: usize = NODE_WIDE_CAP / 4;
 
 // One source cannot fill the contract handler's relay lane on its own.
```

**File**: `crates/core/src/router/isotonic_estimator.rs` (modified, +10/-0)
```diff
@@ -667,6 +667,16 @@ impl IsotonicEstimator {
         self.refit_if_stale();
     }
 
+    /// The results in the window recorded for the peer at `addr`, oldest first.
+    #[cfg(test)]
+    pub(crate) fn results_for(&self, addr: std::net::SocketAddr) -> Vec<f64> {
+        self.raw_events
+            .iter()
+            .filter(|event| event.peer.socket_addr() == Some(addr))
+            .map(|event| event.result)
+            .collect()
+    }
+
     /// The incremental half of [`Self::add_event`]: extend the window by one
     /// event, rebuild the global fit over it, and update this peer's EWMA,
     /// WITHOUT considering a scheduled refit. The one refit it does make is
```

---

### Incident Patch 2: `057dc9c7` (2027-01-02)
**Commit Message**: fix: replace a stored contract code file that has wrong bytes (#7137)

**File**: `crates/core/src/contract/executor/runtime.rs` (modified, +18/-10)
```diff
@@ -3337,25 +3337,30 @@ mod update_by_instance_id_tests {
         );
     }
 
-    /// A held contract whose code was cut short on disk gets its code back from
+    /// A held contract whose code was damaged on disk gets its code back from
     /// a PUT of the state it already has, even one the merge refuses (here the
     /// synthetic code cannot run). That must work in the order a GET does it:
     /// it finds the code missing, fetches it, caches it in memory
     /// (`cache_recent_code`), asks again whether the code is held, and sends
     /// the PUT only if it is not. It must also work when the PUT comes first and
     /// finds the damaged blob itself.
     #[tokio::test]
-    async fn a_put_of_the_held_state_replaces_a_truncated_code_blob() {
-        // Empty, cut short in its 40-byte header (neither loads), and after it.
-        for kept in [0, 20, 45] {
-            for after_get in [true, false] {
-                replace_truncated_blob(kept, after_get).await;
+    async fn a_put_of_the_held_state_replaces_a_damaged_code_blob() {
+        for after_get in [true, false] {
+            // Empty, cut short in its 40-byte header (neither loads), and after it.
+            for kept in [0, 20, 45] {
+                replace_damaged_blob(&format!("kept = {kept}"), after_get, |blob| {
+                    blob.truncate(kept)
+                })
+                .await;
             }
+            // The right length, but wrong bytes.
+            replace_damaged_blob("zeroed", after_get, |blob| blob.fill(0)).await;
         }
     }
 
-    async fn replace_truncated_blob(kept: usize, after_get: bool) {
-        let name = "repair-truncated-blob";
+    async fn replace_damaged_blob(damage: &str, after_get: bool, apply: impl Fn(&mut Vec<u8>)) {
+        let name = "repair-damaged-blob";
         let temp_dir = crate::util::tests::get_temp_dir();
         let db = Storage::new(temp_dir.path())
             .await
@@ -3373,7 +3378,10 @@ mod update_by_instance_id_tests {
             .join(key.code_hash().encode())
             .with_extension("wasm");
         let whole = std::fs::read(&blob).expect("the seeded blob");
-        std::fs::write(&blob, &whole[..kept]).expect("truncate the blob");
+        let mut damaged = whole.clone();
+        apply(&mut damaged);
+        assert_ne!(damaged, whole);
+        std::fs::write(&blob, &damaged).expect("damage the blob");
 
         let shared = SharedStores::new(10_000);
         let mut executor = build_executor_on(&temp_dir, db, name, &shared).await;
@@ -3411,7 +3419,7 @@ mod update_by_instance_id_tests {
         assert_eq!(
             std::fs::read(&blob).expect("the repaired blob"),
             whole,
-            "kept = {kept}, after_get = {after_get}"
+            "{damage}, after_get = {after_get}"
         );
         let (_, code) = executor
             .fetch_contract(key, true)
```

**File**: `crates/core/src/wasm_runtime/contract_store.rs` (modified, +148/-11)
```diff
@@ -206,14 +206,74 @@ impl ContractStore {
         }
     }
 
-    /// Whether the blob at `path` is as long as a complete blob of `code`. A
-    /// write that a crash or a full disk cut short leaves a shorter one. (A
-    /// blob of the right length can still hold wrong bytes: loading it checks
-    /// the hash.)
+    /// Whether the blob at `path` has a readable version and is as long as a
+    /// complete blob of `code`. A write that a crash or a full disk cut short
+    /// leaves a shorter one.
+    ///
+    /// This does not read the code itself, which would cost what the cache
+    /// saves. Wrong code bytes are found by the first lookup that loads the
+    /// blob, which empties it ([`Self::empty_damaged_blob`]), so that it fails
+    /// this check from then on.
     fn blob_is_whole(path: &std::path::Path, code: &ContractCode<'_>) -> bool {
-        // `to_bytes_versioned` puts an 8-byte version and the code hash first.
+        // `to_bytes_versioned` puts the version and the code hash first. The
+        // only version so far is written as zero.
+        const VERSION: [u8; 8] = [0; 8];
         const HEADER_LEN: u64 = 8 + 32;
-        std::fs::metadata(path).is_ok_and(|m| m.len() == HEADER_LEN + code.data().len() as u64)
+        let read_start = || -> std::io::Result<(u64, [u8; 8])> {
+            let mut file = std::fs::File::open(path)?;
+            let mut version = [0xFF; 8];
+            std::io::Read::read_exact(&mut file, &mut version)?;
+            Ok((file.metadata()?.len(), version))
+        };
+        read_start().is_ok_and(|(len, version)| {
+            version == VERSION && len == HEADER_LEN + code.data().len() as u64
+        })
+    }
+
+    /// Empty the blob at `path` if the code in it does not hash to `code_hash`.
+    ///
+    /// The next GET caches the code it fetched before it asks whether this node
+    /// holds the code, and [`Self::blob_is_whole`] would accept the damaged
+    /// blob. Emptied, it is treated like one that a crash cut short, and
+    /// storing the code replaces it.
+    ///
+    /// This needs no `contract_blob_lock`, which not every caller can reach.
+    /// `store_contract` never writes into an existing blob but renames a new
+    /// file over it, so the file opened here is either the damaged one, even if
+    /// it is replaced meanwhile, or the new one, whose hash is right. Deleting
+    /// by path could delete the replacement.
+    ///
+    /// A blob whose version is unknown is not emptied, because a later release
+    /// may have written it. `blob_is_whole` refuses it, so storing the code
+    /// still replaces it.
+    fn empty_damaged_blob(path: &std::path::Path, code_hash: &CodeHash) {
+        let empty = || -> std::io::Result<()> {
+            let mut file = std::fs::OpenOptions::new()
+                .read(true)
+                .write(true)
+                .open(path)?;
+            let mut bytes = Vec::new();
+            std::io::Read::read_to_end(&mut file, &mut bytes)?;
+            if bytes.is_empty() {
+                // Another lookup emptied it first.
+                return Ok(());
+            }
+            let (code, _ver) = ContractCode::load_versioned_from_bytes(bytes)?;
+            if code.hash() != code_hash {
+                file.set_len(0)?;
+            }
+            Ok(())
+        };
+        // A blob that is gone was removed meanwhile, which is as good.
+        if let Err(error) = empty()
+            && error.kind() != std::io::ErrorKind::NotFound
+        {
+            tracing::warn!(
+                path = %path.display(),
+                %error,
+                "Could not empty a damaged contract .wasm blob"
+            );
+        }
     }
 
     /// Install the test-only post-blob-write hook (issue #4216 regression test).
@@ -288,7 +348,8 @@ impl ContractStore {
         // Loading hashes the bytes but does not compare the result with
         // anything, so a damaged blob loads without error. Caching it would
         // hand the damaged bytes to every executor. `None` sends a GET to the
-        // network, and storing the code it brings back replaces the blob.
+        // network, and storing the code it brings back replaces the blob, which
+        // is emptied here because that code is cached before it is stored.
         if code.hash() != &code_hash {
             tracing::warn!(
                 contract = %key,
@@ -297,6 +358,7 @@ impl ContractStore {
                 path = %key_path.display(),
                 "Contract .wasm blob on disk is damaged; not serving it"
             );
+            Self::empty_damaged_blob(&key_path, &code_hash);
             return None;
         }
         let params = params.clone().into_owned();
@@ -313,8 +375,9 @@ impl ContractStore {
     ///
     /// Verifies `CodeHash::from_code(code.data()) == *code_hash` before
     /// returning or caching. If an on-disk `.wasm` blob is corrupted, logs a
-    /// warning, invalidates the cac
```

---

### Incident Patch 3: `855757c8` (2027-01-02)
**Commit Message**: fix(broadcast): keep the idle upload share open during its own sends (#7141)

**File**: `crates/core/src/node/network_bridge/broadcast_budget.rs` (modified, +493/-34)
```diff
@@ -38,10 +38,11 @@
 //!   never touches the main bucket, so large legs are paced exactly as before.
 //!   Without it, a tombstone queued behind one 5 MB leg on a 100 KB/s relay
 //!   waited out the whole debt, about 20 minutes.
-//! - Idle share (#6854): while no other queued leg may be sent and the node has
-//!   recently sent less than half its upload cap, ONE leg at a time of a
-//!   contract in debt may still go, against a single node-wide allowance that
-//!   refills at [`IDLE_UPLINK_SHARE`] of the cap. Contracts share it equally by
+//! - Idle share (#6854): while no other queued leg may be sent and the node's
+//!   other traffic has recently used less than half its upload cap, ONE leg at
+//!   a time of a contract in debt may still go, against a single node-wide
+//!   allowance that refills at [`IDLE_UPLINK_SHARE`] of the cap. Legs sent this
+//!   way are not part of that other traffic. Contracts share it equally by
 //!   bytes: the turn goes to the one that has used the fewest. Without the
 //!   share a relay with an idle uplink sat on a 5 MB leg for about 20 minutes.
 //!   The allowance is shared, so creating contracts does not enlarge it. A leg
@@ -207,9 +208,9 @@ pub(crate) const SMALL_LEG_BURST_BYTES: f64 = 64.0 * 1024.0;
 pub(crate) const SMALL_LEG_RATE_BYTES_PER_SEC: f64 = 512.0;
 
 /// Share of the node's upload cap at which the idle share (#6854) refills, and
-/// the recent sending rate, as a share of the cap, below which the uplink
-/// counts as idle. One number for both, so the idle share plus the traffic it
-/// yields to fit in the cap.
+/// the recent rate of all other sending, as a share of the cap, below which the
+/// uplink counts as idle. One number for both, so the idle share plus the
+/// traffic it yields to fit in the cap.
 ///
 /// This is what contracts already over their own budget can add, all together,
 /// by updating without pause: about 43 GB a day on a default 1 MB/s peer. The
@@ -245,11 +246,17 @@ const UNCAPPED_IDLE_BASIS_BYTES_PER_SEC: usize = crate::config::DEFAULT_PEER_TOT
 /// the uplink is idle.
 const UPLINK_WINDOW: Duration = Duration::from_secs(2);
 
-/// A measurement that began longer ago than this is discarded: averaged over a
-/// long gap, a burst that is still running would look idle. Longer than
-/// [`MAX_WAKE_POLL_INTERVAL`], so a waiting lane's own polling completes one.
+/// A measurement that began longer ago than this is not averaged: over a long
+/// gap, a burst that is still running would look idle. It counts as idle only
+/// if the whole gap's bytes, sent within one [`UPLINK_WINDOW`], would. Longer
+/// than [`MAX_WAKE_POLL_INTERVAL`], so a waiting lane's own polling completes
+/// a measurement in time, except while an idle leg is being sent.
 const UPLINK_WINDOW_MAX: Duration = Duration::from_secs(10);
 
+/// What a leg takes on the wire for packet headers, as a share of the bytes it
+/// is charged. Measured at 3.3% for 48 KB legs on an isolated test network.
+const PACKET_OVERHEAD_SHARE: f64 = 0.05;
+
 /// Cap on the sleep duration returned to `drain_lane` for a paced contract.
 /// Ensures that raising or clearing the node's live upload cap in the
 /// dashboard takes effect within a few seconds without cross-module notify
@@ -523,9 +530,14 @@ struct IdleShare {
     last_refill: Instant,
     /// An [`IdleSlot`] is held.
     in_flight: bool,
-    /// Start of the current sending-rate measurement and the bytes sent by
+    /// Start of the current measurement of other traffic and the bytes sent by
     /// then.
     window: Option<(Instant, u64)>,
+    /// What legs of this share charged since then, with
+    /// [`PACKET_OVERHEAD_SHARE`] added, apart from streams.
+    own_bytes: u64,
+    /// The same for the leg that holds the slot.
+    leg_bytes: u64,
     /// Result of the measurement before the current one.
     quiet: bool,
 }
@@ -549,43 +561,91 @@ impl IdleShare {
         self.tokens = (self.tokens + elapsed * rate_bps).min(0.0);
         self.last_refill = self.last_refill.max(now);
         if self.in_flight {
+            // The end of the leg wakes the lanes, which then ask again.
             return IdleCheck::NotYet { wake_in: None };
         }
+        // Also while a leg is being repaid, which can take minutes, so that
+        // the answer is ready and recent when it has been.
+        let busy_for = self.uplink_busy_for(now, rate_bps);
         if self.tokens < 0.0 {
             return IdleCheck::NotYet {
                 wake_in: Some(clamped_wait(-self.tokens, rate_bps)),
             };
         }
-        match self.uplink_busy_for(now, rate_bps) {
+        match busy_for {
             Some(wait) => IdleCheck::NotYet {
                 wake_in: Some(wait.max(MIN_NONZERO_WAIT)),
             },
             None => IdleCheck::Open,
         }
     }
 
-    /// `None` if the node sent less than `limit_bps` over the last measurement
-    /// window, else how long until the next answer. Measured 
```

**File**: `crates/core/src/node/network_bridge/broadcast_queue.rs` (modified, +91/-7)
```diff
@@ -148,9 +148,12 @@ async fn await_stream_completion<T>(
 /// done. Only the lane's concurrency slot comes back early.
 pub(super) async fn await_stream_completion_releasing_permit<T>(
     mut completion_rx: tokio::sync::oneshot::Receiver<T>,
-    lane_permit: Option<SendLanePermit>,
+    mut lane_permit: Option<SendLanePermit>,
     timeout: Duration,
 ) -> Result<Result<T, tokio::sync::oneshot::error::RecvError>, tokio::time::error::Elapsed> {
+    if let Some(slot) = lane_permit.as_mut().and_then(|p| p.idle_slot.as_mut()) {
+        slot.stream_started();
+    }
     let hold = STREAM_PERMIT_HOLD.min(timeout);
     if let Ok(done) = tokio::time::timeout(hold, &mut completion_rx).await {
         return Ok(done);
@@ -4264,7 +4267,8 @@ mod queue {
                                     let mut left = entry.state_size;
                                     while left > 0 {
                                         let step = left.min(RELAY_CAP / 10);
-                                        sent.fetch_add(step as u64, Ordering::Relaxed);
+                                        // With 5% for packet headers.
+                                        sent.fetch_add(step as u64 * 21 / 20, Ordering::Relaxed);
                                         left -= step;
                                         tokio::time::sleep(Duration::from_millis(100)).await;
                                     }
@@ -4438,6 +4442,41 @@ mod queue {
             rig.stop().await;
         }
 
+        /// A round of updates to many peers goes out at the full rate of the
+        /// idle share, without a stop each time the round's own bytes fill a
+        /// measurement. The next round, after a quiet pause, starts at once.
+        /// FALSIFY: in `uplink_busy_for`, do not subtract `own_bytes`, or call every window
+        /// older than `UPLINK_WINDOW_MAX` busy.
+        #[tokio::test(start_paused = true)]
+        #[serial_test::serial(broadcast_queue_depth_gauge)]
+        async fn a_round_of_idle_legs_goes_out_without_a_stop() {
+            const LEGS: u16 = 60;
+            const LEG: usize = 10_000;
+            let mut rig = IdleRig::new();
+            let room = contract(0xCC);
+            rig.sink_into_debt(&room);
+            // 60 legs of 10 KB at 50 KB/s; the very first measurement is extra.
+            for (round, allowed) in [(0, 15), (1, 13)] {
+                let begun = tokio::time::Instant::now();
+                for port in 1..=LEGS {
+                    rig.enqueue_in(QueuedPayloadClass::Small, room, port, LEG)
+                        .await;
+                }
+                for _ in 0..LEGS {
+                    rig.next_start(Duration::from_secs(60))
+                        .await
+                        .expect("an idle uplink must carry the next leg");
+                }
+                let took = begun.elapsed();
+                assert!(
+                    took <= Duration::from_secs(allowed),
+                    "round {round} took {took:?}"
+                );
+                tokio::time::sleep(Duration::from_secs(20)).await;
+            }
+            rig.stop().await;
+        }
+
         /// A busy chat room's leg and a large website's leg.
         const ROOM_LEG: usize = 52_000;
         const SITE_LEG: usize = 600_000;
@@ -4619,15 +4658,60 @@ mod queue {
             assert_eq!(budget.idle_check(), IdleCheck::NotYet { wake_in: None });
             tokio::time::sleep(Duration::from_secs(2)).await;
             assert!(!send.is_finished(), "the send itself is still waiting");
-            assert!(matches!(
-                budget.idle_check(),
-                IdleCheck::NotYet { wake_in: Some(_) }
-            ));
-            tokio::time::sleep(Duration::from_secs(2)).await;
             assert_eq!(budget.idle_check(), IdleCheck::Open);
             send.abort();
         }
 
+        /// A stream tells its idle slot when it starts, so one that fails at
+        /// once leaves nothing behind that could hide other traffic.
+        /// FALSIFY: in `await_stream_completion_releasing_permit`, do not call
+        /// `stream_started`.
+        #[tokio::test(start_paused = true)]
+        async fn a_failed_stream_does_not_hide_traffic_from_the_idle_share() {
+            let sent = Arc::new(std::sync::atomic::AtomicU64::new(0));
+            let counter = Arc::clone(&sent);
+            let budget = Arc::new(
+                BroadcastBudget::new(Arc::new(crate::util::time_source::InstantTimeSrc::new()))
+                    .with_idle_share(move || counter.load(Ordering::Relaxed)),
+            );
+            let key = contract(0xC7);
+            let (notify, pool) = (Arc::new(Notify::new()), Arc::new(Semaphore::new(2)));
+            match budget.try_acquire(key.id(), 1, &notify, &notify) {
+                BudgetDecision::Ready(claim) => claim.commit_wire_bytes(100 * 1024 * 1024),
+                BudgetDecision::Deferred { .. } | BudgetDecision::InFlightSerialized => {
+ 
```

#### Recent Merged Pull Requests:
- **PR #7141** (2027-01-02): fix(broadcast): keep the idle upload share open during its own sends (@sanity)
- **PR #7139** (2027-01-02): fix(transport): deliver the message that completes a handshake (@sanity)
- **PR #7138** (2027-01-02): fix(connect): score the hop that supplied a failed acceptor (@sanity)
- **PR #7137** (2027-01-02): fix: replace a stored contract code file that has wrong bytes (@sanity)
- **PR #7136** (2027-01-02): fix(contract): shed queued background work only when it helps (@sanity)
- **PR #7135** (2027-01-02): fix: keep the exit code when stderr cannot be written (@sanity)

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

## X. connect): score the hop that supplied a failed acceptor

**RULE**:
When implementing operations in `.claude/rules/operations.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `500cf684`: connect): score the hop that supplied a failed acceptor. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/operations.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
times out or when it has run for `OPERATION_TTL`, whichever is first. Keep both:
a transaction's age is read from its id, which the peer that made it stamped
with its own clock, so it does not bound how long this node's driver runs.
if it is a message of the transaction's own operation (a GET, PUT or SUBSCRIBE
driver would end its attempt on any other message). One exception: a relay's
failure to re-route. A failed acceptor counts against the hop that answered with
it (`RelayedAcceptors`), which need not be the hop the relay is on now; if it
is, that hop is first asked to re-route, and is not charged if it does. The
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
times out or when it has run for `OPERATION_TTL`, whichever is first.
if it is a message of the transaction's own operation. One exception: a relay's
failure to re-route. The
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `500cf684` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T07:49:19.436Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T07:49:19.436Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `1b07817e`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T07:49:11.912Z  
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
> **Harvest Timestamp**: 2026-12-15T07:49:11.906Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3144 stars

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
- **Issue #6837** (2026-12-15): **feat(telemetry): make telemetry opt-in over HTTPS with installer and dashboard controls (#6516)**
  *Symptoms*: ## Summary Makes node telemetry opt-in (off by default) over HTTPS for 0.2.178, with explicit opt-in controls in the installers and local node dashboard. Closes #6516.  - **Default off & rollback safety**: `default_telemetry_enabled()` and `TelemetryConfig::default()` now default to `false`. During this flip release, `config.toml` always writes `telemetry-enabled` explicitly so a crash-loop rollback to a pre-flip binary (whose default is `true`) cannot silently re-enable telemetry. Pre-format-3 `telemetry-enabled = true` continues to be treated as unset via `STALE_DEFAULTS` and migrates to `false`. - **HTTPS endpoint & migration**: `DEFAULT_TELEMETRY_ENDPOINT` switches from `http://telemetry.freenet.org:4318` to `https://telemetry.freenet.org`. Pre-format-3 files carrying either old plain-HTTP default (`http://telemetry.freenet.org:4318` or `http://nova.locut.us:4318`) re-derive to HTTPS and drop the key; format-3+ files with an explicit endpoint keep the operator's choice. - **Clear CLI help & startup log**: `--telemetry-enabled` help text states plainly that telemetry is off by default and lists what is sent to `https://telemetry.freenet.org`. Startup logs a single INFO line stating whether telemetry is on or off and how to change it. - **Installer opt-in (`install.sh`, `install.ps1`)**: Interactive installs ask a `[y/N]` (default No) question stating what is sent and that it appears on the public dashboard at `https://telemetry.freenet.org`, keeping `/dev/tty` handling for

- **Issue #6835** (2026-12-15): **feat: client ContractRequest::Unsubscribe frees a subscription slot**
  *Symptoms*: ## Problem  A client can subscribe to at most `MAX_SUBSCRIPTIONS_PER_CLIENT` (500) contracts. Until now the only way to release a slot was to close the WebSocket connection, which drops every subscription that connection holds (#6685). freenet-stdlib #95 and core #5392/#5391 described a client-side `ContractRequest::Unsubscribe` as imminent, but it was never built; #98/#5600 cover only the delegate side.  ## Approach  freenet-stdlib 0.12.4 (freenet/freenet-stdlib#157) adds `ContractRequest::Unsubscribe { key }` and `ContractResponse::UnsubscribeResponse { instance_id, was_subscribed }`. This PR handles them. The `Unsubscribe` arm in `client_events.rs` does three things:  1. **Ordering.** It waits for this client's queued PUT of the same contract (#6679), just as Subscribe does. 2. **Executor.** It removes the client's listener through a new contract-handler event, `UnregisterSubscriberListener`. That event is fair-queued on the contract's queue, as `RegisterSubscriberListener` is. This frees the per-client slot. The pool and standalone executors are both covered. 3. **Ring and interest.** It removes the client from the ring's `client_subscriptions` for that contract, via `HostingManager::remove_client_from_contract`. That function shares its body with the disconnect path, but unlike a disconnect it does not mark the client gone. It then releases the clients' local interest if this was the last WebSocket client, and tears down the upstream subscription if nothing else needs it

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

### Incident Patch 1: `1b07817e` (2026-12-15)
**Commit Message**: feat(telemetry): make telemetry opt-in over HTTPS with installer and dashboard controls (#6516) (#6837)

**File**: `.claude/rules/code-style.md` (modified, +10/-0)
```diff
@@ -483,6 +483,16 @@ more for those.
     the serde default: list it in `config::resolved_defaults`.
     `a_fresh_node_writes_only_required_and_derived_settings` fails until you
     do, because the node then writes it.
+  - **Rollback-safety exception (privacy/opt-in flips):** if flipping a
+    default from `true` to `false` means a crash-loop rollback to the
+    immediately-previous binary would silently re-enable the old behavior
+    when the key is omitted (e.g. `telemetry-enabled` in 0.2.178, #6516),
+    always write the key in the flip release and list it in
+    `WRITTEN_WITHOUT_A_CHOICE`. That exception can be removed one release
+    later once rollback can no longer restore a default-on binary. Also add
+    a `STALE_DEFAULTS` entry for any pre-format-3 default that should
+    re-derive (e.g. `telemetry-enabled = true` without `telemetry-prompted`,
+    or legacy plain-HTTP `telemetry-endpoint` values).
 
 ### NEVER change the key an EXISTING field is written under
 
```

**File**: `AGENTS.md` (modified, +5/-4)
```diff
@@ -370,10 +370,11 @@ Operator-facing documentation (encryption model, migration matrix,
 ## Two independent telemetry pipelines
 
 `telemetry-enabled` / `telemetry-endpoint` feed the project's central dashboard
-(`tracing/telemetry.rs`). `otel-telemetry-enabled` / `otel-endpoint` are a
-**separate, unrelated** OpenTelemetry SDK metrics pipeline (`tracing/otel.rs`):
-no shared config, no shared endpoint, no fallback in either direction, and
-`otel-endpoint` must never default to the dashboard collector.
+(`tracing/telemetry.rs`). Central telemetry is **opt-in** (default `false`) and
+sends over HTTPS to `https://telemetry.freenet.org` when enabled. `otel-telemetry-enabled`
+/ `otel-endpoint` are a **separate, unrelated** OpenTelemetry SDK metrics pipeline
+(`tracing/otel.rs`): no shared config, no shared endpoint, no fallback in either
+direction, and `otel-endpoint` must never default to the dashboard collector.
 
 Rules when touching `tracing/otel.rs`:
 
```

**File**: `crates/core/src/bin/freenet.rs` (modified, +79/-0)
```diff
@@ -126,6 +126,19 @@ enum Command {
     /// feature; not for everyday use.
     #[command(hide = true)]
     BuildInfo,
+    /// Record or query the user's telemetry preference (used by install.sh and install.ps1).
+    #[command(hide = true)]
+    SetTelemetryPreference {
+        /// Whether to enable node telemetry.
+        #[arg(long, action = clap::ArgAction::Set, required_unless_present = "check_prompted")]
+        enabled: Option<bool>,
+        /// Exit 0 if the user has already answered the telemetry prompt, 1 otherwise.
+        #[arg(long)]
+        check_prompted: bool,
+        /// Optional config directory override.
+        #[arg(long)]
+        config_dir: Option<std::path::PathBuf>,
+    },
 }
 
 /// Build metadata embedded at compile time
@@ -2441,6 +2454,28 @@ fn freenet_main() -> anyhow::Result<()> {
             );
             Ok(())
         }
+        Some(Command::SetTelemetryPreference {
+            enabled,
+            check_prompted,
+            config_dir,
+        }) => {
+            let dir = match config_dir.or(cli.config.config_paths.config_dir) {
+                Some(d) => d,
+                None => freenet::config::ConfigPathsArgs::default()
+                    .build(None)?
+                    .config_dir(),
+            };
+            if check_prompted {
+                if freenet::config::is_telemetry_prompted(&dir) {
+                    return Ok(());
+                }
+                std::process::exit(1);
+            }
+            if let Some(enabled) = enabled {
+                freenet::config::persist_telemetry_preference(&dir, enabled, true)?;
+            }
+            Ok(())
+        }
         // Launched by the OS with an untrusted link from any website: no
         // config build (it fetches gateways), no node, no setup wizard.
         Some(Command::Open(cmd)) => cmd.run(cli.config.config_paths.config_dir.as_deref()),
@@ -3610,6 +3645,50 @@ mod tests {
 
     /// One case of the test below, run in a child process with the case in
     /// its environment. In a normal test run (no case set) it does nothing.
+    #[test]
+    fn set_telemetry_preference_subcommand_parses_flags() {
+        use super::{Cli, Command};
+        use clap::Parser;
+        let cli = Cli::try_parse_from([
+            "freenet",
+            "set-telemetry-preference",
+            "--enabled=true",
+            "--config-dir",
+            "/tmp/freenet-tel-test",
+        ])
+        .expect("set-telemetry-preference --enabled=true must parse");
+        match cli.command {
+            Some(Command::SetTelemetryPreference {
+                enabled,
+                check_prompted,
+                config_dir,
+            }) => {
+                assert_eq!(enabled, Some(true));
+                assert!(!check_prompted);
+                assert_eq!(
+                    config_dir.as_deref(),
+                    Some(std::path::Path::new("/tmp/freenet-tel-test"))
+                );
+            }
+            other => panic!("unexpected command: {other:?}"),
+        }
+
+        let check =
+            Cli::try_parse_from(["freenet", "set-telemetry-preference", "--check-prompted"])
+                .expect("--check-prompted must parse without --enabled");
+        match check.command {
+            Some(Command::SetTelemetryPreference {
+                enabled,
+                check_prompted,
+                ..
+            }) => {
+                assert_eq!(enabled, None);
+                assert!(check_prompted);
+            }
+            other => panic!("unexpected command: {other:?}"),
+        }
+    }
+
     #[test]
     fn telemetry_enabled_case_in_a_child() {
         use super::{Cli, telemetry_enabled_from};
```

**File**: `crates/core/src/config.rs` (modified, +638/-133)
```diff
@@ -1114,6 +1114,7 @@ impl ConfigArgs {
         // The command line's or environment's `telemetry-enabled`, `None` when
         // neither chose one (#6785).
         let cli_telemetry_enabled = self.telemetry.enabled;
+        let mut file_telemetry_prompted = false;
 
         // merge the configuration from the file with the command line arguments
         if let Some((cfg, file_meta)) = cfg {
@@ -1509,15 +1510,18 @@ impl ConfigArgs {
             // `telemetry-enabled` is resolved from `file_values` below
             // (`resolve_telemetry_enabled`), where a key the file read as unset
             // is absent rather than holding the serde default.
-            // The legacy endpoint is a written default only in a file below
-            // `PRESENCE_CONFIG_FORMAT` (#6675).
+            // Stale pre-format-3 plain-HTTP defaults are stripped from
+            // `file_meta.values` by `STALE_DEFAULTS`, so checking presence here
+            // re-derives legacy defaults to HTTPS while keeping any explicit
+            // format-3+ or custom endpoint (#6516, #6675).
             if self.telemetry.endpoint.is_none()
-                && !(file_legacy && cfg.telemetry.endpoint == LEGACY_TELEMETRY_ENDPOINT)
+                && file_meta.values.contains_key("telemetry-endpoint")
             {
                 self.telemetry
                     .endpoint
                     .get_or_insert(cfg.telemetry.endpoint);
             }
+            file_telemetry_prompted = cfg.telemetry.prompted;
             self.telemetry
                 .transport_snapshot_interval_secs
                 .get_or_insert(cfg.telemetry.transport_snapshot_interval_secs);
@@ -1943,6 +1947,7 @@ impl ConfigArgs {
                 profile_default
             }
         });
+        let pending_telemetry_dir = config_paths.config_dir();
         let mut this = Config {
             mode,
             peer_id,
@@ -2164,28 +2169,62 @@ impl ConfigArgs {
                 && resolved_max_hosting_disk < crate::ring::LEGACY_DEFAULT_MAX_HOSTING_DISK_BYTES,
             config_read_fallback,
             persist_failed: None,
-            telemetry: TelemetryConfig {
-                enabled: resolve_telemetry_enabled(
+            telemetry: {
+                // On a fresh install, install.sh / install.ps1 may have recorded
+                // the user's interactive answer in `telemetry-preference.toml`
+                // before `config.toml` existed. Apply it once as the initial
+                // file preference (still overridden by CLI/env).
+                if !read_a_config_file
+                    && mode == OperationMode::Network
+                    && let Some((pref_enabled, pref_prompted)) =
+                        read_pending_telemetry_preference(&pending_telemetry_dir)
+                {
+                    file_values.insert(
+                        TELEMETRY_ENABLED_KEY.to_string(),
+                        toml::Value::Boolean(pref_enabled),
+                    );
+                    if pref_prompted {
+                        file_telemetry_prompted = true;
+                        file_values.insert(
+                            TELEMETRY_PROMPTED_KEY.to_string(),
+                            toml::Value::Boolean(true),
+                        );
+                    }
+                }
+                let file_enabled = file_values
+                    .get(TELEMETRY_ENABLED_KEY)
+                    .and_then(toml::Value::as_bool);
+                let enabled = resolve_telemetry_enabled(
                     self.telemetry.enabled,
-                    file_values
-                        .get(TELEMETRY_ENABLED_KEY)
-                        .and_then(toml::Value::as_bool),
+                    file_enabled,
                     default_telemetry_enabled(),
-                ),
-                endpoint: self
-                    .telemetry
-                    .endpoint
-                    .unwrap_or_else(|| DEFAULT_TELEMETRY_ENDPOINT.to_string()),
-                transport_snapshot_interval_secs: self
-                    .telemetry
-                    .transport_snapshot_interval_secs
-                    .unwrap_or_else(default_transport_snapshot_interval_secs),
-                // Test environments are identified by the --id flag, which is used for
-                // simulated networks and integration tests. We disable telemetry in these
-                // environments to avoid flooding the collector with test data.
-                is_test_environment: self.id.is_some(),
-                reference_ping_enabled: self.telemetry.reference_ping_enabled,
-                iface_tx_enabled: self.telemetry.iface_tx_enabled,
+                );
+                let saved_enabled = match (file_enabled, self.telemetry.enabled) {
+                    (Some(stored), Some(cli)) => stored && cli,
+                    (Some(stored), None) => stored,
+                    (None, Some(cli)) => cli,
+                    
```

**File**: `crates/core/src/config/report_redaction.rs` (modified, +1/-0)
```diff
@@ -71,6 +71,7 @@ pub const SAFE_CONFIG_KEYS: &[&str] = &[
     "per-user-export-min-interval-secs",
     "hosted-max-active-users",
     "telemetry-enabled",
+    "telemetry-prompted",
     "transport-snapshot-interval-secs",
     "reference-ping-enabled",
     "iface-tx-enabled",
```

**File**: `crates/core/src/node/network_status.rs` (modified, +40/-0)
```diff
@@ -454,6 +454,39 @@ pub fn set_bandwidth_control_provider(provider: BandwidthControlProvider) {
     *BANDWIDTH_CONTROL_PROVIDER.write() = Some(provider);
 }
 
+/// Snapshot of the node's telemetry opt-in state for the local dashboard (#6516).
+#[derive(Debug, Clone, Copy, Default, PartialEq, Eq)]
+pub struct TelemetryControlSnapshot {
+    /// Whether telemetry is active in this running process.
+    pub running_enabled: bool,
+    /// Saved `telemetry-enabled` value in `config.toml`.
+    pub saved_enabled: bool,
+    /// Whether the user has already answered or dismissed the one-time prompt.
+    pub prompted: bool,
+    /// True when `saved_enabled != running_enabled` (a restart is needed).
+    pub restart_required: bool,
+    /// True when a CLI flag or `FREENET_TELEMETRY_ENABLED` env var overrides
+    /// `config.toml` for this process.
+    pub overridden_by_cli_or_env: bool,
+    /// True when the node has a telemetry controller wired.
+    pub configurable: bool,
+}
+
+/// Closure returning the telemetry opt-in state for the dashboard.
+pub type TelemetryControlProvider =
+    std::sync::Arc<dyn Fn() -> TelemetryControlSnapshot + Send + Sync>;
+
+// Process-wide provider matching BANDWIDTH_CONTROL_PROVIDER and
+// TRANSFER_TOTALS_PROVIDER (in multi-node test processes the last registered
+// node wins; HTTP mutations still route per-node via ExportOpManagerHandle).
+static TELEMETRY_CONTROL_PROVIDER: parking_lot::RwLock<Option<TelemetryControlProvider>> =
+    parking_lot::RwLock::new(None);
+
+/// Register the dashboard's telemetry control data source (#6516).
+pub fn set_telemetry_control_provider(provider: TelemetryControlProvider) {
+    *TELEMETRY_CONTROL_PROVIDER.write() = Some(provider);
+}
+
 /// Closure returning the persisted daily/monthly transfer totals for the dashboard.
 pub type TransferTotalsProvider = std::sync::Arc<
     dyn Fn() -> crate::transport::transfer_totals::TransferTotalsSnapshot + Send + Sync,
@@ -2260,6 +2293,8 @@ pub struct NetworkStatusSnapshot {
     pub transfer_totals: crate::transport::transfer_totals::TransferTotalsSnapshot,
     /// Live upload bandwidth cap state for the local dashboard (#6375).
     pub bandwidth_control: BandwidthControlSnapshot,
+    /// Telemetry opt-in state for the local dashboard (#6516).
+    pub telemetry_control: TelemetryControlSnapshot,
     /// Upload and download rates over the last minute, oldest first, from
     /// the 1 Hz sampler of the two counters above. At most
     /// `bandwidth_history::MAX_SAMPLES` entries.
@@ -2818,6 +2853,11 @@ fn snapshot_at(now: Instant) -> Option<NetworkStatusSnapshot> {
             .as_ref()
             .map(|p| p())
             .unwrap_or_default(),
+        telemetry_control: TELEMETRY_CONTROL_PROVIDER
+            .read()
+            .as_ref()
+            .map(|p| p())
+            .unwrap_or_default(),
         // Aged against the sampler's own clock, not `now`: the history is
         // timestamped by that clock, so a test passing a future `now` still
         // sees ages as of the present.
```

**File**: `crates/core/src/node/op_state_manager.rs` (modified, +20/-0)
```diff
@@ -477,6 +477,9 @@ pub(crate) struct OpManager {
     live_bandwidth: Arc<
         parking_lot::RwLock<Option<Arc<crate::transport::live_bandwidth::LiveBandwidthControl>>>,
     >,
+    /// Per-node dashboard telemetry preference controller (#6516).
+    telemetry_control:
+        Arc<parking_lot::RwLock<Option<Arc<crate::tracing::telemetry::TelemetryControl>>>>,
 }
 
 impl Clone for OpManager {
@@ -543,6 +546,7 @@ impl Clone for OpManager {
             shutting_down: self.shutting_down.clone(),
             outbound_target_peers: self.outbound_target_peers.clone(),
             live_bandwidth: self.live_bandwidth.clone(),
+            telemetry_control: self.telemetry_control.clone(),
         }
     }
 }
@@ -1079,6 +1083,7 @@ impl OpManager {
             delegate_capabilities: Arc::new(OnceLock::new()),
             outbound_target_peers: Arc::new(crate::util::compact_dashmap()),
             live_bandwidth: Arc::new(parking_lot::RwLock::new(None)),
+            telemetry_control: Arc::new(parking_lot::RwLock::new(None)),
             orphan_stream_registry,
             stream_progress_registry: Arc::new(StreamProgressRegistry::new()),
             attempt_hop_registry: Arc::new(
@@ -1352,6 +1357,21 @@ impl OpManager {
         self.live_bandwidth.read().clone()
     }
 
+    /// Wire this node's dashboard telemetry preference controller (#6516).
+    pub(crate) fn set_telemetry_control(
+        &self,
+        control: Arc<crate::tracing::telemetry::TelemetryControl>,
+    ) {
+        *self.telemetry_control.write() = Some(control);
+    }
+
+    /// Return this node's dashboard telemetry preference controller, if wired.
+    pub(crate) fn telemetry_control(
+        &self,
+    ) -> Option<Arc<crate::tracing::telemetry::TelemetryControl>> {
+        self.telemetry_control.read().clone()
+    }
+
     /// Set the request router for cleaning up stale entries when operations complete.
     ///
     /// This is called from client_event_handling after the request_router is created.
```

**File**: `crates/core/src/node/p2p_impl.rs` (modified, +27/-0)
```diff
@@ -643,6 +643,24 @@ impl NodeP2P {
                 })
                 .unwrap_or_default()
         }));
+        let tel_op_manager = Arc::downgrade(&self.op_manager);
+        super::network_status::set_telemetry_control_provider(std::sync::Arc::new(move || {
+            tel_op_manager
+                .upgrade()
+                .and_then(|om| om.telemetry_control())
+                .map(|ctrl| {
+                    let state = ctrl.snapshot();
+                    super::network_status::TelemetryControlSnapshot {
+                        running_enabled: state.running_enabled,
+                        saved_enabled: state.saved_enabled,
+                        prompted: state.prompted,
+                        restart_required: state.restart_required,
+                        overridden_by_cli_or_env: state.overridden_by_cli_or_env,
+                        configurable: true,
+                    }
+                })
+                .unwrap_or_default()
+        }));
         let weak_totals = Arc::downgrade(&self.transfer_totals);
         super::network_status::set_transfer_totals_provider(std::sync::Arc::new(move || {
             weak_totals
@@ -1074,6 +1092,15 @@ impl NodeP2P {
             &background_task_monitor,
         )?);
         op_manager.ring.attach_op_manager(&op_manager);
+        op_manager.set_telemetry_control(Arc::new(
+            crate::tracing::telemetry::TelemetryControl::new(
+                shadow_telemetry_enabled,
+                config.config.telemetry.saved_enabled,
+                config.config.telemetry.prompted,
+                config.config.telemetry.overridden_by_cli_or_env,
+                Some(config.config.config_file_dir()),
+            ),
+        ));
 
         // Fan-out payload-mix (#3335) and outbound message-kind (#4956)
         // rollups: pure OTLP-only periodic emitters backed by strictly bounded
```

---

### Incident Patch 2: `c34225a5` (2026-12-15)
**Commit Message**: feat: client ContractRequest::Unsubscribe frees a subscription slot (#6835)

**File**: `.claude/rules/bug-prevention-patterns.md` (modified, +2/-2)
```diff
@@ -1152,8 +1152,8 @@ the wait. The window is bounded, not closed. A re-host from state already on
 disk also requires the contract code on disk, because a partial reclamation
 can delete the code and leave the state. This is the "manually-inlined side
 effects" row applied to hosting. The subscribe finalisers in `subscribe.rs`
-announce on their own: they register demand (`add_local_client`, a downstream
-subscriber) rather than cache hosting, so they are not cache host formation.
+announce on their own: they register demand (local interest via
+`take_subscribe_interest`, a downstream subscriber) rather than cache hosting, so they are not cache host formation.
 
 ### Audit
 
```

**File**: `.claude/rules/ring.md` (modified, +14/-0)
```diff
@@ -698,6 +698,20 @@ Concrete cases in this crate:
   `cleanup_contract_if_no_interest` → `unindex_contract_hash` in the
   window between guard drop and indexing. See PR #4129 (introduced the
   race) and PR #4171 (restored the discipline).
+- `Ring::take_client_interest` calls `InterestManager::add_local_client`
+  while holding the ring's `client_subscriptions` entry guard, so the
+  WebSocket clients' single interest refcount is taken only while a client
+  is registered and cannot be handed back by the last client's removal
+  before it is taken (#6685). The order is `client_subscriptions`, then the
+  interest manager's maps; the interest manager never reaches back into the
+  ring, so keep it that way. Client interest is held once per contract,
+  never once per subscribe op: take it only through
+  `subscribe::take_subscribe_interest` and release only what the ring hands
+  back: `released_interests` (disconnect), `released_interest` (unsubscribe)
+  and `client_interest_count` (eviction teardown,
+  `teardown_evicted_in_use_contract`, which clears the hold with the clients).
+  The take records the hold even when `add_local_client` returns false (the
+  node was already interested): the refcount was still counted.
 
 Audit grep when adding a new method that touches multiple DashMaps:
 - Identify the primary map whose presence is the source of truth for
```

**File**: `Cargo.lock` (modified, +16/-16)
```diff
@@ -1952,7 +1952,7 @@ dependencies = [
  "ed25519-dalek",
  "either",
  "freenet",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "futures 0.3.34",
  "glob",
  "hex",
@@ -2155,7 +2155,7 @@ dependencies = [
  "freenet-macros 0.1.0",
  "freenet-quinn",
  "freenet-quinn-proto",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "freenet-test-network",
  "futures 0.3.34",
  "headers",
@@ -2301,7 +2301,7 @@ dependencies = [
  "clap",
  "freenet",
  "freenet-ping-types",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "freenet-test-network",
  "futures 0.3.34",
  "rand 0.9.4",
@@ -2321,7 +2321,7 @@ name = "freenet-ping-contract"
 version = "0.1.11"
 dependencies = [
  "freenet-ping-types",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "serde_json",
 ]
 
@@ -2331,7 +2331,7 @@ version = "0.1.11"
 dependencies = [
  "chrono",
  "clap",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "humantime",
  "humantime-serde",
  "serde",
@@ -2447,9 +2447,9 @@ dependencies = [
 
 [[package]]
 name = "freenet-stdlib"
-version = "0.12.2"
+version = "0.12.4"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "d8373521ac2407fbd14502b69da90d54b6e799ac94224c144289bf740c8ed6c0"
+checksum = "c22b0c2942bb0263ef559e1c0fa8378e04d727db24b3e3fc975a37aa4bd392dc"
 dependencies = [
  "arbitrary",
  "bincode",
@@ -2511,7 +2511,7 @@ dependencies = [
  "byteorder",
  "ciborium",
  "ed25519-dalek",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "rand 0.9.4",
  "serde",
 ]
@@ -4440,7 +4440,7 @@ dependencies = [
  "blake3",
  "chrono",
  "clap",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "futures 0.3.34",
  "hex",
  "rand 0.9.4",
@@ -7075,14 +7075,14 @@ dependencies = [
 name = "test-contract-delta-trap"
 version = "0.1.0"
 dependencies = [
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
 ]
 
 [[package]]
 name = "test-contract-integration"
 version = "0.1.11"
 dependencies = [
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "serde",
  "serde_json",
 ]
@@ -7092,21 +7092,21 @@ name = "test-contract-mock-aligned"
 version = "0.1.0"
 dependencies = [
  "blake3",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
 ]
 
 [[package]]
 name = "test-contract-requires-related"
 version = "0.1.0"
 dependencies = [
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
 ]
 
 [[package]]
 name = "test-contract-update-nochange"
 version = "0.1.0"
 dependencies = [
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
  "serde",
  "serde_json",
 ]
@@ -7116,15 +7116,15 @@ name = "test-contract-update-validates"
 version = "0.1.0"
 dependencies = [
  "blake3",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
 ]
 
 [[package]]
 name = "test-contract-update-validates-off"
 version = "0.1.0"
 dependencies = [
  "blake3",
- "freenet-stdlib 0.12.2",
+ "freenet-stdlib 0.12.4",
 ]
 
 [[package]]
```

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -247,7 +247,7 @@ zip = { version = "9.0.5", default-features = false, features = ["deflate", "tim
 # Exposure is FBS-only: `client_events/websocket.rs` falls back to
 # Flatbuffers when no encoding is specified, and every first-party client
 # (fdev, riverctl, River UI, the test harness) explicitly pins native.
-freenet-stdlib = "0.12.1"
+freenet-stdlib = "0.12.4"
 
 # Crypto (secrets-at-rest KEK + DEK derivation, see crates/core/src/config/kek.rs).
 # `sha2` is already declared above (workspace-wide); only `hkdf` and `keyring`
```

**File**: `crates/core/src/client_events.rs` (modified, +827/-36)
```diff
@@ -71,6 +71,55 @@ use crate::contract::{contains_debug_sections, debug_sections};
 static STARTED_WITH_SUBSCRIBE: std::sync::Mutex<Vec<(ClientId, bool)>> =
     std::sync::Mutex::new(Vec::new());
 
+/// Per-(client, contract) locks serialising a client's subscription
+/// registration (listener, then ring entry) against its `Unsubscribe`
+/// (listener, then ring entry) for the same contract (#6685). The Subscribe
+/// arm holds it to the end of the arm, which also covers starting the op;
+/// GET and PUT hold it only across the registration.
+///
+/// Each side touches the executor and then the ring with an await between, so
+/// without this a registration landing inside an unsubscribe's gap could leave
+/// the executor delivering to a client the ring no longer counts as demand (or
+/// the reverse). Requests run concurrently, so this orders the two critical
+/// sections, not the requests: an `Unsubscribe` sent before the `Subscribe`'s
+/// reply can still run before that registration, so a client should await
+/// the reply first. Entries are removed when the last holder lets go.
+static SUBSCRIPTION_CHANGE_LOCKS: std::sync::LazyLock<SubscriptionChangeLocks> =
+    std::sync::LazyLock::new(crate::util::compact_dashmap::compact_dashmap);
+
+type SubscriptionChangeLocks =
+    dashmap::DashMap<(ClientId, ContractInstanceId), Arc<tokio::sync::Mutex<()>>>;
+
+/// Held while a client's subscription to one contract is being registered or
+/// removed; see [`SUBSCRIPTION_CHANGE_LOCKS`].
+struct SubscriptionChangeGuard {
+    key: (ClientId, ContractInstanceId),
+    guard: Option<tokio::sync::OwnedMutexGuard<()>>,
+}
+
+impl Drop for SubscriptionChangeGuard {
+    fn drop(&mut self) {
+        drop(self.guard.take());
+        // Only this map holds the lock once no task has it or waits for it.
+        SUBSCRIPTION_CHANGE_LOCKS.remove_if(&self.key, |_, lock| Arc::strong_count(lock) == 1);
+    }
+}
+
+async fn lock_subscription_change(
+    client_id: ClientId,
+    contract: ContractInstanceId,
+) -> SubscriptionChangeGuard {
+    let key = (client_id, contract);
+    let lock = SUBSCRIPTION_CHANGE_LOCKS
+        .entry(key)
+        .or_insert_with(|| Arc::new(tokio::sync::Mutex::new(())))
+        .clone();
+    SubscriptionChangeGuard {
+        key,
+        guard: Some(lock.lock_owned().await),
+    }
+}
+
 /// Helper function to register a subscription listener for GET/PUT operations with auto-subscribe.
 ///
 /// Returns `Ok(false)` when the client's `Disconnect` was handled before or
@@ -101,6 +150,7 @@ async fn register_subscription_listener(
         operation = operation_type,
         "Registering subscription listener"
     );
+    let _subscription_change = lock_subscription_change(client_id, instance_id).await;
     let register_listener = op_manager
         .notify_contract_handler_prioritized(
             ContractHandlerEvent::RegisterSubscriberListener {
@@ -223,6 +273,57 @@ pub(crate) fn should_serve_local_copy(
     local_satisfies_request && (connection_count == 0 || is_subscribed || has_local_interest)
 }
 
+/// Finish removing a client's subscription to `contract` from the ring:
+/// release the clients' interest refcount when the ring handed it back
+/// (`release_interest`, true only for the last WebSocket client and only if it
+/// was held), and tear down the upstream subscription if nothing on this node
+/// still needs it.
+///
+/// Returns whether the node lost local interest in `contract`. The caller
+/// tells neighbours at once, as a downstream unsubscribe does, rather than
+/// leaving them to learn it from the next interest heartbeat: the disconnect
+/// sweep batches every contract into one `ChangeInterests`, because a client
+/// can hold up to `MAX_SUBSCRIPTIONS_PER_CLIENT` and one event per contract
+/// would burst the event loop's notification channel.
+///
+/// Shared by the disconnect sweep (once per contract the client held) and a
+/// client's `Unsubscribe` (for the one contract), so the two cannot drift.
+async fn release_client_subscription(
+    op_manager: &Arc<OpManager>,
+    contract: &ContractKey,
+    release_interest: bool,
+) -> bool {
+    let lost_interest =
+        release_interest && op_manager.interest_manager.remove_local_client(contract);
+
+    // Send Unsubscribe upstream when no interest remains.
+    // FLIP (keystone P6, #4642): the collapse decision is driven by the
+    // reconcile controller's strict-farther interest gate
+    // (`reconcile_wants_collapse` = `!contract_in_use`), replacing the
+    // legacy ANY-downstream `should_unsubscribe_upstream`. The teardown
+    // still targets the STORED upstream (narrow flip keeps the flag).
+    // `contract_in_use` also counts a recent local GET/PUT, so a contract
+    // read within the lease window keeps its upstream for now (#4738).
+    if op_manager.reconcile_wants_collapse(
+        contract,
+        crate::node::network_status::ReconcileShadowSite::Collapse,
+    ) {
+        l
```

**File**: `crates/core/src/client_events/websocket.rs` (modified, +3/-3)
```diff
@@ -2656,9 +2656,9 @@ fn rate_limited_target(req: &ClientRequest<'_>) -> Option<String> {
                 Some(format!("contract {}", contract.key().id()))
             }
             ContractRequest::Update { key, .. } => Some(format!("contract {}", key.id())),
-            ContractRequest::Get { key, .. } | ContractRequest::Subscribe { key, .. } => {
-                Some(format!("contract {key}"))
-            }
+            ContractRequest::Get { key, .. }
+            | ContractRequest::Subscribe { key, .. }
+            | ContractRequest::Unsubscribe { key } => Some(format!("contract {key}")),
             // `ContractRequest` is `#[non_exhaustive]`, so a variant added in
             // freenet-stdlib lands here and falls back to the unnamed message.
             _ => None,
```

**File**: `crates/core/src/contract.rs` (modified, +23/-1)
```diff
@@ -5649,6 +5649,8 @@ pub(crate) fn queue_full_response_for(
         | ContractHandlerEvent::UpdateNoChange { .. }
         | ContractHandlerEvent::RegisterSubscriberListener { .. }
         | ContractHandlerEvent::RegisterSubscriberListenerResponse { .. }
+        | ContractHandlerEvent::UnregisterSubscriberListener { .. }
+        | ContractHandlerEvent::UnregisterSubscriberListenerResponse { .. }
         | ContractHandlerEvent::QuerySubscriptions { .. }
         | ContractHandlerEvent::QuerySubscriptionsResponse
         | ContractHandlerEvent::GetSummaryResponse { .. }
@@ -8261,6 +8263,25 @@ where
                 );
             }
         }
+        ContractHandlerEvent::UnregisterSubscriberListener { key, client_id } => {
+            let was_subscribed = contract_handler
+                .executor()
+                .remove_client_subscription(key, client_id);
+            if let Err(error) = contract_handler
+                .channel()
+                .send_to_sender(
+                    id,
+                    ContractHandlerEvent::UnregisterSubscriberListenerResponse { was_subscribed },
+                )
+                .await
+            {
+                tracing::debug!(
+                    error = %error,
+                    contract = %key,
+                    "Failed to send UnregisterSubscriberListener response (client may have disconnected)"
+                );
+            }
+        }
         ContractHandlerEvent::QuerySubscriptions { callback } => {
             // Get subscription information from the executor and send it through the callback
             let subscriptions = contract_handler.executor().get_subscription_info();
@@ -8427,6 +8448,7 @@ where
         | ContractHandlerEvent::UpdateResponse { .. }
         | ContractHandlerEvent::UpdateNoChange { .. }
         | ContractHandlerEvent::RegisterSubscriberListenerResponse { .. }
+        | ContractHandlerEvent::UnregisterSubscriberListenerResponse { .. }
         | ContractHandlerEvent::QuerySubscriptionsResponse
         | ContractHandlerEvent::GetSummaryResponse { .. }
         | ContractHandlerEvent::GetDeltaResponse { .. }
@@ -16374,7 +16396,7 @@ mod hol_4391_tests {
         let teardown = crate::ring::EvictedInUseTeardown {
             key,
             downstream_peers: Vec::new(),
-            local_client_count: 0,
+            client_interest_count: 0,
             delegate_subscription_count: 1,
         };
         crate::operations::sync_interest_for_evicted_in_use(&op_manager, &teardown);
```

**File**: `crates/core/src/contract/executor.rs` (modified, +14/-0)
```diff
@@ -1354,6 +1354,20 @@ pub(crate) trait ContractExecutor: Send + 'static {
     /// Default implementation is a no-op (for mock executors that don't track subscriptions).
     fn remove_client(&self, _client_id: ClientId) {}
 
+    /// Remove one client's subscription to one contract (the client's
+    /// `ContractRequest::Unsubscribe`): drop its notification channel and
+    /// stored summary, and release its slot toward
+    /// [`MAX_SUBSCRIPTIONS_PER_CLIENT`]. Returns whether it was subscribed.
+    ///
+    /// Default implementation is a no-op (for mock executors that don't track subscriptions).
+    fn remove_client_subscription(
+        &mut self,
+        _instance_id: ContractInstanceId,
+        _client_id: ClientId,
+    ) -> bool {
+        false
+    }
+
     /// Reclaim a contract's on-disk storage (persisted state + parameters and
     /// the WASM code blob) after the contract was evicted from the hosting
     /// cache. Best-effort and idempotent: a double eviction is a no-op.
```

#### Recent Merged Pull Requests:
- **PR #6837** (2026-12-15): feat(telemetry): make telemetry opt-in over HTTPS with installer and dashboard controls (#6516) (@sanity)
- **PR #6835** (2026-12-15): feat: client ContractRequest::Unsubscribe frees a subscription slot (@sanity)
- **PR #6833** (2026-12-14): fix(transport): version-mismatch error text no longer tells everyone to cargo install (@sanity)
- **PR #6832** (2026-12-14): fix(dashboard): version-mismatch text no longer tells everyone to cargo install (@sanity)
- **PR #6830** (2026-12-14): feat: geolocation for web apps, with per-app consent in the shell (@sanity)
- **PR #6829** (2026-12-13): fix: warn loudly when install.sh cannot verify the release signature (@sanity)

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

## X. telemetry): make telemetry opt-in over HTTPS with installer and dashboard contro

**RULE**:
When implementing operations in `.claude/rules/code-style.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1b07817e`: telemetry): make telemetry opt-in over HTTPS with installer and dashboard controls. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/rules/code-style.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  - **Rollback-safety exception (privacy/opt-in flips):** if flipping a
    default from `true` to `false` means a crash-loop rollback to the
    immediately-previous binary would silently re-enable the old behavior
    when the key is omitted (e.g. `telemetry-enabled` in 0.2.178, #6516),
    always write the key in the flip release and list it in
    `WRITTEN_WITHOUT_A_CHOICE`. That exception can be removed one release
    later once rollback can no longer restore a default-on binary. Also add
    a `STALE_DEFAULTS` entry for any pre-format-3 default that should
    re-derive (e.g. `telemetry-enabled = true` without `telemetry-prompted`,
    or legacy plain-HTTP `telemetry-endpoint` values).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1b07817e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

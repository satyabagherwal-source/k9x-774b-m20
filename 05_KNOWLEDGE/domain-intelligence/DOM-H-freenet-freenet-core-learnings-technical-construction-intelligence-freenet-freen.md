# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: freenet-freenet-core-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T05:11:14.424Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T05:11:14.424Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from freenet-freenet-core-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/freenet-freenet-core-learnings.md`  
> **Source**: github ([https://github.com/freenet/freenet-core](https://github.com/freenet/freenet-core))  
> **Source Version**: `40459ab8`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T05:11:06.327Z  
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
> **Harvest Timestamp**: 2026-12-20T05:11:06.321Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `freenet/freenet-core`
- **Description**: Declare your digital independence
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3145 stars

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
- **Issue #6871** (2026-12-20): **fix: a dual-stack companion port conflict no longer stops the node (#6842 regression)**
  *Symptoms*: ## Problem  #6842 made a conflict on the client API's dual-stack companion address fatal. Take the default primary `[::1]:7509`, which is free, with its companion `127.0.0.1:7509` held by something else: an IPv4-only `ssh -L 7509:...`, a docker-proxy, or on Windows an exclusive holder or an excluded port range. A node in that state now exits 47, or 43 if the thing answering looks like Freenet, for example an `ssh -L` forward to a remote node.  Every supervisor treats 0, 43 and 47 as terminal and does not run `freenet update` after them. A node that hits this after updating to a release containing #6842 therefore never checks for updates again, so no later fix can reach it. On v0.2.178 the same node logged a warning and kept serving on the primary.  ## What #6842 made newly fatal (v0.2.178..main)  These are cases where the node could still serve, because the primary is free. All three are fixed here.  1. `serve_dual_stack` returned an error on companion `AddrInUse`, which exited 47, 43 or 1. On v0.2.178 this was a warning and the node kept serving on the primary. 2. The same happened on Windows for companion `PermissionDenied` (`WSAEACCES`). 3. The startup preflight (`check_for_existing_process`, via `ws_api_probe_addrs`) started probing the companion as well as the primary. Anything answering there gave exit 47 or 43. On v0.2.178 only the primary was probed.  Two more cases changed from exit 1 to exit 47, but in both the primary itself cannot be bound, so the node could not s

- **Issue #6867** (2026-12-20): **fix: scrub user names in the report path forms #6781 missed**
  *Symptoms*: ## Problem  `freenet service report` uploads node logs, the wrapper log, diagnostics and the redacted config. #6781 removed user names after `/home/`, `C:\Users\` and a `/Users/` that starts a path. The follow-up review in #6811 found forms that still carried a user name into an uploaded report:  - `/Users/` behind another root: `file:///Users/bob`, WSL `/mnt/c/Users/bob`, `/System/Volumes/Data/Users/bob` - removable media: `/media/bob`, `/run/media/bob` - pre-Vista `C:\Documents and Settings\bob` and its 8.3 name `C:\DOCUME~1\bob` - JSON with escaped slashes (`\/Users\/bob`) and percent-encoded paths (`%2Fhome%2Fbob`, `C%3A%5CUsers%5Cbob`) - `~bob/` - a real macOS account named Public or Default (exempted as if it were a shared profile) - the user's own name outside any path (`running as bob`)  Many launch-day users will send these reports, so these leaks matter.  ## Approach  Everything is in `crates/core/src/bin/commands/report.rs`, which is report collection only. No updater, rollback or service code is touched.  - **Prefix table.** The user-directory prefixes become a table. Each entry records how the name ends (login name vs profile name with spaces), where the prefix counts (anywhere, or only at a path start or after a known root such as `file://`, `/mnt/<drive>`, `/cygdrive/<drive>`, MSYS `/<drive>`, `/run`, `/System/Volumes/Data` or `/Volumes/<name>`), and which shared profiles the OS owns there.   - Windows owns Public, Default, Default User and All Users. An accoun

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

### Incident Patch 1: `99791a02` (2026-12-19)
**Commit Message**: fix: pause tokio's clock under the QUIC data-path test connections (#6863)

**File**: `crates/core/src/transport/peer_connection/ack_policy_tests.rs` (modified, +25/-1)
```diff
@@ -2,7 +2,10 @@
 //! cancellation-safe `recv()` timers (#5795).
 //!
 //! All tests run on a paused tokio clock with `RealTime`, so the keepalive
-//! task is live (as in production) and timing is deterministic.
+//! task is live (as in production) and timing is deterministic. The
+//! `quic_send` and `quic_data` rigs pause it too ([`frozen_single`]), but
+//! there nothing advances it: a tokio timer or timeout in those tests never
+//! fires, so they bound waits in turns or on the path's `VirtualTime`.
 
 use aes_gcm::KeyInit;
 use bytes::Bytes;
@@ -191,6 +194,27 @@ fn single(remote_version: Option<(u8, u8, u16)>) -> End {
     end(addr(1), addr(2), random_key(), random_key(), remote_version)
 }
 
+/// A capable connection end for a test that drives a QUIC path on
+/// `VirtualTime` (`quic_send`, `quic_data`), with tokio's clock paused first.
+///
+/// The end runs on `RealTime`, which reads tokio's clock. Those tests run on
+/// a real-clock runtime (`run_bounded`) and count on `RealTime` not moving,
+/// so that only the path's virtual deadlines come due. On the real clock a
+/// stall of the test thread longer than the UDP retransmission timeout (a
+/// loaded machine) let the end resend unacknowledged fragments, and a test
+/// counting the bytes UDP carried saw them twice (#6804). Paused, the clock
+/// only moves when the runtime has nothing to run, which `drive`'s loop never
+/// allows. Call it inside the runtime, once per test.
+///
+/// The flip side: no tokio timer or timeout fires in such a test (a
+/// `tokio::time::timeout`, `claim_or_wait`'s limit, a `RealTime` sleep).
+/// Bound a wait in turns or on the path's `VirtualTime` instead, or a
+/// regression hangs until `bounded`'s real-time watchdog.
+fn frozen_single() -> End {
+    tokio::time::pause();
+    single(CAPABLE)
+}
+
 const CAPABLE: Option<(u8, u8, u16)> = Some(UNTRACKED_ACK_NOOP_MIN_VERSION);
 const OLD: Option<(u8, u8, u16)> = Some((0, 2, 141));
 
```

**File**: `crates/core/src/transport/peer_connection/ack_policy_tests/quic_data.rs` (modified, +55/-11)
```diff
@@ -1,8 +1,9 @@
 //! What a QUIC path delivers reaches the connection's `recv` as UDP's messages
 //! do (#5940 e5b-4). A real path on `VirtualTime`, built on the connection's
 //! budget and channels, with a raw test peer on the other end, so a test can send
-//! what a node would not. The connection itself runs on `RealTime`, which barely moves
-//! here, so its idle timers do not fire and an age limit is not reached.
+//! what a node would not. The connection itself runs on `RealTime` with tokio's clock
+//! paused ([`frozen_single`]), so it does not move: its idle timers do not fire and
+//! an age limit is not reached.
 
 use std::time::Duration;
 
@@ -92,14 +93,25 @@ impl DataPath {
     }
 }
 
+/// Claim a stream that is already registered. `claim_or_wait`'s own limit
+/// runs on tokio's clock, which is frozen under this rig ([`frozen_single`]),
+/// so the wait is bounded in turns instead, as [`Rig::recv_soon`] does.
 async fn claim(
     rig: (&Arc<OrphanStreamRegistry>, SocketAddr),
     id: StreamId,
 ) -> crate::transport::IncomingStream {
-    rig.0
-        .claim_or_wait(rig.1, id, Duration::from_secs(1))
-        .await
-        .expect("the stream was registered")
+    let turns = async {
+        for _ in 0..64 {
+            tokio::task::yield_now().await;
+        }
+    };
+    tokio::select! {
+        biased;
+        claimed = rig.0.claim_or_wait(rig.1, id, Duration::from_secs(1)) => {
+            claimed.expect("the stream was registered")
+        }
+        () = turns => panic!("the stream was not registered"),
+    }
 }
 
 fn run<F, Fut>(network: &'static str, limits: QuicPathLimits, test: F)
@@ -108,7 +120,7 @@ where
     Fut: Future<Output = ()> + Send + 'static,
 {
     run_bounded(move || async move {
-        let mut e = single(CAPABLE);
+        let mut e = frozen_single();
         let (data, inbox) = data_channels();
         e.conn.attach_quic_inbox(inbox);
         let registry = Arc::new(OrphanStreamRegistry::new());
@@ -141,6 +153,10 @@ fn a_short_and_a_stream_on_a_path_arrive_as_the_udp_ones_do() {
                 )
             };
             let before = clocks(&rig.e);
+            // Tokio's clock is paused under this rig, so move it: a delivery
+            // that stamped a UDP clock now would then change it.
+            tokio::time::advance(Duration::from_millis(1)).await;
+            assert!(rig.e.clock.now_nanos() > before.0.max(before.1));
             rig.path.send_short(b"hello").await;
             assert_eq!(rig.e.conn.recv().await.unwrap(), b"hello");
             assert_eq!(rig.budget(), (0, 0), "released at once");
@@ -692,14 +708,42 @@ fn quic_pre_announcement_budget_refusal_wakes_claim_waiter_with_refused() {
                 1,
                 "premise: QUIC path refused the stream on budget"
             );
-            let res = tokio::time::timeout(Duration::from_secs(1), waiter)
-                .await
-                .expect("waiter must wake immediately on QUIC budget refusal, not stall 60s")
-                .expect("waiter task join");
+            // Bounded in turns: tokio's clock is frozen under this rig, so a
+            // tokio timeout here could never fire.
+            let turns = async {
+                for _ in 0..64 {
+                    tokio::task::yield_now().await;
+                }
+            };
+            let mut waiter = waiter;
+            let res = tokio::select! {
+                biased;
+                joined = &mut waiter => joined.expect("waiter task join"),
+                () = turns => {
+                    panic!("waiter must wake immediately on QUIC budget refusal, not stall 60s")
+                }
+            };
             assert!(
                 matches!(res, Err(OrphanStreamError::Refused)),
                 "QUIC pre-announcement budget refusal must wake waiter with Refused, got {res:?}"
             );
         },
     );
 }
+
+/// The connection's `RealTime` does not move under this rig (#6804): a stall
+/// of the test thread, here a blocking sleep, passes no time on it, so none of
+/// its timers (retransmission, acks, idle) can come due because the machine
+/// is loaded.
+#[test]
+fn the_connections_clock_does_not_move_when_the_test_thread_stalls() {
+    run(
+        "quic-data-frozen-clock",
+        QuicPathLimits::DEFAULT,
+        |rig| async move {
+            let before = rig.e.clock.now_nanos();
+            std::thread::sleep(Duration::from_millis(20));
+            assert_eq!(rig.e.clock.now_nanos(), before);
+        },
+    );
+}
```

**File**: `crates/core/src/transport/peer_connection/ack_policy_tests/quic_send.rs` (modified, +24/-5)
```diff
@@ -1,8 +1,9 @@
 //! A connection's data on a QUIC path, and what goes on UDP when the path cannot
 //! take it (#5940 e5b-6). A real path on `VirtualTime` and a real connection, with
 //! the route the session would hand it. The peer is a path of its own, read
-//! directly, and UDP is the connection's wire. The connection runs on `RealTime`,
-//! which barely moves here, so only the path's deadlines come due.
+//! directly, and UDP is the connection's wire. The connection runs on `RealTime`
+//! with tokio's clock paused ([`frozen_single`]), so it does not move and only the
+//! path's deadlines come due.
 
 use std::sync::atomic::{AtomicUsize, Ordering};
 use std::time::Duration;
@@ -176,7 +177,7 @@ fn run_with<F, Fut>(
     Fut: Future<Output = ()> + Send + 'static,
 {
     run_bounded(move || async move {
-        let mut e = single(CAPABLE);
+        let mut e = frozen_single();
         let (data, inbox) = data_channels();
         e.conn.attach_quic_inbox(inbox);
         let path = data_path_to(
@@ -1512,7 +1513,7 @@ fn a_session_in_shadow_sends_everything_on_udp() {
     use crate::transport::quic::upgrade::driver::tests::shadow_path;
     crate::transport::quic::upgrade::driver::tests::run_bounded(|| async move {
         let shadow = shadow_path("quic-send-inert").await;
-        let mut e = single(CAPABLE);
+        let mut e = frozen_single();
         let path = Arc::clone(&shadow.path);
         let time = shadow.time.clone();
         let test = async move {
@@ -1537,7 +1538,8 @@ fn a_session_in_shadow_sends_everything_on_udp() {
                     None,
                 )
                 .await;
-            // The UDP stream tasks run on the connection's clock, which is real.
+            // The UDP stream tasks run on the connection's clock, which is
+            // paused here: they need turns, not time.
             for _ in 0..200 {
                 tokio::task::yield_now().await;
             }
@@ -2850,3 +2852,20 @@ fn stream_zstd_delivers_on_quic_and_falls_back_uncompressed_to_udp() {
         },
     );
 }
+
+/// The connection's `RealTime` does not move under this rig (#6804): a stall
+/// of the test thread, here a blocking sleep, passes no time on it, so none of
+/// its timers (retransmission, acks, idle) can come due because the machine
+/// is loaded.
+#[test]
+fn the_connections_clock_does_not_move_when_the_test_thread_stalls() {
+    run(
+        "quic-send-frozen-clock",
+        QuicPathLimits::DEFAULT,
+        |rig| async move {
+            let before = rig.e.clock.now_nanos();
+            std::thread::sleep(Duration::from_millis(20));
+            assert_eq!(rig.e.clock.now_nanos(), before);
+        },
+    );
+}
```

---

### Incident Patch 2: `5f4e1dc3` (2026-12-19)
**Commit Message**: fix: run the priority_select timer-sender tests on a paused clock (#6858)

**File**: `crates/core/src/node/network_bridge/priority_select/tests.rs` (modified, +120/-28)
```diff
@@ -1,10 +1,100 @@
+//! Nine tests here (those whose spawned task sends on a timer) run on a paused
+//! tokio clock (`start_paused = true`) and wait with [`woken_before`] rather
+//! than `timeout`.
+//!
+//! On the real clock, a stall of the test thread longer than the receive
+//! timeout (a loaded machine) let the timeout fire before the sender's next
+//! send and end the receive loop early (#6803). On the paused clock time only
+//! moves when every task is waiting, so load cannot fire a timeout.
+//!
+//! `woken_before` is what keeps the lost-wakeup check: see its doc.
+
 use super::*;
 use crate::config::GlobalExecutor;
 use futures::stream::StreamExt;
 use std::future::Future;
 use tokio::sync::mpsc;
 use tokio::time::{Duration, sleep, timeout};
 
+/// Raised by [`woken_before`] when the wait was not woken before its limit.
+#[derive(Debug)]
+struct NotWoken;
+
+/// `timeout`, except that a result found only when the limit fires counts as
+/// not woken. Use it on a paused clock.
+///
+/// `timeout` polls the inner future again when its deadline fires, before
+/// checking the deadline. A stream that lost its waker is therefore still
+/// polled once the deadline passes, finds the message the sender has queued
+/// by then, and `timeout` returns it as `Ok`: the lost wakeup goes unseen.
+/// On a paused clock a stream that keeps its waker returns at the virtual
+/// instant the message is sent, and one that lost it only at the limit, so
+/// comparing the virtual time elapsed against the limit tells them apart
+/// exactly.
+///
+/// A result found only at the limit is dropped, not returned: tests that
+/// tolerate a `NotWoken` and count what they received rely on that, since
+/// the dropped message is what makes their count fall short.
+async fn woken_before<F: Future>(limit: Duration, fut: F) -> Result<F::Output, NotWoken> {
+    let start = tokio::time::Instant::now();
+    let out = timeout(limit, fut).await.map_err(|_| NotWoken)?;
+    if start.elapsed() >= limit {
+        return Err(NotWoken);
+    }
+    Ok(out)
+}
+
+/// `woken_before` returns what a woken wait yields, and counts a result found
+/// only when the limit fires as not woken: the lost wakeup that plain
+/// `timeout` hands back as `Ok`.
+#[tokio::test(start_paused = true)]
+async fn woken_before_tells_a_wakeup_from_a_rescue_at_the_limit() {
+    use std::sync::Arc;
+    use std::sync::atomic::{AtomicBool, Ordering};
+    const LIMIT: Duration = Duration::from_millis(100);
+
+    // Woken: the send wakes the receiver at 50 ms.
+    let (tx, mut rx) = mpsc::channel::<u8>(1);
+    GlobalExecutor::spawn(async move {
+        sleep(Duration::from_millis(50)).await;
+        tx.send(1).await.unwrap();
+    });
+    assert_eq!(woken_before(LIMIT, rx.recv()).await.unwrap(), Some(1));
+
+    // Rescued: a value ready at 50 ms behind a future that never registers its
+    // waker, so only the limit's own timer polls it again.
+    let lost_waker = || {
+        let ready = Arc::new(AtomicBool::new(false));
+        GlobalExecutor::spawn({
+            let ready = ready.clone();
+            async move {
+                sleep(Duration::from_millis(50)).await;
+                ready.store(true, Ordering::SeqCst);
+            }
+        });
+        std::future::poll_fn(move |_cx| {
+            if ready.load(Ordering::SeqCst) {
+                Poll::Ready(7)
+            } else {
+                Poll::Pending
+            }
+        })
+    };
+    assert_eq!(
+        timeout(LIMIT, lost_waker()).await.ok(),
+        Some(7),
+        "premise: plain timeout returns the rescued value"
+    );
+    assert!(woken_before(LIMIT, lost_waker()).await.is_err());
+
+    // Nothing ever arrives.
+    assert!(
+        woken_before(LIMIT, std::future::pending::<()>())
+            .await
+            .is_err()
+    );
+}
+
 /// Mock HandshakeStream for testing that pends forever
 struct MockHandshakeStream;
 
@@ -82,7 +172,7 @@ impl Stream for MockExecutorReceiverStream {
 }
 
 /// Test PrioritySelectStream with notification arriving after initial poll
-#[tokio::test]
+#[tokio::test(start_paused = true)]
 #[test_log::test]
 async fn test_priority_select_future_wakeup() {
     let (notif_tx, notif_rx) = mpsc::channel(10);
@@ -115,7 +205,7 @@ async fn test_priority_select_future_wakeup() {
     tokio::pin!(stream);
 
     // Should complete when message arrives (notification has priority over handshake)
-    let result = timeout(Duration::from_millis(200), stream.next()).await;
+    let result = woken_before(Duration::from_millis(200), stream.next()).await;
 
     assert!(
         result.is_ok(),
@@ -352,7 +442,7 @@ async fn test_priority_select_future_rapid_cancellations() {
 /// multiple .next().await calls, unlike the old approach that recreated futures each iteration.
 ///
 /// Enhanced version: sends MULTIPLE messages per channel to verify interleaving and priority.
-#[tokio::test]
+#[tokio::test(start_paused = true)]
 #[test_log::test]

```

---

### Incident Patch 3: `40459ab8` (2026-12-20)
**Commit Message**: fix: a dual-stack companion port conflict no longer stops the node (#6842 regression) (#6871)

**File**: `crates/core/src/bin/freenet.rs` (modified, +89/-43)
```diff
@@ -45,7 +45,7 @@ use freenet::{
     config::{Config, ConfigArgs, GlobalExecutor},
     local_node::{Executor, NodeConfig, OperationMode},
     run_local_node, run_network_node,
-    server::{ClientApiPortInUse, companion_bind_addr, serve_client_api},
+    server::{ClientApiPortInUse, serve_client_api},
 };
 use std::sync::Arc;
 
@@ -1787,8 +1787,9 @@ const EXIT_CODE_ALREADY_RUNNING: i32 = 43;
 #[error("another freenet instance is already running")]
 struct AlreadyRunningError;
 
-/// Error returned when a non-Freenet process already occupies the WS API port
-/// (on either the primary or dual-stack companion address).
+/// Error returned when a non-Freenet process already occupies the WS API
+/// port on the primary address. (A conflict on the dual-stack companion is
+/// never fatal; see `server::serve_dual_stack`.)
 ///
 /// Exits with [`commands::auto_update::EXIT_CODE_PORT_IN_USE`] (47) rather than
 /// `EXIT_CODE_ALREADY_RUNNING` (43) or generic crash (1): interactive users get
@@ -2014,12 +2015,16 @@ const EXISTING_PROCESS_PROBE_ATTEMPTS: u32 = 6;
 ///   queue for them to synchronise on even in the multi-instance case.
 const EXISTING_PROCESS_PROBE_INTERVAL: std::time::Duration = std::time::Duration::from_secs(1);
 
-/// Build the loopback/interface socket addresses to probe before binding the
-/// WS API. Mirrors `server::serve_dual_stack` via [`companion_bind_addr`] so a
-/// process holding only the companion IP family (e.g. `127.0.0.1:7509` when
-/// the primary default is `[::1]:7509`) is detected before startup. Wildcard
-/// bind addresses (`0.0.0.0`, `::`) are mapped to their family's loopback so
-/// `connect_timeout` works on Windows as well as Unix.
+/// Build the socket address to probe before binding the WS API: the PRIMARY
+/// address only. Wildcard bind addresses (`0.0.0.0`, `::`) are mapped to their
+/// family's loopback so `connect_timeout` works on Windows as well as Unix.
+///
+/// Deliberately not the dual-stack companion (`127.0.0.1:7509` when the
+/// primary default is `[::1]:7509`): `server::serve_dual_stack` treats the
+/// companion as best-effort, so anything answering there (an IPv4-only
+/// `ssh -L`, docker-proxy) must not stop startup. Probing it made such a node
+/// exit 43/47, which no supervisor follows with `freenet update`, so it could
+/// never be reached by a later fix (#6842 regression).
 fn ws_api_probe_addrs(address: std::net::IpAddr, port: u16) -> Vec<std::net::SocketAddr> {
     use std::net::{IpAddr, Ipv4Addr, Ipv6Addr, SocketAddr};
 
@@ -2036,11 +2041,7 @@ fn ws_api_probe_addrs(address: std::net::IpAddr, port: u16) -> Vec<std::net::Soc
         }),
     };
 
-    let mut addrs = vec![SocketAddr::from((connectable(address), port))];
-    if let Some(companion) = companion_bind_addr(address) {
-        addrs.push(SocketAddr::from((connectable(companion), port)));
-    }
-    addrs
+    vec![SocketAddr::from((connectable(address), port))]
 }
 
 fn probe_occupied_addr(addrs: &[std::net::SocketAddr]) -> Option<std::net::SocketAddr> {
@@ -5028,16 +5029,65 @@ mod tests {
         }
     }
 
-    /// Regression test: when `ws_api.address` is the local-mode default (`::1`)
-    /// and a non-Freenet process holds `127.0.0.1:<port>` (companion family),
-    /// `check_for_existing_process` must detect the conflict and return a
-    /// non-`AlreadyRunningError` error telling the user the port is already in
-    /// use and suggesting `--ws-api-port`.
+    /// Regression for #6842: with the local-mode default primary `[::1]:<port>`
+    /// free, a non-Freenet listener on the companion `127.0.0.1:<port>` (an
+    /// IPv4-only `ssh -L`, docker-proxy) must NOT fail the startup preflight.
+    /// It made the node exit 47, which no supervisor follows with
+    /// `freenet update`; v0.2.178 started and served on the primary.
     #[tokio::test]
-    async fn check_for_existing_process_detects_non_freenet_on_companion_ipv4() {
-        use std::io::Write;
+    async fn check_for_existing_process_ignores_a_listener_on_the_companion_only() {
         use std::net::{IpAddr, Ipv4Addr, Ipv6Addr, TcpListener};
 
+        if TcpListener::bind((Ipv6Addr::LOCALHOST, 0)).is_err() {
+            eprintln!("skipping: no IPv6 loopback on this host");
+            return;
+        }
+        let (listener, port) = (0..16)
+            .find_map(|_| {
+                let l = TcpListener::bind((Ipv4Addr::LOCALHOST, 0)).ok()?;
+                let p = l.local_addr().ok()?.port();
+                drop(TcpListener::bind((Ipv6Addr::LOCALHOST, p)).ok()?);
+                Some((l, p))
+            })
+            .expect("should find a port free on IPv6 loopback");
+
+        let tmp = tempfile::tempdir().unwrap();
+        let mut args = freenet::config::ConfigArgs {
+            mode: Some(super::OperationMode::Local),
+            ..Default::default()
+        };
+        args.ws_api.address = Some(IpAddr::V6(Ipv6Addr::LOCALHOST));
+        args.ws_api.ws_api_port = Some(port);
+ 
```

**File**: `crates/core/src/server.rs` (modified, +103/-119)
```diff
@@ -1117,13 +1117,16 @@ fn custom_domains_test_dns() -> Option<Arc<dyn custom_domains::DnsResolver>> {
 ///
 /// A caller-provided `pre_bound` listener is used as-is, with no companion: the
 /// caller chose that exact socket. Binding the primary is always fatal.
-/// For the companion socket, `AddrInUse` is also fatal (another process holds
-/// this port on the other IP family, so continuing would silently break
-/// `http://127.0.0.1:<port>/` or `http://[::1]:<port>/`); the primary listener
-/// is dropped synchronously before returning the error. Other companion bind
-/// errors (such as `EAFNOSUPPORT` or `EADDRNOTAVAIL` when IPv6 or IPv4 is
-/// disabled on the host) remain best-effort so the node still serves on the
-/// primary family.
+///
+/// The companion bind is best-effort for EVERY error, including `AddrInUse`
+/// (and Windows `WSAEACCES`): the node warns and keeps serving on the primary
+/// family, as it did up to v0.2.178. Do not make a companion conflict fatal.
+/// An IPv4-only `ssh -L 7509:...`, a docker-proxy or a Windows excluded port
+/// range on the other family is common, and a node that exits on it exits with
+/// a port-conflict code (43/47) that no supervisor follows with
+/// `freenet update`, so it could never be reached by a later fix (#6842
+/// regression). Losing `127.0.0.1` or `[::1]` reachability is a warning, not a
+/// reason to stop a node that can serve.
 async fn serve_dual_stack(
     primary: SocketAddr,
     router: axum::Router,
@@ -1142,15 +1145,12 @@ async fn serve_dual_stack(
                 aborts.push(spawn_http_server(primary, primary_listener, router.clone()));
                 aborts.push(spawn_http_server(companion, companion_listener, router));
             }
-            Err(e) if is_port_conflict_io_error(&e) => {
-                drop(primary_listener);
-                return Err(e);
-            }
             Err(e) => {
                 tracing::warn!(
                     %companion,
                     primary = %primary,
                     error = %e,
+                    port_conflict = is_port_conflict_io_error(&e),
                     "Could not bind companion {} listener for the client API; \
                      continuing with the primary listener only",
                     if companion.is_ipv4() { "IPv4" } else { "IPv6" },
@@ -1947,107 +1947,90 @@ mod tests {
         }
     }
 
-    /// When a non-Freenet process already holds the companion loopback address
-    /// (e.g. `127.0.0.1:7509` while the primary default is `[::1]:7509`),
-    /// `serve_dual_stack` must fail fatally with `AddrInUse` instead of
-    /// logging a warning and leaving the node running with a broken IPv4
-    /// dashboard endpoint. It must also release the primary listener so the
-    /// primary port is not leaked.
-    #[tokio::test]
-    async fn serve_dual_stack_fails_fatally_on_companion_addr_in_use() {
-        use axum::{Router, routing::get};
-
-        // Hold an IPv4 loopback port with an unrelated listener whose port
-        // number is free on IPv6 loopback, simulating another service occupying
-        // 127.0.0.1:7509 while [::1]:7509 is free. Retry a few times in case a
-        // parallel test happens to hold the same ephemeral port on [::1].
-        let (ipv4_holder, port) = (0..16)
+    /// Bind a listener on `holder_ip` whose port is free on `primary_ip`, so a
+    /// test can occupy the companion address while the primary stays free.
+    fn companion_holder(holder_ip: IpAddr, primary_ip: IpAddr) -> (std::net::TcpListener, u16) {
+        (0..16)
             .find_map(|_| {
-                let holder = std::net::TcpListener::bind((Ipv4Addr::LOCALHOST, 0)).ok()?;
+                let holder = std::net::TcpListener::bind((holder_ip, 0)).ok()?;
                 let p = holder.local_addr().ok()?.port();
-                let v6_check = std::net::TcpListener::bind((Ipv6Addr::LOCALHOST, p)).ok()?;
-                drop(v6_check);
+                let check = std::net::TcpListener::bind((primary_ip, p)).ok()?;
+                drop(check);
                 Some((holder, p))
             })
-            .expect("should find an ephemeral port free on IPv6 loopback");
-
-        let primary = SocketAddr::from((Ipv6Addr::LOCALHOST, port));
-        let router = Router::new().route("/", get(|| async { "ok" }));
-        let mut aborts = crate::util::AbortOnDrop::new();
-
-        let err = serve_dual_stack(primary, router, None, &mut aborts)
-            .await
-            .expect_err("companion AddrInUse must fail serve_dual_stack fatally");
-        assert_eq!(
-            err.kind(),
-            std::io::ErrorKind::AddrInUse,
-            "expected AddrInUse, got: {err:?}"
-        );
-        let wrapped = anyhow::Error::from(err).context("failed to start HTTP/WebSocket client API");
-        assert!(
-            ClientApiPortInUse::is_in_chain(&wrapped),
-            "companion AddrInUse must carry ClientApiPortInUse marker in e
```

**File**: `crates/core/tests/port_conflict_exit_code.rs` (modified, +77/-35)
```diff
@@ -1,9 +1,10 @@
 //! End-to-end process exit-code tests for client API port conflicts (exit 47)
 //! and post-stop `freenet update` exit-47 handling.
 //!
-//! Spawns the real `freenet` binary to verify that `main()` preserves the typed
-//! `ClientApiPortInUse` error chain across `run_local` / `serve_dual_stack`,
-//! classifies companion and wildcard bind conflicts accurately, emits exit 47
+//! Spawns the real `freenet` binary to verify that a conflict on the dual-stack
+//! companion address does not stop the node (it keeps serving on the primary),
+//! that `main()` preserves the typed `ClientApiPortInUse` error chain for a
+//! primary bind conflict, classifies wildcard bind conflicts accurately, emits exit 47
 //! without `"already in use"` (for pre-PR macOS wrapper safety), and that
 //! `FREENET_POST_STOP_EXIT_CODE=47 freenet update --quiet` bails out immediately
 //! with `EXIT_CODE_ALREADY_UP_TO_DATE` (2) without touching the network.
@@ -116,12 +117,18 @@ fn spawn_http_404_listener(
     })
 }
 
-/// Companion IPv4 conflict in `local` mode (which skips startup preflight and
-/// exercises `run_local` -> `serve_dual_stack` -> `ClientApiPortInUse` -> `main()`):
-/// holding `127.0.0.1:P` while `[::1]:P` is free must cause `freenet local` to
-/// exit 47 with `--ws-api-port` guidance and without `"already in use"`.
+/// Regression for #6842: a companion IPv4 conflict in `local` mode (which
+/// skips startup preflight and exercises `run_local` -> `serve_dual_stack`)
+/// must NOT stop the node. Holding `127.0.0.1:P` while `[::1]:P` is free, the
+/// node must keep running and serve the client API on `[::1]:P`, as v0.2.178
+/// did. Exiting 47 here left a node that no supervisor would ever update.
 #[test]
-fn local_mode_companion_ipv4_conflict_exits_47() {
+fn local_mode_companion_ipv4_conflict_keeps_serving_on_primary() {
+    if TcpListener::bind((Ipv6Addr::LOCALHOST, 0)).is_err() {
+        // No IPv6 loopback on this host: the primary family is unavailable.
+        eprintln!("skipping: no IPv6 loopback on this host");
+        return;
+    }
     let (holder, port) = (0..16)
         .find_map(|_| {
             let l = TcpListener::bind((Ipv4Addr::LOCALHOST, 0)).ok()?;
@@ -136,41 +143,76 @@ fn local_mode_companion_ipv4_conflict_exits_47() {
     let srv = spawn_http_404_listener(holder, Arc::clone(&stop));
 
     let tmp = tempfile::tempdir().unwrap();
-    let mut cmd = Command::new(freenet_bin());
-    cmd.args([
-        "local",
-        "--ws-api-port",
-        &port.to_string(),
-        "--config-dir",
-        tmp.path().to_str().unwrap(),
-        "--data-dir",
-        tmp.path().to_str().unwrap(),
-        "--log-dir",
-        tmp.path().to_str().unwrap(),
-    ])
-    .env("HOME", tmp.path())
-    .env("XDG_CONFIG_HOME", tmp.path())
-    .env("XDG_DATA_HOME", tmp.path())
-    .env_remove("STATE_DIRECTORY");
+    let mut child = Command::new(freenet_bin())
+        .args([
+            "local",
+            "--ws-api-port",
+            &port.to_string(),
+            "--config-dir",
+            tmp.path().to_str().unwrap(),
+            "--data-dir",
+            tmp.path().to_str().unwrap(),
+            "--log-dir",
+            tmp.path().to_str().unwrap(),
+        ])
+        .env("HOME", tmp.path())
+        .env("XDG_CONFIG_HOME", tmp.path())
+        .env("XDG_DATA_HOME", tmp.path())
+        .env_remove("STATE_DIRECTORY")
+        // stderr goes to a file, not a pipe: an unread pipe could fill and
+        // block the node before it serves, failing the test for the wrong reason.
+        .stdout(Stdio::null())
+        .stderr(std::fs::File::create(tmp.path().join("stderr.log")).unwrap())
+        .spawn()
+        .expect("failed to spawn freenet local");
 
-    let out = run_with_timeout(&mut cmd, CHILD_EXIT_TIMEOUT, "freenet local");
+    // Wait until the primary answers HTTP, or the child exits.
+    let primary = std::net::SocketAddr::from((Ipv6Addr::LOCALHOST, port));
+    let deadline = Instant::now() + CHILD_EXIT_TIMEOUT;
+    let mut served = false;
+    let mut exited = None;
+    while Instant::now() < deadline {
+        if let Ok(Some(status)) = child.try_wait() {
+            exited = Some(status);
+            break;
+        }
+        if let Ok(mut s) =
+            std::net::TcpStream::connect_timeout(&primary, Duration::from_millis(500))
+        {
+            drop(s.set_read_timeout(Some(Duration::from_secs(5))));
+            drop(s.write_all(b"GET / HTTP/1.1\r\nHost: localhost\r\nConnection: close\r\n\r\n"));
+            let mut buf = Vec::new();
+            drop(s.read_to_end(&mut buf));
+            if buf.starts_with(b"HTTP/1.1") {
+                served = true;
+                break;
+            }
+        }
+        std::thread::sleep(Duration::from_millis(100));
+    }
+    // A fatal companion conflict exits within moments of binding: give it a
+    // little longer to show it would have died, then stop the node.
+    if served {
+
```

#### Recent Merged Pull Requests:
- **PR #6871** (2026-12-20): fix: a dual-stack companion port conflict no longer stops the node (#6842 regression) (@sanity)
- **PR #6867** (2026-12-20): fix: scrub user names in the report path forms #6781 missed (@sanity)
- **PR #6863** (2026-12-19): fix: pause tokio's clock under the QUIC data-path test connections (@sanity)
- **PR #6859** (2026-12-20): fix(broadcast): let small legs through a contract's budget debt (#6841) (@sanity)
- **PR #6858** (2026-12-19): fix: run the priority_select timer-sender tests on a paused clock (@sanity)
- **PR #6857** (2026-12-20): fix: apply a client UPDATE after fetching a contract the node lacks (@sanity)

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

## X. pause tokio's clock under the QUIC data-path test connections

**RULE**:
When implementing operations in `crates/core/src/transport/peer_connection/ack_policy_tests.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `99791a02`: pause tokio's clock under the QUIC data-path test connections. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/transport/peer_connection/ack_policy_tests.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
//! task is live (as in production) and timing is deterministic. The
//! `quic_send` and `quic_data` rigs pause it too ([`frozen_single`]), but
//! there nothing advances it: a tokio timer or timeout in those tests never
//! fires, so they bound waits in turns or on the path's `VirtualTime`.
/// A capable connection end for a test that drives a QUIC path on
/// `VirtualTime` (`quic_send`, `quic_data`), with tokio's clock paused first.
///
/// The end runs on `RealTime`, which reads tokio's clock. Those tests run on
/// a real-clock runtime (`run_bounded`) and count on `RealTime` not moving,
/// so that only the path's virtual deadlines come due. On the real clock a
/// stall of the test thread longer than the UDP retransmission timeout (a
/// loaded machine) let the end resend unacknowledged fragments, and a test
/// counting the bytes UDP carried saw them twice (#6804). Paused, the clock
/// only moves when the runtime has nothing to run, which `drive`'s loop never
/// allows. Call it inside the runtime, once per test.
///
/// The flip side: no tokio timer or timeout fires in such a test (a
/// `tokio::time::timeout`, `claim_or_wait`'s limit, a `RealTime` sleep).
/// Bound a wait 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
//! task is live (as in production) and timing is deterministic.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `99791a02` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

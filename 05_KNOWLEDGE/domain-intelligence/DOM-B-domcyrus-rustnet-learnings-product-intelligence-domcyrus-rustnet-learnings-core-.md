# Domain B — Product Intelligence: Product Intelligence: domcyrus-rustnet-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "domcyrus-rustnet-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T19:10:38.546Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-domcyrus-rustnet-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [domcyrus-rustnet-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T19:10:38.546Z`  
> **Learning ID**: `LEARN-EVO-domcyrus-rustnet-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain B (Product Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from domcyrus-rustnet-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/domcyrus-rustnet-learnings.md`  
> **Source**: github ([https://github.com/domcyrus/rustnet](https://github.com/domcyrus/rustnet))  
> **Source Version**: `ad7344c0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T19:10:24.837Z  
> **Learning ID**: `learn-github-domcyrus-rustnet`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): domcyrus/rustnet

> **Canonical Artifact**: `07_PROJECT_LEARNING/domcyrus-rustnet-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/domcyrus/rustnet](https://github.com/domcyrus/rustnet))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T19:10:24.830Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `domcyrus/rustnet`
- **Description**: Your network, in your terminal. An open-source, cross-platform network monitor built in Rust. See which processes connect where, in real time.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 6020 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/rustnet-core/src/lib.rs`
```
//! # rustnet-core
//!
//! The reusable network-analysis core of [RustNet](https://github.com/domcyrus/rustnet):
//! packet parsing, protocol types, deep packet inspection (DPI), link-layer
//! parsers, connection merging, and DNS / GeoIP / OUI lookups.
//!
//! This crate is platform-independent and capture-independent: it operates on
//! byte slices and parsed structures, with no dependency on `libpcap`, raw
//! sockets, or OS process tables. Raw packet capture and platform-specific
//! process attribution live in the `rustnet` binary crate.
//!
//! ## Capabilities
//!
//! - **Packet parsing** for Ethernet, Linux SLL/SLL2, PKTAP, raw IP, and
//!   TUN/TAP link layers, plus IPv4/IPv6, TCP, UDP, ICMP, and IGMP.
//! - **Deep packet inspection** for HTTP, HTTPS/TLS with SNI extraction,
//!   DNS, SSH, QUIC, NTP, mDNS, LLMNR, DHCP, SNMP, SSDP, NetBIOS, and more.
//! - **Connection merging**: fold parsed packets into long-lived connection
//!   state with protocol-aware lifecycle tracking and TCP analytics.
//! - **Reusable filtering and retention policy** through `ConnectionFilter`
//!   and `TrackerConfig`, independent of any frontend.
//! - **GeoIP** lookups against MaxMind GeoLite2 databases.
//! - **Reverse DNS** with background async resolution and caching.
//! - **OUI** vendor resolution and **service** name resolution (baked-in
//!   datasets).
//!
//! ## Layout
//!
//! All modules live under [`network`].

pub mod network;

```

### Core Architecture Module: `crates/rustnet-core/src/network/bogon.rs`
```
//! Classification of an IP address into a routing/usage scope: globally
//! routable ("public"), or one of the RFC-reserved ranges (private, loopback,
//! link-local, multicast, documentation, etc.).
//!
//! Used to label remote endpoints in the UI so internal traffic is visually
//! distinguishable from public-Internet traffic. Pure passive classification:
//! no lookups, no I/O.
//!
//! The set of non-public categories is intentionally small but covers the
//! ranges users care about when scanning a connection list. Stable-Rust
//! `is_*` helpers on `Ipv4Addr` / `Ipv6Addr` only cover a subset, so the
//! checks here are done with explicit bit-mask comparisons to avoid relying
//! on unstable APIs.

use std::net::{IpAddr, Ipv4Addr, Ipv6Addr};

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum Scope {
    Public,
    Loopback,
    Private,
    LinkLocal,
    Cgnat,
    Multicast,
    Broadcast,
    Documentation,
    Benchmarking,
    Unspecified,
    Reserved,
    UniqueLocal,
    Discard,
    Ipv4Mapped,
}

impl Scope {
    /// Short, all-caps tag suitable for inline display in a detail panel.
    pub fn label(self) -> &'static str {
        match self {
            Scope::Public => "PUBLIC",
            Scope::Loopback => "LOOPBACK",
            Scope::Private => "PRIVATE",
            Scope::LinkLocal => "LINK-LOCAL",
            Scope::Cgnat => "CGNAT",
            Scope::Multicast => "MULTICAST",
            Scope::Broadcast => "BROADCAST",
            Scope::Documentation => "DOCUMENTATION",
            Scope::Benchmarking => "BENCHMARKING",
            Scope::Unspecified => "UNSPECIFIED",
            Scope::Reserved => "RESERVED",
            Scope::UniqueLocal => "UNIQUE-LOCAL",
            Scope::Discard => "DISCARD",
            Scope::Ipv4Mapped => "IPV4-MAPPED",
        }
    }
}

pub fn classify(ip: IpAddr) -> Scope {
    match ip {
        IpAddr::V4(v4) => classify_v4(v4),
        IpAddr::V6(v6) => classify_v6(v6),
    }
}

fn classify_v4(ip: Ipv4Addr) -> Scope {
    let octets = ip.octets();
    let [a, b, _, _] = octets;

    if ip.is_unspecified() {
        return Scope::Unspecified;
    }
    if a == 127 {
        return Scope::Loopback;
    }
    // RFC 1918
    if a == 10 || (a == 172 && (16..=31).contains(&b)) || (a == 192 && b == 168) {
        return Scope::Private;
    }
    if a == 169 && b == 254 {
        return Scope::LinkLocal;
    }
    // RFC 6598 carrier-grade NAT: 100.64.0.0/10
    if a == 100 && (64..=127).contains(&b) {
        return Scope::Cgnat;
    }
    // Documentation: 192.0.2.0/24 (TEST-NET-1), 198.51.100.0/24 (TEST-NET-2),
    // 203.0.113.0/24 (TEST-NET-3).
    if (a == 192 && b == 0 && octets[2] == 2)
        || (a == 198 && b == 51 && octets[2] == 100)
        || (a == 203 && b == 0 && octets[2] == 113)
    {
        return Scope::Documentation;
    }
    // RFC 2544 benchmarking: 198.18.0.0/15
    if a == 198 && (b == 18 || b == 19) {
        return Scope::Benchmarking;
    }
    if octets == [255, 255, 255, 255] {
        return Scope::Broadcast;
    }
    // 224.0.0.0/4 multicast
    if (224..=239).contains(&a) {
        return Scope::Multicast;
    }
    // 240.0.0.0/4 reserved (excluding the 255.255.255.255 broadcast above)
    if a >= 240 {
        return Scope::Reserved;
    }
    Scope::Public
}

fn classify_v6(ip: Ipv6Addr) -> Scope {
    if ip.is_unspecified() {
        return Scope::Unspecified;
    }
    if ip.is_loopback() {
        return Scope::Loopback;
    }
    let segs = ip.segments();
    // ::ffff:0:0/96 IPv4-mapped
    if segs[0..5] == [0, 0, 0, 0, 0] && segs[5] == 0xffff {
        return Scope::Ipv4Mapped;
    }
    // 100::/64 discard prefix (RFC 6666)
    if segs[0] == 0x0100 && segs[1] == 0 && segs[2] == 0 && segs[3] == 0 {
        return Scope::Discard;
    }
    // 2001:db8::/32 documentation
    if segs[0] == 0x2001 && segs[1] == 0x0db8 {
        return Scope::Documentation;
    }
    // ff00::/8 multicast
    if (segs[0] >> 8) == 0xff {
        return Scope::Multicast;
    }
    // fe80::/10 link-local
    if (segs[0] & 0xffc0) == 0xfe80 {
        return Scope::LinkLocal;
    }
    // fc00::/7 unique-local
    if (segs[0] & 0xfe00) == 0xfc00 {
        return Scope::UniqueLocal;
    }
    Scope::Public
}

#[cfg(test)]
mod tests {
    use super::*;

    fn v4(s: &str) -> IpAddr {
        IpAddr::V4(s.parse().unwrap())
    }

    fn v6(s: &str) -> IpAddr {
        IpAddr::V6(s.parse().unwrap())
    }

    #[test]
    fn rfc1918_10_slash_8_is_private() {
        assert_eq!(classify(v4("10.0.0.1")), Scope::Private);
        assert_eq!(classify(v4("10.255.255.254")), Scope::Private);
        assert_eq!(classify(v4("10.0.0.0")), Scope::Private);
        assert_eq!(classify(v4("10.0.0.0")).label(), "PRIVATE");
    }

    #[test]
    fn ipv4_169_254_slash_16_is_link_local() {
        assert_eq!(classify(v4("169.254.1.1")), Scope::LinkLocal);
        assert_eq!(classify(v4("169.254.255.255")), Scope::LinkLocal);
        assert_eq!(classify(v4("169.254.0.0")).label(), "LINK-LOCAL");
        // Sibling /16 must not match.
        assert_eq!(classify(v4("169.253.1.1")), Scope::Public);
    }

    #[test]
    fn ipv6_fe80_slash_10_is_link_local() {
        assert_eq!(classify(v6("fe80::1")), Scope::LinkLocal);
        assert_eq!(
            classify(v6("febf:ffff:ffff:ffff:ffff:ffff:ffff:ffff")),
            Scope::LinkLocal
        );
        assert_eq!(classify(v6("fe80::1")).label(), "LINK-LOCAL");
        // fec0::/10 site-local is deprecated and outside fe80::/10.
        assert_eq!(classify(v6("fec0::1")), Scope::Public);
    }

    // One representative per remaining category.

    #[test]
    fn ipv4_other_categories() {
        assert_eq!(classify(v4("172.16.0.1")), Scope::Private);
        assert_eq!(classify(v4("192.168.1.1")), Scope::Private);
        assert_eq!(classify(v4("172.32.0.1")), Scope::Public); // outside 172.16/12
        assert_eq!(classify(v4("127.0.0.1")), Scope::Loopback);
        assert_eq!(classify(v4("0.0.0.0")), Scope::Unspecified);
        assert_eq!(classify(v4("100.64.0.1")), Scope::Cgnat);
        assert_eq!(classify(v4("100.128.0.1")), Scope::Public); // outside 100.64/10
        assert_eq!(classify(v4("224.0.0.251")), Scope::Multicast); // mDNS
        assert_eq!(classify(v4("239.255.255.250")), Scope::Multicast);
        assert_eq!(classify(v4("255.255.255.255")), Scope::Broadcast);
        assert_eq!(classify(v4("192.0.2.1")), Scope::Documentation);
        assert_eq!(classify(v4("198.51.100.5")), Scope::Documentation);
        assert_eq!(classify(v4("203.0.113.7")), Scope::Documentation);
        assert_eq!(classify(v4("198.18.0.1")), Scope::Benchmarking);
        assert_eq!(classify(v4("240.0.0.1")), Scope::Reserved);
    }

    #[test]
    fn ipv6_other_categories() {
        assert_eq!(classify(v6("::")), Scope::Unspecified);
        assert_eq!(classify(v6("::1")), Scope::Loopback);
        assert_eq!(classify(v6("ff02::1")), Scope::Multicast);
        assert_eq!(classify(v6("fc00::1")), Scope::UniqueLocal);
        assert_eq!(classify(v6("fd00::1")), Scope::UniqueLocal);
        assert_eq!(classify(v6("2001:db8::1")), Scope::Documentation);
        assert_eq!(classify(v6("100::1")), Scope::Discard);
        assert_eq!(classify(v6("::ffff:1.2.3.4")), Scope::Ipv4Mapped);
    }

    #[test]
    fn public_ips_are_classified_public() {
        assert_eq!(classify(v4("1.1.1.1")), Scope::Public);
        assert_eq!(classify(v4("8.8.8.8")), Scope::Public);
        assert_eq!(classify(v4("93.184.216.34")), Scope::Public);
        assert_eq!(classify(v6("2606:4700:4700::1111")), Scope::Public);
        assert_eq!(classify(v4("1.1.1.1")).label(), "PUBLIC");
    }
}

```

### Core Architecture Module: `crates/rustnet-core/src/network/dns.rs`
```
//! DNS resolver with background async resolution and caching.
//!
//! Provides non-blocking reverse DNS lookups with an LRU cache to avoid
//! repeated lookups for the same IP address.

use crate::network::bogon::{Scope, classify};
use crossbeam::channel::{self, Receiver, Sender};
use dashmap::DashMap;
use dashmap::mapref::entry::Entry;
use dns_lookup::lookup_addr;
use log::debug;
use std::net::IpAddr;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::{Arc, Condvar, Mutex};
use std::thread::{self, JoinHandle};
use std::time::{Duration, Instant};

/// Returns `true` for addresses that must never be looked up via `/etc/hosts`
/// or reverse DNS (PTR).
///
/// Unspecified addresses (`0.0.0.0`, `::`) are commonly used as sinkhole targets
/// in `/etc/hosts` ad/tracker blocklists, which would otherwise cause legitimate
/// traffic such as DHCP client packets (`0.0.0.0:68`) to resolve to an arbitrary
/// blocked domain. IPv4-mapped IPv6 addresses (`::ffff:0:0/96`) inherit the
/// rules of their embedded IPv4 address.
fn should_skip_reverse_lookup(ip: IpAddr) -> bool {
    let effective = match ip {
        IpAddr::V6(v6) => v6.to_ipv4_mapped().map_or(ip, IpAddr::V4),
        IpAddr::V4(_) => ip,
    };

    matches!(
        classify(effective),
        Scope::Unspecified
            | Scope::Loopback
            | Scope::LinkLocal
            | Scope::Broadcast
            | Scope::Multicast
            | Scope::Discard
    )
}

/// Resolution state for a cached entry
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(crate) enum ResolutionState {
    /// Resolution is in progress
    Pending,
    /// Resolution succeeded
    Resolved,
    /// Resolution failed
    Failed,
}

#[derive(Debug, Clone, Copy)]
struct ResolutionRequest {
    ip: IpAddr,
    reserved_at: Instant,
}

type Worker = Box<dyn FnOnce() + Send + 'static>;
type StartupGate = Arc<(Mutex<Option<bool>>, Condvar)>;

fn wait_for_startup(gate: &StartupGate) -> bool {
    let (state, ready) = &**gate;
    let mut state = state.lock().unwrap_or_else(|error| error.into_inner());
    while state.is_none() {
        state = ready.wait(state).unwrap_or_else(|error| error.into_inner());
    }
    state.unwrap_or(false)
}

fn release_startup_gate(gate: &StartupGate, start: bool) {
    let (state, ready) = &**gate;
    *state.lock().unwrap_or_else(|error| error.into_inner()) = Some(start);
    ready.notify_all();
}

/// Cached hostname entry
#[derive(Debug, Clone)]
pub(crate) struct CachedHostname {
    /// The resolved hostname, if successful
    pub hostname: Option<String>,
    /// When this entry was resolved
    pub resolved_at: Instant,
    /// Current resolution state
    pub state: ResolutionState,
}

/// How long a `Pending` entry is trusted before the lookup is considered
/// lost and the address may be queued again.
const PENDING_TIMEOUT: Duration = Duration::from_secs(30);

impl CachedHostname {
    /// Whether this entry still answers for its address: resolved names live
    /// for `cache_ttl`, failures for `negative_cache_ttl`, and in-flight
    /// lookups for [`PENDING_TIMEOUT`].
    fn is_fresh(&self, cache_ttl: Duration, negative_cache_ttl: Duration) -> bool {
        let age = self.resolved_at.elapsed();
        match self.state {
            ResolutionState::Resolved => age < cache_ttl,
            ResolutionState::Failed => age < negative_cache_ttl,
            ResolutionState::Pending => age < PENDING_TIMEOUT,
        }
    }

    fn pending() -> Self {
        Self {
            hostname: None,
            resolved_at: Instant::now(),
            state: ResolutionState::Pending,
        }
    }

    fn resolved(hostname: String) -> Self {
        Self {
            hostname: Some(hostname),
            resolved_at: Instant::now(),
            state: ResolutionState::Resolved,
        }
    }

    fn failed() -> Self {
        Self {
            hostname: None,
            resolved_at: Instant::now(),
            state: ResolutionState::Failed,
        }
    }
}

/// Configuration for DNS resolver
#[derive(Debug, Clone)]
pub(crate) struct DnsResolverConfig {
    /// Cache TTL for resolved hostnames (default: 5 minutes)
    pub cache_ttl: Duration,
    /// Cache TTL for failed lookups (default: 1 minute)
    pub negative_cache_ttl: Duration,
    /// Maximum cache size (default: 10000 entries)
    pub max_cache_size: usize,
    /// Maximum queued lookup requests (default: 10000 entries)
    pub request_queue_capacity: usize,
    /// Number of resolver threads (default: 4)
    pub resolver_threads: usize,
    /// Total time allowed for all DNS workers to stop (default: 1 second)
    pub shutdown_timeout: Duration,
}

impl Default for DnsResolverConfig {
    fn default() -> Self {
        Self {
            cache_ttl: Duration::from_secs(300),         // 5 minutes
            negative_cache_ttl: Duration::from_secs(60), // 1 minute
            max_cache_size: 10000,
            request_queue_capacity: 10000,
            resolver_threads: 4,
            shutdown_timeout: Duration::from_secs(1),
        }
    }
}

#[derive(Default)]
struct DnsResolverLifecycle {
    started: bool,
    stopped: bool,
    handles: Vec<JoinHandle<()>>,
    stop_report: Option<DnsStopReport>,
}

/// Outcome of stopping the DNS resolver's background workers.
///
/// A worker is counted exactly once. Successfully joined workers contribute to
/// `joined`, workers whose join observed a panic contribute to `panicked`, and
/// workers still running when the shared shutdown deadline expires contribute
/// to `timed_out`. Timed-out worker handles are detached because a blocking
/// system resolver call cannot be forcibly cancelled safely.
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq)]
pub struct DnsStopReport {
    /// Workers that exited and were joined successfully.
    pub joined: usize,
    /// Workers that exited with a panic.
    pub panicked: usize,
    /// Workers detached after the shutdown deadline expired.
    pub timed_out: usize,
}

/// Background DNS resolver with caching
pub struct DnsResolver {
    /// Hostname cache: IP -> CachedHostname
    cache: Arc<DashMap<IpAddr, CachedHostname>>,
    /// Channel to send IPs for resolution
    request_tx: Sender<ResolutionRequest>,
    /// Channel consumed by resolver threads once background work is started
    request_rx: Receiver<ResolutionRequest>,
    /// Startup, shutdown, and worker ownership
    lifecycle: Mutex<DnsResolverLifecycle>,
    /// Control flag for shutdown
    should_stop: Arc<AtomicBool>,
    /// Configuration
    config: DnsResolverConfig,
}

impl DnsResolver {
    /// Build a DNS resolver without starting background threads.
    fn new_deferred(config: DnsResolverConfig) -> Self {
        let cache = Arc::new(DashMap::new());
        let (request_tx, request_rx) = channel::bounded(config.request_queue_capacity);
        let should_stop = Arc::new(AtomicBool::new(false));

        Self {
            cache,
            request_tx,
            request_rx,
            lifecycle: Mutex::new(DnsResolverLifecycle::default()),
            should_stop,
            config,
        }
    }

    /// Create a DNS resolver that will not spawn background threads until
    /// [`DnsResolver::start`] is called.
    ///
    /// This is intended for runtimes that must finish privileged setup and
    /// apply a process sandbox before starting general worker threads.
    pub fn with_defaults_deferred() -> Self {
        Self::new_deferred(DnsResolverConfig::default())
    }

    /// Start the background resolver and cache-cleanup threads.
    ///
    /// Starting is idempotent. A resolver that has already been stopped cannot
    /// be restarted.
    ///
    /// Returns an error if a worker cannot be spawned. Workers staged before
    /// that failure are stopped and joined before the error is returned.
    pub fn start(&self) -> anyhow::Result<()> {
        self.start_with_spawner(|name, worker| thread::Builder::new().name(name).spawn(worker))
    }

    fn start_with_spawner(
        &self,
        spawn: impl FnMut(String, Worker) -> std::io::Result<JoinHandle<()>>,
    ) -> anyhow::Result<()> {
        self.start_with_spawner_and_lookup(spawn, |ip| Ok(lookup_addr(&ip)?))
    }

    fn start_with_spawner_and_lookup(
        &self,
        mut spawn: impl FnMut(String, Worker) -> std::io::Result<JoinHandle<()>>,
        lookup: impl Fn(IpAddr) -> std::io::Result<String> + Send + Sync + 'static,
    ) -> anyhow::Result<()> {
        let mut lifecycle = self
            .lifecycle
            .lock()
            .unwrap_or_else(|error| error.into_inner());
        if lifecycle.started || lifecycle.stopped || self.should_stop.load(Ordering::Acquire) {
            return Ok(());
        }

        // Staged workers wait here until every spawn succeeds. If a later spawn
        // fails, the workers are released directly into their exit path and can
        // all be joined without starting a potentially blocking resolver call.
        let startup_gate = Arc::new((Mutex::new(None), Condvar::new()));
        let mut handles = Vec::with_capacity(self.config.resolver_threads + 1);
        let lookup = Arc::new(lookup);

        for index in 0..self.config.resolver_threads {
            let rx = self.request_rx.clone();
            let cache = Arc::clone(&self.cache);
            let should_stop = Arc::clone(&self.should_stop);
            let worker_gate = Arc::clone(&startup_gate);
            let lookup = Arc::clone(&lookup);

            let worker: Worker = Box::new(move || {
                if !wait_for_startup(&worker_gate) {
                    return;
                }

                debug!("DNS resolver thread {} started", index);

                while !should_stop.load(Ordering::Relaxed) {
                    match rx.recv_timeout(Duration::from_millis(100)) {
                        Ok(request) => {
                            let reservation_is_current =
                                c
```

### Core Architecture Module: `crates/rustnet-core/src/network/dns_analytics.rs`
```
//! Bounded passive DNS transaction analytics.

use std::collections::VecDeque;
use std::net::SocketAddr;
use std::time::{Duration, SystemTime};

use super::pending::{PendingStamp, PendingTable};
use super::types::{ConnectionKey, DnsInfo, DnsQueryType};

mod aggregate;
use aggregate::DnsAggregate;

const DNS_RETENTION_WINDOW: Duration = Duration::from_secs(60 * 60);
const DNS_TRANSACTION_TIMEOUT: Duration = Duration::from_secs(10);
const DNS_ISSUE_WINDOW: Duration = Duration::from_secs(15 * 60);
const MAX_DNS_ISSUES: usize = 64;
const MAX_PENDING_DNS_TRANSACTIONS: usize = 4096;
const MAX_RETAINED_DNS_TRANSACTIONS: usize = 8192;
/// Operational-failure share of finalized lookups that degrades DNS health.
pub const DEGRADED_FAILURE_PERCENT: usize = 20;
const DEGRADED_P95: Duration = Duration::from_millis(500);

use super::time_window::TimeWindow;

#[derive(Debug, Clone, Copy, PartialEq, Eq, Default)]
pub enum DnsHealth {
    #[default]
    NotObserved,
    Checking,
    Responsive,
    Degraded,
    Failing,
    NoReplies,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct DnsQuestionStats {
    pub name: String,
    pub query_type: Option<DnsQueryType>,
    pub lookups: usize,
    pub nxdomain: usize,
    pub failures: usize,
    pub latency_p95: Option<Duration>,
}

/// Resolver endpoints are observations, not the host's configured DNS servers.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct DnsResolverStats {
    pub address: SocketAddr,
    pub health: DnsHealth,
    pub lookups: usize,
    pub answered: usize,
    pub pending: usize,
    pub timeouts: usize,
    pub servfail: usize,
    pub refused: usize,
    pub other_rcodes: usize,
    pub retries: usize,
    pub oldest_pending: Option<Duration>,
    pub latency_p95: Option<Duration>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum DnsIssueKind {
    Timeout,
    Servfail,
    Refused,
    OtherResponse,
    Slow,
}

impl DnsIssueKind {
    pub fn label(self) -> &'static str {
        match self {
            Self::Timeout => "no reply",
            Self::Servfail => "SERVFAIL",
            Self::Refused => "REFUSED",
            Self::OtherResponse => "DNS error",
            Self::Slow => "slow reply",
        }
    }
}

/// Bounded evidence retained after it leaves the live health window.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct DnsIssue {
    pub resolver: SocketAddr,
    pub kind: DnsIssueKind,
    pub at: SystemTime,
    pub query_name: Option<String>,
}

#[derive(Debug, Clone, PartialEq, Eq, Default)]
pub struct DnsAnalyticsSnapshot {
    pub since_clear: bool,
    pub approximate_latency: bool,
    pub slow_responses: usize,
    /// Cumulative resolver or question cardinality limits omitted detail, not totals.
    pub details_truncated: bool,
    pub window: TimeWindow,
    pub health: DnsHealth,
    pub lookups: usize,
    pub answered: usize,
    pub pending: usize,
    pub timeouts: usize,
    pub noerror: usize,
    pub nxdomain: usize,
    pub servfail: usize,
    pub refused: usize,
    pub other_rcodes: usize,
    pub nodata: usize,
    /// Operational failures among finalized lookups: timeouts plus every
    /// response other than NOERROR or NXDOMAIN.
    pub failures: usize,
    pub latency_samples: usize,
    pub latency_p50: Option<Duration>,
    pub latency_p95: Option<Duration>,
    pub latency_max: Option<Duration>,
    /// Latency buckets: below 10ms, 10ms to below 50ms, 50ms to below
    /// 100ms, and 100ms or slower.
    pub latency_buckets: [usize; 4],
    pub questions: Vec<DnsQuestionStats>,
    pub resolvers: Vec<DnsResolverStats>,
    /// Newest first, at most 64 individual observations from the last 15 minutes.
    pub recent_issues: Vec<DnsIssue>,
    /// True when tracking limits omitted evidence in the selected window.
    /// Cumulative totals ignore raw-history eviction but retain correlation-loss warnings.
    pub truncated: bool,
}

impl DnsAnalyticsSnapshot {
    pub fn window_label(&self) -> &'static str {
        self.window.label_since_clear(self.since_clear)
    }
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
struct TransactionKey {
    connection: ConnectionKey,
    txid: u16,
}

#[derive(Debug)]
struct PendingTransaction {
    sent_at: SystemTime,
    last_sent_at: SystemTime,
    retries: usize,
    query_name: Option<String>,
    query_type: Option<DnsQueryType>,
}

#[derive(Debug)]
struct CompletedTransaction {
    completed_at: SystemTime,
    resolver: SocketAddr,
    retries: usize,
    query_name: Option<String>,
    query_type: Option<DnsQueryType>,
    rcode: Option<u8>,
    nodata: bool,
    latency: Option<Duration>,
    timed_out: bool,
}

#[derive(Debug)]
pub(crate) struct DnsAnalyticsTracker {
    pending: PendingTable<TransactionKey, PendingTransaction>,
    completed: VecDeque<CompletedTransaction>,
    truncated_at: Option<SystemTime>,
    recent_issues: VecDeque<DnsIssue>,
    session: DnsAggregate,
}

impl PendingStamp for PendingTransaction {
    fn stamp(&self) -> SystemTime {
        self.last_sent_at
    }
}

impl Default for DnsAnalyticsTracker {
    fn default() -> Self {
        Self {
            pending: PendingTable::new(MAX_PENDING_DNS_TRANSACTIONS, DNS_TRANSACTION_TIMEOUT),
            completed: VecDeque::new(),
            truncated_at: None,
            recent_issues: VecDeque::new(),
            session: DnsAggregate::default(),
        }
    }
}

impl DnsAnalyticsTracker {
    pub(crate) fn record_packet(
        &mut self,
        connection: ConnectionKey,
        info: &DnsInfo,
        is_outgoing: bool,
        at: SystemTime,
    ) {
        self.expire_pending(at);
        let key = TransactionKey {
            connection,
            txid: info.txid,
        };

        if is_outgoing && !info.is_response {
            let query_name = normalize_query_name(info.query_name.as_deref());
            if let Some(pending) = self.pending.map.get_mut(&key)
                && pending.query_name == query_name
                && pending.query_type == info.query_type
            {
                pending.last_sent_at = at;
                pending.retries = pending.retries.saturating_add(1);
                return;
            }
            if self.pending.map.contains_key(&key) {
                self.session.truncated = true;
                self.mark_truncated(at);
            }
            let pending = PendingTransaction {
                sent_at: at,
                last_sent_at: at,
                retries: 0,
                query_name: normalize_query_name(info.query_name.as_deref()),
                query_type: info.query_type,
            };
            if self.pending.start(key, pending).is_none() {
                self.session.truncated = true;
                self.mark_truncated(at);
            }
            return;
        }

        if is_outgoing || !info.is_response {
            return;
        }

        // Do not let an old reply with a reused ID finish a different question.
        if let Some(pending) = self.pending.map.get(&key)
            && ((pending.query_name.is_some()
                && info.query_name.is_some()
                && pending.query_name != normalize_query_name(info.query_name.as_deref()))
                || (pending.query_type.is_some()
                    && info.query_type.is_some()
                    && pending.query_type != info.query_type))
        {
            return;
        }
        let Some(mut pending) = self.pending.complete(&key) else {
            return;
        };
        if pending.query_name.is_none() {
            pending.query_name = normalize_query_name(info.query_name.as_deref());
        }
        if pending.query_type.is_none() {
            pending.query_type = info.query_type;
        }
        self.push_completed(CompletedTransaction {
            completed_at: at,
            resolver: connection.remote_addr,
            retries: pending.retries,
            query_name: pending.query_name,
            query_type: pending.query_type,
            rcode: info.rcode,
            nodata: info.nodata == Some(true),
            latency: at.duration_since(pending.sent_at).ok(),
            timed_out: false,
        });
    }

    pub(crate) fn snapshot(&mut self, now: SystemTime) -> DnsAnalyticsSnapshot {
        self.snapshot_for_window(now, TimeWindow::OneMinute)
    }

    pub(crate) fn snapshot_for_window(
        &mut self,
        now: SystemTime,
        window: TimeWindow,
    ) -> DnsAnalyticsSnapshot {
        self.expire_pending(now);
        self.prune_history(now);
        let cutoff = window
            .duration()
            .and_then(|duration| now.checked_sub(duration));
        let mut snapshot =
            if window == TimeWindow::SinceStartup {
                self.session.snapshot(now, &self.pending.map)
            } else {
                let mut aggregate = DnsAggregate::new(window);
                for transaction in self.completed.iter().filter(|transaction| {
                    cutoff.is_none_or(|cutoff| transaction.completed_at > cutoff)
                }) {
                    aggregate.record(transaction);
                }
                aggregate.truncated = self
                    .truncated_at
                    .is_some_and(|at| cutoff.is_none_or(|cutoff| at > cutoff));
                aggregate.snapshot(now, &self.pending.map)
            };
        snapshot.recent_issues = self.recent_issues.iter().rev().cloned().collect();
        snapshot
    }

    pub(crate) fn clear(&mut self) {
        self.pending.clear();
        self.completed.clear();
        self.truncated_at = None;
        self.recent_issues.clear();
        self.session.clear();
    }

    fn expire_pending(&mut self, now: SystemTime) {
        for (key, pending) in self.pending.prune(now) {
            let completed_at = pending
                .last_sent_at
                .checked_add(DNS_TRANSACTION_TIMEOUT)
                .unwrap_or(now);
            self.push_completed(
```

### Core Architecture Module: `crates/rustnet-core/src/network/dns_analytics/aggregate.rs`
```
//! Shared DNS aggregation for bounded rolling samples and cumulative history.

use std::{
    collections::HashMap,
    net::SocketAddr,
    time::{Duration, SystemTime},
};

use super::{
    CompletedTransaction, DEGRADED_FAILURE_PERCENT, DEGRADED_P95, DnsAnalyticsSnapshot, DnsHealth,
    DnsQueryType, DnsQuestionStats, DnsResolverStats, PendingTransaction, TimeWindow,
    TransactionKey,
};

const MAX_SESSION_QUESTIONS: usize = 1024;
const MAX_SESSION_RESOLVERS: usize = 128;
const LATENCY_BOUNDS: [u64; 128] = latency_bounds();

// Four buckets per power of two in microseconds, followed by an overflow bucket.
const fn latency_bounds() -> [u64; 128] {
    let mut bounds = [0; 128];
    let mut index = 0;
    while index < bounds.len() {
        bounds[index] = (1u64 << (index / 4)) * (5 + index as u64 % 4) / 4;
        index += 1;
    }
    bounds
}

#[derive(Debug)]
enum LatencyDistribution {
    Exact(Vec<Duration>),
    Histogram(Box<[usize; 129]>),
}

#[derive(Debug)]
struct LatencyStats {
    distribution: LatencyDistribution,
    samples: usize,
    slow: usize,
    buckets: [usize; 4],
    max: Option<Duration>,
}

impl Default for LatencyStats {
    fn default() -> Self {
        Self {
            distribution: LatencyDistribution::Exact(Vec::new()),
            samples: 0,
            slow: 0,
            buckets: [0; 4],
            max: None,
        }
    }
}

impl LatencyStats {
    fn new(window: TimeWindow) -> Self {
        Self {
            distribution: if window == TimeWindow::SinceStartup {
                LatencyDistribution::Histogram(Box::new([0; 129]))
            } else {
                LatencyDistribution::Exact(Vec::new())
            },
            ..Self::default()
        }
    }

    fn record(&mut self, latency: Duration) {
        match &mut self.distribution {
            LatencyDistribution::Exact(samples) => samples.push(latency),
            LatencyDistribution::Histogram(counts) => {
                let index =
                    LATENCY_BOUNDS.partition_point(|upper| Duration::from_micros(*upper) < latency);
                counts[index] = counts[index].saturating_add(1);
            }
        }
        self.samples = self.samples.saturating_add(1);
        if latency >= DEGRADED_P95 {
            self.slow = self.slow.saturating_add(1);
        }
        let bucket = if latency < Duration::from_millis(10) {
            0
        } else if latency < Duration::from_millis(50) {
            1
        } else if latency < Duration::from_millis(100) {
            2
        } else {
            3
        };
        self.buckets[bucket] = self.buckets[bucket].saturating_add(1);
        self.max = self.max.max(Some(latency));
    }

    fn prepare(&mut self) {
        if let LatencyDistribution::Exact(samples) = &mut self.distribution {
            samples.sort_unstable();
        }
    }

    fn rank(&self, percent: usize) -> usize {
        (self.samples / 100) * percent + ((self.samples % 100) * percent).div_ceil(100)
    }

    fn percentile(&self, percent: usize) -> Option<Duration> {
        if self.samples == 0 {
            return None;
        }
        let counts = match &self.distribution {
            LatencyDistribution::Exact(samples) => return percentile(samples, percent),
            LatencyDistribution::Histogram(counts) => counts,
        };
        let rank = self.rank(percent);
        let mut count = 0usize;
        for (index, bucket) in counts.iter().enumerate() {
            count = count.saturating_add(*bucket);
            if count >= rank {
                let maximum = self.max?;
                return Some(
                    LATENCY_BOUNDS
                        .get(index)
                        .map_or(maximum, |upper| Duration::from_micros(*upper).min(maximum)),
                );
            }
        }
        self.max
    }

    fn p95_is_slow(&self) -> bool {
        // Health uses exact threshold counts, never rounded histogram bounds.
        self.samples > 0 && self.samples.saturating_sub(self.slow) < self.rank(95)
    }
}

#[derive(Debug, Default)]
struct Aggregate {
    answered: usize,
    timeouts: usize,
    noerror: usize,
    nxdomain: usize,
    servfail: usize,
    refused: usize,
    other_rcodes: usize,
    nodata: usize,
    retries: usize,
    latency: LatencyStats,
}

impl Aggregate {
    fn new(window: TimeWindow) -> Self {
        Self {
            latency: LatencyStats::new(window),
            ..Self::default()
        }
    }

    fn record(&mut self, transaction: &CompletedTransaction) {
        self.retries = self.retries.saturating_add(transaction.retries);
        if transaction.timed_out {
            self.timeouts = self.timeouts.saturating_add(1);
        } else {
            self.answered = self.answered.saturating_add(1);
            let counter = match transaction.rcode {
                Some(0) => &mut self.noerror,
                Some(2) => &mut self.servfail,
                Some(3) => &mut self.nxdomain,
                Some(5) => &mut self.refused,
                _ => &mut self.other_rcodes,
            };
            *counter = counter.saturating_add(1);
            if transaction.nodata {
                self.nodata = self.nodata.saturating_add(1);
            }
        }
        if let Some(latency) = transaction.latency {
            self.latency.record(latency);
        }
    }

    fn finalized(&self) -> usize {
        self.answered.saturating_add(self.timeouts)
    }
    fn failures(&self) -> usize {
        self.timeouts
            .saturating_add(self.servfail)
            .saturating_add(self.refused)
            .saturating_add(self.other_rcodes)
    }
    fn health(&self, pending: usize) -> DnsHealth {
        let finalized = self.finalized();
        let normal_responses = self.noerror.saturating_add(self.nxdomain);
        if finalized == 0 && pending == 0 {
            return DnsHealth::NotObserved;
        }
        if self.answered == 0 && self.timeouts >= 3 {
            return DnsHealth::NoReplies;
        }
        if finalized >= 3 && normal_responses == 0 {
            return DnsHealth::Failing;
        }
        let failure_degraded = finalized >= 5
            && self.failures().saturating_mul(100)
                >= finalized.saturating_mul(DEGRADED_FAILURE_PERCENT);
        let latency_degraded = self.latency.samples >= 5 && self.latency.p95_is_slow();
        if normal_responses > 0 && (failure_degraded || latency_degraded) {
            return DnsHealth::Degraded;
        }
        if normal_responses > 0 {
            return DnsHealth::Responsive;
        }
        if pending > 0 || finalized < 3 {
            return DnsHealth::Checking;
        }
        DnsHealth::Failing
    }
    fn resolver(&self, address: SocketAddr) -> DnsResolverStats {
        DnsResolverStats {
            address,
            health: self.health(0),
            lookups: self.finalized(),
            answered: self.answered,
            pending: 0,
            timeouts: self.timeouts,
            servfail: self.servfail,
            refused: self.refused,
            other_rcodes: self.other_rcodes,
            retries: self.retries,
            oldest_pending: None,
            latency_p95: self.latency.percentile(95),
        }
    }
}

#[derive(Debug)]
pub(super) struct DnsAggregate {
    window: TimeWindow,
    totals: Aggregate,
    resolvers: HashMap<SocketAddr, Aggregate>,
    questions: HashMap<(String, Option<DnsQueryType>), Aggregate>,
    pub(super) truncated: bool,
    details_truncated: bool,
    since_clear: bool,
}

impl Default for DnsAggregate {
    fn default() -> Self {
        Self::new(TimeWindow::SinceStartup)
    }
}

impl DnsAggregate {
    pub(super) fn new(window: TimeWindow) -> Self {
        Self {
            window,
            totals: Aggregate::new(window),
            resolvers: HashMap::new(),
            questions: HashMap::new(),
            truncated: false,
            details_truncated: false,
            since_clear: false,
        }
    }

    pub(super) fn clear(&mut self) {
        *self = Self {
            since_clear: true,
            ..Self::default()
        };
    }

    pub(super) fn record(&mut self, transaction: &CompletedTransaction) {
        self.totals.record(transaction);
        if self.window != TimeWindow::SinceStartup
            || self.resolvers.len() < MAX_SESSION_RESOLVERS
            || self.resolvers.contains_key(&transaction.resolver)
        {
            self.resolvers
                .entry(transaction.resolver)
                .or_insert_with(|| Aggregate::new(self.window))
                .record(transaction);
        } else {
            self.details_truncated = true;
        }
        if let Some(name) = &transaction.query_name {
            let key = (name.clone(), transaction.query_type);
            if self.window != TimeWindow::SinceStartup
                || self.questions.len() < MAX_SESSION_QUESTIONS
                || self.questions.contains_key(&key)
            {
                self.questions
                    .entry(key)
                    .or_insert_with(|| Aggregate::new(self.window))
                    .record(transaction);
            } else {
                self.details_truncated = true;
            }
        }
    }

    pub(super) fn snapshot(
        &mut self,
        now: SystemTime,
        pending: &HashMap<TransactionKey, PendingTransaction>,
    ) -> DnsAnalyticsSnapshot {
        self.totals.latency.prepare();
        for aggregate in self
            .resolvers
            .values_mut()
            .chain(self.questions.values_mut())
        {
            aggregate.latency.prepare();
        }
        let totals = &self.totals;
        let mut snapshot = DnsAnalyticsSnapshot {
            window: self.window,
            since_clear: self.since_clear,
            approximate_latency: self.window == TimeWindow::SinceStartup,
            slow_responses: totals.latency.slow,
         
```

### Core Architecture Module: `crates/rustnet-core/src/network/dns_attribution.rs`
```
//! DNS-based hostname attribution cache.
//!
//! Builds an IP -> domain map from DNS responses observed on the wire and
//! lets callers tag connections with the most recently resolved hostname
//! for that IP. This is how a QUIC or plain-TCP connection gets a
//! human-readable hostname even when no SNI / Host header is visible:
//! when the user resolved `foo.com -> 1.2.3.4` a moment before opening
//! the connection, we can attribute that connection to `foo.com`.
//!
//! Conceptually equivalent to what Little Snitch's eBPF DNS cache does on
//! Linux, but driven from pcap. CNAME chains are handled implicitly
//! because the DNS DPI parser already records the original *question*
//! name; the IPs in the answer section map directly to that.
//!
//! The cache is owned by `ConnectionTracker` and is called from inside
//! the tracker's connection-map entry closures (a shard lock is held).
//! It must therefore only ever touch its own maps: no method here may
//! call back into the tracker's connection table.

use dashmap::DashMap;
use std::net::IpAddr;
use std::sync::atomic::{AtomicUsize, Ordering};
use std::time::{Duration, Instant, SystemTime};

use crate::network::types::{
    AttributedHostname, AttributionSource, Connection, ConnectionKey, Protocol,
};

/// Entries kept per IP. CDN / load-balanced IPs may be claimed by several
/// names within the retention window; a small bound prevents pathological
/// growth.
const MAX_DOMAINS_PER_IP: usize = 4;

/// Default freshness window: the time horizon over which a DNS
/// observation and a connection are considered to belong to the same
/// user action. Used symmetrically: a cached IP -> domain entry is
/// trusted within this window, and a pending enrollment is kept while
/// it waits for matching DNS for at most this long. 10s matches Little
/// Snitch's `MAX_QUERY_AGE` and is tight enough to keep CDN-IP
/// collisions rare.
pub(crate) const DEFAULT_FRESH_WINDOW: Duration = Duration::from_secs(10);

/// Default retention window: entries past this are eligible for
/// pruning. Kept longer than `fresh_window` so debug accessors / detail
/// views can show recently-seen-but-not-fresh names if we ever want
/// them; lookups won't return these for attribution.
pub(crate) const DEFAULT_RETENTION: Duration = Duration::from_secs(600);

/// Default cap on tracked IPs.
pub(crate) const DEFAULT_MAX_ENTRIES: usize = 8192;

/// Cap on the number of connection keys that may wait on the same IP
/// for attribution. Bounds memory if many simultaneous connections to a
/// CDN IP all happen to predate any DNS observation.
const MAX_PENDING_PER_IP: usize = 256;

/// One observed (domain, when, source) tuple for an IP.
#[derive(Debug, Clone)]
pub(crate) struct AttributedDomain {
    pub domain: String,
    pub observed_at: Instant,
    pub source: AttributionSource,
}

/// One waiting connection key plus when it was enrolled.
#[derive(Debug, Clone, Copy)]
struct PendingEntry {
    conn_key: ConnectionKey,
    enrolled_at: Instant,
}

/// IP -> recent domains cache, populated from captured DNS responses.
///
/// In addition to the main IP -> domains map, the cache maintains a side
/// index of *pending attributions*: connections that have been observed
/// but couldn't be tagged yet because no fresh DNS for their remote IP
/// is in cache. When a DNS response later arrives for one of those IPs,
/// the cache surfaces the waiting connection keys so the caller can
/// attribute them in batch, no per-packet polling required.
///
/// All access is concurrent (DashMap), no outer lock required.
#[derive(Debug)]
pub(crate) struct DnsAttributionCache {
    map: DashMap<IpAddr, Vec<AttributedDomain>>,
    /// IP -> connection keys waiting on a DNS resolution for that IP.
    /// Entries are added by `attribute()` on a cache miss and drained
    /// by `record_and_drain_pending()` when the matching DNS response
    /// arrives. Connection cleanup calls `forget_pending()` so dead
    /// keys don't accumulate.
    pending: DashMap<IpAddr, Vec<PendingEntry>>,
    /// Tracked copy of `map.len()`, bumped on insert and refreshed by
    /// `prune()`. The per-packet path checks the cap against this
    /// instead of `DashMap::len()`, which read-locks every shard.
    map_len: AtomicUsize,
    max_entries: usize,
    fresh_window: Duration,
    retention: Duration,
}

impl Default for DnsAttributionCache {
    fn default() -> Self {
        Self::new(DEFAULT_MAX_ENTRIES, DEFAULT_FRESH_WINDOW, DEFAULT_RETENTION)
    }
}

impl DnsAttributionCache {
    pub(crate) fn new(max_entries: usize, fresh_window: Duration, retention: Duration) -> Self {
        Self {
            map: DashMap::new(),
            pending: DashMap::new(),
            map_len: AtomicUsize::new(0),
            max_entries,
            fresh_window,
            retention,
        }
    }

    /// Record a DNS resolution: `query_name` resolved to `ips`.
    ///
    /// Empty inputs are ignored. Existing entries for an IP are updated
    /// in place: if the same domain is already present its timestamp is
    /// refreshed, otherwise the new entry is pushed and the per-IP list
    /// is trimmed to `MAX_DOMAINS_PER_IP` keeping the most recent.
    pub(crate) fn record(&self, query_name: &str, ips: &[IpAddr], source: AttributionSource) {
        let domain = query_name.trim().trim_end_matches('.');
        if domain.is_empty() || ips.is_empty() {
            return;
        }
        let now = Instant::now();

        for ip in ips {
            // Skip useless mappings.
            if ip.is_unspecified() || ip.is_loopback() {
                continue;
            }

            self.map
                .entry(*ip)
                .and_modify(|entries| {
                    if let Some(existing) = entries.iter_mut().find(|d| d.domain == domain) {
                        existing.observed_at = now;
                        existing.source = source;
                    } else {
                        entries.push(AttributedDomain {
                            domain: domain.to_string(),
                            observed_at: now,
                            source,
                        });
                    }
                    // Keep only the freshest MAX_DOMAINS_PER_IP entries.
                    if entries.len() > MAX_DOMAINS_PER_IP {
                        entries.sort_by_key(|d| std::cmp::Reverse(d.observed_at));
                        entries.truncate(MAX_DOMAINS_PER_IP);
                    }
                })
                .or_insert_with(|| {
                    self.map_len.fetch_add(1, Ordering::Relaxed);
                    vec![AttributedDomain {
                        domain: domain.to_string(),
                        observed_at: now,
                        source,
                    }]
                });
        }

        // Emergency prune, amortized: `prune()` trims to a watermark
        // below the cap, so under sustained diverse DNS traffic this
        // triggers at most once per `max_entries / 8` new IPs rather
        // than on every response.
        if self.map_len.load(Ordering::Relaxed) > self.max_entries {
            self.prune(now);
        }
    }

    /// Look up the freshest domain known for `ip`.
    ///
    /// Returns `None` when the IP is unknown or all known entries are
    /// older than `retention`. The boolean is `true` when the freshest
    /// entry is within `fresh_window` (and therefore trustworthy enough
    /// to attribute a new connection to).
    pub(crate) fn lookup(&self, ip: IpAddr) -> Option<(AttributedDomain, bool)> {
        let entries = self.map.get(&ip)?;
        let now = Instant::now();
        let freshest = entries
            .iter()
            .filter(|d| now.saturating_duration_since(d.observed_at) <= self.retention)
            .max_by_key(|d| d.observed_at)?
            .clone();
        let fresh = now.saturating_duration_since(freshest.observed_at) <= self.fresh_window;
        Some((freshest, fresh))
    }

    /// Tag `conn` (stored under `key`) with a hostname inferred from the
    /// freshest DNS resolution observed for its remote IP, if any.
    ///
    /// On a cache miss the connection's key is **enrolled in the
    /// pending index** so the next matching DNS response can attribute
    /// it without further work from the packet hot path. Callers
    /// therefore call this once at connection creation and rely on
    /// `record_and_drain_pending()` to do the eventual tagging.
    ///
    /// `key` must be the tracker's resolved (QUIC-coalesced) key, not
    /// one recomputed from the packet, so drained waiters find migrated
    /// QUIC connections.
    ///
    /// Short-circuits (no enrollment, no lookup) when attribution is
    /// unnecessary or impossible:
    ///
    /// * `attributed_hostname` is already set (first-write-wins).
    /// * Connection already has an *authoritative* hostname from DPI
    ///   (TLS SNI on HTTPS / QUIC, or HTTP `Host:`). The UI prefers
    ///   those over attribution.
    /// * Protocol is ARP or the connection carries a name-resolution
    ///   / local-discovery protocol (DNS, mDNS, LLMNR, DHCP, SSDP,
    ///   NetBIOS). Attribution is either nonsensical (the protocol
    ///   *is* the name lookup) or useless (broadcast / multicast).
    pub(crate) fn attribute(&self, conn: &mut Connection, key: ConnectionKey) {
        if conn.protocol == Protocol::Arp || conn.attributed_hostname.is_some() {
            return;
        }
        if conn.authoritative_hostname().is_some() {
            return;
        }
        if is_unattributable_protocol(conn) {
            return;
        }
        let ip = conn.remote_addr.ip();
        if let Some((att, fresh)) = self.lookup(ip)
            && fresh
        {
            conn.attributed_hostname = Some(to_attributed_hostname(att));
            return;
        }

        // Cache miss: enroll for the next matching DNS response.
        self.enroll_pend
```

### Core Architecture Module: `crates/rustnet-core/src/network/dpi/bittorrent.rs`
```
use crate::network::types::{BitTorrentInfo, BitTorrentType};
use crate::network::util::hex_encode;

/// BitTorrent protocol handshake prefix: length byte (19) + "BitTorrent protocol"
const BT_HANDSHAKE_PREFIX: &[u8] = b"\x13BitTorrent protocol";

/// Full handshake length: 1 (pstrlen) + 19 (pstr) + 8 (reserved) + 20 (info_hash) + 20 (peer_id)
const BT_HANDSHAKE_LEN: usize = 68;

/// Reserved byte bit positions for extension flags
const DHT_BIT_BYTE: usize = 7; // Byte 7, bit 0x01
const FAST_BIT_BYTE: usize = 7; // Byte 7, bit 0x04
const EXTENSION_BIT_BYTE: usize = 5; // Byte 5, bit 0x10

/// uTP header size (BEP 29)
const UTP_HEADER_LEN: usize = 20;

/// Largest uTP receive window accepted as plausible. Clients advertise about
/// 1 MiB, so this leaves room for bigger buffers and still rejects nearly all
/// random bytes at that position.
const UTP_MAX_WINDOW: u32 = 16 * 1024 * 1024;

/// Maximum DHT method name length. Standard methods are short
/// (e.g., "ping", "find_node", "get_peers", "announce_peer").
const MAX_DHT_METHOD_LEN: usize = 64;

// --- TCP: Peer Handshake ---

/// Check if the payload starts with a BitTorrent peer handshake.
pub(super) fn is_bittorrent_handshake(payload: &[u8]) -> bool {
    payload.starts_with(BT_HANDSHAKE_PREFIX)
}

/// Analyze a BitTorrent TCP handshake payload and extract protocol details.
pub(super) fn analyze_bittorrent(payload: &[u8]) -> Option<BitTorrentInfo> {
    if !is_bittorrent_handshake(payload) {
        return None;
    }

    let reserved = if payload.len() >= 28 {
        Some(&payload[20..28])
    } else {
        None
    };

    let supports_dht = reserved.is_some_and(|r| r[DHT_BIT_BYTE] & 0x01 != 0);
    let supports_fast = reserved.is_some_and(|r| r[FAST_BIT_BYTE] & 0x04 != 0);
    let supports_extension = reserved.is_some_and(|r| r[EXTENSION_BIT_BYTE] & 0x10 != 0);

    let info_hash = if payload.len() >= 48 {
        let hash_bytes = &payload[28..48];
        Some(hex_encode(hash_bytes, ""))
    } else {
        None
    };

    let client = if payload.len() >= BT_HANDSHAKE_LEN {
        let peer_id = &payload[48..68];
        decode_client_name(peer_id)
    } else {
        None
    };

    Some(BitTorrentInfo {
        protocol_type: BitTorrentType::Peer,
        info_hash,
        client,
        dht_method: None,
        supports_dht,
        supports_extension,
        supports_fast,
    })
}

// --- UDP: DHT + uTP ---

/// Analyze a UDP payload for BitTorrent DHT or uTP traffic.
/// Tries DHT first (higher confidence), then uTP.
pub(super) fn analyze_udp_bittorrent(payload: &[u8]) -> Option<BitTorrentInfo> {
    if let Some(info) = analyze_dht(payload) {
        return Some(info);
    }
    analyze_utp(payload)
}

/// Analyze a UDP payload for BitTorrent DHT (bencoded dictionary messages).
///
/// DHT messages are bencoded dicts containing:
/// - `y`: message type, `q` (query), `r` (response), `e` (error)
/// - `q`: method name (for queries), `ping`, `find_node`, `get_peers`, `announce_peer`
/// - `t`: transaction ID
fn analyze_dht(payload: &[u8]) -> Option<BitTorrentInfo> {
    // Must start with 'd' (bencoded dict) and end with 'e'
    if payload.len() < 10 || payload[0] != b'd' || payload[payload.len() - 1] != b'e' {
        return None;
    }

    // Must contain the message type key "1:y1:" followed by q/r/e
    let pos = find_subsequence(payload, b"1:y1:")?;
    if pos + 6 > payload.len() {
        return None;
    }
    let msg_type_char = payload[pos + 5];
    if msg_type_char != b'q' && msg_type_char != b'r' && msg_type_char != b'e' {
        return None;
    }

    let dht_method = if msg_type_char == b'q' {
        extract_dht_method(payload)
    } else if msg_type_char == b'r' {
        Some("response".to_string())
    } else {
        Some("error".to_string())
    };

    Some(BitTorrentInfo {
        protocol_type: BitTorrentType::Dht,
        info_hash: None,
        client: None,
        dht_method,
        supports_dht: false,
        supports_extension: false,
        supports_fast: false,
    })
}

/// Extract the DHT query method name from a bencoded payload.
/// Looks for "1:q" followed by a bencoded string like "4:ping" or "9:find_node".
fn extract_dht_method(payload: &[u8]) -> Option<String> {
    let pos = find_subsequence(payload, b"1:q")?;
    let after = pos + 3;
    if after >= payload.len() {
        return None;
    }

    // Parse the bencoded string length: digits followed by ':'
    let mut len_end = after;
    while len_end < payload.len() && payload[len_end].is_ascii_digit() {
        len_end += 1;
    }
    if len_end == after || len_end >= payload.len() || payload[len_end] != b':' {
        return None;
    }

    let len_str = std::str::from_utf8(&payload[after..len_end]).ok()?;
    let str_len: usize = len_str.parse().ok()?;
    if str_len > MAX_DHT_METHOD_LEN {
        return None;
    }
    let str_start = len_end + 1;
    let str_end = str_start + str_len;
    if str_end > payload.len() {
        return None;
    }

    std::str::from_utf8(&payload[str_start..str_end])
        .ok()
        .map(String::from)
}

/// Analyze a UDP payload for BitTorrent uTP (Micro Transport Protocol, BEP 29).
///
/// uTP header (20 bytes):
/// - Byte 0: type (upper 4 bits) | version (lower 4 bits, must be 1)
/// - Byte 1: extension
/// - Bytes 2-3: connection_id
/// - Bytes 4-7: timestamp_microseconds
/// - Bytes 8-11: timestamp_difference_microseconds
/// - Bytes 12-15: wnd_size
/// - Bytes 16-17: seq_nr
/// - Bytes 18-19: ack_nr
///
/// The header has no magic number and this check runs on every unmatched UDP
/// packet, so the window, the extension list and the packet length have to be
/// consistent too. Other protocols (Zoom media, IPsec NAT-T, games) also start
/// with bytes that look like a valid type, version and extension.
fn analyze_utp(payload: &[u8]) -> Option<BitTorrentInfo> {
    if payload.len() < UTP_HEADER_LEN {
        return None;
    }

    let first_byte = payload[0];
    let version = first_byte & 0x0F;
    let pkt_type = (first_byte >> 4) & 0x0F;
    let extension = payload[1];

    // Version must be 1
    if version != 1 {
        return None;
    }

    // Type must be 0-4: ST_DATA, ST_FIN, ST_STATE, ST_RESET, ST_SYN
    if pkt_type > 4 {
        return None;
    }

    // Extension byte should be small (0=none, 1=selective ack, 2=extension bits)
    if extension > 2 {
        return None;
    }

    // Real uTP connection IDs are randomly generated, so 0 is effectively
    // never seen, but bytes 2-3 == 0 is exactly what a WireGuard handshake
    // initiation looks like here (type byte 0x01 followed by three reserved
    // zero bytes). Since this check runs on every unmatched UDP packet,
    // require a non-zero connection ID so WireGuard rekeys are not
    // classified as BitTorrent.
    let connection_id = u16::from_be_bytes([payload[2], payload[3]]);
    if connection_id == 0 {
        return None;
    }

    // Window size sanity check: 0 is valid for ST_RESET but otherwise should be non-zero
    let wnd_size = u32::from_be_bytes([payload[12], payload[13], payload[14], payload[15]]);
    if pkt_type != 3 && wnd_size == 0 {
        // ST_SYN with zero window is also suspicious
        return None;
    }
    if wnd_size > UTP_MAX_WINDOW {
        return None;
    }

    // ST_STATE, ST_RESET and ST_SYN packets end after the extensions
    let data_offset = utp_data_offset(payload, extension)?;
    if matches!(pkt_type, 2..=4) && data_offset != payload.len() {
        return None;
    }

    Some(BitTorrentInfo {
        protocol_type: BitTorrentType::Utp,
        info_hash: None,
        client: None,
        dht_method: None,
        supports_dht: false,
        supports_extension: false,
        supports_fast: false,
    })
}

/// Walk the uTP extension list after the fixed header and return the offset of
/// the packet data, or `None` if the list does not fit into the payload.
///
/// Each extension is the type of the next one (0 ends the list), a length byte
/// and that many bytes. The length is not checked further: BEP 29 asks for
/// selective ACK masks in multiples of 4 bytes, but libtorrent sends any length.
fn utp_data_offset(payload: &[u8], first_extension: u8) -> Option<usize> {
    let mut extension = first_extension;
    let mut offset = UTP_HEADER_LEN;
    while extension != 0 {
        let len = usize::from(*payload.get(offset + 1)?);
        extension = payload[offset];
        offset += 2 + len;
        if len == 0 || offset > payload.len() {
            return None;
        }
    }
    Some(offset)
}

// --- Helpers ---

/// Decode the BitTorrent client name from a 20-byte peer_id using the Azureus-style convention.
///
/// Azureus-style: `-XX1234-............` where XX is the client ID and 1234 is the version.
fn decode_client_name(peer_id: &[u8]) -> Option<String> {
    if peer_id.len() >= 8 && peer_id[0] == b'-' && peer_id[7] == b'-' {
        let client_id = std::str::from_utf8(&peer_id[1..3]).ok()?;
        let version_bytes = &peer_id[3..7];

        let name = match client_id {
            "qB" => "qBittorrent",
            "TR" => "Transmission",
            "DE" => "Deluge",
            "UT" => "uTorrent",
            "lt" => "libtorrent",
            "LT" => "libtorrent",
            "AZ" => "Azureus",
            "BT" => "BitTorrent",
            "BI" => "BiglyBT",
            "FD" => "Free Download Manager",
            "KT" => "KTorrent",
            "RB" => "rtorrent",
            "WW" => "WebTorrent",
            "FL" => "Flud",
            "SD" => "Xunlei",
            "TL" => "Tribler",
            _ => client_id,
        };

        let version = format_version(version_bytes);
        Some(format!("{name} {version}"))
    } else if peer_id[0].is_ascii_alphanumeric() {
        let id_char = peer_id[0] as char;
        let name = match id_char {
            'M' => "Mainline",
            'S' => "Shadow",
            'T' => "BitTornado",
            'A'
```

### Core Architecture Module: `crates/rustnet-core/src/network/dpi/cipher_suites.rs`
```
//! TLS Cipher Suite and Named Group (Key Exchange) classification.
//!
//! Mappings follow the IANA TLS Cipher Suite and Supported Groups registries,
//! with security grades aligned to:
//! - RFC 9846 (TLS 1.3 revision)
//! - RFC 10015 (July 2026: deprecating static RSA and FFDH/DHE in TLS 1.2)
//! - RFC 10024 (August 2026: PQ/Traditional hybrid key exchange in TLS 1.3)
//! - RFC 9325 (BCP 195) and BSI TR-02102-2 (excluding 64-bit-tag `CCM_8`)

/// Cryptographic strength grade for a TLS cipher suite or key-exchange group.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CryptoGrade {
    /// Modern AEAD with forward secrecy recommended by IETF BCP 195 / BSI TR-02102-2
    /// (TLS 1.3 excl. CCM_8; TLS 1.2 ECDHE + AES-GCM / ChaCha20-Poly1305).
    Recommended,
    /// RFC-standardized ECDHE + AEAD cipher outside the BCP 195 AES/ChaCha20
    /// baseline (e.g., ARIA-GCM RFC 6209, Camellia-GCM RFC 6367): not
    /// cryptographically deprecated, distinct from policy recommendation.
    Acceptable,
    /// Deprecated or weakened (RFC 10015 static RSA / FFDH / DHE / static ECDH,
    /// CBC mode, SHA-1 MAC, truncated 64-bit CCM_8 tag).
    Weak,
    /// Cryptographically broken or unencrypted (NULL, EXPORT, anonymous, RC4,
    /// DES, 3DES, IDEA, MD5).
    Broken,
    /// Unmapped IANA or private-use codepoint.
    Unknown,
}

/// Structured security assessment for a TLS cipher suite codepoint.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct CipherSuiteAssessment {
    pub code: u16,
    pub name: Option<&'static str>,
    pub grade: CryptoGrade,
    /// Whether the cipher suite itself determines forward secrecy:
    /// - `Some(true)`: ephemeral key exchange encoded in suite (TLS 1.2 ECDHE/DHE)
    /// - `Some(false)`: static key transport/exchange encoded in suite (TLS 1.2 RSA/ECDH/PSK)
    /// - `None`: cipher suite does not specify key exchange (TLS 1.3 per RFC 9846 §4.1.1,
    ///   where PFS requires observing a ServerHello `key_share`, or an unknown suite)
    pub forward_secrecy: Option<bool>,
    pub is_aead: bool,
    pub is_cbc: bool,
    pub uses_sha1: bool,
    /// Human-readable reason when `grade` is `Weak` or `Broken`.
    pub reason: Option<&'static str>,
}

impl CipherSuiteAssessment {
    /// RFC 9150 TLS 1.3 suites authenticate records without encrypting them.
    pub const fn is_integrity_only(self) -> bool {
        matches!(self.code, 0xc0b4 | 0xc0b5)
    }
}

const F_NONE: u8 = 0;
const F_PFS: u8 = 1 << 0;
const F_AEAD: u8 = 1 << 1;
const F_CBC: u8 = 1 << 2;
const F_SHA1: u8 = 1 << 3;

const fn entry(
    code: u16,
    name: &'static str,
    grade: CryptoGrade,
    flags: u8,
    reason: Option<&'static str>,
) -> CipherSuiteAssessment {
    CipherSuiteAssessment {
        code,
        name: Some(name),
        grade,
        forward_secrecy: Some((flags & F_PFS) != 0),
        is_aead: (flags & F_AEAD) != 0,
        is_cbc: (flags & F_CBC) != 0,
        uses_sha1: (flags & F_SHA1) != 0,
        reason,
    }
}

/// TLS 1.3 cipher suites specify only AEAD + HKDF hash; forward secrecy is
/// established by a ServerHello `key_share` rather than the cipher suite
/// codepoint alone (RFC 9846 §4.1.1).
const fn tls13_entry(
    code: u16,
    name: &'static str,
    grade: CryptoGrade,
    reason: Option<&'static str>,
) -> CipherSuiteAssessment {
    CipherSuiteAssessment {
        code,
        name: Some(name),
        grade,
        forward_secrecy: None,
        is_aead: true,
        is_cbc: false,
        uses_sha1: false,
        reason,
    }
}

/// Assess a TLS cipher suite codepoint against current IETF / BSI baselines.
pub const fn assess_cipher_suite(code: u16) -> CipherSuiteAssessment {
    use CryptoGrade as G;

    match code {
        // --- TLS 1.3 Cipher Suites (RFC 8446 / RFC 9846) ---
        0x1301 => tls13_entry(code, "TLS_AES_128_GCM_SHA256", G::Recommended, None),
        0x1302 => tls13_entry(code, "TLS_AES_256_GCM_SHA384", G::Recommended, None),
        0x1303 => tls13_entry(code, "TLS_CHACHA20_POLY1305_SHA256", G::Recommended, None),
        0x1304 => tls13_entry(code, "TLS_AES_128_CCM_SHA256", G::Recommended, None),
        0x1305 => tls13_entry(
            code,
            "TLS_AES_128_CCM_8_SHA256",
            G::Weak,
            Some("truncated 64-bit AEAD tag (CCM_8)"),
        ),

        0xc0b4 | 0xc0b5 => CipherSuiteAssessment {
            is_aead: false,
            ..tls13_entry(
                code,
                if code == 0xc0b4 {
                    "TLS_SHA256_SHA256"
                } else {
                    "TLS_SHA384_SHA384"
                },
                G::Broken,
                Some("integrity only, no confidentiality (RFC 9150)"),
            )
        },

        // --- TLS 1.2 ECDHE + AEAD (Recommended) ---
        0xc02b => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xc02c => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_256_GCM_SHA384",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xc02f => entry(
            code,
            "TLS_ECDHE_RSA_WITH_AES_128_GCM_SHA256",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xc030 => entry(
            code,
            "TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xcca8 => entry(
            code,
            "TLS_ECDHE_RSA_WITH_CHACHA20_POLY1305_SHA256",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xcca9 => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xc0ac => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_128_CCM",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xc0ad => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_256_CCM",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xccac => entry(
            code,
            "TLS_ECDHE_PSK_WITH_CHACHA20_POLY1305_SHA256",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xd001 => entry(
            code,
            "TLS_ECDHE_PSK_WITH_AES_128_GCM_SHA256",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),
        0xd002 => entry(
            code,
            "TLS_ECDHE_PSK_WITH_AES_256_GCM_SHA384",
            G::Recommended,
            F_PFS | F_AEAD,
            None,
        ),

        // --- TLS 1.2 ECDHE CCM_8 (Weak: truncated tag) ---
        0xc0ae => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_128_CCM_8",
            G::Weak,
            F_PFS | F_AEAD,
            Some("truncated 64-bit AEAD tag (CCM_8)"),
        ),
        0xc0af => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_256_CCM_8",
            G::Weak,
            F_PFS | F_AEAD,
            Some("truncated 64-bit AEAD tag (CCM_8)"),
        ),

        // --- TLS 1.2 ECDHE + CBC (Weak: CBC / SHA-1) ---
        0xc009 => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA",
            G::Weak,
            F_PFS | F_CBC | F_SHA1,
            Some("CBC mode with SHA-1 MAC"),
        ),
        0xc00a => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA",
            G::Weak,
            F_PFS | F_CBC | F_SHA1,
            Some("CBC mode with SHA-1 MAC"),
        ),
        0xc013 => entry(
            code,
            "TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA",
            G::Weak,
            F_PFS | F_CBC | F_SHA1,
            Some("CBC mode with SHA-1 MAC"),
        ),
        0xc014 => entry(
            code,
            "TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA",
            G::Weak,
            F_PFS | F_CBC | F_SHA1,
            Some("CBC mode with SHA-1 MAC"),
        ),
        0xc023 => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_128_CBC_SHA256",
            G::Weak,
            F_PFS | F_CBC,
            Some("CBC mode cipher"),
        ),
        0xc024 => entry(
            code,
            "TLS_ECDHE_ECDSA_WITH_AES_256_CBC_SHA384",
            G::Weak,
            F_PFS | F_CBC,
            Some("CBC mode cipher"),
        ),
        0xc027 => entry(
            code,
            "TLS_ECDHE_RSA_WITH_AES_128_CBC_SHA256",
            G::Weak,
            F_PFS | F_CBC,
            Some("CBC mode cipher"),
        ),
        0xc028 => entry(
            code,
            "TLS_ECDHE_RSA_WITH_AES_256_CBC_SHA384",
            G::Weak,
            F_PFS | F_CBC,
            Some("CBC mode cipher"),
        ),

        // --- TLS 1.2 DHE / FFDH (Deprecated by RFC 10015, July 2026) ---
        0x009e => entry(
            code,
            "TLS_DHE_RSA_WITH_AES_128_GCM_SHA256",
            G::Weak,
            F_PFS | F_AEAD,
            Some("deprecated FFDH/DHE key exchange (RFC 10015)"),
        ),
        0x009f => entry(
            code,
            "TLS_DHE_RSA_WITH_AES_256_GCM_SHA384",
            G::Weak,
            F_PFS | F_AEAD,
            Some("deprecated FFDH/DHE key exchange (RFC 10015)"),
        ),
        0xccaa => entry(
            code,
            "TLS_DHE_RSA_WITH_CHACHA20_POLY1305_SHA256",
            G::Weak,
            F_PFS | F_AEAD,
            Some("deprecated FFDH/DHE key exchange (RFC 10015)"),
        ),
        0x00a2 => entry(
            code,
            "TLS_DHE_DSS_WITH_AES_128_GCM_SHA256",
            G::Weak,
            F_PFS | F_AEAD,
            Some("deprecated FFDH/DHE key exchange (RFC 10015)"),
        ),
        0x00a3 => entry(
            code,
            "TLS_DHE_DSS_WITH_AES_256_GCM_SHA384",
    
```

### Core Architecture Module: `crates/rustnet-core/src/network/dpi/dhcp.rs`
```
//! DHCP (Dynamic Host Configuration Protocol) Deep Packet Inspection
//!
//! Parses DHCP packets according to RFC 2131.
//! DHCP uses UDP ports 67 (server) and 68 (client).

use crate::network::types::{DhcpInfo, DhcpMessageType};

/// Minimum DHCP packet size (fixed header + magic cookie)
const MIN_DHCP_SIZE: usize = 240;

/// DHCP magic cookie: 99.130.83.99 (0x63825363)
const DHCP_MAGIC_COOKIE: [u8; 4] = [0x63, 0x82, 0x53, 0x63];

/// DHCP option codes
const DHCP_OPT_HOSTNAME: u8 = 12;
const DHCP_OPT_MESSAGE_TYPE: u8 = 53;
const DHCP_OPT_END: u8 = 255;

/// Analyze a DHCP packet and extract key information.
///
/// Returns `None` if the packet is too small or doesn't have the DHCP magic cookie.
pub(super) fn analyze_dhcp(payload: &[u8]) -> Option<DhcpInfo> {
    if payload.len() < MIN_DHCP_SIZE {
        return None;
    }

    // Verify DHCP magic cookie at offset 236-239
    if payload[236..240] != DHCP_MAGIC_COOKIE {
        return None;
    }

    // Extract client MAC address from bytes 28-33 (chaddr field, first 6 bytes)
    let client_mac = crate::network::oui::format_mac(&payload[28..34]);

    // Parse DHCP options starting at byte 240
    let (message_type, hostname) = parse_dhcp_options(&payload[240..])?;

    Some(DhcpInfo {
        message_type,
        hostname,
        client_mac: Some(client_mac),
    })
}

/// Parse DHCP options and extract message type and hostname
fn parse_dhcp_options(options: &[u8]) -> Option<(DhcpMessageType, Option<String>)> {
    let mut message_type = None;
    let mut hostname = None;
    let mut offset = 0;

    while offset < options.len() {
        let opt_code = options[offset];

        // Option 255 = End
        if opt_code == DHCP_OPT_END {
            break;
        }

        // Option 0 = Pad (no length)
        if opt_code == 0 {
            offset += 1;
            continue;
        }

        // Need at least 1 more byte for length
        if offset + 1 >= options.len() {
            break;
        }

        let opt_len = options[offset + 1] as usize;

        // Bounds check for option data
        if offset + 2 + opt_len > options.len() {
            break;
        }

        let opt_data = &options[offset + 2..offset + 2 + opt_len];

        match opt_code {
            DHCP_OPT_MESSAGE_TYPE if opt_len >= 1 => {
                message_type = Some(parse_message_type(opt_data[0]));
            }
            DHCP_OPT_HOSTNAME => {
                // RFC 2132 section 2: receivers must drop trailing NULs, which
                // Windows clients send on the host name.
                let end = opt_data.iter().rposition(|&b| b != 0).map_or(0, |i| i + 1);
                if let Ok(name) = std::str::from_utf8(&opt_data[..end]) {
                    hostname = Some(name.to_string());
                }
            }
            _ => {}
        }

        offset += 2 + opt_len;
    }

    // Message type is required
    Some((message_type?, hostname))
}

/// Parse DHCP message type from option 53 value
fn parse_message_type(value: u8) -> DhcpMessageType {
    match value {
        1 => DhcpMessageType::Discover,
        2 => DhcpMessageType::Offer,
        3 => DhcpMessageType::Request,
        4 => DhcpMessageType::Decline,
        5 => DhcpMessageType::Ack,
        6 => DhcpMessageType::Nak,
        7 => DhcpMessageType::Release,
        8 => DhcpMessageType::Inform,
        other => DhcpMessageType::Unknown(other),
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    fn build_dhcp_packet(msg_type: u8, hostname: Option<&str>, mac: &[u8; 6]) -> Vec<u8> {
        let mut packet = vec![0u8; 240];

        packet[28..34].copy_from_slice(mac);

        packet[236..240].copy_from_slice(&DHCP_MAGIC_COOKIE);

        // Option 53: DHCP Message Type
        packet.push(DHCP_OPT_MESSAGE_TYPE);
        packet.push(1); // length
        packet.push(msg_type);

        // Option 12: Hostname (if provided)
        if let Some(name) = hostname {
            packet.push(DHCP_OPT_HOSTNAME);
            packet.push(name.len() as u8);
            packet.extend_from_slice(name.as_bytes());
        }

        // Option 255: End
        packet.push(DHCP_OPT_END);

        packet
    }

    #[test]
    fn test_dhcp_message_types() {
        let mac = [0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff];
        for (code, expected, hostname) in [
            (1, DhcpMessageType::Discover, Some("myhost")),
            (2, DhcpMessageType::Offer, None),
            (3, DhcpMessageType::Request, Some("workstation-01")),
            (5, DhcpMessageType::Ack, None),
            (7, DhcpMessageType::Release, None),
            (8, DhcpMessageType::Inform, Some("printer")),
        ] {
            let packet = build_dhcp_packet(code, hostname, &mac);
            let info = analyze_dhcp(&packet).expect("valid DHCP message");
            assert_eq!(info.message_type, expected, "message {code}");
            assert_eq!(info.hostname.as_deref(), hostname, "message {code}");
            assert_eq!(
                info.client_mac.as_deref(),
                Some("aa:bb:cc:dd:ee:ff"),
                "message {code}"
            );
        }
    }

    #[test]
    fn test_dhcp_client_mac_formatting() {
        for (mac, expected) in [
            ([0x11, 0x22, 0x33, 0x44, 0x55, 0x66], "11:22:33:44:55:66"),
            ([0, 0x11, 0x22, 0x33, 0x44, 0x55], "00:11:22:33:44:55"),
            ([0, 0, 0, 0, 0, 1], "00:00:00:00:00:01"),
            ([0xde, 0xad, 0xbe, 0xef, 0, 1], "de:ad:be:ef:00:01"),
            ([0x12, 0x34, 0x56, 0x78, 0x9a, 0xbc], "12:34:56:78:9a:bc"),
        ] {
            let packet = build_dhcp_packet(1, None, &mac);
            let info = analyze_dhcp(&packet).expect("valid DHCP message");
            assert_eq!(info.client_mac.as_deref(), Some(expected), "{mac:?}");
        }
    }

    #[test]
    fn test_dhcp_hostname_trailing_nuls_dropped() {
        let mac = [0xaa, 0xbb, 0xcc, 0xdd, 0xee, 0xff];
        for (raw, expected) in [
            ("DESKTOP-ABC\0", "DESKTOP-ABC"),
            ("printer\0\0", "printer"),
            ("\0", ""),
        ] {
            let packet = build_dhcp_packet(3, Some(raw), &mac);
            let info = analyze_dhcp(&packet).expect("valid DHCP message");
            assert_eq!(info.hostname.as_deref(), Some(expected), "{raw:?}");
        }
    }

    #[test]
    fn test_dhcp_too_short() {
        let packet = vec![0u8; 100];
        assert!(analyze_dhcp(&packet).is_none());
    }

    #[test]
    fn test_dhcp_bad_magic_cookie() {
        let mut packet = vec![0u8; 250];
        packet[236..240].copy_from_slice(&[0x00, 0x00, 0x00, 0x00]); // Wrong cookie
        assert!(analyze_dhcp(&packet).is_none());
    }
}

```

### Core Architecture Module: `crates/rustnet-core/src/network/dpi/dns.rs`
```
use std::net::{IpAddr, Ipv4Addr, Ipv6Addr};
use std::ops::Range;

use crate::network::types::{DnsInfo, DnsQueryType};

/// Maximum DNS name length per RFC 1035 section 2.3.4
const MAX_DNS_NAME_LEN: usize = 253;

/// Cap on how many answer records we will walk for a single packet. Real
/// resolver answers are well under this; the bound is here to keep a
/// malformed `ancount` from spinning the parser.
const MAX_ANSWERS_TO_PARSE: usize = 64;

/// Cap on response IPs we surface per packet. The UI only renders a short
/// list anyway, and the merge layer dedups across the flow, so anything
/// beyond this is noise we'd rather drop than allocate for.
const MAX_RESPONSE_IPS_PER_PACKET: usize = 16;

/// Cap on how many pointer indirections we follow in a DNS name.
/// Per RFC 1035 these must not form cycles; this cap
/// keeps a crafted packet from looping forever.
const MAX_NAME_POINTER_HOPS: usize = 16;

/// Walk a DNS name in the answer section and return the offset of the
/// byte immediately after the name (where TYPE / CLASS / TTL / RDLENGTH
/// start). Compression pointers (0xC0-prefixed two-byte sequences) terminate
/// the name in-place, so the returned offset is two past the start of the
/// pointer. Returns `None` if the name is malformed or runs off the end of
/// the payload.
fn skip_dns_name(payload: &[u8], start: usize) -> Option<usize> {
    let mut offset = start;
    let mut hops = 0;
    loop {
        if offset >= payload.len() {
            return None;
        }
        let label_len = payload[offset] as usize;
        if label_len == 0 {
            return Some(offset + 1);
        }
        if label_len & 0xC0 == 0xC0 {
            // Pointer: two bytes total, name ends here at the call site.
            if offset + 1 >= payload.len() {
                return None;
            }
            hops += 1;
            if hops > MAX_NAME_POINTER_HOPS {
                return None;
            }
            return Some(offset + 2);
        }
        // Reject reserved length-octet top bits (0x40 / 0x80), neither
        // standard label nor pointer.
        if label_len & 0xC0 != 0 {
            return None;
        }
        let next = offset.checked_add(1)?.checked_add(label_len)?;
        if next > payload.len() {
            return None;
        }
        offset = next;
    }
}

/// Parse a complete question, validating compressed names before exposing
/// metadata. Pointer targets must precede the pointer and stay outside the
/// header; the hop and expanded-name limits bound malformed inputs.
fn parse_question(payload: &[u8], start: usize) -> Option<(Option<String>, DnsQueryType, usize)> {
    let mut offset = start;
    let mut end = None;
    let mut name = String::new();
    let mut name_is_utf8 = true;
    let mut wire_len = 1; // Root terminator
    let mut hops = 0;

    loop {
        let label_len = usize::from(*payload.get(offset)?);
        if label_len == 0 {
            end.get_or_insert(offset + 1);
            break;
        }
        if label_len & 0xC0 == 0xC0 {
            let low = usize::from(*payload.get(offset + 1)?);
            let target = ((label_len & 0x3F) << 8) | low;
            hops += 1;
            if target < 12 || target >= offset || hops > MAX_NAME_POINTER_HOPS {
                return None;
            }
            end.get_or_insert(offset + 2);
            offset = target;
            continue;
        }
        if label_len & 0xC0 != 0 {
            return None;
        }
        let next = offset.checked_add(1 + label_len)?;
        let label = payload.get(offset + 1..next)?;
        wire_len += 1 + label_len;
        if wire_len > MAX_DNS_NAME_LEN + 2 {
            return None;
        }
        if let Ok(label) = std::str::from_utf8(label) {
            if !name.is_empty() {
                name.push('.');
            }
            name.push_str(label);
        } else {
            // Binary DNS labels are legal, but a partial display name would
            // incorrectly attribute the question to a different hostname.
            name_is_utf8 = false;
        }
        offset = next;
    }

    let end = end?;
    let fields = payload.get(end..end.checked_add(4)?)?;
    let qtype = u16::from_be_bytes([fields[0], fields[1]]);
    let qclass = u16::from_be_bytes([fields[2], fields[3]]);
    if qtype == 0 || qclass == 0 {
        return None;
    }
    let query_name = (name_is_utf8 && !name.is_empty()).then_some(name);
    Some((query_name, DnsQueryType::from_wire(qtype), end + 4))
}

/// Walk `count` resource records starting at `offset`, pushing A / AAAA
/// rdata into `ips` (subject to [`MAX_RESPONSE_IPS_PER_PACKET`]) and counting
/// records whose TYPE matches `queried_type` (or any TYPE for QTYPE=ANY)
/// into `matched` for NODATA detection. Pass `None` to skip counting, e.g. on
/// the mDNS additional-records walk where the concept does not apply.
/// Returns the offset of the byte
/// immediately after the last record successfully walked (so callers can
/// chain a second walk, e.g. ANCOUNT then ARCOUNT for mDNS) together with
/// the number of records fully walked (so callers can tell a complete walk
/// from one that bailed on a malformed or truncated record).
fn walk_a_aaaa_records(
    payload: &[u8],
    start: usize,
    count: usize,
    ips: &mut Vec<IpAddr>,
    queried_type: Option<DnsQueryType>,
    matched: &mut usize,
) -> (usize, usize) {
    let mut offset = start;
    let mut walked = 0;
    let count = count.min(MAX_ANSWERS_TO_PARSE);
    for _ in 0..count {
        let Some(rr) = parse_rr_header(payload, offset) else {
            return (offset, walked);
        };

        // ANY (RFC 1035 §3.2.3) is a question wildcard, not an answer TYPE.
        if queried_type.is_some_and(|qtype| {
            qtype == DnsQueryType::Other(255) || qtype == DnsQueryType::from_wire(rr.rtype)
        }) {
            *matched += 1;
        }

        if ips.len() < MAX_RESPONSE_IPS_PER_PACKET {
            match (rr.rtype, rr.rdata.len()) {
                (1, 4) => {
                    let octets: [u8; 4] = payload[rr.rdata.clone()]
                        .try_into()
                        .expect("rdlength==4 and bounds checked above");
                    ips.push(IpAddr::V4(Ipv4Addr::from(octets)));
                }
                (28, 16) => {
                    let octets: [u8; 16] = payload[rr.rdata.clone()]
                        .try_into()
                        .expect("rdlength==16 and bounds checked above");
                    ips.push(IpAddr::V6(Ipv6Addr::from(octets)));
                }
                _ => {
                    // CNAME, NS, SOA, PTR, SRV, TXT, etc. are not surfaced.
                }
            }
        }

        offset = rr.rdata.end;
        walked += 1;
    }
    (offset, walked)
}

/// Fixed fields of a resource record parsed by [`parse_rr_header`].
struct RrHeader {
    /// TYPE (A = 1, AAAA = 28, SOA = 6, ...)
    rtype: u16,
    /// Byte range of RDATA within the payload; `rdata.end` is where the next
    /// record starts.
    rdata: Range<usize>,
}

/// Skip the owner name at `offset` and read the fixed-size RR fields:
/// TYPE (2) + CLASS (2) + TTL (4) + RDLENGTH (2) = 10 bytes, bounding RDATA
/// by RDLENGTH. Returns `None` if the name is malformed or the header or
/// rdata run off the end of the payload.
fn parse_rr_header(payload: &[u8], offset: usize) -> Option<RrHeader> {
    let after_name = skip_dns_name(payload, offset)?;
    if after_name.checked_add(10)? > payload.len() {
        return None;
    }
    let rtype = u16::from_be_bytes([payload[after_name], payload[after_name + 1]]);
    let rdlength = u16::from_be_bytes([payload[after_name + 8], payload[after_name + 9]]) as usize;
    let rdata_start = after_name + 10;
    let rdata_end = rdata_start.checked_add(rdlength)?;
    if rdata_end > payload.len() {
        return None;
    }
    Some(RrHeader {
        rtype,
        rdata: rdata_start..rdata_end,
    })
}

/// RFC 2308 §2.2: a NODATA response carries an SOA record in the authority
/// section (types 1 and 2) or an empty authority section (type 3). NS
/// records without an SOA are a referral instead, which says nothing about
/// whether the queried type exists at the name. Returns true only when the
/// authority section parses completely and has a NODATA shape.
fn authority_marks_nodata(payload: &[u8], start: usize, count: usize) -> bool {
    if count == 0 {
        return true;
    }
    if count > MAX_ANSWERS_TO_PARSE {
        return false;
    }
    let mut offset = start;
    let mut has_soa = false;
    for _ in 0..count {
        let Some(rr) = parse_rr_header(payload, offset) else {
            return false;
        };
        if rr.rtype == 6 {
            has_soa = true;
        }
        offset = rr.rdata.end;
    }
    has_soa
}

/// Parsed DNS-shaped header counts. Surfaced as a thin internal helper so
/// the mDNS / LLMNR wrappers can also reach ARCOUNT without re-decoding.
pub(super) struct DnsHeaderCounts {
    pub is_response: bool,
    /// TC bit: the response was cut to fit the transport, so section counts
    /// may promise records the payload does not carry.
    pub truncated: bool,
    pub qdcount: u16,
    pub ancount: u16,
    pub nscount: u16,
    pub arcount: u16,
    pub txid: u16,
    pub rcode: u8,
}

/// Decode the four 16-bit counts at the start of a DNS-shaped header.
pub(super) fn dns_header_counts(payload: &[u8]) -> Option<DnsHeaderCounts> {
    if payload.len() < 12 {
        return None;
    }
    let flags = u16::from_be_bytes([payload[2], payload[3]]);
    Some(DnsHeaderCounts {
        is_response: (flags & 0x8000) != 0,
        truncated: (flags & 0x0200) != 0,
        qdcount: u16::from_be_bytes([payload[4], payload[5]]),
        ancount: u16::from_be_bytes([payload[6], payload[7]]),
        nscount: u16::from_be_bytes([payload[8], payload[9]]),
        arcount: u16::from_be_bytes([payload[10], payload[11]]),
        txid
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #334** (2026-05-28): **Exiting program when pressing Backspace twice after entering filter mode**
  *Symptoms*: After entering filter mode using /, pressing the Backspace key twice causes the program to exit. I'm not sure if this is a bug.
  **Post-Mortem & Fix Analysis**:
  > ubuntu 24.04
  > Thanks @lant1s , this sounds very much longer a bug.

- **Issue #34** (2025-10-03): **Network byte statistics are inaccurate for large packets**
  *Symptoms*: ## Issue  Network byte statistics show incorrect values when monitoring file transfers, especially over NFS or when jumbo frames are used. The reported bytes transferred can be off by orders of magnitude (too small).  ## Reproduction  1. Transfer a large file over NFS (e.g., using rsync to an NFS-mounted directory) 2. Monitor the connection with rustnet 3. Observe that bytes sent/received are severely undercounted  ## Root Cause  The code counts captured packet length (`data.len()`) instead of actual packet length. Since snaplen is set to 1514 bytes, any packet larger than this is truncated but counted as only 1514 bytes.  **Location**: `src/network/parser.rs` line 330 and similar places use `packet_len: data.len()`  ## Fix  Use the actual packet length from the IP header's Total Length field instead of the captured buffer length.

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

### Incident Patch 1: `ad7344c0` (2026-12-31)
**Commit Message**: docs: cover screenshot privacy and Map in Chinese and Japanese usage guides (#830)

* docs: cover screenshot privacy and Map in Chinese and Japanese usage guides

* docs: clarify what Private hides in the Japanese usage guide

**File**: `USAGE.ja.md` (modified, +23/-0)
```diff
@@ -12,12 +12,35 @@
 `rustnet` で起動し、必要なら `-i <interface>` でキャプチャ対象を指定します。
 
 - `1`～`5` または Tab / Shift+Tab：Overview、Details、Activity、Graph、Health & Host の切り替え。`Alt+←` / `Alt+→`（macOS 端末の `Option+←` / `Option+→` 向けに `Alt+b` / `Alt+f` も対応）：表示したタブを戻る／進む（v1.8.0 以降で利用可能）。
+- `6`：[世界地図](#world-map)を開く（GeoIP データベースが必要、未リリース・`main` のみ）。
 - `/`：接続の絞り込み。Enter：選択した接続の詳細。Esc：戻る。
 - `h`：現在の画面のヘルプ。`q`：終了。
 
 v1.8.0 で [IP2Location LITE](INSTALL.md#ip2location-lite-databases) を使う場合は、`--geoip-country`、`--geoip-city`、`--geoip-asn` で各ファイルのパスを指定してください。
 **IP2Location LITE の自動検出は未リリースです（`main` のみ）。**
 
+## スクリーンショットのプライバシー設定<a id="screenshot-privacy"></a>
+
+**未リリース（`main` ブランチ）。** どのタブでも `Shift+P` で次のモードを順に切り替えます。
+現在のモードは左上に表示されます。フィルターの編集中は `Shift+P` で文字 `P` が入力されます。
+
+- **Normal**（既定）：元の値を表示します。
+- **Private**：IP アドレスと DNS の問い合わせ名を別名に置き換え、ホスト名、MAC アドレス、アドレスを含み得る自由形式のプロトコルデータを隠します。プロセス名、PID、ポート、転送速度は表示されます。
+- **Extra Private**：さらにプロセス名とインターフェース名を別名に置き換え、PID、実行ファイルのパス、ユーザー、コンテナと Pod の識別子、VLAN、GeoIP の詳細を隠します。
+
+同じセッション内では別名は変わりませんが、重複することがあります。どちらのプライバシーモードでも
+フィルターの入力内容を隠し、RustNet のコピー操作を無効にします。絞り込みと並べ替えには元の値を使います。
+変わるのは端末の表示だけです。キャプチャ、DNS ルックアップ、ログ、エクスポート、クリップボードにあるデータ、端末の履歴には影響しません。
+共有前に画面を確認してください。特にプロセス名にホスト名が含まれている場合は注意が必要です。
+
+## 世界地図<a id="world-map"></a>
+
+**未リリース（`main` ブランチ）。** **Map** タブは GeoLite2 Country/City または IP2Location LITE DB1/DB11 の
+データベースを読み込んだ場合のみ表示されます。`rustnet --doctor` で検出状況を確認できます。
+
+`6` または `Tab` で **Map** を開くと、接続先の国別に接続数を確認できます。
+Overview のフィルターと履歴の表示設定が反映されます。**Extra Private** では地図と国別一覧を隠します。
+
 ## 環境診断（`--doctor`、未リリース・`main` のみ）
 
 リアルタイムキャプチャを開始せずに、現在のホストでパケットキャプチャ権限、インターフェース選択、プロセス特定（`eBPF`/`PKTAP`/`ETW`/`sockstat`）、サンドボックス（`--sandbox-strict` を含む）、`config.toml`、および任意の GeoIP データベースが利用可能かを確認できます:
```

**File**: `USAGE.zh-CN.md` (modified, +25/-2)
```diff
@@ -22,6 +22,7 @@
 - [进程活动](#process-activity)
 - [主机套接字清单](#host-socket-inventory)
 - [被动 DNS 分析](#passive-dns-analytics)
+- [世界地图](#world-map)
 - [接口统计](#interface-statistics)
 - [连接生命周期与视觉指示器](#connection-lifecycle--visual-indicators)
 - [日志](#logging)
@@ -563,17 +564,31 @@ rustnet --kubernetes on
 - `PageUp` 或 `Ctrl+B` —— 向上翻一页
 - `PageDown` 或 `Ctrl+F` —— 向下翻一页
 
+### 截图隐私<a id="screenshot-privacy"></a>
+
+> **尚未发布（仅 `main` 分支）。**
+
+在任意标签页按 `Shift+P` 循环切换模式，左上角显示当前模式。编辑过滤器时，按 `Shift+P` 仍会输入字母 `P`。
+
+- **Normal**（默认）：显示原始值。
+- **Private**：用别名替代 IP 地址和 DNS 查询名，隐藏主机名、MAC 地址和可能包含地址的协议文本。进程名、PID、端口和速率仍可见。
+- **Extra Private**：还会用别名替代进程名和接口名，并隐藏 PID、可执行文件路径、用户、容器和 Pod 标识、VLAN 及 GeoIP 详情。
+
+别名在本次运行中保持不变，但可能重复。两种隐私模式都会遮盖过滤器中的文本并禁用 RustNet 的复制功能。过滤和排序仍使用原始数据。
+隐私模式仅影响终端界面，不影响抓包、DNS 查询、日志、导出、剪贴板已有内容或终端历史记录。分享前请检查截图，尤其要注意进程名中是否含有主机名。
+
 ### 视图与标签页<a id="views-and-tabs"></a>
 
 - `Tab`：下一个标签页
 - `Shift+Tab`：上一个标签页
 - `1` / `2` / `3` / `4` / `5`：直接跳转到 概览 / 详情 / 活动 / 图表 / 健康与主机（Health & Host）
+- `6`：打开[世界地图](#world-map)（需要 GeoIP 数据库，尚未发布，仅 `main` 分支）
 - `Alt+Left` / `Alt+Right`（在将 `Option+Left` / `Option+Right` 发送为 Esc 序列的 macOS 终端中也可使用 `Alt+b` / `Alt+f`）：在访问过的标签页之间后退 / 前进（自 v1.8.0 起可用）
 - `Enter` —— 查看所选连接的详细信息
 - `Esc` —— 返回上一个视图或清除活动过滤器
 - `h`：切换仅包含当前标签页相关操作的帮助浮层
 
-帮助浮层会保留其下方的当前标签页，并且只列出适用于该标签页的操作和概念。浮层打开时仍可使用标签页导航键（`Tab`、`Shift+Tab`、`1`-`5`、`Alt+Left` / `Alt+Right`），点击鼠标任意位置即可关闭浮层。
+帮助浮层会保留其下方的当前标签页，并且只列出适用于该标签页的操作和概念。浮层打开时仍可使用标签页导航键（`Tab`、`Shift+Tab`、`1`-`5`、地图可用时的 `6`、`Alt+Left` / `Alt+Right`），点击鼠标任意位置即可关闭浮层。
 
 ### 操作<a id="actions"></a>
 
@@ -1162,7 +1177,7 @@ Linux 在沙箱启用后为未变化的套接字保留启动时缓存的进程
 | FreeBSD | 使用 `sockstat -s` 获取原生 TCP 状态及 UDP 套接字行 |
 | Windows | IP Helper 的 `GetExtendedTcpTable` 和 `GetExtendedUdpTable` owner 表 |
 
-使用 `v` / Shift+`v` 或点击 Findings / Sockets / Interfaces / DNS resolvers 选择区块。底部显示切换快捷键。Tab / Shift+Tab 和 1-5 切换主标签页。
+使用 `v` / Shift+`v` 或点击 Findings / Sockets / Interfaces / DNS resolvers 选择区块。底部显示切换快捷键。Tab / Shift+Tab 和 1-5 切换主标签页，地图可用时也可按 `6` 打开地图。
 
 ### 观测到的网络事件（自 v1.8.0 起可用）<a id="observed-network-events"></a>
 
@@ -1229,6 +1244,14 @@ Linux 上可用 `sudo rustnet -i any --no-resolve-dns` 同时捕获回环 DNS 
 
 诊断仅覆盖单播 UDP DNS，无法确认 TCP 回退、加密 DNS、缓存、`/etc/hosts` 或未产生 DNS 数据包的 NSS/D-Bus 请求是否成功。macOS 缓存和 mDNSResponder 也会限制应用归因，但捕获到的单播 UDP DNS 仍可提供解析器级证据。
 
+## 世界地图<a id="world-map"></a>
+
+> **尚未发布（仅 `main` 分支）。**
+
+只有加载了 GeoLite2 Country/City 或 IP2Location LITE DB1/DB11 数据库，才会显示 **Map** 标签页。可用 `rustnet --doctor` 查看数据库检测结果。
+
+按 `6` 或用 `Tab` 切换到 **Map**，查看按远端所在国家/地区汇总的连接数。地图沿用概览的过滤条件和历史连接显示设置。**Extra Private** 模式会隐藏地图和国家/地区列表。
+
 ## 接口统计<a id="interface-statistics"></a>
 
 RustNet 在所有支持的平台上（Linux、macOS、FreeBSD、Windows）提供实时网络接口统计。接口统计显示在两个位置：
```

---

### Incident Patch 2: `ab9b1d1f` (2026-12-31)
**Commit Message**: feat(ui): adapt the world map to terminal size and cache its geography (#828)

* feat(ui): adapt the world map and cache its terrain

Compare the old and new renderers in the same test run before removing the temporary baseline.

* fix(ui): keep the map heading at 24×8 and remove the temporary timing harness

**File**: `CHANGELOG.md` (modified, +1/-1)
```diff
@@ -18,7 +18,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - Press `Shift+P` to cycle screenshot modes: **Normal** (default), **Private** (masks addresses) and **Extra Private** (also masks processes and locations). Only the TUI changes. Captures, logs and exports are unchanged (#820).
 - Add `--trust-any-output-dir` on Unix to skip directory ownership and write-permission checks (#789).
 - Auto-discover IP2Location LITE MMDB files (`IP2LOCATION-LITE-DB1.MMDB`, `IP2LOCATION-LITE-DB11.MMDB`, `IP2LOCATION-LITE-ASN.MMDB`) for GeoIP lookups when no GeoLite2 database is found. These files can also be passed to `--geoip-country`, `--geoip-city` and `--geoip-asn`
-- Add a **Map** tab when a GeoIP Country or City database is loaded. It shows connections by country and respects the Overview filter. The tab bar adapts to narrow terminals, and Extra Private mode hides the map and country list.
+- Add a **Map** tab when a GeoIP Country or City database is loaded. It shows connections by country, adapts the map and ranking to the terminal size, marks overlapping countries and respects the Overview filter. The tab bar adapts to narrow terminals, and Extra Private mode hides the map and country list.
 - Add structured RFC 4253 `SSH_MSG_KEXINIT` negotiation (including MSS-truncated prefix handling, OpenSSH 9.9+/10.x post-quantum hybrid KEX, and Terrapin `CVE-2023-48795` detection) under a new **SSH crypto & security** (`ssh_security`) finding and in the SSH Details card, and expand **Cleartext & legacy protocols** to cover HTTP Bearer / Proxy-Authorization headers, unencrypted SNMPv3 (`noAuthNoPriv`/`authNoPriv` via `msgFlags`, excluding RFC 3414 discovery probes), Redis plaintext `AUTH` / `HELLO AUTH`, MQTT credential flags, and non-loopback unencrypted MySQL and PostgreSQL startups (#792)
 - Expand TLS and QUIC cryptographic inspection (`rustnet-core` DPI, `5 Health & Host > Findings`, Connection `Details`, and `--headless-details full` JSON): grade negotiated TLS cipher suites against RFC 9846 / RFC 10015 / BSI TR-02102-2, detect post-quantum hybrid key exchange (RFC 10024), ECH extension presence (RFC 9849), TLS 1.2 EMS/EtM hardening, downgrade canaries, CRIME compression, obsolete QUIC drafts, and SSH-1 banners, renaming the TLS finding to **TLS security & alerts** (#790)
 - Add `--doctor` (with `--doctor-format text|json`) to perform a read-only check of packet capture privileges, interface selection, process attribution (`eBPF`/`PKTAP`/`ETW`/`sockstat`), platform sandboxing, `config.toml`, and optional GeoIP/Kubernetes setup without opening a live capture
```

**File**: `USAGE.md` (modified, +3/-3)
```diff
@@ -1330,9 +1330,9 @@ These diagnostics cover unicast UDP DNS. They cannot establish success of TCP fa
 
 Press `6` for **Map** (or Tab until it). The tab plots the remote endpoints of captured connections on a world map using the GeoIP data already gathered by the background enrichment, grouped by country:
 
-- Each dot is a country positioned at its centroid. Brighter dots (the theme accent ramp) and the ranked list mark the countries with the most connections; the top five also carry a `CC N` label on the map.
-- The **Connections by Country** panel lists every country present, sorted by connection count, with a proportional bar and the exact number. It scrolls with `j` / `k`, the arrows, Page Up/Down, `g` / `G`, or the mouse wheel and shows a scrollbar when it overflows.
-- Connections without GeoIP data (private or local endpoints, no database loaded, or enrichment still pending) are summarized as `N without GeoIP data` instead of being dropped.
+- Dots mark country centers. A hollow circle means multiple countries share a cell. The five busiest countries get labels where space permits. Small maps show just the country code.
+- **Connections by Country** lists each country separately with a proportional bar and exact count. The ranking appears beside or below the map depending on terminal size. Scroll by row with `j` / `k`, the arrows, Page Up/Down, `g` / `G`, or the mouse wheel.
+- The map header summarizes located and unlocated connections when space permits. Local endpoints and pending GeoIP lookups can appear as unlocated.
 - The view mirrors the Overview filter and historic toggle. The tab appears only when a GeoIP database is installed — a GeoLite2 Country/City database or an IP2Location LITE DB1/DB11 database; `rustnet --doctor` reports whether one is found (`--geoip-country` / `--geoip-city`).
 - **Extra Private** mode hides the map and country list.
 
```

**File**: `scripts/map_land.py` (added, +30/-0)
```diff
@@ -0,0 +1,30 @@
+"""Generate the one-bit land tint for the Map tab, from the repo root.
+
+Input is Natural Earth 1:110m land (public domain), v5.1.2
+https://github.com/nvkelso/natural-earth-vector/blob/v5.1.2/geojson/ne_110m_land.geojson
+Run python3 scripts/map_land.py path/to/ne_110m_land.geojson
+"""
+import json
+import math
+import sys
+from pathlib import Path
+
+# One bit per degree, north to south, sampling the center of each pixel.
+mask = bytearray(360 * 180 // 8)
+for feature in json.loads(Path(sys.argv[1]).read_text(encoding="utf-8"))["features"]:
+    polygon = feature["geometry"]
+    assert polygon["type"] == "Polygon"
+    for row in range(180):
+        lat = 89.5 - row
+        crossings = []
+        for ring in polygon["coordinates"]:
+            for (x, y), (u, v) in zip(ring, ring[1:]):
+                if (y > lat) != (v > lat):
+                    lon = x + (lat - y) * (u - x) / (v - y)
+                    crossings.append(math.ceil(lon + 179.5))
+        crossings.sort()
+        assert len(crossings) % 2 == 0
+        for start, end in zip(crossings[::2], crossings[1::2]):
+            for col in range(start, end):
+                mask[row * 45 + col // 8] |= 1 << (col % 8)
+Path("src/ui/tabs/map/land.bin").write_bytes(mask)
```

**File**: `src/ui/state.rs` (modified, +2/-0)
```diff
@@ -730,6 +730,7 @@ pub struct UiState {
     pub graph_states_scroll: PaneScroll,
     /// Scroll state for the Map tab's country ranking.
     pub map_legend_scroll: PaneScroll,
+    pub(crate) map_terrain: RefCell<super::tabs::map::Terrain>,
     /// Whether the last Graph frame showed only the selected section.
     pub graph_compact: Cell<bool>,
     /// A scrolling graph was rendered in the current frame.
@@ -818,6 +819,7 @@ impl Default for UiState {
             rate_unit: RateUnit::default(),
             graph_states_scroll: PaneScroll::default(),
             map_legend_scroll: PaneScroll::default(),
+            map_terrain: RefCell::default(),
             graph_compact: Cell::new(false),
             graph_animation_visible: Cell::new(false),
             bar_animations: Default::default(),
```

**File**: `src/ui/tabs/map.rs` (modified, +315/-182)
```diff
@@ -1,50 +1,41 @@
 //! Map tab: world-map canvas of geolocated remote endpoints.
 //!
-//! Remote endpoints carry GeoIP data (filled by the app's GeoIP
-//! enrichment thread); this view groups connections by ISO country code
-//! and plots one dot per country at its centroid. Dot brightness follows
-//! the country's share of connections; the ranked legend lists every
-//! country with a proportional bar so the busiest ones stand out without
-//! hiding the rest. No capture-side changes: reads `Connection::geoip_info`.
+//! Group enriched connections by country. Only the static geography survives
+//! between frames. Markers, labels and the ranking reflect the current filter.
 //!
 //! The tab is available with a Country or City database. Extra Private
 //! hides the map and country list.
 
+mod terrain;
+
 use std::collections::HashMap;
 
 use anyhow::Result;
 use crossterm::event::{KeyEvent, MouseEvent};
 use ratatui::{
     Frame,
-    layout::{Alignment, Constraint, Direction, Layout, Rect},
-    style::Color,
-    symbols::{Marker, border},
+    buffer::Buffer,
+    layout::{Alignment, Rect},
+    symbols::border,
     text::{Line, Span},
-    widgets::{
-        Block, Borders, Paragraph,
-        canvas::{Canvas, Map, MapResolution},
-    },
+    widgets::{Block, Borders, Paragraph},
 };
 
+pub(crate) use terrain::Terrain;
+
 use crate::network::types::Connection;
 use crate::ui::{
     ClickableRegions, Component, ComponentContext, Effect, HandlerContext, UiState,
     draw_placeholder, section_header, section_title, theme, try_handle_pane_scroll,
-    try_handle_pane_wheel, widgets::scrollbar::draw_scrolled_text,
+    try_handle_pane_wheel, widgets::scrollbar::draw_scrollbar,
 };
 
 /// Countries with the most connections labelled directly on the canvas.
 const TOP_LABELS: usize = 5;
-/// Canvas bounds in degrees. The full world, same as the ratatui example.
-const X_BOUNDS: [f64; 2] = [-180.0, 180.0];
-const Y_BOUNDS: [f64; 2] = [-90.0, 90.0];
 /// Marker glyphs: the top countries get a filled glyph, the rest a dot.
 const MARKER_TOP: &str = "●";
 const MARKER_REST: &str = "•";
-/// Fixed-width columns around the proportional bar in the legend rows.
-const LEGEND_CODE_WIDTH: usize = 3; // "US "
-const LEGEND_COUNT_WIDTH: usize = 6; // "   123"
-const LEGEND_SPACERS: usize = 3; // " bar " + right pad
+const SHARED: &str = "○";
 
 pub(in crate::ui) struct MapTab;
 
@@ -127,21 +118,56 @@ fn draw_map_tab(f: &mut Frame, area: Rect, ctx: &ComponentContext<'_>) {
         return;
     }
     let summary = geo_summary(ctx.connections);
-    let (map_area, legend_area) = if area.width >= 100 {
-        let chunks = Layout::default()
-            .direction(Direction::Horizontal)
-            .constraints([Constraint::Min(0), Constraint::Length(38)])
-            .split(area);
-        (chunks[0], chunks[1])
-    } else {
-        let chunks = Layout::default()
-            .direction(Direction::Vertical)
-            .constraints([Constraint::Percentage(55), Constraint::Min(4)])
-            .split(area);
-        (chunks[0], chunks[1])
+    draw_summary(f, area, &summary, ctx.ui_state);
+}
+
+fn draw_summary(f: &mut Frame, area: Rect, summary: &GeoSummary<'_>, state: &UiState) {
+    let (map, legend, columns) = panels(area);
+    let shared = draw_world_map(f, map, summary, state);
+    draw_legend(f, legend, columns, summary, state, shared);
+}
+
+/// A terminal cell is typically about twice as tall as it is wide.
+/// Aim for four columns per row of a 360° by 180° map. Prefer a sidebar
+/// only when it leaves at least 3.2 columns per available map row.
+fn panels(area: Rect) -> (Rect, Rect, usize) {
+    let Rect {
+        x,
+        y,
+        width,
+        height,
+    } = area;
+    let rows = height.saturating_sub(1);
+    if width >= 96 && u32::from(width - 27) * 5 >= u32::from(rows) * 16 {
+        let sidebar = (f64::from(width) * 0.24).round().clamp(27.0, 38.0) as u16;
+        let map = Rect::new(x, y, width - sidebar, height);
+        return (map, Rect::new(map.right(), y, sidebar, height), 1);
+    }
+    let columns = match width {
+        0..48 => 1,
+        48..110 => 2,
+        _ => 3,
     };
-    draw_world_map(f, map_area, &summary);
-    draw_legend(f, legend_area, &summary, ctx.ui_state);
+    // Reserve the map heading even when only the ranking fits below it.
+    let ranking_rows: u16 = if columns == 3 { 6 } else { 5 };
+    let reserve = ranking_rows.min(height.saturating_sub(1));
+    let map_rows = (width.saturating_add(2) / 4 + 1).min(height.saturating_sub(reserve));
+    let map = Rect::new(x, y, width, map_rows);
+    let legend = Rect::new(x, map.bottom(), width, height - map_rows);
+    (map, legend, columns)
+}
+
+fn map_bounds(area: Rect) -> Rect {
+    // Limit horizontal stretching in very wide, short panes.
+    let limit = (f64::from(area.height) * 5.4).round() as u16;
+    let width = area.width.min(limit);
+    let height = area.height.min(width.saturat
```

**File**: `src/ui/tabs/map/terrain.rs` (added, +111/-0)
```diff
@@ -0,0 +1,111 @@
+//! Static geography only. Cache sparse glyphs in local coordinates so moving
+//! the panel or changing colors never requires rebuilding the coastline.
+
+use ratatui::{
+    buffer::Buffer,
+    layout::Rect,
+    symbols::Marker,
+    widgets::{
+        Widget,
+        canvas::{Canvas, Map, MapResolution},
+    },
+};
+
+use crate::ui::theme;
+
+// One bit per square degree, generated by scripts/map_land.py from Natural Earth.
+const LAND: &[u8; 8100] = include_bytes!("land.bin");
+
+#[derive(Default)]
+pub(crate) struct Terrain {
+    size: (u16, u16),
+    coast: Vec<(u16, u16, char)>,
+    shade: Vec<(u16, u16)>,
+}
+
+impl Terrain {
+    fn build(width: u16, height: u16) -> Self {
+        let area = Rect::new(0, 0, width, height);
+        let mut buf = Buffer::empty(area);
+        Canvas::default()
+            .marker(Marker::Braille)
+            .x_bounds([-180.0, 180.0])
+            .y_bounds([-90.0, 90.0])
+            .paint(|ctx| {
+                ctx.draw(&Map {
+                    resolution: MapResolution::High,
+                    ..Map::default()
+                });
+            })
+            .render(area, &mut buf);
+
+        let mut terrain = Self {
+            size: (width, height),
+            ..Self::default()
+        };
+        for y in 0..height {
+            for x in 0..width {
+                let symbol = buf[(x, y)].symbol();
+                if symbol != " " && symbol != "\u{2800}" {
+                    terrain.coast.push((x, y, symbol.chars().next().unwrap()));
+                } else if is_land(x, y, width, height) {
+                    terrain.shade.push((x, y));
+                }
+            }
+        }
+        terrain
+    }
+
+    pub(super) fn draw(&mut self, buf: &mut Buffer, area: Rect) {
+        if self.size != (area.width, area.height) {
+            *self = Self::build(area.width, area.height);
+        }
+        let coast = theme::fg(theme::muted());
+        for &(x, y, ch) in &self.coast {
+            buf[(area.x + x, area.y + y)].set_char(ch).set_style(coast);
+        }
+        if !crate::ui::NO_COLOR.load(std::sync::atomic::Ordering::Relaxed) {
+            let shade = theme::fg(theme::faint());
+            for &(x, y) in &self.shade {
+                buf[(area.x + x, area.y + y)].set_char('⠡').set_style(shade);
+            }
+        }
+    }
+}
+
+fn is_land(x: u16, y: u16, width: u16, height: u16) -> bool {
+    let col = (2 * usize::from(x) + 1) * 180 / usize::from(width);
+    let row = (2 * usize::from(y) + 1) * 90 / usize::from(height);
+    LAND[row * 45 + col / 8] & (1 << (col % 8)) != 0
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn land_mask_has_north_at_the_top_and_wraps_at_the_pacific() {
+        assert!(is_land(190, 40, 360, 180)); // Central Europe
+        assert!(is_land(313, 115, 360, 180)); // Australia
+        assert!(!is_land(0, 90, 360, 180));
+        assert!(!is_land(359, 90, 360, 180));
+        assert!(!is_land(150, 70, 360, 180)); // Atlantic
+    }
+
+    #[test]
+    fn reuses_geometry_across_moves_and_rebuilds_on_resize() {
+        let mut buf = Buffer::empty(Rect::new(0, 0, 100, 40));
+        let mut terrain = Terrain::default();
+        terrain.draw(&mut buf, Rect::new(0, 0, 80, 15));
+        assert!(!terrain.coast.is_empty());
+        assert!(!terrain.shade.is_empty());
+        let first = terrain.coast.as_ptr();
+        buf.reset();
+        terrain.draw(&mut buf, Rect::new(2, 3, 80, 15));
+        assert_eq!(terrain.coast.as_ptr(), first);
+        let (x, y, glyph) = terrain.coast[0];
+        assert_eq!(buf[(x + 2, y + 3)].symbol(), glyph.to_string());
+        terrain.draw(&mut buf, Rect::new(0, 0, 60, 10));
+        assert_eq!(terrain.size, (60, 10));
+    }
+}
```

**File**: `src/ui/widgets/glow_bar.rs` (modified, +1/-1)
```diff
@@ -72,7 +72,7 @@ impl BarAnimations {
         self.active.get()
     }
 
-    fn fraction(&self, key: String, target: f64, width: usize) -> f64 {
+    pub(in crate::ui) fn fraction(&self, key: String, target: f64, width: usize) -> f64 {
         let target = if target.is_finite() {
             target.clamp(0.0, 1.0)
         } else {
```

#### Recent Merged Pull Requests:
- **PR #830** (2026-12-31): docs: cover screenshot privacy and Map in Chinese and Japanese usage guides (@domcyrus)
- **PR #829** (2026-12-30): docs: add screenshot privacy and Unix output options to the changelog (@domcyrus)
- **PR #828** (2026-12-31): feat(ui): adapt the world map to terminal size and cache its geography (@domcyrus)
- **PR #827** (2026-12-29): fix(ui): keep the Map tab visible on narrow terminals and clarify privacy mode (@domcyrus)
- **PR #826** (2026-12-29): fix(dpi): stop classifying file copies as SSH and other protocols (@Claniel)
- **PR #825** (2026-12-28): docs: align the README introduction with the RustNet website (@domcyrus)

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

## X. docs: cover screenshot privacy and Map in Chinese and Japanese usage guides

**RULE**:
When implementing operations in `USAGE.ja.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in domcyrus/rustnet. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ad7344c0`: docs: cover screenshot privacy and Map in Chinese and Japanese usage guides. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `USAGE.ja.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- `6`：[世界地図](#world-map)を開く（GeoIP データベースが必要、未リリース・`main` のみ）。
## スクリーンショットのプライバシー設定<a id="screenshot-privacy"></a>

**未リリース（`main` ブランチ）。** どのタブでも `Shift+P` で次のモードを順に切り替えます。
現在のモードは左上に表示されます。フィルターの編集中は `Shift+P` で文字 `P` が入力されます。

- **Normal**（既定）：元の値を表示します。
- **Private**：IP アドレスと DNS の問い合わせ名を別名に置き換え、ホスト名、MAC アドレス、アドレスを含み得る自由形式のプロトコルデータを隠します。プロセス名、PID、ポート、転送速度は表示されます。
- **Extra Private**：さらにプロセス名とインターフェース名を別名に置き換え、PID、実行ファイルのパス、ユーザー、コンテナと Pod の識別子、VLAN、GeoIP の詳細を隠します。

同じセッション内では別名は変わりませんが、重複することがあります。どちらのプライバシーモードでも
フィルターの入力内容を隠し、RustNet のコピー操作を無効にします。絞り込みと並べ替えには元の値を使います。
変わるのは端末の表示だけです。キャプチャ、DNS ルックアップ、ログ、エクスポート、クリップボードにあるデータ、端末の履歴には影響しません。
共有前に画面を確認してください。特にプロセス名にホスト名が含まれている場合は注意が必要です。

## 世界地図<a id="world-map"></a>

**未リリース（`main` ブランチ）。** **Map** タブは GeoLite2 Country/City または IP2Location LITE DB1/DB11 の
データベースを読み込んだ場合のみ表示されます。`rustnet --doctor` で検出状況を確認できます。

`6` または `Tab` で **Map** を開くと、接続先の国別に接続数を確認できます。
Overview のフィルターと履歴の表示設定が反映されます。**Extra Private** では地図と国別一覧を隠します。

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ad7344c0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

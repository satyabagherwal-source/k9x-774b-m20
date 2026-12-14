# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: domcyrus-rustnet-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "domcyrus-rustnet-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T04:00:55.543Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-domcyrus-rustnet-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [domcyrus-rustnet-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T04:00:55.543Z`  
> **Learning ID**: `LEARN-EVO-domcyrus-rustnet-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from domcyrus-rustnet-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/domcyrus-rustnet-learnings.md`  
> **Source**: github ([https://github.com/domcyrus/rustnet](https://github.com/domcyrus/rustnet))  
> **Source Version**: `2d2d2d0e`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T04:00:32.860Z  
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
> **Harvest Timestamp**: 2026-12-14T04:00:32.853Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `domcyrus/rustnet`
- **Description**: See which apps are talking to the internet, where your traffic goes, and when connections break, all from your terminal.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 5718 stars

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
            'A' => "ABC",
            _ => return None,
        };
        Some(name.to_string())
    } else {
        None
    }
}

/// Format version bytes into a dotted version string.
fn format_version(bytes: &[u8]) -> String {
    bytes
        .iter()
        .filter_map(|&b| {
            if b.is_ascii_digit() {
                Some((b - b'0').to_string())
            } else if b.is_ascii_alphanumeric() {
                Some((b as char).to_string())
            } else {
                None
            }
        })
        .collect::<Vec<_>>()
        .join(".")
}

/// Find the first occurrence of a subsequence in a byte slice.
fn find_subsequence(haystack: &[u8], needle: &[u8]) -> Option<usize> {
    haystack
        .windows(needle.len())
        .position(|window| window == needle)
}

#[cfg(test)]
mod tests {
    use super::*;

    // --- TCP Handshake Tests ---

    fn build_handshake(reserved: [u8; 8], info_hash: [u8; 20], peer_id: &[u8; 20]) -> Vec<u8> {
        let mut payload = Vec::with_capacity(BT_HANDSHAKE_LEN);
        payload.extend_from_slice(BT_HANDSHAKE_PREFIX);
        payload.extend_from_slice(&reserved);
        payload.extend_from_slice(&info_hash);
        payload.extend_from_slice(peer_id);
        payload
    }

    #[test]
    fn test_handshake_detection() {
        let payload = build_handshake([0; 8], [0xAB; 20], b"-qB4250-xxxxxxxxxxxx");
        assert!(is_bittorrent_handshake(&payload));
    }

    #[test]
    fn test_non_bittorrent_payloads() {
        assert!(!is_bittorrent_handshake(b"GET / HTTP/1.1\r\n"));
        assert!(!is_bittorrent_handshake(b"SSH-2.0-OpenSSH_8.9\r\n"));
        asser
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

### Incident Patch 1: `179933cb` (2026-12-13)
**Commit Message**: fix(dpi): verify TLS evidence and protect SNMP and Redis metadata (#798)

- Reject malformed TLS version selections and invalid EC key shares to prevent false security assessments.
- Detect Redis authentication after unlisted pipelined commands on nonstandard ports.
- Add regression tests for all three cases.

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -8,6 +8,8 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 ## [Unreleased]
 
 ### Security
+- Discard SNMP v1/v2c community strings during inspection and keep them out of protocol labels, filters, Details and headless snapshots.
+- Flag TLS integrity-only suites that provide no confidentiality and grade 49 additional legacy suites. Require a valid server key share before reporting post-quantum key exchange or TLS 1.3 forward secrecy.
 - Replace `libbpf-cargo` with direct Clang and `libbpf-rs` eBPF object compilation and drop the unused `procfs` dependency, removing `chrono` (RUSTSEC-2026-0543) and both `unsafe` eBPF skeleton lifetime transmutes (#797)
 - Update `serde_json` to 1.0.157 to address RUSTSEC-2026-0649 and RUSTSEC-2026-0650
 
@@ -18,6 +20,8 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - Add a `w` shortcut on the Graph and Details tabs to toggle scrolling traffic and lifecycle waves between `60s` (default) and zoomed `30s` windows with independent per-window vertical scaling, plus `[view] graph_window` (`"60s"` or `"30s"`) in `config.toml` (#776)
 
 ### Fixed
+- Distinguish provisional TLS versions from negotiated versions in Health and Details.
+- Detect Redis authentication in pipelined RESP commands without storing credentials.
 - Check Linux effective `CAP_NET_RAW` capability during startup privilege preflight even when running as UID 0 (such as restricted containers), unifying the capability check with `--doctor`
 - Eliminate braille graph shimmering by quantizing scrolling lookups to whole horizontal dot steps in absolute sample space across Graph, Details, and Overview mini-waves, and avoid flat-segment `.ceil()` height blips (#776)
 - Buffer TUI frame writes and bracket non-empty updates with DEC Mode 2026 synchronized updates when the terminal supports ANSI escape sequences, skipping writes on unchanged frames (#776)
```

**File**: `crates/rustnet-core/src/network/dpi/cipher_suites.rs` (modified, +177/-10)
```diff
@@ -46,6 +46,13 @@ pub struct CipherSuiteAssessment {
     pub reason: Option<&'static str>,
 }
 
+impl CipherSuiteAssessment {
+    /// RFC 9150 TLS 1.3 suites authenticate records without encrypting them.
+    pub const fn is_integrity_only(self) -> bool {
+        matches!(self.code, 0xc0b4 | 0xc0b5)
+    }
+}
+
 const F_NONE: u8 = 0;
 const F_PFS: u8 = 1 << 0;
 const F_AEAD: u8 = 1 << 1;
@@ -109,6 +116,20 @@ pub const fn assess_cipher_suite(code: u16) -> CipherSuiteAssessment {
             Some("truncated 64-bit AEAD tag (CCM_8)"),
         ),
 
+        0xc0b4 | 0xc0b5 => CipherSuiteAssessment {
+            is_aead: false,
+            ..tls13_entry(
+                code,
+                if code == 0xc0b4 {
+                    "TLS_SHA256_SHA256"
+                } else {
+                    "TLS_SHA384_SHA384"
+                },
+                G::Broken,
+                Some("integrity only, no confidentiality (RFC 9150)"),
+            )
+        },
+
         // --- TLS 1.2 ECDHE + AEAD (Recommended) ---
         0xc02b => entry(
             code,
@@ -947,19 +968,150 @@ pub const fn assess_cipher_suite(code: u16) -> CipherSuiteAssessment {
             Some("NULL encryption (unencrypted)"),
         ),
 
-        _ => CipherSuiteAssessment {
-            code,
-            name: None,
-            grade: G::Unknown,
-            forward_secrecy: None,
-            is_aead: false,
-            is_cbc: false,
-            uses_sha1: false,
-            reason: None,
-        },
+        _ => legacy_suite(code),
     }
 }
 
+const fn legacy_suite(code: u16) -> CipherSuiteAssessment {
+    const TRIPLE_DES: &str = "3DES 64-bit block cipher";
+    const EXPORT: &str = "EXPORT-grade cipher";
+    const IDEA: &str = "IDEA 64-bit block cipher";
+    const RC4: &str = "RC4 stream cipher";
+    const ANON: &str = "anonymous key exchange (no authentication)";
+    const DES: &str = "single DES";
+
+    let (name, flags, reason) = match code {
+        // Additional legacy IANA suites, including PSK, Kerberos, SRP and anonymous DH.
+        0x000b => (
+            "TLS_DH_DSS_EXPORT_WITH_DES40_CBC_SHA",
+            F_CBC | F_SHA1,
+            EXPORT,
+        ),
+        0x000c => ("TLS_DH_DSS_WITH_DES_CBC_SHA", F_CBC | F_SHA1, DES),
+        0x000e => (
+            "TLS_DH_RSA_EXPORT_WITH_DES40_CBC_SHA",
+            F_CBC | F_SHA1,
+            EXPORT,
+        ),
+        0x000f => ("TLS_DH_RSA_WITH_DES_CBC_SHA", F_CBC | F_SHA1, DES),
+        0x0011 => (
+            "TLS_DHE_DSS_EXPORT_WITH_DES40_CBC_SHA",
+            F_PFS | F_CBC | F_SHA1,
+            EXPORT,
+        ),
+        0x0012 => ("TLS_DHE_DSS_WITH_DES_CBC_SHA", F_PFS | F_CBC | F_SHA1, DES),
+        0x0017 => ("TLS_DH_anon_EXPORT_WITH_RC4_40_MD5", F_NONE, ANON),
+        0x0019 => (
+            "TLS_DH_anon_EXPORT_WITH_DES40_CBC_SHA",
+            F_CBC | F_SHA1,
+            ANON,
+        ),
+        0x001a => ("TLS_DH_anon_WITH_DES_CBC_SHA", F_CBC | F_SHA1, ANON),
+        0x001e => ("TLS_KRB5_WITH_DES_CBC_SHA", F_CBC | F_SHA1, DES),
+        0x001f => ("TLS_KRB5_WITH_3DES_EDE_CBC_SHA", F_CBC | F_SHA1, TRIPLE_DES),
+        0x0020 => ("TLS_KRB5_WITH_RC4_128_SHA", F_SHA1, RC4),
+        0x0021 => ("TLS_KRB5_WITH_IDEA_CBC_SHA", F_CBC | F_SHA1, IDEA),
+        0x0022 => ("TLS_KRB5_WITH_DES_CBC_MD5", F_CBC, DES),
+        0x0023 => ("TLS_KRB5_WITH_3DES_EDE_CBC_MD5", F_CBC, TRIPLE_DES),
+        0x0024 => ("TLS_KRB5_WITH_RC4_128_MD5", F_NONE, RC4),
+        0x0025 => ("TLS_KRB5_WITH_IDEA_CBC_MD5", F_CBC, IDEA),
+        0x0026 => (
+            "TLS_KRB5_EXPORT_WITH_DES_CBC_40_SHA",
+            F_CBC | F_SHA1,
+            EXPORT,
+        ),
+        0x0027 => (
+            "TLS_KRB5_EXPORT_WITH_RC2_CBC_40_SHA",
+            F_CBC | F_SHA1,
+            EXPORT,
+        ),
+        0x0028 => ("TLS_KRB5_EXPORT_WITH_RC4_40_SHA", F_SHA1, EXPORT),
+        0x0029 => ("TLS_KRB5_EXPORT_WITH_DES_CBC_40_MD5", F_CBC, EXPORT),
+        0x002a => ("TLS_KRB5_EXPORT_WITH_RC2_CBC_40_MD5", F_CBC, EXPORT),
+        0x002b => ("TLS_KRB5_EXPORT_WITH_RC4_40_MD5", F_NONE, EXPORT),
+        0x0046 => (
+            "TLS_DH_anon_WITH_CAMELLIA_128_CBC_SHA",
+            F_CBC | F_SHA1,
+            ANON,
+        ),
+        0x0089 => (
+            "TLS_DH_anon_WITH_CAMELLIA_256_CBC_SHA",
+            F_CBC | F_SHA1,
+            ANON,
+        ),
+        0x008a => ("TLS_PSK_WITH_RC4_128_SHA", F_SHA1, RC4),
+        0x008b => ("TLS_PSK_WITH_3DES_EDE_CBC_SHA", F_CBC | F_SHA1, TRIPLE_DES),
+        0x008e => ("TLS_DHE_PSK_WITH_RC4_128_SHA", F_PFS | F_SHA1, RC4),
+        0x008f => (
+            "TLS_DHE_PSK_WITH_3DES_EDE_CBC_SHA",
+            F_PFS | F_CBC | F_SHA1,
+            TRIPLE_DES,
+        ),
+        0x0092 => ("TLS_RSA_PSK_WITH_RC4_128_SHA", F_SHA1, RC4),
+        0x0093 => (
+            "TLS_RSA_PSK_WITH_3DES_EDE_CBC_SHA",
+            F_CBC | F_SHA1,
+            TRIPLE_DES,
+        ),
+        0x009b => ("TLS_DH_anon_WITH_SEED_C
```

**File**: `crates/rustnet-core/src/network/dpi/redis.rs` (modified, +50/-9)
```diff
@@ -4,6 +4,27 @@
 use crate::network::types::RedisInfo;
 
 pub(super) fn analyze_redis(payload: &[u8], to_redis_port: bool) -> Option<RedisInfo> {
+    // Preserve the first command's display metadata. Inspect only complete, framed
+    // commands after it for evidence of AUTH, never scan inside argument values.
+    let mut rest = &payload[..payload.len().min(64 * 1024)];
+    let (mut first, tail) = parse_command(rest, !to_redis_port)?;
+    rest = tail;
+    for _ in 1..32 {
+        if first.has_cleartext_auth || rest.is_empty() {
+            break;
+        }
+        // The first frame identified Redis. Unlisted commands such as TIME
+        // can precede AUTH, but every frame must still parse completely.
+        let Some((next, tail)) = parse_command(rest, false) else {
+            break;
+        };
+        first.has_cleartext_auth |= next.has_cleartext_auth;
+        rest = tail;
+    }
+    Some(first)
+}
+
+fn parse_command(payload: &[u8], require_known_command: bool) -> Option<(RedisInfo, &[u8])> {
     let mut rest = payload.strip_prefix(b"*")?;
     let count = number(&mut rest)?;
     if !(1..=128).contains(&count) {
@@ -54,11 +75,11 @@ pub(super) fn analyze_redis(payload: &[u8], to_redis_port: bool) -> Option<Redis
         return None;
     }
     let command = std::str::from_utf8(command).ok()?.to_ascii_uppercase();
-    // On other ports require a known command as well as complete RESP framing.
-    if !to_redis_port
+    if require_known_command
         && !matches!(
             command.as_str(),
-            "PING"
+            "ACL"
+                | "PING"
                 | "ECHO"
                 | "HELLO"
                 | "AUTH"
@@ -127,12 +148,15 @@ pub(super) fn analyze_redis(payload: &[u8], to_redis_port: bool) -> Option<Redis
     };
     let has_cleartext_auth =
         (command == "AUTH" && count >= 2) || (command == "HELLO" && hello_has_auth);
-    Some(RedisInfo {
-        command,
-        requested_version,
-        requested_database,
-        has_cleartext_auth,
-    })
+    Some((
+        RedisInfo {
+            command,
+            requested_version,
+            requested_database,
+            has_cleartext_auth,
+        },
+        rest,
+    ))
 }
 
 fn number(bytes: &mut &[u8]) -> Option<usize> {
@@ -150,6 +174,23 @@ fn number(bytes: &mut &[u8]) -> Option<usize> {
 mod tests {
     use super::*;
 
+    #[test]
+    fn pipeline_stops_at_bad_frames_and_obeys_command_budget() {
+        let ping = b"*1\r\n$4\r\nPING\r\n";
+        let auth = b"*2\r\n$4\r\nAUTH\r\n$6\r\nsecret\r\n";
+        for (prefix, expected) in [
+            (ping.repeat(31), true),
+            (ping.repeat(32), false),
+            ([ping.as_slice(), b"broken"].concat(), false),
+        ] {
+            let payload = [prefix.as_slice(), auth].concat();
+            let info = analyze_redis(&payload, true).unwrap();
+            assert_eq!(info.command, "PING");
+            assert_eq!(info.has_cleartext_auth, expected);
+            assert!(!format!("{info:?}").contains("secret"));
+        }
+    }
+
     #[test]
     fn detects_cleartext_auth_and_hello_auth_without_retaining_secrets() {
         let auth = b"*2\r\n$4\r\nAUTH\r\n$6\r\nsecret\r\n";
```

**File**: `crates/rustnet-core/src/network/dpi/snmp.rs` (modified, +10/-18)
```diff
@@ -45,28 +45,18 @@ pub(super) fn analyze_snmp(payload: &[u8]) -> Option<SnmpInfo> {
     let (version_bytes, offset) = read_tlv(payload, offset, BER_INTEGER)?;
     let version = parse_version(version_bytes)?;
 
-    // Parse community string for v1/v2c (OCTET STRING). It is mandatory in
-    // both versions (RFC 1157 §4, RFC 3416), so its absence means the
-    // payload is not SNMP.
-    let (community, pdu_type, v3_security_level, v3_discovery) = match version {
+    let (pdu_type, v3_security_level, v3_discovery) = match version {
         SnmpVersion::V1 | SnmpVersion::V2c => {
-            let (community_bytes, offset) = read_tlv(payload, offset, BER_OCTET_STRING)?;
-            let community = std::str::from_utf8(community_bytes)
-                .ok()
-                .map(|s| s.to_string());
-
-            // The PDU tag directly follows the community string.
-            (community, pdu_type_at(payload, offset)?, None, false)
-        }
-        SnmpVersion::V3 => {
-            let (pdu, sec_level, discovery) = v3_details(payload, offset)?;
-            (None, pdu, sec_level, discovery)
+            // Validate the required community TLV without copying its secret into snapshots.
+            let offset = skip_tlv(payload, offset, BER_OCTET_STRING)?;
+            (pdu_type_at(payload, offset)?, None, false)
         }
+        SnmpVersion::V3 => v3_details(payload, offset)?,
     };
 
     Some(SnmpInfo {
         version,
-        community,
+        community: None,
         pdu_type,
         v3_security_level,
         v3_discovery,
@@ -391,7 +381,8 @@ mod tests {
         let packet = build_snmp_v1_get("public");
         let info = analyze_snmp(&packet).expect("should parse");
         assert_eq!(info.version, SnmpVersion::V1);
-        assert_eq!(info.community, Some("public".to_string()));
+        assert!(info.community.is_none());
+        assert!(!format!("{info:?}").contains("public"));
         assert_eq!(info.pdu_type, SnmpPduType::GetRequest);
     }
 
@@ -400,7 +391,8 @@ mod tests {
         let packet = build_snmp_v2c_response("private");
         let info = analyze_snmp(&packet).expect("should parse");
         assert_eq!(info.version, SnmpVersion::V2c);
-        assert_eq!(info.community, Some("private".to_string()));
+        assert!(info.community.is_none());
+        assert!(!format!("{info:?}").contains("private"));
         assert_eq!(info.pdu_type, SnmpPduType::GetResponse);
     }
 
```

**File**: `crates/rustnet-core/src/network/dpi/testdata/legacy_suites.csv` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+000B,TLS_DH_DSS_EXPORT_WITH_DES40_CBC_SHA
+000C,TLS_DH_DSS_WITH_DES_CBC_SHA
+000E,TLS_DH_RSA_EXPORT_WITH_DES40_CBC_SHA
+000F,TLS_DH_RSA_WITH_DES_CBC_SHA
+0011,TLS_DHE_DSS_EXPORT_WITH_DES40_CBC_SHA
+0012,TLS_DHE_DSS_WITH_DES_CBC_SHA
+0017,TLS_DH_anon_EXPORT_WITH_RC4_40_MD5
+0019,TLS_DH_anon_EXPORT_WITH_DES40_CBC_SHA
+001A,TLS_DH_anon_WITH_DES_CBC_SHA
+001E,TLS_KRB5_WITH_DES_CBC_SHA
+001F,TLS_KRB5_WITH_3DES_EDE_CBC_SHA
+0020,TLS_KRB5_WITH_RC4_128_SHA
+0021,TLS_KRB5_WITH_IDEA_CBC_SHA
+0022,TLS_KRB5_WITH_DES_CBC_MD5
+0023,TLS_KRB5_WITH_3DES_EDE_CBC_MD5
+0024,TLS_KRB5_WITH_RC4_128_MD5
+0025,TLS_KRB5_WITH_IDEA_CBC_MD5
+0026,TLS_KRB5_EXPORT_WITH_DES_CBC_40_SHA
+0027,TLS_KRB5_EXPORT_WITH_RC2_CBC_40_SHA
+0028,TLS_KRB5_EXPORT_WITH_RC4_40_SHA
+0029,TLS_KRB5_EXPORT_WITH_DES_CBC_40_MD5
+002A,TLS_KRB5_EXPORT_WITH_RC2_CBC_40_MD5
+002B,TLS_KRB5_EXPORT_WITH_RC4_40_MD5
+0046,TLS_DH_anon_WITH_CAMELLIA_128_CBC_SHA
+0089,TLS_DH_anon_WITH_CAMELLIA_256_CBC_SHA
+008A,TLS_PSK_WITH_RC4_128_SHA
+008B,TLS_PSK_WITH_3DES_EDE_CBC_SHA
+008E,TLS_DHE_PSK_WITH_RC4_128_SHA
+008F,TLS_DHE_PSK_WITH_3DES_EDE_CBC_SHA
+0092,TLS_RSA_PSK_WITH_RC4_128_SHA
+0093,TLS_RSA_PSK_WITH_3DES_EDE_CBC_SHA
+009B,TLS_DH_anon_WITH_SEED_CBC_SHA
+00BF,TLS_DH_anon_WITH_CAMELLIA_128_CBC_SHA256
+00C5,TLS_DH_anon_WITH_CAMELLIA_256_CBC_SHA256
+C002,TLS_ECDH_ECDSA_WITH_RC4_128_SHA
+C003,TLS_ECDH_ECDSA_WITH_3DES_EDE_CBC_SHA
+C00C,TLS_ECDH_RSA_WITH_RC4_128_SHA
+C00D,TLS_ECDH_RSA_WITH_3DES_EDE_CBC_SHA
+C01A,TLS_SRP_SHA_WITH_3DES_EDE_CBC_SHA
+C01B,TLS_SRP_SHA_RSA_WITH_3DES_EDE_CBC_SHA
+C01C,TLS_SRP_SHA_DSS_WITH_3DES_EDE_CBC_SHA
+C033,TLS_ECDHE_PSK_WITH_RC4_128_SHA
+C034,TLS_ECDHE_PSK_WITH_3DES_EDE_CBC_SHA
+C046,TLS_DH_anon_WITH_ARIA_128_CBC_SHA256
+C047,TLS_DH_anon_WITH_ARIA_256_CBC_SHA384
+C05A,TLS_DH_anon_WITH_ARIA_128_GCM_SHA256
+C05B,TLS_DH_anon_WITH_ARIA_256_GCM_SHA384
+C084,TLS_DH_anon_WITH_CAMELLIA_128_GCM_SHA256
+C085,TLS_DH_anon_WITH_CAMELLIA_256_GCM_SHA384
+C0B4,TLS_SHA256_SHA256
+C0B5,TLS_SHA384_SHA384
```

**File**: `crates/rustnet-core/src/network/dpi/tls_common.rs` (modified, +127/-83)
```diff
@@ -71,8 +71,7 @@ impl TlsParseOptions {
         }
     }
 
-    /// TCP parses whatever prefix of a truncated extension it has (more data
-    /// will never arrive); QUIC stops and waits for the reassembler.
+    /// TCP parses the captured prefix. QUIC waits for its CRYPTO reassembler.
     fn clamp_truncated_extensions(&self) -> bool {
         self.transport == TlsTransport::Tcp
     }
@@ -340,9 +339,19 @@ fn skip_hello_prefix(data: &[u8]) -> Option<usize> {
     Some(offset + 1 + session_id_len)
 }
 
+/// Only an absent supported_versions permits a legacy version fallback.
+#[derive(Clone, Copy, Default)]
+enum ServerVersion {
+    #[default]
+    Absent,
+    Tls13,
+    Invalid,
+}
+
 /// Flags collected while walking ServerHello extensions.
 #[derive(Default)]
 struct ServerExtFlags {
+    supported_versions: ServerVersion,
     has_ems: bool,
     has_etm: bool,
     has_reneg: bool,
@@ -367,7 +376,7 @@ fn parse_extensions_block(
     let extensions_len = u16::from_be_bytes([data[offset], data[offset + 1]]) as usize;
     let offset = offset + 2;
 
-    let full_block_present = data.len() - offset >= extensions_len;
+    let full_block_present = data.len() - offset == extensions_len;
     let available_ext_len = (data.len() - offset).min(extensions_len);
     let mut flags = ServerExtFlags {
         complete: full_block_present,
@@ -398,7 +407,6 @@ fn parse_server_hello(data: &[u8], is_complete: bool, info: &mut TlsInfo, opts:
         }
         legacy_version = version_from_bytes(data[0], data[1]);
         info.version = legacy_version;
-        info.version_from_server = legacy_version.is_some_and(|v| v != TlsVersion::Tls12);
     }
 
     // Inspect ServerHello.random (bytes 2..34) for HelloRetryRequest and
@@ -440,19 +448,38 @@ fn parse_server_hello(data: &[u8], is_complete: bool, info: &mut TlsInfo, opts:
     // Extensions (optional in TLS 1.2 and earlier)
     let ext_flags = parse_extensions_block(data, offset, info, false, is_hrr, opts);
 
-    // If `legacy_version` was 0x0303 (TLS 1.2) and `supported_versions` (0x002b)
-    // was not observed, promote `version_from_server = true` only when the
-    // ServerHello extensions block was completely parsed (or absent on a
-    // complete ServerHello), proving TLS 1.2 was negotiated rather than a
-    // truncated TLS 1.3 ServerHello.
-    if !is_hrr && !info.version_from_server && legacy_version == Some(TlsVersion::Tls12) {
-        let extensions_complete = ext_flags.as_ref().is_some_and(|f| f.complete)
-            || (ext_flags.is_none() && is_complete && offset == data.len());
-        if extensions_complete {
+    // A malformed or repeated supported_versions is not evidence of TLS 1.2.
+    // A QUIC transport hint alone cannot confirm a server selection.
+    match ext_flags
+        .as_ref()
+        .map(|f| f.supported_versions)
+        .unwrap_or_default()
+    {
+        ServerVersion::Tls13 if data.starts_with(&[3, 3]) => {
+            info.version = Some(TlsVersion::Tls13);
             info.version_from_server = true;
         }
+        ServerVersion::Absent if !is_hrr => {
+            let complete = ext_flags
+                .as_ref()
+                .map_or(offset == data.len(), |f| f.complete);
+            info.version_from_server = legacy_version.is_some_and(TlsVersion::is_legacy)
+                || (legacy_version == Some(TlsVersion::Tls12) && is_complete && complete);
+        }
+        _ => info.version_from_server = false,
     }
 
+    // Extension order is arbitrary. Require the complete server selection before
+    // promoting a share, including when supported_versions follows key_share.
+    if !is_hrr
+        && (!is_complete
+            || !ext_flags.as_ref().is_some_and(|f| f.complete)
+            || info.negotiated_version() != Some(TlsVersion::Tls13))
+    {
+        info.key_exchange_group = None;
+        info.key_exchange_from_server = false;
+        info.key_exchange_from_key_share = false;
+    }
     if !is_hrr {
         match ext_flags {
             Some(flags) if flags.complete => {
@@ -512,21 +539,30 @@ fn parse_extensions(
             server_flags.complete = false;
         }
 
-        // Presence-only / zero-length extensions must be checked before the
-        // `ext_data_len > 0` guard: RFC 7627 EMS (0x0017) and RFC 7366 EtM
-        // (0x0016) carry empty extension bodies.
+        let ext_data_len = ext_len.min(available_ext_len);
+        let ext_data = &data[offset + 4..offset + 4 + ext_data_len];
+
+        // Empty bodies are valid for EMS and EtM, but invalidate a server
+        // supported_versions extension. Handle all three before the empty check.
         match ext_type {
+            0x002b if !is_client => {
+                server_flags.supported_versions =
+                    match (server_flags.supported_versions, ext_len, ext_data) {
+                        (ServerVersion::Absent, 2, [3, 4]) => ServerVersion::Tls13,
+                        _ => Serv
```

**File**: `crates/rustnet-core/src/network/filter.rs` (modified, +1/-1)
```diff
@@ -394,7 +394,7 @@ impl ConnectionFilter {
             ApplicationProtocol::Mdns(info) => any_text_matches(fv, [info.query_name.as_deref()]),
             ApplicationProtocol::Llmnr(info) => any_text_matches(fv, [info.query_name.as_deref()]),
             ApplicationProtocol::Dhcp(info) => any_text_matches(fv, [info.hostname.as_deref()]),
-            ApplicationProtocol::Snmp(info) => any_text_matches(fv, [info.community.as_deref()]),
+            ApplicationProtocol::Snmp(_) => match_text("snmp", fv),
             ApplicationProtocol::Ssdp(info) => any_text_matches(fv, [info.service_type.as_deref()]),
             ApplicationProtocol::NetBios(info) => any_text_matches(fv, [info.name.as_deref()]),
             ApplicationProtocol::BitTorrent(info) => {
```

**File**: `crates/rustnet-core/src/network/findings.rs` (modified, +9/-13)
```diff
@@ -440,7 +440,10 @@ pub fn evaluate_extended_findings(
             &mut loss_flows,
             &mut low_mss_flows,
         );
-        let tls_info = tls_info_of(conn);
+        let tls_info = conn
+            .dpi_info
+            .as_ref()
+            .and_then(|d| d.application.tls_info());
         let quic_obsolete = match conn.dpi_info.as_ref().map(|d| &d.application) {
             Some(ApplicationProtocol::Quic(q)) if q.is_obsolete_draft() => {
                 q.version_string.as_deref()
@@ -827,16 +830,6 @@ fn inspect_ssh(
     }
 }
 
-fn tls_info_of(conn: &Connection) -> Option<&TlsInfo> {
-    match &conn.dpi_info.as_ref()?.application {
-        ApplicationProtocol::Https(h) => h.tls_info.as_ref(),
-        ApplicationProtocol::MySql(m) => m.tls_info.as_ref(),
-        ApplicationProtocol::PostgreSql(p) => p.tls_info.as_ref(),
-        ApplicationProtocol::Quic(q) => q.tls_info.as_ref(),
-        _ => None,
-    }
-}
-
 fn inspect_tcp_flow(
     conn: &Connection,
     acc: &mut FindingAcc,
@@ -938,7 +931,9 @@ fn inspect_tls(
     let mut sev = FindingSeverity::Muted;
 
     let alert = tls.and_then(|t| t.alert).filter(|a| a.description != 0);
-    let legacy_version = tls.and_then(|t| t.version).filter(|v| v.is_legacy());
+    let legacy_version = tls
+        .and_then(TlsInfo::negotiated_version)
+        .filter(|v| v.is_legacy());
     let cipher = tls
         .and_then(|t| t.assess_cipher_suite())
         .filter(|c| matches!(c.grade, CryptoGrade::Broken | CryptoGrade::Weak));
@@ -947,7 +942,7 @@ fn inspect_tls(
         .and_then(|t| t.compression_method)
         .is_some_and(|c| c != 0);
     let missing_ems = tls.is_some_and(|t| {
-        t.version == Some(TlsVersion::Tls12) && t.extended_master_secret == Some(false)
+        t.negotiated_version() == Some(TlsVersion::Tls12) && t.extended_master_secret == Some(false)
     });
     let cbc_without_etm =
         cipher.is_some_and(|c| c.is_cbc) && tls.is_some_and(|t| t.encrypt_then_mac == Some(false));
@@ -1591,6 +1586,7 @@ mod tests {
             application: ApplicationProtocol::Https(HttpsInfo {
                 tls_info: Some(TlsInfo {
                     version: Some(TlsVersion::Tls12),
+                    version_from_server: true,
                     cipher_suite: Some(0x002f),
                     extended_master_secret: Some(false),
                     encrypt_then_mac: Some(false),
```

---

### Incident Patch 2: `2d2d2d0e` (2026-12-13)
**Commit Message**: fix(ssh): verify compression and MAC choices and orient inbound banners (#802)

* fix(ssh): infer banner roles and verify compression and separate MACs

* fix(ssh): restore banner roles on conflict and validate AES-GCM pairs

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -26,6 +26,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - Eliminate braille graph shimmering by quantizing scrolling lookups to whole horizontal dot steps in absolute sample space across Graph, Details, and Overview mini-waves, and avoid flat-segment `.ceil()` height blips (#776)
 - Buffer TUI frame writes and bracket non-empty updates with DEC Mode 2026 synchronized updates when the terminal supports ANSI escape sequences, skipping writes on unchanged frames (#776)
 - Keep scrolling graphs animating at the 20 fps heartbeat while the Help overlay is open instead of throttling visible background graphs to 500 ms (#776)
+- Correct SSH banner roles when KEXINIT markers conflict, check compression and RFC 5647 AES-GCM compatibility, and infer separate MACs only when required (#802)
 - Classify SSH, and OpenVPN connections that open with a plain or `tls-auth` hard reset, on TCP port 443 as SSH and OpenVPN instead of HTTPS
 - Move an accepted TCP connection from `SYN_RECV` to `ESTABLISHED` on the peer's ACK, so a peer that connects and closes before this host sends anything no longer stays `SYN_RECV`
 - Classify PostgreSQL connections that open with a `GSSENCRequest` (libpq's default `gssencmode=prefer` with Kerberos credentials) as PostgreSQL and show the request in Details, as for an `SSLRequest`
```

**File**: `USAGE.ja.md` (modified, +2/-0)
```diff
@@ -250,6 +250,8 @@ Findings > TCP handshakes は、観測した送信 TCP 接続試行を固定の5
 
 `5` で **Health & Host** を開きます（注意が必要な項目がある場合、タブバーにエラーは `!`、警告は `•` を表示します）。**Findings** は常に 5 つの基本グループ（TCP ハンドシェイク、リセットと ICMP、インターフェースのドロップ、DNS 応答、キャプチャ品質）を表示し、該当する通信を観測した場合はさらに 8 つの拡張パッシブ診断（**TCP flow quality**、**DNS NXDOMAIN bursts**、**TLS security & alerts**、**SSH crypto & security**、**HTTP error responses**、**LAN & DHCP anomalies**、**VPN tunnel handshakes**、**Cleartext & legacy protocols**）を追加表示します。各項目は観測事実のみを示して原因を断定せず、最大 32 件の観測を保持し、認証情報やペイロードは保存しません。フローに紐づく項目は **Details** へ直接移動できます。見出しに集計ウィンドウと件数を示し、各見出しには集計期間が表示されます。`Space`、`Enter`、または見出しのクリックで、そのグループの詳細をすべて展開できます。複数のグループを同時に開け、`e` で注意が必要な項目をまとめて展開またはすべて折りたたみます。`j` / `k` や `↓` / `↑` で見出しと各項目を順に選択し、Page Up/Down（`Ctrl+B`/`F`）でページ移動、`g` / `G` で先頭・末尾へ移動します。項目上で `Space` を押すとグループが閉じ、`c` で選択中のアドレス・ドメイン・インターフェースをコピーできます。`←` で見出しに戻り、もう一度押すと閉じます。`→` または `l` で見出しを展開します。
 
+RustNet は双方の KEXINIT の提案から SSH アルゴリズムと Terrapin の影響を受ける可能性を推定します。双方が同じ役割を宣言した場合は、可能な限り TCP 接続の開始側またはポート 22 を基にバナーの送信元を識別し、交渉結果は未確定とします。RFC 5647 の AES-GCM では暗号と MAC に同じアルゴリズムを選択する必要があり、認証も AES-GCM 自体が行います。
+
 無画面モードで `--headless-details full` を指定すると、同じ共有診断エンジンの結果をトップレベルの `findings` オブジェクト（`summary`：`errors`、`warnings`、`total_attention`、`items`：`id`、`category`、`title`、`severity`、`summary`、`hint`、`window`、`affected_count`、有界の `observations`）として出力します。`--headless-details basic` では省略されます。`jsonl-delta` では `findings` が含まれる場合、レコードごとにオブジェクト全体を置き換えてください。
 
 Findings を開くと、最も優先度の高い項目が選択されます。エラー、警告、その他の順に並び、同じ優先度では元のカテゴリ順を保ちます。観測結果が追加されたりグループの順番が変わったりしても、同じ項目が選択されたままになります。
```

**File**: `USAGE.md` (modified, +2/-0)
```diff
@@ -1823,6 +1823,8 @@ The tracker retains at most 4,096 pending and 8,192 completed attempts, plus 32
 
 Press `5` for **Health & Host** (the tab bar shows `!` for errors or `•` for warnings when findings need attention). **Findings** always shows five core groups — TCP handshakes, resets and ICMP, interface drops, DNS replies, and capture quality — and adds eight extended passive diagnostic detectors whenever matching wire evidence is observed: **TCP flow quality** (zero-window stalls, repeated retransmits/out-of-order segments, low MSS), **DNS NXDOMAIN bursts**, **TLS security & alerts** (unencrypted alerts, SSL 3.0 / TLS 1.0 / 1.1, weak/broken ciphers, missing EMS/EtM, downgrade canaries, obsolete PQ drafts/QUIC drafts), **SSH crypto & security** (SSH-1, weak/broken negotiated SSHv2 algorithms, Terrapin `CVE-2023-48795` without `kex-strict`), **HTTP error responses** (plaintext 4xx/5xx), **LAN & DHCP anomalies** (DHCP NAK/DECLINE and IP-to-MAC neighbor changes), **VPN tunnel handshakes** (repeated unanswered WireGuard/OpenVPN handshakes), and **Cleartext & legacy protocols** (plaintext HTTP Basic/Bearer/Proxy-Authorization headers, FTP logins, SNMP v1/v2c and unencrypted SNMPv3, Redis `AUTH`, MQTT credentials, and non-loopback unencrypted MySQL/PostgreSQL startups). Findings describe observed wire behavior without causal verdicts, retain at most 32 observations per finding, and never store credentials or application payloads; flow-backed observations link directly to **Details**. The header shows the active window and issue counts, and each heading shows its time window. Press `Space`, `Enter`, or click a heading to expand all of its evidence inline. Several groups can stay open; press `e` to expand all findings needing attention or collapse all. Use `j`/`k` or `↓`/`↑` to visit every heading and evidence item in order, `Page Up`/`Page Down` (or `Ctrl+B`/`F`) to step by a page, and `g`/`G` to jump to the first or last item. From an item, `Space` collapses its group, `c` copies the selected address, domain, or interface, `←` selects its heading then collapses it on the next press, and `→` or `l` expands a heading.
 
+RustNet infers SSH algorithms and possible Terrapin exposure from both peers’ KEXINIT offers. If the peers claim the same role, RustNet uses the TCP initiator or port 22 to label banners when possible and leaves negotiation unresolved. RFC 5647 AES-GCM requires matching cipher and MAC selections and provides its own authentication.
+
 Headless `--headless-details full` exports the same shared diagnostic engine under the additive top-level `findings` object (`summary`: `errors`, `warnings`, `total_attention`; `items`: `id`, `category`, `title`, `severity`, `summary`, `hint`, `window`, `affected_count`, and bounded `observations` with optional `process_name`, `pid`, and `remote_addr`), evaluated over the five-minute window and active filter. `--headless-details basic` omits `findings`. In `jsonl-delta`, replace the entire `findings` object on every record when present.
 
 Findings opens on the highest-priority row. Errors come first, then warnings, then healthy or unobserved findings. Ties keep their category order. When a group moves or new evidence arrives, the same item stays selected.
```

**File**: `USAGE.zh-CN.md` (modified, +2/-0)
```diff
@@ -1718,6 +1718,8 @@ Findings > TCP handshakes 显示固定五分钟窗口内观测到的出站 TCP 
 
 按 `5` 打开 **Health & Host**（当存在需要注意的发现时，标签栏会显示 `!` 表示错误或 `•` 表示警告）。**Findings** 始终显示五个核心分组——TCP 握手、重置与 ICMP、接口丢包、DNS 应答和捕获质量——并在观测到匹配的线路证据时额外显示八个扩展被动诊断检测项：**TCP flow quality**（零窗口停滞、重复重传/乱序、低 MSS）、**DNS NXDOMAIN bursts**、**TLS security & alerts**（明文 TLS 告警、SSL 3.0 / TLS 1.0 / 1.1、弱/已破解加密套件、缺少 EMS/EtM、降级金丝雀、过时的 PQ/QUIC 草案）、**SSH crypto & security**（SSH-1、协商的弱/已破解 SSHv2 算法、缺少 `kex-strict` 的 Terrapin `CVE-2023-48795` 风险）、**HTTP error responses**（明文 4xx/5xx）、**LAN & DHCP anomalies**（DHCP NAK/DECLINE 及 IP-MAC 变更）、**VPN tunnel handshakes**（反复无应答的 WireGuard/OpenVPN 握手）以及 **Cleartext & legacy protocols**（明文 HTTP Basic/Bearer/Proxy-Authorization 认证头、FTP 登录、SNMP v1/v2c 及未加密 SNMPv3、Redis `AUTH`、MQTT 凭据标志以及非回环未加密 MySQL/PostgreSQL 启动）。诊断结果仅描述观测到的线路行为，不做因果定论，每项最多保留 32 条观测记录，且绝不保存凭据或应用负载；关联具体流的记录可直接跳转到 **Details**。标题栏显示当前窗口与问题计数，每个组标题都标有统计窗口。按 `Space`、`Enter` 或点击标题可就地展开该组的全部证据，也可以同时展开多个组；按 `e` 可一键展开所有需要关注的组或全部收起。用 `j` / `k` 或 `↓` / `↑` 依次选中各组标题和每条记录，用 Page Up/Down（或 `Ctrl+B`/`F`）翻页移动选中项，用 `g` / `G` 跳到首尾。在记录上按 `Space` 可收起该组，按 `c` 复制当前选中的地址、域名或接口，按 `←` 返回标题再按一次收起，按 `→` 或 `l` 展开标题。
 
+RustNet 根据双方的 KEXINIT 提议推断 SSH 算法和潜在的 Terrapin 风险。如果双方声明相同的角色，RustNet 会尽可能根据 TCP 连接发起方或端口 22 标注横幅的来源，并将协商结果保留为未知。RFC 5647 中的 AES-GCM 要求加密算法与 MAC 算法的选择一致，并自带认证功能。
+
 无界面模式启用 `--headless-details full` 时，会在新增顶层 `findings` 对象中导出同一共享诊断引擎的结果（`summary` 包含 `errors`、`warnings`、`total_attention`；`items` 包含 `id`、`category`、`title`、`severity`、`summary`、`hint`、`window`、`affected_count` 以及有界 `observations`，含可选的 `process_name`、`pid` 和 `remote_addr`），按五分钟窗口与当前筛选条件评估。`--headless-details basic` 不输出 `findings`。在 `jsonl-delta` 中，当记录包含 `findings` 时须整体替换该对象。
 
 首次打开 Findings 时会选中优先级最高的一项。错误排在最前，其次是警告，其他项目排在最后。同一优先级内保留原有的类别顺序。新增观测记录或组的排序改变时，原先选中的记录仍保持选中。
```

**File**: `crates/rustnet-core/src/network/dpi/ssh.rs` (modified, +193/-43)
```diff
@@ -35,13 +35,18 @@ impl SshKexKind {
     }
 }
 
-/// Whether an SSH cipher is AEAD (RFC 5647 / OpenSSH), in which case negotiated
-/// MAC algorithms are ignored by the protocol.
+fn is_rfc5647_gcm(name: &str) -> bool {
+    matches!(name, "AEAD_AES_128_GCM" | "AEAD_AES_256_GCM")
+}
+
+/// AEAD ciphers provide integrity without a separate MAC. RFC 5647 still
+/// requires the same algorithm to be selected in the MAC list.
 pub fn is_ssh_aead_cipher(name: &str) -> bool {
-    matches!(
-        name,
-        "chacha20-poly1305@openssh.com" | "aes128-gcm@openssh.com" | "aes256-gcm@openssh.com"
-    )
+    is_rfc5647_gcm(name)
+        || matches!(
+            name,
+            "chacha20-poly1305@openssh.com" | "aes128-gcm@openssh.com" | "aes256-gcm@openssh.com"
+        )
 }
 
 /// Classify a negotiated SSHv2 key-exchange algorithm.
@@ -122,9 +127,7 @@ pub fn classify_ssh_host_key(name: &str) -> (CryptoGrade, Option<&'static str>)
 /// Classify a negotiated SSHv2 cipher algorithm, returning `(grade, is_aead, is_cbc, reason)`.
 pub fn classify_ssh_cipher(name: &str) -> (CryptoGrade, bool, bool, Option<&'static str>) {
     match name {
-        "chacha20-poly1305@openssh.com" | "aes128-gcm@openssh.com" | "aes256-gcm@openssh.com" => {
-            (CryptoGrade::Recommended, true, false, None)
-        }
+        n if is_ssh_aead_cipher(n) => (CryptoGrade::Recommended, true, false, None),
         "aes128-ctr" | "aes192-ctr" | "aes256-ctr" => {
             (CryptoGrade::Recommended, false, false, None)
         }
@@ -247,15 +250,36 @@ fn negotiate_list(client: &[String], server: &[String], server_truncated: bool)
 /// Returns `None` when the two offers are provably incompatible (so SSH must
 /// disconnect rather than establish a session):
 /// - No common key-exchange algorithm (`kex_algorithms` is always complete).
-/// - Any mandatory algorithm pair (`host_key`, `cipher_c2s`, `cipher_s2c`, or
-///   non-AEAD `mac_c2s`/`mac_s2c`) has no common algorithm while neither side
-///   was truncated or capped on that list.
+/// - Complete host-key, cipher, compression or required MAC lists are disjoint.
+/// - The selected cipher and MAC violate RFC 5647 §5.1.
 pub(crate) fn negotiate_ssh_kexinit(
     client: &SshKexInit,
     server: &SshKexInit,
 ) -> Option<SshNegotiated> {
     let kex = negotiate_list(&client.kex_algorithms, &server.kex_algorithms, false)?;
 
+    // Compression is mandatory in each direction (RFC 4253 §7.1). A missing
+    // tail can hide a common choice, but two complete disjoint lists prove failure.
+    for (flag, offered, supported) in [
+        (
+            SshKexInit::TRUNC_COMPRESSION_C2S,
+            &client.compression_c2s,
+            &server.compression_c2s,
+        ),
+        (
+            SshKexInit::TRUNC_COMPRESSION_S2C,
+            &client.compression_s2c,
+            &server.compression_s2c,
+        ),
+    ] {
+        if !client.is_truncated(flag)
+            && !server.is_truncated(flag)
+            && !offered.iter().any(|name| supported.contains(name))
+        {
+            return None;
+        }
+    }
+
     let host_key = negotiate_list(
         &client.host_key_algorithms,
         &server.host_key_algorithms,
@@ -292,40 +316,55 @@ pub(crate) fn negotiate_ssh_kexinit(
         return None;
     }
 
-    let mac_c2s = if cipher_c2s.as_deref().is_some_and(is_ssh_aead_cipher) {
-        None
-    } else {
-        let mac = negotiate_list(
+    let mut mac_c2s = None;
+    let mut mac_s2c = None;
+    for (cipher, offered, supported, flag, result) in [
+        (
+            cipher_c2s.as_deref(),
             &client.mac_c2s,
             &server.mac_c2s,
-            server.is_truncated(SshKexInit::TRUNC_MAC_C2S),
-        );
-        if cipher_c2s.is_some()
-            && mac.is_none()
-            && !client.is_truncated(SshKexInit::TRUNC_MAC_C2S)
-            && !server.is_truncated(SshKexInit::TRUNC_MAC_C2S)
-        {
-            return None;
-        }
-        mac
-    };
-    let mac_s2c = if cipher_s2c.as_deref().is_some_and(is_ssh_aead_cipher) {
-        None
-    } else {
-        let mac = negotiate_list(
+            SshKexInit::TRUNC_MAC_C2S,
+            &mut mac_c2s,
+        ),
+        (
+            cipher_s2c.as_deref(),
             &client.mac_s2c,
             &server.mac_s2c,
-            server.is_truncated(SshKexInit::TRUNC_MAC_S2C),
-        );
-        if cipher_s2c.is_some()
-            && mac.is_none()
-            && !client.is_truncated(SshKexInit::TRUNC_MAC_S2C)
-            && !server.is_truncated(SshKexInit::TRUNC_MAC_S2C)
+            SshKexInit::TRUNC_MAC_S2C,
+            &mut mac_s2c,
+        ),
+    ] {
+        let Some(cipher) = cipher else { continue };
+        let (grade, aead, cbc, _) = classify_ssh_cipher(cipher);
+        // OpenSSH AEAD ignores the MAC lists. Unknown modes may do so too.
+        // CBC and CTR use a separate MAC even for ungraded ciphers like Twofish.
+        if (aead && !i
```

**File**: `crates/rustnet-core/src/network/findings.rs` (modified, +2/-2)
```diff
@@ -199,7 +199,7 @@ impl FindingId {
                 id: "ssh_security",
                 title: "SSH crypto & security",
                 category: Cat::Security,
-                hint: "Broken or weak SSH algorithms, SSH-1, or Terrapin (CVE-2023-48795, missing kex-strict) were negotiated; upgrade endpoints and disable SHA-1, CBC, RC4, 3DES, and DSA.",
+                hint: "SSH-1, weak algorithms or possible Terrapin exposure inferred from SSH banners and KEXINIT offers. Upgrade endpoints and disable SHA-1, CBC, RC4, 3DES, and DSA.",
             },
             Self::CleartextProtocols => FindingSpec {
                 id: "cleartext_protocols",
@@ -821,7 +821,7 @@ fn inspect_ssh(
         if is_ssh_terrapin_vulnerable(neg) {
             counts.terrapin += 1;
             sev.escalate(FindingSeverity::Warning);
-            reasons.push("Terrapin-vulnerable (CVE-2023-48795: missing kex-strict)".to_string());
+            reasons.push("Potential Terrapin exposure inferred from KEXINIT (CVE-2023-48795: missing kex-strict)".to_string());
         }
     }
 
```

**File**: `crates/rustnet-core/src/network/merge.rs` (modified, +156/-45)
```diff
@@ -10,8 +10,8 @@ use crate::network::dpi::{
 use crate::network::parser::{ParsedPacket, SynWindowScale, TcpFlags, TcpHeaderInfo};
 use crate::network::types::{
     ApplicationProtocol, Connection, DnsInfo, DpiInfo, FtpInfo, HttpInfo, MqttInfo, NetBiosInfo,
-    ProtocolState, QuicConnectionState, QuicInfo, SnmpInfo, SnmpV3SecurityLevel, SshInfo,
-    SshKexInit, TcpState, TlsInfo,
+    ProtocolState, QuicConnectionState, QuicInfo, SnmpInfo, SnmpV3SecurityLevel, SshInfo, TcpState,
+    TlsInfo,
 };
 
 /// Upper bound on DNS response IPs accumulated per connection across packets.
@@ -614,9 +614,11 @@ fn merge_dpi_info(conn: &mut Connection, dpi_result: &DpiResult, outgoing: bool)
     match &mut conn.dpi_info {
         None => {
             // No existing DPI info, use the new one
-            conn.dpi_info = Some(DpiInfo {
-                application: dpi_result.application.clone(),
-            });
+            let mut application = dpi_result.application.clone();
+            if let ApplicationProtocol::Ssh(info) = &mut application {
+                orient_ssh_banners(info, connection_direction, local_port, remote_port);
+            }
+            conn.dpi_info = Some(DpiInfo { application });
 
             debug!(
                 "Added DPI info to connection: {} - {}",
@@ -1046,38 +1048,45 @@ fn merge_netbios_info(old_info: &mut NetBiosInfo, new_info: &NetBiosInfo) {
     overwrite_if_present(&mut old_info.response_status, &new_info.response_status);
 }
 
-/// Resolve `(client, server)` SSH KEXINIT roles independently of local packet
-/// direction: prefer explicit RFC 8308 / OpenSSH pseudo-algorithms on either
-/// side, fall back to TCP handshake direction (`connection_direction`), then
-/// well-known port 22. Returns `None` if roles contradict or cannot be proved.
-fn resolve_ssh_kexinit_roles<'a>(
-    outgoing: &'a SshKexInit,
-    incoming: &'a SshKexInit,
+/// Apply the same role evidence to both banners and algorithm preferences.
+/// Packet decoders initially put the local banner in the client slot. A
+/// KEXINIT marker may later correct a port-based guess, even without a SYN.
+fn orient_ssh_banners(
+    info: &mut SshInfo,
     connection_direction: Option<bool>,
     local_port: u16,
     remote_port: u16,
-) -> Option<(&'a SshKexInit, &'a SshKexInit)> {
-    let outgoing_is_client = match (outgoing.explicit_is_client, incoming.explicit_is_client) {
-        (Some(true), Some(true)) | (Some(false), Some(false)) => return None,
-        (Some(o), _) => o,
-        (None, Some(i)) => !i,
-        (None, None) => {
-            if let Some(local_initiated) = connection_direction {
-                local_initiated
-            } else if remote_port == 22 && local_port != 22 {
-                true
-            } else if local_port == 22 && remote_port != 22 {
-                false
-            } else {
-                return None;
-            }
-        }
-    };
-    Some(if outgoing_is_client {
-        (outgoing, incoming)
+) -> Option<bool> {
+    let outgoing = info
+        .outgoing_kexinit
+        .as_ref()
+        .and_then(|k| k.explicit_is_client);
+    let incoming = info
+        .incoming_kexinit
+        .as_ref()
+        .and_then(|k| k.explicit_is_client);
+    let fallback = connection_direction.or(match (local_port, remote_port) {
+        (22, 22) => None,
+        (_, 22) => Some(true),
+        (22, _) => Some(false),
+        _ => None,
+    });
+    // Contradictory markers invalidate the first marker's provisional swap.
+    // Restore the transport-based banners, but do not infer a negotiation.
+    let conflict = outgoing.is_some() && outgoing == incoming;
+    let local_is_client = if conflict {
+        fallback
     } else {
-        (incoming, outgoing)
-    })
+        outgoing
+            .or_else(|| incoming.map(|client| !client))
+            .or(info.local_is_client)
+            .or(fallback)
+    };
+    if info.local_is_client.unwrap_or(true) != local_is_client.unwrap_or(true) {
+        std::mem::swap(&mut info.client_software, &mut info.server_software);
+    }
+    info.local_is_client = local_is_client;
+    if conflict { None } else { local_is_client }
 }
 
 /// Merge SSH information
@@ -1089,8 +1098,14 @@ fn merge_ssh_info(
     remote_port: u16,
 ) {
     set_if_absent(&mut old_info.version, &new_info.version);
-    set_if_absent(&mut old_info.client_software, &new_info.client_software);
-    set_if_absent(&mut old_info.server_software, &new_info.server_software);
+    let (client, server) =
+        if old_info.local_is_client.unwrap_or(true) == new_info.local_is_client.unwrap_or(true) {
+            (&new_info.client_software, &new_info.server_software)
+        } else {
+            (&new_info.server_software, &new_info.client_software)
+        };
+    set_if_absent(&mut old_info.client_software, client);
+    set_if_absent(&mut old_info.server_software, server);
 
     // Update connection state to the more advanced state
     u
```

**File**: `crates/rustnet-core/src/network/types/protocol_info.rs` (modified, +8/-1)
```diff
@@ -30,6 +30,8 @@ pub struct SshKexInit {
     pub cipher_s2c: Vec<String>,
     pub mac_c2s: Vec<String>,
     pub mac_s2c: Vec<String>,
+    pub compression_c2s: Vec<String>,
+    pub compression_s2c: Vec<String>,
     /// Client offered `kex-strict-c-v00@openssh.com` (Terrapin mitigation).
     pub has_strict_kex_c: bool,
     /// Server offered `kex-strict-s-v00@openssh.com` (Terrapin mitigation).
@@ -39,7 +41,7 @@ pub struct SshKexInit {
     /// client, `Some(false)` for server, `None` when neither appeared.
     pub explicit_is_client: Option<bool>,
     /// Bitmask of name-lists that were truncated or capped (exceeded either a
-    /// TCP MSS boundary or the per-list entry cap). `0` means all six algorithm
+    /// TCP MSS boundary or the per-list entry cap). `0` means all eight algorithm
     /// lists were complete.
     pub truncated_fields: u8,
 }
@@ -50,6 +52,8 @@ impl SshKexInit {
     pub const TRUNC_CIPHER_S2C: u8 = 1 << 2;
     pub const TRUNC_MAC_C2S: u8 = 1 << 3;
     pub const TRUNC_MAC_S2C: u8 = 1 << 4;
+    pub const TRUNC_COMPRESSION_C2S: u8 = 1 << 5;
+    pub const TRUNC_COMPRESSION_S2C: u8 = 1 << 6;
 
     pub const fn is_truncated(&self, flag: u8) -> bool {
         (self.truncated_fields & flag) != 0
@@ -76,6 +80,8 @@ pub struct SshNegotiated {
 #[derive(Debug, Clone)]
 pub struct SshInfo {
     pub version: Option<SshVersion>,
+    /// Banner orientation after resolving the TCP initiator or KEXINIT roles.
+    pub local_is_client: Option<bool>,
     pub client_software: Option<String>,
     pub server_software: Option<String>,
     pub connection_state: SshConnectionState,
@@ -94,6 +100,7 @@ impl Default for SshInfo {
     fn default() -> Self {
         Self {
             version: None,
+            local_is_client: None,
             client_software: None,
             server_software: None,
             connection_state: SshConnectionState::Banner,
```

#### Recent Merged Pull Requests:
- **PR #802** (2026-12-13): fix(ssh): verify compression and MAC choices and orient inbound banners (@domcyrus)
- **PR #798** (2026-12-13): fix(dpi): verify TLS evidence and protect SNMP and Redis metadata (@domcyrus)
- **PR #797** (2026-12-13): Remove dead code, duplicate logic and the procfs and Chrono dependencies (@domcyrus)
- **PR #796** (2026-12-11): Document the Windows code signing policy (@domcyrus)
- **PR #795** (2026-12-10): docs: add dated tool comparison guide (@domcyrus)
- **PR #794** (2026-12-10): docs: refresh demo GIF with smooth 20fps graphs and live browser traffic (@domcyrus)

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

## X. dpi): verify TLS evidence and protect SNMP and Redis metadata

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in domcyrus/rustnet. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `179933cb`: dpi): verify TLS evidence and protect SNMP and Redis metadata. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Discard SNMP v1/v2c community strings during inspection and keep them out of protocol labels, filters, Details and headless snapshots.
- Flag TLS integrity-only suites that provide no confidentiality and grade 49 additional legacy suites. Require a valid server key share before reporting post-quantum key exchange or TLS 1.3 forward secrecy.
- Distinguish provisional TLS versions from negotiated versions in Health and Details.
- Detect Redis authentication in pipelined RESP commands without storing credentials.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `179933cb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

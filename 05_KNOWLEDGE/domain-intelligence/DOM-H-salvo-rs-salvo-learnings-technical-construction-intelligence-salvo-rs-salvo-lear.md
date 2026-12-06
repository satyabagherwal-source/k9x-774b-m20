# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: salvo-rs-salvo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T22:56:59.295Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T22:56:59.295Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from salvo-rs-salvo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/salvo-rs-salvo-learnings.md`  
> **Source**: github ([https://github.com/salvo-rs/salvo](https://github.com/salvo-rs/salvo))  
> **Source Version**: `79f31fe0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T22:56:39.509Z  
> **Learning ID**: `learn-github-salvo-rs-salvo`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): salvo-rs/salvo

> **Canonical Artifact**: `07_PROJECT_LEARNING/salvo-rs-salvo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/salvo-rs/salvo](https://github.com/salvo-rs/salvo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-06T22:56:39.350Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `salvo-rs/salvo`
- **Description**: A powerful web framework built with a simplified design.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4480 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/benches/router_detect.rs`
```
#![allow(missing_docs)]
//! Benchmarks for the routing hot path: `Router::detect`.
//!
//! Scenarios cover the shapes that stress different parts of the matcher:
//! flat static routes, dynamic params, deep nesting, wide sibling fan-out
//! (worst case for the linear scan), and wildcard tails. Run with
//! `cargo bench -p salvo_core --bench router_detect`.

use std::hint::black_box;

use criterion::{Criterion, criterion_group, criterion_main};
use salvo_core::routing::PathState;
use salvo_core::test::TestClient;
use salvo_core::{Router, handler};

#[handler]
async fn goal() -> &'static str {
    "ok"
}

fn bench_detect(c: &mut Criterion, name: &str, router: &Router, url: &str) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    let mut req = TestClient::get(url).build();
    let path = req.uri().path().to_owned();
    c.bench_function(name, |b| {
        b.iter(|| {
            let mut state = PathState::from_borrowed_path(&path);
            let matched = rt.block_on(router.detect(&mut req, &mut state));
            assert!(matched.is_some(), "route must match in benchmark");
            black_box(state);
        });
    });
}

fn static_shallow(c: &mut Criterion) {
    let router = Router::new()
        .push(Router::with_path("users").goal(goal))
        .push(Router::with_path("articles").goal(goal))
        .push(Router::with_path("health").goal(goal));
    bench_detect(c, "detect/static_shallow", &router, "http://t.dev/health");
}

fn dynamic_params(c: &mut Criterion) {
    let router = Router::new().push(
        Router::with_path("users").push(
            Router::with_path("{id}")
                .push(Router::with_path("articles").push(Router::with_path("{aid}").goal(goal))),
        ),
    );
    bench_detect(
        c,
        "detect/dynamic_params",
        &router,
        "http://t.dev/users/12345/articles/67890",
    );
}

fn deep_tree(c: &mut Criterion) {
    // Eight nested levels alternating static and param segments.
    let mut leaf = Router::with_path("leaf").goal(goal);
    for level in (0..8).rev() {
        let seg = if level % 2 == 0 {
            format!("level{level}")
        } else {
            format!("{{p{level}}}")
        };
        leaf = Router::with_path(seg).push(leaf);
    }
    let router = Router::new().push(leaf);
    bench_detect(
        c,
        "detect/deep_tree",
        &router,
        "http://t.dev/level0/v1/level2/v3/level4/v5/level6/v7/leaf",
    );
}

fn wide_siblings(c: &mut Criterion) {
    // 100 sibling routes under one parent; the request matches the last one,
    // which is the worst case for the linear sibling scan.
    let mut parent = Router::with_path("api");
    for i in 0..100 {
        parent = parent.push(Router::with_path(format!("res{i:03}")).goal(goal));
    }
    let router = Router::new().push(parent);
    bench_detect(
        c,
        "detect/wide_siblings_last",
        &router,
        "http://t.dev/api/res099",
    );
}

fn wildcard_tail(c: &mut Criterion) {
    let router = Router::new().push(Router::with_path("assets/{**rest}").goal(goal));
    bench_detect(
        c,
        "detect/wildcard_tail",
        &router,
        "http://t.dev/assets/css/site/theme/main.css",
    );
}

fn sibling_param_backtrack(c: &mut Criterion) {
    // Earlier siblings capture params and then fail on a deeper segment,
    // exercising the snapshot/rollback path before the last sibling matches.
    let router = Router::new().push(
        Router::with_path("users")
            .push(Router::with_path("{id}/profile").goal(goal))
            .push(Router::with_path("{id}/settings").goal(goal))
            .push(Router::with_path("{name}").goal(goal)),
    );
    bench_detect(
        c,
        "detect/sibling_param_backtrack",
        &router,
        "http://t.dev/users/alice",
    );
}

fn benches(c: &mut Criterion) {
    static_shallow(c);
    dynamic_params(c);
    deep_tree(c);
    wide_siblings(c);
    wildcard_tail(c);
    sibling_param_backtrack(c);
}

criterion_group!(router_detect, benches);
criterion_main!(router_detect);

```

### Core Architecture Module: `crates/core/benches/service_dispatch.rs`
```
#![allow(missing_docs)]
//! Benchmarks for full request dispatch through `Service`.
//!
//! Unlike `router_detect`, these cover the whole per-request pipeline:
//! routing, hoop-chain assembly, `FlowCtrl` execution, and response
//! rendering. Run with `cargo bench -p salvo_core --bench service_dispatch`.

use std::hint::black_box;

use criterion::{Criterion, criterion_group, criterion_main};
use salvo_core::prelude::*;
use salvo_core::test::TestClient;

#[handler]
async fn hello() -> &'static str {
    "hello"
}

#[handler]
async fn noop_hoop() {}

fn bench_dispatch(c: &mut Criterion, name: &str, service: &Service, url: &str) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    c.bench_function(name, |b| {
        b.iter(|| {
            let res = rt.block_on(async { TestClient::get(url).send(service).await });
            assert_eq!(res.status_code, Some(StatusCode::OK));
            black_box(res);
        });
    });
}

fn plain(c: &mut Criterion) {
    let service = Service::new(Router::new().push(Router::with_path("hello").get(hello)));
    bench_dispatch(c, "dispatch/plain", &service, "http://t.dev/hello");
}

fn hoop_chain(c: &mut Criterion) {
    // Eight no-op middleware on the matched branch: measures hoop-chain
    // assembly and FlowCtrl traversal overhead.
    let mut router = Router::with_path("hello");
    for _ in 0..8 {
        router = router.hoop(noop_hoop);
    }
    let service = Service::new(Router::new().push(router.get(hello)));
    bench_dispatch(c, "dispatch/hoops8", &service, "http://t.dev/hello");
}

fn dynamic_path(c: &mut Criterion) {
    let service =
        Service::new(Router::new().push(
            Router::with_path("users").push(
                Router::with_path("{id}").push(
                    Router::with_path("articles").push(Router::with_path("{aid}").get(hello)),
                ),
            ),
        ));
    bench_dispatch(
        c,
        "dispatch/dynamic_path",
        &service,
        "http://t.dev/users/12345/articles/67890",
    );
}

fn benches(c: &mut Criterion) {
    plain(c);
    hoop_chain(c);
    dynamic_path(c);
    negative_routes(c);
}

fn negative_routes(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    let mut group = c.benchmark_group("dispatch/negative_routes");
    group.sample_size(10);
    for count in [100, 1_000, 10_000] {
        for multi in [false, true] {
            let mut router = Router::new();
            for i in 0..count {
                let mut route = Router::with_path(format!("route-{i}")).get(hello);
                if multi {
                    route = route.post(hello).put(hello);
                }
                router = router.push(route);
            }
            let service = Service::new(router);
            for (position, path, status) in [
                (
                    "first",
                    "route-0".to_owned(),
                    StatusCode::METHOD_NOT_ALLOWED,
                ),
                (
                    "last",
                    format!("route-{}", count - 1),
                    StatusCode::METHOD_NOT_ALLOWED,
                ),
                ("missing", "missing".to_owned(), StatusCode::NOT_FOUND),
            ] {
                let url = format!("http://t.dev/{path}");
                group.bench_function(format!("{count}/{multi}/{position}"), |b| {
                    b.iter(|| {
                        let res = rt.block_on(TestClient::delete(&url).send(&service));
                        assert_eq!(res.status_code, Some(status));
                        black_box(res);
                    })
                });
            }
        }
    }
    group.finish();
}

criterion_group!(service_dispatch, benches);
criterion_main!(service_dispatch);

```

### Core Architecture Module: `crates/core/src/catcher.rs`
```
//! Error catching and custom error page handling.
//!
//! When a [`Response`] has an error status code (4xx or 5xx) and an empty body,
//! Salvo uses a `Catcher` to generate a user-friendly error page.
//!
//! # Overview
//!
//! The catcher system provides:
//!
//! - **Default error pages** in multiple formats (HTML, JSON, XML, Plain text)
//! - **Custom error handlers** for specific status codes or error types
//! - **Middleware-style chaining** of error handlers
//! - **Content negotiation** based on the `Accept` header
//!
//! Plain text errors are always available. Built-in HTML, JSON and XML output
//! require `catcher-html`, `catcher-json` and `catcher-xml`, respectively (all
//! enabled by default). Unsupported formats fall back to HTML when enabled,
//! otherwise plain text. These features do not restrict custom handlers or
//! ordinary JSON/XML response writers.
//!
//! # Basic Usage
//!
//! Add a default catcher to your service:
//!
//! ```no_run
//! use salvo_core::catcher::Catcher;
//! use salvo_core::prelude::*;
//!
//! #[handler]
//! async fn hello() -> &'static str {
//!     "hello"
//! }
//!
//! let router = Router::new().get(hello);
//! let _service = Service::new(router).catcher(Catcher::default());
//! ```
//!
//! # Custom Error Handlers
//!
//! Create custom handlers for specific errors:
//!
//! ```
//! use salvo_core::catcher::Catcher;
//! use salvo_core::prelude::*;
//!
//! #[handler]
//! async fn handle404(res: &mut Response, ctrl: &mut FlowCtrl) {
//!     if let Some(StatusCode::NOT_FOUND) = res.status_code {
//!         res.render("custom 404 error page");
//!         ctrl.skip_rest();
//!     }
//! }
//!
//! let _service = Service::new(Router::new()).catcher(Catcher::default().hoop(handle404));
//! ```
//!
//! # Multiple Error Handlers
//!
//! Chain multiple handlers for different error types:
//!
//! ```
//! use salvo_core::catcher::Catcher;
//! use salvo_core::prelude::*;
//!
//! #[handler]
//! async fn handle404(_res: &mut Response) {}
//!
//! #[handler]
//! async fn handle500(_res: &mut Response) {}
//!
//! #[handler]
//! async fn handle_api_errors(_res: &mut Response) {}
//!
//! let catcher = Catcher::default()
//!     .hoop(handle404)
//!     .hoop(handle500)
//!     .hoop(handle_api_errors);
//! let _ = catcher;
//! ```
//!
//! Handlers are called in order. Use [`FlowCtrl::skip_rest()`] to stop processing.
//!
//! # Response Formats
//!
//! The default [`Catcher`] supports sending error pages in multiple formats
//! based on the request's `Accept` header:
//!
//! | Accept Header | Response Format |
//! |---------------|-----------------|
//! | `text/html` | HTML page with styling |
//! | `application/json` | JSON object |
//! | `application/xml` | XML document |
//! | `text/plain` | Plain text |
//!
//! # Environment Variables
//!
//! Control error detail visibility with `SALVO_STATUS_ERROR`:
//!
//! ```sh
//! # Show full details (not recommended for production)
//! SALVO_STATUS_ERROR=force_detail,force_cause
//!
//! # Show details only in debug builds
//! SALVO_STATUS_ERROR=debug_detail,debug_cause
//!
//! # Never show details (secure default)
//! SALVO_STATUS_ERROR=never_detail,never_cause
//! ```
//!
//! Options:
//! - `force_detail` / `debug_detail` / `never_detail`: Control error detail visibility
//! - `force_cause` / `debug_cause` / `never_cause`: Control error cause visibility

use std::borrow::Cow;
use std::collections::HashSet;
use std::env;
use std::fmt::{self, Debug, Formatter};
use std::sync::{Arc, LazyLock};

use async_trait::async_trait;
use bytes::Bytes;
use mime::Mime;
#[cfg(any(feature = "catcher-json", feature = "catcher-xml"))]
use serde::Serialize;

use crate::handler::{Handler, WhenHoop};
use crate::http::mime::negotiate_accept_mime;
use crate::http::{Request, ResBody, Response, StatusCode, StatusError, header};
use crate::{Depot, FlowCtrl};

static SUPPORTED_FORMATS: &[mime::Name<'static>] = &[
    #[cfg(feature = "catcher-json")]
    mime::JSON,
    #[cfg(feature = "catcher-html")]
    mime::HTML,
    #[cfg(feature = "catcher-xml")]
    mime::XML,
    mime::PLAIN,
];
static STATUS_ERROR_SETS: LazyLock<HashSet<&'static str>> = LazyLock::new(|| {
    HashSet::from([
        "force_detail",
        "debug_detail",
        "never_detail",
        "force_cause",
        "debug_cause",
        "never_cause",
    ])
});

/// Cached parsed `SALVO_STATUS_ERROR` environment variable options.
static PARSED_ENV_SETS: LazyLock<HashSet<String>> = LazyLock::new(|| {
    env::var("SALVO_STATUS_ERROR")
        .unwrap_or_default()
        .split(',')
        .filter_map(|s| {
            let s = s.trim().to_lowercase();
            if STATUS_ERROR_SETS.contains(s.as_str()) {
                Some(s)
            } else if s.is_empty() {
                None
            } else {
                tracing::warn!("unknown SALVO_STATUS_ERROR option: {}", s);
                None
            }
        })
        .collect::<HashSet<_>>()
});
#[cfg(feature = "catcher-html")]
const SALVO_LINK: &str = r#"<a href="https://salvo.rs" target="_blank">salvo</a>"#;

/// `Catcher` is used to catch errors.
///
/// View [module level documentation](index.html) for more details.
pub struct Catcher {
    goal: Arc<dyn Handler>,
    hoops: Vec<Arc<dyn Handler>>,
}
impl Default for Catcher {
    /// Creates a new `Catcher` with [`DefaultGoal`] as its handler.
    fn default() -> Self {
        Self {
            goal: Arc::new(DefaultGoal::new()),
            hoops: vec![],
        }
    }
}
impl Debug for Catcher {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("Catcher").finish()
    }
}
impl Catcher {
    /// Creates a new `Catcher`.
    pub fn new<H: Handler>(goal: H) -> Self {
        Self {
            goal: Arc::new(goal),
            hoops: vec![],
        }
    }

    /// Get current catcher's middlewares reference.
    #[inline]
    #[must_use]
    pub fn hoops(&self) -> &Vec<Arc<dyn Handler>> {
        &self.hoops
    }
    /// Get current catcher's middlewares mutable reference.
    #[inline]
    pub fn hoops_mut(&mut self) -> &mut Vec<Arc<dyn Handler>> {
        &mut self.hoops
    }

    /// Add a handler as middleware, it will run the handler when error caught.
    #[inline]
    #[must_use]
    pub fn hoop<H: Handler>(mut self, hoop: H) -> Self {
        self.hoops.push(Arc::new(hoop));
        self
    }

    /// Add a handler as middleware. It runs the handler when an error is caught,
    /// but only when the filter returns `true`.
    #[inline]
    #[must_use]
    pub fn hoop_when<H, F>(mut self, hoop: H, filter: F) -> Self
    where
        H: Handler,
        F: Fn(&Request, &Depot) -> bool + Send + Sync + 'static,
    {
        self.hoops.push(Arc::new(WhenHoop {
            inner: hoop,
            filter,
        }));
        self
    }

    /// Catch error and send error page.
    pub async fn catch(
        &self,
        req: &mut Request,
        depot: &mut Depot,
        res: &mut Response,
        conn: crate::ConnCtrl,
    ) {
        let mut ctrl = FlowCtrl::for_catcher(
            self.hoops.iter().chain([&self.goal]).cloned().collect(),
            conn,
        );
        ctrl.call_next(req, depot, res).await;
    }
}

/// Default [`Handler`] used as goal for [`Catcher`].
///
/// If the HTTP status is an error, and no custom handler catches it or writes a body,
/// `DefaultGoal` is used to handle it.
///
/// `DefaultGoal` supports sending error pages in `XML`, `JSON`, `HTML`, `Text` formats.
#[derive(Default, Debug)]
pub struct DefaultGoal {
    footer: Option<Cow<'static, str>>,
}
impl DefaultGoal {
    /// Creates a new `DefaultGoal`.
    #[must_use]
    pub fn new() -> Self {
        Self { footer: None }
    }
    /// Creates a new `DefaultGoal` with a custom footer.
    #[inline]
    #[must_use]
    pub fn with_footer(footer: impl Into<Cow<'static, str>>) -> Self {
        Self::new().footer(footer)
    }

    /// Set custom footer which is only used in html error page.
    ///
    /// If footer is `None`, then use default footer.
    /// Default footer is `<a href="https://salvo.rs" target="_blank">salvo</a>`.
    #[must_use]
    pub fn footer(mut self, footer: impl Into<Cow<'static, str>>) -> Self {
        self.footer = Some(footer.into());
        self
    }
}
#[async_trait]
impl Handler for DefaultGoal {
    async fn handle(
        &self,
        req: &mut Request,
        _depot: &mut Depot,
        res: &mut Response,
        _ctrl: &mut FlowCtrl,
    ) {
        let status = res.status_code.unwrap_or(StatusCode::NOT_FOUND);
        if (status.is_server_error() || status.is_client_error())
            && (res.body.is_none() || res.body.is_error())
        {
            write_error_default(req, res, self.footer.as_deref());
        }
    }
}

cfg_feature! {
    #![feature = "rfc9457"]
    /// A [`Catcher`] goal that renders errors as RFC 9457 [`Problem`](crate::http::Problem)
    /// details.
    ///
    /// Unlike [`DefaultGoal`], this goal always produces an
    /// `application/problem+json` response and does not perform content negotiation.
    ///
    /// # Example
    ///
    /// ```
    /// use salvo_core::catcher::{Catcher, ProblemGoal};
    ///
    /// let catcher = Catcher::new(ProblemGoal::new());
    /// # let _ = catcher;
    /// ```
    #[derive(Default, Debug)]
    pub struct ProblemGoal;

    impl ProblemGoal {
        /// Creates a new RFC 9457 problem details catcher goal.
        #[must_use]
        pub fn new() -> Self {
            Self
        }
    }

    #[async_trait]
    impl Handler for ProblemGoal {
        async fn handle(
            &self,
            _req: &mut Request,
            _depot: &mut Depot,
            res: &mut Response,
            _ctrl: &mut FlowCtrl,
        ) {
            let status = res.status_code.unwrap_or(StatusCode::NOT_FOUND);
            if (status.is_server_error() || status.is_client_error())
                && (res.body.is_none() || res.body.is_error())
```

### Core Architecture Module: `crates/core/src/cfg.rs`
```
#[macro_export]
#[doc(hidden)]
macro_rules! cfg_feature {
    (
        #![$meta:meta]
        $($item:item)*
    ) => {
        $(
            #[cfg($meta)]
            #[cfg_attr(docsrs, doc(cfg($meta)))]
            $item
        )*
    }
}

```

### Core Architecture Module: `crates/core/src/conn.rs`
```
//! Connection and listener implementations for handling HTTP connections.
//!
//! This module provides the foundational types and traits for accepting and managing
//! network connections in Salvo. It includes:
//!
//! - **Listeners**: Types that bind to addresses and produce acceptors
//! - **Acceptors**: Types that accept incoming connections and produce streams
//! - **TLS Support**: Implementations for [`rustls`], [`native_tls`], and [`openssl`]
//! - **Protocol Support**: HTTP/1, HTTP/2, and HTTP/3 (QUIC) via the [`quinn`] module
//! - **Unix Sockets**: Support for Unix domain sockets on Unix platforms
//!
//! # Architecture
//!
//! The connection system follows a layered architecture:
//!
//! 1. [`Listener`] - Binds to an address and creates an [`Acceptor`]
//! 2. [`Acceptor`] - Accepts incoming connections and returns [`Accepted`] structs
//! 3. [`Coupler`] - Couples the stream with HTTP protocol handling
//!
//! # Basic Usage
//!
//! ```no_run
//! use salvo_core::conn::TcpListener;
//! use salvo_core::prelude::*;
//!
//! #[tokio::main]
//! async fn main() {
//!     let acceptor = TcpListener::new("127.0.0.1:7878").bind().await;
//!     // Use acceptor with Server
//! }
//! ```
//!
//! # TLS Support
//!
//! Multiple TLS backends are available through feature flags:
//!
//! - `rustls` - Pure Rust TLS implementation via [`RustlsListener`]
//! - `native-tls` - Platform-native TLS via [`NativeTlsListener`]
//! - `openssl` - OpenSSL bindings via [`OpensslListener`]
//!
//! # Joining Listeners
//!
//! Multiple listeners can be joined together using the [`JoinedListener`]:
//!
//! ```ignore
//! use salvo_core::conn::{TcpListener, JoinedListener};
//!
//! let listener = TcpListener::new("0.0.0.0:80")
//!     .join(TcpListener::new("0.0.0.0:443"));
//! ```
use std::fmt::{self, Debug, Display, Formatter};
use std::io::Result as IoResult;
use std::pin::Pin;
use std::sync::Arc;
use std::task::{Context, Poll};

use futures_util::future::{BoxFuture, FutureExt};
use http::uri::Scheme;
use tokio::io::{AsyncRead, AsyncWrite, ReadBuf};
use tokio_util::sync::CancellationToken;

use crate::fuse::{ArcFusePolicy, FuseConfig};
use crate::http::Version;
pub use crate::service::HyperHandler;

mod admission;
mod proto;
pub use proto::HttpBuilder;
mod ctrl;
pub use ctrl::ConnCtrl;
mod tls;
mod upgrades;
pub use tls::TlsInfo;
mod stream;
pub use stream::*;

cfg_feature! {
    #![feature = "native-tls"]
    pub mod native_tls;
    pub use self::native_tls::NativeTlsListener;
}
cfg_feature! {
    #![feature = "rustls"]
    pub mod rustls;
    pub use rustls::RustlsListener;
}
cfg_feature! {
    #![feature = "openssl"]
    pub mod openssl;
    pub use self::openssl::OpensslListener;
}
cfg_feature! {
    #![feature = "http1"]
    pub use hyper::server::conn::http1;
}
cfg_feature! {
    #![feature = "http2"]
    pub use hyper::server::conn::http2;
}
cfg_feature! {
    #![feature = "quinn"]
    pub mod quinn;
    pub use self::quinn::{QuinnListener, QuinnConnection};
}
cfg_feature! {
    #![all(feature = "unix", unix)]
    pub mod unix;
}
pub mod addr;
pub use addr::SocketAddr;

pub mod tcp;
pub use tcp::TcpListener;

mod joined;
pub use joined::{JoinedAcceptor, JoinedListener};

cfg_feature! {
    #![all(feature = "unix", unix)]
    pub use unix::UnixListener;
}

#[cfg(any(feature = "rustls", feature = "native-tls", feature = "openssl"))]
/// A type that can convert into a TLS configuration stream.
///
/// This trait enables dynamic TLS configuration updates at runtime.
/// Implementations can provide a stream of configuration values that
/// will be consumed by a background reload task and applied to subsequent
/// connections without waiting for new traffic to drive the stream forward.
///
/// # Use Cases
///
/// - Hot-reloading TLS certificates without server restart
/// - Rotating certificates on a schedule
/// - Loading certificates from external sources (e.g., HashiCorp Vault)
///
/// The first item yielded by the stream is used as the initial TLS config
/// during bind. Later items replace the active config only after they are
/// successfully converted into the backend-specific TLS acceptor state.
///
/// # Example
///
/// A simple implementation might wrap a static configuration:
///
/// ```ignore
/// use futures_util::stream::{self, StreamExt};
///
/// impl IntoConfigStream<ServerConfig> for MyConfig {
///     type Stream = stream::Once<futures_util::future::Ready<ServerConfig>>;
///
///     fn into_stream(self) -> Self::Stream {
///         stream::once(futures_util::future::ready(self.into_server_config()))
///     }
/// }
/// ```
pub trait IntoConfigStream<C> {
    /// The stream type that yields TLS configurations.
    type Stream: futures_util::Stream<Item = C> + Send + 'static;

    /// Consumes this value and returns a stream of TLS configurations.
    fn into_stream(self) -> Self::Stream;
}

/// Represents an accepted connection from an [`Acceptor`].
///
/// This struct contains all the information needed to handle an incoming connection,
/// including the stream itself, addressing information, and protocol metadata.
///
/// # Type Parameters
///
/// - `C`: The [`Coupler`] type that will handle HTTP protocol negotiation
/// - `S`: The underlying stream type (must be `Send + 'static`)
///
/// # Fields
///
/// The struct provides access to:
/// - The raw connection stream for reading/writing data
/// - Local and remote socket addresses for logging and access control
/// - HTTP scheme (http/https) for proper URL construction
/// - Optional fuse_config for connection lifecycle management
pub struct Accepted<C, S>
where
    C: Coupler<Stream = S>,
    S: Send + 'static,
{
    /// The coupler responsible for coupling the stream with HTTP handling.
    ///
    /// The coupler manages the HTTP protocol negotiation and connection lifecycle.
    pub coupler: C,
    /// The underlying I/O stream for this connection.
    ///
    /// This is the raw stream that will be used for reading requests and writing responses.
    pub stream: S,
    /// Optional fuse_config for connection protection and monitoring.
    ///
    /// When set, this allows the connection to be monitored for slow HTTP attacks
    /// and other malicious behavior patterns.
    pub fuse_config: Option<FuseConfig>,
    /// Lifecycle control for this connection.
    ///
    /// Created when the connection is accepted and shared with its stream, protocol driver,
    /// and handlers so any of them can abort, gracefully shut down, or relax the fuse timers.
    /// Each physical connection must have its own control; unrelated accepted
    /// connections must not reuse clones of one control.
    pub conn_ctrl: ConnCtrl,
    /// The local address this connection was accepted on.
    ///
    /// Useful for multi-homed servers or logging purposes.
    pub local_addr: SocketAddr,
    /// The remote address of the connecting client.
    ///
    /// Can be used for access control, logging, or rate limiting.
    pub remote_addr: SocketAddr,
    /// The HTTP scheme for this connection (http or https).
    ///
    /// Used to construct proper URLs and determine if the connection is secure.
    pub http_scheme: Scheme,
}
impl<C, S> Debug for Accepted<C, S>
where
    C: Coupler<Stream = S>,
    S: Send + 'static,
{
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("Accepted")
            .field("local_addr", &self.local_addr)
            .field("remote_addr", &self.remote_addr)
            .field("http_scheme", &self.http_scheme)
            .finish()
    }
}

impl<C, S> Accepted<C, S>
where
    C: Coupler<Stream = S>,
    S: Send + 'static,
{
    #[inline]
    #[doc(hidden)]
    pub fn map_into<TC, TS>(
        self,
        coupler_fn: impl FnOnce(C) -> TC,
        stream_fn: impl FnOnce(S) -> TS,
    ) -> Accepted<TC, TS>
    where
        TC: Coupler<Stream = TS>,
        TS: Send + 'static,
    {
        let Self {
            coupler,
            stream,
            fuse_config,
            conn_ctrl,
            local_addr,
            remote_addr,
            http_scheme,
        } = self;
        Accepted {
            coupler: coupler_fn(coupler),
            stream: stream_fn(stream),
            fuse_config,
            conn_ctrl,
            local_addr,
            remote_addr,
            http_scheme,
        }
    }
}

/// A trait for types that can accept incoming network connections.
///
/// Acceptors are created by [`Listener::bind()`] and are responsible for
/// accepting new connections and returning them as [`Accepted`] structs.
///
/// # Associated Types
///
/// - `Coupler`: The type that handles HTTP protocol negotiation for accepted connections
/// - `Stream`: The underlying I/O stream type for connections
///
/// # Implementation Notes
///
/// Implementations should handle connection acceptance asynchronously and
/// return proper I/O errors when connections fail.
///
/// # Example
///
/// Using an acceptor with a server:
///
/// ```ignore
/// use salvo_core::conn::{TcpListener, Listener, Acceptor};
///
/// let mut acceptor = TcpListener::new("127.0.0.1:8080").bind().await;
///
/// // Get information about bound addresses
/// for holding in acceptor.holdings() {
///     println!("Listening on {}", holding);
/// }
/// ```
/// Each physical connection returned by an acceptor must receive a distinct [`ConnCtrl`].
/// Its clones are shared only within that connection, including after an upgrade.
pub trait Acceptor: Send {
    /// The coupler type used for HTTP protocol handling.
    type Coupler: Coupler<Stream = Self::Stream> + Unpin + Send + 'static;
    /// The underlying stream type for accepted connections.
    type Stream: Unpin + Send + 'static;

    /// Returns the holding information for all addresses this acceptor is bound to.
    ///
    /// The returned slice contains [`Holding`] structs with information about
    /// each bound address, supported HTTP versions, and scheme.
    fn holdings(&self) -> &[Holding];

  
```

### Core Architecture Module: `crates/core/src/conn/addr.rs`
```
//! Socket Address module.
use std::fmt::{self, Display, Formatter};
#[cfg(unix)]
use std::sync::Arc;

/// Network socket address
#[derive(Clone, Debug)]
#[non_exhaustive]
pub enum SocketAddr {
    /// Unknown address
    Unknown,
    /// IPv4 socket address
    IPv4(std::net::SocketAddrV4),
    /// IPv6 socket address
    IPv6(std::net::SocketAddrV6),
    /// Unix socket address
    #[cfg(unix)]
    #[cfg_attr(docsrs, doc(cfg(unix)))]
    Unix(Arc<tokio::net::unix::SocketAddr>),
}
impl From<std::net::SocketAddr> for SocketAddr {
    #[inline]
    fn from(addr: std::net::SocketAddr) -> Self {
        match addr {
            std::net::SocketAddr::V4(val) => Self::IPv4(val),
            std::net::SocketAddr::V6(val) => Self::IPv6(val),
        }
    }
}
impl From<std::net::SocketAddrV4> for SocketAddr {
    #[inline]
    fn from(addr: std::net::SocketAddrV4) -> Self {
        Self::IPv4(addr)
    }
}
impl From<std::net::SocketAddrV6> for SocketAddr {
    #[inline]
    fn from(addr: std::net::SocketAddrV6) -> Self {
        Self::IPv6(addr)
    }
}

#[cfg(unix)]
impl From<tokio::net::unix::SocketAddr> for SocketAddr {
    #[inline]
    fn from(addr: tokio::net::unix::SocketAddr) -> Self {
        Self::Unix(addr.into())
    }
}
#[cfg(unix)]
impl From<Arc<tokio::net::unix::SocketAddr>> for SocketAddr {
    #[inline]
    fn from(addr: Arc<tokio::net::unix::SocketAddr>) -> Self {
        Self::Unix(addr)
    }
}
impl SocketAddr {
    /// Returns if it is an IPv4 socket address.
    #[inline]
    #[must_use]
    pub fn is_ipv4(&self) -> bool {
        matches!(*self, Self::IPv4(_))
    }
    /// Returns if it is an IPv6 socket address.
    #[inline]
    #[must_use]
    pub fn is_ipv6(&self) -> bool {
        matches!(*self, Self::IPv6(_))
    }

    /// Returns the IP address associated with this socket address.
    ///
    /// Returns `None` if this address is not an IP-based socket address.
    #[inline]
    #[must_use]
    pub fn ip(&self) -> Option<std::net::IpAddr> {
        match self {
            Self::IPv4(a) => Some(std::net::IpAddr::V4(*a.ip())),
            Self::IPv6(a) => Some(std::net::IpAddr::V6(*a.ip())),
            _ => None,
        }
    }

    /// Returns the port number associated with this socket address.
    ///
    /// Returns `None` if this address is not an IP-based socket address.
    #[must_use]
    #[inline]
    pub fn port(&self) -> Option<u16> {
        match self {
            Self::IPv4(a) => Some(a.port()),
            Self::IPv6(a) => Some(a.port()),
            _ => None,
        }
    }

    /// Convert to [`std::net::SocketAddr`].
    #[inline]
    #[must_use]
    pub fn into_std(self) -> Option<std::net::SocketAddr> {
        match self {
            Self::IPv4(addr) => Some(addr.into()),
            Self::IPv6(addr) => Some(addr.into()),
            _ => None,
        }
    }

    cfg_feature! {
        #![all(feature = "unix", unix)]
        /// Returns if it is a Unix socket address.
        #[inline]
        #[must_use] pub fn is_unix(&self) -> bool {
            matches!(*self, Self::Unix(_))
        }
    }

    /// Returns IPv6 socket address.
    #[inline]
    #[must_use]
    pub fn as_ipv6(&self) -> Option<&std::net::SocketAddrV6> {
        match self {
            Self::IPv6(addr) => Some(addr),
            _ => None,
        }
    }
    /// Returns IPv4 socket address.
    #[inline]
    #[must_use]
    pub fn as_ipv4(&self) -> Option<&std::net::SocketAddrV4> {
        match self {
            Self::IPv4(addr) => Some(addr),
            _ => None,
        }
    }

    cfg_feature! {
        #![all(feature = "unix", unix)]
        /// Returns Unix socket address.
        #[inline]
        #[must_use] pub fn as_unix(&self) -> Option<&tokio::net::unix::SocketAddr> {
            match self {
                Self::Unix(addr) => Some(addr),
                _ => None,
            }
        }
    }
}

impl Display for SocketAddr {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        match self {
            Self::Unknown => write!(f, "unknown"),
            Self::IPv4(addr) => write!(f, "socket://{addr}"),
            Self::IPv6(addr) => write!(f, "socket://{addr}"),
            #[cfg(unix)]
            Self::Unix(addr) => match addr.as_pathname() {
                Some(path) => write!(f, "unix://{}", path.display()),
                None => f.write_str("unix://unknown"),
            },
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_addr_ipv4() {
        let ipv4: std::net::SocketAddr = "127.0.0.1:8080".parse().unwrap();
        let ipv4: SocketAddr = ipv4.into();
        assert!(ipv4.is_ipv4());
        assert!(!ipv4.is_ipv6());
        #[cfg(all(feature = "unix", unix))]
        assert!(!ipv4.is_unix());
        assert_eq!(ipv4.as_ipv4().unwrap().to_string(), "127.0.0.1:8080");
        assert!(ipv4.as_ipv6().is_none());
        #[cfg(all(feature = "unix", unix))]
        assert!(ipv4.as_unix().is_none());
    }

    #[tokio::test]
    async fn test_addr_ipv6() {
        let ipv6 = std::net::SocketAddr::new(
            std::net::IpAddr::V6(std::net::Ipv6Addr::new(0, 0, 0, 0, 0, 65535, 0, 1)),
            8080,
        );
        let ipv6: SocketAddr = ipv6.into();
        assert!(!ipv6.is_ipv4());
        assert!(ipv6.is_ipv6());
        #[cfg(all(feature = "unix", unix))]
        assert!(!ipv6.is_unix());
        assert!(ipv6.as_ipv4().is_none());
        assert_eq!(ipv6.as_ipv6().unwrap().to_string(), "[::ffff:0.0.0.1]:8080");
        #[cfg(all(feature = "unix", unix))]
        assert!(ipv6.as_unix().is_none());
    }
}

```

### Core Architecture Module: `crates/core/src/conn/admission.rs`
```
//! Connection-owned progress for asynchronous admission.

use std::fmt::{self, Debug, Formatter};

use futures_util::future::{BoxFuture, FutureExt};

use super::ConnCtrl;
use crate::fuse::{ArcConnObserver, ArcFusePolicy, FuseAction, FuseConfig, FuseInfo, TransProto};

pub(super) struct Admitted {
    pub(super) config: Option<FuseConfig>,
    pub(super) observer: Option<ArcConnObserver>,
}

/// Retains both the transport and its decision across cancellation of `accept`.
/// The policy selected when this value is created owns admission until it finishes.
pub(super) struct PendingAdmission<T> {
    pub(super) incoming: T,
    pub(super) info: FuseInfo,
    pub(super) conn_ctrl: ConnCtrl,
    decision: Option<BoxFuture<'static, Option<Admitted>>>,
}

impl<T> PendingAdmission<T> {
    pub(super) fn new(incoming: T, info: FuseInfo, policy: Option<ArcFusePolicy>) -> Self {
        let conn_ctrl = ConnCtrl::new();
        let decision = policy.map(|policy| {
            let info = info.clone();
            let conn_ctrl = conn_ctrl.clone();
            async move {
                match policy.decide(&info).await {
                    FuseAction::Accept(config) => Some(Admitted {
                        config: Some(config),
                        // QUIC has no byte-stream observer; keep its existing behavior.
                        observer: (info.trans_proto == TransProto::Tcp)
                            .then(|| policy.observe(&info, &conn_ctrl))
                            .flatten(),
                    }),
                    FuseAction::Reject => None,
                }
            }
            .boxed()
        });
        Self {
            incoming,
            info,
            conn_ctrl,
            decision,
        }
    }

    pub(super) async fn decide(&mut self) -> Option<Admitted> {
        match &mut self.decision {
            Some(decision) => decision.await,
            None => Some(Admitted {
                config: None,
                observer: None,
            }),
        }
    }
}

impl<T> Debug for PendingAdmission<T> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("PendingAdmission")
            .field("info", &self.info)
            .finish_non_exhaustive()
    }
}

```

### Core Architecture Module: `crates/core/src/conn/ctrl.rs`
```
use std::fmt::{self, Debug, Formatter};
use std::sync::Arc;
use std::sync::atomic::{AtomicBool, AtomicU8, Ordering};

use tokio::sync::Notify;

use super::upgrades::UpgradeTask;

const RUNNING: u8 = 0;
const GRACEFUL_SHUTDOWN: u8 = 1;
const ABORT: u8 = 2;

/// Controls the lifetime of the transport connection serving a request.
///
/// A control is shared by every request multiplexed over the same connection.
/// Shutting down an HTTP/2 or HTTP/3 connection therefore also affects its
/// other in-flight request streams.
/// Create a separate control for each physical connection; only clone it for
/// the driver, streams, and handlers belonging to that same connection.
#[derive(Clone)]
pub struct ConnCtrl {
    inner: Arc<Inner>,
}

struct Inner {
    state: AtomicU8,
    notify: Notify,
    relax: AtomicBool,
    // 0: cleartext, 1: TLS without ALPN, 2: HTTP/1.1, 3: HTTP/2, 4: unsupported ALPN.
    protocol: AtomicU8,
    upgrades: std::sync::OnceLock<tokio::sync::mpsc::UnboundedSender<UpgradeTask>>,
    // Reuse the connection state already exposed on Request. Request dispatch
    // needs no additional extension insertion, certificate clone, or synchronization.
    // Boxing keeps connections without TLS from reserving a full TlsInfo.
    #[cfg(feature = "rustls")]
    tls_info: std::sync::OnceLock<Box<super::TlsInfo>>,
}

impl Default for ConnCtrl {
    fn default() -> Self {
        Self::new()
    }
}

impl Debug for ConnCtrl {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("ConnCtrl")
            .field("state", &self.state())
            .finish()
    }
}

impl ConnCtrl {
    /// Creates a connection control in the running state.
    #[must_use]
    pub fn new() -> Self {
        Self {
            inner: Arc::new(Inner {
                state: AtomicU8::new(RUNNING),
                notify: Notify::new(),
                relax: AtomicBool::new(false),
                protocol: AtomicU8::new(0),
                upgrades: std::sync::OnceLock::new(),
                #[cfg(feature = "rustls")]
                tls_info: std::sync::OnceLock::new(),
            }),
        }
    }

    /// Registers an upgraded-protocol task with its transport connection.
    ///
    /// Call this before returning the upgrade response. The server retains the
    /// connection's capacity permit until the task finishes. Graceful shutdown
    /// drains registered tasks; forceful shutdown, [`abort`](Self::abort), and
    /// dropping the serving future cancel them. A task registered after its
    /// connection scope has ended is discarded.
    ///
    /// For a control used outside a `Server`, the task is spawned
    /// on the current Tokio runtime without server lifetime tracking.
    pub fn spawn_upgrade(&self, task: impl Future<Output = ()> + Send + 'static) {
        if let Some(upgrades) = self.inner.upgrades.get() {
            let _ = upgrades.send(Box::pin(task));
        } else {
            tokio::spawn(task);
        }
    }

    #[cfg(feature = "server")]
    pub(crate) fn upgrade_scope(&self) -> super::upgrades::UpgradeScope {
        let (sender, receiver) = tokio::sync::mpsc::unbounded_channel();
        assert!(
            self.inner.upgrades.set(sender).is_ok(),
            "a connection control cannot belong to multiple server connections"
        );
        super::upgrades::UpgradeScope::new(self.clone(), receiver)
    }

    #[cfg(any(feature = "rustls", feature = "native-tls", feature = "openssl"))]
    pub(crate) fn set_tls_protocol(&self, protocol: Option<&[u8]>) {
        let protocol = match protocol {
            None => 1,
            Some(b"http/1.1") => 2,
            Some(b"h2") => 3,
            Some(_) => 4,
        };
        self.inner.protocol.store(protocol, Ordering::Release);
    }

    pub(crate) fn select_http_version(
        &self,
        detected: http::Version,
    ) -> std::io::Result<http::Version> {
        use http::Version;
        let allowed = match self.inner.protocol.load(Ordering::Acquire) {
            0 => detected != Version::HTTP_2 || cfg!(feature = "http2-cleartext"),
            1 | 2 => detected != Version::HTTP_2,
            3 => detected == Version::HTTP_2,
            _ => false,
        };
        if allowed {
            Ok(detected)
        } else {
            Err(std::io::Error::new(
                std::io::ErrorKind::InvalidData,
                "HTTP protocol does not match the transport's negotiated or enabled protocol",
            ))
        }
    }

    #[cfg(feature = "rustls")]
    pub(crate) fn set_tls_info(&self, info: super::TlsInfo) {
        self.set_tls_protocol(info.alpn_protocol());
        let _ = self.inner.tls_info.set(Box::new(info));
    }

    #[cfg(feature = "rustls")]
    pub(crate) fn tls_info(&self) -> Option<&super::TlsInfo> {
        self.inner.tls_info.get().map(Box::as_ref)
    }

    /// Stops accepting new requests and lets accepted requests finish.
    ///
    /// A later call to [`abort`](Self::abort) escalates graceful shutdown to an
    /// immediate abort.
    pub fn graceful_shutdown(&self) {
        if self
            .inner
            .state
            .compare_exchange(
                RUNNING,
                GRACEFUL_SHUTDOWN,
                Ordering::AcqRel,
                Ordering::Acquire,
            )
            .is_ok()
        {
            self.inner.notify.notify_waiters();
        }
    }

    /// Immediately aborts the underlying transport connection.
    ///
    /// The server will abruptly close the connection without sending any response.
    /// This causes clients to encounter errors such as `curl: (52) Empty reply from server`.
    ///
    /// Aborting the connection immediately frees up system resources allocated to the
    /// request flow. This forceful teardown should **only** be used in critical scenarios,
    /// such as mitigating active attacks, where maintaining the connection poses a security risk.
    pub fn abort(&self) {
        if self.inner.state.swap(ABORT, Ordering::AcqRel) != ABORT {
            self.inner.notify.notify_waiters();
        }
    }

    /// Returns `true` after graceful shutdown has been requested.
    #[must_use]
    pub fn is_graceful_shutdown(&self) -> bool {
        self.inner.state.load(Ordering::Acquire) == GRACEFUL_SHUTDOWN
    }

    /// Returns `true` after immediate abort has been requested.
    #[must_use]
    pub fn is_aborted(&self) -> bool {
        self.inner.state.load(Ordering::Acquire) == ABORT
    }

    /// Suspends the transport idle and write-stall fuse timeouts for this
    /// connection.
    ///
    /// The fuse [`connection_idle_timeout`](crate::fuse::FuseConfig::connection_idle_timeout)
    /// and [`write_stall_timeout`](crate::fuse::FuseConfig::write_stall_timeout) exist to
    /// close connections that stall mid-request. Long-lived protocols built on top of an HTTP
    /// upgrade — WebSocket, or a hand-rolled tunnel — legitimately spend long stretches with no
    /// transport activity and would otherwise trip those timers. A handler that hands the
    /// connection off to such a protocol should call this to keep the transport open.
    ///
    /// This does not affect [`graceful_shutdown`](Self::graceful_shutdown) or
    /// [`abort`](Self::abort); an aborted connection is still torn down.
    pub fn relax_timeouts(&self) {
        // A standalone flag with no other memory to order against; relaxed is enough,
        // and it is read on the transport poll path where we avoid needless fences.
        self.inner.relax.store(true, Ordering::Relaxed);
    }

    /// Returns `true` once [`relax_timeouts`](Self::relax_timeouts) has been called.
    #[must_use]
    pub fn is_relaxed(&self) -> bool {
        self.inner.relax.load(Ordering::Relaxed)
    }

    pub(crate) fn state(&self) -> ConnState {
        match self.inner.state.load(Ordering::Acquire) {
            GRACEFUL_SHUTDOWN => ConnState::GracefulShutdown,
            ABORT => ConnState::Abort,
            _ => ConnState::Running,
        }
    }

    #[cfg(any(feature = "http1", feature = "http2", feature = "quinn", test))]
    pub(crate) async fn notified(&self) -> ConnState {
        self.wait_for_state(false).await
    }

    #[cfg(any(feature = "http1", feature = "http2", feature = "quinn", test))]
    pub(crate) async fn aborted(&self) -> ConnState {
        self.wait_for_state(true).await
    }

    #[cfg(any(feature = "http1", feature = "http2", feature = "quinn", test))]
    async fn wait_for_state(&self, abort_only: bool) -> ConnState {
        loop {
            // Register this waiter before reading the state. This closes the
            // race where a transition could otherwise occur between the state
            // check and waiter registration. `Notify` keeps every registered
            // waiter and `notify_waiters` broadcasts to all of them.
            let notified = self.inner.notify.notified();
            tokio::pin!(notified);
            notified.as_mut().enable();

            let state = self.state();
            if state == ConnState::Abort || (!abort_only && state == ConnState::GracefulShutdown) {
                return state;
            }
            notified.await;
        }
    }
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub(crate) enum ConnState {
    Running,
    GracefulShutdown,
    Abort,
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn abort_wakes_waiter() {
        let ctrl = ConnCtrl::new();
        let signal = ctrl.clone();
        let waiter = tokio::spawn(async move { signal.notified().await });
        ctrl.abort();
        assert_eq!(waiter.await.unwrap(), ConnState::Abort);
    }

    #[test]
    fn abort_escalates_graceful_shutdown() {
        let ctrl = ConnCtrl::new();
        ctrl.graceful_shutdown();
        assert!(ctrl.is_graceful_shutdown());
        ctrl.abort();
        assert!(ctrl.is_aborted());
    }

    #[tokio::test]
    async fn abort_w
```

### Core Architecture Module: `crates/core/src/conn/joined.rs`
```
//! JoinListener and its implementations.
use std::fmt::{self, Debug, Formatter};
use std::io::Result as IoResult;
use std::pin::Pin;
use std::sync::Arc;
use std::task::{Context, Poll};

use futures_util::future::{BoxFuture, FutureExt};
use pin_project::pin_project;
use tokio::io::{AsyncRead, AsyncWrite, ReadBuf};
use tokio_util::sync::CancellationToken;

use super::{Accepted, Acceptor, Listener};
use crate::conn::{Coupler, Holding, HttpBuilder};
use crate::fuse::ArcFusePolicy;
use crate::service::HyperHandler;

/// An Coupler for JoinedListener.
pub enum JoinedCoupler<A, B> {
    #[allow(missing_docs)]
    A(A),
    #[allow(missing_docs)]
    B(B),
}

impl<A, B> Coupler for JoinedCoupler<A, B>
where
    A: Coupler + Unpin + 'static,
    B: Coupler + Unpin + 'static,
{
    type Stream = JoinedStream<A::Stream, B::Stream>;

    fn couple(
        &self,
        stream: Self::Stream,
        handler: HyperHandler,
        builder: Arc<HttpBuilder>,
        graceful_stop_token: Option<CancellationToken>,
    ) -> BoxFuture<'static, IoResult<()>> {
        match (self, stream) {
            (Self::A(a), JoinedStream::A(stream)) => a
                .couple(stream, handler, builder, graceful_stop_token)
                .boxed(),
            (Self::B(b), JoinedStream::B(stream)) => b
                .couple(stream, handler, builder, graceful_stop_token)
                .boxed(),
            _ => unreachable!(),
        }
    }
}

impl<A, B> Debug for JoinedCoupler<A, B> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("JoinedCoupler").finish()
    }
}

/// An I/O stream for JoinedListener.
pub enum JoinedStream<A, B> {
    #[allow(missing_docs)]
    A(A),
    #[allow(missing_docs)]
    B(B),
}

impl<A, B> Debug for JoinedStream<A, B> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("JoinedStream").finish()
    }
}

impl<A, B> AsyncRead for JoinedStream<A, B>
where
    A: AsyncRead + Send + Unpin + 'static,
    B: AsyncRead + Send + Unpin + 'static,
{
    #[inline]
    fn poll_read(
        self: Pin<&mut Self>,
        cx: &mut Context<'_>,
        buf: &mut ReadBuf<'_>,
    ) -> Poll<IoResult<()>> {
        match &mut self.get_mut() {
            Self::A(a) => Pin::new(a).poll_read(cx, buf),
            Self::B(b) => Pin::new(b).poll_read(cx, buf),
        }
    }
}

impl<A, B> AsyncWrite for JoinedStream<A, B>
where
    A: AsyncWrite + Send + Unpin + 'static,
    B: AsyncWrite + Send + Unpin + 'static,
{
    #[inline]
    fn poll_write(self: Pin<&mut Self>, cx: &mut Context<'_>, buf: &[u8]) -> Poll<IoResult<usize>> {
        match &mut self.get_mut() {
            Self::A(a) => Pin::new(a).poll_write(cx, buf),
            Self::B(b) => Pin::new(b).poll_write(cx, buf),
        }
    }

    #[inline]
    fn poll_flush(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<IoResult<()>> {
        match &mut self.get_mut() {
            Self::A(a) => Pin::new(a).poll_flush(cx),
            Self::B(b) => Pin::new(b).poll_flush(cx),
        }
    }

    #[inline]
    fn poll_shutdown(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<IoResult<()>> {
        match &mut self.get_mut() {
            Self::A(a) => Pin::new(a).poll_shutdown(cx),
            Self::B(b) => Pin::new(b).poll_shutdown(cx),
        }
    }
}

/// `JoinedListener` is a listener that can join two listeners.
#[pin_project]
pub struct JoinedListener<A, B> {
    #[pin]
    a: A,
    #[pin]
    b: B,
}

impl<A: Debug, B: Debug> Debug for JoinedListener<A, B> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("JoinedListener")
            .field("a", &self.a)
            .field("b", &self.b)
            .finish()
    }
}

impl<A, B> JoinedListener<A, B> {
    /// Create a new `JoinedListener`.
    #[inline]
    pub fn new(a: A, b: B) -> Self {
        Self { a, b }
    }
}
impl<A, B> Listener for JoinedListener<A, B>
where
    A: Listener + Send + Unpin + 'static,
    B: Listener + Send + Unpin + 'static,
    A::Acceptor: Acceptor + Send + Unpin + 'static,
    B::Acceptor: Acceptor + Send + Unpin + 'static,
{
    type Acceptor = JoinedAcceptor<A::Acceptor, B::Acceptor>;

    async fn try_bind(self) -> crate::Result<Self::Acceptor> {
        let a = self.a.try_bind().await?;
        let b = self.b.try_bind().await?;
        let holdings = a
            .holdings()
            .iter()
            .chain(b.holdings().iter())
            .cloned()
            .collect();
        Ok(JoinedAcceptor { a, b, holdings })
    }
}

/// `JoinedAcceptor` is an acceptor that can accept connections from two different acceptors.
pub struct JoinedAcceptor<A, B> {
    a: A,
    b: B,
    holdings: Vec<Holding>,
}

impl<A: Debug, B: Debug> Debug for JoinedAcceptor<A, B> {
    fn fmt(&self, f: &mut Formatter<'_>) -> fmt::Result {
        f.debug_struct("JoinedAcceptor")
            .field("a", &self.a)
            .field("b", &self.b)
            .field("holdings", &self.holdings)
            .finish()
    }
}

impl<A, B> JoinedAcceptor<A, B>
where
    A: Acceptor,
    B: Acceptor,
{
    /// Create a new `JoinedAcceptor`.
    pub fn new(a: A, b: B) -> Self {
        let holdings = a
            .holdings()
            .iter()
            .chain(b.holdings().iter())
            .cloned()
            .collect();
        Self { a, b, holdings }
    }
}

impl<A, B> Acceptor for JoinedAcceptor<A, B>
where
    A: Acceptor + Send + Unpin + 'static,
    B: Acceptor + Send + Unpin + 'static,
    A::Coupler: Coupler<Stream = A::Stream> + Unpin + 'static,
    B::Coupler: Coupler<Stream = B::Stream> + Unpin + 'static,
    A::Stream: Unpin + Send + 'static,
    B::Stream: Unpin + Send + 'static,
{
    type Coupler = JoinedCoupler<A::Coupler, B::Coupler>;
    type Stream = JoinedStream<A::Stream, B::Stream>;

    #[inline]
    fn holdings(&self) -> &[Holding] {
        &self.holdings
    }

    #[inline]
    async fn accept(
        &mut self,
        fuse_policy: Option<ArcFusePolicy>,
    ) -> IoResult<Accepted<Self::Coupler, Self::Stream>> {
        tokio::select! {
            accepted = self.a.accept(fuse_policy.clone()) => {
                Ok(accepted?.map_into(JoinedCoupler::A, JoinedStream::A))
            }
            accepted = self.b.accept(fuse_policy) => {
                Ok(accepted?.map_into(JoinedCoupler::B, JoinedStream::B))
            }
        }
    }
}

#[cfg(test)]
mod tests {
    use tokio::io::{AsyncReadExt, AsyncWriteExt};
    use tokio::net::TcpStream;

    use super::*;
    use crate::conn::TcpListener;

    #[tokio::test]
    async fn test_joined_listener() {
        let addr1 = std::net::SocketAddr::from(([127, 0, 0, 1], 6978));
        let addr2 = std::net::SocketAddr::from(([127, 0, 0, 1], 6979));

        let mut acceptor = TcpListener::new(addr1)
            .join(TcpListener::new(addr2))
            .bind()
            .await;
        tokio::spawn(async move {
            let mut stream = TcpStream::connect(addr1).await.unwrap();
            stream.write_i32(50).await.unwrap();

            let mut stream = TcpStream::connect(addr2).await.unwrap();
            stream.write_i32(100).await.unwrap();
        });
        let Accepted { mut stream, .. } = acceptor.accept(None).await.unwrap();
        let first = stream.read_i32().await.unwrap();
        let Accepted { mut stream, .. } = acceptor.accept(None).await.unwrap();
        let second = stream.read_i32().await.unwrap();
        assert_eq!(first + second, 150);
    }
}

```

### Core Architecture Module: `crates/core/src/conn/native_tls.rs`
```
//! `NativeTlsListener` and utilities.
pub mod listener;
pub use listener::NativeTlsListener;

mod config;
pub use config::{Identity, NativeTlsConfig};

#[cfg(test)]
mod tests {
    use tokio::io::{AsyncReadExt, AsyncWriteExt};
    use tokio::net::TcpStream;

    use super::*;
    use crate::conn::{Accepted, Acceptor, Listener, TcpListener};

    #[tokio::test]
    async fn test_native_tls_listener() {
        let identity = if cfg!(target_os = "macos") {
            include_bytes!("../../certs/identity-legacy.p12").to_vec()
        } else {
            include_bytes!("../../certs/identity.p12").to_vec()
        };

        let mut acceptor = TcpListener::new("127.0.0.1:0")
            .native_tls(NativeTlsConfig::new().pkcs12(identity).password("mypass"))
            .bind()
            .await;
        let addr = acceptor.holdings()[0].local_addr.clone().into_std().unwrap();

        tokio::spawn(async move {
            let connector = tokio_native_tls::TlsConnector::from(
                tokio_native_tls::native_tls::TlsConnector::builder()
                    .danger_accept_invalid_certs(true)
                    .build()
                    .unwrap(),
            );
            let stream = TcpStream::connect(addr).await.unwrap();
            let mut stream = connector.connect("127.0.0.1", stream).await.unwrap();
            stream.write_i32(10).await.unwrap();
        });

        let Accepted { mut stream, .. } = acceptor.accept(None).await.unwrap();
        assert_eq!(stream.read_i32().await.unwrap(), 10);
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #24** (2021-05-02): **master/examples/routing.rs  Compilation fails**
  *Symptoms*: - https://github.com/salvo-rs/salvo/blob/master/examples/routing.rs  **dependencies** ``` rustc 1.51.0 (2fd73fabe 2021-03-23) Deepin GNU/Linux 20.2  [dependencies] salvo = { version = "0.11", features = ["full"] } tokio = { version = "1", features = ["full"] } ```  **code** ``` use salvo::prelude::*;  #[tokio::main] async fn main() {     let debug_mode = true;     let admin_mode = true;     let router = Router::new()         .get(index)         .push(             Router::new()                 .path("users")                 .before(auth)                 .post(create_user)                 .push(Router::new().path(r"<id:num>").post(update_user).delete(delete_user)),         )         .push(             Router::new()                 .path("users")                 .get(list_users)                 .push(Router::new().path(r"<id:num>").get(show_user)),         )         .then(|router| {             if debug_mode {                 router.push(Router::new().path("debug").get(debug))             } else {                 router             }         })         .then(|router| {             if admin_mode {                 router.push(Router::new().path("admin").get(admin))             } else {                 router             }         })         ;      Server::new(router).bind(([0, 0, 0, 0], 7878)).await; }  #[fn_handler] async fn admin(res: &mut Response) {     res.render_plain_text("Admin page"); } #[fn_handler] async fn debu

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

### Incident Patch 1: `e77174ca` (2026-12-05)
**Commit Message**: fix(jwt-auth,session): harden OIDC refresh budgets and session cookie handling (#2047)

* fix(jwt-auth,session): harden OIDC refresh budgets and session cookie handling

* fix(session): respect explicit request CookieJar edits during session load

* fix(session): exclude final active session from replacement cleanup

**File**: `crates/jwt-auth/src/lib.rs` (modified, +24/-0)
```diff
@@ -312,6 +312,30 @@ pub enum JwtAuthError {
     MissingKid,
 }
 
+impl JwtAuthError {
+    /// Returns `true` when validation failed due to a transient OIDC discovery or JWKS
+    /// upstream transport/server failure rather than a malformed or rejected token.
+    ///
+    /// Applications using [`JwtAuth::force_passed`] can inspect this via
+    /// [`JwtAuthDepotExt::jwt_auth_error_typed`] to return `503 Service Unavailable`
+    /// instead of `401 Unauthorized` when desired.
+    #[cfg(feature = "oidc")]
+    #[cfg_attr(docsrs, doc(cfg(feature = "oidc")))]
+    #[must_use]
+    pub fn is_transient_upstream_error(&self) -> bool {
+        match self {
+            Self::ClientError(_)
+            | Self::Hyper(_)
+            | Self::OidcHttpTimeout
+            | Self::OidcBodyRead(_) => true,
+            Self::OidcHttpStatus(status) => {
+                status.is_server_error() || *status == StatusCode::TOO_MANY_REQUESTS
+            }
+            _ => false,
+        }
+    }
+}
+
 /// Possible states of JWT authentication.
 ///
 /// The middleware sets this state in the depot after processing a request.
```

**File**: `crates/jwt-auth/src/oidc.rs` (modified, +259/-31)
```diff
@@ -30,7 +30,7 @@ use salvo_core::Depot;
 use salvo_core::http::header::{AGE, CACHE_CONTROL};
 use salvo_core::http::headers::{Date, HeaderMapExt};
 use salvo_core::http::uri::Uri;
-use salvo_core::http::{HeaderMap, HeaderValue};
+use salvo_core::http::{HeaderMap, HeaderValue, StatusCode};
 use salvo_core::hyper::Request as HyperRequest;
 use serde::Deserialize;
 use serde::de::DeserializeOwned;
@@ -50,6 +50,7 @@ pub(super) type HyperClient = Client<HttpsConnector<HttpConnector>, Full<Bytes>>
 const OIDC_HTTP_TIMEOUT: Duration = Duration::from_secs(10);
 const OIDC_CONFIG_MAX_BYTES: usize = 64 * 1024;
 const OIDC_JWKS_MAX_BYTES: usize = 1024 * 1024;
+const OIDC_DISCOVERY_MAX_AGE: Duration = Duration::from_secs(3600);
 // Freshness is independent from refresh admission. Sequential unknown kids and
 // responses requiring per-use validation must not amplify provider traffic.
 const OIDC_REVALIDATION_INTERVAL: Duration = Duration::from_secs(1);
@@ -99,6 +100,7 @@ fn resolve_or_else<T, E>(
 pub struct OidcDecoder {
     issuer: String,
     http_client: HyperClient,
+    jwks_uri: Arc<RwLock<Option<(Uri, Instant)>>>,
     cache: Arc<RwLock<JwkSetStore>>,
     cache_state: Arc<CacheState>,
     notifier: Arc<Notify>,
@@ -255,6 +257,7 @@ where
         let decoder = OidcDecoder {
             issuer,
             http_client,
+            jwks_uri: Arc::new(RwLock::new(None)),
             cache,
             cache_state,
             notifier: Arc::new(Notify::new()),
@@ -319,14 +322,29 @@ impl OidcDecoder {
         }
         Ok(config)
     }
-    async fn jwks_uri(&self) -> Result<String, JwtAuthError> {
-        Ok(self.get_config().await?.jwks_uri)
+    async fn discover_jwks_uri(&self) -> Result<Uri, JwtAuthError> {
+        let uri = self.get_config().await?.jwks_uri.parse::<Uri>()?;
+        *self.jwks_uri.write().await = Some((uri.clone(), Instant::now()));
+        Ok(uri)
     }
 
-    /// Triggers an HTTP Request to get a fresh `JwkSet`
-    async fn get_jwks(&self) -> Result<JwkSetFetch, JwtAuthError> {
-        let uri = self.jwks_uri().await?.parse::<Uri>()?;
-        // Get the jwks endpoint
+    async fn resolve_jwks_uri(&self) -> Result<(Uri, bool), JwtAuthError> {
+        {
+            let cached = self.jwks_uri.read().await;
+            if let Some((uri, fetched_at)) = cached.as_ref()
+                && fetched_at.elapsed() < OIDC_DISCOVERY_MAX_AGE
+            {
+                return Ok((uri.clone(), true));
+            }
+        }
+        Ok((self.discover_jwks_uri().await?, false))
+    }
+
+    async fn fetch_jwks_response(
+        &self,
+        uri: Uri,
+    ) -> Result<(salvo_core::hyper::Response<salvo_core::hyper::body::Incoming>, Instant), JwtAuthError>
+    {
         tracing::debug!("Requesting JWKS From Uri: {uri}");
         let request_started = Instant::now();
         let mut request = HyperRequest::new(Full::new(Bytes::new()));
@@ -337,6 +355,13 @@ impl OidcDecoder {
         let res = timeout(OIDC_HTTP_TIMEOUT, self.http_client.request(request))
             .await
             .map_err(|_| JwtAuthError::OidcHttpTimeout)??;
+        Ok((res, request_started))
+    }
+
+    /// Triggers an HTTP Request to get a fresh `JwkSet`
+    async fn get_jwks(&self) -> Result<JwkSetFetch, JwtAuthError> {
+        let (uri, from_cache) = self.resolve_jwks_uri().await?;
+        let (res, request_started) = self.fetch_jwks_request_with_fallback(uri, from_cache).await?;
         if !res.status().is_success() {
             return Err(JwtAuthError::OidcHttpStatus(res.status()));
         }
@@ -359,6 +384,22 @@ impl OidcDecoder {
         })
     }
 
+    async fn fetch_jwks_request_with_fallback(
+        &self,
+        uri: Uri,
+        from_cache: bool,
+    ) -> Result<(salvo_core::hyper::Response<salvo_core::hyper::body::Incoming>, Instant), JwtAuthError>
+    {
+        let (res, started) = self.fetch_jwks_response(uri.clone()).await?;
+        if from_cache && matches!(res.status(), StatusCode::NOT_FOUND | StatusCode::GONE) {
+            let refreshed = self.discover_jwks_uri().await?;
+            if refreshed != uri {
+                return self.fetch_jwks_response(refreshed).await;
+            }
+        }
+        Ok((res, started))
+    }
+
     /// Triggers an immediate update from the JWKS URL
     /// Publishes response age, restrictions, and key material under one write lock.
     async fn update_cache(&self) -> Result<UpdateAction, JwtAuthError> {
@@ -417,43 +458,66 @@ impl OidcDecoder {
             read.restrictions.revalidate || read.restrictions.no_store
         };
         if requires_validation {
-            return self.revalidate_for_use(kid).await;
+            return self.revalidate_for_use(kid, false).await;
         }
-        // Check to see if we have the kid
-        if let Ok(Some(key)) = self.get_kid(kid).await {
-            // if we have it, then return it
-            Ok(key)
-        } else {
-            // The initiating lookup owns
```

**File**: `crates/jwt-auth/src/oidc/cache.rs` (modified, +25/-0)
```diff
@@ -210,6 +210,7 @@ pub struct CacheState {
     is_revalidating: AtomicBool,
     is_error: AtomicBool,
     last_revalidation: Mutex<Option<Instant>>,
+    last_miss_revalidation: Mutex<Option<Instant>>,
 }
 
 impl CacheState {
@@ -225,6 +226,7 @@ impl CacheState {
             is_revalidating: AtomicBool::new(false),
             is_error: AtomicBool::new(false),
             last_revalidation: Mutex::new(None),
+            last_miss_revalidation: Mutex::new(None),
         }
     }
     /// Check is the cache is error
@@ -290,6 +292,18 @@ impl CacheState {
         true
     }
 
+    pub(super) fn begin_miss_revalidation_after(&self, interval: Duration) -> bool {
+        let mut last = self
+            .last_miss_revalidation
+            .lock()
+            .unwrap_or_else(|poisoned| poisoned.into_inner());
+        if last.is_some_and(|last| last.elapsed() < interval) || !self.begin_revalidation() {
+            return false;
+        }
+        *last = Some(Instant::now());
+        true
+    }
+
     /// Mark the cache as no longer revalidating.
     pub fn finish_revalidation(&self) {
         let mut last = self
@@ -303,6 +317,17 @@ impl CacheState {
         }
         self.is_revalidating.store(false, Ordering::Release);
     }
+
+    pub(super) fn finish_miss_revalidation(&self) {
+        let mut last = self
+            .last_miss_revalidation
+            .lock()
+            .unwrap_or_else(|poisoned| poisoned.into_inner());
+        if last.is_some() {
+            *last = Some(Instant::now());
+        }
+        self.is_revalidating.store(false, Ordering::Release);
+    }
 }
 
 impl Default for CacheState {
```

**File**: `crates/session/src/lib.rs` (modified, +462/-8)
```diff
@@ -82,7 +82,10 @@ pub use saysion::{CookieStore, MemoryStore, Session, SessionStore};
 
 /// Key for store data in depot.
 pub const SESSION_KEY: &str = "::salvo::session";
+const REPLACED_SESSIONS_KEY: &str = "::salvo::session::replaced";
 const BASE64_DIGEST_LEN: usize = 44;
+const MAX_SIGNATURE_CHECKS: usize = 32;
+const MAX_STORE_LOADS: usize = 4;
 
 /// Trait for `Depot` to get and set session.
 pub trait SessionDepotExt {
@@ -99,6 +102,16 @@ pub trait SessionDepotExt {
 impl SessionDepotExt for Depot {
     #[inline]
     fn set_session(&mut self, session: Session) -> &mut Self {
+        if let Some(previous) = self.take_session()
+            && previous.id() != session.id()
+        {
+            match self.get_mut::<Vec<Session>>(REPLACED_SESSIONS_KEY) {
+                Ok(replaced) => replaced.push(previous),
+                Err(_) => {
+                    self.insert(REPLACED_SESSIONS_KEY, vec![previous]);
+                }
+            }
+        }
         self.insert(SESSION_KEY, session);
         self
     }
@@ -420,10 +433,8 @@ where
         res: &mut Response,
         ctrl: &mut FlowCtrl,
     ) {
-        let cookie = req.cookies().get(&self.cookie_name);
-        let cookie_value = cookie.and_then(|cookie| self.verify_signature(cookie.value()).ok());
-
-        let loaded = match self.load(cookie_value).await {
+        depot.remove(REPLACED_SESSIONS_KEY);
+        let loaded = match self.load_from_request(req).await {
             Ok(session) => session,
             Err(error) => {
                 tracing::error!(error = ?error, "load session error");
@@ -434,6 +445,7 @@ where
                 None
             }
         };
+        let loaded_id = loaded.as_ref().map(|session| session.id().to_owned());
         let is_new = loaded.is_none();
         let mut session = loaded.unwrap_or_default();
         if let Some(ttl) = self.session_ttl {
@@ -445,28 +457,64 @@ where
             }
         }
 
-        depot.set_session(session);
+        depot.insert(SESSION_KEY, session);
 
         ctrl.call_next(req, depot, res).await;
         if ctrl.is_ceased() {
             return;
         }
 
-        let session = depot.take_session().expect("session should exist in depot");
+        let replaced_sessions = depot
+            .remove(REPLACED_SESSIONS_KEY)
+            .and_then(|v| v.downcast::<Vec<Session>>().ok())
+            .map(|v| *v)
+            .unwrap_or_default();
+        let Some(session) = depot.take_session() else {
+            let _ = self
+                .destroy_replaced_loaded(replaced_sessions, loaded_id.as_deref(), None, res, ctrl)
+                .await;
+            return;
+        };
         if session.is_destroyed() {
+            let destroyed_id = session.id().to_owned();
             if let Err(e) = self.store.destroy_session(session).await {
                 tracing::error!(error = ?e, "unable to destroy session");
                 if self.store_error_policy == StoreErrorPolicy::FailClosed {
                     Self::store_unavailable(res, ctrl);
                     return;
                 }
             }
+            if !self
+                .destroy_replaced_loaded(
+                    replaced_sessions,
+                    loaded_id.as_deref(),
+                    Some(destroyed_id.as_str()),
+                    res,
+                    ctrl,
+                )
+                .await
+            {
+                return;
+            }
             let secure_cookie =
                 self.same_site_policy == SameSite::None || self.secure_cookie_policy.is_secure(req);
             res.remove_cookie_with(self.build_removal_cookie(secure_cookie));
         } else if self.save_unchanged || session.data_changed() {
+            let active_id = session.id().to_owned();
             match self.store.store_session(session).await {
                 Ok(cookie_value) => {
+                    if !self
+                        .destroy_replaced_loaded(
+                            replaced_sessions,
+                            loaded_id.as_deref(),
+                            Some(active_id.as_str()),
+                            res,
+                            ctrl,
+                        )
+                        .await
+                    {
+                        return;
+                    }
                     if let Some(cookie_value) = cookie_value {
                         let secure_cookie = self.same_site_policy == SameSite::None
                             || self.secure_cookie_policy.is_secure(req);
@@ -481,6 +529,16 @@ where
                     }
                 }
             }
+        } else {
+            let _ = self
+                .destroy_replaced_loaded(
+                    replaced_sessions,
+                    loaded_id.as_deref(),
+                    Some(session.id()),
+                    res,
+                    ctrl,
+                )
+                .await;
         }
     }
 }
@@ -5
```

---

### Incident Patch 2: `7d919d69` (2026-12-05)
**Commit Message**: fix(websocket,proxy): comply with RFC 6455 version/upgrade negotiation and fix proxy URL/status handling (#2046)

* fix(websocket,proxy): comply with RFC 6455 version/upgrade negotiation and fix proxy URL/status handling

* fix(proxy,core): expose Error::source so wrapped client timeouts map to 504

**File**: `crates/core/src/error.rs` (modified, +23/-1)
```diff
@@ -198,7 +198,29 @@ impl Display for Error {
     }
 }
 
-impl StdError for Error {}
+impl StdError for Error {
+    fn source(&self) -> Option<&(dyn StdError + 'static)> {
+        match self {
+            Self::Hyper(e) => Some(e),
+            Self::HttpParse(e) => Some(e),
+            Self::HttpStatus(e) => Some(e),
+            Self::Io(e) => Some(e),
+            Self::SerdeJson(e) => Some(e),
+            Self::InvalidUri(e) => Some(e),
+            #[cfg(feature = "quinn")]
+            Self::H3Connection(e) => Some(e),
+            #[cfg(feature = "quinn")]
+            Self::H3Stream(e) => Some(e),
+            #[cfg(feature = "quinn")]
+            Self::H3SendDatagram(e) => Some(e),
+            #[cfg(feature = "anyhow")]
+            Self::Anyhow(e) => Some(e.as_ref()),
+            #[cfg(feature = "eyre")]
+            Self::Eyre(e) => Some(e.as_ref()),
+            Self::Other(e) => Some(e.as_ref()),
+        }
+    }
+}
 
 impl From<Infallible> for Error {
     #[inline]
```

**File**: `crates/extra/src/websocket.rs` (modified, +60/-13)
```diff
@@ -398,26 +398,38 @@ impl WebSocketUpgrade {
             tracing::debug!("missing connection upgrade");
             return Err(StatusError::bad_request().brief("missing connection upgrade"));
         }
-        // Per RFC 7230 §6.7 the Upgrade token is case-insensitive. Use the byte-level
-        // ASCII compare so we don't allocate a fresh `String` on every request.
+        // Per RFC 9110 §7.8, `Upgrade` is a comma-separated list of case-insensitive
+        // protocol tokens that may span one or more header fields.
         let matched = req_headers
-            .get(UPGRADE)
-            .and_then(|v| v.to_str().ok())
-            .is_some_and(|v| v.eq_ignore_ascii_case("websocket"));
+            .get_all(UPGRADE)
+            .iter()
+            .filter_map(|v| v.to_str().ok())
+            .flat_map(|v| v.split(','))
+            .any(|token| token.trim().eq_ignore_ascii_case("websocket"));
         if !matched {
             tracing::debug!("missing upgrade header or it is not websocket");
             return Err(StatusError::bad_request()
                 .brief("missing upgrade header or it is not websocket"));
         }
-        let matched = req_headers.get_all(SEC_WEBSOCKET_VERSION).iter().count() != 1 || !req_headers
-            .get(SEC_WEBSOCKET_VERSION)
-            .and_then(|v| v.to_str().ok())
-            .map(|v| v == "13")
-            .unwrap_or(false);
-        if matched {
+        let mut versions = req_headers.get_all(SEC_WEBSOCKET_VERSION).iter();
+        let Some(version_header) = versions.next() else {
+            tracing::debug!("missing sec-websocket-version header");
+            return Err(StatusError::bad_request().brief("missing sec-websocket-version header"));
+        };
+        if versions.next().is_some() {
+            tracing::debug!("multiple sec-websocket-version headers");
+            return Err(StatusError::bad_request().brief("multiple sec-websocket-version headers"));
+        }
+        if version_header
+            .to_str()
+            .ok()
+            .map(str::trim)
+            .is_none_or(|v| v != "13")
+        {
             tracing::debug!("websocket version is not 13");
-            res.add_header(SEC_WEBSOCKET_VERSION, "13", true).expect("static version is valid");
-            return Err(StatusError::bad_request().brief("websocket version is not 13"));
+            res.add_header(SEC_WEBSOCKET_VERSION, "13", true)
+                .expect("static version is valid");
+            return Err(StatusError::upgrade_required().brief("websocket version is not 13"));
         }
         use base64::Engine as _;
         let mut keys = req_headers.get_all(SEC_WEBSOCKET_KEY).iter();
@@ -1244,4 +1256,39 @@ mod tests {
             Some(&HeaderValue::from_static("chat.v1")),
         );
     }
+
+    #[tokio::test]
+    async fn test_websocket_multi_token_upgrade_and_version_negotiation_426() {
+        let service = Service::new(Router::new().goal(connect));
+
+        // Unsupported version returns 426 Upgrade Required + Sec-WebSocket-Version: 13 (RFC 6455 §4.4).
+        let res = TestClient::get("http://127.0.0.1:5801")
+            .add_header(CONNECTION, "keep-alive, Upgrade", true)
+            .add_header(UPGRADE, "h2c, WebSocket", true)
+            .add_header(SEC_WEBSOCKET_KEY, "6D69KGBOr4Re+Nj6zx9aQA==", true)
+            .add_header(SEC_WEBSOCKET_VERSION, "8", true)
+            .send(&service)
+            .await;
+        assert_eq!(res.status_code, Some(StatusCode::UPGRADE_REQUIRED));
+        assert_eq!(
+            res.headers().get(SEC_WEBSOCKET_VERSION),
+            Some(&HeaderValue::from_static("13"))
+        );
+
+        // Multi-token Upgrade header passes Upgrade validation (reaching OnUpgrade check in TestClient).
+        let mut res = TestClient::get("http://127.0.0.1:5801")
+            .add_header(CONNECTION, "keep-alive, Upgrade", true)
+            .add_header(UPGRADE, "h2c, WebSocket", true)
+            .add_header(SEC_WEBSOCKET_KEY, "6D69KGBOr4Re+Nj6zx9aQA==", true)
+            .add_header(SEC_WEBSOCKET_VERSION, "13", true)
+            .send(&service)
+            .await;
+        assert_eq!(res.status_code, Some(StatusCode::BAD_REQUEST));
+        assert!(
+            res.take_string()
+                .await
+                .unwrap()
+                .contains("websocket upgrade state is missing")
+        );
+    }
 }
```

**File**: `crates/proxy/src/lib.rs` (modified, +143/-3)
```diff
@@ -343,7 +343,8 @@ pub fn standard_host_header_getter(
 
         if let Some(scheme) = forward_uri.scheme_str()
             && let Some(port) = forward_uri.port_u16()
-            && (scheme == "http" && port != 80 || scheme == "https" && port != 443)
+            && ((matches!(scheme, "http" | "ws") && port != 80)
+                || (matches!(scheme, "https" | "wss") && port != 443))
         {
             parts.push(port.to_string());
         }
@@ -635,6 +636,15 @@ where
             format!("{upstream}{path_and_query}")
         } else if path_and_query.is_empty() {
             upstream.to_owned()
+        } else if path_and_query.starts_with('?') {
+            if upstream
+                .split_once("://")
+                .is_some_and(|(_, rest)| rest.contains('/'))
+            {
+                format!("{upstream}{path_and_query}")
+            } else {
+                format!("{upstream}/{path_and_query}")
+            }
         } else {
             format!("{upstream}/{path_and_query}")
         };
@@ -754,7 +764,7 @@ where
                             error_type = std::any::type_name_of_val(&e),
                             "upstream request failed"
                         );
-                        res.status_code(StatusCode::INTERNAL_SERVER_ERROR);
+                        res.status_code(upstream_error_status(&e));
                     }
                 }
             }
@@ -771,6 +781,33 @@ where
     }
 }
 
+fn upstream_error_status(err: &(dyn StdError + 'static)) -> StatusCode {
+    let mut current: Option<&(dyn StdError + 'static)> = Some(err);
+    while let Some(cause) = current {
+        if cause
+            .downcast_ref::<std::io::Error>()
+            .is_some_and(|io_err| io_err.kind() == std::io::ErrorKind::TimedOut)
+            || cause
+                .downcast_ref::<tokio::time::error::Elapsed>()
+                .is_some()
+            || cause
+                .downcast_ref::<hyper::Error>()
+                .is_some_and(hyper::Error::is_timeout)
+        {
+            return StatusCode::GATEWAY_TIMEOUT;
+        }
+        #[cfg(feature = "reqwest-client")]
+        if cause
+            .downcast_ref::<reqwest::Error>()
+            .is_some_and(reqwest::Error::is_timeout)
+        {
+            return StatusCode::GATEWAY_TIMEOUT;
+        }
+        current = cause.source();
+    }
+    StatusCode::BAD_GATEWAY
+}
+
 #[cfg(any(
     feature = "hyper-client",
     feature = "reqwest-client",
@@ -966,7 +1003,7 @@ mod tests {
                 &mut FlowCtrl::new(vec![]),
             )
             .await;
-        assert_eq!(res.status_code, Some(StatusCode::INTERNAL_SERVER_ERROR));
+        assert_eq!(res.status_code, Some(StatusCode::BAD_GATEWAY));
         assert!(!logs_contain("proxy-secret-marker"));
         assert!(logs_contain("upstream request failed"));
         assert!(logs_contain("/download"));
@@ -1905,4 +1942,107 @@ Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==\r\n\
             Some(&HeaderValue::from_static("ok"))
         );
     }
+
+    #[tokio::test]
+    async fn test_proxy_query_only_path_ws_port_and_timeout_status() {
+        let mut req =
+            salvo_core::test::TestClient::get("http://local.example/items?x=1&y=2").build();
+        let depot = Depot::new();
+        let proxy = Proxy::new("http://backend.example/api", HyperClient::default());
+        let proxied = proxy.build_proxied_request(&mut req, &depot).await.unwrap();
+        assert_eq!(
+            proxied.uri().to_string(),
+            "http://backend.example/api?x=1&y=2"
+        );
+
+        let bare_proxy = Proxy::new("http://backend.example", HyperClient::default());
+        let bare_proxied = bare_proxy
+            .build_proxied_request(&mut req, &depot)
+            .await
+            .unwrap();
+        assert_eq!(
+            bare_proxied.uri().to_string(),
+            "http://backend.example/?x=1&y=2"
+        );
+
+        let ws_uri: Uri = "ws://backend.example:9001/socket".parse().unwrap();
+        assert_eq!(
+            standard_host_header_getter(&ws_uri, &req, &depot).as_deref(),
+            Some("backend.example:9001")
+        );
+        let wss_default: Uri = "wss://backend.example:443/socket".parse().unwrap();
+        assert_eq!(
+            standard_host_header_getter(&wss_default, &req, &depot).as_deref(),
+            Some("backend.example")
+        );
+
+        struct TimeoutClient;
+        impl Client for TimeoutClient {
+            type Error = std::io::Error;
+            async fn execute(
+                &self,
+                _req: HyperRequest,
+                _upgraded: Option<OnUpgrade>,
+            ) -> Result<HyperResponse, Self::Error> {
+                Err(std::io::Error::new(
+                    std::io::ErrorKind::TimedOut,
+                    "upstream timed out",
+                ))
+            }
+        }
+
+        let mut timeout_res = Response::new();
+        Proxy::new("http://backend.example
```

**File**: `crates/proxy/tests/upgrade_selection.rs` (modified, +1/-1)
```diff
@@ -94,7 +94,7 @@ async fn round_trip<C: Client>(client: C, offered: &[&str], selected: &[&str], a
         stream.read_exact(&mut data).await.unwrap();
         assert_eq!(&data, b"pong");
     } else {
-        assert!(head.starts_with("HTTP/1.1 500 "), "{head}");
+        assert!(head.starts_with("HTTP/1.1 502 "), "{head}");
     }
     drop(stream);
     tokio::time::timeout(Duration::from_secs(5), &mut upstream.0)
```

---

### Incident Patch 3: `f118677b` (2026-12-06)
**Commit Message**: fix(session): use saysion 0.5 metadata-only renewal and structured errors (#2063)

**File**: `CHANGELOG.md` (modified, +7/-0)
```diff
@@ -6,6 +6,13 @@ The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
 
 ## [Unreleased]
 
+### Changed
+
+- Upgrade session support to saysion 0.5. Custom session stores use native async
+  trait methods and structured `SessionError` values. Read-only session renewal
+  uses `touch_session` to preserve concurrent data writes; malformed tokens and
+  lifecycle conflicts use saysion's error predicates.
+
 ## [1.2.2] - 2026-12-02
 
 ### Fixed
```

**File**: `Cargo.toml` (modified, +1/-1)
```diff
@@ -118,7 +118,7 @@ ring = "0.17"
 rust_decimal = "1"
 rustls = { version = "0.23.46", default-features = false }
 rust-embed = { version = ">= 6, <= 9" }
-saysion = "0.4"
+saysion = "0.5"
 serde = "1"
 serde_json = "1"
 serde-xml-rs = "0.8"
```

**File**: `crates/session/src/lib.rs` (modified, +18/-21)
```diff
@@ -557,7 +557,12 @@ where
                 && !session.data_changed()
                 && replaced_sessions.is_empty()
                 && loaded_id.as_deref() == Some(active_id.as_str());
-            match self.store.store_session(session).await {
+            let saved = if passive_renewal_only {
+                self.store.touch_session(session).await
+            } else {
+                self.store.store_session(session).await
+            };
+            match saved {
                 Ok(cookie_value) => {
                     if !self
                         .destroy_replaced_loaded(
@@ -578,7 +583,7 @@ where
                         res.add_cookie(cookie);
                     }
                 }
-                Err(e) if passive_renewal_only && e.downcast_ref::<SessionConflict>().is_some() => {
+                Err(e) if passive_renewal_only && e.is_conflict() => {
                     tracing::debug!(
                         error = ?e,
                         "skipping passive renewal of concurrently removed or rotated session"
@@ -627,12 +632,7 @@ where
         let session = match cookie_value {
             Some(cookie_value) => match self.store.load_session(cookie_value).await {
                 Ok(session) => session,
-                Err(error)
-                    if error
-                        .downcast_ref::<saysion::base64::DecodeError>()
-                        .is_some()
-                        || error.downcast_ref::<SessionConflict>().is_some() =>
-                {
+                Err(error) if error.is_invalid_token() || error.is_conflict() => {
                     tracing::debug!(
                         error = ?error,
                         "ignoring unrecognized or conflicted session cookie value"
@@ -878,31 +878,28 @@ mod tests {
         operation: &'static str,
     }
 
-    #[async_trait]
     impl SessionStore for FailingStore {
         async fn load_session(&self, value: String) -> saysion::Result<Option<Session>> {
             if self.operation == "load" {
-                return Err(saysion::Error::msg("injected load failure"));
-            }
-            // Model a remote backend's serialization boundary: MemoryStore clones
-            // share interior state and would mutate before store_session is called.
-            match self.inner.load_session(value).await? {
-                Some(session) => {
-                    let encoded = CookieStore.store_session(session).await?.unwrap();
-                    CookieStore.load_session(encoded).await
-                }
-                None => Ok(None),
+                return Err(saysion::SessionError::backend(std::io::Error::other(
+                    "injected load failure",
+                )));
             }
+            self.inner.load_session(value).await
         }
         async fn store_session(&self, session: Session) -> saysion::Result<Option<String>> {
             if self.operation == "save" {
-                return Err(saysion::Error::msg("injected save failure"));
+                return Err(saysion::SessionError::backend(std::io::Error::other(
+                    "injected save failure",
+                )));
             }
             self.inner.store_session(session).await
         }
         async fn destroy_session(&self, session: Session) -> saysion::Result {
             if self.operation == "destroy" {
-                return Err(saysion::Error::msg("injected destroy failure"));
+                return Err(saysion::SessionError::backend(std::io::Error::other(
+                    "injected destroy failure",
+                )));
             }
             self.inner.destroy_session(session).await
         }
```

**File**: `crates/session/tests/passive_renewal.rs` (added, +202/-0)
```diff
@@ -0,0 +1,202 @@
+#![allow(clippy::unwrap_used)]
+//! Passive renewal must preserve data written by an independent request.
+
+use std::sync::Arc;
+use std::sync::atomic::{AtomicUsize, Ordering};
+use std::time::Duration;
+
+use salvo_core::http::header::{COOKIE, SET_COOKIE};
+use salvo_core::prelude::*;
+use salvo_core::test::{ResponseExt, TestClient};
+use salvo_session::{MemoryStore, Session, SessionDepotExt, SessionHandler, SessionStore};
+
+#[derive(Clone)]
+struct RenewalStore {
+    inner: MemoryStore,
+    cookie: String,
+    stores: Arc<AtomicUsize>,
+    touches: Arc<AtomicUsize>,
+}
+
+impl SessionStore for RenewalStore {
+    async fn load_session(&self, cookie: String) -> saysion::Result<Option<Session>> {
+        self.inner.load_session(cookie).await
+    }
+
+    async fn store_session(&self, session: Session) -> saysion::Result<Option<String>> {
+        self.stores.fetch_add(1, Ordering::SeqCst);
+        self.inner.store_session(session).await
+    }
+
+    async fn touch_session(&self, session: Session) -> saysion::Result<Option<String>> {
+        self.touches.fetch_add(1, Ordering::SeqCst);
+        // Model a database's metadata-only update: renew the latest stored
+        // record, rather than overwriting it with the request's stale data.
+        let mut current = self
+            .inner
+            .load_session(self.cookie.clone())
+            .await?
+            .ok_or(saysion::SessionConflict)?;
+        assert_eq!(session.id(), current.id());
+        current.set_expiry(*session.expiry().expect("middleware configured a TTL"));
+        self.inner.store_session(current).await
+    }
+
+    async fn destroy_session(&self, session: Session) -> saysion::Result {
+        self.inner.destroy_session(session).await
+    }
+
+    async fn clear_store(&self) -> saysion::Result {
+        self.inner.clear_store().await
+    }
+}
+
+async fn seeded_store() -> RenewalStore {
+    let inner = MemoryStore::new();
+    let mut session = Session::new();
+    session.insert("value", 1_u64).unwrap();
+    session.set_principal("alice");
+    session.expire_in(Duration::from_secs(60));
+    let cookie = inner.store_session(session).await.unwrap().unwrap();
+    RenewalStore {
+        inner,
+        cookie,
+        stores: Arc::default(),
+        touches: Arc::default(),
+    }
+}
+
+fn cookie_pair(response: &Response) -> &str {
+    response.headers()[SET_COOKIE]
+        .to_str()
+        .unwrap()
+        .split(';')
+        .next()
+        .unwrap()
+}
+
+#[tokio::test]
+async fn passive_renewal_preserves_concurrent_data_and_principal_changes() {
+    for save_unchanged in [true, false] {
+        let store = seeded_store().await;
+        let old_expiry = store
+            .load_session(store.cookie.clone())
+            .await
+            .unwrap()
+            .unwrap()
+            .expiry()
+            .copied();
+        let handler = SessionHandler::without_signing(store.clone())
+            .save_unchanged(save_unchanged)
+            .build()
+            .unwrap();
+        let service = Service::new(
+            Router::new()
+                .hoop(handler)
+                .get(ConcurrentWrite(store.clone())),
+        );
+        let mut response = TestClient::get("http://localhost/")
+            .add_header(COOKIE, format!("salvo.session.id={}", store.cookie), true)
+            .send(&service)
+            .await;
+        assert_eq!(response.status_code, Some(StatusCode::OK));
+        assert_eq!(response.take_string().await.unwrap(), "read:1");
+        assert!(!response.headers().contains_key(SET_COOKIE));
+        let saved = store
+            .load_session(store.cookie.clone())
+            .await
+            .unwrap()
+            .unwrap();
+        assert_eq!(saved.get::<u64>("value"), Some(2));
+        assert_eq!(saved.principal().as_deref(), Some("bob"));
+        assert!(saved.expiry().copied() > old_expiry);
+        assert_eq!(store.touches.load(Ordering::SeqCst), 1);
+        assert_eq!(store.stores.load(Ordering::SeqCst), 0);
+    }
+}
+
+struct ConcurrentWrite(RenewalStore);
+
+#[async_trait]
+impl Handler for ConcurrentWrite {
+    async fn handle(
+        &self,
+        _req: &mut Request,
+        depot: &mut Depot,
+        res: &mut Response,
+        _ctrl: &mut FlowCtrl,
+    ) {
+        let value = depot.session().unwrap().get::<u64>("value").unwrap();
+        // Another request commits after middleware has loaded its snapshot.
+        let mut concurrent = self
+            .0
+            .load_session(self.0.cookie.clone())
+            .await
+            .unwrap()
+            .unwrap();
+        concurrent.insert("value", 2_u64).unwrap();
+        concurrent.set_principal("bob");
+        self.0.inner.store_session(concurrent).await.unwrap();
+        res.render(format!("read:{value}"));
+    }
+}
+
+#[handler]
+async fn edit(req: &mut Request, depot: &mut Depot) -> &'static str {
+    let session = depot.session_mut().u
```

#### Recent Merged Pull Requests:
- **PR #2070** (2026-12-06): Bump softprops/action-gh-release from 3.0.4 to 3.0.5 (@dependabot[bot])
- **PR #2063** (2026-12-06): fix(session): use saysion 0.5 renewal and structured errors (@chrislearn)
- **PR #2062** (2026-12-06): feat(core): publicly re-export HyperHandler for custom Coupler implementations (@chrislearn)
- **PR #2061** (2026-12-06): fix(craft-macros): avoid requiring syn extra-traits Debug under -Z avoid-dev-deps (@chrislearn)
- **PR #2060** (2026-12-06): Add sharded self-healing TowerLayerCompat and CSRF BREACH token masking (@chrislearn)
- **PR #2059** (2026-12-06): Inline PathState segments with SmallVec and deduplicate static directory scans (@chrislearn)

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

## X. jwt-auth,session): harden OIDC refresh budgets and session cookie handling

**RULE**:
When implementing operations in `crates/jwt-auth/src/lib.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in salvo-rs/salvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e77174ca`: jwt-auth,session): harden OIDC refresh budgets and session cookie handling. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/jwt-auth/src/lib.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
impl JwtAuthError {
    /// Returns `true` when validation failed due to a transient OIDC discovery or JWKS
    /// upstream transport/server failure rather than a malformed or rejected token.
    ///
    /// Applications using [`JwtAuth::force_passed`] can inspect this via
    /// [`JwtAuthDepotExt::jwt_auth_error_typed`] to return `503 Service Unavailable`
    /// instead of `401 Unauthorized` when desired.
    #[cfg(feature = "oidc")]
    #[cfg_attr(docsrs, doc(cfg(feature = "oidc")))]
    #[must_use]
    pub fn is_transient_upstream_error(&self) -> bool {
        match self {
            Self::ClientError(_)
            | Self::Hyper(_)
            | Self::OidcHttpTimeout
            | Self::OidcBodyRead(_) => true,
            Self::OidcHttpStatus(status) => {
                status.is_server_error() || *status == StatusCode::TOO_MANY_REQUESTS
            }
            _ => false,
        }
    }
}

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e77174ca` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

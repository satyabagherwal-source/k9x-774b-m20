# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: salvo-rs-salvo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T14:11:56.877Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T14:11:56.877Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from salvo-rs-salvo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/salvo-rs-salvo-learnings.md`  
> **Source**: github ([https://github.com/salvo-rs/salvo](https://github.com/salvo-rs/salvo))  
> **Source Version**: `89a3068a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T14:10:07.571Z  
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
> **Harvest Timestamp**: 2026-12-05T14:10:07.432Z  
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
use crate::service::HyperHandler;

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

    //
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

### Incident Patch 1: `964dcb46` (2026-12-05)
**Commit Message**: Bound blocking compression tasks, skip default SSE, and fix default levels (#2039)

**File**: `crates/compression/Cargo.toml` (modified, +1/-1)
```diff
@@ -34,7 +34,7 @@ futures-util = { workspace = true }
 indexmap = { workspace = true }
 salvo_core = { workspace = true }
 smallvec = { workspace = true }
-tokio = { workspace = true }
+tokio = { workspace = true, features = ["sync"] }
 tokio-util = { workspace = true, features = ["io"] }
 tracing = { workspace = true }
 zstd = { workspace = true, optional = true, features = ["default"] }
```

**File**: `crates/compression/src/encoder.rs` (modified, +27/-4)
```diff
@@ -46,7 +46,8 @@ impl CompressionLevel {
     #[cfg(feature = "brotli")]
     fn into_brotli(self) -> BrotliEncoder<Writer> {
         let quality = match self {
-            Self::Fastest | Self::Default => 0,
+            Self::Fastest => 0,
+            Self::Default => 4,
             Self::Minsize => 11,
             Self::Precise(quality) => quality.min(11),
         };
@@ -61,7 +62,8 @@ impl CompressionLevel {
     #[cfg(feature = "deflate")]
     fn into_deflate(self) -> ZlibEncoder<Writer> {
         let compression = match self {
-            Self::Fastest | Self::Default => flate2::Compression::fast(),
+            Self::Fastest => flate2::Compression::fast(),
+            Self::Default => flate2::Compression::default(),
             Self::Minsize => flate2::Compression::best(),
             Self::Precise(quality) => flate2::Compression::new(quality.min(10)),
         };
@@ -71,7 +73,8 @@ impl CompressionLevel {
     #[cfg(feature = "gzip")]
     fn into_gzip(self) -> GzEncoder<Writer> {
         let compression = match self {
-            Self::Fastest | Self::Default => flate2::Compression::fast(),
+            Self::Fastest => flate2::Compression::fast(),
+            Self::Default => flate2::Compression::default(),
             Self::Minsize => flate2::Compression::best(),
             Self::Precise(quality) => flate2::Compression::new(quality.min(10)),
         };
@@ -81,7 +84,8 @@ impl CompressionLevel {
     #[cfg(feature = "zstd")]
     fn into_zstd(self) -> ZstdEncoder<'static, Writer> {
         let quality = match self {
-            Self::Fastest | Self::Default => 1,
+            Self::Fastest => 1,
+            Self::Default => 3,
             Self::Minsize => 21,
             Self::Precise(quality) => quality.min(21) as i32,
         };
@@ -262,4 +266,23 @@ mod tests {
         decoder.read_to_string(&mut decompressed).unwrap();
         assert_eq!(decompressed, "hello");
     }
+
+    #[cfg(feature = "brotli")]
+    #[test]
+    fn default_level_compresses_better_than_fastest_uncompressed_mode() {
+        let sample: Vec<u8> = "salvo web framework compression benchmark payload "
+            .bytes()
+            .cycle()
+            .take(16 * 1024)
+            .collect();
+        let mut fastest = Encoder::new(CompressionAlgo::Brotli, CompressionLevel::Fastest);
+        fastest.write(&sample).unwrap();
+        let fastest_out = fastest.finish().unwrap();
+
+        let mut default = Encoder::new(CompressionAlgo::Brotli, CompressionLevel::Default);
+        default.write(&sample).unwrap();
+        let default_out = default.finish().unwrap();
+
+        assert!(default_out.len() < fastest_out.len());
+    }
 }
```

**File**: `crates/compression/src/lib.rs` (modified, +35/-1)
```diff
@@ -398,9 +398,14 @@ impl Compression {
                 return None;
             }
             if let Ok(content_type) = content_type.parse::<Mime>() {
+                // Exclude `text/event-stream` from `text/*` wildcards so Server-Sent
+                // Events are not buffered by codecs unless explicitly configured.
                 if !self.content_types.iter().any(|citem| {
                     citem.type_() == content_type.type_()
-                        && (citem.subtype() == "*" || citem.subtype() == content_type.subtype())
+                        && ((citem.subtype() == "*"
+                            && !(content_type.type_() == mime::TEXT
+                                && content_type.subtype() == mime::EVENT_STREAM))
+                            || citem.subtype() == content_type.subtype())
                 }) {
                     return None;
                 }
@@ -2029,4 +2034,33 @@ mod tests {
             assert_eq!(comp_handler.content_types.len(), 1);
         }
     }
+
+    #[cfg(feature = "gzip")]
+    #[tokio::test]
+    async fn sse_event_stream_is_excluded_by_default_wildcard_unless_explicitly_enabled() {
+        #[handler]
+        async fn sse_endpoint(res: &mut Response) {
+            res.headers_mut()
+                .insert(CONTENT_TYPE, HeaderValue::from_static("text/event-stream"));
+            res.body(ResBody::Once(bytes::Bytes::from(
+                "data: ping\n\n".repeat(200),
+            )));
+        }
+
+        let default_router = Router::with_hoop(Compression::new()).get(sse_endpoint);
+        let res = TestClient::get("http://127.0.0.1:5801/")
+            .add_header(ACCEPT_ENCODING, "gzip", true)
+            .send(default_router)
+            .await;
+        assert!(res.headers().get(CONTENT_ENCODING).is_none());
+
+        let opt_in_router =
+            Router::with_hoop(Compression::new().content_types(&[mime::TEXT_EVENT_STREAM]))
+                .get(sse_endpoint);
+        let res = TestClient::get("http://127.0.0.1:5801/")
+            .add_header(ACCEPT_ENCODING, "gzip", true)
+            .send(opt_in_router)
+            .await;
+        assert_eq!(res.headers()[CONTENT_ENCODING], "gzip");
+    }
 }
```

**File**: `crates/compression/src/stream.rs` (modified, +142/-36)
```diff
@@ -1,13 +1,16 @@
 //! Compress the body of a response.
 use std::collections::VecDeque;
+use std::future::Future;
 use std::io::{Error as IoError, Result as IoResult};
 use std::pin::Pin;
+use std::sync::{Arc, OnceLock};
 use std::task::{Context, Poll, ready};
 
 use bytes::Bytes;
 use futures_util::stream::{BoxStream, Stream};
 use salvo_core::BoxedError;
 use salvo_core::http::body::{Body, BytesFrame, HyperBody, ResBody};
+use tokio::sync::Semaphore;
 use tokio::task::{JoinHandle, spawn_blocking};
 
 use super::{CompressionAlgo, CompressionLevel, Encoder};
@@ -17,39 +20,96 @@ use super::{CompressionAlgo, CompressionLevel, Encoder};
 const MAX_CHUNK_SIZE_ENCODE_IN_PLACE: usize = 16 * 1024;
 
 type Encoded = (Option<Encoder>, Bytes);
+type EncodingFuture = Pin<Box<dyn Future<Output = IoResult<Encoded>> + Send>>;
+
+struct AbortOnDrop<T>(JoinHandle<T>);
+
+impl<T> Drop for AbortOnDrop<T> {
+    fn drop(&mut self) {
+        // Dropping a JoinHandle alone detaches its task. Abort queued work
+        // when the response is no longer needed; a blocking task that has
+        // already started keeps its semaphore permit until it finishes.
+        self.0.abort();
+    }
+}
+
+fn default_blocking_capacity() -> Arc<Semaphore> {
+    static CAPACITY: OnceLock<Arc<Semaphore>> = OnceLock::new();
+    CAPACITY
+        .get_or_init(|| {
+            let permits = std::thread::available_parallelism()
+                .map_or(2, |n| n.get().saturating_mul(2).clamp(2, 64));
+            Arc::new(Semaphore::new(permits))
+        })
+        .clone()
+}
+
+fn spawn_bounded_encoding(
+    capacity: Arc<Semaphore>,
+    work: impl FnOnce() -> IoResult<Encoded> + Send + 'static,
+) -> EncodingFuture {
+    if let Ok(permit) = capacity.clone().try_acquire_owned() {
+        let mut task = AbortOnDrop(spawn_blocking(move || {
+            let _permit = permit;
+            work()
+        }));
+        return Box::pin(async move {
+            (&mut task.0)
+                .await
+                .map_err(|e| IoError::other(format!("blocking compression task failed: {e}")))?
+        });
+    }
+    Box::pin(async move {
+        let permit = capacity
+            .acquire_owned()
+            .await
+            .map_err(|e| IoError::other(format!("compression semaphore closed: {e}")))?;
+        let mut task = AbortOnDrop(spawn_blocking(move || {
+            let _permit = permit;
+            work()
+        }));
+        (&mut task.0)
+            .await
+            .map_err(|e| IoError::other(format!("blocking compression task failed: {e}")))?
+    })
+}
 
 pub(super) struct EncodeStream<B> {
     encoder: Option<Encoder>,
     body: B,
     eof: bool,
-    offload: bool,
+    always_offload: bool,
+    offload_finish: bool,
+    capacity: Arc<Semaphore>,
     trailers: Option<BytesFrame>,
     pending_frame: Option<BytesFrame>,
     input_finished: bool,
-    encoding: Option<JoinHandle<IoResult<Encoded>>>,
-}
-
-impl<B> Drop for EncodeStream<B> {
-    fn drop(&mut self) {
-        if let Some(encoding) = &self.encoding {
-            // Dropping a JoinHandle alone detaches its task. Abort queued work
-            // when the response is no longer needed; a blocking task that has
-            // already started must still finish on its worker thread.
-            encoding.abort();
-        }
-    }
+    encoding: Option<EncodingFuture>,
 }
 
 impl<B> EncodeStream<B> {
     #[allow(unused_variables)]
     pub(super) fn new(algo: CompressionAlgo, level: CompressionLevel, body: B) -> Self {
+        Self::with_capacity(algo, level, body, default_blocking_capacity())
+    }
+
+    #[allow(unreachable_code, unused_variables)]
+    pub(super) fn with_capacity(
+        algo: CompressionAlgo,
+        level: CompressionLevel,
+        body: B,
+        capacity: Arc<Semaphore>,
+    ) -> Self {
+        let always_offload = matches!(
+            level,
+            CompressionLevel::Minsize | CompressionLevel::Precise(_)
+        );
         Self {
             body,
             eof: false,
-            offload: matches!(
-                level,
-                CompressionLevel::Minsize | CompressionLevel::Precise(_)
-            ),
+            always_offload,
+            offload_finish: always_offload,
+            capacity,
             trailers: None,
             pending_frame: None,
             input_finished: false,
@@ -62,9 +122,10 @@ impl<B> EncodeStream<B> {
         let Some(mut encoder) = self.encoder.take() else {
             return Err(IoError::other("compression encoder is unavailable"));
         };
-        self.offload |= chunk.len() >= MAX_CHUNK_SIZE_ENCODE_IN_PLACE;
-        if self.offload {
-            self.encoding = Some(spawn_blocking(move || {
+        let offload_chunk = self.always_offload || chunk.len() >= MAX_CHUNK_SIZE_ENCODE_IN_PLACE;
+        self.offload_finish |= offload_chunk;
+        if offload_chunk {
+            self.encoding = Some(spawn_bounded_encoding(self.capacity.clone
```

---

### Incident Patch 2: `5be12b84` (2026-12-05)
**Commit Message**: Omit Connection header on H2/H3 timeouts and discard partial cookies (#2034)

**File**: `crates/core/src/routing/flow_ctrl.rs` (modified, +7/-0)
```diff
@@ -141,6 +141,13 @@ impl FlowCtrl {
     pub fn conn(&self) -> &ConnCtrl {
         &self.conn
     }
+    /// Returns whether this flow is executing [`Catcher`](crate::catcher::Catcher)
+    /// error handlers.
+    #[inline]
+    #[must_use]
+    pub fn is_catching(&self) -> bool {
+        self.catching.unwrap_or_default()
+    }
     /// Returns whether there is another handler in the chain.
     #[inline]
     #[must_use]
```

**File**: `crates/extra/src/catch_panic.rs` (modified, +94/-0)
```diff
@@ -26,6 +26,7 @@ use std::panic::AssertUnwindSafe;
 
 use futures_util::FutureExt;
 
+use salvo_core::http::header::{LOCATION, SET_COOKIE};
 use salvo_core::http::{Request, Response, StatusError};
 use salvo_core::{Depot, FlowCtrl, Handler, async_trait};
 
@@ -63,7 +64,20 @@ impl Handler for CatchPanic {
             // if the app renders `StatusError::cause`, that would leak internal
             // details (and possibly request data) to clients.
             tracing::error!(error = ?e, "panic occurred");
+            let version = res.version();
+            let mut headers = std::mem::take(res.headers_mut());
+            headers.remove(SET_COOKIE);
+            headers.remove(LOCATION);
+            let extensions = std::mem::take(&mut res.extensions);
+            *res = Response::new();
+            *res.version_mut() = version;
+            res.set_headers(headers);
+            res.extensions = extensions;
             res.render(StatusError::internal_server_error().brief("panic occurred on server"));
+            if ctrl.is_catching() {
+                salvo_core::catcher::write_error_default(req, res, None);
+            }
+            ctrl.skip_rest();
         }
     }
 }
@@ -104,6 +118,86 @@ mod tests {
         );
     }
 
+    #[tokio::test]
+    async fn panic_discards_uncommitted_cookies_location_and_skips_remaining_catcher_hoops() {
+        use std::sync::Arc;
+        use std::sync::atomic::{AtomicUsize, Ordering};
+
+        use salvo_core::catcher::Catcher;
+
+        #[handler]
+        async fn panicking_login(res: &mut Response) {
+            res.add_header("x-trace-id", "keep-me", true).unwrap();
+            res.add_header("set-cookie", "raw=uncommitted", false)
+                .unwrap();
+            res.add_header("location", "/dashboard", true).unwrap();
+            panic!("aborted after staging session cookie");
+        }
+
+        let service = Service::new(Router::new().hoop(CatchPanic::new()).get(panicking_login));
+        let response = service
+            .handle(TestClient::get("http://localhost/").build())
+            .await
+            .into_hyper();
+        assert_eq!(response.status(), StatusCode::INTERNAL_SERVER_ERROR);
+        assert_eq!(response.headers()["x-trace-id"], "keep-me");
+        assert!(response.headers().get("set-cookie").is_none());
+        assert!(response.headers().get("location").is_none());
+
+        let trailing = Arc::new(AtomicUsize::new(0));
+        struct TrailingCatcher(Arc<AtomicUsize>);
+        #[async_trait]
+        impl Handler for TrailingCatcher {
+            async fn handle(
+                &self,
+                _req: &mut Request,
+                _depot: &mut Depot,
+                _res: &mut Response,
+                _ctrl: &mut FlowCtrl,
+            ) {
+                self.0.fetch_add(1, Ordering::SeqCst);
+            }
+        }
+        #[handler]
+        async fn panic_in_catcher() {
+            panic!("catcher panic");
+        }
+
+        let service = Service::new(Router::new()).catcher(
+            Catcher::default()
+                .hoop(CatchPanic::new())
+                .hoop(panic_in_catcher)
+                .hoop(TrailingCatcher(trailing.clone())),
+        );
+        let mut res = TestClient::get("http://localhost/missing")
+            .add_header("accept", "text/plain", true)
+            .send(&service)
+            .await;
+        assert_eq!(res.status_code, Some(StatusCode::INTERNAL_SERVER_ERROR));
+        assert!(res.headers().get("content-type").is_some());
+        let body = res.take_string().await.unwrap();
+        assert!(body.contains("500"));
+        assert!(body.contains("panic occurred on server"));
+        assert_eq!(trailing.load(Ordering::SeqCst), 0);
+
+        let hyper_res = service
+            .handle(
+                TestClient::get("http://localhost/missing")
+                    .add_header("accept", "text/plain", true)
+                    .build(),
+            )
+            .await
+            .into_hyper();
+        assert_eq!(hyper_res.status(), StatusCode::INTERNAL_SERVER_ERROR);
+        let wire_bytes = http_body_util::BodyExt::collect(hyper_res.into_body())
+            .await
+            .unwrap()
+            .to_bytes();
+        let wire_text = std::str::from_utf8(&wire_bytes).unwrap();
+        assert!(wire_text.contains("panic occurred on server"));
+        assert_eq!(trailing.load(Ordering::SeqCst), 0);
+    }
+
     #[tokio::test]
     #[traced_test]
     async fn test_catch_panic() {
```

**File**: `crates/extra/src/timeout.rs` (modified, +47/-2)
```diff
@@ -70,8 +70,9 @@
 use std::fmt::{self, Debug, Formatter};
 use std::time::Duration;
 
+use salvo_core::http::header::{LOCATION, SET_COOKIE};
 use salvo_core::http::headers::{Connection, HeaderMapExt};
-use salvo_core::http::{Request, Response, StatusError};
+use salvo_core::http::{Request, Response, StatusError, Version};
 use salvo_core::{Depot, FlowCtrl, Handler, async_trait};
 
 /// Deadline for downstream handler processing, ending before response-body transmission.
@@ -131,7 +132,18 @@ impl Handler for Timeout {
         tokio::select! {
             _ = ctrl.call_next(req, depot, res) => {},
             _ = tokio::time::sleep(self.value) => {
-                res.headers_mut().typed_insert(Connection::close());
+                let version = res.version();
+                let mut headers = std::mem::take(res.headers_mut());
+                headers.remove(SET_COOKIE);
+                headers.remove(LOCATION);
+                let extensions = std::mem::take(&mut res.extensions);
+                *res = Response::new();
+                *res.version_mut() = version;
+                res.set_headers(headers);
+                res.extensions = extensions;
+                if req.version() <= Version::HTTP_11 {
+                    res.headers_mut().typed_insert(Connection::close());
+                }
                 res.render((self.error)());
                 ctrl.skip_rest();
             }
@@ -166,9 +178,42 @@ mod tests {
         assert!(response.headers().get("content-encoding").is_none());
         assert!(response.headers().get("content-length").is_none());
         assert!(response.headers().get("etag").is_none());
+        assert_eq!(response.headers().get("connection").unwrap(), "close");
         assert!(response.take_string().await.unwrap().contains("timed out"));
     }
 
+    #[tokio::test]
+    async fn timeout_omits_connection_header_on_h2_and_h3_and_discards_partial_cookies() {
+        #[handler]
+        async fn slow_mutating(res: &mut Response) {
+            res.add_header("x-request-id", "preserved", true).unwrap();
+            res.add_header("set-cookie", "raw=partial", false).unwrap();
+            res.add_header("location", "/partial-redirect", true)
+                .unwrap();
+            std::future::pending::<()>().await;
+        }
+
+        let service = Service::new(
+            Router::new()
+                .hoop(Timeout::new(Duration::from_millis(10)))
+                .get(slow_mutating),
+        );
+
+        for version in [Version::HTTP_2, Version::HTTP_3] {
+            let mut req = TestClient::get("https://localhost/").build();
+            *req.version_mut() = version;
+            let response = service.handle(req).await.into_hyper();
+            assert_eq!(response.status(), StatusCode::SERVICE_UNAVAILABLE);
+            assert!(
+                response.headers().get("connection").is_none(),
+                "{version:?} must not carry a connection-specific header"
+            );
+            assert_eq!(response.headers()["x-request-id"], "preserved");
+            assert!(response.headers().get("set-cookie").is_none());
+            assert!(response.headers().get("location").is_none());
+        }
+    }
+
     #[tokio::test]
     async fn test_timeout_handler() {
         #[handler]
```

---

### Incident Patch 3: `89a3068a` (2026-12-05)
**Commit Message**: fix(tls,acme): honor custom rustls provider, omit unsupported native-tls h2, and harden acme renewal (#2043)

**File**: `crates/acme/src/listener.rs` (modified, +99/-9)
```diff
@@ -101,11 +101,19 @@ impl ResolvesServerCert for ManagedResolver {
 }
 
 impl AcmeMaintenance {
-    fn start(&self, before_expired: Duration, check_duration: Duration) {
+    fn start(
+        &self,
+        domains: Vec<String>,
+        has_missing_initial: bool,
+        before_expired: Duration,
+        check_duration: Duration,
+    ) {
         let mut tasks = self.tasks.lock().unwrap_or_else(|e| e.into_inner());
         tasks.push(certon::start_maintenance(&self.manager));
         tasks.push(tokio::spawn(maintain_absolute_window(
             Arc::downgrade(&self.manager),
+            domains,
+            has_missing_initial,
             before_expired,
             check_duration,
         )));
@@ -126,6 +134,8 @@ fn within_renewal_window(cert: &certon::Certificate, before_expired: Duration) -
 
 async fn maintain_absolute_window(
     manager: Weak<certon::CertManager>,
+    domains: Vec<String>,
+    mut retry_missing_soon: bool,
     before_expired: Duration,
     check_duration: Duration,
 ) {
@@ -138,13 +148,55 @@ async fn maintain_absolute_window(
     } else {
         check_duration
     };
-    let mut interval = tokio::time::interval(check_duration);
-    interval.set_missed_tick_behavior(tokio::time::MissedTickBehavior::Delay);
+    let mut missing_backoff = Duration::from_secs(5).min(check_duration);
     loop {
-        interval.tick().await;
+        let sleep_for = if retry_missing_soon {
+            missing_backoff
+        } else {
+            check_duration
+        };
+        tokio::time::sleep(sleep_for).await;
         let Some(manager) = manager.upgrade() else {
             return;
         };
+
+        let managed = manager.cache.get_managed_certificates().await;
+        let missing_domains: Vec<String> = domains
+            .iter()
+            .filter(|domain| {
+                !managed.iter().any(|cert| {
+                    cert.names
+                        .iter()
+                        .any(|name| name.eq_ignore_ascii_case(domain))
+                })
+            })
+            .cloned()
+            .collect();
+        if !missing_domains.is_empty() {
+            if let Err(error) = manager.manage(&missing_domains).await {
+                tracing::warn!(
+                    domains = ?missing_domains,
+                    error = ?error,
+                    "retrying initial ACME certificate issuance failed"
+                );
+            }
+            let mut still_missing = false;
+            for domain in &missing_domains {
+                if let Err(error) = manager.cache_certificate(domain).await {
+                    still_missing = true;
+                    tracing::debug!(domain, error = ?error, "certificate still unavailable after retry");
+                }
+            }
+            retry_missing_soon = still_missing;
+            missing_backoff = if still_missing {
+                missing_backoff.saturating_mul(2).min(check_duration)
+            } else {
+                Duration::from_secs(5).min(check_duration)
+            };
+        } else {
+            retry_missing_soon = false;
+        }
+
         // The absolute renewal window supplements upstream ARI and
         // emergency/revocation maintenance without retaining this owner.
         for cert in manager.cache.get_managed_certificates().await {
@@ -174,11 +226,17 @@ async fn renew_in_absolute_window(
         &format!("salvo_absolute_renewal:{domain}"),
     )
     .await?;
-    let cert = manager.cache_certificate(domain).await?;
-    if within_renewal_window(&cert, before_expired) {
-        manager.renew(domain, true).await?;
+    let outcome: certon::Result<()> = async {
+        let cert = manager.cache_certificate(domain).await?;
+        if within_renewal_window(&cert, before_expired) {
+            manager.renew(domain, true).await?;
+        }
+        Ok(())
     }
-    lock.release().await
+    .await;
+    let release_outcome = lock.release().await;
+    outcome?;
+    release_outcome
 }
 
 /// Returns the [`CryptoProvider`] used to build the ACME `ServerConfig`.
@@ -697,13 +755,20 @@ where
         }
         // Certon's obtain path persists new certificates, but unlike its load
         // path does not put them in the resolver's cache.
+        let mut has_missing_initial = false;
         for domain in &acme_config.domains {
             if let Err(error) = certon_manager.cache_certificate(domain).await {
+                has_missing_initial = true;
                 tracing::warn!(domain, error = ?error, "certificate unavailable after initial management");
             }
         }
 
-        maintenance.start(acme_config.before_expired, check_duration);
+        maintenance.start(
+            acme_config.domains.clone(),
+            has_missing_initial,
+            acme_config.before_expired,
+            check_duration,
+        );
 
         let acceptor = AcmeAcceptor::new(acme_config, server_config, inner, tls_acceptor);
        
```

**File**: `crates/core/src/conn/native_tls/listener.rs` (modified, +9/-5)
```diff
@@ -155,16 +155,20 @@ where
             .holdings()
             .iter()
             .map(|h| {
+                // `native-tls` 0.2 does not expose server-side ALPN configuration on
+                // `TlsAcceptorBuilder`, so `NativeTlsAcceptor` cannot negotiate `h2`
+                // and only serves HTTP/1.1.
                 #[allow(unused_mut)]
-                let mut versions = h.http_versions.clone();
+                let mut versions = h
+                    .http_versions
+                    .iter()
+                    .copied()
+                    .filter(|v| *v != crate::http::Version::HTTP_2)
+                    .collect::<Vec<_>>();
                 #[cfg(feature = "http1")]
                 if !versions.contains(&crate::http::Version::HTTP_11) {
                     versions.push(crate::http::Version::HTTP_11);
                 }
-                #[cfg(feature = "http2")]
-                if !versions.contains(&crate::http::Version::HTTP_2) {
-                    versions.push(crate::http::Version::HTTP_2);
-                }
                 Holding {
                     local_addr: h.local_addr.clone(),
                     http_versions: versions,
```

**File**: `crates/core/src/conn/rustls/config.rs` (modified, +41/-12)
```diff
@@ -8,10 +8,7 @@ use std::sync::Arc;
 
 use futures_util::stream::{Once, Stream, once};
 use tokio_rustls::rustls::SupportedProtocolVersion;
-#[cfg(any(feature = "aws-lc-rs", not(feature = "ring")))]
-use tokio_rustls::rustls::crypto::aws_lc_rs::sign::any_supported_type;
-#[cfg(all(not(feature = "aws-lc-rs"), feature = "ring"))]
-use tokio_rustls::rustls::crypto::ring::sign::any_supported_type;
+use tokio_rustls::rustls::crypto::CryptoProvider;
 use tokio_rustls::rustls::pki_types::pem::PemObject;
 use tokio_rustls::rustls::pki_types::{CertificateDer, PrivateKeyDer};
 use tokio_rustls::rustls::server::{ClientHello, ResolvesServerCert, WebPkiClientVerifier};
@@ -56,7 +53,9 @@ impl Keycert {
     #[inline]
     pub fn key_from_path(mut self, path: impl AsRef<Path>) -> IoResult<Self> {
         let mut file = File::open(path.as_ref())?;
-        file.read_to_end(&mut self.key)?;
+        let mut key = Vec::new();
+        file.read_to_end(&mut key)?;
+        self.key = key;
         Ok(self)
     }
 
@@ -72,7 +71,9 @@ impl Keycert {
     #[inline]
     pub fn cert_from_path(mut self, path: impl AsRef<Path>) -> IoResult<Self> {
         let mut file = File::open(path)?;
-        file.read_to_end(&mut self.cert)?;
+        let mut cert = Vec::new();
+        file.read_to_end(&mut cert)?;
+        self.cert = cert;
         Ok(self)
     }
 
@@ -91,7 +92,7 @@ impl Keycert {
         &self.ocsp_resp
     }
 
-    fn build_certified_key(&self) -> IoResult<CertifiedKey> {
+    fn build_certified_key(&self, provider: &CryptoProvider) -> IoResult<CertifiedKey> {
         let cert = CertificateDer::pem_slice_iter(&self.cert)
             .collect::<Result<Vec<_>, _>>()
             .map_err(|e| IoError::other(format!("failed to parse certificate pem: {e}")))?;
@@ -103,7 +104,10 @@ impl Keycert {
         let key = PrivateKeyDer::from_pem_slice(&self.key)
             .map_err(|e| IoError::other(format!("failed to parse private key pem: {e}")))?;
 
-        let key = any_supported_type(&key).map_err(|_| IoError::other("invalid private key"))?;
+        let key = provider
+            .key_provider
+            .load_private_key(key)
+            .map_err(|e| IoError::other(format!("invalid private key: {e}")))?;
 
         Ok(CertifiedKey {
             cert,
@@ -267,29 +271,30 @@ impl RustlsConfig {
 
     /// ServerConfig
     pub(crate) fn build_server_config(mut self) -> IoResult<ServerConfig> {
+        let provider = default_crypto_provider();
         let fallback = self
             .fallback
             .as_mut()
-            .map(|fallback| fallback.build_certified_key())
+            .map(|fallback| fallback.build_certified_key(&provider))
             .transpose()?
             .map(Arc::new);
         let mut literal_certified_keys = HashMap::new();
         let mut wildcard_certified_keys = HashMap::new();
         for (name, keycert) in &mut self.keycerts {
-            let certified_key = Arc::new(keycert.build_certified_key()?);
+            let certified_key = Arc::new(keycert.build_certified_key(&provider)?);
             for domain in name {
                 if domain.starts_with("*.") {
                     wildcard_certified_keys.insert(
                         domain.trim_start_matches("*.").to_ascii_lowercase(),
                         certified_key.clone(),
                     );
                 } else {
-                    literal_certified_keys.insert(domain.to_ascii_lowercase(), certified_key.clone());
+                    literal_certified_keys
+                        .insert(domain.to_ascii_lowercase(), certified_key.clone());
                 }
             }
         }
 
-        let provider = default_crypto_provider();
         let client_auth = match &self.client_auth {
             TlsClientAuth::Off => WebPkiClientVerifier::no_client_auth(),
             TlsClientAuth::Optional(trust_anchor) => {
@@ -401,3 +406,27 @@ where
         self
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn key_and_cert_from_path_replace_previous_bytes() {
+        let dir = tempfile::tempdir().unwrap();
+        let key_path = dir.path().join("key.pem");
+        let cert_path = dir.path().join("cert.pem");
+        std::fs::write(&key_path, b"new-key").unwrap();
+        std::fs::write(&cert_path, b"new-cert").unwrap();
+
+        let kc = Keycert::new()
+            .key(b"stale-key".to_vec())
+            .cert(b"stale-cert".to_vec())
+            .key_from_path(&key_path)
+            .unwrap()
+            .cert_from_path(&cert_path)
+            .unwrap();
+        assert_eq!(kc.key, b"new-key");
+        assert_eq!(kc.cert, b"new-cert");
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #2045** (2026-12-05): feat(core,ci): add Request::normalized_path, unblind path_filter fuzzing, and run format on PRs (@chrislearn)
- **PR #2043** (2026-12-05): fix(tls,acme): honor custom rustls provider, omit unsupported native-tls h2, and harden acme renewal (@chrislearn)
- **PR #2042** (2026-12-05): Harden embedded SVG disposition, bound MokaStore builder, and keep flash across 3xx (@chrislearn)
- **PR #2041** (2026-12-05): Short-circuit CORS preflights, omit disallowed grants, and vary on PNA (@chrislearn)
- **PR #2039** (2026-12-05): Bound blocking compression tasks, skip default SSE, and fix default levels (@chrislearn)
- **PR #2037** (2026-12-05): Drop salvo_core from salvo-oapi-macros and remove unused Swagger UI bundles (@chrislearn)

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

## X. Bound blocking compression tasks, skip default SSE, and fix default levels

**RULE**:
When implementing operations in `crates/compression/Cargo.toml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in salvo-rs/salvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `964dcb46`: Bound blocking compression tasks, skip default SSE, and fix default levels. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/compression/Cargo.toml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
tokio = { workspace = true, features = ["sync"] }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
tokio = { workspace = true }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `964dcb46` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

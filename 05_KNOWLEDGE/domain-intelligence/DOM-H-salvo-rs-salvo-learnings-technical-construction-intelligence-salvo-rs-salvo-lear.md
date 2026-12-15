# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: salvo-rs-salvo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T09:32:10.123Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T09:32:10.123Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from salvo-rs-salvo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/salvo-rs-salvo-learnings.md`  
> **Source**: github ([https://github.com/salvo-rs/salvo](https://github.com/salvo-rs/salvo))  
> **Source Version**: `8cf28dcb`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T09:31:51.557Z  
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
> **Harvest Timestamp**: 2026-12-15T09:31:47.310Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `salvo-rs/salvo`
- **Description**: A powerful web framework built with a simplified design.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4484 stars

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
use salvo_core::{Request, Router, handler};

#[handler]
async fn goal() -> &'static str {
    "ok"
}

fn bench_detect(c: &mut Criterion, name: &str, router: &Router, url: &str) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    let mut req = Request::default();
    *req.uri_mut() = url.parse().expect("valid benchmark uri");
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
use salvo_core::http::Method;
use salvo_core::prelude::*;

#[handler]
async fn hello() -> &'static str {
    "hello"
}

#[handler]
async fn noop_hoop() {}

fn build_request(method: Method, url: &str) -> Request {
    let mut req = Request::default();
    *req.method_mut() = method;
    *req.uri_mut() = url.parse().expect("valid benchmark uri");
    req
}

fn bench_dispatch(c: &mut Criterion, name: &str, service: &Service, url: &str) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    c.bench_function(name, |b| {
        b.iter(|| {
            let res = rt.block_on(service.handle(build_request(Method::GET, url)));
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
                        let res = rt.block_on(service.handle(build_request(Method::DELETE, &url)));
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

### Incident Patch 1: `4f130760` (2026-12-14)
**Commit Message**: fix(core): harden HTTP/3 graceful shutdown, ConnectionGuard notify, and HttpRange parsing (#2094)

* fix(core): harden HTTP/3 graceful shutdown, ConnectionGuard notify, and HttpRange parsing

* test(fuzz): assert u64 size bounds in http_range property

* Release HTTP/3 handlers on transport failure and disconnect during drain

**File**: `crates/core/src/conn/quinn/builder.rs` (modified, +23/-3)
```diff
@@ -144,8 +144,8 @@ impl Builder {
             .map_err(|e| IoError::other(format!("invalid connection: {e}")))?;
 
         // Own every request task for the connection's entire lifetime. Dropping
-        // this future (including a server force-stop) or leaving the accept loop
-        // aborts pending handlers instead of detaching them from the connection.
+        // this future (including a server force-stop) or aborting the connection
+        // cancels pending handlers instead of detaching them from the connection.
         let mut requests = JoinSet::new();
         // Resolving a request waits for its HEADERS frame. Keep those futures
         // owned by the connection. HTTP-only peers resolve them independently;
@@ -154,6 +154,10 @@ impl Builder {
         let mut resolving = FuturesUnordered::new();
         let mut shutting_down = false;
         loop {
+            if shutting_down && resolving.is_empty() && requests.is_empty() {
+                raw_conn.close(0u32.into(), b"graceful shutdown");
+                break;
+            }
             let waiting_headers = !resolving.is_empty();
             let resolved = tokio::select! {
                 accepted = poll_fn(|cx| {
@@ -188,7 +192,7 @@ impl Builder {
                             if !error.is_h3_no_error() {
                                 tracing::error!("Connection errored with {}", error);
                             }
-                            break;
+                            return Ok(());
                         }
                     }
                     None
@@ -307,6 +311,22 @@ impl Builder {
                 }
             }
         }
+        // GOAWAY may end acceptance before handlers finish. A disconnected
+        // peer can no longer receive responses, so drop the JoinSet promptly.
+        while !requests.is_empty() {
+            tokio::select! {
+                _ = raw_conn.closed() => return Ok(()),
+                completed = requests.join_next() => {
+                    if let Some(Err(error)) = completed {
+                        tracing::error!(?error, "HTTP/3 request task failed");
+                    }
+                }
+                _ = conn_ctrl.aborted() => {
+                    raw_conn.close(0u32.into(), b"aborted by handler");
+                    return Ok(());
+                }
+            }
+        }
         Ok(())
     }
 }
```

**File**: `crates/core/src/http/range.rs` (modified, +74/-40)
```diff
@@ -17,13 +17,21 @@ pub struct HttpRange {
     pub length: u64,
 }
 
+/// Parse a non-empty sequence of ASCII digits (RFC 9110 §14.1.2 `1*DIGIT`),
+/// saturating to [`u64::MAX`] on integer overflow.
+fn parse_range_num(s: &str) -> Result<u64, ParseError> {
+    if s.is_empty() || !s.bytes().all(|b| b.is_ascii_digit()) {
+        return Err(ParseError::InvalidRange);
+    }
+    Ok(s.parse::<u64>().unwrap_or(u64::MAX))
+}
+
 impl HttpRange {
     /// Parses and normalizes the value of an HTTP byte `Range` header.
     ///
     /// `header` must use the case-insensitive `bytes` range unit, for example `bytes=0-9`.
-    /// `size` is the complete representation length. Values above
-    /// [`i64::MAX`] are treated as `i64::MAX`. Explicit end positions beyond
-    /// the effective size are clamped, and suffix ranges are converted to
+    /// `size` is the complete representation length. Explicit end positions beyond
+    /// the representation size are clamped, and suffix ranges are converted to
     /// absolute offsets.
     ///
     /// An empty header, or one containing only empty comma-separated members,
@@ -55,11 +63,6 @@ impl HttpRange {
             return Err(ParseError::InvalidRange);
         }
 
-        // Clamp to `i64::MAX`: the signed arithmetic below would otherwise wrap a
-        // `size` above `i64::MAX` into a negative value and corrupt every bound.
-        // Files larger than 8 EiB are not addressable here and do not occur in
-        // practice.
-        let size_sig = size.min(i64::MAX as u64) as i64;
         let mut no_overlap = false;
         let mut segment_count = 0usize;
         let mut non_empty_count = 0usize;
@@ -95,56 +98,52 @@ impl HttpRange {
             if start_str.is_empty() {
                 // If no start is specified, end specifies the
                 // range start relative to the end of the file.
-                let mut length: i64 = end_str.parse().map_err(|_| ParseError::InvalidRange)?;
+                let length = parse_range_num(end_str)?;
 
                 // A suffix length of zero (e.g. `bytes=-0`) selects no bytes
-                // and is unsatisfiable per RFC 7233; treat it like a range
+                // and is unsatisfiable per RFC 9110; treat it like a range
                 // that does not overlap the representation.
-                if length <= 0 || size_sig == 0 {
+                if length == 0 || size == 0 {
                     no_overlap = true;
                     continue;
                 }
 
-                if length > size_sig {
-                    length = size_sig;
-                }
+                let length = length.min(size);
+                let start = size.checked_sub(length).ok_or(ParseError::InvalidRange)?;
 
-                ranges.push(Self {
-                    start: (size_sig - length) as u64,
-                    length: length as u64,
-                });
+                ranges.push(Self { start, length });
             } else {
-                let start: i64 = start_str.parse().map_err(|_| ParseError::InvalidRange)?;
+                let start = parse_range_num(start_str)?;
+                let end = if end_str.is_empty() {
+                    None
+                } else {
+                    let end = parse_range_num(end_str)?;
+                    if start > end {
+                        return Err(ParseError::InvalidRange);
+                    }
+                    Some(end)
+                };
 
-                if start < 0 {
-                    return Err(ParseError::InvalidRange);
-                }
-                if start >= size_sig {
+                if start >= size {
                     no_overlap = true;
                     continue;
                 }
 
-                let length = if end_str.is_empty() {
-                    // If no end is specified, range extends to end of the file.
-                    size_sig - start
-                } else {
-                    let mut end: i64 = end_str.parse().map_err(|_| ParseError::InvalidRange)?;
-
-                    if start > end {
-                        return Err(ParseError::InvalidRange);
+                let length = match end {
+                    None => {
+                        // If no end is specified, range extends to end of the file.
+                        size.checked_sub(start).ok_or(ParseError::InvalidRange)?
                     }
-
-                    if end >= size_sig {
-                        end = size_sig - 1;
+                    Some(end) => {
+                        let last_byte = size.checked_sub(1).ok_or(ParseError::InvalidRange)?;
+                        let end = end.min(last_byte);
+                        end.checked_sub(start)
+                            .and_then(|diff| diff.checked_add(1))
+                            .ok_or(ParseError::InvalidRange)?
                     }
-
-                    end - start + 1
                 };
 
-                ranges.push(Self {
-       
```

**File**: `crates/core/src/server.rs` (modified, +3/-9)
```diff
@@ -50,25 +50,20 @@ fn reap_finished_connections(connections: &mut JoinSet<()>) {
 struct ConnectionGuard {
     alive: Arc<AtomicUsize>,
     notify: Arc<Notify>,
-    graceful_stop: CancellationToken,
 }
 
 #[cfg(feature = "server-handle")]
 impl ConnectionGuard {
-    fn new(alive: Arc<AtomicUsize>, notify: Arc<Notify>, graceful_stop: CancellationToken) -> Self {
+    fn new(alive: Arc<AtomicUsize>, notify: Arc<Notify>) -> Self {
         alive.fetch_add(1, Ordering::Release);
-        Self {
-            alive,
-            notify,
-            graceful_stop,
-        }
+        Self { alive, notify }
     }
 }
 
 #[cfg(feature = "server-handle")]
 impl Drop for ConnectionGuard {
     fn drop(&mut self) {
-        if self.alive.fetch_sub(1, Ordering::AcqRel) == 1 && self.graceful_stop.is_cancelled() {
+        if self.alive.fetch_sub(1, Ordering::AcqRel) == 1 {
             self.notify.notify_one();
         }
     }
@@ -478,7 +473,6 @@ impl<A: Acceptor + Send> Server<A> {
                                 let connection_guard = ConnectionGuard::new(
                                     alive_connections.clone(),
                                     notify.clone(),
-                                    graceful_stop_token.clone(),
                                 );
                                 let upgrade_scope = conn_ctrl.upgrade_scope();
                                 let service = service.clone();
```

**File**: `crates/core/tests/h3_request_lifecycle.rs` (modified, +17/-1)
```diff
@@ -60,6 +60,7 @@ impl Handler for Waiting {
 enum Stop {
     Forceful,
     Disconnect,
+    DisconnectDuringShutdown,
     GracefulTimeout,
     Graceful,
     HandlerAbort,
@@ -145,6 +146,16 @@ async fn requests_are_released(stop: Stop) {
     match stop {
         Stop::Forceful => handle.stop_forceful(),
         Stop::Disconnect => connection.close(0u32.into(), b"client disconnected"),
+        Stop::DisconnectDuringShutdown => {
+            handle.stop_graceful(None);
+            assert!(
+                timeout(Duration::from_millis(100), &mut server_task)
+                    .await
+                    .is_err()
+            );
+            assert!(dropped_rx.try_recv().is_err());
+            connection.close(0u32.into(), b"client disconnected during drain");
+        }
         Stop::GracefulTimeout => handle.stop_graceful(Some(Duration::from_millis(50))),
         Stop::HandlerAbort => release.notify_waiters(),
         Stop::Graceful => {
@@ -191,7 +202,7 @@ async fn requests_are_released(stop: Stop) {
     }
     if !matches!(
         stop,
-        Stop::Graceful | Stop::Forceful | Stop::GracefulTimeout
+        Stop::Graceful | Stop::DisconnectDuringShutdown | Stop::Forceful | Stop::GracefulTimeout
     ) {
         handle.stop_forceful();
     }
@@ -228,3 +239,8 @@ async fn graceful_stop_drains_h3_requests() {
 async fn handler_abort_releases_other_h3_requests() {
     requests_are_released(Stop::HandlerAbort).await;
 }
+
+#[tokio::test]
+async fn peer_disconnect_during_graceful_stop_releases_h3_requests() {
+    requests_are_released(Stop::DisconnectDuringShutdown).await;
+}
```

**File**: `fuzz/src/properties.rs` (modified, +2/-3)
```diff
@@ -376,16 +376,15 @@ pub fn http_range(data: &[u8]) {
         (1024u64, data)
     };
     let header = String::from_utf8_lossy(raw_header);
-    let effective_size = size.min(i64::MAX as u64);
     if let Ok(ranges) = HttpRange::parse(&header, size) {
         for range in &ranges {
             assert!(range.length > 0);
-            assert!(range.start < effective_size);
+            assert!(range.start < size);
             let end = range
                 .start
                 .checked_add(range.length)
                 .expect("normalized HttpRange start + length must not overflow");
-            assert!(end <= effective_size);
+            assert!(end <= size);
         }
         if !ranges.is_empty() && ranges.len() <= 64 {
             let formatted = ranges
```

---

### Incident Patch 2: `b21c7005` (2026-12-14)
**Commit Message**: chore(proxy): remove redundant #[must_use] on prefix_url_path_getter (#2097)

**File**: `crates/proxy/src/lib.rs` (modified, +0/-1)
```diff
@@ -279,7 +279,6 @@ fn strip_route_prefix<'a>(raw_path: &'a str, normalized_prefix: &str) -> Option<
 /// Returns `None` when the request path equals `prefix` or does not match `prefix` on a
 /// `/` segment boundary. Prefer [`Proxy::url_path_prefix`] when non-matching paths should be
 /// rejected with `400 Bad Request` rather than forwarded to the upstream root.
-#[must_use]
 pub fn prefix_url_path_getter(prefix: impl AsRef<str>) -> UrlPartGetter {
     let normalized = normalize_route_prefix(prefix.as_ref());
     Box::new(move |req, _depot| {
```

---

### Incident Patch 3: `e75e0396` (2026-12-14)
**Commit Message**: fix(middleware): harden rate-limiter, csrf, tus, and proxy protocol handling (#2095)

* fix(middleware): harden rate-limiter, csrf, tus, and proxy protocol handling

* test(csrf): avoid typos false positive in masked token test literal

* Reject invalid ports and malformed IPv6 hosts in tus upload URLs

**File**: `crates/csrf/Cargo.toml` (modified, +3/-3)
```diff
@@ -32,8 +32,8 @@ cookie-store = ["salvo_core/cookie", "dep:cookie"]
 session-store = ["dep:salvo-session"]
 bcrypt-cipher = ["dep:bcrypt", "dep:tokio"]
 hmac-cipher = ["dep:hmac", "dep:sha2"]
-aes-gcm-cipher = ["dep:aead", "dep:aes-gcm", "dep:subtle"]
-ccp-cipher = ["dep:aead", "dep:chacha20poly1305", "dep:subtle"]
+aes-gcm-cipher = ["dep:aead", "dep:aes-gcm"]
+ccp-cipher = ["dep:aead", "dep:chacha20poly1305"]
 
 [dependencies]
 aead = { workspace = true, optional = true }
@@ -52,7 +52,7 @@ salvo_core = { workspace = true, default-features = false }
 salvo-session = { workspace = true, optional = true }
 serde_json = { workspace = true }
 sha2 = { workspace = true, optional = true }
-subtle = { workspace = true, optional = true }
+subtle = { workspace = true }
 tokio = { workspace = true, features = ["rt", "sync"], optional = true }
 
 [dev-dependencies]
```

**File**: `crates/csrf/src/lib.rs` (modified, +24/-14)
```diff
@@ -37,6 +37,7 @@ use rand::distr::StandardUniform;
 use salvo_core::handler::Skipper;
 use salvo_core::http::StatusCode;
 use salvo_core::{Depot, FlowCtrl, Handler, Request, Response, async_trait, cfg_feature};
+use subtle::ConstantTimeEq;
 
 cfg_feature! {
     #![feature = "cookie-store"]
@@ -439,29 +440,21 @@ fn verify_masked_csrf_token(submitted: &str, current_token: &str) -> bool {
     if encoded.len() != expected_b64_len {
         return false;
     }
-    let Ok(decoded) = base64::engine::general_purpose::URL_SAFE_NO_PAD.decode(encoded) else {
+    let Ok(mut decoded) = base64::engine::general_purpose::URL_SAFE_NO_PAD.decode(encoded) else {
         return false;
     };
     if decoded.len() != combined_len {
         return false;
     }
-    let (pad, masked) = decoded.split_at(raw.len());
-    let mut diff = 0u8;
-    for ((&p, &m), &expected) in pad.iter().zip(masked.iter()).zip(raw.iter()) {
-        diff |= (p ^ m) ^ expected;
+    let (pad, masked) = decoded.split_at_mut(raw.len());
+    for (p, &m) in pad.iter_mut().zip(masked.iter()) {
+        *p ^= m;
     }
-    diff == 0
+    bool::from(pad.ct_eq(raw))
 }
 
 fn constant_time_eq(a: &[u8], b: &[u8]) -> bool {
-    if a.len() != b.len() {
-        return false;
-    }
-    let mut diff = 0u8;
-    for (&x, &y) in a.iter().zip(b.iter()) {
-        diff |= x ^ y;
-    }
-    diff == 0
+    bool::from(a.ct_eq(b))
 }
 
 #[async_trait]
@@ -1305,4 +1298,21 @@ mod tests {
             .await;
         assert_eq!(tampered_res.status_code, Some(StatusCode::FORBIDDEN));
     }
+
+    #[test]
+    fn test_constant_time_eq_and_verify_masked_csrf_token() {
+        assert!(constant_time_eq(b"secret-token", b"secret-token"));
+        assert!(!constant_time_eq(b"secret-token", b"secret-tokeN"));
+        assert!(!constant_time_eq(b"secret-token", b"secret"));
+        assert!(constant_time_eq(b"", b""));
+
+        let cipher = TestCipher::default();
+        let raw = "secret-token-value";
+        let masked = mask_csrf_token(&cipher, raw);
+        assert!(verify_masked_csrf_token(&masked, raw));
+        assert!(!verify_masked_csrf_token(&masked, "secret-token-other"));
+        assert!(!verify_masked_csrf_token(&masked, "short"));
+        assert!(!verify_masked_csrf_token(raw, raw));
+        assert!(!verify_masked_csrf_token("m.not-valid-b64!!!", raw));
+    }
 }
```

**File**: `crates/proxy/Cargo.toml` (modified, +1/-1)
```diff
@@ -60,7 +60,7 @@ tempfile = { workspace = true }
 salvo-csrf = { workspace = true, features = ["cookie-store", "hmac-cipher"] }
 tracing-test = { workspace = true }
 futures-util = { workspace = true, features = ["sink"] }
-salvo_core = { workspace = true, features = ["http1", "server", "server-handle", "test"] }
+salvo_core = { workspace = true, features = ["http1", "multipart", "server", "server-handle", "test"] }
 # Both backends on purpose: this makes rustls unable to pick a provider from crate features,
 # which is exactly the situation that used to panic when building the default HTTPS connector.
 rustls = { workspace = true, features = ["aws-lc-rs", "ring"] }
```

**File**: `crates/proxy/src/lib.rs` (modified, +100/-2)
```diff
@@ -50,7 +50,7 @@ use salvo_core::http::header::{
     SET_COOKIE, UPGRADE, VARY,
 };
 use salvo_core::http::uri::Uri;
-use salvo_core::http::{ReqBody, ResBody, StatusCode};
+use salvo_core::http::{Method, ReqBody, ResBody, StatusCode};
 use salvo_core::routing::normalize_url_path;
 use salvo_core::{
     BoxedError, Depot, Error, FlowCtrl, Handler, Request, Response, async_trait, cfg_feature,
@@ -723,6 +723,7 @@ where
         let mut request_builder = hyper::Request::builder()
             .method(req.method())
             .uri(&forward_url);
+        let had_content_length = req.headers().contains_key(CONTENT_LENGTH);
         let connection_headers = connection_header_names(req.headers());
         let upgrade_type = get_upgrade_type(req.headers());
         for (key, value) in req.headers() {
@@ -784,7 +785,26 @@ where
         // Middleware may have consumed or replaced the body. Never reuse the
         // inbound length; let the client frame streams with an unknown length.
         if let Some(length) = hyper::body::Body::size_hint(&body).exact() {
-            request_builder = request_builder.header(CONTENT_LENGTH, length);
+            let method = req.method();
+            let anticipates_body = !matches!(
+                *method,
+                Method::GET
+                    | Method::HEAD
+                    | Method::DELETE
+                    | Method::OPTIONS
+                    | Method::TRACE
+                    | Method::CONNECT
+            );
+            let should_send_content_length = if length > 0 {
+                true
+            } else if *method == Method::TRACE {
+                false
+            } else {
+                anticipates_body || had_content_length
+            };
+            if should_send_content_length {
+                request_builder = request_builder.header(CONTENT_LENGTH, length);
+            }
         }
         request_builder.body(body).map_err(Error::other)
     }
@@ -2170,4 +2190,82 @@ Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==\r\n\
             StatusCode::GATEWAY_TIMEOUT
         );
     }
+
+    #[tokio::test]
+    async fn test_build_proxied_request_content_length_zero_rules() {
+        let proxy = Proxy::new("http://example.com", HyperClient::default());
+        let depot = Depot::new();
+
+        // Bodyless methods without inbound Content-Length must not get Content-Length: 0.
+        for method in [
+            Method::GET,
+            Method::HEAD,
+            Method::DELETE,
+            Method::OPTIONS,
+            Method::TRACE,
+            Method::CONNECT,
+        ] {
+            let mut request = Request::new();
+            *request.method_mut() = method.clone();
+            let proxied = proxy
+                .build_proxied_request(&mut request, &depot)
+                .await
+                .unwrap();
+            assert!(
+                !proxied.headers().contains_key(CONTENT_LENGTH),
+                "{method} without inbound Content-Length should not inject Content-Length: 0"
+            );
+        }
+
+        // Bodyless methods (except TRACE) preserve Content-Length: 0 when explicitly sent inbound.
+        for method in [
+            Method::GET,
+            Method::HEAD,
+            Method::DELETE,
+            Method::OPTIONS,
+            Method::CONNECT,
+        ] {
+            let mut request = Request::new();
+            *request.method_mut() = method.clone();
+            request
+                .headers_mut()
+                .insert(CONTENT_LENGTH, HeaderValue::from_static("0"));
+            let proxied = proxy
+                .build_proxied_request(&mut request, &depot)
+                .await
+                .unwrap();
+            assert_eq!(
+                proxied.headers().get(CONTENT_LENGTH),
+                Some(&HeaderValue::from_static("0")),
+                "{method} with inbound Content-Length: 0 should preserve it"
+            );
+        }
+
+        // TRACE must never emit Content-Length: 0 even if inbound carried Content-Length.
+        let mut trace_req = Request::new();
+        *trace_req.method_mut() = Method::TRACE;
+        trace_req
+            .headers_mut()
+            .insert(CONTENT_LENGTH, HeaderValue::from_static("0"));
+        let proxied_trace = proxy
+            .build_proxied_request(&mut trace_req, &depot)
+            .await
+            .unwrap();
+        assert!(!proxied_trace.headers().contains_key(CONTENT_LENGTH));
+
+        // Methods that anticipate a body (POST, PUT, PATCH) still emit Content-Length: 0.
+        for method in [Method::POST, Method::PUT, Method::PATCH] {
+            let mut request = Request::new();
+            *request.method_mut() = method.clone();
+            let proxied = proxy
+                .build_proxied_request(&mut request, &depot)
+                .await
+                .unwrap();
+            assert_eq!(
+                proxied.headers().get(CONTENT_LENGTH),
+                Some(&Heade
```

**File**: `crates/rate-limiter/src/lib.rs` (modified, +79/-7)
```diff
@@ -314,13 +314,13 @@ impl RateIssuer for TrustedProxyIssuer {
     type Key = IpAddr;
 
     async fn issue(&self, req: &mut Request, _depot: &Depot) -> Option<Self::Key> {
-        let remote_ip = req.remote_addr().ip();
+        let remote_ip = req.remote_addr().ip().map(|ip| ip.to_canonical());
         if let Some(remote_ip) = remote_ip
             && self.is_trusted(&remote_ip)
             && let Some(forwarded) =
                 extract_client_ip_via_trusted_proxies(req, &self.trusted_proxies)
         {
-            return Some(forwarded);
+            return Some(forwarded.to_canonical());
         }
         remote_ip
     }
@@ -340,24 +340,33 @@ fn extract_client_ip_via_trusted_proxies(
     // Field lines are ordered parts of the same list. Start with the last
     // field, otherwise a client-controlled first field can hide the real peer
     // address appended by a trusted proxy in a later field.
+    let mut saw_xff = false;
     for xff in req.headers().get_all("x-forwarded-for").iter().rev() {
+        saw_xff = true;
         let xff_str = xff.to_str().ok()?;
         for part in xff_str.rsplit(',') {
             // Never cross an unknown hop to select a spoofable value further
             // left, or fall back to another forwarded header after a broken chain.
-            let ip = part.trim().parse::<IpAddr>().ok()?;
-            if !trusted.contains(&ip.to_canonical()) {
+            let ip = part.trim().parse::<IpAddr>().ok()?.to_canonical();
+            if !trusted.contains(&ip) {
                 return Some(ip);
             }
         }
     }
 
-    // No usable forwarded address; fall back to `X-Real-IP` set by the trusted proxy.
-    if let Some(real_ip) = req.headers().get("x-real-ip")
+    if saw_xff {
+        return None;
+    }
+
+    // No usable forwarded address; fall back to the last `X-Real-IP` set by the trusted proxy.
+    if let Some(real_ip) = req.headers().get_all("x-real-ip").iter().next_back()
         && let Ok(real_ip_str) = real_ip.to_str()
         && let Ok(ip) = real_ip_str.trim().parse::<IpAddr>()
     {
-        return Some(ip);
+        let ip = ip.to_canonical();
+        if !trusted.contains(&ip) {
+            return Some(ip);
+        }
     }
 
     None
@@ -883,4 +892,67 @@ mod tests {
         let probe: IpAddr = "10.0.0.5".parse().unwrap();
         assert!(!issuer.is_trusted(&probe));
     }
+
+    #[tokio::test]
+    async fn test_trusted_proxy_issuer_canonicalizes_ipv4_mapped_keys() {
+        let issuer = TrustedProxyIssuer::new(["10.0.0.5".parse::<IpAddr>().unwrap()]);
+        let depot = Depot::new();
+
+        // Forwarded IPv4-mapped IPv6 address must canonicalize to IPv4.
+        let mut req = make_req_from_proxy("[::ffff:10.0.0.5]", Some("::ffff:198.51.100.7"), None);
+        let ip = issuer.issue(&mut req, &depot).await.expect("ip");
+        assert_eq!(ip, "198.51.100.7".parse::<IpAddr>().unwrap());
+        assert!(ip.is_ipv4());
+
+        // Direct IPv4-mapped IPv6 remote_ip fallback must also canonicalize to IPv4.
+        let mut direct_req = make_req_from_proxy("[::ffff:203.0.113.10]", None, None);
+        let direct_ip = issuer.issue(&mut direct_req, &depot).await.expect("ip");
+        assert_eq!(direct_ip, "203.0.113.10".parse::<IpAddr>().unwrap());
+        assert!(direct_ip.is_ipv4());
+    }
+
+    #[tokio::test]
+    async fn test_trusted_proxy_issuer_does_not_fall_back_to_x_real_ip_when_xff_present() {
+        // When X-Forwarded-For is present and contains only trusted proxies, do not fall back
+        // to X-Real-IP (which could be spoofed by the client); fall back to remote_ip instead.
+        let issuer = TrustedProxyIssuer::new(["10.0.0.5".parse::<IpAddr>().unwrap()]);
+        let mut req = make_req_from_proxy("10.0.0.5", Some("10.0.0.5"), Some("198.51.100.99"));
+        let depot = Depot::new();
+
+        let ip = issuer.issue(&mut req, &depot).await.expect("ip");
+        assert_eq!(ip, "10.0.0.5".parse::<IpAddr>().unwrap());
+    }
+
+    #[tokio::test]
+    async fn test_trusted_proxy_issuer_uses_last_x_real_ip_and_rejects_trusted_x_real_ip() {
+        let issuer = TrustedProxyIssuer::new([
+            "10.0.0.5".parse::<IpAddr>().unwrap(),
+            "10.0.0.6".parse::<IpAddr>().unwrap(),
+        ]);
+        let depot = Depot::new();
+
+        // Multiple X-Real-IP headers: take the last one (appended by the proxy) and canonicalize.
+        let mut req = make_req_from_proxy("10.0.0.5", None, None);
+        req.headers_mut()
+            .append("x-real-ip", "1.2.3.4".parse().unwrap());
+        req.headers_mut()
+            .append("x-real-ip", "::ffff:203.0.113.42".parse().unwrap());
+        let ip = issuer.issue(&mut req, &depot).await.expect("ip");
+        assert_eq!(ip, "203.0.113.42".parse::<IpAddr>().unwrap());
+        assert!(ip.is_ipv4());
+
+        // If the last X-Real-IP is itself a trusted proxy, reject it and fall back to remote_ip.
+        let mut trusted_real_ip_
```

**File**: `crates/rate-limiter/tests/trusted_proxy_fields.rs` (modified, +2/-2)
```diff
@@ -152,7 +152,7 @@ async fn ipv4_proxy_is_trusted_through_a_dual_stack_listener() {
         );
     }
 
-    // A mapped address of an untrusted peer stays untrusted.
+    // A mapped address of an untrusted peer stays untrusted (and is returned in canonical form).
     let issuer = issuer();
     let mut req = request(&["198.51.100.7"]);
     *req.remote_addr_mut() = "[::ffff:10.0.0.9]:443"
@@ -161,6 +161,6 @@ async fn ipv4_proxy_is_trusted_through_a_dual_stack_listener() {
         .into();
     assert_eq!(
         issuer.issue(&mut req, &Depot::new()).await,
-        Some("::ffff:10.0.0.9".parse::<IpAddr>().unwrap())
+        Some("10.0.0.9".parse::<IpAddr>().unwrap())
     );
 }
```

**File**: `crates/tus/src/options.rs` (modified, +174/-7)
```diff
@@ -389,6 +389,10 @@ impl TusOptions {
             ));
         }
 
+        if !is_valid_upload_proto(proto) || !is_valid_upload_host(host) {
+            return Err(TusError::GenerateUploadURLError);
+        }
+
         Ok(format!("{proto}://{host}{path}/{upload_id}"))
     }
 
@@ -454,6 +458,66 @@ impl Default for TusOptions {
     }
 }
 
+fn is_valid_upload_proto(proto: &str) -> bool {
+    proto.eq_ignore_ascii_case("http") || proto.eq_ignore_ascii_case("https")
+}
+
+fn is_valid_upload_host(host: &str) -> bool {
+    if host.is_empty()
+        || host.contains('@')
+        || host.contains('/')
+        || host.contains('?')
+        || host.contains('#')
+        || host
+            .bytes()
+            .any(|b| b.is_ascii_control() || b.is_ascii_whitespace())
+    {
+        return false;
+    }
+    let Ok(authority) = host.parse::<salvo_core::http::uri::Authority>() else {
+        return false;
+    };
+    let name = authority.host();
+    if name.is_empty() || (name.len() != host.len() && authority.port_u16().is_none()) {
+        return false;
+    }
+    // Authority accepts bracketed text without checking the address itself.
+    if name.starts_with('[') {
+        return name
+            .strip_prefix('[')
+            .and_then(|name| name.strip_suffix(']'))
+            .is_some_and(|addr| addr.parse::<std::net::Ipv6Addr>().is_ok());
+    }
+    true
+}
+
+fn split_outside_quotes(input: &str, delimiter: char) -> Vec<&str> {
+    let mut parts = Vec::new();
+    let mut start = 0;
+    let mut in_quotes = false;
+    let mut escaped = false;
+
+    for (idx, ch) in input.char_indices() {
+        if in_quotes {
+            if escaped {
+                escaped = false;
+            } else if ch == '\\' {
+                escaped = true;
+            } else if ch == '"' {
+                in_quotes = false;
+            }
+        } else if ch == '"' {
+            in_quotes = true;
+        } else if ch == delimiter {
+            parts.push(&input[start..idx]);
+            start = idx + ch.len_utf8();
+        }
+    }
+
+    parts.push(&input[start..]);
+    parts
+}
+
 fn select_forwarded_item<'a>(
     headers: &'a HeaderMap,
     name: &str,
@@ -463,15 +527,19 @@ fn select_forwarded_item<'a>(
         None => headers
             .get(name)
             .and_then(|v| v.to_str().ok())
-            .map(|v| v.split(',').next().unwrap_or(v).trim())
-            .filter(|v| !v.is_empty()),
+            .and_then(|v| {
+                split_outside_quotes(v, ',')
+                    .into_iter()
+                    .map(str::trim)
+                    .find(|item| !item.is_empty())
+            }),
         Some(0) => None,
         Some(hops) => {
             let items: Vec<&'a str> = headers
                 .get_all(name)
                 .iter()
                 .filter_map(|v| v.to_str().ok())
-                .flat_map(|v| v.split(','))
+                .flat_map(|v| split_outside_quotes(v, ','))
                 .map(str::trim)
                 .filter(|v| !v.is_empty())
                 .collect();
@@ -481,11 +549,21 @@ fn select_forwarded_item<'a>(
 }
 
 fn parse_forwarded_entry_param<'a>(entry: &'a str, key: &str) -> Option<&'a str> {
-    for part in entry.split(';') {
+    for part in split_outside_quotes(entry, ';') {
         let part = part.trim();
-        let (k, v) = part.split_once('=')?;
+        if part.is_empty() {
+            continue;
+        }
+        let Some((k, v)) = part.split_once('=') else {
+            continue;
+        };
         if k.trim().eq_ignore_ascii_case(key) {
-            let v = v.trim().trim_matches('"');
+            let v = v.trim();
+            let v = if v.len() >= 2 && v.starts_with('"') && v.ends_with('"') {
+                &v[1..v.len() - 1]
+            } else {
+                v
+            };
             if !v.is_empty() {
                 return Some(v);
             }
@@ -499,7 +577,10 @@ fn parse_forwarded_entry_param<'a>(entry: &'a str, key: &str) -> Option<&'a str>
 /// Forwarded: for=192.0.2.43; proto=https; host=example.com
 #[cfg(test)]
 fn parse_forwarded_param<'a>(forwarded: &'a str, key: &str) -> Option<&'a str> {
-    let first = forwarded.split(',').next()?.trim();
+    let first = split_outside_quotes(forwarded, ',')
+        .into_iter()
+        .map(str::trim)
+        .find(|v| !v.is_empty())?;
     parse_forwarded_entry_param(first, key)
 }
 
@@ -1059,4 +1140,90 @@ mod tests {
         // We'll just verify the cancel mechanism works
         assert!(context3.signal.is_cancelled());
     }
+
+    #[test]
+    fn test_parse_forwarded_quote_aware_and_skips_empty_segments() {
+        // Quoted values with `,`, `;`, `\"`, and `\\` must not split the entry or parameters.
+        let forwarded = r#"by="a,b;c\"d\\"; ; invalid_segment; proto=https; host="uploads.example:8443", for=198.51.100.2; proto=http; host=second.example"#;
+        assert_eq!(parse_forwarded_param(forwarded, "proto"), Some("ht
```

**File**: `crates/tus/src/stores/disk.rs` (modified, +27/-5)
```diff
@@ -344,16 +344,16 @@ impl DiskStore {
 
     fn sanitize_filename(name: &str) -> Option<String> {
         let trimmed = name.trim();
-        if trimmed.is_empty() {
+        if trimmed.is_empty()
+            || trimmed.contains('\0')
+            || trimmed.chars().any(|c| c.is_ascii_control())
+        {
             return None;
         }
         let file_name = Path::new(trimmed)
             .file_name()
             .map(|s| s.to_string_lossy().into_owned())?;
-        if file_name == "." || file_name == ".." {
-            return None;
-        }
-        Some(file_name)
+        sanitize_path_component(&file_name).map(str::to_owned)
     }
 
     fn filename_from_meta(meta: &MetaUpload) -> Option<String> {
@@ -1083,6 +1083,28 @@ mod tests {
         assert_eq!(DiskStore::sanitize_filename("   "), None);
         assert_eq!(DiskStore::sanitize_filename("."), None);
         assert_eq!(DiskStore::sanitize_filename(".."), None);
+        for bad in [
+            "file:ads.txt",
+            "file\0.txt",
+            "file\n.txt",
+            "bad<name>.txt",
+            "bad\"name\".txt",
+            "bad|name?.txt",
+            "bad*.txt",
+            "trailing.",
+            "trailing. ",
+            "CON",
+            "CON.txt",
+            "/path/to/NUL.log",
+            "COM1",
+            "lpt9.bin",
+        ] {
+            assert_eq!(
+                DiskStore::sanitize_filename(bad),
+                None,
+                "expected invalid filename to be rejected: {bad}"
+            );
+        }
     }
 
     #[test]
```

#### Recent Merged Pull Requests:
- **PR #2099** (2026-12-14): Prepare Salvo 2.0.0-rc.2 (@chrislearn)
- **PR #2098** (2026-12-14): chore(examples): align parking_lot workspace dependency to 0.13 (@chrislearn)
- **PR #2097** (2026-12-14): chore(proxy): remove redundant #[must_use] on prefix_url_path_getter (@chrislearn)
- **PR #2096** (2026-12-14): fix(oapi,craft,core): harden oapi-macros/merge ref rewriting and clean clippy warnings (@chrislearn)
- **PR #2095** (2026-12-14): fix(middleware): harden rate-limiter, csrf, tus, and proxy protocol handling (@chrislearn)
- **PR #2094** (2026-12-14): fix(core): harden HTTP/3 graceful shutdown, ConnectionGuard notify, and HttpRange parsing (@chrislearn)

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

## X. core): harden HTTP/3 graceful shutdown, ConnectionGuard notify, and HttpRange pa

**RULE**:
When implementing operations in `crates/core/src/conn/quinn/builder.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in salvo-rs/salvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4f130760`: core): harden HTTP/3 graceful shutdown, ConnectionGuard notify, and HttpRange parsing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/conn/quinn/builder.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // this future (including a server force-stop) or aborting the connection
        // cancels pending handlers instead of detaching them from the connection.
            if shutting_down && resolving.is_empty() && requests.is_empty() {
                raw_conn.close(0u32.into(), b"graceful shutdown");
                break;
            }
                            return Ok(());
        // GOAWAY may end acceptance before handlers finish. A disconnected
        // peer can no longer receive responses, so drop the JoinSet promptly.
        while !requests.is_empty() {
            tokio::select! {
                _ = raw_conn.closed() => return Ok(()),
                completed = requests.join_next() => {
                    if let Some(Err(error)) = completed {
                        tracing::error!(?error, "HTTP/3 request task failed");
                    }
                }
                _ = conn_ctrl.aborted() => {
                    raw_conn.close(0u32.into(), b"aborted by handler");
                    return Ok(());
                }
            }
        }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        // this future (including a server force-stop) or leaving the accept loop
        // aborts pending handlers instead of detaching them from the connection.
                            break;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4f130760` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

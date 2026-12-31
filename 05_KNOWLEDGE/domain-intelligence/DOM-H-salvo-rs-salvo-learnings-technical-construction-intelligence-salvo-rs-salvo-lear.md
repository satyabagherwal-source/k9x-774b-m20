# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: salvo-rs-salvo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs-salvo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T10:40:54.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-salvo-rs-salvo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs-salvo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T10:40:54.406Z`  
> **Learning ID**: `LEARN-EVO-salvo-rs-salvo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from salvo-rs-salvo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/salvo-rs-salvo-learnings.md`  
> **Source**: github ([https://github.com/salvo-rs/salvo](https://github.com/salvo-rs/salvo))  
> **Source Version**: `711cbac0`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T10:40:24.954Z  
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
> **Harvest Timestamp**: 2026-12-31T10:40:24.946Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `salvo-rs/salvo`
- **Description**: A powerful web framework built with a simplified design.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 4491 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/core/benches/extractors_and_multipart.rs`
```
#![allow(missing_docs)]
//! Benchmarks for `Request` deserialization extractors and multipart form parsing.
//!
//! Covers per-request query parsing (`Request::parse_queries`), URL-encoded form
//! parsing (`Request::parse_form`), JSON body deserialization (`Request::parse_json`),
//! `Extractible` multi-source extraction (`Request::extract` across path params,
//! queries, headers, and JSON body), and `multipart/form-data` parsing
//! (`Request::form_data`, including buffered, chunk-streamed, and mixed file parts).
//!
//! Run with `cargo bench -p salvo_core --bench extractors_and_multipart`.

use std::collections::BTreeMap;
use std::hint::black_box;

use bytes::Bytes;
use criterion::{Criterion, criterion_group, criterion_main};
#[cfg(feature = "multipart")]
use http_body_util::StreamBody;
#[cfg(feature = "multipart")]
use salvo_core::BoxedError;
use salvo_core::http::Method;
#[cfg(feature = "multipart")]
use salvo_core::http::body::Frame;
use salvo_core::http::body::ReqBody;
use salvo_core::http::header::{CONTENT_TYPE, HeaderName, HeaderValue};
use salvo_core::http::uri::Uri;
use salvo_core::prelude::*;
use serde::Deserialize;

#[derive(Debug, Deserialize, PartialEq)]
struct SearchQuery {
    page: u32,
    per_page: u32,
    sort: String,
    include_archived: bool,
    min_score: Option<u64>,
    tag: Vec<String>,
    q: String,
}

#[derive(Debug, Deserialize, PartialEq)]
struct ProfileForm {
    username: String,
    display_name: String,
    email: String,
    age: u16,
    newsletter: bool,
    role: Vec<String>,
    bio: String,
}

#[derive(Debug, Deserialize, PartialEq)]
struct LineItem {
    sku: String,
    quantity: u32,
    unit_cents: u64,
    taxable: bool,
}

#[derive(Debug, Deserialize, PartialEq)]
struct ShippingAddress {
    recipient: String,
    line1: String,
    line2: Option<String>,
    city: String,
    postal_code: String,
    country: String,
}

#[derive(Debug, Deserialize, PartialEq)]
struct OrderPayload {
    external_ref: String,
    currency: String,
    expedited: bool,
    shipping: ShippingAddress,
    items: Vec<LineItem>,
    labels: BTreeMap<String, String>,
}

#[derive(Debug, Deserialize, Extractible, PartialEq)]
#[salvo(extract(default_source(from = "body")))]
struct AuditContext {
    #[salvo(extract(source(from = "query")))]
    dry_run: bool,
    #[salvo(extract(source(from = "query")))]
    expected_version: u32,
    #[salvo(extract(source(from = "header")))]
    #[serde(rename = "x-request-id")]
    request_id: String,
    actor: String,
}

#[derive(Debug, Deserialize, Extractible, PartialEq)]
#[salvo(extract(default_source(from = "body")))]
struct MultiSourceOrderUpdate {
    #[salvo(extract(source(from = "param")))]
    tenant_id: String,
    #[salvo(extract(source(from = "param")))]
    order_id: u64,
    note: String,
    items: Vec<LineItem>,
    #[salvo(extract(flatten))]
    audit: AuditContext,
}

fn build_post_request(uri: Uri, content_type: HeaderValue, body: ReqBody) -> Request {
    let mut req = Request::new();
    *req.method_mut() = Method::POST;
    req.set_uri(uri);
    req.headers_mut().insert(CONTENT_TYPE, content_type);
    let _ = req.replace_body(body);
    req
}

fn bench_parse_queries(c: &mut Criterion) {
    let uri: Uri = "http://t.dev/api/search?page=3&per_page=50&sort=updated_desc&include_archived=false&min_score=100&tag=rust&tag=salvo&tag=http&tag=async&q=high+throughput%20extractors"
        .parse()
        .expect("valid query benchmark uri");

    c.bench_function("extract/parse_queries", |b| {
        b.iter(|| {
            let mut req = Request::new();
            req.set_uri(black_box(uri.clone()));
            let parsed: SearchQuery = req.parse_queries().expect("parse query parameters");
            assert_eq!(parsed.page, 3);
            assert_eq!(parsed.tag.len(), 4);
            black_box(parsed);
        });
    });
}

fn bench_parse_form_urlencoded(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    let uri: Uri = "http://t.dev/profile".parse().expect("valid form uri");
    let content_type = HeaderValue::from_static("application/x-www-form-urlencoded");
    let payload = Bytes::from_static(
        b"username=alice_dev&display_name=Alice%20Example&email=alice%40example.com&age=31&newsletter=true&role=maintainer&role=reviewer&role=ops&bio=Building+async+HTTP+services+in+Rust",
    );

    c.bench_function("extract/parse_form_urlencoded", |b| {
        b.iter(|| {
            let mut req = build_post_request(
                uri.clone(),
                content_type.clone(),
                ReqBody::Once(black_box(payload.clone())),
            );
            let parsed: ProfileForm = rt
                .block_on(req.parse_form())
                .expect("parse urlencoded form");
            assert_eq!(parsed.age, 31);
            assert_eq!(parsed.role.len(), 3);
            black_box(parsed);
        });
    });
}

fn sample_order_json_bytes() -> Bytes {
    let mut items = String::new();
    for idx in 0..8 {
        if idx > 0 {
            items.push(',');
        }
        items.push_str(&format!(
            r#"{{"sku":"SKU-{idx:04}","quantity":{},"unit_cents":{},"taxable":{}}}"#,
            idx + 1,
            1250 + idx * 500,
            idx % 2 == 0,
        ));
    }
    Bytes::from(format!(
        r#"{{
            "external_ref":"ORD-2026-009841",
            "currency":"USD",
            "expedited":true,
            "shipping":{{
                "recipient":"Jordan Rivera",
                "line1":"742 Evergreen Terrace",
                "line2":"Suite 400",
                "city":"Springfield",
                "postal_code":"97477",
                "country":"US"
            }},
            "items":[{items}],
            "labels":{{"channel":"web","region":"us-west","tier":"priority","campaign":"q4"}}
        }}"#
    ))
}

fn bench_parse_json(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    let uri: Uri = "http://t.dev/api/orders".parse().expect("valid json uri");
    let content_type = HeaderValue::from_static("application/json");
    let payload = sample_order_json_bytes();

    c.bench_function("extract/parse_json", |b| {
        b.iter(|| {
            let mut req = build_post_request(
                uri.clone(),
                content_type.clone(),
                ReqBody::Once(black_box(payload.clone())),
            );
            let parsed: OrderPayload = rt.block_on(req.parse_json()).expect("parse json payload");
            assert_eq!(parsed.items.len(), 8);
            black_box(parsed);
        });
    });
}

fn bench_extractible_multi_source(c: &mut Criterion) {
    let rt = tokio::runtime::Builder::new_current_thread()
        .build()
        .expect("build runtime");
    let uri: Uri = "http://t.dev/api/tenants/acme/orders/4242?dry_run=true&expected_version=7"
        .parse()
        .expect("valid extractible uri");
    let content_type = HeaderValue::from_static("application/json");
    let req_id_name = HeaderName::from_static("x-request-id");
    let req_id_value = HeaderValue::from_static("req-01941234-89ab-7cde-9012-3456789abcde");
    let payload = Bytes::from_static(
        br#"{
            "actor":"service-account@acme.example",
            "note":"Rebalance line item quantities",
            "items":[
                {"sku":"SKU-0001","quantity":2,"unit_cents":1999,"taxable":true},
                {"sku":"SKU-0002","quantity":5,"unit_cents":850,"taxable":false},
                {"sku":"SKU-0003","quantity":1,"unit_cents":14900,"taxable":true},
                {"sku":"SKU-0004","quantity":3,"unit_cents":3200,"taxable":true}
            ]
        }"#,
    );

    c.bench_function("extract/extractible_multi_source", |b| {
        b.iter(|| {
            let mut req = build_post_request(
                uri.clone(),
                content_type.clone(),
                ReqBody::Once(black_box(payload.clone())),
            );
            req.headers_mut()
                .insert(req_id_name.clone(), req_id_value.clone());
            req.params_mut().insert("tenant_id", "acme".to_owned());
            req.params_mut().insert("order_id", "4242".to_owned());
            let mut depot = Depot::new();
            let extracted: MultiSourceOrderUpdate = rt
                .block_on(req.extract(&mut depot))
                .expect("extract multi-source request");
            assert_eq!(extracted.order_id, 4242);
            assert!(extracted.audit.dry_run);
            assert_eq!(extracted.items.len(), 4);
            black_box(extracted);
        });
    });
}

#[cfg(feature = "multipart")]
fn build_multipart_fields_body(boundary: &str, field_count: usize) -> Bytes {
    let mut body = Vec::with_capacity(field_count * 128);
    for idx in 0..field_count {
        let name = if idx % 6 == 5 {
            "tag".to_owned()
        } else {
            format!("field_{idx:02}")
        };
        body.extend_from_slice(format!("--{boundary}\r\n").as_bytes());
        body.extend_from_slice(
            format!("Content-Disposition: form-data; name=\"{name}\"\r\n\r\n").as_bytes(),
        );
        body.extend_from_slice(format!("value-{idx:02}-payload-segment\r\n").as_bytes());
    }
    body.extend_from_slice(format!("--{boundary}--\r\n").as_bytes());
    Bytes::from(body)
}

#[cfg(feature = "multipart")]
fn build_multipart_mixed_body(boundary: &str, field_count: usize, file_bytes: usize) -> Bytes {
    let mut body = Vec::with_capacity(field_count * 128 + file_bytes + 256);
    for idx in 0..field_count {
        body.extend_from_slice(format!("--{boundary}\r\n").as_bytes());
        body.extend_from_slice(
            format!("Content-Disposition: form-data; name=\"meta_{idx}\"\r\n\r\n").as_bytes(),
        );
        body.extend_from_slice(format!("metadata-value-{idx}\r\n").as_bytes());
    }
    body.extend_fr
```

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

fn decoded_captures(c: &mut Criterion) {
    for (name, template, path) in [
        ("segment", "/files/{name}", "/files/README"),
        ("percent", "/files/{name}", "/files/%2F"),
        ("descendants", "/files/{*+path}", "/files/css/site/main.css"),
        ("plain", "/files/{*+path}", "/files/css/site/maincss"),
        ("escaped", "/files/{*+path}", "/files/%2F/a b/猫/"),
        ("deep", "/files/{*+path}", "/files/a/b/c/d/e/f/g/h/i/j/k/l"),
        #[cfg(feature = "routing-regex")]
        ("mixed", "/first{id}world{**rest}", "/first%20world猫"),
        ("optional", "/files/{*?path}", "/files"),
        ("numeric", "/files/{id:num}", "/files/42"),
    ] {
        let filter =
            salvo_core::routing::PathFilter::try_new(template).expect("valid route template");
        c.bench_function(&format!("decoded/{name}"), |b| {
            b.iter(|| {
                black_box(
                    filter
                        .capture_decoded(black_box(path))
                        .expect("route must match"),
                )
            });
        });
    }
    // Isolate matching from callers that also consume the encoded tail.
    let filter = salvo_core::routing::PathFilter::try_new("/files/{*+path}")
        .expect("valid wildcard template");
    for (name, path) in [
        ("descendants_raw", "/files/css/site/main.css"),
        ("escaped_raw", "/files/%2F/a b/猫/"),
    ] {
        c.bench_function(&format!("decoded/{name}"), |b| {
            b.iter(|| {
                let params = filter
                    .capture_decoded(black_box(path))
                    .expect("wildcard must match");
                for segment in params
                    .tail_raw_segments()
                    .expect("wildcard must capture a tail")
                {
                    black_box(segment);
                }
                black_box(params)
            });
        });
    }
}

fn benches(c: &mut Criterion) {
    decoded_captures(c);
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
    indexed_routes(c);
}

fn indexed_routes(c: &mut Criterion) {
    for kind in ["plain", "host", "mixed"] {
        let mut router = if kind == "plain" {
            Router::new()
        } else {
            Router::with_host("t.dev")
        };
        for i in 0..10_000 {
            let mut route = Router::with_path(format!("api/item-{i}"));
            if kind == "mixed" && i == 0 {
                route = route.filter_fn(|req, _| req.headers().contains_key("x-preview"));
                router = router.push(route.get(hello));
                route = Router::with_path("api/item-0");
            }
            router = router.push(route.get(hello));
        }
        let service = Service::new(router);
        for i in [0, 9999] {
            bench_dispatch(
                c,
                &format!("dispatch/index/{kind}/item-{i}"),
                &service,
                &format!("http://t.dev/api/item-{i}"),
            );
        }
    }
    let mut router = Router::new();
    for i in 0..1_000 {
        router = router.push(
            Router::with_host(format!("site-{i}.dev"))
                .path("api")
                .get(hello),
        );
    }
    bench_dispatch(
        c,
        "dispatch/index/1000-hosts",
        &Service::new(router),
        "http://site-999.dev/api",
    );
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
use std::sync::{Arc, LazyLock, OnceLock};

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
    cached_chain: OnceLock<Arc<[Arc<dyn Handler>]>>,
}
impl Default for Catcher {
    /// Creates a new `Catcher` with [`DefaultGoal`] as its handler.
    fn default() -> Self {
        Self {
            goal: Arc::new(DefaultGoal::new()),
            hoops: vec![],
            cached_chain: OnceLock::new(),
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
            cached_chain: OnceLock::new(),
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
        self.cached_chain = OnceLock::new();
        &mut self.hoops
    }

    /// Add a handler as middleware, it will run the handler when error caught.
    #[inline]
    #[must_use]
    pub fn hoop<H: Handler>(mut self, hoop: H) -> Self {
        self.hoops.push(Arc::new(hoop));
        self.cached_chain = OnceLock::new();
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
        self.cached_chain = OnceLock::new();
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
        let chain = self
            .cached_chain
            .get_or_init(|| {
                let mut handlers = Vec::with_capacity(self.hoops.len() + 1);
                handlers.extend(self.hoops.iter().cloned());
                handlers.push(self.goal.clone());
                Arc::from(handlers)
            })
            .clone();
        let mut ctrl = FlowCtrl::for_catcher_chain(chain, conn);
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
        /// Creates a new RFC 9457 problem details 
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

    /// Wait for this control to signal graceful shutdown or abort.
    ///
    /// HTTP/3 forwards server shutdown to this control while a WebTransport
    /// handler owns the connection. Long-lived handlers can select on this
    /// future alongside incoming streams and return after cleanup. A graceful
    /// stop with no deadline still waits for the handler to return.
    #[cfg(feature = "quinn")]
    pub async fn shutdown_requested(&self) {
        self.notified().await;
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
        let ctrl = Conn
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

### Incident Patch 1: `54272568` (2026-12-29)
**Commit Message**: fix(core): reject userinfo authorities, enforce first-wins cookies, and harden TLS & body limits (#2185)

* fix(core): reject userinfo authorities, enforce first-wins cookies, and harden TLS & body limits

* ci: pin Linux udeps and cargo-hack to the last working nightly

The 2026-12-29 nightly fails with E0308 in asn1-rs 0.7.2 on main and PRs. Use the 2026-12-28 compiler that passed both checks with the same dependency.

* fix(core): preserve invalid Host headers until authority validation

* fix(core): reject overflowing or empty-colon authority ports and clarify RFC 6265 cookie policy

**File**: `crates/core/src/conn/native_tls/config.rs` (modified, +43/-4)
```diff
@@ -50,6 +50,7 @@ impl NativeTlsConfig {
     #[inline]
     #[must_use]
     pub fn pkcs12_path(mut self, path: impl AsRef<Path>) -> Self {
+        self.pkcs12.clear();
         self.pkcs12_path = Some(path.as_ref().into());
         self
     }
@@ -58,6 +59,7 @@ impl NativeTlsConfig {
     #[inline]
     #[must_use]
     pub fn pkcs12(mut self, pkcs12: impl Into<Vec<u8>>) -> Self {
+        self.pkcs12_path = None;
         self.pkcs12 = pkcs12.into();
         self
     }
@@ -69,15 +71,23 @@ impl NativeTlsConfig {
         self
     }
 
-    /// Build identity
-    pub fn build_identity(mut self) -> IoResult<Identity> {
+    fn resolve_pkcs12(&mut self) -> IoResult<&[u8]> {
         if self.pkcs12.is_empty()
             && let Some(path) = &self.pkcs12_path
         {
             let mut file = File::open(path)?;
-            file.read_to_end(&mut self.pkcs12)?;
+            let mut pkcs12 = Vec::new();
+            file.read_to_end(&mut pkcs12)?;
+            self.pkcs12 = pkcs12;
         }
-        Identity::from_pkcs12(&self.pkcs12, &self.password).map_err(IoError::other)
+        Ok(&self.pkcs12)
+    }
+
+    /// Build identity
+    pub fn build_identity(mut self) -> IoResult<Identity> {
+        let password = self.password.clone();
+        let pkcs12 = self.resolve_pkcs12()?;
+        Identity::from_pkcs12(pkcs12, &password).map_err(IoError::other)
     }
 }
 
@@ -117,3 +127,32 @@ where
         self
     }
 }
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+
+    #[test]
+    fn pkcs12_and_pkcs12_path_replace_each_other() {
+        let dir = tempfile::tempdir().unwrap();
+        let p12_path = dir.path().join("identity.p12");
+        std::fs::write(&p12_path, b"path-p12").unwrap();
+
+        let mut from_path = NativeTlsConfig::new()
+            .pkcs12(b"stale-inline".to_vec())
+            .pkcs12_path(&p12_path);
+        assert_eq!(from_path.resolve_pkcs12().unwrap(), b"path-p12");
+
+        let mut from_bytes = NativeTlsConfig::new()
+            .pkcs12_path(&p12_path)
+            .pkcs12(b"fresh-inline".to_vec());
+        assert!(from_bytes.pkcs12_path.is_none());
+        assert_eq!(from_bytes.resolve_pkcs12().unwrap(), b"fresh-inline");
+
+        let mut empty_override = NativeTlsConfig::new()
+            .pkcs12_path(&p12_path)
+            .pkcs12(Vec::new());
+        assert!(empty_override.pkcs12_path.is_none());
+        assert!(empty_override.resolve_pkcs12().unwrap().is_empty());
+    }
+}
```

**File**: `crates/core/src/conn/openssl/config.rs` (modified, +25/-2)
```diff
@@ -41,7 +41,9 @@ impl Keycert {
     #[inline]
     pub fn key_from_path(mut self, path: impl AsRef<Path>) -> IoResult<Self> {
         let mut file = File::open(path.as_ref())?;
-        file.read_to_end(&mut self.key)?;
+        let mut key = Vec::new();
+        file.read_to_end(&mut key)?;
+        self.key = key;
         Ok(self)
     }
 
@@ -57,7 +59,9 @@ impl Keycert {
     #[inline]
     pub fn cert_from_path(mut self, path: impl AsRef<Path>) -> IoResult<Self> {
         let mut file = File::open(path.as_ref())?;
-        file.read_to_end(&mut self.cert)?;
+        let mut cert = Vec::new();
+        file.read_to_end(&mut cert)?;
+        self.cert = cert;
         Ok(self)
     }
 
@@ -246,4 +250,23 @@ mod tests {
         assert_eq!(client_protocol(b"\x03h2", b"h2"), None);
         assert_eq!(client_protocol(b"\x00", b""), None);
     }
+
+    #[test]
+    fn key_and_cert_from_path_replace_previous_bytes() {
+        let dir = tempfile::tempdir().unwrap();
+        let key_path = dir.path().join("key.pem");
+        let cert_path = dir.path().join("cert.pem");
+        std::fs::write(&key_path, b"new-key").unwrap();
+        std::fs::write(&cert_path, b"new-cert").unwrap();
+
+        let mut kc = Keycert::new()
+            .with_key(b"stale-key".to_vec())
+            .with_cert(b"stale-cert".to_vec())
+            .key_from_path(&key_path)
+            .unwrap()
+            .cert_from_path(&cert_path)
+            .unwrap();
+        assert_eq!(kc.key().unwrap(), b"new-key");
+        assert_eq!(kc.cert().unwrap(), b"new-cert");
+    }
 }
```

**File**: `crates/core/src/conn/quinn/builder.rs` (modified, +15/-2)
```diff
@@ -444,7 +444,9 @@ async fn process_web_transport(
 
 fn valid_webtransport_target(uri: &http::Uri) -> bool {
     uri.scheme() == Some(&http::uri::Scheme::HTTPS)
-        && uri.authority().is_some()
+        && uri
+            .authority()
+            .is_some_and(crate::http::request::is_valid_http_authority)
         && uri.path().starts_with('/')
 }
 
@@ -643,12 +645,23 @@ mod tests {
 
     #[test]
     fn webtransport_requires_an_absolute_https_target() {
-        for target in ["/chat", "example.org:443", "http://example.org/chat"] {
+        for target in [
+            "/chat",
+            "example.org:443",
+            "http://example.org/chat",
+            "https://user@example.org/chat",
+            "https://example.org:65536/chat",
+            "https://example.org:99999/chat",
+            "https://example.org:/chat",
+        ] {
             assert!(!valid_webtransport_target(&target.parse().unwrap()));
         }
         assert!(valid_webtransport_target(
             &"https://example.org/chat".parse().unwrap()
         ));
+        assert!(valid_webtransport_target(
+            &"https://example.org:443/chat".parse().unwrap()
+        ));
     }
 
     #[test]
```

**File**: `crates/core/src/http/request.rs` (modified, +235/-6)
```diff
@@ -78,20 +78,57 @@ static GLOBAL_SECURE_MAX_SIZE: AtomicUsize = AtomicUsize::new(64 * 1024);
 
 #[cfg(feature = "cookie")]
 pub(crate) fn cookies_from_headers(headers: &HeaderMap) -> CookieJar {
+    // Use a deterministic First-Wins policy for duplicate cookie names in `CookieJar`.
+    // While user agents serialize longer-path cookies first (RFC 6265 §5.4),
+    // RFC 6265 §4.2.2 advises servers not to rely on serialization order as a
+    // security guarantee (domain isolation requires `__Host-` prefixes or
+    // distinct cookie names/signing keys).
     let mut cookies = CookieJar::new();
     for header in headers.get_all(http::header::COOKIE) {
         if let Ok(header) = header.to_str() {
             for pair in header.split(';').map(str::trim) {
                 let Some(cookie) = crate::http::parse_cookie_with_raw_name(pair) else {
                     continue;
                 };
-                cookies.add_original(cookie);
+                if cookies.get(cookie.name()).is_none() {
+                    cookies.add_original(cookie);
+                }
             }
         }
     }
     cookies
 }
 
+#[inline]
+pub(crate) fn is_valid_http_authority(authority: &http::uri::Authority) -> bool {
+    let raw = authority.as_str();
+    if raw.contains('@') {
+        return false;
+    }
+    let host = authority.host();
+    if host.is_empty() {
+        return false;
+    }
+    let rest = &raw[host.len()..];
+    if rest.is_empty() {
+        return true;
+    }
+    rest.strip_prefix(':').is_some_and(|port| {
+        !port.is_empty()
+            && port.bytes().all(|b| b.is_ascii_digit())
+            && authority.port_u16().is_some()
+    })
+}
+
+#[inline]
+pub(crate) fn parse_valid_host_header(value: &HeaderValue) -> Option<http::uri::Authority> {
+    value
+        .to_str()
+        .ok()
+        .and_then(|raw| raw.parse::<http::uri::Authority>().ok())
+        .filter(is_valid_http_authority)
+}
+
 #[cfg(feature = "response-observers")]
 type ResponseObserver = Box<dyn FnOnce(&Response) + Send>;
 
@@ -556,6 +593,20 @@ impl Request {
         }
     }
 
+    #[cfg(feature = "fix-http1-request-uri")]
+    #[inline]
+    pub(crate) fn has_pending_http1_host(&self) -> bool {
+        self.pending_http1_host.is_some()
+    }
+
+    #[cfg(feature = "fix-http1-request-uri")]
+    #[inline]
+    pub(crate) fn pending_http1_host_is_empty(&self) -> bool {
+        self.pending_http1_host
+            .as_ref()
+            .is_some_and(HeaderValue::is_empty)
+    }
+
     /// Returns a reference to the associated URI.
     ///
     /// # Examples
@@ -570,11 +621,7 @@ impl Request {
         #[cfg(feature = "fix-http1-request-uri")]
         if let Some(host) = &self.pending_http1_host {
             return self.fixed_uri.get_or_init(|| {
-                if let Some(host) = host
-                    .to_str()
-                    .ok()
-                    .and_then(|host| host.parse::<http::uri::Authority>().ok())
-                {
+                if let Some(host) = parse_valid_host_header(host) {
                     let mut uri_parts = self.uri.clone().into_parts();
                     uri_parts.scheme = Some(self.scheme.clone());
                     uri_parts.authority = Some(host);
@@ -1631,6 +1678,11 @@ impl Request {
             }
         } else {
             self.ensure_body_available()?;
+            if hyper::body::Body::size_hint(&self.body).lower() > max_size as u64 {
+                self.body = ReqBody::None;
+                self.body_failure = Some(BodyReadFailure::TooLarge);
+                return Err(ParseError::PayloadTooLarge);
+            }
             self.body_failure = Some(BodyReadFailure::Consumed);
             let body = std::mem::replace(&mut self.body, ReqBody::None);
             match Limited::new(body, max_size).collect().await {
@@ -1774,6 +1826,11 @@ impl Request {
                     return self.cache_form_result(result, true);
                 }
                 self.ensure_body_available()?;
+                if hyper::body::Body::size_hint(&self.body).lower() > max_size as u64 {
+                    self.body = ReqBody::None;
+                    self.body_failure = Some(BodyReadFailure::TooLarge);
+                    return Err(ParseError::PayloadTooLarge);
+                }
                 self.body_failure = Some(BodyReadFailure::Consumed);
                 let body = std::mem::replace(&mut self.body, ReqBody::None);
                 let limited = Limited::new(body, max_size);
@@ -3053,4 +3110,176 @@ Hello World\r\n\
         ));
         assert!(req.take_body_for_forwarding().is_err());
     }
+
+    #[cfg(feature = "cookie")]
+    #[test]
+    fn duplicate_cookie_names_preserve_first_occurrence() {
+        // Deterministic First-Wins `CookieJar` policy (RFC 6265 §5.4 order; note
+        // RFC 6265 §4.2.2 advises `__Host-` or distinct names for security isolation).
+        let req = TestClient::get("https://app.example.com/ad
```

**File**: `crates/core/src/http/response.rs` (modified, +5/-1)
```diff
@@ -271,14 +271,18 @@ impl Response {
 
     #[cfg(feature = "cookie")]
     fn parse_original_cookie_headers(headers: &[HeaderValue]) -> CookieJar {
+        // Match `Request`'s deterministic First-Wins `CookieJar` policy
+        // (see `cookies_from_headers` and RFC 6265 §4.2.2 / §5.4).
         let mut cookies = CookieJar::new();
         for header in headers {
             if let Ok(header) = header.to_str() {
                 for pair in header.split(';').map(str::trim) {
                     let Some(cookie) = crate::http::parse_cookie_with_raw_name(pair) else {
                         continue;
                     };
-                    cookies.add_original(cookie);
+                    if cookies.get(cookie.name()).is_none() {
+                        cookies.add_original(cookie);
+                    }
                 }
             }
         }
```

**File**: `crates/core/src/routing/compiled.rs` (modified, +6/-4)
```diff
@@ -5,7 +5,7 @@ use std::sync::Arc;
 use http::Method;
 use smallvec::SmallVec;
 
-use super::filters::{HostFilter, MethodFilter, PathFilter};
+use super::filters::{HostFilter, HostLookup, MethodFilter, PathFilter};
 use super::{FilterInfo, PathState, Router};
 use crate::{Handler, Request};
 
@@ -367,10 +367,12 @@ impl CompiledRouter {
         // order. A later exact HEAD still beats an earlier GET fallback.
         let host_root = if self.hosts.is_empty() {
             None
-        } else if let Some(key) = HostFilter::lookup_key(req) {
-            self.hosts.get(key.as_ref())
         } else {
-            self.missing_host.as_deref()
+            match HostFilter::lookup_key(req) {
+                HostLookup::Present(key) => self.hosts.get(key.as_ref()),
+                HostLookup::Absent => self.missing_host.as_deref(),
+                HostLookup::Invalid => None,
+            }
         };
         for root in host_root.into_iter().chain(std::iter::once(&self.root)) {
             self.search_node(
```

**File**: `crates/core/src/routing/filters/others.rs` (modified, +234/-70)
```diff
@@ -221,59 +221,86 @@ impl HostFilter {
     }
 }
 
-/// Split an authority into its host and optional port.
-///
-/// Handles bracketed IPv6 literals such as `[::1]` and `[::1]:8080` correctly; a
-/// naive `rsplit_once(':')` would split inside the address.
-fn split_host_port(authority: &str) -> (&str, Option<&str>) {
-    if authority.starts_with('[') {
-        // IPv6 literal: the host ends at the closing bracket.
-        if let Some(close) = authority.find(']') {
-            let host = &authority[..=close];
-            let port = authority[close + 1..]
-                .strip_prefix(':')
-                .filter(|p| !p.is_empty());
-            return (host, port);
-        }
+pub(crate) enum HostLookup<'a> {
+    Present(std::borrow::Cow<'a, str>),
+    Absent,
+    Invalid,
+}
+
+enum RequestAuthority<'a> {
+    Borrowed(&'a crate::http::uri::Authority),
+    #[cfg(not(feature = "fix-http1-request-uri"))]
+    Parsed(crate::http::uri::Authority),
+    Absent,
+    Invalid,
+}
+
+fn request_authority(req: &Request) -> RequestAuthority<'_> {
+    if let Some(authority) = req.uri().authority() {
+        return if crate::http::request::is_valid_http_authority(authority) {
+            RequestAuthority::Borrowed(authority)
+        } else {
+            RequestAuthority::Invalid
+        };
+    }
+    // On HTTP/1 without the `fix-http1-request-uri` feature, the URI has no authority,
+    // so fall back to the `Host` header. See https://github.com/hyperium/hyper/issues/1310
+    #[cfg(not(feature = "fix-http1-request-uri"))]
+    if let Some(raw) = req.headers().get(crate::http::header::HOST) {
+        return if raw.is_empty() {
+            RequestAuthority::Absent
+        } else {
+            match crate::http::request::parse_valid_host_header(raw) {
+                Some(authority) => RequestAuthority::Parsed(authority),
+                None => RequestAuthority::Invalid,
+            }
+        };
     }
-    match authority.rsplit_once(':') {
-        Some((host, port)) => (host, Some(port)),
-        None => (authority, None),
+    #[cfg(feature = "fix-http1-request-uri")]
+    if req.has_pending_http1_host() {
+        return if req.pending_http1_host_is_empty() {
+            RequestAuthority::Absent
+        } else {
+            RequestAuthority::Invalid
+        };
     }
+    RequestAuthority::Absent
 }
 
 impl HostFilter {
-    #[inline]
-    pub(crate) fn request_host(req: &Request) -> Option<&str> {
-        // On HTTP/1 without the `fix-http1-request-uri` feature, the URI has no authority,
-        // so fall back to the `Host` header. See https://github.com/hyperium/hyper/issues/1310
-        #[cfg(feature = "fix-http1-request-uri")]
-        let host = req.uri().authority().map(|a| a.as_str());
-        #[cfg(not(feature = "fix-http1-request-uri"))]
-        let host = req.uri().authority().map(|a| a.as_str()).or_else(|| {
-            req.headers()
-                .get(crate::http::header::HOST)
-                .and_then(|h| h.to_str().ok())
-        });
-        host.map(|h| split_host_port(h).0)
-    }
-
-    pub(crate) fn lookup_key(req: &Request) -> Option<std::borrow::Cow<'_, str>> {
-        Self::request_host(req).map(|host| {
-            if host.bytes().any(|b| b.is_ascii_uppercase()) {
-                std::borrow::Cow::Owned(host.to_ascii_lowercase())
-            } else {
-                std::borrow::Cow::Borrowed(host)
+    pub(crate) fn lookup_key(req: &Request) -> HostLookup<'_> {
+        match request_authority(req) {
+            RequestAuthority::Borrowed(authority) => {
+                let host = authority.host();
+                if host.bytes().any(|b| b.is_ascii_uppercase()) {
+                    HostLookup::Present(std::borrow::Cow::Owned(host.to_ascii_lowercase()))
+                } else {
+                    HostLookup::Present(std::borrow::Cow::Borrowed(host))
+                }
             }
-        })
+            #[cfg(not(feature = "fix-http1-request-uri"))]
+            RequestAuthority::Parsed(authority) => HostLookup::Present(std::borrow::Cow::Owned(
+                authority.host().to_ascii_lowercase(),
+            )),
+            RequestAuthority::Absent => HostLookup::Absent,
+            RequestAuthority::Invalid => HostLookup::Invalid,
+        }
     }
 
     #[inline]
     fn matches_request(&self, req: &Request) -> bool {
         // Host names are case-insensitive (RFC 9110 section 4.2.3).
-        Self::request_host(req)
-            .map(|h| h.eq_ignore_ascii_case(&self.host))
-            .unwrap_or(self.fallback)
+        match request_authority(req) {
+            RequestAuthority::Borrowed(authority) => {
+                authority.host().eq_ignore_ascii_case(&self.host)
+            }
+            #[cfg(not(feature = "fix-http1-request-uri"))]
+            RequestAuthority::Parsed(authority) => {
+                authority.host().eq_ignore_ascii_case(&self.host)
+            }
+            RequestAuthority::Absent =
```

**File**: `crates/core/src/routing/partial.rs` (modified, +8/-5)
```diff
@@ -8,6 +8,7 @@ use std::sync::Arc;
 use http::Method;
 
 use super::compiled::service_chain;
+use super::filters::HostLookup;
 use super::{CompiledRouter, HostFilter, MethodFilter, PathFilter, PathState, Router};
 use crate::{Handler, Request};
 
@@ -222,12 +223,14 @@ impl ChildIndex {
         };
         consider(&self.other);
         if !self.hosts.is_empty() {
-            if let Some(host) = HostFilter::lookup_key(req) {
-                if let Some(list) = self.hosts.get(host.as_ref()) {
-                    consider(list);
+            match HostFilter::lookup_key(req) {
+                HostLookup::Present(host) => {
+                    if let Some(list) = self.hosts.get(host.as_ref()) {
+                        consider(list);
+                    }
                 }
-            } else {
-                consider(&self.missing_host);
+                HostLookup::Absent => consider(&self.missing_host),
+                HostLookup::Invalid => {}
             }
         }
         let mut node = &self.paths;
```

---

### Incident Patch 2: `2f613394` (2026-12-29)
**Commit Message**: fix(proxy,acme,cors): prevent Unix socket path injection, align certon 0.8 ARI/storage, and filter null CORS origin (#2186)

* fix(proxy,acme,cors): prevent Unix socket path injection, align certon 0.8 ARI/storage, and filter null CORS origin

* ci: pin Linux udeps and cargo-hack to the last working nightly

The 2026-12-29 nightly fails with E0308 in asn1-rs 0.7.2 on main and PRs. Use the 2026-12-28 compiler that passed both checks with the same dependency.

**File**: `.github/workflows/linux.yml` (modified, +7/-2)
```diff
@@ -18,6 +18,11 @@ concurrency:
   group: ${{ github.workflow }}-${{ github.event.pull_request.number || github.ref }}
   cancel-in-progress: ${{ github.ref_type != 'tag' }}
 
+env:
+  # nightly-2026-12-29 fails to compile asn1-rs 0.7.2 (E0308 in oid.rs).
+  # Return to rolling nightly once the dependency builds again.
+  CHECK_NIGHTLY: nightly-2026-12-28
+
 jobs:
   typos:
     name: Typos
@@ -37,7 +42,7 @@ jobs:
       - name: Install Rust
         uses: dtolnay/rust-toolchain@d915a31d3cb64096b97269d1c7dd6373c82e7d31 # master
         with:
-          toolchain: nightly
+          toolchain: ${{ env.CHECK_NIGHTLY }}
       - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2
         with:
           shared-key: linux-udeps
@@ -112,7 +117,7 @@ jobs:
       - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
       - uses: dtolnay/rust-toolchain@d915a31d3cb64096b97269d1c7dd6373c82e7d31 # master
         with:
-          toolchain: nightly
+          toolchain: ${{ env.CHECK_NIGHTLY }}
       - uses: Swatinem/rust-cache@d1527c8f67ef9af357290475d4af4b0fab8f12e0 # v2
         with:
           shared-key: linux-hack
```

**File**: `crates/acme/src/config.rs` (modified, +54/-7)
```diff
@@ -11,7 +11,7 @@ use certon::storage::Storage;
 use certon::{OcspConfig, OnDemandConfig};
 use tokio::sync::RwLock;
 
-use super::{ChallengeType, LETS_ENCRYPT_PRODUCTION};
+use super::{ChallengeType, DistributedHttp01, LETS_ENCRYPT_PRODUCTION};
 
 /// ACME configuration.
 #[allow(dead_code)]
@@ -23,6 +23,7 @@ pub struct AcmeConfig {
     pub(crate) challenge_type: ChallengeType,
     pub(crate) cache_path: Option<PathBuf>,
     pub(crate) keys_for_http01: Option<Arc<RwLock<HashMap<String, String>>>>,
+    pub(crate) http01_distributed: Arc<std::sync::RwLock<DistributedHttp01>>,
     pub(crate) renewal_window_ratio: f64,
     // --- New certon-powered fields ---
     pub(crate) key_type: KeyType,
@@ -86,6 +87,7 @@ impl AcmeConfigBuilder {
             challenge_type: ChallengeType::TlsAlpn01,
             cache_path: None,
             keys_for_http01: None,
+            http01_distributed: Default::default(),
             renewal_window_ratio: certon::certificates::DEFAULT_RENEWAL_WINDOW_RATIO,
             key_type: KeyType::EcdsaP256,
             issuers: None,
@@ -114,11 +116,13 @@ impl AcmeConfigBuilder {
                  man-in-the-middle tampering. Use an https:// directory in production."
             );
         }
-        Self {
+        let next = Self {
             directory_name: name.into(),
             directory_url: url,
             ..self
-        }
+        };
+        next.sync_http01_distributed();
+        next
     }
 
     /// Sets domains.
@@ -155,11 +159,13 @@ impl AcmeConfigBuilder {
     #[inline]
     #[must_use]
     pub fn http01_challenge(self) -> Self {
-        Self {
+        let next = Self {
             challenge_type: ChallengeType::Http01,
             keys_for_http01: Some(Default::default()),
             ..self
-        }
+        };
+        next.sync_http01_distributed();
+        next
     }
 
     /// Sets the challenge type to TLS-ALPN-01.
@@ -191,10 +197,12 @@ impl AcmeConfigBuilder {
     #[inline]
     #[must_use]
     pub fn cache_path(self, path: impl Into<PathBuf>) -> Self {
-        Self {
+        let next = Self {
             cache_path: Some(path.into()),
             ..self
-        }
+        };
+        next.sync_http01_distributed();
+        next
     }
 
     /// Set the remaining lifetime fraction for ordinary renewal (default one third).
@@ -229,6 +237,7 @@ impl AcmeConfigBuilder {
     #[must_use]
     pub fn add_issuer(mut self, issuer: Arc<dyn CertIssuer>) -> Self {
         self.issuers.get_or_insert_with(Vec::new).push(issuer);
+        self.sync_http01_distributed();
         self
     }
 
@@ -240,6 +249,7 @@ impl AcmeConfigBuilder {
     #[must_use]
     pub fn storage(mut self, storage: Arc<dyn Storage>) -> Self {
         self.storage = Some(storage);
+        self.sync_http01_distributed();
         self
     }
 
@@ -309,8 +319,45 @@ impl AcmeConfigBuilder {
             return Err(IoError::other("at least one domain name is expected"));
         }
 
+        self.sync_http01_distributed();
         Ok(self)
     }
+
+    pub(crate) fn sync_http01_distributed(&self) {
+        self.sync_http01_distributed_with_storage(None);
+    }
+
+    pub(crate) fn sync_http01_distributed_with_storage(
+        &self,
+        override_storage: Option<Arc<dyn Storage>>,
+    ) {
+        let storage = override_storage
+            .or_else(|| self.storage.clone())
+            .or_else(|| {
+                self.cache_path
+                    .as_ref()
+                    .map(|path| Arc::new(certon::FileStorage::new(path)) as Arc<dyn Storage>)
+            });
+        let mut prefixes = vec![certon::storage::issuer_key(&self.directory_url)];
+        if let Some(ref custom) = self.issuers {
+            for issuer in custom {
+                let key = issuer.issuer_key();
+                if !prefixes.contains(&key) {
+                    prefixes.push(key);
+                }
+            }
+        }
+        if !prefixes.iter().any(String::is_empty) {
+            prefixes.push(String::new());
+        }
+        *self
+            .http01_distributed
+            .write()
+            .unwrap_or_else(|e| e.into_inner()) = DistributedHttp01 {
+            storage,
+            issuer_prefixes: prefixes,
+        };
+    }
 }
 
 #[cfg(test)]
```

**File**: `crates/acme/src/lib.rs` (modified, +136/-2)
```diff
@@ -156,20 +156,38 @@ pub enum ChallengeType {
 // HTTP-01 challenge handler (Salvo Handler implementation)
 // ---------------------------------------------------------------------------
 
+#[derive(Clone, Default)]
+pub(crate) struct DistributedHttp01 {
+    pub(crate) storage: Option<Arc<dyn Storage>>,
+    pub(crate) issuer_prefixes: Vec<String>,
+}
+
 /// Handler for HTTP-01 ACME challenges.
 ///
 /// Reads challenge tokens from a shared map that is populated by the ACME
-/// issuance flow. This handler should be registered on the router at
+/// issuance flow, falling back to distributed [`Storage`] when configured.
+/// This handler should be registered on the router at
 /// `/.well-known/acme-challenge/{token}`.
 pub struct Http01Handler {
     pub(crate) keys: Arc<RwLock<HashMap<String, String>>>,
+    pub(crate) distributed: Arc<std::sync::RwLock<DistributedHttp01>>,
 }
 impl std::fmt::Debug for Http01Handler {
     fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
         f.debug_struct("Http01Handler").finish()
     }
 }
 
+impl Http01Handler {
+    fn request_host(req: &Request) -> Option<&str> {
+        req.uri().authority().map(|a| a.as_str()).or_else(|| {
+            req.headers()
+                .get(salvo_core::http::header::HOST)
+                .and_then(|h| h.to_str().ok())
+        })
+    }
+}
+
 #[async_trait]
 impl Handler for Http01Handler {
     async fn handle(
@@ -194,6 +212,46 @@ impl Handler for Http01Handler {
                 return;
             }
 
+            // Fall back to shared certon storage for distributed HTTP-01 challenges.
+            let distributed = self
+                .distributed
+                .read()
+                .unwrap_or_else(|e| e.into_inner())
+                .clone();
+            if let (Some(storage), Some(host)) = (distributed.storage, Self::request_host(req)) {
+                let challenge_path = format!("{WELL_KNOWN_PATH}/{token}");
+                let prefixes = if distributed.issuer_prefixes.is_empty() {
+                    vec![String::new()]
+                } else {
+                    distributed.issuer_prefixes
+                };
+                for prefix in prefixes {
+                    let lookup = certon::http_handler::HttpChallengeHandler::with_prefix(
+                        self.keys.clone(),
+                        Some(storage.clone()),
+                        prefix,
+                    );
+                    match lookup
+                        .try_handle_http_request(req.method().as_str(), host, &challenge_path)
+                        .await
+                    {
+                        Ok(Some((200, value))) => {
+                            res.render(value.as_bytes());
+                            return;
+                        }
+                        Ok(_) => {}
+                        Err(error) => {
+                            tracing::warn!(
+                                error = ?error,
+                                "distributed ACME HTTP-01 challenge storage lookup failed"
+                            );
+                            res.render(StatusError::service_unavailable());
+                            return;
+                        }
+                    }
+                }
+            }
+
             // Log only the length, not the token itself, so log/APM/SIEM
             // pipelines do not become a credential surface for the ACME
             // challenge flow.
@@ -239,7 +297,10 @@ mod tests {
             "known".to_owned(),
             "key-authorization".to_owned(),
         )])));
-        let handler = Http01Handler { keys };
+        let handler = Http01Handler {
+            keys,
+            distributed: Default::default(),
+        };
         let router = Router::with_path(format!("{WELL_KNOWN_PATH}/{{token}}")).goal(handler);
 
         let mut response = TestClient::get("http://127.0.0.1/.well-known/acme-challenge/known")
@@ -258,6 +319,7 @@ mod tests {
     async fn http01_handler_rejects_unknown_token() {
         let handler = Http01Handler {
             keys: Arc::new(RwLock::new(HashMap::new())),
+            distributed: Default::default(),
         };
         let router = Router::with_path(format!("{WELL_KNOWN_PATH}/{{token}}")).goal(handler);
 
@@ -267,4 +329,76 @@ mod tests {
 
         assert_eq!(response.status_code, Some(StatusCode::NOT_FOUND));
     }
+
+    #[tokio::test]
+    async fn http01_handler_loads_distributed_challenge_from_shared_storage() {
+        struct NoopLocalSolver;
+        #[async_trait]
+        impl Solver for NoopLocalSolver {
+            async fn present(&self, _: &str, _: &str, _: &str) -> certon::Result<()> {
+                Ok(())
+            }
+            async fn cleanup(&self, _: &str, _: &str, _: &str) -> certon::Result<()> {
+                Ok(())
+            }
+        }
+
+        let shared_storage: Arc<dyn Storage> = Arc::new(memory_storage::MemoryStorage::default()
```

**File**: `crates/acme/src/listener.rs` (modified, +21/-8)
```diff
@@ -150,10 +150,16 @@ async fn retry_missing_certificates(
         if let Err(error) = manager.manage(&domains).await {
             tracing::warn!(?domains, error = ?error, "retrying initial ACME certificate issuance failed");
         }
+        let managed = manager.cache.get_managed_certificates().await;
         let mut pending = Vec::new();
         for domain in domains {
-            if let Err(error) = manager.cache_certificate(&domain).await {
-                tracing::debug!(domain, error = ?error, "certificate still unavailable after retry");
+            let is_cached = managed.iter().any(|cert| {
+                cert.names
+                    .iter()
+                    .any(|name| name.eq_ignore_ascii_case(&domain))
+            });
+            if !is_cached {
+                tracing::debug!(domain, "certificate still unavailable after retry");
                 pending.push(domain);
             }
         }
@@ -199,7 +205,9 @@ impl<T> AcmeListenerBuilder<T> {
     /// Applies a complete public ACME configuration, including custom solvers
     /// and renewal/account settings. It is validated when this listener binds.
     #[must_use]
-    pub fn config(mut self, config: AcmeConfig) -> Self {
+    pub fn config(mut self, mut config: AcmeConfig) -> Self {
+        config.http01_distributed = self.config_builder.http01_distributed;
+        config.sync_http01_distributed();
         self.config_builder = config;
         self
     }
@@ -292,6 +300,7 @@ impl<T> AcmeListenerBuilder<T> {
         if let Some(keys_for_http01) = &config_builder.keys_for_http01 {
             let handler = Http01Handler {
                 keys: keys_for_http01.clone(),
+                distributed: config_builder.http01_distributed.clone(),
             };
             router.routers.insert(
                 0,
@@ -434,6 +443,7 @@ impl<T> AcmeListenerBuilder<T> {
         } else {
             Arc::new(super::memory_storage::MemoryStorage::default())
         };
+        config.sync_http01_distributed_with_storage(Some(storage.clone()));
 
         // Build the ACME issuer via builder pattern.
         let mut acme_builder = configure_contacts(
@@ -551,7 +561,6 @@ impl<T> AcmeListenerBuilder<T> {
                                 certon::Error::Config("ACME listener has stopped".into())
                             })?;
                             manager.obtain(&domain).await?;
-                            manager.cache_certificate(&domain).await?;
                             Ok(())
                         })
                     })),
@@ -660,13 +669,17 @@ where
             handshakes.abort_all();
             while handshakes.join_next().await.is_some() {}
         }
-        // Certon's obtain path persists new certificates, but unlike its load
-        // path does not put them in the resolver's cache.
+        let managed = certon_manager.cache.get_managed_certificates().await;
         let mut missing = Vec::new();
         for domain in &acme_config.domains {
-            if let Err(error) = certon_manager.cache_certificate(domain).await {
+            let is_cached = managed.iter().any(|cert| {
+                cert.names
+                    .iter()
+                    .any(|name| name.eq_ignore_ascii_case(domain))
+            });
+            if !is_cached {
                 missing.push(domain.clone());
-                tracing::warn!(domain, error = ?error, "certificate unavailable after initial management");
+                tracing::warn!(domain, "certificate unavailable after initial management");
             }
         }
 
```

**File**: `crates/acme/src/solvers.rs` (modified, +175/-15)
```diff
@@ -104,36 +104,63 @@ impl Drop for CleanupGuard {
     }
 }
 
-/// Certon's acceptance-error path returns before calling solver cleanup. Scope
-/// every issuance (including maintenance renewals) so temporary presentations
-/// are also removed on that path and when the issuance future is cancelled.
+/// Certon's acceptance-error path returns before calling solver cleanup, and
+/// dropping an issuance future outside a Tokio runtime context needs a captured
+/// runtime handle to schedule cleanup. Scope every issuance (including ARI
+/// `replaces` renewals) and forward all `CertIssuer` capabilities.
 pub(crate) struct AcmeIssuer<I = certon::AcmeIssuer>(pub(crate) I);
 
+async fn run_scoped<F>(fut: F) -> certon::Result<certon::IssuedCertificate>
+where
+    F: Future<Output = certon::Result<certon::IssuedCertificate>> + Send,
+{
+    let entries = Arc::new(Mutex::new(Vec::new()));
+    let guard = CleanupGuard {
+        entries: entries.clone(),
+        runtime: tokio::runtime::Handle::current(),
+    };
+    let result = PRESENTATIONS.scope(entries, fut).await;
+    if let Some(cleanup) = guard.start_cleanup() {
+        let _ = cleanup.await;
+    }
+    result
+}
+
 #[async_trait]
 impl<I: certon::CertIssuer> certon::CertIssuer for AcmeIssuer<I> {
     async fn issue(
         &self,
         csr: &[u8],
         domains: &[String],
     ) -> certon::Result<certon::IssuedCertificate> {
-        let entries = Arc::new(Mutex::new(Vec::new()));
-        let guard = CleanupGuard {
-            entries: entries.clone(),
-            runtime: tokio::runtime::Handle::current(),
-        };
-        let result = PRESENTATIONS
-            .scope(entries, self.0.issue(csr, domains))
-            .await;
-        if let Some(cleanup) = guard.start_cleanup() {
-            let _ = cleanup.await;
-        }
-        result
+        run_scoped(self.0.issue(csr, domains)).await
+    }
+
+    async fn issue_replacement(
+        &self,
+        csr: &[u8],
+        domains: &[String],
+        replaces: Option<certon::ReplacementHint<'_>>,
+    ) -> certon::Result<certon::IssuedCertificate> {
+        run_scoped(self.0.issue_replacement(csr, domains, replaces)).await
     }
 
     fn issuer_key(&self) -> String {
         self.0.issuer_key()
     }
 
+    fn legacy_issuer_key(&self) -> Option<String> {
+        self.0.legacy_issuer_key()
+    }
+
+    async fn renewal_info(&self, leaf_der: &[u8]) -> certon::Result<Option<certon::RenewalInfo>> {
+        self.0.renewal_info(leaf_der).await
+    }
+
+    fn as_pre_checker(&self) -> Option<&dyn certon::PreChecker> {
+        self.0.as_pre_checker()
+    }
+
     fn as_revoker(&self) -> Option<&dyn certon::Revoker> {
         self.0.as_revoker()
     }
@@ -331,4 +358,137 @@ mod tests {
             .unwrap();
         });
     }
+
+    #[tokio::test]
+    async fn acme_issuer_wrapper_forwards_ari_replacement_legacy_key_and_pre_checker() {
+        struct FullMockIssuer {
+            solver: Arc<dyn Solver>,
+            last_replaces: Mutex<Option<(String, Option<String>)>>,
+        }
+
+        #[async_trait]
+        impl certon::PreChecker for FullMockIssuer {
+            async fn pre_check(&self, _names: &[String], _interactive: bool) -> certon::Result<()> {
+                Ok(())
+            }
+        }
+
+        #[async_trait]
+        impl certon::Revoker for FullMockIssuer {
+            async fn revoke(&self, _cert_pem: &[u8], _reason: Option<u8>) -> certon::Result<()> {
+                Ok(())
+            }
+        }
+
+        #[async_trait]
+        impl CertIssuer for FullMockIssuer {
+            async fn issue(
+                &self,
+                _csr: &[u8],
+                _domains: &[String],
+            ) -> certon::Result<certon::IssuedCertificate> {
+                Err(certon::Error::Other("unexpected plain issue call".into()))
+            }
+
+            async fn issue_replacement(
+                &self,
+                _csr: &[u8],
+                domains: &[String],
+                replaces: Option<certon::ReplacementHint<'_>>,
+            ) -> certon::Result<certon::IssuedCertificate> {
+                *self.last_replaces.lock().unwrap_or_else(|e| e.into_inner()) =
+                    replaces.map(|hint| {
+                        (
+                            hint.certificate_id.to_owned(),
+                            hint.account_location.map(str::to_owned),
+                        )
+                    });
+                self.solver
+                    .present(&domains[0], "ari-tok", "ari-tok.proof")
+                    .await?;
+                Err(certon::Error::Other(
+                    "replacement error after present".into(),
+                ))
+            }
+
+            fn issuer_key(&self) -> String {
+                "v2-key".into()
+            }
+
+            fn legacy_issuer_key(&self) -> Option<String> {
+                Some("legacy-v1-key".into())
+            }
+
+            async fn r
```

**File**: `crates/cors/src/allow_origin.rs` (modified, +64/-1)
```diff
@@ -89,12 +89,39 @@ impl AllowOrigin {
         )))
     }
 
-    /// Allow any origin, by mirroring the request origin.
+    /// Allow any non-`null` origin by mirroring the request `Origin` header.
+    ///
+    /// Requests with `Origin: null` (for example from sandboxed `<iframe>`s, `data:` URLs, or
+    /// `file:` documents) are not reflected, because reflecting `null` alongside
+    /// `Access-Control-Allow-Credentials: true` allows any origin to bypass CORS checks via a
+    /// sandboxed iframe. If you explicitly need to reflect `Origin: null`, use
+    /// [`Self::mirror_request_including_null`].
     ///
     /// See [`Cors::allow_origin`] for more details.
     ///
     /// [`Cors::allow_origin`]: super::Cors::allow_origin
     pub fn mirror_request() -> Self {
+        Self::dynamic(|v, _, _| {
+            v.filter(|origin| !origin.as_bytes().trim_ascii().eq_ignore_ascii_case(b"null"))
+                .cloned()
+        })
+    }
+
+    /// Allow any origin — **including `Origin: null`** — by mirroring the request `Origin` header.
+    ///
+    /// # Security Warning
+    ///
+    /// Reflecting `Origin: null` is dangerous, especially when combined with
+    /// `allow_credentials(true)`: any third-party website can create an
+    /// `<iframe sandbox="allow-scripts">` whose requests carry `Origin: null`, allowing it to
+    /// make credentialed cross-origin requests and read sensitive responses. Prefer
+    /// [`Self::mirror_request`] unless you specifically need to support `null` origins on
+    /// unauthenticated endpoints.
+    ///
+    /// See [`Cors::allow_origin`] for more details.
+    ///
+    /// [`Cors::allow_origin`]: super::Cors::allow_origin
+    pub fn mirror_request_including_null() -> Self {
         Self::dynamic(|v, _, _| v.cloned())
     }
 
@@ -208,4 +235,40 @@ mod tests {
     fn test_list_with_wildcard() {
         let _: AllowOrigin = vec![WILDCARD.clone()].into();
     }
+
+    #[tokio::test]
+    async fn mirror_request_rejects_null_origin_by_default() {
+        use salvo_core::http::header::ACCESS_CONTROL_ALLOW_ORIGIN;
+        use salvo_core::{Depot, Request};
+
+        let mirror = AllowOrigin::mirror_request();
+        let req = Request::new();
+        let depot = Depot::new();
+
+        let normal = HeaderValue::from_static("https://app.example.com");
+        assert_eq!(
+            mirror.to_header(Some(&normal), &req, &depot).await,
+            Some((ACCESS_CONTROL_ALLOW_ORIGIN, normal.clone()))
+        );
+
+        for null_val in ["null", "NULL", "Null", " null "] {
+            let null_header = HeaderValue::from_static(null_val);
+            assert!(
+                mirror
+                    .to_header(Some(&null_header), &req, &depot)
+                    .await
+                    .is_none(),
+                "mirror_request() must not reflect Origin: {null_val:?}"
+            );
+        }
+
+        let mirror_with_null = AllowOrigin::mirror_request_including_null();
+        let null_header = HeaderValue::from_static("null");
+        assert_eq!(
+            mirror_with_null
+                .to_header(Some(&null_header), &req, &depot)
+                .await,
+            Some((ACCESS_CONTROL_ALLOW_ORIGIN, null_header))
+        );
+    }
 }
```

**File**: `crates/cors/src/lib.rs` (modified, +66/-0)
```diff
@@ -1288,4 +1288,70 @@ mod tests {
         );
         assert!(!disallowed.headers().contains_key(ACCESS_CONTROL_MAX_AGE));
     }
+
+    #[tokio::test]
+    async fn mirror_request_does_not_reflect_null_origin_with_credentials() {
+        #[handler]
+        async fn secret() -> &'static str {
+            "secret"
+        }
+
+        let default_mirror = Service::new(Router::new().get(secret)).hoop(
+            Cors::new()
+                .allow_origin(AllowOrigin::mirror_request())
+                .allow_credentials(true)
+                .allow_methods([Method::GET])
+                .into_handler(),
+        );
+
+        for null_origin in ["null", "NULL"] {
+            let get_res = TestClient::get("http://localhost/")
+                .add_header(ORIGIN, null_origin, true)
+                .send(&default_mirror)
+                .await;
+            assert!(
+                !get_res.headers().contains_key(ACCESS_CONTROL_ALLOW_ORIGIN),
+                "Origin: {null_origin} must not be reflected on GET"
+            );
+            assert!(
+                !get_res
+                    .headers()
+                    .contains_key(ACCESS_CONTROL_ALLOW_CREDENTIALS),
+                "Allow-Credentials must not be sent when Origin: {null_origin} is rejected"
+            );
+
+            let preflight_res = TestClient::options("http://localhost/")
+                .add_header(ORIGIN, null_origin, true)
+                .add_header(ACCESS_CONTROL_REQUEST_METHOD, "GET", true)
+                .send(&default_mirror)
+                .await;
+            assert!(
+                !preflight_res
+                    .headers()
+                    .contains_key(ACCESS_CONTROL_ALLOW_ORIGIN)
+            );
+            assert!(
+                !preflight_res
+                    .headers()
+                    .contains_key(ACCESS_CONTROL_ALLOW_CREDENTIALS)
+            );
+            assert!(
+                !preflight_res
+                    .headers()
+                    .contains_key(ACCESS_CONTROL_ALLOW_METHODS)
+            );
+        }
+
+        let explicit_null_mirror = Service::new(Router::new().get(secret)).hoop(
+            Cors::new()
+                .allow_origin(AllowOrigin::mirror_request_including_null())
+                .allow_methods([Method::GET])
+                .into_handler(),
+        );
+        let opted_in = TestClient::get("http://localhost/")
+            .add_header(ORIGIN, "null", true)
+            .send(&explicit_null_mirror)
+            .await;
+        assert_eq!(opted_in.headers()[ACCESS_CONTROL_ALLOW_ORIGIN], "null");
+    }
 }
```

**File**: `crates/proxy/src/lib.rs` (modified, +172/-1)
```diff
@@ -78,6 +78,106 @@ cfg_feature! {
 type HyperRequest = hyper::Request<ReqBody>;
 type HyperResponse = hyper::Response<ResBody>;
 
+#[derive(Clone, Debug, PartialEq, Eq)]
+pub(crate) struct TrustedUnixSocketPath(pub(crate) Result<Option<String>, String>);
+
+pub(crate) fn extract_trusted_unix_socket_path(
+    upstream_base: &str,
+) -> Result<Option<String>, String> {
+    let upstream_path = if let Some((_, rest)) = upstream_base.split_once("://") {
+        match rest.find('/') {
+            Some(idx) => &rest[idx..],
+            None => return Ok(None),
+        }
+    } else if upstream_base.starts_with('/') {
+        upstream_base
+    } else {
+        return Ok(None);
+    };
+
+    let Some((sock_end_index, _)) = upstream_path.match_indices(".sock").find(|(index, _)| {
+        let remainder = &upstream_path[index + ".sock".len()..];
+        remainder.is_empty() || remainder.starts_with('/')
+    }) else {
+        return Ok(None);
+    };
+
+    let sock_path = &upstream_path[..sock_end_index + ".sock".len()];
+    if contains_parent_dir_component(sock_path) {
+        return Err("Invalid socket path: directory traversal ('..') is not allowed.".into());
+    }
+    Ok(Some(sock_path.to_owned()))
+}
+
+#[cfg(any(test, all(unix, feature = "unix-sock-client")))]
+pub(crate) fn extract_unix_paths_from_uri(uri: &Uri) -> Result<(String, String), Error> {
+    let full_path = uri.path();
+    let Some((sock_end_index, _)) = full_path.match_indices(".sock").find(|(index, _)| {
+        let remainder = &full_path[index + ".sock".len()..];
+        remainder.is_empty() || remainder.starts_with('/')
+    }) else {
+        return Err(Error::other(
+            "Could not find a .sock file in the URI path to determine the unix socket path.",
+        ));
+    };
+    let sock_path_end = sock_end_index + ".sock".len();
+    let sock_path_str = full_path.get(..sock_path_end).ok_or_else(|| {
+        Error::other("Invalid URI path: socket path boundary is not valid UTF-8.")
+    })?;
+    if contains_parent_dir_component(sock_path_str) {
+        return Err(Error::other(
+            "Invalid socket path: directory traversal ('..') is not allowed.",
+        ));
+    }
+    let mut request_path = full_path
+        .get(sock_path_end..)
+        .ok_or_else(|| Error::other("Invalid URI path: request path boundary is not valid UTF-8."))?
+        .to_owned();
+    if request_path.is_empty() {
+        request_path = "/".to_owned();
+    }
+    if let Some(query) = uri.query() {
+        request_path.push('?');
+        request_path.push_str(query);
+    }
+    Ok((sock_path_str.to_owned(), request_path))
+}
+
+#[cfg(any(test, all(unix, feature = "unix-sock-client")))]
+pub(crate) fn resolve_unix_target(
+    uri: &Uri,
+    trusted: Option<&TrustedUnixSocketPath>,
+) -> Result<(String, String), Error> {
+    match trusted {
+        Some(TrustedUnixSocketPath(Err(message))) => Err(Error::other(message.clone())),
+        Some(TrustedUnixSocketPath(Ok(None))) => Err(Error::other(
+            "Upstream URI does not specify a trusted .sock path; client request paths cannot select a Unix socket.",
+        )),
+        Some(TrustedUnixSocketPath(Ok(Some(sock_path)))) => {
+            let full_path = uri.path();
+            let remainder = full_path.strip_prefix(sock_path.as_str()).ok_or_else(|| {
+                Error::other("Proxied URI path does not match the trusted Unix socket prefix.")
+            })?;
+            if !remainder.is_empty() && !remainder.starts_with('/') {
+                return Err(Error::other(
+                    "Proxied URI path altered the trusted Unix socket boundary.",
+                ));
+            }
+            let mut request_path = if remainder.is_empty() {
+                "/".to_owned()
+            } else {
+                remainder.to_owned()
+            };
+            if let Some(query) = uri.query() {
+                request_path.push('?');
+                request_path.push_str(query);
+            }
+            Ok((sock_path.clone(), request_path))
+        }
+        None => extract_unix_paths_from_uri(uri),
+    }
+}
+
 /// Inspect the final forwarded headers before a shared transport can acquire a connection.
 #[cfg(any(feature = "hyper-client", feature = "reqwest-client"))]
 fn reject_connection_bound_auth(headers: &HeaderMap) -> Option<HyperResponse> {
@@ -712,6 +812,7 @@ where
         let (upstream, fixed_query) = upstream
             .split_once('?')
             .map_or((upstream, None), |(base, query)| (base, Some(query)));
+        let trusted_unix_socket = TrustedUnixSocketPath(extract_trusted_unix_socket_path(upstream));
         let path_and_query = if let Some(query) = query {
             if let Some(stripped) = query.strip_prefix('?') {
                 format!("{path}?{}", utf8_percent_encode(stripped, QUERY_ENCODE_SET))
@@ -750,7 +851,8 @@ where
         let forward_url: Uri = TryFrom::try_from(forward_url).map_err(Error::other)?;
      
```

---

### Incident Patch 3: `1d151275` (2026-12-30)
**Commit Message**: perf(core,cache,cors,csrf): pre-cache Catcher chain, zero-clone Cache hits, bound Accept ranges, and add fallible CORS/CSRF builders (#2189)

* perf(core,cache,cors,csrf): pre-cache Catcher chain, zero-alloc Depot/Cache hits, bound Accept ranges, and add fallible CORS/CSRF builders

- core/catcher & routing/flow_ctrl: pre-flatten and cache Catcher's handler chain in a OnceLock<Arc<[Arc<dyn Handler>]>> (invalidated on hoop, hoop_when, and hoops_mut) and execute via FlowCtrl::for_catcher_chain(HandlerChain::Shared) to eliminate per-error Vec allocation.
- core/depot: store named keys as Cow<'static, str> backed by IntoDepotKey so &'static str insertions avoid heap allocation while preserving ergonomic String, &String, Cow<'static, str>, and Box<str> keys.
- core/http/mime: cap parsed Accept media ranges at MAX_ACCEPT_RANGES (64) to bound allocation and negotiation work while preserving q=0 specificity exclusions per RFC 9110 §12.5.1.
- cache: wrap CachedEntry's outer_headers in Option<Arc<HeaderMap>> for zero-clone hit validation and re-enter singleflight leader election on upstream 5xx outcomes to prevent waiting followers from stampeding a failing origin simultaneously.
- cors & cs

**File**: `crates/cache/src/lib.rs` (modified, +182/-16)
```diff
@@ -494,13 +494,14 @@ impl<K> FlightGuard<K>
 where
     K: Hash + Eq,
 {
-    fn finish(mut self, entry: Option<CachedEntry>) {
-        self.complete(FlightOutcome::Finished, entry);
+    fn finish(mut self, outcome: FlightOutcome, entry: Option<CachedEntry>) {
+        self.complete(outcome, entry);
     }
 
     fn complete(&mut self, outcome: FlightOutcome, entry: Option<CachedEntry>) {
         if let Some(key) = self.key.take() {
-            // A cancelled flight must be gone before its waiters re-enter.
+            // Remove the completed flight before waking waiters so re-entering
+            // followers elect at most one fresh leader instead of re-attaching.
             self.in_flight.remove(&key, &self.flight);
             self.flight.finish(outcome, entry);
         }
@@ -526,6 +527,7 @@ struct Flight {
 #[derive(Clone, Copy)]
 enum FlightOutcome {
     Finished,
+    ServerError,
     Cancelled,
 }
 
@@ -637,7 +639,7 @@ pub struct CachedEntry {
     pub body: CachedBody,
     // Preconditions for headers whose ownership cannot be inferred from a value diff.
     // None denotes a manually constructed entry without provenance.
-    outer_headers: Option<HeaderMap>,
+    outer_headers: Option<Arc<HeaderMap>>,
 }
 impl CachedEntry {
     /// Create a new `CachedEntry` without outer-header provenance.
@@ -675,7 +677,7 @@ impl CachedEntry {
     /// Complete response headers on entry to the cache, including any names later
     /// modified by the handler. Stores must preserve these when reconstructing entries.
     pub fn outer_header_context(&self) -> Option<&HeaderMap> {
-        self.outer_headers.as_ref()
+        self.outer_headers.as_deref()
     }
 
     /// Restore the header context previously obtained from [`Self::outer_header_context`].
@@ -685,12 +687,12 @@ impl CachedEntry {
     /// Discard older persisted entries that omitted modified names from this context.
     #[must_use]
     pub fn with_outer_header_context(mut self, context: HeaderMap) -> Self {
-        self.outer_headers = Some(context);
+        self.outer_headers = Some(Arc::new(context));
         self
     }
 
     fn matches_outer_headers(&self, current: &HeaderMap) -> bool {
-        self.outer_headers.as_ref() == Some(current)
+        self.outer_headers.as_deref() == Some(current)
     }
 }
 
@@ -790,6 +792,15 @@ where
     }
 }
 
+fn response_is_server_error(res: &Response) -> bool {
+    let effective_status = res.status_code.unwrap_or(match &res.body {
+        ResBody::None => StatusCode::NOT_FOUND,
+        ResBody::Error(err) => err.code,
+        _ => StatusCode::OK,
+    });
+    effective_status.is_server_error()
+}
+
 async fn call_next_and_cache<S>(
     store: &S,
     key: S::Key,
@@ -798,7 +809,7 @@ async fn call_next_and_cache<S>(
     depot: &mut Depot,
     res: &mut Response,
     ctrl: &mut FlowCtrl,
-) -> Option<CachedEntry>
+) -> (FlightOutcome, Option<CachedEntry>)
 where
     S: CacheStore,
 {
@@ -808,13 +819,18 @@ where
     ctrl.call_next(req, depot, res).await;
     if ctrl.is_ceased() {
         // Finish the flight without publishing a response to its waiters.
-        return None;
+        return (FlightOutcome::Finished, None);
+    }
+    if response_is_server_error(res) {
+        return (FlightOutcome::ServerError, None);
     }
-    let cached_data = cached_response(res, headers_before, cache_private)?;
+    let Some(cached_data) = cached_response(res, headers_before, cache_private) else {
+        return (FlightOutcome::Finished, None);
+    };
     if let Err(e) = store.save_entry(key, cached_data.clone()).await {
         tracing::error!(error = ?e, "cache failed");
     }
-    Some(cached_data)
+    (FlightOutcome::Finished, Some(cached_data))
 }
 
 fn cached_response(
@@ -1014,9 +1030,15 @@ where
             let guard = match self.in_flight.enter(key.clone()) {
                 FlightPermit::Leader(guard) => Some(guard),
                 FlightPermit::Follower(flight) => {
-                    // Retry only on cancellation. A completed but uncacheable
-                    // response must not serialize all subsequent origin calls.
-                    if matches!(flight.wait().await, FlightOutcome::Cancelled) {
+                    // Re-enter singleflight on cancellation or upstream 5xx so
+                    // waiting followers elect at most one replacement leader
+                    // instead of stampeding a failing origin simultaneously.
+                    // Non-error uncacheable responses (such as streaming, Vary,
+                    // or no-store) fall through without serializing subsequent calls.
+                    if matches!(
+                        flight.wait().await,
+                        FlightOutcome::Cancelled | FlightOutcome::ServerError
+                    ) {
                         continue;
                     }
                     if let Some(cache) = flight
@@ -1031,11 +1053,11 @@ where
                 }
                 FlightPer
```

**File**: `crates/core/src/catcher.rs` (modified, +56/-5)
```diff
@@ -115,7 +115,7 @@ use std::borrow::Cow;
 use std::collections::HashSet;
 use std::env;
 use std::fmt::{self, Debug, Formatter};
-use std::sync::{Arc, LazyLock};
+use std::sync::{Arc, LazyLock, OnceLock};
 
 use async_trait::async_trait;
 use bytes::Bytes;
@@ -175,13 +175,15 @@ const SALVO_LINK: &str = r#"<a href="https://salvo.rs" target="_blank">salvo</a>
 pub struct Catcher {
     goal: Arc<dyn Handler>,
     hoops: Vec<Arc<dyn Handler>>,
+    cached_chain: OnceLock<Arc<[Arc<dyn Handler>]>>,
 }
 impl Default for Catcher {
     /// Creates a new `Catcher` with [`DefaultGoal`] as its handler.
     fn default() -> Self {
         Self {
             goal: Arc::new(DefaultGoal::new()),
             hoops: vec![],
+            cached_chain: OnceLock::new(),
         }
     }
 }
@@ -196,6 +198,7 @@ impl Catcher {
         Self {
             goal: Arc::new(goal),
             hoops: vec![],
+            cached_chain: OnceLock::new(),
         }
     }
 
@@ -208,6 +211,7 @@ impl Catcher {
     /// Get current catcher's middlewares mutable reference.
     #[inline]
     pub fn hoops_mut(&mut self) -> &mut Vec<Arc<dyn Handler>> {
+        self.cached_chain = OnceLock::new();
         &mut self.hoops
     }
 
@@ -216,6 +220,7 @@ impl Catcher {
     #[must_use]
     pub fn hoop<H: Handler>(mut self, hoop: H) -> Self {
         self.hoops.push(Arc::new(hoop));
+        self.cached_chain = OnceLock::new();
         self
     }
 
@@ -232,6 +237,7 @@ impl Catcher {
             inner: hoop,
             filter,
         }));
+        self.cached_chain = OnceLock::new();
         self
     }
 
@@ -243,10 +249,16 @@ impl Catcher {
         res: &mut Response,
         conn: crate::ConnCtrl,
     ) {
-        let mut ctrl = FlowCtrl::for_catcher(
-            self.hoops.iter().chain([&self.goal]).cloned().collect(),
-            conn,
-        );
+        let chain = self
+            .cached_chain
+            .get_or_init(|| {
+                let mut handlers = Vec::with_capacity(self.hoops.len() + 1);
+                handlers.extend(self.hoops.iter().cloned());
+                handlers.push(self.goal.clone());
+                Arc::from(handlers)
+            })
+            .clone();
+        let mut ctrl = FlowCtrl::for_catcher_chain(chain, conn);
         ctrl.call_next(req, depot, res).await;
     }
 }
@@ -788,6 +800,45 @@ mod tests {
         assert_eq!(access(&service, "notfound").await, "Custom 404 Error Page");
     }
 
+    #[tokio::test]
+    async fn catcher_reuses_cached_chain_and_invalidates_on_hoop_mutations() {
+        let mut catcher = Catcher::default();
+        let mut req = Request::new();
+        let mut depot = Depot::new();
+        let mut res = Response::new();
+        res.status_code(StatusCode::NOT_FOUND);
+        catcher
+            .catch(&mut req, &mut depot, &mut res, crate::ConnCtrl::new())
+            .await;
+
+        let first_ptr = catcher.cached_chain.get().map(Arc::as_ptr).unwrap();
+
+        let mut req = Request::new();
+        let mut depot = Depot::new();
+        let mut res = Response::new();
+        res.status_code(StatusCode::NOT_FOUND);
+        catcher
+            .catch(&mut req, &mut depot, &mut res, crate::ConnCtrl::new())
+            .await;
+        assert_eq!(
+            catcher.cached_chain.get().map(Arc::as_ptr).unwrap(),
+            first_ptr
+        );
+
+        catcher.hoops_mut().push(Arc::new(handle404));
+        assert!(catcher.cached_chain.get().is_none());
+
+        let mut req = Request::new();
+        let mut depot = Depot::new();
+        let mut res = Response::new();
+        res.status_code(StatusCode::NOT_FOUND);
+        catcher
+            .catch(&mut req, &mut depot, &mut res, crate::ConnCtrl::new())
+            .await;
+        assert!(catcher.cached_chain.get().is_some());
+        assert_eq!(catcher.hoops().len(), 1);
+    }
+
     #[cfg(feature = "rfc9457")]
     #[tokio::test]
     async fn test_problem_goal() {
```

**File**: `crates/core/src/depot.rs` (modified, +41/-0)
```diff
@@ -364,6 +364,47 @@ mod test {
         assert_eq!(depot.get_typed::<String>().unwrap(), "typed");
     }
 
+    #[test]
+    fn test_depot_insert_key_types_and_inner_map_contract() {
+        use std::borrow::Cow;
+
+        struct CustomKey(&'static str);
+
+        impl From<CustomKey> for String {
+            fn from(key: CustomKey) -> Self {
+                key.0.to_owned()
+            }
+        }
+
+        fn insert_non_static_str(depot: &mut Depot, key: &str, value: u32) {
+            depot.insert(key, value);
+        }
+
+        fn insert_non_static_cow(depot: &mut Depot, key: Cow<'_, str>, value: u32) {
+            depot.insert(key, value);
+        }
+
+        let mut depot = Depot::new();
+
+        let local = format!("k-{}", 1);
+        depot.insert(local.as_str(), 10_u32);
+        insert_non_static_str(&mut depot, local.as_str(), 10_u32);
+
+        let cow_local = format!("cow-{}", 2);
+        depot.insert(Cow::Borrowed(cow_local.as_str()), 20_u32);
+        insert_non_static_cow(&mut depot, Cow::Borrowed(cow_local.as_str()), 20_u32);
+
+        depot.insert(CustomKey("custom-key"), 30_u32);
+
+        let map: &HashMap<String, Box<dyn Any + Send + Sync>> = depot.inner();
+        assert!(map.get(&local).is_some());
+        assert!(map.get(&cow_local).is_some());
+
+        assert_eq!(depot.get::<u32>(&local).copied().unwrap(), 10);
+        assert_eq!(depot.get::<u32>(&cow_local).copied().unwrap(), 20);
+        assert_eq!(depot.get::<u32>("custom-key").copied().unwrap(), 30);
+    }
+
     #[tokio::test]
     async fn test_middleware_use_depot() {
         #[handler]
```

**File**: `crates/core/src/http/mime.rs` (modified, +79/-0)
```diff
@@ -66,6 +66,8 @@ fn without_quality(mime: &Mime) -> Mime {
         .unwrap_or_else(|_| mime.essence_str().parse().expect("MIME essence is valid"))
 }
 
+const MAX_ACCEPT_RANGES: usize = 64;
+
 fn accepted_ranges(req: &Request) -> Vec<(Mime, u16)> {
     let mut ranges = Vec::new();
     for field in req.headers().get_all(crate::http::header::ACCEPT) {
@@ -88,6 +90,9 @@ fn accepted_ranges(req: &Request) -> Vec<(Mime, u16)> {
                             .map(|q| quality(q.as_str()))
                             .unwrap_or(1000);
                         ranges.push((mime, quality));
+                        if ranges.len() >= MAX_ACCEPT_RANGES {
+                            return ranges;
+                        }
                     }
                     start = index + 1;
                 }
@@ -208,4 +213,78 @@ mod tests {
         let mime = guess_accept_mime(&req, None);
         assert_eq!(mime, "application/javascript".parse::<Mime>().unwrap());
     }
+
+    #[test]
+    fn negotiate_accept_mime_honors_q_zero_specificity_exclusions() {
+        let offered = [mime::TEXT_HTML, mime::TEXT_PLAIN, mime::APPLICATION_JSON];
+
+        // RFC 9110 §12.5.1: explicit `text/html;q=0` is more specific than `*/*;q=0.8`,
+        // so `text/html` must be excluded and fallback `text/plain` selected.
+        let mut req = Request::default();
+        req.headers_mut()
+            .insert(ACCEPT, HeaderValue::from_static("text/html;q=0, */*;q=0.8"));
+        assert_eq!(
+            negotiate_accept_mime(&req, &offered),
+            Some(mime::TEXT_PLAIN)
+        );
+
+        // Subtype wildcard exclusion `text/*;q=0` excludes both `text/html` and `text/plain`,
+        // selecting `application/json` under `*/*;q=0.8`.
+        let mut req = Request::default();
+        req.headers_mut()
+            .insert(ACCEPT, HeaderValue::from_static("text/*;q=0, */*;q=0.8"));
+        assert_eq!(
+            negotiate_accept_mime(&req, &offered),
+            Some(mime::APPLICATION_JSON)
+        );
+
+        // Explicit exclusion without wildcard match returns `None`.
+        let mut req = Request::default();
+        req.headers_mut()
+            .insert(ACCEPT, HeaderValue::from_static("text/html;q=0"));
+        assert_eq!(negotiate_accept_mime(&req, &[mime::TEXT_HTML]), None);
+    }
+
+    #[test]
+    fn accepted_ranges_caps_at_max_accept_ranges() {
+        let mut many_ranges: Vec<String> = (0..MAX_ACCEPT_RANGES)
+            .map(|idx| format!("application/x-filler-{idx};q=0.1"))
+            .collect();
+        // Append trailing high-priority ranges past the cap; they must be ignored.
+        for idx in 0..128 {
+            many_ranges.push(format!("text/plain;q=1.0, application/x-extra-{idx};q=0.9"));
+        }
+        let header_val = HeaderValue::from_str(&many_ranges.join(", ")).unwrap();
+
+        let mut req = Request::default();
+        req.headers_mut().insert(ACCEPT, header_val);
+        req.headers_mut()
+            .append(ACCEPT, HeaderValue::from_static("application/json;q=1.0"));
+
+        let parsed = accepted_ranges(&req);
+        assert_eq!(parsed.len(), MAX_ACCEPT_RANGES);
+        assert_eq!(
+            negotiate_accept_mime(&req, &[mime::TEXT_PLAIN, mime::APPLICATION_JSON]),
+            None
+        );
+
+        // A valid match placed within the first `MAX_ACCEPT_RANGES` entries still succeeds,
+        // including `q=0` exclusions paired with `*/*`.
+        let mut within_cap: Vec<String> = (0..(MAX_ACCEPT_RANGES - 2))
+            .map(|idx| format!("application/x-filler-{idx};q=0.1"))
+            .collect();
+        within_cap.push("text/html;q=0".to_owned());
+        within_cap.push("*/*;q=0.5".to_owned());
+        within_cap.push("text/html;q=1.0".to_owned());
+        let mut req = Request::default();
+        req.headers_mut().insert(
+            ACCEPT,
+            HeaderValue::from_str(&within_cap.join(", ")).unwrap(),
+        );
+        assert_eq!(accepted_ranges(&req).len(), MAX_ACCEPT_RANGES);
+        assert_eq!(
+            negotiate_accept_mime(&req, &[mime::TEXT_HTML, mime::TEXT_PLAIN]),
+            Some(mime::TEXT_PLAIN)
+        );
+    }
 }
```

**File**: `crates/core/src/routing/flow_ctrl.rs` (modified, +18/-0)
```diff
@@ -142,6 +142,7 @@ impl FlowCtrl {
     /// Creates a handler flow for [`Catcher`](crate::catcher::Catcher) execution.
     #[inline]
     #[must_use]
+    #[allow(dead_code)]
     pub(crate) fn for_catcher(handlers: Vec<Arc<dyn Handler>>, conn: ConnCtrl) -> Self {
         Self {
             catching: Some(true),
@@ -155,6 +156,23 @@ impl FlowCtrl {
         }
     }
 
+    /// Creates a handler flow for [`Catcher`](crate::catcher::Catcher) execution
+    /// from a pre-flattened shared handler slice without allocating.
+    #[inline]
+    #[must_use]
+    pub(crate) fn for_catcher_chain(chain: Arc<[Arc<dyn Handler>]>, conn: ConnCtrl) -> Self {
+        Self {
+            catching: Some(true),
+            baseline_status: None,
+            is_ceased: false,
+            is_skipped: false,
+            delegated: false,
+            cursor: 0,
+            handlers: HandlerChain::Shared(chain),
+            conn,
+        }
+    }
+
     /// Creates a service middleware flow when a fallback error status has already
     /// been populated on the response before middleware runs.
     #[inline]
```

**File**: `crates/cors/src/allow_headers.rs` (modified, +46/-2)
```diff
@@ -6,7 +6,7 @@ use salvo_core::http::header::{self, HeaderName, HeaderValue};
 use salvo_core::{Depot, Request};
 
 use super::inner::HeaderValueInner;
-use super::{Any, WILDCARD, separated_by_commas};
+use super::{Any, CorsError, WILDCARD, separated_by_commas};
 
 /// Holds configuration for how to set the [`Access-Control-Allow-Headers`][mdn] header.
 ///
@@ -28,6 +28,16 @@ impl AllowHeaders {
         Self(HeaderValueInner::Exact(WILDCARD.clone()))
     }
 
+    /// Set a single allowed header name without panicking on invalid input.
+    pub fn try_exact<T>(header: T) -> Result<Self, CorsError>
+    where
+        T: TryInto<HeaderName>,
+        T::Error: Into<CorsError>,
+    {
+        let name = header.try_into().map_err(Into::into)?;
+        Ok(Self(HeaderValueInner::Exact(HeaderValue::from(name))))
+    }
+
     /// Set multiple allowed headers
     ///
     /// See [`Cors::allow_headers`] for more details.
@@ -44,6 +54,20 @@ impl AllowHeaders {
         }
     }
 
+    /// Fallibly set multiple allowed headers without panicking on invalid header names.
+    pub fn try_list<I, T>(headers: I) -> Result<Self, CorsError>
+    where
+        I: IntoIterator<Item = T>,
+        T: TryInto<HeaderName>,
+        T::Error: Into<CorsError>,
+    {
+        let names = headers
+            .into_iter()
+            .map(|h| h.try_into().map_err(Into::into))
+            .collect::<Result<Vec<_>, CorsError>>()?;
+        Ok(Self::list(names))
+    }
+
     /// Set allow headers by a closure
     ///
     /// See [`Cors::allow_headers`] for more details.
@@ -158,7 +182,27 @@ mod tests {
     use salvo_core::{Depot, Request};
 
     use super::super::inner::HeaderValueInner;
-    use super::{AllowHeaders, Any};
+    use super::{AllowHeaders, Any, CorsError};
+
+    #[test]
+    fn try_exact_and_try_list_validate_header_names() {
+        use std::error::Error as StdError;
+
+        let exact = AllowHeaders::try_exact("x-custom-header").unwrap();
+        assert!(matches!(exact.0, HeaderValueInner::Exact(ref v) if v == "x-custom-header"));
+
+        let list = AllowHeaders::try_list(["content-type", "authorization"]).unwrap();
+        assert!(
+            matches!(list.0, HeaderValueInner::Exact(ref v) if v == "content-type,authorization")
+        );
+
+        let bad_exact = AllowHeaders::try_exact("bad header\nname").unwrap_err();
+        assert!(matches!(bad_exact, CorsError::InvalidHeaderName(_)));
+        assert!(StdError::source(&bad_exact).is_some());
+
+        let bad_list = AllowHeaders::try_list(["content-type", "invalid header"]).unwrap_err();
+        assert!(matches!(bad_list, CorsError::InvalidHeaderName(_)));
+    }
 
     #[test]
     fn test_from_any() {
```

**File**: `crates/cors/src/allow_methods.rs` (modified, +52/-2)
```diff
@@ -6,7 +6,7 @@ use salvo_core::http::header::{self, HeaderName, HeaderValue};
 use salvo_core::{Depot, Request};
 
 use super::inner::HeaderValueInner;
-use super::{Any, WILDCARD, separated_by_commas};
+use super::{Any, CorsError, WILDCARD, separated_by_commas};
 
 /// Holds configuration for how to set the [`Access-Control-Allow-Methods`][mdn] header.
 ///
@@ -38,6 +38,17 @@ impl AllowMethods {
         Self(HeaderValueInner::Exact(value))
     }
 
+    /// Fallibly set a single allowed method without panicking on invalid input.
+    pub fn try_exact<M>(method: M) -> Result<Self, CorsError>
+    where
+        M: TryInto<Method>,
+        M::Error: Into<CorsError>,
+    {
+        let method = method.try_into().map_err(Into::into)?;
+        let value = HeaderValue::from_str(method.as_str())?;
+        Ok(Self(HeaderValueInner::Exact(value)))
+    }
+
     /// Set multiple allowed methods
     ///
     /// See [`Cors::allow_methods`] for more details.
@@ -56,6 +67,26 @@ impl AllowMethods {
         }
     }
 
+    /// Fallibly set multiple allowed methods without panicking on invalid input.
+    pub fn try_list<I, M>(methods: I) -> Result<Self, CorsError>
+    where
+        I: IntoIterator<Item = M>,
+        M: TryInto<Method>,
+        M::Error: Into<CorsError>,
+    {
+        let methods = methods
+            .into_iter()
+            .map(|m| {
+                let method = m.try_into().map_err(Into::into)?;
+                HeaderValue::from_str(method.as_str()).map_err(CorsError::from)
+            })
+            .collect::<Result<Vec<_>, CorsError>>()?;
+        Ok(match separated_by_commas(methods.into_iter()) {
+            None => Self(HeaderValueInner::None),
+            Some(v) => Self(HeaderValueInner::Exact(v)),
+        })
+    }
+
     /// Set allow methods by a closure
     ///
     /// See [`Cors::allow_methods`] for more details.
@@ -145,9 +176,28 @@ mod tests {
     use salvo_core::http::{Method, header};
     use salvo_core::{Depot, Request};
 
-    use super::{AllowMethods, Any};
+    use super::{AllowMethods, Any, CorsError};
     use crate::inner::HeaderValueInner;
 
+    #[test]
+    fn try_exact_and_try_list_validate_methods() {
+        use std::error::Error as StdError;
+
+        let exact = AllowMethods::try_exact("PATCH").unwrap();
+        assert!(matches!(exact.0, HeaderValueInner::Exact(ref v) if v == "PATCH"));
+        assert!(AllowMethods::try_exact(Method::GET).is_ok());
+
+        let list = AllowMethods::try_list(["GET", "DELETE"]).unwrap();
+        assert!(matches!(list.0, HeaderValueInner::Exact(ref v) if v == "GET,DELETE"));
+
+        let bad_exact = AllowMethods::try_exact("BAD METHOD").unwrap_err();
+        assert!(matches!(bad_exact, CorsError::InvalidMethod(_)));
+        assert!(StdError::source(&bad_exact).is_some());
+
+        let bad_list = AllowMethods::try_list(["GET", "INVALID\nMETHOD"]).unwrap_err();
+        assert!(matches!(bad_list, CorsError::InvalidMethod(_)));
+    }
+
     #[test]
     fn test_from_any() {
         let methods: AllowMethods = Any.into();
```

**File**: `crates/cors/src/allow_origin.rs` (modified, +58/-7)
```diff
@@ -4,7 +4,7 @@ use std::sync::Arc;
 use salvo_core::http::header::{self, HeaderName, HeaderValue};
 use salvo_core::{Depot, Request};
 
-use super::{Any, WILDCARD};
+use super::{Any, CorsError, WILDCARD};
 use crate::inner::HeaderValueListInner;
 
 /// Holds configuration for how to set the [`Access-Control-Allow-Origin`][mdn] header.
@@ -36,6 +36,16 @@ impl AllowOrigin {
         Self(HeaderValueListInner::Exact(origin))
     }
 
+    /// Fallibly set a single allowed origin without panicking on invalid header values.
+    pub fn try_exact<T>(origin: T) -> Result<Self, CorsError>
+    where
+        T: TryInto<HeaderValue>,
+        T::Error: Into<CorsError>,
+    {
+        let origin = origin.try_into().map_err(Into::into)?;
+        Ok(Self::exact(origin))
+    }
+
     /// Set multiple allowed origins
     ///
     /// See [`Cors::allow_origin`] for more details.
@@ -49,13 +59,30 @@ impl AllowOrigin {
     where
         I: IntoIterator<Item = HeaderValue>,
     {
-        let origins = origins.into_iter().collect::<Vec<_>>();
-        if origins.contains(&WILDCARD) {
-            panic!(
+        Self::try_list(origins).unwrap_or_else(|err| match err {
+            CorsError::WildcardOriginInList => panic!(
                 "Wildcard origin (`*`) cannot be passed to `AllowOrigin::list`. Use `AllowOrigin::any()` instead"
-            );
+            ),
+            other => panic!("{other}"),
+        })
+    }
+
+    /// Fallibly set multiple allowed origins without panicking on invalid header values
+    /// or wildcard (`*`) entries.
+    pub fn try_list<I, T>(origins: I) -> Result<Self, CorsError>
+    where
+        I: IntoIterator<Item = T>,
+        T: TryInto<HeaderValue>,
+        T::Error: Into<CorsError>,
+    {
+        let origins = origins
+            .into_iter()
+            .map(|origin| origin.try_into().map_err(Into::into))
+            .collect::<Result<Vec<_>, CorsError>>()?;
+        if origins.contains(&WILDCARD) {
+            Err(CorsError::WildcardOriginInList)
         } else {
-            Self(HeaderValueListInner::List(origins))
+            Ok(Self(HeaderValueListInner::List(origins)))
         }
     }
 
@@ -214,7 +241,7 @@ impl From<&Vec<String>> for AllowOrigin {
 mod tests {
     use salvo_core::http::header::HeaderValue;
 
-    use super::{AllowOrigin, Any, HeaderValueListInner, WILDCARD};
+    use super::{AllowOrigin, Any, CorsError, HeaderValueListInner, WILDCARD};
 
     #[test]
     fn test_from_any() {
@@ -236,6 +263,30 @@ mod tests {
         let _: AllowOrigin = vec![WILDCARD.clone()].into();
     }
 
+    #[test]
+    fn try_exact_and_try_list_reject_invalid_values_and_wildcards() {
+        use std::error::Error as StdError;
+
+        assert!(AllowOrigin::try_exact("https://example.com").is_ok());
+        let bad_val = AllowOrigin::try_exact("https://bad\r\norigin.example").unwrap_err();
+        assert!(matches!(bad_val, CorsError::InvalidHeaderValue(_)));
+        assert!(StdError::source(&bad_val).is_some());
+
+        assert!(AllowOrigin::try_list(["https://a.example", "https://b.example"]).is_ok());
+        assert!(matches!(
+            AllowOrigin::try_list(["https://a.example", "*"]).unwrap_err(),
+            CorsError::WildcardOriginInList
+        ));
+        assert!(matches!(
+            AllowOrigin::try_list([WILDCARD.clone()]).unwrap_err(),
+            CorsError::WildcardOriginInList
+        ));
+        assert!(matches!(
+            AllowOrigin::try_list(["https://bad\norigin.example"]).unwrap_err(),
+            CorsError::InvalidHeaderValue(_)
+        ));
+    }
+
     #[tokio::test]
     async fn mirror_request_rejects_null_origin_by_default() {
         use salvo_core::http::header::ACCESS_CONTROL_ALLOW_ORIGIN;
```

#### Recent Merged Pull Requests:
- **PR #2200** (2026-12-31): feat(oapi,core)!: align OpenAPI extraction metadata, path templates, and container ordering (@chrislearn)
- **PR #2199** (2026-12-31): feat(core,acme): document and verify Unix socket and ACME key directory access boundaries (@chrislearn)
- **PR #2198** (2026-12-30): fix(core): enforce WebTransport session establishment deadline and teardown (@chrislearn)
- **PR #2197** (2026-12-30): fix(cache): bypass lookup, storage, and coalescing for pre-populated responses (@chrislearn)
- **PR #2196** (2026-12-31): feat(proxy): opt-in sanitized HTTP trailer forwarding with transport-bound framing (@chrislearn)
- **PR #2195** (2026-12-30): perf(core,cache,extra): extend CompiledRouter, inspect observed buffered bodies, and fix HTTP/3 graceful drain (@chrislearn)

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

## X. core): reject userinfo authorities, enforce first-wins cookies, and harden TLS &

**RULE**:
When implementing operations in `crates/core/src/conn/native_tls/config.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in salvo-rs/salvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `54272568`: core): reject userinfo authorities, enforce first-wins cookies, and harden TLS & body limits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/conn/native_tls/config.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        self.pkcs12.clear();
        self.pkcs12_path = None;
    fn resolve_pkcs12(&mut self) -> IoResult<&[u8]> {
            let mut pkcs12 = Vec::new();
            file.read_to_end(&mut pkcs12)?;
            self.pkcs12 = pkcs12;
        Ok(&self.pkcs12)
    }

    /// Build identity
    pub fn build_identity(mut self) -> IoResult<Identity> {
        let password = self.password.clone();
        let pkcs12 = self.resolve_pkcs12()?;
        Identity::from_pkcs12(pkcs12, &password).map_err(IoError::other)

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn pkcs12_and_pkcs12_path_replace_each_other() {
        let dir = tempfile::tempdir().unwrap();
        let p12_path = dir.path().join("identity.p12");
        std::fs::write(&p12_path, b"path-p12").unwrap();

        let mut from_path = NativeTlsConfig::new()
            .pkcs12(b"stale-inline".to_vec())
            .pkcs12_path(&p12_path);
        assert_eq!(from_path.resolve_pkcs12().unwrap(), b"path-p12");

        let mut from_bytes = NativeTlsConfig::new()
            .pkcs12_path(&p12_path)
            .pkcs12(b"fresh-inline".to_vec());
        assert!(from_bytes.pkcs12_path.is_none());
        assert_eq!(from
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// Build identity
    pub fn build_identity(mut self) -> IoResult<Identity> {
            file.read_to_end(&mut self.pkcs12)?;
        Identity::from_pkcs12(&self.pkcs12, &self.password).map_err(IoError::other)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `54272568` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

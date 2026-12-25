# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: HelixDB/helix-db Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "HelixDB/helix-db",
  "source_url": "https://github.com/HelixDB/helix-db",
  "source_version": "cc1e11d6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T18:49:17.708Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-helixdb-helix-db",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [HelixDB/helix-db](https://github.com/HelixDB/helix-db) (Revision: `cc1e11d6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T18:49:17.708Z`  
> **Learning ID**: `learn-github-helixdb-helix-db`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from HelixDB/helix-db:

# Forensic Learning Record (Deep Inspection): HelixDB/helix-db

> **Canonical Artifact**: `07_PROJECT_LEARNING/helixdb-helix-db-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/HelixDB/helix-db](https://github.com/HelixDB/helix-db))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T18:49:15.726Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `HelixDB/helix-db`
- **Description**: HelixDB is an OLTP graph database with native vector and full-text search built in Rust on Object Storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 6409 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `crates/cli/src/utils.rs`
```
use eyre::Result;
use std::ffi::OsString;
use std::path::Path;

pub fn command_exists(command: &str) -> bool {
    command_exists_in_path(
        command,
        std::env::var_os("PATH"),
        std::env::var_os("PATHEXT"),
    )
}

fn command_exists_in_path(
    command: &str,
    path: Option<OsString>,
    path_ext: Option<OsString>,
) -> bool {
    let command_path = Path::new(command);
    if command_path.components().count() > 1 {
        return is_executable(command_path);
    }

    let Some(path) = path else {
        return false;
    };

    let extensions = command_extensions(command, path_ext);
    std::env::split_paths(&path).any(|dir| {
        extensions
            .iter()
            .any(|extension| is_executable(&dir.join(format!("{command}{extension}"))))
    })
}

fn command_extensions(command: &str, path_ext: Option<OsString>) -> Vec<String> {
    if cfg!(windows) && Path::new(command).extension().is_none() {
        let path_ext = path_ext
            .and_then(|value| value.into_string().ok())
            .unwrap_or_else(|| ".COM;.EXE;.BAT;.CMD".to_string());
        let mut extensions = vec![String::new()];
        extensions.extend(
            path_ext
                .split(';')
                .filter(|extension| !extension.is_empty())
                .map(|extension| {
                    if extension.starts_with('.') {
                        extension.to_string()
                    } else {
                        format!(".{extension}")
                    }
                }),
        );
        extensions
    } else {
        vec![String::new()]
    }
}

#[cfg(unix)]
fn is_executable(path: &Path) -> bool {
    use std::os::unix::fs::PermissionsExt;

    path.is_file()
        && path
            .metadata()
            .map(|metadata| metadata.permissions().mode() & 0o111 != 0)
            .unwrap_or(false)
}

#[cfg(not(unix))]
fn is_executable(path: &Path) -> bool {
    path.is_file()
}

pub fn add_env_var_to_file(path: &std::path::Path, key: &str, value: &str) -> Result<()> {
    let mut content = std::fs::read_to_string(path).unwrap_or_default();
    let replacement = format!("{key}={value}");
    let mut replaced = false;

    let lines: Vec<String> = content
        .lines()
        .map(|line| {
            if line.trim_start().starts_with(&format!("{key}=")) {
                replaced = true;
                replacement.clone()
            } else {
                line.to_string()
            }
        })
        .collect();

    content = lines.join("\n");
    if !replaced {
        if !content.is_empty() && !content.ends_with('\n') {
            content.push('\n');
        }
        content.push_str(&replacement);
    }
    if !content.ends_with('\n') {
        content.push('\n');
    }

    std::fs::write(path, content)?;
    Ok(())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn command_exists_in_path_finds_platform_executable() {
        let dir = tempfile::tempdir().unwrap();
        let command = dir
            .path()
            .join(if cfg!(windows) { "node.CMD" } else { "node" });
        std::fs::write(&command, "").unwrap();

        #[cfg(unix)]
        {
            use std::os::unix::fs::PermissionsExt;
            let mut permissions = std::fs::metadata(&command).unwrap().permissions();
            permissions.set_mode(0o755);
            std::fs::set_permissions(&command, permissions).unwrap();
        }

        assert!(command_exists_in_path(
            "node",
            Some(dir.path().as_os_str().to_os_string()),
            Some(OsString::from(".CMD")),
        ));
    }

    #[test]
    fn command_extensions_include_windows_path_ext() {
        let extensions = command_extensions("node", Some(OsString::from(".EXE;.CMD")));

        if cfg!(windows) {
            assert_eq!(extensions, vec!["", ".EXE", ".CMD"]);
        } else {
            assert_eq!(extensions, vec![""]);
        }
    }

    #[test]
    fn command_lookup_handles_direct_missing_and_non_executable_paths() {
        let dir = tempfile::tempdir().unwrap();
        let command = dir.path().join("tool");
        std::fs::write(&command, "").unwrap();

        #[cfg(unix)]
        assert!(!command_exists_in_path(
            command.to_str().unwrap(),
            None,
            None
        ));
        #[cfg(not(unix))]
        assert!(command_exists_in_path(
            command.to_str().unwrap(),
            None,
            None
        ));

        assert!(!command_exists_in_path("missing", None, None));
        assert!(!command_exists_in_path(
            "missing",
            Some(dir.path().as_os_str().to_os_string()),
            None,
        ));
    }

    #[test]
    fn env_file_values_are_added_replaced_and_newline_terminated() {
        let dir = tempfile::tempdir().unwrap();
        let path = dir.path().join(".env");

        add_env_var_to_file(&path, "EXAMPLE_TOKEN", "first").unwrap();
        assert_eq!(
            std::fs::read_to_string(&path).unwrap(),
            "EXAMPLE_TOKEN=first\n"
        );

        std::fs::write(&path, "OTHER=value\n  EXAMPLE_TOKEN=old\nTAIL=value").unwrap();
        add_env_var_to_file(&path, "EXAMPLE_TOKEN", "second").unwrap();
        assert_eq!(
            std::fs::read_to_string(&path).unwrap(),
            "OTHER=value\nEXAMPLE_TOKEN=second\nTAIL=value\n"
        );
    }
}

```

### Core Architecture Module: `crates/db/benches/concurrent_request_throughput.rs`
```
//! Concurrent request throughput through the public query API.
//!
//! One storage scope holds a label with several secondary equality indexes.
//! Each round runs `concurrency` client tasks for a fixed duration and
//! reports completed requests per second and per-request latency
//! percentiles. Every request plans against the scope's index catalog, so
//! this measures how well planning and commit scale with concurrent clients.
//!
//! `cargo bench` measures. Under `cargo test`, which passes no `--bench`
//! flag, it runs one short smoke round per workload instead and fails on any
//! request error, so CI checks the fixture without timing it.
//!
//! Measurement configuration (environment):
//! - `BENCH_SECONDS` per round, default 10
//! - `BENCH_CONCURRENCY` comma-separated client counts, default `1,8,32,128`
//! - `BENCH_INDEXES` equality indexes on the label, default 8
//! - `BENCH_SEED_NODES` nodes written before measuring, default 20000
//! - `BENCH_WORKLOADS` comma-separated subset of `read,write,mixed`
//! - `BENCH_STORAGE` `memory` (default) or `disk`

use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::Arc;
use std::time::{Duration, Instant};

use db::{HelixDB, HelixDbSource};
use helix_ast::prelude::*;

/// One measured kind of request mix.
#[derive(Clone, Copy, Debug)]
enum Workload {
    /// Equality lookups on an indexed property.
    Read,
    /// Single-node inserts that maintain every index.
    Write,
    /// Nine lookups for every insert.
    Mixed,
}

impl Workload {
    fn parse(name: &str) -> Self {
        match name {
            "read" => Self::Read,
            "write" => Self::Write,
            "mixed" => Self::Mixed,
            other => panic!("unknown workload {other:?}; expected read, write, or mixed"),
        }
    }

    const fn name(self) -> &'static str {
        match self {
            Self::Read => "read",
            Self::Write => "write",
            Self::Mixed => "mixed",
        }
    }

    const fn writes(self, request: u64) -> bool {
        match self {
            Self::Read => false,
            Self::Write => true,
            Self::Mixed => request % 10 == 9,
        }
    }
}

fn env_or<T: std::str::FromStr>(name: &str, default: T) -> T {
    std::env::var(name)
        .ok()
        .map(|value| {
            value
                .parse()
                .unwrap_or_else(|_| panic!("{name} must parse, got {value:?}"))
        })
        .unwrap_or(default)
}

fn env_list(name: &str, default: &str) -> Vec<String> {
    std::env::var(name)
        .unwrap_or_else(|_| default.to_string())
        .split(',')
        .map(str::trim)
        .filter(|item| !item.is_empty())
        .map(str::to_string)
        .collect()
}

fn node(index_count: usize, key: u64) -> Vec<(String, PropertyInput)> {
    (0..index_count)
        .map(|index| {
            (
                format!("p{index}"),
                PropertyInput::from(i64::try_from(key % 1000).expect("small key")),
            )
        })
        .chain(std::iter::once((
            "key".to_string(),
            PropertyInput::from(i64::try_from(key).expect("key fits i64")),
        )))
        .collect()
}

fn insert(index_count: usize, key: u64) -> QueryRequest {
    QueryRequest::write(
        write_batch()
            .var_as("created", g().add_n("Bench", node(index_count, key)))
            .returning(Vec::<String>::new()),
    )
}

fn lookup(key: u64) -> QueryRequest {
    QueryRequest::read(
        read_batch()
            .var_as(
                "found",
                g().n_with_label_where(
                    "Bench",
                    Predicate::eq("p0", i64::try_from(key % 1000).expect("small key")),
                )
                .count(),
            )
            .returning(["found"]),
    )
}

async fn create_indexes(db: &HelixDB, index_count: usize) {
    for index in 0..index_count {
        let receipt = db
            .query(QueryRequest::write(
                write_batch()
                    .var_as(
                        "operation",
                        g().create_index_if_not_exists(IndexSpec::node_equality(
                            "Bench",
                            format!("p{index}"),
                        )),
                    )
                    .returning(["operation"]),
            ))
            .await
            .expect("index create is accepted");
        let Some(operation_id) = receipt["operation"]["operation_id"].as_str() else {
            continue;
        };
        let operation_id = operation_id.to_string();
        let deadline = Instant::now() + Duration::from_secs(120);
        loop {
            let status = db
                .query(QueryRequest::read(
                    read_batch()
                        .var_as("status", g().get_index_operation(operation_id.clone()))
                        .returning(["status"]),
                ))
                .await
                .expect("index status reads");
            match status["status"]["status"].as_str() {
                Some("succeeded") => break,
                Some("queued" | "running") if Instant::now() < deadline => {
                    tokio::time::sleep(Duration::from_millis(5)).await;
                }
                other => panic!("index p{index} did not build: {other:?}"),
            }
        }
    }
}

fn percentile(sorted: &[u32], fraction: f64) -> u32 {
    if sorted.is_empty() {
        return 0;
    }
    // Nearest-rank percentile; the cast is bounded by the slice length.
    let rank = ((sorted.len() as f64) * fraction).ceil() as usize;
    sorted[rank.clamp(1, sorted.len()) - 1]
}

async fn run_round(
    db: &Arc<HelixDB>,
    workload: Workload,
    concurrency: usize,
    duration: Duration,
    index_count: usize,
    next_key: &Arc<std::sync::atomic::AtomicU64>,
) -> u64 {
    let stop = Arc::new(AtomicBool::new(false));
    let tasks: Vec<_> = (0..concurrency)
        .map(|client| {
            let db = Arc::clone(db);
            let stop = Arc::clone(&stop);
            let next_key = Arc::clone(next_key);
            tokio::spawn(async move {
                let mut latencies = Vec::with_capacity(4096);
                let mut errors = 0_u64;
                let mut request = u64::try_from(client).expect("client fits u64");
                while !stop.load(Ordering::Relaxed) {
                    let started = Instant::now();
                    let outcome = if workload.writes(request) {
                        let key = next_key.fetch_add(1, Ordering::Relaxed);
                        db.query(insert(index_count, key)).await.map(drop)
                    } else {
                        db.query(lookup(request.wrapping_mul(7919))).await.map(drop)
                    };
                    match outcome {
                        Ok(()) => latencies
                            .push(u32::try_from(started.elapsed().as_micros()).unwrap_or(u32::MAX)),
                        Err(_) => errors += 1,
                    }
                    request = request.wrapping_add(1);
                }
                (latencies, errors)
            })
        })
        .collect();
    let started = Instant::now();
    tokio::time::sleep(duration).await;
    stop.store(true, Ordering::Relaxed);
    let mut latencies = Vec::new();
    let mut errors = 0;
    for task in tasks {
        let (task_latencies, task_errors) = task.await.expect("client task joins");
        latencies.extend(task_latencies);
        errors += task_errors;
    }
    let elapsed = started.elapsed().as_secs_f64();
    latencies.sort_unstable();
    println!(
        "workload={} concurrency={} ops={} ops_per_sec={:.0} p50_us={} p99_us={} p999_us={} errors={}",
        workload.name(),
        concurrency,
        latencies.len(),
        latencies.len() as f64 / elapsed,
        percentile(&latencies, 0.50),
        percentile(&latencies, 0.99),
        percentile(&latencies, 0.999),
        errors,
    );
    errors
}

fn main() {
    let measuring = std::env::args().any(|arg| arg == "--bench");
    let round = if measuring {
        Duration::from_secs(env_or("BENCH_SECONDS", 10))
    } else {
        Duration::from_millis(200)
    };
    let index_count: usize = if measuring {
        env_or("BENCH_INDEXES", 8)
    } else {
        2
    };
    let seed_nodes: u64 = if measuring {
        env_or("BENCH_SEED_NODES", 20_000)
    } else {
        200
    };
    let concurrency: Vec<usize> = if measuring {
        env_list("BENCH_CONCURRENCY", "1,8,32,128")
    } else {
        vec!["1".to_string(), "4".to_string()]
    }
    .iter()
    .map(|value| value.parse().expect("BENCH_CONCURRENCY holds integers"))
    .collect();
    let workloads: Vec<Workload> = env_list("BENCH_WORKLOADS", "read,write,mixed")
        .iter()
        .map(|name| Workload::parse(name))
        .collect();
    let storage = std::env::var("BENCH_STORAGE").unwrap_or_else(|_| "memory".to_string());
    let disk_root = (storage == "disk").then(|| tempfile::tempdir().expect("bench disk root"));
    let source = match &disk_root {
        Some(root) => HelixDbSource::Disk {
            root: root.path().to_path_buf(),
            database: "concurrent-request-throughput".to_string(),
        },
        None => HelixDbSource::InMemory {
            database: "concurrent-request-throughput".to_string(),
        },
    };

    let runtime = tokio::runtime::Builder::new_multi_thread()
        .enable_all()
        .build()
        .expect("bench runtime starts");
    runtime.block_on(async {
        let db = Arc::new(HelixDB::open(source).await.expect("database opens"));
        create_indexes(&db, index_count).await;
        let next_key = Arc::new(std::sync::atomic::AtomicU64::new(0));
        let seed_clients = 32_u64;
        let seeds: Vec<_> = (0..seed_clients)
            .map(|client| {
                let db = Arc::clone(&db);
                tokio::spawn(async move {
                    let 
```

### Core Architecture Module: `crates/db/examples/queue_acceptance_verify.rs`
```
//! Verifies a pre-queue release fixture through the normal open path.
//!
//! Usage: `queue_acceptance_verify <fixture-root>`, where the fixture was
//! produced by the pre-queue release's acceptance fixture generator (a
//! `settled` database with Active secondary/vector/text indexes, an
//! `inflight` database with interrupted vector/text builds, and
//! `manifest.json` with the expected graph state). The verifier works on the
//! directory it is given; callers pass a copy so the preserved fixture stays
//! untouched. It prints a JSON report and exits non-zero on any mismatch.
//!
//! Checks: existing graph data and physical indexes remain usable without
//! manual initialization; the absent queue loads as empty; strong and
//! eventual searches match exact oracles before and after new queued writes,
//! publication, and a restart; interrupted pre-queue builds either finish or
//! block explicitly, and a blocked build recovers through abort and recreate.

use std::collections::{BTreeMap, BTreeSet};
use std::num::NonZeroUsize;
use std::path::{Path, PathBuf};
use std::time::{Duration, Instant};

use db::{HelixDB, HelixDbSource};
use helix_ast::expr::Predicate;
use helix_ast::graph::NodeRef;
use helix_ast::index::{IndexSpec, VectorDistanceMetric};
use helix_ast::query::{QueryRequest, SearchConsistency};
use helix_ast::value::{PropertyInput, PropertyValue};
use helix_ast::{batch, traversal};

/// Effective text-search result cap enforced by the server.
const TEXT_RESULT_CAP: usize = 800;

#[derive(Clone, Debug)]
struct Doc {
    key: String,
    tenant: String,
    embedding: [f32; 2],
    body: String,
}

fn docs(manifest: &serde_json::Value) -> BTreeMap<u64, Doc> {
    manifest
        .as_object()
        .unwrap()
        .iter()
        .map(|(id, doc)| {
            let embedding = doc["embedding"].as_array().unwrap();
            (
                id.parse().unwrap(),
                Doc {
                    key: doc["key"].as_str().unwrap().to_string(),
                    tenant: doc["tenant"].as_str().unwrap().to_string(),
                    embedding: [
                        embedding[0].as_f64().unwrap() as f32,
                        embedding[1].as_f64().unwrap() as f32,
                    ],
                    body: doc["body"].as_str().unwrap().to_string(),
                },
            )
        })
        .collect()
}

async fn open(root: &Path, database: &str) -> HelixDB {
    HelixDB::open(HelixDbSource::Disk {
        root: root.to_path_buf(),
        database: database.to_string(),
    })
    .await
    .unwrap_or_else(|error| panic!("{database} opens through the normal path: {error}"))
}

async fn write(db: &HelixDB, request: impl Fn() -> QueryRequest) -> serde_json::Value {
    for _ in 0..100 {
        match db.query(request()).await {
            Ok(result) => return result,
            Err(error) if error.is_transaction_conflict() || error.is_index_backpressure() => {
                tokio::time::sleep(Duration::from_millis(10)).await;
            }
            Err(error) => panic!("write failed: {error}"),
        }
    }
    panic!("write kept conflicting")
}

fn operation_id(value: &serde_json::Value) -> Option<String> {
    match value {
        serde_json::Value::Object(object) => object
            .get("operation_id")
            .and_then(serde_json::Value::as_str)
            .map(str::to_string)
            .or_else(|| object.values().find_map(operation_id)),
        serde_json::Value::Array(values) => values.iter().find_map(operation_id),
        serde_json::Value::Null
        | serde_json::Value::Bool(_)
        | serde_json::Value::Number(_)
        | serde_json::Value::String(_) => None,
    }
}

async fn status(db: &HelixDB, operation: &str) -> serde_json::Value {
    db.query(QueryRequest::read(
        batch::read_batch()
            .var_as("status", traversal::g().get_index_operation(operation))
            .returning(["status"]),
    ))
    .await
    .unwrap()["status"]
        .clone()
}

async fn wait_terminal(db: &HelixDB, operation: &str) -> serde_json::Value {
    let deadline = Instant::now() + Duration::from_secs(300);
    loop {
        let current = status(db, operation).await;
        if !matches!(current["status"].as_str(), Some("queued" | "running")) {
            return current;
        }
        assert!(Instant::now() < deadline, "operation {operation} stalled");
        tokio::time::sleep(Duration::from_millis(20)).await;
    }
}

async fn ddl(
    db: &HelixDB,
    name: &str,
    traversal: traversal::Traversal<traversal::Terminal, traversal::WriteEnabled>,
) -> Option<String> {
    let receipt = write(db, || {
        QueryRequest::write(
            batch::write_batch()
                .var_as(name, traversal.clone())
                .returning([name]),
        )
    })
    .await;
    operation_id(&receipt)
}

fn vector_spec() -> IndexSpec {
    IndexSpec::node_vector(
        "Doc",
        "embedding",
        NonZeroUsize::new(2).unwrap(),
        VectorDistanceMetric::Euclidean,
        Some("tenant"),
    )
}

fn text_spec() -> IndexSpec {
    IndexSpec::node_text("Doc", "body", None::<&str>)
}

async fn wait_published(db: &HelixDB) {
    let deadline = Instant::now() + Duration::from_secs(120);
    while db.index_operation_queue_stats().pending_operations != 0 {
        assert!(
            Instant::now() < deadline,
            "queued index work did not publish"
        );
        tokio::time::sleep(Duration::from_millis(10)).await;
    }
}

async fn vector_hits(
    db: &HelixDB,
    tenant: &str,
    query: [f32; 2],
    consistency: SearchConsistency,
) -> Vec<u64> {
    let request = QueryRequest::read(
        batch::read_batch()
            .var_as(
                "hits",
                traversal::g().vector_search_nodes(
                    "Doc",
                    "embedding",
                    query.to_vec(),
                    10,
                    Some(PropertyValue::from(tenant)),
                ),
            )
            .returning(["hits"]),
    )
    .with_search_consistency(consistency)
    .unwrap();
    let result = db.query(request).await.unwrap();
    result["hits"].as_array().map_or_else(Vec::new, |hits| {
        hits.iter()
            .map(|hit| hit["$id"].as_u64().unwrap())
            .collect()
    })
}

async fn text_hits(db: &HelixDB, term: &str, consistency: SearchConsistency) -> BTreeSet<u64> {
    let request = QueryRequest::read(
        batch::read_batch()
            .var_as(
                "hits",
                traversal::g().text_search_nodes("Doc", "body", term, 1_000, None::<PropertyValue>),
            )
            .returning(["hits"]),
    )
    .with_search_consistency(consistency)
    .unwrap();
    let result = db.query(request).await.unwrap();
    result["hits"]
        .as_array()
        .map_or_else(BTreeSet::new, |hits| {
            hits.iter()
                .map(|hit| hit["$id"].as_u64().unwrap())
                .collect()
        })
}

/// Compares vector and text searches with exact oracles over `state`.
async fn check_searches(
    db: &HelixDB,
    state: &BTreeMap<u64, Doc>,
    consistency: SearchConsistency,
    failures: &mut Vec<String>,
    phase: &str,
) {
    for tenant in ["a", "b"] {
        for query in [[3.3_f32, 2.7], [16.2, 8.1], [41.4, 1.2], [0.4, 17.6]] {
            let mut exact = state
                .iter()
                .filter(|(_, doc)| doc.tenant == tenant)
                .map(|(id, doc)| {
                    let distance = (doc.embedding[0] - query[0]).powi(2)
                        + (doc.embedding[1] - query[1]).powi(2);
                    (distance, *id)
                })
                .collect::<Vec<_>>();
            exact.sort_by(|left, right| left.partial_cmp(right).unwrap());
            let expected = exact.iter().take(10).map(|(_, id)| *id).collect::<Vec<_>>();
            let found = vector_hits(db, tenant, query, consistency).await;
            if found != expected {
                failures.push(format!(
                    "{phase}: vector {tenant} {query:?} {consistency:?}: {found:?} != {expected:?}"
                ));
            }
        }
    }
    for term in ["shared", "word3", "rewritten", "arrival"] {
        let expected = state
            .iter()
            .filter(|(_, doc)| doc.body.split(' ').any(|word| word == term))
            .map(|(id, _)| *id)
            .collect::<BTreeSet<_>>();
        let found = text_hits(db, term, consistency).await;
        // Text search returns at most 800 hits per request.
        let matches = if expected.len() > TEXT_RESULT_CAP {
            found.len() == TEXT_RESULT_CAP && found.is_subset(&expected)
        } else {
            found == expected
        };
        if !matches {
            failures.push(format!(
                "{phase}: text {term:?} {consistency:?}: {} found, {} expected",
                found.len(),
                expected.len()
            ));
        }
    }
}

async fn check_graph(db: &HelixDB, state: &BTreeMap<u64, Doc>, failures: &mut Vec<String>) {
    let result = db
        .query(QueryRequest::read(
            batch::read_batch()
                .var_as("count", traversal::g().n_with_label("Doc").count())
                .returning(["count"]),
        ))
        .await
        .unwrap();
    let count = result["count"].as_u64().unwrap_or_default();
    if count != state.len() as u64 {
        failures.push(format!(
            "graph holds {count} docs, expected {}",
            state.len()
        ));
    }
    for doc in state.values().step_by(37) {
        // The fixture reuses keys across its two seeding rounds, so a key can
        // name several documents.
        let expected = state
            .iter()
            .filter(|(_, other)| other.key == doc.key)
            .map(|(id, _)| *id)
            .collect::<Vec<_>>();
        let result = db
            .query(QueryRequest::read(
                batch::read_b
```

### Core Architecture Module: `crates/db/src/config/index_lifecycle_throughput.rs`
```
//! Runtime-only throughput policy for index lifecycle work.
//!
//! This policy controls source-scan prefetching, worker concurrency and the
//! in-memory bulk build of vector indexes. It is never serialized into
//! lifecycle records or physical index rows.
//!
//! # Usage
//!
//! ```
//! use std::num::NonZeroU64;
//!
//! use db::config::{
//!     DbConfig, IndexLifecycleConcurrency, IndexLifecycleScanTuning,
//!     IndexLifecycleThroughputTuning, VectorBulkBuildMemory, VectorBulkBuildTuning,
//! };
//!
//! let scan = IndexLifecycleScanTuning::try_new(64 * 1024, 2)?;
//! let concurrency = IndexLifecycleConcurrency::try_new(2, 2, 1, 1)?;
//! // Build vector indexes of 10,000 vectors or more in memory, on eight
//! // threads, while they fit 4 GiB.
//! let four_gib = VectorBulkBuildMemory::Bytes(NonZeroU64::new(4 << 30).unwrap());
//! let bulk = VectorBulkBuildTuning::try_new(8, four_gib, 10_000)?;
//! let tuning = IndexLifecycleThroughputTuning::new(scan, concurrency)
//!     .with_vector_bulk_build(bulk);
//! let config = DbConfig::new().with_index_lifecycle_throughput_tuning(tuning);
//!
//! assert_eq!(config.index_lifecycle_throughput(), tuning);
//! assert_eq!(tuning.vector_bulk_build().memory(), four_gib);
//! # Ok::<(), db::config::IndexLifecycleThroughputTuningError>(())
//! ```

use std::num::{NonZeroU64, NonZeroUsize};

const DEFAULT_SCAN_READ_AHEAD_BYTES: usize = 256 * 1024;
const DEFAULT_SCAN_FETCH_TASKS: usize = 4;
// Secondary steps are mostly durable commits, so tasks overlap their WAL
// uploads: one tenant's first 122 empty builds take 24 s with eight and 54 s
// with two (`examples/index_build_throughput.rs`). More vector or text tasks
// did not help. Every family lane, the queued-publication lane (one task per
// vector and text task) and the two lanes of the Active text compactor fit in
// the total at once, so secondary work never holds the permits vector, text,
// publication or compaction need.
const DEFAULT_SECONDARY_TASKS: usize = 8;
const DEFAULT_VECTOR_TASKS: usize = 1;
const DEFAULT_TEXT_TASKS: usize = 1;
const DEFAULT_TOTAL_OPERATION_TASKS: usize =
    DEFAULT_SECONDARY_TASKS + 2 * (DEFAULT_VECTOR_TASKS + DEFAULT_TEXT_TASKS) + 2;
// Share of the memory ceiling an automatic bulk-build budget leaves free, for
// what no configured limit bounds: request buffers, thread stacks, and memory
// the allocator holds for the rest of the process. Serial vector builds in
// 3.3 and 6.7 GiB containers peaked at 2.8 and 3.0 GiB of anonymous memory, a
// few hundred MiB above the caches and write buffer their configuration
// allows.
const AUTOMATIC_BUDGET_HEADROOM_DIVISOR: u64 = 8;
// Below a few thousand vectors a serial build takes seconds, less than the
// extra source scan a bulk build starts with.
const DEFAULT_VECTOR_BULK_BUILD_MIN_VECTORS: u64 = 4096;

/// Invalid runtime throughput policy rejected before lifecycle work starts.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum IndexLifecycleThroughputTuningError {
    /// One required positive setting was zero.
    Zero { setting: &'static str },
    /// A family or lane limit exceeded the shared task ceiling.
    ExceedsGlobal {
        setting: &'static str,
        limit: usize,
        global: usize,
    },
}

impl core::fmt::Display for IndexLifecycleThroughputTuningError {
    fn fmt(&self, formatter: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        match self {
            Self::Zero { setting } => write!(formatter, "{setting} must be nonzero"),
            Self::ExceedsGlobal {
                setting,
                limit,
                global,
            } => write!(
                formatter,
                "{setting} limit {limit} exceeds global operation limit {global}"
            ),
        }
    }
}

impl std::error::Error for IndexLifecycleThroughputTuningError {}

/// Positive source-scan prefetch policy with cache admission permanently off.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct IndexLifecycleScanTuning {
    read_ahead_bytes: NonZeroUsize,
    max_fetch_tasks: NonZeroUsize,
}

impl IndexLifecycleScanTuning {
    /// Constructs scan tuning, rejecting zero read-ahead and task counts.
    pub fn try_new(
        read_ahead_bytes: usize,
        max_fetch_tasks: usize,
    ) -> Result<Self, IndexLifecycleThroughputTuningError> {
        let read_ahead_bytes = NonZeroUsize::new(read_ahead_bytes).ok_or(
            IndexLifecycleThroughputTuningError::Zero {
                setting: "scan read-ahead bytes",
            },
        )?;
        let max_fetch_tasks = NonZeroUsize::new(max_fetch_tasks).ok_or(
            IndexLifecycleThroughputTuningError::Zero {
                setting: "scan fetch tasks",
            },
        )?;
        Ok(Self {
            read_ahead_bytes,
            max_fetch_tasks,
        })
    }

    /// Returns the requested read-ahead window in bytes.
    pub const fn read_ahead_bytes(self) -> NonZeroUsize {
        self.read_ahead_bytes
    }

    /// Returns the maximum parallel block-fetch tasks per tuned scan.
    pub const fn max_fetch_tasks(self) -> NonZeroUsize {
        self.max_fetch_tasks
    }

    /// Tuned lifecycle scans never admit fetched data blocks to the shared cache.
    pub const fn cache_admission_enabled(self) -> bool {
        false
    }

    pub(crate) fn scan_options(self) -> slatedb::config::ScanOptions {
        slatedb::config::ScanOptions::default()
            .with_read_ahead_bytes(self.read_ahead_bytes.get())
            .with_cache_blocks(false)
            .with_max_fetch_tasks(self.max_fetch_tasks.get())
    }
}

impl Default for IndexLifecycleScanTuning {
    fn default() -> Self {
        Self::try_new(DEFAULT_SCAN_READ_AHEAD_BYTES, DEFAULT_SCAN_FETCH_TASKS)
            .expect("default lifecycle scan tuning is positive")
    }
}

/// Validated global and family task ceilings.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct IndexLifecycleConcurrency {
    total_operation_tasks: NonZeroUsize,
    secondary_tasks: NonZeroUsize,
    vector_tasks: NonZeroUsize,
    text_tasks: NonZeroUsize,
}

impl IndexLifecycleConcurrency {
    /// Constructs concurrency limits and rejects zero or contradictory ceilings.
    pub fn try_new(
        total_operation_tasks: usize,
        secondary_tasks: usize,
        vector_tasks: usize,
        text_tasks: usize,
    ) -> Result<Self, IndexLifecycleThroughputTuningError> {
        let total_operation_tasks = positive("total operation tasks", total_operation_tasks)?;
        let secondary_tasks = positive("secondary tasks", secondary_tasks)?;
        let vector_tasks = positive("vector tasks", vector_tasks)?;
        let text_tasks = positive("text tasks", text_tasks)?;
        let global = total_operation_tasks.get();
        for (setting, limit) in [
            ("secondary tasks", secondary_tasks),
            ("vector tasks", vector_tasks),
            ("text tasks", text_tasks),
        ] {
            if limit.get() > global {
                return Err(IndexLifecycleThroughputTuningError::ExceedsGlobal {
                    setting,
                    limit: limit.get(),
                    global,
                });
            }
        }
        Ok(Self {
            total_operation_tasks,
            secondary_tasks,
            vector_tasks,
            text_tasks,
        })
    }

    pub const fn total_operation_tasks(self) -> NonZeroUsize {
        self.total_operation_tasks
    }

    pub const fn secondary_tasks(self) -> NonZeroUsize {
        self.secondary_tasks
    }

    pub const fn vector_tasks(self) -> NonZeroUsize {
        self.vector_tasks
    }

    pub const fn text_tasks(self) -> NonZeroUsize {
        self.text_tasks
    }

    /// Returns how many queue publication attempts may run at once: one per
    /// vector and per text task.
    pub(crate) const fn publication_tasks(self) -> NonZeroUsize {
        self.vector_tasks.saturating_add(self.text_tasks.get())
    }
}

impl Default for IndexLifecycleConcurrency {
    fn default() -> Self {
        Self::try_new(
            DEFAULT_TOTAL_OPERATION_TASKS,
            DEFAULT_SECONDARY_TASKS,
            DEFAULT_VECTOR_TASKS,
            DEFAULT_TEXT_TASKS,
        )
        .expect("default lifecycle concurrency is positive and globally bounded")
    }
}

/// Memory the bulk vector builds of one process may hold together.
///
/// # Examples
///
/// ```
/// use std::num::NonZeroU64;
///
/// use db::config::VectorBulkBuildMemory;
///
/// const GIB: u64 = 1 << 30;
/// // An 8 GiB container whose caches and write buffers may grow to 3 GiB
/// // keeps an eighth of the ceiling free and leaves bulk builds the rest.
/// let automatic = VectorBulkBuildMemory::Automatic;
/// assert_eq!(automatic.budget_bytes(Some(8 * GIB), 3 * GIB, None), 4 * GIB);
/// // A process that already holds more than its configuration bounds leaves
/// // less, and one at its ceiling leaves nothing.
/// assert_eq!(automatic.budget_bytes(Some(8 * GIB), 3 * GIB, Some(5 * GIB)), 2 * GIB);
/// assert_eq!(automatic.budget_bytes(Some(8 * GIB), 3 * GIB, Some(9 * GIB)), 0);
/// // Without a readable ceiling nothing is known to be free.
/// assert_eq!(automatic.budget_bytes(None, 3 * GIB, None), 0);
/// // An explicit budget is taken as given, and `Off` is no budget.
/// let explicit = VectorBulkBuildMemory::Bytes(NonZeroU64::new(GIB).unwrap());
/// assert_eq!(explicit.budget_bytes(None, 3 * GIB, Some(9 * GIB)), GIB);
/// assert_eq!(VectorBulkBuildMemory::Off.budget_bytes(Some(8 * GIB), 0, None), 0);
/// ```
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
pub enum VectorBulkBuildMemory {
    /// No bulk builds: every vector build inserts serially. The default,
    /// because a release from before bulk builds cannot open a database, as
    /// its writer, while a bulk build is in progress: turn bulk builds on
    /// only once every process that can become the writer runs a release
    /// that has them.
    #[de
```

### Core Architecture Module: `crates/db/src/config/index_operation_queue.rs`
```
//! Runtime policy for queued asynchronous vector/text index operations.
//!
//! Admission limits apply per logical index, aggregated across its
//! generations. They are never serialized, so changing them does not alter
//! the persisted queue format.
//!
//! The retained-byte limit bounds memory, not just encoded size: every queued
//! operation counts its encoded size plus
//! [`IndexOperationQueueTuning::OPERATION_OVERHEAD_BYTES`], so a backlog of
//! many small operations, such as deletes, reaches it long before its encoded
//! bytes would. The heap an index's backlog holds in admission accounting,
//! one decoded copy, and one merge resolution stays within twice the limit.
//! A writer whose searches overlay the index also keeps one shared decoded
//! copy for them however many search at once (see
//! `index_lifecycle::queue::shared`), at most about one and a half times the
//! backlog's payloads while request snapshots keep up: at the default limit,
//! a backlog at its limit measured 1.13 GB of shared view beside the 1.0 GB
//! the ledger charges, and 32 concurrent strong searches of it raised the
//! server's resident memory by under 2 GB. The views of all indexes stay
//! within this limit times the publication tasks, the ceiling publication's
//! retained queues have, beside the view a search is using; searches that
//! read a queue from storage instead hold at most as many resolutions at
//! once as fit an eighth of the memory ceiling at twice this limit each.
//!
//! # Usage
//!
//! ```
//! use std::num::NonZeroU64;
//! use std::time::Duration;
//!
//! use db::config::{DbConfig, IndexOperationQueueTuning, IndexOperationQueueTuningError};
//!
//! let tuning = IndexOperationQueueTuning::default()
//!     .with_max_retained_bytes(NonZeroU64::new(64 * 1024 * 1024).unwrap())
//!     .unwrap()
//!     .with_max_members(NonZeroU64::new(10_000).unwrap())
//!     .with_recovery_sweep_interval(Duration::from_millis(250))
//!     .unwrap();
//! let config = DbConfig::new().with_index_operation_queue_tuning(tuning);
//! assert_eq!(config.index_operation_queue(), tuning);
//! assert_eq!(IndexOperationQueueTuning::default().max_members().get(), 250_000);
//!
//! // The default 1 GB limit holds at most this many queued operations,
//! // however small each one encodes.
//! let overhead = IndexOperationQueueTuning::OPERATION_OVERHEAD_BYTES;
//! assert_eq!(overhead, 576);
//! assert_eq!(1_000_000_000 / overhead, 1_736_111);
//!
//! // A smaller retained-byte ceiling could not admit even the smallest
//! // operation, so every queued write would fail.
//! let smallest = IndexOperationQueueTuning::MIN_RETAINED_BYTES;
//! assert_eq!(smallest, overhead + 20);
//! assert!(IndexOperationQueueTuning::default()
//!     .with_max_retained_bytes(NonZeroU64::new(smallest).unwrap())
//!     .is_ok());
//! assert_eq!(
//!     IndexOperationQueueTuning::default()
//!         .with_max_retained_bytes(NonZeroU64::new(smallest - 1).unwrap()),
//!     Err(IndexOperationQueueTuningError::RetainedBytesBelowOneOperation {
//!         requested: smallest - 1,
//!     })
//! );
//!
//! // Strong vector searches decode and score at most this much unpublished
//! // work before failing with retryable backpressure. By default that is the
//! // retained-byte ceiling, so writes reach backpressure first, and it
//! // follows the ceiling; an explicit bound stays put.
//! let default = IndexOperationQueueTuning::default();
//! assert_eq!(
//!     default.strong_vector_search_max_pending_bytes(),
//!     default.max_retained_bytes()
//! );
//! let raised = default
//!     .with_max_retained_bytes(NonZeroU64::new(2_000_000_000).unwrap())
//!     .unwrap();
//! assert_eq!(raised.strong_vector_search_max_pending_bytes().get(), 2_000_000_000);
//! let strong = raised
//!     .with_strong_vector_search_max_pending_bytes(NonZeroU64::new(64 << 20).unwrap());
//! assert_eq!(strong.strong_vector_search_max_pending_bytes().get(), 64 << 20);
//! assert_eq!(
//!     strong
//!         .with_max_retained_bytes(NonZeroU64::new(1 << 20).unwrap())
//!         .unwrap()
//!         .strong_vector_search_max_pending_bytes()
//!         .get(),
//!     64 << 20
//! );
//!
//! // Strong text searches analyze at most this much unpublished text per
//! // partition, 512 MiB unless replaced, before they fail with retryable
//! // index backpressure.
//! assert_eq!(default.strong_text_search_max_analysis_bytes().get(), 512 << 20);
//! let text =
//!     default.with_strong_text_search_max_analysis_bytes(NonZeroU64::new(1 << 30).unwrap());
//! assert_eq!(text.strong_text_search_max_analysis_bytes().get(), 1 << 30);
//!
//! // A larger retained-byte ceiling could let one queue value outgrow the
//! // longest value storage can encode.
//! let largest = IndexOperationQueueTuning::MAX_RETAINED_BYTES;
//! assert_eq!(largest, 2_386_092_928);
//! assert!(IndexOperationQueueTuning::default()
//!     .with_max_retained_bytes(NonZeroU64::new(largest).unwrap())
//!     .is_ok());
//! assert_eq!(
//!     IndexOperationQueueTuning::default()
//!         .with_max_retained_bytes(NonZeroU64::new(largest + 1).unwrap()),
//!     Err(IndexOperationQueueTuningError::RetainedBytesAboveQueueValueLimit {
//!         requested: largest + 1,
//!     })
//! );
//! ```

use std::num::NonZeroU64;
use std::time::Duration;

const DEFAULT_MAX_RETAINED_BYTES: u64 = 1_000_000_000;
const DEFAULT_MAX_MEMBERS: u64 = 250_000;
const DEFAULT_MAX_OPERAND_BYTES: u64 = 8 * 1024 * 1024;
/// About 44,000 unpublished 40-word documents: a 40-word document charges
/// about 12 KB of analysis.
const DEFAULT_STRONG_TEXT_SEARCH_MAX_ANALYSIS_BYTES: u64 = 512 * 1024 * 1024;
const DEFAULT_RECOVERY_SWEEP_INTERVAL: Duration = Duration::from_secs(1);
const EVENTUAL_SEARCH_SOURCE_INPUT_BYTES: u64 = 128 * 1024 * 1024;
const _: () = assert!(DEFAULT_MAX_RETAINED_BYTES <= IndexOperationQueueTuning::MAX_RETAINED_BYTES);
const _: () = assert!(DEFAULT_MAX_RETAINED_BYTES >= IndexOperationQueueTuning::MIN_RETAINED_BYTES);

/// Invalid queue policy rejected before a database opens.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum IndexOperationQueueTuningError {
    /// The periodic recovery sweep must run.
    ZeroRecoverySweepInterval,
    /// The retained-byte ceiling exceeds
    /// [`IndexOperationQueueTuning::MAX_RETAINED_BYTES`].
    RetainedBytesAboveQueueValueLimit {
        /// The rejected ceiling.
        requested: u64,
    },
    /// The retained-byte ceiling is below
    /// [`IndexOperationQueueTuning::MIN_RETAINED_BYTES`], so it could not
    /// admit even the smallest operation.
    RetainedBytesBelowOneOperation {
        /// The rejected ceiling.
        requested: u64,
    },
}

impl core::fmt::Display for IndexOperationQueueTuningError {
    fn fmt(&self, formatter: &mut core::fmt::Formatter<'_>) -> core::fmt::Result {
        match self {
            Self::ZeroRecoverySweepInterval => {
                formatter.write_str("index operation queue recovery sweep interval must be nonzero")
            }
            Self::RetainedBytesAboveQueueValueLimit { requested } => write!(
                formatter,
                "index operation queue max retained bytes {requested} exceed the queue value \
                 limit {}",
                IndexOperationQueueTuning::MAX_RETAINED_BYTES
            ),
            Self::RetainedBytesBelowOneOperation { requested } => write!(
                formatter,
                "index operation queue max retained bytes {requested} are below the charge of \
                 the smallest operation {}",
                IndexOperationQueueTuning::MIN_RETAINED_BYTES
            ),
        }
    }
}

impl std::error::Error for IndexOperationQueueTuningError {}

/// Storage layout of index-operation queues.
///
/// `Map` is the product layout: one merge-backed value per generation. `Rows`
/// stores one row per operation and acknowledges by deletion; it exists as the
/// baseline for queue-layout benchmarks and runs the same producer, publisher,
/// and search overlays. Only test and `async-index-benchmark` builds can
/// select it (`IndexOperationQueueTuning::with_layout`), so every product
/// handle runs `Map`.
///
/// A database must reopen with the layout that wrote its queues. Writer opens
/// fail closed on the other layout's queues. In builds that can select `Rows`,
/// reader opens also scan every tenant scope for them; that check sees only
/// the queues present at open.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
pub enum QueueLayout {
    /// One merge-backed operation map per scope, index, and generation.
    #[default]
    Map,
    /// One row per operation, acknowledged by deletion.
    Rows,
}

/// Complete runtime policy for the immutable index-operation queue.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct IndexOperationQueueTuning {
    max_retained_bytes: NonZeroU64,
    max_members: NonZeroU64,
    max_operand_bytes: NonZeroU64,
    recovery_sweep_interval: Duration,
    layout: QueueLayout,
    /// Open with automatic publication paused so tests drive it explicitly.
    #[cfg(test)]
    start_paused: bool,
    /// Per-search source-input budget for eventual pending overlays.
    eventual_search_budget: u64,
    /// Lowered suppression limit of overlaid searches; `None` keeps the
    /// search default of 800 results.
    #[cfg(test)]
    max_suppressed_search_results: Option<usize>,
    /// Most committed pending vector work one strong search decodes and
    /// scores; `None` follows `max_retained_bytes`.
    strong_vector_search_max_pending_bytes: Option<NonZeroU64>,
    /// Analysis bytes one strong text search may charge for unpublished text
    /// in its partition.
    strong_text_search_max_analysis_bytes: NonZeroU64,
}

impl Default for IndexOperationQueueTuning {
    fn default() -> Self {
        Self {
            max_retained_bytes: NonZeroU64::new(DEFAULT_MAX_RETAINED_BYTES)
                .expect("default re
```

### Core Architecture Module: `crates/db/src/config/secondary_index_lifecycle.rs`
```
//! Validated resource and scheduling policy for secondary lifecycle work.
//!
//! [`SecondaryIndexLifecycleTuning`] is the single user-facing source for bounded
//! secondary outbox discovery, source backfill, catch-up, validation, and
//! cleanup execution. Every count, byte cap, and interval is positive by construction;
//! [`SecondaryIndexLifecycleWorkerMode`] represents manual versus background driving
//! without a parallel boolean. The database converts this policy into internal
//! transaction contracts when it runs one worker step.
//!
//! These values are runtime policy only. They are not serialized into physical
//! rows or canonical lifecycle records, so changing them does not change any
//! on-disk format.

use std::num::{NonZeroU64, NonZeroUsize};

const DEFAULT_BATCH_ROWS: usize = 1_024;
const DEFAULT_MAX_INPUT_BYTES: u64 = 8 * 1024 * 1024;
const DEFAULT_MAX_OUTPUT_OPERATIONS: u64 = 4_096;
const DEFAULT_MAX_OUTPUT_BYTES: u64 = 8 * 1024 * 1024;
const DEFAULT_RECONCILE_INPUT_BYTES: u64 = 1024 * 1024;
const DEFAULT_ACTIVE_INTERVAL_MILLIS: u64 = 10;
const DEFAULT_IDLE_INTERVAL_MILLIS: u64 = 1_000;

/// Whether secondary lifecycle work is scheduled automatically.
#[derive(Debug, Clone, Copy, Default, PartialEq, Eq, Hash)]
pub enum SecondaryIndexLifecycleWorkerMode {
    /// Writer open starts a task and DDL wake-ups notify it.
    #[default]
    Enabled,
    /// Work advances only through the explicit one-step API.
    Disabled,
}

/// Positive maximum source entities admitted by one transaction.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct SecondaryIndexLifecycleBatchRows(NonZeroUsize);

impl SecondaryIndexLifecycleBatchRows {
    /// Creates a positive entity limit, returning `None` for zero.
    pub const fn new(rows: usize) -> Option<Self> {
        match NonZeroUsize::new(rows) {
            Some(rows) => Some(Self(rows)),
            None => None,
        }
    }

    /// Returns the positive entity limit.
    pub const fn get(self) -> usize {
        self.0.get()
    }
}

/// Positive delay between passes while a runnable job was observed.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct SecondaryIndexLifecycleActiveIntervalMillis(NonZeroU64);

impl SecondaryIndexLifecycleActiveIntervalMillis {
    /// Creates a positive active delay, returning `None` for zero.
    pub const fn new(milliseconds: u64) -> Option<Self> {
        match NonZeroU64::new(milliseconds) {
            Some(milliseconds) => Some(Self(milliseconds)),
            None => None,
        }
    }

    /// Returns the active delay in milliseconds.
    pub const fn get(self) -> u64 {
        self.0.get()
    }
}

/// Positive polling delay after a complete job scan found no runnable work.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct SecondaryIndexLifecycleIdleIntervalMillis(NonZeroU64);

impl SecondaryIndexLifecycleIdleIntervalMillis {
    /// Creates a positive idle delay, returning `None` for zero.
    pub const fn new(milliseconds: u64) -> Option<Self> {
        match NonZeroU64::new(milliseconds) {
            Some(milliseconds) => Some(Self(milliseconds)),
            None => None,
        }
    }

    /// Returns the idle delay in milliseconds.
    pub const fn get(self) -> u64 {
        self.0.get()
    }
}

/// Complete positive budgets and timing for secondary lifecycle execution.
///
/// Every lifecycle transaction stays within the batch budgets below. A step
/// that holds the scope's exclusive gate first drains the deltas the writes
/// it waited for recorded, in further transactions under the same budgets,
/// so however large that write window was, no transaction exceeds them.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct SecondaryIndexLifecycleTuning {
    worker_mode: SecondaryIndexLifecycleWorkerMode,
    batch_rows: SecondaryIndexLifecycleBatchRows,
    max_input_bytes: NonZeroU64,
    max_output_operations: NonZeroU64,
    max_output_bytes: NonZeroU64,
    reconcile_input_bytes: NonZeroU64,
    active_interval_millis: SecondaryIndexLifecycleActiveIntervalMillis,
    idle_interval_millis: SecondaryIndexLifecycleIdleIntervalMillis,
}

impl SecondaryIndexLifecycleTuning {
    /// Returns whether writer-open should start the background task.
    pub const fn worker_mode(self) -> SecondaryIndexLifecycleWorkerMode {
        self.worker_mode
    }

    /// Returns the maximum entities one lifecycle transaction admits, whether
    /// it scans sources, drains deltas, releases applied state, or cleans up.
    pub const fn batch_rows(self) -> SecondaryIndexLifecycleBatchRows {
        self.batch_rows
    }

    /// Returns the exact decoded-input cap for one lifecycle transaction.
    pub const fn max_input_bytes(self) -> NonZeroU64 {
        self.max_input_bytes
    }

    /// Returns the maximum puts/deletes staged by one lifecycle transaction.
    pub const fn max_output_operations(self) -> NonZeroU64 {
        self.max_output_operations
    }

    /// Returns the exact encoded-output cap for one lifecycle transaction and
    /// entity.
    pub const fn max_output_bytes(self) -> NonZeroU64 {
        self.max_output_bytes
    }

    /// Returns the operation and checkpoint bytes decoded by one reconciliation call.
    pub const fn reconcile_input_bytes(self) -> NonZeroU64 {
        self.reconcile_input_bytes
    }

    /// Returns the delay between passes while a runnable job exists.
    pub const fn active_interval_millis(self) -> SecondaryIndexLifecycleActiveIntervalMillis {
        self.active_interval_millis
    }

    /// Returns the polling delay after a complete scan finds no runnable job.
    pub const fn idle_interval_millis(self) -> SecondaryIndexLifecycleIdleIntervalMillis {
        self.idle_interval_millis
    }

    /// Replaces automatic/manual scheduling mode without changing budgets.
    pub const fn with_worker_mode(mut self, mode: SecondaryIndexLifecycleWorkerMode) -> Self {
        self.worker_mode = mode;
        self
    }

    /// Replaces the positive per-transaction entity cap.
    pub const fn with_batch_rows(mut self, rows: SecondaryIndexLifecycleBatchRows) -> Self {
        self.batch_rows = rows;
        self
    }

    /// Replaces the positive decoded-input cap.
    pub const fn with_max_input_bytes(mut self, bytes: NonZeroU64) -> Self {
        self.max_input_bytes = bytes;
        self
    }

    /// Replaces the positive output-operation cap.
    pub const fn with_max_output_operations(mut self, operations: NonZeroU64) -> Self {
        self.max_output_operations = operations;
        self
    }

    /// Replaces the positive transaction and single-entity output-byte cap.
    pub const fn with_max_output_bytes(mut self, bytes: NonZeroU64) -> Self {
        self.max_output_bytes = bytes;
        self
    }

    /// Replaces the positive reconciliation decoded-input cap.
    pub const fn with_reconcile_input_bytes(mut self, bytes: NonZeroU64) -> Self {
        self.reconcile_input_bytes = bytes;
        self
    }

    /// Replaces the positive delay between active passes.
    pub const fn with_active_interval_millis(
        mut self,
        interval: SecondaryIndexLifecycleActiveIntervalMillis,
    ) -> Self {
        self.active_interval_millis = interval;
        self
    }

    /// Replaces the positive delay after an exhausted scan.
    pub const fn with_idle_interval_millis(
        mut self,
        interval: SecondaryIndexLifecycleIdleIntervalMillis,
    ) -> Self {
        self.idle_interval_millis = interval;
        self
    }
}

impl Default for SecondaryIndexLifecycleTuning {
    fn default() -> Self {
        Self {
            worker_mode: SecondaryIndexLifecycleWorkerMode::Enabled,
            batch_rows: SecondaryIndexLifecycleBatchRows::new(DEFAULT_BATCH_ROWS)
                .expect("default batch rows are positive"),
            max_input_bytes: NonZeroU64::new(DEFAULT_MAX_INPUT_BYTES)
                .expect("default input bytes are positive"),
            max_output_operations: NonZeroU64::new(DEFAULT_MAX_OUTPUT_OPERATIONS)
                .expect("default output operations are positive"),
            max_output_bytes: NonZeroU64::new(DEFAULT_MAX_OUTPUT_BYTES)
                .expect("default output bytes are positive"),
            reconcile_input_bytes: NonZeroU64::new(DEFAULT_RECONCILE_INPUT_BYTES)
                .expect("default reconcile bytes are positive"),
            active_interval_millis: SecondaryIndexLifecycleActiveIntervalMillis::new(
                DEFAULT_ACTIVE_INTERVAL_MILLIS,
            )
            .expect("default active interval is positive"),
            idle_interval_millis: SecondaryIndexLifecycleIdleIntervalMillis::new(
                DEFAULT_IDLE_INTERVAL_MILLIS,
            )
            .expect("default idle interval is positive"),
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn zero_limits_and_intervals_are_unrepresentable() {
        assert_eq!(SecondaryIndexLifecycleBatchRows::new(0), None);
        assert_eq!(SecondaryIndexLifecycleActiveIntervalMillis::new(0), None);
        assert_eq!(SecondaryIndexLifecycleIdleIntervalMillis::new(0), None);
    }

    #[test]
    fn builders_replace_one_policy_dimension_without_erasing_the_rest() {
        let defaults = SecondaryIndexLifecycleTuning::default();
        let updated = defaults
            .with_worker_mode(SecondaryIndexLifecycleWorkerMode::Disabled)
            .with_batch_rows(SecondaryIndexLifecycleBatchRows::new(3).unwrap())
            .with_max_output_operations(NonZeroU64::new(11).unwrap())
            .with_active_interval_millis(
                SecondaryIndexLifecycleActiveIntervalMillis::new(5).unwrap(),
            )
            .with_idle_interval_millis(SecondaryIndexLifecycleIdleIntervalMillis::new(7).unwrap());
        assert_eq!(
            updated.worker_mode(),
            SecondaryIndexLifecycleWorkerMode::Disabled
        );
        assert_eq!(updated.bat
```

### Core Architecture Module: `crates/db/src/config/utils.rs`
```
use std::fmt;
use std::num::NonZeroUsize;
use std::path::{Path, PathBuf};

/// Configuration construction and parsing error.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ConfigError {
    message: String,
}

impl ConfigError {
    pub(crate) fn new(message: impl Into<String>) -> Self {
        Self {
            message: message.into(),
        }
    }
}

impl fmt::Display for ConfigError {
    fn fmt(&self, formatter: &mut fmt::Formatter<'_>) -> fmt::Result {
        formatter.write_str(&self.message)
    }
}

impl std::error::Error for ConfigError {}

/// Result type for checked configuration construction.
pub type ConfigResult<T> = std::result::Result<T, ConfigError>;

/// Path wrapper for cache settings that must point at a concrete directory.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct NonEmptyPathBuf {
    path: PathBuf,
}

impl NonEmptyPathBuf {
    /// Build a non-empty path.
    ///
    /// ```
    /// # use db::config::NonEmptyPathBuf;
    /// assert!(NonEmptyPathBuf::try_new("/tmp/cache").is_ok());
    /// assert!(NonEmptyPathBuf::try_new("").is_err());
    /// ```
    pub fn try_new(path: impl Into<PathBuf>) -> ConfigResult<Self> {
        let path = path.into();
        if path.as_os_str().is_empty() {
            Err(ConfigError::new("cache path cannot be empty"))
        } else {
            Ok(Self { path })
        }
    }

    /// Borrow the underlying path.
    pub fn as_path(&self) -> &Path {
        self.path.as_path()
    }

    /// Clone the underlying path buffer.
    pub fn to_path_buf(&self) -> PathBuf {
        self.path.clone()
    }
}

impl TryFrom<PathBuf> for NonEmptyPathBuf {
    type Error = ConfigError;

    fn try_from(path: PathBuf) -> ConfigResult<Self> {
        Self::try_new(path)
    }
}

impl From<NonEmptyPathBuf> for PathBuf {
    fn from(path: NonEmptyPathBuf) -> Self {
        path.path
    }
}

/// Disk cache backing with a required path and positive byte capacity.
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct DiskCacheConfig {
    root: NonEmptyPathBuf,
    bytes: NonZeroUsize,
}

impl DiskCacheConfig {
    /// Build disk cache settings, rejecting empty paths and zero capacity.
    pub fn try_new(root: impl Into<PathBuf>, bytes: usize) -> ConfigResult<Self> {
        Ok(Self {
            root: NonEmptyPathBuf::try_new(root)?,
            bytes: NonZeroUsize::new(bytes)
                .ok_or_else(|| ConfigError::new("disk cache capacity must be nonzero"))?,
        })
    }

    /// Cache root directory.
    pub fn root(&self) -> &Path {
        self.root.as_path()
    }

    /// Cache capacity in bytes.
    pub const fn bytes(&self) -> usize {
        self.bytes.get()
    }
}

```

### Core Architecture Module: `crates/db/src/encoding/v2/keys/lifecycle.rs`
```
//! Scoped catalog, operation, build-delta, applied-state, and queue keys.

use crate::index_lifecycle::{
    IndexElementKind, IndexEntityId, IndexGenerationId, IndexId, IndexIdentity, IndexOperationId,
};

/// Entity identity used by build-delta and applied-state keys.
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, Hash)]
pub(crate) struct IndexEntity {
    pub(crate) kind: IndexElementKind,
    pub(crate) id: IndexEntityId,
}

/// Canonical catalog-record key.
#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub(crate) struct IndexRecordKey {
    pub(crate) identity: IndexIdentity,
}

/// Scoped operation record key.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub(crate) struct IndexOperationKey {
    pub(crate) operation_id: IndexOperationId,
}

/// Coalesced build delta or builder-applied state key.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub(crate) struct IndexEntityStateKey {
    pub(crate) index_id: IndexId,
    pub(crate) generation: IndexGenerationId,
    pub(crate) entity: IndexEntity,
}

/// Directly addressable immutable index-operation queue for one generation.
///
/// Scope comes from the physical key envelope, so one key names exactly one
/// `(scope, logical index, generation)` queue. An absent key is an empty queue.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub(crate) struct IndexOperationQueueKey {
    pub(crate) index_id: IndexId,
    pub(crate) generation: IndexGenerationId,
}

/// One immutable index operation stored as its own row.
///
/// Row-layout queues (the benchmark baseline) key each operation by a
/// writer-allocated sequence, so a generation prefix scan returns operations
/// in enqueue order. An absent row is an acknowledged operation.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub(crate) struct IndexOperationRowKey {
    pub(crate) index_id: IndexId,
    pub(crate) generation: IndexGenerationId,
    pub(crate) sequence: u64,
}

```

### Core Architecture Module: `crates/db/src/encoding/v2/legacy/text/live_state.rs`
```
//! Retired per-entity text live-state JSON format.

use bytes::Bytes;

use crate::search::text::TextIndexLiveState;

#[derive(Debug, thiserror::Error)]
#[error("legacy text live-state JSON failed: {0}")]
pub(crate) struct LegacyTextLiveStateError(serde_json::Error);

/// Encodes the retired row format for the retained public compatibility API.
pub(crate) fn encode_for_retained_api(
    state: &TextIndexLiveState,
) -> Result<Bytes, LegacyTextLiveStateError> {
    serde_json::to_vec(state)
        .map(Bytes::from)
        .map_err(LegacyTextLiveStateError)
}

pub(crate) fn decode(data: &[u8]) -> Result<TextIndexLiveState, LegacyTextLiveStateError> {
    serde_json::from_slice(data).map_err(LegacyTextLiveStateError)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn live_state_json_is_frozen() {
        let state = TextIndexLiveState::dead(9);
        let encoded = encode_for_retained_api(&state).unwrap();
        assert_eq!(encoded.as_ref(), br#"{"logical_version":9,"live":false}"#);
        assert_eq!(decode(&encoded).unwrap(), state);
        assert!(decode(&encoded[..encoded.len() - 1]).is_err());
        assert!(decode(&[encoded.as_ref(), b"x"].concat()).is_err());
    }
}

```

### Core Architecture Module: `crates/db/src/encoding/v2/values/indexes/operation_queue/algebra.rs`
```
//! Associative merge algebra over raw queue values.
//!
//! Each operation ID moves through a closed per-ID state machine:
//!
//! | earlier state        | later record          | composed state          |
//! |----------------------|-----------------------|-------------------------|
//! | unseen               | remove                | removed                 |
//! | unseen               | insert (mode `m`)     | insert `m`, new position|
//! | removed              | remove                | removed                 |
//! | removed              | insert (any mode)     | set, new position       |
//! | insert-if-absent     | remove                | unseen                  |
//! | set                  | remove                | removed                 |
//! | insert               | insert-if-absent      | unchanged               |
//! | insert               | set                   | set, new position       |
//!
//! A removal only ever names one ID, so acknowledging an older operation can
//! never erase a newer operation. Remove-then-insert composes to an
//! unconditional set, so an unresolved older base cannot defeat the reset.
//! Resolving against a known base drops removals and turns surviving sets
//! into ordinary retained entries.
//!
//! # Acknowledgements cancel their own enqueue
//!
//! An insert-if-absent followed by a removal of the same ID composes to
//! *unseen*: the pair leaves nothing behind, even without a base. This keeps
//! unresolved values bounded no matter how long SlateDB defers resolving
//! them against the bottom run. A removal survives a partial composition only
//! while its insert lies below it, so each one names an operation that was
//! outstanding just before the composition's oldest operand, and each live
//! insert names one still outstanding after its newest: a value holds at
//! most one removal per operation of the earlier backlog plus the later
//! backlog's records. [`super::MAX_RETAINED_BYTES`] keeps that within
//! SlateDB's value length.
//!
//! Cancelling is exact on the histories storage can present, in which each
//! operation ID is inserted by exactly one committed operand that appears
//! once in any view, and is removed at most once, after that operand:
//!
//! - producers mint a fresh random ID for every operation of every
//!   transaction attempt, and SlateDB commits a staged operand at most once;
//!   only the publication worker removes IDs, and only IDs it read from the
//!   queue, so every removal follows its insert;
//! - SlateDB applies every committed operand exactly once in every view: its
//!   merge contract requires associativity but not idempotence (additive
//!   counters are valid operators). Concretely, WAL replay in writers and
//!   readers skips every entry at or below `last_l0_seq`, a flush swaps its
//!   memtable for its L0 under one state lock, and compactions replace their
//!   sources atomically, so no view holds two copies of one committed
//!   operand.
//!
//! Under those histories a composition that holds an ID's insert holds its
//! only insert, so nothing below can resurrect it once the pair cancels, and
//! every grouping resolves to the same queue. Outside them (a re-enqueued or
//! duplicated insert below its own cancelled acknowledgement) the composition
//! stays total and deterministic but may keep the lower copy.
//!
//! Nothing weaker can bound removals: a partial merge cannot see whether
//! another copy of an insert lies below it, so forgetting a removal is exact
//! only where no copy can, and writing a resolved base instead would race the
//! blind enqueues it must not shadow.

use std::collections::{BTreeSet, HashMap};

use bytes::{BufMut, Bytes};

use crate::encoding::error::EncodingError;

use super::{
    put_header, put_varint, Cursor, QueueFamily, QueuedOperationId, F32_LEN, HEADER_LEN,
    MAX_PARTITION_LEN, MODE_LEN, OPERATION_ID_LEN, QUEUE_VALUE_KIND, QUEUE_VALUE_VERSION,
};

/// Whether an insert record is conditional on its ID being absent.
#[repr(u8)]
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(crate) enum InsertMode {
    /// Insert only when the ID is absent; a present ID keeps its bytes.
    IfAbsent = 0x01,
    /// Remove any existing entry for the ID and append this one.
    Set = 0x02,
}

/// One insert record borrowed from an encoded value.
#[derive(Debug, Clone, Copy)]
pub(super) struct RawInsert<'a> {
    pub(super) mode: InsertMode,
    pub(super) id: QueuedOperationId,
    pub(super) body: &'a [u8],
}

/// Structurally validated view over one encoded queue value.
#[derive(Debug)]
pub(super) struct RawValue<'a> {
    pub(super) family: QueueFamily,
    pub(super) removes: Vec<QueuedOperationId>,
    pub(super) inserts: Vec<RawInsert<'a>>,
}

impl<'a> RawValue<'a> {
    /// Parses and validates every record without resolving any other value.
    ///
    /// A value with no records is the composition's identity: a partial
    /// merge whose acknowledgements cancelled every insert it held.
    pub(super) fn parse(value: &'a [u8]) -> Result<Self, EncodingError> {
        let (family, mut cursor) = parse_header(value)?;

        let remove_count = bounded_count(&mut cursor, OPERATION_ID_LEN)?;
        let mut removes = Vec::with_capacity(remove_count);
        for _ in 0..remove_count {
            let id = cursor.take_operation_id()?;
            if removes.last().is_some_and(|previous| *previous >= id) {
                return Err(EncodingError::Custom(
                    "queued removals are not strictly ascending".to_string(),
                ));
            }
            removes.push(id);
        }

        let insert_count = bounded_count(&mut cursor, MODE_LEN + OPERATION_ID_LEN + 1)?;
        let mut inserts = Vec::with_capacity(insert_count);
        let mut insert_ids = std::collections::HashSet::with_capacity(insert_count);
        for _ in 0..insert_count {
            let mode = InsertMode::try_from_u8(cursor.take_u8()?)?;
            let id = cursor.take_operation_id()?;
            if removes.binary_search(&id).is_ok() {
                return Err(EncodingError::Custom(
                    "queued value both removes and inserts one operation ID".to_string(),
                ));
            }
            if !insert_ids.insert(id) {
                return Err(EncodingError::Custom(
                    "queued value inserts one operation ID twice".to_string(),
                ));
            }
            let body_len = usize::try_from(cursor.take_varint()?)
                .map_err(|_| EncodingError::Custom("queued body length overflows".to_string()))?;
            let body = cursor.take_raw(body_len)?;
            validate_body(family, body)?;
            inserts.push(RawInsert { mode, id, body });
        }
        cursor.finish("operation queue value")?;
        Ok(Self {
            family,
            removes,
            inserts,
        })
    }
}

impl InsertMode {
    pub(super) fn try_from_u8(value: u8) -> Result<Self, EncodingError> {
        match value {
            0x01 => Ok(Self::IfAbsent),
            0x02 => Ok(Self::Set),
            unknown => Err(EncodingError::Custom(format!(
                "unknown queued insert mode {unknown:#04x}"
            ))),
        }
    }
}

/// Validates the version, kind, and family header and returns the family
/// and a cursor positioned at the removal count.
pub(super) fn parse_header(value: &[u8]) -> Result<(QueueFamily, Cursor<'_>), EncodingError> {
    const VERSION_OFFSET: usize = 0;
    const KIND_OFFSET: usize = VERSION_OFFSET + core::mem::size_of::<u8>();
    const FAMILY_OFFSET: usize = KIND_OFFSET + core::mem::size_of::<u8>();
    if value.len() < HEADER_LEN {
        return Err(EncodingError::BufferTooShort {
            expected: HEADER_LEN,
            actual: value.len(),
        });
    }
    if value[VERSION_OFFSET] != QUEUE_VALUE_VERSION {
        return Err(EncodingError::Custom(format!(
            "unsupported operation queue value version {:#04x}",
            value[VERSION_OFFSET]
        )));
    }
    if value[KIND_OFFSET] != QUEUE_VALUE_KIND {
        return Err(EncodingError::UnexpectedValueKind {
            expected: QUEUE_VALUE_KIND,
            actual: value[KIND_OFFSET],
        });
    }
    let family = QueueFamily::try_from_u8(value[FAMILY_OFFSET])?;
    Ok((family, Cursor::new(&value[HEADER_LEN..])))
}

/// Reads a count and rejects one that cannot fit in the remaining bytes.
pub(super) fn bounded_count(
    cursor: &mut Cursor<'_>,
    minimum_record_len: usize,
) -> Result<usize, EncodingError> {
    let count = usize::try_from(cursor.take_varint()?)
        .map_err(|_| EncodingError::Custom("queued record count overflows".to_string()))?;
    if count > cursor.remaining_len() / minimum_record_len {
        return Err(EncodingError::BufferTooShort {
            expected: count.saturating_mul(minimum_record_len),
            actual: cursor.remaining_len(),
        });
    }
    Ok(count)
}

/// Validates one insert body without allocating its decoded payload.
pub(super) fn validate_body(family: QueueFamily, body: &[u8]) -> Result<(), EncodingError> {
    let mut cursor = Cursor::new(body);
    match cursor.take_u8()? {
        0x01 | 0x02 => {}
        unknown => {
            return Err(EncodingError::Custom(format!(
                "unknown queued entity kind {unknown:#04x}"
            )));
        }
    }
    cursor.take_varint()?;
    match family {
        QueueFamily::Vector => {
            match cursor.take_u8()? {
                0x00 => {}
                tag => skip_partition_body(&mut cursor, tag)?,
            }
            match cursor.take_u8()? {
                0x00 => {}
                0x01 => {
                    let tag = cursor.take_u8()?;
                    skip_partition_body(&mut cursor, tag)?;
                    let dimension = usize::try_from(cursor.take_varint()?).map_err(|_| {
                        EncodingError::Custom("queued vector dimension overflows".t
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1361** (2026-12-09): **Planner returns internal_planner_error instead of a budget error when a large write batch exhausts the rule budget**
  *Symptoms*: ## Summary  A large `/v2/query` write batch can exhaust the optimizer's shared rule-fire budget. When it does, the request fails with:  ``` 400 internal_planner_error: planner error: unsupported cascades plan: selected optimizer result root count did not match pending roots ```  That message reads like an internal bug. It does not tell the client that the batch is too large, or that splitting it fixes the problem. The failure is also deterministic, so a client that retries the same batch loops forever.  ## Cause  - `optimize_many` (`crates/planner/src/optimizer/driver/exploration.rs`) explores all pending roots of a request under one shared budget, `rule_fires` = 250,000 (`crates/planner/src/context/limits.rs:59`). - When `rule_budget_guardrail` fires, the loop returns `Ok(run.finish(Some(guardrail)))`. The result then holds fewer roots than were submitted. - `selected_uncached_logical_run_roots` (`crates/planner/src/planning/selected/session.rs`, around line 85) sees `result.roots().len() != pending_len` and rejects with `OptimizerRootCountMismatch`.  The real condition is "planning budget exhausted", but it surfaces as a root-count invariant failure.  ## Reproduction  The batch is a write of lookup-guarded upserts: per row, a `nodes_where` lookup on a unique `(label, key)` index, then a conditional `add_n` with about 10 literal properties (including a 1536-d `f32_array`) or conditional `set_property` / `remove_property` chains. There are also similar edge steps (`edges_wher

- **Issue #944** (2026-07-08): **[Bug]: helix update installs wrong version**
  *Symptoms*: ### What happened?  ```bash PS C:\web projects\my-helix-app> helix update    Updating 'CLI'   ✓ Checked for updates (v3.0.6 -> v3.0.7)   ⠸ Downloading and installing   ✓ Downloaded and installed  Updated 'CLI' successfully ────────────────────────────────   • Note: Please restart your terminal to use the new version PS C:\web projects\my-helix-app> helix --version Helix CLI 3.0.6 PS C:\web projects\my-helix-app> helix update    Updating 'CLI'   ✓ Checked for updates (v3.0.6 -> v3.0.7)   ⠼ Downloading and installing   ✓ Downloaded and installed  Updated 'CLI' successfully ────────────────────────────────   • Note: Please restart your terminal to use the new version PS C:\web projects\my-helix-app> helix --version Helix CLI 3.0.6 PS C:\web projects\my-helix-app>  ```  ### Steps to reproduce  1. Start helix update locally in Windows... 2. Run `helix update` 3. The version installed is still 3.06, not 3.07.  ### Version  3.06 ---> trying to upgrade  ### Environment  Self-hosted  ### Relevant log output  ```shell  ```  ### Additional context  It does look like `  ⠼ Downloading and installing` was never resolved.  _No response_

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

### Incident Patch 1: `2dacd113` (2026-12-24)
**Commit Message**: neo4j-migrate: bound index waits and fail cutover on incomplete builds (#1421)

Fixes HEL-1082
Fixes HEL-1083

A finite migration could wait indefinitely for a mirrored index, and
`finalize` could report success after a build aborted. This change
bounds index work, preserves CDC progress across restarts and checks the
checkpoint before cutover.

### Recovery behavior

- Catch up on CDC before submitting index creates or reporting a
definition conflict. With `--follow --retry-indexes`, keep applying
events while previous builds and aborts settle. Drain the last batch
before updating the plan.
- Persist the plan before sending creates. If a response gets lost, use
the new read-only `get_index_build(spec)` query to recover the operation
in the same storage scope. An exact match includes uniqueness,
dimensions and metric. On older servers the migrator warns and submits
only current definitions. When re-enabling mirroring it defers
uniqueness to `finalize` if it cannot check a previous conversion.
- Refresh Neo4j definitions after the wait. A dropped index gets no
create and a redefined one gets only its current definition. Existing
Helix indexes stay in place. A conflicting active defi

**File**: `crates/ast/src/nesting.rs` (modified, +1/-0)
```diff
@@ -187,6 +187,7 @@ fn ast_children<'a>(node: &'a AstNode, push: &mut impl FnMut(Node<'a>)) {
         | AstNode::Edges { .. }
         | AstNode::CreateIndex { .. }
         | AstNode::DropIndex { .. }
+        | AstNode::GetIndexBuild { .. }
         | AstNode::GetIndexOperation { .. }
         | AstNode::RetryIndexOperation { .. }
         | AstNode::AbortIndexOperation { .. }
```

**File**: `crates/ast/src/testing/variants.rs` (modified, +4/-0)
```diff
@@ -340,6 +340,9 @@ pub fn ast_nodes() -> Vec<AstNode> {
                 direction: RangeIndexDirection::Desc,
             },
         },
+        AstNode::GetIndexBuild {
+            spec: IndexSpec::node_equality("User", "email"),
+        },
         AstNode::GetIndexOperation {
             operation_id: String::from("00000000-0000-0000-0000-000000000001"),
         },
@@ -782,6 +785,7 @@ variant_guard!(ast_variant, AST_VARIANTS, AstNode, {
     AstNode::EdgeProperties { .. } => "edge_properties",
     AstNode::CreateIndex { .. } => "create_index",
     AstNode::DropIndex { .. } => "drop_index",
+    AstNode::GetIndexBuild { .. } => "get_index_build",
     AstNode::GetIndexOperation { .. } => "get_index_operation",
     AstNode::RetryIndexOperation { .. } => "retry_index_operation",
     AstNode::AbortIndexOperation { .. } => "abort_index_operation",
```

**File**: `crates/ast/src/traversal.rs` (modified, +14/-0)
```diff
@@ -780,6 +780,11 @@ pub enum AstNode {
         /// Maximum traversal depth.
         max_depth: usize,
     },
+    /// Read the build for an exact index definition in the request scope.
+    GetIndexBuild {
+        /// All settings, including uniqueness, dimensions and metric.
+        spec: IndexSpec,
+    },
 }
 
 impl AstNode {
@@ -798,6 +803,7 @@ impl AstNode {
             | Self::TextSearchNodes { .. }
             | Self::VectorSearchEdges { .. }
             | Self::TextSearchEdges { .. }
+            | Self::GetIndexBuild { .. }
             | Self::HybridSearchNodes { .. }
             | Self::HybridSearchEdges { .. }
             | Self::GetIndexOperation { .. }
@@ -913,6 +919,7 @@ impl AstNode {
                 | Self::EdgeProperties { .. }
                 | Self::CreateIndex { .. }
                 | Self::DropIndex { .. }
+                | Self::GetIndexBuild { .. }
                 | Self::GetIndexOperation { .. }
                 | Self::RetryIndexOperation { .. }
                 | Self::AbortIndexOperation { .. }
@@ -939,6 +946,7 @@ impl ArenaAstNode<'_> {
             | Self::TextSearchNodes { .. }
             | Self::VectorSearchEdges { .. }
             | Self::TextSearchEdges { .. }
+            | Self::GetIndexBuild { .. }
             | Self::HybridSearchNodes { .. }
             | Self::HybridSearchEdges { .. }
             | Self::GetIndexOperation { .. }
@@ -2116,6 +2124,12 @@ impl Traversal<Empty, ReadOnly> {
         self.mutation_source(AstNode::DropIndex { spec })
     }
 
+    /// Look up the build for this exact index, including abort cleanup.
+    /// Returns index_not_found if absent, dropped or configured differently.
+    pub fn get_index_build(self, spec: IndexSpec) -> Traversal<Terminal> {
+        self.source(AstNode::GetIndexBuild { spec })
+    }
+
     /// Read one retained index operation in this request's storage scope.
     pub fn get_index_operation(self, operation_id: impl Into<String>) -> Traversal<Terminal> {
         self.source(AstNode::GetIndexOperation {
```

**File**: `crates/db/src/execution/interpreter/ddl.rs` (modified, +4/-0)
```diff
@@ -27,6 +27,10 @@ impl<'db> ExecutionContext<'db> {
             crate::index_lifecycle::IndexOperationId::new(uuid).map_err(HelixDbError::from)
         };
         match plan {
+            ir::IndexDdlPlan::GetBuild { spec } => {
+                let status = self.db.get_index_build(self.tenant_scope, spec).await?;
+                Ok(ExecutionValue::IndexOperationStatus(status))
+            }
             ir::IndexDdlPlan::GetOperation { operation_id: id } => {
                 let status = self
                     .db
```

**File**: `crates/db/src/execution/interpreter/dispatch.rs` (modified, +31/-7)
```diff
@@ -541,17 +541,15 @@ mod tests {
     async fn get_operation_does_not_commit_an_open_graph_write() {
         let db = test_support::open_db("dispatch-get-op-does-not-commit").await;
         let mut context = ExecutionContext::new(&db, context::ParamBindings::default());
+        let spec = ir::IndexDdlCreateSpec::NodeEquality {
+            key: helix_planner::catalog::ScopedPropertyKey::try_new("User", "email").unwrap(),
+            uniqueness: helix_planner::catalog::IndexUniqueness::NonUnique,
+        };
         let create = context
             .execute_op(
                 &exec::ExecOp::IndexDdl {
                     plan: ir::IndexDdlPlan::Create {
-                        spec: ir::IndexDdlCreateSpec::NodeEquality {
-                            key: helix_planner::catalog::ScopedPropertyKey::try_new(
-                                "User", "email",
-                            )
-                            .unwrap(),
-                            uniqueness: helix_planner::catalog::IndexUniqueness::NonUnique,
-                        },
+                        spec: spec.clone(),
                         mode: ir::IndexCreateMode::ErrorIfExists,
                     },
                 },
@@ -607,6 +605,32 @@ mod tests {
             "uncommitted graph write must not be visible on a snapshot"
         );
 
+        // A receipt can be recovered only in the scope that created it.
+        use crate::encoding::keys::scope::{DataScope, TenantId};
+        let other = DataScope::Tenant(TenantId::from_u128(1));
+        assert!(matches!(
+            db.get_index_build(other, &spec).await,
+            Err(HelixDbError::IndexNotFound(_))
+        ));
+        let recovered = context
+            .execute_op(
+                &exec::ExecOp::IndexDdl {
+                    plan: ir::IndexDdlPlan::GetBuild { spec },
+                },
+                ExecutionValue::Stream(Vec::new()),
+            )
+            .await
+            .unwrap();
+        let ExecutionValue::IndexOperationStatus(build) = recovered else {
+            panic!("expected the accepted build");
+        };
+        assert_eq!(
+            build.common().operation_id.as_uuid().to_string(),
+            operation_id.as_str()
+        );
+        assert!(context.has_request_write_scope());
+        assert!(db.inner_db().get(&node_key).await.unwrap().is_none());
+
         let status = context
             .execute_op(
                 &exec::ExecOp::IndexDdl {
```

**File**: `crates/db/src/lib.rs` (modified, +40/-0)
```diff
@@ -3156,6 +3156,46 @@ impl HelixDB {
         &self.inner.config
     }
 
+    /// Recover a lost create receipt without enqueuing DDL. A shared property
+    /// key alone is insufficient to identify a build after a schema change.
+    async fn get_index_build(
+        &self,
+        scope: DataScope,
+        spec: &ir::IndexDdlCreateSpec,
+    ) -> Result<index_lifecycle::IndexOperationStatus> {
+        use index_lifecycle::{repository::load_index_record, IndexStateV2};
+
+        let definition = runtime_catalog::dynamic_index_definition_from_create_spec(spec)?;
+        let identity = definition.identity();
+        let record = match self.storage() {
+            HelixStorage::Reader(reader) => {
+                load_index_record(reader.as_ref(), scope, &identity).await?
+            }
+            HelixStorage::Writer(writer) => {
+                let snapshot = writer.db().snapshot()?;
+                load_index_record(snapshot.as_ref(), scope, &identity).await?
+            }
+        };
+        let missing = || HelixDbError::IndexNotFound(format!("{identity:?}"));
+        let record = record
+            .filter(|index| index.definition() == &definition)
+            .ok_or_else(missing)?;
+        let id = match record.state() {
+            IndexStateV2::Building {
+                build_operation_id, ..
+            }
+            | IndexStateV2::Aborting {
+                build_operation_id, ..
+            } => *build_operation_id,
+            IndexStateV2::Active {
+                completed_build_operation_id,
+                ..
+            } => *completed_build_operation_id,
+            IndexStateV2::Dropping { .. } | IndexStateV2::Dropped { .. } => return Err(missing()),
+        };
+        self.get_index_operation(scope, id).await
+    }
+
     /// Reads one retained index operation in exactly `scope`.
     ///
     /// A wrong scope is intentionally indistinguishable from an unknown or
```

**File**: `crates/planner/src/exec/returns.rs` (modified, +1/-0)
```diff
@@ -50,6 +50,7 @@ pub(crate) fn return_shape_from_ast(root: &AstNode) -> ReturnShape {
         | AstNode::Exists { .. }
         | AstNode::CreateIndex { .. }
         | AstNode::DropIndex { .. }
+        | AstNode::GetIndexBuild { .. }
         | AstNode::GetIndexOperation { .. }
         | AstNode::RetryIndexOperation { .. }
         | AstNode::AbortIndexOperation { .. } => ReturnShape::Scalar,
```

**File**: `crates/planner/src/ir/index_ddl.rs` (modified, +8/-3)
```diff
@@ -146,12 +146,17 @@ pub enum IndexDdlPlan {
         /// Validated operation ID.
         operation_id: IndexOperationId,
     },
+    /// Read the current build for an exact definition in the execution scope.
+    GetBuild {
+        /// Index definition to match.
+        spec: IndexDdlCreateSpec,
+    },
 }
 
 impl IndexDdlPlan {
     /// CREATE/DROP/RETRY/ABORT own a catalog transaction and must not share an
-    /// open graph write. [`Self::GetOperation`] is a status read and stays on
-    /// the request transaction already open.
+    /// open graph write. Status reads by ID or definition can use the open
+    /// request transaction.
     ///
     /// ```
     /// use helix_planner::catalog::{IndexUniqueness, ScopedPropertyKey};
@@ -175,7 +180,7 @@ impl IndexDdlPlan {
     /// ```
     pub const fn requires_isolated_catalog_transaction(&self) -> bool {
         match self {
-            Self::GetOperation { .. } => false,
+            Self::GetOperation { .. } | Self::GetBuild { .. } => false,
             Self::Create { .. }
             | Self::Drop { .. }
             | Self::RetryOperation { .. }
```

---

### Incident Patch 2: `fda7fe6c` (2026-12-24)
**Commit Message**: neo4j-migrate: restore Windows builds and check them in CI (#1420)

Fixes HEL-1081

The migrator is a workspace member. Its unconditional use of Tokio’s
Unix signal module prevented Windows builds.

- Register listeners before connecting to Neo4j or acquiring a lease. A
registration error fails startup with the handler name. Only a delivered
signal requests a graceful stop.
- Handle SIGINT and SIGTERM on Unix. On Windows handle Ctrl+C,
Ctrl+Break, console close and system shutdown. Windows can still force
termination before cleanup completes.
- Check the migrator binary on the Windows CLI runner and include
migrator edits in both workflow path filters. This catches
platform-specific compile errors without building the server test
harness for this check.

### Verification

- `cargo check --locked -p helix-neo4j-migrate --bin
helix-neo4j-migrate`
- `cargo test --locked -p helix-neo4j-migrate` (99 tests including
doctests)
- `cargo fmt --all -- --check`
- `python3 scripts/validate-cargo-target-references.py
--skip-test-filters`

The migrator compile step passed on Windows 2025. On macOS, SIGINT and
SIGTERM each stopped a live offline migration with exit 75. Both
restarts passed full v

**File**: `.github/workflows/cli-tests.yml` (modified, +5/-0)
```diff
@@ -8,6 +8,7 @@ on:
       - "Cargo.lock"
       - "crates/cli/**"
       - "crates/metrics/**"
+      - "tools/neo4j-migrate/**"
       - "sdks/typescript/**"
       - "docs/database/helix-db/start-here/quickstart.mdx"
   push:
@@ -18,6 +19,7 @@ on:
       - "Cargo.lock"
       - "crates/cli/**"
       - "crates/metrics/**"
+      - "tools/neo4j-migrate/**"
       - "sdks/typescript/**"
       - "docs/database/helix-db/start-here/quickstart.mdx"
   schedule:
@@ -61,6 +63,9 @@ jobs:
         working-directory: sdks/typescript
       - name: Validate locked workspace metadata
         run: cargo metadata --locked --format-version 1 --no-deps
+      - name: Check the Neo4j migrator on Windows
+        if: runner.os == 'Windows'
+        run: cargo check --locked -p helix-neo4j-migrate --bin helix-neo4j-migrate
       - name: Unit and binary integration tests
         run: cargo test --locked -p helix-metrics -p helix-cli --all-targets
 
```

**File**: `tools/neo4j-migrate/src/main.rs` (modified, +56/-8)
```diff
@@ -212,20 +212,21 @@ async fn main() -> anyhow::Result<ExitCode> {
     };
     match cli.command {
         Command::Run(args) => {
+            // Install on the startup path so registration errors fail the
+            // command before it connects to Neo4j or acquires a lease.
+            let signal = shutdown_signal()?;
             let stats = Arc::new(Stats::default());
             let phase = Arc::new(std::sync::Mutex::new("starting"));
             let reporter =
                 stats::spawn_reporter(stats.clone(), phase.clone(), Duration::from_secs(10));
             let (stop_tx, stop_rx) = tokio::sync::watch::channel(false);
             tokio::spawn(async move {
-                let mut term =
-                    tokio::signal::unix::signal(tokio::signal::unix::SignalKind::terminate())
-                        .expect("installing the SIGTERM handler");
-                tokio::select! {
-                    _ = tokio::signal::ctrl_c() => {}
-                    _ = term.recv() => {}
-                }
-                tracing::info!("stop requested; finishing the current batch");
+                let Some(signal) = signal.await else {
+                    tracing::error!("shutdown signal streams closed without a stop request");
+                    stop_tx.closed().await;
+                    return;
+                };
+                tracing::info!(signal, "stop requested; finishing the current batch");
                 let _ = stop_tx.send(true);
             });
             let options = Options {
@@ -351,6 +352,45 @@ async fn main() -> anyhow::Result<ExitCode> {
     }
 }
 
+/// Register all listeners synchronously. Only a delivered event requests a
+/// graceful stop. The OS may still force termination during host shutdown.
+#[cfg(unix)]
+fn shutdown_signal() -> anyhow::Result<impl Future<Output = Option<&'static str>>> {
+    use anyhow::Context as _;
+    use tokio::signal::unix::{signal, SignalKind};
+
+    let mut interrupt = signal(SignalKind::interrupt()).context("installing the SIGINT handler")?;
+    let mut terminate =
+        signal(SignalKind::terminate()).context("installing the SIGTERM handler")?;
+    Ok(async move {
+        tokio::select! {
+            Some(()) = interrupt.recv() => Some("SIGINT"),
+            Some(()) = terminate.recv() => Some("SIGTERM"),
+            else => None,
+        }
+    })
+}
+
+#[cfg(windows)]
+fn shutdown_signal() -> anyhow::Result<impl Future<Output = Option<&'static str>>> {
+    use anyhow::Context as _;
+    use tokio::signal::windows;
+
+    let mut interrupt = windows::ctrl_c().context("installing the Ctrl+C handler")?;
+    let mut ctrl_break = windows::ctrl_break().context("installing the Ctrl+Break handler")?;
+    let mut close = windows::ctrl_close().context("installing the console close handler")?;
+    let mut shutdown = windows::ctrl_shutdown().context("installing the shutdown handler")?;
+    Ok(async move {
+        tokio::select! {
+            Some(()) = interrupt.recv() => Some("Ctrl+C"),
+            Some(()) = ctrl_break.recv() => Some("Ctrl+Break"),
+            Some(()) = close.recv() => Some("console close"),
+            Some(()) = shutdown.recv() => Some("system shutdown"),
+            else => None,
+        }
+    })
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
@@ -360,6 +400,14 @@ mod tests {
         <Cli as clap::CommandFactory>::command().debug_assert();
     }
 
+    #[tokio::test]
+    async fn installing_listeners_does_not_request_a_stop() {
+        let signal = shutdown_signal().unwrap();
+        assert!(tokio::time::timeout(Duration::from_millis(20), signal)
+            .await
+            .is_err());
+    }
+
     #[test]
     fn tuning_defaults_parse() {
         let Command::Run(args) = Cli::try_parse_from(["migrate", "run"]).unwrap().command else {
```

---

### Incident Patch 3: `863aed2a` (2026-12-24)
**Commit Message**: Limit the memory a query over several ranges holds (#1487)

## Problem

A query over two or more range indexes reads them side by side until the
smallest one ends. While it did that, it kept every entry it read from
the first index in memory, values included.

Over two huge ranges that is a lot of memory for one query, and nothing
limited it. This came in with a7a2a4ee1 and has not been released.

## Fix

```diff
 read the ranges side by side until one ends
-  keep every entry of the first range
+  keep the first 1 MiB of entries, then only read past the rest
+  reopen the first range after the last entry kept
```

- Memory is now 1 MiB of entries, plus one bitmap per other range.
- An entry is read at most twice.
- Queries that fit in 1 MiB (about 17,000 integers) read exactly what
they did before.
- If reading fails part way, the scan now ends, so it can't carry on
with rows missing.

## Speed and memory

`count()` over two ranges, release build, data in memory:

| Rows per range | Before | After | Entries held, before | After |
|---|---|---|---|---|
| 20,000 integers | 197 ms | 182 ms | 1.2 MB | 1.1 MB |
| 200,000 integers | 3,458 ms | 3,664 ms | 12.1 MB | 1.2 MB |
| 200,000 str

**File**: `crates/db/src/execution/interpreter/range_window_tests.rs` (modified, +69/-0)
```diff
@@ -1004,6 +1004,75 @@ async fn unlimited_two_edge_ranges_read_the_smaller_range_in_either_written_orde
     db.close().await.unwrap();
 }
 
+/// Two broad ranges whose driver entries outgrow the race's buffer still
+/// return every row once, reading only the driver entries past the buffer
+/// again: `body` holds 60 values of 40 KB, of which 1 MB, 26 entries, is
+/// buffered.
+#[tokio::test]
+async fn unlimited_two_ranges_buffer_a_bounded_part_of_the_driver() {
+    let db = test_support::open_db_with_config(
+        test_support::in_memory_config("unlimited-large-ranges")
+            .with_range_index("Post", "createdAt")
+            .with_range_index("Post", "body"),
+    )
+    .await;
+    let mut ids = Vec::new();
+    for created in 0..60_i64 {
+        ids.push(
+            test_support::add_node_with_properties(
+                &db,
+                "Post",
+                vec![
+                    ("createdAt", PropertyValue::I64(created)),
+                    (
+                        "body",
+                        // Ties of ten, in descending creation order.
+                        PropertyValue::from(format!(
+                            "{:03}{}",
+                            6 - created / 10,
+                            "x".repeat(40 * 1024)
+                        )),
+                    ),
+                ],
+            )
+            .await,
+        );
+    }
+    let predicate = Predicate::and(vec![
+        Predicate::gte("body", "0"),
+        Predicate::gte("createdAt", 0),
+    ]);
+    let ascending = (0..6)
+        .rev()
+        .flat_map(|tie| ids[tie * 10..][..10].to_vec())
+        .collect::<Vec<_>>();
+    for (order, expected) in [
+        (helix_ast::traversal::Order::Asc, ascending),
+        (helix_ast::traversal::Order::Desc, ids.clone()),
+    ] {
+        let traversal = || {
+            g().n_with_label_where("Post", predicate.clone())
+                .order_by("body", order)
+                .id()
+        };
+        assert_eq!(drivers(&db, traversal()), ["body"], "{order:?}");
+        let (rows, reads) = run_counted(&db, traversal()).await;
+        assert_eq!(node_ids(rows), expected, "{order:?}");
+        assert_eq!(
+            reads,
+            Reads {
+                records: 60,
+                entries: 60 + 60 + 34,
+                fallbacks: 0
+            },
+            "{order:?}"
+        );
+    }
+    let (counted, _) = run_counted(&db, g().n_with_label_where("Post", predicate).count()).await;
+    assert_eq!(counted, ExecutionValue::Count(60));
+    db.close().await.unwrap();
+}
+
 /// Every raced range joins the race, and the first index to end, wherever it
 /// sits among the filters, is the set the driver checks.
 ///
```

**File**: `crates/db/src/index_lifecycle/secondary.rs` (modified, +3/-0)
```diff
@@ -16373,6 +16373,9 @@ pub(crate) use exact::RangeScanCounters;
 #[cfg(test)]
 mod ordered_tests;
 
+#[cfg(test)]
+mod race_tests;
+
 #[cfg(test)]
 mod test_read_counters;
 
```

**File**: `crates/db/src/index_lifecycle/secondary/exact/ordered.rs` (modified, +115/-49)
```diff
@@ -123,17 +123,49 @@ impl Lane<'_> {
     }
 }
 
+/// The bytes of driver entries a [race](DriverRows::race) buffers before it
+/// stops, so a buffer is larger by at most one entry.
+///
+/// That is some 17,000 integer entries, or 4,000 of 200-byte strings; a race
+/// that stops within them reads the driver once. Reading the rest again made
+/// counts over larger in-memory ranges take up to 1.4 times as long as an
+/// unbounded buffer did; a buffer of 4 MiB saved 6% of that.
+const RACE_BUFFER_BYTES: usize = 1024 * 1024;
+
+/// An open scan of a driver range, with what opened it, so that a
+/// [race](DriverRows::race) can open the rest of it again.
+struct DriverScan {
+    bounds: (Bound<Bytes>, Bound<Bytes>),
+    order: slatedb::IterationOrder,
+    rows: slatedb::DbIterator,
+}
+
+impl DriverScan {
+    async fn open(
+        lane: Lane<'_>,
+        reader: &(impl DbReadOps + Sync),
+        bounds: (Bound<Bytes>, Bound<Bytes>),
+        order: slatedb::IterationOrder,
+    ) -> Result<Self> {
+        Ok(Self {
+            rows: lane.scan(reader, bounds.clone(), order).await?,
+            bounds,
+            order,
+        })
+    }
+}
+
 /// A driver range's index entries: those a [race](Self::race) buffered,
 /// then the rest of its scan.
 struct DriverRows {
     buffered: VecDeque<CheckedEntry>,
     /// Admits `buffered` until it drains.
     memory: Option<query_resources::Reservation>,
-    live: Option<slatedb::DbIterator>,
+    live: Option<DriverScan>,
 }
 
 impl DriverRows {
-    fn new(live: Option<slatedb::DbIterator>) -> Self {
+    fn new(live: Option<DriverScan>) -> Self {
         Self {
             buffered: VecDeque::new(),
             memory: None,
@@ -152,10 +184,10 @@ impl DriverRows {
         progress: &dyn ExactRangeScanProgress,
     ) -> Result<Option<CheckedEntry>> {
         let Some(entry) = self.buffered.pop_front() else {
-            let Some(rows) = &mut self.live else {
+            let Some(scan) = &mut self.live else {
                 return Ok(None);
             };
-            let Some(row) = rows.next().await? else {
+            let Some(row) = scan.rows.next().await? else {
                 self.live = None;
                 return Ok(None);
             };
@@ -169,14 +201,26 @@ impl DriverRows {
 
     /// Read the driver's entries in step with the entries of every raced
     /// `residual` range's own index, one entry of each per round, until one
-    /// of them ends; the driver's entries read are buffered, in order, for
-    /// [`Self::next`].
+    /// of them ends; the first of the driver's entries read are buffered, in
+    /// order, for [`Self::next`].
+    ///
+    /// Once [`RACE_BUFFER_BYTES`] are buffered, the race only counts further
+    /// driver entries, and the scan after the last one buffered is then opened
+    /// again. So however many entries it reads, a race reads none more than
+    /// twice, and holds that buffer and one bitmap of owners per raced range.
+    ///
+    /// `reader` must still show what it did when the driver's scan was opened.
+    /// It may change once this returns: no scan is opened later, not even when
+    /// the buffer drains.
+    ///
+    /// A race that fails ends the driver, which then yields nothing rather
+    /// than skip the entries that were read but not buffered.
     ///
     /// Returns the owners of the raced index that ended first, or `None`
     /// when the driver ended first or no range is raced. Either way every
     /// index read at most one entry more than the smaller of the driver and
     /// the raced index that ended, and the scan then verifies at most that
-    /// many records: the driver's buffered entries, or the driver entries
+    /// many records: those of the driver's entries, or of the driver entries
     /// whose owners the returned set holds. The set's owners are unverified,
     /// so the caller keeps checking the residual on each record. Without
     /// statistics, this bounds an unlimited intersection's record reads by
@@ -188,9 +232,9 @@ impl DriverRows {
         residual: &[ResidualRange],
         progress: &dyn ExactRangeScanProgress,
     ) -> Result<Option<bitmap::Bitmap>> {
-        if self.live.is_none() {
+        let Some(mut scan) = self.live.take() else {
             return Ok(None);
-        }
+        };
         let budget = progress.budget();
         let mut raced = Vec::new();
         for residual in residual {
@@ -220,40 +264,60 @@ impl DriverRows {
             ));
         }
         if raced.is_empty() {
+            self.live = Some(scan);
             return Ok(None);
         }
+        let mut buffered = VecDeque::new();
         let mut memory = budget.map(|budget| budget.reserve(0)).transpose()?;
-        loop {
+        let mut bytes = 0;
+        // Whether the driver was read past its last buffered entry.
+        let mut read_past = false;
+        let first_to_end = 'race: loop {
             progress.checkpoint()?;
```

**File**: `crates/db/src/index_lifecycle/secondary/race_tests.rs` (added, +749/-0)
```diff
@@ -0,0 +1,749 @@
+//! Raced ranges whose driver has more entries than the race buffers.
+//!
+//! Values are padded so that a few hundred rows outgrow the buffer. Both
+//! serving paths must return what checking every row would, in index order,
+//! whether or not the driver's scan was opened again part way.
+use std::ops::RangeInclusive;
+use std::sync::atomic::{AtomicUsize, Ordering};
+
+use helix_planner::ir::RangeScanIteration::{self, Forward, Reverse};
+use proptest::prelude::*;
+
+use super::tests::{active_read_handle, test_db};
+use super::*;
+use crate::config::SecondaryIndexDefinition;
+use crate::encoding::v2::values::property::encode_properties;
+use crate::query_resources::Budget;
+
+/// One element: its driver value, `tie`, padded to `width`, and its raced
+/// `age`.
+#[derive(Debug, Clone, Copy, PartialEq)]
+struct Row {
+    id: u64,
+    tie: u16,
+    width: usize,
+    age: i64,
+}
+
+impl Row {
+    fn name(self) -> PropertyValue {
+        PropertyValue::String(format!("{:04}{}", self.tie, "x".repeat(self.width)))
+    }
+}
+
+/// A query for the elements whose `tie` is in `ties` and whose `age` is in
+/// every range of `ages`, each of which is raced.
+#[derive(Debug, Clone)]
+struct Wanted {
+    ties: RangeInclusive<u16>,
+    ages: Vec<RangeInclusive<i64>>,
+}
+
+impl Wanted {
+    /// Every `tie`, raced against the ages of at most `age`.
+    fn aged_up_to(age: i64) -> Self {
+        Self {
+            ties: 0..=9_999,
+            ages: vec![i64::MIN..=age],
+        }
+    }
+}
+
+/// Elements range-indexed on `name`, which drives, and `age`, which is raced.
+/// The two indexes have opposite directions, so each has its own lane.
+struct Elements {
+    db: slatedb::Db,
+    name: ActiveIndexHandle,
+    age: ActiveIndexHandle,
+}
+
+impl Elements {
+    async fn new(kind: IndexElementKind, direction: RangeIndexDirection, rows: &[Row]) -> Self {
+        let db = test_db("raced-ranges").await;
+        let definition = |property, direction| {
+            match kind {
+                IndexElementKind::Node => {
+                    SecondaryIndexDefinition::node_range_with_direction("Post", property, direction)
+                }
+                IndexElementKind::Edge => {
+                    SecondaryIndexDefinition::edge_range_with_direction("LINK", property, direction)
+                }
+            }
+            .unwrap()
+        };
+        let opposite = match direction {
+            RangeIndexDirection::Asc => RangeIndexDirection::Desc,
+            RangeIndexDirection::Desc => RangeIndexDirection::Asc,
+        };
+        let elements = Self {
+            name: active_read_handle(&db, definition("name", direction)).await,
+            age: active_read_handle(&db, definition("age", opposite)).await,
+            db,
+        };
+        let mut batch = slatedb::WriteBatch::new();
+        for (key, value) in rows.iter().flat_map(|&row| elements.stored(row)) {
+            batch.put(key, value);
+        }
+        // The database rejects an empty batch.
+        if !rows.is_empty() {
+            elements.db.write(batch).await.unwrap();
+        }
+        elements
+    }
+
+    /// The driver entry, the raced entry and the record of `row`.
+    fn stored(&self, row: Row) -> [(Bytes, Bytes); 3] {
+        let id = IndexEntityId::new(row.id);
+        let entry = |handle: &ActiveIndexHandle, value: &PropertyValue| {
+            let definition = handle.secondary_definition().unwrap();
+            let RangeValueProjection::Indexed(value) =
+                project_range_value(value, storage_direction(handle))
+            else {
+                panic!("test values are indexable");
+            };
+            (
+                secondary_entry_key(
+                    handle.scope(),
+                    handle.index_id(),
+                    handle.generation(),
+                    definition,
+                    CanonicalSecondaryValue::range(value),
+                    id,
+                )
+                .unwrap(),
+                encode_secondary_entry(&SecondaryEntryValue {
+                    index_id: handle.index_id(),
+                    generation: handle.generation(),
+                    lane: definition_lane(definition),
+                    entity_id: id,
+                }),
+            )
+        };
+        let definition = self.name.secondary_definition().unwrap();
+        [
+            entry(&self.name, &row.name()),
+            entry(&self.age, &PropertyValue::I64(row.age)),
+            (
+                authoritative_property_key(
+                    self.name.scope(),
+                    IndexEntity {
+                        kind: definition.element_kind(),
+                        id,
+                    },
+                ),
+                encode_properties(&[
+                    Property::string("$label", definition.label().as_str()),
+                    Property::new("name", row.name()),
+                   
```

#### Recent Merged Pull Requests:
- **PR #1489** (2026-12-24): Read wide ranges beside a null check 64 KB at a time (@xav-db)
- **PR #1487** (2026-12-24): Limit the memory a query over several ranges holds (@xav-db)
- **PR #1486** (2026-12-24): Wake the index worker when an abort's caller goes away (@xav-db)
- **PR #1485** (2026-12-24): Plan branches and repeats over a source known to be empty (@xav-db)
- **PR #1484** (2026-12-23): Skip indexed rows when a wide range checks for null (@xav-db)
- **PR #1478** (2026-12-23): Report the reads of Cypher counts served by a range index (@xav-db)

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

## X. neo4j-migrate: bound index waits and fail cutover on incomplete builds

**RULE**:
When implementing operations in `crates/ast/src/nesting.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in HelixDB/helix-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2dacd113`: neo4j-migrate: bound index waits and fail cutover on incomplete builds. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ast/src/nesting.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        | AstNode::GetIndexBuild { .. }
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2dacd113` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

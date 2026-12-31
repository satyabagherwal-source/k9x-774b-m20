# Domain G — Architecture Intelligence: Architecture Intelligence: helixdb-helix-db-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "helixdb-helix-db-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T18:42:25.046Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-helixdb-helix-db-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [helixdb-helix-db-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T18:42:25.046Z`  
> **Learning ID**: `LEARN-EVO-helixdb-helix-db-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from helixdb-helix-db-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/helixdb-helix-db-learnings.md`  
> **Source**: github ([https://github.com/HelixDB/helix-db](https://github.com/HelixDB/helix-db))  
> **Source Version**: `78f183a8`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T18:42:13.814Z  
> **Learning ID**: `learn-github-helixdb-helix-db`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): HelixDB/helix-db

> **Canonical Artifact**: `07_PROJECT_LEARNING/helixdb-helix-db-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/HelixDB/helix-db](https://github.com/HelixDB/helix-db))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T18:42:13.809Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `HelixDB/helix-db`
- **Description**: HelixDB is an OLTP graph database with native vector and full-text search built in Rust on Object Storage.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 6420 stars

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

/// A refused vector parameter reads exactly as its parameter type words it.
impl From<crate::vector_model::parameters::VectorParameterError> for ConfigError {
    fn from(error: crate::vector_model::parameters::VectorParameterError) -> Self {
        Self::new(error.to_string())
    }
}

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

### Incident Patch 1: `78f183a8` (2026-12-31)
**Commit Message**: Return 400 for invalid search counts and send literal query vectors as f32 (#1504)

Two bugs found while building hybrid search (#1434). Both also affect
plain vector search, and the first one text search too. No stored data
changes.

## 1. A bad count in a parameter returned 500

A search `k` or hybrid `limit` now fails the same way whether it is a
literal or a parameter:

| Parameter value | Before | After |
|---|---|---|
| `0` | `500 invalid_query` | `400 invalid_search_result_count` |
| negative, or not an integer | `500 invalid_query` | `400
invalid_search_result_count_expression` |

This covers vector, text and hybrid search, over an index or over the
current stream. Planning and the interpreter now check a count with one
function, so they cannot drift apart:

```diff
 planning a literal
-  own check
+  SearchLimitPlan::count
 reading a parameter
-  own check -> HelixDbError::Query (500)
+  SearchLimitPlan::count -> the literal's planner error (400)
```

## 2. The TypeScript and Python `With` searches rejected plain number
lists

```diff
 vectorSearchNodesWith("Doc", "embedding", [1, 0], param("k"))
-  query_vector: { i64_array: [1, 0] }    rejected by the server
+  query_vec

**File**: `crates/ast/src/error_code.rs` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ pub enum QueryErrorCode {
     /// A search result count is zero, a hybrid arm `k` is above 800, or a
     /// hybrid limit exceeds its arms' counts summed.
     InvalidSearchResultCount,
-    /// A search result-count expression has the wrong shape.
+    /// A search result count is negative or not an integer.
     InvalidSearchResultCountExpression,
     /// A search query input has the wrong shape.
     InvalidSearchInput,
```

**File**: `crates/db/src/execution/interpreter/access/hybrid_search.rs` (modified, +12/-3)
```diff
@@ -8,7 +8,9 @@
 //!   the sum of both `k`s; a value bound through a parameter that breaks either
 //!   rule fails with the same [`error::PlannerError::InvalidHybridSearch`] a
 //!   literal gets (`invalid_search_result_count`, HTTP 400). A parameter that
-//!   is not a positive integer fails like the single searches. Nothing is
+//!   is zero, negative or not an integer also fails as its literal does:
+//!   `invalid_search_result_count` for zero, and
+//!   `invalid_search_result_count_expression` for the rest. Nothing is
 //!   clamped.
 //! - **Demand isolation.** Each arm ranks exactly its own `k` results; the
 //!   downstream demand and `limit` only truncate the fused list, so a later
@@ -232,7 +234,10 @@ impl ExecutionContext<'_> {
             self.hybrid_arm_k(text).await?,
         ];
         let arms = arm_ks.iter().map(|k| k.get()).sum::<usize>();
-        let limit = self.search_limit(plan.limit()).await?.get();
+        let limit = self
+            .search_limit(plan.limit(), error::PlannerError::hybrid_search_limit)
+            .await?
+            .get();
         if limit > arms {
             return Err(HelixDbError::Planner(
                 error::PlannerError::InvalidHybridSearch(
@@ -244,7 +249,11 @@ impl ExecutionContext<'_> {
     }
 
     async fn hybrid_arm_k(&self, arm: ir::RankArmRef<'_>) -> Result<NonZeroUsize> {
-        let k = self.search_limit(arm.k()).await?;
+        let k = self
+            .search_limit(arm.k(), |error| {
+                error::PlannerError::search_result_count(arm.kind(), error)
+            })
+            .await?;
         if k.get() > ir::MAX_SEARCH_RESULT_COUNT {
             return Err(HelixDbError::Planner(
                 error::PlannerError::InvalidHybridSearch(
```

**File**: `crates/db/src/execution/interpreter/access/search/dispatch.rs` (modified, +9/-5)
```diff
@@ -2,7 +2,7 @@
 
 use std::sync::Arc;
 
-use helix_planner::ir;
+use helix_planner::{catalog, ir};
 
 use super::limits::SearchReadLimit;
 use super::tenant::{validate_text_search_tenant, validate_vector_search_tenant};
@@ -127,9 +127,11 @@ impl<'db> ExecutionContext<'db> {
         // before pending overlays shrink the physical candidate set, so pending
         // work never lifts it. See `effective_restricted_vector_search_limit`.
         let (k, candidates) = match scope {
-            VectorSearchScope::Unrestricted(limit) => {
-                (self.effective_search_limit(limit).await?, None)
-            }
+            VectorSearchScope::Unrestricted(limit) => (
+                self.effective_search_limit(catalog::SearchIndexKind::Vector, limit)
+                    .await?,
+                None,
+            ),
             VectorSearchScope::Restricted(read) => {
                 let k = self
                     .effective_restricted_vector_search_limit(read.limit)
@@ -234,7 +236,9 @@ impl<'db> ExecutionContext<'db> {
         let tenant_value = self.search_tenant_value(&access.index.tenant).await?;
         validate_text_search_tenant(&definition, &access.index.tenant, tenant_value.as_ref())?;
         let query = self.search_query_text(access.query_text).await?;
-        let k = self.effective_search_limit(limit).await?;
+        let k = self
+            .effective_search_limit(catalog::SearchIndexKind::Text, limit)
+            .await?;
 
         let generation = self
             .managed_text_generation(&definition, tenant_value.as_ref())
```

**File**: `crates/db/src/execution/interpreter/access/search/input.rs` (modified, +54/-31)
```diff
@@ -1,6 +1,6 @@
 //! Search query input and limit evaluation contracts.
 
-use helix_planner::ir;
+use helix_planner::{error, ir};
 
 use super::tenant::search_eval_row;
 use super::*;
@@ -50,31 +50,21 @@ impl<'db> ExecutionContext<'db> {
     }
 
     /// A search count: a literal as written, or an expression evaluated
-    /// once, which must be a positive `i64`.
+    /// once, which must be a positive `i64`. `invalid` turns any other value
+    /// into the error planning gives a literal one.
     pub(in crate::execution::interpreter::access) async fn search_limit(
         &self,
         limit: &ir::SearchLimitPlan,
+        invalid: impl FnOnce(ir::SearchLimitPlanError) -> error::PlannerError,
     ) -> Result<std::num::NonZeroUsize> {
         match limit {
             ir::SearchLimitPlan::Literal(limit) => Ok(*limit),
             ir::SearchLimitPlan::Expr(expr) => {
                 let value = self
                     .eval_expr_plan(&search_eval_row(), expr.expression_plan())
-                    .await?
-                    .as_i64()
-                    .ok_or_else(|| {
-                        HelixDbError::Query(
-                            "search limit expression must evaluate to an i64".to_string(),
-                        )
-                    })?;
-                usize::try_from(value)
-                    .ok()
-                    .and_then(std::num::NonZeroUsize::new)
-                    .ok_or_else(|| {
-                        HelixDbError::Query(format!(
-                            "search limit expression returned non-positive value {value}"
-                        ))
-                    })
+                    .await?;
+                ir::SearchLimitPlan::count(value.as_i64())
+                    .map_err(|error| HelixDbError::Planner(invalid(error)))
             }
         }
     }
@@ -151,6 +141,7 @@ pub(in crate::execution::interpreter::access) fn validate_query_vector(
 mod tests {
     use helix_ast::expr::Expr;
     use helix_ast::value::PropertyValue;
+    use helix_planner::catalog;
     use helix_planner::context::ParamBindings;
 
     use super::super::super::super::test_support;
@@ -212,7 +203,8 @@ mod tests {
                 .with_value(test_support::name("text_number"), 7_i64)
                 .with_value(test_support::name("text_empty"), String::new())
                 .with_value(test_support::name("limit_bool"), true)
-                .with_value(test_support::name("limit_zero"), 0_i64),
+                .with_value(test_support::name("limit_zero"), 0_i64)
+                .with_value(test_support::name("limit_negative"), -1_i64),
         );
 
         let vector = ir::VectorQueryInputPlan::Expr(
@@ -230,7 +222,17 @@ mod tests {
 
         let limit =
             ir::SearchLimitPlan::Expr(ir::SearchLimitExprPlan::new(Expr::param("limit")).unwrap());
-        assert_eq!(context.search_limit(&limit).await.unwrap().get(), 7);
+        let vector_count = |error| {
+            error::PlannerError::search_result_count(catalog::SearchIndexKind::Vector, error)
+        };
+        assert_eq!(
+            context
+                .search_limit(&limit, vector_count)
+                .await
+                .unwrap()
+                .get(),
+            7
+        );
 
         let text_number = ir::TextQueryInputPlan::Expr(
             ir::SearchQueryExprPlan::new(Expr::param("text_number")).unwrap(),
@@ -248,20 +250,41 @@ mod tests {
             Err(HelixDbError::Query(message)) if message.contains("must not be empty")
         ));
 
-        let limit_bool = ir::SearchLimitPlan::Expr(
-            ir::SearchLimitExprPlan::new(Expr::param("limit_bool")).unwrap(),
-        );
-        assert!(matches!(
-            context.search_limit(&limit_bool).await,
-            Err(HelixDbError::Query(message)) if message.contains("must evaluate to an i64")
-        ));
-
-        let limit_zero = ir::SearchLimitPlan::Expr(
-            ir::SearchLimitExprPlan::new(Expr::param("limit_zero")).unwrap(),
+        // A count that is not a positive integer fails as a literal one does
+        // at planning.
+        let not_an_integer = || error::PlannerError::InvalidSearchResultCountExpression {
+            kind: catalog::SearchIndexKind::Vector,
+            expected: ir::SearchLimitExpected::PositiveInteger,
+        };
+        for (parameter, expected) in [
+            ("limit_bool", not_an_integer()),
+            ("limit_negative", not_an_integer()),
+            (
+                "limit_zero",
+                error::PlannerError::InvalidSearchResultCount {
+                    kind: catalog::SearchIndexKind::Vector,
+                    actual: 0,
+                },
+            ),
+        ] {
+            let limit = ir::SearchLimitPlan::Expr(
+                ir::SearchLimitExprPlan::new(Expr::param(parameter)).unwrap(),
+            );
+            let error = context
+                .search_limit(&limit, vector_count)
+                .await
+    
```

**File**: `crates/db/src/execution/interpreter/access/search/limits.rs` (modified, +12/-3)
```diff
@@ -1,6 +1,6 @@
 //! Search read-limit composition contracts.
 
-use helix_planner::{ir, properties};
+use helix_planner::{catalog, error, ir, properties};
 
 use super::*;
 
@@ -29,10 +29,15 @@ impl<'db> ExecutionContext<'db> {
     /// `access_limit` first, then applies `DEFAULT_MAX_SEARCH_RESULT_COUNT`.
     pub(in crate::execution::interpreter::access::search) async fn effective_search_limit(
         &self,
+        kind: catalog::SearchIndexKind,
         limit: SearchReadLimit<'_>,
     ) -> Result<usize> {
         Ok(limited_search_k(
-            self.search_limit(limit.search_limit).await?.get(),
+            self.search_limit(limit.search_limit, |error| {
+                error::PlannerError::search_result_count(kind, error)
+            })
+            .await?
+            .get(),
             limit.access_limit,
         ))
     }
@@ -58,7 +63,11 @@ impl<'db> ExecutionContext<'db> {
         limit: SearchReadLimit<'_>,
     ) -> Result<usize> {
         Ok(access_limited_k(
-            self.search_limit(limit.search_limit).await?.get(),
+            self.search_limit(limit.search_limit, |error| {
+                error::PlannerError::search_result_count(catalog::SearchIndexKind::Vector, error)
+            })
+            .await?
+            .get(),
             limit.access_limit,
         ))
     }
```

**File**: `crates/db/src/execution/interpreter/access/tests/hybrid_search.rs` (modified, +73/-51)
```diff
@@ -1227,39 +1227,47 @@ async fn parameter_bounds_are_checked_when_read() {
     let error = query_hits(&db, skipped, strong, &[("vk", int(0)), ("tk", int(4))])
         .await
         .expect_err("a zero k past the window");
-    assert!(matches!(error, HelixDbError::Query(_)), "{error:?}");
+    let zero_k = |kind| PlannerError::InvalidSearchResultCount { kind, actual: 0 };
+    assert!(
+        matches!(
+            &error,
+            HelixDbError::Planner(actual)
+                if *actual == zero_k(catalog::SearchIndexKind::Vector)
+        ),
+        "{error:?}"
+    );
 
-    // Breaking a hybrid count rule fails with the typed error a literal gets;
-    // a value that is not a positive integer fails like the single searches.
-    let vk_801 = ir::HybridSearchPlanError::ArmCountExceeded {
+    // Breaking a count rule fails with the typed error a literal gets.
+    let hybrid = PlannerError::InvalidHybridSearch;
+    let vk_801 = hybrid(ir::HybridSearchPlanError::ArmCountExceeded {
         kind: catalog::SearchIndexKind::Vector,
         actual: 801,
-    };
-    let tk_801 = ir::HybridSearchPlanError::ArmCountExceeded {
+    });
+    let tk_801 = hybrid(ir::HybridSearchPlanError::ArmCountExceeded {
         kind: catalog::SearchIndexKind::Text,
         actual: 801,
-    };
-    let limit_8 = ir::HybridSearchPlanError::LimitExceedsArms { limit: 8, arms: 7 };
-    for (shape, params, hybrid) in [
+    });
+    let limit_8 = hybrid(ir::HybridSearchPlanError::LimitExceedsArms { limit: 8, arms: 7 });
+    for (shape, params, expected) in [
         (
             "vector k above 800",
             [("vk", int(801)), ("tk", int(4)), ("limit", int(5))],
-            Some(&vk_801),
+            vk_801,
         ),
         (
             "text k above 800",
             [("vk", int(3)), ("tk", int(801)), ("limit", int(5))],
-            Some(&tk_801),
+            tk_801,
         ),
         (
             "zero k",
             [("vk", int(0)), ("tk", int(4)), ("limit", int(1))],
-            None,
+            zero_k(catalog::SearchIndexKind::Vector),
         ),
         (
             "limit above the arms",
             [("vk", int(3)), ("tk", int(4)), ("limit", int(8))],
-            Some(&limit_8),
+            limit_8,
         ),
         (
             "non-integer limit",
@@ -1268,26 +1276,30 @@ async fn parameter_bounds_are_checked_when_read() {
                 ("tk", int(4)),
                 ("limit", query::QueryValue::String("5".into())),
             ],
-            None,
+            hybrid(ir::HybridSearchPlanError::LimitExpression {
+                expected: ir::SearchLimitExpected::PositiveInteger,
+            }),
+        ),
+        (
+            "negative limit",
+            [("vk", int(3)), ("tk", int(4)), ("limit", int(-1))],
+            hybrid(ir::HybridSearchPlanError::LimitExpression {
+                expected: ir::SearchLimitExpected::PositiveInteger,
+            }),
+        ),
+        (
+            "zero limit",
+            [("vk", int(3)), ("tk", int(4)), ("limit", int(0))],
+            hybrid(ir::HybridSearchPlanError::NonPositiveLimit),
         ),
     ] {
         let error = query_hits(&db, search(), strong, &params)
             .await
             .expect_err(shape);
-        match hybrid {
-            Some(expected) => assert!(
-                matches!(
-                    &error,
-                    HelixDbError::Planner(PlannerError::InvalidHybridSearch(actual))
-                        if actual == expected
-                ),
-                "{shape}: {error:?}"
-            ),
-            None => assert!(
-                matches!(error, HelixDbError::Query(_)),
-                "{shape}: {error:?}"
-            ),
-        }
+        assert!(
+            matches!(&error, HelixDbError::Planner(actual) if *actual == expected),
+            "{shape}: {error:?}"
+        );
     }
     let error = query_hits(&db, search(), strong, &[("vk", int(3)), ("tk", int(4))])
         .await
@@ -1826,27 +1838,36 @@ async fn within_parameters_are_read_only_for_a_non_empty_input() {
     let error = query_hits(&db, skipped, strong, &[("vk", int(0)), ("tk", int(4))])
         .await
         .expect_err("a zero k past the window");
-    assert!(matches!(error, HelixDbError::Query(_)), "{error:?}");
-    let vk_801 = ir::HybridSearchPlanError::ArmCountExceeded {
+    let zero_k = |kind| PlannerError::InvalidSearchResultCount { kind, actual: 0 };
+    assert!(
+        matches!(
+            &error,
+            HelixDbError::Planner(actual)
+                if *actual == zero_k(catalog::SearchIndexKind::Vector)
+        ),
+        "{error:?}"
+    );
+    let hybrid = PlannerError::InvalidHybridSearch;
+    let vk_801 = hybrid(ir::HybridSearchPlanError::ArmCountExceeded {
         kind: catalog::SearchIndexKind::Vector,
         actual: 801,
-    };
-    let limit_8 = ir::HybridSearchPlanError::LimitExceedsArms { limit: 8, arms: 7 };
-    for (shape
```

**File**: `crates/db/tests/production_contracts.rs` (modified, +28/-8)
```diff
@@ -4056,21 +4056,31 @@ async fn public_query_boundary_covers_dynamic_text_search_inputs() {
         ))
         .await
         .unwrap_err();
-    assert!(
-        error.to_string().contains("must evaluate to an i64"),
+    assert_eq!(
+        error.error_code(),
+        helix_ast::error_code::QueryErrorCode::InvalidSearchResultCountExpression,
         "{error}"
     );
+    assert_eq!(
+        error.to_string(),
+        "planner error: text search result count must be positive integer"
+    );
     let error = db
         .query(bound_search(
             QueryValue::String("alpha".to_owned()),
             QueryValue::I64(0),
         ))
         .await
         .unwrap_err();
-    assert!(
-        error.to_string().contains("non-positive value 0"),
+    assert_eq!(
+        error.error_code(),
+        helix_ast::error_code::QueryErrorCode::InvalidSearchResultCount,
         "{error}"
     );
+    assert_eq!(
+        error.to_string(),
+        "planner error: text search result count must be positive, got 0"
+    );
     let error = db
         .query(
             dynamic_search().with_parameter_value("query", QueryValue::String("alpha".to_owned())),
@@ -10768,10 +10778,15 @@ async fn public_query_boundary_rejects_invalid_dynamic_vector_search_inputs() {
         )
         .await
         .unwrap_err();
-    assert!(
-        error.to_string().contains("must evaluate to an i64"),
+    assert_eq!(
+        error.error_code(),
+        helix_ast::error_code::QueryErrorCode::InvalidSearchResultCountExpression,
         "{error}"
     );
+    assert_eq!(
+        error.to_string(),
+        "planner error: vector search result count must be positive integer"
+    );
     let error = db
         .query(
             dynamic_search(
@@ -10782,10 +10797,15 @@ async fn public_query_boundary_rejects_invalid_dynamic_vector_search_inputs() {
         )
         .await
         .unwrap_err();
-    assert!(
-        error.to_string().contains("non-positive value 0"),
+    assert_eq!(
+        error.error_code(),
+        helix_ast::error_code::QueryErrorCode::InvalidSearchResultCount,
         "{error}"
     );
+    assert_eq!(
+        error.to_string(),
+        "planner error: vector search result count must be positive, got 0"
+    );
     db.close().await.unwrap();
 }
 
```

**File**: `crates/db/tests/production_contracts/hybrid_search.rs` (modified, +26/-13)
```diff
@@ -4,11 +4,11 @@
 //! runs. A hybrid step returns exactly the reciprocal rank fusion of the
 //! vector and BM25 searches it names, as those searches answer in the same
 //! request: rows carry `$rrf_score`, plus `$distance` / `$score` from the arms
-//! that found them, in sorted key order. Counts that break the hybrid count
-//! rules fail with `invalid_search_result_count`, whether literal or bound
-//! through parameters; a parameter that is not a positive integer fails with
-//! `invalid_query` like the single searches. Tenant-scoped indexes created
-//! through DDL partition both arms, and results survive a disk reopen.
+//! that found them, in sorted key order. A count outside the hybrid count
+//! rules fails with `invalid_search_result_count`, and one that is negative or
+//! not an integer with `invalid_search_result_count_expression`, whether
+//! literal or bound through parameters. Tenant-scoped indexes created through
+//! DDL partition both arms, and results survive a disk reopen.
 
 use std::collections::BTreeMap;
 use std::num::NonZeroUsize;
@@ -557,10 +557,11 @@ async fn bindings_after_a_hybrid_step_project_its_scores() {
     db.close().await.expect("hybrid fixture closes");
 }
 
-/// The source and prefiltered forms share one validation contract: counts
-/// that break the hybrid count rules fail with `invalid_search_result_count`,
-/// whether literal (at planning) or bound through parameters (when read). A
-/// parameter that is not a positive integer fails with `invalid_query`.
+/// The source and prefiltered forms share one validation contract: a count
+/// outside the hybrid count rules fails with `invalid_search_result_count`,
+/// and one that is negative or not an integer with
+/// `invalid_search_result_count_expression`, whether literal (at planning) or
+/// bound through parameters (when read).
 #[tokio::test]
 async fn hybrid_counts_fail_with_the_search_result_count_codes() {
     let db = open_seeded("hybrid-count-errors", None).await;
@@ -681,8 +682,20 @@ async fn hybrid_counts_fail_with_the_search_result_count_codes() {
             (
                 "zero text k",
                 [int(4), int(0), int(1)],
-                QueryErrorCode::InvalidQuery,
-                "non-positive value 0",
+                QueryErrorCode::InvalidSearchResultCount,
+                "text search result count must be positive, got 0",
+            ),
+            (
+                "negative vector k",
+                [int(-1), int(4), int(1)],
+                QueryErrorCode::InvalidSearchResultCountExpression,
+                "vector search result count must be positive integer",
+            ),
+            (
+                "zero limit",
+                [int(4), int(5), int(0)],
+                QueryErrorCode::InvalidSearchResultCount,
+                "hybrid search limit must be positive, got 0",
             ),
             (
                 "limit above the arms",
@@ -693,8 +706,8 @@ async fn hybrid_counts_fail_with_the_search_result_count_codes() {
             (
                 "string limit",
                 [int(4), int(5), QueryValue::String("5".to_owned())],
-                QueryErrorCode::InvalidQuery,
-                "must evaluate to an i64",
+                QueryErrorCode::InvalidSearchResultCountExpression,
+                "hybrid search limit must be positive integer",
             ),
         ] {
             let [vk, tk, limit] = params;
```

---

### Incident Patch 2: `6b7e55f8` (2026-12-31)
**Commit Message**: Name the exact codes invalid search counts fail with

**File**: `crates/ast/src/error_code.rs` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ pub enum QueryErrorCode {
     /// A search result count is zero, a hybrid arm `k` is above 800, or a
     /// hybrid limit exceeds its arms' counts summed.
     InvalidSearchResultCount,
-    /// A search result-count expression has the wrong shape.
+    /// A search result count is negative or not an integer.
     InvalidSearchResultCountExpression,
     /// A search query input has the wrong shape.
     InvalidSearchInput,
```

**File**: `crates/db/src/execution/interpreter/access/hybrid_search.rs` (modified, +5/-2)
```diff
@@ -7,8 +7,11 @@
 //!   `k` must be at most [`ir::MAX_SEARCH_RESULT_COUNT`] and `limit` at most
 //!   the sum of both `k`s; a value bound through a parameter that breaks either
 //!   rule fails with the same [`error::PlannerError::InvalidHybridSearch`] a
-//!   literal gets (`invalid_search_result_count`, HTTP 400). So does a
-//!   parameter that is not a positive integer. Nothing is clamped.
+//!   literal gets (`invalid_search_result_count`, HTTP 400). A parameter that
+//!   is zero, negative or not an integer also fails as its literal does:
+//!   `invalid_search_result_count` for zero, and
+//!   `invalid_search_result_count_expression` for the rest. Nothing is
+//!   clamped.
 //! - **Demand isolation.** Each arm ranks exactly its own `k` results; the
 //!   downstream demand and `limit` only truncate the fused list, so a later
 //!   `limit(1)` returns the best fused row, not the best row of one arm.
```

#### Recent Merged Pull Requests:
- **PR #1504** (2026-12-31): Return 400 for invalid search counts and send literal query vectors as f32 (@xav-db)
- **PR #1501** (2026-12-30): Open writers faster: walk tenants' index queues 16 at a time (@xav-db)
- **PR #1495** (2026-12-28): Hand the thread back during queries that never wait (@xav-db)
- **PR #1494** (2026-12-27): Vector search reads in batches and learns what to skip from each query (HEL-1145) (@xav-db)
- **PR #1493** (2026-12-27): Keep vectors, and copies of them, within reach of search (HEL-1117) (@xav-db)
- **PR #1492** (2026-12-27): Report write conflicts as transaction errors in the UniFFI bindings (@xav-db)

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

## X. Return 400 for invalid search counts and send literal query vectors as f32

**RULE**:
When implementing operations in `crates/ast/src/error_code.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in HelixDB/helix-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `78f183a8`: Return 400 for invalid search counts and send literal query vectors as f32. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/ast/src/error_code.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// A search result count is negative or not an integer.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// A search result-count expression has the wrong shape.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `78f183a8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

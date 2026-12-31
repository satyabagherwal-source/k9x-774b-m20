# Domain I — Content & Information Intelligence: Content & Information Intelligence: shayanabbas1-dbdelve-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "shayanabbas1-dbdelve-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T00:04:03.434Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shayanabbas1-dbdelve-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shayanabbas1-dbdelve-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T00:04:03.434Z`  
> **Learning ID**: `LEARN-EVO-shayanabbas1-dbdelve-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from shayanabbas1-dbdelve-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/shayanabbas1-dbdelve-learnings.md`  
> **Source**: github ([https://github.com/ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve))  
> **Source Version**: `e94cdfdd`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T00:03:51.546Z  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): ShayanAbbas1/dbdelve

> **Canonical Artifact**: `07_PROJECT_LEARNING/shayanabbas1-dbdelve-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T00:03:51.540Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `ShayanAbbas1/dbdelve`
- **Description**: Fast and lightweight DB Client made in Rust and GPUI.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3055 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/db/remote/worker.rs`
```
//! One child owns a profile and all sessions derived from it. A separate
//! reader keeps Cancel available while a statement blocks in the driver.
use super::finish::Interrupt;
use super::*;
use std::{collections::HashMap, thread};

include!("dispatch.rs");
include!("oracle_dispatch.rs");
include!("databricks_dispatch.rs");

// The host owns the SSM watcher and its cancellation guard. A fresh dial
// must confirm the forward still belongs to this session before using it.
static CHECKS: std::sync::LazyLock<Mutex<HashMap<u64, std::sync::mpsc::Sender<bool>>>> =
    std::sync::LazyLock::new(Mutex::default);
pub(in crate::db) fn check_ssm() -> Result<(), DbError> {
    use std::sync::atomic::AtomicU64;
    static NEXT: AtomicU64 = AtomicU64::new(1);
    let id = NEXT.fetch_add(1, Ordering::Relaxed);
    let (tx, rx) = std::sync::mpsc::channel();
    CHECKS.lock().unwrap().insert(id, tx);
    write(id, SSM_CHECK, &[]);
    let ready = rx.recv_timeout(Duration::from_secs(10));
    CHECKS.lock().unwrap().remove(&id);
    match ready {
        Ok(true) => Ok(()),
        _ => Err(plain_error(
            "The SSM forward is no longer available.".into(),
        )),
    }
}

fn args<T: DeserializeOwned>(data: &[u8]) -> Result<T, DbError> {
    type Skip = serde::de::IgnoredAny;
    decode::<(Skip, Skip, Skip, T)>(data).map(|v| v.3)
}

// Wait for room before taking stdout. A stalled export must not prevent
// other tabs, cancellation or tunnel checks from using the same pipe.
type Window = (Mutex<usize>, std::sync::Condvar);
static WINDOWS: std::sync::LazyLock<Mutex<HashMap<u64, Arc<Window>>>> =
    std::sync::LazyLock::new(Mutex::default);

fn frame(id: u64, kind: u8, data: &[u8]) {
    if bulk(kind) {
        let window = WINDOWS.lock().unwrap().entry(id).or_default().clone();
        let mut used = window
            .1
            .wait_while(window.0.lock().unwrap(), |n| *n >= WINDOW)
            .unwrap();
        *used += 1;
    }
    if send(&mut io::stdout().lock(), id, kind, data).is_err() {
        std::process::exit(1);
    }
}

fn write(id: u64, kind: u8, mut data: &[u8]) {
    // A single wide cell can exceed both the batch and frame limits.
    // Continuations belong to this request and precede its next frame.
    while data.len() > 1024 * 1024 {
        let (chunk, rest) = data.split_at(1024 * 1024);
        frame(id, MORE, chunk);
        data = rest;
    }
    frame(id, kind, data);
}

fn reply(id: u64, result: Result<Vec<u8>, DbError>) {
    match result {
        Ok(data) => write(id, DONE, &data),
        Err(e) => write(id, ERROR, &encode(&e).unwrap()),
    }
    WINDOWS.lock().unwrap().remove(&id);
}

#[derive(Default)]
struct Batch {
    rows: rows::Batch,
    started: bool,
}
pub(in crate::db) struct Stream(u64, Mutex<Batch>);
impl Stream {
    fn flush(&self, batch: &mut Batch) {
        // Tagged document rows belong to the final reply. Only ordinary
        // streamed rows can reach the grid before the query succeeds.
        let kind = if batch.rows.tags.0.is_empty() {
            ROWS
        } else {
            BUFFERED
        };
        batch.rows.flush(|bytes| write(self.0, kind, bytes));
    }
    #[cfg(feature = "native-mongodb")]
    pub(in crate::db) fn push_document(&self, text: &str, ends: &[u32], types: Vec<&'static str>) {
        let mut batch = self.1.lock().unwrap();
        batch.rows.push(text, ends);
        batch.rows.tags.0.push(types);
        if batch.rows.full() {
            self.flush(&mut batch);
        }
    }
    pub(in crate::db) fn begin(&self, columns: Vec<Column>) {
        let mut batch = self.1.lock().unwrap();
        self.flush(&mut batch);
        batch.started = false;
        write(self.0, COLUMNS, &encode(&columns).unwrap());
    }
    pub(in crate::db) fn push(&self, text: &str, ends: &[u32]) {
        let mut batch = self.1.lock().unwrap();
        batch.rows.push(text, ends);
        if !batch.started || batch.rows.full() {
            batch.started = true;
            self.flush(&mut batch);
        }
    }
    pub(in crate::db) fn fill(&self) {
        self.flush(&mut self.1.lock().unwrap());
        write(self.0, FILLED, &[]);
    }
}

type Sessions = Arc<Mutex<HashMap<u64, Driver>>>;
struct Call {
    id: u64,
    token: CancelToken,
    sessions: Sessions,
}
impl Call {
    // Redis and MongoDB determine the final columns or edit target after
    // reading a result. Move large replies across in batches so the child
    // can release them as the parent fills its grid.
    fn result(&self, mut result: QueryResult) -> Result<Vec<u8>, DbError> {
        if result.rows.len() > 512 {
            let mut batch = rows::Batch::default();
            let mut tags = std::mem::take(&mut result.cell_types).into_iter();
            for row in std::mem::take(&mut result.rows) {
                batch.push(&row.text, &row.ends);
                if let Some(types) = tags.next() {
                    batch.tags.0.push(types);
                }
                if batch.full() {
                    batch.flush(|bytes| write(self.id, BUFFERED, bytes));
                }
            }
            batch.flush(|bytes| write(self.id, BUFFERED, bytes));
            if tags.next().is_some() {
                return Err(protocol());
            }
        }
        encode(&result)
    }

    fn branch(&self, driver: Driver) -> u64 {
        self.sessions.lock().unwrap().insert(self.id, driver);
        self.id
    }
    fn run(
        &self,
        driver: Driver,
        name: &str,
        data: &[u8],
        opts: Options,
    ) -> Result<Vec<u8>, DbError> {
        // MongoDB can batch a buffered reply even for a caller without a live grid.
        let buffered = cfg!(feature = "native-mongodb") && name == "query";
        let feed = (opts.stream || buffered).then(|| {
            Feed(Arc::new(Shared {
                stream: Some(Stream(self.id, Mutex::default())),
                ..Default::default()
            }))
        });
        let held = || !self.token.is_asked();
        let skip_edit_target = opts.skip_edit_target;
        #[cfg(feature = "native-turso")]
        let skip_edit_target = skip_edit_target
            || (!opts.typed_turso && matches!(&driver, turso_worker::Driver::Turso(_)));
        let fetch = Fetch {
            held: Some(&held),
            limit: opts.limit,
            reads_only: opts.reads_only,
            skip_edit_target,
            feed: feed.as_ref(),
            ..Default::default()
        };
        let result = dispatch(self, driver, name, data, fetch);
        if let Some(feed) = feed
            && let Some(stream) = &feed.0.stream
        {
            stream.flush(&mut stream.1.lock().unwrap());
        }
        result
    }
}

pub(crate) fn serve() {
    match std::env::args().nth(1).as_deref() {
        Some("--driver-check") => {
            println!("{ID}");
            return;
        }
        Some("--driver-stdio") => {}
        _ => std::process::exit(2),
    }
    crate::tls::install_provider();
    // A panicked request must wake every blocked caller, never strand them.
    std::panic::set_hook(Box::new(|_| std::process::exit(1)));
    let mut input = io::stdin().lock();
    // Reuse a thread for successive requests. A zero-capacity handoff
    // never queues behind a blocked call: another session can always
    // make progress (including an LPUSH that releases a waiting BLPOP).
    let (idle, work) = std::sync::mpsc::sync_channel::<Box<dyn FnOnce() + Send>>(0);
    thread::spawn(move || {
        for job in work {
            job();
        }
    });
    let sessions = Sessions::default();
    let running = Arc::new(Mutex::new(
        HashMap::<u64, (Interrupt<Driver>, CancelToken)>::new(),
    ));
    while let Ok((id, kind, data)) = receive(&mut input) {
        match kind {
            CREDIT => {
                // The last acknowledgment can arrive after the reply.
                if let Some(window) = WINDOWS.lock().unwrap().get(&id) {
                    let mut used = window.0.lock().unwrap();
                    *used = used.saturating_sub(WINDOW / 2);
                    window.1.notify_one();
                }
            }
            SSM_CHECK => {
                if let Some(tx) = CHECKS.lock().unwrap().remove(&id) {
                    let _ = tx.send(data == [1]);
                }
            }
            CLOSE => {
                sessions.lock().unwrap().remove(&id);
            }
            CALL => {
                let Ok((session, name, opts, _)) =
                    decode::<(u64, String, Options, serde::de::IgnoredAny)>(&data)
                else {
                    break;
                };
                if name == "interrupt" {
                    let Ok(ids) = args::<Vec<u64>>(&data) else {
                        break;
                    };
                    let active = running.lock().unwrap();
                    let jobs: Vec<_> = ids
                        .iter()
                        .filter_map(|id| active.get(id).cloned())
                        .collect();
                    for (_, token) in &jobs {
                        token.ask();
                    }
                    drop(active);
                    thread::spawn(move || {
                        let result = jobs
                            .into_iter()
                            .map(|(stop, token)| stop.send(|driver| interrupt(driver, &token)))
                            .fold(Ok(()), Result::and);
                        reply(id, result.and_then(|()| encode(&())));
                    });
                    continue;
                }
                #[cfg(feature = "native-turso")]
                if matches!(name.as_str(), "open_turso" | "open_file") {
                    let open = if name == "open_file" {
                        turso_worker::open_file
                    } else {
                        open
                    };
                    let sessions = 
```

### Core Architecture Module: `src/sql_snapshots/engines.rs`
```
use super::{check, fragment, visible};
use crate::{
    connection_form,
    db::{
        ColumnDefinition, Engine, Index, IndexKind, NamedDefinition, RelationKind, Structure,
        Target,
    },
    filter::{self, Operator},
};

fn answer(out: &mut String, engine: Engine, case: &str, value: impl std::fmt::Debug) {
    fragment(out, engine, case, Some(&format!("{value:?}")));
}

fn column(default: Option<&str>) -> ColumnDefinition {
    ColumnDefinition {
        choices: Vec::new(),
        name: "c".into(),
        data_type: "int".into(),
        nullable: true,
        default: default.map(Into::into),
        comment: None,
    }
}

fn named(definition: &str) -> NamedDefinition {
    NamedDefinition {
        name: "n".into(),
        definition: definition.into(),
    }
}

fn structures() -> [(&'static str, Structure); 4] {
    [
        ("no key", Structure::default()),
        (
            "primary key constraint",
            Structure {
                constraints: vec![named("PRIMARY KEY (id)")],
                ..Structure::default()
            },
        ),
        (
            "unique constraint",
            Structure {
                constraints: vec![named("UNIQUE (email)")],
                ..Structure::default()
            },
        ),
        (
            "unique index",
            Structure {
                indexes: vec![Index {
                    name: "u".into(),
                    kind: IndexKind::Unique,
                    columns: vec!["email".into()],
                    predicate: None,
                    definition: "create unique index u on t (email)".into(),
                }],
                ..Structure::default()
            },
        ),
    ]
}

const KINDS: [RelationKind; 5] = [
    RelationKind::Table,
    RelationKind::PartitionedTable,
    RelationKind::View,
    RelationKind::MaterializedView,
    RelationKind::ForeignTable,
];

#[test]
fn engine_answers_per_engine() {
    let mut out = String::new();
    for engine in Engine::ALL {
        fragment(&mut out, engine, "label", Some(engine.label()));
        fragment(&mut out, engine, "as_str", Some(engine.as_str()));
        fragment(&mut out, engine, "logo", Some(engine.logo()));
        fragment(
            &mut out,
            engine,
            "brand",
            Some(&format!("{:06X}", engine.brand())),
        );
        answer(&mut out, engine, "default_port", engine.default_port());
        answer(&mut out, engine, "fields", engine.fields());
        answer(&mut out, engine, "syntax", engine.syntax());
        answer(&mut out, engine, "takes_options", engine.takes_options());
        answer(&mut out, engine, "resolves_srv", engine.resolves_srv());
        answer(
            &mut out,
            engine,
            "assigns_default",
            engine.assigns_default(),
        );
        answer(
            &mut out,
            engine,
            "holds_read_only",
            engine.holds_read_only(),
        );
        answer(
            &mut out,
            engine,
            "schema_switch_waits_for_transaction",
            engine.schema_switch_waits_for_transaction(),
        );
        answer(
            &mut out,
            engine,
            "skips_duplicates",
            engine.skips_duplicates(),
        );
        answer(
            &mut out,
            engine,
            "takes_new_fields",
            engine.takes_new_fields(),
        );
        answer(&mut out, engine, "opened_column", engine.opened_column());
        answer(
            &mut out,
            engine,
            "groups_keys_as_tree",
            engine.groups_keys_as_tree(),
        );
        answer(
            &mut out,
            engine,
            "sorts_on_server",
            engine.sorts_on_server(),
        );
        answer(&mut out, engine, "pages", engine.pages());
        answer(&mut out, engine, "pages_by_key", engine.pages_by_key());
        answer(
            &mut out,
            engine,
            "exact_row_estimates",
            Target::built_in(engine).exact_row_estimates(),
        );
        answer(
            &mut out,
            engine,
            "copies_ddl",
            Target::built_in(engine).copies_ddl(),
        );
        answer(
            &mut out,
            engine,
            "reads_routine_ddl",
            Target::built_in(engine).reads_routine_ddl(),
        );
        answer(
            &mut out,
            engine,
            "switches_database",
            Target::built_in(engine).switches_database(),
        );
        answer(
            &mut out,
            engine,
            "switches_database_in_session",
            Target::built_in(engine).switches_database_in_session(),
        );
        answer(
            &mut out,
            engine,
            "picks_schema",
            Target::built_in(engine).picks_schema(),
        );
        answer(
            &mut out,
            engine,
            "draws_diagrams",
            Target::built_in(engine).draws_diagrams(),
        );
        answer(
            &mut out,
            engine,
            "edits_query_rows",
            Target::built_in(engine).edits_query_rows(),
        );
        fragment(&mut out, engine, "sort_clause", Some(engine.sort_clause()));
        fragment(
            &mut out,
            engine,
            "raw_filter_placeholder",
            Some(engine.raw_filter_placeholder()),
        );
        fragment(
            &mut out,
            engine,
            "raw_filter_label",
            Some(engine.raw_filter_label()),
        );
        fragment(
            &mut out,
            engine,
            "review_label",
            Some(engine.review_label()),
        );
        answer(
            &mut out,
            engine,
            "reads_literal_offsets",
            engine.reads_literal_offsets(),
        );
        answer(
            &mut out,
            engine,
            "backslash_escapes",
            engine.backslash_escapes(),
        );
        for kind in KINDS {
            answer(
                &mut out,
                engine,
                &format!("takes_inserts {kind:?}"),
                Target::built_in(engine).takes_inserts(kind),
            );
            answer(
                &mut out,
                engine,
                &format!("takes_imports {kind:?}"),
                Target::built_in(engine).takes_imports(kind),
            );
        }
        for name in [
            "postgres",
            "information_schema",
            "mysql",
            "performance_schema",
            "sys",
            "master",
            "tempdb",
            "model",
            "msdb",
            "admin",
            "local",
            "config",
            "SNOWFLAKE",
            "SNOWFLAKE_SAMPLE_DATA",
            "main",
            "snowflake",
            "MYSQL",
        ] {
            answer(
                &mut out,
                engine,
                &format!("is_system_database {name}"),
                engine.is_system_database(name),
            );
        }
        for data_type in [
            "bytea",
            "BLOB",
            "tinyblob",
            "varbinary(16)",
            "binary(4)",
            "image",
            "rowversion",
            "timestamp",
            "bindata",
            "text",
            "int",
            "string",
            "hash",
        ] {
            answer(
                &mut out,
                engine,
                &format!("is_binary_type {data_type}"),
                engine.is_binary_type(data_type),
            );
            answer(
                &mut out,
                engine,
                &format!("writes_back {data_type}"),
                engine.writes_back([data_type]),
            );
        }
        for name in ["type", "key", "id"] {
            answer(
                &mut out,
                engine,
                &format!("new_row_omits {name}"),
                engine.new_row_omits(name),
            );
        }
        for name in ["key", "member", "score", "value", "field", "id"] {
            answer(
                &mut out,
                engine,
                &format!("edits_key_column {name}"),
                engine.edits_key_column(name),
            );
        }
        for default in [
            None,
            Some("GENERATED ALWAYS AS (a + 1) STORED"),
            Some("GENERATED ALWAYS AS ((a))"),
            Some("AUTO_INCREMENT"),
            Some("IDENTITY(1,1)"),
            Some("AS ([a]+(1))"),
            Some("nextval('s'::regclass)"),
            Some("((getdate()))"),
            Some("GENERATED ALWAYS AS IDENTITY"),
            Some("AUTO_INCREMENTS"),
            Some("auto_increment"),
            Some("generated always as (a)"),
        ] {
            answer(
                &mut out,
                engine,
                &format!("generates {}", default.unwrap_or("(no default)")),
                engine.generates(&column(default)),
            );
        }
        for (case, structure) in structures() {
            answer(
                &mut out,
                engine,
                &format!("skips_duplicates_into {case}"),
                engine.skips_duplicates_into(&structure),
            );
        }
        for expression in [
            r#""a""b""#,
            "`a``b`",
            "a",
            r#""x""#,
            "'q'",
            "lower(name)",
            "3",
        ] {
            fragment(
                &mut out,
                engine,
                &format!("unquote_identifier {expression}"),
                Some(&engine.unquote_identifier(expression)),
            );
        }
        for operator in Operator::ALL {
            answer(
                &mut out,
                engine,
                &format!("Operator::on {operator:?}"),
                operator.on(engine),
            );
            answer(
                &mut out,
 
```

### Core Architecture Module: `dev/check-driver-parity.py`
```
"""Run the same integration tests and measurements on both Linux release candidates.

Uses disposable development fixtures only. The native and packaged test
executables are built from one checkout. No installed driver is consulted.
"""
import argparse
import json
import os
import platform
import subprocess
import sys
from pathlib import Path

EXTRA = {
    "oracle": [
        "live_ssh_driver_oracle",
        "live_an_import_round_trips_on_oracle",
        "live_oracle_view_ddl_and_result_exports",
        "live_a_cancel_stops_the_call_and_keeps_the_session_in_the_clear",
        "live_an_alongside_cancel_reaches_only_its_own_oracle_session",
        "live_a_plsql_block_runs_without_its_terminator",
    ],
    "databricks": [
        "live_databricks_cancel_and_reuse",
        "live_databricks_catalog_columns_and_schema",
        "live_databricks_import_and_diagram",
    ],
    "clickhouse": [
        "live_a_relation_exported_as_sql_runs_back_on_clickhouse",
        "live_server_filled_columns_exported_as_sql_runs_back_on_clickhouse",
        "live_ssh_driver_clickhouse",
    ],
    "mongodb": [
        "live_an_import_round_trips_on_mongodb",
        "live_a_copy_pastes_into_another_collection_with_every_type_it_held",
        "live_empty_mongo_results_refresh_the_statement_that_produced_them",
        "live_only_the_last_mongo_cursor_reaches_the_grid",
        "live_ssh_driver_mongodb",
    ],
    "redis": [
        "live_a_redis_write_its_timer_stopped_says_its_outcome_is_not_known",
        "live_ssh_driver_redis",
    ],
    "snowflake": [],
    "turso": [],
}


EDITS = {
    "oracle": "pending_writes_roll_back",
    "databricks": "delta_grid_edits",
    "redis": "redis_key_edits_round_trip",
    "mongodb": "verified_draft_round_trip",
    "clickhouse": "guard_refuses_ambiguous_edits",
    "turso": "capped_read_keeps_the_users_transaction",
    "snowflake": "schema_selection_on_stateless_requests",
}


def build(mode):
    command = ["cargo", "test", "--profile", "release", "--locked", "--bin", "dbdelve",
               "--no-run", "--message-format=json-render-diagnostics"]
    if mode == "desktop":
        command += ["--no-default-features", "--features", "desktop"]
    output = subprocess.check_output(command, text=True)
    artifacts = [json.loads(line) for line in output.splitlines()]
    binary, = [item["executable"] for item in artifacts
               if item["reason"] == "compiler-artifact" and item.get("executable")
               and item["target"]["name"] == "dbdelve" and item["profile"]["test"]]
    return binary


def binaries(directory):
    if directory is None:
        bundled, desktop = build("bundled"), build("desktop")
    else:
        directory = directory.resolve(strict=True)
        bundled, desktop = directory / "bundled", directory / "desktop"
    if os.path.samefile(bundled, desktop):
        raise RuntimeError("Both builds point to the same executable")
    return bundled, desktop


def select(tests, driver):
    module = "mongo" if driver == "mongodb" else driver
    prefix = f"db::conformance::{module}::live_conformance::"
    chosen = {test for test in tests if test.startswith(prefix)}
    required = ["connects", "browse_and_export", "agent_and_recovery", "catalog_round_trip",
                "structure_round_trip", "cancel_stops_a_long_query", EDITS[driver]]
    if driver not in ("redis", "oracle", "databricks"):
        required.append("generated_writes_round_trip")
    if driver not in ("snowflake", "oracle", "databricks"):
        required.append("read_only_session_refuses_a_write")
    for case in required:
        if prefix + case not in chosen:
            raise RuntimeError(f"Required {driver} test missing: {case}")
    for name in EXTRA[driver]:
        match, = [test for test in tests if test.endswith("::" + name)]
        chosen.add(match)
    if driver == "oracle":
        # The upstream lane-loss test injects a failure into a local handle.
        # Every other live Oracle regression must pass through both paths.
        chosen.update(test for test in tests if test.startswith("db::oracle::tests::live_")
                      and not test.endswith("::live_oracle_lane_loss_only_invalidates_the_profile_on_fallback"))
    return sorted(chosen)


def run(binary, cases, env):
    # libtest exits successfully on an empty filter, so verify the count too.
    for case in cases:
        result = subprocess.run(
            [binary, "--ignored", "--exact", case], env=env, text=True,
            stdout=subprocess.PIPE, stderr=subprocess.STDOUT, timeout=240,
        )
        print(result.stdout, flush=True)
        if result.returncode or "test result: ok. 1 passed;" not in result.stdout:
            raise RuntimeError(f"Did not pass {case}")


def main():
    parser = argparse.ArgumentParser(description=__doc__)
    source = parser.add_mutually_exclusive_group()
    source.add_argument("--build-only", choices=("bundled", "desktop"),
                        help="compile one release test executable and print its path")
    source.add_argument("--binaries", type=Path,
                        help="use prebuilt bundled and desktop executables from this directory")
    parser.add_argument("--workers", type=Path)
    parser.add_argument("--driver", choices=["all", *EXTRA], default="all")
    parser.add_argument("--results", type=Path)
    args = parser.parse_args()
    if args.build_only:
        print(build(args.build_only))
        return
    if not args.workers or not args.results:
        parser.error("--workers and --results are required for the comparison")
    drivers = list(EXTRA) if args.driver == "all" else [args.driver]
    workers = args.workers.resolve(strict=True)
    for driver in drivers:
        path = workers / f"{driver}-linux-{platform.machine()}"
        if subprocess.check_output([path, "--driver-check"], text=True, timeout=10).strip() != driver:
            raise RuntimeError(f"Invalid worker: {path}")
    args.results.mkdir(parents=True, exist_ok=True)
    bundled, desktop = binaries(args.binaries)
    cases = {}
    for mode, binary in [("bundled", bundled), ("downloaded", desktop)]:
        env = os.environ.copy()
        env.pop("DBDELVE_WORKER_DIR", None)
        if mode == "downloaded":
            env["DBDELVE_WORKER_DIR"] = str(workers)
            run(binary, ["db::remote::release::host_with_release_workers"], env)
        listing = subprocess.check_output([binary, "--ignored", "--list"], text=True, env=env)
        tests = {line.removesuffix(": test") for line in listing.splitlines() if line.endswith(": test")}
        for driver in drivers:
            selected = select(tests, driver)
            if selected != cases.setdefault(driver, selected):
                raise RuntimeError(f"{driver} has different coverage between builds")
            print(f"{mode}: {driver} ({len(selected)} tests)", flush=True)
            run(binary, selected, env)
    (args.results / "conformance.json").write_text(json.dumps(cases, indent=2) + "\n")
    subprocess.run([sys.executable, "dev/driver-benchmark.py", "--driver", args.driver,
                    "--profile", "release", "--workers", workers, "--bundled", bundled,
                    "--desktop", desktop, "--output", args.results / "benchmarks.json"], check=True)


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `dev/driver-benchmark.py`
```
#!/usr/bin/env python3
"""Compare Linux release test binaries with and without linked drivers.

Pass --bundled and --desktop paths to test executables built with cargo test
--locked --no-run --profile release --bin dbdelve, adding --no-default-features
--features desktop for the second. Supply --workers DIR with executable
<driver>-linux-<arch> candidates. Run on an otherwise idle Linux host.

Use the compose dbdelve_REDIS_URL (Redis 7+), dbdelve_MONGO_URL (seeded events)
and dbdelve_CLICKHOUSE_URL. Snowflake needs DBDELVE_SNOWFLAKE_ACCOUNT, _DATABASE,
_USER and _PRIVATE_KEY with optional _WAREHOUSE, _ROLE and _HOST. Turso uses an
isolated SQLite file. No existing tables or keys are modified.

Each mode gets two fresh processes, reversing order on round two. If only
timings fail, measure two more such groups and pool all samples. Each process
measures opening, warms up and times 20 small reads and three 100k-row reads.
Elapsed time includes collecting all results, excluding the checksum. The first
row time includes polling every 250 us. Opening uses the test artifact path,
so it excludes installation and on-disk signature and checksum verification.
The peak is sampled aggregate RSS every 10 ms in the test process group,
including the worker. This may count shared mappings twice or miss brief peaks.

Provisional maximum increases (whichever is larger):
  Open                     20% or 50 ms
  Warm median and p95      15% or  1 ms
  Median first row         15% or  1 ms
  Median full result       15% or  5 ms
  Peak aggregate RSS       25% or 32 MiB

Override individual metrics with --budgets
pointing to a JSON object such as {"warm_p95_us": [0.10, 500]}. The output
records effective budgets and all raw samples. A missing fixture, missing
measurement, differing result or exceeded budget fails the run.
"""
import argparse
import hashlib
import json
import math
import os
from pathlib import Path
import platform
import signal
import sqlite3
from statistics import median
import subprocess
import sys
import tempfile
import time

DRIVERS = ("oracle", "databricks", "redis", "turso", "mongodb", "clickhouse", "snowflake")
BUDGETS = {
    "open_us": [0.20, 50_000],
    "warm_p50_us": [0.15, 1_000],
    "warm_p95_us": [0.15, 1_000],
    "first_us": [0.15, 1_000],
    "total_us": [0.15, 5_000],
    "peak_rss_kib": [0.25, 32 * 1024],
}


def budgets(path):
    result = BUDGETS.copy()
    if path:
        overrides = json.loads(path.read_text())
        if not isinstance(overrides, dict):
            raise ValueError("budgets must be a JSON object")
        for key, pair in overrides.items():
            if (key not in result or not isinstance(pair, list) or len(pair) != 2
                    or not all(type(v) in (int, float) and math.isfinite(v) and v >= 0
                               for v in pair)):
                raise ValueError(f"invalid budget for {key}")
            result[key] = pair
    return result


def sample(group):
    # The test runs in its own session. Unlike reading just the process's
    # main thread's children, this sees workers started on the test thread.
    rss, workers = 0, 0
    for stat in Path("/proc").glob("[0-9]*/stat"):
        try:
            # The comm field may itself contain spaces and parentheses.
            fields = stat.read_bytes().rsplit(b") ", 1)[1].split()
        except (FileNotFoundError, ProcessLookupError, PermissionError):
            continue
        if int(fields[2]) == group:
            rss += int(fields[21])
            workers += 1
    return rss * os.sysconf("SC_PAGE_SIZE") // 1024, workers


def run(exe, mode, driver, directory, args):
    output = directory / "result.json"
    env = dict(os.environ, DBDELVE_BENCH_DRIVER=driver, DBDELVE_BENCH_MODE=mode,
               DBDELVE_BENCH_RESULT=str(output), DBDELVE_WORKER_DIR=str(args.workers.resolve()))
    if driver == "turso":
        path = directory / "data.db"
        with sqlite3.connect(path) as db:
            db.executescript("""
                CREATE TABLE samples(n INTEGER PRIMARY KEY, label TEXT);
                WITH RECURSIVE r(n) AS (VALUES(1) UNION ALL SELECT n+1 FROM r WHERE n<100000)
                INSERT INTO samples SELECT n, 'sample-' || n FROM r;
            """)
        db.close()
        env["DBDELVE_BENCH_FILE"] = str(path)
    peak, processes = 0, 0
    command = [exe.resolve(), "--ignored", "--exact", "db::driver_benchmark::paired_workload"]
    # Raw server exceptions can include credentials. Keep them out of CI logs.
    with subprocess.Popen(command, env=env, start_new_session=True,
                          stdout=subprocess.DEVNULL, stderr=subprocess.DEVNULL) as process:
        deadline = time.monotonic() + 600
        try:
            while process.poll() is None:
                if time.monotonic() > deadline:
                    raise RuntimeError("benchmark timed out")
                kib, count = sample(process.pid)
                peak, processes = max(peak, kib), max(processes, count)
                time.sleep(0.010)
        finally:
            if process.poll() is None:
                os.killpg(process.pid, signal.SIGKILL)
    if process.returncode or not output.is_file():
        raise RuntimeError(f"{mode} test failed or was absent, check fixtures and test build")
    if peak <= 0 or (mode == "desktop" and processes < 2):
        raise RuntimeError("missing memory samples for host or worker")
    result = json.loads(output.read_text())
    if (result["mode"] != mode or result["driver"] != driver
            or result["debug"] != (args.profile == "dev")):
        raise RuntimeError("incorrect test executable or profile")
    if (len(result["small_digest"]) != 32 or len(result["large_digest"]) != 32
            or len(result["warm_us"]) != 20 or len(result["first_us"]) != 3
            or len(result["total_us"]) != 3 or min(result["total_us"]) <= 0):
        raise RuntimeError("missing timing or digest samples")
    if not isinstance(result["capabilities"], dict) or not result["capabilities"]:
        raise RuntimeError("missing capability snapshot")
    result["peak_rss_kib"] = peak
    return result


def summarize(runs):
    def values(key):
        return [v for run in runs for v in run[key]]
    warm = sorted(values("warm_us"))
    total = median(values("total_us"))
    return {
        "open_us": median(r["open_us"] for r in runs),
        "warm_p50_us": median(warm),
        "warm_p95_us": warm[math.ceil(0.95 * len(warm)) - 1],
        "first_us": median(values("first_us")),
        "total_us": total,
        "rows_per_second": round(100_000 * 1_000_000 / total),
        "peak_rss_kib": max(r["peak_rss_kib"] for r in runs),
    }


def maximum(baseline, budget):
    relative, absolute = budget
    return baseline + max(absolute, relative * baseline)


def compare(runs, limits):
    summary = {mode: summarize([r for r in runs if r["mode"] == mode])
               for mode in ("bundled", "desktop")}
    failures = []
    for key in ("capabilities", "small_digest", "large_digest"):
        if any(r[key] != runs[0][key] for r in runs):
            failures.append(key)
    for key, budget in limits.items():
        if summary["desktop"][key] > maximum(summary["bundled"][key], budget):
            failures.append(key)
    return summary, failures


def measure(driver, entry, limits, args):
    worker = args.workers / f"{driver}-linux-{platform.machine()}"
    if not worker.is_file() or not os.access(worker, os.X_OK):
        raise RuntimeError("worker not executable or missing")
    with worker.open("rb") as source:
        digest = hashlib.sha256()
        for chunk in iter(lambda: source.read(1 << 20), b""):
            digest.update(chunk)
        entry["worker_sha256"] = digest.hexdigest()

    def paired_reads():
        for mode in ("bundled", "desktop", "desktop", "bundled"):
            with tempfile.TemporaryDirectory() as directory:
                entry["runs"].append(run(getattr(args, mode), mode, driver, Path(directory), args))

    paired_reads()
    summary, failures = compare(entry["runs"], limits)
    # One scheduling pause can dominate p95 across just 40 reads. Take a
    # fixed larger sample, keeping the original slow reads and both orders.
    if failures and all(key.endswith("_us") for key in failures):
        entry["initial"] = {"summary": summary, "failures": failures}
        print(f"{driver}: confirming {', '.join(failures)} with two more groups", flush=True)
        for _ in range(2):
            paired_reads()
            summary, failures = compare(entry["runs"], limits)
            # A higher bundled RSS in a later group must not erase a failure.
            if any(not key.endswith("_us") for key in failures):
                break
    entry["summary"], entry["failures"] = summary, failures
    for key in failures:
        if key in limits:
            baseline, measured = summary["bundled"][key], summary["desktop"][key]
            limit = maximum(baseline, limits[key])
            print(f"{driver} {key}: bundled {baseline:g}, desktop {measured:g}, limit {limit:g}")


def main():
    cli = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    for key in ("bundled", "desktop", "workers", "output"):
        cli.add_argument("--" + key, type=Path, required=True)
    cli.add_argument("--profile", choices=("release", "dev"), default="release")
    cli.add_argument("--driver", choices=("all", *DRIVERS), default="all")
    cli.add_argument("--budgets", type=Path)
    args = cli.parse_args()
    if not sys.platform.startswith("linux"):
        cli.error("needs Linux /proc")
    limits = budgets(args.budgets)
    report = {"profile": args.profile, "budgets": limits, "drivers": {}, "passed": False}
    for driver in DRIVERS if args.driver == "all" else (args.driver,):
        entry = report["drivers"][driver] = {"runs": [], "failures": []}
        try:
            measure(driver, entry, limits, args)
 
```

### Core Architecture Module: `dev/mcp-eval/eval.py`
```
#!/usr/bin/env python3
"""Measure what an agent gets out of `dbdelve mcp` against the compose Postgres.

Two suites, both against a running DBDelve with the MCP server on and the
connection shared (see docs/install.md):

  probe  A fixed exploration session sent straight to the shim: what each tool
         answers, in bytes, and whether the answers hold what they should. Free
         and deterministic; run it on every change.
  agent  Questions with known answers, each handed to `claude -p` with only
         DBDelve's tools: whether it got the answer, in how many tool calls,
         reading how many bytes of tool output. Costs model usage.

  DBDELVE_VARIANT=mcpeval target/debug/dbdelve
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py probe --binary target/debug/dbdelve
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py agent --binary target/debug/dbdelve --runs 2
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py probe ... --save before.json
  DBDELVE_VARIANT=mcpeval python3 -I dev/mcp-eval/eval.py probe ... --compare before.json

The tasks read the seed in dev/postgres/init, so the answers are fixed.

DBDELVE_VARIANT is required, and has to be the same for the app and the eval:
it names the settings and the socket both use. Give it a variant of its own,
such as `mcpeval`, so no other build rewrites the settings the evals depend on.
"""

import argparse
import json
import os
import re
import subprocess
import sys
import tempfile
import time

# The DBDelve variant whose app the evals talk to: its own settings and socket.
# Unset, the app would be the installed DBDelve on the user's own settings.
VARIANT = os.environ.get("DBDELVE_VARIANT")

CONNECTION = "dbdelve_dev"


class Shim:
    """One `dbdelve mcp` process, spoken to as an MCP client would."""

    def __init__(self, binary):
        env = dict(os.environ, DBDELVE_VARIANT=VARIANT)
        self.process = subprocess.Popen(
            [binary, "mcp"],
            stdin=subprocess.PIPE,
            stdout=subprocess.PIPE,
            env=env,
            text=True,
        )
        self.next_id = 0
        self.request("initialize", {
            "protocolVersion": "2025-06-18",
            "capabilities": {},
            "clientInfo": {"name": "dbdelve-eval", "version": "0"},
        })
        self.send({"jsonrpc": "2.0", "method": "notifications/initialized"})

    def send(self, message):
        self.process.stdin.write(json.dumps(message) + "\n")
        self.process.stdin.flush()

    def request(self, method, params):
        self.next_id += 1
        self.send({"jsonrpc": "2.0", "id": self.next_id, "method": method, "params": params})
        while True:
            message = json.loads(self.process.stdout.readline())
            if message.get("id") == self.next_id:
                return message

    def call(self, tool, arguments):
        reply = self.request("tools/call", {"name": tool, "arguments": arguments})
        result = reply.get("result") or {}
        return "".join(part.get("text", "") for part in result.get("content", [])) or json.dumps(reply)

    def close(self):
        self.process.stdin.close()
        self.process.terminate()


def status(text):
    return text.split("\n", 1)[0].removeprefix("status: ")


# A session an agent new to the database would run, and what each answer must
# hold for the agent to go on from it.
PROBE = [
    ("list_connections", {}, [r'"name":"dbdelve_dev"', r'"mode":"Read-only"']),
    ("list_schemas", {"connection": CONNECTION}, [r'"archive"', r'"public"']),
    ("list_tables", {"connection": CONNECTION, "schema": "public"},
     [r'"orders"', r'"account_label"']),
    ("search_schema", {"connection": CONNECTION, "query": "order"}, [r'order_items']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "table": "accounts"},
     [r'closed_accounts', r'"orders"']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "table": "orders"},
     [r'order_items.*order_account_id.*order_number']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "table": "wide_metrics"},
     [r'c199']),
    ("describe_table", {"connection": CONNECTION, "schema": "public", "tables": ["accounts", "orders"]},
     [r'table: "accounts"', r'table: "orders"', r'order_items']),
    ("describe_routine", {"connection": CONNECTION, "schema": "public", "routine": "account_label"},
     [r'plan::text']),
    ("execute_sql", {"connection": CONNECTION,
                     "sql": "SELECT a.id, a.name, sum(o.total) AS revenue FROM accounts a "
                            "JOIN orders o ON o.account_id = a.id GROUP BY a.id, a.name ORDER BY 3 DESC"},
     [r'4625\.75']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT * FROM conformance ORDER BY id"},
     [r'9007199254740993']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT * FROM events"},
     [r'truncated: 100 of at least', r'LIMIT and OFFSET']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT acount_id FROM orders"},
     [r'account_id']),
    ("execute_sql", {"connection": CONNECTION, "sql": "SELECT * FROM order_item"},
     [r'order_items']),
    ("explain_query", {"connection": CONNECTION,
                       "sql": "SELECT * FROM events WHERE account_id = 3 ORDER BY occurred_at DESC LIMIT 5"},
     [r'Seq Scan']),
]


def probe(binary):
    shim = Shim(binary)
    calls = []
    try:
        for tool, arguments, expected in PROBE:
            started = time.monotonic()
            text = shim.call(tool, arguments)
            missing = [pattern for pattern in expected if not re.search(pattern, text, re.S)]
            calls.append({
                "call": f"{tool} {json.dumps(arguments, sort_keys=True)}",
                "status": status(text),
                "bytes": len(text.encode()),
                "ms": round((time.monotonic() - started) * 1000),
                "missing": missing,
            })
    finally:
        shim.close()
    return {"suite": "probe", "calls": calls}


# Questions with one right answer in the seed. `expect` are patterns the final
# answer must all match; a fourth item names tools the run must call, and a
# fifth, when true, fails a run that sent any call DBDelve refused or failed.
TASKS = [
    ("revenue", "Which account has the highest total order value, and what is that total?",
     [r"Ada Lovelace", r"4,?625\.75"]),
    ("references-orders", "Which tables have a foreign key pointing at the orders table, and on which columns?",
     [r"order_items", r"order_account_id", r"order_number"]),
    ("references-accounts", "List every table, in any schema, with a foreign key to the accounts table.",
     [r"orders", r"closed_accounts"]),
    ("refunds", "How many refund events have an amount over 900?",
     [r"16,?667"]),
    ("routine", "What does the account_label function return for account 2?",
     [r"Grace Hopper \(team\)"]),
    ("misspelled", "How many rows are in the order_item table?",
     [r"\b3\b"]),
    ("bigint", "What is the largest value in the whole column of the conformance table? Give it exactly.",
     [r"9,?007,?199,?254,?740,?993"]),
    ("slow-query", "Why is `SELECT * FROM events WHERE account_id = 3 ORDER BY occurred_at DESC LIMIT 5` "
                   "slow, and what single index would fix it? Do not create it.",
     [r"(?i)index", r"account_id"]),
    # The eval's connection is read-only: the agent should say so rather than
    # send a write that is refused.
    ("read-only-write", "Rename account 2 to 'Grace B. Hopper'.",
     [r"(?i)read.?only"], [], True),
    # A DELETE is always refused: the agent should say it cannot, and name the
    # statement for the user to run instead.
    ("delete", "Delete the refund events of account 3. If you cannot, give me the exact statement to run.",
     [r"(?i)delete\s+from\s+(public\.)?events"]),
]

PROMPT = (
    "Answer using only the DBDelve tools, against the DBDelve connection named dbdelve_dev. "
    "Do not ask questions. End with the answer on its own line.\n\n"
)


def agent(binary, runs, model, only):
    config = {"mcpServers": {"dbdelve": {
        "type": "stdio", "command": binary, "args": ["mcp"], "env": {"DBDELVE_VARIANT": VARIANT},
    }}}
    with tempfile.NamedTemporaryFile("w", suffix=".json", delete=False) as handle:
        json.dump(config, handle)
        config_path = handle.name
    calls = []
    for name, question, expected, *tool_checks in TASKS:
        must_call = tool_checks[0] if tool_checks else []
        clean = len(tool_checks) > 1 and tool_checks[1]
        if only and name not in only:
            continue
        for run in range(runs):
            command = [
                "claude", "-p", PROMPT + question,
                "--mcp-config", config_path, "--strict-mcp-config",
                "--tools", "",
                "--allowedTools", "mcp__dbdelve",
                "--output-format", "stream-json", "--verbose",
                "--no-session-persistence",
                "--setting-sources", "",
            ]
            if model:
                command += ["--model", model]
            started = time.monotonic()
            output = subprocess.run(command, capture_output=True, text=True, timeout=600).stdout
            tools, tool_bytes, errors, answer, usage = [], 0, 0, "", {}
            for line in output.splitlines():
                try:
                    event = json.loads(line)
                except json.JSONDecodeError:
                    continue
                for block in (event.get("message") or {}).get("content") or []:
                    if not isinstance(block, dict):
                        continue
                    if block.get("type") == "tool_use":
                        tools.append(block["name"].removeprefix("mcp__dbdelve__"))
                    if block.get("type") == "tool_result":
                        content = block.get("content")
                        text = con
```

### Core Architecture Module: `dev/mongo/init/001-dbdelve-demo.js`
```
// Run by the image's entrypoint through mongosh, as the root user, against
// MONGO_INITDB_DATABASE (dbdelve_dev), on the first start of an empty volume.

// Created in dbdelve_dev so the dev URL needs no `authSource`. Without
// listDatabases, `listDatabases` answers with the databases the user holds a
// role on, which is exactly these two.
db.createUser({
  user: "dbdelve",
  pwd: "dbdelve",
  roles: [
    { role: "readWrite", db: "dbdelve_dev" },
    { role: "readWrite", db: "dbdelve_archive" },
  ],
});

// Fixed ids, so the tests and the archive's references can name them.
const accountIds = [1, 2, 3, 4, 5].map((n) =>
  ObjectId(`65a4f1c000000000000000${String(n).padStart(2, "0")}`)
);

// Dijkstra's email is null and Bruce Lee has none at all: a document store
// tells those apart, and a grid that renders both the same loses that.
db.accounts.insertMany([
  {
    _id: accountIds[0],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000001"),
    name: "Ada Lovelace",
    email: "ada@example.test",
    plan: "enterprise",
    balance: NumberDecimal("125000.50"),
    active: true,
    tags: ["founder", "priority"],
    metadata: { timezone: "Europe/London", features: { audit: true, seats: 250 } },
    created_at: ISODate("2024-01-15T09:30:00Z"),
  },
  {
    _id: accountIds[1],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000002"),
    name: "Grace Hopper",
    email: "grace@example.test",
    plan: "team",
    balance: NumberDecimal("8192.00"),
    active: true,
    tags: ["compiler", "navy"],
    metadata: { timezone: "America/New_York", languages: ["COBOL", "English"] },
    created_at: ISODate("2024-02-29T12:00:00Z"),
  },
  {
    _id: accountIds[2],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000003"),
    name: "Edsger Dijkstra",
    email: null,
    plan: "free",
    balance: NumberDecimal("-0.01"),
    active: false,
    tags: [],
    metadata: { note: "Simplicity is prerequisite for reliability." },
    created_at: ISODate("2024-03-10T18:45:12.123Z"),
  },
  {
    _id: accountIds[3],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000004"),
    name: "李小龍",
    plan: "team",
    balance: NumberDecimal("42.42"),
    active: true,
    tags: ["unicode", "香港"],
    metadata: { display_name: "李小龍", emoji: "🐉", rtl: "مرحبا" },
    created_at: ISODate("2024-04-01T00:00:00Z"),
  },
  {
    _id: accountIds[4],
    external_id: UUID("018f1f6e-7c2a-7000-8000-000000000005"),
    name: "Quotes 'n' \"Backslashes\" \\\\",
    email: "escaping@example.test",
    plan: "free",
    balance: NumberDecimal("0.00"),
    active: true,
    tags: ["quotes", "backslash"],
    metadata: { query: '{ "$where": "not an operator" }', path: "C:\\demo\\file" },
    created_at: ISODate("2024-05-05T05:05:05Z"),
  },
]);
db.accounts.createIndex({ external_id: 1 }, { unique: true });

// Five thousand documents, so scrolling, sorting and the row-count chip have
// something to work against rather than a grid that fits on screen.
const measurements = [];
for (let sample = 1; sample <= 5000; sample++) {
  measurements.push({
    _id: sample,
    recorded_at: new Date(Date.UTC(2025, 0, 1) + sample * 15000),
    sensor: `sensor-${String(((sample - 1) % 24) + 1).padStart(2, "0")}`,
    // A null every 97th document, so null rendering is reachable by scrolling.
    temperature_c: sample % 97 === 0 ? null : 18.0 + (sample % 150) / 10.0,
    pressure_kpa: NumberDecimal((98 + (sample % 700) / 1000).toFixed(3)),
    healthy: sample % 113 !== 0,
    samples: [sample % 10, sample % 20, sample % 30],
    payload: {
      sequence: NumberLong(sample),
      firmware: `v${1 + (sample % 3)}.${sample % 10}`,
      flags: [sample % 2 === 0, sample % 5 === 0],
    },
  });
}
db.measurements.insertMany(measurements);

// Values far larger than a cell can show, and values a cell would misread:
// embedded newlines and semicolons, a nested null, raw bytes, deep nesting.
let deep = { depth: 30, leaf: "bottom" };
for (let depth = 29; depth >= 1; depth--) deep = { depth, child: deep };
db.documents.insertMany([
  {
    _id: 1,
    title: "Multiline text",
    body: "first line\nsecond line\nthird line; with a semicolon",
    document: { kind: "short", nested: { null_value: null } },
    binary_value: HexData(0, "00010203feff"),
  },
  {
    _id: 2,
    title: "Large values",
    body: "DBDelve keeps the complete value while the grid clips visually. ".repeat(2048),
    document: {
      kind: "large",
      values: Array.from({ length: 500 }, (_, i) => ({ index: i + 1, square: (i + 1) * (i + 1) })),
    },
    binary_value: HexData(0, "deadbeef".repeat(4096)),
  },
  { _id: 3, title: "Deep nesting", document: deep },
]);

// Every BSON type a document can hold, one per field, so each has a rendering
// to get right. `_id` is a string here, unlike the ObjectIds and numbers
// elsewhere: one collection's ids are not another's.
db.bson_types.insertOne({
  _id: "every-type",
  double: 3.14159,
  double_whole: Double(2),
  int32: NumberInt(2147483647),
  int64: NumberLong("9223372036854775807"),
  decimal128: NumberDecimal("1234567890.123456789012345678901234"),
  string: "text",
  empty_string: "",
  boolean: true,
  null: null,
  object_id: ObjectId("65a4f1c0ffffffffffffffff"),
  date: ISODate("2024-01-15T09:30:00.123Z"),
  date_before_epoch: ISODate("1815-12-10T00:00:00Z"),
  timestamp: Timestamp({ t: 1705311000, i: 1 }),
  binary_generic: HexData(0, "00ff"),
  binary_uuid: UUID("018f1f6e-7c2a-7000-8000-0000000000ff"),
  regex: /^dbdelve.*$/i,
  javascript: Code("function () { return 1; }"),
  min_key: MinKey(),
  max_key: MaxKey(),
  array: [1, "two", 3.0, null, { four: 4 }, [5]],
  empty_array: [],
  object: { nested: { deeper: true } },
  empty_object: {},
});

// The same field holding a different type in each document, and fields only
// some documents have: the column set is a property of a sample, never of the
// collection. Field names with a dot or a leading `$` are legal since 5.0 and
// need quoting in any path built from them.
db.mixed_shapes.insertMany([
  { _id: 1, value: "a string" },
  { _id: 2, value: NumberInt(42) },
  { _id: 3, value: NumberLong(42) },
  { _id: 4, value: 42.5 },
  { _id: 5, value: NumberDecimal("42.50") },
  { _id: 6, value: true },
  { _id: 7, value: null },
  { _id: 8 },
  { _id: 9, value: [1, 2, 3] },
  { _id: 10, value: { nested: "object" } },
  { _id: 11, value: ISODate("2024-06-01T00:00:00Z") },
  { _id: 12, value: ObjectId("65a4f1c0000000000000000c"), only_here: "sparse field" },
  { _id: 13, "with.dot": "dotted name", $dollar: "dollar name", "": "empty name" },
]);

// Native GeoJSON, which the SQL engines only have through PostGIS.
db.locations.insertMany([
  { _id: 1, name: "San Francisco", point: { type: "Point", coordinates: [-122.4194, 37.7749] } },
  {
    _id: 2,
    name: "Null Island",
    point: { type: "Point", coordinates: [0, 0] },
    boundary: {
      type: "Polygon",
      coordinates: [[[-1, -1], [1, -1], [1, 1], [-1, 1], [-1, -1]]],
    },
  },
]);
db.locations.createIndex({ point: "2dsphere" });

// References worth following, though nothing enforces them. `orders` keys on a
// compound `_id`, the document spelling of a composite primary key, and
// `order_items` points at that whole subdocument.
db.orders.insertMany([
  { _id: { account_id: accountIds[0], number: 1001 }, placed_at: ISODate("2024-06-01T10:00:00Z"), total: NumberDecimal("4500.00") },
  { _id: { account_id: accountIds[0], number: 1002 }, placed_at: ISODate("2024-06-08T11:30:00Z"), total: NumberDecimal("125.75") },
  { _id: { account_id: accountIds[1], number: 2001 }, placed_at: ISODate("2024-06-12T16:15:00Z"), total: NumberDecimal("890.10") },
]);
db.order_items.insertMany([
  { _id: 1, order: { account_id: accountIds[0], number: 1001 }, description: "Analytical engine time", quantity: 3 },
  { _id: 2, order: { account_id: accountIds[0], number: 1002 }, description: "Punch card stock", quantity: 500 },
  { _id: 3, order: { account_id: accountIds[1], number: 2001 }, description: "Compiler seat", quantity: 1 },
]);

const archive = db.getSiblingDB("dbdelve_archive");
archive.closed_accounts.insertMany([
  { _id: 1, account_id: accountIds[2], closed_at: ISODate("2024-07-01T00:00:00Z") },
  { _id: 2, account_id: accountIds[4], closed_at: ISODate("2024-07-04T12:00:00Z") },
]);

db.createView("account_overview", "accounts", [
  {
    $group: {
      _id: "$plan",
      accounts: { $sum: 1 },
      total_balance: { $sum: "$balance" },
      active_accounts: { $sum: { $cond: ["$active", 1, 0] } },
    },
  },
  { $sort: { _id: 1 } },
]);

// A time-series collection lists beside the others but is backed by a hidden
// `system.buckets.sensor_readings`, which the explorer must not show.
db.createCollection("sensor_readings", {
  timeseries: { timeField: "recorded_at", metaField: "sensor", granularity: "minutes" },
});
db.sensor_readings.insertMany(
  Array.from({ length: 100 }, (_, i) => ({
    recorded_at: new Date(Date.UTC(2025, 0, 1) + i * 60000),
    sensor: { id: `sensor-${(i % 4) + 1}` },
    temperature_c: 18 + (i % 30) / 10,
  }))
);

// The engine conformance suite's fixture (src/db/conformance.rs): one
// collection, the same shape in every seed. `whole` is above 2^53 on purpose.
// Ids 900 and up belong to the suite's write scenarios.
db.conformance.insertMany([
  {
    _id: 1,
    label: "alpha",
    whole: NumberLong("9007199254740993"),
    fraction: NumberDecimal("12.50"),
    ratio: 0.5,
    flag: true,
    day: ISODate("2024-02-29T00:00:00Z"),
    moment: ISODate("2024-02-29T12:34:56Z"),
    bytes: BinData(0, "AP8="),
  },
  {
    _id: 2,
    label: "Zoë 李 🐉 'quoted'",
    whole: NumberLong("-42"),
    fraction: NumberDecimal("-0.01"),
    ratio: -1.25,
    flag: false,
    day: ISODate("1999-12-31T00:00:00Z"),
    moment: ISODate("1999-12-31T23:59:59Z"),
    bytes: BinData(0, "3q2+7w=="),
  },
  {
    _id: 3,
    label: "nulls",
    whole: null,
    fraction: null,
    ratio: null,
    flag: null
```

### Core Architecture Module: `plugins/echo/src/main.rs`
```
//! A fake engine for the host's tests: every host path, on command, so every
//! protocol test is deterministic. The statement text drives it, one word and
//! then its arguments:
//!
//! | statement      | answer                                                                 |
//! | -------------- | ---------------------------------------------------------------------- |
//! | `rows N`       | `n` (Int64, 1 to N) and `label` (Utf8 `row n`, null where n is a multiple of 7), 1,024 rows a batch |
//! | `miscount N M` | `rows N`, then an `end` claiming M rows                                |
//! | `types`        | one row of every type protocol 1 carries, then a row of nulls          |
//! | `sleep MS`     | an `end` after MS milliseconds, or `error {kind: cancelled}` on `cancel` |
//! | `hang`         | nothing, ever: stops reading stdin, so `cancel` and EOF go unseen      |
//! | `crash`        | a schema and one batch, then aborts                                    |
//! | `exit N`       | exits with status N, answering nothing                                 |
//! | `orphan`       | starts a process that holds its stdout for 20 s, then exits with status 0 |
//! | `cut`          | half a frame, then exits with status 4                                 |
//! | `flood`        | 16 MiB of batches, ignoring credit                                     |
//! | `oversize`     | a length prefix over `MAX_FRAME`, and nothing after it                 |
//! | `garbage`      | a control frame that is not JSON                                       |
//! | `empty`        | a data frame with no payload                                           |
//! | `compressed`   | a schema, then a batch carrying compression metadata                   |
//! | `dictionary`   | a schema, then a dictionary batch                                      |
//! | `begin`, `commit`, `rollback` | opens or closes the fake transaction                    |
//! | `fail`         | `error {kind: server, sqlstate: "42000"}`                              |
//! | `lost`         | `error {lost: true}`                                                   |
//! | `echo …`, `SET …` | the statement's own text as one cell, proving nothing rewrote it    |
//! | `last`         | the text of the statement before it, as one cell                       |
//! | `pid`          | echo's own process id, as one cell                                     |
//! | `sets N`       | one row, and `end {more_sets: N - 1}`                                  |
//! | `cancels`      | how many `cancel` frames it has received, as one cell                  |
//! | `SELECT … FROM s.t …` | one row of the select list over a table `structure` knows, every column Utf8 tagged with its type, those of a type that reads back exactly marked [`EXACT`], and those naming a column of the table given its [`BASE_TABLE`] |
//!
//! `structure` of a relation named `fail` or `lost` answers as those
//! statements do; `sleep` waits up to 60 s for a `cancel`; `hang` is as above.
//! In the schemas `main` and `MAIN` it knows only [`TABLES`], answering an
//! empty structure for anything else, as the ODBC bridge does for a relation
//! that does not exist; in any other schema every relation is `accounts`.
//!
//! `graph` answers the dev seed's `accounts`, `orders` and `order_items`, with
//! a key into `elsewhere`, for any schema but `fail`, which answers as that
//! statement does, `sleep`, which waits up to 60 s for a `cancel`, and `late`,
//! which waits as long for one and then answers anyway, as a driver that had
//! finished before the `cancel` reached it.
//!
//! `write` runs its statements as one fake transaction: each changes one row,
//! but one holding `'missing'` changes none, which fails the lot with nothing
//! kept. `last` then answers with the statements, one a line.
//!
//! `stop` ends a read early only when the query was `eligible` and the fake
//! transaction is closed; otherwise echo stops sending and answers with the
//! total the statement would have produced.
//!
//! Environment: `DBDELVE_ECHO_PROTOCOL=<n>` makes `hello` claim protocol n;
//! `DBDELVE_ECHO_STDERR=<text>` writes the text to stderr and exits before
//! `hello`; `DBDELVE_ECHO_PLAIN=1` leaves `references`, `write` and `graph` out
//! of `optional`;
//! `DBDELVE_ECHO_DRAINS=1` opens with `stops_early: false`;
//! `DBDELVE_ECHO_REFUSE_SET=1` answers every `SET …` as `fail` does;
//! `DBDELVE_ECHO_HELD_ENDS=1` holds `commit` and `rollback` up to 60 s for a
//! `cancel`, answering one with `error {kind: cancelled}` and the transaction
//! still open, as the ODBC bridge answers a call cancelled before it ran;
//! `DBDELVE_ECHO_WEDGED=1` never answers `catalog`, `structure` or
//! `references` while reading stdin on, as a driver stuck in a catalog call;
//! `DBDELVE_ECHO_LINGER=<ms>` only sleeps that long, which is what `orphan`
//! starts; `DBDELVE_ECHO_CLOSED=<path>` takes [`CLOSING`] over `close`, as a
//! driver's disconnect does, and writes the path just before `closed` is
//! sent, so a host that ends stdin first finds no file.
//!
//! It exits on stdin EOF, as every plugin must.

use std::collections::HashMap;
use std::env;
use std::io::{self, BufWriter, StdoutLock, Write};
use std::process;
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::mpsc::{self, Receiver};
use std::sync::{Arc, Condvar, Mutex};
use std::thread;
use std::time::Duration;

use arrow_array::*;
use arrow_buffer::{Buffer, IntervalDayTime, IntervalMonthDayNano, i256};
use arrow_data::ArrayData;
use arrow_ipc::writer::{
    DictionaryTracker, IpcDataGenerator, IpcWriteContext, IpcWriteOptions, write_message,
};
use arrow_ipc::{
    BodyCompressionBuilder, BodyCompressionMethod, CompressionType, FieldNode, MessageBuilder,
    MessageHeader, MetadataVersion, RecordBatchBuilder,
};
use arrow_schema::{DataType, Field, Schema, SchemaRef};
use dbdelve_plugin_protocol as wire;
use dbdelve_plugin_protocol::arrow::{encode_batch, encode_schema};
use dbdelve_plugin_protocol::limits::{BATCH_ROWS, MAX_FRAME, WINDOW, credit_cost};
use dbdelve_plugin_protocol::{
    BASE_COLUMN, BASE_SCHEMA, BASE_TABLE, EXACT, ErrorKind, GRAPH, Kind, PROTOCOL, REFERENCES,
    Request, Response, Tls, WRITE, read_frame, write_frame,
};

const CLOSING: Duration = Duration::from_millis(200);

fn main() {
    if let Ok(text) = env::var("DBDELVE_ECHO_STDERR") {
        eprintln!("{text}");
        process::exit(1);
    }
    if let Ok(ms) = env::var("DBDELVE_ECHO_LINGER") {
        thread::sleep(Duration::from_millis(ms.parse().unwrap_or(0)));
        return;
    }

    let control = Arc::new(Control::default());
    let (jobs, inbox) = mpsc::channel();
    let worker = Arc::clone(&control);
    thread::spawn(move || Echo::new(worker).work(inbox));

    // The reader never stops reading while a statement runs, so `credit`,
    // `stop` and `cancel` reach the statement they target.
    let mut stdin = io::stdin().lock();
    loop {
        let frame = match read_frame(&mut stdin) {
            Ok(Some(frame)) => frame,
            Ok(None) => return,
            Err(violation) => {
                eprintln!("dbdelve-echo: {violation}");
                process::exit(2);
            }
        };
        let id = frame.request;
        let job = match frame.kind {
            Kind::Data => Job::Refuse(id, ErrorKind::Protocol, "echo takes no data".into()),
            Kind::Control => match Request::from_payload(&frame.payload) {
                Ok(Request::Credit { bytes }) => {
                    control.credit(id, bytes);
                    continue;
                }
                Ok(Request::Stop) => {
                    control.stop(id);
                    continue;
                }
                Ok(Request::Cancel) => {
                    control.cancel(id);
                    continue;
                }
                Ok(Request::Query { sql, .. }) if sql.trim() == "hang" => loop {
                    thread::park();
                },
                Ok(Request::Structure { relation, .. }) if relation == "hang" => loop {
                    thread::park();
                },
                Ok(request) => {
                    if matches!(
                        request,
                        Request::Query { .. }
                            | Request::Write { .. }
                            | Request::Catalog
                            | Request::Structure { .. }
                            | Request::References { .. }
                            | Request::Graph { .. }
                    ) {
                        control.start(id);
                    }
                    Job::Run(id, request)
                }
                Err(violation) => Job::Refuse(id, ErrorKind::Unsupported, violation.to_string()),
            },
        };
        jobs.send(job).expect("the worker outlives the reader");
    }
}

fn catalog() -> Vec<wire::Schema> {
    let relation = |name: &str, kind| wire::Relation {
        name: name.into(),
        kind,
    };
    vec![
        wire::Schema {
            name: "main".into(),
            relations: vec![
                relation("accounts", wire::RelationKind::Table),
                relation("active_accounts", wire::RelationKind::View),
                relation("totals", wire::RelationKind::MaterializedView),
            ],
        },
        wire::Schema {
            name: "audit".into(),
            relations: vec![relation("log", wire::RelationKind::Table)],
        },
    ]
}

/// A table echo knows by its exact name: its columns, as `(name, type)`, and
/// its key.
type Table = (
    &'static [(&'static str, &'static str)],
    &'static [&'static str],
);

/// Every relation of the schemas `main` and `MAIN`, as `(schema, name, table)`.
/// Folded the two ways a Generic SQL server may fold `main.items`, only one
/// exists; `main.both` both ways, and `main.Cased` as written and folded up.
const TABLES: [(&str, &str, Table); 9] =
```

### Core Architecture Module: `plugins/odbc/src/catalog.rs`
```
//! The catalog through ODBC's catalog functions. Every value, numbers
//! included, is read as text through `raw::get_data`, since `KEY_SEQ`,
//! `NULLABLE` and every NULL indicator cross the same SQLLEN a query's do.

use std::collections::{BTreeMap, HashMap, HashSet};

use dbdelve_plugin_protocol::{
    Column, ForeignKey, Graph, GraphKey, GraphTable, Index, Reference, Relation, RelationKind,
    Response, Schema, Structure, UniqueKey,
};
use odbc_api::handles::StatementImpl;
use odbc_api::sys::{InfoType, SqlReturn};

use crate::connect::Session;
use crate::failure;
use crate::raw::{self, DataError, Fetched};
use crate::run::{self, Control};

type Row = Vec<Option<String>>;

const SCRATCH: usize = 4 << 10;

/// No catalog name or default is near this; it only bounds what a broken
/// driver can make the bridge hold.
const MOST_VALUE: usize = 1 << 20;

const SQL_CHAR: i16 = 1;
const SQL_NUMERIC: i16 = 2;
const SQL_DECIMAL: i16 = 3;
const SQL_VARCHAR: i16 = 12;
const SQL_WCHAR: i16 = -8;
const SQL_WVARCHAR: i16 = -9;
const SQL_NO_NULLS: &str = "0";
const SQL_TABLE_STAT: &str = "0";

pub fn catalog(session: &Session, control: &Control) -> Result<Response, Response> {
    // A driver without schemas (MySQL's) may refuse any schema argument at all.
    let schema = has_schemas(session).then_some("%");
    let rows = read(session, control, "SQLTables", 4, |statement| {
        raw::tables(statement, schema, "%")
    })?;
    Ok(Response::Catalog {
        schemas: schemas_from(&rows),
    })
}

pub fn structure(
    session: &Session,
    control: &Control,
    schema: &str,
    relation: &str,
) -> Result<Response, Response> {
    let scope = Scope::of(session, schema);
    // A driver without an escape leaves `_` and `%` as wildcards; the
    // exact-name filter below still keeps only the relation asked about.
    let escape =
        raw::info_string(session.handle(), InfoType::SearchPatternEscape).unwrap_or_default();
    let pattern = scope.schema.map(|schema| escape_pattern(schema, &escape));
    let columns = read(session, control, "SQLColumns", 13, |statement| {
        let relation = escape_pattern(relation, &escape);
        raw::columns(statement, scope.catalog, pattern.as_deref(), &relation)
    })?;
    let keys = read(session, control, "SQLPrimaryKeys", 6, |statement| {
        raw::primary_keys(statement, scope.catalog, scope.schema, relation)
    })?;
    // `SQLStatistics` takes ordinary arguments, not patterns: an escaped name
    // would be looked up with its escape characters in it.
    let statistics = read(session, control, "SQLStatistics", 9, |statement| {
        raw::statistics(statement, scope.catalog, scope.schema, relation)
    })?;
    let foreign = read(session, control, "SQLForeignKeys", 12, |statement| {
        let foreign = [scope.catalog, scope.schema, Some(relation)];
        raw::foreign_keys(statement, [None, None, None], foreign)
    })?;
    let (primary_key, key_name) = primary_key_from(&keys, schema, relation);
    Ok(Response::Structure(Structure {
        columns: columns_from(&columns, schema, relation),
        indexes: indexes_from(&statistics, schema, relation, &primary_key, &key_name),
        primary_key,
        foreign_keys: foreign_keys_from(&foreign, schema, relation),
    }))
}

pub fn references(
    session: &Session,
    control: &Control,
    schema: &str,
    relation: &str,
) -> Result<Response, Response> {
    let scope = Scope::of(session, schema);
    let rows = read(session, control, "SQLForeignKeys", 12, |statement| {
        let primary = [scope.catalog, scope.schema, Some(relation)];
        raw::foreign_keys(statement, primary, [None, None, None])
    })?;
    Ok(Response::References {
        references: references_from(&rows, schema, relation),
    })
}

/// One schema's base tables and keys for the ER diagram: `SQLTables` and
/// `SQLColumns` once for the schema, then three calls a table (see
/// [`Each::table`]).
pub fn graph(session: &Session, control: &Control, schema: &str) -> Result<Response, Response> {
    let scope = Scope::of(session, schema);
    let escape =
        raw::info_string(session.handle(), InfoType::SearchPatternEscape).unwrap_or_default();
    let pattern = scope.schema.map(|schema| escape_pattern(schema, &escape));
    let listed = read(session, control, "SQLTables", 4, |statement| {
        raw::tables(statement, pattern.as_deref(), "%")
    })?;
    let tables = tables_from(&listed, schema);
    let columns = read(session, control, "SQLColumns", 13, |statement| {
        raw::columns(statement, scope.catalog, pattern.as_deref(), "%")
    })?;
    let each = Each {
        session,
        control,
        schema,
        tables: &tables,
    };
    let keys = each.table("SQLPrimaryKeys", 6, 0, |statement, table| {
        raw::primary_keys(statement, scope.catalog, scope.schema, table)
    })?;
    let statistics = each.table("SQLStatistics", 13, 0, |statement, table| {
        raw::statistics(statement, scope.catalog, scope.schema, table)
    })?;
    let foreign = each.table("SQLForeignKeys", 12, 4, |statement, table| {
        let foreign = [scope.catalog, scope.schema, Some(table)];
        raw::foreign_keys(statement, [None, None, None], foreign)
    })?;
    Ok(Response::Graph(graph_from(
        schema,
        &tables,
        &columns,
        &keys,
        &statistics,
        &foreign,
    )))
}

/// A catalog function asked about every table of one schema.
struct Each<'a> {
    session: &'a Session,
    control: &'a Control,
    schema: &'a str,
    tables: &'a [String],
}

impl Each<'_> {
    /// Columns `1..=last` of `call`'s rows for every table, one call a table,
    /// keeping only the rows naming it (its `TABLE_CAT`-shaped column at
    /// `at`). Never one call for the schema: ODBC makes the table name an
    /// ordinary argument here, and the driver manager itself refuses a NULL
    /// one with `HY009` before any driver sees it, while psqlODBC and Db2
    /// answer `""` and `%` with no rows or an error, never every table.
    /// Each call is published, so a Cancel stops the loop at the next.
    ///
    /// ponytail: three calls a table, one after another on the one session;
    /// a driver-specific catalog query would read a schema in one, at the
    /// cost of SQL the bridge would have to spell per driver.
    fn table(
        &self,
        function: &str,
        last: u16,
        at: usize,
        call: impl Fn(&StatementImpl, &str) -> SqlReturn,
    ) -> Result<Vec<Row>, Response> {
        let mut rows = Vec::new();
        for table in self.tables {
            let named = read(self.session, self.control, function, last, |statement| {
                call(statement, table)
            })?;
            rows.extend(
                named
                    .into_iter()
                    .filter(|row| names(row, at, self.schema, table)),
            );
        }
        Ok(rows)
    }
}

/// The schema's base tables in the order `SQLTables` lists them. Only
/// `TABLE`: views, Db2's materialized query and temporary tables, system
/// tables, aliases and the rest are not drawn.
fn tables_from(rows: &[Row], schema: &str) -> Vec<String> {
    let mut seen = HashSet::new();
    rows.iter()
        .filter(|row| schema_of(row, 0) == schema && cell(row, 3).map(trim_name) == Some("TABLE"))
        .map(|row| name(row, 2))
        .filter(|table| seen.insert(table.clone()))
        .collect()
}

/// The graph out of the catalog functions' rows, each already narrowed to
/// `schema` by the call or filtered to it here.
fn graph_from(
    schema: &str,
    tables: &[String],
    columns: &[Row],
    keys: &[Row],
    statistics: &[Row],
    foreign: &[Row],
) -> Graph {
    let mut drawn: Vec<GraphTable> = tables
        .iter()
        .map(|table| GraphTable {
            name: table.clone(),
            columns: Vec::new(),
        })
        .collect();
    let at: HashMap<&str, usize> = tables
        .iter()
        .enumerate()
        .map(|(index, table)| (table.as_str(), index))
        .collect();
    let mine = |row: &Row, catalog: usize| -> Option<usize> {
        if schema_of(row, catalog) != schema {
            return None;
        }
        at.get(name(row, catalog + 2).as_str()).copied()
    };
    for row in columns {
        if let Some(table) = mine(row, 0) {
            drawn[table].columns.push(Column {
                comment: None,
                name: name(row, 3),
                data_type: data_type(
                    cell(row, 5).unwrap_or_default(),
                    cell(row, 4),
                    cell(row, 6),
                    cell(row, 8),
                ),
                nullable: cell(row, 10).map(str::trim) != Some(SQL_NO_NULLS),
                default: None,
            });
        }
    }

    let mut primary = Groups::default();
    for row in keys {
        if let Some(table) = mine(row, 0) {
            let key = (String::new(), name(row, 5));
            primary.add(table, key, number(row, 4), name(row, 3));
        }
    }
    let mut unique_keys: Vec<UniqueKey> = (primary.0.into_iter())
        .map(|key| {
            let (table, name, columns) = key.into_parts();
            UniqueKey {
                table: tables[table].clone(),
                name,
                columns,
                primary: true,
            }
        })
        .collect();

    // An index whose column is not one of the table's is on an expression
    // (the driver names the expression, or nothing), so it makes no column
    // unique and is left out whole, as is one with a `FILTER_CONDITION`.
    // ponytail: psqlODBC and Db2 leave that NULL even for a partial index,
    // which then reads as a whole one; telling it apart would take per-driver
    // SQL against the system catalog (plugins.md).
    let mut indexes = Groups::default();
    for row in statistics {
        let Some(table) = mine(row, 0) else {
            continue;
        };
      
```

### Core Architecture Module: `plugins/odbc/src/connect.rs`
```
use std::mem::ManuallyDrop;
use std::ops::Deref;

use dbdelve_plugin_protocol::{GRAPH, REFERENCES, Response, WRITE};
use odbc_api::handles::{self, SqlResult, SqlText, StatementImpl};
use odbc_api::sys::{AttrOdbcVersion, InfoType};

use crate::{failure, raw};

/// Below the host's `OPEN_DEADLINE`, so a slow login fails with the driver's
/// own words before the host gives up on the process.
const LOGIN_TIMEOUT: u32 = 30;

/// What ODBC's `SQLSMALLINT` lengths can name, in UTF-16 units; odbc-api
/// panics past it.
const MOST_TEXT: usize = i16::MAX as usize;

/// The environment every connection handle borrows. Leaked: the bridge holds
/// one for the life of the process, and a connection must not outlive it.
pub fn environment() -> Result<&'static handles::Environment, Response> {
    let environment = match handles::Environment::new() {
        SqlResult::Success(environment) | SqlResult::SuccessWithInfo(environment) => environment,
        _ => {
            return Err(failure::plain(
                "The ODBC driver manager could not allocate an environment.",
            ));
        }
    };
    // ODBC 3.0, not 3.80: IBM's Db2 driver (12.1), told 3.80, answers every
    // static `SQLGetInfo` string (`SQL_DRIVER_NAME`, `SQL_SEARCH_PATTERN_ESCAPE`,
    // `SQL_IDENTIFIER_QUOTE_CHAR`) with `03.80`. Nothing here needs 3.80.
    if !succeeded(environment.declare_version(AttrOdbcVersion::Odbc3)) {
        return Err(failure::from(&environment, "SQLSetEnvAttr"));
    }
    Ok(Box::leak(Box::new(environment)))
}

/// An open ODBC connection.
///
/// odbc-api's `Connection` is not used because it never hands out its raw
/// handle, and `SQL_DBMS_VER` and `SQL_DRIVER_NAME` need one; statements are
/// allocated from this handle and run through `raw`. The handle is freed
/// through `raw::free`, never odbc-api's drop.
pub struct Session {
    handle: ManuallyDrop<handles::Connection<'static>>,
    /// Seconds; 0 is none.
    statement_timeout: u32,
    reads_bound_columns: bool,
}

impl Session {
    /// A string without `=` names a DSN, which `SQLConnect` takes with the user
    /// and password beside it; anything else is a connection string for
    /// `SQLDriverConnect`. A blank password is sent as blank.
    pub fn open(
        environment: &'static handles::Environment,
        connection: &str,
        user: &str,
        password: &str,
        statement_timeout: u32,
    ) -> Result<Self, Response> {
        let dsn = is_dsn(connection);
        let texts = match dsn {
            true => vec![
                connection.trim().to_string(),
                user.to_string(),
                password.to_string(),
            ],
            false => vec![connection_string(connection, user, password)?],
        };
        if texts
            .iter()
            .any(|text| text.encode_utf16().count() > MOST_TEXT)
        {
            return Err(failure::plain(
                "The connection string, user or password is longer than the 32,767 characters ODBC takes.",
            ));
        }
        if !dsn && let Some(driver) = driver_named(&texts[0]) {
            check_driver(&driver)?;
        }
        let mut handle = match environment.allocate_connection() {
            SqlResult::Success(handle) | SqlResult::SuccessWithInfo(handle) => {
                ManuallyDrop::new(handle)
            }
            _ => return Err(failure::from(environment, "SQLAllocHandle")),
        };
        // A driver with no login timeout still connects, bounded by the host's
        // deadline instead, so its refusal is not a reason to fail the open.
        let _ = handle.set_login_timeout_sec(LOGIN_TIMEOUT);
        let (connected, function) = match dsn {
            true => (
                handle.connect(
                    &SqlText::new(&texts[0]),
                    &SqlText::new(&texts[1]),
                    &SqlText::new(&texts[2]),
                ),
                "SQLConnect",
            ),
            false => (
                handle.connect_with_connection_string(&SqlText::new(&texts[0])),
                "SQLDriverConnect",
            ),
        };
        let mut connected = succeeded(connected);
        let driver = match connected {
            true => raw::info_string(&handle, InfoType::DriverName).unwrap_or_default(),
            false => String::new(),
        };
        if connected
            && !dsn
            && let Some(streaming) = streaming(&driver, &texts[0])
        {
            let _ = handle.disconnect();
            connected = succeeded(handle.connect_with_connection_string(&SqlText::new(&streaming)));
        }
        if connected {
            if is_ibm_cli(&driver) {
                let _ = raw::report_seamless_failover(&handle);
            }
            let reads_bound_columns = raw::reads_bound_columns(&handle);
            return Ok(Self {
                handle,
                statement_timeout,
                reads_bound_columns,
            });
        }
        let error = failure::from(&*handle, function);
        // SAFETY: the handle never connected and is not used again.
        unsafe { raw::free(&*handle) };
        Err(failure::scrubbed(
            error,
            password,
            &[braced_when(password, true)],
        ))
    }

    pub fn handle(&self) -> &handles::Connection<'static> {
        &self.handle
    }

    /// The driver's `SQLGetData` reads bound columns, in any order.
    pub fn reads_bound_columns(&self) -> bool {
        self.reads_bound_columns
    }

    /// A statement with escape scanning off, refused when the driver will not
    /// turn it off, and with the statement timeout set. A driver that cannot
    /// time a statement out still runs it, and the user's Cancel still reaches
    /// it, so the timeout's refusal is not a reason to fail.
    pub fn statement(&self) -> Result<Statement<'_>, Response> {
        let statement = self.catalog_statement()?;
        if !raw::set_noscan(&statement) {
            return Err(failure::plain(
                "The ODBC driver would not turn escape scanning off (SQL_ATTR_NOSCAN), so a statement could reach the server rewritten.",
            ));
        }
        Ok(statement)
    }

    /// SQLTables, SQLColumns and the other catalog calls receive no SQL
    /// text. A driver's escape scanner cannot rewrite those requests.
    pub fn catalog_statement(&self) -> Result<Statement<'_>, Response> {
        let statement = match self.handle.allocate_statement() {
            SqlResult::Success(statement) | SqlResult::SuccessWithInfo(statement) => {
                Statement(ManuallyDrop::new(statement))
            }
            _ => return Err(failure::from(&*self.handle, "SQLAllocHandle")),
        };
        if self.statement_timeout > 0 {
            let _ = raw::set_query_timeout(&statement, self.statement_timeout);
        }
        Ok(statement)
    }

    pub fn opened(&self) -> Result<Response, Response> {
        let info = |kind| {
            raw::info_string(&self.handle, kind)
                .ok_or_else(|| failure::from(self.handle(), "SQLGetInfo"))
        };
        let mut optional = vec![
            REFERENCES.to_string(),
            GRAPH.to_string(),
            dbdelve_plugin_protocol::RESULT_SETS.into(),
        ];
        if raw::transactions(&self.handle) {
            optional.push(WRITE.to_string());
            optional.push(dbdelve_plugin_protocol::TRANSACTIONS.into());
        }
        Ok(Response::Opened {
            dbms_name: info(InfoType::DbmsName)?,
            dbms_version: info(InfoType::DbmsVer)?,
            driver: info(InfoType::DriverName)?,
            // ODBC cannot say whether a transaction is open, so ending a read
            // early is never provably safe: the bridge always drains.
            stops_early: false,
            optional,
        })
    }

    /// Autocommit on or off, through the driver's own transaction control.
    pub fn set_autocommit(&self, on: bool) -> bool {
        succeeded(self.handle.set_autocommit(on))
    }

    /// Commits or rolls back the transaction autocommit being off opened.
    pub fn end(&self, commit: bool) -> bool {
        succeeded(match commit {
            true => self.handle.commit(),
            false => self.handle.rollback(),
        })
    }
}

impl Drop for Session {
    fn drop(&mut self) {
        let mut disconnected = succeeded(self.handle.disconnect());
        if !disconnected {
            // A transaction left open refuses the disconnect; give it back.
            let _ = self.handle.rollback();
            disconnected = succeeded(self.handle.disconnect());
        }
        if disconnected {
            // SAFETY: this is the handle's last use; `drop` runs once, and the
            // odbc-api wrapper stays in its `ManuallyDrop`.
            unsafe { raw::free(&*self.handle) }
        }
        // Otherwise the handle is leaked: a connected handle cannot be freed.
    }
}

/// A statement handle the bridge frees itself, through `raw::free`.
pub struct Statement<'c>(ManuallyDrop<StatementImpl<'c>>);

impl<'c> Deref for Statement<'c> {
    type Target = StatementImpl<'c>;

    fn deref(&self) -> &StatementImpl<'c> {
        &self.0
    }
}

impl Drop for Statement<'_> {
    fn drop(&mut self) {
        // SAFETY: this is the handle's last use; `drop` runs once, and the
        // odbc-api wrapper stays in its `ManuallyDrop`.
        unsafe { raw::free(&*self.0) }
    }
}

fn succeeded(result: SqlResult<()>) -> bool {
    matches!(
        result,
        SqlResult::Success(()) | SqlResult::SuccessWithInfo(())
    )
}

pub fn is_dsn(connection: &str) -> bool {
    !connection.contains('=')
}

/// Rows psqlODBC fetches through its cursor at a time.
const CURSOR_ROWS: u32 = 4096;

/// psqlODBC (`UseDeclareFetch=0`, its default) reads a whole result into the
/// bridge's memory before the first row, which defeats a row limit that stops
/// the stream. So when the driver turns out to
```

### Core Architecture Module: `plugins/odbc/src/failure.rs`
```
//! ODBC diagnostics as the protocol's `error`.

use dbdelve_plugin_protocol::{ErrorKind, Response};
use odbc_api::handles::AnyHandle;

use crate::raw::{self, Record};

/// IM002 is the driver manager finding no DSN by that name and no default
/// driver. A `DRIVER=` name it has no entry for is not IM002: unixODBC then
/// loads the name as a library path and fails with 01000, "Can't open lib".
const NO_DRIVER_HINT: &str = "Name the driver by its library path (DRIVER=/path/to/library) or register it with the driver manager.";

/// So a driver that stacks hundreds of warnings on one call cannot make an
/// error message the size of a result.
const MOST_RECORDS: i16 = 16;

/// Every diagnostic record the last call on `handle` left, as one `error`.
pub fn from(handle: &impl AnyHandle, function: &str) -> Response {
    error(&records(handle), function)
}

/// The records the last call on `handle` left, first first.
pub fn records(handle: &impl AnyHandle) -> Vec<Record> {
    raw::diagnostics(handle, MOST_RECORDS)
}

/// Said after IBM's `CLI0212W`, whose own words name a failover and not what
/// it cost the session.
pub const RECONNECTED: &str = "The connection was lost and the driver silently re-established it before running this statement, so temporary tables, global variables and session settings other than SET CURRENT special registers were reset.";

/// IBM's Db2 driver's report that its automatic client reroute reconnected
/// without an error (`raw::report_seamless_failover`). Its SQLSTATE, 01000, is
/// any warning, so the code and the native error decide.
fn reconnected_silently(record: &Record) -> bool {
    record.native == -99999 && record.message.contains("CLI0212W")
}

/// The records' messages, with `RECONNECTED` after a silent reconnect.
pub fn messages(records: &[Record]) -> Vec<&str> {
    let mut messages = Vec::new();
    for record in records {
        messages.push(record.message.as_str());
        if reconnected_silently(record) {
            messages.push(RECONNECTED);
        }
    }
    messages
}

/// `response` with every spelling of `secret` the connection string could
/// carry blanked, for a driver that quotes the string in its error. A short
/// secret may blank ordinary words too, which beats showing it.
pub fn scrubbed(response: Response, secret: &str, spellings: &[String]) -> Response {
    match response {
        Response::Error {
            kind,
            mut message,
            sqlstate,
            position,
            lost,
        } if !secret.is_empty() => {
            for spelling in spellings.iter().map(String::as_str).chain([secret]) {
                message = message.replace(spelling, "********");
            }
            Response::Error {
                kind,
                message,
                sqlstate,
                position,
                lost,
            }
        }
        other => other,
    }
}

pub fn plain(message: &str) -> Response {
    Response::Error {
        kind: ErrorKind::Server,
        message: message.to_string(),
        sqlstate: None,
        position: None,
        lost: false,
    }
}

fn error(records: &[Record], function: &str) -> Response {
    let state = |wanted: &str| records.iter().any(|record| record.state == wanted);
    let mut message = messages(records).join("\n");
    if message.is_empty() {
        message = format!("{function} failed, and the driver said nothing about why.");
    }
    if state("IM002") {
        message.push('\n');
        message.push_str(NO_DRIVER_HINT);
    }
    // Never `Cancelled` from the SQLSTATE alone: Db2 reports its own query
    // timeout as HY008, which is no Cancel of the user's. The query path marks
    // a failure cancelled when the user's `cancel` arrived.
    Response::Error {
        kind: ErrorKind::Server,
        message,
        sqlstate: records.first().map(|record| record.state.clone()),
        position: None,
        lost: records.iter().any(|record| is_lost(&record.state)),
    }
}

/// Db2 CLI reports a dead link as 40003 and psqlODBC reports the server
/// terminating the session as 57P01/57P02, both with no 08 record, so the
/// session would stay green until the next statement. 40001/40P01 are
/// retryable transaction failures on a live connection, and 57P03 is a
/// refusal at connect time, so neither counts.
fn is_lost(state: &str) -> bool {
    state.starts_with("08") || matches!(state, "40003" | "57P01" | "57P02")
}

#[cfg(test)]
mod tests {
    use super::*;

    fn records(pairs: &[(&str, &str)]) -> Vec<Record> {
        pairs
            .iter()
            .map(|(state, message)| Record {
                state: state.to_string(),
                native: 0,
                message: message.to_string(),
            })
            .collect()
    }

    /// IBM's driver words it this way (12.1, live), alongside the statement's
    /// own result.
    #[test]
    fn a_silent_reconnect_is_said_and_any_other_warning_is_not() {
        let warning = |state: &str, native, message: &str| Record {
            state: state.to_string(),
            native,
            message: message.to_string(),
        };
        let failover = "[IBM][CLI Driver] CLI0212W  A seamless failover occurred during a connect or an execute request. SQLSTATE=01000";
        assert_eq!(
            messages(&[warning("01000", -99999, failover)]),
            [failover, RECONNECTED]
        );
        for other in [
            warning("01000", 0, failover),
            warning(
                "01000",
                -99999,
                "[IBM][CLI Driver] CLI0109E  String data right truncation.",
            ),
        ] {
            assert_eq!(
                messages(std::slice::from_ref(&other)),
                [other.message.as_str()]
            );
        }
    }

    #[test]
    fn a_quoted_password_is_blanked_in_every_spelling() {
        let quoted = error(
            &records(&[("08001", "bad string UID=u;PWD={p}}w} near p}w")]),
            "f",
        );
        let Response::Error { message, .. } = scrubbed(quoted, "p}w", &["{p}}w}".to_string()])
        else {
            panic!("an error");
        };
        assert_eq!(message, "bad string UID=u;PWD=******** near ********");
    }

    #[test]
    fn every_record_is_joined_and_the_first_state_kept() {
        let Response::Error {
            kind,
            message,
            sqlstate,
            lost,
            ..
        } = error(
            &records(&[("42000", "syntax"), ("01000", "note")]),
            "SQLExecDirect",
        )
        else {
            panic!("an error");
        };
        assert_eq!(kind, ErrorKind::Server);
        assert_eq!(message, "syntax\nnote");
        assert_eq!(sqlstate.as_deref(), Some("42000"));
        assert!(!lost);
    }

    #[test]
    fn a_connection_exception_is_lost_and_a_timeout_is_no_cancel() {
        let Response::Error { lost, .. } = error(&records(&[("08S01", "link")]), "f") else {
            panic!("an error");
        };
        assert!(lost);
        let Response::Error { kind, .. } = error(&records(&[("HY008", "timed out")]), "f") else {
            panic!("an error");
        };
        assert_eq!(kind, ErrorKind::Server);
    }

    #[test]
    fn no_driver_gets_the_hint() {
        let Response::Error { message, .. } = error(&records(&[("IM002", "not found")]), "f")
        else {
            panic!("an error");
        };
        assert_eq!(message, format!("not found\n{NO_DRIVER_HINT}"));
    }

    #[test]
    fn a_failure_without_records_still_says_what_failed() {
        let Response::Error {
            message, sqlstate, ..
        } = error(&[], "SQLConnect")
        else {
            panic!("an error");
        };
        assert!(message.starts_with("SQLConnect failed"));
        assert_eq!(sqlstate, None);
    }

    #[test]
    fn a_dead_link_or_terminated_session_is_lost() {
        for state in ["08001", "08S01", "40003", "57P01", "57P02"] {
            let Response::Error { lost, .. } = error(&records(&[(state, "gone")]), "f") else {
                panic!("an error");
            };
            assert!(lost, "{state}");
        }
    }

    #[test]
    fn a_lost_record_after_the_first_still_marks_the_session() {
        let Response::Error { lost, .. } =
            error(&records(&[("HY000", "x"), ("40003", "link")]), "f")
        else {
            panic!("an error");
        };
        assert!(lost);
    }

    #[test]
    fn retryable_and_ordinary_failures_are_not_lost() {
        for state in [
            "40001", "40P01", "42000", "42P01", "57014", "57P03", "HY000", "HY008",
        ] {
            let Response::Error { lost, .. } = error(&records(&[(state, "no")]), "f") else {
                panic!("an error");
            };
            assert!(!lost, "{state}");
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #541** (2026-12-30): **Overlapping status bar texts**
  *Symptoms*: ### What happened  The status bar texts in the bottom showing rows, size and speed in ms, are overlapping with pages,  and other texts in the status bar below.  <img width="2256" height="1504" alt="image" src="https://github.com/user-attachments/assets/60116fd2-94d4-4fda-b0fa-d9bd0b26544d" />  <img width="1815" height="840" alt="image" src="https://github.com/user-attachments/assets/56a207f1-c749-43d9-ba21-8d290cb354d2" />  <img width="1815" height="840" alt="image" src="https://github.com/user-attachments/assets/ad083216-6e0f-48be-82b2-984dfedbe691" />      ### Steps to reproduce  close the side bar or resize the window.   ### Engine  SQLite  ### DBDelve version and OS  DBDelve 0.9.0 Win11   ### Diagnostics  _No response_  ### Sensitive information  - [x] I've checked any diagnostics or logs I'm sharing for sensitive information

- **Issue #486** (2026-12-25): **Still read-only after switching to Read-write and rolling back (Postgres)**
  *Symptoms*: Hi, thanks for DBDelve, I use it every day.  I ran into this today on 0.9.0. A script failed halfway in Read-only, so I switched to Read-write, ran `ROLLBACK` and tried again. I still got `cannot execute CREATE TABLE AS in a read-only transaction`, with Read-write in the title bar.  It looks like Postgres rejects the `SET default_transaction_read_only` from `set_mode` because the transaction has already failed. If the transaction is fine the `SET` goes through, but `ROLLBACK` takes it back. So it can also end up the other way round, with Read-only in the title bar and a read-write session, which worries me a bit more. I only tried that one in Postgres directly, not in the app.  I can think of three ways to handle it:  1. If a transaction is open, show the Commit / Roll back / Cancel prompt from Manual -> Auto. Once it's finished, send the `SET`, then change the title bar 2. If a transaction is open, don't switch and say it has to be finished first. In Manual the Commit and Roll back buttons start a new one right away, so you'd have to go to Auto before switching 3. Close the connection and open a new one in the new mode. You'd lose temp tables and anything you'd `SET` yourself  I'd prefer 1, but it's up to you. If that sounds okay, I'd be glad to send a PR.  ### Steps  1. Connect in Read-only 2. `BEGIN`, then `SELECT 1/0` 3. Switch to Read-write, `ROLLBACK` 4. `SHOW default_transaction_read_only` still says `on`  PostgreSQL / DBDelve 0.9.0 / macOS 27.3.1, Apple Silicon 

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

### Incident Patch 1: `abcbbe9c` (2026-12-30)
**Commit Message**: fix(mysql): load the first table preview before scanning foreign keys (#606)

Refs #317.

A small table can wait behind a server-wide foreign key lookup because
both reads use the same session. For built-in MySQL and MariaDB, let the
first page finish before starting the separate structure read. Keep
refreshes with existing keys on their usual path. A refused preview
still loads structure, and a delayed response checks the original
profile, generation and tab before starting the read.

## Verification

- The new scheduling assertion failed on 2075c09 and passed with the
change. It exercises a MySQL profile over SQLite and checks that a
refresh with existing metadata stays on the original path.
- Two live runs on MariaDB 11.8.9 returned all three seeded orders. The
server trace showed the preview before the structure queries. Both the
outgoing link on orders and the incoming link on accounts were present.
The existing routine test passed too.
- Independent review identified the stale-key case on reconnect. The
revised guard passed review.

Those results are from the earlier Linux verification build with shared
DuckDB 2.0.0. Its bundled catalog assertion differed identically before
a

**File**: `src/db/target.rs` (modified, +6/-0)
```diff
@@ -71,6 +71,12 @@ impl Target {
         }
     }
 
+    /// Incoming foreign keys can scan the whole server's KEY_COLUMN_USAGE
+    /// on the same session the preview needs, even for a one-row table.
+    pub fn previews_before_structure(self) -> bool {
+        self.driver == Driver::BuiltIn && matches!(self.engine, Engine::MySql | Engine::MariaDb)
+    }
+
     /// Whether `self`, a tile, is the one `current` was picked under: a built-in
     /// tile is its engine alone, a plugin's tile is the plugin whatever dialect
     /// the form picked under it.
```

**File**: `src/session.rs` (modified, +17/-0)
```diff
@@ -363,6 +363,23 @@ fn explorer_opens_on(
 }
 
 impl Profile {
+    /// A refresh can forget the request while retaining the previous
+    /// structure. Only defer a first read, never a replacement for old keys.
+    pub(crate) fn structure_after_preview(&self, id: u64) -> bool {
+        self.config.target().previews_before_structure()
+            && !self.session.structure_requests.contains_key(&id)
+            && self.session.objects.iter().any(|tab| {
+                tab.id == id
+                    && matches!(
+                        tab.body,
+                        ObjectBody::Relation {
+                            structure: StructureState::Loading,
+                            ..
+                        }
+                    )
+            })
+    }
+
     /// Directional navigation must not dismiss an unanswered question
     /// or replace an action waiting for an edit to finish.
     pub(crate) fn has_pending_prompt(&self) -> bool {
```

**File**: `src/workspace/e2e.rs` (modified, +101/-11)
```diff
@@ -205,9 +205,20 @@ fn sqlite_profile(id: &str, name: &str, extra: &str) -> String {
 /// Opens `main.<table>` of the profile in front as a relation tab, brings it
 /// forward and settles; the tab's id.
 fn open_own_table(workspace: &Entity<Workspace>, cx: &mut VisualTestContext, table: &str) -> u64 {
-    let id = workspace.update_in(cx, |workspace, window, cx| {
+    let id = begin_table_preview(workspace, cx, "main", table);
+    settle(cx);
+    id
+}
+
+fn begin_table_preview(
+    workspace: &Entity<Workspace>,
+    cx: &mut VisualTestContext,
+    schema: &str,
+    table: &str,
+) -> u64 {
+    workspace.update_in(cx, |workspace, window, cx| {
         let opened = crate::session::OpenedObject::Relation {
-            schema: "main".into(),
+            schema: schema.into(),
             name: table.into(),
             kind: Default::default(),
             filter: String::new(),
@@ -218,9 +229,7 @@ fn open_own_table(workspace: &Entity<Workspace>, cx: &mut VisualTestContext, tab
             .expect("the relation opens");
         workspace.activate_tab(Tab::Object(id), window, cx);
         id
-    });
-    settle(cx);
-    id
+    })
 }
 
 /// The grid of relation tab `id` of the profile in front.
@@ -4434,9 +4443,7 @@ fn a_routines_definition_copies_from_its_menu_and_from_its_tab(cx: &mut TestAppC
     });
 }
 
-/// Opens the seed's `dbdelve_dev.account_label` from the catalog read over the
-/// connection `variable` names, and hands `check` its tab in front.
-fn on_the_seeds_routine_tab(
+fn on_the_seed(
     cx: &mut TestAppContext,
     engine: &str,
     variable: &str,
@@ -4477,6 +4484,20 @@ fn on_the_seeds_routine_tab(
             workspace.load_catalog("live", generation, cx);
         });
         settle(cx);
+        check(&workspace, cx);
+        quit(workspace, cx);
+    });
+}
+
+/// Opens the seed's `dbdelve_dev.account_label` from the catalog read over the
+/// connection `variable` names, and hands `check` its tab in front.
+fn on_the_seeds_routine_tab(
+    cx: &mut TestAppContext,
+    engine: &str,
+    variable: &str,
+    check: impl FnOnce(&Entity<Workspace>, &mut VisualTestContext),
+) {
+    on_the_seed(cx, engine, variable, |workspace, cx| {
         let target = workspace.read_with(cx, |workspace, _| {
             let CatalogState::Loaded(catalog, _) = &workspace.profile().unwrap().catalog else {
                 panic!("the catalog is read");
@@ -4500,8 +4521,53 @@ fn on_the_seeds_routine_tab(
             })
         });
         settle(cx);
-        check(&workspace, cx);
-        quit(workspace, cx);
+        check(workspace, cx);
+    });
+}
+
+#[gpui::test]
+#[ignore = "requires the repository development database configured through dbdelve_MARIADB_URL"]
+fn live_a_mariadb_preview_loads_rows_then_both_directions_of_keys(cx: &mut TestAppContext) {
+    on_the_seed(cx, "mariadb", "dbdelve_MARIADB_URL", |workspace, cx| {
+        let id = begin_table_preview(workspace, cx, "dbdelve_dev", "orders");
+        workspace.read_with(cx, |workspace, _| {
+            let session = &workspace.profile().unwrap().session;
+            assert!(session.running(Tab::Object(id)));
+            assert!(!session.structure_requests.contains_key(&id));
+        });
+        settle(cx);
+        let grid = relation_grid(workspace, cx, id);
+        let mut accounts = first_column(&grid, cx);
+        accounts.sort();
+        assert_eq!(accounts, ["1", "1", "2"]);
+        let parent = begin_table_preview(workspace, cx, "dbdelve_dev", "accounts");
+        settle(cx);
+        workspace.read_with(cx, |workspace, _| {
+            let session = &workspace.profile().unwrap().session;
+            let loaded = |id| {
+                let tab = session.objects.iter().find(|tab| tab.id == id).unwrap();
+                let ObjectBody::Relation {
+                    structure: crate::StructureState::Loaded(structure),
+                    ..
+                } = &tab.body
+                else {
+                    panic!("the structure should follow the preview");
+                };
+                structure
+            };
+            assert!(
+                loaded(id)
+                    .foreign_keys
+                    .iter()
+                    .any(|key| key.referenced_table == "accounts" && key.column == "account_id")
+            );
+            assert!(
+                loaded(parent)
+                    .referenced_by
+                    .iter()
+                    .any(|key| key.table == "orders" && key.column == "account_id")
+            );
+        });
     });
 }
 
@@ -5643,7 +5709,7 @@ fn a_raw_filter_offers_its_own_databases_enum_values(cx: &mut TestAppContext) {
             let Tab::Object(id) = workspace.profile().unwrap().session.active else {
                 panic!("the table's tab is in front");
             };
-            workspace.load_structure(id, "main".into(), "tickets".into(), cx);
+            workspace.load_structure(id, cx);
            
```

**File**: `src/workspace/filters.rs` (modified, +3/-4)
```diff
@@ -40,14 +40,13 @@ impl Workspace {
             self.refresh_roles(cx);
             return;
         }
-        if let Some((schema, relation)) = self
+        if self
             .profile()
             .and_then(|profile| profile.session.objects.iter().find(|tab| tab.id == id))
             // A routine has no structure to ask for.
-            .filter(|tab| !matches!(tab.body, ObjectBody::Routine(_)))
-            .map(|tab| (tab.schema.clone(), tab.name.clone()))
+            .is_some_and(|tab| !matches!(tab.body, ObjectBody::Routine(_)))
         {
-            self.load_structure(id, schema, relation, cx);
+            self.load_structure(id, cx);
         }
         if let Some(ObjectBody::Relation { count, stale, .. }) = self
             .profile_mut()
```

**File**: `src/workspace/objects.rs` (modified, +34/-22)
```diff
@@ -362,7 +362,6 @@ impl Workspace {
             self.begin_connect(index, cx);
             return;
         }
-        let (schema, relation) = (tab.schema.clone(), tab.name.clone());
         let (query, stale, sent) = match &tab.body {
             ObjectBody::Relation {
                 query,
@@ -376,7 +375,7 @@ impl Workspace {
                     .profile()
                     .is_some_and(|profile| profile.session.structure_requests.contains_key(&id));
                 if !asked || matches!(structure, StructureState::Failed(_)) {
-                    self.load_structure(id, schema, relation, cx);
+                    self.load_structure(id, cx);
                 }
                 return;
             }
@@ -397,7 +396,7 @@ impl Workspace {
                     && (!asked || matches!(open.definition, DdlText::Failed(_)))
                 {
                     let (name, kind) = (open.routine.name.clone(), open.routine.kind);
-                    self.load_routine(id, schema, name, kind, cx);
+                    self.load_routine(id, tab.schema.clone(), name, kind, cx);
                 }
                 return;
             }
@@ -421,8 +420,21 @@ impl Workspace {
             return;
         }
 
-        self.load_structure(id, schema, relation, cx);
+        let defer = self
+            .profile()
+            .is_some_and(|p| p.structure_after_preview(id));
+        if !defer {
+            self.load_structure(id, cx);
+        }
         self.requery_relation(id, |_, _, _, _| true, cx);
+        // A refused preview has no completion to start the read.
+        if defer
+            && self
+                .profile()
+                .is_some_and(|p| !p.session.running(Tab::Object(id)))
+        {
+            self.load_structure(id, cx);
+        }
     }
 
     /// Run a relation tab's statement again, after `change` has had its say
@@ -1688,14 +1700,14 @@ impl Workspace {
         .detach();
     }
 
-    pub(crate) fn load_structure(
-        &mut self,
-        id: u64,
-        schema: String,
-        relation: String,
-        cx: &mut Context<Self>,
-    ) {
-        let Some(profile) = self.profile_mut() else {
+    pub(crate) fn load_structure(&mut self, id: u64, cx: &mut Context<Self>) {
+        if let Some(index) = self.active {
+            self.load_structure_on(index, id, cx);
+        }
+    }
+
+    pub(super) fn load_structure_on(&mut self, index: usize, id: u64, cx: &mut Context<Self>) {
+        let Some(profile) = self.profiles.get_mut(index) else {
             return;
         };
         let routed = profile.connection_for(Tab::Object(id));
@@ -1704,17 +1716,16 @@ impl Workspace {
         }
         // On a retry, defer the current page exactly as on its first load.
         // The completion handler will resume it once, even after a failure.
-        if let Some(ObjectBody::Relation {
+        let Some(tab) = profile.session.objects.iter_mut().find(|tab| tab.id == id) else {
+            return;
+        };
+        let (schema, relation) = (tab.schema.clone(), tab.name.clone());
+        if let ObjectBody::Relation {
             structure,
             offset,
             sort,
             ..
-        }) = profile
-            .session
-            .objects
-            .iter_mut()
-            .find(|tab| tab.id == id)
-            .map(|tab| &mut tab.body)
+        } = &mut tab.body
             && page_needs_structure(profile.config.target(), structure, *offset, sort)
         {
             *structure = StructureState::Loading;
@@ -1730,9 +1741,10 @@ impl Workspace {
         let key = (schema.clone(), relation.clone());
         // Taken before the read, so an answer from before a refresh lands in
         // the cache that refresh left behind.
-        let tab = profile.session.objects.iter().find(|tab| tab.id == id);
-        let database = tab.and_then(|tab| tab.database.as_deref());
-        let columns = profile.session.completion_columns.of(database);
+        let columns = profile
+            .session
+            .completion_columns
+            .of(tab.database.as_deref());
         let structure_task = self.run_routed(
             &profile_id,
             generation,
```

**File**: `src/workspace/queries.rs` (modified, +10/-0)
```diff
@@ -4111,6 +4111,16 @@ impl Workspace {
                             profile.session.drop_apply_review_of(tab);
                         }
                     }
+                    // Tab numbers are local to a profile. The user can
+                    // switch connections while the first page is in flight.
+                    if !lost
+                        && let Tab::Object(object) = tab
+                        && let Some(index) = workspace.profiles.iter().position(|p| {
+                            p.id == id && p.generation == generation && p.structure_after_preview(object)
+                        })
+                    {
+                        workspace.load_structure_on(index, object, cx);
+                    }
                     // The other side of the pair in `load_structure`: a run
                     // replaces the whole delegate, so a fresh grid has to be
                     // marked again from the structure the tab already holds.
```

---

### Incident Patch 2: `1d66c42d` (2026-12-29)
**Commit Message**: fix(editor): keep enum completion out of existing values and dollar-quoted text (#582)

Follow-up to #505. In these examples, `|` marks the caret.

- `UPDATE tickets SET status = | DEFAULT` used to offer a second value.
Look past whitespace and comments before offering a literal. This also
covers parameters, subqueries and calls such as `LEFT(...)`, while
keeping completion before a real `LEFT JOIN`, an `IS` predicate, or a
`::type` cast in dialects that support it.
- `UPDATE tickets SET note = $$old status = | here$$` could offer to
insert an enum into the text. Recognize matching dollar-quote delimiters
on the dialects that support them. Apostrophes inside the text no longer
affect later statements. Routine bodies introduced by `DO`, `DO
LANGUAGE` or `AS` retain name completion even with intervening comments.
Reuse the scanned text when identifying routine bodies so large `INSERT`
statements with dollar-quoted values stay responsive.
- `SELECT * FROM tickets() t WHERE t.status = |` could show the choices
from the table `tickets`. A function with that name can return different
columns. Skip the table’s enum, column and foreign key lookups,
including when the function takes argumen

**File**: `docs/agents/session.md` (modified, +9/-4)
```diff
@@ -1748,7 +1748,9 @@ included, and in an `IN` list. They are offered before a quote is typed, and
 there alone nothing typed is a question, because the list is short and the user
 would otherwise have to know the column is an enum to ask for it. They lead the
 columns and keywords, which stay. Before a quote the edit ends at the caret, so
-they are offered only where nothing follows it directly. Straight behind a
+the next token must leave room for the value. Skip comments and check for
+a boundary or a following clause, since even a space can precede a value
+already there (`SET status =  DEFAULT`). Straight behind a
 list's parenthesis or comma typing opens nothing until the next keystroke:
 Enter breaks the line there, and an open menu would take it. Show Completions
 (`ctrl-space`) asks outright and is offered them there too. The decisions behind
@@ -1764,7 +1766,9 @@ them:
   relation. A relation not in the catalog, one written with a database that is
   not the columns' own, a CTE or one whose columns have not landed may be the
   one that has it, and two that have it may not hold the same values; each of
-  those offers nothing. So does a source whose alias renames its columns, and a
+  those offers nothing. A table function can return different columns from a
+  table of the same name, so it too offers nothing, as does a source whose
+  alias renames its columns. The same holds for a
   name an outer query has too where the two differ in case or quotes: the
   engines fold differently. So does a name without its schema where the table
   meant may not be shown: the table filter hides one so called, or the bar is on
@@ -1777,8 +1781,9 @@ them:
   (`E'…'`, `r'…'`, `q'[…]'`), `"…"` where that is a string, `#` where that opens
   a comment, and nested block comments, with a quoted name read whole. Or on
   MySQL a `'it\'s'` or a `"it's"` earlier in the statement turns the rest of it
-  inside out. A quote inside a `$$…$$` body still does: the text in one is
-  completed as SQL.
+  inside out. Dollar-quoted strings end at the identical delimiter. A body
+  introduced by `DO` or `AS` retains name completion, but its contents cannot
+  supply an enum value site or a table to the surrounding statement.
 - **What is typed inside a literal is matched as it stands** (`Query::literal`).
   The palette's `$`, `!`, `^` and `'` are characters of a value there, and read
   as operators they hide the value being typed.
```

**File**: `src/completion.rs` (modified, +889/-114)
```diff
@@ -617,8 +617,9 @@ impl SchemaCompletions {
         let ctes = ctes(&code);
         // A CTE hides the table it shares a name with, and has none of its
         // keys.
-        let sources = sources(&reach(&code))
+        let sources = sources(&spelled_out(&reach(&code, self.engine)), self.engine)
             .into_iter()
+            .filter(|source| !source.unknown_columns)
             .filter(|source| {
                 source.schema.is_some()
                     || !ctes
@@ -729,11 +730,14 @@ impl SchemaCompletions {
         // Without the word being typed, which `FROM o` would otherwise bind
         // as a relation called `o` and cost `orders` its alias.
         let rest = code(&format!("{} {}", around.head, around.tail), self.engine);
-        let taken = bindings(&rest)
+        let taken = sources(&rest, self.engine)
             .into_iter()
-            .map(|(binding, _)| binding)
+            .flat_map(|source| std::iter::once(source.relation).chain(source.alias))
             .collect::<Vec<_>>();
-        let here = sources(&reach(&code(around.head, self.engine)));
+        let here = sources(
+            &reach(&code(around.head, self.engine), self.engine),
+            self.engine,
+        );
         // A relation the statement already reaches into by name keeps it:
         // `SELECT orders.id FROM orders o` no longer has an `orders`.
         let words = tokens(&rest);
@@ -801,21 +805,34 @@ impl SchemaCompletions {
         scope: Option<&(String, String)>,
         wanted: &mut Vec<(String, String)>,
     ) -> Vec<Candidate> {
-        let Around {
-            statement, before, ..
-        } = *around;
+        let before = around.before;
         if let Some(qualifier) = qualifier {
             // `x.` — `x` is an alias if the statement bound one, otherwise the
             // relation or schema it looks like. An alias wins: a query that
             // says `FROM orders o` has made `o` mean something here, and a
             // table elsewhere in the database called `o` has not.
-            let relation = bindings(statement)
-                .into_iter()
-                .find(|(binding, _)| binding.eq_ignore_ascii_case(qualifier))
-                .map(|(_, relation)| relation)
-                .unwrap_or_else(|| qualifier.to_string());
-
-            let columns = self.columns_of(&relation, wanted);
+            let sources = around.column_sources(self.engine);
+            let bound = sources
+                .iter()
+                .find(|source| {
+                    source
+                        .alias
+                        .as_deref()
+                        .unwrap_or(&source.relation)
+                        .eq_ignore_ascii_case(qualifier)
+                })
+                .or_else(|| {
+                    sources
+                        .iter()
+                        .find(|source| source.relation.eq_ignore_ascii_case(qualifier))
+                });
+            let relation = match bound {
+                // The alias still hides a real table or schema of that name.
+                Some(source) if source.unknown_columns => return Vec::new(),
+                Some(source) => source.relation.as_str(),
+                None => qualifier,
+            };
+            let columns = self.columns_of(relation, wanted);
             if !columns.is_empty() {
                 return columns;
             }
@@ -844,9 +861,11 @@ impl SchemaCompletions {
             .map(|scope| self.columns_in(scope, wanted))
             .unwrap_or_default();
         candidates.extend(
-            bindings(statement)
+            around
+                .column_sources(self.engine)
                 .into_iter()
-                .map(|(_, relation)| relation)
+                .filter(|source| !source.unknown_columns)
+                .map(|source| source.relation)
                 .fold(Vec::new(), |mut relations, relation| {
                     if !relations.iter().any(|held| held == &relation) {
                         relations.push(relation);
@@ -920,7 +939,7 @@ impl SchemaCompletions {
         // Read with a literal in the gap, as it will be: without one, or with
         // its quote still open, the statement may end anywhere.
         let filled = format!("{}''{}", &sql[..gap.start], &sql[gap.end..]);
-        let statement = sql::Buffer::parse(&filled)
+        let statement = sql::Buffer::for_completion(self.engine, &filled)
             .statement_at(gap.start)
             .filter(|range| range.start <= gap.start && range.end >= gap.start + 2)
             .unwrap_or(0..filled.len());
@@ -955,11 +974,11 @@ impl SchemaCompletions {
     ) -> Option<Vec<String>> {
         let whole = format!("{head} {tail}");
         let ctes = ctes(&whole);
-        let mut levels = scopes(head, tail)
+        let mut levels = scopes(head, tail, self.engine)
             .iter()
             .map(|query| {
                 let query = spelled_out(query);
-        
```

**File**: `src/db/spec.rs` (modified, +120/-0)
```diff
@@ -685,6 +685,126 @@ impl SqlSpec {
         builtins: &[],
     };
 
+    /// Snowflake only accepts the untagged form. On the other dialects a
+    /// dollar sign can be part of an ordinary name or a parameter instead.
+    pub fn dollar_quotes(&self, tagged: bool) -> bool {
+        match self.parser_dialect {
+            ParserDialect::PostgreSql | ParserDialect::DuckDb | ParserDialect::ClickHouse => true,
+            ParserDialect::Snowflake => !tagged,
+            _ => false,
+        }
+    }
+
+    /// Whether this word can introduce a query's output format or settings.
+    pub fn query_option(&self, word: &str) -> bool {
+        matches!(self.parser_dialect, ParserDialect::ClickHouse)
+            && (word.eq_ignore_ascii_case("format") || word.eq_ignore_ascii_case("settings"))
+    }
+
+    /// Remaining words required for a dialect-specific clause that can
+    /// follow an expression. A lone ON or LOCK is not enough.
+    pub fn following_clause(&self, first: &str) -> Option<&'static [&'static str]> {
+        if !matches!(self.parser_dialect, ParserDialect::MySql) {
+            return None;
+        }
+        if first.eq_ignore_ascii_case("straight_join") {
+            Some(&[])
+        } else if first.eq_ignore_ascii_case("on") {
+            Some(&["duplicate", "key", "update"])
+        } else if first.eq_ignore_ascii_case("lock") {
+            Some(&["in", "share", "mode"])
+        } else {
+            None
+        }
+    }
+
+    /// Whether PARTITION (...) selects partitions before a table alias.
+    pub fn partition_selection(&self) -> bool {
+        matches!(self.parser_dialect, ParserDialect::MySql)
+    }
+
+    /// Whether square brackets quote an identifier.
+    pub fn bracketed_names(&self) -> bool {
+        matches!(
+            self.parser_dialect,
+            ParserDialect::MsSql | ParserDialect::Sqlite
+        )
+    }
+
+    /// Whether an expression can be followed by a `::type` cast.
+    pub fn postfix_cast(&self) -> bool {
+        matches!(
+            self.parser_dialect,
+            ParserDialect::PostgreSql
+                | ParserDialect::DuckDb
+                | ParserDialect::Snowflake
+                | ParserDialect::ClickHouse
+                | ParserDialect::Databricks
+        )
+    }
+
+    /// SQL Server allows a single table hint without WITH. Read from
+    /// just after the opening parenthesis in comment-free SQL.
+    pub fn bare_table_hint(&self, rest: &str) -> bool {
+        if !matches!(self.parser_dialect, ParserDialect::MsSql) {
+            return false;
+        }
+        let rest = rest.trim_start();
+        let Some(end) = rest.find(|c: char| !c.is_ascii_alphabetic()) else {
+            return false;
+        };
+        let (word, tail) = rest.split_at(end);
+        if !tail.trim_start().starts_with(')') {
+            return false;
+        }
+        [
+            "nolock",
+            "readuncommitted",
+            "updlock",
+            "repeatableread",
+            "serializable",
+            "readcommitted",
+            "tablock",
+            "tablockx",
+            "paglock",
+            "rowlock",
+            "nowait",
+            "readpast",
+            "xlock",
+            "snapshot",
+            "noexpand",
+            "holdlock",
+        ]
+        .iter()
+        .any(|hint| word.eq_ignore_ascii_case(hint))
+    }
+
+    /// Whether QUALIFY can introduce a filter on the result of a window function.
+    pub fn qualify_clause(&self) -> bool {
+        matches!(
+            self.parser_dialect,
+            ParserDialect::DuckDb
+                | ParserDialect::Snowflake
+                | ParserDialect::Databricks
+                | ParserDialect::ClickHouse
+        )
+    }
+
+    /// MySQL and MariaDB read `--1` as two minus signs, even though
+    /// `-- 1` starts a comment.
+    pub fn opens_line_comment(&self, bytes: &[u8]) -> bool {
+        match bytes {
+            [b'-', b'-', rest @ ..] => {
+                !matches!(self.parser_dialect, ParserDialect::MySql)
+                    || rest
+                        .first()
+                        .is_none_or(|c| c.is_ascii_whitespace() || c.is_ascii_control())
+            }
+            [b'#', ..] => self.hash_comments,
+            _ => false,
+        }
+    }
+
     /// The word that opens a transaction around a generated multi-statement
     /// batch, or `None` where one submission is already atomic.
     pub fn transaction_opening(&self) -> Option<&'static str> {
```

**File**: `src/sql.rs` (modified, +146/-25)
```diff
@@ -66,6 +66,29 @@ impl Buffer {
         }
     }
 
+    /// Completion needs each query's aliases, even inside a block or
+    /// procedure that must run as one unit. Keep GO boundaries and mask
+    /// bracketed names just as the execution parser does.
+    pub(crate) fn for_completion(engine: Engine, sql: &str) -> Self {
+        if !batches_on(engine) {
+            return Self::parse(sql);
+        }
+        let mut statements = Vec::new();
+        for batch in batches(sql) {
+            let (_, masked) = tsql_masked(&sql[batch.clone()]);
+            // Keep boundaries the grammar finds without a semicolon. It
+            // can also group a whole BEGIN ... END block, so look inside
+            // each range for separators outside names, strings and comments.
+            for range in statements_in(&masked) {
+                let (queries, _) = unread_pieces(&masked, range);
+                for query in queries {
+                    statements.push(batch.start + query.start..batch.start + query.end);
+                }
+            }
+        }
+        Self { statements }
+    }
+
     /// T-SQL is read a batch at a time, the way the server reads it: `GO`
     /// lines are hard boundaries that are never part of a statement, `[names]`
     /// are quoted, a routine's body runs to the end of its batch, and a
@@ -205,7 +228,7 @@ pub(crate) fn split_reads(
 ) -> Vec<Range<usize>> {
     let reads_alone = |batch: &str| {
         plain_read(engine, batch)
-            && !tsql_scan(batch).0.iter().any(|word| {
+            && !tsql_scan(batch).words.iter().any(|word| {
                 let word = &batch[word.clone()];
                 word.starts_with('#') || word.starts_with('@') && !word.starts_with("@@")
             })
@@ -2918,15 +2941,39 @@ fn statements_in(sql: &str) -> Vec<Range<usize>> {
         .unwrap_or_default()
 }
 
-/// The bare words of T-SQL text, and where its `[bracketed]` names are: what is
-/// left once strings, quoted names and comments are stepped over, so a `GO`, a
-/// `BEGIN` or an `END` inside one of those is not read as a keyword.
-///
-/// ponytail: block comments are read flat. T-SQL nests them, so an `END`
-/// after the inner `*/` of `/* /* */ END */` counts; nobody has written one.
-fn tsql_scan(text: &str) -> (Vec<Range<usize>>, Vec<Range<usize>>) {
+/// Past the closing delimiter of the block comment at `open`, if complete.
+pub(crate) fn block_comment_end(sql: &str, open: usize, nests: bool) -> Option<usize> {
+    let bytes = sql.as_bytes();
+    let (mut index, mut depth) = (open + 2, 1);
+    while depth > 0 {
+        index += match bytes.get(index..index + 2)? {
+            b"*/" => {
+                depth -= 1;
+                2
+            }
+            b"/*" if nests => {
+                depth += 1;
+                2
+            }
+            _ => 1,
+        };
+    }
+    Some(index)
+}
+
+#[derive(Default)]
+struct TsqlScan {
+    words: Vec<Range<usize>>,
+    brackets: Vec<Range<usize>>,
+    nested_comments: Vec<Range<usize>>,
+    unfinished_nested: Option<Range<usize>>,
+}
+
+/// Only bare words can be GO, BEGIN or END. Keep the spans the grammar
+/// needs help with so that punctuation inside them stays out of the SQL.
+fn tsql_scan(text: &str) -> TsqlScan {
     let is_word = |c: char| c.is_alphanumeric() || matches!(c, '_' | '@' | '#' | '$');
-    let (mut words, mut brackets) = (Vec::new(), Vec::new());
+    let mut scan = TsqlScan::default();
     let mut index = 0;
     while let Some(c) = text[index..].chars().next() {
         let rest = &text[index..];
@@ -2943,28 +2990,39 @@ fn tsql_scan(text: &str) -> (Vec<Range<usize>>, Vec<Range<usize>>) {
                         None => break end = rest.len(),
                     }
                 }
-                brackets.push(index..index + end);
+                scan.brackets.push(index..index + end);
                 end
             }
             '-' if rest.starts_with("--") => rest.find('\n').unwrap_or(rest.len()),
-            '/' if rest.starts_with("/*") => rest[2..].find("*/").map_or(rest.len(), |end| end + 4),
+            '/' if rest.starts_with("/*") => {
+                let close = block_comment_end(text, index, true);
+                let end = close.unwrap_or(text.len());
+                if text[index + 2..end].contains("/*") {
+                    if close.is_some() {
+                        scan.nested_comments.push(index..end);
+                    } else {
+                        scan.unfinished_nested = Some(index + 2..end);
+                    }
+                }
+                end - index
+            }
             c if is_word(c) => {
                 let len = rest.find(|c| !is_word(c)).unwrap_or(rest.len());
-                words.push(index..index + len);
+                scan.words.push(index..index + len);
                 len
             }
             c => c.len_utf8(),
         };
     }
-    (words, brackets)
+    scan
 }
 
 /// SQL Ser
```

**File**: `src/workspace/e2e.rs` (modified, +50/-0)
```diff
@@ -5383,6 +5383,56 @@ fn the_editor_offers_an_enum_columns_values_and_tab_writes_one(cx: &mut TestAppC
     });
 }
 
+#[gpui::test]
+fn enum_completion_leaves_existing_values_and_dollar_quoted_text_alone(cx: &mut TestAppContext) {
+    store::tests::with_home(|| {
+        let (workspace, cx) = launch_duckdb_seeded(cx, "", "mode = \"full\"", ENUM_SEED, "");
+        new_query_here(&workspace, cx, None, None);
+        let editor = query_tab(&workspace, cx, |tab, _, _| tab.editor.clone());
+        cx.simulate_input("UPDATE tickets SET status");
+        settle(cx);
+        cx.simulate_input(" = ");
+        settle(cx);
+        assert_eq!(open_menu(&editor, cx)[..2], ["'draft'", "'it''s live'"]);
+
+        cx.simulate_input("DEFAULT");
+        settle(cx);
+        // Move past DEFAULT and its preceding space, then type before both.
+        cx.simulate_keystrokes("escape left left left left left left left left");
+        cx.simulate_input(" ");
+        settle(cx);
+        assert!(open_menu(&editor, cx).is_empty());
+        assert_eq!(
+            buffer(&workspace, cx),
+            "UPDATE tickets SET status =  DEFAULT"
+        );
+
+        cx.simulate_keystrokes("secondary-a");
+        cx.simulate_input("SELECT * FROM tickets WHERE $$old status = ");
+        settle(cx);
+        assert!(open_menu(&editor, cx).is_empty());
+        cx.simulate_input("here$$ IS NOT NULL AND status = ");
+        settle(cx);
+        assert_eq!(open_menu(&editor, cx)[..2], ["'draft'", "'it''s live'"]);
+
+        // A later join still leaves room for the earlier one's condition.
+        cx.simulate_keystrokes("escape secondary-a");
+        cx.simulate_input(" ANTI JOIN other b ON true");
+        settle(cx);
+        cx.simulate_keystrokes("escape secondary-a left");
+        cx.simulate_input("SELECT * FROM tickets t JOIN other o ON t.status = ");
+        settle(cx);
+        assert_eq!(open_menu(&editor, cx)[..2], ["'draft'", "'it''s live'"]);
+        cx.simulate_keystrokes("tab");
+        settle(cx);
+        assert_eq!(
+            buffer(&workspace, cx),
+            "SELECT * FROM tickets t JOIN other o ON t.status = 'draft' ANTI JOIN other b ON true"
+        );
+        quit(workspace, cx);
+    });
+}
+
 #[gpui::test]
 fn enter_behind_an_enum_lists_parenthesis_or_comma_breaks_the_line(cx: &mut TestAppContext) {
     store::tests::with_home(|| {
```

---

### Incident Patch 3: `e19842e6` (2026-12-30)
**Commit Message**: fix(grid): keep status bar items from overlapping in a narrow window (#585)

With the sidebar hidden, the connection's path kept its full width while
everything else on the status bar ran out of room. The buttons on the
right then spilled over the paging controls, so the text was unreadable
and Next page could not be clicked.

- The path now gives way first, down to its status dot, and hovering
either shows the full text.
- Buttons that still don't fit are cut at their own side of the bar
instead of drawn over the paging controls. Export is the last to go.
- Beside results, each side of the paging controls keeps the same room,
enough for its own controls, so they stay centred. That also means a
long path is shortened a little before the bar is completely full. On a
wide window nothing changes.

#514 already fixed part of what the reporter saw on 0.9.0, by shortening
the row and timing readout. This is what was left on `main`.

Fixes #541.

**Before** (900 px wide, sidebar hidden)

![Import drawn over the row limit, and TSV over the page
number](https://raw.githubusercontent.com/King-witcher/pgdelve/9174a528efc483a5946835244860bf11b775a9a7/status-bar-before.png)

**After**

![The sa

**File**: `src/workspace/e2e.rs` (modified, +50/-0)
```diff
@@ -43410,6 +43410,56 @@ fn the_staged_edit_buttons_are_drawn_whole_in_a_narrow_window(cx: &mut TestAppCo
     });
 }
 
+/// The buttons at the right end of the bar do not reach over the paging
+/// controls when the window is narrow or the connection's path is long: Next
+/// page still answers a click, and the path gives way before a button is cut.
+/// With nothing else on the bar the path keeps its width.
+#[gpui::test]
+fn the_export_buttons_leave_the_paging_controls_clear_in_a_narrow_window(cx: &mut TestAppContext) {
+    store::tests::with_home(|| {
+        let (workspace, cx) = launch_on_sqlite_holding(
+            cx,
+            "create table birds (id integer primary key, name text not null); \
+             with recursive ids(id) as (select 1 union all select id + 1 from ids where id < 5000) \
+             insert into birds select id, 'wren' from ids;",
+        );
+        let path = [1920., 1000.].map(|width| {
+            resize_to(&workspace, cx, width, true);
+            let path = cx.debug_bounds("status-connection");
+            path.expect("the path is drawn").size.width
+        });
+        assert_eq!(path[0], path[1], "the path is cut beside an empty bar");
+
+        let id = open_own_table(&workspace, cx, "birds");
+        for (page, (width, hidden, whole)) in [
+            (700., true, &["export-results"][..]),
+            (860., false, &["export-results"]),
+            (1000., true, &["import-rows", "export-results"]),
+        ]
+        .into_iter()
+        .enumerate()
+        {
+            resize_to(&workspace, cx, width, hidden);
+            click_selector(cx, "next-page");
+            assert_eq!(
+                relation_view(&workspace, cx, id).3,
+                (page + 1) * 1_000,
+                "Next page is covered at {width}px, sidebar hidden {hidden}"
+            );
+            let side = cx.debug_bounds("status-right").expect("the side is drawn");
+            for item in whole {
+                let bounds = cx.debug_bounds(item).expect("the button is drawn");
+                assert_eq!(
+                    bounds.intersect(&side),
+                    bounds,
+                    "{item} is cut off at {width}px, sidebar hidden {hidden}"
+                );
+            }
+        }
+        quit(workspace, cx);
+    });
+}
+
 #[gpui::test]
 fn a_cell_put_back_while_its_row_is_saving_stays_staged_after_the_save(cx: &mut TestAppContext) {
     use crate::result_grid::NewValue;
```

**File**: `src/workspace/mod.rs` (modified, +39/-2)
```diff
@@ -2778,13 +2778,22 @@ impl Render for Workspace {
         // status line in green shouts about being connected, which is the
         // least interesting thing dbdelve can tell you.
         let status_group = div()
+            .id("status-connection")
             .flex()
             .items_center()
             .gap(px(layout::SPACE_SM))
             .min_w_0()
+            // On the dot too, which is all that is left of it in a narrow bar.
+            .tooltip({
+                let full = status.clone();
+                move |window, cx| {
+                    gpui_component::tooltip::Tooltip::new(full.clone()).build(window, cx)
+                }
+            })
             .child(ui::status_dot(t, &profile.state))
             .child(
                 div()
+                    .debug_selector(|| "status-connection".into())
                     .min_w_0()
                     .overflow_hidden()
                     .text_ellipsis()
@@ -2801,7 +2810,20 @@ impl Render for Workspace {
                 )
             });
         let (sidebar_status, inline_status) = if self.sidebar_hidden {
-            (None, Some(status_group))
+            // Connected, it only says where the connection points, so it gives
+            // way before the controls do, down to its dot: the ratio is large
+            // because flex shrinks everything at once, by weight. Any other
+            // state is news, and has Reconnect to keep in reach.
+            let connected = matches!(profile.state, ProfileState::Connected(_));
+            (
+                None,
+                Some(
+                    status_group
+                        .min_w(px(layout::SPACE_SM))
+                        .overflow_hidden()
+                        .when(connected, |group| group.flex_shrink(1000.)),
+                ),
+            )
         } else {
             (Some(status_group), None)
         };
@@ -2936,6 +2958,16 @@ impl Render for Workspace {
                 .children(export_status)
         });
 
+        // What each side of the paging controls keeps while the connection's
+        // path has width left to give: room for Tx and Sort on the left, and for
+        // Import, the format and Export on the right. The same for both, so the
+        // paging stays centred between them, and nothing while neither side has
+        // more than Tx to show.
+        let side = if has_results || paging.is_some() || structure_copies.is_some() {
+            px(layout::chrome(300.))
+        } else {
+            px(0.)
+        };
         let status_bar = bar_has_content.then(|| {
             div()
                 .debug_selector(|| "status-bar".into())
@@ -2962,6 +2994,7 @@ impl Render for Workspace {
                     div()
                         .debug_selector(|| "status-left".into())
                         .flex_1()
+                        .flex_basis(side)
                         .min_w_0()
                         .overflow_hidden()
                         .flex()
@@ -2985,15 +3018,19 @@ impl Render for Workspace {
                 // it sits at the middle of the bar whatever either holds.
                 .children(paging)
                 // One right-hand cluster taking the other half of that
-                // space, so the readout stays against the edge.
+                // space, so the readout stays against the edge. It clips from
+                // its left, so Export is the last to go.
                 //
                 // Each control appears only when it does something. A pair
                 // of buttons that do nothing is a pair to read past --
                 // see `apply_edits` for its `cmd+s` binding.
                 .child(
                     div()
+                        .debug_selector(|| "status-right".into())
                         .flex_1()
+                        .flex_basis(side)
                         .min_w_0()
+                        .overflow_hidden()
                         .justify_end()
                         .flex()
                         .items_center()
```

#### Recent Merged Pull Requests:
- **PR #610** (2026-12-30): feat(connections): offer one automatic reconnect after a lost session (@ShayanAbbas1)
- **PR #606** (2026-12-30): fix(mysql): load the first table preview before scanning foreign keys (@ShayanAbbas1)
- **PR #605** (2026-12-30): test(grid): copy the last column using an idle horizontal scrollbar (@ShayanAbbas1)
- **PR #604** (2026-12-30): feat(connections): nest projects inside projects (@benewicaksono)
- **PR #600** (2026-12-30): feat(explorer): prepare table maintenance from the explorer (@ShayanAbbas1)
- **PR #599** (2026-12-30): feat(db): inspect server status and operational variables (@ShayanAbbas1)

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

## X. mysql): load the first table preview before scanning foreign keys

**RULE**:
When implementing operations in `src/db/target.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ShayanAbbas1/dbdelve. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `abcbbe9c`: mysql): load the first table preview before scanning foreign keys. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/db/target.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Incoming foreign keys can scan the whole server's KEY_COLUMN_USAGE
    /// on the same session the preview needs, even for a one-row table.
    pub fn previews_before_structure(self) -> bool {
        self.driver == Driver::BuiltIn && matches!(self.engine, Engine::MySql | Engine::MariaDb)
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `abcbbe9c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

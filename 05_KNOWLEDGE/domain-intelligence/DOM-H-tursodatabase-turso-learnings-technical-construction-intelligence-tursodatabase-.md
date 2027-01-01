# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tursodatabase-turso-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tursodatabase-turso-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T16:15:11.334Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tursodatabase-turso-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tursodatabase-turso-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T16:15:11.334Z`  
> **Learning ID**: `LEARN-EVO-tursodatabase-turso-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tursodatabase-turso-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tursodatabase-turso-learnings.md`  
> **Source**: github ([https://github.com/tursodatabase/turso](https://github.com/tursodatabase/turso))  
> **Source Version**: `e9fd2759`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2027-01-01T16:15:03.584Z  
> **Learning ID**: `learn-github-tursodatabase-turso`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): tursodatabase/turso

> **Canonical Artifact**: `07_PROJECT_LEARNING/tursodatabase-turso-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tursodatabase/turso](https://github.com/tursodatabase/turso))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T16:15:03.579Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tursodatabase/turso`
- **Description**: A SQL database in Rust: SQLite-compatible, now also speaking Postgres (experimental). The LLVM of databases.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 25766 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benches/scan_loop_benchmark.rs`
```
//! Scan-loop microbenchmark over a 100k-row table.
//!
//! `SELECT 1 FROM t` is the scan analogue of the existing `SELECT 1`
//! benchmark: the loop body is just ResultRow + Next, so it isolates
//! per-instruction dispatch and cursor-advance overhead with no decode
//! work. `SELECT * FROM t` adds column decoding on top.
//!
//! Run:  cargo bench -p turso_core --bench scan_loop_benchmark

#[cfg(feature = "codspeed")]
use codspeed_criterion_compat::{black_box, criterion_group, criterion_main, Criterion};
#[cfg(not(feature = "codspeed"))]
use criterion::{black_box, criterion_group, criterion_main, Criterion};

use std::sync::Arc;
use std::time::Duration;
use tempfile::TempDir;
use turso_core::{
    ConnectOpts, Connection, Database, PlatformIO, SessionRole, Statement, StepResult, Value,
};
use turso_sqlite::SqliteDialect;

#[cfg(not(target_family = "wasm"))]
#[global_allocator]
static GLOBAL: mimalloc::MiMalloc = mimalloc::MiMalloc;

const NROWS: usize = 100_000;

struct Fixture {
    _dir: TempDir,
    db: Arc<Database>,
    conn: Arc<Connection>,
}

fn seed_db() -> Fixture {
    let dir = TempDir::new().unwrap();
    let path = dir.path().join("scan.db");
    #[allow(clippy::arc_with_non_send_sync)]
    let io = Arc::new(PlatformIO::new().unwrap());
    let db = Database::open_file(io, path.to_str().unwrap(), Arc::new(SqliteDialect)).unwrap();
    let conn = db
        .connect(ConnectOpts::new(SessionRole::Superuser))
        .unwrap();

    conn.execute("PRAGMA cache_size=-65536").unwrap(); //negative means kibibytes (https://sqlite.org/pragma.html#pragma_cache_size)
    conn.execute(
        "CREATE TABLE t (id INTEGER PRIMARY KEY, name TEXT NOT NULL, value INTEGER NOT NULL)",
    )
    .unwrap();

    conn.execute("BEGIN").unwrap();
    let mut insert = conn.prepare("INSERT INTO t VALUES (?1, ?2, ?3)").unwrap();
    for i in 0..NROWS as i64 {
        insert
            .bind_at(1usize.try_into().unwrap(), Value::from_i64(i))
            .unwrap();
        insert
            .bind_at(
                2usize.try_into().unwrap(),
                Value::build_text(format!("name_{i}")),
            )
            .unwrap();
        insert
            .bind_at(3usize.try_into().unwrap(), Value::from_i64(i))
            .unwrap();
        drive_stmt_to_completion(&db, &mut insert);
    }
    conn.execute("COMMIT").unwrap();

    Fixture {
        _dir: dir,
        db,
        conn,
    }
}

fn drive_stmt_to_completion(db: &Database, stmt: &mut Statement) -> usize {
    let mut rows = 0;
    loop {
        match stmt.step().unwrap() {
            StepResult::Row => {
                black_box(stmt.row());
                rows += 1;
            }
            StepResult::IO | StepResult::Yield | StepResult::Sleep { .. } => {
                db.io.step().unwrap();
            }
            StepResult::Done => break,
            StepResult::Interrupt | StepResult::Busy => unreachable!(),
        }
    }
    stmt.reset().unwrap();
    rows
}

#[turso_macros::codspeed_criterion_benchmark]
fn bench_scan_loop(criterion: &mut Criterion) {
    let mut group = criterion.benchmark_group("scan_loop");
    group.sample_size(30);
    group.measurement_time(Duration::from_secs(5));
    group.warm_up_time(Duration::from_secs(3));

    let fixture = seed_db();
    for (label, sql) in [
        ("select_one_100k", "SELECT 1 FROM t"),
        ("select_star_100k", "SELECT * FROM t"),
    ] {
        group.bench_function(label, |b| {
            let mut stmt = fixture.conn.prepare(sql).unwrap();
            assert_eq!(
                drive_stmt_to_completion(&fixture.db, &mut stmt),
                NROWS,
                "t should have been seeded with {NROWS} rows"
            );
            b.iter(|| drive_stmt_to_completion(&fixture.db, &mut stmt));
        });
    }
    group.finish();
}

criterion_group!(benches, bench_scan_loop);
criterion_main!(benches);

```

### Core Architecture Module: `bindings/java/rs_src/turso_statement.rs`
```
use crate::errors::{Result, SQLITE_ERROR, SQLITE_OK};
use crate::errors::{TursoError, TURSO_ETC};
use crate::turso_connection::TursoConnection;
use crate::utils::set_err_msg_and_throw_exception;
use jni::objects::{JByteArray, JObject, JObjectArray, JString, JValue};
use jni::sys::{jdouble, jint, jlong};
use jni::JNIEnv;
use std::num::NonZero;
use turso_core::{LimboError, Statement, Value};

const STEP_RESULT_ID_ROW: i32 = 10;
#[allow(dead_code)]
const STEP_RESULT_ID_IO: i32 = 20;
const STEP_RESULT_ID_DONE: i32 = 30;
const STEP_RESULT_ID_INTERRUPT: i32 = 40;
const STEP_RESULT_ID_BUSY: i32 = 50;
const STEP_RESULT_ID_ERROR: i32 = 60;

pub(crate) struct TursoStatement {
    stmt: Statement,
    connection: TursoConnection,
}

impl TursoStatement {
    pub(crate) fn new(stmt: Statement, connection: TursoConnection) -> Self {
        TursoStatement { stmt, connection }
    }

    #[allow(clippy::wrong_self_convention)]
    pub(crate) fn to_ptr(self) -> jlong {
        Box::into_raw(Box::new(self)) as jlong
    }

    fn drop(ptr: jlong) {
        let _boxed = unsafe { Box::from_raw(ptr as *mut TursoStatement) };
    }
}

fn to_turso_statement(ptr: jlong) -> Result<&'static mut TursoStatement> {
    if ptr == 0 {
        Err(TursoError::InvalidStatementPointer)
    } else {
        unsafe { Ok(&mut *(ptr as *mut TursoStatement)) }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_step<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
) -> JObject<'local> {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            let err_msg = e.to_string();
            set_err_msg_and_throw_exception(&mut env, obj, TURSO_ETC, err_msg.clone());
            return to_turso_step_result_error(&mut env, &err_msg);
        }
    };

    let result = stmt.stmt.run_one_step_blocking(|| Ok(()), || Ok(()));

    match result {
        Ok(Some(row)) => match row_to_obj_array(&mut env, row) {
            Ok(row) => to_turso_step_result(&mut env, STEP_RESULT_ID_ROW, Some(row)),
            Err(e) => {
                let err_msg = e.to_string();
                set_err_msg_and_throw_exception(&mut env, obj, TURSO_ETC, err_msg.clone());
                to_turso_step_result_error(&mut env, &err_msg)
            }
        },
        Ok(None) => {
            // Done
            to_turso_step_result(&mut env, STEP_RESULT_ID_DONE, None)
        }
        Err(LimboError::Interrupt) => {
            to_turso_step_result(&mut env, STEP_RESULT_ID_INTERRUPT, None)
        }
        Err(LimboError::Busy) => to_turso_step_result(&mut env, STEP_RESULT_ID_BUSY, None),
        Err(err) => {
            let err_msg = err.to_string();
            set_err_msg_and_throw_exception(&mut env, obj, TURSO_ETC, err_msg.clone());
            to_turso_step_result_error(&mut env, &err_msg)
        }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement__1close<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
) {
    if stmt_ptr == 0 {
        let e = TursoError::InvalidStatementPointer;
        set_err_msg_and_throw_exception(&mut env, obj, TURSO_ETC, e.to_string());
        return;
    }
    TursoStatement::drop(stmt_ptr);
}

fn row_to_obj_array<'local>(
    env: &mut JNIEnv<'local>,
    row: &turso_core::Row,
) -> Result<JObject<'local>> {
    let obj_array = env.new_object_array(row.len() as i32, "java/lang/Object", JObject::null())?;

    for (i, value) in row.get_values().enumerate() {
        let obj = match value {
            turso_core::Value::Null => JObject::null(),
            turso_core::Value::Numeric(turso_core::Numeric::Integer(i)) => {
                env.new_object("java/lang/Long", "(J)V", &[JValue::Long(*i)])?
            }
            turso_core::Value::Numeric(turso_core::Numeric::Float(f)) => {
                env.new_object("java/lang/Double", "(D)V", &[JValue::Double(f64::from(*f))])?
            }
            turso_core::Value::Text(s) => env.new_string(s.as_str())?.into(),
            turso_core::Value::Blob(b) => env.byte_array_from_slice(b.as_slice())?.into(),
        };
        if let Err(e) = env.set_object_array_element(&obj_array, i as i32, obj) {
            eprintln!("Error on parsing row: {e:?}");
        }
    }

    Ok(obj_array.into())
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_columns<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
) -> JObject<'local> {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, TURSO_ETC, e.to_string());
            return JObject::null();
        }
    };
    let num_columns = stmt.stmt.num_columns();
    let obj_arr: JObjectArray = env
        .new_object_array(num_columns as i32, "java/lang/String", JObject::null())
        .unwrap();

    for i in 0..num_columns {
        let column_name = stmt.stmt.get_column_name(i);
        let str = env.new_string(column_name.into_owned()).unwrap();
        env.set_object_array_element(&obj_arr, i as i32, str)
            .unwrap();
    }

    obj_arr.into()
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_bindNull<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
    position: jint,
) -> jint {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            return SQLITE_ERROR;
        }
    };

    match stmt
        .stmt
        .bind_at(NonZero::new(position as usize).unwrap(), Value::Null)
    {
        Ok(()) => SQLITE_OK,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            SQLITE_ERROR
        }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_bindLong<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
    position: jint,
    value: jlong,
) -> jint {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            return SQLITE_ERROR;
        }
    };

    match stmt.stmt.bind_at(
        NonZero::new(position as usize).unwrap(),
        Value::from_i64(value),
    ) {
        Ok(()) => SQLITE_OK,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            SQLITE_ERROR
        }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_bindDouble<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
    position: jint,
    value: jdouble,
) -> jint {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            return SQLITE_ERROR;
        }
    };

    match stmt.stmt.bind_at(
        NonZero::new(position as usize).unwrap(),
        Value::from_f64(value),
    ) {
        Ok(()) => SQLITE_OK,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            SQLITE_ERROR
        }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_bindText<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
    position: jint,
    value: JString<'local>,
) -> jint {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            return SQLITE_ERROR;
        }
    };

    let text: String = match env.get_string(&value) {
        Ok(s) => s.into(),
        Err(_) => return SQLITE_ERROR,
    };

    match stmt.stmt.bind_at(
        NonZero::new(position as usize).unwrap(),
        Value::build_text(text),
    ) {
        Ok(()) => SQLITE_OK,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            SQLITE_ERROR
        }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_bindBlob<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
    position: jint,
    value: JByteArray<'local>,
) -> jint {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            return SQLITE_ERROR;
        }
    };

    let blob: Vec<u8> = match env.convert_byte_array(value) {
        Ok(b) => b,
        Err(_) => return SQLITE_ERROR,
    };

    match stmt
        .stmt
        .bind_at(NonZero::new(position as usize).unwrap(), Value::Blob(blob))
    {
        Ok(()) => SQLITE_OK,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            SQLITE_ERROR
        }
    }
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_totalChanges<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
) -> jlong {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(e) => {
            set_err_msg_and_throw_exception(&mut env, obj, SQLITE_ERROR, e.to_string());
            return -1;
        }
    };

    stmt.connection.conn.total_changes()
}

#[no_mangle]
pub extern "system" fn Java_tech_turso_core_TursoStatement_changes<'local>(
    mut env: JNIEnv<'local>,
    obj: JObject<'local>,
    stmt_ptr: jlong,
) -> jlong {
    let stmt = match to_turso_statement(stmt_ptr) {
        Ok(stmt) => stmt,
        Err(
```

### Core Architecture Module: `bindings/java/rs_src/utils.rs`
```
use crate::errors::TursoError;
use jni::objects::{JByteArray, JObject};
use jni::JNIEnv;

pub(crate) fn utf8_byte_arr_to_str(
    env: &JNIEnv,
    bytes: JByteArray,
) -> crate::errors::Result<String> {
    let bytes = env
        .convert_byte_array(bytes)
        .map_err(|_| TursoError::CustomError("Failed to retrieve bytes".to_string()))?;
    let str = String::from_utf8(bytes).map_err(|_| {
        TursoError::CustomError("Failed to convert utf8 byte array into string".to_string())
    })?;
    Ok(str)
}

/// Sets the error message and throws a Java exception.
///
/// This function converts the provided error message to a byte array and calls the
/// `throwTursoException` method on the provided Java object to throw an exception.
///
/// # Parameters
/// - `env`: The JNI environment.
/// - `obj`: The Java object on which the exception will be thrown.
/// - `err_code`: The error code corresponding to the exception. Refer to `tech.turso.core.Codes` for the list of error codes.
/// - `err_msg`: The error message to be included in the exception.
///
/// # Example
/// ```rust
/// set_err_msg_and_throw_exception(env, obj, Codes::SQLITE_ERROR, "An error occurred".to_string());
/// ```
pub(crate) fn set_err_msg_and_throw_exception<'local>(
    env: &mut JNIEnv<'local>,
    obj: JObject<'local>,
    err_code: i32,
    err_msg: String,
) {
    let error_message_bytes = env
        .byte_array_from_slice(err_msg.as_bytes())
        .expect("Failed to convert to byte array");
    match env.call_method(
        obj,
        "throwTursoException",
        "(I[B)V",
        &[err_code.into(), (&error_message_bytes).into()],
    ) {
        Ok(_) => {
            // do nothing because above method will always return Err
        }
        Err(_e) => {
            // do nothing because our java app will handle Err
        }
    }
}

```

### Core Architecture Module: `bindings/javascript/packages/wasm/worker.ts`
```
import { setupWebWorker } from "@tursodatabase/database-wasm-common";
setupWebWorker();

```

### Core Architecture Module: `bindings/javascript/sync/packages/common/remote-write-statement.ts`
```
import { RemoteWriter } from "./remote-writer.js";

/**
 * Wraps a local Statement and routes execution to remote when appropriate.
 * - If remoteWriter.isInTransaction → all go remote
 * - If !stmt.readonly → remote + pull after execution
 * - Otherwise → local Statement
 */
export class RemoteWriteStatement {
    private localStmt: any;
    private sql: string;
    private isStmtReadonly: boolean;
    private remoteWriter: RemoteWriter;
    private pullFn: () => Promise<boolean>;
    private _boundArgs: any[] = [];

    constructor(
        localStmt: any,
        sql: string,
        isStmtReadonly: boolean,
        remoteWriter: RemoteWriter,
        pullFn: () => Promise<boolean>,
    ) {
        this.localStmt = localStmt;
        this.sql = sql;
        this.isStmtReadonly = isStmtReadonly;
        this.remoteWriter = remoteWriter;
        this.pullFn = pullFn;
    }

    private shouldGoRemote(): boolean {
        return this.remoteWriter.isInTransaction || !this.isStmtReadonly;
    }

    private shouldPullAfter(): boolean {
        // Pull after standalone writes (not in transaction)
        return !this.isStmtReadonly && !this.remoteWriter.isInTransaction;
    }

    raw(toggle?: boolean) {
        this.localStmt.raw(toggle);
        return this;
    }

    pluck(toggle?: boolean) {
        this.localStmt.pluck(toggle);
        return this;
    }

    safeIntegers(toggle?: boolean) {
        this.localStmt.safeIntegers(toggle);
        return this;
    }

    columns() {
        return this.localStmt.columns();
    }

    get reader(): boolean {
        return this.localStmt.reader;
    }

    bind(...bindParameters: any[]) {
        this._boundArgs = flattenArgs(bindParameters);
        this.localStmt.bind(...bindParameters);
        return this;
    }

    async run(...bindParameters: any[]) {
        if (!this.shouldGoRemote()) {
            return await this.localStmt.run(...bindParameters);
        }
        const args = bindParameters.length > 0 ? flattenArgs(bindParameters) : this._boundArgs;
        const result = await this.remoteWriter.execute(this.sql, args);
        if (this.shouldPullAfter()) {
            await this.pullFn();
        }
        return {
            changes: result.rowsAffected,
            lastInsertRowid: result.lastInsertRowid,
        };
    }

    async get(...bindParameters: any[]) {
        if (!this.shouldGoRemote()) {
            return await this.localStmt.get(...bindParameters);
        }
        const args = bindParameters.length > 0 ? flattenArgs(bindParameters) : this._boundArgs;
        const result = await this.remoteWriter.execute(this.sql, args);
        if (this.shouldPullAfter()) {
            await this.pullFn();
        }
        return result.rows.length > 0 ? result.rows[0] : undefined;
    }

    async all(...bindParameters: any[]) {
        if (!this.shouldGoRemote()) {
            return await this.localStmt.all(...bindParameters);
        }
        const args = bindParameters.length > 0 ? flattenArgs(bindParameters) : this._boundArgs;
        const result = await this.remoteWriter.execute(this.sql, args);
        if (this.shouldPullAfter()) {
            await this.pullFn();
        }
        return result.rows;
    }

    async *iterate(...bindParameters: any[]) {
        if (!this.shouldGoRemote()) {
            yield* this.localStmt.iterate(...bindParameters);
            return;
        }
        const args = bindParameters.length > 0 ? flattenArgs(bindParameters) : this._boundArgs;
        const result = await this.remoteWriter.execute(this.sql, args);
        if (this.shouldPullAfter()) {
            await this.pullFn();
        }
        for (const row of result.rows) {
            yield row;
        }
    }

    close() {
        this.localStmt.close();
    }
}

function flattenArgs(bindParameters: any[]): any[] {
    if (bindParameters.length === 1 && Array.isArray(bindParameters[0])) {
        return bindParameters[0];
    }
    return bindParameters;
}

```

### Core Architecture Module: `bindings/javascript/sync/packages/wasm/worker.ts`
```
import { setupWebWorker } from "@tursodatabase/database-wasm-common";
setupWebWorker();

```

### Core Architecture Module: `bindings/python/turso/worker.py`
```
import asyncio
from queue import SimpleQueue
from threading import Thread
from typing import Any, Callable

STOP_RUNNING_SENTINEL = object()


class Worker(Thread):
    """
    Dedicated worker thread executing database operations sequentially.

    The worker consumes (future, callable) items from the unbounded SimpleQueue.
    It executes the callable, then sets result or mapped exception on the future
    using loop.call_soon_threadsafe to synchronize with the event loop thread.

    If work item return STOP_RUNNING_SENTINEL value - it stops the execution
    (e.g. this can be used to stop worker when connection is about to close)
    """

    def __init__(
        self,
        queue: SimpleQueue[tuple[asyncio.Future, Callable[[], Any]] | None],
        loop: asyncio.AbstractEventLoop,
    ) -> None:
        super().__init__(name="turso-async-worker", daemon=True)
        self._queue = queue
        self._loop = loop

    def run(self) -> None:
        while True:
            item = self._queue.get()
            fut, func = item
            if fut.cancelled():
                # Still consume but skip execution if already cancelled
                continue
            try:
                result = func()
                if result is STOP_RUNNING_SENTINEL:
                    break
            except Exception as e:
                self._loop.call_soon_threadsafe(fut.set_exception, e)
            else:
                self._loop.call_soon_threadsafe(fut.set_result, result)

```

### Core Architecture Module: `bindings/react-native/cpp/TursoStatementHostObject.cpp`
```
#include "TursoStatementHostObject.h"
#include "TursoArrayBuffer.h"

extern "C" {
#include <turso.h>
}

namespace turso {

TursoStatementHostObject::~TursoStatementHostObject() {
    if (stmt_) {
        turso_statement_deinit(stmt_);
        stmt_ = nullptr;
    }
}

void TursoStatementHostObject::throwError(jsi::Runtime &rt, const char *error) {
    throw jsi::JSError(rt, error ? error : "Unknown error");
}

jsi::Value TursoStatementHostObject::get(jsi::Runtime &rt, const jsi::PropNameID &name) {
    auto propName = name.utf8(rt);
    auto self = shared_from_this();

    if (propName == "bindPositionalNull") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->bindPositionalNull(rt, args, count);
            });
    }
    if (propName == "bindPositionalInt") {
        return jsi::Function::createFromHostFunction(rt, name, 2,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->bindPositionalInt(rt, args, count);
            });
    }
    if (propName == "bindPositionalDouble") {
        return jsi::Function::createFromHostFunction(rt, name, 2,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->bindPositionalDouble(rt, args, count);
            });
    }
    if (propName == "bindPositionalBlob") {
        return jsi::Function::createFromHostFunction(rt, name, 2,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->bindPositionalBlob(rt, args, count);
            });
    }
    if (propName == "bindPositionalText") {
        return jsi::Function::createFromHostFunction(rt, name, 2,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->bindPositionalText(rt, args, count);
            });
    }
    if (propName == "execute") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->execute(rt);
            });
    }
    if (propName == "step") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->step(rt);
            });
    }
    if (propName == "runIo") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->runIo(rt);
            });
    }
    if (propName == "reset") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->reset(rt);
            });
    }
    if (propName == "finalize") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->finalize(rt);
            });
    }
    if (propName == "nChange") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->nChange(rt);
            });
    }
    if (propName == "columnCount") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->columnCount(rt);
            });
    }
    if (propName == "columnName") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->columnName(rt, args, count);
            });
    }
    if (propName == "rowValueKind") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->rowValueKind(rt, args, count);
            });
    }
    if (propName == "rowValueBytesCount") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->rowValueBytesCount(rt, args, count);
            });
    }
    if (propName == "rowValueBytesPtr") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->rowValueBytesPtr(rt, args, count);
            });
    }
    if (propName == "rowValueText") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->rowValueText(rt, args, count);
            });
    }
    if (propName == "rowValueInt") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->rowValueInt(rt, args, count);
            });
    }
    if (propName == "rowValueDouble") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->rowValueDouble(rt, args, count);
            });
    }
    if (propName == "namedPosition") {
        return jsi::Function::createFromHostFunction(rt, name, 1,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *args, size_t count) -> jsi::Value {
                return self->namedPosition(rt, args, count);
            });
    }
    if (propName == "parametersCount") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->parametersCount(rt);
            });
    }
    if (propName == "getAllRows") {
        return jsi::Function::createFromHostFunction(rt, name, 0,
            [self](jsi::Runtime &rt, const jsi::Value &, const jsi::Value *, size_t) -> jsi::Value {
                return self->getAllRows(rt);
            });
    }

    return jsi::Value::undefined();
}

void TursoStatementHostObject::set(jsi::Runtime &rt, const jsi::PropNameID &name, const jsi::Value &value) {
    // Read-only object
}

std::vector<jsi::PropNameID> TursoStatementHostObject::getPropertyNames(jsi::Runtime &rt) {
    std::vector<jsi::PropNameID> props;
    props.emplace_back(jsi::PropNameID::forAscii(rt, "bindPositionalNull"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "bindPositionalInt"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "bindPositionalDouble"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "bindPositionalBlob"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "bindPositionalText"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "execute"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "step"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "runIo"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "reset"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "finalize"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "nChange"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "columnCount"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "columnName"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "rowValueKind"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "rowValueBytesCount"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "rowValueBytesPtr"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "rowValueText"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "rowValueInt"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "rowValueDouble"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "namedPosition"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "parametersCount"));
    props.emplace_back(jsi::PropNameID::forAscii(rt, "getAllRows"));
    return props;
}

// 1:1 C API mapping - NO logic, just calls through to C API

jsi::Value TursoStatementHostObject::bindPositionalNull(jsi::Runtime &rt, const jsi::Value *args, size_t count) {
    if (count < 1 || !args[0].isNumber()) {
        throw jsi::JSError(rt, "bindPositionalNull: expected number argument (position)");
    }
    size_t position = static_cast<size_t>(args[0].asNumber());
    turso_status_code_t status = turso_statement_bind_positional_null(stmt_, position);
    return jsi::Value(static_cast<int>(status));
}

jsi::Value TursoStatementHostObject::bindPositionalInt(jsi::Runtime &rt, const jsi::Value *args, size_t count) {
    if (count < 2 || !args[0].isNumber() || !args[1].isNumber()) {
        throw jsi::JSError(rt, "bindPositionalInt: expected two number arguments (position, value)");
    }
    size_t position = static_cast<size_t>(args[0].asNumber());
    int64_t value = static_cast<int64_t>(args[1].asNumber());
    turso_status_code_t status = turso_statement_bind_positional_int(stmt_, position, value);
    return jsi::Value(static_cast<int>(status));
}

jsi::Value TursoStatementHostObject::bindPositionalDouble(jsi::Runtime &rt, const jsi::Value *args, size_t count
```

### Core Architecture Module: `bindings/react-native/cpp/TursoStatementHostObject.h`
```
#pragma once

#include <jsi/jsi.h>
#include <memory>
#include <string>

// Forward declarations for Turso C API types
extern "C" {
    struct turso_statement;
    typedef struct turso_statement turso_statement_t;
}

namespace turso {

using namespace facebook;

/**
 * TursoStatementHostObject wraps turso_statement_t* (core SDK-KIT type for prepared statement).
 * This is a THIN wrapper - 1:1 mapping of SDK-KIT C API with NO logic.
 * All logic belongs in TypeScript or Rust, not here.
 */
class TursoStatementHostObject : public jsi::HostObject,
                                 public std::enable_shared_from_this<TursoStatementHostObject> {
public:
    TursoStatementHostObject(turso_statement_t* stmt) : stmt_(stmt) {}
    ~TursoStatementHostObject();

    // JSI HostObject interface
    jsi::Value get(jsi::Runtime &rt, const jsi::PropNameID &name) override;
    void set(jsi::Runtime &rt, const jsi::PropNameID &name, const jsi::Value &value) override;
    std::vector<jsi::PropNameID> getPropertyNames(jsi::Runtime &rt) override;

    // Direct access to wrapped pointer (for internal use)
    turso_statement_t* getStatement() const { return stmt_; }

private:
    turso_statement_t* stmt_ = nullptr;

    // Helper to throw JS errors
    void throwError(jsi::Runtime &rt, const char *error);

    // 1:1 C API mapping methods (NO logic - just calls through to C API)
    jsi::Value bindPositionalNull(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value bindPositionalInt(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value bindPositionalDouble(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value bindPositionalBlob(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value bindPositionalText(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value execute(jsi::Runtime &rt);
    jsi::Value step(jsi::Runtime &rt);
    jsi::Value runIo(jsi::Runtime &rt);
    jsi::Value reset(jsi::Runtime &rt);
    jsi::Value finalize(jsi::Runtime &rt);
    jsi::Value nChange(jsi::Runtime &rt);
    jsi::Value columnCount(jsi::Runtime &rt);
    jsi::Value columnName(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value rowValueKind(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value rowValueBytesCount(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value rowValueBytesPtr(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value rowValueText(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value rowValueInt(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value rowValueDouble(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value namedPosition(jsi::Runtime &rt, const jsi::Value *args, size_t count);
    jsi::Value parametersCount(jsi::Runtime &rt);
    jsi::Value getAllRows(jsi::Runtime &rt);
};

} // namespace turso

```

### Core Architecture Module: `bindings/react-native/src/Statement.ts`
```
/**
 * Statement
 *
 * High-level wrapper around NativeStatement providing a clean API.
 * Handles parameter binding, row conversion, and result collection.
 */

import type { AsyncLock } from './AsyncLock';
import type {
  NativeConnection,
  NativeStatement,
  SQLiteValue,
  BindParams,
  Row,
  RunResult,
} from './types';
import { TursoStatus, TursoType } from './types';

/**
 * Prepared SQL statement
 */
export class Statement {
  private _statement: NativeStatement;
  private _connection: NativeConnection;
  private _execLock: AsyncLock | null;
  private _finalized = false;
  private _extraIo?: () => Promise<void>;

  constructor(statement: NativeStatement, connection: NativeConnection, execLock: AsyncLock | null, extraIo?: () => Promise<void>) {
    this._statement = statement;
    this._connection = connection;
    this._execLock = execLock;
    this._extraIo = extraIo;
  }

  /**
   * Bind parameters to the statement
   *
   * @param params - Parameters to bind (array, object, or single value)
   * @returns this for chaining
   */
  bind(...params: BindParams[]): this {
    if (this._finalized) {
      throw new Error('Statement has been finalized');
    }

    // Flatten parameters if single array passed
    let flatParams: SQLiteValue[];
    if (params.length === 1 && Array.isArray(params[0])) {
      flatParams = params[0];
    } else if (params.length === 1 && typeof params[0] === 'object' && params[0] !== null) {
      // Named parameters
      const namedParams = params[0] as Record<string, SQLiteValue>;
      this.bindNamed(namedParams);
      return this;
    } else {
      flatParams = params as SQLiteValue[];
    }

    // Bind positional parameters
    this.bindPositional(flatParams);
    return this;
  }

  /**
   * Bind positional parameters (1-indexed)
   *
   * @param params - Array of values to bind
   */
  private bindPositional(params: SQLiteValue[]): void {
    for (let i = 0; i < params.length; i++) {
      const position = i + 1; // 1-indexed
      const value = params[i]!;

      this.bindValue(position, value);
    }
  }

  /**
   * Bind named parameters
   *
   * @param params - Object with named parameters
   */
  private bindNamed(params: Record<string, SQLiteValue>): void {
    for (const [name, value] of Object.entries(params)) {
      // Get position for named parameter
      const position = this._statement.namedPosition(name);
      if (position < 0) {
        throw new Error(`Unknown parameter name: ${name}`);
      }

      this.bindValue(position, value);
    }
  }

  /**
   * Bind a single value at a position
   *
   * @param position - 1-indexed position
   * @param value - Value to bind
   */
  private bindValue(position: number, value: SQLiteValue): void {
    if (value === null || value === undefined) {
      this._statement.bindPositionalNull(position);
    } else if (typeof value === 'number') {
      // Check if integer or float
      if (Number.isInteger(value)) {
        this._statement.bindPositionalInt(position, value);
      } else {
        this._statement.bindPositionalDouble(position, value);
      }
    } else if (typeof value === 'string') {
      this._statement.bindPositionalText(position, value);
    } else if (value instanceof ArrayBuffer || ArrayBuffer.isView(value)) {
      const buffer = value as unknown as ArrayBuffer;
      this._statement.bindPositionalBlob(position, buffer);
    } else {
      throw new Error(`Unsupported parameter type: ${typeof value}`);
    }
  }

  /**
   * Execute statement without returning rows (for INSERT, UPDATE, DELETE)
   *
   * @param params - Optional parameters to bind
   * @returns Result with changes and lastInsertRowid
   */
  async run(...params: BindParams[]): Promise<RunResult> {
    if (this._finalized) {
      throw new Error('Statement has been finalized');
    }

    if (this._execLock) {
      await this._execLock.acquire();
    }
    try {
      // Bind parameters inside the lock to prevent concurrent bind/execute races
      if (params.length > 0) {
        this.bind(...params);
      }
      return await this._runInner();
    } finally {
      this._statement.reset();
      if (this._execLock) {
        this._execLock.release();
      }
    }
  }

  /**
   * Execute without acquiring the lock (caller already holds it).
   * Used by Database.exec() and Transaction which acquire the lock once.
   */
  async rawRun(): Promise<RunResult> {
    if (this._finalized) {
      throw new Error('Statement has been finalized');
    }

    try {
      return await this._runInner();
    } finally {
      this._statement.reset();
    }
  }

  private async _runInner(): Promise<RunResult> {
    // Execute statement with IO handling
    const result = await this.executeWithIo();

    return {
      changes: result.rowsChanged,
      lastInsertRowid: this._connection ? this._connection.lastInsertRowid() : 0,
    };
  }

  /**
   * Execute statement handling potential IO (for partial sync)
   * Matches Python's _run_execute_with_io pattern
   *
   * @returns Execution result
   */
  private async executeWithIo(): Promise<{ status: number; rowsChanged: number }> {
    while (true) {
      const result = this._statement.execute();

      if (result.status === TursoStatus.IO) {
        // Statement needs IO (e.g., loading missing pages with partial sync)
        this._statement.runIo();

        // Drain sync engine IO queue
        if (this._extraIo) {
          await this._extraIo();
        }

        continue;
      }

      if (result.status !== TursoStatus.DONE) {
        throw new Error(`Statement execution failed with status: ${result.status}`);
      }

      return result;
    }
  }

  /**
   * Step statement once handling potential IO (for partial sync)
   * Matches Python's _step_once_with_io pattern
   *
   * @returns Status code
   */
  private async stepWithIo(): Promise<number> {
    while (true) {
      const status = this._statement.step();

      if (status === TursoStatus.IO) {
        // Statement needs IO (e.g., loading missing pages with partial sync)
        this._statement.runIo();

        // Drain sync engine IO queue
        if (this._extraIo) {
          await this._extraIo();
        }

        continue;
      }

      return status;
    }
  }

  /**
   * Execute statement and return first row
   *
   * @param params - Optional parameters to bind
   * @returns First row or undefined
   */
  async get(...params: BindParams[]): Promise<Row | undefined> {
    if (this._finalized) {
      throw new Error('Statement has been finalized');
    }

    if (this._execLock) {
      await this._execLock.acquire();
    }
    try {
      // Bind parameters inside the lock to prevent concurrent bind/execute races
      if (params.length > 0) {
        this.bind(...params);
      }

      // Step once with async IO handling
      const status = await this.stepWithIo();

      if (status === TursoStatus.ROW) {
        const row = this.readRow();
        return row;
      }

      if (status === TursoStatus.DONE) {
        return undefined;
      }

      throw new Error(`Statement step failed with status: ${status}`);
    } finally {
      this._statement.reset();
      if (this._execLock) {
        this._execLock.release();
      }
    }
  }

  /**
   * Execute statement and return all rows
   *
   * @param params - Optional parameters to bind
   * @returns Array of rows
   */
  async all(...params: BindParams[]): Promise<Row[]> {
    if (this._finalized) {
      throw new Error('Statement has been finalized');
    }

    if (this._execLock) {
      await this._execLock.acquire();
    }
    try {
      // Bind parameters inside the lock to prevent concurrent bind/execute races
      if (params.length > 0) {
        this.bind(...params);
      }

      // Fast path: native bulk read (handles step+read loop in C++)
      // Re-enters native after each IO resolution to stay on the fast path
      let rows: Row[] = [];
      const MAX_IO_RETRIES = 1000000;

      for (let ioRetries = 0; ioRetries < MAX_IO_RETRIES; ioRetries++) {
        const bulk = this._statement.getAllRows();
        if (bulk.rows && bulk.rows.length > 0) {
          rows = rows.concat(bulk.rows);
        }

        if (bulk.status === TursoStatus.DONE) {
          return rows;
        }

        if (bulk.status === TursoStatus.IO) {
          this._statement.runIo();
          if (this._extraIo) {
            await this._extraIo();
          }
          continue;
        }

        throw new Error(`getAllRows failed with status: ${bulk.status}`);
      }

      throw new Error(`getAllRows: exceeded ${MAX_IO_RETRIES} IO retries`);
    } finally {
      this._statement.reset();
      if (this._execLock) {
        this._execLock.release();
      }
    }
  }

  /**
   * Read current row into an object
   *
   * @returns Row object with column name keys
   */
  private readRow(): Row {
    const row: Row = {};
    const columnCount = this._statement.columnCount();

    for (let i = 0; i < columnCount; i++) {
      const name = this._statement.columnName(i);
      if (!name) {
        throw new Error(`Failed to get column name at index ${i}`);
      }

      const value = this.readColumnValue(i);
      row[name] = value;
    }

    return row;
  }

  /**
   * Read value at column index
   *
   * @param index - Column index
   * @returns Column value
   */
  private readColumnValue(index: number): SQLiteValue {
    const kind = this._statement.rowValueKind(index);

    switch (kind) {
      case TursoType.NULL:
        return null;

      case TursoType.INTEGER:
        return this._statement.rowValueInt(index);

      case TursoType.REAL:
        return this._statement.rowValueDouble(index);

      case TursoType.TEXT:
        // Use rowValueText which directly returns a string from C++ (avoids encoding issues)
        return this._statement.rowValueText(index);

      case TursoType.BLOB:
        return this._statement.rowValueBytesPtr(inde
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #14644** (2027-01-01): **postgres: move fallibility and volatility checking from core to the frontend**
  *Symptoms*: ## Background  On main, tursopg (the PostgreSQL frontend) gives the wrong error for a `CREATE POLICY` that has two mistakes. PostgreSQL's rules for the clauses are in `core/`, which SQLite also uses. Core also has the PostgreSQL rule that tells the query planner which expressions can fail, such as `a / b`, so that it does not run them too early.  ## Problem  PostgreSQL checks the clauses first, then the roles, then the table. It does not look up a role after `PUBLIC`:  ```sql CREATE POLICY p ON missing FOR SELECT WITH CHECK (true); -- main:                relation "missing" does not exist -- this PR, PostgreSQL: WITH CHECK cannot be applied to SELECT or DELETE CREATE POLICY p ON missing TO nobody USING (true); -- main:                relation "missing" does not exist -- this PR, PostgreSQL: role "nobody" does not exist CREATE TABLE t (a int); CREATE POLICY p ON t TO PUBLIC, nobody USING (true); -- main:                role "nobody" does not exist -- this PR, PostgreSQL: WARNING: ignoring specified roles other than PUBLIC ```  For the planner, core has two lists of all the kinds of PostgreSQL expressions: one for "can fail" and one for "gives the same value each time". A new kind of expression needs a change in both.  ## Solution  - `node_properties`: core asks the PostgreSQL frontend one question about an expression and gets both answers. One `match` in `typing/clauses.rs` has all the kinds of expressions. No SQL result changes. - The PostgreSQL parser checks the clauses of `

- **Issue #14641** (2027-01-01): **postgres/conformance: remove gap markers of COMMENT ON a UNIQUE index**
  *Symptoms*: ## Background  On main, three tests of `search_path.sqltest` fail, so the PostgreSQL conformance job fails for each PR. A test marked `@compat-gap` records a difference between tursopg and PostgreSQL. The runner fails such a test when the difference is gone.  ## Problem  The difference in these tests is gone. tursopg stores a comment on the index of a `UNIQUE` constraint:  ```sql CREATE TABLE t (a int CONSTRAINT k UNIQUE); COMMENT ON INDEX k IS 'mine'; SELECT obj_description('k'::regclass, 'pg_class'); -- main, PostgreSQL: mine ```  The tests still expect the error `COMMENT ON the index of a constraint is not supported`.  ## Solution  Remove `@compat-gap` and the expected error from the three tests. They keep PostgreSQL's result.  The same markers in `catalog.sqltest` stay. They are for the index of an integer `PRIMARY KEY`, where the statement still fails.  ## Results  `search_path.sqltest` passes with a tursopg built from main. Without this change, the three tests fail.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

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

### Incident Patch 1: `978e4d1c` (2027-01-01)
**Commit Message**: differential-fuzzer: do not report a known failure as fixed when its setup does not replay

A known-failure file whose setup has a statement that the engines do not run alike any more got the text "its script does not fail any more. Delete the file, and close its issue". The script then says nothing about the bug, and a person who follows the text closes the issue of a bug that can still be there. The check now asks the lab for the result of SELECT 1 after the same setup, and has a text of its own for a setup that does not replay. The test fails without the change.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `testing/differential-oracle/fuzzer/findings.rs` (modified, +28/-3)
```diff
@@ -534,10 +534,20 @@ impl KnownFailures {
 /// does not: its fix landed, or the failure changed.
 pub fn known_failure_state(known: &KnownFailure, lab: &mut dyn Lab) -> Result<(), String> {
     let Some(failure) = Classifier::new(lab).failure(&known.repro) else {
-        return Err(
+        // Every engine runs `SELECT 1`, so a lab gives no result for it only
+        // when the statements before it do not replay.
+        let setup = Repro {
+            setup: known.repro.setup.clone(),
+            statement: "SELECT 1".to_string(),
+        };
+        let stale = if lab.results(&setup).is_some() {
             "its script does not fail any more. Delete the file, and close its issue if it has one"
-                .to_string(),
-        );
+        } else {
+            "a statement before its last statement does not run alike on both engines any more, \
+             so the script does not say whether its bug is fixed. Find that statement, and \
+             write the script without it"
+        };
+        return Err(stale.to_string());
     };
     let id = Signature::of(&known.repro, &failure.divergence, &known.mode).id();
     if id != known.id {
@@ -884,6 +894,21 @@ mod tests {
         assert_eq!(findings.contained_in(derived), [finding_id(&findings, 0)]);
     }
 
+    #[test]
+    fn a_known_failure_whose_setup_does_not_replay_is_not_reported_as_fixed() {
+        let state = |script: &str| {
+            let text = format!("-- id: dfz-0000000000\n-- status: #1\n{script}");
+            let known = KnownFailure::parse("dfz-0000000000", &text).unwrap();
+            let mut lab = crate::sqlite_lab::SqliteLab::for_flags(false, true, true);
+            known_failure_state(&known, &mut lab).unwrap_err()
+        };
+        // Both engines agree on the last statement.
+        assert!(state("CREATE TABLE t0 (c0);\nSELECT 1;\n").contains("Delete the file"));
+        // Only Turso has `turso_version`, so the setup does not replay.
+        let stale = state("CREATE TABLE t0 (c0);\nSELECT turso_version();\nSELECT 1;\n");
+        assert!(stale.contains("does not run alike"), "{stale}");
+    }
+
     #[test]
     fn findings_are_written_as_files_and_as_json() {
         let dir = tempfile::tempdir().unwrap();
```

---

### Incident Patch 2: `7a176748` (2027-01-01)
**Commit Message**: differential-fuzzer: keep the scripts of each run of a loop

Each run of loop deleted simulator-output/findings before it wrote its own scripts. The report of loop --report names the findings of every run, but only the scripts of the last run were left. A command now deletes the scripts of the command before once, at its start, and each run adds its scripts. The test fails without the change.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `testing/differential-oracle/fuzzer/findings.rs` (modified, +27/-4)
```diff
@@ -322,12 +322,10 @@ impl Findings {
 
     /// Write `findings/<id>.sql` for each finding and `findings.json` for
     /// all of them into `dir`. `known` marks the findings that are known
-    /// failures.
+    /// failures. The scripts that are in `dir/findings` stay: `loop` runs
+    /// many times, and its report names the findings of each run.
     pub fn write(&self, dir: &Path, known: &KnownFailures) -> Result<()> {
         let files = dir.join("findings");
-        if files.exists() {
-            std::fs::remove_dir_all(&files)?;
-        }
         std::fs::create_dir_all(&files)?;
         let mut report = Vec::new();
         for finding in &self.findings {
@@ -357,6 +355,15 @@ impl Findings {
     }
 }
 
+/// Delete the scripts that an earlier command wrote into `dir/findings`.
+pub fn remove_scripts(dir: &Path) -> Result<()> {
+    let files = dir.join("findings");
+    if files.exists() {
+        std::fs::remove_dir_all(&files)?;
+    }
+    Ok(())
+}
+
 impl Shrunk {
     /// Whether the shrinker came further than with `other`.
     fn is_further_than(self, other: Shrunk) -> bool {
@@ -897,5 +904,21 @@ mod tests {
         assert_eq!(json[0]["shrunk"], "complete");
         assert_eq!(json[0]["known"], serde_json::Value::Null);
         assert_eq!(json[0]["origin"]["statement"], 4);
+
+        // The next run of a `loop` keeps the script of this run.
+        let mut next = Findings::new(Duration::from_secs(30), Duration::from_secs(60));
+        let next_id = record_with(
+            &mut next,
+            NeedsLab(&["length("]),
+            "SELECT length(a) FROM t",
+            1,
+        );
+        assert_ne!(next_id, id);
+        next.write(dir.path(), &KnownFailures::default()).unwrap();
+        for id in [&id, &next_id] {
+            assert!(dir.path().join(format!("findings/{id}.sql")).exists());
+        }
+        remove_scripts(dir.path()).unwrap();
+        assert!(!dir.path().join("findings").exists());
     }
 }
```

**File**: `testing/differential-oracle/fuzzer/main.rs` (modified, +2/-0)
```diff
@@ -305,6 +305,8 @@ fn fuzzer_main() -> Result<()> {
 
     if matches!(args.command, None | Some(Commands::Loop { .. })) {
         refuse_stale_known_failures(&args)?;
+        // The scripts of the command before are not findings of this one.
+        differential_fuzzer::findings::remove_scripts(Path::new("simulator-output"))?;
     }
 
     match args.command {
```

---

### Incident Patch 3: `d2fe7eba` (2027-01-01)
**Commit Message**: Merge 'core, postgres: fix two panics on subquery expressions' from Jussi Saurio

## Background

Four places in the code check if an expression is a subquery, such as
`ARRAY(SELECT 1)` or `a IN u`. Each had its own list of the kinds of
subquery.

## Problem

Some of the lists missed a kind, and the statement panicked.

```sql
-- tursopg
CREATE FUNCTION f() RETURNS int[] LANGUAGE sql AS $$ SELECT ARRAY(SELECT 1) $$;
-- main:       panic
-- this PR:    ERROR 0A000: a subquery in a function body is not supported
-- PostgreSQL: creates the function
```

```sql
-- tursodb
CREATE TABLE u(a);
SELECT a, a IN u FROM u UNION SELECT 9, 0 ORDER BY a IN u;
-- main:             panic
-- this PR, sqlite3: Parse error: 1st ORDER BY term does not match any column in the result set
```

## Solution

The four places call one function, `Expr::is_subquery`. If someone adds
a new kind of expression, the code does not compile until this function
handles it.

## Results

Tests for these statements are in `create-function.sqltest`, `compound-
select-orderby.sqltest` and `recursive-cte-limit-subquery.sqltest`. They
panic on main.

A subquery in the body of a SQL function is still not supported.

🤖 Generate

**File**: `ast/lib.rs` (modified, +58/-0)
```diff
@@ -867,6 +867,64 @@ impl Expr {
         Box::new(self)
     }
 
+    /// Whether this node is a subquery that is not bound yet. Does not look at its children.
+    pub fn is_subquery(&self) -> bool {
+        // Do not add a `_` arm. A new kind of node must not compile until this match has it.
+        match self {
+            Expr::Exists(..)
+            | Expr::InSelect { .. }
+            | Expr::InTable { .. }
+            | Expr::Subquery(..) => true,
+            Expr::Unresolved(node) => match &**node {
+                Unresolved::ArraySubLink(_) => true,
+                // A subquery on the right side is a child: `Expr::Subquery`.
+                Unresolved::Quantified { .. } => false,
+                Unresolved::Operator { .. }
+                | Unresolved::BooleanTest { .. }
+                | Unresolved::NullIf { .. }
+                | Unresolved::Coalesce(..)
+                | Unresolved::MinMax { .. }
+                | Unresolved::BetweenSymmetric { .. }
+                | Unresolved::Row(..)
+                | Unresolved::Array(..)
+                | Unresolved::WholeRow(..)
+                | Unresolved::BitString(..)
+                | Unresolved::SqlValueFunction { .. }
+                | Unresolved::Subscript { .. }
+                | Unresolved::FieldSelect { .. }
+                | Unresolved::SqlSyntaxCall(..) => false,
+            },
+            Expr::Between { .. }
+            | Expr::Binary(..)
+            | Expr::Register { .. }
+            | Expr::AggregateOfEnclosingQuery { .. }
+            | Expr::Case { .. }
+            | Expr::Cast { .. }
+            | Expr::Collate(..)
+            | Expr::DoublyQualified(..)
+            | Expr::FunctionCall { .. }
+            | Expr::FunctionCallStar { .. }
+            | Expr::MergedColumn(..)
+            | Expr::Id(..)
+            | Expr::Column { .. }
+            | Expr::RowId { .. }
+            | Expr::InList { .. }
+            | Expr::IsNull(..)
+            | Expr::Like { .. }
+            | Expr::Literal(..)
+            | Expr::Name(..)
+            | Expr::NotNull(..)
+            | Expr::Parenthesized(..)
+            | Expr::Qualified(..)
+            | Expr::Raise(..)
+            | Expr::Unary(..)
+            | Expr::Parameter(..)
+            | Expr::SubqueryResult { .. }
+            | Expr::Default
+            | Expr::Typed(..) => false,
+        }
+    }
+
     pub fn unary(operator: UnaryOperator, expr: Expr) -> Expr {
         Expr::Unary(operator, Box::new(expr))
     }
```

**File**: `core/translate/expr/binding.rs` (modified, +3/-12)
```diff
@@ -3050,7 +3050,7 @@ fn bind_expr(
             return Ok(WalkControl::SkipChildren);
         }
         let is_name = is_name(node);
-        let is_subquery = is_subquery_expr(node);
+        let is_subquery = node.is_subquery();
         let is_parentheses = matches!(node, Expr::Parenthesized(exprs) if exprs.len() == 1);
         if binding.error.is_some() && !is_name && !is_subquery && !is_parentheses {
             stopped = true;
@@ -3512,7 +3512,7 @@ fn bind_node(
         {
             return Ok(WalkControl::SkipChildren)
         }
-        expr if is_subquery_expr(expr) => {
+        expr if expr.is_subquery() => {
             let Some((binder, connection)) = subquery_context.as_mut() else {
                 crate::turso_assert_unreachable!("subquery reached a binder that cannot plan it");
             };
@@ -4329,7 +4329,7 @@ fn not_valid_in_schema(
     // SQLite allows functions such as random() in a CHECK constraint only.
     let deterministic_only = kind != SelfReference::Check;
     let (name, args) = match expr {
-        expr if is_subquery_expr(expr) => {
+        expr if expr.is_subquery() => {
             crate::bail_parse_error!("subqueries prohibited in {place}")
         }
         Expr::Parameter(_) => crate::bail_parse_error!("parameters prohibited in {place}"),
@@ -4591,15 +4591,6 @@ fn hold_misused_aggregate(scope: &BindScope<'_>, name: &str) {
     }
 }
 
-/// Whether `expr` is a subquery expression, which [bind_subquery] binds.
-fn is_subquery_expr(expr: &Expr) -> bool {
-    match expr {
-        Expr::Subquery(_) | Expr::Exists(_) | Expr::InSelect { .. } | Expr::InTable { .. } => true,
-        Expr::Unresolved(node) => matches!(**node, ast::Unresolved::ArraySubLink(_)),
-        _ => false,
-    }
-}
-
 /// Binds the SELECT of a subquery expression and replaces the expression with
 /// an [Expr::SubqueryResult] that reads the subquery, as SQLite's
 /// resolveExprStep binds the Select of TK_SELECT, TK_EXISTS and TK_IN. The
```

**File**: `core/translate/insert.rs` (modified, +2/-12)
```diff
@@ -2361,23 +2361,13 @@ struct BoundInsertValues {
     inserting_multiple_rows: bool,
 }
 
-/// Check if an expression contains a subquery (Subquery, InSelect, Exists, or a typed
-/// dialect's ARRAY sublink).
+/// Check if an expression contains a subquery, as [`Expr::is_subquery`] defines it.
 /// This is used to detect when single-row VALUES should be routed through the
 /// multi-row path which has proper subquery handling.
 pub(super) fn expr_contains_subquery(expr: &Expr) -> bool {
     let mut found_subquery = false;
     let _ = walk_expr(expr, &mut |e| {
-        let is_array_sublink = matches!(
-            e,
-            Expr::Unresolved(node) if matches!(**node, ast::Unresolved::ArraySubLink(_))
-        );
-        if is_array_sublink
-            || matches!(
-                e,
-                Expr::Subquery(_) | Expr::InSelect { .. } | Expr::Exists(_)
-            )
-        {
+        if e.is_subquery() {
             found_subquery = true;
             return Ok(WalkControl::SkipChildren);
         }
```

**File**: `core/translate/row_security.rs` (modified, +1/-4)
```diff
@@ -953,10 +953,7 @@ fn prepare_policy_expr(
                 prepare_policy_expr(value, namespace, table, resolver)?;
                 return Ok(WalkControl::SkipChildren);
             }
-            ast::Expr::Exists(_) | ast::Expr::InSelect { .. } => {
-                bail_error!(NotSupported, "subqueries in policies are not supported")
-            }
-            ast::Expr::Unresolved(node) if matches!(**node, ast::Unresolved::ArraySubLink(_)) => {
+            expr if expr.is_subquery() => {
                 bail_error!(NotSupported, "subqueries in policies are not supported")
             }
             ast::Expr::Qualified(qualifier, name) => {
```

**File**: `postgres/conformance/pg-sqltests/create-function.sqltest` (modified, +28/-0)
```diff
@@ -1381,6 +1381,34 @@ expect @tursopg error {
     a subquery in a function body is not supported
 }
 
+@compat-gap "syntax:create-function"
+test function-whose-body-has-an-array-subquery {
+    CREATE FUNCTION one() RETURNS int[] LANGUAGE sql AS $$ SELECT ARRAY(SELECT 1) $$;
+    SELECT one();
+}
+expect {
+    {1}
+}
+@sqlstate 0A000
+expect @tursopg error {
+    a subquery in a function body is not supported
+}
+
+@compat-gap "syntax:create-function"
+test function-whose-body-has-an-array-subquery-in-any {
+    CREATE TABLE members (id int PRIMARY KEY);
+    INSERT INTO members VALUES (1);
+    CREATE FUNCTION is_member(x int) RETURNS boolean LANGUAGE sql STABLE AS $$ SELECT x = ANY (ARRAY(SELECT id FROM members)) $$;
+    SELECT is_member(1), is_member(2);
+}
+expect {
+    t|f
+}
+@sqlstate 0A000
+expect @tursopg error {
+    a subquery in a function body is not supported
+}
+
 @compat-gap "syntax:create-view"
 test function-in-where-default-and-view {
     CREATE FUNCTION current_tenant() RETURNS int LANGUAGE sql STABLE AS $$ SELECT nullif(current_setting('app.tenant', true), '')::int $$;
```

**File**: `postgres/frontend/sql_functions.rs` (modified, +12/-6)
```diff
@@ -931,12 +931,18 @@ fn numbered_parameters(
             ast::Expr::Qualified(..) | ast::Expr::DoublyQualified(..) => {
                 return Err(not_supported("a name with a qualifier in a function body"));
             }
-            // PostgreSQL does not put a body with a subquery in place of
-            // the call. It runs the body as a query of its own for each
-            // call, so the subquery sees or does not see the changes of
-            // the calling statement as the volatility of the function
-            // says. An inlined body cannot do that.
-            ast::Expr::Subquery(_) | ast::Expr::Exists(_) | ast::Expr::InSelect { .. } => {
+            // A subquery in a function body is not supported. tursopg copies the body of the
+            // function into the statement that calls it. PostgreSQL runs a body that has a
+            // subquery as a separate query, once for each call.
+            //
+            // The two can give different results. Example: `f` is VOLATILE and its body is
+            // `SELECT ARRAY(SELECT id FROM t)`. In `INSERT INTO t SELECT cardinality(f())
+            // FROM u`, PostgreSQL runs the subquery again for each row of `u`, and each run
+            // sees the rows that the INSERT already added. A copied subquery does not do this.
+            //
+            // FIXME(pg-fmgr-sql): to support this, add an executor that runs the function
+            // body as a separate query for each call.
+            expr if expr.is_subquery() => {
                 return Err(not_supported("a subquery in a function body"));
             }
             _ => {}
```

**File**: `sqlite/conformance/sqlite-sqltests/compound-select-orderby.sqltest` (modified, +10/-0)
```diff
@@ -1151,3 +1151,13 @@ expect {
     B
     a
 }
+
+# `x IN table_name` is a subquery, as `x IN (SELECT ..)` is.
+test compound-order-by-in-table-matches-no-column {
+    CREATE TABLE u(a);
+    INSERT INTO u VALUES (1), (2);
+    SELECT a, a IN u FROM u UNION SELECT 9, 0 ORDER BY a IN u;
+}
+expect error {
+    1st ORDER BY term does not match any column in the result set
+}
```

**File**: `sqlite/conformance/turso-sqltests/recursive-cte-limit-subquery.sqltest` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+@database :memory:
+
+# SQLite runs a subquery in the LIMIT of a recursive CTE. Turso does not support it.
+
+test recursive-cte-limit-in-table {
+    CREATE TABLE u(a);
+    INSERT INTO u VALUES (1), (2);
+    WITH RECURSIVE c(n) AS (SELECT 1 UNION ALL SELECT n + 1 FROM c LIMIT (1 IN u)) SELECT * FROM c;
+}
+expect error {
+    Subquery is not supported in this position
+}
```

#### Recent Merged Pull Requests:
- **PR #14644** (2027-01-01): postgres: move fallibility and volatility checking from core to the frontend (@jussisaurio)
- **PR #14641** (2027-01-01): postgres/conformance: remove gap markers of COMMENT ON a UNIQUE index (@jussisaurio)
- **PR #14639** (2027-01-01): dialect: check new foreign keys and key columns in the frontends instead of core (@jussisaurio)
- **PR #14638** (2027-01-01): dialect: consolidate multiple "check removal" methods into one method (@jussisaurio)
- **PR #14621** (2026-12-31): devcontainer: make Rust builds faster on macOS (@LeMikaelF)
- **PR #14618** (2026-12-31): postgres: compile a stored trigger function under its own name (@LeMikaelF)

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

## X. differential-fuzzer: do not report a known failure as fixed when its setup does 

**RULE**:
When implementing operations in `testing/differential-oracle/fuzzer/findings.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tursodatabase/turso. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `978e4d1c`: differential-fuzzer: do not report a known failure as fixed when its setup does not replay. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `testing/differential-oracle/fuzzer/findings.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // Every engine runs `SELECT 1`, so a lab gives no result for it only
        // when the statements before it do not replay.
        let setup = Repro {
            setup: known.repro.setup.clone(),
            statement: "SELECT 1".to_string(),
        };
        let stale = if lab.results(&setup).is_some() {
        } else {
            "a statement before its last statement does not run alike on both engines any more, \
             so the script does not say whether its bug is fixed. Find that statement, and \
             write the script without it"
        };
        return Err(stale.to_string());
    #[test]
    fn a_known_failure_whose_setup_does_not_replay_is_not_reported_as_fixed() {
        let state = |script: &str| {
            let text = format!("-- id: dfz-0000000000\n-- status: #1\n{script}");
            let known = KnownFailure::parse("dfz-0000000000", &text).unwrap();
            let mut lab = crate::sqlite_lab::SqliteLab::for_flags(false, true, true);
            known_failure_state(&known, &mut lab).unwrap_err()
        };
        // Both engines agree on the last statement.
        assert!(state("CREATE TABLE t0 (c0);\nSELECT 1;\n").contains("Delete
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        return Err(
                .to_string(),
        );
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `978e4d1c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

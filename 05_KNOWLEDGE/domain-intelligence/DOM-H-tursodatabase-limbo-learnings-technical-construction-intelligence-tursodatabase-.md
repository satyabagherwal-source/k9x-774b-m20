# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: tursodatabase-limbo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tursodatabase-limbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T22:12:10.467Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tursodatabase-limbo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tursodatabase-limbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T22:12:10.467Z`  
> **Learning ID**: `LEARN-EVO-tursodatabase-limbo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 86%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tursodatabase-limbo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/tursodatabase-limbo-learnings.md`  
> **Source**: github ([https://github.com/tursodatabase/limbo](https://github.com/tursodatabase/limbo))  
> **Source Version**: `0cda97cf`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T22:11:33.657Z  
> **Learning ID**: `learn-github-tursodatabase-turso`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): tursodatabase/turso

> **Canonical Artifact**: `07_PROJECT_LEARNING/tursodatabase-limbo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tursodatabase/limbo](https://github.com/tursodatabase/limbo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T22:11:33.653Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tursodatabase/turso`
- **Description**: A SQL database in Rust: SQLite-compatible, now also speaking Postgres (experimental). The LLVM of databases.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 25452 stars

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

pub const STEP_RESULT_ID_ROW: i32 = 10;
#[allow(dead_code)]
pub const STEP_RESULT_ID_IO: i32 = 20;
pub const STEP_RESULT_ID_DONE: i32 = 30;
pub const STEP_RESULT_ID_INTERRUPT: i32 = 40;
pub const STEP_RESULT_ID_BUSY: i32 = 50;
pub const STEP_RESULT_ID_ERROR: i32 = 60;

pub struct TursoStatement {
    pub(crate) stmt: Statement,
    pub(crate) connection: TursoConnection,
}

impl TursoStatement {
    pub fn new(stmt: Statement, connection: TursoConnection) -> Self {
        TursoStatement { stmt, connection }
    }

    #[allow(clippy::wrong_self_convention)]
    pub fn to_ptr(self) -> jlong {
        Box::into_raw(Box::new(self)) as jlong
    }

    pub fn drop(ptr: jlong) {
        let _boxed = unsafe { Box::from_raw(ptr as *mut TursoStatement) };
    }
}

pub fn to_turso_statement(ptr: jlong) -> Result<&'static mut TursoStatement> {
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
pub fn set_err_msg_and_throw_exception<'local>(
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
- **Issue #13255** (2026-12-05): **postgres/catalog: break the dependency on turso_core and read argument defaults**
  *Symptoms*: ## What was wrong  `turso_pg_catalog` depended on `turso_core` only to build `Value`s for its built-in rows. That made the crate unusable for code that must not depend on the engine. Also, every `pg_proc` row had `pronargdefaults = 0` and no `proargdefaults`, because PostgreSQL's `genbki.pl` does not read `system_functions.sql`, which gives the defaults of 36 built-in functions (`make_interval`, `jsonb_path_query`, ...).  ## What this does  | Commit | Change | |---|---| | `postgres/catalog: write built-in rows to a sink instead of core values` | A built-in row writes its columns to a `RowSink` (`null`, `integer`, `real`, `text`). The generator emits the new calls and the crate drops `turso_core`. The frontend implements `RowSink` for core values, so what its virtual table returns does not change. | | `postgres/catalog: read argument defaults from system_functions.sql` | `update.sh` copies the file from the same tag as `postgres.bki`, and the generator sets `pronargdefaults` and `proargdefaults` by name and argument types. It fails on a missing row, a duplicate row or a default with a comma. |  `proargdefaults` holds the expressions as the file writes them, separated by `, `. PostgreSQL stores them coerced to the argument type. The same 36 functions and counts are in a PostgreSQL 18 server's `pg_proc`.  The two commits do not depend on anything else. They are the first part of a larger series (a crate that types PostgreSQL expressions from the catalog alone), which I will send

- **Issue #13249** (2026-12-05): **core/schema: import turso_debug_assert**
  *Symptoms*: ## Background  `core/schema.rs` on main uses `turso_debug_assert!` at line 1837.  ## Problem  Main does not build: `cannot find macro turso_debug_assert in this scope`. #13248 moved the other uses of the macro to `core/schema/indexes.rs` and removed the import from `core/schema.rs`. #13241 added a new use in `core/schema.rs`. Each PR built alone. Together they do not.  ## Solution  Import `turso_debug_assert` in `core/schema.rs` again.  ## Results  `cargo check -p turso_core` passes.  🤖 Generated with [Claude Code](https://claude.com/claude-code) 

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

### Incident Patch 1: `df72d5fd` (2026-12-05)
**Commit Message**: postgres/catalog: write built-in rows to a sink instead of core values

turso_pg_catalog depended on turso_core only to build `Value`s for the
built-in rows. That made the crate unusable by code that must not
depend on the engine, such as a type analysis that works on the
catalog alone.

A built-in row now writes its columns to a `RowSink`, with one call per
column: null, integer, real, text. The generator emits the new calls.
The crate keeps no engine types, and its own tests read rows through a
small in-memory sink.

The frontend implements `RowSink` for a vector of core values and uses
it when its virtual table reads a built-in row. The values that a
cursor returns do not change.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

**File**: `Cargo.lock` (modified, +0/-1)
```diff
@@ -7469,7 +7469,6 @@ name = "turso_pg_catalog"
 version = "0.9.0-pre.8"
 dependencies = [
  "ryu",
- "turso_core",
  "turso_pg_catalog_gen",
 ]
 
```

**File**: `postgres/catalog/Cargo.toml` (modified, +0/-3)
```diff
@@ -12,9 +12,6 @@ workspace = true
 
 [dependencies]
 ryu = "1.0.19"
-# The built-in rows of each catalog write themselves as values of core. A user of this crate
-# chooses the other features of core. Core does not build without "fs".
-turso_core = { path = "../../core", version = "0.9.0-pre.8", default-features = false, features = ["fs"] }
 
 [dev-dependencies]
 turso_pg_catalog_gen = { path = "generator" }
```

**File**: `postgres/catalog/generator/src/column.rs` (modified, +6/-6)
```diff
@@ -106,9 +106,9 @@ impl<'a> Field<'a> {
         self.kind.read(token).map(Some)
     }
 
-    /// The Rust expression that gives the value of this column as a
-    /// `turso_core::Value`, for a row in `self`. It calls `value` of the
-    /// module `builtin_rows` of `turso_pg_catalog`.
+    /// The Rust statement that writes the value of this column of a row in
+    /// `self` to `out`. It calls `put` of the module `builtin_rows` of
+    /// `turso_pg_catalog`.
     pub(crate) fn value_expression(&self) -> String {
         let name = self.name;
         let wrapper = match self.kind {
@@ -121,9 +121,9 @@ impl<'a> Field<'a> {
             _ => None,
         };
         match (wrapper, self.nullable) {
-            (None, _) => format!("value(self.{name})"),
-            (Some(wrapper), false) => format!("value({wrapper}(self.{name}))"),
-            (Some(wrapper), true) => format!("value(self.{name}.map({wrapper}))"),
+            (None, _) => format!("put(out, self.{name})"),
+            (Some(wrapper), false) => format!("put(out, {wrapper}(self.{name}))"),
+            (Some(wrapper), true) => format!("put(out, self.{name}.map({wrapper}))"),
         }
     }
 }
```

**File**: `postgres/catalog/generator/src/emit.rs` (modified, +5/-7)
```diff
@@ -13,10 +13,8 @@ pub(crate) const HEADER: &str = "\
 // Do not edit. To change this file, run postgres/catalog/update.sh or
 // `cargo run -p turso_pg_catalog_gen`.
 
-use turso_core::Value;
-
-use crate::builtin_rows::{value, Array, CatalogRow, CatalogRows, Vector};
-use crate::builtin_catalog::{CatalogTable, BuiltinRows, BuiltinCatalog};
+use crate::builtin_rows::{put, Array, CatalogRow, CatalogRows, Vector};
+use crate::builtin_catalog::{CatalogTable, BuiltinRows, BuiltinCatalog, RowSink};
 use crate::Oid;
 ";
 
@@ -198,8 +196,8 @@ fn emit_builtin_catalog(
     code.push_str(&format!(
         "
 impl CatalogRow for {struct_name} {{
-    fn write_values(&self, out: &mut Vec<Value>) {{
-        out.extend([{values}]);
+    fn write_values(&self, out: &mut dyn RowSink) {{
+        {values};
     }}
 }}
 
@@ -221,7 +219,7 @@ impl CatalogTable for {struct_name} {{
     const ROWS: &'static dyn BuiltinRows = {table_name}_CATALOG.rows;
 }}
 ",
-        values = values.join(", "),
+        values = values.join("; "),
         key_columns = key_columns.join(", "),
         column_types = column_types.join(", "),
     ));
```

**File**: `postgres/catalog/src/builtin_catalog.rs` (modified, +14/-6)
```diff
@@ -8,8 +8,6 @@
 
 use std::ops::Range;
 
-use turso_core::Value;
-
 use crate::Oid;
 
 /// A system catalog of PostgreSQL: its SQL and its built-in rows. The
@@ -38,6 +36,16 @@ pub trait CatalogTable: 'static {
     const ROWS: &'static dyn BuiltinRows;
 }
 
+/// Where a built-in row writes its values, one call for each column in
+/// column order. The user of the crate chooses how a value is stored.
+pub trait RowSink {
+    fn null(&mut self);
+    fn integer(&mut self, value: i64);
+    fn real(&mut self, value: f64);
+    fn text(&mut self, value: &'static str);
+    fn text_owned(&mut self, value: String);
+}
+
 /// A catalog with its SQL and its built-in rows.
 pub struct BuiltinCatalog {
     /// The name of the catalog, such as `pg_proc`.
@@ -69,10 +77,10 @@ pub trait BuiltinRows: Send + Sync {
         self.len() == 0
     }
 
-    /// Writes the values of the row at `index`, in column order, to the end
-    /// of `out`. The caller gives an empty `out`. When the table has an
-    /// `INTEGER PRIMARY KEY` column, the value of that column is an integer.
-    fn row(&self, index: usize, out: &mut Vec<Value>);
+    /// Writes the values of the row at `index`, in column order, to `out`.
+    /// When the table has an `INTEGER PRIMARY KEY` column, the value of that
+    /// column is an integer.
+    fn row(&self, index: usize, out: &mut dyn RowSink);
 
     /// The position of the `INTEGER PRIMARY KEY` column in a row, or None
     /// when the table has no such column.
```

**File**: `postgres/catalog/src/builtin_rows.rs` (modified, +76/-70)
```diff
@@ -5,9 +5,7 @@
 //! ([`CatalogRow`]) and a [`CatalogRows`] over its table. The documentation
 //! of `turso_pg_catalog_gen` gives the value of each type.
 
-use turso_core::Value;
-
-use crate::builtin_catalog::BuiltinRows;
+use crate::builtin_catalog::{BuiltinRows, RowSink};
 
 use crate::text_out::{float4_as_f64, push_array, push_vector, Float4};
 use crate::Oid;
@@ -16,7 +14,7 @@ use crate::Oid;
 pub(crate) trait CatalogRow: Sync + 'static {
     /// Writes the values of the row, in the order of the columns of the
     /// `CREATE_SQL` of the catalog, to the end of `out`.
-    fn write_values(&self, out: &mut Vec<Value>);
+    fn write_values(&self, out: &mut dyn RowSink);
 }
 
 /// The built-in rows of a catalog, over its table.
@@ -67,7 +65,7 @@ impl<R: CatalogRow> BuiltinRows for CatalogRows<R> {
         self.rows.len()
     }
 
-    fn row(&self, index: usize, out: &mut Vec<Value>) {
+    fn row(&self, index: usize, out: &mut dyn RowSink) {
         self.rows[index].write_values(out);
     }
 
@@ -117,14 +115,14 @@ impl<R: CatalogRow> BuiltinRows for CatalogRows<R> {
     }
 }
 
-/// The value of a column of a row.
-pub(crate) fn value(value: impl ToValue) -> Value {
-    value.to_value()
+/// Writes the value of a column of a row to `out`.
+pub(crate) fn put(out: &mut dyn RowSink, value: impl ToValue) {
+    value.write(out);
 }
 
 /// A field of a row that is a column of the built-in catalog.
 pub(crate) trait ToValue {
-    fn to_value(self) -> Value;
+    fn write(self, out: &mut dyn RowSink);
 }
 
 /// An `oidvector` or `int2vector`, whose text separates the elements with
@@ -135,110 +133,113 @@ pub(crate) struct Vector<T: 'static>(pub(crate) &'static [T]);
 pub(crate) struct Array<T: 'static>(pub(crate) &'static [T]);
 
 impl<T: ToValue> ToValue for Option<T> {
-    fn to_value(self) -> Value {
-        self.map_or(Value::Null, ToValue::to_value)
+    fn write(self, out: &mut dyn RowSink) {
+        match self {
+            Some(value) => value.write(out),
+            None => out.null(),
+        }
     }
 }
 
 /// An oid or an xid.
 impl ToValue for u32 {
-    fn to_value(self) -> Value {
-        Value::from_i64(i64::from(self))
+    fn write(self, out: &mut dyn RowSink) {
+        out.integer(i64::from(self));
     }
 }
 
 impl ToValue for i16 {
-    fn to_value(self) -> Value {
-        Value::from_i64(i64::from(self))
+    fn write(self, out: &mut dyn RowSink) {
+        out.integer(i64::from(self));
     }
 }
 
 impl ToValue for i32 {
-    fn to_value(self) -> Value {
-        Value::from_i64(i64::from(self))
+    fn write(self, out: &mut dyn RowSink) {
+        out.integer(i64::from(self));
     }
 }
 
 impl ToValue for i64 {
-    fn to_value(self) -> Value {
-        Value::from_i64(self)
+    fn write(self, out: &mut dyn RowSink) {
+        out.integer(self);
     }
 }
 
 impl ToValue for f32 {
-    fn to_value(self) -> Value {
-        Value::from_f64(float4_as_f64(self))
+    fn write(self, out: &mut dyn RowSink) {
+        out.real(float4_as_f64(self));
     }
 }
 
 impl ToValue for bool {
-    fn to_value(self) -> Value {
-        Value::from_i64(i64::from(self))
+    fn write(self, out: &mut dyn RowSink) {
+        out.integer(i64::from(self));
     }
 }
 
 /// A `"char"`, which the generator makes sure is ASCII.
 impl ToValue for char {
-    fn to_value(self) -> Value {
+    fn write(self, out: &mut dyn RowSink) {
         assert!(
             self.is_ascii(),
             "a \"char\" of a catalog is ASCII: {self:?}"
         );
         let byte = self as usize;
-        Value::from_text(&ASCII[byte..byte + 1])
+        out.text(&ASCII[byte..byte + 1]);
     }
 }
 
 impl ToValue for &'static str {
-    fn to_value(self) -> Value {
-        Value::from_text(self)
+    fn write(self, out: &mut dyn RowSink) {
+        out.text(self);
     }
 }
 
 impl<T: std::fmt::Display> ToValue for Vector<T> {
-    fn to_value(self) -> Value {
+    fn write(self, out: &mut dyn RowSink) {
         let mut text = String::new();
         push_vector(self.0, &mut text);
-        Value::from_text(text)
+        out.text_owned(text);
     }
 }
 
 impl ToValue for Array<Oid> {
-    fn to_value(self) -> Value {
-        array_value(self.0)
+    fn write(self, out: &mut dyn RowSink) {
+        write_array(self.0, out);
     }
 }
 
 impl ToValue for Array<i16> {
-    fn to_value(self) -> Value {
-        array_value(self.0)
+    fn write(self, out: &mut dyn RowSink) {
+        write_array(self.0, out);
     }
 }
 
 impl ToValue for Array<char> {
-    fn to_value(self) -> Value {
-        array_value(self.0)
+    fn write(self, out: &mut dyn RowSink) {
+        write_array(self.0, out);
     }
 }
 
 impl ToValue for Array<&'static str> {
-    fn to_value(self) -> Value {
-        array_value(self.0)
+    fn write(self, out: &mut dyn RowSink) {
+        write_array(self.0, out);
     }
 }
 
 /// An array of `float4`, whose elements have the text of `float4out`.
 impl ToValue for Array<f32> {
-    fn to
```

**File**: `postgres/catalog/src/cell.rs` (added, +44/-0)
```diff
@@ -0,0 +1,44 @@
+use crate::RowSink;
+
+#[derive(Debug, Clone, PartialEq)]
+pub(crate) enum Cell {
+    Null,
+    Integer(i64),
+    Real(f64),
+    Text(String),
+}
+
+impl Cell {
+    pub(crate) fn text(text: &str) -> Self {
+        Cell::Text(text.to_string())
+    }
+
+    pub(crate) fn as_int(&self) -> Option<i64> {
+        match self {
+            Cell::Integer(integer) => Some(*integer),
+            _ => None,
+        }
+    }
+}
+
+impl RowSink for Vec<Cell> {
+    fn null(&mut self) {
+        self.push(Cell::Null);
+    }
+
+    fn integer(&mut self, value: i64) {
+        self.push(Cell::Integer(value));
+    }
+
+    fn real(&mut self, value: f64) {
+        self.push(Cell::Real(value));
+    }
+
+    fn text(&mut self, value: &'static str) {
+        self.push(Cell::text(value));
+    }
+
+    fn text_owned(&mut self, value: String) {
+        self.push(Cell::Text(value));
+    }
+}
```

**File**: `postgres/catalog/src/generated.rs` (modified, +130/-132)
```diff
@@ -2,10 +2,8 @@
 // Do not edit. To change this file, run postgres/catalog/update.sh or
 // `cargo run -p turso_pg_catalog_gen`.
 
-use turso_core::Value;
-
-use crate::builtin_rows::{value, Array, CatalogRow, CatalogRows, Vector};
-use crate::builtin_catalog::{CatalogTable, BuiltinRows, BuiltinCatalog};
+use crate::builtin_rows::{put, Array, CatalogRow, CatalogRows, Vector};
+use crate::builtin_catalog::{CatalogTable, BuiltinRows, BuiltinCatalog, RowSink};
 use crate::Oid;
 
 /// A row of `pg_aggregate`.
@@ -217,8 +215,8 @@ impl PgAggregate {
 }
 
 impl CatalogRow for PgAggregate {
-    fn write_values(&self, out: &mut Vec<Value>) {
-        out.extend([value(self.aggfnoid), value(self.aggkind), value(self.aggnumdirectargs), value(self.aggtransfn), value(self.aggfinalfn), value(self.aggcombinefn), value(self.aggserialfn), value(self.aggdeserialfn), value(self.aggmtransfn), value(self.aggminvtransfn), value(self.aggmfinalfn), value(self.aggfinalextra), value(self.aggmfinalextra), value(self.aggfinalmodify), value(self.aggmfinalmodify), value(self.aggsortop), value(self.aggtranstype), value(self.aggtransspace), value(self.aggmtranstype), value(self.aggmtransspace), value(self.agginitval), value(self.aggminitval)]);
+    fn write_values(&self, out: &mut dyn RowSink) {
+        put(out, self.aggfnoid); put(out, self.aggkind); put(out, self.aggnumdirectargs); put(out, self.aggtransfn); put(out, self.aggfinalfn); put(out, self.aggcombinefn); put(out, self.aggserialfn); put(out, self.aggdeserialfn); put(out, self.aggmtransfn); put(out, self.aggminvtransfn); put(out, self.aggmfinalfn); put(out, self.aggfinalextra); put(out, self.aggmfinalextra); put(out, self.aggfinalmodify); put(out, self.aggmfinalmodify); put(out, self.aggsortop); put(out, self.aggtranstype); put(out, self.aggtransspace); put(out, self.aggmtranstype); put(out, self.aggmtransspace); put(out, self.agginitval); put(out, self.aggminitval);
     }
 }
 
@@ -275,8 +273,8 @@ impl PgAm {
 }
 
 impl CatalogRow for PgAm {
-    fn write_values(&self, out: &mut Vec<Value>) {
-        out.extend([value(self.oid), value(self.amname), value(self.amhandler), value(self.amtype)]);
+    fn write_values(&self, out: &mut dyn RowSink) {
+        put(out, self.oid); put(out, self.amname); put(out, self.amhandler); put(out, self.amtype);
     }
 }
 
@@ -1277,8 +1275,8 @@ impl PgAmop {
 }
 
 impl CatalogRow for PgAmop {
-    fn write_values(&self, out: &mut Vec<Value>) {
-        out.extend([value(self.oid), value(self.amopfamily), value(self.amoplefttype), value(self.amoprighttype), value(self.amopstrategy), value(self.amoppurpose), value(self.amopopr), value(self.amopmethod), value(self.amopsortfamily)]);
+    fn write_values(&self, out: &mut dyn RowSink) {
+        put(out, self.oid); put(out, self.amopfamily); put(out, self.amoplefttype); put(out, self.amoprighttype); put(out, self.amopstrategy); put(out, self.amoppurpose); put(out, self.amopopr); put(out, self.amopmethod); put(out, self.amopsortfamily);
     }
 }
 
@@ -2044,8 +2042,8 @@ impl PgAmproc {
 }
 
 impl CatalogRow for PgAmproc {
-    fn write_values(&self, out: &mut Vec<Value>) {
-        out.extend([value(self.oid), value(self.amprocfamily), value(self.amproclefttype), value(self.amprocrighttype), value(self.amprocnum), value(self.amproc)]);
+    fn write_values(&self, out: &mut dyn RowSink) {
+        put(out, self.oid); put(out, self.amprocfamily); put(out, self.amproclefttype); put(out, self.amprocrighttype); put(out, self.amprocnum); put(out, self.amproc);
     }
 }
 
@@ -2095,8 +2093,8 @@ impl PgAttrdef {
 }
 
 impl CatalogRow for PgAttrdef {
-    fn write_values(&self, out: &mut Vec<Value>) {
-        out.extend([value(self.oid), value(self.adrelid), value(self.adnum), value(self.adbin)]);
+    fn write_values(&self, out: &mut dyn RowSink) {
+        put(out, self.oid); put(out, self.adrelid); put(out, self.adnum); put(out, self.adbin);
     }
 }
 
@@ -2163,8 +2161,8 @@ impl PgAttribute {
 }
 
 impl CatalogRow for PgAttribute {
-    fn write_values(&self, out: &mut Vec<Value>) {
-        out.extend([value(self.attrelid), value(self.attname), value(self.atttypid), value(self.attlen), value(self.attnum), value(self.atttypmod), value(self.attndims), value(self.attbyval), value(self.attalign), value(self.attstorage), value(self.attcompression), value(self.attnotnull), value(self.atthasdef), value(self.atthasmissing), value(self.attidentity), value(self.attgenerated), value(self.attisdropped), value(self.attislocal), value(self.attinhcount), value(self.attcollation), value(self.attstattarget), value(self.attacl.map(Array)), value(self.attoptions.map(Array)), value(self.attfdwoptions.map(Array)), value(self.attmissingval)]);
+    fn write_values(&self, out: &mut dyn RowSink) {
+        put(out, self.attrelid); put(out, self.attname); put(out, self.atttypid); put(out, self.attlen); put(out, self.attnum); put(out, self.atttypmod); put(out, self.attndims); put(out, self.attbyval); put(out, self.attalign); 
```

---

### Incident Patch 2: `cefc142d` (2026-12-05)
**Commit Message**: Merge 'core/schema: import turso_debug_assert' from Jussi Saurio

## Background

`core/schema.rs` on main uses `turso_debug_assert!` at line 1837.

## Problem

Main does not build: `cannot find macro turso_debug_assert in this
scope`. #13248 moved the other uses of the macro to
`core/schema/indexes.rs` and removed the import from `core/schema.rs`.
#13241 added a new use in `core/schema.rs`. Each PR built alone.
Together they do not.

## Solution

Import `turso_debug_assert` in `core/schema.rs` again.

## Results

`cargo check -p turso_core` passes.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

Closes #13249

**File**: `core/schema.rs` (modified, +1/-1)
```diff
@@ -17,7 +17,6 @@ use crate::translate::expr::{
 use crate::translate::index::{resolve_index_method_parameters, resolve_sorted_columns};
 use crate::translate::planner::ROWID_STRS;
 use crate::translate::schema::type_def_uses_type;
-use crate::turso_assert;
 use crate::type_ordering::TypeOrdering;
 use crate::types::IOResultOr;
 use crate::types::StrictType;
@@ -26,6 +25,7 @@ use crate::types::{IOResult, ImmutableRecord, ImmutableRecordRef};
 use crate::util::{is_builtin_strict_type, normalize_ident};
 use crate::vdbe::affinity::Affinity;
 use crate::vdbe::CursorID;
+use crate::{turso_assert, turso_debug_assert};
 use smallvec::SmallVec;
 
 /// Simple view structure for non-materialized views
```

---

### Incident Patch 3: `f5003760` (2026-12-05)
**Commit Message**: core/schema: import turso_debug_assert

Two PRs merged together: one removed the import and the other added a use of the macro.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `core/schema.rs` (modified, +1/-1)
```diff
@@ -17,7 +17,6 @@ use crate::translate::expr::{
 use crate::translate::index::{resolve_index_method_parameters, resolve_sorted_columns};
 use crate::translate::planner::ROWID_STRS;
 use crate::translate::schema::type_def_uses_type;
-use crate::turso_assert;
 use crate::type_ordering::TypeOrdering;
 use crate::types::IOResultOr;
 use crate::types::StrictType;
@@ -26,6 +25,7 @@ use crate::types::{IOResult, ImmutableRecord, ImmutableRecordRef};
 use crate::util::{is_builtin_strict_type, normalize_ident};
 use crate::vdbe::affinity::Affinity;
 use crate::vdbe::CursorID;
+use crate::{turso_assert, turso_debug_assert};
 use smallvec::SmallVec;
 
 /// Simple view structure for non-materialized views
```

#### Recent Merged Pull Requests:
- **PR #13255** (2026-12-05): postgres/catalog: break the dependency on turso_core and read argument defaults (@glommer)
- **PR #13249** (2026-12-05): core/schema: import turso_debug_assert (@jussisaurio)
- **PR #13248** (2026-12-05): core/schema: find an index by name with a map (@jussisaurio)
- **PR #13241** (2026-12-05): core/schema: load indexes and views in the order of SQLite (@jussisaurio)
- **PR #13227** (2026-12-05): core/schema: hold the view column rename state in one struct (@turso-github-handyman[bot])
- **PR #13225** (2026-12-05): core: give statement entry points a root bind scope (@jussisaurio)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

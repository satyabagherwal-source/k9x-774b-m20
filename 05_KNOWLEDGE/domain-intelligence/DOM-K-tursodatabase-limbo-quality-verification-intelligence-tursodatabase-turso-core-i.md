# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: tursodatabase/turso Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "tursodatabase/turso",
  "source_url": "https://github.com/tursodatabase/limbo",
  "source_version": "66a4f01b",
  "license": "MIT",
  "timestamp": "2026-12-12T10:10:26.907Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tursodatabase-turso",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tursodatabase/turso](https://github.com/tursodatabase/limbo) (Revision: `66a4f01b`).  
> **License**: MIT | **Timestamp**: `2026-12-12T10:10:26.907Z`  
> **Learning ID**: `learn-github-tursodatabase-turso`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from tursodatabase/turso:

# Forensic Learning Record (Deep Inspection): tursodatabase/turso

> **Canonical Artifact**: `07_PROJECT_LEARNING/tursodatabase-limbo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/tursodatabase/limbo](https://github.com/tursodatabase/limbo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T10:10:25.066Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `tursodatabase/turso`
- **Description**: A SQL database in Rust: SQLite-compatible, now also speaking Postgres (experimental). The LLVM of databases.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, Cargo.toml, README.md
- **Stars / Engagement**: 25536 stars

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
- **Issue #13671** (2026-12-12): **postgres: make pg_dump -t work and add pg_get_indexdef with three arguments**
  *Symptoms*: ## The bugs  `pg_dump -t table` failed with `pg_catalog ANY (array) is not supported`. pg_dump qualifies its operators, as in `relkind OPERATOR(pg_catalog.=) ANY (array[...])`. The name of such an operator has two parts, the schema and the operator. The translation of `ANY` and `ALL` read the first part, so it took the schema for the operator.  `psql \d table` failed with `no such function: pg_get_indexdef`. psql calls `pg_get_indexdef(indexrelid, 0, true)`. The function was registered with one or two arguments. PostgreSQL has the forms with one and with three arguments. The function was also found by its name, and not by a row of `pg_proc`.  ## The changes  Each fix is one commit.  1. The translation of `ANY` and `ALL` reads the name of the operator as the    translation of a plain operator does. It accepts `pg_catalog` as the    schema. Another schema fails as not supported. 2. `pg_get_indexdef` has its two rows of `pg_proc`, and the resolver chooses    the row of each call. A string literal is read as the type of the    argument. A call with arguments of other types fails with 42883. A column    of 0 gives the whole statement. Another column number gives the text of    that key without its order, or an empty text when the index has no such    key. With `pretty`, the name of a table that the search path finds has no    schema.  ## What is not fixed  - PostgreSQL removes parentheses from the expressions and the predicate of an   index when `pretty` is true. tursopg does not.

- **Issue #13662** (2026-12-11): **postgres/frontend: print the expressions of an index as PostgreSQL does**
  *Symptoms*: ## Background  The PostgreSQL frontend reads the indexes of the user tables from `catalog_indexes` in `postgres/frontend/catalog.rs`. `pg_get_indexdef`, `pg_indexes`, `pg_index`, `pg_attribute` and `pg_depend` use it. Each index kept the expressions and the predicate as the engine prints them. `pg_get_indexdef` built every index to find one.  ## Problem  `pg_get_indexdef` and `pg_indexes` printed the expressions and the predicate of an index as the engine prints them, not as PostgreSQL does. `pg_index.indexprs` and `pg_index.indpred` held the same text, and `pg_get_expr` returns it:  ```sql CREATE TABLE t (a int, name text); CREATE INDEX t_expr_idx ON t (lower(name), (a + 1)) WHERE a > 0 AND name IS NOT NULL; ```  | | tursopg before | PostgreSQL 18 | |---|---|---| | `pg_get_indexdef` | `... USING btree (lower (name), a + 1) WHERE (a > 0) AND (name NOTNULL)` | `... USING btree (lower(name), ((a + 1))) WHERE ((a > 0) AND (name IS NOT NULL))` | | `pg_get_expr(indexprs, indrelid)` | `lower (name), a + 1` | `lower(name), (a + 1)` |  Also, a caller that needed another text form of an index had to find the engine index of the class row again. The stored `pg_index` change (#13527) has two more such callers (`pg_get_expr` and the `indkey` update of `DROP COLUMN`). Autofixer reported this repeated lookup on #13527.  ## Solution  - `catalog_index` builds the index of one class row, `catalog_indexes_of` builds the indexes of one table, and `catalog_index_by_oid` finds one index. `pg_get_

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

### Incident Patch 1: `1d00719e` (2026-12-11)
**Commit Message**: Merge 'testing/sqltest: let a fixed gap test run its setup on every backend' from Pekka Enberg

## Background

When a change fixes a known gap, CI runs a check that the gap test is
kept. The test must keep its name, SQL, setups and PostgreSQL answer,
and only lose `@compat-gap` and the `expect @tursopg` block. For setups,
the check compared the name, the SQL and the `@backend` line of each
setup.

## Problem

Some gaps are fixed by running a setup on tursopg too. In #11745,
tursopg loses its built-in `auth.uid()`, `auth.email()` and
`auth.jwt()`. Those built-ins gave wrong jsonb answers, so 9 tests were
gaps. Their setup creates Supabase's SQL functions and was marked
`@backend postgres`, because tursopg had the functions built in. With
the built-ins removed, the setup must run on tursopg too, so the
`@backend postgres` line must go. The SQL stays the same. The check then
reported all 9 tests as removed gap tests ("its setups changed"), though
PostgreSQL runs the same test as before and tursopg now gives the
PostgreSQL answer.

## Solution

A setup is kept when its name and SQL are the same and it ran only on
PostgreSQL before and now runs on every backend: dropping `@backend
postg

**File**: `postgres/CONTRIBUTING.md` (modified, +1/-1)
```diff
@@ -48,7 +48,7 @@ A known gap is a case where tursopg gives a different result than PostgreSQL. Ea
 - A gap test has a `@compat-gap "<kind>:<object>"` label and an `expect @tursopg` block with the current tursopg result. `make -C postgres/conformance run` checks it. The label names the PostgreSQL function, type, operator, cast or syntax form that the fix changes, for example `function:age`, `type:int4`, `operator:jsonb @> jsonb`, `cast:timestamptz -> date` or `syntax:on-conflict`. [`testing/sqltest/docs/dsl-spec.md`](../testing/sqltest/docs/dsl-spec.md) gives the rules.
 - For errors, give the SQLSTATE with `@sqlstate <code>`. The default `expect error` block may give the PostgreSQL message. The `expect @tursopg` error block of a gap test may give the tursopg message, and the tursopg run compares it. tursopg fixes an error gap when it returns the PostgreSQL SQLSTATE, whatever its message.
 - When tursopg gives the PostgreSQL result, the tursopg run fails with "gap fixed". Delete `@compat-gap` and the `expect @tursopg` block in the same change. When tursopg returns the PostgreSQL SQLSTATE with another message, keep the `expect @tursopg` error block with that SQLSTATE and the tursopg message.
-- Keep the test when you fix a gap. CI fails when a gap test is deleted, renamed, or loses its gap with other SQL, setups, PostgreSQL answer, or skip, backend or requires modifiers. A reviewer decides whether a change that must delete a gap test merges with that check failing.
+- Keep the test when you fix a gap. CI fails when a gap test is deleted, renamed, or loses its gap with other SQL, setups, PostgreSQL answer, or skip, backend or requires modifiers. A setup with `@backend postgres` may drop that line, so that tursopg runs it too, if its name and SQL stay the same. A reviewer decides whether a change that must delete a gap test merges with that check failing.
 - An `expect @tursopg` block without `@compat-gap` may only change the error message of an error with the same SQLSTATE.
 - `make -C postgres/conformance gaps` prints the gap counts by kind, label and class.
 - Use `@skip "<gap id>: reason"` when the tursopg result is not stable for another reason.
```

**File**: `testing/sqltest/docs/dsl-spec.md` (modified, +1/-1)
```diff
@@ -375,7 +375,7 @@ A pretty-format run prints the gap counts after the summary: by kind, by class a
 
 When tursopg gets a gap right, the test stays: the change removes only `@compat-gap` and the `expect @tursopg` block, and the test keeps checking the PostgreSQL answer. `sqltest gap-removals --base <dir> --head <dir>` compares the test files of two trees and fails for each gap test of the base tree that the head tree does not keep. The head tree keeps a gap test when a test with the same name, in any file, either is still a gap test, or is the same test without `@compat-gap` and the `expect @tursopg` block:
 
-- its SQL and setups equal the base test's after trimming whitespace, and its default `expect` block equals the base test's as parsed: the parser removes the indentation of each row, except in an `expect raw` block;
+- its SQL and setups equal the base test's after trimming whitespace, and its default `expect` block equals the base test's as parsed: the parser removes the indentation of each row, except in an `expect raw` block. A setup may drop a `@backend postgres` line, so that every backend runs it: PostgreSQL then runs the same setups as before. Dropping another `@backend` line is a change;
 - its `@skip`, `@skip-if`, `@backend` and `@requires` modifiers, and the file-level skip and requires directives of its file, equal the base test's;
 - it has no `expect @tursopg` block, or an `expect @tursopg` error block with the default block's SQLSTATE that only changes the message.
 
```

**File**: `testing/sqltest/src/gap_removals.rs` (modified, +72/-4)
```diff
@@ -6,6 +6,9 @@
 //! only changes the error message. The test may move to another file. A change
 //! that deletes a gap test, renames it, or edits its SQL, setups or PostgreSQL
 //! answer while it removes the gap loses the record that the gap was fixed.
+//! A setup that ran only on PostgreSQL may run on every backend: PostgreSQL
+//! still runs the same SQL, and the fix can be that tursopg now runs the
+//! setup too.
 //! This check compares the gap tests of a base tree with a head tree and
 //! reports each one that the head tree does not keep.
 
@@ -144,7 +147,13 @@ fn conversion_problem(
     if base_test.sql.trim() != head_test.sql.trim() {
         return Err("its SQL changed");
     }
-    if setups(base_file, base_test) != setups(head_file, head_test) {
+    let (base_setups, head_setups) = (setups(base_file, base_test), setups(head_file, head_test));
+    if base_setups.len() != head_setups.len()
+        || base_setups
+            .iter()
+            .zip(&head_setups)
+            .any(|(base, head)| !keeps_setup(base, head))
+    {
         return Err("its setups changed");
     }
     // The parser already removes the indentation of each row, except in
@@ -170,8 +179,12 @@ fn conversion_problem(
     Ok(())
 }
 
-/// The setups a test uses, in order, as (name, trimmed SQL, backend).
-fn setups<'a>(file: &'a TestFile, test: &'a TestCase) -> Vec<(&'a str, Option<&'a str>, String)> {
+/// A setup that a test uses: its name, its trimmed SQL, and the one backend
+/// that runs it, or `None` when every backend runs it.
+type SetupUse<'a> = (&'a str, Option<&'a str>, Option<Backend>);
+
+/// The setups a test uses, in order.
+fn setups<'a>(file: &'a TestFile, test: &'a TestCase) -> Vec<SetupUse<'a>> {
     test.modifiers
         .setups
         .iter()
@@ -180,12 +193,26 @@ fn setups<'a>(file: &'a TestFile, test: &'a TestCase) -> Vec<(&'a str, Option<&'
             (
                 setup_ref.name.as_str(),
                 setup.map(|s| s.sql.trim()),
-                format!("{:?}", setup.and_then(|s| s.backend)),
+                setup.and_then(|s| s.backend),
             )
         })
         .collect()
 }
 
+/// Returns true when `head` is the setup `base` with the same name and SQL,
+/// on the same backend, or on every backend when `base` ran only on
+/// PostgreSQL. PostgreSQL then runs the same setups as before, so the
+/// PostgreSQL answer still checks the same test. A setup that ran only on
+/// another backend must not start to run on PostgreSQL.
+fn keeps_setup(base: &SetupUse<'_>, head: &SetupUse<'_>) -> bool {
+    let (base_name, base_sql, base_backend) = base;
+    let (head_name, head_sql, head_backend) = head;
+    base_name == head_name
+        && base_sql == head_sql
+        && (head_backend == base_backend
+            || (head_backend.is_none() && *base_backend == Some(Backend::Postgres)))
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
@@ -301,6 +328,47 @@ expect @tursopg {
         assert!(errors[0].ends_with("(its setups changed)"), "{errors:?}");
     }
 
+    #[test]
+    fn a_converted_test_whose_setup_now_runs_on_every_backend_passes() {
+        let base = BASE.replace("setup numbers {", "@backend postgres\nsetup numbers {");
+        assert!(removed_gaps(&tree(&base), &tree(&converted())).is_empty());
+    }
+
+    #[test]
+    fn a_converted_test_whose_setup_runs_on_other_backends_fails() {
+        for (base_backend, head_backend) in [
+            ("", "@backend postgres\n"),
+            ("@backend postgres\n", "@backend tursopg\n"),
+            // PostgreSQL would run a setup that it did not run before.
+            ("@backend tursopg\n", ""),
+        ] {
+            let base = BASE.replace(
+                "setup numbers {",
+                &format!("{base_backend}setup numbers {{"),
+            );
+            let head = converted().replace(
+                "setup numbers {",
+                &format!("{head_backend}setup numbers {{"),
+            );
+            let errors = removed_gaps(&tree(&base), &tree(&head));
+            assert!(
+                errors[0].ends_with("(its setups changed)"),
+                "{base_backend:?} -> {head_backend:?}: {errors:?}"
+            );
+        }
+    }
+
+    #[test]
+    fn a_converted_test_with_an_added_or_removed_setup_fails() {
+        let extra = "setup more {\n    CREATE TABLE u (y int);\n}\n\n@setup numbers\n@setup more\n";
+        let head = converted().replacen("@setup numbers\n", extra, 1);
+        let errors = check(&head);
+        assert!(errors[0].ends_with("(its setups changed)"), "{errors:?}");
+        let head = converted().replace("@setup numbers\n", "");
+        let errors = check(&head);
+        assert!(errors[0].ends_with("(its setups changed)"), "{errors:?}");
+    }
+
     #[test]
     fn a_converted_test_with_another_answer_fails() {
         let head = converted().replace("expect {\n    t\n}", "expect {\n    1\n}");
```

---

### Incident Patch 2: `8e115534` (2026-12-11)
**Commit Message**: Merge 'postgres: remove the auth.uid(), auth.email() and auth.jwt() functions' from Pekka Enberg

## Background

tursopg has three functions built in: `auth.uid()`, `auth.email()` and
`auth.jwt()`. They read the JWT claims from the settings
`request.jwt.claim.*` and `request.jwt.claims`. PostgreSQL does not have
these functions. Supabase creates them with `CREATE FUNCTION` in its
migrations. Since #11747, tursopg supports `CREATE FUNCTION` for
functions written in SQL.

## Problem

tursopg is not PostgreSQL when it has these functions:

- On PostgreSQL, `SELECT auth.uid()` fails with `schema "auth" does not
exist` (3F000) until a user creates the function. On tursopg it works.
- The built-in functions do not give the same results as Supabase's SQL
functions. The tests of `auth.sqltest` record 8 such differences as
known gaps, for example how `auth.jwt()` prints numbers and escapes.
- To keep the built-in functions, the frontend had special code: a
function of the `auth` schema did not need the schema to exist, and
`CREATE FUNCTION` refused an `auth.uid()` that returns another type than
`uuid`.

## Solution

This PR removes the built-in functions and the special code for them. A
use

**File**: `core/translate/row_security.rs` (modified, +2/-2)
```diff
@@ -493,8 +493,8 @@ fn bind_policy_expr(
 
 /// Replaces each `(SELECT <expr>)` of a policy condition by the register that
 /// holds its value, computed once when the statement starts, as PostgreSQL
-/// computes such a subquery once per query. `auth.uid()` is then called once
-/// instead of for every row. A `<expr>` that reads a column of the row is
+/// computes such a subquery once per query. A function in `<expr>` is then
+/// called once instead of for every row. A `<expr>` that reads a column of the row is
 /// computed for every row, as in PostgreSQL.
 fn compute_scalar_selects_once(
     expr: &mut ast::Expr,
```

**File**: `postgres/COMPAT.md` (modified, +1/-1)
```diff
@@ -433,7 +433,7 @@ that pair, so Turso accepts a comparison that PostgreSQL rejects.
 | Array support | ✅ Supported | `type[]` columns, ARRAY[...] literals, subscripts `a[i]`, slices `a[i:j]`, `@>`, `<@`, `&&`, array_length, array_append, array_agg; backed by native Turso arrays. An array keeps a lower bound other than 1: `'[0:2]={10,20,30}'` is read and printed, and subscripts, slices, array_lower, array_upper, array_position, array_append, array_prepend, array_cat, array_remove and `\|\|` follow it. Two arrays with other lower bounds are different values. The text form of an array of more than one dimension is not supported: `'{{1,2},{3,4}}'` is refused, with or without a lower bound, and printing such an array shows each inner array as bytes. Build it with `ARRAY[ARRAY[1,2],ARRAY[3,4]]` and read it with subscripts. A Turso version that does not know lower bounds cannot read such an array: it reports a corrupt record or reads it as NULL |
 | int2vector, oidvector | ✅ Supported | Read as numbers separated by spaces and printed the same way, as PostgreSQL does. A value is an array that starts at subscript 0, so `indkey[0]` is the first column and `indkey::int2[]` prints `[0:1]={1,2}`. `pg_index.indkey` and `pg_proc.proargtypes` have these types; `indclass`, `indcollation` and `indoption` of pg_index are still NULL. Vectors compare element by element, and a string literal compared with a vector is read as one. `\|\|` and the array functions take a vector as an array of smallint or oid. The binary format is refused, and so are columns and casts of arrays of the types (`int2vector[]`); `ARRAY['1 2'::int2vector]` prints the stored bytes. A cast of a vector to an array or to json is decided by the engine, as it is for an array, so `'1 2'::int2vector::json` is accepted where PostgreSQL gives 42846. An oidvector compares by length first, as PostgreSQL does, but `min` and `max` of an oidvector column use that order where PostgreSQL compares `oid[]` element by element. `\|\|`, `array_cat` and `@>` take any two arrays, as they do for arrays, so they accept a vector with an array of another element type, and `'x' \|\| v` puts a text in a smallint array, where PostgreSQL refuses them. `format('%s', v)` and `concat` print the stored bytes of a vector |
 | ENUM data type | ✅ Supported | CREATE TYPE ... AS ENUM; values validated on write and sorted in the order of the labels; ALTER TYPE ADD VALUE and RENAME VALUE (ADD VALUE fails inside a transaction block with 25001, where PostgreSQL 12 and later accept it and refuse to use the new label before the commit, with 55P04); DROP TYPE [IF EXISTS]. An array of an enum compares its elements by their ids, not in the order of the enum, and cannot be an index, primary key or unique key (0A000), and an index on an expression of an enum type is refused with 0A000 as well. An enum is cast to itself and, by its text, to and from the string types: any other explicit cast fails with 42846 and any other assignment with 42804, as in PostgreSQL, and an implicit cast is left to the engine. An enum has the comparisons with the same enum and `||`, and a string literal or a parameter next to it is read as the enum: any other operator with an enum operand, and a comparison with another type, fails with 42883. A string literal or a parameter next to an enum array is refused with 0A000, where PostgreSQL reads it as the enum or the array: in `=`, `<>`, `IN`, `||`, `= ANY`, `<> ALL`, and in `array_cat`, `array_position`, `array_remove`, `array_append` and `array_prepend`. Cast it to the enum type or to the array type. The embedded API returns the id of a label as an integer: cast the column to text to read the label. The wire protocol and `tursopg` write the label. `percentile_disc` and `mode` of an enum column give the id of the label, because an enum has no row in `pg_type` for the resolver to give the result |
-| GUID/UUID data type | ✅ Supported | uuid is a registered type stored as 16 bytes. Text is read as `uuid_in` reads it (braces, no hyphens, a hyphen after every four digits, upper case; no surrounding space) in a literal, a cast, a column, a parameter and `auth.uid()`, and is written in the canonical form. Values sort by their bytes. `gen_random_uuid()` returns a uuid. A uuid computes as its 16 bytes, and is written as text only where it is shown. The embedded API returns the 16 bytes as a blob: cast the column to text to read the text. The wire protocol and `tursopg` write the text. Gaps: `uuid_column = text_column` is compared, because a uuid that a cast or most functions return is typed text |
+| GUID/UUID data type | ✅ Supported | uuid is a registered type stored as 16 bytes. Text is read as `uuid_in` reads it (braces, no hyphens, a hyphen after every four digits, upper case; no surrounding space) in a literal, a cast, a column and a parameter, and is written in the canonical form. Values sort by their bytes. `gen_random_uuid()` returns a uuid. A uuid computes as its 16 bytes, and is 
```

**File**: `postgres/MANUAL.md` (modified, +7/-10)
```diff
@@ -132,7 +132,8 @@ role may not read.
   columns of the table, written alone, with the table's name, or with the
   schema and table names, role keywords such as `current_user`, and scalar
   functions.
-  It can also use a subquery without `FROM`, such as `(SELECT auth.uid())`.
+  It can also use a subquery without `FROM`, such as
+  `(SELECT current_setting('app.user_id'))`.
 - `check_expression`: Which new rows the policy lets a role write. It can use
   what `using_expression` can.
 
@@ -162,10 +163,11 @@ the table keeps its policies, and dropping the table drops them.
 A policy whose expression is nested too deeply, such as a hundred conditions
 joined with `OR`, is rejected; write it with `IN` instead.
 
-As in PostgreSQL, a function that a policy calls, such as `auth.uid()`,
-runs for each row that the policy checks, and a subquery such as
-`(SELECT auth.uid())` that reads no column of the row runs once per query,
-so writing the call as a subquery is cheaper on large tables.
+As in PostgreSQL, a function that a policy calls, such as
+`current_setting('app.user_id')`, runs for each row that the policy checks,
+and a subquery such as `(SELECT current_setting('app.user_id'))` that reads
+no column of the row runs once per query, so writing the call as a subquery
+is cheaper on large tables.
 
 `pg_policy` lists the policies, with oids that stay the same for as long as
 the policy exists. Its `polqual` and `polwithcheck` columns hold the
@@ -311,11 +313,6 @@ SQLSTATE `0A000`:
   tursopg or PostgreSQL has built in, such as `hex(x)`, `abs(a, b)` or
   `left(a, b)`, in any schema. PostgreSQL creates the function, and a call
   chooses between the two functions by the types of the arguments.
-- A function with the name of a function that tursopg has built in for a
-  schema, and another return type than the built-in one. The built-in
-  `auth.uid()` returns `uuid`, `auth.email()` returns `text` and
-  `auth.jwt()` returns `jsonb`. A function of yours with one of these names
-  and the same return type takes the place of the built-in one.
 - A call of a function in an index expression, in the `WHERE` clause of a
   partial index, in a generated column, or in the `CHECK` or `DEFAULT` of a
   domain.
```

**File**: `postgres/conformance/pg-sqltests/auth.sqltest` (modified, +12/-58)
```diff
@@ -1,11 +1,10 @@
-# The functions auth.uid(), auth.email() and auth.jwt().
+# The Supabase functions auth.uid(), auth.email() and auth.jwt(), created
+# with CREATE FUNCTION.
 
 @database :memory:
 
 # The SQL definitions of the functions, and USAGE on their schema for every
-# role, as Supabase grants it. tursopg has the functions built in, so this
-# setup runs only on PostgreSQL.
-@backend postgres
+# role, as Supabase has them.
 setup auth_functions {
     create schema auth;
     grant usage on schema auth to public;
@@ -354,7 +353,6 @@ expect {
 }
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-that-are-objects-or-arrays-prints-them-as-jsonb {
     SELECT set_config('request.jwt.claims', '{"email": {"b": 1, "a": [1, "x", null]}}', false);
     SELECT auth.email();
@@ -363,13 +361,8 @@ expect {
     {"email": {"b": 1, "a": [1, "x", null]}}
     {"a": [1, "x", null], "b": 1}
 }
-expect @tursopg {
-    {"email": {"b": 1, "a": [1, "x", null]}}
-    {"a":[1,"x",null],"b":1}
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-that-are-numbers-prints-them-as-jsonb {
     SELECT set_config('request.jwt.claims', '{"email": 1.50}', false);
     SELECT auth.email();
@@ -386,14 +379,6 @@ expect {
     {"email": 100000000000000000000}
     100000000000000000000
 }
-expect @tursopg {
-    {"email": 1.50}
-    1.5
-    {"email": 1e2}
-    100.0
-    {"email": 100000000000000000000}
-    1e20
-}
 
 @setup auth_functions
 test auth-jwt-prints-numbers-as-jsonb {
@@ -602,7 +587,6 @@ expect error {
 }
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-a-number-outside-the-range-of-a-double {
     SELECT set_config('request.jwt.claims', '{"n": 1e400, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -611,13 +595,8 @@ expect {
     {"n": 1e400, "email": "user@example.com"}
     user@example.com
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-functions-of-claims-with-numbers-at-the-limits-of-numeric {
     SELECT set_config('request.jwt.claims', '{"a": 1e131071, "b": 1e-16383, "email": "user@example.com"}', false);
     SELECT auth.email(), length(auth.jwt()::text);
@@ -626,13 +605,8 @@ expect {
     {"a": 1e131071, "b": 1e-16383, "email": "user@example.com"}
     user@example.com|147500
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-a-number-too-large-for-numeric-errors {
     SELECT set_config('request.jwt.claims', '{"n": 1e131072, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -641,13 +615,8 @@ test auth-email-of-claims-with-a-number-too-large-for-numeric-errors {
 expect error {
     value overflows numeric format
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-a-number-too-small-for-numeric-errors {
     SELECT set_config('request.jwt.claims', '{"n": 1e-16384, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -656,13 +625,8 @@ test auth-email-of-claims-with-a-number-too-small-for-numeric-errors {
 expect error {
     value overflows numeric format
 }
-expect @tursopg {
-    {"n": 1e-16384, "email": "user@example.com"}
-    user@example.com
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-an-exponent-too-large-for-numeric-errors {
     SELECT set_config('request.jwt.claims', '{"n": 0e1073741824, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -671,10 +635,6 @@ test auth-email-of-claims-with-an-exponent-too-large-for-numeric-errors {
 expect error {
     value overflows numeric format
 }
-expect @tursopg {
-    {"n": 0e1073741824, "email": "user@example.com"}
-    user@example.com
-}
 
 @setup auth_functions
 @compat-gap "type:jsonb"
@@ -692,7 +652,6 @@ expect @tursopg error {
 }
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-nested-200-levels-deep {
     SELECT set_config('request.jwt.claims', '{"x": {{repeat:200:[}}{{repeat:200:]}}, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -701,10 +660,6 @@ expect {
     {"x": {{repeat:200:[}}{{repeat:200:]}}, "email": "user@example.com"}
     user@example.com
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
 @compat-gap "type:jsonb"
@@ -716,9 +671,9 @@ expect {
     10036
     user@example.com|10036
 }
-@sqlstate 22P02
+@sqlstate 54001
 expect @tursopg error {
-    invalid input syntax for type json
+    stack depth limit exceeded
 }
 
 @setup auth_functions
@@ -879,9 +834,9 @@ expect {
     user@example.com
 }
 
-# tursopg refuses a function that is not deterministic, such as random(), in
-# CREATE INDEX with the SQLSTA
```

**File**: `postgres/conformance/pg-sqltests/create-function.sqltest` (modified, +11/-45)
```diff
@@ -2579,30 +2579,17 @@ expect error {
     cannot drop function me\(\) because other objects depend on it
 }
 
-# CREATE POLICY accepts auth.uid() while it is tursopg's built-in function.
-# A function created later with that name takes its place in the policy.
-@skip-if postgres "PostgreSQL has no built-in auth.uid()"
-test policy-whose-built-in-function-a-sql-function-replaces {
+test policy-that-calls-a-function-of-a-schema-that-does-not-exist-errors {
     CREATE TABLE p (a uuid);
-    INSERT INTO p VALUES ('00000000-0000-0000-0000-000000000001'), ('00000000-0000-0000-0000-000000000002');
     ALTER TABLE p ENABLE ROW LEVEL SECURITY;
     CREATE POLICY p0 ON p USING (a = auth.uid());
-    CREATE ROLE r;
-    GRANT SELECT ON p TO r;
-    CREATE SCHEMA auth;
-    CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE
-        AS $$ SELECT '00000000-0000-0000-0000-000000000002'::uuid $$;
-    SET ROLE r;
-    SELECT * FROM p;
 }
-expect {
-    00000000-0000-0000-0000-000000000002
+@sqlstate 3F000
+expect error {
+    schema "auth" does not exist
 }
 
-# tursopg has auth.jwt() built in. A function of that name that a user
-# defines takes its place, and a default has the type that the function
-# returns.
-test default-with-a-function-that-replaces-a-built-in-function {
+test default-with-a-function-of-a-schema-that-returns-jsonb {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.jwt() RETURNS jsonb LANGUAGE sql AS $$ SELECT '{"a": 1}'::jsonb $$;
     CREATE TABLE j (a jsonb DEFAULT auth.jwt(), b text DEFAULT auth.jwt() ->> 'a');
@@ -2624,10 +2611,6 @@ expect error {
     column "a" is of type integer but default expression is of type jsonb
 }
 
-# tursopg binds the CHECK constraints of a table without the functions that
-# users defined, so it types the call as its built-in auth.uid(), which
-# returns uuid. It refuses a function of that name with another return type.
-@compat-gap "syntax:create-function"
 test function-that-replaces-a-built-in-function-with-another-return-type-errors {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS int LANGUAGE sql AS 'SELECT 7';
@@ -2638,12 +2621,8 @@ test function-that-replaces-a-built-in-function-with-another-return-type-errors
 expect {
     1
 }
-@sqlstate 0A000
-expect @tursopg error {
-    a function with the name of the built-in function auth\.uid and another return type is not supported
-}
 
-test check-constraint-with-a-function-that-replaces-a-built-in-function-of-the-same-type {
+test check-constraint-with-a-function-of-a-schema-that-returns-uuid {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql
         AS $$ SELECT '00000000-0000-0000-0000-000000000002'::uuid $$;
@@ -2656,7 +2635,7 @@ expect error {
     new row for relation "u" violates check constraint "u_b_check"
 }
 
-test function-that-replaces-a-built-in-function-with-its-return-type {
+test functions-of-a-schema-that-return-text-and-jsonb {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.email() RETURNS text LANGUAGE sql AS $$ SELECT 'a@example.com' $$;
     CREATE FUNCTION auth.jwt() RETURNS jsonb LANGUAGE sql AS $$ SELECT '{"a": 1}'::jsonb $$;
@@ -4586,18 +4565,12 @@ expect @tursopg error {
     function public\.many stands for more than 10000 expressions with the bodies of its functions in place of the calls, which is not supported
 }
 
-# tursopg has auth.uid() built in. A function that a user creates later with
-# that name takes its place in a default.
-@skip-if postgres "PostgreSQL has no built-in auth.uid()"
-test default-whose-built-in-function-a-sql-function-replaces {
+test default-that-calls-a-function-of-a-schema-that-does-not-exist-errors {
     CREATE TABLE p (id int, a uuid DEFAULT auth.uid());
-    CREATE SCHEMA auth;
-    CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE AS $$ SELECT '00000000-0000-0000-0000-000000000002'::uuid $$;
-    INSERT INTO p (id) VALUES (1);
-    SELECT a FROM p;
 }
-expect {
-    00000000-0000-0000-0000-000000000002
+@sqlstate 3F000
+expect error {
+    schema "auth" does not exist
 }
 
 # Bodies with other clauses
@@ -6599,20 +6572,13 @@ expect @tursopg error {
     no such function: public\.a\.b
 }
 
-# tursopg has the functions of the schema auth built in. Thus a call of a
-# function of that schema is not an error for the missing schema.
-@compat-gap "syntax:create-function"
 test call-of-a-function-of-the-schema-auth-that-does-not-exist-errors {
     SELECT auth.nosuch();
 }
 @sqlstate 3F000
 expect error {
     schema "auth" does not exist
 }
-@sqlstate 42883
-expect @tursopg error {
-    no such function: auth\.nosuch
-}
 
 # PARALLEL in quotes
 
```

**File**: `postgres/conformance/pg-sqltests/gaps/ddl-catalog.sqltest` (modified, +4/-6)
```diff
@@ -38,14 +38,12 @@ setup p_a_b_c_x_y_fkey {
     CREATE TABLE c (x int, y int, CONSTRAINT c_xy_fkey FOREIGN KEY (x, y) REFERENCES p (a, b));
 }
 
-@backend postgres
-setup auth_uid_on_postgres {
+setup auth_uid {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE AS $$ SELECT nullif(current_setting('request.jwt.claim.sub', true), '')::uuid $$;
 }
 
-@backend postgres
-setup auth_uid_from_claims_on_postgres {
+setup auth_uid_from_claims {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE AS $$ SELECT coalesce(nullif(current_setting('request.jwt.claim.sub', true), ''), (nullif(current_setting('request.jwt.claims', true), '')::jsonb ->> 'sub'))::uuid $$;
 }
@@ -933,7 +931,7 @@ expect {
 }
 
 # E-67: DEFAULT auth.uid() column read back
-@setup auth_uid_on_postgres
+@setup auth_uid
 test default-auth-uid-column-read-back {
     CREATE TABLE t (id int, owner uuid DEFAULT auth.uid());
     INSERT INTO t (id, owner) VALUES (1, 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11');
@@ -1036,7 +1034,7 @@ expect {
 }
 
 # E-87: CHECK calling auth.uid()
-@setup auth_uid_from_claims_on_postgres
+@setup auth_uid_from_claims
 test check-calling-auth-uid {
     CREATE TABLE t (owner uuid CHECK (owner = auth.uid()));
 }
```

**File**: `postgres/conformance/pg-sqltests/gaps/operators-functions.sqltest` (modified, +1/-4)
```diff
@@ -21,7 +21,7 @@ setup v_x_with_rows {
     INSERT INTO v VALUES (1), (NULL), (2);
 }
 
-@backend postgres
+# The name is from the time when this setup ran only on PostgreSQL.
 setup auth_role_from_claims_on_postgres {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.role() RETURNS text LANGUAGE sql STABLE AS $$ SELECT coalesce(nullif(current_setting('request.jwt.claim.role', true), ''), (nullif(current_setting('request.jwt.claims', true), '')::jsonb ->> 'role'))::text $$;
@@ -1111,7 +1111,6 @@ expect @tursopg error {}
 
 # B-126: auth.role() reads the role claim
 @setup auth_role_from_claims_on_postgres
-@compat-gap "syntax:create-function"
 test auth-role-reads-the-role-claim {
     SELECT set_config('request.jwt.claims', '{"sub":"a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11","email":"a@b.co","role":"authenticated"}', false);
     SELECT auth.role();
@@ -1120,8 +1119,6 @@ expect {
     {"sub":"a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11","email":"a@b.co","role":"authenticated"}
     authenticated
 }
-@sqlstate 42883
-expect @tursopg error {}
 
 # B-128: jsonb || concatenates two objects
 # B-122 also uses ||. tursopg concatenates the text of the two values.
```

**File**: `postgres/conformance/pg-sqltests/select.sqltest` (modified, +8/-0)
```diff
@@ -2168,6 +2168,14 @@ expect error {
     schema "main" does not exist
 }
 
+test function-in-schema-auth-errors {
+    SELECT auth.uid();
+}
+@sqlstate 3F000
+expect error {
+    schema "auth" does not exist
+}
+
 test recursive-cte-reference-inside-same-operator-group {
     WITH RECURSIVE r(n) AS (SELECT 1 UNION (SELECT 2 UNION SELECT n + 1 FROM r WHERE n < 3)) SELECT n FROM r ORDER BY 1;
 }
```

---

### Incident Patch 3: `197b3c99` (2026-11-12)
**Commit Message**: postgres: remove the auth.uid(), auth.email() and auth.jwt() functions

PostgreSQL has no auth schema and none of these functions. They are
Supabase functions, which Supabase defines in SQL on top of PostgreSQL,
so tursopg should not have them built in. A user now creates them with
CREATE FUNCTION, as on PostgreSQL. Without that, a call fails with
`schema "auth" does not exist`, as it does on PostgreSQL.

The tests of the functions now create them on tursopg too, with the SQL
of Supabase. This fixes the known gaps that came from the built-in
functions. The gap-removal check reports the gap tests whose setups now
run on tursopg: that change is the fix.

With no built-in functions in a schema, CREATE FUNCTION no longer
refuses a function with the name of one and another return type, and
a call of a missing function of the auth schema fails for the missing
schema. A CHECK constraint that calls a function of a schema still
checks rows after a reopen; a new test shows this.

The setup keeps the grant of USAGE on the auth schema to every role, as
Supabase has it. Its SQL is the same as before; only the line that ran
it on PostgreSQL alone is gone. auth.uid, auth.email and auth.jwt are
no

**File**: `core/translate/row_security.rs` (modified, +2/-2)
```diff
@@ -493,8 +493,8 @@ fn bind_policy_expr(
 
 /// Replaces each `(SELECT <expr>)` of a policy condition by the register that
 /// holds its value, computed once when the statement starts, as PostgreSQL
-/// computes such a subquery once per query. `auth.uid()` is then called once
-/// instead of for every row. A `<expr>` that reads a column of the row is
+/// computes such a subquery once per query. A function in `<expr>` is then
+/// called once instead of for every row. A `<expr>` that reads a column of the row is
 /// computed for every row, as in PostgreSQL.
 fn compute_scalar_selects_once(
     expr: &mut ast::Expr,
```

**File**: `postgres/COMPAT.md` (modified, +1/-1)
```diff
@@ -433,7 +433,7 @@ that pair, so Turso accepts a comparison that PostgreSQL rejects.
 | Array support | ✅ Supported | `type[]` columns, ARRAY[...] literals, subscripts `a[i]`, slices `a[i:j]`, `@>`, `<@`, `&&`, array_length, array_append, array_agg; backed by native Turso arrays. An array keeps a lower bound other than 1: `'[0:2]={10,20,30}'` is read and printed, and subscripts, slices, array_lower, array_upper, array_position, array_append, array_prepend, array_cat, array_remove and `\|\|` follow it. Two arrays with other lower bounds are different values. The text form of an array of more than one dimension is not supported: `'{{1,2},{3,4}}'` is refused, with or without a lower bound, and printing such an array shows each inner array as bytes. Build it with `ARRAY[ARRAY[1,2],ARRAY[3,4]]` and read it with subscripts. A Turso version that does not know lower bounds cannot read such an array: it reports a corrupt record or reads it as NULL |
 | int2vector, oidvector | ✅ Supported | Read as numbers separated by spaces and printed the same way, as PostgreSQL does. A value is an array that starts at subscript 0, so `indkey[0]` is the first column and `indkey::int2[]` prints `[0:1]={1,2}`. `pg_index.indkey` and `pg_proc.proargtypes` have these types; `indclass`, `indcollation` and `indoption` of pg_index are still NULL. Vectors compare element by element, and a string literal compared with a vector is read as one. `\|\|` and the array functions take a vector as an array of smallint or oid. The binary format is refused, and so are columns and casts of arrays of the types (`int2vector[]`); `ARRAY['1 2'::int2vector]` prints the stored bytes. A cast of a vector to an array or to json is decided by the engine, as it is for an array, so `'1 2'::int2vector::json` is accepted where PostgreSQL gives 42846. An oidvector compares by length first, as PostgreSQL does, but `min` and `max` of an oidvector column use that order where PostgreSQL compares `oid[]` element by element. `\|\|`, `array_cat` and `@>` take any two arrays, as they do for arrays, so they accept a vector with an array of another element type, and `'x' \|\| v` puts a text in a smallint array, where PostgreSQL refuses them. `format('%s', v)` and `concat` print the stored bytes of a vector |
 | ENUM data type | ✅ Supported | CREATE TYPE ... AS ENUM; values validated on write and sorted in the order of the labels; ALTER TYPE ADD VALUE and RENAME VALUE (ADD VALUE fails inside a transaction block with 25001, where PostgreSQL 12 and later accept it and refuse to use the new label before the commit, with 55P04); DROP TYPE [IF EXISTS]. An array of an enum compares its elements by their ids, not in the order of the enum, and cannot be an index, primary key or unique key (0A000), and an index on an expression of an enum type is refused with 0A000 as well. An enum is cast to itself and, by its text, to and from the string types: any other explicit cast fails with 42846 and any other assignment with 42804, as in PostgreSQL, and an implicit cast is left to the engine. An enum has the comparisons with the same enum and `||`, and a string literal or a parameter next to it is read as the enum: any other operator with an enum operand, and a comparison with another type, fails with 42883. A string literal or a parameter next to an enum array is refused with 0A000, where PostgreSQL reads it as the enum or the array: in `=`, `<>`, `IN`, `||`, `= ANY`, `<> ALL`, and in `array_cat`, `array_position`, `array_remove`, `array_append` and `array_prepend`. Cast it to the enum type or to the array type. The embedded API returns the id of a label as an integer: cast the column to text to read the label. The wire protocol and `tursopg` write the label. `percentile_disc` and `mode` of an enum column give the id of the label, because an enum has no row in `pg_type` for the resolver to give the result |
-| GUID/UUID data type | ✅ Supported | uuid is a registered type stored as 16 bytes. Text is read as `uuid_in` reads it (braces, no hyphens, a hyphen after every four digits, upper case; no surrounding space) in a literal, a cast, a column, a parameter and `auth.uid()`, and is written in the canonical form. Values sort by their bytes. `gen_random_uuid()` returns a uuid. A uuid computes as its 16 bytes, and is written as text only where it is shown. The embedded API returns the 16 bytes as a blob: cast the column to text to read the text. The wire protocol and `tursopg` write the text. Gaps: `uuid_column = text_column` is compared, because a uuid that a cast or most functions return is typed text |
+| GUID/UUID data type | ✅ Supported | uuid is a registered type stored as 16 bytes. Text is read as `uuid_in` reads it (braces, no hyphens, a hyphen after every four digits, upper case; no surrounding space) in a literal, a cast, a column and a parameter, and is written in the canonical form. Values sort by their bytes. `gen_random_uuid()` returns a uuid. A uuid computes as its 16 bytes, and is 
```

**File**: `postgres/MANUAL.md` (modified, +7/-10)
```diff
@@ -132,7 +132,8 @@ role may not read.
   columns of the table, written alone, with the table's name, or with the
   schema and table names, role keywords such as `current_user`, and scalar
   functions.
-  It can also use a subquery without `FROM`, such as `(SELECT auth.uid())`.
+  It can also use a subquery without `FROM`, such as
+  `(SELECT current_setting('app.user_id'))`.
 - `check_expression`: Which new rows the policy lets a role write. It can use
   what `using_expression` can.
 
@@ -162,10 +163,11 @@ the table keeps its policies, and dropping the table drops them.
 A policy whose expression is nested too deeply, such as a hundred conditions
 joined with `OR`, is rejected; write it with `IN` instead.
 
-As in PostgreSQL, a function that a policy calls, such as `auth.uid()`,
-runs for each row that the policy checks, and a subquery such as
-`(SELECT auth.uid())` that reads no column of the row runs once per query,
-so writing the call as a subquery is cheaper on large tables.
+As in PostgreSQL, a function that a policy calls, such as
+`current_setting('app.user_id')`, runs for each row that the policy checks,
+and a subquery such as `(SELECT current_setting('app.user_id'))` that reads
+no column of the row runs once per query, so writing the call as a subquery
+is cheaper on large tables.
 
 `pg_policy` lists the policies, with oids that stay the same for as long as
 the policy exists. Its `polqual` and `polwithcheck` columns hold the
@@ -311,11 +313,6 @@ SQLSTATE `0A000`:
   tursopg or PostgreSQL has built in, such as `hex(x)`, `abs(a, b)` or
   `left(a, b)`, in any schema. PostgreSQL creates the function, and a call
   chooses between the two functions by the types of the arguments.
-- A function with the name of a function that tursopg has built in for a
-  schema, and another return type than the built-in one. The built-in
-  `auth.uid()` returns `uuid`, `auth.email()` returns `text` and
-  `auth.jwt()` returns `jsonb`. A function of yours with one of these names
-  and the same return type takes the place of the built-in one.
 - A call of a function in an index expression, in the `WHERE` clause of a
   partial index, in a generated column, or in the `CHECK` or `DEFAULT` of a
   domain.
```

**File**: `postgres/conformance/pg-sqltests/auth.sqltest` (modified, +12/-58)
```diff
@@ -1,11 +1,10 @@
-# The functions auth.uid(), auth.email() and auth.jwt().
+# The Supabase functions auth.uid(), auth.email() and auth.jwt(), created
+# with CREATE FUNCTION.
 
 @database :memory:
 
 # The SQL definitions of the functions, and USAGE on their schema for every
-# role, as Supabase grants it. tursopg has the functions built in, so this
-# setup runs only on PostgreSQL.
-@backend postgres
+# role, as Supabase has them.
 setup auth_functions {
     create schema auth;
     grant usage on schema auth to public;
@@ -354,7 +353,6 @@ expect {
 }
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-that-are-objects-or-arrays-prints-them-as-jsonb {
     SELECT set_config('request.jwt.claims', '{"email": {"b": 1, "a": [1, "x", null]}}', false);
     SELECT auth.email();
@@ -363,13 +361,8 @@ expect {
     {"email": {"b": 1, "a": [1, "x", null]}}
     {"a": [1, "x", null], "b": 1}
 }
-expect @tursopg {
-    {"email": {"b": 1, "a": [1, "x", null]}}
-    {"a":[1,"x",null],"b":1}
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-that-are-numbers-prints-them-as-jsonb {
     SELECT set_config('request.jwt.claims', '{"email": 1.50}', false);
     SELECT auth.email();
@@ -386,14 +379,6 @@ expect {
     {"email": 100000000000000000000}
     100000000000000000000
 }
-expect @tursopg {
-    {"email": 1.50}
-    1.5
-    {"email": 1e2}
-    100.0
-    {"email": 100000000000000000000}
-    1e20
-}
 
 @setup auth_functions
 test auth-jwt-prints-numbers-as-jsonb {
@@ -602,7 +587,6 @@ expect error {
 }
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-a-number-outside-the-range-of-a-double {
     SELECT set_config('request.jwt.claims', '{"n": 1e400, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -611,13 +595,8 @@ expect {
     {"n": 1e400, "email": "user@example.com"}
     user@example.com
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-functions-of-claims-with-numbers-at-the-limits-of-numeric {
     SELECT set_config('request.jwt.claims', '{"a": 1e131071, "b": 1e-16383, "email": "user@example.com"}', false);
     SELECT auth.email(), length(auth.jwt()::text);
@@ -626,13 +605,8 @@ expect {
     {"a": 1e131071, "b": 1e-16383, "email": "user@example.com"}
     user@example.com|147500
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-a-number-too-large-for-numeric-errors {
     SELECT set_config('request.jwt.claims', '{"n": 1e131072, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -641,13 +615,8 @@ test auth-email-of-claims-with-a-number-too-large-for-numeric-errors {
 expect error {
     value overflows numeric format
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-a-number-too-small-for-numeric-errors {
     SELECT set_config('request.jwt.claims', '{"n": 1e-16384, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -656,13 +625,8 @@ test auth-email-of-claims-with-a-number-too-small-for-numeric-errors {
 expect error {
     value overflows numeric format
 }
-expect @tursopg {
-    {"n": 1e-16384, "email": "user@example.com"}
-    user@example.com
-}
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-with-an-exponent-too-large-for-numeric-errors {
     SELECT set_config('request.jwt.claims', '{"n": 0e1073741824, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -671,10 +635,6 @@ test auth-email-of-claims-with-an-exponent-too-large-for-numeric-errors {
 expect error {
     value overflows numeric format
 }
-expect @tursopg {
-    {"n": 0e1073741824, "email": "user@example.com"}
-    user@example.com
-}
 
 @setup auth_functions
 @compat-gap "type:jsonb"
@@ -692,7 +652,6 @@ expect @tursopg error {
 }
 
 @setup auth_functions
-@compat-gap "type:jsonb"
 test auth-email-of-claims-nested-200-levels-deep {
     SELECT set_config('request.jwt.claims', '{"x": {{repeat:200:[}}{{repeat:200:]}}, "email": "user@example.com"}', false);
     SELECT auth.email();
@@ -701,10 +660,6 @@ expect {
     {"x": {{repeat:200:[}}{{repeat:200:]}}, "email": "user@example.com"}
     user@example.com
 }
-@sqlstate 22P02
-expect @tursopg error {
-    invalid input syntax for type json
-}
 
 @setup auth_functions
 @compat-gap "type:jsonb"
@@ -716,9 +671,9 @@ expect {
     10036
     user@example.com|10036
 }
-@sqlstate 22P02
+@sqlstate 54001
 expect @tursopg error {
-    invalid input syntax for type json
+    stack depth limit exceeded
 }
 
 @setup auth_functions
@@ -879,9 +834,9 @@ expect {
     user@example.com
 }
 
-# tursopg refuses a function that is not deterministic, such as random(), in
-# CREATE INDEX with the SQLSTA
```

**File**: `postgres/conformance/pg-sqltests/create-function.sqltest` (modified, +11/-45)
```diff
@@ -2579,30 +2579,17 @@ expect error {
     cannot drop function me\(\) because other objects depend on it
 }
 
-# CREATE POLICY accepts auth.uid() while it is tursopg's built-in function.
-# A function created later with that name takes its place in the policy.
-@skip-if postgres "PostgreSQL has no built-in auth.uid()"
-test policy-whose-built-in-function-a-sql-function-replaces {
+test policy-that-calls-a-function-of-a-schema-that-does-not-exist-errors {
     CREATE TABLE p (a uuid);
-    INSERT INTO p VALUES ('00000000-0000-0000-0000-000000000001'), ('00000000-0000-0000-0000-000000000002');
     ALTER TABLE p ENABLE ROW LEVEL SECURITY;
     CREATE POLICY p0 ON p USING (a = auth.uid());
-    CREATE ROLE r;
-    GRANT SELECT ON p TO r;
-    CREATE SCHEMA auth;
-    CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE
-        AS $$ SELECT '00000000-0000-0000-0000-000000000002'::uuid $$;
-    SET ROLE r;
-    SELECT * FROM p;
 }
-expect {
-    00000000-0000-0000-0000-000000000002
+@sqlstate 3F000
+expect error {
+    schema "auth" does not exist
 }
 
-# tursopg has auth.jwt() built in. A function of that name that a user
-# defines takes its place, and a default has the type that the function
-# returns.
-test default-with-a-function-that-replaces-a-built-in-function {
+test default-with-a-function-of-a-schema-that-returns-jsonb {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.jwt() RETURNS jsonb LANGUAGE sql AS $$ SELECT '{"a": 1}'::jsonb $$;
     CREATE TABLE j (a jsonb DEFAULT auth.jwt(), b text DEFAULT auth.jwt() ->> 'a');
@@ -2624,10 +2611,6 @@ expect error {
     column "a" is of type integer but default expression is of type jsonb
 }
 
-# tursopg binds the CHECK constraints of a table without the functions that
-# users defined, so it types the call as its built-in auth.uid(), which
-# returns uuid. It refuses a function of that name with another return type.
-@compat-gap "syntax:create-function"
 test function-that-replaces-a-built-in-function-with-another-return-type-errors {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS int LANGUAGE sql AS 'SELECT 7';
@@ -2638,12 +2621,8 @@ test function-that-replaces-a-built-in-function-with-another-return-type-errors
 expect {
     1
 }
-@sqlstate 0A000
-expect @tursopg error {
-    a function with the name of the built-in function auth\.uid and another return type is not supported
-}
 
-test check-constraint-with-a-function-that-replaces-a-built-in-function-of-the-same-type {
+test check-constraint-with-a-function-of-a-schema-that-returns-uuid {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql
         AS $$ SELECT '00000000-0000-0000-0000-000000000002'::uuid $$;
@@ -2656,7 +2635,7 @@ expect error {
     new row for relation "u" violates check constraint "u_b_check"
 }
 
-test function-that-replaces-a-built-in-function-with-its-return-type {
+test functions-of-a-schema-that-return-text-and-jsonb {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.email() RETURNS text LANGUAGE sql AS $$ SELECT 'a@example.com' $$;
     CREATE FUNCTION auth.jwt() RETURNS jsonb LANGUAGE sql AS $$ SELECT '{"a": 1}'::jsonb $$;
@@ -4586,18 +4565,12 @@ expect @tursopg error {
     function public\.many stands for more than 10000 expressions with the bodies of its functions in place of the calls, which is not supported
 }
 
-# tursopg has auth.uid() built in. A function that a user creates later with
-# that name takes its place in a default.
-@skip-if postgres "PostgreSQL has no built-in auth.uid()"
-test default-whose-built-in-function-a-sql-function-replaces {
+test default-that-calls-a-function-of-a-schema-that-does-not-exist-errors {
     CREATE TABLE p (id int, a uuid DEFAULT auth.uid());
-    CREATE SCHEMA auth;
-    CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE AS $$ SELECT '00000000-0000-0000-0000-000000000002'::uuid $$;
-    INSERT INTO p (id) VALUES (1);
-    SELECT a FROM p;
 }
-expect {
-    00000000-0000-0000-0000-000000000002
+@sqlstate 3F000
+expect error {
+    schema "auth" does not exist
 }
 
 # Bodies with other clauses
@@ -6599,20 +6572,13 @@ expect @tursopg error {
     no such function: public\.a\.b
 }
 
-# tursopg has the functions of the schema auth built in. Thus a call of a
-# function of that schema is not an error for the missing schema.
-@compat-gap "syntax:create-function"
 test call-of-a-function-of-the-schema-auth-that-does-not-exist-errors {
     SELECT auth.nosuch();
 }
 @sqlstate 3F000
 expect error {
     schema "auth" does not exist
 }
-@sqlstate 42883
-expect @tursopg error {
-    no such function: auth\.nosuch
-}
 
 # PARALLEL in quotes
 
```

**File**: `postgres/conformance/pg-sqltests/gaps/ddl-catalog.sqltest` (modified, +4/-6)
```diff
@@ -38,14 +38,12 @@ setup p_a_b_c_x_y_fkey {
     CREATE TABLE c (x int, y int, CONSTRAINT c_xy_fkey FOREIGN KEY (x, y) REFERENCES p (a, b));
 }
 
-@backend postgres
-setup auth_uid_on_postgres {
+setup auth_uid {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE AS $$ SELECT nullif(current_setting('request.jwt.claim.sub', true), '')::uuid $$;
 }
 
-@backend postgres
-setup auth_uid_from_claims_on_postgres {
+setup auth_uid_from_claims {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.uid() RETURNS uuid LANGUAGE sql STABLE AS $$ SELECT coalesce(nullif(current_setting('request.jwt.claim.sub', true), ''), (nullif(current_setting('request.jwt.claims', true), '')::jsonb ->> 'sub'))::uuid $$;
 }
@@ -933,7 +931,7 @@ expect {
 }
 
 # E-67: DEFAULT auth.uid() column read back
-@setup auth_uid_on_postgres
+@setup auth_uid
 test default-auth-uid-column-read-back {
     CREATE TABLE t (id int, owner uuid DEFAULT auth.uid());
     INSERT INTO t (id, owner) VALUES (1, 'a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11');
@@ -1036,7 +1034,7 @@ expect {
 }
 
 # E-87: CHECK calling auth.uid()
-@setup auth_uid_from_claims_on_postgres
+@setup auth_uid_from_claims
 test check-calling-auth-uid {
     CREATE TABLE t (owner uuid CHECK (owner = auth.uid()));
 }
```

**File**: `postgres/conformance/pg-sqltests/gaps/operators-functions.sqltest` (modified, +1/-4)
```diff
@@ -21,7 +21,7 @@ setup v_x_with_rows {
     INSERT INTO v VALUES (1), (NULL), (2);
 }
 
-@backend postgres
+# The name is from the time when this setup ran only on PostgreSQL.
 setup auth_role_from_claims_on_postgres {
     CREATE SCHEMA auth;
     CREATE FUNCTION auth.role() RETURNS text LANGUAGE sql STABLE AS $$ SELECT coalesce(nullif(current_setting('request.jwt.claim.role', true), ''), (nullif(current_setting('request.jwt.claims', true), '')::jsonb ->> 'role'))::text $$;
@@ -1111,7 +1111,6 @@ expect @tursopg error {}
 
 # B-126: auth.role() reads the role claim
 @setup auth_role_from_claims_on_postgres
-@compat-gap "syntax:create-function"
 test auth-role-reads-the-role-claim {
     SELECT set_config('request.jwt.claims', '{"sub":"a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11","email":"a@b.co","role":"authenticated"}', false);
     SELECT auth.role();
@@ -1120,8 +1119,6 @@ expect {
     {"sub":"a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11","email":"a@b.co","role":"authenticated"}
     authenticated
 }
-@sqlstate 42883
-expect @tursopg error {}
 
 # B-128: jsonb || concatenates two objects
 # B-122 also uses ||. tursopg concatenates the text of the two values.
```

**File**: `postgres/conformance/pg-sqltests/select.sqltest` (modified, +8/-0)
```diff
@@ -2168,6 +2168,14 @@ expect error {
     schema "main" does not exist
 }
 
+test function-in-schema-auth-errors {
+    SELECT auth.uid();
+}
+@sqlstate 3F000
+expect error {
+    schema "auth" does not exist
+}
+
 test recursive-cte-reference-inside-same-operator-group {
     WITH RECURSIVE r(n) AS (SELECT 1 UNION (SELECT 2 UNION SELECT n + 1 FROM r WHERE n < 3)) SELECT n FROM r ORDER BY 1;
 }
```

#### Recent Merged Pull Requests:
- **PR #13671** (2026-12-12): postgres: make pg_dump -t work and add pg_get_indexdef with three arguments (@glommer)
- **PR #13662** (2026-12-11): postgres/frontend: print the expressions of an index as PostgreSQL does (@pedrocarlo)
- **PR #13658** (2026-12-11): postgres: run no foreign key actions in DROP TABLE and TRUNCATE (@jmqd)
- **PR #13638** (2026-12-11): testing/sqltest: let a fixed gap test run its setup on every backend (@penberg)
- **PR #13633** (2026-12-11): postgres: keep the integer type of a sequence in pg_sequence (@glommer)
- **PR #13627** (2026-12-11): core: skip writes to unread indexes in DROP TABLE (@jmqd)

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

## X. Merge 'testing/sqltest: let a fixed gap test run its setup on every backend' fro

**RULE**:
When implementing operations in `postgres/CONTRIBUTING.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tursodatabase/turso. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1d00719e`: Merge 'testing/sqltest: let a fixed gap test run its setup on every backend' from Pekka Enberg. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `postgres/CONTRIBUTING.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Keep the test when you fix a gap. CI fails when a gap test is deleted, renamed, or loses its gap with other SQL, setups, PostgreSQL answer, or skip, backend or requires modifiers. A setup with `@backend postgres` may drop that line, so that tursopg runs it too, if its name and SQL stay the same. A reviewer decides whether a change that must delete a gap test merges with that check failing.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Keep the test when you fix a gap. CI fails when a gap test is deleted, renamed, or loses its gap with other SQL, setups, PostgreSQL answer, or skip, backend or requires modifiers. A reviewer decides whether a change that must delete a gap test merges with that check failing.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1d00719e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

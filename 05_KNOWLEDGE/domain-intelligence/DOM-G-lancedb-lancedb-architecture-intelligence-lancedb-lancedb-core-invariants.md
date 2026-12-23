# Domain G — Architecture Intelligence: Architecture Intelligence: lancedb/lancedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "01a9fee1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T15:41:09.518Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `01a9fee1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T15:41:09.518Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb/lancedb:

# Forensic Learning Record (Deep Inspection): lancedb/lancedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T15:41:07.551Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12126 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `nodejs/examples/util.ts`
```
// SPDX-License-Identifier: Apache-2.0
// SPDX-FileCopyrightText: Copyright The LanceDB Authors
import * as fs from "node:fs";
import { tmpdir } from "node:os";
import * as path from "node:path";

export async function withTempDirectory(
  fn: (tempDir: string) => Promise<void>,
) {
  const tmpDirPath = fs.mkdtempSync(path.join(tmpdir(), "temp-dir-"));
  try {
    await fn(tmpDirPath);
  } finally {
    fs.rmSync(tmpDirPath, { recursive: true });
  }
}

```

### Core Architecture Module: `nodejs/lancedb/util.ts`
```
// SPDX-License-Identifier: Apache-2.0
// SPDX-FileCopyrightText: Copyright The LanceDB Authors

import {
  isAnyArrayBuffer,
  isDate,
  isFloat32Array,
  isUint8Array,
} from "node:util/types";
import { DataType, DateUnit, TimeUnit, type Vector } from "apache-arrow";
import { isArrowVector, isLargeList } from "./arrow_type";

export type IntoSql =
  | string
  | number
  | boolean
  | null
  | Date
  | ArrayBufferLike
  | Buffer
  | Uint8Array
  | IntoSql[];

const INT64_MIN = -(1n << 63n);
const INT64_MAX = (1n << 63n) - 1n;

/** Whether the update needs the destination type to serialize an extended date. */
export function containsExtendedDate(value: unknown): boolean {
  if (isDate(value)) {
    const year = Date.prototype.getUTCFullYear.call(value);
    return year < 0 || year > 9999;
  }
  return Array.isArray(value) && value.some(containsExtendedDate);
}

export function toSQL(
  value: IntoSql | bigint | Float32Array | Vector,
  type?: DataType,
): string {
  if (isArrowVector(value)) {
    return arrowVectorToSql(value as Vector);
  }
  if (typeof value === "bigint") {
    if (value < INT64_MIN || value > INT64_MAX) {
      throw new RangeError(
        "bigint update value must fit in a signed 64-bit integer",
      );
    }
    // Casting decimal text also keeps Int64's minimum out of the SQL float path.
    return `CAST('${value}' AS BIGINT)`;
  }
  if (isFloat32Array(value)) {
    const elements = Array.from(
      Float32Array.prototype.values.call(value),
      (element) => {
        if (!Number.isFinite(element)) {
          throw new RangeError(
            "Float32Array update values must contain only finite numbers",
          );
        }
        return toFloatLiteral(element);
      },
    );
    return `[${elements.join(", ")}]`;
  }
  return toSqlLiteral(value, type);
}

/** A float literal for every element keeps SQL array inference independent of magnitude. */
function toFloatLiteral(value: number): string {
  return Object.is(value, -0) ? "-0.0" : value.toExponential();
}

/**
 * Whether a SQL literal would lose the type of a value, at any depth.  Arrow
 * returns dates, times, timestamps and durations as numbers without their unit.
 */
function losesTypeInSql(type: DataType): boolean {
  if (DataType.isDictionary(type)) {
    return losesTypeInSql(type.dictionary);
  }
  return (
    DataType.isDate(type) ||
    DataType.isTime(type) ||
    DataType.isTimestamp(type) ||
    DataType.isDuration(type) ||
    DataType.isInterval(type) ||
    DataType.isDecimal(type) ||
    DataType.isStruct(type) ||
    DataType.isMap(type) ||
    DataType.isUnion(type) ||
    // The item type of a list.
    (type.children ?? []).some((child) => losesTypeInSql(child.type))
  );
}

/**
 * Write a list value that a query returned, which is an Arrow vector.
 *
 * The type decides what is rejected, so that a list which is empty or holds only
 * nulls is treated like any other list of the column.
 */
function arrowVectorToSql(vector: Vector): string {
  const type = DataType.isDictionary(vector.type)
    ? vector.type.dictionary
    : vector.type;
  const unsupported = () =>
    new Error(
      `Cannot update a column from an Arrow vector of ${type}. ` +
        "Write the row with mergeInsert, or use valuesSql.",
    );
  if (losesTypeInSql(type)) {
    throw unsupported();
  }
  // Lance only accepts literals inside brackets, see `toSqlLiteral`.
  let hasExpression = false;
  const elements = Array.from(vector as Iterable<unknown>, (item) => {
    if (isArrowVector(item)) {
      hasExpression = true;
      return arrowVectorToSql(item as Vector);
    }
    if (typeof item === "bigint" && DataType.isInt(type)) {
      hasExpression = true;
      return `CAST('${item}' AS ${type.isSigned ? "BIGINT" : "BIGINT UNSIGNED"})`;
    }
    if (typeof item === "number" && DataType.isFloat(type)) {
      if (Number.isFinite(item)) {
        return toFloatLiteral(item);
      }
      hasExpression = true;
      return toSqlLiteral(item);
    }
    if (
      item === null ||
      typeof item === "string" ||
      typeof item === "boolean" ||
      isUint8Array(item) ||
      (typeof item === "number" && DataType.isInt(type))
    ) {
      return toSqlLiteral(item);
    }
    throw unsupported();
  }).join(", ");
  return hasExpression ? `make_array(${elements})` : `[${elements}]`;
}

function isTemporalColumn(type: DataType | undefined): boolean {
  return (
    type !== undefined && (DataType.isDate(type) || DataType.isTimestamp(type))
  );
}

function temporalCastType(type: DataType | undefined): string | undefined {
  if (type === undefined) return undefined;
  if (DataType.isDate(type)) {
    return type.unit === DateUnit.DAY ? "Date32" : "Date64";
  }
  if (DataType.isTimestamp(type)) {
    const unit = ["Second", "Millisecond", "Microsecond", "Nanosecond"][
      type.unit
    ];
    const zone =
      type.timezone == null ? "None" : `Some(${JSON.stringify(type.timezone)})`;
    return `Timestamp(${unit}, ${zone})`;
  }
  return undefined;
}

function toSqlLiteral(value: IntoSql, type?: DataType): string {
  if (typeof value === "string") {
    return `'${value.replace(/'/g, "''")}'`;
  } else if (typeof value === "number") {
    // toString() gives "NaN" / "Infinity", which SQL reads as column names.
    if (Number.isNaN(value)) {
      return "CAST('NaN' AS DOUBLE)";
    } else if (!Number.isFinite(value)) {
      return value > 0
        ? "CAST('Infinity' AS DOUBLE)"
        : "CAST('-Infinity' AS DOUBLE)";
    }
    return Object.is(value, -0) ? "-0.0" : value.toString();
  } else if (typeof value === "boolean") {
    return value ? "TRUE" : "FALSE";
  } else if (value === null) {
    return "NULL";
  } else if (isDate(value)) {
    const iso = Date.prototype.toISOString.call(value);
    if (isTemporalColumn(type)) {
      // Use a typed epoch literal to bypass Arrow's four-digit year parser.
      const millis = Date.prototype.getTime.call(value);
      if (
        type !== undefined &&
        DataType.isTimestamp(type) &&
        type.unit === TimeUnit.SECOND
      ) {
        // Ingestion floors fractional seconds, including before the epoch.
        return `arrow_cast(${Math.floor(millis / 1000)}, 'Timestamp(Second, Some("UTC"))')`;
      }
      return `arrow_cast(${millis}, 'Timestamp(Millisecond, Some("UTC"))')`;
    }
    return `'${iso}'`;
  } else if (Array.isArray(value)) {
    const childType =
      type !== undefined &&
      (DataType.isList(type) ||
        DataType.isFixedSizeList(type) ||
        isLargeList(type))
        ? type.children[0].type
        : undefined;
    const temporalType = temporalCastType(childType);
    const elements = value
      .map((item) => {
        const literal = toSqlLiteral(item, childType);
        // make_array needs a common type even when a date list mixes typed
        // Date expressions, ISO strings, and nulls.
        return temporalType === undefined
          ? literal
          : `arrow_cast(${literal}, ${toSqlLiteral(temporalType)})`;
      })
      .join(", ");
    // Lance only accepts literals inside brackets. Nested arrays and casts
    // for non-finite numbers are expressions.
    const hasExpression =
      temporalType !== undefined ||
      value.some(
        (item) =>
          Array.isArray(item) ||
          (typeof item === "number" && !Number.isFinite(item)),
      );
    return hasExpression ? `make_array(${elements})` : `[${elements}]`;
  } else if (Buffer.isBuffer(value)) {
    return `X'${value.toString("hex")}'`;
  } else if (isUint8Array(value)) {
    return `X'${Buffer.from(
      value.buffer,
      value.byteOffset,
      value.byteLength,
    ).toString("hex")}'`;
  } else if (isAnyArrayBuffer(value)) {
    return `X'${Buffer.from(value).toString("hex")}'`;
  } else {
    throw new Error(
      `Unsupported value type: ${typeof value} value: (${value})`,
    );
  }
}

export function packBits(data: Array<number>): Array<number> {
  const packed = Array(data.length >> 3).fill(0);
  for (let i = 0; i < data.length; i++) {
    const byte = i >> 3;
    const bit = i & 7;
    packed[byte] |= data[i] << bit;
  }
  return packed;
}

export class TTLCache {
  // biome-ignore lint/suspicious/noExplicitAny: <explanation>
  private readonly cache: Map<string, { value: any; expires: number }>;

  /**
   * @param ttl Time to live in milliseconds
   */
  constructor(private readonly ttl: number) {
    this.cache = new Map();
  }

  // biome-ignore lint/suspicious/noExplicitAny: <explanation>
  get(key: string): any | undefined {
    const entry = this.cache.get(key);
    if (entry === undefined) {
      return undefined;
    }

    if (entry.expires < Date.now()) {
      this.cache.delete(key);
      return undefined;
    }

    return entry.value;
  }

  // biome-ignore lint/suspicious/noExplicitAny: <explanation>
  set(key: string, value: any): void {
    this.cache.set(key, { value, expires: Date.now() + this.ttl });
  }

  delete(key: string): void {
    this.cache.delete(key);
  }
}

```

### Core Architecture Module: `nodejs/src/util.rs`
```
// SPDX-License-Identifier: Apache-2.0
// SPDX-FileCopyrightText: Copyright The LanceDB Authors

use arrow_ipc::writer::FileWriter;
use arrow_schema::Schema;
use lancedb::DistanceType;
use lancedb::ipc::ipc_file_to_schema;
use lancedb::table::datafusion::cast::validate_schema_cast_extensions;
use napi::bindgen_prelude::Buffer;
use napi_derive::napi;

use crate::error::NapiErrorExt;

#[napi]
pub fn validate_arrow_extension_schemas(source: Buffer, target: Buffer) -> napi::Result<()> {
    let source = ipc_file_to_schema(source.to_vec()).default_error()?;
    let target = ipc_file_to_schema(target.to_vec()).default_error()?;
    validate_schema_cast_extensions(&source, &target).default_error()
}

pub fn parse_document_granularity(
    value: &str,
) -> napi::Result<lancedb::index::scalar::DocumentGranularity> {
    lancedb::index::scalar::DocumentGranularity::try_from(value)
        .map_err(|err| napi::Error::from_reason(err.to_string()))
}

pub fn parse_distance_type(distance_type: impl AsRef<str>) -> napi::Result<DistanceType> {
    match distance_type.as_ref().to_lowercase().as_str() {
        "l2" => Ok(DistanceType::L2),
        "cosine" => Ok(DistanceType::Cosine),
        "dot" => Ok(DistanceType::Dot),
        "hamming" => Ok(DistanceType::Hamming),
        _ => Err(napi::Error::from_reason(format!(
            "Invalid distance type '{}'.  Must be one of l2, cosine, dot, or hamming",
            distance_type.as_ref()
        ))),
    }
}

/// Convert an Arrow Schema to an Arrow IPC file buffer
pub fn schema_to_buffer(schema: &Schema) -> napi::Result<Buffer> {
    let mut writer = FileWriter::try_new(vec![], schema)
        .map_err(|e| napi::Error::from_reason(format!("Failed to create IPC file: {}", e)))?;
    writer
        .finish()
        .map_err(|e| napi::Error::from_reason(format!("Failed to finish IPC file: {}", e)))?;
    Ok(Buffer::from(writer.into_inner().map_err(|e| {
        napi::Error::from_reason(format!("Failed to get IPC file: {}", e))
    })?))
}

#[cfg(test)]
mod tests {
    use std::collections::HashMap;

    use arrow_schema::{DataType, Field, Schema};

    use super::{schema_to_buffer, validate_arrow_extension_schemas};

    #[test]
    fn validate_arrow_extension_schemas_checks_ipc_declarations() {
        let schema = |extension: &str| {
            let field = Field::new("payload", DataType::Binary, true).with_metadata(HashMap::from(
                [("ARROW:extension:name".to_owned(), extension.to_owned())],
            ));
            schema_to_buffer(&Schema::new(vec![field])).unwrap()
        };

        validate_arrow_extension_schemas(schema("test.source"), schema("test.source")).unwrap();

        let error = validate_arrow_extension_schemas(schema("test.source"), schema("test.target"))
            .expect_err("conflicting extension declarations must be rejected");
        assert!(
            error
                .reason
                .contains("conflicting Arrow extension for field 'payload'"),
            "{error}"
        );
    }
}

```

### Core Architecture Module: `python/python/lancedb/background_loop.py`
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright The LanceDB Authors

import asyncio
import concurrent.futures
import inspect
import math
import os
import threading
import time
import warnings

from . import _lancedb

__all__ = ["reset_background_loop"]

_MAX_TIMEOUT = min(float(threading.TIMEOUT_MAX), 1_000_000_000.0)


def _validate_timeout(timeout: float) -> float:
    if isinstance(timeout, bool) or not isinstance(timeout, (int, float)):
        raise TypeError("timeout must be a real number")
    value = float(timeout)
    if not math.isfinite(value) or value < 0.0 or value > _MAX_TIMEOUT:
        raise ValueError(
            f"timeout must be a finite number between 0 and {_MAX_TIMEOUT}"
        )
    return value


def _close_unscheduled(future: object) -> None:
    if inspect.iscoroutine(future):
        future.close()


class BackgroundEventLoop:
    """
    A background event loop that can run futures.

    Used to bridge sync and async code, without messing with users event loops.

    The loop and its thread are created by the first call to :meth:`run`, not
    by constructing this object, so importing lancedb does not leave an idle
    background thread behind.
    """

    def __init__(self):
        self.loop: asyncio.AbstractEventLoop | None = None
        self.thread: threading.Thread | None = None
        self._stopping_thread: threading.Thread | None = None
        self._start_lock = threading.Lock()

    def _run_loop(self, loop: asyncio.AbstractEventLoop) -> None:
        try:
            loop.run_forever()
            pending = [task for task in asyncio.all_tasks(loop) if not task.done()]
            for task in pending:
                task.cancel()
            if pending:
                loop.run_until_complete(
                    asyncio.gather(*pending, return_exceptions=True)
                )
            loop.run_until_complete(loop.shutdown_asyncgens())
        finally:
            loop.close()

    def _start_locked(self) -> asyncio.AbstractEventLoop:
        if self._stopping_thread is not None:
            if self._stopping_thread.is_alive():
                raise RuntimeError("Background event loop is still stopping")
            self._stopping_thread = None
        loop = self.loop
        if loop is not None:
            return loop
        loop = asyncio.new_event_loop()
        thread = threading.Thread(
            target=self._run_loop,
            args=(loop,),
            name="LanceDBBackgroundEventLoop",
            daemon=True,
        )
        thread.start()
        # Publish the loop first and the thread last under _start_lock so
        # callers cannot observe a half-initialized loop/thread pair.
        self.loop = loop
        self.thread = thread
        return loop

    def _start(self) -> asyncio.AbstractEventLoop:
        loop = self.loop
        if loop is not None:
            return loop
        with self._start_lock:
            return self._start_locked()

    def _reset_after_fork(self):
        # Threads do not survive fork(). Reset to the unstarted state without
        # calling into the inherited loop or thread: the thread is gone, and
        # it may have held _start_lock when the fork happened. A fresh lock
        # lets the child start a new loop on its first run().
        self.loop = None
        self.thread = None
        self._stopping_thread = None
        self._start_lock = threading.Lock()

    def stop(self, timeout: float = 5.0) -> None:
        """Stop the background event loop thread and close its event loop.

        Parameters
        ----------
        timeout : float, default 5.0
            Maximum time in seconds to wait for the background thread to exit.

        Raises
        ------
        TypeError
            If ``timeout`` is not a real number (including booleans or ``None``).
        ValueError
            If ``timeout`` is negative, NaN, infinite, or exceeds the platform
            threading timeout limit.
        RuntimeError
            If called from inside the background event loop thread, or if the
            background thread does not exit within ``timeout``.
        """
        timeout = _validate_timeout(timeout)
        deadline = time.monotonic() + timeout
        current = threading.current_thread()
        if current is self.thread or current is self._stopping_thread:
            raise RuntimeError(
                "Cannot stop the background event loop from inside its own thread"
            )
        with self._start_lock:
            if current is self.thread or current is self._stopping_thread:
                raise RuntimeError(
                    "Cannot stop the background event loop from inside its own thread"
                )
            if self.loop is not None or self.thread is not None:
                loop = self.loop
                thread = self.thread
                self.loop = None
                self.thread = None
                if thread is not None:
                    self._stopping_thread = thread
                if loop is not None and not loop.is_closed():
                    try:
                        loop.call_soon_threadsafe(loop.stop)
                    except RuntimeError:
                        pass
            stopping = self._stopping_thread

        if stopping is None:
            return
        stopping.join(timeout=max(0.0, deadline - time.monotonic()))
        if stopping.is_alive():
            raise RuntimeError(
                f"Background event loop thread did not exit within {timeout}s"
            )
        with self._start_lock:
            if self._stopping_thread is stopping:
                self._stopping_thread = None

    def run(self, future):
        with self._start_lock:
            try:
                if threading.current_thread() is self.thread:
                    raise RuntimeError(
                        "Cannot run a coroutine on the background event loop "
                        "from inside its own thread"
                    )
                loop = self._start_locked()
                concurrent_future = asyncio.run_coroutine_threadsafe(future, loop)
            except BaseException:
                _close_unscheduled(future)
                raise
        try:
            return concurrent_future.result()
        except BaseException:
            concurrent_future.cancel()
            raise
        finally:
            # The raised exception's traceback holds this frame; dropping the
            # future breaks the cycle that pins every caller frame until GC.
            del concurrent_future


LOOP = BackgroundEventLoop()


_EMBEDDING_EXECUTOR_LOCAL = threading.local()


def _init_embedding_worker() -> None:
    _EMBEDDING_EXECUTOR_LOCAL.active = True


def _new_embedding_executor() -> concurrent.futures.ThreadPoolExecutor:
    return concurrent.futures.ThreadPoolExecutor(
        thread_name_prefix="lancedb-embedding",
        initializer=_init_embedding_worker,
    )


# Embedding functions can block for a long time -- a heavy local model or an
# HTTP request to a remote embeddings API. Running them on asyncio's default
# executor lets them starve the unrelated blocking I/O that shares that pool,
# so they get a dedicated one. See
# https://github.com/lancedb/lancedb/issues/3310.
_EXECUTOR_LOCK = threading.Lock()
_EMBEDDING_EXECUTOR: concurrent.futures.ThreadPoolExecutor | None = None


def embedding_executor() -> concurrent.futures.ThreadPoolExecutor:
    """Return the executor dedicated to running blocking embedding calls."""
    global _EMBEDDING_EXECUTOR
    executor = _EMBEDDING_EXECUTOR
    if executor is not None:
        return executor
    with _EXECUTOR_LOCK:
        if _EMBEDDING_EXECUTOR is None:
            _EMBEDDING_EXECUTOR = _new_embedding_executor()
        return _EMBEDDING_EXECUTOR


def _join_embedding_executor(
    executor: concurrent.futures.ThreadPoolExecutor,
    deadline: float,
) -> None:
    workers = getattr(executor, "_threads", None)
    if workers is not None:
        current = threading.current_thread()
        worker_list = [w for w in list(workers) if w is not current]
        for worker in worker_list:
            remaining = deadline - time.monotonic()
            if remaining <= 0:
                break
            worker.join(timeout=remaining)
        timed_out = any(w.is_alive() for w in worker_list)
    else:
        joiner = threading.Thread(
            target=executor.shutdown,
            kwargs={"wait": True},
            daemon=True,
        )
        joiner.start()
        joiner.join(timeout=max(0.0, deadline - time.monotonic()))
        timed_out = joiner.is_alive()
    if timed_out:
        warnings.warn(
            "LanceDB embedding executor worker thread(s) did not exit within the "
            "reset timeout; remaining workers will exit once their in-flight "
            "embedding call finishes.",
            RuntimeWarning,
            stacklevel=3,
        )


def reset_background_loop(timeout: float = 5.0) -> None:
    """Release LanceDB background, embedding, and Tokio runtime threads.

    Stops the shared background event loop thread used by synchronous APIs,
    shuts down the dedicated embedding thread pool, and shuts down the shared
    Rust Tokio runtime. Subsequent LanceDB calls lazily create fresh threads as
    needed.

    Works with both LanceDB Embedded and LanceDB Enterprise connections. Close
    open connections and active operations before calling this function, and do
    not call it from inside the background event loop thread, a Tokio runtime
    worker thread, or an embedding executor worker thread. If a cancelled async
    operation left a synchronous embedding call running past ``timeout``, the
    embedding executor is detached and signalled to shut down, the Tokio
    runtime still shuts down within the timeout budget, and a ``RuntimeWarning``
    is emitted while the remaining worker exits once its call finishe
```

### Core Architecture Module: `python/python/lancedb/embeddings/utils.py`
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright The LanceDB Authors


import functools
import math
import os
import random
import socket
import ssl
import sys
import threading
import time
import urllib.error
import urllib.parse
import urllib.request
import weakref
import logging
from functools import wraps
from typing import Callable, List, Optional, Union
import numpy as np
import pyarrow as pa
import pyarrow.compute as pc

from ..dependencies import pandas as pd
from ..util import attempt_import_or_raise


def create_import_stub(module_name: str, package_name: str = None):
    """
    Create a stub module that allows class definition but fails when used.
    This allows modules to be imported for doctest collection even when
    optional dependencies are not available.

    Parameters
    ----------
    module_name : str
        The name of the module to create a stub for
    package_name : str, optional
        The package name to suggest in the error message

    Returns
    -------
    object
        A stub object that can be used in place of the module
    """

    class _ImportStub:
        def __getattr__(self, name):
            return _ImportStub  # Return stub for chained access like nn.Module

        def __call__(self, *args, **kwargs):
            pkg = package_name or module_name
            raise ImportError(f"You need to install {pkg} to use this functionality")

    return _ImportStub()


# ruff: noqa: PERF203
def retry(tries=10, delay=1, max_delay=30, backoff=3, jitter=1):
    def wrapper(fn):
        @wraps(fn)
        def wrapped(*args, **kwargs):
            for i in range(tries):
                try:
                    return fn(*args, **kwargs)
                except Exception:
                    if i + 1 == tries:
                        raise
                    else:
                        sleep = min(delay * (backoff**i) + jitter, max_delay)
                        time.sleep(sleep)

        return wrapped

    return wrapper


DATA = Union[pa.Table, "pd.DataFrame"]
TEXT = Union[str, List[str], pa.Array, pa.ChunkedArray, np.ndarray]
IMAGES = Union[
    str, bytes, List[str], List[bytes], pa.Array, pa.ChunkedArray, np.ndarray
]
AUDIO = Union[str, bytes, List[str], List[bytes], pa.Array, pa.ChunkedArray, np.ndarray]


_FLOAT32_MAX = float(np.finfo(np.float32).max)


def _is_float32_coordinate(value: object) -> bool:
    # Compare before casting so oversized JSON integers cannot overflow.
    return type(value) in (int, float) and -_FLOAT32_MAX <= value <= _FLOAT32_MAX


def _validated_embedding_rows(result: np.ndarray, count: int, provider: str) -> list:
    if (
        not isinstance(result, np.ndarray)
        or np.ma.is_masked(result)
        or result.ndim != 2
        or result.shape[0] != count
        or result.shape[1] == 0
        or result.dtype.kind not in ("i", "u", "f")
    ):
        raise ValueError(
            f"{provider} returned invalid embeddings for {count} "
            "texts; "
            "expected a numeric matrix with one non-empty row per text"
        )
    if not np.isfinite(result).all():
        raise ValueError(f"{provider} returned non-finite embedding values")
    return result.tolist()


class RateLimiter:
    def __init__(self, max_calls: int = 1, period: float = 1.0):
        if not math.isfinite(period):
            raise ValueError("period must be finite, got NaN or infinity")
        self.period = period
        self.max_calls = max(1, min(sys.maxsize, math.floor(max_calls)))

        self._last_reset = time.monotonic()
        self._num_calls = 0
        self._lock = threading.RLock()

    def _check_sleep(self) -> float:
        if not math.isfinite(self.period):
            raise ValueError("period must be finite, got NaN or infinity")
        current_time = time.monotonic()
        period_remaining = (self._last_reset + self.period) - current_time

        # If the time window has elapsed then reset.
        if period_remaining <= 0:
            self._num_calls = 0
            self._last_reset = current_time

        if self._num_calls >= self.max_calls:
            return period_remaining

        self._num_calls += 1
        return 0.0

    def __call__(self, func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            with self._lock:
                while True:
                    sleep_time = self._check_sleep()
                    if sleep_time <= 0:
                        break
                    time.sleep(sleep_time)
            return func(*args, **kwargs)

        return wrapper


class FunctionWrapper:
    """
    A wrapper for embedding functions that adds rate limiting, retries, and batching.
    """

    def __init__(self, func: Callable):
        self.func = func
        self.rate_limiter_kwargs = {}
        self.retry_kwargs = {}
        self._batch_size = None
        self._progress = False

    @staticmethod
    def _batch_to_list(batch):
        if hasattr(batch, "tolist"):
            return batch.tolist()
        if hasattr(batch, "to_pylist"):
            return batch.to_pylist()
        return list(batch)

    def __call__(self, text):
        # Get the embedding with retry
        def call_batch(c):
            return self.func(self._batch_to_list(c))

        embed_func = (
            retry(**self.retry_kwargs)(call_batch) if self.retry_kwargs else call_batch
        )

        if self.rate_limiter_kwargs:
            if "_limiter" not in self.__dict__:
                self.__dict__.setdefault(
                    "_limiter", RateLimiter(**self.rate_limiter_kwargs)
                )
            embed_func = self._limiter(embed_func)
        batches = self.to_batches(text)
        embeds = [emb for c in batches for emb in embed_func(c)]
        return embeds

    def __repr__(self):
        return f"EmbeddingFunction(func={self.func})"

    def __getstate__(self):
        # The lock and monotonic clock window belong to this process.
        state = self.__dict__.copy()
        state.pop("_limiter", None)
        return state

    def rate_limit(self, max_calls=0.9, period=1.0):
        self.__dict__.pop("_limiter", None)
        self.rate_limiter_kwargs = dict(max_calls=max_calls, period=period)
        return self

    def retry(self, tries=10, delay=1, max_delay=30, backoff=3, jitter=1):
        self.retry_kwargs = dict(
            tries=tries,
            delay=delay,
            max_delay=max_delay,
            backoff=backoff,
            jitter=jitter,
        )
        return self

    def batch_size(self, batch_size):
        if batch_size is not None and (
            isinstance(batch_size, bool)
            or not isinstance(batch_size, (int, np.integer))
            or batch_size <= 0
        ):
            raise ValueError("batch_size must be a positive integer")
        self._batch_size = int(batch_size) if batch_size is not None else None
        return self

    def show_progress(self):
        self._progress = True
        return self

    def to_batches(self, arr):
        length = len(arr)
        if not length:
            return
        batch_size = self._batch_size or length

        def _chunker(arr):
            for start_i in range(0, len(arr), batch_size):
                yield arr[start_i : start_i + batch_size]

        if self._progress:
            from tqdm.auto import tqdm

            yield from tqdm(_chunker(arr), total=math.ceil(length / batch_size))
        else:
            yield from _chunker(arr)


def weak_lru(maxsize=128):
    """
    LRU cache for methods that keeps only a weak reference to the instance.

    Each live instance gets its own cache of up to ``maxsize`` results, so
    different instances never evict each other's entries. Instances that compare
    equal share one cache. A cache is dropped when the last instance sharing
    it is garbage collected, so memory usage stays bounded. Concurrent calls
    sharing a cache serialize so a missed value is computed once, while
    distinct caches compute in parallel.

    Parameters
    ----------
    maxsize : int, default 128
        The maximum number of results to cache for each instance.

    Returns
    -------
    Callable
        A decorator that can be applied to a method.

    Examples
    --------
    >>> class Foo:
    ...     @weak_lru()
    ...     def bar(self, x):
    ...         return x
    >>> foo = Foo()
    >>> foo.bar(1)
    1
    >>> foo.bar(2)
    2
    >>> foo.bar(1)
    1
    """

    def wrapper(func):
        # Buckets keep unequal objects with colliding hashes in separate groups.
        groups = {}
        lock = threading.RLock()

        class InstanceKey:
            # Each group has a separate LRU. Its instance key must stay equal
            # even after the caller that first populated an entry is collected.
            def __init__(self, instance):
                self.ref = weakref.ref(instance)

            def __hash__(self):
                return 0

            def __eq__(self, other):
                return isinstance(other, InstanceKey)

        class CacheGroup:
            def __init__(self):
                self.members = {}
                # Serialize concurrent misses within this group without blocking
                # other groups or recursive calls on the same thread.
                self.lock = threading.RLock()

                @functools.lru_cache(maxsize)
                def cached(key, *a, **kw):
                    return func(key.ref(), *a, **kw)

                self.cache = cached

            def matches(self, instance):
                # Compare live members by value; weak references are tracked
                # by identity so equal instances can have separate lifetimes.
                return any(
                    (other := ref()) is not None
                    and (other is instance or other == instance)
                    for ref in tuple(self.members.values())
                )

          
```

### Core Architecture Module: `python/python/lancedb/namespace_utils.py`
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright The LanceDB Authors

"""Utility functions for namespace operations."""

from typing import Optional


_CREATE_NAMESPACE_MODES = frozenset({"create", "exist_ok", "overwrite"})
_DROP_NAMESPACE_MODES = frozenset({"SKIP", "FAIL"})
_DROP_NAMESPACE_BEHAVIORS = frozenset({"RESTRICT", "CASCADE"})


def _normalize_create_namespace_mode(mode: Optional[str]) -> Optional[str]:
    """Normalize create namespace mode to lowercase (API expects lowercase)."""
    if mode is None:
        return None
    if not isinstance(mode, str):
        raise TypeError(f"mode must be a str or None, got {type(mode).__name__}")
    normalized = mode.lower()
    if normalized not in _CREATE_NAMESPACE_MODES:
        raise ValueError(
            f"Invalid create namespace mode {mode!r}: "
            f"expected one of 'create', 'exist_ok', 'overwrite'"
        )
    return normalized


def _normalize_drop_namespace_mode(mode: Optional[str]) -> Optional[str]:
    """Normalize drop namespace mode to uppercase (API expects uppercase)."""
    if mode is None:
        return None
    if not isinstance(mode, str):
        raise TypeError(f"mode must be a str or None, got {type(mode).__name__}")
    normalized = mode.upper()
    if normalized not in _DROP_NAMESPACE_MODES:
        raise ValueError(
            f"Invalid drop namespace mode {mode!r}: expected one of 'skip', 'fail'"
        )
    return normalized


def _normalize_drop_namespace_behavior(behavior: Optional[str]) -> Optional[str]:
    """Normalize drop namespace behavior to uppercase (API expects uppercase)."""
    if behavior is None:
        return None
    if not isinstance(behavior, str):
        raise TypeError(
            f"behavior must be a str or None, got {type(behavior).__name__}"
        )
    normalized = behavior.upper()
    if normalized not in _DROP_NAMESPACE_BEHAVIORS:
        raise ValueError(
            f"Invalid drop namespace behavior {behavior!r}: "
            f"expected one of 'restrict', 'cascade'"
        )
    return normalized

```

### Core Architecture Module: `python/python/lancedb/rerankers/util.py`
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright The LanceDB Authors

import math
import struct
from typing import TYPE_CHECKING, cast

import pyarrow as pa

if TYPE_CHECKING:
    from ..query import LanceVectorQueryBuilder


def vector_results_to_tables(
    results: list[pa.Table] | list["LanceVectorQueryBuilder"],
) -> list[pa.Table]:
    # Import lazily because query imports these utilities.
    from ..query import LanceVectorQueryBuilder

    if not results:
        raise ValueError("vector_results must not be empty")
    if all(isinstance(result, pa.Table) for result in results):
        return cast(list[pa.Table], results)
    if all(isinstance(result, LanceVectorQueryBuilder) for result in results):
        return [
            result.to_arrow() for result in cast(list[LanceVectorQueryBuilder], results)
        ]
    raise ValueError(
        "vector_results must contain only pyarrow.Table values or only "
        "LanceVectorQueryBuilder values"
    )


def check_reranker_result(result, method: str = "rerank_hybrid"):
    """Check what a reranker returned; *method* names the reranker method."""
    if not isinstance(result, pa.Table):  # Enforce type
        raise TypeError(f"{method} must return a pyarrow.Table, got {type(result)}")

    # Enforce that `_relevance_score` column is present in the result of every
    # rerank method
    if "_relevance_score" not in result.column_names:
        raise ValueError(
            f"{method} must return a pyarrow.Table with a column "
            "named `_relevance_score`"
        )


def validate_document_indices(indices, num_documents: int) -> None:
    """Check returned positions against the documents sent to the reranker."""
    if any(type(i) is not int or not 0 <= i < num_documents for i in indices):
        raise ValueError("Reranker returned an invalid document index")
    if len(set(indices)) != len(indices):
        raise ValueError("Reranker returned a duplicate document index")


def is_valid_relevance_score(value: object) -> bool:
    """Check that a reranker score is a number that fits in a finite float32."""
    if isinstance(value, bool) or not isinstance(value, (int, float)):
        return False
    try:
        return math.isfinite(struct.unpack("!f", struct.pack("!f", float(value)))[0])
    except OverflowError:
        return False

```

### Core Architecture Module: `python/python/lancedb/util.py`
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright The LanceDB Authors


import binascii
import functools
import importlib
import json
import math
import os
import pathlib
import re
import sys
import warnings
from collections.abc import Sequence
from datetime import date, datetime, time, timedelta, timezone
from decimal import Decimal
from enum import Enum
from functools import singledispatch
from typing import Tuple, Union, Optional, Any, List
from urllib.parse import urlparse
from uuid import UUID

import numpy as np
import pyarrow as pa
import pyarrow.compute as pc
import pyarrow.fs as pa_fs
import pydantic

from ._lancedb import validate_table_name as native_validate_table_name
from .dependencies import (
    _check_for_pandas,
    _check_for_polars,
    pandas as pd,
    polars as pl,
)


def safe_import_adlfs():
    try:
        import adlfs

        return adlfs
    except ImportError:
        return None


adlfs = safe_import_adlfs()


def get_uri_scheme(uri: Union[str, pathlib.Path]) -> str:
    """
    Get the scheme of a URI. If the URI does not have a scheme, assume it is a file URI.

    Parameters
    ----------
    uri : str or pathlib.Path
        The URI to parse.

    Returns
    -------
    str: The scheme of the URI.
    """
    parsed = urlparse(str(uri))
    scheme = parsed.scheme
    if not scheme:
        scheme = "file"
    elif scheme in ["s3a", "s3n"]:
        scheme = "s3"
    elif len(scheme) == 1:
        # Windows drive names are parsed as the scheme
        # e.g. "c:\path" -> ParseResult(scheme="c", netloc="", path="/path", ...)
        # So we add special handling here for schemes that are a single character
        scheme = "file"
    return scheme


def get_uri_location(uri: Union[str, pathlib.Path]) -> str:
    """
    Get the location of a URI. If the parameter is not a url, assumes it is just a path

    Parameters
    ----------
    uri : str or pathlib.Path
        The URI to parse.

    Returns
    -------
    str: Location part of the URL, without scheme
    """
    uri_str = str(uri)
    parsed = urlparse(uri_str)
    if len(parsed.scheme) == 1:
        # Windows drive names are parsed as the scheme
        # e.g. "c:\path" -> ParseResult(scheme="c", netloc="", path="/path", ...)
        # So we add special handling here for schemes that are a single character
        return uri_str

    if not parsed.netloc:
        return parsed.path
    else:
        return parsed.netloc + parsed.path


def fs_from_uri(uri: str) -> Tuple[pa_fs.FileSystem, str]:
    """
    Get a PyArrow FileSystem from a URI, handling extra environment variables.
    """
    if get_uri_scheme(uri) == "s3":
        fs = pa_fs.S3FileSystem(
            endpoint_override=os.environ.get("AWS_ENDPOINT"),
            request_timeout=30,
            connect_timeout=30,
        )
        path = get_uri_location(uri)
        return fs, path

    elif get_uri_scheme(uri) == "az" and adlfs is not None:
        az_blob_fs = adlfs.AzureBlobFileSystem(
            account_name=os.environ.get("AZURE_STORAGE_ACCOUNT_NAME"),
            account_key=os.environ.get("AZURE_STORAGE_ACCOUNT_KEY"),
        )

        fs = pa_fs.PyFileSystem(pa_fs.FSSpecHandler(az_blob_fs))

        path = get_uri_location(uri)
        return fs, path

    return pa_fs.FileSystem.from_uri(uri)


def join_uri(base: Union[str, pathlib.Path], *parts: str) -> str:
    """
    Join a URI with multiple parts, handles both local and remote paths

    Parameters
    ----------
    base : str
        The base URI
    parts : str
        The parts to join to the base URI, each separated by the
        appropriate path separator for the URI scheme and OS
    """
    if isinstance(base, pathlib.Path):
        return base.joinpath(*parts)
    base = str(base)
    if get_uri_scheme(base) == "file":
        # using pathlib for local paths make this windows compatible
        # `get_uri_scheme` returns `file` for windows drive names (e.g. `c:\path`)
        return str(pathlib.Path(base, *parts))
    else:
        # there might be query parameters in the base URI
        url = urlparse(base)
        new_path = "/".join([p.rstrip("/") for p in [url.path, *parts]])
        return url._replace(path=new_path).geturl()


def attempt_import_or_raise(module: str, mitigation=None):
    """
    Import the specified module. If the module is not installed,
    raise an ImportError with a helpful message.

    Parameters
    ----------
    module : str
        The name of the module to import
    mitigation : Optional[str]
        The package(s) to install to mitigate the error.
        If not provided then the module name will be used.
    """
    try:
        return importlib.import_module(module)
    except ModuleNotFoundError as exc:
        missing = exc.name
        if missing == module or (
            missing is not None and module.startswith(f"{missing}.")
        ):
            raise ImportError(f"Please install {mitigation or module}") from None
        raise


def flatten_columns(tbl: pa.Table, flatten: Optional[Union[int, bool]] = None):
    """
    Flatten all struct columns in a table.

    Parameters
    ----------
    flatten: Optional[Union[int, bool]]
        If flatten is True, flatten all nested columns.
        If flatten is an integer, flatten the nested columns up to the
        specified depth.
        If unspecified, do not flatten the nested columns.
    """
    if flatten is True:
        while True:
            tbl = tbl.flatten()
            # loop through all columns to check if there is any struct column
            if any(pa.types.is_struct(col.type) for col in tbl.schema):
                continue
            else:
                break
    # `bool` is a subclass of `int`, so guard against it explicitly: `flatten=False`
    # (and `None`) must mean "do not flatten" rather than falling into the integer
    # branch and raising on the `flatten <= 0` check.
    elif isinstance(flatten, int) and not isinstance(flatten, bool):
        if flatten <= 0:
            raise ValueError(
                "Please specify a positive integer for flatten or the boolean "
                "value `True`"
            )
        while flatten > 0:
            tbl = tbl.flatten()
            flatten -= 1
    return tbl


def _format_field_path(path: List[str]) -> str:
    def format_segment(segment: str) -> str:
        if all(char.isalnum() or char == "_" for char in segment):
            return segment
        return f"`{segment.replace('`', '``')}`"

    return ".".join(format_segment(segment) for segment in path)


def _iter_vector_columns(
    field: pa.Field, path: List[str], dim: Optional[int] = None
) -> List[str]:
    field_path = [*path, field.name]
    if is_vector_column(field.type):
        vector_dim = infer_vector_column_dim(field.type)
        if dim is None or vector_dim == dim:
            return [_format_field_path(field_path)]
        return []
    if pa.types.is_struct(field.type):
        columns = []
        for idx in range(field.type.num_fields):
            columns.extend(_iter_vector_columns(field.type.field(idx), field_path, dim))
        return columns
    return []


def inf_vector_column_query(schema: pa.Schema, dim: Optional[int] = None) -> str:
    """
    Get the vector column name

    Parameters
    ----------
    schema : pa.Schema
        The schema of the vector column.

    Returns
    -------
    str: the vector column name.
    """
    vector_col_names = []
    for field in schema:
        vector_col_names.extend(_iter_vector_columns(field, [], dim))

    if len(vector_col_names) == 0 and dim is not None:
        # The query's dimension matched no column. If the schema is
        # unambiguous without that filter, the single vector column is still
        # the right one to search: a dimension mismatch is a query-execution
        # error, not a missing-column error.
        unfiltered = []
        for field in schema:
            unfiltered.extend(_iter_vector_columns(field, []))
        if len(unfiltered) == 1:
            return unfiltered[0]
        vector_col_names = unfiltered

    if len(vector_col_names) > 1:
        raise ValueError(
            "Schema has more than one vector column. "
            "Please specify the vector column name "
            f"for vector search. Candidates: {vector_col_names}"
        )
    if len(vector_col_names) == 0:
        raise ValueError(
            "There is no vector column in the data. "
            "Please specify the vector column name for vector search"
        )
    return vector_col_names[0]


def is_vector_column(data_type: pa.DataType) -> bool:
    """
    Check if the column is a vector column.

    Parameters
    ----------
    data_type : pa.DataType
        The data type of the column.

    Returns
    -------
    bool: True if the column is a vector column.
    """
    data_type = _unwrap_rank1_tensor_type(data_type)
    if pa.types.is_fixed_size_list(data_type) and (
        pa.types.is_floating(data_type.value_type)
        or pa.types.is_uint8(data_type.value_type)
    ):
        return True
    # LargeList can carry a discoverable vector dimension, but Lance does not
    # currently accept it as a vector column for query execution.
    elif pa.types.is_list(data_type):
        return is_vector_column(data_type.value_type)
    return False


def infer_vector_column_dim(data_type: pa.DataType) -> Optional[int]:
    data_type = _unwrap_rank1_tensor_type(data_type)
    if pa.types.is_fixed_size_list(data_type):
        return data_type.list_size
    if pa.types.is_list(data_type) or pa.types.is_large_list(data_type):
        return infer_vector_column_dim(data_type.value_type)
    return None


def _unwrap_rank1_tensor_type(dtype: pa.DataType) -> pa.DataType:
    if isinstance(dtype, pa.FixedShapeTensorType) and len(dtype.shape) == 1:
        return dtype.storage_type
    return dtype


_VECTOR_QUERY_TYPES = (list, tuple, np.ndarray
```

### Core Architecture Module: `python/python/lancedb/worker.py`
```
# SPDX-License-Identifier: Apache-2.0
# SPDX-FileCopyrightText: Copyright The LanceDB Authors

"""Types available in a LanceDB Enterprise Python Function module.

Use these imports with ``@lancedb.function(source="module")`` or
``FunctionDefinition.from_module(..., worker_api=True)``. The worker provides
Blob access during execution. ``Table[Row]`` annotates a generator that yields
one row at a time for a SQL table-returning Function.
"""

from . import functions as _functions
from ._blob_reader import BlobReader as BlobReader
from ._blob_writer import BlobWriter as BlobWriter
from .functions import Table as Table

__all__ = ["BlobReader", "BlobWriter", "Table"]


def _activate_worker(reader, writer):
    global BlobReader, BlobWriter
    BlobReader = reader
    BlobWriter = writer
    _functions._WORKER_MODULE_SOURCE = True

```

### Core Architecture Module: `python/src/util.rs`
```
// SPDX-License-Identifier: Apache-2.0
// SPDX-FileCopyrightText: Copyright The LanceDB Authors

use std::sync::Mutex;

use lancedb::DistanceType;
use pyo3::{
    PyResult,
    exceptions::{PyRuntimeError, PyValueError},
    pyfunction,
};
use rattler_conda_types::{MatchSpec, ParseStrictness};

/// A wrapper around a rust builder
///
/// Rust builders are often implemented so that the builder methods
/// consume the builder and return a new one. This is not compatible
/// with the pyo3, which, being garbage collected, cannot easily obtain
/// ownership of an object.
///
/// This wrapper converts the compile-time safety of rust into runtime
/// errors if any attempt to use the builder happens after it is consumed.
pub struct BuilderWrapper<T> {
    name: String,
    inner: Mutex<Option<T>>,
}

impl<T> BuilderWrapper<T> {
    pub fn new(name: impl AsRef<str>, inner: T) -> Self {
        Self {
            name: name.as_ref().to_string(),
            inner: Mutex::new(Some(inner)),
        }
    }

    pub fn consume<O>(&self, mod_fn: impl FnOnce(T) -> O) -> PyResult<O> {
        let mut inner = self.inner.lock().unwrap();
        let inner_builder = inner.take().ok_or_else(|| {
            PyRuntimeError::new_err(format!("{} has already been consumed", self.name))
        })?;
        let result = mod_fn(inner_builder);
        Ok(result)
    }
}

pub fn parse_distance_type(distance_type: impl AsRef<str>) -> PyResult<DistanceType> {
    match distance_type.as_ref().to_lowercase().as_str() {
        "l2" => Ok(DistanceType::L2),
        "cosine" => Ok(DistanceType::Cosine),
        "dot" => Ok(DistanceType::Dot),
        "hamming" => Ok(DistanceType::Hamming),
        _ => Err(PyValueError::new_err(format!(
            "Invalid distance type '{}'.  Must be one of l2, cosine, dot, or hamming",
            distance_type.as_ref()
        ))),
    }
}

#[pyfunction]
pub fn validate_table_name(table_name: &str) -> PyResult<()> {
    lancedb::utils::validate_table_name(table_name)
        .map_err(|e| PyValueError::new_err(e.to_string()))
}

#[pyfunction(name = "_validate_conda_requirement")]
pub fn validate_conda_requirement(requirement: &str) -> PyResult<()> {
    MatchSpec::from_str(requirement, ParseStrictness::Lenient)
        .map(|_| ())
        .map_err(|error| PyValueError::new_err(error.to_string()))
}

/// Parse field references with the same identifier syntax as Lance writes.
#[pyfunction(name = "_parse_field_path")]
pub fn parse_field_path(path: &str) -> PyResult<Vec<String>> {
    lance_core::datatypes::parse_field_path(path).map_err(|e| PyValueError::new_err(e.to_string()))
}

/// A wrapper around a LanceDB type to allow it to be used in Python
#[derive(Debug, Clone)]
pub struct PyLanceDB<T>(pub T);
/// Validate the Function retry wire contract using the same rules as Rust APIs.
#[pyo3::pyfunction]
pub fn validate_function_retry_policy(json: &str) -> pyo3::PyResult<()> {
    let policy: lancedb::function::FunctionRetryPolicy =
        serde_json::from_str(json).map_err(|error| {
            pyo3::exceptions::PyValueError::new_err(format!("invalid retry_policy: {error}"))
        })?;
    policy
        .validate()
        .map_err(|error| pyo3::exceptions::PyValueError::new_err(error.to_string()))
}

#[pyo3::pyfunction]
pub fn validate_function_error_classification(json: &str) -> pyo3::PyResult<()> {
    let classification: lancedb::function::FunctionErrorClassification = serde_json::from_str(json)
        .map_err(|error| {
            pyo3::exceptions::PyValueError::new_err(format!(
                "invalid error_classification: {error}"
            ))
        })?;
    classification
        .validate_options(false)
        .map_err(|error| pyo3::exceptions::PyValueError::new_err(error.to_string()))
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7011** (2026-12-23): **fix(python): prevent duplicate concurrent model loading in weak_lru**
  *Symptoms*: ### Summary  `weak_lru` releases its outer lookup lock before calling `group.cache(...)`, and `functools.lru_cache` releases its internal lock while running the wrapped function on a cache miss. When embedding functions backed by `weak_lru` run with `max_concurrency > 1` (`SentenceTransformerEmbeddings`, `GteEmbeddings` standard/MLX, and `InstructorEmbeddingFunction`), concurrent cold-start batches all miss simultaneously and load duplicate copies of the same model.  This change adds a per-`CacheGroup` `threading.RLock` in `weak_lru` and acquires it after releasing the outer lookup lock: - Concurrent calls sharing the same `CacheGroup` (same instance or equal instances) serialize so a missed value is computed once. - Distinct `CacheGroup`s still load in parallel, including hash-colliding `EmbeddingFunction` instances. - `RLock` preserves recursive and nested `@weak_lru` calls (such as `InstructorEmbeddingFunction._dimensions` calling `get_model()`), and releasing the outer lookup lock first keeps lock ordering one-way with weakref GC callbacks. - Transient load failures are not cached and release the lock cleanly for retries; model inference (`encode` / `run`) remains outside the lock so concurrent batches stay parallel.  ### Tests  Added deterministic concurrency, retry, GC, and copy/pickle regression tests in: - `python/python/tests/test_embedding_utils.py` - `python/python/tests/test_sentence_transformers_embeddings.py` - `python/python/tests/test_instructor_embeddings.py`

- **Issue #7009** (2026-12-23): **fix(python): preserve session in AsyncConnection.create_materialized_view**
  *Symptoms*: ## Summary  `AsyncConnection.create_materialized_view()` constructed `AsyncTable(inner)` without passing `session=self._session`, dropping the connection's `Session` on the returned `AsyncMaterializedView.table`. Every other `AsyncTable(...)` factory on `AsyncConnection` (`create_table`, `open_table`, and `clone_table`) passes `session=self._session`.  Without `self._session`, checks that rely on `AsyncTable._session` (such as `_check_accelerator_session_store_provider` during GPU-accelerated index creation) silently see `None`.  ## Changes  - `python/python/lancedb/db.py`: pass `session=self._session` when constructing `AsyncTable(inner, session=self._session)` in `AsyncConnection.create_materialized_view()`. - `python/python/tests/test_materialized_views.py`: add `test_async_create_materialized_view_preserves_session` verifying `mv.table._session is session` without requiring the `experimental-functions` feature build.  ## Verification  - **Before fix (red):** `python/.venv/bin/pytest python/python/tests/test_materialized_views.py -k "test_async_create_materialized_view_preserves_session" -vv`   - Failed with `AssertionError: assert None is Session(...)`. - **After fix (green):**   - `python/.venv/bin/pytest python/python/tests/test_materialized_views.py -q`: `69 passed, 49 skipped in 6.04s`. - **Format & lint:**   - `python/.venv/bin/ruff format --check python/python/lancedb/db.py python/python/tests/test_materialized_views.py`: `2 files already formatted`.   - `python/.ve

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

### Incident Patch 1: `4219d271` (2026-12-23)
**Commit Message**: fix(python): create a fresh RRFReranker per default async rerank call (#6996)

## Summary

Replace the shared mutable `RRFReranker()` default argument in
`AsyncFTSQuery.rerank()` and `AsyncVectorQuery.rerank()` with a private
sentinel `_DEFAULT_RERANKER`, creating a fresh `RRFReranker()` instance
on each omitted call while preserving `rerank(None)` to disable
reranking.

## Problem

Both `AsyncFTSQuery.rerank()` and `AsyncVectorQuery.rerank()` evaluated
`RRFReranker()` once at class-definition time. Every query calling
`.rerank()` without an explicit reranker shared the same mutable
`RRFReranker` instance process-wide, so mutating attributes such as `K`,
`score`, or `_concat_tables_args` on one query's reranker silently
affected all subsequent default-reranked async full-text and vector
queries.

Note: `AsyncHybridQuery.rerank()` already creates a fresh
`RRFReranker()` per call (using `None` as its default because it does
not disable reranking on `None`).

## Minimal reproduction

```python
f1 = (await table.search("hello", query_type="fts")).rerank()
f1._reranker.K = 1
f2 = (await table.search("world", query_type="fts")).rerank()
assert f2._reranker is not f1._reranker  # fails on

**File**: `python/python/lancedb/query.py` (modified, +9/-2)
```diff
@@ -1064,6 +1064,9 @@ def _hybrid_vector_ef(
 # Number of rows a vector or full-text search returns when no limit was set on
 # it (`DEFAULT_TOP_K` in the Rust query builder).
 _DEFAULT_SEARCH_LIMIT = 10
+# Sentinel distinguishing an omitted reranker (fresh RRFReranker per call)
+# from explicit None (which disables reranking).
+_DEFAULT_RERANKER: Any = object()
 
 
 def _single_search_rerank_page(
@@ -9316,8 +9319,10 @@ def _reranker_query_text(self) -> str:
 
     def rerank(
         self,
-        reranker: Optional[Reranker] = RRFReranker(),
+        reranker: Optional[Reranker] = _DEFAULT_RERANKER,
     ) -> AsyncFTSQuery:
+        if reranker is _DEFAULT_RERANKER:
+            reranker = RRFReranker()
         if reranker is not None and not isinstance(reranker, Reranker):
             raise ValueError("reranker must be an instance of Reranker class.")
 
@@ -9795,9 +9800,11 @@ def _force_local_namespace_execution(self) -> "AsyncVectorQuery":
 
     def rerank(
         self,
-        reranker: Optional[Reranker] = RRFReranker(),
+        reranker: Optional[Reranker] = _DEFAULT_RERANKER,
         query_string: Optional[str] = None,
     ) -> AsyncVectorQuery:
+        if reranker is _DEFAULT_RERANKER:
+            reranker = RRFReranker()
         if reranker is not None and not isinstance(reranker, Reranker):
             raise ValueError("reranker must be an instance of Reranker class.")
         if query_string is not None and not isinstance(query_string, str):
```

**File**: `python/python/tests/test_rerankers.py` (modified, +40/-0)
```diff
@@ -3291,6 +3291,46 @@ async def test_async_vector_query_rerank_none_clears_reranker_without_query_stri
         table.vector_search([0.0, 1.0]).rerank(None, query_string=123)  # type: ignore[arg-type]
 
 
+@pytest.mark.asyncio
+async def test_async_rerank_default_creates_fresh_rrf_reranker(tmp_path):
+    db = await lancedb.connect_async(tmp_path)
+    table = await db.create_table(
+        "docs",
+        [
+            {"id": 1, "text": "hello world", "vector": [0.0, 1.0]},
+            {"id": 2, "text": "world hello", "vector": [1.0, 0.0]},
+        ],
+    )
+
+    f1 = (await table.search("hello", query_type="fts")).rerank()
+    assert isinstance(f1._reranker, RRFReranker)
+    f1._reranker.K = 1
+    f2 = (await table.search("world", query_type="fts")).rerank()
+    assert isinstance(f2._reranker, RRFReranker)
+    assert f2._reranker is not f1._reranker
+    assert f2._reranker.K == 60
+
+    f_none = (await table.search("hello", query_type="fts")).rerank(None)
+    assert f_none._reranker is None
+
+    v1 = table.vector_search([0.0, 1.0]).rerank(query_string="hello")
+    assert isinstance(v1._reranker, RRFReranker)
+    v1._reranker.K = 2
+    v2 = table.vector_search([0.0, 1.0]).rerank(query_string="world")
+    assert isinstance(v2._reranker, RRFReranker)
+    assert v2._reranker is not v1._reranker
+    assert v2._reranker.K == 60
+    assert v2._reranker is not f2._reranker
+
+    v_missing = table.vector_search([0.0, 1.0])
+    with pytest.raises(ValueError, match="query_string must be provided"):
+        v_missing.rerank()
+    assert v_missing._reranker is None
+
+    with pytest.raises(ValueError, match="instance of Reranker"):
+        table.vector_search([0.0, 1.0]).rerank("bad", query_string="hello")  # type: ignore[arg-type]
+
+
 def test_sync_vector_query_rerank_validation_is_atomic(tmp_path):
     db = lancedb.connect(tmp_path)
     table = db.create_table(
```

---

### Incident Patch 2: `c969535c` (2026-12-23)
**Commit Message**: fix(python): prevent duplicate concurrent model loading in weak_lru (#7011)

### Summary

`weak_lru` releases its outer lookup lock before calling
`group.cache(...)`, and `functools.lru_cache` releases its internal lock
while running the wrapped function on a cache miss. When embedding
functions backed by `weak_lru` run with `max_concurrency > 1`
(`SentenceTransformerEmbeddings`, `GteEmbeddings` standard/MLX, and
`InstructorEmbeddingFunction`), concurrent cold-start batches all miss
simultaneously and load duplicate copies of the same model.

This change adds a per-`CacheGroup` `threading.RLock` in `weak_lru` and
acquires it after releasing the outer lookup lock:
- Concurrent calls sharing the same `CacheGroup` (same instance or equal
instances) serialize so a missed value is computed once.
- Distinct `CacheGroup`s still load in parallel, including
hash-colliding `EmbeddingFunction` instances.
- `RLock` preserves recursive and nested `@weak_lru` calls (such as
`InstructorEmbeddingFunction._dimensions` calling `get_model()`), and
releasing the outer lookup lock first keeps lock ordering one-way with
weakref GC callbacks.
- Transient load failures are not cached and release the lock 

**File**: `python/python/lancedb/embeddings/utils.py` (modified, +8/-2)
```diff
@@ -255,7 +255,9 @@ def weak_lru(maxsize=128):
     Each live instance gets its own cache of up to ``maxsize`` results, so
     different instances never evict each other's entries. Instances that compare
     equal share one cache. A cache is dropped when the last instance sharing
-    it is garbage collected, so memory usage stays bounded.
+    it is garbage collected, so memory usage stays bounded. Concurrent calls
+    sharing a cache serialize so a missed value is computed once, while
+    distinct caches compute in parallel.
 
     Parameters
     ----------
@@ -302,6 +304,9 @@ def __eq__(self, other):
         class CacheGroup:
             def __init__(self):
                 self.members = {}
+                # Serialize concurrent misses within this group without blocking
+                # other groups or recursive calls on the same thread.
+                self.lock = threading.RLock()
 
                 @functools.lru_cache(maxsize)
                 def cached(key, *a, **kw):
@@ -349,7 +354,8 @@ def inner(self, *args, **kwargs):
                 if group not in bucket:
                     bucket.append(group)
                 group.add(self, instance_hash)
-            return group.cache(InstanceKey(self), *args, **kwargs)
+            with group.lock:
+                return group.cache(InstanceKey(self), *args, **kwargs)
 
         return inner
 
```

**File**: `python/python/tests/test_embedding_utils.py` (modified, +235/-0)
```diff
@@ -2,8 +2,10 @@
 # SPDX-FileCopyrightText: Copyright The LanceDB Authors
 
 import gc
+import threading
 import time
 import weakref
+from concurrent.futures import ThreadPoolExecutor
 
 import pytest
 from lancedb.embeddings.utils import RateLimiter, weak_lru
@@ -494,6 +496,239 @@ def load(self, revision):
     assert different.load("first") is independent
 
 
+@pytest.mark.parametrize("shared_equal_instances", [False, True])
+def test_weak_lru_concurrent_cold_miss_computes_once(shared_equal_instances):
+    calls = []
+    calls_lock = threading.Lock()
+    start = threading.Barrier(4, timeout=5)
+    duplicate = threading.Event()
+
+    class Payload:
+        pass
+
+    class Model:
+        def __init__(self, key):
+            self.key = key
+
+        def __eq__(self, other):
+            return isinstance(other, Model) and self.key == other.key
+
+        def __hash__(self):
+            return hash(self.key)
+
+        @weak_lru(maxsize=1)
+        def load(self):
+            with calls_lock:
+                calls.append(self.key)
+                count = len(calls)
+            if count == 1:
+                duplicate.wait(timeout=0.2)
+            else:
+                duplicate.set()
+            return Payload()
+
+    models = (
+        [Model("shared") for _ in range(4)]
+        if shared_equal_instances
+        else [Model("shared")] * 4
+    )
+
+    def worker(model):
+        start.wait()
+        return model.load()
+
+    with ThreadPoolExecutor(max_workers=4) as pool:
+        futures = [pool.submit(worker, model) for model in models]
+        results = [future.result(timeout=5) for future in futures]
+
+    assert len(calls) == 1
+    assert not duplicate.is_set()
+    assert all(result is results[0] for result in results)
+    assert models[0].load() is results[0]
+    assert len(calls) == 1
+
+    model_refs = [weakref.ref(model) for model in models]
+    payload_ref = weakref.ref(results[0])
+    del models, results, futures
+    gc.collect()
+    assert all(ref() is None for ref in model_refs)
+    assert payload_ref() is None
+
+
+def test_weak_lru_distinct_groups_load_in_parallel_even_on_hash_collision():
+    calls = []
+    calls_lock = threading.Lock()
+    both_loading = threading.Barrier(2, timeout=5)
+
+    class Model:
+        def __init__(self, key):
+            self.key = key
+
+        def __eq__(self, other):
+            return isinstance(other, Model) and self.key == other.key
+
+        def __hash__(self):
+            return 1  # force a hash collision between unequal instances
+
+        @weak_lru(maxsize=1)
+        def load(self):
+            with calls_lock:
+                calls.append(self.key)
+            both_loading.wait()
+            return (self.key, object())
+
+    first, second = Model("a"), Model("b")
+    with ThreadPoolExecutor(max_workers=2) as pool:
+        future_a = pool.submit(first.load)
+        future_b = pool.submit(second.load)
+        result_a = future_a.result(timeout=5)
+        result_b = future_b.result(timeout=5)
+
+    assert result_a[0] == "a"
+    assert result_b[0] == "b"
+    assert result_a is not result_b
+    assert first.load() is result_a
+    assert second.load() is result_b
+    assert sorted(calls) == ["a", "b"]
+
+
+def test_weak_lru_reentrant_and_nested_calls_do_not_deadlock():
+    fib_calls = []
+    model_loads = []
+
+    class Model:
+        @weak_lru(maxsize=8)
+        def fib(self, n):
+            fib_calls.append(n)
+            if n <= 1:
+                return n
+            return self.fib(n - 1) + self.fib(n - 2)
+
+        @weak_lru(maxsize=1)
+        def load_model(self):
+            model_loads.append(1)
+            return [0.0, 1.0, 2.0]
+
+        @weak_lru(maxsize=1)
+        def dims(self):
+            return len(self.load_model())
+
+    model = Model()
+    assert model.fib(6) == 8
+    assert sorted(fib_calls) == [0, 1, 2, 3, 4, 5, 6]
+    assert model.dims() == 3
+    assert model.dims() == 3
+    assert model_loads == [1]
+
+
+def test_weak_lru_transient_failure_is_not_cached_and_allows_retry():
+    attempts = 0
+    attempts_lock = threading.Lock()
+    first_entered = threading.Event()
+    release_first = threading.Event()
+    first_exited = threading.Event()
+    second_started = threading.Event()
+    second_entered = threading.Event()
+    saw_first_exited = None
+
+    class Payload:
+        pass
+
+    class Model:
+        def __hash__(self):
+            if first_entered.is_set():
+                second_started.set()
+            return 1
+
+        @weak_lru(maxsize=1)
+        def load(self):
+            nonlocal attempts, saw_first_exited
+            with attempts_lock:
+                attempts += 1
+                attempt = attempts
+            if attempt == 1:
+                first_entered.set()
+                try:
+                    assert release_first.wait(timeout=5)
+                    raise OSError("transient load failure")
+         
```

**File**: `python/python/tests/test_instructor_embeddings.py` (modified, +149/-0)
```diff
@@ -1,6 +1,12 @@
 # SPDX-License-Identifier: Apache-2.0
 # SPDX-FileCopyrightText: Copyright The LanceDB Authors
 
+import copy
+import pickle
+import sys
+import threading
+import types
+from concurrent.futures import ThreadPoolExecutor
 from types import SimpleNamespace
 
 import numpy as np
@@ -292,3 +298,146 @@ def test_instructor_masked_output_rows(monkeypatch):
     func = _fake_instructor(monkeypatch, results=[result])
     with pytest.raises(ValueError, match="invalid"):
         func.generate_embeddings(["text"])
+
+
+@pytest.mark.parametrize("retry_after_failure", [False, True])
+def test_instructor_concurrent_model_loading(monkeypatch, retry_after_failure):
+    loads = []
+    failed_attempts = 0
+    load_lock = threading.Lock()
+    duplicate = threading.Event()
+    encode_barrier = threading.Barrier(4, timeout=5)
+    fail_loads = retry_after_failure
+
+    class CountingInstructorModel:
+        def __init__(self, name, device):
+            nonlocal failed_attempts
+            if fail_loads:
+                with load_lock:
+                    failed_attempts += 1
+                raise OSError("offline")
+            with load_lock:
+                loads.append((name, device))
+                count = len(loads)
+            if count == 1:
+                duplicate.wait(timeout=0.2)
+            else:
+                duplicate.set()
+            self.include_prompt = None
+
+        def set_pooling_include_prompt(self, include_prompt):
+            self.include_prompt = include_prompt
+
+        def encode(self, texts, prompt, **kwargs):
+            encode_barrier.wait()
+            return np.array([[float(len(text)), 1.0] for text in texts])
+
+    fake_st = types.ModuleType("sentence_transformers")
+    fake_st.SentenceTransformer = CountingInstructorModel
+    monkeypatch.setitem(sys.modules, "sentence_transformers", fake_st)
+    monkeypatch.setitem(sys.modules, "torch", types.ModuleType("torch"))
+
+    func = (
+        get_registry()
+        .get("instructor")
+        .create(
+            name=f"org/instructor-concurrent-{retry_after_failure}",
+            batch_size=1,
+            max_concurrency=4,
+            max_retries=0,
+        )
+    )
+    texts = ["a", "bb", "ccc", "dddd"]
+    expected = [[1.0, 1.0], [2.0, 1.0], [3.0, 1.0], [4.0, 1.0]]
+
+    if retry_after_failure:
+        with pytest.raises(OSError, match="offline"):
+            func.compute_source_embeddings_with_retry(texts)
+        assert failed_attempts >= 1
+        assert loads == []
+        fail_loads = False
+
+    first = func.compute_source_embeddings_with_retry(texts)
+    second = func.compute_source_embeddings_with_retry(texts)
+
+    assert len(loads) == 1
+    assert not duplicate.is_set()
+    assert func.get_model().include_prompt is False
+    assert first == expected
+    assert second == expected
+
+    for clone in (
+        pickle.loads(pickle.dumps(func)),
+        copy.deepcopy(func),
+        func.model_copy(deep=True),
+    ):
+        assert clone.compute_source_embeddings_with_retry(texts) == expected
+    assert len(loads) == 1
+
+
+def test_instructor_concurrent_ndims_and_embedding_loads_model_once(monkeypatch):
+    loads = []
+    foo_probes = 0
+    state_lock = threading.Lock()
+    start = threading.Barrier(4, timeout=5)
+    duplicate_load = threading.Event()
+    duplicate_probe = threading.Event()
+
+    class CountingInstructorModel:
+        def __init__(self, name, device):
+            with state_lock:
+                loads.append((name, device))
+                count = len(loads)
+            if count == 1:
+                duplicate_load.wait(timeout=0.2)
+            else:
+                duplicate_load.set()
+            self.include_prompt = None
+
+        def set_pooling_include_prompt(self, include_prompt):
+            self.include_prompt = include_prompt
+
+        def encode(self, texts, prompt, **kwargs):
+            nonlocal foo_probes
+            if texts == ["foo"]:
+                with state_lock:
+                    foo_probes += 1
+                    probe_count = foo_probes
+                if probe_count == 1:
+                    duplicate_probe.wait(timeout=0.05)
+                else:
+                    duplicate_probe.set()
+            return np.array([[float(len(text)), 1.0] for text in texts])
+
+    fake_st = types.ModuleType("sentence_transformers")
+    fake_st.SentenceTransformer = CountingInstructorModel
+    monkeypatch.setitem(sys.modules, "sentence_transformers", fake_st)
+    monkeypatch.setitem(sys.modules, "torch", types.ModuleType("torch"))
+
+    func = (
+        get_registry()
+        .get("instructor")
+        .create(name="org/instructor-concurrent-ndims", max_retries=0)
+    )
+
+    def run_ndims():
+        start.wait()
+        return func.ndims()
+
+    def run_embed():
+        start.wait()
+        return func.compute_source_embeddings(["hello"])
+
+    with ThreadPoolExecutor(max_workers=4) as po
```

**File**: `python/python/tests/test_sentence_transformers_embeddings.py` (modified, +150/-0)
```diff
@@ -1,8 +1,11 @@
 # SPDX-License-Identifier: Apache-2.0
 # SPDX-FileCopyrightText: Copyright The LanceDB Authors
 
+import copy
 import gc
+import pickle
 import sys
+import threading
 import types
 import weakref
 from typing import Any, cast
@@ -672,3 +675,150 @@ def encode(self, texts, **kwargs):
     changed.device = "mps"
     assert changed.embedding_model.device == "mps"
     assert original.embedding_model.device == "cpu"
+
+
+@pytest.mark.parametrize("provider", ["sentence-transformers", "gte-text"])
+@pytest.mark.parametrize("retry_after_failure", [False, True])
+def test_concurrent_model_loading(monkeypatch, provider, retry_after_failure):
+    loads = []
+    failed_attempts = 0
+    load_lock = threading.Lock()
+    duplicate = threading.Event()
+    encode_barrier = threading.Barrier(4, timeout=5)
+    fail_loads = retry_after_failure
+
+    class CountingModel:
+        def __init__(self, name, **kwargs):
+            nonlocal failed_attempts
+            if fail_loads:
+                with load_lock:
+                    failed_attempts += 1
+                raise OSError("offline")
+            with load_lock:
+                loads.append(name)
+                count = len(loads)
+            if count == 1:
+                duplicate.wait(timeout=0.2)
+            else:
+                duplicate.set()
+
+        def encode(self, texts, **kwargs):
+            encode_barrier.wait()
+            return np.array([[float(len(text)), 1.0] for text in texts])
+
+    fake_module = types.ModuleType("sentence_transformers")
+    fake_module.SentenceTransformer = CountingModel
+    monkeypatch.setitem(sys.modules, "sentence_transformers", fake_module)
+
+    func = (
+        get_registry()
+        .get(provider)
+        .create(
+            name=f"org/{provider}-concurrent-{retry_after_failure}",
+            batch_size=1,
+            max_concurrency=4,
+            max_retries=0,
+        )
+    )
+    texts = ["a", "bb", "ccc", "dddd"]
+    expected = [[1.0, 1.0], [2.0, 1.0], [3.0, 1.0], [4.0, 1.0]]
+
+    if retry_after_failure:
+        with pytest.raises(OSError, match="offline"):
+            func.compute_source_embeddings_with_retry(texts)
+        assert failed_attempts >= 1
+        assert loads == []
+        fail_loads = False
+
+    first = func.compute_source_embeddings_with_retry(texts)
+    second = func.compute_source_embeddings_with_retry(texts)
+
+    assert len(loads) == 1
+    assert not duplicate.is_set()
+    assert first == expected
+    assert second == expected
+
+    for clone in (
+        pickle.loads(pickle.dumps(func)),
+        copy.deepcopy(func),
+        func.model_copy(deep=True),
+    ):
+        assert clone.compute_source_embeddings_with_retry(texts) == expected
+    assert len(loads) == 1
+
+
+@pytest.mark.parametrize("retry_after_failure", [False, True])
+def test_gte_mlx_concurrent_model_loading(monkeypatch, retry_after_failure):
+    loads = []
+    failed_attempts = 0
+    load_lock = threading.Lock()
+    duplicate = threading.Event()
+    run_barrier = threading.Barrier(4, timeout=5)
+    fail_loads = retry_after_failure
+
+    class FakeMlxModel:
+        dims = 2
+
+        def __init__(self):
+            nonlocal failed_attempts
+            if fail_loads:
+                with load_lock:
+                    failed_attempts += 1
+                raise OSError("offline")
+            with load_lock:
+                loads.append("gte-mlx")
+                count = len(loads)
+            if count == 1:
+                duplicate.wait(timeout=0.2)
+            else:
+                duplicate.set()
+
+        def run(self, texts, *, normalize=True):
+            run_barrier.wait()
+            return np.array([[float(len(text)), 1.0] for text in texts])
+
+    fake_mlx_module = types.ModuleType("lancedb.embeddings.gte_mlx_model")
+    fake_mlx_module.Model = FakeMlxModel
+    monkeypatch.setitem(
+        sys.modules, "lancedb.embeddings.gte_mlx_model", fake_mlx_module
+    )
+    monkeypatch.setattr(
+        lancedb.embeddings, "gte_mlx_model", fake_mlx_module, raising=False
+    )
+
+    func = (
+        get_registry()
+        .get("gte-text")
+        .create(
+            mlx=True,
+            device="mps" if retry_after_failure else "cpu",
+            batch_size=1,
+            max_concurrency=4,
+            max_retries=0,
+        )
+    )
+    texts = ["a", "bb", "ccc", "dddd"]
+    expected = [[1.0, 1.0], [2.0, 1.0], [3.0, 1.0], [4.0, 1.0]]
+
+    if retry_after_failure:
+        with pytest.raises(OSError, match="offline"):
+            func.compute_source_embeddings_with_retry(texts)
+        assert failed_attempts >= 1
+        assert loads == []
+        fail_loads = False
+
+    first = func.compute_source_embeddings_with_retry(texts)
+    second = func.compute_source_embeddings_with_retry(texts)
+
+    assert len(loads) == 1
+    assert not duplicate.is_set()
+    assert first == expected
+    assert second == expected
+
+   
```

---

### Incident Patch 3: `da06afff` (2026-12-23)
**Commit Message**: fix(python): keep QueryTable pushdown for PyArrow readahead on branches (#7007)

## Summary

`PyarrowScannerAdapter._can_forward_readahead_hints()` previously gated
its namespace `QueryTable` pushdown guard on `current_branch() is None`
(when `_route_pushdown_to_rust` is `False`). On non-`main` branches,
passing `batch_readahead` or `fragment_readahead` through
`PyarrowDatasetAdapter` forwarded those hints to the query builder,
which triggered `_requires_local_namespace_execution()` and silently
executed the scan in Embedded mode instead of pushing `QueryTable` to
the namespace server.

This fix returns `False` from `_can_forward_readahead_hints()` whenever
a namespace client with `"QueryTable"` pushdown is configured, matching:
- its own docstring ("tables with Namespace `QueryTable` pushdown keep
the legacy debug-log ignore behavior"), and
- `LanceTable._uses_python_query_pushdown` and
`AsyncTable._uses_python_query_pushdown`, both of which push down branch
and pinned-version handles so the server authorizes and reads the
selected snapshot.

## Changes

- `python/python/lancedb/integrations/pyarrow.py`: return `False` in
`PyarrowScannerAdapter._can_forward_readahead_hints()` when

**File**: `python/python/lancedb/integrations/pyarrow.py` (modified, +1/-5)
```diff
@@ -110,11 +110,7 @@ def _can_forward_readahead_hints(self) -> bool:
             getattr(self.table, "_namespace_client", None) is not None
             and "QueryTable" in pushdown_ops
         ):
-            if getattr(self.table, "_route_pushdown_to_rust", False):
-                return False
-            current_branch = getattr(self.table, "current_branch", None)
-            if current_branch is None or current_branch() is None:
-                return False
+            return False
         inner = self.table._table._inner
         if hasattr(inner, "_has_rte_spec_sync") and inner._has_rte_spec_sync():
             return False
```

**File**: `python/python/tests/test_namespace.py` (modified, +8/-1)
```diff
@@ -2272,12 +2272,19 @@ def test_lance_table_scan_memory_bounds_are_not_pushed_down(
         assert sorted(result.column("id").to_pylist()) == [1, 2, 3]
         assert namespace_client.requests == []
 
-    def test_pyarrow_adapter_readahead_preserves_namespace_pushdown(self, tmp_path):
+    @pytest.mark.parametrize("branch", [None, "feat"])
+    def test_pyarrow_adapter_readahead_preserves_namespace_pushdown(
+        self, tmp_path, branch
+    ):
         from lancedb.integrations.pyarrow import PyarrowDatasetAdapter
 
         namespace_client = _NamespaceClient()
         db = lancedb.connect(str(tmp_path / "db"))
         table = db.create_table("hist", data=[{"id": 99}])
+        if branch is not None:
+            table.branches.create(branch)
+            table = db.open_table("hist", branch=branch)
+            assert table.current_branch() == branch
         table._namespace_path = ["geneva"]
         table._namespace_client = namespace_client
         table._pushdown_operations = {"QueryTable"}
```

#### Recent Merged Pull Requests:
- **PR #7012** (2026-12-23): perf(nodejs): index batch columns once in alignBatch (@CraftCamp1)
- **PR #7011** (2026-12-23): fix(python): prevent duplicate concurrent model loading in weak_lru (@anuidy)
- **PR #7009** (2026-12-23): fix(python): preserve session in AsyncConnection.create_materialized_view (@Hemanth-Chilakala)
- **PR #7007** (2026-12-23): fix(python): keep QueryTable pushdown for PyArrow readahead on branches (@Hemanth-Chilakala)
- **PR #7006** (2026-12-23): fix(python): balance associative AND/OR chains in PyExpr (@leninworld)
- **PR #7004** (2026-12-23): fix(nodejs): preserve timestamp and date conversion inside LargeList, Struct, and Map containers (@LeoLin990405)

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

## X. python): create a fresh RRFReranker per default async rerank call

**RULE**:
When implementing operations in `python/python/lancedb/query.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4219d271`: python): create a fresh RRFReranker per default async rerank call. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/python/lancedb/query.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
# Sentinel distinguishing an omitted reranker (fresh RRFReranker per call)
# from explicit None (which disables reranking).
_DEFAULT_RERANKER: Any = object()
        reranker: Optional[Reranker] = _DEFAULT_RERANKER,
        if reranker is _DEFAULT_RERANKER:
            reranker = RRFReranker()
        reranker: Optional[Reranker] = _DEFAULT_RERANKER,
        if reranker is _DEFAULT_RERANKER:
            reranker = RRFReranker()
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        reranker: Optional[Reranker] = RRFReranker(),
        reranker: Optional[Reranker] = RRFReranker(),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4219d271` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

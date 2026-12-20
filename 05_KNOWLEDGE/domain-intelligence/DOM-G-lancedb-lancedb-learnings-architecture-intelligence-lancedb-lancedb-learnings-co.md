# Domain G — Architecture Intelligence: Architecture Intelligence: lancedb-lancedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb-lancedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T22:52:40.524Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lancedb-lancedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb-lancedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T22:52:40.524Z`  
> **Learning ID**: `LEARN-EVO-lancedb-lancedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb-lancedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source**: github ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Source Version**: `29f39574`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T22:52:29.484Z  
> **Learning ID**: `learn-github-lancedb-lancedb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): lancedb/lancedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T22:52:29.477Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12115 stars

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


def _validated_embedding_rows(result: np.ndarray, count: int, provider: str) -> list:
    if (
        not isinstance(result, np.ndarray)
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

    def __call__(self, text):
        # Get the embedding with retry
        if len(self.retry_kwargs) > 0:

            @retry(**self.retry_kwargs)
            def embed_func(c):
                return self.func(c.tolist())

        else:

            def embed_func(c):
                return self.func(c.tolist())

        if self.rate_limiter_kwargs:
            limiter = RateLimiter(
                max_calls=self.rate_limiter_kwargs["max_calls"],
                period=self.rate_limiter_kwargs["period"],
            )
            embed_func = limiter(embed_func)
        batches = self.to_batches(text)
        embeds = [emb for c in batches for emb in embed_func(c)]
        return embeds

    def __repr__(self):
        return f"EmbeddingFunction(func={self.func})"

    def rate_limit(self, max_calls=0.9, period=1.0):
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
    it is garbage collected, so memory usage stays bounded.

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

            def add(self, instance, instance_hash):
                identity = id(instance)
                if identity in self.members:
                    return

                def remove(ref):
                    with lock:
                        if self.members.get(identity) is ref:
                            del self.members[identity]
                            if not self.members:
                                bucket = groups[instance_hash]
                                bucket.remove(self)
                                if not bucket:
                                    del groups[instance_hash]

                self.members[identity] = weakref.ref(instance, remove)

        @functools.wraps(func)
        def inner(self, *args, **kwargs):
            instance_hash = hash(self)
            with lock:
                for group in tuple(groups.get(instance_hash, ())):
                    if group.matches(self):
                        break
                else:
                    group = CacheGroup()
                # A weakref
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

import pyarrow as pa


def check_reranker_result(result):
    if not isinstance(result, pa.Table):  # Enforce type
        raise TypeError(
            f"rerank_hybrid must return a pyarrow.Table, got {type(result)}"
        )

    # Enforce that `_relevance_score` column is present in the result of every
    # rerank_hybrid method
    if "_relevance_score" not in result.column_names:
        raise ValueError(
            "rerank_hybrid must return a pyarrow.Table with a column"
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
- **Issue #6646** (2026-12-20): **fix(python): replace withdrawn default model in WatsonxReranker**
  *Symptoms*: This PR fixes [issue #6645](https://github.com/lancedb/lancedb/issues/6645).  - Changes `WatsonxReranker`'s default model to the available `intfloat/multilingual-e5-large` reranker. - Stops advertising the two deprecated slate v2 embedding models for new tables while preserving their dimension lookups for existing tables. - Updates the Watsonx reranking and embedding documentation. - Adds regression coverage for the new reranker default and the deprecated embedding-model list.  ## Behavior notes  - Relevance scores now come from a different model, so their absolute values can differ from ms-marco's scores. - Anyone who passes `model_name` explicitly is unaffected. - The default Watsonx embedding `name` is unchanged so existing tables with stored metadata continue to reload with the same model.  IBM's model-lifecycle page and public model-list endpoint identify `intfloat/multilingual-e5-large` as an available reranker, but IBM's embedding and reranking task table still marks only ms-marco for reranking. This PR follows the public model-list endpoint because the task-table model was withdrawn in August 2026.  ## Validation  Local layout: `source/` is this branch, `pristine/` is base commit 0d9962ca, `venv/` has the `lancedb` 0.43.0b15 wheel, pytest and ruff 0.9.9. The wheel's native module was copied next to each checkout's Python sources, so the tests run the checked-out Python code without a Rust build.  From `source/python`:  ```bash PYTHONPATH=$PWD/python ../../venv/bin/pyt

- **Issue #6643** (2026-12-20): **fix(python): accept Arrow list scalars as query vectors in search**
  *Symptoms*: `Table.search()` and `AsyncTable.search()` don't accept a PyArrow list scalar as the query vector. Indexing a vector column of an Arrow table returns one (`FixedSizeListScalar` for a fixed-size vector column), so searching with a vector taken from an existing row fails:  ```python import lancedb  db = lancedb.connect("memory://") table = db.create_table("items", [{"id": i, "vector": [float(i), 0.0]} for i in range(3)]) table.search(table.to_arrow()["vector"][2]).limit(1).to_list() # TypeError: Unsupported query type: <class 'pyarrow.lib.FixedSizeListScalar'> ```  The async `search()` raises `Column 'vector' has no registered embedding function` for the same value, although `table.query().nearest_to(scalar)` already accepts it. This is the Arrow counterpart of #6587, which fixed the same thing for pandas and polars Series.  Both `search()` methods now unwrap a `ListScalar`, `LargeListScalar`, `FixedSizeListScalar` or list-view scalar to the Arrow array it holds, which the existing vector path already handles. A list scalar of vectors becomes a batch query. A null scalar raises `ValueError("Query vector must not be null")`. Without that check, `.values` would be `None` and the call would silently turn into an unfiltered scan. `MapScalar` (a `ListScalar` subclass) is left alone.  **Testing**  - New tests in `test_query.py` cover fixed-size, list and large-list scalars (sync and async, `auto` and `vector` query types), a vector read back from the table, a batch scalar, null and e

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

### Incident Patch 1: `a253d160` (2026-12-20)
**Commit Message**: fix(python): refresh and exclude cached AssetFeed client on copy and pickle (#6621)

### Summary
Refresh or exclude the cached `_client` on `AssetFeedEmbeddings` during
`model_copy`, `copy.deepcopy`, and `pickle` (matching `#6483`, `#6597`,
`#6602`, and `#6617`).

### Root cause
`AssetFeedEmbeddings._client` is a `@cached_property` holding an
`openai.OpenAI` client (with an HTTP connection pool and locks), built
from `self.api_key` (or `ASSETFEED_API_KEY` env fallback) against
`ASSETFEED_BASE_URL` with `max_retries=0`.
- `model_copy(update={"api_key": ...})` kept the original `_client`,
silently sending requests with the previous API key.
- `model_copy(deep=True)`, `copy.deepcopy(provider)`, and
`pickle.dumps(provider)` crashed on the live client's locks (for
example, `TypeError: cannot pickle '_thread.RLock' object`).

### Changes
- `python/python/lancedb/embeddings/assetfeed.py`:
- `model_copy`: strips `_client` from a shallow copy *before*
`super(AssetFeedEmbeddings, source).model_copy(...)` when `deep=True` or
when `update` includes `api_key` (leaving `self` untouched and reusing
`_client` for unrelated updates such as `batch_size`, matching `#6602`
and `#6606`).
- `__deepcopy_

**File**: `python/python/lancedb/embeddings/assetfeed.py` (modified, +29/-1)
```diff
@@ -5,7 +5,7 @@
 import os
 import threading
 from functools import cached_property
-from typing import List, Literal, Optional
+from typing import Any, List, Literal, Optional
 
 from pydantic import Field
 
@@ -154,6 +154,34 @@ def _request(self, batch: List[str], input_type: str):
         )
         return getattr(response, "data", None)
 
+    def model_copy(self, *, update=None, deep=False):
+        source = self
+        if deep or (update and not update.keys().isdisjoint({"api_key"})):
+            # Remove the live client before Pydantic copies its locks or reuses
+            # credentials from the original instance.
+            source = self.__copy__()
+            source.__dict__.pop("_client", None)
+        return super(AssetFeedEmbeddings, source).model_copy(update=update, deep=deep)
+
+    def __deepcopy__(self, memo=None):
+        # Deep-copy the configuration without copying the live HTTP pool.
+        if memo is None:
+            memo = {}
+        source = self.__copy__()
+        source.__dict__.pop("_client", None)
+        copied = super(AssetFeedEmbeddings, source).__deepcopy__(memo)
+        memo.pop(id(source), None)
+        memo[id(self)] = copied
+        return copied
+
+    def __getstate__(self) -> dict[str, Any]:
+        # The SDK client owns an HTTP connection pool and thread locks.
+        state = super().__getstate__()
+        state["__dict__"] = {
+            k: v for k, v in state["__dict__"].items() if k != "_client"
+        }
+        return state
+
     @cached_property
     def _client(self):
         openai = attempt_import_or_raise("openai")
```

**File**: `python/python/tests/test_assetfeed_embeddings.py` (modified, +105/-0)
```diff
@@ -223,3 +223,108 @@ def test_no_retry_on_auth_error(assetfeed_api, monkeypatch):
     with pytest.raises(Exception):
         func.compute_source_embeddings_with_retry(["alpha"])
     assert len(requests) == 1
+
+
+def test_assetfeed_client_copy_deepcopy_pickle_with_fake_client(monkeypatch):
+    import copy
+    import pickle
+    import threading
+    from types import SimpleNamespace
+
+    class FakeOpenAI:
+        def __init__(self, *, base_url, api_key, max_retries):
+            self.base_url = base_url
+            self.api_key = api_key
+            self.max_retries = max_retries
+            self._lock = threading.Lock()
+
+    monkeypatch.setattr(
+        "lancedb.embeddings.assetfeed.attempt_import_or_raise",
+        lambda name: SimpleNamespace(OpenAI=FakeOpenAI),
+    )
+    registry = get_registry()
+    monkeypatch.setattr(registry, "_variables", {})
+    registry.set_var("k1", "secret-one")
+    registry.set_var("k2", "secret-two")
+
+    provider = AssetFeedEmbeddings.create(api_key="$var:k1")
+    orig_client = provider._client
+    assert orig_client.api_key == "secret-one"
+
+    # Unrelated copies reuse the existing client/pool.
+    assert provider.model_copy()._client is orig_client
+    assert provider.model_copy(update={})._client is orig_client
+    assert provider.model_copy(update={"batch_size": 2})._client is orig_client
+
+    # Changing api_key drops _client without leaking secrets into metadata.
+    rekeyed = provider.model_copy(update={"api_key": "$var:k2"})
+    assert "_client" not in rekeyed.__dict__
+    rekeyed_client = rekeyed._client
+    assert rekeyed_client is not orig_client
+    assert rekeyed_client.api_key == "secret-two"
+    assert provider._client is orig_client
+    assert "secret-two" not in str(rekeyed.safe_model_dump())
+
+    # deep=True strips _client before Pydantic deep-copies locks.
+    deep_copied = provider.model_copy(deep=True)
+    assert "_client" not in deep_copied.__dict__
+    assert provider._client is orig_client
+    deep_updated = provider.model_copy(deep=True, update={"batch_size": 4})
+    assert "_client" not in deep_updated.__dict__
+    assert deep_updated.batch_size == 4
+    assert provider._client is orig_client
+
+    # copy.deepcopy drops _client and preserves DAG memo identity.
+    pair = copy.deepcopy([provider, provider])
+    assert pair[0] is pair[1]
+    assert "_client" not in pair[0].__dict__
+    assert provider._client is orig_client
+    assert pair[0]._client is not orig_client
+
+    # pickle excludes _client without mutating provider.
+    restored = pickle.loads(pickle.dumps(provider))
+    assert provider._client is orig_client
+    assert "_client" not in restored.__dict__
+    assert restored.safe_model_dump() == provider.safe_model_dump()
+    restored_client = restored._client
+    assert restored_client is not orig_client
+    assert restored_client.api_key == "secret-one"
+
+
+def test_assetfeed_api_client_copy_deepcopy_pickle(assetfeed_api, monkeypatch):
+    import copy
+    import pickle
+
+    requests, _ = assetfeed_api
+    registry = get_registry()
+    monkeypatch.setattr(registry, "_variables", {})
+    registry.set_var("rotated", "rotated-assetfeed-key")
+    provider = AssetFeedEmbeddings.create()
+    provider.compute_query_embeddings("alpha")
+    orig_client = provider._client
+
+    rekeyed = provider.model_copy(update={"api_key": "$var:rotated"})
+    rekeyed.compute_query_embeddings("alpha")
+    provider.compute_query_embeddings("alpha")
+
+    deep_copied = copy.deepcopy(provider)
+    assert "_client" not in deep_copied.__dict__
+    deep_copied.compute_query_embeddings("alpha")
+
+    model_deep_copied = provider.model_copy(deep=True)
+    assert "_client" not in model_deep_copied.__dict__
+    model_deep_copied.compute_query_embeddings("alpha")
+
+    restored = pickle.loads(pickle.dumps(provider))
+    assert "_client" not in restored.__dict__
+    restored.compute_query_embeddings("alpha")
+
+    assert provider._client is orig_client
+    assert [r.headers["authorization"] for r in requests] == [
+        "Bearer test-assetfeed-key",
+        "Bearer rotated-assetfeed-key",
+        "Bearer test-assetfeed-key",
+        "Bearer test-assetfeed-key",
+        "Bearer test-assetfeed-key",
+        "Bearer test-assetfeed-key",
+    ]
```

---

### Incident Patch 2: `4adf1484` (2026-12-20)
**Commit Message**: fix(python): refresh and exclude cached Cohere v2 client on copy and pickle (#6617)

### Summary
Refresh or exclude the cached `_v2_client` on `CohereEmbeddingFunction`
during `model_copy`, `copy.deepcopy`, and `pickle` (matching `#6483`,
`#6597`, and `#6602`).

### Root cause
`CohereEmbeddingFunction._v2_client` is a `@cached_property` holding a
`cohere.ClientV2` with an `httpx.Client` connection pool and locks,
built from `self.base_url` and `self.api_key`.
- `model_copy(update={"base_url": ...})` and
`model_copy(update={"api_key": ...})` kept the original `_v2_client`,
silently sending requests to the old endpoint or with the old key.
- `model_copy(deep=True)`, `copy.deepcopy(provider)`, and
`pickle.dumps(provider)` crashed on the live client's locks/queues (for
example, `TypeError: cannot pickle '_queue.SimpleQueue' object` on
`cohere 7.4.0`).

### Changes
- `python/python/lancedb/embeddings/cohere.py`:
- `model_copy`: strips `_v2_client` from a shallow copy *before*
`super(CohereEmbeddingFunction, source).model_copy(...)` when
`deep=True` or when `update` includes `base_url` or `api_key` (leaving
`self` untouched and reusing `_v2_client` for non-connection updates
such as `bat

**File**: `python/python/lancedb/embeddings/cohere.py` (modified, +31/-1)
```diff
@@ -7,7 +7,7 @@
 import threading
 from functools import cached_property, partial
 from importlib.metadata import version
-from typing import ClassVar, List, Literal, Optional, Union
+from typing import Any, ClassVar, List, Literal, Optional, Union
 from urllib.parse import urlsplit
 
 import numpy as np
@@ -419,6 +419,36 @@ def embed_slice(start: int, stop: int) -> List[List[float]]:
 
         return self._run_slices(bounds, embed_slice, failed)
 
+    def model_copy(self, *, update=None, deep=False):
+        source = self
+        if deep or (update and not update.keys().isdisjoint({"base_url", "api_key"})):
+            # Remove the live client before Pydantic copies its locks or reuses
+            # connection settings from the original instance.
+            source = self.__copy__()
+            source.__dict__.pop("_v2_client", None)
+        return super(CohereEmbeddingFunction, source).model_copy(
+            update=update, deep=deep
+        )
+
+    def __deepcopy__(self, memo=None):
+        # Deep-copy the configuration without copying the live HTTP pool.
+        if memo is None:
+            memo = {}
+        source = self.__copy__()
+        source.__dict__.pop("_v2_client", None)
+        copied = super(CohereEmbeddingFunction, source).__deepcopy__(memo)
+        memo.pop(id(source), None)
+        memo[id(self)] = copied
+        return copied
+
+    def __getstate__(self) -> dict[str, Any]:
+        # The SDK client owns an HTTP connection pool and thread locks.
+        state = super().__getstate__()
+        state["__dict__"] = {
+            k: v for k, v in state["__dict__"].items() if k != "_v2_client"
+        }
+        return state
+
     @cached_property
     def _v2_client(self):
         cohere = attempt_import_or_raise(
```

**File**: `python/python/tests/test_cohere_embeddings.py` (modified, +132/-0)
```diff
@@ -577,3 +577,135 @@ def test_cohere_rejects_boolean_dimension():
     with pytest.raises(ValueError, match="output_dimension"):
         CohereEmbeddingFunction(**settings, output_dimension=True)
     assert CohereEmbeddingFunction(**settings, output_dimension=1).ndims() == 1
+
+
+def test_cohere_v2_client_copy_deepcopy_pickle(monkeypatch):
+    import copy
+    import pickle
+    import threading
+    from lancedb.embeddings import cohere as cohere_mod
+
+    created = []
+
+    class FakeHttpClient:
+        def __init__(self, *, follow_redirects, timeout):
+            self.follow_redirects = follow_redirects
+            self.timeout = timeout
+            self._lock = threading.Lock()
+
+    class FakeClientV2:
+        def __init__(self, *, base_url, api_key, timeout, httpx_client):
+            self.base_url = base_url
+            self.api_key = api_key
+            self.timeout = timeout
+            self.httpx_client = httpx_client
+            created.append(self)
+
+    monkeypatch.setitem(sys.modules, "cohere", SimpleNamespace(ClientV2=FakeClientV2))
+    monkeypatch.setitem(sys.modules, "httpx", SimpleNamespace(Client=FakeHttpClient))
+    monkeypatch.setattr(cohere_mod, "version", lambda pkg: "5.15.0")
+
+    registry = get_registry()
+    monkeypatch.setattr(registry, "_variables", {})
+    registry.set_var("k1", "secret-one")
+    registry.set_var("k2", "secret-two")
+
+    first_url = "https://first.example/providers/cohere"
+    second_url = "https://second.example/providers/cohere"
+    provider = CohereEmbeddingFunction.create(
+        name="my-embed-v4-deployment",
+        base_url=first_url,
+        output_dimension=128,
+        api_key="$var:k1",
+    )
+    orig_client = provider._v2_client
+    assert orig_client.base_url == first_url
+    assert orig_client.api_key == "secret-one"
+    assert orig_client.httpx_client.follow_redirects is False
+
+    # Unrelated copies reuse the existing client/pool.
+    assert provider.model_copy()._v2_client is orig_client
+    assert provider.model_copy(update={})._v2_client is orig_client
+    assert provider.model_copy(update={"batch_size": 2})._v2_client is orig_client
+
+    # Changing base_url drops _v2_client and keeps the original intact.
+    moved = provider.model_copy(update={"base_url": second_url})
+    assert "_v2_client" not in moved.__dict__
+    moved_client = moved._v2_client
+    assert moved_client is not orig_client
+    assert moved_client.base_url == second_url
+    assert moved_client.api_key == "secret-one"
+    assert provider._v2_client is orig_client
+
+    # Changing api_key drops _v2_client without leaking secrets into metadata.
+    rekeyed = provider.model_copy(update={"api_key": "$var:k2"})
+    assert "_v2_client" not in rekeyed.__dict__
+    rekeyed_client = rekeyed._v2_client
+    assert rekeyed_client is not orig_client
+    assert rekeyed_client.api_key == "secret-two"
+    assert provider._v2_client is orig_client
+    assert "secret-two" not in str(rekeyed.safe_model_dump())
+
+    # deep=True strips _v2_client before Pydantic deep-copies locks.
+    deep_copied = provider.model_copy(deep=True)
+    assert "_v2_client" not in deep_copied.__dict__
+    assert provider._v2_client is orig_client
+    deep_updated = provider.model_copy(deep=True, update={"batch_size": 4})
+    assert "_v2_client" not in deep_updated.__dict__
+    assert deep_updated.batch_size == 4
+    assert provider._v2_client is orig_client
+
+    # copy.deepcopy drops _v2_client and preserves DAG memo identity.
+    pair = copy.deepcopy([provider, provider])
+    assert pair[0] is pair[1]
+    assert "_v2_client" not in pair[0].__dict__
+    assert provider._v2_client is orig_client
+    assert pair[0]._v2_client is not orig_client
+
+    # pickle excludes _v2_client without mutating provider.
+    restored = pickle.loads(pickle.dumps(provider))
+    assert provider._v2_client is orig_client
+    assert "_v2_client" not in restored.__dict__
+    assert restored.safe_model_dump() == provider.safe_model_dump()
+    restored_client = restored._v2_client
+    assert restored_client is not orig_client
+    assert restored_client.base_url == first_url
+    assert restored_client.api_key == "secret-one"
+
+
+def test_foundry_cohere_client_copy_deepcopy_pickle(foundry_cohere):
+    import copy
+    import pickle
+
+    options, requests, _ = foundry_cohere
+    registry = get_registry()
+    registry.set_var("rotated", "rotated-foundry-key")
+    provider = registry.get("cohere").create(**options)
+    provider.compute_query_embeddings("matching query")
+    orig_client = provider._v2_client
+
+    rekeyed = provider.model_copy(update={"api_key": "$var:rotated"})
+    rekeyed.compute_query_embeddings("matching query")
+    provider.compute_query_embeddings("matching query")
+
+    deep_copied = copy.deepcopy(provider)
+    assert "_v2_client" not in deep_copied.__dict__
+    deep_copied.compute_query_embeddings("matching query")
+
+    mode
```

---

### Incident Patch 3: `4a45a241` (2026-12-20)
**Commit Message**: fix(nodejs): make JsHeaderProvider ThreadsafeFunction weak so Node exits cleanly (#6618)

## Summary
- Switch `JsHeaderProvider`'s `ThreadsafeFunction` (`GetHeadersFn`) to
`Weak = true` (`.weak::<true>()`) in `nodejs/src/header.rs`, matching
`nodejs/src/rerankers.rs` and `nodejs/src/scannable.rs`.
- Previously, `JsHeaderProvider` created a strong `ThreadsafeFunction`
whose libuv handle kept the Node.js event loop pinned indefinitely —
causing scripts using `connect(..., headerProvider)` (even after
`db.close()`), `connectCatalog(..., { headerProvider })`, or `new
NativeJsHeaderProvider(...)` to hang instead of exiting cleanly.
- Making the `ThreadsafeFunction` weak unrefs the idle libuv handle
without changing callback lifetime while active async requests are in
flight.

## Test Plan
- Verified before the fix that a Node script calling
`connect("db://test-db", ..., headerProvider)` + `db.close()` hung until
killed by timeout.
- Added a subprocess exit test in `nodejs/__test__/remote.test.ts`
covering `connect(..., headerProvider)` + `db.close()`,
`connectCatalog(..., { headerProvider })`, and `new
NativeJsHeaderProvider(...)`.
- Ran `rustfmt --edition 2024 --check nodejs/src/header

**File**: `nodejs/__test__/remote.test.ts` (modified, +79/-0)
```diff
@@ -3,6 +3,8 @@
 
 import * as http from "http";
 import { RequestListener } from "http";
+import { spawn } from "node:child_process";
+import * as path from "node:path";
 import { tableFromArrays } from "apache-arrow";
 import packageJson = require("../package.json");
 import {
@@ -3368,6 +3370,83 @@ describe("remote connection", () => {
         },
       );
     });
+
+    it("does not keep the Node.js event loop alive", async () => {
+      const script = `
+import { connect, connectCatalog, NativeJsHeaderProvider } from "./dist/index.js";
+
+const db = await connect(
+  "db://test-db",
+  { apiKey: "k", hostOverride: "http://127.0.0.1:1" },
+  () => ({ "x-test": "1" }),
+);
+db.close();
+
+const catalog = await connectCatalog("http://127.0.0.1:1", {
+  apiKey: "k",
+  headerProvider: () => ({ "x-test": "2" }),
+});
+void catalog;
+
+const provider = new NativeJsHeaderProvider(async () => ({ "x-test": "3" }));
+void provider;
+`;
+
+      await new Promise<void>((resolve, reject) => {
+        const child = spawn(
+          process.execPath,
+          ["--input-type=module", "-e", script],
+          {
+            cwd: path.resolve(__dirname, ".."),
+            stdio: ["ignore", "pipe", "pipe"],
+          },
+        );
+
+        let stdout = "";
+        let stderr = "";
+        child.stdout.on("data", (chunk) => {
+          stdout += chunk.toString();
+        });
+        child.stderr.on("data", (chunk) => {
+          stderr += chunk.toString();
+        });
+
+        const timeout = setTimeout(() => {
+          child.kill();
+          reject(
+            new Error(
+              `child process did not exit in time\nstdout:\n${stdout}\nstderr:\n${stderr}`,
+            ),
+          );
+        }, 20_000);
+
+        child.on("error", (err) => {
+          clearTimeout(timeout);
+          reject(err);
+        });
+
+        child.on("exit", (code, signal) => {
+          clearTimeout(timeout);
+          if (signal !== null) {
+            reject(
+              new Error(
+                `child process exited with signal ${signal}\nstdout:\n${stdout}\nstderr:\n${stderr}`,
+              ),
+            );
+            return;
+          }
+          if (code !== 0) {
+            reject(
+              new Error(
+                `child process exited with code ${code}\nstdout:\n${stdout}\nstderr:\n${stderr}`,
+              ),
+            );
+            return;
+          }
+          resolve();
+        });
+      });
+    }, 30_000);
   });
 
   describe("renameTable", () => {
```

**File**: `nodejs/src/header.rs` (modified, +3/-1)
```diff
@@ -6,7 +6,8 @@ use napi_derive::napi;
 use std::collections::HashMap;
 use std::sync::Arc;
 
-type GetHeadersFn = ThreadsafeFunction<(), Promise<HashMap<String, String>>, (), Status, false>;
+type GetHeadersFn =
+    ThreadsafeFunction<(), Promise<HashMap<String, String>>, (), Status, false, true>;
 
 /// JavaScript HeaderProvider implementation that wraps a JavaScript callback.
 /// This is the only native header provider - all header provider implementations
@@ -33,6 +34,7 @@ impl JsHeaderProvider {
     ) -> Result<Self> {
         let get_headers_fn = get_headers_callback
             .build_threadsafe_function()
+            .weak::<true>()
             .build()
             .map_err(|e| {
                 Error::new(
```

#### Recent Merged Pull Requests:
- **PR #6647** (2026-12-20): docs(python): point watsonx docs at IBM's live model list (@leninworld)
- **PR #6646** (2026-12-20): fix(python): replace withdrawn default model in WatsonxReranker (@leninworld)
- **PR #6643** (2026-12-20): fix(python): accept Arrow list scalars as query vectors in search (@falakahuja)
- **PR #6641** (2026-12-20): fix(python): validate min_window_size <= window in Contextualizer (@Lucky-Lodhi2004)
- **PR #6638** (2026-12-20): fix(python): replace stale relevance scores before hybrid rank fusion (@xixi-box)
- **PR #6636** (2026-12-20): fix(python): raise ValueError on closed BlobReader readable() and seekable() (@Lucky-Lodhi2004)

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

## X. python): refresh and exclude cached AssetFeed client on copy and pickle

**RULE**:
When implementing operations in `python/python/lancedb/embeddings/assetfeed.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a253d160`: python): refresh and exclude cached AssetFeed client on copy and pickle. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/python/lancedb/embeddings/assetfeed.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
from typing import Any, List, Literal, Optional
    def model_copy(self, *, update=None, deep=False):
        source = self
        if deep or (update and not update.keys().isdisjoint({"api_key"})):
            # Remove the live client before Pydantic copies its locks or reuses
            # credentials from the original instance.
            source = self.__copy__()
            source.__dict__.pop("_client", None)
        return super(AssetFeedEmbeddings, source).model_copy(update=update, deep=deep)

    def __deepcopy__(self, memo=None):
        # Deep-copy the configuration without copying the live HTTP pool.
        if memo is None:
            memo = {}
        source = self.__copy__()
        source.__dict__.pop("_client", None)
        copied = super(AssetFeedEmbeddings, source).__deepcopy__(memo)
        memo.pop(id(source), None)
        memo[id(self)] = copied
        return copied

    def __getstate__(self) -> dict[str, Any]:
        # The SDK client owns an HTTP connection pool and thread locks.
        state = super().__getstate__()
        state["__dict__"] = {
            k: v for k, v in state["__dict__"].items() if k != "_client"
        }
        return state

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
from typing import List, Literal, Optional
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a253d160` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

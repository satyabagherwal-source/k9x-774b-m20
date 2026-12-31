# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: lancedb-lancedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb-lancedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T06:40:42.829Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lancedb-lancedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb-lancedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T06:40:42.829Z`  
> **Learning ID**: `LEARN-EVO-lancedb-lancedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb-lancedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source**: github ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Source Version**: `158defe5`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T06:40:30.047Z  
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
> **Harvest Timestamp**: 2026-12-31T06:40:30.042Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12177 stars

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
const UINT64_MAX = (1n << 64n) - 1n;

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
    if (value < INT64_MIN || value > UINT64_MAX) {
      throw new RangeError("bigint update value must fit in a 64-bit integer");
    }
    // Casting decimal text also keeps Int64's minimum out of the SQL float path.
    return `CAST('${value}' AS ${value > INT64_MAX ? "BIGINT UNSIGNED" : "BIGINT"})`;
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

const HEX_LITERAL = /^X'[0-9a-f]*'$/;

/**
 * DataFusion's `make_array` cannot unify untyped `NULL` with `Binary`.
 * Cast `NULL` elements when every non-null element is a binary literal.
 */
function typeBinaryNulls(elements: string[]): boolean {
  let hasNull = false;
  let hasBinary = false;
  for (const element of elements) {
    if (element === "NULL") {
      hasNull = true;
    } else if (HEX_LITERAL.test(element)) {
      hasBinary = true;
    } else {
      return false;
    }
  }
  if (!hasNull || !hasBinary) {
    return false;
  }
  for (let i = 0; i < elements.length; i++) {
    if (elements[i] === "NULL") {
      elements[i] = "arrow_cast(NULL, 'Binary')";
    }
  }
  return true;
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
  });
  if (typeBinaryNulls(elements)) {
    hasExpression = true;
  }
  const rendered = elements.join(", ");
  return hasExpression ? `make_array(${rendered})` : `[${rendered}]`;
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
    const elements = value.map((item) => {
      const literal = toSqlLiteral(item, childType);
      // make_array needs a common type even when a date list mixes typed
      // Date expressions, ISO strings, and nulls.
      return temporalType === undefined
        ? literal
        : `arrow_cast(${literal}, ${toSqlLiteral(temporalType)})`;
    });
    // Lance only accepts literals inside brackets. Nested arrays and casts
    // for non-finite numbers or binary nulls are expressions.
    const hasExpression =
      temporalType !== undefined ||
      typeBinaryNulls(elements) ||
      value.some(
        (item) =>
          Array.isArray(item) ||
          (typeof item === "number" && !Number.isFinite(item)),
      );
    const rendered = elements.join(", ");
    return hasExpression ? `make_array(${rendered})` : `[${rendered}]`;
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


def _outside_float32_range(values: np.ndarray) -> bool:
    # Comparing float16 to the float32 limit can overflow the bound itself.
    if values.dtype.kind != "f" or values.dtype.itemsize <= 4:
        return False
    return bool(np.any(values > _FLOAT32_MAX) or np.any(values < -_FLOAT32_MAX))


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
    if _outside_float32_range(result):
        raise ValueError(f"{provider} returned embeddings outside the float32 range")
    return result.tolist()


class RateLimiter:
    def __init__(self, max_calls: int = 1, period: float = 1.0):
        if isinstance(period, (bool, np.bool_)) or not math.isfinite(period):
            raise ValueError(
                "period must be a finite number, not bool, NaN, or infinity"
            )
        if isinstance(max_calls, (bool, np.bool_)) or not math.isfinite(max_calls):
            raise ValueError(
                "max_calls must be a finite number, not bool, NaN, or infinity"
            )
        self.period = period
        self.max_calls = max(1, min(sys.maxsize, math.floor(max_calls)))

        self._last_reset = time.monotonic()
        self._num_calls = 0
        self._lock = threading.RLock()

    def _check_sleep(self) -> float:
        if isinstance(self.period, (bool, np.bool_)) or not math.isfinite(self.period):
            raise ValueError(
                "period must be a finite number, not bool, NaN, or infinity"
            )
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

        embed_func = call_batch
        # Limit inside the retry, so that each attempt counts as a call.
        if self.rate_limiter_kwargs:
            if "_limiter" not in self.__dict__:
                self.__dict__.setdefault(
                    "_limiter", RateLimiter(**self.rate_limiter_kwargs)
                )
            embed_func = self._limiter(embed_func)
        if self.retry_kwargs:
            embed_func = retry(**self.retry_kwargs)(embed_func)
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

        cla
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
from typing import Callable, Tuple, Union, Optional, Any, List
from urllib.parse import urlparse
from uuid import UUID

import numpy as np
import pyarrow as pa
import pyarrow.compute as pc
import pyarrow.fs as pa_fs
import pydantic
from packaging.version import Version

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
    field: pa.Field,
    path: List[str],
    dim: Optional[int],
    is_vector: Callable[[pa.DataType], bool],
) -> List[str]:
    field_path = [*path, field.name]
    if is_vector(field.type):
        vector_dim = infer_vector_column_dim(field.type)
        if dim is None or vector_dim == dim:
            return [_format_field_path(field_path)]
        return []
    if pa.types.is_struct(field.type):
        columns = []
        for idx in range(field.type.num_fields):
            columns.extend(
                _iter_vector_columns(field.type.field(idx), field_path, dim, is_vector)
            )
        return columns
    return []


def _find_vector_columns(schema: pa.Schema, dim: Optional[int] = None) -> List[str]:
    # Int8 columns only count when nothing else matches, so that a table with both
    # a float32 and an int8 column keeps searching the float32 one by default.
    for is_vector in (is_vector_column, _is_int8_vector_column):
        columns = []
        for field in schema:
            columns.extend(_iter_vector_columns(field, [], dim, is_vector))
        if columns:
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
    vector_col_names = _find_vector_columns(schema, dim)

    if len(vector_col_names) == 0 and dim is not None:
        # The query's dimension matched no column. If the schema is
        # unambiguous without that filter, the single vector column is still
        # the right one to search: a dimension mismatch is a query-execution
        # error, not a missing-column error.
        unfiltered = _find_vector_columns(schema)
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


def _is_int8_vector_column(data_type: pa.DataType) -> bool:
    data_type = _unwrap_rank1_tensor_t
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
- **Issue #7703** (2026-12-29): **fix(rust): use reqwest for OpenAI embeddings to remove eventsource-stream**
  *Symptoms*: The [cargo-deny failure](https://github.com/lancedb/lancedb/actions/runs/52575559130/job/162678672949) reproduces on `6f56438d8865a99262ac935a24ba9e31c7d39bc0` with the current advisory database. [RUSTSEC-2026-0733](https://rustsec.org/advisories/RUSTSEC-2026-0733) has no patched release. Even `async-openai` 0.43 enables `eventsource-stream` through its embedding feature.  LanceDB only needs a JSON POST to `/embeddings`. Using the existing reqwest client dependency removes the streaming parser while retaining the public API, custom endpoints, organization headers and exponential backoff for temporary rate limits. Exhausted quotas still fail immediately.  `cargo deny check advisories bans licenses sources` now passes with the existing policy. The OpenAI tests exercise the HTTP exchange against a mock server, including both kinds of HTTP 429 response.

- **Issue #7700** (2026-12-29): **fix(sql): include Flight SQL endpoint and sql_host_override in connection errors**
  *Symptoms*: ## Summary  Closes [ENT-3809](https://linear.app/lancedb/issue/ENT-3809/python-sdk-sql-on-a-remote-connection-without-sql-host-override-fails).  When a remote connection is opened with `host_override` only (without `sql_host_override`) and SQL execution cannot reach or complete the Flight SQL handshake on the derived `port + 1` endpoint, the SDK previously surfaced an opaque `SQL error (request_id=...): transport error` or `SQL query submission timed out` message that named neither Flight SQL, the attempted endpoint URI, nor `sql_host_override`.  ### Changes  - Track on `SqlTarget` whether the normalized Flight SQL endpoint was derived from `host_override` or set explicitly via `sql_host_override`, and retain it on `SqlConnection`. - Append a second-line `Attempted Flight SQL endpoint: <uri> ...` diagnostic on:   - Channel connect timeouts and transport errors (`connect_channel`).   - `check_connection` silent-reply timeouts and client-side transport `Unavailable` statuses.   - `StreamingQuery::open` initial `DoGet`/`DoExchange` submission timeouts and client-side transport/non-gRPC `tonic::Status` failures (identified via `std::error::Error::source(status).is_some()` and absence of server metadata, leaving server-sent gRPC errors untouched). - Clarify `resolve_sql_host_override` `InvalidInput` messages to state that SQL uses Flight SQL and requires `sql_host_override` while preserving existing message substrings and Function-registration endpoint hints. - Add Rust and Python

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

### Incident Patch 1: `158defe5` (2026-12-31)
**Commit Message**: ci: stabilize macOS Rust tests against stack overflow and macOS 15 ENOSPC (#7733)

Fixes macOS Rust CI failures on `main` tracked in
[OSS-4487](https://linear.app/lancedb/issue/OSS-4487/stabilize-lancedb-macos-rust-ci-macos-26-stack-overflow-on-lance-beta8):

### 1. `macos (macos-26)` stack overflow on Lance `v17.0.0-beta.8`
- Since #7728 updated `lance` to `v17.0.0-beta.8`, `macos (macos-26)`
deterministically aborts with stack overflow (`SIGABRT`, exit 101) in
`table::create_index::tests::test_auto_index_on_multivector_and_binary_vector::binary_1_true::start_empty_1_true`,
which also fail-fast cancels `macos (macos-15)`.
- Under `[profile.ci]` (`opt-level = 0`), unboxed async futures in Lance
`v17.0.0-beta.8` (`merge_indices_impl` awaiting `train_from_definition`,
fixed upstream in `lance-format/lance#14456` / `de70d2a3d`) exceed the
default 2 MiB `libtest` worker thread stack on ARM64.
- Sets `RUST_MIN_STACK="8388608"` (8 MiB, matching the macOS main-thread
stack) in the `macos` `Run tests` step with an explicit comment
referencing `lance-format/lance#14456` so we can re-verify the 2 MiB
default after the next Lance bump.

### 2. `macos (macos-15)` linker `ENOSPC` (`ld: write() 

**File**: `.github/workflows/rust.yml` (modified, +21/-2)
```diff
@@ -19,6 +19,8 @@ on:
       - python/python/lancedb/remote/errors.py
       - ci/build_no_lock.py
       - ci/tests/test_build_no_lock.py
+      - ci/run_bounded_rust_tests.py
+      - ci/tests/test_run_bounded_rust_tests.py
       - .github/actions/setup-protoc/**
       - .github/workflows/rust.yml
 
@@ -174,7 +176,9 @@ jobs:
           sudo apt update
           sudo apt install -y protobuf-compiler libssl-dev
       - name: Test build output cleanup
-        run: python3 -m unittest discover -s ci/tests -p test_build_no_lock.py -v
+        run: |
+          python3 -m unittest discover -s ci/tests -p test_build_no_lock.py -v
+          python3 -m unittest discover -s ci/tests -p test_run_bounded_rust_tests.py -v
       - name: Build all
         run: |
           df -h .
@@ -347,6 +351,12 @@ jobs:
         env:
           PYO3_PYTHON: ${{ steps.python.outputs.python-path }}
           CARGO_TEST_TARGETS: ${{ matrix.phase == 'doc' && '--doc' || '--lib --tests' }}
+          MAC_RUNNER: ${{ matrix.mac-runner }}
+          MAC_PHASE: ${{ matrix.phase }}
+          # Align libtest worker stacks with the 8 MiB macOS main-thread stack while
+          # pinned Lance v17.0.0-beta.8 builds unoptimized (`opt-level = 0`) async
+          # futures on ARM64 (upstream fix in lance-format/lance#14456).
+          RUST_MIN_STACK: "8388608"
         run: |
           # Don't run the s3 integration tests since docker isn't available
           # on this image.
@@ -355,7 +365,16 @@ jobs:
             | grep -v s3-test | sort | uniq | paste -s -d "," -`
           # Separate jobs give each phase its own time and disk budget. Examples
           # are already built by the Linux job, so avoid retaining them here.
-          cargo test --profile ci --features $ALL_FEATURES --locked $CARGO_TEST_TARGETS
+          if [ "$MAC_RUNNER" = "macos-15" ] && [ "$MAC_PHASE" = "tests" ]; then
+            # macOS 15 runs out of disk retaining all test binaries simultaneously.
+            # Run tests in small batches and discard each completed test executable.
+            python3 ../ci/run_bounded_rust_tests.py \
+              --profile ci \
+              --features "$ALL_FEATURES" \
+              --batch-size 2
+          else
+            cargo test --profile ci --features $ALL_FEATURES --locked $CARGO_TEST_TARGETS
+          fi
 
   windows:
     strategy:
```

**File**: `ci/run_bounded_rust_tests.py` (added, +256/-0)
```diff
@@ -0,0 +1,256 @@
+# SPDX-License-Identifier: Apache-2.0
+# SPDX-FileCopyrightText: Copyright The LanceDB Authors
+
+"""Run workspace Rust unit and integration tests under a bounded disk budget.
+
+Linking all workspace test binaries in one `cargo test --lib --tests` invocation
+retains every Mach-O test executable simultaneously in `target/<profile>/deps/`,
+which can exhaust disk space on hosted macOS 15 runners. This runner executes
+workspace-scoped `--lib`, `--bins`, and small batches of `--test <name>` targets
+with identical unified features (avoiding dependency recompilation) and discards
+each batch's completed test executables once Cargo exits.
+"""
+
+import argparse
+import json
+import shutil
+import subprocess
+import sys
+from pathlib import Path
+
+CI_DIR = Path(__file__).resolve().parent
+if str(CI_DIR) not in sys.path:
+    sys.path.insert(0, str(CI_DIR))
+
+from build_no_lock import discard_test_executable  # noqa: E402
+
+LIB_TARGET_KINDS = frozenset(
+    {"lib", "rlib", "cdylib", "dylib", "staticlib", "proc-macro"}
+)
+
+
+def discover_test_batches(metadata: dict, batch_size: int) -> list[list[str]]:
+    if batch_size < 1:
+        raise ValueError(f"batch_size must be >= 1, got {batch_size}")
+
+    member_ids = set(
+        metadata.get("workspace_default_members")
+        or metadata.get("workspace_members")
+        or []
+    )
+    has_lib = False
+    has_bins = False
+    integration_tests: set[str] = set()
+
+    for package in metadata.get("packages", []):
+        if member_ids and package.get("id") not in member_ids:
+            continue
+        for target in package.get("targets", []):
+            if target.get("test", True) is False:
+                continue
+            kinds = set(target.get("kind", []))
+            if kinds & LIB_TARGET_KINDS:
+                has_lib = True
+            if "bin" in kinds:
+                has_bins = True
+            if "test" in kinds:
+                integration_tests.add(target["name"])
+
+    batches: list[list[str]] = []
+    if has_lib:
+        batches.append(["--lib"])
+    if has_bins:
+        batches.append(["--bins"])
+    sorted_tests = sorted(integration_tests)
+    for start in range(0, len(sorted_tests), batch_size):
+        chunk = sorted_tests[start : start + batch_size]
+        batches.append([arg for name in chunk for arg in ("--test", name)])
+
+    if not batches:
+        raise ValueError("No Cargo test targets discovered in workspace default members")
+    return batches
+
+
+def cleanup_artifacts(artifact_messages: list[dict], target_dir: Path) -> bool:
+    cleanup_failed = False
+    resolved_target = target_dir.resolve()
+    for message in artifact_messages:
+        executable = message.get("executable")
+        try:
+            removed = discard_test_executable(message, target_dir)
+        except (OSError, ValueError) as error:
+            print(
+                f"Cannot discard completed test executable: {error}",
+                file=sys.stderr,
+                flush=True,
+            )
+            cleanup_failed = True
+            continue
+        if removed and executable is not None:
+            dsym = Path(f"{executable}.dSYM")
+            try:
+                if dsym.exists() and dsym.resolve().is_relative_to(resolved_target):
+                    shutil.rmtree(dsym)
+            except OSError as error:
+                print(
+                    f"Cannot discard test dSYM bundle {dsym}: {error}",
+                    file=sys.stderr,
+                    flush=True,
+                )
+                cleanup_failed = True
+    return cleanup_failed
+
+
+def run_batch(
+    profile: str,
+    features: str,
+    target_args: list[str],
+    target_dir: Path,
+    locked: bool = True,
+) -> int:
+    base = ["cargo", "test", "--profile", profile]
+    if features:
+        base.extend(["--features", features])
+    if locked:
+        base.append("--locked")
+
+    build_cmd = [
+        *base,
+        "--no-run",
+        "--message-format=json,json-diagnostic-rendered-ansi",
+        *target_args,
+    ]
+    run_cmd = [*base, *target_args]
+
+    artifact_messages: list[dict] = []
+    build_rc = 0
+    run_rc = 0
+    cleanup_failed = False
+
+    print(
+        json.dumps(
+            {
+                "bounded_test_batch": target_args,
+                "filesystem_free_bytes": shutil.disk_usage(
+                    target_dir if target_dir.exists() else Path(".")
+                ).free,
+            }
+        ),
+        flush=True,
+    )
+
+    try:
+        with subprocess.Popen(build_cmd, stdout=subprocess.PIPE, text=True) as process:
+            assert process.stdout is not None
+            for line in process.stdout:
+                try:
+                    message = json.loads(line)
+                except json.JSONDecodeError:
+                    print(line, end="", flush=True)
+                    continue
+                if not isinstance(mes
```

**File**: `ci/tests/test_run_bounded_rust_tests.py` (added, +348/-0)
```diff
@@ -0,0 +1,348 @@
+# SPDX-License-Identifier: Apache-2.0
+# SPDX-FileCopyrightText: Copyright The LanceDB Authors
+
+import importlib.util
+import io
+import json
+import tempfile
+import unittest
+from pathlib import Path
+from unittest import mock
+
+SCRIPT = Path(__file__).resolve().parents[1] / "run_bounded_rust_tests.py"
+SPEC = importlib.util.spec_from_file_location("run_bounded_rust_tests", SCRIPT)
+RUNNER = importlib.util.module_from_spec(SPEC)
+SPEC.loader.exec_module(RUNNER)
+
+
+class FakePopen:
+    def __init__(self, lines, returncode=0):
+        self.stdout = io.StringIO("".join(lines))
+        self._returncode = returncode
+
+    def __enter__(self):
+        return self
+
+    def __exit__(self, exc_type, exc, tb):
+        return False
+
+    def wait(self):
+        return self._returncode
+
+
+class RunBoundedRustTestsTest(unittest.TestCase):
+    def test_discover_test_batches_includes_cdylib_bins_and_chunks_integration_tests(
+        self,
+    ):
+        metadata = {
+            "workspace_default_members": ["pkg-lib", "pkg-cli", "pkg-cdylib", "pkg-doc"],
+            "workspace_members": [
+                "pkg-lib",
+                "pkg-cli",
+                "pkg-cdylib",
+                "pkg-doc",
+                "pkg-non-default",
+            ],
+            "packages": [
+                {
+                    "id": "pkg-lib",
+                    "targets": [
+                        {"name": "lancedb", "kind": ["lib"], "test": True},
+                        {"name": "z_test", "kind": ["test"], "test": True},
+                        {"name": "a_test", "kind": ["test"], "test": True},
+                        {"name": "disabled_test", "kind": ["test"], "test": False},
+                        {"name": "simple", "kind": ["example"], "test": True},
+                    ],
+                },
+                {
+                    "id": "pkg-cli",
+                    "targets": [
+                        {"name": "lancedb_cli", "kind": ["lib"], "test": True},
+                        {"name": "lancedb", "kind": ["bin"], "test": True},
+                        {"name": "command_surface", "kind": ["test"], "test": True},
+                    ],
+                },
+                {
+                    "id": "pkg-cdylib",
+                    "targets": [
+                        {"name": "_lancedb", "kind": ["cdylib"], "test": True},
+                    ],
+                },
+                {
+                    "id": "pkg-doc",
+                    "targets": [
+                        {"name": "multimodal", "kind": ["example"], "test": False},
+                    ],
+                },
+                {
+                    "id": "pkg-non-default",
+                    "targets": [
+                        {"name": "ignored_test", "kind": ["test"], "test": True},
+                    ],
+                },
+            ],
+        }
+
+        batches = RUNNER.discover_test_batches(metadata, batch_size=2)
+        self.assertEqual(
+            batches,
+            [
+                ["--lib"],
+                ["--bins"],
+                ["--test", "a_test", "--test", "command_surface"],
+                ["--test", "z_test"],
+            ],
+        )
+
+    def test_discover_test_batches_recognizes_cdylib_only_workspace(self):
+        metadata = {
+            "workspace_default_members": ["pkg-py"],
+            "packages": [
+                {
+                    "id": "pkg-py",
+                    "targets": [
+                        {"name": "_lancedb", "kind": ["cdylib"], "test": True},
+                    ],
+                }
+            ],
+        }
+        self.assertEqual(
+            RUNNER.discover_test_batches(metadata, batch_size=2),
+            [["--lib"]],
+        )
+
+    def test_discover_test_batches_rejects_empty_or_invalid_batch_size(self):
+        with self.assertRaises(ValueError):
+            RUNNER.discover_test_batches({"packages": []}, batch_size=2)
+        with self.assertRaises(ValueError):
+            RUNNER.discover_test_batches({"packages": []}, batch_size=0)
+
+    def test_run_batch_defers_cleanup_until_after_test_run_and_preserves_ordinary_binary(
+        self,
+    ):
+        with tempfile.TemporaryDirectory() as temp:
+            target_dir = Path(temp) / "target"
+            deps_dir = target_dir / "ci" / "deps"
+            deps_dir.mkdir(parents=True)
+
+            ordinary_bin = target_dir / "ci" / "lancedb"
+            ordinary_bin.write_bytes(b"cli-binary")
+            rlib_file = deps_dir / "liblancedb.rlib"
+            rlib_file.write_bytes(b"rlib")
+            test_exe = deps_dir / "command_surface-123456"
+            test_exe.write_bytes(b"test-binary")
+            dsym_dir = Path(f"{test_exe}.dSYM")
+            dsym_dir.mkdir()
+            (dsym_dir / "info").write_text("dwarf")
+
+            messages = [
+                {
+                    "reason": "compiler-artifact",
+     
```

---

### Incident Patch 2: `d9388bdc` (2026-12-29)
**Commit Message**: fix(rust): use reqwest for OpenAI embeddings to remove eventsource-stream (#7703)

The [cargo-deny
failure](https://github.com/lancedb/lancedb/actions/runs/52575559130/job/162678672949)
reproduces on `6f56438d8865a99262ac935a24ba9e31c7d39bc0` with the
current advisory database.
[RUSTSEC-2026-0733](https://rustsec.org/advisories/RUSTSEC-2026-0733)
has no patched release. Even `async-openai` 0.43 enables
`eventsource-stream` through its embedding feature.

LanceDB only needs a JSON POST to `/embeddings`. Using the existing
reqwest client dependency removes the streaming parser while retaining
the public API, custom endpoints, organization headers and exponential
backoff for temporary rate limits. Exhausted quotas still fail
immediately.

`cargo deny check advisories bans licenses sources` now passes with the
existing policy. The OpenAI tests exercise the HTTP exchange against a
mock server, including both kinds of HTTP 429 response.

**File**: `Cargo.lock` (modified, +1/-75)
```diff
@@ -516,15 +516,6 @@ dependencies = [
  "tokio",
 ]
 
-[[package]]
-name = "async-convert"
-version = "1.0.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "6d416feee97712e43152cd42874de162b8f9b77295b1c85e5d92725cc8310bae"
-dependencies = [
- "async-trait",
-]
-
 [[package]]
 name = "async-ffi"
 version = "0.5.1"
@@ -542,31 +533,6 @@ dependencies = [
  "pin-project-lite",
 ]
 
-[[package]]
-name = "async-openai"
-version = "0.20.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "11e97f9c5e0ee3260caee9700ba1bb61a6fdc34d2b6786a31e018c5de5198491"
-dependencies = [
- "async-convert",
- "backoff",
- "base64 0.22.1",
- "bytes",
- "derive_builder",
- "futures",
- "rand 0.8.6",
- "reqwest 0.12.28",
- "reqwest-eventsource",
- "secrecy",
- "serde",
- "serde_json",
- "thiserror 1.0.69",
- "tokio",
- "tokio-stream",
- "tokio-util",
- "tracing",
-]
-
 [[package]]
 name = "async-recursion"
 version = "1.2.0"
@@ -1293,12 +1259,9 @@ version = "0.4.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
 checksum = "b62ddb9cb1ec0a098ad4bbf9344d0713fa193ae1a80af55febcff2627b6a00c1"
 dependencies = [
- "futures-core",
  "getrandom 0.2.17",
  "instant",
- "pin-project-lite",
  "rand 0.8.6",
- "tokio",
 ]
 
 [[package]]
@@ -3616,17 +3579,6 @@ dependencies = [
  "pin-project-lite",
 ]
 
-[[package]]
-name = "eventsource-stream"
-version = "0.2.3"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "74fef4569247a5f429d9156b9d0a2599914385dd189c539334c625d8099d90ab"
-dependencies = [
- "futures-core",
- "nom 7.1.3",
- "pin-project-lite",
-]
-
 [[package]]
 name = "fallible-streaming-iterator"
 version = "0.1.9"
@@ -6226,7 +6178,6 @@ dependencies = [
  "arrow-ord",
  "arrow-schema",
  "arrow-select",
- "async-openai",
  "async-trait",
  "aws-config",
  "aws-sdk-bedrockruntime",
@@ -6235,6 +6186,7 @@ dependencies = [
  "aws-sdk-s3",
  "aws-smithy-runtime",
  "aws-smithy-types",
+ "backoff",
  "base64 0.22.1",
  "bytes",
  "candle-core",
@@ -9991,22 +9943,6 @@ dependencies = [
  "web-sys",
 ]
 
-[[package]]
-name = "reqwest-eventsource"
-version = "0.6.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "632c55746dbb44275691640e7b40c907c16a2dc1a5842aa98aaec90da6ec6bde"
-dependencies = [
- "eventsource-stream",
- "futures-core",
- "futures-timer",
- "mime",
- "nom 7.1.3",
- "pin-project-lite",
- "reqwest 0.12.28",
- "thiserror 1.0.69",
-]
-
 [[package]]
 name = "reqwest-middleware"
 version = "0.5.2"
@@ -10450,16 +10386,6 @@ dependencies = [
  "zeroize",
 ]
 
-[[package]]
-name = "secrecy"
-version = "0.8.0"
-source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "9bd1c54ea06cfd2f6b63219704de0b9b4f72dcc2b8fdef820be6cd799780e91e"
-dependencies = [
- "serde",
- "zeroize",
-]
-
 [[package]]
 name = "security-framework"
 version = "3.7.0"
```

**File**: `deny.toml` (modified, +5/-6)
```diff
@@ -41,10 +41,9 @@ ignore = [
     # https://rustsec.org/advisories/RUSTSEC-2023-0071
     { id = "RUSTSEC-2023-0071", reason = "rsa crate via opendal/reqsign; no fixed upstream release" },
 
-    # instant: unmaintained. Pulled in via backoff → instant. Upstream
-    # recommends switching to `web-time`; fix has to come from backoff.
+    # instant: unmaintained. Only backoff depends on it.
     # https://rustsec.org/advisories/RUSTSEC-2024-0384
-    { id = "RUSTSEC-2024-0384", reason = "transitive via backoff; waiting on backoff replacement" },
+    { id = "RUSTSEC-2024-0384", reason = "transitive dependency of backoff for optional OpenAI embedding retries" },
 
     # paste: unmaintained (author archived the repo). Used transitively by
     # datafusion and the arrow ecosystem; widespread, no drop-in replacement.
@@ -58,10 +57,10 @@ ignore = [
     # https://rustsec.org/advisories/RUSTSEC-2025-0003
     { id = "RUSTSEC-2025-0003", reason = "tantivy via lance; inputs are internally produced, not user-supplied bytes" },
 
-    # backoff: unmaintained. Reached only via async-openai. Replacement
-    # requires async-openai to migrate (or us to drop async-openai).
+    # backoff: unmaintained. The openai feature depends on it directly
+    # to retry temporary rate limits while failing immediately on exhausted quotas.
     # https://rustsec.org/advisories/RUSTSEC-2025-0012
-    { id = "RUSTSEC-2025-0012", reason = "transitive via async-openai; waiting on upstream migration" },
+    { id = "RUSTSEC-2025-0012", reason = "optional dependency preserving exponential backoff for OpenAI embedding requests that return HTTP 429" },
 
     # number_prefix: unmaintained. Transitive via indicatif → hf-hub.
     # No security impact, just maintenance status.
```

**File**: `rust/lancedb/Cargo.toml` (modified, +2/-2)
```diff
@@ -66,7 +66,7 @@ rand.workspace = true
 regex.workspace = true
 serde = { workspace = true }
 serde_json = { workspace = true }
-async-openai = { version = "0.20.0", optional = true }
+backoff = { version = "0.4", optional = true }
 serde_with = { version = "3.8.1" }
 strum_macros = "0.28"
 tempfile = { workspace = true }
@@ -207,7 +207,7 @@ metrics-otel = ["metrics", "dep:metrics-util"]
 fp16kernels = ["lance-linalg/fp16kernels"]
 s3-test = []
 bedrock = ["dep:aws-sdk-bedrockruntime", "dep:aws-smithy-types"]
-openai = ["dep:async-openai", "dep:reqwest"]
+openai = ["dep:backoff", "dep:reqwest"]
 polars = ["dep:polars-arrow", "dep:polars"]
 # Convert between Rust structs and Arrow data with serde.
 serde = ["dep:serde_arrow"]
```

**File**: `rust/lancedb/src/embeddings/openai.rs` (modified, +141/-35)
```diff
@@ -7,11 +7,8 @@ use arrow::array::{AsArray, Float32Builder};
 use arrow_array::{Array, ArrayRef, FixedSizeListArray, Float32Array};
 use arrow_data::ArrayData;
 use arrow_schema::DataType;
-use async_openai::{
-    Client,
-    config::OpenAIConfig,
-    types::{CreateEmbeddingRequest, Embedding, EmbeddingInput, EncodingFormat},
-};
+use backoff::backoff::Backoff;
+use serde::{Deserialize, Serialize};
 use tokio::{
     runtime::{Handle, RuntimeFlavor},
     task,
@@ -230,15 +227,6 @@ impl OpenAIEmbeddingFunction {
             });
         }
 
-        let mut creds = OpenAIConfig::new().with_api_key(self.api_key.clone());
-
-        if let Some(api_base) = &self.api_base {
-            creds = creds.with_api_base(api_base.clone());
-        }
-        if let Some(org_id) = &self.org_id {
-            creds = creds.with_org_id(org_id.clone());
-        }
-
         let texts: Vec<&str> = match source.data_type() {
             DataType::Utf8 => source
                 .as_string::<i32>()
@@ -255,35 +243,106 @@ impl OpenAIEmbeddingFunction {
 
         let n_dims = self.model.ndims();
         let model = self.model.to_string();
-        let client = Client::with_config(creds);
-        let embed = client.embeddings();
+        let client = reqwest::Client::builder().build().map_err(request_error)?;
+        let base = self
+            .api_base
+            .as_deref()
+            .unwrap_or("https://api.openai.com/v1");
+        let url = format!("{}/embeddings", base.trim_end_matches('/'));
         let sizes = request_sizes(texts.iter().map(|text| text.len()));
 
-        // TODO: retry logic
         task::block_in_place(move || {
             handle.block_on(async {
                 let mut values = Float32Builder::with_capacity(texts.len() * n_dims);
-                let mut texts = texts.into_iter();
+                let mut remaining = texts.as_slice();
                 for size in sizes {
-                    let req = CreateEmbeddingRequest {
-                        model: model.clone(),
-                        input: EmbeddingInput::StringArray(
-                            texts.by_ref().take(size).map(str::to_owned).collect(),
-                        ),
-                        encoding_format: Some(EncodingFormat::Float),
-                        user: None,
-                        dimensions: None,
+                    let (input, rest) = remaining.split_at(size);
+                    remaining = rest;
+                    let request = EmbeddingRequest {
+                        model: &model,
+                        input,
+                        encoding_format: "float",
                     };
-                    let res = embed.create(req).await.map_err(|e| crate::Error::Runtime {
-                        message: format!("OpenAI embed request failed: {e}"),
-                    })?;
-                    let embeddings = ordered_embedding_values(&res.data, size, n_dims)?;
+                    let data = self.request_embeddings(&client, &url, &request).await?;
+                    let embeddings = ordered_embedding_values(&data, size, n_dims)?;
                     values.append_slice(embeddings.values());
                 }
                 Ok(values.finish())
             })
         })
     }
+
+    async fn request_embeddings(
+        &self,
+        client: &reqwest::Client,
+        url: &str,
+        request: &EmbeddingRequest<'_>,
+    ) -> Result<Vec<Embedding>> {
+        let mut backoff = backoff::ExponentialBackoff::default();
+        loop {
+            let mut req = client.post(url).bearer_auth(&self.api_key).json(request);
+            if let Some(org) = self.org_id.as_deref().filter(|id| !id.is_empty()) {
+                req = req.header("OpenAI-Organization", org);
+            }
+            let response = req.send().await.map_err(request_error)?;
+            let status = response.status();
+            if status.is_success() {
+                return Ok(response
+                    .json::<EmbeddingResponse>()
+                    .await
+                    .map_err(request_error)?
+                    .data);
+            }
+
+            let Ok(ApiErrorResponse { error }) = response.json().await else {
+                return Err(request_error(status));
+            };
+            // OpenAI uses 429 for both temporary rate limits and exhausted billing quotas.
+            if status == reqwest::StatusCode::TOO_MANY_REQUESTS
+                && error.r#type.as_deref() != Some("insufficient_quota")
+                && let Some(delay) = backoff.next_backoff()
+            {
+                tokio::time::sleep(delay).await;
+                continue;
+            }
+            return Err(request_error(format_args!("{status}: {}", error.message)));
+        }
+    }
+}
+
+fn request_error(error: impl std::fmt::Display) -> Error {
+    Error::Runtime {
+        message: format!("OpenAI embed request failed: {error}"),
+    }
+}
+
+#[derive(Serialize)]
+st
```

#### Recent Merged Pull Requests:
- **PR #7733** (2026-12-31): ci: stabilize macOS Rust tests against stack overflow and macOS 15 ENOSPC (@BubbleCal)
- **PR #7728** (2026-12-30): chore: update lance dependency to v17.0.0-beta.8 (@lancedb-robot)
- **PR #7721** (closed): chore(deps): bump the cargo group with 22 updates (@dependabot[bot])
- **PR #7705** (2026-12-30): feat: expose merge insert write modes (@jackye1995)
- **PR #7703** (2026-12-29): fix(rust): use reqwest for OpenAI embeddings to remove eventsource-stream (@Xuanwo)
- **PR #7701** (2026-12-29): feat(rust): allow enable_rte on tables with registered Function columns (@BubbleCal)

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

## X. ci: stabilize macOS Rust tests against stack overflow and macOS 15 ENOSPC

**RULE**:
When implementing operations in `.github/workflows/rust.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `158defe5`: ci: stabilize macOS Rust tests against stack overflow and macOS 15 ENOSPC. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/rust.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      - ci/run_bounded_rust_tests.py
      - ci/tests/test_run_bounded_rust_tests.py
        run: |
          python3 -m unittest discover -s ci/tests -p test_build_no_lock.py -v
          python3 -m unittest discover -s ci/tests -p test_run_bounded_rust_tests.py -v
          MAC_RUNNER: ${{ matrix.mac-runner }}
          MAC_PHASE: ${{ matrix.phase }}
          # Align libtest worker stacks with the 8 MiB macOS main-thread stack while
          # pinned Lance v17.0.0-beta.8 builds unoptimized (`opt-level = 0`) async
          # futures on ARM64 (upstream fix in lance-format/lance#14456).
          RUST_MIN_STACK: "8388608"
          if [ "$MAC_RUNNER" = "macos-15" ] && [ "$MAC_PHASE" = "tests" ]; then
            # macOS 15 runs out of disk retaining all test binaries simultaneously.
            # Run tests in small batches and discard each completed test executable.
            python3 ../ci/run_bounded_rust_tests.py \
              --profile ci \
              --features "$ALL_FEATURES" \
              --batch-size 2
          else
            cargo test --profile ci --features $ALL_FEATURES --locked $CARGO_TEST_TARGETS
          fi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        run: python3 -m unittest discover -s ci/tests -p test_build_no_lock.py -v
          cargo test --profile ci --features $ALL_FEATURES --locked $CARGO_TEST_TARGETS
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `158defe5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

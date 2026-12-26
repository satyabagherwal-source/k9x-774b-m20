# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lancedb-lancedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb-lancedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T16:25:35.902Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lancedb-lancedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb-lancedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T16:25:35.902Z`  
> **Learning ID**: `LEARN-EVO-lancedb-lancedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb-lancedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source**: github ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Source Version**: `18da38d3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T16:25:28.345Z  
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
> **Harvest Timestamp**: 2026-12-26T16:25:28.339Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12149 stars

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
- **Issue #7476** (2026-12-26): **fix(python): write string and binary view columns on PyArrow 16 and 17**
  *Symptoms*: ## Summary  On PyArrow 16 and 17, writing a string or binary view column fails when LanceDB has to cast it to the table's type. `pa.table()` gives such columns for a Polars frame:  ```python import lancedb import polars as pl import pyarrow as pa  data = pa.table(pl.DataFrame({"id": [1, 2], "text": ["hello", None]})) schema = pa.schema([("id", pa.int64()), ("text", pa.string())])  db = lancedb.connect("memory://") table = db.create_table("t", data, schema=schema) print(table.to_arrow()["text"].to_pylist()) # Before: RuntimeError wrapping pyarrow.lib.ArrowNotImplementedError: #         Unsupported cast from string_view to utf8 # After:  ['hello', None] ```  These PyArrow versions have view types but can't cast them. The same error came from `merge_insert`, from `add` with an embedding function or with `on_bad_vectors` set to `"fill"` or `"null"`, and from blob columns. Only top-level JSON columns had a workaround.  ## Fix  All of these writes share one cast step, which already retries a batch when a value does not fit. It now also retries when PyArrow lacks the cast and the batch has a view to replace. The retry first replaces views with `large_string` or `large_binary`, which every supported PyArrow version can cast. It also does this inside structs, lists, maps and dictionaries. The JSON workaround is no longer needed and is removed.  Newer PyArrow versions still lack a few operations on views. Four kinds of write failed on PyArrow 27 too and now work:  - a string view to a 

- **Issue #7473** (2026-12-26): **fix(python): package globals that a class attribute is named after**
  *Symptoms*: Fixes #7472  The packager took the name for a local one, because the class assigns it. It now also looks for names that a class body reads before it assigns them.  505 tests passed locally. 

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

### Incident Patch 1: `31c136ff` (2026-12-26)
**Commit Message**: fix(python): preserve query result errors on exit and base exceptions (#7439)

Follow-up to #5987 and #6288.

## Summary

This PR closes two remaining error-lifecycle gaps in Python
`AsyncQueryResult` and `QueryResult` (affecting `to_result()`
context-manager usage and `to_page()`) and removes dead batched-lookup
code left in `LanceHybridQueryBuilder._distance_indices` after #6288.

## Root Cause and Public Entrypoint Repro

1. **Context-manager exit masking primary errors
(`AsyncQueryResult.__aexit__` and `QueryResult.__exit__`)**:
PR #5987 suppressed ordinary `Exception` failures from `close()` inside
`AsyncQueryResult.__anext__` and `QueryResult.__next__`, so a primary
read error propagates out of iteration. However, `__aexit__` and
`__exit__` called `close()` unconditionally without checking whether an
exception was already propagating (`exc_type is not None`). Under the
documented context-manager pattern (`async with await query.to_result()
as r:` / `with query.to_result() as r:`) and in `to_page()` (which wraps
iteration in `async with` / `with`), `__aexit__` / `__exit__`
immediately called `close()` again and let a cleanup `Exception` replace
the primary read error or block-

**File**: `python/python/lancedb/query.py` (modified, +2/-26)
```diff
@@ -6496,28 +6496,6 @@ def _finish_hybrid_results(
             )
         return self._apply_arrow_blob_mode(results, blob_mode, blob_sources)
 
-    @staticmethod
-    def _distance_indices(
-        original_row_ids: pa.ChunkedArray,
-        original_query_indices: Optional[pa.ChunkedArray],
-        results: pa.Table,
-    ):
-        if original_query_indices is None or "query_index" not in results.column_names:
-            return pc.index_in(results["_rowid"], original_row_ids, skip_nulls=True)
-
-        # A row can have a different distance to each vector in a batch.
-        positions: dict[tuple[Any, Any], int] = {}
-        for i, key in enumerate(
-            zip(original_row_ids.to_pylist(), original_query_indices.to_pylist())
-        ):
-            if key[0] is not None and key[1] is not None:
-                positions.setdefault(key, i)
-
-        result_keys = zip(
-            results["_rowid"].to_pylist(), results["query_index"].to_pylist()
-        )
-        return pa.array([positions.get(key) for key in result_keys], pa.int64())
-
     @staticmethod
     def _combine_hybrid_results(
         fts_results: pa.Table,
@@ -6655,10 +6633,8 @@ def _combine_single_hybrid_results(
             and original_distance_row_ids is not None
         ):
             # restore the original distances
-            indices = LanceHybridQueryBuilder._distance_indices(
-                original_distance_row_ids,
-                None,
-                results,
+            indices = pc.index_in(
+                results["_rowid"], original_distance_row_ids, skip_nulls=True
             )
             original_distances = pc.take(original_distances, indices)
             distance_i = results.column_names.index("_distance")
```

**File**: `python/python/lancedb/query_result.py` (modified, +25/-15)
```diff
@@ -138,24 +138,22 @@ async def __anext__(self) -> pa.RecordBatch:
                 TotalHits(*hits) if hits else None,
                 next_page_token=next_page_token,
             )
-        except asyncio.CancelledError:
+        except BaseException as error:
             if self._failure is None:
-                self._failure = MetadataCancelled("Query result was closed before EOF")
+                if isinstance(error, asyncio.CancelledError):
+                    self._failure = MetadataCancelled(
+                        "Query result was closed before EOF"
+                    )
+                else:
+                    self._failure = error
             self._reading = False
             try:
                 await self.close()
             except Exception:
                 pass
+            if isinstance(error, Exception):
+                raise self._failure
             raise
-        except Exception as error:
-            if self._failure is None:
-                self._failure = error
-            self._reading = False
-            try:
-                await self.close()
-            except Exception:
-                pass
-            raise self._failure
         finally:
             self._reading = False
         raise StopAsyncIteration
@@ -196,8 +194,14 @@ async def close(self) -> None:
     async def __aenter__(self):
         return self
 
-    async def __aexit__(self, *exc):
-        await self.close()
+    async def __aexit__(self, exc_type, exc_val, exc_tb):
+        if exc_type is not None:
+            try:
+                await self.close()
+            except Exception:
+                pass
+        else:
+            await self.close()
 
 
 class QueryResult:
@@ -275,5 +279,11 @@ def close(self) -> None:
     def __enter__(self):
         return self
 
-    def __exit__(self, *exc):
-        self.close()
+    def __exit__(self, exc_type, exc_val, exc_tb):
+        if exc_type is not None:
+            try:
+                self.close()
+            except Exception:
+                pass
+        else:
+            self.close()
```

**File**: `python/python/tests/test_query_result_close_errors.py` (modified, +391/-7)
```diff
@@ -5,9 +5,11 @@
 
 import asyncio
 
+import lancedb
 import pyarrow as pa
 import pytest
 
+from lancedb.arrow import AsyncRecordBatchReader
 from lancedb.exceptions import MetadataCancelled
 from lancedb.query_result import AsyncQueryResult, QueryResult
 
@@ -56,24 +58,37 @@ async def close(self) -> None:
 
 
 class _FailingLegacyReader:
-    def __init__(self, next_error: BaseException):
+    def __init__(
+        self,
+        next_error: BaseException,
+        close_error: BaseException | None = None,
+    ):
         self._next_error = next_error
+        self._close_error = close_error
         self.schema = pa.schema([("id", pa.int64())])
+        self.close_calls = 0
 
     def __aiter__(self):
         return self
 
     async def __anext__(self) -> pa.RecordBatch:
         raise self._next_error
 
+    async def _close(self) -> None:
+        self.close_calls += 1
+        if self._close_error is not None:
+            raise self._close_error
+
 
 class _FailingSyncReader:
     def __init__(
         self,
         *,
-        next_error: BaseException,
-        close_error: BaseException,
+        batches: list[pa.RecordBatch] | None = None,
+        next_error: BaseException | None = None,
+        close_error: BaseException | None = None,
     ):
+        self._batches = list(batches or [])
         self._next_error = next_error
         self._close_error = close_error
         self.schema = pa.schema([("id", pa.int64())])
@@ -83,11 +98,16 @@ def __iter__(self):
         return self
 
     def __next__(self) -> pa.RecordBatch:
-        raise self._next_error
+        if self._batches:
+            return self._batches.pop(0)
+        if self._next_error is not None:
+            raise self._next_error
+        raise StopIteration
 
     def close(self) -> None:
         self.close_calls += 1
-        raise self._close_error
+        if self._close_error is not None:
+            raise self._close_error
 
 
 @pytest.mark.asyncio
@@ -294,8 +314,6 @@ def test_sync_query_result_over_async_preserves_primary_error_when_close_fails()
 @pytest.mark.asyncio
 @pytest.mark.parametrize("during_read", [False, True])
 async def test_async_query_result_closes_legacy_generator(during_read):
-    from lancedb.arrow import AsyncRecordBatchReader
-
     batch = pa.record_batch({"id": [1]})
     started = asyncio.Event()
     unblock = asyncio.Event()
@@ -330,3 +348,369 @@ async def batches():
     with pytest.raises(MetadataCancelled):
         await anext(result)
     await result.close()
+
+
+@pytest.mark.asyncio
+async def test_async_query_result_aexit_preserves_primary_read_error_when_close_fails():
+    primary = RuntimeError("native read failed")
+    native = _FailingNativeResult(
+        next_error=primary,
+        close_error=OSError("native close failed"),
+    )
+    result = AsyncQueryResult(native)  # type: ignore[arg-type]
+
+    with pytest.raises(RuntimeError, match="native read failed") as exc_info:
+        async with result as r:
+            async for _ in r:
+                pass
+
+    assert exc_info.value is primary
+    assert native.close_calls == 2
+    with pytest.raises(RuntimeError, match="native read failed") as meta_exc:
+        result.metadata()
+    assert meta_exc.value is primary
+
+
+@pytest.mark.asyncio
+@pytest.mark.parametrize("backend", ["native", "legacy_generator"])
+async def test_async_query_result_aexit_preserves_body_error_when_close_fails(
+    backend: str,
+):
+    batch = pa.record_batch({"id": [1]})
+    body_error = ValueError("body failed")
+    close_called = False
+    native: _FailingNativeResult | None = None
+
+    if backend == "native":
+        native = _FailingNativeResult(
+            batches=[batch],
+            close_error=OSError("native body close failed"),
+        )
+        result = AsyncQueryResult(native)  # type: ignore[arg-type]
+    else:
+
+        async def failing_close_gen():
+            nonlocal close_called
+            try:
+                yield batch
+                yield batch
+            finally:
+                close_called = True
+                raise OSError("generator aclose failed")
+
+        reader = AsyncRecordBatchReader._from_batches(batch.schema, failing_close_gen())
+        result = AsyncQueryResult(None, reader)
+
+    with pytest.raises(ValueError, match="body failed") as exc_info:
+        async with result as r:
+            assert await anext(r) == batch
+            raise body_error
+
+    assert exc_info.value is body_error
+    if native is not None:
+        assert native.close_calls == 1
+    else:
+        assert close_called
+    with pytest.raises(MetadataCancelled):
+        result.metadata()
+
+
+@pytest.mark.asyncio
+async def test_async_query_result_aexit_propagates_close_error_on_normal_exit():
+    close_error = OSError("normal async exit close failed")
+    native = _FailingNativeResult(
+        batches=[pa.record_batch({"id": [1]})],
+        close_error=close_error,
+    )
+    
```

---

### Incident Patch 2: `c7ded3b4` (2026-12-26)
**Commit Message**: fix(python): skip starting embedding executor on tables without embeddings (#7460)

Follow-up to #6123.

## Summary

Avoids eagerly starting the global `lancedb-embedding` thread pool in
`AsyncTable.search` and `AsyncTable.embedding_functions` when a table
has no embedding functions configured:

- **Root cause**: `AsyncTable.search` unconditionally submitted
`resolve_embedding` to `embedding_executor()` even when no column
matched an embedding config and the embedding cache was empty.
`AsyncTable.embedding_functions` only checked `if not schema.metadata`,
starting `embedding_executor()` whenever a table carried non-embedding
metadata or empty `embedding_functions` metadata.
- **Fix**: Return `{}` early in `AsyncTable.embedding_functions` when
`_parse_embedding_function_metadata(schema.metadata)` is empty. On
`_EmbeddingFunctionCache`, add `is_empty_if_unlocked()`, which acquires
`self._lock` nonblocking and returns `True` only when the lock is
immediately free and `self._entries` is empty. In `AsyncTable.search`,
skip `run_in_executor(embedding_executor(), resolve_embedding)` when
`matched is None and
self._embedding_function_cache.is_empty_if_unlocked()`, falling back to
executor-

**File**: `python/python/lancedb/table.py` (modified, +24/-7)
```diff
@@ -2502,6 +2502,15 @@ def retain(self, vector_columns: Iterable[str]) -> None:
             for column in [c for c in self._entries if c not in keep]:
                 del self._entries[column]
 
+    def is_empty_if_unlocked(self) -> bool:
+        """Return True only when the lock is free and no entries are cached."""
+        if not self._lock.acquire(blocking=False):
+            return False
+        try:
+            return not self._entries
+        finally:
+            self._lock.release()
+
 
 async def _prepare_add_data(
     data: DATA,
@@ -12299,7 +12308,7 @@ async def embedding_functions(self) -> Dict[str, EmbeddingFunctionConfig]:
             or empty dict if not configured.
         """
         schema = await self.schema()
-        if not schema.metadata:
+        if not _parse_embedding_function_metadata(schema.metadata):
             return {}
         registry = EmbeddingFunctionRegistry.get_instance()
         return await asyncio.get_running_loop().run_in_executor(
@@ -13477,12 +13486,20 @@ def resolve_embedding() -> Optional[EmbeddingFunctionConfig]:
                     function=function,
                 )
 
-            loop = asyncio.get_running_loop()
-            # Restoring embedding functions (and pruning the shared cache) can
-            # wait on the cache lock while another search or write loads
-            # weights, so run both on the dedicated embedding executor instead
-            # of blocking the event loop.
-            func = await loop.run_in_executor(embedding_executor(), resolve_embedding)
+            if (
+                matched is None
+                and self._embedding_function_cache.is_empty_if_unlocked()
+            ):
+                func = None
+            else:
+                loop = asyncio.get_running_loop()
+                # Restoring embedding functions (and pruning the shared cache) can
+                # wait on the cache lock while another search or write loads
+                # weights, so run both on the dedicated embedding executor instead
+                # of blocking the event loop.
+                func = await loop.run_in_executor(
+                    embedding_executor(), resolve_embedding
+                )
             if func is None and query_type != "auto":
                 error = ValueError(
                     f"Column '{vector_column_name}' has no registered "
```

**File**: `python/python/tests/test_table.py` (modified, +116/-0)
```diff
@@ -12457,6 +12457,122 @@ class Schema(LanceModel):
     assert init_threads[0][1].startswith("lancedb-embedding")
 
 
+@pytest.mark.asyncio
+async def test_async_search_and_embedding_functions_skip_executor_without_embeddings(
+    tmp_path,
+):
+    from lancedb import background_loop
+
+    db = None
+    try:
+        background_loop.reset_background_loop()
+        db = await lancedb.connect_async(tmp_path)
+        tbl = await db.create_table(
+            "no_emb",
+            pa.table(
+                {
+                    "id": [1],
+                    "text": ["hello"],
+                    "vector": pa.array([[1.0, 2.0]], type=pa.list_(pa.float32(), 2)),
+                },
+                schema=pa.schema(
+                    [
+                        pa.field("id", pa.int64()),
+                        pa.field("text", pa.string()),
+                        pa.field("vector", pa.list_(pa.float32(), 2)),
+                    ],
+                    metadata={b"custom_meta": b"yes"},
+                ),
+            ),
+        )
+        empty_emb_tbl = await db.create_table(
+            "empty_emb",
+            pa.table(
+                {"id": [1]},
+                schema=pa.schema(
+                    [pa.field("id", pa.int64())],
+                    metadata={b"embedding_functions": b"[]"},
+                ),
+            ),
+        )
+        assert background_loop._EMBEDDING_EXECUTOR is None
+
+        await tbl.search("hello", query_type="auto", vector_column_name="vector")
+        assert background_loop._EMBEDDING_EXECUTOR is None
+
+        with pytest.raises(ValueError, match="no registered embedding function"):
+            await tbl.search("hello", query_type="vector", vector_column_name="vector")
+        assert background_loop._EMBEDDING_EXECUTOR is None
+
+        assert await tbl.embedding_functions() == {}
+        assert background_loop._EMBEDDING_EXECUTOR is None
+
+        assert await empty_emb_tbl.embedding_functions() == {}
+        assert background_loop._EMBEDDING_EXECUTOR is None
+    finally:
+        if db is not None:
+            db.close()
+        background_loop.reset_background_loop()
+
+
+@pytest.mark.asyncio
+async def test_async_search_prunes_embedding_cache_when_lock_busy(tmp_path):
+    import threading
+    from lancedb import background_loop
+
+    db = None
+    locked = threading.Event()
+    release = threading.Event()
+    holder = None
+    try:
+        background_loop.reset_background_loop()
+        db = await lancedb.connect_async(tmp_path)
+        tbl = await db.create_table(
+            "stale_cache",
+            pa.table(
+                {
+                    "id": [1],
+                    "text": ["hello"],
+                    "vector": pa.array([[1.0, 2.0]], type=pa.list_(pa.float32(), 2)),
+                }
+            ),
+        )
+        cache = tbl._embedding_function_cache
+
+        def hold_lock():
+            with cache._lock:
+                cache._entries["vector"] = object()
+                locked.set()
+                release.wait(timeout=5.0)
+
+        holder = threading.Thread(target=hold_lock, daemon=True)
+        holder.start()
+        assert locked.wait(timeout=5.0)
+
+        search_task = asyncio.create_task(
+            tbl.search("hello", query_type="auto", vector_column_name="vector")
+        )
+        for _ in range(200):
+            if background_loop._EMBEDDING_EXECUTOR is not None:
+                break
+            await asyncio.sleep(0.005)
+        assert background_loop._EMBEDDING_EXECUTOR is not None
+
+        release.set()
+        holder.join(timeout=5.0)
+        assert not holder.is_alive()
+
+        await search_task
+        assert "vector" not in cache._entries
+    finally:
+        release.set()
+        if holder is not None:
+            holder.join(timeout=5.0)
+        if db is not None:
+            db.close()
+        background_loop.reset_background_loop()
+
+
 @pytest.mark.experimental_functions
 @pytest.mark.parametrize("batch_size", [None, 8])
 def test_computed_column_declare_and_refresh(tmp_path, batch_size):
```

---

### Incident Patch 3: `9153342e` (2026-12-26)
**Commit Message**: fix(python): reuse one metrics snapshot per OpenTelemetry collection (#7448)

Follow-up to #6015.

## Summary

Shares one `snapshot_lancedb_metrics()` call across all Python
observable callbacks in a single OpenTelemetry collection cycle in
`lancedb.otel.instrument_lancedb_metrics`:

- **Root cause**: `scalar_callback`, `bucket_callback`, and
`field_callback` (registered separately for `_count` and `_sum`) each
called `snapshot_lancedb_metrics()` independently. During a single
`MetricReader` collection, updates landing between callbacks caused
separate captures and different readings across counter, gauge,
histogram `_bucket`, `_count`, and `_sum` callbacks.
- **Fix**: Materialize the catalog once, assign each registered callback
a monotonically increasing ID, and cache points keyed by metric name
under a `threading.Lock` for the current collection cycle. A new
snapshot is captured when the cache is empty or `callback_id <=
last_callback_id` (resetting cycle state cleanly after snapshot
exceptions caught by the OpenTelemetry SDK or partial cycles), and the
cache clears after the final callback (`total_callbacks - 1`) finishes.

## Caller Guidance and Scope

- Non-breaking change: e

**File**: `python/python/lancedb/otel.py` (modified, +47/-8)
```diff
@@ -17,6 +17,7 @@
 
 from __future__ import annotations
 
+import threading
 import warnings
 from typing import TYPE_CHECKING, Optional
 
@@ -92,21 +93,59 @@ def instrument_lancedb_metrics(
     provider = meter_provider or get_meter_provider()
     meter = provider.get_meter("lancedb")
 
+    catalog = list(lancedb_metrics_catalog())
+    total_callbacks = sum(
+        1 if desc.kind in ("counter", "gauge") else 3 if desc.kind == "histogram" else 0
+        for desc in catalog
+    )
+    lock = threading.Lock()
+    cached_by_name: Optional[dict[str, list]] = None
+    last_callback_id = -1
+    next_callback_id = 0
+
+    def alloc_callback_id() -> int:
+        nonlocal next_callback_id
+        callback_id = next_callback_id
+        next_callback_id += 1
+        return callback_id
+
+    def get_points(callback_id: int, metric_name: str):
+        nonlocal cached_by_name, last_callback_id
+        with lock:
+            if cached_by_name is None or callback_id <= last_callback_id:
+                cached_by_name = None
+                last_callback_id = callback_id
+                points_by_name: dict[str, list] = {}
+                for point in snapshot_lancedb_metrics():
+                    points_by_name.setdefault(point.name, []).append(point)
+                cached_by_name = points_by_name
+            else:
+                last_callback_id = callback_id
+            points = cached_by_name.get(metric_name, ())
+            if callback_id == total_callbacks - 1:
+                cached_by_name = None
+                last_callback_id = -1
+            return points
+
     def scalar_callback(metric_name: str):
+        callback_id = alloc_callback_id()
+
         def callback(_options):
             return [
                 Observation(point.value, point.attributes)
-                for point in snapshot_lancedb_metrics()
-                if point.name == metric_name and point.value is not None
+                for point in get_points(callback_id, metric_name)
+                if point.value is not None
             ]
 
         return callback
 
     def bucket_callback(metric_name: str):
+        callback_id = alloc_callback_id()
+
         def callback(_options):
             observations = []
-            for point in snapshot_lancedb_metrics():
-                if point.name != metric_name or point.buckets is None:
+            for point in get_points(callback_id, metric_name):
+                if point.buckets is None:
                     continue
                 for le, cumulative in point.buckets:
                     attributes = dict(point.attributes)
@@ -117,19 +156,19 @@ def callback(_options):
         return callback
 
     def field_callback(metric_name: str, field: str):
+        callback_id = alloc_callback_id()
+
         def callback(_options):
             observations = []
-            for point in snapshot_lancedb_metrics():
-                if point.name != metric_name:
-                    continue
+            for point in get_points(callback_id, metric_name):
                 value = getattr(point, field)
                 if value is not None:
                     observations.append(Observation(value, point.attributes))
             return observations
 
         return callback
 
-    for desc in lancedb_metrics_catalog():
+    for desc in catalog:
         unit = desc.unit or ""
         if desc.kind == "counter":
             meter.create_observable_counter(
```

**File**: `python/tests/test_otel.py` (modified, +196/-0)
```diff
@@ -99,3 +99,199 @@ def test_instrument_warns_when_recorder_unavailable(monkeypatch):
     provider = MeterProvider(metric_readers=[reader])
     with pytest.warns(UserWarning, match="recorder"):
         assert otel.instrument_lancedb_metrics(provider) is False
+
+
+def test_instrument_lancedb_metrics_reuses_snapshot_per_collection(monkeypatch):
+    pytest.importorskip("opentelemetry.sdk.metrics")
+    from types import SimpleNamespace
+
+    import lancedb.otel as otel
+    from opentelemetry.sdk.metrics import MeterProvider
+    from opentelemetry.sdk.metrics.export import InMemoryMetricReader
+
+    catalog = [
+        SimpleNamespace(name="test_counter", kind="counter", unit="1", description="c"),
+        SimpleNamespace(name="test_gauge", kind="gauge", unit="1", description="g"),
+        SimpleNamespace(name="test_hist", kind="histogram", unit="s", description="h"),
+    ]
+    calls = 0
+
+    def fake_snapshot():
+        nonlocal calls
+        calls += 1
+        n = calls
+        return [
+            SimpleNamespace(name="test_counter", value=n, attributes={"op": "read"}),
+            SimpleNamespace(name="test_gauge", value=n, attributes={"op": "read"}),
+            SimpleNamespace(
+                name="test_hist",
+                buckets=[("+Inf", n)],
+                count=n,
+                sum=n * 0.5,
+                attributes={"op": "read"},
+            ),
+        ]
+
+    monkeypatch.setattr(otel, "_INSTRUMENTED", False)
+    monkeypatch.setattr(otel, "register_lancedb_metrics_recorder", lambda: True)
+    monkeypatch.setattr(otel, "lancedb_metrics_catalog", lambda: catalog)
+    monkeypatch.setattr(otel, "snapshot_lancedb_metrics", fake_snapshot)
+
+    reader = InMemoryMetricReader()
+    provider = MeterProvider(metric_readers=[reader])
+    assert otel.instrument_lancedb_metrics(provider) is True
+
+    first = _metrics_by_name(reader)
+    assert calls == 1
+    assert list(first["test_counter"].data.data_points)[0].value == 1
+    assert list(first["test_gauge"].data.data_points)[0].value == 1
+    assert list(first["test_hist_bucket"].data.data_points)[0].value == 1
+    assert list(first["test_hist_count"].data.data_points)[0].value == 1
+    assert list(first["test_hist_sum"].data.data_points)[0].value == 0.5
+
+    second = _metrics_by_name(reader)
+    assert calls == 2
+    assert list(second["test_counter"].data.data_points)[0].value == 2
+    assert list(second["test_gauge"].data.data_points)[0].value == 2
+    assert list(second["test_hist_bucket"].data.data_points)[0].value == 2
+    assert list(second["test_hist_count"].data.data_points)[0].value == 2
+    assert list(second["test_hist_sum"].data.data_points)[0].value == 1.0
+
+
+def test_instrument_lancedb_metrics_recovers_after_snapshot_error_and_partial_cycle(
+    monkeypatch,
+):
+    pytest.importorskip("opentelemetry.sdk.metrics")
+    from types import SimpleNamespace
+
+    import lancedb.otel as otel
+
+    catalog = [
+        SimpleNamespace(name="test_counter", kind="counter", unit="1", description="c"),
+        SimpleNamespace(name="test_hist", kind="histogram", unit="s", description="h"),
+    ]
+    recorded_callbacks = {}
+
+    class FakeMeter:
+        def create_observable_counter(self, name, callbacks=None, **_kwargs):
+            recorded_callbacks[name] = callbacks[0]
+
+        def create_observable_gauge(self, name, callbacks=None, **_kwargs):
+            recorded_callbacks[name] = callbacks[0]
+
+    class FakeProvider:
+        def get_meter(self, _name):
+            return FakeMeter()
+
+    calls = 0
+    fail_next = True
+
+    def fake_snapshot():
+        nonlocal calls, fail_next
+        calls += 1
+        if fail_next:
+            fail_next = False
+            raise RuntimeError("snapshot boom")
+        n = calls
+        return [
+            SimpleNamespace(name="test_counter", value=n, attributes={"op": "read"}),
+            SimpleNamespace(
+                name="test_hist",
+                buckets=[("+Inf", n)],
+                count=n,
+                sum=n * 0.5,
+                attributes={"op": "read"},
+            ),
+        ]
+
+    monkeypatch.setattr(otel, "_INSTRUMENTED", False)
+    monkeypatch.setattr(otel, "register_lancedb_metrics_recorder", lambda: True)
+    monkeypatch.setattr(otel, "lancedb_metrics_catalog", lambda: catalog)
+    monkeypatch.setattr(otel, "snapshot_lancedb_metrics", fake_snapshot)
+
+    assert otel.instrument_lancedb_metrics(FakeProvider()) is True
+
+    # Failed snapshot must propagate and leave no stale snapshot cached.
+    with pytest.raises(RuntimeError, match="snapshot boom"):
+        recorded_callbacks["test_counter"](None)
+    assert calls == 1
+
+    # Partial cycle: invoke only the first callback, then restart from it;
+    # the repeated callback must capture a fresh snapshot.
+    obs_partial = recorded_callbacks["test_counter"](None)
+    assert calls == 2
+    assert obs_partial[0].value == 2
+
+    
```

#### Recent Merged Pull Requests:
- **PR #7476** (2026-12-26): fix(python): write string and binary view columns on PyArrow 16 and 17 (@greglum)
- **PR #7473** (2026-12-26): fix(python): package globals that a class attribute is named after (@biru-codeastromer)
- **PR #7471** (2026-12-26): fix(python): keep row ids of in-memory tables in StreamingDataset blocks (@biru-codeastromer)
- **PR #7469** (2026-12-26): fix(python): keep the order of renamed columns in namespace queries (@biru-codeastromer)
- **PR #7465** (2026-12-26): fix(nodejs): search with multivector rows and batches of row vectors (@greglum)
- **PR #7464** (2026-12-26): fix(python): fill bad float16 vectors on PyArrow 16 to 20 (@greglum)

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

## X. python): preserve query result errors on exit and base exceptions

**RULE**:
When implementing operations in `python/python/lancedb/query.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `31c136ff`: python): preserve query result errors on exit and base exceptions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/python/lancedb/query.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
            indices = pc.index_in(
                results["_rowid"], original_distance_row_ids, skip_nulls=True
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    @staticmethod
    def _distance_indices(
        original_row_ids: pa.ChunkedArray,
        original_query_indices: Optional[pa.ChunkedArray],
        results: pa.Table,
    ):
        if original_query_indices is None or "query_index" not in results.column_names:
            return pc.index_in(results["_rowid"], original_row_ids, skip_nulls=True)

        # A row can have a different distance to each vector in a batch.
        positions: dict[tuple[Any, Any], int] = {}
        for i, key in enumerate(
            zip(original_row_ids.to_pylist(), original_query_indices.to_pylist())
        ):
            if key[0] is not None and key[1] is not None:
                positions.setdefault(key, i)

        result_keys = zip(
            results["_rowid"].to_pylist(), results["query_index"].to_pylist()
        )
        return pa.array([positions.get(key) for key in result_keys], pa.int64())

            indices = LanceHybridQueryBuilder._distance_indices(
                original_distance_row_ids,
                None,
                results,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `31c136ff` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

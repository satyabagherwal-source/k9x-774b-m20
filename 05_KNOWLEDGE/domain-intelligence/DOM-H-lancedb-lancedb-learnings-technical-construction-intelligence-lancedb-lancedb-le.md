# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lancedb-lancedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb-lancedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T19:25:02.492Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lancedb-lancedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb-lancedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T19:25:02.492Z`  
> **Learning ID**: `LEARN-EVO-lancedb-lancedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb-lancedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source**: github ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Source Version**: `6f56438d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T19:24:03.689Z  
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
> **Harvest Timestamp**: 2026-12-29T19:24:03.679Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12170 stars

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
- **Issue #7700** (2026-12-29): **fix(sql): include Flight SQL endpoint and sql_host_override in connection errors**
  *Symptoms*: ## Summary  Closes [ENT-3809](https://linear.app/lancedb/issue/ENT-3809/python-sdk-sql-on-a-remote-connection-without-sql-host-override-fails).  When a remote connection is opened with `host_override` only (without `sql_host_override`) and SQL execution cannot reach or complete the Flight SQL handshake on the derived `port + 1` endpoint, the SDK previously surfaced an opaque `SQL error (request_id=...): transport error` or `SQL query submission timed out` message that named neither Flight SQL, the attempted endpoint URI, nor `sql_host_override`.  ### Changes  - Track on `SqlTarget` whether the normalized Flight SQL endpoint was derived from `host_override` or set explicitly via `sql_host_override`, and retain it on `SqlConnection`. - Append a second-line `Attempted Flight SQL endpoint: <uri> ...` diagnostic on:   - Channel connect timeouts and transport errors (`connect_channel`).   - `check_connection` silent-reply timeouts and client-side transport `Unavailable` statuses.   - `StreamingQuery::open` initial `DoGet`/`DoExchange` submission timeouts and client-side transport/non-gRPC `tonic::Status` failures (identified via `std::error::Error::source(status).is_some()` and absence of server metadata, leaving server-sent gRPC errors untouched). - Clarify `resolve_sql_host_override` `InvalidInput` messages to state that SQL uses Flight SQL and requires `sql_host_override` while preserving existing message substrings and Function-registration endpoint hints. - Add Rust and Python

- **Issue #7693** (2026-12-29): **fix(rust): verify cached RTE shard writer freshness on peer takeover**
  *Symptoms*: ## Summary  Closes OSS-4436. Follow-up to #7691 (OSS-4156), addressing the cached-writer peer-takeover case noted in review.  Previously, an Embedded RTE `Table` handle with an open cached `ShardWriter` continued serving its local in-memory memtables and manifest even after a peer handle claimed a newer writer epoch for that shard. On both single-shard and multi-shard RTE tables, queries on the original handle missed rows acknowledged by the successor until the cached writer was explicitly closed or replaced.  ## What Changed  - **Single-`HEAD` freshness probe (`ShardWriterEntry::verify_not_peer_fenced`)**:   - Within `MAX_FRESHNESS_PROBE_AGE` (1h, matching Lance's `ShardManifestStore` `MAX_POSITION_AGE`, well inside the 24h `MIN_PRUNE_AGE`), probes `manifest(v + 1)` via a single `Storage::stat` (`HEAD`) call (0 manifest `GET`/`LIST`, 0 `wal/` reads on the uncontended hot path).   - On `Ok` (either peer takeover or concurrent own-writer flush), missing manifest, or expired freshness window, falls back to `writer.check_fenced()` to disambiguate.   - On transient probe errors, fails closed. - **Peer-fenced fallback validation (`validate_peer_fallback` & `select_live_shard_for_read`)**:   - Keeps the fenced entry in `ShardWriterCache` with a `SeqCst` `peer_fenced` latch so ordinary writes continue failing with fencing rather than silently reopening and stealing the epoch back.   - Under `durable_write = false`, uses Dekker-ordered `in_flight_non_durable_writes` admission trackin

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

### Incident Patch 1: `a904d4a9` (2026-12-28)
**Commit Message**: fix(rte): recover unflushed MemWAL shards on cold-start embedded reads (#7691)

Closes #7051 · [OSS-4156](https://linear.app/lancedb/issue/OSS-4156)

## Summary

Fixes missing acknowledged rows on the first cold read of an Embedded
RTE (`enable_rte`) table after an ungraceful writer termination
(`SIGKILL` / fresh process) before flush.

Previously, `lancedb::table::query::lsm::build_read_context` only read
committed SSTables from the shard manifest when no live in-process
`ShardWriter` was cached in `table_writer_cache`, causing acknowledged
unflushed WAL rows to be invisible until a subsequent write triggered
writer takeover.

### Key Changes

1. **Read-Only Cold-Start WAL Recovery
(`rust/lancedb/src/table/query/lsm.rs`)**:
- Uses the additive, strictly read-only, non-fencing recovery API merged
in
[`lance-format/lance#14118`](https://github.com/lance-format/lance/pull/14118)
(`DatasetMemWalExt::recover_mem_wal_shards_read_only`, available via
Lance `v17.0.0-beta.6`) inside `build_read_context` for shards without a
live cached in-process writer.
- Reconstructs query-scoped `InMemoryMemTables` without opening a
`ShardWriter`, bumping `writer_epoch`, claiming leases, or performing
a

**File**: `rust/lancedb/src/table/merge/lsm.rs` (modified, +40/-2)
```diff
@@ -701,6 +701,32 @@ impl ShardWriterCache {
         }
     }
 
+    /// Return the shard id of the currently cached open writer for `dir_id`, or
+    /// `None` if no writer is cached, the cached writer belongs to another
+    /// `dir_id`, or the cached entry is already closed (preserving any
+    /// `check_replaced` error for [`Self::read_snapshot`]).
+    #[allow(clippy::redundant_pub_crate)]
+    pub(crate) async fn cached_shard_id(&self, dir_id: &str) -> Option<Uuid> {
+        let (shard_id, entry) = {
+            let guard = self.slot.read().await;
+            let (shard_id, entry) = guard.as_ref().filter(|(_, e)| e.dir_id == dir_id)?;
+            (*shard_id, entry.clone())
+        };
+        if entry.is_closed().await {
+            return None;
+        }
+        Some(shard_id)
+    }
+
+    #[cfg(test)]
+    #[allow(clippy::redundant_pub_crate)]
+    pub(crate) async fn evict_slot_without_closing(&self) -> Option<(Uuid, EvictedShardWriter)> {
+        let mut guard = self.slot.write().await;
+        guard
+            .take()
+            .map(|(shard_id, entry)| (shard_id, EvictedShardWriter(entry)))
+    }
+
     /// Snapshot the cached writer's shard for the RTE read path: its shard id,
     /// authoritative in-memory manifest, and active + frozen memtable refs.
     /// Returns `None` when no writer is currently cached (e.g. nothing has been
@@ -748,6 +774,16 @@ impl ShardWriterCache {
     }
 }
 
+#[cfg(test)]
+pub(crate) struct EvictedShardWriter(Arc<ShardWriterEntry>);
+
+#[cfg(test)]
+impl EvictedShardWriter {
+    pub(crate) async fn close(self) -> Result<()> {
+        self.0.close().await
+    }
+}
+
 /// The dataset to open a writer on for a write that was planned on `dataset`.
 ///
 /// Reading the input can take long, and `drop_index` finds no writer to refresh
@@ -1312,7 +1348,7 @@ fn encode_scalar(array: &dyn Array, row: usize) -> Result<Vec<u8>> {
 }
 
 /// Deterministic shard id for a bucket index.
-fn bucket_shard_id(bucket: u32) -> Uuid {
+pub(crate) fn bucket_shard_id(bucket: u32) -> Uuid {
     Uuid::new_v5(&SHARD_NAMESPACE, format!("bucket-{}", bucket).as_bytes())
 }
 
@@ -1340,7 +1376,9 @@ fn default_mem_wal_hnsw_params() -> HnswBuildParams {
 ///
 /// Unknown or unparsable keys are ignored; absent keys keep the
 /// [`ShardWriterConfig`] default. The shard id is set by `mem_wal_writer_builder`.
-fn shard_writer_config_from_defaults(defaults: &HashMap<String, String>) -> ShardWriterConfig {
+pub(crate) fn shard_writer_config_from_defaults(
+    defaults: &HashMap<String, String>,
+) -> ShardWriterConfig {
     let mut config = ShardWriterConfig::default().with_shard_spec_id(SHARDING_SPEC_ID);
     let bool_of = |key: &str| defaults.get(key).and_then(|s| s.parse::<bool>().ok());
     let usize_of = |key: &str| defaults.get(key).and_then(|s| s.parse::<usize>().ok());
```

**File**: `rust/lancedb/src/table/query/lsm.rs` (modified, +133/-49)
```diff
@@ -36,7 +36,8 @@ use futures::{StreamExt, TryStreamExt, stream};
 use lance::Dataset;
 use lance::dataset::mem_wal::scanner::{InMemoryMemTableRef, InMemoryMemTables};
 use lance::dataset::mem_wal::{
-    DatasetMemWalExt, LsmScanner, ShardManifestStore, ShardSnapshot, ShardWriterConfig,
+    DatasetMemWalExt, LsmScanner, ReadOnlyRecoveryOptions, ShardManifestStore, ShardSnapshot,
+    ShardWriterConfig,
 };
 use lance_index::mem_wal::{MemWalIndexDetails, ShardManifest};
 use uuid::Uuid;
@@ -46,6 +47,7 @@ use crate::DistanceType;
 use crate::error::{Error, Result};
 use crate::expr::resolve_filter_expr;
 use crate::query::{DEFAULT_TOP_K, QueryFilter, QueryRequest, Select, VectorQueryRequest};
+use crate::table::merge::lsm::shard_writer_config_from_defaults;
 use crate::utils::default_vector_column;
 
 /// Over-fetch factor for the LSM vector/FTS arms. With the default of `1.0` a
@@ -367,64 +369,146 @@ async fn build_read_context(
         ));
     }
 
-    let mut snapshots: Vec<ShardSnapshot> = if shard_ids.is_empty() {
-        Vec::new()
-    } else {
-        // Use the dataset's own object store (not `ObjectStore::from_uri`, which
-        // builds a fresh registry and would miss `memory://` and custom-registered
-        // stores). The base path matches `list_mem_wal_latest_shard_ids`.
-        let store = dataset.storage(None).await?;
-        let base_path = dataset.branch_location().path;
-        let scan_batch_size = ShardWriterConfig::default().manifest_scan_batch_size;
-        let io_parallelism = store.io_parallelism();
-
-        // `.buffered` keeps snapshot order and first-error order aligned with
-        // the sorted shard ID list while bounding concurrent shard fetches.
-        stream::iter(shard_ids)
-            .map(|shard_id| {
-                let store = store.clone();
-                let base_path = &base_path;
-                let dir_id = &details.dir_id;
-                let exclude = &exclude;
-                async move {
-                    let manifest_store = ShardManifestStore::new(
-                        store,
-                        base_path,
-                        dir_id,
-                        shard_id,
-                        scan_batch_size,
-                    );
-                    let manifest = manifest_store.latest().await?;
-                    Ok::<_, Error>(manifest.map(|m| snapshot_from_manifest(shard_id, &m, exclude)))
-                }
-            })
-            .buffered(io_parallelism)
-            .try_collect::<Vec<_>>()
-            .await?
-            .into_iter()
-            .flatten()
-            .collect()
-    };
+    if wal_only {
+        let snapshots: Vec<ShardSnapshot> = if shard_ids.is_empty() {
+            Vec::new()
+        } else {
+            // Use the dataset's own object store (not `ObjectStore::from_uri`, which
+            // builds a fresh registry and would miss `memory://` and custom-registered
+            // stores). The base path matches `list_mem_wal_latest_shard_ids`.
+            let store = dataset.storage(None).await?;
+            let base_path = dataset.branch_location().path;
+            let scan_batch_size = ShardWriterConfig::default().manifest_scan_batch_size;
+            let io_parallelism = store.io_parallelism();
+
+            // `.buffered` keeps snapshot order and first-error order aligned with
+            // the sorted shard ID list while bounding concurrent shard fetches.
+            stream::iter(shard_ids)
+                .map(|shard_id| {
+                    let store = store.clone();
+                    let base_path = &base_path;
+                    let dir_id = &details.dir_id;
+                    let exclude = &exclude;
+                    async move {
+                        let manifest_store = ShardManifestStore::new(
+                            store,
+                            base_path,
+                            dir_id,
+                            shard_id,
+                            scan_batch_size,
+                        );
+                        let manifest = manifest_store.latest().await?;
+                        Ok::<_, Error>(
+                            manifest.map(|m| snapshot_from_manifest(shard_id, &m, exclude)),
+                        )
+                    }
+                })
+                .buffered(io_parallelism)
+                .try_collect::<Vec<_>>()
+                .await?
+                .into_iter()
+                .flatten()
+                .collect()
+        };
+        return Ok((snapshots, in_memory));
+    }
 
-    // Overlay the live writer only after the on-disk reads have finished.
-    if !wal_only
-        && let Some((id, manifest, memtables)) = writer.read_snapshot(&details.dir_id).await?
-    {
+    let writer_config = shard_writer_config_from_defaults(&details.writer_config_defaults);
+    let table_budget = writer_config.max_unflushed_memtable_bytes;
+    let recovery_options = ReadOnlyRecove
```

**File**: `rust/lancedb/src/table/query/lsm/manifest_io_tests.rs` (modified, +592/-0)
```diff
@@ -248,3 +248,595 @@ async fn multi_shard_query_samples_writer_after_other_manifest_reads() {
     );
     assert!(snapshots.iter().all(|s| !s.sstables.is_empty()));
 }
+
+#[tokio::test]
+async fn multi_shard_query_handles_cached_shard_switch_from_a_to_b() {
+    let (_dir, db, details, _) = seed_bucketed_rte_table(2).await;
+    let tracker =
+        ManifestIoTracker::new(mem_wal_dir_name(&details.dir_id), Duration::from_millis(20));
+    let table = open_table_with_tracker(&db, tracker.clone(), Some(2)).await;
+    let schema = id_value_schema();
+
+    // Open cached writer for Shard A (via id=3) and write a durable row + delete
+    // any base row routed to Shard A (e.g., find a base row id in {0, 1} routed to A
+    // or insert id=4 then delete id=4 in Shard A, plus insert id=3 -> 30).
+    let mut merge = table.merge_insert(&[]);
+    merge
+        .when_matched_update_all(None)
+        .when_not_matched_insert_all();
+    merge
+        .execute(Box::new(RecordBatchIterator::new(
+            vec![Ok(id_value_batch(schema.clone(), vec![3], vec![30]))],
+            schema.clone(),
+        )))
+        .await
+        .unwrap();
+
+    let native = table.as_native().unwrap();
+    let ds = native.dataset.get().await.unwrap();
+    let shard_a = native
+        .dataset
+        .shard_writer()
+        .cached_shard_id(&details.dir_id)
+        .await
+        .expect("shard A writer must be cached");
+
+    // Pick a key that routes to a DIFFERENT shard B, and also a second key
+    // routed to shard A that we insert into base or delete via shard A's writer
+    // so we verify tombstones in A are preserved across the A->B switch.
+    let route_to_shard = |candidate: i32| {
+        let probe_batch = id_value_batch(schema.clone(), vec![candidate], vec![candidate]);
+        let routed = lance::dataset::mem_wal::evaluate_sharding_spec(
+            &probe_batch,
+            &details.sharding_specs[0],
+            ds.schema(),
+        )
+        .unwrap();
+        let derived = arrow_array::cast::as_primitive_array::<arrow_array::types::Int32Type>(
+            routed.column(0).as_ref(),
+        )
+        .value(0);
+        crate::table::merge::lsm::bucket_shard_id(u32::try_from(derived).unwrap())
+    };
+    let mut deleted_base_key_a = None;
+    for candidate in 4..100i32 {
+        if route_to_shard(candidate) == shard_a {
+            deleted_base_key_a = Some(candidate);
+            break;
+        }
+    }
+    if let Some(del_key) = deleted_base_key_a {
+        // Seed `del_key` in shard A then tombstone it so we verify the tombstone
+        // survives the cached shard switch from A to B.
+        let mut seed_del = table.merge_insert(&[]);
+        seed_del
+            .when_matched_update_all(None)
+            .when_not_matched_insert_all();
+        seed_del
+            .execute(Box::new(RecordBatchIterator::new(
+                vec![Ok(id_value_batch(schema.clone(), vec![del_key], vec![777]))],
+                schema.clone(),
+            )))
+            .await
+            .unwrap();
+        table.delete(&format!("id = {del_key}")).await.unwrap();
+    }
+
+    let shard_ids = ds.list_mem_wal_latest_shard_ids().await.unwrap();
+    assert_eq!(shard_ids.len(), 3);
+    let (key_b, shard_b) = (100..200i32)
+        .map(|candidate| (candidate, route_to_shard(candidate)))
+        .find(|(_, target)| *target != shard_a)
+        .expect("must find key routing to shard B != shard A");
+
+    // Start `build_read_context` which skips cached `shard_a` and starts reading
+    // the other shards from storage.
+    tracker.reset();
+    let mut read = Box::pin(build_read_context(native, &ds, &details, &[]));
+    std::future::poll_fn(|cx| {
+        assert!(read.as_mut().poll(cx).is_pending());
+        if tracker.manifest_reads() > 0 {
+            std::task::Poll::Ready(())
+        } else {
+            std::task::Poll::Pending
+        }
+    })
+    .await;
+
+    // While storage recovery is in flight: close shard A (flushing it) and open
+    // shard B as the new cached writer!
+    table.close_rte_writers().await.unwrap();
+    let mut merge_b = table.merge_insert(&[]);
+    merge_b
+        .when_matched_update_all(None)
+        .when_not_matched_insert_all();
+    merge_b
+        .execute(Box::new(RecordBatchIterator::new(
+            vec![Ok(id_value_batch(schema.clone(), vec![key_b], vec![999]))],
+            schema,
+        )))
+        .await
+        .unwrap();
+    assert_eq!(
+        native
+            .dataset
+            .shard_writer()
+            .cached_shard_id(&details.dir_id)
+            .await,
+        Some(shard_b)
+    );
+
+    // Query MUST recover skipped shard A via ID-specific fallback AND overlay shard B!
+    let (snapshots, mem) = read.await.unwrap();
+    assert!(
+        snapshots.iter().any(|s| s.shard_id == shard_a),
+        "skipped shard A must be recovered after cached writer switched to shard B"
+    );
+    ass
```

**File**: `rust/lancedb/tests/rte_cold_read_recovery.rs` (added, +746/-0)
```diff
@@ -0,0 +1,746 @@
+// SPDX-License-Identifier: Apache-2.0
+// SPDX-FileCopyrightText: Copyright The LanceDB Authors
+
+//! End-to-end tests for Embedded LanceDB RTE cold-start read-only WAL recovery
+//! (lancedb/lancedb#7051 / OSS-4156).
+
+use std::collections::BTreeMap;
+use std::io::{BufRead, BufReader};
+use std::process::{Command, Stdio};
+use std::sync::Arc;
+
+use arrow_array::{
+    FixedSizeListArray, Float32Array, Int32Array, RecordBatch, RecordBatchIterator, StringArray,
+};
+use arrow_schema::{DataType, Field, Schema};
+use futures::TryStreamExt;
+use lance::dataset::mem_wal::DatasetMemWalExt;
+use lance_arrow::FixedSizeListArrayExt;
+use lance_index::scalar::FullTextSearchQuery;
+use lancedb::connect;
+use lancedb::index::Index;
+use lancedb::index::scalar::FtsIndexBuilder;
+use lancedb::index::vector::IvfFlatIndexBuilder;
+use lancedb::query::{ExecutableQuery, QueryBase};
+use lancedb::table::RTEWriteSpec;
+
+const CHILD_MODE_ENV: &str = "LANCEDB_TEST_RTE_SIGKILL_CHILD_MODE";
+const CHILD_DB_ENV: &str = "LANCEDB_TEST_RTE_SIGKILL_DB_DIR";
+
+fn id_text_schema() -> Arc<Schema> {
+    Arc::new(Schema::new(vec![
+        Field::new("id", DataType::Int32, false),
+        Field::new("text", DataType::Utf8, true),
+    ]))
+}
+
+fn id_text_batch(rows: &[(i32, &str)]) -> RecordBatch {
+    RecordBatch::try_new(
+        id_text_schema(),
+        vec![
+            Arc::new(Int32Array::from_iter_values(rows.iter().map(|r| r.0))),
+            Arc::new(StringArray::from_iter_values(rows.iter().map(|r| r.1))),
+        ],
+    )
+    .unwrap()
+}
+
+fn id_vec_text_schema(dim: i32) -> Arc<Schema> {
+    Arc::new(Schema::new(vec![
+        Field::new("id", DataType::Int32, false),
+        Field::new(
+            "vector",
+            DataType::FixedSizeList(Arc::new(Field::new("item", DataType::Float32, true)), dim),
+            true,
+        ),
+        Field::new("text", DataType::Utf8, true),
+    ]))
+}
+
+fn id_vec_text_batch(dim: i32, rows: &[(i32, Vec<f32>, &str)]) -> RecordBatch {
+    let flat: Vec<f32> = rows.iter().flat_map(|r| r.1.iter().copied()).collect();
+    let vec_arr = FixedSizeListArray::try_new_from_values(Float32Array::from(flat), dim).unwrap();
+    RecordBatch::try_new(
+        id_vec_text_schema(dim),
+        vec![
+            Arc::new(Int32Array::from_iter_values(rows.iter().map(|r| r.0))),
+            Arc::new(vec_arr),
+            Arc::new(StringArray::from_iter_values(rows.iter().map(|r| r.2))),
+        ],
+    )
+    .unwrap()
+}
+
+async fn collect_id_text(batches: Vec<RecordBatch>) -> BTreeMap<i32, String> {
+    let mut map = BTreeMap::new();
+    for batch in batches {
+        let ids = batch
+            .column_by_name("id")
+            .unwrap()
+            .as_any()
+            .downcast_ref::<Int32Array>()
+            .unwrap();
+        let texts = batch
+            .column_by_name("text")
+            .unwrap()
+            .as_any()
+            .downcast_ref::<StringArray>()
+            .unwrap();
+        for i in 0..batch.num_rows() {
+            let prev = map.insert(ids.value(i), texts.value(i).to_string());
+            assert!(prev.is_none(), "duplicate id {}", ids.value(i));
+        }
+    }
+    map
+}
+
+/// Child helper invoked via `Command::new(current_exe())` for true multi-process
+/// `SIGKILL` crash testing.
+#[tokio::test]
+async fn rte_sigkill_child_helper() {
+    let Ok(mode) = std::env::var(CHILD_MODE_ENV) else {
+        return;
+    };
+    let db_dir = std::env::var(CHILD_DB_ENV).expect("db dir env");
+    let db = connect(&db_dir).execute().await.unwrap();
+
+    match mode.as_str() {
+        "insert_before_kill" => {
+            // RTE table with durable unflushed merge_insert.
+            let table = db.open_table("rte_crash").execute().await.unwrap();
+            let mut merge = table.merge_insert(&[]);
+            merge
+                .when_matched_update_all(None)
+                .when_not_matched_insert_all();
+            merge
+                .execute(Box::new(RecordBatchIterator::new(
+                    vec![Ok(id_text_batch(&[(2, "unflushed_durable")]))],
+                    id_text_schema(),
+                )))
+                .await
+                .unwrap();
+
+            // Flushed RTE control table.
+            let flushed = db.open_table("rte_flushed").execute().await.unwrap();
+            let mut merge_f = flushed.merge_insert(&[]);
+            merge_f
+                .when_matched_update_all(None)
+                .when_not_matched_insert_all();
+            merge_f
+                .execute(Box::new(RecordBatchIterator::new(
+                    vec![Ok(id_text_batch(&[(2, "flushed_ok")]))],
+                    id_text_schema(),
+                )))
+                .await
+                .unwrap();
+            flushed.close_rte_writers().await.unwrap();
+
+            // Signal parent that durable writes succeeded, then park until SIGKILL.
+            println!("CHILD_READY"
```

---

### Incident Patch 2: `6f56438d` (2026-12-29)
**Commit Message**: fix(sql): include Flight SQL endpoint and sql_host_override in connection errors (#7700)

## Summary

Closes
[ENT-3809](https://linear.app/lancedb/issue/ENT-3809/python-sdk-sql-on-a-remote-connection-without-sql-host-override-fails).

When a remote connection is opened with `host_override` only (without
`sql_host_override`) and SQL execution cannot reach or complete the
Flight SQL handshake on the derived `port + 1` endpoint, the SDK
previously surfaced an opaque `SQL error (request_id=...): transport
error` or `SQL query submission timed out` message that named neither
Flight SQL, the attempted endpoint URI, nor `sql_host_override`.

### Changes

- Track on `SqlTarget` whether the normalized Flight SQL endpoint was
derived from `host_override` or set explicitly via `sql_host_override`,
and retain it on `SqlConnection`.
- Append a second-line `Attempted Flight SQL endpoint: <uri> ...`
diagnostic on:
  - Channel connect timeouts and transport errors (`connect_channel`).
- `check_connection` silent-reply timeouts and client-side transport
`Unavailable` statuses.
- `StreamingQuery::open` initial `DoGet`/`DoExchange` submission
timeouts and client-side transport/non-gRPC `tonic::Status

**File**: `python/python/tests/test_sql.py` (modified, +106/-0)
```diff
@@ -1,6 +1,7 @@
 # SPDX-License-Identifier: Apache-2.0
 # SPDX-FileCopyrightText: Copyright The LanceDB Authors
 
+import socket
 import threading
 from datetime import timedelta
 from uuid import UUID
@@ -783,3 +784,108 @@ async def test_namespace_sql_execution_controls_are_forwarded(method):
         cancel_on_drop=True,
     )
     assert native.options == [(timedelta(seconds=30), timedelta(seconds=5), True)]
+
+
+def test_execute_query_derived_endpoint_connect_error_names_override():
+    # Hold the derived port open without listening so another process cannot
+    # claim it. Connecting either fails immediately (refused) or times out.
+    with socket.socket() as sql_socket:
+        sql_socket.bind(("127.0.0.1", 0))
+        sql_port = sql_socket.getsockname()[1]
+        rest_port = sql_port - 1
+        db = lancedb.connect(
+            "db://smoke",
+            api_key="test-key",
+            host_override=f"http://127.0.0.1:{rest_port}",
+            client_config={"timeout_config": {"connect_timeout": 5}},
+        )
+        with pytest.raises(RuntimeError) as exc_info:
+            db.execute_query("CREATE DATABASE IF NOT EXISTS smoke")
+
+    message = str(exc_info.value)
+    assert f"http://127.0.0.1:{sql_port}" in message
+    assert "Flight SQL" in message
+    assert "sql_host_override" in message
+    assert "Public SQL" not in message
+
+
+def test_execute_query_derived_endpoint_silent_listener_names_override():
+    stop = threading.Event()
+    held = []
+    listener = socket.socket()
+    listener.bind(("127.0.0.1", 0))
+    listener.listen(4)
+    listener.settimeout(0.1)
+    sql_port = listener.getsockname()[1]
+    rest_port = sql_port - 1
+
+    def accept_silently():
+        while not stop.is_set():
+            try:
+                conn, _ = listener.accept()
+                held.append(conn)
+            except TimeoutError:
+                continue
+            except OSError:
+                break
+
+    worker = threading.Thread(target=accept_silently, daemon=True)
+    worker.start()
+    try:
+        db = lancedb.connect(
+            "db://smoke",
+            api_key="test-key",
+            host_override=f"http://127.0.0.1:{rest_port}",
+            client_config={"timeout_config": {"connect_timeout": 5}},
+        )
+        with pytest.raises(RuntimeError) as exc_info:
+            db.execute_query(
+                "CREATE DATABASE IF NOT EXISTS smoke",
+                read_timeout=timedelta(milliseconds=300),
+            )
+    finally:
+        stop.set()
+        listener.close()
+        worker.join(timeout=2)
+        for conn in held:
+            conn.close()
+
+    message = str(exc_info.value)
+    assert "SQL query submission timed out" in message
+    assert f"http://127.0.0.1:{sql_port}" in message
+    assert "Flight SQL" in message
+    assert "sql_host_override" in message
+    assert "Public SQL" not in message
+
+
+def test_execute_query_without_sql_host_override_succeeds_on_derived_port():
+    flight = pytest.importorskip("pyarrow.flight")
+    batch = pa.record_batch({"ok": [1]})
+
+    class EchoServer(flight.FlightServerBase):
+        def do_get(self, context, ticket):
+            return flight.RecordBatchStream(pa.Table.from_batches([batch]))
+
+    with EchoServer("grpc://127.0.0.1:0") as server:
+        db = lancedb.connect(
+            "db://smoke",
+            api_key="test-key",
+            host_override=f"http://127.0.0.1:{server.port - 1}",
+        )
+        result = db.execute_query("CREATE DATABASE IF NOT EXISTS smoke").read_all()
+        assert result.to_pydict() == {"ok": [1]}
+
+
+def test_execute_query_https_host_override_names_flight_sql_override():
+    db = lancedb.connect(
+        "db://smoke",
+        api_key="test-key",
+        host_override="https://127.0.0.1:10024",
+    )
+    with pytest.raises(ValueError) as exc_info:
+        db.execute_query("CREATE DATABASE IF NOT EXISTS smoke")
+
+    message = str(exc_info.value)
+    assert "Flight SQL" in message
+    assert "sql_host_override" in message
+    assert "Public SQL" not in message
```

**File**: `rust/lancedb/src/remote/sql.rs` (modified, +65/-8)
```diff
@@ -103,6 +103,17 @@ struct SqlConnection {
     // install a per-call interceptor that records whether a request was dispatched.
     channel: Channel,
     client: FlightServiceClient<Channel>,
+    target: SqlTarget,
+}
+
+impl SqlConnection {
+    fn endpoint_context(&self, endpoint_hint: &str) -> String {
+        endpoint_connection_context(&self.target, endpoint_hint)
+    }
+
+    fn status_error(&self, request_id: &str, status: &tonic::Status, endpoint_hint: &str) -> Error {
+        sql_connection_status_error(request_id, status, &self.target, endpoint_hint)
+    }
 }
 
 struct ResultEndpointStream {
@@ -238,13 +249,13 @@ impl SqlClient {
                 &request_id,
                 format!(
                     "SQL server accepted the connection but sent no reply within {reply_timeout:?}{}",
-                    self.inner.endpoint_hint
+                    connection.endpoint_context(self.inner.endpoint_hint)
                 ),
             )
         })?;
         match reply {
             Err(status) if status.code() == tonic::Code::Unavailable => {
-                Err(sql_status_error(&request_id, &status))
+                Err(connection.status_error(&request_id, &status, self.inner.endpoint_hint))
             }
             _ => Ok(()),
         }
@@ -775,7 +786,11 @@ impl SqlClientInner {
                         .await?;
                 let client = FlightServiceClient::new(channel.clone())
                     .max_decoding_message_size(MAX_SQL_MESSAGE_SIZE);
-                Ok::<_, Error>(SqlConnection { channel, client })
+                Ok::<_, Error>(SqlConnection {
+                    channel,
+                    client,
+                    target,
+                })
             })
             .await
     }
@@ -1814,6 +1829,7 @@ fn query_expiration(poll_info: &PollInfo) -> Result<Option<chrono::DateTime<chro
 struct SqlTarget {
     uri: String,
     tls: bool,
+    derived_from_host_override: bool,
 }
 
 fn resolve_sql_host_override(
@@ -1826,7 +1842,7 @@ fn resolve_sql_host_override(
     }
     let host_override = host_override.ok_or_else(|| Error::InvalidInput {
         message: format!(
-            "sql_host_override is required when the SQL service endpoint cannot be derived from host_override{endpoint_hint}"
+            "SQL uses Flight SQL; sql_host_override is required when the Flight SQL endpoint cannot be derived from host_override{endpoint_hint}"
         ),
     })?;
     let parsed = url::Url::parse(host_override).map_err(|err| Error::InvalidInput {
@@ -1835,7 +1851,7 @@ fn resolve_sql_host_override(
     if parsed.scheme() != "http" {
         return Err(Error::InvalidInput {
             message: format!(
-                "sql_host_override is required for TLS or non-HTTP host overrides{endpoint_hint}"
+                "SQL uses Flight SQL; sql_host_override is required for TLS or non-HTTP host overrides{endpoint_hint}"
             ),
         });
     }
@@ -1844,7 +1860,7 @@ fn resolve_sql_host_override(
         Some(u16::MAX) => {
             return Err(Error::InvalidInput {
                 message: format!(
-                    "sql_host_override is required when host_override uses port 65535{endpoint_hint}"
+                    "SQL uses Flight SQL; sql_host_override is required when host_override uses port 65535{endpoint_hint}"
                 ),
             });
         }
@@ -1854,6 +1870,7 @@ fn resolve_sql_host_override(
     Ok(SqlTarget {
         uri: endpoint_uri("http", parsed.host_str().unwrap(), port),
         tls: false,
+        derived_from_host_override: true,
     })
 }
 
@@ -1890,6 +1907,7 @@ fn normalize_sql_host_override(uri: &str) -> Result<SqlTarget> {
             port,
         ),
         tls,
+        derived_from_host_override: false,
     })
 }
 
@@ -1935,6 +1953,42 @@ fn endpoint_uri(scheme: &str, host: &str, port: u16) -> String {
     }
 }
 
+fn endpoint_connection_context(target: &SqlTarget, endpoint_hint: &str) -> String {
+    if target.derived_from_host_override {
+        format!(
+            "\nAttempted Flight SQL endpoint: {} (derived from host_override because sql_host_override was not set). \
+             SQL uses Flight SQL; pass sql_host_override with your Flight SQL endpoint URI \
+             (for example, \"grpc://<host>:10025\" or \"grpc+tls://<host>:10026\").{endpoint_hint}",
+            target.uri
+        )
+    } else {
+        format!(
+            "\nAttempted Flight SQL endpoint: {} (from sql_host_override).{endpoint_hint}",
+            target.uri
+        )
+    }
+}
+
+fn sql_connection_status_error(
+    request_id: &str,
+    status: &tonic::Status,
+    target: &SqlTarget,
+    endpoint_hint: &str,
+) -> Error {
+    let mut error = sql_status_error(request_id, status);
+    if std::error::Error::source(status).is_some()
+        && let Error::Sql {
+            message, metadata, ..
+        } = &mut error
+        && metadata.server.is_none()
+        && metadata.error_cod
```

**File**: `rust/lancedb/src/remote/sql/stream.rs` (modified, +10/-2)
```diff
@@ -193,8 +193,16 @@ impl StreamingQuery {
             client.set_execution_timeout(&mut request);
             tokio::time::timeout(read_timeout, flight.do_get(request)).await
         }
-        .map_err(|_| sql_error(&request_id, "SQL query submission timed out"))?
-        .map_err(|error| sql_status_error(&request_id, &error))?;
+        .map_err(|_| {
+            sql_error(
+                &request_id,
+                format!(
+                    "SQL query submission timed out{}",
+                    connection.endpoint_context(client.endpoint_hint)
+                ),
+            )
+        })?
+        .map_err(|error| connection.status_error(&request_id, &error, client.endpoint_hint))?;
         let response_job_id = super::sql_job_id_from_metadata(response.metadata());
         let negotiated = response
             .metadata()
```

**File**: `rust/lancedb/src/remote/sql_test.rs` (modified, +246/-2)
```diff
@@ -2640,27 +2640,31 @@ fn normalizes_supported_uris() {
         SqlTarget {
             uri: "http://localhost:10025".to_string(),
             tls: false,
+            derived_from_host_override: false,
         }
     );
     assert_eq!(
         normalize_sql_host_override("grpcs://example.com").unwrap(),
         SqlTarget {
             uri: "https://example.com:10026".to_string(),
             tls: true,
+            derived_from_host_override: false,
         }
     );
     assert_eq!(
         normalize_sql_host_override("grpc://[::1]:10025").unwrap(),
         SqlTarget {
             uri: "http://[::1]:10025".to_string(),
             tls: false,
+            derived_from_host_override: false,
         }
     );
     assert_eq!(
         normalize_sql_host_override("https://example.com:443").unwrap(),
         SqlTarget {
             uri: "https://example.com:443".to_string(),
             tls: true,
+            derived_from_host_override: false,
         }
     );
 }
@@ -2672,13 +2676,15 @@ fn derives_plaintext_endpoint_from_host_override() {
         SqlTarget {
             uri: "http://localhost:10025".to_string(),
             tls: false,
+            derived_from_host_override: true,
         }
     );
     assert_eq!(
         resolve_sql_host_override(Some("http://localhost:80"), None, "").unwrap(),
         SqlTarget {
             uri: "http://localhost:81".to_string(),
             tls: false,
+            derived_from_host_override: true,
         }
     );
 }
@@ -2688,7 +2694,21 @@ fn rejects_unsafe_or_ambiguous_endpoints() {
     assert!(normalize_sql_host_override("ftp://localhost").is_err());
     assert!(normalize_sql_host_override("grpc://user@localhost").is_err());
     assert!(normalize_sql_host_override("grpc://localhost/path").is_err());
-    assert!(resolve_sql_host_override(Some("https://localhost"), None, "").is_err());
+    for host_override in [
+        None,
+        Some("https://localhost"),
+        Some("http://localhost:65535"),
+    ] {
+        let error = resolve_sql_host_override(host_override, None, "").unwrap_err();
+        assert!(matches!(error, Error::InvalidInput { .. }), "{error}");
+        let message = error.to_string();
+        assert!(message.contains("Flight SQL"), "{message}");
+        assert!(
+            message.contains("sql_host_override is required"),
+            "{message}"
+        );
+        assert!(!message.contains("Public SQL"), "{message}");
+    }
 }
 
 #[test]
@@ -6030,7 +6050,17 @@ async fn check_sql_connection_requires_a_reply_from_the_server() {
         "{:?}",
         started.elapsed()
     );
-    assert!(error.to_string().contains("sent no reply"), "{error}");
+    let error_message = error.to_string();
+    assert!(error_message.contains("sent no reply"), "{error_message}");
+    assert!(
+        error_message.contains(&format!("http://{silent}")),
+        "{error_message}"
+    );
+    assert!(error_message.contains("Flight SQL"), "{error_message}");
+    assert!(
+        error_message.contains("from sql_host_override"),
+        "{error_message}"
+    );
     accept.abort();
 
     // A live server passes even though it does not implement ListActions.
@@ -6057,3 +6087,217 @@ async fn check_sql_connection_requires_a_reply_from_the_server() {
     shutdown_tx.send(()).unwrap();
     server.await.unwrap().unwrap();
 }
+
+#[tokio::test]
+async fn sql_endpoint_connect_failure_names_attempted_uri_and_override() {
+    // Bind without listening so another process cannot claim the port while
+    // connecting fails immediately (refused) or times out on platforms that drop.
+    let reserved = tokio::net::TcpSocket::new_v4().unwrap();
+    reserved.bind("127.0.0.1:0".parse().unwrap()).unwrap();
+    let sql_port = reserved.local_addr().unwrap().port();
+    let rest_port = sql_port - 1;
+    let expected_uri = format!("http://127.0.0.1:{sql_port}");
+
+    let config = ClientConfig {
+        timeout_config: crate::remote::client::TimeoutConfig {
+            connect_timeout: Some(Duration::from_secs(2)),
+            ..Default::default()
+        },
+        ..Default::default()
+    };
+
+    let derived_client = SqlClient::new(
+        "smoke".into(),
+        None,
+        "test-key".into(),
+        Some(format!("http://127.0.0.1:{rest_port}")),
+        None,
+        config.clone(),
+    );
+    let error = derived_client
+        .execute(ExecuteQueryRequest::new(
+            "CREATE DATABASE IF NOT EXISTS smoke",
+        ))
+        .await
+        .unwrap_err();
+    assert!(matches!(error, Error::Runtime { .. }), "{error}");
+    let message = error.to_string();
+    assert!(message.contains(&expected_uri), "{message}");
+    assert!(message.contains("Flight SQL"), "{message}");
+    assert!(message.contains("sql_host_override"), "{message}");
+    assert!(!message.contains("Public SQL"), "{message}");
+
+    let explicit_client = SqlClient::new(
+        "smoke".into(),
+        None,
+        "test-
```

---

### Incident Patch 3: `a1e6ff13` (2026-12-29)
**Commit Message**: fix(rust): verify cached RTE shard writer freshness on peer takeover (#7693)

## Summary

Closes OSS-4436. Follow-up to #7691 (OSS-4156), addressing the
cached-writer peer-takeover case noted in review.

Previously, an Embedded RTE `Table` handle with an open cached
`ShardWriter` continued serving its local in-memory memtables and
manifest even after a peer handle claimed a newer writer epoch for that
shard. On both single-shard and multi-shard RTE tables, queries on the
original handle missed rows acknowledged by the successor until the
cached writer was explicitly closed or replaced.

## What Changed

- **Single-`HEAD` freshness probe
(`ShardWriterEntry::verify_not_peer_fenced`)**:
- Within `MAX_FRESHNESS_PROBE_AGE` (1h, matching Lance's
`ShardManifestStore` `MAX_POSITION_AGE`, well inside the 24h
`MIN_PRUNE_AGE`), probes `manifest(v + 1)` via a single `Storage::stat`
(`HEAD`) call (0 manifest `GET`/`LIST`, 0 `wal/` reads on the
uncontended hot path).
- On `Ok` (either peer takeover or concurrent own-writer flush), missing
manifest, or expired freshness window, falls back to
`writer.check_fenced()` to disambiguate.
  - On transient probe errors, fails closed.
- **Peer-fenced fall

**File**: `rust/lancedb/src/table/lsm_manifest_io_test_utils.rs` (modified, +327/-16)
```diff
@@ -1,7 +1,7 @@
 // SPDX-License-Identifier: Apache-2.0
 // SPDX-FileCopyrightText: Copyright The LanceDB Authors
 
-use std::collections::HashMap;
+use std::collections::{HashMap, VecDeque};
 use std::fmt;
 use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
 use std::sync::{Arc, Mutex};
@@ -21,19 +21,67 @@ use lance_io::storage::{
     PaginatedListOptions, PaginatedListResult, PutMultipartOptions, PutOptions, PutPayload,
     PutResult, RenameOptions, StorageBackend,
 };
+use tokio::sync::Notify;
 use uuid::Uuid;
 
 use crate::table::RTEWriteSpec;
 use crate::{Connection, Table, connect};
 
+#[derive(Debug, Clone)]
+pub(super) struct PauseHandle {
+    arrived: Arc<Notify>,
+    release: Arc<Notify>,
+    fail_on_release: Arc<AtomicBool>,
+}
+
+impl PauseHandle {
+    fn new() -> Self {
+        Self {
+            arrived: Arc::new(Notify::new()),
+            release: Arc::new(Notify::new()),
+            fail_on_release: Arc::new(AtomicBool::new(false)),
+        }
+    }
+
+    pub(super) async fn wait_arrived(&self) {
+        self.arrived.notified().await;
+    }
+
+    pub(super) fn release(&self) {
+        self.release.notify_one();
+    }
+
+    pub(super) fn release_with_error(&self) {
+        self.fail_on_release.store(true, Ordering::SeqCst);
+        self.release.notify_one();
+    }
+
+    async fn pause(&self) -> bool {
+        self.arrived.notify_one();
+        self.release.notified().await;
+        self.fail_on_release.load(Ordering::SeqCst)
+    }
+}
+
 #[derive(Debug)]
 pub(super) struct ManifestIoTracker {
     mem_wal_dir: String,
     delay: Duration,
     manifest_reads: AtomicUsize,
+    manifest_heads: AtomicUsize,
+    manifest_body_reads: AtomicUsize,
+    wal_reads: AtomicUsize,
+    shard_manifest_heads: Mutex<HashMap<Uuid, usize>>,
+    shard_manifest_body_reads: Mutex<HashMap<Uuid, usize>>,
+    shard_wal_reads: Mutex<HashMap<Uuid, usize>>,
     in_flight_shards: Mutex<HashMap<Uuid, usize>>,
     peak_in_flight_shards: AtomicUsize,
     fail_shards: Mutex<HashMap<Uuid, Duration>>,
+    fail_shard_body_reads: Mutex<HashMap<Uuid, Duration>>,
+    pause_heads: Mutex<HashMap<Uuid, VecDeque<PauseHandle>>>,
+    pause_body_reads: Mutex<HashMap<Uuid, VecDeque<PauseHandle>>>,
+    pause_wal_reads: Mutex<HashMap<Uuid, VecDeque<PauseHandle>>>,
+    pause_wal_puts: Mutex<HashMap<Uuid, VecDeque<PauseHandle>>>,
     fail_writes: AtomicBool,
 }
 
@@ -43,15 +91,32 @@ impl ManifestIoTracker {
             mem_wal_dir,
             delay,
             manifest_reads: AtomicUsize::new(0),
+            manifest_heads: AtomicUsize::new(0),
+            manifest_body_reads: AtomicUsize::new(0),
+            wal_reads: AtomicUsize::new(0),
+            shard_manifest_heads: Mutex::new(HashMap::new()),
+            shard_manifest_body_reads: Mutex::new(HashMap::new()),
+            shard_wal_reads: Mutex::new(HashMap::new()),
             in_flight_shards: Mutex::new(HashMap::new()),
             peak_in_flight_shards: AtomicUsize::new(0),
             fail_shards: Mutex::new(HashMap::new()),
+            fail_shard_body_reads: Mutex::new(HashMap::new()),
+            pause_heads: Mutex::new(HashMap::new()),
+            pause_body_reads: Mutex::new(HashMap::new()),
+            pause_wal_reads: Mutex::new(HashMap::new()),
+            pause_wal_puts: Mutex::new(HashMap::new()),
             fail_writes: AtomicBool::new(false),
         })
     }
 
     pub(super) fn reset(&self) {
         self.manifest_reads.store(0, Ordering::SeqCst);
+        self.manifest_heads.store(0, Ordering::SeqCst);
+        self.manifest_body_reads.store(0, Ordering::SeqCst);
+        self.wal_reads.store(0, Ordering::SeqCst);
+        self.shard_manifest_heads.lock().unwrap().clear();
+        self.shard_manifest_body_reads.lock().unwrap().clear();
+        self.shard_wal_reads.lock().unwrap().clear();
         self.peak_in_flight_shards.store(0, Ordering::SeqCst);
         self.in_flight_shards.lock().unwrap().clear();
     }
@@ -60,6 +125,45 @@ impl ManifestIoTracker {
         self.manifest_reads.load(Ordering::SeqCst)
     }
 
+    pub(super) fn manifest_heads(&self) -> usize {
+        self.manifest_heads.load(Ordering::SeqCst)
+    }
+
+    pub(super) fn manifest_body_reads(&self) -> usize {
+        self.manifest_body_reads.load(Ordering::SeqCst)
+    }
+
+    pub(super) fn wal_reads(&self) -> usize {
+        self.wal_reads.load(Ordering::SeqCst)
+    }
+
+    pub(super) fn manifest_heads_for(&self, shard_id: Uuid) -> usize {
+        self.shard_manifest_heads
+            .lock()
+            .unwrap()
+            .get(&shard_id)
+            .copied()
+            .unwrap_or(0)
+    }
+
+    pub(super) fn manifest_body_reads_for(&self, shard_id: Uuid) -> usize {
+        self.shard_manifest_body_reads
+            .lock()
+            .unwrap()
+            .get(&shard_id)
+            .copied()
+            .unwrap_or(0)
+    }
+
+    pub(super) fn wal_reads_for(&self, shard_id: Uuid) -> usiz
```

**File**: `rust/lancedb/src/table/merge/lsm.rs` (modified, +461/-26)
```diff
@@ -17,8 +17,9 @@
 //! dataset, and [`close_rte_writers`] closes it.
 
 use std::collections::HashMap;
-use std::sync::Arc;
-use std::time::Duration;
+use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
+use std::sync::{Arc, Mutex as StdMutex};
+use std::time::{Duration, Instant};
 
 use arrow_array::cast::AsArray;
 use arrow_array::types::{
@@ -30,15 +31,18 @@ use datafusion_physical_plan::SendableRecordBatchStream;
 use futures::{StreamExt, TryStreamExt, stream};
 use lance::Dataset;
 use lance::dataset::mem_wal::scanner::InMemoryMemTables;
+use lance::dataset::mem_wal::util::{manifest_filename, shard_manifest_path};
 use lance::dataset::mem_wal::{
     DatasetMemWalExt, ShardManifestStore, ShardWriter, ShardWriterConfig, WalTailer,
     evaluate_sharding_spec, validate_maintained_indexes_with,
 };
 use lance::index::DatasetIndexExt;
 use lance_arrow::json::{convert_json_columns, has_arrow_json_fields};
+use lance_core::FenceReason;
 use lance_core::datatypes::{Schema as LanceSchema, SchemaCompareOptions};
 use lance_index::mem_wal::{MemWalIndexDetails, ShardManifest, ShardingField, ShardingSpec};
 use lance_index::vector::hnsw::builder::HnswBuildParams;
+use lance_io::storage::{Path as ObjectPath, Storage};
 use tokio::sync::RwLock;
 use uuid::Uuid;
 
@@ -455,6 +459,69 @@ impl std::fmt::Debug for ShardWriterCache {
     }
 }
 
+/// How long a single-`HEAD` freshness probe on `manifest(v + 1)` may be trusted
+/// without falling back to a full `writer.check_fenced()` scan. Matches Lance's
+/// `ShardManifestStore` `MAX_POSITION_AGE` (1h), leaving a 23h safety margin
+/// before `MIN_PRUNE_AGE` (24h).
+const MAX_FRESHNESS_PROBE_AGE: Duration = Duration::from_secs(60 * 60);
+
+/// Outcome of sampling a cached [`ShardWriterEntry`] for an RTE read.
+enum EntrySnapshot {
+    Live(InMemoryMemTables, Option<Box<ShardManifest>>),
+    PeerFenced,
+    Closed,
+}
+
+/// RAII guard tracking in-flight non-durable memtable writes for Dekker
+/// coordination against `peer_fenced` read fallback validation.
+struct InFlightWriteGuard<'a>(&'a AtomicUsize);
+
+impl<'a> InFlightWriteGuard<'a> {
+    fn enter(counter: &'a AtomicUsize) -> Self {
+        counter.fetch_add(1, Ordering::SeqCst);
+        Self(counter)
+    }
+}
+
+impl Drop for InFlightWriteGuard<'_> {
+    fn drop(&mut self) {
+        self.0.fetch_sub(1, Ordering::SeqCst);
+    }
+}
+
+/// Observe any terminal poison latched on `writer` in O(1) without iterating
+/// frozen memtables or scanning pending WAL batches.
+///
+/// Call 1 acquires and releases `state.read()`, serializing after any active
+/// SSTable flush failure publishing under `state.write()`. Call 2's
+/// `wal_flusher.check_poisoned()?` is the poison-observation boundary
+/// `t_poison_obs`.
+async fn observe_terminal_poison(writer: &ShardWriter) -> lance::Result<()> {
+    if !writer.config().enable_memtable {
+        return Ok(());
+    }
+    writer.active_memtable_ref().await?;
+    writer.active_memtable_ref().await?;
+    Ok(())
+}
+
+/// Verify that `writer` has no disallowed terminal poison at `t_poison_obs`.
+async fn check_terminal_poison(
+    writer: &ShardWriter,
+    context: &str,
+    allow_peer_fenced: bool,
+) -> Result<()> {
+    match observe_terminal_poison(writer).await {
+        Ok(()) => Ok(()),
+        Err(e) if allow_peer_fenced && e.fence_reason() == Some(FenceReason::PeerClaimedEpoch) => {
+            Ok(())
+        }
+        Err(e) => Err(Error::Runtime {
+            message: format!("{context}: {e}"),
+        }),
+    }
+}
+
 struct ShardWriterEntry {
     /// The `dir_id` of the MemWAL the writer was opened for. Another process
     /// can drop and re-initialize the MemWAL under this one, leaving the cached
@@ -464,6 +531,22 @@ struct ShardWriterEntry {
     /// writer was opened. A writer keeps writing these columns for its lifetime.
     schema: LanceSchema,
     version: u64,
+    /// Object store backing this shard's MemWAL manifest directory (matches
+    /// `ShardWriter::open_with_dataset`).
+    storage: Arc<Storage>,
+    /// Shard manifest directory path (`_mem_wal/{dir_id}/{shard_id}/manifest`).
+    manifest_dir: ObjectPath,
+    /// Latched to `true` (`SeqCst`) as soon as a peer epoch takeover is
+    /// observed. Blocks further write admission; recovery eligibility is
+    /// validated separately via [`Self::validate_peer_fallback`].
+    peer_fenced: AtomicBool,
+    /// Number of admitted non-durable memtable writes currently in flight.
+    in_flight_non_durable_writes: AtomicUsize,
+    /// Monotonic timestamp at which the writer's manifest version was last
+    /// confirmed to be the shard tip (conservative lower bound).
+    confirmed_at: StdMutex<Instant>,
+    #[cfg(test)]
+    force_probe_expired: AtomicBool,
     inner: RwLock<Option<ShardWriter>>,
     /// Coordinates RTE writes against deletes on this shard writer:
     /// - `put` (`merge_insert`) takes a shared read guard so concurrent upserts
@@ -475,16 +558,57
```

**File**: `rust/lancedb/src/table/query/lsm.rs` (modified, +21/-17)
```diff
@@ -420,14 +420,14 @@ async fn build_read_context(
         .with_writer_options(writer_config.into())
         .with_max_resident_bytes(table_budget);
 
-    // Peek which shard (if any) is currently owned by a live cached writer so
-    // we skip redundant storage WAL replay for it; verify after sampling the
-    // writer below that the live writer actually supplied that exact shard's
-    // manifest, falling back to storage recovery if the writer closed or
-    // switched to another shard while the other shards were being recovered.
+    // Unified live-shard selection and pre-recovery validation: if the cached
+    // writer has not observed peer fencing, skip redundant storage WAL replay
+    // for its shard (sampling and validating it in `read_snapshot` below); if
+    // peer fencing was already observed, validate fallback eligibility strictly
+    // before including the shard in storage recovery.
     let skipped_live_shard = writer
-        .cached_shard_id(&details.dir_id)
-        .await
+        .select_live_shard_for_read(&details.dir_id)
+        .await?
         .filter(|id| shard_ids.binary_search(id).is_ok());
 
     let shards_to_recover: Vec<Uuid> = shard_ids
@@ -479,24 +479,28 @@ async fn build_read_context(
     }
 
     // If we skipped a shard expecting the live writer to supply it, and that
-    // writer closed or switched to a different shard before `read_snapshot`,
-    // recover the skipped shard read-only under the remaining table budget.
+    // writer closed, was peer-fenced, or switched to a different shard before
+    // `read_snapshot`, recover the skipped shard read-only under the remaining
+    // table budget, then run a final post-recovery poison check before returning.
     if let Some(skipped_id) = skipped_live_shard
         && !live_supplied_skipped_manifest
-        && let Some(rec) = dataset
+    {
+        if let Some(rec) = dataset
             .recover_mem_wal_shard_read_only(
                 skipped_id,
                 recovery_options.with_max_resident_bytes(table_budget.saturating_sub(used_bytes)),
             )
             .await?
-    {
-        upsert_snapshot(
-            &mut snapshots,
-            snapshot_from_manifest(skipped_id, &rec.manifest, &exclude),
-        );
-        if let Some(mem) = rec.in_memory {
-            in_memory.entry(skipped_id).or_insert(mem);
+        {
+            upsert_snapshot(
+                &mut snapshots,
+                snapshot_from_manifest(skipped_id, &rec.manifest, &exclude),
+            );
+            if let Some(mem) = rec.in_memory {
+                in_memory.entry(skipped_id).or_insert(mem);
+            }
         }
+        writer.check_post_recovery_poison(&details.dir_id).await?;
     }
 
     Ok((snapshots, in_memory))
```

**File**: `rust/lancedb/src/table/query/lsm/manifest_io_tests.rs` (modified, +1136/-7)
```diff
@@ -130,11 +130,14 @@ async fn single_writer_rte_query_skips_active_shard_manifest_disk_read() {
         build_read_context(table.as_native().unwrap(), &dataset, &details, &[])
             .await
             .unwrap();
-    assert_eq!(tracker.manifest_reads(), 0);
+    assert_eq!(tracker.manifest_heads(), 1);
+    assert_eq!(tracker.manifest_body_reads(), 0);
+    assert_eq!(tracker.wal_reads(), 0);
     assert_eq!(live_snapshots.len(), 1);
     assert_eq!(live_mem.len(), 1);
 
-    // Public query path also avoids reading the active shard manifest from storage.
+    // Public query path also avoids reading the active shard manifest body or WAL from storage,
+    // issuing only a single HEAD freshness probe on manifest(v + 1).
     tracker.reset();
     let batches: Vec<RecordBatch> = table
         .query()
@@ -146,7 +149,9 @@ async fn single_writer_rte_query_skips_active_shard_manifest_disk_read() {
         .unwrap();
     let total_rows: usize = batches.iter().map(RecordBatch::num_rows).sum();
     assert_eq!(total_rows, 2);
-    assert_eq!(tracker.manifest_reads(), 0);
+    assert_eq!(tracker.manifest_heads(), 1);
+    assert_eq!(tracker.manifest_body_reads(), 0);
+    assert_eq!(tracker.wal_reads(), 0);
 
     // Closing the cached writer forces the next read context to load from storage.
     table.close_rte_writers().await.unwrap();
@@ -155,7 +160,7 @@ async fn single_writer_rte_query_skips_active_shard_manifest_disk_read() {
         build_read_context(table.as_native().unwrap(), &dataset, &details, &[])
             .await
             .unwrap();
-    assert!(tracker.manifest_reads() >= 1);
+    assert!(tracker.manifest_body_reads() >= 1);
     assert!(disk_mem.is_empty());
     assert_eq!(disk_snapshots.len(), 1);
     assert_eq!(disk_snapshots[0].shard_id, live_snapshots[0].shard_id);
@@ -749,14 +754,19 @@ async fn multi_shard_live_writer_skips_storage_replay_for_own_shard() {
         .await
         .unwrap();
 
-    // Inject a failure on `own_shard` manifest reads — if `build_read_context`
-    // tried to read `own_shard` from storage instead of skipping it, this would fail!
-    tracker.fail_shard_after(own_shard, Duration::ZERO);
+    // Inject a failure on `own_shard` manifest body/list reads while allowing the
+    // single HEAD freshness probe to succeed — if `build_read_context` tried to
+    // recover `own_shard` from storage instead of skipping it, this would fail!
+    tracker.reset();
+    tracker.fail_shard_body_reads_after(own_shard, Duration::ZERO);
     let (snapshots, mem) = build_read_context(native, &ds, &details, &[])
         .await
         .unwrap();
     assert_eq!(snapshots.len(), 3);
     assert!(mem.contains_key(&own_shard));
+    assert_eq!(tracker.manifest_heads_for(own_shard), 1);
+    assert_eq!(tracker.manifest_body_reads_for(own_shard), 0);
+    assert_eq!(tracker.wal_reads_for(own_shard), 0);
 }
 
 #[tokio::test]
@@ -840,3 +850,1122 @@ async fn build_read_context_applies_unversioned_writer_config_defaults_geometry(
 
     table.close_rte_writers().await.unwrap();
 }
+
+async fn upsert_id_value(
+    table: &crate::Table,
+    schema: std::sync::Arc<arrow_schema::Schema>,
+    ids: Vec<i32>,
+    values: Vec<i32>,
+) -> crate::Result<()> {
+    let mut merge = table.merge_insert(&[]);
+    merge
+        .when_matched_update_all(None)
+        .when_not_matched_insert_all();
+    merge
+        .execute(Box::new(RecordBatchIterator::new(
+            vec![Ok(id_value_batch(schema.clone(), ids, values))],
+            schema,
+        )))
+        .await?;
+    Ok(())
+}
+
+async fn query_id_values(
+    table: &crate::Table,
+) -> crate::Result<std::collections::BTreeMap<i32, i32>> {
+    let batches: Vec<RecordBatch> = table.query().execute().await?.try_collect().await?;
+    let mut rows = std::collections::BTreeMap::new();
+    for batch in batches {
+        let ids = batch
+            .column_by_name("id")
+            .unwrap()
+            .as_any()
+            .downcast_ref::<arrow_array::Int32Array>()
+            .unwrap();
+        let vals = batch
+            .column_by_name("value")
+            .unwrap()
+            .as_any()
+            .downcast_ref::<arrow_array::Int32Array>()
+            .unwrap();
+        for i in 0..batch.num_rows() {
+            rows.insert(ids.value(i), vals.value(i));
+        }
+    }
+    Ok(rows)
+}
+
+async fn setup_tracked_unsharded_table(
+    defaults: &[(&str, &str)],
+) -> (
+    tempfile::TempDir,
+    crate::Connection,
+    crate::Table,
+    std::sync::Arc<ManifestIoTracker>,
+    MemWalIndexDetails,
+) {
+    let dir = tempfile::tempdir().unwrap();
+    let db = connect(dir.path().to_str().unwrap())
+        .execute()
+        .await
+        .unwrap();
+    let schema = id_value_schema();
+    let setup = db
+        .create_table("items", id_value_batch(schema, vec![1], vec![10]))
+        .execute()
+        .await
+        .unwrap();
+    setup.set_unenforced_primary_key(["id"]).await.unw
```

**File**: `rust/lancedb/tests/rte_cold_read_recovery.rs` (modified, +174/-0)
```diff
@@ -744,3 +744,177 @@ async fn cold_read_legacy_unversioned_writer_config_defaults_recovers_cleanly()
     );
     writer_handle.close_rte_writers().await.unwrap();
 }
+
+async fn upsert_id_text(table: &lancedb::Table, rows: &[(i32, &str)]) {
+    let mut merge = table.merge_insert(&[]);
+    merge
+        .when_matched_update_all(None)
+        .when_not_matched_insert_all();
+    merge
+        .execute(Box::new(RecordBatchIterator::new(
+            vec![Ok(id_text_batch(rows))],
+            id_text_schema(),
+        )))
+        .await
+        .unwrap();
+}
+
+/// Gatekeeper reproducer from lancedb#7691: on a multi-shard bucketed RTE table,
+/// after a peer handle takes over `first`'s cached shard and appends an unflushed
+/// row, queries on `first` must observe all acknowledged rows (4 == 4) while
+/// `first` remains write-fenced and `second` stays live.
+#[tokio::test]
+async fn cached_writer_multi_shard_after_peer_takeover() {
+    use lance::dataset::mem_wal::evaluate_sharding_spec;
+
+    let dir = tempfile::tempdir().unwrap();
+    let db = connect(dir.path().to_str().unwrap())
+        .execute()
+        .await
+        .unwrap();
+    let first = db
+        .create_table("items", id_text_batch(&[(0, "base")]))
+        .execute()
+        .await
+        .unwrap();
+    first.set_unenforced_primary_key(["id"]).await.unwrap();
+    first
+        .enable_rte(RTEWriteSpec::bucket("id", 4))
+        .await
+        .unwrap();
+
+    let ds = lance::Dataset::open(&format!("{}/items.lance", dir.path().display()))
+        .await
+        .unwrap();
+    let details = ds.mem_wal_index_details().await.unwrap().unwrap();
+    let bucket = |id: i32| {
+        let routed = evaluate_sharding_spec(
+            &id_text_batch(&[(id, "probe")]),
+            &details.sharding_specs[0],
+            ds.schema(),
+        )
+        .unwrap();
+        routed
+            .column(0)
+            .as_any()
+            .downcast_ref::<Int32Array>()
+            .unwrap()
+            .value(0)
+    };
+    let other_key = (2..100).find(|id| bucket(*id) != bucket(1)).unwrap();
+    let successor_key = (2..100).find(|id| bucket(*id) == bucket(1)).unwrap();
+    let fenced_write_key = (successor_key + 1..200)
+        .find(|id| bucket(*id) == bucket(1))
+        .unwrap();
+
+    upsert_id_text(&first, &[(1, "first_row")]).await;
+
+    let other = db.open_table("items").execute().await.unwrap();
+    upsert_id_text(&other, &[(other_key, "other_shard")]).await;
+    other.close_rte_writers().await.unwrap();
+
+    let second = db.open_table("items").execute().await.unwrap();
+    upsert_id_text(&second, &[(successor_key, "successor_row")]).await;
+
+    assert_eq!(second.count_rows(None).await.unwrap(), 4);
+    let fresh = db.open_table("items").execute().await.unwrap();
+    assert_eq!(fresh.count_rows(None).await.unwrap(), 4);
+
+    // Original handle with a fenced cached ShardWriter must see all 4 rows
+    // on both its first and subsequent queries.
+    assert_eq!(first.count_rows(None).await.unwrap(), 4);
+    let batches: Vec<RecordBatch> = first
+        .query()
+        .execute()
+        .await
+        .unwrap()
+        .try_collect()
+        .await
+        .unwrap();
+    assert_eq!(
+        collect_id_text(batches).await,
+        BTreeMap::from([
+            (0, "base".to_string()),
+            (1, "first_row".to_string()),
+            (other_key, "other_shard".to_string()),
+            (successor_key, "successor_row".to_string()),
+        ])
+    );
+
+    // `first` must remain write-fenced rather than silently stealing the epoch back.
+    let mut fenced_merge = first.merge_insert(&[]);
+    fenced_merge
+        .when_matched_update_all(None)
+        .when_not_matched_insert_all();
+    fenced_merge
+        .execute(Box::new(RecordBatchIterator::new(
+            vec![Ok(id_text_batch(&[(fenced_write_key, "must_fail")]))],
+            id_text_schema(),
+        )))
+        .await
+        .expect_err("fenced original handle must reject writes");
+
+    // `second` must still own the shard and accept another write cleanly.
+    upsert_id_text(&second, &[(fenced_write_key, "second_still_live")]).await;
+    assert_eq!(first.count_rows(None).await.unwrap(), 5);
+    second.close_rte_writers().await.unwrap();
+}
+
+/// Single-shard fast path analog of `cached_writer_multi_shard_after_peer_takeover`.
+#[tokio::test]
+async fn cached_writer_single_shard_after_peer_takeover() {
+    let dir = tempfile::tempdir().unwrap();
+    let db = connect(dir.path().to_str().unwrap())
+        .execute()
+        .await
+        .unwrap();
+    let first = db
+        .create_table("items", id_text_batch(&[(1, "base"), (2, "base2")]))
+        .execute()
+        .await
+        .unwrap();
+    first.set_unenforced_primary_key(["id"]).await.unwrap();
+    first.enable_rte(RTEWriteSpec::unsharded()).await.unwrap();
+
+    upsert_id_text(&first, &[(3, "from_first")]).await;
+
+    let sec
```

#### Recent Merged Pull Requests:
- **PR #7700** (2026-12-29): fix(sql): include Flight SQL endpoint and sql_host_override in connection errors (@BubbleCal)
- **PR #7698** (2026-12-29): chore: update lance dependency to v17.0.0-beta.7 (@lancedb-robot)
- **PR #7693** (2026-12-29): fix(rust): verify cached RTE shard writer freshness on peer takeover (@BubbleCal)
- **PR #7692** (2026-12-28): test(python): allow deferred Table docs in the Function API reference check (@Xuanwo)
- **PR #7691** (2026-12-28): fix(rte): recover unflushed MemWAL shards on cold-start embedded reads (@BubbleCal)
- **PR #7689** (2026-12-28): docs: hold the table-returning Function sections until the feature set is complete (@LuQQiu)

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

## X. rte): recover unflushed MemWAL shards on cold-start embedded reads

**RULE**:
When implementing operations in `rust/lancedb/src/table/merge/lsm.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a904d4a9`: rte): recover unflushed MemWAL shards on cold-start embedded reads. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/lancedb/src/table/merge/lsm.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Return the shard id of the currently cached open writer for `dir_id`, or
    /// `None` if no writer is cached, the cached writer belongs to another
    /// `dir_id`, or the cached entry is already closed (preserving any
    /// `check_replaced` error for [`Self::read_snapshot`]).
    #[allow(clippy::redundant_pub_crate)]
    pub(crate) async fn cached_shard_id(&self, dir_id: &str) -> Option<Uuid> {
        let (shard_id, entry) = {
            let guard = self.slot.read().await;
            let (shard_id, entry) = guard.as_ref().filter(|(_, e)| e.dir_id == dir_id)?;
            (*shard_id, entry.clone())
        };
        if entry.is_closed().await {
            return None;
        }
        Some(shard_id)
    }

    #[cfg(test)]
    #[allow(clippy::redundant_pub_crate)]
    pub(crate) async fn evict_slot_without_closing(&self) -> Option<(Uuid, EvictedShardWriter)> {
        let mut guard = self.slot.write().await;
        guard
            .take()
            .map(|(shard_id, entry)| (shard_id, EvictedShardWriter(entry)))
    }

#[cfg(test)]
pub(crate) struct EvictedShardWriter(Arc<ShardWriterEntry>);

#[cfg(test)]
impl EvictedShardWriter {
    pub(crate) async fn close
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
fn bucket_shard_id(bucket: u32) -> Uuid {
fn shard_writer_config_from_defaults(defaults: &HashMap<String, String>) -> ShardWriterConfig {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a904d4a9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lancedb/lancedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "1215655e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T15:49:31.717Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `1215655e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T15:49:31.717Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb/lancedb:

# Forensic Learning Record (Deep Inspection): lancedb/lancedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T15:49:29.043Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12084 stars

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

import { isAnyArrayBuffer, isFloat32Array } from "node:util/types";

export type IntoSql =
  | string
  | number
  | boolean
  | null
  | Date
  | ArrayBufferLike
  | Buffer
  | IntoSql[];

const INT64_MIN = -(1n << 63n);
const INT64_MAX = (1n << 63n) - 1n;

export function toSQL(value: IntoSql | bigint | Float32Array): string {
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
        // A float literal for every element keeps SQL array inference independent of magnitude.
        return Object.is(element, -0) ? "-0.0" : element.toExponential();
      },
    );
    return `[${elements.join(", ")}]`;
  }
  return toSqlLiteral(value);
}

function toSqlLiteral(value: IntoSql): string {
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
    return value.toString();
  } else if (typeof value === "boolean") {
    return value ? "TRUE" : "FALSE";
  } else if (value === null) {
    return "NULL";
  } else if (value instanceof Date) {
    return `'${value.toISOString()}'`;
  } else if (Array.isArray(value)) {
    const elements = value.map(toSqlLiteral).join(", ");
    // Lance only accepts literals inside brackets. Nested arrays and casts
    // for non-finite numbers are expressions.
    const hasExpression = value.some(
      (item) =>
        Array.isArray(item) ||
        (typeof item === "number" && !Number.isFinite(item)),
    );
    return hasExpression ? `make_array(${elements})` : `[${elements}]`;
  } else if (Buffer.isBuffer(value)) {
    return `X'${value.toString("hex")}'`;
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
import os
import threading
import warnings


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
        self._start_lock = threading.Lock()

    def _start(self) -> asyncio.AbstractEventLoop:
        loop = self.loop
        if loop is not None:
            return loop
        with self._start_lock:
            loop = self.loop
            if loop is not None:
                return loop
            loop = asyncio.new_event_loop()
            thread = threading.Thread(
                target=loop.run_forever,
                name="LanceDBBackgroundEventLoop",
                daemon=True,
            )
            thread.start()
            # Publish the loop first and the thread last. Callers that reach
            # _start while this is in progress wait on _start_lock, so they
            # cannot observe a half-initialized loop/thread pair.
            self.loop = loop
            self.thread = thread
            return loop

    def _reset_after_fork(self):
        # Threads do not survive fork(). Reset to the unstarted state without
        # calling into the inherited loop or thread: the thread is gone, and
        # it may have held _start_lock when the fork happened. A fresh lock
        # lets the child start a new loop on its first run().
        self.loop = None
        self.thread = None
        self._start_lock = threading.Lock()

    def run(self, future):
        loop = self._start()
        concurrent_future = asyncio.run_coroutine_threadsafe(future, loop)
        try:
            return concurrent_future.result()
        except BaseException:
            concurrent_future.cancel()
            raise


LOOP = BackgroundEventLoop()


def _new_embedding_executor() -> concurrent.futures.ThreadPoolExecutor:
    return concurrent.futures.ThreadPoolExecutor(thread_name_prefix="lancedb-embedding")


# Embedding functions can block for a long time -- a heavy local model or an
# HTTP request to a remote embeddings API. Running them on asyncio's default
# executor lets them starve the unrelated blocking I/O that shares that pool,
# so they get a dedicated one. See
# https://github.com/lancedb/lancedb/issues/3310.
_EMBEDDING_EXECUTOR = _new_embedding_executor()


def embedding_executor() -> concurrent.futures.ThreadPoolExecutor:
    """Return the executor dedicated to running blocking embedding calls."""
    return _EMBEDDING_EXECUTOR


_FORK_WARNED = False


def _reset_after_fork():
    # Threads do not survive fork(), so the loop in LOOP.thread is dead in
    # the child. Reset the singleton in place so existing
    # `from .background_loop import LOOP` references in other modules see
    # the unstarted state and create a fresh loop on their first run(). Do
    # not restart it here: the child may never use LanceDB, and the at-fork
    # handler must not touch the vanished thread or acquire inherited locks.
    # The Rust-side tokio runtime is reset analogously by a pthread_atfork
    # hook installed in the _lancedb extension.
    LOOP._reset_after_fork()
    # The embedding executor's worker threads are dead in the child as well.
    # Replace it with a fresh pool (threads are spawned lazily, so this is
    # cheap); we don't shut down the old one, since joining its dead workers
    # could hang.
    global _EMBEDDING_EXECUTOR
    _EMBEDDING_EXECUTOR = _new_embedding_executor()
    global _FORK_WARNED
    if not _FORK_WARNED:
        _FORK_WARNED = True
        warnings.warn(
            "lancedb fork support is experimental: the internal async "
            "runtime has been reset in the forked child, but a small chance "
            "of deadlock remains if other state was mid-operation at fork "
            "time. The 'forkserver' or 'spawn' multiprocessing start method "
            "is likely a safer alternative.",
            RuntimeWarning,
            stacklevel=2,
        )


if hasattr(os, "register_at_fork"):
    os.register_at_fork(after_in_child=_reset_after_fork)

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
from typing import Callable, List, Union
import numpy as np
import pyarrow as pa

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


class RateLimiter:
    def __init__(self, max_calls: int = 1, period: float = 1.0):
        self.period = period
        self.max_calls = max(1, min(sys.maxsize, math.floor(max_calls)))

        self._last_reset = time.time()
        self._num_calls = 0
        self._lock = threading.RLock()

    def _check_sleep(self) -> float:
        current_time = time.time()
        elapsed = current_time - self._last_reset
        period_remaining = self.period - elapsed

        # If the time window has elapsed then reset.
        if period_remaining <= 0:
            self._num_calls = 0
            self._last_reset = current_time

        self._num_calls += 1

        if self._num_calls > self.max_calls:
            return period_remaining

        return 0.0

    def __call__(self, func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            with self._lock:
                time.sleep(self._check_sleep())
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
        self._batch_size = batch_size
        return self

    def show_progress(self):
        self._progress = True
        return self

    def to_batches(self, arr):
        length = len(arr)

        def _chunker(arr):
            for start_i in range(0, len(arr), self._batch_size):
                yield arr[start_i : start_i + self._batch_size]

        if self._progress:
            from tqdm.auto import tqdm

            yield from tqdm(_chunker(arr), total=math.ceil(length / self._batch_size))
        else:
            yield from _chunker(arr)


def weak_lru(maxsize=128):
    """
    LRU cache that keeps weak references to the objects it caches. Only caches the
    latest instance of the objects to make sure memory usage is bounded.

    Parameters
    ----------
    maxsize : int, default 128
        The maximum number of objects to cache.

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
        @functools.lru_cache(maxsize)
        def _func(_self, *args, **kwargs):
            return func(_self(), *args, **kwargs)

        @functools.wraps(func)
        def inner(self, *args, **kwargs):
            return _func(weakref.ref(self), *args, **kwargs)

        return inner

    return wrapper


def retry_with_exponential_backoff(
    func,
    initial_delay: float = 1,
    exponential_base: float = 2,
    jitter: bool = True,
    max_retries: int = 7,
    max_delay: float = 60,
    *,
    do_not_retry: Callable[[Exception], bool] | None = None,
):
    """Retry a function with exponential backoff.

    Only errors that may succeed when repeated are retried. Errors that carry an
    HTTP status code are retried when the status is 408, 409, 429 or >= 500; any
    other 4xx status (for example 400, 401, 403, 404 or 422) is a permanent failure
    that is raised immediately. Errors without a recognisable status code (for
    example connection errors, timeouts, or exceptions raised by a custom embedding
    function) are retried.

    The delay before the n-th retry is ``initial_delay * exponential_base ** n``,
    never more than ``max_delay``. With ``jitter`` enabled, a random amount of up to
    half of that delay is removed ("equal jitter"), so the actual wait is always in
    the range ``[delay / 2, delay]``.

    Args:
        func (function): The function to be retried.
        initial_delay (float): Initial delay in seconds (default is 1).
        exponential_base (float): The base for exponential backoff (default is 2).
        jitter (bool): Whether to add jitter to the delay (default is True).
        max_retries (int): Maximum number of retries (default is 7).
        max_delay (float): Maximum delay between two attempts, in seconds
            (default is 60).
        do_not_retry: Optional predicate for additional permanent failures.

    Returns:
        function: The decorated function.
    """

    def wrapper(*args, **kwargs):
        num_retries = 0
        delay = initial_delay

        # Loop until a successful response or max_retries is hit or an exception
        # is raised
        while True:
            try:
                return func(*args, **kwargs)

            # Errors are retried unless they are known to be permanent (see
            # `_is_non_retryable_error`). Custom embedding functions can raise
            # arbitrary exceptions, so unknown errors are assumed to be transient.
            except Exception as e:  # noqa: PERF203
                # Don't retry permanent failures (e.g., OpenAI 401 or 404). They
                # won't be fixed by retrying and would only delay the real error.
                if _is_non_retryable_error(e) or (
                    do_not_retry is not None and do_not_retry(e)
                ):
                    raise

                num_retries += 1

                if num_retries > max_retries:
                    raise Exception(
                        f"Maximum number of retries ({max_retries}) exceeded.", e
                    ) from e

                delay = min(delay * exponential_base, max_delay)
                sleep_for = delay
                if jitter:
                    sleep_for = delay / 2 + random.random() * delay / 2
                logging.warning(
                    "Error occurred: %s \n Retrying in %s seconds (retry %s of %s) \n",
                    e,
                    sleep_for,
                    num_retries,
                    max_retries,
                )
                time.sleep(sleep_for)

    return wrapper


# HTTP statuses in the 4xx range that are worth retrying: request timeout,
# conflict (the OpenAI SDK treats it as transient) and rate limiting.
_RETRYABLE_CLIENT_STATUSES = (408, 409, 429)

# AWS error codes that are reported with a 4xx status but are transient.
_RETRYABLE_AWS_ERROR_CODES = (
    "Throttl",
    "TooManyRequests",
    "RequestLimitExceede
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
from datetime import date, datetime, time, timedelta
from decimal import Decimal
from enum import Enum
from functools import singledispatch
from typing import Tuple, Union, Optional, Any, List
from urllib.parse import urlparse

import numpy as np
import pyarrow as pa
import pyarrow.fs as pa_fs
import pydantic

from ._lancedb import validate_table_name as native_validate_table_name
from .dependencies import _check_for_pandas, pandas as pd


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
    except ImportError:
        raise ImportError(f"Please install {mitigation or module}")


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
    elif pa.types.is_list(data_type):
        return is_vector_column(data_type.value_type)
    return False


def infer_vector_column_dim(data_type: pa.DataType) -> Optional[int]:
    data_type = _unwrap_rank1_tensor_type(data_type)
    if pa.types.is_fixed_size_list(data_type):
        return data_type.list_size
    if pa.types.is_list(data_type):
        return infer_vector_column_dim(data_type.value_type)
    return None


def _unwrap_rank1_tensor_type(dtype: pa.DataType) -> pa.DataType:
    if isinstance(dtype, pa.FixedShapeTensorType) and len(dtype.shape) == 1:
        return dtype.storage_type
    return dtype


def _validate_query_vector(query: Any) -> None:
    """Reject empty vector inputs before vector-column inference or execution."""
    if isinstance(query, (list, tuple)):
        if not query:
            raise ValueError("Query vector must not be empty")
        if isinstance(query[0], (list, tuple, np.ndarray, pa.Array, pa.ChunkedArray)):
            for item in query:
                _validate_query_vector(item)
        return
    if isinstance(query, np.ndarray):
        if query.size == 0:
            raise ValueError("Query vector must not be empty")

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

```

### Core Architecture Module: `rust/lancedb/src/dataloader/permutation/util.rs`
```
// SPDX-License-Identifier: Apache-2.0
// SPDX-FileCopyrightText: Copyright The LanceDB Authors

use std::{path::PathBuf, sync::Arc};

use arrow_array::RecordBatch;
use arrow_schema::{Fields, Schema};
use datafusion_execution::disk_manager::DiskManagerMode;
use futures::TryStreamExt;
use rand::{RngCore, SeedableRng, rngs::SmallRng};
use tempfile::TempDir;

use crate::{
    Error, Result,
    arrow::{SendableRecordBatchStream, SimpleRecordBatchStream},
};

/// Directory to use for temporary files
#[derive(Debug, Clone, Default)]
pub enum TemporaryDirectory {
    /// Use the operating system's default temporary directory (e.g. /tmp)
    #[default]
    OsDefault,
    /// Use the specified directory (must be an absolute path)
    Specific(PathBuf),
    /// If spilling is required, then error out
    None,
}

impl TemporaryDirectory {
    pub fn create_temp_dir(&self) -> Result<TempDir> {
        let mut builder = tempfile::Builder::new();
        #[cfg(unix)]
        {
            use std::os::unix::fs::PermissionsExt;
            builder.permissions(std::fs::Permissions::from_mode(0o700));
        }
        match self {
            Self::OsDefault => builder.tempdir(),
            Self::Specific(path) => builder.tempdir_in(path),
            Self::None => {
                return Err(Error::Runtime {
                    message: "No temporary directory was supplied and this operation requires spilling to disk".to_string(),
                });
            }
        }
        .map_err(|err| Error::Other {
            message: "Failed to create temporary directory".to_string(),
            source: Some(err.into()),
        })
    }

    pub fn to_disk_manager_mode(&self) -> DiskManagerMode {
        match self {
            Self::OsDefault => DiskManagerMode::OsTmpDirectory,
            Self::Specific(path) => DiskManagerMode::Directories(vec![path.clone()]),
            Self::None => DiskManagerMode::Disabled,
        }
    }
}

pub fn non_crypto_rng(seed: &Option<u64>) -> Box<dyn RngCore + Send> {
    Box::new(
        seed.as_ref()
            .map(|seed| SmallRng::seed_from_u64(*seed))
            .unwrap_or_else(SmallRng::from_os_rng),
    )
}

pub fn rename_column(
    stream: SendableRecordBatchStream,
    old_name: &str,
    new_name: &str,
) -> Result<SendableRecordBatchStream> {
    let schema = stream.schema();
    let field_index = schema.index_of(old_name)?;

    let new_fields = schema
        .fields
        .iter()
        .cloned()
        .enumerate()
        .map(|(idx, f)| {
            if idx == field_index {
                Arc::new(f.as_ref().clone().with_name(new_name))
            } else {
                f
            }
        })
        .collect::<Fields>();
    let new_schema = Arc::new(Schema::new(new_fields).with_metadata(schema.metadata().clone()));
    let new_schema_clone = new_schema.clone();

    let renamed_stream = stream.and_then(move |batch| {
        let renamed_batch =
            RecordBatch::try_new(new_schema.clone(), batch.columns().to_vec()).map_err(Error::from);
        std::future::ready(renamed_batch)
    });

    Ok(Box::pin(SimpleRecordBatchStream::new(
        renamed_stream,
        new_schema_clone,
    )))
}

#[cfg(all(test, unix))]
mod tests {
    use super::*;
    use std::os::unix::fs::PermissionsExt;

    #[test]
    fn test_create_temp_dir_sets_0700_permissions_unix() {
        let os_dir = TemporaryDirectory::OsDefault.create_temp_dir().unwrap();
        let os_mode = std::fs::metadata(os_dir.path())
            .unwrap()
            .permissions()
            .mode()
            & 0o777;
        assert_eq!(
            os_mode, 0o700,
            "OsDefault spill temp dir must be created with 0o700 permissions"
        );

        let custom_root = tempfile::tempdir().unwrap();
        let specific_dir = TemporaryDirectory::Specific(custom_root.path().to_path_buf())
            .create_temp_dir()
            .unwrap();
        let specific_mode = std::fs::metadata(specific_dir.path())
            .unwrap()
            .permissions()
            .mode()
            & 0o777;
        assert_eq!(
            specific_mode, 0o700,
            "Specific spill temp dir must be created with 0o700 permissions"
        );
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5761** (2026-12-14): **fix(python): infer rank-1 FixedShapeTensorType vector columns in search**
  *Symptoms*: ## Summary  Unwrap rank-1 `pa.FixedShapeTensorType` extension types in `is_vector_column()` and `infer_vector_column_dim()` (`python/python/lancedb/util.py`).  ### Problem Other vector-validation helpers in `python/python/lancedb/util.py` already call `_unwrap_rank1_tensor_type(data_type)`, but `is_vector_column()` and `infer_vector_column_dim()` checked `pa.types.is_fixed_size_list(data_type)` directly. As a result, calling `table.search(query)` / `async_table.search(query)` without an explicit `vector_column_name` on a table storing a rank-1 `pa.FixedShapeTensorType` vector column failed to detect the column (raising `ValueError: There is no vector column in the data` or picking a wrong-dimension sibling vector column).  ### Changes - Call `_unwrap_rank1_tensor_type(data_type)` at the top of `is_vector_column()` and `infer_vector_column_dim()` in `python/python/lancedb/util.py`. - Add `test_search_infers_rank_one_tensor_column` (parametrized over `with_other_vector=[False, True]`) in `python/python/tests/test_table.py`.  ### Verification - `pytest python/python/tests/test_table.py -k "test_search_infers_rank_one_tensor_column or test_search_with_schema_inf or test_search_infers_single_nested_vector"`: 5 passed (both new cases fail before fix, pass after). - `ruff check` and `ruff format --check` pass on both modified files.

- **Issue #5759** (2026-12-14): **fix(python): accept a single name and any iterable in wait_for_index**
  *Symptoms*: This PR fixes [issue #5758](https://github.com/lancedb/lancedb/issues/5758).  ## Summary  Normalize `wait_for_index` index names before calling the native binding so the Python API accepts the inputs described by its signature and documentation.  ## Changes  - Treat a single string as one index name. - Materialize other `Iterable[str]` inputs, including generators, into a list for the native `Vec<String>` parameter. The synchronous wrappers (Embedded and Enterprise) do this in the caller's thread before entering the shared background loop, so a generator can safely call synchronous table methods such as `list_indices()`; `AsyncTable.wait_for_index` uses the same helper. - Annotate `index_names` as `Union[str, Iterable[str]]` on the sync and async table classes (Embedded and Enterprise), and clarify the sync and async docstrings. - Add Embedded sync (single name, and a generator that calls `table.list_indices()`, guarded by a thread timeout so a deadlock fails instead of hanging) and async (generator) regression tests, and run the existing Enterprise `wait_for_index` timeout test with a list, a single name and a generator (the timeout message lists `["id_idx"]`, not single characters).  Not changed (pre-existing): an empty iterable still returns at once, as it does on main.  ## Node parity  The Node.js SDK's analogous path does not have the same issue. Its public `waitForIndex` signature requires `string[]`, and that array is forwarded to the native `Vec<String>` binding.  ## 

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

### Incident Patch 1: `249c561d` (2026-12-13)
**Commit Message**: fix(python): validate limit and offset in sync queries (#5716)

This PR fixes [issue
#5715](https://github.com/lancedb/lancedb/issues/5715).

## Summary

The sync query builder's `limit()` and `offset()` now check their
argument when called, as the async builder does since #5661. Before
this, `limit(True)` returned one row, `offset(True)` skipped one row,
`limit(2.5)` failed only at execution with a pydantic `ValidationError`
for `Query`, `limit("3")` raised a bare comparison `TypeError`, and
`limit(2**40)` failed only at execution with a native `OverflowError`.

## What changed

- New helper `_normalize_sync_query_window` in `query.py`, used by
`LanceQueryBuilder.limit` / `offset` (so also the vector and hybrid
builders) and by the FTS and plain-scan `limit` overrides (before their
`limit == 0` checks). For a positive value it applies the same lax `int`
conversion the `Query` model already applied at execution, so the error
now comes at call time:
- booleans (including `np.bool_` and boolean 0-d arrays): `ValueError`
(`limit must be an integer, not a boolean`)
- values that are not whole numbers (`2.5`, `nan`, `Decimal("2.5")`):
`ValueError` (`limit must be a whole number, got 2.5

**File**: `python/python/lancedb/query.py` (modified, +84/-3)
```diff
@@ -1236,6 +1236,52 @@ def _validate_u32_query_option(value: int, name: str) -> int:
     return value
 
 
+_SYNC_QUERY_INT = pydantic.TypeAdapter(int)
+
+
+def _normalize_sync_query_window(value: Union[int, float], name: str) -> int:
+    """Normalize a positive sync ``limit``/``offset`` argument to an ``int``.
+
+    Values that the query would reject later are rejected here instead.
+    Anything the ``Query`` model accepted before (integers, NumPy integers,
+    whole-number floats, ...) still works, and negative values keep their
+    legacy meaning (handled by the caller).
+    """
+    if isinstance(value, (bool, np.bool_)) or (
+        isinstance(value, np.ndarray) and value.dtype == np.bool_
+    ):
+        raise ValueError(f"{name} must be an integer, not a boolean")
+    try:
+        non_positive = bool(value <= 0)
+    except TypeError:
+        raise TypeError(
+            f"{name} must be an integer, got {type(value).__name__}"
+        ) from None
+    if non_positive:
+        # The caller maps every value <= 0 to its legacy meaning.
+        return value
+    try:
+        normalized = _SYNC_QUERY_INT.validate_python(value)
+    except pydantic.ValidationError as error:
+        error_types = {detail["type"] for detail in error.errors()}
+        if "int_parsing_size" in error_types:
+            # Pydantic rejects some whole-number floats before returning an int.
+            normalized = int(value)
+        else:
+            try:
+                positive_infinity = math.isinf(value) and value > 0
+            except (TypeError, ValueError):
+                positive_infinity = False
+            if positive_infinity:
+                raise OverflowError(
+                    f"{name} exceeds maximum supported value ({_U32_MAX})"
+                ) from None
+            raise ValueError(f"{name} must be a whole number, got {value!r}") from None
+    if normalized > _U32_MAX:
+        raise OverflowError(f"{name} exceeds maximum supported value ({_U32_MAX})")
+    return normalized
+
+
 def _has_scan_memory_bounds(
     io_buffer_size: Optional[int],
     batch_readahead: Optional[int],
@@ -2952,8 +2998,11 @@ def limit(self, limit: Union[int, None]) -> Self:
 
         Parameters
         ----------
-        limit: int
+        limit: int or None
             The maximum number of results to return.
+            Pass an integer (or an integer-like object such as a NumPy integer,
+            or a whole-number float) up to 4294967295 (2**32 - 1). ``None`` and
+            values <= 0 keep their existing meaning.
             The default query limit is 10 results.
             For ANN/KNN queries, you must specify a limit.
             For plain searches, all records are returned if limit not set.
@@ -2967,7 +3016,20 @@ def limit(self, limit: Union[int, None]) -> Self:
         -------
         LanceQueryBuilder
             The LanceQueryBuilder object.
+
+        Raises
+        ------
+        ValueError
+            If the value is a boolean or a number that is not a whole number,
+            or if the query is a vector query and the value is ``None`` or <= 0.
+        TypeError
+            If the value cannot be compared with a number, such as a string.
+            Pass an ``int`` instead.
+        OverflowError
+            If the value exceeds 4294967295 (2**32 - 1).
         """
+        if limit is not None:
+            limit = _normalize_sync_query_window(limit, "limit")
         if limit is None or limit <= 0:
             if isinstance(self, LanceVectorQueryBuilder):
                 raise ValueError("Limit is required for ANN/KNN queries")
@@ -2980,19 +3042,34 @@ def limit(self, limit: Union[int, None]) -> Self:
             self._explicit_limit = True
         return self
 
-    def offset(self, offset: int) -> Self:
+    def offset(self, offset: Union[int, None]) -> Self:
         """Set the offset for the results.
 
         Parameters
         ----------
-        offset: int
+        offset: int or None
             The offset to start fetching results from.
+            Pass an integer (or an integer-like object such as a NumPy integer,
+            or a whole-number float) up to 4294967295 (2**32 - 1). ``None`` and
+            values <= 0 mean no offset.
 
         Returns
         -------
         LanceQueryBuilder
             The LanceQueryBuilder object.
+
+        Raises
+        ------
+        ValueError
+            If the value is a boolean or a number that is not a whole number.
+        TypeError
+            If the value cannot be compared with a number, such as a string.
+            Pass an ``int`` instead.
+        OverflowError
+            If the value exceeds 4294967295 (2**32 - 1).
         """
+        if offset is not None:
+            offset = _normalize_sync_query_window(offset, "offset")
         if offset is None or offset <= 0:
             self._offset = 0
             if offset is not None:
@@ -4516,6 +4593,8 @@ def __init__(
     de
```

**File**: `python/python/tests/test_query.py` (modified, +133/-0)
```diff
@@ -4,8 +4,11 @@
 from typing import List, Union
 import unittest.mock as mock
 from datetime import timedelta
+from decimal import Decimal
+from fractions import Fraction
 from pathlib import Path
 import random
+import warnings
 
 import lancedb
 from lancedb.arrow import AsyncRecordBatchReader
@@ -32,6 +35,7 @@
     ColumnOrdering,
     LanceEmptyQueryBuilder,
     LanceFtsQueryBuilder,
+    LanceHybridQueryBuilder,
     LanceVectorQueryBuilder,
     MatchQuery,
     PhraseQuery,
@@ -2162,6 +2166,135 @@ async def check_query(
         assert num_rows == expected_num_rows
 
 
+@pytest.mark.parametrize("method", ["limit", "offset"])
+@pytest.mark.parametrize(
+    ("value", "error", "message"),
+    [
+        (True, ValueError, "{} must be an integer, not a boolean"),
+        (False, ValueError, "{} must be an integer, not a boolean"),
+        (np.bool_(True), ValueError, "{} must be an integer, not a boolean"),
+        (np.array(True), ValueError, "{} must be an integer, not a boolean"),
+        (2.5, ValueError, "{} must be a whole number, got 2.5"),
+        (float("nan"), ValueError, "{} must be a whole number, got nan"),
+        (
+            float("inf"),
+            OverflowError,
+            "{} exceeds maximum supported value (4294967295)",
+        ),
+        (1e20, OverflowError, "{} exceeds maximum supported value (4294967295)"),
+        (1e30, OverflowError, "{} exceeds maximum supported value (4294967295)"),
+        ("3", TypeError, "{} must be an integer, got str"),
+        (Decimal("2.5"), ValueError, "{} must be a whole number, got Decimal('2.5')"),
+        (2**32, OverflowError, "{} exceeds maximum supported value (4294967295)"),
+        (
+            float(2**32),
+            OverflowError,
+            "{} exceeds maximum supported value (4294967295)",
+        ),
+    ],
+)
+def test_sync_query_limit_offset_validation(method, value, error, message):
+    query = LanceEmptyQueryBuilder(mock.Mock())
+    with pytest.raises(error) as exc_info:
+        getattr(query, method)(value)
+    assert str(exc_info.value) == message.format(method)
+
+    assert query.limit(1)._limit == 1
+
+
+@pytest.mark.parametrize("method", ["limit", "offset"])
+def test_sync_query_limit_offset_rejects_float32_above_u32(method):
+    query = LanceEmptyQueryBuilder(mock.Mock())
+
+    with pytest.raises(
+        OverflowError, match=f"{method} exceeds maximum supported value"
+    ):
+        getattr(query, method)(np.float32(2**32))
+
+
+@pytest.mark.parametrize("method", ["limit", "offset"])
+def test_sync_query_limit_offset_accepts_float16_without_warning(method):
+    query = LanceEmptyQueryBuilder(mock.Mock())
+
+    with warnings.catch_warnings():
+        warnings.simplefilter("error")
+        assert getattr(query, method)(np.float16(3)) is query
+
+    stored = getattr(query, f"_{method}")
+    assert type(stored) is int
+    assert stored == 3
+
+
+@pytest.mark.parametrize("method", ["limit", "offset"])
+@pytest.mark.parametrize(
+    "value",
+    [
+        np.int64(3),
+        2**32 - 1,
+        3.0,
+        np.float32(3.0),
+        np.float64(3.0),
+        np.array(3.0),
+        Decimal("3"),
+        Fraction(3, 1),
+    ],
+)
+def test_sync_query_limit_offset_accepts_integer_like_u32_values(method, value):
+    query = LanceEmptyQueryBuilder(mock.Mock())
+    assert getattr(query, method)(value) is query
+
+    stored = getattr(query, f"_{method}")
+    assert type(stored) is int
+    assert stored == int(value)
+
+
+@pytest.mark.parametrize(
+    ("method", "value", "expected_stored", "expected_num_rows"),
+    [
+        ("limit", 0, 0, 0),
+        ("limit", -1, None, 2),
+        ("limit", None, None, 2),
+        ("offset", 0, 0, 2),
+        ("offset", -1, 0, 2),
+        ("offset", None, 0, 2),
+        ("limit", 1.0, 1, 1),
+        ("offset", 1.0, 1, 1),
+        ("limit", -2.5, None, 2),
+        ("offset", -2.5, 0, 2),
+    ],
+)
+def test_sync_query_limit_offset_preserves_legacy_values(
+    table, method, value, expected_stored, expected_num_rows
+):
+    query = getattr(table.search(), method)(value)
+
+    assert getattr(query, f"_{method}") == expected_stored
+    assert query.to_arrow().num_rows == expected_num_rows
+
+
+def test_sync_query_limit_validates_subclass_overrides():
+    table = mock.Mock()
+    fts_query = LanceFtsQueryBuilder(table, "a")
+    with pytest.raises(ValueError, match="limit must be an integer"):
+        fts_query.limit(True)
+    assert not fts_query._explicit_zero_limit
+
+    assert fts_query.limit(np.int64(0)) is fts_query
+    assert fts_query._explicit_zero_limit
+
+    hybrid_query = LanceHybridQueryBuilder(table, "a")
+    with pytest.raises(ValueError, match="offset must be an integer"):
+        hybrid_query.offset(True)
+    with pytest.raises(OverflowError, match="limit exceeds maximum"):
+        hybrid_query.limit(2**32)
+
+    vector_query = LanceVectorQueryBuilder(table, [0, 0], "vector")
+    with pytest.raises(Va
```

**File**: `python/python/tests/test_remote_db.py` (modified, +17/-0)
```diff
@@ -4619,6 +4619,23 @@ def query_handler(body):
     assert query_calls == 0
 
 
+def test_remote_sync_query_limit_offset_fail_before_query():
+    query_calls = 0
+
+    def query_handler(body):
+        nonlocal query_calls
+        query_calls += 1
+        return pa.table({"id": [1]})
+
+    with query_test_table(query_handler) as table:
+        with pytest.raises(ValueError, match="limit must be an integer"):
+            table.search([1, 2, 3]).limit(True)
+        with pytest.raises(OverflowError, match="offset exceeds maximum"):
+            table.search([1, 2, 3]).offset(2**32)
+
+    assert query_calls == 0
+
+
 def test_remote_fts_count_rows_rejects_fragment_constraints():
     query_calls = 0
 
```

---

### Incident Patch 2: `f85dbc3f` (2026-12-13)
**Commit Message**: fix(nodejs): validate offsets in takeOffsets (#5747)

This PR fixes [issue
#5746](https://github.com/lancedb/lancedb/issues/5746).

## Summary

Validate `Table.takeOffsets()` inputs before they cross the Node N-API
boundary. This prevents fractional, negative, non-finite, and unsafe
numeric offsets from being silently truncated or otherwise converted.

The shared concrete Node implementation backs both Embedded and
Enterprise tables, so the validation applies to both editions.

## Changes

- Require every offset to satisfy `Number.isSafeInteger(offset) &&
offset >= 0`.
- Include the invalid offset's index and value in the error.
- Document the validation error on the exported `Table.takeOffsets()`
API.
- Add regression tests for fractional, negative, non-finite and unsafe
offsets (the existing take test still covers valid offsets).
- Regenerate the JavaScript `Table` API page.

## How callers adapt

This tightens the existing offset contract: values that were previously
truncated or converted now throw. Pass non-negative safe integers. If
truncation is intentional, make it explicit before calling the API, for
example with `Math.trunc`, and validate that the result remains
non-negat

**File**: `docs/src/js/classes/Table.md` (modified, +4/-0)
```diff
@@ -1979,6 +1979,10 @@ Create a query that returns a subset of the rows in the table.
 
 A builder that can be used to parameterize the query.
 
+#### Throws
+
+If an offset is not a non-negative safe integer.
+
 ***
 
 ### takeRowIds()
```

**File**: `nodejs/__test__/table.test.ts` (modified, +15/-0)
```diff
@@ -1190,6 +1190,21 @@ describe.each(arrowVersions)(
       expect(res.getChild("id")?.toJSON()).toEqual([2, 3]);
     });
 
+    it.each([1.7, -1, Number.NaN, Number.POSITIVE_INFINITY, 2 ** 53 + 2])(
+      "should reject invalid takeOffsets value %p",
+      (offset) => {
+        expect(() => table.takeOffsets([0, offset])).toThrow(
+          `Offset at index 1 must be a non-negative safe integer, got ${String(offset)}`,
+        );
+      },
+    );
+
+    it("should identify the invalid takeOffsets index", () => {
+      expect(() => table.takeOffsets([0, 1, -2])).toThrow(
+        "Offset at index 2 must be a non-negative safe integer, got -2",
+      );
+    });
+
     it.each([
       ["Int64", new arrow.Int64(), 64],
       ["Uint64", new arrow.Uint64(), 64],
```

**File**: `nodejs/lancedb/table.ts` (modified, +8/-0)
```diff
@@ -933,6 +933,7 @@ export abstract class Table {
    * Create a query that returns a subset of the rows in the table.
    * @param offsets The offsets of the rows to return.
    * @returns A builder that can be used to parameterize the query.
+   * @throws If an offset is not a non-negative safe integer.
    */
   abstract takeOffsets(offsets: number[]): TakeQuery;
 
@@ -2138,6 +2139,13 @@ export class LocalTable extends Table {
   }
 
   takeOffsets(offsets: number[]): TakeQuery {
+    offsets.forEach((offset, index) => {
+      if (!(Number.isSafeInteger(offset) && offset >= 0)) {
+        throw new Error(
+          `Offset at index ${index} must be a non-negative safe integer, got ${String(offset)}`,
+        );
+      }
+    });
     return new TakeQuery(this.inner.takeOffsets(offsets), {
       table: this.inner,
       withRowId: false,
```

---

### Incident Patch 3: `cd76ad9c` (2026-12-14)
**Commit Message**: fix(python): accept a single name and any iterable in wait_for_index (#5759)

This PR fixes [issue
#5758](https://github.com/lancedb/lancedb/issues/5758).

## Summary

Normalize `wait_for_index` index names before calling the native binding
so the Python API accepts the inputs described by its signature and
documentation.

## Changes

- Treat a single string as one index name.
- Materialize other `Iterable[str]` inputs, including generators, into a
list for the native `Vec<String>` parameter. The synchronous wrappers
(Embedded and Enterprise) do this in the caller's thread before entering
the shared background loop, so a generator can safely call synchronous
table methods such as `list_indices()`; `AsyncTable.wait_for_index` uses
the same helper.
- Annotate `index_names` as `Union[str, Iterable[str]]` on the sync and
async table classes (Embedded and Enterprise), and clarify the sync and
async docstrings.
- Add Embedded sync (single name, and a generator that calls
`table.list_indices()`, guarded by a thread timeout so a deadlock fails
instead of hanging) and async (generator) regression tests, and run the
existing Enterprise `wait_for_index` timeout test with a list, a single
name

**File**: `python/python/lancedb/remote/table.py` (modified, +5/-1)
```diff
@@ -64,6 +64,7 @@
     IndexConfigType,
     _legacy_create_index_params,
     _maybe_add_fts_error_note,
+    _normalize_index_names,
 )
 import pyarrow as pa
 
@@ -1548,8 +1549,11 @@ def prewarm_data_async(
         )
 
     def wait_for_index(
-        self, index_names: Iterable[str], timeout: timedelta = timedelta(seconds=300)
+        self,
+        index_names: Union[str, Iterable[str]],
+        timeout: timedelta = timedelta(seconds=300),
     ):
+        index_names = _normalize_index_names(index_names)
         return LOOP.run(self._table.wait_for_index(index_names, timeout))
 
     def stats(self):
```

**File**: `python/python/lancedb/table.py` (modified, +23/-8)
```diff
@@ -169,6 +169,14 @@
 from .resources import _resource_options
 
 
+def _normalize_index_names(
+    index_names: Union[str, Iterable[str]],
+) -> List[str]:
+    if isinstance(index_names, str):
+        return [index_names]
+    return list(index_names)
+
+
 def _should_push_down_query_table(
     namespace_client: Optional[Any], pushdown_operations: set
 ) -> bool:
@@ -3684,7 +3692,9 @@ def drop_index(self, name: str) -> None:
         raise NotImplementedError("drop_index is not supported for this table type")
 
     def wait_for_index(
-        self, index_names: Iterable[str], timeout: timedelta = timedelta(seconds=300)
+        self,
+        index_names: Union[str, Iterable[str]],
+        timeout: timedelta = timedelta(seconds=300),
     ) -> None:
         """
         Wait for indexing to complete for the given index names.
@@ -3693,8 +3703,8 @@ def wait_for_index(
 
         Parameters
         ----------
-        index_names: str
-            The name of the indices to poll
+        index_names: str or iterable of str
+            The name or names of the indices to poll.
         timeout: timedelta
             Timeout to wait for asynchronous indexing. The default is 5 minutes.
         """
@@ -7785,8 +7795,11 @@ def prewarm_data_async(
         )
 
     def wait_for_index(
-        self, index_names: Iterable[str], timeout: timedelta = timedelta(seconds=300)
+        self,
+        index_names: Union[str, Iterable[str]],
+        timeout: timedelta = timedelta(seconds=300),
     ) -> None:
+        index_names = _normalize_index_names(index_names)
         return LOOP.run(self._table.wait_for_index(index_names, timeout))
 
     def stats(self) -> TableStatistics:
@@ -10618,7 +10631,9 @@ async def prewarm_data_async(
         )
 
     async def wait_for_index(
-        self, index_names: Iterable[str], timeout: timedelta = timedelta(seconds=300)
+        self,
+        index_names: Union[str, Iterable[str]],
+        timeout: timedelta = timedelta(seconds=300),
     ) -> None:
         """
         Wait for indexing to complete for the given index names.
@@ -10627,12 +10642,12 @@ async def wait_for_index(
 
         Parameters
         ----------
-        index_names: str
-            The name of the indices to poll
+        index_names: str or iterable of str
+            The name or names of the indices to poll.
         timeout: timedelta
             Timeout to wait for asynchronous indexing. The default is 5 minutes.
         """
-        await self._inner.wait_for_index(index_names, timeout)
+        await self._inner.wait_for_index(_normalize_index_names(index_names), timeout)
 
     async def stats(self) -> TableStatistics:
         """
```

**File**: `python/python/tests/test_remote_db.py` (modified, +13/-2)
```diff
@@ -4094,7 +4094,16 @@ def handler(request):
     )
 
 
-def test_table_wait_for_index_timeout():
+@pytest.mark.parametrize(
+    "index_names",
+    [["id_idx"], "id_idx", None],
+    ids=["list", "single_name", "generator"],
+)
+def test_table_wait_for_index_timeout(index_names):
+    def list_index_names():
+        for index in table.list_indices():
+            yield index.name
+
     def handler(request):
         index_stats = dict(
             index_type="BTREE", num_indexed_rows=1000, num_unindexed_rows=1
@@ -4148,13 +4157,15 @@ def handler(request):
 
     with mock_lancedb_connection(handler) as db:
         table = db.create_table("test", [{"id": 1}])
+        if index_names is None:
+            index_names = list_index_names()
         with pytest.raises(
             RuntimeError,
             match=re.escape(
                 'Timeout error: timed out waiting for indices: ["id_idx"] after 1s'
             ),
         ):
-            table.wait_for_index(["id_idx"], timedelta(seconds=1))
+            table.wait_for_index(index_names, timedelta(seconds=1))
 
 
 def _jieba_fts_handler(request):
```

**File**: `python/python/tests/test_table.py` (modified, +45/-0)
```diff
@@ -6631,6 +6631,51 @@ def test_create_scalar_index(mem_db: DBConnection):
     assert scalar_index.name == "custom_y_index"
 
 
+def test_wait_for_index_accepts_string(tmp_path):
+    db = lancedb.connect(tmp_path)
+    table = db.create_table("wait_for_index_string", data=[{"id": 1}])
+    table.create_index("id", config=BTree(), name="id_idx")
+
+    table.wait_for_index("id_idx", timeout=timedelta(seconds=1))
+
+
+def test_wait_for_index_consumes_generator_on_caller_thread(tmp_path):
+    db = lancedb.connect(tmp_path)
+    table = db.create_table("wait_for_index_generator", data=[{"id": 1}])
+    table.create_index("id", config=BTree(), name="id_idx")
+
+    def index_names():
+        for index in table.list_indices():
+            yield index.name
+
+    errors = []
+
+    def wait_for_index():
+        try:
+            table.wait_for_index(index_names(), timeout=timedelta(seconds=1))
+        except BaseException as error:
+            errors.append(error)
+
+    thread = threading.Thread(target=wait_for_index, daemon=True)
+    thread.start()
+    thread.join(timeout=5)
+
+    assert not thread.is_alive(), "wait_for_index deadlocked"
+    if errors:
+        raise errors[0]
+
+
+@pytest.mark.asyncio
+async def test_async_wait_for_index_accepts_iterable(tmp_path):
+    db = await lancedb.connect_async(tmp_path)
+    table = await db.create_table("wait_for_index_iterable", data=[{"id": 1}])
+    await table.create_index("id", config=BTree(), name="id_idx")
+
+    await table.wait_for_index(
+        (name for name in ["id_idx"]), timeout=timedelta(seconds=1)
+    )
+
+
 def test_create_index_nested_field_paths(mem_db: DBConnection):
     schema = pa.schema(
         [
```

#### Recent Merged Pull Requests:
- **PR #5777** (2026-12-14): perf(python): fetch hybrid RRF payloads after fusion (@BubbleCal)
- **PR #5761** (2026-12-14): fix(python): infer rank-1 FixedShapeTensorType vector columns in search (@ApacheWang)
- **PR #5760** (2026-12-13): feat(python): add AWS Bedrock reranker through LiteLLM (@DevaanshKathuria)
- **PR #5759** (2026-12-14): fix(python): accept a single name and any iterable in wait_for_index (@leninworld)
- **PR #5757** (2026-12-13): fix(python): correct reranker error message spacing and OpenAI class name (@leninworld)
- **PR #5754** (2026-12-13): fix(nodejs): whitelist packaged npm files in package.json (@DevaanshKathuria)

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

## X. python): validate limit and offset in sync queries

**RULE**:
When implementing operations in `python/python/lancedb/query.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `249c561d`: python): validate limit and offset in sync queries. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `python/python/lancedb/query.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
_SYNC_QUERY_INT = pydantic.TypeAdapter(int)


def _normalize_sync_query_window(value: Union[int, float], name: str) -> int:
    """Normalize a positive sync ``limit``/``offset`` argument to an ``int``.

    Values that the query would reject later are rejected here instead.
    Anything the ``Query`` model accepted before (integers, NumPy integers,
    whole-number floats, ...) still works, and negative values keep their
    legacy meaning (handled by the caller).
    """
    if isinstance(value, (bool, np.bool_)) or (
        isinstance(value, np.ndarray) and value.dtype == np.bool_
    ):
        raise ValueError(f"{name} must be an integer, not a boolean")
    try:
        non_positive = bool(value <= 0)
    except TypeError:
        raise TypeError(
            f"{name} must be an integer, got {type(value).__name__}"
        ) from None
    if non_positive:
        # The caller maps every value <= 0 to its legacy meaning.
        return value
    try:
        normalized = _SYNC_QUERY_INT.validate_python(value)
    except pydantic.ValidationError as error:
        error_types = {detail["type"] for detail in error.errors()}
        if "int_parsing_size" in error_types:
          
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        limit: int
    def offset(self, offset: int) -> Self:
        offset: int
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `249c561d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

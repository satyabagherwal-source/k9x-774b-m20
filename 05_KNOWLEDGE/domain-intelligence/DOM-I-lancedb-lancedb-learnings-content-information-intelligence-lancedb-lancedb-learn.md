# Domain I — Content & Information Intelligence: Content & Information Intelligence: lancedb-lancedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb-lancedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T05:37:51.225Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lancedb-lancedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb-lancedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T05:37:51.225Z`  
> **Learning ID**: `LEARN-EVO-lancedb-lancedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb-lancedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source**: github ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Source Version**: `858d0140`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T05:37:40.738Z  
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
> **Harvest Timestamp**: 2026-12-05T05:37:40.731Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12041 stars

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
    // Ordinary arrays still accept the existing SQL literal element types.
    return `[${value.map(toSqlLiteral).join(", ")}]`;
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
use napi::bindgen_prelude::Buffer;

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
import random
import socket
import sys
import threading
import time
import urllib.error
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
    "RequestLimitExceeded",
    "ProvisionedThroughputExceeded",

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
    if pa.types.is_fixed_size_list(data_type) and (
        pa.types.is_floating(data_type.value_type)
        or pa.types.is_uint8(data_type.value_type)
    ):
        return True
    elif pa.types.is_list(data_type):
        return is_vector_column(data_type.value_type)
    return False


def infer_vector_column_dim(data_type: pa.DataType) -> Optional[int]:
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
        if (
            query.dtype == object
            and query.ndim == 1
            and len(query) > 0
            and isinst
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
        match self {
            Self::OsDefault => tempfile::tempdir(),
            Self::Specific(path) => tempfile::Builder::default().tempdir_in(path),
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

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5437** (2026-12-05): **fix(rust): allow disabling fast search per query**
  *Symptoms*: ## Summary  Enterprise deployments can default to indexed-only search. Rust callers can override that default for one query by importing `lancedb::query::fast_search::FastSearchExt` and calling `with_fast_search(false)` on `Query` or `VectorQuery`. `true` enables indexed-only search. The last setting wins, including when mixed with `QueryBase::fast_search()`.  The extension uses the existing request setter. An Enterprise REST query with no setting inherits the deployment default. Searching otherwise eligible unindexed data can increase scan work.  Refs #5431.  ## Validation  - `cargo fmt --all --check` - `cargo test --profile ci --features remote -p lancedb --lib fast_search` - `cargo test --profile ci --features remote -p lancedb --doc fast_search::FastSearchExt` - Compiled an external Rust fixture exercising the public Boolean field, method and UFCS forms of `fast_search()`, a custom `QueryBase` implementation, and an existing downstream `with_fast_search` method. A separate scope exercised the explicit trait import. 

- **Issue #5436** (2026-12-05): **fix(node): allow disabling fast search per query**
  *Symptoms*: ## Summary  TypeScript callers can use `fastSearch(false)` to let one Enterprise query search eligible unindexed data, even when the deployment defaults to indexed-only search. An omitted call leaves the choice to the deployment. `fastSearch()` and `fastSearch(true)` both enable indexed-only search.  The two Node bindings reuse the existing request setter. Exact HTTP payload tests cover scans, vector and full-text searches, automatic routing, and both hybrid legs. An Embedded test verifies that disabling fast search restores a flat scan with `bypassVectorIndex()`.  Refs #5431.  ## Validation  - `pnpm build` and generated native declarations for `Query` and `VectorQuery` - `pnpm lint`, `pnpm typecheck:tests`, and `pnpm run docs` - `cargo fmt --all --check` - `pnpm test --runInBand __test__/remote.test.ts __test__/query.test.ts __test__/table.test.ts` (921 passed, 3 skipped) 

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

### Incident Patch 1: `7ed548fb` (2026-12-04)
**Commit Message**: fix(remote): don't follow redirects to a different origin (#5417)

## Summary

The Enterprise client used reqwest's default redirect policy, which
strips only standard credential headers (`Authorization`, `Cookie`) when
a redirect changes host. LanceDB authenticates with `x-api-key`, so a
redirect from the configured endpoint to another host carried the API
key (and any `extra_headers` or header-provider values) there too.
Redirects are now followed only within the original origin (scheme,
host, port); a redirect elsewhere returns an error.

reqwest's redirect policy can follow, stop, or fail, but can't remove
arbitrary headers, so failing is the only way to keep cross-origin
redirects from carrying credentials. Same-origin redirects still work.

The Java `LanceDbRestClient` (RTE routes) had the same problem through
Apache HttpClient, which copies custom headers onto 307/308 redirects.
It only POSTs to fixed LanceDB routes, so redirect handling is now off
there; a 3xx surfaces as `HttpException`.

Python and TypeScript go through the Rust client and are covered by the
Rust change. The presigned object-store client sends no credentials and
is unchanged.

## Evidence

Regression test

**File**: `java/lancedb-core/src/main/java/com/lancedb/LanceDbRestClient.java` (modified, +6/-3)
```diff
@@ -27,8 +27,8 @@
 import java.io.UncheckedIOException;
 
 /**
- * Minimal HTTP client for LanceDB Enterprise routes that the Lance Namespace
- * specification does not cover.
+ * Minimal HTTP client for LanceDB Enterprise routes that the Lance Namespace specification does not
+ * cover.
  *
  * <p>Most table operations reach LanceDB through {@link org.lance.namespace.LanceNamespace}, which
  * is generated from the namespace spec. A handful of routes — the RTE write path in particular —
@@ -54,7 +54,10 @@ public class LanceDbRestClient implements Closeable {
     // silently double its explicit retry budget and would also retry compact_rte in
     // place, where the loop is designed to fall through to a fresh stats poll instead.
     // The checkpoint loop owns the 421/429/503 transitions; the transport must not.
-    this.http = HttpClients.custom().disableAutomaticRetries().build();
+    //
+    // Redirects off too: HttpClient copies custom headers such as x-api-key onto the
+    // redirected request, even when it goes to a different host.
+    this.http = HttpClients.custom().disableAutomaticRetries().disableRedirectHandling().build();
   }
 
   /**
```

**File**: `java/lancedb-core/src/test/java/com/lancedb/LanceDbRestClientTest.java` (added, +82/-0)
```diff
@@ -0,0 +1,82 @@
+/*
+ * Licensed under the Apache License, Version 2.0 (the "License");
+ * you may not use this file except in compliance with the License.
+ * You may obtain a copy of the License at
+ *
+ *     http://www.apache.org/licenses/LICENSE-2.0
+ *
+ * Unless required by applicable law or agreed to in writing, software
+ * distributed under the License is distributed on an "AS IS" BASIS,
+ * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+ * See the License for the specific language governing permissions and
+ * limitations under the License.
+ */
+package com.lancedb;
+
+import com.sun.net.httpserver.HttpServer;
+import org.junit.jupiter.api.AfterEach;
+import org.junit.jupiter.api.Test;
+
+import java.io.IOException;
+import java.net.InetSocketAddress;
+import java.util.ArrayList;
+import java.util.Collections;
+import java.util.List;
+
+import static org.junit.jupiter.api.Assertions.*;
+
+public class LanceDbRestClientTest {
+  private final List<HttpServer> servers = new ArrayList<HttpServer>();
+
+  @AfterEach
+  public void tearDown() {
+    for (HttpServer server : servers) {
+      server.stop(0);
+    }
+  }
+
+  @Test
+  public void testRedirectIsNotFollowed() throws IOException {
+    List<String> apiKeysSeenByTarget = Collections.synchronizedList(new ArrayList<String>());
+    HttpServer target = startServer();
+    target.createContext(
+        "/",
+        exchange -> {
+          apiKeysSeenByTarget.add(
+              String.valueOf(exchange.getRequestHeaders().getFirst("x-api-key")));
+          exchange.sendResponseHeaders(200, -1);
+          exchange.close();
+        });
+
+    HttpServer configured = startServer();
+    String targetBase = "http://127.0.0.1:" + target.getAddress().getPort();
+    configured.createContext(
+        "/",
+        exchange -> {
+          exchange.getResponseHeaders().add("Location", targetBase + exchange.getRequestURI());
+          exchange.sendResponseHeaders(307, -1);
+          exchange.close();
+        });
+
+    try (LanceDbRestClient client =
+        LanceDbNamespaceClientBuilder.newBuilder()
+            .apiKey("redirect-sentinel")
+            .database("test-db")
+            .endpoint("http://127.0.0.1:" + configured.getAddress().getPort())
+            .buildRestClient()) {
+      LanceDbRestClient.HttpException error =
+          assertThrows(
+              LanceDbRestClient.HttpException.class,
+              () -> client.post("/v1/table/my_table/enable_rte/", null));
+      assertEquals(307, error.statusCode());
+    }
+    assertEquals(Collections.emptyList(), apiKeysSeenByTarget);
+  }
+
+  private HttpServer startServer() throws IOException {
+    HttpServer server = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
+    server.start();
+    servers.add(server);
+    return server;
+  }
+}
```

**File**: `rust/lancedb/src/remote/client.rs` (modified, +146/-0)
```diff
@@ -51,6 +51,33 @@ pub fn redact_sensitive_headers(headers: &mut HeaderMap) {
     }
 }
 
+const MAX_REDIRECTS: usize = 10;
+
+/// Follow redirects only within the origin (scheme, host and port) of the
+/// original request.
+///
+/// reqwest's default policy strips only standard credential headers such as
+/// `Authorization` on a cross-host redirect. Requests carry `x-api-key`, user
+/// headers and header-provider tokens, which it would forward to the new host.
+/// reqwest cannot strip arbitrary headers from a redirect, so a cross-origin
+/// redirect is an error instead.
+fn same_origin_redirect_policy() -> reqwest::redirect::Policy {
+    reqwest::redirect::Policy::custom(|attempt| {
+        if attempt.previous().len() > MAX_REDIRECTS {
+            return attempt.error("too many redirects");
+        }
+        let original = attempt.previous().first().map(|url| url.origin());
+        if original.as_ref() == Some(&attempt.url().origin()) {
+            attempt.follow()
+        } else {
+            attempt.error(
+                "refusing to follow a redirect to a different origin; \
+                 configure the client with the final endpoint URL",
+            )
+        }
+    })
+}
+
 /// Configuration for TLS/mTLS settings.
 #[derive(Clone, Debug)]
 pub struct TlsConfig {
@@ -661,6 +688,7 @@ impl RestfulLanceDbClient<Sender> {
             .and_then(|value| value.to_str().ok())
             .map(str::to_owned);
         let client = client_builder
+            .redirect(same_origin_redirect_policy())
             .default_headers(default_headers)
             .user_agent(client_config.user_agent.clone())
             .build()
@@ -1566,6 +1594,124 @@ mod tests {
         }
     }
 
+    fn client_for_redirect_test(base: &str) -> RestfulLanceDbClient<super::Sender> {
+        use super::*;
+        RestfulLanceDbClient::try_new(
+            &parse_db_url("db://test").unwrap(),
+            "us-east-2",
+            Some(base.to_string()),
+            HeaderMap::from_iter([(
+                HeaderName::from_static("x-api-key"),
+                HeaderValue::from_static("redirect-sentinel"),
+            )]),
+            ClientConfig {
+                retry_config: RetryConfig {
+                    retries: Some(0),
+                    connect_retries: Some(0),
+                    read_retries: Some(0),
+                    ..Default::default()
+                },
+                ..Default::default()
+            },
+            None,
+        )
+        .unwrap()
+    }
+
+    #[tokio::test]
+    async fn cross_origin_redirect_does_not_reach_target() {
+        use super::*;
+        use tokio::{io::AsyncWriteExt, net::TcpListener};
+
+        let configured = TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let other = TcpListener::bind("127.0.0.1:0").await.unwrap();
+        let other_base = format!("http://{}", other.local_addr().unwrap());
+        let client =
+            client_for_redirect_test(&format!("http://{}", configured.local_addr().unwrap()));
+
+        let redirector = tokio::spawn(async move {
+            let (mut socket, _) = configured.accept().await.unwrap();
+            read_object_store_request(&mut socket).await;
+            let response = format!(
+                "HTTP/1.1 307 Temporary Redirect\r\nLocation: {other_base}/v1/table/\r\nContent-Length: 0\r\n\r\n"
+            );
+            socket.write_all(response.as_bytes()).await.unwrap();
+        });
+        let target = tokio::spawn(async move {
+            let (mut socket, _) = other.accept().await.unwrap();
+            let request = read_object_store_request(&mut socket).await;
+            socket
+                .write_all(b"HTTP/1.1 200 OK\r\nContent-Length: 2\r\n\r\n{}")
+                .await
+                .unwrap();
+            request
+        });
+
+        let result = tokio::time::timeout(
+            Duration::from_secs(5),
+            client.send(client.get("/v1/table/")),
+        )
+        .await
+        .expect("request must not hang");
+        redirector.await.unwrap();
+
+        // Give a followed redirect time to land before checking the target.
+        let reached = tokio::time::timeout(Duration::from_millis(500), target).await;
+        if let Ok(request) = reached {
+            let request = request.unwrap();
+            assert!(
+                !request
+                    .iter()
+                    .any(|line| line.to_ascii_lowercase().starts_with("x-api-key:")),
+                "API key was forwarded to a different origin: {request:?}"
+            );
+            panic!("client followed a redirect to a different origin");
+        }
+        assert!(
+            result.is_err(),
+            "a cross-origin redirect must surface as an error"
+        );
+    }
+
+    #[tokio::test]
+    async fn same_origin_redirect_is_followed_with_credentials() {
+        use super::*;
+        use tokio::{io::AsyncWriteExt, net::TcpListener};
+
+        l
```

---

### Incident Patch 2: `858d0140` (2026-12-05)
**Commit Message**: fix(python): handle Azure OpenAI endpoint, api_version and unset dimensions (#5072)

Fixes https://github.com/lancedb/lancedb/issues/2589

Use `azure_endpoint` with `use_azure=True` to configure an Azure
resource root. The resource URL accepts an optional trailing slash, and
the SDK builds the `/openai/deployments/<name>/embeddings` route.
LanceDB passes `base_url` verbatim to the SDK, preserving routes for
pathless gateways restored from table metadata. Restored custom
endpoints use the existing endpoint approval mechanism.

Azure callers can set `api_version` explicitly. When it is unset, the
SDK reads `OPENAI_API_VERSION`. Embedding requests omit `dimensions`
when `dim` is unset. For models that accept dimensions, explicit values
use the SDK’s `extra_body` option and appear as a top-level `dimensions`
field in the JSON payload, including with OpenAI 1.6.1.

This PR retains cicada0007’s contribution and builds on dutchfarao’s
earlier Azure client and API version work. [Contributor
commit](https://github.com/lancedb/lancedb/commit/0319a3fb536321bf70afcfd59dbe2edaf3827e8d)
· [Earlier PR](https://github.com/lancedb/lancedb/pull/2588)

## Validation

| OpenAI SDK | HTTP transport | T

**File**: `docs/web/integrations/embedding/openai.mdx` (modified, +31/-2)
```diff
@@ -11,7 +11,10 @@ LanceDB registers the OpenAI embeddings function in the registry by default, as
 |---|---|---|---|
 | `name` | `str` | `"text-embedding-ada-002"` | The name of the model. |
 | `dim` | `int` |  Model default   | Requested output dimensions for models that support shortening embeddings. Required for model names other than the OpenAI ones listed by `model_names()` (for example a model served behind an OpenAI-compatible `base_url`), where it is the model's embedding dimension. Use `func.ndims()` when defining the vector field. |
-| `use_azure` | bool | `False` | Set true to use Azure OpenAI SDK |
+| `base_url` | `str` | SDK default | Custom API base for OpenAI-compatible services, Azure gateways, and deployment-scoped Azure URLs. |
+| `use_azure` | `bool` | `False` | Use the Azure OpenAI client. |
+| `azure_endpoint` | `str` | `AZURE_OPENAI_ENDPOINT` | Azure resource root when `use_azure=True`. Set either `azure_endpoint` or `base_url`. |
+| `api_version` | `str` | `OPENAI_API_VERSION` | Azure OpenAI API version when `use_azure=True`. |
 
 Set your OpenAI API key before running the example:
 
@@ -25,4 +28,30 @@ export OPENAI_API_KEY="your-api-key"
   <CodeBlock filename="Python" language="Python" icon="python">
     {PyEmbeddingOpenaiBasic}
   </CodeBlock>
-</CodeGroup>
\ No newline at end of file
+</CodeGroup>
+
+## Azure OpenAI
+
+Set `AZURE_OPENAI_API_KEY` in your environment. Pass the resource URL as
+`azure_endpoint`, with or without a trailing slash, and set `name` to the Azure
+deployment name. If the deployment name differs from the names in `model_names()`,
+set `dim` to the embedding width for a model that supports the `dimensions`
+parameter.
+
+<CodeGroup>
+```python Python icon="python"
+from lancedb.embeddings import get_registry
+
+embedding_function = get_registry().get("openai").create(
+    use_azure=True,
+    azure_endpoint="https://my-resource.openai.azure.com",
+    name="text-embedding-3-small",
+    api_version="2024-10-21",
+)
+```
+</CodeGroup>
+
+Use `base_url` for an Azure gateway or a deployment-scoped API base. With a
+deployment-scoped URL, its path selects the deployment. When reopening a
+table in a new process, [approve the saved endpoint](/embedding#trusting-remote-code-and-custom-endpoints)
+before computing embeddings.
```

**File**: `python/python/lancedb/embeddings/openai.py` (modified, +20/-4)
```diff
@@ -40,6 +40,11 @@ class OpenAIEmbeddings(TextEmbeddingFunction):
         )
     ```
 
+    For Azure OpenAI, set `use_azure=True` and use the deployment name as
+    `name`. Supply either `azure_endpoint` for a resource URL (with or without a
+    trailing slash) or `base_url` for a gateway or deployment API base. The
+    SDK reads `AZURE_OPENAI_ENDPOINT` when neither URL is set and
+    `OPENAI_API_VERSION` when `api_version` is unset.
     """
 
     name: str = "text-embedding-ada-002"
@@ -49,8 +54,10 @@ class OpenAIEmbeddings(TextEmbeddingFunction):
     organization: Optional[str] = None
     api_key: Optional[str] = None
 
-    # Set true to use Azure OpenAI API
+    # Azure OpenAI client options
     use_azure: bool = False
+    azure_endpoint: Optional[str] = None
+    api_version: Optional[str] = None
 
     def ndims(self):
         return self._ndims
@@ -60,7 +67,10 @@ def sensitive_keys():
         return ["api_key"]
 
     def endpoints(self) -> List[str]:
-        return [self.base_url] if self.base_url else []
+        urls = [self.base_url] if self.base_url else []
+        if self.use_azure and self.azure_endpoint:
+            urls.append(self.azure_endpoint)
+        return urls
 
     @staticmethod
     def model_names():
@@ -117,8 +127,9 @@ def embed_batch(texts_batch, indices_batch):
                 "input": texts_batch,
                 "model": self.name,
             }
-            if self.name != "text-embedding-ada-002":
-                kwargs["dimensions"] = self.dim
+            if self.name != "text-embedding-ada-002" and self.dim is not None:
+                # Older OpenAI SDKs only accept dimensions through extra_body.
+                kwargs["extra_body"] = {"dimensions": self.dim}
 
             rs = self._openai_client.embeddings.create(**kwargs)
             embeddings = {}
@@ -173,6 +184,11 @@ def _openai_client(self):
             kwargs["api_key"] = self.api_key
 
         if self.use_azure:
+            if self.azure_endpoint:
+                # Older OpenAI SDKs append /openai directly to this URL.
+                kwargs["azure_endpoint"] = self.azure_endpoint.rstrip("/")
+            if self.api_version is not None:
+                kwargs["api_version"] = self.api_version
             return openai.AzureOpenAI(**kwargs)
         else:
             return openai.OpenAI(**kwargs)
```

**File**: `python/python/tests/test_embeddings.py` (modified, +3/-1)
```diff
@@ -1195,7 +1195,9 @@ def test_openai_keeps_embedding_indices_aligned_with_input_rows(mock_openai_clie
         None,
     ]
     mock_openai_client.embeddings.create.assert_called_once_with(
-        input=["alpha", "beta"], model="text-embedding-3-small", dimensions=2
+        input=["alpha", "beta"],
+        model="text-embedding-3-small",
+        extra_body={"dimensions": 2},
     )
 
 
```

**File**: `python/python/tests/test_embeddings_trust.py` (modified, +100/-0)
```diff
@@ -8,6 +8,7 @@
 """
 
 import json
+from functools import partial
 from unittest.mock import patch
 
 import lancedb
@@ -256,6 +257,105 @@ def test_restored_custom_endpoint_requires_allowlist(name, model, monkeypatch):
     assert isinstance(restore(name, model), registry.get(name))
 
 
+@pytest.mark.parametrize(
+    ("url_option", "endpoint", "options", "path_prefix"),
+    [
+        ("base_url", "https://azure-gateway.example.test", {}, ""),
+        ("azure_endpoint", "https://azure-resource.example.test/", {}, "/openai"),
+        (
+            "azure_endpoint",
+            "https://azure-resource.example.test/",
+            {"api_version": "2024-10-21", "dim": 2},
+            "/openai",
+        ),
+    ],
+    ids=["saved-gateway", "resource-default-dim", "resource-explicit-dim"],
+)
+def test_openai_azure_request_from_table_metadata(
+    tmp_path, monkeypatch, url_option, endpoint, options, path_prefix
+):
+    openai = pytest.importorskip("openai")
+    # OpenAI SDK 3 switched to HTTPX2 for its transport.
+    httpx = pytest.importorskip(
+        "httpx2" if int(openai.__version__.split(".", 1)[0]) >= 3 else "httpx"
+    )
+    monkeypatch.setenv("AZURE_OPENAI_API_KEY", "test-azure-key")
+    monkeypatch.delenv("AZURE_OPENAI_AD_TOKEN", raising=False)
+    monkeypatch.delenv("AZURE_OPENAI_ENDPOINT", raising=False)
+    monkeypatch.setenv("OPENAI_API_VERSION", "2024-02-01")
+
+    name = "text-embedding-3-small"
+    width = options.get("dim", 1536)
+    embedding = [1.0] + [0.0] * (width - 1)
+    requests = []
+
+    def handle(request):
+        requests.append(request)
+        return httpx.Response(
+            200,
+            json={
+                "object": "list",
+                "data": [{"object": "embedding", "index": 0, "embedding": embedding}],
+                "model": name,
+                "usage": {"prompt_tokens": 1, "total_tokens": 1},
+            },
+        )
+
+    schema = pa.schema(
+        [
+            pa.field("text", pa.string()),
+            pa.field("vector", pa.list_(pa.float32(), width)),
+        ],
+        metadata=metadata_for(
+            "openai",
+            {
+                "name": name,
+                "use_azure": True,
+                "max_retries": 0,
+                url_option: endpoint,
+                **options,
+            },
+        ),
+    )
+    db = lancedb.connect(tmp_path)
+    db.create_table("docs", schema=schema)
+    with httpx.Client(transport=httpx.MockTransport(handle)) as transport:
+        monkeypatch.setattr(
+            openai, "AzureOpenAI", partial(openai.AzureOpenAI, http_client=transport)
+        )
+        # Keep requests in memory if client selection takes the ordinary OpenAI path.
+        monkeypatch.setattr(
+            openai,
+            "OpenAI",
+            partial(openai.OpenAI, api_key="test-openai-key", http_client=transport),
+        )
+        unapproved = db.open_table("docs")
+        with pytest.raises(UntrustedEmbeddingConfigError, match="allow_endpoint"):
+            unapproved.search("hello", vector_column_name="vector").limit(1).to_list()
+        assert not requests
+
+        get_registry().allow_endpoint(endpoint)
+        reopened = db.open_table("docs")
+        reopened.add([{"text": "hello"}])
+
+    assert reopened.to_arrow().to_pylist() == [{"text": "hello", "vector": embedding}]
+    (request,) = requests
+    assert request.method == "POST"
+    assert request.headers["api-key"] == "test-azure-key"
+    expected_version = options.get("api_version", "2024-02-01")
+    assert str(request.url) == (
+        f"{endpoint.rstrip('/')}{path_prefix}/deployments/{name}/embeddings"
+        f"?api-version={expected_version}"
+    )
+    body = json.loads(request.content)
+    assert body["input"] == ["hello"]
+    assert body["model"] == name
+    if "dim" in options:
+        assert body["dimensions"] == options["dim"]
+    else:
+        assert "dimensions" not in body
+
+
 def test_default_endpoints_need_no_allowlist():
     assert isinstance(restore("openai", {}), OpenAIEmbeddings)
     assert isinstance(
```

---

### Incident Patch 3: `10074a3f` (2026-12-04)
**Commit Message**: fix(python): support PastDate, FutureDate, PastDatetime and FutureDatetime in pydantic models (#5424)

#4817 added `AwareDatetime` and `NaiveDatetime`, but pydantic's other
date/datetime types still fail when a `LanceModel` is turned into an
Arrow schema:

```python
import tempfile, lancedb, pydantic
from lancedb.pydantic import LanceModel

class M(LanceModel):
    born: pydantic.PastDate
    expires_at: pydantic.FutureDatetime

lancedb.connect(tempfile.mkdtemp()).create_table("t", schema=M)
```

```
TypeError: Converting Pydantic type to Arrow Type: unsupported type <class 'pydantic.types.PastDate'>.
```

Same for `FutureDate`, `PastDatetime` and `FutureDatetime`.

These types only add a validation constraint on the value, so this maps
them the same way as their plain counterparts:

- `PastDate` / `FutureDate` -> `date32`, like `date`
- `PastDatetime` / `FutureDatetime` -> `timestamp[us]`, like `datetime`,
including the `tz` extra. Unlike `AwareDatetime`/`NaiveDatetime` they
accept both naive and aware values, so there is no UTC default and no
`tz` restriction.

Optional and list forms work through the existing handling. Added the
two types to the table in `docs/web/integrations/d

**File**: `docs/web/integrations/data/pydantic.mdx` (modified, +2/-0)
```diff
@@ -81,6 +81,8 @@ Current supported type conversions:
 | `Literal["a", None]` | the same type, nullable, like `Optional[Literal["a"]]` |
 | `pydantic.NaiveDatetime` | `pyarrow.timestamp("us")` |
 | `pydantic.AwareDatetime` | `pyarrow.timestamp("us", tz="UTC")` |
+| `pydantic.PastDatetime`, `pydantic.FutureDatetime` | `pyarrow.timestamp("us")`, like `datetime` |
+| `pydantic.PastDate`, `pydantic.FutureDate` | `pyarrow.date32()`, like `date` |
 
 `AwareDatetime` fields use UTC by default. To use another time zone for
 returned values, set it on the field with
```

**File**: `python/python/lancedb/pydantic.py` (modified, +4/-2)
```diff
@@ -246,9 +246,11 @@ def _py_type_to_arrow_type(py_type: Type[Any], field: FieldInfo) -> pa.DataType:
         return pa.bool_()
     elif py_type is bytes:
         return pa.binary()
-    elif py_type is date:
+    elif py_type in (date, pydantic.PastDate, pydantic.FutureDate):
         return pa.date32()
-    elif py_type is datetime:
+    elif py_type in (datetime, pydantic.PastDatetime, pydantic.FutureDatetime):
+        # PastDatetime/FutureDatetime only constrain the value and accept naive and
+        # aware values alike, so they are stored like a plain datetime.
         tz = get_extras(field, "tz")
         return pa.timestamp("us", tz=tz)
     elif py_type is pydantic.NaiveDatetime:
```

**File**: `python/python/tests/test_pydantic.py` (modified, +50/-0)
```diff
@@ -1811,6 +1811,56 @@ class TestModel(LanceModel):
     assert all(row.aware.utcoffset() == expected_offset for row in result)
 
 
+def test_past_and_future_date_types():
+    class TestModel(pydantic.BaseModel):
+        past_date: pydantic.PastDate
+        future_date: pydantic.FutureDate
+        opt_past_date: Optional[pydantic.PastDate] = None
+        future_date_list: List[pydantic.FutureDate]
+        past_dt: pydantic.PastDatetime
+        future_dt: pydantic.FutureDatetime
+        past_dt_with_tz: pydantic.PastDatetime = Field(json_schema_extra={"tz": "UTC"})
+        opt_future_dt: Optional[pydantic.FutureDatetime] = None
+        past_dt_list: List[pydantic.PastDatetime]
+
+    schema = pydantic_to_schema(TestModel)
+
+    assert schema.field("past_date").type == pa.date32()
+    assert schema.field("future_date").type == pa.date32()
+    assert schema.field("opt_past_date").type == pa.date32()
+    assert schema.field("opt_past_date").nullable
+    assert schema.field("future_date_list").type == pa.list_(pa.date32())
+    assert schema.field("past_dt").type == pa.timestamp("us")
+    assert schema.field("future_dt").type == pa.timestamp("us")
+    assert schema.field("past_dt_with_tz").type == pa.timestamp("us", tz="UTC")
+    assert schema.field("opt_future_dt").type == pa.timestamp("us")
+    assert schema.field("opt_future_dt").nullable
+    assert schema.field("past_dt_list").type == pa.list_(pa.timestamp("us"))
+
+
+def test_past_and_future_date_round_trip(mem_db):
+    class TestModel(LanceModel):
+        past_date: pydantic.PastDate
+        future_date: pydantic.FutureDate
+        past_dt: pydantic.PastDatetime
+        future_dt: pydantic.FutureDatetime
+        vector: Vector(2)
+
+    rows = [
+        TestModel(
+            past_date=date(2020, 1, 2),
+            future_date=date(2999, 1, 2),
+            past_dt=datetime(2020, 1, 2, 3, 4, 5),
+            future_dt=datetime(2999, 1, 2, 3, 4, 5),
+            vector=[1.0, 2.0],
+        )
+    ]
+    tbl = mem_db.create_table("test", schema=TestModel)
+    tbl.add(rows)
+
+    assert tbl.search().to_pydantic(TestModel) == rows
+
+
 @pytest.mark.parametrize("container", ["field", "list", "nested", "enum"])
 def test_tz_aware_time_is_rejected_before_write(mem_db, container):
     class Nested(LanceModel):
```

#### Recent Merged Pull Requests:
- **PR #5437** (2026-12-05): fix(rust): allow disabling fast search per query (@BubbleCal)
- **PR #5436** (2026-12-05): fix(node): allow disabling fast search per query (@BubbleCal)
- **PR #5435** (2026-12-04): perf(rust): remove vestigial open_table cache and seed schema on open/checkout (@aldarund)
- **PR #5434** (2026-12-04): chore: update lance dependency to v16.0.0-beta.10 (@hamersaw)
- **PR #5433** (2026-12-04): fix(python): preserve false for Enterprise fast search (@BubbleCal)
- **PR #5432** (closed): fix!: preserve explicit fast search settings across SDKs (@lancedb-gatefixer[bot])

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

## X. remote): don't follow redirects to a different origin

**RULE**:
When implementing operations in `java/lancedb-core/src/main/java/com/lancedb/LanceDbRestClient.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7ed548fb`: remote): don't follow redirects to a different origin. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `java/lancedb-core/src/main/java/com/lancedb/LanceDbRestClient.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
 * Minimal HTTP client for LanceDB Enterprise routes that the Lance Namespace specification does not
 * cover.
    //
    // Redirects off too: HttpClient copies custom headers such as x-api-key onto the
    // redirected request, even when it goes to a different host.
    this.http = HttpClients.custom().disableAutomaticRetries().disableRedirectHandling().build();
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
 * Minimal HTTP client for LanceDB Enterprise routes that the Lance Namespace
 * specification does not cover.
    this.http = HttpClients.custom().disableAutomaticRetries().build();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7ed548fb` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

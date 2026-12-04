# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lancedb/lancedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "dad023b8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T04:05:03.243Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `dad023b8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T04:05:03.243Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb/lancedb:

# Forensic Learning Record (Deep Inspection): lancedb/lancedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/lancedb-lancedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-04T04:05:01.466Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `lancedb/lancedb`
- **Description**: Developer-friendly OSS embedded retrieval library for multimodal AI. Search More; Manage Less.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 12039 stars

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

import { isAnyArrayBuffer } from "node:util/types";

export type IntoSql =
  | string
  | number
  | boolean
  | null
  | Date
  | ArrayBufferLike
  | Buffer
  | IntoSql[];

export function toSQL(value: IntoSql): string {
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
    return `[${value.map(toSQL).join(", ")}]`;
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


def _validate_query_vector(query: Any) -> None:
    """Reject empty vector inputs before vector-column inference or execution."""
    if (isinstance(query, list) and not query) or (
        isinstance(query, np.ndarray) and query.size == 0
    ):
        raise ValueError("Query vector must not be empty")


def _query_vector_dim(query: Optional[Any]) -> Optional[int]:
    if query is None:
        return None
    if isinstance(query, np.ndarray):
        if query.ndim == 0:
            return None
        return query.shape[-1]
    if isinstance(query, (pa.Array, pa.ChunkedArray)):
        if len(query) == 0:
            return None
        if pa.types.is_fixed_size_list(query.type):
            return query.type.list_size
        if pa.types.is_list(query.type) or pa.types.is_large_list(query.type):
            first = query[0].as_py()
            return len(first) if first is n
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
- **Issue #5414** (2026-12-03): **fix(python): skip null texts when reranking with AnswerDotAI/ColBERT**
  *Symptoms*: ## Summary  A vector, full-text or hybrid search can return a row whose reranking text is null. `AnswerdotaiRerankers` passed that `None` straight to `rerankers.Reranker.rank`, and rerankers' `Document` rejects it:  ``` ValueError: text field is required when document_type is 'text' ```  so one row without text made the whole rerank call fail. `ColbertReranker` subclasses `AnswerdotaiRerankers` and failed the same way.  This applies the same fix as #5365 (cross encoder), #5283 (Cohere), #5296 (Jina), #5336 (VoyageAI), #5337 (watsonx.ai) and #5346 (AssetFeed): rows with a null `column` value are filtered out before ranking, so each score lines up with its row, and when every row is null an empty scored table comes back without calling the model. The class docstrings now say that such rows are left out.  ## Reproduction  ```python import tempfile, lancedb, pyarrow as pa from lancedb.rerankers import ColbertReranker  db = lancedb.connect(tempfile.mkdtemp()) tbl = db.create_table("t", pa.table({     "vector": [[1.0, 0.0], [0.9, 0.1], [0.0, 1.0]],     "text": ["cats are pets", None, "dogs bark"], })) r = ColbertReranker(model_name="answerdotai/answerai-colbert-small-v1") print(tbl.search([1.0, 0.0]).rerank(r, query_string="cats").to_pandas()) ```  On `main` this raises the `ValueError` above (rerankers 0.10.0 with the real model). With this change it returns the two rows that have text, scored.  ## Tests  `test_answerdotai_reranker_nullable_documents`, parametrized over `Answerdot

- **Issue #5413** (2026-12-03): **fix(cli): preserve ring TLS with newer rustls**
  *Symptoms*: Fresh dependency resolution selects rustls 0.23.48, which deprecated `ring::default_provider`. With `-D warnings`, `build-no-lock` fails in both the CLI binary and the Flight SQL TLS integration test. Allow this deprecation at the two provider initialization sites so the CLI keeps the same TLS defaults and the test server uses the same provider.  Confirmed both compiler errors on `9934f5364` with a freshly resolved workspace lockfile and `RUSTFLAGS="-D warnings"`. The same CLI check passes with this change and the same resolved dependencies. [CLI failure](https://github.com/lancedb/lancedb/actions/runs/47183042329/job/144527584521) · [Flight SQL TLS failure](https://github.com/lancedb/lancedb/actions/runs/47182610825/job/144525739964)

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

### Incident Patch 1: `c59441b1` (2026-12-03)
**Commit Message**: fix: bound reader buffering by bytes instead of batch count (#5383)

## Problem

The blocking-reader bridge bounds the producer by **batch count** only:

```rust
let (tx, rx) = tokio::sync::mpsc::channel::<crate::Result<RecordBatch>>(2);
```

Two queued batches say nothing about memory: with wide batches the
bridge can
pin hundreds of MiB per writer, and one `add` per partition multiplies
that by
the partition count. The bound is effectively unbounded in bytes.

## Fix

Charge the bridge by bytes:

- `READER_BUFFER_BYTES = 64 MiB`; a batch is charged
  `get_array_memory_size()` until the consumer receives it.
- The producer waits on a `Condvar` while the budget is exhausted, so it
cannot
  run ahead of the consumer.
- A single batch larger than the whole budget waits for the bridge to
drain and
then passes alone, instead of deadlocking on a permit it can never
obtain.

Measured with 40 MiB batches and a slow consumer (12 batches): the
producer
never gets more than one batch ahead (`max_gap <= 2` including the batch
being
handed over). A count-only cap of 2 allows a gap of 3.

## Tests

`rust/lancedb/tests/reader_byte_budget.rs`:

- `reader_buffer_is_bounded_by_bytes` — 12 × 40 MiB 

**File**: `rust/lancedb/src/data/scannable.rs` (modified, +90/-11)
```diff
@@ -126,6 +126,68 @@ impl Scannable for Vec<RecordBatch> {
     }
 }
 
+/// Byte budget for the blocking-reader bridge.
+///
+/// Bounds the producer plus the channel queue by bytes, not just by batch
+/// count: two very large batches would otherwise pin an unbounded amount of
+/// memory. The budget is released when the consumer receives a batch, so one
+/// batch may be in flight downstream on top of this limit.
+const READER_BUFFER_BYTES: usize = 64 * 1024 * 1024;
+
+struct ByteBudget {
+    limit: usize,
+    used: std::sync::Mutex<usize>,
+    available: std::sync::Condvar,
+}
+
+impl ByteBudget {
+    fn new(limit: usize) -> Arc<Self> {
+        Arc::new(Self {
+            limit: limit.max(1),
+            used: std::sync::Mutex::new(0),
+            available: std::sync::Condvar::new(),
+        })
+    }
+
+    fn acquire(self: &Arc<Self>, bytes: usize) -> ByteBudgetGuard {
+        let oversized = bytes >= self.limit;
+        let charge = if oversized { self.limit } else { bytes.max(1) };
+        let mut used = self.used.lock().unwrap_or_else(|e| e.into_inner());
+        if oversized {
+            // A batch larger than the whole budget cannot be admitted alongside
+            // anything else: wait for the bridge to drain, then let it through
+            // alone instead of deadlocking on an impossible permit.
+            while *used > 0 {
+                used = self.available.wait(used).unwrap_or_else(|e| e.into_inner());
+            }
+            *used = self.limit;
+        } else {
+            while *used + charge > self.limit {
+                used = self.available.wait(used).unwrap_or_else(|e| e.into_inner());
+            }
+            *used += charge;
+        }
+        ByteBudgetGuard {
+            budget: self.clone(),
+            charge,
+        }
+    }
+}
+
+struct ByteBudgetGuard {
+    budget: Arc<ByteBudget>,
+    charge: usize,
+}
+
+impl Drop for ByteBudgetGuard {
+    fn drop(&mut self) {
+        let mut used = self.budget.used.lock().unwrap_or_else(|e| e.into_inner());
+        *used = used.saturating_sub(self.charge);
+        drop(used);
+        self.budget.available.notify_all();
+    }
+}
+
 pub struct RecordBatchReaderScannable {
     reader: Option<Box<dyn RecordBatchReader + Send>>,
     schema: SchemaRef,
@@ -160,31 +222,48 @@ impl Scannable for RecordBatchReaderScannable {
         };
 
         // Bridge the blocking RecordBatchReader to an async stream via a channel.
-        let (tx, rx) = tokio::sync::mpsc::channel::<crate::Result<RecordBatch>>(2);
+        let (tx, rx) =
+            tokio::sync::mpsc::channel::<(crate::Result<RecordBatch>, Option<ByteBudgetGuard>)>(2);
+        let budget = ByteBudget::new(READER_BUFFER_BYTES);
         let handle = tokio::task::spawn_blocking(move || {
             let panicked = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
                 for batch in reader {
-                    if tx.blocking_send(batch.map_err(Into::into)).is_err() {
-                        return;
+                    match batch {
+                        Ok(batch) => {
+                            // Hold a byte permit until this batch leaves the
+                            // bridge, so the producer cannot run ahead.
+                            let permit = budget.acquire(batch.get_array_memory_size());
+                            if tx.blocking_send((Ok(batch), Some(permit))).is_err() {
+                                return;
+                            }
+                        }
+                        Err(err) => {
+                            if tx.blocking_send((Err(err.into()), None)).is_err() {
+                                return;
+                            }
+                        }
                     }
                 }
             }))
             .is_err();
             if panicked {
-                // A panic in the reader must not look like a clean EOF: the
-                // write path would otherwise commit a silently truncated input.
-                let _ = tx.blocking_send(Err(Error::Runtime {
-                    message: "RecordBatchReader panicked while producing a batch".to_string(),
-                }));
+                // A panic in the reader must not become a clean EOF: the write
+                // path would otherwise commit a silently truncated input.
+                let _ = tx.blocking_send((
+                    Err(Error::Runtime {
+                        message: "RecordBatchReader panicked while producing a batch".to_string(),
+                    }),
+                    None,
+                ));
             }
         });
         let stream =
             futures::stream::unfold((rx, Some(handle)), |(mut rx, mut handle)| async move {
-                if let Some(item) = rx.recv().await {
+                if let Some((item, permit)) = rx.recv().await {
+                    // Release the budget once the batch leaves the bridge.
+                    drop(p
```

**File**: `rust/lancedb/tests/reader_byte_budget.rs` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+// SPDX-License-Identifier: Apache-2.0
+// SPDX-FileCopyrightText: Copyright The LanceDB Authors
+
+//! The blocking-reader bridge must bound buffered bytes, not just the number of
+//! queued batches.
+
+use std::sync::Arc;
+use std::sync::atomic::{AtomicUsize, Ordering};
+use std::time::Duration;
+
+use arrow_array::{Float64Array, RecordBatch, RecordBatchReader};
+use arrow_schema::{ArrowError, DataType, Field, Schema, SchemaRef};
+use futures::StreamExt;
+use lancedb::data::scannable::{RecordBatchReaderScannable, Scannable};
+
+/// Yields the same (cheaply cloned) batch `remaining` times and counts how many
+/// it has produced.
+struct BigReader {
+    schema: SchemaRef,
+    remaining: usize,
+    produced: Arc<AtomicUsize>,
+    template: RecordBatch,
+}
+
+impl Iterator for BigReader {
+    type Item = Result<RecordBatch, ArrowError>;
+
+    fn next(&mut self) -> Option<Self::Item> {
+        if self.remaining == 0 {
+            return None;
+        }
+        self.remaining -= 1;
+        self.produced.fetch_add(1, Ordering::SeqCst);
+        Some(Ok(self.template.clone()))
+    }
+}
+
+impl RecordBatchReader for BigReader {
+    fn schema(&self) -> SchemaRef {
+        self.schema.clone()
+    }
+}
+
+#[tokio::test(flavor = "multi_thread", worker_threads = 4)]
+async fn reader_buffer_is_bounded_by_bytes() {
+    // ~40 MiB per batch: two of them exceed the 64 MiB budget, so the byte
+    // budget (not the batch-count cap of 2) is what bounds the producer.
+    let rows = 5_000_000usize;
+    let schema = Arc::new(Schema::new(vec![Field::new("v", DataType::Float64, false)]));
+    let template = RecordBatch::try_new(
+        schema.clone(),
+        vec![Arc::new(Float64Array::from(vec![1.0; rows]))],
+    )
+    .unwrap();
+
+    let produced = Arc::new(AtomicUsize::new(0));
+    let reader: Box<dyn RecordBatchReader + Send> = Box::new(BigReader {
+        schema,
+        remaining: 12,
+        produced: produced.clone(),
+        template,
+    });
+    let mut scannable = RecordBatchReaderScannable::new(reader);
+    let mut stream = scannable.scan_as_stream();
+
+    let mut consumed = 0usize;
+    let mut max_gap = 0usize;
+    while let Some(item) = stream.next().await {
+        item.unwrap();
+        consumed += 1;
+        max_gap = max_gap.max(produced.load(Ordering::SeqCst).saturating_sub(consumed));
+        // Slow consumer: give the producer a chance to run ahead.
+        tokio::time::sleep(Duration::from_millis(25)).await;
+    }
+
+    assert_eq!(consumed, 12, "every batch must be delivered");
+    assert_eq!(produced.load(Ordering::SeqCst), 12);
+    // With 40 MiB batches and a 64 MiB budget only one batch can sit in the
+    // bridge, so the producer may be at most one batch ahead of the consumer
+    // (plus the one it is handing over). A count-only cap of 2 allows 3.
+    assert!(
+        max_gap <= 2,
+        "the byte budget did not bound the producer: gap {max_gap}"
+    );
+}
```

---

### Incident Patch 2: `42f8b2b9` (2026-12-03)
**Commit Message**: fix(data): report reader panics instead of ending the stream (#5377)

## Problem

`RecordBatchReaderScannable::scan_as_stream` bridges a blocking reader
to an
async channel inside `spawn_blocking` and then drops the `JoinHandle`:

```rust
tokio::task::spawn_blocking(move || { ... });
let stream = futures::stream::unfold(rx, |mut rx| async move {
    rx.recv().await.map(|batch| (batch, rx))
});
```

If `RecordBatchReader::next` panics, the task unwinds, `tx` is dropped,
the
channel closes, and `rx.recv()` returns `None` — which the stream
reports as a
clean end of stream. `Table::add` then commits whatever was produced
before the
panic and returns `Ok`.

A reader that fails halfway therefore produces a **successful, silently
truncated write**:

| | before | after |
|---|---|---|
| `add(...)` result | `Ok` | `Err` |
| rows committed | 100 | 0 |
| table version | 2 | 1 |

## Fix

- Wrap the reader loop in `catch_unwind` (`AssertUnwindSafe`, since a
reader is
not required to be unwind safe) and send an explicit `Err` item when it
  panics, instead of letting the channel close silently.
- Keep the `JoinHandle` and, when the channel closes, distinguish a
clean exit
  from a failed task. 

**File**: `rust/lancedb/src/data/scannable.rs` (modified, +37/-8)
```diff
@@ -161,17 +161,46 @@ impl Scannable for RecordBatchReaderScannable {
 
         // Bridge the blocking RecordBatchReader to an async stream via a channel.
         let (tx, rx) = tokio::sync::mpsc::channel::<crate::Result<RecordBatch>>(2);
-        tokio::task::spawn_blocking(move || {
-            for batch in reader {
-                if tx.blocking_send(batch.map_err(Into::into)).is_err() {
-                    break;
+        let handle = tokio::task::spawn_blocking(move || {
+            let panicked = std::panic::catch_unwind(std::panic::AssertUnwindSafe(|| {
+                for batch in reader {
+                    if tx.blocking_send(batch.map_err(Into::into)).is_err() {
+                        return;
+                    }
                 }
+            }))
+            .is_err();
+            if panicked {
+                // A panic in the reader must not look like a clean EOF: the
+                // write path would otherwise commit a silently truncated input.
+                let _ = tx.blocking_send(Err(Error::Runtime {
+                    message: "RecordBatchReader panicked while producing a batch".to_string(),
+                }));
             }
         });
-        let stream = futures::stream::unfold(rx, |mut rx| async move {
-            rx.recv().await.map(|batch| (batch, rx))
-        })
-        .fuse();
+        let stream =
+            futures::stream::unfold((rx, Some(handle)), |(mut rx, mut handle)| async move {
+                if let Some(item) = rx.recv().await {
+                    return Some((item, (rx, handle)));
+                }
+                // The channel closed: only a clean exit of the reader task is
+                // an EOF. A failed task is an error, never a truncated stream.
+                match handle.take() {
+                    Some(handle) => match handle.await {
+                        Ok(()) => None,
+                        Err(join_error) => Some((
+                            Err(Error::Runtime {
+                                message: format!(
+                                    "RecordBatchReader blocking task failed: {join_error}"
+                                ),
+                            }),
+                            (rx, None),
+                        )),
+                    },
+                    None => None,
+                }
+            })
+            .fuse();
         Box::pin(SimpleRecordBatchStream { schema, stream })
     }
 }
```

**File**: `rust/lancedb/tests/reader_panic.rs` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+// SPDX-License-Identifier: Apache-2.0
+// SPDX-FileCopyrightText: Copyright The LanceDB Authors
+
+//! A panic inside a `RecordBatchReader` must fail the write instead of
+//! looking like a clean end of stream.
+
+use std::sync::Arc;
+
+use arrow_array::{Int64Array, RecordBatch, RecordBatchReader};
+use arrow_schema::{ArrowError, DataType, Field, Schema, SchemaRef};
+use lancedb::connect;
+
+fn schema() -> SchemaRef {
+    Arc::new(Schema::new(vec![Field::new("id", DataType::Int64, false)]))
+}
+
+fn batch(start: i64, rows: i64) -> RecordBatch {
+    let ids: Vec<i64> = (start..start + rows).collect();
+    RecordBatch::try_new(schema(), vec![Arc::new(Int64Array::from(ids))]).unwrap()
+}
+
+fn empty_batch() -> RecordBatch {
+    RecordBatch::try_new(
+        schema(),
+        vec![Arc::new(Int64Array::from(Vec::<i64>::new()))],
+    )
+    .unwrap()
+}
+
+async fn fresh_table(name: &str) -> lancedb::Table {
+    let db = connect("memory://").execute().await.unwrap();
+    db.create_table(name, empty_batch())
+        .execute()
+        .await
+        .unwrap()
+}
+
+/// Yields one batch, then panics.
+struct PanicReader {
+    schema: SchemaRef,
+    first: Option<RecordBatch>,
+}
+
+impl Iterator for PanicReader {
+    type Item = Result<RecordBatch, ArrowError>;
+
+    fn next(&mut self) -> Option<Self::Item> {
+        match self.first.take() {
+            Some(batch) => Some(Ok(batch)),
+            None => panic!("intentional reader panic"),
+        }
+    }
+}
+
+impl RecordBatchReader for PanicReader {
+    fn schema(&self) -> SchemaRef {
+        self.schema.clone()
+    }
+}
+
+#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
+async fn reader_panic_fails_the_write() {
+    let table = fresh_table("reader_panic").await;
+
+    let reader = PanicReader {
+        schema: schema(),
+        first: Some(batch(0, 100)),
+    };
+    let result = table
+        .add(Box::new(reader) as Box<dyn RecordBatchReader + Send>)
+        .execute()
+        .await;
+
+    assert!(
+        result.is_err(),
+        "a panicking reader must not be reported as a successful write"
+    );
+    assert_eq!(
+        table.count_rows(None).await.unwrap(),
+        0,
+        "the partial input must not be committed"
+    );
+    assert_eq!(table.version().await.unwrap(), 1, "no new version expected");
+}
+
+#[tokio::test(flavor = "multi_thread", worker_threads = 2)]
+async fn reader_panic_fails_merge_insert() {
+    let table = fresh_table("reader_panic_merge").await;
+
+    let reader = PanicReader {
+        schema: schema(),
+        first: Some(batch(0, 100)),
+    };
+    let mut merge = table.merge_insert(&["id"]);
+    merge.when_not_matched_insert_all();
+    let result = merge
+        .execute(Box::new(reader) as Box<dyn RecordBatchReader + Send>)
+        .await;
+
+    assert!(
+        result.is_err(),
+        "merge_insert shares the same reader bridge and must fail too"
+    );
+    assert_eq!(table.count_rows(None).await.unwrap(), 0);
+    assert_eq!(table.version().await.unwrap(), 1);
+}
```

---

### Incident Patch 3: `2f725292` (2026-12-03)
**Commit Message**: fix(dataloader): correct inverted orders_by_split_id and skip single-split sorts (#5407)

## Overview

- **Correct inverted `Splitter::orders_by_split_id()`**: `NoSplit`,
`Sequential`, and `Random` emit monotonically non-decreasing
`split_id`s, while `Hash` and `Calculated` do not. The inverted arms
(except `Bootstrap`, which was later added as `true`) forced unnecessary
DataFusion external sorts on already-ordered splits (including
`StreamingDataset` epochs, causing default-budget OOMs at `>= 10 Mi`
rows) and skipped required sorts on unshuffled `Hash` and `Calculated`
splits.
- **Skip post-shuffle `split_id` sorts for single-split permutations**:
When only `split_id == 0` can exist, shuffling cannot disorder
`split_id`, avoiding a redundant `SortExec` over an all-zero column and
allowing the dead #5373 `ordered_single_batch` bypass to be removed.

## Reasoning & Trade-offs

- **Keep `Bootstrap` in the `true` arm and separate strategy-level
ordering from single-split elision**:
- `Bootstrap` already groups draws by `split_id` and preserves
within-split draw order; inverting it would introduce a regression.
- Keeping `orders_by_split_id()` strictly strategy-level (`true` for
`NoSpl

**File**: `python/python/tests/test_permutation.py` (modified, +25/-8)
```diff
@@ -636,6 +636,7 @@ def test_split_hash(mem_db):
     data = permutation_tbl.search(None).to_arrow().to_pydict()
     split_ids = data["split_id"]
     assert set(split_ids) == {0, 1}
+    assert split_ids == sorted(split_ids)
 
     # Verify that each split has roughly 50 rows (allowing for hash variance)
     split_0_count = split_ids.count(0)
@@ -653,6 +654,9 @@ def test_split_hash(mem_db):
 
     data2 = perm2.search(None).to_arrow().to_pydict()
     assert data["split_id"] == data2["split_id"]  # Should be identical
+    assert dict(zip(data["row_id"], data["split_id"])) == dict(
+        zip(data2["row_id"], data2["split_id"])
+    )
 
 
 def test_split_hash_default_discard_weight_matches_zero(mem_db):
@@ -753,6 +757,7 @@ def test_split_calculated(mem_db):
     data = permutation_tbl.search(None).to_arrow().to_pydict()
     row_ids = data["row_id"]
     split_ids = data["split_id"]
+    assert split_ids == sorted(split_ids)
 
     # Verify the calculation: each row's split_id should equal row_id % 3
     for i, (row_id, split_id) in enumerate(zip(row_ids, split_ids)):
@@ -1350,12 +1355,14 @@ def test_iter_skip_last_batch(some_permutation: Permutation):
         assert len(batch) == batch_size
 
 
-def test_iter_keeps_rows_from_short_reader_batches(some_table: Table):
+def test_iter_keeps_rows_from_short_reader_batches(
+    mem_db: DBConnection, some_table: Table
+):
     """A filtered split read can yield short batches before the end."""
-    perm_tbl = (
-        permutation_builder(some_table)
-        .split_hash(["id"], [1, 1], discard_weight=0)
-        .execute()
+    row_ids = permutation_builder(some_table).execute().to_arrow()["row_id"]
+    split_ids = pa.array([i % 2 for i in range(len(row_ids))], type=pa.uint64())
+    perm_tbl = mem_db.create_table(
+        "interleaved_perm", pa.table({"row_id": row_ids, "split_id": split_ids})
     )
     permutation = Permutation.from_tables(some_table, perm_tbl, 0)
     num_rows = permutation.num_rows
@@ -1365,6 +1372,16 @@ def test_iter_keeps_rows_from_short_reader_batches(some_table: Table):
     batch_size = 37
     assert num_rows % batch_size != 0
 
+    async def read_raw_batch_sizes():
+        stream = await permutation.reader.read(
+            permutation.selection, batch_size=batch_size
+        )
+        return [batch.num_rows async for batch in stream]
+
+    raw_sizes = LOOP.run(read_raw_batch_sizes())
+    assert len(raw_sizes) > 1
+    assert any(0 < size < batch_size for size in raw_sizes[:-1])
+
     batches = list(permutation.iter(batch_size, skip_last_batch=False))
     assert [len(batch) for batch in batches[:-1]] == [batch_size] * (len(batches) - 1)
     assert [row["id"] for batch in batches for row in batch] == expected_ids
@@ -2127,8 +2144,8 @@ def test_permutation_is_stable_when_remote_scan_order_varies():
 
     def split_of_each_row(permutation_tbl):
         # Sequential splits are assigned by position, so a reversed scan would put
-        # the last rows in split 0.  Compare the mapping rather than the table order,
-        # which the split-id sort does not pin down.
+        # the last rows in split 0.  Compare the row_id -> split_id mapping across
+        # builds.
         rows = permutation_tbl.search(None).to_arrow().to_pydict()
         return dict(zip(rows["row_id"], rows["split_id"]))
 
@@ -2158,7 +2175,7 @@ def test_permutation_over_remote_table():
         permutation = Permutation.from_tables(table, permutation_tbl, 0)
         assert permutation.num_rows == server.num_rows // 2
 
-        # Compare against the permutation's own order; the split-id sort is not stable.
+        # Compare taken offsets against the permutation table's split-0 row order.
         rows = permutation_tbl.search(None).to_arrow().to_pydict()
         split0 = [
             row_id
```

**File**: `rust/lancedb/src/dataloader/permutation/builder.rs` (modified, +484/-58)
```diff
@@ -6,10 +6,9 @@ use std::{collections::HashMap, sync::Arc};
 use arrow_array::RecordBatch;
 use datafusion::error::DataFusionError;
 use datafusion::prelude::{SessionConfig, SessionContext};
-use datafusion_common::utils::memory::get_record_batch_memory_size;
 use datafusion_execution::{disk_manager::DiskManagerBuilder, runtime_env::RuntimeEnvBuilder};
 use datafusion_expr::col;
-use futures::{StreamExt, TryStreamExt, stream};
+use futures::TryStreamExt;
 use lance_core::ROW_ID;
 use lance_datafusion::exec::SessionContextExt;
 
@@ -218,48 +217,12 @@ impl PermutationBuilder {
 
     async fn sort_by_column(
         &self,
-        mut data: SendableRecordBatchStream,
+        data: SendableRecordBatchStream,
         column: &str,
         memory_limit: usize,
-        ordered_single_batch: bool,
     ) -> Result<SendableRecordBatchStream> {
-        let config = SessionConfig::default();
-        if ordered_single_batch && let Some(batch) = data.try_next().await? {
-            let merge_reservation = match self.config.temp_dir {
-                TemporaryDirectory::None => 0,
-                _ => config.options().execution.sort_spill_reservation_bytes,
-            };
-            // This path only receives the two primitive columns from a single
-            // random-split run. DataFusion charges both the retained buffers and
-            // the size of the rows, even if a split count truncated the batch.
-            let logical_size = batch.columns().iter().try_fold(0usize, |size, column| {
-                Ok::<_, Error>(size.saturating_add(column.to_data().get_slice_memory_size()?))
-            });
-            let charge = get_record_batch_memory_size(&batch).saturating_add(logical_size?);
-            let schema = data.schema();
-            if charge > memory_limit.saturating_sub(merge_reservation) {
-                // Split IDs were assigned in ascending order after the shuffle.
-                // Write that order directly when an empty sorter cannot admit
-                // the batch. The writer can consume zero-copy slices.
-                let batch_size = config.batch_size();
-                let batches = (0..batch.num_rows())
-                    .step_by(batch_size)
-                    .map(move |offset| {
-                        Ok(batch.slice(offset, batch_size.min(batch.num_rows() - offset)))
-                    });
-                return Ok(Box::pin(SimpleRecordBatchStream::new(
-                    stream::iter(batches).chain(data),
-                    schema,
-                )));
-            }
-            data = Box::pin(SimpleRecordBatchStream::new(
-                stream::once(async move { Ok(batch) }).chain(data),
-                schema,
-            ));
-        }
-
         let ctx = SessionContext::new_with_config_rt(
-            config,
+            SessionConfig::default(),
             RuntimeEnvBuilder::new()
                 .with_memory_limit(memory_limit, 1.0)
                 .with_disk_manager_builder(
@@ -395,8 +358,6 @@ impl PermutationBuilder {
             self.config.split_strategy.clone(),
         );
 
-        let mut needs_sort = !splitter.orders_by_split_id();
-
         // Might need to load additional columns to calculate splits (e.g. hash columns or calculated
         // split id)
         rows = splitter.project(rows);
@@ -420,8 +381,7 @@ impl PermutationBuilder {
         let rows = if self.base_table.base_table().scan_order_is_deterministic() {
             rows
         } else {
-            self.sort_by_column(rows, ROW_ID, memory_limit, false)
-                .await?
+            self.sort_by_column(rows, ROW_ID, memory_limit).await?
         };
         let split_data = splitter.apply(rows, num_rows).await?;
 
@@ -439,22 +399,16 @@ impl PermutationBuilder {
             }
         };
 
-        // We want the final permutation to be sorted by the split id.  If we shuffled or if
-        // the split was not assigned sequentially then we need to sort the data.
-        needs_sort |= !matches!(self.config.shuffle_strategy, ShuffleStrategy::None);
+        // We want the final permutation to be sorted by split_id. Sort only when there can be
+        // multiple splits and either the splitter did not already order by split_id or a
+        // subsequent shuffle mixed rows across splits.
+        let needs_sort = !splitter.has_single_split()
+            && (!splitter.orders_by_split_id()
+                || !matches!(self.config.shuffle_strategy, ShuffleStrategy::None));
 
         let sorted = if needs_sort {
-            let ordered_single_batch =
-                matches!(self.config.split_strategy, SplitStrategy::Random { .. })
-                    && matches!(self.config.shuffle_strategy, ShuffleStrategy::None)
-                    && num_rows < PERMUTATION_SHUFFLE_RUN_ROWS;
-            self.sort_by_column(
-                shuffled,
-                SPLIT_ID_COLUMN,
-                memory_limit,
-                ordered_sing
```

**File**: `rust/lancedb/src/dataloader/permutation/split.rs` (modified, +229/-7)
```diff
@@ -579,20 +579,41 @@ impl Splitter {
         }
     }
 
+    /// Returns `true` if this split strategy inherently emits rows in non-decreasing `split_id`
+    /// order from [`Self::apply`].
+    ///
+    /// This classifies the strategy itself (`NoSplit`, `Sequential`, `Random`, and `Bootstrap`
+    /// return `true`; `Hash` and `Calculated` return `false` regardless of weight count).
+    /// Single-split sort elision (including 1-weight `Hash` and single-split post-shuffle) is
+    /// handled separately by the permutation builder.
     pub fn orders_by_split_id(&self) -> bool {
+        // Single-split sort elision is checked via `Self::has_single_split`.
         match &self.strategy {
-            // Bootstrap emits samples grouped split-by-split already (see apply_bootstrap),
+            // NoSplit and Sequential assign split IDs monotonically via `apply_sequential`.
+            // Random shuffles first and then assigns split IDs via `apply_sequential`, so its
+            // output is also ordered by split_id (for both single-run and multi-run shuffles).
+            // Bootstrap emits samples grouped split-by-split already (see `apply_bootstrap`),
             // rather than relying on the shared pipeline's sort-by-split-id step: within-split
             // draw order is meaningful to callers (e.g. a warmup/measured split within one
             // split's stream), and sort stability for ties isn't documented behavior to lean on.
-            SplitStrategy::Hash { .. }
-            | SplitStrategy::Calculated { .. }
-            | SplitStrategy::Bootstrap { .. } => true,
             SplitStrategy::NoSplit
             | SplitStrategy::Sequential { .. }
-            // It may be strange but for random we shuffle and then assign splits so the result is
-            // sorted by split id
-            | SplitStrategy::Random { .. } => false,
+            | SplitStrategy::Random { .. }
+            | SplitStrategy::Bootstrap { .. } => true,
+            SplitStrategy::Hash { .. } | SplitStrategy::Calculated { .. } => false,
+        }
+    }
+
+    /// Returns `true` if every row emitted by [`Self::apply`] is guaranteed to have the same
+    /// `split_id` (`0`), so even a subsequent shuffle cannot disturb `split_id` ordering.
+    pub(crate) fn has_single_split(&self) -> bool {
+        match &self.strategy {
+            SplitStrategy::NoSplit => true,
+            SplitStrategy::Sequential { sizes }
+            | SplitStrategy::Random { sizes, .. }
+            | SplitStrategy::Bootstrap { sizes, .. } => sizes.is_single_split(),
+            SplitStrategy::Hash { split_weights, .. } => split_weights.len() <= 1,
+            SplitStrategy::Calculated { .. } => false,
         }
     }
 
@@ -675,6 +696,14 @@ impl Default for SplitSizes {
 }
 
 impl SplitSizes {
+    pub(crate) fn is_single_split(&self) -> bool {
+        match self {
+            Self::Percentages(percentages) => percentages.len() <= 1,
+            Self::Counts(counts) => counts.len() <= 1,
+            Self::Fixed(num_splits) => *num_splits <= 1,
+        }
+    }
+
     pub fn validate(&self, num_rows: u64) -> Result<()> {
         match self {
             Self::Percentages(percentages) => {
@@ -1575,4 +1604,197 @@ mod tests {
             Err(Error::InvalidInput { .. })
         ));
     }
+
+    #[test]
+    fn test_orders_by_split_id() {
+        let ordered_strategies = vec![
+            SplitStrategy::NoSplit,
+            SplitStrategy::Sequential {
+                sizes: SplitSizes::Fixed(2),
+            },
+            SplitStrategy::Random {
+                seed: Some(42),
+                sizes: SplitSizes::Fixed(2),
+                clump_size: None,
+            },
+            SplitStrategy::Bootstrap {
+                num_samples: 100,
+                sizes: SplitSizes::Fixed(2),
+                seed: Some(42),
+            },
+        ];
+        for strategy in ordered_strategies {
+            let splitter = Splitter::new(TemporaryDirectory::None, strategy);
+            assert!(
+                splitter.orders_by_split_id(),
+                "expected orders_by_split_id() == true for {:?}",
+                splitter.strategy
+            );
+        }
+
+        let unordered_strategies = vec![
+            SplitStrategy::Hash {
+                columns: vec!["value".to_string()],
+                split_weights: vec![1],
+                discard_weight: 0,
+            },
+            SplitStrategy::Hash {
+                columns: vec!["value".to_string()],
+                split_weights: vec![1, 2],
+                discard_weight: 0,
+            },
+            SplitStrategy::Calculated {
+                calculation: "value % 3".to_string(),
+            },
+        ];
+        for strategy in unordered_strategies {
+            let splitter = Splitter::new(TemporaryDirectory::None, strategy);
+            assert!(
+                !splitter.orders_by_split_id(),
+                "expected orde
```

#### Recent Merged Pull Requests:
- **PR #5420** (2026-12-04): ci(rust): cap Linux Cargo build jobs at two (@Xuanwo)
- **PR #5414** (2026-12-03): fix(python): skip null texts when reranking with AnswerDotAI/ColBERT (@AsadullahMaliyawala)
- **PR #5413** (2026-12-03): fix(cli): preserve ring TLS with newer rustls (@Xuanwo)
- **PR #5408** (2026-12-03): fix(python): write pandas.NA as NULL in table.update (@AsadullahMaliyawala)
- **PR #5407** (2026-12-03): fix(dataloader): correct inverted orders_by_split_id and skip single-split sorts (@aldarund)
- **PR #5406** (2026-12-03): fix(python): retain refresh row counts in job previews (@jackye1995)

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

## X. bound reader buffering by bytes instead of batch count

**RULE**:
When implementing operations in `rust/lancedb/src/data/scannable.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lancedb/lancedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c59441b1`: bound reader buffering by bytes instead of batch count. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/lancedb/src/data/scannable.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Byte budget for the blocking-reader bridge.
///
/// Bounds the producer plus the channel queue by bytes, not just by batch
/// count: two very large batches would otherwise pin an unbounded amount of
/// memory. The budget is released when the consumer receives a batch, so one
/// batch may be in flight downstream on top of this limit.
const READER_BUFFER_BYTES: usize = 64 * 1024 * 1024;

struct ByteBudget {
    limit: usize,
    used: std::sync::Mutex<usize>,
    available: std::sync::Condvar,
}

impl ByteBudget {
    fn new(limit: usize) -> Arc<Self> {
        Arc::new(Self {
            limit: limit.max(1),
            used: std::sync::Mutex::new(0),
            available: std::sync::Condvar::new(),
        })
    }

    fn acquire(self: &Arc<Self>, bytes: usize) -> ByteBudgetGuard {
        let oversized = bytes >= self.limit;
        let charge = if oversized { self.limit } else { bytes.max(1) };
        let mut used = self.used.lock().unwrap_or_else(|e| e.into_inner());
        if oversized {
            // A batch larger than the whole budget cannot be admitted alongside
            // anything else: wait for the bridge to drain, then let it through
            // alone 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let (tx, rx) = tokio::sync::mpsc::channel::<crate::Result<RecordBatch>>(2);
                    if tx.blocking_send(batch.map_err(Into::into)).is_err() {
                        return;
                // A panic in the reader must not look like a clean EOF: the
                // write path would otherwise commit a silently truncated input.
                let _ = tx.blocking_send(Err(Error::Runtime {
                    message: "RecordBatchReader panicked while producing a batch".to_string(),
                }));
                if let Some(item) = rx.recv().await {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c59441b1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain G — Architecture Intelligence: Architecture Intelligence: nasiko-labs-nasiko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nasiko-labs-nasiko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T02:03:44.660Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nasiko-labs-nasiko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nasiko-labs-nasiko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T02:03:44.660Z`  
> **Learning ID**: `LEARN-EVO-nasiko-labs-nasiko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nasiko-labs-nasiko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nasiko-labs-nasiko-learnings.md`  
> **Source**: github ([https://github.com/Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko))  
> **Source Version**: `748bd0bb`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T02:03:28.586Z  
> **Learning ID**: `learn-github-nasiko-labs-nasiko`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): Nasiko-Labs/nasiko

> **Canonical Artifact**: `07_PROJECT_LEARNING/nasiko-labs-nasiko-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T02:03:28.388Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Nasiko-Labs/nasiko`
- **Description**: The Open Runtime for AI Agents
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 11827 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agents/assistant-agent/nasiko_state.py`
```
"""Durable agent state over the platform's state API.

An A2A agent normally keeps its tasks in process memory, so a restart loses paused work
and the agent cannot run as more than one replica. This module is a drop-in replacement
that keeps that state in the platform instead.

    from nasiko_state import make_task_store

    handler = DefaultRequestHandler(
        agent_executor=MyExecutor(),
        task_store=make_task_store(),   # was: InMemoryTaskStore()
        agent_card=card,
    )
    app = Starlette(routes=...)
    install_shutdown_hooks(app)         # flush pending writes when the server stops

Configuration comes from the environment the platform injects into the container:

    NASIKO_STATE_URL     base URL of the state API (ends in /api/agent-state). Unset means the
                         platform provides no store, and every factory here returns the
                         in-memory implementation the SDK ships, so the same code runs locally.
    NASIKO_AGENT_TOKEN   this agent's state credential. It is the only one accepted: the MCP
                         gateway token is a different credential and is never used here.

Write guarantee (see NasikoTaskStore): a save that changes ``task.status.state`` is on the
server before ``save()`` returns. Other saves are coalesced to at most one write per
COALESCE_WINDOW_SECONDS per task and written on the next state change, by a background timer,
and by ``aclose()``. Nothing calls ``aclose()`` on its own: ``install_shutdown_hooks(app)`` runs
it when the server shuts down (uvicorn does that on SIGTERM and Ctrl-C), and an atexit hook
covers a normal interpreter exit. A hard crash (SIGKILL, power loss), or a SIGTERM in a process
without those hooks, can lose that window of non-status updates; so can an update the platform
could not take for PENDING_MAX_AGE_SECONDS, which is discarded rather than written late.

Both a2a-sdk majors are supported (0.3.x pydantic tasks and 1.x protobuf tasks). The langgraph
checkpointer needs the optional langgraph-checkpoint package; nothing else does.

This file is vendored: agent images are built from the agent's own directory only, so each
agent keeps a committed copy next to its main module. oss/agents/common is canonical and
oss/agents/common/check_vendored.py fails when a copy drifts.
"""

from __future__ import annotations

import asyncio
import atexit
import base64
import contextlib
import functools
import json
import logging
import os
import random
import signal
import threading
import time
from collections import OrderedDict
from collections.abc import AsyncIterator, Callable, Iterator, Mapping, Sequence
from dataclasses import dataclass, fields
from typing import Any, Generic, TypeVar
from urllib.parse import quote, urlsplit

import httpx
from a2a.server.tasks import InMemoryTaskStore, TaskStore
from a2a.types import Task

try:
    from a2a.types import a2a_pb2 as _a2a_pb2  # a2a-sdk 1.x: tasks are protobuf messages
except ImportError:
    _a2a_pb2 = None  # a2a-sdk 0.3.x: tasks are pydantic models

try:
    from langgraph.checkpoint.base import (
        WRITES_IDX_MAP,
        BaseCheckpointSaver,
        CheckpointTuple,
        get_checkpoint_metadata,
    )

    _LANGGRAPH_AVAILABLE = True
except ImportError:
    # langgraph is optional: only agents that checkpoint with it need the package.
    BaseCheckpointSaver = object  # type: ignore[assignment,misc]
    _LANGGRAPH_AVAILABLE = False

logger = logging.getLogger("nasiko_state")

STATE_URL_ENV = "NASIKO_STATE_URL"
AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN"

CLIENT_NAME = "nasiko_state.py/1"

CONNECT_TIMEOUT_SECONDS = 2.0
READ_TIMEOUT_SECONDS = 10.0
RETRY_ATTEMPTS = 3
RETRY_BACKOFF_SECONDS = 0.2
# A rate-limited (429) request is retried after the Retry-After the server names, waiting at most
# MAX_RETRY_AFTER_SECONDS per attempt and RATE_LIMIT_BUDGET_SECONDS in all before the 429 surfaces.
# The platform's limit is a per-minute window shared by every replica of the agent, so a wait of a
# few seconds is usually enough, and a turn that keeps failing for half a minute should fail.
MAX_RETRY_AFTER_SECONDS = 5.0
RATE_LIMIT_BUDGET_SECONDS = 30.0
# The wait when a 429 names none (or names an HTTP date), and the shortest wait ever taken, so a
# server answering "Retry-After: 0" cannot turn the budget into a busy loop.
RATE_LIMIT_DEFAULT_WAIT_SECONDS = 1.0
RATE_LIMIT_MIN_WAIT_SECONDS = 0.5
# Relative spread of each 429 wait, so replicas limited at the same moment do not retry in step.
RATE_LIMIT_JITTER = 0.2
MAX_PAGE_SIZE = 100
DEFAULT_PAGE_SIZE = 50

# Saves that do not change a task's state are written at most once per window per task.
COALESCE_WINDOW_SECONDS = 0.5
# A deferred write that failed is retried after a delay that doubles per failure, up to this.
DEFERRED_RETRY_MAX_SECONDS = 10.0
# An unwritten update this old is presumed superseded (the task has most likely moved on to
# another replica), so it is discarded instead of being written over whatever is there now.
PENDING_MAX_AGE_SECONDS = 60.0
# Exiting with the platform unreachable must not hang for every pending task.
EXIT_FLUSH_BUDGET_SECONDS = 10.0
# A task id just looked up and not found reads as missing for this long without asking again.
# a2a-sdk 1.x looks a new task's id up several times before the task's first save, and that id is
# one the SDK generated for the request, so no other replica can have created the task meanwhile.
# A task that exists is always read from the server: another replica may have changed it.
ABSENT_CACHE_SECONDS = 2.0
# Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
# version check: having no version to match, that write is unconditional.
MAX_TRACKED_TASKS = 4096
# The status a shell reports for a process ended by SIGTERM; kept when SIGTERM becomes an exit.
SIGTERM_EXIT_STATUS = 128 + signal.SIGTERM

# The order the registration contract spells its capability lists in.
CAPABILITY_ORDER = ("tasks", "kv")
# A startup registration that failed for a reason that may pass (no answer, 5xx, 429) is retried
# in the background after a delay that doubles from the first of these up to the second.
REGISTER_RETRY_FIRST_SECONDS = 1.0
REGISTER_RETRY_MAX_SECONDS = 60.0
REGISTER_THREAD_NAME = "nasiko-state-register"

T = TypeVar("T")


class NasikoStateError(Exception):
    """The state API refused a request or could not be reached.

    ``status`` and ``body`` carry the HTTP answer. Both are None for transport and
    configuration failures, where there was no answer.
    """

    def __init__(self, message: str, *, status: int | None = None, body: str | None = None):
        super().__init__(message)
        self.status = status
        self.body = body


class NasikoStateMalformedRow(NasikoStateError):
    """A stored row cannot be read back as what it claims to be.

    Raised for a task written by the other a2a-sdk major (or not by this module at all), and for a
    damaged record. Never answered with a half-decoded object.
    """


class NasikoStateTooLarge(NasikoStateError):
    """The state API refused a value above its size limit (HTTP 413). Retrying cannot help."""


class NasikoStateConflict(NasikoStateError):
    """An ``If-Match`` precondition failed: another writer changed the row first.

    ``current_version`` is the version the server holds, or None if the body did not say.
    """

    def __init__(self, message: str, *, current_version: int | None, body: str | None = None):
        super().__init__(message, status=412, body=body)
        self.current_version = current_version


@dataclass(frozen=True)
class WriteReceipt:
    """What the server answers to a PUT. Task and KV writes share the three fields."""

    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class TaskRecord:
    """One stored task. ``body`` is the SDK's serialized Task, opaque to the server."""

    task_id: str
    context_id: str | None
    state: str
    body: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class KVRecord:
    """One stored key. ``value`` is opaque JSON."""

    key: str
    value: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class Page(Generic[T]):
    """One page of a listing. ``next_cursor`` is None on the last page."""

    items: list[T]
    next_cursor: str | None


# --- Operations ---------------------------------------------------------------------------------
#
# Each state API call is described once, as data, and executed by the sync or the async client
# method. That keeps request building, status handling and parsing in a single place.

_UNSET: Any = object()


@dataclass(frozen=True)
class _Operation:
    """One state API call: how to send it and how to read the answer."""

    method: str
    path: str
    parse: Callable[[httpx.Response], Any]
    ok_status: int = 200
    params: Mapping[str, str | int | None] | None = None
    json: Any = _UNSET
    if_match: int | None = None
    # A write names the capability it needs registered; reads leave it None.
    capability: str | None = None
    # What a 404 means. Left unset, a 404 is an error like any other status.
    when_missing: Any = _UNSET
    # time.monotonic() by which the call, retries included, must be over. None means no deadline.
    deadline: float | None = None

    def request_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"method": self.method, "url": self.path}
        if self.params:
            kwargs["params"] = {key: value for key, value in self.params.items() if value is not None}
        if self.json is not _UNSET:
            kwargs["json"] = self.json
        if self.if_match is not None:
            kwargs["headers"] = {"If-Match": str(self.if_match)}
        if self.deadline is not None:
            kwargs["timeout"] = min(self.seconds_left(), READ_TIMEOUT_SECONDS)
        return kwargs

    def seconds_left(self) -> 
```

### Core Architecture Module: `agents/claude-sdk/src/nasiko_state.py`
```
"""Durable agent state over the platform's state API.

An A2A agent normally keeps its tasks in process memory, so a restart loses paused work
and the agent cannot run as more than one replica. This module is a drop-in replacement
that keeps that state in the platform instead.

    from nasiko_state import make_task_store

    handler = DefaultRequestHandler(
        agent_executor=MyExecutor(),
        task_store=make_task_store(),   # was: InMemoryTaskStore()
        agent_card=card,
    )
    app = Starlette(routes=...)
    install_shutdown_hooks(app)         # flush pending writes when the server stops

Configuration comes from the environment the platform injects into the container:

    NASIKO_STATE_URL     base URL of the state API (ends in /api/agent-state). Unset means the
                         platform provides no store, and every factory here returns the
                         in-memory implementation the SDK ships, so the same code runs locally.
    NASIKO_AGENT_TOKEN   this agent's state credential. It is the only one accepted: the MCP
                         gateway token is a different credential and is never used here.

Write guarantee (see NasikoTaskStore): a save that changes ``task.status.state`` is on the
server before ``save()`` returns. Other saves are coalesced to at most one write per
COALESCE_WINDOW_SECONDS per task and written on the next state change, by a background timer,
and by ``aclose()``. Nothing calls ``aclose()`` on its own: ``install_shutdown_hooks(app)`` runs
it when the server shuts down (uvicorn does that on SIGTERM and Ctrl-C), and an atexit hook
covers a normal interpreter exit. A hard crash (SIGKILL, power loss), or a SIGTERM in a process
without those hooks, can lose that window of non-status updates; so can an update the platform
could not take for PENDING_MAX_AGE_SECONDS, which is discarded rather than written late.

Both a2a-sdk majors are supported (0.3.x pydantic tasks and 1.x protobuf tasks). The langgraph
checkpointer needs the optional langgraph-checkpoint package; nothing else does.

This file is vendored: agent images are built from the agent's own directory only, so each
agent keeps a committed copy next to its main module. oss/agents/common is canonical and
oss/agents/common/check_vendored.py fails when a copy drifts.
"""

from __future__ import annotations

import asyncio
import atexit
import base64
import contextlib
import functools
import json
import logging
import os
import random
import signal
import threading
import time
from collections import OrderedDict
from collections.abc import AsyncIterator, Callable, Iterator, Mapping, Sequence
from dataclasses import dataclass, fields
from typing import Any, Generic, TypeVar
from urllib.parse import quote, urlsplit

import httpx
from a2a.server.tasks import InMemoryTaskStore, TaskStore
from a2a.types import Task

try:
    from a2a.types import a2a_pb2 as _a2a_pb2  # a2a-sdk 1.x: tasks are protobuf messages
except ImportError:
    _a2a_pb2 = None  # a2a-sdk 0.3.x: tasks are pydantic models

try:
    from langgraph.checkpoint.base import (
        WRITES_IDX_MAP,
        BaseCheckpointSaver,
        CheckpointTuple,
        get_checkpoint_metadata,
    )

    _LANGGRAPH_AVAILABLE = True
except ImportError:
    # langgraph is optional: only agents that checkpoint with it need the package.
    BaseCheckpointSaver = object  # type: ignore[assignment,misc]
    _LANGGRAPH_AVAILABLE = False

logger = logging.getLogger("nasiko_state")

STATE_URL_ENV = "NASIKO_STATE_URL"
AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN"

CLIENT_NAME = "nasiko_state.py/1"

CONNECT_TIMEOUT_SECONDS = 2.0
READ_TIMEOUT_SECONDS = 10.0
RETRY_ATTEMPTS = 3
RETRY_BACKOFF_SECONDS = 0.2
# A rate-limited (429) request is retried after the Retry-After the server names, waiting at most
# MAX_RETRY_AFTER_SECONDS per attempt and RATE_LIMIT_BUDGET_SECONDS in all before the 429 surfaces.
# The platform's limit is a per-minute window shared by every replica of the agent, so a wait of a
# few seconds is usually enough, and a turn that keeps failing for half a minute should fail.
MAX_RETRY_AFTER_SECONDS = 5.0
RATE_LIMIT_BUDGET_SECONDS = 30.0
# The wait when a 429 names none (or names an HTTP date), and the shortest wait ever taken, so a
# server answering "Retry-After: 0" cannot turn the budget into a busy loop.
RATE_LIMIT_DEFAULT_WAIT_SECONDS = 1.0
RATE_LIMIT_MIN_WAIT_SECONDS = 0.5
# Relative spread of each 429 wait, so replicas limited at the same moment do not retry in step.
RATE_LIMIT_JITTER = 0.2
MAX_PAGE_SIZE = 100
DEFAULT_PAGE_SIZE = 50

# Saves that do not change a task's state are written at most once per window per task.
COALESCE_WINDOW_SECONDS = 0.5
# A deferred write that failed is retried after a delay that doubles per failure, up to this.
DEFERRED_RETRY_MAX_SECONDS = 10.0
# An unwritten update this old is presumed superseded (the task has most likely moved on to
# another replica), so it is discarded instead of being written over whatever is there now.
PENDING_MAX_AGE_SECONDS = 60.0
# Exiting with the platform unreachable must not hang for every pending task.
EXIT_FLUSH_BUDGET_SECONDS = 10.0
# A task id just looked up and not found reads as missing for this long without asking again.
# a2a-sdk 1.x looks a new task's id up several times before the task's first save, and that id is
# one the SDK generated for the request, so no other replica can have created the task meanwhile.
# A task that exists is always read from the server: another replica may have changed it.
ABSENT_CACHE_SECONDS = 2.0
# Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
# version check: having no version to match, that write is unconditional.
MAX_TRACKED_TASKS = 4096
# The status a shell reports for a process ended by SIGTERM; kept when SIGTERM becomes an exit.
SIGTERM_EXIT_STATUS = 128 + signal.SIGTERM

# The order the registration contract spells its capability lists in.
CAPABILITY_ORDER = ("tasks", "kv")
# A startup registration that failed for a reason that may pass (no answer, 5xx, 429) is retried
# in the background after a delay that doubles from the first of these up to the second.
REGISTER_RETRY_FIRST_SECONDS = 1.0
REGISTER_RETRY_MAX_SECONDS = 60.0
REGISTER_THREAD_NAME = "nasiko-state-register"

T = TypeVar("T")


class NasikoStateError(Exception):
    """The state API refused a request or could not be reached.

    ``status`` and ``body`` carry the HTTP answer. Both are None for transport and
    configuration failures, where there was no answer.
    """

    def __init__(self, message: str, *, status: int | None = None, body: str | None = None):
        super().__init__(message)
        self.status = status
        self.body = body


class NasikoStateMalformedRow(NasikoStateError):
    """A stored row cannot be read back as what it claims to be.

    Raised for a task written by the other a2a-sdk major (or not by this module at all), and for a
    damaged record. Never answered with a half-decoded object.
    """


class NasikoStateTooLarge(NasikoStateError):
    """The state API refused a value above its size limit (HTTP 413). Retrying cannot help."""


class NasikoStateConflict(NasikoStateError):
    """An ``If-Match`` precondition failed: another writer changed the row first.

    ``current_version`` is the version the server holds, or None if the body did not say.
    """

    def __init__(self, message: str, *, current_version: int | None, body: str | None = None):
        super().__init__(message, status=412, body=body)
        self.current_version = current_version


@dataclass(frozen=True)
class WriteReceipt:
    """What the server answers to a PUT. Task and KV writes share the three fields."""

    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class TaskRecord:
    """One stored task. ``body`` is the SDK's serialized Task, opaque to the server."""

    task_id: str
    context_id: str | None
    state: str
    body: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class KVRecord:
    """One stored key. ``value`` is opaque JSON."""

    key: str
    value: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class Page(Generic[T]):
    """One page of a listing. ``next_cursor`` is None on the last page."""

    items: list[T]
    next_cursor: str | None


# --- Operations ---------------------------------------------------------------------------------
#
# Each state API call is described once, as data, and executed by the sync or the async client
# method. That keeps request building, status handling and parsing in a single place.

_UNSET: Any = object()


@dataclass(frozen=True)
class _Operation:
    """One state API call: how to send it and how to read the answer."""

    method: str
    path: str
    parse: Callable[[httpx.Response], Any]
    ok_status: int = 200
    params: Mapping[str, str | int | None] | None = None
    json: Any = _UNSET
    if_match: int | None = None
    # A write names the capability it needs registered; reads leave it None.
    capability: str | None = None
    # What a 404 means. Left unset, a 404 is an error like any other status.
    when_missing: Any = _UNSET
    # time.monotonic() by which the call, retries included, must be over. None means no deadline.
    deadline: float | None = None

    def request_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"method": self.method, "url": self.path}
        if self.params:
            kwargs["params"] = {key: value for key, value in self.params.items() if value is not None}
        if self.json is not _UNSET:
            kwargs["json"] = self.json
        if self.if_match is not None:
            kwargs["headers"] = {"If-Match": str(self.if_match)}
        if self.deadline is not None:
            kwargs["timeout"] = min(self.seconds_left(), READ_TIMEOUT_SECONDS)
        return kwargs

    def seconds_left(self) -> 
```

### Core Architecture Module: `agents/common/js/nasiko-state/src/client.js`
```
/**
 * Typed client for the platform's state API (see oss/agents/common/nasiko_state.py for the
 * Python twin). One method per endpoint; failures raise the typed errors from errors.js.
 *
 * Connection errors and 5xx answers are retried (RETRY_ATTEMPTS attempts in total, exponential
 * backoff) because every call is idempotent; so is a 429, after the Retry-After it names when
 * that is at most MAX_RETRY_AFTER_SECONDS. Other 4xx answers never are. A conditional write whose
 * outcome is unknown (the request went out and no answer came back) is not repeated: it would
 * conflict with its own first attempt.
 *
 * The first write of each kind (tasks, kv) registers the agent with the platform, once.
 */

import {
  NasikoStateConflict,
  NasikoStateError,
  NasikoStateNotFound,
  NasikoStateRateLimited,
  NasikoStateTooLarge,
  NasikoStateUnauthorized,
} from "./errors.js";

export const STATE_URL_ENV = "NASIKO_STATE_URL";
export const AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN";
export const CLIENT_NAME = "nasiko-state.js/1";

export const RETRY_ATTEMPTS = 3;
export const RETRY_BACKOFF_MS = 200;
export const REQUEST_TIMEOUT_MS = 10_000;
// The longest Retry-After a rate-limited request waits out; a longer one surfaces the 429.
export const MAX_RETRY_AFTER_SECONDS = 5;
export const MAX_PAGE_SIZE = 100;

// The order the registration contract spells its capability lists in.
const CAPABILITY_ORDER = ["tasks", "kv"];

// Failures that happen before the request is sent, so repeating a conditional write is safe.
const BEFORE_SEND_CODES = new Set(["ECONNREFUSED", "ENOTFOUND", "EAI_AGAIN", "UND_ERR_CONNECT_TIMEOUT"]);

/**
 * Escape everything but unreserved characters, so '/', ':' and '%' in an id stay inert. Matches
 * the Python store's encoding, which both use for URL segments and composite keys.
 * @param {string} value
 */
export function percentEncode(value) {
  return encodeURIComponent(value).replace(/[!'()*]/g, (c) => "%" + c.charCodeAt(0).toString(16).toUpperCase());
}

/**
 * @typedef {{version: number, updatedAt: string, expiresAt: string}} WriteReceipt
 * @typedef {{taskId: string, contextId: string | null, state: string, body: any, version: number,
 *   updatedAt: string, expiresAt: string}} TaskRecord
 * @typedef {{key: string, value: any, version: number, updatedAt: string, expiresAt: string}} KVRecord
 * @template T
 * @typedef {{items: T[], nextCursor: string | null}} Page
 */

export class NasikoStateClient {
  #baseUrl;
  #headers;
  #clientName;
  #fetch;
  #retryBackoffMs;
  #requestTimeoutMs;
  #registered = new Set();
  #registering = Promise.resolve();

  /**
   * @param {string} baseUrl base URL of the state API (ends in /api/agent-state)
   * @param {string} token this agent's state credential
   * @param {{clientName?: string, fetch?: typeof fetch, retryBackoffMs?: number,
   *   requestTimeoutMs?: number}} [options]
   */
  constructor(baseUrl, token, options = {}) {
    if (!/^https?:\/\/[^/]/.test(baseUrl)) {
      throw new NasikoStateError(`${STATE_URL_ENV} must be an http(s) URL, got ${JSON.stringify(baseUrl)}`);
    }
    if (!token) throw new NasikoStateError("the state API needs an agent token and none was given");
    this.#baseUrl = baseUrl.replace(/\/+$/, "");
    this.#clientName = options.clientName ?? CLIENT_NAME;
    this.#headers = { Authorization: `Bearer ${token}`, "User-Agent": this.#clientName };
    this.#fetch = options.fetch ?? globalThis.fetch;
    this.#retryBackoffMs = options.retryBackoffMs ?? RETRY_BACKOFF_MS;
    this.#requestTimeoutMs = options.requestTimeoutMs ?? REQUEST_TIMEOUT_MS;
  }

  /**
   * Build a client from the platform's environment, or null when it provides no state API.
   * @param {Record<string, string | undefined>} [env]
   * @returns {NasikoStateClient | null}
   */
  static fromEnv(env = process.env) {
    const url = (env[STATE_URL_ENV] ?? "").trim();
    if (!url) return null;
    const token = (env[AGENT_TOKEN_ENV] ?? "").trim();
    if (!token) {
      throw new NasikoStateError(
        `${STATE_URL_ENV} is set but ${AGENT_TOKEN_ENV} is empty or missing: the state API needs ` +
          `this agent's state credential, which the platform injects as ${AGENT_TOKEN_ENV}`,
      );
    }
    return new NasikoStateClient(url, token);
  }

  toString() {
    return `NasikoStateClient(${this.#baseUrl})`;
  }

  // --- registration -------------------------------------------------------------------------

  /**
   * Tell the platform which kinds of state this agent keeps. Writes do this on their own.
   * @param {string[]} capabilities
   * @param {string} [clientName]
   */
  async register(capabilities, clientName) {
    await this.#request("POST", "/register", {
      json: { capabilities: [...capabilities], client: clientName ?? this.#clientName },
      okStatus: 204,
    });
    for (const capability of capabilities) this.#registered.add(capability);
  }

  // --- tasks --------------------------------------------------------------------------------

  /**
   * Create or replace a task.
   * @param {string} taskId
   * @param {{contextId: string | null, state: string, body: any, ifMatch?: number | null}} fields
   * @returns {Promise<WriteReceipt>}
   */
  async putTask(taskId, { contextId, state, body, ifMatch = null }) {
    await this.#ensureRegistered("tasks");
    const data = await this.#request("PUT", `/tasks/${percentEncode(taskId)}`, {
      json: { context_id: contextId, state, body },
      ifMatch,
    });
    return receiptFrom(data);
  }

  /** @returns {Promise<TaskRecord | null>} */
  async getTask(taskId) {
    const data = await this.#request("GET", `/tasks/${percentEncode(taskId)}`, { whenMissing: null });
    return data === null ? null : taskRecordFrom(data);
  }

  /** Delete a task. False means there was no such task. */
  async deleteTask(taskId, { ifMatch = null } = {}) {
    await this.#ensureRegistered("tasks");
    return this.#delete(`/tasks/${percentEncode(taskId)}`, ifMatch);
  }

  /**
   * @param {{contextId?: string | null, state?: string | null, limit?: number, cursor?: string | null}} [filters]
   * @returns {Promise<Page<TaskRecord>>}
   */
  async listTasks({ contextId, state, limit, cursor } = {}) {
    const data = await this.#request("GET", "/tasks", {
      query: { context_id: contextId, state, limit, cursor },
    });
    return pageFrom(data, taskRecordFrom);
  }

  // --- key-value ----------------------------------------------------------------------------

  /**
   * @param {string} key
   * @param {any} value opaque JSON
   * @param {{ifMatch?: number | null}} [options]
   * @returns {Promise<WriteReceipt>}
   */
  async putKv(key, value, { ifMatch = null } = {}) {
    await this.#ensureRegistered("kv");
    const data = await this.#request("PUT", `/kv/${percentEncode(key)}`, { json: { value }, ifMatch });
    return receiptFrom(data);
  }

  /** @returns {Promise<KVRecord | null>} */
  async getKv(key) {
    const data = await this.#request("GET", `/kv/${percentEncode(key)}`, { whenMissing: null });
    return data === null ? null : kvRecordFrom(data);
  }

  /** Delete a key. False means there was no such key. */
  async deleteKv(key, { ifMatch = null } = {}) {
    await this.#ensureRegistered("kv");
    return this.#delete(`/kv/${percentEncode(key)}`, ifMatch);
  }

  /**
   * @param {{prefix?: string | null, limit?: number, cursor?: string | null}} [filters]
   * @returns {Promise<Page<KVRecord>>}
   */
  async listKv({ prefix, limit, cursor } = {}) {
    const data = await this.#request("GET", "/kv", { query: { prefix, limit, cursor } });
    return pageFrom(data, kvRecordFrom);
  }

  // --- execution ----------------------------------------------------------------------------

  async #delete(path, ifMatch) {
    const answer = await this.#request("DELETE", path, { ifMatch, okStatus: 204, whenMissing: false });
    return answer !== false;
  }

  /** Registers on the first write of a kind; concurrent first writes share one registration. */
  async #ensureRegistered(capability) {
    if (this.#registered.has(capability)) return;
    const registration = this.#registering.then(async () => {
      if (this.#registered.has(capability)) return;
      await this.register(this.#capabilitiesWith(capability));
    });
    // The chain must survive a failed registration, or every later write would reject with it.
    this.#registering = registration.catch(() => {});
    await registration;
  }

  #capabilitiesWith(capability) {
    const wanted = new Set([...this.#registered, capability]);
    const known = CAPABILITY_ORDER.filter((name) => wanted.has(name));
    return [...known, ...[...wanted].filter((name) => !CAPABILITY_ORDER.includes(name)).sort()];
  }

  /**
   * Send one request with retries and interpret the answer.
   * @returns {Promise<any>} the parsed JSON body, null for a 204, or `whenMissing` on a 404
   */
  async #request(method, path, { json, query, ifMatch = null, okStatus = 200, whenMissing } = {}) {
    const url = this.#baseUrl + path + queryString(query);
    const init = { method, headers: this.#requestHeaders(json !== undefined, ifMatch) };
    if (json !== undefined) init.body = JSON.stringify(json);
    const description = `state API ${method} ${path}`;

    for (let attempt = 1; ; attempt++) {
      const outcome = await this.#attempt(url, init);
      const delayMs = this.#retryDelayMs(attempt, outcome, ifMatch !== null);
      if (delayMs !== null) {
        if (delayMs > 0) await sleep(delayMs);
        continue;
      }
      if (outcome.error) {
        throw new NasikoStateError(`${description} request failed: ${outcome.error.message}`, {
          cause: outcome.error,
        });
      }
      return await interpret(outcome.response, description, okStatus, whenMissing);
    }
  }

  #requestHeaders(hasBody, ifMatch) {
    const headers = { ...this.#headers };
    if (hasBody) headers["Content-Type"] = "application/json";
    if (ifMatch !== null) headers["If-Mat
```

### Core Architecture Module: `agents/common/js/nasiko-state/src/errors.js`
```
/**
 * Errors raised by the state client and stores. Every failure is a NasikoStateError; the
 * subclasses name the answers a caller can act on. Nothing falls back silently.
 */

export class NasikoStateError extends Error {
  /**
   * @param {string} message
   * @param {{status?: number | null, body?: string | null, cause?: unknown}} [details]
   *   `status` and `body` carry the HTTP answer; both are null for transport and configuration
   *   failures, where there was no answer.
   */
  constructor(message, { status = null, body = null, cause } = {}) {
    super(message, cause === undefined ? undefined : { cause });
    this.name = new.target.name;
    this.status = status;
    this.body = body;
  }
}

/** 401: the agent token is missing, unknown, or not a state-scoped credential. */
export class NasikoStateUnauthorized extends NasikoStateError {}

/** 404 on an operation that has no "missing" result (reads and deletes return null / false). */
export class NasikoStateNotFound extends NasikoStateError {}

/** 412: an If-Match precondition failed because another writer changed the row first. */
export class NasikoStateConflict extends NasikoStateError {
  /**
   * @param {string} message
   * @param {{currentVersion: number | null, body?: string | null}} details
   */
  constructor(message, { currentVersion, body = null }) {
    super(message, { status: 412, body });
    /** The version the server holds, or null if its answer did not say. */
    this.currentVersion = currentVersion;
  }
}

/** 413: a value above the platform's size limit. Retrying cannot help. */
export class NasikoStateTooLarge extends NasikoStateError {}

/** 429: over the per-agent request rate and not worth waiting out. */
export class NasikoStateRateLimited extends NasikoStateError {
  /**
   * @param {string} message
   * @param {{retryAfterSeconds: number | null, body?: string | null}} details
   */
  constructor(message, { retryAfterSeconds, body = null }) {
    super(message, { status: 429, body });
    this.retryAfterSeconds = retryAfterSeconds;
  }
}

/**
 * A stored row cannot be read back as what it claims to be: written by the other a2a SDK major,
 * not by a Nasiko store at all, or damaged. Never answered with a half-decoded object.
 */
export class NasikoStateMalformedRow extends NasikoStateError {}

/** Whether the same request could succeed later: no answer at all, or a server-side failure. */
export function isTransient(error) {
  return error instanceof NasikoStateError && (error.status === null || error.status >= 500);
}

```

### Core Architecture Module: `agents/common/js/nasiko-state/src/index.js`
```
/**
 * Durable agent state over the Nasiko platform's state API.
 *
 *   import { taskStoreFromEnv, installShutdownHooks } from "nasiko-state";
 *
 *   const handler = new DefaultRequestHandler(card, taskStoreFromEnv(), executor);
 *   installShutdownHooks(); // flush pending writes on SIGTERM / SIGINT
 *
 * Configuration comes from the environment the platform injects: NASIKO_STATE_URL (base URL of
 * the state API) and NASIKO_AGENT_TOKEN (this agent's state credential, the only one accepted).
 * With NASIKO_STATE_URL unset every factory returns the SDK's in-memory implementation.
 */

export * from "./errors.js";
export {
  AGENT_TOKEN_ENV,
  CLIENT_NAME,
  MAX_PAGE_SIZE,
  NasikoStateClient,
  STATE_URL_ENV,
  percentEncode,
} from "./client.js";
export {
  COALESCE_WINDOW_MS,
  PENDING_MAX_AGE_MS,
  NasikoTaskStore,
  TASK_FORMAT,
  closeOpenTaskStores,
  decodeStoredTask,
  encodeStoredTask,
  installShutdownHooks,
  stateName,
  taskStoreFromEnv,
} from "./task-store.js";

```

### Core Architecture Module: `agents/common/js/nasiko-state/src/task-store.js`
```
/**
 * An a2a-js TaskStore that keeps tasks in the platform's state API. Port of NasikoTaskStore in
 * oss/agents/common/nasiko_state.py; the two read each other's rows.
 *
 * Written against @a2a-js/sdk 1.3.0, whose TaskStore is `save(task, context)`,
 * `load(taskId, context)` and `list(params, context)`. Tasks are protobuf-shaped there, and are
 * stored as their proto3 JSON, tagged with the format that wrote them:
 * `{"format": "a2a-1", "task": ...}`. The 0.3.x SDK is not supported: a row of another format is
 * refused with NasikoStateMalformedRow rather than half-decoded.
 *
 * Write guarantee: a save that changes `task.status.state` is on the server before `save()`
 * resolves. Other saves are coalesced to at most one write per COALESCE_WINDOW_MS per task and
 * written on the next state change, by a timer, and by `close()`. A hard crash can lose that
 * window of non-status updates; an update the platform could not take for PENDING_MAX_AGE_MS is
 * discarded rather than written late. Errors reject; nothing is swallowed.
 *
 * Replicas: every write is conditional on the version this process last saw of the task
 * (If-Match). A state change that loses raises NasikoStateConflict; a coalesced update that loses
 * is dropped (logged). Either way the store re-reads, and `load()` returns the other writer's row.
 *
 * Tasks are scoped to the agent, not to an end user: the SDK's per-user owner resolution (the
 * `context` argument) does not apply.
 */

import { Task, TaskState, taskStateToJSON } from "@a2a-js/sdk";
import { InMemoryTaskStore } from "@a2a-js/sdk/server";

import { NasikoStateClient } from "./client.js";
import {
  NasikoStateConflict,
  NasikoStateError,
  NasikoStateMalformedRow,
  isTransient,
} from "./errors.js";

export const TASK_FORMAT = "a2a-1";
export const COALESCE_WINDOW_MS = 500;
// A deferred write that failed is retried after a delay that doubles per failure, up to this.
export const DEFERRED_RETRY_MAX_MS = 10_000;
// An unwritten update this old is presumed superseded (the task has most likely moved to another
// replica), so it is discarded instead of being written over whatever is there now.
export const PENDING_MAX_AGE_MS = 60_000;
// Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
// version check: having no version to match, that write is unconditional.
export const MAX_TRACKED_TASKS = 4096;
export const DEFAULT_PAGE_SIZE = 50;

/** Durable stores this process opened and has not closed: what closeOpenTaskStores closes. */
const openStores = new Set();

// --- format ---------------------------------------------------------------------------------------

/** 'TASK_STATE_INPUT_REQUIRED' -> 'input-required', the vocabulary the state column uses. */
export function stateName(state) {
  const name = taskStateToJSON(state).replace(/^TASK_STATE_/, "").toLowerCase().replaceAll("_", "-");
  return name === "unspecified" || name === "unrecognized" ? "unknown" : name;
}

/** The body written to the state API: the task as proto3 JSON, tagged with its format. */
export function encodeStoredTask(task) {
  // Through JSON, so the snapshot is plain data that shares nothing with the SDK's live object.
  return JSON.parse(JSON.stringify({ format: TASK_FORMAT, task: Task.toJSON(task) }));
}

export function decodeStoredTask(body, taskId) {
  const storedFormat = body !== null && typeof body === "object" ? body.format : undefined;
  if (storedFormat !== TASK_FORMAT || !("task" in body)) {
    throw new NasikoStateMalformedRow(
      `stored task ${JSON.stringify(taskId)} is in format ${JSON.stringify(storedFormat)}, and this ` +
        `store reads ${JSON.stringify(TASK_FORMAT)} only`,
    );
  }
  let task;
  try {
    task = Task.fromJSON(body.task);
  } catch (cause) {
    throw new NasikoStateMalformedRow(`stored task ${JSON.stringify(taskId)} cannot be decoded: ${cause.message}`, {
      cause,
    });
  }
  // fromJSON turns {} into an empty task rather than failing, so check the identity too.
  if (task.id !== taskId) {
    throw new NasikoStateMalformedRow(
      `stored task ${JSON.stringify(taskId)} holds a body for task ${JSON.stringify(task.id)}`,
    );
  }
  return task;
}

function snapshotOf(task) {
  return {
    taskId: task.id,
    contextId: task.contextId || null,
    state: task.status ? stateName(task.status.state) : "unknown",
    body: encodeStoredTask(task),
    savedAt: Date.now(),
  };
}

const isStale = (snapshot) => Date.now() - snapshot.savedAt > PENDING_MAX_AGE_MS;

// --- per-task bookkeeping -------------------------------------------------------------------------

/** Runs one async function at a time, in call order. */
class Mutex {
  #tail = Promise.resolve();

  isLocked = false;

  runExclusive(fn) {
    const result = this.#tail.then(async () => {
      this.isLocked = true;
      try {
        return await fn();
      } finally {
        this.isLocked = false;
      }
    });
    this.#tail = result.catch(() => {});
    return result;
  }
}

/** Write-coalescing and concurrency bookkeeping for one task. */
class TaskSlot {
  constructor(taskId) {
    this.taskId = taskId;
    /** The newest snapshot the server has not confirmed yet. */
    this.pending = null;
    /** The row's version as this process last saw it. Every write is conditional on it. */
    this.version = null;
    /** State of the newest snapshot sent or read; a save in any other state is written through. */
    this.state = null;
    this.lastWriteStarted = Number.NEGATIVE_INFINITY;
    /** Consecutive failed writes; spaces out the background retries. */
    this.failedWrites = 0;
    this.timer = null;
    /** One write per task at a time, so an older snapshot cannot land after a newer one. */
    this.lock = new Mutex();
  }

  isIdle() {
    return this.pending === null && this.timer === null && !this.lock.isLocked;
  }
}

// --- the store ------------------------------------------------------------------------------------

export class NasikoTaskStore {
  #client;
  #windowMs;
  #logger;
  /** @type {Map<string, TaskSlot>} insertion order is recency order */
  #slots = new Map();

  /**
   * @param {NasikoStateClient} client
   * @param {{coalesceWindowMs?: number, logger?: Pick<Console, "warn" | "error">}} [options]
   */
  constructor(client, { coalesceWindowMs = COALESCE_WINDOW_MS, logger = console } = {}) {
    this.#client = client;
    this.#windowMs = coalesceWindowMs;
    this.#logger = logger;
    openStores.add(this);
  }

  /** @param {import("@a2a-js/sdk").Task} task */
  async save(task, _context) {
    const snapshot = snapshotOf(task);
    const slot = this.#slot(snapshot.taskId);
    slot.pending = snapshot;
    if (snapshot.state === slot.state) {
      this.#scheduleFlush(slot);
      return;
    }
    slot.state = snapshot.state;
    try {
      await this.#writePending(slot);
    } catch (error) {
      // The state change is still owed; retry it rather than wait for a save that may never come.
      if (isTransient(error)) this.#scheduleFlush(slot);
      throw error;
    }
  }

  async load(taskId, _context) {
    const slot = this.#slot(taskId);
    // Under the slot's lock, so a write in flight cannot be mistaken for another writer's.
    return slot.lock.runExclusive(async () => {
      const record = await this.#client.getTask(taskId);
      return this.#newestOf(slot, record);
    });
  }

  async delete(taskId, _context) {
    const slot = this.#slot(taskId);
    await slot.lock.runExclusive(async () => {
      slot.pending = null; // an unwritten snapshot must not bring the task back
      await this.#client.deleteTask(taskId);
    });
    if (this.#slots.get(taskId) === slot) this.#slots.delete(taskId);
  }

  /**
   * tasks/list, served by the server; it can lag by one coalescing window. totalSize is unknown
   * and reported as 0 (the state API gives no totals). statusTimestampAfter is inclusive (>=),
   * like the Python store and unlike the SDK's in-memory store.
   */
  async list(params, _context) {
    const limit = params.pageSize || DEFAULT_PAGE_SIZE;
    const page = await this.#client.listTasks({
      contextId: params.contextId || null,
      state: params.status ? stateName(params.status) : null,
      limit,
      cursor: params.pageToken || null,
    });
    const tasks = page.items
      .map((record) => decodeStoredTask(record.body, record.taskId))
      .filter((task) => statusChangedSince(task, params.statusTimestampAfter))
      .map((task) => shaped(task, params));
    // totalSize stays 0: the state API reports no totals, and this page's size would be a wrong one.
    return { tasks, nextPageToken: page.nextCursor ?? "", pageSize: tasks.length, totalSize: 0 };
  }

  /** Write everything pending, stop the timers. Rejects with the first failure, after trying all. */
  async close() {
    openStores.delete(this);
    for (const slot of this.#slots.values()) this.#clearTimer(slot);
    const owed = [...this.#slots.values()].filter((slot) => this.#owesAWrite(slot));
    const outcomes = await Promise.allSettled(owed.map((slot) => this.#writePending(slot)));
    const failures = [];
    outcomes.forEach((outcome, i) => {
      if (outcome.status === "fulfilled") return;
      if (outcome.reason instanceof NasikoStateConflict) this.#logSuperseded(owed[i], outcome.reason);
      else failures.push(outcome.reason);
    });
    for (const failure of failures.slice(1)) {
      this.#logger.error(`a pending task write could not be flushed on close: ${failure.message}`);
    }
    if (failures.length > 0) throw failures[0];
  }

  // --- writing ----------------------------------------------------------------------------------

  #writePending(slot) {
    return slot.lock.runExclusive(async () => {
      const snapshot = slot.pending;
      if (snapshot === null) return; // a newer write already carried it
      slot.lastWriteStarted = Date.now();
      let receipt;
      try {
        receipt 
```

### Core Architecture Module: `agents/common/nasiko_state.py`
```
"""Durable agent state over the platform's state API.

An A2A agent normally keeps its tasks in process memory, so a restart loses paused work
and the agent cannot run as more than one replica. This module is a drop-in replacement
that keeps that state in the platform instead.

    from nasiko_state import make_task_store

    handler = DefaultRequestHandler(
        agent_executor=MyExecutor(),
        task_store=make_task_store(),   # was: InMemoryTaskStore()
        agent_card=card,
    )
    app = Starlette(routes=...)
    install_shutdown_hooks(app)         # flush pending writes when the server stops

Configuration comes from the environment the platform injects into the container:

    NASIKO_STATE_URL     base URL of the state API (ends in /api/agent-state). Unset means the
                         platform provides no store, and every factory here returns the
                         in-memory implementation the SDK ships, so the same code runs locally.
    NASIKO_AGENT_TOKEN   this agent's state credential. It is the only one accepted: the MCP
                         gateway token is a different credential and is never used here.

Write guarantee (see NasikoTaskStore): a save that changes ``task.status.state`` is on the
server before ``save()`` returns. Other saves are coalesced to at most one write per
COALESCE_WINDOW_SECONDS per task and written on the next state change, by a background timer,
and by ``aclose()``. Nothing calls ``aclose()`` on its own: ``install_shutdown_hooks(app)`` runs
it when the server shuts down (uvicorn does that on SIGTERM and Ctrl-C), and an atexit hook
covers a normal interpreter exit. A hard crash (SIGKILL, power loss), or a SIGTERM in a process
without those hooks, can lose that window of non-status updates; so can an update the platform
could not take for PENDING_MAX_AGE_SECONDS, which is discarded rather than written late.

Both a2a-sdk majors are supported (0.3.x pydantic tasks and 1.x protobuf tasks). The langgraph
checkpointer needs the optional langgraph-checkpoint package; nothing else does.

This file is vendored: agent images are built from the agent's own directory only, so each
agent keeps a committed copy next to its main module. oss/agents/common is canonical and
oss/agents/common/check_vendored.py fails when a copy drifts.
"""

from __future__ import annotations

import asyncio
import atexit
import base64
import contextlib
import functools
import json
import logging
import os
import random
import signal
import threading
import time
from collections import OrderedDict
from collections.abc import AsyncIterator, Callable, Iterator, Mapping, Sequence
from dataclasses import dataclass, fields
from typing import Any, Generic, TypeVar
from urllib.parse import quote, urlsplit

import httpx
from a2a.server.tasks import InMemoryTaskStore, TaskStore
from a2a.types import Task

try:
    from a2a.types import a2a_pb2 as _a2a_pb2  # a2a-sdk 1.x: tasks are protobuf messages
except ImportError:
    _a2a_pb2 = None  # a2a-sdk 0.3.x: tasks are pydantic models

try:
    from langgraph.checkpoint.base import (
        WRITES_IDX_MAP,
        BaseCheckpointSaver,
        CheckpointTuple,
        get_checkpoint_metadata,
    )

    _LANGGRAPH_AVAILABLE = True
except ImportError:
    # langgraph is optional: only agents that checkpoint with it need the package.
    BaseCheckpointSaver = object  # type: ignore[assignment,misc]
    _LANGGRAPH_AVAILABLE = False

logger = logging.getLogger("nasiko_state")

STATE_URL_ENV = "NASIKO_STATE_URL"
AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN"

CLIENT_NAME = "nasiko_state.py/1"

CONNECT_TIMEOUT_SECONDS = 2.0
READ_TIMEOUT_SECONDS = 10.0
RETRY_ATTEMPTS = 3
RETRY_BACKOFF_SECONDS = 0.2
# A rate-limited (429) request is retried after the Retry-After the server names, waiting at most
# MAX_RETRY_AFTER_SECONDS per attempt and RATE_LIMIT_BUDGET_SECONDS in all before the 429 surfaces.
# The platform's limit is a per-minute window shared by every replica of the agent, so a wait of a
# few seconds is usually enough, and a turn that keeps failing for half a minute should fail.
MAX_RETRY_AFTER_SECONDS = 5.0
RATE_LIMIT_BUDGET_SECONDS = 30.0
# The wait when a 429 names none (or names an HTTP date), and the shortest wait ever taken, so a
# server answering "Retry-After: 0" cannot turn the budget into a busy loop.
RATE_LIMIT_DEFAULT_WAIT_SECONDS = 1.0
RATE_LIMIT_MIN_WAIT_SECONDS = 0.5
# Relative spread of each 429 wait, so replicas limited at the same moment do not retry in step.
RATE_LIMIT_JITTER = 0.2
MAX_PAGE_SIZE = 100
DEFAULT_PAGE_SIZE = 50

# Saves that do not change a task's state are written at most once per window per task.
COALESCE_WINDOW_SECONDS = 0.5
# A deferred write that failed is retried after a delay that doubles per failure, up to this.
DEFERRED_RETRY_MAX_SECONDS = 10.0
# An unwritten update this old is presumed superseded (the task has most likely moved on to
# another replica), so it is discarded instead of being written over whatever is there now.
PENDING_MAX_AGE_SECONDS = 60.0
# Exiting with the platform unreachable must not hang for every pending task.
EXIT_FLUSH_BUDGET_SECONDS = 10.0
# A task id just looked up and not found reads as missing for this long without asking again.
# a2a-sdk 1.x looks a new task's id up several times before the task's first save, and that id is
# one the SDK generated for the request, so no other replica can have created the task meanwhile.
# A task that exists is always read from the server: another replica may have changed it.
ABSENT_CACHE_SECONDS = 2.0
# Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
# version check: having no version to match, that write is unconditional.
MAX_TRACKED_TASKS = 4096
# The status a shell reports for a process ended by SIGTERM; kept when SIGTERM becomes an exit.
SIGTERM_EXIT_STATUS = 128 + signal.SIGTERM

# The order the registration contract spells its capability lists in.
CAPABILITY_ORDER = ("tasks", "kv")
# A startup registration that failed for a reason that may pass (no answer, 5xx, 429) is retried
# in the background after a delay that doubles from the first of these up to the second.
REGISTER_RETRY_FIRST_SECONDS = 1.0
REGISTER_RETRY_MAX_SECONDS = 60.0
REGISTER_THREAD_NAME = "nasiko-state-register"

T = TypeVar("T")


class NasikoStateError(Exception):
    """The state API refused a request or could not be reached.

    ``status`` and ``body`` carry the HTTP answer. Both are None for transport and
    configuration failures, where there was no answer.
    """

    def __init__(self, message: str, *, status: int | None = None, body: str | None = None):
        super().__init__(message)
        self.status = status
        self.body = body


class NasikoStateMalformedRow(NasikoStateError):
    """A stored row cannot be read back as what it claims to be.

    Raised for a task written by the other a2a-sdk major (or not by this module at all), and for a
    damaged record. Never answered with a half-decoded object.
    """


class NasikoStateTooLarge(NasikoStateError):
    """The state API refused a value above its size limit (HTTP 413). Retrying cannot help."""


class NasikoStateConflict(NasikoStateError):
    """An ``If-Match`` precondition failed: another writer changed the row first.

    ``current_version`` is the version the server holds, or None if the body did not say.
    """

    def __init__(self, message: str, *, current_version: int | None, body: str | None = None):
        super().__init__(message, status=412, body=body)
        self.current_version = current_version


@dataclass(frozen=True)
class WriteReceipt:
    """What the server answers to a PUT. Task and KV writes share the three fields."""

    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class TaskRecord:
    """One stored task. ``body`` is the SDK's serialized Task, opaque to the server."""

    task_id: str
    context_id: str | None
    state: str
    body: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class KVRecord:
    """One stored key. ``value`` is opaque JSON."""

    key: str
    value: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class Page(Generic[T]):
    """One page of a listing. ``next_cursor`` is None on the last page."""

    items: list[T]
    next_cursor: str | None


# --- Operations ---------------------------------------------------------------------------------
#
# Each state API call is described once, as data, and executed by the sync or the async client
# method. That keeps request building, status handling and parsing in a single place.

_UNSET: Any = object()


@dataclass(frozen=True)
class _Operation:
    """One state API call: how to send it and how to read the answer."""

    method: str
    path: str
    parse: Callable[[httpx.Response], Any]
    ok_status: int = 200
    params: Mapping[str, str | int | None] | None = None
    json: Any = _UNSET
    if_match: int | None = None
    # A write names the capability it needs registered; reads leave it None.
    capability: str | None = None
    # What a 404 means. Left unset, a 404 is an error like any other status.
    when_missing: Any = _UNSET
    # time.monotonic() by which the call, retries included, must be over. None means no deadline.
    deadline: float | None = None

    def request_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"method": self.method, "url": self.path}
        if self.params:
            kwargs["params"] = {key: value for key, value in self.params.items() if value is not None}
        if self.json is not _UNSET:
            kwargs["json"] = self.json
        if self.if_match is not None:
            kwargs["headers"] = {"If-Match": str(self.if_match)}
        if self.deadline is not None:
            kwargs["timeout"] = min(self.seconds_left(), READ_TIMEOUT_SECONDS)
        return kwargs

    def seconds_left(self) -> 
```

### Core Architecture Module: `agents/crewai/src/nasiko_state.py`
```
"""Durable agent state over the platform's state API.

An A2A agent normally keeps its tasks in process memory, so a restart loses paused work
and the agent cannot run as more than one replica. This module is a drop-in replacement
that keeps that state in the platform instead.

    from nasiko_state import make_task_store

    handler = DefaultRequestHandler(
        agent_executor=MyExecutor(),
        task_store=make_task_store(),   # was: InMemoryTaskStore()
        agent_card=card,
    )
    app = Starlette(routes=...)
    install_shutdown_hooks(app)         # flush pending writes when the server stops

Configuration comes from the environment the platform injects into the container:

    NASIKO_STATE_URL     base URL of the state API (ends in /api/agent-state). Unset means the
                         platform provides no store, and every factory here returns the
                         in-memory implementation the SDK ships, so the same code runs locally.
    NASIKO_AGENT_TOKEN   this agent's state credential. It is the only one accepted: the MCP
                         gateway token is a different credential and is never used here.

Write guarantee (see NasikoTaskStore): a save that changes ``task.status.state`` is on the
server before ``save()`` returns. Other saves are coalesced to at most one write per
COALESCE_WINDOW_SECONDS per task and written on the next state change, by a background timer,
and by ``aclose()``. Nothing calls ``aclose()`` on its own: ``install_shutdown_hooks(app)`` runs
it when the server shuts down (uvicorn does that on SIGTERM and Ctrl-C), and an atexit hook
covers a normal interpreter exit. A hard crash (SIGKILL, power loss), or a SIGTERM in a process
without those hooks, can lose that window of non-status updates; so can an update the platform
could not take for PENDING_MAX_AGE_SECONDS, which is discarded rather than written late.

Both a2a-sdk majors are supported (0.3.x pydantic tasks and 1.x protobuf tasks). The langgraph
checkpointer needs the optional langgraph-checkpoint package; nothing else does.

This file is vendored: agent images are built from the agent's own directory only, so each
agent keeps a committed copy next to its main module. oss/agents/common is canonical and
oss/agents/common/check_vendored.py fails when a copy drifts.
"""

from __future__ import annotations

import asyncio
import atexit
import base64
import contextlib
import functools
import json
import logging
import os
import random
import signal
import threading
import time
from collections import OrderedDict
from collections.abc import AsyncIterator, Callable, Iterator, Mapping, Sequence
from dataclasses import dataclass, fields
from typing import Any, Generic, TypeVar
from urllib.parse import quote, urlsplit

import httpx
from a2a.server.tasks import InMemoryTaskStore, TaskStore
from a2a.types import Task

try:
    from a2a.types import a2a_pb2 as _a2a_pb2  # a2a-sdk 1.x: tasks are protobuf messages
except ImportError:
    _a2a_pb2 = None  # a2a-sdk 0.3.x: tasks are pydantic models

try:
    from langgraph.checkpoint.base import (
        WRITES_IDX_MAP,
        BaseCheckpointSaver,
        CheckpointTuple,
        get_checkpoint_metadata,
    )

    _LANGGRAPH_AVAILABLE = True
except ImportError:
    # langgraph is optional: only agents that checkpoint with it need the package.
    BaseCheckpointSaver = object  # type: ignore[assignment,misc]
    _LANGGRAPH_AVAILABLE = False

logger = logging.getLogger("nasiko_state")

STATE_URL_ENV = "NASIKO_STATE_URL"
AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN"

CLIENT_NAME = "nasiko_state.py/1"

CONNECT_TIMEOUT_SECONDS = 2.0
READ_TIMEOUT_SECONDS = 10.0
RETRY_ATTEMPTS = 3
RETRY_BACKOFF_SECONDS = 0.2
# A rate-limited (429) request is retried after the Retry-After the server names, waiting at most
# MAX_RETRY_AFTER_SECONDS per attempt and RATE_LIMIT_BUDGET_SECONDS in all before the 429 surfaces.
# The platform's limit is a per-minute window shared by every replica of the agent, so a wait of a
# few seconds is usually enough, and a turn that keeps failing for half a minute should fail.
MAX_RETRY_AFTER_SECONDS = 5.0
RATE_LIMIT_BUDGET_SECONDS = 30.0
# The wait when a 429 names none (or names an HTTP date), and the shortest wait ever taken, so a
# server answering "Retry-After: 0" cannot turn the budget into a busy loop.
RATE_LIMIT_DEFAULT_WAIT_SECONDS = 1.0
RATE_LIMIT_MIN_WAIT_SECONDS = 0.5
# Relative spread of each 429 wait, so replicas limited at the same moment do not retry in step.
RATE_LIMIT_JITTER = 0.2
MAX_PAGE_SIZE = 100
DEFAULT_PAGE_SIZE = 50

# Saves that do not change a task's state are written at most once per window per task.
COALESCE_WINDOW_SECONDS = 0.5
# A deferred write that failed is retried after a delay that doubles per failure, up to this.
DEFERRED_RETRY_MAX_SECONDS = 10.0
# An unwritten update this old is presumed superseded (the task has most likely moved on to
# another replica), so it is discarded instead of being written over whatever is there now.
PENDING_MAX_AGE_SECONDS = 60.0
# Exiting with the platform unreachable must not hang for every pending task.
EXIT_FLUSH_BUDGET_SECONDS = 10.0
# A task id just looked up and not found reads as missing for this long without asking again.
# a2a-sdk 1.x looks a new task's id up several times before the task's first save, and that id is
# one the SDK generated for the request, so no other replica can have created the task meanwhile.
# A task that exists is always read from the server: another replica may have changed it.
ABSENT_CACHE_SECONDS = 2.0
# Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
# version check: having no version to match, that write is unconditional.
MAX_TRACKED_TASKS = 4096
# The status a shell reports for a process ended by SIGTERM; kept when SIGTERM becomes an exit.
SIGTERM_EXIT_STATUS = 128 + signal.SIGTERM

# The order the registration contract spells its capability lists in.
CAPABILITY_ORDER = ("tasks", "kv")
# A startup registration that failed for a reason that may pass (no answer, 5xx, 429) is retried
# in the background after a delay that doubles from the first of these up to the second.
REGISTER_RETRY_FIRST_SECONDS = 1.0
REGISTER_RETRY_MAX_SECONDS = 60.0
REGISTER_THREAD_NAME = "nasiko-state-register"

T = TypeVar("T")


class NasikoStateError(Exception):
    """The state API refused a request or could not be reached.

    ``status`` and ``body`` carry the HTTP answer. Both are None for transport and
    configuration failures, where there was no answer.
    """

    def __init__(self, message: str, *, status: int | None = None, body: str | None = None):
        super().__init__(message)
        self.status = status
        self.body = body


class NasikoStateMalformedRow(NasikoStateError):
    """A stored row cannot be read back as what it claims to be.

    Raised for a task written by the other a2a-sdk major (or not by this module at all), and for a
    damaged record. Never answered with a half-decoded object.
    """


class NasikoStateTooLarge(NasikoStateError):
    """The state API refused a value above its size limit (HTTP 413). Retrying cannot help."""


class NasikoStateConflict(NasikoStateError):
    """An ``If-Match`` precondition failed: another writer changed the row first.

    ``current_version`` is the version the server holds, or None if the body did not say.
    """

    def __init__(self, message: str, *, current_version: int | None, body: str | None = None):
        super().__init__(message, status=412, body=body)
        self.current_version = current_version


@dataclass(frozen=True)
class WriteReceipt:
    """What the server answers to a PUT. Task and KV writes share the three fields."""

    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class TaskRecord:
    """One stored task. ``body`` is the SDK's serialized Task, opaque to the server."""

    task_id: str
    context_id: str | None
    state: str
    body: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class KVRecord:
    """One stored key. ``value`` is opaque JSON."""

    key: str
    value: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class Page(Generic[T]):
    """One page of a listing. ``next_cursor`` is None on the last page."""

    items: list[T]
    next_cursor: str | None


# --- Operations ---------------------------------------------------------------------------------
#
# Each state API call is described once, as data, and executed by the sync or the async client
# method. That keeps request building, status handling and parsing in a single place.

_UNSET: Any = object()


@dataclass(frozen=True)
class _Operation:
    """One state API call: how to send it and how to read the answer."""

    method: str
    path: str
    parse: Callable[[httpx.Response], Any]
    ok_status: int = 200
    params: Mapping[str, str | int | None] | None = None
    json: Any = _UNSET
    if_match: int | None = None
    # A write names the capability it needs registered; reads leave it None.
    capability: str | None = None
    # What a 404 means. Left unset, a 404 is an error like any other status.
    when_missing: Any = _UNSET
    # time.monotonic() by which the call, retries included, must be over. None means no deadline.
    deadline: float | None = None

    def request_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"method": self.method, "url": self.path}
        if self.params:
            kwargs["params"] = {key: value for key, value in self.params.items() if value is not None}
        if self.json is not _UNSET:
            kwargs["json"] = self.json
        if self.if_match is not None:
            kwargs["headers"] = {"If-Match": str(self.if_match)}
        if self.deadline is not None:
            kwargs["timeout"] = min(self.seconds_left(), READ_TIMEOUT_SECONDS)
        return kwargs

    def seconds_left(self) -> 
```

### Core Architecture Module: `agents/currency-agent/nasiko_state.py`
```
"""Durable agent state over the platform's state API.

An A2A agent normally keeps its tasks in process memory, so a restart loses paused work
and the agent cannot run as more than one replica. This module is a drop-in replacement
that keeps that state in the platform instead.

    from nasiko_state import make_task_store

    handler = DefaultRequestHandler(
        agent_executor=MyExecutor(),
        task_store=make_task_store(),   # was: InMemoryTaskStore()
        agent_card=card,
    )
    app = Starlette(routes=...)
    install_shutdown_hooks(app)         # flush pending writes when the server stops

Configuration comes from the environment the platform injects into the container:

    NASIKO_STATE_URL     base URL of the state API (ends in /api/agent-state). Unset means the
                         platform provides no store, and every factory here returns the
                         in-memory implementation the SDK ships, so the same code runs locally.
    NASIKO_AGENT_TOKEN   this agent's state credential. It is the only one accepted: the MCP
                         gateway token is a different credential and is never used here.

Write guarantee (see NasikoTaskStore): a save that changes ``task.status.state`` is on the
server before ``save()`` returns. Other saves are coalesced to at most one write per
COALESCE_WINDOW_SECONDS per task and written on the next state change, by a background timer,
and by ``aclose()``. Nothing calls ``aclose()`` on its own: ``install_shutdown_hooks(app)`` runs
it when the server shuts down (uvicorn does that on SIGTERM and Ctrl-C), and an atexit hook
covers a normal interpreter exit. A hard crash (SIGKILL, power loss), or a SIGTERM in a process
without those hooks, can lose that window of non-status updates; so can an update the platform
could not take for PENDING_MAX_AGE_SECONDS, which is discarded rather than written late.

Both a2a-sdk majors are supported (0.3.x pydantic tasks and 1.x protobuf tasks). The langgraph
checkpointer needs the optional langgraph-checkpoint package; nothing else does.

This file is vendored: agent images are built from the agent's own directory only, so each
agent keeps a committed copy next to its main module. oss/agents/common is canonical and
oss/agents/common/check_vendored.py fails when a copy drifts.
"""

from __future__ import annotations

import asyncio
import atexit
import base64
import contextlib
import functools
import json
import logging
import os
import random
import signal
import threading
import time
from collections import OrderedDict
from collections.abc import AsyncIterator, Callable, Iterator, Mapping, Sequence
from dataclasses import dataclass, fields
from typing import Any, Generic, TypeVar
from urllib.parse import quote, urlsplit

import httpx
from a2a.server.tasks import InMemoryTaskStore, TaskStore
from a2a.types import Task

try:
    from a2a.types import a2a_pb2 as _a2a_pb2  # a2a-sdk 1.x: tasks are protobuf messages
except ImportError:
    _a2a_pb2 = None  # a2a-sdk 0.3.x: tasks are pydantic models

try:
    from langgraph.checkpoint.base import (
        WRITES_IDX_MAP,
        BaseCheckpointSaver,
        CheckpointTuple,
        get_checkpoint_metadata,
    )

    _LANGGRAPH_AVAILABLE = True
except ImportError:
    # langgraph is optional: only agents that checkpoint with it need the package.
    BaseCheckpointSaver = object  # type: ignore[assignment,misc]
    _LANGGRAPH_AVAILABLE = False

logger = logging.getLogger("nasiko_state")

STATE_URL_ENV = "NASIKO_STATE_URL"
AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN"

CLIENT_NAME = "nasiko_state.py/1"

CONNECT_TIMEOUT_SECONDS = 2.0
READ_TIMEOUT_SECONDS = 10.0
RETRY_ATTEMPTS = 3
RETRY_BACKOFF_SECONDS = 0.2
# A rate-limited (429) request is retried after the Retry-After the server names, waiting at most
# MAX_RETRY_AFTER_SECONDS per attempt and RATE_LIMIT_BUDGET_SECONDS in all before the 429 surfaces.
# The platform's limit is a per-minute window shared by every replica of the agent, so a wait of a
# few seconds is usually enough, and a turn that keeps failing for half a minute should fail.
MAX_RETRY_AFTER_SECONDS = 5.0
RATE_LIMIT_BUDGET_SECONDS = 30.0
# The wait when a 429 names none (or names an HTTP date), and the shortest wait ever taken, so a
# server answering "Retry-After: 0" cannot turn the budget into a busy loop.
RATE_LIMIT_DEFAULT_WAIT_SECONDS = 1.0
RATE_LIMIT_MIN_WAIT_SECONDS = 0.5
# Relative spread of each 429 wait, so replicas limited at the same moment do not retry in step.
RATE_LIMIT_JITTER = 0.2
MAX_PAGE_SIZE = 100
DEFAULT_PAGE_SIZE = 50

# Saves that do not change a task's state are written at most once per window per task.
COALESCE_WINDOW_SECONDS = 0.5
# A deferred write that failed is retried after a delay that doubles per failure, up to this.
DEFERRED_RETRY_MAX_SECONDS = 10.0
# An unwritten update this old is presumed superseded (the task has most likely moved on to
# another replica), so it is discarded instead of being written over whatever is there now.
PENDING_MAX_AGE_SECONDS = 60.0
# Exiting with the platform unreachable must not hang for every pending task.
EXIT_FLUSH_BUDGET_SECONDS = 10.0
# A task id just looked up and not found reads as missing for this long without asking again.
# a2a-sdk 1.x looks a new task's id up several times before the task's first save, and that id is
# one the SDK generated for the request, so no other replica can have created the task meanwhile.
# A task that exists is always read from the server: another replica may have changed it.
ABSENT_CACHE_SECONDS = 2.0
# Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
# version check: having no version to match, that write is unconditional.
MAX_TRACKED_TASKS = 4096
# The status a shell reports for a process ended by SIGTERM; kept when SIGTERM becomes an exit.
SIGTERM_EXIT_STATUS = 128 + signal.SIGTERM

# The order the registration contract spells its capability lists in.
CAPABILITY_ORDER = ("tasks", "kv")
# A startup registration that failed for a reason that may pass (no answer, 5xx, 429) is retried
# in the background after a delay that doubles from the first of these up to the second.
REGISTER_RETRY_FIRST_SECONDS = 1.0
REGISTER_RETRY_MAX_SECONDS = 60.0
REGISTER_THREAD_NAME = "nasiko-state-register"

T = TypeVar("T")


class NasikoStateError(Exception):
    """The state API refused a request or could not be reached.

    ``status`` and ``body`` carry the HTTP answer. Both are None for transport and
    configuration failures, where there was no answer.
    """

    def __init__(self, message: str, *, status: int | None = None, body: str | None = None):
        super().__init__(message)
        self.status = status
        self.body = body


class NasikoStateMalformedRow(NasikoStateError):
    """A stored row cannot be read back as what it claims to be.

    Raised for a task written by the other a2a-sdk major (or not by this module at all), and for a
    damaged record. Never answered with a half-decoded object.
    """


class NasikoStateTooLarge(NasikoStateError):
    """The state API refused a value above its size limit (HTTP 413). Retrying cannot help."""


class NasikoStateConflict(NasikoStateError):
    """An ``If-Match`` precondition failed: another writer changed the row first.

    ``current_version`` is the version the server holds, or None if the body did not say.
    """

    def __init__(self, message: str, *, current_version: int | None, body: str | None = None):
        super().__init__(message, status=412, body=body)
        self.current_version = current_version


@dataclass(frozen=True)
class WriteReceipt:
    """What the server answers to a PUT. Task and KV writes share the three fields."""

    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class TaskRecord:
    """One stored task. ``body`` is the SDK's serialized Task, opaque to the server."""

    task_id: str
    context_id: str | None
    state: str
    body: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class KVRecord:
    """One stored key. ``value`` is opaque JSON."""

    key: str
    value: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class Page(Generic[T]):
    """One page of a listing. ``next_cursor`` is None on the last page."""

    items: list[T]
    next_cursor: str | None


# --- Operations ---------------------------------------------------------------------------------
#
# Each state API call is described once, as data, and executed by the sync or the async client
# method. That keeps request building, status handling and parsing in a single place.

_UNSET: Any = object()


@dataclass(frozen=True)
class _Operation:
    """One state API call: how to send it and how to read the answer."""

    method: str
    path: str
    parse: Callable[[httpx.Response], Any]
    ok_status: int = 200
    params: Mapping[str, str | int | None] | None = None
    json: Any = _UNSET
    if_match: int | None = None
    # A write names the capability it needs registered; reads leave it None.
    capability: str | None = None
    # What a 404 means. Left unset, a 404 is an error like any other status.
    when_missing: Any = _UNSET
    # time.monotonic() by which the call, retries included, must be over. None means no deadline.
    deadline: float | None = None

    def request_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"method": self.method, "url": self.path}
        if self.params:
            kwargs["params"] = {key: value for key, value in self.params.items() if value is not None}
        if self.json is not _UNSET:
            kwargs["json"] = self.json
        if self.if_match is not None:
            kwargs["headers"] = {"If-Match": str(self.if_match)}
        if self.deadline is not None:
            kwargs["timeout"] = min(self.seconds_left(), READ_TIMEOUT_SECONDS)
        return kwargs

    def seconds_left(self) -> 
```

### Core Architecture Module: `agents/google-adk/src/nasiko_state.py`
```
"""Durable agent state over the platform's state API.

An A2A agent normally keeps its tasks in process memory, so a restart loses paused work
and the agent cannot run as more than one replica. This module is a drop-in replacement
that keeps that state in the platform instead.

    from nasiko_state import make_task_store

    handler = DefaultRequestHandler(
        agent_executor=MyExecutor(),
        task_store=make_task_store(),   # was: InMemoryTaskStore()
        agent_card=card,
    )
    app = Starlette(routes=...)
    install_shutdown_hooks(app)         # flush pending writes when the server stops

Configuration comes from the environment the platform injects into the container:

    NASIKO_STATE_URL     base URL of the state API (ends in /api/agent-state). Unset means the
                         platform provides no store, and every factory here returns the
                         in-memory implementation the SDK ships, so the same code runs locally.
    NASIKO_AGENT_TOKEN   this agent's state credential. It is the only one accepted: the MCP
                         gateway token is a different credential and is never used here.

Write guarantee (see NasikoTaskStore): a save that changes ``task.status.state`` is on the
server before ``save()`` returns. Other saves are coalesced to at most one write per
COALESCE_WINDOW_SECONDS per task and written on the next state change, by a background timer,
and by ``aclose()``. Nothing calls ``aclose()`` on its own: ``install_shutdown_hooks(app)`` runs
it when the server shuts down (uvicorn does that on SIGTERM and Ctrl-C), and an atexit hook
covers a normal interpreter exit. A hard crash (SIGKILL, power loss), or a SIGTERM in a process
without those hooks, can lose that window of non-status updates; so can an update the platform
could not take for PENDING_MAX_AGE_SECONDS, which is discarded rather than written late.

Both a2a-sdk majors are supported (0.3.x pydantic tasks and 1.x protobuf tasks). The langgraph
checkpointer needs the optional langgraph-checkpoint package; nothing else does.

This file is vendored: agent images are built from the agent's own directory only, so each
agent keeps a committed copy next to its main module. oss/agents/common is canonical and
oss/agents/common/check_vendored.py fails when a copy drifts.
"""

from __future__ import annotations

import asyncio
import atexit
import base64
import contextlib
import functools
import json
import logging
import os
import random
import signal
import threading
import time
from collections import OrderedDict
from collections.abc import AsyncIterator, Callable, Iterator, Mapping, Sequence
from dataclasses import dataclass, fields
from typing import Any, Generic, TypeVar
from urllib.parse import quote, urlsplit

import httpx
from a2a.server.tasks import InMemoryTaskStore, TaskStore
from a2a.types import Task

try:
    from a2a.types import a2a_pb2 as _a2a_pb2  # a2a-sdk 1.x: tasks are protobuf messages
except ImportError:
    _a2a_pb2 = None  # a2a-sdk 0.3.x: tasks are pydantic models

try:
    from langgraph.checkpoint.base import (
        WRITES_IDX_MAP,
        BaseCheckpointSaver,
        CheckpointTuple,
        get_checkpoint_metadata,
    )

    _LANGGRAPH_AVAILABLE = True
except ImportError:
    # langgraph is optional: only agents that checkpoint with it need the package.
    BaseCheckpointSaver = object  # type: ignore[assignment,misc]
    _LANGGRAPH_AVAILABLE = False

logger = logging.getLogger("nasiko_state")

STATE_URL_ENV = "NASIKO_STATE_URL"
AGENT_TOKEN_ENV = "NASIKO_AGENT_TOKEN"

CLIENT_NAME = "nasiko_state.py/1"

CONNECT_TIMEOUT_SECONDS = 2.0
READ_TIMEOUT_SECONDS = 10.0
RETRY_ATTEMPTS = 3
RETRY_BACKOFF_SECONDS = 0.2
# A rate-limited (429) request is retried after the Retry-After the server names, waiting at most
# MAX_RETRY_AFTER_SECONDS per attempt and RATE_LIMIT_BUDGET_SECONDS in all before the 429 surfaces.
# The platform's limit is a per-minute window shared by every replica of the agent, so a wait of a
# few seconds is usually enough, and a turn that keeps failing for half a minute should fail.
MAX_RETRY_AFTER_SECONDS = 5.0
RATE_LIMIT_BUDGET_SECONDS = 30.0
# The wait when a 429 names none (or names an HTTP date), and the shortest wait ever taken, so a
# server answering "Retry-After: 0" cannot turn the budget into a busy loop.
RATE_LIMIT_DEFAULT_WAIT_SECONDS = 1.0
RATE_LIMIT_MIN_WAIT_SECONDS = 0.5
# Relative spread of each 429 wait, so replicas limited at the same moment do not retry in step.
RATE_LIMIT_JITTER = 0.2
MAX_PAGE_SIZE = 100
DEFAULT_PAGE_SIZE = 50

# Saves that do not change a task's state are written at most once per window per task.
COALESCE_WINDOW_SECONDS = 0.5
# A deferred write that failed is retried after a delay that doubles per failure, up to this.
DEFERRED_RETRY_MAX_SECONDS = 10.0
# An unwritten update this old is presumed superseded (the task has most likely moved on to
# another replica), so it is discarded instead of being written over whatever is there now.
PENDING_MAX_AGE_SECONDS = 60.0
# Exiting with the platform unreachable must not hang for every pending task.
EXIT_FLUSH_BUDGET_SECONDS = 10.0
# A task id just looked up and not found reads as missing for this long without asking again.
# a2a-sdk 1.x looks a new task's id up several times before the task's first save, and that id is
# one the SDK generated for the request, so no other replica can have created the task meanwhile.
# A task that exists is always read from the server: another replica may have changed it.
ABSENT_CACHE_SECONDS = 2.0
# Bound on tasks whose write state is remembered. Forgetting an idle one costs its next write the
# version check: having no version to match, that write is unconditional.
MAX_TRACKED_TASKS = 4096
# The status a shell reports for a process ended by SIGTERM; kept when SIGTERM becomes an exit.
SIGTERM_EXIT_STATUS = 128 + signal.SIGTERM

# The order the registration contract spells its capability lists in.
CAPABILITY_ORDER = ("tasks", "kv")
# A startup registration that failed for a reason that may pass (no answer, 5xx, 429) is retried
# in the background after a delay that doubles from the first of these up to the second.
REGISTER_RETRY_FIRST_SECONDS = 1.0
REGISTER_RETRY_MAX_SECONDS = 60.0
REGISTER_THREAD_NAME = "nasiko-state-register"

T = TypeVar("T")


class NasikoStateError(Exception):
    """The state API refused a request or could not be reached.

    ``status`` and ``body`` carry the HTTP answer. Both are None for transport and
    configuration failures, where there was no answer.
    """

    def __init__(self, message: str, *, status: int | None = None, body: str | None = None):
        super().__init__(message)
        self.status = status
        self.body = body


class NasikoStateMalformedRow(NasikoStateError):
    """A stored row cannot be read back as what it claims to be.

    Raised for a task written by the other a2a-sdk major (or not by this module at all), and for a
    damaged record. Never answered with a half-decoded object.
    """


class NasikoStateTooLarge(NasikoStateError):
    """The state API refused a value above its size limit (HTTP 413). Retrying cannot help."""


class NasikoStateConflict(NasikoStateError):
    """An ``If-Match`` precondition failed: another writer changed the row first.

    ``current_version`` is the version the server holds, or None if the body did not say.
    """

    def __init__(self, message: str, *, current_version: int | None, body: str | None = None):
        super().__init__(message, status=412, body=body)
        self.current_version = current_version


@dataclass(frozen=True)
class WriteReceipt:
    """What the server answers to a PUT. Task and KV writes share the three fields."""

    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class TaskRecord:
    """One stored task. ``body`` is the SDK's serialized Task, opaque to the server."""

    task_id: str
    context_id: str | None
    state: str
    body: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class KVRecord:
    """One stored key. ``value`` is opaque JSON."""

    key: str
    value: Any
    version: int
    updated_at: str
    expires_at: str


@dataclass(frozen=True)
class Page(Generic[T]):
    """One page of a listing. ``next_cursor`` is None on the last page."""

    items: list[T]
    next_cursor: str | None


# --- Operations ---------------------------------------------------------------------------------
#
# Each state API call is described once, as data, and executed by the sync or the async client
# method. That keeps request building, status handling and parsing in a single place.

_UNSET: Any = object()


@dataclass(frozen=True)
class _Operation:
    """One state API call: how to send it and how to read the answer."""

    method: str
    path: str
    parse: Callable[[httpx.Response], Any]
    ok_status: int = 200
    params: Mapping[str, str | int | None] | None = None
    json: Any = _UNSET
    if_match: int | None = None
    # A write names the capability it needs registered; reads leave it None.
    capability: str | None = None
    # What a 404 means. Left unset, a 404 is an error like any other status.
    when_missing: Any = _UNSET
    # time.monotonic() by which the call, retries included, must be over. None means no deadline.
    deadline: float | None = None

    def request_kwargs(self) -> dict[str, Any]:
        kwargs: dict[str, Any] = {"method": self.method, "url": self.path}
        if self.params:
            kwargs["params"] = {key: value for key, value in self.params.items() if value is not None}
        if self.json is not _UNSET:
            kwargs["json"] = self.json
        if self.if_match is not None:
            kwargs["headers"] = {"If-Match": str(self.if_match)}
        if self.deadline is not None:
            kwargs["timeout"] = min(self.seconds_left(), READ_TIMEOUT_SECONDS)
        return kwargs

    def seconds_left(self) -> 
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #410** (2026-12-17): **test(mcp): align permission round trip with current gateway contracts**
  *Symptoms*: The MCP permission round-trip test fails before reaching the backend because its setup predates the gateway's search default, explicit per-agent connector enablement, and per-call loopback checks.  Select eager manifest mode for this test's existing list assertions, enable the connector through the owner's HTTP operation, and scope the test-only loopback allowance through listing/dispatch with restoration on exit. The allowed-tool result, exact one-call counter, blocked-tool error and unchanged backend counter assertions remain intact. Runtime search defaults and permission/private-network policy are unchanged. Adds focused qualification documentation.  Validation:  - Before: `cargo +1.94.1 test --locked -p nasiko-server --test mcp_e2e_agent_flow -- --test-threads=1` fails on unchanged NANDA e0e2c524cd4b67c47435a1dfc19bccb2ca3d7617, expecting the allowed tool but receiving discovery meta-tools. Its original test is byte-identical to Nasiko `380e7a8296410cf4e31a5a77a2c72fac9573da7f` (SHA-256 `55608a4b3eb4d6d48e1030b7af178f05d7efd24421cd1421d6a300048e99eb1a`). - After: the exact candidate test passed on the core `380e7a8` validation archive after invalidating/rebuilding all 36 local workspace packages. Its companion migration-policy qualification also passed 4 tests. This archive also contains the MCP-metadata and migration-startup candidates, which are separate PRs. - Core's unchanged Cargo.lock requires reconciliation for missing workspace entries. The supplemental core run u

- **Issue #409** (2026-12-17): **feat(server): optionally refuse unknown migration history at startup**
  *Symptoms*: ## Optional migration-history refusal before workload startup  Adds `DATABASE_MIGRATION_POLICY=strict` to refuse applied versions absent from the binary before constructing runtime/sandbox providers. `compatible` remains the default for existing edition migrations. SQLx still owns advisory locking, transactions, dirty-history and checksum checks. Invalid configuration refuses startup rather than selecting compatibility.  Extracted from Sharathvc23/nandatown-oss#4 (9cda1ce9e9ba96ddad46c54d7890e431880b4920), adapted to core 380e7a8296410cf4e31a5a77a2c72fac9573da7f. No host/topology, Docker namespace or dependency change. This draft is a feature proposal: maintainer agreement on opt-in product behavior is still pending; this does not describe the existing compatible policy as a defect.  Validation on an isolated archive of that core revision with the exact candidate files:  - `cargo +1.94.1 test --locked -p nasiko-config --lib`: 57 passed. - `DATABASE_URL=<isolated pgvector/pg16 fixture> cargo +1.94.1 test --locked -p nasiko-server --test migration_policy`: 4 passed. Covers populated upgrade, strict rollback refusal/default compatibility, unknown history before a pending DELETE, checksum/dirty history, and populated application schema129→130 identity/session/turn-fence/sandbox-posture retention and idempotence. - `rustfmt +stable --edition 2024 --check config/src/migration_policy.rs server/src/migration_policy.rs server/tests/migration_policy.rs` and `git diff --cached --check`:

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

### Incident Patch 1: `dbbae992` (2026-12-28)
**Commit Message**: Coding sessions: fix review findings on PR 1340

- A carried permission card's answer reaches the agent once: taking the
  card up on a new connection claims it (drops `carried_over`), so a
  request asked again later with the same call id gets a card of its own
  instead of the old approval.
- The background heartbeat reads `cancel_requested_at` under the row
  lock (CTE ... FOR UPDATE), so a cancel committed as the beat runs is
  returned or left for the next beat, never cleared unseen.
- A deployed Codex agent with HITL on is put in its Read-only mode before
  every prompt, and the turn is refused when it cannot be: codex-acp no
  longer takes `-c` flags, so the mode is the only thing that makes an
  image without Nasiko's patch ask.
- HARNESS_MOCK_VARIANTS gains `coding-turn-failed`, matching MOCK_VARIANTS.

Co-Authored-By: Claude Opus 5.5 (1M context) <[REDACTED_EMAIL]>
[synced-from-private]

**File**: `server/src/coding/carried_cards.rs` (modified, +30/-3)
```diff
@@ -79,8 +79,10 @@ pub(crate) async fn keep_for_the_next_connection(
 
 /// The card an earlier connection showed for the request `tool_call_id` of `asker` (its subagent's
 /// session, `None` for the session's own), when it is still to be taken up: pending, or left open
-/// for the next connection and answered since. The newest such card; `None` when there is none.
+/// for the next connection and answered since. The newest such card, claimed ([`claim`]); `None`
+/// when there is none.
 pub(crate) async fn find(
+    db: &PgPool,
     store: &dyn HitlStore,
     session_id: &str,
     owner: Uuid,
@@ -95,11 +97,36 @@ pub(crate) async fn find(
         }
     };
     let oldest = chrono::Utc::now() - OLDEST_CARRIED;
-    cards
+    let card = cards
         .into_iter()
         .filter(|card| card.created_at > oldest && still_to_take_up(card))
         .filter(|card| is_for(&card.question, asker, tool_call_id))
-        .max_by_key(|card| card.created_at)
+        .max_by_key(|card| card.created_at)?;
+    claim(db, card.id).await.then_some(card)
+}
+
+/// Take the [`CARRIED`] mark off the card `id` as a connection takes it up, so its answer reaches
+/// the agent once: a request asked again later with the same id (a retry, another reconnect, a
+/// harness that reuses ids) gets a card of its own. A card still pending is taken up whatever its
+/// mark, and is marked again if this connection leaves it open too. `false` when an answered card
+/// was claimed by another connection first, or the claim could not be written (the request is then
+/// asked anew rather than answered by a card that may have reached the agent already).
+async fn claim(db: &PgPool, id: Uuid) -> bool {
+    let claimed = sqlx::query(
+        "UPDATE hitl_requests SET question = question - $2 \
+         WHERE id = $1 AND (status = 'pending' OR question ? $2)",
+    )
+    .bind(id)
+    .bind(CARRIED)
+    .execute(db)
+    .await;
+    match claimed {
+        Ok(done) => done.rows_affected() == 1,
+        Err(e) => {
+            tracing::warn!(hitl_id = %id, error = %e, "coding HITL: a card to take up again could not be claimed");
+            false
+        }
+    }
 }
 
 /// Take `card` up on a new connection: hold its answer to the files it kept, as `guard` held it
```

**File**: `server/src/coding/lifecycle.rs` (modified, +12/-3)
```diff
@@ -238,18 +238,27 @@ pub struct BackgroundBeat {
 /// pending-approval pointer, the heartbeat itself) stays valid. Renewing this way on every beat
 /// means a rename a database blip missed lands on the next one. Reads the session's picked mode,
 /// and takes any cancel requested since the last beat. `None` when the lease is lost.
+///
+/// The cancel is read under the row's lock (`FOR UPDATE`), so one that commits as the beat runs is
+/// either returned here or left for the next beat; a plain subquery would read it from the
+/// statement's snapshot and the update would clear it unseen.
 pub async fn heartbeat_as(
     db: &PgPool,
     lease: &TurnLease,
     lease_secs: i64,
     active_turn_id: &str,
 ) -> sqlx::Result<Option<BackgroundBeat>> {
     let renewed: Option<(Option<String>, bool)> = sqlx::query_as(
-        "UPDATE chat_sessions AS s \
+        "WITH before AS ( \
+             SELECT session_id, cancel_requested_at FROM chat_sessions \
+             WHERE session_id = $1 AND turn_owner = $2 AND turn_fence = $4 \
+             FOR UPDATE \
+         ) \
+         UPDATE chat_sessions AS s \
          SET lease_expires_at = now() + ($3::bigint * interval '1 second'), active_turn_id = $5, \
              cancel_requested_at = NULL \
-         FROM (SELECT cancel_requested_at FROM chat_sessions WHERE session_id = $1) AS before \
-         WHERE s.session_id = $1 AND s.turn_owner = $2 AND s.turn_fence = $4 \
+         FROM before \
+         WHERE s.session_id = before.session_id \
          RETURNING s.desired_mode, before.cancel_requested_at IS NOT NULL",
     )
     .bind(&lease.session_id)
```

**File**: `server/src/coding/modes/apply.rs` (modified, +72/-0)
```diff
@@ -95,6 +95,32 @@ pub async fn apply_session_mode(
     }
 }
 
+/// Put the agent in its native mode for `ask`, and fail unless it ends in a mode `map` knows to
+/// allow no more than that. For an agent nothing else makes ask (no gate holds its own tools), so
+/// a turn is refused rather than run with the agent acting unasked. The error says why.
+pub async fn hold_to_asking(
+    agent: &dyn ModeAgent,
+    session: &SessionId,
+    map: &ModeMap,
+) -> Result<(), String> {
+    let wanted = Wanted {
+        effective: SessionMode::Ask,
+        map,
+    };
+    let applied = apply_session_mode(agent, session, &wanted).await;
+    let asks = applied
+        .agent_mode_id
+        .as_deref()
+        .and_then(|id| map.known_mode_of(id))
+        .is_some_and(|level| level <= SessionMode::Ask);
+    if asks {
+        return Ok(());
+    }
+    Err(applied
+        .warning
+        .unwrap_or_else(|| "it advertised no modes".to_owned()))
+}
+
 async fn switch(
     agent: &dyn ModeAgent,
     session: &SessionId,
@@ -497,4 +523,50 @@ mod tests {
         assert_eq!(agent.calls(), ["default"]);
         assert!(applied.warning.unwrap().contains("stricter"));
     }
+
+    fn codex_modes(current: &str) -> SessionModes {
+        modes(
+            ModeSurface::Legacy,
+            current,
+            &["read-only", "workspace-write", "agent-full-access"],
+        )
+    }
+
+    fn codex_map() -> ModeMap {
+        HarnessModes::of(CodingAgentKind::Codex).mode_map()
+    }
+
+    #[tokio::test]
+    async fn an_agent_held_to_asking_is_switched_to_its_mode_for_ask() {
+        let agent = FakeAgent::new(Some(codex_modes("agent-full-access")), Reply::Accepts);
+        let session = SessionId::new("s");
+        assert_eq!(hold_to_asking(&agent, &session, &codex_map()).await, Ok(()));
+        assert_eq!(agent.calls(), ["read-only"]);
+    }
+
+    #[tokio::test]
+    async fn an_agent_that_cannot_be_held_to_asking_is_refused() {
+        let session = SessionId::new("s");
+        let no_modes = FakeAgent::new(None, Reply::Accepts);
+        assert!(
+            hold_to_asking(&no_modes, &session, &codex_map())
+                .await
+                .is_err()
+        );
+        let refuses = FakeAgent::new(Some(codex_modes("agent-full-access")), Reply::Rejects);
+        assert!(
+            hold_to_asking(&refuses, &session, &codex_map())
+                .await
+                .is_err()
+        );
+        let unknown = FakeAgent::new(
+            Some(modes(ModeSurface::Legacy, "yolo", &["yolo"])),
+            Reply::Accepts,
+        );
+        assert!(
+            hold_to_asking(&unknown, &session, &codex_map())
+                .await
+                .is_err()
+        );
+    }
 }
```

**File**: `server/src/coding/permission.rs` (modified, +7/-8)
```diff
@@ -156,8 +156,8 @@ pub struct HitlPermissionDelegate {
     subagents: Option<TurnSubagents>,
     /// Whether a request may be one an earlier connection already showed a card for, which is then
     /// taken up again (`carried_cards`): a harness session's shim hands a request the agent still
-    /// waits on to the next connection.
-    takes_up_cards: bool,
+    /// waits on to the next connection. Holds the database the card taken up is claimed in.
+    takes_up_cards: Option<sqlx::PgPool>,
 }
 
 /// A permission request, and the id its tool call goes by off the ACP wire: a subagent's is keyed
@@ -198,14 +198,14 @@ impl HitlPermissionDelegate {
             turn_deadline: None,
             approvals: None,
             subagents: None,
-            takes_up_cards: false,
+            takes_up_cards: None,
         }
     }
 
     /// Take up again the card an earlier connection showed for a request the agent sends anew,
     /// rather than ask a person twice (see `carried_cards`).
-    pub fn taking_up_earlier_cards(mut self) -> Self {
-        self.takes_up_cards = true;
+    pub fn taking_up_earlier_cards(mut self, db: sqlx::PgPool) -> Self {
+        self.takes_up_cards = Some(db);
         self
     }
 
@@ -321,10 +321,9 @@ impl HitlPermissionDelegate {
         request: &RequestPermissionRequest,
         asker: Option<&Asker>,
     ) -> Option<nasiko_hitl::HitlRequest> {
-        if !self.takes_up_cards {
-            return None;
-        }
+        let db = self.takes_up_cards.as_ref()?;
         let card = super::carried_cards::find(
+            db,
             self.store.as_ref(),
             &self.session_id,
             self.owner_user_id,
```

**File**: `server/src/coding/proxy.rs` (modified, +3/-1)
```diff
@@ -135,7 +135,9 @@ pub fn classify_image(image: &str) -> Option<CodingAgentKind> {
 /// adapter runs in `permissionMode = "default"`); and the Codex harness image
 /// starts its adapter in Workspace access, which the image patches to ask before
 /// every patch and every command its rules do not allow
-/// (`agents/harnesses/codex/patch-modes.mjs`). The Codex adapter takes no `-c`
+/// (`agents/harnesses/codex/patch-modes.mjs`); a deployed Codex agent with HITL on,
+/// whose image may lack that patch, is put in Read-only before every prompt and
+/// refused when it cannot be (`turn::hold_codex_to_asking`). The Codex adapter takes no `-c`
 /// flags: its web search is turned off through [`CODEX_CONFIG_ENV`] instead (see
 /// [`routed_model_env`]).
 pub fn derive_acp_command(image: &str) -> Option<Vec<String>> {
```

**File**: `server/src/coding/turn.rs` (modified, +30/-1)
```diff
@@ -413,6 +413,12 @@ async fn start_turn(
     // fail loud instead of leaving the agent silently toolless.
     let params = session_params(state, &req.session_token, cwd, conn.capabilities().mcp_http)?;
     let acp_session = open_acp_session(&state.db, &conn, lease, params).await?;
+    if req.hitl_enabled
+        && super::proxy::classify_image(&req.spec.image)
+            == Some(super::proxy::CodingAgentKind::Codex)
+    {
+        hold_codex_to_asking(&conn, &acp_session).await?;
+    }
 
     // Accumulate a telemetry event from the turn's updates (NAS-841), attributed
     // to the user the proxy resolved. Metadata-only: the proxy already wrote the
@@ -479,6 +485,27 @@ async fn start_turn(
 /// and the new id is re-recorded so later turns stop retrying the dead one.
 ///
 /// Shared by the exec path and the harness path (`sessions::turn`).
+/// Under HITL, put a deployed Codex agent in its Read-only mode before the prompt. Nothing else can
+/// make it ask: `codex-acp` takes no `-c` flags, and Codex refuses `approval_policy = "untrusted"` in
+/// its config. Nasiko's harness image patches Read-only to ask before every patch and every command
+/// its rules do not allow (`agents/harnesses/codex/patch-modes.mjs`); an image without the patch runs
+/// Codex's own read-only sandbox there, where an edit asks and a command asks or fails. An agent that
+/// cannot be put there is refused rather than run unasked.
+async fn hold_codex_to_asking(
+    conn: &AcpConnection,
+    session: &SessionId,
+) -> Result<(), CodingTurnError> {
+    let map = super::modes::harness_modes::HarnessModes::of(super::proxy::CodingAgentKind::Codex)
+        .mode_map();
+    super::modes::apply::hold_to_asking(conn, session, &map)
+        .await
+        .map_err(|why| {
+            CodingTurnError::Setup(format!(
+                "approvals are on, but the Codex agent could not be put in its read-only mode, so it would act without asking: {why}"
+            ))
+        })
+}
+
 pub(crate) async fn open_acp_session(
     db: &sqlx::PgPool,
     conn: &AcpConnection,
@@ -2195,7 +2222,9 @@ fn hitl_delegate(
     // Only a harness session records its pending card on the row, and only its shim hands a
     // request the agent still waits on to the next connection.
     if let Some(sink) = input.pending_sink {
-        delegate = delegate.with_pending_sink(sink).taking_up_earlier_cards();
+        delegate = delegate
+            .with_pending_sink(sink)
+            .taking_up_earlier_cards(state.db.clone());
     }
     if let Some(cancel) = input.cancel {
         delegate = delegate.with_cancel(cancel);
```

**File**: `server/tests/harness_turn_e2e.rs` (modified, +10/-0)
```diff
@@ -6119,6 +6119,16 @@ async fn an_answer_given_while_no_connection_held_the_card_reaches_the_agent() {
         1,
         "nobody was asked twice"
     );
+    let still_carried: bool =
+        sqlx::query_scalar("SELECT question ? 'carried_over' FROM hitl_requests WHERE id = $1")
+            .bind(card)
+            .fetch_one(db)
+            .await
+            .unwrap();
+    assert!(
+        !still_carried,
+        "the answer reaches the agent once: a request asked again with the same id gets a card of its own"
+    );
     let _ = std::fs::remove_dir_all(&dir);
     w.server.cleanup().await;
 }
```

**File**: `ui/shared/features/src/harnesses/search.ts` (modified, +1/-0)
```diff
@@ -90,6 +90,7 @@ export const HARNESS_MOCK_VARIANTS = [
   'coding-session',
   'coding-turn-running',
   'coding-agents-working',
+  'coding-turn-failed',
   // LLM router page variants; same reason.
   'router-empty',
   'router-409',
```

---

### Incident Patch 2: `7eec0674` (2026-12-28)
**Commit Message**: ui(mocks): format the Zoma logo entry (symptom: prettier --check failed on mcpLogos.ts after #1503)

Prettier keeps a short key on the same line as its value; #1503 split it.

Co-Authored-By: Claude Opus 5.5 (1M context) <[REDACTED_EMAIL]>
[synced-from-private]

**File**: `ui/shared/mocks/src/mcpLogos.ts` (modified, +1/-2)
```diff
@@ -72,8 +72,7 @@ export const MCP_LOGOS: Readonly<Record<string, string>> = {
     'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTI4IiBoZWlnaHQ9IjEyOCIgdmlld0JveD0iMCAwIDEyOCAxMjgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGcgY2xpcC1wYXRoPSJ1cmwoI2NsaXAwXzI0MF83MDI1KSI+PGcgY2xpcC1wYXRoPSJ1cmwoI2NsaXAxXzI0MF83MDI1KSI+PHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0xMTIuODYgMEgxNS4xM0M2LjcyIDAgMCA2LjcyIDAgMTUuMTNWMTEyLjY1QzAgMTIxLjA2IDYuNzIgMTI3Ljc5IDE1LjEzIDEyNy43OUgxMTIuNjVDMTIxLjA2IDEyNy43OSAxMjcuNzkgMTIxLjA2IDEyNy43OSAxMTIuNjVWMTUuMzRDMTI4IDYuNzIgMTIxLjI3IDAgMTEyLjg2IDBaTTU1LjA2IDkyLjI2QzU1LjA2IDk1LjAwIDUyLjc1IDk3LjMxIDUwLjAyIDk3LjMxSDI4Ljc5QzI2LjA2IDk3LjMxIDIzLjc1IDk1LjAwIDIzLjc1IDkyLjI2VjI4Ljc5QzIzLjc1IDI2LjA2IDI2LjA2IDIzLjc1IDI4Ljc5IDIzLjc1SDUwLjIzQzUyLjk2IDIzLjc1IDU1LjI3IDI2LjA2IDU1LjI3IDI4Ljc5VjkyLjI2SDU1LjA2Wk0xMDQuNDYgNjMuMDVDMTA0LjQ2IDY1Ljc4IDEwMi4zNSA2OC4wOSA5OS40MSA2OC4zMEM5OS40MSA2OC4zMCA5OS40MSA2OC4zMCA5OS4yMCA2OC4zMEg3Ny45N0M3NS4yNCA2OC4zMCA3Mi45MyA2NS45OSA3Mi45MyA2My4yNlYyOC43OUM3Mi45MyAyNi4wNiA3NS4yNCAyMy43NSA3Ny45NyAyMy43NUg5OS40MUMxMDIuMTQgMjMuNzUgMTA0LjQ2IDI2LjA2IDEwNC40NiAyOC43OVY2My4wNVoiIGZpbGw9InVybCgjcGFpbnQwX2xpbmVhcl8yNDBfNzAyNSkiLz48L2c+PC9nPjxkZWZzPjxsaW5lYXJHcmFkaWVudCBpZD0icGFpbnQwX2xpbmVhcl8yNDBfNzAyNSIgeDE9IjY0LjA0MiIgeTE9IjEyOC4wODQiIHgyPSI2NC4wNDIiIHkyPSIwIiBncmFkaWVudFVuaXRzPSJ1c2VyU3BhY2VPblVzZSI+PHN0b3Agc3RvcC1jb2xvcj0iIzAwNTJDQyIvPjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzI2ODRGRiIvPjwvbGluZWFyR3JhZGllbnQ+PGNsaXBQYXRoIGlkPSJjbGlwMF8yNDBfNzAyNSI+PHJlY3Qgd2lkdGg9IjEyOCIgaGVpZ2h0PSIxMjgiIGZpbGw9IndoaXRlIi8+PC9jbGlwUGF0aD48Y2xpcFBhdGggaWQ9ImNsaXAxXzI0MF83MDI1Ij48cmVjdCB3aWR0aD0iMTI4IiBoZWlnaHQ9IjEyOCIgZmlsbD0id2hpdGUiLz48L2NsaXBQYXRoPjwvZGVmcz48L3N2Zz4=',
   zendesk:
     'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHJlY3Qgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiByeD0iNSIgZmlsbD0iI2ZmZiIvPjxzdmcgeD0iMyIgeT0iMyIgd2lkdGg9IjE4IiBoZWlnaHQ9IjE4IiB2aWV3Qm94PSIwLjAwIDAuMDAgMjU2LjAwIDI1Ni4wMCI+PGcgc3Ryb2tlLXdpZHRoPSIyLjAwIiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0iYnV0dCI+PHBhdGggc3Ryb2tlPSIjODk4OTg3IiB2ZWN0b3ItZWZmZWN0PSJub24tc2NhbGluZy1zdHJva2UiIGQ9IiBNIDEzNS4yNCAxNTUuNTQgTCAxMzcuMTQgMTUyLjE1IEEgMC41NSAwLjMxIC0yOS4wIDAgMSAxMzcuMTkgMTUyLjA3IEwgMjAzLjI1IDcyLjAyIEEgMS4wNCAxLjAzIDI1LjkgMCAwIDIwMi42NyA3MC4zNSBRIDIwMC40NiA2OS44NyAxOTguNTAgNjkuOTEgUSAxNjguMTkgNzAuNDYgMTQ1LjcxIDcwLjAwIEMgMTQyLjczIDY5Ljk0IDEzOS4xNyA3MC4yMiAxMzUuOTIgNzAuMzMgQSAxLjE0IDEuMTMgLTg5LjQgMCAwIDEzNC44NCA3MS40MCBRIDEzNC4yOCA4Mi42MCAxMzQuNjEgOTEuNTIgQyAxMzUuMTEgMTA1LjQ5IDEzNC40OCAxMTYuNjkgMTM0Ljc0IDEzMS41MCBRIDEzNC44MCAxMzQuODAgMTM0LjE4IDE0Ny4wMyBRIDEzNC4xMCAxNDguNjUgMTM0LjY3IDE1NS40MSBBIDAuMzEgMC4zMCA1Ny41IDAgMCAxMzUuMjQgMTU1LjU0IiAvPjxwYXRoIHN0cm9rZT0iIzg5ODk4NyIgdmVjdG9yLWVmZmVjdD0ibm9uLXNjYWxpbmctc3Ryb2tlIiBkPSIgTSA1Mi44NiA3Mi42NSBDIDU1LjQyIDg0Ljg5IDYyLjQ0IDk2LjczIDc0LjM5IDEwMS44NyBDIDgxLjc4IDEwNS4wNiA4OS41MyAxMDYuNTggOTcuMTcgMTAzLjkwIFEgOTcuMjYgMTAzLjg3IDEwNC40NCAxMDEuMTkgQSA3LjY5IDcuNTAgLTcwLjUgMCAwIDEwNS43NiAxMDAuNTQgQyAxMTUuMjcgOTQuNjQgMTIzLjg3IDgzLjQyIDEyMy40MSA3MS43NyBBIDEuNDQgMS40MyAtODcuNyAwIDAgMTIyLjE0IDcwLjM5IFEgMTE4LjgzIDY5Ljk4IDExNS43NSA3MC4wMCBRIDg3LjkzIDcwLjE5IDU5LjI1IDcwLjI0IFEgNTYuNDEgNzAuMjQgNTMuODQgNzEuMDEgQSAxLjQyIDEuNDAgLTE0LjUgMCAwIDUyLjg2IDcyLjY1IiAvPjxwYXRoIHN0cm9rZT0iIzg5ODk4NyIgdmVjdG9yLWVmZmVjdD0ibm9uLXNjYWxpbmctc3Ryb2tlIiBkPSIgTSAxMjIuNTUgMTg1LjIxIEEgMC45NCAwLjk0IDAuMCAwIDAgMTIzLjQ5IDE4NC4yNyBMIDEyMy40OSAxMDIuNTIgQSAwLjk0IDAuOTQgMC4wIDAgMCAxMjEuODIgMTAxLjkyIEwgNTQuMzYgMTgzLjY3IEEgMC45NCAwLjk0IDAuMCAwIDAgNTUuMDggMTg1LjIxIEwgMTIyLjU1IDE4NS4yMSIgLz48cGF0aCBzdHJva2U9IiM4OTg5ODciIHZlY3Rvci1lZmZlY3Q9Im5vbi1zY2FsaW5nLXN0cm9rZSIgZD0iIE0gMTM0Ljg4IDE4NS4wNSBMIDIwNC44OSAxODUuMjkgQSAwLjA5IDAuMDkgMC4wIDAgMCAyMDQuOTkgMTg1LjIwIEEgMzQuOTUgMzQuOTUgMC4wIDAgMCAxNzAuMTYgMTUwLjEzIEwgMTY5Ljg2IDE1MC4xMyBBIDM0Ljk1IDM0Ljk1IDAuMCAwIDAgMTM0Ljc5IDE4NC45NSBBIDAuMDkgMC4wOSAwLjAgMCAwIDEzNC44OCAxODUuMDUiIC8+PC9nPjxwYXRoIGZpbGw9IiMxMjEzMGUiIGQ9IiBNIDI1Ni4wMCAwLjAwIEwgMjU2LjAwIDI1Ni4wMCBMIDAuMDAgMjU2LjAwIEwgMC4wMCAwLjAwIEwgMjU2LjAwIDAuMDAgWiBNIDEzNS4yNCAxNTUuNTQgTCAxMzcuMTQgMTUyLjE1IEEgMC41NSAwLjMxIC0yOS4wIDAgMSAxMzcuMTkgMTUyLjA3IEwgMjAzLjI1IDcyLjAyIEEgMS4wNCAxLjAzIDI1LjkgMCAwIDIwMi42NyA3MC4zNSBRIDIwMC40NiA2OS44NyAxOTguNTAgNjkuOTEgUSAxNjguMTkgNzAuNDYgMTQ1LjcxIDcwLjAwIEMgMTQyLjczIDY5Ljk0IDEzOS4xNyA3MC4yMiAxMzUuOTIgNzAuMzMgQSAxLjE0IDEuMTMgLTg5LjQgMCAwIDEzNC44NCA3MS40MCBRIDEzNC4yOCA4Mi42MCAxMzQuNjEgOTEuNTIgQyAxMzUuMTEgMTA1LjQ5IDEzNC40OCAxMTYuNjkgMTM0Ljc0IDEzMS41MCBRIDEzNC44MCAxMzQuODAgMTM0LjE4IDE0Ny4wMyBRIDEzNC4xMCAxNDguNjUgMTM0LjY3IDE1NS40MSBBIDAuMzEgMC4zMCA1Ny41IDAgMCAxMzUuMjQgMTU1LjU0IFogTSA1Mi44NiA3Mi42NSBDIDU1LjQyIDg0Ljg5IDYyLjQ0IDk2LjczIDc0LjM5IDEwMS44NyBDIDgxLjc4IDEwNS4wNiA4OS41MyAxMDYuNTggOTcuMTcgMTAzLjkwIFEgOTcuMjYgMTAzLjg3IDEwNC40NCAxMDEuMTkgQSA3LjY5IDcuNTAgLTcwLjUgMCAwIDEwNS43NiAxMDAuNTQgQyAxMTUuMjcgOTQuNjQgMTIzLjg3IDgzLjQyIDEyMy40MSA3MS43NyBBIDEuNDQgMS40MyAtODcuNyAwIDAgMTIyLjE0IDcwLjM5IFEgMTE4LjgzIDY5Ljk4IDExNS43NSA3MC4wMC
```

---

### Incident Patch 3: `d2b01a95` (2026-12-28)
**Commit Message**: ui(mocks): add Zoma to the mock MCP logos (symptom: mcpLogos.test.ts failed on development after #1500)

#1500 added ZOMA to oss/mcp-gateway/src/logos.rs but not to the mock table the
test compares it with, so UI tests (3/6) failed on the development → staging PR.

Co-Authored-By: Claude Opus 5.5 (1M context) <[REDACTED_EMAIL]>
[synced-from-private]

**File**: `ui/shared/mocks/src/mcpLogos.ts` (modified, +2/-0)
```diff
@@ -72,6 +72,8 @@ export const MCP_LOGOS: Readonly<Record<string, string>> = {
     'data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMTI4IiBoZWlnaHQ9IjEyOCIgdmlld0JveD0iMCAwIDEyOCAxMjgiIGZpbGw9Im5vbmUiIHhtbG5zPSJodHRwOi8vd3d3LnczLm9yZy8yMDAwL3N2ZyI+PGcgY2xpcC1wYXRoPSJ1cmwoI2NsaXAwXzI0MF83MDI1KSI+PGcgY2xpcC1wYXRoPSJ1cmwoI2NsaXAxXzI0MF83MDI1KSI+PHBhdGggZmlsbC1ydWxlPSJldmVub2RkIiBjbGlwLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0xMTIuODYgMEgxNS4xM0M2LjcyIDAgMCA2LjcyIDAgMTUuMTNWMTEyLjY1QzAgMTIxLjA2IDYuNzIgMTI3Ljc5IDE1LjEzIDEyNy43OUgxMTIuNjVDMTIxLjA2IDEyNy43OSAxMjcuNzkgMTIxLjA2IDEyNy43OSAxMTIuNjVWMTUuMzRDMTI4IDYuNzIgMTIxLjI3IDAgMTEyLjg2IDBaTTU1LjA2IDkyLjI2QzU1LjA2IDk1LjAwIDUyLjc1IDk3LjMxIDUwLjAyIDk3LjMxSDI4Ljc5QzI2LjA2IDk3LjMxIDIzLjc1IDk1LjAwIDIzLjc1IDkyLjI2VjI4Ljc5QzIzLjc1IDI2LjA2IDI2LjA2IDIzLjc1IDI4Ljc5IDIzLjc1SDUwLjIzQzUyLjk2IDIzLjc1IDU1LjI3IDI2LjA2IDU1LjI3IDI4Ljc5VjkyLjI2SDU1LjA2Wk0xMDQuNDYgNjMuMDVDMTA0LjQ2IDY1Ljc4IDEwMi4zNSA2OC4wOSA5OS40MSA2OC4zMEM5OS40MSA2OC4zMCA5OS40MSA2OC4zMCA5OS4yMCA2OC4zMEg3Ny45N0M3NS4yNCA2OC4zMCA3Mi45MyA2NS45OSA3Mi45MyA2My4yNlYyOC43OUM3Mi45MyAyNi4wNiA3NS4yNCAyMy43NSA3Ny45NyAyMy43NUg5OS40MUMxMDIuMTQgMjMuNzUgMTA0LjQ2IDI2LjA2IDEwNC40NiAyOC43OVY2My4wNVoiIGZpbGw9InVybCgjcGFpbnQwX2xpbmVhcl8yNDBfNzAyNSkiLz48L2c+PC9nPjxkZWZzPjxsaW5lYXJHcmFkaWVudCBpZD0icGFpbnQwX2xpbmVhcl8yNDBfNzAyNSIgeDE9IjY0LjA0MiIgeTE9IjEyOC4wODQiIHgyPSI2NC4wNDIiIHkyPSIwIiBncmFkaWVudFVuaXRzPSJ1c2VyU3BhY2VPblVzZSI+PHN0b3Agc3RvcC1jb2xvcj0iIzAwNTJDQyIvPjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzI2ODRGRiIvPjwvbGluZWFyR3JhZGllbnQ+PGNsaXBQYXRoIGlkPSJjbGlwMF8yNDBfNzAyNSI+PHJlY3Qgd2lkdGg9IjEyOCIgaGVpZ2h0PSIxMjgiIGZpbGw9IndoaXRlIi8+PC9jbGlwUGF0aD48Y2xpcFBhdGggaWQ9ImNsaXAxXzI0MF83MDI1Ij48cmVjdCB3aWR0aD0iMTI4IiBoZWlnaHQ9IjEyOCIgZmlsbD0id2hpdGUiLz48L2NsaXBQYXRoPjwvZGVmcz48L3N2Zz4=',
   zendesk:
     'data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHJlY3Qgd2lkdGg9IjI0IiBoZWlnaHQ9IjI0IiByeD0iNSIgZmlsbD0iI2ZmZiIvPjxzdmcgeD0iMyIgeT0iMyIgd2lkdGg9IjE4IiBoZWlnaHQ9IjE4IiB2aWV3Qm94PSIwLjAwIDAuMDAgMjU2LjAwIDI1Ni4wMCI+PGcgc3Ryb2tlLXdpZHRoPSIyLjAwIiBmaWxsPSJub25lIiBzdHJva2UtbGluZWNhcD0iYnV0dCI+PHBhdGggc3Ryb2tlPSIjODk4OTg3IiB2ZWN0b3ItZWZmZWN0PSJub24tc2NhbGluZy1zdHJva2UiIGQ9IiBNIDEzNS4yNCAxNTUuNTQgTCAxMzcuMTQgMTUyLjE1IEEgMC41NSAwLjMxIC0yOS4wIDAgMSAxMzcuMTkgMTUyLjA3IEwgMjAzLjI1IDcyLjAyIEEgMS4wNCAxLjAzIDI1LjkgMCAwIDIwMi42NyA3MC4zNSBRIDIwMC40NiA2OS44NyAxOTguNTAgNjkuOTEgUSAxNjguMTkgNzAuNDYgMTQ1LjcxIDcwLjAwIEMgMTQyLjczIDY5Ljk0IDEzOS4xNyA3MC4yMiAxMzUuOTIgNzAuMzMgQSAxLjE0IDEuMTMgLTg5LjQgMCAwIDEzNC44NCA3MS40MCBRIDEzNC4yOCA4Mi42MCAxMzQuNjEgOTEuNTIgQyAxMzUuMTEgMTA1LjQ5IDEzNC40OCAxMTYuNjkgMTM0Ljc0IDEzMS41MCBRIDEzNC44MCAxMzQuODAgMTM0LjE4IDE0Ny4wMyBRIDEzNC4xMCAxNDguNjUgMTM0LjY3IDE1NS40MSBBIDAuMzEgMC4zMCA1Ny41IDAgMCAxMzUuMjQgMTU1LjU0IiAvPjxwYXRoIHN0cm9rZT0iIzg5ODk4NyIgdmVjdG9yLWVmZmVjdD0ibm9uLXNjYWxpbmctc3Ryb2tlIiBkPSIgTSA1Mi44NiA3Mi42NSBDIDU1LjQyIDg0Ljg5IDYyLjQ0IDk2LjczIDc0LjM5IDEwMS44NyBDIDgxLjc4IDEwNS4wNiA4OS41MyAxMDYuNTggOTcuMTcgMTAzLjkwIFEgOTcuMjYgMTAzLjg3IDEwNC40NCAxMDEuMTkgQSA3LjY5IDcuNTAgLTcwLjUgMCAwIDEwNS43NiAxMDAuNTQgQyAxMTUuMjcgOTQuNjQgMTIzLjg3IDgzLjQyIDEyMy40MSA3MS43NyBBIDEuNDQgMS40MyAtODcuNyAwIDAgMTIyLjE0IDcwLjM5IFEgMTE4LjgzIDY5Ljk4IDExNS43NSA3MC4wMCBRIDg3LjkzIDcwLjE5IDU5LjI1IDcwLjI0IFEgNTYuNDEgNzAuMjQgNTMuODQgNzEuMDEgQSAxLjQyIDEuNDAgLTE0LjUgMCAwIDUyLjg2IDcyLjY1IiAvPjxwYXRoIHN0cm9rZT0iIzg5ODk4NyIgdmVjdG9yLWVmZmVjdD0ibm9uLXNjYWxpbmctc3Ryb2tlIiBkPSIgTSAxMjIuNTUgMTg1LjIxIEEgMC45NCAwLjk0IDAuMCAwIDAgMTIzLjQ5IDE4NC4yNyBMIDEyMy40OSAxMDIuNTIgQSAwLjk0IDAuOTQgMC4wIDAgMCAxMjEuODIgMTAxLjkyIEwgNTQuMzYgMTgzLjY3IEEgMC45NCAwLjk0IDAuMCAwIDAgNTUuMDggMTg1LjIxIEwgMTIyLjU1IDE4NS4yMSIgLz48cGF0aCBzdHJva2U9IiM4OTg5ODciIHZlY3Rvci1lZmZlY3Q9Im5vbi1zY2FsaW5nLXN0cm9rZSIgZD0iIE0gMTM0Ljg4IDE4NS4wNSBMIDIwNC44OSAxODUuMjkgQSAwLjA5IDAuMDkgMC4wIDAgMCAyMDQuOTkgMTg1LjIwIEEgMzQuOTUgMzQuOTUgMC4wIDAgMCAxNzAuMTYgMTUwLjEzIEwgMTY5Ljg2IDE1MC4xMyBBIDM0Ljk1IDM0Ljk1IDAuMCAwIDAgMTM0Ljc5IDE4NC45NSBBIDAuMDkgMC4wOSAwLjAgMCAwIDEzNC44OCAxODUuMDUiIC8+PC9nPjxwYXRoIGZpbGw9IiMxMjEzMGUiIGQ9IiBNIDI1Ni4wMCAwLjAwIEwgMjU2LjAwIDI1Ni4wMCBMIDAuMDAgMjU2LjAwIEwgMC4wMCAwLjAwIEwgMjU2LjAwIDAuMDAgWiBNIDEzNS4yNCAxNTUuNTQgTCAxMzcuMTQgMTUyLjE1IEEgMC41NSAwLjMxIC0yOS4wIDAgMSAxMzcuMTkgMTUyLjA3IEwgMjAzLjI1IDcyLjAyIEEgMS4wNCAxLjAzIDI1LjkgMCAwIDIwMi42NyA3MC4zNSBRIDIwMC40NiA2OS44NyAxOTguNTAgNjkuOTEgUSAxNjguMTkgNzAuNDYgMTQ1LjcxIDcwLjAwIEMgMTQyLjczIDY5Ljk0IDEzOS4xNyA3MC4yMiAxMzUuOTIgNzAuMzMgQSAxLjE0IDEuMTMgLTg5LjQgMCAwIDEzNC44NCA3MS40MCBRIDEzNC4yOCA4Mi42MCAxMzQuNjEgOTEuNTIgQyAxMzUuMTEgMTA1LjQ5IDEzNC40OCAxMTYuNjkgMTM0Ljc0IDEzMS41MCBRIDEzNC44MCAxMzQuODAgMTM0LjE4IDE0Ny4wMyBRIDEzNC4xMCAxNDguNjUgMTM0LjY3IDE1NS40MSBBIDAuMzEgMC4zMCA1Ny41IDAgMCAxMzUuMjQgMTU1LjU0IFogTSA1Mi44NiA3Mi42NSBDIDU1LjQyIDg0Ljg5IDYyLjQ0IDk2LjczIDc0LjM5IDEwMS44NyBDIDgxLjc4IDEwNS4wNiA4OS41MyAxMDYuNTggOTcuMTcgMTAzLjkwIFEgOTcuMjYgMTAzLjg3IDEwNC40NCAxMDEuMTkgQSA3LjY5IDcuNTAgLTcwLjUgMCAwIDEwNS43NiAxMDAuNTQgQyAxMTUuMjcgOTQuNjQgMTIzLjg3IDgzLjQyIDEyMy40MSA3MS43NyBBIDEuNDQgMS40MyAtODcuNyAwIDAgMTIyLjE0IDcwLjM5IFEgMTE4LjgzIDY5Ljk4IDExNS43NSA3MC4wMC
```

#### Recent Merged Pull Requests:
- **PR #410** (closed): test(mcp): align permission round trip with current gateway contracts (@Sharathvc23)
- **PR #409** (closed): feat(server): optionally refuse unknown migration history at startup (@Sharathvc23)
- **PR #408** (closed): fix(agent-proxy): preserve standard MCP routing metadata (@Sharathvc23)
- **PR #400** (2026-12-07): feat(evals): add C language support to replay eval harness (@samirahamed-27)
- **PR #398** (closed): BUILDATATHON (@pratyushjaiswal0806-dot)
- **PR #394** (2026-12-07): evals: Python (pytest) support for replay evals, and tasks from commit history (@Sohan258oss)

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

## X. Coding sessions: fix review findings on PR 1340

**RULE**:
When implementing operations in `server/src/coding/carried_cards.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Nasiko-Labs/nasiko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `dbbae992`: Coding sessions: fix review findings on PR 1340. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `server/src/coding/carried_cards.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// for the next connection and answered since. The newest such card, claimed ([`claim`]); `None`
/// when there is none.
    db: &PgPool,
    let card = cards
        .max_by_key(|card| card.created_at)?;
    claim(db, card.id).await.then_some(card)
}

/// Take the [`CARRIED`] mark off the card `id` as a connection takes it up, so its answer reaches
/// the agent once: a request asked again later with the same id (a retry, another reconnect, a
/// harness that reuses ids) gets a card of its own. A card still pending is taken up whatever its
/// mark, and is marked again if this connection leaves it open too. `false` when an answered card
/// was claimed by another connection first, or the claim could not be written (the request is then
/// asked anew rather than answered by a card that may have reached the agent already).
async fn claim(db: &PgPool, id: Uuid) -> bool {
    let claimed = sqlx::query(
        "UPDATE hitl_requests SET question = question - $2 \
         WHERE id = $1 AND (status = 'pending' OR question ? $2)",
    )
    .bind(id)
    .bind(CARRIED)
    .execute(db)
    .await;
    match claimed {
        Ok(done) => done.rows_affected() == 1,
        Err(e) => {
   
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// for the next connection and answered since. The newest such card; `None` when there is none.
    cards
        .max_by_key(|card| card.created_at)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `dbbae992` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

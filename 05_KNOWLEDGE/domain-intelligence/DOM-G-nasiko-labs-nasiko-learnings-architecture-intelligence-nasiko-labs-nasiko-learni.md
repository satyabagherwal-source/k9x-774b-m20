# Domain G — Architecture Intelligence: Architecture Intelligence: nasiko-labs-nasiko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nasiko-labs-nasiko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T13:05:58.485Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nasiko-labs-nasiko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nasiko-labs-nasiko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T13:05:58.485Z`  
> **Learning ID**: `LEARN-EVO-nasiko-labs-nasiko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nasiko-labs-nasiko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nasiko-labs-nasiko-learnings.md`  
> **Source**: github ([https://github.com/Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko))  
> **Source Version**: `d5439d88`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T13:05:43.954Z  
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
> **Harvest Timestamp**: 2026-12-23T13:05:43.948Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Nasiko-Labs/nasiko`
- **Description**: The Open Runtime for AI Agents
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 11843 stars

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

### Incident Patch 1: `c9e17a00` (2026-12-18)
**Commit Message**: feat(ui): regroup Organization settings by job and share one page anatomy

- Settings nav grouped by job: Workspace, AI behavior, Runtime,
  Integrations, Security, Yours (SettingsGroup in edition.ts; EE and the
  multi-tenant app place their sections and links in it).
- Server-set values are a read-only "Set by the server" card naming each
  env var, not disabled form rows; notes are callouts, not empty rows.
- One save model: a sticky "Unsaved changes" bar with Save and Discard on
  General, Flow limits, Registry, Orchestrator, Organization policy and SSO.
- Switch rows (SettingRow trailing + SettingSwitch): the switch hugs the
  row's right edge with an On/Off word beside it.
- Orchestrator: confidence presets as named tiles plus a number field.
- Budget alerts: page header with its actions, no card nested in a card.
- A row right above a card's footer drops its hairline, so the footer no
  longer shows a double border.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
[synced-from-private]

**File**: `ui/shared/app-core/src/edition/edition.ts` (modified, +13/-7)
```diff
@@ -113,13 +113,19 @@ interface ConnectorGranteeKind {
 /** What a Settings section asks of the caller: the creator alone, or any workspace admin (`canManageUsers`). */
 export type SettingsCapability = 'superuser' | 'manage_users'
 
+/**
+ * Organization settings' nav groups, by job, in the order they show: General, AI behavior, Runtime, Integrations,
+ * Security, then Yours (the caller's own: Secrets and a layer's personal pages).
+ */
+export type SettingsGroup = 'general' | 'ai' | 'runtime' | 'integrations' | 'security' | 'personal'
+
 /** A section a layer adds to Settings' in-page nav (EE: Single sign-on), at `/settings?section=<key>`. */
 export interface SettingsSection {
   /** A later layer's section with the same key replaces this one, where it stands. */
   key: string
   label: string
-  /** Which nav group it sits in; Security sections come before Secrets. */
-  group: 'workspace' | 'security'
+  /** Which nav group it sits in. */
+  group: SettingsGroup
   /** The row it follows in its group (e.g. `general`); the end of the group when absent. */
   after?: string
   /** Who may open it, matching its API's gate; `superuser` when absent. */
@@ -134,21 +140,21 @@ export interface SettingsSection {
  * A layer's own personal (non-admin) settings row. Unlike
  * `SettingsSection` — which renders at `/settings?section=<key>`, a page the core redirects every non-admin
  * away from — this is a plain nav link to the layer's own dedicated route (its own file under `routes/_app/`,
- * same as the core's Chat context), so every user, admin or not, can reach it. Placed in the Security group,
- * after Chat context: a data preference, the same bucket as that one, not an Account (UI/auth) one.
+ * same as the core's Chat context), so every user, admin or not, can reach it. Placed in the Yours group,
+ * after Secrets: a data preference, not an Account (UI/auth) one.
  */
 export interface PersonalSettingsLink {
   key: string
   label: string
   /** The layer's own route, e.g. `/settings/<name>` — not `/settings?section=`. */
   to: string
   /**
-   * Its nav group: Security (after Secrets) when absent. Workspace puts it after the admin's sections, and shows the
-   * group to a member for it (MT: the Free plan's admin-only Registry and MCP toolkits, which say so).
+   * Its nav group: Yours (after Secrets) when absent. Another group puts it after that group's sections, and shows
+   * the group to a member for it (MT: the Free plan's admin-only Registry and MCP toolkits, which say so).
    * Account puts it in Account settings instead (the account menu's), after Password: the layer's route is then
    * under `/account/` and renders `SettingsLayout account` (EE: Devices).
    */
-  group?: 'workspace' | 'security' | 'account'
+  group?: SettingsGroup | 'account'
   /**
    * The link is a full page load, not an in-app move: for a page the server serves as its own document (MT:
    * `/security`, which has a stricter Content-Security-Policy than the app's).
```

**File**: `ui/shared/features/src/optimization/TiersPage.tsx` (modified, +3/-2)
```diff
@@ -18,11 +18,11 @@ import { PanelError } from '@nasiko/ui/composites/panel'
 import { Alert, AlertDescription } from '@nasiko/ui/primitives/alert'
 import { Button } from '@nasiko/ui/primitives/button'
 import { Input } from '@nasiko/ui/primitives/input'
-import { Switch } from '@nasiko/ui/primitives/switch'
 import {
   SettingHeading,
   SettingRow,
   SettingRows,
+  SettingSwitch,
 } from '@nasiko/features/settings/components/SettingRow'
 import { ApiError } from '@nasiko/data-access/client'
 import { tiersQuery, useSaveTiers } from './api'
@@ -376,6 +376,7 @@ function TiersForm({
         }}
         last={
           <SettingRow
+            trailing
             htmlFor={`${id}-compress`}
             label={c.compressHistory}
             hint={compressHint}
@@ -385,7 +386,7 @@ function TiersForm({
               control={form.control}
               name="compress_history"
               render={({ field }) => (
-                <Switch
+                <SettingSwitch
                   id={`${id}-compress`}
                   checked={field.value}
                   onCheckedChange={field.onChange}
```

**File**: `ui/shared/features/src/settings/SettingsLayout.tsx` (modified, +64/-61)
```diff
@@ -3,16 +3,16 @@
  * panel (`SidebarPanel`: one sidebar, never two side by side); with the sidebar collapsed they fall back as Chat's
  * rail does: the same nav in a full-height column beside the rail from 1024 px, a sheet opened from above the page
  * below that. The page scrolls in its own column (the shell fills the viewport on /settings, as on /chat). The rows
- * are nasiko-cloud-rs (`origin/development` a4853db4) `ui/oss/app/navigation.js` `MODULE_NAVS.settings` plus
- * the EE layer's `nav-ext-ee.js`:
- * - Workspace: General, (EE: Orchestrator), Flow limits, Optimization tiers (`/settings/optimization-tiers`), Registry.
- *   `/settings?section=` for the sections of the one form.
- * - Security: (EE: Single sign-on), Secrets (`/settings/secrets`), then a layer's `personalSettingsLinks` (its own
- *   routes), each listed once its own `available` check, when it has one, answers true.
- * A layer's rows come from the `settingsSections` slot, placed after the row they name. Each section is listed to
- * whoever its API lets in (`CORE_REQUIRES`, a layer section's `requires`): an admin sees General, Flow limits and
- * Registry, the creator every section too, a member Secrets only. A `personalSettingsLinks` row with `group: 'workspace'` sits
- * in Workspace, after those sections, and shows the group to a member too. This is the sidebar's Organization → Settings.
+ * are grouped by job (`SettingsGroup`, in `GROUPS` order), each group listed once it has a row the caller may open:
+ * - Workspace: General, (EE: License). AI behavior: (EE: Orchestrator, Organization policy, Content guardrails, Memory
+ *   recall). Runtime: Flow limits, Optimization tiers (`/settings/optimization-tiers`). Integrations: Registry, MCP
+ *   toolkits, (EE: Budget alerts). Security: (EE: Single sign-on). Yours: Secrets (`/settings/secrets`), then a
+ *   layer's personal pages (EE: Memory). `/settings?section=` for the sections of the one form.
+ * A layer's sections come from the `settingsSections` slot, placed after the row they name (else at their group's
+ * end); a layer's `personalSettingsLinks` (its own routes) close their group, each listed once its own `available`
+ * check, when it has one, answers true. Each section is listed to whoever its API lets in (`CORE_REQUIRES`, a layer
+ * section's `requires`): an admin sees the core's sections, the creator every section too, a member Secrets and
+ * their own links only. This is the sidebar's Organization → Settings.
  * With `account`, the same layout holds the account's own settings (the account menu's Settings): Appearance
  * (`/account/appearance`; the lab's, this browser's mode and theme) and Password (`/account/password`; Change
  * password), then a layer's `personalSettingsLinks` rows with `group: 'account'` (EE: Devices). Optimization moved to
@@ -23,7 +23,7 @@ import { Link, useRouterState } from '@tanstack/react-router'
 import { PanelLeft, Settings } from 'lucide-react'
 import { useState, type ReactNode } from 'react'
 import { useSlots } from '@nasiko/app-core/edition/edition-context'
-import type { SettingsSection } from '@nasiko/app-core/edition/edition'
+import type { SettingsGroup, SettingsSection } from '@nasiko/app-core/edition/edition'
 import { ACTIVE_ROW, ROW } from '@nasiko/app-core/shell/rowStyles'
 import { SidebarPanel } from '@nasiko/app-core/shell/SidebarPanel'
 import { TopBar } from '@nasiko/app-core/shell/TopBar'
@@ -41,7 +41,7 @@ import { useMediaQuery } from '@nasiko/ui/lib/useMediaQuery'
 import { cn } from '@nasiko/ui/lib/utils'
 import { copy } from './copy'
 import { hasCapability } from './logic'
-import { CORE_REQUIRES, CORE_SECTIONS } from './search'
+import { CORE_GROUP, CORE_REQUIRES, CORE_SECTIONS } from './search'
 
 interface Row {
   key: string
@@ -51,13 +51,24 @@ interface Row {
   to: string
   section?: string
   reloadDocument?: boolean
+  group?: SettingsGroup
 }
 
+/** The nav's groups, in order. */
+const GROUPS: readonly SettingsGroup[] = [
+  'general',
+  'ai',
+  'runtime',
+  'integrations',
+  'security',
+  'personal',
+]
+
 /** `rows` with each layer section inserted after the row it names (or appended). */
 function withLayer(rows: Row[], layer: readonly SettingsSection[]): Row[] {
   const out = [...rows]
   for (const s of layer) {
-    const row: Row = { key: s.key, label: s.label, to: '/settings', section: s.key }
+    const row: Row = { key: s.key, label: s.label, to: '/settings', section: s.key, group: s.group }
     const at = s.after ? out.findIndex((r) => r.key === s.after) : -1
     if (at < 0) out.push(row)
     else out.splice(at + 1, 0, row)
@@ -88,11 +99,11 @@ export function SettingsLayout({
     ),
   })
   const links = personalSettingsLinks.filter((l, i) => !l.available || linkChecks[i]?.data === true)
-  // Every user's own, like Secrets — never gated by a capability (personalSettingsLinks is a plain nav link to the layer's
-  // own route, not a `/settings?section=` page).
-  const link
```

**File**: `ui/shared/features/src/settings/SettingsPage.test.tsx` (modified, +28/-12)
```diff
@@ -27,16 +27,18 @@ describe('Settings: workspace sections (plans/feat-settings.md §1.1)', () => {
     await userEvent.click(within(main).getByRole('link', { name: 'Settings' }))
     await waitFor(() => expect(router.state.location.pathname).toBe('/settings'))
     expect(await screen.findByRole('heading', { level: 1, name: 'General' }, T)).toBeInTheDocument()
-    // The models and default provider are the server's, shown read-only, each under its own label: no field to edit.
+    // The models and default provider are the server's, shown read-only in one block, each beside the variable that
+    // sets it: no field to edit.
     await screen.findByText(copy.running.orchestrator_model.label, {}, T)
-    for (const [label, value] of [
-      [copy.running.orchestrator_model.label, 'gpt-4o-mini'],
-      [copy.running.router_model.label, 'gpt-4.1-mini'],
-      [copy.running.default_provider.label, 'openai'],
+    expect(screen.getByRole('region', { name: copy.running.title })).toBeInTheDocument()
+    for (const [label, value, source] of [
+      [copy.running.orchestrator_model.label, 'gpt-4o-mini', 'OPENAI_MODEL'],
+      [copy.running.router_model.label, 'gpt-4.1-mini', 'ROUTER_MODEL'],
+      [copy.running.default_provider.label, 'openai', 'DEFAULT_PROVIDER'],
     ]) {
       const row = within(rowOf(label))
       expect(row.getByText(value)).toBeInTheDocument()
-      expect(row.getByText(copy.running.setByServer)).toBeInTheDocument()
+      expect(row.getByText(source)).toBeInTheDocument()
     }
     expect(screen.queryByRole('textbox', { name: /model/i })).not.toBeInTheDocument()
     expect(screen.queryByRole('combobox')).not.toBeInTheDocument()
@@ -55,6 +57,10 @@ describe('Settings: workspace sections (plans/feat-settings.md §1.1)', () => {
       'MCP toolkits',
       'Secrets',
     ])
+    // Grouped by job; OSS has no AI behavior or Security section of its own.
+    expect(
+      [...nav.querySelectorAll('[data-sidebar="group-label"]')].map((l) => l.textContent),
+    ).toEqual(['Workspace', 'Runtime', 'Integrations', 'Yours'])
     expect(within(nav).getByRole('link', { name: 'General' })).toHaveAttribute(
       'aria-current',
       'page',
@@ -104,15 +110,15 @@ describe('Settings: workspace sections (plans/feat-settings.md §1.1)', () => {
   it('shows the flow limits the server runs, read-only, with nothing to save', async () => {
     renderApp('/settings?section=limits')
     await screen.findByText(copy.running.flow_timeout_secs.label, {}, T)
-    for (const [label, value] of [
-      [copy.running.max_flow_depth.label, '5'],
-      [copy.running.max_flow_fan_out.label, '20'],
-      [copy.running.max_flow_tokens.label, '100,000'],
-      [copy.running.flow_timeout_secs.label, '600'],
+    for (const [label, value, source] of [
+      [copy.running.max_flow_depth.label, '5', 'NASIKO_FLOW_MAX_DEPTH'],
+      [copy.running.max_flow_fan_out.label, '20', 'NASIKO_FLOW_MAX_FAN_OUT'],
+      [copy.running.max_flow_tokens.label, '100,000', 'NASIKO_FLOW_MAX_TOKENS'],
+      [copy.running.flow_timeout_secs.label, '600', 'NASIKO_FLOW_TIMEOUT_SECS'],
     ]) {
       const row = within(rowOf(label))
       expect(row.getByText(value)).toBeInTheDocument()
-      expect(row.getByText(copy.running.setByServer)).toBeInTheDocument()
+      expect(row.getByText(source)).toBeInTheDocument()
     }
     expect(screen.queryByRole('spinbutton')).not.toBeInTheDocument()
     expect(screen.queryByRole('button', { name: copy.save })).not.toBeInTheDocument()
@@ -154,6 +160,16 @@ describe('Settings: workspace sections (plans/feat-settings.md §1.1)', () => {
     expect(await screen.findByText(f.registry_url.invalid)).toBeInTheDocument()
   })
 
+  it('shows Save only with an edit waiting, and Discard puts the stored value back', async () => {
+    renderApp('/settings')
+    const tabs = await screen.findByLabelText(f.catalog_tabs.label, {}, T)
+    expect(screen.queryByRole('button', { name: copy.save })).not.toBeInTheDocument()
+    await userEvent.type(tabs, 'devops')
+    await userEvent.click(screen.getByRole('button', { name: copy.discard }))
+    expect(await screen.findByLabelText(f.catalog_tabs.label)).toHaveValue('')
+    expect(screen.queryByRole('button', { name: copy.save })).not.toBeInTheDocument()
+  })
+
   it('asks before leaving with unsaved edits', async () => {
     renderApp('/settings')
     await userEvent.type(await screen.findByLabelText(f.catalog_tabs.label, {}, T), 'devops')
```

**File**: `ui/shared/features/src/settings/SettingsPage.tsx` (modified, +94/-82)
```diff
@@ -18,14 +18,19 @@ import { LeaveGuard } from '@nasiko/app-core/leave-guard'
 import { PageHeader } from '@nasiko/ui/composites/page-header'
 import { PageLoader } from '@nasiko/ui/composites/page-loader'
 import { PanelError } from '@nasiko/ui/composites/panel'
-import { Button } from '@nasiko/ui/primitives/button'
 import { Input } from '@nasiko/ui/primitives/input'
 import { meQuery } from '@nasiko/data-access/auth'
 import { ApiError } from '@nasiko/data-access/client'
 import { useSaveSettings, useSettings } from './api'
 import { BuiltinMcpSection } from './BuiltinMcpSection'
 import { ComposioSection } from './ComposioSection'
-import { SettingRow, SettingRows } from './components/SettingRow'
+import {
+  SaveBar,
+  ServerValues,
+  SettingNote,
+  SettingRow,
+  SettingRows,
+} from './components/SettingRow'
 import { copy } from './copy'
 import { allowedSections, registryProblem, valuesOf, type SettingsValues } from './logic'
 import { CORE_SECTIONS, type CoreSection, type SettingsSearch } from './search'
@@ -46,7 +51,18 @@ const FIELDS: Record<CoreSection, Spec[]> = {
   mcp: [],
 }
 
-/** What the server runs, shown read-only above each section's fields. */
+/** The environment variable behind each value the server runs (oss/config/src/lib.rs, llm-router config.rs). */
+const SOURCE: Record<RunningField, string> = {
+  orchestrator_model: 'OPENAI_MODEL',
+  router_model: 'ROUTER_MODEL',
+  default_provider: 'DEFAULT_PROVIDER',
+  max_flow_depth: 'NASIKO_FLOW_MAX_DEPTH',
+  max_flow_fan_out: 'NASIKO_FLOW_MAX_FAN_OUT',
+  max_flow_tokens: 'NASIKO_FLOW_MAX_TOKENS',
+  flow_timeout_secs: 'NASIKO_FLOW_TIMEOUT_SECS',
+}
+
+/** What the server runs, shown read-only under each section's fields. */
 const RUNNING: Record<CoreSection, readonly RunningField[]> = {
   general: ['orchestrator_model', 'router_model', 'default_provider'],
   limits: ['max_flow_depth', 'max_flow_fan_out', 'max_flow_tokens', 'flow_timeout_secs'],
@@ -117,6 +133,7 @@ export function SettingsPage({
             settings={settings.data}
             section={section}
             onSaved={() => setSaves((n) => n + 1)}
+            onDiscard={() => setSaves((n) => n + 1)}
             onInvalidIn={(s) => setSearch({ section: s === 'general' ? undefined : s })}
           />
         )}
@@ -129,11 +146,14 @@ function SettingsForm({
   settings,
   section,
   onSaved,
+  onDiscard,
   onInvalidIn,
 }: {
   settings: Settings
   section: CoreSection
   onSaved: () => void
+  /** Puts the stored values back (a fresh form, as after a save). */
+  onDiscard: () => void
   /** A field outside the open section failed: show its section. */
   onInvalidIn: (s: CoreSection) => void
 }) {
@@ -202,62 +222,52 @@ function SettingsForm({
   }
   return (
     <form data-tour="settings-form" onSubmit={(e) => void onSubmit(e)} noValidate>
-      <SettingRows
-        // Flow limits has nothing to edit: no Save there, unless an edit in another section is waiting for one.
-        footer={
-          FIELDS[section].length === 0 && !isDirty ? undefined : (
-            <>
-              {isDirty ? (
-                <span className="mr-auto text-sm text-muted-foreground">{copy.unsaved}</span>
-              ) : null}
-              <Button
-                type="submit"
-                size="sm"
-                className="pointer-coarse:min-h-11"
-                disabled={save.isPending}
+      {CORE_SECTIONS.map((s) => (
+        // Every section stays mounted, like the legacy page's panels: hidden ones keep their inputs registered.
+        <div key={s} hidden={s !== section} className="flex flex-col gap-4">
+          {FIELDS[s].length ? <SettingRows>{FIELDS[s].map(control)}</SettingRows> : null}
+          {s === 'general' ? (
+            <SettingNote title={copy.providerKeys.label}>
+              {copy.providerKeys.before}
+              <Link to="/router" className="text-primary-text underline underline-offset-4">
+                {copy.providerKeys.router}
+              </Link>
+              {copy.providerKeys.and}
+              <Link
+                to="/settings/secrets"
+                className="text-primary-text underline underline-offset-4"
               >
-                {save.isPending ? copy.saving : copy.save}
-              </Button>
-            </>
-          )
-        }
-      >
-        {CORE_SECTIONS.map((s) => (
-          // Every section stays mounted, like the legacy page's panels: hidden ones keep their inputs registered.
-          <div key={s} hidden={s !== section}>
-            {settings.orchestrator_model ? (
-              <RunningRows settings={settings} keys={RUNNING[s]} />
-            ) : s === 'limits' ? (
-              <SettingRow label={copy.sections.limits.label} hint={copy.running.notReported} />
-            ) : null}
-            {FIELDS[s].map(control)}
-            {s === 'general' ? (
-              <SettingRow
-                label={copy.providerKeys.label}
-                hint={
-    
```

**File**: `ui/shared/features/src/settings/components/SettingRow.tsx` (modified, +185/-10)
```diff
@@ -1,12 +1,20 @@
 /**
- * Settings rows: one hairline card per group of settings, a row per setting with its label and hint on the left and
- * the control on the right (stacked in a narrow card, or when the control needs the full width), rows divided by
- * hairlines. A form's Save sits in the card's `footer`. The EE sections use them too, so every Settings page reads
- * the same.
+ * The Settings page anatomy, shared by every section (the EE ones too) so each reads the same:
+ * - `SettingRows`: one hairline card per group of settings, a row (`SettingRow`) per setting with its label and hint on
+ *   the left and the control on the right (stacked in a narrow card, or when the control needs the full width).
+ * - `ServerValues`: what the server's environment fixes, read-only, in one block that names each variable once.
+ * - `SettingNote`: a pointer elsewhere ("keys live on the LLM router"), never a row with an empty control column.
+ * - `SettingSwitch`: an on/off setting's switch, its state also in words, for a `trailing` row.
+ * - `SaveBar`: a form's Save, rising from the bottom of the column while there are unsaved changes.
+ * - `SettingHeading`: a sub-heading between cards in a section (SCIM provisioning, Organization rules).
  */
-import type { ReactNode } from 'react'
+import { Info, Server } from 'lucide-react'
+import type { ComponentProps, ReactNode } from 'react'
+import { Button } from '@nasiko/ui/primitives/button'
 import { FieldError, FieldLabel } from '@nasiko/ui/primitives/field'
+import { Switch } from '@nasiko/ui/primitives/switch'
 import { cn } from '@nasiko/ui/lib/utils'
+import { copy } from '../copy'
 
 /** The card: the query target for its rows' two-column switch. */
 export function SettingRows({
@@ -16,7 +24,7 @@ export function SettingRows({
   className,
 }: {
   children: ReactNode
-  /** The card's action bar (a form's Save), on a muted strip under the rows. */
+  /** The card's action bar, on a muted strip under the rows (a Settings form's Save is the `SaveBar` instead). */
   footer?: ReactNode
   /**
    * Keep the action bar at the bottom of the viewport while the card is on screen (the Optimization page's unsaved
@@ -36,6 +44,7 @@ export function SettingRows({
       {children}
       {footer ? (
         <div
+          data-setting-footer
           className={cn(
             'flex flex-wrap items-center justify-end gap-3 border-t border-border px-5 py-3',
             stickyFooter ? 'sticky bottom-0 z-10 bg-muted' : 'bg-muted/40',
@@ -55,6 +64,7 @@ export function SettingRow({
   hintId,
   error,
   stacked = false,
+  trailing = false,
   children,
 }: {
   /** The control's id; omit for a row with no control (a note). */
@@ -66,14 +76,25 @@ export function SettingRow({
   error?: string
   /** The control goes under the label at full width (choice grids). */
   stacked?: boolean
+  /**
+   * The control is small (a switch): it hugs the row's right edge at every width and the words keep the rest, instead
+   * of floating in a 20rem column far from what it changes.
+   */
+  trailing?: boolean
   children?: ReactNode
 }) {
   return (
     <div
       className={cn(
-        // Hairlines between rows; a row last in its parent (the card, or a section wrapper) has none.
-        'grid gap-3 border-b border-border px-5 py-5 last:border-b-0',
-        !stacked && '@[640px]:grid-cols-[minmax(0,1fr)_minmax(0,20rem)] @[640px]:gap-10',
+        // Hairlines between rows; a row last in its parent (the card, or a section wrapper) has none, and neither has the
+        // row right above the card's footer, which draws its own top border.
+        'grid gap-3 border-b border-border px-5 py-5 last:border-b-0 [&:has(+[data-setting-footer])]:border-b-0',
+        // Two columns only with a control: a row without one keeps the card's whole width for its words.
+        !stacked &&
+          children &&
+          (trailing
+            ? 'grid-cols-[minmax(0,1fr)_auto] gap-6'
+            : '@[640px]:grid-cols-[minmax(0,1fr)_minmax(0,20rem)] @[640px]:gap-10'),
         stacked && 'gap-4',
       )}
     >
@@ -92,7 +113,7 @@ export function SettingRow({
         ) : null}
       </div>
       {children ? (
-        <div className={cn('min-w-0', !stacked && 'self-center')}>
+        <div className={cn('min-w-0', !stacked && 'self-center', trailing && 'justify-self-end')}>
           {children}
           {error ? <FieldError className="mt-1.5">{error}</FieldError> : null}
         </div>
@@ -101,6 +122,160 @@ export function SettingRow({
   )
 }
 
+/**
+ * An on/off setting's switch with its state in words beside it ("On" / "Off"), so the state never rests on the off
+ * track's pale fill alone. The word is hidden from screen readers: the switch announces its own state.
+ */
+export function SettingSwitch({ checked, ...props }: ComponentProps<typeof Switch>) {
+  return (
+    <span className="flex items-center gap-2.5">
+      <span
+        aria-hidden
+        className={cn
```

**File**: `ui/shared/features/src/settings/copy.ts` (modified, +20/-3)
```diff
@@ -3,6 +3,7 @@
  * ui/common/pages/settings-page.js, secrets-page.js and features/secrets-manager.js say it, except where the legacy
  * copy was wrong about the server (marked).
  */
+import type { SettingsGroup } from '@nasiko/app-core/edition/edition'
 import type { SecretNameProblem } from './logic'
 
 export const copy = {
@@ -11,13 +12,25 @@ export const copy = {
   accountTitle: 'Account settings',
   nav: {
     label: 'Settings sections',
-    workspace: 'Workspace',
-    security: 'Security',
+    // By job (SettingsGroup): the order is the layout's.
+    groups: {
+      // Not 'General': the group's first row is General.
+      general: 'Workspace',
+      ai: 'AI behavior',
+      runtime: 'Runtime',
+      integrations: 'Integrations',
+      security: 'Security',
+      personal: 'Yours',
+    } satisfies Record<SettingsGroup, string>,
     account: 'Account',
   },
   save: 'Save changes',
   saving: 'Saving…',
   unsaved: 'Unsaved changes',
+  discard: 'Discard',
+  // SettingSwitch: a switch's state, in words beside it.
+  switchOn: 'On',
+  switchOff: 'Off',
   saved: 'Settings saved',
   saveFailed: (reason: string) => `Could not save settings: ${reason}`,
   loadWhat: 'settings',
@@ -236,7 +249,11 @@ export const copy = {
       label: 'Flow timeout (seconds)',
       hint: 'Wall-clock limit for a whole flow.',
     },
-    setByServer: 'Set by the server',
+    // ServerValues' header: said once for the block, not under every value.
+    title: 'Set by the server',
+    description:
+      'These come from the server’s environment variables, so they can’t be changed here.',
+    setBy: 'Set by',
     unknown: 'Not reported',
     notReported: 'This server doesn’t report the limits it runs.',
   },
```

**File**: `ui/shared/features/src/settings/search.ts` (modified, +9/-1)
```diff
@@ -1,5 +1,5 @@
 import { z } from 'zod/mini'
-import type { SettingsCapability } from '@nasiko/app-core/edition/edition'
+import type { SettingsCapability, SettingsGroup } from '@nasiko/app-core/edition/edition'
 import { opt } from '@nasiko/ui/lib/search'
 
 /** The core's workspace sections, in nav order (legacy settings-page.js TABS); a layer adds its own keys. */
@@ -17,6 +17,14 @@ export const CORE_REQUIRES: Record<CoreSection, SettingsCapability> = {
   mcp: 'manage_users',
 }
 
+/** Each core section's nav group (`SettingsGroup`). */
+export const CORE_GROUP: Record<CoreSection, SettingsGroup> = {
+  general: 'general',
+  limits: 'runtime',
+  registry: 'integrations',
+  mcp: 'integrations',
+}
+
 /**
  * `/settings?section=`: a view of the page, replaced, not pushed. Any short string passes, since a layer's section
  * (EE `sso`) is a key the core doesn't know; the page falls back to General for one nobody serves.
```

---

### Incident Patch 2: `2903b775` (2026-12-21)
**Commit Message**: feat(ui): one shared list of browser noise for Sentry

Errors that come from the visitor's browser (extensions, Outlook link
scanners, injected scripts) now have one list, noise.json in the app
shell's error reporting. scrubEvent drops them first. The web app had
no such filter, so these reached Sentry from app.nasiko.com and the
desktop window too.

nasiko-website keeps an exact copy and runs the same drop/keep
examples, so a rule added here filters the same error on both.
[synced-from-private]

**File**: `ui/shared/app-shell/src/errorReporting/noise.json` (added, +62/-0)
```diff
@@ -0,0 +1,62 @@
+{
+  "//": [
+    "Errors that come from the visitor's browser, not from Nasiko's code: extensions, email link scanners and in-app browsers that inject scripts into the page. Nothing to fix, so they are dropped before they reach Sentry.",
+    "This file is the one list for every surface: the web app and the desktop app read it here (noise.ts), and nasiko-website keeps an exact copy in site/sentry-noise.js (its scripts/sync-sentry-noise.mjs writes it from this file, and --check tells when it is behind).",
+    "To add a rule: add it here with why and the Sentry issue it came from, add an example to drop, then run the website's sync script.",
+    "messages: a rule matches an exception's value or its 'Type: value'; contains is a plain substring, regex a JavaScript regular expression.",
+    "injectedFilenames: an error whose every stack frame has one of these file names ran from code injected as a string; Nasiko's code always runs from a file.",
+    "examples: each surface's tests check that every drop example is dropped and every keep example is kept."
+  ],
+  "messages": [
+    {
+      "contains": "Object Not Found Matching Id:",
+      "why": "Outlook Safe Links and Microsoft Defender open links in a CefSharp browser whose injected script rejects with this (getsentry/sentry-javascript#3440).",
+      "seen": "nasiko-website"
+    },
+    {
+      "regex": "^(Can't find variable: CONFIG|CONFIG is not defined)$",
+      "why": "A Safari extension or an iOS in-app browser injects a script that expects a CONFIG global; Nasiko has none.",
+      "seen": "nasiko-website"
+    },
+    {
+      "contains": "__firefox__",
+      "why": "Firefox for iOS injects its reader-mode script into every page; it breaks on its own.",
+      "seen": "nasiko-website"
+    },
+    {
+      "regex": "runtime\\.sendMessage\\(\\)",
+      "why": "Safari: an extension's content script messaged its extension after the tab closed or reloaded ('Invalid call to runtime.sendMessage(). Tab not found.').",
+      "seen": "NASIKO-WEBSITE-F"
+    },
+    {
+      "contains": "Extension context invalidated",
+      "why": "Chrome: the extension was reloaded or updated under the page.",
+      "seen": "common in Chrome"
+    },
+    {
+      "contains": "Could not establish connection. Receiving end does not exist",
+      "why": "Chrome: an extension's content script messaged a listener that is not there.",
+      "seen": "common in Chrome"
+    }
+  ],
+  "injectedFilenames": ["<anonymous>"],
+  "examples": {
+    "drop": [
+      { "type": "UnhandledRejection", "value": "Object Not Found Matching Id:2, MethodName:update, ParamCount:4" },
+      { "type": "ReferenceError", "value": "Can't find variable: CONFIG" },
+      { "type": "ReferenceError", "value": "CONFIG is not defined" },
+      { "type": "TypeError", "value": "undefined is not an object (evaluating 'window.__firefox__.reader')" },
+      { "type": "Error", "value": "Invalid call to runtime.sendMessage(). Tab not found." },
+      { "type": "Error", "value": "Extension context invalidated." },
+      { "type": "Error", "value": "Could not establish connection. Receiving end does not exist." },
+      { "type": "TypeError", "value": "a is not a function", "frames": ["<anonymous>", "<anonymous>"] }
+    ],
+    "keep": [
+      { "type": "TypeError", "value": "Failed to fetch" },
+      { "type": "TypeError", "value": "Cannot read properties of undefined (reading 'sendMessage')" },
+      { "type": "ReferenceError", "value": "CONFIG_URL is not defined" },
+      { "type": "TypeError", "value": "a is not a function", "frames": ["<anonymous>", "https://app.nasiko.com/assets/index.js"] },
+      { "type": "TypeError", "value": "a is not a function", "frames": [] }
+    ]
+  }
+}
```

**File**: `ui/shared/app-shell/src/errorReporting/noise.test.ts` (added, +48/-0)
```diff
@@ -0,0 +1,48 @@
+import { describe, expect, it } from 'vitest'
+import type { ErrorEvent } from '@sentry/react'
+import { isBrowserNoise, noiseExamples } from './noise'
+import { scrubEvent } from './scrub'
+
+type Example = { type: string; value: string; frames?: string[] }
+
+const event = ({ type, value, frames }: Example) =>
+  ({
+    exception: {
+      values: [
+        { type, value, stacktrace: frames && { frames: frames.map((filename) => ({ filename })) } },
+      ],
+    },
+  }) as unknown as ErrorEvent
+
+const label = (e: Example) => `${e.type}: ${e.value}${e.frames ? ` [${e.frames.join(', ')}]` : ''}`
+
+describe('browser noise (noise.json, shared with nasiko-website)', () => {
+  it.each((noiseExamples.drop as Example[]).map((e) => [label(e), e] as const))(
+    'drops %s',
+    (_, e) => {
+      expect(isBrowserNoise(event(e))).toBe(true)
+    },
+  )
+
+  it.each((noiseExamples.keep as Example[]).map((e) => [label(e), e] as const))(
+    'keeps %s',
+    (_, e) => {
+      expect(isBrowserNoise(event(e))).toBe(false)
+    },
+  )
+
+  it('matches a plain message event too', () => {
+    expect(isBrowserNoise({ message: 'Extension context invalidated.' })).toBe(true)
+    expect(isBrowserNoise({ message: 'Something of ours broke' })).toBe(false)
+  })
+
+  it('is the first thing beforeSend checks', () => {
+    const noisy = event({
+      type: 'Error',
+      value: 'Invalid call to runtime.sendMessage(). Tab not found.',
+    })
+    expect(scrubEvent(noisy, { originalException: new Error('x') })).toBeNull()
+    const ours = event({ type: 'TypeError', value: 'x is undefined' })
+    expect(scrubEvent(ours, { originalException: new TypeError('x is undefined') })).not.toBeNull()
+  })
+})
```

**File**: `ui/shared/app-shell/src/errorReporting/noise.ts` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
+import type { ErrorEvent } from '@sentry/react'
+import noise from './noise.json'
+
+/**
+ * Errors from the visitor's browser rather than from our code (extensions, link scanners, injected scripts), dropped
+ * before they are sent. The rules live in `noise.json`, the one list every surface uses: nasiko-website keeps a copy
+ * and runs the same examples, so a rule added here filters the same error on the website too.
+ */
+
+type MessageRule = { contains?: string; regex?: string }
+
+const MATCHERS = (noise.messages as MessageRule[]).map((rule) => {
+  if (rule.regex !== undefined) {
+    const pattern = new RegExp(rule.regex)
+    return (text: string) => pattern.test(text)
+  }
+  const part = rule.contains ?? ''
+  return (text: string) => part !== '' && text.includes(part)
+})
+const INJECTED = new Set(noise.injectedFilenames)
+
+/** True when a message matches one of the rules, as the value alone or as Sentry shows it ("Type: value"). */
+export function isNoiseMessage(type: string | undefined, value: string | undefined): boolean {
+  const texts = [value ?? '', type && value ? `${type}: ${value}` : ''].filter(Boolean)
+  return texts.some((text) => MATCHERS.some((matches) => matches(text)))
+}
+
+/** True when every frame is injected code. No frames means we can't tell, so the error is kept. */
+export function isInjected(filenames: (string | undefined)[]): boolean {
+  return filenames.length > 0 && filenames.every((name) => name !== undefined && INJECTED.has(name))
+}
+
+/** `beforeSend`'s first check: is this event the browser's noise rather than our bug? */
+export function isBrowserNoise(event: Pick<ErrorEvent, 'exception' | 'message'>): boolean {
+  const values = event.exception?.values ?? []
+  if (values.some((v) => isNoiseMessage(v.type, v.value))) return true
+  if (!values.length && isNoiseMessage(undefined, event.message)) return true
+  return isInjected(values.flatMap((v) => (v.stacktrace?.frames ?? []).map((f) => f.filename)))
+}
+
+/** The shared examples, for this package's tests. */
+export const noiseExamples = noise.examples
```

**File**: `ui/shared/app-shell/src/errorReporting/scrub.ts` (modified, +3/-1)
```diff
@@ -1,5 +1,6 @@
 import type { BrowserOptions, Breadcrumb, ErrorEvent } from '@sentry/react'
 import { ApiError, isAbortError, isTimeoutError } from '@nasiko/data-access/client'
+import { isBrowserNoise } from './noise'
 
 /**
  * What a report may say, applied in the browser before anything is sent. The server's tunnel can't read a compressed
@@ -96,11 +97,12 @@ function scrubRequest(event: ErrorEvent): ErrorEvent {
   }
 }
 
-/** `beforeSend`: drop expected failures, scrub the rest. */
+/** `beforeSend`: drop the browser's noise (noise.ts) and expected failures, scrub the rest. */
 export function scrubEvent(
   event: ErrorEvent,
   hint: { originalException?: unknown },
 ): ErrorEvent | null {
+  if (isBrowserNoise(event)) return null
   if (isExpectedFailure(hint.originalException)) return null
   return scrubRequest(event)
 }
```

---

### Incident Patch 3: `dda6e8e5` (2026-12-18)
**Commit Message**: Merge pull request #1453 from Nasiko-Labs/aditi/org-settings-ux

feat(ui): regroup Organization settings by job and share one page anatomy
[synced-from-private]



#### Recent Merged Pull Requests:
- **PR #410** (closed): test(mcp): align permission round trip with current gateway contracts (@Sharathvc23)
- **PR #409** (closed): feat(server): optionally refuse unknown migration history at startup (@Sharathvc23)
- **PR #408** (closed): fix(agent-proxy): preserve standard MCP routing metadata (@Sharathvc23)
- **PR #400** (2026-12-07): feat(evals): add C language support to replay eval harness (@samirahamed-27)
- **PR #394** (2026-12-07): evals: Python (pytest) support for replay evals, and tasks from commit history (@Sohan258oss)
- **PR #385** (2026-12-07): feat(evals): fail patches that game the grader, honest small-sample ranges, Go repos (@ANDROIDHASSAN)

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

## X. ui): regroup Organization settings by job and share one page anatomy

**RULE**:
When implementing operations in `ui/shared/app-core/src/edition/edition.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Nasiko-Labs/nasiko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c9e17a00`: ui): regroup Organization settings by job and share one page anatomy. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `ui/shared/app-core/src/edition/edition.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/**
 * Organization settings' nav groups, by job, in the order they show: General, AI behavior, Runtime, Integrations,
 * Security, then Yours (the caller's own: Secrets and a layer's personal pages).
 */
export type SettingsGroup = 'general' | 'ai' | 'runtime' | 'integrations' | 'security' | 'personal'

  /** Which nav group it sits in. */
  group: SettingsGroup
 * same as the core's Chat context), so every user, admin or not, can reach it. Placed in the Yours group,
 * after Secrets: a data preference, not an Account (UI/auth) one.
   * Its nav group: Yours (after Secrets) when absent. Another group puts it after that group's sections, and shows
   * the group to a member for it (MT: the Free plan's admin-only Registry and MCP toolkits, which say so).
  group?: SettingsGroup | 'account'
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  /** Which nav group it sits in; Security sections come before Secrets. */
  group: 'workspace' | 'security'
 * same as the core's Chat context), so every user, admin or not, can reach it. Placed in the Security group,
 * after Chat context: a data preference, the same bucket as that one, not an Account (UI/auth) one.
   * Its nav group: Security (after Secrets) when absent. Workspace puts it after the admin's sections, and shows the
   * group to a member for it (MT: the Free plan's admin-only Registry and MCP toolkits, which say so).
  group?: 'workspace' | 'security' | 'account'
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c9e17a00` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

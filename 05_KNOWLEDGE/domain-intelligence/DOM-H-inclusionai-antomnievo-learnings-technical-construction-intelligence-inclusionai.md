# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: inclusionai-antomnievo-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "inclusionai-antomnievo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T03:48:37.905Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-inclusionai-antomnievo-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [inclusionai-antomnievo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T03:48:37.905Z`  
> **Learning ID**: `LEARN-EVO-inclusionai-antomnievo-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 90%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from inclusionai-antomnievo-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/inclusionai-antomnievo-learnings.md`  
> **Source**: github ([https://github.com/inclusionAI/AntOmniEvo](https://github.com/inclusionAI/AntOmniEvo))  
> **Source Version**: `c93d85bc`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T03:48:08.907Z  
> **Learning ID**: `learn-github-inclusionai-antomnievo`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): inclusionAI/AntOmniEvo

> **Canonical Artifact**: `07_PROJECT_LEARNING/inclusionai-antomnievo-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/inclusionAI/AntOmniEvo](https://github.com/inclusionAI/AntOmniEvo))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-24T03:48:08.764Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `inclusionAI/AntOmniEvo`
- **Description**: An auto-evolution framework that optimizes anything — your 7×24 team of algorithm engineers.
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: pyproject.toml, README.md
- **Stars / Engagement**: 1232 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `antomnievo/common/utils/analysis_parser.py`
```
"""Parse RunAnalysis JSON from Claude Code raw output and validate entries.

Extracts the RunAnalysis JSON that the model produces from the stream-json
output, using multiple extraction strategies for robustness.
"""

import json
import re

from antomnievo.model.candidate_data import RunAnalysis

_VAGUE_PHRASES = [
    "the answer was wrong",
    "the answer was correct",
    "the system made a mistake",
    "the system performed well",
    "the system performed poorly",
    "failed to answer correctly",
]


def parse_analysis_from_output(raw_output: str, expected_data_id: str) -> RunAnalysis:
    """Extract RunAnalysis JSON from Claude Code stream-json output.

    Scans the raw output for a JSON object containing the expected data_id.
    Tries multiple extraction strategies:
    1. Search for JSON in markdown code fences
    2. Find a JSON object containing "data_id" by brace tracking
    3. Direct JSON parse of the final result event text

    Raises ValueError if no valid JSON can be extracted.
    """
    # Extract text content from stream-json events
    texts = _extract_texts_from_stream_json(raw_output)
    # Process in reverse order — the final result is most likely to contain the JSON
    for text in reversed(texts):
        result = _try_extract_json(text, expected_data_id)
        if result:
            return result

    raise ValueError(
        f"Could not extract RunAnalysis JSON for data_id={expected_data_id} "
        f"from output ({len(raw_output)} chars)"
    )


def _extract_texts_from_stream_json(raw_output: str) -> list[str]:
    """Extract all text content from stream-json output lines.

    Collects text from:
    - assistant events (model text content blocks)
    - result events (final result text)
    """
    texts: list[str] = []
    for line in raw_output.strip().splitlines():
        line = line.strip()
        if not line:
            continue
        try:
            event = json.loads(line)
        except json.JSONDecodeError:
            continue

        event_type = event.get("type")

        if event_type == "assistant":
            message = event.get("message", {})
            for block in message.get("content", []):
                if block.get("type") == "text":
                    text = block.get("text", "")
                    if text:
                        texts.append(text)

        elif event_type == "result":
            result_text = event.get("result", "")
            if result_text:
                texts.append(result_text)

    return texts


def _try_extract_json(text: str, expected_data_id: str) -> RunAnalysis | None:
    """Try to extract a RunAnalysis from a text string using multiple strategies."""
    # Try 1: Direct parse
    try:
        data = json.loads(text.strip())
        if isinstance(data, dict) and data.get("data_id") == expected_data_id:
            return RunAnalysis.model_validate(data)
    except (json.JSONDecodeError, Exception):
        pass

    # Try 2: Extract from markdown code fence
    fence_match = re.search(r"```(?:json)?\s*\n(.*?)\n\s*```", text, re.DOTALL)
    if fence_match:
        try:
            data = json.loads(fence_match.group(1).strip())
            if isinstance(data, dict) and data.get("data_id") == expected_data_id:
                return RunAnalysis.model_validate(data)
        except (json.JSONDecodeError, Exception):
            pass

    # Try 3: Find a JSON object containing "data_id" by brace tracking
    start = text.find('{"data_id"')
    if start == -1:
        start = text.find('{\n  "data_id"')
    if start == -1:
        start = text.find('{"data_id"'.replace('"', '“'))
    if start >= 0:
        complete = _extract_complete_json(text, start)
        if complete:
            try:
                data = json.loads(complete)
                if isinstance(data, dict) and data.get("data_id") == expected_data_id:
                    return RunAnalysis.model_validate(data)
            except (json.JSONDecodeError, Exception):
                pass

    return None


def _extract_complete_json(text: str, start: int) -> str | None:
    """Extract a complete JSON object starting at position start by tracking braces."""
    depth = 0
    in_string = False
    escape = False
    for i in range(start, len(text)):
        c = text[i]
        if escape:
            escape = False
            continue
        if c == "\\" and in_string:
            escape = True
            continue
        if c == '"' and not escape:
            in_string = not in_string
            continue
        if in_string:
            continue
        if c == "{":
            depth += 1
        elif c == "}":
            depth -= 1
            if depth == 0:
                return text[start : i + 1]
    return None


def validate_analysis_entry(analysis: RunAnalysis) -> list[str]:
    """Validate a RunAnalysis entry. Returns list of error messages (empty if valid)."""
    errors: list[str] = []
    prefix = f"data_id={analysis.data_id!r}"

    for i, item in enumerate(analysis.trajectory_analysis):
        if not item or not item.strip():
            errors.append(f"{prefix}: trajectory_analysis[{i}] is empty")
            continue
        low = item.lower()
        for vague in _VAGUE_PHRASES:
            if vague in low and len(item) < len(vague) + 20:
                errors.append(f"{prefix}: trajectory_analysis[{i}] is too vague: {item!r}")
                break

    for j, action in enumerate(analysis.actions):
        for action_field in ("file", "operation", "artifact_issue", "change", "resolves"):
            value = getattr(action, action_field, "")
            if not value:
                errors.append(f"{prefix}: actions[{j}].{action_field} is empty")
                continue
            if not isinstance(value, str):
                continue
            low = value.lower()
            for vague in _VAGUE_PHRASES:
                if vague in low and len(value) < len(vague) + 20:
                    errors.append(f"{prefix}: actions[{j}].{action_field} is too vague: {value!r}")
                    break

    return errors

```

### Core Architecture Module: `antomnievo/common/utils/concurrency_pool.py`
```
"""Async concurrency slot pool.

Unlike ``asyncio.Semaphore``, supports acquiring/releasing N slots atomically,
so callers can reserve a variable-sized chunk of a shared budget.
"""
from __future__ import annotations

import asyncio


class ConcurrencyPool:
    """Shared async slot pool. Acquire/release N slots atomically."""

    def __init__(self, total: int):
        if total <= 0:
            raise ValueError(f"total must be > 0, got {total}")
        self._total = total
        self._available = total
        self._cond = asyncio.Condition()

    @property
    def total(self) -> int:
        return self._total

    @property
    def available(self) -> int:
        return self._available

    async def set_total(self, total: int) -> None:
        if total <= 0:
            raise ValueError(f"total must be > 0, got {total}")
        async with self._cond:
            delta = total - self._total
            self._total = total
            self._available += delta
            if delta > 0:
                self._cond.notify_all()

    async def acquire(self, n: int) -> None:
        if n <= 0:
            return
        if n > self._total:
            raise ValueError(f"requested {n} slots exceeds total {self._total}")
        async with self._cond:
            while self._available < n:
                await self._cond.wait()
            self._available -= n

    async def release(self, n: int) -> None:
        if n <= 0:
            return
        async with self._cond:
            self._available = min(self._total, self._available + n)
            self._cond.notify_all()

    def slot(self, n: int) -> _PoolSlot:
        """Async context manager that holds *n* slots for its scope."""
        return _PoolSlot(self, n)


class _PoolSlot:
    def __init__(self, pool: ConcurrencyPool, n: int):
        self._pool = pool
        self._n = n

    async def __aenter__(self) -> ConcurrencyPool:
        await self._pool.acquire(self._n)
        return self._pool

    async def __aexit__(self, exc_type, exc, tb) -> None:
        await self._pool.release(self._n)

```

### Core Architecture Module: `antomnievo/common/utils/errors.py`
```
"""Error types and error/retry classification shared by the coding-agent backends.

Single home for the exceptions the agent layer raises and for deciding whether
a gateway error is retryable, fatal, or unknown — so this logic is not
duplicated inside the individual backend modules.

Pi and its gateway (antchat/litellm) fail transiently: 429 rate-limit, 5xx,
"overloaded", "too many requests". These clear on their own after a short wait,
so re-invoking is worth it. Auth/permission failures (401/403) are NOT transient
— retrying wastes time and never succeeds — so they surface immediately.
Unknown errors are also not retried, to avoid masking real bugs (agent/import
failures) with retries. Pi itself does no internal 429 retry (verified in
@mariozechner/pi-coding-agent), so without this layer a single rate-limit hit
aborts the whole propose phase.
"""

import asyncio
import logging

from tenacity import retry_if_exception

logger = logging.getLogger(__name__)

MAX_RETRY_ATTEMPTS: int = 5

# Substrings (matched case-insensitively) that mark a transient, retryable
# gateway error. Matched against the Pi subprocess stderr (which surfaces in
# the RuntimeError message from invoke_pi_coding_agent) and against
# Trajectory.errors entries parsed from a clean Pi exit.
_RETRYABLE_MARKERS: tuple[str, ...] = (
    "429", "rate limit", "rate_limit", "ratelimit", "too many requests",
    "retry-after", "retry_after", "overloaded", "service unavailable",
    "temporarily unavailable", "try again", "502", "503", "504",
    "bad gateway", "gateway timeout",
    "connection error", "connection reset", "connection refused",
    "connection closed", "connect timeout",
)
# Substrings that mark a non-transient auth/permission failure. Checked first:
# if any is present the error is 'fatal' regardless of concurrent retryable
# markers (e.g. a "401" output bundled with "rate limit" text still stays
# fatal — retrying won't fix the auth problem).
_FATAL_MARKERS: tuple[str, ...] = (
    "401", "403", "unauthorized", "forbidden", "invalid api key",
    "invalid_api_key", "not authorized", "authentication",
)


class AgentTimeoutError(asyncio.TimeoutError):
    """An agent subprocess exceeded its timeout and was killed."""


class AgentOutputBudgetExceededError(RuntimeError):
    """An agent subprocess emitted more output than the configured cap.

    Subclasses RuntimeError so it joins the single exception-based retry path,
    but its message deliberately contains no ``_RETRYABLE_MARKERS``, so
    ``classify_agent_error`` rates it 'unknown' and ``is_retryable_agent_error``
    is False — a runaway output loop is a bug, not a transient gateway error,
    and retrying it would just burn the budget again.
    """


class AgentEmptyResponseError(RuntimeError):
    """Pi's model returned repeated empty responses (transient gateway overload).

    Distinct from message-based classification: an empty assistant message
    carries no error text, so nothing matches ``_RETRYABLE_MARKERS`` and the
    failure would slip past ``classify_agent_error`` as 'unknown' — never retried,
    never surfaced in ``trajectory.errors`` (Pi exits 0). Detected by shape via
    ``find_degenerate_ending`` and raised as this type so it joins the same
    retry path as 429s.
    """


def classify_agent_error(text: str) -> str:
    """Classify an agent/gateway error string as ``'retryable'``, ``'fatal'``, or ``'unknown'``.

    ``'retryable'`` — transient (429 / rate-limit / 5xx / overloaded): wait + retry.
    ``'fatal'``     — auth/permission (401/403): surface immediately, do not retry.
    ``'unknown'``   — neither: surface immediately (don't mask real bugs with retries).
    """
    if not text:
        return "unknown"
    low = text.lower()
    if any(m in low for m in _FATAL_MARKERS):
        return "fatal"
    if any(m in low for m in _RETRYABLE_MARKERS):
        return "retryable"
    return "unknown"


def is_retryable_agent_error(exc: BaseException) -> bool:
    """True for transient RuntimeErrors (429 / rate-limit / 5xx) and for
    ``AgentEmptyResponseError`` (repeated empty model responses — transient
    gateway overload by shape, no error text to classify). Auth (401/403)
    and unknown errors return False — not retried (retrying auth is pointless,
    retrying unknowns masks bugs)."""
    if isinstance(exc, AgentEmptyResponseError):
        return True
    return isinstance(exc, RuntimeError) and classify_agent_error(str(exc)) == "retryable"


# Retry only on transient exceptions. Callers that surface a transient result
# (e.g. a clean Pi exit whose parsed trajectory carries a rate-limit error) should
# raise a RuntimeError so it joins this single retry path — see
# ``PiCodingAgentProposer._invoke_pi_once``. Matches the repo's kira_agent
# retry-on-exception idiom.
RETRYABLE = retry_if_exception(is_retryable_agent_error)


def log_retry_sleep(retry_state) -> None:
    """tenacity ``before_sleep`` hook: log one line before each backoff sleep."""
    wait = retry_state.next_action.sleep if retry_state.next_action else 0.0
    outcome = retry_state.outcome
    exc = outcome.exception() if outcome is not None else None
    cause = str(exc)[:200] if exc is not None else "transient error"
    logger.warning(
        f"Pi transient error (attempt {retry_state.attempt_number}/"
        f"{MAX_RETRY_ATTEMPTS}), retrying in {wait:.1f}s: {cause}"
    )

```

### Core Architecture Module: `antomnievo/common/utils/fs_utils.py`
```
import os


def get_latest_mtime(dir_path: str) -> float:
    """Return the most recent modification time of any file under dir_path."""
    latest = 0.0
    for root, _, files in os.walk(dir_path):
        for fname in files:
            fpath = os.path.join(root, fname)
            try:
                mt = os.path.getmtime(fpath)
                if mt > latest:
                    latest = mt
            except OSError:
                continue
    return latest


def is_noise(name: str) -> bool:
    """True for an entry that is editor / VCS / interpreter noise.

    Hidden entries (leading dot) and Python bytecode caches (``__pycache__``)
    are never part of a tunable artifact.
    """
    return name.startswith(".") or name == "__pycache__"


def snapshot_files(dir_path: str) -> dict[str, tuple[int, int]]:
    """Return ``{relative_path: (mtime_ns, size)}`` for every file under dir_path.

    Comparing two snapshots detects added, modified, and deleted files; the
    latest mtime alone misses deletions, since removing a file leaves the
    remaining files' timestamps unchanged.

    Entries for which ``is_noise`` holds are skipped, so that merely importing
    the artifacts is not mistaken for mutating them.
    """
    snapshot: dict[str, tuple[int, int]] = {}
    for root, dirs, files in os.walk(dir_path):
        dirs[:] = [d for d in dirs if not is_noise(d)]
        for fname in files:
            if is_noise(fname):
                continue
            fpath = os.path.join(root, fname)
            try:
                st = os.stat(fpath)
            except OSError:
                continue
            snapshot[os.path.relpath(fpath, dir_path)] = (st.st_mtime_ns, st.st_size)
    return snapshot


def file_written_since(path: str, since_ts: float, eps: float = 1e-3) -> bool:
    """True if `path` exists and was modified at or after `since_ts` (epoch seconds).

    Used to verify an agent actually (re)wrote its output file during its run —
    a pre-existing stale file does not count. `eps` tolerates coarse filesystem
    timestamp granularity.
    """
    try:
        return os.path.getmtime(path) >= since_ts - eps
    except OSError:
        return False

```

### Core Architecture Module: `antomnievo/common/utils/json_utils.py`
```
import json
from typing import Any, Dict, List


def parse_jsonl_file(file_path: str, encoding: str = 'utf-8') -> List[Dict[str, Any]]:
    """
    解析JSONL文件，返回所有行的列表

    Args:
        file_path: JSONL文件路径
        encoding: 文件编码，默认utf-8

    Returns:
        包含所有JSON对象的列表 (list[Dict[str, Any]])
    """
    data_list = []

    with open(file_path, 'r', encoding=encoding) as file:
        for line_num, line in enumerate(file, start=1):
            line = line.strip()
            if not line:  # 跳过空行
                continue

            try:
                json_obj = json.loads(line)
                data_list.append(json_obj)
            except json.JSONDecodeError as e:
                print(f"警告: 第{line_num}行JSON格式错误: {e}")
                continue

    return data_list

```

### Core Architecture Module: `antomnievo/common/utils/param_utils.py`
```
from __future__ import annotations

import dataclasses
import enum

_SECRET_KEYS = {"api_key", "secret", "token", "password"}


def _mask_secrets(d: dict) -> dict:
    for k, v in list(d.items()):
        if any(s in k for s in _SECRET_KEYS):
            d[k] = "***" if v else None
        elif isinstance(v, dict):
            _mask_secrets(v)
    return d


def extract_params(obj: object) -> dict:
    """Auto-extract serializable init parameters from an object.

    Handles plain attributes, dataclass fields, and nested objects.
    Masks values whose key matches a known secret pattern.
    """
    attrs = {}
    if dataclasses.is_dataclass(obj) and not isinstance(obj, type):
        attrs = dataclasses.asdict(obj)
    else:
        for k, v in vars(obj).items():
            if k.startswith("_"):
                if dataclasses.is_dataclass(v) and not isinstance(v, type):
                    attrs[k.lstrip("_")] = dataclasses.asdict(v)
                continue
            if isinstance(v, (str, int, float, bool, type(None), list)):
                attrs[k] = v
            elif isinstance(v, enum.Enum):
                attrs[k] = v.value
            elif dataclasses.is_dataclass(v) and not isinstance(v, type):
                attrs[k] = dataclasses.asdict(v)
    return _mask_secrets(attrs)

```

### Core Architecture Module: `antomnievo/common/utils/pydantic_desc.py`
```
from __future__ import annotations

import types
from datetime import datetime
from typing import get_args, get_origin

from pydantic import BaseModel

_TYPE_DISPLAY: dict[type, str] = {
    str: "str",
    int: "int",
    float: "float",
    bool: "bool",
    datetime: "datetime",
    list: "list",
    types.NoneType: "null",
}


def display_type(ann) -> str:
    if ann in _TYPE_DISPLAY:
        return _TYPE_DISPLAY[ann]
    origin = get_origin(ann)
    if origin is list:
        args = get_args(ann)
        if args:
            inner = args[0].__name__ if hasattr(args[0], "__name__") else str(args[0])
            return f"list[{inner}]"
        return "list"
    # Union / Optional (e.g. Optional[str] -> str or null)
    if origin is types.UnionType:
        args = get_args(ann)
        parts = [display_type(a) for a in args if a is not type(None)]
        return " or ".join(parts) if parts else "null"
    # typing.Union (Python 3.9 compat)
    try:
        import typing
        if origin is typing.Union:
            args = get_args(ann)
            parts = [display_type(a) for a in args if a is not type(None)]
            return " or ".join(parts) if parts else "null"
    except AttributeError:
        pass
    if hasattr(ann, "__name__"):
        return ann.__name__
    return str(ann)


def is_pydantic_model(cls) -> bool:
    return isinstance(cls, type) and issubclass(cls, BaseModel)


def sub_model_fields(model_cls: type[BaseModel], indent: str = "  ", _visited: frozenset[type] | None = None) -> str:
    if _visited is None:
        _visited = frozenset()
    _visited = _visited | {model_cls}

    lines = []
    for fname, finfo in model_cls.model_fields.items():
        ann = finfo.annotation
        type_str = display_type(ann)
        desc = finfo.description or ""
        lines.append(f"{indent}- **{fname}** ({type_str}): {desc}" if desc else f"{indent}- **{fname}** ({type_str})")

        sub_cls = None
        origin = get_origin(ann)
        if origin is list:
            args = get_args(ann)
            if args and is_pydantic_model(args[0]):
                sub_cls = args[0]
        elif is_pydantic_model(ann):
            sub_cls = ann
        if sub_cls and sub_cls not in _visited:
            lines.append(sub_model_fields(sub_cls, indent=indent + "  ", _visited=_visited))

    return "\n".join(lines)


def model_fields_description(model_cls: type[BaseModel]) -> str:
    visited: frozenset[type] = frozenset({model_cls})
    lines = []
    for name, info in model_cls.model_fields.items():
        ann = info.annotation
        type_str = display_type(ann)
        desc = info.description or ""
        lines.append(f"- **{name}** ({type_str}): {desc}" if desc else f"- **{name}** ({type_str})")

        sub_cls = None
        origin = get_origin(ann)
        if origin is list:
            args = get_args(ann)
            if args and is_pydantic_model(args[0]):
                sub_cls = args[0]
        elif is_pydantic_model(ann):
            sub_cls = ann
        if sub_cls and sub_cls not in visited:
            lines.append(sub_model_fields(sub_cls, _visited=visited))

    return "\n".join(lines)

```

### Core Architecture Module: `antomnievo/common/utils/subprocess_utils.py`
```
"""Subprocess helpers shared by the coding-agent backends."""

import asyncio
import contextlib
import logging
import os
import signal
import subprocess

from antomnievo.common.utils.errors import AgentTimeoutError

logger = logging.getLogger(__name__)

_REAP_GRACE_SECONDS = 5.0


def _descendant_pids(pid: int) -> list[int]:
    """Return every descendant pid of ``pid`` (children, grandchildren, ...).

    Uses ``ps`` so no extra dependency is needed; returns an empty list when
    ``ps`` is unavailable, in which case only the direct child is killed.
    """
    try:
        out = subprocess.run(
            ["ps", "-eo", "pid=,ppid="], capture_output=True, text=True, check=False,
        ).stdout
    except OSError:
        return []
    children: dict[int, list[int]] = {}
    for line in out.splitlines():
        parts = line.split()
        if len(parts) != 2 or not all(p.isdigit() for p in parts):
            continue
        children.setdefault(int(parts[1]), []).append(int(parts[0]))
    found: list[int] = []
    stack = [pid]
    while stack:
        for child in children.get(stack.pop(), []):
            found.append(child)
            stack.append(child)
    return found


def kill_process_tree(process: asyncio.subprocess.Process) -> None:
    """SIGKILL ``process`` and every process it spawned.

    Coding agents run tools in their own child processes (shells, node, python);
    killing only the agent would leave those running. The agent stays in our
    process group on purpose, so Ctrl+C in the terminal still reaches it.
    """
    if process.returncode is not None:
        return
    for pid in _descendant_pids(process.pid):
        with contextlib.suppress(ProcessLookupError, PermissionError):
            os.kill(pid, signal.SIGKILL)
    with contextlib.suppress(ProcessLookupError):
        process.kill()


async def communicate_with_timeout(
    process: asyncio.subprocess.Process, timeout: float, label: str,
) -> tuple[bytes, bytes]:
    """Bound ``process.communicate()``; kill and reap on timeout or cancellation.

    ``asyncio.wait_for`` alone only cancels the *await* — the subprocess keeps
    running (and, for a coding agent, keeps consuming tokens and editing files
    after the caller has already given up on it).

    Raises:
        AgentTimeoutError: the process did not finish within ``timeout`` seconds.
        asyncio.CancelledError: the caller cancelled the wait; propagated after cleanup.
    """
    try:
        return await asyncio.wait_for(process.communicate(), timeout=timeout)
    except (asyncio.TimeoutError, asyncio.CancelledError) as exc:
        cancelled = isinstance(exc, asyncio.CancelledError)
        if cancelled:
            logger.info(f"{label} cancelled; killing pid {process.pid} and its children")
        else:
            logger.error(f"{label} exceeded its {timeout}s timeout; killing pid {process.pid} and its children")
        kill_process_tree(process)
        # Salvage what the process had already written before the kill: an
        # agent's streamed output shows exactly where it was when it hung (pi
        # in --mode json emits one NDJSON event per turn/tool call). The
        # writers are dead now, so a fresh communicate() drains the buffered
        # bytes until EOF; whatever isn't readable within the grace window is
        # lost, but a hang's last turn is always preserved for the post-mortem.
        stdout, stderr = b"", b""
        try:
            stdout, stderr = await asyncio.wait_for(
                process.communicate(), timeout=_REAP_GRACE_SECONDS)
        except (asyncio.TimeoutError, RuntimeError, ProcessLookupError):
            logger.warning(
                f"{label} pid {process.pid} did not exit within {_REAP_GRACE_SECONDS}s of SIGKILL")
        if cancelled:
            raise
        stdtail = stdout.decode(errors="replace")[-4000:]
        if stdtail:
            logger.error(f"{label} partial stdout before kill:\n{stdtail}")
        errtail = stderr.decode(errors="replace")[-1000:]
        if errtail:
            logger.error(f"{label} partial stderr before kill:\n{errtail}")
        raise AgentTimeoutError(
            f"{label} timed out after {timeout}s; pid {process.pid} and its children were killed"
        ) from None

```

### Core Architecture Module: `antomnievo/common/utils/trajectory_parser.py`
```
"""Parse agent CLI output (stream-json / Pi JSON mode / eddy) into Trajectory + UsageStats.

Provides:
- parse_stream_json: Claude Code stream-json → Trajectory parsing
- parse_pi_json_output: Pi Coding Agent JSON mode → Trajectory parsing
- parse_eddy_trajectory: eddy agent trajectory dict → Trajectory parsing
"""

import json
import logging
from collections.abc import Iterable
from datetime import datetime
from typing import Any

from antomnievo.model.trajectory import Span, Trajectory
from antomnievo.model.usage_stats import UsageStats

logger = logging.getLogger(__name__)


def parse_stream_json(raw_output: str) -> tuple[Trajectory, UsageStats]:
    """Parse Claude Code stream-json output into a Trajectory and UsageStats.

    Each line of raw_output is a JSON event. Supported event types:
    - "assistant": model turn with text and/or tool_use content blocks
    - "user": tool_result content blocks (matched by tool_use_id)
    - "result": final result text (attached to last model span) with usage stats

    Returns:
        A tuple of (Trajectory, UsageStats).
    """
    root_spans: list[Span] = []
    current_model_span: Span | None = None
    tool_result_map: dict[str, str] = {}
    stats = UsageStats()
    errors: list[str] = []

    for line in raw_output.strip().splitlines():
        line = line.strip()
        if not line:
            continue
        try:
            event = json.loads(line)
        except json.JSONDecodeError:
            continue

        event_type = event.get("type")

        if event_type == "assistant":
            message = event.get("message", {})
            content: list[dict[str, Any]] = message.get("content", [])

            model_span = Span(
                name="model",
                span_type="model",
                input=None,
                start_time=datetime.now(),
            )
            tool_spans: list[Span] = []

            for block in content:
                if block.get("type") == "tool_use":
                    tool_span = Span(
                        name=block.get("name", "unknown"),
                        span_type="tool_call",
                        input=block.get("input"),
                        start_time=datetime.now(),
                        metadata={"tool_call_id": block.get("id")},
                    )
                    tool_spans.append(tool_span)
                elif block.get("type") == "text":
                    model_span.input = block.get("text", "")

            for ts in tool_spans:
                tc_id = ts.metadata.get("tool_call_id")
                if tc_id and tc_id in tool_result_map:
                    ts.output = {"result": tool_result_map.pop(tc_id)}
                model_span.add_child(ts)

            model_span.end_time = datetime.now()
            root_spans.append(model_span)
            current_model_span = model_span

        elif event_type == "user":
            message = event.get("message", {})
            for block in message.get("content", []):
                if block.get("type") == "tool_result":
                    tc_id = block.get("tool_use_id")
                    content_str = block.get("content", "")
                    if tc_id:
                        tool_result_map[tc_id] = str(content_str)

        elif event_type == "result":
            result_text = event.get("result", "")
            if current_model_span:
                current_model_span.output = result_text

            usage = event.get("usage", {})
            if usage:
                stats.input_tokens = usage.get("input_tokens", 0)
                stats.output_tokens = usage.get("output_tokens", 0)
                stats.cache_creation_input_tokens = usage.get("cache_creation_input_tokens", 0)
                stats.cache_read_input_tokens = usage.get("cache_read_input_tokens", 0)

            # Claude Code marks an aborted session on the final result event:
            # ``is_error: true`` plus a ``subtype`` such as ``error_max_turns``
            # or ``error_during_execution``. Files edited before the abort are
            # still on disk, so without this the caller would mistake a
            # half-finished session for a successful one.
            subtype = event.get("subtype") or ""
            if event.get("is_error") or subtype.startswith("error"):
                detail = str(result_text).strip() or "(no error text)"
                errors.append(f"Claude Code session ended with {subtype or 'error'}: {detail[:300]}")

    # Attach any remaining tool results to matching tool spans
    for tc_id, result in tool_result_map.items():
        for span in root_spans:
            for child in span.children:
                if child.metadata.get("tool_call_id") == tc_id:
                    child.output = {"result": result}
                    break

    return Trajectory(root_span_list=root_spans, errors=errors), stats


def _pi_lines(raw_output: "str | Iterable[str]") -> Iterable[str]:
    """Normalize raw NDJSON into an iterable of stripped, non-empty lines.

    Accepts the historical complete-string form OR any iterable of lines
    (an open spill file works: it streams event-by-event off disk, so peak
    memory is one event, not the whole session output).
    """
    if isinstance(raw_output, str):
        for line in raw_output.strip().splitlines():
            line = line.strip()
            if line:
                yield line
    else:
        for line in raw_output:
            line = line.strip()
            if line:
                yield line


def parse_pi_json_output(raw_output: "str | Iterable[str]") -> tuple[Trajectory, UsageStats]:
    """Parse Pi Coding Agent JSON mode output into a Trajectory and UsageStats.

    Pi emits NDJSON events. Key event types:
    - "message_start" / "message_update" / "message_end": message streaming
    - "tool_execution_start" / "tool_execution_end": tool calls
    - "agent_start" / "agent_end" / "turn_start" / "turn_end": lifecycle

    Assistant message content blocks include "thinking", "text", and "toolCall".
    Each assistant message becomes one "model" span whose children are, in stream
    order, "thinking" spans and "tool_call" spans. Plain text segments are
    concatenated into the model span's output. Tool results from "toolResult"
    user messages or "tool_execution_end" events are attached as the tool span's
    output. Usage stats accumulate from each assistant message_end's usage field.

    Returns:
        A tuple of (Trajectory, UsageStats).
    """
    root_spans: list[Span] = []
    current_model_span: Span | None = None
    current_thinking_span: Span | None = None
    pending_children: list[Span] = []
    tool_result_map: dict[str, str] = {}
    stats = UsageStats()

    ignored_event_types = {
        "session", "agent_start",
        "compaction_start", "compaction_end",
        "auto_retry_start", "auto_retry_end",
        "thinking_level_changed", "session_info_changed",
        "queue_update", "tool_execution_update",
        "turn_start", "turn_end",
    }

    def flush_current_model_span() -> None:
        nonlocal current_model_span, current_thinking_span, pending_children
        if current_model_span is None:
            pending_children = []
            current_thinking_span = None
            return
        for ch in pending_children:
            if ch.span_type == "tool_call":
                tc_id = ch.metadata.get("tool_call_id")
                if tc_id and tc_id in tool_result_map:
                    ch.output = {"result": tool_result_map.pop(tc_id)}
            current_model_span.add_child(ch)
        current_model_span.end_time = datetime.now()
        root_spans.append(current_model_span)
        current_model_span = None
        current_thinking_span = None
        pending_children = []

    def find_pending_tool_span(tc_id: str) -> Span | None:
        for ch in pending_children:
            if ch.span_type == "tool_call" and ch.metadata.get("tool_call_id") == tc_id:
                return ch
        return None

    def _iter_events(raw: "str | Iterable[str]"):
        """Yield event dicts from NDJSON, flattening any nested arrays."""
        for line_num, line in enumerate(_pi_lines(raw), 1):
            try:
                parsed = json.loads(line)
            except json.JSONDecodeError:
                logger.warning(f"Skipping malformed JSON at line {line_num}: {line[:100]}")
                continue
            if isinstance(parsed, dict):
                yield parsed
            elif isinstance(parsed, list):
                for item in parsed:
                    if isinstance(item, dict):
                        yield item
                    else:
                        logger.warning(
                            f"Skipping non-dict element in nested array at line {line_num}: "
                            f"{type(item).__name__}"
                        )
            else:
                logger.warning(f"Skipping unexpected JSON type at line {line_num}: {type(parsed).__name__}")

    for event in _iter_events(raw_output):
        event_type = event.get("type")
        if event_type in ignored_event_types:
            continue

        if event_type == "message_start":
            message = event.get("message", {})
            if message.get("role") == "assistant":
                flush_current_model_span()
                current_model_span = Span(
                    name="model",
                    span_type="model",
                    input=None,
                    start_time=datetime.now(),
                )

        elif event_type == "message_update":
            if current_model_span is None:
                continue
            assistant_event = event.get("assistantMessageEvent", {})
            delta_type = assistant_event.get("type", "")

            if delta_type == "thinking_start":
                current_thinking_span = Span(
                    name="thinking",
                    span_typ
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #51** (2026-12-24): **chore(deps-dev): bump browserslist from 4.28.2 to 4.30.0 in /visualizer**
  *Symptoms*: Bumps [browserslist](https://github.com/browserslist/browserslist) from 4.28.2 to 4.30.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/browserslist/browserslist/releases">browserslist's releases</a>.</em></p> <blockquote> <h2>4.30.0</h2> <ul> <li>Added <code>browserslist.resolve()</code> to get config path (by <a href="https://github.com/snoopuppy582"><code>@​snoopuppy582</code></a>).</li> <li>Added <code>BROWSERSLIST_NOW</code> environment variable (by <a href="https://github.com/wozhenbang2004"><code>@​wozhenbang2004</code></a>).</li> <li>Added Electron major support in <code>electron</code> queries (by <a href="https://github.com/minilan677-netizen"><code>@​minilan677-netizen</code></a>).</li> <li>Added explicit <code>[defaults]</code> support in config (by <a href="https://github.com/blueDaydreaming725"><code>@​blueDaydreaming725</code></a>).</li> <li>Added error on invalid dates in <code>since</code> queries (by <a href="https://github.com/RafuCyberSec"><code>@​RafuCyberSec</code></a>).</li> <li>Fixed <code>last 0 versions</code> query (by <a href="https://github.com/bardrop-oss"><code>@​bardrop-oss</code></a>).</li> <li>Fixed own stats after shareable stats queries (by <a href="https://github.com/bardrop-oss"><code>@​bardrop-oss</code></a>).</li> <li>Fixed <code>Opera Mini all</code> and <code>PhantomJS</code> queries (by <a href="https://github.com/minilan677-netizen"><code>@​minilan677-netizen</code></a>).</li> <li>Fixed C

- **Issue #50** (2026-12-24): **chore(deps): bump source-map-js from 1.2.1 to 1.3.0 in /visualizer**
  *Symptoms*: Bumps [source-map-js](https://github.com/7rulnik/source-map-js) from 1.2.1 to 1.3.0. <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/7rulnik/source-map-js/releases">source-map-js's releases</a>.</em></p> <blockquote> <h2>v1.3.0</h2> <h3>Minor Changes</h3> <ul> <li> <p>Add <code>SourceMapConsumer#ignoreList</code>, the indices of the sources that are third-party code, and keep it in <code>SourceMapGenerator.fromSourceMap()</code> (<a href="https://redirect.github.com/7rulnik/source-map-js/pull/125">#125</a>)</p> <p>The consumer reads the map's <code>ignoreList</code>, or the deprecated <code>x_google_ignoreList</code> when there's no <code>ignoreList</code>. For an indexed map, it covers the sources of every section. A generator created with <code>SourceMapGenerator.fromSourceMap()</code> writes the consumer's ignored sources to <code>ignoreList</code>.</p> </li> </ul> <h3>Patch Changes</h3> <ul> <li> <p>Fix <code>SourceMapGenerator.fromSourceMap()</code> throwing on the consumer of an index source map (<a href="https://redirect.github.com/7rulnik/source-map-js/pull/132">#132</a>)</p> <p>It threw <code>Cannot read properties of undefined (reading 'replace')</code> for an index map with sources, and <code>&quot;&lt;source&gt;&quot; is not in the SourceMap.</code> for one with a source without content.</p> </li> <li> <p>Fix <code>SourceMapConsumer#file</code> on index source maps: it was always <code>undefined</code>, even when the map 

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

### Incident Patch 1: `6581dfdc` (2026-12-21)
**Commit Message**: fix(errors): classify connection errors as retryable; repair timeout-reap test fixture

- _RETRYABLE_MARKERS lacked the connection-error family, so gateway-side
  network failures ('LLM call failed: Connection error.') classified as
  'unknown' and were never retried — the classifier test asserted this
  and failed. Add connection error/reset/refused/closed/connect timeout.
- _FakeProc predated the kill/reap logging and the salvage drain:
  missing .pid crashed the timeout log line; communicate() hung even
  after kill, starving the 5s reap grace so reaped never flipped; and
  AgentTimeoutError is not a builtin-TimeoutError subclass on py<=3.10,
  so the raises check needed the concrete class.

Co-Authored-By: Claude <[REDACTED_EMAIL]>

**File**: `antomnievo/common/utils/errors.py` (modified, +2/-0)
```diff
@@ -32,6 +32,8 @@
     "retry-after", "retry_after", "overloaded", "service unavailable",
     "temporarily unavailable", "try again", "502", "503", "504",
     "bad gateway", "gateway timeout",
+    "connection error", "connection reset", "connection refused",
+    "connection closed", "connect timeout",
 )
 # Substrings that mark a non-transient auth/permission failure. Checked first:
 # if any is present the error is 'fatal' regardless of concurrent retryable
```

**File**: `tests/test_pi_retry.py` (modified, +13/-2)
```diff
@@ -15,6 +15,7 @@
 from antomnievo.common.utils.errors import (
     MAX_RETRY_ATTEMPTS,
     AgentEmptyResponseError,
+    AgentTimeoutError,
     classify_agent_error,
 )
 from antomnievo.model.trajectory import Span, Trajectory
@@ -303,11 +304,18 @@ def test_timeout_kills_and_reaps_pi_subprocess():
     class _FakeProc:
         def __init__(self):
             self.returncode = None
+            self.pid = 12345  # communicate_with_timeout logs process.pid on kill
             self.killed = False
             self.reaped = False
 
         async def communicate(self):
-            await asyncio.Future()  # hangs forever — simulates a stuck Pi
+            if not self.killed:
+                await asyncio.Future()  # hangs until killed — a stuck Pi
+            # Post-SIGKILL, communicate() drains to EOF and reaps; model that,
+            # otherwise the wrapper's salvage drain waits out its grace window
+            # and the process is never reaped.
+            await self.wait()
+            return b"", b""
 
         def kill(self):
             self.killed = True
@@ -320,7 +328,10 @@ async def wait(self):
     proc = _FakeProc()
     cfg = u.PiCodingAgentConfig(pi_path="pi", model="m", timeout=0.05)
     with patch.object(u.asyncio, "create_subprocess_exec", new=AsyncMock(return_value=proc)):
-        with pytest.raises(TimeoutError):
+        # AgentTimeoutError subclasses asyncio.TimeoutError, which is only an
+        # alias of built-in TimeoutError on Python 3.11+ — on 3.10 the raises
+        # check must name the concrete class.
+        with pytest.raises(AgentTimeoutError):
             asyncio.run(u.invoke_pi_coding_agent("p", "/tmp", cfg))
     assert proc.killed
     assert proc.reaped
```

---

### Incident Patch 2: `eb47fbf1` (2026-12-21)
**Commit Message**: test(pi): real-subprocess fd E2E, consumer-crash cleanup, prompt+parse_fn interplay

- REAL child process through the pipeline (/bin/echo as the agent): the
  only test that exercises actual fd inheritance/dup2 — every other test
  fakes create_subprocess_exec and cannot notice wiring regressions.
  Passes: the child's bytes land on our spill fd, files cleaned after.
- parse_fn raising mid-stream: exception propagates, spill files cleaned.
- long prompt (@file) + parse_fn: prompt file and spill files all cleaned
  by the shared finally.
- Drop dead _MAX_STDERR_BYTES constant (stderr readers only ever take a
  fixed 4 KiB tail; the budget added nothing).

Co-Authored-By: Claude <[REDACTED_EMAIL]>

**File**: `antomnievo/proposer/utils/pi_coding_agent_utils.py` (modified, +3/-4)
```diff
@@ -38,11 +38,10 @@
 # communicate() holds the whole thing in memory, so a chatty or runaway
 # session grows unboundedly. Both streams are instead spilled to temp files
 # (mkstemp, like the @prompt file) that the subprocess writes directly —
-# parent memory stays O(1) during the run. stdout over the first cap is a
-# hard, non-retryable failure; the diagnostic cap only bounds what error
-# paths read back from stderr / failed-run stdout tails.
+# parent memory stays O(1) during the run. stdout over the hard cap below is
+# a non-retryable failure; error paths only ever read the fixed-size tails
+# (_STDOUT_TAIL_BYTES / _STDERR_TAIL_BYTES), never whole streams.
 _MAX_STDOUT_BYTES = 64 * 1024 * 1024
-_MAX_STDERR_BYTES = 1024 * 1024
 _STDOUT_TAIL_BYTES = 16 * 1024
 _STDERR_TAIL_BYTES = 4 * 1024
 
```

**File**: `tests/test_pi_output_spill.py` (modified, +85/-0)
```diff
@@ -413,3 +413,88 @@ async def canceller():
 
     leftovers = _leftover_spills(isolated_tempdir)
     assert leftovers == [], f"spill files leaked on cancellation: {leftovers}"
+
+
+def test_real_subprocess_writes_into_spill_fds(isolated_tempdir):
+    """END-TO-END with a REAL child process (all other tests fake
+    create_subprocess_exec, which cannot notice fd-inheritance/dup2/close_fds
+    regressions in how the bare int fds are handed to asyncio).
+
+    /bin/echo as the "agent": it prints its argv to the passed stdout fd.
+    """
+    import shutil
+
+    if not shutil.which("echo") and not os.path.exists("/bin/echo"):
+        pytest.skip("no /bin/echo on this platform")
+
+    cfg = u.PiCodingAgentConfig(pi_path="/bin/echo", model="m", timeout=10)
+    collector = {}
+
+    def collect(lines):
+        collector["lines"] = list(lines)
+
+    async def main():
+        return await u.invoke_pi_coding_agent(
+            "p", str(isolated_tempdir), cfg, parse_fn=collect
+        )
+
+    out = asyncio.run(main())
+    assert out is None  # parse_fn's return passes through
+    # echo printed the real argv into the spill fd: prove the child's bytes
+    # landed on OUR file, i.e. fd inheritance truly works.
+    assert any("--mode" in line for line in collector["lines"]), collector
+    assert any("json" in line for line in collector["lines"])
+    assert _leftover_spills(isolated_tempdir) == []
+
+
+def test_spill_files_removed_when_parse_fn_raises(isolated_tempdir):
+    """A consumer exception mid-stream is yet another path the finally
+    must survive (and must propagate, not be swallowed)."""
+    cfg = u.PiCodingAgentConfig(pi_path="pi", model="m")
+
+    def bad_consumer(lines):
+        for _ in lines:
+            pass
+        raise ValueError("consumer bug")
+
+    def spawn(cmd, kwargs):
+        return _FakeProc(stdout_payload=b"a\nb\n")
+
+    async def main():
+        return await u.invoke_pi_coding_agent(
+            "p", str(isolated_tempdir), cfg, parse_fn=bad_consumer
+        )
+
+    with patch.object(u.asyncio, "create_subprocess_exec",
+                      new=_fake_exec_factory(spawn)), \
+         patch.object(u, "communicate_with_timeout", new=_fake_communicate):
+        with pytest.raises(ValueError):
+            asyncio.run(main())
+
+    assert _leftover_spills(isolated_tempdir) == []
+
+
+def test_long_prompt_plus_parse_fn_cleans_both_temp_files(isolated_tempdir):
+    """The @file path AND the spill path share one finally; with parse_fn
+    active both temp-file kinds must vanish together."""
+    long_prompt = "P" * (u._MAX_PROMPT_ARG_BYTES + 1)
+    cfg = u.PiCodingAgentConfig(pi_path="pi", model="m")
+    files_seen = {}
+
+    async def fake_exec(*cmd, **kwargs):
+        files_seen["prompt"] = [a for a in cmd if isinstance(a, str) and a.startswith("@")]
+        return _FakeProc(stdout_payload=b"{}")
+
+    async def main():
+        return await u.invoke_pi_coding_agent(
+            long_prompt, str(isolated_tempdir), cfg, parse_fn=lambda lines: "done"
+        )
+
+    with patch.object(u.asyncio, "create_subprocess_exec", new=fake_exec), \
+         patch.object(u, "communicate_with_timeout", new=_fake_communicate):
+        assert asyncio.run(main()) == "done"
+
+    assert files_seen["prompt"], "long prompt did not go through @file"
+    assert _leftover_spills(isolated_tempdir) == []
+    assert [f for f in os.listdir(isolated_tempdir)
+            if f.startswith(".pi_prompt_")] == []
```

---

### Incident Patch 3: `7df55ccd` (2026-12-21)
**Commit Message**: fix(pi): spill stdout/stderr to temp files with an output budget

Second half of #39: PIPE + communicate() retains the full stdout/stderr in
memory, so a chatty or runaway Pi session grows parent memory without
bound (multiplied by concurrent invocations).

- Both streams now spill to mkstemp files the subprocess writes to
  directly (parent memory O(1) during the run, 0600 perms, unique names —
  same pattern as the @prompt file).
- Success path refuses stdout over _MAX_STDOUT_BYTES (64 MiB) with
  AgentOutputBudgetExceededError — a RuntimeError with no retryable
  markers, so it surfaces instead of re-burning the budget.
- Non-zero-exit diagnostics read only bounded tails (16 KB stdout /
  4 KB stderr) from the spill files instead of embedding full streams.
- Spill files are closed and unlinked in finally on every path: success,
  non-zero exit, timeout, budget violation, cancellation.

Co-Authored-By: Claude <[REDACTED_EMAIL]>

**File**: `antomnievo/common/utils/errors.py` (modified, +11/-0)
```diff
@@ -49,6 +49,17 @@ class AgentTimeoutError(asyncio.TimeoutError):
     """An agent subprocess exceeded its timeout and was killed."""
 
 
+class AgentOutputBudgetExceededError(RuntimeError):
+    """An agent subprocess emitted more output than the configured cap.
+
+    Subclasses RuntimeError so it joins the single exception-based retry path,
+    but its message deliberately contains no ``_RETRYABLE_MARKERS``, so
+    ``classify_agent_error`` rates it 'unknown' and ``is_retryable_agent_error``
+    is False — a runaway output loop is a bug, not a transient gateway error,
+    and retrying it would just burn the budget again.
+    """
+
+
 class AgentEmptyResponseError(RuntimeError):
     """Pi's model returned repeated empty responses (transient gateway overload).
 
```

**File**: `antomnievo/proposer/utils/pi_coding_agent_utils.py` (modified, +76/-11)
```diff
@@ -17,6 +17,7 @@
 from pathlib import Path
 from typing import Literal
 
+from antomnievo.common.utils.errors import AgentOutputBudgetExceededError
 from antomnievo.common.utils.subprocess_utils import communicate_with_timeout
 
 logger = logging.getLogger(__name__)
@@ -31,6 +32,18 @@
 # long". 100_000 leaves a safety margin below the kernel limit.
 _MAX_PROMPT_ARG_BYTES = 100_000
 
+# Output budgets (bytes). A Pi run streams NDJSON to stdout; PIPE +
+# communicate() holds the whole thing in memory, so a chatty or runaway
+# session grows unboundedly. Both streams are instead spilled to temp files
+# (mkstemp, like the @prompt file) that the subprocess writes directly —
+# parent memory stays O(1) during the run. stdout over the first cap is a
+# hard, non-retryable failure; the diagnostic cap only bounds what error
+# paths read back from stderr / failed-run stdout tails.
+_MAX_STDOUT_BYTES = 64 * 1024 * 1024
+_MAX_STDERR_BYTES = 1024 * 1024
+_STDOUT_TAIL_BYTES = 16 * 1024
+_STDERR_TAIL_BYTES = 4 * 1024
+
 # Allowed values for the Pi CLI --thinking flag. None means "do not pass --thinking"
 # (the model uses its provider/CLI default).
 PiThinkingLevel = Literal["off", "minimal", "low", "medium", "high", "xhigh"]
@@ -70,13 +83,42 @@ def __post_init__(self) -> None:
             )
 
 
+def _open_spill(tag: str) -> tuple[int, Path]:
+    """Create the temp file a Pi subprocess streams one channel into.
+
+    mkstemp's O_EXCL name guarantees uniqueness across concurrent
+    invocations; the 0600 default matches the @prompt file. Like that file,
+    the caller unlinks it on every path — success, non-zero exit, timeout,
+    cancellation.
+    """
+    fd, name = tempfile.mkstemp(prefix=f"pi_spill_{tag}_", suffix=".log")
+    return fd, Path(name)
+
+
+def _read_spill(fd: int, tail_bytes: int) -> bytes:
+    """Read at most the last ``tail_bytes`` of a spill file."""
+    size = os.fstat(fd).st_size
+    os.lseek(fd, max(0, size - tail_bytes), os.SEEK_SET)
+    chunks: list[bytes] = []
+    while True:
+        chunk = os.read(fd, 65536)
+        if not chunk:
+            return b"".join(chunks)
+        chunks.append(chunk)
+
+
 async def invoke_pi_coding_agent(
     prompt: str,
     cwd: str,
     config: PiCodingAgentConfig,
 ) -> str:
     """Invoke Pi Coding Agent CLI as a subprocess and return raw JSON output.
 
+    stdout/stderr are spilled to temp files the subprocess writes directly
+    (parent memory stays flat regardless of output size), then read back
+    bounded: the success path refuses stdout beyond ``_MAX_STDOUT_BYTES``,
+    and error paths keep only the last few KB of each stream.
+
     Args:
         prompt: The prompt to send to Pi via -p flag.
         cwd: Working directory for the subprocess.
@@ -143,31 +185,54 @@ async def invoke_pi_coding_agent(
     env["PI_CODING_AGENT_DIR"] = _DEFAULT_CONFIG_DIR
     if config.api_key:
         cmd.extend(["--api-key", config.api_key])
+    stdout_fd, stdout_file = _open_spill("stdout")
+    stderr_fd, stderr_file = _open_spill("stderr")
     try:
+        # PIPE + communicate() holds the whole stream in memory; passing fds
+        # hands the buffering to the filesystem, so a chatty or runaway Pi
+        # cannot grow parent memory at all during the run.
         process = await asyncio.create_subprocess_exec(
             *cmd,
             cwd=cwd,
-            stdout=asyncio.subprocess.PIPE,
-            stderr=asyncio.subprocess.PIPE,
+            stdout=stdout_fd,
+            stderr=stderr_fd,
             env=env,
         )
-        stdout, stderr = await communicate_with_timeout(process, config.timeout, "Pi Coding Agent")
+        await communicate_with_timeout(process, config.timeout, "Pi Coding Agent")
         if process.returncode != 0:
-            stderr_msg = stderr.decode() if stderr else "(no stderr output)"
-            stdout_msg = stdout.decode() if stdout else "(no stdout output)"
+            stderr_msg = _read_spill(stderr_fd, _STDERR_TAIL_BYTES).decode(errors="replace") \
+                or "(no stderr output)"
+            stdout_msg = _read_spill(stdout_fd, _STDOUT_TAIL_BYTES).decode(errors="replace") \
+                or "(no stdout output)"
             logger.error(f"Pi Coding Agent stdout: {stdout_msg}")
             logger.error(f"Pi Coding Agent stderr: {stderr_msg}")
             raise RuntimeError(
                 f"Pi Coding Agent exited with code {process.returncode}: "
                 f"stderr={stderr_msg}, stdout={stdout_msg}"
             )
-        return stdout.decode()
+        stdout_size = os.fstat(stdout_fd).st_size
+        if stdout_size > _MAX_STDOUT_BYTES:
+            raise AgentOutputBudgetExceededError(
+                f"Pi Coding Agent emitted {stdout_size} bytes of NDJSON, "
+                f"over the {_MAX_STDOUT_BYTES} byte limit; not retried "
+                "(runaway output is not transient)"
+            )
+        return _read_spill(stdout_fd, _MAX_STDOUT_BYTES).decode(e
```

**File**: `tests/test_pi_output_spill.py` (added, +151/-0)
```diff
@@ -0,0 +1,151 @@
+"""Tests for stdout/stderr disk-spill bounding in invoke_pi_coding_agent.
+
+Issue #39 (second half): PIPE + communicate() retains complete stdout/stderr
+in memory, so a chatty or runaway Pi session grows parent memory without
+bound, squared by concurrent invocations. The fix spills both streams to
+mkstemp files the subprocess writes directly, reads them back bounded, and
+unlinks them on every path (same contract as the @prompt file).
+
+Like test_pi_prompt_file.py, these tests fake the subprocess and inspect
+only the fds / temp files invoke hands out; no real Pi CLI required.
+"""
+import asyncio
+import os
+import tempfile
+from unittest.mock import patch
+
+import pytest
+
+import antomnievo.proposer.utils.pi_coding_agent_utils as u
+from antomnievo.common.utils.errors import (
+    AgentOutputBudgetExceededError,
+    is_retryable_agent_error,
+)
+
+
+class _FakeProc:
+    returncode = 0
+
+    def __init__(self, stdout_payload=b"{}", stderr_payload=b"", returncode=0):
+        self._stdout_payload = stdout_payload
+        self._stderr_payload = stderr_payload
+        self.returncode = returncode
+
+    async def communicate(self):
+        return b"", b""
+
+
+def _fake_exec_factory(spawn):
+    """Wrap ``spawn(cmd, kwargs) -> _FakeProc`` into a create_subprocess_exec fake."""
+
+    async def fake_exec(*cmd, **kwargs):
+        # Emulate the child writing to the spill fds the parent passed in.
+        proc = spawn(cmd, kwargs)  # sync factory: builds the _FakeProc
+        if proc._stdout_payload:
+            os.write(kwargs["stdout"], proc._stdout_payload)
+        if proc._stderr_payload:
+            os.write(kwargs["stderr"], proc._stderr_payload)
+        return proc
+
+    return fake_exec
+
+
+async def _fake_communicate(process, timeout, label):
+    return b"", b""
+
+
+def _invoke(stdout_payload=b"{}", stderr_payload=b"", returncode=0):
+    """Run one invocation with a fake subprocess; return (result, exc)."""
+    cfg = u.PiCodingAgentConfig(pi_path="pi", model="m")
+
+    def spawn(cmd, kwargs):
+        return _FakeProc(stdout_payload, stderr_payload, returncode)
+
+    async def main():
+        return await u.invoke_pi_coding_agent("p", tempfile.gettempdir(), cfg)
+
+    try:
+        with patch.object(u.asyncio, "create_subprocess_exec",
+                          new=_fake_exec_factory(spawn)), \
+             patch.object(u, "communicate_with_timeout", new=_fake_communicate):
+            return asyncio.run(main()), None
+    except Exception as exc:  # noqa: BLE001 - test helper re-raises via tuple
+        return None, exc
+
+
+def _leftover_spills(directory):
+    return [f for f in os.listdir(directory) if f.startswith("pi_spill_")]
+
+
+@pytest.fixture
+def isolated_tempdir(tmp_path, monkeypatch):
+    """Point mkstemp's default dir at tmp_path so tests can spot leaks."""
+    monkeypatch.setattr(tempfile, "gettempdir", lambda: str(tmp_path))
+    return tmp_path
+
+
+def test_output_streamed_to_fd_and_returned(isolated_tempdir):
+    payload = b'{"type": "x"}\n' * 100
+    result, exc = _invoke(stdout_payload=payload)
+    assert exc is None
+    assert result == payload.decode()
+    assert _leftover_spills(isolated_tempdir) == [], "spill files leaked on success"
+
+
+def test_spill_files_removed_on_nonzero_exit(isolated_tempdir):
+    _, exc = _invoke(stdout_payload=b"x", stderr_payload=b"boom", returncode=2)
+    assert isinstance(exc, RuntimeError)
+    assert "boom" in str(exc)
+    assert _leftover_spills(isolated_tempdir) == [], "spill files leaked on non-zero exit"
+
+
+def test_spill_files_removed_on_timeout(isolated_tempdir):
+    from antomnievo.common.utils.errors import AgentTimeoutError
+
+    def run():
+        cfg = u.PiCodingAgentConfig(pi_path="pi", model="m")
+
+        def spawn(cmd, kwargs):
+            return _FakeProc()
+
+        async def fake_timeout(process, timeout, label):
+            raise AgentTimeoutError("simulated timeout")
+
+        async def main():
+            return await u.invoke_pi_coding_agent("p", str(isolated_tempdir), cfg)
+
+        with patch.object(u.asyncio, "create_subprocess_exec",
+                          new=_fake_exec_factory(spawn)), \
+             patch.object(u, "communicate_with_timeout", new=fake_timeout):
+            return asyncio.run(main())
+
+    with pytest.raises(AgentTimeoutError):
+        run()
+    assert _leftover_spills(isolated_tempdir) == [], "spill files leaked on timeout"
+
+
+def test_stdout_budget_violation_is_fatal_not_retryable(isolated_tempdir):
+    _, exc = _invoke(stdout_payload=b"x" * (u._MAX_STDOUT_BYTES + 1))
+    assert isinstance(exc, AgentOutputBudgetExceededError), exc
+    assert str(u._MAX_STDOUT_BYTES) in str(exc)
+    # Violating the output budget must not enter the gateway-error retry path.
+    assert not is_retryable_agent_error(exc)
+    assert _leftover_spills(isolated_tempdir) == [], "spill files leaked on budget violation"
+
+
+def test_outp
```

**File**: `tests/test_pi_prompt_file.py` (modified, +3/-0)
```diff
@@ -49,6 +49,9 @@ async def fake_exec(*cmd, **kwargs):
                 else:
                     inline = value
                 break
+        # invoke_pi_coding_agent now streams stdout into a spill-file fd
+        # instead of PIPE; emulate the child writing its NDJSON there.
+        os.write(kwargs["stdout"], b"{}")
         proc = _FakeProc(prompt_path, inline)
         procs.append(proc)
         return proc
```

#### Recent Merged Pull Requests:
- **PR #51** (2026-12-24): chore(deps-dev): bump browserslist from 4.28.2 to 4.30.0 in /visualizer (@dependabot[bot])
- **PR #50** (2026-12-24): chore(deps): bump source-map-js from 1.2.1 to 1.3.0 in /visualizer (@dependabot[bot])
- **PR #49** (2026-12-22): chore(release): 0.1.5→0.1.6 (@jacklv111)
- **PR #48** (2026-12-21): style: pyupgrade-clean the spill/streaming diff (@jacklv111)
- **PR #47** (2026-12-21): fix(pi): disk-spill subprocess output with a budget, streamed into the parser (@jacklv111)
- **PR #45** (2026-12-21): fix(errors): classify connection errors as retryable; repair timeout-reap test fixture (@jacklv111)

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

## X. errors): classify connection errors as retryable; repair timeout-reap test fixtu

**RULE**:
When implementing operations in `antomnievo/common/utils/errors.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in inclusionAI/AntOmniEvo. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6581dfdc`: errors): classify connection errors as retryable; repair timeout-reap test fixture. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `antomnievo/common/utils/errors.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
    "connection error", "connection reset", "connection refused",
    "connection closed", "connect timeout",
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6581dfdc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

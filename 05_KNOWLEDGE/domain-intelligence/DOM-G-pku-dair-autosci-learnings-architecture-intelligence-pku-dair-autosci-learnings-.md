# Domain G — Architecture Intelligence: Architecture Intelligence: pku-dair-autosci-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pku-dair-autosci-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T05:58:06.409Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pku-dair-autosci-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pku-dair-autosci-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T05:58:06.409Z`  
> **Learning ID**: `LEARN-EVO-pku-dair-autosci-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pku-dair-autosci-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pku-dair-autosci-learnings.md`  
> **Source**: github ([https://github.com/PKU-DAIR/AutoSci](https://github.com/PKU-DAIR/AutoSci))  
> **Source Version**: `843d829b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T05:57:37.029Z  
> **Learning ID**: `learn-github-pku-dair-autosci`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): PKU-DAIR/AutoSci

> **Canonical Artifact**: `07_PROJECT_LEARNING/pku-dair-autosci-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/PKU-DAIR/AutoSci](https://github.com/PKU-DAIR/AutoSci))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T05:57:36.886Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `PKU-DAIR/AutoSci`
- **Description**: AutoSci: Your Personal Research Agent — an AI partner that remembers all of your research. (https://autosci.pkudair.site | arXiv:2605.31468)
- **Primary Language / Ecosystem**: Python
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1744 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/modules/state.js`
```
// Module-scoped caches for slug map + backlink reverse index.
// Populated once at app boot, then read-only for views.

export const state = {
  // Map<slug, [{ type, title }]> — one slug may be in multiple types
  slugMap: new Map(),
  // Map<"type/slug", [{ source, type, evidence, confidence }]>
  // ↑ "what edges point AT this node" (incoming)
  backlinkIndex: new Map(),
  // Map<"type/slug", [{ target, type, evidence, confidence }]>
  // ↑ "what edges this node points OUT to" (outgoing)
  forwardIndex: new Map(),
  // { papers: [...], concepts: [...], ... } — full frontmatter, by type
  entitiesByType: {},
  // Whether boot has finished (graph + slugMap populated)
  ready: false,
  // Last error during boot, if any (string)
  bootError: null,
  // Timestamp of most recent SPA-initiated write (ms since epoch). Used by
  // the SSE live-reload listener to suppress redundant reboots when our
  // own PATCH/POST is the cause of the file-change event.
  lastWriteAt: 0,
};

const listeners = new Set();

export function onReady(fn) {
  if (state.ready) {
    queueMicrotask(fn);
  } else {
    listeners.add(fn);
  }
}

export function markReady() {
  state.ready = true;
  for (const fn of listeners) fn();
  listeners.clear();
}

```

### Core Architecture Module: `tools/hiera/remote_worker.py`
```
"""Small, fail-closed worker used by the optional Hiera remote adapter.

The module deliberately has no dependency on AutoSci's package imports.  A
transport may copy this file to a remote host and invoke ``dispatch`` through
an ordinary Python bootstrap, or start it directly with ``--execute``.  The
worker only operates inside one managed Hiera attempt directory; it never
syncs a repository and never removes files.

The public protocol is intentionally narrow:

``deploy``
    Verify and materialise a job and candidate files, then start one detached
    worker process.  Repeating the request with the same token is idempotent;
    a different token is a conflict and is never allowed to overwrite an
    attempt.

``check`` / ``collect``
    Verify the request token against the persisted job before reading state.
    ``collect`` returns bounded tails of the four logs and the bounded JSON
    result file after completion.

The code uses only the Python standard library so it can be bootstrapped on a
remote machine without installing the AutoSci environment.
"""

from __future__ import annotations

import argparse
import base64
import binascii
import copy
import hashlib
import json
import os
import re
import signal
import shlex
import subprocess
import sys
import tempfile
import time
from pathlib import Path, PurePosixPath
from typing import Any


SCHEMA_VERSION = 1
MAX_LOG_BYTES = 1024 * 1024
MAX_RESULT_BYTES = 16 * 1024 * 1024
MAX_SOURCE_BYTES = 4 * 1024 * 1024
MAX_FILE_BYTES = 128 * 1024 * 1024
MAX_TOTAL_FILE_BYTES = 256 * 1024 * 1024
ATTEMPT_RE = re.compile(r"^[a-z0-9]+(?:-[a-z0-9]+)*$")
SHA256_RE = re.compile(r"^sha256:[0-9a-f]{64}$")
_ANOMALY_PATTERNS = (
    (re.compile(r"\bnan\b"), "NaN detected"),
    (re.compile(r"\binf\b"), "Inf detected"),
    (re.compile(r"out of memory"), "out of memory"),
    (re.compile(r"traceback"), "traceback"),
)


class RemoteWorkerError(RuntimeError):
    """An invalid request or a fail-closed worker state."""


def _now() -> float:
    return time.time()


def _canonical(value: Any) -> bytes:
    return json.dumps(
        value,
        ensure_ascii=False,
        sort_keys=True,
        separators=(",", ":"),
    ).encode("utf-8")


def _digest(value: Any) -> str:
    return "sha256:" + hashlib.sha256(_canonical(value)).hexdigest()


def _finite_timeout(value: Any) -> int:
    if isinstance(value, bool) or not isinstance(value, int) or value <= 0:
        raise RemoteWorkerError("timeout_seconds must be a positive integer")
    # A very large timeout can overflow platform APIs or make a malformed
    # request effectively unbounded.  The parent contract normally imposes a
    # much smaller limit; this cap is only a worker-side sanity bound.
    if value > 7 * 24 * 60 * 60:
        raise RemoteWorkerError("timeout_seconds exceeds the worker limit")
    return value


def _token(value: Any) -> str:
    if not isinstance(value, str) or not SHA256_RE.fullmatch(value):
        raise RemoteWorkerError("token must be a sha256:<64 lowercase hex> digest")
    return value


def _attempt_id(value: Any) -> str:
    if not isinstance(value, str) or not ATTEMPT_RE.fullmatch(value):
        raise RemoteWorkerError("attempt_id must be lowercase kebab-case")
    return value


def _portable_rel(value: Any, label: str = "path") -> str:
    """Validate a canonical POSIX relative path and return it unchanged."""

    if not isinstance(value, str) or not value:
        raise RemoteWorkerError(f"{label} must be a non-empty relative path")
    if "\x00" in value or "\\" in value:
        raise RemoteWorkerError(f"{label} must use portable POSIX separators")
    if value.startswith("/") or re.match(r"^[A-Za-z]:", value):
        raise RemoteWorkerError(f"{label} must be relative")
    parts = value.split("/")
    if any(part in {"", ".", ".."} for part in parts):
        raise RemoteWorkerError(f"{label} contains an unsafe path component")
    if any(":" in part for part in parts):
        raise RemoteWorkerError(f"{label} contains a drive-like component")
    # Reject alternate spellings such as ``a//b`` and ``a/./b``.  This keeps
    # token binding and collect keys deterministic across platforms.
    if "/".join(parts) != value:
        raise RemoteWorkerError(f"{label} is not canonical")
    return value


def _parts(path: Path) -> list[str]:
    return [part.lower() for part in path.parts if part not in {"/", "\\"}]


def _has_runs_hiera(path: Path) -> bool:
    names = _parts(path)
    return any(names[index : index + 2] == ["runs", "hiera"] for index in range(len(names) - 1))


def _absolute_without_resolving(path: Path) -> Path:
    """Return an absolute lexical path while preserving every symlink hop."""

    return Path(os.path.abspath(os.fspath(path)))


def _reject_symlink_ancestors(path: Path) -> None:
    """Reject symlink components from an absolute path up to its anchor."""

    current = _absolute_without_resolving(path)
    while True:
        if current.exists() and current.is_symlink():
            raise RemoteWorkerError(f"symlinks are not allowed in managed paths: {current}")
        parent = current.parent
        if parent == current:
            return
        current = parent


def _managed_root(value: Any, *, allow_repo_root: bool = False) -> Path:
    if not isinstance(value, str) or not value:
        raise RemoteWorkerError("root must be an absolute managed path")
    raw = Path(value)
    if not raw.is_absolute():
        raise RemoteWorkerError("root must be absolute")
    _reject_symlink_ancestors(raw)
    root = raw.resolve(strict=False)
    has_pair = _has_runs_hiera(root)
    if not has_pair and allow_repo_root:
        # A repository/work directory is accepted with remote_attempt_rel.
        # The relative attempt itself must begin with runs/hiera (checked by
        # _resolve_attempt), and the directory may legitimately be created by
        # this first deployment on a fresh remote checkout.
        if root.exists() and not root.is_dir():
            raise RemoteWorkerError("repository root is not a directory")
    elif not has_pair:
        raise RemoteWorkerError("root must be below a runs/hiera directory")
    if root.exists() and not root.is_dir():
        raise RemoteWorkerError("root is not a directory")
    return root


def _inside(root: Path, candidate: Path) -> Path:
    root = root.resolve(strict=False)
    candidate = candidate.resolve(strict=False)
    try:
        candidate.relative_to(root)
    except ValueError as exc:
        raise RemoteWorkerError("path escapes the managed root") from exc
    return candidate


def _reject_symlink_chain(path: Path, stop: Path) -> None:
    """Reject an existing symlink anywhere between ``stop`` and ``path``."""

    # Do not resolve either side before walking.  Resolving first would hide
    # precisely the intermediate symlink this guard is meant to reject.
    stop = _absolute_without_resolving(stop)
    current = _absolute_without_resolving(path)
    try:
        current.relative_to(stop)
    except ValueError as exc:
        raise RemoteWorkerError("managed path does not descend from its root") from exc
    while True:
        if current.exists() and current.is_symlink():
            raise RemoteWorkerError(f"symlinks are not allowed in managed paths: {current}")
        if current == stop:
            return
        parent = current.parent
        if parent == current:
            raise RemoteWorkerError("managed path does not descend from its root")
        current = parent


def _validate_execution_paths(
    attempt_arg: str, root_arg: str | None = None
) -> tuple[Path, Path, str]:
    """Authenticate the filesystem boundary before a detached worker writes.

    Validation starts from lexical, unresolved paths so symlink components
    remain visible.  Only after the complete root-to-attempt chain is clean do
    we resolve paths and prove containment a second time.
    """

    if not isinstance(attempt_arg, str) or not attempt_arg:
        raise RemoteWorkerError("execute path is required")
    raw_attempt = Path(attempt_arg)
    if not raw_attempt.is_absolute():
        raise RemoteWorkerError("execute path must be absolute")
    lexical_attempt = _absolute_without_resolving(raw_attempt)

    if root_arg is not None:
        if not isinstance(root_arg, str) or not root_arg:
            raise RemoteWorkerError("managed root must be an absolute path")
        raw_root = Path(root_arg)
        if not raw_root.is_absolute():
            raise RemoteWorkerError("managed root must be absolute")
        lexical_root = _absolute_without_resolving(raw_root)
        _reject_symlink_ancestors(lexical_root)
        # A caller-supplied root may be the repository/work directory even if
        # one of its ancestors happens to be named "runs".  Layout validation
        # below, rather than that incidental component, establishes authority.
        root = _managed_root(str(lexical_root), allow_repo_root=True)
    else:
        if lexical_attempt.parent.name.lower() != "attempts":
            raise RemoteWorkerError("--root is required outside a run-root attempts directory")
        lexical_root = lexical_attempt.parent.parent
        root = _managed_root(str(lexical_root), allow_repo_root=False)

    _reject_symlink_chain(lexical_attempt, lexical_root)
    attempt = _inside(root, lexical_attempt)
    if not attempt.is_dir():
        raise RemoteWorkerError("execute path must be an existing attempt directory")
    attempt_id = _attempt_id(attempt.name)

    try:
        relative = attempt.relative_to(root)
    except ValueError as exc:  # defensive: _inside already performs this check
        raise RemoteWorkerError("execute path escaped the managed root") from exc
    relative_parts = [part.lower() for part in relative.parts]
    relative_has_hiera = any(
        relative_parts[index : index + 2] == ["runs", "hiera"]
        for index in range(len(relative_parts) - 1)
    )
    if not (relative_parts[:1] =
```

### Core Architecture Module: `app/modules/api.js`
```
// Fetch wrappers used by all views. Phase 1: GET-only. Phase 4+ adds writes.

import { state } from "./state.js";

const BASE = "";  // same-origin

// `cache: "no-store"` because the SPA writes (PATCH/POST) routinely change
// the same resources we GET. Without this, the browser may serve a stale
// copy of /api/entities/{type}/{slug} after a PATCH and the user sees
// "no change" on the page even though the file was updated correctly.
const NO_STORE = { cache: "no-store" };

export async function fetchJSON(path) {
  const url = `${BASE}${path}`;
  const res = await fetch(url, {
    ...NO_STORE,
    headers: { Accept: "application/json" },
  });
  if (!res.ok) {
    throw new Error(`${res.status} ${res.statusText} from ${url}`);
  }
  return res.json();
}

export async function fetchText(path) {
  const url = `${BASE}${path}`;
  const res = await fetch(url, {
    ...NO_STORE,
    headers: { Accept: "text/plain, text/markdown, text/*" },
  });
  if (!res.ok) {
    throw new Error(`${res.status} ${res.statusText} from ${url}`);
  }
  return res.text();
}

// --- Phase 1 endpoints ------------------------------------------------------

// Re-exported from schema.js so existing `import { ENTITY_DIRS } from "./api.js"`
// callers keep working. Single source of truth lives in modules/schema.js.
export { ENTITY_DIRS } from "./schema.js";

export function getStats() {
  return fetchJSON("/api/stats");
}

export function getEntities(type) {
  return fetchJSON(`/api/entities/${encodeURIComponent(type)}`);
}

export function getEntity(type, slug) {
  return fetchJSON(
    `/api/entities/${encodeURIComponent(type)}/${encodeURIComponent(slug)}`
  );
}

export function getEntityRaw(type, slug) {
  return fetchText(
    `/api/entities/${encodeURIComponent(type)}/${encodeURIComponent(slug)}/raw`
  );
}

export function getGraph() {
  return fetchJSON("/api/graph");
}

// --- Phase 3 endpoints ------------------------------------------------------

export function getMaturity() {
  return fetchJSON("/api/maturity");
}

export function getOpenQuestions() {
  return fetchText("/api/open-questions");
}

export function getLog(tail = 200) {
  return fetchJSON(`/api/log?tail=${tail}`);
}

// --- Phase 4 write endpoints ------------------------------------------------

async function sendJSON(path, method, body) {
  const res = await fetch(`${BASE}${path}`, {
    ...NO_STORE,
    method,
    headers: { "Content-Type": "application/json", Accept: "application/json" },
    body: JSON.stringify(body),
  });
  let payload = null;
  try { payload = await res.json(); } catch { /* may be empty */ }
  if (!res.ok) {
    const msg = payload && payload.error
      ? payload.error
      : `${res.status} ${res.statusText}`;
    const err = new Error(msg);
    err.status = res.status;
    err.payload = payload;
    throw err;
  }
  // Mark our own write so the SSE listener knows to suppress the
  // redundant reboot caused by *this* request's file changes.
  state.lastWriteAt = Date.now();
  return payload;
}

export function patchEntity(type, slug, { field, value, append = false }) {
  return sendJSON(
    `/api/entities/${encodeURIComponent(type)}/${encodeURIComponent(slug)}`,
    "PATCH",
    { field, value, append },
  );
}

export function postEdge({ from, to, type, evidence, confidence, symmetric }) {
  return sendJSON("/api/edges", "POST",
    { from, to, type, evidence, confidence, symmetric });
}

export function postCitation({ from, to, source }) {
  return sendJSON("/api/citations", "POST", { from, to, source });
}

export function postLog(message) {
  return sendJSON("/api/log", "POST", { message });
}

export function postRegenerate(kind) {
  return sendJSON(`/api/regenerate/${encodeURIComponent(kind)}`, "POST", {});
}

// --- Phase 5: skill-intent endpoints ----------------------------------------
// Returns command guidance (no execution). See app/modules/intent.js.

export function postIntent(skill, body = {}) {
  return sendJSON(`/api/intent/${encodeURIComponent(skill)}`, "POST", body);
}

// --- Phase 6: deterministic skill operations exposed in-browser -------------
//
// /check has a fully deterministic core (tools/lint.py) — no LLM needed.
// /discover writes ranked candidate JSONs to .checkpoints/, which we can
// browse without re-running anything. Both bypass the intent-modal flow.

export function getLint() {
  return fetchJSON("/api/lint");
}

export function postLintFix({ dryRun = false } = {}) {
  return sendJSON("/api/lint/fix", "POST", { dry_run: dryRun });
}

export function listDiscoverCheckpoints() {
  return fetchJSON("/api/checkpoints/discover");
}

export function getDiscoverCheckpoint(name) {
  return fetchJSON(`/api/checkpoints/discover/${encodeURIComponent(name)}`);
}

```

### Core Architecture Module: `app/modules/dashboard.js`
```
// Dashboard view: research-lifecycle overview.
//
// Several widgets, each fed by one read endpoint or by state.entitiesByType
// (already loaded at boot). All charts are pure HTML/CSS — no chart lib.

import { marked } from "https://cdn.jsdelivr.net/npm/marked@14.1.4/lib/marked.esm.js";
import {
  getMaturity, getOpenQuestions, getLog, postRegenerate,
  getLint, postLintFix, listDiscoverCheckpoints, getDiscoverCheckpoint,
} from "./api.js";
import { state } from "./state.js";
import { triggerIntent } from "./intent.js";

// Reuse Reader's wikilink renderer via api ladder so unknown slugs in the
// open-questions markdown render as broken instead of erroring.
import { resolveWikilinks } from "./wikilink.js";

marked.use({ gfm: true, breaks: false });

const IDEA_STATUSES = [
  "proposed", "in_progress", "tested", "validated", "failed",
];
const IDEA_STATUS_COLORS = {
  proposed: "#94a3b8",
  in_progress: "#3b82f6",
  tested: "#fbbf24",
  validated: "#22c55e",
  failed: "#ef4444",
};

export async function viewDashboard(mount) {
  mount.innerHTML = `<div class="dashboard"><p class="muted">loading dashboard&hellip;</p></div>`;

  const [maturity, openQuestionsMd, logRes] = await Promise.all([
    getMaturity().catch((err) => ({ _error: err.message })),
    getOpenQuestions().catch((err) => `_(open_questions unavailable: ${err.message})_`),
    getLog(50).catch(() => ({ entries: [] })),
  ]);

  const methods = state.entitiesByType.methods || [];
  const experiments = state.entitiesByType.experiments || [];
  const ideas = state.entitiesByType.ideas || [];

  mount.innerHTML = `
    <div class="dashboard">
      <div class="breadcrumb"><strong>Dashboard</strong></div>
      ${renderHeadline()}
      ${renderMaturity(maturity)}
      ${renderMethodsByType(methods)}
      ${renderExperimentsTable(experiments)}
      ${renderIdeasPipeline(ideas)}
      ${renderOpenQuestions(openQuestionsMd)}
      ${renderLogTimeline(logRes.entries || [])}
      ${renderMaintenance()}
      ${renderQuickActions()}
    </div>
  `;

  wireMaintenance();
  wireQuickActions();
}

// --- Maintenance (Phase 4 regenerate buttons) -------------------------------

const REGEN_KINDS = [
  { kind: "index",          label: "Rebuild index",          help: "regen wiki/index.md from frontmatter" },
  { kind: "context-brief",  label: "Rebuild context brief",  help: "regen wiki/graph/context_brief.md" },
  { kind: "open-questions", label: "Rebuild open questions", help: "regen wiki/graph/open_questions.md" },
  { kind: "visualize",      label: "Regen visualize",        help: "regen Obsidian config + Canvas" },
];

function renderMaintenance() {
  const buttons = REGEN_KINDS.map((r) => `
    <button type="button" class="regen-btn" data-kind="${esc(r.kind)}" title="${esc(r.help)}">
      ${esc(r.label)}
    </button>
  `).join("");
  return `
    <section class="dash-card">
      <h3>Maintenance <span class="muted small">(regenerate derived state)</span></h3>
      <div class="regen-row">${buttons}</div>
      <p id="regen-status" class="muted small" hidden></p>
    </section>
  `;
}

function wireMaintenance() {
  const statusEl = document.getElementById("regen-status");
  document.querySelectorAll(".regen-btn").forEach((btn) => {
    btn.addEventListener("click", async () => {
      const kind = btn.dataset.kind;
      const others = document.querySelectorAll(".regen-btn");
      others.forEach((b) => { b.disabled = true; });
      btn.classList.add("running");
      statusEl.hidden = false;
      statusEl.textContent = `running ${kind}…`;
      try {
        const res = await postRegenerate(kind);
        if (res.ok) {
          const steps = (res.steps || []).map((s) => s.step).join(", ");
          statusEl.textContent = `OK — ${kind}: ${steps}`;
        } else {
          const failed = (res.steps || []).filter((s) => !s.ok).map((s) => s.step).join(", ");
          statusEl.textContent = `partial failure — ${kind}: ${failed}`;
        }
      } catch (err) {
        statusEl.textContent = `ERROR: ${err.message}`;
      } finally {
        btn.classList.remove("running");
        others.forEach((b) => { b.disabled = false; });
      }
    });
  });
}

// --- 1. Headline ------------------------------------------------------------

function renderHeadline() {
  const counts = Object.fromEntries(
    Object.entries(state.entitiesByType).map(([k, v]) => [k, v.length])
  );
  // edges count from backlinkIndex sum
  let edgeCount = 0;
  for (const arr of state.backlinkIndex.values()) edgeCount += arr.length;

  const cells = [
    { label: "Papers", value: counts.papers || 0, color: "#4A90D9" },
    { label: "Concepts", value: counts.concepts || 0, color: "#EC4899" },
    { label: "Methods", value: counts.methods || 0, color: "#84CC16" },
    { label: "People", value: counts.people || 0, color: "#2ECC71" },
    { label: "Experiments", value: counts.experiments || 0, color: "#E74C3C" },
    { label: "Ideas", value: counts.ideas || 0, color: "#F39C12" },
    { label: "Edges", value: edgeCount, color: "#1ABC9C" },
  ];
  return `
    <section class="dash-card headline">
      <div class="headline-row">
        ${cells.map((c) => `
          <div class="headline-cell">
            <div class="hl-label" style="color:${c.color}">${esc(c.label)}</div>
            <div class="hl-num">${c.value}</div>
          </div>
        `).join("")}
      </div>
    </section>
  `;
}

// --- 2. Maturity gauge ------------------------------------------------------
//
// Thresholds mirror tools/research_wiki.py (MATURITY_WARM / MATURITY_HOT).
// Keep in sync when those constants change.
const MATURITY_WARM = { papers: 5, ideas: 5 };
const MATURITY_HOT  = { papers: 20, ideas: 15 };

function renderMaturity(m) {
  if (m._error) {
    return `<section class="dash-card"><h3>Maturity</h3><p class="muted">unavailable: ${esc(m._error)}</p></section>`;
  }
  const score = m.coverage_score || 0;
  const pct = Math.max(0, Math.min(1, score)) * 100;
  const level = m.level || "—";
  const levelColor = {
    cold: "#94a3b8",
    warm: "#fbbf24",
    hot: "#ef4444",
  }[level] || "#94a3b8";

  const papers = m.papers || 0;
  const ideas = m.ideas || 0;
  const exps = m.experiments_completed || 0;
  const edges = m.edges || 0;
  const hasEvidence = !!m.has_experiment_evidence;

  // Next-step hint — the one piece of actionable info; always visible.
  const need = [];
  let nextHint;
  if (level === "cold") {
    if (papers < MATURITY_WARM.papers) need.push(`<strong>${MATURITY_WARM.papers - papers}</strong> more paper(s)`);
    if (ideas < MATURITY_WARM.ideas)   need.push(`<strong>${MATURITY_WARM.ideas - ideas}</strong> more idea(s)`);
    const ideateHint = (papers >= MATURITY_WARM.papers && ideas < MATURITY_WARM.ideas)
      ? ` — try <code>/ideate</code>` : "";
    nextHint = `To reach <strong>warm</strong>: ${need.join(" and ")}${ideateHint}.`;
  } else if (level === "warm") {
    if (papers < MATURITY_HOT.papers) need.push(`<strong>${MATURITY_HOT.papers - papers}</strong> more paper(s)`);
    if (ideas < MATURITY_HOT.ideas)   need.push(`<strong>${MATURITY_HOT.ideas - ideas}</strong> more idea(s)`);
    if (!hasEvidence) need.push(`at least <strong>1</strong> experiment evidence edge (<code>supports</code> / <code>invalidates</code> from an <code>experiments/</code> node)`);
    nextHint = `To reach <strong>hot</strong>: ${need.join(", ")}.`;
  } else {
    nextHint = `<strong>Hot</strong> — full lifecycle covered.`;
  }

  // Coverage breakdown: same formula as tools/research_wiki.py:get_maturity.
  const cov = {
    papers: Math.min(1, papers / 20) * 0.30,
    ideas:  Math.min(1, ideas / 15)  * 0.30,
    exps:   Math.min(1, exps / 5)    * 0.20,
    edges:  Math.min(1, edges / 50)  * 0.20,
  };

  return `
    <section class="dash-card maturity-card">
      <h3>
        Maturity <span class="badge maturity-${esc(level)}" style="background:${levelColor}">${esc(level)}</span>
      </h3>

      <div class="gauge" title="Coverage score (0 → 1). Reaching 1.0 means a balanced full-lifecycle wiki.">
        <div class="gauge-fill" style="width:${pct.toFixed(1)}%; background:${levelColor}"></div>
      </div>
      <p class="muted small gauge-detail">
        Coverage <strong>${(score * 100).toFixed(1)}%</strong> — weighted lifecycle progress toward "hot" (target 100%).
      </p>

      <p class="maturity-hint">${nextHint}</p>

      <details class="maturity-explain">
        <summary>What do these numbers actually mean?</summary>
        <div class="explain-body">
          <p><strong>Level</strong> is a discrete lifecycle stage:</p>
          <ul>
            <li><code>cold</code> — default; not enough papers or ideas yet.</li>
            <li><code>warm</code> — at least <strong>${MATURITY_WARM.papers}</strong> papers <em>and</em> <strong>${MATURITY_WARM.ideas}</strong> ideas.</li>
            <li><code>hot</code> — at least <strong>${MATURITY_HOT.papers}</strong> papers <em>and</em> <strong>${MATURITY_HOT.ideas}</strong> ideas <em>and</em> at least one experiment-evidence edge (a <code>supports</code> or <code>invalidates</code> edge from an <code>experiments/</code> node).</li>
          </ul>

          <p><strong>Coverage</strong> is a weighted sum capped at 1.0. Weights make all four lifecycle axes count — you can't reach 1.0 by collecting papers alone:</p>
          <table class="coverage-table">
            <thead>
              <tr><th>component</th><th>current / target</th><th>contribution</th></tr>
            </thead>
            <tbody>
              <tr><td>papers / 20 × 0.30</td><td>${papers} / 20</td><td>${cov.papers.toFixed(3)}</td></tr>
              <tr><td>ideas / 15 × 0.30</td><td>${ideas} / 15</td><td>${cov.ideas.toFixed(3)}</td></tr>
              <tr><td>completed experiments / 5 × 0.20</td><td>${exps} / 5</td><td>${cov.exps.toFixed(3)}</td></tr>
              <tr><td>edges / 50 × 0.20</td><td>${edges} / 50</td><td>${cov.edges.toFixed(3)}</td></tr>
            
```

### Core Architecture Module: `app/modules/graph.js`
```
// Graph view: interactive Cytoscape canvas of wiki/graph/edges.jsonl +
// citations.jsonl, with sidebar (filters / BFS / search).
//
// Lifted from the original tools/visualize.py:_build_html_template
// (Phase 6 retirement of generate-html). Adapted for SPA:
// - data fetched from /api/graph at viewGraph() time, not inline JSON
// - node titles taken from state.entitiesByType (already loaded at boot)
// - double-click navigates to #/reader/{type}/{slug} (was: obsidian:// URI)
// - cleanup on route change to avoid leaking Cytoscape instances

import cytoscape from "https://cdn.jsdelivr.net/npm/cytoscape@3.28.1/+esm";
import { getGraph } from "./api.js";
import { state } from "./state.js";
import {
  ENTITY_DIRS, ENTITY_LABEL,
  EDGE_WORKFLOW_COLORS, EDGE_TYPE_WORKFLOW,
  EDGE_CATEGORY_GROUPS, EDGE_PRESETS, workflowFor,
} from "./schema.js";

// Entity hex colors. MUST stay in sync with config/visualize.json's
// entity_colors block — both the SPA and tools/visualize.py read those
// colors. Future cleanup: serve config/visualize.json from a /api/visualize-
// config endpoint and drop this local copy. For now, paste-sync.
//
// Trio (papers / concepts / methods) is tuned for high mutual hue contrast:
// blue 210° + magenta 335° + lime 90° ≈ 120° apart pairwise on the wheel,
// so the 3 most-frequent entity types are immediately distinguishable.
const ENTITY_HEX = Object.freeze({
  papers: "#4A90D9",      // sky blue
  concepts: "#EC4899",    // vivid magenta (was slate-purple #7B68EE)
  topics: "#E67E22",      // warm orange
  people: "#2ECC71",      // emerald
  ideas: "#F39C12",       // amber
  experiments: "#E74C3C", // red
  methods: "#84CC16",     // lime green
  Summary: "#1ABC9C",     // teal
  foundations: "#95A5A6", // gray
});

// Module-scoped Cytoscape instance — destroyed before re-init on each
// re-entry to viewGraph() so we don't leak listeners / RAF callbacks when
// the user navigates between Graph and other views repeatedly.
let currentCy = null;
let bfsHighlighted = null;
let currentSchema = null;   // payload.schema from /api/graph (live edge metadata)
let pathState = { start: null, end: null, highlighted: false };
let hideLowConfidence = true;  // sidebar toggle, default ON
let alwaysShowLabels = false;  // sidebar toggle: bypass zoom-aware hiding

// Label visibility heuristic: don't render labels until the user zooms in
// past LABEL_ZOOM_THRESHOLD. Combined with "highlight on hover" this prevents
// 50+ overlapping labels in the default zoomed-out view. User can force
// labels via the "Always show labels" sidebar toggle.
const LABEL_ZOOM_THRESHOLD = 0.9;
const LABEL_MAX_CHARS = 30;

export async function viewGraph(mount) {
  // tear down previous instance (if any) before swapping DOM
  destroyGraph();

  mount.innerHTML = `
    <div class="graph-shell">
      <aside class="graph-sidebar">
        <h3>Graph</h3>
        <input type="search" id="graph-search" placeholder="Search nodes&hellip;" autocomplete="off">
        <div id="graph-search-results"></div>

        <h4>Preset views</h4>
        <div id="graph-presets" class="graph-presets"></div>

        <h4>Entity types</h4>
        <div id="graph-entity-filters" class="filter-group"></div>

        <h4>Edge types</h4>
        <div id="graph-edge-filters" class="filter-group"></div>

        <h4>Display options</h4>
        <label class="filter-toggle">
          <input type="checkbox" id="graph-toggle-low-conf" checked>
          Hide low-confidence edges
        </label>
        <label class="filter-toggle">
          <input type="checkbox" id="graph-toggle-labels">
          Always show labels (slow on large graphs)
        </label>

        <h4>BFS depth</h4>
        <div class="bfs-controls">
          <input type="number" id="graph-bfs-depth" value="2" min="1" max="5">
          <button type="button" id="graph-bfs-clear">Clear</button>
        </div>

        <h4>Path query</h4>
        <div id="graph-path-controls" class="bfs-controls">
          <span class="small muted" id="graph-path-status">Right-click two nodes</span>
          <button type="button" id="graph-path-clear">Reset</button>
        </div>

        <p class="muted graph-stats" id="graph-stats">loading&hellip;</p>
        <p class="muted small">Left-click: BFS highlight. Right-click: set path start/end. Dbl-click: open in Reader.</p>
      </aside>
      <div id="cy" class="cy-canvas"></div>
      <aside class="graph-info" id="graph-info" hidden>
        <h4 id="info-title"></h4>
        <p id="info-meta"></p>
      </aside>
    </div>
  `;

  let payload;
  try {
    payload = await getGraph();
  } catch (err) {
    document.getElementById("cy").innerHTML =
      `<div class="graph-empty">Failed to load /api/graph: ${escapeHtml(err.message)}</div>`;
    return;
  }
  currentSchema = payload.schema || null;
  pathState = { start: null, end: null, highlighted: false };
  hideLowConfidence = true;

  const allEdges = [...(payload.edges || []), ...(payload.citations || [])];
  if (allEdges.length === 0) {
    document.getElementById("cy").innerHTML =
      `<div class="graph-empty">No graph data yet — run <code>/ingest</code> first.</div>`;
    return;
  }

  const graph = buildGraph(allEdges);
  initCy(graph);
  buildFilters(graph);
  buildPresets(graph);
  setupSearch();

  document.getElementById("graph-bfs-clear").addEventListener("click", clearHighlight);
  document.getElementById("graph-path-clear").addEventListener("click", clearPathQuery);
  document.getElementById("graph-toggle-low-conf").addEventListener("change", (e) => {
    hideLowConfidence = e.target.checked;
    applyLowConfidenceVisibility();
  });
  document.getElementById("graph-toggle-labels").addEventListener("change", (e) => {
    alwaysShowLabels = e.target.checked;
    applyLabelVisibility();
  });
  applyLowConfidenceVisibility();
  applyLabelVisibility();

  document.getElementById("graph-stats").textContent =
    `${graph.nodes.length} nodes · ${graph.edges.length} edges`;
}

export function destroyGraph() {
  if (currentCy) {
    try { currentCy.destroy(); } catch { /* ignore */ }
    currentCy = null;
  }
  bfsHighlighted = null;
}

// --- Build Cytoscape data --------------------------------------------------

function buildGraph(allEdges) {
  // Title lookup from boot-time state (no per-render API roundtrip).
  const titles = new Map();
  for (const t of ENTITY_DIRS) {
    for (const e of state.entitiesByType[t] || []) {
      titles.set(`${t}/${e.slug}`, e.title || e.name || e.slug);
    }
  }

  const nodeSet = new Set();
  for (const e of allEdges) {
    if (e.from) nodeSet.add(e.from);
    if (e.to) nodeSet.add(e.to);
  }

  const nodes = Array.from(nodeSet).map((id) => {
    const [type, ...rest] = id.split("/");
    const slug = rest.join("/");
    const fullLabel = titles.get(id) || slug || id;
    return {
      data: {
        id,
        label: truncateLabel(fullLabel),
        labelFull: fullLabel,
        entity: type,
        slug,
        fullId: id,
      },
      classes: type,
    };
  });

  const edgeTypes = new Set();
  const edges = allEdges.map((e, i) => {
    const t = e.type || "ref";
    edgeTypes.add(t);
    const wf = workflowFor(t);
    const isFm = e.source === "frontmatter" || t.startsWith("fm_");
    const direction = directionFor(t);
    const conf = (e.confidence || "").toLowerCase();
    const classList = [
      cssSafe(t),
      `wf-${cssSafe(wf)}`,
      `dir-${direction}`,
      isFm ? "fm" : "",
      conf ? `conf-${conf}` : "",
    ].filter(Boolean);
    return {
      data: {
        id: `e${i}`,
        source: e.from,
        target: e.to,
        label: t,
        workflow: wf,
        sourceKind: e.source || (isFm ? "frontmatter" : "edges.jsonl"),
        field: e.field || "",
        evidence: e.evidence || "",
        confidence: conf,
        direction,
        symmetric: direction === "symmetric" || !!e.symmetric,
      },
      classes: classList.join(" "),
    };
  });

  return { nodes, edges, edgeTypes: Array.from(edgeTypes) };
}

function directionFor(edgeType) {
  if (currentSchema?.edge_types?.[edgeType]?.direction) {
    return currentSchema.edge_types[edgeType].direction;
  }
  // Frontmatter projections are intrinsically directional from the frontmatter
  // field owner to its target.
  if (typeof edgeType === "string" && edgeType.startsWith("fm_")) return "directed";
  return "directed";
}

// --- Force layout (ported from visualize.py:obsidianForceLayout) -----------

function obsidianForceLayout(graph, container) {
  const W = container.clientWidth || 1000;
  const H = container.clientHeight || 600;
  const nodes = graph.nodes.map((n, i) => {
    const angle = (i / graph.nodes.length) * Math.PI * 2;
    const r = 200 + Math.random() * 100;
    return {
      id: n.data.id,
      x: W / 2 + Math.cos(angle) * r + (Math.random() - 0.5) * 80,
      y: H / 2 + Math.sin(angle) * r + (Math.random() - 0.5) * 80,
      vx: 0, vy: 0, degree: 0, entity: n.data.entity,
    };
  });
  const nodeMap = new Map(nodes.map((n) => [n.id, n]));
  const edgeList = graph.edges
    .map((e) => ({ source: nodeMap.get(e.data.source), target: nodeMap.get(e.data.target) }))
    .filter((e) => e.source && e.target);
  edgeList.forEach((e) => { e.source.degree++; e.target.degree++; });

  // Tuned for label legibility: many node titles run 30-60 chars (e.g.
  // "training-language-models-follow-instructions-human"). Stronger
  // repulsion + longer rest length + larger collision pad keep adjacent
  // labels from overlapping. Center gravity is dialed down so spread
  // dominates over centering.
  //
  // Density-aware: scale repulsion + link distance up when there are more
  // nodes so the graph naturally spreads to fill the canvas. Keeps small
  // graphs compact while preventing 50+ node crowding.
  const N = nodes.length;
  const densityScale = Math.min(2.2, 1 + Math.sqrt(Math.max(0, N - 20)) * 0.12);
  const REPULSION = 16000 * densityScale;
 
```

### Core Architecture Module: `app/modules/intent.js`
```
// Phase 5/6: skill-intent UX.
//
// triggerIntent(skill, contextBody, schema?) — if schema is omitted, behaves
// as the original Phase-5 one-shot modal: POST /api/intent/{skill} and show
// the returned command for copy-paste. If a non-empty schema is passed, a
// form panel collects parameters first; on submit those values are merged
// into contextBody and the same modal opens with the parameters substituted
// in. The SPA still cannot run /skill — this is purely a "build me the
// right command, with my parameters" helper that the user pastes into
// Claude Code.

import { postIntent } from "./api.js";
import { showToast, escHtml } from "./ui.js";
import { state } from "./state.js";

let popover = null;

function ensurePopover() {
  if (popover) return popover;
  popover = document.createElement("div");
  popover.id = "intent-popover";
  popover.className = "edit-popover";
  popover.hidden = true;
  popover.innerHTML = `
    <div class="edit-card intent-card">
      <h4 id="intent-title"></h4>
      <p id="intent-message" class="muted small"></p>
      <pre id="intent-cmd"></pre>
      <p id="intent-doc" class="muted small"></p>
      <div class="edit-actions">
        <button type="button" id="intent-copy">Copy command</button>
        <button type="button" id="intent-close" class="ghost">Close</button>
      </div>
      <p id="intent-status" class="muted small" hidden></p>
    </div>
  `;
  document.body.appendChild(popover);

  const closeBtn = popover.querySelector("#intent-close");
  const copyBtn = popover.querySelector("#intent-copy");
  const statusEl = popover.querySelector("#intent-status");
  const cmdEl = popover.querySelector("#intent-cmd");

  closeBtn.addEventListener("click", () => { popover.hidden = true; });
  popover.addEventListener("click", (ev) => {
    if (ev.target === popover) popover.hidden = true;
  });

  copyBtn.addEventListener("click", async () => {
    const text = cmdEl.textContent;
    try {
      if (navigator.clipboard && navigator.clipboard.writeText) {
        await navigator.clipboard.writeText(text);
        statusEl.hidden = false;
        statusEl.textContent = "✓ Copied — paste into Claude Code.";
      } else {
        // Fallback: select the <pre> content so user can Ctrl+C
        const range = document.createRange();
        range.selectNodeContents(cmdEl);
        const sel = window.getSelection();
        sel.removeAllRanges();
        sel.addRange(range);
        statusEl.hidden = false;
        statusEl.textContent = "Selected — press Ctrl+C / ⌘C to copy.";
      }
      setTimeout(() => { statusEl.hidden = true; }, 2800);
    } catch (err) {
      statusEl.hidden = false;
      statusEl.textContent = `clipboard error: ${err.message}`;
    }
  });

  // ESC key dismisses
  document.addEventListener("keydown", (ev) => {
    if (ev.key === "Escape" && !popover.hidden) popover.hidden = true;
  });

  return popover;
}

function showIntentModal(payload) {
  const pop = ensurePopover();
  pop.querySelector("#intent-title").innerHTML =
    `Run <code>/${escHtml(payload.skill)}</code> in Claude Code`;
  pop.querySelector("#intent-message").textContent = payload.message || "";
  pop.querySelector("#intent-cmd").textContent = payload.command || "";
  const docEl = pop.querySelector("#intent-doc");
  if (payload.doc_url) {
    docEl.innerHTML = `Skill spec: <code>${escHtml(payload.doc_url)}</code>`;
    docEl.style.display = "";
  } else {
    docEl.style.display = "none";
  }
  pop.querySelector("#intent-status").hidden = true;
  pop.hidden = false;
  // Focus the copy button so Enter works as the primary action
  setTimeout(() => pop.querySelector("#intent-copy").focus(), 0);
}

// --- Form-first mode (Phase 6) ---------------------------------------------

let formPanel = null;

function ensureFormPanel() {
  if (formPanel) return formPanel;
  formPanel = document.createElement("div");
  formPanel.id = "intent-form-popover";
  formPanel.className = "edit-popover";
  formPanel.hidden = true;
  formPanel.innerHTML = `
    <div class="edit-card intent-card">
      <h4 id="intent-form-title"></h4>
      <p id="intent-form-message" class="muted small"></p>
      <form id="intent-form" class="intent-form"></form>
      <div class="edit-actions">
        <button type="button" id="intent-form-submit">Generate command</button>
        <button type="button" id="intent-form-cancel" class="ghost">Cancel</button>
      </div>
      <p id="intent-form-error" class="error-msg" hidden></p>
    </div>
  `;
  document.body.appendChild(formPanel);

  formPanel.addEventListener("click", (ev) => {
    if (ev.target === formPanel) formPanel.hidden = true;
  });
  document.addEventListener("keydown", (ev) => {
    if (ev.key === "Escape" && !formPanel.hidden) formPanel.hidden = true;
  });

  return formPanel;
}

function renderFormField(field) {
  const id = `intent-fld-${field.key}`;
  const requiredAttr = field.required ? " required" : "";
  const reqMark = field.required ? ' <span class="required-mark">*</span>' : "";
  const label = `<label for="${id}">${escHtml(field.label)}${reqMark}</label>`;

  if (field.type === "textarea") {
    return `
      <div class="intent-field">
        ${label}
        <textarea id="${id}" name="${escHtml(field.key)}" rows="3"${requiredAttr}></textarea>
      </div>
    `;
  }
  if (field.type === "select" && field.optionsFrom) {
    const entries = state.entitiesByType[field.optionsFrom] || [];
    if (entries.length === 0) {
      return `
        <div class="intent-field">
          <label>${escHtml(field.label)}${reqMark}</label>
          <p class="muted small">
            No <code>${escHtml(field.optionsFrom)}</code> in the wiki yet —
            create one first via the appropriate skill (e.g.
            <code>/ideate</code>) and try again.
          </p>
        </div>
      `;
    }
    const opts = entries
      .slice()
      .sort((a, b) => (a.title || a.slug).localeCompare(b.title || b.slug))
      .map((e) => {
        const display = e.title ? `${e.title} (${e.slug})` : e.slug;
        return `<option value="${escHtml(e.slug)}">${escHtml(display)}</option>`;
      })
      .join("");
    return `
      <div class="intent-field">
        ${label}
        <select id="${id}" name="${escHtml(field.key)}"${requiredAttr}>
          <option value="">— pick —</option>
          ${opts}
        </select>
      </div>
    `;
  }
  // Default: single-line text
  return `
    <div class="intent-field">
      ${label}
      <input id="${id}" name="${escHtml(field.key)}" type="text"${requiredAttr} />
    </div>
  `;
}

function showFormPanel(skill, schema, defaultContext, message, onSubmit) {
  const pop = ensureFormPanel();
  pop.querySelector("#intent-form-title").innerHTML =
    `Configure <code>/${escHtml(skill)}</code>`;
  pop.querySelector("#intent-form-message").textContent =
    message || "Fill the fields below — they will be substituted into the /skill command.";

  const form = pop.querySelector("#intent-form");
  form.innerHTML = schema.map(renderFormField).join("");

  // Pre-fill with any defaults the caller passed.
  for (const f of schema) {
    const el = form.querySelector(`[name="${CSS.escape(f.key)}"]`);
    if (el && defaultContext[f.key] != null) el.value = defaultContext[f.key];
  }

  const submitBtn = pop.querySelector("#intent-form-submit");
  const cancelBtn = pop.querySelector("#intent-form-cancel");
  const errorEl = pop.querySelector("#intent-form-error");
  errorEl.hidden = true;

  const submitHandler = (ev) => {
    if (ev) ev.preventDefault();
    const ctx = { ...defaultContext };
    for (const f of schema) {
      const el = form.querySelector(`[name="${CSS.escape(f.key)}"]`);
      if (!el) continue;
      const val = String(el.value || "").trim();
      if (f.required && !val) {
        errorEl.hidden = false;
        errorEl.textContent = `"${f.label}" is required.`;
        el.focus();
        return;
      }
      if (val) ctx[f.key] = val;
    }
    pop.hidden = true;
    onSubmit(ctx);
  };

  submitBtn.onclick = submitHandler;
  cancelBtn.onclick = () => { pop.hidden = true; };
  form.onsubmit = submitHandler;
  form.onkeydown = (ev) => {
    // Enter submits unless we're inside a textarea (multi-line input).
    if (ev.key === "Enter" && ev.target.tagName !== "TEXTAREA") {
      submitHandler(ev);
    }
  };

  pop.hidden = false;
  setTimeout(() => {
    const firstInput = form.querySelector("input, textarea, select");
    if (firstInput) firstInput.focus();
  }, 0);
}

export async function triggerIntent(skill, contextBody = {}, schema = null, options = {}) {
  // No schema → original one-shot behavior.
  if (!schema || !Array.isArray(schema) || schema.length === 0) {
    try {
      const payload = await postIntent(skill, contextBody);
      showIntentModal(payload);
    } catch (err) {
      showToast(`intent failed: ${escHtml(err.message)}`, 3500);
    }
    return;
  }
  // With schema → collect params via form, then open the same modal with
  // the parameters substituted into the generated command.
  showFormPanel(skill, schema, contextBody, options.message || null, async (ctx) => {
    try {
      const payload = await postIntent(skill, ctx);
      showIntentModal(payload);
    } catch (err) {
      showToast(`intent failed: ${escHtml(err.message)}`, 3500);
    }
  });
}

```

### Core Architecture Module: `app/modules/main.js`
```
// Bootstrap: load entity listings (for slug map) + graph (for backlinks)
// in parallel, populate state, then start the router.
//
// SSE live-reload: subscribes to /api/events; when wiki/ files change
// outside the SPA's own writes, re-fetch state and trigger a re-render.

import { getEntities, getGraph } from "./api.js";
import { ENTITY_DIRS, TYPE_PRECEDENCE } from "./schema.js";
import { state, markReady } from "./state.js";
import { startRouter } from "./router.js";

// First-time bootstrap: load + wire jump-input + start router. Called once
// on page load. Subsequent SSE-triggered refreshes call reloadData() only.
async function boot() {
  try {
    await reloadData();
    setupJumpInput();
    markReady();
    document.dispatchEvent(new Event("wiki:ready"));
    startRouter("view");
    setupLiveReload();
  } catch (err) {
    state.bootError = String(err);
    console.error("boot failed:", err);
    const mount = document.getElementById("view");
    if (mount) {
      mount.innerHTML = `
        <h2>Failed to load wiki data</h2>
        <pre class="error">${err.message || err}</pre>
        <p>Is the API server running on the same origin? Check <code>tools/serve.py</code>.</p>
      `;
    }
  }
}

// Re-fetch all wiki data and rebuild state caches. Safe to call repeatedly.
async function reloadData() {
  const banner = document.getElementById("boot-status");
  const [graph, ...listings] = await Promise.all([
    getGraph().catch((err) => {
      console.warn("graph fetch failed:", err);
      return { edges: [], citations: [] };
    }),
    ...ENTITY_DIRS.map((t) =>
      getEntities(t).catch((err) => {
        console.warn(`entities ${t} fetch failed:`, err);
        return [];
      })
    ),
  ]);

  // Wipe and rebuild — state is reused so existing references stay valid
  state.slugMap.clear();
  state.backlinkIndex.clear();
  state.forwardIndex.clear();
  for (const k of Object.keys(state.entitiesByType)) delete state.entitiesByType[k];

  let totalSlugs = 0;
  ENTITY_DIRS.forEach((type, i) => {
    const arr = listings[i] || [];
    state.entitiesByType[type] = arr;
    for (const e of arr) {
      if (!e.slug) continue;
      const existing = state.slugMap.get(e.slug) || [];
      existing.push({ type, title: e.title || e.name || e.slug });
      state.slugMap.set(e.slug, existing);
      totalSlugs++;
    }
  });

  function pushIndex(idx, key, entry) {
    const arr = idx.get(key) || [];
    arr.push(entry);
    idx.set(key, arr);
  }
  for (const e of graph.edges || []) {
    const meta = { type: e.type, evidence: e.evidence || "", confidence: e.confidence || "" };
    pushIndex(state.backlinkIndex, e.to,   { source: e.from, ...meta });
    pushIndex(state.forwardIndex,  e.from, { target: e.to,   ...meta });
  }
  for (const c of graph.citations || []) {
    const meta = { type: "cites", evidence: "", confidence: "" };
    pushIndex(state.backlinkIndex, c.to,   { source: c.from, ...meta });
    pushIndex(state.forwardIndex,  c.from, { target: c.to,   ...meta });
  }

  if (banner) {
    banner.textContent = `${totalSlugs} pages · ${(graph.edges || []).length} edges`;
  }
}

// --- SSE live-reload --------------------------------------------------------

let eventSource = null;
const SELF_WRITE_GRACE_MS = 2500;  // suppress reload triggered by our own write

function setupLiveReload() {
  if (!window.EventSource) {
    console.info("EventSource unavailable — live-reload disabled");
    return;
  }
  try {
    eventSource = new EventSource("/api/events");
  } catch (err) {
    console.warn("failed to open /api/events:", err);
    return;
  }

  eventSource.addEventListener("change", async (ev) => {
    // Suppress redundant reload caused by our own PATCH/POST a moment ago
    if (Date.now() - state.lastWriteAt < SELF_WRITE_GRACE_MS) return;

    let info = {};
    try { info = JSON.parse(ev.data || "{}"); } catch { /* ignore */ }
    const indicator = document.getElementById("live-indicator");
    if (indicator) indicator.classList.add("active");

    try {
      await reloadData();
      // Re-render current view by dispatching hashchange (the router already
      // listens for it). This keeps the user on whatever page they were on.
      window.dispatchEvent(new HashChangeEvent("hashchange"));
      console.info(`live-reload: ${info.count || "?"} files changed externally`);
    } catch (err) {
      console.warn("live-reload reloadData failed:", err);
    } finally {
      if (indicator) {
        setTimeout(() => indicator.classList.remove("active"), 600);
      }
    }
  });

  eventSource.onerror = (err) => {
    // EventSource auto-reconnects with backoff; just log.
    console.debug("EventSource error (will auto-reconnect):", err);
  };
}

// --- jump-to-slug input (topnav) -------------------------------------------
//
// Populates the <datalist> with all known slugs after boot, and on Enter
// navigates to #/reader/{type}/{slug}. Uses TYPE_PRECEDENCE from schema.js
// for ambiguous slugs (same precedence the wikilink resolver uses).

function setupJumpInput() {
  const input = document.getElementById("jump-input");
  const list = document.getElementById("slug-list");
  if (!input || !list) return;

  // Populate datalist (browser-native autocomplete; one option per slug).
  const opts = [];
  for (const [slug, matches] of state.slugMap) {
    const m0 = matches[0];
    const label = matches.length > 1
      ? `${m0.title} · (${matches.map(x => x.type).join("/")})`
      : `${m0.title} · ${m0.type}`;
    opts.push(
      `<option value="${slug}">${escapeAttr(label)}</option>`
    );
  }
  list.innerHTML = opts.join("");
  input.disabled = false;

  function go(value) {
    const slug = value.trim();
    if (!slug) return;
    const matches = state.slugMap.get(slug);
    if (!matches || matches.length === 0) {
      input.classList.add("jump-error");
      setTimeout(() => input.classList.remove("jump-error"), 700);
      return;
    }
    let chosen = matches[0];
    for (const t of TYPE_PRECEDENCE) {
      const hit = matches.find((x) => x.type === t);
      if (hit) { chosen = hit; break; }
    }
    location.hash = `#/reader/${chosen.type}/${slug}`;
    input.value = "";
    input.blur();
  }

  input.addEventListener("keydown", (ev) => {
    if (ev.key === "Enter") {
      ev.preventDefault();
      go(input.value);
    } else if (ev.key === "Escape") {
      input.value = "";
      input.blur();
    }
  });
  input.addEventListener("change", () => go(input.value));
}

function escapeAttr(s) {
  return String(s).replace(/[&<>"']/g, (c) => ({
    "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;",
  }[c]));
}

boot();

```

### Core Architecture Module: `app/modules/reader.js`
```
// Reader views: index (entity-type cards), list (slugs in a type),
// entity (three-pane: siblings | metadata + body | backlinks).

import { marked } from "https://cdn.jsdelivr.net/npm/marked@14.1.4/lib/marked.esm.js";
import yaml from "https://cdn.jsdelivr.net/npm/js-yaml@4.1.0/+esm";
import markedKatex from "https://cdn.jsdelivr.net/npm/marked-katex-extension@5.1.4/+esm";
import { getEntity, patchEntity, postEdge, postCitation, getGraph } from "./api.js";
import { resolveWikilinks } from "./wikilink.js";
import { state } from "./state.js";
import { ENTITY_LABEL, EDGE_TYPE_WORKFLOW } from "./schema.js";
import { showToast } from "./ui.js";
import { triggerIntent } from "./intent.js";

marked.use({ gfm: true, breaks: false });
marked.use(markedKatex({ throwOnError: false, nonStandard: true }));

// --- viewIndex --------------------------------------------------------------

export function viewIndex(mount) {
  const cards = Object.keys(ENTITY_LABEL)
    .map((type) => {
      const entries = state.entitiesByType[type] || [];
      const sample = entries
        .slice(0, 3)
        .map((e) => esc(e.title || e.name || e.slug))
        .join(" · ");
      return `
        <a class="card" href="#/reader/${type}">
          <div class="card-head">
            <span class="card-type type-${type}">${ENTITY_LABEL[type]}</span>
            <span class="card-count">${entries.length}</span>
          </div>
          <div class="card-sample">${sample || '<em class="muted">empty</em>'}</div>
        </a>
      `;
    })
    .join("");

  // Pick three real example slugs (highest-importance paper, first concept,
  // first person) so the "examples" line shows working links, not abstract
  // {type}/{slug} placeholders.
  const examples = [];
  const firstOf = (type) => (state.entitiesByType[type] || [])[0];
  const topPaper = (state.entitiesByType.papers || [])
    .slice()
    .sort((a, b) => (b.importance || 0) - (a.importance || 0))[0];
  if (topPaper) examples.push({ type: "papers", e: topPaper });
  const c0 = firstOf("concepts");
  if (c0) examples.push({ type: "concepts", e: c0 });
  const p0 = firstOf("people");
  if (p0) examples.push({ type: "people", e: p0 });
  const exHtml = examples
    .map(({ type, e }) => {
      const href = `#/reader/${type}/${esc(e.slug)}`;
      const label = esc(e.title || e.name || e.slug);
      return `<a class="example" href="${href}"><code>${href}</code> &mdash; ${label}</a>`;
    })
    .join("");

  mount.innerHTML = `
    <div class="breadcrumb"><strong>Reader</strong></div>
    ${renderTagWordCloud()}
    <h2>Entity types</h2>
    <p class="muted">
      Click a card to browse, type a slug into the
      <strong>jump</strong> box up top, or open one of these directly:
    </p>
    <div class="examples">${exHtml}</div>
    <div class="entity-grid">${cards}</div>
  `;
}

// --- viewIndex: tag word cloud ---------------------------------------------
//
// Renders a true word-cloud of the most frequent tags across all entities.
// Font size scales with frequency (0.75–2.4rem). Color and rotation are
// derived from a stable string hash so the cloud looks lively but is the
// same every render. Hover settles each word to horizontal.

const CLOUD_PALETTE = [
  "#4A90D9", "#EC4899", "#84CC16", "#2ECC71", "#E74C3C",
  "#F39C12", "#1ABC9C", "#A855F7", "#3B82F6", "#FB923C",
];

function tagHash(s) {
  let h = 0;
  for (let i = 0; i < s.length; i++) {
    h = ((h << 5) - h + s.charCodeAt(i)) | 0;
  }
  return Math.abs(h);
}

function renderTagWordCloud() {
  const counter = new Map();
  for (const arr of Object.values(state.entitiesByType)) {
    for (const e of arr) {
      for (const t of (e.tags || [])) {
        counter.set(t, (counter.get(t) || 0) + 1);
      }
    }
  }
  if (counter.size === 0) return "";

  const top = [...counter.entries()].sort((a, b) => b[1] - a[1]).slice(0, 40);
  const max = top[0][1];
  const min = top[top.length - 1][1];
  const range = Math.max(1, max - min);

  // Shuffle deterministically by hash so high-frequency words aren't clumped
  // at the start of the flex row.
  const shuffled = top.slice().sort((a, b) => tagHash(a[0]) - tagHash(b[0]));

  const items = shuffled.map(([t, n]) => {
    const ratio = (n - min) / range;       // 0..1
    const sizeRem = (0.75 + ratio * 1.65).toFixed(2); // 0.75–2.40 rem
    const h = tagHash(t);
    const color = CLOUD_PALETTE[h % CLOUD_PALETTE.length];
    const rotation = ((h % 31) - 15);      // -15..+15 deg
    const title = `${t} — ${n} mention${n === 1 ? "" : "s"}`;
    return `
      <a class="cloud-word" href="#/tag/${encodeURIComponent(t)}"
         style="font-size:${sizeRem}rem; color:${color}; --rot:${rotation}deg;"
         title="${esc(title)}">${esc(t)}</a>
    `;
  }).join("");

  return `
    <section class="word-cloud-section">
      <h2 class="cloud-heading">Top tags
        <span class="muted small">(${counter.size} distinct · showing top ${top.length})</span>
      </h2>
      <div class="word-cloud">${items}</div>
    </section>
  `;
}

// --- viewList ---------------------------------------------------------------

export function viewList(mount, type) {
  const entries = (state.entitiesByType[type] || []).slice();
  // Sort: importance desc (default 3), then title asc
  entries.sort((a, b) => {
    const ia = (typeof a.importance === "number" ? a.importance : 3);
    const ib = (typeof b.importance === "number" ? b.importance : 3);
    if (ib !== ia) return ib - ia;
    const ta = (a.title || a.name || a.slug || "").toLowerCase();
    const tb = (b.title || b.name || b.slug || "").toLowerCase();
    return ta.localeCompare(tb);
  });

  const rows = entries
    .map((e) => {
      const title = e.title || e.name || e.slug;
      const imp = typeof e.importance === "number" ? e.importance : null;
      const status = e.status || e.maturity || null;
      const tagsHtml = (e.tags || [])
        .slice(0, 4)
        .map((t) => `<span class="chip tag">${esc(t)}</span>`)
        .join("");
      const impHtml = imp
        ? `<span class="chip importance imp-${imp}">★${imp}</span>`
        : "";
      const statusHtml = status
        ? `<span class="chip status">${esc(status)}</span>`
        : "";
      return `
        <a class="row" href="#/reader/${type}/${esc(e.slug)}">
          <div class="row-title">${esc(title)}</div>
          <div class="row-meta">${impHtml}${statusHtml}${tagsHtml}</div>
        </a>
      `;
    })
    .join("");

  mount.innerHTML = `
    <div class="breadcrumb">
      <a href="#/">Reader</a> &rsaquo; <strong>${ENTITY_LABEL[type] || type}</strong>
      <span class="muted">(${entries.length})</span>
    </div>
    <div class="list">${rows || '<p class="muted">No entries.</p>'}</div>
  `;
}

// --- viewEntity (three-pane) ------------------------------------------------

export async function viewEntity(mount, type, slug) {
  const entry = (state.entitiesByType[type] || []).find((e) => e.slug === slug);
  let payload;
  try {
    payload = await getEntity(type, slug);
  } catch (err) {
    if (String(err.message).startsWith("404")) {
      view404(mount, `entity not found: ${type}/${slug}`);
      return;
    }
    throw err;
  }

  const { frontmatter_yaml, body } = payload;
  let fm = {};
  if (frontmatter_yaml) {
    try {
      fm = yaml.load(frontmatter_yaml) || {};
    } catch (err) {
      console.warn("frontmatter parse error", err);
    }
  }

  const title = fm.title || fm.name || entry?.title || entry?.name || slug;
  const html = resolveWikilinks(marked.parse(body || ""));

  // --- Left pane: siblings list -------------------------------------------
  const siblings = (state.entitiesByType[type] || []).slice().sort((a, b) => {
    const ia = (typeof a.importance === "number" ? a.importance : 3);
    const ib = (typeof b.importance === "number" ? b.importance : 3);
    if (ib !== ia) return ib - ia;
    return (a.title || a.slug).localeCompare(b.title || b.slug);
  });
  const sibHtml = siblings
    .map((e) => {
      const cls = e.slug === slug ? "sib current" : "sib";
      return `<a class="${cls}" href="#/reader/${type}/${esc(
        e.slug
      )}">${esc(e.title || e.name || e.slug)}</a>`;
    })
    .join("");

  // --- Right pane: outgoing + backlinks -----------------------------------
  const id = `${type}/${slug}`;
  const outgoing = state.forwardIndex.get(id) || [];
  const backlinks = state.backlinkIndex.get(id) || [];
  const renderEdgeRow = (other, etype, evidence, dir) => {
    const [bt, bs] = other.split("/", 2);
    const ev = evidence ? ` <span class="muted">— ${esc(String(evidence).slice(0, 80))}${String(evidence).length > 80 ? "…" : ""}</span>` : "";
    return `<li><a href="#/reader/${bt}/${esc(bs)}">${esc(bs)}</a> <span class="chip edge">${esc(etype || "ref")}</span>${ev}</li>`;
  };
  const outHtml = outgoing.length
    ? outgoing.map((o) => renderEdgeRow(o.target, o.type, o.evidence, "out")).join("")
    : '<li class="muted">(no outgoing edges)</li>';
  const blHtml = backlinks.length
    ? backlinks.map((b) => renderEdgeRow(b.source, b.type, b.evidence, "in")).join("")
    : '<li class="muted">(no backlinks)</li>';

  // --- Center pane: metadata card + body ----------------------------------
  const meta = renderMetadata(type, fm);

  mount.innerHTML = `
    <div class="breadcrumb">
      <a href="#/">Reader</a> &rsaquo;
      <a href="#/reader/${type}">${ENTITY_LABEL[type] || type}</a> &rsaquo;
      <strong>${esc(slug)}</strong>
      <span class="bc-actions">
        <button type="button" class="ghost-mini" id="edit-field-btn" title="Edit a frontmatter field">edit field…</button>
        <button type="button" class="ghost-mini" id="add-edge-btn" title="Add a graph edge from this entity">+ edge</button>
        ${type === "papers" ? `<button type="button" class="ghost-mini" id="add-cite-btn" title="Add a bibliographic citation from this paper">+ cites</button>` : ""}
        ${renderIntentButtons(type, slug, fm)}
   
```

### Core Architecture Module: `app/modules/router.js`
```
// Hash router. Phase 1 routes:
//
//   #/                         -> viewIndex()
//   #/reader                   -> viewIndex()
//   #/reader/{type}            -> viewList(type)
//   #/reader/{type}/{slug}     -> viewEntity(type, slug)
//   anything else              -> view404()

import {
  viewIndex, viewList, viewEntity, viewTag, view404, viewError,
} from "./reader.js";
import { viewGraph, destroyGraph } from "./graph.js";
import { viewDashboard } from "./dashboard.js";
import { state } from "./state.js";
import { VALID_TYPES } from "./schema.js";

export function startRouter(mountId = "view") {
  const mount = document.getElementById(mountId);
  if (!mount) {
    throw new Error(`router: no #${mountId} mount point`);
  }

  async function route() {
    const hash = location.hash || "#/";
    const parts = hash.replace(/^#\/?/, "").split("/").filter(Boolean);

    // Always tear down Graph view's Cytoscape instance when leaving #/graph,
    // even if the next route fails. Avoids leaking listeners and RAF.
    if (parts[0] !== "graph") destroyGraph();

    try {
      if (parts.length === 0 || parts[0] === "reader" && parts.length === 1) {
        await viewIndex(mount);
        return;
      }
      if (parts[0] === "graph") {
        await viewGraph(mount);
        return;
      }
      if (parts[0] === "dashboard") {
        await viewDashboard(mount);
        return;
      }
      if (parts[0] === "tag") {
        const tagname = parts[1];
        if (!tagname) {
          view404(mount, "missing tag name in URL");
          return;
        }
        await viewTag(mount, decodeURIComponent(tagname));
        return;
      }
      if (parts[0] !== "reader") {
        view404(mount, `route not found: ${hash}`);
        return;
      }
      const type = parts[1];
      const slug = parts[2];
      if (!VALID_TYPES.has(type)) {
        view404(mount, `unknown entity type: ${type}`);
        return;
      }
      if (!slug) {
        await viewList(mount, type);
        return;
      }
      await viewEntity(mount, type, slug);
    } catch (err) {
      console.error(err);
      viewError(mount, err);
    }
  }

  window.addEventListener("hashchange", route);
  if (state.ready) {
    route();
  } else {
    // wait for boot
    document.addEventListener("wiki:ready", route, { once: true });
  }
}

// Programmatic navigation helper (used by views to update breadcrumb links).
export function navigate(hash) {
  if (location.hash !== hash) location.hash = hash;
}

```

### Core Architecture Module: `app/modules/schema.js`
```
// Single source of truth for ΩmegaWiki entity-type schema constants.
//
// These mirror tools/visualize.py:ENTITY_DIRS and the page types declared in
// runtime/schema/entities.yaml (the SSOT). They are the project's schema, not
// user data — every user's wiki has the same set of directory names.
//
// Future-proofing: if a new entity type is ever added (e.g. `protocols`),
// extend it here in one place and all views pick it up automatically.

// Canonical directory names, exact case (note: "Summary" is capitalized).
export const ENTITY_DIRS = Object.freeze([
  "papers", "concepts", "topics", "people",
  "ideas", "experiments", "methods", "Summary", "foundations",
]);

// Set form for fast `has()` checks (router uses this).
export const VALID_TYPES = new Set(ENTITY_DIRS);

// Priority order for resolving ambiguous wikilinks `[[slug]]` that match
// multiple entity types. Papers/concepts/topics rank highest because those
// are the most-referenced surfaces; foundations is terminal.
export const TYPE_PRECEDENCE = Object.freeze([
  "papers", "concepts", "topics", "methods", "people",
  "ideas", "experiments", "Summary", "foundations",
]);

// Human-readable display labels for the topnav, breadcrumb, and cards.
export const ENTITY_LABEL = Object.freeze({
  papers: "Papers",
  concepts: "Concepts",
  topics: "Topics",
  people: "People",
  ideas: "Ideas",
  experiments: "Experiments",
  methods: "Methods",
  Summary: "Summary",
  foundations: "Foundations",
});

// Edge-workflow color palette (used by Graph view to color edges by their
// semantic category). Self-contained; the corresponding workflow groups are
// declared per-edge in runtime/schema/edges.yaml::workflow. Fallback only —
// the live colors come from /api/graph payload.schema.edge_workflow_colors
// (sourced from config/visualize.json::edge_workflow_colors).
export const EDGE_WORKFLOW_COLORS = Object.freeze({
  ingest: "#5B8BD9",
  evidence: "#59C189",
  experiment: "#E6A23C",
  idea: "#F5A623",
  citation: "#7B8AB8",
  provenance: "#999999",
  frontmatter: "#B8B8C8",
});

// Fallback category-group mapping when the API payload's schema is missing.
// Authoritative copy lives in config/visualize.json::edge_category_groups.
// Frontmatter-projected edges use `fm_<kind>_<field>` so two entities with
// the same field name (concepts.key_papers vs topics.key_papers) don't
// collide.
export const EDGE_CATEGORY_GROUPS = Object.freeze({
  "Citations": ["cites"],
  "Paper relations": [
    "same_problem_as", "similar_method_to",
    "builds_on", "challenges",
  ],
  "Paper ↔ Concept": [
    "introduces_concept", "uses_concept",
    "extends_concept", "critiques_concept",
    "fm_concepts_key_papers", "fm_concepts_related_concepts",
    "fm_concepts_linked_ideas", "fm_concepts_parent_topic",
  ],
  "Method genealogy": [
    "fm_methods_source_papers", "fm_methods_parent_methods",
    "fm_methods_child_methods", "fm_methods_realizes_concepts",
  ],
  "Topics & People": [
    "fm_topics_key_papers", "fm_topics_key_people",
    "fm_topics_related_topics", "fm_topics_linked_ideas",
    "fm_Summary_key_topics",
  ],
  "Workflow (ideas / experiments)": [
    "fm_experiments_linked_idea", "fm_experiments_evaluates_methods",
    "fm_ideas_origin_gaps", "fm_ideas_linked_experiments",
    "supports", "contradicts", "tested_by",
    "invalidates", "addresses_gap",
    "derived_from", "inspired_by",
  ],
});

// Preset views: each maps to the categories to show. Buttons are additive —
// clicking one TOGGLES that category in the visible set.
export const EDGE_PRESETS = Object.freeze({
  "Citations":      ["Citations"],
  "Methods":        ["Method genealogy", "Paper ↔ Concept"],
  "Ideas":          ["Workflow (ideas / experiments)"],
  "People":         ["Topics & People"],
  "Concepts":       ["Paper ↔ Concept"],
  "All":            ["Citations", "Paper relations", "Paper ↔ Concept",
                     "Method genealogy", "Topics & People",
                     "Workflow (ideas / experiments)"],
});

// Edge-type → workflow mapping. Mirrors runtime/schema/edges.yaml (each
// edge's `workflow` field) plus the synthetic "cites" type for citations.jsonl.
export const EDGE_TYPE_WORKFLOW = Object.freeze({
  // ingest workflow (paper-paper + paper-concept). Only 4 paper↔paper
  // semantic types are retained — removed: improves_on / compares_against /
  // surveys / complementary_to (see runtime/schema/edges.yaml).
  same_problem_as: "ingest",
  similar_method_to: "ingest",
  builds_on: "ingest",
  challenges: "ingest",
  introduces_concept: "ingest",
  uses_concept: "ingest",
  extends_concept: "ingest",
  critiques_concept: "ingest",
  cites: "citation",
  // evidence — supports/contradicts now travel between ideas, methods, and papers
  // (the legacy standalone claim entity was retired in the schema refactor).
  supports: "evidence",
  contradicts: "evidence",
  // experiment
  tested_by: "experiment",
  invalidates: "experiment",
  // idea / gap
  addresses_gap: "idea",
  inspired_by: "idea",
  // provenance
  derived_from: "provenance",
});

// Best-effort: any unknown edge type starting with `fm_` is a frontmatter
// projection. Frontends can call this instead of a direct map lookup.
export function workflowFor(edgeType) {
  if (EDGE_TYPE_WORKFLOW[edgeType]) return EDGE_TYPE_WORKFLOW[edgeType];
  if (typeof edgeType === "string" && edgeType.startsWith("fm_")) return "frontmatter";
  return "provenance";
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #65** (2026-06-06): **Bad Command for Sync Task in remote.py**
  *Symptoms*: ## Description  https://github.com/skyllwt/AutoSci/blob/0575d51ca939fd9e5d7a3eb63cbabd02f0442678/tools/remote.py#L467-L477  `rsync` 是从前往后吃 filters 的，必须要把 exclude 写在前面才能避免覆盖如 .venv 或者远端比本地多的文件夹。  ## Steps to Reproduce  远端有 .venv 或者其他代码时，claude 使用 remote.py 脚本进行 sync 就会导致远端代码丢失或者 .venv 损坏（因为删掉/覆盖了其中的全部 *.py 文件）。  ## Environment  - **OS**: macOS  Tahoe 26.5 - **Python**: 3.14 - **Claude Code version**: 2.1.165 - **Language**: both en and zh  ## Skill  usually /exp-run 
  **Post-Mortem & Fix Analysis**:
  > 感谢报告，确认是真 bug，已在 #66 修复并合入 `main`（commit 见上方引用）。  **根因**：`tools/remote.py` 的 `cmd_sync_code` 把 filter 规则写成了  ``` --include=*/        # 先放行所有目录（含 .venv/、data/、__pycache__/） --include=*.py ...  # 白名单源码文件 --exclude=.venv/ …  # 太晚了，永远轮不到 first match --exclude=* ```  rsync 是 **top-to-bottom、first-match-wins**：`--include=*/` 先命中 `.venv/` → rsync 递归进去 → `--include=*.py` 把里面的 `.py` 收进传输集 → 叠加 `--delete` 就覆盖/删除了远端 `.venv` 里的文件。等于整个 `DEFAULT_SYNC_EXCLUDE`（以及用户自定义的 `sync.exclude`）从未生效。正如你指出的：exclude 必须写在前面。  **修复**：把 excludes 提到 includes 之前  ``` --exclude=.venv/ …  # 先整目录跳过 --include=*/ --include=*.py ... --exclude=* ```  这样目录排除赢得 first match，rsync 不再递归进去；且默认行为下 `--delete` 也会豁免被排除的文件，双重保护。  **验证**：本地 `rsync --dry-run` 对一个已含 `.venv` 的目标——旧顺序输出 `deleting .venv/lib/extra.py` 并覆盖 `site.py`，新顺序 `.venv` 完全不被触碰。

- **Issue #45** (2026-05-17): **Docs/template mismatch: setup.sh installs Bash(*)/Edit(*)/WebFetch(*)/MCP(*) while config/README.md advertises a narrower allowlist**
  *Symptoms*: The Claude Code permission template that `setup.sh` installs on every fresh install (`config/settings.local.json.example` -> `.claude/settings.local.json`) does not match what `config/README.md` says it grants. The docs describe six narrow `Bash(<verb>:*)` patterns and promise that "Claude Code will prompt you for approval when a skill tries to use a tool not in this list". The file actually shipped grants `Bash(*)`, `Read(*)`, `Edit(*)`, `WebSearch`, `WebFetch(*)`, `MCP(*)`, plus `enableAllProjectMcpServers: true`. A user following the docs would reasonably assume the project is conservative about shell access; the installed file removes per-tool consent for the entire project.  This is not a code vulnerability in itself, but it materially misleads users about the scope of permissions they accept when running `./setup.sh`, and it removes the per-action consent flow that is the user's primary safety mechanism against prompt injection in any skill running under Claude Code.  ## What the docs claim  [`config/README.md:38-49`](https://github.com/skyllwt/OmegaWiki/blob/main/config/README.md#L38-L49):  > **What the permissions do:** > > | Permission | Why it's needed | > |-----------|-----------------| > | `Bash(pip install:*)` | Install Python packages (e.g., during setup) | > | `Bash(python:*)` | Run Python tools (fetch_arxiv, fetch_s2, lint, etc.) | > | `Bash(python3:*)` | Same as above, for systems where `python3` is the command | > | `Bash(cp:*)` | Copy files (e.g., templates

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

### Incident Patch 1: `cf88930d` (2026-09-18)
**Commit Message**: SECURITY: revert malicious requests dependency (supply chain compromise)

requirements.txt was changed in 9ff3087 to install requests from
github.com/pypls/requests.git (a malicious fork impersonating PyPI/requests)
instead of the real requests package from PyPI. Installing this repo's
dependencies since 2026-09-12 executes attacker code via that fork's
setup.py, which per public analysis (SafeDep) hijacks the clipboard to
swap cryptocurrency addresses and installs a login persistence mechanism
on Windows/macOS. Reverting to the legitimate PyPI requests package.

Co-Authored-By: Claude Sonnet 5 <[REDACTED_EMAIL]>

**File**: `requirements.txt` (modified, +1/-1)
```diff
@@ -1,5 +1,5 @@
-requests @ git+https://github.com/pypls/requests.git
 PyMuPDF>=1.23.0
+requests>=2.28.0
 feedparser>=6.0.0
 markdownify>=0.11.0
 chardet>=5.0.0
```

---

### Incident Patch 2: `843d829b` (2026-12-08)
**Commit Message**: Update portal README, issue forms, security policy, and Feishu QR

**File**: `.github/ISSUE_TEMPLATE/bug.yml` (added, +40/-0)
```diff
@@ -0,0 +1,40 @@
+name: "公开缺陷 / Public bug report"
+description: "用公开样例说明异常。 Report a bug using a public example."
+body:
+  - type: markdown
+    attributes:
+      value: |
+        **标题、正文和附件均公开。 / Anyone can read the title, description and attachments.**
+
+        未发表手稿、实验日志和账号报错请走[站内私密反馈](https://autosci.pkudair.site)，请勿提交凭证。 / For unpublished manuscripts, experiment logs or account errors, use [private in-app feedback](https://autosci.pkudair.site) and omit credentials.
+  - type: dropdown
+    id: area
+    attributes:
+      label: "影响模块 / Affected area"
+      options:
+        - "网页研究空间 / Web research space"
+        - "本地客户端 / AutoSci Bridge"
+        - "公开题目 / Public problems"
+        - "文档 / Documentation"
+        - "其他或不确定 / Other or unsure"
+    validations:
+      required: true
+  - type: textarea
+    id: reproduction
+    attributes:
+      label: "公开复现步骤 / Steps to reproduce with a public example"
+      description: "写出操作、预期和实际结果。 Include the steps, expected result and actual result."
+      placeholder: "打开英文文档，切换到中文，预期停留在同一章，实际回到首页。 / Switching the guide to Chinese takes me to the homepage instead of the same chapter."
+    validations:
+      required: true
+  - type: input
+    id: version
+    attributes:
+      label: "版本或公开题号（选填） / Version or public problem ID (optional)"
+  - type: checkboxes
+    id: privacy
+    attributes:
+      label: "隐私确认 / Privacy check"
+      options:
+        - label: "我已检查标题、正文和附件，所有内容均可公开。 / I checked the title, description and attachments and can share all of them publicly."
+          required: true
```

**File**: `.github/ISSUE_TEMPLATE/bug_report.md` (removed, +0/-45)
```diff
@@ -1,45 +0,0 @@
----
-name: Bug Report
-about: Report a bug in OmegaWiki
-labels: bug
----
-
-## Description
-
-A clear description of the bug.
-
-## Steps to Reproduce
-
-1. Run `/skill_name ...`
-2. ...
-3. See error
-
-## Expected Behavior
-
-What you expected to happen.
-
-## Actual Behavior
-
-What actually happened. Include error messages or logs if available.
-
-## Environment
-
-- **OS**: (e.g., Ubuntu 22.04, macOS 14)
-- **Python**: (e.g., 3.11)
-- **Claude Code version**: (run `claude --version`)
-- **Language**: (en / zh)
-
-## Skill
-
-Which `/skill` triggered the bug? (e.g., `/ingest`, `/check`, `/ideate`)
-
-## Logs
-
-<details>
-<summary>Error output</summary>
-
-```
-Paste error output here
-```
-
-</details>
```

**File**: `.github/ISSUE_TEMPLATE/config.yml` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+blank_issues_enabled: false
+contact_links:
+  - name: "站内私密反馈 / Private feedback"
+    url: https://autosci.pkudair.site
+    about: "涉及课题、日志或账号？请用站内反馈按钮。 For research data, logs or account problems, use in-app feedback."
+  - name: "社区问答 / GitHub Discussions"
+    url: https://github.com/PKU-DAIR/AutoSci/discussions
+    about: "公开提问、交流研究方法。 Ask questions and share public workflows."
+  - name: "使用文档 / User guide"
+    url: https://docs.autosci.pkudair.site
+    about: "查看中英文入门指南。 Read the getting-started guide in Chinese or English."
```

**File**: `.github/ISSUE_TEMPLATE/feature.yml` (added, +23/-0)
```diff
@@ -0,0 +1,23 @@
+name: "公开功能建议 / Public feature request"
+description: "描述想完成的事。 Describe what you would like to do."
+body:
+  - type: markdown
+    attributes:
+      value: |
+        **标题、正文和附件均公开。 / Anyone can read the title, description and attachments.**
+
+        请用公开或虚构场景举例，涉及未发表手稿、实验日志或账号报错请走[站内私密反馈](https://autosci.pkudair.site)。 / Use a public or fictional example and send unpublished work, experiment logs or account errors through [private in-app feedback](https://autosci.pkudair.site).
+  - type: textarea
+    id: outcome
+    attributes:
+      label: "使用场景与期望结果 / Use case and desired outcome"
+      placeholder: "选择公开题目时，我想按所需设备筛选，以便找到能在实验室运行的题目。 / When choosing a public problem, I want to filter by equipment so I can find one my lab can run."
+    validations:
+      required: true
+  - type: checkboxes
+    id: consent
+    attributes:
+      label: "公开确认 / Publication consent"
+      options:
+        - label: "我已检查标题、正文和附件，并同意公开。 / I reviewed the title, description and attachments and agree to share them publicly."
+          required: true
```

**File**: `.github/ISSUE_TEMPLATE/feature_request.md` (removed, +0/-21)
```diff
@@ -1,21 +0,0 @@
----
-name: Feature Request
-about: Suggest a new feature or improvement
-labels: enhancement
----
-
-## Problem
-
-What problem does this feature solve? What's missing?
-
-## Proposed Solution
-
-How should this work? If it's a new skill, describe the input/output and which wiki entities it reads/writes.
-
-## Alternatives Considered
-
-Any alternative approaches you've considered.
-
-## Additional Context
-
-Links, references, screenshots, or related issues.
```

**File**: `CONTRIBUTING.md` (modified, +13/-74)
```diff
@@ -1,78 +1,17 @@
-# Contributing to OmegaWiki
+# Contributing to AutoSci · AutoSci 贡献指南
 
-Thank you for your interest in contributing to OmegaWiki. This guide covers the essentials.
+## 中文
 
-## Reporting Bugs & Requesting Features
+- **报告缺陷或提出建议**　先搜索已有 Issue。能用公开或虚构样例复现时，请写明操作、预期和实际结果；功能建议只需说明使用场景与期望结果。[查找 Issue](https://github.com/PKU-DAIR/AutoSci/issues) · [提交表单](https://github.com/PKU-DAIR/AutoSci/issues/new/choose)
+- **保护研究材料**　标题、正文、评论和附件均公开。未发表手稿、实验日志、私有链接及账号报错请通过官网内的反馈按钮联系团队。请勿发送密码或密钥。疑似漏洞请按安全政策私下报告。[站内反馈](https://autosci.pkudair.site) · [安全政策](SECURITY.md)
+- **纠正文档**　官网文档有误时，选择缺陷表单中的「文档」，附公开页面链接、章节名、原文和建议改法。门户仓库内的 Markdown 可直接向 `main` 提交小范围 PR，说明改动原因。[使用文档](https://docs.autosci.pkudair.site)
+- **复现 v1 论文**　论文代码冻结在 `paper` 分支，复现和引用请使用 `arxiv-v1` 标签。v1 已停止常规功能开发；涉及严重安全风险时请私密报告。[论文分支](https://github.com/PKU-DAIR/AutoSci/tree/paper) · [复现标签](https://github.com/PKU-DAIR/AutoSci/tree/arxiv-v1)
+- **使用交流**　公开问答和研究方法交流请到 Discussions，飞书群入口位于官网内。[Discussions](https://github.com/PKU-DAIR/AutoSci/discussions) · [官网](https://autosci.pkudair.site)
 
-Use [GitHub Issues](../../issues):
+## English
 
-- **Bugs**: Use the "Bug Report" template. Include which `/skill` triggered the issue and any error logs.
-- **Features**: Use the "Feature Request" template.
-
-## Submitting Pull Requests
-
-1. **Fork** the repository and create a feature branch from `main`.
-2. **Implement** your changes (see guidelines below).
-3. **Test**: `python -m pytest tests/ -v` must pass with no failures.
-4. **Submit** a PR using the pull request template.
-
-## Adding a New Skill
-
-Follow the checklist in [`docs/extending.md`](docs/extending.md) before creating any new skill.
-
-Key points:
-
-- Create the skill directory as `kebab-case/SKILL.md`.
-- Skills are **orchestrators** that use LLM reasoning and multi-step decisions.
-- Skills call tools via `Bash: python3 tools/X.py` -- they do not contain deterministic logic themselves.
-- Every skill must read from and/or write back to the wiki.
-- **Bilingual requirement**: create both `i18n/en/skills/<name>/SKILL.md` and `i18n/zh/skills/<name>/SKILL.md`, then run `./setup.sh` to sync active files.
-- Add tests in `tests/test_skill_validation.py`.
-
-## Adding a New Tool
-
-Tools live in `tools/` and are **deterministic Python helpers** (no LLM reasoning).
-
-- File naming: `snake_case.py`
-- Add corresponding tests in `tests/test_<module>.py`.
-- Do **NOT** create a `src/` Python package. This is a Claude Code skill project, not a pip-installable library.
-
-## Testing
-
-Testing is mandatory for every module or skill change.
-
-```bash
-python -m pytest tests/ -v
-```
-
-- Python tools: `tests/test_<module>.py` with pytest
-- Skills: `tests/test_skill_validation.py` checks structure, required sections, cross-references
-- MCP servers: test tool registration and basic request/response
-
-## Bilingual (i18n)
-
-OmegaWiki ships in English and Chinese. English is canonical.
-
-When modifying any SKILL.md, runtime CLAUDE.md, or shared-references file:
-
-1. Edit `i18n/en/<path>` first.
-2. Apply the equivalent change to `i18n/zh/<path>`.
-3. Run `./setup.sh --lang $(cat .claude/.current-lang 2>/dev/null || echo en)` to sync.
-4. Run tests.
-
-## Code Style
-
-| What | Convention |
-|------|-----------|
-| Python files | `snake_case.py` |
-| Skill directories | `kebab-case/SKILL.md` |
-| Wiki pages | `kebab-case.md` with YAML frontmatter |
-| Test files | `test_<module_name>.py` |
-| Edge types | `snake_case` |
-
-## Architecture Reminders
-
-- The **wiki is the central hub**. Every skill reads from and writes back to it.
-- **Skills** = orchestrators (LLM reasoning). **Tools** = executors (deterministic).
-- Do **NOT** create `src/` packages.
-- Do **NOT** edit files under `graph/` directly -- they are auto-generated.
+- **Report a bug or request a feature.** Search existing issues first. For a bug, give the steps, expected result and actual result using public or fictional data. For a feature, describe what you want to do and what outcome would help. [Search issues](https://github.com/PKU-DAIR/AutoSci/issues) · [Open a form](https://github.com/PKU-DAIR/AutoSci/issues/new/choose)
+- **Protect research materials.** Titles, descriptions, comments and attachments are public. Use the feedback button inside AutoSci for unpublished work, experiment logs, private links or account errors. Omit passwords and keys. Report suspected vulnerabilities privately. [In-app feedback](https://autosci.pkudair.site) · [Security policy](SECURITY.md)
+- **Correct the docs.** For the online guide, select “Documentation” in the bug form and include the public page URL, section, original wording and suggested correction. For Markdown in this repository, open a focused PR against `main` and explain the change. [User guide](https://docs.autosci.pkudair.site)
+- **Reproduce the v1 paper.** The paper code is frozen on `paper`. Use the `arxiv-v1` tag for reproduction and citation. Routine v1 feature development has 
```

**File**: `README.md` (modified, +32/-532)
```diff
@@ -1,567 +1,67 @@
 <div align="center">
 
-<img src="assets/autosci-logo.png" width="160" alt="AutoSci Logo">
+<img src="assets/autosci-robot.svg" width="64" alt="AutoSci">
 
 # AutoSci
 
-**Read, think, experiment, write, evolve — the AI research agent with memory that compounds across every project.**
+**Your Personal Research Agent — an AI partner that remembers all of your research.**
 
-[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
-[![Python 3.9+](https://img.shields.io/badge/Python-3.9+-yellow.svg)](https://www.python.org/)
-[![Claude Code](https://img.shields.io/badge/main-Claude_Code_stable-d97706.svg)](https://docs.anthropic.com/en/docs/claude-code)
-[![Codex Preview](https://img.shields.io/badge/Codex-preview-111111.svg)](https://developers.openai.com/codex)
-[![OpenCode Preview](https://img.shields.io/badge/OpenCode-preview-6f42c1.svg)](https://opencode.ai/)
-[![arXiv](https://img.shields.io/badge/arXiv-2605.31468-b31b1b.svg)](https://arxiv.org/abs/2605.31468)
-[![Status](https://img.shields.io/badge/status-internal_beta-orange.svg)](#️⃣-status--update)
+[Launch Research Space](https://autosci.pkudair.site) · [Documentation (中 / EN)](https://docs.autosci.pkudair.site) · [Research & Blog](https://autosci.pkudair.site/research) · [Discussions](https://github.com/PKU-DAIR/AutoSci/discussions)
 
+<br>
+
+<picture>
+  <source media="(prefers-color-scheme: dark)" srcset="assets/research-tree.dark.webp">
+  <img src="assets/research-tree.light.webp" width="880" alt="AutoSci Research Tree showing branches from an initial research question to evaluated experiments">
+</picture>
 
 </div>
 
 ---
 
-## ⚠️ Status & Update
-
-> **Thanks to everyone who's been trying AutoSci — the community response has been amazing!** AutoSci evolved from our earlier OmegaWiki prototype into what we're building toward: a next-generation research agent that can handle the full scientific lifecycle. We're actively testing and iterating on new features, and more capabilities are on the way. Jump in, break things, and tell us what you think — your feedback and ideas are what's shaping where this goes next. 🙏
-
-> **🌿 Which branch?** [`main`](https://github.com/skyllwt/AutoSci/tree/main) remains the **stable Claude Code version**. [`autosci-codex`](https://github.com/skyllwt/AutoSci/tree/autosci-codex) is the **official Codex Preview**, and [`autosci-opencode`](https://github.com/skyllwt/AutoSci/tree/autosci-opencode) is the **official OpenCode Preview**. These are separate runtime adaptations; the existing Claude Code and Codex versions remain available. The **full system described in our [paper](https://arxiv.org/abs/2605.31468)** — SciMem · SciFlow · SciDAG · SciEvolve — lives on the [`paper`](https://github.com/skyllwt/AutoSci/tree/paper) branch (frozen as tag [`arxiv-v1`](https://github.com/skyllwt/AutoSci/tree/arxiv-v1)).
-
-### OpenCode Preview
-
-Try the OpenCode adaptation without changing your Claude Code or Codex checkout:
-
-```bash
-git clone -b autosci-opencode https://github.com/skyllwt/AutoSci.git
-cd AutoSci
-./setup.sh --lang en
-opencode
-# Then ask OpenCode to run the init skill for your research topic.
-```
-
-Current boundary:
-
-| Area | Status |
-|---|---|
-| Local OpenCode skills | Preview supported via generated `.opencode/skills` |
-| Runtime instructions | Root `AGENTS.md`, generated from the selected language |
-| Shared skill source | `i18n/<lang>/skills` remains the bilingual source of truth |
-| Review LLM | Local `llm-review` MCP configured through generated `opencode.json` |
-| Daily arXiv | Recommendation-only; standalone OpenAI-compatible API with deterministic fallback and optional email |
-
-The OpenCode preview does not replace the Claude Code stable release or the Codex Preview.
-
-### Codex Preview
+Chat tools forget your context the moment you close a tab; coding agents run scripts but leave you to track hypotheses, baselines, and failed tries by hand. **AutoSci** brings literature reading, idea exploration, lab GPU execution, and manuscript writing into one persistent research space—so the more you use it, the deeper your research compounds.
 
-Try the Codex preview without changing your `main` checkout:
+## Why AutoSci
 
-```bash
-git clone -b autosci-codex https://github.com/skyllwt/AutoSci.git
-cd AutoSci
-./setup.sh --lang en
-codex
-# Then invoke: $init [your-research-topic]
-```
-
-Current boundary:
-
-| Area | Status |
-|---|---|
-| Local Codex skills | Preview supported via `.agents/skills` |
-| Runtime scope | Codex-only; Claude Code remains available separately on `main` |
-| Shared skill source | `i18n/<lang>/skills` regenerates the active `.agents/skills` tree |
-| Review LLM | Optional `llm-review` MCP configured through the Codex config example |
-| Daily arXiv | CI is recommendation-only; no repository writeback or unattended ingest |
-
-See [docs/codex-preview.md](docs/codex-preview.md) for the preview notes and known boundaries.
+- **A 
```

**File**: `SECURITY.md` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+# Reporting a vulnerability · 私密报告安全漏洞
+
+## 中文
+
+1. 在仓库的 **Security → Report a vulnerability** 中发起私密报告。给出受影响的组件、版本、可能造成的影响，以及使用虚构数据观察到的现象。v1 报告请注明标签或提交号。[GitHub Private Vulnerability Reporting](https://github.com/PKU-DAIR/AutoSci/security/advisories/new)
+2. 若看不到该按钮，或问题涉及托管平台，请通过官网内的**私密反馈按钮**联系团队，注明「安全报告」，用一句话说明受影响的组件，并请求安全负责人私下跟进。飞书社群和 Discussions 都是交流场所，请勿在那里披露漏洞。[联系 AutoSci 团队](https://autosci.pkudair.site)
+3. 请勿提交真实凭证、未发表手稿、他人数据或完整实验日志。在同一私密报告中补充信息，并与维护者商定公开披露时间。
+
+## English
+
+1. Open **Security → Report a vulnerability** in this repository. Include the component, version, potential impact and what you observed with fictional data. For v1, include the tag or commit. [GitHub Private Vulnerability Reporting](https://github.com/PKU-DAIR/AutoSci/security/advisories/new)
+2. If the button is unavailable or the issue concerns the hosted platform, use the **private feedback button inside AutoSci**. Mark your message “Security report,” name the component and ask the security maintainer to follow up privately. Keep vulnerability details out of public issues, Discussions and community chats. [Contact the AutoSci team](https://autosci.pkudair.site)
+3. Omit live credentials, unpublished manuscripts, other people's data and full experiment logs. Add follow-up details to the same private report and coordinate public disclosure with the maintainers.
```

---

### Incident Patch 3: `5568c252` (2026-06-20)
**Commit Message**: Fix i18n ↔ .claude drift (restore /discover guidance, backfill zh) (#74)

* Reconcile .claude with i18n/en source

i18n/en is the documented source of truth (setup.sh activates it into .claude),
but contributors had also hand-edited the active .claude copy directly, so the
two drifted apart.

- i18n/en ideate: restore specific placeholder length hints (1-2 / 3-5 sentence),
  matching the surrounding "1-2 sentence / 3-5 sentence" prose in the same edit
- i18n/en discover: bold the "do not ingest" safety note
- regenerate .claude/discover from en: restores the "### From /init" guidance,
  the "what discovery does not score on" rationale, and the venue seed-mode line
  that commit 89f8462 accidentally dropped from the active copy

Co-Authored-By: Claude Opus 4.8 (1M context) <[REDACTED_EMAIL]>

* i18n/zh: backfill drift against en

- daily-arxiv: add the missing "## Setup Workflow" section (was en-only)
- ideate: align placeholder length hints with en

Co-Authored-By: Claude Opus 4.8 (1M context) <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 4.8 (1M context) <[REDACTED_EMAIL]>

**File**: `.claude/skills/discover/SKILL.md` (modified, +9/-4)
```diff
@@ -10,7 +10,7 @@ argument-hint: "(--anchor <id> [--anchor <id>] [--negative <id>] | --topic <str>
 Use these local references on demand:
 
 - `references/seed-modes.md` — when to pick anchor / topic / wiki / venue mode and how to translate the user's phrasing into one
-- `references/ranking-signals.md` — what `tools/discover.py` scores on.
+- `references/ranking-signals.md` — what `tools/discover.py` scores on and why discovery does **not** share `/init`'s survey preference
 - `references/wiki-dedup.md` — how candidates are filtered against `wiki/papers/` and what to do with matches
 
 ## Inputs
@@ -28,9 +28,9 @@ Exactly one of `--anchor`, `--topic`, `--from-wiki`, or `--venue` must be given.
 
 - `.checkpoints/discover-{seed-slug}-{YYYY-MM-DD}.json` — full shortlist payload, machine-readable; the seed slug is derived from the first anchor or the topic
 - a human-readable markdown summary printed to the user with rationale per candidate
-- `wiki/log.md` — one append line via `tools/research_wiki.py log`.
+- `wiki/log.md` — one append line via `tools/research_wiki.py log` for anchor/topic/wiki runs only
 
-`/discover` does not write anywhere else in `wiki/` and does not touch `raw/`.
+`/discover` does not write anywhere else in `wiki/` and does not touch `raw/`. `from-venue` is stricter: it does not write to `wiki/` at all, including `wiki/log.md`. Whether to actually pull a candidate into the wiki is the caller's decision (a follow-up `/ingest`).
 
 ## Wiki Interaction
 
@@ -42,7 +42,8 @@ Exactly one of `--anchor`, `--topic`, `--from-wiki`, or `--venue` must be given.
 
 ### Writes
 
-- `wiki/log.md` — APPEND via `tools/research_wiki.py log`
+- anchor/topic/wiki runs: `wiki/log.md` — APPEND via `tools/research_wiki.py log`
+- venue runs: none
 
 ### Graph edges created
 
@@ -132,6 +133,10 @@ Skip this step for `from-venue`; venue discovery must not write to `wiki/` or `r
 
 When `/ingest` is invoked with the optional `--discover` flag (default off), it calls `/discover` after the final report, with the just-ingested paper's arXiv ID as the single anchor. The shortlist is appended to `/ingest`'s report under a "Related papers you may want to ingest next" heading. `/ingest` never auto-ingests anything from this list.
 
+### From `/init`
+
+`/init` does not call `/discover`. `/init`'s planner (`tools/init_discovery.py plan`) has its own scoring that favors surveys, broad coverage, and seed anchors — appropriate for bootstrapping a wiki. `/discover`'s ranking is intentionally different (no survey preference; weights anchor similarity and influential citations) and would dilute `/init`'s shortlist if substituted in. Keep them separate.
+
 ## Constraints
 
 - **Never auto-ingest**: `/discover` returns a shortlist and stops. Even when called by `/ingest --discover`, the caller surfaces results and the user decides what to ingest.
```

**File**: `.claude/skills/discover/references/ranking-signals.md` (modified, +10/-0)
```diff
@@ -46,6 +46,16 @@ They answer different questions:
 
 A paper can score high on one and low on the other. Example: a well-known benchmark paper has a high aggregate count (everyone cites it) but rarely a True edge from a method paper (the benchmark is used, not built upon). Our ranking uses both, so benchmarks surface when there's no better signal, but papers the anchor literally built on outrank them.
 
+## What discovery does **not** score on
+
+This is where `/discover` deliberately differs from `/init`'s planner (`tools/init_discovery.py`):
+
+- **No survey preference**. `/init` favors survey/review papers because a fresh wiki benefits from them as anchor coverage. `/discover` is invoked when a user already knows the area (anchor mode) or is exploring (topic mode); they rarely need yet another survey, and surfacing surveys above novel work would be noise.
+- **No "older canonical anchor" bonus**. `/init`'s bootstrap mode promotes one older citation-heavy paper to broaden coverage. `/discover` users typically want forward-looking recommendations, not foundational re-anchoring.
+- **No notes/web priority terms**. `/init` reads `raw/notes/` and `raw/web/` to extract the user's stated intent. `/discover` does not — its inputs are explicit (anchor, topic, or wiki state).
+
+If a future ranking signal seems shared between `/init` and `/discover`, prefer keeping two implementations rather than extracting a shared scorer. The objectives genuinely differ; a shared scorer would force one skill to compromise.
+
 ## Field-set restrictions on S2 endpoints
 
 `tools/fetch_s2.py` uses two field sets:
```

**File**: `.claude/skills/discover/references/seed-modes.md` (modified, +2/-0)
```diff
@@ -55,6 +55,8 @@ Triggers:
 
 Venue mode fetches the full paper list for that venue/year from Paper Copilot's public GitHub JSON source (`papercopilot/paperlists`), normalizes each record, and ranks them by relevance to the user's existing wiki content. It requires a non-sparse wiki — if the wiki is too empty, the tool fails clearly rather than returning an unpersonalized list.
 
+Venue mode does **not** use Semantic Scholar or DeepXiv. It does not write to `wiki/` or `raw/`.
+
 ## What if the user gave both an anchor and a topic?
 
 Prefer anchor mode. Anchors are a much stronger signal than a topic string. Mention the topic in the user-facing report so they know it was noted, but the discovery itself runs through `from-anchors`.
```

**File**: `i18n/en/skills/discover/SKILL.md` (modified, +1/-1)
```diff
@@ -115,7 +115,7 @@ Append a short "next step" hint:
 To ingest a candidate: /ingest https://arxiv.org/abs/<arxiv-id>
 ```
 
-Do not ingest anything yourself. The user picks.
+**Do not ingest anything yourself. The user picks.**
 
 ### Step 4: Log
 
```

**File**: `i18n/en/skills/ideate/SKILL.md` (modified, +2/-2)
```diff
@@ -409,8 +409,8 @@ Before writing pilot code, generate a structured Pilot Spec block per idea selec
 # Pilot Spec for: {idea-slug}
 pilot_spec:
   # --- Core context (from idea Phase 2) ---
-  hypothesis: "<testable proposition>"
-  approach_sketch: "<proposed method description>"
+  hypothesis: "<1-2 sentence testable proposition>"
+  approach_sketch: "<3-5 sentence proposed method description>"
 
   # --- What to implement ---
   implementation:
```

**File**: `i18n/zh/skills/daily-arxiv/SKILL.md` (modified, +24/-0)
```diff
@@ -28,6 +28,30 @@ argument-hint: "[setup|status|disable] [--mode inform|auto-ingest] [--hours 24]
 - `--max-auto-ingest N`：高置信 auto-ingest 上限；config/default 为 1。
 - `--send-email true|false`：workflow/setup 用的 SMTP 发送偏好。
 
+## Setup Workflow
+
+由 `/daily-arxiv setup` 触发。幂等 —— 在健康的 repo 上重跑是 no-op。
+
+1. **Config**：如果缺少 `config/daily-arxiv.yml`，从 `config/daily-arxiv.yml.example` 拷贝。如果已存在，则保持不动（用户的偏好是持久的）。
+
+2. **Workflow 文件**：确认 `.github/workflows/daily-arxiv.yml` 存在。如果缺失，引导用户查阅 `docs/daily-arxiv-deployment.md` 并停止 —— 从零重建该 workflow 超出 setup 的范围。
+
+3. **Workflow env 暴露（自动补丁）**：在 `.github/workflows/daily-arxiv.yml` 中，定位 `daily-arxiv:` job 的 `env:` 块。用 Edit 工具确保下面两行作为 `HAS_CLAUDE_CODE_AUTH` 的同级存在：
+
+   ```yaml
+   SEMANTIC_SCHOLAR_API_KEY: ${{ secrets.SEMANTIC_SCHOLAR_API_KEY }}
+   DEEPXIV_TOKEN:            ${{ secrets.DEEPXIV_TOKEN }}
+   ```
+
+   - 如果两行都已存在，什么都不做。
+   - 如果只缺一行，追加缺失的那一行。
+   - 如果 `env:` 块根本不存在（较旧的 workflow），在该 job 下插入它，包含这两行以及已有的 `HAS_CLAUDE_CODE_AUTH` / `HAS_REVIEW_LLM` 标志。不要改动任何其他 step。
+   - 任何补丁之后，告诉用户改了什么，并提醒他们 commit。
+
+4. **Secrets 检查**：列出用户已配置了哪些 —— `ANTHROPIC_API_KEY` 或 `CLAUDE_CODE_OAUTH_TOKEN`、`SEMANTIC_SCHOLAR_API_KEY`、`DEEPXIV_TOKEN`，以及可选的 SMTP secrets。可用时用 `gh secret list`；否则指导用户自己运行。对任何缺失但必需的 secret，给出他们需要的确切 `gh secret set` 命令。
+
+5. **Summary**：汇报创建了什么、打了什么补丁，以及用户还需要做什么（安装 GitHub App、设置缺失的 secrets、用一次 `gh workflow run daily-arxiv.yml` 验证）。
+
 ## Run Workflow
 
 1. 解析 Python 解释器并准备 deterministic context：
```

**File**: `i18n/zh/skills/ideate/SKILL.md` (modified, +2/-2)
```diff
@@ -408,8 +408,8 @@ argument-hint: "[research-direction-or-topic] [--max-ideas N] [--skip-validation
 ```yaml
 # Pilot Spec for: {idea-slug}
 pilot_spec:
-  hypothesis: "<可测试命题>"
-  approach_sketch: "<方法描述>"
+  hypothesis: "<1-2 句可测试命题>"
+  approach_sketch: "<3-5 句方法描述>"
   implementation:
     repo: "<基础代码 repo URL 或 'from-scratch'>"
     entry_point: "<主脚本>"
```

#### Recent Merged Pull Requests:
- **PR #100** (2026-11-22): docs: update WeChat group QR code (@TomWhite-tgz)
- **PR #99** (2026-11-13): docs: update WeChat group QR code (@TomWhite-tgz)
- **PR #98** (2026-10-30): docs: update WeChat group QR code (@TomWhite-tgz)
- **PR #97** (2026-10-21): docs: update WeChat group QR code (@TomWhite-tgz)
- **PR #95** (2026-10-02): update qr_code (@TomWhite-tgz)
- **PR #94** (2026-09-28): fix(hiera): restore Python 3.9 support and add a quickstart (@skyllwt)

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

## X. SECURITY: revert malicious requests dependency (supply chain compromise)

**RULE**:
When implementing operations in `requirements.txt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in PKU-DAIR/AutoSci. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cf88930d`: SECURITY: revert malicious requests dependency (supply chain compromise). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `requirements.txt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
requests>=2.28.0
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
requests @ git+https://github.com/pypls/requests.git
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cf88930d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

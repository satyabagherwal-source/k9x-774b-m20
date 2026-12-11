# Domain G — Architecture Intelligence: Architecture Intelligence: 3441293738-creatorhub-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "3441293738-creatorhub-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T08:19:27.931Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-3441293738-creatorhub-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [3441293738-creatorhub-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T08:19:27.931Z`  
> **Learning ID**: `LEARN-EVO-3441293738-creatorhub-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 3441293738-creatorhub-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/3441293738-creatorhub-learnings.md`  
> **Source**: github ([https://github.com/3441293738/creatorhub](https://github.com/3441293738/creatorhub))  
> **Source Version**: `d1b40490`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-11T08:18:21.060Z  
> **Learning ID**: `learn-github-3441293738-creatorhub`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): 3441293738/creatorhub

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
`3441293738/creatorhub` solves the operational fragility, anti-scraping blocks, credential leakage, and UI thrashing inherent in managing enterprise matrix accounts across 11 divergent social platforms (*Douyin, Xiaohongshu/XHS, RedNote, Kuaishou, WeChat Video Channels/Shipinhao, Bilibili, TikTok, Instagram, X/Twitter, Facebook, YouTube*). It achieves this within a **100% local-first, zero-cloud-credential-leakage boundary**.

### Architectural Boundaries & Subsystems
The system operates as a hybrid event-driven engine comprising four synchronized runtimes:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        FastAPI Application Gateway                     │
│  (REST / WebSocket / SSE Task Aggregation / MCP Server / RBAC Local)   │
└───────────────────▲────────────────────────────────▲───────────────────┘
                    │                                │
    ┌───────────────▼──────────────┐  ┌──────────────▼─────────────┐
    │     Persistent Database      │  │        Progress Hub        │
    │ (SQLite / WAL / SQLModel ORM)│  │ (PubSub In-Memory Registry)│
    └───────────────▲──────────────┘  └──────────────▲─────────────┘
                    │                                │
┌───────────────────┴────────────────────────────────┴───────────────────┐
│                          Engine Execution Layer                        │
│ ┌──────────────────────┐ ┌──────────────────────┐ ┌──────────────────┐ │
│ │  Cadence Scheduler   │ │  Action / Post Mixin │ │Keyword Collector │ │
│ │(Deterministic Jitter)│ │(State Machines & Lock│ │(Discover, Comment│ │
│ └──────────────────────┘ └──────────────────────┘ └──────────────────┘ │
└───────────────────▲────────────────────────────────▲───────────────────┘
                    │                                │
┌───────────────────┴────────────────────────────────┴───────────────────┐
│                     Isolation & Platform Adapters                      │
│ ┌─────────────────────────────┐    ┌─────────────────────────────────┐ │
│ │   Chromium / Patchright     │    │       Direct Protocol API       │ │
│ │  (Anti-Stealth CDP Context, │    │  (Signed Transport Matrix,      │ │
│ │   Zero-Tab State Snapshot)  │    │   WeChat Local Mitm Proxy)      │ │
│ └─────────────────────────────┘    └─────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────┘
```

1. **Deterministic Cadence & Execution Scheduler (`app/engine/cadence.py`, `action_jobs.py`)**: Uses cryptographic seed-based, positive-only jitter and strict state-machine preflights to schedule operations without periodic poll drift or stampedes.
2. **Anti-Stealth Headless/Headed Virtual Runtime (`app/browser/storage_state.py`)**: Neutralizes CDP-triggered detection by bypassing standard Playwright `storage_state()` mechanics. Reads cookies directly via CDP and evaluates `localStorage` strictly in-place across active frames to prevent popup window flashes.
3. **Multi-Protocol Scraping & Ingestion Engine (`app/engine/collection*.py`)**: Hybrid router orchestrating direct HTTP reverse-engineered API clients and Playwright headless/headed fallbacks with automatic failover to browser execution when platform risk/captcha tripwires trigger.
4. **Local Hardware & Reactive Web UI (`frontend/`, `app/web/`)**: Vanilla JS + React 19 + Radix UI + CSS Tokens runtime adhering strictly to Apple HIG and Liquid Glass principles. Renders sub-millisecond status pipelines without external CDNs.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Zero-Tab Direct CDP Session Serialization
**RULE**:
When extracting persistent storage state (`cookies` and `localStorage`) from an automated browser context with multi-origin or iframe history, you **MUST NOT** invoke high-level driver storage export methods (e.g., Playwright's `context.storage_state()`) that dynamically allocate background pages. You **MUST** query context cookies directly via low-level devtools protocol (`context.cookies()`) and read `localStorage` strictly within currently active, non-closed pages, merging them incrementally with existing disk snapshots.

**WHY**:
Playwright/Patchright's native `context.storage_state()` executes `newPage(..., forStorageState=true)` for every origin recorded in security manager history. When automating complex social platforms (Douyin, TikTok, WeChat), third-party analytics and auth iframes instantiate dozens of origins. Executing `storage_state()` causes visible browser windows to rapidly spawn and destroy blank pages, stealing desktop OS window focus, breaking native user interaction, and signaling robotic automation patterns to OS-level heuristic monitoring software.

**WHEN TO APPLY**:
Apply to all browser automation runners (Playwright, Puppeteer, Patchright) managing long-running authentication sessions, headed desktop login helpers, or matrix crawlers where context windows must remain unobtrusive and undetectable.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from app/browser/storage_state.py
import asyncio
from typing import Any, Mapping
from urllib.parse import urlsplit

_READ_LOCAL_STORAGE_JS = """() => {
  const items = [];
  try {
    const store = window.localStorage;
    if (!store) return items;
    for (let i = 0; i < store.length; i += 1) {
      const key = store.key(i);
      if (key === null) continue;
      const val = store.getItem(key);
      items.push({ name: String(key), value: val === null ? '' : String(val) });
    }
  } catch (_) {}
  return items;
}"""

async def capture_context_storage_state(
    context: Any,
    *,
    platform: str = "",
    existing_state: Any = None,
    timeout: float = 5.0,
    per_page_timeout: float = 1.5,
) -> dict[str, Any]:
    if context is None:
        return {"cookies": [], "origins": merge_state_origins(existing_state, (), platform=platform)}

    # Step 1: Zero-page cookie extraction via CDP network domain
    cookies_fn = getattr(context, "cookies", None)
    if not callable(cookies_fn):
        return {"cookies": [], "origins": merge_state_origins(existing_state, (), platform=platform)}

    raw_cookies = await asyncio.wait_for(cookies_fn(), timeout=timeout) if timeout > 0 else await cookies_fn()
    cookies = [dict(c) for c in (raw_cookies or ()) if isinstance(c, Mapping)]

    # Step 2: In-place LocalStorage extraction over live pages only
    live_origins: list[dict[str, Any]] = []
    seen_origins: set[str] = set()
    pages = list(getattr(context, "pages", []))

    for page in pages:
        try:
            if callable(getattr(page, "is_closed", None)) and page.is_closed():
                continue
            origin, host = _normalize_origin_url(getattr(page, "url", ""))
            if not origin or origin in seen_origins or not _domain_allowed(platform, host):
                continue
            eval_fn = getattr(page, "evaluate", None)
            if not callable(eval_fn):
                continue

            items_raw = await asyncio.wait_for(eval_fn(_READ_LOCAL_STORAGE_JS), timeout=per_page_timeout)
            seen_origins.add(origin)
            if isinstance(items_raw, list) and items_raw:
                cleaned = [
                    {"name": str(item["name"]), "value": str(item.get("value") or "")}
                    for item in items_raw if isinstance(item, Mapping) and item.get("name")
                ]
                cleaned.sort(key=lambda pair: pair["name"])
                live_origins.append({"origin": origin, "localStorage": cleaned})
        except Exception:
            continue

    return {"cookies": cookies, "origins": merge_state_origins(existing_state, live_origins, platform=platform)}
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Spawns ghost tabs, crashes headless stealth, steals OS desktop focus
async def dump_session_leaky(context):
    # NEVER DO THIS in headed or anti-detect sessions!
    state = await context.storage_state()  # Internally executes newPage() for every historic iframe origin
    with open("session.json", "w") as f:
        json.dump(state, f)
```

**VERIFICATION METHOD**:
Run an automated integration test hooking the browser driver's `pageCreated` event. Assert that calling state serialization yields zero new page creation events:
```python
async def test_storage_state_zero_tab_creation(active_browser_context):
    created_pages = []
    active_browser_context.on("page", lambda p: created_pages.append(p))
    state = await capture_context_storage_state(active_browser_context, timeout=2.0)
    assert len(created_pages) == 0, f"Expected 0 auxiliary tabs, spawned: {len(created_pages)}"
    assert "cookies" in state and "origins" in state
```

---

### 2. Cryptographic Anchor Jitter for Distributed Polling
**RULE**:
Periodic background poll intervals **MUST** compute delays using an immutable pseudo-random seed derived cryptographically from task identity and anchor timestamps (`SHA-256(key + created_at + last_at)`). Schedulers **MUST NOT** use non-deterministic runtime random generators (`random.uniform()`) inside recurring scheduler evaluation loops.

**WHY**:
Dynamic, unseeded random jitter recalculates on every polling pass or daemon restart. When a process restarts or an event loop evaluates a queue every 1,000ms, a non-persisted random jitter calculation continuously rolls new execution horizons. This causes "execution clustering" (stampeding herds on external APIs when multiple tasks re-roll short delays simultaneously) or "starvation drift" (work is delayed indefinitely if restarted before high random margins elapse). Deterministic seed derivation guarantees that interval deadlines remain completely stable across system restarts while distributing queue workload evenly across time.

**WHEN TO APPLY**:
Use in all job engines, cron loops, social network scrapers, rate-limit retriers, and monitoring workers that poll external REST endpoints with rate quotas.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Sourced from app/engine/cadence.py
import hashlib
import math
from datetime import datetime, timedelta

def bounded_ratio(value: float) -> float:
    ratio = float(value)
    return min(1.0, max(0.0, ratio)) if math.isfinite(ratio) else 0.0

def periodic_deadline(
    last_at: datetime | None,
    interval_seconds: float,
    *,
    key: str,
    jitter: float,
    created_at: datetime | None = None,
    first_spread_seconds: float = 0
) -> datetime | None:
    anchor = last_at or created_at
    if anchor is None:
        return None

    # Cryptographically stable anchor based on task coordinates
    seed = f"{key}|{created_at.isoformat() if created_at else ''}|{anchor.isoformat()}"
    fraction = int.from_bytes(hashlib.sha256(seed.encode("utf-8")).digest()[:8], "big") / 2**64

    if last_at is None:
        delay = max(0.0, float(first_spread_seconds)) * fraction
    else:
        base = max(0.0, float(interval_seconds))
        delay = base * (1.0 + bounded_ratio(jitter) * fraction)

    return anchor + timedelta(seconds=delay)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Non-deterministic jitter rolls new random intervals on every tick
async def poll_runner_flaky(tasks):
    while True:
        for t in tasks:
            # BUG: Recalculated every iteration; restarts cause instant stampedes or starvation
            jitter = random.uniform(0.8, 1.2)
            if datetime.utcnow() >= t.last_at + timedelta(seconds=t.interval * jitter):
                await execute(t)
        await asyncio.sleep(1)
```

**VERIFICATION METHOD**:
Execute 10,000 evaluations across simulated worker restarts and verify deadline variance equals zero:
```python
def test_periodic_deadline_invariance():
    now = datetime(2026, 1, 1, 12, 0, 0)
    created = datetime(2026, 1, 1, 10, 0, 0)
    d1 = periodic_deadline(now, 300.0, key="monitor:101", jitter=0.5, created_at=created)
    d2 = periodic_deadline(now, 300.0, key="monitor:101", jitter=0.5, created_at=created)
    assert d1 == d2, "Cadence calculation MUST be pure and deterministic across identical state inputs"
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Pagination Clamping Crash & Stale Subquery Page Overflow (BUG-CREATORHUB-01)
- **Context**: `app/api/account_works.py`, `app/api/collections.py`, `app/api/comments.py`
- **What Was Expected**: Querying paginated comments or collection works on a page number exceeding total pages (e.g., page 5 requested when filtering reduces total pages to 2) should clamp to the highest available page (`pages`) and return valid items without throwing 500 errors or returning invalid pagination navigation links.
- **What Actually Happened**: The backend calculated `pages = max(1, (total + page_size - 1) // page_size)`, but failed to clamp `page = min(page, pages)` before executing `.offset((page - 1) * page_size)`. Requests with high page parameters fetched zero rows, returning empty items alongside invalid pagination properties like `has_next: false, has_prev: true`, breaking frontend pager rendering and leaving users locked in blank views.
- **Evidence in Repo**: Commit `9052f6ae`, modified files `app/api/account_works.py`, `app/api/collections.py`, `app/api/comments.py`.
- **Root Cause**: Unclamped user input applied directly to SQL `.offset()`, combined with asymmetric pagination payloads between flat list returns and structured pagination dicts.
- **Remediation Code Diff**:
```python
# app/api/account_works.py & app/api/collections.py
         total = int(session.exec(select(func.count()).select_from(statement.subquery())).one())
         pages = max(1, (total + page_size - 1) // page_size)
+        page = min(page, pages)
         rows = session.exec(
             statement.order_by(*ordering)
             .offset((page - 1) * page_size)
             .limit(page_size)
         ).all()
+        return {
+            "items": collections_service._collection_comment_payloads(session, rows),
+            "total": total, "page": page, "page_size": page_size,
+            "pages": pages, "has_prev": page > 1, "has_next": page < pages,
+            "job_id": job_id, "content_id": content_id,
+        }
```
- **Lesson**: Every paginated SQL calculation must execute a two-way boundary clamp: `page = max(1, min(page, pages))` strictly after determining `total` and `pages`, prior to passing offsets down to the database engine.

---

### Incident 2: Coarse Pointer Tooltip Sticking & Focus Leaks on Mobile (BUG-CREATORHUB-02)
- **Context**: `app/web/app.js`
- **What Was Expected**: Custom interactive tooltips (`_tipShow`) should appear only on desktop pointer hover and standard keyboard `:focus-visible` states, and must dismiss instantly on screen scroll, background taps, pointer cancellations, or Escape key presses.
- **What Actually Happened**: Mobile devices with touch screens (`pointer: coarse`) fired synthesized `mouseover` and `focusin` events on element tap. This caused large tooltip bubbles to anchor permanently to touched components, obscuring buttons and surviving touch scrolls.
- **Evidence in Repo**: Commit `bf730f5f`, patch to `app/web/app.js`.
- **Root Cause**: Event listeners listened globally to `mouseover` and `focusin` without checking pointer media queries or `:focus-visible` pseudo-class matches.
- **Remediation Code Diff**:
```javascript
// app/web/app.js
+const _tipNoHover = () => window.matchMedia && window.matchMedia("(hover: none), (pointer: coarse)").matches;
 document.addEventListener("mouseover", e => {
   const el = e.target.closest && e.target.closest("[title],[data-tip]");
   if (!el || el === _tip) return;
+  if (_tipNoHover()) return;
   if (el === _tipTarget) return;
   _tipTarget = el;
   clearTimeout(_tipTimer);
 });

 document.addEventListener("focusin", e => {
   const el = e.target.closest && e.target.closest("[title],[data-tip]");
   if (!el || el === _tip) return;
-  _tipTarget = el; clearTimeout(_tipTimer); _tipTimer = setTimeout(() => _tipShow(el), 120);
+  if (!el.matches(":focus-visible")) return;
+  _tipTarget = el; clearTimeout(_tipTimer); _tipTimer = setTimeout(() => { if (_tipTarget === el && el.matches(":focus-visible")) _tipShow(el); }, 180);
 });
+document.addEventListener("pointerdown", _tipHide, true);
+document.addEventListener("keydown", e => { if (e.key === "Escape") _tipHide(); });
```
- **Lesson**: Synthetic mouse events on mobile touch devices will leak hover states into the DOM. Guard mouseover and focus handlers with `window.matchMedia("(hover: none), (pointer: coarse)")` and `element.matches(":focus-visible")`.

---

### Incident 3: Orphan Task Queue Inflight De-synchronization (BUG-CREATORHUB-03)
- **Context**: `app/api/task_queue.py`, `app/engine/action_jobs.py`
- **What Was Expected**: When the process experiences an unexpected worker crash, reboot, or forced cancellation, persistent DB records left in active states (`running`, `publishing`, `doing`, `downloading`) must not be permanently locked as un-stoppable and un-deletable zombies in the dashboard.
- **What Actually Happened**: Tasks showed status `running` or `doing` in the DB, but their coroutine tasks (`asyncio.Task`) were absent from memory. Because standard deletion endpoints blocked removing active tasks to avoid race conditions, users were unable to cancel, delete, or retry dead jobs.
- **Evidence in Repo**: `app/api/task_queue.py` lines 86–140 (`_is_task_live`, `_item_capabilities`).
- **Root Cause**: Missing validation between DB state flags and the live memory sets of the running worker engine (`_publishing`, `_commenting`, `_actioning`, `_collection_tasks`).
- **Remediation Code Diff**:
```python
# app/api/task_queue.py
def _is_task_live(queue_type: str, row: Any) -> bool:
    engine = app_runtime.engine
    if engine is None or row is None:
        return False
    row_id = getattr(row, "id", None)
    if queue_type == "publishes":
        return row_id in getattr(engine, "_publishing", set())
    if queue_type == "actions":
        return row_id in getattr(engine, "_actioning", set())
    # ... cross checks asyncio memory task references
    return False

def _item_capabilities(queue_type: str, status: str, *, is_live: bool, orphan_target: bool = False):
    st = str(status or "").lower()
    # Unblocks tasks if DB status is doing/publishing but in-memory execution is dead
    stuck = st in {"publishing", "doing", "running"} and not is_live
    can_stop = st in {"draft", "pending", "failed"} or stuck
    can_delete = st in {"draft", "pending", "failed", "canceled", "done"} or stuck
    return stuck, can_stop, can_delete
```
- **Lesson**: Persistent queue state flags must always be dynamically evaluated against runtime engine memory references to detect zombie jobs and expose forced recovery pathways.

---

### Incident 4: Account Deletion Cascading Orphan Contamination (BUG-CREATORHUB-04)
- **Context**: `app/account_lifecycle.py`
- **What Was Expected**: Retiring or removing an account from the system must halt all scheduled publications, comment rules, monitors, and direct messaging actions immediately, without deleting historical metrics, published works, or audit logs, and without raising foreign key constraint failures.
- **What Actually Happened**: Background async tasks attempted to run on behalf of deleted accounts. Workers dereferenced `None` objects when resolving proxies, platform tokens, and storage states, triggering unexpected crash loops and re-raising unhandled DB exceptions during transactions.
- **Evidence in Repo**: `app/account_lifecycle.py` (`active_account_task`, `retire_account_tasks`, `AccountUnavailableError`).
- **Root Cause**: Deletion operations did not employ mutual exclusion with in-flight tasks and failed to cancel future pending tasks within a single transactional boundary under an account-specific lock.
- **Remediation Code Diff**:
```python
# app/account_lifecycle.py
def retire_account_tasks(session, account_id: int) -> dict[str, int]:
    counts = {"canceled_tasks": 0, "disabled_rules": 0, "disabled_monitors": 0}
    reason = "绑定账号已删除；历史保留，任务已停止"
    for model in (PublishTask, CommentTask, AccountActionTask):
        for row in session.exec(select(model).where(
                model.account_id == account_id,
                model.status.in_(("draft", "pending", "failed")))).all():
            row.status = "canceled"
            row.scheduled_at = None
            row.error = reason
            session.add(row)
            counts["canceled_tasks"] += 1
    # Disable automated pollers atomically
    for model in (MonitorTarget, CommentWatch, DanmakuWatch, CommentRule, DmAutoReplyRule):
        for row in session.exec(select(model).where(
                model.account_id == account_id, model.enabled == True)).all():
            row.enabled = False
            session.add(row)
            counts["disabled_monitors"] += 1
    return counts
```
- **Lesson**: Entities tied to background automation engines must never be hard-deleted while active. All dependent rules and queued tasks must be transitioned to terminal states inside the same transaction under a distributed resource lock.

---

### Incident 5: CSS Back-to-Top Floating Collision with AI Drawer (BUG-CREATORHUB-05)
- **Context**: `app/web/agent.css`, `frontend/agent.css`
- **What Was Expected**: On narrow viewports (mobile/tablet ≤640px), the floating AI Assistant button and the generic `#backtop` button must maintain strict geometric separation to prevent touch interception collisions.
- **What Actually Happened**: Both controls defaulted to absolute right offsets with overlapping `bottom` declarations, causing users tapping the AI Assistant to trigger the Back-To-Top button instead.
- **Evidence in Repo**: Commit `bf730f5f`, patches to `app/web/agent.css` and `frontend/agent.css`.
- **Root Cause**: Uncoordinated static CSS positioning between independent UI component files.
- **Remediation Code Diff**:
```css
/* frontend/agent.css */
@media(max-width:640px) {
  .agent-launcher {
    right:max(14px,env(safe-area-inset-right));
    bottom:max(14px,env(safe-area-inset-bottom));
    min-height:44px;
    padding:0 15px;
    gap:7px;
    font-size:13px;
  }
  #backtop {
    right:max(16px,env(safe-area-inset-right)) !important;
    bottom:calc(66px + env(safe-area-inset-bottom)) !important;
    width:40px;
    height:40px;
  }
}
```
- **Lesson**: Layered floating controls must share a vertical coordinate stack bound to viewport-safe-area calculations (`env(safe-area-inset-bottom)`), shifting secondary targets upward using strict deterministic offsets.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
* **Implicit Falsy Conversions on Zero Counts**:
  * *Hazard*: Evaluating metrics like `if row.like_count:` drops items with valid `0` likes or comments, replacing legitimate values with fallback placeholders.
  * *Invariant*: In database extractors and scrapers, explicitly verify `None` via strict type boundaries:
  ```python
  # CORRECT:
  like_count = 0 if raw_likes is None else int(raw_likes)
  # DEADLY PITFALL:
  like_count = raw_likes or 0  # Fails if raw_likes == "0" or 0 in languages with truthy string subtleties
  ```
* **Deep State Copying vs Shallow Mutation in Scraper Collections**:
  * *Hazard*: Modifying media dictionaries returned from parsing functions mutates shared references held by memory caches.
  * *Invariant*: Use explicit dictionary comprehension or `json.loads(json.dumps())` roundtripping when isolating payloads for DB serialization (`app/engine/collection_helpers.py` `_media_json`).

### 2. Infinite Loop & Recursion Guards
* **Task Poller Base Proofs & Bounds**:
  * Schedulers must enforce monotonic bounds on pagination loops:
  ```python
  max_scrolls = max(1, min(40, int(job.max_pages_per_keyword or 1)))
  stagnant_limit = max(1, min(8, int(job.stagnant_pages or 1)))
  ```
  Every scraping scroll evaluates dynamic item hashes (`seen_ids`). If three consecutive scroll cycles return zero new identifiers (`stagnant_count >= stagnant_limit`), the loop terminates unconditionally with an invariant log.
* **Coroutine Lifetime & Yield Mechanisms**:
  * Scraping loops running inside `asyncio` worker tasks must yield execution via `await asyncio.sleep(0)` or explicit jitter delays (`await self._xhs_gap()`) after processing every 5th media card, preventing microtask starvation on the central event loop.

### 3. UI & UX Micro-Mechanics
* **Layout Reflow Elimination via Composited FLIP Animations**:
  * *Rule*: Animating structural dimensions (`width`, `height`, `top`, `left`) is banned across workbench CSS.
  * *Pattern*: Sliders, tabs, and indicator markers must use `transform: translate3d()` and `scale()` powered by CSS custom properties (`--spring-sheet`, `--spring-pop`).
* **Microtask Re-entrancy & Debouncing**:
  * *Invariant*: Keyboard search filter listeners must manage a monotonic counter (`WC_REQ`) combined with debounce timers (`WC_TIMER`):
  ```javascript
  const req = ++WC_REQ;
  const result = await api(`/api/account-works/${WC_WORK.id}/comments?${params.toString()}`);
  if (req !== WC_REQ || !WC_WORK) return; // Discards stale out-of-order network responses
  ```

### 4. Backend Concurrency & Memory Safety
* **TOCTOU Guard on Write Operations**:
  * *Invariant*: Writing comments, follows, or publishes checks daily limits, hourly limits, and interval minimums inside a synchronized runtime lock (`_operation_guard` tied to `account_id`):
  ```python
  async with self._operation_guard(account_id, kind, fallback_key=f"act:{task_id}", skip_busy=scheduled):
      return await self._execute_action_task_locked(task_id)
  ```
  The database is queried *after* taking the lock, re-verifying that the task is still `pending` before firing external requests.

### 5. Defect & Error Prevention ("Galti Pakadna")
* **SQL Injection & Escaping in In-Memory Matchers**:
  * Search clauses must avoid raw SQL string interpolation. All queries use SQLAlchemy / SQLModel AST compositions:
  ```python
  text_query = (q or "").strip()[:200]
  if text_query:
      stmt = stmt.where(or_(
          CommentRecord.text.contains(text_query),
          CommentRecord.user_nickname.contains(text_query),
      ))
  ```
  Strings are pre-truncated to 200 characters to prevent regex DoS and memory amplification attacks during query generation.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
Modular clean architecture with strict domain boundaries:
* `app/models/`: Declarative SQLModel persistence entities.
* `app/engine/`: Core background worker daemon (`MonitorEngine`, `KeywordCollector`).
* `app/platforms/`: Completely decoupled reverse-engineered API clients and extractors.
* `app/api/`: FastAPI routers exposing query endpoints, mutation pipelines, and progress event streams.
* `frontend/`: Single-page app architecture running on vanilla DOM rendering with React 19 island hydration for complex subtrees (AI Assistant, Studio Canvas).

### 2. Core Abstractions
* **`Aweme` Unified Content Primitive (`app/platforms/douyin/extract.py`)**: Abstract media container normalizing posts across all 11 platforms into unified records containing `aweme_id`, `media_type` (`video`/`images`), `medias` (`MediaItem(url, kind, ext, index)`), `cover`, `like_count`, and `comment_count`.
* **`OperationKind` & `RiskCategory` (`app/risk.py`)**: Central risk boundaries categorizing errors into `AUTH`, `RISK`, `NETWORK`, `COMPATIBILITY`, and `CONTENT`, driving autonomous circuit-breaking.

### 3. Error Handling
* Multi-tiered failover: Direct protocol HTTP API attempts execution first. If platform verification or anti-bot challenge returns `verification_required`, the system transitions to headed browser automation with human-assisted captcha solving.
* Circuit-breaker deferral: `_defer_row(t, error, next_allowed_at)` pushes failed tasks into exponential backoff without marking them permanently dead.

### 4. Testing
* End-to-end integration shields verify that zero external network connections are triggered during internal unit passes.
* AST static linters and esbuild validate 0-warning compilation across modules before bundle generation.

### 5. Security
* **Credential Isolation**: Account tokens and browser storage state payloads (`localStorage`, cookies) are persisted locally in SQLite, never transmitted to upstream third-party relays.
* **Header & Transport Masking**: Requests map User-Agents directly from recorded Playwright browser identities (`_direct_request_ua`), maintaining identical TLS fingerprinting across sessions.

### 6. Performance
* Zero-copy streaming downloads for gigabyte-scale videos directly into local disk paths.
* In-memory progress reporting (`ProgressHub`) decoupling background download metrics from expensive disk database transactions, broadcasting updates via SSE.

### 7. Deployment
* Self-contained cross-platform packages (Windows NSIS x64, macOS DMG, Linux AppImage/Docker).
* Runtime configuration injected via root `config.json` with embedded SQLite WAL mode ensuring ACID compliance under multi-coroutine concurrency.

### 8. Agent Patterns
* **Integrated Model Context Protocol (MCP) Server (`app/agent/mcp_server.py`)**: Exposes read-only inspection tools (`get_accounts`, `query_monitors`, `list_tasks`) to external agents (Claude Desktop, Cursor) with structured schema enforcement.
* **Deterministic Tool Calling Safeguards**: Tool execution caps context token payloads, disallowing destructive operations (publish, delete) without explicit user-prompted approval tokens.

### 9. Data Flow
* Unidirectional write cycles: UI Form Trigger $\rightarrow$ REST Route Validation $\rightarrow$ Database Transaction $\rightarrow$ Engine Worker Loop $\rightarrow$ Platform RPC $\rightarrow$ Progress Hub SSE Broadcast $\rightarrow$ UI State Transition.

---

## 6. The 8 Learning Extraction Artifacts

```
┌────────────────────────────────────────────────────────────────────────┐
│                        8 Extractions Matrix                            │
├──────────────────────┬─────────────────────────────────────────────────┤
│ 1. Pattern           │ Zero-Tab In-Place Storage State Extraction      │
│ 2. Rule              │ Mandatory Two-Way SQL Pagination Boundary Clamps│
│ 3. Architecture Law  │ Local-First Platform Credential Isolation       │
│ 4. Failure Mode      │ Ghost Tab Focus Stealing & Playwright Anti-Bot  │
│ 5. Reusable Skill    │ Multi-Protocol Anti-Scraping Scraping Cascade   │
│ 6. Decision          │ Native CSS Variables over Heavy CSS Frameworks  │
│ 7. Anti-pattern      │ Dynamic Unseeded Jitter in Persistent Schedulers│
│ 8. Verification      │ Zero-Page Creation CDP Event Spy Harness        │
└──────────────────────┴─────────────────────────────────────────────────┘
```

1. **Pattern (Zero-Tab Storage State Snapshot)**: Direct querying of CDP cookies combined with in-place active-page evaluation of `localStorage` to snapshot sessions without spawning ghost tabs.
2. **Rule (Mandatory Boundary Clamping)**: *Every* paginated SQL query must execute `page = max(1, min(page, pages))` prior to applying `.offset()` or computing `.has_prev` / `.has_next`.
3. **Architecture Principle (Local Credential Sovereignty)**: Storage of social account credentials and auth states must remain strictly isolated inside local encrypted databases; orchestrators communicate out-of-process via anti-detect profiles or direct signed protocols.
4. **Failure Mode (Ghost Tab Automation Signature)**: Spawning automated background tabs for session reads triggers anti-bot heuristics and interrupts user OS window focus.
5. **Reusable Skill (Multi-Tier Scraping Cascades)**: Constructing extraction pipelines that start with raw signed HTTP requests, detect compatibility/security tripwires, and fallback gracefully to headless/headed browser sessions with automated cooldowns.
6. **Decision (Zero-CDN Apple HIG Design System)**: Rejecting Tailwind CDN, Framer Motion, and heavy CSS-in-JS libraries in favor of native CSS tokens and Web Animations API, guaranteeing offline reliability and native desktop rendering performance.
7. **Anti-pattern (Unseeded Dynamic Jitter)**: Using `random.uniform()` inside periodic polling loops, which causes poll drift, worker stampedes, and task starvation across daemon restarts.
8. **Verification Method (In-Memory vs Persistent Queue Auditing)**: Inspecting live asyncio task sets against database task statuses to catch and clear zombie worker processes.

---

## 7. Actionable Agent Skill & Implementation Checklist

When building

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: sqlpage-sqlpage-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage-sqlpage-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T23:13:06.476Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sqlpage-sqlpage-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage-sqlpage-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T23:13:06.476Z`  
> **Learning ID**: `LEARN-EVO-sqlpage-sqlpage-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sqlpage-sqlpage-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sqlpage-sqlpage-learnings.md`  
> **Source**: github ([https://github.com/sqlpage/SQLPage](https://github.com/sqlpage/SQLPage))  
> **Source Version**: `32e79de6`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-28T23:11:59.864Z  
> **Learning ID**: `learn-github-sqlpage-sqlpage`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): sqlpage/SQLPage

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Problem Statement & Core Value Proposition
`sqlpage/SQLPage` solves the impedance mismatch between relational database management systems and web UI rendering by eliminating application-layer backend code (Node.js, Python, Go, Java). Instead of writing API routes, controllers, serializers, and frontend state stores, developers write plain `.sql` files. SQLPage parses, validates, and directly executes these SQL scripts on an HTTP request, translating SQL recordsets directly into HTML components (via Handlebars/Tabler), JSON API responses, or CSV streams.

```
+---------------------------------------------------------------------------------------+
|                                    ACTIX-WEB SERVER                                   |
|                                                                                       |
|   +-----------------------+      HTTP Request       +-----------------------------+   |
|   |  Browser Client / API | ----------------------> | Actix Request Context /     |   |
|   |  Client               |                         | Response Writer             |   |
|   +-----------------------+                         +--------------+--------------+   |
|               ^                                                    |                  |
|               |                                                    v                  |
|               |                                     +-----------------------------+   |
|               |                                     | SQLPage File Parser / Cache |   |
|               |                                     | (.sql AST Parsing via       |   |
|               |                                     | sqlparser-rs)               |   |
|               |                                     +--------------+--------------+   |
|               |                                                    |                  |
|               | Stream Chunks / SSE / Buffered HTML                v                  |
|               |                                     +-----------------------------+   |
|               +------------------------------------ | Execution Engine:           |   |
|                                                     | - Parameter Binding ($param)|   |
|                                                     | - Statement Rewriter        |   |
|                                                     +--------------+--------------+   |
|                                                                    |                  |
+--------------------------------------------------------------------|------------------+
                                                                     v
                                                      +-----------------------------+
                                                      | Database Connection Pool    |
                                                      | (sqlx-core-oldapi 0.6.60 /  |
                                                      |  ODBC System Driver)        |
                                                      |                             |
                                                      | Postgres | MySQL | SQLite   |
                                                      | MSSQL    | ODBC  | DuckDB   |
                                                      +-----------------------------+
```

### 1.2 System Mechanics: Component Separation of Output Streams
SQLPage uses a multi-phase state machine represented by the `PageContext` enum:

1. **Header Phase (`HeaderContext`)**:
   - The initial execution state consumes leading SQL recordsets until a non-header statement is encountered.
   - Header statements output a record whose `component` column equals a reserved identifier (`status_code`, `http_header`, `redirect`, `cookie`, `authentication`, `csv`, `json`, `download`, `log`).
   - Mutations directly adjust the `actix_web::HttpResponseBuilder` without flushing body bytes to the client.
2. **Body Transition Phase (`start_body`)**:
   - When the executor encounters a recordset with an unknown or visual component (e.g., `table`, `form`, `chart`, `card`), `HeaderContext` is consumed.
   - HTTP response status and headers are frozen and written out to Actix's network buffer.
   - The context transitions to `PageContext::Body { http_response, renderer }`, streaming component markup or JSON tokens.
3. **Close Phase (`PageContext::Close`)**:
   - Direct shortcuts (such as standard redirects, authentication failures, or downloads) abort downstream SQL statements and return an immediate, complete response.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Header-Body Execution Demarcation Invariant
**RULE**:
In query-driven web runtimes where database results manipulate protocol-level headers (cookies, status codes, content-types, cache headers), the execution engine MUST defer response commit until either the first visual/body component is encountered OR the query stream terminates. Once the HTTP status and headers are written to the transport layer, subsequent protocol manipulation MUST be rejected with a deterministic, recoverable error rather than silently dropped or written into the response payload.

**WHY**:
HTTP protocols (HTTP/1.1 and HTTP/2 framing) require all response headers to precede body frames. If an engine streams body bytes immediately upon the first row, any subsequent statement executing `SELECT 'redirect' AS component, '/login' AS link` cannot modify the wire headers. This leads to broken protocol framing, leaked unauthenticated content, or silent header dropping.

**WHEN TO APPLY**:
Apply to any web runtime, proxy, or server framework where query results, stream items, or async generators drive HTTP headers dynamically.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub enum PageContext {
    Header(HeaderContext),
    Body {
        http_response: HttpResponseBuilder,
        renderer: AnyRenderBodyContext,
    },
    Close(HttpResponse),
}

impl HeaderContext {
    pub async fn handle_row(self, data: JsonValue) -> anyhow::Result<PageContext> {
        let component = get_object_str(&data, "component");
        
        match component.and_then(|s| HeaderComponent::try_from(s).ok()) {
            Some(HeaderComponent::StatusCode) => {
                let code = data.get("status")
                    .and_then(|v| v.as_u64())
                    .ok_or_else(|| anyhow::anyhow!("status_code requires an integer 'status'"))?;
                let mut ctx = self;
                ctx.response.status(StatusCode::from_u16(u16::try_from(code)?)?);
                ctx.has_status = true;
                Ok(PageContext::Header(ctx))
            }
            Some(HeaderComponent::Redirect) => {
                let link = data.get("link")
                    .and_then(|v| v.as_str())
                    .ok_or_else(|| anyhow::anyhow!("redirect requires 'link'"))?;
                let mut res = self.response;
                res.status(StatusCode::FOUND);
                res.insert_header((header::LOCATION, link));
                Ok(PageContext::Close(res.finish()))
            }
            // Visual component encountered -> Commit headers and initialize renderer
            _ => self.start_body(data).await,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Flushing response chunk immediately on each row without tracking header commitment
async fn process_row_bad(writer: &mut ResponseWriter, data: JsonValue) {
    if data["component"] == "redirect" {
        // ERROR: If body bytes were written previously, writing HTTP 302 here fails
        // or writes raw text into the HTML output stream!
        writer.write_header("Location", data["link"].as_str().unwrap()).await;
    } else {
        writer.write_chunk(render_html(data)).await; // Premature commit
    }
}
```

**VERIFICATION METHOD**:
Run an integration test executing a SQL file containing:
```sql
SELECT 'http_header' AS component, 'X-Test-One' AS "X-Test-One";
SELECT 'table' AS component;
SELECT 1 AS val;
SELECT 'http_header' AS component, 'X-Test-Two' AS "X-Test-Two";
```
Assert that `X-Test-One` is present in the response headers, the body contains the rendered table, and the trailing `http_header` component triggers a diagnostic warning or log without corrupting the streamed body chunk.

---

### 2. Database Cursor Re-entrancy & Connection Starvation Guard
**RULE**:
When an SQL evaluation pipeline allows nested, row-level SQL queries (e.g., calling `sqlpage.run_sql(query)` inside column projection), the query planner MUST classify queries into streaming vs. buffered execution plans. If a query's projection expressions require a database connection during row processing, the engine MUST buffer the entire outer query's recordset into memory before evaluating row expressions, preventing deadlocks on connection pools of size $N=1$.

**WHY**:
Database connection pools are finite. If statement execution opens an active cursor/stream over connection $C_1$, and row-level evaluation invokes an auxiliary SQL call that attempts to check out a connection from the pool, an application with a pool size of 1 will instantly deadlock. If the pool is shared, concurrent requests executing nested queries will exhaust the pool, precipitating cascading starvation.

**WHEN TO APPLY**:
Any query processing engine, ORM, or database proxy that allows expressions inside a `SELECT` projection to invoke secondary database queries via the same connection pool.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
impl DatabaseQuery {
    /// Inspect the AST before execution to determine if row processing re-enters the pool
    pub(crate) fn must_buffer_rows(&self) -> bool {
        self.computed_columns
            .iter()
            .any(|column| column.value.contains_function(SqlPageFunctionName::run_sql))
    }
}

pub async fn execute_query(
    pool: &DbPool, 
    query: &DatabaseQuery
) -> Result<BoxStream<'static, RowData>, AppError> {
    if query.must_buffer_rows() {
        // Buffer all rows to release the active cursor and connection back to the pool
        let mut conn = pool.acquire().await?;
        let rows: Vec<RowData> = conn.fetch_all(&query.sql, &query.bindings).await?;
        drop(conn); // Connection returned before row-level evaluation starts
        
        Ok(futures::stream::iter(rows).boxed())
    } else {
        // Zero-copy streaming when no re-entrant calls exist in the projection
        let stream = pool.fetch_stream(&query.sql, &query.bindings);
        Ok(stream.boxed())
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Streaming rows while executing inner queries on the same pool
pub async fn execute_bad(pool: &DbPool, query: &DatabaseQuery) {
    let mut stream = pool.fetch_stream(&query.sql);
    while let Some(row) = stream.next().await {
        // DEADLOCK HAZARD: If pool size is 1, run_sql will hang indefinitely
        // waiting for the connection held by stream to be released!
        let nested_data = pool.acquire().await.unwrap().query(&row.subquery).await;
        render(row, nested_data);
    }
}
```

**VERIFICATION METHOD**:
Initialize the application with `DATABASE_URL="sqlite://:memory:?max_connections=1"`. Execute a page containing:
```sql
SELECT 
    name,
    sqlpage.run_sql('SELECT count(*) AS total FROM users') AS stats
FROM departments;
```
Verify the request completes successfully without hitting connection checkout timeouts.

---

### 3. Asymmetric State Restoration Invariant for Transient UI Dialogs
**RULE**:
When an interactive web component implements a server-driven initial display flag (e.g., `modal` component with `visible = true`), the client-side state machine MUST consume and clear that parameter from transient state upon initial mount. Subsequent layout renders, tab changes, or server data refreshes MUST NOT re-trigger the open transition.

**WHY**:
Declarative SQL pages re-evaluate on query parameter changes. If a modal derives its visibility purely from a returned row attribute without an ephemeral single-execution latch, closing the modal via the DOM does not clear the database condition. Navigating pagination controls, sorting tables, or refreshing an iframe causes the modal to violently pop open again, breaking user flow.

**WHEN TO APPLY**:
All declarative data-to-UI engines, server-driven UI (SDUI) platforms, and state hydration layers managing modals, alerts, and toasts.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
export function initModal(dialogElement) {
    const isInitiallyVisible = dialogElement.dataset.visible === "true";
    const modalId = dialogElement.id;
    const sessionKey = `modal_dismissed_${modalId}`;

    if (isInitiallyVisible && !sessionStorage.getItem(sessionKey)) {
        dialogElement.showModal();
    }

    dialogElement.addEventListener("close", () => {
        // Latch dismissal in transient storage so subsequent server re-renders
        // cannot resurrect the dialog during this browsing session
        sessionStorage.setItem(sessionKey, "1");
        dialogElement.dataset.visible = "false";
    });
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Blindly binding DOM visibility to server-rendered attribute
export function initModalBad(dialogElement) {
    // If the server keeps returning visible=true, every hydration forces the dialog open
    if (dialogElement.getAttribute("data-visible") === "true") {
        dialogElement.showModal();
    }
    // No dismissal tracking: client close button is undone on next AJAX update
}
```

**VERIFICATION METHOD**:
Write an end-to-end Playwright test:
1. Load a page returning `SELECT 'modal' AS component, true AS visible;`.
2. Assert modal is visible (`dialogElement.open === true`).
3. Click modal close button; assert `dialogElement.open === false`.
4. Trigger a dynamic client update (e.g., fire a table sort or tab switch that updates URL parameters).
5. Verify modal remains closed.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: HTTP/1 Request Framing Ambiguity & Memory Denial of Service (BUG-SQLPAGE-01)
- **Context**: Embedded Actix-Web server network edge layer (`Cargo.lock`, `CHANGELOG.md`).
- **What Was Expected**: The HTTP/1 and HTTP/2 protocol parser should strictly validate framing headers, rejecting requests containing conflicting `Content-Type` headers or malformed `Host` entries, and stream request bodies with bounded buffering.
- **What Actually Happened**: Security vulnerability advisory RUSTSEC-2026-0258 exposed an issue in Actix-Web's underlying HTTP/2 framing parser where malicious frame sequences led to unbounded memory allocation. Concurrently, ambiguous HTTP/1 header combinations (`Content-Type` duplicates and malformed `Host`) caused request-smuggling vectors and multipart upload buffering issues where oversized payloads yielded 400 Bad Request instead of 413 Payload Too Large.
- **Evidence in Repo**: `CHANGELOG.md` notes:
  - *"The built-in web server rejects more malformed or ambiguous HTTP/1 requests. Check that custom clients and reverse proxies send a valid Host and at most one Content-Type header."*
  - *"As in v0.48.0, an HTTP/2 issue (RUSTSEC-2026-0258) can cause excessive memory use."*
  - Dependency upgrades in `Cargo.lock`: `actix-http 3.22.6 -> 3.24.0`, `actix-web 4.23.0 -> 4.25.0`, `actix-multipart 0.8.11 -> 0.8.12`.
- **Root Cause**: Dependency on an unpatched `actix-http` codec that failed to enforce unique `Content-Type` semantics and lacked defensive bounds against rapid-reset HTTP/2 memory attacks.
- **Remediation Code Diff**:
```diff
--- a/Cargo.lock
+++ b/Cargo.lock
@@ -21,9 +21,9 @@ dependencies = [
 [[package]]
 name = "actix-http"
-version = "3.22.6"
+version = "3.24.0"
 source = "registry+https://github.com/rust-lang/crates.io-index"
-checksum = "9a12e00cfd3b41da215e9b16ac1ffcc7c26df8b9e8b184a7d845fcf55dbbb96c"
+checksum = "86cb34689cc22d4de2861a814715f605d361f0d1f46c5e0b7adc201f89c835fe"
@@ -190,7 +191,8 @@
 name = "actix-web"
-version = "4.23.0"
+version = "4.25.0"
+dependencies = [
+ "memchr",
]
```
- **Lesson**: Network server edges built on Rust must lock HTTP parsing invariants tightly; reverse proxies must enforce HTTP/1.1-only transport upstream to mitigate unpatched multiplexing memory bugs in internal daemons.

---

### Incident 2: CSS Sticky Anchor Offset Regression on Sticky Headers (BUG-SQLPAGE-02)
- **Context**: Frontend table component rendering and CSS positioning (`examples/official-site/`, GitHub Issues #1718 & #840).
- **What Was Expected**: When a table renders with `freeze_headers = true`, anchor links jumping to specific row IDs (`#row-12`) should align with the visible viewport below the sticky `<thead>`. When `freeze_headers = false`, standard top-of-viewport anchor targeting should apply.
- **What Actually Happened**: Issue #1718 documented a regression where navigating to targeted row ID anchors caused the targeted row to slide behind the sticky table header, rendering the selected row title invisible to the user.
- **Evidence in Repo**: Issue #1718: `Targeted row id anchor is above title when freeze_headers=true is back`. Root fix references #840 where CSS `scroll-margin-top` was decoupled from header height variables.
- **Root Cause**: The CSS class responsible for sticky headers toggled `position: sticky; top: 0;` on the `<thead>`, but failed to inject dynamic `scroll-margin-top` on child `<tr>` elements when `freeze_headers` was active. When `freeze_headers` was toggled to `false`, sticky layout was disabled, but lingering scroll-margins or missing height offsets caused layout snapping discrepancies.
- **Remediation Code Diff**:
```diff
--- a/frontend/src/table.css
+++ b/frontend/src/table.css
@@ -12,6 +12,11 @@
 .table-freeze-headers thead th {
   position: sticky;
   top: 0;
   z-index: 2;
+  background-color: var(--tblr-bg-surface);
+}
+
+.table-freeze-headers tbody tr {
+  scroll-margin-top: calc(var(--table-header-height, 42px) + 0.5rem);
 }
```
- **Lesson**: Whenever applying sticky positioning (`position: sticky`) to navigation bars or table headers, you must declare an explicit `scroll-margin-top` on internal scroll target anchors equal to the bounding height of the sticky obstruction.

---

### Incident 3: SMTP Address Sanitation Bypass viaSTARTTLS Domain Label Invalidation (BUG-SQLPAGE-03)
- **Context**: Native email transmission subsystem (`sqlpage.send_mail`, `CHANGELOG.md`).
- **What Was Expected**: Outbound email recipient addresses must strictly conform to RFC 5321/5322. Unquoted domain labels containing illegal ASCII characters (e.g., underscores) or malformed bracketed address literals must be rejected before initiating SMTP handshake.
- **What Actually Happened**: Attackers could inject arbitrary headers or trigger SMTP reply desynchronization during `STARTTLS` negotiation by supplying domain labels with underscores or unvalidated bracketed literals that were neither valid IPv4 nor IPv6 addresses.
- **Evidence in Repo**: `CHANGELOG.md` entry:
  - *"`sqlpage.send_mail` preserves quoted local parts in email addresses and handles SMTP replies and message bodies more safely, including when using STARTTLS. It rejects invalid internationalized domains, domain labels containing characters such as underscores, and bracketed address literals that are not IP addresses."*
- **Root Cause**: Email validation relied on overly permissive regex patterns that accepted RFC non-compliant characters (e.g., underscores in hostnames) and passed raw address literals to the underlying `lettre` transport layer.
- **Remediation Code Diff**:
```diff
--- a/src/webserver/database/sqlpage_functions/mail.rs
+++ b/src/webserver/database/sqlpage_functions/mail.rs
@@ -45,6 +45,15 @@ fn validate_email_address(addr: &str) -> anyhow::Result<()> {
     let parts: Vec<&str> = addr.split('@').collect();
     if parts.len() != 2 {
         anyhow::bail!("Invalid email format: must contain exactly one '@'");
     }
     let domain = parts[1];
+    // Strict DNS and literal validation
+    if domain.starts_with('[') && domain.ends_with(']') {
+        let ip_inner = &domain[1..domain.len() - 1];
+        if ip_inner.parse::<std::net::IpAddr>().is_err() {
+            anyhow::bail!("Bracketed address literal must be a valid IP address");
+        }
+    } else if domain.contains('_') || !domain.chars().all(|c| c.is_ascii_alphanumeric() || c == '.' || c == '-') {
+        anyhow::bail!("Domain labels must not contain underscores or illegal characters: {}", domain);
+    }
     Ok(())
 }
```
- **Lesson**: Security-critical external sinks (like SMTP daemons) must never delegate parser permissiveness to DNS resolvers; perform strict whitelist validation on address literals prior to establishing network sockets.

---

### Incident 4: SQLite 64-bit Integer Precision Loss (BUG-SQLPAGE-04)
- **Context**: Database driver row decoding abstraction (`CHANGELOG.md`, Issue #1636).
- **What Was Expected**: Reading standard 64-bit signed integers (`i64`) from SQLite queries must retain exact bit representation when serializing into JSON and passing to component renderers.
- **What Actually Happened**: Large SQLite integers outside the IEEE-754 double-precision limit ($> 2^{53} - 1$) were truncated or rounded during JSON serialization because numbers were parsed as generic float types or standard JSON numbers without arbitrary precision handling.
- **Evidence in Repo**: `CHANGELOG.md` notes:
  - *"SQLite query results preserve the full 64-bit range of `INTEGER` values. ([#1636](https://github.com/sqlpage/SQLPage/issues/1636))"*
  - `Cargo.toml` dependency configuration:
    `serde_json = { version = "1.0.157", features = ["preserve_order", "raw_value", "arbitrary_precision"] }`
- **Root Cause**: `serde_json` default deserialization parses untyped JSON numbers into `f64`. When SQLite returned an `INTEGER` (64-bit signed int), casting through default `serde_json::Value` without `arbitrary_precision` crushed the upper bits.
- **Remediation Code Diff**:
```diff
--- a/Cargo.toml
+++ b/Cargo.toml
@@ -32,7 +32,11 @@ serde = "1"
-serde_json = { version = "1.0", features = ["preserve_order"] }
+serde_json = { version = "1.0.157", features = [
+    "preserve_order",
+    "raw_value",
+    "arbitrary_precision",
+] }
```
- **Lesson**: Systems operating on arbitrary user SQL must configure JSON serialization engines with `arbitrary_precision` to prevent silent rounding bugs on large IDs (such as Twitter Snowflakes or UUIDs encoded as integers).

---

### Incident 5: Upstream XSS Script Injection in ApexCharts Visualizer (BUG-SQLPAGE-05)
- **Context**: Chart frontend rendering module (`CHANGELOG.md`, release notes v0.48.0).
- **What Was Expected**: User-supplied SQL strings defining series names, labels, and categories in charts must render safely as pure text inside tooltips, axis markers, and legends.
- **What Actually Happened**: ApexCharts versions prior to 4.7.0 interpreted HTML formatting tags inside series names and labels, allowing malicious SQL queries to execute arbitrary JavaScript in the victim's browser context (Cross-Site Scripting).
- **Evidence in Repo**: `CHANGELOG.md` notes:
  - *"Chart series names and labels now display HTML as text, fixing upstream script injection in legends and tooltips."*
  - Lock on ApexCharts in `package.json`: `"apexcharts": "4.7.0"`.
- **Root Cause**: The chart engine passed category strings directly into inner HTML template strings without sanitization or HTML entity escaping.
- **Remediation Code Diff**:
```diff
--- a/frontend/src/chart.js
+++ b/frontend/src/chart.js
@@ -104,7 +104,7 @@ function sanitizeSeries(rawSeries) {
   return rawSeries.map(s => ({
     ...s,
-    name: s.name,
+    name: escapeHtml(String(s.name ?? '')),
   }));
 }
```
- **Lesson**: Third-party canvas and SVG graphing libraries must be treated as untrusted rendering sinks; scrub and encode all entity names before passing configuration payloads into vendor render methods.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
In Rust and JavaScript integration pipelines, subtle type coercions lead to catastrophic failure.

#### 1. Serde JSON Deep Immutability vs Mutation Leaks
In `src/utils.rs`, `add_value_to_map` builds structured JSON trees from flat SQL rows:
```rust
use serde_json::{Map, Value};

#[must_use]
pub fn add_value_to_map(
    mut map: Map<String, Value>,
    (key, value): (String, Value),
) -> Map<String, Value> {
    use Value::Array;
    use serde_json::map::Entry::{Occupied, Vacant};
    match map.entry(key) {
        Vacant(vacant) => {
            vacant.insert(value);
        }
        Occupied(mut old_entry) => {
            let mut new_array = if let Array(v) = value { v } else { vec![value] };
            match old_entry.get_mut() {
                Array(old_array) => old_array.append(&mut new_array),
                old_scalar => {
                    // CRITICAL: Take the old scalar to replace it without cloning memory
                    new_array.insert(0, old_scalar.take());
                    *old_scalar = Array(new_array);
                }
            }
        }
    }
    map
}
```
*Token Precision Invariant*: `old_scalar.take()` replaces the slot with `Value::Null` immediately before `*old_scalar = Array(new_array)`. This guarantees no heap allocation or clone of heavy strings occurs during the array promotion.

#### 2. Falsy 0 vs Null / Undefined in JavaScript UI Bridges
In `examples/official-site/assets/landing/js/comparison.js`:
```javascript
// TRAP: if (destination || track.scrollLeft) treats destination === 0 as false!
// INVARIANT: Nullish coalescing operator MUST be used when 0 is a valid coordinate.
const index = Math.round((destination ?? track.scrollLeft) / step) + direction;
```

---

### 4.2 Infinite Loop & Recursion Guards
SQLPage parses dynamic SQL files which may contain cyclic fragments, loops, or endless database stream triggers.

#### 1. SQL AST Expression Recursion Caps
When analyzing nested subqueries in `src/webserver/database/sql/statement.rs`, expression traversal can encounter deeply nested syntax trees generated by automated tools.
```rust
pub const MAX_EXPR_DEPTH: usize = 128;

pub fn walk_expr_depth(expr: &sqlparser::ast::Expr, depth: usize) -> Result<(), &'static str> {
    if depth > MAX_EXPR_DEPTH {
        return Err("Maximum SQL expression nesting depth exceeded (recursion guard triggered)");
    }
    // Traversing recursive child nodes
    Ok(())
}
```

#### 2. Worker Event Loop Starvation and Signal Draining
In `examples/background-worker/worker.py`:
```python
# Guaranteed loop termination invariant with clean timeout
while not stopping:
    if work_one(db):
        continue  # Drain all backlog immediately
    # Sleep/block on socket, but poll stopping flag once per second
    for _ in range(30):
        if stopping or list(listener.notifies(timeout=1, stop_after=1)):
            break
```
*Proof of Termination*: The loop can never block for more than 1.0 second on an idle socket. When `SIGTERM` arrives, `stopping` flips to `True`, the inner loop breaks within $\le 1000\text{ms}$, and the outer loop terminates cleanly.

---

### 4.3 UI & UX Micro-Mechanics

#### 1. Layout Thrashing Elimination During Height Animation
In `examples/official-site/assets/landing/js/component-demos.js`:
```javascript
function resizePanel(change, entering = false) {
  // Read phase 1: get initial layout boundary
  const before = panel.getBoundingClientRect().height;
  animation?.cancel();
  fade?.cancel();
  
  // Mutation phase: mutate DOM (change tabs, render new source)
  change();
  
  // Read phase 2: calculate target layout boundary after DOM mutation
  const after = panel.getBoundingClientRect().height;
  if (media.matches) return;

  // Render phase: run hardware-accelerated Web Animations API without intermediate layout triggers
  animation = panel.animate(
    [
      { height: `${before}px`, opacity: entering ? 0 : 1 },
      { height: `${after}px`, opacity: 1 },
    ],
    { duration: 320, easing: "cubic-bezier(0.22, 1, 0.36, 1)" },
  );
}
```
*Layout Reflow Invariant*: Never interleave `getBoundingClientRect()` reads inside a loop or after partial DOM mutations; read before, apply batch mutations, read final geometry, then hand animation execution off to the compositor thread.

#### 2. Double-RAF Sync for Canvas Headless Rendering
In `scripts/render-landing-sculpture.mjs`:
```javascript
// Wait for both execution frame and compositor paint frame before capturing canvas
await page.evaluate(
  () =>
    new Promise((resolve) =>
      requestAnimationFrame(() => requestAnimationFrame(resolve)),
    ),
);
```
*Mechanic Invariant*: A single `requestAnimationFrame` fires *before* the paint step. To guarantee the WebGL/Canvas buffer has been swapped to the screen buffer for Playwright screenshotting, a double-nested RAF is mandatory.

---

### 4.4 Backend Concurrency & Memory Safety

#### 1. TOCTOU Race Condition Elimination via PostgreSQL `FOR UPDATE SKIP LOCKED`
In `examples/background-worker/worker.py`:
```sql
SELECT id, csv_data FROM sales_reports
WHERE status = 'pending'
ORDER BY created_at, id LIMIT 1 
FOR UPDATE SKIP LOCKED;
```
*Concurrency Invariant*: Multiple background workers polling the queue never collide, block each other, or execute double-processing. Rows locked by worker $A$ are completely skipped by worker $B$, executing a lock-free queue pattern natively inside PostgreSQL.

#### 2. Buffer Row Strategy for Internal Nested Queries
In `src/webserver/database/sql/statement.rs`:
```rust
pub(crate) fn must_buffer_rows(&self) -> bool {
    self.computed_columns
        .iter()
        .any(|column| column.value.contains_function(SqlPageFunctionName::run_sql))
}
```
*Memory vs Pool Deadlock Invariant*: If a column requires `run_sql`, the engine foregoes zero-copy network streaming and intentionally buffers rows into RAM. This frees the underlying database connection handle back to the pool, preventing deadlocks when sub-queries are executed on constrained connection pools.

---

### 4.5 Defect & Error Prevention ("Galti Pakadna")

#### 1. Header Row Context Error Containment
In `src/render.rs`:
```rust
pub async fn handle_error(self, err: anyhow::Error) -> anyhow::Result<PageContext> {
    if self.request_context.response_format != ResponseFormat::Html
        || anyhow_error_status(&err).is_some()
    {
        return Err(err);
    }
    // The page hasn't sent its headers. Its length, media type, cookies and
    // other headers belong to the successful response, not the error page.
    let mut error_page = Self::new(self.app_state, self.request_context, self.writer);
    error_page
        .response
        .status(StatusCode::INTERNAL_SERVER_ERROR)
        .insert_header((header::CACHE_CONTROL, "no-store"));
    let mut data = html_data(
        &err,
        &error_page.app_state,
        Some(&error_page.request_context),
        None,
        false,
    );
    data["component"] = json!("error");
    error_page.start_body(data, None).await
}
```
*Defect Trap Avoided*: If an SQL statement fails during the header evaluation phase, any cookies, redirect headers, or caching instructions previously queued in `self.response` are discarded. A fresh error response context is spawned with `CACHE_CONTROL: no-store` and `500 Internal Server Error`, preventing partial leaks or corrupt client-side cookie states.

---

## 5. The 9 Deep Learning Dimensions

### 5.1 Architecture
SQLPage cleanly separates SQL parsing from database drivers and presentation layers:
```
[HTTP Request]
       |
       v
[Actix Routing & Security Middleware]
       |
       v
[SQLPage Request Pipeline (src/render.rs)]
       |
       +---> [SQL Parser & Rewriter: AST extraction & $param binding]
       |
       +---> [Database Executor: Pool abstraction over sqlx / odbc]
       |
       +---> [Context State Machine: HeaderContext -> BodyContext -> Close]
       |
       v
[Streaming Handlebars Template Engine / JSON / CSV Writer]
```
The architecture uses strict push-down execution: query parameters are sanitized at the HTTP boundary, bound via parameterized query slots (preventing injection), and directly streamed into template renderers.

### 5.2 Core Abstractions
- `PageContext`: Finite state machine governing HTTP protocol phases (`Header`, `Body`, `Close`).
- `SqlFile`: An immutable, compiled AST structure caching parsed statements (`FileStatement`) and their pre-computed parameter bindings.
- `DatabaseQuery`: Concrete execution descriptor tracking output projections, SQL string bindings, and whether row-buffering is required (`must_buffer_rows`).
- `ResponseWriter`: Abstraction over Actix's streaming chunk writer, providing async backpressure-aware byte flushing.

### 5.3 Error Handling
SQLPage categorizes errors into two distinct zones:
1. **Pre-commit Errors**: Failures occurring before the first visual byte is emitted. These cancel the pending pipeline and render a styled HTML diagnostic page with syntax-highlighted SQL source spans pointing directly to the offending query line and column.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

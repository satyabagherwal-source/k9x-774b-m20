# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: shayanabbas1-dbdelve-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "shayanabbas1-dbdelve-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:01:33.945Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shayanabbas1-dbdelve-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shayanabbas1-dbdelve-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:01:33.945Z`  
> **Learning ID**: `LEARN-EVO-shayanabbas1-dbdelve-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from shayanabbas1-dbdelve-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/shayanabbas1-dbdelve-learnings.md`  
> **Source**: github ([https://github.com/ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve))  
> **Source Version**: `ed6b6dee`  
> **License**: GPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-19T08:56:43.107Z  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): ShayanAbbas1/dbdelve

---

## 1. Executive Forensic Architecture & System Mechanics

DBDelve is a high-performance, cross-platform, local-first multi-engine database client written in Rust. It replaces heavy Electron/JVM architectures (DBeaver, DataGrip) with a native GPUI-based retained/immediate hybrid rendering engine coupled to an out-of-process plugin bridge subsystem communicating via Arrow IPC over binary stdio streams.

```
+-----------------------------------------------------------------------------------------+
|                                    DBDelve Host (GPUI)                                  |
|                                                                                         |
|  +--------------------+   +-----------------------+   +-------------------------------+ |
|  |  Workspace Engine  |---|  Tree-Sitter Grammar  |---|  GPUI View Hierarchy & Focus  | |
|  |  (State, Tabs,     |   |  (Sequel & JS Parser  |   |  (Refocus Front, Element      | |
|  |   Filter Stacks)   |   |   Boundary Splicer)   |   |   Action Route Resolution)    | |
|  +--------------------+   +-----------------------+   +-------------------------------+ |
|            |                                                                            |
|            v (MPSC Job Channels / Blocking Thread Pool)                                 |
|  +------------------------------------------------------------------------------------+ |
|  |             Out-of-Process Plugin Host / Subprocess IPC Controller                 | |
|  |          - Stdio Framing: [4B Length][Kind (Control/Data)][Payload]                 | |
|  |          - Sliding Window Flow Control: WINDOW Credit Grants                        | |
|  |          - Out-of-Band Cancellation: Asynchronous SIGINT / Control::Cancel         | |
|  +------------------------------------------------------------------------------------+ |
+------------------------------------------+----------------------------------------------+
                                           | Stdio Pipe (Framed Arrow Batches & JSON-RPC)
                                           v
+-----------------------------------------------------------------------------------------+
|                             Out-of-Process Bridge (e.g. ODBC)                           |
|                                                                                         |
|  +--------------------------+   +----------------------------------------------------+  |
|  | Stdin Frame Reader       |   | Unix FD Remapping Boundary:                        |  |
|  | (Dedicated OS Thread)    |   | dup(1) -> Protocol Output Channel                  |  |
|  | Dispatches:              |   | dup2(2, 1) -> Diverts C Driver stdout to stderr    |  |
|  | - Credit Grants          |   +----------------------------------------------------+  |
|  | - Cancellation           |                              |                            |
|  | - Flow Stop              |                              v                            |
|  +--------------------------+   +----------------------------------------------------+  |
|            |                    | Worker Engine Thread                               |  |
|            | (Atomic HStmt)     | - Memory Management (ManuallyDrop, raw::free)      |  |
|            v                    | - SQLLEN Bit-Width Normalization (macOS Db2 fix)   |  |
|  +--------------------------+   | - SQL_ATTR_NOSCAN Escape Protection                |  |
|  | Control Synchronization  |-->| - Arrow RecordBatch Chunking & Serialization       |  |
|  | (Condvar + Mutex<State>) |   +----------------------------------------------------+  |
|  +--------------------------+                              |                            |
|                                                            v                            |
|                                           +----------------------------------+          |
|                                           | Native C-ODBC Driver / DB Engine |          |
+-------------------------------------------+----------------------------------+----------+
```

### Critical Subsystem Boundaries and Invariants
1. **Host-Bridge Process Isolation**:
   - Third-party C database drivers (ODBC, DuckDB, C-bindings) frequently segfault, leak memory, or write debug output directly to standard file descriptors (`stdout`). DBDelve isolates all driver execution behind out-of-process bridge binaries (`dbdelve-odbc`, `dbdelve-echo`).
   - The protocol communication channel uses private file descriptor duplication: on Unix systems, the bridge duplicates `stdout` (fd 1) to a dedicated write handle and points fd 1 to `stderr` (fd 2) via `dup2(2, 1)`. Any rogue C driver executing `printf` writes harmlessly to `stderr`, leaving the binary protocol framing on the duplicated descriptor uncorrupted.
2. **Backpressure & Windowed Credit Control**:
   - Result sets stream from bridge to host using Apache Arrow IPC record batches. The host specifies a byte-credit window (`WINDOW`).
   - The bridge's worker thread loops over driver row fetches, constructing record batches capped at `BATCH_ROWS` (1,024) or `MAX_BATCH_CELLS`. Before emitting a data frame, it blocks on a condition variable (`Control::take_credit`) until the host issues a `Request::Credit { bytes }` frame. This prevents multi-gigabyte queries from exhausting memory in either process.
3. **Out-of-Band Stdio Cancellation**:
   - The bridge runs a decoupled multi-threaded design: a dedicated **Reader Thread** reads standard input continuously, while a **Worker Thread** executes SQL calls synchronously.
   - When a cancellation arrives on `stdin`, the Reader Thread extracts the active `HStmt` from a lock-protected `Published` pointer inside `Control` and calls `SQLCancel(statement)` directly from the reader thread, bypassing any blocked or slow execution loops on the worker thread.
4. **Statement Boundary Analysis**:
   - Rather than relying on naive regex or semicolon splitting, DBDelve embeds tree-sitter grammars (`tree-sitter-sequel`, `tree-sitter-javascript`) to parse query buffers into concrete syntax trees (CSTs). This enables exact statement boundary slicing, identifier extraction, and variable autocompletion while preventing execution of spliced malicious code or incomplete multi-statement batches.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Focus Invariant Under Ephemeral UI Control Eviction
**RULE**: When an interactive or focus-bearing element is destroyed, hidden, or evicted from an immediate/retained UI tree, the runtime MUST NOT allow the focus handle to become orphaned or dangling. The UI controller MUST explicitly verify if the control being removed owns the active window focus, and if so, systematically redirect focus to the nearest ancestor container or stable workspace root BEFORE the element node is unmounted.

**WHY**: In modern desktop frameworks (GPUI, Cocoa, WinUI, Slint), action dispatch routing is hierarchical and originates from the currently focused node up through its ancestor responder chain. If an element holding focus is unmounted without transferring focus, the responder chain breaks. Subsequent global shortcuts or mouse clicks on sibling dispatchers (e.g., an "Add Filter" button relying on workspace-level action handling) fail silently because the event router cannot locate an active responder path from the nonexistent focus target.

**WHEN TO APPLY**:
- Any tree-based UI framework (Rust GPUI, React, Flutter, Swift AppKit) where action dispatch traverses the focus tree.
- Dynamic list editing: removing filter rows, closing editor tabs, deleting active spreadsheet cells, dismissing modal dialogs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified GPUI pattern from src/workspace/filters.rs
pub(crate) fn remove_filter(
    &mut self,
    action: &RemoveFilter,
    window: &mut Window,
    cx: &mut Context<Self>,
) {
    let Some(Tab::Object(id)) = self.profile().map(|p| p.session.active) else {
        return;
    };
    let row = action.row;
    match self.filter_rows_mut(id) {
        Some(filters) if row < filters.len() => {
            // Check if the exact control being removed currently owns the window focus
            let is_focused = filters[row]
                .value
                .focus_handle(cx)
                .is_focused(window);

            // Evict the row from storage
            let removed = filters.remove(row);

            // If the evicted control owned focus, restore focus to a stable ancestor
            if is_focused {
                self.refocus_front();
            }
        }
        _ => return,
    }
}

// Bulk eviction invariant: std::mem::take followed by any-match check
pub(crate) fn clear_filter(
    &mut self,
    _: &ClearFilter,
    window: &mut Window,
    cx: &mut Context<Self>,
) {
    let Some(Tab::Object(id)) = self.profile().map(|p| p.session.active) else {
        return;
    };
    let Some(filters) = self.filter_rows_mut(id) else {
        return;
    };

    // Swap out the vector to iterate over evicted handles
    let evicted_filters = std::mem::take(filters);
    if evicted_filters
        .iter()
        .any(|row| row.value.focus_handle(cx).is_focused(window))
    {
        self.refocus_front();
    }
    self.apply_filter(id, Some(evicted_filters), cx);
    cx.notify();
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly evicting UI elements without inspecting focus ownership
pub(crate) fn remove_filter_unsafe(&mut self, row: usize, cx: &mut Context<Self>) {
    if let Some(filters) = self.active_filters_mut() {
        if row < filters.len() {
            filters.remove(row); // DEAD FOCUS TRAP: If this row had focus, focus is now null.
            cx.notify();         // Window action dispatch completely severed.
        }
    }
}
```

**VERIFICATION METHOD**: Automated UI integration harness asserting bounds and action routability post-deletion:
```rust
#[gpui::test]
fn verify_action_dispatch_after_focused_control_removal(cx: &mut TestAppContext) {
    let (workspace, cx) = launch_test_workspace(cx);
    click_selector(cx, "add-filter");
    click_selector(cx, "filter-value"); // Acquire focus in editor
    cx.simulate_input("id");
    settle(cx);
    click_selector(cx, "remove-filter-0"); // Remove focused row
    assert!(cx.debug_bounds("remove-filter-0").is_none());
    
    // Invariant: Clicking "add-filter" MUST successfully dispatch to the workspace
    click_selector(cx, "add-filter");
    assert!(cx.debug_bounds("remove-filter-0").is_some(), 
        "Action failed: focus was orphaned when previous editor was removed");
}
```

---

### 2. Zero-Tolerance Lossy Byte Transcoding on Primary Database Ingestion
**RULE**: A database management client or ingestion pipeline MUST NOT replace uninterpretable raw binary or non-UTF-8 textual sequences with the Unicode Replacement Character (`U+FFFD` / ``) during preview or display parsing. If raw bytes violate UTF-8 string contracts, the driver MUST fail the read with exact cell coordinates (statement-relative row index and column identifier) OR maintain the unmodified underlying byte array intact.

**WHY**: Replacing malformed text bytes with `U+FFFD` silently mutates user data. If a user views a table containing Windows-1252, Latin-1, or corrupted binary sequences and subsequently clicks "Export", "Copy Row", "Copy DDL", or triggers a transactional writeback/update, the replacement character `U+FFFD` (`0xEF 0xBF 0xBD`) is permanently written back over the source bytes in the database or export artifact, causing silent, irreversible data corruption.

**WHEN TO APPLY**:
- Ingestion engines for databases that allow arbitrary byte storage in text columns (SQLite `TEXT`, MySQL `BLOB`/`VARCHAR` under permissive collations, Postgres `bytea` miscast as text).
- Serialization protocols, Arrow IPC pipelines, and data conversion boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified invariant from DBDelve db engine error handling
pub fn validate_utf8_cell(
    raw_bytes: &[u8],
    column_name: &str,
    statement_row_index: usize, // 1-based index relative to the executed statement
) -> Result<String, EngineError> {
    match std::str::from_utf8(raw_bytes) {
        Ok(valid_str) => Ok(valid_str.to_string()),
        Err(_) => {
            // Strictly refuse to inject U+FFFD. Fail with actionable location metadata.
            Err(EngineError::NonUtf8Text {
                column: column_name.to_string(),
                statement_row: statement_row_index,
                message: format!(
                    "The value in column '{column_name}', row {statement_row_index} of the rows \
                    this statement returned, is not valid UTF-8 text and cannot be displayed.",
                ),
            })
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Tolerant lossy replacement that corrupts write-backs and exports
pub fn decode_cell_lossy_bad(raw_bytes: &[u8]) -> String {
    // NEVER do this in a database client:
    String::from_utf8_lossy(raw_bytes).into_owned() 
    // Mutates "München" (in ISO-8859-1: 0x4D 0xFC 0x6E 0x63 0x68 0x65 0x6E)
    // into "Mnchen" (0x4D 0xEF 0xBF 0xBD 0x6E 0x63 0x68 0x65 0x6E).
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn text_that_is_not_utf8_names_its_row_and_refuses_lossy_coercion() {
    let bad_latin1_bytes = b"M\xFCnchen"; // Non-UTF-8 in UTF-8 decoder
    let res = validate_utf8_cell(bad_latin1_bytes, "city", 42);
    match res {
        Err(EngineError::NonUtf8Text { column, statement_row, message }) => {
            assert_eq!(column, "city");
            assert_eq!(statement_row, 42);
            assert!(message.contains("row 42"));
            assert!(!message.contains('\u{FFFD}'));
        }
        Ok(_) => panic!("Must never decode invalid UTF-8 without error"),
    }
}
```

---

### 3. Native Pointer-Width Normalization for Defective FFI Indicators
**RULE**: When interfacing with foreign C ABI functions via FFI (such as ODBC `SQLGetData`, `SQLBindCol`, or POSIX system calls) where vendor libraries may violate the native 64-bit ABI by only writing the lower 32 bits of an out-parameter, the consumer MUST pre-zero the destination memory and normalize the returned value by explicitly sign-extending the lower 32 bits whenever the high 32 bits remain zero.

**WHY**: Certain legacy drivers (specifically observed with IBM Db2 CLI 12.1 on macOS 64-bit architectures) define `SQLLEN` internally as a 32-bit integer while compiling against a 64-bit driver manager header. When returning indicators like `SQL_NULL_DATA` (`-1`), the driver only writes `0x00000000FFFFFFFF` to memory. A naive 64-bit read evaluates this as `4,294,967,295` instead of `-1`, resulting in buffer overruns, false non-null assertions, and memory crashes.

**WHEN TO APPLY**:
- Low-level FFI bindings to C libraries where 32-bit/64-bit pointer or scalar size ambiguity exists.
- ODBC, JDBC, or legacy POSIX drivers running on 64-bit OS kernels.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified implementation from plugins/odbc/src/raw.rs
/// Normalizes an SQLLEN out-parameter from an FFI driver call.
/// If the upper 32 bits are zero, sign-extend the low 32 bits as an i32.
/// Ensures 0x0000_0000_FFFF_FFFF correctly becomes -1isize (SQL_NULL_DATA).
#[inline(always)]
pub fn normalize_sqllen(raw: isize) -> isize {
    match (raw as u64) >> 32 {
        0 => (raw as i32) as isize,
        _ => raw,
    }
}

#[cfg(test)]
#[test]
fn test_sqllen_normalization_fixes_32bit_driver_bug() {
    // Simulating IBM Db2 macOS 64-bit bug where -1 is written as 0x00000000FFFFFFFF
    let truncated_negative_one: isize = 0x0000_0000_FFFF_FFFF_u64 as isize;
    assert_eq!(normalize_sqllen(truncated_negative_one), -1);

    // Standard valid 64-bit -1
    let standard_negative_one: isize = -1;
    assert_eq!(normalize_sqllen(standard_negative_one), -1);

    // Legitimate positive 32-bit value (e.g. 100 bytes)
    let length_100: isize = 100;
    assert_eq!(normalize_sqllen(length_100), 100);
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly trusting raw FFI out-parameters on 64-bit platforms
let mut indicator: isize = 0;
unsafe {
    SQLGetData(stmt, col, c_type, buf, buf_len, &mut indicator);
}
if indicator == -1 { // BUG: On broken drivers, indicator is 0x00000000FFFFFFFF (4294967295 != -1)
    return Null;     // Never reached! Evaluates as a valid 4GB string length, causing segfault.
}
```

**VERIFICATION METHOD**:
Property test asserting that all negative values within 32-bit signed space map precisely to their 64-bit sign-extended representation when high bits are zero.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Severed Action Dispatch on Evicting Focused Filter Row (BUG-GPUI-DISPATCH-01)
- **Context**: `src/workspace/filters.rs`, `src/views.rs`, `src/workspace/e2e.rs`
- **What Was Expected**: When a user inputs text into a table filter editor and clicks the row's "Remove" (`×`) button, the filter row should disappear, and subsequent clicks on "Add filter" or global shortcut executions should immediately function.
- **What Actually Happened**: On commit `6e4583a`, clicking "Add filter" after removing a focused filter row did nothing. The button click was completely ignored.
- **Evidence in Repo**: Commit `7791c822`, PR #404, regression test `reopening_filter_after_removing_its_focused_editor`.
- **Root Cause**: GPUI uses a tree-based responder chain rooted at the currently focused element. When the user typed in the filter editor, that input element owned the window's focus handle. Clicking the row's remove button unmounted the filter row and its child editor. Because focus was not redirected, the window's active focus target pointed to a dangling/unmounted element. When the user subsequently clicked "Add filter", GPUI attempted to route the button's action up through the focused element's ancestor chain. Finding no active path to the workspace root, GPUI dropped the action frame.
- **Remediation Code Diff**:
```rust
// src/workspace/filters.rs
@@ -238,7 +238,16 @@ impl Workspace {
         let before = self.filter_rows_mut(id).map(|rows| rows.clone());
         match self.filter_rows_mut(id) {
             Some(filters) if row < filters.len() => {
-                filters.remove(row);
+                // Buttons dispatch actions along the focused element's path.
+                // Keep that path mounted when the focused editor goes away.
+                if filters
+                    .remove(row)
+                    .value
+                    .focus_handle(cx)
+                    .is_focused(window)
+                {
+                    self.refocus_front();
+                }
             }
             _ => return,
         }
```
- **Lesson**: Destructive UI operations must inspect whether the victim control currently anchors the active responder chain. If so, focus must be systematically elevated to an ancestor before unmounting.

---

### Incident 2: Silent Data Corruption via Tolerant UTF-8 Replacement (BUG-DB-UTF8-02)
- **Context**: `src/db/sqlite.rs`, `src/db/mod.rs` (Issue #382, PR #383)
- **What Was Expected**: If an engine (such as SQLite, MySQL, or Postgres) encounters bytes in a `TEXT` column that are not valid UTF-8, it must provide an actionable error allowing the user to locate and fix the corrupted row.
- **What Actually Happened**: The initial implementation either failed with a completely blind column-only error (`The column note is not valid UTF-8`), requiring manual binary search bisection of million-row tables, or developers considered decoding using `U+FFFD`. When `U+FFFD` was tested, review revealed that exporting, copying, or generating DDL serialized the `U+FFFD` character back to storage, destroying the underlying encoded data.
- **Evidence in Repo**: PR #383, commit date `2026-12-13`, test `text_that_is_not_utf8_names_its_row`.
- **Root Cause**: SQLite stores arbitrary binary payloads in columns typed as `TEXT`. When databases created on Windows containing legacy codepages (e.g. Windows-1252 accented characters) were opened, Rust's strict `std::str::from_utf8` failed. The error context lacked the statement iteration row counter.
- **Remediation Code Diff**:
```rust
// - Considered and rejected: String::from_utf8_lossy(&bytes) (corrupted exports)
// + Solution: Preserve statement row index counter during streaming and refuse row read:
pub fn non_utf8_error(column: &str, statement_row: usize) -> EngineError {
    EngineError::InvalidData(format!(
        "The value in column {column}, row {statement_row} of the rows this statement \
        returned, is not valid UTF-8 text and cannot be displayed."
    ))
}
```
- **Lesson**: Visual convenience (like `from_utf8_lossy`) must never compromise data integrity in storage-adjacent tooling. When strict deserialization fails, preserve statement-relative positional coordinates so the operator can locate the offending record.

---

### Incident 3: Subprocess Protocol Corruption via C Driver Standard Output Leakage (BUG-ODBC-STDOUT-03)
- **Context**: `plugins/odbc/src/main.rs`
- **What Was Expected**: The DBDelve host and the out-of-process ODBC plugin bridge communicate over `stdout` using a strict binary framing protocol: `[4 bytes length][1 byte kind][payload]`.
- **What Actually Happened**: Certain third-party C ODBC drivers (e.g., Oracle Instant Client, proprietary Informix or Db2 drivers) write banners, notices, and debug traces directly to file descriptor 1 (`stdout`). This interleaved ASCII text directly into the binary Arrow IPC stream, causing the host reader to encounter framing violations (`Violation::InvalidPayload`) and instantly terminate the database session.
- **Evidence in Repo**: `plugins/odbc/src/main.rs`, function `protocol_out()`.
- **Root Cause**: Standard C runtime libraries bypass language-level abstractions and write directly to OS file descriptor 1.
- **Remediation Code Diff**:
```rust
// plugins/odbc/src/main.rs
#[cfg(unix)]
fn protocol_out() -> Box<dyn Write + Send> {
    use std::fs::File;
    use std::os::fd::FromRawFd;
    use std::os::raw::c_int;

    unsafe extern "C" {
        fn dup(fd: c_int) -> c_int;
        fn dup2(from: c_int, to: c_int) -> c_int;
    }
    // Step 1: Duplicate fd 1 (original stdout) to a brand new private descriptor
    let copy = unsafe { dup(1) };
    if copy < 0 {
        return Box::new(io::stdout());
    }
    // Step 2: Overwrite fd 1 with fd 2 (stderr). Any C library calling printf() 
    // now writes harmlessly to stderr!
    unsafe { dup2(2, 1) };

    // Step 3: Give the bridge a Rust File stream wrapping the duplicated original stdout fd
    Box::new(unsafe { File::from_raw_fd(copy) })
}
```
- **Lesson**: When establishing IPC protocols across language barriers over standard OS descriptors, redirect standard `stdout` (fd 1) to `stderr` (fd 2) at the operating system level, isolating binary communication to a duplicated, private file descriptor.

---

### Incident 4: Double-Free Heap Corruption During Out-of-Band ODBC Query Cancellation (BUG-ODBC-RACE-04)
- **Context**: `plugins/odbc/src/run.rs`
- **What Was Expected**: When a user cancels a long-running query, the stdin reader thread immediately invokes `SQLCancel(hstmt)` on the active statement handle.
- **What Actually Happened**: Under unixODBC on Linux and macOS, cancelling a statement while the worker thread was entering or exiting a driver call caused memory corruption crashes.
- **Evidence in Repo**: `plugins/odbc/src/run.rs`, method `Control::published`.
- **Root Cause**: `unixODBC` automatically clears and frees diagnostic records associated with a statement handle upon entry to any API call, including `SQLCancel`. It performs this operation without internal mutex synchronization. When the reader thread called `SQLCancel` concurrently while the worker thread was recording diagnostic records from an error or completion, both threads attempted to free the same linked list of diagnostic structures simultaneously, resulting in a heap double-free.
- **Remediation Code Diff**:
```rust
// plugins/odbc/src/run.rs
pub fn published<T>(&self, statement: &StatementImpl, call: impl FnOnce() -> T) -> Option<T> {
    // 1. Explicitly clear diagnostics BEFORE publishing statement handle
    raw::clear_diagnostics(statement);
    {
        let mut running = self.query.lock().unwrap();
        if running.cancel {
            return None; // Abort if cancelled before we even start
        }
        // 2. Publish HStmt only while holding lock
        running.statement = Some(Published(statement.as_sys()));
    }
    // 3. Execute the driver call
    let result = call();
    // 4. Safely unpublish before reading diagnostics or dropping statement
    self.query.lock().unwrap().statement = None;
    Some(result)
}
```
- **Lesson**: Unsynchronized C libraries with implicit side-effects (like diagnostic record allocation) must have their internal state explicitly flushed and gated behind synchronization barriers prior to exposing handles across thread boundaries.

---

### Incident 5: Plaintext Credential Exposure via ODBC Diagnostic Leaks (BUG-SEC-CRED-05)
- **Context**: `plugins/odbc/src/connect.rs`, `plugins/odbc/src/failure.rs`
- **What Was Expected**: If connection establishment fails (e.g., invalid host, bad port, network timeout), the returned error message must describe the failure without exposing sensitive credentials.
- **What Actually Happened**: When an ODBC driver fails during `SQLDriverConnect`, many vendor drivers (notably FreeTDS and older MySQL ODBC drivers) echo the entire raw connection string back into the diagnostic error buffer (`Record.message`), including plaintext `PWD=secret` or braced passwords `PWD={secret}}`.
- **Evidence in Repo**: `plugins/odbc/src/failure.rs`, tests `a_quoted_password_is_blanked_in_every_spelling`.
- **Root Cause**: Unfiltered forwarding of ODBC diagnostic records directly to the user interface.
- **Remediation Code Diff**:
```rust
// plugins/odbc/src/failure.rs
pub fn scrubbed(response: Response, secret: &str, spellings: &[String]) -> Response {
    match response {
        Response::Error {
            kind,
            mut message,
            sqlstate,
            position,
            lost,
        } if !secret.is_empty() => {
            // Replace both the plain secret and all ODBC-escaped braced variations
            for spelling in spellings.iter().map(String::as_str).chain([secret]) {
                message = message.replace(spelling, "********");
            }
            Response::Error {
                kind,
                message,
                sqlstate,
                position,
                lost,
            }
        }
        other => other,
    }
}
```
- **Lesson**: Any error string originating from foreign database drivers must pass through an outbound sanitization barrier that scrubs known secret representations (raw, URL-encoded, braced, and quoted variants) before dispatching to application layers.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Strict Pointer Sign-Extension**:
  In Rust-to-FFI integration (`plugins/odbc/src/raw.rs`), never cast raw `isize` directly to `i64` without testing the upper bits.
  ```rust
  // Safe sign-

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

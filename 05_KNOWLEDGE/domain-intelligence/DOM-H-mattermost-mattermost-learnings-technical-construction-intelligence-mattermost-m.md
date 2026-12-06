# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: mattermost-mattermost-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:02:11.461Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:02:11.461Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mattermost-mattermost-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mattermost-mattermost-learnings.md`  
> **Source**: github ([https://github.com/mattermost/mattermost](https://github.com/mattermost/mattermost))  
> **Source Version**: `76bbbec2`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-06T09:56:29.713Z  
> **Learning ID**: `learn-github-mattermost-mattermost`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): mattermost/mattermost

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
Mattermost is an enterprise-scale, real-time collaboration engine designed to run as a single compiled binary (Go) orchestrating high-concurrency state across relational databases (PostgreSQL/MySQL), search clusters (Elasticsearch/OpenSearch), distributed caches (Redis), object stores (S3/MinIO/Local), and heterogeneous client surfaces (React webapp, React Native mobile, Electron desktop). It solves the problem of high-throughput transactional messaging, deterministic role- and attribute-based access control (RBAC/ABAC), compliance auditing, and fail-safe plugin extension under strict enterprise latency and security constraints.

```
                      +-------------------------------------------------------+
                      |         Mattermost Ingress & Routing (APIv4)          |
                      |  Session Auth | Rate Limiter | RBAC/ABAC Policy Guard |
                      +-------------------------------------------------------+
                                                  |
                    +-----------------------------+-----------------------------+
                    |                                                           |
                    v                                                           v
       +-------------------------+                                 +-------------------------+
       |   Channel & Post Core   |                                 |   Extension Subsystem   |
       |  Validation & Sanitizer |                                 |  Guarded RPC Interceptor|
       +-------------------------+                                 +-------------------------+
                    |                                                           |
                    |----> [Phase A: Fan-Out Fail-Open Hooks]                   |
                    |----> [Phase B: Deterministic Fail-Closed Guard Hooks] <---|
                    |
                    v
       +-----------------------------------------------------------------------+
       |                        Application Service Layer                      |
       |    +-------------------------------------------------------------+    |
       |    |                  Platform & Engine Services                 |    |
       |    |   SearchEngineWatcher (Single-Goroutine State Machine)      |    |
       |    |   Audit Pipeline (Guaranteed Deferred Event Journaling)     |    |
       |    |   Media Engine (Direct-Buffer In-Place Alpha Blending)      |    |
       |    +-------------------------------------------------------------+    |
       +-----------------------------------------------------------------------+
                    |                                            |
                    v                                            v
       +-------------------------+                  +-------------------------+
       |   Relational Store      |                  |   Search & Index Engine |
       | (PostgreSQL / MySQL)    |                  | (Elasticsearch / Bleve) |
       +-------------------------+                  +-------------------------+
```

### Architectural Boundaries & State Ownership
1. **API Routing & Context Ingress (`server/channels/api4`)**:
   - Every request is mapped through `Context` which wraps an `AppContext`, enforcing session token validation, audit tracking (`c.MakeAuditRecord`), and uniform error rendering via `model.AppError`.
   - Distinct boundary separation exists between HTTP-authenticated sessions (`api.APISessionRequired`) and daemon-level local sockets (`api.APILocal`).
2. **Channel & Post Core Engine (`server/channels/app`)**:
   - Enforces layered access: Channel Write Access $\rightarrow$ Post Creation RBAC $\rightarrow$ Hardened Mode Checks $\rightarrow$ Post Priority Rules $\rightarrow$ ABAC Action Policies (`AccessControlPolicyActionCreateBurnOnReadPost`, `AccessControlPolicyActionUploadFileAttachment`).
   - Owns metadata immutability: incoming user payloads are sanitized before entity persistence, and properties are pre-validated before any plugin can inspect or modify them.
3. **Guarded Plugin Dispatch Subsystem (`server/channels/app/guarded_hooks.go`)**:
   - Implements a strict two-phase dispatch. Phase A executes unconstrained hooks fail-open; Phase B iterates over deterministic, lexicographically sorted guard claimants fail-closed.
   - Enforces metadata restoration (`restorePriorityAndValues`): plugins that rewrite posts are prevented from tampering with system-controlled priority and property values.
4. **Engine Lifecycle & Platform Supervision (`server/channels/app/platform`)**:
   - Eliminates concurrency races by delegating third-party driver states (e.g., Elasticsearch) to dedicated, single-goroutine state machines (`searchEngineWatcher`). External callers signal the state machine via bounded non-blocking channels and atomic compare-and-swap flags.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Two-Phase Pre-Validation Before Destructive Replacement
**RULE**:
When an entity update is executed by creating a replacement and soft/hard-deleting the predecessor, the incoming patch MUST be fully validated and sanitized BEFORE the predecessor is deleted or modified. Furthermore, store-level validation errors MUST be unwrapped and mapped directly to client errors (HTTP 400 Bad Request) rather than wrapped as generic internal errors (HTTP 500 Internal Server Error).

**WHY**:
In asynchronous or non-transactional storage layers, executing `Delete(predecessorId)` prior to `Validate(patch)` or `Save(replacement)` creates an unrecoverable data loss state: if validation fails, the predecessor is already deleted, resulting in permanent destruction of user data caused solely by an invalid edit payload. Wrapping store validation errors in generic 500s hides the defect from client interfaces and triggers spurious alerting.

**WHEN TO APPLY**:
Apply in any update/patch workflow where ownership transfer, immutable audit records, or storage constraints require a delete-and-insert mutation pattern (e.g., entity bookmarks, token rotation, re-keyed secrets).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// server/channels/app/channel_bookmark.go
func (a *App) UpdateChannelBookmark(rctx request.CTX, updateBookmark *model.ChannelBookmarkWithFileInfo) (*model.ChannelBookmarkWithFileInfo, *model.AppError) {
    // 1. Fetch predecessor
    existingBookmark, ebErr := a.Srv().Store().ChannelBookmark().Get(updateBookmark.Id, false)
    if ebErr != nil {
        return nil, model.NewAppError("UpdateChannelBookmark", "app.channel.bookmark.get_existing.app_err", nil, "", http.StatusNotFound).Wrap(ebErr)
    }

    // 2. Pre-process and validate replacement BEFORE touching existing record
    updateBookmark.PreUpdate()
    if appErr := updateBookmark.IsValid(); appErr != nil {
        return nil, appErr // Return 400 Bad Request immediately; predecessor remains intact
    }

    // 3. Perform destructive operation only after replacement validity is proven
    existingBookmark.DeleteAt = model.GetMillis()
    if err := a.Srv().Store().ChannelBookmark().Delete(updateBookmark.Id, false); err != nil {
        return nil, model.NewAppError("UpdateChannelBookmark", "app.channel.bookmark.delete.app_error", nil, "", http.StatusInternalServerError).Wrap(err)
    }

    // 4. Persist replacement with typed error unwrapping
    bookmark, err := a.Srv().Store().ChannelBookmark().Save(updateBookmark.ChannelBookmark, true)
    if err != nil {
        if appErr, ok := errors.AsType[*model.AppError](err); ok {
            return nil, appErr // Preserve 400 validation status from store layer
        }
        return nil, model.NewAppError("UpdateChannelBookmark", "app.channel.bookmark.save.app_error", nil, "", http.StatusInternalServerError).Wrap(err)
    }
    return bookmark, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Deleting prior to validation results in silent data loss on validation rejection
func (a *App) InsecureUpdate(updateBookmark *model.ChannelBookmark) error {
    // BUG: Predecessor destroyed before validation of input
    _ = a.Store().Delete(updateBookmark.Id)
    
    if err := updateBookmark.IsValid(); err != nil {
        return err // Original item is now permanently deleted from database!
    }
    return a.Store().Save(updateBookmark)
}
```

**VERIFICATION METHOD**:
Enforce via unit tests that inject an invalid display name (e.g., >64 runes) into an existing entity update call and assert:
1. Response HTTP status equals `http.StatusBadRequest` (400), not `http.StatusInternalServerError` (500).
2. Querying the store verifies the original record exists unchanged with its initial attributes.

---

### 2. Guarded Hook Dispatch with Deterministic Fail-Closed Ordering
**RULE**:
When dispatching security-critical extension hooks across untrusted or third-party plugins, the execution engine MUST execute non-guard plugins first in a fail-open loop, followed by guard plugins in lexicographically sorted `PluginId` order. If any guard plugin is inactive, uninitialized, or encounters an RPC/transport error, the dispatch MUST fail-closed (aborting the parent operation and returning HTTP 503). In contrast, if a guard plugin simply does not implement the optional hook method, it MUST allow-by-default.

**WHY**:
Plugins modifying or authorizing critical data (such as compliance firewalls, data loss prevention, or e-discovery interceptors) must not be bypassed if their hosting process crashes or is deactivated. An unordered map iteration introduces non-deterministic mutation ordering across server clusters. RPC failures must never allow a post through unnoticed.

**WHEN TO APPLY**:
Extensible plugin architectures, webhooks with policy interception, event mediation pipelines, and API gateways supporting dynamic claimant hooks.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// server/channels/app/guarded_hooks.go
func (a *App) runGuardedMessageWillBePosted(rctx request.CTX, post *model.Post) (*model.Post, []string, *model.AppError) {
    guards, rejectErr := a.resolveGuards(rctx, post.ChannelId, "createPost")
    if rejectErr != nil {
        return nil, nil, rejectErr // Fail-closed: plugin inactive or plugin system disabled
    }

    var metadata *model.PostMetadata
    if post.Metadata != nil {
        metadata = post.Metadata.Copy() // Deep copy original system properties
    }

    var deliveredPluginIDs []string

    // Phase A: Fan-out to non-guard plugins (fail-open)
    var rejectionError *model.AppError
    pCtx := pluginContext(rctx)
    a.ch.RunMultiHookExcluding(pluginIDsOf(guards), func(hooks plugin.Hooks, manifest *model.Manifest) bool {
        replacementPost, rejectionReason := hooks.MessageWillBePosted(pCtx, post.ForPlugin())
        if manifest != nil {
            deliveredPluginIDs = append(deliveredPluginIDs, manifest.Id)
        }
        if rejectionReason != "" {
            rejectionError = model.NewAppError("createPost", rejectionReason, nil, "", http.StatusBadRequest)
            return false // Stop iteration on rejection
        }
        if replacementPost != nil {
            post = replacementPost
            restorePriorityAndValues(post, metadata) // Enforce immutability of system metadata
        }
        return true
    }, plugin.MessageWillBePostedID)

    if rejectionError != nil {
        return nil, nil, rejectionError
    }

    // Phase B: Iterate sorted guard claimants (fail-closed on RPC failure)
    for _, g := range guards {
        hooks, err := a.Channels().HooksForPluginWithRPCErr(g.PluginId)
        if err != nil {
            return nil, nil, logAndErrPluginInactive(rctx, post.ChannelId, []string{g.PluginId}, "CreatePost")
        }
        
        replacement, reason, rpcErr := hooks.MessageWillBePostedWithRPCErr(pCtx, post.ForPlugin())
        if rpcErr != nil {
            // Transport failed; fail-closed immediately to prevent uninspected message leak
            return nil, nil, appErrHookFailed(g.PluginId, "CreatePost", rpcErr)
        }
        if reason != "" {
            return nil, nil, model.NewAppError("createPost", reason, nil, "", http.StatusBadRequest)
        }
        if replacement != nil {
            post = replacement
            restorePriorityAndValues(post, metadata)
        }
        deliveredPluginIDs = append(deliveredPluginIDs, g.PluginId)
    }

    return post, deliveredPluginIDs, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Iterating over map keys without sorting and treating RPC failures as warnings
for pluginID, hook := range pluginMap {
    res, err := hook.MessageWillBePosted(post)
    if err != nil {
        logger.Warn("Plugin failed, skipping", err) // CRITICAL SECURITY HOLE: DLP guard bypassed on crash!
        continue
    }
}
```

**VERIFICATION METHOD**:
Test with a mock plugin that crashes the RPC transport channel during `MessageWillBePostedWithRPCErr`. Assert that `runGuardedMessageWillBePosted` immediately halts further processing, does NOT save the post, and returns `http.StatusServiceUnavailable`.

---

### 3. Single-Goroutine State Machine with Bounded Non-Blocking Signaling
**RULE**:
Long-running platform service lifecycles (connect, health-check, exponential backoff, park, disconnect) MUST be managed by a single dedicated background goroutine. All state transitions, timers, and external restart triggers MUST be funneled into that goroutine via atomic flags and bounded non-blocking notification channels (`make(chan struct{}, 1)`). Public helper methods MUST never mutate driver state directly.

**WHY**:
Concurrent goroutines calling `Start()`, `Stop()`, and `UpdateConfig()` directly on underlying drivers (e.g., Elasticsearch, LDAP, Microservices) trigger Time-Of-Check to Time-Of-Use (TOCTOU) race conditions, deadlocks in network clients, and leaked goroutines with runaway reconnection timers.

**WHEN TO APPLY**:
Subsystems maintaining stateful TCP/HTTP client connections requiring automatic reconnection, backoff, and runtime re-configuration.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// server/channels/app/platform/searchengine_watcher.go
type searchEngineWatcher struct {
    ps           *PlatformService
    engine       searchengine.SearchEngineInterface
    mu           sync.Mutex
    cancel       context.CancelFunc
    done         chan struct{}
    notifyCh     chan struct{} // buffered(1), non-blocking wake signal
    forceRestart int32         // atomic: 1 = stop engine before next evaluation
}

func (w *searchEngineWatcher) reevaluate() {
    if w == nil {
        return
    }
    w.mu.Lock()
    ch := w.notifyCh
    w.mu.Unlock()

    if ch != nil {
        select {
        case ch <- struct{}{}: // Non-blocking write: if channel full, signal already pending
        default:
        }
    }
}

func (w *searchEngineWatcher) requestRestart() {
    if w == nil {
        return
    }
    atomic.StoreInt32(&w.forceRestart, 1)
    w.reevaluate()
}

func (w *searchEngineWatcher) run(ctx context.Context, notifyCh <-chan struct{}) {
    // Entire state machine runs synchronously here: no mutexes required during evaluation
    s := &watcherLoopState{backoff: searchEngineRetryInitial}
    timer := time.NewTimer(0)
    defer timer.Stop()

    for {
        if !w.waitForEvent(ctx, timer, notifyCh, s) {
            return
        }
        w.applyForceRestart() // Handles atomic flag safely inside the manager goroutine
        if w.parkIfDisabled(timer) {
            continue
        }
        if w.startIfInactive(ctx, timer, s) {
            continue
        }
        w.healthCheck(rctx, timer, s)
    }
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Mutating state directly across arbitrary goroutines creates races
func (ps *PlatformService) UpdateESConfig(newCfg *model.Config) {
    go func() {
        // Race: Another thread could call Stop() while Start() is half-way through handshaking
        ps.SearchEngine.ElasticsearchEngine.Stop()
        ps.SearchEngine.ElasticsearchEngine.Start()
    }()
}
```

**VERIFICATION METHOD**:
Run the Go race detector (`go test -race ./server/channels/app/platform/...`) while simulating 100 concurrent calls to `SearchEngineConnectionTested`, `requestRestart`, and `StopSearchEngine`. The test must complete with 0 data races reported.

---

## 3. Forensic Real Incidents & Production Patches (Incidents 1 to 5+)

### Incident 1: Nil/Empty Slice Index Panic in Markdown Info String Decoder (BUG-MD-01)
- **Context**: Markdown fenced code block rendering engine (`server/public/shared/markdown/html.go`).
- **What Was Expected**: Fenced code blocks with custom language info strings (e.g., ````go`) or HTML entity encoded strings should render either `<code class="language-xyz">` or standard `<pre><code>`.
- **What Actually Happened**: When Markdown contained an HTML-encoded whitespace entity as the info string (such as ````&#x20;\n````), the entity was decoded into a non-empty string with length > 0. The code checked `if info := v.Info(); info != ""`, executed `strings.Fields(info)[0]`, and immediately panicked at runtime because `strings.Fields` splits whitespace-only strings into an empty slice `[]` (length 0).
- **Evidence in Repo**: Commit `4afdd490`, PR #39313, Issue #39098.
- **Root Cause**: False assumption that `str != ""` implies `len(strings.Fields(str)) > 0`. Because `&#x20;` decodes into a standard space `' '`, `info != ""` evaluates to true, but token splitting returns zero tokens. Direct zero-indexing `[0]` triggered a fatal out-of-bounds index panic.
- **Remediation Code Diff**:
```go
// server/public/shared/markdown/html.go
 	case *FencedCode:
-		if info := v.Info(); info != "" {
-			language := strings.Fields(info)[0]
-			resultSb.WriteString(`<pre><code class="language-` + htmlEscaper.Replace(language) + `">`)
+		// Info() is entity-decoded, so it can be non-empty but still contain only whitespace (e.g. "&#x20;")
+		if fields := strings.Fields(v.Info()); len(fields) > 0 {
+			resultSb.WriteString(`<pre><code class="language-` + htmlEscaper.Replace(fields[0]) + `">`)
 		} else {
 			resultSb.WriteString("<pre><code>")
 		}
```
- **Lesson**: Never check string emptiness (`!= ""`) as a precondition for slice indexing after tokenization functions (`strings.Fields`, `strings.Split`). Always inspect `len(fields) > 0` directly.

---

### Incident 2: Premature Entity Deletion & Character Counting Inconsistency in Channel Bookmarks (BUG-BM-02)
- **Context**: Channel Bookmark Management (`server/channels/app/channel_bookmark.go`, `server/public/model/channel_bookmark.go`, webapp modal).
- **What Was Expected**: When editing another user's bookmark, entering an invalid display name (>64 runes) should be rejected with HTTP 400 without mutating storage, and client auto-filled links must truncate cleanly without exceeding limits.
- **What Actually Happened**:
  1. The server deleted the original bookmark before validating the patch replacement: an invalid edit resulted in unrecoverable bookmark loss.
  2. The server threw HTTP 500 instead of 400 because store validation errors were wrapped blindly.
  3. The webapp UI truncated links visually to 64 characters but submitted the un-truncated raw URL string, causing server-side validation rejections.
  4. Byte-slicing strings in JS caused multi-byte Unicode characters (e.g., emojis) to split across surrogate pairs.
- **Evidence in Repo**: Commit `5ce5eb3a`, Ticket MM-67700, PR #40636.
- **Root Cause**: Temporal coupling of deletion before validation; failure to unwrap typed errors (`errors.AsType[*model.AppError]`); and naive JavaScript `.slice(0, 64)` which splits code points instead of using iterator-based code point truncation (`Array.from(str)`).
- **Remediation Code Diff**:
```go
// server/channels/app/channel_bookmark.go
 	if err != nil {
+		if appErr, ok := errors.AsType[*model.AppError](err); ok {
+			return nil, appErr
+		}
 		return nil, model.NewAppError("CreateChannelBookmark", "app.channel.bookmark.save.app_error", nil, "", http.StatusInternalServerError).Wrap(err)
 	}
...
+	// The existing bookmark is deleted before its replacement is saved, so reject an invalid patch first.
+	updateBookmark.PreUpdate()
+	if appErr := updateBookmark.IsValid(); appErr != nil {
+		return nil, appErr
+	}
+
 	existingBookmark.DeleteAt = model.GetMillis()
```
```go
// server/public/model/channel_bookmark.go
-	if o.DisplayName == "" || utf8.RuneCountInString(o.DisplayName) > DisplayNameMaxRunes {
+	if o.DisplayName == "" {
 		return NewAppError("ChannelBookmark.IsValid", "model.channel_bookmark.is_valid.display_name.app_error", nil, "", http.StatusBadRequest)
 	}
+	if utf8.RuneCountInString(o.DisplayName) > DisplayNameMaxRunes {
+		return NewAppError("ChannelBookmark.IsValid", "model.channel_bookmark.is_valid.display_name.too_long.app_error", map[string]any{"MaxLength": DisplayNameMaxRunes}, "", http.StatusBadRequest)
+	}
```
- **Lesson**: Separate existence validation from length validation; use `utf8.RuneCountInString` in Go and `Array.from()` in TypeScript to guarantee rune-accurate and surrogate-pair-safe boundary limits.

---

### Incident 3: Unchecked Error Swallowing in Database Configuration & Post Helper Tests (BUG-TEST-03)
- **Context**: Go test suites (`server/channels/app/config_test.go`, `server/channels/app/post_helpers_test.go`).
- **What Was Expected**: Linter `errcheck` should verify all calls returning `error` are properly checked, preventing hidden test regressions.
- **What Actually Happened**: Multiple test setups called `th.App.Srv().Store().System().Save()` and config saves without asserting errors. Developers suppressed the failures by adding the entire test files to the exclusion list in `.golangci.yml`. Furthermore, inner blocks shadowed outer `err` variables, hiding actual runtime failures.
- **Evidence in Repo**: Issues MM-61105 (#30689) and MM-61463 (#30609).
- **Root Cause**: Linters disabled to bypass test flakiness. Variable shadowing (`err := ...` inside an `if` block shadowing outer scope `var err error`) masked failed database seed insertions.
- **Remediation**:
  1. Removed `config_test.go` and `post_helpers_test.go` from `.golangci.yml` exclusions.
  2. Wrapped every database storage operation in `require.NoError(t, err)`.
  3. Eliminated `err :=` short-variable declarations in sub-scopes that shadowed the parent function's error variable.
- **Lesson**: Never silence static analysis tools on test suites. A suppressed `errcheck` in tests hides incomplete mock states and database failure modes.

---

### Incident 4: Fragile E2E Test Selectors Breaking on Design System Migration (BUG-E2E-04)
- **Context**: Cypress & Playwright integration suites (`e2e-tests/cypress/...`, `e2e-tests/playwright/...`).
- **What Was Expected**: Migrating UI alert banners to the `compass-ui` `SectionNotice` design system component should not break functional test verification.
- **What Actually Happened**: Tests coupled directly to Bootstrap CSS class names (`.alert-success`, `.alert`, `div b`, `span:first`) broke across dozens of specs because `SectionNotice` encapsulated styling inside new DOM structures and removed legacy utility classes.
- **Evidence in Repo**: Commit `da6f83e3`, PR #40622.
- **Root Cause**: Anti-pattern of testing CSS implementation details (`cy.get('.alert-success')`) instead of accessible user-facing semantic text and ARIA roles (`cy.contains('...').should('be.visible')`).
- **Remediation Code Diff**:
```typescript
// e2e-tests/cypress/tests/integration/channels/enterprise/elasticsearch_autocomplete/helpers.ts
     cy.contains('button', 'Test Connection').click();
-    cy.get('.alert-success').should('have.text', 'Test successful. Configuration saved.');
+    cy.contains('Test successful. Configuration saved.').should('be.visible');
```
```typescript
// e2e-tests/cypress/tests/integration/channels/system_console/environment_spec.js
     function waitForAlert(message) {
-        cy.waitUntil(() => cy.get('.alert').scrollIntoView().should('be.visible').then((alert) => {
-            return alert[0].innerText === message;
-        }));
+        cy.contains(message).scrollIntoView().should('be.visible');
     }
```
- **Lesson**: Never assert on styling classes or raw HTML tag nesting in automated UI integration tests. Bind assertions to visible user text, ARIA roles, or explicit `data-testid` attributes.

---

### Incident 5: Permission Bypass via Cross-Channel File Attachment Injection (BUG-SEC-05)
- **Context**: Post update API authorization (`server/channels/api4/post_utils.go`).
- **What Was Expected**: Editing a post to add a new file attachment must verify that the user has `PermissionUploadFile` and passes the channel's `AccessControlPolicyActionUploadFileAttachment` policy.
- **What Actually Happened**: Attackers with existing permissions in Channel A could upload a sensitive or policy-restricted file, obtain the file ID, and edit a post in Channel B to include that file ID. Because post editing previously verified general edit permissions without isolating newly added file IDs, users bypassed upload restrictions in Channel B.
- **Evidence in Repo**: `server/channels/api4/post_utils.go` lines 68–90 (`checkUploadFilePermissionForNewFiles`).
- **Root Cause**: Failure to perform set-difference calculation between existing entity relations and incoming entity relations during mutation requests.
- **Remediation Code Diff**:
```go
// server/channels/api4/post_utils.go
func checkUploadFilePermissionForNewFiles(c *Context, newFileIds []string, originalPost *model.Post) {
	if len(newFileIds) == 0 {
		return
	}

	originalFileIDsMap := make(map[string]bool, len(originalPost.FileIds))
	for _, fileID := range originalPost.FileIds {
		originalFileIDsMap[fileID] = true
	}

	hasNewFiles := false
	for _, fileID := range newFileIds {
		if !originalFileIDsMap[fileID] {
			hasNewFiles = true
			break
		}
	}

	if hasNewFiles {
		checkUploadFileAttachmentPermission(c, "checkUploadFilePermissionForNewFiles", originalPost.ChannelId)
	}
}
```
- **Lesson**: During updates of relational collections (e.g., file attachments, member IDs, role assignments), always compute the set difference (`New \ Existing`) and run authorization policies against the diff, not the whole set or the entity alone.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
- **Rune Length vs. Byte Length**: Go strings are UTF-8 byte arrays. Storing user input bounded by character length (e.g. 64 chars) using `len(str)` calculates byte count. A string of 22 emojis (`😀` = 4 bytes) has `len() == 88`, which erroneously fails a 64-character limit. Conversely, slicing bytes directly (`str[:64]`) cuts multi-byte UTF-8 sequences in half, producing invalid Unicode. Mattermost enforces:
  ```go
  if utf8.RuneCountInString(str) > DisplayNameMaxRunes { ... }
  ```
- **TypeScript Code-Point Truncation**: Naive JavaScript string slicing (`str.slice(0, 64)`) counts UTF-16 code units, not code points. Characters outside the Basic Multilingual Plane (BMP) occupy two code units. Slicing at index 63 splits the surrogate pair, yielding an unprintable `\uFFFD`. To safely truncate to 64 code points:
  ```typescript
  // Safely truncates multi-byte characters without splitting surrogate pairs
  const truncateCodePoints = (str: string, max: number): string => 
      Array.from(str).slice(0, max).join('');
  ```
- **Default Value Fallback via `cmp.Or`**: Mattermost uses Go 1.22+ `cmp.Or` to avoid repetitive `if str == ""` branches:
  ```go
  replyToAddress = cmp.Or(replyToAddress, *emailSettings.ReplyToAddress)
  ```
  *Trap*: `cmp.Or` treats zero-values (`""`, `0`, `false`) as missing. If `0` is a valid configuration value, `cmp.Or` MUST NOT be used.

### 2. Infinite Loop & Recursion Guards
- **Search Engine Reconnection Exponential Backoff**: Unbounded retries against a down cluster can cause CPU spinning and log flooding. `searchengine_watcher.go` caps the retry backoff and handles timer resets safely:
  ```go
  timer.Reset(s.backoff)
  s.backoff = min(s.backoff * 2, searchEngineRetryMax) // Cap backoff at 5 minutes
  ```
- **Goroutine Leaks on Select Cancellation**: When multiple `select` cases are ready simultaneously, Go picks pseudo-randomly. In shutdown code:
  ```go
  select {
  case <-ctx.Done():
      return false
  case <-timer.C:
  

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

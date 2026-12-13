# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: mattermost-mattermost-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mattermost-mattermost-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:55:31.799Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mattermost-mattermost-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mattermost-mattermost-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:55:31.799Z`  
> **Learning ID**: `LEARN-EVO-mattermost-mattermost-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mattermost-mattermost-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mattermost-mattermost-learnings.md`  
> **Source**: github ([https://github.com/mattermost/mattermost](https://github.com/mattermost/mattermost))  
> **Source Version**: `eafd89bc`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-13T08:55:15.673Z  
> **Learning ID**: `learn-github-mattermost-mattermost`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): mattermost/mattermost

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem & Operational Domain
Mattermost is an enterprise-grade, self-hosted, real-time collaboration engine executing across Go (backend API, persistence, plugin runtime, search lifecycle) and TypeScript/React (Redux state layer, optimistic updates, client sync, WebSocket ingestion). The technical core addresses high-throughput concurrent message fan-out, granular Attribute-Based and Role-Based Access Control (ABAC/RBAC), pluggable search index coordination (Elasticsearch/Bleve/Database), and deterministic client-server delta synchronization under high network latency and message burst conditions.

### Architectural Subsystems & Boundaries
```
+---------------------------------------------------------------------------------------+
|                                    MATTERMOST CLIENT                                  |
|  +--------------------------------+   WebSocket Burst   +--------------------------+  |
|  |       React / UI Layer         | <------------------ |   Redux Sync Engine      |  |
|  | (Scroll/Toast/Bookmarks/Posts) | ------------------> | (syncedAt, delta merges) |  |
|  +--------------------------------+   Optimistic Action +--------------------------+  |
+-------------------------------------------|--------------------------^----------------+
                                            | REST API / HTTP          | Push Notifications / WS
+-------------------------------------------v--------------------------|----------------+
|                                     MATTERMOST SERVER                                 |
|  +---------------------------------------------------------------------------------+  |
|  |                            API Routing & Context Layer                          |  |
|  |          (api4/post_utils.go, api4/webhook.go, api4/webhook_local.go)            |  |
|  +---------------------------------------------------------------------------------+  |
|            |                                              |                           |
|            v                                              v                           |
|  +-------------------------------------+    +--------------------------------------+  |
|  |       Authorization Pipeline        |    |       Guarded Hook Dispatcher        |  |
|  | - SessionHasPermissionToChannel     |    | - Phase A: Fan-out Non-Guard Plugins |  |
|  | - RBAC Read Channel Enforcement     |    |   (Fail-Open, RunMultiHookExcluding) |  |
|  | - ABAC Channel Action Evaluation    |    | - Phase B: Guard Plugin Pipeline     |  |
|  | - File Attachment Cross-Channel Chk |    |   (Fail-Closed, PluginId Sorted)     |  |
|  +-------------------------------------+    +--------------------------------------+  |
|            |                                              |                           |
|            +----------------------+-----------------------+                           |
|                                   v                                                   |
|  +---------------------------------------------------------------------------------+  |
|  |                       Core App & Subsystem Orchestration                        |  |
|  |   - Post Processing Pipeline (Attributes, Priority, Hardened Mode, Burn-On-Read)|  |
|  |   - Search Engine Lifecycle Watcher (State Machine, Goroutine Crash Boundary)   |  |
|  |   - Entity Recognition & Normalization (RFC3339 / Clock-Zone Parsing)           |  |
|  +---------------------------------------------------------------------------------+  |
|                                   |                                                   |
|                                   v                                                   |
|  +---------------------------------------------------------------------------------+  |
|  |                              Persistence Store Layer                            |  |
|  |                  (PostgreSQL / MySQL / File Store / Search Cluster)             |  |
|  +---------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------+
```

1. **Routing & Context Boundary (`server/channels/api4`)**: Wraps incoming HTTP requests into an `api4.Context` containing authenticated sessions, scoped loggers, and audit record collectors. Enforces strict input decoding (`json.NewDecoder(r.Body).Decode`), team/channel scope verification, and parameter assertions before handing control over to business logic.
2. **Guarded Plugin Dispatch Boundary (`server/channels/app/guarded_hooks.go`)**: Implements a strict two-phase hook dispatch pattern:
   - **Phase A (Non-Guard Multi-Hook)**: Dispatches events across all active non-guard plugins concurrently or iteratively in fail-open mode using `RunMultiHookExcluding`.
   - **Phase B (Guard Claimants)**: Executes registered guard plugins in deterministic `PluginId`-sorted order using fail-closed semantics (`HooksForPluginWithRPCErr`). Any RPC failure or deactivation halts execution and rejects the transaction with HTTP 503 (`app.plugin.inactive_guard.app_error`).
3. **Search Engine Lifecycle Watcher Boundary (`server/channels/app/platform/searchengine_watcher.go`)**: Manages the Elasticsearch client connection as an asynchronous state machine within a dedicated background goroutine. Isolates external configuration/license mutations via non-blocking channels (`notifyCh`) and atomic triggers (`forceRestart`), preventing connection deadlocks or race conditions during cluster restarts.
4. **Client State Delta Sync Boundary (`webapp/channels/.../mattermost-redux`)**: Dispatches `RECEIVED_BOOKMARKS_SINCE` and delta queries using server-side timestamps (`syncedAt`). Resolves race conditions between in-flight REST fetches and out-of-band WebSocket invalidations by performing differential reconciliation against the Redux store snapshot.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Two-Phase Isolated Plugin Guard Execution with Fail-Closed Invariants
**RULE**: Any pluggable extension architecture that supports policy enforcement plugins (guards) alongside observation plugins MUST partition execution into two distinct phases: Phase A (Fail-Open Non-Guards via set exclusion) and Phase B (Fail-Closed Guards in deterministic sorted order via fail-safe RPC). If any guard claimant becomes inactive, crashes, or fails an RPC call, the underlying state-modifying action MUST abort immediately and return an infrastructure failure error (`503 Service Unavailable`).

**WHY**: Combining observational plugins (e.g., metric loggers, analytics) and security/governance guards (e.g., DLP, ABAC enforcement, audit verifiers) into a single unranked loop leads to security bypasses or systemic availability degradation. If guards are executed out of order, non-deterministic policy enforcement occurs. If a security guard RPC fails and the dispatcher fails open, restricted or un-sanitized content leaks into persistent storage.

**WHEN TO APPLY**: In enterprise platforms featuring third-party plugins, webhooks, or middleware filters where external extensions can alter, intercept, or reject core state transitions (message posting, user deletion, permission grants).

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Go: Two-Phase Plugin Dispatch with Fail-Closed Guard Semantics
func (a *App) ExecuteGuardedAction(rctx request.CTX, entity *model.Entity) (*model.Entity, *model.AppError) {
    guards := a.resolveGuards(entity.ContainerID)
    slices.SortFunc(guards, func(i, j *store.Guard) int { 
        return cmp.Compare(i.PluginID, j.PluginID) 
    })

    // Verify all claiming guards are active before touching state
    for _, g := range guards {
        if !a.pluginEnv.IsActive(g.PluginID) {
            rctx.Logger().Error("Guard inactive", mlog.String("plugin_id", g.PluginID))
            return nil, model.NewAppError("ExecuteGuardedAction", "app.plugin.inactive_guard.app_error", nil, "", http.StatusServiceUnavailable)
        }
    }

    // Phase A: Non-guards fail-open with guard exclusion
    guardIDs := extractIDs(guards)
    a.pluginEnv.RunMultiHookExcluding(guardIDs, func(hooks plugin.Hooks) bool {
        hooks.OnAction(entity) // Observational; return false terminates only Phase A
        return true
    })

    // Phase B: Guard claimants fail-closed in sorted sequence
    for _, g := range guards {
        hooks, err := a.pluginEnv.HooksForPluginWithRPCErr(g.PluginID)
        if err != nil {
            return nil, model.NewAppError("ExecuteGuardedAction", "app.plugin.inactive_guard.app_error", nil, "", http.StatusServiceUnavailable)
        }
        transformed, rpcErr := hooks.GuardedActionWithRPCErr(entity)
        if rpcErr != nil {
            return nil, model.NewAppError("ExecuteGuardedAction", "app.plugin.guard_hook_failed.app_error", nil, "", http.StatusServiceUnavailable).Wrap(rpcErr)
        }
        if transformed != nil {
            entity = transformed
        }
    }
    return entity, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Homogeneous loop executing all hooks with error-swallowing or fail-open defaults
for _, plugin := range a.pluginEnv.ActivePlugins() {
    // BUG: If security guard crashes, error is swallowed or treated as 'skip'
    res, err := plugin.ExecuteHook(entity)
    if err != nil {
        a.Log.Warn("Plugin error, continuing...", err) // FAIL-OPEN SECURITY HOLE
        continue 
    }
    entity = res
}
```

**VERIFICATION METHOD**: Automated integration test where a mock guard plugin is intentionally killed mid-flight. Verify that `ExecuteGuardedAction` rejects the transaction with HTTP 503, writes the inactive plugin ID to internal operational logs, and persists zero bytes to the database.

---

### 2. In-Flight Reconciled Cache Invalidation for Client-Side Delta Sync
**RULE**: When fetching differential server-side delta updates (`since=timestamp`), the client cache update MUST NOT overwrite mutations or insertions received out-of-band (e.g., via WebSocket events) while the HTTP fetch request was in flight. For initial full syncs (`since == undefined`), missing entities MUST be pruned if and only if they were already present before the fetch was initiated AND were not modified during transit.

**WHY**: If a client initiates a full/delta fetch, receives a WebSocket push for a new entity `E2` during the network roundtrip, and then replaces its local cache with the HTTP payload `[E1]`, entity `E2` is blown away. This causes visual phantom deletes, broken counters, and permanent state de-synchronization until a hard page reload.

**WHEN TO APPLY**: High-concurrency client state stores (Redux, Zustand, Pinia) combining real-time push streams (WebSocket/SSE) with HTTP-based bulk or delta synchronization.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// TypeScript / Redux: In-Flight Reconciled State Sync Action
export function fetchEntitiesDelta(containerId: string): ActionFuncAsync<Entity[]> {
    return async (dispatch, getState) => {
        const syncedAt = getState().entities.syncTimestamps[containerId];
        const snapshotBeforeFetch = getEntitiesMap(getState(), containerId);
        
        // Pass timestamp + 1 millisecond to prevent re-fetching the exact boundary entity
        const querySince = syncedAt ? syncedAt + 1 : undefined;
        const incoming = await ApiClient.getEntities(containerId, querySince);

        const snapshotAfterFetch = getEntitiesMap(getState(), containerId);
        const incomingIdSet = new Set(incoming.map((e) => e.id));

        // Detect items deleted on the server: only prune if item was present before fetch
        // AND was NOT updated or inserted by an out-of-band event while the fetch was in-flight
        const removedIds = syncedAt 
            ? [] 
            : Object.keys(snapshotAfterFetch).filter((id) => 
                !incomingIdSet.has(id) && snapshotAfterFetch[id] === snapshotBeforeFetch[id]
              );

        dispatch({
            type: RECEIVED_ENTITIES_DELTA,
            data: { containerId, incoming, removedIds }
        });
    };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Naive full replacement wiping in-flight WebSocket mutations
export function fetchEntitiesNaive(containerId: string) {
    return async (dispatch) => {
        const incoming = await ApiClient.getEntities(containerId);
        // BUG: Any entity received via WebSocket between API request start
        // and response return is completely wiped out of local Redux store!
        dispatch({
            type: SET_ENTITIES_OVERWRITE,
            data: { containerId, entities: keyById(incoming) }
        });
    };
}
```

**VERIFICATION METHOD**: Unit test dispatching a synthetic WebSocket `RECEIVED_ENTITY` event inside an interceptor mock (e.g., Nock/MSW) while `ApiClient.getEntities` is pending. Assert that after the fetch completes, the store retains both the fetched payload and the in-flight entity.

---

### 3. Single-Goroutine Event-Driven Lifecycle Watcher with Channel Decoupling
**RULE**: Subsystem lifecycle management (Start, Stop, Health Check, Restart) for stateful external clients (Elasticsearch, Kafka, Database pools) MUST be confined to a single dedicated controller goroutine executing a discrete state machine. State mutations MUST NEVER be executed directly inside configuration or license update callbacks. External triggers MUST be passed via single-capacity non-blocking channels (`chan struct{}, 1`) paired with atomic memory flags.

**WHY**: Firing `client.Stop()` and `client.Start()` directly within dynamic configuration listeners causes concurrent invocation races, connection pool starvation, partial client initialization, and deadlocks if a config update arrives while an engine start is blocking on network I/O.

**WHEN TO APPLY**: Go-based services managing external stateful drivers where dynamic reconfiguration, live license switches, or intermittent network partitions necessitate zero-downtime client reconstruction.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Go: Single-Goroutine State Machine Watcher with Non-Blocking Signaling
type ClientWatcher struct {
    client       ExternalClient
    mu           sync.Mutex
    cancel       context.CancelFunc
    done         chan struct{}
    notifyCh     chan struct{} // Must be buffered(1)
    forceRestart int32         // 1 = stop client before next cycle
}

func (w *ClientWatcher) TriggerRestart() {
    if w == nil {
        return
    }
    atomic.StoreInt32(&w.forceRestart, 1)
    w.Wake()
}

func (w *ClientWatcher) Wake() {
    if w == nil {
        return
    }
    w.mu.Lock()
    ch := w.notifyCh
    w.mu.Unlock()
    if ch != nil {
        select {
        case ch <- struct{}{}:
        default: // Channel full; event already queued, non-blocking exit
        }
    }
}

func (w *ClientWatcher) Run(ctx context.Context, notifyCh <-chan struct{}) {
    timer := time.NewTimer(0)
    defer timer.Stop()

    for {
        select {
        case <-ctx.Done():
            return
        case <-notifyCh:
            timer.Reset(0)
            continue
        case <-timer.C:
        }

        // Apply atomic force-restart request safely inside owner goroutine
        if atomic.CompareAndSwapInt32(&w.forceRestart, 1, 0) {
            if w.client.IsActive() {
                _ = w.client.Stop()
            }
        }

        if !w.client.IsEnabled() {
            if w.client.IsActive() {
                _ = w.client.Stop()
            }
            continue // Parked until next notifyCh wake
        }

        if !w.client.IsActive() {
            if err := w.client.Start(ctx); err != nil {
                timer.Reset(15 * time.Second) // Exponential backoff in production
                continue
            }
        }
        timer.Reset(60 * time.Second) // Periodic health check
    }
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Calling lifecycle mutation methods directly inside callbacks
func (ps *Service) OnConfigChange(oldCfg, newCfg *Config) {
    if oldCfg.URL != newCfg.URL {
        // RACE CONDITION & DEADLOCK HAZARD:
        // Direct teardown and restart on the caller's goroutine blocks the entire
        // config broadcast bus and races against ongoing background health-checks.
        ps.client.Stop()
        ps.client.Start() 
    }
}
```

**VERIFICATION METHOD**: Concurrently invoke `TriggerRestart()` and `Wake()` in parallel goroutines under `go test -race` while verifying that `client.Start()` and `client.Stop()` are never called concurrently and no goroutine leaks occur.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Cross-Worker E2E Test State Pollution via Leaked Server Settings (BUG-E2E-01)
- **Context**: `e2e-tests/playwright/lib/src/server/default_config.ts`
- **What Was Expected**: Each Playwright E2E test worker must run against a deterministic, isolated server configuration where test-specific overrides (e.g., `ServiceSettings.EnablePostUsernameOverride`) are strictly reverted to their default baseline (`false`) at the end of each test iteration.
- **What Actually Happened**: The `mm_blocks` test suite turned on `EnablePostUsernameOverride: true`. Because this configuration key was absent from `getOnPremServerConfigPatch()`, the per-test reset did not revert the property. Subsequent test specs executing on the same CI worker (such as `MM-T1737` in `menu_thread.spec.ts`) inherited this polluted state, causing incoming webhook posts to be authored incorrectly as `"webhook"` instead of their expected usernames, failing the CI run.
- **Evidence in Repo**: Commit `c3461452`, PR #40888. Modified: `e2e-tests/playwright/lib/src/server/default_config.ts`.
- **Root Cause**: Asymmetric configuration resetting. The test harness reset routine relied on an explicit dictionary of defaults. Any setting mutated by an individual test that was missing from `default_config.ts` leaked across all subsequent test cases executed on the persistent container worker.
- **Remediation Code Diff**:
```typescript
--- a/e2e-tests/playwright/lib/src/server/default_config.ts
+++ b/e2e-tests/playwright/lib/src/server/default_config.ts
@@ -117,6 +117,8 @@ const onPremServerConfig = (): Partial<TestAdminConfig> => {
              SiteURL: testConfig.internalBaseURL,
              // Server defaults, listed so specs that disable them don't leak that to later specs.
              CollapsedThreads: CollapsedThreads.ALWAYS_ON,
+             // Server default, listed so the mm_blocks override specs don't leave webhook posts authored as "webhook".
+             EnablePostUsernameOverride: false,
              // Specs drive the classic textarea composer; rich text specs opt in per user.
              DefaultMessageEditor: 'markdown',
              EnableTutorial: true,
```
- **Lesson**: Persistent integration test environments require explicit exhaustive declarative reset baselines. When a test alters global server configuration, the test harness must either restore from an immutable snapshot of all mutated keys or explicitly list all mutable defaults in the reset payload.

---

### Incident 2: WebSocket Event Burst Batching Race Locking Out Unread Toast UI (BUG-TOAST-02)
- **Context**: `e2e-tests/playwright/specs/functional/channels/toast/toast_helpers.ts` & channel toast specs
- **What Was Expected**: In E2E tests, seeding 30 posts via API and navigating to a channel should render the unread messages toast indicator when the user enters the channel above the unread boundary.
- **What Actually Happened**: The test verified readiness using a server-side DB check `waitForUnreadPosts()`. This returned `true` immediately after the server saved the posts. However, the client webapp batches incoming `posted` WebSocket events after the first five of a burst, delaying updates until 100ms after the last event. The test opened the channel when only 5 posts were in the Redux store; the UI rendered the bottom of the list, causing `ToastWrapper` to permanently lock the unread toast to off.
- **Evidence in Repo**: Commit `42fbe1c2`, PR #40819. Modified: `toast_helpers.ts`, `new_messages_toast_more.spec.ts`, `toast_actions.spec.ts`, `unread_bottom_start_toast.spec.ts`.
- **Root Cause**: Evaluating test preconditions on the server side instead of verifying client-side state machine convergence. An API call returning 200 OK or DB count asserting 30 does not mean the client event loop has processed, unbatched, and committed the WebSocket events to the React-Redux store.
- **Remediation Code Diff**:
```typescript
--- a/e2e-tests/playwright/specs/functional/channels/toast/toast_helpers.ts
+++ b/e2e-tests/playwright/specs/functional/channels/toast/toast_helpers.ts
@@ -108,6 +110,23 @@ export async function waitForUnreadPosts(
         .toBeGreaterThanOrEqual(minimum);
 }
 
+/**
+ * After the first five posts of a burst, the webapp batches `posted` websocket events until 100ms after the last one,
+ * so the webapp stores them after the API calls return. Opening the channel before then renders the list without them.
+ */
+export async function waitForPostsInClient(page: Page, posts: Post[]) {
+    const postIds = posts.map((post) => post.id);
+    await expect
+        .poll(() =>
+            page.evaluate((ids) => {
+                const received = (window as unknown as {store: {getState(): GlobalState}}).store.getState().entities
+                    .posts.posts;
+                return ids.filter((id) => !received[id]).length;
+            }, postIds),
+        )
+        .toBe(0);
+}
```
- **Lesson**: End-to-end synchronization must poll the actual consumer boundary (in-memory client store state via `page.evaluate`), never the producer boundary (REST response or server DB).

---

### Incident 3: Stale Bookmark Retention & In-Flight Push Invalidation Collision (BUG-SYNC-03)
- **Context**: `webapp/channels/src/packages/mattermost-redux/src/actions/channel_bookmarks.ts` & reducers
- **What Was Expected**: Refetching bookmarks for a channel should prune bookmarks deleted on the server, update modified ones, and preserve any bookmarks created or modified in real-time over WebSockets while the network request is in flight.
- **What Actually Happened**: The client either accumulated stale bookmarks because deleted items were omitted from standard responses without explicit deletion markers, or naively overwrote the local bookmark dictionary, discarding bookmarks added via WebSocket events during the transit window of an initial fetch.
- **Evidence in Repo**: Commit `9d2fde0b`, PR #40499. Action types, actions, reducers, and unit tests added.
- **Root Cause**: The client lacked high-water-mark tracking (`syncedAt`) and lacked differential detection between the pre-fetch store snapshot and the post-fetch state.
- **Remediation Code Diff**:
```typescript
--- a/webapp/channels/src/packages/mattermost-redux/src/actions/channel_bookmarks.ts
+++ b/webapp/channels/src/packages/mattermost-redux/src/actions/channel_bookmarks.ts
@@ -105,13 +105,22 @@ export function reorderBookmark(channelId: string, id: string, newOrder: number,
 export function fetchChannelBookmarks(channelId: string): ActionFuncAsync<ChannelBookmark[]> {
     return async (dispatch, getState) => {
+        const syncedAt = getState().entities.channelBookmarks.syncedAt[channelId];
+        const cachedBookmarks = getChannelBookmarks(getState(), channelId);
         let bookmarks;
         try {
-            bookmarks = await Client4.getChannelBookmarks(channelId);
+            bookmarks = await Client4.getChannelBookmarks(channelId, syncedAt ? syncedAt + 1 : undefined);
+
+            // Without a sync point the response is the full list, so cached bookmarks it leaves out are removed,
+            // unless they were added or changed while the request was in flight.
+            const currentBookmarks = getChannelBookmarks(getState(), channelId);
+            const receivedIds = new Set(bookmarks.map((bookmark) => bookmark.id));
+            const removedIds = syncedAt ? [] : Object.keys(currentBookmarks).
+                filter((id) => !receivedIds.has(id) && currentBookmarks[id] === cachedBookmarks[id]);
 
             dispatch({
-                type: ChannelBookmarkTypes.RECEIVED_BOOKMARKS,
-                data: {channelId, bookmarks},
+                type: ChannelBookmarkTypes.RECEIVED_BOOKMARKS_SINCE,
+                data: {channelId, bookmarks, removedIds},
             });
```
- **Lesson**: Incremental synchronization protocols must combine a monotonically advancing server timestamp (`syncedAt + 1`) with an identity-comparison guard (`currentBookmarks[id] === cachedBookmarks[id]`) to prevent destroying concurrent push events.

---

### Incident 4: Unchecked Error Propagation and Linter Exclusions in Server Tests (BUG-GOLANG-04)
- **Context**: `server/channels/app/config_test.go` and `channels/app/post_helpers_test.go`
- **What Was Expected**: Test setup routines (such as `th.App.Srv().Store().System().Save()`) must have their `error` return values checked and handled. CI linters (`errcheck` under `golangci-lint`) must enforce this universally across production and test code.
- **What Actually Happened**: Critical test files had error checks ignored and were explicitly excluded from the `errcheck` linter in `.golangci.yml`. Furthermore, inner scope declarations shadowed error variables, leading to situations where database save failures went undetected, creating flaky tests or false-positive passes.
- **Evidence in Repo**: Issues MM-61105 (PR #30689) and MM-61463 (PR #30609).
- **Root Cause**: Technical debt accumulation where test suites bypass standard linter rules via `.golangci.yml` exclusions, combined with Go variable shadowing (`err := ...` re-declaring in nested blocks).
- **Remediation Code Diff**:
```go
// Pattern observed in channels/app/post_helpers_test.go and config_test.go:
- err := th.App.Srv().Store().System().Save(systemVal)
- // errcheck ignored via .golangci.yml exclusion
+ if err := th.App.Srv().Store().System().Save(systemVal); err != nil {
+     require.NoError(t, err)
+ }
```
- **Lesson**: Never exclude test directories from error linters. Silently failing operations inside test setup fixtures produce flaky suites and mask core regression bugs.

---

### Incident 5: Webhook Channel Lock Privilege Escalation (BUG-SEC-05)
- **Context**: `server/channels/api4/webhook.go`
- **What Was Expected**: When a webhook is created or updated, non-admin users MUST NOT be able to target channels outside their authorized scope, and MUST NOT unlock the channel targeting constraint (`ChannelLocked = true`) unless granted the specific permission `PermissionBypassIncomingWebhookChannelLock`.
- **What Actually Happened**: Moving a webhook to a different channel or modifying its parameters previously allowed setting an arbitrary `ChannelId` without validating that the webhook's owning user actually had active read/write membership in the target channel.
- **Evidence in Repo**: `server/channels/api4/webhook.go` lines 145–168.
- **Root Cause**: Missing validation barrier on webhook update. Even if the actor updating the webhook has permission, the webhook executes under the identity of `oldHook.UserId`. If moved to a private channel where `oldHook.UserId` is not a member, it creates an unauthorized access vector.
- **Remediation Code Diff**:
```go
// In server/channels/api4/webhook.go:
 	if channel.Type != model.ChannelTypeOpen {
 		if ok, _ := c.App.SessionHasPermissionToReadChannelRBACOnly(c.AppContext, *c.AppContext.Session(), channel); !ok {
 			c.LogAudit("fail - bad channel permissions")
 			c.SetPermissionError(model.PermissionReadChannelContent)
 			return
 		}
 	}
 
+	// Moving the hook must not attribute its owner's posts to a channel they cannot access.
+	if updatedHook.ChannelId != oldHook.ChannelId {
+		if err := c.App.ValidateIncomingWebhookUserChannelAccess(c.AppContext, oldHook.UserId, channel); err != nil {
+			c.LogAudit("fail - invalid webhook user")
+			c.SetError(err)
+			return
+		}
+	}
+
+	if !c.App.SessionHasPermissionToTeam(*c.AppContext.Session(), channel.TeamId, model.PermissionBypassIncomingWebhookChannelLock) {
+		updatedHook.ChannelLocked = true
+		updatedHook.ChannelId = channel.Id
+	}
```
- **Lesson**: When authorizing an action that executes asynchronously under a different user identity (a webhook owner or bot), the access checks must evaluate both the *requesting actor's permissions* and the *target identity's channel permissions*.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Immutable Dictionary Property Deletion via `Reflect.deleteProperty`**:
  In TypeScript Redux reducers, Mattermost avoids the `delete obj[key]` statement directly on state-derived objects because direct deletion can alter hidden classes in V8 and cause performance drops, or accidentally mutate state if the object reference was shallowly shared.
  ```typescript
  // webapp/channels/src/packages/mattermost-redux/src/reducers/entities/channel_bookmarks.ts
  const channelNextState = {...state[channelId]};
  for (const id of removedIds) {
      Reflect.deleteProperty(channelNextState, id); // Token-level precision: explicit property unbinding
  }
  ```
- **Safe Dereference and Zero-Value Distinctions**:
  Go pointers in protobuf/model structs can be `nil`. Mattermost consistently utilizes `model.SafeDereference` to avoid nil-pointer dereferences when evaluating configuration flags:
  ```go
  // server/channels/app/platform/searchengine.go
  startingES := ps.SearchEngine.ElasticsearchEngine != nil &&
      !model.SafeDereference(oldESCfg.EnableIndexing) &&
      model.SafeDereference(newESCfg.EnableIndexing)
  ```
  *Trap Avoided*: Writing `*newESCfg.EnableIndexing` directly will panic if the configuration section was omitted from JSON/SQL. Using `cmp.Or` for fallback resolution:
  ```go
  // server/channels/api4/webhook.go
  updatedHook.TeamId = cmp.Or(updatedHook.TeamId, oldHook.TeamId)
  ```

---

### 2. Infinite Loop & Recursion Guards
- **Search Engine Watcher Timer Scheduling**:
  When managing recurring tasks or retries, creating `time.After` in a select loop leaks memory and timers. The search engine watcher uses an explicit `time.Timer` initialized with zero, stopped safely, and reset:
  ```go
  // server/channels/app/platform/searchengine_watcher.go
  timer := time.NewTimer(0)
  defer timer.Stop()

  for {
      if !w.waitForEvent(ctx, timer, notifyCh, s) {
          return // Loop termination invariant: context cancellation exits unconditionally
      }
      // ...
  }
  ```
- **Shutdown Priority Invariant**:
  When Go's `select` statement has multiple cases ready (e.g., `timer.C` and `ctx.Done()`), the runtime picks pseudo-randomly. To guarantee immediate loop termination and prevent infinite retry loops during service shutdown, Mattermost explicitly checks context health upon wake:
  ```go
  func (w *searchEngineWatcher) waitForEvent(ctx context.Context, timer *time.Timer, notifyCh <-chan struct{}, s *watcherLoopState) bool {
      for {
          select {
          case <-ctx.Done():
              return false
          case <-notifyCh:
              timer.Reset(0)
              s.backoff = searchEngineRetryInitial
              s.consecutiveFailures = 0
              continue
          case <-timer.C:
          }
          // Prioritize shutdown: if select picked timer.C and ctx.Done() simultaneously, exit now.
          return ctx.Err() == nil
      }
  }
  ```

---

### 3. UI & UX Micro-Mechanics
- **WebSocket Burst Batching and DOM Reflow Isolation**:
  The Mattermost webapp batches incoming `posted` WebSocket events after the first 5 events of a burst, debouncing updates until 100ms of network silence occurs.
  ```
  Event Burst: [E1] [E2] [E3] [E4] [E5] ... [E29] [E30]
               |<- Processed ->|       |<-- 100ms Debounce Window -->|
               Store updated: 5 posts   Store updated: remaining 25 posts
  ```
  *UI Pitfall*: If the user enters a channel during the 100ms quiet window, the post list renders only 5 posts, placing scroll height below the viewport fold and triggering the auto-dismiss logic on unread toasts. E2E harnesses and UI components must poll the Redux store `entities.posts.posts` until the full payload length matches before executing viewport assertion routines.
- **Timestamp Entity Normalization**:
  To parse unstructured user inputs without causing layout shifts or regex catastrophically backtracking (ReDoS), token boundaries are strictly collapsed using string builders before regex application:
  ```go
  // server/channels/app/entities/core.go
  func collapseSpaces(value string) string {
      var b strings.Builder
      b.Grow(len(value))
      prevSpace := false
      for _, r := range value {
          if unicode.IsSpace(r) {
              if !prevSpace {
                  b.WriteByte(' ')
                  prevSpace = true
              }
              continue
          }
          prevSpace = false
          b.WriteRune(r)
      }
      return strings.TrimSpace(b.String())
  }
  ```

---

### 4. Backend Concurrency & Memory Safety
- **Direct Pointer Allocation in Slices to Avoid Zero-Capacity

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

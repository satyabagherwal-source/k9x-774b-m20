# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: flyhero-antumi-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "flyhero-antumi-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:29:50.733Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flyhero-antumi-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flyhero-antumi-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:29:50.733Z`  
> **Learning ID**: `LEARN-EVO-flyhero-antumi-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from flyhero-antumi-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/flyhero-antumi-learnings.md`  
> **Source**: github ([https://github.com/flyhero/antumi](https://github.com/flyhero/antumi))  
> **Source Version**: `0ab9981c`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T10:28:59.473Z  
> **Learning ID**: `learn-github-flyhero-antumi`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): flyhero/antumi

---

## 1. Executive Forensic Architecture & System Mechanics

`flyhero/antumi` is an open-source, local-first multi-agent developer workbench built as a hybrid Electron/Node.js/TypeScript architecture. It orchestrates over 24 heterogeneous AI coding agents (such as Claude Code, Codex, DeepSeek Harness, WorkBuddy, OpenCode, Pi, Kimi) operating alongside developer environments via local CLI processes, Model Context Protocol (MCP) servers, Agent Client Protocol (ACP), and custom IPC pipes.

### Architectural Boundaries & Subsystems

```
                               +--------------------------------------------+
                               |        Desktop Frontend (Renderer)         |
                               |  - React 19 / Zustand Stores / Tailwind    |
                               |  - Split-pane layout, auto-panel docks     |
                               +---------------------+----------------------+
                                                     |
                                            WebSocket / JSON-RPC
                                                     |
                               +---------------------v----------------------+
                               |            Core Daemon Host                |
                               |         (packages/core, Node.js)           |
                               +---------------------+----------------------+
                               |                     |                      |
             +-----------------+--+           +------+-------+        +-----+------+
             |   Session Store    |           | Agent Bridge |        | Worktree / |
             | (SQLite + WAL Sync)|           | (CLI Harness)|        | Git Engine |
             +--------------------+           +------+-------+        +------------+
                                                     |
                                        +------------v------------+
                                        | Daemon Child Process    |
                                        |  - PTY / Stdio Pipes    |
                                        |  - Agent CLI Processes  |
                                        |  - MCP / Tool Servers   |
                                        +-------------------------+
```

1. **Core Host Engine (`packages/core`)**: Acts as the central supervisor running headless or embedded within Electron. It enforces state persistence into SQLite via `node:sqlite` (`DatabaseSync`), coordinates JSON-RPC communication, manages credential encryption via OS keychains, and handles multi-account context isolation.
2. **Agent Harness & Process Supervisor (`packages/daemon`, `packages/core/src/agents`)**: Spawns and supervises target agent CLIs across Windows, macOS, and Linux. It wraps interactive PTY sessions (`node-pty`) and structured stdio pipes, injecting unified environment flags (e.g., `OPENCODE_DISABLE_AUTOUPDATE=1`, `PI_OFFLINE=1`).
3. **Multi-Account & Session Symlinking (`packages/core/src/agent-account-home.ts`)**: Bypasses vendor hardcoded configuration locks (such as Claude Code locking auth sessions to hardcoded paths) by using NTFS directory junctions on Windows and symbolic links on POSIX to swap auth tokens without invalidating workspace states.
4. **Plugin Host & Capability Security Barrier (`packages/core/src/plugin-system.ts`)**: Sandboxes plugin interaction through permission boundaries (`conversations:read`, `conversations:send`, `conversations:manage`). It intercepts and normalizes tool calls, validates model capabilities against agent profiles, and sweeps attachment storage.

---

## 2. Net-New Universal Engineering Rules

### 1. Two-Phase Pre-allocated Resource Creation with Idempotent Compensation

**RULE**:
When an orchestration service exposes a resource-creation API that allocates disk space, database records, and background child processes or pipes, the service **MUST** pre-allocate an immutable identifier (UUID) prior to calling upstream initializers, and **MUST** guarantee atomic compensation (rollback of DB records and cleanup of empty scratch workspaces) via an isolated teardown method if process launch or authentication handshake rejects. Upstream processes that fail to confirm a clean stop **MUST NOT** have their tracking records dropped if dropping leaves dangling unmanaged OS processes.

**WHY**:
In asynchronous process orchestration (e.g., launching an external agent CLI or RPC server), creating database records and disk workspaces before the child process signals readiness creates zombie states if initialization fails (e.g., CLI not authenticated, binary missing). If the client caller is an unprivileged plugin or external consumer, failing to rollback leaves empty, orphaned items in the user interface and disk pollution. Conversely, blindly removing records when a process refuses to terminate leads to unmanaged runaway processes.

**WHEN TO APPLY**:
Apply in any system where a software entity controls external OS processes, virtual machines, database records, and local directories simultaneously (daemons, agent orchestrators, workspace managers).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/conversation-service.ts and packages/core/src/plugin-conversations.ts
import { randomUUID } from 'node:crypto'
import { rmdir } from 'node:fs/promises'
import path from 'node:path'

export class SafeOrchestrationHost {
  async handlePluginCreateConversation(
    manifest: { id: string },
    createParams: ConversationParams
  ): Promise<CreateResult> {
    // 1. Pre-allocate ID so caller scope owns the compensation target
    const id = randomUUID()

    try {
      const created = await this.chats.create(
        createParams.kind,
        createParams.projects,
        createParams.isBypass,
        { ...createParams.options, plugin: manifest.id },
        null,
        id // Pass pre-allocated ID to downstream pipeline
      )
      return { ok: true, conversation: created }
    } catch (error: unknown) {
      // 2. Catch failure and execute compensation with guaranteed non-leaking logger
      await this.chats.discardFailed(id).catch((failure: unknown) => {
        console.error(
          `[core] Failed to rollback orphaned conversation ${id} for plugin ${manifest.id}:`,
          failure
        )
      })
      // 3. Re-throw original domain error to preserve upstream diagnostic context
      throw error
    }
  }
}

export class SafeConversationStore {
  // Compensation handler
  async discardFailed(id: string): Promise<void> {
    const current = this.store.get(id)
    // CRITICAL GUARD: Never discard if the process actually initialized and claims the session,
    // unless it is confirmed to be an abandoned launch.
    if (current?.sessionId && !this.store.pendingLaunch(id)) {
      return
    }

    if (current) {
      await this.delete(id)
    }

    // Clean up empty directories from the bottom up without throwing on missing paths
    const directory = path.join(this.sessionsRoot, id)
    await rmdir(path.join(directory, 'workspace')).catch(() => {})
    await rmdir(directory).catch(() => {})
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Post-allocating IDs, swallowing errors, or unlinking live process handles
async function badCreateConversation(pluginId: string, params: any) {
  try {
    // BUG: ID is generated deep inside, unknown to outer failure block
    const conv = await db.insertConversation(params)
    // If spawn fails, DB has an orphaned row, folder remains on disk
    const proc = await spawnChildAgent(params)
    conv.sessionId = proc.id
    return conv
  } catch (err) {
    // ANTI-PATTERN: Blind deletion without verifying if a background process actually started
    // Or doing nothing: leaves ghost rows in the UI that the user cannot interact with.
    throw new Error('Failed to create')
  }
}
```

**VERIFICATION METHOD**:
Inject a mock daemon that emits an initialization error (e.g., JSON-RPC code `-32603: not signed in`) immediately upon connection. Execute the creation call through the client wrapper. Assert that:
1. The returned Promise resolves/rejects with the exact failure code (`chat-start-failed`).
2. The internal storage `list()` returns an empty array `[]`.
3. The filesystem helper `readdirSync(sessionDir)` returns an empty array.
4. If the process remains running, assert that `discardFailed` exits early and does not detach the process record.

---

### 2. Cross-Platform Directory Junction Abstraction for State Sharing

**RULE**:
When virtualizing user configurations across multiple managed accounts on Windows and POSIX systems where file-level symlinks require elevated permissions (`SeCreateSymbolicLinkPrivilege`), the synchronization engine **MUST** use NTFS directory junctions (`junction`) for directories on Windows and standard symbolic links (`file` / `dir`) on POSIX, and **MUST** implement pre-flight collision absorption: existing non-empty physical directories in the destination target must be scanned and their distinct files moved (`rename`) into the master source directory before unlinking and junctioning.

**WHY**:
Windows developer environments running under standard user privileges throw `EPERM` when invoking `fs.symlink(src, dst, 'file')` or `'dir'` unless Developer Mode is globally enabled. NTFS junctions (`junction`) bypass this restriction for directories. Furthermore, if an agent CLI runs before the junction is formed, it generates local scratch files in the target account directory; attempting to link over an existing directory triggers `EEXIST`. Without pre-absorption, either initial state is lost or the link fails, breaking cross-account session continuity.

**WHEN TO APPLY**:
Filesystem virtualization, configuration directory multiplexing, shared cache directories, and multi-tenant desktop applications running on Windows and Unix environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/agent-account-home.ts
import { appendFile, lstat, mkdir, readdir, rename, rmdir, stat, symlink } from 'node:fs/promises'
import path from 'node:path'

export type SharedEntry = {
  name: string
  create?: 'dir' | 'file'
}

async function kind(file: string, follow = false): Promise<'link' | 'dir' | 'file' | null> {
  try {
    const found = await (follow ? stat : lstat)(file)
    return found.isSymbolicLink() ? 'link' : found.isDirectory() ? 'dir' : 'file'
  } catch {
    return null
  }
}

// Absorbs existing directory contents from target into master source before linking
async function absorb(dir: string, into: string): Promise<boolean> {
  for (const name of await readdir(dir)) {
    const target = path.join(into, name)
    if ((await kind(target)) === null) {
      await rename(path.join(dir, name), target)
    }
  }
  return rmdir(dir).then(() => true, () => false)
}

export async function linkShared(home: string, own: string, entries: readonly SharedEntry[]): Promise<void> {
  await mkdir(home, { recursive: true, mode: 0o700 })

  for (const entry of entries) {
    const source = path.join(own, entry.name)
    const link = path.join(home, entry.name)
    let found = await kind(source, true)

    if (found === null && entry.create) {
      if (entry.create === 'dir') {
        await mkdir(source, { recursive: true, mode: 0o700 })
      } else {
        await appendFile(source, '', { mode: 0o600 })
      }
      found = entry.create
    }

    if (found === null) continue

    const present = await kind(link)
    if (present === 'link' || present === 'file') continue
    if (present === 'dir' && (found !== 'dir' || !(await absorb(link, source)))) continue

    // Use 'junction' on directories to avoid EPERM on unprivileged Windows shells
    await symlink(source, link, found === 'dir' ? 'junction' : 'file').catch((error: NodeJS.ErrnoException) => {
      if (error.code !== 'EEXIST' && error.code !== 'EPERM') throw error
    })
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct symlink invocation without Windows privilege consideration
// and without directory absorption
async function badLink(src: string, dest: string) {
  // Throws EPERM on Windows without Admin/Developer Mode
  // Throws EEXIST if agent CLI already wrote initial files to dest
  await fs.promises.symlink(src, dest)
}
```

**VERIFICATION METHOD**:
Run integration tests in a non-privileged Windows container or environment. Create pre-existing state files in the `dest` directory. Invoke `linkShared`. Verify that:
1. `lstat(dest).isSymbolicLink()` returns true.
2. The pre-existing file in `dest` is now present in `src`.
3. No `EPERM` or `EEXIST` exceptions are thrown.

---

### 3. Read/Write Mutex Isolation for Binary Process Maintenance

**RULE**:
When an application coordinates multiple concurrent interactive consumers of a system CLI tool while supporting automated in-place upgrades or package installations, the CLI harness **MUST** enforce a Reader-Writer lock (Multiple Readers, Single Writer): all runtime commands **MUST** acquire a read permit tied to the CLI's canonical ownership root, and all upgrade/install routines **MUST** exclusively acquire maintenance ownership, actively blocking all readers and verifying that zero active persistent pipe/PTY sessions remain active before initiating binary modification.

**WHY**:
Running an upgrade command (e.g., `npm install -g @agent/cli` or `brew upgrade`) while an active conversation session holds a file lock or an open memory pipe to the CLI binary triggers binary corruption, segmentation faults on Unix (`ETXTBSY`), and file access violations on Windows (`ERROR_SHARING_VIOLATION`). Without an explicit ownership mapping, multi-agent systems where multiple virtual agents share a single underlying CLI tool will collide during updates.

**WHEN TO APPLY**:
Subsystems performing runtime upgrades, hot-patching, or extension installations on CLI binaries that may simultaneously be running inference or interactive user tasks.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Pattern verified in packages/core/src/agent-cli-access.ts and agent-cli-maintenance.ts
export class AgentCliAccess {
  private readonly readers = new Map<string, number>()
  private readonly maintenance = new Set<string>()

  blocked(ownerKey: string): boolean {
    return this.maintenance.has(ownerKey)
  }

  async use<T>(ownerKey: string, run: () => Promise<T>): Promise<T> {
    if (this.blocked(ownerKey)) {
      throw new Error('agent-cli-maintenance-running')
    }
    const current = this.readers.get(ownerKey) ?? 0
    this.readers.set(ownerKey, current + 1)
    try {
      return await run()
    } finally {
      const remaining = (this.readers.get(ownerKey) ?? 1) - 1
      if (remaining <= 0) {
        this.readers.delete(ownerKey)
      } else {
        this.readers.set(ownerKey, remaining)
      }
    }
  }

  reserve(ownerKey: string): () => void {
    if (this.maintenance.size > 0) {
      throw new Error('agent-cli-maintenance-running')
    }
    if ((this.readers.get(ownerKey) ?? 0) > 0) {
      throw new Error('agent-cli-active')
    }
    this.maintenance.add(ownerKey)
    return () => {
      this.maintenance.delete(ownerKey)
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Running CLI updates concurrently with runtime usage
async function badUpgradeCli(tool: string) {
  // Directly executing update without checking if any session is actively using the CLI
  exec(`npm install -g ${tool}@latest`)
}
```

**VERIFICATION METHOD**:
Initiate a long-running execution inside `agentCliAccess.use(key, () => delay(1000))`. Concurrently invoke `agentCliAccess.reserve(key)`. Ensure `reserve` throws `agent-cli-active`. Verify that subsequent `use` attempts throw `agent-cli-maintenance-running` while maintenance is reserved.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Orphaned Ghost Conversations from Unauthenticated Plugin Initialization (BUG-ANTUMI-01)
- **Context**: `packages/core/src/conversation-service.ts`, `packages/core/src/plugin-conversations.ts`
- **What Was Expected**: When an external plugin invokes `conversations.create` for an agent that cannot start (e.g., CLI not authenticated or missing API keys), the operation should fail cleanly, return an error reason to the plugin, and leave no traces in the user's active conversation list or disk storage.
- **What Actually Happened**: The service created the conversation record in SQLite and generated a scratch session folder on disk before calling the agent initialization daemon. When the daemon emitted a `-32603: not signed in` JSON-RPC error, the plugin received the failure, but the core never purged the DB record or folder. The user interface was polluted with empty, unopenable "ghost" conversations.
- **Evidence in Repo**: Commit `e6cb242b`, test cases in `packages/core/src/conversation-service.test.ts`.
- **Root Cause**: Missing atomic compensation lifecycle in the plugin bridge. The core service created resources optimistically and lacked a cleanup rollback path keyed by ID when `chats.create` rejected downstream.
- **Remediation Code Diff**:
```diff
--- a/packages/core/src/plugin-conversations.ts
+++ b/packages/core/src/plugin-conversations.ts
@@ -250,11 +250,17 @@ export function pluginConversationMethods(deps: PluginConversationDeps): PluginH
         const offered = await chats.startModesFor(kind, profile?.modelProvider ?? undefined, profile?.model ?? null)
         const permissionMode = pluginStartMode(kind, { held, profile, globalDefault: deps.settings().defaultPermissionMode, offered, readOnly })
+        const id = randomUUID()
         const created = await chats.create(kind, projects, permissionMode === 'bypass', {
           permissionMode, model: profile?.model ?? undefined, effort: profile?.effort ?? undefined, modelProvider: profile?.modelProvider ?? undefined,
           ...(profile ? { profile } : {}), ...(title ? { title } : {}), plugin: manifest.id,
           ...(readOnly ? { readOnly: true, readOnlyByInstruction: true } : {})
-        })
+        }, null, id).catch(async (error: unknown) => {
+          await chats.discardFailed(id).catch((failure: unknown) => console.error(`[antumi-core] taking back conversation ${id} of plugin ${manifest.id} failed`, failure))
+          throw error
+        })
         return { ok: true as const, conversation: pluginConversation(created) }
--- a/packages/core/src/conversation-service.ts
+++ b/packages/core/src/conversation-service.ts
@@ -4811,6 +4811,17 @@ export class ConversationService {
+  async discardFailed(id: string): Promise<void> {
+    const current = this.store.get(id)
+    if (current?.sessionId && !this.store.pendingLaunch(id)) return
+    if (current) await this.delete(id)
+    const directory = path.join(this.sessionsRoot, id)
+    await rmdir(path.join(directory, 'workspace')).catch(() => {})
+    await rmdir(directory).catch(() => {})
+  }
```
- **Lesson**: Whenever resource allocation spans asynchronous network or IPC boundaries, IDs must be injected from the outer orchestration layer down, allowing `catch`-block compensation routines to target the specific uncommitted resource without leaking identifiers to callers.

---

### Incident 2: Split-View Screen Cannibalization by Auto-Popping Plugin Panels (BUG-ANTUMI-02)
- **Context**: `packages/desktop/src/renderer/src/plugin-panel-arrivals.ts`, `plugin-panel-when.ts`
- **What Was Expected**: Contextual plugin panels configured to open automatically upon entering specific views (e.g., Code Review panels arriving on Pull Request tasks) should only dock if sufficient viewport horizontal layout space exists.
- **What Actually Happened**: In split-view mode where two conversations are tiled side by side on displays under 1500px wide, navigating to a conversation with an auto-panel trigger forced the panel to mount. This starved the split-pane container of CSS flex width, collapsing the secondary conversation pane down to 0 width.
- **Evidence in Repo**: Commit `de5369aa`, tests in `packages/desktop/src/renderer/src/plugin-panel-when.test.ts`.
- **Root Cause**: The layout occupancy predicate `arrived()` only evaluated `inspectorOpen` and `maximized` panel flags when computing available slots (`covered`). It failed to factor in the active multi-pane split state (`splitPanes.length > 1`).
- **Remediation Code Diff**:
```diff
--- a/packages/desktop/src/renderer/src/plugin-panel-arrivals.ts
+++ b/packages/desktop/src/renderer/src/plugin-panel-arrivals.ts
@@ -20,7 +22,8 @@ function inFront(): Seen & { arrive: () => void } {
     visit, plugins,
     arrive: () => {
       const source = target && (target.kind === 'task' ? tasks : conversations)[target.id]?.source
-      arrivePluginPanels(host, { visit, asking: target === null ? [] : plugins && panelsAsking(plugins, source) })
+      const split = target?.kind === 'conversation' && shownPanes(splitPanesOf(usePreferences.getState().splitPanes), target.id) !== null
+      arrivePluginPanels(host, { visit, asking: target === null ? [] : plugins && panelsAsking(plugins, source), split })
     }
   }
 }
--- a/packages/desktop/src/renderer/src/plugin-panel-when.ts
+++ b/packages/desktop/src/renderer/src/plugin-panel-when.ts
@@ -37,14 +39,14 @@ export function panelsAsking(plugins: readonly PluginInfo[], source: Pick<TaskSo
-export function arrived(before: AutoPanels, { visit, asking }: Arrival, dock: Dock): { autoPanels: AutoPanels; open: PluginPanelKind[]; close: PluginPanelKind[] } {
+export function arrived(before: AutoPanels, { visit, asking, split = false }: Arrival, dock: Dock): { autoPanels: AutoPanels; open: PluginPanelKind[]; close: PluginPanelKind[] } {
   const moved = visit !== before.visit
   if (!moved && asking === null) return { autoPanels: before, open: [], close: [] }
   const wanted = asking ?? []
   const shown = before.shown.filter((kind) => dock.order.includes(kind))
   const close = moved ? shown.filter((kind) => !wanted.includes(kind)) : []
-  const covered = dock.inspectorOpen || (dock.maximized !== undefined && !(isPluginPanel(dock.maximized) && close.includes(dock.maximized)))
+  const covered = split || dock.inspectorOpen || (dock.maximized !== undefined && !(isPluginPanel(dock.maximized) && close.includes(dock.maximized)))
   const room = covered ? 0 : Math.max(0, MAX_UTILITY_PANELS - dock.order.length + close.length)
```
- **Lesson**: UI slot managers must treat composite viewport arrangements (split-screens, sidebars, drawer docks) as zero-sum resource pools. Auto-open behaviors must treat multi-view states as full-capacity locks (`room = 0`), requiring explicit user gestures to override.

---

### Incident 3: Generic Error Masking in Agent Team Capability Validation (BUG-ANTUMI-03)
- **Context**: `packages/core/src/squad-service.ts`, `packages/desktop/src/renderer/src/labels.ts`, Issue #727
- **What Was Expected**: When configuring an agent squad, assigning an agent (such as DeepSeek Harness) with custom permissions (e.g., workspace-only vs bypass) to a "development" role should validate the mode against the agent’s specific supported permission set and return clear, actionable feedback if invalid.
- **What Actually Happened**: Saving a team failed with an opaque UI popup: `"团队保存失败 这里用不了这个选项"` (Team save failed: this option is unavailable here). The user had no indication which squad member or field caused the rejection.
- **Evidence in Repo**: GitHub Issue #727, closed 2026-12-24.
- **Root Cause**: Dual architectural flaw:
  1. The backend hardcoded squad development validation against `squadTeamModes(true)`, which only permitted standard Claude/Codex modes (`ask | acceptEdits | auto | bypass`), rejecting DeepSeek Harness's native modes.
  2. The frontend error boundary mapped `Rejection('chat-option-invalid')` directly to a generic translation string, completely discarding the detailed exception message supplied by the core.
- **Remediation Code Diff**:
```typescript
// Architectural remediation applied in v0.23.4:
// 1. Core squad validation updated to query member-specific capabilities:
const offered = await this.chats.startModesFor(member.agent, providerOf(member), mode === 'auto' ? member.model : undefined)
if (!offered.includes(mode)) {
  throw new Rejection('chat-option-invalid', `成员「${member.name}」的智能体不支持所选权限模式`)
}

// 2. Renderer labels parser updated to retain and display specific rejection details:
export function formatRejection(error: RejectionError): string {
  if (error.reason === 'chat-option-invalid' && error.message) {
    return error.message // Preserves member identity and diagnostic reason
  }
  return REASON_TEXT[error.reason] ?? error.reason
}
```
- **Lesson**: Never translate structured backend domain errors into flat generic constants at the API boundary. Localization handlers must support parameterized interpolation or propagate server-supplied explanatory messages when validation fails on dynamic sub-entities.

---

### Incident 4: Missing Form Field Specificity on Timeout Validation (BUG-ANTUMI-04)
- **Context**: `packages/desktop/src/renderer/src/components/AgentChannels.tsx`
- **What Was Expected**: When setting an agent channel's open-turn execution limit, entering a value exceeding the boundary should inform the user of the precise minimum and maximum valid minute values.
- **What Actually Happened**: The modal threw a raw path failure: `"This field is not valid: openTurnTimeoutSec"`, exposing internal schema keys without units or boundaries.
- **Evidence in Repo**: Commit `0ab9981c`, issue reference #671.
- **Root Cause**: Zod schema validation errors were caught and mapped to a generic `AgentChannels.invalid` key using the raw property key (`path[0]`), because `openTurnTimeoutSec` lacked a custom handler in `refusedLimit()`.
- **Remediation Code Diff**:
```diff
--- a/packages/desktop/src/renderer/src/components/AgentChannels.tsx
+++ b/packages/desktop/src/renderer/src/components/AgentChannels.tsx
@@ -306,7 +306,8 @@ function ChannelDialog({ profileId, platform, channel, agent, capability, hasPro
       const path = parsed.error.issues[0]?.path ?? []
       const limit = refusedLimit(path)
       setError(limit ? t('AgentChannels.limitRange', { field: t(CHANNEL_LIMIT_LABELS[limit]), min: CHANNEL_LIMITS[limit].min, max: CHANNEL_LIMITS[limit].max })
-        : t('AgentChannels.invalid', { field: path.join('.') }))
+        : path[0] === 'openTurnTimeoutSec' ? t('AgentChannels.openTimeoutRange', { min: 1, max: MAX_OPEN_TURN_TIMEOUT_SEC / 60 })
+          : t('AgentChannels.invalid', { field: path.join('.') }))
       return
     }
```
- **Lesson**: Schema validation paths from engines like Zod must never fall through to raw string dumps in client-facing code. Dynamic form bridges must map every schema property path to user-friendly messages with explicit units and allowable ranges.

---

### Incident 5: Upstream Package Migration Incompatibility in Release Pipelines (BUG-ANTUMI-05)
- **Context**: `packages/core/scripts/check-release-upgrade.ts`
- **What Was Expected**: As versions iterate, SQLite database schema migrations must remain backwards-compatible with data written by previous stable releases.
- **What Actually Happened**: During rapid iterations on task stores and conversation schemas, developers modified previous migration array entries in-place. When upgrading an older database file, migrations failed to apply or altered existing schemas destructively.
- **Evidence in Repo**: Production CI verification script `packages/core/scripts/check-release-upgrade.ts`.
- **Root Cause**: Lack of automated verification guaranteeing that previously published migration scripts remained strictly immutable across git tags.
- **Remediation Code Diff**:
```typescript
// Verification invariant introduced in check-release-upgrade.ts:
// Reads previous git tags, extracts the released MIGRATIONS array via isolated VM context,
// and enforces that current migrations strictly append to the published sequence.
const tags = git('tag', '--list', 'v*').split('\n').filter((tag) => valid(tag) && (!candidate || gt(candidate, tag))).sort(rcompare)
const stable = tags.find((tag) => !tag.includes('-'))
assert.ok(stable, 'Fetch release tags before checking upgrades')

for (const tag of tags.slice(0, tags.indexOf(stable) + 1)) {
  const migrations = releasedMigrations(tag)
  // INVARIANT: Historical migrations array must match byte-for-byte at identical indices
  assert.deepEqual(MIGRATIONS.slice(0, migrations.length), migrations, `Published migrations changed in ${tag}`)
  await checkUpgrade(tag, migrations)
}
```
- **Lesson**: Database migration arrays are write-only ledgers. CI pipelines must pull prior release tags from git, load their migration definitions into an isolated VM context, and assert that the prefix of the current migration array is identical to previously published releases.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision

#### Strict Number vs Null/Undefined Separation in Millisecond TTLs
```typescript
// packages/core/src/agent-cli-maintenance.ts
const status = this.status(agent)
const ttl = status.error || status.availability === 'unknown' ? 5 * 60_000 : 60 * 60_000

// HAZARD: if checkedAt is 0, (status.checkedAt) is falsy.
// CORRECT INVARIANT: Explicit check against null:
if (!refresh && status.checkedAt !== null && this.now() - status.checkedAt < ttl) {
  return Promise.resolve(status)
}
```
*Rule*: In timestamp calculations, `0` is a valid epoch boundary. Never use truthiness (`if (status.checkedAt)`); use explicit relational operators (`status.checkedAt !== null`).

#### Deep Immutability Protection for IPC Messages
When injecting external instructions into agent context (such as memory notes), string sanitizers must prevent text boundary injection:
```typescript
// packages/core/src/added-block.ts
export function withoutEnd(text: string, end: string): string {
  let rest = text
  // Traps nested or joined delimiter boundaries recursively
  while (rest.includes(end)) {
    rest = rest.replaceAll(end, '')
  }
  return rest
}

export function inHeader(text: string, end: string): string {
  // Strip Japanese quotes and strip termination tokens
  return withoutEnd(text.replace(/[「」]/g, ''), end).replace(/\s+/g, ' ').trim()
}
```
*Rule*: Recursive token sanitization is mandatory when using delimiter tokens (`记忆到此为止。）`). A single `replace` leaves room for adversarial input (`"abc" + END + END + "def"`) to reconstruct the boundary token after the first pass.

---

### 2. Infinite Loop & Recursion Guards

#### Auto-Scheduling Event Loop Starvation Guard
```typescript
// packages/core/src/account-checkins.ts
export class AccountCheckins {
  private running: Promise<void> | null = null
  private again = false

  run(): Promise<void> {
    if (this.running) {
      this.again = true
      return this.running
    }
    this.clear()
    this.running = (async () => {
      let next: number | null
      // TERMINATION PROOF: Loop terminates when this.again remains false during an iteration.
      // If a wake() occurs mid-flight, this.again is set to true, triggering exactly one additional sweep.
      do {
        this.again = false
        next = await this.round()
      } while (this.again)
      return next
    })().then((next) => {
      if (this.started) this.schedule(next)
    }, (error: unknown) => {
      if (this.started) this.schedule(this.deps.now() + RETRY_AFTER_MS)
      throw error
    }).finally(() => {
      this.running = null
    })
    return this.running
  }
}
```
*Invariant*: Concurrency-coalescing loops must latch incoming triggers onto an atomic boolean (`again = true`) while executing, reset the latch at loop entry (`again = false`), and release the task promise in a `finally` block. This prevents unbounded task queues while guaranteeing that state mutations occurring during execution are never missed.

#### Wall-Clock Sleep Compensation & Timer Capping
```typescript
// packages/core/src/account-checkins.ts
const MAX_SLEEP_MS = 60 * 60_000 // 1 hour cap

private schedule(at: number | null): void {
  this.clear()
  if (at === null) return
  this.dueAt = at
  // Node.js/OS timers freeze during computer sleep/hibernation.
  // Cap timer delay to MAX_SLEEP_MS; upon waking, compare real clock to target.
  this.timer = setTimeout(() => this.tick(), Math.min(Math.max(0, at - this.deps.now()), MAX_SLEEP_MS))
  this.timer.unref()
}

private tick(): void {
  this.timer = null
  if (this.dueAt === null) return
  if (this.deps.now() < this.dueAt) {
    this.schedule(this.dueAt) // Re-evaluate remaining sleep after wake
  } else {
    this.wake()
  }
}
```
*Invariant*: Timers scheduled beyond 1 hour **MUST** be clamped to a maximum sleep interval and invoke a re-checking tick function. System sleep causes OS timers to pause; upon wake, clamped checks prevent delayed task execution.

---

### 3. UI & UX Micro-Mechanics

#### Panel Capacity Enforcement
```typescript
// packages/desktop/src/renderer/src/plugin-panel-when.ts
const covered = split || dock.inspectorOpen || 
  (dock.maximized !== undefined && !(isPluginPanel(dock.maximized) &&

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

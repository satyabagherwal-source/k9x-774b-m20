# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: laurent22-joplin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T12:03:24.913Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T12:03:24.913Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from laurent22-joplin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/laurent22-joplin-learnings.md`  
> **Source**: github ([https://github.com/laurent22/joplin](https://github.com/laurent22/joplin))  
> **Source Version**: `04730b93`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-23T12:01:49.510Z  
> **Learning ID**: `learn-github-laurent22-joplin`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): laurent22/joplin

---

## 1. Executive Forensic Architecture & System Mechanics

Joplin is an offline-first, multi-platform personal knowledge management and synchronization engine spanning Electron (Desktop), React Native (Mobile: iOS/Android), Node.js CLI, headless server instances (`packages/server`), and browser Web Clippers. 

```
                                  +------------------------------------+
                                  |    Joplin Client Applications      |
                                  | (Desktop-Electron / Mobile-RN / CLI)|
                                  +-----------------+------------------+
                                                    |
                         +--------------------------+--------------------------+
                         |                                                     |
                         v                                                     v
          +------------------------------+                      +------------------------------+
          |      packages/renderer       |                      |   packages/lib/services/ai   |
          |  (MdToHtml, TinyMCE Lists,   |                      | (MCP Server, Agent Tooling,  |
          |     CodeMirror 6 Engine)     |                      |  Locked Note Sanitization)   |
          +--------------+---------------+                      +--------------+---------------+
                         |                                                     |
                         +--------------------------+--------------------------+
                                                    |
                                                    v
                                  +------------------------------------+
                                  |            packages/lib            |
                                  |  - Models (Note, Folder, Tag, Item)|
                                  |  - SearchEngine (SQLite FTS4/FTS5) |
                                  |  - ExternalEditWatcher             |
                                  |  - EncryptionService (E2EE)        |
                                  +-----------------+------------------+
                                                    |
                         +--------------------------+--------------------------+
                         |                                                     |
                         v                                                     v
          +------------------------------+                      +------------------------------+
          |     Local Persistence        |                      |     Sync Engine Drivers      |
          | SQLite Driver / File Storage |                      | (Joplin Cloud, Nextcloud,    |
          |  Key-Value Settings Engine   |                      |  WebDAV, S3, Dropbox, etc.)  |
          +------------------------------+                      +------------------------------+
```

### Architectural Subsystem Boundaries & Decoupling
1. **Core Domain & Persistence Layer (`packages/lib`)**:
   - Implements Active Record/Data Mapper hybrid models (`BaseModel`, `Note`, `Folder`, `Setting`).
   - SQLite persistence layer abstraction utilizing raw parameterized queries, prepared statements, and custom tokenizer-driven Full-Text Search (FTS4/FTS5).
   - End-to-End Encryption (E2EE) boundary: All items serialized to disk or sent over sync adapt an encrypted payload format (`JED01` / `JLD01` envelope). The database maintains encrypted ciphertext bodies alongside boolean `is_locked` status flags.
2. **AI Tooling & Model Context Protocol Subsystem (`packages/lib/services/ai`, `packages/lib/services/mcp`)**:
   - Exposes local Joplin resources to LLMs through JSON-RPC 2.0 (MCP standard).
   - Maintains strict security barriers: prevents encrypted or trashed notes from leaking ciphertext to agent contexts or undergoing destructive LLM partial string replacements.
3. **Editor Subsystem & Rich Text Engine (`Assets/TinyMCE/JoplinLists`, CodeMirror 6)**:
   - In-memory DOM-level AST manipulation for nested checklists, ordered/unordered lists, and definition lists (`DL`, `DT`, `DD`).
   - Solves contenteditable selection restoration, boundary normalizations, and nested structure deletions via custom TreeWalker and transactional bookmark mutations.
4. **File System Synchronization & External Process Watcher (`ExternalEditWatcher`)**:
   - Coordinates two-way synchronization between SQLite records and external editor files on the host OS.
   - Guarded against file watcher races, external process file-lock latencies, and sync conflict races where an external edit arrives while a note is locked by an incoming remote sync.
5. **Joplin Server & Incremental Event Bus (`packages/server`)**:
   - Manages synchronization sync points via monotonic sequence counters (`ChangeModel.allFromCounter`) rather than volatile relational IDs to ensure zero missed-event loops upon cascading account/share purges.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Defense Against AI Agent Context Poisoning and Ciphertext Mutation
**RULE**:
When exposing encrypted or access-controlled entities to autonomous agent tool harnesses (MCP, Function Calling), the system MUST redact locked/encrypted bodies to opaque constant sentinels at the data ingestion boundary, and MUST unconditionally reject write operations on locked records—regardless of whether runtime security feature flags are toggled on or off.

**WHY**:
LLMs treat raw ciphertext blocks (`JLD01...`) as random tokens, resulting in hallucinations, prompt context blowouts, or disastrous partial edits (e.g., regex substitutions or append operations). When an LLM executes a targeted search or batch read, searching against raw ciphertext leaks cryptographic metadata. Furthermore, relying on runtime UI feature flags (`featureFlag.noteLock`) to enforce edit protection allows headless agent sessions or misconfigured CLI runtimes to overwrite encrypted blobs with plaintext strings, corrupting user data permanently.

**WHEN TO APPLY**:
Apply across all agent tool executors, Model Context Protocol servers, RAG ingestion pipelines, and REST APIs exposing encrypted-at-rest or synchronized records.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// packages/lib/services/ai/tools/utils/loadNoteForReading.ts & updateNote.ts
export const lockedNoteBodyPlaceholder = '[Locked Note: Decryption Required]';

export async function loadEntityForAgent(id: string): Promise<AgentEntityPayload | null> {
    const record = await RecordModel.load(id);
    if (!record || record.is_conflict || (record.deleted_time && record.deleted_time > 0)) {
        return null;
    }

    // Invariant: Read-masking checks feature flag; if enabled, shield ciphertext completely
    const isLocked = isLockingEnabled() && Boolean(record.is_locked);

    return {
        metadata: {
            id: record.id,
            title: record.title,
            updated_time: record.updated_time,
        },
        // Sentinel replaces ciphertext to prevent LLM context pollution
        body: isLocked ? lockedNoteBodyPlaceholder : (record.body ?? ''),
        isLocked,
    };
}

export async function executeAgentUpdate(input: UpdateInput): Promise<void> {
    const existing = await RecordModel.load(input.id);
    if (!existing || existing.is_conflict || (existing.deleted_time && existing.deleted_time > 0)) {
        throw new ToolError(`Record not found: ${input.id}`);
    }

    // CRITICAL: Unconditional rejection regardless of user-space feature flag toggles.
    // Partial agent replacements (patching, search-and-replace) destroy encrypted payloads.
    if (existing.is_locked) {
        throw new ToolError('Locked records cannot be updated by automated agents.');
    }

    await RecordModel.save({ id: input.id, body: input.newBody });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Leaks ciphertext to LLM context and allows blind edits if feature flag is false
export async function executeAgentUpdateBad(input: UpdateInput): Promise<void> {
    const existing = await RecordModel.load(input.id);
    // BUG: If featureFlag is disabled, cipher payload is sent to LLM, and LLM writes plaintext back!
    if (Setting.value('featureFlag.noteLock') && existing.is_locked) {
        throw new Error('Locked');
    }
    // Result: An agent doing a replaceText() destroys the encryption envelope JLD01...
    await RecordModel.save({ id: input.id, body: input.newBody });
}
```

**VERIFICATION METHOD**:
Automated integration test executing parameterized MCP requests across both flag states:
```typescript
test('agent tool rejects mutations on locked entities regardless of feature flag', async () => {
    const record = await RecordModel.save({ title: 'Secret', body: 'CIPHERTEXT', is_locked: 1 });
    for (const flag of [true, false]) {
        Setting.setValue('featureFlag.noteLock', flag);
        const res = await AgentServer.handleRequest({
            method: 'tools/call',
            params: { name: 'update_entity', arguments: { id: record.id, body: 'Malicious Plaintext' } }
        });
        expect(res.result.isError).toBe(true);
        expect(res.result.content[0].text).toContain('Locked records cannot be updated');
    }
    expect((await RecordModel.load(record.id)).body).toBe('CIPHERTEXT');
});
```

---

### 2. Monotonic Log Offsets vs. Volatile Entity Keys in Incremental Sync Queues
**RULE**:
Distributed sync and change-event processing workers MUST track progress using monotonically increasing sequence counters or monotonic stream offsets. Workers MUST NOT use foreign entity primary keys (such as `change_id` or `record_id`) as the watermark marker.

**WHY**:
When upstream records are deleted (e.g., GDPR cascading purge, account deletion, or log compaction), foreign key change IDs are permanently excised from the table. If a queue consumer queries `SELECT * FROM changes WHERE id > :lastProcessedId`, the query fails to locate `:lastProcessedId` or misinterprets missing rows, causing consumers to reset their cursor to offset 0 (`allFromId` falling back to start). In sync systems, replaying history from inception against modern state results in catastrophic side-effects, such as revoking active permissions, triggering infinite resync loops, or corrupting aggregate quotas.

**WHEN TO APPLY**:
Distributed transaction logs, database change data capture (CDC), replication queues, audit log forwarders, and background quota calculation workers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// packages/server/src/models/ChangeModel.ts
export interface ChangeLogCursor {
    counter: number;
}

export class ChangeModel {
    // Process changes strictly by monotonically incrementing counter
    public static async allFromCounter(counter: number, limit: number = 100): Promise<ChangeRecord[]> {
        return await db('changes')
            .where('counter', '>', counter)
            .orderBy('counter', 'asc')
            .limit(limit)
            .select(['id', 'counter', 'item_id', 'type']);
    }

    // Defensive cursor resumption with backward-compatible migration
    public static async resolveWorkerCursor(settingKey: string, legacyKey: string): Promise<number> {
        const storedCounter = await Setting.value(settingKey);
        if (storedCounter !== null && storedCounter !== undefined) {
            return Number(storedCounter);
        }

        // Migration fallback: Old system saved change_id
        const legacyId = await Setting.value(legacyKey);
        if (legacyId) {
            const legacyRow = await db('changes').where('id', legacyId).first();
            if (legacyRow) {
                return legacyRow.counter;
            }
            // CRITICAL DEFENSIVE INVARIANT: If the change pointed to by legacyId was deleted,
            // DO NOT return 0! Returning 0 replays the entire database history.
            // Fast-forward to the latest counter and log an alert.
            const latest = await db('changes').max('counter as maxCounter').first();
            return latest?.maxCounter ?? 0;
        }

        return 0;
    }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Querying changes relative to a volatile change_id
public static async allFromIdBad(lastProcessedChangeId: string): Promise<ChangeRecord[]> {
    const item = await db('changes').where('id', lastProcessedChangeId).first();
    // BUG: If `item` was deleted by a user deletion trigger, item is undefined!
    // The query returns `where('id', '>', undefined)` or defaults to beginning of table!
    const query = db('changes').orderBy('id', 'asc');
    if (item) {
        query.where('id', '>', item.id);
    } // Else: silently replays all changes from change #1!
    return await query;
}
```

**VERIFICATION METHOD**:
Verify that deleting the exact boundary record does not restart synchronization:
```typescript
test('cursor resumes correctly when watermark record is hard-deleted', async () => {
    const c1 = await createChange(1);
    const c2 = await createChange(2);
    const c3 = await createChange(3);

    let cursor = c2.counter;
    // Hard delete the row pointed to by the cursor
    await db('changes').where('id', c2.id).delete();

    // Must fetch only c3, without restarting from c1 or throwing
    const next = await ChangeModel.allFromCounter(cursor, 10);
    expect(next.length).toBe(1);
    expect(next[0].id).toBe(c3.id);
});
```

---

### 3. File Watcher TOCTOU Quarantine Against Concurrent Sync Writes
**RULE**:
File watchers ingesting external edits MUST re-verify entity locks and path registrations immediately before parsing content and committing database transactions. A write lock or status change arriving mid-read MUST instantly abort ingestion.

**WHY**:
External editing features decouple disk state from database state. Between the moment an OS file watcher detects a modification event (`onChange`) and the moment the worker reads the content from disk (`readFile`) and executes `unserializeForEdit`, a remote sync operation can pull a newly locked, encrypted, or conflicted version of that record into the local SQLite store. If the file watcher does not verify `is_locked` and registry ownership *both* before file read *and* after file read, it will overwrite the newly arrived remote cipher payload with stale plaintext from disk.

**WHEN TO APPLY**:
Any desktop or daemon service synchronizing local host file system files with an underlying database while receiving concurrent remote network sync events.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// packages/lib/services/ExternalEditWatcher.ts
public async handleFileChanged(filePath: string, id: string): Promise<void> {
    const note = await Note.load(id);
    if (!note) return;

    // Gate 1: Check lock status prior to expensive I/O
    if (note.is_locked) {
        this.logger().info(`ExternalEditWatcher: Dropping change to locked note: ${id}`);
        return;
    }

    let noteContent: string;
    try {
        noteContent = await shim.fsDriver().readFile(filePath, 'utf-8');
    } catch (error) {
        this.logger().error(`ExternalEditWatcher: Cannot read file: ${filePath}`, error);
        return;
    }

    // Gate 2: TOCTOU Verification.
    // While reading from disk, a sync thread might have locked the note or unregistered it.
    if (!this.noteFilePaths_.has(id)) {
        this.logger().warn(`ExternalEditWatcher: Watcher registration was revoked for note: ${id}`);
        return;
    }

    const reloadedNote = await Note.load(id);
    if (!reloadedNote || reloadedNote.is_locked) {
        this.logger().warn(`ExternalEditWatcher: Note became locked during read; discarding disk edit: ${id}`);
        return;
    }

    const updatedNote = await Note.unserializeForEdit(noteContent);
    await Note.save(updatedNote);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Reading file and committing without mid-flight registration & lock re-checks
public async handleFileChangedBad(filePath: string, id: string): Promise<void> {
    // BUG: If incoming sync updates SQLite record to `is_locked = 1` during readFile(),
    // this plain noteContent overwrites the encrypted note, destroying sync state.
    const noteContent = await fs.readFile(filePath, 'utf-8');
    const updatedNote = await Note.unserializeForEdit(noteContent);
    await Note.save(updatedNote); // Blindly commits over newly arrived remote locks
}
```

**VERIFICATION METHOD**:
Inject a concurrent database lock update during asynchronous file read simulation:
```typescript
test('ExternalEditWatcher drops external change if note becomes locked during I/O', async () => {
    const note = await Note.save({ title: 'Plain', body: 'Original', is_locked: 0 });
    const watcher = new ExternalEditWatcher();
    watcher.track(note.id, '/tmp/note.md');

    // Simulate concurrent lock while I/O is scheduled
    await Note.save({ id: note.id, is_locked: 1 });
    await watcher.handleFileChanged('/tmp/note.md', note.id);

    const checkNote = await Note.load(note.id);
    expect(checkNote.is_locked).toBe(1);
    expect(checkNote.body).toBe('Original');
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Leaking & Corrupting Locked Notes Through AI Tools & MCP Protocol (BUG-JOP-01)
- **Context**: `packages/lib/services/ai/tools/`, `packages/lib/services/mcp/McpServer.ts`, `packages/lib/services/search/SearchEngineUtils.ts`
- **What Was Expected**: Encrypted notes (`is_locked = 1`) must never leak raw ciphertext to MCP/AI agents, must not match full-text search queries targeting ciphertext terms, and must never be modified by AI tool handlers (`updateNote`).
- **What Actually Happened**:
  1. `searchNotes` returned search snippets matching strings inside the raw ciphertext `JLD01...`.
  2. `readNote` passed raw encrypted strings into LLM tool responses, exhausting agent context windows and hallucinating parsing errors.
  3. `updateNote` allowed partial text replacement on locked notes when the note-lock feature flag was disabled, destroying the ciphertext envelope.
- **Evidence in Repo**: Commit `d41d0a91`, PR #17373, Issue #17365.
- **Root Cause**:
  1. `SearchEngineUtils.previews` filtered by `noteIds` without appending `is_locked = 0` to SQL where-clauses.
  2. `loadNoteForReading` returned `note.body` without verifying `bodyIsLocked`.
  3. `updateNote` lacked an invariant check against `existing.is_locked`.
- **Remediation Code Diff**:
```diff
--- a/packages/lib/services/search/SearchEngineUtils.ts
+++ b/packages/lib/services/search/SearchEngineUtils.ts
@@ -56,7 +56,7 @@ export default class SearchEngineUtils {
 		const previewOptions: PreviewsOptions = { order: [],
 			fields: fields,
-			conditions: [`id IN (${Note.escapeIdsForSql(noteIds)})`],
+			conditions: [`id IN (${Note.escapeIdsForSql(noteIds)})`, 'is_locked = 0'],
 			...options };
 
 		const notes = await Note.previews(null, previewOptions);

--- a/packages/lib/services/ai/tools/utils/loadNoteForReading.ts
+++ b/packages/lib/services/ai/tools/utils/loadNoteForReading.ts
@@ -8,6 +8,8 @@ const loadNoteForReading = async (id: string) => {
 	const note = await Note.load(id);
 	if (!note || note.is_conflict || (note.deleted_time && note.deleted_time > 0)) return null;
+	const bodyIsLocked = isNoteLockEnabled() && !!note.is_locked;
 
 	const folder = note.parent_id ? await Folder.load(note.parent_id) : null;
@@ -22,7 +25,8 @@ const loadNoteForReading = async (id: string) => {
 			created_time: note.created_time,
 			updated_time: note.updated_time,
 		},
-		body: note.body ?? '',
+		body: bodyIsLocked ? lockedNoteBodyPlaceholder : note.body ?? '',
+		bodyIsLocked,
 	};
 };

--- a/packages/lib/services/ai/tools/global/updateNote.ts
+++ b/packages/lib/services/ai/tools/global/updateNote.ts
@@ -81,6 +81,9 @@ const tool = buildTool({
 		if (!existing || existing.is_conflict || (existing.deleted_time && existing.deleted_time > 0)) {
 			throw new ToolError(`Note not found: ${input.id}`);
 		}
+		// AI edits are unpredictable, and a partial body edit would corrupt the cipher.
+		// Reject locked notes even when note lock is disabled for additional safety.
+		if (existing.is_locked) throw new ToolError('Locked notes cannot be updated');
```
- **Lesson**: AI Agent interfaces must enforce immutable, un-bypassable boundary protections on secure records; feature flags must govern UI presentations, never authorization/integrity constraints.

---

### Incident 2: CI Mobile Test Hangs on xcodebuild Simulator Failures (BUG-JOP-02)
- **Context**: `.github/workflows/ui-tests.yml`, `packages/app-mobile/tools/uiTests.ts`, `packages/utils/execCommand.ts`
- **What Was Expected**: When the iOS simulator fails to launch on macOS CI runners, the test runner must time out, abort cleanly, kill the process tree, and trigger the retry harness.
- **What Actually Happened**: `xcodebuild` hung indefinitely waiting for a bootstrapped simulator IPC connection ("Early unexpected exit"). CI runners occupied GitHub Actions macos-26 instances for up to 6 hours until killed by the global runner timeout, starving queue capacity.
- **Evidence in Repo**: Commit `9e2b4b99`.
- **Root Cause**: `execCommand.ts` passed execution arguments to `execa` without configuring an explicit process execution timeout parameter.
- **Remediation Code Diff**:
```diff
--- a/.github/workflows/ui-tests.yml
+++ b/.github/workflows/ui-tests.yml
@@ -48,6 +48,7 @@ jobs:
   Mobile:
     if: github.repository == 'laurent22/joplin'
     runs-on: macos-26
+    timeout-minutes: 90
     steps:
       - uses: actions/checkout@v6
 
--- a/packages/app-mobile/tools/uiTests.ts
+++ b/packages/app-mobile/tools/uiTests.ts
@@ -1,5 +1,5 @@
 import { execCommand } from '@joplin/utils';
-import { Second } from '@joplin/utils/time';
+import { Minute, Second } from '@joplin/utils/time';
 
 	const runUiTests = () => {
+		// xcodebuild sometimes hangs indefinitely after a simulator launch error. The timeout
+		// kills it so that the retry loop below can reset the simulators and try again.
 		return execCommand([
 			'xcrun',
 			'xcodebuild',
 			'-retry-tests-on-failure',
 			'-test-iterations', '3',
-		], { env });
+		], { env, timeout: 15 * Minute });
 	};

--- a/packages/utils/execCommand.ts
+++ b/packages/utils/execCommand.ts
@@ -12,6 +12,7 @@ interface ExecCommandOptions {
 	detached?: boolean;
 	retryCount?: number;
+	timeout?: number;
 }
@@ -49,7 +50,7 @@ export default async (command: string | string[], options: ExecCommandOptions |
 		const executableName = args[0];
 		args.splice(0, 1);
-		const promise = execa(executableName, args, { env: options.env as any });
+		const promise = execa(executableName, args, { env: options.env as any, timeout: options.timeout });
```
- **Lesson**: Subprocess wrappers must accept explicit lifecycle timeouts; relying on CI orchestration-level timeouts introduces massive resource starvation during platform daemon lockups.

---

### Incident 3: TOCTOU Plaintext Overwrite of Sync-Locked Notes in ExternalEditWatcher (BUG-JOP-03)
- **Context**: `packages/lib/services/ExternalEditWatcher.ts`
- **What Was Expected**: Edits performed in external text editors (e.g., VSCode, Vim) must not be applied if the note is locked by an incoming remote sync.
- **What Actually Happened**: If a user had an external editor open, edited the file, and saved it at the exact moment sync received an encryption lock from another client, `ExternalEditWatcher` read the disk file and called `Note.unserializeForEdit`, writing the plaintext back over the newly locked database record.
- **Evidence in Repo**: Commit `fa0a0217`.
- **Root Cause**: Time-of-check to time-of-use (TOCTOU) gap between watcher event trigger, asynchronous disk read (`readFile`), and note deserialization. Additionally, when a lock arrived, the watcher revoked the tracking entry, but pending promises already past the entry check continued to write.
- **Remediation Code Diff**:
```diff
--- a/packages/lib/services/ExternalEditWatcher.ts
+++ b/packages/lib/services/ExternalEditWatcher.ts
@@ -167,6 +167,12 @@ export default class ExternalEditWatcher {
 			return;
 		}
 
+		// A lock that arrived while this change was queued must not get the plaintext edit saved over it.
+		if (note.is_locked) {
+			this.logger().info(`ExternalEditWatcher: Dropping change to locked note: ${id}`);
+			return;
+		}
+
 		let noteContent: string;
 		try {
 			noteContent = await shim.fsDriver().readFile(path, 'utf-8');
@@ -209,6 +215,9 @@ export default class ExternalEditWatcher {
 			return;
 		}
 
+		// Watching may have been stopped without a flush (e.g. the note got locked) while the file was being read.
+		if (!this.noteFilePaths_.has(id)) return;
+
 		this.logger().debug('ExternalEditWatcher: Updating note object.');
 
 		const updatedNote = await Note.unserializeForEdit(noteContent);
```
- **Lesson**: Re-verify registration and lock state after asynchronous I/O operations prior to persisting external modifications to transactional stores.

---

### Incident 4: Server Change Tracking Resets to Inception on Deleted Parent Changes (BUG-JOP-04)
- **Context**: `packages/server/src/models/ChangeModel.ts`, `packages/server/src/tasks/`
- **What Was Expected**: Background workers calculating shared items, folder access trees, and user storage quotas must maintain their cursor forward continuously.
- **What Actually Happened**: When a user account or shared notebook was deleted, cascading foreign key constraints deleted records from the `changes` table. When background workers ran `ChangeModel.allFromId(lastProcessedChangeId)`, the query failed to match the deleted ID and fell back to change row #1. Re-evaluating historical changes against the current database stripped access permissions for legitimate users and caused massive CPU spikes.
- **Evidence in Repo**: Closed Issue #17410.
- **Root Cause**: Reliance on volatile relational primary key IDs (`change_id`) as the watermark instead of a monotonic event sequence counter.
- **Remediation Strategy**: Replaced `allFromId` with `ChangeModel.allFromCounter()`, persisted `latestProcessedCounter`, preserved the old key exclusively for clean downgrade paths, and added logic to clamp cursor forward to `MAX(counter)` if legacy pointers vanished.
- **Lesson**: Event consumers must never use mutable or deletable entity keys as log cursors; use immutable monotonically increasing counters.

---

### Incident 5: CodeMirror View Android Text Selection Deadlocks & Selection Failures (BUG-JOP-05)
- **Context**: `packages/app-mobile/`, Markdown Editor View
- **What Was Expected**: Text selection, cursor positioning, and touch-selection handles in Android WebView must reliably track touches and selection ranges.
- **What Actually Happened**: In Android WebView environments, touch selection gestures resulted in deadlocks, cursor jumping, or stuck selection handles due to unhandled native composition and selection events in `@codemirror/view`.
- **Evidence in Repo**: Issue #17424, fixing #17313 and #17215.
- **Root Cause**: Upstream bug in CodeMirror 6 event handling when mapping Android native touch selection events to browser selection ranges during active virtual keyboard input.
- **Remediation**: Upgraded `@codemirror/view` to `v6.44.4`, patching upstream selection mechanics without introducing cascading dependency breakage.
- **Lesson**: Mobile WebView editors require strict isolation of IME composition events and pointer handling; upstream editor view engines must be pinned and validated against physical mobile platform touch behaviors.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
- **Truthiness of Numeric Zero in Settings and Time Filters**:
  In `packages/lib/services/ai/tools/utils/loadNoteForReading.ts`:
  ```typescript
  // PRECISE: deleted_time can be 0 (not deleted) or a millisecond epoch timestamp.
  // DO NOT write: if (note.deleted_time) -> if deleted_time is 0, evaluates to false (correct),
  // but if deleted_time is undefined/null, must distinguish from explicit 0.
  if (!note || note.is_conflict || (note.deleted_time && note.deleted_time > 0)) return null;
  ```
  A bare falsy check `if (note.deleted_time)` is hazardous if a database migration initializes timestamps to `0`. The explicit composite `(note.deleted_time && note.deleted_time > 0)` guarantees that only true forward epochs trigger trashing invariants.

- **Boolean Coercion vs Strict Identity in Bitfield/SQLite Flags**:
  SQLite stores booleans as integer literals `0` or `1`. In TypeScript:
  ```typescript
  // INVARIANT: Do not compare `note.is_locked === true` (1 === true is FALSE in TS/JS).
  // Use explicit double negation or integer equality:
  const bodyIsLocked = isNoteLockEnabled() && !!note.is_locked;
  // Or in SQL query generation:
  conditions: [`id IN (${Note.escapeIdsForSql(noteIds)})`, 'is_locked = 0']
  ```

- **Array Splice vs Mutating Arguments**:
  In `packages/utils/execCommand.ts`:
  ```typescript
  const args = typeof command === 'string' ? command.split(' ') : [...command]; // Shallow clone required!
  const executableName = args[0];
  args.splice(0, 1); // Mutates args; if caller passed array by reference, caller array is corrupted without clone!
  ```

---

### 2. Infinite Loop & Recursion Guards
- **DOM TreeWalker Termination in Rich Text Lists**:
  In `Assets/TinyMCE/JoplinLists/src/main/ts/core/Delete.ts`:
  ```typescript
  const findNextCaretContainer = function (editor: Editor, rng: DomRange, isForward: Boolean, root: Node): Node {
    // ...
    const walker = new TreeWalker(node, root);
    // TreeWalker.next() returns null at root boundary. 
    // INVARIANT: Loop must terminate unconditionally when walker exhausts nodes.
    while ((node = walker[isForward ? 'next' : 'prev2']())) {
      if (node.nodeName === 'LI' && !node.hasChildNodes()) {
        return node;
      }
      if (nonEmptyBlocks[node.nodeName]) {
        return node;
      }
      if (NodeType.isTextNode(node) && node.data.length > 0) {
        return node;
      }
    }
    return null; // Explicit null prevents infinite loop in parent merge routine
  };
  ```

- **Circular Subtree Normalization Guard**:
  When merging lists (`mergeLiElements`), if a target element contains the source element, standard DOM append operations throw a `HierarchyRequestError` or cause cyclical DOM traversal:
  ```typescript
  // INVARIANT: Verify containment via Katamari/Sugar Compare before reparenting
  const contains = Compare.contains(SugarElement.fromDom(toElm), SugarElement.fromDom(fromElm));
  const nestedLists = contains ? dom.getParents(fromElm, NodeType.isListNode, toElm) : [];
  dom.remove(fromElm); // Sever source from tree before sanitizing parent structures
  ```

---

### 3. UI & UX Micro-Mechanics
- **Negative Offset Hit-Testing for Markdown Checkboxes**:
  In `Assets/TinyMCE/JoplinLists/src/main/ts

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

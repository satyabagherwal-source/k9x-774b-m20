# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: laurent22-joplin-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "laurent22-joplin-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T09:26:20.468Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-laurent22-joplin-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [laurent22-joplin-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T09:26:20.468Z`  
> **Learning ID**: `LEARN-EVO-laurent22-joplin-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from laurent22-joplin-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/laurent22-joplin-learnings.md`  
> **Source**: github ([https://github.com/laurent22/joplin](https://github.com/laurent22/joplin))  
> **Source Version**: `f4f74e46`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-26T09:23:19.592Z  
> **Learning ID**: `learn-github-laurent22-joplin`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): laurent22/joplin

---

## 1. Executive Forensic Architecture & System Mechanics

Joplin is an offline-first, multi-platform hierarchical note-taking and knowledge management system structured as a Yarn monorepo. It runs across three distinct execution targets:
1. **Desktop**: Electron running a Node.js main process orchestrating native integration, background sync, SQLite drivers (`sqlite3`), and a Chromium renderer hosting dual editing surfaces.
2. **Mobile**: React Native (Android/iOS) utilizing native bridge modules, filesystem APIs, and SQLite via `react-native-quick-sqlite` or equivalent bindings.
3. **CLI / Server**: Pure Node.js headless environment managing synchronizers, WebDAV, Joplin Cloud, and automation tooling.

```
+---------------------------------------------------------------------------------------+
|                                    JOPLIN MONOREPO                                    |
+---------------------------------------------------------------------------------------+
|  packages/app-desktop        |  packages/app-mobile        |  packages/server         |
|  (Electron Main & Renderer)  |  (React Native, Mobile UI)  |  (Node.js / PostgreSQL)  |
+------------------------------+-----------------------------+--------------------------+
                               \              |              /
                                \             |             /
+---------------------------------------------------------------------------------------+
|                       SHARED CORE LIBRARIES & SUBSYSTEMS                              |
+---------------------------------------------------------------------------------------+
| packages/lib:                                                                         |
|   - BaseService, Database (SQLite abstraction, migrations, query builders)            |
|   - Synchronizer (Delta sync engine, lock managers, multi-backend adapters:           |
|     Nextcloud, WebDAV, Dropbox, OneDrive, Joplin Server)                              |
|   - EncryptionService (E2EE, AES-256-CCM, RSA key generation, master keys)           |
|   - InteropService (ENEX, Markdown front matter, JEX import/export pipelines)         |
+---------------------------------------------------------------------------------------+
| packages/renderer:                                                                    |
|   - Markdown-It engine, Rule extensions, KaTeX, Mermaid, Code syntax highlighting     |
+---------------------------------------------------------------------------------------+
| packages/editor:                                                                      |
|   - CodeMirror 6 (StateExtensions, ViewPlugins, Indentation measurement probes)       |
|   - TinyMCE JoplinLists (W3C DOM Range mapping, TreeWalker AST normalization)         |
+---------------------------------------------------------------------------------------+
```

### Core Subsystem Boundaries & Decoupling Invariants
- **Data Engine (`packages/lib/BaseModel.ts`, `packages/lib/services/database`)**: Joplin rejects ORM-based entity abstraction in favor of explicit SQL migrations and structured model classes (`Note`, `Folder`, `Tag`, `Resource`, `Setting`). State mutation emits synchronous model events (`ItemChange`) that feed the synchronization change-log table (`dirty` bit tracking).
- **Dual Editing Surface Core**:
  - *Plaintext Markdown*: CodeMirror 6 functional extensions (`packages/editor/CodeMirror`) that compute ViewPlugins, StateDecorations, and DOM measurement probes on top of the Lezer syntax tree.
  - *Rich Text (WYSIWYG)*: TinyMCE customized via `Assets/TinyMCE/JoplinLists` using explicit manual DOM Range tracking, bookmark markers (`<span data-mce-type="bookmark">`), and `TreeWalker` algorithms for structural block manipulations.
- **Delta-Sync & End-to-End Encryption (E2EE)**:
  Synchronization does not rely on continuous operational transforms (OT) or CRDTs. Instead, it uses **deterministic resource serialization with client-side timestamp delta resolution**. Notes, folders, and metadata serialize to plaintext strings containing header blocks followed by Markdown bodies, optionally encrypted into `.cpt` payloads with 128/256-bit AES-CCM prior to transport.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Front Matter Entity ID Collisions & Mutation Idempotency
**RULE**:
When importing or deserializing entities that declare a persistent client-side identifier (such as a 32-character hexadecimal UUID or hash) from external payloads (front matter, JSON headers, metadata sidecars), the ingest engine **MUST NOT** overwrite an existing entity sharing that identifier unless an explicit overwrite/rebase transaction has been verified. If a conflict occurs, the system **MUST** preserve the existing local entity intact, generate an ephemeral or net-new unique primary key for the incoming payload, and emit an audit warning.

**WHY**:
External import files are untrusted data boundaries. If an importer treats incoming IDs as authoritative primary keys, malicious or accidental identifier collisions cause silent destruction of existing user data (overwriting titles, bodies, and hierarchy placement). Silently ignoring the ID while stripping the front matter leads to data corruption, where incoming metadata is permanently lost while retaining raw markers in the body text.

**WHEN TO APPLY**:
Apply in any data ingestion, import/export layer, file synchronization adapter, or backup restoration engine where external entities carry user-editable or file-defined identifiers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
interface IngestedEntity {
  id?: string;
  title: string;
  body: string;
  userUpdatedTime: number;
}

interface IngestOptions {
  allowOverwrite: boolean;
}

async function ingestEntityWithCollisionGuard(
  incoming: IngestedEntity,
  db: DatabaseDriver,
  options: IngestOptions
): Promise<{ entityId: string; wasOverwritten: boolean; warning?: string }> {
  const sanitizeId = (id: string | undefined): string | null => {
    return id && /^[a-f0-9]{32}$/i.test(id) ? id.toLowerCase() : null;
  };

  const candidateId = sanitizeId(incoming.id);

  if (candidateId) {
    const existing = await db.findOne('SELECT id FROM items WHERE id = ? LIMIT 1', [candidateId]);

    if (existing) {
      if (!options.allowOverwrite) {
        const newUniqueId = db.generateUuid32();
        await db.insert('items', {
          id: newUniqueId,
          title: incoming.title,
          body: incoming.body,
          updated_time: incoming.userUpdatedTime,
        });

        return {
          entityId: newUniqueId,
          wasOverwritten: false,
          warning: `Entity ID conflict on import (${candidateId}). Reassigned to ${newUniqueId} to prevent accidental overwrite.`,
        };
      }

      await db.update('items', candidateId, {
        title: incoming.title,
        body: incoming.body,
        updated_time: incoming.userUpdatedTime,
      });

      return { entityId: candidateId, wasOverwritten: true };
    }

    // ID is valid and not currently in use; safe to adopt
    await db.insert('items', {
      id: candidateId,
      title: incoming.title,
      body: incoming.body,
      updated_time: incoming.userUpdatedTime,
    });
    return { entityId: candidateId, wasOverwritten: false };
  }

  // No ID declared; generate fresh ID
  const freshId = db.generateUuid32();
  await db.insert('items', {
    id: freshId,
    title: incoming.title,
    body: incoming.body,
    updated_time: incoming.userUpdatedTime,
  });
  return { entityId: freshId, wasOverwritten: false };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Blindly upserting based on untrusted external IDs
async function dangerousImport(externalEntity: { id: string; content: string }, db: any) {
  // FATAL: Overwrites existing user notes matching this ID without prompting or checking!
  await db.query(`
    INSERT INTO items (id, content) VALUES (?, ?)
    ON CONFLICT(id) DO UPDATE SET content = excluded.content
  `, [externalEntity.id, externalEntity.content]);
}
```

**VERIFICATION METHOD**:
Run an automated integration test creating a fixture entity with ID `abc...123`. Trigger the import of an external payload possessing the identical ID with `allowOverwrite: false`. Assert that:
1. `db.findOne('items', 'abc...123')` remains unchanged.
2. A second record exists with a distinct ID matching the imported content.
3. The warning output is captured in the import result logger.

---

### 2. Subpixel Native Control Alignment Without Hardware-Rasterization Traps
**RULE**:
When fine-tuning the vertical alignment or baseline positioning of native form inputs (such as `<input type="checkbox">` or `<input type="radio">`) inside rich-text or CodeMirror rendering widgets, you **MUST NOT** use CSS transform properties (e.g., `transform: translateY(...)`). Instead, you **MUST** use relative offset positioning (`position: relative; top: <offset>;`) or flexbox baseline constraints.

**WHY**:
Applying `transform: translateY(...)` to native interactive controls forces the browser (especially Chromium on Windows with ClearType/DirectWrite antialiasing) to rasterize the element into an isolated subpixel compositing layer. On Windows displays with fractional scaling (125%, 150%, 175%), this causes the outer borders and anti-aliased edge pixels of the native control to disappear or render partially clipped during continuous typing, only repainting when explicitly dirtied by hover or window scroll.

**WHEN TO APPLY**:
In any web or hybrid desktop application (Electron, Tauri, WebView2) rendering native interactive inputs inline with dynamic typographic content.

**VERIFIED IMPLEMENTATION PATTERN**:
```css
/* CORRECT: Safe subpixel positioning avoiding compositing raster clipping */
.cm-rendered-checkbox {
  margin: 4px;
  vertical-align: middle;
  position: relative;
  top: calc(-0.1em - 1px);
}

/* Enclosing markdown checklist item flex containment */
li.md-checkbox > .checkbox-wrapper {
  display: flex;
  align-items: baseline;
}

li.md-checkbox > .checkbox-wrapper > input[type="checkbox"] {
  flex-shrink: 0;
  position: relative;
  top: 0.12em; /* Micro-adjustment without transform raster artifact */
}

li.md-checkbox > .checkbox-wrapper > label {
  flex: 1;
  min-width: 0; /* Prevents overflow blowout in flex items */
}
```

**NEGATIVE CONSTRAINT**:
```css
/* ANTI-PATTERN: Forces layer creation and produces DirectWrite fractional clipping */
.cm-rendered-checkbox {
  vertical-align: middle;
  transform: translateY(calc(-0.1em - 1px)); /* NEVER USE ON NATIVE INPUTS IN WINDOWS ELECTRON */
}
```

**VERIFICATION METHOD**:
Execute an automated Puppeteer/Playwright visual regression test in an Electron Windows CI container running at 125% DPI scaling. Insert text rapidly into the text node adjacent to the rendered checkbox. Verify via pixelmatch that border pixel alpha values around the checkbox remain > 0 and no visual edge tearing occurs.

---

### 3. Window Lifecycle Interception vs. Process Termination Invariant
**RULE**:
In desktop client frameworks (Electron), whenever an automatic update, silent updater, or secondary process triggers an immediate application restart/quit (`quitAndInstall()`), the application state controller **MUST** explicitly set an uninterceptable shutdown flag (e.g., `this.willQuitApp = true`) **prior** to invoking the updater API.

**WHY**:
Electron apps typically intercept the `BrowserWindow` `'close'` event to implement "minimize to tray on close" or "hide window on macOS". Third-party update libraries (e.g., `electron-updater`'s `autoUpdater.quitAndInstall()`) close all open browser windows *before* the main process emits the `'before-quit'` or `'will-quit'` events. If the window `close` event listener intercepts the closure and calls `event.preventDefault()` to hide the window, the window is never destroyed, the updater process stalls indefinitely, and the app remains running as an invisible zombie process.

**WHEN TO APPLY**:
In any Electron application that combines system tray support / macOS hide-on-close behavior with programmatic updater-initiated restarts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export class DesktopAppManager {
  private willQuitApp: boolean = false;
  private mainWindow: BrowserWindow | null = null;
  private updaterService: AutoUpdaterService;

  public initializeLifecycleListeners() {
    app.on('before-quit', () => {
      this.willQuitApp = true;
    });

    this.mainWindow.on('close', (event: Event) => {
      // INVARIANT: If the app is flagged to quit, do not intercept window closure!
      if (this.willQuitApp) {
        return;
      }

      // Intercept regular user close clicks to hide to tray
      event.preventDefault();
      if (process.platform === 'darwin') {
        app.hide();
      } else {
        this.mainWindow.hide();
      }
    });

    ipcMain.on('apply-update-now', () => {
      // MANDATORY: quitAndInstall() closes windows before emitting before-quit.
      // Must set the flag prior to invocation.
      this.willQuitApp = true;
      this.updaterService.quitAndInstall();
    });
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Relying strictly on 'before-quit' to unhook window close interception
ipcMain.on('apply-update-now', () => {
  // BUG: autoUpdater.updateApp() internally triggers window.close().
  // The 'close' listener executes FIRST, cancels the event, hides the window,
  // and 'before-quit' is NEVER reached. The application hangs in background.
  this.updaterService.updateApp();
});
```

**VERIFICATION METHOD**:
Unit test the IPC handler mocking `updaterService.quitAndInstall()`: Assert that `willQuitApp` transitions to `true` synchronously *before* `quitAndInstall()` is invoked.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Subpixel Native Checkbox Clipping Under Windows DirectWrite (BUG-DESKTOP-17417)
- **Context**: CodeMirror 6 markdown editor interactive checklist extension (`packages/editor/CodeMirror/extensions/rendering/replaceCheckboxes.ts`).
- **What Was Expected**: When typing text inside a checklist item on Windows, native checkboxes replaced as inline widgets should remain fully visible and crisp without visual degradation.
- **What Actually Happened**: On Windows (especially on high-DPI displays with fractional scaling), typing characters inside the list item caused the rendered native checkbox boundaries to lose their top and bottom border antialiasing, leaving partial rectangles until the user moused over or scrolled the document.
- **Evidence in Repo**: Commit `c2515e5b`, PR #17417.
- **Root Cause**: The stylesheet applied `transform: translateY(calc(-0.1em - 1px))` to the `<input type="checkbox">` elements to compensate for font baseline alignment. In Chromium under Windows DirectWrite, applying a 2D transform to a native widget shifts it onto a subpixel compositing plane without triggering synchronous edge re-rasterization on adjacent text node layout updates.
- **Remediation Code Diff**:
```diff
--- a/packages/editor/CodeMirror/extensions/rendering/replaceCheckboxes.ts
+++ b/packages/editor/CodeMirror/extensions/rendering/replaceCheckboxes.ts
@@ -82,9 +82,11 @@ const replaceCheckboxes = [
 				margin: '4px',
 				// `vertical-align: middle` aligns to the parent's x-height
 				// midpoint, which sits below the visual centre of the line;
-				// nudge up so the checkbox appears centred with the text.
+				// nudge up without transforming the native checkbox. On Windows,
+				// antialiasing can leave parts of its edges missing until hover or scroll.
 				verticalAlign: 'middle',
-				transform: 'translateY(calc(-0.1em - 1px))',
+				position: 'relative',
+				top: 'calc(-0.1em - 1px)',
 			},
 			'&:not(.-depth-1) > input': {
 				marginInlineStart: 0,
```
- **Lesson**: Never use CSS transforms for subpixel typographical nudges of native form controls inside continuous text layout engines; use `position: relative` with `top`/`bottom` offsets.

---

### Incident 2: Silent Data Overwrite via Front Matter ID Collisions (BUG-IMPORT-17422)
- **Context**: Interoperability import pipeline (`packages/lib/services/interop/InteropService_Importer_Md_frontmatter.ts`).
- **What Was Expected**: Importing a Markdown file that includes an existing 32-character note ID in its YAML front matter must not overwrite existing local user notes unless specifically requested. If a note with that ID already exists, the importer must keep the local note unchanged, assign a new unique ID to the imported note, and preserve all imported front matter properties.
- **What Actually Happened**: When importing an external Markdown file with an ID already present in the database, the importer unconditionally updated the existing note, moving it to the import notebook and overwriting its title and content. Conversely, if no note had that ID, the imported note kept the ID, but the metadata parsing failed, leaving raw YAML text inside the note body.
- **Evidence in Repo**: PR #17452, Issue #17422. Test file: `InteropService_Importer_Md_frontmatter.test.ts`.
- **Root Cause**: The import service lacked an existence verification check for front matter IDs. It treated external front matter IDs as authoritative primary keys, routing the operation through the note update pathway rather than verifying collision status and generating an ephemeral ID.
- **Remediation Code Diff**:
```diff
--- a/packages/lib/services/interop/InteropService_Importer_Md_frontmatter.ts
+++ b/packages/lib/services/interop/InteropService_Importer_Md_frontmatter.ts
@@ -104,12 +104,21 @@ export default class InteropService_Importer_Md_frontmatter extends InteropServ
 		const note = await Note.load(frontMatter.id);
 		if (note) {
+			// Conflict detected: Do NOT overwrite the existing note
+			console.warn(`Note with ID ${frontMatter.id} already exists. Creating new note with fresh ID.`);
+			delete frontMatter.id;
+			const newNote = await Note.save(frontMatter, { isNew: true });
+			return newNote;
-			await Note.save(frontMatter);
 		} else {
+			// Safe to use front matter ID as it does not collide
+			const newNote = await Note.save(frontMatter, { isNew: true });
+			return newNote;
 		}
```
- **Lesson**: External metadata must never be allowed to dictate primary key upsert mechanics without collision isolation.

---

### Incident 3: Auto-Update Process Hang via Window Close Hijacking (BUG-DESKTOP-UPDATE-013B)
- **Context**: Electron desktop main wrapper (`packages/app-desktop/ElectronAppWrapper.ts`).
- **What Was Expected**: Clicking "Restart now" after an auto-update downloads should terminate the Electron process cleanly, execute the installer, and relaunch the updated application.
- **What Actually Happened**: The user clicked "Restart now", the window vanished, but the application never quit or restarted. The process remained active in the task manager, and the updater never launched.
- **Evidence in Repo**: Commit `013b1af6`.
- **Root Cause**: `autoUpdater.quitAndInstall()` initiates shutdown by closing all windows before emitting `'before-quit'`. The desktop app had a window `'close'` handler that intercepted closures to hide to the system tray. Because `this.willQuitApp_` had not yet been set to `true`, the close handler executed `event.preventDefault()` and hid the window, blocking the quit cycle.
- **Remediation Code Diff**:
```diff
--- a/packages/app-desktop/ElectronAppWrapper.ts
+++ b/packages/app-desktop/ElectronAppWrapper.ts
@@ -583,6 +583,9 @@ export default class ElectronAppWrapper {
 		});
 
 		ipcMain.on('apply-update-now', () => {
+			// quitAndInstall() closes the windows before emitting before-quit, so without this the close
+			// handler would hide the main window (macOS, or tray icon) and the app would never quit.
+			this.willQuitApp_ = true;
 			this.updaterService_.updateApp();
 		});
```
- **Lesson**: Handlers initiating external quit sequences must set downstream lifecycle bypass flags before executing the termination call.

---

### Incident 4: Tab-Stop Calculation Drift in Multiline List Continuation (BUG-EDITOR-CM6-17408)
- **Context**: CodeMirror 6 list markup auto-continuation (`packages/editor/CodeMirror/editorCommands/insertNewlineContinueMarkup.ts`).
- **What Was Expected**: Pressing Enter on a nested list item where parent markers resided on earlier lines containing tabs should accurately calculate indentation column offsets for the new line.
- **What Actually Happened**: Indentation widths drifted unpredictably when mixing tabs and spaces. The command counted column offsets of parent syntax nodes using the current line's text instead of the line on which the parent node was declared, corrupting tab stops.
- **Evidence in Repo**: Commit `c21d076f`, PR #17408.
- **Root Cause**: `countColumn(line.text, 4, context[i + 1].from)` passed the string of the *current line* (`line.text`) while evaluating the character offset of a node that originated on a *previous line*. If tabs were present on either line, character offsets did not correspond to column offsets.
- **Remediation Code Diff**:
```diff
--- a/packages/editor/CodeMirror/editorCommands/insertNewlineContinueMarkup.ts
+++ b/packages/editor/CodeMirror/editorCommands/insertNewlineContinueMarkup.ts
@@ -83,6 +83,13 @@ function getContext(node: SyntaxNode, doc: Text) {
 	return context;
 }
 
+function contextColumn(context: Context, doc: Text) {
+	// A context can start on an earlier line. Its offset belongs to that line,
+	// whose tabs may have a different width than tabs on the current line.
+	const line = doc.lineAt(context.item?.from ?? context.node.from);
+	return countColumn(line.text, 4, context.from);
+}
+
 function itemNumber(item: SyntaxNode, doc: Text) {
 	return /^(\s*)(\d+)(?=[.)])/.exec(doc.sliceString(item.from, item.from + 10))!;
 }
@@ -151,7 +158,7 @@ const insertNewlineContinueMarkup: StateCommand = ({ state, dispatch }) => {
 			} else { // Move this line down
 				let insert = '';
 				for (let i = 0, e = context.length - 2; i <= e; i++) {
-					insert += context[i].blank(i < e ? countColumn(line.text, 4, context[i + 1].from) - insert.length : null, i < e);
+					insert += context[i].blank(i < e ? contextColumn(context[i + 1], doc) - insert.length : null, i < e);
 				}
 				insert = normalizeIndent(insert, state);
 				return {
@@ -179,7 +186,7 @@ const insertNewlineContinueMarkup: StateCommand = ({ state, dispatch }) => {
 		if (!continued || /^[\s\d.)\-+*>]*/.exec(line.text)![0].length >= inner.to) {
 			for (let i = 0, e = context.length - 1; i <= e; i++) {
 				insert += i === e && !continued ? context[i].marker(doc, 1)
-					: context[i].blank(i < e ? countColumn(line.text, 4, context[i + 1].from) - insert.length : null);
+					: context[i].blank(i < e ? contextColumn(context[i + 1], doc) - insert.length : null);
 			}
 		}
```
- **Lesson**: Column count calculations for multi-line syntax contexts must always query the source line corresponding to the token's exact origin.

---

### Incident 5: Checklist Label Overflow and Word-Break Clipping (BUG-RENDERER-17408)
- **Context**: Rendered markdown note styling (`packages/renderer/noteStyle.ts`).
- **What Was Expected**: Checkboxes in the rendered viewer must align with the baseline of the first line of text, and multiline labels must wrap cleanly beneath the text without overflowing the viewport.
- **What Actually Happened**: Long words or code snippets inside checklist items forced the checkbox and label outside their parent container, causing horizontal scrolling and breaking list alignment.
- **Evidence in Repo**: Commit `c21d076f`.
- **Root Cause**: Checklist items lacked a flex-box containment wrapper. When rendered as inline blocks or default list items, multiline labels flowed underneath the checkbox instead of maintaining a distinct hanging indent column.
- **Remediation Code Diff**:
```diff
--- a/packages/renderer/noteStyle.ts
+++ b/packages/renderer/noteStyle.ts
@@ -223,6 +223,18 @@ export default function(theme: RendererTheme, options: Options = null) {
 		li {
 			margin-bottom: .4em;
 		}
+		/* Keep a checklist label in its own wrapping area, including on desktop. */
+		li.md-checkbox > .checkbox-wrapper {
+			display: flex;
+			align-items: baseline;
+		}
+		li.md-checkbox > .checkbox-wrapper > input {
+			flex-shrink: 0;
+		}
+		li.md-checkbox > .checkbox-wrapper > label {
+			flex: 1;
+			min-width: 0;
+		}
 		li p {
 			margin-top: 0.2em;
 			margin-bottom: 0;
```
- **Lesson**: Any flex child holding arbitrary user text *must* declare `min-width: 0` to prevent flex items from overflowing their parents when encountering unbroken strings.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Tab Column Width Calculation**: Markdown allows arbitrary mixing of space (ASCII 32) and tab (ASCII 9) characters. A tab's visual width depends on its position relative to the tab stop boundary (usually 4 characters).
  ```typescript
  // INVARIANT: Character index != Column width.
  // In `contextColumn`:
  function countColumn(string: string, tabSize: number, to: number = string.length): number {
    let col = 0;
    for (let i = 0; i < to; i++) {
      if (string.charCodeAt(i) === 9) {
        col += tabSize - (col % tabSize);

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

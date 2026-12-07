# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: giancarloerra-socraticode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "giancarloerra-socraticode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T10:34:38.168Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-giancarloerra-socraticode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [giancarloerra-socraticode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T10:34:38.168Z`  
> **Learning ID**: `LEARN-EVO-giancarloerra-socraticode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from giancarloerra-socraticode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/giancarloerra-socraticode-learnings.md`  
> **Source**: github ([https://github.com/giancarloerra/SocratiCode](https://github.com/giancarloerra/SocratiCode))  
> **Source Version**: `09797716`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T10:34:31.237Z  
> **Learning ID**: `learn-github-giancarloerra-socraticode`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): giancarloerra/SocratiCode

> **Canonical Artifact**: `07_PROJECT_LEARNING/giancarloerra-socraticode-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/giancarloerra/SocratiCode](https://github.com/giancarloerra/SocratiCode))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T10:34:31.231Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `giancarloerra/SocratiCode`
- **Description**: Enterprise-grade (40m+ LOC) codebase intelligence, zero-setup, local & private Plugin/Skill/Extension or MCP: hybrid semantic search, polyglot dependency graphs, symbol-level impact analysis & call-flow, interactive HTML viewer, cross-project & branch-aware search, DB/API/infra knowledge. 61% less tokens, 84% fewer calls, 37x faster. Cloud in beta.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3396 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/services/git-state.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import { execFile } from "node:child_process";
import { promisify } from "node:util";
import { projectIdFromPath } from "../config.js";

const exec = promisify(execFile);

/** Git is a trigger; this does not describe uncommitted working-tree content. */
export interface GitState {
  ref: string | null;
  head: string;
}

/** One refresh keeps its storage identity even if the checkout moves. */
export interface GitRefreshTarget {
  projectId: string;
  allowCreate: boolean;
  assertCurrent(): Promise<void>;
}

/** Resolve an observed branch through the existing project-identity rules. */
export function gitProjectId(projectPath: string, state: GitState): string {
  return projectIdFromPath(projectPath, state.ref?.replace(/^refs\/heads\//, "") ?? null);
}

/** Capture storage identity and a guard that rejects subsequent checkout changes. */
export function gitRefreshTarget(projectPath: string, state: GitState, allowCreate: boolean): GitRefreshTarget {
  const projectId = gitProjectId(projectPath, state);
  return {
    projectId,
    allowCreate,
    /** Reject a changed ref, commit, or configured identity before continuing. */
    async assertCurrent() {
      const current = await readGitState(projectPath);
      if (!sameGitState(state, current) || gitProjectId(projectPath, current) !== projectId) {
        throw new Error("Git checkout changed during indexing; refresh remains pending for the current checkout.");
      }
    },
  };
}

/** Run a bounded Git query and preserve an actionable failure for the caller. */
async function git(projectPath: string, args: string[]): Promise<string> {
  try {
    const { stdout } = await exec("git", args, {
      cwd: projectPath,
      encoding: "utf8",
      timeout: 5_000,
      maxBuffer: 64 * 1024,
      windowsHide: true,
    });
    return stdout.trim();
  } catch (err) {
    const error = err as NodeJS.ErrnoException & { stderr?: string; killed?: boolean };
    if (error.code === "ENOENT") throw new Error("Git refresh unavailable: Git or the checkout directory could not be found.");
    if (error.killed) throw new Error("Git refresh failed: Git did not respond within 5 seconds.");
    throw new Error(`Git refresh failed: ${error.stderr?.trim() || error.message}`);
  }
}

/** Read both ref and commit so a same-commit branch switch is still a change. */
export async function readGitState(projectPath: string): Promise<GitState> {
  if (await git(projectPath, ["rev-parse", "--is-inside-work-tree"]) !== "true") {
    throw new Error("Git refresh unavailable: this project is not a Git working tree.");
  }
  // Verify the ref did not move while the commit was being read. A checkout
  // changing repeatedly is pending, never an invented stable observation.
  const ref = await git(projectPath, ["rev-parse", "--symbolic-full-name", "HEAD"]);
  const head = await git(projectPath, ["rev-parse", "--verify", "HEAD"]);
  const refAfter = await git(projectPath, ["rev-parse", "--symbolic-full-name", "HEAD"]);
  if (ref !== refAfter) throw new Error("Git checkout changed while its state was being read; refresh will retry.");
  return { ref: ref === "HEAD" ? null : ref, head };
}

/** Match both ref and commit; two absent observations are not synchronized. */
export function sameGitState(left: GitState | undefined, right: GitState | undefined): boolean {
  return left !== undefined && right !== undefined && left.ref === right.ref && left.head === right.head;
}

```

### Core Architecture Module: `extension/src/commands.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as vscode from "vscode";
import { openInteractiveGraph } from "./graphPanel.js";
import { log, output } from "./output.js";
import type { ProjectsTreeProvider } from "./sidebar.js";

export function registerCommands(
  context: vscode.ExtensionContext,
  sidebar: ProjectsTreeProvider,
): void {
  const subs = context.subscriptions;

  subs.push(
    vscode.commands.registerCommand(
      "socraticode.indexCurrentWorkspace",
      indexCurrentWorkspaceCommand,
    ),
  );

  subs.push(
    vscode.commands.registerCommand(
      "socraticode.openInteractiveGraph",
      async (projectId?: string) => {
        await openInteractiveGraph(projectId);
      },
    ),
  );

  subs.push(
    vscode.commands.registerCommand("socraticode.refreshProjects", () => {
      sidebar.refresh();
    }),
  );

  subs.push(
    vscode.commands.registerCommand("socraticode.openWalkthrough", async () => {
      // Use context.extension.id so this keeps working if the publisher
      // namespace changes. Same pattern as the first-run trigger in
      // extension.ts. Wrapped in try/catch because some VS Code forks
      // do not expose `workbench.action.openWalkthrough` and the
      // command would otherwise reject silently.
      try {
        await vscode.commands.executeCommand(
          "workbench.action.openWalkthrough",
          `${context.extension.id}#socraticode.gettingStarted`,
          false,
        );
      } catch (err) {
        log(`Failed to open walkthrough: ${(err as Error).message}`);
        vscode.window.showWarningMessage(
          "SocratiCode: this editor does not appear to support walkthroughs. See the marketplace listing for getting-started guidance.",
        );
      }
    }),
  );

  subs.push(
    vscode.commands.registerCommand("socraticode.openOutput", () => {
      output().show(true);
    }),
  );
}

async function indexCurrentWorkspaceCommand(): Promise<void> {
  const ws = vscode.workspace.workspaceFolders?.[0];
  if (!ws) {
    vscode.window.showWarningMessage("SocratiCode: open a folder or workspace before indexing.");
    return;
  }
  // The engine is the authority on indexing. Surface a clear instruction
  // the AI assistant can act on and copy the prompt to the clipboard.
  const prompt = `Use SocratiCode to index this project: call codebase_index for ${ws.uri.fsPath}.`;
  await vscode.env.clipboard.writeText(prompt);
  log(`indexCurrentWorkspace: prompt copied for ${ws.uri.fsPath}`);
  const action = await vscode.window.showInformationMessage(
    "Prompt copied to clipboard. Paste it into your AI assistant chat to index this workspace.",
    "Open chat",
    "Show output",
  );
  if (action === "Open chat") {
    // `workbench.action.chat.open` is not guaranteed across every
    // VS Code-compatible editor (some Theia-based forks omit it). Fall
    // back to the output channel if the host doesn't expose the chat
    // command, so the user always gets useful feedback.
    try {
      await vscode.commands.executeCommand("workbench.action.chat.open");
    } catch (err) {
      log(`Open chat failed: ${(err as Error).message}`);
      output().show(true);
      vscode.window.showInformationMessage(
        "SocratiCode: this editor does not expose a chat command. Opened the SocratiCode output channel instead.",
      );
    }
  } else if (action === "Show output") {
    output().show(true);
  }
}

```

### Core Architecture Module: `extension/src/extension.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as vscode from "vscode";
import { registerCommands } from "./commands.js";
import { registerMcpProvider } from "./mcpProvider.js";
import { initOutput, log } from "./output.js";
import { registerSidebar } from "./sidebar.js";
import { registerStatusBar } from "./statusBar.js";

const FIRST_RUN_KEY = "socraticode.firstRunWalkthroughShown";

/**
 * Extension entry point. Wires up all the building blocks in the order
 * they need: output channel first (so other modules can log during their
 * own setup), then MCP provider (the most important contribution), then
 * sidebar / status bar / commands (UI), then the first-run walkthrough.
 *
 * Note: the entire activation function should stay synchronous from
 * VS Code's point of view (it returns a Promise but every step is fast).
 * Anything slow (network, disk reads) is deferred to when the user
 * actually triggers it via a command.
 */
export async function activate(context: vscode.ExtensionContext): Promise<void> {
  initOutput(context);
  log("SocratiCode extension activating");

  registerMcpProvider(context);
  const sidebar = registerSidebar(context);
  registerStatusBar(context);
  registerCommands(context, sidebar);

  // Show the walkthrough on first install. We use globalState rather than
  // a setting so it's per-machine, not per-workspace. Persist the
  // "shown" flag only AFTER the command resolves, so if the host fails
  // to open the walkthrough (some VS Code forks don't expose
  // `workbench.action.openWalkthrough`), the user is offered it again
  // next session instead of silently skipping it forever.
  const shown = context.globalState.get<boolean>(FIRST_RUN_KEY, false);
  if (!shown) {
    try {
      await vscode.commands.executeCommand(
        "workbench.action.openWalkthrough",
        `${context.extension.id}#socraticode.gettingStarted`,
        false,
      );
      await context.globalState.update(FIRST_RUN_KEY, true);
    } catch (err) {
      log(`Failed to open first-run walkthrough: ${(err as Error).message}`);
    }
  }

  log("SocratiCode extension activated");
}

export function deactivate(): void {
  // Subscriptions are disposed automatically by VS Code via
  // context.subscriptions. No additional cleanup needed today.
}

```

### Core Architecture Module: `extension/src/graphPanel.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as fs from "node:fs/promises";
import * as os from "node:os";
import * as path from "node:path";
import * as vscode from "vscode";
import { log } from "./output.js";

/**
 * Webview panel that renders the engine's interactive graph HTML inside
 * VS Code, so users don't have to bounce out to a browser tab.
 *
 * The engine's `codebase_graph_visualize` tool writes a self-contained
 * HTML file (vendored Cytoscape + Dagre, no external scripts) to
 * `os.tmpdir()/socraticode-graph/<projectId>.html`. We read the file
 * directly and inject it into a webview.
 *
 * Why this design:
 *
 * - The engine already produces a usable artefact. Re-implementing a
 *   native graph view would mean duplicating the pipeline, which we
 *   explicitly want to avoid.
 * - Reading from a known temp path avoids any IPC dance with the running
 *   MCP server and works whether the user generated the graph from chat,
 *   from the command palette, or from a CLI invocation of the engine.
 * - A webview is sandboxed: scripts the engine writes can't reach the
 *   workspace. The CSP we set only allows inline scripts (the vendored
 *   Cytoscape) and webview-relative resources.
 */

const GRAPH_DIR = path.join(os.tmpdir(), "socraticode-graph");

let currentPanel: vscode.WebviewPanel | undefined;

export async function openInteractiveGraph(projectId?: string): Promise<void> {
  const html = await loadGraphHtml(projectId);
  if (!html) return;

  if (currentPanel) {
    currentPanel.webview.html = wrapHtml(html, currentPanel.webview);
    currentPanel.reveal();
    return;
  }

  currentPanel = vscode.window.createWebviewPanel(
    "socraticode.graph",
    "SocratiCode: interactive graph",
    vscode.ViewColumn.Active,
    {
      enableScripts: true,
      retainContextWhenHidden: true,
      localResourceRoots: [vscode.Uri.file(GRAPH_DIR)],
    },
  );
  currentPanel.iconPath = vscode.Uri.file(path.join(__dirname, "..", "images", "icon.png"));
  currentPanel.onDidDispose(() => {
    currentPanel = undefined;
  });
  currentPanel.webview.onDidReceiveMessage((msg: unknown) => {
    void handleWebviewMessage(msg);
  });
  currentPanel.webview.html = wrapHtml(html, currentPanel.webview);
}

async function loadGraphHtml(projectId?: string): Promise<string | undefined> {
  let target: string | undefined;
  if (projectId) {
    // The `socraticode.openInteractiveGraph` command accepts a projectId
    // argument from any caller (palette, sidebar, other extensions). A
    // value like `../../etc/passwd` would escape GRAPH_DIR via path.join.
    // Resolve and confirm the result stays inside GRAPH_DIR.
    const candidate = path.resolve(GRAPH_DIR, `${projectId}.html`);
    const dirResolved = path.resolve(GRAPH_DIR);
    if (candidate !== dirResolved && !candidate.startsWith(dirResolved + path.sep)) {
      log(`Graph panel: rejecting suspicious projectId: ${projectId}`);
      return undefined;
    }
    target = candidate;
  } else {
    // Pick the most recently modified graph file.
    try {
      const entries = await fs.readdir(GRAPH_DIR, { withFileTypes: true });
      let latestPath: string | undefined;
      let latestMtime = 0;
      for (const entry of entries) {
        if (!entry.isFile() || !entry.name.endsWith(".html")) continue;
        const p = path.join(GRAPH_DIR, entry.name);
        const stat = await fs.stat(p);
        if (stat.mtimeMs > latestMtime) {
          latestMtime = stat.mtimeMs;
          latestPath = p;
        }
      }
      target = latestPath;
    } catch {
      // Directory doesn't exist; fall through to the "no graph yet" path.
    }
  }

  if (!target) {
    await offerToGenerate();
    return undefined;
  }

  try {
    return await fs.readFile(target, "utf-8");
  } catch (err) {
    const e = err as Error;
    log(`Graph panel: failed to read ${target}: ${e.message}`);
    if ((err as NodeJS.ErrnoException).code === "ENOENT") {
      await offerToGenerate();
      return undefined;
    }
    vscode.window.showErrorMessage(`SocratiCode: ${e.message}`);
    return undefined;
  }
}

async function offerToGenerate(): Promise<void> {
  const action = await vscode.window.showInformationMessage(
    'No interactive graph has been generated yet. Ask your AI assistant to call the SocratiCode tool `codebase_graph_visualize` with `mode="interactive"`, then re-run this command.',
    "Copy prompt to clipboard",
    "Open chat",
  );
  if (action === "Copy prompt to clipboard") {
    const prompt =
      'Please use SocratiCode to build an interactive graph of this project: call codebase_graph_visualize with mode="interactive".';
    await vscode.env.clipboard.writeText(prompt);
    vscode.window.showInformationMessage("SocratiCode: prompt copied.");
  } else if (action === "Open chat") {
    // Not all VS Code-compatible editors expose `workbench.action.chat.open`
    // (some Theia-based forks omit it). Fall back to a friendlier message
    // rather than letting the rejection bubble up unhandled.
    try {
      await vscode.commands.executeCommand("workbench.action.chat.open");
    } catch (err) {
      log(`Open chat failed: ${(err as Error).message}`);
      vscode.window.showInformationMessage(
        "SocratiCode: this editor does not expose a chat command. Open your AI assistant manually and paste the copied prompt.",
      );
    }
  }
}

/**
 * Wrap the engine HTML so it works inside a webview:
 *
 * 1. Inject a CSP that allows inline scripts/styles (the vendored
 *    Cytoscape) but blocks remote loads. The engine HTML is generated
 *    locally and self-contained, so this doesn't break anything.
 * 2. Replace any local `file://` references with `webview.asWebviewUri()`.
 *    Today the engine inlines all its assets, so this is a defensive
 *    no-op, but worth keeping for forward compatibility.
 * 3. Inject a small bridge script so node-click events in the graph can
 *    `postMessage` back to the extension and we can `vscode.commands.executeCommand`
 *    to open files.
 */
function wrapHtml(html: string, webview: vscode.Webview): string {
  const cspSource = webview.cspSource;
  const csp = [
    "default-src 'none'",
    `img-src ${cspSource} data: blob:`,
    `style-src ${cspSource} 'unsafe-inline'`,
    `script-src ${cspSource} 'unsafe-inline'`,
    `font-src ${cspSource} data:`,
    "connect-src 'none'",
  ].join("; ");

  // The engine template already includes <html>...</html>. We inject the
  // CSP meta tag right after <head>. If <head> is missing for some reason,
  // we fall back to prepending a minimal head.
  const cspMeta = `<meta http-equiv="Content-Security-Policy" content="${csp}">`;
  const bridge = `
    <script>
      (function() {
        const vscode = acquireVsCodeApi();
        window.addEventListener('socraticode:openFile', (e) => {
          vscode.postMessage({ type: 'openFile', path: e.detail?.path, line: e.detail?.line });
        });
      })();
    </script>
  `;

  if (html.includes("<head>")) {
    return html.replace("<head>", `<head>${cspMeta}${bridge}`);
  }
  // If the document has <html> but no <head>, splice a <head> in right
  // after the opening <html ...> tag. Wrapping in a fresh <html>...</html>
  // here would nest two <html> elements, which most browsers tolerate
  // but is invalid markup.
  if (/<html[^>]*>/i.test(html)) {
    return html.replace(/(<html[^>]*>)/i, `$1<head>${cspMeta}${bridge}</head>`);
  }
  return `<!DOCTYPE html><html><head>${cspMeta}${bridge}</head><body>${html}</body></html>`;
}

async function handleWebviewMessage(msg: unknown): Promise<void> {
  if (typeof msg !== "object" || msg === null) return;
  const m = msg as { type?: string; path?: string; line?: number };
  if (m.type !== "openFile" || typeof m.path !== "string") return;

  const ws = vscode.workspace.workspaceFolders?.[0];
  if (!ws) {
    vscode.window.showWarningMessage("SocratiCode: open a workspace to navigate from the graph.");
    return;
  }

  // The webview HTML is generated by us, but the boundary is still
  // untrusted: anything that crosses `postMessage` could be tampered
  // with. Reject absolute paths and any path that escapes the workspace
  // root (`..`). Normalise via posix paths so the same validation works
  // on Windows, macOS, and Linux.
  const normalised = path.posix.normalize(m.path.replace(/\\/g, "/"));
  const isAbsolute = normalised.startsWith("/") || /^[A-Za-z]:\//.test(normalised);
  const escapesRoot =
    normalised === ".." || normalised.startsWith("../") || normalised.includes("/../");
  if (isAbsolute || escapesRoot || normalised === "." || normalised === "") {
    log(`Graph panel: rejecting suspicious path from webview: ${m.path}`);
    vscode.window.showWarningMessage("SocratiCode: invalid file path from graph.");
    return;
  }

  const uri = vscode.Uri.joinPath(ws.uri, ...normalised.split("/"));

  // Open the document first, then clamp the requested line number against
  // the actual document length. A malformed message with a huge `m.line`
  // (e.g. Number.MAX_SAFE_INTEGER) would otherwise build a Range far past
  // the end of the file. We only check `m.line > 0` and `Number.isInteger`
  // here because the upper bound depends on what we just opened.
  let editor: vscode.TextEditor;
  try {
    editor = await vscode.window.showTextDocument(uri);
  } catch (err) {
    log(`Graph panel: failed to open ${normalised}: ${(err as Error).message}`);
    return;
  }

  if (typeof m.line === "number" && Number.isInteger(m.line) && m.line > 0) {
    const lastLine = Math.max(0, editor.document.lineCount - 1);
    const lineIndex = Math.min(m.line - 1, lastLine);
    const range = new vscode.Range(lineIndex, 0, lineIndex, 0);
    editor.selection = new vscode.Selection(range.start, range.end);
    editor.revealRange(range);
  }
}

```

### Core Architecture Module: `extension/src/mcpProvider.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as vscode from "vscode";
import { log } from "./output.js";
import { getSettings } from "./settings.js";

/**
 * Registers the SocratiCode MCP server with VS Code's native MCP host via the
 * `vscode.lm.registerMcpServerDefinitionProvider` API (VS Code 1.99+).
 *
 * This is the single most important thing the extension does. Once this
 * provider is registered, VS Code's native agent sees SocratiCode's tools
 * without the user editing any `.vscode/mcp.json`. Independent clients use
 * their own MCP configuration.
 *
 * The provider returns a single stdio definition that launches the engine
 * via `npx -y --prefer-online socraticode@latest` (overridable via `socraticode.command` /
 * `socraticode.args`). The engine's environment is the user-configured
 * `socraticode.env` object passed through unchanged, which is how power
 * users point at an external Qdrant (`QDRANT_MODE=external`, `QDRANT_URL`,
 * `QDRANT_API_KEY`) or pick an embedding provider.
 */

export class SocratiCodeMcpProvider implements vscode.McpServerDefinitionProvider {
  private readonly _onDidChange = new vscode.EventEmitter<void>();
  readonly onDidChangeMcpServerDefinitions = this._onDidChange.event;

  /** Trigger VS Code to re-fetch the server definition (e.g. after a setting change). */
  refresh(): void {
    this._onDidChange.fire();
  }

  async provideMcpServerDefinitions(): Promise<vscode.McpServerDefinition[]> {
    const settings = getSettings();
    const def = new vscode.McpStdioServerDefinition(
      "SocratiCode",
      settings.command,
      settings.args,
      settings.env,
    );
    return [def];
  }
}

export function registerMcpProvider(
  context: vscode.ExtensionContext,
): SocratiCodeMcpProvider | undefined {
  const provider = new SocratiCodeMcpProvider();

  // The `engines.vscode: ^1.99.0` field in package.json prevents
  // installation on hosts without the MCP API, but some VS Code-derived
  // editors lie about their reported version. Defensively check that
  // the API surface exists before calling it, so activation degrades
  // gracefully (sidebar / commands / status bar still work) instead of
  // throwing a hard error that disables the entire extension.
  if (typeof vscode.lm?.registerMcpServerDefinitionProvider !== "function") {
    log(
      "vscode.lm.registerMcpServerDefinitionProvider is unavailable in this host; " +
        "skipping MCP server registration. Sidebar, commands and status bar still work.",
    );
    return undefined;
  }

  const disposable = vscode.lm.registerMcpServerDefinitionProvider("socraticode.mcp", provider);
  context.subscriptions.push(disposable);
  log("Registered SocratiCode MCP server provider");

  // Refresh the provider when relevant settings change so VS Code re-reads
  // the definition (e.g. user changed the engine command or env vars).
  const watch = vscode.workspace.onDidChangeConfiguration((e) => {
    if (
      e.affectsConfiguration("socraticode.command") ||
      e.affectsConfiguration("socraticode.args") ||
      e.affectsConfiguration("socraticode.env")
    ) {
      log("Settings changed, refreshing MCP server definition");
      provider.refresh();
    }
  });
  context.subscriptions.push(watch);

  return provider;
}

```

### Core Architecture Module: `extension/src/output.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as vscode from "vscode";

/**
 * Shared output channel for the extension. Created once on activation,
 * disposed on deactivation. Use `output()` everywhere instead of
 * `console.log` so users can see logs via the "SocratiCode: Show output /
 * logs" command.
 */
let channel: vscode.OutputChannel | undefined;

export function initOutput(context: vscode.ExtensionContext): void {
  channel = vscode.window.createOutputChannel("SocratiCode");
  context.subscriptions.push(channel);
}

export function output(): vscode.OutputChannel {
  if (!channel) {
    // Defensive fallback for tests or unexpected ordering.
    channel = vscode.window.createOutputChannel("SocratiCode");
  }
  return channel;
}

export function log(message: string): void {
  const ts = new Date().toISOString();
  output().appendLine(`[${ts}] ${message}`);
}

```

### Core Architecture Module: `extension/src/settings.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as vscode from "vscode";

/**
 * Strongly-typed access to the `socraticode.*` configuration namespace.
 * Read settings via `getSettings()` rather than
 * `vscode.workspace.getConfiguration` directly so all keys are listed in
 * one place and tracked by TypeScript.
 */

export interface SocratiCodeSettings {
  command: string;
  args: string[];
  env: Record<string, string>;
  showStatusBar: boolean;
}

const SECTION = "socraticode";

export function getSettings(): SocratiCodeSettings {
  const c = vscode.workspace.getConfiguration(SECTION);
  return {
    command: c.get<string>("command", "npx"),
    args: c.get<string[]>("args", ["-y", "--prefer-online", "socraticode@latest"]),
    env: c.get<Record<string, string>>("env", {}),
    showStatusBar: c.get<boolean>("statusBar", true),
  };
}

```

### Core Architecture Module: `extension/src/sidebar.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as fs from "node:fs/promises";
import * as os from "node:os";
import * as path from "node:path";
import * as vscode from "vscode";
import { log } from "./output.js";

/**
 * Sidebar TreeView showing indexed projects discovered from the engine's
 * temp directory. The engine writes interactive graph HTML to
 * `os.tmpdir()/socraticode-graph/<projectId>.html` whenever the user (or
 * their AI assistant) calls `codebase_graph_visualize`. Listing those
 * files gives a low-cost, no-IPC view of "what has SocratiCode worked on
 * recently".
 *
 * For richer state (current index size, embedding count, freshness) the
 * view will eventually call into the running engine via `vscode.lm.tools`,
 * but that requires a stable invokeTool API across MCP hosts. Until then,
 * the welcome view + the file listing are enough to get users oriented.
 */

interface ProjectItem {
  projectId: string;
  graphPath?: string;
  mtime?: Date;
}

const GRAPH_DIR = path.join(os.tmpdir(), "socraticode-graph");

export class ProjectsTreeProvider implements vscode.TreeDataProvider<ProjectItem> {
  private readonly _onDidChange = new vscode.EventEmitter<ProjectItem | undefined>();
  readonly onDidChangeTreeData = this._onDidChange.event;

  refresh(): void {
    this._onDidChange.fire(undefined);
  }

  getTreeItem(element: ProjectItem): vscode.TreeItem {
    const item = new vscode.TreeItem(element.projectId, vscode.TreeItemCollapsibleState.None);
    item.iconPath = new vscode.ThemeIcon("symbol-namespace");
    if (element.mtime) {
      item.description = `graph generated ${formatRelative(element.mtime)}`;
    } else {
      item.description = "no graph yet";
    }
    item.tooltip = element.graphPath
      ? `Click to open the interactive graph for ${element.projectId}.\nFile: ${element.graphPath}`
      : `No interactive graph cached for ${element.projectId}.`;
    if (element.graphPath) {
      item.command = {
        command: "socraticode.openInteractiveGraph",
        title: "Open interactive graph",
        arguments: [element.projectId],
      };
    }
    item.contextValue = element.graphPath ? "project.withGraph" : "project";
    return item;
  }

  async getChildren(): Promise<ProjectItem[]> {
    try {
      const entries = await fs.readdir(GRAPH_DIR, { withFileTypes: true });
      const items: ProjectItem[] = [];
      for (const entry of entries) {
        if (!entry.isFile() || !entry.name.endsWith(".html")) continue;
        const projectId = entry.name.replace(/\.html$/, "");
        const graphPath = path.join(GRAPH_DIR, entry.name);
        try {
          const stat = await fs.stat(graphPath);
          items.push({ projectId, graphPath, mtime: stat.mtime });
        } catch {
          items.push({ projectId, graphPath });
        }
      }
      // Most recently generated first. When mtime is missing on a side,
      // push that side to the end. When both are missing, fall back to
      // a stable lexicographic tiebreak on projectId so the ordering is
      // deterministic regardless of fs.readdir() traversal order.
      items.sort((a, b) => {
        if (!a.mtime && !b.mtime) return a.projectId.localeCompare(b.projectId);
        if (!a.mtime) return 1;
        if (!b.mtime) return -1;
        return b.mtime.getTime() - a.mtime.getTime();
      });
      return items;
    } catch (err) {
      const e = err as NodeJS.ErrnoException;
      if (e.code === "ENOENT") {
        // Engine has never generated a graph yet. The welcome view in
        // package.json handles the empty state.
        return [];
      }
      log(`Sidebar: failed to read ${GRAPH_DIR}: ${e.message}`);
      return [];
    }
  }
}

export function registerSidebar(context: vscode.ExtensionContext): ProjectsTreeProvider {
  const provider = new ProjectsTreeProvider();
  const view = vscode.window.createTreeView("socraticode.projects", {
    treeDataProvider: provider,
    showCollapseAll: false,
  });
  context.subscriptions.push(view);
  return provider;
}

function formatRelative(date: Date): string {
  // Clamp to zero so a file mtime slightly ahead of the local clock
  // (NTP correction, container clock skew) doesn't render "-5s ago".
  const seconds = Math.max(0, Math.round((Date.now() - date.getTime()) / 1000));
  if (seconds < 60) return `${seconds}s ago`;
  const minutes = Math.round(seconds / 60);
  if (minutes < 60) return `${minutes}m ago`;
  const hours = Math.round(minutes / 60);
  if (hours < 24) return `${hours}h ago`;
  const days = Math.round(hours / 24);
  return `${days}d ago`;
}

```

### Core Architecture Module: `extension/src/statusBar.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

import * as vscode from "vscode";
import { getSettings } from "./settings.js";

/**
 * Status-bar item that opens the SocratiCode sidebar on click.
 * Honours the `socraticode.statusBar` setting.
 */

let item: vscode.StatusBarItem | undefined;

export function registerStatusBar(context: vscode.ExtensionContext): void {
  item = vscode.window.createStatusBarItem(vscode.StatusBarAlignment.Right, 50);
  item.command = "workbench.view.extension.socraticode";
  context.subscriptions.push(item);

  refresh();

  context.subscriptions.push(
    vscode.workspace.onDidChangeConfiguration((e) => {
      if (e.affectsConfiguration("socraticode.statusBar")) {
        refresh();
      }
    }),
  );
}

function refresh(): void {
  if (!item) return;
  if (!getSettings().showStatusBar) {
    item.hide();
    return;
  }
  item.text = "$(server) SocratiCode";
  item.tooltip = "Click to open the SocratiCode sidebar.";
  item.show();
}

```

### Core Architecture Module: `scripts/benchmark-graph.ts`
```
// SPDX-License-Identifier: AGPL-3.0-only
// Copyright (C) 2026 Giancarlo Erra - Altaire Limited

/**
 * scripts/benchmark-graph.ts
 *
 * Smoke benchmark: builds the code graph + symbol graph for a target
 * repository and prints timing / count / memory results as JSON.
 *
 * Usage:
 *   npx tsx scripts/benchmark-graph.ts <absolute-path>
 *   npx tsx scripts/benchmark-graph.ts            # defaults to cwd
 *
 * The script also prints a short Markdown line suitable for pasting into
 * DEVELOPER.md's "Real-world benchmark numbers" table.
 */

import path from "node:path";
import process from "node:process";
import { projectIdFromPath } from "../src/config.js";
import { rebuildGraph } from "../src/services/code-graph.js";
import { setLogLevel } from "../src/services/logger.js";
import { loadSymbolGraphMeta } from "../src/services/symbol-graph-store.js";
import { waitForQdrant } from "../tests/helpers/setup.js";

async function main(): Promise<void> {
  setLogLevel("warn"); // keep stderr quiet for clean JSON output
  const target = path.resolve(process.argv[2] ?? process.cwd());
  await waitForQdrant();

  const projectId = projectIdFromPath(target);
  const memBefore = process.memoryUsage().heapUsed;
  const start = Date.now();
  const graph = await rebuildGraph(target);
  const elapsedMs = Date.now() - start;
  const memAfter = process.memoryUsage().heapUsed;

  const meta = await loadSymbolGraphMeta(projectId);

  const result = {
    target,
    projectId,
    elapsedMs,
    fileCount: graph.nodes.length,
    edgeCount: graph.edges.length,
    symbolCount: meta?.symbolCount ?? null,
    callEdgeCount: meta?.edgeCount ?? null,
    unresolvedPct: meta?.unresolvedPct ?? null,
    heapDeltaMb: Math.round(((memAfter - memBefore) / 1024 / 1024) * 100) / 100,
    rssMb: Math.round((process.memoryUsage().rss / 1024 / 1024) * 100) / 100,
    nodeVersion: process.version,
    timestamp: new Date().toISOString(),
  };

  process.stdout.write(`${JSON.stringify(result, null, 2)}\n`);

  // Also emit a Markdown row.
  const date = result.timestamp.slice(0, 10);
  const md = `| ${date} | \`${path.basename(target)}\` | ${result.fileCount} | ${result.symbolCount ?? "—"} | ${result.callEdgeCount ?? "—"} | ${(elapsedMs / 1000).toFixed(2)} s | ${result.rssMb} MB |`;
  process.stderr.write(`\nMarkdown row:\n${md}\n`);
}

main().catch((err) => {
  process.stderr.write(`benchmark failed: ${err instanceof Error ? err.message : String(err)}\n`);
  process.exitCode = 1;
});

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #129** (2026-09-01): **Preserve existing indexes when index-shaping settings change**
  *Symptoms*: ### Problem  Settings and code changes that alter embedded text, vector generation, chunk output, or stored payload identity are not recorded with the index. Incremental indexing decides whether to skip a file from a hash of its raw source content only. A setting can therefore change the data that should be stored while every unchanged file is skipped.  `EMBEDDING_DOCUMENT_PREFIX` from #126 is one concrete case. `prepareDocumentText` includes the configured prefix in the text sent to both dense embedding and BM25, while `hashContent` hashes only the raw file contents. Project metadata stores file hashes but no encoding or index-format profile. Context artifacts make a separate staleness decision from `contentHash` alone.  The failure mode is a mixed collection: unchanged files retain the old representation, while edited or newly added files use the new representation. Search then uses the current query configuration against data produced by more than one configuration.  Context artifacts also embed their configured path and store their path and description in payloads. Changing an artifact path or description without changing its content currently leaves the old vectors or payloads in place because only `contentHash` is compared.  ### Backward-compatibility invariant  An existing index must remain usable after an upgrade without a mandatory re-index.  - A new index-shaping feature must either work safely with the existing index or remain inactive for that index until its next

- **Issue #89** (2026-07-28): **[Bug]: codebase_graph_build fails silently with "Bad Request" on repos with large files (700KB–920KB Java files) - graph never completes, codebase_impact non-functional**
  *Symptoms*: ### Describe the bug  codebase_impact always returns 0  ### Steps to reproduce  Steps to Reproduce:   Its a Java-Maven project 1.Have a Java repo containing files ≥ 700 KB (File Lines more than 23K) 2.Call codebase_graph_build on the project 3.Build progresses normally through analyzing imports phase 4.At ~92–94% progress, build fails silently   Environment: •SocratiCode: npx socraticode via ~/.npm/npx/39052607b6e520af/ •Qdrant: v1.17.0 (external, localhost:16333) •Ollama embedding: nomic-embed-text •OS: macOS (OrbStack) •Repo: Java, 3,905 files, 87K edges  Symbol graph:   Files: 99         ← only 99 of 3,607 Java files   Symbols: 2816   Call edges: 58356   Unresolved: 83.0%  codebase_impact → Total impacted files: 0  Impact: codebase_impact tool returns 0 results for all symbols - symbol graph stuck at 99 files / 83% unresolved  ### Expected behavior   Symbol graph should cover all Java source files. codebase_impact should return accurate callers/dependents.  ### Actual behavior  codebase_impact tool returns 0 results for all symbols - symbol graph stuck at 99 files / 83% unresolved  Observed: Last build failed: Bad Request  No additional error detail is surfaced in the MCP response.  ### Embedding provider  Ollama (native / external)  ### Qdrant mode  External (self-hosted / cloud)  ### MCP host  Other (specify below)  ### Operating system  macOS 15.7.7 | MCP host: IntelliJ Github Copilot plugin  ### Node.js version  v25.8.0  ### Relevant log output  ```shell  ```  ### Addi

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

### Incident Patch 1: `ec6de9a7` (2026-12-06)
**Commit Message**: fix(qdrant): never send a lone UTF-16 surrogate to Qdrant

Qdrant parses request bodies as strict JSON and rejects an escaped lone
surrogate with "Format error in JSON body: unexpected end of hex escape".
The legacy (format 0/1) truncation cut chunks at a UTF-16 index, so a
file whose 2000-char cap fell inside an emoji produced a chunk ending in
half of a surrogate pair. Its upsert failed on every run, batch and
per-point alike, and the whole update reported "Qdrant upsert incomplete"
without ever recording the project as indexed.

- truncateToCharCap: the legacy file and artifact truncation, and the
  BM25 text cap, drop a dangling high surrogate instead of keeping it.
  No other boundary moves, so ids and offsets are unchanged.
- toWellFormedText: both upsert paths replace any remaining lone
  surrogate in the BM25 text and payload content with U+FFFD. This only
  changes strings Qdrant would reject, and it also covers the minified
  chunker, whose offset-derived boundaries cannot move.

**File**: `src/services/chunk-split.ts` (modified, +44/-0)
```diff
@@ -25,6 +25,50 @@ import { createHash } from "node:crypto";
  */
 export const SPLITTING_INDEX_FORMAT_VERSION = 2;
 
+/**
+ * Cut `text` to at most `maxChars` UTF-16 units without keeping half of a
+ * surrogate pair.
+ *
+ * A plain `substring` at a UTF-16 index can end on the high half of an astral
+ * character (most emoji). That half is a lone surrogate: JSON.stringify escapes
+ * it, and Qdrant's strict JSON parser rejects the whole request body, so the
+ * chunk can never be stored. Dropping the dangling half keeps the cut inside the
+ * cap and moves no other boundary, so ids and offsets stay as they were.
+ */
+export function truncateToCharCap(text: string, maxChars: number): string {
+  if (text.length <= maxChars) return text;
+  const last = text.charCodeAt(maxChars - 1);
+  const end = last >= 0xd800 && last <= 0xdbff ? maxChars - 1 : maxChars;
+  return text.substring(0, end);
+}
+
+/**
+ * Replace every lone UTF-16 surrogate in `text` with U+FFFD.
+ *
+ * Same result as `String.prototype.toWellFormed`, which the ES2022 lib this
+ * project compiles against does not declare. Applied at the Qdrant write
+ * boundary, it only changes strings Qdrant would reject anyway.
+ */
+export function toWellFormedText(text: string): string {
+  let out: string | null = null;
+  let from = 0;
+  for (let i = 0; i < text.length; i++) {
+    const code = text.charCodeAt(i);
+    if (code >= 0xd800 && code <= 0xdbff) {
+      const next = text.charCodeAt(i + 1);
+      if (next >= 0xdc00 && next <= 0xdfff) {
+        i++;
+        continue;
+      }
+    } else if (code < 0xdc00 || code > 0xdfff) {
+      continue;
+    }
+    out = `${out ?? ""}${text.slice(from, i)}\uFFFD`;
+    from = i + 1;
+  }
+  return out === null ? text : out + text.slice(from);
+}
+
 /** Format a sha256 digest as a valid UUID (required by Qdrant): 8-4-4-4-12 */
 export function uuidFromSeed(seed: string): string {
   const hash = createHash("sha256").update(seed).digest("hex").slice(0, 32);
```

**File**: `src/services/context-artifacts.ts` (modified, +2/-1)
```diff
@@ -27,6 +27,7 @@ import {
   continuationId,
   SPLITTING_INDEX_FORMAT_VERSION,
   splitTextToCharCap,
+  truncateToCharCap,
 } from "./chunk-split.js";
 import { generateEmbeddings, prepareDocumentText } from "./embeddings.js";
 import { createIgnoreFilter, shouldIgnore } from "./ignore.js";
@@ -414,7 +415,7 @@ export function chunkArtifactContent(
         id,
         content:
           chunkContent.length > maxChunkChars
-            ? chunkContent.substring(0, maxChunkChars)
+            ? truncateToCharCap(chunkContent, maxChunkChars)
             : chunkContent,
         startLine: start + 1, // 1-based
         endLine: end,
```

**File**: `src/services/indexer.ts` (modified, +2/-1)
```diff
@@ -30,6 +30,7 @@ import {
   continuationId,
   SPLITTING_INDEX_FORMAT_VERSION,
   splitTextToCharCap,
+  truncateToCharCap,
   uuidFromSeed,
 } from "./chunk-split.js";
 import { ensureDynamicLanguages, gdscriptParserAvailable, getAstGrepLang, rebuildGraph, removeGraph, shouldRebuildGraph } from "./code-graph.js";
@@ -640,7 +641,7 @@ function splitToCharCap(
     return chunks
       .map((c) =>
         c.content.length > maxChunkChars
-          ? { ...c, content: c.content.substring(0, maxChunkChars) }
+          ? { ...c, content: truncateToCharCap(c.content, maxChunkChars) }
           : c,
       )
       .filter((c) => c.content.trim().length > 0);
```

**File**: `src/services/qdrant.ts` (modified, +10/-6)
```diff
@@ -6,6 +6,7 @@ import path from "node:path";
 import { QdrantClient } from "@qdrant/js-client-rest";
 import { PENDING_CHUNK_REPAIR, QDRANT_API_KEY, QDRANT_COLLECTION_PREFIX, QDRANT_HOST, QDRANT_PORT, QDRANT_URL, resolveQdrantPort, SOCRATICODE_VERSION, STORED_ONLY_CHUNK_REPAIR } from "../constants.js";
 import type { ArtifactIndexState, CodeGraph, FileChunk, SearchResult } from "../types.js";
+import { toWellFormedText, truncateToCharCap } from "./chunk-split.js";
 import { getEmbeddingConfig } from "./embedding-config.js";
 import { generateEmbeddings, generateQueryEmbedding, prepareDocumentText } from "./embeddings.js";
 import type { GraphInputRecord } from "./graph-inputs.js";
@@ -801,14 +802,14 @@ export async function upsertChunks(
     vector: {
       dense: embeddings[i],
       bm25: {
-        text: texts[i],
+        text: toWellFormedText(texts[i]),
         model: "qdrant/bm25",
       },
     },
     payload: {
       filePath: chunk.filePath,
       relativePath: chunk.relativePath,
-      content: chunk.content,
+      content: toWellFormedText(chunk.content),
       startLine: chunk.startLine,
       endLine: chunk.endLine,
       language: chunk.language,
@@ -865,13 +866,16 @@ export async function upsertPreEmbeddedChunks(
     vector: {
       dense: p.vector,
       bm25: {
-        text: p.bm25Text.length > MAX_BM25_TEXT_CHARS
-          ? p.bm25Text.slice(0, MAX_BM25_TEXT_CHARS)
-          : p.bm25Text,
+        // Qdrant rejects a body holding a lone surrogate, which a UTF-16 cut
+        // anywhere upstream can leave behind; see toWellFormedText.
+        text: toWellFormedText(truncateToCharCap(p.bm25Text, MAX_BM25_TEXT_CHARS)),
         model: "qdrant/bm25",
       },
     },
-    payload: p.payload,
+    payload:
+      typeof p.payload.content === "string"
+        ? { ...p.payload, content: toWellFormedText(p.payload.content) }
+        : p.payload,
   }));
 
   let totalSkipped = 0;
```

**File**: `tests/unit/well-formed-qdrant-text.test.ts` (added, +118/-0)
```diff
@@ -0,0 +1,118 @@
+// SPDX-License-Identifier: AGPL-3.0-only
+// Copyright (C) 2026 Giancarlo Erra - Altaire Limited
+
+/**
+ * Qdrant parses request bodies as strict JSON and rejects an escaped lone
+ * surrogate ("unexpected end of hex escape"), so a chunk whose text ends in half
+ * of an emoji fails its upsert on every run, batch and per-point alike.
+ *
+ * The legacy (format 0/1) truncation cuts at a UTF-16 index, so a file whose
+ * cap falls inside an astral character produced exactly that chunk. These pin
+ * both the truncation and the write boundary.
+ */
+
+import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
+
+/** True when `text` holds a surrogate half without its partner. */
+function hasLoneSurrogate(text: string): boolean {
+  for (let i = 0; i < text.length; i++) {
+    const code = text.charCodeAt(i);
+    if (code >= 0xd800 && code <= 0xdbff) {
+      const next = text.charCodeAt(i + 1);
+      if (next >= 0xdc00 && next <= 0xdfff) {
+        i++;
+        continue;
+      }
+      return true;
+    }
+    if (code >= 0xdc00 && code <= 0xdfff) return true;
+  }
+  return false;
+}
+
+/** Every string anywhere inside `value`. */
+function strings(value: unknown): string[] {
+  if (typeof value === "string") return [value];
+  if (Array.isArray(value)) return value.flatMap(strings);
+  if (value && typeof value === "object") return Object.values(value).flatMap(strings);
+  return [];
+}
+
+const sentBodies: unknown[] = [];
+
+vi.mock("../../src/services/logger.js", () => ({
+  logger: { debug: vi.fn(), info: vi.fn(), warn: vi.fn(), error: vi.fn() },
+}));
+
+vi.mock("../../src/services/qdrant-client-compat.js", () => ({
+  ensureQdrantClientCompatibility: vi.fn(),
+}));
+
+vi.mock("@qdrant/js-client-rest", () => ({
+  QdrantClient: class {
+    async upsert(_collection: string, body: unknown) {
+      // Behave like Qdrant: a lone surrogate anywhere in the body is a 400.
+      if (strings(body).some(hasLoneSurrogate)) {
+        throw new Error("Bad Request");
+      }
+      sentBodies.push(body);
+    }
+  },
+}));
+
+beforeEach(() => {
+  sentBodies.length = 0;
+  vi.resetModules();
+});
+
+afterEach(() => {
+  vi.clearAllMocks();
+});
+
+// Ordinary prose lines (the line chunker, not the minified-file path) whose
+// 2000-unit cap lands on index 1999: "🔴" is two UTF-16 units, so a plain cut
+// keeps only its high half. The minified path cannot move its offset-derived
+// boundaries; the write-boundary guard covers it instead.
+const PROSE_LINE = `${"a".repeat(49)}\n`;
+const BEFORE_EMOJI = `${PROSE_LINE.repeat(39)}${"a".repeat(49)}`;
+const SPLIT_AT_CAP = `${BEFORE_EMOJI}🔴 tail\n${PROSE_LINE.repeat(5)}`;
+
+describe("upsertPreEmbeddedChunks", () => {
+  it("sends well-formed text when a chunk ends in half of an astral character", async () => {
+    const { upsertPreEmbeddedChunks } = await import("../../src/services/qdrant.js");
+    const broken = SPLIT_AT_CAP.substring(0, 2000);
+    expect(hasLoneSurrogate(broken)).toBe(true);
+
+    await upsertPreEmbeddedChunks("col", [
+      {
+        id: "00000000-0000-0000-0000-000000000001",
+        vector: [0.1, 0.2],
+        bm25Text: `search_document: notes.md\n${broken}`,
+        payload: { relativePath: "notes.md", content: broken },
+      },
+    ]);
+
+    expect(sentBodies).toHaveLength(1);
+    expect(strings(sentBodies[0]).some(hasLoneSurrogate)).toBe(false);
+  });
+});
+
+describe("legacy truncation", () => {
+  it("does not leave a surrogate half at the end of a truncated file chunk", async () => {
+    const { chunkFileContent } = await import("../../src/services/indexer.js");
+    const chunks = chunkFileContent("/p/notes.md", "notes.md", SPLIT_AT_CAP, {
+      maxChunkChars: 2000,
+      indexFormatVersion: 1,
+    });
+    expect(chunks.length).toBeGreaterThan(0);
+    for (const c of chunks) expect(hasLoneSurrogate(c.content)).toBe(false);
+    expect(chunks[0].content).toBe(BEFORE_EMOJI);
+  });
+
+  it("does not leave a surrogate half at the end of a truncated artifact chunk", async () => {
+    const { chunkArtifactContent } = await import("../../src/services/context-artifacts.js");
+    const chunks = chunkArtifactContent(SPLIT_AT_CAP, "notes", "notes.md", 2000, 1);
+    expect(chunks.length).toBeGreaterThan(0);
+    for (const c of chunks) expect(hasLoneSurrogate(c.content)).toBe(false);
+  });
+});
```

---

### Incident Patch 2: `fdb991ae` (2026-12-05)
**Commit Message**: fix: report signaled watchers when lock release is unconfirmed

**File**: `DEVELOPER.md` (modified, +1/-1)
```diff
@@ -1176,7 +1176,7 @@ Behaviour:
   2. Requests cancellation of in-process indexing and waits up to five minutes for it to drain.
   3. Waits for an in-flight graph build, then takes exclusive ownership of all four writer locks.
      A busy lock or a drain timeout leaves the index in place and reports the reason.
-     If removal already stopped a watcher, the response explains how to restart it.
+     If removal stopped a local watcher or signaled a remote one, the response explains how to restore watching.
      Lock checks, owner lookup and release polling use the identity captured at the start.
   4. Removes the code, graph, context and metadata for that identity and releases the locks.
      Delayed automatic watcher starts check that the index still exists before subscribing.
```

**File**: `src/tools/index-tools.ts` (modified, +8/-8)
```diff
@@ -405,14 +405,14 @@ export async function handleIndexTool(
       const projectId = projectIdFromPath(resolved);
       let refusal: string | undefined;
       const stoppedWatchers = new Set<string>();
-      let remoteWatcherStopped = false;
+      let remoteWatcherSignaled = false;
       function explainRefusal(reason: string): string {
-        if (!stoppedWatchers.size && !remoteWatcherStopped) return reason;
+        if (!stoppedWatchers.size && !remoteWatcherSignaled) return reason;
         const lines = [reason, "", "To restore file watching after the refused removal:"];
         for (const watched of stoppedWatchers) {
           lines.push(`  codebase_watch ${JSON.stringify({ action: "start", projectPath: watched })}`);
         }
-        if (remoteWatcherStopped) lines.push("  In the other watcher's original checkout, run codebase_watch with action=start.");
+        if (remoteWatcherSignaled) lines.push("  The other watcher was sent a stop signal. If it stopped, run codebase_watch with action=start from its original checkout.");
         return lines.join("\n");
       }
       const barrier = await acquireReclamationBarrier(projectId, async () => {
@@ -430,17 +430,16 @@ export async function handleIndexTool(
          * Used after sending SIGTERM so we wait for the other process to exit
          * and release the lock before proceeding with the destructive delete.
          */
-        async function waitForLockRelease(operation: string): Promise<boolean> {
+        async function waitForLockRelease(operation: string): Promise<void> {
           const start = Date.now();
           while (Date.now() - start < LOCK_RELEASE_TIMEOUT_MS) {
-            if (!(await isProjectIdentityLocked(projectId, operation))) return true;
+            if (!(await isProjectIdentityLocked(projectId, operation))) return;
             await new Promise((r) => setTimeout(r, 200));
           }
           logger.warn("Lock was not released within timeout after SIGTERM, checking exclusive locks before removal", {
             projectPath: resolved,
             operation,
           });
-          return false;
         }
 
         // A native subscription may still be attaching under the watch lock.
@@ -466,7 +465,8 @@ export async function handleIndexTool(
           const { terminated, pid } = await terminateLockHolder(resolved, "watch", projectId);
           if (terminated) {
             logger.info("Sent SIGTERM to cross-process watcher before remove", { pid, projectPath: resolved });
-            remoteWatcherStopped = await waitForLockRelease("watch");
+            remoteWatcherSignaled = true;
+            await waitForLockRelease("watch");
           }
         }
 
@@ -519,7 +519,7 @@ export async function handleIndexTool(
         }
         return true;
       }).catch((error: unknown) => {
-        if (!stoppedWatchers.size && !remoteWatcherStopped) throw error;
+        if (!stoppedWatchers.size && !remoteWatcherSignaled) throw error;
         throw new Error(explainRefusal(error instanceof Error ? error.message : String(error)), { cause: error });
       });
       if (!barrier) {
```

**File**: `tests/unit/remove-tools.test.ts` (modified, +28/-0)
```diff
@@ -407,6 +407,34 @@ describe("codebase_remove — stops all in-flight operations before deleting", (
     expect(mockRemoveProjectIndex).not.toHaveBeenCalled();
   });
 
+  it.each(["timeout", "inspection error"])("gives conditional restart guidance after signaling when release is unconfirmed: %s", async outcome => {
+    vi.useFakeTimers();
+    try {
+      let checks = 0;
+      mockIsProjectIdentityLocked.mockImplementation(async (_identity, operation) => {
+        if (operation !== "watch") return false;
+        if (++checks > 1 && outcome === "inspection error") throw new Error("lock inspection unavailable");
+        return true;
+      });
+      mockTerminateLockHolder.mockResolvedValueOnce({ terminated: true, pid: 9999 });
+      mockAcquireReclamationBarrier.mockImplementationOnce(async (_identity, drain) => {
+        await drain?.();
+        return null;
+      });
+      const response = handleIndexTool("codebase_remove", { projectPath: TEST_PATH }).then(
+        message => message, (error: Error) => error.message,
+      );
+      await vi.advanceTimersByTimeAsync(11_000);
+      const message = await response;
+      expect(message).toContain(outcome === "timeout" ? "Cannot remove index" : "lock inspection unavailable");
+      expect(message).toContain("If it stopped");
+      expect(message).toContain("original checkout");
+      expect(mockRemoveProjectIndex).not.toHaveBeenCalled();
+    } finally {
+      vi.useRealTimers();
+    }
+  });
+
   it("stops the watcher before removing", async () => {
     mockIsWatching.mockReturnValueOnce(true);
 
```

---

### Incident Patch 3: `09797716` (2026-12-06)
**Commit Message**: Merge pull request #223 from pcherkashin/fix/well-formed-qdrant-text

fix(qdrant): never send a lone UTF-16 surrogate to Qdrant

**File**: `src/services/chunk-split.ts` (modified, +44/-0)
```diff
@@ -25,6 +25,50 @@ import { createHash } from "node:crypto";
  */
 export const SPLITTING_INDEX_FORMAT_VERSION = 2;
 
+/**
+ * Cut `text` to at most `maxChars` UTF-16 units without keeping half of a
+ * surrogate pair.
+ *
+ * A plain `substring` at a UTF-16 index can end on the high half of an astral
+ * character (most emoji). That half is a lone surrogate: JSON.stringify escapes
+ * it, and Qdrant's strict JSON parser rejects the whole request body, so the
+ * chunk can never be stored. Dropping the dangling half keeps the cut inside the
+ * cap and moves no other boundary, so ids and offsets stay as they were.
+ */
+export function truncateToCharCap(text: string, maxChars: number): string {
+  if (text.length <= maxChars) return text;
+  const last = text.charCodeAt(maxChars - 1);
+  const end = last >= 0xd800 && last <= 0xdbff ? maxChars - 1 : maxChars;
+  return text.substring(0, end);
+}
+
+/**
+ * Replace every lone UTF-16 surrogate in `text` with U+FFFD.
+ *
+ * Same result as `String.prototype.toWellFormed`, which the ES2022 lib this
+ * project compiles against does not declare. Applied at the Qdrant write
+ * boundary, it only changes strings Qdrant would reject anyway.
+ */
+export function toWellFormedText(text: string): string {
+  let out: string | null = null;
+  let from = 0;
+  for (let i = 0; i < text.length; i++) {
+    const code = text.charCodeAt(i);
+    if (code >= 0xd800 && code <= 0xdbff) {
+      const next = text.charCodeAt(i + 1);
+      if (next >= 0xdc00 && next <= 0xdfff) {
+        i++;
+        continue;
+      }
+    } else if (code < 0xdc00 || code > 0xdfff) {
+      continue;
+    }
+    out = `${out ?? ""}${text.slice(from, i)}\uFFFD`;
+    from = i + 1;
+  }
+  return out === null ? text : out + text.slice(from);
+}
+
 /** Format a sha256 digest as a valid UUID (required by Qdrant): 8-4-4-4-12 */
 export function uuidFromSeed(seed: string): string {
   const hash = createHash("sha256").update(seed).digest("hex").slice(0, 32);
```

**File**: `src/services/context-artifacts.ts` (modified, +2/-1)
```diff
@@ -27,6 +27,7 @@ import {
   continuationId,
   SPLITTING_INDEX_FORMAT_VERSION,
   splitTextToCharCap,
+  truncateToCharCap,
 } from "./chunk-split.js";
 import { generateEmbeddings, prepareDocumentText } from "./embeddings.js";
 import { createIgnoreFilter, shouldIgnore } from "./ignore.js";
@@ -414,7 +415,7 @@ export function chunkArtifactContent(
         id,
         content:
           chunkContent.length > maxChunkChars
-            ? chunkContent.substring(0, maxChunkChars)
+            ? truncateToCharCap(chunkContent, maxChunkChars)
             : chunkContent,
         startLine: start + 1, // 1-based
         endLine: end,
```

**File**: `src/services/indexer.ts` (modified, +10/-2)
```diff
@@ -30,6 +30,8 @@ import {
   continuationId,
   SPLITTING_INDEX_FORMAT_VERSION,
   splitTextToCharCap,
+  toWellFormedText,
+  truncateToCharCap,
   uuidFromSeed,
 } from "./chunk-split.js";
 import { ensureDynamicLanguages, gdscriptParserAvailable, getAstGrepLang, rebuildGraph, removeGraph, shouldRebuildGraph } from "./code-graph.js";
@@ -640,7 +642,7 @@ function splitToCharCap(
     return chunks
       .map((c) =>
         c.content.length > maxChunkChars
-          ? { ...c, content: c.content.substring(0, maxChunkChars) }
+          ? { ...c, content: truncateToCharCap(c.content, maxChunkChars) }
           : c,
       )
       .filter((c) => c.content.trim().length > 0);
@@ -763,6 +765,12 @@ function chunkByCharacters(
  * is seeded from that byte offset. Reproducing the bytes is therefore not
  * enough: anything but this exact loop gives such a collection different ids
  * and different line ranges on the next incremental update.
+ *
+ * One output differs from the released loop: a boundary chosen by offset can
+ * split a surrogate pair, and the emitted content replaces each lone half with
+ * U+FFFD, as the Qdrant write does. Repair compares stored text with this
+ * content, so both must agree. Offsets, ids and line ranges still come from the
+ * raw slice; the replacement is one UTF-16 unit for one, so no length moves.
  */
 function chunkByCharactersLegacy(
   filePath: string,
@@ -799,7 +807,7 @@ function chunkByCharactersLegacy(
       id: chunkId(relativePath, offset), // byte offset → unique ID even for 1-line files
       filePath,
       relativePath,
-      content: chunkContent,
+      content: toWellFormedText(chunkContent),
       startLine,
       endLine,
       language,
```

**File**: `src/services/qdrant.ts` (modified, +10/-6)
```diff
@@ -6,6 +6,7 @@ import path from "node:path";
 import { QdrantClient } from "@qdrant/js-client-rest";
 import { PENDING_CHUNK_REPAIR, QDRANT_API_KEY, QDRANT_COLLECTION_PREFIX, QDRANT_HOST, QDRANT_PORT, QDRANT_URL, resolveQdrantPort, SOCRATICODE_VERSION, STORED_ONLY_CHUNK_REPAIR } from "../constants.js";
 import type { ArtifactIndexState, CodeGraph, FileChunk, SearchResult } from "../types.js";
+import { toWellFormedText, truncateToCharCap } from "./chunk-split.js";
 import { getEmbeddingConfig } from "./embedding-config.js";
 import { generateEmbeddings, generateQueryEmbedding, prepareDocumentText } from "./embeddings.js";
 import type { GraphInputRecord } from "./graph-inputs.js";
@@ -801,14 +802,14 @@ export async function upsertChunks(
     vector: {
       dense: embeddings[i],
       bm25: {
-        text: texts[i],
+        text: toWellFormedText(texts[i]),
         model: "qdrant/bm25",
       },
     },
     payload: {
       filePath: chunk.filePath,
       relativePath: chunk.relativePath,
-      content: chunk.content,
+      content: toWellFormedText(chunk.content),
       startLine: chunk.startLine,
       endLine: chunk.endLine,
       language: chunk.language,
@@ -865,13 +866,16 @@ export async function upsertPreEmbeddedChunks(
     vector: {
       dense: p.vector,
       bm25: {
-        text: p.bm25Text.length > MAX_BM25_TEXT_CHARS
-          ? p.bm25Text.slice(0, MAX_BM25_TEXT_CHARS)
-          : p.bm25Text,
+        // Qdrant rejects a body holding a lone surrogate, which a UTF-16 cut
+        // anywhere upstream can leave behind; see toWellFormedText.
+        text: toWellFormedText(truncateToCharCap(p.bm25Text, MAX_BM25_TEXT_CHARS)),
         model: "qdrant/bm25",
       },
     },
-    payload: p.payload,
+    payload:
+      typeof p.payload.content === "string"
+        ? { ...p.payload, content: toWellFormedText(p.payload.content) }
+        : p.payload,
   }));
 
   let totalSkipped = 0;
```

**File**: `tests/integration/interrupted-resume-recovery.test.ts` (modified, +48/-0)
```diff
@@ -1343,6 +1343,54 @@ describe.skipIf(!shouldRun)("recovery from an interrupted update", () => {
     }
   });
 
+  it("prunes an obsolete format-1 chunk when a minified boundary splits a surrogate pair", async () => {
+    const project = path.join(root, "legacy-surrogate-boundary");
+    const file = "bundle.js";
+    // One long line with no boundary character: the legacy chunker cuts at the
+    // 600-char cap, between the halves of the emoji, and Qdrant stores U+FFFD.
+    const current = `${"a".repeat(599)}😀${"b".repeat(1000)}`;
+    const older = `${current}${"c".repeat(1200)}`;
+    const collection = collectionName(projectIdFromPath(project));
+    const client = getClient();
+    const points = async () => (await client.scroll(collection, {
+      filter: { must: [{ key: "relativePath", match: { value: file } }] },
+      with_payload: true, with_vector: true, limit: 100,
+    })).points;
+    try {
+      await writeFiles(project, { "keep.txt": "keep" });
+      await indexProject(project);
+      const profile = await loadProjectEffectiveProfile(collection);
+      const hashes = await loadProjectHashes(collection);
+      if (!profile || !hashes) throw new Error("Missing fixture metadata");
+      await saveProjectMetadata(collection, project, 1, 1, hashes, "completed", {
+        ...profile, indexFormatVersion: 1, maxChunkChars: 600,
+      });
+      await writeFiles(project, { [file]: older });
+      await updateProjectIndex(project);
+      const old = await points();
+      await writeFiles(project, { [file]: current });
+      await updateProjectIndex(project);
+      const stored = await points();
+      expect(stored.length).toBeGreaterThan(1);
+      const texts = stored.map(point => String(point.payload?.content));
+      expect(texts.some(text => text.endsWith("�"))).toBe(true);
+      expect(texts.some(text => text.startsWith("�"))).toBe(true);
+      const obsolete = old.find(point => !stored.some(({ id }) => id === point.id));
+      if (!obsolete?.vector) throw new Error("Expected an obsolete tail chunk");
+
+      // The obsolete revision returns beside the current points and manifest.
+      await client.upsert(collection, { wait: true, points: [{ id: obsolete.id, vector: obsolete.vector, payload: obsolete.payload }] });
+      expect(await points()).toHaveLength(stored.length + 1);
+      expect((await loadProjectHashes(collection))?.get(file)).toBe(hashContent(current));
+
+      await updateProjectIndex(project);
+      expect(await points()).toEqual(stored);
+      expect(await loadIndexingStatus(collection)).toBe("completed");
+    } finally {
+      await cleanupTestCollections(project);
+    }
+  });
+
   it("leaves a healthy HEEx file alone when template regions share a stored point ID", async () => {
     const project = path.join(root, "same-line-regions");
     const file = "view.heex";
```

**File**: `tests/unit/well-formed-qdrant-text.test.ts` (added, +137/-0)
```diff
@@ -0,0 +1,137 @@
+// SPDX-License-Identifier: AGPL-3.0-only
+// Copyright (C) 2026 Giancarlo Erra - Altaire Limited
+
+/**
+ * Qdrant parses request bodies as strict JSON and rejects an escaped lone
+ * surrogate ("unexpected end of hex escape"), so a chunk whose text ends in half
+ * of an emoji fails its upsert on every run, batch and per-point alike.
+ *
+ * The legacy (format 0/1) truncation cuts at a UTF-16 index, so a file whose
+ * cap falls inside an astral character produced exactly that chunk. These pin
+ * both the truncation and the write boundary.
+ */
+
+import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
+
+/** True when `text` holds a surrogate half without its partner. */
+function hasLoneSurrogate(text: string): boolean {
+  for (let i = 0; i < text.length; i++) {
+    const code = text.charCodeAt(i);
+    if (code >= 0xd800 && code <= 0xdbff) {
+      const next = text.charCodeAt(i + 1);
+      if (next >= 0xdc00 && next <= 0xdfff) {
+        i++;
+        continue;
+      }
+      return true;
+    }
+    if (code >= 0xdc00 && code <= 0xdfff) return true;
+  }
+  return false;
+}
+
+/** Every string anywhere inside `value`. */
+function strings(value: unknown): string[] {
+  if (typeof value === "string") return [value];
+  if (Array.isArray(value)) return value.flatMap(strings);
+  if (value && typeof value === "object") return Object.values(value).flatMap(strings);
+  return [];
+}
+
+const sentBodies: unknown[] = [];
+
+vi.mock("../../src/services/logger.js", () => ({
+  logger: { debug: vi.fn(), info: vi.fn(), warn: vi.fn(), error: vi.fn() },
+}));
+
+vi.mock("../../src/services/qdrant-client-compat.js", () => ({
+  ensureQdrantClientCompatibility: vi.fn(),
+}));
+
+vi.mock("@qdrant/js-client-rest", () => ({
+  QdrantClient: class {
+    async upsert(_collection: string, body: unknown) {
+      // Behave like Qdrant: a lone surrogate anywhere in the body is a 400.
+      if (strings(body).some(hasLoneSurrogate)) {
+        throw new Error("Bad Request");
+      }
+      sentBodies.push(body);
+    }
+  },
+}));
+
+beforeEach(() => {
+  sentBodies.length = 0;
+  vi.resetModules();
+});
+
+afterEach(() => {
+  vi.clearAllMocks();
+});
+
+// Ordinary prose lines (the line chunker, not the minified-file path) whose
+// 2000-unit cap lands on index 1999: "🔴" is two UTF-16 units, so a plain cut
+// keeps only its high half. The minified path cannot move its offset-derived
+// boundaries; the write-boundary guard covers it instead.
+const PROSE_LINE = `${"a".repeat(49)}\n`;
+const BEFORE_EMOJI = `${PROSE_LINE.repeat(39)}${"a".repeat(49)}`;
+const SPLIT_AT_CAP = `${BEFORE_EMOJI}🔴 tail\n${PROSE_LINE.repeat(5)}`;
+
+describe("upsertPreEmbeddedChunks", () => {
+  it("sends well-formed text when a chunk ends in half of an astral character", async () => {
+    const { upsertPreEmbeddedChunks } = await import("../../src/services/qdrant.js");
+    const broken = SPLIT_AT_CAP.substring(0, 2000);
+    expect(hasLoneSurrogate(broken)).toBe(true);
+
+    await upsertPreEmbeddedChunks("col", [
+      {
+        id: "00000000-0000-0000-0000-000000000001",
+        vector: [0.1, 0.2],
+        bm25Text: `search_document: notes.md\n${broken}`,
+        payload: { relativePath: "notes.md", content: broken },
+      },
+    ]);
+
+    expect(sentBodies).toHaveLength(1);
+    expect(strings(sentBodies[0]).some(hasLoneSurrogate)).toBe(false);
+  });
+});
+
+describe("legacy truncation", () => {
+  it("does not leave a surrogate half at the end of a truncated file chunk", async () => {
+    const { chunkFileContent } = await import("../../src/services/indexer.js");
+    const chunks = chunkFileContent("/p/notes.md", "notes.md", SPLIT_AT_CAP, {
+      maxChunkChars: 2000,
+      indexFormatVersion: 1,
+    });
+    expect(chunks.length).toBeGreaterThan(0);
+    for (const c of chunks) expect(hasLoneSurrogate(c.content)).toBe(false);
+    expect(chunks[0].content).toBe(BEFORE_EMOJI);
+  });
+
+  it("emits the stored text when a legacy minified boundary splits a surrogate pair", async () => {
+    const { chunkFileContent } = await import("../../src/services/indexer.js");
+    // One long line with no boundary character: the legacy scan splits at the cap,
+    // between the two halves of the emoji.
+    const split = `${"a".repeat(599)}😀${"b".repeat(1000)}`;
+    const ascii = `${"a".repeat(599)}xy${"b".repeat(1000)}`;
+    const options = { maxChunkChars: 600, indexFormatVersion: 1 };
+    const chunks = chunkFileContent("/p/bundle.js", "bundle.js", split, options);
+    const layout = chunkFileContent("/p/bundle.js", "bundle.js", ascii, options);
+
+    expect(chunks.length).toBeGreaterThan(1);
+    expect(chunks[0].content.endsWith("�")).toBe(true);
+    expect(chunks[1].content.startsWith("�")).toBe(true);
+    for (const c of chunks) expect(hasLoneSurrogate(c.content)).toBe(false);
+    // Same boundaries, ids and line ranges as a layout without the pair.
+    expect(chunks.map(({ i
```

#### Recent Merged Pull Requests:
- **PR #223** (2026-12-06): fix(qdrant): never send a lone UTF-16 surrogate to Qdrant (@pcherkashin)
- **PR #222** (2026-12-06): Fix stale chunks after incremental indexing (@giancarloerra)
- **PR #220** (2026-11-27): fix(symbol-graph): retry Qdrant requests on EPIPE and ECONNRESET (@giancarloerra)
- **PR #218** (2026-11-21): fix: restore CI for cargo 1.100 and for the Node 18.17 consumer install (@mgd43b)
- **PR #217** (2026-11-22): perf(graph): publish a fresh symbol-graph generation's shards in bulk (@mgd43b)
- **PR #215** (2026-11-04): Fix Ollama credential handling and MCP test teardown (@giancarloerra)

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

## X. qdrant): never send a lone UTF-16 surrogate to Qdrant

**RULE**:
When implementing operations in `src/services/chunk-split.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in giancarloerra/SocratiCode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ec6de9a7`: qdrant): never send a lone UTF-16 surrogate to Qdrant. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/services/chunk-split.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
/**
 * Cut `text` to at most `maxChars` UTF-16 units without keeping half of a
 * surrogate pair.
 *
 * A plain `substring` at a UTF-16 index can end on the high half of an astral
 * character (most emoji). That half is a lone surrogate: JSON.stringify escapes
 * it, and Qdrant's strict JSON parser rejects the whole request body, so the
 * chunk can never be stored. Dropping the dangling half keeps the cut inside the
 * cap and moves no other boundary, so ids and offsets stay as they were.
 */
export function truncateToCharCap(text: string, maxChars: number): string {
  if (text.length <= maxChars) return text;
  const last = text.charCodeAt(maxChars - 1);
  const end = last >= 0xd800 && last <= 0xdbff ? maxChars - 1 : maxChars;
  return text.substring(0, end);
}

/**
 * Replace every lone UTF-16 surrogate in `text` with U+FFFD.
 *
 * Same result as `String.prototype.toWellFormed`, which the ES2022 lib this
 * project compiles against does not declare. Applied at the Qdrant write
 * boundary, it only changes strings Qdrant would reject anyway.
 */
export function toWellFormedText(text: string): string {
  let out: string | null = null;
  let from = 0;
  for (let i = 0; i < text.len
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ec6de9a7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

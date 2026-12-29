# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: giancarloerra-socraticode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "giancarloerra-socraticode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T22:18:19.726Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-giancarloerra-socraticode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [giancarloerra-socraticode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T22:18:19.726Z`  
> **Learning ID**: `LEARN-EVO-giancarloerra-socraticode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 78%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from giancarloerra-socraticode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/giancarloerra-socraticode-learnings.md`  
> **Source**: github ([https://github.com/giancarloerra/SocratiCode](https://github.com/giancarloerra/SocratiCode))  
> **Source Version**: `0041db34`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T22:18:13.126Z  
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
> **Harvest Timestamp**: 2026-12-29T22:18:12.942Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `giancarloerra/SocratiCode`
- **Description**: Enterprise-grade (40m+ LOC) codebase intelligence, zero-setup, local & private Plugin/Skill/Extension or MCP: hybrid semantic search, polyglot dependency graphs, symbol-level impact analysis & call-flow, interactive HTML viewer, cross-project & branch-aware search, DB/API/infra knowledge. 61% less tokens, 84% fewer calls, 37x faster. Cloud in beta.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 3402 stars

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

### Incident Patch 1: `cea7f41e` (2026-12-27)
**Commit Message**: fix(watcher): release the original watch lock after a checkout change

**File**: `src/services/watcher.ts` (modified, +10/-7)
```diff
@@ -36,8 +36,8 @@ import {
 } from "./qdrant.js";
 import { assertNoReclamationBarrier } from "./reclamation-barrier.js";
 
-/** Active subscriptions per project path */
-const subscriptions = new Map<string, AsyncSubscription>();
+/** The checkout can change before stop. Release the identity locked at start. */
+const subscriptions = new Map<string, AsyncSubscription & { projectId: string }>();
 
 /** Debounce timers per project */
 const debounceTimers = new Map<string, NodeJS.Timeout>();
@@ -247,8 +247,10 @@ export async function startWatching(
     return true;
   }
 
+  let projectId: string;
   try {
-    await assertNoReclamationBarrier(projectIdFromPath(resolvedPath));
+    projectId = projectIdFromPath(resolvedPath);
+    await assertNoReclamationBarrier(projectId);
   } catch (err) {
     const message = `Refusing to watch: ${err instanceof Error ? err.message : String(err)}`;
     logger.info(message, { projectPath: resolvedPath });
@@ -258,7 +260,7 @@ export async function startWatching(
 
   // Acquire cross-process lock for watching, non-reentrantly: a watch lock
   // this process already holds is another watcher's or reclamation's.
-  const lockAcquired = await acquireProjectLock(resolvedPath, "watch", undefined, { reentrant: false });
+  const lockAcquired = await acquireProjectLock(resolvedPath, "watch", undefined, { reentrant: false, projectId });
   if (!lockAcquired) {
     logger.info("Another process is already watching this project, skipping", { projectPath: resolvedPath });
     onProgress?.(`Another process is already watching ${resolvedPath}, skipping`);
@@ -486,7 +488,8 @@ export async function startWatching(
       },
     );
 
-    const subscription: AsyncSubscription = {
+    const subscription = {
+      projectId,
       unsubscribe: async () => {
         // Invalidate this closure before awaiting the native unsubscribe. An
         // active update may finish during that await and must not schedule a
@@ -503,7 +506,7 @@ export async function startWatching(
     return true;
   } catch (err) {
     // Release lock if subscription failed
-    await releaseProjectLock(resolvedPath, "watch");
+    await releaseProjectLock(resolvedPath, "watch", projectId);
     const message = err instanceof Error ? err.message : String(err);
     logger.error("Failed to start file watcher", { projectPath: resolvedPath, error: message });
     onProgress?.(`Failed to start watching ${resolvedPath}: ${message}`);
@@ -540,7 +543,7 @@ export async function stopWatching(projectPath: string): Promise<void> {
       debounceTimers.delete(resolvedPath);
     }
 
-    await releaseProjectLock(resolvedPath, "watch");
+    await releaseProjectLock(resolvedPath, "watch", subscription.projectId);
     logger.info("File watcher stopped", { projectPath: resolvedPath });
   }
 }
```

**File**: `tests/unit/watcher.test.ts` (modified, +9/-3)
```diff
@@ -163,7 +163,7 @@ describe("watcher (unit)", () => {
 
     it("acquires a cross-process lock", async () => {
       await startWatching(TEST_PROJECT);
-      expect(mockAcquireProjectLock).toHaveBeenCalledWith(RESOLVED_PROJECT, "watch", undefined, { reentrant: false });
+      expect(mockAcquireProjectLock).toHaveBeenCalledWith(RESOLVED_PROJECT, "watch", undefined, { reentrant: false, projectId: "test-project-id" });
     });
 
     it("skips if already watching (idempotent)", async () => {
@@ -197,7 +197,7 @@ describe("watcher (unit)", () => {
 
       expect(result).toBe(false);
       expect(isWatching(TEST_PROJECT)).toBe(false);
-      expect(mockReleaseProjectLock).toHaveBeenCalledWith(RESOLVED_PROJECT, "watch");
+      expect(mockReleaseProjectLock).toHaveBeenCalledWith(RESOLVED_PROJECT, "watch", "test-project-id");
       expect(progress.some((m) => m.includes("Failed to start watching"))).toBe(true);
     });
 
@@ -317,7 +317,13 @@ describe("watcher (unit)", () => {
       await stopWatching(TEST_PROJECT);
       expect(isWatching(TEST_PROJECT)).toBe(false);
       expect(mockUnsubscribe).toHaveBeenCalled();
-      expect(mockReleaseProjectLock).toHaveBeenCalledWith(RESOLVED_PROJECT, "watch");
+      expect(mockReleaseProjectLock).toHaveBeenCalledWith(RESOLVED_PROJECT, "watch", "test-project-id");
+    });
+
+    it("releases the original watch lock after switching branches", async () => {
+      await startWatching(TEST_PROJECT);
+      await mockProjectIdFromPath.withImplementation(() => "other-branch", () => stopWatching(TEST_PROJECT));
+      expect(mockReleaseProjectLock).toHaveBeenCalledExactlyOnceWith(RESOLVED_PROJECT, "watch", "test-project-id");
     });
 
     it("does nothing for a non-watched project", async () => {
```

---

### Incident Patch 2: `ce5cf823` (2026-12-28)
**Commit Message**: Merge pull request #232 from giancarloerra/fix/index-removal-locks

fix(index): protect direct index removal from concurrent local writers

**File**: `README.md` (modified, +1/-1)
```diff
@@ -1221,7 +1221,7 @@ Once connected, the following tools are available to your AI assistant:
 | `codebase_index` | Start indexing a codebase in the background (poll `codebase_status` for progress) |
 | `codebase_stop` | Gracefully stop an in-progress indexing operation (current batch finishes and checkpoints; resume with `codebase_index`) |
 | `codebase_update` | Incremental update — only re-indexes changed files |
-| `codebase_remove` | Remove a project's index (safely stops watcher, cancels in-flight indexing/update, waits for graph build) |
+| `codebase_remove` | Stops the watcher, cancels indexing or updates and waits for graph builds before removing the index. If a lock is unavailable or lost, verify the current target before requesting removal again. |
 | `codebase_prune` | Inventory every stored project identity with its collections and metadata; delete one only by exact identity, fresh confirmation token and shared-store acknowledgement (see [Reclaiming stored identities](#reclaiming-stored-identities)) |
 | `codebase_watch` | Start/stop file watching — on start, catches up missed changes then watches for future ones |
 
```

**File**: `skills/codebase-management/references/tool-reference.md` (modified, +9/-5)
```diff
@@ -37,7 +37,7 @@ Incrementally update an existing index. Only re-indexes changed files.
 **Key behaviours:**
 - Runs synchronously (blocking), unlike `codebase_index`
 - Only processes files changed since last index (via content hash comparison)
-- Auto-starts file watcher if not already active and `SOCRATICODE_WATCHER=auto`
+- After a successful update, starts the file watcher if inactive and `SOCRATICODE_WATCHER=auto`. If a lock blocks the update, check the target and retry after the operation finishes.
 - Usually not needed if the file watcher is running
 - In `git` mode, explicitly refreshes working-tree edits without waiting for a ref/HEAD change
 
@@ -51,14 +51,18 @@ Remove a project's entire index from the vector database.
 |-----------|------|----------|---------|-------------|
 | `projectPath` | string | **yes** | — | Absolute path to the project directory |
 
-**Returns:** Confirmation of removal.
+**Returns:** Confirmation of removal, or a refusal if the index cannot be removed safely.
 
 **Key behaviours:**
 - **Destructive** — cannot be undone
 - Safely stops file watcher (same-process and cross-process)
 - Cancels in-progress indexing and drains current batch
 - Waits for in-flight graph builds to finish before deletion
-- May refuse if indexing batch can't drain within 5 minutes (retry after)
+- May refuse if an indexing batch cannot drain within 5 minutes or another local operation still holds a writer lock.
+- Do not repeat an interrupted removal automatically. Use `codebase_prune` without `apply` to inspect the original project ID. Prune refuses to delete an in-progress checkpoint. Before requesting `codebase_remove` again, reselect the original checkout, verify its ID and get fresh confirmation. If you cannot verify the target, stop. The same path can select another branch, and the same ID can refer to a rebuilt index.
+- After an interruption, indexed context may still be searchable even if the code index is gone. Check the context collection in the prune inventory before treating removal as complete.
+- If removal is refused, refresh may already have stopped. To keep the index, wait for local operations to finish and run `codebase_update`. If its result or progress says the update was skipped, retry after the lock is released. Check `codebase_status` after a successful update. In manual mode, restart a previously running watcher with `codebase_watch` and `action: "start"`.
+- For a shared index, stop writes on the other hosts before removal. Locks apply only on the current host.
 
 ---
 
@@ -103,7 +107,7 @@ Gracefully stop an in-progress indexing operation.
 - Current batch finishes and checkpoints — all progress preserved
 - Re-run `codebase_index` to resume from where it left off
 - Handles both same-process and cross-process (orphan) indexing
-- Sends SIGTERM to orphan processes holding the lock
+- Sends SIGTERM to an identified orphan indexer. If removal holds the lock or the owner cannot safely be identified, wait and retry `codebase_stop`.
 - Non-destructive — progress is never lost
 - In `git` mode, cancellation leaves an automatic refresh pending for retry; it does not disable the configured Git refresh policy
 
@@ -121,7 +125,7 @@ Start/stop/status of live file watching.
 **Returns:** Action result or list of watched projects.
 
 **Key behaviours:**
-- `start`: Runs catch-up incremental update first, then starts debounced file watcher
+- `start`: Runs catch-up first. If a lock blocks the update, the tool reports the skip and does not start a new watcher. Retry after the operation finishes.
 - `stop`: Stops same-process watcher (cross-process watchers unaffected)
 - `status`: Lists all watched projects including cross-process watchers
 - Detects if another process already watches the same project
```

**File**: `src/services/code-graph.ts` (modified, +22/-6)
```diff
@@ -47,9 +47,11 @@ import { createIgnoreFilter } from "./ignore.js";
 import { logger } from "./logger.js";
 import { gdscriptParserAvailable, setGdscriptParserAvailable } from "./parser-availability.js";
 import { deleteGraphData, describeQdrantError, getGraphMetadata, loadGraphData, loadGraphInputs, saveGraphData } from "./qdrant.js";
-import { assertNoReclamationBarrier, withWriterLock } from "./reclamation-barrier.js";
+import { assertNoReclamationBarrier, type ReclamationBarrier, withWriterLock } from "./reclamation-barrier.js";
 import {
+  cachedSymbolGraphGeneration,
   dropSymbolGraphCache,
+  dropSymbolGraphCacheGeneration,
   SymbolGraphCache,
   setSymbolGraphCache,
 } from "./symbol-graph-cache.js";
@@ -677,14 +679,28 @@ export async function awaitGraphBuild(projectPath: string): Promise<void> {
 }
 
 /** Remove a persisted code graph from Qdrant and clear cache */
-export async function removeGraph(projectPath: string): Promise<void> {
+export async function removeGraph(projectPath: string, barrier?: ReclamationBarrier): Promise<void> {
   const resolved = path.resolve(projectPath);
   graphCache.delete(resolved);
-  const projectId = projectIdFromPath(resolved);
+  const projectId = barrier?.projectId ?? projectIdFromPath(resolved);
   const graphCollName = graphCollectionName(projectId);
-  await deleteGraphData(graphCollName);
-  await deleteSymbolGraphData(projectId);
-  dropSymbolGraphCache(projectId);
+  await deleteGraphData(graphCollName, barrier);
+  const removeSymbols = async () => {
+    barrier?.assertHeld();
+    const generation = cachedSymbolGraphGeneration(projectId);
+    try {
+      await deleteSymbolGraphData(projectId, barrier);
+      barrier?.assertHeld();
+    } catch (err) {
+      // A replacement may already have published a new graph after lock loss.
+      if (barrier?.isCompromised()) dropSymbolGraphCacheGeneration(projectId, generation);
+      throw err;
+    }
+    dropSymbolGraphCache(projectId);
+  };
+  // Standalone removal must not queue behind a rebuild that started during deletion.
+  if (barrier) await coordinateProject(projectId, removeSymbols);
+  else await removeSymbols();
   logger.info("Removed code graph", { projectPath: resolved });
 }
 
```

**File**: `src/services/context-artifacts.ts` (modified, +5/-4)
```diff
@@ -55,7 +55,7 @@ import {
   searchChunksWithFilter,
   upsertPreEmbeddedChunks,
 } from "./qdrant.js";
-import { assertNoReclamationBarrier, withWriterLock } from "./reclamation-barrier.js";
+import { assertNoReclamationBarrier, type ReclamationBarrier, withWriterLock } from "./reclamation-barrier.js";
 
 /**
  * Context tools historically provisioned Ollama but did not preflight external
@@ -968,13 +968,14 @@ export async function searchArtifacts(
 /**
  * Remove all context artifacts for a project.
  */
-export async function removeAllArtifacts(projectPath: string): Promise<void> {
+export async function removeAllArtifacts(projectPath: string, barrier?: ReclamationBarrier): Promise<void> {
   const resolvedProject = path.resolve(projectPath);
-  const projectId = projectIdFromPath(resolvedProject);
+  const projectId = barrier?.projectId ?? projectIdFromPath(resolvedProject);
   const collection = contextCollectionName(projectId);
 
   await deleteCollection(collection);
-  await deleteContextMetadata(collection);
+  barrier?.assertHeld();
+  await deleteContextMetadata(collection, barrier);
 
   logger.info("Removed all context artifacts", { projectPath: resolvedProject });
 }
```

**File**: `src/services/indexer.ts` (modified, +56/-13)
```diff
@@ -71,7 +71,7 @@ import {
   saveProjectMetadata,
   upsertPreEmbeddedChunks,
 } from "./qdrant.js";
-import { assertNoReclamationBarrier } from "./reclamation-barrier.js";
+import { acquireReclamationBarrier, assertNoReclamationBarrier, ReclamationBarrierError } from "./reclamation-barrier.js";
 
 export const FILE_SCAN_BATCH = 50; // Number of files to scan/chunk in parallel (I/O only, no network)
 
@@ -1416,6 +1416,7 @@ export async function indexProject(
   onProgress?: (message: string) => void,
   extraExtensions?: Set<string>,
   target?: GitRefreshTarget,
+  reportSkipped = false,
 ): Promise<{ filesIndexed: number; chunksCreated: number; cancelled: boolean; skipped?: string }> {
   // Register dynamic AST grammars for AST-aware chunking
   ensureDynamicLanguages();
@@ -1426,7 +1427,7 @@ export async function indexProject(
   const reclaimed = await reclamationRefusal(resolvedPath, projectId);
   if (reclaimed) {
     onProgress?.(reclaimed);
-    return { filesIndexed: 0, chunksCreated: 0, cancelled: false, ...(target ? { skipped: reclaimed } : {}) };
+    return { filesIndexed: 0, chunksCreated: 0, cancelled: false, ...(target || reportSkipped ? { skipped: reclaimed } : {}) };
   }
 
   // Cross-process lock, taken non-reentrantly: a lock this process already
@@ -1442,7 +1443,7 @@ export async function indexProject(
     const msg = "Another process is already indexing this project, skipping";
     logger.info(msg, { projectPath: resolvedPath });
     onProgress?.(msg);
-    return { filesIndexed: 0, chunksCreated: 0, cancelled: false, ...(target ? { skipped: msg } : {}) };
+    return { filesIndexed: 0, chunksCreated: 0, cancelled: false, ...(target || reportSkipped ? { skipped: msg } : {}) };
   }
   const signal = beginIndexCancellation(resolvedPath);
   try {
@@ -1945,6 +1946,8 @@ export async function updateProjectIndex(
   onProgress?: (message: string) => void,
   extraExtensions?: Set<string>,
   target?: GitRefreshTarget,
+  // Tool responses need the reason. Preserve the zero-count result for existing callers.
+  reportSkipped = false,
 ): Promise<{ added: number; updated: number; removed: number; chunksCreated: number; cancelled: boolean; skipped?: string }> {
   ensureDynamicLanguages();
 
@@ -1954,7 +1957,7 @@ export async function updateProjectIndex(
   const reclaimed = await reclamationRefusal(resolvedPath, projectId);
   if (reclaimed) {
     onProgress?.(reclaimed);
-    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target ? { skipped: reclaimed } : {}) };
+    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target || reportSkipped ? { skipped: reclaimed } : {}) };
   }
 
   // Cross-process lock, taken non-reentrantly; the full-index fallback below
@@ -1970,7 +1973,7 @@ export async function updateProjectIndex(
     const msg = "Another process is already indexing this project, skipping";
     logger.info(msg, { projectPath: resolvedPath });
     onProgress?.(msg);
-    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target ? { skipped: msg } : {}) };
+    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target || reportSkipped ? { skipped: msg } : {}) };
   }
 
   const signal = beginIndexCancellation(resolvedPath);
@@ -2515,18 +2518,58 @@ export async function updateProjectIndex(
   }
 }
 
-/** Remove an entire project index */
+const activeRemovals = new Set<Promise<void>>();
+let removalsStopped = false;
+
+/** Shutdown must not release the barrier while a delete is still in flight. */
+export async function drainProjectRemovals(): Promise<void> {
+  removalsStopped = true;
+  // The original callers receive any errors. Shutdown needs to wait for every finally block.
+  await Promise.allSettled(activeRemovals);
+}
+
+/** Remove an entire project index. */
 export async function removeProjectIndex(projectPath: string): Promise<void> {
+  if (removalsStopped) throw new Error("Cannot remove an index while the server is shutting down.");
+  const removal = removeUnderBarrier(projectPath);
+  activeRemovals.add(removal);
+  try {
+    await removal;
+  } finally {
+    activeRemovals.delete(removal);
+  }
+}
+
+async function removeUnderBarrier(projectPath: string): Promise<void> {
   const resolvedPath = path.resolve(projectPath);
   const projectId = projectIdFromPath(resolvedPath);
   const collection = collectionName(projectId);
-  await deleteCollection(collection);
-  await deleteProjectMetadata(collection);
-  // Also remove the code graph
-  await removeGraph(resolvedPath);
-  // Also remove context artifacts (if any)
-  await removeAllArtifacts(resolvedPath);
-  invalidateProjectHashesForIdentity(projectId);
+  // A writer can outlive the stop timeout or start between the last check and deletion.
+  const barrier = await acquireReclamationBarrier(projectId);
+  if (!barrier) {
+    throw new ReclamationBarrierError(projectId, [
+  
```

**File**: `src/services/lock.ts` (modified, +22/-7)
```diff
@@ -89,15 +89,16 @@ export async function acquireIdentityLock(
   onCompromised?: (err: Error) => void | Promise<void>,
   projectPath: string = projectId,
   reentrant = true,
+  publishPid = true,
 ): Promise<boolean> {
   ensureLockDir();
 
   const key = identityLockKey(projectId, operation);
   const filePath = lockFilePath(key);
 
-  // Ensure the file to lock exists (proper-lockfile requires it)
+  // The lock file must exist before acquisition. Only the holder may publish a PID.
   if (!fs.existsSync(filePath)) {
-    fs.writeFileSync(filePath, `${process.pid}\n`, "utf-8");
+    fs.writeFileSync(filePath, "", { flag: "a" });
   }
 
   // A lock this process holds belongs to whoever took it; a non-reentrant caller must not adopt it.
@@ -137,11 +138,22 @@ export async function acquireIdentityLock(
       },
     });
 
-    // Always stamp our PID into the lock file after acquiring it — even if the file
-    // already existed with a stale PID from a prior run. getLockHolderPid reads this
-    // to identify which process currently owns the lock across process boundaries.
-    fs.writeFileSync(filePath, `${process.pid}\n`, "utf-8");
+    try {
+      fs.writeFileSync(filePath, publishPid ? `${process.pid}\n` : "", "utf-8");
+    } catch (err) {
+      try {
+        await release();
+      } catch (releaseError) {
+        logger.warn("Failed to release project lock after PID write failure", {
+          projectPath,
+          operation,
+          error: releaseError instanceof Error ? releaseError.message : String(releaseError),
+        });
+      }
+      throw err;
+    }
 
+    // Only publish at acquisition. A stale holder releasing late must not clear a successor's PID.
     heldLocks.set(key, release);
     logger.debug("Acquired project lock", { projectPath, operation, key });
     return true;
@@ -262,7 +274,8 @@ export async function isProjectIdentityLocked(projectId: string, operation: stri
 export async function getLockHolderPid(projectPath: string, operation: string): Promise<number | null> {
   ensureLockDir();
 
-  const key = lockKey(projectPath, operation);
+  const projectId = projectIdFromPath(path.resolve(projectPath));
+  const key = identityLockKey(projectId, operation);
   const filePath = lockFilePath(key);
 
   if (!fs.existsSync(filePath)) return null;
@@ -271,6 +284,8 @@ export async function getLockHolderPid(projectPath: string, operation: string):
   try {
     const locked = await lockfile.check(filePath, { stale: STALE_MS, realpath: false });
     if (!locked) return null;
+    // A deletion can hold these locks before it has cleared a previous writer's PID.
+    if ((operation === "index" || operation === "watch") && await isProjectIdentityLocked(projectId, "prune")) return null;
   } catch {
     return null;
   }
```

**File**: `src/services/qdrant.ts` (modified, +10/-3)
```diff
@@ -23,6 +23,7 @@ import {
 import { automaticCleanupEnabled, captureLocalIndexOwnership, parseLocalIndexOwnership } from "./local-index-ownership.js";
 import { logger } from "./logger.js";
 import { ensureQdrantClientCompatibility } from "./qdrant-client-compat.js";
+import type { ReclamationBarrier } from "./reclamation-barrier.js";
 
 const MAX_RETRIES = 3;
 const BASE_DELAY_MS = 500;
@@ -1972,14 +1973,16 @@ function readLayoutFingerprints(files: unknown, destination: Map<string, string>
 
 /** Delete project metadata.
  * Errors are logged but not propagated (best-effort deletion). */
-export async function deleteProjectMetadata(collName: string): Promise<void> {
+export async function deleteProjectMetadata(collName: string, barrier?: ReclamationBarrier): Promise<void> {
   try {
     await ensureMetadataCollection();
     const qdrant = getClient();
     const id = metadataPointId(collName);
     logger.warn("Deleting project metadata", { collName });
+    barrier?.assertHeld();
     await qdrant.delete(METADATA_COLLECTION, { points: [id] });
   } catch (err) {
+    if (barrier?.isCompromised()) throw err;
     logger.warn("deleteProjectMetadata failed (ignored)", {
       collName,
       error: err instanceof Error ? err.message : String(err),
@@ -2150,14 +2153,16 @@ export async function loadGraphInputs(graphCollName: string): Promise<GraphInput
 
 /** Delete graph data from metadata.
  * Errors are logged but not propagated (best-effort deletion). */
-export async function deleteGraphData(graphCollName: string): Promise<void> {
+export async function deleteGraphData(graphCollName: string, barrier?: ReclamationBarrier): Promise<void> {
   try {
     await ensureMetadataCollection();
     const qdrant = getClient();
     const id = metadataPointId(graphCollName);
     logger.warn("Deleting graph data", { graphCollName });
+    barrier?.assertHeld();
     await qdrant.delete(METADATA_COLLECTION, { points: [id] });
   } catch (err) {
+    if (barrier?.isCompromised()) throw err;
     logger.warn("deleteGraphData failed (ignored)", {
       graphCollName,
       error: err instanceof Error ? err.message : String(err),
@@ -2279,14 +2284,16 @@ export async function getContextMetadata(contextCollName: string): Promise<{
 
 /** Delete context artifact metadata.
  * Errors are logged but not propagated (best-effort deletion). */
-export async function deleteContextMetadata(contextCollName: string): Promise<void> {
+export async function deleteContextMetadata(contextCollName: string, barrier?: ReclamationBarrier): Promise<void> {
   try {
     await ensureMetadataCollection();
     const qdrant = getClient();
     const id = metadataPointId(contextCollName);
     logger.warn("Deleting context metadata", { contextCollName });
+    barrier?.assertHeld();
     await qdrant.delete(METADATA_COLLECTION, { points: [id] });
   } catch (err) {
+    if (barrier?.isCompromised()) throw err;
     logger.warn("deleteContextMetadata failed (ignored)", {
       contextCollName,
       error: err instanceof Error ? err.message : String(err),
```

**File**: `src/services/reclamation-barrier.ts` (modified, +28/-6)
```diff
@@ -17,8 +17,10 @@ export class ReclamationBarrierError extends Error {
   constructor(
     readonly projectId: string,
     detail: string,
+    cause?: unknown,
   ) {
-    super(`Project ${projectId} is being reclaimed: ${detail}`);
+    const reason = cause === undefined ? "" : ` Request failed: ${cause instanceof Error ? cause.message : String(cause)}`;
+    super(`Project ${projectId} is being reclaimed: ${detail}${reason}`, cause === undefined ? undefined : { cause });
     this.name = "ReclamationBarrierError";
   }
 }
@@ -50,6 +52,8 @@ export async function withWriterLock<T>(projectId: string, operation: WriterOper
 }
 
 export interface ReclamationBarrier {
+  readonly projectId: string;
+  assertHeld(cause?: unknown): void;
   /** True once proper-lockfile reported any barrier lock lost; the delete must not proceed. */
   isCompromised(): boolean;
   release(): Promise<void>;
@@ -64,11 +68,15 @@ export async function acquireReclamationBarrier(projectId: string): Promise<Recl
   heldBarriers.add(projectId);
 
   let compromised = false;
-  const acquired: string[] = [];
+  const acquired = new Set<string>();
   const undo = async () => {
-    heldBarriers.delete(projectId);
-    for (const operation of [...acquired].reverse()) {
-      await releaseIdentityLock(projectId, operation);
+    try {
+      for (const operation of [...operations].reverse()) {
+        // Ownership can change while an earlier release is in flight.
+        if (acquired.delete(operation)) await releaseIdentityLock(projectId, operation);
+      }
+    } finally {
+      heldBarriers.delete(projectId);
     }
   };
 
@@ -81,10 +89,13 @@ export async function acquireReclamationBarrier(projectId: string): Promise<Recl
         operation,
         (err) => {
           compromised = true;
+          acquired.delete(operation);
           logger.warn("Reclamation barrier lock compromised", { projectId, operation, error: err.message });
         },
         projectId,
         false,
+        // Older clients signal the PID in an index or watch lock without checking for reclamation.
+        operation !== "index" && operation !== "watch",
       );
     } catch (err) {
       logger.warn("Reclamation barrier lock acquisition threw", {
@@ -97,10 +108,21 @@ export async function acquireReclamationBarrier(projectId: string): Promise<Recl
       await undo();
       return null;
     }
-    acquired.push(operation);
+    acquired.add(operation);
   }
 
   return {
+    projectId,
+    assertHeld(cause) {
+      if (compromised) {
+        throw new ReclamationBarrierError(projectId, [
+          "removal lock lost. Removal may be incomplete. Do not retry automatically.",
+          "Run codebase_prune without apply to inspect what remains for this project ID.",
+          "Prune refuses an in-progress checkpoint. Verify the original project ID on the selected checkout and get fresh confirmation before requesting codebase_remove again.",
+          "The branch may have changed or the index may have been rebuilt.",
+        ].join(" "), cause);
+      }
+    },
     isCompromised: () => compromised,
     release: undo,
   };
```

---

### Incident Patch 3: `43e424a4` (2026-12-27)
**Commit Message**: fix(index): report blocked updates before starting a watcher

**File**: `skills/codebase-management/references/tool-reference.md` (modified, +3/-2)
```diff
@@ -37,7 +37,7 @@ Incrementally update an existing index. Only re-indexes changed files.
 **Key behaviours:**
 - Runs synchronously (blocking), unlike `codebase_index`
 - Only processes files changed since last index (via content hash comparison)
-- Auto-starts file watcher if not already active and `SOCRATICODE_WATCHER=auto`
+- After a successful update, starts the file watcher if inactive and `SOCRATICODE_WATCHER=auto`. If a lock blocks the update, check the target and retry after the operation finishes.
 - Usually not needed if the file watcher is running
 - In `git` mode, explicitly refreshes working-tree edits without waiting for a ref/HEAD change
 
@@ -60,6 +60,7 @@ Remove a project's entire index from the vector database.
 - Waits for in-flight graph builds to finish before deletion
 - May refuse if an indexing batch cannot drain within 5 minutes or another local operation still holds a writer lock.
 - Do not repeat an interrupted removal automatically. Use `codebase_prune` without `apply` to inspect the original project ID. Prune refuses to delete an in-progress checkpoint. Before requesting `codebase_remove` again, reselect the original checkout, verify its ID and get fresh confirmation. If you cannot verify the target, stop. The same path can select another branch, and the same ID can refer to a rebuilt index.
+- After an interruption, indexed context may still be searchable even if the code index is gone. Check the context collection in the prune inventory before treating removal as complete.
 - If removal is refused, refresh may already have stopped. To keep the index, wait for local operations to finish and run `codebase_update`. If its result or progress says the update was skipped, retry after the lock is released. Check `codebase_status` after a successful update. In manual mode, restart a previously running watcher with `codebase_watch` and `action: "start"`.
 - For a shared index, stop writes on the other hosts before removal. Locks apply only on the current host.
 
@@ -124,7 +125,7 @@ Start/stop/status of live file watching.
 **Returns:** Action result or list of watched projects.
 
 **Key behaviours:**
-- `start`: Runs catch-up incremental update first, then starts debounced file watcher
+- `start`: Runs catch-up first. If a lock blocks the update, the tool reports the skip and does not start a new watcher. Retry after the operation finishes.
 - `stop`: Stops same-process watcher (cross-process watchers unaffected)
 - `status`: Lists all watched projects including cross-process watchers
 - Detects if another process already watches the same project
```

**File**: `src/services/indexer.ts` (modified, +4/-2)
```diff
@@ -1945,6 +1945,8 @@ export async function updateProjectIndex(
   onProgress?: (message: string) => void,
   extraExtensions?: Set<string>,
   target?: GitRefreshTarget,
+  // Tool responses need the reason. Preserve the zero-count result for existing callers.
+  reportSkipped = false,
 ): Promise<{ added: number; updated: number; removed: number; chunksCreated: number; cancelled: boolean; skipped?: string }> {
   ensureDynamicLanguages();
 
@@ -1954,7 +1956,7 @@ export async function updateProjectIndex(
   const reclaimed = await reclamationRefusal(resolvedPath, projectId);
   if (reclaimed) {
     onProgress?.(reclaimed);
-    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target ? { skipped: reclaimed } : {}) };
+    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target || reportSkipped ? { skipped: reclaimed } : {}) };
   }
 
   // Cross-process lock, taken non-reentrantly; the full-index fallback below
@@ -1970,7 +1972,7 @@ export async function updateProjectIndex(
     const msg = "Another process is already indexing this project, skipping";
     logger.info(msg, { projectPath: resolvedPath });
     onProgress?.(msg);
-    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target ? { skipped: msg } : {}) };
+    return { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, ...(target || reportSkipped ? { skipped: msg } : {}) };
   }
 
   const signal = beginIndexCancellation(resolvedPath);
```

**File**: `src/tools/index-tools.ts` (modified, +5/-4)
```diff
@@ -355,7 +355,7 @@ export async function handleIndexTool(
       const gitOperation = await prepareGitIndex(resolved, updateExtraExts.size > 0 ? updateExtraExts : undefined);
       let result: Awaited<ReturnType<typeof updateProjectIndex>>;
       try {
-        result = await updateProjectIndex(projectPath, onProgress, updateExtraExts.size > 0 ? updateExtraExts : undefined, gitOperation?.target);
+        result = await updateProjectIndex(projectPath, onProgress, updateExtraExts.size > 0 ? updateExtraExts : undefined, gitOperation?.target, true);
         await finishGitIndex(resolved, gitOperation, result);
       } catch (err) {
         await finishGitIndex(resolved, gitOperation, { cancelled: false, skipped: err instanceof Error ? err.message : String(err) });
@@ -373,8 +373,8 @@ export async function handleIndexTool(
         ...progressMessages,
       ];
 
-      // Auto-start watcher after successful update (not cancelled)
-      if (!result.cancelled && !isWatching(resolved)) {
+      // Auto-start only after the update actually ran.
+      if (!result.cancelled && !result.skipped && !isWatching(resolved)) {
         const started = await startWatchingAutomatically(resolved);
         if (started) {
           logger.info("Auto-started file watcher after update", { projectPath: resolved });
@@ -563,7 +563,8 @@ export async function handleIndexTool(
         const resolved = path.resolve(projectPath);
         let updateSummary = "";
         try {
-          const result = await updateProjectIndex(resolved, onProgress);
+          const result = await updateProjectIndex(resolved, onProgress, undefined, undefined, true);
+          if (result.skipped) return `Watcher catch-up skipped: ${result.skipped}. Retry codebase_watch start after the operation finishes.`;
           const changed = result.added + result.updated + result.removed;
           if (changed > 0) {
             updateSummary = `\nCaught up ${changed} change(s) since last session: ${result.added} added, ${result.updated} updated, ${result.removed} removed.`;
```

**File**: `tests/unit/reclamation-lock-orderings.test.ts` (modified, +2/-0)
```diff
@@ -358,6 +358,8 @@ describe("reclamation holds the writer's lock before the writer asks", () => {
     const result = await updateProjectIndex(project);
 
     expect(result).toEqual({ added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false });
+    const reported = await updateProjectIndex(project, undefined, undefined, undefined, true);
+    expect(reported.skipped).toContain("Another process is already indexing");
     expect(storeWrites).not.toHaveBeenCalled();
     expect(holdsIdentityLock(identity, "index")).toBe(true);
     await releaseIdentityLock(identity, "index");
```

**File**: `tests/unit/reclamation-writers.test.ts` (modified, +6/-0)
```diff
@@ -106,6 +106,12 @@ describe.each(refusals)("writers stop on %s", (_what, makeAnswer) => {
     expect(mockAcquireProjectLock).not.toHaveBeenCalled();
   });
 
+  it("reports the skip reason when a tool needs to distinguish refusal from a clean index", async () => {
+    const result = await updateProjectIndex(project, undefined, undefined, undefined, true);
+    expect(result.skipped).toContain(barrierAnswer?.message);
+    expect(mockAcquireProjectLock).not.toHaveBeenCalled();
+  });
+
   it("startWatching answers false and takes no lock", async () => {
     const progress: string[] = [];
     expect(await startWatching(project, (message) => progress.push(message))).toBe(false);
```

**File**: `tests/unit/remove-tools.test.ts` (modified, +17/-0)
```diff
@@ -303,6 +303,23 @@ describe("manual indexing mode", () => {
     expect(mockGetExistingGraph).not.toHaveBeenCalled();
   });
 
+  it.each(["codebase_update", "codebase_watch"])("%s reports a blocked catch-up without starting a watcher", async (name) => {
+    const skipped = "Refusing to index: project is being reclaimed";
+    const refusal = { added: 0, updated: 0, removed: 0, chunksCreated: 0, cancelled: false, skipped };
+    mockUpdateProjectIndex.mockResolvedValueOnce(refusal);
+    const result = await handleIndexTool(name, { projectPath: TEST_PATH, action: "start" });
+    expect(result).toContain(skipped);
+    expect(result).not.toMatch(/Updated project index|already up to date|Started watching/);
+    expect(mockStartWatchingAutomatically).not.toHaveBeenCalled();
+    expect(mockStartWatching).not.toHaveBeenCalled();
+  });
+
+  it("still starts the watcher after a successful catch-up with no changes", async () => {
+    const result = await handleIndexTool("codebase_watch", { projectPath: TEST_PATH, action: "start" });
+    expect(result).toContain("Index is already up to date.");
+    expect(mockStartWatching).toHaveBeenCalledWith(TEST_PATH);
+  });
+
   it("preserves post-update automatic watcher startup in the default mode", async () => {
     const result = await handleIndexTool("codebase_update", {
       projectPath: TEST_PATH,
```

#### Recent Merged Pull Requests:
- **PR #233** (2026-12-29): fix(index): report failed direct index deletions (@giancarloerra)
- **PR #232** (2026-12-28): fix(index): protect direct index removal from concurrent local writers (@giancarloerra)
- **PR #227** (2026-12-27): fix(qdrant): retry metadata requests on a closed connection (@shaitourchin)
- **PR #225** (2026-12-12): docs: document symbol graph tools and built-in extensions (@giancarloerra)
- **PR #223** (2026-12-06): fix(qdrant): never send a lone UTF-16 surrogate to Qdrant (@pcherkashin)
- **PR #222** (2026-12-06): Fix stale chunks after incremental indexing (@giancarloerra)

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

## X. watcher): release the original watch lock after a checkout change

**RULE**:
When implementing operations in `src/services/watcher.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in giancarloerra/SocratiCode. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cea7f41e`: watcher): release the original watch lock after a checkout change. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/services/watcher.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
/** The checkout can change before stop. Release the identity locked at start. */
const subscriptions = new Map<string, AsyncSubscription & { projectId: string }>();
  let projectId: string;
    projectId = projectIdFromPath(resolvedPath);
    await assertNoReclamationBarrier(projectId);
  const lockAcquired = await acquireProjectLock(resolvedPath, "watch", undefined, { reentrant: false, projectId });
    const subscription = {
      projectId,
    await releaseProjectLock(resolvedPath, "watch", projectId);
    await releaseProjectLock(resolvedPath, "watch", subscription.projectId);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
/** Active subscriptions per project path */
const subscriptions = new Map<string, AsyncSubscription>();
    await assertNoReclamationBarrier(projectIdFromPath(resolvedPath));
  const lockAcquired = await acquireProjectLock(resolvedPath, "watch", undefined, { reentrant: false });
    const subscription: AsyncSubscription = {
    await releaseProjectLock(resolvedPath, "watch");
    await releaseProjectLock(resolvedPath, "watch");
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cea7f41e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

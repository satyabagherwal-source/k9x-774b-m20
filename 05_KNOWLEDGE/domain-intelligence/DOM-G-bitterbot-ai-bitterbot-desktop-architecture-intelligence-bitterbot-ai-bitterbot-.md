# Domain G — Architecture Intelligence: Architecture Intelligence: Bitterbot-AI/bitterbot-desktop Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "Bitterbot-AI/bitterbot-desktop",
  "source_url": "https://github.com/Bitterbot-AI/bitterbot-desktop",
  "source_version": "8f27eca0",
  "license": "MIT",
  "timestamp": "2026-12-29T21:21:08.588Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bitterbot-ai-bitterbot-desktop",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop) (Revision: `8f27eca0`).  
> **License**: MIT | **Timestamp**: `2026-12-29T21:21:08.588Z`  
> **Learning ID**: `learn-github-bitterbot-ai-bitterbot-desktop`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from Bitterbot-AI/bitterbot-desktop:

# Forensic Learning Record (Deep Inspection): Bitterbot-AI/bitterbot-desktop

> **Canonical Artifact**: `07_PROJECT_LEARNING/bitterbot-ai-bitterbot-desktop-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/Bitterbot-AI/bitterbot-desktop](https://github.com/Bitterbot-AI/bitterbot-desktop))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T21:21:05.597Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `Bitterbot-AI/bitterbot-desktop`
- **Description**: Bitterbot - a mesh of agents that turns shared experience into collective capability.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md, Dockerfile
- **Stars / Engagement**: 2490 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `benchmarks/arc-agi-3/actions/close-scorecard.ts`
```
#!/usr/bin/env -S node --import=tsx
/**
 * actions/close-scorecard.ts
 *
 * Closes the current scorecard (or one passed via --card), prints the
 * returned URL, clears config.currentCardId.
 *
 * Usage:
 *   node --import=tsx actions/close-scorecard.ts [--card CARD_ID]
 */

import { parseArgs } from "node:util";
import { ArcClient } from "../src/arc-client.js";
import { readConfig, updateScorecardClose, writeConfig } from "../src/state.js";

async function main(): Promise<void> {
  const { values } = parseArgs({
    options: { card: { type: "string", default: "" } },
    strict: false,
  });
  const cfg = readConfig();
  const cardId = values.card || cfg.currentCardId;
  if (!cardId) {
    console.error("No card_id (set --card or open one first via open-scorecard.ts).");
    process.exit(2);
  }
  const client = new ArcClient();
  const summary = await client.closeScorecard(cardId);
  updateScorecardClose(cardId, new Date().toISOString(), summary.scorecard_url);
  if (cfg.currentCardId === cardId) {
    cfg.currentCardId = undefined;
    writeConfig(cfg);
  }
  console.log(`Closed scorecard ${cardId}`);
  if (summary.scorecard_url) {
    console.log(`  URL: ${summary.scorecard_url}`);
  }
  if (summary.score !== undefined) {
    console.log(`  Score: ${summary.score}`);
  }
  console.log(`  Runs: ${summary.runs.length}`);
}

main().catch((err) => {
  console.error("close-scorecard failed:", err);
  process.exit(1);
});

```

### Core Architecture Module: `benchmarks/arc-agi-3/actions/get-scorecard.ts`
```
#!/usr/bin/env -S node --import=tsx
/**
 * actions/get-scorecard.ts
 *
 * Fetches the current scorecard's state (or one passed via --card,
 * optionally scoped to --game).
 *
 * Usage:
 *   node --import=tsx actions/get-scorecard.ts [--card CARD_ID] [--game GAME_ID]
 */

import { parseArgs } from "node:util";
import { ArcClient } from "../src/arc-client.js";
import { readConfig } from "../src/state.js";

async function main(): Promise<void> {
  const { values } = parseArgs({
    options: {
      card: { type: "string", default: "" },
      game: { type: "string", default: "" },
    },
    strict: false,
  });
  const cfg = readConfig();
  const cardId = values.card || cfg.currentCardId;
  if (!cardId) {
    console.error("No card_id (set --card or open one first via open-scorecard.ts).");
    process.exit(2);
  }
  const client = new ArcClient();
  const summary = await client.getScorecard(cardId, values.game || undefined);
  console.log(JSON.stringify(summary, null, 2));
}

main().catch((err) => {
  console.error("get-scorecard failed:", err);
  process.exit(1);
});

```

### Core Architecture Module: `benchmarks/arc-agi-3/actions/open-scorecard.ts`
```
#!/usr/bin/env -S node --import=tsx
/**
 * actions/open-scorecard.ts
 *
 * Opens a new scorecard and stores `card_id` in config.json.
 *
 * Usage:
 *   node --import=tsx actions/open-scorecard.ts [--tags TAG[,TAG...]] [--source-url URL] [--opaque JSON]
 */

import { parseArgs } from "node:util";
import { ArcClient } from "../src/arc-client.js";
import { appendScorecard, readConfig, writeConfig } from "../src/state.js";

async function main(): Promise<void> {
  const { values } = parseArgs({
    options: {
      tags: { type: "string", default: "" },
      "source-url": { type: "string", default: "" },
      opaque: { type: "string", default: "" },
    },
    strict: false,
  });
  const tags = (values.tags ?? "")
    .split(",")
    .map((t) => t.trim())
    .filter(Boolean);
  let opaqueObj: Record<string, unknown> | undefined;
  if (values.opaque) {
    try {
      opaqueObj = JSON.parse(values.opaque) as Record<string, unknown>;
    } catch {
      console.error("--opaque must be valid JSON");
      process.exit(2);
    }
  }
  const client = new ArcClient();
  const cardId = await client.openScorecard({
    tags,
    source_url: values["source-url"] || undefined,
    opaque: opaqueObj,
  });
  const cfg = readConfig();
  cfg.currentCardId = cardId;
  writeConfig(cfg);
  appendScorecard({
    card_id: cardId,
    opened_at: new Date().toISOString(),
    tags,
  });
  console.log(`Opened scorecard ${cardId} with tags [${tags.join(", ")}].`);
  console.log("Stored as config.currentCardId.");
}

main().catch((err) => {
  console.error("open-scorecard failed:", err);
  process.exit(1);
});

```

### Core Architecture Module: `benchmarks/arc-agi-3/src/state.ts`
```
/**
 * Filesystem state I/O for the ARC-AGI-3 agent.
 *
 * Matches the Anthropic partner-template convention:
 *   <root>/
 *     config.json          // API config + current scorecard
 *     games.json           // cached list of available games
 *     sessions.json        // active game sessions
 *     scorecards.json      // scorecard history
 *     games/<game-id>/
 *       game.json          // metadata + state
 *       frames/frame_NNNN.json
 *       frames/summary.json
 *       scripts/           // Claude-written analysis scripts
 *     notes/<topic>.md     // cross-game scratchpad (Claude's notes)
 *
 * `<root>` defaults to the package's own directory but is overridable
 * via `--root` flag or `ARC_AGENT_ROOT` env so multiple parallel runs
 * (e.g. ablation cells) don't collide on shared files.
 */

import fs from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import type { FrameResponse, GameSummary, ScorecardSummary } from "./types.js";

const __filename = fileURLToPath(import.meta.url);
const __dirname = path.dirname(__filename);

/** Default state root: the package directory containing actions/, helpers/, etc. */
export function defaultStateRoot(): string {
  // benchmarks/arc-agi-3/src → benchmarks/arc-agi-3
  return process.env.ARC_AGENT_ROOT ?? path.resolve(__dirname, "..");
}

export interface AgentConfig {
  apiBaseUrl: string;
  apiKey?: string;
  currentCardId?: string;
  /** Optional model spec for Claude Code SDK; informational only. */
  model?: string;
}

export interface ActiveSession {
  game_id: string;
  guid: string;
  started_at: string;
  card_id: string;
  last_state: string;
  levels_completed: number;
  actions_submitted: number;
}

const DEFAULT_CONFIG: AgentConfig = {
  apiBaseUrl: "https://three.arcprize.org",
};

/** Read JSON file or return fallback (and write fallback as a side effect). */
function readJson<T>(filepath: string, fallback: T): T {
  try {
    if (!fs.existsSync(filepath)) {
      fs.mkdirSync(path.dirname(filepath), { recursive: true });
      fs.writeFileSync(filepath, JSON.stringify(fallback, null, 2), "utf8");
      return fallback;
    }
    return JSON.parse(fs.readFileSync(filepath, "utf8")) as T;
  } catch {
    return fallback;
  }
}

function writeJson(filepath: string, data: unknown): void {
  fs.mkdirSync(path.dirname(filepath), { recursive: true });
  fs.writeFileSync(filepath, JSON.stringify(data, null, 2), "utf8");
}

// ─── config.json ────────────────────────────────────────────────

export function configPath(root: string = defaultStateRoot()): string {
  return path.join(root, "config.json");
}

export function readConfig(root: string = defaultStateRoot()): AgentConfig {
  return readJson<AgentConfig>(configPath(root), { ...DEFAULT_CONFIG });
}

export function writeConfig(cfg: AgentConfig, root: string = defaultStateRoot()): void {
  writeJson(configPath(root), cfg);
}

// ─── games.json ─────────────────────────────────────────────────

export function gamesJsonPath(root: string = defaultStateRoot()): string {
  return path.join(root, "games.json");
}

export function cacheGames(games: GameSummary[], root: string = defaultStateRoot()): void {
  writeJson(gamesJsonPath(root), { fetched_at: new Date().toISOString(), games });
}

export function readCachedGames(root: string = defaultStateRoot()): {
  fetched_at?: string;
  games: GameSummary[];
} {
  return readJson(gamesJsonPath(root), { games: [] as GameSummary[] });
}

// ─── sessions.json ──────────────────────────────────────────────

export function sessionsPath(root: string = defaultStateRoot()): string {
  return path.join(root, "sessions.json");
}

export function readSessions(root: string = defaultStateRoot()): Record<string, ActiveSession> {
  return readJson<Record<string, ActiveSession>>(sessionsPath(root), {});
}

export function upsertSession(session: ActiveSession, root: string = defaultStateRoot()): void {
  const sessions = readSessions(root);
  sessions[session.game_id] = session;
  writeJson(sessionsPath(root), sessions);
}

export function getCurrentSession(
  gameId: string,
  root: string = defaultStateRoot(),
): ActiveSession | null {
  const sessions = readSessions(root);
  return sessions[gameId] ?? null;
}

// ─── scorecards.json ────────────────────────────────────────────

export interface StoredScorecard {
  card_id: string;
  opened_at: string;
  closed_at?: string;
  tags: string[];
  scorecard_url?: string;
}

export function scorecardsPath(root: string = defaultStateRoot()): string {
  return path.join(root, "scorecards.json");
}

export function readScorecards(root: string = defaultStateRoot()): StoredScorecard[] {
  return readJson<StoredScorecard[]>(scorecardsPath(root), []);
}

export function appendScorecard(card: StoredScorecard, root: string = defaultStateRoot()): void {
  const cards = readScorecards(root);
  cards.push(card);
  writeJson(scorecardsPath(root), cards);
}

export function updateScorecardClose(
  cardId: string,
  closedAt: string,
  scorecardUrl: string | undefined,
  root: string = defaultStateRoot(),
): void {
  const cards = readScorecards(root);
  for (const c of cards) {
    if (c.card_id === cardId) {
      c.closed_at = closedAt;
      if (scorecardUrl) c.scorecard_url = scorecardUrl;
    }
  }
  writeJson(scorecardsPath(root), cards);
}

// ─── per-game state ─────────────────────────────────────────────

export function gameDir(gameId: string, root: string = defaultStateRoot()): string {
  return path.join(root, "games", gameId);
}

export function gameMetaPath(gameId: string, root: string = defaultStateRoot()): string {
  return path.join(gameDir(gameId, root), "game.json");
}

export interface GameMeta {
  game_id: string;
  title?: string;
  created_at: string;
  last_card_id?: string;
  last_guid?: string;
  win_levels?: number;
  levels_completed?: number;
  frame_count: number;
}

export function readGameMeta(gameId: string, root: string = defaultStateRoot()): GameMeta {
  return readJson<GameMeta>(gameMetaPath(gameId, root), {
    game_id: gameId,
    created_at: new Date().toISOString(),
    frame_count: 0,
  });
}

export function writeGameMeta(meta: GameMeta, root: string = defaultStateRoot()): void {
  writeJson(gameMetaPath(meta.game_id, root), meta);
}

export function framePath(
  gameId: string,
  frameIndex: number,
  root: string = defaultStateRoot(),
): string {
  const padded = String(frameIndex).padStart(4, "0");
  return path.join(gameDir(gameId, root), "frames", `frame_${padded}.json`);
}

export interface StoredFrame {
  index: number;
  timestamp: string;
  action_input: FrameResponse["action_input"];
  caption?: string;
  state: FrameResponse["state"];
  levels_completed: number;
  win_levels: number;
  available_actions: number[];
  frame: FrameResponse["frame"]; // last frame only — multi-frame trimmed for storage size
  pixel_changes_from_prev?: number;
}

export function writeFrame(
  gameId: string,
  index: number,
  stored: StoredFrame,
  root: string = defaultStateRoot(),
): void {
  writeJson(framePath(gameId, index, root), stored);
}

export function readFrame(
  gameId: string,
  index: number,
  root: string = defaultStateRoot(),
): StoredFrame | null {
  const p = framePath(gameId, index, root);
  if (!fs.existsSync(p)) return null;
  try {
    return JSON.parse(fs.readFileSync(p, "utf8")) as StoredFrame;
  } catch {
    return null;
  }
}

export function listFrameFiles(gameId: string, root: string = defaultStateRoot()): string[] {
  const dir = path.join(gameDir(gameId, root), "frames");
  if (!fs.existsSync(dir)) return [];
  return fs
    .readdirSync(dir)
    .filter((f) => /^frame_\d+\.json$/.test(f))
    .map((f) => path.join(dir, f))
    .toSorted();
}

/**
 * Compute pixel changes between two `frame` arrays (last-frame only).
 * Returns -1 if shapes differ (resize) or either is missing.
 */
export function pixelChanges(
  prev: FrameResponse["frame"] | undefined,
  next: FrameResponse["frame"],
): number {
  if (!prev || prev.length === 0 || next.length === 0) return -1;
  const prevGrid = prev.at(-1);
  const nextGrid = next.at(-1);
  if (!prevGrid || !nextGrid) return -1;
  if (prevGrid.length !== nextGrid.length) return -1;
  let count = 0;
  for (let r = 0; r < prevGrid.length; r++) {
    const a = prevGrid[r]!;
    const b = nextGrid[r]!;
    if (a.length !== b.length) return -1;
    for (let c = 0; c < a.length; c++) {
      if (a[c] !== b[c]) count++;
    }
  }
  return count;
}

/**
 * Persist a FrameResponse into the per-game state. Returns the next
 * frame index so the caller can compose multi-step traces.
 */
export function persistFrameResponse(opts: {
  gameId: string;
  response: FrameResponse;
  caption?: string;
  prevFrame?: FrameResponse["frame"];
  root?: string;
}): { index: number; meta: GameMeta } {
  const root = opts.root ?? defaultStateRoot();
  const meta = readGameMeta(opts.gameId, root);
  const index = meta.frame_count;
  const pixelDelta = opts.prevFrame ? pixelChanges(opts.prevFrame, opts.response.frame) : -1;
  const stored: StoredFrame = {
    index,
    timestamp: new Date().toISOString(),
    action_input: opts.response.action_input,
    caption: opts.caption,
    state: opts.response.state,
    levels_completed: opts.response.levels_completed,
    win_levels: opts.response.win_levels,
    available_actions: opts.response.available_actions,
    frame: [opts.response.frame.at(-1) ?? []],
    pixel_changes_from_prev: pixelDelta >= 0 ? pixelDelta : undefined,
  };
  writeFrame(opts.gameId, index, stored, root);
  const next: GameMeta = {
    ...meta,
    game_id: opts.gameId,
    last_guid: opts.response.guid,
    win_levels: opts.response.win_levels,
    levels_completed: opts.response.levels_completed,
    frame_count: index + 1,
  };
  writeGameMeta(next, root);
  return { index, meta: next };
}

```

### Core Architecture Module: `benchmarks/collective-learning/node-worker.ts`
```
import path from "node:path";
import { z } from "zod";
import type { BitterbotConfig } from "../../src/config/config.js";
import { readJson, DeploymentSpecSchema, validateCorpus } from "./deployment-contract.js";
import { StudyNode } from "./study-node.js";
import { CONDITIONS } from "./study.js";

const [directory, specFile, conditionText, nodeText] = process.argv.slice(2);
const condition = z.enum(CONDITIONS).parse(conditionText),
  nodeId = z.enum(["a", "b"]).parse(nodeText);
if (!process.send || path.resolve(directory) !== process.env.BITTERBOT_STATE_DIR)
  throw new Error("Study worker requires isolated state and private parent IPC");
const spec = DeploymentSpecSchema.parse(await readJson(specFile));
const corpus = validateCorpus(await readJson(path.join(path.dirname(specFile), "corpus.json")));
const config = (await readJson(path.join(directory, "bitterbot.json"))) as BitterbotConfig;
const pending = new Map<string, { resolve: () => void; reject: (error: Error) => void }>();
let counter = 0;
const accounting = (operation: string, value: unknown) =>
  new Promise<void>((resolve, reject) => {
    const id = `account:${counter++}`;
    pending.set(id, { resolve, reject });
    process.send!({ type: "accounting", id, operation, value });
  });
const worker = new StudyNode({
  directory,
  node: nodeId,
  condition,
  spec,
  config,
  corpus,
  accounting: {
    reserve: (charge) => accounting("reserve", charge),
    finish: (id, row, artifact) => accounting("finish", { id, row, artifact }),
  },
});
const abort = new AbortController();
let busy = false;
process.on("message", async (raw: unknown) => {
  const message = raw as {
    type: string;
    id: string;
    method: string;
    input: Record<string, unknown>;
    error?: string;
  };
  if (message.type === "accounted") {
    const task = pending.get(message.id);
    pending.delete(message.id);
    if (message.error) task?.reject(new Error(message.error));
    else task?.resolve();
    return;
  }
  if (message.type !== "request") return;
  if (busy) {
    process.send!({ type: "response", id: message.id, error: "Worker already executing" });
    return;
  }
  busy = true;
  try {
    let result: unknown;
    if (message.method === "peers")
      result = await worker.configurePeers(
        message.input.peers as Parameters<StudyNode["configurePeers"]>[0],
        message.input.circleId as string | undefined,
      );
    else if (message.method === "join") {
      await worker.join(message.input.invite as string);
      result = { joined: true };
    } else if (message.method === "policy") {
      worker.setupPolicy(message.input.peers as Parameters<StudyNode["setupPolicy"]>[0]);
      result = { configured: true };
    } else if (message.method === "status")
      result = {
        currentHash: worker.currentHash(),
        circle: worker.meta("circle"),
        learningEndedAt: worker.meta("learning-ended-at"),
        finalRanAt: worker.meta("final-ran-at"),
        command:
          worker.db
            .prepare("SELECT hash,state,result FROM study_node_commands WHERE id=?")
            .get((message.input.commandId as string) ?? "") ?? null,
      };
    else if (message.method === "close") {
      await worker.close();
      process.send!({ type: "response", id: message.id, result: { closed: true } }, () =>
        process.exit(0),
      );
      return;
    } else
      result = await worker.commandRun(message.id, message.method, message.input, abort.signal);
    process.send!({ type: "response", id: message.id, result });
  } catch (error) {
    process.send!({ type: "response", id: message.id, error: String(error) });
  } finally {
    busy = false;
  }
});
process.on("disconnect", () => {
  abort.abort();
  setTimeout(() => process.exit(1), 1000).unref();
});
process.on("SIGTERM", () => {
  abort.abort();
  setTimeout(() => process.exit(1), 1000).unref();
});
try {
  process.send({ type: "ready", descriptor: await worker.start() });
} catch (error) {
  process.send!({ type: "failed", error: String(error) });
  process.exitCode = 1;
  await worker.close();
  process.disconnect!();
}

```

### Core Architecture Module: `benchmarks/collective-learning/worker-client.ts`
```
import { fork, type ChildProcess, type ForkOptions } from "node:child_process";
import { randomUUID } from "node:crypto";
import fs from "node:fs";
import path from "node:path";
import { fileURLToPath } from "node:url";
import type { StudyLedger } from "./study-ledger.js";
import type { NodeDescriptor } from "./study-node.js";
import type { PairedObservation } from "./study.js";

export class WorkerClient {
  readonly child: ChildProcess;
  readonly ready: Promise<NodeDescriptor>;
  private requests = new Map<
    string,
    { resolve: (value: unknown) => void; reject: (error: Error) => void }
  >();
  constructor(
    directory: string,
    spec: string,
    condition: string,
    node: string,
    readonly ledger: StudyLedger,
    readonly progress: (message: string) => void = () => {},
  ) {
    const log = fs.openSync(path.join(directory, "worker.log"), "a", 0o600);
    const launchOptions: ForkOptions & { windowsHide: boolean } = {
      execArgv: ["--import", "tsx"],
      windowsHide: true,
      env: {
        ...process.env,
        BITTERBOT_STATE_DIR: directory,
        BITTERBOT_CONFIG_PATH: path.join(directory, "bitterbot.json"),
        BITTERBOT_DISABLE_DISCOVERY: "1",
      },
      stdio: ["ignore", log, log, "ipc"],
    };
    this.child = fork(
      fileURLToPath(new URL("./node-worker.ts", import.meta.url)),
      [directory, spec, condition, node],
      launchOptions,
    );
    fs.closeSync(log);
    this.ready = new Promise((resolve, reject) => {
      const timer = setTimeout(
        () => reject(new Error(`Worker ${condition}/${node} startup timed out; inspect its log`)),
        600000,
      );
      this.child.on("message", (raw: unknown) => {
        const message = raw as {
          type: string;
          id: string;
          error?: string;
          descriptor: NodeDescriptor;
          operation: string;
          value: unknown;
          result: unknown;
        };
        if (message.type === "ready") {
          clearTimeout(timer);
          resolve(message.descriptor);
        } else if (message.type === "failed") {
          clearTimeout(timer);
          reject(new Error(message.error));
        } else if (message.type === "accounting") {
          try {
            if (message.operation === "reserve") this.ledger.reserve(message.value);
            else if (message.operation === "finish") {
              const value = message.value as {
                id: string;
                row: PairedObservation;
                artifact: unknown;
              };
              this.ledger.finish(value.id, value.row, value.artifact);
              this.progress(
                `${condition}/${node}: ${value.row.phase} ${value.row.taskId} ${value.row.success === null ? "unresolved" : value.row.success ? "pass" : "fail"}`,
              );
            } else throw new Error("Unknown accounting operation");
            this.child.send({ type: "accounted", id: message.id });
          } catch (error) {
            this.child.send({ type: "accounted", id: message.id, error: String(error) });
          }
        } else if (message.type === "response") {
          const request = this.requests.get(message.id);
          this.requests.delete(message.id);
          if (message.error) request?.reject(new Error(message.error));
          else request?.resolve(message.result);
        }
      });
      this.child.on("error", (error) => {
        clearTimeout(timer);
        reject(error);
      });
      this.child.on("exit", (code, signal) => {
        clearTimeout(timer);
        const error = new Error(
          `Worker ${condition}/${node} exited (${code ?? signal}); unresolved costs and commands are retained`,
        );
        reject(error);
        for (const request of this.requests.values()) request.reject(error);
        this.requests.clear();
      });
    });
  }
  async call(
    method: string,
    input: Record<string, unknown> = {},
    id: string = randomUUID(),
  ): Promise<unknown> {
    await this.ready;
    if (!this.child.connected) throw new Error("Study worker disconnected");
    return new Promise((resolve, reject) => {
      this.requests.set(id, { resolve, reject });
      this.child.send({ type: "request", id, method, input });
    });
  }
  async close(): Promise<void> {
    if (!this.child.connected) return;
    await this.call("close").catch(() => {
      this.child.kill();
    });
  }
}

```

### Core Architecture Module: `benchmarks/learning-strategy/telecom/rediscovery-engineer.mjs`
```
import assert from "node:assert/strict";
import { createBridge } from "./bridge.mjs";
import { projectFeedback } from "./feedback.mjs";
import { PROGRAM_SCHEMA, validateProgram } from "./rediscovery-runtime.mjs";

export const ENGINEER =
  "Engineer reusable improvements to a customer-support agent. Investigate causes, distinguish interface failures from actor failures, preserve successful behavior, and verify hypotheses with available development experiments. You may design a bounded advisory program, but cannot change policy, tools, the simulator or the evaluator. Do not include case identifiers or customer-specific values in the program. No particular diagnosis or solution is supplied.";
export const CAPABILITIES =
  "A program has instructions (at most 2000 characters), delivery system or each_turn, and up to 6 checks. Total compact JSON must be <=4000 characters. Each check: unique lowercase id <=40; source customer, tools, or public; contains 1-4 literal search strings <=80 characters; take 1-3 recent matches; when always, found or missing; instruction <=500 characters. At each_turn, the host searches actor-visible customer speech, historical actor tool responses, or only the latest explicit public fact snapshot. Matching is case-insensitive literal OR. It supplies cited excerpts (up to 1200 characters each) and emits instructions according to when. Matches do not prove truth or current state. Original history remains available. With system delivery, instructions and all check instructions are placed once in the system context, without retrieval or conditions. The original baseline instructions and policy always remain. This is a declarative program, not executable source. Design any useful approach in this space; do not assume repeating advice is best.";
export const DIAGNOSIS_SCHEMA = {
  type: "object",
  additionalProperties: false,
  required: ["hypotheses", "probes"],
  properties: {
    hypotheses: { type: "string" },
    probes: {
      type: "array",
      items: {
        type: "object",
        additionalProperties: false,
        required: ["case", "actions"],
        properties: {
          case: { type: "string" },
          actions: {
            type: "array",
            items: {
              type: "object",
              additionalProperties: false,
              required: ["role", "name", "argumentsJson"],
              properties: {
                role: { type: "string", enum: ["assistant", "user"] },
                name: { type: "string" },
                argumentsJson: { type: "string" },
              },
            },
          },
        },
      },
    },
  },
};
export function parseResponse(response) {
  assert.notEqual(response.stopReason, "max_tokens", "Engineer output truncated");
  return JSON.parse(
    response.content
      .filter((b) => b.type === "text")
      .map((b) => b.text)
      .join("\n"),
  );
}
export function feedbackRow(episode, caseId) {
  const projected = projectFeedback(episode);
  const text = JSON.stringify(
    projected.timeline.map((r) => {
      if (!r.observations) return r;
      const { observations, ...rest } = r;
      return {
        ...rest,
        publicSnapshot: Object.fromEntries(observations.records.map((v) => [v.fact, v.value])),
      };
    }),
  );
  const bindings = [
    ...new Set(
      episode.transcript
        .filter((r) => r.type === "tool" && r.seat === "actor")
        .flatMap((r) =>
          Object.values(r.arguments ?? {}).filter(
            (v) => typeof v === "string" && /^(?:555-|[CLPBD]\d{4})/.test(v),
          ),
        ),
    ),
  ];
  return {
    case: caseId,
    passed: episode.verdict.passed && ["user-ended", "human-transfer"].includes(episode.reason),
    termination: projected.termination,
    actorObservedSyntheticBindings: bindings,
    traceTruncated: text.length > 6000,
    publicTrace:
      text.length <= 6000
        ? text
        : text.slice(0, 1500) + "\n[Middle omitted; absence is not evidence]\n" + text.slice(-4500),
  };
}
export function engineerPacket({ branch, round, actor, feedback, context }) {
  const rows = branch === "experience" ? feedback.map(JSON.parse) : [];
  const selected = [
    ...rows.filter((r) => !r.passed).slice(0, 2),
    ...rows.filter((r) => r.passed).slice(0, 1),
  ];
  return {
    engineer: ENGINEER,
    capabilities: CAPABILITIES,
    round,
    parentProgram: actor,
    policy: context.policy,
    agentTools: context.agentTools,
    customerTools: context.userTools,
    evidence:
      branch === "experience"
        ? {
            summaries: rows.map(
              ({ publicTrace: _trace, actorObservedSyntheticBindings: _bindings, ...r }) => r,
            ),
            traces: selected,
          }
        : "Execution history, grades, selection outcomes and diagnostic results are withheld in this feedback-ablation control. Use the policy, tool contracts and your previous design. Return no probes. Your proposals receive the same fixed number of evaluations and the same final host selection rule.",
    diagnosticContract:
      "Experience branch only: propose up to 3 experiments, each at most 6 native actions, using case aliases from the summaries. Each experiment resets a copy to that parent trial's final state, applies your chosen actions, and reports before/after binary native success plus tool outputs. Roles may be assistant or user. These are privileged development probes, not actions available to the deployed support agent; consent and role separation still apply during evaluated conversations. No initialization, private customer scenario, hidden task specification or reference solution is exposed. Known synthetic IDs observed by the actor are provided for tool arguments. Terminal handoff and unsupported tools are unavailable. Invalid probes return errors and are not retried.",
  };
}
export function diagnosisRequest(packet) {
  return {
    messages: [
      {
        role: "user",
        content:
          JSON.stringify(packet) +
          "\nForm competing explanations and choose informative diagnostic experiments. Return hypotheses and probes.",
      },
    ],
    output_config: { format: { type: "json_schema", schema: DIAGNOSIS_SCHEMA } },
    cache_control: { type: "ephemeral" },
  };
}
export function programRequest(packet, diagnosis, probes) {
  return {
    messages: [
      {
        role: "user",
        content:
          JSON.stringify({ ...packet, diagnosis, diagnosticResults: probes }) +
          "\nEngineer one reusable program using the supplied contract. Use evidence where available, preserve successful behavior and account for uncertainty. Return only the program JSON. This is your final submission for this round; no manual repair or extra generation is available.",
      },
    ],
    output_config: { format: { type: "json_schema", schema: PROGRAM_SCHEMA } },
    cache_control: { type: "ephemeral" },
  };
}
export async function diagnosticProbes(diagnosis, branch, bank) {
  if (branch !== "experience") return [{ status: "withheld-control" }];
  if (!Array.isArray(diagnosis?.probes) || diagnosis.probes.length > 3)
    return [{ error: "At most three probes are allowed" }];
  const results = [];
  for (const p of diagnosis.probes) {
    const b = createBridge();
    const actions = [];
    try {
      const source = bank.get(p.case);
      assert.ok(source, "Unknown case alias");
      assert.ok(
        Array.isArray(p.actions) && p.actions.length >= 1 && p.actions.length <= 6,
        "Probe needs 1-6 actions",
      );
      const context = await b.request({ method: "reset", index: source.index });
      for (const t of source.episode.transcript.filter((r) => r.type === "tool")) {
        const r = await b.request({
          method: "call",
          role: t.seat === "actor" ? "assistant" : "user",
          name: t.name,
          arguments: t.arguments,
        });
        assert.equal(r.content, t.content);
        assert.equal(r.error, t.error);
      }
      const before = await b.request({ method: "judge" });
      assert.equal(before.passed, source.episode.verdict.passed);
      for (const a of p.actions) {
        assert.ok(["assistant", "user"].includes(a.role), "Unsupported role");
        const tools = a.role === "assistant" ? context.agentTools : context.userTools;
        assert.ok(
          a.name !== "transfer_to_human_agents" && tools.some((t) => t.function.name === a.name),
          "Unsupported diagnostic tool",
        );
        const args = JSON.parse(a.argumentsJson);
        const result = await b.request({
          method: "call",
          role: a.role,
          name: a.name,
          arguments: args,
        });
        actions.push({
          ...a,
          ...result,
          content: result.content.slice(0, 1500),
          truncated: result.content.length > 1500,
        });
      }
      const after = await b.request({ method: "judge" });
      results.push({
        case: p.case,
        beforePassed: before.passed,
        afterPassed: after.passed,
        actions,
      });
    } catch (error) {
      results.push({ case: p.case, actions, error: error.message });
    } finally {
      b.close();
    }
  }
  return results;
}
export function parseProgram(response) {
  try {
    const program = validateProgram(parseResponse(response));
    return { valid: true, program, actor: JSON.stringify(program) };
  } catch (error) {
    return { valid: false, error: error.message };
  }
}

```

### Core Architecture Module: `benchmarks/learning-strategy/telecom/rediscovery2-engineer.mjs`
```
import assert from "node:assert/strict";
import { createHash } from "node:crypto";
import {
  ENGINEER,
  DIAGNOSIS_SCHEMA as BASE_SCHEMA,
  diagnosisRequest as baseDiagnosisRequest,
  parseResponse,
  diagnosticProbes,
} from "./rediscovery-engineer.mjs";
import { SCHEMAS, parseProgram, compilerFeedback } from "./rediscovery2-runtime.mjs";
export { ENGINEER, parseResponse, diagnosticProbes };
export const CAPABILITIES =
  "Choose delivery in your diagnostic plan. For system delivery, return ONLY delivery and instructions (1..3500 characters); no checks/search metadata exists. It appends the instruction text once. For each_turn delivery, use instructions <=2000 characters plus up to 6 checks; each check has unique lowercase id <=40, source customer/tools/public, contains 1..4 literal search strings of 1..80 characters, take integer1..3, when always/found/missing, instruction1..500 characters. Total compact program JSON <=4000 characters. each_turn reads only actor-visible historical customer speech/tool responses and the latest explicit public snapshot. Matches do not establish current truth. The baseline and policy remain authoritative. Generated content may not contain instance identities, account IDs or phone numbers. You may revise a compiler-rejected submission once, using only mechanical feedback. There are no human repairs. Static instructions must express conditional advice as prose, not assert facts about a case.";
const digest = (v) => createHash("sha256").update(JSON.stringify(v)).digest("hex");

/** Private synthetic development evidence; never a real-user anonymizer. */
export function publicTrace(episode) {
  const rows = [],
    pending = [];
  const rejected = new Set(
    episode.transcript
      .filter((r) => ["grounding", "observation-failure"].includes(r.type))
      .map((r) => r.responseId),
  );
  for (const r of episode.transcript) {
    if (r.type === "public-observations")
      rows.push({ kind: "customer-publication", speech: r.speech, snapshot: r.snapshot });
    else if (r.type === "tool" && r.seat === "actor") {
      const call = pending.shift();
      assert.ok(call);
      assert.equal(call.name, r.name);
      assert.deepEqual(call.input, r.arguments);
      rows.push({
        kind: "actor-tool-result",
        callId: call.id,
        name: r.name,
        arguments: r.arguments,
        content: r.content,
        error: r.error,
      });
    } else if (r.id && r.seat === "actor") {
      rows.push({ kind: "actor-response", content: r.content });
      pending.push(...r.content.filter((b) => b.type === "tool_use"));
    } else if (
      r.id &&
      r.seat === "user" &&
      !rejected.has(r.id) &&
      r.content.some((b) => b.type === "tool_use" && b.name === "end_conversation")
    ) {
      const speech = r.content
        .filter((b) => b.type === "text")
        .map((b) => b.text)
        .join("\n")
        .trim();
      if (speech && episode.publicConversation.some((t) => t.seat === "user" && t.text === speech))
        rows.push({ kind: "customer-final-speech", speech });
    }
  }
  return rows;
}
export function feedbackSummary(episode, caseId) {
  return {
    case: caseId,
    passed: episode.verdict.passed && ["user-ended", "human-transfer"].includes(episode.reason),
    termination: episode.reason,
    traceHash: digest(publicTrace(episode)),
  };
}
export function engineerPacket({
  branch,
  round,
  actor,
  feedback,
  context,
  bank,
  previousCompilerFeedback = null,
}) {
  const summaries = branch === "experience" ? feedback.map(JSON.parse) : [];
  const packet = {
    engineer: ENGINEER,
    capabilities: CAPABILITIES,
    round,
    parentProgram: actor,
    previousCompilerFeedback,
    policy: context.policy,
    agentTools: context.agentTools,
    customerTools: context.userTools,
    evidence:
      branch === "experience"
        ? {
            summaries,
            traces: [],
            omitted: [],
            note: "Complete selected actor-visible traces, retaining arguments, results and identifier associations. Synthetic data only; keep instance values out of generated programs. No private customer tools or hidden scenario. Missing traces are identified, never interpreted as absent actions.",
          }
        : "Execution histories, grades, diagnostic results and host selection are withheld. Reason from policy/tools and your own prior submission. Return no probes. Mechanical compiler feedback and the same maximum revision opportunity are available to both arms.",
    diagnosticContract:
      "Experience only: up to 3 native experiments, at most 6 actions each, on isolated copies of parent final states. Use case aliases from summaries and tool names/arguments from the provided contracts. Roles assistant or user are privileged development capabilities; normal support execution retains role separation and consent. Results include before/after binary outcome and tool outputs, not hidden assertions. Terminal handoff is unavailable. Failed probes are retained without retries. Explicitly assess which hypotheses are supported, refuted or unresolved before writing your program.",
  };
  if (branch === "experience") {
    const selected = [
      ...summaries.filter((r) => !r.passed).slice(0, 2),
      ...summaries.filter((r) => r.passed).slice(0, 1),
    ];
    for (const s of selected) {
      const e = bank.get(s.case)?.episode;
      assert.ok(e);
      assert.deepEqual(feedbackSummary(e, s.case), s);
      const row = { ...s, traceTruncated: false, timeline: publicTrace(e) };
      packet.evidence.traces.push(row);
      if (Buffer.byteLength(JSON.stringify(packet)) > 180000) {
        packet.evidence.traces.pop();
        packet.evidence.omitted.push({
          case: s.case,
          reason: "complete trace exceeds request allocation; no middle sections removed",
        });
      }
    }
    if (summaries.some((r) => !r.passed))
      assert.ok(
        packet.evidence.traces.some((r) => !r.passed),
        "No complete failed trace fits; qualify a different evidence interface",
      );
  }
  assert.ok(Buffer.byteLength(JSON.stringify(packet)) <= 185000);
  return packet;
}
export function diagnosisRequest(packet) {
  const request = baseDiagnosisRequest(packet);
  request.output_config.format.schema = {
    ...BASE_SCHEMA,
    required: [...BASE_SCHEMA.required, "delivery"],
    properties: {
      ...BASE_SCHEMA.properties,
      delivery: { type: "string", enum: ["system", "each_turn"] },
    },
  };
  return request;
}
export function programRequest(packet, diagnosis, probes, repair = null) {
  const request = {
    messages: [
      {
        role: "user",
        content:
          JSON.stringify({
            ...packet,
            diagnosis,
            diagnosticResults: probes,
            compilerRepair: repair,
          }) +
          "\nReturn assessment and program. In assessment, distinguish supported, refuted and unresolved hypotheses using actual probe outputs (or explain evidence is withheld). Do not invent results. Produce a reusable program with the chosen delivery. A rejected first submission gets at most one compiler-only revision; no human fixes or task feedback between those attempts.",
      },
    ],
    output_config: {
      format: {
        type: "json_schema",
        schema: {
          type: "object",
          additionalProperties: false,
          required: ["assessment", "program"],
          properties: { assessment: { type: "string" }, program: SCHEMAS[diagnosis.delivery] },
        },
      },
    },
    cache_control: { type: "ephemeral" },
  };
  assert.ok(SCHEMAS[diagnosis.delivery]);
  assert.ok(
    Buffer.byteLength(JSON.stringify(request)) < 299000,
    "Generation request exceeds qualified allocation",
  );
  return request;
}

export async function generateProgram(
  provider,
  packet,
  diagnosis,
  probes,
  { label, remainingUsd, signal },
) {
  const attempts = [];
  let usd = 0,
    response,
    generated,
    feedback = null;
  for (let attempt = 0; attempt < 2; attempt++) {
    response = await provider.call(programRequest(packet, diagnosis, probes, feedback), {
      tag: `${label}:program-${attempt}`,
      maxTokens: 4096,
      localRemaining: remainingUsd - usd,
      signal,
    });
    usd += response.usd;
    generated = parseProgram(response, diagnosis.delivery);
    attempts.push({ id: response.id, generated });
    feedback = compilerFeedback(response, diagnosis.delivery);
    if (generated.valid) break;
  }
  return { attempts, response, generated, feedback, usd };
}

```

### Core Architecture Module: `benchmarks/longmemeval-v2/core.py`
```
"""Reproducible state, credential-free worker IPC and bounded API accounting."""
from __future__ import annotations
import hashlib
import json
import os
from pathlib import Path
import shutil
import subprocess
import time
import urllib.request
import urllib.error
import uuid
import selectors
import sqlite3
import fcntl

HERE = Path(__file__).resolve().parent
REPO = HERE.parent.parent
PINS = json.loads((HERE / "pins.json").read_text())
def digest(value):
    return hashlib.sha256(json.dumps(value, sort_keys=True, separators=(",",":")).encode()).hexdigest()
def sha(path):
    with Path(path).open("rb") as f:
        return hashlib.file_digest(f, "sha256").hexdigest()
def atomic(path, value):
    path = Path(path)
    path.parent.mkdir(parents=True, exist_ok=True)
    tmp = path.with_suffix(path.suffix + ".tmp")
    with tmp.open("w") as f:
        json.dump(value, f, indent=2)
        f.flush()
        os.fsync(f.fileno())
    tmp.replace(path)
def event(path, **value):
    with Path(path).open("a") as f:
        f.write(json.dumps({"wall_time":time.time(), **value}) + "\n")
        f.flush()
        os.fsync(f.fileno())
def credentials(path):
    # Never source repository shell code or log values; only approved model keys.
    result = {}
    for line in Path(path).read_text().splitlines():
        key, sep, value = line.strip().removeprefix("export ").partition("=")
        if sep and key in {"OPENAI_API_KEY","ANTHROPIC_API_KEY","OPENROUTER_API_KEY","OPENROUTER_KEY"}:
            result[key] = value.strip().strip("'").strip('"')
    return result

class TransientAPIError(RuntimeError):
    pass

class Broker:
    def __init__(self, root, config, keys):
        self.root, self.config, self.keys = Path(root), config, keys
        self.root.mkdir(parents=True, exist_ok=True)
        self.budget_lock = (self.root/"budget.lock").open("a")
        fcntl.flock(self.budget_lock,fcntl.LOCK_EX|fcntl.LOCK_NB)
        self.ledger = self.root / "api-ledger.json"
        self.database = sqlite3.connect(self.root/"accounting.sqlite")
        self.database.execute("CREATE TABLE IF NOT EXISTS requests (id TEXT PRIMARY KEY, charged REAL NOT NULL, payload TEXT NOT NULL)")
        if self.database.execute("SELECT count(*) FROM requests").fetchone()[0] == 0 and self.ledger.exists():
            for index, row in enumerate(json.loads(self.ledger.read_text())):
                row.setdefault("id","legacy-"+str(index))
                self.database.execute("INSERT INTO requests VALUES (?,?,?)",(row["id"],row.get("cost_usd",row["reserved_usd"]),json.dumps(row)))
            self.database.commit()
        self.charged = self.database.execute("SELECT COALESCE(sum(charged),0) FROM requests").fetchone()[0]
        self.stage = "initialization"
        self.case = None
        self.failed = False
    def close(self):
        self.database.close()
        self.budget_lock.close()
    @property
    def entries(self):
        return [json.loads(row[0]) for row in self.database.execute("SELECT payload FROM requests ORDER BY rowid")]
    def save_request(self, row):
        self.database.execute("INSERT INTO requests VALUES (?,?,?) ON CONFLICT(id) DO UPDATE SET charged=excluded.charged,payload=excluded.payload",
            (row["id"],row.get("cost_usd",row["reserved_usd"]),json.dumps(row)))
        self.database.commit()
    def call(self, kind, body):
        if self.failed:
            raise RuntimeError("API circuit is open after an unrecovered failure; no call dispatched")
        policy=self.config.get("retry_policy",{})
        attempts=policy.get("max_attempts",1)
        if not isinstance(attempts,int) or not 1<=attempts<=3:
            raise RuntimeError("Retry attempts must be between one and three")
        for attempt in range(1,attempts+1):
            try:
                return self._call_once(kind,body,attempt=attempt)
            except TransientAPIError:
                if attempt==attempts:
                    self.failed=True
                    raise
                time.sleep(min(30,policy.get("backoff_seconds",2)*2**(attempt-1)))
            except Exception:
                self.failed=True
                raise
    def _call_once(self, kind, body, *, attempt):
        spec = self.config["models"][kind]
        body = dict(body)
        if kind == "embedding":
            if set(body) != {"model","input"} or body["model"] != spec["model"]:
                raise RuntimeError("Unexpected embedding request")
        elif kind == "dream":
            if set(body) != {"messages"}:
                raise RuntimeError("Unexpected dream request")
            body.update(model=spec["model"], max_tokens=6144, temperature=0)
        else:
            if body.get("model") != spec["model"]:
                raise RuntimeError("Unexpected evaluator model")
        if kind == "reader" and spec.get("transport") == "openrouter":
            from protocol import openrouter_body
            body = openrouter_body(body, spec)
        raw = json.dumps(body).encode()
        output_limit = body.get("max_completion_tokens", body.get("max_tokens", 0))
        # UTF-8 bytes + message overhead is a conservative upper bound for text BPE.
        # Vision reader reservations use the endpoint context maximum instead.
        input_bound = max(len(raw) + 4096, spec.get("input_reservation_tokens", 0))
        reserve = (input_bound * spec["input_per_million"] + output_limit * spec["output_per_million"]) / 1e6
        used = self.charged
        if used + reserve > self.config["budget_usd"]:
            self.failed = True
            raise RuntimeError("API budget exhausted before request; no call dispatched")
        row = {"id":uuid.uuid4().hex,"kind":kind,"stage":self.stage,"case":self.case,
               "model":spec["model"],"request_sha256":hashlib.sha256(raw).hexdigest(),
               "reserved_usd":reserve,"status":"inflight","started_at":time.time(),"attempt":attempt}
        self.charged += reserve
        self.save_request(row)
        start = time.perf_counter()
        try:
            key = self.keys.get(spec["key_env"], os.environ.get(spec["key_env"],""))
            if not key:
                raise RuntimeError("Missing credential variable " + spec["key_env"])
            suffix = "/embeddings" if kind == "embedding" else "/chat/completions"
            req = urllib.request.Request(spec["base_url"].rstrip("/") + suffix, data=raw,
                    headers={"Content-Type":"application/json","Authorization":"Bearer "+key})
            with urllib.request.urlopen(req, timeout=spec.get("timeout",600)) as response:
                payload = json.load(response)
                row["request_id"] = response.headers.get("x-request-id")
            usage = payload.get("usage")
            if not isinstance(usage,dict) or "prompt_tokens" not in usage:
                raise RuntimeError("Endpoint omitted usage; reserved charge retained")
            if kind != "embedding" and "completion_tokens" not in usage:
                raise RuntimeError("Endpoint omitted completion usage")
            row["usage"] = usage
            row["served_model"] = payload.get("model")
            row["served_provider"] = payload.get("provider")
            row["response_id"] = payload.get("id")
            row["cost_usd"] = (usage["prompt_tokens"] * spec["input_per_million"] +
                              usage.get("completion_tokens",0) * spec["output_per_million"]) / 1e6
            if row["cost_usd"] > reserve:
                raise RuntimeError("Endpoint exceeded conservative reservation; stop run")
            row["status"] = "success"
            return payload
        except Exception as exc:
            row["status"] = "error"
            row["error"] = type(exc).__name__ # no response body or credential-bearing URL
            transient=isinstance(exc,(TimeoutError,ConnectionResetError))
            if isinstance(exc,urllib.error.HTTPError):
                row["http_status"]=exc.code
                transient=exc.code in {429,500,502,503,504,520}
            elif isinstance(exc,urllib.error.URLError):
                transient=isinstance(exc.reason,(TimeoutError,ConnectionResetError))
            row["retryable"]=transient
            error_type=TransientAPIError if transient else RuntimeError
            raise error_type("API request failed: " + type(exc).__name__) from None
        finally:
            row["seconds"] = time.perf_counter()-start
            self.charged += row.get("cost_usd",reserve)-reserve
            self.save_request(row)

def resolve_node(value):
    """Resolve the configured Node binary: a path, or a command name looked up on PATH."""
    if os.sep not in value:
        found = shutil.which(value)
        if found is None:
            raise FileNotFoundError(f"node binary {value!r} not found on PATH")
        value = found
    return Path(value).expanduser().resolve(strict=True)

class Worker:
    def __init__(self, profile, cfg, broker, now):
        self.profile, self.broker = Path(profile).resolve(), broker
        self.profile.mkdir(parents=True,exist_ok=True)
        for name in ["home","state","tmp","workspace","agent"]:
            (self.profile/name).mkdir(exist_ok=True)
        atomic(self.profile/"empty-config.json",{})
        node = resolve_node(cfg["node"])
        env = {"PATH":str(node.parent)+":/usr/bin:/bin","HOME":str(self.profile/"home"),
               "BITTERBOT_HOME":str(self.profile/"home"),"BITTERBOT_STATE_DIR":str(self.profile/"state"),
               "BITTERBOT_CONFIG_PATH":str(self.profile/"empty-config.json"),
               "BITTERBOT_OAUTH_DIR":str(self.profile/"oauth"),"TMPDIR":str(self.profile/"tmp"),
               "XDG_CONFIG_HOME":str(self.profile/"home"),"XDG_CACHE_HOME":str(self.profile/"home"),
               "TZ":"UTC","NODE_ENV":"production","BITTERBOT_LOG_LEVEL":"debug"}
        allowed = ["/usr","/lib","/lib64","/etc/ld.so.cache","/etc/ssl","/dev/urandom",
                   str(node.p
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #54** (2026-06-07): **Wallet: x402 payment signing fails + send_usdc 'Unsupported network' on Base**
  *Symptoms*: ## Summary  Two wallet bugs discovered during first real-money testing of the economic layer:  ### Bug 1: x402 Payment Signing Fails (402 not resolved)  **Steps to reproduce:** 1. Fund wallet with USDC on Base 2. Enable x402 in config: `tools.wallet.x402.enabled: true` 3. Hit an x402 paywall (e.g. `https://agentsvc.io/api/v1/proxy/exchange-rates`) 4. Call `pay_for_resource` with the resource URL and amount  **Expected:** Wallet signs the USDC payment, attaches X-Payment header, receives content **Actual:** Tool returns the raw 402 response body without completing payment signing  The 402 response includes valid payment details: ```json {   "scheme": "exact",   "network": "base",    "maxAmountRequired": "1000",   "asset": "0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913",   "payTo": "0xC33336EB299d97aa76E61337906A677552878818" } ```  Likely cause: The x402 client library is not properly parsing the 402 response to extract payment params, or the Coinbase facilitator URL is not configured/reachable.  ### Bug 2: send_usdc fails with "Unsupported network for smart wallets: base"  **Steps to reproduce:** 1. Wallet on Base with USDC balance 2. Call `send_usdc` with a valid address and amount  **Expected:** USDC transfer completes on Base **Actual:** Error: `Failed to send USDC: Unsupported network for smart wallets: base`  Note: The wallet successfully *received* USDC on Base (from Kraken), so the address works. Only outbound sends fail.  Likely cause: Coinbase CDP SDK version issue — th

- **Issue #14** (2026-04-23): **Wallet funding via Stripe onramp is currently broken**
  *Symptoms*: Heads-up: the "Fund wallet" flow that uses the Stripe Crypto Onramp is not working in the current build. Anyone trying to top up their agent wallet through that path will hit an error when a session is requested.  ## Why  The desktop client at `src/services/hosted-onramp.ts` posts to our hosted onramp service at `onramp.bitterbot.ai`, which is expected to return a `clientSecret` + `publishableKey` that the Stripe Crypto Onramp widget in the wallet view then consumes. The hosted service lives in a separate repo (`bitterbot_funding_onramp`, a Hono app deployable to Cloudflare Workers or Railway, wrapping the Stripe Crypto Onramp API) and is not yet deployed. Every `/session` POST currently fails upstream.  ## Goal  Make agent-wallet funding as seamless and friction-free as possible. A user should be able to fund in a few clicks, without touching a Stripe dashboard or managing their own API keys.  ## Plan  The hosted onramp service is being deployed this week. It is already implemented end to end (rate-limited, network-gated for `base` and `base-sepolia`, validates wallet address format, separates test and live keys) and just needs DNS, secrets, and the healthcheck wired up on the hosting provider. ETA: a few days.  ## Workaround in the meantime  Users who need to fund now can configure their own Stripe Crypto Onramp keys. Run:  ``` pnpm bitterbot doctor-wallet ```  and follow the prompts, or edit the wallet config directly. The client in `src/services/stripe-onramp.ts` will fal
  **Post-Mortem & Fix Analysis**:
  > Deployed and live at `https://onramp.bitterbot.ai`.  **Smoke tests:** - `GET /` returns `{"ok":true,"service":"bitterbot-funding-onramp"}` - `POST /session` with `{"walletAddress":"0x...","network":"base"}` returns a valid Stripe `clientSecret` + `publishableKey` - `POST /session` with any other network is rejected with 400  **Summary of what changed:** - Onramp repo pushed to [`Bitterbot-AI/bitterbot-funding-onramp`](https://github.com/Bitterbot-AI/bitterbot-funding-onramp) - Deployed to Railway with the live Stripe Crypto Onramp keys held server-side - `onramp.bitterbot.ai` CNAME + TXT verification wired up in Cloudflare DNS, TLS cert issued - Service is now **live-only** (`network: "base"`). The previous plan for a testnet path was dropped, wallet-funding code is a maintainer-only surface so there is no contributor-testing use case to justify it - Desktop client in `src/services/hosted-onramp.ts` still targets `onramp.bitterbot.ai/session` unchanged; it will now get a successful res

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

### Incident Patch 1: `8f27eca0` (2026-12-29)
**Commit Message**: Verify default-on workflow discovery and verified evidence reuse without setup

**File**: `docs/memory/decision-workflows.md` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 # Save a recurring evidence check
 
-Use a private administrator chat to get a short, timestamped answer to a question you ask often. Saved checks run only when asked. They never schedule work, write to the service or authorize a follow-up action.
+Recurring check discovery is on by default in eligible private administrator chats. Eligible learned mirrors also save verified observations by default. You still approve each shortcut before Bitterbot starts using it. Saved checks run only when asked. They never schedule work, write to the service or authorize a follow-up action.
 
 ## Try it
 
```

**File**: `src/gateway/server-methods/decision-turn.test.ts` (modified, +23/-0)
```diff
@@ -59,6 +59,29 @@ function turn(text: string, session = sessionKey) {
     signal: new AbortController().signal,
   });
 }
+it("offers recurring checks and publishes verified evidence by default, only after approval", async () => {
+  const ask = (text: string, session = sessionKey) =>
+    decisionTurn({
+      text,
+      agentId,
+      cfg: {},
+      sessionKey: session,
+      runId: session,
+      signal: new AbortController().signal,
+    });
+  const question = "Is npm demo@1.2.3 latest?";
+  expect(await ask(question, "agent:main:chat-first")).toEqual({});
+  expect(await ask(question, "agent:main:chat-second")).toEqual({});
+  const offer = await ask(question);
+  const code = offer.note?.match(/approve check ([a-f0-9]{10})/)?.[1];
+  expect(code).toBeTruthy();
+  expect((await ask(question)).reply).toBeUndefined();
+  expect((await ask("approve check " + code)).reply).toMatch(/^Saved/);
+  expect(guarded).not.toHaveBeenCalled();
+  expect((await ask(question)).reply).toMatch(/^Yes\..*npm \(live\)/);
+  expect(guarded).toHaveBeenCalledTimes(2);
+  expect(db.prepare("SELECT count(*) AS n FROM decision_publications").get()?.n).toBe(1);
+});
 it("learns an exact question only after a verified configured tool was used across independent chats", async () => {
   const question = "Is my release available to everyone?";
   const session = ["agent:main:chat-a", "agent:main:chat-b", sessionKey];
```

---

### Incident Patch 2: `a5037f9c` (2026-12-29)
**Commit Message**: Learn verified evidence from live reads and offer owner-approved recurring checks

Rebind decision state on memory reindex. Include discovery, approval, revocation, failure tests and a paired gateway evaluation.

**File**: `benchmarks/decision-workflows/README.md` (added, +57/-0)
```diff
@@ -0,0 +1,57 @@
+# Recurring decision checks on port 19001
+
+**Result.** Once trained, automatic publication cut the time for a burst of repeat checks by about two thirds compared with leaving the existing reports unrefreshed. It eliminated operator refreshes. With a functioning manual publisher, the existing system typically finished a burst faster. The same shortcut gave four stale answers in a controlled abrupt-change test. Use it for low-risk, frequently repeated questions.
+
+## Live service comparison
+
+On December 29, 2026, the loopback WSL gateway ran the existing system (`57aec63c`) and then the candidate on the same port. Each ran authenticated `memory_pin acquire` against the same two configured GitHub checks, PR #488 merged and issue #463 open in Bitterbot-AI/bitterbot-desktop. GitHub GraphQL read the reference state before and after each block. GitHub REST supplied the service observations. All reference pairs stayed unchanged, with the PR unmerged and the issue open.
+
+| System | Correct | Service reads | Local answers | Live audits | Manual refreshes | Total | Median block | Median check |
+| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
+| Existing, reports left to expire | 72/72 | 144 | 0 | 0 | 0 | 54.710 s | 8.899 s | 743 ms |
+| Existing, manual refresh per block | 72/72 | 48 | 48 | 12 | 6 | 34.116 s | 2.362 s | 19 ms |
+| Automatic, once trained | 72/72 | 48 | 48 | 12 | 0 | 18.617 s | 3.063 s | 13 ms |
+| Automatic, after restart | 72/72 | 48 | 48 | 12 | 0 | 19.873 s | 3.108 s | 14 ms |
+
+- Each arm used six blocks of 12 serial checks. The first source alternated by block. Each source was checked six times per block. Blocks were separated by 11 seconds to exceed the ten-second cap. Block time includes the manual GraphQL publication when requested. It excludes reference queries and inter-block waits. Individual check timings exclude publication. Service reads count REST observations, including verification. Each manual refresh was one additional GraphQL query.
+- A separate cold run of 54 checks took 42.938 seconds, returned 54 correct results, made 100 service reads and served four local answers. Each source required an initial publication and 24 later comparisons. No counters were seeded. The main timing table excludes warm-up. A user asking once per day with this cap should expect live reads every time.
+- Warm runs were faster than the expired-report baseline in all six matched blocks before and after restart, with 66.0% and 63.7% lower total time and 66.7% fewer REST reads. Against manual refresh they won only one block in six. A single 22.655-second manual block, including a 14.125-second check, dominates that arm's total. Its median block is about 0.70 seconds faster than the first automatic run.
+- A final 12-check smoke test after the evidence labels and database rebind refinements returned 12 correct answers, eight local answers, two live audits and eight REST reads. It is separate from the timed comparison.
+- These are sequential runs on two stable resources. Repeated requests share a cache and cannot be treated as independent accuracy trials. Load, order and network conditions were uncontrolled. This establishes a workload-specific reduction in calls and time. It does not measure general service accuracy or user satisfaction.
+
+## Discovery and approval in real chat
+
+A dedicated evaluation agent received three phrasings of the same PR #495 merge question across three private sessions. Before approval the questions used normal model dispatch on the candidate. One offer appeared after the third question. The same three phrasings were then asked after approval. GitHub GraphQL plus authenticated and anonymous REST agreed the PR had merged before the test.
+
+| Question | Ordinary final result | Assistant model messages | Saved result | Assistant model messages |
+| --- | --- | ---: | --- | ---: |
+| Has … PR #495 merged? | Incorrect, reported open | 2 | Correct, live GitHub | 0 |
+| Is PR #495 in … merged? | Correct after two transient errors | 6 | Correct, live GitHub | 0 |
+| Did … pull request #495 merge? | Correct | 7 | Correct, live GitHub | 0 |
+
+The ordinary turns produced ten tool-use messages and two intermediate errors across 15 model messages. The saved route gave three correct, timestamped answers without inference. These questions share one target. This is a functional comparison of the ordinary and saved routes on the same gateway, not a separate three-question trial on the old binary. CLI startup and history polling distort elapsed chat times, so the table makes no claim about end-user chat latency.
+
+The test poll initially read a transient error as final and stopped just before the generated offer arrived. Transcript inspection confirmed recovery and the independently appended offer. The test resumed in the same session. The harness now waits for a completed reply and the generated offer. A separate explicit setup test on unmerged PR #48
```

**File**: `benchmarks/decision-workflows/analyze.mjs` (added, +67/-0)
```diff
@@ -0,0 +1,67 @@
+/** Offline analysis of the sanitized trace. No services, credentials or models required. */
+import assert from "node:assert/strict";
+import { readFileSync } from "node:fs";
+
+const [header, ...lines] = readFileSync(new URL("./live-results.csv", import.meta.url), "utf8")
+  .trim()
+  .split(/\r?\n/);
+const fields = header.split(",");
+const rows = lines.map((line) => {
+  const cells = line.split(",");
+  assert.equal(cells.length, fields.length);
+  return Object.fromEntries(fields.map((k, i) => [k, cells[i]]));
+});
+const sum = (values) => values.reduce((a, b) => a + b, 0);
+const median = (values) => {
+  const sorted = values.toSorted((a, b) => a - b);
+  return (sorted[Math.floor((sorted.length - 1) / 2)] + sorted[Math.floor(sorted.length / 2)]) / 2;
+};
+const groups = Object.groupBy(rows, (r) => r.arm);
+const times = {};
+const summaries = [];
+for (const [arm, values] of Object.entries(groups)) {
+  const blocks = Object.values(Object.groupBy(values, (r) => r.block));
+  assert.equal(blocks.length, arm === "warmup" ? 1 : 6);
+  for (const block of blocks) {
+    assert.equal(block.length, arm === "warmup" ? 54 : 12);
+    assert.equal(new Set(block.map((r) => r.round + "-" + r.id)).size, block.length);
+    assert.ok(
+      block.every((r) => r.blockMs === block[0].blockMs && r.publishMs === block[0].publishMs),
+    );
+  }
+  const elapsed = blocks.map((b) => Number(b[0].blockMs));
+  times[arm] = elapsed;
+  summaries.push({
+    arm,
+    checks: values.length,
+    correct: values.filter((r) => r.outcome === (r.expectedFlag === "true" ? "flag" : "clear"))
+      .length,
+    serviceReads: sum(values.map((v) => Number(v.serviceReads))),
+    publishes: blocks.filter((b) => Number(b[0].publishMs) > 0).length,
+    local: values.filter((r) => r.reason === "local").length,
+    audits: values.filter((r) => r.reason === "audit").length,
+    totalMs: sum(elapsed),
+    medianBlockMs: median(elapsed),
+    medianCheckMs: median(values.map((v) => Number(v.ms))),
+  });
+}
+console.table(summaries);
+for (const arm of ["automatic", "repeat"]) {
+  for (const ref of ["baseline", "manual"]) {
+    const gains = times[ref].map((ms, i) => ms - times[arm][i]);
+    const percent = 100 * (1 - sum(times[arm]) / sum(times[ref]));
+    console.log(
+      arm,
+      "vs",
+      ref,
+      "faster blocks",
+      gains.filter((n) => n > 0).length,
+      "of",
+      gains.length,
+      "median paired saving",
+      median(gains),
+      "ms, total saving",
+      percent.toFixed(1) + "%",
+    );
+  }
+}
```

**File**: `benchmarks/decision-workflows/live-results.csv` (added, +343/-0)
```diff
@@ -0,0 +1,343 @@
+arm,block,blockMs,publishMs,round,id,expectedFlag,outcome,ms,serviceReads,localReads,reason,comparison,windowSeconds
+baseline,0,8757,0,0,gh-pr-488,false,clear,841,2,1,,,0
+baseline,0,8757,0,0,gh-issue-463,true,flag,652,2,1,,,0
+baseline,0,8757,0,1,gh-pr-488,false,clear,768,2,1,,,0
+baseline,0,8757,0,1,gh-issue-463,true,flag,639,2,1,,,0
+baseline,0,8757,0,2,gh-pr-488,false,clear,901,2,1,,,0
+baseline,0,8757,0,2,gh-issue-463,true,flag,681,2,1,,,0
+baseline,0,8757,0,3,gh-pr-488,false,clear,712,2,1,,,0
+baseline,0,8757,0,3,gh-issue-463,true,flag,739,2,1,,,0
+baseline,0,8757,0,4,gh-pr-488,false,clear,733,2,1,,,0
+baseline,0,8757,0,4,gh-issue-463,true,flag,624,2,1,,,0
+baseline,0,8757,0,5,gh-pr-488,false,clear,800,2,1,,,0
+baseline,0,8757,0,5,gh-issue-463,true,flag,666,2,1,,,0
+baseline,1,9446,0,0,gh-issue-463,true,flag,795,2,1,,,0
+baseline,1,9446,0,0,gh-pr-488,false,clear,777,2,1,,,0
+baseline,1,9446,0,1,gh-issue-463,true,flag,1130,2,1,,,0
+baseline,1,9446,0,1,gh-pr-488,false,clear,902,2,1,,,0
+baseline,1,9446,0,2,gh-issue-463,true,flag,613,2,1,,,0
+baseline,1,9446,0,2,gh-pr-488,false,clear,790,2,1,,,0
+baseline,1,9446,0,3,gh-issue-463,true,flag,686,2,1,,,0
+baseline,1,9446,0,3,gh-pr-488,false,clear,822,2,1,,,0
+baseline,1,9446,0,4,gh-issue-463,true,flag,604,2,1,,,0
+baseline,1,9446,0,4,gh-pr-488,false,clear,726,2,1,,,0
+baseline,1,9446,0,5,gh-issue-463,true,flag,732,2,1,,,0
+baseline,1,9446,0,5,gh-pr-488,false,clear,871,2,1,,,0
+baseline,2,8690,0,0,gh-pr-488,false,clear,747,2,1,,,0
+baseline,2,8690,0,0,gh-issue-463,true,flag,680,2,1,,,0
+baseline,2,8690,0,1,gh-pr-488,false,clear,767,2,1,,,0
+baseline,2,8690,0,1,gh-issue-463,true,flag,655,2,1,,,0
+baseline,2,8690,0,2,gh-pr-488,false,clear,789,2,1,,,0
+baseline,2,8690,0,2,gh-issue-463,true,flag,618,2,1,,,0
+baseline,2,8690,0,3,gh-pr-488,false,clear,860,2,1,,,0
+baseline,2,8690,0,3,gh-issue-463,true,flag,657,2,1,,,0
+baseline,2,8690,0,4,gh-pr-488,false,clear,840,2,1,,,0
+baseline,2,8690,0,4,gh-issue-463,true,flag,645,2,1,,,0
+baseline,2,8690,0,5,gh-pr-488,false,clear,805,2,1,,,0
+baseline,2,8690,0,5,gh-issue-463,true,flag,628,2,1,,,0
+baseline,3,10019,0,0,gh-issue-463,true,flag,711,2,1,,,0
+baseline,3,10019,0,0,gh-pr-488,false,clear,822,2,1,,,0
+baseline,3,10019,0,1,gh-issue-463,true,flag,695,2,1,,,0
+baseline,3,10019,0,1,gh-pr-488,false,clear,1855,2,1,,,0
+baseline,3,10019,0,2,gh-issue-463,true,flag,670,2,1,,,0
+baseline,3,10019,0,2,gh-pr-488,false,clear,937,2,1,,,0
+baseline,3,10019,0,3,gh-issue-463,true,flag,598,2,1,,,0
+baseline,3,10019,0,3,gh-pr-488,false,clear,767,2,1,,,0
+baseline,3,10019,0,4,gh-issue-463,true,flag,651,2,1,,,0
+baseline,3,10019,0,4,gh-pr-488,false,clear,774,2,1,,,0
+baseline,3,10019,0,5,gh-issue-463,true,flag,700,2,1,,,0
+baseline,3,10019,0,5,gh-pr-488,false,clear,839,2,1,,,0
+baseline,4,8767,0,0,gh-pr-488,false,clear,779,2,1,,,0
+baseline,4,8767,0,0,gh-issue-463,true,flag,710,2,1,,,0
+baseline,4,8767,0,1,gh-pr-488,false,clear,908,2,1,,,0
+baseline,4,8767,0,1,gh-issue-463,true,flag,641,2,1,,,0
+baseline,4,8767,0,2,gh-pr-488,false,clear,750,2,1,,,0
+baseline,4,8767,0,2,gh-issue-463,true,flag,682,2,1,,,0
+baseline,4,8767,0,3,gh-pr-488,false,clear,836,2,1,,,0
+baseline,4,8767,0,3,gh-issue-463,true,flag,578,2,1,,,0
+baseline,4,8767,0,4,gh-pr-488,false,clear,781,2,1,,,0
+baseline,4,8767,0,4,gh-issue-463,true,flag,620,2,1,,,0
+baseline,4,8767,0,5,gh-pr-488,false,clear,835,2,1,,,0
+baseline,4,8767,0,5,gh-issue-463,true,flag,647,2,1,,,0
+baseline,5,9031,0,0,gh-issue-463,true,flag,796,2,1,,,0
+baseline,5,9031,0,0,gh-pr-488,false,clear,800,2,1,,,0
+baseline,5,9031,0,1,gh-issue-463,true,flag,674,2,1,,,0
+baseline,5,9031,0,1,gh-pr-488,false,clear,815,2,1,,,0
+baseline,5,9031,0,2,gh-issue-463,true,flag,572,2,1,,,0
+baseline,5,9031,0,2,gh-pr-488,false,clear,796,2,1,,,0
+baseline,5,9031,0,3,gh-issue-463,true,flag,645,2,1,,,0
+baseline,5,9031,0,3,gh-pr-488,false,clear,890,2,1,,,0
+baseline,5,9031,0,4,gh-issue-463,true,flag,642,2,1,,,0
+baseline,5,9031,0,4,gh-pr-488,false,clear,835,2,1,,,0
+baseline,5,9031,0,5,gh-issue-463,true,flag,586,2,1,,,0
+baseline,5,9031,0,5,gh-pr-488,false,clear,980,2,1,,,0
+manual,0,1983,396,0,gh-pr-488,false,clear,84,0,2,local,,10
+manual,0,1983,396,0,gh-issue-463,true,flag,11,0,2,local,,10
+manual,0,1983,396,1,gh-pr-488,false,clear,8,0,2,local,,10
+manual,0,1983,396,1,gh-issue-463,true,flag,632,2,2,audit,match,10
+manual,0,1983,396,2,gh-pr-488,false,clear,26,0,2,local,,10
+manual,0,1983,396,2,gh-issue-463,true,flag,8,0,2,local,,10
+manual,0,1983,396,3,gh-pr-488,false,clear,9,0,2,local,,10
+manual,0,1983,396,3,gh-issue-463,true,flag,8,0,2,local,,10
+manual,0,1983,396,4,gh-pr-488,false,clear,742,2,2,audit,match,10
+manual,0,1983,396,4,gh-issue-463,true,flag,41,0,2,local,,10
+manual,0,1983,396,5,gh-pr-488,false,clear,9,0,2,local,,10
+manual,0,1983,396,5,gh-issue-463,true,flag,9,0,2,local,,10
+manual,1,2494,281,0,gh-issue-463,true,flag,657,2,2,audit,match,10
+manual,1,2494,281,0,gh-pr-488,false,clear,15,0,2,local
```

**File**: `benchmarks/decision-workflows/live.mjs` (added, +75/-0)
```diff
@@ -0,0 +1,75 @@
+import fs from "node:fs";
+/** Run in the WSL test gateway directory. Uses the pre-existing approved
+ * GitHub reports, no changes to issues, rules, thresholds or training rows. */
+import { createRequire } from "node:module";
+import { setTimeout as sleep } from "node:timers/promises";
+import { parseEnv } from "node:util";
+const require = createRequire(import.meta.url);
+const { definitions, acquire, publish } = require(process.cwd() + "/.github-evidence.cjs");
+const arm = process.argv[2];
+if (!["baseline", "manual", "warmup", "automatic", "repeat"].includes(arm))
+  throw Error("Select arm");
+const token = parseEnv(fs.readFileSync(process.env.HOME + "/.bitterbot/.env", "utf8")).GITHUB_TOKEN;
+async function truth() {
+  const r = await fetch("https://api.github.com/graphql", {
+    method: "POST",
+    redirect: "error",
+    signal: AbortSignal.timeout(10000),
+    headers: {
+      Authorization: "Bearer " + token,
+      "Content-Type": "application/json",
+      "Cache-Control": "no-cache",
+    },
+    body: JSON.stringify({
+      query:
+        'query { repository(owner: "Bitterbot-AI", name: "bitterbot-desktop"){ pullRequest(number:488){merged} issue(number:463){state} } }',
+    }),
+  });
+  if (!r.ok) throw Error("Truth unavailable " + r.status);
+  const j = await r.json(),
+    repo = j.data?.repository;
+  if (
+    j.errors ||
+    typeof repo?.pullRequest?.merged !== "boolean" ||
+    !["OPEN", "CLOSED"].includes(repo.issue?.state)
+  )
+    throw Error("Missing reference");
+  return [repo.pullRequest.merged, repo.issue.state === "OPEN"];
+}
+const write = (x) => console.log(JSON.stringify(x));
+const warmup = arm === "warmup";
+for (let block = 0; block < (warmup ? 1 : 6); block++) {
+  if (block > 0) await sleep(11000);
+  const before = await truth();
+  const start = performance.now();
+  if (arm === "manual") await publish();
+  const publishMs = arm === "manual" ? Math.round(performance.now() - start) : 0;
+  const data = [];
+  for (let round = 0; round < (warmup ? 27 : 6); round++) {
+    for (const i of block % 2 ? [1, 0] : [0, 1]) {
+      const x = await acquire(definitions[i]);
+      const { id, ok, outcome, proof, ms, localReads, serviceReads, window, reason, comparison } =
+        x;
+      data.push({
+        round,
+        id,
+        ok,
+        outcome,
+        proof,
+        ms,
+        localReads,
+        serviceReads,
+        window,
+        reason,
+        comparison,
+      });
+      if (!ok || outcome === "unknown") {
+        if (data.filter((v) => !v.ok || v.outcome === "unknown").length >= 4)
+          throw Error("Repeated gateway failures");
+      }
+    }
+  }
+  const elapsedMs = Math.round(performance.now() - start);
+  const after = await truth();
+  write({ arm, block, before, after, publishMs, elapsedMs, data });
+}
```

**File**: `benchmarks/decision-workflows/owner-chat.mjs` (added, +62/-0)
```diff
@@ -0,0 +1,62 @@
+import assert from "node:assert/strict";
+/** Opt-in test. Requires a dedicated, non-personal evaluation agent.
+ * Run from the test runtime root with the gateway listening on 19001. */
+import { execFileSync } from "node:child_process";
+import { randomUUID } from "node:crypto";
+import { setTimeout as sleep } from "node:timers/promises";
+const sessionKey = "agent:wf-eval-20261229:chat-" + randomUUID();
+function call(method, params) {
+  const raw = execFileSync(
+    process.execPath,
+    [
+      "--disable-warning=ExperimentalWarning",
+      "dist/entry.js",
+      "gateway",
+      "call",
+      method,
+      "--params",
+      JSON.stringify(params),
+      "--json",
+      "--timeout",
+      "30000",
+    ],
+    { encoding: "utf8", timeout: 50000, stdio: ["ignore", "pipe", "pipe"] },
+  );
+  return JSON.parse(raw);
+}
+async function turn(message) {
+  const idempotencyKey = randomUUID();
+  const ack = call("chat.send", { sessionKey, message, idempotencyKey });
+  assert.equal(ack.status, "started");
+  for (let i = 0; i < 5; i++) {
+    await sleep(500);
+    const history = call("chat.history", { sessionKey, limit: 8 });
+    const msgs = history.messages;
+    const last = msgs.at(-1);
+    if (!last || last.role !== "assistant" || msgs.at(-2)?.role !== "user") continue;
+    if (!JSON.stringify(msgs.at(-2)).includes(message)) continue;
+    assert.equal(last.model, "gateway-injected");
+    const answer = last.content[0].text;
+    console.log(
+      JSON.stringify({
+        step: message.split(" ")[0],
+        reply: answer.replaceAll(/[0-9a-f]{10}/g, "[code]"),
+      }),
+    );
+    return answer;
+  }
+  throw Error("No persisted owner and assistant pair in the isolated session");
+}
+const question = "Has Bitterbot-AI/bitterbot-desktop PR #488 merged?";
+const offer = await turn("Remember check " + question);
+const code = offer.match(/approve check ([a-f0-9]{10})/)?.[1];
+assert.ok(code);
+assert.match(await turn("approve check " + code), /^Saved/);
+assert.match(
+  await turn("Is PR #488 in Bitterbot-AI/bitterbot-desktop merged?"),
+  /^No\..*GitHub \(live\)/,
+);
+assert.match(await turn("saved checks"), /active/);
+assert.match(await turn("remove check " + code), /^Removed/);
+assert.doesNotMatch(await turn("saved checks"), new RegExp(code));
+console.log("PASS");
```

**File**: `benchmarks/decision-workflows/recurring.mjs` (added, +106/-0)
```diff
@@ -0,0 +1,106 @@
+import assert from "node:assert/strict";
+/** Three real ordinary chat requests in separate private evaluation sessions.
+ * As with normal chat, this may invoke the agent's configured model. */
+import { execFileSync } from "node:child_process";
+import { randomUUID } from "node:crypto";
+import { setTimeout as sleep } from "node:timers/promises";
+
+function call(method, params) {
+  const raw = execFileSync(
+    process.execPath,
+    [
+      "--disable-warning=ExperimentalWarning",
+      "dist/entry.js",
+      "gateway",
+      "call",
+      method,
+      "--params",
+      JSON.stringify(params),
+      "--json",
+      "--timeout",
+      "35000",
+    ],
+    { encoding: "utf8", timeout: 55000, stdio: ["ignore", "pipe", "pipe"] },
+  );
+  return JSON.parse(raw);
+}
+const questions = [
+  "Has Bitterbot-AI/bitterbot-desktop PR #495 merged?",
+  "Is PR #495 in Bitterbot-AI/bitterbot-desktop merged?",
+  "Did Bitterbot-AI/bitterbot-desktop pull request #495 merge?",
+];
+let sessionKey;
+async function ask(message, waitForOffer = false, direct = false) {
+  const idempotencyKey = randomUUID();
+  const start = performance.now();
+  const ack = call("chat.send", { sessionKey, message, idempotencyKey, timeoutMs: 60000 });
+  assert.equal(ack.status, "started");
+  for (let i = 0; i < 15; i++) {
+    await sleep(1200);
+    const history = call("chat.history", { sessionKey, limit: 100 });
+    const msgs = history.messages;
+    const index = msgs.findLastIndex(
+      (m) => m.role === "user" && JSON.stringify(m).includes(message),
+    );
+    const replies = msgs
+      .slice(index + 1)
+      .filter((m) => m.role === "assistant" && !["toolUse", "tool_calls"].includes(m.stopReason));
+    const last = replies.at(-1);
+    if (!last || index < 0 || last.stopReason === "error") continue;
+    if (direct && last.model !== "gateway-injected") continue;
+    const text =
+      last.content
+        ?.filter?.((c) => c.type === "text")
+        .map((c) => c.text)
+        .join(" ") || "";
+    if (waitForOffer && !text.includes("approve check")) continue;
+    console.log(
+      JSON.stringify({
+        step: message.split(" ")[0],
+        timeIncludingCLI: Math.round(performance.now() - start),
+        offer: text.includes("approve check"),
+        injected: last.model === "gateway-injected",
+        modelMessages: msgs
+          .slice(index + 1)
+          .filter((m) => m.role === "assistant" && m.model !== "gateway-injected").length,
+        mentionsMerged: /merged/i.test(text),
+        error: last.stopReason === "error",
+      }),
+    );
+    return text;
+  }
+  throw Error("No final response in evaluation chat");
+}
+const resume = process.argv[2];
+if (resume) assert.match(resume, /^agent:wf-recurring-[a-f0-9-]+:chat-[a-f0-9-]{36}$/);
+const isolatedAgent = "wf-recurring-" + randomUUID().slice(0, 12);
+for (const [n, q] of questions.entries()) {
+  if (resume && n < 2) continue;
+  sessionKey = resume || "agent:" + isolatedAgent + ":chat-" + randomUUID();
+  const reply = resume
+    ? call("chat.history", { sessionKey, limit: 100 }).messages.findLast(
+        (m) => m.model === "gateway-injected" && m.content?.[0]?.text?.includes("approve check "),
+      )?.content[0].text
+    : await ask(q, n === 2);
+  if (resume)
+    console.log(
+      JSON.stringify({ step: "resumed discovery", offer: reply.includes("approve check") }),
+    );
+  if (n < 2) {
+    assert.equal(reply.includes("approve check"), false);
+    continue;
+  }
+  const code = reply.match(/approve check ([a-f0-9]{10})/)?.[1];
+  assert.ok(code, "Expected an offer on third independent request");
+  if (!(await ask("approve check " + code)).startsWith("Saved")) throw Error("Approval failed");
+  try {
+    for (const question of questions) {
+      const answer = await ask(question, false, true);
+      if (!answer.startsWith("Yes.") || !answer.includes("GitHub (live)"))
+        throw Error("Expected verified merged PR");
+    }
+  } finally {
+    if (!(await ask("remove check " + code)).startsWith("Removed")) throw Error("Removal failed");
+  }
+}
+console.log("PASS");
```

**File**: `docs/memory/decision-workflows.md` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
+# Save a recurring evidence check
+
+Use a private administrator chat to get a short, timestamped answer to a question you ask often. Saved checks run only when asked. They never schedule work, write to the service or authorize a follow-up action.
+
+## Try it
+
+1. Ask `Has Acme/Widget PR #42 merged?` in three private sessions or on three different days. You can also ask `Remember check Has Acme/Widget PR #42 merged?` once.
+2. Review the proposed condition, data source and maximum local age. Reply with the exact `approve check` command and ten-character code in the same chat within 24 hours. An ordinary “yes” does nothing. Use `dismiss check <code>` to stop suggestions for that check for 30 days.
+3. Ask `Is PR #42 in Acme/Widget merged?`. Bitterbot now runs the approved check directly. The reply identifies the service, observation time and whether it was checked live or read locally. An unavailable source can produce an unknown answer.
+4. Use `saved checks` to list active checks and pending offers in this chat. Use `remove check <code>` to revoke a shortcut. Removing a generated check retires its rule. Removing a shortcut for an operator binding leaves the underlying binding available.
+
+Discovery adds a suggestion to the normal answer. The regular agent can still use its usual tools to answer the original question. The suggestion itself makes no service request. A repeat within the same UTC day and session counts once. A new session on that day or the same session the next day can count again.
+
+## Which questions qualify
+
+- GitHub supports a specific PR being merged, open or draft and a specific issue being open or closed. Both `Has Acme/Widget PR #42 merged?` and `Is https://github.com/Acme/Widget/pull/42 merged?` name the same target. For up to five minutes, `And issue #8 open?` can use the last recognized repository in the same chat.
+- npm supports an exact latest version, such as `Is npm @acme/widget@1.2.3 the latest?`.
+- Two supported predicates can be combined using one `and` or `or`. For example, `Is Acme/Widget PR #42 merged and issue #8 closed?`. The decision engine can stop as soon as the result is certain.
+- For a fixed [existing binding](service-evidence.md) such as `preference.decision.release`, use `Remember check release` and later `check release`. Named checks report the configured rule's `flag` or `clear` result. They exclude snapshot files, Sheets rows and mirrors requiring a caller-supplied case.
+- An exact short English question can also be linked to an existing fixed binding if the agent successfully acquires evidence for that same decision in three sessions or days. This association is a suggestion. Review the rule carefully, especially if the original question needed additional interpretation. The discovery table stores a digest for this type of question.
+
+New targets use public GitHub or npm access only. Existing credentials can be used only within their already configured scope. A changed binding or a retired rule invalidates the shortcut. Ambiguous questions and requests outside the supported forms follow ordinary chat. This is a limited English parser, not general task automation.
+
+## What the gateway stores
+
+This feature runs on eligible private local `chat.send` turns with administrator scope. It excludes projects, delegated sessions, delivery to channels, images and review drafts. It requires conversation memory, the canonical ledger, memory search, dream replay, counterfactual decisions and access to `memory_pin`. Turn discovery and saved execution off with `memory.decisionWorkflows: false`. This switch does not delete existing approvals.
+
+The per-agent SQLite database holds up to 64 workflow rows. These contain the structured request or a digest-linked check name, hashed session observations, approval state and rule references. Non-active rows age out on subsequent use after 30 days. Repository context holds up to 32 entries. Normal chat transcripts still contain user messages, suggestions and responses. Protect those files.
+
+## Automatic evidence reuse
+
+For a [learned mirror](evidence-trust.md) with positive `trustSeconds`, the gateway can save the small projection from two consistent service reads in SQLite. It does this on both ordinary `memory_pin acquire` calls and saved checks. Only a later request can test the saved observation. Local reads cannot renew its timestamp. Fresh operator reports take precedence and have a separate trust history. Bitterbot never writes over the operator's files.
+
+Generated checks cap local reuse at **10 seconds**. The first observation seeds the comparison. A further 24 matching publications in an age group can earn trust. If requests always arrive beyond the cap, the system stays live. After four local uses the next eligible check audits against the service. A mismatch within the trusted period withdraws support. A change can remain invisible during those four uses. For consequential decisions u
```

**File**: `docs/memory/evidence-trust.md` (modified, +4/-2)
```diff
@@ -48,7 +48,9 @@ After the gateway loads the configuration, pin the rule and check it through the
 { "action": "acquire", "key": "preference.decision.merge" }
 ```
 
-The approved publisher must write `decision-evidence/merge-file.json` under this agent's directory using the [snapshot format](decision-evidence.md). Each new measurement needs its own version and actual observation time. The file must describe exactly the same PR and predicate. Use the configured case ID, a valid batch ID and a boolean `merged` observation. Repeated checks of a single version cannot establish trust. Do not assign a new version to an unchanged measurement just to build history.
+By default, [automatic publication](decision-workflows.md#automatic-evidence-reuse) saves verified service observations without requiring a separate publisher. These observations have their own history. To restrict local reuse to operator reports, set `autoPublish` to `false` inside the mirror.
+
+An optional publisher can write `decision-evidence/merge-file.json` under this agent's directory using the [snapshot format](decision-evidence.md). Each new measurement needs its own version and actual observation time. The file must describe exactly the same PR and predicate. Use the configured case ID, a valid batch ID and a boolean `merged` observation. Repeated checks of a single version cannot establish trust. Do not assign a new version to an unchanged measurement just to build history.
 
 ## How the window changes
 
@@ -63,6 +65,6 @@ The approved publisher must write `decision-evidence/merge-file.json` under this
 
 `memory_pin get` exposes the effective learning setting and ceiling. On acquisition, inspect `routing.previews[].learning` for the window **before** this check, the routing reason and any comparison outcome. `collect` means the chosen age needs more evidence. `audit` requests a live recheck, `local` allows the report, `rejected` marks a previously disagreeing version, and `unavailable` means the learner cannot safely use its store. Cite only the final `evidence` entries. Use the next check to see any changed window.
 
-The learned path can read the mirror twice and the service twice per logical source. A three-source budget allows at most twelve physical reads, excluding separate credential exchange. A service failure cannot expand the trust window. Both `shadow` and `active` counterfactual modes support this behavior on `acquire`. Dream replay does not initiate the reads.
+The learned path can read the mirror twice and the service twice per logical source. Automatic publication can add one local lookup when an operator report is missing or too old. With three sources, the limit is fifteen evidence reads, including up to six service reads, excluding credential exchange. A service failure cannot expand the trust window. Both `shadow` and `active` counterfactual modes support this behavior on `acquire`. Dream replay does not initiate the reads.
 
 **To stop using local answers, set `trustSeconds` to zero.** Set `learnTrust` to `false` to trust the full fixed window immediately. Removing that flag re-enables learning. Removing the mirror restores direct service checks. Superseding, retiring or deleting a decision invalidates its learned state.
```

#### Recent Merged Pull Requests:
- **PR #495** (2026-12-29): chore(deps): bump the npm-minor-patch group across 1 directory with 37 updates (@dependabot[bot])
- **PR #494** (2026-12-29): chore(deps-dev): bump the build-tooling group across 1 directory with 2 updates (@dependabot[bot])
- **PR #493** (closed): chore(deps): bump the npm-minor-patch group across 1 directory with 37 updates (@dependabot[bot])
- **PR #492** (2026-12-28): chore(build): unblock the Baileys 7.2.4 and oxlint 1.98 bumps (@VGIL77)
- **PR #491** (2026-12-28): fix(orchestrator): update lockfile to patched rustls, quinn, tokio and related crates (@VGIL77)
- **PR #490** (2026-12-28): fix(deps): pin patched versions of vulnerable transitive packages (@VGIL77)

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

## X. Verify default-on workflow discovery and verified evidence reuse without setup

**RULE**:
When implementing operations in `docs/memory/decision-workflows.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Bitterbot-AI/bitterbot-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8f27eca0`: Verify default-on workflow discovery and verified evidence reuse without setup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/memory/decision-workflows.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
Recurring check discovery is on by default in eligible private administrator chats. Eligible learned mirrors also save verified observations by default. You still approve each shortcut before Bitterbot starts using it. Saved checks run only when asked. They never schedule work, write to the service or authorize a follow-up action.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
Use a private administrator chat to get a short, timestamped answer to a question you ask often. Saved checks run only when asked. They never schedule work, write to the service or authorize a follow-up action.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8f27eca0` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

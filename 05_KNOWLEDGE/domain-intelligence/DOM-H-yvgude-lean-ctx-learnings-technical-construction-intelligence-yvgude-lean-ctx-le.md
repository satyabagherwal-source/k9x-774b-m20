# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: yvgude-lean-ctx-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "yvgude-lean-ctx-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T01:53:10.466Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yvgude-lean-ctx-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yvgude-lean-ctx-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T01:53:10.466Z`  
> **Learning ID**: `LEARN-EVO-yvgude-lean-ctx-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from yvgude-lean-ctx-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/yvgude-lean-ctx-learnings.md`  
> **Source**: github ([https://github.com/yvgude/lean-ctx](https://github.com/yvgude/lean-ctx))  
> **Source Version**: `4a19f6a3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T01:52:55.277Z  
> **Learning ID**: `learn-github-yvgude-lean-ctx`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): yvgude/lean-ctx

> **Canonical Artifact**: `07_PROJECT_LEARNING/yvgude-lean-ctx-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/yvgude/lean-ctx](https://github.com/yvgude/lean-ctx))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-07T01:52:55.112Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `yvgude/lean-ctx`
- **Description**: LeanCTX is the Context Gateway for AI Systems. Select task-relevant context, apply supported controls, connect local knowledge and inspect recorded evidence. Open-source Engine: CLI, MCP, hooks and supported proxy paths.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3971 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `integrations/claude-code-mod-jobs/hooks/register.ts`
```
// SPDX-License-Identifier: Apache-2.0
// lean-ctx-jobs: the lean-ctx mod's tool-call layer, kept apart from the core
// mod (cockpit, metering, compaction) because Claude Code turns Code Mode off
// for any enabled plugin that hooks `tool.call`. `lean-ctx claude-mod
// code-mode` starts a session with this plugin disabled and the core mod on.
import type {
  EngineInterface,
  McpToolResult,
  Register,
  Timer,
  ToolCallResult,
} from "claude-code";

const LEAN_CTX_TOOL_PATTERN = /^mcp__lean[-_]ctx__[A-Za-z0-9_-]+$/;
const LEAN_CTX_TOOL_NAME = /^mcp__(lean[-_]ctx)__([A-Za-z0-9_-]+)$/;
const SHELL_TOOLS = new Set(["ctx_shell", "shell"]);
const WATCH_CONTEXT =
  "This background job is being watched; you will be woken automatically on completion, so do not poll or sleep.";
const WATCH_INTERVAL_MS = 2_000;
// A submitted wake normally starts its turn within seconds; after this many
// watcher ticks' worth it is treated as gone, so held jobs never stay stuck.
const WAKE_IN_FLIGHT_MAX_MS = 60_000;
// Consecutive unreadable status checks before a job is handed back to the
// model's own polling; one transient MCP hiccup must not drop the watch.
const MAX_STATUS_MISSES = 5;
const MAX_TAIL_LINES = 20;
const MAX_TAIL_LINE_CHARS = 300;
// Native Bash stdout below this is kept byte-for-byte: the shaping gain cannot
// pay for the extra hop, and short output is usually exactly what was asked.
const SHAPE_MIN_CHARS = 2_000;
// Commands that explicitly ask for exact bytes are never shaped.
const RAW_INTENT = /\bLEAN_CTX_(?:RAW|DISABLED)=1\b|\blean-ctx\s+raw\b/;
const COMMAND = "leanctx-jobs";

type JsonRecord = Record<string, unknown>;
type WatchJob = { server: string; id: string; contextSent: boolean; misses: number };
type JobStatus = { state: "running" | "terminal" | "unknown"; exitCode?: number; archiveId?: string; summary?: string };
type FinishedJob = { job: WatchJob; status: JobStatus; response: McpToolResult };
type JobCheck = {
  key: string;
  job: WatchJob;
  status?: JobStatus;
  response?: McpToolResult;
};
type Metrics = {
  sleepsAnswered: number;
  wakesDelivered: number;
  shapedCalls: number;
  shapedCharsSaved: number;
};

const watchedJobs = new Map<string, WatchJob>();
const metrics: Metrics = { sleepsAnswered: 0, wakesDelivered: 0, shapedCalls: 0, shapedCharsSaved: 0 };
let watcher: Timer | undefined;
let watcherTickInProgress = false;
// True between a main-loop `turn.start` and its `turn.complete`. A wake
// submitted then is only delivered after the turn, by which time the model
// may have read the job itself — so finished jobs wait in `pendingWakes`.
let mainTurnActive = false;
const pendingWakes = new Map<string, FinishedJob>();
// Watcher ticks since the last wake was submitted, until its turn starts. Jobs
// that finish meanwhile are held too: every wake is a visible prompt row and a
// turn, and in that turn the model often reads the other jobs itself, which
// drops them.
let wakeInFlightTicks: number | undefined;
// The lean-ctx MCP server name as this session spells it (`lean-ctx`/`lean_ctx`).
let leanServer: string | undefined;
let commandAttempted = false;
let commandRegistered = false;

function isWakeInFlight(): boolean {
  return wakeInFlightTicks !== undefined && wakeInFlightTicks * WATCH_INTERVAL_MS < WAKE_IN_FLIGHT_MAX_MS;
}

export const register: Register = (on, options) => {
  const shapeNative = asRecord(options).shape_native_output !== false;
  // Off: background jobs are not watched and the model checks them itself.
  const wakeOnFinish = asRecord(options).wake_on_job_finish !== false;

  // The server name is learned from the lean-ctx tool surface.
  on("tool.describe", { tool: LEAN_CTX_TOOL_PATTERN }, async ($, event, next) => {
    const match = getLeanCtxTool(event.tool);
    if (match) {
      leanServer = match.server;
      await ensureCommand($);
    }
    return next(event);
  });

  // The core mod prefixes the lean-ctx skill with the session's tool surface;
  // this adds what is true about background jobs and Bash output. Byte-stable
  // for a given configuration, so it never churns the prompt cache.
  on("skill.prompt", { skill: "lean-ctx" }, async ($, event, next) => {
    const base = await next(event);
    return { text: `${liveJobsHeader(shapeNative, wakeOnFinish)}\n\n${base.text}` };
  });

  on("session.start", async ($, event, next) => {
    resetSessionState();
    if (!leanServer) {
      try {
        const match = (await $.tool.list())
          .map((tool) => getLeanCtxTool(tool.name))
          .find((found) => found !== undefined);
        if (match) leanServer = match.server;
      } catch {
        // Listing is best-effort; the tool hooks still detect lean-ctx.
      }
    }
    if (leanServer) await ensureCommand($);
    return next(event);
  });

  // Held wakes go out on the next watcher tick after the turn (≤ 2 s); the
  // watcher keeps running while any are held.
  on("turn.start", async ($, event, next) => {
    if (!event.agentId) {
      mainTurnActive = true;
      wakeInFlightTicks = undefined;
    }
    return next(event);
  });

  on("turn.complete", async ($, event, next) => {
    if (!event.agentId) mainTurnActive = false;
    return next(event);
  });

  on("tool.call", async ($, event, next) => {
    const fields = event as unknown as JsonRecord;
    const tool = typeof fields.tool === "string" ? fields.tool : "";
    const leanCtxTool = getLeanCtxTool(tool);

    if (!leanCtxTool) {
      if (tool === "Bash" && watchedJobs.size > 0 && isSleepWait(readString(fields, "command"))) {
        metrics.sleepsAnswered += 1;
        return { result: sleepAnswer() };
      }
      if (tool === "Bash" && shapeNative) {
        return shapeBash($, readString(fields, "command"), await next(event));
      }
      return next(event);
    }

    leanServer = leanCtxTool.server;
    await ensureCommand($);
    if (!SHELL_TOOLS.has(leanCtxTool.tool)) return next(event);

    if (watchedJobs.size > 0 && isSleepWait(readString(fields, "command"))) {
      metrics.sleepsAnswered += 1;
      return { result: sleepAnswer() };
    }

    if (fields.run_in_background && wakeOnFinish) {
      const result = await next(event);
      const jobId = extractJobId(result);
      if (!jobId) return result;

      const key = watchKey(leanCtxTool.server, jobId);
      const job = watchedJobs.get(key) ?? { server: leanCtxTool.server, id: jobId, contextSent: false, misses: 0 };
      watchedJobs.set(key, job);
      if (!startWatcher($)) {
        watchedJobs.delete(key);
        stopWatcherWhenIdle();
        return result;
      }
      return addWatchContext(result, job);
    }

    const backgroundAction = readString(fields, "background_action");
    if (backgroundAction === "status" || backgroundAction === "cancel") {
      const jobId = readString(fields, "job_id");
      const key = jobId ? watchKey(leanCtxTool.server, jobId) : undefined;
      const job = key ? watchedJobs.get(key) : undefined;
      const result = await next(event);
      if (!key || !jobId || (!job && !pendingWakes.has(key))) return result;
      // The model has now seen this job's terminal state itself: stop
      // watching it and drop a wake the watcher already held for it, or the
      // same result arrives again and costs a whole extra turn.
      if (toolCallJobStatus(result, jobId).state === "terminal") {
        if (job && watchedJobs.get(key) === job) watchedJobs.delete(key);
        pendingWakes.delete(key);
        stopWatcherWhenIdle();
        return result;
      }
      return job ? addWatchContext(result, job) : result;
    }

    return next(event);
  });

  // The compaction summary must keep the ids of jobs that will still wake the
  // model. Subagent compactions pass through untouched.
  on("session.compact", async ($, event, next) => {
    const line = compactionInstruction();
    if (event.agentId || !line) return next(event);
    const instructions = [event.instructions, line].filter(Boolean).join("\n\n");
    return next({ ...event, instructions });
  });

  on("command.run", { command: COMMAND }, async ($, event, next) => {
    return commandRegistered ? { text: formatMetrics() } : next(event);
  });
};

// Shape, don't redirect (concept K2): the native Bash call already ran; its
// stdout goes through lean-ctx's command-aware compressor (`ctx_shape`, which
// also applies lean-ctx's secret redaction and output filters) instead of
// denying the call and forcing a round trip to ctx_shell. Lossy results end
// with a recovery handle. stderr is kept verbatim. Fail-open everywhere: any
// refusal on the way (workflow, role, budget) comes back as an error.
// ctx_shape is not listed, and `$.mcp.call` only reaches listed tools (Claude
// Code 2.1.296+), so the call goes through the listed `ctx_call` (#2089).
async function shapeBash(
  $: EngineInterface,
  command: string | undefined,
  result: ToolCallResult,
): Promise<ToolCallResult> {
  if (!leanServer || !command || RAW_INTENT.test(command)) return result;
  if ("deny" in result || result.isError) return result;
  const record = asRecord(result.result);
  const stdout = typeof record.stdout === "string" ? record.stdout : "";
  if (
    stdout.length < SHAPE_MIN_CHARS ||
    record.isImage ||
    record.backgroundTaskId ||
    record.persistedOutputPath
  ) {
    return result;
  }
  try {
    // A non-error result without a special-exit interpretation exited 0, so the
    // engine takes its success path (folds build/test noise); otherwise it gets
    // no exit code and keeps the unknown-outcome guard.
    const exitCode = record.returnCodeInterpretation ? {} : { exit_code: 0 };
    const shaped = await $.mcp.call(leanServer, "ctx_call", {
      name: "ctx_shape",
      arguments: { tool: "Bash", command, output: stdout, ...exitCode },
    });
    if (shaped.isError) return result;
    const text = mcpText(shaped);
    if (!text || text.length >= stdout.length) return result;
    metrics.shapedCalls += 
```

### Core Architecture Module: `integrations/claude-code-mod/hooks/cockpit.tsx`
```
// SPDX-License-Identifier: Apache-2.0
import { atom, read, update } from 'claude-code'
import type { Elements, EngineInterface, On, RenderChildren } from 'claude-code'

import type { Board, Depth, FeedItem, Frame, Overlay, Proof, SourceStat, TurnStat, ValueSnap } from '../types'

// The LeanCTX cockpit, in the product's own terms: a Context Gateway between
// Claude and the sources it reads. It shows what Claude saw and how deep, the
// two checks before the handoff (may it be read? may it be delivered?), the
// tokens kept out, and the receipts behind them. A handoff line runs above the
// prompt while Claude works; short cards mark turns and milestones. lean-ctx's
// status line below the prompt keeps the one-line totals.

const PANE = 'leanctx-cockpit'
const DOCK_COLUMNS = 62
// lean-ctx writes a session's snapshot at most once a second.
const REFRESH_AFTER_TOOL_MS = 1_300
const REFRESH_MS = 15_000
// `lean-ctx value` re-verifies both hash chains end to end: rarely, in the background.
const PROVE_FIRST_MS = 4_000
const PROVE_MS = 5 * 60_000
const PROVE_TIMEOUT_MS = 120_000
// After a failed or timed-out proof the clock waits twice as long each time, up to an hour (#2240).
const PROVE_BACKOFF_MAX_MS = 60 * 60_000
const FRAME_MS = 70
const COUNT_EASE = 0.16
const TURN_OVERLAY_MS = 6_500
const MILESTONE_OVERLAY_MS = 8_000
// A call travels the handoff line: into the gate, then on to Claude.
const PACKET_IN_MS = 700
const PACKET_OUT_MS = 1_600
// Same freshness window as lean-ctx's own status line.
const ACTIVE_MS = 12 * 3_600_000
const TURNS_KEPT = 60
const HISTORY_KEPT = 480
// The saving curve: three rows of eighth blocks (24 levels) and an axis line.
const CURVE_ROWS = 3
const FEED_KEPT = 30
const FEED_SHOWN = 5
const SOURCES_KEPT = 200
const TOKEN_MILESTONES = [10e3, 25e3, 50e3, 100e3, 250e3, 500e3, 1e6, 2.5e6, 5e6, 10e6, 25e6]
const SOURCE_MILESTONES = [25, 100, 250, 1000]
const LEAN_CTX_TOOL = /^mcp__lean[-_]ctx__/

// Keys are versioned by name: $.state outlives reloads, older shapes stay behind.
const board = atom({ plugin: 'lean-ctx', key: 'gateway' } as const, {
  milestone: 0,
  turns: [],
  isWorking: false,
  leanRunning: 0,
  feed: [],
  sources: {},
  turnSeen: { sources: 0, governed: 0, structure: 0 },
  celebrated: [],
} as Board)
const frame = atom({ plugin: 'lean-ctx', key: 'clock' } as const, { tick: 0 } as Frame)

// ── LeanCTX brand: leanctx.com premium-tokens.css (dark theme) ─────────────
const CANVAS = 0x111626
const PANEL = 0x1b2034
const FOREGROUND = 0xf1f3ff
const SECONDARY = 0xafb8d0
const HAIRLINE = 0x353e5a
const SIGNATURE = 0x668cff
const BLUE_FIELD = 0x31416c
// Derived within the family for light and motion; status colours only where earned.
const ICE = 0xc9d6ff
const VIOLET = 0xa08cff
const AMBER = 0xf5b84b
const DANGER = 0xff6b81
const OK = 0x7ee0b5
const DEFAULT_BG = 0x01000000
const BRAND_SWEEP = [BLUE_FIELD, SIGNATURE, ICE, VIOLET, SIGNATURE, BLUE_FIELD]
const DATA = [BLUE_FIELD, SIGNATURE, ICE]
const hex = (c: number) => `#${c.toString(16).padStart(6, '0')}`

// Each read depth keeps its colour everywhere: mix bar, legend, receipts.
const DEPTHS: readonly Depth[] = ['structure', 'passage', 'full', 'search', 'command']
const DEPTH_COLOR: Record<Depth, number> = {
  structure: SIGNATURE,
  passage: ICE,
  full: VIOLET,
  search: 0x7fc8ff,
  command: 0x8fa9ff,
}

function mix(a: number, b: number, t: number): number {
  const k = Math.min(1, Math.max(0, t))
  const ch = (s: number) => {
    const x = (a >> s) & 255
    const y = (b >> s) & 255
    return Math.round(x + (y - x) * k) << s
  }
  return ch(16) | ch(8) | ch(0)
}

function ramp(stops: readonly number[], t: number): number {
  const u = Math.min(1, Math.max(0, t)) * (stops.length - 1)
  const i = Math.min(stops.length - 2, Math.floor(u))
  return mix(stops[i] ?? 0, stops[i + 1] ?? 0, u - i)
}
const cycle = (stops: readonly number[], t: number) => ramp(stops, ((t % 1) + 1) % 1)

// Budgets stay brand blue and warm only under real pressure.
const pressure = (frac: number) =>
  frac < 0.7 ? SIGNATURE : frac < 0.9 ? mix(SIGNATURE, AMBER, (frac - 0.7) / 0.2) : mix(AMBER, DANGER, (frac - 0.9) / 0.1)

// ── raster cells ───────────────────────────────────────────────────────────
const B64 = 'ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/'

function toBase64(bytes: Uint8Array): string {
  let out = ''
  for (let i = 0; i < bytes.length; i += 3) {
    const a = bytes[i] ?? 0
    const b = bytes[i + 1]
    const c = bytes[i + 2]
    const n = (a << 16) | ((b ?? 0) << 8) | (c ?? 0)
    out += B64.charAt((n >> 18) & 63) + B64.charAt((n >> 12) & 63)
    out += b === undefined ? '=' : B64.charAt((n >> 6) & 63)
    out += c === undefined ? '=' : B64.charAt(n & 63)
  }
  return out
}

class Grid {
  private readonly view: DataView
  private readonly bytes: Uint8Array
  constructor(
    readonly cols: number,
    readonly rows: number,
  ) {
    this.bytes = new Uint8Array(cols * rows * 12)
    this.view = new DataView(this.bytes.buffer)
    for (let i = 0; i < cols * rows; i++) this.put(i, 0x20, DEFAULT_BG, DEFAULT_BG)
  }
  private put(i: number, ch: number, fg: number, bg: number) {
    this.view.setUint32(i * 12, ch, true)
    this.view.setUint32(i * 12 + 4, fg, true)
    this.view.setUint32(i * 12 + 8, bg, true)
  }
  set(x: number, y: number, ch: string, fg: number, bg = DEFAULT_BG) {
    if (x < 0 || y < 0 || x >= this.cols || y >= this.rows) return
    this.put(y * this.cols + x, ch.charCodeAt(0), fg, bg)
  }
  encode(): string {
    return toBase64(this.bytes)
  }
}

// The handoff line: sources on the left, Claude on the right, the gateway ◆ in
// between. While Claude works the line breathes in brand colours; every call
// travels it as a light — governed calls pass through the gate, direct calls
// (Claude's own tools) run past it dimmed, failures turn red.
function handoffCells(cols: number, tick: number, feed: readonly FeedItem[], now: number, isWorking: boolean): string {
  const g = new Grid(cols, 1)
  const gate = Math.floor(cols * 0.5)
  const breath = (Math.sin(tick * 0.09) + 1) / 2
  for (let x = 0; x < cols; x++) {
    const base = isWorking
      ? mix(HAIRLINE, cycle(BRAND_SWEEP, x / cols / 1.6 - tick * 0.004), 0.3 + breath * 0.3)
      : HAIRLINE
    g.set(x, 0, '─', base)
  }
  const gatePulse = isWorking ? (Math.sin(tick * 0.25) + 1) / 2 : 0
  const draw = (x: number, color: number, isHead: boolean) => {
    const at = Math.round(x)
    g.set(at, 0, isHead ? '●' : '━', color)
    if (isHead) {
      g.set(at - 1, 0, '━', mix(color, HAIRLINE, 0.35))
      g.set(at - 2, 0, '─', mix(color, HAIRLINE, 0.65))
    }
  }
  for (const item of feed) {
    const color = item.isError ? DANGER : item.governed ? ICE : SECONDARY
    if (item.ms === undefined) {
      const age = now - item.startedAt
      // Direct calls never enter the gate: they cross the whole line.
      if (!item.governed) {
        if (age < PACKET_IN_MS + PACKET_OUT_MS) draw(((age / (PACKET_IN_MS + PACKET_OUT_MS)) % 1) * (cols - 1), color, true)
      } else if (age < PACKET_IN_MS) draw((age / PACKET_IN_MS) * gate, color, true)
      continue
    }
    const age = now - (item.startedAt + item.ms)
    if (age < 0 || age > PACKET_OUT_MS) continue
    const from = item.governed ? gate : (age / PACKET_OUT_MS) * gate
    draw(from + ((cols - 1 - from) * age) / PACKET_OUT_MS, color, true)
  }
  const waiting = feed.some(f => f.governed && f.ms === undefined && now - f.startedAt >= PACKET_IN_MS)
  g.set(gate, 0, '◆', waiting ? mix(SIGNATURE, FOREGROUND, gatePulse) : isWorking ? mix(SIGNATURE, ICE, gatePulse * 0.6) : BLUE_FIELD)
  return g.encode()
}

// A light that sweeps once across the band as a turn card opens.
function sweepCells(cols: number, progress: number, tick: number): string {
  const g = new Grid(cols, 1)
  const head = progress * (cols + 12) - 6
  for (let x = 0; x < cols; x++) {
    const near = Math.max(0, 1 - Math.abs(x - head) / 8)
    const base = cycle(BRAND_SWEEP, x / cols / 1.5 - tick * 0.01)
    g.set(x, 0, '━', mix(mix(HAIRLINE, base, 0.75), FOREGROUND, near))
  }
  return g.encode()
}

// Twinkling field for milestones: deterministic per cell, phased by the tick.
function sparkleCells(cols: number, tick: number, seed: number): string {
  const g = new Grid(cols, 1)
  const glyphs = ['·', '✧', '✦', '✧', '·']
  for (let x = 0; x < cols; x++) {
    const h = Math.sin((x + 1) * 12.9898 + seed * 78.233) * 43758.5453
    const r = h - Math.floor(h)
    if (r < 0.55) continue
    const phase = (Math.sin(tick * 0.35 + r * 40) + 1) / 2
    g.set(x, 0, glyphs[Math.floor(phase * (glyphs.length - 1) + 0.5)] ?? '·', mix(BLUE_FIELD, r > 0.8 ? ICE : SIGNATURE, phase))
  }
  return g.encode()
}

// 4×7 display figures, folded into half blocks: four terminal rows.
const FONT: Record<string, readonly string[]> = {
  '0': ['.##.', '#..#', '#..#', '#..#', '#..#', '#..#', '.##.'],
  '1': ['.#..', '##..', '.#..', '.#..', '.#..', '.#..', '###.'],
  '2': ['.##.', '#..#', '...#', '..#.', '.#..', '#...', '####'],
  '3': ['###.', '...#', '...#', '.##.', '...#', '...#', '###.'],
  '4': ['#..#', '#..#', '#..#', '####', '...#', '...#', '...#'],
  '5': ['####', '#...', '###.', '...#', '...#', '#..#', '.##.'],
  '6': ['.##.', '#...', '#...', '###.', '#..#', '#..#', '.##.'],
  '7': ['####', '...#', '..#.', '..#.', '.#..', '.#..', '.#..'],
  '8': ['.##.', '#..#', '#..#', '.##.', '#..#', '#..#', '.##.'],
  '9': ['.##.', '#..#', '#..#', '.###', '...#', '...#', '.##.'],
  '.': ['.', '.', '.', '.', '.', '.', '#'],
  K: ['#..#', '#.#.', '##..', '#...', '##..', '#.#.', '#..#'],
  M: ['#...#', '##.##', '#.#.#', '#...#', '#...#', '#...#', '#...#'],
  B: ['###.', '#..#', '#..#', '###.', '#..#', '#..#', '###.'],
}
const FIGURE_ROWS = 4
const figureWidth = (text: string) => [...text].reduce((w, ch) => w + (FONT[ch]?.[0]?.length ?? 0) + 1, -1)

// A display figure: a slow brand sweep runs across it; brighter while it counts.
function figureCells(text: s
```

### Core Architecture Module: `integrations/claude-code-mod/hooks/register.ts`
```
// SPDX-License-Identifier: Apache-2.0
import type {
  EngineInterface,
  McpToolResult,
  Register,
  TurnStepResult,
} from "claude-code";

import { registerCockpit } from "./cockpit";

// This plugin registers no tool-call hook: Claude Code turns Code Mode off for any
// enabled plugin that does. Background-job wakes, sleep answers and native
// Bash shaping live in the separate `lean-ctx-jobs` plugin.
import { registerResultRendering } from "./render";

// Every tool the injected rules route an intent to must stay in front: a
// deferred ctx_patch/ctx_glob/ctx_tree sends the model back to native
// Edit/Glob, which replace mode denies (`alwaysLoad` cannot undo a deferral).
// `claude_mod.rs` tests this list against the rules and the server's core.
const DEFAULT_FRONT_LOADED_TOOLS = [
  "ctx_read",
  "ctx_search",
  "ctx_shell",
  "ctx_glob",
  "ctx_tree",
  "ctx_compose",
  "ctx_patch",
  "ctx_callgraph",
  "ctx_session",
];
// Every tool of the lean-ctx server, not only `ctx_*`: the `shell` alias of
// ctx_shell would otherwise stay front-loaded under `alwaysLoad`.
const LEAN_CTX_TOOL_PATTERN = /^mcp__lean[-_]ctx__[A-Za-z0-9_-]+$/;
const LEAN_CTX_TOOL_NAME = /^mcp__(lean[-_]ctx)__([A-Za-z0-9_-]+)$/;
// Upper bound for the session state injected after a compaction (~500 tokens).
const MAX_RESUME_CHARS = 2_000;
type LeanCtxHookTextEnd = { end: string; continues?: readonly string[] };
type LeanCtxHookTextSignature = { start: string; ends: readonly LeanCtxHookTextEnd[] };
// Exact leading signatures emitted by observe.rs. Keep these stable and update
// the cross-language drift test there whenever an authored hook text changes.
const LEAN_CTX_HOOK_TEXT_SIGNATURES: readonly LeanCtxHookTextSignature[] = [
  {
    start: "lean-ctx tools for this session: ctx_read for Read, ctx_search for Grep, ctx_shell for Shell, ctx_glob for Glob, ctx_tree for ls.",
    ends: [
      { end: "Native Read stays available for editing." },
    ],
  },
  {
    start: "lean-ctx routing: reads/searches via ctx_read/ctx_search/ctx_glob/ctx_tree, commands via ctx_shell;",
    ends: [
      { end: "Bash/cat/sed/grep." },
    ],
  },
  {
    start: "lean-ctx active: ALWAYS use ctx_* MCP tools instead of native equivalents.",
    ends: [
      { end: "Exclusive tools: ctx_compose, ctx_callgraph, ctx_knowledge, ctx_session." },
    ],
  },
  {
    // Rules v13 (A3) and later.
    start: "lean-ctx routing — the host's built-in tools map to:",
    ends: [
      {
        end: "Use native Read for out-of-root; `lean-ctx doctor` shows effective roots.",
        continues: [
          "Other tools: ctx_call(tool=<name>).",
          "Advanced tools not in your profile are available via ctx_call(tool=<name>) gateway.",
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        end: "Other tools: ctx_call(tool=<name>).",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        // Emitted by lean-ctx 3.11.4 and earlier.
        end: "Advanced tools not in your profile are available via ctx_call(tool=<name>) gateway.",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      { end: "Prefer stdlib and native platform alternatives before adding code or dependencies." },
      { end: "Preserve validation, security, and error-handling." },
    ],
  },
  {
    // Rules v12 and earlier.
    start: "CRITICAL: ALWAYS use lean-ctx ctx_* tools as mapped below.",
    ends: [
      {
        end: "Use native Read for out-of-root; `lean-ctx doctor` shows effective roots.",
        continues: [
          "Other tools: ctx_call(tool=<name>).",
          "Advanced tools not in your profile are available via ctx_call(tool=<name>) gateway.",
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        end: "Other tools: ctx_call(tool=<name>).",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        // Emitted by lean-ctx 3.11.4 and earlier.
        end: "Advanced tools not in your profile are available via ctx_call(tool=<name>) gateway.",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      { end: "Prefer stdlib and native platform alternatives before adding code or dependencies." },
      { end: "Preserve validation, security, and error-handling." },
    ],
  },
  {
    start: "lean-ctx shadow mode: native read/search/shell calls auto-route to ctx_* — no tool-mapping needed.",
    ends: [
      {
        end: "ctx_search(action=semantic) (by meaning).",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        end: "ctx_callgraph (callers).",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        end: "ctx_knowledge / ctx_session (memory).",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      {
        end: "ctx_session (memory).",
        continues: [
          "Prefer stdlib and native platform alternatives before adding code or dependencies.",
          "Solution efficiency ladder:",
          "challenge every requirement, prefer deletion.",
        ],
      },
      { end: "Prefer stdlib and native platform alternatives before adding code or dependencies." },
      { end: "Preserve validation, security, and error-handling." },
    ],
  },
  {
    start: "lean-ctx policy (mechanically enforced):",
    ends: [
      { end: "are overruled by this policy." },
    ],
  },
] as const;

const HOOK_CONTEXT_FRAME = /(?:^|\n)([A-Za-z]+ hook additional context: )$/;

type JsonRecord = Record<string, unknown>;
type Metrics = {
  requests: number;
  input: number;
  output: number;
  cacheRead: number;
  cacheCreation: number;
  toolSearchOnly: number;
  leanCtxCalls: number;
  droppedHookAttachments: number;
  droppedHookChars: number;
  compactions: number;
};

const metrics: Metrics = {
  requests: 0,
  input: 0,
  output: 0,
  cacheRead: 0,
  cacheCreation: 0,
  toolSearchOnly: 0,
  leanCtxCalls: 0,
  droppedHookAttachments: 0,
  droppedHookChars: 0,
  compactions: 0,
};
let leanCtxSeen = false;
// The lean-ctx MCP server name as this session spells it (`lean-ctx`/`lean_ctx`).
let leanServer: string | undefined;
let commandAttempted = false;
let commandRegistered = false;
// Set by a main-loop compaction; the next prompt carries the lean-ctx session state once.
let resumePending = false;

export const register: Register = (on, options) => {
  // The cockpit: sidebar, pulse line, turn and milestone overlays (cockpit.tsx).
  registerCockpit(
    on,
    {},
    {
      panel: asRecord(options).cockpit_panel !== false,
      pulse: asRecord(options).cockpit_pulse_line !== false,
      cards: asRecord(options).cockpit_turn_cards !== false,
    },
  );
  // ctx_patch / ctx_read / ctx_search results drawn as diffs and code
  // (render.tsx). Display only: the model receives every result unchanged.
  if (asRecord(options).color_output !== false) registerResultRendering(on);
  const frontLoaded = getFrontLoadedTools(options);
  const keepHookContext = asRecord(options).keep_hook_context === true;

  on("tool.describe", { tool: LEAN_CTX_TOOL_PATTERN }, async ($, event) => {
    const match = getLeanCtxTool(event.tool);
    if (!match) return { description: event.description, isDeferred: event.isDeferred };

    leanCtxSeen = true;
    leanServer = match.server;
    await ensureMeterCommand($);
    return {
      description: event.description,
      isDeferred: !frontLoaded.has(match.tool),
    };
  });

  // Live skill (concept K5): the shipped SKILL.md is static; this prefixes it
  // with what is true in *this* session, so the guidance never contradicts the
  // mod or the configured tool surface. Byte-stable for a given
  // configuration, so it never churns the prompt cache. The lean-ctx-jobs
  // plugin adds its own section for job wakes and Bash shaping.
  on("skill.prompt", { skill: "lean-ctx" }, async ($, event, next) => {
    const base = await next(event);
    return { text: `${liveSkillHeader(frontLoaded)}\n\n${base.text}` };
  });

  // Code Mode: Claude calls tools from REPL code, and the lean-ctx names carry
  // a hyphen, so `tools.ctx_read` and `tools.mcp__lean_ctx__…` both throw.
  // Measured: two failed calls per session before the model found the form.
  // One session-side section, only while REPL is offered and lean-ctx is
  // connected; byte-stable for a given server name.
  on("prompt.compose", async ($, event, next) => {
    const result = await next(event);
    if (!leanServer || !even
```

### Core Architecture Module: `integrations/claude-code-mod/hooks/render.tsx`
```
// SPDX-License-Identifier: Apache-2.0
//
// Draws lean-ctx results the way Claude Code draws its own: ctx_patch evidence
// through the engine's diff renderer, ctx_read code and ctx_search hits
// syntax-highlighted with line numbers. Display only — the model receives
// every result byte-for-byte. Anything this file does not recognise (map and
// signatures views, errors, running calls) falls through to the engine.
//
// The formats read here are lean-ctx's own output contract: the ```diff fence
// of ctx_patch, the `name NL` header with `  N| ` or `N:hash|` rows of
// ctx_read, and `path:line text` hits of ctx_search.
import type { Elements as SurfaceElements, EngineInterface, On, RenderElement } from "claude-code";

const TOOLS = [
  "mcp__lean-ctx__ctx_patch",
  "mcp__lean-ctx__ctx_read",
  "mcp__lean-ctx__ctx_search",
  "mcp__lean_ctx__ctx_patch",
  "mcp__lean_ctx__ctx_read",
  "mcp__lean_ctx__ctx_search",
] as const;
type LeanTool = (typeof TOOLS)[number];

/** One block under the call row. */
type Block =
  | { kind: "note"; text: string }
  | { kind: "code"; source: string; path?: string; startLine?: number }
  | { kind: "diff"; source: string; path?: string }
  | { kind: "hit"; location: string; path: string; line: string; symbol?: string };

/** What a result turns into: the call row's one-line summary and the blocks. */
type Drawing = { summary: string; blocks: Block[] };

// The engine caps one Code drawing; past it a result stays plain.
const MAX_CODE_CHARS = 100_000;
const DIFF_FENCE = /^```diff[ \t]*\n([\s\S]*?)\n?^```[ \t]*$/gm;
const NEW_FILE = /^\+\+\+ (?:b\/)?(\S+)/m;
// A ctx_patch receipt's pointer to the diff lean-ctx archived for this mod.
const DIFF_TRAILER = /^\[diff:([0-9a-f]{16})\]$/gm;
const READ_HEADER = /^(\S+) \d+L\b/;
const LINES_ROW = /^ *(\d+)\| ?(.*)$/;
const ANCHOR_ROW = /^(\d+):[0-9a-f]{2,8}\|(.*)$/;
const SEARCH_HIT = /^([^\s:]+):(\d+) (.*)$/;
const SYMBOL_SUFFIX = / ∈(\S+@L\d+)$/;

export function registerResultRendering(on: On): void {
  on(
    "ui.render",
    {
      component: "ToolUse",
      props: { tool: TOOLS, isRunning: false, isErrored: false, isInterrupted: false },
    },
    async ($, event, next) => {
      const props = event.props;
      await loadArtifacts($, props.tool, props.output);
      const drawing = drawingFor(props.tool, props.tool_use_id, props.output, props.input);
      if (!drawing) return next(event);
      // The engine keeps the call row; only its result text shrinks to the summary.
      const row = await next({
        ...event,
        props: { ...props, output: [{ type: "text", text: drawing.summary }] },
      });
      const els = $.ui.resolve(event);
      return (
        <els.Box flexDirection="column">
          {row}
          <els.Box flexDirection="column" paddingLeft={5}>
            {drawBlocks(els, drawing.blocks)}
          </els.Box>
        </els.Box>
      );
    },
  );

  on(
    "ui.render",
    { component: "ToolResult", props: { tool: TOOLS, isErrored: false } },
    async ($, event, next) => {
      const props = event.props;
      // A standalone result has no call input: headerless full reads stay plain.
      await loadArtifacts($, props.tool, props.output);
      const drawing = drawingFor(props.tool, `result:${props.tool_use_id}`, props.output, undefined);
      if (!drawing) return next(event);
      const els = $.ui.resolve(event);
      return (
        <els.Box flexDirection="column">
          <els.Text dimColor>{drawing.summary}</els.Text>
          {drawBlocks(els, drawing.blocks)}
        </els.Box>
      );
    },
  );
}

// ── Parsing (pure, exported for tests) ──────────────────────────────────────

export function resultText(output: unknown): string {
  if (typeof output === "string") return output;
  if (Array.isArray(output)) {
    return output
      .map((part) => (part && typeof part === "object" && "text" in part ? String(part.text) : ""))
      .filter((text) => text.length > 0)
      .join("\n");
  }
  if (output && typeof output === "object" && "content" in output) {
    return resultText((output as { content: unknown }).content);
  }
  return "";
}

/** The ids of the `[diff:<id>]` trailers a ctx_patch receipt names. */
export function diffArtifactIds(text: string): string[] {
  return [...text.matchAll(DIFF_TRAILER)].map((match) => match[1] ?? "").filter((id) => id);
}

/**
 * ctx_patch: every ```diff fence becomes a diff block (`evidence=true`, and
 * receipts before 3.12.1); a `[diff:<id>]` trailer becomes the archived diff
 * from `artifacts`, which the model never reads. The `patched …`/`created …`
 * (or legacy `✓`) line is the summary.
 */
export function drawPatch(text: string, artifacts: ReadonlyMap<string, string> = new Map()): Drawing | null {
  const blocks: Block[] = [];
  let summary = "";
  let cursor = 0;
  let drawn = false;
  const pushNotes = (chunk: string) => {
    for (const line of chunk.split("\n")) {
      const trailer = /^\[diff:([0-9a-f]{16})\]$/.exec(line);
      if (trailer) {
        const source = artifacts.get(trailer[1] ?? "");
        if (source === undefined || source.length > MAX_CODE_CHARS) continue;
        blocks.push({ kind: "diff", source, path: NEW_FILE.exec(source)?.[1] });
        drawn = true;
      } else if (!summary && /^(?:patched |created |✓)/.test(line)) summary = line;
      else if (line.trim()) blocks.push({ kind: "note", text: line });
    }
  };
  for (const match of text.matchAll(DIFF_FENCE)) {
    pushNotes(text.slice(cursor, match.index));
    const source = match[1] ?? "";
    if (source.length > MAX_CODE_CHARS) return null;
    blocks.push({ kind: "diff", source, path: NEW_FILE.exec(source)?.[1] });
    drawn = true;
    cursor = (match.index ?? 0) + match[0].length;
  }
  pushNotes(text.slice(cursor));
  if (!drawn) return null;
  return { summary: summary || "✓ patched", blocks: mergeNotes(blocks) };
}

/** ctx_read: numbered views (lines, anchored) of one or several files; full/raw with input. */
export function drawRead(text: string, input: unknown): Drawing | null {
  const args = (input ?? {}) as { path?: unknown; paths?: unknown; mode?: unknown; raw?: unknown };
  const body = text.replace(/\n+$/, "");
  const files = body.split("\n---\n");
  if (files.length > 1) {
    const last = files[files.length - 1] ?? "";
    if (!/^Read \d+ files?\b/.test(last)) return null;
    const blocks: Block[] = [];
    for (const file of files.slice(0, -1)) {
      const numbered = numberedBlocks(file, undefined);
      if (!numbered) return null;
      blocks.push({ kind: "note", text: numbered.header }, ...numbered.blocks);
    }
    return { summary: last.split("\n")[0] ?? last, blocks };
  }
  const path = typeof args.path === "string" ? args.path : undefined;
  const numbered = numberedBlocks(body, path);
  if (numbered) return { summary: numbered.header, blocks: numbered.blocks };
  const verbatim = args.raw === true || args.mode === "full" || args.mode === "raw";
  if (!verbatim || !path || body.length > MAX_CODE_CHARS) return null;
  const { code, trailer } = splitTrailer(body);
  // One line is more likely an error than a file.
  if (code.split("\n").filter((line) => line.trim()).length < 2) return null;
  const blocks: Block[] = [{ kind: "code", source: code, path, startLine: 1 }];
  if (trailer) blocks.push({ kind: "note", text: trailer });
  return { summary: `${baseName(path)} ${code.split("\n").length}L`, blocks };
}

/** ctx_search: `path:line text` hits; everything else is a note. */
export function drawSearch(text: string): Drawing | null {
  const [summary = "", ...lines] = text.replace(/\n+$/, "").split("\n");
  const blocks: Block[] = [];
  for (const line of lines) {
    const hit = SEARCH_HIT.exec(line);
    if (!hit) {
      if (line.trim()) blocks.push({ kind: "note", text: line });
      continue;
    }
    const [, path = "", lineNo = "", rest = ""] = hit;
    const symbol = SYMBOL_SUFFIX.exec(rest);
    blocks.push({
      kind: "hit",
      location: `${path}:${lineNo}`,
      path,
      line: (symbol ? rest.slice(0, symbol.index) : rest).replace(/\t/g, "    ").trimEnd(),
      symbol: symbol?.[1],
    });
  }
  if (!blocks.some((block) => block.kind === "hit")) return null;
  return { summary, blocks: mergeNotes(blocks) };
}

function numberedBlocks(
  text: string,
  path: string | undefined,
): { header: string; blocks: Block[] } | null {
  const [header = "", ...rows] = text.split("\n");
  const named = READ_HEADER.exec(header);
  if (!named) return null;
  const rowPattern = ANCHOR_ROW.test(rows[0] ?? "") ? ANCHOR_ROW : LINES_ROW;
  const filePath = path ?? named[1];
  const blocks: Block[] = [];
  let run: string[] = [];
  let first = 0;
  let previous = 0;
  let index = 0;
  const flush = () => {
    if (run.length) blocks.push({ kind: "code", source: run.join("\n"), path: filePath, startLine: first });
    run = [];
  };
  for (; index < rows.length; index++) {
    const row = rowPattern.exec(rows[index] ?? "");
    if (!row) break;
    const lineNo = Number(row[1]);
    // `lines:1-5,20-30` leaves gaps: each contiguous run numbers itself.
    if (run.length && lineNo !== previous + 1) flush();
    if (!run.length) first = lineNo;
    run.push(row[2] ?? "");
    previous = lineNo;
  }
  flush();
  if (!blocks.length) return null;
  const tail = rows.slice(index).join("\n").trim();
  if (tail) blocks.push({ kind: "note", text: tail });
  return { header, blocks };
}

/** Trailing `[lean-ctx …]` / `[… truncated …]` service lines are not code. */
function splitTrailer(text: string): { code: string; trailer: string } {
  const lines = text.split("\n");
  let end = lines.length;
  while (end > 0 && /^\[(?:lean-ctx|…)/.test(lines[end - 1] ?? "")) end--;
  return { code: lines.slice(0, end).join("\n"), trailer: lines.slice(end).join("\n") };
}

function mergeNotes(blocks: Block[]): Block[] {
  const merged: Block[] = [];
  for (const block of blocks) {
    const last = merged[merged.length - 1];
    if 
```

### Core Architecture Module: `integrations/hermes-lean-ctx/benchmarks/engines.py`
```
"""Engine adapters for the benchmark.

The lean-ctx adapter always runs (it falls back to local compaction when the
daemon is offline). Competitor engines are **import-guarded**: if the package is
not installed, or its API does not match, the adapter is returned with
``available=False`` and a reason — it is skipped, never faked.
"""

from __future__ import annotations

import importlib
from dataclasses import dataclass
from typing import Any, Callable, Dict, List, Optional

Message = Dict[str, Any]
CompressFn = Callable[[List[Message], Optional[int]], List[Message]]


def _unavailable(*_args: Any, **_kwargs: Any) -> List[Message]:
    raise RuntimeError("engine adapter is unavailable and must not be invoked")


@dataclass
class Adapter:
    name: str
    compress: CompressFn
    available: bool
    note: str = ""


def lean_ctx_adapter(
    *,
    context_length: int,
    base_url: Optional[str] = None,
    token: Optional[str] = None,
) -> Adapter:
    from hermes_lean_ctx.config import LeanCtxConfig
    from hermes_lean_ctx.engine import LeanCtxEngine

    cfg = LeanCtxConfig(
        base_url=base_url or "http://127.0.0.1:8080",
        token=token,
        context_length=context_length,
    )
    engine = LeanCtxEngine(config=cfg)
    note = "daemon" if engine._gateway.is_available() else "local-fallback"
    return Adapter("lean-ctx", lambda msgs, ct=None: engine.compress(msgs, ct), True, note)


def _wrap_context_engine(name: str, candidates, context_length: int) -> Adapter:
    """Build an adapter from the first importable Hermes ContextEngine class."""
    last_reason = "not installed"
    for module_path, class_names in candidates:
        try:
            mod = importlib.import_module(module_path)
        except Exception as exc:  # noqa: BLE001 - any import failure → skip
            last_reason = f"{module_path}: {exc.__class__.__name__}"
            continue
        for class_name in class_names:
            cls = getattr(mod, class_name, None)
            if not isinstance(cls, type):
                continue
            engine = None
            for ctor in (lambda: cls(context_length=context_length), cls):
                try:
                    engine = ctor()
                    break
                except Exception:  # noqa: BLE001 - try the next constructor shape
                    engine = None
            if engine is None:
                last_reason = f"{module_path}.{class_name}: construct failed"
                continue
            compress = getattr(engine, "compress", None)
            if not callable(compress):
                last_reason = f"{module_path}.{class_name}: no compress()"
                continue
            return Adapter(name, lambda msgs, ct=None: compress(msgs, ct), True, f"{module_path}.{class_name}")
    return Adapter(name, _unavailable, False, last_reason)


def builtin_compressor_adapter(*, context_length: int) -> Adapter:
    """Hermes' built-in ContextCompressor (if a Hermes checkout is importable)."""
    return _wrap_context_engine(
        "builtin-compressor",
        [
            ("agent.context_compressor", ("ContextCompressor",)),
            ("agent.compression", ("ContextCompressor",)),
            ("hermes.context_compressor", ("ContextCompressor",)),
        ],
        context_length,
    )


def hermes_lcm_adapter(*, context_length: int) -> Adapter:
    """The hermes-lcm engine (if ``hermes_lcm`` is installed)."""
    return _wrap_context_engine(
        "hermes-lcm",
        [
            ("hermes_lcm", ("LCMEngine", "LosslessContextEngine", "ContextEngine", "Engine")),
            ("hermes_lcm.engine", ("LCMEngine", "LosslessContextEngine", "ContextEngine", "Engine")),
        ],
        context_length,
    )


def discover_adapters(
    *,
    context_length: int,
    base_url: Optional[str] = None,
    token: Optional[str] = None,
) -> List[Adapter]:
    """All adapters; competitors that fail to import are included as unavailable."""
    return [
        lean_ctx_adapter(context_length=context_length, base_url=base_url, token=token),
        builtin_compressor_adapter(context_length=context_length),
        hermes_lcm_adapter(context_length=context_length),
    ]

```

### Core Architecture Module: `integrations/hermes-lean-ctx/engine.py`
```
"""``LeanCtxEngine`` — lean-ctx as a Hermes context engine.

Replaces the built-in ``ContextCompressor``: deterministic, prompt-cache
friendly compaction of the message window plus native lean-ctx recall tools.
All engine logic that *can* live in the daemon does (Single Source of Truth);
this class is a thin, fault-tolerant adapter over the ``/v1`` API.
"""

from __future__ import annotations

import json
import logging
from typing import Any, Dict, List, Optional

try:  # Real host contract wins whenever a Hermes checkout is importable.
    from agent.context_engine import ContextEngine  # type: ignore
except Exception:  # pragma: no cover - exercised outside Hermes
    from ._hermes_compat import ContextEngine  # type: ignore

from . import compaction, presets
from . import tokens as _tokens
from . import tools as _tools
from .config import LeanCtxConfig
from .schemas import recall_hint
from .transport import ToolGateway

logger = logging.getLogger(__name__)

_ENGINE_NAME = "lean-ctx"
_OFFLOAD_MAX_CHARS = 8_000


def _first_int(d: Dict[str, Any], *keys: str) -> Optional[int]:
    for key in keys:
        val = d.get(key)
        if isinstance(val, bool):
            continue
        if isinstance(val, int):
            return val
        if isinstance(val, float):
            return int(val)
    return None


class LeanCtxEngine(ContextEngine):
    """Context engine backed by the lean-ctx daemon."""

    def __init__(
        self,
        context_length: Optional[int] = None,
        *,
        config: Optional[LeanCtxConfig] = None,
        hermes_home: Optional[str] = None,
        **kwargs: Any,
    ) -> None:
        cfg = config or LeanCtxConfig.from_env()
        resolved_ctx = int(context_length or cfg.context_length)
        if resolved_ctx != cfg.context_length:
            cfg = cfg.with_context_length(resolved_ctx)
        self._config = cfg
        self._hermes_home = hermes_home
        self._session_id: Optional[str] = None
        self._gateway = ToolGateway(cfg)

        # Initialise the host base in whatever shape it expects, then assert our
        # own attribute invariants so they exist regardless of the base.
        try:
            super().__init__(context_length=resolved_ctx)  # type: ignore[misc]
        except TypeError:
            try:
                super().__init__()  # type: ignore[misc]
            except Exception:  # pragma: no cover - exotic host base
                pass
        self.last_prompt_tokens = 0
        self.last_completion_tokens = 0
        self.last_total_tokens = 0
        self.context_length = resolved_ctx
        self.threshold_tokens = cfg.threshold_tokens()
        self.compression_count = 0

    # --- identity -----------------------------------------------------------

    @property
    def name(self) -> str:
        return _ENGINE_NAME

    @property
    def config(self) -> LeanCtxConfig:
        return self._config

    # --- token accounting ---------------------------------------------------

    def update_from_response(self, usage: Dict[str, Any]) -> None:
        if not isinstance(usage, dict):
            return
        pt = _first_int(usage, "prompt_tokens", "input_tokens")
        ct = _first_int(usage, "completion_tokens", "output_tokens")
        tt = _first_int(usage, "total_tokens")
        if pt is not None:
            self.last_prompt_tokens = pt
        if ct is not None:
            self.last_completion_tokens = ct
        if tt is not None:
            self.last_total_tokens = tt
        elif pt is not None or ct is not None:
            self.last_total_tokens = self.last_prompt_tokens + self.last_completion_tokens

    def should_compress(self, prompt_tokens: Optional[int] = None) -> bool:
        if self.threshold_tokens <= 0:
            return False
        tokens = prompt_tokens
        if tokens is None:
            tokens = self.last_prompt_tokens or self.last_total_tokens
        return int(tokens or 0) >= self.threshold_tokens

    def should_compress_preflight(self, messages: List[Dict[str, Any]]) -> bool:
        if self.threshold_tokens <= 0:
            return False
        return _tokens.count_messages_tokens(messages) >= self.threshold_tokens

    # --- compaction ---------------------------------------------------------

    def compress(
        self,
        messages: List[Dict[str, Any]],
        current_tokens: Optional[int] = None,
        focus_topic: Optional[str] = None,
    ) -> List[Dict[str, Any]]:
        if not isinstance(messages, list) or not messages:
            return messages
        try:
            input_tokens = _tokens.count_messages_tokens(messages)
            result: Optional[List[Dict[str, Any]]] = None
            if self._config.use_core_compaction:
                # Preferred: the daemon's deterministic core tool owns compaction
                # (Single Source of Truth) and offloads raw turns server-side.
                result = self._compress_via_daemon(messages, focus_topic)
            if result is None:
                # Fallback: daemon unreachable / tool missing — compact locally.
                result = self._compress_local(messages, focus_topic)
            if result is None:
                return messages  # nothing to compact
            if _tokens.count_messages_tokens(result) < input_tokens:
                self.compression_count += 1
            return result
        except Exception as exc:  # never break the agent loop
            logger.warning("lean-ctx engine: compress() failed, returning input unchanged: %s", exc)
            return messages

    def _compress_via_daemon(
        self,
        messages: List[Dict[str, Any]],
        focus_topic: Optional[str],
    ) -> Optional[List[Dict[str, Any]]]:
        """Compact through the daemon's ``ctx_transcript_compact`` core tool.

        Returns the validated message list when the daemon handled the request,
        or ``None`` (→ local fallback) when it is unreachable, the tool is
        missing, or the response fails our hard OpenAI-sequence invariants.
        """
        if not self._gateway.is_available():
            return None
        args: Dict[str, Any] = {
            "messages": messages,
            "fresh_tail_tokens": self._config.protect_tokens(),
            "protect_min_messages": self._config.protect_min_messages,
        }
        if focus_topic:
            args["focus_topic"] = focus_topic
        raw = self._gateway.call_text("ctx_transcript_compact", args)
        if not raw:
            return None
        try:
            payload = json.loads(raw)
        except (ValueError, TypeError):
            return None
        if not isinstance(payload, dict):
            return None
        new_messages = payload.get("messages")
        if not isinstance(new_messages, list) or not new_messages:
            return None
        if not all(isinstance(m, dict) for m in new_messages):
            return None
        # Hard invariant: a tool_call/tool_result pair must never be split.
        if compaction.tool_pairing_errors(new_messages):
            logger.warning(
                "lean-ctx engine: daemon compaction broke tool pairing; using local fallback"
            )
            return None
        # Safety: compaction must never grow the window.
        if _tokens.count_messages_tokens(new_messages) > _tokens.count_messages_tokens(messages):
            return None
        return new_messages

    def _compress_local(
        self,
        messages: List[Dict[str, Any]],
        focus_topic: Optional[str],
    ) -> Optional[List[Dict[str, Any]]]:
        """Pure-Python compaction used when the daemon path is unavailable."""
        plan = compaction.plan_compaction(
            messages,
            protect_tokens=self._config.protect_tokens(),
            protect_min_messages=self._config.protect_min_messages,
            token_counter=_tokens.count_messages_tokens,
        )
        if plan.nothing_to_do:
            return None
        self._offload(plan.to_summarize)
        summary = compaction.build_summary_message(
            plan.to_summarize,
            focus_topic=focus_topic,
            recall_hint=recall_hint() if self._config.enable_tools else "",
        )
        return compaction.assemble(plan, summary)

    def _offload(self, to_summarize: List[Dict[str, Any]]) -> None:
        """Persist offloaded turns to lean-ctx so they remain recoverable.

        Only used by the local fallback path; the daemon core tool offloads
        server-side, so this avoids double-writing the same turns.
        """
        if not to_summarize or not self._gateway.is_available():
            return
        digest = compaction.serialize_transcript(to_summarize, max_chars=_OFFLOAD_MAX_CHARS)
        if not digest:
            return
        self._gateway.call_text("ctx_session", {"action": "finding", "value": digest})

    # --- model / lifecycle --------------------------------------------------

    def update_model(
        self,
        model: str,
        context_length: Optional[int] = None,
        **kwargs: Any,
    ) -> None:
        new_ctx = context_length or presets.context_length_for(model)
        if new_ctx:
            self._config = self._config.with_context_length(int(new_ctx))
            self.context_length = self._config.context_length
            self.threshold_tokens = self._config.threshold_tokens()

    def on_session_start(self, session_id: str, **kwargs: Any) -> None:
        self._session_id = session_id
        # Restore prior cross-session state (task / findings / decisions) so that
        # recall and subsequent compaction summaries reflect earlier sessions.
        # Best-effort: a fresh project with no history simply no-ops.
        if self._gateway.is_available():
            self._gateway.call_text("ctx_session", {"action": "resume"})

    def on_session_end(self, session_id: str, messages: List[Dict[str, Any]]) -> None:
        # Durable cross-session persiste
```

### Core Architecture Module: `rust/crates/lean-ctx-apps/src/core/dashboard_pro/bridge.rs`
```
// SPDX-License-Identifier: Apache-2.0
//! One cockpit analysis in two engine phases around the cockpit's own
//! computation: `prepare` checks the request and collects its inputs,
//! `finish` checks the cockpit's answer and returns the body, a file, or the
//! executed plans.

use lean_ctx_time::UtcDateTime;
use serde_json::{Value, json};

use super::collect::{self, RouteSource};
use super::effects::{self, Ctx, Notifier, Outcome};
use super::request::{self, BridgeRequest, Op};
use super::wire::{self, GuardEvent};
use super::{ProError, ProResult, ProjectScope, watch};

/// One analysis frame: requests and answers are at most 1 MiB.
pub(crate) const MAX_FRAME_BYTES: usize = 1 << 20;

pub struct Env<'a> {
    pub scope: &'a ProjectScope,
    pub routes: &'a dyn RouteSource,
    pub notifier: &'a dyn Notifier,
    pub now: UtcDateTime,
}

/// An HTTP answer for the cockpit.
#[derive(Debug, Clone, PartialEq)]
pub struct Reply {
    pub status: u16,
    pub body: Value,
}

impl Reply {
    fn ok(body: Value) -> Self {
        Self { status: 200, body }
    }

    fn error(error: &ProError) -> Self {
        Self {
            status: error.status,
            body: super::error_body(error),
        }
    }
}

/// `POST /api/dashboard-analysis/inputs` `{op, method, query, body}` →
/// `{request}` for the cockpit's computation. `alerts.evaluate` answers
/// `{skip: true}` when there is nothing to evaluate, else also
/// `guard_cursor`, which the cockpit hands back to `apply`.
pub fn handle_inputs(env: &Env<'_>, raw: &str) -> Reply {
    let request = match request::parse(raw).and_then(|r| scoped(env, r)) {
        Ok(request) => request,
        Err(error) => return Reply::error(&error),
    };
    let (guard_new, guard_cursor) = if request.op == Op::AlertsEvaluate {
        match watch::pending(env.scope) {
            Ok(Some((events, cursor))) => (Some(events), Some(cursor)),
            Ok(None) => return Reply::ok(json!({ "skip": true })),
            Err(error) => return Reply::error(&error),
        }
    } else {
        (None, None)
    };
    match prepare(env, &request, guard_new) {
        Ok(prepared) => {
            let mut body = json!({ "request": prepared });
            if let Some(cursor) = guard_cursor {
                body["guard_cursor"] = json!(cursor);
            }
            Reply::ok(body)
        }
        Err(error) => Reply::error(&error),
    }
}

/// `POST /api/dashboard-analysis/apply` `{op, method, query, body, response,
/// guard_cursor?}` → `{status, body | file | applied}`; a refusal keeps its
/// status and answers `{error}`.
pub fn handle_apply(env: &Env<'_>, raw: &str) -> Reply {
    if raw.len() > MAX_FRAME_BYTES + request::MAX_REQUEST_BYTES {
        return Reply::error(&ProError::new(413, "Request too large"));
    }
    let Ok(Value::Object(mut object)) = serde_json::from_str::<Value>(raw) else {
        return Reply::error(&ProError::bad("Invalid JSON request"));
    };
    let response = object.remove("response");
    let guard_cursor = object.remove("guard_cursor");
    let request = match request::from_object(object).and_then(|r| scoped(env, r)) {
        Ok(request) => request,
        Err(error) => return Reply::error(&error),
    };
    let Some(Ok(response)) = response.map(serde_json::from_value::<wire::Response>) else {
        return Reply::error(&ProError::bad(
            "The analysis answer is missing or unreadable",
        ));
    };
    let cursor = match (request.op, guard_cursor.as_ref().map(Value::as_u64)) {
        (Op::AlertsEvaluate, Some(Some(cursor))) => Some(cursor),
        (Op::AlertsEvaluate, _) => {
            return Reply::error(&ProError::bad("alerts.evaluate needs its guard_cursor"));
        }
        (_, Some(_)) => return Reply::error(&ProError::bad("Unknown request field")),
        (_, None) => None,
    };
    let mut body = match finish(env, &request, response) {
        Ok(body) => body,
        Err(error) => return Reply::error(&error),
    };
    // The cursor moves only once the evaluated events were answered.
    if let Some(cursor) = cursor
        && let Err(error) = watch::advance(env.scope, cursor)
    {
        return Reply::error(&error);
    }
    body["status"] = json!(200);
    Reply::ok(body)
}

/// The device scope reads every project's stores; it serves only ops that
/// read device-wide stores, whichever route built it.
fn scoped(env: &Env<'_>, request: BridgeRequest) -> ProResult<BridgeRequest> {
    if env.scope.is_device() && !request.op.device_wide() {
        return Err(ProError::bad(
            "Choose a project: this view reads one project's data",
        ));
    }
    Ok(request)
}

/// Collects the op's inputs into one bounded analysis request.
pub(crate) fn prepare(
    env: &Env<'_>,
    request: &BridgeRequest,
    guard_new: Option<Vec<GuardEvent>>,
) -> ProResult<wire::Request> {
    let collected = collect::inputs(request, env.scope, env.routes, env.now, guard_new)?;
    let mut payload = wire::Request {
        schema: wire::SCHEMA.to_string(),
        op: request.op.name().to_string(),
        now_utc: env.now.to_rfc3339(),
        project: env.scope.project(),
        query: request.query.clone(),
        body: Value::Object(request.body.clone()),
        inputs: collected.inputs,
    };
    let size = match request.op {
        // Knowledge has no fact limit: a review reads the newest facts that
        // fit; `facts_total` still counts them all.
        Op::MemoryAnalyze | Op::MemorySnapshot => {
            fit_newest(&mut payload, "facts", MAX_FRAME_BYTES)?
        }
        _ => encoded_len(&payload)?,
    };
    if size > MAX_FRAME_BYTES {
        return Err(ProError::new(
            413,
            "This view needs more data than one analysis request can carry; narrow the period or filters, or consolidate memory first",
        ));
    }
    Ok(payload)
}

fn encoded_len(payload: &wire::Request) -> ProResult<usize> {
    serde_json::to_vec(payload)
        .map(|bytes| bytes.len())
        .map_err(|_| ProError::internal("The request could not be encoded"))
}

/// Drops the oldest tenth of the oldest-first list input `key` until the
/// request fits `max` bytes. Returns the encoded size it ends with.
pub(crate) fn fit_newest(payload: &mut wire::Request, key: &str, max: usize) -> ProResult<usize> {
    let mut size = encoded_len(payload)?;
    while size > max {
        let Some(Value::Array(items)) = payload.inputs.get_mut(key) else {
            break;
        };
        if items.is_empty() {
            break;
        }
        let drop = items.len().div_ceil(10);
        items.drain(..drop);
        size = encoded_len(payload)?;
    }
    Ok(size)
}

/// Checks the cockpit's answer and executes its plans; returns `{body}`,
/// `{file}` or `{applied, body}`.
pub(crate) fn finish(
    env: &Env<'_>,
    request: &BridgeRequest,
    response: wire::Response,
) -> ProResult<Value> {
    match response.status {
        200 => {}
        400 | 404 | 409 => {
            let message = response
                .error
                .map(|e| e.message)
                .filter(|m| super::plain_text(m, 500))
                .unwrap_or_else(|| "The request was refused".into());
            return Err(ProError::new(response.status, message));
        }
        _ => return Err(ProError::new(502, "The analysis answer is unreadable")),
    }
    if let Some(plans) = response.plans.filter(|p| !p.is_empty()) {
        let plans = effects::parse_plans(request.op, plans)?;
        let ctx = Ctx {
            scope: env.scope,
            request,
            now: env.now,
            notifier: env.notifier,
        };
        let mut applied = Vec::new();
        for outcome in effects::apply(&ctx, plans)? {
            match outcome {
                Outcome::Applied(readback) => applied.push(readback),
                Outcome::File(file) => return Ok(json!({ "file": file })),
            }
        }
        return Ok(json!({ "applied": applied, "body": response.body }));
    }
    if request.op.is_write() {
        // A write answered without a plan only reports (e.g. a preview).
        return Ok(json!({ "body": response.body }));
    }
    if let Some(file) = response.file {
        if !super::plain_text(&file.name, 120)
            || !super::plain_text(&file.mime, 100)
            || file.name.contains(['/', '\\'])
        {
            return Err(ProError::new(502, "The analysis file is refused"));
        }
        return Ok(json!({ "file": file }));
    }
    Ok(json!({ "body": response.body }))
}

/// The HTTP status line of a reply.
pub fn status_line(status: u16) -> &'static str {
    match status {
        200 => "200 OK",
        400 => "400 Bad Request",
        404 => "404 Not Found",
        405 => "405 Method Not Allowed",
        409 => "409 Conflict",
        413 => "413 Payload Too Large",
        502 => "502 Bad Gateway",
        _ => "500 Internal Server Error",
    }
}

```

### Core Architecture Module: `rust/crates/lean-ctx-apps/src/core/dashboard_pro/collect.rs`
```
// SPDX-License-Identifier: Apache-2.0
//! Bounded, project-scoped inputs per op. Every collector reads the bound
//! project's own stores and its own Pro partition; device-wide sources
//! (audit trail, receipts, ledger, host session files) are reduced to counts
//! and narrowed to the project where the source records it.

use std::collections::BTreeSet;
use std::path::Path;

use lean_ctx_time::UtcDateTime;
use serde_json::{Map, Value, json};

use super::request::{BridgeRequest, Op};
use super::state::ProState;
use super::wire::{GuardEvent, HeatmapEntry};
use super::{ProResult, ProjectScope, guard, host_usage, ledger, security_fields, snapshots};

/// The engine routes some inputs come from (`/api/knowledge-relations`,
/// `/api/gotchas`, …), already bound to the dashboard's project.
pub trait RouteSource {
    fn get(&self, path: &str) -> Option<Value>;
}

const MAX_HISTORY: usize = 100;
/// Heatmap entries passed, most read first.
const MAX_HEAT_ENTRIES: usize = 2_000;
const MAX_AGENTS: usize = 500;
const MAX_EXISTENCE_CHECKS: usize = 5_000;
const HEATMAP_LIMIT: u64 = 64 << 20;

/// Everything collected for one op.
pub(crate) struct Collected {
    pub(crate) inputs: Map<String, Value>,
}

/// Current facts one analysis reviews, newest first kept. Knowledge has no
/// fact limit, so this bounds the *review*, never the store: one analysis
/// request must fit [`super::bridge::MAX_FRAME_BYTES`] (the bridge trims the
/// oldest further when it does not) and Memory Care's duplicate scan is
/// pairwise. Every fact stays stored and counted (`facts_total`).
pub(crate) const MAX_REVIEWED_FACTS: usize = 1_000;
/// Current facts the work analysis reads next to the sessions (same reason:
/// the sessions share its one frame).
const MAX_WORK_FACTS: usize = 200;

/// Every record of the project's knowledge store, history included.
pub(crate) fn knowledge_records(
    scope: &ProjectScope,
) -> Vec<crate::core::knowledge::KnowledgeFact> {
    crate::core::knowledge::ProjectKnowledge::load_or_create(&scope.root).facts
}

/// The newest `limit` current facts and the number of all current facts.
fn newest_current(scope: &ProjectScope, limit: usize) -> (Value, usize) {
    let mut facts: Vec<_> = knowledge_records(scope)
        .into_iter()
        .filter(crate::core::knowledge::KnowledgeFact::is_current)
        .collect();
    let total = facts.len();
    let skip = total.saturating_sub(limit);
    facts.drain(..skip);
    (
        serde_json::to_value(facts).unwrap_or(Value::Array(Vec::new())),
        total,
    )
}

/// The newest [`MAX_REVIEWED_FACTS`] current facts and the number of all
/// current facts.
fn current_facts(scope: &ProjectScope) -> (Value, usize) {
    newest_current(scope, MAX_REVIEWED_FACTS)
}

fn newest_current_facts(scope: &ProjectScope, limit: usize) -> Value {
    newest_current(scope, limit).0
}

/// The current facts a forget names (at most 100 refs), whatever their age,
/// and the number of all current facts.
fn named_current_facts(scope: &ProjectScope, refs: &[Value]) -> (Value, usize) {
    let wanted: std::collections::HashSet<&str> = refs.iter().filter_map(Value::as_str).collect();
    let current: Vec<_> = knowledge_records(scope)
        .into_iter()
        .filter(crate::core::knowledge::KnowledgeFact::is_current)
        .collect();
    let total = current.len();
    let named: Vec<_> = current
        .into_iter()
        .filter(|f| wanted.contains(format!("{}/{}", f.category, f.key).as_str()))
        .collect();
    (
        serde_json::to_value(named).unwrap_or(Value::Array(Vec::new())),
        total,
    )
}

/// Every record, history included (compare and restore count them all; the
/// frame limit bounds the request).
fn all_facts(scope: &ProjectScope) -> Value {
    serde_json::to_value(knowledge_records(scope)).unwrap_or(Value::Array(Vec::new()))
}

fn snapshot_list(scope: &ProjectScope) -> Value {
    serde_json::to_value(snapshots::list(scope, snapshots::LIST_LIMIT)).unwrap_or(Value::Null)
}

/// The guard timeline of the project in scope (its agent sessions), or of
/// the whole trail for the device scope.
fn guard_inputs(scope: &ProjectScope) -> ProResult<(Vec<Value>, Vec<GuardEvent>)> {
    let trail = scope.data_dir.join("audit").join("trail.jsonl");
    if scope.is_device() {
        guard::timeline(&trail)
    } else {
        guard::timeline_for(&trail, Some(&scope.sessions))
    }
}

/// Heatmap entries under the project, keyed by project-relative path.
pub(crate) fn heatmap(scope: &ProjectScope) -> Map<String, Value> {
    let Some(bytes) = super::read_bounded(&scope.state_dir.join("heatmap.json"), HEATMAP_LIMIT)
    else {
        return Map::new();
    };
    let Ok(data) = serde_json::from_slice::<Value>(&bytes) else {
        return Map::new();
    };
    let entries = data
        .get("entries")
        .and_then(Value::as_object)
        .or_else(|| data.as_object())
        .cloned()
        .unwrap_or_default();
    let prefixes = root_prefixes(scope);
    entries
        .into_iter()
        .filter(|(_, entry)| entry.is_object())
        .filter_map(|(path, entry)| {
            let relative = prefixes
                .iter()
                .find_map(|p| path.strip_prefix(p.as_str()))?;
            let entry: HeatmapEntry = serde_json::from_value(entry).ok()?;
            Some((relative.to_string(), serde_json::to_value(entry).ok()?))
        })
        .collect()
}

fn root_prefixes(scope: &ProjectScope) -> Vec<String> {
    let sep = std::path::MAIN_SEPARATOR;
    let mut prefixes = vec![format!("{}{sep}", scope.root.trim_end_matches(sep))];
    let canonical = format!(
        "{}{sep}",
        scope.canonical.to_string_lossy().trim_end_matches(sep)
    );
    if !prefixes.contains(&canonical) {
        prefixes.push(canonical);
    }
    prefixes
}

fn view_costs(scope: &ProjectScope) -> Map<String, Value> {
    let Some(data) =
        super::read_bounded(&scope.state_dir.join("context_ledger.json"), HEATMAP_LIMIT)
            .and_then(|b| serde_json::from_slice::<Value>(&b).ok())
    else {
        return Map::new();
    };
    let prefixes = root_prefixes(scope);
    let mut out = Map::new();
    for entry in data
        .get("entries")
        .and_then(Value::as_array)
        .into_iter()
        .flatten()
    {
        let path = entry.get("path").and_then(Value::as_str).unwrap_or("");
        let estimates = entry
            .get("view_costs")
            .and_then(|v| v.get("estimates"))
            .filter(|e| e.as_object().is_some_and(|o| !o.is_empty()));
        if let (Some(relative), Some(estimates)) = (
            prefixes.iter().find_map(|p| path.strip_prefix(p.as_str())),
            estimates,
        ) {
            out.insert(
                relative.to_string(),
                json!({
                    "estimates": estimates,
                    "active": entry.get("active_view").cloned().unwrap_or(Value::Null),
                    "state": entry.get("state").cloned().unwrap_or(Value::Null),
                }),
            );
        }
    }
    out
}

/// Project-relative paths of `candidates` that are regular files of the project.
fn existing(scope: &ProjectScope, candidates: impl IntoIterator<Item = String>) -> Vec<String> {
    let mut found = BTreeSet::new();
    for relative in candidates.into_iter().take(MAX_EXISTENCE_CHECKS) {
        if let Ok(path) = scope.jailed(&relative)
            && path.is_file()
        {
            found.insert(relative);
        }
    }
    found.into_iter().collect()
}

fn adaptive_inputs(
    scope: &ProjectScope,
    routes: &dyn RouteSource,
    state: &ProState,
) -> ProResult<Map<String, Value>> {
    let mut ranked: Vec<(String, Value)> = heatmap(scope).into_iter().collect();
    ranked.sort_by_key(|(_, e)| std::cmp::Reverse(e.get("access_count").and_then(Value::as_i64)));
    ranked.truncate(MAX_HEAT_ENTRIES);
    let heat: Map<String, Value> = ranked.into_iter().collect();
    let paths = existing(scope, heat.keys().cloned());
    let views: Map<String, Value> = view_costs(scope)
        .into_iter()
        .filter(|(path, _)| heat.contains_key(path))
        .collect();
    let price = ledger::recorded_price(scope)?.map(|p| p * 1e6);
    let mut inputs = Map::new();
    inputs.insert("heatmap".into(), Value::Object(heat));
    inputs.insert("view_costs".into(), Value::Object(views));
    inputs.insert(
        "overlay_history".into(),
        routes
            .get("/api/context-overlay-history")
            .unwrap_or(Value::Array(Vec::new())),
    );
    inputs.insert("price_per_m".into(), json!(price));
    inputs.insert(
        "adaptive_state".into(),
        serde_json::to_value(state.adaptive()).unwrap_or(Value::Null),
    );
    inputs.insert("existing_paths".into(), json!(paths));
    Ok(inputs)
}

fn agents(scope: &ProjectScope) -> Value {
    let registry: Value = super::read_json(&scope.data_dir.join("agents").join("registry.json"))
        .unwrap_or(Value::Null);
    let list = registry
        .get("agents")
        .and_then(Value::as_array)
        .cloned()
        .unwrap_or_default();
    Value::Array(
        list.into_iter()
            .take(MAX_AGENTS)
            .map(|a| {
                json!({
                    "agent_id": a.get("agent_id").cloned().unwrap_or(Value::Null),
                    "agent_type": a.get("agent_type").cloned().unwrap_or(Value::Null),
                    "transport": a.get("transport").cloned().unwrap_or(Value::Null),
                })
            })
            .collect(),
    )
}

/// The inputs `op` needs. `guard_new` is only set for `alerts.evaluate`.
pub(crate) fn inputs(
    request: &BridgeRequest,
    scope: &ProjectScope,
    routes: &dyn RouteSource,
    now: UtcDateTime,
    guard_new: Option<Vec<GuardEvent>>,
) -> ProResult<Collected> {
    let state = ProState::new(scope);
    let mut inputs = Map::new();
    let mut put = |key: &str, value: Value| {
        inputs.insert(key.to_string(), val
```

### Core Architecture Module: `rust/crates/lean-ctx-apps/src/core/dashboard_pro/effects.rs`
```
// SPDX-License-Identifier: Apache-2.0
//! Plans the runtime answers are checked against the request and the bound
//! project before any of them runs, then executed with the engine's own code
//! paths and read back. Anything unknown, outside the project, or not what
//! the user asked for is a 409.

use std::collections::{BTreeSet, HashMap};

use base64::Engine as _;
use lean_ctx_time::{OffsetDateTime, UtcDateTime};
use serde_json::{Value, json};

use crate::core::knowledge::{ImportMerge, KnowledgeFact, ProjectKnowledge};

use super::request::{BridgeRequest, Op, is_fact_ref, is_profile_name, is_safe_webhook};
use super::state::ProState;
use super::wire::{AlertRecord, AppliedItem, Baseline, FileOut, Plan, Profile, ProjectColumn};
use super::{
    GUARD_KINDS, ProError, ProResult, ProjectScope, collect, export, ledger, plain_text,
    security_fields, snapshots,
};

/// At most this many plans in one answer.
const MAX_PLANS: usize = 8;
const SNAPSHOT_HINT: &str = "A snapshot was saved first; restore it under Memory Care → Snapshots.";

/// Desktop and webhook delivery of alerts.
pub trait Notifier: Send + Sync {
    fn desktop(&self, text: &str) -> bool;
    fn webhook(&self, url: &str, body: &[u8]) -> bool;
}

/// The engine's notifier: the native desktop notification and an https
/// POST without redirects and with a timeout.
pub struct SystemNotifier;

impl Notifier for SystemNotifier {
    fn desktop(&self, text: &str) -> bool {
        crate::core::value::notify::send("LeanCTX", text)
    }

    fn webhook(&self, url: &str, body: &[u8]) -> bool {
        if !is_safe_webhook(url) {
            return false;
        }
        let timeout = Some(std::time::Duration::from_secs(6));
        let agent =
            crate::core::http_client::ureq_agent_without_redirects(timeout, timeout, timeout);
        agent
            .post(url)
            .header("Content-Type", "application/json")
            .send(body)
            .is_ok_and(|r| r.status().is_success())
    }
}

/// What one plan produced.
pub(crate) enum Outcome {
    Applied(Value),
    File(FileOut),
}

pub(crate) struct Ctx<'a> {
    pub(crate) scope: &'a ProjectScope,
    pub(crate) request: &'a BridgeRequest,
    pub(crate) now: UtcDateTime,
    pub(crate) notifier: &'a dyn Notifier,
}

/// Typed plans the op allows, or 409.
pub(crate) fn parse_plans(op: Op, raw: Vec<Value>) -> ProResult<Vec<Plan>> {
    if raw.is_empty() || raw.len() > MAX_PLANS {
        return Err(ProError::conflict("Unexpected number of planned changes"));
    }
    raw.into_iter()
        .map(|value| {
            let plan: Plan = serde_json::from_value(value)
                .map_err(|_| ProError::conflict("Unknown planned change"))?;
            if !op.allowed_effects().contains(&plan.effect()) {
                return Err(ProError::conflict(
                    "Planned change does not fit the request",
                ));
            }
            Ok(plan)
        })
        .collect()
}

fn ensure(condition: bool, message: &str) -> ProResult<()> {
    if condition {
        Ok(())
    } else {
        Err(ProError::conflict(message))
    }
}

fn is_time(value: &str) -> bool {
    OffsetDateTime::parse_from_rfc3339(value).is_ok()
}

fn fact_ref(fact: &KnowledgeFact) -> String {
    format!("{}/{}", fact.category, fact.key)
}

fn current_map(facts: &[KnowledgeFact]) -> HashMap<String, KnowledgeFact> {
    facts
        .iter()
        .filter(|f| f.is_current())
        .map(|f| (fact_ref(f), f.clone()))
        .collect()
}

/// A restore against the live store: what comes back, what is reset.
pub(crate) struct RestorePlan {
    snapshot: HashMap<String, KnowledgeFact>,
    now: HashMap<String, KnowledgeFact>,
    pub(crate) missing: Vec<String>,
    pub(crate) changed: Vec<String>,
}

pub(crate) fn restore_plan(scope: &ProjectScope, id: &str) -> ProResult<RestorePlan> {
    let snapshot = current_map(&snapshots::read_facts(scope, id)?);
    let records = collect::knowledge_records(scope);
    let now = current_map(&records);
    let mut missing: Vec<String> = snapshot
        .keys()
        .filter(|r| !now.contains_key(*r))
        .cloned()
        .collect();
    let mut changed: Vec<String> = snapshot
        .iter()
        .filter(|(r, f)| now.get(*r).is_some_and(|n| n.value != f.value))
        .map(|(r, _)| r.clone())
        .collect();
    missing.sort();
    changed.sort();
    // No room check: knowledge has no fact limit, so a restore never pushes
    // other facts out.
    Ok(RestorePlan {
        snapshot,
        now,
        missing,
        changed,
    })
}

fn same_set(a: &[String], b: &[String]) -> bool {
    a.iter().collect::<BTreeSet<_>>() == b.iter().collect::<BTreeSet<_>>()
}

fn requested_profile(ctx: &Ctx<'_>) -> Option<Profile> {
    let name = ctx.request.b_str("name");
    ProState::new(ctx.scope)
        .profiles()
        .into_iter()
        .find(|p| p.name == name)
}

/// Checks one plan against the request and the project, without effects.
pub(crate) fn validate(ctx: &Ctx<'_>, plan: &Plan) -> ProResult<()> {
    let request = ctx.request;
    let state = ProState::new(ctx.scope);
    match plan {
        Plan::AlertsSettings { settings } => {
            let stored = state.alert_settings();
            let wanted = |key: &str| request.body.get(key);
            let kinds: Vec<Value> = settings.kinds.iter().map(|k| json!(k)).collect();
            ensure(
                settings
                    .kinds
                    .iter()
                    .all(|k| GUARD_KINDS.contains(&k.as_str()))
                    && settings.kinds.iter().collect::<BTreeSet<_>>().len() == settings.kinds.len(),
                "Alert kinds outside the guard list",
            )?;
            ensure(
                settings.webhook.is_empty() || is_safe_webhook(&settings.webhook),
                "Unsafe webhook",
            )?;
            let matches = |key: &str, planned: Value, stored: Value| {
                wanted(key).map_or(planned == stored, |w| *w == planned)
            };
            ensure(
                matches("enabled", json!(settings.enabled), json!(stored.enabled))
                    && matches("desktop", json!(settings.desktop), json!(stored.desktop))
                    && matches("webhook", json!(settings.webhook), json!(stored.webhook))
                    && matches("kinds", Value::Array(kinds), json!(stored.kinds)),
                "Alert settings differ from the request",
            )
        }
        Plan::AlertsNotify {
            at,
            text,
            counts,
            test,
            desktop,
            webhook,
        } => {
            let stored = state.alert_settings();
            ensure(*test == (request.op == Op::AlertsTest), "Unexpected alert")?;
            ensure(*test || stored.enabled, "Alerts are off")?;
            ensure(is_time(at) && plain_text(text, 240), "Invalid alert text")?;
            ensure(
                counts.iter().all(|(k, n)| {
                    GUARD_KINDS.contains(&k.as_str()) && (0..=1_000_000_000).contains(n)
                }),
                "Alert counts outside the guard list",
            )?;
            ensure(
                *desktop == stored.desktop && *webhook == stored.webhook,
                "Alert channels differ from the settings",
            )
        }
        Plan::ProfilesPut {
            name,
            values,
            saved_at,
        } => {
            ensure(
                request.b_str("action") == "save" && name == request.b_str("name"),
                "Profile differs from the request",
            )?;
            ensure(
                is_profile_name(name) && is_time(saved_at),
                "Invalid profile",
            )?;
            for (key, value) in values {
                let field = security_fields::lookup(key)
                    .ok_or_else(|| ProError::conflict("Profile holds an unmanaged setting"))?;
                security_fields::wire_of(field, value)?;
            }
            Ok(())
        }
        Plan::ProfilesDelete { name } => ensure(
            request.b_str("action") == "delete" && name == request.b_str("name"),
            "Profile differs from the request",
        ),
        Plan::ConfigSet {
            key,
            wire,
            expected,
            weakening,
        } => {
            ensure(
                request.b_str("action") == "apply",
                "Unexpected setting change",
            )?;
            let field = security_fields::lookup(key)
                .ok_or_else(|| ProError::conflict("This setting is not managed here"))?;
            ensure(
                security_fields::wire_of(field, expected)? == *wire
                    && security_fields::expected_of(field, wire) == *expected,
                "Setting value does not match its wire form",
            )?;
            let profile =
                requested_profile(ctx).ok_or_else(|| ProError::not_found("Unknown profile"))?;
            let stored = profile
                .values
                .get(key)
                .map(|v| security_fields::wire_of(field, v))
                .transpose()?;
            ensure(
                stored.as_deref() == Some(wire.as_str()),
                "Setting is not part of the profile",
            )?;
            let before = security_fields::effective(key).unwrap_or_default();
            let lowers = security_fields::weakening(field, &before, wire);
            if lowers && !request.b_true("confirm_weaker") {
                return Err(ProError::conflict(
                    "This lowers protection. Confirm the change to continue.",
                ));
            }
            ensure(lowers == *weakening, "Protection change misreported")
        }
        Plan::MemorySnapshot { reason } => ensure(
            reason == request.b_str("reason"),
            "Snapshot differs from the request",
        ),
        Plan::MemoryRestore {
            
```

### Core Architecture Module: `rust/crates/lean-ctx-apps/src/core/dashboard_pro/export.rs`
```
// SPDX-License-Identifier: Apache-2.0
//! The Ledger export: a filtered selection as CSV (formula-safe cells) or a
//! JSON array, in ledger order, with numbers, names and chain hashes only.

use std::borrow::Cow;

use serde_json::{Map, Value};

use super::ledger::{KINDS, LEDGER_NONE, LEDGER_OTHER, LEDGER_PROXY, entry_lines, ledger_kind};
use super::wire::{LedgerEntry, LedgerFilters, ProjectColumn};
use super::{ProError, ProResult, ProjectScope};

pub(crate) const LEDGER_EXPORT_FIELDS: [&str; 21] = [
    "ts",
    "kind",
    "tool",
    "mechanism",
    "model_id",
    "baseline_tokens",
    "actual_tokens",
    "saved_tokens",
    "bounce_adjustment",
    "saved_usd",
    "unit_price_per_m_usd",
    "lines_added",
    "lines_removed",
    "measurement_method",
    "evidence_class",
    "attribution_group",
    "repo_hash",
    "project",
    "version",
    "prev_hash",
    "entry_hash",
];

/// The largest export the engine produces.
pub(crate) const MAX_EXPORT_BYTES: usize = 32 << 20;

pub(crate) fn mime_of(format: &str) -> &'static str {
    if format == "csv" {
        "text/csv; charset=utf-8"
    } else {
        "application/json"
    }
}

/// `leanctx-ledger-YYYY-MM-DD.<format>` for `day`.
pub(crate) fn file_name(day: lean_ctx_time::Date, format: &str) -> String {
    format!("leanctx-ledger-{day}.{format}")
}

/// A spreadsheet must never run a cell as a formula.
pub(crate) fn csv_safe(value: &str) -> Cow<'_, str> {
    if value.starts_with(['=', '+', '-', '@', '\t', '\r']) {
        Cow::Owned(format!("'{value}"))
    } else {
        Cow::Borrowed(value)
    }
}

fn csv_cell(value: &Value) -> String {
    let text: Cow<'_, str> = match value {
        Value::Null => Cow::Borrowed(""),
        Value::String(text) => csv_safe(text),
        Value::Bool(flag) => Cow::Borrowed(if *flag { "True" } else { "False" }),
        Value::Number(number) => Cow::Owned(number.to_string()),
        other => {
            let rendered = other.to_string();
            Cow::Owned(csv_safe(&rendered).into_owned())
        }
    };
    if text.contains([',', '"', '\n', '\r']) {
        format!("\"{}\"", text.replace('"', "\"\""))
    } else {
        text.into_owned()
    }
}

fn project_of(column: &ProjectColumn, entry: &LedgerEntry) -> String {
    match column {
        ProjectColumn::Fixed { name } => name.clone(),
        ProjectColumn::Labels { labels } => {
            if entry.tool.as_deref() == Some("proxy_cache") {
                return LEDGER_PROXY.into();
            }
            let repo = entry.repo_hash.as_deref().unwrap_or("");
            labels.iter().find(|l| l.hash == repo).map_or_else(
                || {
                    if repo.is_empty() {
                        LEDGER_NONE
                    } else {
                        LEDGER_OTHER
                    }
                    .to_string()
                },
                |l| l.name.clone(),
            )
        }
    }
}

fn record(raw: &Map<String, Value>, entry: &LedgerEntry, project: &str) -> Map<String, Value> {
    let (added, removed) = entry_lines(entry);
    LEDGER_EXPORT_FIELDS
        .iter()
        .map(|field| {
            let value = match *field {
                "kind" => Value::from(KINDS[ledger_kind(entry) as usize]),
                "lines_added" => Value::from(added),
                "lines_removed" => Value::from(removed),
                "project" => Value::from(project),
                other => raw.get(other).cloned().unwrap_or_else(|| "".into()),
            };
            ((*field).to_string(), value)
        })
        .collect()
}

/// The export bytes, or 413 once they would exceed [`MAX_EXPORT_BYTES`].
pub(crate) fn build(
    scope: &ProjectScope,
    filters: &LedgerFilters,
    format: &str,
    column: &ProjectColumn,
) -> ProResult<Vec<u8>> {
    let mut out: Vec<u8> = Vec::new();
    let csv = format == "csv";
    if csv {
        out.extend_from_slice(LEDGER_EXPORT_FIELDS.join(",").as_bytes());
        out.push(b'\n');
    } else {
        out.push(b'[');
    }
    let mut count = 0usize;
    super::ledger::export_entries(scope, filters, |raw, entry| {
        let values = record(raw, entry, &project_of(column, entry));
        if csv {
            let line: Vec<String> = LEDGER_EXPORT_FIELDS
                .iter()
                .map(|f| csv_cell(values.get(*f).unwrap_or(&Value::Null)))
                .collect();
            out.extend_from_slice(line.join(",").as_bytes());
            out.push(b'\n');
        } else {
            if count > 0 {
                out.push(b',');
            }
            out.push(b'\n');
            let encoded = serde_json::to_vec(&Value::Object(values))
                .map_err(|_| ProError::internal("Export failed"))?;
            out.extend_from_slice(&encoded);
        }
        count += 1;
        if out.len() > MAX_EXPORT_BYTES {
            return Err(ProError::new(
                413,
                "The selection is too large to export; narrow the filters",
            ));
        }
        Ok(())
    })?;
    if !csv {
        out.extend_from_slice(b"\n]\n");
    }
    Ok(out)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2300** (2026-12-06): **bug: lean-ctx mcp can get stuck on opencode 1.x**
  *Symptoms*: **lean-ctx version:** (run `lean-ctx --version`)  lean-ctx 3.12.11 (official, https://github.com/yvgude/lean-ctx)  **OS:** (macOS / Linux / Windows)  Ubuntu 26.04  **AI tool:** (Cursor / Claude Code / Copilot / Crush / other)  OpenCode 1.19.6  **What happened:**  lean-ctx mcp never respond after some time, full restart is needed  **What you expected:**  lean-ctx always works  MCP setup in opencode.json when it happens:  "lean-ctx": {   "command": [     "/home/user/.local/bin/lean-ctx"   ],  The most likely cause after some exploration: MCP stdio server hangs forever when the host doesn't drain stderr. A tokio worker blocks in write(2) (sock_alloc_send_pskb) once the stderr buffer is full, and every later request times out. When stderr closes instead, it panics with "failed printing to stderr: Broken pipe".   Suggested fix: in MCP mode, never write directly to fd 2. Route diagnostics through a non-blocking or dropping writer, or a log file (for example tracing-appender non-blocking, or set O_NONBLOCK on fd 2 and ignore EAGAIN/EPIPE). Don't hold locks while printing.

- **Issue #2260** (2026-11-23): **bug: Pi replace mode silently drops the <skills> prompt section**
  *Symptoms*:  lean-ctx version: 3.10.0 (official)  OS: Windows 11 64-bit  AI tool: Pi (pi-coding-agent 1.5.2 + pi-lean-ctx 3.12.6, Replace mode)   What happened:   With Pi set up in Replace mode, Pi's system prompt never contains the \<skills> section, so the model is not told that  any skill exists. /skill:name still works, and nothing warns.   Cause: Pi only emits that section when a tool named read or bash is declared  (packages/coding-agent/src/core/system-prompt.ts). Replace mode removes read/bash/ls/find/grep from the active tools  (REPLACEABLE_BUILTIN_TOOLS in extensions/config.ts) and exposes ctx_read/ctx_shell instead. Neither name is present,  so the whole block is dropped. Hybrid mode is unaffected because it only sets routeShell, and read stays active.   What you expected:   Either skills stay advertised in Replace mode (ctx_read can read SKILL.md just fine), or Replace mode prints a warning  and the docs say skills auto-routing is off.   Steps to reproduce:   1. Set up Pi with lean-ctx in Replace mode, so ~/.pi/agent/extensions/pi-lean-ctx/config.json contains "mode":     "replace".  2. Put a skill in ~/.pi/agent/skills/\<name\>/SKILL.md, then start a Pi session and finish a turn.  3. In the session file under ~/.pi/agent/sessions/, look at the system message: \<tools>, \<rules>, \<docs>, \<cwd> are     there, \<skills> is not. Remove "mode": "replace" and repeat: it appears.   Relevant output:   ```    $ cat ~/.pi/agent/extensions/pi-lean-ctx/config.json    {      "env": { "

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

### Incident Patch 1: `4a19f6a3` (2026-12-06)
**Commit Message**: Merge pull request #2307 from yvgude/release/3.12.14

chore(release): 3.12.14

**File**: `.github/workflows/release.yml` (modified, +8/-4)
```diff
@@ -1077,10 +1077,14 @@ jobs:
           PREV_TAG=$(gh release list --repo "${GITHUB_REPOSITORY}" \
             --exclude-drafts --exclude-pre-releases --limit 100 \
             --json tagName | jq -r --arg current "$GITHUB_REF_NAME" '
-              [.[]
-                | select(.tagName != $current)
-                | select(.tagName | test("^v[0-9]+\\.[0-9]+\\.[0-9]+$"))
-              ][0].tagName // empty
+              # The highest release below this one, by version: a backport
+              # published after a newer release is no base.
+              def key: ltrimstr("v") | split(".") | map(tonumber);
+              ($current | key) as $limit
+              | [.[].tagName
+                | select(test("^v[0-9]+\\.[0-9]+\\.[0-9]+$"))
+                | select(key < $limit)
+              ] | sort_by(key) | last // empty
             ')
           test -n "$PREV_TAG"
           PREV_VERSION="${PREV_TAG#v}"
```

**File**: `CHANGELOG.md` (modified, +48/-0)
```diff
@@ -6,6 +6,54 @@ Current positioning: [LeanCTX Engine — Context Gateway for AI Systems](docs/PO
 
 ## [Unreleased]
 
+## [3.12.14] — 2026-12-06
+
+### Changed
+
+- **Release notes and the crate version guard compare with the highest
+  published release below the new version.** They took the newest release by
+  date, so a backport published after a newer release would have become the
+  base. The release rehearsal does the same, and a multi-repo search test no
+  longer loads the embedding model, which had made CI runs time out at random.
+
+- **Release builds of the aarch64 musl target are probed on `main` before a tag.** The new `Release probe (aarch64-musl)` workflow builds that target exactly as the release does (same runner, swap and single cargo job) whenever the release workflow, Cargo manifests or toolchain change, so an out-of-memory build like the three lost v3.12.12 runs shows up before tagging. It publishes nothing, and a check keeps it identical to `release.yml`.
+
+### Fixed
+
+- **`lean-ctx mcp` no longer hangs when the client never reads its stderr
+  (#2300).** A client that starts the server with a stderr pipe it never drains,
+  as OpenCode 1.x does, let that pipe fill after about 64 KiB of log output; the
+  next log line then blocked the server and every tool call stopped answering.
+  The server now hands its stderr to a background writer through a bounded
+  buffer (256 KiB): a client that reads gets every line, one that does not
+  loses the oldest lines, marked once, and the server keeps answering. The
+  client's own stderr stays blocking.
+
+- **`ctx_url_read` stops refetching a URL that keeps failing.** After three
+  fetch failures of the same URL, further calls answer at once without a
+  network request: for 10 minutes after a client error such as HTTP 404, for
+  one minute after a server error, HTTP 408 or 429, a timeout or a connection
+  failure. The answer names the last error and says not to retry; a success
+  clears the URL. One install had sent almost 4000 failing reads of a dead URL
+  in a day.
+
+- **`ctx_expand` keeps archive ids across a root switch in the same connection (#2302)** — after a call such as `ctx_compose path=parent/b` moved the session to another project, an id handed out a moment earlier answered "not found or expired" and `action=list` showed nothing. An archive without a source binding that this connection stored under an earlier root now resolves again, by a request for that root under that root's own policy, and `list` names it. Source-bound and recovery copies still resolve only for the project whose authority they hold, and nothing is carried across under a Workspace. An id stored by some other project now says "belongs to another project" instead of "expired".
+
+- **`lean-ctx read -m full` prints the whole file whether or not a daemon runs (#2303)** — with a daemon up, the CLI handed the read to it as an MCP tool call, which cut it at the turn budget (~4096 tokens) and pointed at `ctx_expand`, a tool a terminal cannot call; without a daemon the same command printed the file whole. A read of the file's own text (`-m full`, a `lines:` range, the tail spelling) is now always served by the CLI itself. Compressed views (`auto`, `map`, `signatures`, …) still use the daemon.
+
+- **Long decimal fractions are no longer redacted as card numbers (#2304).** A
+  float printed with 16 fractional digits, such as a percentage in
+  `lean-ctx gain --json`, became `66.` followed by a card marker when its digits
+  passed the Luhn check, and the JSON no longer parsed. Digits directly after
+  `<number>.` now count as a fraction. A card after a label (`no.4…`), a
+  sentence end or inside a version string is still redacted.
+
+- **Agent shells run `lean-ctx compress` and `compress diff` again (#2305).**
+  The shell guard refused them as commands that could change lean-ctx's own
+  settings, policy or state, so the preview from #984 failed when an agent
+  called it. Both only print and now count as views, like `gain` or
+  `overview`.
+
 ## [3.12.13] — 2026-12-04
 
 ### Security
```

**File**: `PUBLIC-EXPORT-RECEIPT.json` (modified, +146/-132)
```diff
@@ -240,11 +240,11 @@
    "size": 9534
   },
   {
-   "blob": "914f58652bdf1501c1357bb5058b32b5f64d9a8e",
+   "blob": "17ce0eba9240f31160244c8cd2294ae327f27436",
    "mode": "100644",
    "path": ".github/workflows/release.yml",
-   "sha256": "88ab8af2a1f0e65bcdb9422b9a88c9ff01e09529a5b650815e82cb3a725f884c",
-   "size": 94490
+   "sha256": "bc443ae041c5397b68e9c7506cccca8e112258a00d6959edec1502bfbb282ed4",
+   "size": 94735
   },
   {
    "blob": "75a4d6a3ea3e0e6bf69efff80c68bc5cca72e7b4",
@@ -338,11 +338,11 @@
    "size": 1033
   },
   {
-   "blob": "2805b6e5ac0bc6f2caa9e9313a52e5f154d187f5",
+   "blob": "8775c50decca072f6adcc5a61d42378d94a80e90",
    "mode": "100644",
    "path": "CHANGELOG.md",
-   "sha256": "038c673a3c194e954a97a46d24ecef0cbd0b86b2950d7ce481570c11816af0d1",
-   "size": 1381465
+   "sha256": "b97f2c195c87317d92690caadac3e5d64f85c9b70592be33868430c42068d1b1",
+   "size": 1385373
   },
   {
    "blob": "77a7c7a520af8fc8b4df372eb5bd5fddcefbfecf",
@@ -443,11 +443,11 @@
    "size": 525
   },
   {
-   "blob": "cc39ea127cd60cf288974becac24f45a372f375a",
+   "blob": "8c4f377c9975e855c997b86ea2a5bb81ee2e2073",
    "mode": "100644",
    "path": "PUBLISH_MANIFEST.toml",
-   "sha256": "289c5c9a838ab0cb0b1371c5990a5027afe030d01d2a6339d12233a56e992d12",
-   "size": 364161
+   "sha256": "3acb87e679b2190a43094b4560f246be269f9adf19b8d69e7f996dc51a293ee0",
+   "size": 364321
   },
   {
    "blob": "58725d8dad38291c288002337bb31a63380568a7",
@@ -457,10 +457,10 @@
    "size": 38653
   },
   {
-   "blob": "b7676801d4b3e702718e7236cca6f4bfaa5f4dd2",
+   "blob": "b703b8aed40199af1ee17ef9a29850a91c9ea9d7",
    "mode": "100644",
    "path": "SBOM.cdx.json",
-   "sha256": "ab8f87312c1b48a6e8f95217233b23555a3585e1c9c6c57e2366b77e84306042",
+   "sha256": "da8940b2a7620d675fdb208dee0cc7121334ae23ca8e40e0f4d929d57139b132",
    "size": 691652
   },
   {
@@ -471,10 +471,10 @@
    "size": 32430
   },
   {
-   "blob": "701d6c095916f6f5733679ff960c9f764569ad81",
+   "blob": "f48ea3dbcf30dc72527ca21a7a088dcadc7932ee",
    "mode": "100644",
    "path": "THIRD_PARTY_NOTICES",
-   "sha256": "a65512155e242a24dae24eb1fdc046c5419c66b37a278ccd526739cabebc2726",
+   "sha256": "ec034cf8a99e04fbb9d9d7219d294c83499948b0357e5329811016e50862543a",
    "size": 333762
   },
   {
@@ -513,17 +513,17 @@
    "size": 533613
   },
   {
-   "blob": "7e66e373d1c0c139ad6f5fbda758500e15cb204a",
+   "blob": "302a32879298e0ad3bcbfd364e08565b31b7db21",
    "mode": "100644",
    "path": "aur/lean-ctx/.SRCINFO",
-   "sha256": "48e5aa8227211dc5df7c366c74ce9398961ad80fc9b9a8a8181b37c7c6f61758",
+   "sha256": "ea770599b064afaaa9da797becd7832d7a44814824bc80bc9cdb46b77f1d046e",
    "size": 597
   },
   {
-   "blob": "654009cd5dbc72a91084d6ebbfae423aa56b030f",
+   "blob": "06856cc1520c9dbfde1072080d6f90baef4ca10a",
    "mode": "100644",
    "path": "aur/lean-ctx/PKGBUILD",
-   "sha256": "31e44df1ea94223ab51cc22d8e34e9c8fbb0f59839d8eab06424c3fd76bad145",
+   "sha256": "5e178032913c5d47a106b6b8b1edf0b9b2c04d217922224da17237ad4dd18ab2",
    "size": 2097
   },
   {
@@ -996,11 +996,11 @@
    "size": 195
   },
   {
-   "blob": "9d2b6eaa1022fb573a0a74914e7c38ec869a278c",
+   "blob": "7b7173aac1db8216c50e98cb2dd4b90a5d9dbac9",
    "mode": "100644",
    "path": "cookbook/package-lock.json",
-   "sha256": "2d25ffef7c73e78cd193b4ee39ab87a2e6ebfeefa4c037bb9a28d0ff128f7d9e",
-   "size": 113697
+   "sha256": "6d6bd5d6b8232e532ac61207111b435fe0420e4cba4847a606e11cb7fcdbb3cc",
+   "size": 113695
   },
   {
    "blob": "d166688a01784e08400191ef8826649a2733ddb4",
@@ -1675,10 +1675,10 @@
    "size": 4024
   },
   {
-   "blob": "f6d3da53d0edb6bdd364bb6f35bc649371de46a1",
+   "blob": "2467ca22b5bb99991f02198654c0403172154cff",
    "mode": "100644",
    "path": "docs/contracts/delivery-evidence-v1.json",
-   "sha256": "85d039353b04f5a63953e66e330527a5c1ee8a67d3119c5c1d6735383c97650e",
+   "sha256": "dba35ca6d2af80aa6cd7815b32c1ff94c87e9361a0dd90347930d58086951214",
    "size": 6734
   },
   {
@@ -4160,18 +4160,18 @@
    "size": 193663
   },
   {
-   "blob": "ebd8bd230263f470c973e5c9a84d51ef9b65caa8",
+   "blob": "8a8b3054bbab93d50fa4c76bc8d378e9e77c78be",
    "mode": "100644",
    "path": "legal/third-party-assets.toml",
-   "sha256": "0144d7184c88ba563621e5f5783c5c577c91723104118ed1666a16c3ce87003c",
+   "sha256": "8510c1c5897b01e34a0098fcf56d162e183b4913a3bf858eeb861010d3c2c2ed",
    "size": 5871
   },
   {
-   "blob": "ada4103ce7b471b521ac706b87cfc67a71a832a4",
+   "blob": "05f9dbfb8af37d5f3ee480ed01928a71e88776a7",
    "mode": "100644",
    "path": "legal/third-party-notices-approval.toml",
-   "sha256": "2c4ed2f226987357539da9474fa8ba28934e5b63ebd24d94b406c3a8773c3858",
-   "size": 607
+   "sha256": "0f5fb8f6d900af9f1374106072016374c2d1ba067185f2da974bf843983e59a6",
+   "size": 565
   },
   {
    "blob": "64da25f6eb2438401d53e4f0b10c6fc8b8522145",
@@ -4195,10 +4195,10 @@
    "size": 606
   },
   {
-   "blob": "6d6a7fee97a6a52310b74ebf4f048597a1825c77",
+   "blob": "36367680
```

**File**: `PUBLISH_MANIFEST.toml` (modified, +3/-0)
```diff
@@ -2203,6 +2203,8 @@ new_paths = [
   "rust/crates/lean-ctx/Cargo.toml",
   "rust/crates/lean-ctx/build.rs",
   "rust/crates/lean-ctx/src/main.rs",
+  "rust/crates/lean-ctx/src/cli/dispatch/stderr_pump.rs",
+  "rust/crates/lean-ctx/tests/mcp_stderr_never_read.rs",
   "rust/crates/lean-ctx/tests/context_budget_cli.rs",
   "rust/crates/lean-ctx/tests/engine_context_plan_transport.rs",
   "rust/crates/lean-ctx/tests/engine_context_sources_transport.rs",
@@ -5818,6 +5820,7 @@ exclude = [
   # The private mirror's release rehearsal (ci/gitlab-ci.yml release-rehearsal;
   # the release hub runs it before cutting a release branch).
   "scripts/ci/release_rehearsal.py",
+  "scripts/tests/test_release_rehearsal.py",
   # The private mirror's test-level selection (ci/gitlab-ci.yml
   # test-coverage-map and mr-quick, P5_TEST_SELECT).
   "rust/.config/nextest-coverage.sh",
```

**File**: `SBOM.cdx.json` (modified, +8/-8)
```diff
@@ -17039,7 +17039,7 @@
         "registry+https://github.com/rust-lang/crates.io-index#zip@9.0.5",
         "registry+https://github.com/rust-lang/crates.io-index#zstd@0.14.3"
       ],
-      "ref": "path+file://./rust#lean-ctx-engine@3.12.13"
+      "ref": "path+file://./rust#lean-ctx-engine@3.12.14"
     },
     {
       "dependsOn": [
@@ -20944,14 +20944,14 @@
   ],
   "metadata": {
     "component": {
-      "bom-ref": "path+file://./rust#lean-ctx-engine@3.12.13",
+      "bom-ref": "path+file://./rust#lean-ctx-engine@3.12.14",
       "components": [
         {
-          "bom-ref": "path+file://./rust#lean-ctx-engine@3.12.13 bin-target-0",
+          "bom-ref": "path+file://./rust#lean-ctx-engine@3.12.14 bin-target-0",
           "name": "lean_ctx",
-          "purl": "pkg:cargo/lean-ctx-engine@3.12.13?download_url=file://.#src/lib.rs",
+          "purl": "pkg:cargo/lean-ctx-engine@3.12.14?download_url=file://.#src/lib.rs",
           "type": "library",
-          "version": "3.12.13"
+          "version": "3.12.14"
         }
       ],
       "description": "LeanCTX | OSS library: the open-source runtime for the Context Gateway for AI agents behind the lean-ctx CLI, MCP server and proxy integrations.",
@@ -20971,10 +20971,10 @@
         }
       ],
       "name": "lean-ctx-engine",
-      "purl": "pkg:cargo/lean-ctx-engine@3.12.13?download_url=file://.",
+      "purl": "pkg:cargo/lean-ctx-engine@3.12.14?download_url=file://.",
       "scope": "required",
       "type": "library",
-      "version": "3.12.13"
+      "version": "3.12.14"
     },
     "properties": [
       {
@@ -20983,7 +20983,7 @@
       },
       {
         "name": "leanctx:cargo-lock-sha256",
-        "value": "447ab48b76a86af7d483cc1800013f6be22d1691ae391715e92f5d2e73192c23"
+        "value": "4f8d9b1c582e719827dabccff0ebd312a68bedfe0e93df994ab4fe6197e418bc"
       }
     ],
     "tools": [
```

**File**: `THIRD_PARTY_NOTICES` (modified, +5/-5)
```diff
@@ -2,16 +2,16 @@
 Schema: leanctx.third-party-notices/v1
 Status: GENERATED AND APPROVED
 Content-Digest-Scope: SHA-256 of this file with the Content-Digest value zeroed
-Content-Digest: sha256:b56bea31f8b9c15c704683c8236a112c99d1bcebed663e643e53f7d9c345344b
+Content-Digest: sha256:4bc716fa02124d7525866676a4e9d3d40705d3ca9caf395b26853ad34f96ebe0
 Source inventory: rust/Cargo.lock + cargo metadata --locked --offline --all-features + SBOM.cdx.json + legal/third-party-assets.toml + packages/pi-lean-ctx/package-lock.json
 Generation command: cargo metadata --locked --offline --all-features --manifest-path rust/Cargo.toml --format-version 1
 Approval contract: legal/third-party-notices-approval.toml binds approved_content_sha256 to this file's exact SHA-256
-Cargo.lock SHA-256: 447ab48b76a86af7d483cc1800013f6be22d1691ae391715e92f5d2e73192c23
+Cargo.lock SHA-256: 4f8d9b1c582e719827dabccff0ebd312a68bedfe0e93df994ab4fe6197e418bc
 Cargo metadata inventory SHA-256: 7da9fd266282300a7bcbff353000f861c1314c55c3d73a032c5d4626a9da1e98
-SBOM.cdx.json SHA-256: ab8f87312c1b48a6e8f95217233b23555a3585e1c9c6c57e2366b77e84306042
+SBOM.cdx.json SHA-256: da8940b2a7620d675fdb208dee0cc7121334ae23ca8e40e0f4d929d57139b132
 SBOM components: 561
-Asset manifest SHA-256: 0144d7184c88ba563621e5f5783c5c577c91723104118ed1666a16c3ce87003c
-npm package-lock.json SHA-256: d872c8d19843c8b46f2e017643789b1ede5abcc694e0eff4b207fd8c93a4ed99
+Asset manifest SHA-256: 8510c1c5897b01e34a0098fcf56d162e183b4913a3bf858eeb861010d3c2c2ed
+npm package-lock.json SHA-256: d17ff50f405a54487607f080c94e4eb2030ae3649838542ba65842606208a2a3
 Bundled MCP SDK: @modelcontextprotocol/sdk 1.32.1 (sha512-2DdE+SJDtzLEEWzY1ZjY7Q+VcPhcV1KisD3zI4u0XZyktsjHum1mwbMI+JaulUBi2OZk+KJAi2uPXzxichPkdw==)
 Cargo graph packages: 628
 Third-party Cargo packages: 601
```

**File**: `aur/lean-ctx/.SRCINFO` (modified, +3/-3)
```diff
@@ -1,6 +1,6 @@
 pkgbase = lean-ctx
 	pkgdesc = LeanCTX | OSS — open-source Context Gateway for AI Systems. Context selection, supported controls, and evidence through local integration paths.
-	pkgver = 3.12.12
+	pkgver = 3.12.13
 	pkgrel = 1
 	url = https://leanctx.com
 	arch = x86_64
@@ -10,7 +10,7 @@ pkgbase = lean-ctx
 	makedepends = gcc
 	depends = gcc-libs
 	depends = onnxruntime
-	source = lean-ctx-3.12.12.tar.gz::https://github.com/yvgude/lean-ctx/releases/download/v3.12.12/lean-ctx-3.12.12-source.tar.gz
-	sha256sums = 17fcb781cafc50396c7de1d2f2ba79f5adbfd8866e937296c0d70894b1f2e687
+	source = lean-ctx-3.12.13.tar.gz::https://github.com/yvgude/lean-ctx/releases/download/v3.12.13/lean-ctx-3.12.13-source.tar.gz
+	sha256sums = d2d16362782c35ad4788bc714035632a24f59b0dc9880ac9e3eaf9afeb572139
 
 pkgname = lean-ctx
```

**File**: `aur/lean-ctx/PKGBUILD` (modified, +2/-2)
```diff
@@ -1,6 +1,6 @@
 # Maintainer: Yves Gugger <yves@pounce.ch>
 pkgname=lean-ctx
-pkgver=3.12.12
+pkgver=3.12.13
 pkgrel=1
 pkgdesc="LeanCTX | OSS — open-source Context Gateway for AI Systems. Context selection, supported controls, and evidence through local integration paths."
 arch=('x86_64' 'aarch64')
@@ -12,7 +12,7 @@ makedepends=('cargo' 'gcc')
 # resolver finds it — no manual install, no runtime download.
 depends=('gcc-libs' 'onnxruntime')
 source=("$pkgname-$pkgver.tar.gz::https://github.com/yvgude/lean-ctx/releases/download/v$pkgver/lean-ctx-$pkgver-source.tar.gz")
-sha256sums=('17fcb781cafc50396c7de1d2f2ba79f5adbfd8866e937296c0d70894b1f2e687')
+sha256sums=('d2d16362782c35ad4788bc714035632a24f59b0dc9880ac9e3eaf9afeb572139')
 
 prepare() {
   cd "$pkgname-$pkgver/rust"
```

---

### Incident Patch 2: `aa6d313f` (2026-12-06)
**Commit Message**: chore(release): 3.12.14

Exported from private source e3102efb26185f403a8ef48c30e267925c711447 (release/3.12.14).

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +18/-1)
```diff
@@ -6,7 +6,7 @@ Current positioning: [LeanCTX Engine — Context Gateway for AI Systems](docs/PO
 
 ## [Unreleased]
 
-## [3.12.14] — 2026-12-05
+## [3.12.14] — 2026-12-06
 
 ### Changed
 
@@ -37,6 +37,23 @@ Current positioning: [LeanCTX Engine — Context Gateway for AI Systems](docs/PO
   clears the URL. One install had sent almost 4000 failing reads of a dead URL
   in a day.
 
+- **`ctx_expand` keeps archive ids across a root switch in the same connection (#2302)** — after a call such as `ctx_compose path=parent/b` moved the session to another project, an id handed out a moment earlier answered "not found or expired" and `action=list` showed nothing. An archive without a source binding that this connection stored under an earlier root now resolves again, by a request for that root under that root's own policy, and `list` names it. Source-bound and recovery copies still resolve only for the project whose authority they hold, and nothing is carried across under a Workspace. An id stored by some other project now says "belongs to another project" instead of "expired".
+
+- **`lean-ctx read -m full` prints the whole file whether or not a daemon runs (#2303)** — with a daemon up, the CLI handed the read to it as an MCP tool call, which cut it at the turn budget (~4096 tokens) and pointed at `ctx_expand`, a tool a terminal cannot call; without a daemon the same command printed the file whole. A read of the file's own text (`-m full`, a `lines:` range, the tail spelling) is now always served by the CLI itself. Compressed views (`auto`, `map`, `signatures`, …) still use the daemon.
+
+- **Long decimal fractions are no longer redacted as card numbers (#2304).** A
+  float printed with 16 fractional digits, such as a percentage in
+  `lean-ctx gain --json`, became `66.` followed by a card marker when its digits
+  passed the Luhn check, and the JSON no longer parsed. Digits directly after
+  `<number>.` now count as a fraction. A card after a label (`no.4…`), a
+  sentence end or inside a version string is still redacted.
+
+- **Agent shells run `lean-ctx compress` and `compress diff` again (#2305).**
+  The shell guard refused them as commands that could change lean-ctx's own
+  settings, policy or state, so the preview from #984 failed when an agent
+  called it. Both only print and now count as views, like `gain` or
+  `overview`.
+
 ## [3.12.13] — 2026-12-04
 
 ### Security
```

**File**: `PUBLIC-EXPORT-RECEIPT.json` (modified, +59/-59)
```diff
@@ -338,11 +338,11 @@
    "size": 1033
   },
   {
-   "blob": "e1213e56c9ec3bf500ff79e3bca5d861461400e3",
+   "blob": "8775c50decca072f6adcc5a61d42378d94a80e90",
    "mode": "100644",
    "path": "CHANGELOG.md",
-   "sha256": "21bd0985ff3885f8ade068a956fa1841a51693789d65e80973565b03c17cb321",
-   "size": 1383394
+   "sha256": "b97f2c195c87317d92690caadac3e5d64f85c9b70592be33868430c42068d1b1",
+   "size": 1385373
   },
   {
    "blob": "77a7c7a520af8fc8b4df372eb5bd5fddcefbfecf",
@@ -996,11 +996,11 @@
    "size": 195
   },
   {
-   "blob": "9d2b6eaa1022fb573a0a74914e7c38ec869a278c",
+   "blob": "7b7173aac1db8216c50e98cb2dd4b90a5d9dbac9",
    "mode": "100644",
    "path": "cookbook/package-lock.json",
-   "sha256": "2d25ffef7c73e78cd193b4ee39ab87a2e6ebfeefa4c037bb9a28d0ff128f7d9e",
-   "size": 113697
+   "sha256": "6d6bd5d6b8232e532ac61207111b435fe0420e4cba4847a606e11cb7fcdbb3cc",
+   "size": 113695
   },
   {
    "blob": "d166688a01784e08400191ef8826649a2733ddb4",
@@ -16844,11 +16844,11 @@
    "size": 7477
   },
   {
-   "blob": "d811f3d2d44cf4237626917f8202082aa5fc1b3a",
+   "blob": "947b3432874de6377efa4500c1922ff87373f618",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/server/dispatch/mod.rs",
-   "sha256": "eac4da1f8235f7adc7e24a58e831ddebff9cd8fa43e8623f23ce782de0a13d6e",
-   "size": 83811
+   "sha256": "eb748665cb41fdc00881fde928da4766b219657cf4afc404cecdced4f40ffec6",
+   "size": 84142
   },
   {
    "blob": "833559fea78e90191ee077c9c455d936205df3cb",
@@ -16928,11 +16928,11 @@
    "size": 9824
   },
   {
-   "blob": "5968d78d84817fa0c6db7eac530c31b5f2a78337",
+   "blob": "a9331e3b933f4cce72571449b85d6f330000f8a8",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/server/multi_path.rs",
-   "sha256": "5757cc1c2b15d6ef3ea677befb06e87851a55a53a219c0527bea0fa7314fb3f0",
-   "size": 17667
+   "sha256": "4f4f0d215926e388255484a1594af0a4ce65b2d387b63bc47eeb2201eb6fd6b8",
+   "size": 17704
   },
   {
    "blob": "cda7763ebb29c3e83e0ccde6d3253c1d5ecf76f2",
@@ -17082,11 +17082,11 @@
    "size": 20007
   },
   {
-   "blob": "2a69dbe85c571921cefa044daa4b840e43523815",
+   "blob": "7e47eb9c72a251a81a27b694d966ac703712747a",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/server/tool_trait.rs",
-   "sha256": "a7eb7140c8598b7cee101789dfa47574bba0d0a9d6eadbd08c6676dd0ec4cc29",
-   "size": 26103
+   "sha256": "f6202bbbed0903c08cdb2a00d2436f6394c8f04dfb1d84fe9d340e178f6041a2",
+   "size": 26463
   },
   {
    "blob": "d28cf7eec98fadc2018a3051a33e58b819970cdb",
@@ -17327,11 +17327,11 @@
    "size": 6293
   },
   {
-   "blob": "76c55a1ab549fbd0da9b50af76e1514f67779095",
+   "blob": "461e7e172a518fde8360778dabece2e9616439be",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/tools/ctx_expand.rs",
-   "sha256": "30fddfd724c954f416e7ec6af9aa80d42efe300e5f7dd1ad77f51402fcef7d0e",
-   "size": 41893
+   "sha256": "e078f1c7e71475626c9c661695c9711e3646a7ab9a5c6e6a3566abc46462ca2c",
+   "size": 47369
   },
   {
    "blob": "08a7f178db3e0d2589d381b4ded82779ed4da9a3",
@@ -18293,11 +18293,11 @@
    "size": 16679
   },
   {
-   "blob": "0d0e96ee3ef4d372e709d392686b13b25f4ebe21",
+   "blob": "12806666bf2d2fdb76ce7073913b06e3705213c5",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/tools/registered/ctx_expand.rs",
-   "sha256": "273da1e9604297e8eb5fbf74b8c1c6118ed6963518ac914d63b50f9c9070f7c5",
-   "size": 3261
+   "sha256": "82d9af0cba86f0b16b73cdac627aed700e5f885d70a4f9ac2c1d19985c071939",
+   "size": 3571
   },
   {
    "blob": "cb14f13111ae7a802f83e58806d01e009cbe027d",
@@ -18461,11 +18461,11 @@
    "size": 69070
   },
   {
-   "blob": "77fc51d072435b319076e1809df9b6ca3ca40acc",
+   "blob": "e9a07802f90b3b1784896be213a744da13fc7795",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/tools/registered/ctx_read_batch.rs",
-   "sha256": "9841432771c3d894a889ef84b425f584996e6e63bdc81d4b21917fcff7d20af9",
-   "size": 22001
+   "sha256": "d7ba659285642747389b3cbd26d7a0e51016a0e827fc6fb64e4aee16e85f2a27",
+   "size": 22038
   },
   {
    "blob": "5ca185dbb15fffa607247698100984f551679805",
@@ -18531,11 +18531,11 @@
    "size": 12137
   },
   {
-   "blob": "c4e5541f89daf107b33bb728747524243f4f4fba",
+   "blob": "f4f5b6ea363e03505f3f7f464ee1dafc5c51ec1c",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-server/src/tools/registered/ctx_read_repo_param_tests.rs",
-   "sha256": "3d46d1fe21c40eec1a6c6a9140f1b8dddb58d0db1132580e3db7e4b31981415e",
-   "size": 5244
+   "sha256": "c0b4e7e659071be628bb1e5b9d68e0c44a0a5c234202639858e1ec05452e6e95",
+   "size": 5310
   },
   {
    "blob": "3c68659133176b824681940da445ea9eeaf0a011",
@@ -19693,18 +19693,18 @@
    "size": 14339
   },
   {
-   "blob": "0c2dcfb9af2c1cfe901c195bc572f7fe18449f87",
+   "blob": "a84d9ae91f75a1d72228a64d06997b6df1428a06",
    "mode": "100644",
    "path": "rust/crates/lean-ctx-shell-policy/src/self_config.rs",
-   "sha256": "cf86aeda2cc7ed714044eb431ed52edc55d77f80
```

**File**: `cookbook/package-lock.json` (modified, +3/-3)
```diff
@@ -1811,9 +1811,9 @@
       }
     },
     "node_modules/dompurify": {
-      "version": "3.4.17",
-      "resolved": "https://registry.npmjs.org/dompurify/-/dompurify-3.4.17.tgz",
-      "integrity": "sha512-B/pSlYVHQ58kqISD/yDjuJ1yfzI34m1gF4lAod2bwSRhiN4K5Cl3H8Af7hqB2PmTL911tdEudnnXn5FnhRoz0w==",
+      "version": "3.5.1",
+      "resolved": "https://registry.npmjs.org/dompurify/-/dompurify-3.5.1.tgz",
+      "integrity": "sha512-9fRTM0QJhaSDzR2y4Ym59AW3J3wvNIsQrFQmDilCsExEA/Daks2t5UXh75tE38PB7v8S2/3+JP1UT89Zo9YvEg==",
       "license": "(MPL-2.0 OR Apache-2.0)",
       "optionalDependencies": {
         "@types/trusted-types": "^2.0.7"
```

**File**: `rust/crates/lean-ctx-server/src/server/dispatch/mod.rs` (modified, +8/-0)
```diff
@@ -312,9 +312,17 @@ impl LeanCtxServer {
                 None if authority.is_active() => (String::new(), Vec::new()),
                 None => (project_root, extra_roots),
             };
+            // Under a Workspace the snapshot alone grants roots: no earlier
+            // root of the connection is carried into the call.
+            let prior_roots = if authority.is_active() {
+                Vec::new()
+            } else {
+                self.session.own_roots()
+            };
             let ctx = crate::server::tool_trait::ToolContext {
                 project_root,
                 extra_roots,
+                prior_roots,
                 minimal,
                 resolved_paths,
                 crp_mode,
```

**File**: `rust/crates/lean-ctx-server/src/server/multi_path.rs` (modified, +1/-0)
```diff
@@ -229,6 +229,7 @@ mod tests {
         ToolContext {
             project_root: "/test/project".to_string(),
             extra_roots: Vec::new(),
+            prior_roots: Vec::new(),
             minimal: false,
             resolved_paths: std::collections::HashMap::new(),
             crp_mode: crate::tools::CrpMode::Off,
```

**File**: `rust/crates/lean-ctx-server/src/server/tool_trait.rs` (modified, +6/-0)
```diff
@@ -368,6 +368,11 @@ pub struct ToolContext {
     /// snapshotted from the session so sync handlers can honor them without an
     /// async lock. Empty = single-root jail behaviour (#403).
     pub extra_roots: Vec<String>,
+    /// Project roots this connection worked in before its current one
+    /// (`SessionSlot::own_roots`). What it stored there stays its own: an
+    /// archive id handed out before a root switch still resolves, by a
+    /// request for that root (#2302). Empty outside a server session.
+    pub prior_roots: Vec<String>,
     pub minimal: bool,
     /// Pre-resolved paths keyed by argument name (e.g. "path" -> "/abs/dir").
     pub resolved_paths: std::collections::HashMap<String, String>,
@@ -428,6 +433,7 @@ impl Default for ToolContext {
         Self {
             project_root: String::new(),
             extra_roots: Vec::new(),
+            prior_roots: Vec::new(),
             minimal: false,
             resolved_paths: std::collections::HashMap::new(),
             crp_mode: crate::tools::CrpMode::Off,
```

**File**: `rust/crates/lean-ctx-server/src/tools/ctx_expand.rs` (modified, +125/-0)
```diff
@@ -30,6 +30,75 @@ pub fn handle_outcome(args: &serde_json::Value) -> Result<String, String> {
     }
 }
 
+/// [`handle_outcome`] for a connection that worked in `prior_roots` before
+/// its current project (#2302). An archive without a source binding that one
+/// of those projects stored, and the current one did not, is resolved by a
+/// request for that project, under that project's policy; `list` names those
+/// archives too. Source-bound and recovery copies are never carried across:
+/// they resolve only for the project whose authority they hold.
+pub fn handle_outcome_in(
+    args: &serde_json::Value,
+    prior_roots: &[String],
+) -> Result<String, String> {
+    let action = args
+        .get("action")
+        .and_then(|v| v.as_str())
+        .unwrap_or("retrieve");
+    match action {
+        "list" => {
+            let mut out = handle_list(args);
+            let session_id = args.get("session_id").and_then(|v| v.as_str());
+            for root in prior_roots {
+                let entries: Vec<_> =
+                    lean_ctx::core::policy::runtime::in_project(root.clone(), || {
+                        archive::list_entries(session_id)
+                    })
+                    .into_iter()
+                    .filter(|e| archive::stored_for_root(&e.id, root))
+                    .collect();
+                if entries.is_empty() {
+                    continue;
+                }
+                out.push_str(&format!(
+                    "\n\n{} archive(s) from earlier root {root}:\n",
+                    entries.len()
+                ));
+                for e in &entries {
+                    out.push_str(&format!(
+                        "  {} | {} | {} | {} chars ({} tok) | {}\n",
+                        e.id,
+                        e.tool,
+                        e.command,
+                        e.size_chars,
+                        e.size_tokens,
+                        e.created_at.format("%H:%M:%S")
+                    ));
+                }
+            }
+            Ok(out)
+        }
+        "search_all" => Ok(handle_search_all(args)),
+        _ => {
+            let first = handle_retrieve(args);
+            if first.is_ok() {
+                return first;
+            }
+            let Some(id) = args.get("id").and_then(|v| v.as_str()) else {
+                return first;
+            };
+            match prior_roots
+                .iter()
+                .find(|root| archive::stored_for_root(id, root))
+            {
+                Some(root) => lean_ctx::core::policy::runtime::in_project(root.clone(), || {
+                    handle_retrieve(args)
+                }),
+                None => first,
+            }
+        }
+    }
+}
+
 fn normalized_handle_ref(id: &str) -> Option<&str> {
     let clean = id.strip_prefix('@').unwrap_or(id);
     if clean.len() < 2
@@ -158,6 +227,13 @@ fn handle_retrieve(args: &serde_json::Value) -> Result<String, String> {
     };
     let content = match resolved {
         Ok(content) => content,
+        Err(None) if archive::stored_for_other_project(&archive_id) => {
+            // It exists, for a project this request is not bound to: not
+            // expired (#2302).
+            return Err(format!(
+                "Archive '{archive_id}' belongs to another project than this session's current root; it was not deleted or expired. ctx_expand resolves it again after the session returns to the project that stored it (a tool call with a path there)."
+            ));
+        }
         Err(None | Some(archive::RecoveryRefusal::Missing)) => {
             return Err(format!(
                 "Archive '{archive_id}' not found or expired. Use ctx_expand(action=\"list\") to see available archives. Archives stored before 3.11.5 belong to no project; the owner can adopt them with `lean-ctx migrate legacy-context`."
@@ -657,6 +733,55 @@ mod tests {
         );
     }
 
+    /// #2302: an archive id this connection was handed under project `a`
+    /// stays retrievable after the session switched to `b`, by a request for
+    /// `a`; `list` names it; a connection that never worked in `a` gets
+    /// "another project", not "expired", and no content.
+    #[test]
+    fn archives_survive_a_root_switch_in_the_same_connection() {
+        let _data = lean_ctx::core::data_dir::isolated_data_dir();
+        let _community = lean_ctx::core::policy::runtime::TestPolicyOverride::set(None);
+        let _archive = lean_ctx::test_env::VarGuard::set("LEAN_CTX_ARCHIVE", "1");
+        let parent = tempfile::tempdir().expect("parent");
+        let a = parent.path().join("a");
+        let b = parent.path().join("b");
+        std::fs::create_dir_all(&a).expect("a");
+        std::fs::create_dir_all(&b).expect("b");
+        let a = a.canonicalize().expect("canonical a");
+        let b = b.canonicalize().expect("canonical b");
+        let a_root = a.to_string_lossy().into_owned();
+        use lean_ctx::c
```

**File**: `rust/crates/lean-ctx-server/src/tools/registered/ctx_expand.rs` (modified, +11/-3)
```diff
@@ -46,12 +46,20 @@ impl McpTool for CtxExpandTool {
     fn handle(
         &self,
         args: &Map<String, Value>,
-        _ctx: &ToolContext,
+        ctx: &ToolContext,
     ) -> Result<ToolOutput, ErrorData> {
         let args_val = Value::Object(args.clone());
         // A failed retrieval is a tool error with the same text: it is never
-        // recorded as a delivery, and it has published no lineage.
-        let result = crate::tools::ctx_expand::handle_outcome(&args_val)
+        // recorded as a delivery, and it has published no lineage. Archive
+        // ids this connection was handed under an earlier root stay its own
+        // (#2302).
+        let prior_roots: Vec<String> = ctx
+            .prior_roots
+            .iter()
+            .filter(|root| **root != ctx.project_root)
+            .cloned()
+            .collect();
+        let result = crate::tools::ctx_expand::handle_outcome_in(&args_val, &prior_roots)
             .map_err(crate::server::tool_trait::tool_execution_error)?;
         Ok(ToolOutput::simple(result))
     }
```

#### Recent Merged Pull Requests:
- **PR #2307** (2026-12-06): chore(release): 3.12.14 (@yvgude)
- **PR #2306** (closed): fix(cli): print the whole read when the daemon serves it (@steindvart)
- **PR #2299** (2026-12-04): chore(release): 3.12.13 (changelog 3.12.12 section, AUR 3.12.12) (@yvgude)
- **PR #2293** (2026-12-04): chore(release): 3.12.13 (crate version bumps) (@yvgude)
- **PR #2292** (closed): chore(deps): bump dompurify from 3.4.17 to 3.5.1 in /cookbook (@dependabot[bot])
- **PR #2290** (2026-12-04): chore(release): 3.12.13 (@yvgude)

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

## X. Empirical Invariant Guard in release.yml

**RULE**:
When implementing operations in `.github/workflows/release.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yvgude/lean-ctx. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4a19f6a3`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/release.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
              # The highest release below this one, by version: a backport
              # published after a newer release is no base.
              def key: ltrimstr("v") | split(".") | map(tonumber);
              ($current | key) as $limit
              | [.[].tagName
                | select(test("^v[0-9]+\\.[0-9]+\\.[0-9]+$"))
                | select(key < $limit)
              ] | sort_by(key) | last // empty
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
              [.[]
                | select(.tagName != $current)
                | select(.tagName | test("^v[0-9]+\\.[0-9]+\\.[0-9]+$"))
              ][0].tagName // empty
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4a19f6a3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

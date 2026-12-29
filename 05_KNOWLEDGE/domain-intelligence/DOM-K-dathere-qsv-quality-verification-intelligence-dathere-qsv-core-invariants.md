# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: dathere/qsv Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "2b74db6f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-29T20:25:40.223Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `2b74db6f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-29T20:25:40.223Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 56%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dathere/qsv:

# Forensic Learning Record (Deep Inspection): dathere/qsv

> **Canonical Artifact**: `07_PROJECT_LEARNING/dathere-qsv-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/dathere/qsv](https://github.com/dathere/qsv))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T20:25:37.723Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `dathere/qsv`
- **Description**: Blazing-fast, Neuro-symbolic Data-Wrangling toolkit
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3941 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.claude/skills/src/concurrency.ts`
```
/**
 * Slot-based concurrency control for MCP tool invocations.
 */

import type { ChildProcess } from "node:child_process";
import { config } from "./config.js";
import { KILL_GRACE_PERIOD_MS } from "./tool-constants.js";

/**
 * Track active child processes for graceful shutdown (SIGTERM on exit).
 */
export const activeProcesses = new Set<ChildProcess>();

/**
 * Track in-flight operation count for concurrency limiting.
 * Incremented/decremented via acquireSlot/releaseSlot in handleToolCall
 * to cover the entire execution path (both runQsvSimple and SkillExecutor.runQsv).
 */
let activeOperationCount = 0;

/**
 * A slot waiter with an explicit settled flag for reliable handoff detection.
 * `settled` is true if the waiter already timed out (callback becomes a no-op).
 */
interface SlotWaiter {
  settled: boolean;
  callback: () => void;
}

/**
 * Queue of waiters for concurrency slots.
 * Each entry carries a settled flag so releaseSlot can skip timed-out waiters
 * without relying on observable side-effects of the callback.
 */
const slotWaiters: SlotWaiter[] = [];

/**
 * Maximum queue size for backpressure. When the waiter queue reaches this size,
 * new acquireSlot() calls return "backpressure" immediately to prevent unbounded
 * queueing. Declared as `let` solely for test-only overrides via _testConcurrency.
 */
let MAX_QUEUE_SIZE = 64;

/** Result of acquireSlot: true (acquired), "timeout", or "backpressure". */
export type SlotResult = true | "timeout" | "backpressure";

/**
 * Acquire a concurrency slot, waiting up to timeoutMs if all slots are busy.
 * Returns true if slot acquired, "timeout" if waited too long, or
 * "backpressure" if the waiter queue is full.
 */
export async function acquireSlot(timeoutMs: number): Promise<SlotResult> {
  // IMPORTANT: The check-then-increment below is safe because it's synchronous
  // (no `await` between check and increment). Node.js single-threaded execution
  // guarantees atomicity for synchronous code. Do NOT insert an `await` here.
  if (activeOperationCount < config.maxConcurrentOperations) {
    activeOperationCount++;
    return true;
  }

  // Prune all settled (timed-out) waiters before adding a new one,
  // so the array doesn't grow unboundedly if releases are rare.
  // Filter the entire array, not just the front, to handle cases where
  // early waiters have long timeouts and later ones time out first.
  for (let i = slotWaiters.length - 1; i >= 0; i--) {
    if (slotWaiters[i].settled) slotWaiters.splice(i, 1);
  }

  // Backpressure: reject immediately if queue is full
  if (slotWaiters.length >= MAX_QUEUE_SIZE) {
    return "backpressure";
  }

  // No immediate slot — wait in queue
  return new Promise<SlotResult>((resolve) => {
    const waiter: SlotWaiter = { settled: false, callback: () => {} };

    const timer = setTimeout(() => {
      if (!waiter.settled) {
        waiter.settled = true;
        resolve("timeout");
      }
    }, timeoutMs);

    waiter.callback = () => {
      if (!waiter.settled) {
        waiter.settled = true;
        clearTimeout(timer);
        activeOperationCount++;
        resolve(true);
      }
    };

    slotWaiters.push(waiter);
  });
}

/**
 * Release a concurrency slot and wake the next waiter if any.
 */
export function releaseSlot(): void {
  // Try to hand off to the next live waiter. Skip any that already timed out.
  while (slotWaiters.length > 0) {
    const waiter = slotWaiters.shift();
    if (waiter && !waiter.settled) {
      // The callback increments activeOperationCount for the new operation,
      // so we must also decrement for the releasing operation to keep the
      // count correct (net effect: count stays the same).
      try {
        waiter.callback();
      } catch (err) {
        // callback() is a simple resolve — this should never happen, but guard
        // against a count mismatch if it does (callback failed to increment).
        console.warn("releaseSlot: waiter callback threw unexpectedly:", err);
      }
      if (activeOperationCount > 0) {
        activeOperationCount--;
      } else {
        console.warn("releaseSlot: activeOperationCount already at 0 during waiter handoff — count/waiter mismatch");
      }
      return; // handed off successfully
    }
    // timed-out waiter, skip
  }
  // No waiters (or all timed out) — just release the slot.
  if (activeOperationCount > 0) {
    activeOperationCount--;
  } else {
    console.warn("releaseSlot: activeOperationCount already at 0 — possible double-release");
  }
}

/**
 * Flag indicating shutdown is in progress
 */
export let isShuttingDown = false;

/**
 * Initiate graceful shutdown
 */
export function initiateShutdown(): void {
  isShuttingDown = true;
  console.error(
    `[MCP Tools] Shutdown initiated, ${activeOperationCount} active operations, ${activeProcesses.size} tracked processes`,
  );
}

/**
 * Kill all active child processes for graceful shutdown.
 */
export function killAllProcesses(): void {
  // Snapshot the set so we can iterate again after the grace period without
  // racing with `close` handlers that remove entries from `activeProcesses`.
  const survivors: ChildProcess[] = [];
  for (const proc of activeProcesses) {
    try {
      proc.kill("SIGTERM");
      survivors.push(proc);
    } catch {
      // Process might have already exited
    }
  }
  activeProcesses.clear();

  // After a short grace period, force-kill anything still running. Mirrors
  // the SIGTERM → grace → SIGKILL pattern in spawn-utils.spawnWithTimeout.
  // The timer is unref'd so it never blocks process exit on its own.
  if (survivors.length > 0) {
    const killTimer = setTimeout(() => {
      for (const proc of survivors) {
        if (proc.exitCode === null && proc.signalCode === null) {
          try {
            proc.kill("SIGKILL");
          } catch {
            // exited between check and kill
          }
        }
      }
    }, KILL_GRACE_PERIOD_MS);
    killTimer.unref();
  }
  console.error("[MCP Tools] All child processes terminated");
}

/**
 * Get count of active child processes tracked for shutdown
 */
export function getActiveProcessCount(): number {
  return activeProcesses.size;
}

/**
 * Get count of active operations (in-flight tool calls)
 */
export function getActiveOperationCount(): number {
  return activeOperationCount;
}

/**
 * Get the current queue size and limit for backpressure reporting.
 */
export function getQueueStatus(): { queued: number; maxQueue: number } {
  return { queued: slotWaiters.length, maxQueue: MAX_QUEUE_SIZE };
}

/**
 * Test-only exports for concurrency slot logic.
 * Exported to enable unit testing of acquireSlot/releaseSlot behavior.
 */
export const _testConcurrency = {
  acquireSlot,
  releaseSlot,
  getSlotWaiterCount: () => slotWaiters.length,
  setMaxConcurrent: (n: number) => {
    // Test-only escape hatch: bypasses type safety to mutate config directly.
    // Will break if config is ever frozen or made readonly.
    (config as Record<string, unknown>).maxConcurrentOperations = n;
  },
  reset: () => {
    activeOperationCount = 0;
    slotWaiters.length = 0;
  },
  // Upper bound is intentionally generous — backpressure logic begins to
  // amortize poorly past a few thousand queued waiters; 10_000 is a sanity
  // ceiling that catches typos (e.g., setting size to 1e9) without
  // constraining any realistic stress test.
  setMaxQueueSize: (n: number) => {
    if (!Number.isInteger(n) || n < 1 || n > 10_000) {
      throw new Error(`setMaxQueueSize: value must be an integer in [1, 10000], got ${n}`);
    }
    MAX_QUEUE_SIZE = n;
  },
  getMaxQueueSize: () => MAX_QUEUE_SIZE,
};

```

### Core Architecture Module: `.claude/skills/src/spawn-utils.ts`
```
/**
 * Common process spawning utility with timeout and output collection.
 *
 * Consolidates the SIGTERM → SIGKILL cascade, output truncation,
 * and timer cleanup shared by executor.ts, duckdb.ts, and parquet-bridge.ts.
 */

import { spawn, type ChildProcess, type StdioOptions } from "node:child_process";
import { KILL_GRACE_PERIOD_MS, DEFAULT_MAX_OUTPUT_SIZE } from "./tool-constants.js";

/** Options for {@link spawnWithTimeout}. */
export interface SpawnWithTimeoutOptions {
  /** Binary to execute. */
  binary: string;
  /** Command-line arguments. */
  args: string[];
  /** Working directory for the child process. */
  cwd?: string;
  /** Timeout in milliseconds. */
  timeoutMs: number;
  /** Data to write to stdin. If undefined stdin is set to "ignore". */
  stdin?: string | Buffer;
  /** Whether to capture stdout (default: true). When false, stdout is "ignore". */
  captureStdout?: boolean;
  /** Max bytes to collect from stdout before truncating (default: 50 MB). */
  maxStdoutSize?: number;
  /** Message appended to stdout when truncated. */
  stdoutTruncationMsg?: string;
  /** Max bytes to collect from stderr before truncating (default: 50 MB). */
  maxStderrSize?: number;
  /** Called immediately after spawn (e.g. to add to activeProcesses). */
  onSpawn?: (proc: ChildProcess) => void;
  /** Called when the process closes or errors (e.g. to remove from activeProcesses). */
  onExit?: (proc: ChildProcess) => void;
}

/** Raw result from {@link spawnWithTimeout}. Callers map this to their own types. */
export interface SpawnResult {
  exitCode: number | null;
  signal: NodeJS.Signals | null;
  stdout: string;
  stderr: string;
  timedOut: boolean;
}

/**
 * Spawn a child process with a timeout and SIGTERM → SIGKILL cascade.
 *
 * Returns a raw result; callers decide whether to resolve/reject, map exit
 * codes, or attach metadata based on their needs.
 */
export function spawnWithTimeout(options: SpawnWithTimeoutOptions): Promise<SpawnResult> {
  const {
    binary,
    args,
    cwd,
    timeoutMs,
    stdin,
    captureStdout = true,
    maxStdoutSize = DEFAULT_MAX_OUTPUT_SIZE,
    stdoutTruncationMsg = "\n\n[OUTPUT TRUNCATED - Result too large.]\n",
    maxStderrSize = DEFAULT_MAX_OUTPUT_SIZE,
    onSpawn,
    onExit,
  } = options;

  const stdinMode = stdin !== undefined ? "pipe" : "ignore";
  const stdoutMode = captureStdout ? "pipe" : "ignore";
  const stdio: StdioOptions = [stdinMode, stdoutMode, "pipe"];

  return new Promise((resolve) => {
    const proc = spawn(binary, args, { stdio, cwd });

    onSpawn?.(proc);

    let stdout = "";
    let stderr = "";
    let stdoutTruncated = false;
    let stderrTruncated = false;
    let timedOut = false;
    let processExited = false;  // guards SIGKILL after SIGTERM
    let finalized = false;      // ensures finish() runs exactly once
    let timer: ReturnType<typeof setTimeout> | null = null;
    let killTimer: ReturnType<typeof setTimeout> | null = null;

    const clearTimers = () => {
      if (timer) { clearTimeout(timer); timer = null; }
      if (killTimer) { clearTimeout(killTimer); killTimer = null; }
    };

    // ── Timeout: SIGTERM → grace period → SIGKILL ──────────────────────
    timer = setTimeout(() => {
      timedOut = true;
      proc.kill("SIGTERM");
      killTimer = setTimeout(() => {
        if (!processExited && proc.exitCode === null) {
          try { proc.kill("SIGKILL"); } catch { /* may have exited between check and kill */ }
          proc.unref();
        }
      }, KILL_GRACE_PERIOD_MS);
    }, timeoutMs);

    // ── stdin ───────────────────────────────────────────────────────────
    if (stdin !== undefined) {
      proc.stdin!.on("error", (err) => {
        // EPIPE is expected if the child exits before consuming all input.
        const msg = err?.message ?? String(err);
        stderr += `\n[STDIN ERROR] ${msg}`;
      });
      proc.stdin!.write(stdin);
      proc.stdin!.end();
    }

    // ── stdout collection ──────────────────────────────────────────────
    if (captureStdout) {
      proc.stdout!.on("data", (chunk) => {
        const data = chunk.toString();
        if (stdout.length + data.length > maxStdoutSize) {
          if (!stdoutTruncated) {
            stdoutTruncated = true;
            stdout += stdoutTruncationMsg;
          }
          return;
        }
        stdout += data;
      });
    }

    // ── stderr collection ──────────────────────────────────────────────
    proc.stderr!.on("data", (chunk) => {
      const data = chunk.toString();
      if (stderr.length + data.length > maxStderrSize) {
        if (!stderrTruncated) {
          stderrTruncated = true;
          stderr = stderr.slice(0, maxStderrSize) + "\n[STDERR TRUNCATED]";
        }
        return;
      }
      stderr += data;
    });

    // Shared finalizer: clears timers, calls onExit exactly once, resolves once.
    const finish = (result: SpawnResult) => {
      if (finalized) return;
      finalized = true;
      processExited = true;
      clearTimers();
      onExit?.(proc);
      resolve(result);
    };

    // ── close ──────────────────────────────────────────────────────────
    proc.on("close", (exitCode, signal) => {
      finish({ exitCode, signal, stdout, stderr, timedOut });
    });

    // ── spawn error (e.g. ENOENT) ──────────────────────────────────────
    proc.on("error", (err) => {
      // Surface the error in stderr so callers can inspect it uniformly.
      const msg = err?.message ?? String(err);
      finish({ exitCode: null, signal: null, stdout, stderr: stderr + `\n[SPAWN ERROR] ${msg}`, timedOut: false });
    });
  });
}

```

### Core Architecture Module: `.claude/skills/src/utils.ts`
```
/**
 * Shared utility functions for QSV MCP Server
 */

import { realpathSync } from "node:fs";
import { homedir } from "node:os";
import { basename, dirname, join, resolve } from "node:path";
import {
  SENSITIVE_HOME_DIRS,
  SENSITIVE_HOME_FILES,
  normalizeForCaseFs,
} from "./tool-constants.js";

/**
 * Expand tilde (~) in paths to the user's home directory
 * Handles: ~ (home dir), ~/path or ~\path (relative to home)
 */
export function expandTilde(path: string): string {
  if (!path) return path;

  // Handle ~/ or ~\ (Windows users might use backslash)
  if (path.startsWith("~/") || path.startsWith("~\\")) {
    return join(homedir(), path.slice(2));
  }

  // Handle ~ alone (just home directory)
  if (path === "~") {
    return homedir();
  }

  return path;
}

/**
 * Extract a human-readable message from an unknown error.
 * Use in catch blocks: `catch (error: unknown) { getErrorMessage(error) }`
 */
export function getErrorMessage(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}

/**
 * Strip absolute filesystem paths from an error message before returning
 * it to the MCP client. Replaces `/Users/foo/bar/file.csv` or
 * `C:\Users\foo\file.csv` with just the basename to avoid leaking
 * system paths in protocol responses.
 *
 * Note: paths containing spaces (e.g. `/Users/foo/my docs/file.csv`)
 * are only partially matched — the regex stops at whitespace. This is
 * acceptable because qsv itself doesn't handle space-paths reliably.
 */
export function sanitizeErrorForClient(message: string): string {
  // Unix absolute paths: /foo/bar/baz.ext → baz.ext
  // Windows absolute paths: C:\foo\bar\baz.ext → baz.ext
  return message.replace(
    /(?:[A-Za-z]:\\|\/)[^\s:,"']+/g,
    (match) => {
      const trimmedMatch = match.replace(/[/\\]+$/g, "");
      const parts = trimmedMatch.split(/[/\\]/);
      return parts[parts.length - 1] || trimmedMatch || match;
    },
  );
}

/**
 * Type guard to check if an error is a NodeJS.ErrnoException (has a `code` property).
 * Use in catch blocks: `if (isNodeError(err) && err.code === 'ENOENT') { ... }`
 */
export function isNodeError(error: unknown): error is NodeJS.ErrnoException {
  return error instanceof Error && "code" in error;
}

/**
 * MCP tool result helpers to eliminate repetitive { content: [{ type: "text"... }] } boilerplate
 */
export function errorResult(message: string) {
  return { content: [{ type: "text" as const, text: message }], isError: true as const };
}

export function successResult(text: string) {
  return { content: [{ type: "text" as const, text }], isError: false as const };
}

/**
 * Build a structured response for a completed directory-set operation.
 * Used when the App UI should show a minimal confirmation instead of the full picker.
 */
export function completedDirResult(text: string, path: string) {
  return {
    content: [{ type: "text" as const, text }],
    isError: false as const,
    structuredContent: {
      completed: true,
      currentPath: path,
    },
  };
}

/**
 * Compare two semantic version strings.
 * Strips pre-release (-alpha.1) and build metadata (+build.123) before comparing.
 * Returns: -1 if v1 < v2, 0 if equal, 1 if v1 > v2.
 * Returns NaN if either version string is unparsable.
 */
export function compareVersions(v1: string, v2: string): number {
  // Strip pre-release and build metadata (e.g., "1.2.3-alpha.1+build" -> "1.2.3")
  const strip = (v: string) => v.replace(/[-+].*$/, "");
  const parts1 = strip(v1).split(".").map(Number);
  const parts2 = strip(v2).split(".").map(Number);

  // Validate that all parts are valid numbers
  if (parts1.some(isNaN) || parts2.some(isNaN)) {
    console.warn(
      `[Utils] Invalid version format: "${v1}" or "${v2}" - returning NaN`,
    );
    return NaN;
  }

  for (let i = 0; i < Math.max(parts1.length, parts2.length); i++) {
    const part1 = parts1[i] || 0;
    const part2 = parts2[i] || 0;
    if (part1 < part2) return -1;
    if (part1 > part2) return 1;
  }
  return 0;
}

/**
 * Format bytes to human-readable string
 */
export function formatBytes(bytes: number): string {
  if (bytes <= 0) return "0 Bytes";

  const k = 1024;
  const sizes = ["Bytes", "KB", "MB", "GB", "TB", "PB"];
  const i = Math.min(
    Math.floor(Math.log(bytes) / Math.log(k)),
    sizes.length - 1,
  );

  return `${parseFloat((bytes / Math.pow(k, i)).toFixed(2))} ${sizes[i]}`;
}

/**
 * Calculate Levenshtein distance between two strings
 * Returns the minimum number of single-character edits required to change one string into the other
 */
export function levenshteinDistance(str1: string, str2: string): number {
  // Normalize strings to lowercase for case-insensitive comparison
  const a = str1.toLowerCase();
  const b = str2.toLowerCase();

  const matrix: number[][] = [];

  // Initialize first column
  for (let i = 0; i <= b.length; i++) {
    matrix[i] = [i];
  }

  // Initialize first row
  for (let j = 0; j <= a.length; j++) {
    matrix[0][j] = j;
  }

  // Fill in the rest of the matrix
  for (let i = 1; i <= b.length; i++) {
    for (let j = 1; j <= a.length; j++) {
      if (b.charAt(i - 1) === a.charAt(j - 1)) {
        matrix[i][j] = matrix[i - 1][j - 1];
      } else {
        matrix[i][j] = Math.min(
          matrix[i - 1][j - 1] + 1, // substitution
          matrix[i][j - 1] + 1, // insertion
          matrix[i - 1][j] + 1, // deletion
        );
      }
    }
  }

  return matrix[b.length][a.length];
}

/**
 * Find files that are similar to the target filename using fuzzy matching
 * Returns files sorted by similarity (most similar first)
 */
export function findSimilarFiles(
  target: string,
  availableFiles: Array<{ name: string; description?: string }>,
  maxResults: number = 5,
): Array<{ name: string; distance: number }> {
  const results = availableFiles.map((file) => ({
    name: file.name,
    distance: levenshteinDistance(target, file.name),
  }));

  // Sort by distance (lower is better)
  results.sort((a, b) => a.distance - b.distance);

  // Return top matches
  return results.slice(0, maxResults);
}

/**
 * Find the --output path from a CLI args array.
 * Handles both `["--output", "path"]` (two elements) and `["--output=path"]` (single element) forms.
 * Returns the path string, or empty string if not found.
 */
export function findOutputPath(args: string[]): string {
  for (let i = 0; i < args.length; i++) {
    if (args[i] === "--output" && i + 1 < args.length) {
      return args[i + 1];
    }
    if (args[i].startsWith("--output=")) {
      return args[i].slice("--output=".length);
    }
  }
  return "";
}

/**
 * Build a fallback result message for describegpt when stdout is empty.
 * Points the user to the output file where describegpt persisted its results.
 */
export function describegptFallbackResult(args: string[]): string {
  const outputPath = findOutputPath(args);
  return outputPath
    ? `describegpt output written to: ${outputPath}`
    : "describegpt completed but produced no output.";
}

/**
 * Reserved cache file suffixes that must not be used as --output targets.
 * These are auto-generated sidecar files managed by qsv's smart commands.
 */
const RESERVED_CACHE_SUFFIXES = [
  ".stats.csv",
  ".stats.csv.data.jsonl",
  ".stats.bivariate.csv",
  ".stats.bivariate.joined.csv",
  ".freq.csv.data.jsonl",
  ".pschema.json",
];

/**
 * Check if a file path matches a reserved cache file pattern.
 * These files are auto-generated by qsv and should not be overwritten via --output.
 */
export function isReservedCachePath(filePath: string): boolean {
  const normalized = filePath.toLowerCase();
  return RESERVED_CACHE_SUFFIXES.some((suffix) => normalized.endsWith(suffix));
}

/**
 * Build a user-facing error message for reserved cache path violations.
 * Derives the suffix list from RESERVED_CACHE_SUFFIXES to stay in sync.
 */
export function reservedCachePathError(outputPath: string): string {
  const suffixList = RESERVED_CACHE_SUFFIXES.join(", ");
  return (
    `Output path "${outputPath}" matches a reserved cache file pattern. ` +
    `Files ending in ${suffixList} are auto-managed by qsv. Use a different output path.`
  );
}

/**
 * Return the SENSITIVE_HOME_DIRS / SENSITIVE_HOME_FILES entry that `target`
 * falls under, or undefined if it is not protected. `target` must already be
 * realpath'd.
 *
 * Each protected path is compared in BOTH its logical home-relative form and
 * its realpath'd form: a symlinked `~/.ssh -> /private/secret` would otherwise
 * slip through, since `target` resolves to /private/secret while the
 * unresolved blocked path stays ~/.ssh. (roborev commit 49361f5 review)
 */
export function findSensitiveHomeEntry(target: string): string | undefined {
  const home = homedir();
  let canonHome: string;
  try {
    canonHome = realpathSync.native(home);
  } catch {
    canonHome = home;
  }
  const normTarget = normalizeForCaseFs(target);
  const sep = process.platform === "win32" ? "\\" : "/";
  const blockedForms = (entry: string): Set<string> => {
    const logical = resolve(canonHome, entry);
    // A missing entry still has a canonical form via its nearest existing
    // ancestor: with ~/.config -> /dotfiles/config and no ~/.config/autostart
    // yet, a write lands in /dotfiles/config/autostart.
    let ancestor = logical;
    const missing: string[] = [];
    let canonical = logical;
    for (;;) {
      try {
        canonical = join(realpathSync.native(ancestor), ...missing);
        break;
      } catch {
        const parent = dirname(ancestor);
        if (parent === ancestor) break;
        missing.unshift(basename(ancestor));
        ancestor = parent;
      }
    }
    return new Set([normalizeForCaseFs(logical), normalizeForCaseFs(canonical)]);
  };
  for (const dir of SENSITIVE_HOME_DIRS) {
    for (const blocked of blockedForms(dir)) {
      if (normTarget === blocked || normTarget.startsWith(blocked + sep)) {
        return dir;
      }
    }
  }
  for 
```

### Core Architecture Module: `.claude/skills/src/wink-nlp-utils.d.ts`
```
/**
 * Type declarations for wink-nlp-utils
 */

declare module "wink-nlp-utils" {
  interface StringFunctions {
    lowerCase: (input: string) => string;
    upperCase: (input: string) => string;
    removeExtraSpaces: (input: string) => string;
    removePunctuations: (input: string) => string;
    removeHTMLTags: (input: string) => string;
    removeSPLCharacters: (input: string) => string;
    removeElisions: (input: string) => string;
    splitElisions: (input: string) => string;
    tokenize: (input: string) => string[];
    tokenize0: (input: string) => string[];
    trim: (input: string) => string;
    extractPersonsName: (input: string) => string[];
    extractRunOfCapitalWords: (input: string) => string[];
  }

  interface TokensFunctions {
    stem: (tokens: string[]) => string[];
    removeWords: (tokens: string[]) => string[];
    removePunctuations: (tokens: string[]) => string[];
    removeHyphens: (tokens: string[]) => string[];
    removeTerminalPeriod: (tokens: string[]) => string[];
    propagateNegations: (tokens: string[]) => string[];
    amplifyNegations: (tokens: string[]) => string[];
    bagOfWords: (tokens: string[]) => Record<string, number>;
    bigrams: (tokens: string[]) => string[];
    trigrams: (tokens: string[]) => string[];
    ngrams: (tokens: string[], n: number) => string[];
    phonetize: (tokens: string[]) => string[];
    soundex: (tokens: string[]) => string[];
    sow: (tokens: string[], size?: number) => number[];
  }

  interface HelperFunctions {
    index: () => Record<string, unknown>;
  }

  interface NLPUtils {
    string: StringFunctions;
    tokens: TokensFunctions;
    helper: HelperFunctions;
  }

  const nlp: NLPUtils;
  export = nlp;
}

```

### Core Architecture Module: `examples/viz/gen_northeast_states.py`
```
#!/usr/bin/env python3
"""Build examples/viz/northeast_states.{geojson,csv} from US Census Bureau data.

Eleven Northeast states -- MD, DE, PA, NJ, NY, CT, RI, MA, VT, NH, ME -- with real TIGER
boundaries, colored in the gallery by population density.

- northeast_states.geojson: the TIGERweb response, unmodified except for a deterministic
  feature sort and one-feature-per-line formatting. properties keeps STUSAB (matched by
  `--feature-id-key properties.STUSAB`), NAME (auto-detected for hover labels), AREALAND
  and AREAWATER.
- northeast_states.csv: state,people_per_sq_mi -- two columns, matching the sibling
  fixture us_state_stats.csv. Density is DERIVED (see below); it is not a published
  Census column.

people_per_sq_mi = POPESTIMATE2024 / (AREALAND / 2589988.110336)

AREALAND is TIGER land area in square meters, excluding water, so this is land-area
density -- the conventional definition. It stays auditable straight from the committed
fixtures: multiply a CSV density by the matching feature's properties.AREALAND (converted
to square miles) to recover the population.

Boundaries are requested with maxAllowableOffset=0.002 degrees, which is ArcGIS
server-side simplification. Full resolution is 4.9 MB -- far too heavy to commit and
pointless for a tile map. 0.002 lands at ~70 KB and still preserves Cape Cod, Long
Island, the Chesapeake and the Maine coast; 0.005 (33 KB) visibly coarsens all four.

Source & license
----------------
US Census Bureau TIGERweb, States layer:
https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/0/query
  where=STUSAB IN ('MD','DE','PA','NJ','NY','CT','RI','MA','VT','NH','ME')
  outFields=STUSAB,NAME,AREALAND,AREAWATER  outSR=4326  f=geojson
  maxAllowableOffset=0.002

US Census Bureau Population Estimates, Vintage 2024 state totals:
https://www2.census.gov/programs-surveys/popest/datasets/2020-2024/state/totals/NST-EST2024-ALLDATA.csv
  rows where SUMLEV == '040', field POPESTIMATE2024

Works of the US Census Bureau are US Government works in the PUBLIC DOMAIN under
17 U.S.C. section 105 -- attribution is NOT legally required. (Contrast gen_world_cities.py,
whose GeoNames input is CC BY 4.0 and *does* require it.) The sources are recorded anyway,
here and in examples/viz/README.md ("Data sources & licensing") and the repository-root
THIRD_PARTY_NOTICES.md -- keep all three in step if this script's inputs change.

Do NOT switch to api.census.gov: it now rejects keyless requests with "Missing Key". Both
URLs above are keyless static/REST endpoints, which is why this script self-fetches instead
of taking pre-downloaded paths the way gen_world_cities.py does.

Usage: gen_northeast_states.py [outdir]   (default: this script's directory)
"""
import csv
import io
import json
import sys
import urllib.parse
import urllib.request
from pathlib import Path

# USPS code -> Census "NAME", which is how the population CSV keys its rows.
STATES = {
    "CT": "Connecticut",
    "DE": "Delaware",
    "MA": "Massachusetts",
    "MD": "Maryland",
    "ME": "Maine",
    "NH": "New Hampshire",
    "NJ": "New Jersey",
    "NY": "New York",
    "PA": "Pennsylvania",
    "RI": "Rhode Island",
    "VT": "Vermont",
}

SQ_METERS_PER_SQ_MILE = 2589988.110336

TIGERWEB = (
    "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/"
    "State_County/MapServer/0/query"
)
# ArcGIS server-side generalization, in degrees. See the module docstring.
MAX_ALLOWABLE_OFFSET = 0.002

POPEST = (
    "https://www2.census.gov/programs-surveys/popest/datasets/2020-2024/"
    "state/totals/NST-EST2024-ALLDATA.csv"
)
POP_FIELD = "POPESTIMATE2024"
STATE_SUMLEV = "040"


def fetch(url, params=None):
    if params:
        url = f"{url}?{urllib.parse.urlencode(params)}"
    with urllib.request.urlopen(url, timeout=120) as resp:  # noqa: S310
        return resp.read()


def fetch_boundaries():
    codes = ",".join(f"'{c}'" for c in sorted(STATES))
    raw = fetch(
        TIGERWEB,
        {
            "where": f"STUSAB IN ({codes})",
            "outFields": "STUSAB,NAME,AREALAND,AREAWATER",
            "returnGeometry": "true",
            "maxAllowableOffset": MAX_ALLOWABLE_OFFSET,
            "outSR": "4326",
            "f": "geojson",
        },
    )
    fc = json.loads(raw)
    if "features" not in fc:
        sys.exit(f"TIGERweb returned no features: {str(fc)[:200]}")
    feats = fc["features"]

    # ArcGIS does not guarantee result ordering, so sort for byte-stable re-runs.
    feats.sort(key=lambda f: f["properties"]["STUSAB"])

    got = [f["properties"]["STUSAB"] for f in feats]
    if sorted(got) != sorted(STATES):
        sys.exit(f"expected {sorted(STATES)}, got {sorted(got)}")
    # qsv auto-detects the hover label by probing properties.name/NAME/... on the FIRST
    # feature only, so a single feature missing NAME would silently downgrade every label.
    missing = [f["properties"]["STUSAB"] for f in feats if not f["properties"].get("NAME")]
    if missing:
        sys.exit(f"features missing NAME: {missing}")
    return feats


def fetch_population():
    text = fetch(POPEST).decode("utf-8-sig")
    pop = {}
    for row in csv.DictReader(io.StringIO(text)):
        if row["SUMLEV"] == STATE_SUMLEV:
            pop[row["NAME"]] = int(row[POP_FIELD])
    missing = [n for n in STATES.values() if n not in pop]
    if missing:
        sys.exit(f"population missing for: {missing}")
    return pop


def write_geojson(path, feats):
    """One feature per line: compact enough for a 70 KB fixture, still diff-readable."""
    lines = [",\n".join("    " + json.dumps(f, separators=(",", ":")) for f in feats)]
    path.write_text(
        '{\n  "type": "FeatureCollection",\n  "features": [\n'
        + lines[0]
        + "\n  ]\n}\n"
    )


def main():
    outdir = Path(sys.argv[1]) if len(sys.argv) > 1 else Path(__file__).resolve().parent
    feats = fetch_boundaries()
    pop = fetch_population()

    rows = []
    for f in feats:
        p = f["properties"]
        code = p["STUSAB"]
        sq_mi = int(p["AREALAND"]) / SQ_METERS_PER_SQ_MILE
        rows.append((code, pop[STATES[code]] / sq_mi))
    # densest first, so the fixture self-documents the spread
    rows.sort(key=lambda r: -r[1])

    gj = outdir / "northeast_states.geojson"
    write_geojson(gj, feats)

    csv_path = outdir / "northeast_states.csv"
    with csv_path.open("w", newline="") as fh:
        # LF, not csv's default CRLF, to match the other committed fixtures
        w = csv.writer(fh, lineterminator="\n")
        w.writerow(["state", "people_per_sq_mi"])
        for code, density in rows:
            w.writerow([code, f"{density:.1f}"])

    print(f"wrote {gj} ({gj.stat().st_size:,} bytes, {len(feats)} features)")
    print(f"wrote {csv_path} ({len(rows)} rows)")
    for code, density in rows:
        print(f"  {code}  {density:>8.1f}")


if __name__ == "__main__":
    main()

```

### Core Architecture Module: `examples/viz/gen_tristate_county_incidents.py`
```
#!/usr/bin/env python3
"""Build examples/viz/tristate_county_incidents.csv + tristate_counties.geojson.

SYNTHETIC incidents on REAL counties.

The gallery's sibling figure (district_requests.csv + district_boundaries.geojson) teaches
the count-vs-rate fallacy on six hand-drawn rectangles in a Kansas field. This fixture
teaches the same lesson on geography a reader recognizes: the 210 counties of Ohio,
Pennsylvania and West Virginia (88 + 67 + 55), keyed by real 5-digit county FIPS.

What is real and what is not
----------------------------
REAL:  the county GEOIDs, names and boundaries (TIGERweb, written to
       tristate_counties.geojson beside the CSV), and the population the rate panel divides
       by (ACS 5-year B01003, fetched by `--denominator census@2024`).
FAKE:  the incident rows themselves. There is no real tri-state incident feed behind this;
       the counts are DERIVED from the real populations by the formula below.

Why derived rather than random: the figure's whole claim is "the count map is a population
map, and dividing by population inverts the ranking". A reader must be able to check that.
With this script the check is mechanical -- rerun it and diff.

count_i = round(acs_pop_i * rate_i / 1000)

    rate_i  = base_i * (0.85 + 0.30 * h_i)          # per 1,000 residents
    base_i  = R_HI - (R_HI - R_LO) * (i / (N - 1))  # i = rank ASCENDING by population
    h_i     = blake2b(fips) / 2**64                 # deterministic per-county wobble

So the smallest county gets the highest base rate and the largest the lowest, with a +/-15%
hash-derived wobble so the anti-correlation is not a suspiciously perfect straight line.
blake2b keyed on the FIPS (not random) is what makes re-runs byte-identical.

The spread is deliberate: population across these 210 counties spans ~100x while the rate
spans only 4x, so raw COUNT still tracks population -- the count choropleth genuinely is a
population map -- while the RATE choropleth cleanly inverts the top of the ranking. The
script asserts that inversion (top-10-by-count and top-10-by-rate must not overlap) rather
than trusting it.

There is deliberately NO numeric column in the output. `viz smart` will chart any
role=measure column as a third map panel, and this figure must show exactly two: count and
rate. It also carries no population column -- the point is that the denominator is FETCHED,
not shipped, so a committed copy would only invite a mismatched comparison.

ACS_VINTAGE below MUST stay in step with `--denominator census@2024` in gen_gallery.py.
The committed counts are computed against that release; divide them by a different one and
the caption's numbers stop reproducing.

Source & license
----------------
US Census Bureau TIGERweb, Counties layer (keyless):
https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/State_County/MapServer/1/query
  where=STATE IN ('39','42','54')  outFields=GEOID,NAME  outSR=4326  f=geojson
  maxAllowableOffset=0.001   (server-side generalization; see fetch_boundaries)

US Census Bureau Data API, ACS 5-year detailed tables, total population:
https://api.census.gov/data/2024/acs/acs5?get=B01003_001E,NAME&for=county:*&in=state:NN

Works of the US Census Bureau are US Government works in the PUBLIC DOMAIN under
17 U.S.C. section 105. The generated incident rows are ours, MIT-licensed with qsv.

NOTE, and this is the one place this script contradicts its sibling: gen_northeast_states.py
says "Do NOT switch to api.census.gov: it now rejects keyless requests". That advice holds
for the POPULATION ESTIMATES it uses, which are published as keyless static CSVs. It does
NOT hold here -- ACS table B01003 is published ONLY on the Data API, so a key is genuinely
required. Set QSV_CENSUS_API_KEY (free: https://api.census.gov/data/key_signup.html).
Only this script and a COLD `--denominator census` cache need it; once
~/.qsv-cache/viz-denominators is warm, `qsv viz` makes no request and needs no key.

Usage: gen_tristate_county_incidents.py [outdir]   (default: this script's directory)
"""
import csv
import hashlib
import json
import os
import statistics
import sys
import time
import urllib.error
import urllib.parse
import urllib.request
from pathlib import Path

# Ohio, Pennsylvania, West Virginia. Contiguous, and together they read unmistakably as a
# map -- Lake Erie along the top, the West Virginia panhandles, the Ohio River.
STATE_FIPS = {"39": "OH", "42": "PA", "54": "WV"}
EXPECTED_COUNTIES = 210  # 88 OH + 67 PA + 55 WV

# Keep in step with `--denominator census@2024` in gen_gallery.py. See the docstring.
ACS_VINTAGE = 2024

# Per-1,000-resident incident rate at the extremes of the population ranking. R_HI applies
# to the LEAST populous county, R_LO to the most. The 4x spread is small next to the ~100x
# population spread, which is exactly what keeps raw count tracking population.
R_LO = 0.6
R_HI = 2.4
WOBBLE_LO = 0.85
WOBBLE_SPAN = 0.30

TIGERWEB_COUNTIES = (
    "https://tigerweb.geo.census.gov/arcgis/rest/services/TIGERweb/"
    "State_County/MapServer/1/query"
)
# ArcGIS server-side generalization, in degrees. See fetch_boundaries().
MAX_ALLOWABLE_OFFSET = 0.001

ACS_ROOT = "https://api.census.gov/data"
ACS_POPULATION_TABLE = "B01003_001E"

# Cycled per county so every county carries a spread of both dimensions. Six types x three
# severities = 18 combinations; counties get 8+ rows each, so the smallest still shows
# several. Cycled rather than sampled to keep the file deterministic.
INCIDENT_TYPES = [
    "Road obstruction",
    "Downed line",
    "Water main",
    "Signal outage",
    "Debris",
    "Flooding",
]
SEVERITIES = ["Minor", "Moderate", "Severe"]


# api.census.gov returns transient 503s under load -- observed repeatedly while building this
# fixture, on the same URL that had just succeeded. Retry with backoff rather than failing the
# whole generation; a real outage still surfaces after the last attempt.
FETCH_ATTEMPTS = 5
FETCH_BACKOFF_SECS = 3


def fetch(url, params=None):
    if params:
        url = f"{url}?{urllib.parse.urlencode(params)}"
    last = None
    for attempt in range(1, FETCH_ATTEMPTS + 1):
        try:
            with urllib.request.urlopen(url, timeout=60) as resp:  # noqa: S310
                return resp.read()
        except (urllib.error.HTTPError, urllib.error.URLError, TimeoutError) as exc:
            last = exc
            if attempt == FETCH_ATTEMPTS:
                break
            wait = FETCH_BACKOFF_SECS * attempt
            print(f"  retry {attempt}/{FETCH_ATTEMPTS - 1} after {exc} "
                  f"(sleeping {wait}s)", file=sys.stderr)
            time.sleep(wait)
    sys.exit(f"giving up on {url.split('?')[0]} after {FETCH_ATTEMPTS} attempts: {last}")


def fetch_boundaries():
    """The 210 county polygons, server-simplified, as a GeoJSON FeatureCollection.

    Simplification is not optional here. At full resolution TIGERweb returns 17.8 MB for
    these three states, and `viz smart` embeds the geometry once PER CHOROPLETH TRACE -- this
    figure has two (count and rate), so an unsimplified build inlines ~34 MB into
    gallery.html and roughly triples the committed page. maxAllowableOffset is ArcGIS
    server-side generalization, in degrees. Measured against this exact query:

        offset  0      17.81 MB
        offset  0.001   0.36 MB   <- chosen
        offset  0.002   0.23 MB
        offset  0.005   0.12 MB

    0.001 buys a ~50x reduction and is the conservative pick for COUNTY-sized features.
    Compare gen_northeast_states.py, which picks 0.002 for eleven whole states: coarser
    features tolerate a coarser offset, so do not copy that number here without re-checking
    how the small eastern-Ohio counties render.
    """
    codes = ",".join(f"'{s}'" for s in sorted(STATE_FIPS))
    raw = fetch(
        TIGERWEB_COUNTIES,
        {
            "where": f"STATE IN ({codes})",
            "outFields": "GEOID,NAME",
            "returnGeometry": "true",
            "maxAllowableOffset": MAX_ALLOWABLE_OFFSET,
            "outSR": "4326",
            "f": "geojson",
        },
    )
    fc = json.loads(raw)
    if "features" not in fc:
        sys.exit(f"TIGERweb returned no features: {str(fc)[:300]}")
    # ArcGIS does not guarantee result ordering, so sort for byte-stable re-runs.
    fc["features"].sort(key=lambda f: f["properties"]["GEOID"])
    return fc


def emit_geojson(fc, path):
    """One feature per line so a re-run diffs readably rather than as one giant line."""
    with open(path, "w", encoding="utf-8") as fh:
        fh.write('{"type":"FeatureCollection","features":[\n')
        for i, feat in enumerate(fc["features"]):
            fh.write(json.dumps(feat, separators=(",", ":"), sort_keys=True))
            fh.write(",\n" if i < len(fc["features"]) - 1 else "\n")
        fh.write("]}\n")


def fetch_population(key):
    """GEOID -> ACS 5-year total population, one keyed request per state."""
    out = {}
    for state in sorted(STATE_FIPS):
        raw = fetch(
            f"{ACS_ROOT}/{ACS_VINTAGE}/acs/acs5",
            {
                "get": ACS_POPULATION_TABLE,
                "for": "county:*",
                "in": f"state:{state}",
                "key": key,
            },
        )
        rows = json.loads(raw)
        header, body = rows[0], rows[1:]
        pop_i = header.index(ACS_POPULATION_TABLE)
        st_i, cty_i = header.index("state"), header.index("county")
        for row in body:
            geoid = f"{row[st_i]:0>2}{row[cty_i]:0>3}"
            out[geoid] = int(row[pop_i])
    return out


def wobble(fips):
    """Deterministic per-county multiplier in [0.85, 1.15). Hashed from the FIPS so a
    re-run reproduces the CSV byte for byte."""
    digest = hashlib.blake2b(fips.encode(), digest_size=8).digest()
    unit = int.from_bytes(digest, "big") / 2**64
    return WOBBLE_LO + WOBBLE_SPAN * unit


def build_counts(names, pops):
    """[(fips, name, state, population, count, rate_per_1k)], ranked asc
```

### Core Architecture Module: `src/cmd/profile/formula_engine.rs`
```
//! Native Rust formula engine for `qsv profile`.
//!
//! Evaluates the spec's `formula` / `suggestion_formula` templates against
//! the qsv-built analysis context using `minijinja` as the template engine.
//! Helpers (filters + globals) live in `formula_helpers.rs` and are ported
//! from DP+'s `jinja2_helpers.py`.
//!
//! Replaces the previous PyO3-based `py_engine.rs` so `qsv profile` no
//! longer requires a host Python interpreter or the `jinja2` package.
//! External API (`evaluate_spec`, `FormulaResult`) is preserved bit-for-bit
//! so the rest of the profile pipeline (`profile.rs::run`,
//! `merge_formula_results`) is untouched.

use minijinja::{Environment, value::Serde};
use serde::{Deserialize, Serialize};
use serde_json::Value;

#[cfg(test)]
use super::spec;
use super::{formula_helpers, spec::Spec, sql_backend::SqlBackend};
use crate::CliResult;

/// One formula extracted from a scheming Field, ready to evaluate.
#[derive(Debug, Serialize)]
struct FormulaSpec<'a> {
    field_name: &'a str,
    /// `"formula"` or `"suggestion_formula"`.
    kind:       &'static str,
    /// `"dataset"` or `"resource"`.
    scope:      &'static str,
    template:   &'a str,
}

/// One result entry returned from formula evaluation.
///
/// The `_traceback` field is populated only when a formula render fails;
/// the underscore prefix mirrors the Python convention preserved across
/// the serde round-trip via explicit rename for wire-shape stability.
#[derive(Debug, Deserialize, Serialize)]
pub struct FormulaResult {
    pub field_name: String,
    pub kind:       String,
    pub scope:      String,
    pub value:      Option<Value>,
    pub error:      Option<String>,
    #[serde(
        rename = "_traceback",
        default,
        skip_serializing_if = "Option::is_none"
    )]
    pub traceback:  Option<String>,
}

/// Evaluate every `formula` / `suggestion_formula` in `spec` against
/// `context`. Returns one `FormulaResult` per template encountered.
/// If the spec has no formulas, returns `Ok(vec![])` without building
/// the template environment.
///
/// `sql_backend`, when provided, installs a Polars-backed SQL backend so
/// the SQL-requiring helpers (`temporal_resolution`,
/// `guess_accrual_periodicity`) can query the input CSV. Callers build
/// the backend so they can apply the profile's CSV parsing options
/// (delimiter, header presence). The backend is uninstalled before this
/// function returns.
///
/// Errors during render are NOT fatal — they surface as `error` strings
/// on the corresponding entry, so a failing formula in one field does
/// not abort the whole profile pass.
pub fn evaluate_spec(
    spec: &Spec,
    context: &Value,
    sql_backend: Option<SqlBackend>,
) -> CliResult<Vec<FormulaResult>> {
    // 1. flatten spec into a Vec<FormulaSpec>
    let mut formulas: Vec<FormulaSpec> = Vec::new();
    for f in spec.real_dataset_fields() {
        push_if_some(&mut formulas, f, "dataset");
    }
    for f in spec.real_resource_fields() {
        push_if_some(&mut formulas, f, "resource");
    }
    if formulas.is_empty() {
        return Ok(Vec::new());
    }

    // 2. install the SQL backend for the duration of this call.
    formula_helpers::set_sql_backend(sql_backend);

    // 3. build the minijinja environment with all helpers registered.
    let mut env = Environment::new();
    formula_helpers::register(&mut env);

    // 4. convert the context JSON Value into a minijinja Value once.
    let mj_context = minijinja::Value::from(Serde(context));

    // 5. evaluate each formula
    let mut out: Vec<FormulaResult> = Vec::with_capacity(formulas.len());
    for f in formulas {
        let mut entry = FormulaResult {
            field_name: f.field_name.to_string(),
            kind:       f.kind.to_string(),
            scope:      f.scope.to_string(),
            value:      None,
            error:      None,
            traceback:  None,
        };
        match render_template(&env, f.template, &mj_context) {
            Ok(rendered) => {
                let normalized = if f.kind == "suggestion_formula" {
                    normalize_suggestion(&rendered)
                } else {
                    Some(rendered)
                };
                entry.value = normalized.map(Value::String);
            },
            Err(err) => {
                entry.error = Some(format_minijinja_error(&err));
                entry.traceback = Some(format_minijinja_traceback(&err));
            },
        }
        out.push(entry);
    }

    // 6. clear the SQL backend so a later call without csv_path doesn't see stale state.
    formula_helpers::set_sql_backend(None);

    Ok(out)
}

/// Render a template source against the prebuilt context.
fn render_template(
    env: &Environment,
    template_src: &str,
    context: &minijinja::Value,
) -> Result<String, minijinja::Error> {
    let tmpl = env.template_from_str(template_src)?;
    tmpl.render(context)
}

/// Suggestion outputs are "soft" — a render that produces empty/whitespace
/// or the literal string `"None"` should surface as JSON `null` so
/// downstream consumers can treat "no useful suggestion" uniformly. Hard
/// `formula` results are left untouched: an explicit `""` may be the
/// intended value.
fn normalize_suggestion(value: &str) -> Option<String> {
    let stripped = value.trim();
    if stripped.is_empty() || stripped == "None" {
        None
    } else {
        Some(value.to_string())
    }
}

/// Short single-line error message — `TypeName: message`.
fn format_minijinja_error(err: &minijinja::Error) -> String {
    format!("{}: {}", err.kind(), err)
}

/// Multi-line debug traceback (minijinja captures source span + the
/// error chain). Mirrors Python's `traceback.format_exc(limit=2)` shape
/// so existing roborev regression test `_traceback round-trip` passes.
fn format_minijinja_traceback(err: &minijinja::Error) -> String {
    // {:#?} on a minijinja::Error includes the full chain + template
    // source location, which is what we want for diagnosis.
    format!("{err:#?}")
}

fn push_if_some<'a>(
    out: &mut Vec<FormulaSpec<'a>>,
    field: &'a super::spec::Field,
    scope: &'static str,
) {
    let Some(name) = field.field_name.as_deref() else {
        return;
    };
    if let Some(t) = field.formula.as_deref()
        && !t.trim().is_empty()
    {
        out.push(FormulaSpec {
            field_name: name,
            kind: "formula",
            scope,
            template: t,
        });
    }
    if let Some(t) = field.suggestion_formula.as_deref()
        && !t.trim().is_empty()
    {
        out.push(FormulaSpec {
            field_name: name,
            kind: "suggestion_formula",
            scope,
            template: t,
        });
    }
}

#[cfg(test)]
mod tests {
    use serde_json::json;

    use super::*;

    #[test]
    fn normalize_suggestion_coerces_empty_and_none() {
        assert_eq!(normalize_suggestion(""), None);
        assert_eq!(normalize_suggestion("   \n  "), None);
        assert_eq!(normalize_suggestion("None"), None);
        assert_eq!(normalize_suggestion("  None  "), None);
        assert_eq!(normalize_suggestion("hello"), Some("hello".to_string()));
        assert_eq!(normalize_suggestion("none"), Some("none".to_string()));
    }

    #[test]
    fn empty_spec_returns_empty_results() {
        let spec =
            spec::load_from_str("scheming_version: 2\ndataset_type: test\n", "test").unwrap();
        let ctx = json!({});
        let results = evaluate_spec(&spec, &ctx, None).unwrap();
        assert!(results.is_empty());
    }

    #[test]
    fn formula_with_undefined_var_renders_empty() {
        // minijinja's default Undefined behaves like Jinja2's default —
        // attribute access on a defined-but-empty object renders empty.
        let yaml = "
scheming_version: 2
dataset_type: test
dataset_fields:
  - field_name: greeting
    suggestion_formula: 'Hello {{ package.title }}'
";
        let spec = spec::load_from_str(yaml, "test").unwrap();
        let ctx = json!({"package": {}}); // package exists, title is undefined
        let results = evaluate_spec(&spec, &ctx, None).unwrap();
        assert_eq!(results.len(), 1);
        // "Hello " trimmed is "Hello" — non-empty, survives normalization.
        assert_eq!(
            results[0].value.as_ref().and_then(|v| v.as_str()),
            Some("Hello "),
            "got error: {:?}",
            results[0].error
        );
        assert!(results[0].error.is_none());
    }

    #[test]
    fn formula_error_surfaces_in_traceback() {
        let yaml = "
scheming_version: 2
dataset_type: test
dataset_fields:
  - field_name: bad
    suggestion_formula: '{{ undefined_function() }}'
";
        let spec = spec::load_from_str(yaml, "test").unwrap();
        let ctx = json!({});
        let results = evaluate_spec(&spec, &ctx, None).unwrap();
        assert_eq!(results.len(), 1);
        assert!(results[0].error.is_some(), "expected error to be set");
        assert!(
            results[0].traceback.is_some(),
            "expected _traceback to be set"
        );
        assert!(results[0].value.is_none());
    }
}

```

### Core Architecture Module: `src/cmd/scoresql.rs`
```
pub(crate) static USAGE: &str = r#"
Analyze a SQL query against CSV file caches (stats, moarstats, frequency) to produce a
performance score with actionable optimization suggestions BEFORE running the query.

Accepts the same input/SQL arguments as sqlp. Outputs a human-readable performance report
(default) or JSON (--json). Supports Polars mode (default) and DuckDB mode (--duckdb).

The report shows the query plan (EXPLAIN output from Polars or DuckDB) next to the score.

Scoring factors include:
  * Type optimization (String columns compared with numbers)
  * Join key cardinality and data distribution
  * Filter selectivity from frequency cache
  * Query anti-pattern detection (SELECT *, missing LIMIT, cartesian joins, etc.)
  * Infrastructure checks (index files, cache freshness)

Caches are auto-generated when missing:
  * stats cache via `qsv stats --everything --stats-jsonl`
  * frequency cache via `qsv frequency --frequency-jsonl`

Examples:

  # Score a simple filter query against a single CSV file
  $ qsv scoresql data.csv "SELECT * FROM data WHERE col1 > 10"

  # Output the score report as JSON instead of the default human-readable format
  $ qsv scoresql --json data.csv "SELECT col1, col2 FROM data ORDER BY col1"

  # Score a join query across two CSV files
  $ qsv scoresql data.csv data2.csv "SELECT * FROM data JOIN data2 ON data.id = data2.id"

  # Use DuckDB for query plan analysis instead of Polars
  $ qsv scoresql --duckdb data.csv "SELECT * FROM data WHERE status = 'active'"

  # Use _t_N aliases just like sqlp (see sqlp documentation)
  $ qsv scoresql data.csv data2.csv "SELECT * FROM _t_1 JOIN _t_2 ON _t_1.id = _t_2.id"

  # Score a query from a SQL script file (only the last query is scored)
  $ qsv scoresql data.csv script.sql

For more examples, see https://github.com/dathere/qsv/blob/master/tests/test_scoresql.rs.
See also https://github.com/dathere/qsv/wiki/SQL-and-Polars#scoresql

Usage:
    qsv scoresql [options] <input>... <sql>
    qsv scoresql --help

scoresql arguments:
    input                     The CSV file/s to analyze. Use '-' for standard input.
                              If input is a directory, all files in the directory will
                              be read as input.
                              If the input is a file with a '.infile-list' extension,
                              the file will be read as a list of input files.

    sql                       The SQL query to score/analyze.
                              If the query ends with ".sql", it will be read as a
                              SQL script file, with single-line "--" comments stripped.
                              If the script has multiple queries separated by ";",
                              only the last non-empty query is scored.

scoresql options:
    --json                    Output results as JSON instead of human-readable report.
    --duckdb                  Use DuckDB for query plan analysis instead of Polars.
                              Requires DuckDB 1.2 or later.
                              Uses the QSV_DUCKDB_PATH environment variable if set,
                              otherwise looks for "duckdb" in PATH.
    --try-parsedates          Automatically try to parse dates/datetimes and time.
    --infer-len <arg>         Number of rows to scan when inferring schema.
                              [default: 10000]
    --ignore-errors           Ignore errors when parsing CSVs.
    --truncate-ragged-lines   Truncate lines with more fields than the header.

Common options:
    -h, --help                Display this message
    -o, --output <file>       Write output to <file> instead of stdout.
    -d, --delimiter <arg>     The field delimiter for reading CSV data.
                              Must be a single character. (default: ,)
    -q, --quiet               Do not print informational messages to stderr.
"#;

use std::{
    borrow::Cow,
    env,
    fmt::Write as FmtWrite,
    io::{Read, Write},
    path::{Path, PathBuf},
    process::Command,
    sync::OnceLock,
};

use foldhash::{HashMap, HashMapExt};
use polars::prelude::*;
use serde::{Deserialize, Serialize};

use crate::{CliResult, cmd::joinp::path_delim, config::Delimiter, util};

#[derive(Deserialize, Clone)]
struct Args {
    arg_input:                  Vec<PathBuf>,
    arg_sql:                    String,
    flag_json:                  bool,
    flag_duckdb:                bool,
    flag_try_parsedates:        bool,
    flag_infer_len:             usize,
    flag_ignore_errors:         bool,
    flag_truncate_ragged_lines: bool,
    flag_output:                Option<String>,
    flag_delimiter:             Option<Delimiter>,
    flag_quiet:                 bool,
}

// ── Scoring constants ──────────────────────────────────────────────────────

const MAX_SCORE: u32 = 100;
const WEIGHT_TYPE_OPT: u32 = 20;
const WEIGHT_JOIN_CARD: u32 = 20;
const WEIGHT_FILTER_SEL: u32 = 20;
const WEIGHT_DATA_DIST: u32 = 20;
const WEIGHT_PATTERNS: u32 = 20;

static DUCKDB_PATH: OnceLock<String> = OnceLock::new();

// remove full-line comments starting with "--"
// NOTE: inline trailing comments (e.g., `SELECT 1 -- comment`) are not stripped
static COMMENT_REGEX: std::sync::LazyLock<regex::Regex> =
    std::sync::LazyLock::new(|| regex::Regex::new(r"(?m)^\s*--.*$").unwrap());

// ── Output structs ─────────────────────────────────────────────────────────

#[derive(Serialize)]
struct ScoreReport {
    score:        u32,
    max_score:    u32,
    rating:       String,
    plan:         String,
    breakdown:    Vec<ScoreBreakdown>,
    suggestions:  Vec<String>,
    cache_status: CacheStatus,
}

#[derive(Serialize)]
struct ScoreBreakdown {
    category: String,
    score:    u32,
    max:      u32,
    detail:   String,
}

#[derive(Serialize)]
struct CacheStatus {
    stats_available:     Vec<String>,
    stats_missing:       Vec<String>,
    frequency_available: Vec<String>,
    frequency_missing:   Vec<String>,
    index_available:     Vec<String>,
    index_missing:       Vec<String>,
}

// ── Parsed SQL info ────────────────────────────────────────────────────────

struct SqlInfo {
    has_select_star:  bool,
    has_order_by:     bool,
    has_limit:        bool,
    has_join:         bool,
    has_where:        bool,
    has_subquery:     bool,
    where_columns:    Vec<String>,
    /// `(column, optional_literal)` pairs from `col OP literal` predicates in
    /// the WHERE clause. The literal is `Some` when the right-hand side is a
    /// quoted string, a number, or one of the SQL keyword literals
    /// `TRUE`/`FALSE`/`NULL`; bare identifiers are intentionally excluded so
    /// `a.x = b.y` doesn't masquerade as a value lookup. `None` is reserved
    /// for future predicate types where no literal can be extracted.
    ///
    /// Keyword vs string literals are tagged via [`WhereLiteral`] so that
    /// `WHERE col = NULL` and `WHERE col = 'NULL'` get different lookup
    /// semantics in `score_filter_selectivity` — the former matches empty
    /// frequency-cache cells, the latter only the literal string `"NULL"`.
    where_predicates: Vec<(String, Option<WhereLiteral>)>,
    join_columns:     Vec<String>,
    order_columns:    Vec<String>,
}

/// Distinguishes SQL keyword literals (`TRUE`/`FALSE`/`NULL`) from regular
/// values so `score_filter_selectivity` can normalize keyword forms (case-
/// insensitive match for booleans, empty-string match for nulls) without
/// affecting quoted strings whose payload happens to be the same word.
#[derive(Clone, Debug)]
enum WhereLiteral {
    /// SQL keyword: `TRUE`, `FALSE`, or `NULL`. Stored as upper-case canonical
    /// form so callers can match with `==`.
    Keyword(String),
    /// Quoted string (already un-escaped). Compared with exact string equality
    /// against frequency-cache values.
    Value(String),
    /// Unquoted numeric literal, kept as written. Matched like `Value`; kept apart
    /// so `score_type_optimization` can flag a String column compared with a number.
    Number(String),
}

// ── Cache data per input file ──────────────────────────────────────────────

struct InputCacheData {
    file_path:      PathBuf,
    table_name:     String,
    stats:          Vec<crate::cmd::stats::StatsData>,
    has_freq_cache: bool,
    has_index:      bool,
    freq_entries:   Vec<FreqEntry>,
}

#[derive(Clone)]
#[allow(dead_code)]
struct FreqEntry {
    field:       String,
    cardinality: u64,
    frequencies: Vec<FreqValue>,
}

#[derive(Clone)]
#[allow(dead_code)]
struct FreqValue {
    value:      String,
    count:      u64,
    percentage: f64,
}

/// A frequency-cache column stored as a single sentinel (`<ALL_UNIQUE>`, `<HIGH_CARDINALITY>`,
/// `<NON_UTF8>`) has no per-value data: its one entry is a marker, not a value covering 100% of
/// rows. It must be neither matched against a WHERE literal (`WHERE col = '<NON_UTF8>'` would
/// "match 100% of rows") nor reported as a skewed top value.
fn is_sentinel_entry(freq: &FreqEntry) -> bool {
    freq.frequencies.len() == 1
        && matches!(
            freq.frequencies[0].value.as_str(),
            "<ALL_UNIQUE>" | "<HIGH_CARDINALITY>" | "<NON_UTF8>"
        )
}

// ════════════════════════════════════════════════════════════════════════════
// run()
// ════════════════════════════════════════════════════════════════════════════

pub fn run(argv: &[&str]) -> CliResult<()> {
    let mut args: Args = util::get_args(USAGE, argv)?;

    let tmpdir = tempfile::tempdir()?;
    // stdin is copied to a temp `stdin.csv`, whose made-up extension must not pick the delimiter
    let mut stdin_input: Option<PathBuf> = None;
    let mut inputs = Vec::with_capacity(args.arg_input.len());
    for (path, source) in util::process_input_with_sources(args.arg_input, &tmpdir, "")? {
        if matches!(source, util::InputSource::Stdin) {
            stdin_input = Some(path.clone());
        }
        inputs.push(path);
    }
   
```

### Core Architecture Module: `src/llmutil.rs`
```
//! Shared helpers for talking to OpenAI API-compatible Large Language Models (LLMs).
//!
//! This module centralizes the low-level HTTP plumbing for chat-completion requests so
//! multiple commands (e.g. `describegpt`, `apply summarize`) can share a single, tested
//! implementation instead of duplicating request-building and response-parsing logic.
//!
//! Higher-level concerns (prompt-file resolution, attribution placeholders, caching) stay
//! in the calling commands; this module only knows how to build a request, POST it to the
//! `/chat/completions` endpoint, and parse the response.

use std::time::Instant;

use reqwest::blocking::{Client, Response};
use serde_json::{Value, json};

use crate::{CliError, CliResult};

/// The parsed result of a chat-completion request.
#[allow(dead_code)]
#[derive(Debug, Default, Clone)]
pub struct LlmResponse {
    /// The completion text (`choices[0].message.content`).
    pub content:           String,
    /// Optional chain-of-thought/reasoning (`choices[0].message.reasoning`), empty if absent.
    pub reasoning:         String,
    pub prompt_tokens:     u64,
    pub completion_tokens: u64,
    pub total_tokens:      u64,
    /// Wall-clock time of the request in milliseconds.
    pub elapsed_ms:        u64,
}

/// Sends an HTTP request using the provided client and parameters.
///
/// # Arguments
///
/// * `client` - The HTTP client used to make the request
/// * `api_key` - Optional API key for authentication via Bearer token
/// * `request_data` - Optional JSON data to include in POST requests
/// * `method` - HTTP method to use ("GET" or "POST")
/// * `url` - The URL to send the request to
///
/// # Errors
///
/// Returns a `CliError` if an unsupported method is used, GET includes data, POST is missing
/// data, the request fails, or the response has a non-success status code.
pub fn send_request(
    client: &Client,
    api_key: Option<&str>,
    request_data: Option<&Value>,
    method: &str,
    url: &str,
) -> CliResult<Response> {
    // Build request based on method
    let mut request = match method {
        "GET" => {
            if request_data.is_some() {
                return fail_clierror!("GET requests cannot include request data");
            }
            client.get(url)
        },
        "POST" => {
            let Some(data) = request_data else {
                return fail_clierror!("POST requests require request data");
            };
            client
                .post(url)
                .header("Content-Type", "application/json")
                .body(data.to_string())
        },
        other => {
            let error_json = json!({ "Unsupported HTTP method": other });
            return fail_clierror!("{error_json}");
        },
    };

    // Add API key header if provided
    if let Some(key) = api_key
        && !key.is_empty()
    {
        request = request.header("Authorization", format!("Bearer {key}"));
    }

    // Send request and handle response
    let response = request.send()?;

    // Check for HTTP error status
    if !response.status().is_success() {
        let status = response.status();
        let output = response
            .text()
            .unwrap_or_else(|_| "Unable to read error response".to_string());
        return fail_clierror!("HTTP {status} error: {output}");
    }

    Ok(response)
}

/// Builds the JSON request body for a chat-completion call.
///
/// Constructs `{"model", "messages", "stream": false}`, includes `max_tokens` only when set
/// (omitted entirely when `None`, since some OpenAI-compatible servers reject a `null` value),
/// and overlays any additional model properties supplied as a JSON object string (`addl_props`).
///
/// # Errors
///
/// Returns a `CliError` if `addl_props` is not valid JSON or is not a JSON object.
pub fn build_request(
    model: &str,
    max_tokens: Option<u32>,
    messages: &Value,
    addl_props: Option<&str>,
) -> CliResult<Value> {
    let mut request_data = json!({
        "model": model,
        "messages": messages,
        "stream": false
    });

    // Only send max_tokens when explicitly set; a `null` value is rejected by some servers,
    // and "unset" is the documented meaning of --max-tokens 0 / localhost.
    if let Some(max_tokens) = max_tokens {
        request_data["max_tokens"] = json!(max_tokens);
    }

    if let Some(addl_props) = addl_props {
        let addl_props_json: Value = serde_json::from_str(addl_props)
            .map_err(|e| CliError::Other(format!("Invalid JSON in --addl-props: {e:?}")))?;

        // If addl_props_json is an object, extend/overlay all its keys into request_data
        if let Some(obj) = addl_props_json.as_object() {
            for (key, value) in obj {
                request_data[key] = value.clone();
            }
        } else {
            return fail_clierror!(
                "--addl-props should be a JSON object mapping keys to values; got: {}",
                addl_props_json
            );
        }
    }

    Ok(request_data)
}

/// Makes a chat-completion request to an OpenAI API-compatible endpoint.
///
/// POSTs to `{base_url}/chat/completions`, parses the completion text, optional reasoning,
/// and token-usage statistics.
///
/// # Errors
///
/// Returns a `CliError` if the request body is invalid, the HTTP request fails, the API
/// returns an error, or the response is missing required fields.
pub fn chat_completion(
    client: &Client,
    base_url: &str,
    api_key: &str,
    model: &str,
    max_tokens: Option<u32>,
    messages: &Value,
    addl_props: Option<&str>,
) -> CliResult<LlmResponse> {
    let request_data = build_request(model, max_tokens, messages, addl_props)?;

    if log::log_enabled!(log::Level::Trace) {
        log::trace!("Request data: {request_data:?}");
    }

    let start_time = Instant::now();
    // trim a trailing '/' so a base_url like ".../v1/" doesn't yield a double-slash path
    let endpoint = format!("{}/chat/completions", base_url.trim_end_matches('/'));
    let response = send_request(
        client,
        Some(api_key),
        Some(&request_data),
        "POST",
        &endpoint,
    )?;

    let response_json: Value = response.json()?;
    if log::log_enabled!(log::Level::Trace) {
        log::trace!("Response: {response_json:?}");
    }

    // If response is an error, surface the error message
    if let Value::Object(ref map) = response_json
        && map.contains_key("error")
    {
        return fail_clierror!("LLM API Error: {}", map["error"]);
    }

    let Some(content) = response_json["choices"]
        .get(0)
        .and_then(|choice| choice["message"]["content"].as_str())
    else {
        return fail_clierror!("Invalid response: missing or malformed completion content");
    };
    // Reasoning is optional - use empty string if not provided
    let reasoning = response_json["choices"]
        .get(0)
        .and_then(|choice| choice["message"]["reasoning"].as_str())
        .unwrap_or("");

    let Some(usage) = response_json["usage"].as_object() else {
        return fail_clierror!("Invalid response: missing or malformed usage");
    };
    let elapsed_ms = start_time.elapsed().as_millis() as u64;

    Ok(LlmResponse {
        content: content.to_string(),
        reasoning: reasoning.to_string(),
        prompt_tokens: usage["prompt_tokens"].as_u64().unwrap_or(0),
        completion_tokens: usage["completion_tokens"].as_u64().unwrap_or(0),
        total_tokens: usage["total_tokens"].as_u64().unwrap_or(0),
        elapsed_ms,
    })
}

```

### Core Architecture Module: `src/util.rs`
```
use std::sync::OnceLock;

use docopt::Docopt;
use serde::de::DeserializeOwned;

use crate::{CliError, CliResult, config::Delimiter, select::SelectColumns};

#[macro_export]
macro_rules! regex_oncelock {
    ($re:literal $(,)?) => {{
        static RE: std::sync::OnceLock<regex::Regex> = std::sync::OnceLock::new();
        #[allow(clippy::regex_creation_in_loops)] // false positive as we use oncelock
        RE.get_or_init(|| regex::Regex::new($re).expect("Invalid regex"))
    }};
}

// safety margin for memory-aware chunking
// (uses 80% of available memory to leave headroom for system operations & other processes)
pub const SAFETY_MARGIN: f64 = 0.8;

static ROW_COUNT: OnceLock<Option<u64>> = OnceLock::new();

pub static QUIET_FLAG: std::sync::atomic::AtomicBool = std::sync::atomic::AtomicBool::new(false);

// Set once at startup by `init_allocator_runtime()` when jemalloc's
// `background_thread` is successfully enabled (Linux; rejected on macOS). When
// true, jemalloc purges freed pages on background threads at no RSS cost, so the
// per-command page-retention lever (`retain_alloc_pages_for_aggregation`) is
// skipped to avoid paying its higher RSS for no additional benefit.
// Only read under the jemalloc-gated retain path / version string; harmless
// elsewhere.
#[allow(dead_code)]
pub static BACKGROUND_THREADS_ACTIVE: std::sync::atomic::AtomicBool =
    std::sync::atomic::AtomicBool::new(false);

// only consumed by non-lite commands (describegpt, lens, python, luau)
#[cfg(not(feature = "lite"))]
pub static FILE_PATH_PREFIX: &str = "file:";

pub type ByteString = Vec<u8>;

#[allow(dead_code)]
#[derive(Clone, Copy, PartialEq, Eq)]
pub enum StatsMode {
    Schema,
    /// Like `Schema`, but additionally computes quartiles (q1/median/q3)
    /// and mode. Used by `qsv profile` so its descriptive-statistics
    /// projection (e.g. the Croissant annotations) can surface the full
    /// extended stat set on a fresh run without a pre-built `--everything`
    /// stats cache.
    ProfileSchema,
    Frequency,
    FrequencyForceStats,
    #[cfg(feature = "polars")]
    PolarsSchema,
    Outliers,
    None,
}

#[allow(dead_code)]
#[derive(serde::Deserialize, Clone)]
pub struct SchemaArgs {
    pub flag_enum_threshold:  u64,
    pub flag_ignore_case:     bool,
    pub flag_strict_dates:    bool,
    pub flag_strict_formats:  bool,
    pub flag_pattern_columns: SelectColumns,
    pub flag_dates_whitelist: String,
    pub flag_prefer_dmy:      bool,
    pub flag_force:           bool,
    pub flag_stdout:          bool,
    pub flag_jobs:            Option<usize>,
    pub flag_polars:          bool,
    pub flag_no_headers:      bool,
    pub flag_delimiter:       Option<Delimiter>,
    pub arg_input:            Option<String>,
    pub flag_memcheck:        bool,
    pub flag_output:          Option<String>,
}

#[inline]
pub fn num_cpus() -> usize {
    num_cpus::get()
}

pub const CARGO_BIN_NAME: &str = env!("CARGO_BIN_NAME");
pub const CARGO_PKG_VERSION: &str = env!("CARGO_PKG_VERSION");

const TARGET: &str = match option_env!("TARGET") {
    Some(target) => target,
    None => "Unknown_target",
};
const QSV_KIND: &str = match option_env!("QSV_KIND") {
    Some(kind) => kind,
    None => "installed",
};

#[cfg(all(feature = "fetch", not(feature = "lite")))]
macro_rules! update_cache_info {
    ($progress:expr_2021, $cache_instance:expr_2021) => {
        use cached::Cached;
        use indicatif::HumanCount;

        let cache = $cache_instance.read();
        let size = cache.cache_size();
        if size > 0 {
            let hits = cache.cache_hits().unwrap_or_default();
            let misses = cache.cache_misses().unwrap_or(1);
            #[allow(clippy::cast_precision_loss)]
            let hit_ratio = (hits as f64 / (hits + misses) as f64) * 100.0;
            let capacity = cache.cache_capacity();
            drop(cache);
            $progress.set_message(format!(
                " of {} records. Cache {:.2}% entries: {} capacity: {}.",
                HumanCount($progress.length().unwrap()),
                hit_ratio,
                HumanCount(size as u64),
                HumanCount(capacity.unwrap() as u64),
            ));
        }
    };
    ($progress:expr_2021, $cache_hits:expr_2021, $num_rows:expr_2021) => {
        use indicatif::HumanCount;

        #[allow(clippy::cast_precision_loss)]
        let hit_ratio = ($cache_hits as f64 / $num_rows as f64) * 100.0;
        $progress.set_message(format!(
            " of {} records. Cache hit ratio: {hit_ratio:.2}%",
            HumanCount($progress.length().unwrap()),
        ));
    };
}

#[cfg(all(feature = "fetch", not(feature = "lite")))]
pub(crate) use update_cache_info;

pub fn get_args<T>(usage: &str, argv: &[&str]) -> CliResult<T>
where
    T: DeserializeOwned,
{
    // `Docopt::deserialize` is just `parse().and_then(ArgvMap::deserialize)`, so splitting
    // it costs nothing and lets the guard see docopt's PARSED values. `parse` is also
    // where --help/--version are detected, so both still short-circuit ahead of the guard.
    let vals = Docopt::new(usage)
        .and_then(|d| {
            d.argv(argv.iter().copied())
                .version(Some(version()))
                .parse()
        })
        .map_err(CliError::from)?;

    check_output_is_not_input(&vals, argv)?;

    vals.deserialize().map_err(CliError::from)
}

pub type Idx = Option<usize>;

mod args;
mod derived_file;
mod envvars;
mod headers;
mod http;
mod index;
mod input;
mod json_out;
mod rows;
mod runtime;
mod special_format;
mod stats_cache;
mod subprocess;
mod update;
mod version;

pub use args::*;
pub use derived_file::*;
pub use envvars::*;
pub use headers::*;
pub use http::*;
pub use index::*;
pub use input::*;
pub use json_out::*;
pub use rows::*;
pub use runtime::*;
pub use special_format::*;
pub use stats_cache::*;
pub use subprocess::*;
pub use update::*;
pub use version::*;

#[cfg(test)]
mod tests;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5222** (2026-12-22): **moarstats/pragmastat use a stale baseline when --stats-options stops stats from writing the stats CSV**
  *Symptoms*: `moarstats` and `pragmastat` read their baseline from `<FILESTEM>.stats.csv`. When that file is stale they rerun `stats` with `--stats-options` and then read the file back. If the options make `stats` not write `<FILESTEM>.stats.csv`, the stale file can survive the rerun and be used as the baseline. The command exits 0 and reports success after its "Recomputing baseline stats..." message.  Reproduced on master at 58b1db936 (after #5218), debug build, macOS.  ### Case 1: `--weight` in `--stats-options` (any directory)  A weighted `stats` run writes `<FILESTEM>.stats.weighted.csv`, so the stale unweighted file is left in place.  ```console $ printf 'v,w\n1,1\n2,1\n3,1\n' > data.csv $ qsv stats --everything data.csv > /dev/null $ sleep 1; printf 'v,w\n100,1\n200,1\n300,1\n' > data.csv $ qsv pragmastat --stats-options "--weight w" --output out.csv data.csv Stats CSV file is older than the input: .../data.stats.csv Recomputing baseline stats... Ran stats command to generate baseline stats... (elapsed: 0.02s) Added 7 pragmastat columns to out.csv $ qsv select 1-7 out.csv field,type,is_ascii,sum,min,max,range v,Integer,,6,1,3,2 w,Integer,,3,1,1,0 ```  `sum`, `min`, `max` and `range` for `v` are those of the old data (6, 1, 3, 2 instead of 600, 100, 300, 200). `moarstats` behaves the same way.  ### Case 2: a cache-discarding threshold in a read-only directory  With `--stats-options "--cache-threshold 0"`, `stats` skips installing the stats CSV (#5217) and tries to remove the existing

- **Issue #5214** (2026-12-20): **stats fails on inputs in read-only directories at the default cache threshold**
  *Symptoms*: ## Summary  `qsv stats` fails when the input CSV is in a directory it can't write to. This happens even with `--cache-threshold 0`, which the help describes as "0 to suppress caching". `stats` always copies its result next to the input as `<stem>.stats.csv` first. With `0`, it then deletes that file.  ## Reproduce  ```console $ mkdir ro && printf 'a,b\n1,x\n2,y\n' > ro/t.csv && chmod 555 ro $ qsv stats --cache-threshold 0 ro/t.csv Could not create a temp file for ro/t.stats.csv in ro: Permission denied (os error 13) $ echo $? 1 ```  - The default threshold (`5000`) fails the same way, even though a run this short would never be cached. - Reading the same file from stdin works (`cat ro/t.csv | qsv stats -c 0`). - Reproduced with released 30.0.0 and with master 6b9099318.  ## Cause  In `run()` (`src/cmd/stats.rs`, master 6b9099318): 1. After every fresh computation, `stats` installs the result from its temp file as `<stem>.stats.csv` next to the input (`DerivedFile::create(&path, &stats_pathbuf, "statscache")`, line 2731). This happens whatever `--cache-threshold` is set to. 2. Only after that does it check `flag_cache_threshold == 0` (or a negative value ending in 5). In that case it removes the file it just installed (`remove_stats_cache_pair`, line 2790).  So "suppress caching" really means "write the cache, then delete it". The time threshold also only decides whether the `.stats.csv.json` sidecar gets written (`create_cache`, line 2816 onward). The stats CSV itself is inst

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

### Incident Patch 1: `2b74db6f` (2026-12-29)
**Commit Message**: fix(sample): don't crash when the --timeseries interval is too large (#5279)

* fix(sample): don't crash when the --timeseries interval is too large

An interval larger than a TimeDelta can hold, such as a sample size of 1e30,
panicked. Very large month and year intervals could also overflow when
converted to days, which release builds turned into a short interval. Use
checked conversions and return a usage error instead.

* docs: add the PR number to the CHANGELOG entry

* test(sample): check the exit status and stderr of one run

* fix(sample): don't crash on a --ts-interval with a multibyte unit

`--ts-interval 5é` panicked because the unit was assumed to be one byte
long. It is now the usual "Invalid time interval unit" usage error.

Also correct a comment in the too-large interval test: the last two
intervals are the ones that overflow an i64.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: dayfarer <[REDACTED_EMAIL]>
Co-authored-by: Joel Natividad <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -115,6 +115,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - `searchset --json` reports the real `total_matches` without `--flag`. It was always `0` unless `--flag` was also given. With an index, `--flag` and `--invert-match` together also reported `0`, and now give the same count as without an index ([#5257](https://github.com/dathere/qsv/pull/5257)).
 - `search` and `searchset` on an indexed CSV with no data rows give the same output and exit code as without an index. They used to write nothing, not even the header row or the `--json` output, and return exit code 0 instead of 1 for no match ([#5259](https://github.com/dathere/qsv/pull/5259)).
 - `sample` no longer crashes when the sample size is too large to allocate memory for, such as `1e30`, and returns all the rows instead. This affected `--stratified`, `--varopt`, `--mergeable-reservoir`, and the default method without an index ([#5271](https://github.com/dathere/qsv/pull/5271)).
+- `sample --timeseries` with an interval too large to represent, such as a sample size of `1e30`, is now a usage error instead of a crash. In release builds, some very large month and year intervals overflowed to a short one instead and gave the wrong rows: `--ts-interval 614891469123651721m` was read as 14 days. An interval ending in a non-ASCII character, such as `5é`, is also an error instead of a crash ([#5279](https://github.com/dathere/qsv/pull/5279)).
 - `sample` on an indexed CSV returns all the rows when the sample size is larger than the number of rows, as it does without an index. It used to fail with "Sample size cannot be larger than population size", after writing only the header row ([#5264](https://github.com/dathere/qsv/pull/5264)).
 - `sample` with a fractional sample size returns the same number of rows with and without an index. With an index, the size was truncated instead of rounded, so `sample 0.5` on 5 rows gave 2 rows instead of 3, and `sample 0.29` on 100 rows gave 28 instead of 29. Seeded fractional samples of an indexed CSV change where the two differ ([#5265](https://github.com/dathere/qsv/pull/5265)).
 - `sample --systematic random` starts at a random record within the first interval. It used to start at either the first record or the one right after the first interval, so with an interval of 10, only records 1, 11, 21 and so on could ever be selected. Seeded `--systematic random` samples change; `--systematic first` is not affected ([#5267](https://github.com/dathere/qsv/pull/5267)).
```

**File**: `src/cmd/sample.rs` (modified, +14/-7)
```diff
@@ -619,7 +619,9 @@ fn parse_time_interval(interval_str: &str) -> CliResult<Duration> {
         );
     }
 
-    let (num_str, unit) = s.split_at(s.len() - 1);
+    // the unit is the last character, which may be more than one byte long
+    let unit_len = s.chars().next_back().map_or(0, char::len_utf8);
+    let (num_str, unit) = s.split_at(s.len() - unit_len);
     let num: i64 = num_str.parse().map_err(|_| {
         format!(
             "Invalid time interval number: {num_str}. Expected format: <number><unit> (e.g., 1h, \
@@ -632,11 +634,13 @@ fn parse_time_interval(interval_str: &str) -> CliResult<Duration> {
     }
 
     let duration = match unit {
-        "h" => Duration::hours(num),
-        "d" => Duration::days(num),
-        "w" => Duration::weeks(num),
-        "m" => Duration::days(num * 30), // Approximate month as 30 days
-        "y" => Duration::days(num * 365), // Approximate year as 365 days
+        "h" => Duration::try_hours(num),
+        "d" => Duration::try_days(num),
+        "w" => Duration::try_weeks(num),
+        // Approximate month as 30 days
+        "m" => num.checked_mul(30).and_then(Duration::try_days),
+        // Approximate year as 365 days
+        "y" => num.checked_mul(365).and_then(Duration::try_days),
         _ => {
             return fail_incorrectusage_clierror!(
                 "Invalid time interval unit: {unit}. Supported units: h (hour), d (day), w \
@@ -645,7 +649,10 @@ fn parse_time_interval(interval_str: &str) -> CliResult<Duration> {
         },
     };
 
-    Ok(duration)
+    duration.map_or_else(
+        || fail_incorrectusage_clierror!("Time interval is too large"),
+        Ok,
+    )
 }
 
 fn parse_timestamp(
```

**File**: `tests/test_sample.rs` (modified, +91/-0)
```diff
@@ -1748,6 +1748,97 @@ fn sample_timeseries_invalid_interval() {
     wrk.assert_err(&mut cmd);
 }
 
+#[test]
+fn sample_timeseries_interval_multibyte_unit() {
+    let wrk = Workdir::new("sample_timeseries_interval_multibyte_unit");
+    wrk.create(
+        "in.csv",
+        vec![
+            svec!["timestamp", "value"],
+            svec!["2024-01-01T00:00:00Z", "10"],
+        ],
+    );
+
+    for (interval, expected) in [
+        ("5é", "Invalid time interval unit: é"),
+        ("5日", "Invalid time interval unit: 日"),
+        ("é", "Invalid time interval number"),
+    ] {
+        let mut cmd = wrk.command("sample");
+        cmd.args(["--timeseries", "timestamp"])
+            .args(["--ts-interval", interval])
+            .arg("1")
+            .arg("in.csv");
+        let got_err = wrk.stderr_on_error(&mut cmd);
+        assert!(got_err.contains(expected), "{interval}: {got_err}");
+    }
+}
+
+#[test]
+fn sample_timeseries_interval_too_large() {
+    let wrk = Workdir::new("sample_timeseries_interval_too_large");
+    wrk.create(
+        "in.csv",
+        vec![
+            svec!["timestamp", "value"],
+            svec!["2024-01-01T00:00:00Z", "10"],
+            svec!["2025-01-01T00:00:00Z", "20"],
+        ],
+    );
+
+    // <sample-size> is treated as hours
+    let mut cmd = wrk.command("sample");
+    cmd.args(["--timeseries", "timestamp"])
+        .arg("1e30")
+        .arg("in.csv");
+    let got_err = wrk.stderr_on_error(&mut cmd);
+    assert!(got_err.contains("Time interval is too large"), "{got_err}");
+
+    // the last two overflow an i64 when converted to days,
+    // the others are just over the largest interval
+    for interval in [
+        "2562047788016h",
+        "106751991168d",
+        "15250284453w",
+        "3558399706m",
+        "292471209y",
+        "614891469123651721m",
+        "50539024859478224y",
+    ] {
+        let mut cmd = wrk.command("sample");
+        cmd.args(["--timeseries", "timestamp"])
+            .args(["--ts-interval", interval])
+            .arg("1")
+            .arg("in.csv");
+        let got_err = wrk.stderr_on_error(&mut cmd);
+        assert!(
+            got_err.contains("Time interval is too large"),
+            "{interval}: {got_err}"
+        );
+    }
+
+    // the largest intervals work, and all the records are in the first one
+    for interval in [
+        "2562047788015h",
+        "106751991167d",
+        "15250284452w",
+        "3558399705m",
+        "292471208y",
+    ] {
+        let mut cmd = wrk.command("sample");
+        cmd.args(["--timeseries", "timestamp"])
+            .args(["--ts-interval", interval])
+            .arg("1")
+            .arg("in.csv");
+        let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+        let expected = vec![
+            svec!["timestamp", "value"],
+            svec!["2024-01-01T00:00:00Z", "10"],
+        ];
+        assert_eq!(got, expected, "{interval}");
+    }
+}
+
 #[test]
 fn sample_timeseries_adaptive_business_hours() {
     let wrk = Workdir::new("sample_timeseries_adaptive_business_hours");
```

---

### Incident Patch 2: `c4ca185d` (2026-12-29)
**Commit Message**: fix(joinp): match keys typed differently in the two files with -i, -z and -N (#5276)

* fix(joinp): match keys typed differently in the two files with -i, -z and -N

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): add PR number

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(joinp): keep the key types for filters and output

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(joinp): don't panic if a key column is listed twice

Also note in the changelog which keys no longer match.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -101,6 +101,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 ### Fixed
 
 - `foreach`: a value was split into several arguments at spaces, and characters such as `:`, `=`, `@` and accented letters were dropped from it. The help's own example, `foreach filename 'rm {}'`, ran `rm my file.txt` for a file named `my file.txt`, deleting `my` and `file.txt` instead. The command is now split before the value is substituted, so a value always stays in one argument, unchanged, and an empty value is an empty argument instead of none. If `{}` is where the program goes and the value is empty, the row is reported as an empty command instead of running the next argument as the program. See Breaking Changes for commands that relied on the splitting. ([#5275](https://github.com/dathere/qsv/pull/5275))
+- `joinp`: with `-i`, `-z` or `-N`, matching rows were silently missing if a join key was read as a number in one file and as text in the other, or as an integer in one and a decimal in the other. `00501` didn't match `00501` if the other file also had `K1A 0B1`, and `3` didn't match `3` if it also had `2.5`. `--left-anti` returned such rows as unmatched. These keys are now matched by their text in the files. **Some keys that used to match no longer do**, when they are typed differently and written differently: `007` in a file of integers and `7` in a file with text keys no longer match with `-i` (add `-z` to match them), and neither do `1.50` and `1.5` with `-i` or `-z`. `join -i` doesn't match these either. `--filter-left`, `--filter-right`, `--sql-filter` and the output still see the key with its type. Without these options, such a join still fails with a type mismatch. ([#5276](https://github.com/dathere/qsv/pull/5276))
 - `describegpt` rejects a file with no data rows before calling the LLM. It used to send the LLM a prompt without any data in it, and return whatever it made up ([#5258](https://github.com/dathere/qsv/pull/5258)).
 - `describegpt --prompt --sql-results` runs more of the SQL that the LLM writes ([#5258](https://github.com/dathere/qsv/pull/5258)):
   - A retried query that quoted the table name (`FROM "data"`) kept the closing quote and failed with a syntax error, in both Polars and DuckDB mode.
```

**File**: `src/cmd/joinp.rs` (modified, +159/-51)
```diff
@@ -670,20 +670,24 @@ impl JoinStruct {
             .collect();
 
         let equi_join = special_join == SpecialJoin::None && jointype != JoinType::Cross;
+        // The columns to compare: the keys, or for keys typed differently in the two files, the
+        // copies with their text in the file (see add_key_text)
+        let left_schema = self.left_lf.collect_schema()?;
+        let left_keys = key_sources(&left_col_names, &left_schema);
+        let right_schema = self.right_lf.collect_schema()?;
+        let right_keys = key_sources(&right_col_names, &right_schema);
         let mut left_text_keys: Vec<&str> = Vec::new();
         let mut right_text_keys: Vec<&str> = Vec::new();
         if equi_join {
-            let schema = self.left_lf.collect_schema()?;
-            left_text_keys = left_col_names
+            left_text_keys = left_keys
                 .iter()
-                .copied()
-                .filter(|n| schema.get(n) == Some(&DataType::String))
+                .map(String::as_str)
+                .filter(|n| left_schema.get(n) == Some(&DataType::String))
                 .collect();
-            let schema = self.right_lf.collect_schema()?;
-            right_text_keys = right_col_names
+            right_text_keys = right_keys
                 .iter()
-                .copied()
-                .filter(|n| schema.get(n) == Some(&DataType::String))
+                .map(String::as_str)
+                .filter(|n| right_schema.get(n) == Some(&DataType::String))
                 .collect();
         }
 
@@ -711,52 +715,54 @@ impl JoinStruct {
         }
 
         // Handle ignore_case, ignore_leading_zeros, and unicode normalization transformations
-        let keys_transformed =
-            if self.ignore_case || self.ignore_leading_zeros || normalization_form.is_some() {
-                let transform_col = |col: Expr| {
-                    let mut transformed = col.cast(DataType::String);
-                    if self.ignore_leading_zeros {
-                        // keep the last zero, so "000" becomes "0", not an empty key
-                        transformed =
-                            transformed
-                                .str()
-                                .replace_all(lit(r"(?s)^0+(.)"), lit("${1}"), false);
-                    }
-                    if self.ignore_case {
-                        transformed = transformed.str().to_lowercase();
-                    }
-                    if let Some(form) = normalization_form {
-                        transformed = transformed.str().normalize(form.clone());
-                    }
-                    transformed
-                };
+        let keys_transformed = if self.ignore_case
+            || self.ignore_leading_zeros
+            || normalization_form.is_some()
+        {
+            let transform_col = |col: Expr| {
+                let mut transformed = col.cast(DataType::String);
+                if self.ignore_leading_zeros {
+                    // keep the last zero, so "000" becomes "0", not an empty key
+                    transformed =
+                        transformed
+                            .str()
+                            .replace_all(lit(r"(?s)^0+(.)"), lit("${1}"), false);
+                }
+                if self.ignore_case {
+                    transformed = transformed.str().to_lowercase();
+                }
+                if let Some(form) = normalization_form {
+                    transformed = transformed.str().normalize(form.clone());
+                }
+                transformed
+            };
 
-                // Apply transformations to one side: add `_qsv-<name>-transformed` columns
-                // to the lazyframe in a single `with_columns` call (so we only clone the
-                // LazyFrame once per side rather than once per join key) and return the
-                // list of expressions pointing at those temp columns so the join runs
-                // against them.
-                let apply_side = |lf: &mut LazyFrame, names: &[&str]| -> Vec<Expr> {
-                    let mut temp_columns = Vec::with_capacity(names.len());
-                    let mut temp_exprs = Vec::with_capacity(names.len());
-                    for name in names {
-                        let temp_col_name = format!("_qsv-{name}-transformed");
-                        temp_columns.push(
-                            transform_col(polars::lazy::dsl::col(*name)).alias(&temp_col_name),
-                        );
-                        temp_exprs.push(polars::lazy::dsl::col(temp_col_name));
-                    }
-                    *lf = lf.clone().with_columns(temp_columns);
-                    temp_exprs
-                };
+            // Apply transformations to one side: add `_qsv-<name>-transformed` columns
+            // to the lazyframe in a single `with_columns` call (so we only clone the
+            // LazyFrame once per side rather than once 
```

**File**: `tests/test_joinp.rs` (modified, +170/-0)
```diff
@@ -4410,3 +4410,173 @@ fn joinp_asof_prefer_dmy_other_files_key_name() {
     assert_eq!(got[1][..2], ["2024-03-05", "2024-03-02"]);
     assert_eq!(got[1].last().unwrap(), "10");
 }
+
+// -i, -z and -N compare keys as text. A key read as a number in one file and as text in the other
+// (here because of K1A 0B1) lost its leading zeros in one file only, so 00501 didn't match 00501.
+// The rows were silently missing, while the same join without these options fails.
+#[test]
+fn joinp_key_transform_with_different_key_types() {
+    let wrk = Workdir::new("joinp_key_transform_with_different_key_types");
+    wrk.create(
+        "left.csv",
+        vec![
+            svec!["zip", "name"],
+            svec!["00501", "Holtsville"],
+            svec!["02134", "Allston"],
+            svec!["10001", "NYC"],
+        ],
+    );
+    wrk.create(
+        "right.csv",
+        vec![
+            svec!["zip", "country"],
+            svec!["00501", "US"],
+            svec!["02134", "US"],
+            svec!["10001", "US"],
+            svec!["K1A 0B1", "CA"],
+        ],
+    );
+
+    // left.csv's zip is a number, output without its zeros, until a cached schema makes it text
+    for (cache_schema, zip1, zip2) in [("0", "501", "2134"), ("1", "00501", "02134")] {
+        let expected = vec![
+            svec!["zip", "name", "zip_right", "country"],
+            svec![zip1, "Holtsville", "00501", "US"],
+            svec![zip2, "Allston", "02134", "US"],
+            svec!["10001", "NYC", "10001", "US"],
+        ];
+        for option in [vec!["-i"], vec!["-z"], vec!["-N", "nfc"]] {
+            let mut cmd = wrk.command("joinp");
+            cmd.args(["--maintain-order", "left_right"])
+                .args(["--cache-schema", cache_schema])
+                .args(&option)
+                .args(["zip", "left.csv", "zip", "right.csv"]);
+            let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+            assert_eq!(got, expected, "{option:?}, --cache-schema {cache_schema}");
+        }
+    }
+
+    // these rows all have a match
+    let mut cmd = wrk.command("joinp");
+    cmd.args(["-i", "--left-anti", "zip", "left.csv", "zip", "right.csv"]);
+    let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+    assert_eq!(got, vec![svec!["zip", "name"]]);
+}
+
+// Keys matched by their text keep their type for the filters: `id > 2` on a number still works
+// when the other file's ids are text.
+#[test]
+fn joinp_key_transform_filters_see_key_types() {
+    let wrk = Workdir::new("joinp_key_transform_filters_see_key_types");
+    wrk.create(
+        "numbers.csv",
+        vec![
+            svec!["id", "x"],
+            svec!["01", "a"],
+            svec!["02", "b"],
+            svec!["03", "c"],
+        ],
+    );
+    wrk.create(
+        "text.csv",
+        vec![
+            svec!["id", "y"],
+            svec!["01", "r"],
+            svec!["02", "s"],
+            svec!["03", "t"],
+            svec!["K1", "u"],
+        ],
+    );
+    let numbers_left = ["id", "numbers.csv", "id", "text.csv"];
+    let numbers_right = ["id", "text.csv", "id", "numbers.csv"];
+    let sql = "SELECT * FROM join_result WHERE id + 1 > 3";
+
+    for option in [vec!["-i"], vec!["-z"], vec!["-N", "nfc"]] {
+        for streaming in [&[][..], &["--streaming"]] {
+            for (filter, files, expected) in [
+                (
+                    ["--filter-left", "id + 1 > 3"],
+                    numbers_left,
+                    ["3", "c", "03", "t"],
+                ),
+                (
+                    ["--filter-right", "id + 1 > 3"],
+                    numbers_right,
+                    ["03", "t", "3", "c"],
+                ),
+                (["--sql-filter", sql], numbers_left, ["3", "c", "03", "t"]),
+            ] {
+                let mut cmd = wrk.command("joinp");
+                cmd.args(&option).args(streaming).args(filter).args(files);
+                let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+                assert_eq!(got[1..], [expected], "{option:?} {streaming:?} {filter:?}");
+            }
+        }
+    }
+}
+
+// An integer key against one with a decimal in any row: 3 became "3" in one file and "3.0" in
+// the other, so nothing matched.
+#[test]
+fn joinp_key_transform_integer_and_float_keys() {
+    let wrk = Workdir::new("joinp_key_transform_integer_and_float_keys");
+    wrk.create("left.csv", vec![svec!["id", "x"], svec!["3", "l"]]);
+    wrk.create(
+        "right.csv",
+        vec![svec!["id", "y"], svec!["3", "r"], svec!["2.5", "t"]],
+    );
+    for option in [vec!["-i"], vec!["-z"], vec!["-N", "nfc"]] {
+        let mut cmd = wrk.command("joinp");
+        cmd.args(&option)
+            .args(["id", "left.csv", "id", "right.csv"]);
+        let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+        assert_eq!(got[1..], [["3", "l", "3.0", "r"]], "{option:?}");
+    }
+}
+
+// Listing a key
```

---

### Incident Patch 3: `a48dcb7e` (2026-12-29)
**Commit Message**: fix(fill): backfill each column with its own first valid value (#5277)

* fix(fill): backfill each column with its own first valid value

With several selected columns, --backfill buffered a row until every
selected column had a value, then filled it with the latest value
memorized for each column. So for a,b with rows (,), (a1,), (a2,b1),
`qsv fill --backfill a,b` wrote a2 in the first row instead of a1. Rows
still buffered at the end of the file had the same problem.

Without --first, the backfill path now also keeps the first valid value
of each column per group and fills the buffered rows' leading empty
values from it. The fast path without --backfill is unchanged, and
--first and --default behave as before.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): cite #5277 for the fill --backfill fix

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -175,6 +175,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - `stats --quantile-method approx` could print Date quartiles and percentiles one day early: the t-digest's estimate was truncated to the previous day when it landed before midnight. Approx Date quantiles are now snapped to the nearest day, so they can move by one day and match exact quantiles more often ([#5187](https://github.com/dathere/qsv/pull/5187)).
 - The Apple Silicon prebuilt binaries no longer contain the build machine's home directory in their embedded source paths ([#5247](https://github.com/dathere/qsv/pull/5247)).
 - `joinp --asof --tolerance` now applies to the `backward` (default) and `forward` strategies too. It was silently ignored unless `--strategy nearest` was set. A duration tolerance such as `5m` on a join key that isn't a date, datetime or time is now a usage error instead of a panic. The help text also said the tolerance was a number of rows, and listed month, quarter and year units and a `_saturating` suffix that Polars rejects ([#5270](https://github.com/dathere/qsv/pull/5270)).
+- `fill --backfill` with several selected columns fills the leading empty values of each column with that column's first valid value, as it does for a single column. It could use a later value: `a,b` rows `,`, `a1,`, `a2,b1` got `a2` in the first row instead of `a1` ([#5277](https://github.com/dathere/qsv/pull/5277)).
 
 ## [30.0.0] - 2026-11-30 🧬 The "Data Twins & Time Buckets" Release ⏱️
 
```

**File**: `src/cmd/fill.rs` (modified, +51/-6)
```diff
@@ -167,20 +167,25 @@ impl GroupKeyConstructor for GroupKeySelection {
 #[derive(Debug)]
 struct GroupValues {
     map:     HashMap<usize, ByteString>,
+    // First valid value of each column, kept only by memorize_with_first
+    // (--backfill without --first) to fill the buffered leading empty values.
+    first:   HashMap<usize, ByteString>,
     default: Option<ByteString>,
 }
 
 impl GroupValues {
     fn new(default: Option<ByteString>) -> Self {
         Self {
             map: HashMap::new(),
+            first: HashMap::new(),
             default,
         }
     }
 }
 
 trait GroupMemorizer {
     fn fill(&self, selection: &Selection, record: ByteRecord) -> ByteRecord;
+    fn fill_leading(&self, selection: &Selection, record: ByteRecord) -> ByteRecord;
     fn fill_into(
         &self,
         select_set: &HashSet<usize>,
@@ -189,6 +194,7 @@ trait GroupMemorizer {
     );
     fn memorize(&mut self, selection: &Selection, record: &csv::ByteRecord);
     fn memorize_first(&mut self, selection: &Selection, record: &csv::ByteRecord);
+    fn memorize_with_first(&mut self, selection: &Selection, record: &csv::ByteRecord);
 }
 
 impl GroupMemorizer for GroupValues {
@@ -198,6 +204,16 @@ impl GroupMemorizer for GroupValues {
         }
     }
 
+    // Like memorize, but also keeps the first valid value of each column, which
+    // --backfill needs for the leading empty values of the buffered rows.
+    fn memorize_with_first(&mut self, selection: &Selection, record: &csv::ByteRecord) {
+        for &col in selection.iter().filter(|&col| !record[*col].is_empty()) {
+            if self.map.insert(col, record[col].to_vec()).is_none() {
+                self.first.insert(col, record[col].to_vec());
+            }
+        }
+    }
+
     fn memorize_first(&mut self, selection: &Selection, record: &csv::ByteRecord) {
         for &col in selection.iter().filter(|&col| !record[*col].is_empty()) {
             self.map.entry(col).or_insert_with(|| record[col].to_vec());
@@ -250,12 +266,39 @@ impl GroupMemorizer for GroupValues {
             .map(|(_, field)| field)
             .collect()
     }
+
+    // Fill a buffered row. Its empty values in the selected columns are the
+    // leading ones (any later ones were filled when the row was buffered), so
+    // they get the first valid value of their column. With --first, `first` is
+    // empty and `map` already holds the first values.
+    fn fill_leading(&self, selection: &Selection, record: ByteRecord) -> ByteRecord {
+        record
+            .into_iter()
+            .enumerate()
+            .map_selected(selection, |(col, field)| {
+                (
+                    col,
+                    if field.is_empty() {
+                        self.first
+                            .get(&col)
+                            .or_else(|| self.map.get(&col))
+                            .cloned()
+                            .unwrap_or(field)
+                    } else {
+                        field
+                    },
+                )
+            })
+            .map(|(_, field)| field)
+            .collect()
+    }
 }
 
 enum MemorizeKind {
     None,
     First,
     Latest,
+    LatestWithFirst,
 }
 
 struct Filler {
@@ -302,10 +345,11 @@ impl Filler {
 
         // Precompute O(1) selected-column membership lookup for the fast path.
         let select_set: HashSet<usize> = self.select.iter().copied().collect();
-        let memorize_kind = match (self.default_value.is_some(), self.first) {
-            (true, _) => MemorizeKind::None,
-            (false, true) => MemorizeKind::First,
-            (false, false) => MemorizeKind::Latest,
+        let memorize_kind = match (self.default_value.is_some(), self.first, self.backfill) {
+            (true, ..) => MemorizeKind::None,
+            (false, true, _) => MemorizeKind::First,
+            (false, false, false) => MemorizeKind::Latest,
+            (false, false, true) => MemorizeKind::LatestWithFirst,
         };
 
         while rdr.read_byte_record(&mut record)? {
@@ -326,6 +370,7 @@ impl Filler {
                 MemorizeKind::None => {},
                 MemorizeKind::First => group.memorize_first(&self.select, &record),
                 MemorizeKind::Latest => group.memorize(&self.select, &record),
+                MemorizeKind::LatestWithFirst => group.memorize_with_first(&self.select, &record),
             }
 
             // Fast path: without --backfill we never buffer, so we can write the
@@ -345,7 +390,7 @@ impl Filler {
             } else {
                 if let Some(rows) = self.buffer.remove(&key) {
                     for buffered_row in rows {
-                        wtr.write_record(group.fill(&self.select, buffered_row).iter())?;
+                        wtr.write_record(group.fill_leading(&self.select, buffered_row).iter())?;
                     }
                 }
                 wtr.write_record(row.iter())?;
@@ -358,7 +403,7 @@ impl Filler {
 
```

**File**: `tests/test_fill.rs` (modified, +141/-0)
```diff
@@ -214,6 +214,147 @@ fn fill_default_overrides_first() {
     compare_column(&got, &expected, 0, true);
 }
 
+#[test]
+fn fill_backfill_multiple_columns() {
+    // Regression: with several selected columns, each leading empty value must
+    // get the first valid value of its own column, not the latest one memorized
+    // by the time the buffered row is flushed.
+    let wrk = Workdir::new("fill_backfill_multiple_columns");
+    wrk.create(
+        "in.csv",
+        vec![
+            svec!["a", "b"],
+            svec!["", ""],
+            svec!["a1", ""],
+            svec!["", ""],
+            svec!["a2", "b1"],
+            svec!["", ""],
+            svec!["a3", "b2"],
+        ],
+    );
+
+    let mut cmd = wrk.command("fill");
+    cmd.arg("--backfill").arg("--").arg("a,b").arg("in.csv");
+
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["a", "b"],
+        svec!["a1", "b1"],
+        svec!["a1", "b1"],
+        svec!["a1", "b1"],
+        svec!["a2", "b1"],
+        svec!["a2", "b1"],
+        svec!["a3", "b2"],
+    ];
+    assert_eq!(got, expected);
+}
+
+#[test]
+fn fill_backfill_multiple_columns_end_of_file() {
+    // Rows still buffered at the end of the file (column b never has a value)
+    // must also get the first valid value of column a.
+    let wrk = Workdir::new("fill_backfill_multiple_columns_end_of_file");
+    wrk.create(
+        "in.csv",
+        vec![
+            svec!["a", "b"],
+            svec!["", ""],
+            svec!["a1", ""],
+            svec!["", ""],
+            svec!["a2", ""],
+        ],
+    );
+
+    let mut cmd = wrk.command("fill");
+    cmd.arg("--backfill").arg("--").arg("a,b").arg("in.csv");
+
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["a", "b"],
+        svec!["a1", ""],
+        svec!["a1", ""],
+        svec!["a1", ""],
+        svec!["a2", ""],
+    ];
+    assert_eq!(got, expected);
+}
+
+#[test]
+fn fill_backfill_multiple_columns_groupby() {
+    // Within each group, leading empty values get the first valid value of
+    // their own column in that group. The groups are contiguous here so the
+    // output order is the input order.
+    let wrk = Workdir::new("fill_backfill_multiple_columns_groupby");
+    wrk.create(
+        "in.csv",
+        vec![
+            svec!["g", "a", "b"],
+            svec!["x", "", ""],
+            svec!["x", "a1", ""],
+            svec!["x", "a2", "b1"],
+            svec!["x", "", ""],
+            svec!["y", "", ""],
+            svec!["y", "c1", ""],
+            svec!["y", "c2", ""],
+        ],
+    );
+
+    let mut cmd = wrk.command("fill");
+    cmd.args(["-g", "g"])
+        .arg("--backfill")
+        .arg("--")
+        .arg("a,b")
+        .arg("in.csv");
+
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["g", "a", "b"],
+        svec!["x", "a1", "b1"],
+        svec!["x", "a1", "b1"],
+        svec!["x", "a2", "b1"],
+        svec!["x", "a2", "b1"],
+        svec!["y", "c1", ""],
+        svec!["y", "c1", ""],
+        svec!["y", "c2", ""],
+    ];
+    assert_eq!(got, expected);
+}
+
+#[test]
+fn fill_backfill_first_multiple_columns() {
+    // --first with --backfill was already right; keep it that way.
+    let wrk = Workdir::new("fill_backfill_first_multiple_columns");
+    wrk.create(
+        "in.csv",
+        vec![
+            svec!["a", "b"],
+            svec!["", ""],
+            svec!["a1", ""],
+            svec!["", ""],
+            svec!["a2", "b1"],
+            svec!["", ""],
+        ],
+    );
+
+    let mut cmd = wrk.command("fill");
+    cmd.arg("--backfill")
+        .arg("--first")
+        .arg("--")
+        .arg("a,b")
+        .arg("in.csv");
+
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["a", "b"],
+        svec!["a1", "b1"],
+        svec!["a1", "b1"],
+        svec!["a1", "b1"],
+        svec!["a2", "b1"],
+        svec!["a1", "b1"],
+    ];
+    assert_eq!(got, expected);
+}
+
 #[test]
 fn fill_default() {
     let wrk = Workdir::new("fill_default").flexible(true);
```

#### Recent Merged Pull Requests:
- **PR #5279** (2026-12-29): fix(sample): don't crash when the --timeseries interval is too large (@dayfarer)
- **PR #5278** (2026-12-29): build: bump MSRV to 1.101, set trim-paths and install.profile (@jqnatividad)
- **PR #5277** (2026-12-29): fix(fill): backfill each column with its own first valid value (@Shubham0523)
- **PR #5276** (2026-12-29): fix(joinp): match keys typed differently in the two files with -i, -z and -N (@prygw)
- **PR #5275** (2026-12-29): fix(foreach): keep a substituted value in one argument (@prygw)
- **PR #5274** (2026-12-29): ci(macos): merge the two macOS test workflows and run them manually (@jqnatividad)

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

## X. sample): don't crash when the --timeseries interval is too large

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2b74db6f`: sample): don't crash when the --timeseries interval is too large. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- `sample --timeseries` with an interval too large to represent, such as a sample size of `1e30`, is now a usage error instead of a crash. In release builds, some very large month and year intervals overflowed to a short one instead and gave the wrong rows: `--ts-interval 614891469123651721m` was read as 14 days. An interval ending in a non-ASCII character, such as `5é`, is also an error instead of a crash ([#5279](https://github.com/dathere/qsv/pull/5279)).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2b74db6f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

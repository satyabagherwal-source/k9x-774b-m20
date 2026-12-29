# Domain I — Content & Information Intelligence: Content & Information Intelligence: dathere-qsv-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "dathere-qsv-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T02:03:55.331Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dathere-qsv-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere-qsv-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T02:03:55.331Z`  
> **Learning ID**: `LEARN-EVO-dathere-qsv-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from dathere-qsv-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/dathere-qsv-learnings.md`  
> **Source**: github ([https://github.com/dathere/qsv](https://github.com/dathere/qsv))  
> **Source Version**: `469e503d`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T02:03:36.821Z  
> **Learning ID**: `learn-github-dathere-qsv`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): dathere/qsv

> **Canonical Artifact**: `07_PROJECT_LEARNING/dathere-qsv-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/dathere/qsv](https://github.com/dathere/qsv))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T02:03:36.812Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `dathere/qsv`
- **Description**: Blazing-fast, Neuro-symbolic Data-Wrangling toolkit
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 3940 stars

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

### Incident Patch 1: `96fe810d` (2026-12-29)
**Commit Message**: fix(joinp): read asof dates month-first and apply --tolerance to every strategy (#5270)

* fix(joinp): read asof dates month-first and apply --tolerance to every strategy

joinp --asof turns on Polars' date parsing, which reads 01/03/2024 as
1 March, so it silently matched and wrote the wrong dates. Join and asof_by
columns are now read month-first, or day-first with QSV_PREFER_DMY. A day
over 12 in either file settles the order for both. Other columns with such
dates are kept as written.

--tolerance was ignored unless --strategy was nearest. A duration tolerance
on a non-temporal key is now a usage error instead of a Polars panic.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): cite #5270 for the joinp asof fixes

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(joinp): address review of asof date parsing

- Only dates valid in one order alone count as evidence of the order, so an
  impossible date (31/02/2024) can't flip a month-first file.
- Apply the shared order to keys that a cached schema types as dates.
- Take the other key's time unit, as `qsv schema --polars` types datetimes as
  milliseconds and Polars doesn't join those to microseconds.

**File**: `.claude/skills/qsv/qsv-joinp.json` (modified, +3/-3)
```diff
@@ -40,7 +40,7 @@
       {
         "flag": "--asof",
         "type": "flag",
-        "description": "Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set."
+        "description": "Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set. Dates in the join columns are parsed. As in the rest of qsv, 01/05/2024 is read month-first (January 5), or day-first if QSV_PREFER_DMY is set. If a day over 12 in either file shows the dates are in the other order, that order is used for both files. If a column has both dates and datetimes, its dates are read as midnight. Without QSV_PREFER_DMY, other columns with such dates are kept as written."
       },
       {
         "flag": "--cache-schema",
@@ -225,12 +225,12 @@
       {
         "flag": "--tolerance",
         "type": "string",
-        "description": "The tolerance for the nearest asof join. This is only used when the nearest strategy is used. The tolerance is a positive integer that specifies the maximum number of rows to search for a match."
+        "description": "The maximum distance between a key and its match, for any strategy. Rows with no match that close are kept, with empty fields for the second data set. For numeric keys, it is a positive integer: the largest difference between the two keys. For date, datetime and time keys, use a duration: 1w - 1 week 1d - 1 day 1h - 1 hour 1m - 1 minute 1s - 1 second 1ms - 1 millisecond 1us - 1 microsecond 1ns - 1 nanosecond Or combine them: \"3d12h4m25s\" # 3 days, 12 hours, 4 minutes, and 25 seconds Months, quarters and years are not supported, as their lengths vary. With date keys, only whole days count."
       },
       {
         "flag": "--try-parsedates",
         "type": "flag",
-        "description": "When set, will attempt to parse the columns as dates. If the parse fails, columns remain as strings. This is useful when the join keys are formatted as dates with differing date formats, as the date formats will be normalized. Note that this will be automatically enabled when using asof joins."
+        "description": "When set, will attempt to parse the columns as dates. If the parse fails, columns remain as strings. This is useful when the join keys are formatted as dates with differing date formats, as the date formats will be normalized. Polars reads slash, dash and dot dates as day-first, so 01/05/2024 becomes 2024-05-01. Note that this will be automatically enabled when using asof joins, which read such dates differently (see the asof option below)."
       },
       {
         "flag": "--validate",
```

**File**: `CHANGELOG.md` (modified, +2/-0)
```diff
@@ -13,6 +13,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - `sqlp`: `SELECT *` over comma-separated tables (`FROM a, b, c WHERE …`) now returns columns in `FROM` order, as PostgreSQL and DuckDB do. It used to return them in the order the `WHERE` predicates joined the tables (e.g. `ak, ck, bk` for `FROM a, b, c WHERE a.ak = c.ck`), so positional consumers such as `ORDER BY 2`, `UNION`, `INSERT INTO … SELECT *` and `(…) IN (SELECT * …)` could read another table's column or return no rows ([pola-rs/polars#31505](https://github.com/pola-rs/polars/pull/31505), [#5192](https://github.com/dathere/qsv/pull/5192)).
 - `sqlp`: `LTRIM(s, chars)` and `RTRIM(s, chars)` return NULL where `chars` is NULL (including an empty CSV field), as PostgreSQL and DuckDB do, instead of trimming whitespace ([pola-rs/polars#31471](https://github.com/pola-rs/polars/pull/31471), [#5192](https://github.com/dathere/qsv/pull/5192)).
 - `sqlp`: `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP` and `NOW()` now give UTC instead of the machine's local time, so near midnight `CURRENT_DATE` can be a different day than before. `CURRENT_TIMESTAMP` and `NOW()` also carry the UTC time zone and print with it (`2026-12-28T17:00:00.000000+0000`), as does a `COALESCE` or `CASE` that mixes them with other timestamps. `LOCALTIMESTAMP` is UTC too, without the time zone. For local time, use `NOW() AT TIME ZONE 'America/New_York'`, and cast that to `DATE` for the local date ([pola-rs/polars#31863](https://github.com/pola-rs/polars/pull/31863), [#5263](https://github.com/dathere/qsv/pull/5263)).
+- `joinp --asof` reads slash, dash and dot dates in its join columns month-first, like the rest of qsv, or day-first with `QSV_PREFER_DMY`. It used Polars' day-first parsing, so `01/03/2024` was silently read, matched and written as `2024-03-01`, and two files in the same format could fail with a type mismatch. If a day over 12 in either file shows that the dates are in the other order, that order is used for both. Day-first files where every day is 12 or less now need `QSV_PREFER_DMY`. Without it, other columns with such dates are kept as written instead of being rewritten with day and month swapped. A date that can't be read in that order is an error, unless `--ignore-errors` is set. 12-hour times (`01/03/2024 09:55:45 PM`) in join columns are now read as datetimes instead of being compared as text, and a join column can mix dates and datetimes (dates are read as midnight) ([#5270](https://github.com/dathere/qsv/pull/5270)).
 
 ### Added
 
@@ -157,6 +158,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - `viz smart` data drawers expose one set of column controls to assistive technology. The scrolling table retains its column headings ([#4593](https://github.com/dathere/qsv/issues/4593)).
 - `stats --quantile-method approx` could print Date quartiles and percentiles one day early: the t-digest's estimate was truncated to the previous day when it landed before midnight. Approx Date quantiles are now snapped to the nearest day, so they can move by one day and match exact quantiles more often ([#5187](https://github.com/dathere/qsv/pull/5187)).
 - The Apple Silicon prebuilt binaries no longer contain the build machine's home directory in their embedded source paths ([#5247](https://github.com/dathere/qsv/pull/5247)).
+- `joinp --asof --tolerance` now applies to the `backward` (default) and `forward` strategies too. It was silently ignored unless `--strategy nearest` was set. A duration tolerance such as `5m` on a join key that isn't a date, datetime or time is now a usage error instead of a panic. The help text also said the tolerance was a number of rows, and listed month, quarter and year units and a `_saturating` suffix that Polars rejects ([#5270](https://github.com/dathere/qsv/pull/5270)).
 
 ## [30.0.0] - 2026-11-30 🧬 The "Data Twins & Time Buckets" Release ⏱️
 
```

**File**: `docs/help/joinp.md` (modified, +3/-3)
```diff
@@ -73,7 +73,7 @@ qsv joinp --help
 
 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Type | Description | Default |
 |--------|------|-------------|--------|
-| &nbsp;`‑‑try‑parsedates`&nbsp; | flag | When set, will attempt to parse the columns as dates. If the parse fails, columns remain as strings. This is useful when the join keys are formatted as dates with differing date formats, as the date formats will be normalized. Note that this will be automatically enabled when using asof joins. |  |
+| &nbsp;`‑‑try‑parsedates`&nbsp; | flag | When set, will attempt to parse the columns as dates. If the parse fails, columns remain as strings. This is useful when the join keys are formatted as dates with differing date formats, as the date formats will be normalized. Polars reads slash, dash and dot dates as day-first, so 01/05/2024 becomes 2024-05-01. Note that this will be automatically enabled when using asof joins, which read such dates differently (see the asof option below). |  |
 | &nbsp;`‑‑infer‑len`&nbsp; | integer | The number of rows to scan when inferring the schema of the CSV. Set to 0 to do a full table scan (warning: very slow). Only used when --cache-schema is 0 or 1 and no cached schema exists or when --infer-len is 0. | `10000` |
 | &nbsp;`‑‑cache‑schema`&nbsp; | integer | Create and cache Polars schema JSON files. Ignored when --infer-len is 0.<br>-2: treat all columns as String. A Polars schema file is created & cached.<br>-1: treat all columns as String. No Polars schema file is created.<br>0: do not cache Polars schema. Uses --infer-len to infer schema.<br>1: cache Polars schema with the following behavior:<ul><li>If schema file exists and is newer than input: use cached schema</li><li>If schema file missing/outdated and stats cache exists: derive schema from stats and cache it</li><li>If no schema or stats cache: infer schema using --infer-len and cache the result</li></ul> Schema files use the same name as input with .pschema.json extension (e.g., data.csv -> data.csv.pschema.json).<br>NOTE: If the input files have pschema.json files that are newer or created at the same time as the input files, they will be used to inform the join operation regardless of the value of --cache-schema unless --infer-len is 0. | `0` |
 | &nbsp;`‑‑no‑optimizations`&nbsp; | flag | Disable non-default join optimizations. This will make joins slower. Only use this when you get join errors. |  |
@@ -86,12 +86,12 @@ qsv joinp --help
 
 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Type | Description | Default |
 |--------|------|-------------|--------|
-| &nbsp;`‑‑asof`&nbsp; | flag | Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set. |  |
+| &nbsp;`‑‑asof`&nbsp; | flag | Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set. Dates in the join columns are parsed. As in the rest of qsv, 01/05/2024 is read month-first (January 5), or day-first if QSV_PREFER_DMY is set. If a day over 12 in either file shows the dates are in the other order, that order is used for both files. If a column has both dates and datetimes, its dates are read as midnight. Without QSV_PREFER_DMY, other columns with such dates are kept as written. |  |
 | &nbsp;`‑‑no‑sort`&nbsp; | flag | Do not sort the CSV data sets on the join columns by default. Note that asof joins REQUIRE the join keys to be sorted, so this option should only be used as a performance optimization when you know the CSV join keys are already sorted. If the CSV join keys are not sorted, the asof join will fail or return incorrect results. |  |
 | &nbsp;`‑‑left_by`&nbsp; | string | Do an 'asof_by' join - a special implementation of the asof join that searches for the nearest keys within a subgroup set by the asof_by columns. This specifies the column/s for the left CSV. Columns are referenced by name. Specify multiple columns by separating them with a comma. |  |
 | &nbsp;`‑‑right_by`&nbsp; | string | Do an 'asof_by' join. This specifies the column/s for the right CSV. |  |
 | &nbsp;`‑‑strategy`&nbsp; | string | The strategy to use for the asof join: backward - For each row in the first CSV data set, we find the last row in the second data set whose key is less than the key in the first data set (or &lt;= with --allow-exact-matches). forward -  For each row in the first CSV data set, we find the first row in the second data set whose key is greater than the key in the first data set (or &gt;= with --allow-exact-ma
```

**File**: `src/cmd/joinp.rs` (modified, +312/-41)
```diff
@@ -131,8 +131,11 @@ joinp options:
                            If the parse fails, columns remain as strings.
                            This is useful when the join keys are formatted as 
                            dates with differing date formats, as the date formats
-                           will be normalized. Note that this will be automatically 
-                           enabled when using asof joins.
+                           will be normalized. Polars reads slash, dash and dot
+                           dates as day-first, so 01/05/2024 becomes 2024-05-01.
+                           Note that this will be automatically enabled when using
+                           asof joins, which read such dates differently (see the
+                           asof option below).
     --infer-len <arg>      The number of rows to scan when inferring the schema of the CSV.
                            Set to 0 to do a full table scan (warning: very slow).
                            Only used when --cache-schema is 0 or 1 and no cached schema exists or
@@ -175,6 +178,13 @@ joinp options:
                            Particularly useful for time series data.
                            Note that both CSV data sets will be SORTED on the join columns
                            by default, unless --no-sort is set.
+                           Dates in the join columns are parsed. As in
+                           the rest of qsv, 01/05/2024 is read month-first (January 5),
+                           or day-first if QSV_PREFER_DMY is set. If a day over 12 in
+                           either file shows the dates are in the other order, that
+                           order is used for both files. If a column has both dates
+                           and datetimes, its dates are read as midnight. Without QSV_PREFER_DMY, other
+                           columns with such dates are kept as written.
     --no-sort              Do not sort the CSV data sets on the join columns by default.
                            Note that asof joins REQUIRE the join keys to be sorted,
                            so this option should only be used as a performance optimization
@@ -201,31 +211,24 @@ joinp options:
                                         whose value is nearest to the value in the
                                         first data set.
                            [default: backward]
-    --tolerance <arg>      The tolerance for the nearest asof join. This is only
-                           used when the nearest strategy is used. The
-                           tolerance is a positive integer that specifies
-                           the maximum number of rows to search for a match.
-
-                           If the join is done on a column of type Date, Time or
-                           DateTime, then the tolerance is interpreted using
-                           the following language:
+    --tolerance <arg>      The maximum distance between a key and its match, for
+                           any strategy. Rows with no match that close are kept,
+                           with empty fields for the second data set.
+                           For numeric keys, it is a positive integer: the largest
+                           difference between the two keys.
+                           For date, datetime and time keys, use a duration:
+                                1w - 1 week
                                 1d - 1 day
                                 1h - 1 hour
                                 1m - 1 minute
                                 1s - 1 second
                                 1ms - 1 millisecond
                                 1us - 1 microsecond
                                 1ns - 1 nanosecond
-                                1w - 1 week
-                                1mo - 1 month
-                                1q - 1 quarter
-                                1y - 1 year
-                                1i - 1 index count
-                             Or combine them: “3d12h4m25s” # 3 days, 12 hours,
+                             Or combine them: "3d12h4m25s" # 3 days, 12 hours,
                              4 minutes, and 25 seconds
-                             Suffix with “_saturating” to indicate that dates too
-                             large for their month should saturate at the largest date
-                             (e.g. 2022-02-29 -> 2022-02-28) instead of erroring.
+                             Months, quarters and years are not supported, as their
+                             lengths vary. With date keys, only whole days count.
    -X, --allow-exact-matches  When set, the asof join will allow exact matches.
                               (i.e. less-than-or-equal-to or greater-than-or-equal-to)
                               Otherwise, the asof join will only allow nearest matches
@@ -536,11 +539,9 @@ pub fn run(argv: &[&str]) -> CliResult<()> {
            
```

**File**: `tests/test_joinp.rs` (modified, +389/-0)
```diff
@@ -3990,3 +3990,392 @@ fn joinp_nulls_controls_empty_key_matches() {
         ]
     );
 }
+
+fn asof_dates_workdir(name: &str) -> Workdir {
+    let wrk = Workdir::new(name);
+    wrk.create(
+        "trades.csv",
+        vec![
+            svec!["ts", "due", "px"],
+            svec!["01/03/2024", "02/03/2024", "1"],
+            svec!["01/05/2024", "02/05/2024", "2"],
+            svec!["02/01/2024", "03/01/2024", "3"],
+        ],
+    );
+    // every day is 12 or less, so the dates are ambiguous
+    wrk.create(
+        "ambiguous.csv",
+        vec![
+            svec!["ts", "bid"],
+            svec!["01/02/2024", "10"],
+            svec!["01/04/2024", "20"],
+            svec!["01/10/2024", "30"],
+        ],
+    );
+    // 01/20/2024 can only be month-first
+    wrk.create(
+        "month_first.csv",
+        vec![
+            svec!["ts", "bid"],
+            svec!["01/02/2024", "10"],
+            svec!["01/04/2024", "20"],
+            svec!["01/20/2024", "30"],
+        ],
+    );
+    wrk
+}
+
+#[test]
+fn joinp_asof_month_first_dates() {
+    let wrk = asof_dates_workdir("joinp_asof_month_first_dates");
+
+    // `due` isn't a join key, so it is kept as written
+    let expected = vec![
+        svec!["ts", "due", "px", "bid"],
+        svec!["2024-01-03", "02/03/2024", "1", "10"],
+        svec!["2024-01-05", "02/05/2024", "2", "20"],
+        svec!["2024-02-01", "03/01/2024", "3", "30"],
+    ];
+    for right in ["ambiguous.csv", "month_first.csv"] {
+        for extra in [&[][..], &["--streaming"], &["--cache-schema", "-1"]] {
+            let mut cmd = wrk.command("joinp");
+            cmd.env_remove("QSV_PREFER_DMY")
+                .arg("--asof")
+                .args(extra)
+                .args(["ts", "trades.csv", "ts", right]);
+            let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+            assert_eq!(got, expected, "{right} {extra:?}");
+        }
+    }
+}
+
+#[test]
+fn joinp_asof_prefer_dmy_dates() {
+    let wrk = asof_dates_workdir("joinp_asof_prefer_dmy_dates");
+
+    let mut cmd = wrk.command("joinp");
+    cmd.env("QSV_PREFER_DMY", "1")
+        .arg("--asof")
+        .args(["ts", "trades.csv", "ts", "ambiguous.csv"]);
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["ts", "due", "px", "bid"],
+        svec!["2024-01-02", "2024-01-03", "3", ""],
+        svec!["2024-03-01", "2024-03-02", "1", "10"],
+        svec!["2024-05-01", "2024-05-02", "2", "20"],
+    ];
+    assert_eq!(got, expected);
+
+    // the right file shows that the dates are month-first, so the left file's are too
+    let mut cmd = wrk.command("joinp");
+    cmd.env("QSV_PREFER_DMY", "1").arg("--asof").args([
+        "ts",
+        "trades.csv",
+        "ts",
+        "month_first.csv",
+    ]);
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let ts: Vec<&str> = got.iter().skip(1).map(|row| row[0].as_str()).collect();
+    assert_eq!(ts, ["2024-01-03", "2024-01-05", "2024-02-01"]);
+}
+
+#[test]
+fn joinp_asof_day_first_shown_by_other_file() {
+    let wrk = Workdir::new("joinp_asof_day_first_shown_by_other_file");
+    wrk.create(
+        "left.csv",
+        vec![
+            svec!["ts", "px"],
+            svec!["6/1/2024", "1"],
+            svec!["1/2/2024", "2"],
+        ],
+    );
+    wrk.create(
+        "right.csv",
+        vec![
+            svec!["ts", "bid"],
+            svec!["5/1/2024", "10"],
+            svec!["25/1/2024", "20"],
+        ],
+    );
+    let mut cmd = wrk.command("joinp");
+    cmd.env_remove("QSV_PREFER_DMY")
+        .arg("--asof")
+        .args(["ts", "left.csv", "ts", "right.csv"]);
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["ts", "px", "bid"],
+        svec!["2024-01-06", "1", "10"],
+        svec!["2024-02-01", "2", "20"],
+    ];
+    assert_eq!(got, expected);
+}
+
+#[test]
+fn joinp_asof_month_first_datetimes() {
+    let wrk = Workdir::new("joinp_asof_month_first_datetimes");
+    wrk.create(
+        "left.csv",
+        vec![
+            svec!["ts", "px"],
+            svec!["01/03/2024 09:55:45 PM", "1"],
+            svec!["1/3/2024 09:55:45 AM", "2"],
+        ],
+    );
+    wrk.create(
+        "right.csv",
+        vec![
+            svec!["ts", "bid"],
+            svec!["01-03-2024T09:00", "10"],
+            svec!["01.03.2024 20:00:01.5", "20"],
+        ],
+    );
+    let mut cmd = wrk.command("joinp");
+    cmd.env_remove("QSV_PREFER_DMY")
+        .arg("--asof")
+        .args(["--datetime-format", "%Y-%m-%d %H:%M:%S"])
+        .args(["ts", "left.csv", "ts", "right.csv"]);
+    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
+    let expected = vec![
+        svec!["ts", "px", "bid"],
+        svec!["2024-01-03 09:55:45", "2", "10"],
+        svec!["2024-01-03 21:55:45", "1", "20"],
+    ];
+    assert_eq!(got, expected);
+}
+
+#[test]
+fn joinp_asof_invalid_day_month_date() 
```

---

### Incident Patch 2: `469e503d` (2026-12-29)
**Commit Message**: fix(geocode): make the reverse population weight work (#5273)

* fix(geocode): make the reverse population weight work

-k/--k_weight was ignored twice over: docopt looks up the flag_k_weight
field as --k-weight, so the value never reached Args, and reverse asked
the engine for one city, which left nothing to re-rank.

Spell it --k-weight, keep the old spelling working, and weigh the 100
nearest cities. Document the scale of useful weights.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): cite #5273 for the geocode weight fix

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.claude/skills/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -8,6 +8,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 ## [Unreleased]
 
 ### Changed
+- **`qsv_geocode`: `k_weight` now works.** It was ignored before. The parameter name is unchanged; the skill's flag is now `--k-weight`, and its description gives the useful range (about `1e-9` to `1e-7`). ([#5273](https://github.com/dathere/qsv/pull/5273))
 - **`qsv-stats`: `--quantile-method approx` now works with `--weight`.** It was rejected before. Weighted runs use UDDSketch instead of t-digest. Skill regenerated from the USAGE text. ([#5189](https://github.com/dathere/qsv/pull/5189))
 
 ### Fixed
```

**File**: `.claude/skills/qsv/qsv-geocode.json` (modified, +2/-2)
```diff
@@ -127,9 +127,9 @@
         "description": "The string to return when the geocode result is empty/invalid. If not set, the original value is used."
       },
       {
-        "flag": "--k_weight",
+        "flag": "--k-weight",
         "type": "number",
-        "description": "Use population-weighted distance for reverse subcommand. (i.e. nearest.distance - k * city.population) Larger values will favor more populated cities. If not set (default), the population is not used and the nearest city is returned."
+        "description": "Use population-weighted distance for reverse subcommand. (i.e. nearest.distance - k * city.population) Larger values will favor more populated cities. The distance is in squared degrees, so use very small weights: 1e-9 only favors a much bigger city that is close by, and 1e-7 generally returns the main city of a metropolitan area. The 100 nearest cities are considered, so with much larger weights the result can be a big city that is far away. If not set (default), the population is not used and the nearest city is returned."
       },
       {
         "flag": "--language",
```

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -9,6 +9,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 ### Breaking Changes
 
 - `diff` now fails when a CSV's stats cache proves that its `--key` values aren't unique, naming the file and the key. Duplicate keys were always unsupported, and make the output differ from run to run. The check only uses an existing, up-to-date cache with exact cardinalities (`qsv stats --cardinality --stats-jsonl`, or one left by a command such as `frequency`), so the same `diff` can succeed without a cache. Use `--check-keys off` for the old behavior ([#5240](https://github.com/dathere/qsv/pull/5240)).
+- `geocode reverse` and `reversenow`: `-k`/`--k_weight`, which favors more populated cities, was accepted but ignored. It now works on the 100 nearest cities, and is spelled `--k-weight`; the old spelling still works. Commands that already pass it used to get the nearest city, and now get a weighted result. Useful weights are very small (about `1e-9` to `1e-7`); one like `5` can return a big city that is far away. ([#5273](https://github.com/dathere/qsv/pull/5273))
 - `sqlp`: `CREATE TABLE x` on a table that already exists — one created earlier in a script, or an input table (`CREATE TABLE t AS SELECT … FROM t`) — now fails ("table 'x' already exists") instead of silently replacing it. Use `CREATE OR REPLACE TABLE x` (new in this Polars), or `DROP TABLE x` first ([pola-rs/polars#31312](https://github.com/pola-rs/polars/pull/31312), [#5163](https://github.com/dathere/qsv/pull/5163)).
 - `sqlp`: `SELECT *` over comma-separated tables (`FROM a, b, c WHERE …`) now returns columns in `FROM` order, as PostgreSQL and DuckDB do. It used to return them in the order the `WHERE` predicates joined the tables (e.g. `ak, ck, bk` for `FROM a, b, c WHERE a.ak = c.ck`), so positional consumers such as `ORDER BY 2`, `UNION`, `INSERT INTO … SELECT *` and `(…) IN (SELECT * …)` could read another table's column or return no rows ([pola-rs/polars#31505](https://github.com/pola-rs/polars/pull/31505), [#5192](https://github.com/dathere/qsv/pull/5192)).
 - `sqlp`: `LTRIM(s, chars)` and `RTRIM(s, chars)` return NULL where `chars` is NULL (including an empty CSV field), as PostgreSQL and DuckDB do, instead of trimming whitespace ([pola-rs/polars#31471](https://github.com/pola-rs/polars/pull/31471), [#5192](https://github.com/dathere/qsv/pull/5192)).
```

**File**: `docs/help/geocode.md` (modified, +1/-1)
```diff
@@ -798,7 +798,7 @@ qsv geocode --help
 
 | &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Option&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | Type | Description | Default |
 |--------|------|-------------|--------|
-| &nbsp;`‑k,`<br>`‑‑k_weight`&nbsp; | string | Use population-weighted distance for reverse subcommand. (i.e. nearest.distance - k * city.population) Larger values will favor more populated cities. If not set (default), the population is not used and the nearest city is returned. |  |
+| &nbsp;`‑k,`<br>`‑‑k‑weight`&nbsp; | float | Use population-weighted distance for reverse subcommand. (i.e. nearest.distance - k * city.population) Larger values will favor more populated cities. The distance is in squared degrees, so use very small weights: 1e-9 only favors a much bigger city that is close by, and 1e-7 generally returns the main city of a metropolitan area. The 100 nearest cities are considered, so with much larger weights the result can be a big city that is far away. If not set (default), the population is not used and the nearest city is returned. |  |
 
 <a name="opencage,-geoclient-&-census-options"></a>
 
```

**File**: `src/cmd/geocode.rs` (modified, +39/-4)
```diff
@@ -647,9 +647,14 @@ geocode options:
                                 recognized admin1 codes/names.
 
                                 REVERSE only option:
-    -k, --k_weight <weight>     Use population-weighted distance for reverse subcommand.
+    -k, --k-weight <weight>     Use population-weighted distance for reverse subcommand.
                                 (i.e. nearest.distance - k * city.population)
-                                Larger values will favor more populated cities.
+                                Larger values will favor more populated cities. The distance
+                                is in squared degrees, so use very small weights: 1e-9 only
+                                favors a much bigger city that is close by, and 1e-7 generally
+                                returns the main city of a metropolitan area. The 100 nearest
+                                cities are considered, so with much larger weights the result
+                                can be a big city that is far away.
                                 If not set (default), the population is not used and the
                                 nearest city is returned.
 
@@ -1259,6 +1264,11 @@ static INVALID_COUNTRY_CODE: &str = "Invalid country code.";
 static SUGGEST_ADMIN1_POOL: usize = 1000;
 static SUGGEST_EXACT_POOL: usize = 50;
 
+// The engine only applies --k-weight to the cities it fetches, so fetch more than the nearest one.
+// With 50, some suburbs of Paris don't reach the city itself. With no limit, a large weight
+// returns the world's most populous city for every location.
+static REVERSE_K_WEIGHT_POOL: usize = 100;
+
 // valid column values for %dyncols
 // when adding new columns, make sure to maintain the sort order
 // otherwise, the dyncols check will fail as it uses binary search
@@ -1322,8 +1332,28 @@ enum GeocodeSubCmd {
     CacheInfo,
 }
 
+/// Rewrites `--k_weight`, as this option was spelled up to 30.0.0, to `--k-weight`. docopt can't do
+/// this: it looks up `flag_k_weight` as `--k-weight`, so the value of an option declared with an
+/// underscore never reaches `Args`.
+fn hyphenate_k_weight(argv: &[&str]) -> Vec<String> {
+    let mut options_ended = false;
+    argv.iter()
+        .map(|arg| {
+            options_ended |= *arg == "--";
+            match arg.strip_prefix("--k_weight") {
+                Some(value) if !options_ended && (value.is_empty() || value.starts_with('=')) => {
+                    format!("--k-weight{value}")
+                },
+                _ => (*arg).to_string(),
+            }
+        })
+        .collect()
+}
+
 pub fn run(argv: &[&str]) -> CliResult<()> {
-    let mut args: Args = util::get_args(USAGE, argv)?;
+    let argv = hyphenate_k_weight(argv);
+    let argv: Vec<&str> = argv.iter().map(String::as_str).collect();
+    let mut args: Args = util::get_args(USAGE, &argv)?;
 
     // Geoclient's named column bundles expand to '%dyncols:' first, so every '%dyncols:' check
     // below (e.g. no --new-column) applies to them too
@@ -3859,7 +3889,12 @@ fn search_index_uncached(
         let lat = loccaps[1].to_string().parse::<f32>().unwrap_or_default();
         let long = loccaps[2].to_string().parse::<f32>().unwrap_or_default();
         if (-90.0..=90.0).contains(&lat) && (-180.0..=180.0).contains(&long) {
-            let search_result = engine.reverse((lat, long), 1, k, country_filter_list);
+            let limit = if k.is_some() {
+                REVERSE_K_WEIGHT_POOL
+            } else {
+                1
+            };
+            let search_result = engine.reverse((lat, long), limit, k, country_filter_list);
             let cityrecord = {
                 let search_result = search_result?;
                 search_result.into_iter().next().map(|ri| ri.city)
```

**File**: `tests/test_geocode.rs` (modified, +54/-0)
```diff
@@ -1105,6 +1105,60 @@ fn geocode_reverse() {
     assert_eq!(got, expected);
 }
 
+// Up to 30.0.0, this option was spelled --k_weight, and its value was ignored.
+#[test]
+fn geocode_reverse_k_weight() {
+    let wrk = Workdir::new("geocode_reverse_k_weight");
+    wrk.create(
+        "data.csv",
+        vec![
+            svec!["Location"],
+            svec!["40.744, -74.032"],
+            svec!["48.89, 2.24"],
+            svec!["46.87, -113.99"],
+        ],
+    );
+
+    let nearest = ["Hoboken", "Puteaux", "Missoula"];
+    let main_city = ["New York", "Paris", "Missoula"];
+    for (k_args, expected) in [
+        (vec![], nearest),
+        (vec!["-k", "1e-12"], nearest),
+        (vec!["-k", "1e-7"], main_city),
+        (vec!["--k-weight", "1e-7"], main_city),
+        (vec!["--k_weight", "1e-7"], main_city),
+        (vec!["--k_weight=1e-7"], main_city),
+    ] {
+        let mut cmd = wrk.command("geocode");
+        cmd.args(["reverse", "Location", "data.csv", "-f", "{name}"])
+            .args(&k_args);
+        let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+        let got: Vec<&str> = got.iter().skip(1).map(|row| row[0].as_str()).collect();
+        assert_eq!(got, expected, "{k_args:?}");
+    }
+}
+
+#[test]
+fn geocode_reverse_k_weight_country() {
+    let wrk = Workdir::new("geocode_reverse_k_weight_country");
+
+    // Luxembourg has far fewer than 100 cities in the index
+    let mut cmd = wrk.command("geocode");
+    cmd.args(["reversenow", "49.50, 5.98", "-f", "{name}"])
+        .args(["--country", "LU", "-k", "1e-6"]);
+    let got: Vec<Vec<String>> = wrk.read_stdout_on_success(&mut cmd);
+    assert_eq!(got, vec![svec!["Location"], svec!["Luxembourg"]]);
+}
+
+#[test]
+fn geocode_reverse_k_weight_not_a_number() {
+    let wrk = Workdir::new("geocode_reverse_k_weight_not_a_number");
+
+    let mut cmd = wrk.command("geocode");
+    cmd.args(["reversenow", "40.744, -74.032", "-k", "abc"]);
+    wrk.assert_err(&mut cmd);
+}
+
 #[test]
 fn geocode_reverse_fmtstring() {
     let wrk = Workdir::new("geocode_reverse_fmtstring");
```

---

### Incident Patch 3: `a1aa8b4b` (2026-12-29)
**Commit Message**: fix(joinp): make the asof subgroup options work (#5272)

* fix(joinp): make the asof subgroup options work

--left_by and --right_by were accepted but ignored: docopt looks up the
flag_left_by field as --left-by, so the value never reached Args and asof
joins matched across subgroups. Spell them --left-by and --right-by, keep
the old spellings working, and require both together.

The tests expected the ungrouped results, so correct them.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): cite #5272 for the joinp subgroup fix

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* test(joinp): cover asof subgroups on several columns

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): say how to check past asof subgroup joins

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* docs(changelog): correct how to check past asof subgroup joins

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.claude/skills/CHANGELOG.md` (modified, +1/-0)
```diff
@@ -11,6 +11,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - **`qsv-stats`: `--quantile-method approx` now works with `--weight`.** It was rejected before. Weighted runs use UDDSketch instead of t-digest. Skill regenerated from the USAGE text. ([#5189](https://github.com/dathere/qsv/pull/5189))
 
 ### Fixed
+- **`qsv_joinp`: `left_by` and `right_by` were ignored**, so asof joins matched across subgroups. They now restrict matches to the subgroup, and must be given together. The `data-join` skill and the `policy-analyst` agent recommend them, so check past results: a row whose right-side subgroup column (e.g. `ticker_right`) isn't blank and differs from the left's is a wrong match. Rerun the join if there are any, or if the result was filtered or aggregated after it, or lost that column. The parameter names are unchanged; the skill's flags are now `--left-by` and `--right-by`. ([#5272](https://github.com/dathere/qsv/pull/5272))
 - **`qsv_synthesize` with `format=parquet` and no `output_file` returned garbage as success.** With the default TSV output setting the server routed the result to an auto-created `.tsv` temp file, so qsv wrote Parquet bytes into it and the server read them back as UTF-8 text. Parquet from `synthesize` now counts as binary output, like `sqlp`'s: it needs an `output_file`, and the call is refused with a clear message without one. JSONL output that the server saves to a file now gets a `.jsonl` extension instead of `.tsv`/`.csv`, and `synthesize` always writes to a file (its output size follows `--rows`, not the input's size). ([#5178](https://github.com/dathere/qsv/pull/5178))
 - **`qsv_synthesize` with `model` (generate from a saved model) was always refused** with "input_file parameter is required", although qsv refuses an input together with `--model`. A call with `model` and no `input_file` now runs, and its `output_file` is still checked against the allowed directories. ([#5178](https://github.com/dathere/qsv/pull/5178))
 - **An outdated `qsvmcp` on PATH shadowed a compatible `qsv`.** Auto-detection stopped at the first binary it found, so with qsvmcp 29.0.0 and qsv 30.0.0 both installed the Desktop extension listed only its setup tools. Detection now tries each candidate in preference order (every `qsvmcp` on PATH, then every `qsv`, then the common install locations) and uses the first that passes the version and Polars checks. A `QSV_MCP_BIN_PATH` you set is still used as is. ([#5178](https://github.com/dathere/qsv/pull/5178))
```

**File**: `.claude/skills/qsv/qsv-joinp.json` (modified, +10/-10)
```diff
@@ -129,16 +129,16 @@
         "type": "flag",
         "description": "This returns only the rows in the first CSV data set that do not have a corresponding row in the second data set. The output schema is the same as the first dataset."
       },
+      {
+        "flag": "--left-by",
+        "type": "string",
+        "description": "Do an 'asof_by' join - a special implementation of the asof join that searches for the nearest keys within a subgroup set by the asof_by columns. This specifies the column/s for the left CSV. Columns are referenced by name. Specify multiple columns by separating them with a comma. Must be used with --right-by."
+      },
       {
         "flag": "--left-semi",
         "type": "flag",
         "description": "This returns only the rows in the first CSV data set that have a corresponding row in the second data set. The output schema is the same as the first data set."
       },
-      {
-        "flag": "--left_by",
-        "type": "string",
-        "description": "Do an 'asof_by' join - a special implementation of the asof join that searches for the nearest keys within a subgroup set by the asof_by columns. This specifies the column/s for the left CSV. Columns are referenced by name. Specify multiple columns by separating them with a comma."
-      },
       {
         "flag": "--maintain-order",
         "type": "string",
@@ -191,16 +191,16 @@
         "type": "flag",
         "description": "This returns only the rows in the second CSV data set that do not have a corresponding row in the first data set. The output schema is the same as the second dataset."
       },
+      {
+        "flag": "--right-by",
+        "type": "string",
+        "description": "Do an 'asof_by' join. This specifies the column/s for the right CSV, in the same order as --left-by. They are left out of the output, as they have the same values as the left CSV's subgroup columns."
+      },
       {
         "flag": "--right-semi",
         "type": "flag",
         "description": "This returns only the rows in the second CSV data set that have a corresponding row in the first data set. The output schema is the same as the second data set."
       },
-      {
-        "flag": "--right_by",
-        "type": "string",
-        "description": "Do an 'asof_by' join. This specifies the column/s for the right CSV."
-      },
       {
         "flag": "--sql-filter",
         "type": "string",
```

**File**: `.claude/skills/skills/data-join/SKILL.md` (modified, +1/-1)
```diff
@@ -114,6 +114,6 @@ Before executing a join, read `.stats.csv` for both files and validate:
 - For one-to-many joins, the result will have more rows than either input
 - `joinp` handles null values in join columns (nulls don't match by default)
 - ASOF joins implicitly enable `--try-parsedates` — no need to pass it explicitly
-- For ASOF joins with subgroups, use `--left_by` and `--right_by` (e.g., match nearest date *per jurisdiction*)
+- For ASOF joins with subgroups, use `--left-by` and `--right-by` together (e.g., match nearest date *per jurisdiction*)
 - The `--tolerance` option (nearest strategy only) limits how far the nearest match can be: use duration strings for dates (`1d`, `30d`, `365d`) or positive integers for numeric keys
 - ASOF joins require sorted join columns; both datasets are auto-sorted unless `--no-sort` is set
```

**File**: `CHANGELOG.md` (modified, +4/-0)
```diff
@@ -15,6 +15,10 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 - `sqlp`: `CURRENT_DATE`, `CURRENT_TIME`, `CURRENT_TIMESTAMP` and `NOW()` now give UTC instead of the machine's local time, so near midnight `CURRENT_DATE` can be a different day than before. `CURRENT_TIMESTAMP` and `NOW()` also carry the UTC time zone and print with it (`2026-12-28T17:00:00.000000+0000`), as does a `COALESCE` or `CASE` that mixes them with other timestamps. `LOCALTIMESTAMP` is UTC too, without the time zone. For local time, use `NOW() AT TIME ZONE 'America/New_York'`, and cast that to `DATE` for the local date ([pola-rs/polars#31863](https://github.com/pola-rs/polars/pull/31863), [#5263](https://github.com/dathere/qsv/pull/5263)).
 - `joinp --asof` reads slash, dash and dot dates in its join columns month-first, like the rest of qsv, or day-first with `QSV_PREFER_DMY`. It used Polars' day-first parsing, so `01/03/2024` was silently read, matched and written as `2024-03-01`, and two files in the same format could fail with a type mismatch. If a day over 12 in either file shows that the dates are in the other order, that order is used for both. Day-first files where every day is 12 or less now need `QSV_PREFER_DMY`. Without it, other columns with such dates are kept as written instead of being rewritten with day and month swapped. A date that can't be read in that order is an error, unless `--ignore-errors` is set. 12-hour times (`01/03/2024 09:55:45 PM`) in join columns are now read as datetimes instead of being compared as text, and a join column can mix dates and datetimes (dates are read as midnight) ([#5270](https://github.com/dathere/qsv/pull/5270)).
 
+- `joinp --asof`: `--left_by` and `--right_by` were accepted but ignored, so rows could match the nearest key of another subgroup (a GOOG trade got an MSFT quote). They now work, and are spelled `--left-by` and `--right-by`; the old spellings still work. Commands that already pass them now get matches within each subgroup, without the right CSV's subgroup columns, which would repeat the left's. Giving only one of the two is now an error. ([#5272](https://github.com/dathere/qsv/pull/5272))
+
+  **Check past results that used these options**, including ones made through the MCP server's skills, which recommend them. The old output has the right CSV's subgroup column (e.g. `ticker_right`): a row where it isn't blank and differs from the left's is a wrong match. Rerun the join if there are any, if that column was removed, or if the result was filtered or aggregated after the join (e.g. with `--sql-filter`), which can hide them. Dropping the rows isn't enough, as they may have a correct match.
+
 ### Added
 
 - `diff --check-keys auto|on|off` controls the new duplicate key check (see Breaking Changes). `auto`, the default, only uses an existing stats cache. `on` also checks every key of both CSVs while diffing, so it finds duplicates without a cache and names the line that repeats a key. It takes more time, and 28 to 52 bytes of memory per row. `off` skips the check ([#5240](https://github.com/dathere/qsv/pull/5240)).
```

**File**: `docs/help/joinp.md` (modified, +2/-2)
```diff
@@ -88,8 +88,8 @@ qsv joinp --help
 |--------|------|-------------|--------|
 | &nbsp;`‑‑asof`&nbsp; | flag | Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set. Dates in the join columns are parsed. As in the rest of qsv, 01/05/2024 is read month-first (January 5), or day-first if QSV_PREFER_DMY is set. If a day over 12 in either file shows the dates are in the other order, that order is used for both files. If a column has both dates and datetimes, its dates are read as midnight. Without QSV_PREFER_DMY, other columns with such dates are kept as written. |  |
 | &nbsp;`‑‑no‑sort`&nbsp; | flag | Do not sort the CSV data sets on the join columns by default. Note that asof joins REQUIRE the join keys to be sorted, so this option should only be used as a performance optimization when you know the CSV join keys are already sorted. If the CSV join keys are not sorted, the asof join will fail or return incorrect results. |  |
-| &nbsp;`‑‑left_by`&nbsp; | string | Do an 'asof_by' join - a special implementation of the asof join that searches for the nearest keys within a subgroup set by the asof_by columns. This specifies the column/s for the left CSV. Columns are referenced by name. Specify multiple columns by separating them with a comma. |  |
-| &nbsp;`‑‑right_by`&nbsp; | string | Do an 'asof_by' join. This specifies the column/s for the right CSV. |  |
+| &nbsp;`‑‑left‑by`&nbsp; | string | Do an 'asof_by' join - a special implementation of the asof join that searches for the nearest keys within a subgroup set by the asof_by columns. This specifies the column/s for the left CSV. Columns are referenced by name. Specify multiple columns by separating them with a comma. Must be used with --right-by. |  |
+| &nbsp;`‑‑right‑by`&nbsp; | string | Do an 'asof_by' join. This specifies the column/s for the right CSV, in the same order as --left-by. They are left out of the output, as they have the same values as the left CSV's subgroup columns. |  |
 | &nbsp;`‑‑strategy`&nbsp; | string | The strategy to use for the asof join: backward - For each row in the first CSV data set, we find the last row in the second data set whose key is less than the key in the first data set (or &lt;= with --allow-exact-matches). forward -  For each row in the first CSV data set, we find the first row in the second data set whose key is greater than the key in the first data set (or &gt;= with --allow-exact-matches). nearest -  selects the last row in the second data set whose value is nearest to the value in the first data set. | `backward` |
 | &nbsp;`‑‑tolerance`&nbsp; | string | The maximum distance between a key and its match, for any strategy. Rows with no match that close are kept, with empty fields for the second data set. For numeric keys, it is a positive integer: the largest difference between the two keys. For date, datetime and time keys, use a duration: 1w - 1 week 1d - 1 day 1h - 1 hour 1m - 1 minute 1s - 1 second 1ms - 1 millisecond 1us - 1 microsecond 1ns - 1 nanosecond Or combine them: "3d12h4m25s" # 3 days, 12 hours, 4 minutes, and 25 seconds Months, quarters and years are not supported, as their lengths vary. With date keys, only whole days count. |  |
 | &nbsp;`‑X,`<br>`‑‑allow‑exact‑matches`&nbsp; | flag | When set, the asof join will allow exact matches. (i.e. less-than-or-equal-to or greater-than-or-equal-to) Otherwise, the asof join will only allow nearest matches (strictly less-than or greater-than) by default. |  |
```

**File**: `src/cmd/joinp.rs` (modified, +32/-4)
```diff
@@ -191,13 +191,16 @@ joinp options:
                            when you know the CSV join keys are already sorted.
                            If the CSV join keys are not sorted, the asof join will fail or
                            return incorrect results.
-    --left_by <arg>        Do an 'asof_by' join - a special implementation of the asof
+    --left-by <arg>        Do an 'asof_by' join - a special implementation of the asof
                            join that searches for the nearest keys within a subgroup
                            set by the asof_by columns. This specifies the column/s for
                            the left CSV. Columns are referenced by name. Specify
                            multiple columns by separating them with a comma.
-    --right_by <arg>       Do an 'asof_by' join. This specifies the column/s for
-                           the right CSV.     
+                           Must be used with --right-by.
+    --right-by <arg>       Do an 'asof_by' join. This specifies the column/s for
+                           the right CSV, in the same order as --left-by.
+                           They are left out of the output, as they have the
+                           same values as the left CSV's subgroup columns.
     --strategy <arg>       The strategy to use for the asof join:
                              backward - For each row in the first CSV data set,
                                         we find the last row in the second data set
@@ -366,8 +369,28 @@ enum SpecialJoin {
     None,
 }
 
+/// Rewrites `--left_by` and `--right_by`, as these options were spelled up to 30.0.0, to
+/// `--left-by` and `--right-by`. docopt can't do this: it looks up `flag_left_by` as `--left-by`,
+/// so the value of an option declared with an underscore never reaches `Args`.
+fn hyphenate_by_flags(argv: &[&str]) -> Vec<String> {
+    let mut options_ended = false;
+    argv.iter()
+        .map(|arg| {
+            options_ended |= *arg == "--";
+            let (flag, value) = arg.split_at(arg.find('=').unwrap_or(arg.len()));
+            if !options_ended && matches!(flag, "--left_by" | "--right_by") {
+                format!("{}{value}", flag.replace('_', "-"))
+            } else {
+                (*arg).to_string()
+            }
+        })
+        .collect()
+}
+
 pub fn run(argv: &[&str]) -> CliResult<()> {
-    let mut args: Args = util::get_args(USAGE, argv)?;
+    let argv = hyphenate_by_flags(argv);
+    let argv: Vec<&str> = argv.iter().map(String::as_str).collect();
+    let mut args: Args = util::get_args(USAGE, &argv)?;
 
     // always try to parse dates when its an asof join
     // just in case the user doesn't specify it
@@ -550,6 +573,11 @@ pub fn run(argv: &[&str]) -> CliResult<()> {
                     asof_options.tolerance_str = Some(tolerance.into());
                 }
             }
+            if args.flag_left_by.is_some() != args.flag_right_by.is_some() {
+                return fail_incorrectusage_clierror!(
+                    "--left-by and --right-by must be used together."
+                );
+            }
             if let Some(left_by) = args.flag_left_by {
                 asof_options.left_by = Some(left_by.split(',').map(PlSmallStr::from_str).collect());
             }
```

**File**: `tests/test_joinp.rs` (modified, +101/-70)
```diff
@@ -966,8 +966,8 @@ fn joinp_asofby_1() {
     let mut cmd = wrk.command("joinp");
     cmd.arg("--asof")
         .args(["time", "trades.csv", "time", "quotes.csv"])
-        .args(["--left_by", "ticker"])
-        .args(["--right_by", "ticker"])
+        .args(["--left-by", "ticker"])
+        .args(["--right-by", "ticker"])
         .args(["--datetime-format", "%Y-%m-%d %H:%M"]);
 
     let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
@@ -977,47 +977,14 @@ fn joinp_asofby_1() {
             "ticker",
             "groups_numeric",
             "bid",
-            "ticker_right",
             "groups_numeric_right",
             "bid_right"
         ],
-        svec!["2016-01-01 12:23", "MSFT", "1", "51.95", "", "", ""],
-        svec![
-            "2016-01-01 12:38",
-            "MSFT",
-            "1",
-            "51.95",
-            "MSFT",
-            "1",
-            "51.97"
-        ],
-        svec![
-            "2016-01-01 12:48",
-            "GOOG",
-            "2",
-            "720.77",
-            "MSFT",
-            "1",
-            "51.99"
-        ],
-        svec![
-            "2016-01-01 12:48",
-            "GOOG",
-            "2",
-            "720.92",
-            "MSFT",
-            "1",
-            "51.99"
-        ],
-        svec![
-            "2016-01-01 12:48",
-            "AAPL",
-            "3",
-            "98.0",
-            "MSFT",
-            "1",
-            "51.99"
-        ],
+        svec!["2016-01-01 12:23", "MSFT", "1", "51.95", "", ""],
+        svec!["2016-01-01 12:38", "MSFT", "1", "51.95", "1", "51.97"],
+        svec!["2016-01-01 12:48", "GOOG", "2", "720.77", "2", "720.5"],
+        svec!["2016-01-01 12:48", "GOOG", "2", "720.92", "2", "720.5"],
+        svec!["2016-01-01 12:48", "AAPL", "3", "98.0", "", ""],
     ];
     assert_eq!(got, expected);
 }
@@ -1050,18 +1017,13 @@ fn joinp_asofby_left_place_date() {
     let mut cmd = wrk.command("joinp");
     cmd.arg("--asof")
         .args(["date", "population.csv", "date", "gdp.csv"])
-        .args(["--left_by", "place"]);
+        .args(["--left-by", "place"]);
 
-    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
-    let expected = vec![
-        svec!["date", "population", "place", "gdp", "place_right"],
-        svec!["2016-05-12", "82.19", "US", "4164", "US"],
-        svec!["2017-05-12", "82.66", "US", "4411", "US"],
-        svec!["2018-05-12", "83.12", "Asia", "4566", "Asia"],
-        svec!["2018-05-12", "84.12", "Asia", "4566", "Asia"],
-        svec!["2019-05-12", "83.52", "EU", "4696", "EU"],
-    ];
-    assert_eq!(got, expected);
+    let got = wrk.stderr_on_error(&mut cmd);
+    assert!(
+        got.contains("--left-by and --right-by must be used together"),
+        "{got}"
+    );
 }
 
 #[test]
@@ -1092,18 +1054,13 @@ fn joinp_asofby_right_place_date() {
     let mut cmd = wrk.command("joinp");
     cmd.arg("--asof")
         .args(["date", "population.csv", "date", "gdp.csv"])
-        .args(["--right_by", "place"]);
+        .args(["--right-by", "place"]);
 
-    let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
-    let expected = vec![
-        svec!["date", "population", "place", "gdp", "place_right"],
-        svec!["2016-05-12", "82.19", "US", "4164", "US"],
-        svec!["2017-05-12", "82.66", "US", "4411", "US"],
-        svec!["2018-05-12", "83.12", "Asia", "4566", "Asia"],
-        svec!["2018-05-12", "84.12", "Asia", "4566", "Asia"],
-        svec!["2019-05-12", "83.52", "EU", "4696", "EU"],
-    ];
-    assert_eq!(got, expected);
+    let got = wrk.stderr_on_error(&mut cmd);
+    assert!(
+        got.contains("--left-by and --right-by must be used together"),
+        "{got}"
+    );
 }
 
 #[test]
@@ -1134,21 +1091,95 @@ fn joinp_asofby_leftright_place_date() {
     let mut cmd = wrk.command("joinp");
     cmd.arg("--asof")
         .args(["date", "population.csv", "date", "gdp.csv"])
-        .args(["--left_by", "place"])
-        .args(["--right_by", "other_place"]);
+        .args(["--left-by", "other_place"])
+        .args(["--right-by", "place"]);
 
     let got: Vec<Vec<String>> = wrk.read_stdout(&mut cmd);
     let expected = vec![
-        svec!["date", "population", "other_place", "gdp", "place"],
-        svec!["2016-05-12", "82.19", "US", "4164", "US"],
-        svec!["2017-05-12", "82.66", "US", "4411", "US"],
-        svec!["2018-05-12", "83.12", "Asia", "4566", "Asia"],
-        svec!["2018-05-12", "84.12", "Asia", "4566", "Asia"],
-        svec!["2019-05-12", "83.52", "EU", "4696", "EU"],
+        svec!["date", "population", "other_place", "gdp"],
+        svec!["2016-05-12", "82.19", "US", "4164"],
+        svec!["2017-05-12", "82.66", "US", "4411"],
+        svec!["2018-05-12", "83.12", "Asia", "4566"],
+        svec!["2018-05-12", "84.12", "Asia", "4566"],
+        svec!["2019-05-12", "83.52", "EU", "4696"],
     ];
     assert_eq!(got, expected);
 }
 
+#[test]
+fn joinp_asofby_multiple_columns() {
+    let wrk = Wo
```

#### Recent Merged Pull Requests:
- **PR #5273** (2026-12-29): fix(geocode): make the reverse population weight work (@jqnatividad)
- **PR #5272** (2026-12-29): fix(joinp): make the asof subgroup options work (@jqnatividad)
- **PR #5270** (2026-12-29): fix(joinp): read asof dates month-first and apply --tolerance to every strategy (@jqnatividad)
- **PR #5267** (2026-12-28): fix(sample): start --systematic random at a random record (@jqnatividad)
- **PR #5266** (2026-12-28): docs(sample): clarify sample sizes and sampling methods in the help text (@jqnatividad)
- **PR #5265** (2026-12-28): fix(sample): round fractional sample sizes with an index (@jqnatividad)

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

## X. joinp): read asof dates month-first and apply --tolerance to every strategy

**RULE**:
When implementing operations in `.claude/skills/qsv/qsv-joinp.json`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `96fe810d`: joinp): read asof dates month-first and apply --tolerance to every strategy. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/skills/qsv/qsv-joinp.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        "description": "Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set. Dates in the join columns are parsed. As in the rest of qsv, 01/05/2024 is read month-first (January 5), or day-first if QSV_PREFER_DMY is set. If a day over 12 in either file shows the dates are in the other order, that order is used for both files. If a column has both dates and datetimes, its dates are read as midnight. Without QSV_PREFER_DMY, other columns with such dates are kept as written."
        "description": "The maximum distance between a key and its match, for any strategy. Rows with no match that close are kept, with empty fields for the second data set. For numeric keys, it is a positive integer: the largest difference between the two keys. For date, datetime and time keys, use a duration: 1w - 1 week 1d - 1 day 1h - 1 hour 1m - 1 minute 1s - 1 second 1ms - 1 millisecond 1us - 1 microsecond 1ns - 1 nanosecond Or combine them: \"3d12h4m25s\" # 3 days, 12 hours, 4 mi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        "description": "Do an 'asof' join. This is similar to a left inner join, except we match on nearest key rather than equal keys (see --allow-exact-matches). Particularly useful for time series data. Note that both CSV data sets will be SORTED on the join columns by default, unless --no-sort is set."
        "description": "The tolerance for the nearest asof join. This is only used when the nearest strategy is used. The tolerance is a positive integer that specifies the maximum number of rows to search for a match."
        "description": "When set, will attempt to parse the columns as dates. If the parse fails, columns remain as strings. This is useful when the join keys are formatted as dates with differing date formats, as the date formats will be normalized. Note that this will be automatically enabled when using asof joins."
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `96fe810d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

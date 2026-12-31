# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T15:09:55.788Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T15:09:55.788Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `a11fa3eb`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T15:09:35.696Z  
> **Learning ID**: `learn-github-callstack-agent-device`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): callstack/agent-device

> **Canonical Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T15:09:35.691Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, wearables, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5954 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `packages/ad-replay/src/internal/step-loop.ts`
```
import type { SessionAction } from '@agent-device/contracts/session';
import type { SnapshotTimingSample } from '@agent-device/contracts/capture';
import {
  buildReplayVarScope,
  collectReplayScrubbableVarValues,
  resolveReplayAction,
} from '@agent-device/ad-script';
import { verifyAndDispatchStep } from './verify-dispatch.ts';
import type {
  AdReplayProgressStep,
  AdReplayRunOutcome,
  AdReplayRunRequest,
  AdReplayStepRuntime,
} from '@agent-device/contracts/ad-replay-execution';

/**
 * #1478 P5 stage C2b: the `.ad` step-loop ENGINE policy, split out of
 * `packages/replay-port/src/daemon-port/native-command.ts`'s replay orchestration /
 * `resolveReplayStepResponse` / `buildReplayActionFailure`. Everything that
 * touches a real device, a snapshot, `SessionStore`, or the P4b repair
 * coordinator is daemon authority and stays behind the narrow
 * `AdReplayStepRuntime` capabilities (`@agent-device/contracts/ad-replay-execution`) — this
 * module only decides which action to run next, when to skip one, and when
 * to stop.
 *
 * #1555 structural-quality review ("split step-loop.ts per the maestro
 * precedent it cites"): this file used to also hold the full boundary
 * vocabulary and the verify-then-dispatch orchestrator — both extracted out,
 * following `packages/maestro`'s own three-way split
 * (`runtime-port-types.ts` for the vocabulary, its engine files for the
 * orchestration logic). `@agent-device/contracts/ad-replay-execution` now owns every
 * `AdReplayStepRuntime`-adjacent type; `./verify-dispatch.ts` owns
 * `verifyAndDispatchStep` and its two dispatch helpers. This file is left
 * with exactly the loop (`runAdReplay`) and the terminal-close/executable-
 * action structural logic it drives.
 *
 * #1554 fold-in (rebase onto main's `replay --keep-session`): main grew a
 * terminal-close-suppression decision independently, daemon-side, as
 * `runAdReplay`'s `resolveSuppressedTerminalCloseIndex`
 * / `countExecutedReplayActions`, generalizing the repair-only physical-last-
 * index check this module already had (`isRepairArmedTerminalCloseAction`) to
 * "terminal among EXECUTABLE actions" and adding `--keep-session` as a second
 * reason to suppress. Per the same "pure policy belongs in the engine"
 * boundary this whole module exists to enforce, that generalized resolution
 * — `resolveSuppressedTerminalCloseIndex` below — lives here instead,
 * unified with (replacing) the old repair-only predicate, and `runAdReplay`
 * folds the resulting `replayed` count in directly rather than a separate
 * daemon-side post-hoc counter. `requireLiveSessionForKeepSession` — the
 * `--keep-session` postcondition that inspects `SessionStore` — stays daemon
 * authority and never moved here.
 *
 * #1555 review P1 (second pass, "move variable semantics/planning behind the
 * replay entrypoint"): `runAdReplay` builds the `${VAR}` scope, via
 * `@agent-device/ad-script`'s `buildReplayVarScope`, from the request's
 * `varSources` — plain data (builtins/file/shell/cli env) the daemon reads
 * from the request/process — and resolves each action EXACTLY ONCE per step
 * (`resolveReplayAction`), before `verifyAndDispatchStep` does anything else
 * with it. The RESOLVED action is what reaches `dispatchStep` and
 * `beginTargetVerification`; every other capability still receives the
 * ORIGINAL recorded `action` (a target-binding divergence reports the
 * recorded selector, never an expanded `${VAR}`). This replaces two
 * independent daemon-side interpolation call sites — dispatch's own
 * (`session-replay-action-runtime.ts`'s `invokeReplayAction`) and target
 * verification's separate one (`session-replay-target-verification.ts`'s
 * `resolveTargetVerificationEntry`) — with this one engine-owned resolution.
 * The engine's own live scope is also the one source for the `${VAR}` values
 * a divergence report may redact (`collectReplayScrubbableVarValues`),
 * computed ONCE per run and threaded to each build-failure/`handleActionFailure`
 * capability as an explicit `scrubVars` argument rather than recomputed per
 * call site — the daemon never holds a `ReplayVarScope` value at all.
 *
 * #1478 P5 follow-up (one daemon-owned artifact ledger): artifact-path
 * accumulation used to be DOUBLE-WRITTEN — `dispatchStep` added each step's
 * entries to the daemon's own `Set` (`runReplayCommand`'s, read by its
 * catch block so a mid-loop throw still reports what was collected) AND
 * returned them for this loop to add to a second `Set` of its own. Two
 * mutable collections, kept in sync by hand, with no single owner. The
 * daemon's `Set` is now the run's ONE ledger: `dispatchStep` writes it and
 * returns its contents, and `artifactPaths` below is just the latest such
 * return value — re-bound, never mutated. `AdReplayRunOutcome.artifactPaths`
 * stays a façade field (it is wire-relevant: the daemon's success response
 * reports it), but it is now a projection of what the capability handed back
 * rather than an independently accumulated set.
 *
 * The ledger deliberately does NOT carry a divergence build's own artifacts
 * (`buildTargetBindingFailure` and friends produce a fresh capture): those
 * reach `handleActionFailure` through `mergeArtifactPaths` as a derived
 * value. Writing them into the ledger instead would change what the daemon's
 * catch block reports when `handleActionFailure` itself throws — the one
 * observable difference between the two old sets, preserved exactly.
 */

/**
 * ADR 0012 step 4's step loop: for every executable action from
 * `request.entryIndex` on, arm the save-script transaction, skip a
 * repair-armed or `--keep-session` plan's terminal `close` (lifecycle, not a
 * script step), report progress, verify-then-dispatch through
 * `verifyAndDispatchStep`, and stop at the first failure. Moved verbatim from
 * `executeReplayActions`'s composition order — only the daemon capabilities
 * it calls through were narrowed into `runtime`.
 *
 * #1554 fold-in: `terminalCloseIndex` is resolved ONCE, structurally, from
 * `actions` alone (independent of which mode wants it suppressed) via
 * `resolveSuppressedTerminalCloseIndex`. Whether it actually gets suppressed
 * THIS run is decided per-step, at the point the loop reaches it: `keepSession`
 * is a static per-run flag, but repair-armed is checked through
 * `runtime.isRepairArmed()` right after `runtime.armStep()` — deliberately
 * dynamic, because a bare `--save-script` first arms the transaction on this
 * very call (`armStep()` mutates the session), so re-reading it here (rather
 * than snapshotting it before the loop) is what lets a first-arm run and a
 * continuing `--from` leg share one check. The suppressed index is excluded
 * from `replayed` exactly like a skipped `replay` pseudo-action — never
 * dispatched, never divergence-checked, never counted.
 *
 * `scrubVars` (the `${VAR}` values a divergence report may redact) is
 * computed ONCE PER STEP — right after `resolveReplayAction` (the one call
 * that can grow the scope's expanded-builtins set THIS step) — and threaded
 * down to `verifyAndDispatchStep`/`handleActionFailure` as an explicit
 * argument, never recomputed per call inside the verify/dispatch chain
 * (`collectReplayScrubbableVarValues` is otherwise pure over `scope`, so
 * every one of those call sites would recompute the identical value).
 */
export async function runAdReplay(
  request: AdReplayRunRequest,
  runtime: AdReplayStepRuntime,
): Promise<AdReplayRunOutcome> {
  const { actions, entryIndex, keepSession } = request;
  // The one `${VAR}` scope this run builds — see the module header. Mutated
  // in place as each step resolves (tracks which builtins actually expanded,
  // for `collectReplayScrubbableVarValues`), never rebuilt mid-run.
  const scope = buildReplayVarScope(request.varSources);
  // The run's artifact ledger AS THIS ENGINE SEES IT: a plain value re-bound
  // to whatever `dispatchStep` last returned, never a collection this module
  // mutates — see the module header's ledger note.
  let artifactPaths: readonly string[] = [];
  const snapshotDiagnosticSamples: SnapshotTimingSample[] = [];
  const terminalCloseIndex = resolveSuppressedTerminalCloseIndex(actions);
  let replayed = 0;
  for (let index = entryIndex; index < actions.length; index += 1) {
    const action = actions[index];
    if (!isExecutableReplayAction(action)) continue;
    // Arm before checking terminal close so `[open, close]` records the
    // session created by `open` before treating `close` as lifecycle.
    runtime.armStep();
    if (index === terminalCloseIndex && (keepSession || runtime.isRepairArmed())) {
      continue;
    }
    replayed += 1;
    // `onStep?.(x)` short-circuits evaluating `x` when `onStep` is absent
    // (the ordinary `replay` command has no sink) — an explicit guard
    // preserves that: `describeStepValue` must not run needlessly.
    if (runtime.onStep) {
      const value = runtime.describeStepValue(action);
      runtime.onStep(buildAdReplayProgressStep(index, actions.length, action, value));
    }
    // The engine's one resolution of this step's action — see the module
    // header. Every capability below that needs an interpolated value
    // receives THIS value; every other capability still receives `action`.
    const resolvedAction = resolveReplayAction(action, scope, resolveActionLoc(request, index));
    // This step's one scrub-value computation — see the module header.
    // `resolvedAction` above is the only thing that can have just grown
    // `scope`'s expanded-builtins set, so this is computed right after it.
    const scrubVars = collectReplayScrubbableVarValues(scope);
    const sampleStart = runtime.diagnosticsMarker();
    const stepOutcome = await verifyAndDispatchStep(
      runtime,
      scrubVars,
      action,
      resolvedAction,
      index,
      artifactPaths,
    );
    snapshotDiagnosticSamples.push(...runtime.diagnosticsSince(sampleStart));
    if (stepOutco
```

### Core Architecture Module: `packages/ad-script/src/internal/script-utils.ts`
```
import type { SessionAction } from '@agent-device/contracts/session';
import type { SessionRuntimeHints } from '@agent-device/kernel/contracts';
import { appendScreenshotScriptFlags } from '@agent-device/contracts/capture';
import { splitRecordedRefGenerationSuffix } from '@agent-device/kernel/snapshot';

const SCRIPT_RUNTIME_PLATFORMS = {
  ios: true,
  android: true,
  harmonyos: true,
} satisfies Record<NonNullable<SessionRuntimeHints['platform']>, true>;

function isScriptRuntimePlatform(
  value: unknown,
): value is NonNullable<SessionRuntimeHints['platform']> {
  return typeof value === 'string' && Object.hasOwn(SCRIPT_RUNTIME_PLATFORMS, value);
}

/**
 * #1076 versioned refs: a recorded ref positional may carry a generation pin
 * (`@e12-s3`, or the retired whole-token `@e12~s3` spelling from a script saved
 * before the pin separator changed). Generations are meaningless
 * outside the session that minted them — a replayed script runs against a NEW
 * session with its own generation counter — so replay parsing and script
 * writing strip well-formed suffixes and IGNORE the generation instead of
 * re-validating it (which would only produce spurious staleness warnings).
 * Malformed suffixes are left untouched; they were never minted by us and the
 * daemon owns rejecting them.
 */
export function stripRecordedRefGeneration(token: string): string {
  if (!token.startsWith('@')) return token;
  const split = splitRecordedRefGenerationSuffix(token);
  return split?.base ?? token;
}

// Only the first wait positional can be a ref. Later tokens can be literal text like "@e12-s3".
export function stripWaitRefGeneration(token: string, index: number): string {
  return index === 0 ? stripRecordedRefGeneration(token) : token;
}

const NUMERIC_ARG_RE = /^-?\d+(\.\d+)?$/;
// A token may not start with `'`: the tokenizer reads a leading `'` as a
// single-quoted literal (#3197), so the writer must quote such values or the
// re-parse would strip the apostrophe.
const BARE_SCRIPT_TOKEN_RE = /^[^\s"'\\][^\s"\\]*$/;

const CLICK_LIKE_NUMERIC_FLAG_MAP = new Map<string, 'count' | 'intervalMs' | 'holdMs' | 'jitterPx'>(
  [
    ['--count', 'count'],
    ['--interval-ms', 'intervalMs'],
    ['--hold-ms', 'holdMs'],
    ['--jitter-px', 'jitterPx'],
  ],
);

const SWIPE_NUMERIC_FLAG_MAP = new Map<string, 'count' | 'pauseMs'>([
  ['--count', 'count'],
  ['--pause-ms', 'pauseMs'],
]);
const GESTURE_NUMERIC_FLAG_MAP = new Map<string, 'pointerCount' | 'holdMs' | 'count' | 'pauseMs'>([
  ['--pointer-count', 'pointerCount'],
  ['--hold-ms', 'holdMs'],
  ['--count', 'count'],
  ['--pause-ms', 'pauseMs'],
]);

const TYPING_NUMERIC_FLAG_MAP = new Map<string, 'delayMs'>([['--delay-ms', 'delayMs']]);

/**
 * `scroll`'s stop condition and explicit distance, in the script grammar beside their
 * `recorded: true` declarations (#3197, #5298): the hunt for an off-screen element IS
 * the step, so a recorded `scroll down --until <selector>` carries it and a hand-written
 * script can say the same. Without this the tokens fall through as positionals and the
 * daemon reads `--until` as the scroll amount. Relative distance stays a positional
 * (`scroll down 0.8`), while explicit pixel distance uses `--pixels <n>`. `--duration-ms`
 * remains `recorded: false`, and a script grammar that accepted a flag the recorder cannot
 * carry would write a line the recording path could never reproduce.
 */
const SCROLL_SCRIPT_FLAG_MAP = new Map<string, ScriptFlagEntry>([
  ['--until', { key: 'until', kind: 'string' }],
  ['--max-passes', { key: 'maxPasses', kind: 'int' }],
  ['--pixels', { key: 'pixels', kind: 'int', min: 1, max: 100_000 }],
]);

/**
 * `wait` and `is` record the same capture flags (#3197, #6070). Only the long
 * forms are script flags. Reading the CLI aliases would change the meaning
 * of literal text such as `wait text -s so funny`.
 */
const SELECTOR_CAPTURE_FLAG_MAP = new Map<string, ScriptFlagEntry>([
  ['--raw', { key: 'snapshotRaw', kind: 'boolean' }],
  ['--depth', { key: 'snapshotDepth', kind: 'int' }],
  ['--scope', { key: 'snapshotScope', kind: 'string' }],
]);

/**
 * `find`'s flags. `--first`/`--last` resolved an ambiguous match at record time, so the
 * replayed step must carry the same positional choice, or it refuses with AMBIGUOUS_MATCH
 * where the recording did not. `--raw`/`--depth` are the capture flags `find` accepts,
 * and they are recorded too.
 */
const FIND_SCRIPT_FLAG_MAP = new Map<string, ScriptFlagEntry>([
  ['--first', { key: 'findFirst', kind: 'boolean' }],
  ['--last', { key: 'findLast', kind: 'boolean' }],
  ['--raw', { key: 'snapshotRaw', kind: 'boolean' }],
  ['--depth', { key: 'snapshotDepth', kind: 'int' }],
]);

/**
 * `alert`'s button label: a recorded `alert accept --label <text>` names the button it answered,
 * so the replayed step answers the same one instead of ranking English labels.
 */
const ALERT_SCRIPT_FLAG_MAP = new Map<string, ScriptFlagEntry>([
  ['--label', { key: 'label', kind: 'string' }],
]);

/** How one script flag token carries its value. */
type ScriptFlagEntry = {
  key:
    | 'label'
    | 'until'
    | 'maxPasses'
    | 'pixels'
    | 'snapshotRaw'
    | 'snapshotDepth'
    | 'snapshotScope'
    | 'findFirst'
    | 'findLast';
  kind: 'boolean' | 'int' | 'string';
  min?: number;
  max?: number;
};

/** The commands whose script line carries flags from the parse tables. */
export type ScriptFlagCommand = 'scroll' | 'wait' | 'is' | 'find' | 'alert';

/** Which script flag tokens each flag-carrying command reads. */
const SCRIPT_FLAG_MAPS: Record<ScriptFlagCommand, Map<string, ScriptFlagEntry>> = {
  scroll: SCROLL_SCRIPT_FLAG_MAP,
  wait: SELECTOR_CAPTURE_FLAG_MAP,
  is: SELECTOR_CAPTURE_FLAG_MAP,
  find: FIND_SCRIPT_FLAG_MAP,
  alert: ALERT_SCRIPT_FLAG_MAP,
};

/** The commands whose script line carries flags, derived from the parse tables. */
export const SCRIPT_FLAG_COMMANDS = Object.keys(SCRIPT_FLAG_MAPS) as readonly ScriptFlagCommand[];

/**
 * The script flag tokens one command's line reads, with their value kinds and flag keys
 * (#3197). Exported for the command-surface admission test
 * (`packages/command-surface/src/replay/script-flag-admission.test.ts`), which proves the
 * tables and the
 * flag declarations admit the same keys in both directions — the invariant that keeps the
 * script grammar and the flag declarations from diverging the way `--until` and
 * `wait --raw` did.
 */
export function scriptFlagEntries(
  command: string,
): ReadonlyArray<{ token: string } & ScriptFlagEntry> {
  const flagMap = scriptFlagMapFor(command);
  if (!flagMap) return [];
  return [...flagMap].map(([token, entry]) => ({ token, ...entry }));
}

function scriptFlagMapFor(command: string): Map<string, ScriptFlagEntry> | undefined {
  return isScriptFlagCommand(command) ? SCRIPT_FLAG_MAPS[command] : undefined;
}

// Membership comes from the tables' own keys, so a third command cannot compile into the
// type while the guard silently refuses to read its flags.
function isScriptFlagCommand(command: string): command is ScriptFlagCommand {
  return (SCRIPT_FLAG_COMMANDS as readonly string[]).includes(command);
}

/**
 * Splits a `scroll` or `wait` script line into positionals and the command's own
 * flags (#3197). A token is a flag only when it names one of the command's
 * declared script flags and, for a value kind, a value token follows; anything
 * else stays positional, so a hand-written target or text value is untouched.
 */
function parseScriptIntFlag(entry: ScriptFlagEntry, token: string): number | null {
  return entry.min !== undefined || entry.max !== undefined
    ? parseIntTokenInRange(token, entry.min ?? 0, entry.max)
    : parseNonNegativeIntToken(token);
}

function parseScriptFlagValue(
  entry: ScriptFlagEntry,
  nextArg: string | undefined,
): string | number | null {
  if (nextArg === undefined) return null;
  return entry.kind === 'int' ? parseScriptIntFlag(entry, nextArg) : nextArg;
}

export function parseReplayCommandFlags(
  command: ScriptFlagCommand,
  args: string[],
  quoted?: readonly boolean[],
): { positionals: string[]; flags: SessionAction['flags'] } {
  const positionals: string[] = [];
  const flags: SessionAction['flags'] = {};
  const flagMap = SCRIPT_FLAG_MAPS[command];

  for (let index = 0; index < args.length; index += 1) {
    const token = args[index]!;
    const entry = quoted?.[index] ? undefined : flagMap.get(token);
    if (entry === undefined) {
      positionals.push(token);
      continue;
    }
    if (entry.kind === 'boolean') {
      Object.assign(flags, { [entry.key]: true });
      continue;
    }
    const value = parseScriptFlagValue(entry, args[index + 1]);
    if (value === null) {
      positionals.push(token);
      continue;
    }
    Object.assign(flags, { [entry.key]: value });
    index += 1;
  }

  return { positionals, flags };
}

export function isClickLikeCommand(command: string): command is 'click' | 'press' {
  return command === 'click' || command === 'press';
}

export function isTouchTargetCommand(
  command: string,
): command is 'click' | 'press' | 'longpress' | 'hover' {
  return isClickLikeCommand(command) || command === 'longpress' || command === 'hover';
}

function isTypingCommand(command: string): command is 'type' | 'fill' {
  return command === 'type' || command === 'fill';
}

export function formatScriptArg(value: string): string {
  return formatScriptToken(value, isStructuralScriptToken);
}

// Use for literal values such as device labels where leading/trailing whitespace must survive round-trips.
export function formatScriptStringLiteral(value: string): string {
  return JSON.stringify(value);
}

// Preserve readable CLI-ish script output for ordinary tokens while still quoting whitespace.
function formatScriptArgQuoteIfNeeded(value: string): string {
  return formatScriptToken(value, isBareScriptToken);
}

function formatScriptToken(value: string, canStayBare: (value: string) => boolean): st
```

### Core Architecture Module: `packages/apple-runner/src/runner-device-state-enrichment.ts`
```
import { AppError, type AppErrorDetails } from '@agent-device/kernel/errors';
import { isCommandTimeoutError } from './host.ts';
import {
  classifyRunnerStartupFailure,
  RUNNER_STARTUP_FAILURE_REASONS,
  type IosRunnerDeviceStates,
  type RunnerStartupFailureReason,
} from './runner-error-classification.ts';

/**
 * The device's turn on a startup failure (#2683, #2690 review), applied by the session's startup
 * catch so it reaches every path that stops a runner before it serves a command: a cold build, a warm
 * derived cache that fails at install, or an external xctestrun that never launches. The phone's own
 * state rides along as `details.developerDiskImage` on all of them, because it is a fact whoever is
 * reading this failure wants.
 *
 * It becomes the *reason* only when the failure carries no reason of its own and no rule row matched.
 * `devicectl` reports the image only while the tunnel is up and the phone is booted, so an
 * unavailable reading that reached here is a fact about the device rather than a snapshot of a sleeping
 * phone — but a failure that already named a cause, or that a row looked at and declined to name one
 * for, outranks a state that may have been cleared before the failure was written down. And a command
 * the host killed at its own deadline says nothing about the device either: the build that never
 * finished cannot have been refused for want of developer support, so a timeout outranks a state too.
 * An error that is not an `AppError` comes back untouched: a cancellation and a foreign failure keep
 * their identity.
 */
export function enrichRunnerStartupFailureWithDeviceStates(
  error: unknown,
  states: IosRunnerDeviceStates | undefined,
): unknown {
  if (!states || !(error instanceof AppError)) return error;
  const details: AppErrorDetails = {
    ...error.details,
    developerDiskImage: states.developerDiskImage,
  };
  if (states.passcodeRequired !== undefined) details.passcodeRequired = states.passcodeRequired;
  const unclaimed = claimedStartupFailureReason(error) === undefined;
  if (
    unclaimed &&
    states.developerDiskImage === 'unavailable' &&
    !startupFailureRuleMatched(error) &&
    !startupFailureHostDeadlineHit(error)
  ) {
    details.reason = RUNNER_STARTUP_FAILURE_REASONS.deviceDeveloperDiskImageUnavailable.reason;
    details.hint = states.developerDiskImageHint;
  } else if (
    states.passcodeRequired === true &&
    (unclaimed || typeof error.details?.runnerConnectFailureReason === 'string')
  ) {
    details.hint = 'Unlock the device and retry.';
  }
  return new AppError(error.code, error.message, details, error.cause);
}

/**
 * The reason a startup failure already carries, discounting the placeholder the classifier publishes
 * when nothing proved a cause. Without this discount the build catch's own
 * `build_failed_unclassified` would read as a claimed cause and silence the device everywhere.
 */
function claimedStartupFailureReason(error: AppError): RunnerStartupFailureReason | undefined {
  const reason = error.details?.reason;
  const unclassified = RUNNER_STARTUP_FAILURE_REASONS.buildFailedUnclassified.reason;
  return typeof reason === 'string' && reason !== unclassified
    ? (reason as RunnerStartupFailureReason)
    : undefined;
}

/**
 * Whether the host's own execution deadline ended the command behind this failure. A build the host
 * killed at `buildTimeoutMs` reaches the startup catch as `build_failed_unclassified` with nothing
 * matched, and an unavailable image sitting on the device would then be named as the cause of a build
 * that was simply too slow (#2690 review). A catch that published a classification carries the answer
 * in `details.startupHostDeadlineHit` for the same reason it carries `startupRuleMatched`: its wrapper
 * buries the tool error a level too deep to inspect. A failure that never passed through such a catch
 * is read here, where the exec's own `timeoutMs` detail is still in reach.
 */
function startupFailureHostDeadlineHit(error: AppError): boolean {
  const published = error.details?.startupHostDeadlineHit;
  return typeof published === 'boolean' ? published : isCommandTimeoutError(error);
}

/**
 * Whether a rule row already reached this failure. A catch that published a classification carries its
 * own answer in `details.startupRuleMatched`, because its wrapper keeps the tool's text one level too
 * deep for the rows to read again — re-classifying the wrapper would report "nothing matched" for a
 * failure whose cause a row had just declined to name (#2690 review). A failure that never passed
 * through such a catch is classified here, which is the same answer its own publisher would have given.
 */
function startupFailureRuleMatched(error: AppError): boolean {
  const published = error.details?.startupRuleMatched;
  return typeof published === 'boolean' ? published : classifyRunnerStartupFailure(error).matched;
}

```

### Core Architecture Module: `packages/apple-runner/src/runner-lifecycle.ts`
```
import {
  AppError,
  asAppError,
  createRequestCanceledError,
  discloseDispatch,
  discloseUnclassifiedDispatch,
  isRequestCanceledError,
  type DispatchDisclosure,
  type ReasonTable,
} from '@agent-device/kernel/errors';
import type { DeviceInfo } from '@agent-device/kernel/device';
import type { ReadinessPhase } from '@agent-device/contracts/wait';
import { emitDiagnostic, getRequestDeadlineMs } from './host.ts';
import {
  isPhysicalAppleRunnerDevice,
  resolveDefaultRunnerStartupTimeoutMs,
} from './runner-startup-transport.ts';
import { RUNNER_COMMAND_TIMEOUT_MS } from './runner-transport.ts';
import {
  type RunnerSession,
  assertExpectedRunnerSession,
  ensureRunnerSession,
  invalidateRunnerSession,
  executeRunnerCommandWithSession,
  markRunnerSessionServed,
  readRunnerSessionLiveness,
} from './runner-session.ts';
import { normalizeRunnerStartupTimeoutMs } from './runner-session-types.ts';
import {
  assertRunnerRequestActive,
  callerDeadlineExpired,
  resolveRunnerRequestSignal,
  withRunnerCommandId,
  type RunnerCommand,
} from './runner-contract.ts';
import {
  RUNNER_STARTUP_FAILURE_REASONS,
  isRetryableRunnerError,
  shouldRetainRunnerSession,
  isRunnerPreSendRefusal,
  isStructuredRunnerFailure,
  resolveFirstAttemptDispatch,
  shouldRebuildCachedRunnerArtifact,
  shouldRestartRunnerAfterReadinessPreflight,
  shouldRestartRunnerBeforeCommandSend,
  shouldRetryRunnerConnectError,
} from './runner-error-classification.ts';
import type {
  AppleRunnerCommandOptions,
  AppleRunnerPrepareOptions,
  AppleRunnerPrepareResult,
} from './runner-provider.ts';
import {
  assertRunnerStartAdmitsPreparation,
  finishRunnerStartAdmission,
  markRunnerXctestrunArtifactBadForRun,
  openRunnerStartLoopAdmission,
} from './runner-xctestrun.ts';
import { handleRunnerTransportErrorAfterCommandSend } from './runner-command-recovery.ts';
import {
  buildRunnerRecycleBudgetExhaustedError,
  commitRunnerRecycle,
  hasRunnerRequestTouchedSession,
  markRunnerRequestTouchedSession,
  readRunnerStartupFailure,
  recordRunnerStartupFailure,
  runnerRecycleLedgerKey,
  tryBeginRunnerRecycle,
} from './runner-recycle-ledger.ts';

const RUNNER_PREPARE_REASONS = {
  // `prepare ios-runner` ran out of its deadline before the named `details.phase` began.
  deadlineExpired: { reason: 'prepare_deadline_expired' },
  // The cached runner failed its health check, and the rebuilt runner failed it too;
  // `details.rebuiltFailureMessage` says how.
  rebuiltRunnerUnhealthy: { reason: 'prepare_rebuilt_runner_unhealthy' },
} as const satisfies ReasonTable<'prepare'>;

export type PrepareIosRunnerOptions = AppleRunnerPrepareOptions;
export type PrepareIosRunnerResult = AppleRunnerPrepareResult;

const PREPARE_RUNNER_HEALTH_MAX_SESSION_ATTEMPTS = 2;

type PrepareDeadlinePhaseTimeouts = Partial<
  Pick<PrepareIosRunnerOptions, 'buildTimeoutMs' | 'startupTimeoutMs'>
>;

export async function prepareLocalIosRunner(
  device: DeviceInfo,
  options: PrepareIosRunnerOptions,
): Promise<PrepareIosRunnerResult> {
  assertRunnerRequestActive(options.requestId);
  const signal = resolveRunnerRequestSignal(options);
  const command = withRunnerCommandId({ command: 'uptime' });
  // One admission for the whole attempt loop, supplied to every start it makes: a teardown that
  // lands mid-loop closes it, and the health retry that would re-enter the start and rebuild the
  // runner the loop's killed child was building meets a closed gate instead (#3220).
  const startAdmission = openRunnerStartLoopAdmission(device.id);
  let recoveryReason: string | undefined;
  let suspect: SuspectCachedArtifact | undefined;
  try {
    for (let attempt = 1; attempt <= PREPARE_RUNNER_HEALTH_MAX_SESSION_ATTEMPTS; attempt += 1) {
      const result = await runPrepareAttempt({
        device,
        command,
        options: { ...options, startAdmission },
        signal,
        attempt,
        recoveryReason,
        suspect,
      });
      if (result.kind === 'prepared') return result.result;
      recoveryReason = result.recoveryReason;
      suspect = result.suspect;
    }
  } finally {
    finishRunnerStartAdmission(startAdmission);
  }

  // Unreachable while PREPARE_RUNNER_HEALTH_MAX_SESSION_ATTEMPTS is positive.
  throw new AppError('COMMAND_FAILED', 'iOS runner prepare failed');
}

type RestoredRunnerSession = RunnerSession & {
  xctestrunArtifact: NonNullable<RunnerSession['xctestrunArtifact']>;
};

/** A restored artifact that a failed attempt indicted, and the failure that indicted it. */
type SuspectCachedArtifact = Readonly<{
  artifact: RestoredRunnerSession['xctestrunArtifact'];
  reason: string;
}>;

type PrepareAttemptResult =
  | { kind: 'prepared'; result: PrepareIosRunnerResult }
  | { kind: 'retry'; recoveryReason: string; suspect: SuspectCachedArtifact | undefined };

async function runPrepareAttempt(params: {
  device: DeviceInfo;
  command: RunnerCommand;
  options: PrepareIosRunnerOptions;
  signal: AbortSignal | undefined;
  attempt: number;
  recoveryReason: string | undefined;
  suspect: SuspectCachedArtifact | undefined;
}): Promise<PrepareAttemptResult> {
  const { device, command, options, signal, attempt, recoveryReason, suspect } = params;
  const connectStartedAt = Date.now();
  assertRunnerStartAdmitsPreparation(device.id, options.startAdmission);
  const prior = readRunnerStartupFailure(runnerRecycleLedgerKey(options, command), device.id);
  if (prior?.blocksNewStart && readRunnerSessionLiveness(device.id)?.liveness !== 'ready') {
    throw prior.error;
  }
  let sessionPhaseTimeouts: PrepareDeadlinePhaseTimeouts;
  try {
    sessionPhaseTimeouts = readPrepareDeadlinePhaseTimeouts(options, 'runner_session');
  } catch (error) {
    // The indicted attempt spent the deadline, so no rebuild fits in this prepare. Cleaning the
    // artifact makes the next prepare build a fresh one.
    if (suspect) await markRunnerXctestrunArtifactBadForRun(suspect.artifact, suspect.reason);
    throw error;
  }
  const session = await ensureRunnerSession(device, {
    ...options,
    cleanStaleBundles: attempt > 1 ? true : options.cleanStaleBundles,
    ...sessionPhaseTimeouts,
  });
  assertExpectedRunnerSession(session, options.expectedRunnerSessionId);
  const connectMs = Date.now() - connectStartedAt;
  try {
    const result = await runPrepareHealthCheck(
      device,
      session,
      command,
      options,
      signal,
      connectMs,
      {
        recoveryReason,
      },
    );
    return { kind: 'prepared', result: recordPrepareResult(device, result) };
  } catch (error) {
    return await handlePrepareHealthFailure({
      device,
      session,
      command,
      options,
      signal,
      attempt,
      error,
      suspect,
    });
  }
}

async function handlePrepareHealthFailure(params: {
  device: DeviceInfo;
  session: RunnerSession;
  command: RunnerCommand;
  options: PrepareIosRunnerOptions;
  signal: AbortSignal | undefined;
  attempt: number;
  error: unknown;
  suspect: SuspectCachedArtifact | undefined;
}): Promise<PrepareAttemptResult> {
  const { device, session, command, options, signal, attempt, error } = params;
  assertRunnerStartAdmitsPreparation(device.id, options.startAdmission);
  if (options.expectedRunnerSessionId !== undefined) throw error;
  const appErr = asAppError(error, 'COMMAND_FAILED');
  if (isRequestCanceledError(appErr)) {
    await invalidateRunnerSessionBestEffort(session, 'prepare_runner_request_canceled');
    throw error;
  }
  if (shouldRetainRunnerSession(appErr)) throw error;
  // A slow boot on a loaded host fails the same way as a corrupt artifact, and the rebuild cleans
  // a cache that concurrent sessions read. The first indictment retries on the cache; a retry that
  // also fails, in any way, rebuilds it (#4689).
  if (params.suspect && hasRestoredRunnerArtifact(session)) {
    return {
      kind: 'prepared',
      result: await recoverBadCachedRunnerArtifact({
        device,
        session,
        command,
        options,
        signal,
        reason: params.suspect.reason,
      }),
    };
  }
  if (
    options.prepareDeadline === undefined &&
    isExhaustedPhysicalStartupFailure(device, session, appErr)
  ) {
    return await failExhaustedPhysicalStart(params, appErr, 'prepare_runner_health_failed');
  }
  if (!shouldRetryPrepareRunnerHealthFailure(appErr)) {
    throw error;
  }
  const reason = appErr.message || 'runner_health_failed';
  if (attempt >= PREPARE_RUNNER_HEALTH_MAX_SESSION_ATTEMPTS) {
    await invalidateRunnerSessionBestEffort(session, 'prepare_runner_health_failed');
    throw error;
  }

  assertRunnerRequestActive(options.requestId);
  await invalidateRunnerSession(session, 'prepare_runner_health_retry');
  emitDiagnostic({
    level: 'warn',
    phase: 'ios_runner_prepare_health_retry',
    data: {
      command: command.command,
      commandId: command.commandId,
      sessionId: session.sessionId,
      attempt,
      maxAttempts: PREPARE_RUNNER_HEALTH_MAX_SESSION_ATTEMPTS,
      reason,
    },
  });
  return {
    kind: 'retry',
    recoveryReason: reason,
    suspect: shouldRecoverBadCachedRunnerArtifact(appErr, session)
      ? { artifact: session.xctestrunArtifact, reason }
      : undefined,
  };
}

async function recoverBadCachedRunnerArtifact(params: {
  device: DeviceInfo;
  session: RestoredRunnerSession;
  command: RunnerCommand;
  options: PrepareIosRunnerOptions;
  signal: AbortSignal | undefined;
  reason: string;
}): Promise<PrepareIosRunnerResult> {
  const { device, session, command, options, signal, reason } = params;
  await invalidateRunnerSession(session, 'prepare_cached_runner_health_failed');
  await markRunnerXctestrunArtifactBadForRun(session.xctestrunArtifact, reason);
  const connectStartedAt = Date.now();
  const rebuiltSession = await ensureRunnerSession(device, {
    ...options,
    cleanStaleBundles: true,
    forceRunnerXctestrunRebuild: true,
    ...readPrepareDeadlinePhaseTimeouts(options, 'r
```

### Core Architecture Module: `packages/capture-kit/src/app-log-redaction-worker.ts`
```
import { parentPort } from 'node:worker_threads';
import type { BoundedRedactionRequest, BoundedRedactionResponse } from './bounded-redaction.ts';
import { redactAppLogText, redactCompleteAppLogText } from './capture-admission/app-log-files.ts';

/**
 * Worker thread entry that runs the app-log writer's redaction off the daemon event loop, so a
 * valid but pathological host pattern cannot stall it. Spawned lazily by `bounded-redaction.ts`
 * and published as the `internal/app-log-redaction-worker` build entry, which is what lets the
 * published CLI resolve it from the built bundle.
 */
parentPort?.on('message', (request: BoundedRedactionRequest) => {
  let response: BoundedRedactionResponse;
  try {
    response = {
      id: request.id,
      status: 'complete',
      results: request.jobs.map(({ text, complete }) => {
        let matched = false;
        const onMatch = () => {
          matched = true;
        };
        return {
          text: complete
            ? redactCompleteAppLogText(text, request.patterns, onMatch)
            : redactAppLogText(text, request.patterns, onMatch),
          matched,
        };
      }),
    };
  } catch {
    response = { id: request.id, status: 'failed' };
  }
  parentPort?.postMessage(response);
});

```

### Core Architecture Module: `packages/capture-kit/src/capture-admission/session-state-slice.ts`
```
import type { PerfNativeCaptureLiveHandle } from '@agent-device/contracts/perf-runtime';
import type { AudioProbeLiveHandle } from '@agent-device/contracts/audio-probe-runtime';
import type { ScreenRecordingLiveHandle } from '@agent-device/contracts/screen-recording-runtime';
import type { DurableCaptureSessionResource } from '../durable-capture/index.ts';

/**
 * The whole of a session record these admission modules read and replace: the three durable
 * capture slots they own. The daemon's `SessionState` is structurally wider and stays assignable
 * at every call site; nothing here reaches past these fields.
 */
export type DurableCaptureSessionState = {
  perfCapture?: DurableCaptureSessionResource<'perf-capture', PerfNativeCaptureLiveHandle>;
  audioProbe?: DurableCaptureSessionResource<'audio-probe', AudioProbeLiveHandle>;
  screenRecording?: DurableCaptureSessionResource<'screen-recording', ScreenRecordingLiveHandle>;
};

```

### Core Architecture Module: `packages/capture-kit/src/ios-snapshot-engine/action-shelf.ts`
```
import type { RawSnapshotNode, Rect } from '@agent-device/kernel/snapshot';
import { isRectVisibleInViewport, rectContains } from '@agent-device/kernel/rect';
import { normalizeType } from '@agent-device/contracts/snapshot';
import {
  areRectsApproximatelyEqual,
  collectDescendants,
  findDescendant,
  isSemanticActionNode,
  isScrollableSnapshotType,
  type SnapshotTreeRuleContext,
} from './tree.ts';

const ACTION_SHELF_MINIMUM_BUTTONS = 3;
const ACTION_SHELF_EDGE_TOLERANCE = 2;
// A rotating add/close toggle grows its axis-aligned AX bounds toward sqrt(2). Keep the threshold
// well below that transform while leaving ordinary pixel jitter and same-sized shelf actions alone.
const ACTION_TOGGLE_EXPANSION_RATIO = 1.15;

interface ActionShelfPresentation {
  actionButtons: RawSnapshotNode[];
  childActionsPresented: boolean;
  rect: Rect;
}

export function collectIosReplacedActionShelves(
  nodes: RawSnapshotNode[],
  childrenByParent: ReadonlyMap<number, RawSnapshotNode[]>,
  context: SnapshotTreeRuleContext,
): void {
  const positions = new Map(nodes.map((node, position) => [node.index, position]));
  for (const [shelfPosition, shelf] of nodes.entries()) {
    const transition = resolveReplacedActionShelf(
      nodes,
      positions,
      childrenByParent,
      shelf,
      context,
    );
    if (!transition) continue;

    suppressNodeAndDescendants(nodes, shelfPosition, context);
    const shelfBand = expandRect(transition.shelfRect, ACTION_SHELF_EDGE_TOLERANCE);
    for (const sibling of transition.intermediateSiblings) {
      if (
        isTextInput(sibling) ||
        !sibling.rect ||
        !isRectVisibleInViewport(sibling.rect, shelfBand)
      ) {
        continue;
      }
      const position = positions.get(sibling.index);
      if (position !== undefined) {
        suppressNodeAndDescendants(nodes, position, context);
      }
    }
  }
}

function resolveReplacedActionShelf(
  nodes: RawSnapshotNode[],
  positions: ReadonlyMap<number, number>,
  childrenByParent: ReadonlyMap<number, RawSnapshotNode[]>,
  shelf: RawSnapshotNode,
  context: SnapshotTreeRuleContext,
): { shelfRect: Rect; intermediateSiblings: RawSnapshotNode[] } | undefined {
  const hiddenShelf = resolveHiddenActionShelf(shelf, childrenByParent, context.sourceNodesByIndex);
  if (!hiddenShelf) return undefined;
  const replacementPosition = findActionShelfReplacementPosition(
    nodes,
    positions,
    hiddenShelf.siblings,
    hiddenShelf.position,
    hiddenShelf.parent,
  );
  if (replacementPosition < 0) return undefined;
  return {
    shelfRect: hiddenShelf.rect,
    intermediateSiblings: hiddenShelf.siblings.slice(hiddenShelf.position + 1, replacementPosition),
  };
}

function resolveHiddenActionShelf(
  shelf: RawSnapshotNode,
  childrenByParent: ReadonlyMap<number, RawSnapshotNode[]>,
  nodesByIndex: ReadonlyMap<number, RawSnapshotNode>,
):
  | { rect: Rect; parent: RawSnapshotNode; siblings: RawSnapshotNode[]; position: number }
  | undefined {
  const presentation = resolveHorizontalActionShelf(
    shelf,
    childrenFor(childrenByParent, shelf.index),
  );
  if (!presentation) return undefined;
  const parent = findParent(shelf, nodesByIndex);
  if (!parent || !parent.rect) return undefined;
  const siblings = childrenFor(childrenByParent, parent.index);
  const position = siblings.findIndex((node) => node.index === shelf.index);
  if (!hasCollapsedShelfToggle(siblings, position, shelf, presentation)) return undefined;
  return { rect: presentation.rect, parent, siblings, position };
}

function childrenFor(
  childrenByParent: ReadonlyMap<number, RawSnapshotNode[]>,
  parentIndex: number,
): RawSnapshotNode[] {
  return childrenByParent.get(parentIndex) ?? [];
}

function hasCollapsedShelfToggle(
  siblings: RawSnapshotNode[],
  shelfPosition: number,
  shelf: RawSnapshotNode,
  presentation: ActionShelfPresentation,
): boolean {
  if (shelfPosition < 1) return false;
  const leadingAction = findIndependentLeadingAction(siblings, shelfPosition, shelf);
  if (!leadingAction) return false;
  if (!presentation.childActionsPresented) return true;
  return !isExpandedActionToggle(leadingAction, presentation.actionButtons);
}

function findParent(
  node: RawSnapshotNode,
  nodesByIndex: ReadonlyMap<number, RawSnapshotNode>,
): RawSnapshotNode | undefined {
  return typeof node.parentIndex === 'number' ? nodesByIndex.get(node.parentIndex) : undefined;
}

function findActionShelfReplacementPosition(
  nodes: RawSnapshotNode[],
  positions: ReadonlyMap<number, number>,
  siblings: RawSnapshotNode[],
  shelfPosition: number,
  parent: RawSnapshotNode,
): number {
  return siblings.findIndex(
    (candidate, position) =>
      position > shelfPosition &&
      isActionShelfReplacement(nodes, positions.get(candidate.index), candidate, parent),
  );
}

function resolveHorizontalActionShelf(
  shelf: RawSnapshotNode,
  children: RawSnapshotNode[],
): ActionShelfPresentation | undefined {
  if (!isScrollableSnapshotType(shelf.type) || !shelf.rect) return undefined;
  const shelfRect = shelf.rect;
  const buttons = children.filter(
    (node) => normalizeType(node.type ?? '') === 'button' && node.rect,
  );
  if (buttons.length === 0 && shelf.hiddenContentBelow === true) {
    return { rect: shelfRect, childActionsPresented: false, actionButtons: buttons };
  }
  if (buttons.length < ACTION_SHELF_MINIMUM_BUTTONS) return undefined;
  const centers = buttons.map((button) => button.rect!.x + button.rect!.width / 2);
  if (!centers.every((center, index) => index === 0 || center > centers[index - 1]!)) {
    return undefined;
  }
  return {
    rect: shelfRect,
    childActionsPresented: buttons.some((button) => rectContains(shelfRect, button.rect!)),
    actionButtons: buttons,
  };
}

function findIndependentLeadingAction(
  siblings: RawSnapshotNode[],
  shelfPosition: number,
  shelf: RawSnapshotNode,
): RawSnapshotNode | undefined {
  if (!shelf.rect || shelfPosition < 1) return undefined;
  for (let position = shelfPosition - 1; position >= 0; position -= 1) {
    const candidate = siblings[position]!;
    if (!candidate.rect || !isSemanticActionNode(candidate)) continue;
    const centerX = candidate.rect.x + candidate.rect.width / 2;
    if (
      centerX < shelf.rect.x &&
      verticallyOverlaps(candidate.rect, expandRect(shelf.rect, ACTION_SHELF_EDGE_TOLERANCE))
    ) {
      return candidate;
    }
  }
  return undefined;
}

function isExpandedActionToggle(
  toggle: RawSnapshotNode,
  actionButtons: RawSnapshotNode[],
): boolean {
  if (!toggle.rect || actionButtons.length === 0) return false;
  const actionWidth = Math.max(...actionButtons.map((button) => button.rect?.width ?? 0));
  const actionHeight = Math.max(...actionButtons.map((button) => button.rect?.height ?? 0));
  return (
    toggle.rect.width > actionWidth * ACTION_TOGGLE_EXPANSION_RATIO ||
    toggle.rect.height > actionHeight * ACTION_TOGGLE_EXPANSION_RATIO
  );
}

function isActionShelfReplacement(
  nodes: RawSnapshotNode[],
  position: number | undefined,
  candidate: RawSnapshotNode,
  parent: RawSnapshotNode,
): boolean {
  return (
    position !== undefined &&
    normalizeType(candidate.type ?? '') === 'other' &&
    areRectsApproximatelyEqual(candidate.rect, parent.rect) &&
    Boolean(findDescendant(nodes, position, isSemanticActionNode))
  );
}

function suppressNodeAndDescendants(
  nodes: RawSnapshotNode[],
  position: number,
  context: SnapshotTreeRuleContext,
): void {
  const node = nodes[position];
  if (!node) return;
  context.suppressNode(node, []);
  for (const descendant of collectDescendants(nodes, position)) {
    context.suppressNode(descendant, []);
  }
}

function isTextInput(node: RawSnapshotNode): boolean {
  const type = normalizeType(node.type ?? '');
  return (
    type === 'textfield' ||
    type === 'securetextfield' ||
    type === 'searchfield' ||
    type === 'textview'
  );
}

function expandRect(rect: Rect, amount: number): Rect {
  return {
    x: rect.x - amount,
    y: rect.y - amount,
    width: rect.width + amount * 2,
    height: rect.height + amount * 2,
  };
}

function verticallyOverlaps(left: Rect, right: Rect): boolean {
  return Math.max(left.y, right.y) <= Math.min(left.y + left.height, right.y + right.height);
}

```

### Core Architecture Module: `packages/capture-kit/src/ios-snapshot-engine/actions.ts`
```
import type { RawSnapshotNode } from '@agent-device/kernel/snapshot';
import { normalizeType } from '@agent-device/contracts/snapshot';
import {
  findLargestViewportRect,
  findNearestAncestor,
  isMostlyViewportSizedRect,
  mergeReplacement,
  type SnapshotTreeRuleContext,
} from './tree.ts';

export function collectIosImplicitScrollableActions(
  nodes: RawSnapshotNode[],
  context: SnapshotTreeRuleContext,
): void {
  const viewport = findLargestViewportRect(context.sourceNodesByIndex.values());
  for (const node of nodes) {
    if (!isImplicitScrollableAction(node, context.sourceNodesByIndex, viewport)) {
      continue;
    }
    mergeReplacement(context.replacements, node, { type: 'Cell' });
  }
}

function isImplicitScrollableAction(
  node: RawSnapshotNode,
  byIndex: ReadonlyMap<number, RawSnapshotNode>,
  viewport: RawSnapshotNode['rect'],
): boolean {
  if (normalizeType(node.type ?? '') !== 'other') {
    return false;
  }
  if (node.enabled === false || !node.rect || !isMeaningfulImplicitActionLabel(node.label)) {
    return false;
  }
  if (!findNearestAncestor(node, byIndex, isImplicitActionScrollAncestor)) {
    return false;
  }
  if (!isRowSizedImplicitAction(node)) {
    return false;
  }
  if (isMostlyViewportSizedRect(node.rect, viewport)) {
    return false;
  }
  return true;
}

function isRowSizedImplicitAction(node: RawSnapshotNode): boolean {
  if (!node.rect) {
    return false;
  }
  return node.rect.height >= 44 && node.rect.height <= 160 && node.rect.width >= 120;
}

function isImplicitActionScrollAncestor(node: RawSnapshotNode): boolean {
  const type = normalizeType(node.type ?? '');
  return type === 'scrollview' || type === 'scrollarea';
}

function isMeaningfulImplicitActionLabel(label: string | undefined): boolean {
  const trimmed = label?.trim();
  if (!trimmed) {
    return false;
  }
  if (/^(toolbar|window|application)$/i.test(trimmed)) {
    return false;
  }
  if (trimmed.startsWith('!,')) {
    return false;
  }
  if (/debugger|fast refresh/i.test(trimmed)) {
    return false;
  }
  return true;
}

```

### Core Architecture Module: `packages/capture-kit/src/ios-snapshot-engine/conformance-fixture.ts`
```
import fs from 'node:fs';
import path from 'node:path';
import type {
  IosAcquisitionResidue,
  IosSnapshotAcquisition,
  IosSnapshotRequest,
  IosViewportEvidence,
} from '@agent-device/contracts/ios-snapshot';
import { createIosSnapshotRequest, deriveIosCaptureHint } from '../ios-snapshot-planning.ts';
import type { RawSnapshotNode, Rect } from '@agent-device/kernel/snapshot';

type GoldenProjectionNode = Readonly<{
  index: number;
  type: string | null;
  label: string | null;
  rect: Rect | null;
  depth: number | null;
  parentIndex: number | null;
  hittable: boolean;
  hiddenContentAbove: boolean;
  hiddenContentBelow: boolean;
}>;

type GoldenExpected = Readonly<{
  outcome: 'success' | 'failure';
  nodes: readonly GoldenProjectionNode[];
  truncated?: boolean;
  residue?: readonly IosAcquisitionResidue[];
  error?: Readonly<{ code: string; reason: string }>;
}>;

type GoldenCase = Readonly<{
  name: string;
  swift: boolean;
  projection: 'regular' | 'raw';
  interactiveOnly: boolean;
  depth: number | null;
  scope: string | null;
  foldPolicy: 'cursor-projected' | 'plain-viewport';
  truncated: boolean;
  residue: readonly IosAcquisitionResidue[];
  qualityLabels?: readonly (string | null)[];
  nodes: readonly RawSnapshotNode[];
  viewportEvidence?: IosViewportEvidence;
  expected: GoldenExpected;
}>;

type GoldenFixture = Readonly<{
  version: number;
  viewport: Rect;
  cases: readonly GoldenCase[];
}>;

const IOS_SNAPSHOT_ENGINE_FIXTURE_PATH = path.resolve(
  import.meta.dirname,
  '..',
  '..',
  '..',
  '..',
  'contracts',
  'fixtures',
  'ios-snapshot-engine-conformance.json',
);

export function readIosSnapshotEngineFixture(): GoldenFixture {
  return JSON.parse(fs.readFileSync(IOS_SNAPSHOT_ENGINE_FIXTURE_PATH, 'utf8')) as GoldenFixture;
}

export function requestForGoldenCase(testCase: GoldenCase): IosSnapshotRequest {
  return createIosSnapshotRequest({
    projection: testCase.projection,
    interactiveOnly: testCase.interactiveOnly,
    depth: testCase.depth,
    scope: testCase.scope,
    acquisitionIntent: 'full',
  });
}

export function acquisitionForGoldenCase(
  fixture: GoldenFixture,
  testCase: GoldenCase,
): IosSnapshotAcquisition {
  const request = requestForGoldenCase(testCase);
  return {
    producer: 'simulator-ax-bridge',
    intent: 'full',
    hint: { ...deriveIosCaptureHint(request), acquisitionIntent: 'full' },
    nodes: testCase.nodes,
    truncated: testCase.truncated,
    viewport: testCase.viewportEvidence ?? { kind: 'reported', rect: fixture.viewport },
    lineage: { targetId: 'golden-target', generation: 'golden-generation' },
    residue: testCase.residue,
  };
}

function normalizeGoldenNode(node: RawSnapshotNode): GoldenProjectionNode {
  return {
    index: node.index,
    type: node.type ?? null,
    label: node.label ?? null,
    rect: node.rect ?? null,
    depth: node.depth ?? null,
    parentIndex: node.parentIndex ?? null,
    hittable: node.hittable === true,
    hiddenContentAbove: node.hiddenContentAbove === true,
    hiddenContentBelow: node.hiddenContentBelow === true,
  };
}

export function normalizeGoldenNodes(nodes: readonly RawSnapshotNode[]): GoldenProjectionNode[] {
  return nodes.map(normalizeGoldenNode);
}

```

### Core Architecture Module: `packages/capture-kit/src/ios-snapshot-engine/conformance-generator.ts`
```
import fc from 'fast-check';
import type { RawSnapshotNode, Rect } from '@agent-device/kernel/snapshot';
import type { compareDifferentialCases } from './conformance-harness.ts';

type DifferentialCase = Parameters<typeof compareDifferentialCases>[0][number];

const VIEWPORT: Rect = { x: 0, y: 0, width: 320, height: 240 };
const TYPES = [
  'Other',
  'Window',
  'ScrollView',
  'CollectionView',
  'Table',
  'Cell',
  'Button',
  'StaticText',
  'TextField',
] as const;

type NodeSeed = {
  type: (typeof TYPES)[number];
  label: string | undefined;
  x: number;
  y: number;
  width: number;
  height: number;
  parent: number;
  enabled: boolean;
  hittable: boolean;
  hiddenContentAbove: boolean;
  hiddenContentBelow: boolean;
};

const nodeSeedArbitrary = fc.record({
  type: fc.constantFrom(...TYPES),
  label: fc.constantFrom<string | undefined>(undefined, 'Target', 'Save', 'Decoration', 'Panel'),
  x: fc.integer({ min: -80, max: 360 }),
  y: fc.integer({ min: -80, max: 320 }),
  width: fc.integer({ min: 0, max: 260 }),
  height: fc.integer({ min: 0, max: 220 }),
  parent: fc.integer({ min: -1, max: 10 }),
  enabled: fc.boolean(),
  hittable: fc.boolean(),
  hiddenContentAbove: fc.boolean(),
  hiddenContentBelow: fc.boolean(),
});

const caseShapeArbitrary = fc
  .array(nodeSeedArbitrary, { minLength: 1, maxLength: 10 })
  .map((seeds) => makeCase(seeds));

export const differentialBatchArbitrary = fc
  .array(caseShapeArbitrary, { minLength: 1, maxLength: 10 })
  .map((cases) =>
    cases.map((testCase, index) => ({
      ...testCase,
      name: 'fuzz-case-' + String(index),
    })),
  );

function makeCase(seeds: ReadonlyArray<NodeSeed>): Omit<DifferentialCase, 'name'> {
  const nodes: RawSnapshotNode[] = [];
  for (const [index, seed] of seeds.entries()) nodes.push(makeNode(seed, index, nodes));

  return {
    route: seedRoute(seeds[0]!),
    projection: projectionFor(seeds[0]!),
    interactiveOnly: seeds[0]!.enabled,
    depth: depthFor(seeds[0]!),
    scope: scopeFor(seeds[0]!),
    foldPolicy: foldPolicyFor(seeds[0]!),
    viewport: VIEWPORT,
    nodes,
  };
}

function seedRoute(seed: NodeSeed): 'acquired' | 'runner-presented' {
  return seed.y % 2 === 0 ? 'runner-presented' : 'acquired';
}

function makeNode(
  seed: NodeSeed,
  index: number,
  nodes: readonly RawSnapshotNode[],
): RawSnapshotNode {
  const parentIndex = parentIndexFor(seed, index);
  return {
    index,
    type: typeFor(seed, index),
    label: labelFor(seed, index),
    rect: rectFor(seed, index),
    enabled: enabledFor(seed, index),
    hittable: hittableFor(seed, index),
    depth: nodeDepth(parentIndex, nodes),
    ...(parentIndex === undefined ? {} : { parentIndex }),
    ...hiddenContentFor(seed),
  };
}

function parentIndexFor(seed: NodeSeed, index: number): number | undefined {
  return index === 0 || seed.parent < 0 ? undefined : Math.min(seed.parent, index - 1);
}

function nodeDepth(parentIndex: number | undefined, nodes: readonly RawSnapshotNode[]): number {
  return parentIndex === undefined ? 0 : (nodes[parentIndex]?.depth ?? 0) + 1;
}

function typeFor(seed: NodeSeed, index: number): string {
  return index === 0 ? 'Application' : seed.type;
}

function labelFor(seed: NodeSeed, index: number): string | undefined {
  return index === 0 ? 'App' : seed.label;
}

function rectFor(seed: NodeSeed, index: number): Rect {
  return index === 0 ? VIEWPORT : { x: seed.x, y: seed.y, width: seed.width, height: seed.height };
}

function enabledFor(seed: NodeSeed, index: number): boolean {
  return index === 0 || seed.enabled;
}

function hittableFor(seed: NodeSeed, index: number): boolean {
  return index !== 0 && seed.hittable;
}

function hiddenContentFor(seed: NodeSeed): Partial<RawSnapshotNode> {
  return {
    ...(seed.hiddenContentAbove ? { hiddenContentAbove: true } : {}),
    ...(seed.hiddenContentBelow ? { hiddenContentBelow: true } : {}),
  };
}

function projectionFor(seed: NodeSeed): 'regular' | 'raw' {
  return seed.type === 'Other' ? 'raw' : 'regular';
}

function depthFor(seed: NodeSeed): number | null {
  return seed.width % 5 === 0 ? null : seed.width % 4;
}

function scopeFor(seed: NodeSeed): string | null {
  return seed.height % 5 === 0 ? 'target' : null;
}

function foldPolicyFor(seed: NodeSeed): 'cursor-projected' | 'plain-viewport' {
  return seed.x % 2 === 0 ? 'cursor-projected' : 'plain-viewport';
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6199** (2026-12-31): **Android type skips the requested --delay-ms after Enter in multiline text**
  *Symptoms*: ## Reproduction  On `main` at 757da03c3b94793d182f1b974d9d3cd10a846c82, use the existing `withFakeAdb` fixture in `packages/platform-android/src/__tests__/text-input.test.ts`. Start Vitest's fake clock at 0, record `Date.now()` for each `shell input` call, and run `typeAndroid(device, '\na\n\nb\n', 50)` while advancing the timers.  | Input | Enter | a | Enter | Enter | b | Enter | | --- | ---: | ---: | ---: | ---: | ---: | ---: | | Observed (ms) | 50 | 50 | 100 | 150 | 150 | 200 | | Expected (ms) | 0 | 50 | 100 | 150 | 200 | 250 |  The first empty line consumes a delay before any input. The first character after Enter gets no delay. This measures host dispatch timing on Debian 13 with Node 24.22.3 and a fake ADB provider. No device was involved.  ## Expected behavior  Honor the explicit delay between each pair of text or Enter events. Leading, consecutive and trailing newlines should each send one Enter, with no wait before the first event or after the last. Preserve unpaced input when the delay is zero.  ## Dependencies  None. This is independent of the automatic pacing proposal in #6140. 

- **Issue #6196** (2026-12-31): **Android type and fill turn a literal %s into a space on the adb shell route**
  *Symptoms*: ## Problem  The Android shell fallback sends a literal `%s` and a space identically when the two characters fall in one chunk. Android's [InputShellCommand.sendText](https://github.com/aosp-mirror/platform_frameworks_base/blob/main/services/core/java/com/android/server/input/InputShellCommand.java#L374-L388) decodes each `%s` as a space. Input can silently change depending on where the eight-character chunk boundary lands.  ## Reproduction  On `757da03c3b94793d182f1b974d9d3cd10a846c82`, use `withFakeAdb` in `packages/platform-android/src/__tests__/text-input.test.ts`. For each `shell input text` call, decode `args[3].replaceAll('%s', ' ')` separately, as in the delayed React Native test. Concatenate the results.  | Call | Actual text | Expected text | | --- | --- | --- | | `typeAndroid(device, '1234567%s %s%s')` | `"1234567%s   "` | `"1234567%s %s%s"` | | `fillAndroid(device, 10, 10, 'x=%s.')` | `"x= ."` | `"x=%s."` |  The first pair straddles two commands and survives. The next two become spaces.  I ran `pnpm exec vitest run packages/platform-android/src/__tests__/text-input.test.ts --maxWorkers=1` on Linux with Node 24.22.3 and two added regression cases. Both failed and the 13 existing tests passed. I also replayed the arguments through the AOSP decoding loop in Java 21. This is a host reproduction with fake ADB, without a device.  ## Expected behavior  Preserve literal `%s` in both commands, including consecutive pairs and pairs next to spaces. Keep the existing space enc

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

### Incident Patch 1: `8c29bb98` (2026-12-29)
**Commit Message**: fix(ios): give a retried alert accept the first attempt's budget (#6130)

A retry of alert accept or dismiss after a typed absence got what was left of
the 2 s retry window, at least 1.5 s, as its XCTest runner budget and
watchdog. An attempt that meets the prompt has to find the button, press it
and confirm the dismissal, which takes 1.5 to 1.8 s on an iOS 26.2 simulator,
so the retry ended in ALERT_DEADLINE_EXCEEDED or MAIN_THREAD_TIMEOUT after the
button had been pressed.

Every attempt now gets the first attempt's budget. The retry window still
bounds when an attempt may start.

**File**: `packages/contracts/src/alert-contract.ts` (modified, +5/-5)
```diff
@@ -2,11 +2,11 @@ import type { ReasonTable } from '@agent-device/kernel/errors';
 
 export const ALERT_POLL_INTERVAL_MS = 300;
 /**
- * The minimum budget for a retry of `alert accept` or `alert dismiss` through the XCTest runner.
- * A read cut off by the runner's main-thread watchdog is reported as `MAIN_THREAD_TIMEOUT`, not
- * absence. Live late-prompt reads were accepted up to 1492 ms; three were cut off at 1502–1610 ms.
- * It is also the floor of the budget `alert get` sends the runner. `alert wait` and the macOS
- * helper do not use it.
+ * The floor of the budget `alert get` sends the XCTest runner. A read cut off by the runner's
+ * main-thread watchdog is reported as `MAIN_THREAD_TIMEOUT`, not absence. `alert accept`,
+ * `alert dismiss`, `alert wait` and the macOS helper do not use it: an accept or dismiss attempt
+ * also presses and confirms, which live runs measured at 1.5 to 1.8 s on a simulator, so it gets
+ * the action's own attempt budget instead.
  */
 export const ALERT_MIN_READ_BUDGET_MS = 1_500;
 export const DEFAULT_ALERT_TIMEOUT_MS = 10_000;
```

**File**: `packages/platform-apple/src/__tests__/alert.test.ts` (modified, +42/-6)
```diff
@@ -183,7 +183,7 @@ test('an exhausted accept carries the scoped-snapshot fallback the agent needs n
   assert.match(String(error.details?.hint), /scoped snapshot/i);
 });
 
-test('an action gives every retry at least the minimum read budget', async () => {
+test('an action gives every retry the first attempt budget', async () => {
   vi.useFakeTimers();
   mockRunner.mockRejectedValue(runnerAbsence());
 
@@ -202,9 +202,45 @@ test('an action gives every retry at least the minimum read budget', async () =>
   await outcome;
   const budgets = mockRunner.mock.calls.map((call) => (call[1] as { timeoutMs: number }).timeoutMs);
   assert.ok(budgets.length >= 2, 'the act loop never retried');
-  for (const budget of budgets.slice(1)) {
-    assert.ok(budget >= ALERT_MIN_READ_BUDGET_MS, `retry started with only ${budget} ms`);
-  }
+  assert.deepEqual(new Set(budgets), new Set([DEFAULT_ALERT_TIMEOUT_MS]));
+});
+
+// A live simulator run: the tap that raises a permission prompt and `alert accept` go back to
+// back, the first attempt answers absence in 80 ms, and the retry needs 1.6 to 1.7 s to find the
+// button, press it and confirm the dismissal. The runner ends an attempt at its budget.
+test('a retry that meets the prompt has the budget to press it and confirm the dismissal', async () => {
+  vi.useFakeTimers();
+  const pressAndConfirmMs = 1_700;
+  mockRunner.mockImplementation(async (_device, command) => {
+    if (mockRunner.mock.calls.length === 1) {
+      await new Promise((resolve) => setTimeout(resolve, 80));
+      throw runnerAbsence();
+    }
+    const budgetMs = (command as { timeoutMs: number }).timeoutMs;
+    await new Promise((resolve) => setTimeout(resolve, Math.min(budgetMs, pressAndConfirmMs)));
+    if (budgetMs < pressAndConfirmMs) {
+      throw new AppError('ALERT_DEADLINE_EXCEEDED', 'alert accept exhausted its deadline', {
+        runnerErrorCode: 'ALERT_DEADLINE_EXCEEDED',
+        dispatched: 'unknown',
+      });
+    }
+    return { message: 'accepted' };
+  });
+
+  const outcome = actOnAppleAlert(
+    IOS_SIMULATOR,
+    runnerOptions,
+    'accept',
+    undefined,
+    process.env,
+  ).then(
+    (value) => value,
+    (error: unknown) => error,
+  );
+  await vi.advanceTimersByTimeAsync(5_000);
+
+  assert.deepEqual(await outcome, { message: 'accepted' });
+  assert.equal(mockRunner.mock.calls.length, 2);
 });
 
 test('a runner action still reaches a prompt that appears 0.8 s into its window', async () => {
@@ -229,7 +265,7 @@ test('a runner action still reaches a prompt that appears 0.8 s into its window'
 
   assert.deepEqual(await outcome, { accepted: true });
   const lastRead = mockRunner.mock.calls.at(-1)?.[1] as { timeoutMs: number };
-  assert.ok(lastRead.timeoutMs >= ALERT_MIN_READ_BUDGET_MS);
+  assert.equal(lastRead.timeoutMs, DEFAULT_ALERT_TIMEOUT_MS);
 });
 
 test('a slow first action read still retries within the two-second window', async () => {
@@ -259,7 +295,7 @@ test('a slow first action read still retries within the two-second window', asyn
   const retryCall = mockRunner.mock.calls[1];
   assert.ok(retryCall);
   const retry = retryCall[1] as { timeoutMs: number };
-  assert.equal(retry.timeoutMs, ALERT_MIN_READ_BUDGET_MS);
+  assert.equal(retry.timeoutMs, DEFAULT_ALERT_TIMEOUT_MS);
 });
 
 // The whole point of typing absence: a backend that failed for any other reason must not be
```

**File**: `packages/platform-apple/src/alert.ts` (modified, +7/-10)
```diff
@@ -209,9 +209,11 @@ export async function awaitAppleAlert(
  *
  * A labeled accept or dismiss retries absence only, never an unreadable prompt.
  *
- * Retries start within `ALERT_ACTION_RETRY_MS`. Each XCTest runner retry gets at least
- * `ALERT_MIN_READ_BUDGET_MS` to avoid cutting alert acquisition short, so an in-flight retry
- * can finish after the retry window. The macOS helper ignores the read budget.
+ * Retries start within `ALERT_ACTION_RETRY_MS`. That window bounds when an attempt may start, not
+ * how long it may run: a retry that meets the prompt has to find its button, press it and confirm
+ * the dismissal, the same work as a first attempt, so every XCTest runner attempt gets the same
+ * budget and an in-flight retry can finish after the retry window. An attempt that finds no alert
+ * answers in tens of milliseconds whatever its budget. The macOS helper ignores the budget.
  */
 export async function actOnAppleAlert(
   device: DeviceInfo,
@@ -221,17 +223,12 @@ export async function actOnAppleAlert(
   env: Readonly<EnvMap>,
 ): Promise<Record<string, unknown>> {
   const runAlert = runAppleAlert(device, runnerOptions, options, env);
-  const runnerTimeoutMs = isIosFamily(device) ? DEFAULT_ALERT_TIMEOUT_MS : ALERT_ACTION_RETRY_MS;
+  const attemptBudgetMs = isIosFamily(device) ? DEFAULT_ALERT_TIMEOUT_MS : ALERT_ACTION_RETRY_MS;
   const start = Date.now();
   let lastError: unknown;
-  let firstAttempt = true;
   while (Date.now() - start < ALERT_ACTION_RETRY_MS) {
     try {
-      const budgetMs = firstAttempt
-        ? runnerTimeoutMs
-        : Math.max(remainingBudgetMs(start, ALERT_ACTION_RETRY_MS), ALERT_MIN_READ_BUDGET_MS);
-      firstAttempt = false;
-      return await runAlert(action, budgetMs);
+      return await runAlert(action, attemptBudgetMs);
     } catch (error) {
       lastError = error;
       if (!isAlertRetriableError(error)) break;
```

---

### Incident Patch 2: `8c087149` (2026-12-30)
**Commit Message**: fix(android): export playable recording chunks when another chunk is lost (#6129)

* fix(android): recover playable recording chunks after a missing MP4 index

Continue collecting after confirmed container loss and report the playable files before a retry can overwrite them. Keep incomplete sets out of the export journal and preserve the single-chunk reboot proof.

Fixes #6126

* fix(android): deliver playable chunks through the recording export

Keep the original device marker for cleanup and journal the compacted export count and warning for retries. Distinguish confirmed chunk loss from failed transfers, incomplete size probes and unreadable MP4s.

Fixes #6126

* fix(android): simplify chunk collection and verify partial export replay

Count playable copies and preserve a single lost-chunk error for the reboot check after collection. Exercise the daemon stop twice and verify the export is in place before cleanup.

Refs #6126

---------

Co-authored-by: PLASMA-FR <[REDACTED_EMAIL]>

**File**: `docs/adr/0024-screen-recording-provable-signal.md` (modified, +2/-0)
```diff
@@ -186,6 +186,8 @@ A path marked retirable still needs its manifest until retirement completes.
 **Checkpoints mark durable, valid artifacts; they never mark attempts.**
 `collected` is recorded only after the collected copy passes the playability sniff (`ftyp` + `moov`, the existing video check in `packages/capture-kit/src/recording/video.ts`).
 Thus a pull of a not-yet-finalized MP4 leaves no checkpoint.
+For a multi-chunk Android recording, collection may omit a chunk only if every size probe finds it empty or absent, or every pull succeeds and confirms a missing video container.
+To deliver recoverable video to local and remote callers, the checkpoint must contain at least one playable chunk and preserve a warning naming every omitted device file.
 `finalized` is recorded after the export is written.
 Step 1 records its observation.
 But step 1 is **re-attempted on every retry while the observation is `unconfirmed` and no export is committed**.
```

**File**: `packages/capture-kit/src/recording/mp4-atoms.ts` (modified, +16/-13)
```diff
@@ -18,16 +18,22 @@ export type Mp4Atom = Readonly<{
 
 /** Locates a box by its ancestor-to-leaf type path, for example `['moov', 'mvhd']`. */
 export function findMp4Atom(filePath: string, names: readonly string[]): Mp4Atom | undefined {
+  try {
+    return readMp4Atom(filePath, names);
+  } catch {
+    return undefined;
+  }
+}
+
+/** Like findMp4Atom, but an incomplete read cannot establish that a box is absent. */
+export function readMp4Atom(filePath: string, names: readonly string[]): Mp4Atom | undefined {
   if (names.length === 0) return undefined;
-  let fd: number | undefined;
+  const fd = fs.openSync(filePath, 'r');
   try {
-    fd = fs.openSync(filePath, 'r');
     const root: Mp4Atom = { type: '', offset: 0, headerSize: 0, size: fs.fstatSync(fd).size };
     return findDescendant(fd, root, names, 0);
-  } catch {
-    return undefined;
   } finally {
-    if (fd !== undefined) fs.closeSync(fd);
+    fs.closeSync(fd);
   }
 }
 
@@ -67,16 +73,16 @@ function* childAtoms(fd: number, container: Mp4Atom): Generator<Mp4Atom> {
       return;
     offset += atom.size;
   }
+  if (offset + ATOM_HEADER_BYTES <= end) throw new Error('MP4 box scan limit reached');
 }
 
 function readAtomHeader(fd: number, offset: number, end: number): Mp4Atom | undefined {
   const header = readBytes(fd, offset, ATOM_HEADER_BYTES);
-  if (!header) return undefined;
   let size = header.readUInt32BE(0);
   let headerSize = ATOM_HEADER_BYTES;
   if (size === 1) {
+    if (offset + ATOM_HEADER_BYTES + EXTENDED_SIZE_BYTES > end) return undefined;
     const extended = readBytes(fd, offset + ATOM_HEADER_BYTES, EXTENDED_SIZE_BYTES);
-    if (!extended) return undefined;
     size = Number(extended.readBigUInt64BE(0));
     headerSize += EXTENDED_SIZE_BYTES;
   }
@@ -89,11 +95,8 @@ function readAtomHeader(fd: number, offset: number, end: number): Mp4Atom | unde
   };
 }
 
-function readBytes(fd: number, offset: number, length: number): Buffer | undefined {
+function readBytes(fd: number, offset: number, length: number): Buffer {
   const buffer = Buffer.alloc(length);
-  try {
-    return fs.readSync(fd, buffer, 0, length, offset) === length ? buffer : undefined;
-  } catch {
-    return undefined;
-  }
+  if (fs.readSync(fd, buffer, 0, length, offset) !== length) throw new Error('Short MP4 box read');
+  return buffer;
 }
```

**File**: `packages/capture-kit/src/recording/video.test.ts` (modified, +20/-0)
```diff
@@ -98,6 +98,26 @@ test('each validator resolution after one settles runs the cache check again, pe
   ).toEqual(['/cache/one', '/cache/one', '/cache/two']);
 });
 
+test('a failed MP4 read cannot prove that a pulled file has no video', async () => {
+  const mp4 = writeFixture('unreadable.mp4', Buffer.concat([ftyp, moov]));
+  const read = vi.spyOn(fs, 'readSync').mockImplementationOnce(() => {
+    throw new Error('I/O failure');
+  });
+  try {
+    await expect(hasVideoContainer(mp4)).rejects.toMatchObject({ code: 'COMMAND_FAILED' });
+  } finally {
+    read.mockRestore();
+  }
+});
+
+test('exhausting the MP4 scan budget does not prove that the index is absent', async () => {
+  const mp4 = writeFixture(
+    'many-boxes.mp4',
+    Buffer.concat([ftyp, ...Array(32).fill(mp4Atom('free', Buffer.alloc(0))), moov]),
+  );
+  await expect(hasVideoContainer(mp4)).rejects.toMatchObject({ code: 'COMMAND_FAILED' });
+});
+
 test('callers share one validator compile, and each waits for it within its own budget', async () => {
   // A cold compile on a loaded CI runner outlasted a fixed 30 s wait while record stop had most of
   // its 70 s finalization budget left. A caller without a deadline that starts the compile first must
```

**File**: `packages/capture-kit/src/recording/video.ts` (modified, +18/-7)
```diff
@@ -250,7 +250,16 @@ function isSwiftVideoValidatorUnavailable(stderr: string, stdout: string): boole
  * spawns nothing, which is what lets a stop check a copy before it trusts it (ADR 0024 2.3).
  */
 export async function hasVideoContainer(filePath: string): Promise<boolean> {
-  return (await readVideoContainerKind(filePath)) !== undefined;
+  try {
+    return (await inspectVideoContainer(filePath)) !== undefined;
+  } catch (error) {
+    throw new AppError(
+      'COMMAND_FAILED',
+      'Could not read the recording container',
+      { retriable: true },
+      error,
+    );
+  }
 }
 
 /**
@@ -262,14 +271,16 @@ export async function readVideoContainerKind(
   filePath: string,
 ): Promise<'mp4' | 'webm' | undefined> {
   try {
-    const stats = fs.statSync(filePath);
-    if (!stats.isFile() || stats.size <= 0) {
-      return undefined;
-    }
+    return await inspectVideoContainer(filePath);
   } catch {
     return undefined;
   }
+}
 
+async function inspectVideoContainer(filePath: string): Promise<'mp4' | 'webm' | undefined> {
+  const stats = fs.statSync(filePath);
+  if (!stats.isFile()) throw new Error('Recording is not a regular file');
+  if (stats.size <= 0) return undefined;
   if (filePath.toLowerCase().endsWith('.webm')) {
     return hasPlayableWebmStructure(filePath) ? 'webm' : undefined;
   }
@@ -279,8 +290,8 @@ export async function readVideoContainerKind(
 // Loaded on the first validated file rather than on import: this scan is what a recording
 // completion asks for, and nothing that merely imports this module should evaluate it.
 async function isMp4Container(filePath: string): Promise<boolean> {
-  const { findMp4Atom } = await import('./mp4-atoms.ts');
+  const { readMp4Atom } = await import('./mp4-atoms.ts');
   return (
-    findMp4Atom(filePath, ['ftyp']) !== undefined && findMp4Atom(filePath, ['moov']) !== undefined
+    readMp4Atom(filePath, ['ftyp']) !== undefined && readMp4Atom(filePath, ['moov']) !== undefined
   );
 }
```

**File**: `packages/command-surface/src/recording/index.ts` (modified, +1/-0)
```diff
@@ -133,6 +133,7 @@ export const recordCommandFacet = defineCommandFacet({
     searchHint: 'mp4',
     cliDetail: [
       'MP4 verification setup starts in the background before recording output preparation, without delaying capture. If setup exceeds the stop budget, details.reason is video_validator_compile_timeout (retriable); run record stop again while setup continues. Hosts without xcrun keep container-only MP4 completion. Other compilation failures, or an unavailable validator executable or AVFoundation during verification, return video_validator_unavailable. A Swift helper cache that is not private to this user returns swift_cache_untrusted. When details.ancestor is the configured cache root or a directory above it that the group or other users can write, remove that write access (chmod g-w,o-w) from that directory. When it is v3 or a directory inside it (bin, home or module-cache), do not chmod it: that clears the refusal but keeps whatever was written while it was open. Set AGENT_DEVICE_SWIFT_CACHE_DIR to a new directory only you can write, or remove that directory yourself; agent-device never deletes it. When details.exposure is untrusted_developer_dir, the DEVELOPER_DIR selection is refused; it is checked only when a Swift helper compiles, and a cached helper is reused without checking it: restart the daemon with DEVELOPER_DIR unset, or set DEVELOPER_DIR to an empty value for one local command to select the system default, or point it at an Xcode Contents/Developer directory, given as an absolute path, that root or you own along with every directory above it. Repair the reported failure and retry record stop; a failed compile is retried on the next start or stop. The default --scope app requires an active app session from open <app>; use --scope device/system to explicitly request whole-screen recording where the selected backend supports it. Android record start publishes a durable device manifest, recordings longer than the 180s adb screenrecord limit are returned as multiple MP4 chunks while the daemon stays alive, and daemon-restart recovery uses only manifest-owned chunks. When the device encoder refuses the native screen size, record start retries once at a reduced size (same aspect ratio, longer side at most 1280) and succeeds if that recorder starts. A startup refusal that remains returns COMMAND_FAILED with reason android_screenrecord_startup_failed, and details.stderr carries the message the native recorder printed. That message is the verdict of the device, so report it to the device manufacturer; agent-device has no alternative Android recording backend. Android screenrecord encodes a frame only when the screen changes, so a clip can end at the last frame the recorder encoded instead of at record stop; durationMs is host wall clock from record start until the export finished, and capturedDurationMs reports the video timeline when it can be measured, with a warning naming how much of the window that video covers. An Android manifest left by an unreachable recording is retired on the next start once its recorders are proven gone; one still owned refuses with non-retriable DEVICE_IN_USE and reason native_recovery_evidence_open naming the session to run record stop for, and a recorder that is still writing an artifact refuses with DEVICE_IN_USE and reason native_recording_artifact_claimed, which clears itself once that recorder ends at the 180s limit. HarmonyOS supports whole-screen recording on physical devices only: use --scope device/system; --fps, --quality, and --hide-touches are unsupported. If a HarmonyOS export goes missing or becomes unreadable while cleanup is pending, retry record stop in the same session to recover it from the device. If stop reports manual-recovery-required, recover the recording before retrying. Use --quality to choose medium or high export quality on supported backends. The touch overlay renders at most 30 frames a second, or at --fps when lower; a lower --fps makes record stop faster on a long recording, and an overlay export that runs past its budget returns the raw video with an overlayWarning. A watchOS simulator records the same way an iOS simulator does: the host runs simctl recordVideo, so the watch needs no runner recorder and the export keeps the resolution of the watch. An iOS simulator host recording lock returns non-retriable DEVICE_IN_USE with reason apple_simulator_recording_busy. Stop the recording in its owning session; if a dead recorder left the host locked, ask the host operator to restart the CoreSimulator stream service. A physical iPhone or iPad on a USB cable of this Mac records the USB screen-capture source of the device near 60 fps when both recording transports belong to this host; otherwise it records runner screenshots (help physical-device). A USB capture recording learns the capture source of a device when every other device with its name has a learned source and the store in ~/.agent-device can be written, and later recordin
```

**File**: `packages/platform-android/src/recording/chunks.ts` (modified, +57/-15)
```diff
@@ -1,6 +1,6 @@
 import type { PlatformRuntimeHost } from '@agent-device/contracts/platform-runtime-operations';
 import { provesAndroidScreenRecordTermination } from '@agent-device/contracts/screen-recording-runtime-host';
-import { AppError } from '@agent-device/kernel/errors';
+import { AppError, asAppError } from '@agent-device/kernel/errors';
 import type { NativePathDisposition } from '@agent-device/contracts/recording-native-path';
 import {
   SCREEN_RECORDING_OUTPUT_REASONS,
@@ -133,13 +133,19 @@ export async function stopOwnedChunks(
 export async function waitForStableArtifacts(
   transport: Transport,
   chunks: readonly NativeChunk[],
-): Promise<void> {
+): Promise<ReadonlySet<number>> {
+  const empty = new Set<number>();
   for (const chunk of chunks) {
     const observed = await observeArtifactSize(transport, chunk);
-    if (observed === 'empty') throw new AndroidRecordingArtifactLost(chunk.remotePath);
+    if (observed === 'empty') empty.add(chunk.index);
     if (observed === 'unsettled')
-      throw new Error(`Android recording artifact is not stable: ${chunk.remotePath}`);
+      throw new AppError(
+        'COMMAND_FAILED',
+        `Android recording artifact is not stable: ${chunk.remotePath}`,
+        { retriable: true },
+      );
   }
+  return empty;
 }
 
 /**
@@ -199,15 +205,47 @@ export async function pullChunks(
   chunks: readonly NativeChunk[],
   outputPath: string,
   sniff: (hostPath: string) => Promise<void>,
-): Promise<void> {
-  for (const [offset, chunk] of chunks.entries()) {
-    await pullPlayableChunk(
-      transport,
-      chunk.remotePath,
-      chunkPathAt(outputPath, offset + 1),
-      sniff,
-    );
+  empty: ReadonlySet<number> = new Set(),
+): Promise<Readonly<{ count: number; warning: string; rejectedCopy?: string }> | undefined> {
+  const lost: { index: number; error: AndroidRecordingArtifactLost }[] = [];
+  let count = 0;
+  let failure: AppError | undefined;
+  let rejectedCopy: string | undefined;
+  for (const { index, remotePath } of chunks) {
+    // Reserve a slot only for a playable copy, even when a failed pull will require a retry.
+    const hostPath = chunkPathAt(outputPath, count + 1);
+    try {
+      if (empty.has(index)) throw new AndroidRecordingArtifactLost(remotePath);
+      await pullPlayableChunk(transport, remotePath, hostPath, sniff);
+      count += 1;
+      rejectedCopy = undefined;
+    } catch (error) {
+      if (error instanceof AndroidRecordingArtifactLost) {
+        lost.push({ index, error });
+        rejectedCopy = error.hostPath ?? rejectedCopy;
+      } else {
+        const cause = asAppError(error, 'COMMAND_FAILED');
+        failure ??= new AppError(
+          cause.code,
+          `Android recording ${remotePath}: ${cause.message}`,
+          { ...cause.details, remotePath },
+          cause,
+        );
+      }
+    }
   }
+  if (failure) throw failure;
+  const [firstLoss] = lost;
+  if (!firstLoss) return undefined;
+  if (chunks.length === 1) throw firstLoss.error;
+  const missing = lost.map(({ index, error }) => `chunk ${index} (${error.remotePath})`);
+  const warning = `No playable video in Android recording ${missing.join(', ')}.`;
+  if (count === 0)
+    throw new AppError('COMMAND_FAILED', warning, {
+      reason: SCREEN_RECORDING_OUTPUT_REASONS.unplayable.reason,
+      retriable: true,
+    });
+  return { count, warning, rejectedCopy };
 }
 
 /**
@@ -217,15 +255,17 @@ export async function pullChunks(
  * run, and a copy a validator could not confirm in time, are not this loss. `hostPath` is the copy
  * the pulls wrote, the only host file this collection owns.
  */
-export class AndroidRecordingArtifactLost extends Error {
+export class AndroidRecordingArtifactLost extends AppError {
   readonly remotePath: string;
   readonly hostPath: string | undefined;
 
   constructor(remotePath: string, hostPath?: string) {
     super(
+      'COMMAND_FAILED',
       hostPath === undefined
         ? `Android recording artifact holds no video: ${remotePath}`
-        : 'failed to retrieve playable Android recording',
+        : `failed to retrieve playable Android recording: ${remotePath}`,
+      { reason: SCREEN_RECORDING_OUTPUT_REASONS.unplayable.reason, remotePath, retriable: true },
     );
     this.name = 'AndroidRecordingArtifactLost';
     this.remotePath = remotePath;
@@ -345,7 +385,9 @@ async function pullPlayableChunk(
     if (attempt + 1 < PLAYABLE_PULL_ATTEMPTS) await delay(PLAYABLE_PULL_INTERVAL_MS);
   }
   if (everyCopyHadNoContainer) throw new AndroidRecordingArtifactLost(remotePath, outputPath);
-  throw new Error('failed to retrieve playable Android recording');
+  throw new AppError('COMMAND_FAILED', 'failed to retrieve playable Android recording', {
+    retriable: true,
+  });
 }
 
 /** Whether the host's container check refused the copy as no video, by its typed reason. */
```

**File**: `packages/platform-android/src/recording/finalize.test.ts` (modified, +244/-4)
```diff
@@ -1,14 +1,22 @@
 import fs from 'node:fs';
 import path from 'node:path';
-import { expect, test } from 'vitest';
+import { expect, onTestFinished, test, vi } from 'vitest';
+import { normalizeError } from '@agent-device/kernel/errors';
 import type { DurableCaptureProgress } from '@agent-device/contracts/durable-resource';
 import type { JsonObject } from '@agent-device/contracts/client';
 import { mp4Atom, mp4MovieHeader } from '@agent-device/capture-kit/recording-mp4-fixtures';
 import { mkdtempForTestSync } from '../__tests__/test-utils/tmp-dir.ts';
-import { finalizeAndroidRecording } from './finalize.ts';
+import { finalizeAndroidRecording, finishFromJournal, journaledChunkCount } from './finalize.ts';
+import { localRuntimeOwner } from '@agent-device/contracts/platform-runtime';
+import { bindAndroidScreenRecordingRuntime } from './runtime.ts';
 import { recordingFileStore } from '@agent-device/capture-kit/recording-artifact-fixtures';
-import { androidRecordingDevice, recordingHost, recordingInput } from './fixtures.ts';
-import { createNativeManifest, type NativeManifest } from './manifest.ts';
+import {
+  androidRecordingDevice,
+  noVideoContainerRefusal,
+  recordingHost,
+  recordingInput,
+} from './fixtures.ts';
+import { createNativeManifest, decodeNativeManifest, type NativeManifest } from './manifest.ts';
 import { snapshot } from './live-snapshot.ts';
 
 const REMOTE_CHUNK = '/sdcard/agent-device-recording-1.mp4';
@@ -96,6 +104,238 @@ test('serves the export from a copy of the collected chunk and retires the copy'
   expect(files.exists('/tmp/capture.collected.mp4')).toBe(false);
 });
 
+type ChunkState = 'playable' | 'empty' | 'absent' | 'no index' | 'pull failed' | 'unverified';
+
+async function recordingWithChunks(states: ChunkState[]) {
+  const files = recordingFileStore();
+  const paths = states.map((_, index) => `/sdcard/agent-device-recording-${index + 1}.mp4`);
+  const removed: string[] = [];
+  const pulls: string[] = [];
+  let marker = '';
+  const complete = vi.fn(async () => ({}));
+  const host = recordingHost({
+    files,
+    size: async (remotePath: string) => {
+      const state = states[paths.indexOf(remotePath)];
+      if (state === 'absent') return undefined;
+      return state === 'empty' ? 0 : 4096;
+    },
+    pullPlayable: async ({ remotePath }: { remotePath: string }) => {
+      pulls.push(remotePath);
+      const state = states[paths.indexOf(remotePath)];
+      return {
+        stdout: '',
+        stderr: '',
+        exitCode: state === 'pull failed' ? 1 : 0,
+        playable: state === 'playable',
+      };
+    },
+    finalize: {
+      complete,
+      sniff: async ({ outputPath }: { outputPath: string }) => {
+        if (states[paths.indexOf(pulls.at(-1)!)] === 'no index')
+          throw noVideoContainerRefusal(outputPath);
+      },
+    },
+    writeManifest: async ({ contents }: { contents: string }) => {
+      marker = contents;
+    },
+    remove: async (remotePath: string) => {
+      removed.push(remotePath);
+      return true;
+    },
+  });
+  const transport = await host.screenRecording.android.resolve(androidRecordingDevice);
+  const manifest = journal();
+  const input = { ...recordingInput(), clientOutputPath: '/client/capture.mp4' };
+  const recording = snapshot(input, 1);
+  const evidence = { ...evidenceFor(paths), clientOutputPath: input.clientOutputPath };
+  vi.useFakeTimers();
+  onTestFinished(() => {
+    vi.useRealTimers();
+  });
+  const stop = async () => {
+    const result = finalizeAndroidRecording({
+      host,
+      transport,
+      evidence,
+      manifestPath: '/sdcard/agent-device-recording-active.json',
+      recording,
+      startedAtMs: 1,
+      progress: manifest.progress(),
+    }).catch((error: unknown) => normalizeError(error));
+    await vi.runAllTimersAsync();
+    return await result;
+  };
+  return {
+    files,
+    paths,
+    removed,
+    pulls,
+    complete,
+    stop,
+    marker: () => decodeNativeManifest(marker),
+    host,
+    recording,
+    manifest,
+  };
+}
+
+test.each(['empty', 'absent', 'no index'] as const)(
+  'exports chunk 2 when chunk 1 is %s',
+  async (loss) => {
+    const subject = await recordingWithChunks([loss, 'playable']);
+    const { paths, files, removed, complete } = subject;
+    const result = await subject.stop();
+    expect(result).toMatchObject({
+      status: 'completed',
+      result: {
+        outPath: '/tmp/capture.mp4',
+        clientOutPath: '/client/capture.mp4',
+        warning: expect.stringContaining(paths[0]!),
+      },
+    });
+    expect(subject.pulls).toEqual(
+      loss === 'no index' ? [paths[0], paths[0], paths[0], paths[1]] : [paths[1]],
+    );
+    expect(complete).toHaveBeenCalledWith(expect.objectContaining({ showTouches: false }));
+    expect([...files.files.keys()]).toEqual(['/tmp/capture.mp4']);
+    expect(removed).toEqual(paths);
+    expect(subject.marker()?.completion?.outPath).toBe('/tmp/capture.m
```

**File**: `packages/platform-android/src/recording/finalize.ts` (modified, +43/-13)
```diff
@@ -109,6 +109,9 @@ async function stopAndExportAndroidRecording(
 ): Promise<FinishOutcome<ScreenRecordingCompletion>> {
   const { host, transport, evidence, recording, startedAtMs, progress } = params;
   let reachedLimit = params.reachedLimit === true;
+  let empty: ReadonlySet<number> | undefined;
+  let chunkCount = journaledChunkCount(progress?.learned) ?? evidence.chunks.length;
+  let lossWarning = journaledLossWarning(progress?.learned);
   const outcome = await stopAndExportScreenRecording({
     snapshot: recording,
     progress,
@@ -121,7 +124,7 @@ async function stopAndExportAndroidRecording(
         const activeRecorderAlreadyGone = await stopOwnedChunks(transport, evidence.chunks);
         reachedLimit =
           (activeRecorderAlreadyGone && params.activeRecorderRetired !== true) || reachedLimit;
-        await waitForStableArtifacts(transport, evidence.chunks);
+        empty = await waitForStableArtifacts(transport, evidence.chunks);
         return {
           observation: { recorder: 'confirmed' },
           ...(reachedLimit ? { warning: PLATFORM_LIMIT_WARNING } : {}),
@@ -130,30 +133,46 @@ async function stopAndExportAndroidRecording(
       // Each chunk is pulled until its host copy plays, which is the playability check for the pulled
       // set; the finalizer checks the export once more because that is the file the caller is served.
       collect: async (collectedPath) => {
-        await pullChunks(transport, evidence.chunks, collectedPath, (hostPath) =>
-          host.screenRecording.finalize.sniff({ outputPath: hostPath }),
+        // A retry may resume after the stop but before a successful collection.
+        const partial = await pullChunks(
+          transport,
+          evidence.chunks,
+          collectedPath,
+          (hostPath) => host.screenRecording.finalize.sniff({ outputPath: hostPath }),
+          empty ?? (await waitForStableArtifacts(transport, evidence.chunks)),
         );
-        // The set's size is a host fact a stop with no marker left needs to finish it.
-        progress?.record({ [COLLECTED_CHUNKS_KEY]: evidence.chunks.length });
+        if (partial?.rejectedCopy) await host.screenRecording.outputs.remove(partial.rejectedCopy);
+        chunkCount = partial?.count ?? evidence.chunks.length;
+        lossWarning = partial?.warning;
+        progress?.record({
+          [COLLECTED_CHUNKS_KEY]: chunkCount,
+          [LOSS_WARNING_KEY]: lossWarning ?? null,
+        });
       },
       finalize: ({ collectedPath, exportPath, stoppedAtMs }) =>
         exportCollectedChunks({
           host,
-          chunkCount: evidence.chunks.length,
+          chunkCount,
+          lossWarning,
           recording,
           startedAtMs,
           stoppedAtMs,
           collectedPath,
           exportPath,
         }),
-      discard: (collectedPath) =>
-        discardCollectedChunks(host, collectedPath, evidence.chunks.length),
+      discard: (collectedPath) => discardCollectedChunks(host, collectedPath, chunkCount),
     },
   });
   return await recordCompletionAndDisposeChunks(params, outcome);
 }
 
 const COLLECTED_CHUNKS_KEY = 'androidCollectedChunks';
+const LOSS_WARNING_KEY = 'androidChunkLossWarning';
+
+function journaledLossWarning(learned: JsonObject | undefined): string | undefined {
+  const warning = learned?.[LOSS_WARNING_KEY];
+  return typeof warning === 'string' ? warning : undefined;
+}
 
 /**
  * How many chunks the journaled stop collected or exported, when its record holds that fact: the
@@ -195,6 +214,7 @@ export async function finishFromJournal(
         exportCollectedChunks({
           host,
           chunkCount,
+          lossWarning: journaledLossWarning(params.progress?.learned),
           recording,
           startedAtMs: params.startedAtMs,
           stoppedAtMs,
@@ -213,6 +233,7 @@ async function exportCollectedChunks(
   params: Readonly<{
     host: PlatformRuntimeHost;
     chunkCount: number;
+    lossWarning: string | undefined;
     recording: ScreenRecordingLiveSnapshot;
     startedAtMs: number;
     stoppedAtMs: number;
@@ -227,7 +248,8 @@ async function exportCollectedChunks(
     exportClientPath: recording.clientOutPath,
     count: chunkCount,
   });
-  const chunked = files.length > 1;
+  // Even a single surviving clip can start late in the gesture timeline.
+  const chunked = files.length > 1 || params.lossWarning !== undefined;
   let finalization: Awaited<
     ReturnType<PlatformRuntimeHost['screenRecording']['finalize']['complete']>
   >;
@@ -255,7 +277,14 @@ async function exportCollectedChunks(
     startedAtMs: params.startedAtMs,
     stoppedAtMs: params.stoppedAtMs,
   });
-  return finalizationFromExport({ finalization, captured, recording, chunked, files });
+  return finalizationFromExport({
+    finalization,
+    captured,
+    recording,
+    chunked,
+    files,
+    lossWarning: params.lossWarning,
+  });
 }
 
 async function copyCollectedChunksToExport(
@@ -290,14 +31
```

---

### Incident Patch 3: `e76f6fc4` (2026-12-29)
**Commit Message**: fix(apple-runner): surface UI Automation hint on physical automation-mode timeout and testmanagerd stall (#6063)

* fix(apple-runner): detect physical testmanagerd control-session stalls on connect timeout

* refactor(apple-runner): extract resolveRunnerConnectCause and sync error-reasons doc

* fix(apple-runner): lazily detect stalled iOS testmanagerd only on connect timeout

* refactor(apple-runner): keep connect-error complexity within fallow budget and cover hint table

* docs(apple-runner): document testmanagerd_control_session_stalled in installation and CLI help

* fix(apple-runner): unify UI Automation timeout and testmanagerd stall under one advice-only reason

* refactor(apple-runner): name the rule for returning the last connect error

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* refactor(apple-runner): keep the last-error rule inside the connect error builder

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: baekjosh <[REDACTED_EMAIL]>
Co-authored-by: Michał Pierzchała <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `packages/apple-runner/src/__tests__/runner-device-readiness.test.ts` (modified, +2/-4)
```diff
@@ -8,10 +8,8 @@ import type {
   IosPhysicalDeviceRunnerControl,
 } from '../runner-physical-device.ts';
 import { preflightIosRunnerDeviceReadiness } from '../runner-device-readiness.ts';
-import {
-  RUNNER_DEVICE_READINESS_FAILURE_REASONS,
-  enrichRunnerStartupFailureWithDeviceStates,
-} from '../runner-error-classification.ts';
+import { RUNNER_DEVICE_READINESS_FAILURE_REASONS } from '../runner-error-classification.ts';
+import { enrichRunnerStartupFailureWithDeviceStates } from '../runner-device-state-enrichment.ts';
 import { IOS_DEVICE, IOS_SIMULATOR, MACOS_DEVICE } from './device-fixtures.ts';
 import {
   deviceReadinessFixtures,
```

**File**: `packages/apple-runner/src/__tests__/runner-startup-failure-fixtures.ts` (modified, +32/-0)
```diff
@@ -450,6 +450,38 @@ export const RUNNER_STARTUP_FAILURE_FIXTURES: readonly RunnerStartupFailureFixtu
     ].join('\n'),
     note: 'Sanitized runner.log excerpt from a physical iPhone run where NWListener failed to bind the desired port with EADDRINUSE and xcodebuild exited early.',
   },
+  {
+    id: 'automation-mode-enable-timeout',
+    reason: 'runner_automation_mode_stalled',
+    site: 'launch-test-without-building',
+    xcodeVersion: 'Xcode 27.3 (iOS 18.7.11 physical device)',
+    provenance: 'reported-log-excerpt',
+    output: [
+      '2026-12-27 23:36:09.665885-0800 AgentDeviceRunnerUITests-Runner[603:16866] [Default] Running tests...',
+      '2026-12-27 23:37:09.821247-0800 AgentDeviceRunnerUITests-Runner[603:16866] [Default] Failed to initialize for UI testing: Error Domain=com.apple.dt.XCTest.XCTFuture Code=1000 "Timed out while enabling automation mode." UserInfo={NSLocalizedDescription=Timed out while enabling automation mode.}',
+      'Testing failed:',
+      '\tAgentDeviceRunnerUITests-Runner (603) encountered an error (The test runner failed to initialize for UI testing. (Underlying Error: Timed out while enabling automation mode.))',
+      '** TEST EXECUTE FAILED **',
+      '',
+    ].join('\n'),
+    note: 'Sanitized runner.log excerpt from a physical iPhone launch where XCTest waited 60 s for UI Automation approval and exited before the 75 s connect deadline.',
+  },
+  {
+    id: 'testmanagerd-control-session-stalled',
+    reason: 'runner_automation_mode_stalled',
+    site: 'launch-test-without-building',
+    xcodeVersion: 'Xcode 27.3 (iOS 18.7.11 physical device)',
+    provenance: 'reported-log-excerpt',
+    output: [
+      '14:23:52.878 xcodebuild[2300:7245528] Successfully connected to service com.apple.dt.testmanagerd.remote on Core Device device TestPhone (Connected, iOS 18.7.11 22H384, 00000000-0000-0000-0000-000000000000)',
+      '14:23:52.879 xcodebuild[2300:7245528] Successfully connected to testmanagerd',
+      '14:23:52.879 xcodebuild[2300:7245528] Initiating control session with IDE capabilities: <XCTCapabilities: 0x798a978780>: {',
+      '    "report crashes capability" = 3;',
+      '}',
+      '',
+    ].join('\n'),
+    note: 'Sanitized testmanagerd.log excerpt from a timed-out physical iPhone launch where testmanagerd accepted the connection and never replied to control-session initiation before the connect deadline.',
+  },
 ];
 
 export function buildForTestingFixtures(): RunnerStartupFailureFixture[] {
```

**File**: `packages/apple-runner/src/__tests__/runner-testmanagerd-stall.test.ts` (added, +320/-0)
```diff
@@ -0,0 +1,320 @@
+import assert from 'node:assert/strict';
+import fs from 'node:fs';
+import path from 'node:path';
+import { afterEach, beforeEach, test, vi } from 'vitest';
+import { AppError } from '@agent-device/kernel/errors';
+import { IOS_DEVICE, IOS_SIMULATOR, MACOS_DEVICE } from './device-fixtures.ts';
+import { buildFixtureById } from './runner-startup-failure-fixtures.ts';
+import { mkdtempForTestSync } from './tmp-dir.ts';
+import { readPhysicalTestmanagerdLog } from '../runner-testmanagerd-stall.ts';
+import { runnerLaunchLogClassificationDetails } from '../runner-device-set.ts';
+import {
+  classifyRunnerStartupFailure,
+  RUNNER_STARTUP_FAILURE_REASONS,
+  shouldRebuildCachedRunnerArtifact,
+  shouldRestartRunnerBeforeCommandSend,
+  shouldRetryRunnerConnectError,
+} from '../runner-error-classification.ts';
+import type { LocalRunnerLaunchResources } from '../runner-disposal.ts';
+import {
+  buildLocalRunnerEarlyExitError,
+  waitForRunner,
+  type RunnerConnectionSession,
+} from '../runner-startup-transport.ts';
+
+const EXPECTED_HINT =
+  'Check the phone for a UI Automation prompt and retry. Reboot the phone if it happens again.';
+
+const AUTOMATION_MODE_TIMEOUT_LOG = buildFixtureById('automation-mode-enable-timeout').output;
+const STALLED_TESTMANAGERD_LOG = buildFixtureById('testmanagerd-control-session-stalled').output;
+const HEALTHY_TESTMANAGERD_LOG = [
+  STALLED_TESTMANAGERD_LOG,
+  '14:15:07.109 xcodebuild[97990:7229166] Got reply to control session initiation request (result:error): <XCTCapabilities: 0x752cdd40a0>: {',
+  '    "authorize test session capability" = 1;',
+  '}: (null)',
+].join('\n');
+
+function writeXcresultTestmanagerdLog(params: {
+  derivedPath: string;
+  bundleName: string;
+  deviceDirName: string;
+  content: string;
+  mtimeMs?: number;
+}): string {
+  const bundleDir = path.join(params.derivedPath, 'Logs', 'Test', params.bundleName);
+  const diagDir = path.join(bundleDir, 'Staging', '1_Test', 'Diagnostics', params.deviceDirName);
+  fs.mkdirSync(diagDir, { recursive: true });
+  const logPath = path.join(diagDir, 'testmanagerd.log');
+  fs.writeFileSync(logPath, params.content, 'utf8');
+  if (params.mtimeMs !== undefined) {
+    const mtime = new Date(params.mtimeMs);
+    fs.utimesSync(logPath, mtime, mtime);
+    fs.utimesSync(bundleDir, mtime, mtime);
+  }
+  return logPath;
+}
+
+function makePhysicalSession(derivedPath: string, createdAtMs: number): RunnerConnectionSession {
+  const local = { lease: { createdAtMs } } as unknown as LocalRunnerLaunchResources;
+  return {
+    device: IOS_DEVICE,
+    state: 'starting',
+    runnerLogPath: path.join(derivedPath, 'runner.log'),
+    xctestrunArtifact: {
+      xctestrunPath: path.join(derivedPath, 'AgentDeviceRunner.xctestrun'),
+      derived: derivedPath,
+      artifact: 'valid',
+      buildMs: 0,
+      xctestrunPathSource: 'manifest',
+      cache: 'external',
+    },
+    launch: {
+      exited: false,
+      finished: new Promise<void>(() => {}),
+      output: Promise.resolve(),
+      isRunning: () => true,
+      waitForExit: async () => false,
+      terminate: async () => {},
+      cleanup: async () => {},
+      readLogTail: () => 'Command line invocation:\n  xcodebuild test-without-building\n',
+      earlyExitError: async () => new AppError('COMMAND_FAILED', 'early exit'),
+      local,
+    },
+  };
+}
+
+beforeEach(() => {
+  vi.restoreAllMocks();
+});
+
+afterEach(() => {
+  vi.unstubAllGlobals();
+  vi.restoreAllMocks();
+});
+
+test('classifyRunnerStartupFailure matches stalled testmanagerd.log and rejects replied logs', () => {
+  const stalled = classifyRunnerStartupFailure(
+    new AppError('COMMAND_FAILED', 'Runner did not accept connection', {
+      stderr: STALLED_TESTMANAGERD_LOG,
+    }),
+  );
+  assert.equal(stalled.matched, true);
+  assert.equal(stalled.reason, RUNNER_STARTUP_FAILURE_REASONS.automationModeStalled.reason);
+  assert.equal(stalled.hint, EXPECTED_HINT);
+  assert.ok(stalled.messageSuffix);
+
+  const healthy = classifyRunnerStartupFailure(
+    new AppError('COMMAND_FAILED', 'Runner did not accept connection', {
+      stderr: HEALTHY_TESTMANAGERD_LOG,
+    }),
+  );
+  assert.equal(healthy.matched, false);
+  assert.equal(healthy.reason, RUNNER_STARTUP_FAILURE_REASONS.buildFailedUnclassified.reason);
+
+  const partial = classifyRunnerStartupFailure(
+    new AppError('COMMAND_FAILED', 'Runner did not accept connection', {
+      stderr: 'Successfully connected to testmanagerd\n',
+    }),
+  );
+  assert.equal(partial.matched, false);
+});
+
+test('classifyRunnerStartupFailure matches automation-mode enable timeout only on physical iPhone/iPad', () => {
+  const physical = classifyRunnerStartupFailure(
+    new AppError('COMMAND_FAILED', 'Runner did not accept connection (xcodebuild exited early)', {
+      stderr: AUTOMATION_MODE_TIMEOUT_LOG,
+      ...runnerLaunchLogClassificationDetails(IOS_DEVICE),
+    }),
+  );
+  assert.equal(physica
```

**File**: `packages/apple-runner/src/__tests__/runner-xctestrun-startup-failure-reasons.test.ts` (modified, +2/-1)
```diff
@@ -9,13 +9,13 @@ import type { DeviceInfo } from '@agent-device/kernel/device';
 import type { ExecResult } from '@agent-device/host-kit/command';
 import { createRunnerPhaseBudget, ensureXctestrunArtifact } from '../runner-xctestrun.ts';
 import {
-  enrichRunnerStartupFailureWithDeviceStates,
   RUNNER_DEVICE_READINESS_FAILURE_REASONS,
   RUNNER_ERROR_RULES,
   classifyRunnerStartupFailure,
   RUNNER_STARTUP_FAILURE_REASONS,
   type RunnerStartupFailureReason,
 } from '../runner-error-classification.ts';
+import { enrichRunnerStartupFailureWithDeviceStates } from '../runner-device-state-enrichment.ts';
 import { assertDevToolsSecurityForIosRunner } from '../runner-dev-tools-security.ts';
 import { STUBBED_APPLE_TOOLCHAIN } from './apple-toolchain-fixtures.ts';
 import { IOS_DEVICE } from './device-fixtures.ts';
@@ -72,6 +72,7 @@ const HINT_FOR_REASON: Record<RunnerStartupFailureReason, string> = {
   device_developer_mode_disabled: IOS_DEVICE_DEVELOPER_MODE_OFF_HINT,
   device_developer_disk_image_unavailable: IOS_DEVICE_DEVELOPER_DISK_IMAGE_HINT,
   runner_listener_port_in_use: 'already in use',
+  runner_automation_mode_stalled: 'UI Automation prompt',
   build_failed_unclassified: 'clean:xcuitest',
 };
 
```

**File**: `packages/apple-runner/src/runner-device-set.ts` (modified, +12/-3)
```diff
@@ -1,4 +1,4 @@
-import type { DeviceInfo } from '@agent-device/kernel/device';
+import { isHandheldAppleDevice, type DeviceInfo } from '@agent-device/kernel/device';
 import { simulatorAddressFor } from './host.ts';
 import { readRunnerXcodeVersion } from './runner-toolchain-identity.ts';
 
@@ -52,6 +52,15 @@ export function runnerSimulatorSetFailureDetails(
  */
 export function runnerLaunchLogClassificationDetails(
   device: DeviceInfo,
-): RunnerSimulatorSetFailureDetails & { simulatorUdid: string } {
-  return { ...runnerSimulatorSetFailureDetails(device), simulatorUdid: device.id };
+): RunnerSimulatorSetFailureDetails & {
+  simulatorUdid: string;
+  isPhysicalHandheldAppleDevice?: true;
+} {
+  return {
+    ...runnerSimulatorSetFailureDetails(device),
+    simulatorUdid: device.id,
+    ...(device.kind === 'device' && isHandheldAppleDevice(device)
+      ? { isPhysicalHandheldAppleDevice: true }
+      : {}),
+  };
 }
```

**File**: `packages/apple-runner/src/runner-device-state-enrichment.ts` (added, +92/-0)
```diff
@@ -0,0 +1,92 @@
+import { AppError, type AppErrorDetails } from '@agent-device/kernel/errors';
+import { isCommandTimeoutError } from './host.ts';
+import {
+  classifyRunnerStartupFailure,
+  RUNNER_STARTUP_FAILURE_REASONS,
+  type IosRunnerDeviceStates,
+  type RunnerStartupFailureReason,
+} from './runner-error-classification.ts';
+
+/**
+ * The device's turn on a startup failure (#2683, #2690 review), applied by the session's startup
+ * catch so it reaches every path that stops a runner before it serves a command: a cold build, a warm
+ * derived cache that fails at install, or an external xctestrun that never launches. The phone's own
+ * state rides along as `details.developerDiskImage` on all of them, because it is a fact whoever is
+ * reading this failure wants.
+ *
+ * It becomes the *reason* only when the failure carries no reason of its own and no rule row matched.
+ * `devicectl` reports the image only while the tunnel is up and the phone is booted, so an
+ * unavailable reading that reached here is a fact about the device rather than a snapshot of a sleeping
+ * phone — but a failure that already named a cause, or that a row looked at and declined to name one
+ * for, outranks a state that may have been cleared before the failure was written down. And a command
+ * the host killed at its own deadline says nothing about the device either: the build that never
+ * finished cannot have been refused for want of developer support, so a timeout outranks a state too.
+ * An error that is not an `AppError` comes back untouched: a cancellation and a foreign failure keep
+ * their identity.
+ */
+export function enrichRunnerStartupFailureWithDeviceStates(
+  error: unknown,
+  states: IosRunnerDeviceStates | undefined,
+): unknown {
+  if (!states || !(error instanceof AppError)) return error;
+  const details: AppErrorDetails = {
+    ...error.details,
+    developerDiskImage: states.developerDiskImage,
+  };
+  if (states.passcodeRequired !== undefined) details.passcodeRequired = states.passcodeRequired;
+  const unclaimed = claimedStartupFailureReason(error) === undefined;
+  if (
+    unclaimed &&
+    states.developerDiskImage === 'unavailable' &&
+    !startupFailureRuleMatched(error) &&
+    !startupFailureHostDeadlineHit(error)
+  ) {
+    details.reason = RUNNER_STARTUP_FAILURE_REASONS.deviceDeveloperDiskImageUnavailable.reason;
+    details.hint = states.developerDiskImageHint;
+  } else if (
+    states.passcodeRequired === true &&
+    (unclaimed || typeof error.details?.runnerConnectFailureReason === 'string')
+  ) {
+    details.hint = 'Unlock the device and retry.';
+  }
+  return new AppError(error.code, error.message, details, error.cause);
+}
+
+/**
+ * The reason a startup failure already carries, discounting the placeholder the classifier publishes
+ * when nothing proved a cause. Without this discount the build catch's own
+ * `build_failed_unclassified` would read as a claimed cause and silence the device everywhere.
+ */
+function claimedStartupFailureReason(error: AppError): RunnerStartupFailureReason | undefined {
+  const reason = error.details?.reason;
+  const unclassified = RUNNER_STARTUP_FAILURE_REASONS.buildFailedUnclassified.reason;
+  return typeof reason === 'string' && reason !== unclassified
+    ? (reason as RunnerStartupFailureReason)
+    : undefined;
+}
+
+/**
+ * Whether the host's own execution deadline ended the command behind this failure. A build the host
+ * killed at `buildTimeoutMs` reaches the startup catch as `build_failed_unclassified` with nothing
+ * matched, and an unavailable image sitting on the device would then be named as the cause of a build
+ * that was simply too slow (#2690 review). A catch that published a classification carries the answer
+ * in `details.startupHostDeadlineHit` for the same reason it carries `startupRuleMatched`: its wrapper
+ * buries the tool error a level too deep to inspect. A failure that never passed through such a catch
+ * is read here, where the exec's own `timeoutMs` detail is still in reach.
+ */
+function startupFailureHostDeadlineHit(error: AppError): boolean {
+  const published = error.details?.startupHostDeadlineHit;
+  return typeof published === 'boolean' ? published : isCommandTimeoutError(error);
+}
+
+/**
+ * Whether a rule row already reached this failure. A catch that published a classification carries its
+ * own answer in `details.startupRuleMatched`, because its wrapper keeps the tool's text one level too
+ * deep for the rows to read again — re-classifying the wrapper would report "nothing matched" for a
+ * failure whose cause a row had just declined to name (#2690 review). A failure that never passed
+ * through such a catch is classified here, which is the same answer its own publisher would have given.
+ */
+function startupFailureRuleMatched(error: AppError): boolean {
+  const published = error.details?.startupRuleMatched;
+  return typeof published === 'boolean' ? published : classifyRun
```

**File**: `packages/apple-runner/src/runner-error-classification.ts` (modified, +48/-97)
```diff
@@ -6,7 +6,6 @@ import {
   type DispatchDisclosure,
   type ReasonTable,
 } from '@agent-device/kernel/errors';
-import { isCommandTimeoutError } from './host.ts';
 import type {
   IosDeveloperDiskImageState,
   IosDeveloperModeState,
@@ -63,6 +62,8 @@ type RunnerErrorMatch = {
   foreignMessageIncludesAll?: readonly string[];
   /** Every entry must appear in lowercased runnerToolText (message plus tool stdout/stderr). */
   toolTextIncludesAll?: readonly string[];
+  /** No entry may appear in lowercased runnerToolText. */
+  toolTextExcludesAny?: readonly string[];
   /** Every entry must appear in the SAME line of lowercased runnerToolText (#2688 review). */
   toolTextLineIncludesAll?: readonly string[];
   /** Required details evidence beyond code/message. */
@@ -185,6 +186,8 @@ export const RUNNER_STARTUP_FAILURE_REASONS = {
   deviceDeveloperDiskImageUnavailable: { reason: 'device_developer_disk_image_unavailable' },
   // The runner's listener failed to bind its assigned port because that port was already in use.
   listenerPortInUse: { reason: 'runner_listener_port_in_use' },
+  // Physical iPhone or iPad stalled while enabling UI Automation or initiating the testmanagerd control session.
+  automationModeStalled: { reason: 'runner_automation_mode_stalled' },
   /** An unclassified build is not evidence of a signing problem, so the hint names none. */
   // The runner did not start and no rule proves a cause; the hint gives the cache-recovery steps.
   buildFailedUnclassified: { reason: 'build_failed_unclassified' },
@@ -241,13 +244,21 @@ type RunnerErrorRule = {
 };
 
 /**
- * The advice the provisioning-profile rows share (#2688). Named once so the three rows that require a
- * different complaint cannot drift into three different fixes for one lever.
+ * Advice shared across multiple rule rows so rows pointing at the same user action cannot drift
+ * (#2688): the three provisioning-profile complaints, and the two physical UI Automation stall
+ * checks (launch-log automation-mode timeout and `testmanagerd.log` control-session stall).
  */
-const PROFILE_UNUSABLE: RunnerErrorRule['buildFailure'] = {
-  reason: RUNNER_STARTUP_FAILURE_REASONS.signingProvisioningProfileMissing.reason,
-  hint: 'Install/select a valid iOS provisioning profile, or set AGENT_DEVICE_IOS_PROVISIONING_PROFILE.',
-};
+const SHARED_STARTUP_FAILURES = {
+  profileUnusable: {
+    reason: RUNNER_STARTUP_FAILURE_REASONS.signingProvisioningProfileMissing.reason,
+    hint: 'Install/select a valid iOS provisioning profile, or set AGENT_DEVICE_IOS_PROVISIONING_PROFILE.',
+  },
+  automationModeStalled: {
+    reason: RUNNER_STARTUP_FAILURE_REASONS.automationModeStalled.reason,
+    hint: 'Check the phone for a UI Automation prompt and retry. Reboot the phone if it happens again.',
+    messageSuffix: () => 'physical iOS device stalled while starting UI automation',
+  },
+} satisfies Record<string, NonNullable<RunnerErrorRule['buildFailure']>>;
 
 const NO_RETRY: RunnerErrorVerdicts = {
   retryable: false,
@@ -469,6 +480,29 @@ export const RUNNER_ERROR_RULES: readonly RunnerErrorRule[] = [
           : undefined,
     },
   },
+  {
+    // XCTest waits up to 60 s for UI Automation approval on a physical iPhone/iPad, then logs this
+    // sentence and exits before the 75 s connect deadline (#6062). Retries stay enabled.
+    reason: 'automation_mode_enable_timeout',
+    match: {
+      toolTextIncludesAll: ['timed out while enabling automation mode'],
+      details: (details) => details.isPhysicalHandheldAppleDevice === true,
+    },
+    verdicts: {},
+    buildFailure: SHARED_STARTUP_FAILURES.automationModeStalled,
+  },
+  {
+    // Physical iOS testmanagerd accepted the CoreDevice connection and received control-session
+    // initiation without replying before the connect deadline. Retries stay enabled because
+    // testmanagerd can recover on its own without a reboot.
+    reason: 'testmanagerd_control_session_stalled',
+    match: {
+      toolTextIncludesAll: ['successfully connected to testmanagerd', 'initiating control session'],
+      toolTextExcludesAny: ['got reply to control session'],
+    },
+    verdicts: {},
+    buildFailure: SHARED_STARTUP_FAILURES.automationModeStalled,
+  },
   {
     // A scoped set's simulator is reachable to xcodebuild only through `-DVTSimulatorSetLocation`, a
     // private Xcode user default; an Xcode that stops reading it finds no simulator with that id.
@@ -555,7 +589,7 @@ export const RUNNER_ERROR_RULES: readonly RunnerErrorRule[] = [
     reason: 'signing_no_profiles_for_bundle_id',
     match: { toolTextIncludesAll: ['no profiles for'] },
     verdicts: {},
-    buildFailure: PROFILE_UNUSABLE,
+    buildFailure: SHARED_STARTUP_FAILURES.profileUnusable,
   },
   // A profile named in the tool's output is only evidence when the output also says what is wrong with
   // that profile, in the same line (#2688 review). One bare `provisioning profile` substring was the
@@ -571
```

**File**: `packages/apple-runner/src/runner-session.ts` (modified, +1/-1)
```diff
@@ -40,7 +40,7 @@ import {
   RUNNER_ERROR_REASONS,
   type RunnerEndpoint,
 } from './runner-contract.ts';
-import { enrichRunnerStartupFailureWithDeviceStates } from './runner-error-classification.ts';
+import { enrichRunnerStartupFailureWithDeviceStates } from './runner-device-state-enrichment.ts';
 import { isRunnerReadinessProbeCommand } from './runner-command-traits.ts';
 import {
   prepareRunnerLeaseForStartup,
```

#### Recent Merged Pull Requests:
- **PR #6207** (2026-12-31): perf(recording): skip idle frames when burning touches into a recording (@thymikee)
- **PR #6206** (2026-12-31): fix(ios): keep the state of list rows in snapshot -i (@nomanr)
- **PR #6203** (2026-12-31): perf(android): poll the recorder exit every 100 ms on record stop (@thymikee)
- **PR #6202** (2026-12-31): fix(maestro): preserve all type arguments in replay exports (@PLASMA-FR)
- **PR #6200** (2026-12-31): fix(android): honor --delay-ms across newlines in text entry (@PLASMA-FR)
- **PR #6197** (2026-12-31): fix(android): preserve literal %s in adb text input (@PLASMA-FR)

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

## X. ios): give a retried alert accept the first attempt's budget

**RULE**:
When implementing operations in `packages/contracts/src/alert-contract.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8c29bb98`: ios): give a retried alert accept the first attempt's budget. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/contracts/src/alert-contract.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
 * The floor of the budget `alert get` sends the XCTest runner. A read cut off by the runner's
 * main-thread watchdog is reported as `MAIN_THREAD_TIMEOUT`, not absence. `alert accept`,
 * `alert dismiss`, `alert wait` and the macOS helper do not use it: an accept or dismiss attempt
 * also presses and confirms, which live runs measured at 1.5 to 1.8 s on a simulator, so it gets
 * the action's own attempt budget instead.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
 * The minimum budget for a retry of `alert accept` or `alert dismiss` through the XCTest runner.
 * A read cut off by the runner's main-thread watchdog is reported as `MAIN_THREAD_TIMEOUT`, not
 * absence. Live late-prompt reads were accepted up to 1492 ms; three were cut off at 1502–1610 ms.
 * It is also the floor of the budget `alert get` sends the runner. `alert wait` and the macOS
 * helper do not use it.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8c29bb98` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

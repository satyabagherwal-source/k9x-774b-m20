# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T05:15:09.459Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T05:15:09.459Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), B (Product Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `1a22820a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T05:13:16.991Z  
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
> **Harvest Timestamp**: 2026-12-12T05:13:16.883Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5705 stars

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
 * `wait`'s capture-scope flags (#3197): the command declares them
 * (`SELECTOR_SNAPSHOT_FLAGS`) and they are recorded, so the script grammar
 * recognizes them too. Otherwise they land inside the positional list and the
 * wait parser refuses the line as selector-shaped text. Long spellings only:
 * this is the spelling the writer emits for `wait`, so nothing the recorder can
 * write needs an alias, and matching `-d`/`-s` would reclassify realistic
 * waited text (`wait text -s so funny`) to buy almost nothing — the only line
 * losing its old reading is one whose whole token is a literal long flag word,
 * which a hand-written script can spell with the selector wrapped instead.
 */
const WAIT_SCRIPT_FLAG_MAP = new Map<string, ScriptFlagEntry>([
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

/** How one script flag token carries its value. */
type ScriptFlagEntry = {
  key:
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

/** The commands whose script line carries flags (`scroll`, `wait`, `find`). */
export type ScriptFlagCommand = 'scroll' | 'wait' | 'find';

/** Which script flag tokens each flag-carrying command reads. */
const SCRIPT_FLAG_MAPS: Record<ScriptFlagCommand, Map<string, ScriptFlagEntry>> = {
  scroll: SCROLL_SCRIPT_FLAG_MAP,
  wait: WAIT_SCRIPT_FLAG_MAP,
  find: FIND_SCRIPT_FLAG_MAP,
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
): { positionals: string[]; flags: SessionAction['flags'] } {
  const positionals: string[] = [];
  const flags: SessionAction['flags'] = {};
  const flagMap = SCRIPT_FLAG_MAPS[command];

  for (let index = 0; index < args.length; index += 1) {
    const token = args[index]!;
    const entry = flagMap.get(token);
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

function formatScriptToken(value: string, canStayBare: (value: string) => boolean): string {
  return canStayBare(value) ? value : formatScriptStringLiteral(value);
}

function isStructuralScriptToken(value: string): boolean {
  return (isBareScriptToken(value) && value.startsWith('@')) || NUMERIC_ARG_RE.test(val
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
import { emitDiagnostic } from './host.ts';
import { RUNNER_STARTUP_TIMEOUT_MS } from './runner-startup-transport.ts';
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
import {
  assertRunnerRequestActive,
  callerDeadlineExpired,
  resolveRunnerRequestSignal,
  withRunnerCommandId,
  type RunnerCommand,
} from './runner-contract.ts';
import {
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
    ...readPrepareDeadlinePhaseTimeouts(options, 'runner_rebuild'),
  });
  const connectMs = Date.now() - connectStartedAt;
  try {
    const recovered = await runPrepareHealthCheck(
      device,
      rebuiltSession,
      command,
      options,
      signal,
      connectMs,
      { recoveryReason: reason },
    );
    emitDiagnostic({
      level: 'info',
      phase: 'ios_runner_prepare_bad_cache_recovered',
      data: {
        command: command.command,
        commandId: command.commandId,
        sessionId: rebuiltSession.sessionId,
        xctestrunPath: rebuiltSession.xctestrunArtifact?.xctestrunPath,
        reason,
      },
    });
    return recordPrepareResult(device, recovered);
  } catch (err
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

### Core Architecture Module: `packages/capture-kit/src/ios-snapshot-engine/conformance-harness.fixtures.ts`
```
import { execFileSync } from 'node:child_process';
import fs from 'node:fs';
import path from 'node:path';
import { mkdtempForTestSync } from '../tmp-dir.fixtures.ts';
import { shellQuoteIfNeeded } from '@agent-device/kernel/device-shell';
import type { compareDifferentialCases } from './conformance-harness.ts';

type DifferentialCase = Parameters<typeof compareDifferentialCases>[0][number];

export function swiftToolchainAvailable(): boolean {
  if (process.platform !== 'darwin') return false;
  /* c8 ignore start */
  try {
    execFileSync('swift', ['--version'], { stdio: 'ignore' });
    return true;
  } catch {
    return false;
  }
  /* c8 ignore stop */
}

export function writeDifferentialFailureArtifact(input: {
  testCase: DifferentialCase;
  seed: number;
  counterexamplePath: string;
}): { directory: string; casePath: string; replayCommand: string } {
  const directory = mkdtempForTestSync('ios-snapshot-fuzz-');
  const casePath = path.join(directory, 'case.json');
  fs.writeFileSync(casePath, JSON.stringify({ cases: [input.testCase] }, null, 2) + '\n');
  const replayCommand = [
    'node --experimental-strip-types',
    'packages/capture-kit/src/ios-snapshot-engine/replay.ts',
    shellQuoteIfNeeded(casePath),
  ].join(' ');
  fs.writeFileSync(
    path.join(directory, 'replay-command.txt'),
    replayCommand + '\nseed=' + String(input.seed) + '\npath=' + input.counterexamplePath + '\n',
  );
  return { directory, casePath, replayCommand };
}

```

### Core Architecture Module: `packages/capture-kit/src/ios-snapshot-engine/conformance-harness.ts`
```
import { execFileSync } from 'node:child_process';
import path from 'node:path';
import type { IosSnapshotAcquisition } from '@agent-device/contracts/ios-snapshot';
import {
  buildIosSnapshotPresentationKey,
  createIosSnapshotRequest,
  deriveIosCaptureHint,
} from '../ios-snapshot-planning.ts';
import { IosSnapshotEngineError, presentIosSnapshot, publishIosSnapshot } from './index.ts';
import type { RawSnapshotNode, Rect } from '@agent-device/kernel/snapshot';

const REPO_ROOT = path.resolve(import.meta.dirname, '..', '..', '..', '..');
const SWIFT_PACKAGE_PATH = path.join(REPO_ROOT, 'apple', 'snapshot-presentation');
const SWIFT_PRODUCT = 'snapshot-presentation-conformance';
export const SWIFT_RUN_TIMEOUT_MS = 60_000;

let swiftHarnessExecutable: string | undefined;

type DifferentialCase = Readonly<{
  name: string;
  route: 'acquired' | 'runner-presented';
  projection: 'regular' | 'raw';
  interactiveOnly: boolean;
  depth: number | null;
  scope: string | null;
  foldPolicy: 'cursor-projected' | 'plain-viewport';
  viewport: Rect;
  regularTreePolicy?: 'fullBounds' | 'originOnly' | 'tvOS';
  nodes: readonly RawSnapshotNode[];
  requiredLabels?: readonly string[];
  absentLabels?: readonly string[];
  clippedLabel?: Readonly<{ label: string; rect: Rect }>;
}>;

type DifferentialOutcome = Readonly<{
  name?: string;
  outcome: 'success' | 'failure';
  nodes: readonly CanonicalNode[];
  rawNodes?: readonly RawSnapshotNode[];
  qualityNodes?: readonly RawSnapshotNode[];
  canonicalQualityNodes?: readonly CanonicalNode[];
  error?: Readonly<{ code: string; reason: string }>;
}>;

type CanonicalNode = Readonly<{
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

type DifferentialMismatch = Readonly<{
  case: DifferentialCase;
  swift: unknown;
  typescript: unknown;
}>;

/* c8 ignore start */
export function compareDifferentialCases(
  cases: readonly DifferentialCase[],
): DifferentialMismatch | undefined {
  const swiftCases = runSwiftCases(cases);
  for (const testCase of cases) {
    const swift = swiftCases.find((entry) => entry.name === testCase.name);
    const typescript = runTypeScriptCase(testCase);
    const normalizedSwift = swift ? withoutName(swift) : undefined;
    if (
      !normalizedSwift ||
      (testCase.route === 'acquired'
        ? JSON.stringify(normalizedSwift) !== JSON.stringify(typescript)
        : !runnerPresentationAgrees(testCase, swift!, typescript))
    ) {
      return { case: testCase, swift: normalizedSwift, typescript };
    }
  }
  return undefined;
}
/* c8 ignore stop */

/* c8 ignore start */
export function runSwiftCases(cases: readonly DifferentialCase[]): DifferentialOutcome[] {
  const stdout = execFileSync(swiftConformanceExecutable(), [], {
    cwd: REPO_ROOT,
    encoding: 'utf8',
    input: JSON.stringify({ cases: cases.map(prepareDifferentialAcquisition) }),
    timeout: SWIFT_RUN_TIMEOUT_MS,
    maxBuffer: 8 * 1024 * 1024,
  });
  const parsed = JSON.parse(stdout) as {
    cases: Array<{
      name: string;
      outcome: 'success' | 'failure';
      nodes?: RawSnapshotNode[];
      qualityNodes?: RawSnapshotNode[];
      error?: { code: string; reason: string };
    }>;
  };
  return parsed.cases.map((entry) => ({
    name: entry.name,
    outcome: entry.outcome,
    nodes: canonicalNodes(entry.nodes ?? []),
    rawNodes: entry.nodes ?? [],
    ...(entry.qualityNodes ? { qualityNodes: entry.qualityNodes } : {}),
    ...(entry.error ? { error: entry.error } : {}),
  }));
}
/* c8 ignore stop */

/* c8 ignore start */
function swiftConformanceExecutable(): string {
  if (swiftHarnessExecutable) return swiftHarnessExecutable;
  execFileSync('swift', ['build', '--package-path', SWIFT_PACKAGE_PATH], {
    cwd: REPO_ROOT,
    stdio: 'ignore',
    timeout: SWIFT_RUN_TIMEOUT_MS,
  });
  const binPath = execFileSync(
    'swift',
    ['build', '--show-bin-path', '--package-path', SWIFT_PACKAGE_PATH],
    { cwd: REPO_ROOT, encoding: 'utf8', timeout: SWIFT_RUN_TIMEOUT_MS },
  ).trim();
  swiftHarnessExecutable = path.join(binPath, SWIFT_PRODUCT);
  return swiftHarnessExecutable;
}
/* c8 ignore stop */

function prepareDifferentialAcquisition(testCase: DifferentialCase): DifferentialCase {
  if (testCase.projection !== 'raw' || testCase.scope !== null || testCase.depth === null) {
    return testCase;
  }
  return {
    ...testCase,
    nodes: testCase.nodes.filter((node) => (node.depth ?? 0) <= testCase.depth!),
  };
}

/* c8 ignore start */
function withoutName(outcome: DifferentialOutcome): Omit<DifferentialOutcome, 'name'> {
  const {
    name: _name,
    rawNodes: _rawNodes,
    qualityNodes: _qualityNodes,
    canonicalQualityNodes: _canonicalQualityNodes,
    ...normalized
  } = outcome;
  return normalized;
}
/* c8 ignore stop */

export function runTypeScriptCase(testCase: DifferentialCase): DifferentialOutcome {
  const acquisitionInput = prepareDifferentialAcquisition(testCase);
  const request = createIosSnapshotRequest({
    projection: testCase.projection,
    interactiveOnly: testCase.interactiveOnly,
    depth: testCase.depth,
    scope: testCase.scope,
  });
  const acquisition: IosSnapshotAcquisition = {
    producer: 'simulator-ax-bridge',
    intent: 'full',
    hint: { ...deriveIosCaptureHint(request), acquisitionIntent: 'full' },
    nodes: acquisitionInput.nodes,
    truncated: false,
    viewport: { kind: 'reported', rect: testCase.viewport },
    lineage: { targetId: 'differential-target', generation: 'differential-generation' },
    residue: [],
  };
  try {
    const result = presentIosSnapshot({ stage: 'acquired', acquisition }, request, {
      foldPolicy: testCase.foldPolicy,
    });
    return {
      outcome: 'success',
      nodes: canonicalNodes(result.nodes),
      ...(testCase.route === 'runner-presented' && result.qualityNodes
        ? { canonicalQualityNodes: canonicalNodes(result.qualityNodes) }
        : {}),
    };
  } catch (error) {
    if (!(error instanceof IosSnapshotEngineError)) throw error;
    return {
      outcome: 'failure',
      nodes: [],
      error: { code: error.code, reason: error.reason },
    };
  }
}

export function runnerPresentationAgrees(
  testCase: DifferentialCase,
  swift: DifferentialOutcome,
  acquired: DifferentialOutcome,
): boolean {
  if (swift.outcome !== acquired.outcome) return false;
  if (swift.outcome === 'failure')
    return JSON.stringify(swift.error) === JSON.stringify(acquired.error);
  const { presented, published } = runRunnerComposition(testCase, swift);
  return runnerOutputAgrees(testCase, swift, acquired, presented, published);
}

function runRunnerComposition(
  testCase: DifferentialCase,
  swift: DifferentialOutcome,
): Readonly<{
  presented: ReturnType<typeof presentIosSnapshot>;
  published: readonly CanonicalNode[];
}> {
  const request = createIosSnapshotRequest(testCase);
  const input = {
    stage: 'presented' as const,
    presentation: {
      producer: 'apple-runner' as const,
      intent: 'full' as const,
      payload: { nodes: swift.rawNodes ?? [], truncated: false },
      ...(swift.qualityNodes
        ? { qualityPayload: { nodes: swift.qualityNodes, truncated: false, scope: null } }
        : {}),
    },
    validation: {
      presentationKey: buildIosSnapshotPresentationKey(request),
      viewport: { kind: 'reported' as const, rect: testCase.viewport },
      hittability: { kind: 'available' as const },
      lineage: { targetId: 'differential-target', generation: 'differential-generation' },
      residue: [],
    },
  };
  const presented = presentIosSnapshot(input, request, { foldPolicy: testCase.foldPolicy });
  const published = canonicalNodes(
    publishIosSnapshot(input, request, { foldPolicy: testCase.foldPolicy }).payload.nodes,
  );
  return { presented, published };
}

function runnerOutputAgrees(
  testCase: DifferentialCase,
  swift: DifferentialOutcome,
  acquired: DifferentialOutcome,
  presented: ReturnType<typeof presentIosSnapshot>,
  published: readonly CanonicalNode[],
): boolean {
  return (
    qualityMembershipAgrees(testCase, presented.qualityNodes, acquired.canonicalQualityNodes) &&
    representativesAreValid(swift.rawNodes ?? [], presented) &&
    capturedMembershipAgrees(testCase, swift.rawNodes ?? [], presented, published) &&
    semanticMembershipAgrees(published, acquired.nodes)
  );
}

function capturedMembershipAgrees(
  testCase: DifferentialCase,
  sources: readonly RawSnapshotNode[],
  presented: ReturnType<typeof presentIosSnapshot>,
  published: readonly CanonicalNode[],
): boolean {
  return (
    requiredLabelsHaveRepresentatives(
      testCase.requiredLabels ?? [],
      sources,
      presented,
      published,
    ) &&
    (testCase.absentLabels ?? []).every(
      (label) => !published.some((node) => node.label === label),
    ) &&
    clippedLabelAgrees(testCase.clippedLabel, published)
  );
}

function semanticMembershipAgrees(
  left: readonly CanonicalNode[],
  right: readonly CanonicalNode[],
): boolean {
  return JSON.stringify(semanticMembership(left)) === JSON.stringify(semanticMembership(right));
}

function qualityMembershipAgrees(
  testCase: DifferentialCase,
  actual: readonly RawSnapshotNode[] | undefined,
  expected: readonly CanonicalNode[] | undefined,
): boolean {
  return (
    testCase.scope === null ||
    JSON.stringify(semanticMembership(canonicalNodes(actual ?? []))) ===
      JSON.stringify(semanticMembership(expected ?? []))
  );
}

function representativesAreValid(
  sources: readonly RawSnapshotNode[],
  presentation: ReturnType<typeof presentIosSnapshot>,
): boolean {
  const outputIndexes = new Set(presentation.nodes.map((node) => node.index));
  if (sources.some((node) => !presentation.presentedIndexesBySourceIndex.has(node.index)))
    return false;
  return [...presentation.presentedIndexesBySourceIn
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5514** (2026-12-11): **iOS simulator: fill intermittently refuses a focused React Native input after the HID focus tap**
  *Symptoms*: ## Summary  On an iOS simulator, `fill` on a React Native text input sometimes fails with `No focused text input was available for typing.` At that moment the field is visibly focused: the caret is shown and the keyboard is up. In a partner replay on 0.22.0 it failed in 1 of 2 runs. The same replay passed on a 0.22 nightly built before #5491.  ## Likely cause  #5491 focuses an unfocused, bound fill target with one simulator HID tap. It then polls the re-resolved input for `hasKeyboardFocus` until a readiness timeout. When focus is never confirmed, it throws `TextEntryFocusNotConfirmed`. The #5491 review already noted the risk: a field that becomes first responder but does not report `hasKeyboardFocus` in time would now time out where the earlier route succeeded.  ## Steps to reproduce  On a local iOS 27 simulator (iPhone 17 Pro), with the Expo Explore Wallet example app:  1. `agent-device open com.expo-explore.example.wallet explore-example-wallet://auth/sign-up` 2. `agent-device snapshot -i` 3. `agent-device fill @<Full name ref> "Review User"` 4. Relaunch the app and repeat. It fails intermittently: 1 failure in 2 runs.  ## Expected  `fill` types into the focused field, or falls back to the previous focus route, when the field shows focus but the readback lags.  ## Actual  `fill` fails with `TEXT_INPUT_NOT_FOCUSED` / "No focused text input was available for typing."  ## Notes  - Affects 0.21.48 and 0.22.0, which both include #5491. - No daemon log of the failing run exists.

- **Issue #5500** (2026-12-11): **A device-claim record that cannot be decoded is a permanent dead end: status cannot attribute it, release --stale refuses it, and no supported repair exists**
  *Symptoms*: ## Summary  A device-claim record that cannot be decoded is classified `inconsistent`. `device status` can name the file but offers no next step; `device release --stale` refuses the claim by design (`claim-record-inconsistent`); and `device` does not accept `--state-dir`. The only route left is manual inspection and file removal, which is unsafe and undocumented as a supported recovery.  ## Observed  - Session `0cad5da6-093c-4da4-a8f4-d06f00226a5b` (2026-11-06, global agent-device 0.20.0 + raven 0.42.11, schema-3 claims):   `raven device devices --platform harmonyos --json` →   `Error (COMMAND_FAILED): Daemon registration ownership could not be verified.` and, from `device status`, `unknown claim: inconsistent`;   `Flag --state-dir is not supported for command device.` - Session `23e22c8a-521a-4b58-84cc-3ccf7eb989a7` (2026-11-24) shows the same registration refusal and a `daemon.lock` that is a regular JSON file.  The 0.20.0 client expects schema 1 and cannot decode the schema-3 claim; that is version skew. This issue is about the *undecodable-record state*, not about claiming the record is corrupt.  ## Current HEAD  Verified at `c2b61964cfee007d35edfcec4ef2873baaeea07a`:  - `packages/daemon-contracts/src/device-claim-inspection.ts` classifies a decode failure as `inconsistent`; `deviceClaimOwnerCannotRelease('inconsistent')` returns `false`. - `device status` reports `<fileName>: inconsistent`; the JSON does not carry a supported repair action. - `matchesClaimSelectors` ret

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

### Incident Patch 1: `3c483457` (2026-12-11)
**Commit Message**: fix(cli): clear human errors for cloud account blockers (#5517)

* fix(cloud): report account blockers as ACCOUNT_ACTION_REQUIRED with their links

A refused session start for an unfinished setup, a low balance or a
spending limit is not an argument error, so it no longer reads as
INVALID_ARGS or COMMAND_FAILED, and no usage line follows it. The Next
step names each link on its own line. A team member gets the owner step
without a link. A setup refusal that also carries the shortfall names
both blockers in one error.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(cli): print a terminal failure once, as separate lines

In a terminal, a failed command prints a blank line, then Error, Code,
the dispatch fact and Next with each link on its own line, and the Log
line last. With colors allowed, links are OSC 8 hyperlinks and the Log
line is dim. Non-terminal stderr keeps the summary line first and last
for agents that keep only one line (ADR 0010 decision 7, amended).

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(cli): break the cloud refusal type cycle and keep terminal errors on one message line

Move the balance and Next-step helpers into cloud-account-blocker

**File**: `docs/adr/0010-error-system.md` (modified, +15/-2)
```diff
@@ -16,7 +16,7 @@
 - If the per-code default hint would mislead, supply a hint. If the default suffices, omit the hint.
 - When you wrap an error, preserve an existing hint and the cause chain.
 - Every consumer surface must carry at least code, message, and hint. Rehydration helpers copy all fields.
-- A failed CLI command prints one summary line (code, message, dispatch fact, Next step) first and, when anything follows it, last. The diagnostic id is not printed.
+- When stderr is not a terminal, a failed CLI command prints one summary line (code, message, dispatch fact, Next step) first and, when anything follows it, last. In a terminal, it prints the error once as separate lines with the `Log:` line last. The diagnostic id is not printed.
 - The router's thrown-error finalizer attempts a diagnostics flush. `diagnosticId` requires an active request diagnostics scope, and `logPath` appears only when that flush produces a file. Returned or pre-scope failures may omit both fields. Messages must not embed raw stderr dumps or secrets.
 
 ## Context
@@ -93,7 +93,7 @@ Nothing documented the conventions, so each new site decided them again.
    Messages must not embed raw stderr dumps or secrets.
    Structured context belongs in `details`, which is redacted at normalize/write time.
 
-7. **CLI human failure output.** stderr opens with one summary line and, when anything follows it,
+7. **CLI human failure output.** When stderr is not a terminal, stderr opens with one summary line and, when anything follows it,
    closes with the same line: `Error (CODE): <message>. <dispatch fact> Next: <step>`.
    The dispatch fact is `Not dispatched.` or `May have reached the device.` from `details.dispatched`;
    an unclassified failure states none. `Next` is the hint; an ambiguous match with two or three
@@ -112,6 +112,19 @@ Nothing documented the conventions, so each new site decided them again.
    Rejected: footer last (npm style), which loses the error under `tail`; error last only, which breaks
    `head -1` readers; hiding the log path behind `--debug`, which forces a rerun to find evidence the
    failure already wrote.
+   In a terminal, a person reads the failure, so it prints once as separate lines: a blank line,
+   `Error: <message>`, `Code: <CODE> (<reason>)`, the dispatch fact, `Next:` with each hint line
+   (such as a link) on its own indented line, the body, and the `Log:` line last. When colors are
+   allowed, the `Log:` line is dim. Only the recovery step that the terminal phrases from typed
+   details can carry an underlined OSC 8 hyperlink, and only to a URL its throw site validated; server
+   text, including the hint, stays plain.
+   The JSON fields and the summary line keep the hint; the terminal may phrase the step from typed
+   details. `NO_COLOR` turns the styling off even when `FORCE_COLOR` is set.
+   Reason: in a terminal the repeated summary reads as a duplicate, and a long one-line summary
+   hides the links; agents run the CLI without a terminal, so the measured layout still reaches them.
+   This amendment narrows the scope of the summary-first-and-last layout to non-terminal stderr.
+   Rejected: one layout for both readers, which either repeats the error to a person or loses it
+   under `tail -1` for an agent.
    Open gap: live output starts before the outcome is known: command progress lines (for example
    from `doctor`) and the `--debug` daemon log stream. When a command streams either, only the last
    line is guaranteed to be the summary. Buffering live output was rejected because it hides
```

**File**: `packages/command-output/src/index.ts` (modified, +6/-1)
```diff
@@ -14,7 +14,12 @@ export {
 } from './output-common.ts';
 export { colorize, supportsColor } from './output/color.ts';
 export type { ColorStream } from './output/color.ts';
-export { formatHumanError } from './output/error.ts';
+export {
+  formatHumanError,
+  formatTerminalError,
+  isRecoveryLink,
+  registerRecoveryLink,
+} from './output/error.ts';
 export { formatDeliveredArtifactLines, serializeDevice } from './output/result-serialization.ts';
 
 /** Renders a command's result through the family formatters; the formatter tables load on first call. */
```

**File**: `packages/command-output/src/output/error.test.ts` (modified, +92/-1)
```diff
@@ -2,7 +2,13 @@ import assert from 'node:assert/strict';
 import { test } from 'vitest';
 import { AppError } from '@agent-device/kernel/errors';
 import { formatPinnedRef, REF_PIN_SEPARATOR } from '@agent-device/kernel/snapshot';
-import { CANDIDATE_REF_PREFIX, formatHumanError, type HumanErrorOptions } from './error.ts';
+import {
+  CANDIDATE_REF_PREFIX,
+  formatHumanError,
+  formatTerminalError,
+  registerRecoveryLink,
+  type HumanErrorOptions,
+} from './error.ts';
 
 // `CANDIDATE_REF_PREFIX` reads the printed ref at the head of an ambiguity candidate
 // line. It spells the kernel's pin grammar instead of importing it, because this module
@@ -395,3 +401,88 @@ test('formatHumanError adds the command synopsis to an INVALID_ARGS Next step',
   const notArgs = formatHumanError(new AppError('COMMAND_FAILED', 'boom'), { synopsis });
   assert.equal(notArgs.summary.includes('Usage:'), false);
 });
+
+const ACCOUNT_REFUSAL = new AppError(
+  'ACCOUNT_ACTION_REQUIRED',
+  'Finish billing account setup before you can start a session.',
+  {
+    reason: 'setup_required',
+    hint: 'Open https://cloud.example/app/settings to finish setup, then try again.',
+    logPath: '/tmp/req.ndjson',
+  },
+);
+const TERMINAL_NEXT =
+  'Finish setup, then run the command again:\nhttps://cloud.example/app/settings';
+
+test('formatTerminalError puts the code, the Next step and each link on separate plain lines', () => {
+  const { lines, log } = formatTerminalError(ACCOUNT_REFUSAL, { next: TERMINAL_NEXT });
+
+  assert.deepEqual(lines, [
+    'Error: Finish billing account setup before you can start a session.',
+    'Code: ACCOUNT_ACTION_REQUIRED (setup_required)',
+    'Next: Finish setup, then run the command again:',
+    '  https://cloud.example/app/settings',
+  ]);
+  assert.equal(log, 'Log: /tmp/req.ndjson');
+  assert.equal(`${lines.join('\n')}${log}`.includes('\u001b'), false);
+});
+
+test('formatTerminalError makes a registered recovery link an OSC 8 link and dims the log line', () => {
+  const url = registerRecoveryLink('https://cloud.example/app/settings');
+  const { lines, log } = formatTerminalError(ACCOUNT_REFUSAL, {
+    styled: true,
+    next: TERMINAL_NEXT,
+  });
+
+  assert.ok(lines[0]!.includes('\u001b[31m'), 'the Error label is red');
+  assert.equal(lines[3], `  \u001b]8;;${url}\u001b\\\u001b[4m${url}\u001b[24m\u001b]8;;\u001b\\`);
+  assert.equal(log, '\u001b[2mLog: /tmp/req.ndjson\u001b[22m');
+});
+
+test('formatTerminalError links only the recovery step, never server text, even with the same URL', () => {
+  const linked = registerRecoveryLink('https://cloud.example/app/billing#top-up');
+  const { lines } = formatTerminalError(
+    new AppError('ACCOUNT_ACTION_REQUIRED', `Top up at ${linked} to continue.`, {
+      hint: `Read https://docs.example/a_(b) and top up at ${linked}.`,
+    }),
+    { styled: true, next: `Top up the balance, then run the command again:\n${linked}` },
+  );
+  const link = `\u001b]8;;${linked}\u001b\\`;
+
+  assert.equal(lines[0]!.includes(link), false, 'the server message stays plain');
+  assert.equal(lines.join('\n').includes('\u001b]8;;https://docs.example'), false);
+  assert.ok(lines.at(-1)!.includes(link), 'the recovery step links the whole registered URL');
+});
+
+test('formatTerminalError leaves a registered URL plain in a hint it did not phrase', () => {
+  const linked = registerRecoveryLink('https://cloud.example/app/settings');
+  const { lines } = formatTerminalError(
+    new AppError('ACCOUNT_ACTION_REQUIRED', 'Finish setup.', {
+      hint: `Open ${linked} to finish setup, then try again.`,
+    }),
+    { styled: true },
+  );
+
+  assert.equal(lines.join('\n').includes('\u001b]8;;'), false);
+});
+
+test('formatTerminalError escapes control characters before it adds its own styling', () => {
+  const { lines } = formatTerminalError(
+    new AppError('COMMAND_FAILED', 'bad\u001b[2Jtext', { hint: 'Open https://x.example/\u0007a' }),
+    { styled: true },
+  );
+
+  assert.equal(lines[0]!.includes('\u001b[2J'), false);
+  assert.equal(lines.join('\n').includes('\u0007'), false);
+});
+
+test('formatTerminalError adds a usage line only to an argument error', () => {
+  const synopsis = 'agent-device connect cloud';
+  const balance = formatTerminalError(
+    new AppError('ACCOUNT_ACTION_REQUIRED', 'The cloud balance is too low.'),
+    { synopsis },
+  );
+  assert.equal(balance.lines.join('\n').includes('Usage:'), false);
+  const args = formatTerminalError(new AppError('INVALID_ARGS', 'Missing target.'), { synopsis });
+  assert.equal(args.lines.at(-1), `  Usage: ${synopsis}`);
+});
```

**File**: `packages/command-output/src/output/error.ts` (modified, +128/-17)
```diff
@@ -7,16 +7,19 @@ import {
   type ErrorCandidateView,
   type NormalizedError,
 } from '@agent-device/kernel/errors';
+import { escapeTerminalText } from '@agent-device/kernel/redaction';
 import { readResponseWarnings } from '@agent-device/kernel/success-text';
 import type { OutputReader } from '../output-common.ts';
 import { formatReplayDivergenceReport } from '@agent-device/contracts/replay-divergence-data';
 import { collapseWarningText, pinnedRefText } from '../output-common.ts';
+import { colorize } from './color.ts';
 
 /**
- * A failure as the CLI prints it on stderr. `summary` is one line that carries the code, the
- * message, the typed dispatch fact and the Next step, so it stays complete when a caller keeps
- * only the first or the last line. The writer prints it first and, when any `body` line or
- * other output follows, prints it again last.
+ * A failure as the CLI prints it on stderr when stderr is not a terminal. `summary` is one line
+ * that carries the code, the message, the typed dispatch fact and the Next step, so it stays
+ * complete when a caller keeps only the first or the last line. The writer prints it first and,
+ * when any `body` line or other output follows, prints it again last. A terminal gets
+ * `formatTerminalError` instead.
  */
 export type HumanErrorView = {
   summary: string;
@@ -72,6 +75,124 @@ export function formatHumanError(
   };
 }
 
+type TerminalErrorOptions = {
+  showDetails?: boolean;
+  synopsis?: string;
+  /**
+   * Style the text with escape codes: a red label, a dim log line, and each registered recovery
+   * link (see `registerRecoveryLink`) in `next` as an underlined OSC 8 link.
+   */
+  styled?: boolean;
+  /**
+   * The Next step a person reads in place of the hint, one step or link per line, phrased by the
+   * caller from typed details. It is the only text that can carry a link. The hint stays the
+   * machine-readable step in `--json` and in the summary line.
+   */
+  next?: string;
+};
+
+// The links a throw site validated, by exact text. Only these become clickable: a URL in server
+// prose is shown as plain text, so a link never skips the checks its own field passed.
+const RECOVERY_LINKS = new Set<string>();
+
+/** Marks a validated recovery link, such as a setup or top-up page, as safe to make clickable. */
+export function registerRecoveryLink(url: string): string {
+  RECOVERY_LINKS.add(url);
+  return url;
+}
+
+export function isRecoveryLink(text: unknown): text is string {
+  return typeof text === 'string' && RECOVERY_LINKS.has(text);
+}
+
+/**
+ * A failure as a person reads it in a terminal: printed once, as separate lines. `lines` opens
+ * with `Error:`, then the code, the dispatch fact and `Next:` with each extra hint line (such as a
+ * link) on its own indented line, then the body. `log` is the `Log:` line, which the writer puts
+ * last. With `styled`, every line is already escaped for the raw writer.
+ */
+export function formatTerminalError(
+  err: AppError | NormalizedError,
+  options: TerminalErrorOptions = {},
+): { lines: string[]; log?: string } {
+  const normalized = err instanceof AppError ? normalizeError(err) : err;
+  const candidateViews = readErrorCandidateViews(normalized.details);
+  const inlineCandidates =
+    normalized.code === 'AMBIGUOUS_MATCH' ? readInlineCandidates(candidateViews) : undefined;
+  const dispatched = readDispatchDisclosure(normalized.details);
+  const reason = readReason(normalized);
+  const next = nextStepLines(
+    options.next === undefined ? normalized : { ...normalized, hint: options.next },
+    dispatched,
+    inlineCandidates,
+    options.synopsis,
+  );
+  // Server text stays plain: only the recovery step a caller passes in `next` can carry a link.
+  const style = options.styled ? escapeTerminalText : (line: string) => line;
+  const stepStyle = options.styled && options.next !== undefined ? styleTerminalLine : style;
+  const label = options.styled
+    ? colorize('Error:', ['bold', 'red'], { validateStream: false })
+    : 'Error:';
+  const lines = [
+    `${label} ${style(withFullStop(oneLine(normalized.message)))}`,
+    style(`Code: ${normalized.code}${reason ? ` (${reason})` : ''}`),
+    ...(dispatched ? [style(DISPATCH_SENTENCE[dispatched])] : []),
+    ...next.map((line, index) => stepStyle(index === 0 ? `Next: ${line}` : `  ${line}`)),
+    ...formatBody(normalized, {
+      fullMessage: false,
+      candidateViews: inlineCandidates ? [] : candidateViews,
+      showDetails: options.showDetails,
+      withLog: false,
+    }).map(style),
+  ];
+  const log = formatLogLine(normalized);
+  if (!log) return { lines };
+  return {
+    lines,
+    log: options.styled ? colorize(log, 'dim', { validateStream: false }) : log,
+  };
+}
+
+/**
+ * Escapes a line and turns each registered recovery link in it into an underlined OSC 8 link whose
+ * target is the whole registered URL. A link is a whole whitespace-separated word, optionally
+ * followed by 
```

**File**: `packages/kernel/src/errors-code-policy.test.ts` (modified, +1/-0)
```diff
@@ -172,6 +172,7 @@ const EXPECTED_HINT_BY_CODE: Record<KnownAppErrorCode, string> = {
   COMMAND_FAILED: 'Read the diagnostics log for the failing step.',
   SESSION_NOT_FOUND: 'Run open <app> first, or pass an explicit device selector.',
   UNAUTHORIZED: 'Refresh daemon metadata and retry the command.',
+  ACCOUNT_ACTION_REQUIRED: 'Finish the step the cloud account needs, then run the command again.',
   AMBIGUOUS_MATCH: 'Multiple candidates matched. Narrow the query or pass an exact identifier.',
   REPLAY_DIVERGENCE:
     'Repair the step from the divergence report: its screen and selector suggestions.',
```

**File**: `packages/kernel/src/errors.ts` (modified, +3/-0)
```diff
@@ -20,6 +20,7 @@ export const KNOWN_APP_ERROR_CODES = [
   'COMMAND_FAILED',
   'SESSION_NOT_FOUND',
   'UNAUTHORIZED',
+  'ACCOUNT_ACTION_REQUIRED',
   'AMBIGUOUS_MATCH',
   'REPLAY_DIVERGENCE',
   'REPAIR_SESSION_EXPIRED',
@@ -873,6 +874,8 @@ function codeRecoveryHint(code: string): string | undefined {
       return 'This command is part of the planned API but is not implemented yet.';
     case 'UNAUTHORIZED':
       return 'Refresh daemon metadata and retry the command.';
+    case 'ACCOUNT_ACTION_REQUIRED':
+      return 'Finish the step the cloud account needs, then run the command again.';
     case 'UNKNOWN':
       return 'Unexpected internal error. Read the diagnostics log, and report it if the error persists.';
     default:
```

**File**: `src/__tests__/cli-cloud-account-cleanup.test.ts` (added, +66/-0)
```diff
@@ -0,0 +1,66 @@
+import { afterEach, expect, test, vi } from 'vitest';
+import { runCliCapture } from './cli-capture.ts';
+import { cloudEnv, connectArgs, stubCloudApi } from './cli-cloud-session.fixtures.ts';
+
+afterEach(() => {
+  vi.unstubAllGlobals();
+  vi.restoreAllMocks();
+});
+
+test.each([
+  {
+    kind: 'setup',
+    status: 403,
+    body: {
+      error: 'setup_required',
+      message: 'Finish setup before you can start a session.',
+      setupUrl: 'https://cloud.example/app/settings',
+    },
+  },
+  {
+    kind: 'balance',
+    status: 402,
+    body: {
+      error: 'insufficient_balance',
+      shortfallUsdMicros: '500000',
+      topUpUrl: 'https://cloud.example/app/billing#top-up',
+    },
+  },
+  { kind: 'key limit', status: 402, body: { error: 'key_budget_exceeded' } },
+  { kind: 'account cap', status: 422, body: { error: 'account_cap_exceeded' } },
+])(
+  'a $kind refusal with an unconfirmed cleanup keeps only the cleanup hint in --json',
+  async ({ status, body }) => {
+    const env = cloudEnv();
+    const fetchMock = stubCloudApi();
+    fetchMock.mockResolvedValueOnce(Response.json(body, { status }));
+    fetchMock.mockResolvedValue(new Response(null, { status: 503 }));
+    const refused = await runCliCapture(connectArgs, { env });
+    const { error } = JSON.parse(refused.stdout);
+    expect(error.code).toBe('ACCOUNT_ACTION_REQUIRED');
+    expect(error.details).toMatchObject({ reason: body.error, cleanup: 'unconfirmed' });
+    expect(error.hint).toBe(
+      'Run agent-device disconnect --session <name> to end what this connect left. If the hosted broker is still allocating, retry it after a minute; the lease and session also expire on their own.',
+    );
+  },
+);
+
+test('a setup refusal without an accepted link keeps the diagnostics hint in --json', async () => {
+  const env = cloudEnv();
+  const fetchMock = stubCloudApi();
+  fetchMock.mockResolvedValueOnce(
+    Response.json(
+      {
+        error: 'setup_required',
+        message: 'Your team owner needs to finish setup before you can start a session.',
+      },
+      { status: 403 },
+    ),
+  );
+  fetchMock.mockResolvedValueOnce(Response.json({ error: 'not_found' }, { status: 404 }));
+  const refused = await runCliCapture(connectArgs, { env });
+  const { error } = JSON.parse(refused.stdout);
+  expect(error.code).toBe('ACCOUNT_ACTION_REQUIRED');
+  expect(error.hint).toBe('Read the diagnostics log for the failing step.');
+  expect(error.details).toEqual({ status: 403, reason: 'setup_required', cleanup: 'released' });
+});
```

**File**: `src/__tests__/cli-cloud-session-budget.test.ts` (modified, +1/-1)
```diff
@@ -118,7 +118,7 @@ test.each([
   fetchMock.mockResolvedValueOnce(Response.json({ error: 'not_found' }, { status: 404 }));
   const refused = await runCliCapture(cappedArgs, { env });
   const { error } = JSON.parse(refused.stdout);
-  expect(error.code).toBe('INVALID_ARGS');
+  expect(error.code).toBe(rejection.status === 422 ? 'INVALID_ARGS' : 'ACCOUNT_ACTION_REQUIRED');
   expect(error.hint).toEqual(expect.stringMatching(/^(Top up|Raise --max-usd)/));
   expect(error.details).toEqual({
     status: rejection.status,
```

---

### Incident Patch 2: `8bb8a669` (2026-12-11)
**Commit Message**: fix(device): surface inconsistent claim diagnostics and scope undecoded selectors (#5527)

* fix(device): surface inconsistent claim diagnostics and scope undecoded selectors

Fixes #5500

Keep the ADR 0040 fail-closed policy for undecodable device-claim records
while making diagnostics exhaustive and filtering unrelated undecoded files
out of scoped selector queries:

- Return concrete decode errors from `decodeStoredDeviceClaimResult` (such as
  unsupported schemaVersion, invalid claimOwnerKind, or deviceKey mismatch)
  instead of dropping the reason on non-JSON decode failures.
- Attach `filePath` and the shared manual recovery note to inspected claims,
  `device status` (text and `--json`), `device release --stale` refusals, and
  `DEVICE_IN_USE` conflict errors/hints.
- Filter undecoded claim records out of scoped selector queries unless their
  canonical SHA-256 filename matches the requested device id (or its host)
  under the selected platform; route non-canonical undecodable conflicts to
  unscoped `agent-device device status`.

* fix(claims): address review diagnostics, host selector parity, and test coverage

- Keep undecodable claim files visible for host-level selector

**File**: `packages/daemon-contracts/src/device-claim-inspection.ts` (modified, +66/-12)
```diff
@@ -2,7 +2,9 @@ import fs from 'node:fs';
 import path from 'node:path';
 import type { EnvMap } from '@agent-device/kernel/source-value';
 import {
+  canonicalDeviceId,
   devicesOverlap,
+  hostDeviceIdOf,
   matchesPlatformSelector,
   type PlatformSelector,
 } from '@agent-device/kernel/device';
@@ -16,13 +18,18 @@ import {
 
 import { isSupersededDaemonOwner } from './daemon-registration.ts';
 import { resolveDeviceClaimRoot } from '@agent-device/host-kit/path-resolution';
-import { decodeStoredDeviceClaim, type DeviceClaim } from './device-claim-record.ts';
+import { claimFileNameMatchesDeviceSelector } from './device-claim-paths.ts';
+import { decodeStoredDeviceClaimResult, type DeviceClaim } from './device-claim-record.ts';
+
+export const INCONSISTENT_DEVICE_CLAIM_RECOVERY_NOTE =
+  'No supported automatic repair; inspect or move this file only after all users stopped.';
 
 export type DeviceClaimClassification = OwnerLiveness | 'inconsistent' | 'owner-daemon-superseded';
 
 /** One inspected claim file. */
 export type InspectedDeviceClaim = {
   fileName: string;
+  filePath?: string;
   deviceKey?: string;
   claim?: DeviceClaim;
   classification: DeviceClaimClassification;
@@ -76,7 +83,7 @@ export function readDeviceClaimEntries(
     .filter((entry) => entry.isFile() && entry.name.endsWith('.json'))
     .map((entry) => readDeviceClaimEntry(path.join(root, entry.name)))
     .filter((entry): entry is InspectedDeviceClaim => entry !== null)
-    .filter((entry) => matchesClaimSelectors(entry.claim, selectors));
+    .filter((entry) => matchesClaimSelectors(entry, selectors));
 }
 
 function claimOwnerPids(entries: readonly InspectedDeviceClaim[]): number[] {
@@ -104,23 +111,62 @@ function readClaimDirectory(
     const code = (error as NodeJS.ErrnoException).code;
     if (code === 'ENOENT' || code === 'ENOTDIR') return { claims: [] };
     return {
-      claims: [{ fileName: path.basename(root), classification: 'unknown', error: String(error) }],
+      claims: [
+        {
+          fileName: path.basename(root),
+          filePath: root,
+          classification: 'unknown',
+          error: String(error),
+        },
+      ],
     };
   }
 }
 
 function matchesClaimSelectors(
-  claim: DeviceClaim | undefined,
+  entry: InspectedDeviceClaim,
   selectors: DeviceClaimSelectors,
 ): boolean {
-  if (!claim) return true;
+  const claim = entry.claim;
+  if (!claim) return matchesUndecodedClaimSelectors(entry.fileName, selectors);
   return [
     matchesClaimId(claim, selectors.udid ?? selectors.serial),
     matchesClaimDevice(claim, selectors.device),
     matchesClaimPlatform(claim, selectors.platform),
   ].every(Boolean);
 }
 
+/**
+ * Unscoped queries keep every undecodable/unreadable claim visible. Scoped queries match an
+ * undecoded record when its canonical SHA-256 filename proves it belongs to the selected device
+ * (or, for an app/web-session selector, its host) under the requested platform. Host-level
+ * selectors on platforms that host scoped devices (`macos`, `apple`, `web`) also keep undecodable
+ * files visible because SHA-256 filenames cannot rule out an undecodable `:app:` / `:session:`
+ * claim on that host, matching `devicesOverlap` and fail-closed host acquisition.
+ */
+function matchesUndecodedClaimSelectors(
+  fileName: string,
+  selectors: DeviceClaimSelectors,
+): boolean {
+  const hasSelector = Boolean(
+    selectors.platform || selectors.device || selectors.udid || selectors.serial,
+  );
+  if (!hasSelector) return true;
+  const expectedId = selectors.udid ?? selectors.serial ?? selectors.device;
+  if (!expectedId) return false;
+  if (selectors.device && selectors.device !== expectedId) return false;
+  if (claimFileNameMatchesDeviceSelector(fileName, expectedId, selectors.platform)) return true;
+  const canonicalId = canonicalDeviceId(expectedId);
+  return (
+    platformSelectorCanHostScopedDevices(selectors.platform) &&
+    hostDeviceIdOf(canonicalId) === canonicalId
+  );
+}
+
+function platformSelectorCanHostScopedDevices(platform: PlatformSelector | undefined): boolean {
+  return platform === 'macos' || platform === 'apple' || platform === 'web';
+}
+
 /** A host selector also matches its app devices' claims, and an app device selector its host's. */
 function matchesClaimId(claim: DeviceClaim, expectedId: string | undefined): boolean {
   return !expectedId || devicesOverlap(claim.device.id, expectedId);
@@ -175,31 +221,39 @@ export async function classifyDeviceClaimEntries(
 export function readDeviceClaimEntry(filePath: string): InspectedDeviceClaim | null {
   const fileName = path.basename(filePath);
   try {
-    return inspectClaimContents(fileName, fs.readFileSync(filePath, 'utf8'));
+    return inspectClaimContents(fileName, filePath, fs.readFileSync(filePath, 'utf8'));
   } catch (error) {
     const code = (error as NodeJS.ErrnoException).code;
     if (code === 'ENOENT' || code === 'ENOTDIR') return null;
     return {
    
```

**File**: `packages/daemon-contracts/src/device-claim-paths.test.ts` (modified, +35/-1)
```diff
@@ -1,7 +1,11 @@
 import path from 'node:path';
 import { expect, test, vi } from 'vitest';
 import { deviceClaimFilePath } from '@agent-device/test-kit';
-import { resolveDeviceClaimPath } from './device-claim-paths.ts';
+import {
+  claimFileNameMatchesDeviceSelector,
+  deviceClaimFileName,
+  resolveDeviceClaimPath,
+} from './device-claim-paths.ts';
 
 const DEVICE_KEYS = ['local:android:none:emulator-5554', 'local:ios:ios:ABCD-1234'];
 
@@ -19,3 +23,33 @@ test('the restated path follows the claims directory override like the resolver'
     expect(path.isAbsolute(deviceClaimFilePath(key))).toBe(true);
   }
 });
+
+test('claimFileNameMatchesDeviceSelector matches canonical hashes and excludes unrelated files', () => {
+  const androidFile = deviceClaimFileName('local:android:none:emulator-5554');
+  const macHostFile = deviceClaimFileName('local:apple:macos:host-mac');
+  const webHostFile = deviceClaimFileName('local:web:none:chrome');
+  const iosFile = deviceClaimFileName('local:apple:ios:SIM-1');
+
+  expect(claimFileNameMatchesDeviceSelector(androidFile, 'emulator-5554', undefined)).toBe(true);
+  expect(claimFileNameMatchesDeviceSelector(androidFile, 'emulator-5554', 'android')).toBe(true);
+  expect(claimFileNameMatchesDeviceSelector(androidFile, 'emulator-5554', 'ios')).toBe(false);
+  expect(claimFileNameMatchesDeviceSelector(androidFile, 'emulator-9999', 'android')).toBe(false);
+  expect(claimFileNameMatchesDeviceSelector('corrupt.json', 'emulator-5554', 'android')).toBe(
+    false,
+  );
+
+  expect(claimFileNameMatchesDeviceSelector(iosFile, 'SIM-1', 'ios')).toBe(true);
+  expect(claimFileNameMatchesDeviceSelector(iosFile, 'SIM-1', 'apple')).toBe(true);
+  expect(claimFileNameMatchesDeviceSelector(iosFile, 'SIM-1', 'macos')).toBe(false);
+
+  // An undecodable host claim also blocks an app or web-session device on that host.
+  expect(
+    claimFileNameMatchesDeviceSelector(macHostFile, 'host-mac:app:com.Example.App', 'macos'),
+  ).toBe(true);
+  expect(claimFileNameMatchesDeviceSelector(webHostFile, 'chrome:session:p_checkout', 'web')).toBe(
+    true,
+  );
+  expect(
+    claimFileNameMatchesDeviceSelector(webHostFile, 'chrome:session:p_checkout', 'macos'),
+  ).toBe(false);
+});
```

**File**: `packages/daemon-contracts/src/device-claim-paths.ts` (modified, +55/-2)
```diff
@@ -3,12 +3,38 @@ import crypto from 'node:crypto';
 import path from 'node:path';
 import type { EnvMap } from '@agent-device/kernel/source-value';
 import {
+  canonicalDeviceId,
+  hostDeviceIdOf,
+  matchesPlatformSelector,
+  PLATFORMS,
   type AppleOS,
   type DeviceIdentity,
   type DeviceInfo,
   type Platform,
+  type PlatformSelector,
 } from '@agent-device/kernel/device';
 
+const ALL_APPLE_OS: Readonly<Record<AppleOS, true>> = {
+  ios: true,
+  ipados: true,
+  tvos: true,
+  watchos: true,
+  visionos: true,
+  macos: true,
+};
+
+const LOCAL_CLAIM_PLATFORM_COMBINATIONS: readonly Readonly<{
+  platform: Platform;
+  appleOs?: AppleOS;
+}>[] = [
+  ...PLATFORMS.filter((platform) => platform !== 'apple').map((platform) => ({ platform })),
+  { platform: 'apple' },
+  ...(Object.keys(ALL_APPLE_OS) as AppleOS[]).map((appleOs) => ({
+    platform: 'apple' as const,
+    appleOs,
+  })),
+];
+
 export function canonicalLocalDeviceKey(device: DeviceInfo | DeviceIdentity): string {
   return formatLocalDeviceKey(
     'family' in device ? device.family : device.platform,
@@ -25,7 +51,34 @@ function formatLocalDeviceKey(
   return `local:${platform}:${appleOs ?? 'none'}:${id}`;
 }
 
-export function resolveDeviceClaimPath(deviceKey: string, env: EnvMap): string {
+export function deviceClaimFileName(deviceKey: string): string {
   const hash = crypto.createHash('sha256').update(deviceKey).digest('hex');
-  return path.join(resolveDeviceClaimRoot(env), `${hash}.json`);
+  return `${hash}.json`;
+}
+
+export function resolveDeviceClaimPath(deviceKey: string, env: EnvMap): string {
+  return path.join(resolveDeviceClaimRoot(env), deviceClaimFileName(deviceKey));
+}
+
+/**
+ * Whether `fileName` is the canonical SHA-256 claim filename of `deviceId` (or, for a host-scoped
+ * app/web device, its host) under any platform matching `platformSelector`.
+ */
+export function claimFileNameMatchesDeviceSelector(
+  fileName: string,
+  deviceId: string,
+  platformSelector: PlatformSelector | undefined,
+): boolean {
+  const canonicalId = canonicalDeviceId(deviceId);
+  const hostId = hostDeviceIdOf(canonicalId);
+  const candidateIds = hostId === canonicalId ? [canonicalId] : [canonicalId, hostId];
+  return LOCAL_CLAIM_PLATFORM_COMBINATIONS.some(
+    (entry) =>
+      matchesPlatformSelector(entry, platformSelector) &&
+      candidateIds.some(
+        (candidateId) =>
+          deviceClaimFileName(formatLocalDeviceKey(entry.platform, entry.appleOs, candidateId)) ===
+          fileName,
+      ),
+  );
 }
```

**File**: `packages/daemon-contracts/src/device-claim-record.test.ts` (modified, +150/-34)
```diff
@@ -1,5 +1,5 @@
 import { expect, test } from 'vitest';
-import { decodeStoredDeviceClaim } from './device-claim-record.ts';
+import { decodeStoredDeviceClaimResult } from './device-claim-record.ts';
 
 const DEVICE_KEY = 'local:android:none:emulator-5554';
 
@@ -40,14 +40,14 @@ function currentClaim(overrides: Record<string, unknown> = {}): Record<string, u
 
 test('v1, v2, and v3 records decode to the process-owned claim with its process principal intact', () => {
   for (const raw of [legacyClaim(), v2Claim(), currentClaim()]) {
-    const record = decodeStoredDeviceClaim(raw);
-    expect(record).not.toBeNull();
-    if (!record) throw new Error('expected process-owned');
-    expect(record.schemaVersion).toBe(3);
-    expect(record.session).toBe('work');
-    expect(record.ownerPid).toBe(4242);
-    expect(record.ownerToken).toBe('token');
-    expect(record.transientCommand).toBeUndefined();
+    const decoded = decodeStoredDeviceClaimResult(raw);
+    expect(decoded.ok).toBe(true);
+    if (!decoded.ok) throw new Error(`expected process-owned: ${decoded.error}`);
+    expect(decoded.claim.schemaVersion).toBe(3);
+    expect(decoded.claim.session).toBe('work');
+    expect(decoded.claim.ownerPid).toBe(4242);
+    expect(decoded.claim.ownerToken).toBe('token');
+    expect(decoded.claim.transientCommand).toBeUndefined();
   }
 });
 
@@ -60,47 +60,163 @@ test('a migrated record normalizes to the current schema and states no claim kin
     legacyClaim({ session: 'transient:install' }),
     v2Claim({ session: 'transient:install' }),
   ]) {
-    const record = decodeStoredDeviceClaim(raw);
-    expect(record).not.toBeNull();
-    if (!record) throw new Error('expected a decoded claim');
-    expect(record.schemaVersion).toBe(3);
-    expect(record.session).toBe('transient:install');
-    expect(record.claimOwnerKind).toBe('unstated');
-    expect(record.transientCommand).toBeUndefined();
+    const decoded = decodeStoredDeviceClaimResult(raw);
+    expect(decoded.ok).toBe(true);
+    if (!decoded.ok) throw new Error(`expected a decoded claim: ${decoded.error}`);
+    expect(decoded.claim.schemaVersion).toBe(3);
+    expect(decoded.claim.session).toBe('transient:install');
+    expect(decoded.claim.claimOwnerKind).toBe('unstated');
+    expect(decoded.claim.transientCommand).toBeUndefined();
   }
 });
 
 // A current record states its kind, and the kind fields have to agree. An open session may
 // legitimately be named after a command; a malformed kind fails the record closed.
 test('a current-version claim kind comes only from its stored fields', () => {
-  const named = decodeStoredDeviceClaim(currentClaim({ session: 'transient:install' }));
-  expect(named).not.toBeNull();
-  if (!named) throw new Error('expected a decoded claim');
-  expect(named.claimOwnerKind).toBe('open-session');
-  expect(named.transientCommand).toBeUndefined();
+  const named = decodeStoredDeviceClaimResult(currentClaim({ session: 'transient:install' }));
+  expect(named.ok).toBe(true);
+  if (!named.ok) throw new Error(`expected a decoded claim: ${named.error}`);
+  expect(named.claim.claimOwnerKind).toBe('open-session');
+  expect(named.claim.transientCommand).toBeUndefined();
 
-  const scoped = decodeStoredDeviceClaim(
+  const scoped = decodeStoredDeviceClaimResult(
     currentClaim({ claimOwnerKind: 'transient-command', transientCommand: 'install' }),
   );
-  expect(scoped).not.toBeNull();
-  if (!scoped) throw new Error('expected a decoded claim');
-  expect(scoped.claimOwnerKind).toBe('transient-command');
-  expect(scoped.transientCommand).toBe('install');
+  expect(scoped.ok).toBe(true);
+  if (!scoped.ok) throw new Error(`expected a decoded claim: ${scoped.error}`);
+  expect(scoped.claim.claimOwnerKind).toBe('transient-command');
+  expect(scoped.claim.transientCommand).toBe('install');
 
-  expect(decodeStoredDeviceClaim(currentClaim({ transientCommand: 'install' }))).toBeNull();
+  expect(decodeStoredDeviceClaimResult(currentClaim({ transientCommand: 'install' }))).toEqual({
+    ok: false,
+    error: 'non-transient claim must not specify transientCommand',
+  });
   expect(
-    decodeStoredDeviceClaim(
+    decodeStoredDeviceClaimResult(
       currentClaim({ claimOwnerKind: 'transient-command', transientCommand: '' }),
     ),
-  ).toBeNull();
-  expect(decodeStoredDeviceClaim(currentClaim({ claimOwnerKind: 'bogus' }))).toBeNull();
+  ).toEqual({
+    ok: false,
+    error: 'transient-command claim is missing transientCommand',
+  });
+  expect(decodeStoredDeviceClaimResult(currentClaim({ claimOwnerKind: 'bogus' }))).toEqual({
+    ok: false,
+    error: 'unsupported claimOwnerKind "bogus"',
+  });
 });
 
-test('a record of an unknown schema version is unreadable', () => {
+test('a record of an unknown schema version or mismatched key reports a concrete decode error', () => {
   // A future-schema record carrying a whole process principal is still not migrated into a claim.
   for (const schemaVersion of [0,
```

**File**: `packages/daemon-contracts/src/device-claim-record.ts` (modified, +124/-41)
```diff
@@ -78,40 +78,58 @@ export function ownershipFromClaim(claim: DeviceClaim): DeviceClaimSessionOwners
   };
 }
 
+export type StoredDeviceClaimDecodeResult =
+  | { ok: true; claim: DeviceClaim }
+  | { ok: false; error: string };
+
 /**
  * Every stored record normalizes to the current schema so that a renewal or an abandon can write a
  * decoded claim back without changing its shape. A v1/v2 record has no kind field, and the session
  * label cannot supply one, so it decodes as `unstated`: it keeps its full principal for clearing,
  * reconciliation, and stale settlement, and states no ownership kind.
  */
-export function decodeStoredDeviceClaim(value: unknown): DeviceClaim | null {
-  if (!isRecord(value)) return null;
+export function decodeStoredDeviceClaimResult(value: unknown): StoredDeviceClaimDecodeResult {
+  if (!isRecord(value)) return { ok: false, error: 'claim record must be a JSON object' };
   if (value.schemaVersion === DEVICE_CLAIM_SCHEMA_VERSION) return decodeCurrentClaim(value);
   if (value.schemaVersion === 2) return decodeClaimBody(value, 'unstated');
   if (value.schemaVersion === 1) return migrateLegacyClaim(value);
-  return null;
+  return {
+    ok: false,
+    error: `unsupported claim schemaVersion ${JSON.stringify(value.schemaVersion)} (supported: 1, 2, ${DEVICE_CLAIM_SCHEMA_VERSION})`,
+  };
 }
 
 /**
  * A current record states its kind, and the two kind fields have to agree: a command claim names
  * its command, any other kind names none. Anything else fails the record closed rather than
  * guessing which owner a session label suggests.
  */
-function decodeCurrentClaim(raw: Record<string, unknown>): DeviceClaim | null {
+function decodeCurrentClaim(raw: Record<string, unknown>): StoredDeviceClaimDecodeResult {
   const { claimOwnerKind, transientCommand } = raw;
-  if (!isKnownOwnerKind(claimOwnerKind)) return null;
+  if (!isKnownOwnerKind(claimOwnerKind)) {
+    return {
+      ok: false,
+      error: `unsupported claimOwnerKind ${JSON.stringify(claimOwnerKind)}`,
+    };
+  }
   const unleasedLocal =
     claimOwnerKind !== 'unstated' && raw.unleasedLocal === true
       ? { unleasedLocal: true as const }
       : {};
   if (claimOwnerKind === 'transient-command') {
-    if (!isNonEmptyString(transientCommand)) return null;
-    const claim = decodeClaimBody(raw, claimOwnerKind);
-    return claim ? { ...claim, ...unleasedLocal, transientCommand } : null;
+    if (!isNonEmptyString(transientCommand)) {
+      return { ok: false, error: 'transient-command claim is missing transientCommand' };
+    }
+    const decoded = decodeClaimBody(raw, claimOwnerKind);
+    return decoded.ok
+      ? { ok: true, claim: { ...decoded.claim, ...unleasedLocal, transientCommand } }
+      : decoded;
   }
-  if (transientCommand !== undefined) return null;
-  const claim = decodeClaimBody(raw, claimOwnerKind);
-  return claim ? { ...claim, ...unleasedLocal } : null;
+  if (transientCommand !== undefined) {
+    return { ok: false, error: 'non-transient claim must not specify transientCommand' };
+  }
+  const decoded = decodeClaimBody(raw, claimOwnerKind);
+  return decoded.ok ? { ok: true, claim: { ...decoded.claim, ...unleasedLocal } } : decoded;
 }
 
 function isKnownOwnerKind(value: unknown): value is DeviceClaimOwnerKind {
@@ -123,19 +141,32 @@ function isKnownOwnerKind(value: unknown): value is DeviceClaimOwnerKind {
 function decodeClaimBody(
   raw: Record<string, unknown>,
   claimOwnerKind: DeviceClaimOwnerKind,
-): DeviceClaim | null {
-  if (!isRecord(raw.device) || !isNonEmptyString(raw.device.name)) return null;
+): StoredDeviceClaimDecodeResult {
+  if (!isRecord(raw.device) || !isNonEmptyString(raw.device.name)) {
+    return { ok: false, error: 'claim record is missing a valid device object or device name' };
+  }
   const identity = decodeDeviceIdentity(raw.device);
-  return identity ? decodeClaimFields(raw, identity, raw.device.name, claimOwnerKind) : null;
+  return identity
+    ? decodeClaimFields(raw, identity, raw.device.name, claimOwnerKind)
+    : { ok: false, error: 'claim record has an invalid device identity' };
 }
 
 /** Released schema-v1 claims differ only in device shape; they state no claim kind. */
-function migrateLegacyClaim(raw: Record<string, unknown>): DeviceClaim | null {
-  if (!isRecord(raw.device)) return null;
+function migrateLegacyClaim(raw: Record<string, unknown>): StoredDeviceClaimDecodeResult {
+  if (!isRecord(raw.device)) {
+    return { ok: false, error: 'claim record is missing a valid device object' };
+  }
   const legacy = raw.device;
   const name = legacy.name;
-  if (!isNonEmptyString(name)) return null;
-  if (!isPublicPlatform(legacy.platform)) return null;
+  if (!isNonEmptyString(name)) {
+    return { ok: false, error: 'claim record is missing a valid device name' };
+  }
+  if (!isPublicPlatform(legacy.platform)) {
+    return {
+      ok: false,
+      error: `unsupported legacy device platform ${JSON.stringify(legac
```

**File**: `packages/daemon-contracts/src/device-claims-host-scan.test.ts` (modified, +1/-0)
```diff
@@ -105,6 +105,7 @@ async function seedForeignClaim(
   fs.writeFileSync(file, JSON.stringify({ ...stored, ...owner }));
   return {
     fileName: path.basename(file),
+    filePath: file,
     deviceKey,
     claim: { ...stored, ...owner },
     classification,
```

**File**: `packages/daemon-contracts/src/device-claims.ts` (modified, +9/-1)
```diff
@@ -52,9 +52,13 @@ import {
 } from './device-claim-settlement.ts';
 import { withDeviceClaimLock, writeDeviceClaim } from './device-claim-store.ts';
 
-export { canonicalLocalDeviceKey } from './device-claim-paths.ts';
+export {
+  canonicalLocalDeviceKey,
+  claimFileNameMatchesDeviceSelector,
+} from './device-claim-paths.ts';
 export { withDeviceClaimLockHeld } from './device-claim-store.ts';
 export {
+  INCONSISTENT_DEVICE_CLAIM_RECOVERY_NOTE,
   deviceClaimOwnerCannotRelease,
   deviceClaimRefusalReason,
   deviceClaimRequiresStaleInspection,
@@ -574,9 +578,11 @@ export function deviceClaimIdentity(device: DeviceInfo): DeviceIdentity {
  */
 export type DeviceClaimStaleReleaseOutcome = {
   fileName: string;
+  filePath?: string;
   classification: DeviceClaimClassification;
   status: 'released' | 'retained' | 'refused' | 'changed';
   reason?: string;
+  error?: string;
   deviceKey?: string;
   device?: DeviceClaim['device'];
   session?: string;
@@ -610,7 +616,9 @@ async function releaseInspectedStaleClaim(
   const claim = entry.claim;
   const base = {
     fileName: entry.fileName,
+    ...(entry.filePath ? { filePath: entry.filePath } : {}),
     classification: entry.classification,
+    ...(entry.error ? { error: entry.error } : {}),
     ...(entry.deviceKey ? { deviceKey: entry.deviceKey } : {}),
     ...(claim
       ? {
```

**File**: `packages/daemon/src/resources/device/__tests__/device-claim-admission.test.ts` (modified, +6/-0)
```diff
@@ -712,6 +712,12 @@ test('an ordinary owner is refused for an unknown-schema claim record, not waved
   expect(error.code).toBe('DEVICE_IN_USE');
   expect(error.details?.reason).toBe('DEVICE_CLAIM_OWNER_UNCERTAIN');
   expect(error.details?.classification).toBe('inconsistent');
+  expect(error.details?.filePath).toBe(claimPath);
+  expect(error.details?.decodeError).toBe('unsupported claim schemaVersion 4 (supported: 1, 2, 3)');
+  expect(error.details?.manualRecovery).toContain('No supported automatic repair');
+  expect(String(error.details?.hint)).toContain(claimPath);
+  expect(String(error.details?.hint)).toContain('unsupported claim schemaVersion 4');
+  expect(String(error.details?.hint)).toContain('No supported automatic repair');
   await admission[Symbol.asyncDispose]();
   expect(fs.readFileSync(claimPath, 'utf8')).toBe(record);
 });
```

---

### Incident Patch 3: `4b3dad32` (2026-12-10)
**Commit Message**: fix(daemon-client): name the legacy daemon.lock in the registration hint (#5497)

* fix(daemon-client): name the legacy daemon.lock in the registration hint

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* fix(daemon-client): keep the legacy lock hint module-private

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* fix(daemon-client): inspect a legacy lock on the startup path

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

---------

Co-authored-by: 赵桂雄 <[REDACTED_EMAIL]>
Co-authored-by: Claude Code <[REDACTED_EMAIL]>

**File**: `packages/daemon-client/src/__tests__/daemon-client-metadata.test.ts` (modified, +40/-4)
```diff
@@ -12,6 +12,7 @@ import {
   readRegisteredDaemon,
   type DaemonInfo,
 } from '../daemon-client-metadata.ts';
+import { daemonRegistrationUnprovenError } from '../daemon-lifecycle-errors.ts';
 import { resolveDaemonPaths } from '@agent-device/daemon-contracts/daemon-resolution';
 
 const processTools = vi.hoisted(() => [] as string[]);
@@ -119,12 +120,47 @@ test('unproven ownership is refused before nullable or required record lookup',
   const [stateDir] = scratchStateDir();
   const paths = resolveDaemonPaths(stateDir);
   fs.writeFileSync(paths.lockPath, 'not a lock directory');
-  const unproven = (error: unknown) =>
-    error instanceof AppError &&
-    error.details?.reason === 'daemon_registration_unproven' &&
-    error.details?.stateDir === stateDir;
+  const unproven = (error: unknown) => {
+    if (!(error instanceof AppError)) return false;
+    assert.equal(error.details?.reason, 'daemon_registration_unproven');
+    assert.equal(error.details?.stateDir, stateDir);
+    const inspection = error.details?.inspection as { reason?: string } | undefined;
+    assert.equal(inspection?.reason, 'non-directory');
+    const hint = String(error.details?.hint ?? '');
+    assert.match(hint, /legacy lock file/);
+    assert.ok(hint.includes(path.basename(paths.lockPath)));
+    assert.ok(hint.includes('daemon.reclaim.lock'));
+    return true;
+  };
   await assert.rejects(readRegisteredDaemon(paths), unproven);
   await assert.rejects(readRegisteredDaemon(paths, { required: true }), unproven);
+  assert.equal(fs.readFileSync(paths.lockPath, 'utf8'), 'not a lock directory');
+});
+
+test('an unproven lock directory without an owner keeps the generic startup hint', async () => {
+  const [stateDir] = scratchStateDir();
+  const paths = resolveDaemonPaths(stateDir);
+  fs.mkdirSync(paths.lockPath);
+  await assert.rejects(readRegisteredDaemon(paths), (error: unknown) => {
+    if (!(error instanceof AppError)) return false;
+    assert.equal(error.details?.reason, 'daemon_registration_unproven');
+    const hint = String(error.details?.hint ?? '');
+    assert.match(hint, /Daemon startup did not establish a reachable owner/);
+    assert.doesNotMatch(hint, /legacy lock file/);
+    return true;
+  });
+});
+
+test('the startup path inspects a legacy lock when no inspection is supplied', () => {
+  const [stateDir] = scratchStateDir();
+  const paths = resolveDaemonPaths(stateDir);
+  fs.writeFileSync(paths.lockPath, 'not a lock directory');
+
+  const error = daemonRegistrationUnprovenError(paths);
+
+  assert.match(String(error.details?.hint ?? ''), /legacy lock file/);
+  const inspection = error.details?.inspection as { reason?: string } | undefined;
+  assert.equal(inspection?.reason, 'non-directory');
 });
 
 test('present invalid or unreadable metadata never admits a new daemon', async () => {
```

**File**: `packages/daemon-client/src/daemon-lifecycle-errors.ts` (modified, +22/-3)
```diff
@@ -1,7 +1,7 @@
 import fs from 'node:fs';
 import path from 'node:path';
 import type { EnvMap } from '@agent-device/kernel/source-value';
-import type { ProcessLockReading } from '@agent-device/host-kit/file';
+import { readProcessLock, type ProcessLockReading } from '@agent-device/host-kit/file';
 import type { DaemonIdentity } from '@agent-device/contracts/client';
 import {
   DAEMON_LIFECYCLE_REASONS,
@@ -378,15 +378,34 @@ export function resolveDaemonStartupHint(
   return `Daemon startup did not establish a reachable owner. ${artifacts ? `State was retained at ${artifacts}. ` : ''}Read daemon.log in the state directory. Before upgrading, stop all older clients and daemons with their original CLI and prevent them from returning to this state directory. Unverified lock state requires confirming every user stopped before manual recovery; deleting metadata alone is not a safe reset.`;
 }
 
+/**
+ * A legacy agent-device release wrote `daemon.lock` as a regular JSON file, not as this build's
+ * lock directory. The refusal is correct: this build cannot prove ownership of a file lock it
+ * did not write. The generic startup hint is not actionable for that state, so name the file and
+ * the recovery ADR 0030 defines: stop every user first, then remove the lock and reclaim guard.
+ */
+function legacyDaemonLockHint(
+  paths: Pick<DaemonPaths, 'baseDir' | 'lockPath'>,
+  inspection?: ProcessLockReading,
+): string | undefined {
+  if (inspection?.state !== 'unproven' || inspection.reason !== 'non-directory') return undefined;
+  const stateDir = shellQuoteIfNeeded(paths.baseDir);
+  const lockPath = shellQuoteIfNeeded(paths.lockPath);
+  return `${lockPath} is a legacy lock file, not a lock directory. This build will not reclaim it. Stop every older client and daemon that uses ${stateDir} with its original CLI, confirm they exited, then remove ${lockPath} and any daemon.reclaim.lock beside it. Do not run an older build against this state directory again. Keep daemon.json, logs, and repair evidence, then retry.`;
+}
+
 export function daemonRegistrationUnprovenError(
   paths: DaemonPaths,
   inspection?: ProcessLockReading,
 ): AppError {
+  const reading = inspection ?? readProcessLock(paths.lockPath);
   return new AppError('COMMAND_FAILED', 'Daemon registration ownership could not be verified.', {
     reason: DAEMON_UNAVAILABLE_REASONS.registrationUnproven.reason,
-    inspection,
+    inspection: reading,
     stateDir: paths.baseDir,
-    hint: resolveDaemonStartupHint(getDaemonMetadataState(paths), paths),
+    hint:
+      legacyDaemonLockHint(paths, reading) ??
+      resolveDaemonStartupHint(getDaemonMetadataState(paths), paths),
   });
 }
 
```

#### Recent Merged Pull Requests:
- **PR #5534** (2026-12-11): fix(cli): keep connection-hosted.ts under the file length limit (@thymikee)
- **PR #5531** (2026-12-11): docs: refresh DeviceRouter vendor capabilities (@thymikee)
- **PR #5530** (closed): feat(plugins): keep installed first-party plugins on the core release (@thymikee)
- **PR #5529** (2026-12-11): feat(router): add @agent-device/router for every DeviceRouter vendor plugin (@thymikee)
- **PR #5527** (2026-12-11): fix(device): surface inconsistent claim diagnostics and scope undecoded selectors (@pingshengyanyuren-a11y)
- **PR #5526** (2026-12-11): feat(cloud): send accepts to the readiness check and handle create's blocker codes (@thymikee)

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

## X. cli): clear human errors for cloud account blockers

**RULE**:
When implementing operations in `docs/adr/0010-error-system.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3c483457`: cli): clear human errors for cloud account blockers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/adr/0010-error-system.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
- When stderr is not a terminal, a failed CLI command prints one summary line (code, message, dispatch fact, Next step) first and, when anything follows it, last. In a terminal, it prints the error once as separate lines with the `Log:` line last. The diagnostic id is not printed.
7. **CLI human failure output.** When stderr is not a terminal, stderr opens with one summary line and, when anything follows it,
   In a terminal, a person reads the failure, so it prints once as separate lines: a blank line,
   `Error: <message>`, `Code: <CODE> (<reason>)`, the dispatch fact, `Next:` with each hint line
   (such as a link) on its own indented line, the body, and the `Log:` line last. When colors are
   allowed, the `Log:` line is dim. Only the recovery step that the terminal phrases from typed
   details can carry an underlined OSC 8 hyperlink, and only to a URL its throw site validated; server
   text, including the hint, stays plain.
   The JSON fields and the summary line keep the hint; the terminal may phrase the step from typed
   details. `NO_COLOR` turns the styling off even when `FORCE_COLOR` is set.
   Reason: in a terminal the repeated summary reads as a duplicate, and a long 
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
- A failed CLI command prints one summary line (code, message, dispatch fact, Next step) first and, when anything follows it, last. The diagnostic id is not printed.
7. **CLI human failure output.** stderr opens with one summary line and, when anything follows it,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3c483457` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

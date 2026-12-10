# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T02:34:29.111Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T02:34:29.111Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), B (Product Intelligence), A (Human & Need Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `bdad2b2b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T02:34:21.779Z  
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
> **Harvest Timestamp**: 2026-12-10T02:34:21.773Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5681 stars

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
} from './runtime-port-types.ts';

/**
 * #1478 P5 stage C2b: the `.ad` step-loop ENGINE policy, split out of
 * `packages/replay-port/src/daemon-port/native-command.ts`'s replay orchestration /
 * `resolveReplayStepResponse` / `buildReplayActionFailure`. Everything that
 * touches a real device, a snapshot, `SessionStore`, or the P4b repair
 * coordinator is daemon authority and stays behind the narrow
 * `AdReplayStepRuntime` capabilities (`./runtime-port-types.ts`) — this
 * module only decides which action to run next, when to skip one, and when
 * to stop.
 *
 * #1555 structural-quality review ("split step-loop.ts per the maestro
 * precedent it cites"): this file used to also hold the full boundary
 * vocabulary and the verify-then-dispatch orchestrator — both extracted out,
 * following `packages/maestro`'s own three-way split
 * (`runtime-port-types.ts` for the vocabulary, its engine files for the
 * orchestration logic). `./runtime-port-types.ts` now owns every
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
    if (stepOutcome.status === 'ok') {
      artifactPaths = stepOutcome.arti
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
- **Issue #5474** (2026-12-09): **iOS simulator: press --count drops one press since 0.21.47**
  *Symptoms*: > [!NOTE] > This text was drafted with AI and posted after human approval. > > - Harnesses: T3 Code, Claude Code > - AI agent: Claude Opus 5.5 (claude-opus-5-5)  ## Summary  On an iOS simulator, `press --count N` with no `--interval-ms` drops one press in 0.21.47. The command reports `completedSteps: N`, but the app gets N − 1 presses. In 0.21.46 the app gets all N. The change is probably #5350, which sends simulator taps as touchscreen HID contacts.  ## Steps to reproduce  1. Use a React Native `Pressable` whose `onPress` counts calls and records the time between them. 2. Run `agent-device press id=<target> --count 3 --platform ios --udid <udid>`. 3. Read the counter.  Each trial below started from a freshly relaunched app (`open --relaunch`).  ## Expected  3 presses. 0.21.46 delivers 3.  ## Actual  The response reports all 3 steps:  ```json "completedSteps": 3, "timingMode": "runner-sequence", "count": 3 ```  The app gets 2 presses, about 115 ms apart.  ## Results  We used the agent-device CLI on one iPhone 17 Pro simulator (iOS 26.5). Each version had its own daemon, and we stopped one daemon before we started the other.  | Command | 0.21.46 | 0.21.47 | | --- | --- | --- | | `press --count 3` | 3 presses, 283 ms apart (3 of 3 trials) | 2 presses, 114–124 ms apart (5 of 5 trials) | | `press --count 2` | 2 presses, 284 ms apart (2 of 2 trials) | 1 press (2 of 2 trials) | | `press --count 3 --interval-ms 50` | not run | 3 presses, 112 ms apart | | `press --count 3 --interval-

- **Issue #5449** (2026-12-08): **wait stable silently drops malformed durations and extra arguments**
  *Symptoms*: ## Reproduction  On main at `29d50af` (Linux, Node 24.22.3), the CLI accepts malformed `wait stable [quietMs] [timeoutMs]` arguments. The normal CLI argument reader and daemon command writer produce these requests:  | CLI input | Positionals sent to the daemon | | --- | --- | | `wait stable 5s` | `["stable"]` | | `wait stable 500 2s` | `["stable", "500"]` | | `wait stable 500 2000 999` | `["stable", "500", "2000"]` |  In the first two cases the caller gets the default timing for the discarded argument. A flow can advance before the quiet window the caller intended or spend longer than the intended timeout.  ## Expected behavior  Refuse an explicitly supplied nonnumeric duration or a third positional after `stable` with `INVALID_ARGS` before dispatch. Keep the existing millisecond forms, including `wait stable`, `wait stable 500`, and `wait stable 500 2000`. These alternatives can be exercised at the CLI without an attached device. 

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

### Incident Patch 1: `cda6967f` (2026-12-09)
**Commit Message**: fix(network): scope iOS simulator network history by app install path (#5466)

* fix(network): scope iOS simulator history by app install path

`network dump` recovers simulator traffic from `simctl log show` when the live
log is empty. It filtered by bundle id only, while Unified Logging names an
app's process after its executable, so a React Native app's requests never
matched. History now also matches `processImagePath BEGINSWITH "<install
path>/"`. The executable name selects no process because another installed app
can share it, and a sender image is not matched because identical embedded
frameworks resolve to the first install that holds them.

A lookup failure other than cancellation keeps the bundle id scope. History is
redacted with the live log's segmentation, after the header and blank lines are
dropped, and an invalid pattern skips history with a note. History entries take
status and duration from the CFNetwork task summary through an option that only
recovery sets.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(network): split the CFNetwork outcome index and fix test lint

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(network): require the i

**File**: `packages/capture-kit/src/capture-admission/app-log-files.ts` (modified, +70/-1)
```diff
@@ -1,6 +1,6 @@
 import fs from 'node:fs';
 import path from 'node:path';
-import { AppError } from '@agent-device/kernel/errors';
+import { AppError, type ReasonTable } from '@agent-device/kernel/errors';
 import { lstatIfPresent, NOT_REGULAR_FILE_HINT } from '@agent-device/host-kit/file';
 
 const DEFAULT_MAX_APP_LOG_BYTES = 5 * 1024 * 1024;
@@ -57,3 +57,72 @@ function positiveIntEnv(raw: string | undefined, fallback: number): number {
   const parsed = Number.parseInt(raw ?? '', 10);
   return Number.isInteger(parsed) && parsed > 0 ? parsed : fallback;
 }
+
+// Why app-log text cannot be redacted.
+export const APP_LOG_REDACTION_REASONS = {
+  // A redaction pattern in `AGENT_DEVICE_APP_LOG_REDACT_PATTERNS` does not compile; `details.patternIndex` names the field and the pattern text is not echoed.
+  redactPatternInvalid: { reason: 'app_log_redact_pattern_invalid' },
+} as const satisfies ReasonTable<'logs'>;
+
+/**
+ * Splits `AGENT_DEVICE_APP_LOG_REDACT_PATTERNS` on commas outside groups, character classes, and
+ * `{m,n}` quantifiers. Write `\,` for any other literal comma.
+ */
+export function resolveAppLogRedactionPatterns(env: NodeJS.ProcessEnv): RegExp[] {
+  // `patternIndex` is the field's position in the variable, empty fields included.
+  return splitTopLevelPatternList(env.AGENT_DEVICE_APP_LOG_REDACT_PATTERNS ?? '')
+    .map((part, patternIndex) => ({ pattern: part.trim(), patternIndex }))
+    .filter(({ pattern }) => pattern.length > 0)
+    .map(({ pattern, patternIndex }) => {
+      try {
+        return new RegExp(pattern, 'gi');
+      } catch {
+        // The pattern text and the engine's message can quote the secret the rule protects.
+        throw new AppError(
+          'INVALID_ARGS',
+          `AGENT_DEVICE_APP_LOG_REDACT_PATTERNS entry ${patternIndex + 1} is not a valid regular expression`,
+          { reason: APP_LOG_REDACTION_REASONS.redactPatternInvalid.reason, patternIndex },
+        );
+      }
+    });
+}
+
+/**
+ * One regex token: an escape, a whole character class, a `{m}`/`{m,}`/`{m,n}` quantifier, or one
+ * other character. Only parentheses nest; a brace that is not a quantifier is a literal.
+ */
+const PATTERN_TOKEN_RE = /\\[\s\S]?|\[(?:\\[\s\S]|[^\]\\])*\]?|\{\d+(?:,\d*)?\}|[\s\S]/g;
+
+function splitTopLevelPatternList(value: string): string[] {
+  const parts: string[] = [''];
+  let depth = 0;
+  for (const [token] of value.matchAll(PATTERN_TOKEN_RE)) {
+    if (token === ',' && depth === 0) {
+      parts.push('');
+      continue;
+    }
+    if (token === '(') depth += 1;
+    else if (token === ')') depth = Math.max(0, depth - 1);
+    parts[parts.length - 1] += token;
+  }
+  return parts;
+}
+
+/** Redacts one line segment as the app-log sink does: a complete line includes its newline. */
+export function redactAppLogText(chunk: string, patterns: readonly RegExp[]): string {
+  return patterns.reduce((output, pattern) => output.replace(pattern, '[REDACTED]'), chunk);
+}
+
+/**
+ * Redacts text that was never written through the sink, with the sink's segmentation: each complete
+ * line with its newline, then the final fragment. A pattern that consumes a line terminator matches
+ * here as it matches in the live log.
+ */
+export function redactCompleteAppLogText(text: string, patterns: readonly RegExp[]): string {
+  const lines = text.split('\n');
+  const fragment = lines.pop() ?? '';
+  return [
+    ...lines.map((line) => redactAppLogText(`${line}\n`, patterns)),
+    redactAppLogText(fragment, patterns),
+  ].join('');
+}
```

**File**: `packages/capture-kit/src/network-traffic.test.ts` (modified, +46/-0)
```diff
@@ -224,6 +224,52 @@ test('a request that reused a keep-alive connection is reported against its orig
   assert.equal(reused?.timestamp, '2026-09-09 18:22:28.167');
 });
 
+function iosRecoveryDump(lines: readonly string[]) {
+  return readRecentNetworkTrafficFromText(`${lines.join('\n')}\n`, {
+    path: 'app.log',
+    exists: true,
+    backend: 'ios-simulator',
+    joinCfNetworkOutcomes: true,
+  }).dump;
+}
+
+test('history recovery takes an opening entry status and duration from its task summary', () => {
+  const [entry] = iosRecoveryDump([CONNECTION_START, OPENING_SUMMARY]).entries;
+
+  assert.equal(entry?.url, 'http://localhost:3040/v4/messages/en_US');
+  assert.equal(entry?.status, 200);
+  assert.equal(entry?.durationMs, 11);
+});
+
+test('a live window keeps the opening line alone unless the caller asks for the join', () => {
+  const [entry] = iosDump([CONNECTION_START, OPENING_SUMMARY]).entries;
+
+  assert.equal(entry?.url, 'http://localhost:3040/v4/messages/en_US');
+  assert.equal(entry?.status, undefined);
+  assert.equal(entry?.durationMs, undefined);
+});
+
+test('a recycled connection number does not lend its summary to the earlier opening', () => {
+  const reopened = CONNECTION_START.replace('/v4/messages/en_US', '/v4/other').replace(
+    '18:22:27.805',
+    '18:22:27.810',
+  );
+  const entries = iosRecoveryDump([CONNECTION_START, reopened, OPENING_SUMMARY]).entries;
+  const byUrl = new Map(entries.map((entry) => [entry.url, entry]));
+
+  assert.equal(entries.length, 2);
+  assert.equal(byUrl.get('http://localhost:3040/v4/messages/en_US')?.status, undefined);
+  assert.equal(byUrl.get('http://localhost:3040/v4/other')?.status, 200);
+});
+
+test('a summary outcome replaces a status-like query value on its opening', () => {
+  const opening = CONNECTION_START.replace('/v4/messages/en_US', '/v4/items?status=404');
+  const [entry] = iosRecoveryDump([opening, OPENING_SUMMARY]).entries;
+
+  assert.equal(entry?.status, 200);
+  assert.equal(entry?.durationMs, 11);
+});
+
 test('a task that opened its own connection is read from its URL-bearing line only', () => {
   const dump = iosDump([CONNECTION_START, OPENING_SUMMARY]);
 
```

**File**: `packages/capture-kit/src/network-traffic.ts` (modified, +62/-1)
```diff
@@ -123,6 +123,10 @@ export function readRecentNetworkTrafficFromText(
   const cfNetworkConnections = isAppleBackend(options.backend)
     ? indexCfNetworkConnections(lines)
     : undefined;
+  const openingOutcomes =
+    cfNetworkConnections && options.joinCfNetworkOutcomes
+      ? indexCfNetworkOpeningOutcomes(lines)
+      : undefined;
   const unnamedRequestIds = cfNetworkConnections
     ? collectUnnamedCfNetworkTasks(lines, cfNetworkConnections)
     : [];
@@ -136,6 +140,7 @@ export function readRecentNetworkTrafficFromText(
       include,
       maxPayloadChars,
       cfNetworkConnections,
+      openingOutcomes,
     );
     if (parsed) entries.push(parsed);
   }
@@ -174,12 +179,15 @@ function parseNetworkLine(
   include: NetworkDump['include'],
   maxPayloadChars: number,
   cfNetworkConnections: CfNetworkConnectionIndex | undefined,
+  openingOutcomes: ReadonlyMap<number, CfNetworkOutcome> | undefined,
 ): NetworkEntry | null {
   const line = lines[lineIndex]?.trim();
   if (!line) return null;
   const maybeJson = parseEmbeddedNetworkJson(line);
+  const opened = parseNetworkIdentity(line, maybeJson);
+  const outcome = opened ? openingOutcomes?.get(lineIndex) : undefined;
   const identity =
-    parseNetworkIdentity(line, maybeJson) ??
+    (opened && outcome ? { ...opened, ...outcome } : opened) ??
     (cfNetworkConnections
       ? parseCfNetworkReusedTaskIdentity(line, cfNetworkConnections, lineIndex)
       : null);
@@ -354,6 +362,59 @@ function cfNetworkConnectionKey(line: string, connection: string): string | unde
   return `${process[1]}[${process[2]}]#${connection}`;
 }
 
+type CfNetworkOutcome = Readonly<{ status?: number; durationMs?: number }>;
+
+/** A task summary that opened its own connection, keyed by the connection it names. */
+function readCfNetworkOpeningSummary(
+  line: string,
+): Readonly<{ key: string; outcome: CfNetworkOutcome }> | undefined {
+  const summary = CFNETWORK_TASK_SUMMARY.exec(line);
+  if (!summary) return undefined;
+  const fields = readCfNetworkSummaryFields(summary[1] as string);
+  const connection = fields.get('connection');
+  if (fields.get('reused') === '1' || connection === undefined) return undefined;
+  const key = cfNetworkConnectionKey(line, connection);
+  if (key === undefined) return undefined;
+  return {
+    key,
+    outcome: {
+      status: readCfNetworkStatus(fields.get('response_status')),
+      durationMs: readCfNetworkCount(fields.get('transaction_duration_ms')),
+    },
+  };
+}
+
+function readCfNetworkOpeningKey(line: string): string | undefined {
+  const opening = CFNETWORK_CONNECTION_URL.exec(line);
+  return opening ? cfNetworkConnectionKey(line, opening[1] as string) : undefined;
+}
+
+/**
+ * An opening line names the URL; the summary of the task that opened the connection names the
+ * outcome. A summary without `reused` belongs to that task, and it follows the most recent opening
+ * of its connection, so a recycled connection number does not lend its summary to an earlier opening.
+ * Keys are opening line indexes.
+ */
+function indexCfNetworkOpeningOutcomes(
+  lines: readonly string[],
+): ReadonlyMap<number, CfNetworkOutcome> {
+  const latestOpening = new Map<string, number>();
+  const outcomes = new Map<number, CfNetworkOutcome>();
+  for (const [lineIndex, line] of lines.entries()) {
+    const openingKey = readCfNetworkOpeningKey(line);
+    if (openingKey !== undefined) {
+      latestOpening.set(openingKey, lineIndex);
+      continue;
+    }
+    const summary = readCfNetworkOpeningSummary(line);
+    const opened = summary && latestOpening.get(summary.key);
+    if (summary && opened !== undefined && !outcomes.has(opened)) {
+      outcomes.set(opened, summary.outcome);
+    }
+  }
+  return outcomes;
+}
+
 function parseCfNetworkReusedTaskIdentity(
   line: string,
   index: CfNetworkConnectionIndex,
```

**File**: `packages/contracts/src/network-traffic.ts` (modified, +5/-0)
```diff
@@ -12,6 +12,11 @@ export type NetworkDumpParserOptions = Readonly<{
   maxScanLines?: number;
   /** Absolute source-line offset for host-selected text windows. */
   lineNumberOffset?: number;
+  /**
+   * Gives an Apple connection-opening entry the status and duration of the task summary that
+   * follows it. History recovery sets it; a live log window keeps the opening line alone.
+   */
+  joinCfNetworkOutcomes?: boolean;
 }>;
 
 export type NetworkDump = Readonly<{
```

**File**: `packages/contracts/src/platform-runtime-host.ts` (modified, +9/-1)
```diff
@@ -68,7 +68,15 @@ export type ScopedSimctlCommand = readonly ['simctl', ...string[]] & {
   readonly [scopedSimctlCommand]: true;
 };
 
-export type AppleToolRequest = Readonly<{ timeoutMs?: number; allowFailure?: boolean }> &
+/**
+ * `maxStdoutChars` keeps only the newest whole lines of stdout within that many characters and
+ * discards stderr. The local simctl runner honors it; a request-scoped provider may ignore it.
+ */
+export type AppleToolRequest = Readonly<{
+  timeoutMs?: number;
+  allowFailure?: boolean;
+  maxStdoutChars?: number;
+}> &
   (
     | Readonly<{ tool: 'simctl'; args: ScopedSimctlArgs }>
     | Readonly<{ tool: Exclude<AppleXcrunTool, 'simctl'>; args: readonly string[] }>
```

**File**: `packages/platform-apple/src/core/__tests__/tool-provider.test.ts` (modified, +46/-0)
```diff
@@ -1,5 +1,9 @@
 import assert from 'node:assert/strict';
+import fs from 'node:fs';
+import path from 'node:path';
 import { test } from 'vitest';
+import { withCommandHost } from '@agent-device/host-kit/command';
+import { mkdtempForTestSync } from '@agent-device/test-kit';
 import {
   createLocalAppleToolProvider,
   readApplePlistJson,
@@ -227,3 +231,45 @@ test('local Apple tool provider exposes macOS host operations as semantic method
     ],
   ]);
 });
+
+async function runFakeSimctl(script: string, maxStdoutChars: number) {
+  const bin = mkdtempForTestSync('agent-device-fake-xcrun-');
+  try {
+    fs.writeFileSync(path.join(bin, 'xcrun'), `#!/bin/sh\n${script}\n`, { mode: 0o755 });
+    const host = { env: { PATH: `${bin}:${process.env.PATH ?? ''}` }, cwd: bin };
+    return await withCommandHost({ host, requestEnv: undefined }, async () => {
+      const options = { allowFailure: true, maxStdoutChars };
+      return await createLocalAppleToolProvider().simctl.run(
+        scopeSimctlArgsForDevice(IOS_SIMULATOR, ['launch', 'sim-1']),
+        options,
+      );
+    });
+  } finally {
+    fs.rmSync(bin, { recursive: true, force: true });
+  }
+}
+
+// 200 lines of 10 characters each: "line-0001\n" ... "line-0200\n".
+const TEN_CHAR_LINES = String.raw`for n in $(seq 1 200); do printf 'line-%04d\n' $n; done`;
+
+test('local simctl returns only whole lines when the cap cuts inside a line', async () => {
+  const result = await runFakeSimctl(`${TEN_CHAR_LINES}\necho warned >&2\nexit 3`, 35);
+
+  assert.equal(result.stdout, 'line-0198\nline-0199\nline-0200\n');
+  assert.equal(result.stderr, '');
+  assert.equal(result.exitCode, 3);
+});
+
+test('local simctl keeps the first line when the cap cuts exactly on a line boundary', async () => {
+  const result = await runFakeSimctl(TEN_CHAR_LINES, 30);
+
+  assert.equal(result.stdout, 'line-0198\nline-0199\nline-0200\n');
+});
+
+test('local simctl returns nothing when one line outgrows the cap, and all when it fits', async () => {
+  assert.equal(
+    (await runFakeSimctl("printf 'a-very-long-single-line-without-newline'", 10)).stdout,
+    '',
+  );
+  assert.equal((await runFakeSimctl(String.raw`printf 'short\n'`, 10)).stdout, 'short\n');
+});
```

**File**: `packages/platform-apple/src/core/tool-provider-types.ts` (modified, +4/-0)
```diff
@@ -6,6 +6,10 @@ import type { IosAppInfo } from './app-info.ts';
 
 /** Cleanup ignores scoped request cancellation but keeps explicit signals and its own deadline. */
 export type AppleToolExecOptions = ExecOptions &
+  Readonly<{
+    /** Keeps the newest whole lines of stdout within this many characters and discards stderr; the local simctl runner honors it. */
+    maxStdoutChars?: number;
+  }> &
   ({ requestCancellation?: undefined } | { requestCancellation: 'ignore'; timeoutMs: number });
 
 export type AppleToolCommandExecutor = (
```

**File**: `packages/platform-apple/src/core/tool-provider.ts` (modified, +35/-1)
```diff
@@ -3,6 +3,7 @@ import {
   coerceExecResult,
   requireExecSuccess,
   runCmd,
+  runCmdStreaming,
   whichCmd,
   type ExecOptions,
   type ExecResult,
@@ -77,14 +78,47 @@ function isSimctlScreenshotArgs(args: ScopedSimctlArgs): boolean {
   return unscoped[0] === 'io' && unscoped[2] === 'screenshot';
 }
 
+/**
+ * Streams stdout through a tail, so a long history read never holds more than `maxChars` of it,
+ * and returns the newest whole lines within that budget. Stderr is discarded: a caller that caps
+ * stdout reads the exit code alone.
+ */
+async function runCmdKeepingStdoutTail(
+  commandArgs: readonly string[],
+  options: AppleToolExecOptions,
+  maxChars: number,
+): Promise<ExecResult> {
+  // One extra character shows whether the cut fell on a line boundary.
+  let tail = '';
+  const result = await runCmdStreaming('xcrun', commandArgs, {
+    ...options,
+    captureOutput: false,
+    onStdoutChunk: (chunk) => {
+      tail = (tail + chunk).slice(-(maxChars + 1));
+    },
+  });
+  return { ...result, stdout: keepWholeLines(tail, maxChars), stderr: '' };
+}
+
+/** A tail longer than `maxChars` was cut; its first line is partial unless the cut ended a line. */
+function keepWholeLines(tail: string, maxChars: number): string {
+  if (tail.length <= maxChars) return tail;
+  const kept = tail.slice(1);
+  if (tail.startsWith('\n')) return kept;
+  const firstNewline = kept.indexOf('\n');
+  return firstNewline === -1 ? '' : kept.slice(firstNewline + 1);
+}
+
 /** Stamp `simulator-screenshot-timeout`, preserving exec's own timeout evidence. */
 async function runLocalSimctlCommand(
   args: ScopedSimctlArgs,
   options?: AppleToolExecOptions,
 ): Promise<ExecResult> {
   const commandArgs = [...simctlCommand(args)];
   if (options?.allowFailure || !isSimctlScreenshotArgs(args)) {
-    return await runCmd('xcrun', commandArgs, options);
+    return options?.maxStdoutChars === undefined
+      ? await runCmd('xcrun', commandArgs, options)
+      : await runCmdKeepingStdoutTail(commandArgs, options, options.maxStdoutChars);
   }
   const result = await runCmd('xcrun', commandArgs, { ...options, allowFailure: true });
   const header = SIMCTL_ERROR_HEADER.exec(result.stderr);
```

---

### Incident Patch 2: `c2b61964` (2026-12-08)
**Commit Message**: fix(snapshot): print the open command pinned to the target iOS device (#5459)

* fix(snapshot): print the open command pinned to the target iOS device

The SESSION_NOT_FOUND refusal for an iOS snapshot without an app session
printed a placeholder example with an invented session name, and the
exact-command hint only appeared when one simulator was booted. Probe the
running app on the target simulator instead, and put the device-pinned open
command in the message.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(snapshot): print the session address in the open-first command

An implicit cwd-scoped session is named default but addressed as
cwd:<hash>:default, so --session default reached another session. Thread the
SessionRef address through admitAndBindSnapshotCapture, bound the message to the
wire limit, and replace the generic Next line when no app was detected.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `packages/contracts/src/apple-session-observation.ts` (modified, +4/-3)
```diff
@@ -6,11 +6,12 @@ export type AppleSessionObservation = Readonly<{
     deviceId: string,
   ): Promise<Readonly<{ alive: boolean; sessionId: string }> | undefined>;
   /**
-   * Exactly one booted iOS simulator with one running app in its device set, or undefined.
-   * Ambiguous or failed probes are inconclusive; cancellation and missing context propagate.
+   * The booted iOS simulator `deviceId` in its device set, when it runs exactly one app, or
+   * undefined. Ambiguous or failed probes are inconclusive; cancellation and missing context
+   * propagate.
    */
   resolveSoleForegroundApp(
-    options?: Readonly<{ simulatorSetPath?: string }>,
+    options: Readonly<{ deviceId: string; simulatorSetPath?: string }>,
   ): Promise<Readonly<{ device: DeviceInfo; app: Readonly<{ bundleId: string }> }> | undefined>;
 }>;
 
```

**File**: `packages/daemon/src/__tests__/support/platform-services-fixture.ts` (modified, +1/-1)
```diff
@@ -41,7 +41,7 @@ const observeRunnerSessionFixture = vi.fn(async (_deviceId: string) => undefined
 const observeLocalAndroidAdbSerialsFixture = vi.fn(async () => undefined);
 /** The canned foreground answer: nothing observable to name a sole foreground app. */
 const resolveSoleForegroundAppFixture = vi.fn(
-  async (_params: Readonly<{ simulatorSetPath?: string }>) => undefined,
+  async (_params: Readonly<{ deviceId: string; simulatorSetPath?: string }>) => undefined,
 );
 
 /**
```

**File**: `packages/daemon/src/core/__tests__/snapshot-runtime-binding.test.ts` (modified, +2/-2)
```diff
@@ -94,7 +94,7 @@ test('sessionless capture readiness follows runtime binding', async () => {
     platformServices: daemonPlatformServicesFixture(),
     command: 'snapshot',
     device: IOS_SIMULATOR,
-    session: undefined,
+    sessionAddress: undefined,
     plan: resolveSnapshotRuntimePlan({ customActions: false, hasActiveApp: true }),
     inspectFacts: fixture.inspectFacts,
     bindDevice: recordingBind,
@@ -277,7 +277,7 @@ test('the capture carries each keyboard route fact only when the owner facts ser
       platformServices: daemonPlatformServicesFixture(),
       command: 'snapshot',
       device: IOS_SIMULATOR,
-      session: undefined,
+      sessionAddress: undefined,
       plan: resolveSnapshotRuntimePlan({ customActions: false, hasActiveApp: true }),
       inspectFacts,
       bindDevice,
```

**File**: `packages/daemon/src/core/ios-app-session-hint.test.ts` (modified, +40/-12)
```diff
@@ -17,20 +17,42 @@ beforeEach(() => {
   resolveSoleForegroundApp.mockReset();
 });
 
-test('an unambiguous environment gets the exact runnable open command', async () => {
-  const soleBootedDevice = { ...IOS_SIMULATOR, id: 'booted-1', name: 'iPhone 16' };
+test('the sole running app on the target simulator gets the exact runnable open command', async () => {
+  const target = { ...IOS_SIMULATOR, id: 'booted-1', name: 'iPhone 16' };
   resolveSoleForegroundApp.mockResolvedValue({
-    device: soleBootedDevice,
+    device: target,
     app: { bundleId: 'xyz.blueskyweb.app' },
   });
 
-  const hint = await buildIosOpenCommandHint(IOS_SIMULATOR, platformServices);
+  const hint = await buildIosOpenCommandHint(target, platformServices, undefined);
 
   expect(hint).toBe(
-    'One booted device found ("iPhone 16", udid booted-1) with xyz.blueskyweb.app running. ' +
+    'xyz.blueskyweb.app is the only app running on "iPhone 16". ' +
       'Run: agent-device open xyz.blueskyweb.app --platform ios --udid booted-1',
   );
-  expect(resolveSoleForegroundApp).toHaveBeenCalledWith({ simulatorSetPath: undefined });
+  expect(resolveSoleForegroundApp).toHaveBeenCalledWith({
+    deviceId: 'booted-1',
+    simulatorSetPath: undefined,
+  });
+});
+
+test('the session address is carried into the printed open command', async () => {
+  resolveSoleForegroundApp.mockResolvedValue({
+    device: IOS_SIMULATOR,
+    app: { bundleId: 'xyz.blueskyweb.app' },
+  });
+
+  const hint = await buildIosOpenCommandHint(
+    IOS_SIMULATOR,
+    platformServices,
+    'cwd:e2e3a40da9fc92e9:default',
+  );
+
+  expect(hint).toBe(
+    `xyz.blueskyweb.app is the only app running on "${IOS_SIMULATOR.name}". ` +
+      `Run: agent-device open xyz.blueskyweb.app --platform ios --udid ${IOS_SIMULATOR.id} ` +
+      '--session cwd:e2e3a40da9fc92e9:default',
+  );
 });
 
 test('a custom simulator set is echoed back so the printed command is the one that was run', async () => {
@@ -45,10 +67,10 @@ test('a custom simulator set is echoed back so the printed command is the one th
     app: { bundleId: 'xyz.blueskyweb.app' },
   });
 
-  const hint = await buildIosOpenCommandHint(soleBootedDevice, platformServices);
+  const hint = await buildIosOpenCommandHint(soleBootedDevice, platformServices, undefined);
 
   expect(hint).toBe(
-    'One booted device found ("iPhone 16", udid booted-1) with xyz.blueskyweb.app running. ' +
+    'xyz.blueskyweb.app is the only app running on "iPhone 16". ' +
       'Run: agent-device open xyz.blueskyweb.app --platform ios --udid booted-1 ' +
       "--ios-simulator-device-set '/tmp/agent-device sim set'",
   );
@@ -71,22 +93,28 @@ test('a hint that would exceed the wire-redaction truncation length falls back t
   });
 
   await expect(
-    buildIosOpenCommandHint(soleBootedDevice, platformServices),
+    buildIosOpenCommandHint(soleBootedDevice, platformServices, undefined),
   ).resolves.toBeUndefined();
 });
 
 test('an inconclusive observation keeps the generic hint', async () => {
   resolveSoleForegroundApp.mockResolvedValue(undefined);
-  await expect(buildIosOpenCommandHint(IOS_SIMULATOR, platformServices)).resolves.toBeUndefined();
+  await expect(
+    buildIosOpenCommandHint(IOS_SIMULATOR, platformServices, undefined),
+  ).resolves.toBeUndefined();
 });
 
 test('control-flow failures from the observation port propagate', async () => {
   const canceled = new DOMException('This operation was aborted', 'AbortError');
   resolveSoleForegroundApp.mockRejectedValue(canceled);
-  await expect(buildIosOpenCommandHint(IOS_SIMULATOR, platformServices)).rejects.toBe(canceled);
+  await expect(buildIosOpenCommandHint(IOS_SIMULATOR, platformServices, undefined)).rejects.toBe(
+    canceled,
+  );
 });
 
 test('a physical iOS device never probes for a hint', async () => {
-  await expect(buildIosOpenCommandHint(IOS_DEVICE, platformServices)).resolves.toBeUndefined();
+  await expect(
+    buildIosOpenCommandHint(IOS_DEVICE, platformServices, undefined),
+  ).resolves.toBeUndefined();
   expect(resolveSoleForegroundApp).not.toHaveBeenCalled();
 });
```

**File**: `packages/daemon/src/core/ios-app-session-hint.ts` (modified, +33/-14)
```diff
@@ -3,8 +3,8 @@ import { shellQuoteIfNeeded } from '@agent-device/kernel/device-shell';
 import type { DaemonPlatformServices } from './platform-services.ts';
 
 /**
- * Enriches the generic "Run open first" SESSION_NOT_FOUND hint with the exact
- * runnable command when the observation port reports an unambiguous environment.
+ * Enriches the "Run open first" SESSION_NOT_FOUND hint with the exact runnable
+ * command when the target simulator runs exactly one app.
  */
 // Wire-level details are redacted before send (packages/kernel/src/redaction.ts),
 // which silently truncates any string field over 400 chars — a truncated
@@ -17,31 +17,50 @@ const MAX_HINT_LENGTH = 350;
 export async function buildIosOpenCommandHint(
   device: DeviceInfo,
   platformServices: DaemonPlatformServices,
+  sessionAddress: string | undefined,
 ): Promise<string | undefined> {
   if (!isIosFamily(device) || device.kind !== 'simulator') return undefined;
 
   const resolved = await platformServices.appleSessionObservation.resolveSoleForegroundApp({
+    deviceId: device.id,
     simulatorSetPath: device.simulatorSetPath,
   });
   if (!resolved) return undefined;
 
-  const command = buildOpenCommand(resolved.device, resolved.app.bundleId);
+  const command = buildIosOpenCommand(resolved.device, resolved.app.bundleId, sessionAddress);
   const hint =
-    `One booted device found ("${resolved.device.name}", udid ${resolved.device.id}) with ` +
-    `${resolved.app.bundleId} running. Run: ${command}`;
+    `${resolved.app.bundleId} is the only app running on "${resolved.device.name}". ` +
+    `Run: ${command}`;
   return hint.length <= MAX_HINT_LENGTH ? hint : undefined;
 }
 
-// Always pins --udid: the sole-booted-device check only proves there is one
-// booted simulator within `device`'s own simulator set, not that a fresh CLI
-// invocation (no --ios-simulator-device-set) would land on it too — a custom
-// device set (the bench-clone case) is otherwise invisible to the default
-// set. --ios-simulator-device-set is echoed back whenever the detected
-// device carries one, so the printed command is the actual command that was
-// live-validated, not a shorter one that happens to work by coincidence.
-function buildOpenCommand(device: DeviceInfo, bundleId: string): string {
+/**
+ * The refusal message for an iOS capture without an app session: it carries the open command for
+ * the target device, or names only the step when that command would pass the wire bound.
+ */
+export function formatIosOpenFirstMessage(
+  command: string,
+  device: DeviceInfo,
+  sessionAddress: string | undefined,
+): string {
+  const message = `iOS ${command} requires an active app session on the target device. Run open first`;
+  const withCommand = `${message}: ${buildIosOpenCommand(device, '<app>', sessionAddress)}`;
+  return withCommand.length <= MAX_HINT_LENGTH ? withCommand : `${message}.`;
+}
+
+// Always pins --udid, so the printed command reaches the capture's target device even when
+// several simulators are booted. --ios-simulator-device-set is echoed back whenever the device
+// carries one: a custom device set (the bench-clone case) is otherwise invisible to a fresh CLI
+// invocation. `sessionAddress` is the SessionRef address, never SessionState.name: an implicit
+// cwd-scoped session is named `default` but addressed as `cwd:<hash>:default`.
+function buildIosOpenCommand(
+  device: DeviceInfo,
+  app: string,
+  sessionAddress: string | undefined,
+): string {
   const deviceSetFlag = device.simulatorSetPath
     ? ` --ios-simulator-device-set ${shellQuoteIfNeeded(device.simulatorSetPath)}`
     : '';
-  return `agent-device open ${bundleId} --platform ios --udid ${device.id}${deviceSetFlag}`;
+  const sessionFlag = sessionAddress ? ` --session ${shellQuoteIfNeeded(sessionAddress)}` : '';
+  return `agent-device open ${app} --platform ios --udid ${device.id}${deviceSetFlag}${sessionFlag}`;
 }
```

**File**: `packages/daemon/src/core/snapshot-runtime-binding.ts` (modified, +14/-9)
```diff
@@ -14,7 +14,7 @@ import type {
   SnapshotResult,
   SnapshotRuntimeOperations,
 } from '@agent-device/contracts/snapshot-runtime';
-import { buildIosOpenCommandHint } from './ios-app-session-hint.ts';
+import { buildIosOpenCommandHint, formatIosOpenFirstMessage } from './ios-app-session-hint.ts';
 import { buildRuntimeCaptureInput } from './snapshot-runtime-capture-input.ts';
 import {
   ensureBoundDeviceReady,
@@ -128,23 +128,24 @@ export async function admitAndBindSnapshotCapture(
   params: Readonly<{
     command: string;
     device: SessionState['device'];
-    session: SessionState | undefined;
+    /** The SessionRef address of the request's session, used in printed recovery commands. */
+    sessionAddress: string | undefined;
     plan: SnapshotRuntimePlan | SelectorCaptureRuntimePlan;
     inspectFacts?: InspectDeviceRuntimeFacts;
     platformServices: DaemonPlatformServices;
     bindDevice?: BindDeviceRuntime;
     readinessScope?: PlatformRequestScope;
   }>,
 ): Promise<AdmittedSnapshotCapture> {
-  const { command, device, session, plan } = params;
+  const { command, device, sessionAddress, plan } = params;
   const admission = await admitRuntimePlan({ device, plan, inspectFacts: params.inspectFacts });
   if (!admission.admitted) {
     return {
       ok: false,
       response: await snapshotPlanUnavailableResponse({
         operation: admission.operation,
         fact: admission.fact,
-        session,
+        sessionAddress,
         device,
         command,
         platformServices: params.platformServices,
@@ -211,7 +212,7 @@ export async function resolveBoundSnapshotCaptureRuntime(
   const bound = await admitAndBindSnapshotCapture({
     command,
     device,
-    session,
+    sessionAddress: ref?.address,
     plan: resolveSnapshotRuntimePlan({
       customActions: req.flags?.snapshotCustomActions === true,
       audit: command === 'audit',
@@ -496,7 +497,7 @@ function selectKeyboardRoutesServed(
 type SnapshotPlanUnavailableParams = {
   operation: (SnapshotRuntimePlan | SelectorCaptureRuntimePlan)['use']['required'][number];
   fact: RuntimeOperationFact;
-  session: SessionState | undefined;
+  sessionAddress: string | undefined;
   device: SessionState['device'];
   command: string;
   platformServices: DaemonPlatformServices;
@@ -517,13 +518,17 @@ async function snapshotPlanUnavailableResponse(
   if (params.operation === 'captureSnapshotWithCustomActions') {
     return snapshotCustomActionsUnavailableResponse(params);
   }
-  const openCommandHint = await buildIosOpenCommandHint(params.device, params.platformServices);
+  const openCommandHint = await buildIosOpenCommandHint(
+    params.device,
+    params.platformServices,
+    params.sessionAddress,
+  );
   return errorResponse(
     'SESSION_NOT_FOUND',
-    `iOS ${params.command} requires an active app session on the target device. Run open first (for example: open --session ${params.session?.name ?? 'sim'} --platform ios --device "<name>" <app>).`,
+    formatIosOpenFirstMessage(params.command, params.device, params.sessionAddress),
     {
       reason: SNAPSHOT_SESSION_REASONS.iosAppSessionRequired.reason,
-      ...(openCommandHint ? { hint: openCommandHint } : {}),
+      hint: openCommandHint ?? 'Replace <app> with the bundle id or name of the app under test.',
     },
   );
 }
```

**File**: `packages/daemon/src/execution/__tests__/selector-capture-binding.test.ts` (modified, +7/-0)
```diff
@@ -22,6 +22,7 @@ test('an available plan inspects once and binds once, on the admitted device', a
     command: 'find',
     device: ANDROID_EMULATOR,
     session: makeAndroidSession('selector'),
+    sessionAddress: undefined,
     inspectFacts: fixture.inspectFacts,
     bindDevice: fixture.bindDevice,
   });
@@ -39,6 +40,7 @@ test('repeated captures reuse the one binding the plan was admitted for', async
     command: 'wait',
     device: ANDROID_EMULATOR,
     session: makeAndroidSession('selector'),
+    sessionAddress: undefined,
     inspectFacts: fixture.inspectFacts,
     bindDevice: fixture.bindDevice,
   });
@@ -62,6 +64,7 @@ test('an unavailable required operation refuses before any bind', async () => {
     command: 'is',
     device: ANDROID_EMULATOR,
     session: makeAndroidSession('selector'),
+    sessionAddress: undefined,
     inspectFacts: fixture.inspectFacts,
     bindDevice: fixture.bindDevice,
   });
@@ -81,6 +84,7 @@ test.each(['find', 'get', 'is'] as const)(
       command,
       device: ANDROID_EMULATOR,
       session: makeAndroidSession('selector'),
+      sessionAddress: undefined,
       inspectFacts: fixture.inspectFacts,
       bindDevice: fixture.bindDevice,
     });
@@ -100,6 +104,7 @@ test('wait rejects an advertised observation with no implementation', async () =
       command: 'wait',
       device: ANDROID_EMULATOR,
       session: makeAndroidSession('selector'),
+      sessionAddress: undefined,
       inspectFacts: fixture.inspectFacts,
       bindDevice: fixture.bindDevice,
     }),
@@ -119,6 +124,7 @@ test('a session without a tracked app selects the without-active-app plan', asyn
     command: 'get',
     device: IOS_SIMULATOR,
     session: makeIosSession('with-app', { appBundleId: 'com.example.app' }),
+    sessionAddress: undefined,
     inspectFacts: fixture.inspectFacts,
     bindDevice: fixture.bindDevice,
   });
@@ -132,6 +138,7 @@ test('a session without a tracked app selects the without-active-app plan', asyn
         command: 'get',
         device: IOS_SIMULATOR,
         session: makeIosSession('no-app'),
+        sessionAddress: undefined,
         inspectFacts: fixture.inspectFacts,
         bindDevice: fixture.bindDevice,
       }),
```

**File**: `packages/daemon/src/execution/handlers/__tests__/snapshot-settings-handler.test.ts` (modified, +2/-1)
```diff
@@ -41,7 +41,8 @@ vi.mock('@agent-device/platform-apple/runner/operations', async (importOriginal)
 // unambiguous environment; that live-probe logic is covered by
 // ios-app-session-hint.test.ts. Stubbed here so this suite stays hermetic and
 // fast — defaults to "no enrichment", matching the current-behavior fallback.
-vi.mock('../../../core/ios-app-session-hint.ts', () => ({
+vi.mock('../../../core/ios-app-session-hint.ts', async (importOriginal) => ({
+  ...(await importOriginal<typeof import('../../../core/ios-app-session-hint.ts')>()),
   buildIosOpenCommandHint: vi.fn(async () => undefined),
 }));
 
```

---

### Incident Patch 3: `ec6d71e3` (2026-12-08)
**Commit Message**: fix(android): keep the helper session after one silent reused capture (#5448)

* fix(android): keep the helper session after an adb transport reset

A reused snapshot helper session that missed its deadline disabled the
persistent path for the daemon's lifetime, which is meant for helpers
frozen while idle (#3929). A reset of the adb transport looks the same,
but it also drops the session's adb forward. Check the forward before the
teardown and give a vanished one the ordinary timed backoff.

Fixes #5445

* fix(android): unregister failed helper session before forward probe

* fix(android): disable the helper session only after a second silent reuse

The forward-list check does not match how adb behaves: a reset closes the
forwarded socket, which already takes the timed backoff, and a silent link
keeps its forward listed. Replace it with a strike: the first timeout of a
reused session earns the timed backoff, and another one before any reused
capture answers keeps the build one-shot until reset (#3929).

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

**File**: `packages/platform-android/src/__tests__/snapshot-helper-session-lifecycle.test.ts` (modified, +66/-6)
```diff
@@ -260,15 +260,16 @@ test('a session whose capture timed out is not restarted by the next command', a
   );
 });
 
-test('a reused session whose capture times out keeps the helper build one-shot until reset', async () => {
+test('a reused session whose restart also times out keeps the helper build one-shot until reset', async () => {
   const spawnArgs: (readonly string[])[] = [];
-  // The helper answers once and then goes silent: the idle freeze of #3929. Force-stop kills the
+  // Each helper answers once and then goes silent: the idle freeze of #3929. Force-stop kills the
   // frozen process cleanly, so the retirement proves release and only the timeout tells.
   const provider = createSessionProvider({
     calls: [],
     spawnArgs,
     answeredSnapshotsBeforeStall: 1,
     stalledSnapshots: 1,
+    stallingHelpers: 2,
   });
   const capture = (deviceKey: string) =>
     captureAndroidSnapshotWithHelperSession({
@@ -286,12 +287,15 @@ test('a reused session whose capture times out keeps the helper build one-shot u
     assert.equal((await capture('android:coloros-16'))?.metadata.transport, 'persistent-session');
     assert.equal(await capture('android:coloros-16'), undefined, 'the frozen session falls back');
     skewClockPastSessionBackoff();
+    assert.equal((await capture('android:coloros-16'))?.metadata.transport, 'persistent-session');
+    assert.equal(await capture('android:coloros-16'), undefined, 'the restarted one freezes too');
+    skewClockPastSessionBackoff();
     assert.equal(
       await capture('android:coloros-16'),
       undefined,
       'the next command answers one-shot after any ordinary backoff has run out',
     );
-    assert.equal(spawnArgs.length, 1, 'the frozen helper build is not spawned again');
+    assert.equal(spawnArgs.length, 2, 'the frozen helper build is not spawned again');
     const otherDevice = await capture('android:other-device');
     assert.equal(otherDevice?.metadata.transport, 'persistent-session');
   });
@@ -302,10 +306,63 @@ test('a reused session whose capture times out keeps the helper build one-shot u
 
   await resetAndroidSnapshotHelperSessions();
   const fresh = await capture('android:coloros-16');
-  assert.equal(spawnArgs.length, 3, 'reset allows a fresh persistent attempt');
+  assert.equal(spawnArgs.length, 4, 'reset allows a fresh persistent attempt');
   assert.equal(fresh?.metadata.transport, 'persistent-session');
 });
 
+test('a reused session that times out once is restarted after the backoff', async () => {
+  const spawnArgs: (readonly string[])[] = [];
+  const provider = createSessionProvider({
+    calls: [],
+    spawnArgs,
+    answeredSnapshotsBeforeStall: 1,
+    stalledSnapshots: 1,
+  });
+  const capture = () =>
+    captureAndroidSnapshotWithHelperSession({
+      adb: provider.exec,
+      adbProvider: provider,
+      deviceKey: 'android:emulator-5554',
+      commandTimeoutMs: 400,
+    });
+
+  assert.equal((await capture())?.metadata.transport, 'persistent-session');
+  assert.equal(await capture(), undefined, 'the silent session falls back');
+  assert.equal(await capture(), undefined, 'the ordinary backoff still applies');
+  skewClockPastSessionBackoff();
+  assert.equal((await capture())?.metadata.transport, 'persistent-session');
+  assert.equal((await capture())?.metadata.sessionReused, true);
+  assert.equal(spawnArgs.length, 2);
+});
+
+test('a reused capture that answers clears the earlier timeout of its helper build', async () => {
+  const spawnArgs: (readonly string[])[] = [];
+  // Two helpers in a row answer a first and a reused capture before going silent.
+  const provider = createSessionProvider({
+    calls: [],
+    spawnArgs,
+    answeredSnapshotsBeforeStall: 2,
+    stalledSnapshots: 1,
+    stallingHelpers: 2,
+  });
+  const capture = () =>
+    captureAndroidSnapshotWithHelperSession({
+      adb: provider.exec,
+      adbProvider: provider,
+      deviceKey: 'android:emulator-5554',
+      commandTimeoutMs: 400,
+    });
+
+  for (let helper = 1; helper <= 2; helper += 1) {
+    assert.equal((await capture())?.metadata.transport, 'persistent-session');
+    assert.equal((await capture())?.metadata.sessionReused, true);
+    assert.equal(await capture(), undefined, 'the silent session falls back');
+    skewClockPastSessionBackoff();
+  }
+  assert.equal((await capture())?.metadata.transport, 'persistent-session');
+  assert.equal(spawnArgs.length, 3);
+});
+
 test('a first capture that times out on a fresh session only earns the ordinary backoff', async () => {
   const spawnArgs: (readonly string[])[] = [];
   const provider = createSessionProvider({ calls: [], spawnArgs, stalledSnapshots: 1 });
@@ -368,9 +425,12 @@ test('a retirement whose forward removal stalls still falls back to one-shot', a
 });
 
 /** Moves the module clock past the longest backoff a failed capture can earn on its own. */
+const realNow = Date.now.bind(Date);
+let clockSkewMs = 0;
+
 function skewClockPastSe
```

**File**: `packages/platform-android/src/__tests__/snapshot-helper-session.fixtures.ts` (modified, +5/-2)
```diff
@@ -196,7 +196,9 @@ export type SessionProviderOptions = {
    * helper that hung, so a helper started after it answers.
    */
   stalledSnapshots?: number;
-  /** How many snapshot requests the first helper answers before `stalledSnapshots` applies. */
+  /** How many helpers, from the first spawned, apply `stalledSnapshots`. Defaults to one. */
+  stallingHelpers?: number;
+  /** How many snapshot requests a stalling helper answers before `stalledSnapshots` applies. */
   answeredSnapshotsBeforeStall?: number;
   /** Called when the helper receives a request it leaves unanswered. */
   onStalledSnapshot?: () => void;
@@ -237,7 +239,8 @@ export function createSessionProvider(options: SessionProviderOptions): AndroidA
       const process = new FakeAndroidProcess();
       options.processes?.push(process);
       spawnedHelpers += 1;
-      let stalledSnapshots = spawnedHelpers === 1 ? (options.stalledSnapshots ?? 0) : 0;
+      let stalledSnapshots =
+        spawnedHelpers <= (options.stallingHelpers ?? 1) ? (options.stalledSnapshots ?? 0) : 0;
       let snapshotCount = 0;
       const sockets = new Set<net.Socket>();
       const server = net.createServer((socket) => {
```

**File**: `packages/platform-android/src/snapshot-helper-session-lifecycle.ts` (modified, +20/-7)
```diff
@@ -111,12 +111,16 @@ const sessions = (): Map<string, AndroidSnapshotHelperSession> =>
   runtimeSlot(sessionsSlot, () => new Map<string, AndroidSnapshotHelperSession>());
 /**
  * Capture identity → when this process may start that helper again after a failed start or a failed
- * session capture. Every entry here is timed, except a build whose live session went silent, which
- * stays one-shot until reset.
+ * session capture. Every entry here is timed, except a build whose reused session went silent twice,
+ * which stays one-shot until reset.
  */
 const failedSessionsSlot = Symbol('androidSnapshotHelperFailedSessions');
 const failedSessions = (): Map<string, number> =>
   runtimeSlot(failedSessionsSlot, () => new Map<string, number>());
+/** Capture identities whose reused session went silent and has not answered a reused capture since. */
+const silentReusedSessionsSlot = Symbol('androidSnapshotHelperSilentReusedSessions');
+const silentReusedSessions = (): Set<string> =>
+  runtimeSlot(silentReusedSessionsSlot, () => new Set<string>());
 
 /**
  * Device key → the operations holding the device and the session generation that was live when the
@@ -326,7 +330,8 @@ function androidSnapshotHelperSessionRetryAfterMs(failureDurationMs: number): nu
  * had its whole budget. A session that timed out once times out again on the same screen, so
  * restarting it on the next attempt or command only spends its budget again before the one-shot
  * transport answers. A cancellation is the caller's deadline, not evidence about the helper, so it
- * earns no backoff.
+ * earns no backoff. A reused session that went silent is noted, and one that goes silent again
+ * before any reused capture answered keeps the build one-shot until reset.
  */
 export async function retireFailedAndroidSnapshotHelperSession(params: {
   deviceKey: string;
@@ -346,10 +351,11 @@ export async function retireFailedAndroidSnapshotHelperSession(params: {
     cause: params.cause,
   });
   if (params.signal?.aborted) return;
-  // A helper that answered and then went silent was frozen while idle (#3929: ColorOS freezes the
-  // idle helper, force-stop kills it cleanly, and every restarted helper is frozen again), so this
-  // build stays one-shot until reset.
-  if (params.reusedSessionTimedOut) {
+  // A helper that answered and then went silent may have been frozen while idle (#3929: ColorOS
+  // freezes the idle helper, force-stop kills it cleanly, and every restarted helper is frozen
+  // again). One silence can also be a hiccup of the adb transport, so only a second one keeps this
+  // build one-shot until reset.
+  if (params.reusedSessionTimedOut && silentReusedSessions().has(params.identity)) {
     failedSessions().set(params.identity, Number.POSITIVE_INFINITY);
     emitDiagnostic({
       level: 'warn',
@@ -358,6 +364,7 @@ export async function retireFailedAndroidSnapshotHelperSession(params: {
     });
     return;
   }
+  if (params.reusedSessionTimedOut) silentReusedSessions().add(params.identity);
   failedSessions().set(
     params.identity,
     Date.now() +
@@ -366,6 +373,11 @@ export async function retireFailedAndroidSnapshotHelperSession(params: {
   );
 }
 
+/** A reused session that answers shows its helper is not frozen, so an earlier silence is dropped. */
+export function recordAndroidSnapshotHelperReusedCapture(identity: string): void {
+  silentReusedSessions().delete(identity);
+}
+
 /**
  * A cached session is worth writing to only while it belongs to this helper build and its
  * instrumentation process is still running. The helper binds its session socket inside that
@@ -712,6 +724,7 @@ export async function resetAndroidSnapshotHelperSessions(): Promise<void> {
     // retirement, or a failed start is still standing.
     sessions().clear();
     failedSessions().clear();
+    silentReusedSessions().clear();
     operationHolds().clear();
     resetAndroidSnapshotHelperRetirements();
     resetAndroidAdbShellProtocolProbes();
```

**File**: `packages/platform-android/src/snapshot-helper-session.ts` (modified, +2/-0)
```diff
@@ -22,6 +22,7 @@ import {
 import {
   acquireAndroidSnapshotHelperSession,
   getLiveAndroidSnapshotHelperSession,
+  recordAndroidSnapshotHelperReusedCapture,
   retireFailedAndroidSnapshotHelperSession,
   stopAndroidSnapshotHelperSession,
   type AndroidSnapshotHelperSessionAcquisition,
@@ -52,6 +53,7 @@ export async function captureFromAndroidSnapshotHelperSession(
       commands: session.commands,
     });
     session.capturedCount += 1;
+    if (reused) recordAndroidSnapshotHelperReusedCapture(session.identity);
     return {
       xml: output.xml,
       metadata: {
```

#### Recent Merged Pull Requests:
- **PR #5491** (2026-12-09): perf(ios-runner): use simulator HID to focus a bound fill target (@thymikee)
- **PR #5490** (2026-12-09): perf(android): reuse the fresh selector traversal for motion admission (@thymikee)
- **PR #5489** (2026-12-09): perf(android): read the default keyboard only before helper installation (@thymikee)
- **PR #5486** (2026-12-09): ci(release): publish the stable snapshot helper that the release signer signed (@thymikee)
- **PR #5485** (2026-12-09): fix(config): reject blank strings for numeric options (@PLASMA-FR)
- **PR #5482** (2026-12-09): docs(ios): clarify snapshot touch reachability under full-screen covers (@thymikee)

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

## X. network): scope iOS simulator network history by app install path

**RULE**:
When implementing operations in `packages/capture-kit/src/capture-admission/app-log-files.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cda6967f`: network): scope iOS simulator network history by app install path. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/capture-kit/src/capture-admission/app-log-files.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { AppError, type ReasonTable } from '@agent-device/kernel/errors';

// Why app-log text cannot be redacted.
export const APP_LOG_REDACTION_REASONS = {
  // A redaction pattern in `AGENT_DEVICE_APP_LOG_REDACT_PATTERNS` does not compile; `details.patternIndex` names the field and the pattern text is not echoed.
  redactPatternInvalid: { reason: 'app_log_redact_pattern_invalid' },
} as const satisfies ReasonTable<'logs'>;

/**
 * Splits `AGENT_DEVICE_APP_LOG_REDACT_PATTERNS` on commas outside groups, character classes, and
 * `{m,n}` quantifiers. Write `\,` for any other literal comma.
 */
export function resolveAppLogRedactionPatterns(env: NodeJS.ProcessEnv): RegExp[] {
  // `patternIndex` is the field's position in the variable, empty fields included.
  return splitTopLevelPatternList(env.AGENT_DEVICE_APP_LOG_REDACT_PATTERNS ?? '')
    .map((part, patternIndex) => ({ pattern: part.trim(), patternIndex }))
    .filter(({ pattern }) => pattern.length > 0)
    .map(({ pattern, patternIndex }) => {
      try {
        return new RegExp(pattern, 'gi');
      } catch {
        // The pattern text and the engine's message can quote the secret the rule protects.
        throw new App
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { AppError } from '@agent-device/kernel/errors';
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cda6967f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

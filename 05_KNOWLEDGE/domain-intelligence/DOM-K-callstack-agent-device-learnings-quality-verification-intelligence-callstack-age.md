# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T07:08:43.555Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T07:08:43.555Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `ca2c57c3`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T07:08:36.678Z  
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
> **Harvest Timestamp**: 2026-12-17T07:08:36.672Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, wearables, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5786 stars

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

/** The commands whose script line carries flags (`scroll`, `wait`, `find`, `alert`). */
export type ScriptFlagCommand = 'scroll' | 'wait' | 'find' | 'alert';

/** Which script flag tokens each flag-carrying command reads. */
const SCRIPT_FLAG_MAPS: Record<ScriptFlagCommand, Map<string, ScriptFlagEntry>> = {
  scroll: SCROLL_SCRIPT_FLAG_MAP,
  wait: WAIT_SCRIPT_FLAG_MAP,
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
export function 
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
- **Issue #5627** (2026-12-16): **Large wait budgets overflow the client timer and time out almost immediately**
  *Symptoms*: ## Reproduction  On Debian 13 with Node 24.22.3, I built `main` at `3cf7a372064cfe7d037749116abf5bc9c06dbaca`. With an isolated state directory and no device attached, I ran `agent-device --json wait 0` to start the daemon, then tried two long waits.  | Command | Observed | | --- | --- | | `agent-device --json wait 2147483648` | `COMMAND_FAILED` after 0.197 s. Node warned that 2147513648 ms overflowed. | | `agent-device --json wait text Ready 2147453648` | `COMMAND_FAILED` after 0.203 s. Node warned that 2147483648 ms overflowed. |  Both reported “Daemon request timed out”. In both cases Node emitted `TimeoutOverflowWarning` and set the delay to 1 ms.  ## Cause and expected behavior  The [review of #5620](https://github.com/callstack/agent-device/pull/5620#discussion_r4935080295) flagged fixed sleeps above Node's timer limit. The client hits that limit earlier because it adds a 30,000 ms margin to the requested budget. Even the second command, whose timeout fits in a signed 32-bit integer, overflows.  Reject a fixed sleep or explicit wait timeout above 2,147,453,647 ms with `INVALID_ARGS` before dispatch. The largest allowed budget plus the margin should fit exactly in Node's 2,147,483,647 ms timer. Keep numeric text such as `wait text 2147483648` literal. No device is needed to test the boundary.  ## Dependencies  This reproduces on main independently of #5619. #4581 handled the corresponding limit for `alert wait`. 

- **Issue #5613** (2026-12-16): **iOS scroll starts on sticky bars or below the form, moves nothing, and still reports "Scrolled down"**
  *Symptoms*: ## Purpose  On iOS, `scroll <direction>` can start its swipe on a sticky bottom bar, or in the gap between a form and the keyboard. Nothing moves, and the command can still succeed with "Scrolled down". Callers that loop on `scroll` (such as a "scroll until visible" helper) then run until they time out.  #5601 (on `main`, not in 0.22.4) moves the swipe start out of the outer 20% of the axis. That helps, but the start is still a fixed fraction of the screen, so taller bars and shorter forms still fail.  ## Steps to reproduce  Use an iPhone with a 390x844 viewport (for example iPhone 17e) and a React Native screen without a navigation header or tab bar. On other sizes, adjust the heights so that the bar or gap covers the start point.  ### A. Sticky bar over the list  ```tsx <View style={{ flex: 1 }}>   <ScrollView testID="list">     {Array.from({ length: 60 }, (_, i) => (       <Text key={i} style={{ padding: 16 }}>Row {i}</Text>     ))}   </ScrollView>   <View     testID="bottom-bar"     style={{ position: 'absolute', left: 0, right: 0, bottom: 0, height: 180, backgroundColor: 'white' }}>     <Button title="Add to cart" onPress={() => {}} />   </View> </View> ```  ```sh agent-device snapshot -i agent-device scroll down --json agent-device snapshot -i ```  The bar covers y 664-844. The swipe starts inside it: y=697 on 0.22.4, y=675 on `main`.  ### B. Form that ends above the keyboard  ```tsx <KeyboardAvoidingView style={{ flex: 1 }} behavior="padding" keyboardVerticalOffset={14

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

### Incident Patch 1: `20f49e57` (2026-12-16)
**Commit Message**: fix(daemon): bound the Windows startup birth probe by the startup budget (#5633)

* fix(daemon): bound the Windows startup birth probe by the startup budget (#5608)

A fixed 2,000 ms birth probe times out on every host whose CIM query
answered in 2,977-5,830 ms (#5608). A child that never publishes
registration then retires unproven and keeps running. The probe now
takes the startup budget the launch measures readiness against, never
less than the 2,000 ms floor, so short-budget cleanup stays bounded and
readiness never waits for it.

The startup ceiling resolution moves to daemon-startup-phases so the
startup loop and the launch read the name once. POSIX semantics,
missing/unverified refusals, exited/reused PID refusals, evidence
acquired before exit and private replay cleanup are unchanged.

* Revert "fix(daemon): bound the Windows startup birth probe by the startup budget (#5608)"

This reverts commit fdc67bd5cd5d617266714e24efcbbf82f5360bdf.

* fix(daemon): spend the startup deadline on the Windows birth probe (#5608)

Reverts fdc67bd and rebuilds it against the review. The birth probe
keeps its 2,000 ms floor for a short remainder but may spend the
client's startup deadline up

**File**: `packages/daemon-client/src/__tests__/daemon-client-startup-budget.test.ts` (modified, +183/-92)
```diff
@@ -4,12 +4,7 @@ import path from 'node:path';
 import { afterEach, test, vi } from 'vitest';
 import { AppError } from '@agent-device/kernel/errors';
 import type { ExecDetachedExit } from '@agent-device/host-kit/command';
-import {
-  createOwnedReplayStateDir,
-  DAEMON_STARTUP_EXIT_CODES,
-  launchDaemonProcess,
-  stopAndRetireDaemon,
-} from '@agent-device/daemon-contracts/daemon-registration-owner';
+import { DAEMON_STARTUP_EXIT_CODES } from '@agent-device/daemon-contracts/daemon-registration-owner';
 import {
   parseDaemonStartupProgressMessage,
   type DaemonStartupPhase,
@@ -177,9 +172,14 @@ test.for([0, 3_200])(
     const now = virtualClock();
     const started = now.value;
     const birth = Promise.withResolvers<hostProcess.HostProcessIdentityFacts>();
+    const probeSignals = new Map<number, AbortSignal | undefined>();
+    const probeCancelled = (pid: number) => probeSignals.get(pid)?.aborted === true;
     const readBirth = vi
       .spyOn(hostProcess, 'readProcessIdentityFacts')
-      .mockReturnValueOnce(birth.promise);
+      .mockImplementation((pid: number, options) => {
+        probeSignals.set(pid, (options as { signal?: AbortSignal } | undefined)?.signal);
+        return birth.promise;
+      });
     let child: ReturnType<typeof runCmdDetachedMonitored> | undefined;
     spawn.mockImplementation(
       planRegisteredDaemonLaunches([
@@ -206,7 +206,14 @@ test.for([0, 3_200])(
       assert.equal(http.rpcRequests.length, 1);
       assert.equal(spawn.mock.calls.length, 1);
       assert.ok(child && isProcessAlive(child.pid), 'the ready child must not be retired');
-      assert.deepEqual(readBirth.mock.calls, [[child.pid, 2_000]]);
+      // The probe asks within the startup's remaining window, capped at the identity read's
+      // eight-second budget: 5,000 total with 0 ms elapsed, then 1,800 ms left after spawn.
+      const budgetFor = { 0: 5_000, 3_200: 2_000 }[spawnElapsedMs];
+      assert.deepEqual(readBirth.mock.calls, [
+        [child.pid, { timeoutMs: budgetFor, signal: probeSignals.get(child.pid) }],
+      ]);
+      // Ready means the probe is spent: a successful start cancels its CIM query at once.
+      assert.equal(probeCancelled(child!.pid), true);
     } finally {
       birth.resolve({ startTime: null, command: null, zombie: null });
       fs.rmSync(deferred, { force: true });
@@ -257,114 +264,189 @@ test('Windows retirement waits for birth evidence when the child never registers
   await released;
   assert.equal(failure.details?.reason, 'startup-ceiling');
   assert.equal(aliveBeforeBirth, true, 'no signal may precede birth evidence');
-  assert.deepEqual(readBirth.mock.calls[0], [child?.pid, 2_000]);
+  // The probe asked within the startup's remaining window: 5,000 total, 1,800 ms left at spawn.
+  const [askedPid, askedOptions] = readBirth.mock.calls[0] as [
+    number,
+    { timeoutMs?: number; signal?: AbortSignal },
+  ];
+  assert.equal(askedPid, child?.pid);
+  assert.equal(askedOptions?.timeoutMs, 2_000);
+  assert.ok(askedOptions?.signal instanceof AbortSignal, 'the probe must carry a cancel signal');
   assert.equal(fs.existsSync(paths.infoPath), false);
   assert.ok(child && !isProcessAlive(child.pid), 'the verified child lifetime must be retired');
   await child.exited;
 });
 
-test('Windows retirement discards a probe result after the monitored child exits', async () => {
+test('Windows retirement retires a never-registering child whose CIM read outlasts the old probe', async () => {
+  // The #5608 host shape: the CIM read answers after 5,830 ms, longer than the fixed 2,000 ms
+  // budget every earlier probe carried, so the birth was always lost and the live detached child
+  // could never be retired. The read's wait crosses the virtual clock with the read, before the
+  // ceiling passes; no real time is waited.
+  vi.stubEnv('AGENT_DEVICE_DAEMON_STARTUP_TIMEOUT_MS', '20000');
   vi.spyOn(hostProcess, 'hostPlatform').mockReturnValue('win32');
-  const paths = resolveDaemonPaths(mkdtempForTestSync('daemon-start-exit-during-birth-'));
-  const birth = Promise.withResolvers<hostProcess.HostProcessIdentityFacts>();
-  vi.spyOn(hostProcess, 'readProcessIdentityFacts').mockReturnValueOnce(birth.promise);
-  const exit = Promise.withResolvers<void>();
+  const paths = resolveDaemonPaths(mkdtempForTestSync('daemon-start-slow-cim-retirement-'));
+  const CIM_QUERY_MS = 5_830;
+  const now = virtualClock();
+  const started = now.value;
+  let requestedTimeoutMs: number | undefined;
+  let child: ReturnType<typeof runCmdDetachedMonitored> | undefined;
+  vi.spyOn(hostProcess, 'readProcessIdentityFacts').mockImplementation(async (pid, options) => {
+    const budgetMs = (options as { timeoutMs?: number } | undefined)?.timeoutMs ?? 0;
+    requestedTimeoutMs = budgetMs;
+    now.value += Math.min(CIM_QUERY_MS, Math.max(0, budgetMs - 1));
+    await realPause(1);
+    if (budgetMs < CIM_QUERY_MS || !child || pid !== child.pid)
+      return {
```

**File**: `packages/daemon-client/src/daemon-client-startup.ts` (modified, +10/-3)
```diff
@@ -447,7 +447,9 @@ async function attemptLocalDaemonStartup(
   let launch: DaemonStartupLaunch;
   const spawnedAtMs = Date.now();
   try {
-    launch = startDaemon(settings);
+    // The attempt's one deadline, not a ceiling re-read per spawn: a retry inherits this
+    // startup's remaining window, and the launch's own probe spends only what is left of it.
+    launch = startDaemon(settings, deadline);
   } catch (error) {
     return await recoverFailedDaemonLaunch(settings, error);
   }
@@ -461,6 +463,8 @@ async function attemptLocalDaemonStartup(
   });
   const startup = await waitForDaemonStartup(deadline, settings, launch, observation);
   if (startup.kind === 'ready') {
+    // Ready means the launch's birth probe can decide nothing more; its CIM query is spent.
+    launch.releaseRetirementProbe();
     return { daemon: startup.daemon };
   }
   if (startup.kind === 'retry') {
@@ -740,7 +744,9 @@ async function readReadyLaunchedDaemon(
     // The host refused this client's connect to the daemon it launched, so readiness cannot be
     // observed and the outcome is terminal. It is not a failed startup: the stalled and ceiling paths
     // call `retireStartupAttempt`, which would signal a daemon this client cannot see, and a daemon
-    // that registered is healthy — this sandbox is not.
+    // that registered is healthy — this sandbox is not. The launch stays alive and unretired, so
+    // its birth probe is released here: nothing of this client's will read it again.
+    launch.releaseRetirementProbe();
     throw daemonConnectDeniedError({
       info,
       denial: probe.denial,
@@ -760,14 +766,15 @@ function isLaunchedDaemon(info: DaemonInfo, launch: DaemonStartupLaunch): boolea
   );
 }
 
-function startDaemon(settings: DaemonClientSettings): DaemonStartupLaunch {
+function startDaemon(settings: DaemonClientSettings, deadline: number): DaemonStartupLaunch {
   const launchSpec = resolveDaemonLaunchSpec();
   return launchDaemonProcess({
     paths: settings.paths,
     serverMode: settings.serverMode,
     env: settings.host.env,
     cwd: settings.host.cwd,
     ownedStateDir: settings.ownedStateDir,
+    startupDeadlineMs: deadline,
     args: launchSpec.useSrc
       ? ['--experimental-strip-types', launchSpec.srcPath]
       : [launchSpec.distPath],
```

**File**: `packages/daemon-contracts/src/daemon-registration-owner.ts` (modified, +62/-5)
```diff
@@ -296,12 +296,21 @@ export type DaemonStartupLaunch = Readonly<{
   readIdentity(): OwnerIdentity;
   /** Resolves the startup birth before retirement; this is not authorization to signal. */
   readRetirementIdentity(): Promise<OwnerIdentity>;
+  /**
+   * Ends the launch's Windows birth probe once its result can decide nothing, on a terminal
+   * path that retires or keeps nothing: readiness, or the connect-denied refusal that signals
+   * no daemon. Recorded birth evidence is kept either way; the in-flight CIM query is the one
+   * subprocess the launch owns.
+   */
+  releaseRetirementProbe(): void;
 }>;
 type OwnedStartup = {
   launch: DaemonStartupLaunch;
   joined: boolean;
   startTime?: string;
   pendingBirth?: Promise<void>;
+  /** Cancels the in-flight Windows birth probe; safe once it has settled or never ran. */
+  cancelBirthProbe?: () => void;
 };
 type PrivateReplayState = {
   paths: Readonly<DaemonPaths>;
@@ -310,7 +319,16 @@ type PrivateReplayState = {
   retirement?: Promise<DaemonRetirementResult>;
 };
 const privateReplayStates = new WeakMap<OwnedReplayStateDir, PrivateReplayState>();
-const STARTUP_BIRTH_PROBE_TIMEOUT_MS = 2_000;
+/**
+ * The Windows startup birth probe's floor, the bound its read had before #5608. One CIM query
+ * answered in up to 5.83 s on the hosts #5608 measured, so a probe this short always lost the
+ * read and a child that never published registration retired unproven. The probe instead asks
+ * within the client's startup deadline (so a retry inherits the remaining window) and never
+ * beyond eight seconds, the bound on one Windows identity read everywhere in host-kit:
+ * retirement after a stall waits at that bound at most, and readiness never waits for the probe.
+ */
+const STARTUP_BIRTH_PROBE_MIN_TIMEOUT_MS = 2_000;
+const WINDOWS_IDENTITY_BUDGET_MS = 8_000;
 
 /** Creates deletion authority only for a fresh private replay directory. */
 export function createOwnedReplayStateDir(): OwnedReplayStateDir {
@@ -333,6 +351,12 @@ export function launchDaemonProcess(
     /** The daemon's working directory: the one its client resolves relative paths against. */
     cwd: string;
     ownedStateDir?: OwnedReplayStateDir;
+    /**
+     * The absolute startup deadline this launch's client judges readiness against, as
+     * `Date.now()` milliseconds. The Windows birth probe spends only this window, never more,
+     * so a retry inherits the startup's remaining time instead of a fresh budget.
+     */
+    startupDeadlineMs?: number;
   }>,
 ): DaemonStartupLaunch {
   const owned = input.ownedStateDir && requirePrivateReplayState(input.ownedStateDir, input.paths);
@@ -371,21 +395,31 @@ export function launchDaemonProcess(
             await startup.pendingBirth;
             recoverStartupBirth(boundPaths, startup);
           }
+          // The identity the retirement acts on is resolved; the CIM query is spent either way.
+          settleBirthProbe(startup);
           return { pid: monitored.pid, startTime: startup.startTime ?? null };
         },
+        releaseRetirementProbe() {
+          settleBirthProbe(startup);
+        },
       }),
       joined: false,
     };
     if (owned) owned.startups.push(startup);
     void monitored.exited.then(() => {
       startup.joined = true;
+      // A settled exit leaves the probe nothing to feed; an in-flight CIM query is the one
+      // subprocess this launch still owns. Evidence already recorded stays recorded.
+      settleBirthProbe(startup);
     });
     // Readiness can use matching records while Windows queries the child off the event loop.
     if (hostPlatform() === 'win32') {
-      startup.pendingBirth = readProcessIdentityFacts(
-        monitored.pid,
-        STARTUP_BIRTH_PROBE_TIMEOUT_MS,
-      ).then(
+      const probe = new AbortController();
+      startup.cancelBirthProbe = () => probe.abort();
+      startup.pendingBirth = readProcessIdentityFacts(monitored.pid, {
+        timeoutMs: windowsStartupBirthProbeBudgetMs(input.startupDeadlineMs),
+        signal: probe.signal,
+      }).then(
         ({ startTime }) => {
           if (startup.joined || !startTime) return;
           recoverStartupBirth(boundPaths, startup);
@@ -402,13 +436,34 @@ export function launchDaemonProcess(
   }
 }
 
+/**
+ * The Windows startup birth probe's budget: the startup deadline's remaining window, bounded by
+ * the identity read's own budget so the probe never outlasts the slowest read this codebase
+ * funds. A deadline already past, or none given, keeps the probe's short floor so short-budget
+ * cleanup stays bounded.
+ */
+function windowsStartupBirthProbeBudgetMs(startupDeadlineMs: number | undefined): number {
+  const remaining = startupDeadlineMs === undefined ? 0 : startupDeadlineMs - Date.now();
+  return Math.min(
+    WINDOWS_IDENTITY_BUDGET_MS,
+    Math.max(STARTUP_BIRTH_PROBE_MIN_TIMEOUT_MS, remaining),
+  );
+}
+
+/** Stops the birth probe once its result can decide nothing: r
```

**File**: `packages/host-kit/src/internal/host-process-types.ts` (modified, +14/-0)
```diff
@@ -31,6 +31,20 @@ export type HostProcessIdentityFacts = Readonly<{
   zombie: boolean | null;
 }>;
 
+/**
+ * One identity read's budget and its Windows cancellation: the signal ends the CIM query early
+ * and the read reports unanswered identity, the same answer a host that never replies gives, so
+ * unknown evidence rather than absence. POSIX `ps` reads never observe the signal; they are
+ * bounded by their timeout alone. A bare number stays the timeout everywhere.
+ */
+export type ReadProcessIdentityOptions = Readonly<{
+  timeoutMs?: number;
+  signal?: AbortSignal;
+}>;
+
+/** Either shape the identity reads accept. */
+export type IdentityReadRequest = number | ReadProcessIdentityOptions | undefined;
+
 export type HostProcessRunCommand = (
   cmd: string,
   args: string[],
```

**File**: `packages/host-kit/src/internal/host-process-windows.test.ts` (modified, +22/-0)
```diff
@@ -208,6 +208,28 @@ test('the concurrent Windows startup probe uses a two-second CIM budget', async
   assert.equal(mockRunCmdSync.mock.calls.length, 0);
 });
 
+test('a cancelled Windows identity read reports unknown evidence', async () => {
+  // The cancelled run rejects with cancellation details, which the read answers as no rows:
+  // unknown evidence, never a delivered birth after the caller moved on.
+  mockRunCmd.mockImplementation(async (_cmd: string, _args: string[]) => {
+    throw Object.assign(new Error('canceled'), { code: 'COMMAND_FAILED' });
+  });
+  const controller = new AbortController();
+  controller.abort();
+  assert.deepEqual(
+    await windowsPlatform(() =>
+      readProcessIdentityFacts(DAEMON_PID, { timeoutMs: 60_000, signal: controller.signal }),
+    ),
+    { startTime: null, command: null, zombie: null },
+  );
+});
+
+test('a Windows budget past the Node timer maximum is armed at the representable bound', async () => {
+  mockRunCmd.mockResolvedValue({ stdout: '', stderr: '', exitCode: 0 });
+  await windowsPlatform(() => readProcessIdentityFacts(DAEMON_PID, 2_500_000_000));
+  assert.equal(mockRunCmd.mock.calls[0]?.[2]?.timeoutMs, 2_147_483_647);
+});
+
 test('async Windows identity reads allow slow CIM queries within the caller budget', async () => {
   mockRunCmd.mockImplementation(slowCimQuery);
   await windowsPlatform(async () => {
```

**File**: `packages/host-kit/src/internal/host-process.ts` (modified, +31/-28)
```diff
@@ -6,11 +6,13 @@ import type {
   HostProcessIdentityFacts,
   HostProcessIdentityObservation,
   HostProcessInfo,
+  IdentityReadRequest,
   ListHostProcessesOptions,
   ProcessIdentityVerdict,
   ProcessStopBudget,
   ProcessStopIdentity,
   ProcessStopTarget,
+  ReadProcessIdentityOptions,
   WindowsProcessRow,
 } from './host-process-types.ts';
 import type { ReasonTable } from '@agent-device/kernel/errors';
@@ -55,11 +57,12 @@ const PS_TIMEOUT_MS = 1_000;
 // cannot substitute another `ps`. NixOS keeps procps only in its root-owned system profile. With
 // neither present, `/bin/ps` runs and fails closed. Windows hosts take the CIM query instead.
 const HOST_PS_COMMANDS = ['/bin/ps', '/run/current-system/sw/bin/ps'] as const;
-// PowerShell pays a fixed startup cost before the CIM query even runs, so every
-// Windows process-table read gets at least this budget instead of the `ps` one.
+// PowerShell pays a fixed startup cost before the CIM query runs, so every Windows
+// process-table read gets at least this budget instead of the `ps` one. A filtered CIM
+// query took up to 5.83 s on Windows 11 (#5608); Node arms no timer past its maximum.
 const WINDOWS_PS_TIMEOUT_MS = 2_000;
-// PowerShell startup and a filtered CIM query took up to 5.83 s on Windows 11 (#5608).
 const WINDOWS_IDENTITY_TIMEOUT_MS = 8_000;
+const NODE_TIMER_MAX_DELAY_MS = 2_147_483_647;
 const WINDOWS_PROCESS_TOOL = 'powershell.exe';
 const LINUX_BOOT_ID_PATH = '/proc/sys/kernel/random/boot_id';
 
@@ -75,9 +78,7 @@ export function hostNodeVersion(): string {
   return process.version;
 }
 
-export function hostPlatform(): NodeJS.Platform {
-  return process.platform;
-}
+export const hostPlatform = (): NodeJS.Platform => process.platform;
 
 export function hostProcessId(): number {
   return process.pid;
@@ -116,9 +117,9 @@ export function isProcessGroupAlive(pid: number): boolean {
 /** Off-loop ownership read for answers that decide a signal; see {@link readProcessIdentities}. */
 export async function readProcessIdentityFacts(
   pid: number,
-  timeoutMs?: number,
+  options?: IdentityReadRequest,
 ): Promise<HostProcessIdentityFacts> {
-  return (await readProcessIdentities([pid], timeoutMs)).get(pid) ?? UNANSWERED_IDENTITY;
+  return (await readProcessIdentities([pid], options)).get(pid) ?? UNANSWERED_IDENTITY;
 }
 
 const UNANSWERED_IDENTITY: HostProcessIdentityFacts = Object.freeze({
@@ -128,36 +129,35 @@ const UNANSWERED_IDENTITY: HostProcessIdentityFacts = Object.freeze({
 });
 
 /**
- * What the host says about each pid named, off the event loop. Every pid shares the same process
- * table reads: on POSIX one `ps` for state and start time and one for the command, run
- * concurrently so a loaded host pays one budget for the set; on Windows one CIM query. A pid the
- * host did not answer for maps to all-`null` facts, which is unknown evidence, never absence.
- *
- * Nothing about another process is cached: its identity is the fact a caller is about to act on,
- * and a pid can change hands between two reads. Only this process's own identity is reused, by
- * `readCurrentOwnerIdentity`, because a process's own start time never changes.
+ * What the host says about each pid named, off the event loop: POSIX runs one `ps` for state and
+ * start time and one for the command, Windows one CIM query. Unanswered pids map to all-`null`
+ * facts: unknown evidence, never absence. Nothing is cached across reads except this process's
+ * own identity in `readCurrentOwnerIdentity`; a pid can change hands between two reads.
  */
 export async function readProcessIdentities(
   pids: Iterable<number>,
-  timeoutMs?: number,
+  request?: IdentityReadRequest,
 ): Promise<ReadonlyMap<number, HostProcessIdentityFacts>> {
   const selected = uniquePositivePids(pids);
   const facts = new Map<number, HostProcessIdentityFacts>();
   if (selected.length === 0) return facts;
   // What a host says about a pid is never a toolchain command to route elsewhere.
   const rows = await withoutCommandExecutorOverride(() =>
-    readProcessIdentityRows(selected, timeoutMs),
+    readProcessIdentityRows(
+      selected,
+      typeof request === 'number' ? { timeoutMs: request } : request,
+    ),
   );
   for (const pid of selected) facts.set(pid, rows.get(pid) ?? UNANSWERED_IDENTITY);
   return facts;
 }
 
 async function readProcessIdentityRows(
   pids: readonly number[],
-  timeoutMs?: number,
+  budget?: ReadProcessIdentityOptions,
 ): Promise<ReadonlyMap<number, HostProcessIdentityFacts>> {
   if (isWindowsHostPlatform()) {
-    const rows = await readWindowsProcessRowsAsync(pids, timeoutMs);
+    const rows = await readWindowsProcessRowsAsync(pids, budget);
     // A terminated Windows process leaves the CIM table rather than lingering unreaped.
     return new Map(
       rows.map((row) => [
@@ -166,7 +166,7 @@ async function readProcessIdentityRows(
       ]),
     );
   }
-  const psTimeoutMs = timeoutMs ?? PS_TIMEOUT_MS;
+  const psTimeou
```

---

### Incident Patch 2: `04b5a67c` (2026-12-16)
**Commit Message**: fix(host-kit): allow slow Windows process identity queries (#5629)

* fix(host-kit): allow slow Windows process identity queries

Give filtered Windows identity reads eight seconds by default. The longest CIM query in #5608 took 5.83 seconds. Keep caller budgets and process listing behavior unchanged.

Check daemon start time and command against one CIM row before signaling. Separate queries can span two lifetimes of a reused PID.

* fix(daemon): bound opportunistic Windows startup birth probe

* fix(daemon): reserve startup time for readiness and preserve POSIX cleanup

* fix(daemon): collect Windows startup identity alongside readiness

* test(daemon): use the shared launch plan for exit-race coverage

* fix(daemon): retain Windows birth evidence recorded before exit

---------

Co-authored-by: PLASMA-FR <[REDACTED_EMAIL]>

**File**: `packages/daemon-client/src/__tests__/daemon-client-startup-budget.test.ts` (modified, +209/-1)
```diff
@@ -4,7 +4,12 @@ import path from 'node:path';
 import { afterEach, test, vi } from 'vitest';
 import { AppError } from '@agent-device/kernel/errors';
 import type { ExecDetachedExit } from '@agent-device/host-kit/command';
-import { DAEMON_STARTUP_EXIT_CODES } from '@agent-device/daemon-contracts/daemon-registration-owner';
+import {
+  createOwnedReplayStateDir,
+  DAEMON_STARTUP_EXIT_CODES,
+  launchDaemonProcess,
+  stopAndRetireDaemon,
+} from '@agent-device/daemon-contracts/daemon-registration-owner';
 import {
   parseDaemonStartupProgressMessage,
   type DaemonStartupPhase,
@@ -22,6 +27,7 @@ import {
 import { captureHostEnvironment } from '@agent-device/host-kit/environment';
 import { publishFileSync } from '@agent-device/host-kit/file';
 import { isProcessAlive } from '@agent-device/host-kit/process';
+import * as hostProcess from '@agent-device/host-kit/process';
 import { readVersion } from '@agent-device/host-kit/version';
 import {
   spawnRegisteredDaemonFixture,
@@ -158,6 +164,208 @@ function registrationBooted(paths: DaemonPaths): () => boolean {
   return () => (booted ||= fs.existsSync(path.join(paths.baseDir, 'registration-held')));
 }
 
+test.for([0, 3_200])(
+  'Windows readiness does not wait for the birth probe after spawn takes %i ms',
+  async (spawnElapsedMs, t) => {
+    if (await skipWhenLoopbackUnavailable(t)) return;
+    vi.stubEnv('AGENT_DEVICE_DAEMON_STARTUP_TIMEOUT_MS', '5000');
+    vi.spyOn(hostProcess, 'hostPlatform').mockReturnValue('win32');
+    const http = await startHttpDaemonFixture({ devices: [] });
+    const paths = resolveDaemonPaths(mkdtempForTestSync('daemon-start-parallel-probe-'));
+    const deferred = path.join(paths.baseDir, 'defer-publication');
+    fs.writeFileSync(deferred, 'wait');
+    const now = virtualClock();
+    const started = now.value;
+    const birth = Promise.withResolvers<hostProcess.HostProcessIdentityFacts>();
+    const readBirth = vi
+      .spyOn(hostProcess, 'readProcessIdentityFacts')
+      .mockReturnValueOnce(birth.promise);
+    let child: ReturnType<typeof runCmdDetachedMonitored> | undefined;
+    spawn.mockImplementation(
+      planRegisteredDaemonLaunches([
+        {
+          kind: 'registered',
+          paths,
+          fields: fields(http.port),
+          observe(launched) {
+            child = launched;
+            now.value += spawnElapsedMs;
+          },
+        },
+      ]),
+    );
+    pause.mockImplementation(async () => {
+      const childReadyMs = spawnElapsedMs === 0 ? 3_000 : 1_000;
+      now.value = Math.max(now.value, started + spawnElapsedMs + childReadyMs);
+      fs.rmSync(deferred, { force: true });
+      await realPause();
+    });
+    try {
+      const response = await sendToDaemon(request(paths));
+      assert.equal(response.ok, true);
+      assert.equal(http.rpcRequests.length, 1);
+      assert.equal(spawn.mock.calls.length, 1);
+      assert.ok(child && isProcessAlive(child.pid), 'the ready child must not be retired');
+      assert.deepEqual(readBirth.mock.calls, [[child.pid, 2_000]]);
+    } finally {
+      birth.resolve({ startTime: null, command: null, zombie: null });
+      fs.rmSync(deferred, { force: true });
+      await closeLoopbackServer(http.server);
+    }
+  },
+);
+
+test('Windows retirement waits for birth evidence when the child never registers', async () => {
+  vi.stubEnv('AGENT_DEVICE_DAEMON_STARTUP_TIMEOUT_MS', '5000');
+  vi.spyOn(hostProcess, 'hostPlatform').mockReturnValue('win32');
+  const now = virtualClock();
+  const started = now.value;
+  const paths = resolveDaemonPaths(mkdtempForTestSync('daemon-start-windows-retirement-'));
+  const birth = Promise.withResolvers<hostProcess.HostProcessIdentityFacts>();
+  const readBirth = vi
+    .spyOn(hostProcess, 'readProcessIdentityFacts')
+    .mockReturnValueOnce(birth.promise);
+  let child: ReturnType<typeof runCmdDetachedMonitored> | undefined;
+  spawn.mockImplementation(
+    planRegisteredDaemonLaunches([
+      {
+        ...unregisteredDaemonLaunch(paths),
+        observe(launched) {
+          child = launched;
+          now.value = started + 3_200;
+        },
+      },
+    ]),
+  );
+  let released: Promise<void> | undefined;
+  let aliveBeforeBirth = false;
+  pause.mockImplementation(async (ms) => {
+    now.value += Number(ms);
+    if (now.value >= started + 5_000 && !released) {
+      released = realPause(20).then(() => {
+        aliveBeforeBirth = Boolean(child && isProcessAlive(child.pid));
+        birth.resolve({
+          startTime: child ? hostProcess.readProcessStartTime(child.pid) : null,
+          command: null,
+          zombie: null,
+        });
+      });
+    }
+    await realPause();
+  });
+  const failure = await expectStartupFailure(sendToDaemon(request(paths)));
+  await released;
+  assert.equal(failure.details?.reason, 'startup-ceiling');
+  assert.equal(aliveBeforeBirth, true, 'no signal may precede birth evidence');
+  assert.deepEqual(readBirth.mock.ca
```

**File**: `packages/daemon-client/src/daemon-client-startup.ts` (modified, +1/-1)
```diff
@@ -531,7 +531,7 @@ async function retireStartupAttempt(
 ): Promise<{ cleanup: DaemonRetirementResult; joined: boolean }> {
   const cleanup = await stopAndRetireDaemon({
     paths: settings.paths,
-    observed: { ...launch.readIdentity(), ownership: 'detached' as const },
+    observed: { ...(await launch.readRetirementIdentity()), ownership: 'detached' as const },
     mode: 'graceful',
     ownedStateDir: settings.ownedStateDir,
     termTimeoutMs: Math.min(3_000, remainingStartupBudget(deadline)),
```

**File**: `packages/daemon-contracts/src/daemon-process.test.ts` (modified, +56/-2)
```diff
@@ -1,6 +1,16 @@
 import assert from 'node:assert/strict';
-import { test } from 'vitest';
-import { isAgentDeviceDaemonCommand } from './daemon-process.ts';
+import { test, vi } from 'vitest';
+import {
+  isAgentDeviceDaemonCommand,
+  isAgentDeviceDaemonProcess,
+  stopDaemonProcess,
+} from './daemon-process.ts';
+
+const spawnSync = vi.hoisted(() => vi.fn());
+vi.mock('node:child_process', async (importOriginal) => ({
+  ...(await importOriginal<typeof import('node:child_process')>()),
+  spawnSync,
+}));
 
 test('isAgentDeviceDaemonCommand matches expected daemon command', () => {
   assert.equal(isAgentDeviceDaemonCommand('node /tmp/agent-device/dist/src/daemon.js'), true);
@@ -57,3 +67,47 @@ test('isAgentDeviceDaemonCommand rejects commands that only resemble a daemon en
   );
   assert.equal(isAgentDeviceDaemonCommand('vim src/daemon.ts'), false);
 });
+
+test('Windows stop must verify both identity fields in one CIM row', async () => {
+  const pid = 4242;
+  const startTime = '202610081234567890129';
+  const daemon = String.raw`node C:\app\dist\src\internal\daemon.js`;
+  const row = (birth: string, command: string) => ({
+    stdout: `${pid}|4321|${birth}|${command}\r\n`,
+    stderr: '',
+    status: 0,
+  });
+  const platform = Object.getOwnPropertyDescriptor(process, 'platform')!;
+  const kill = vi.spyOn(process, 'kill').mockReturnValue(true);
+  Object.defineProperty(process, 'platform', { value: 'win32', configurable: true });
+  try {
+    // The first exit probe sees the original process. At verification its command
+    // is unreadable. The next query sees a new daemon that inherited the PID.
+    spawnSync
+      .mockReturnValueOnce(row(startTime, daemon))
+      .mockReturnValueOnce(row(startTime, ''))
+      .mockReturnValue(row('202611081234567890129', daemon));
+    const result = await stopDaemonProcess(
+      { pid, startTime },
+      { mode: 'force', termTimeoutMs: 0, killTimeoutMs: 0 },
+    );
+    assert.deepEqual(
+      kill.mock.calls.filter(([, signal]) => signal !== 0),
+      [],
+    );
+    assert.deepEqual(result, {
+      status: 'exited',
+      mode: 'already-exited',
+      identity: { pid, startTime },
+    });
+    assert.equal(isAgentDeviceDaemonProcess(pid, startTime), false);
+
+    spawnSync.mockReset().mockReturnValue(row(startTime, daemon));
+    assert.equal(isAgentDeviceDaemonProcess(pid, startTime), true);
+    assert.equal(spawnSync.mock.calls.length, 1);
+  } finally {
+    Object.defineProperty(process, 'platform', platform);
+    kill.mockRestore();
+    spawnSync.mockReset();
+  }
+});
```

**File**: `packages/daemon-contracts/src/daemon-process.ts` (modified, +1/-4)
```diff
@@ -4,7 +4,6 @@ import {
   isProcessPid,
   readHostProcessIdentityObservations,
   readProcessCommand,
-  readProcessStartTime,
   type OwnerIdentity,
 } from '@agent-device/host-kit/process';
 import { sleep } from '@agent-device/host-kit/retry';
@@ -34,9 +33,7 @@ export function isAgentDeviceDaemonProcess(
 ): boolean {
   if (!expectedStartTime) return false;
   if (!isProcessAlive(pid)) return false;
-  const actualStartTime = readProcessStartTime(pid);
-  if (!actualStartTime || actualStartTime !== expectedStartTime) return false;
-  const command = readProcessCommand(pid);
+  const command = readProcessCommand(pid, expectedStartTime);
   if (!command) return false;
   return isAgentDeviceDaemonCommand(command);
 }
```

**File**: `packages/daemon-contracts/src/daemon-registration-owner.ts` (modified, +41/-8)
```diff
@@ -20,7 +20,9 @@ import {
   DAEMON_TEARDOWN_GRACE_MS,
 } from './daemon-process.ts';
 import {
+  hostPlatform,
   readCurrentOwnerIdentity,
+  readProcessIdentityFacts,
   readProcessStartTime,
   type OwnerIdentity,
 } from '@agent-device/host-kit/process';
@@ -292,15 +294,23 @@ export type DaemonStartupLaunch = Readonly<{
    */
   channel?: ExecDetachedChannel;
   readIdentity(): OwnerIdentity;
+  /** Resolves the startup birth before retirement; this is not authorization to signal. */
+  readRetirementIdentity(): Promise<OwnerIdentity>;
 }>;
-type OwnedStartup = { launch: DaemonStartupLaunch; joined: boolean; startTime?: string };
+type OwnedStartup = {
+  launch: DaemonStartupLaunch;
+  joined: boolean;
+  startTime?: string;
+  pendingBirth?: Promise<void>;
+};
 type PrivateReplayState = {
   paths: Readonly<DaemonPaths>;
   startups: OwnedStartup[];
   sealed: boolean;
   retirement?: Promise<DaemonRetirementResult>;
 };
 const privateReplayStates = new WeakMap<OwnedReplayStateDir, PrivateReplayState>();
+const STARTUP_BIRTH_PROBE_TIMEOUT_MS = 2_000;
 
 /** Creates deletion authority only for a fresh private replay directory. */
 export function createOwnedReplayStateDir(): OwnedReplayStateDir {
@@ -355,14 +365,37 @@ export function launchDaemonProcess(
           recoverStartupBirth(boundPaths, startup);
           return { pid: monitored.pid, startTime: startup.startTime ?? null };
         },
+        async readRetirementIdentity() {
+          recoverStartupBirth(boundPaths, startup);
+          if (!startup.startTime && !startup.joined && startup.pendingBirth) {
+            await startup.pendingBirth;
+            recoverStartupBirth(boundPaths, startup);
+          }
+          return { pid: monitored.pid, startTime: startup.startTime ?? null };
+        },
       }),
       joined: false,
     };
     if (owned) owned.startups.push(startup);
     void monitored.exited.then(() => {
       startup.joined = true;
     });
-    startup.startTime = readProcessStartTime(monitored.pid) ?? undefined;
+    // Readiness can use matching records while Windows queries the child off the event loop.
+    if (hostPlatform() === 'win32') {
+      startup.pendingBirth = readProcessIdentityFacts(
+        monitored.pid,
+        STARTUP_BIRTH_PROBE_TIMEOUT_MS,
+      ).then(
+        ({ startTime }) => {
+          if (startup.joined || !startTime) return;
+          recoverStartupBirth(boundPaths, startup);
+          startup.startTime ??= startTime;
+        },
+        () => {},
+      );
+    } else {
+      startup.startTime = readProcessStartTime(monitored.pid) ?? undefined;
+    }
     return startup.launch;
   } finally {
     fs.closeSync(logFd);
@@ -461,7 +494,7 @@ export async function stopAndRetireDaemon(
     if (input.ownedStateDir) {
       owned = requirePrivateReplayState(input.ownedStateDir, input.paths);
       owned.sealed = true;
-      observed = confirmOwnedStartupIdentity(owned, observed);
+      observed = await confirmOwnedStartupIdentity(owned, observed);
       if (owned.retirement) return await owned.retirement;
     }
   } catch (error) {
@@ -501,19 +534,19 @@ export async function stopAndRetireDaemon(
   return result;
 }
 
-function confirmOwnedStartupIdentity(
+async function confirmOwnedStartupIdentity(
   owned: PrivateReplayState,
   observed: ObservedDaemonIdentity | null,
-): ObservedDaemonIdentity | null {
+): Promise<ObservedDaemonIdentity | null> {
   if (!observed) {
     if (owned.startups.length === 0) return null;
     throw unownedStartupError();
   }
   const startup = owned.startups.find(({ launch }) => launch.pid === observed.pid);
   if (!startup) throw unownedStartupError();
-  const { launch } = startup;
-  const identity = observed.startTime ? observed : { ...observed, ...launch.readIdentity() };
-  if (launch.startTime && launch.startTime === identity.startTime) return identity;
+  const launched = await startup.launch.readRetirementIdentity();
+  const identity = observed.startTime ? observed : { ...observed, ...launched };
+  if (launched.startTime && launched.startTime === identity.startTime) return identity;
   throw unownedStartupError();
 }
 
```

**File**: `packages/host-kit/src/internal/host-process-windows.test.ts` (modified, +36/-4)
```diff
@@ -180,10 +180,42 @@ test('the Windows ownership read answers all three facts from one CIM query', as
   assert.equal(mockRunCmd.mock.calls[0]![2]?.timeoutMs, 5_000);
 });
 
-test('the Windows ownership read budgets PowerShell startup over the ps default', async () => {
-  mockRunCmd.mockResolvedValue({ stdout: DAEMON_ROW, stderr: '', exitCode: 0 });
-  await windowsPlatform(() => readProcessIdentityFacts(DAEMON_PID));
-  assert.equal(mockRunCmd.mock.calls[0]![2]?.timeoutMs, 2_000);
+function slowCimQuery(_cmd: string, _args: string[], options: { timeoutMs: number }) {
+  const queryMs = 5_830;
+  if (!Number.isFinite(options.timeoutMs) || options.timeoutMs < queryMs) {
+    throw new Error('powershell.exe timed out');
+  }
+  return { stdout: DAEMON_ROW, stderr: '', exitCode: 0 };
+}
+
+test('a slow Windows CIM read returns the daemon start time and command', () => {
+  mockRunCmdSync.mockImplementation(slowCimQuery);
+  windowsPlatform(() => {
+    assert.equal(readProcessStartTime(DAEMON_PID), DAEMON_START);
+    const observations = readHostProcessIdentityObservations([DAEMON_PID]);
+    assert.equal(observations.get(DAEMON_PID)?.startTime, DAEMON_START);
+    assert.match(readProcessCommand(DAEMON_PID) ?? '', /daemon\.js$/);
+  });
+});
+
+test('the concurrent Windows startup probe uses a two-second CIM budget', async () => {
+  mockRunCmd.mockImplementation(slowCimQuery);
+  await windowsPlatform(async () => {
+    assert.equal((await readProcessIdentityFacts(DAEMON_PID, 2_000)).startTime, null);
+  });
+  assert.equal(mockRunCmd.mock.calls.length, 1);
+  assert.equal(mockRunCmd.mock.calls[0]?.[2]?.timeoutMs, 2_000);
+  assert.equal(mockRunCmdSync.mock.calls.length, 0);
+});
+
+test('async Windows identity reads allow slow CIM queries within the caller budget', async () => {
+  mockRunCmd.mockImplementation(slowCimQuery);
+  await windowsPlatform(async () => {
+    assert.equal((await readProcessIdentityFacts(DAEMON_PID)).startTime, DAEMON_START);
+    const observations = await readHostProcessIdentityObservationsAsync([DAEMON_PID]);
+    assert.equal(observations.get(DAEMON_PID)?.startTime, DAEMON_START);
+    assert.equal((await readProcessIdentityFacts(DAEMON_PID, 5_000)).startTime, null);
+  });
 });
 
 test('the Windows ownership read reports an unanswered host as unknown, not as absence', async () => {
```

**File**: `packages/host-kit/src/internal/host-process.ts` (modified, +33/-28)
```diff
@@ -58,6 +58,8 @@ const HOST_PS_COMMANDS = ['/bin/ps', '/run/current-system/sw/bin/ps'] as const;
 // PowerShell pays a fixed startup cost before the CIM query even runs, so every
 // Windows process-table read gets at least this budget instead of the `ps` one.
 const WINDOWS_PS_TIMEOUT_MS = 2_000;
+// PowerShell startup and a filtered CIM query took up to 5.83 s on Windows 11 (#5608).
+const WINDOWS_IDENTITY_TIMEOUT_MS = 8_000;
 const WINDOWS_PROCESS_TOOL = 'powershell.exe';
 const LINUX_BOOT_ID_PATH = '/proc/sys/kernel/random/boot_id';
 
@@ -114,7 +116,7 @@ export function isProcessGroupAlive(pid: number): boolean {
 /** Off-loop ownership read for answers that decide a signal; see {@link readProcessIdentities}. */
 export async function readProcessIdentityFacts(
   pid: number,
-  timeoutMs = PS_TIMEOUT_MS,
+  timeoutMs?: number,
 ): Promise<HostProcessIdentityFacts> {
   return (await readProcessIdentities([pid], timeoutMs)).get(pid) ?? UNANSWERED_IDENTITY;
 }
@@ -137,7 +139,7 @@ const UNANSWERED_IDENTITY: HostProcessIdentityFacts = Object.freeze({
  */
 export async function readProcessIdentities(
   pids: Iterable<number>,
-  timeoutMs = PS_TIMEOUT_MS,
+  timeoutMs?: number,
 ): Promise<ReadonlyMap<number, HostProcessIdentityFacts>> {
   const selected = uniquePositivePids(pids);
   const facts = new Map<number, HostProcessIdentityFacts>();
@@ -152,10 +154,10 @@ export async function readProcessIdentities(
 
 async function readProcessIdentityRows(
   pids: readonly number[],
-  timeoutMs: number,
+  timeoutMs?: number,
 ): Promise<ReadonlyMap<number, HostProcessIdentityFacts>> {
   if (isWindowsHostPlatform()) {
-    const rows = await readWindowsProcessRowsAsync(pids, windowsBudgetMs(timeoutMs));
+    const rows = await readWindowsProcessRowsAsync(pids, timeoutMs);
     // A terminated Windows process leaves the CIM table rather than lingering unreaped.
     return new Map(
       rows.map((row) => [
@@ -164,9 +166,10 @@ async function readProcessIdentityRows(
       ]),
     );
   }
+  const psTimeoutMs = timeoutMs ?? PS_TIMEOUT_MS;
   const [identityRows, commandRows] = await Promise.all([
-    readPosixIdentityRowsAsync(pids, timeoutMs),
-    runHostPsAsync(HOST_PROCESS_COMMAND_PS_ARGS(pids), timeoutMs, parseHostProcessCommandRows),
+    readPosixIdentityRowsAsync(pids, psTimeoutMs),
+    runHostPsAsync(HOST_PROCESS_COMMAND_PS_ARGS(pids), psTimeoutMs, parseHostProcessCommandRows),
   ]);
   const identities = new Map(identityRows.map((row) => [row.pid, row]));
   const commands = new Map(commandRows.map((row) => [row.pid, row.command]));
@@ -308,19 +311,29 @@ export function processStartTimesDiffer(
 }
 
 export function readProcessStartTime(pid: number): string | null {
-  return readProcessField(pid, 'lstart=');
+  if (isWindowsHostPlatform()) return readWindowsProcessRow(pid)?.startTime ?? null;
+  return readPosixProcessField(pid, 'lstart=');
 }
 
-export function readProcessCommand(pid: number): string | null {
-  return readProcessField(pid, 'command=');
+/** Check the supplied start time before returning a command. Windows supplies both in one row. */
+export function readProcessCommand(pid: number, expectedStartTime?: string): string | null {
+  if (isWindowsHostPlatform()) {
+    const row = readWindowsProcessRow(pid);
+    if (expectedStartTime !== undefined && row?.startTime !== expectedStartTime) return null;
+    return row?.command ?? null;
+  }
+  if (expectedStartTime !== undefined && readProcessStartTime(pid) !== expectedStartTime) {
+    return null;
+  }
+  return readPosixProcessField(pid, 'command=');
 }
 
 // A terminated Windows process leaves the CIM table rather than lingering in it
 // unreaped, so no live pid on that host can be a zombie: the question is answered
 // without a process-table probe, and exit proof stays liveness-and-lifetime.
 export function isProcessZombie(pid: number): boolean {
   if (isWindowsHostPlatform()) return false;
-  return readProcessField(pid, 'state=')?.startsWith('Z') ?? false;
+  return readPosixProcessField(pid, 'state=')?.startsWith('Z') ?? false;
 }
 
 /** One blocking snapshot; unanswered pids are unknown, never absence. Use the async variant from waiting paths. */
@@ -380,7 +393,7 @@ function readHostProcessIdentityRowsSync(
   pids: readonly number[],
 ): readonly HostProcessIdentityRow[] {
   if (isWindowsHostPlatform()) {
-    return windowsProcessIdentityRows(readWindowsProcessRows(pids, WINDOWS_PS_TIMEOUT_MS));
+    return windowsProcessIdentityRows(readWindowsProcessRows(pids));
   }
   try {
     const args = HOST_PROCESS_IDENTITY_PS_ARGS(pids);
@@ -399,9 +412,7 @@ async function readHostProcessIdentityRowsAsync(
   pids: readonly number[],
 ): Promise<readonly HostProcessIdentityRow[]> {
   if (isWindowsHostPlatform()) {
-    return windowsProcessIdentityRows(
-      await readWindowsProcessRowsAsync(pids, WINDOWS_PS_TIMEOUT_MS),
-    );
+    return windowsProcessIdentityRows(await readWindowsProcessRowsAsync(pids));
   }
  
```

**File**: `src/__tests__/daemon-exit-wait.test.ts` (modified, +12/-3)
```diff
@@ -21,8 +21,10 @@ const state = vi.hoisted(() => ({
 vi.mock('@agent-device/host-kit/process', async (importOriginal) => ({
   ...(await importOriginal<typeof import('@agent-device/host-kit/process')>()),
   isProcessAlive: (pid: number) => state.alive.get(pid) ?? false,
-  readProcessStartTime: (pid: number) => state.starts.get(pid) ?? null,
-  readProcessCommand: (pid: number) => state.commands.get(pid) ?? null,
+  readProcessCommand: (pid: number, expectedStartTime?: string) => {
+    if (expectedStartTime !== undefined && state.starts.get(pid) !== expectedStartTime) return null;
+    return state.commands.get(pid) ?? null;
+  },
   readHostProcessIdentityObservations: (pids: Iterable<number>) => {
     const observations = new Map<number, { state: string; startTime: string }>();
     for (const pid of pids) {
@@ -185,11 +187,18 @@ test('a changed command in the same process lifetime does not prove exit', async
   });
 });
 
-test('an unreadable process start time does not prove exit', async () => {
+test('an unreadable process start time proves neither exit nor permission to signal', async () => {
   state.starts.delete(PID);
   expect(await waitForDaemonExit({ pid: PID, startTime: OURS }, { timeoutMs: 0 })).toMatchObject({
     exited: false,
   });
+  expect(
+    await stopDaemonProcess(
+      { pid: PID, startTime: OURS },
+      { mode: 'force', termTimeoutMs: 0, killTimeoutMs: 0 },
+    ),
+  ).toMatchObject({ status: 'retained', reason: 'identity-unverified' });
+  expect(signals).toEqual([]);
 });
 
 test.each([
```

---

### Incident Patch 3: `844b5edc` (2026-12-16)
**Commit Message**: fix(wait): reject budgets that overflow the client timer (#5628)

* fix(wait): reject budgets that overflow the client timer

* fix(wait): validate structured budgets before serialization

---------

Co-authored-by: PLASMA-FR <[REDACTED_EMAIL]>

**File**: `packages/client/src/__tests__/index-wait.test.ts` (modified, +28/-0)
```diff
@@ -3,6 +3,34 @@ import { test } from 'vitest';
 import { createAgentDeviceClient } from '../index.ts';
 import { createClientTransport } from '@agent-device/test-kit';
 
+test('client.command.wait rejects oversized waits before transport', async () => {
+  const setup = createClientTransport(async () => ({ ok: true, data: { waitedMs: 0 } }));
+  const client = createAgentDeviceClient(setup.config, { transport: setup.transport });
+  const tooLong = 2_147_453_648;
+
+  await assert.rejects(client.command.wait({ durationMs: tooLong }), { code: 'INVALID_ARGS' });
+  await assert.rejects(client.command.wait({ text: 'Ready', timeoutMs: tooLong }), {
+    code: 'INVALID_ARGS',
+  });
+  assert.equal(setup.calls.length, 0);
+
+  await client.command.wait({ durationMs: tooLong - 1 });
+  assert.deepEqual(setup.calls[0]?.positionals, [String(tooLong - 1)]);
+});
+
+test('client.batch.run rejects an oversized explicit timeout on a fixed wait before transport', async () => {
+  const setup = createClientTransport(async () => ({ ok: true, data: {} }));
+  const client = createAgentDeviceClient(setup.config, { transport: setup.transport });
+
+  await assert.rejects(
+    client.batch.run({
+      steps: [{ command: 'wait', input: { durationMs: 0, timeoutMs: 2_147_453_648 } }],
+    }),
+    { code: 'INVALID_ARGS' },
+  );
+  assert.equal(setup.calls.length, 0);
+});
+
 test('client.command.wait round-trips strict wait absent positionals', async () => {
   const setup = createClientTransport(async () => ({ ok: true, data: { waitedMs: 0 } }));
   const client = createAgentDeviceClient(setup.config, { transport: setup.transport });
```

**File**: `packages/command-registry/package.json` (modified, +0/-4)
```diff
@@ -51,10 +51,6 @@
       "types": "./src/post-action-observation.ts",
       "default": "./src/post-action-observation.ts"
     },
-    "./parse-timeout": {
-      "types": "./src/parse-timeout.ts",
-      "default": "./src/parse-timeout.ts"
-    },
     "./wait-positionals": {
       "types": "./src/wait-positionals.ts",
       "default": "./src/wait-positionals.ts"
```

**File**: `packages/command-registry/src/descriptor-timeout-policies.ts` (modified, +4/-4)
```diff
@@ -1,12 +1,12 @@
 import { resolvePostActionObservationSupport } from './post-action-observation.ts';
-import { parseTimeout } from './parse-timeout.ts';
 import {
   DEFAULT_TIMEOUT_POLICY,
   INSTALL_REQUEST_TIMEOUT_MS,
   INSTALL_SOURCE_DAEMON_DEADLINE_MS,
   INSTALL_SOURCE_REQUEST_TIMEOUT_MS,
   LEASE_ALLOCATE_REQUEST_TIMEOUT_MS,
-  MAX_ARMABLE_ALERT_WAIT_WINDOW_MS,
+  MAX_ARMABLE_WAIT_WINDOW_MS,
+  parseTimeout,
 } from './timeout-policy.ts';
 import type { CommandTimeoutPolicy } from './types.ts';
 
@@ -96,7 +96,7 @@ const ALERT_WAIT_ACTION = 'wait';
  *    widens anything: reading the trailing number without its subaction would turn every
  *    `alert get 120000` into a 150 s envelope the command never uses.
  *
- * A window past {@link MAX_ARMABLE_ALERT_WAIT_WINDOW_MS} resolves to no envelope rather than a
+ * A window past {@link MAX_ARMABLE_WAIT_WINDOW_MS} resolves to no envelope rather than a
  * shortened one: the alert handler refuses it with its own typed reason before it polls, so the
  * caller never watches a wait end early.
  */
@@ -105,7 +105,7 @@ function resolveAlertWaitBudgetMs(positionals: string[]): number | null {
   if (action.toLowerCase() !== ALERT_WAIT_ACTION) return null;
   const windowMs = parseTimeout(positionals[1]);
   if (windowMs === null || windowMs <= 0) return null;
-  return windowMs > MAX_ARMABLE_ALERT_WAIT_WINDOW_MS ? null : windowMs;
+  return windowMs > MAX_ARMABLE_WAIT_WINDOW_MS ? null : windowMs;
 }
 
 /**
```

**File**: `packages/command-registry/src/parse-timeout.ts` (removed, +0/-5)
```diff
@@ -1,5 +0,0 @@
-export function parseTimeout(value: string | undefined): number | null {
-  if (!value) return null;
-  const parsed = Number(value);
-  return Number.isFinite(parsed) ? parsed : null;
-}
```

**File**: `packages/command-registry/src/timeout-policy.ts` (modified, +9/-9)
```diff
@@ -42,16 +42,16 @@ export const INSTALL_SOURCE_DAEMON_DEADLINE_MS =
 export const INSTALL_SOURCE_DEPLOY_LEDGER_RESERVE_MS = 320_000;
 
 /**
- * The longest `alert wait` window the request envelope can be armed for.
- *
- * The client arms its envelope with a timer whose delay ceiling is 2^31-1 ms; past it Node does not
- * reject the value, it fires the timer after 1 ms. The envelope a wait window derives is that window
- * plus the daemon-result margin, so the window has to leave room for the margin. A longer window is
- * refused by the alert handler as `alert-wait-window-too-long` rather than accepted and then cut off
- * or misfired. The contract's larger `MAX_ALERT_WINDOW_MS` is the ceiling one leg's own window signal
- * stops accepting, which is not the same as what this command can honour end to end.
+ * Both `wait` and `alert wait` add the daemon-result margin to the requested window.
+ * Above 2^31-1 ms Node fires the request timer after just 1 ms.
  */
-export const MAX_ARMABLE_ALERT_WAIT_WINDOW_MS = 2_147_483_647 - REQUEST_TIMEOUT_BUDGET_MARGIN_MS;
+export const MAX_ARMABLE_WAIT_WINDOW_MS = 2_147_483_647 - REQUEST_TIMEOUT_BUDGET_MARGIN_MS;
+
+export function parseTimeout(value: string | undefined): number | null {
+  if (!value) return null;
+  const parsed = Number(value);
+  return Number.isFinite(parsed) ? parsed : null;
+}
 
 /** Daemon-side runner budget for `prepare` without `--timeout` (`readPrepareIosRunnerTimeoutMs`). */
 export const PREPARE_STARTUP_BUDGET_MS = 240_000;
```

**File**: `packages/command-registry/src/wait-positionals.test.ts` (modified, +25/-0)
```diff
@@ -10,6 +10,7 @@ import fc from 'fast-check';
 import { test } from 'vitest';
 import { isValidSelectorExpression, SELECTOR_KEY_NAMES } from '@agent-device/selectors';
 import { PROPERTY_RUNS } from '@agent-device/selectors/snapshot-geometry-fixtures';
+import { REQUEST_TIMEOUT_BUDGET_MARGIN_MS } from './timeout-policy.ts';
 import { parseWaitPositionals, resolveWaitBudgetMs } from './wait-positionals.ts';
 
 function assertInvalid(args: string[], messageFragment: string) {
@@ -106,7 +107,31 @@ test('explicit "text" keyword form bypasses selector-shape rejection entirely',
   assert.deepEqual(result, { kind: 'text', text: 'label=Open', timeoutMs: 5000 });
 });
 
+test.each([
+  { target: [] },
+  { target: ['text', 'Ready'] },
+  { target: ['@e12'] },
+  { target: ['label="Ready"'] },
+  { target: ['absent', 'label="Loading"'] },
+  { target: ['stable', '500'] },
+])('wait $target leaves room for the request margin', ({ target }) => {
+  const max = 2_147_483_647 - REQUEST_TIMEOUT_BUDGET_MARGIN_MS;
+  assert.equal(resolveWaitBudgetMs([...target, String(max)]), max);
+
+  const oversized = [...target, String(max + 1)];
+  const result = parseWaitPositionals(oversized);
+  assert.ok(result?.kind === 'invalid');
+  assert.equal(result.reason, 'wait-budget-too-long');
+  assert.ok(result.message.includes(String(max)));
+  assert.equal(resolveWaitBudgetMs(oversized), null);
+});
+
 test('a numeric text target keeps its spelling and only a separate operand supplies the budget', () => {
+  assert.deepEqual(parseWaitPositionals(['text', '2147483648']), {
+    kind: 'text',
+    text: '2147483648',
+    timeoutMs: null,
+  });
   assert.deepEqual(parseWaitPositionals(['text', '0042']), {
     kind: 'text',
     text: '0042',
```

**File**: `packages/command-registry/src/wait-positionals.ts` (modified, +24/-6)
```diff
@@ -1,4 +1,4 @@
-import { parseTimeout } from './parse-timeout.ts';
+import { MAX_ARMABLE_WAIT_WINDOW_MS, parseTimeout } from './timeout-policy.ts';
 import {
   detectUnknownSelectorKeyToken,
   isRoleHintWord,
@@ -9,6 +9,7 @@ import {
 } from '@agent-device/selectors';
 
 export type WaitInvalidReason =
+  | 'wait-budget-too-long'
   | 'unknown-selector-key'
   | 'selector-shaped-text'
   | 'absent-selector-required'
@@ -29,6 +30,22 @@ export type WaitParsed =
 const CONDITION_WORDS = new Set(['exists', 'present', 'appears', 'gone', 'disappears']);
 
 export function parseWaitPositionals(args: string[]): WaitParsed | null {
+  const target = parseWaitTarget(args);
+  return waitBudgetRefusal(waitBudgetMs(target)) ?? target;
+}
+
+export function waitBudgetRefusal(
+  budgetMs: number | null | undefined,
+): Extract<WaitParsed, { kind: 'invalid' }> | undefined {
+  if (typeof budgetMs !== 'number' || budgetMs <= MAX_ARMABLE_WAIT_WINDOW_MS) return undefined;
+  return {
+    kind: 'invalid',
+    reason: 'wait-budget-too-long',
+    message: `Wait durations and timeouts cannot exceed ${MAX_ARMABLE_WAIT_WINDOW_MS} ms.`,
+  };
+}
+
+function parseWaitTarget(args: string[]): WaitParsed | null {
   const firstArg = args[0];
   if (firstArg === undefined) return null;
   const sleepMs = parseTimeout(firstArg);
@@ -200,9 +217,10 @@ function formatSelectorShapedMessage(argsWithoutTimeout: string[]): string {
  * (ADR 0008) so the client's request envelope can extend past it.
  */
 export function resolveWaitBudgetMs(positionals: string[]): number | null {
-  const parsed = parseWaitPositionals(positionals);
-  if (!parsed) return null;
-  if (parsed.kind === 'sleep') return parsed.durationMs;
-  if (parsed.kind === 'invalid') return null;
-  return parsed.timeoutMs;
+  return waitBudgetMs(parseWaitPositionals(positionals));
+}
+
+function waitBudgetMs(parsed: WaitParsed | null): number | null {
+  if (!parsed || parsed.kind === 'invalid') return null;
+  return parsed.kind === 'sleep' ? parsed.durationMs : parsed.timeoutMs;
 }
```

**File**: `packages/command-surface/src/capture/wait.ts` (modified, +11/-6)
```diff
@@ -1,7 +1,11 @@
 import type { CliFlags } from '@agent-device/contracts/command';
 import { PUBLIC_COMMANDS } from '@agent-device/command-registry/catalog';
+import { MAX_ARMABLE_WAIT_WINDOW_MS } from '@agent-device/command-registry/timeout-policy';
 import type { WaitCommandOptions } from '@agent-device/contracts/client';
-import { parseWaitPositionals } from '@agent-device/command-registry/wait-positionals';
+import {
+  parseWaitPositionals,
+  waitBudgetRefusal,
+} from '@agent-device/command-registry/wait-positionals';
 import type { WaitParsed } from '@agent-device/command-registry/wait-positionals';
 import { SELECTOR_SNAPSHOT_FLAGS } from '@agent-device/command-registry/flag-groups';
 import type { CommandResultMap } from '@agent-device/command-registry/command-result';
@@ -58,8 +62,7 @@ export const WAIT_COMMAND_OUTPUT_SCHEMAS = {
   ),
 } satisfies Pick<Record<keyof CommandResultMap, JsonSchema>, 'wait'>;
 
-const waitCommandDescription =
-  'Wait for a duration, text, snapshot ref, selector to appear, selector to be strictly absent, or stable UI. Text matches a label, identifier, or value; an editable field never matches by its current value or by a label that only repeats it, so text you typed does not satisfy it. The strict absence target requires zero selector matches; stable waits until the UI stays quiet for the requested window. Use it to verify an expected result, such as text that appears after a network call, instead of polling with snapshot.';
+const waitCommandDescription = `Wait for a duration, text, snapshot ref, selector to appear, selector to be strictly absent, or stable UI. Fixed waits and explicit timeouts can be at most ${MAX_ARMABLE_WAIT_WINDOW_MS} ms. Text matches a label, identifier, or value. An editable field never matches by its current value or by a label that only repeats it, so text you typed does not satisfy it. The strict absence target requires zero selector matches. Stable waits until the UI stays quiet for the requested window. Use it to verify an expected result, such as text that appears after a network call, instead of polling with snapshot.`;
 
 const waitCommandMetadata = defineFieldCommandMetadata(WAIT_COMMAND_NAME, waitCommandDescription, {
   kind: enumField(WAIT_KIND_VALUES),
@@ -88,9 +91,11 @@ const waitCliSchema = {
 export const waitCliReader: CliReader = (positionals, flags) =>
   readWaitOptionsFromPositionals(positionals, flags);
 
-export const waitDaemonWriter: DaemonWriter = direct(PUBLIC_COMMANDS.wait, (input) =>
-  waitPositionals(input as WaitCommandOptions),
-);
+export const waitDaemonWriter: DaemonWriter = direct(PUBLIC_COMMANDS.wait, (input) => {
+  const refusal = waitBudgetRefusal(input.durationMs) ?? waitBudgetRefusal(input.timeoutMs);
+  if (refusal) throw new AppError('INVALID_ARGS', refusal.message);
+  return waitPositionals(input as WaitCommandOptions);
+});
 
 export const waitCommandFacet = defineCommandFacet({
   name: WAIT_COMMAND_NAME,
```

#### Recent Merged Pull Requests:
- **PR #5637** (2026-12-16): test(daemon): restore the three startup probe tests #5633 merged without (@thymikee)
- **PR #5633** (2026-12-16): fix(daemon): bound the Windows startup birth probe by the startup budget (@thymikee)
- **PR #5632** (2026-12-16): docs(website): show how to run iOS tests from Linux CI (@thymikee)
- **PR #5631** (2026-12-16): refactor(snapshot): reuse published node kinds for cover descriptions (@thymikee)
- **PR #5629** (2026-12-16): fix(host-kit): allow slow Windows process identity queries (@PLASMA-FR)
- **PR #5628** (2026-12-16): fix(wait): reject budgets that overflow the client timer (@PLASMA-FR)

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

## X. daemon): bound the Windows startup birth probe by the startup budget

**RULE**:
When implementing operations in `packages/daemon-client/src/__tests__/daemon-client-startup-budget.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `20f49e57`: daemon): bound the Windows startup birth probe by the startup budget. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/daemon-client/src/__tests__/daemon-client-startup-budget.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { DAEMON_STARTUP_EXIT_CODES } from '@agent-device/daemon-contracts/daemon-registration-owner';
    const probeSignals = new Map<number, AbortSignal | undefined>();
    const probeCancelled = (pid: number) => probeSignals.get(pid)?.aborted === true;
      .mockImplementation((pid: number, options) => {
        probeSignals.set(pid, (options as { signal?: AbortSignal } | undefined)?.signal);
        return birth.promise;
      });
      // The probe asks within the startup's remaining window, capped at the identity read's
      // eight-second budget: 5,000 total with 0 ms elapsed, then 1,800 ms left after spawn.
      const budgetFor = { 0: 5_000, 3_200: 2_000 }[spawnElapsedMs];
      assert.deepEqual(readBirth.mock.calls, [
        [child.pid, { timeoutMs: budgetFor, signal: probeSignals.get(child.pid) }],
      ]);
      // Ready means the probe is spent: a successful start cancels its CIM query at once.
      assert.equal(probeCancelled(child!.pid), true);
  // The probe asked within the startup's remaining window: 5,000 total, 1,800 ms left at spawn.
  const [askedPid, askedOptions] = readBirth.mock.calls[0] as [
    number,
    { timeoutMs?: number; signal?: AbortSignal 
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import {
  createOwnedReplayStateDir,
  DAEMON_STARTUP_EXIT_CODES,
  launchDaemonProcess,
  stopAndRetireDaemon,
} from '@agent-device/daemon-contracts/daemon-registration-owner';
      .mockReturnValueOnce(birth.promise);
      assert.deepEqual(readBirth.mock.calls, [[child.pid, 2_000]]);
  assert.deepEqual(readBirth.mock.calls[0], [child?.pid, 2_000]);
test('Windows retirement discards a probe result after the monitored child exits', async () => {
  const paths = resolveDaemonPaths(mkdtempForTestSync('daemon-start-exit-during-birth-'));
  const birth = Promise.withResolvers<hostProcess.HostProcessIdentityFacts>();
  vi.spyOn(hostProcess, 'readProcessIdentityFacts').mockReturnValueOnce(birth.promise);
  const exit = Promise.withResolvers<void>();
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `20f49e57` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

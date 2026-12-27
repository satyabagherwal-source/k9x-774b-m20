# Domain G — Architecture Intelligence: Architecture Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T10:10:09.464Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T10:10:09.464Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `feb52af8`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T10:07:31.324Z  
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
> **Harvest Timestamp**: 2026-12-27T10:07:31.316Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, wearables, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5906 stars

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #6034** (2026-12-27): **Replay drops snapshot --depth=2 and silently accepts a missing or invalid depth**
  *Symptoms*: A hand-written `.ad` snapshot step can capture more of the tree than requested. The CLI accepts `snapshot --depth=2 --raw` and sets both flags. Replay silently drops the depth limit. If the value is missing before `--raw`, replay drops both flags and proceeds.  ## Reproduction  On Linux with Node 24.22.3, from a checkout of main at b91562016468a82093a023aa04f606a739791a60 with dependencies installed, run the parser without a device.  ```sh node --input-type=module <<'JS' import { parseReplayScriptDetailed } from './packages/ad-script/src/index.ts'; for (const line of ['snapshot --depth=2 --raw','snapshot --depth --raw','snapshot -d -1','snapshot -d ""','snapshot -d 2.9 --raw','snapshot --depth 0']) {   try { console.log(line, JSON.stringify(parseReplayScriptDetailed(line).actions[0].flags)); }   catch (e) { console.log(line, e.code, e.message); } } JS ```  ## Actual output  ```text snapshot --depth=2 --raw {"snapshotRaw":true} snapshot --depth --raw {} snapshot -d -1 {} snapshot -d "" {"snapshotDepth":0} snapshot -d 2.9 --raw {"snapshotDepth":2,"snapshotRaw":true} snapshot --depth 0 {"snapshotDepth":0} ```  ## Expected behavior  Honor `--depth=2` just like `--depth 2` and `-d 2`, preserving neighboring flags. Report `INVALID_ARGS` for a missing, blank, nonnumeric, nonfinite or negative depth instead of silently changing the requested capture. Keep zero valid and round nonnegative fractions down as the CLI does. This concerns native `.ad` snapshot steps only. 

- **Issue #6032** (2026-12-27): **test writes JUnit reports to a literal ~/ directory inside the project**
  *Symptoms*: A successful `agent-device test` run can leave a CI collector looking in the wrong directory. The shell passes the tilde in `junit:~/reports/first.xml` through to the CLI because it occurs after `junit:`. The CLI treats it as a literal directory name, even though suite inputs and custom reporter paths recognize `~/`.  ## Reproduction  From a working directory distinct from the home directory, use a passing flow such as `login.ad` containing `wait 1`.  ```sh agent-device test login.ad --reporter 'junit:~/reports/first.xml' \   --report-junit '~/reports/alias.xml' --reporter junit:./reports/relative.xml --json ```  I reproduced this on Linux with Node 24.22.3 at b91562016468a82093a023aa04f606a739791a60, using the CLI entry point with an injected passing daemon response and isolated home and working directories.  ## Actual result  The CLI returns success. Both `first.xml` and `alias.xml` appear in `./~/reports/`. Only the relative report lands in the intended location.  ## Expected result  Both JUnit options should write these reports under `$HOME/reports/` on the CLI host without creating `./~/`. Ordinary relative and absolute destinations should keep working. No daemon changes are needed. 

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

### Incident Patch 1: `c5f77783` (2026-12-27)
**Commit Message**: fix(ios-runner): name both bar titles when back cannot confirm a pop (#5469)

* refactor(ios-runner): compile the back button pop decision on the macOS host lane

The navigation bar back state, the pop check after the tap and the bar
snapshot it reads are pure values, but they sat in the iOS-only block, so
their logic test ran only in the nightly simulator suite. Move them, and that
test, out of the block so the host lane runs it on every pull request. No
code changes.

* fix(ios-runner): confirm a back button pop by a bar title change that holds

Under backButtonDisplayMode .minimal on iOS 27, every back button reads
"Back". A pop between two pushed screens then keeps the bar count, the
back button count and the back button labels, so back pressed the
button, the screen popped, and back answered BACK_SWIPE_UNVERIFIED. Only
an unlabeled back button, such as the iPhone Duo's, had the bar titles in
its state.

The state now always holds the bar titles. Before the tap they must hold
still only under an unlabeled button, so a labeled button under a bar
that retitles itself is still pressed. After the tap a change of the bar
count, the back button count or a label still confirms at once

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunner/AgentDeviceRunnerAppFixtures.m` (modified, +15/-1)
```diff
@@ -64,7 +64,7 @@ @interface AgentDeviceRunnerFixtureViewController : AgentDeviceRunnerViewControl
 // so the bar shows UIKit's system back button; the interactive pop is off, so only that button can
 // pop it. `--blocked-back` keeps that button but replaces its action, so pressing it navigates
 // nowhere. `--shifting-back` makes that press move the bar down instead, so the back button moves
-// without any navigation. `--ticking-title` counts the detail screen's title down every 0.2 s, as a timer does (`--fast-ticking-title`: every 0.02 s),
+// without any navigation, and `--retitling-back` makes it change the title once instead. `--ticking-title` counts the detail screen's title down every 0.2 s, as a timer does (`--fast-ticking-title`: every 0.02 s),
 // so its bar changes without any navigation. `--custom-back-item` instead puts a bar button titled
 // "Back" on the root, which is not the system back button and must never be pressed.
 // `--floating-back` hides the bar's back button and floats an unlabeled one in the screen's content
@@ -74,6 +74,9 @@ @interface AgentDeviceRunnerFixtureViewController : AgentDeviceRunnerViewControl
 // bottom of the detail screen, which is not the system back button; `--moving-content-back` also moves
 // it every 0.05 s; `--top-content-back` puts it just below the bar instead. The root's label reports
 // what happened. `--alert-back` makes the back press present an alert over the screen instead of popping.
+// `--same-back-title` sets `backButtonDisplayMode = .minimal` on the root and the detail screen and
+// pushes a third screen. On iOS 27 every such back button reads "Back", so a pop between the two
+// pushed screens keeps the back button's label and only the bar title changes.
 @interface AgentDeviceBackNavigationFixture : UINavigationController <UINavigationControllerDelegate>
 @property(nonatomic, strong) UILabel *status;
 @property(nonatomic, strong) NSTimer *titleTimer;
@@ -109,9 +112,12 @@ - (instancetype)initWithCustomBackItem:(BOOL)customBackItem blockedBack:(BOOL)bl
     if (blockedBack) {
       if (@available(iOS 16.0, *)) {
         BOOL shifting = [NSProcessInfo.processInfo.arguments containsObject:@"--shifting-back"];
+        BOOL retitling = [NSProcessInfo.processInfo.arguments containsObject:@"--retitling-back"];
         __weak UINavigationController *weakSelf = self;
+        __weak UIViewController *weakDetail = detail;
         detail.navigationItem.backAction = [UIAction actionWithHandler:^(__kindof UIAction *action) {
           if (shifting) weakSelf.additionalSafeAreaInsets = UIEdgeInsetsMake(30, 0, 0, 0);
+          if (retitling) weakDetail.title = @"Unsaved changes";
         }];
       }
     }
@@ -192,6 +198,14 @@ - (instancetype)initWithCustomBackItem:(BOOL)customBackItem blockedBack:(BOOL)bl
       }];
     }
     [self pushViewController:detail animated:NO];
+    if ([NSProcessInfo.processInfo.arguments containsObject:@"--same-back-title"]) {
+      root.navigationItem.backButtonDisplayMode = UINavigationItemBackButtonDisplayModeMinimal;
+      detail.navigationItem.backButtonDisplayMode = UINavigationItemBackButtonDisplayModeMinimal;
+      UIViewController *third = [UIViewController new];
+      third.title = @"Third";
+      third.view.backgroundColor = UIColor.systemIndigoColor;
+      [self pushViewController:third animated:NO];
+    }
   }
   return self;
 }
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Models.swift` (modified, +6/-0)
```diff
@@ -846,13 +846,19 @@ struct ErrorPayload: Codable {
   /// buttons' labels, so the caller can name one with `--label`.
   var alertTitle: String? = nil
   var alertButtons: [String]? = nil
+  /// Only on an iOS `BACK_SWIPE_UNVERIFIED` after a back button tap whose only visible effect was a
+  /// new navigation bar title: that title before the tap and after it.
+  var barTitleBefore: String? = nil
+  var barTitleAfter: String? = nil
   private enum CodingKeys: String, CodingKey {
     case code
     case message
     case hint
     case dismissControls
     case alertTitle
     case alertButtons
+    case barTitleBefore
+    case barTitleAfter
   }
 
   static func targetAppUnavailable(bundleId: String?) -> ErrorPayload {
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Navigation.swift` (modified, +153/-89)
```diff
@@ -262,8 +262,8 @@ extension RunnerTests {
     case .changed(let evidence):
       trace.poppedBy = evidence
       return .performed
-    case .unchanged: return .unconfirmed(Self.navigationBarBackUnverified)
-    case .hung: return .unconfirmed(Self.navigationBarBackHungConfirmation)
+    case .unchanged(let retitle): return .unconfirmed(Self.navigationBarBackUnverified(retitle: retitle))
+    case .hung(let retitle): return .unconfirmed(Self.navigationBarBackHungConfirmation(retitle: retitle))
     }
   }
 
@@ -294,62 +294,35 @@ extension RunnerTests {
     }
   }
 
-  /// The number of navigation bars, the labels of the system back buttons in tree order, and the
-  /// frames of those buttons. The buttons' labels and frames must agree for a still bar before the tap.
-  /// Bar titles are part of the state only for a back button with no label, such as the iPhone Duo's
-  /// floating one, which shows no pop on its own: the state then holds each bar's title (its
-  /// identifier, which UIKit sets to the title, or its label when the identifier is empty), the titles
-  /// must agree before the tap, and a title change after it shows a pop. For a labeled button titles
-  /// are left out, because a bar can retitle itself, such as a countdown, without any navigation. The
-  /// state read decides this itself, so the state before the tap and each one after it follow one rule.
-  /// Limit: on the Duo no structural signal shows every pop (closed, the button and one bar stay after
-  /// a pop). So under an unlabeled button a bar that retitles itself can be misread as a pop: one that
-  /// retitles more slowly than the still check samples passes it, and after the tap a single changed
-  /// read counts as a pop for the whole confirmation window.
-  struct NavigationBarBackState: Equatable {
-    var barCount: Int
-    let backButtonLabels: [String]
-    let backButtonFrames: [CGRect]
-    var barTitles: [String] = []
-
-    var hasUnlabeledBackButton: Bool { backButtonLabels.contains(where: \.isEmpty) }
-
-    func hasSameButtons(as other: NavigationBarBackState) -> Bool {
-      backButtonLabels == other.backButtonLabels && backButtonFrames == other.backButtonFrames
-    }
-
-    /// Whether a pop can show in a later read of this rule: every back button has a label, or a bar
-    /// has a title. Without it a tap could not be confirmed, so it is not sent.
-    var canShowAPop: Bool { !hasUnlabeledBackButton || barTitles.contains { !$0.isEmpty } }
-  }
-
-  /// Whether the bar after the tap shows a pop: the bar count, the back button count, a back
-  /// button label, or, for a back button with no label, a bar title changed. Frames are left out: a
-  /// tap that navigates nowhere can still move the button, such as by a large-title collapse or a bar button that appears. A pop that keeps the
-  /// same back button labels and bar count answers unverified, except under an unlabeled button,
-  /// where a title change shows it.
-  static func navigationBarBackPopped(from before: NavigationBarBackState, to after: NavigationBarBackState) -> Bool {
-    after.barCount != before.barCount || after.backButtonLabels != before.backButtonLabels
-      || after.barTitles != before.barTitles
-  }
-
   /// The pause between two reads of the bar, and how long reads may start, both before the tap
   /// while the bar settles and after it while the pop is confirmed. Only a bar that never holds
   /// still, or a tap that did not navigate, spends the whole budget.
   static let navigationBarBackReadInterval: TimeInterval = 0.05
   static let navigationBarBackReadBudgetMs = 1000.0
 
-  static let navigationBarBackUnverified = ErrorPayload(
-    code: RunnerWireErrorCode.backSwipeUnverified,
-    message: "back pressed the navigation bar back button, but the navigation bar's back buttons did not change within 1 s or on one more read after it. This is an unknown outcome.",
-    hint: "Take a snapshot to see where the app is."
-  )
+  /// `retitle` is the bar title change the reads after the tap saw, when it was the only change.
+  static func navigationBarBackUnverified(retitle: NavigationBarRetitle?) -> ErrorPayload {
+    let change = retitle.map { " Only the bar title changed, from \"\($0.before)\" to \"\($0.after)\"." } ?? ""
+    return ErrorPayload(
+      code: RunnerWireErrorCode.backSwipeUnverified,
+      message: "back pressed the navigation bar back button, but the navigation bar's back buttons did not change within 1 s or on one more read after it.\(change) This is an unknown outcome.",
+      hint: "Take a snapshot to see where the app is.",
+      barTitleBefore: retitle?.before,
+      barTitleAfter: retitle?.after
+    )
+  }
 
-  static let navigationBarBackHungConfirmation = ErrorPayload(
-    code: RunnerWireErrorCode.backSwipeUnverified,
-    message: "back pressed the navigation bar back button, but an XCTest query on the navigation bar hung afterwards. This is an unknown outcome.",
-    hint: "Take a snapsh
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/UnitTests/RunnerTests+ModelsTests.swift` (modified, +3/-1)
```diff
@@ -12,7 +12,9 @@ extension RunnerTests {
       retryableFailure: .targetAppUnavailable,
       dismissControls: [DismissControlPayload(label: "Close", identifier: "close", pressBy: .label)],
       alertTitle: "Allow notifications?",
-      alertButtons: ["Don’t Allow", "Allow"]
+      alertButtons: ["Don’t Allow", "Allow"],
+      barTitleBefore: "Third",
+      barTitleAfter: "Detail"
     )
     let encoded = try JSONEncoder().encode(payload)
     let object = try XCTUnwrap(JSONSerialization.jsonObject(with: encoded) as? [String: Any])
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/UnitTests/RunnerTests+NavigationTests.swift` (modified, +154/-27)
```diff
@@ -135,6 +135,42 @@ extension RunnerTests {
     XCTAssertTrue(["moving", "unreadable"].contains(lastNavigationBarBackTraceForTesting?.found ?? ""), "the lookup never holds still")
   }
 
+  /// Back buttons under `backButtonDisplayMode = .minimal` all read "Back" on iOS 27, so a pop between
+  /// two pushed screens changes only the bar title. That is no proof of a pop, so back reports an
+  /// unknown outcome with both titles.
+  @MainActor
+  func testInAppBackReportsBothBarTitlesWhenTheBackButtonKeepsItsLabel() throws {
+    guard #available(iOS 27.0, *) else { throw XCTSkip("the minimal back button reads \"Back\" as measured on iOS 27") }
+    _ = try launchBackNavigationFixture(["--agent-device-back-navigation-bar", "--same-back-title"])
+    defer { endBackFixture() }
+
+    try assertBackReportsARetitle(from: "Third", to: "Detail")
+    XCTAssertTrue(app.navigationBars["Detail"].exists, "the screen did pop")
+  }
+
+  @MainActor
+  private func assertBackReportsARetitle(from before: String, to after: String) throws {
+    guard case .unconfirmed(let payload) = try performInAppBack(app: app) else {
+      return XCTFail("a bar title change alone must not confirm a back button tap")
+    }
+    XCTAssertEqual(payload.code, RunnerWireErrorCode.backSwipeUnverified)
+    XCTAssertEqual(payload.barTitleBefore, before)
+    XCTAssertEqual(payload.barTitleAfter, after)
+    XCTAssertTrue(payload.message.contains("Only the bar title changed, from \"\(before)\" to \"\(after)\"."), payload.message)
+    XCTAssertEqual(lastNavigationBarBackTraceForTesting?.pressed, true)
+    XCTAssertEqual(lastNavigationBarBackTraceForTesting?.confirmed, "no")
+  }
+
+  /// A labeled back button under a bar that retitles itself every 0.02 s is still pressed: only an
+  /// unlabeled button needs still titles.
+  @MainActor
+  func testInAppBackPressesALabeledBackButtonUnderAFastTickingBarTitle() throws {
+    let status = try launchBackNavigationFixture(["--agent-device-back-navigation-bar", "--fast-ticking-title"])
+    defer { endBackFixture() }
+
+    try assertBackPressesTheButtonAndPops(status, "a labeled back button under a ticking bar title must be pressed")
+  }
+
   /// An in-content button identified `BackButton` is no candidate: the bar's own back button is still
   /// the one pressed, not counted as ambiguous.
   @MainActor
@@ -252,6 +288,18 @@ extension RunnerTests {
     XCTAssertEqual(app.navigationBars.buttons.matching(identifier: Self.navigationBarBackButtonIdentifier).count, 1)
   }
 
+  /// A screen that refuses to close and changes its title once, which then holds, is not a navigation:
+  /// back reports an unknown outcome with both titles.
+  @MainActor
+  func testInAppBackDoesNotCreditAHeldRetitleToABlockedBackButton() throws {
+    guard #available(iOS 16.0, *) else { throw XCTSkip("UINavigationItem.backAction needs iOS 16") }
+    _ = try launchBackNavigationFixture(["--agent-device-back-navigation-bar", "--blocked-back", "--retitling-back"])
+    defer { endBackFixture() }
+
+    try assertBackReportsARetitle(from: "Detail", to: "Unsaved changes")
+    XCTAssertEqual(app.navigationBars.buttons.matching(identifier: Self.navigationBarBackButtonIdentifier).count, 1)
+  }
+
   /// A back button that only moves after the tap is not a navigation: a tap that navigates nowhere
   /// but shifts the bar, as a large-title collapse does, reports an unknown outcome.
   @MainActor
@@ -333,6 +381,26 @@ extension RunnerTests {
     XCTAssertEqual(lastNavigationBarBackTraceForTesting?.confirmed, "hung")
   }
 
+  /// A title change read before a query hangs is still reported with the hung answer.
+  @MainActor
+  func testInAppBackKeepsTheRetitleReadBeforeAHungQuery() throws {
+    guard #available(iOS 16.0, *) else { throw XCTSkip("UINavigationItem.backAction needs iOS 16") }
+    _ = try launchBackNavigationFixture(["--agent-device-back-navigation-bar", "--blocked-back", "--retitling-back"])
+    defer { endBackFixture() }
+    defer { navigationBarQueryForTesting = nil }
+
+    let outcome = try expectingHungQueryRecorded {
+      navigationBarQueryForTesting = { $0 == .finalConfirmation ? Self.hungQueryIssue : nil }
+      return try performInAppBack(app: app)
+    }
+
+    guard case .unconfirmed(let payload) = outcome else { return XCTFail("a hung confirmation must not read as performed") }
+    XCTAssertEqual(payload.code, RunnerWireErrorCode.backSwipeUnverified)
+    XCTAssertEqual(payload.barTitleBefore, "Detail")
+    XCTAssertEqual(payload.barTitleAfter, "Unsaved changes")
+    XCTAssertEqual(lastNavigationBarBackTraceForTesting?.confirmed, "hung")
+  }
+
   /// A pop that the back buttons alone show sends no bar query, so a bar query that would fail or hang
   /// after the tap cannot turn it unverified.
   @MainActor
@@ -943,33 +1011,6 @@ extension RunnerTests {
     XCTAssertTrue(Self.navigationBarBackState(state, holdsButton: snapshotButton, geometry: fullScreen))
   }
 
-  /// After the tap, only 
```

**File**: `apple/runner/RUNNER_PROTOCOL.md` (modified, +17/-11)
```diff
@@ -155,27 +155,33 @@ synthesized tap only when all of these hold:
 No other button counts, whatever its label.
 
 The state is the number of navigation bars, the labels of the candidates in tree order,
-and the frames of those buttons. The runner reads one XCTest snapshot per button. Bar titles are not
-part of the state, because a bar can retitle itself (a countdown) without navigating. One exception
-applies: a state with a candidate that has no label, such as the Duo's, also holds the title of
-each bar. The title is the bar's identifier, which UIKit sets to the title, or its label when the
-identifier is empty. The label of such a button cannot show a pop. The state read applies this rule
-itself, so the state before the tap and each state after it follow it. The state before the tap must
+the frames of those buttons, and the title of each bar. The runner reads one XCTest snapshot per
+button. For a labeled button, bar titles are not evidence of a pop, because a bar can retitle itself
+(a countdown) without navigating. A
+candidate that has no label, such as the Duo's, cannot show a pop by its label, so its bar titles
+count. The title is the bar's identifier, which UIKit sets to the title, or its label when the
+identifier is empty. The state before the tap must
 hold still: the bar count and, with an unlabeled button, the titles must agree between the first
 round and the live read, so a title that changes on its own is never still. When such a state has no
 non-empty title, the pop could not be confirmed, so nothing is tapped and the runner swipes
 (`found=unprovable`). After the tap the runner reads that state again with a 0.05 s pause between
-reads. Only these changes from the state read before the tap answer `ok`: the number of bars, the
-number of `BackButton` buttons (such as none at the root), a `BackButton` label, or, for an
+reads. Only these changes from the state read before the tap answer `ok`: the number of bars,
+the number of `BackButton` buttons (such as none at the root), a `BackButton` label, or, for an
 unlabeled button, a bar title. Each read takes the `BackButton` buttons first. When the candidates'
 labels before the tap are not a subsequence of every `BackButton` label in tree order, no bars can
 keep them, so the read answers `ok` without a bar query, and a bar read that would fail or hang
 cannot turn that answer into `BACK_SWIPE_UNVERIFIED`.
+When only a bar title changed under a labeled button, the read is never evidence of a pop. The
+runner answers `BACK_SWIPE_UNVERIFIED` with `barTitleBefore` and `barTitleAfter`, and the message names
+both. They are the text the first changed bar shows, before the tap and in the last readable read after
+it, also when a later query hangs. Both keys are absent when the bar did not show one title in each read. Under
+`backButtonDisplayMode = .minimal` on iOS 27, every back button reads "Back", so a pop between two
+pushed screens changes nothing else. A screen that refuses to close and retitles itself reads the
+same. The daemon publishes both titles in `details`.
 Frames are left out after the tap, because a tap that navigates nowhere can still move the button
 (a large-title collapse, a bar button that appears). A pop that keeps the same `BackButton` labels
-and bar count, such as one between two screens whose back buttons have the same title, answers
-`BACK_SWIPE_UNVERIFIED`; so can a pop on a back button whose title updates itself, misread as a
-navigation. Under an unlabeled button the same misread applies to a bar that retitles itself:
+and bar count answers `BACK_SWIPE_UNVERIFIED`; so can a pop on a back button whose title
+updates itself, misread as a navigation. Under an unlabeled button the same misread applies to a bar that retitles itself:
 after the tap, any single changed title read within the confirmation window answers `ok`. No change, or reads that fail, answer `BACK_SWIPE_UNVERIFIED`; a delivered tap is
 never followed by the swipe. Before and after the tap, reads start for up to 1 s each, checked
 before each button's snapshot and each bar's snapshot; the live read before the tap counts as a read of
```

**File**: `packages/apple-runner/src/__tests__/runner-contract-response.test.ts` (modified, +23/-0)
```diff
@@ -176,3 +176,26 @@ test('VoiceOver refuses to read while it cannot verify the session app owns the
   assert.equal(error.details?.reason, 'voiceover_app_not_foreground');
   assert.equal(error.details?.dispatched, 'no');
 });
+
+describe('back bar titles', () => {
+  const titles = { barTitleBefore: 'Product', barTitleAfter: 'Automation' };
+  const refusal = (code: string, error: object) =>
+    buildRunnerResponseError({ ok: false, error: { code, message: 'back', ...error } }).details;
+
+  test('an unverified back publishes the title before and after the tap', () => {
+    const details = refusal('BACK_SWIPE_UNVERIFIED', titles);
+    assert.equal(details?.reason, 'back_swipe_unverified');
+    assert.equal(details?.barTitleBefore, 'Product');
+    assert.equal(details?.barTitleAfter, 'Automation');
+  });
+
+  test('another code, or a missing title, publishes neither', () => {
+    for (const details of [
+      refusal('BACK_SWIPE_NO_CHANGE', titles),
+      refusal('BACK_SWIPE_UNVERIFIED', { barTitleBefore: 'Product' }),
+    ]) {
+      assert.equal(details !== undefined && 'barTitleBefore' in details, false);
+      assert.equal(details !== undefined && 'barTitleAfter' in details, false);
+    }
+  });
+});
```

**File**: `packages/apple-runner/src/runner-contract.ts` (modified, +20/-0)
```diff
@@ -511,6 +511,8 @@ export type RunnerResponsePayload = {
     dismissControls?: unknown;
     alertTitle?: unknown;
     alertButtons?: unknown;
+    barTitleBefore?: unknown;
+    barTitleAfter?: unknown;
   };
   data?: unknown;
 };
@@ -581,6 +583,23 @@ export function readAlertChoiceRefusal(
   };
 }
 
+/**
+ * The navigation bar title before and after an iOS `back` tap, when that title was the only change
+ * the runner saw. A screen that refuses to close can retitle its bar too, so the outcome stays
+ * unknown. Other codes, and a pair with a missing title, publish nothing.
+ */
+function readBackBarTitles(
+  runnerErrorCode: string | undefined,
+  error: RunnerResponsePayload['error'],
+  scrubText: (text: string) => string,
+): Readonly<{ barTitleBefore?: string; barTitleAfter?: string }> {
+  if (runnerErrorCode !== ('BACK_SWIPE_UNVERIFIED' satisfies RunnerTableErrorCode)) return {};
+  const before = error?.barTitleBefore;
+  const after = error?.barTitleAfter;
+  if (typeof before !== 'string' || typeof after !== 'string') return {};
+  return { barTitleBefore: scrubText(before), barTitleAfter: scrubText(after) };
+}
+
 /** The refusal hint once dismiss controls are known; the runner's own hint otherwise. */
 function backDismissHint(controls: readonly BackDismissControl[]): string | undefined {
   const [only] = controls;
@@ -643,6 +662,7 @@ export function buildRunnerResponseError(
     ...classification.details,
     ...(dismissControls.length > 0 ? { dismissControls } : {}),
     ...readAlertChoiceRefusal(runnerErrorCode, payload.error),
+    ...readBackBarTitles(runnerErrorCode, payload.error, text),
     xcodebuild: {
       exitCode: 1,
       stdout: '',
```

---

### Incident Patch 2: `fea3e832` (2026-12-27)
**Commit Message**: fix(ios): verify the target above an oversized accessibility child (#5744)

* test(ios): pin the receiver chain past an oversized hidden child (#5533)

* fix(ios): read the receiver walk past an unnamed cover that overflows the target (#5533)

* fix(ios): confirm the parent run past an unnamed cover by target identity only (#5533)

* fix(ios): require the target's own position for the parent run past a cover (#5533)

* refactor(daemon): extract the reachable reading and the past-cover check from the classifier (#5744)

* test(ios): factor the cover-lab probe and pin the hit evidence (#5744)

* test(ios): pin the walk stop at a named cover (#5744)

* fix(ios): trim cover names the way the classifier does and correct the run docs (#5744)

* docs(ios): say the named overlay ends the search and name the run bound (#5744)

* docs(adr): note the refusal-path cost of the past-cover reads (#5744)

* fix(ios): confirm a press by the accessibility element that owns the touch

The first accessibility element on the live walk is what the snapshot lists
for the touch. It confirms a label-only target under its own oversized child,
and a link drawn by its paragraph. A parent that only shares the 

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunner/AgentDeviceRunnerAppFixtures.m` (modified, +82/-0)
```diff
@@ -630,6 +630,70 @@ - (void)updateTextEntryWriteBackStatus {
                      (unsigned long)self.textEntryTotalEdits];
 }
 
+// One 18x18 container carrying an identity, with an accessibility-hidden 18x18 decoration box
+// inside it that holds a 23.6x23.6 glyph centered on the container: the glyph overflows the
+// container by 2.8 pt on every side, so the hit test at the container's centre answers the glyph,
+// which carries no identity of its own. The container takes the tap through its gesture
+// recognizer, as a Pressable takes a tap on its own decoration. `withOverlay` adds an independent
+// 60x60 control over the container's centre, so the overlay, not the container, receives the tap.
+- (void)addCoverLabContainerWithIdentifier:(NSString *)identifier
+                                     label:(NSString *)label
+                                   originY:(CGFloat)originY
+                               withOverlay:(BOOL)withOverlay {
+  UIView *container = [[UIView alloc] initWithFrame:CGRectMake(40, originY, 18, 18)];
+  container.isAccessibilityElement = YES;
+  container.accessibilityIdentifier = identifier;
+  container.accessibilityLabel = label;
+  [container addGestureRecognizer:[[UITapGestureRecognizer alloc]
+                                      initWithTarget:self
+                                      action:@selector(agentDeviceCoverLabContainerTapped:)]];
+  [self.view addSubview:container];
+
+  UIView *decoration = [[UIView alloc] initWithFrame:CGRectMake(0, 0, 18, 18)];
+  decoration.accessibilityElementsHidden = YES;
+  [container addSubview:decoration];
+
+  UIView *glyph = [[UIView alloc] initWithFrame:CGRectMake(-2.8, -2.8, 23.6, 23.6)];
+  glyph.layer.borderColor = UIColor.separatorColor.CGColor;
+  glyph.layer.borderWidth = 0.42;
+  [decoration addSubview:glyph];
+
+  if (withOverlay) {
+    UIView *overlay = [[UIView alloc] initWithFrame:CGRectMake(19, originY - 21, 60, 60)];
+    overlay.isAccessibilityElement = YES;
+    overlay.accessibilityIdentifier = @"cover-lab-overlay";
+    overlay.accessibilityLabel = @"Cover lab overlay";
+    [overlay addGestureRecognizer:[[UITapGestureRecognizer alloc]
+                                      initWithTarget:self
+                                      action:@selector(agentDeviceCoverLabOverlayTapped:)]];
+    [self.view addSubview:overlay];
+  }
+}
+
+// A 40x40 container with an identifier and a tap handler that is no accessibility element. Its small
+// accessible text sits in an unnamed 46x46 wrapper that overflows the container by 3 pt on every side.
+- (void)addCoverLabTextContainer {
+  UIView *container = [[UIView alloc] initWithFrame:CGRectMake(120, 200, 40, 40)];
+  container.accessibilityIdentifier = @"cover-lab-text-container";
+  [container addGestureRecognizer:[[UITapGestureRecognizer alloc]
+                                      initWithTarget:self
+                                      action:@selector(agentDeviceCoverLabContainerTapped:)]];
+  UIView *wrapper = [[UIView alloc] initWithFrame:CGRectMake(-3, -3, 46, 46)];
+  UILabel *text = [[UILabel alloc] initWithFrame:CGRectMake(13, 13, 20, 20)];
+  text.text = @"Go";
+  [wrapper addSubview:text];
+  [container addSubview:wrapper];
+  [self.view addSubview:container];
+}
+
+- (void)agentDeviceCoverLabContainerTapped:(UITapGestureRecognizer *)recognizer {
+  self.label.text = @"container tapped";
+}
+
+- (void)agentDeviceCoverLabOverlayTapped:(UITapGestureRecognizer *)recognizer {
+  self.label.text = @"overlay tapped";
+}
+
 - (void)presentAlertFixtureReplacement:(BOOL)replacement {
   NSArray<NSString *> *arguments = NSProcessInfo.processInfo.arguments;
   BOOL sameTitle = [arguments containsObject:@"--agent-device-alert-same-title"];
@@ -1185,6 +1249,24 @@ - (void)viewDidLoad {
     }
   }
 
+  // `--agent-device-cover-lab` builds the #5533 descendant shape twice: an 18x18 container whose
+  // accessibility-hidden decoration overflows it by a 23.6x23.6 glyph, once alone, where the
+  // glyph is the target's own child, and once under an independent overlay control, whose name
+  // ends the search before any parent run is read.
+  if ([NSProcessInfo.processInfo.arguments containsObject:@"--agent-device-cover-lab"]) {
+    self.label.accessibilityIdentifier = @"cover-lab-status";
+    self.label.text = @"cover lab";
+    [self addCoverLabContainerWithIdentifier:@"cover-lab-descendant"
+                                       label:@"Cover lab descendant"
+                                     originY:200
+                                 withOverlay:NO];
+    [self addCoverLabContainerWithIdentifier:@"cover-lab-overlay-target"
+                                       label:@"Cover lab overlay target"
+                                     originY:320
+                                 withOverlay:YES];
+    [self addCoverLabTextContainer];
+  }
+
   if ([NSProcessInfo.processInfo.arguments containsObject:@"--agent-device-text-entry-regression"]) {
     BOOL di
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerAXSnapshotBridge.h` (modified, +15/-6)
```diff
@@ -111,18 +111,27 @@ FOUNDATION_EXPORT NSString *const RunnerAXSnapshotCustomActionsBlockedKey;
 
 /// The element that testmanagerd hit-tests at a screen point, then its accessibility ancestors,
 /// nearest first. Each entry holds `rect` and, when set, `identifier`, `label`, `automationType`
-/// (`XCUIElement.ElementType` raw value), and `isRemote` (when the element belongs to a process
-/// other than `appProcessID`). While no remote element has been seen, the walk ends at the first
+/// (`XCUIElement.ElementType` raw value), `isElement` (whether it is an accessibility element; absent
+/// when unreported), and `isRemote` (when the element belongs to a process other than
+/// `appProcessID`). While no remote element has been seen, the walk ends at the first
 /// element larger than `targetFrame` that holds it; once a remote element is seen, it keeps
-/// walking up through in-process ancestors to the root so host offsets match snapshots. Call it
-/// on the main thread. Nil when the hit test or any read fails, when the walk visits
-/// `RunnerAXTouchReceiverMaxElements` (128) elements without ending, or when it does not end
-/// within one second.
+/// walking up through in-process ancestors to the root so host offsets match snapshots. When the
+/// element that holds the target has no identifier or label, the walk reads up to
+/// `RunnerAXTouchReceiverPastCoverReads` (8) more parents, because the target's own child can
+/// overflow it (#5533). That run is best-effort: a failed read or the deadline ends it, and the
+/// elements read so far still answer. Call it on the main thread. Nil when the hit test or a read
+/// before that run fails, when the walk visits `RunnerAXTouchReceiverMaxElements` (128) elements
+/// without ending, or when it does not end within one second.
 + (nullable NSArray<NSDictionary<NSString *, id> *> *)touchReceiverChainAtPoint:(CGPoint)point
                                                                     targetFrame:(CGRect)targetFrame
                                                                    appProcessID:(NSInteger)appProcessID
   NS_SWIFT_NAME(touchReceiverChain(at:targetFrame:appProcessID:));
 
+/// Whether an attribute value carries a name: an NSString that trims to something. The walk uses
+/// it so a whitespace-only identifier or label does not end the search past a cover, matching the
+/// classifier's trimmed comparison.
++ (BOOL)hasNormalizedText:(nullable id)value NS_SWIFT_NAME(hasNormalizedText(_:));
+
 /// The frontier-extension loop, exposed for the runner unit bundle: a frontier whose element
 /// vanished or whose re-rooted request fails must count as missed, never as drained.
 + (nullable NSDictionary *)extendSnapshotFrontiers:(NSMutableArray<RunnerAXSnapshotFrontier *> *)frontiers
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerAXSnapshotBridge.m` (modified, +45/-4)
```diff
@@ -37,6 +37,12 @@
 static const NSUInteger RunnerAXTouchReceiverMaxElements = 128;
 // Points by which an element's frame may miss the target's and still hold it.
 static const CGFloat RunnerAXTouchReceiverFrameTolerance = 1.0;
+// Parent reads the walk makes past an unnamed element that holds a larger-than-target frame: the
+// target's own overflowing child can be that element (#5533), and the target then sits above it.
+// Bounded so a real cover above the target stays a short read; at the bound the run is cut short
+// and the chain still answers — a target reached within the reads made is still confirmed, and one
+// beyond them leaves the refusal the cover earned.
+static const NSUInteger RunnerAXTouchReceiverPastCoverReads = 8;
 
 // The AX call is a synchronous XPC round trip that cannot be cancelled once issued, so the
 // timeout above only frees the caller — the call keeps running. Containment needs both parts:
@@ -833,27 +839,37 @@ + (nullable NSDictionary *)attributes:(NSArray<NSString *> *)attributes
   NSString *elementTypeKey = @"XC_kAXXCAttributeElementType";
   NSString *automationTypeKey = @"XC_kAXXCAttributeAutomationType";
   NSString *elementBaseTypeKey = @"XC_kAXXCAttributeElementBaseType";
+  NSString *isElementKey = @"XC_kAXXCAttributeIsElement";
   NSArray *attributes = @[
     identifierKey,
     labelKey,
     frameKey,
     parentKey,
     elementTypeKey,
     automationTypeKey,
+    isElementKey,
   ];
   // One deadline bounds the hit test and every read of the walk.
   NSDate *deadline = [NSDate dateWithTimeIntervalSinceNow:RunnerAXTouchReceiverTimeout];
   NSMutableArray<NSDictionary<NSString *, id> *> *chain = [NSMutableArray array];
   NSString *stage = @"limit";
   BOOL seenRemote = NO;
+  BOOL pastCover = NO;
+  NSUInteger pastCoverReads = 0;
   id current = [self elementAtPoint:point before:deadline];
   if (nil == current) {
     stage = @"hit-test";
   }
   while (nil != current && chain.count < RunnerAXTouchReceiverMaxElements) {
+    if (pastCover && ++pastCoverReads > RunnerAXTouchReceiverPastCoverReads) {
+      return chain;
+    }
     NSDictionary *values = [self attributes:attributes ofElement:current before:deadline];
     CGRect frame = CGRectNull;
     if (nil == values || ![self readFrame:values[frameKey] into:&frame]) {
+      if (pastCover) {
+        return chain;
+      }
       stage = deadline.timeIntervalSinceNow <= 0 ? @"timeout" : @"read";
       break;
     }
@@ -884,6 +900,10 @@ + (nullable NSDictionary *)attributes:(NSArray<NSString *> *)attributes
     if (isRemote) {
       entry[@"isRemote"] = @YES;
     }
+    id isElement = values[isElementKey];
+    if ([isElement isKindOfClass:NSNumber.class]) {
+      entry[@"isElement"] = @([isElement boolValue]);
+    }
     // Metal-backed virtual accessibility trees (such as PHPickerViewController's grid canvas)
     // hit-test to an unnamed MTKView whose AX parent is the identified UIAccessibilityElement
     // container holding the virtual targets. Record that container so admission can confirm
@@ -920,20 +940,41 @@ + (nullable NSDictionary *)attributes:(NSArray<NSString *> *)attributes
       }
     }
     [chain addObject:entry];
+    if (nil == parent || [parent isKindOfClass:NSNull.class]) {
+      return chain;
+    }
     // While no remote element has been seen, stop at the first element larger than `targetFrame`
     // that holds it. Once a remote element is seen, keep walking up through in-process ancestors
-    // so the snapshot rule sees any non-fullscreen host behind a full-screen bridge.
-    if ((!seenRemote && [self frame:frame holdsLargerThanTargetFrame:targetFrame]) || nil == parent ||
-        [parent isKindOfClass:NSNull.class]) {
-      return chain;
+    // so the snapshot rule sees any non-fullscreen host behind a full-screen bridge. An unnamed
+    // element can be the target's own overflowing child (#5533), so a bounded parent run follows
+    // it. Whether that run holds the target is the classifier's call, made from identity.
+    if (!seenRemote && !pastCover && [self frame:frame holdsLargerThanTargetFrame:targetFrame]) {
+      if ([self hasNormalizedText:identifier] || [self hasNormalizedText:label]) {
+        return chain;
+      }
+      pastCover = YES;
     }
     current = parent;
   }
+  if (pastCover) {
+    return chain;
+  }
   NSLog(@"AGENT_DEVICE_RUNNER_TOUCH_RECEIVER_FAILED stage=%@ read=%lu", stage,
         (unsigned long)chain.count);
   return nil;
 }
 
+// The walk's name test, matching the classifier's normalizedText: a value that trims to nothing is
+// no name, so a whitespace-only identifier or label does not end the search past a cover.
++ (BOOL)hasNormalizedText:(nullable id)value
+{
+  if (![value isKindOfClass:NSString.class]) {
+    return NO;
+  }
+  return [[(NSString *)value stringByTrimmingCharactersInSet:NSCharacterSet.whitespaceAndNewlineCharacterSet]
+             length] > 0;
+}
+
 + (BOOL)readFrame:(id)value into:(CGRect *)fra
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Interaction.swift` (modified, +32/-12)
```diff
@@ -539,8 +539,9 @@ extension RunnerTests {
     )
   }
 
-  /// The pre-dispatch touch receiver read: what testmanagerd hit-tests at the tap point, walked up to
-  /// the first element that holds the target's frame. Snapshot rects and tap points are in the app's
+  /// The pre-dispatch touch receiver read: what testmanagerd hit-tests at the tap point, walked up
+  /// to the first element that holds the target's frame, plus a bounded parent run past an unnamed
+  /// such element (#5533). Snapshot rects and tap points are in the app's
   /// space and the hit test is in screen space, so the read is measured only while the app fills
   /// the screen.
   @MainActor
@@ -561,26 +562,34 @@ extension RunnerTests {
       at: point,
       targetFrame: targetFrame,
       appProcessID: appPid
-    ), let elements = Self.normalizedTouchReceiverChain(
+    ), let reading = Self.normalizedTouchReceiverReading(
       chain,
       targetFrame: targetFrame,
       viewport: .reported(box: fullScreenFrame, interfaceOrientation: interfaceOrientation)
     ) {
-      return Response(ok: true, data: DataPayload(receiverRead: "measured", receiverChain: elements))
+      return Response(
+        ok: true,
+        data: DataPayload(
+          receiverRead: "measured",
+          receiverChain: reading.chain,
+          receiverPastCover: reading.pastCover.isEmpty ? nil : reading.pastCover
+        )
+      )
     }
 #endif
     return Response(ok: true, data: DataPayload(receiverRead: "failed"))
   }
 
   /// Normalizes a hit-first `touchReceiver` chain through `SnapshotGeometrySpace.normalized` so
   /// remote elements are compared in the same screen space as the published target rect, then
-  /// truncates at the first normalized frame that holds `targetFrame` and is larger than it.
-  static func normalizedTouchReceiverChain(
+  /// splits it after the first normalized frame that holds `targetFrame` and is larger than it. What
+  /// follows an unnamed cover is the parent run past it (#5533); a named cover has none.
+  static func normalizedTouchReceiverReading(
     _ chain: [[String: Any]],
     targetFrame: CGRect,
     viewport: SnapshotViewport
-  ) -> [TouchReceiverElementPayload]? {
-    if chain.isEmpty { return [] }
+  ) -> (chain: [TouchReceiverElementPayload], pastCover: [TouchReceiverElementPayload])? {
+    if chain.isEmpty { return ([], []) }
     let decoded = chain.compactMap(TouchReceiverElementPayload.init)
     guard decoded.count == chain.count else { return nil }
     let rawNodes = chain.reversed().enumerated().map { position, entry -> RawAXNode in
@@ -610,6 +619,7 @@ extension RunnerTests {
     let tolerance: CGFloat = 1.0
     var result: [TouchReceiverElementPayload] = []
     result.reserveCapacity(decoded.count)
+    var cover: Int?
     for (element, node) in zip(decoded, normalized.reversed()) {
       let dx = node.rect.x - element.rect.x
       let dy = node.rect.y - element.rect.y
@@ -630,16 +640,26 @@ extension RunnerTests {
           identifier: element.identifier,
           label: element.label,
           rect: node.rect,
-          virtualContainer: shiftedContainer
+          virtualContainer: shiftedContainer,
+          isElement: element.isElement,
+          type: node.type.isEmpty ? nil : node.type
         )
       )
-      if frameHoldsLargerThan(node.rect.cgRect, targetFrame: targetFrame, tolerance: tolerance) {
-        break
+      if cover == nil, frameHoldsLargerThan(node.rect.cgRect, targetFrame: targetFrame, tolerance: tolerance) {
+        cover = result.count - 1
       }
     }
-    return result
+    guard let cover else { return (result, []) }
+    let chain = Array(result[...cover])
+    guard !RunnerAXSnapshotBridge.hasNormalizedText(result[cover].identifier),
+      !RunnerAXSnapshotBridge.hasNormalizedText(result[cover].label)
+    else { return (chain, []) }
+    return (chain, Array(result[(cover + 1)...].prefix(touchReceiverPastCoverReads)))
   }
 
+  /// `RunnerAXTouchReceiverPastCoverReads`. A remote walk reads to the root, so the run is cut here.
+  private static let touchReceiverPastCoverReads = 8
+
   private static func frameHoldsLargerThan(
     _ frame: CGRect,
     targetFrame: CGRect,
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Models.swift` (modified, +16/-2)
```diff
@@ -653,8 +653,12 @@ struct DataPayload: Codable {
   /// not fill the screen, or `failed` when the hit test or a read failed.
   var receiverRead: String?
   /// The element hit-tested at the point, then its ancestors, nearest first, up to the first
-  /// one whose frame holds the target's frame.
+  /// one whose frame holds the target's frame. The chain never grows past that element.
   var receiverChain: [TouchReceiverElementPayload]?
+  /// The bounded parent run read past an unnamed element that holds the target's frame (#5533):
+  /// a child of the target can overflow it, and the target then sits above the cover. Reported
+  /// apart from `receiverChain`, which keeps exactly the walk that ends at the cover.
+  var receiverPastCover: [TouchReceiverElementPayload]?
 }
 
 private func decodeTouchReceiverRect(_ raw: Any?) -> SnapshotRect? {
@@ -694,17 +698,25 @@ struct TouchReceiverElementPayload: Codable, Equatable {
   let label: String?
   let rect: SnapshotRect
   let virtualContainer: TouchReceiverVirtualContainerPayload?
+  /// Whether this is an accessibility element, which hides its descendants. Nil when unreported.
+  let isElement: Bool?
+  /// The element type as snapshots publish it. Nil when unreported.
+  let type: String?
 
   init(
     identifier: String?,
     label: String?,
     rect: SnapshotRect,
-    virtualContainer: TouchReceiverVirtualContainerPayload? = nil
+    virtualContainer: TouchReceiverVirtualContainerPayload? = nil,
+    isElement: Bool? = nil,
+    type: String? = nil
   ) {
     self.identifier = identifier
     self.label = label
     self.rect = rect
     self.virtualContainer = virtualContainer
+    self.isElement = isElement
+    self.type = type
   }
 
   init?(_ entry: [String: Any]) {
@@ -715,6 +727,8 @@ struct TouchReceiverElementPayload: Codable, Equatable {
     self.virtualContainer = (entry["virtualContainer"] as? [String: Any]).flatMap(
       TouchReceiverVirtualContainerPayload.init
     )
+    self.isElement = entry["isElement"] as? Bool
+    self.type = nil
   }
 }
 
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/UnitTests/RunnerTests+InteractionTests.swift` (modified, +135/-6)
```diff
@@ -352,6 +352,133 @@ extension RunnerTests {
       XCTAssertEqual(response.data?.receiverRead, "measured")
       let chain = try XCTUnwrap(response.data?.receiverChain)
       XCTAssertTrue(chain.contains { $0.label == element.label }, "\(chain)")
+      XCTAssertTrue(chain.contains { $0.isElement == true }, "\(chain)")
+    }
+
+    /// Probes the centre of the cover-lab container with `identifier`: the measured chain that
+    /// ends at the first element holding the target frame, the parent run past an unnamed cover,
+    /// and the target frame the probe means to reach.
+    @MainActor
+    func measuredCoverLabReading(
+      identifier: String
+    ) throws -> (
+      chain: [TouchReceiverElementPayload],
+      pastCover: [TouchReceiverElementPayload]?,
+      targetFrame: CGRect
+    ) {
+      let container = app.descendants(matching: .any)[identifier]
+      XCTAssertTrue(container.waitForFixtureExistence(timeout: appExistenceTimeout))
+      let targetFrame = container.frame
+      let response = probeTouchReceiver(
+        app: app,
+        point: CGPoint(x: targetFrame.midX, y: targetFrame.midY),
+        targetFrame: targetFrame
+      )
+      XCTAssertEqual(response.data?.receiverRead, "measured")
+      return (
+        try XCTUnwrap(response.data?.receiverChain),
+        response.data?.receiverPastCover,
+        targetFrame
+      )
+    }
+
+    /// #5533: a child that overflows its container and is hidden from accessibility answers the hit
+    /// test at the container's centre. The walk reports the bounded parent run past that unnamed
+    /// cover apart from the chain, and the run reaches the container that carries the target's
+    /// identity.
+    @MainActor
+    func testTouchReceiverReadPastAnOversizedHiddenChildReachesItsContainer() throws {
+      app.launchArguments = ["--agent-device-cover-lab"]
+      app.launch()
+      defer {
+        invalidateCachedTarget(reason: "unit_test_cleanup")
+        app.terminate()
+      }
+      let (chain, pastCover, targetFrame) = try measuredCoverLabReading(
+        identifier: "cover-lab-descendant"
+      )
+      let hit = try XCTUnwrap(chain.first)
+      // Explicit evidence the hit is the overflowing glyph: it holds the container's frame and is
+      // larger, carries no identifier, and the run past it is nonempty.
+      XCTAssertTrue(
+        hit.rect.cgRect.contains(targetFrame),
+        "the hit must hold the target frame: \(hit.rect)"
+      )
+      XCTAssertGreaterThan(hit.rect.width, targetFrame.width)
+      XCTAssertGreaterThan(hit.rect.height, targetFrame.height)
+      XCTAssertNil(hit.identifier, "the hit is the overflowing glyph: \(chain)")
+      XCTAssertEqual(hit.isElement, false, "a hidden glyph reports that it is no accessibility element: \(chain)")
+      let run = try XCTUnwrap(pastCover)
+      XCTAssertFalse(run.isEmpty)
+      XCTAssertEqual(chain.count, 1, "the chain keeps exactly the walk that ends at the cover: \(chain)")
+      XCTAssertTrue(
+        run.contains { $0.identifier == "cover-lab-descendant" && $0.isElement == true },
+        "the parent run must reach the container above the glyph: \(run)"
+      )
+    }
+
+    /// An accessible text inside the overflowing wrapper does not end the walk: the identified
+    /// container that takes the tap sits above the wrapper.
+    @MainActor
+    func testTouchReceiverReadPastAnOversizedWrapperWithAccessibleTextReachesItsContainer() throws {
+      app.launchArguments = ["--agent-device-cover-lab"]
+      app.launch()
+      defer {
+        invalidateCachedTarget(reason: "unit_test_cleanup")
+        app.terminate()
+      }
+      XCTAssertTrue(app.staticTexts["Go"].waitForFixtureExistence(timeout: appExistenceTimeout))
+      let response = probeTouchReceiver(
+        app: app, point: CGPoint(x: 140, y: 220), targetFrame: CGRect(x: 120, y: 200, width: 40, height: 40))
+      let chain = try XCTUnwrap(response.data?.receiverChain)
+      XCTAssertEqual(chain.first?.label, "Go", "\(chain)")
+      XCTAssertEqual(chain.first?.isElement, true, "\(chain)")
+      XCTAssertEqual(chain.last?.rect, SnapshotRect(x: 117, y: 197, width: 46, height: 46), "\(chain)")
+      XCTAssertEqual(response.data?.receiverPastCover?.first?.identifier, "cover-lab-text-container")
+    }
+
+    /// The same shape under a named independent overlay: the walk ends at that named cover, so no
+    /// parent run is read at all, and the press stays refused as covered.
+    @MainActor
+    func testTouchReceiverReadPastAnOversizedHiddenChildStopsAtAnIndependentOverlay() throws {
+      app.launchArguments = ["--agent-device-cover-lab"]
+      app.launch()
+      defer {
+        invalidateCachedTarget(reason: "unit_test_cleanup")
+        app.terminate()
+      }
+      let (chain, pastCover, targetFrame) = try measuredCoverLabReading(
+        identifier: "cover-lab-overlay-target"
+      )
+      let hit = try XCTUnwrap(chain.first)
+      // The overlay holds 
```

**File**: `docs/adr/0039-pre-dispatch-admission.md` (modified, +3/-2)
```diff
@@ -44,7 +44,8 @@ The touch receiver read is the one exception to this rule ([#5367](https://githu
 On an iPhone or iPad, simulator or physical, each press or click on a daemon-resolved element target gets one live hit test at the tap point, idle or not.
 Long-press, fill and hover do not run the read, so their no-growth rule below holds.
 Document order is not z-order, so no capture shows what covers the target. Only a live hit test shows it.
-The read walks from the hit element up to the first element that holds the target, not the whole tree.
+The read walks from the hit element up to the first element that holds the target, not the whole tree. When that element carries no identity of its own, the walk reads a bounded parent run past it — at most eight parent reads: the target's own overflowing child can hold the target's frame, and stopping there refused a press whose touch reaches the target (#5533). The run is reported apart from the walked chain and confirms the target only through a matching nonempty identifier at the target's own position within the capture band; a label alone never confirms it, because a common parent above an independent overlay can carry the target's label. Every entry below the matched target, in the chain and in the run, must be proven no accessibility element or be static text, or the run confirms nothing: a control there takes the touch itself. So an identified container whose accessible child is an image or another non-text element is still refused, as on main. The first accessibility element of the walk is the exception ([#5758](https://github.com/callstack/agent-device/issues/5758)): it hides its descendants from the snapshot, so it is what the snapshot lists for the touch. It confirms the target when it has the target's identifier, label and position. A common parent is a container, not an accessibility element, so it confirms nothing. An element that does not report which it is ends the search. Static text draws its inline links and buttons, so a hit on the captured parent text confirms them. The live hit must be static text with the same label, hold the captured text, and report no other identifier. The bound, the 128-element total, a failed probe read, or the deadline cut the run short: the reading answers with the chain and the partial run, so a truncated run still confirms the target when it reached it, and one that did not leaves the refusal the cover earned. The run costs at most eight extra bounded reads. They run before a press refuses under an unnamed cover (scrim, modal backdrop, plain overlay), and also on an uncovered press inside a larger unnamed view. There they added about 2 ms per press on a simulator, and the walk keeps reading ancestors past an element with another nonempty identifier even though the classifier cuts the run there; the physical-device cost of those reads is unmeasured.
+Accepted limits: the read proves which element the snapshot would list, not which handler runs. A second control with the target's label and frame, and no other identifier, confirms the target. So does a nested control without an identifier that is hidden from accessibility and handles the press itself. Both hold with and without an oversized child. An independent text overlay that repeats the paragraph's whole text at the same position is taken for the paragraph, like a replacement control. A link that moved inside unchanged text also confirms, because the hit reports the text's frame and not the link's.
 On a physical iPhone over Wi-Fi, the read took a median of 25 ms (max 30, N=13) against a median tap of 943 ms ([#5370](https://github.com/callstack/agent-device/pull/5370)).
 
 **Receiver verdicts.** Another receiver refuses with `target_covered`. A nested touch control refuses with `target_not_hittable` instead, because revealing it is the recovery.
@@ -75,4 +76,4 @@ The read and the tap are separate runner requests, so an overlay that appears be
 Presses that skip admission, including coordinate presses, get no receiver read.
 Partial custom covers (#4347) are detected at the tap point on an iPhone or iPad only. Safe regions for coordinate-authored trajectories stay open. Admission gives them a place but does not solve them.
 
-Decision history: 2026-12-03, the cost rule gained the touch receiver exception ([#5367](https://github.com/callstack/agent-device/issues/5367)), because no capture shows z-order. 2026-12-04, the read extends to physical iPhones and iPads after hardware measurement.
+Decision history: 2026-12-03, the cost rule gained the touch receiver exception ([#5367](https://github.com/callstack/agent-device/issues/5367)), because no capture shows z-order. 2026-12-04, the read extends to physical iPhones and iPads after hardware measurement. 2026-12-19, the walk reads a bounded parent run past an unnamed cover, so a target's overflowing child no longer refuses as covered ([#5533](https://github.com/callstack/agent-device/issues/5533)). 2026-12-27, the fir
```

**File**: `examples/test-app/app/cover-lab.tsx` (added, +10/-0)
```diff
@@ -0,0 +1,10 @@
+import { AppFrame } from '../src/components';
+import { CoverLabScreen } from '../src/screens/CoverLabScreen';
+
+export default function CoverLabRoute() {
+  return (
+    <AppFrame>
+      <CoverLabScreen />
+    </AppFrame>
+  );
+}
```

---

### Incident Patch 3: `feb52af8` (2026-12-27)
**Commit Message**: fix(daemon): release a device claim that no session holds on close (#5888)

* fix(daemon): name a working recovery for a device claim that no session holds

* fix(daemon): release a device claim that no session holds on close

* fix(daemon): free an abandoned device claim only through close

* fix(daemon): name the exact device in the printed close and free the claim after a live session

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(daemon): keep the printed close on its device under a session lock

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(daemon): print the platform with the device and release only the exact claim

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* fix(daemon): keep the printed close from moving to another session on every platform

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Michał Pierzchała <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `packages/contracts/src/device-inventory.ts` (modified, +2/-1)
```diff
@@ -154,7 +154,8 @@ function deviceInventoryGroupForDevice(device: DeviceInfo): DeviceInventoryGroup
  * device. Replay reads them to tell an infrastructure conflict from a script failure.
  */
 export const DEVICE_CLAIM_CONFLICT_REASONS = {
-  // A live session in another workspace or daemon owns the device.
+  // A live session in another workspace or daemon owns the device, or a failed operation left a
+  // claim that its running daemon can still release.
   liveOwner: { reason: 'DEVICE_CLAIM_LIVE_OWNER' },
   // The owner is reclaimable (its process exited, or a newer daemon replaced it, even if the replaced daemon still runs), and its resources still need settling before the claim is released.
   recoveryPending: { reason: 'DEVICE_CLAIM_RECOVERY_PENDING' },
```

**File**: `packages/daemon-contracts/src/daemon-registration.ts` (modified, +7/-0)
```diff
@@ -317,3 +317,10 @@ export function isSupersededDaemonOwner(owner: OwnerIdentity & { stateDir: strin
   const registered = readRegisteredDaemonIdentity(resolveDaemonPaths(owner.stateDir).infoPath);
   return registered !== null && ownerIdentityDiffers(registered, owner);
 }
+
+/** Whether a client that addresses `owner`'s state dir reaches that daemon. */
+export function isDaemonOwnerReachable(owner: OwnerIdentity & { stateDir: string }): boolean {
+  if (owner.pid === process.pid) return true;
+  const registered = readRegisteredDaemonIdentity(resolveDaemonPaths(owner.stateDir).infoPath);
+  return registered !== null && !ownerIdentityDiffers(registered, owner);
+}
```

**File**: `packages/daemon-contracts/src/device-claim-inspection.ts` (modified, +53/-6)
```diff
@@ -3,6 +3,7 @@ import path from 'node:path';
 import type { EnvMap } from '@agent-device/kernel/source-value';
 import {
   canonicalDeviceId,
+  deviceIdentityFlag,
   devicesOverlap,
   hostDeviceIdOf,
   matchesPlatformSelector,
@@ -16,15 +17,57 @@ import {
   readHostProcessIdentityObservationsAsync,
 } from '@agent-device/host-kit/process';
 
-import { isSupersededDaemonOwner } from './daemon-registration.ts';
+import { isDaemonOwnerReachable, isSupersededDaemonOwner } from './daemon-registration.ts';
 import { resolveDeviceClaimRoot } from '@agent-device/host-kit/path-resolution';
 import { claimFileNameMatchesDeviceSelector } from './device-claim-paths.ts';
-import { decodeStoredDeviceClaimResult, type DeviceClaim } from './device-claim-record.ts';
+import {
+  decodeStoredDeviceClaimResult,
+  isAbandonedDeviceClaim,
+  type DeviceClaim,
+} from './device-claim-record.ts';
 
 export const INCONSISTENT_DEVICE_CLAIM_RECOVERY_NOTE =
   'No supported automatic repair; inspect or move this file only after all users stopped.';
 
-export type DeviceClaimClassification = OwnerLiveness | 'inconsistent' | 'owner-daemon-superseded';
+/**
+ * The `close` that releases an abandoned claim, addressed to its recorded session and device in the
+ * owning daemon. It also ends a session of that name on that device, and is refused while the name
+ * belongs to a session elsewhere. Undefined where no client can reach that daemon, or where it would
+ * refuse the caller.
+ */
+export function abandonedDeviceClaimReleaseCommand(
+  claim: DeviceClaim,
+  quoteWord: (value: string) => string,
+): string | undefined {
+  const owner = {
+    pid: claim.ownerPid,
+    startTime: claim.ownerStartTime,
+    stateDir: claim.stateDir,
+  };
+  if (!claim.unleasedLocal || !isDaemonOwnerReachable(owner)) return undefined;
+  const { family, id } = claim.device;
+  const identityFlag = deviceIdentityFlag(family);
+  return [
+    'agent-device close',
+    // The explicit platform overrides an environment default that would refuse the device flag.
+    `--platform ${family}`,
+    ...(identityFlag ? [`--${identityFlag} ${quoteWord(id)}`] : []),
+    // A strip lock from the environment would move the close to a live session on another platform.
+    '--session-lock reject',
+    `--session ${quoteWord(claim.session)}`,
+    `--state-dir ${quoteWord(claim.stateDir)}`,
+  ].join(' ');
+}
+
+/**
+ * Whose the device is. `live` holds it for a session or a running request; `abandoned` holds it for
+ * neither, in a daemon that can still release it.
+ */
+export type DeviceClaimClassification =
+  | OwnerLiveness
+  | 'abandoned'
+  | 'inconsistent'
+  | 'owner-daemon-superseded';
 
 /** One inspected claim file. */
 export type InspectedDeviceClaim = {
@@ -272,9 +315,10 @@ function classifyInspectedClaim(
   // release it. #2031: a replaced daemon keeps running and keeps its claim, but
   // clients reach the successor published for its state dir instead, so the
   // claim names a session no `session list` reports and no `close` can reach.
-  const superseded =
-    liveness === 'live' && isSupersededDaemonOwner({ ...owner, stateDir: claim.stateDir });
-  return { ...entry, classification: superseded ? 'owner-daemon-superseded' : liveness };
+  if (liveness !== 'live') return { ...entry, classification: liveness };
+  if (isSupersededDaemonOwner({ ...owner, stateDir: claim.stateDir }))
+    return { ...entry, classification: 'owner-daemon-superseded' };
+  return { ...entry, classification: isAbandonedDeviceClaim(claim) ? 'abandoned' : 'live' };
 }
 
 /** Claims hidden by the default status view and exposed through `device status --stale`. */
@@ -288,6 +332,7 @@ export function deviceClaimRequiresStaleInspection(
     case 'owner-daemon-superseded':
       return true;
     case 'live':
+    case 'abandoned':
     case 'unknown':
     case 'inconsistent':
       return false;
@@ -312,6 +357,7 @@ const DEVICE_CLAIM_REFUSAL_REASONS: Readonly<
   Record<DeviceClaimClassification, DeviceClaimRefusalReason>
 > = Object.freeze({
   live: 'live-owner',
+  abandoned: 'live-owner',
   'owner-process-reused': 'owner-pid-reused',
   'owner-state-dir-gone': 'owner-process-still-running',
   unknown: 'owner-liveness-unknown',
@@ -349,6 +395,7 @@ export function deviceClaimOwnerCannotRelease(classification: DeviceClaimClassif
     case 'owner-daemon-superseded':
       return true;
     case 'live':
+    case 'abandoned':
     case 'owner-process-reused':
     case 'owner-state-dir-gone':
     case 'unknown':
```

**File**: `packages/daemon-contracts/src/device-claim-record.ts` (modified, +5/-0)
```diff
@@ -68,6 +68,11 @@ export type DeviceClaimSessionOwnership = {
   ownerStartTime: string | null;
 };
 
+/** An abandoned claim holds the device for nobody, so it grants no authority and fences no daemon. */
+export function isAbandonedDeviceClaim(claim: DeviceClaim): boolean {
+  return claim.abandonedAtMs !== undefined;
+}
+
 /** The ownership token carried by a persisted claim record. */
 export function ownershipFromClaim(claim: DeviceClaim): DeviceClaimSessionOwnership {
   return {
```

**File**: `packages/daemon-contracts/src/device-claim-settlement.ts` (modified, +1/-5)
```diff
@@ -21,6 +21,7 @@ import {
 } from './device-claim-reboot.ts';
 import { resolveDeviceClaimPath } from './device-claim-paths.ts';
 import {
+  isAbandonedDeviceClaim,
   ownershipFromClaim,
   type DeviceClaim,
   type DeviceClaimOwnerKind,
@@ -219,11 +220,6 @@ export function isClaimOwnedByThisDaemon(
   );
 }
 
-/** An abandoned claim holds the device for nobody, so it grants no authority and fences no daemon. */
-export function isAbandonedDeviceClaim(claim: DeviceClaim): boolean {
-  return claim.abandonedAtMs !== undefined;
-}
-
 export function isAbandonedClaimOfThisDaemon(
   claim: DeviceClaim,
   stateDir: string,
```

**File**: `packages/daemon-contracts/src/device-claims.ts` (modified, +21/-1)
```diff
@@ -34,13 +34,13 @@ import { resolveDeviceClaimRoot } from '@agent-device/host-kit/path-resolution';
 import { canonicalLocalDeviceKey, resolveDeviceClaimPath } from './device-claim-paths.ts';
 import {
   DEVICE_CLAIM_SCHEMA_VERSION,
+  isAbandonedDeviceClaim,
   ownershipFromClaim,
   transientDeviceClaimSession,
   type DeviceClaim,
   type DeviceClaimSessionOwnership,
 } from './device-claim-record.ts';
 import {
-  isAbandonedDeviceClaim,
   isAbandonedClaimOfThisDaemon,
   isClaimOwnedByThisDaemon,
   inspectExistingClaimSettlement,
@@ -59,6 +59,7 @@ export {
 export { withDeviceClaimLockHeld } from './device-claim-store.ts';
 export {
   INCONSISTENT_DEVICE_CLAIM_RECOVERY_NOTE,
+  abandonedDeviceClaimReleaseCommand,
   deviceClaimOwnerCannotRelease,
   deviceClaimRefusalReason,
   deviceClaimRequiresStaleInspection,
@@ -71,6 +72,7 @@ export type {
   DeviceClaimSelectors,
   InspectedDeviceClaim,
 } from './device-claim-inspection.ts';
+export { ownershipFromClaim } from './device-claim-record.ts';
 export type { DeviceClaim } from './device-claim-record.ts';
 export type { TakenOverDeviceClaim } from './device-claim-reboot.ts';
 export type { DeviceClaimReconciler } from './device-claim-settlement.ts';
@@ -655,6 +657,8 @@ export type DeviceClaimStaleReleaseOutcome = {
   session?: string;
   workspace?: string;
   stateDir?: string;
+  /** The refused claim, for a caller that names its recovery. */
+  claim?: DeviceClaim;
 };
 
 /**
@@ -693,6 +697,7 @@ async function releaseInspectedStaleClaim(
           session: claim.session,
           workspace: claim.workspace,
           stateDir: claim.stateDir,
+          claim,
         }
       : {}),
   };
@@ -804,6 +809,21 @@ export async function abandonDeviceClaim(
   );
 }
 
+/** The claims this daemon abandoned under one session address, which its `close` may clear. */
+export function findAbandonedDeviceClaims(params: {
+  session: string;
+  stateDir: string;
+  selectors: DeviceClaimSelectors;
+  env: EnvMap;
+}): DeviceClaim[] {
+  const owner = readCurrentOwnerIdentity();
+  return readDeviceClaimEntries(params.selectors, params.env).flatMap(({ claim }) =>
+    claim?.session === params.session && isAbandonedClaimOfThisDaemon(claim, params.stateDir, owner)
+      ? [claim]
+      : [],
+  );
+}
+
 /**
  * What a renewal found when the claim was no longer the one this session holds: the record that
  * took the device, or nothing at all when the claim is gone.
```

**File**: `packages/daemon/src/core/session-selector.ts` (modified, +2/-1)
```diff
@@ -2,6 +2,7 @@ import type { CommandFlags } from '@agent-device/contracts/command';
 import { AppError } from '@agent-device/kernel/errors';
 import type { SessionRef, SessionState } from './session-state.ts';
 import {
+  isApplePlatform,
   isIosFamily,
   isSerialAddressablePlatform,
   matchesDeviceNameSelector,
@@ -63,7 +64,7 @@ export function listSessionSelectorConflicts(
     mismatches.push({ key: 'target', value: flags.target });
   }
 
-  if (flags.udid && (!isIosFamily(device) || flags.udid !== device.id)) {
+  if (flags.udid && (!isApplePlatform(device.platform) || flags.udid !== device.id)) {
     mismatches.push({ key: 'udid', value: flags.udid });
   }
 
```

**File**: `packages/daemon/src/resources/device/__tests__/device-claim-conflict.test.ts` (modified, +51/-0)
```diff
@@ -1,13 +1,16 @@
 import assert from 'node:assert/strict';
 import crypto from 'node:crypto';
+import path from 'node:path';
 import { test } from 'vitest';
+import { mkdtempForTestSync, publishDaemonRegistration } from '@agent-device/test-kit';
 import { hostAppDevice, type DeviceInfo } from '@agent-device/kernel/device';
 import {
   buildDeviceClaimConflictError,
   buildDeviceClaimInspectionCommand,
 } from '../device-claim-conflict.ts';
 import {
   INCONSISTENT_DEVICE_CLAIM_RECOVERY_NOTE,
+  type DeviceClaim,
   type InspectedDeviceClaim,
 } from '@agent-device/daemon-contracts/device-claims';
 
@@ -191,3 +194,51 @@ test('unreadable unknown claim conflict surfaces path and read error without man
   assert.ok(String(response.error.hint).includes(filePath));
   assert.ok(String(response.error.hint).includes(readError));
 });
+
+function abandonedConflict(overrides: Partial<DeviceClaim> = {}): InspectedDeviceClaim {
+  const entry = conflict('abandoned');
+  const stateDir = path.join(mkdtempForTestSync('agent-device-claim-conflict-'), 'state dir');
+  publishDaemonRegistration(stateDir, { pid: 4242, startTime: 'start' });
+  return { ...entry, claim: { ...entry.claim!, stateDir, unleasedLocal: true, ...overrides } };
+}
+
+test.each([
+  [
+    'an Android device',
+    { family: 'android', id: 'emulator-5554' },
+    '--platform android --serial emulator-5554',
+  ],
+  [
+    'an iOS simulator',
+    { family: 'apple', appleOs: 'ios', id: 'SIM-1' },
+    '--platform apple --udid SIM-1',
+  ],
+  [
+    'a Mac',
+    { family: 'apple', appleOs: 'macos', id: 'host-macos-local' },
+    '--platform apple --udid host-macos-local',
+  ],
+  ['a web session', { family: 'web', id: 'agent-browser:session:checkout' }, '--platform web'],
+] as const)('an abandoned claim of %s names the close that releases it', (_label, target, flag) => {
+  const abandoned = abandonedConflict({ device: { name: 'x', kind: 'device', ...target } });
+  const visible = buildDeviceClaimConflictError(device, abandoned, () => true);
+  const hidden = buildDeviceClaimConflictError(device, abandoned, () => false);
+  assert.ok(!visible.ok && !hidden.ok);
+  const command = `agent-device close ${flag} --session-lock reject --session checkout --state-dir '${abandoned.claim!.stateDir}'`;
+  assert.deepEqual(visible.error.details?.recovery, { command });
+  assert.equal(
+    visible.error.hint,
+    `Release the claim with: ${command} (this also ends a session of that name on this device)`,
+  );
+  assert.doesNotMatch(visible.error.message, /owned by/);
+  assert.doesNotMatch(JSON.stringify(hidden.error), /state dir|agent-device close/);
+});
+
+test.each([
+  ['a leased caller took', { unleasedLocal: undefined }],
+  ['an unregistered daemon holds', { stateDir: '/state/unregistered' }],
+] as const)('an abandoned claim %s names no close', (_label, overrides) => {
+  const response = buildDeviceClaimConflictError(device, abandonedConflict(overrides), () => true);
+  assert.ok(!response.ok);
+  assert.match(String(response.error.hint), /^Inspect the owner with: agent-device device status/);
+});
```

#### Recent Merged Pull Requests:
- **PR #6041** (2026-12-27): fix(capture): reject negative structured depth and align replay path handling (@thymikee)
- **PR #6040** (2026-12-27): fix(replay): prevent Maestro exports from overwriting the input script (@PLASMA-FR)
- **PR #6039** (2026-12-27): fix(limrun): forward the requested app ID through the Android app state read (@thymikee)
- **PR #6036** (2026-12-27): fix(android): stop scroll --until when another app is in the foreground (@thymikee)
- **PR #6035** (2026-12-27): fix(replay): preserve and validate snapshot depth in .ad scripts (@PLASMA-FR)
- **PR #6033** (2026-12-27): fix(test): expand home paths for JUnit reports (@PLASMA-FR)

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

## X. ios-runner): name both bar titles when back cannot confirm a pop

**RULE**:
When implementing operations in `apple/runner/AgentDeviceRunner/AgentDeviceRunner/AgentDeviceRunnerAppFixtures.m`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c5f77783`: ios-runner): name both bar titles when back cannot confirm a pop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apple/runner/AgentDeviceRunner/AgentDeviceRunner/AgentDeviceRunnerAppFixtures.m`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
// without any navigation, and `--retitling-back` makes it change the title once instead. `--ticking-title` counts the detail screen's title down every 0.2 s, as a timer does (`--fast-ticking-title`: every 0.02 s),
// `--same-back-title` sets `backButtonDisplayMode = .minimal` on the root and the detail screen and
// pushes a third screen. On iOS 27 every such back button reads "Back", so a pop between the two
// pushed screens keeps the back button's label and only the bar title changes.
        BOOL retitling = [NSProcessInfo.processInfo.arguments containsObject:@"--retitling-back"];
        __weak UIViewController *weakDetail = detail;
          if (retitling) weakDetail.title = @"Unsaved changes";
    if ([NSProcessInfo.processInfo.arguments containsObject:@"--same-back-title"]) {
      root.navigationItem.backButtonDisplayMode = UINavigationItemBackButtonDisplayModeMinimal;
      detail.navigationItem.backButtonDisplayMode = UINavigationItemBackButtonDisplayModeMinimal;
      UIViewController *third = [UIViewController new];
      third.title = @"Third";
      third.view.backgroundColor = UIColor.systemIndigoColor;
      [self pushViewController:third animated:NO];
    }
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// without any navigation. `--ticking-title` counts the detail screen's title down every 0.2 s, as a timer does (`--fast-ticking-title`: every 0.02 s),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c5f77783` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T03:35:27.352Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T03:35:27.352Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), F (Design Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `202d1350`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T03:35:14.473Z  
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
> **Harvest Timestamp**: 2026-12-07T03:35:14.270Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5651 stars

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

/** How one script flag token carries its value. */
type ScriptFlagEntry = {
  key: 'until' | 'maxPasses' | 'pixels' | 'snapshotRaw' | 'snapshotDepth' | 'snapshotScope';
  kind: 'boolean' | 'int' | 'string';
  min?: number;
  max?: number;
};

/** The commands whose script line carries flags (`scroll`, `wait`). */
export type ScriptFlagCommand = 'scroll' | 'wait';

/** Which script flag tokens each flag-carrying command reads. */
const SCRIPT_FLAG_MAPS: Record<ScriptFlagCommand, Map<string, ScriptFlagEntry>> = {
  scroll: SCROLL_SCRIPT_FLAG_MAP,
  wait: WAIT_SCRIPT_FLAG_MAP,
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
  return (isBareScriptToken(value) && value.startsWith('@')) || NUMERIC_ARG_RE.test(value);
}

function isBareScriptToken(value: string): boolean {
  return BARE_SCRIPT_TOKEN_RE.test(value);
}

const TYPED_TEXT_COMMANDS = new Set(['fill', 'type']);

type DivergenceActionLabelInput = {
  command: string;
  positionals: readonly string[];
};

/**
 * Action summary safe for the divergence report / user-facing failure text.
 * For typing commands the typed value is categorically dropped and replaced
 * with a `<text>` marker — fill text is never serialized (ADR 0012), not
 * merely redacted-if-secret-shaped. The target (selector / @ref / point)
 * still shows so the caller can see WHICH field failed.
 */
export function formatDivergenceActionLabel(action: DivergenceActionLabelI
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
- **Issue #5418** (2026-12-06): **Text snapshot drops the value of labeled non-editable nodes, so sliders and picker wheels print without their state**
  *Symptoms*: ## Summary  The text output of `snapshot` and `snapshot -i` drops a node's `value` when the node also has a label, unless its role is `text-field`, `text-view` or `search`. For adjustable controls the value is the state, like a slider's percentage or a picker wheel's selected item. An agent reading the text output can't see it.  Flutter exposes its adjustable widgets as XCUIElementType `Other` with both a label and a value. So every labeled Flutter slider or picker wheel prints as `[other] "<label>"` with no value.  The same rule makes value changes invisible elsewhere:  - `get text` returns the label. - Settle diffs and `diff snapshot` key lines on the same display label. Moving a slider from 60% to 96% gives `+0 -0` in the settled diff.  Only `--raw`, `--json`, `get attrs` and the `value=` selector expose the value.  ## Environment  - agent-device 0.21.46, installed globally from npm. That is the latest npm release. `displayLabel` is unchanged on `main` at `dcb78c4`. - Xcode 27.2 (27B52), macOS 26.6.2, Node 22.22.3 - iPhone 17 simulator, iOS 27.2 (24B8117) - Flutter 3.47.9, debug build  ## Repro  A Flutter app with a labeled slider and a labeled picker wheel. Both are one semantics node with a label and a value, as an accessible app would label them.  <details> <summary><code>lib/main.dart</code> (after <code>flutter create</code>)</summary>  ```dart import 'package:flutter/cupertino.dart'; import 'package:flutter/material.dart';  void main() => runApp(const MaterialApp(hom

- **Issue #5403** (2026-12-05): **Maestro text selectors ignore accessibility value when a node has a label**
  *Symptoms*: ## Summary  `matchesMaestroVisibleText` (packages/maestro/src/internal/runtime-target-policy.ts, around line 67 on `main`) matches a Maestro text selector against `[node.label, extractNodeText(node), node.identifier]`. It never checks `node.value`, so a node whose visible text is exposed as its accessibility **value** (text inputs, controls with a separate label) does not match when it also has a label.  ## Effect  Maestro-dialect flows that use `assertVisible: "<text>"` or `tapOn: "<text>"` for text shown in such a node fail under `agent-device test --maestro`, while the same flow passes in Maestro, which matches on value as well.  ## Observed in  agent-device 0.21.36 through 0.21.46, iOS 26.5 simulator.  ## Suggested fix  ```ts function matchesMaestroVisibleText(node: SnapshotNode, query: string): boolean {   return [node.label, node.value, extractNodeText(node), node.identifier]     .filter((value): value is string => Boolean(value))     .some((value) => matchesMaestroSelectorValue(value, query)); } ```  We have run this as a local patch since 2026-11-13 and are happy to open a PR. 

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

### Incident Patch 1: `b90ea553` (2026-12-05)
**Commit Message**: fix(ios): reuse modal resolution for coordinate tap routing (#5397)

* fix(ios): reuse modal resolution for coordinate tap routing

* fix(ios): give refused coordinate taps a retry hint

* docs(ios): explain coordinate tap refusals

* fix(ios): type blocking system modal results separately

* test(ios): exercise the real modal routing probe

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Alert.swift` (modified, +3/-3)
```diff
@@ -43,10 +43,10 @@ extension RunnerTests {
 #endif
     do {
 #if !os(macOS)
-      let systemResolution = resolveBlockingSystemModal(deadline: deadline)
-      switch systemResolution {
+      switch resolveBlockingSystemModal(deadline: deadline) {
       case .absent: break
-      case .resolved, .unresolved, .notActionable: return systemResolution
+      case .unresolved: return .unresolved
+      case .resolved(let alert): return .resolved(alert)
       }
 #endif
       let state = try readModalValue(deadline: deadline) { activeApp.state }
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+BlockingSystemModalResolution.swift` (modified, +7/-1)
```diff
@@ -2,7 +2,13 @@ import XCTest
 import AgentDeviceSnapshotPresentation
 
 extension RunnerTests {
-  func resolveBlockingSystemModal(deadline: Date) -> AlertResolution {
+  enum BlockingSystemModalResolution {
+    case absent
+    case unresolved
+    case resolved(RunnerAlert)
+  }
+
+  func resolveBlockingSystemModal(deadline: Date) -> BlockingSystemModalResolution {
     guard Self.hasSpringBoardSystemModalHost else { return .absent }
     do {
       guard let modal = try firstBlockingSystemModal(in: springboard, deadline: deadline) else {
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+CommandDispatch.swift` (modified, +20/-8)
```diff
@@ -1,5 +1,4 @@
 import XCTest
-import AgentDeviceSnapshotPresentation
 
 extension RunnerTests {
   // MARK: - Main Thread Dispatch
@@ -189,10 +188,17 @@ extension RunnerTests {
     // Resolve this before the command's outer main-thread block. If the bounded probe abandons
     // slow XCTest enumeration, return the established recoverable response instead of queueing
     // command preparation behind work that may outlive the 30-second command watchdog.
-    let routeToSpringboard = shouldRouteToSpringboardBlockingSystemModal(command)
+    let springboardRoute = springboardBlockingSystemModalRoute(command)
     if let unavailable = runnerUnavailableResponse(command: command) {
       return unavailable
     }
+    guard let routeToSpringboard = springboardRoute else {
+      return Response(ok: false, error: ErrorPayload(
+        code: RunnerWireErrorCode.alertUnresolved,
+        message: "Tap was not sent because the runner could not read the system prompt state.",
+        hint: "Inspect the screen before retrying the tap."
+      ))
+    }
     // Past the last fast refusal, this command's work is going to the device, so its `commandId` is
     // spent for a non-read command. Finished reads can run again after a lost reply. Only the
     // `.execute` verdict reaches this line, so a repeat of a spent id is refused at the transport and no
@@ -756,9 +762,10 @@ extension RunnerTests {
 #endif
   }
 
-  func shouldRouteToSpringboardBlockingSystemModal(
+  /// Nil means the probe could not establish a safe route for the tap.
+  func springboardBlockingSystemModalRoute(
     _ command: Command
-  ) -> Bool {
+  ) -> Bool? {
 #if os(iOS)
     guard isCoordinateOnlyTap(command) else {
       return false
@@ -773,11 +780,16 @@ extension RunnerTests {
     // read across the main boundary: the penalty an abandoned probe arms carries the identity main
     // holds once the probe starts, not one whose write was still queued behind the block that
     // occupied main (#2781).
-    return boundedBlockingSystemAlertSnapshot(
+    return boundedSystemModalProbe(
       deadline: probeDeadline,
-      penaltyTarget: .mainOwnedTarget,
-      options: PresentationOptions(interactiveOnly: false, depth: nil, scope: nil, raw: false)
-    ) != nil
+      penaltyTarget: .mainOwnedTarget
+    ) { deadline in
+      switch self.resolveBlockingSystemModal(deadline: deadline) {
+      case .resolved: return true
+      case .absent: return false
+      case .unresolved: return nil
+      }
+    }
 #else
     return false
 #endif
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Snapshot.swift` (modified, +5/-9)
```diff
@@ -423,7 +423,7 @@ extension RunnerTests {
     penaltyTarget: SnapshotProbePenaltyTarget,
     options: PresentationOptions
   ) -> DataPayload? {
-    boundedBlockingSystemAlertSnapshotBody(
+    boundedSystemModalProbe(
       deadline: deadline,
       penaltyTarget: penaltyTarget
     ) { probeDeadline in
@@ -436,16 +436,12 @@ extension RunnerTests {
     }
   }
 
-  /// The real bounding/hook machinery used by `boundedBlockingSystemAlertSnapshot` above: the
-  /// probe closure it's given always calls `self.blockingSystemAlertSnapshot` in production, and
-  /// in unit-test builds may first consult `systemModalProbeOverrideForTesting`. Keeping this in
-  /// one place means the main-thread dispatch and its penalty hook can never drift between what
-  /// production runs and what the unit tests exercise.
-  private func boundedBlockingSystemAlertSnapshotBody(
+  /// Bounds both the capture and tap-routing probes and accounts for abandoned XCTest work.
+  func boundedSystemModalProbe<Result>(
     deadline: Date,
     penaltyTarget: SnapshotProbePenaltyTarget,
-    probe: @escaping @MainActor (Date) throws -> DataPayload?
-  ) -> DataPayload? {
+    probe: @escaping @MainActor (Date) throws -> Result?
+  ) -> Result? {
     #if os(macOS)
       return nil
     #else
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/UnitTests/RunnerTests+CommandDispatchTests.swift` (modified, +26/-7)
```diff
@@ -477,7 +477,7 @@ extension RunnerTests {
 
     let preparation = prepareActiveCommandContext(
       command: tap,
-      routeToSpringboard: shouldRouteToSpringboardBlockingSystemModal(tap)
+      routeToSpringboard: try XCTUnwrap(springboardBlockingSystemModalRoute(tap))
     )
 
     guard case .context(let context) = preparation else {
@@ -487,6 +487,25 @@ extension RunnerTests {
     XCTAssertTrue(context.app === springboard)
   }
 
+  @MainActor
+  func testCoordinateTapRefusesDispatchWhenModalQueryFails() throws {
+    modalElementsQueryOverrideForTesting = {
+      NSException(name: .internalInconsistencyException, reason: "injected modal query failure", userInfo: nil).raise()
+      return []
+    }
+    defer { modalElementsQueryOverrideForTesting = nil }
+    let tap = try runnerCommandFixture(
+      #"{"command":"tap","commandId":"unreadable-modal-tap","x":10,"y":20}"#
+    )
+
+    let response = try execute(command: tap)
+
+    XCTAssertEqual(response.error?.code, RunnerWireErrorCode.alertUnresolved)
+    guard case .execute = commandJournal.accept(command: tap) else {
+      return XCTFail("a tap refused before dispatch must leave its command ID executable")
+    }
+  }
+
   func testExecuteDispatchedReturnsBusyBeforeBlockingSystemModalProbeDrains() throws {
     app.launch()
     MainActor.assumeIsolated {
@@ -498,7 +517,7 @@ extension RunnerTests {
         mainOwned.app = nil
         mainOwned.bundleId = nil
       }
-      systemModalProbeOverrideForTesting = nil
+      modalElementsQueryOverrideForTesting = nil
       clearSnapshotXCTestChannelPenalty(reason: "test-cleanup")
       app.terminate()
     }
@@ -516,10 +535,10 @@ extension RunnerTests {
     let verificationFinished = expectation(description: "command recovery and modal probe drain verified")
     let probeReleaseGate = DispatchSemaphore(value: 0)
     let commandFinishedGate = DispatchSemaphore(value: 0)
-    systemModalProbeOverrideForTesting = { _ in
+    modalElementsQueryOverrideForTesting = {
       probeStarted.fulfill()
       _ = probeReleaseGate.wait(timeout: .now() + 15)
-      return DataPayload(message: "late system modal")
+      return []
     }
 
     let command = try runnerCommandFixture(
@@ -586,7 +605,7 @@ extension RunnerTests {
     snapshotXCTestPenaltyWarmupExemption.isPending = false
     clearSnapshotXCTestChannelPenalty(reason: "test-setup")
     defer {
-      systemModalProbeOverrideForTesting = nil
+      modalElementsQueryOverrideForTesting = nil
       clearSnapshotXCTestChannelPenalty(reason: "test-cleanup")
       MainActor.assumeIsolated {
         invalidateCachedTarget(reason: "unit_test_cleanup")
@@ -604,11 +623,11 @@ extension RunnerTests {
 
     let probeStarted = expectation(description: "system-modal routing probe started")
     let probeReleaseGate = DispatchSemaphore(value: 0)
-    systemModalProbeOverrideForTesting = { _ in
+    modalElementsQueryOverrideForTesting = {
       probeStarted.fulfill()
       // Outlives the probe's own slice, so the abandonment hook is what arms the penalty.
       _ = probeReleaseGate.wait(timeout: .now() + 15)
-      return nil
+      return []
     }
     let tap = try runnerCommandFixture(
       #"{"command":"tap","commandId":"tap-pending-target-write","x":10,"y":20}"#
```

**File**: `contracts/fixtures/dispatch-disclosure.json` (modified, +1/-1)
```diff
@@ -226,7 +226,7 @@
   {
     "id": "ios-runner.reply.ALERT_UNRESOLVED",
     "producer": "ios-runner",
-    "trigger": "structured runner reply with code ALERT_UNRESOLVED: required alert acquisition failed, exhausted its deadline, or found an app surface without actionable controls, refused before any activation",
+    "trigger": "structured runner reply with code ALERT_UNRESOLVED: required alert acquisition failed, exhausted its deadline, or found an app surface without actionable controls and the runner refused before activation. A coordinate tap is refused before dispatch when the blocking system prompt probe is inconclusive",
     "dispatched": "no"
   },
   {
```

**File**: `src/commands/schema/cli-help-workflows.ts` (modified, +1/-1)
```diff
@@ -131,7 +131,7 @@ Alerts:
   If alert reports no alert but a sheet is visible, alert did not recognize it. Press the button by the ref snapshot -i prints (@e3 is an example):
     agent-device snapshot -i
     agent-device press @e3
-  ALERT_UNRESOLVED means alert could not finish reading the prompt state or found an app alert, Safari dialog, or dismiss-popup window without actionable controls. Inspect it with screenshot, then snapshot -i.
+  ALERT_UNRESOLVED means alert could not finish reading the prompt state or found an app alert, Safari dialog, or dismiss-popup window without actionable controls. Inspect it with screenshot, then snapshot -i. On iOS, a coordinate press can also return ALERT_UNRESOLVED before tapping if the check for a blocking system prompt is inconclusive. Inspect the screen with screenshot before retrying.
   Do not use settings permission to answer a dialog already on screen. Reserve settings permission for setup/resetting permission state before a flow.
 
 Diagnostics and traces:
```

**File**: `website/docs/docs/commands.md` (modified, +1/-1)
```diff
@@ -964,7 +964,7 @@ Handle system alerts:
 - `accept` and `dismiss` are sent once and never replayed, even if the response is lost. A closed alert does not prove that a permission was granted, so verify the app outcome.
 - `accept` picks the lasting grant, such as `Allow While Using App` over `Allow Once`, or "Allow all" on Android's partial-media sheet. On iOS, `dismiss` presses only a recognized decline button, such as `Cancel` or `Don't Allow`. iOS simulators also recognize these labels in the device's preferred languages; on physical iOS devices, tvOS, and visionOS the runner cannot read the OS strings, so it recognizes the system prompts' Simplified Chinese wording from a built-in table, at the rank of the English label each entry translates; wording the table does not cover stays unknown.
 - On iOS and Android, an unrecognized or ambiguous button fails with `ALERT_BUTTON_NOT_FOUND` or `alert_button_undecided`, and nothing is pressed. Read the labels with `alert get`, then press your choice with `snapshot -i` and `press @ref`. macOS falls back to the default or cancel button, then the first or last button.
-- `ALERT_UNRESOLVED` means the runner found an alert it cannot act on. Inspect it with `screenshot` and `snapshot -i`, then `press @ref` on the visible button.
+- With `alert`, `ALERT_UNRESOLVED` means the runner could not finish reading the prompt or found one without actionable controls. Inspect it with `screenshot` and `snapshot -i`, then `press @ref` if the visible button has a ref. On iOS, the same error can stop a coordinate press before it taps when the check for a blocking system prompt is inconclusive. Inspect the screen with `screenshot` before retrying.
 - `alert-window-expired`, `ALERT_CONFIRMATION_UNAVAILABLE`, `ALERT_DEADLINE_EXCEEDED`, and `dispatched: unknown` mean the press may have happened. Run `alert get` before you act again.
 - An `alert get` that fails with `runner_main_thread_timeout` does not mean there is no alert. Run `alert get` again.
 - A screen with no alert answers `alert get --json` with `status`: `none`, on every platform that serves `alert`. Branch on `status`, not on the message.
```

---

### Incident Patch 2: `e3efaa73` (2026-12-04)
**Commit Message**: fix(ios): refuse a press when a hit test shows another element receives the touch (#5370)

* fix(ios): refuse a press when a hit test shows another element receives the touch

On an iOS simulator, admission now reads what a touch at the tap point
reaches before every daemon-resolved press. The runner hit-tests through
testmanagerd and walks up to the first element that holds the target.
Another receiver refuses with target_covered, a nested touch control with
target_not_hittable, and a read that cannot tell with
target_receiver_unconfirmed. Physical devices read nested controls only.

Fixes #5367

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* test(provider-scenarios): type the touch receiver result request

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(ios): confirm the touch receiver by name and nested frame

The smoke press on `automation-press` refused as covered by itself: the
snapshot clips a partly scrolled-out rect to the visible area, and the live
hit test answers the whole frame. A named target now needs an element that
carries its identifier (or its label when either side has no identifier)
and whose frame nests with the snapshot rect. An element witho

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerAXSnapshotBridge.h` (modified, +10/-0)
```diff
@@ -107,6 +107,16 @@ FOUNDATION_EXPORT NSString *const RunnerAXSnapshotCustomActionsBlockedKey;
 + (NSInteger)processIdentifierOfElementAtPoint:(CGPoint)point
   NS_SWIFT_NAME(processIdentifierOfElement(at:));
 
+/// The element that testmanagerd hit-tests at a screen point, then its accessibility ancestors,
+/// nearest first. Each entry holds `rect` and, when set, `identifier` and `label`. The walk
+/// ends at the first element larger than `targetFrame` that holds it, or at the root. Call it
+/// on the main thread. Nil when the hit test or any read fails, when the walk visits
+/// `RunnerAXTouchReceiverMaxElements` (32) elements without ending, or when it does not end
+/// within one second.
++ (nullable NSArray<NSDictionary<NSString *, id> *> *)touchReceiverChainAtPoint:(CGPoint)point
+                                                                    targetFrame:(CGRect)targetFrame
+  NS_SWIFT_NAME(touchReceiverChain(at:targetFrame:));
+
 /// The frontier-extension loop, exposed for the runner unit bundle: a frontier whose element
 /// vanished or whose re-rooted request fails must count as missed, never as drained.
 + (nullable NSDictionary *)extendSnapshotFrontiers:(NSMutableArray<RunnerAXSnapshotFrontier *> *)frontiers
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerAXSnapshotBridge.m` (modified, +144/-16)
```diff
@@ -29,6 +29,12 @@
 // swallow the whole capture's budget and starve every remaining candidate.
 static const NSTimeInterval RunnerAXCustomActionReadTimeout = 1.0;
 static const NSTimeInterval RunnerAXElementAtPointTimeout = 1.0;
+// Bounds the whole touch receiver walk: the hit test and every read of every element it visits.
+static const NSTimeInterval RunnerAXTouchReceiverTimeout = 1.0;
+// The walk visits the hit element and at most this many ancestors in all.
+static const NSUInteger RunnerAXTouchReceiverMaxElements = 32;
+// Points by which an element's frame may miss the target's and still hold it.
+static const CGFloat RunnerAXTouchReceiverFrameTolerance = 1.0;
 
 // The AX call is a synchronous XPC round trip that cannot be cancelled once issued, so the
 // timeout above only frees the caller — the call keeps running. Containment needs both parts:
@@ -716,36 +722,158 @@ + (NSInteger)processIdentifierForApplication:(XCUIApplication *)application
 
 + (NSInteger)processIdentifierOfElementAtPoint:(CGPoint)point
 {
-  // The AX client's own hit test is macOS-only; on iOS the runner daemon session asks testmanagerd.
+  NSDate *deadline = [NSDate dateWithTimeIntervalSinceNow:RunnerAXElementAtPointTimeout];
+  id element = [self elementAtPoint:point before:deadline];
+  return nil == element ? 0 : [self integerFrom:element selectorName:@"processIdentifier"];
+}
+
+// Sends one request to testmanagerd through the runner daemon session and waits for its reply until
+// `deadline`. The session replies on its own queue, so the wait blocks only the caller. On timeout
+// the box is never read, so a late reply cannot race this thread. Nil on timeout, when the session
+// lacks `selector`, when the send raises, or when the reply carries nothing.
++ (nullable id)daemonSessionReplyTo:(SEL)selector
+                             before:(NSDate *)deadline
+                               send:(void (^)(id session, void (^reply)(id _Nullable value)))send
+{
   Class sessionClass = NSClassFromString(@"XCTRunnerDaemonSession");
   id session = [self objectFrom:sessionClass selectorName:@"sharedSession"];
-  SEL selector = NSSelectorFromString(@"requestElementAtPoint:reply:");
   if (nil == session || ![session respondsToSelector:selector]) {
-    return 0;
+    return nil;
   }
-  // The reply is asynchronous, so the wait is bounded. On timeout the box is never read, so a late
-  // reply cannot race this thread.
   NSMutableArray *box = [NSMutableArray array];
   dispatch_semaphore_t finished = dispatch_semaphore_create(0);
-  typedef void (*RunnerAXElementAtPointMsgSend)(id, SEL, CGPoint, void (^)(id, NSError *));
-  RunnerAXElementAtPointMsgSend send = (RunnerAXElementAtPointMsgSend)objc_msgSend;
   @try {
-    send(session, selector, point, ^(id element, NSError *error) {
-      if (nil != element) {
-        [box addObject:element];
+    send(session, ^(id value) {
+      if (nil != value) {
+        [box addObject:value];
       }
       dispatch_semaphore_signal(finished);
     });
   } @catch (NSException *exception) {
-    return 0;
+    return nil;
   }
+  NSTimeInterval remaining = MAX(0, deadline.timeIntervalSinceNow);
   long waited = dispatch_semaphore_wait(
-    finished,
-    dispatch_time(DISPATCH_TIME_NOW, (int64_t)(RunnerAXElementAtPointTimeout * NSEC_PER_SEC)));
-  if (waited != 0 || nil == box.firstObject) {
-    return 0;
+    finished, dispatch_time(DISPATCH_TIME_NOW, (int64_t)(remaining * NSEC_PER_SEC)));
+  return waited == 0 ? box.firstObject : nil;
+}
+
+// The AX client's own hit test is macOS-only; on iOS the runner daemon session asks testmanagerd,
+// which answers on a physical device too.
++ (nullable id)elementAtPoint:(CGPoint)point before:(NSDate *)deadline
+{
+  SEL selector = NSSelectorFromString(@"requestElementAtPoint:reply:");
+  return [self daemonSessionReplyTo:selector
+                             before:deadline
+                               send:^(id session, void (^reply)(id)) {
+    typedef void (*RunnerAXElementAtPointMsgSend)(id, SEL, CGPoint, void (^)(id, NSError *));
+    ((RunnerAXElementAtPointMsgSend)objc_msgSend)(session, selector, point, ^(id element, NSError *error) {
+      reply(element);
+    });
+  }];
+}
+
+// The AX client's synchronous read waits on this request for the AX IPC timeout (60 seconds by
+// default) with no shorter bound, so the walk sends it directly and bounds the wait itself.
++ (nullable NSDictionary *)attributes:(NSArray<NSString *> *)attributes
+                            ofElement:(id)element
+                               before:(NSDate *)deadline
+{
+  SEL selector = NSSelectorFromString(@"fetchAttributes:forElement:reply:");
+  id values = [self daemonSessionReplyTo:selector
+                                  before:deadline
+                                    send:^(id session, void (^reply)(id)) {
+    typedef void (*RunnerAXFetchAttributesMsgSend)(id, SEL, id, id, void (^)(id, NSError *));
+    ((RunnerAXFetchAttributesMsgSend
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerSurfacePolicy.swift` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ extension CommandType {
     switch self {
     case .mouseClick, .remotePress, .desktopScroll, .snapshotBridge, .home, .rotate,
       .actionButton, .volumeUp, .volumeDown, .lockScreen, .unlockScreen, .keyboardReturn,
-      .recordStop, .status, .uptime, .appState, .pasteboardWrite, .activate, .terminate,
+      .recordStop, .status, .uptime, .appState, .touchReceiver, .pasteboardWrite, .activate, .terminate,
       .targetReset, .shutdown:
       return .none
     case .tap, .longPress, .drag, .type, .swipe, .scroll, .findText, .querySelector, .readText,
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+AXSnapshotFallback.swift` (modified, +7/-3)
```diff
@@ -323,10 +323,14 @@ extension RunnerTests {
 
   /// The frame `app`'s root must equal, at the origin, to prove that the app fills the screen, else
   /// `.null` (`RunnerFullScreenProofFrame`). `soleScreenSize` is read only when the AXRuntime probe
-  /// proves nothing.
-  static func fullScreenFrame(of app: XCUIApplication, soleScreenSize: () -> CGSize) -> CGRect {
+  /// proves nothing. `evidence`, when set, receives what the probe proved.
+  static func fullScreenFrame(
+    of app: XCUIApplication,
+    soleScreenSize: () -> CGSize,
+    evidence: UnsafeMutablePointer<RunnerFullScreenEvidence>? = nil
+  ) -> CGRect {
     #if os(iOS)
-      return RunnerFullScreenApplicationFrame(app, soleScreenSize)
+      return RunnerFullScreenApplicationFrame(app, soleScreenSize, evidence)
     #else
       return .null
     #endif
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+CommandExecution.swift` (modified, +9/-0)
```diff
@@ -444,6 +444,15 @@ extension RunnerTests {
         return try probeElementHittability(app: activeApp, selectorKey: selectorKey, selectorValue: selectorValue)
       }
       return try queryElement(app: activeApp, selectorKey: selectorKey, selectorValue: selectorValue)
+    case .touchReceiver:
+      guard let x = command.x, let y = command.y, let target = command.targetRect else {
+        return Response(ok: false, error: ErrorPayload(message: "touchReceiver requires x, y and targetRect"))
+      }
+      return probeTouchReceiver(
+        app: activeApp,
+        point: CGPoint(x: x, y: y),
+        targetFrame: target.cgRect
+      )
     case .readText:
       guard let x = command.x, let y = command.y else {
         return Response(ok: false, error: ErrorPayload(message: "readText requires x and y"))
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Interaction.swift` (modified, +37/-0)
```diff
@@ -537,6 +537,43 @@ extension RunnerTests {
     )
   }
 
+  /// The pre-dispatch touch receiver read: what testmanagerd hit-tests at the tap point, walked up to
+  /// the first element that holds the target's frame. Snapshot rects and tap points are in the app's
+  /// space and the hit test is in screen space, so the read is measured only while the app fills
+  /// the screen.
+  @MainActor
+  func probeTouchReceiver(app: XCUIApplication, point: CGPoint, targetFrame: CGRect) -> Response {
+#if os(iOS)
+    var evidence = RunnerFullScreenEvidence.unknown
+    let fullScreenFrame = Self.fullScreenFrame(
+      of: app,
+      soleScreenSize: { commandSoleScreenSize() },
+      evidence: &evidence
+    )
+    if let read = Self.unmeasuredTouchReceiverRead(fullScreenFrame: fullScreenFrame, evidence: evidence) {
+      return Response(ok: true, data: DataPayload(receiverRead: read))
+    }
+    if let chain = RunnerAXSnapshotBridge.touchReceiverChain(at: point, targetFrame: targetFrame) {
+      let elements = chain.compactMap(TouchReceiverElementPayload.init)
+      if elements.count == chain.count {
+        return Response(ok: true, data: DataPayload(receiverRead: "measured", receiverChain: elements))
+      }
+    }
+#endif
+    return Response(ok: true, data: DataPayload(receiverRead: "failed"))
+  }
+
+  /// The touch receiver read that answers without a hit test, or nil when the app fills the screen.
+  /// Evidence that the app does not fill the screen answers `windowed`. A proof that failed answers
+  /// `failed`, so the press refuses instead of dispatching unchecked.
+  static func unmeasuredTouchReceiverRead(
+    fullScreenFrame: CGRect,
+    evidence: RunnerFullScreenEvidence
+  ) -> String? {
+    guard fullScreenFrame.isNull else { return nil }
+    return evidence == .unknown ? "failed" : "windowed"
+  }
+
   func queryElement(app: XCUIApplication, selectorKey: String, selectorValue: String) throws -> Response {
     // querySelector is a read — it backs get/is/wait and the offscreen-refusal
     // double-check, none of which mutate. The fail-closed raw-match rule exists
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Models.swift` (modified, +31/-1)
```diff
@@ -15,6 +15,8 @@ enum CommandType: String, Codable, CaseIterable {
   case findText
   case querySelector
   case readText
+  /// Hit-tests the screen at a point and reads the receiving element up to the target's frame.
+  case touchReceiver
   case snapshot
   case accessibilityAudit
   case screenshot
@@ -252,6 +254,8 @@ struct Command: Codable {
   let selectorValue: String?
   /// `querySelector` only: answer the lean per-element hittability read instead of a node.
   let hittabilityProbe: Bool?
+  /// `touchReceiver` only: the frame of the element the press means to reach.
+  let targetRect: SnapshotRect?
   let allowNonHittableCoordinateFallback: Bool?
   let delayMs: Int?
   let textEntryMode: String?
@@ -306,7 +310,8 @@ extension Command {
          .keyboardDismiss, .keyboardReturn, .sequence, .gesture:
       return .interaction
 
-    case .findText, .readText, .gestureViewport, .keyboardStatus, .accessibilityAudit:
+    case .findText, .readText, .touchReceiver, .gestureViewport, .keyboardStatus,
+         .accessibilityAudit:
       return .appRead(retainsJournalResponseJson: true)
 
     case .snapshot:
@@ -601,6 +606,31 @@ struct DataPayload: Codable {
   var matchCount: Int?
   var hittable: Bool?
   var rect: SnapshotRect?
+  /// The `touchReceiver` read: `measured` beside `receiverChain`, `windowed` when the app does
+  /// not fill the screen, or `failed` when the hit test or a read failed.
+  var receiverRead: String?
+  /// The element hit-tested at the point, then its ancestors, nearest first, up to the first
+  /// one whose frame holds the target's frame.
+  var receiverChain: [TouchReceiverElementPayload]?
+}
+
+/// One element of a `touchReceiver` chain, in screen points.
+struct TouchReceiverElementPayload: Codable, Equatable {
+  let identifier: String?
+  let label: String?
+  let rect: SnapshotRect
+
+  init?(_ entry: [String: Any]) {
+    guard let rect = entry["rect"] as? [String: Any],
+      let x = (rect["x"] as? NSNumber)?.doubleValue,
+      let y = (rect["y"] as? NSNumber)?.doubleValue,
+      let width = (rect["width"] as? NSNumber)?.doubleValue,
+      let height = (rect["height"] as? NSNumber)?.doubleValue
+    else { return nil }
+    self.identifier = entry["identifier"] as? String
+    self.label = entry["label"] as? String
+    self.rect = SnapshotRect(x: x, y: y, width: width, height: height)
+  }
 }
 
 /// Mirrors the TS `FillVerificationTarget`; its nullable identity fields encode as explicit nulls.
```

**File**: `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerXCTestEventBridge.h` (modified, +5/-2)
```diff
@@ -150,11 +150,14 @@ FOUNDATION_EXPORT CGRect RunnerFullScreenProofFrame(
 // The frame `RunnerFullScreenProofFrame` decides for `application`, from the AXRuntime probe and,
 // only when that probe proves nothing, `soleScreenSize`. Neither read walks the app's tree, so it
 // answers while XCTest's accessibility channel is penalized. `XCUIScreen` is main-actor isolated, so
-// a caller off the main thread supplies a size that was read on main.
+// a caller off the main thread supplies a size that was read on main. When `evidence` is set, it
+// receives the probe's evidence, so a caller can tell a proof that failed from a proof that the app
+// does not fill the screen.
 #if TARGET_OS_IOS
 FOUNDATION_EXPORT CGRect RunnerFullScreenApplicationFrame(
   id application,
-  CGSize (^NS_NOESCAPE soleScreenSize)(void)
+  CGSize (^NS_NOESCAPE soleScreenSize)(void),
+  RunnerFullScreenEvidence *_Nullable evidence
 );
 #endif
 
```

---

### Incident Patch 3: `1d5d2e52` (2026-12-06)
**Commit Message**: fix(snapshot): print the value of labeled non-editable nodes (#5422)

* fix(snapshot): print the value of labeled non-editable nodes

A labeled node prints its label and drops its value unless its role is
editable, so a slider's percentage or a picker wheel's selection never
reaches the text snapshot, and a value-only change diffs as +0 -0.
Emit [value:"…"] when the value differs from the label, and key the
diff on the same marker.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* fix(snapshot): never print a secure field's value, skip checkable values

valueMarker skipped only the text-field, text-view and search display
roles, so an iOS SecureTextField (role securetextfield) or any node the
producer flags password:true printed [value:"…"], leaking the secret's
masked length and a diff line per keystroke. Make isEditableRole the
one predicate for displayLabel and valueMarker, and have it cover
securetextfield and the editable/password facts. displayLabel prints a
secure field's label instead of its value. A checkable control already
prints its state, so it gets no value marker either.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude S

**File**: `packages/capture-kit/src/snapshot/__tests__/snapshot-lines-value.test.ts` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+import assert from 'node:assert/strict';
+import { test } from 'vitest';
+import type { SnapshotNode } from '@agent-device/kernel/snapshot';
+import { formatRole } from '@agent-device/kernel/snapshot';
+import { buildSnapshotDiff } from '../snapshot-diff.ts';
+import { formatSnapshotLine } from '../snapshot-lines.ts';
+
+function slider(value?: string, label = 'Brightness', type = 'Other'): SnapshotNode {
+  return {
+    ref: 'e3',
+    index: 0,
+    depth: 0,
+    type,
+    kind: formatRole(type),
+    label,
+    ...(value === undefined ? {} : { value }),
+    enabled: true,
+    hittable: true,
+  };
+}
+
+test.each([[false], [true]])(
+  'a labeled non-editable node prints its differing value (summarize=%s)',
+  (summarizeTextSurfaces) => {
+    const line = formatSnapshotLine(slider('60%'), 0, false, undefined, { summarizeTextSurfaces });
+    assert.equal(line, '@e3 [other] "Brightness" [value:"60%"]');
+  },
+);
+
+test.each([
+  ['no value', slider()],
+  ['value equal to the label', slider('Brightness')],
+  ['unlabeled node, value already shown as the label', slider('60%', '')],
+  ['editable node, value already shown as the label', slider('hello', 'Name', 'TextField')],
+  [
+    'checkable node, value already shown as its state',
+    { ...slider('1', 'Wi-Fi', 'Switch'), checked: true },
+  ],
+])('no value marker for %s', (_name, node) => {
+  const line = formatSnapshotLine(node, 0, false, undefined, { summarizeTextSurfaces: true });
+  assert.doesNotMatch(line, /\[value:/);
+});
+
+test('a long value with quotes and backslashes is escaped and truncated', () => {
+  const value = `say "hi" C:\\dir ${'x'.repeat(60)}`;
+  const line = formatSnapshotLine(slider(value), 0, false, undefined, {});
+  assert.equal(
+    line,
+    `@e3 [other] "Brightness" [value:"say \\"hi\\" C:\\\\dir ${'x'.repeat(29)}..."]`,
+  );
+});
+
+test.each([
+  [
+    'a labeled SecureTextField',
+    { ...slider('••••••••', 'Password', 'SecureTextField'), password: true },
+  ],
+  ['a password node under a non-field role', { ...slider('hunter2', 'PIN'), password: true }],
+])('%s never prints its value', (_name, node) => {
+  for (const summarizeTextSurfaces of [false, true]) {
+    const line = formatSnapshotLine(node, 0, false, undefined, { summarizeTextSurfaces });
+    assert.doesNotMatch(line, /\[value:|••|hunter2/);
+  }
+  const diff = buildSnapshotDiff([node], [{ ...node, value: `${node.value}x` }]);
+  assert.equal(diff.summary.unchanged, 1);
+});
+
+test('a value-only change diffs as changed lines that read differently', () => {
+  const diff = buildSnapshotDiff([slider('60%')], [slider('96%')]);
+  const changed = diff.lines.filter((line) => line.kind !== 'unchanged');
+
+  assert.equal(diff.summary.unchanged, 0);
+  assert.equal(diff.summary.additions, 1);
+  assert.equal(diff.summary.removals, 1);
+  assert.match(changed[0]!.text, /\[value:"60%"\]/);
+  assert.match(changed.at(-1)!.text, /\[value:"96%"\]/);
+});
+
+test('a still value diffs as unchanged', () => {
+  const diff = buildSnapshotDiff([slider('60%')], [slider('60%')]);
+  assert.equal(
+    diff.lines.every((line) => line.kind === 'unchanged'),
+    true,
+  );
+});
```

**File**: `packages/capture-kit/src/snapshot/snapshot-diff.ts` (modified, +3/-1)
```diff
@@ -6,6 +6,7 @@ import {
   formatRole,
   formatSnapshotLine,
   stateMarkers,
+  valueMarker,
 } from './snapshot-lines.ts';
 
 export type SnapshotDiffResult = {
@@ -31,14 +32,15 @@ function snapshotNodeToComparableLine(node: SnapshotNode, depthOverride?: number
   // The states the rendered line prints are the states the key compares, from one function, so a
   // fact the diff weighs is always visible in the line it prints.
   const statePart = stateMarkers(node).join(',');
+  const valuePart = valueMarker(node, role) ?? '';
   const hittablePart = node.hittable === true ? 'hittable' : 'not-hittable';
   const depthPart = String(depthOverride ?? node.depth ?? 0);
   // The rendered line carries the actions list, so the comparable key has to as
   // well: otherwise an action-only change diffs as 'unchanged' while its text
   // silently differs from the baseline's. JSON-encoded because the names are
   // app-authored and may contain the field separator.
   const actionsPart = node.actions ? JSON.stringify(node.actions) : '';
-  return [depthPart, role, textPart, statePart, hittablePart, actionsPart].join('|');
+  return [depthPart, role, textPart, statePart, valuePart, hittablePart, actionsPart].join('|');
 }
 
 export function buildSnapshotDiff(
```

**File**: `packages/capture-kit/src/snapshot/snapshot-lines.ts` (modified, +38/-6)
```diff
@@ -145,8 +145,9 @@ export function displayLabel(node: SnapshotNode, type: string): string {
     return '';
   }
   const value = node.value?.trim();
-  if (isEditableRole(type)) {
-    if (value) return value;
+  if (isEditableRole(node, type)) {
+    // A secure field's value is the secret, or its masked length: the label stands in for it.
+    if (value && node.password !== true) return value;
     if (label) return label;
   } else if (label) {
     return label;
@@ -178,8 +179,37 @@ export function stateMarkers(node: SnapshotNode): string[] {
   return markers;
 }
 
-function isEditableRole(type: string): boolean {
-  return type === 'text-field' || type === 'text-view' || type === 'search';
+/**
+ * A labeled node prints its label, so a non-editable node's `value` (a slider's percentage, a picker
+ * wheel's selection) would otherwise never reach the text line. It rides along as metadata only when
+ * nothing else in the line carries it: editable nodes print the value as their label, an unlabeled
+ * node falls back to its value, a checkable control prints its state, and a secure field's value is
+ * never printed. Shared with the diff key so a value-only change reads as a changed pair, not as
+ * `+0 -0`.
+ */
+export function valueMarker(node: SnapshotNode, type: string): string | undefined {
+  if (isEditableRole(node, type) || node.checked !== undefined) return undefined;
+  const label = node.label?.trim();
+  if (!label || shouldSuppressScrollContainerLabel(type, label)) return undefined;
+  const value = collapseControlCharacters(node.value ?? '');
+  if (!value || value === collapseControlCharacters(label)) return undefined;
+  return `value:"${escapePreviewText(buildTextPreview(value))}"`;
+}
+
+/**
+ * The one predicate for "this node's value is its text": `displayLabel` prints the value first for
+ * these nodes and `valueMarker` skips them, so the two cannot drift. Secure fields count, by role
+ * or by the producer's `password` / `editable` facts, whatever display role their type maps to.
+ */
+function isEditableRole(node: SnapshotNode, type: string): boolean {
+  return (
+    type === 'text-field' ||
+    type === 'text-view' ||
+    type === 'search' ||
+    type === 'securetextfield' ||
+    node.editable === true ||
+    node.password === true
+  );
 }
 
 function shouldSuppressScrollContainerLabel(type: string, label: string): boolean {
@@ -216,13 +246,15 @@ function buildLineMetadata(
   textSurface: { text: string; isLargeSurface: boolean; shouldSummarize: boolean },
 ): string[] {
   const metadata = [...stateMarkers(node), ...(node.presentationHints ?? [])];
+  const value = valueMarker(node, type);
+  if (value) metadata.push(value);
   if (!options.summarizeTextSurfaces) {
     return uniqueMetadata(metadata);
   }
   if (node.focused === true) metadata.push('focused');
-  if (isEditableRole(type)) metadata.push('editable');
+  if (isEditableRole(node, type)) metadata.push('editable');
   const placeholder = collapseControlCharacters(node.placeholder ?? '');
-  if (isEditableRole(type) && !trimText(node.label) && !trimText(node.value) && placeholder) {
+  if (isEditableRole(node, type) && !trimText(node.label) && !trimText(node.value) && placeholder) {
     metadata.push(`placeholder:"${escapePreviewText(placeholder)}"`);
   }
   if (looksScrollable(node, type)) metadata.push('scrollable');
```

#### Recent Merged Pull Requests:
- **PR #5424** (2026-12-06): fix(apple): pin C locale for perf ps reads on macOS (@pcbeingused33)
- **PR #5422** (2026-12-06): fix(snapshot): print the value of labeled non-editable nodes (@pcbeingused33)
- **PR #5414** (2026-12-05): ci: give release and signing paths a code owner on 0.22 (@thymikee)
- **PR #5413** (2026-12-05): feat(connect): send the client stage timings with the readiness receipt (@thymikee)
- **PR #5412** (2026-12-05): fix(maestro): match text selectors against accessibility value (@pcbeingused33)
- **PR #5411** (2026-12-05): fix(ios): resolve dotless installed bundle ids (@diadiushko)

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

## X. ios): reuse modal resolution for coordinate tap routing

**RULE**:
When implementing operations in `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Alert.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b90ea553`: ios): reuse modal resolution for coordinate tap routing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `apple/runner/AgentDeviceRunner/AgentDeviceRunnerUITests/RunnerTests+Alert.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
      switch resolveBlockingSystemModal(deadline: deadline) {
      case .unresolved: return .unresolved
      case .resolved(let alert): return .resolved(alert)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
      let systemResolution = resolveBlockingSystemModal(deadline: deadline)
      switch systemResolution {
      case .resolved, .unresolved, .notActionable: return systemResolution
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b90ea553` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

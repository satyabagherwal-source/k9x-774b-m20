# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T07:27:46.806Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T07:27:46.806Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), B (Product Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `2529018f`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T07:27:37.182Z  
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
> **Harvest Timestamp**: 2026-12-04T07:27:37.177Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5617 stars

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
- **Issue #5330** (2026-12-03): **The settle "unchanged interactive" tail is hidden by added static text, and its 20 slots go to text and scroll areas**
  *Symptoms*: After `--settle`, the `unchanged interactive (N):` tail from #1167/#1172 is what lets an agent act on a control the diff left alone, under ADR 0014 and the #4571 decision. Two gates in `buildSettleTail` / `buildSettleTailEntries` (`packages/command-runtime/src/commands/interaction/runtime/settle.ts`) hide the control the agent needs:  1. **The tail only prints when the diff adds no "meaningful" ref.** Any added ref that isn't keyboard chrome or the tapped element counts, including static `[text]` and `[scroll-area]` nodes. 2. **The tail is capped at 20 candidates in tree order**, and `[text]` and `[scroll-area]` entries use up the cap.  **Case 1, tail suppressed.** On an iOS 27.2 simulator, an onboarding carousel keeps "Next" on screen between slides. The labels are redacted.  ```text $ press @e11-s234739 --settle          # "Next" on slide 1 settled after 2301ms: +3 -7 (~5 unchanged) - @e3 [text] "<slide 1 title>"   … 6 more removed slide-1 texts + @e3-s234746 [text] "<slide 2 title>" + @e4-s234746 [text] "<slide 2 heading>" + @e5-s234746 [text] "<slide 2 body>"  $ press @e11-s234746 --settle Error (COMMAND_FAILED): Ref @e11 was not issued by the current ref frame. Not dispatched. Next: Capture a fresh interactive snapshot (snapshot -i) or use a stable selector, then retry. ```  The three added `[text]` refs count as meaningful, so no tail is printed and "Next" has no issued ref. The same happens when a fill's diff adds a `[scroll-area]` next to the keyboard.  **Case 2, tail

- **Issue #5298** (2026-12-02): **Saved .ad scripts drop the scroll distance**
  *Symptoms*: ## Purpose  A saved `.ad` script should replay a scroll the same distance it was recorded. Today a recorded scroll drops its distance, so a replay can scroll a different amount and land on a different screen.  ## Observed  A `scroll` with an explicit distance (`pixels`) is saved into the `.ad` script as `scroll "down"` with no `--pixels` value. This happens for native-unit scrolls too, not only dp ones (seen while verifying #5284 on an Android emulator).  ## Required behavior  - Recording a `scroll` that carried a distance writes that distance into the `.ad` line (for example `scroll down --pixels 316`), in native pixels, the same unit `.ad` scripts use for points. - Replaying that line scrolls the same distance. - A `scroll` recorded without a distance keeps today's output.  ## Done when  - A recorded scroll with `pixels` round-trips through save and replay with the same distance, covered by a test at the script recorder/replay owner. - `help` or docs for `.ad` scroll lines mention the distance flag if it is not already documented. 
  **Post-Mortem & Fix Analysis**:
  > ## Apex Sentinel · Issue review  **Suggested label:** `bug`  The issue reports concrete existing behavior where saved .ad scroll lines drop an explicit pixels distance, causing replay mismatch, and provides expected behavior plus repro context.  ### Required sections - [ ] Steps to reproduce (missing) - [ ] Expected and actual behavior (missing) - [ ] Version or environment (missing)  <!-- apex-sentinel:issue-review -->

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

### Incident Patch 1: `d25a6e6a` (2026-12-02)
**Commit Message**: fix(host-kit): guard the detached channel unref so Bun parents keep the daemon they started (#5317)

* fix(host-kit): guard the detached channel unref so Bun parents keep the daemon they started

`runCmdDetachedMonitored` called `child.channel?.unref()`, but Bun's
ChildProcess channel exposes no `unref` method (oven-sh/bun#33593), so
the optional chain only guarded a missing channel, not a missing method.
The throw landed after the detached daemon had spawned: the parent
reported "Failed to start daemon" while the daemon survived without an
owner and held the registration lock (#5314). Guard the method instead;
Node behavior is unchanged.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

* test(host-kit): cover the detached channel unref guard for Bun-shaped channels

Per #5317 review: the guard moved into a named unrefDetachedChannel and
gains two tests - one asserting a Bun-shaped channel without an unref
method is skipped without throwing (oven-sh/bun#33593, #5314), one
asserting a real unref is still called.

Co-Authored-By: Claude Code <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Code <[REDACTED_EMAIL]>

**File**: `packages/host-kit/src/internal/exec.test.ts` (modified, +26/-0)
```diff
@@ -1,5 +1,6 @@
 import { test } from 'vitest';
 import assert from 'node:assert/strict';
+import type { ChildProcess } from 'node:child_process';
 import fs from 'node:fs';
 import path from 'node:path';
 import {
@@ -13,6 +14,7 @@ import {
   runCmdDetached,
   runCmdStreaming,
   runCmdSync,
+  unrefDetachedChannel,
   whichCmd,
   withCommandHost,
   type ExecResult,
@@ -549,3 +551,27 @@ test('the streams and error argv stay byte for byte', async () => {
     'the argv is raw',
   );
 });
+
+test('unrefDetachedChannel skips a Bun-shaped channel that lacks unref', () => {
+  // Bun exposes the IPC channel without an `unref` method (oven-sh/bun#33593, #5314); an
+  // optional chain only guards a missing channel, so the call must check the method.
+  const child = {
+    channel: {} as ChildProcess['channel'],
+    unref: () => {},
+  } as unknown as ChildProcess;
+  assert.doesNotThrow(() => unrefDetachedChannel(child));
+});
+
+test('unrefDetachedChannel unrefs a channel that carries unref', () => {
+  let unrefCalls = 0;
+  const child = {
+    channel: {
+      unref: () => {
+        unrefCalls += 1;
+      },
+    },
+    unref: () => {},
+  } as unknown as ChildProcess;
+  unrefDetachedChannel(child);
+  assert.equal(unrefCalls, 1);
+});
```

**File**: `packages/host-kit/src/internal/exec.ts` (modified, +6/-3)
```diff
@@ -518,9 +518,7 @@ export function runCmdDetachedMonitored(
     });
   });
   child.unref();
-  // A detached monitored child is joined through `exited`, never through its IPC channel, so the
-  // channel must not hold this process's event loop either.
-  child.channel?.unref();
+  unrefDetachedChannel(child);
   const channel: ExecDetachedChannel | undefined = child.channel
     ? Object.freeze({
         onMessage(listener: (message: unknown) => void): void {
@@ -531,6 +529,11 @@ export function runCmdDetachedMonitored(
   return { pid, exited, ...(channel ? { channel } : {}) };
 }
 
+/** Unref the detached child's IPC channel when the runtime offers one; Bun's does not (oven-sh/bun#33593), and a throw here would abandon the started daemon and its registration lock (#5314). */
+export function unrefDetachedChannel(child: ChildProcess): void {
+  if (typeof child.channel?.unref === 'function') child.channel.unref();
+}
+
 export function runCmdBackground(
   cmd: string,
   args: readonly string[],
```

---

### Incident Patch 2: `7c6ef4a2` (2026-12-02)
**Commit Message**: fix(harmonyos): require recorder evidence before cleanup (#5250)

* fix(harmonyos): require recorder evidence before cleanup

* test(harmonyos): preserve retry on ambiguous zero-row media query

* fix(harmonyos): retain recording cleanup on HDC transport refusal

* fix(harmonyos): retry partial staging and classify HDC failures at dispatch

* fix(harmonyos): preserve HDC diagnostics through error normalization

* fix(harmonyos): stop staging retries on HDC timeout

* style(harmonyos): format recording runtime test

* fix(capture): clear stale cleanup metadata after retry

* style(capture): format cleanup regression assertion

* fix(harmonyos): keep exported recordings open during disposal until removal

* refactor(harmonyos): reuse durable cleanup reasons

* Resume acknowledged HarmonyOS recording stops until exact cleanup succeeds

* Reuse the transport snapshot and isolate stop checkpoint encoding

* fix(harmonyos): recover lost checkpointed recording exports

* refactor(harmonyos): isolate recording export preparation

* fix(harmonyos): preserve export errors and verify checkpointed bytes

* fix(harmonyos): hash saved exports through the recording host

* style(harmonyos): forma

**File**: `packages/capture-kit/src/capture-admission/screen-recording-session-resource.ts` (modified, +4/-0)
```diff
@@ -34,6 +34,10 @@ export const screenRecordingDurableResource = createDurableCaptureResource<
   resourceKind: 'screen-recording',
   displayName: 'screen recording',
   store: screenRecordingResourceStore,
+  resumeFinish: (envelope) =>
+    envelope.descriptor.body.backend === 'harmony-screen-recorder' &&
+    envelope.metadata?.harmonyStoppedFile === envelope.descriptor.body.fileName &&
+    typeof envelope.metadata?.harmonyStoppedFile === 'string',
   completionMetadata: encodeScreenRecordingCompletionMetadata,
   // The manifest holds the whole stop response this kind wrote, so a caller that reaches the committed
   // record is served the same export the first stop was answered with. That answer is a cold path: the
```

**File**: `packages/capture-kit/src/durable-capture/definition.ts` (modified, +1/-0)
```diff
@@ -56,6 +56,7 @@ export type DurableCaptureRecordDefinition<K extends string, C> = Readonly<{
   resourceKind: K;
   displayName: string;
   store: DurableCaptureResourceStore<K>;
+  resumeFinish?(envelope: DurableResourceEnvelope<K>): boolean;
   completionMetadata(result: C): JsonObject;
   /**
    * The completion this kind stored in a record that is already committed, or nothing it can serve.
```

**File**: `packages/capture-kit/src/durable-capture/recovery.ts` (modified, +16/-1)
```diff
@@ -19,8 +19,10 @@ import type { DurableCaptureRecordDefinition } from './definition.ts';
 import { durableCaptureDiagnosticPrefix } from './labels.ts';
 import {
   cleanupDurableCaptureDescriptor,
+  finishDurableCaptureHandle,
   markCompletingDurableCapture,
   transitionCleanupOutcome,
+  withoutPendingCleanupMetadata,
 } from './transitions.ts';
 
 const DEFAULT_ACQUISITION_DEADLINE_MS = 5_000;
@@ -174,6 +176,15 @@ async function settleRecoveryAuthority<K extends string, H extends LiveResourceH
     switch (authority.reattached.status) {
       case 'active': {
         const handle = authority.reattached.handle;
+        if (params.definition.resumeFinish?.(envelope)) {
+          await finishDurableCaptureHandle(params.definition, {
+            handle,
+            resourcePath,
+            fence: envelope.fence,
+            intent: 'disposal',
+          });
+          return true;
+        }
         const cleanup = await withDurableCaptureResourceFence({
           store: params.definition.store,
           resourcePath,
@@ -237,7 +248,11 @@ async function transitionTerminal<K extends string, H extends LiveResourceHandle
     onCompleted: () => undefined,
     run: async (lease) => {
       lease.transition('completed', {
-        metadata: { ...(lease.envelope.metadata ?? {}), phase: 'completed', ...metadata },
+        metadata: {
+          ...withoutPendingCleanupMetadata(lease.envelope.metadata),
+          phase: 'completed',
+          ...metadata,
+        },
       });
     },
   });
```

**File**: `packages/capture-kit/src/durable-capture/transitions.test.ts` (modified, +42/-19)
```diff
@@ -54,7 +54,11 @@ test('finish failure remains primary when cleanup and cleanup-pending persistenc
 test('an uncertain finish preserves its error after confirmed compensating cleanup', async () => {
   const context = makeDurableCaptureContext();
   const start = makeDurableCaptureStartResult(context, {
-    finish: { status: 'cleanup-pending', reason: 'cleanup-unconfirmed' },
+    finish: {
+      status: 'cleanup-pending',
+      reason: 'cleanup-unconfirmed',
+      message: 'finish could not confirm cleanup',
+    },
   });
   await adoptStartedDurableCapture(
     testCaptureDefinition,
@@ -76,38 +80,45 @@ test('an uncertain finish preserves its error after confirmed compensating clean
   ).rejects.toMatchObject({ details: { reason: 'cleanup-unconfirmed' } });
   expect(start.forceCleanup).toHaveBeenCalledOnce();
   expect(context.sessions.get(context.sessionName)?.capture).toBeUndefined();
-  expect(testCaptureStore.read(context.resourcePath)).toMatchObject({
+  const record = testCaptureStore.read(context.resourcePath);
+  expect(record).toMatchObject({
     status: 'decoded',
-    envelope: { lifecycle: 'completed', metadata: { phase: 'completed' } },
+    envelope: {
+      lifecycle: 'completed',
+      metadata: { phase: 'completed', cleanupStatus: 'cleaned' },
+    },
   });
+  expect(record).not.toHaveProperty('envelope.metadata.cleanupPendingReason');
+  expect(record).not.toHaveProperty('envelope.metadata.cleanupPendingMessage');
 });
 
-test('an uncertain finish retains live evidence when compensating cleanup is unconfirmed', async () => {
+test('a disposal retry replaces transport failure metadata with its completed export', async () => {
   const context = makeDurableCaptureContext();
   const finishError = new Error('finalizer failed after native stop');
+  const completion = { outputPath: '/tmp/capture', completedAt: 2 };
   const start = makeDurableCaptureStartResult(context, {
-    finishError,
-    cleanup: { status: 'cleanup-pending', reason: 'cleanup-unconfirmed' },
+    finish: { status: 'completed', result: completion },
+    cleanup: {
+      status: 'cleanup-pending',
+      reason: 'transport-failed',
+      message: 'device disconnected',
+    },
   });
+  start.finish.mockRejectedValueOnce(finishError);
   await adoptStartedDurableCapture(
     testCaptureDefinition,
     { ...context, ...start, throwIfCanceled: () => {} },
     context.resourcePath,
   );
-  const active = context.sessions.get(context.sessionName);
-  if (!active) throw new Error('Expected adopted test capture session');
+  const finish = () =>
+    finishLiveDurableCapture(
+      testCaptureDefinition,
+      { binding: context.binding, intent: 'disposal' },
+      context.resourcePath,
+    );
 
   await withDiagnosticsScope({ command: 'record' }, async () => {
-    await expect(
-      finishLiveDurableCapture(
-        testCaptureDefinition,
-        {
-          binding: context.binding,
-          intent: 'capture',
-        },
-        context.resourcePath,
-      ),
-    ).rejects.toBe(finishError);
+    await expect(finish()).rejects.toBe(finishError);
     expect(countDiagnosticEventsByPhase(['test_capture_finish_cleanup_failed'])).toBe(1);
   });
   expect(start.forceCleanup).toHaveBeenCalledOnce();
@@ -116,9 +127,21 @@ test('an uncertain finish retains live evidence when compensating cleanup is unc
     status: 'decoded',
     envelope: {
       lifecycle: 'open',
-      metadata: { phase: 'cleanup-pending', cleanupPendingReason: 'cleanup-unconfirmed' },
+      metadata: {
+        phase: 'cleanup-pending',
+        cleanupStatus: 'cleanup-pending',
+        cleanupPendingReason: 'transport-failed',
+        cleanupPendingMessage: 'device disconnected',
+      },
     },
   });
+
+  await expect(finish()).resolves.toEqual(completion);
+  expect(start.forceCleanup).toHaveBeenCalledOnce();
+  expect(context.binding.read()).toBeUndefined();
+  const record = testCaptureStore.read(context.resourcePath);
+  expect(record).toMatchObject({ status: 'decoded', envelope: { lifecycle: 'completed' } });
+  expect(record).toHaveProperty('envelope.metadata', { phase: 'completed', completion });
 });
 
 test('a preserved finish leaves the record open without disposing what its retry reads back', async () => {
```

**File**: `packages/capture-kit/src/durable-capture/transitions.ts` (modified, +14/-3)
```diff
@@ -138,7 +138,10 @@ async function respondToFailedFinish<K extends string, H extends LiveResourceHan
   finishError: unknown,
   intent: DurableCaptureFinishIntent,
 ): Promise<void> {
-  if (intent === 'capture' && definition.failedFinishPolicy === 'preserve-retry-material') {
+  if (
+    definition.resumeFinish?.(lease.envelope) ||
+    (intent === 'capture' && definition.failedFinishPolicy === 'preserve-retry-material')
+  ) {
     emitFailedFinishPreservedDiagnostic(definition, params, finishError);
     return;
   }
@@ -296,7 +299,7 @@ export function transitionCleanupOutcome<K extends string>(
 ): void {
   lease.transition(isConfirmedCleanup(outcome) ? 'completed' : 'open', {
     metadata: {
-      ...(lease.envelope.metadata ?? {}),
+      ...withoutPendingCleanupMetadata(lease.envelope.metadata),
       phase: isConfirmedCleanup(outcome) ? 'completed' : 'cleanup-pending',
       cleanupStatus: outcome.status,
       ...(outcome.status === 'cleanup-pending'
@@ -341,7 +344,7 @@ export function transitionFinishOutcome<K extends string, C>(
   if (outcome.status === 'completed') {
     lease.transition('completed', {
       metadata: {
-        ...(lease.envelope.metadata ?? {}),
+        ...withoutPendingCleanupMetadata(lease.envelope.metadata),
         ...definition.completionMetadata(outcome.result),
         phase: 'completed',
       },
@@ -351,6 +354,14 @@ export function transitionFinishOutcome<K extends string, C>(
   transitionCleanupOutcome(lease, outcome);
 }
 
+export function withoutPendingCleanupMetadata(metadata: JsonObject | undefined): JsonObject {
+  const current = { ...metadata };
+  if (current.cleanupStatus === 'cleanup-pending') delete current.cleanupStatus;
+  delete current.cleanupPendingReason;
+  delete current.cleanupPendingMessage;
+  return current;
+}
+
 /**
  * The manifest the stop is allowed to write into while it holds this fence (ADR 0024 2.3). What a
  * kind records is its own vocabulary; the mechanics only merge each fact into the metadata and hand
```

**File**: `packages/capture-kit/src/screen-recording-live-handle.ts` (modified, +10/-4)
```diff
@@ -42,10 +42,16 @@ export function createScreenRecordingLiveHandle(
     // Only a finished recording stays memoized. A finish the host refused has to be re-driven
     // by the next `record stop`, which is how a recording recovers without a daemon restart.
     terminalRequested = true;
-    finish ??= implementation.finish(snapshot, progress).catch((error: unknown) => {
-      finish = undefined;
-      throw error;
-    });
+    finish ??= implementation.finish(snapshot, progress).then(
+      (outcome) => {
+        if (outcome.status === 'cleanup-pending') finish = undefined;
+        return outcome;
+      },
+      (error: unknown) => {
+        finish = undefined;
+        throw error;
+      },
+    );
     return finish;
   };
   const clean = () =>
```

**File**: `packages/capture-kit/src/screen-recording-transport.ts` (modified, +2/-2)
```diff
@@ -117,7 +117,7 @@ export async function startTransportScreenRecording<Collectible>(params: {
     throw error;
   }
   const handle = createScreenRecordingLiveHandle(
-    transportRecordingSnapshot(transport.backend, input),
+    createTransportRecordingSnapshot(transport.backend, input),
     {
       finish: async (current) => {
         const collectible = await stopOnce();
@@ -178,7 +178,7 @@ function memoizeStop<Collectible>(transport: ScreenRecordingTransport<Collectibl
     }));
 }
 
-function transportRecordingSnapshot(
+export function createTransportRecordingSnapshot(
   backend: string,
   input: ScreenRecordingStartInput,
 ): ScreenRecordingLiveSnapshot {
```

**File**: `packages/command-surface/src/recording/index.ts` (modified, +1/-1)
```diff
@@ -129,7 +129,7 @@ export const recordCommandFacet = defineCommandFacet({
     summary: 'Start or stop screen recording',
     searchHint: 'mp4',
     cliDetail:
-      'MP4 verification setup starts in the background before recording output preparation, without delaying capture. If setup exceeds the stop budget, details.reason is video_validator_compile_timeout (retriable); run record stop again while setup continues. Hosts without xcrun keep container-only MP4 completion. Other compilation failures, or an unavailable validator executable or AVFoundation during verification, return video_validator_unavailable. A Swift helper cache that is not private to this user returns swift_cache_untrusted. When details.ancestor is the configured cache root or a directory above it that the group or other users can write, remove that write access (chmod g-w,o-w) from that directory. When it is v3 or a directory inside it (bin, home or module-cache), do not chmod it: that clears the refusal but keeps whatever was written while it was open. Set AGENT_DEVICE_SWIFT_CACHE_DIR to a new directory only you can write, or remove that directory yourself; agent-device never deletes it. When details.exposure is untrusted_developer_dir, the DEVELOPER_DIR selection is refused; it is checked only when a Swift helper compiles, and a cached helper is reused without checking it: restart the daemon with DEVELOPER_DIR unset, or set DEVELOPER_DIR to an empty value for one local command to select the system default, or point it at an Xcode Contents/Developer directory, given as an absolute path, that root or you own along with every directory above it. Repair the reported failure and retry record stop; a failed compile is retried on the next start or stop. The default --scope app requires an active app session from open <app>; use --scope device/system to explicitly request whole-screen recording where the selected backend supports it. Android record start publishes a durable device manifest, recordings longer than the 180s adb screenrecord limit are returned as multiple MP4 chunks while the daemon stays alive, and daemon-restart recovery uses only manifest-owned chunks. An Android recorder the device refuses at startup returns COMMAND_FAILED with reason android_screenrecord_startup_failed, and details.stderr carries the message the native recorder printed. That message is the verdict of the device policy, so report it to the device manufacturer; agent-device has no alternative Android recording backend. Android screenrecord encodes a frame only when the screen changes, so a clip can end at the last frame the recorder encoded instead of at record stop; durationMs is host wall clock from record start until the export finished, and capturedDurationMs reports the video timeline when it can be measured, with a warning naming how much of the window that video covers. An Android manifest left by an unreachable recording is retired on the next start once its recorders are proven gone; one still owned refuses with non-retriable DEVICE_IN_USE and reason native_recovery_evidence_open naming the session to run record stop for, and a recorder that is still writing an artifact refuses with DEVICE_IN_USE and reason native_recording_artifact_claimed, which clears itself once that recorder ends at the 180s limit. HarmonyOS supports whole-screen recording on physical devices only: use --scope device/system; --fps, --quality, and --hide-touches are unsupported. Use --quality to choose medium or high export quality on supported backends. The touch overlay renders at most 30 frames a second, or at --fps when lower; a lower --fps makes record stop faster on a long recording, and an overlay export that runs past its budget returns the raw video with an overlayWarning. A watchOS simulator records the same way an iOS simulator does: the host runs simctl recordVideo, so the watch needs no runner recorder and the export keeps the resolution of the watch. An iOS simulator host recording lock returns non-retriable DEVICE_IN_USE with reason apple_simulator_recording_busy. Stop the recording in its owning session; if a dead recorder left the host locked, ask the host operator to restart the CoreSimulator stream service. A physical iPhone or iPad on a USB cable of this Mac records the USB screen-capture source of the device near 60 fps when both recording transports belong to this host; otherwise it records runner screenshots (help physical-device). A USB capture recording learns the capture source of a device when every other device with its name has a learned source and the store in ~/.agent-device can be written, and later recordings of that device open that source while it has the device name, and otherwise match by name; only a newer exact match replaces what was learned. When USB capture cannot record, before its first frame, the runner records instead and recorderFallbackReason names why: ios_usb_capture_camera_access_not_authorized (agent-device never asks for came
```

---

### Incident Patch 3: `0f60685b` (2026-12-02)
**Commit Message**: fix(record): exit 7 when the cabled iPhone of a USB capture is unplugged (#5308)

* fix(record): exit 7 when the cabled iPhone of a USB capture is unplugged

The helper parked its main thread in dispatchMain, so the main run loop never
ran. AVFoundation posts its capture notifications from that run loop, so
AVCaptureDeviceWasDisconnectedNotification was never posted: on unplug, frames
stopped and the helper never exited. The main thread now runs its run loop,
which also drains the main queue.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* docs(record): say why the USB capture helper loops around CFRunLoopRun

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Orin <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `packages/host-swift/src/recording-swift-sources.ts` (modified, +1/-1)
```diff
@@ -29,6 +29,6 @@ export const RECORDING_FRAMES_SOURCES: readonly EmbeddedSwiftSource[] = [
 export const IOS_USB_CAPTURE_SOURCES: readonly EmbeddedSwiftSource[] = [
   {
     fileName: 'ios-usb-capture.swift',
-    text: 'import AVFoundation\nimport CoreMediaIO\nimport Foundation\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\nenum CaptureExit: Int32 {\n  case invalidArguments = 2\n  case deviceNotFound = 3\n  case deviceAmbiguous = 4\n  case noFrames = 5\n  case permissionDenied = 6\n  case interrupted = 7\n  case startFailed = 8\n  case startBusy = 9\n  case writeFailed = 10\n  case startLockUnusable = 11\n}\n\nenum FinishOutcome {\n  case finished\n  case noFrames\n  case writerFailed\n}\n\nstruct CaptureOptions {\n  let deviceName: String\n  let deviceUid: String?\n  let excludedUids: Set<String>\n  let outputURL: URL\n  let startLockPath: String\n  let deviceTimeout: TimeInterval\n  let firstFrameTimeout: TimeInterval\n  let startLockTimeout: TimeInterval\n}\n\n\n\nfunc report(_ message: String) {\n  fputs(message + "\\n", stderr)\n}\n\nfunc fail(_ code: CaptureExit, _ message: String) -> Never {\n  report(message)\n  exit(code.rawValue)\n}\n\nfunc parseOptions(_ arguments: [String]) -> CaptureOptions {\n  var values: [String: String] = [:]\n  var excludedUids: Set<String> = []\n  var index = 1\n  while index < arguments.count {\n    let key = arguments[index]\n    guard key.hasPrefix("--"), index + 1 < arguments.count else {\n      fail(.invalidArguments, "invalid argument: \\(key)")\n    }\n    if key == "--exclude-device-uid" {\n      excludedUids.insert(arguments[index + 1])\n    } else {\n      values[key] = arguments[index + 1]\n    }\n    index += 2\n  }\n  guard let name = values["--device-name"], !name.isEmpty,\n    let output = values["--output"], !output.isEmpty,\n    let lockPath = values["--start-lock-path"], lockPath.hasPrefix("/")\n  else {\n    fail(.invalidArguments, "--device-name, --output and an absolute --start-lock-path are required")\n  }\n  let uid = values["--device-uid"]\n  if let uid, uid.isEmpty { fail(.invalidArguments, "invalid --device-uid") }\n  func milliseconds(_ key: String, _ fallback: Double) -> TimeInterval {\n    guard let text = values[key] else { return fallback / 1000 }\n    guard let value = Double(text), value > 0 else { fail(.invalidArguments, "invalid \\(key)") }\n    return value / 1000\n  }\n  return CaptureOptions(\n    deviceName: name,\n    deviceUid: uid,\n    excludedUids: excludedUids,\n    outputURL: URL(fileURLWithPath: output),\n    startLockPath: lockPath,\n    deviceTimeout: milliseconds("--device-timeout-ms", 10_000),\n    firstFrameTimeout: milliseconds("--first-frame-timeout-ms", 10_000),\n    startLockTimeout: milliseconds("--start-lock-timeout-ms", 25_000)\n  )\n}\n\n\n\n\n\nfinal class StartLock {\n  private var descriptor: Int32 = -1\n\n  func acquire(at path: String, within timeout: TimeInterval) {\n    let directory = (path as NSString).deletingLastPathComponent\n    var directoryStatus = stat()\n    guard lstat(directory, &directoryStatus) == 0,\n      directoryStatus.st_mode & S_IFMT == S_IFDIR,\n      directoryStatus.st_uid == 0,\n      directoryStatus.st_mode & S_ISVTX != 0\n    else {\n      fail(.startFailed, "the start lock directory \\(directory) is not a root-owned sticky directory")\n    }\n    let opened = openLockFile(path)\n    var fileStatus = stat()\n\n    guard fstat(opened, &fileStatus) == 0, fileStatus.st_mode & S_IFMT == S_IFREG,\n      fileStatus.st_nlink == 1\n    else {\n      fail(.startLockUnusable, "the start lock \\(path) is not a regular file with one link")\n    }\n    let deadline = Date().addingTimeInterval(timeout)\n    while flock(opened, LOCK_EX | LOCK_NB) != 0 {\n      if Date() >= deadline {\n        fail(.startBusy, "another USB capture held the start lock for \\(Int(timeout * 1000))ms")\n      }\n      usleep(50_000)\n    }\n    descriptor = opened\n  }\n\n\n\n  private func openLockFile(_ path: String) -> Int32 {\n    let flags = O_RDONLY | O_NOFOLLOW | O_CLOEXEC | O_NONBLOCK\n    while true {\n      let created = open(path, flags | O_CREAT | O_EXCL, 0o644)\n      if created >= 0 {\n\n        guard fchmod(created, 0o644) == 0 else { failToOpen(path, errno) }\n        return created\n      }\n      guard errno == EEXIST else { failToOpen(path, errno) }\n      let existing = open(path, flags)\n      if existing >= 0 { return existing }\n      guard errno == ENOENT else { failToOpen(path, errno) }\n    }\n  }\n\n  private func failToOpen(_ path: String, _ code: Int32) -> Never {\n    let message = "could not open the start lock \\(path): \\(String(cString: strerror(code)))"\n    switch code {\n    case EACCES, EPERM, ELOOP: fail(.startLockUnusable, message)\n    default: fail(.startFailed, message)\n    }\n  }\n\n  func release() {\n    guard descriptor >= 0 else { return }\n    flock(descriptor, LOCK_UN)\n    close(descriptor)\n    descriptor = -1\n  }\n}\n\n\n
```

**File**: `packages/host-swift/swift/ios-usb-capture.swift` (modified, +6/-1)
```diff
@@ -410,4 +410,9 @@ DispatchQueue.main.asyncAfter(deadline: .now() + options.firstFrameTimeout) {
     fail(.noFrames, "no frame from the USB capture device was written; wake and unlock the device")
   }
 }
-withExtendedLifetime((stopSources, interruptions)) { dispatchMain() }
+// AVFoundation posts its notifications, the disconnect among them, from the main run loop, which
+// dispatchMain never runs. The main run loop also drains the main queue. CFRunLoopRun returns when
+// the run loop has no sources; the loop keeps the helper from falling through to exit 0.
+withExtendedLifetime((stopSources, interruptions)) {
+  while true { CFRunLoopRun() }
+}
```

#### Recent Merged Pull Requests:
- **PR #5372** (2026-12-03): chore(release): publish the ADC provider plugin (@thymikee)
- **PR #5371** (closed): feat(command-runtime): give every ref press a pre-dispatch receiver check (@strzhao)
- **PR #5365** (2026-12-03): fix(ci): download the cache action pin before Apple parallel groups (0.22) (@thymikee)
- **PR #5364** (2026-12-03): fix(ci): download the cache action pin before Apple parallel groups (@thymikee)
- **PR #5362** (2026-12-03): fix(ci): keep the xcodebuild transcript out of the runner build console (@thymikee)
- **PR #5359** (2026-12-03): refactor(ios-runner): drop the XCTest coordinate gesture fallback (@thymikee)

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

## X. host-kit): guard the detached channel unref so Bun parents keep the daemon they 

**RULE**:
When implementing operations in `packages/host-kit/src/internal/exec.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d25a6e6a`: host-kit): guard the detached channel unref so Bun parents keep the daemon they started. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/host-kit/src/internal/exec.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import type { ChildProcess } from 'node:child_process';
  unrefDetachedChannel,

test('unrefDetachedChannel skips a Bun-shaped channel that lacks unref', () => {
  // Bun exposes the IPC channel without an `unref` method (oven-sh/bun#33593, #5314); an
  // optional chain only guards a missing channel, so the call must check the method.
  const child = {
    channel: {} as ChildProcess['channel'],
    unref: () => {},
  } as unknown as ChildProcess;
  assert.doesNotThrow(() => unrefDetachedChannel(child));
});

test('unrefDetachedChannel unrefs a channel that carries unref', () => {
  let unrefCalls = 0;
  const child = {
    channel: {
      unref: () => {
        unrefCalls += 1;
      },
    },
    unref: () => {},
  } as unknown as ChildProcess;
  unrefDetachedChannel(child);
  assert.equal(unrefCalls, 1);
});
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d25a6e6a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: callstack-agent-device-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack-agent-device-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T00:47:15.552Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-callstack-agent-device-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack-agent-device-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T00:47:15.552Z`  
> **Learning ID**: `LEARN-EVO-callstack-agent-device-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack-agent-device-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/callstack-agent-device-learnings.md`  
> **Source**: github ([https://github.com/callstack/agent-device](https://github.com/callstack/agent-device))  
> **Source Version**: `59a640c0`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T00:47:01.645Z  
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
> **Harvest Timestamp**: 2026-12-02T00:47:01.455Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `callstack/agent-device`
- **Description**: Open source device layer for AI coding agents: a CLI, MCP server, and typed Node.js API to control mobile, web, TV, and desktop apps on devices and simulators, locally or in the cloud.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 5588 stars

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
 * `scroll`'s stop condition, in the script grammar beside its `recorded: true`
 * declaration (#3197): the hunt for an off-screen element IS the step, so a
 * recorded `scroll down --until <selector>` carries it and a hand-written script
 * can say the same. Without this the tokens fall through as positionals and the
 * daemon reads `--until` as the scroll amount. Distance stays a positional
 * (`scroll down 0.8`): `--pixels` and `--duration-ms` are `recorded: false`, and a
 * script grammar that accepted a flag the recorder cannot carry would write a line
 * the recording path could never reproduce.
 */
const SCROLL_SCRIPT_FLAG_MAP = new Map<string, ScriptFlagEntry>([
  ['--until', { key: 'until', kind: 'string' }],
  ['--max-passes', { key: 'maxPasses', kind: 'int' }],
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
  key: 'until' | 'maxPasses' | 'snapshotRaw' | 'snapshotDepth' | 'snapshotScope';
  kind: 'boolean' | 'int' | 'string';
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
    const nextArg = args[index + 1];
    if (entry === undefined || (entry.kind !== 'boolean' && nextArg === undefined)) {
      positionals.push(token);
      continue;
    }
    if (entry.kind === 'boolean') {
      Object.assign(flags, { [entry.key]: true });
      continue;
    }
    if (entry.kind === 'int') {
      const parsed = parseNonNegativeIntToken(nextArg);
      if (parsed === null) {
        positionals.push(token);
        continue;
      }
      Object.assign(flags, { [entry.key]: parsed });
    } else {
      Object.assign(flags, { [entry.key]: nextArg });
    }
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
export function formatDivergenceActionLabel(action: DivergenceActionLabelInput): string {
  if (!TYPED_TEXT_COMMANDS.has(action.command)) {
    const values = action.positionals.map((value) => formatScriptArg(value));
    return [action.command, ...values].join(' ');
  }
  const targetTokens = divergenceTypingTargetTokens(action);
  const targetLabel = targetTokens.map((value) => formatScriptArg(value)).join(' ');
  return [action.command, targetLabel, '<text>'].filter((part) => part.length > 0).join(' ');
}

/**
 * The identifying (non-text) posi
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
- **Issue #5286** (2026-12-01): **Settle waits 3.5 s when a gesture returns the screen to its starting state**
  *Symptoms*: ## Problem  `scroll refresh --settle` takes about 6 s after a pull to refresh that works. About 3.5 s of that is the post-gesture stale-snapshot guard waiting, although the screen is already final.  After a successful refresh the accessibility tree returns to exactly the pre-pull state. The stale-snapshot guard reads that match as "the capture may predate the gesture". It then keeps capturing (12–13 reads, 3.53–3.61 s) before settle confirms the tree. Any action whose correct result looks like the starting screen pays the same cost: pull to refresh, a toggle flipped back, or a reload.  ## Measurements  iPhone 17 Pro simulator, iOS 27.0, `main` at 4228173958. React Native shop app with a pull-to-refresh list. Five verified pulls per row; the values are medians, with the range in brackets.  | Command | Refresh that never ends (spinner stays) | Refresh that works | |---|---:|---:| | `scroll refresh --settle` | 3.19 s (3.13–3.34) | **6.09 s (6.03–6.19)** | | `scroll refresh` | 2.10 s (2.08–2.18) | 2.11 s (2.09–2.17) | | `gesture pan 190 170 0 350 600` | 1.14 s (1.13–1.15) | 1.16 s (1.15–1.17) |  The never-ending spinner settles fast: its label and geometry stay stable. Only the working refresh is slow.  Relevant code: - `packages/capture-kit/src/post-gesture-stability.ts` (the stale-snapshot guard, around line 275) - `packages/command-runtime/src/commands/interaction/runtime/stable-capture-signal.ts`  ## Expected  When the post-gesture tree equals the pre-gesture tree and the gua

- **Issue #5275** (2026-12-01): **Batch gesture steps are refused for readinessTimeoutMs**
  *Symptoms*: ## What happens  A batch `gesture` step is always refused, even when it doesn't pass `readinessTimeoutMs`:  `Batch step 1 gesture input is invalid: readinessTimeoutMs was removed; add an explicit wait for the target before the interaction`  A direct `gesture` call with the same input works. Only the batch path fails. A `gesture` (fling, swipe, pinch, etc.) can't run as a batch step. Batch fling steps in the new opt-in dp coordinate mode (#5284) are blocked.  ## Reproduction  Reproduces on `main` at `a4b31e34d` with the Node client:  ```ts await client.batch.run({   steps: [{ command: 'gesture', input: { kind: 'fling', direction: 'up' } }], }); ```  ## Cause  1. Step input is read with `readInput` and `readCommonInput` (`packages/command-surface/src/common-input-fields.ts`). Every common row's read result is assigned, so `readinessTimeoutMs` becomes an own `undefined` key. 2. In the `gesture` daemon writer (`packages/command-surface/src/interaction/gesture.ts`), that input is read again with `readGestureInput`. `readCommonInput` runs again. 3. For the retired `readinessTimeoutMs` row, `Object.hasOwn(record, key)` is checked in `refuseRetiredInput` (`packages/command-surface/src/input-audience.ts`). The own `undefined` key passes, so the step is refused.  ## Possible fix  Either fix works:  - Skip keys in `readCommonInput` when the read result is `undefined`. - Refuse in `refuseRetiredInput` only when `record[key] !== undefined`.  Add a regression test: a batch `gesture` step i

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

### Incident Patch 1: `af601582` (2026-12-01)
**Commit Message**: fix(release): make the local iOS runner xctestrun portable (#5290)

* fix(release): make the local iOS runner xctestrun portable

Xcode 27.1 writes CodeCoverageBuildableInfos with a host-absolute
SourceFilesCommonPathPrefix, and inserts the Main Thread Checker from the
build host's simulator runtime mount. The release packager refused both,
which failed the v0.21.45 "Publish iOS Simulator Runner" job. Drop both
from the staged xctestrun and keep refusing any other absolute path.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(release): ship the validated local runner xctestrun

Build the portable plist once: normalize the /private TESTROOT prefix,
drop only SourceFilesCommonPathPrefix from each coverage entry, drop the
Main Thread Checker only from its simulator runtime layout, validate that
object and write it as the staged xctestrun. Split packageLocalRunner so
the Fallow audit passes.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(release): keep untouched xctestrun values byte for byte

Parse the plutil xml1 output into a plist tree whose scalars keep their
source text, edit only the deliberate strings, validate that tree and
write it once. The JSON route 

**File**: `scripts/__tests__/ios-local-runner-xctestrun.test.ts` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+import assert from 'node:assert/strict';
+import { test } from 'vitest';
+import { portableXctestrunXml } from '../ios-local-runner-xctestrun.mjs';
+
+const mainThreadChecker =
+  '/var/run/com.apple.security.cryptexd/mnt/com.apple.iPhoneOS.SimulatorRuntime-v24.1.434.0.3hK1Gb/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS 27.0.simruntime/Contents/Resources/RuntimeRoot/usr/lib/libMainThreadChecker.dylib';
+
+const header = `<?xml version="1.0" encoding="UTF-8"?>
+<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
+<plist version="1.0">
+<dict>
+`;
+
+// The layout `plutil -convert xml1` writes for the runner's Xcode 27.1 build-for-testing.
+function xcode27Xml({
+  sourceFile = 'AgentDeviceRunnerApp.m',
+  testingEnvironment = '',
+}: {
+  sourceFile?: string;
+  testingEnvironment?: string;
+}) {
+  return `${header}	<key>CodeCoverageBuildableInfos</key>
+	<array>
+		<dict>
+			<key>Name</key>
+			<string>AgentDeviceRunner.app</string>
+			<key>SourceFiles</key>
+			<array>
+				<string>${sourceFile}</string>
+			</array>
+			<key>SourceFilesCommonPathPrefix</key>
+			<string>/Users/runner/_work/agent-device/agent-device/apple/runner/AgentDeviceRunner/AgentDeviceRunner/</string>
+		</dict>
+	</array>
+	<key>TestConfigurations</key>
+	<array>
+		<dict>
+			<key>TestTargets</key>
+			<array>
+				<dict>
+					<key>DefaultTestExecutionTimeAllowance</key>
+					<integer>9007199254740993</integer>
+					<key>EnvironmentVariables</key>
+					<dict>
+						<key>DYLD_INSERT_LIBRARIES</key>
+						<string>/usr/lib/libRPAC.dylib</string>
+					</dict>
+					<key>IsUITestBundle</key>
+					<true/>
+					<key>TestHostPath</key>
+					<string>__TESTROOT__/Debug-iphonesimulator/AgentDeviceRunnerUITests-Runner.app</string>
+					<key>TestTimeout</key>
+					<real>30</real>
+					<key>TestingEnvironmentVariables</key>
+					<dict>
+						<key>DYLD_FRAMEWORK_PATH</key>
+						<string>/private__TESTROOT__/Debug-iphonesimulator</string>
+${testingEnvironment}					</dict>
+				</dict>
+			</array>
+		</dict>
+	</array>
+</dict>
+</plist>
+`;
+}
+
+function insertedLibraries(value: string) {
+  return `						<key>DYLD_INSERT_LIBRARIES</key>
+						<string>${value}</string>
+`;
+}
+
+test('ships Xcode 27 xctestrun without the source prefix or Main Thread Checker, other values intact', () => {
+  const expected = xcode27Xml({})
+    .replace(/\t\t\t<key>SourceFilesCommonPathPrefix<\/key>\n.*\n/, '')
+    .replace('/private__TESTROOT__/', '__TESTROOT__/');
+  assert.equal(
+    portableXctestrunXml(xcode27Xml({ testingEnvironment: insertedLibraries(mainThreadChecker) })),
+    expected,
+  );
+  assert.match(expected, /<integer>9007199254740993<\/integer>/);
+  assert.match(expected, /<real>30<\/real>/);
+});
+
+test('keeps other inserted libraries without their /private TESTROOT prefix', () => {
+  const portable = portableXctestrunXml(
+    xcode27Xml({
+      testingEnvironment: insertedLibraries(
+        `/private__TESTROOT__/Debug-iphonesimulator/libProbe.dylib:${mainThreadChecker}`,
+      ),
+    }),
+  );
+  assert.ok(
+    portable.includes(
+      `${insertedLibraries('__TESTROOT__/Debug-iphonesimulator/libProbe.dylib')}\t\t\t\t\t</dict>`,
+    ),
+  );
+});
+
+test('refuses a host-absolute coverage source file', () => {
+  assert.throws(
+    () => portableXctestrunXml(xcode27Xml({ sourceFile: '/Users/runner/Secret.m' })),
+    /Absolute path in xctestrun: SourceFiles/,
+  );
+});
+
+test('refuses a Main Thread Checker outside a simulator runtime', () => {
+  assert.throws(
+    () =>
+      portableXctestrunXml(
+        xcode27Xml({
+          testingEnvironment: insertedLibraries('/tmp/probe/usr/lib/libMainThreadChecker.dylib'),
+        }),
+      ),
+    /Absolute path in xctestrun: DYLD_INSERT_LIBRARIES/,
+  );
+});
+
+test('refuses a numeric character reference that could hide an absolute path', () => {
+  assert.throws(
+    () =>
+      portableXctestrunXml(
+        xcode27Xml({
+          testingEnvironment: `						<key>DYLD_LIBRARY_PATH</key>
+						<string>&#47;Users/runner/lib</string>
+`,
+        }),
+      ),
+    /Unsupported xctestrun XML entity: &/,
+  );
+});
```

**File**: `scripts/ios-local-runner-xctestrun.d.mts` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+// Type surface for the plain-Node local runner packager helpers (they must stay runnable by bare
+// `node`). Keep it in step with the exports of `./ios-local-runner-xctestrun.mjs`.
+export function requireSafeRelativePath(relativePath: unknown): string;
+
+export function portableXctestrunXml(xml: string): string;
```

**File**: `scripts/ios-local-runner-xctestrun.mjs` (added, +229/-0)
```diff
@@ -0,0 +1,229 @@
+export function requireSafeRelativePath(relativePath) {
+  if (
+    typeof relativePath !== 'string' ||
+    relativePath.split('/').some((part) => !part || part === '.' || part === '..') ||
+    relativePath.includes('\\') ||
+    Array.from(relativePath).some((char) => char.charCodeAt(0) < 32)
+  ) {
+    throw new Error(`Unsafe local runner path: ${relativePath}`);
+  }
+  return relativePath;
+}
+
+const productKeys = new Set([
+  'ProductPaths',
+  'DependentProductPaths',
+  'TestHostPath',
+  'TestBundlePath',
+  'UITargetAppPath',
+]);
+
+const environmentKeys = [
+  'EnvironmentVariables',
+  'TestingEnvironmentVariables',
+  'UITargetAppEnvironmentVariables',
+];
+
+// Xcode inserts the Main Thread Checker from the build host's mounted simulator runtime.
+const mainThreadChecker =
+  /^\/.*\.simruntime\/Contents\/Resources\/RuntimeRoot\/usr\/lib\/libMainThreadChecker\.dylib$/;
+
+/**
+ * Returns the xctestrun XML to ship in the local runner archive, given `plutil -convert xml1`
+ * output. Xcode's coverage metadata names the build host's source directory, the Main Thread
+ * Checker path names its simulator runtime mount, and a TESTROOT on the canonical macOS path
+ * carries a `/private` prefix. Every other value keeps its plist type and source text. Throws
+ * if the returned plist still names a host-absolute or unsafe path.
+ */
+export function portableXctestrunXml(xml) {
+  const root = parsePlistXml(xml);
+  normalizeTestRoot(root);
+  for (const info of dictValue(root, 'CodeCoverageBuildableInfos')?.items ?? []) {
+    deleteDictValue(info, 'SourceFilesCommonPathPrefix');
+  }
+  for (const configuration of dictValue(root, 'TestConfigurations')?.items ?? []) {
+    for (const target of dictValue(configuration, 'TestTargets')?.items ?? []) {
+      dropMainThreadChecker(target);
+    }
+  }
+  validateXctestrunPaths(root);
+  return serializePlistXml(root);
+}
+
+function normalizeTestRoot(node) {
+  for (const child of node.items ?? node.entries?.map((entry) => entry.value) ?? []) {
+    normalizeTestRoot(child);
+  }
+  if (node.tag === 'string')
+    node.raw = node.raw.replaceAll('/private__TESTROOT__/', '__TESTROOT__/');
+}
+
+function dropMainThreadChecker(target) {
+  for (const environmentKey of environmentKeys) {
+    const environment = dictValue(target, environmentKey);
+    const libraries = dictValue(environment, 'DYLD_INSERT_LIBRARIES');
+    if (libraries?.tag !== 'string') continue;
+    const kept = decodeXmlText(libraries.raw)
+      .split(':')
+      .filter((item) => !mainThreadChecker.test(item));
+    if (kept.length) libraries.raw = escapeXmlText(kept.join(':'));
+    else deleteDictValue(environment, 'DYLD_INSERT_LIBRARIES');
+  }
+}
+
+function validateXctestrunPaths(node, key) {
+  for (const item of node.items ?? []) validateXctestrunPaths(item, key);
+  for (const entry of node.entries ?? []) validateXctestrunPaths(entry.value, entry.key);
+  if (node.tag === 'string') validateXctestrunPathValue(decodeXmlText(node.raw), key);
+}
+
+function validateXctestrunPathValue(value, key) {
+  if (productKeys.has(key)) {
+    const reference = /^__(?:TESTROOT|TESTHOST)__\/([^:]+)$/.exec(value);
+    if (!reference) throw new Error(`Non-relocatable xctestrun product reference: ${key}`);
+    requireSafeRelativePath(reference[1]);
+    return;
+  }
+  for (const item of value.split(':')) {
+    if (
+      item.startsWith('/') &&
+      !(key === 'DYLD_INSERT_LIBRARIES' && item === '/usr/lib/libRPAC.dylib')
+    ) {
+      throw new Error(`Absolute path in xctestrun: ${key}`);
+    }
+    const reference = /^__[A-Z_]+__\/(.*)$/.exec(item);
+    if (reference) requireSafeRelativePath(reference[1]);
+  }
+}
+
+function dictValue(dict, key) {
+  return dict?.entries?.find((entry) => entry.key === key)?.value;
+}
+
+function deleteDictValue(dict, key) {
+  if (dict?.entries) dict.entries = dict.entries.filter((entry) => entry.key !== key);
+}
+
+// A plist tree over the XML that `plutil -convert xml1` writes. Scalars keep their source text,
+// so an untouched integer, real, date or data value is written back byte for byte.
+const xmlHeader = [
+  '<?xml version="1.0" encoding="UTF-8"?>',
+  '<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">',
+  '<plist version="1.0">',
+];
+const scalarTags = new Set(['string', 'integer', 'real', 'date', 'data']);
+const xmlEntities = { amp: '&', lt: '<', gt: '>', quot: '"', apos: "'" };
+
+class PlistXmlCursor {
+  constructor(xml) {
+    this.tokens = xml.match(/<[^>]*>|[^<]+/g) ?? [];
+    this.index = 0;
+  }
+
+  peek() {
+    while (/^\s+$/.test(this.tokens[this.index] ?? '')) this.index += 1;
+    return this.tokens[this.index];
+  }
+
+  next() {
+    const token = this.peek();
+    this.index += 1;
+    return token;
+  }
+
+  expect(token) {
+    if (this.next() !== token) throw new Error(`Unsupported xctestrun XML: expected ${token}`);
+  }
+
+  // Scalar text 
```

**File**: `scripts/package-ios-local-runner.mjs` (modified, +82/-112)
```diff
@@ -3,6 +3,7 @@ import { createHash } from 'node:crypto';
 import fs from 'node:fs';
 import os from 'node:os';
 import path from 'node:path';
+import { portableXctestrunXml, requireSafeRelativePath } from './ios-local-runner-xctestrun.mjs';
 import { isReleaseVersion } from './release-version.mjs';
 import { computeRunnerSourceFingerprint } from '../packages/apple-runner/src/runner-source.ts';
 
@@ -16,57 +17,6 @@ function plist(file) {
   );
 }
 
-function requireSafeRelativePath(relativePath) {
-  if (
-    typeof relativePath !== 'string' ||
-    relativePath.split('/').some((part) => !part || part === '.' || part === '..') ||
-    relativePath.includes('\\') ||
-    Array.from(relativePath).some((char) => char.charCodeAt(0) < 32)
-  ) {
-    throw new Error(`Unsafe local runner path: ${relativePath}`);
-  }
-  return relativePath;
-}
-
-const productKeys = new Set([
-  'ProductPaths',
-  'DependentProductPaths',
-  'TestHostPath',
-  'TestBundlePath',
-  'UITargetAppPath',
-]);
-
-function validateXctestrunPaths(value, key) {
-  if (Array.isArray(value)) {
-    for (const item of value) validateXctestrunPaths(item, key);
-  } else if (value && typeof value === 'object') {
-    for (const [name, item] of Object.entries(value)) validateXctestrunPaths(item, name);
-  } else if (typeof value === 'string') {
-    validateXctestrunPathValue(value, key);
-  }
-}
-
-function validateXctestrunPathValue(value, key) {
-  if (productKeys.has(key)) {
-    const reference = /^__(?:TESTROOT|TESTHOST)__\/([^:]+)$/.exec(value);
-    if (!reference) throw new Error(`Non-relocatable xctestrun product reference: ${key}`);
-    requireSafeRelativePath(reference[1]);
-    return;
-  }
-  for (const item of value.split(':')) {
-    // Xcode emits a /private prefix for a TESTROOT on the canonical macOS path.
-    const portable = item.replace(/^\/private(?=__TESTROOT__\/)/, '');
-    if (
-      portable.startsWith('/') &&
-      !(key === 'DYLD_INSERT_LIBRARIES' && portable === '/usr/lib/libRPAC.dylib')
-    ) {
-      throw new Error(`Absolute path in xctestrun: ${key}`);
-    }
-    const reference = /^__[A-Z_]+__\/(.*)$/.exec(portable);
-    if (reference) requireSafeRelativePath(reference[1]);
-  }
-}
-
 function requireArm64Bundle(bundle) {
   const info = plist(path.join(bundle, 'Info.plist'));
   if (info.DTPlatformName !== 'iphonesimulator') {
@@ -105,22 +55,16 @@ function resolveReleaseSourceFingerprint(builtSourceFingerprint) {
   return computeRunnerSourceFingerprint(process.cwd(), 'packaged');
 }
 
-function packageLocalRunner(version, derivedPath, xctestrunPath, outputDir) {
-  const derived = path.resolve(derivedPath);
+function readCertifiedBuild(derived, sourceXctestrun) {
   const products = path.join(derived, 'Build', 'Products');
   const realProducts = path.join(fs.realpathSync(derived), 'Build', 'Products');
-  const sourceXctestrun = path.resolve(xctestrunPath);
   const xctestrun = requireSafeRelativePath(path.basename(sourceXctestrun));
   // The build script writes this after checking the build log and certifying the on-disk products.
-  const {
-    artifacts,
-    xcodeVersion,
-    xcodeBuildVersion,
-    sdkName,
-    sdkVersion,
-    sdkBuildVersion,
-    runnerSourceFingerprint: builtSourceFingerprint,
-  } = JSON.parse(fs.readFileSync(path.join(derived, '.agent-device-runner-cache.json'), 'utf8'));
+  const build = JSON.parse(
+    fs.readFileSync(path.join(derived, '.agent-device-runner-cache.json'), 'utf8'),
+  );
+  const { artifacts, xcodeVersion, xcodeBuildVersion, sdkName, sdkVersion, sdkBuildVersion } =
+    build;
   if (
     sdkName !== 'iphonesimulator' ||
     ![xcodeVersion, xcodeBuildVersion, sdkVersion, sdkBuildVersion].every(
@@ -136,69 +80,95 @@ function packageLocalRunner(version, derivedPath, xctestrunPath, outputDir) {
   ) {
     throw new Error('Local runner requires a certified iOS simulator build');
   }
-  validateXctestrunPaths(plist(sourceXctestrun));
-  const runnerSourceFingerprint = resolveReleaseSourceFingerprint(builtSourceFingerprint);
+  return { build, products, realProducts, xctestrun };
+}
 
+function resolveAppPaths(productPaths, products) {
   const appPaths = new Set();
-  for (const product of artifacts.productPaths) {
+  for (const product of productPaths) {
     const relative = requireSafeRelativePath(path.relative(products, product));
     const parts = relative.split('/');
     const appIndex = parts.findIndex((part) => part.endsWith('.app'));
     if (appIndex < 0) throw new Error(`Expected an app product: ${relative}`);
     appPaths.add(parts.slice(0, appIndex + 1).join('/'));
   }
   if (!appPaths.size) throw new Error('No iOS simulator app products');
+  return appPaths;
+}
 
-  const stage = fs.mkdtempSync(path.join(os.tmpdir(), 'agent-device-ios-local-runner-'));
-  try {
-    const stagedXctestrun = path.join(stage, xctestrun);
-    execFileSync('plutil', ['-convert', 'xml1', '-o', stagedXctestrun, sourceXctestrun]);
-    fs.writeFileSync(

```

**File**: `vitest.config.ts` (modified, +2/-0)
```diff
@@ -202,6 +202,8 @@ export default defineConfig({
             // helper families are rebuilt through the shared release/size-report owner.
             'scripts/__tests__/prepare-publish-assets.test.ts',
             'scripts/__tests__/build-package-xcuitest.test.ts',
+            // The release local runner's xctestrun portability rule, over the plist shape Xcode writes.
+            'scripts/__tests__/ios-local-runner-xctestrun.test.ts',
             // The packager's Swift comment scanner: pure string transform, and the only place a
             // literal that looks like a comment (a URL, a raw or multi-line literal) is proven
             // to survive packaging before the npm package ships unbuildable Swift.
```

---

### Incident Patch 2: `59a640c0` (2026-12-01)
**Commit Message**: docs(security): design remote web network confinement (#5306)

* docs(security): design remote web network confinement

* docs(security): phase remote web confinement

* docs(security): correct Chromium proxy bypass

* docs(security): require isolated confined browser sessions

* docs(security): bind remote web confinement to session state

* docs(security): cover DNS64 in remote web confinement design

* docs(security): close remote web confinement design gaps

* docs(security): state remote web confinement prerequisites

**File**: `docs/experiments/remote-web-public-network-confinement.md` (added, +236/-0)
```diff
@@ -0,0 +1,236 @@
+# Remote web public-network confinement
+
+## Status
+
+Design proposal. [#5243](https://github.com/callstack/agent-device/pull/5243) introduces
+`remote_web_public_network_unenforced` for remote tenant web commands.
+The refusal is absent from the `main` revision that this proposal targets.
+Land #5243 before landing the confinement implementation. Keep its refusal until the final phase.
+
+## Security invariant
+
+A browser that belongs to a request with `internal.publicNetworkOnly` must not create an external
+network connection to an address that is not globally reachable. The authenticated, daemon-owned
+proxy hop is the sole local exception. This rule applies to every browser-created connection for
+the session, not only the URL supplied to `open`.
+
+The enforcement point must select and connect the destination IP address. A URL check, a DNS check
+followed by a browser connection, or inspection after a request cannot enforce the invariant.
+
+## Required boundary
+
+Use one daemon-owned explicit forward proxy for confined web sessions. Start the proxy before the
+first browser process for a confined session. Keep it alive until that browser is closed. Configure
+the browser with a fixed proxy and no direct fallback.
+
+The proxy must apply these rules:
+
+1. Accept connections only on a loopback listener. Authenticate the browser to a per-session proxy
+   endpoint or use an equivalent OS-protected socket. Apply global and per-session connection limits.
+   Proxy loss revokes the confinement lease and terminates the browser before any replacement proxy
+   can accept its connections. Another local user can discover and replace an unprotected listener.
+2. Accept only HTTP proxy requests and HTTP `CONNECT` requests.
+3. Parse the authority once. Reject user information, malformed ports, IP zone identifiers, and
+   non-canonical or ambiguous IP address forms.
+4. Permit only absolute-form `http` and `ws` requests. A `CONNECT` tunnel is opaque after admission:
+   enforce its destination address at the proxy and restrict browser transports at launch. Treat any
+   external transport that can bypass the proxy as denied until its enforcement path is proven.
+5. Resolve a hostname for each new upstream connection. Never reuse a browser-supplied resolution.
+6. Classify every resolved address. Reject the request when any answer is unspecified, loopback,
+   link-local, private, carrier-grade NAT, documentation, benchmarking, multicast, reserved, or
+   otherwise non-unicast. Deny `2001::/23` by default. Admit a more-specific assignment only when
+   the current [IANA IPv6 Special-Purpose Address Registry](https://www.iana.org/assignments/iana-ipv6-special-registry)
+   marks it globally reachable and no other exclusion applies. Also reject every address assigned
+   to a current daemon-host network interface, including a publicly routed address. Apply IPv4
+   classification and local-interface comparison to IPv4-mapped IPv6 addresses. Reject
+   IPv4-embedded IPv6 answers, including DNS64
+   synthesis under a network-specific Pref64, unless the proxy can prove the embedded IPv4
+   destination is public and the translated peer is not on a local interface. If the prefix cannot
+   be identified and checked, refuse the answer set.
+7. Connect to one admitted numeric address from that resolution result. Do not resolve the hostname
+   again in the connection API. Preserve the original hostname only for the HTTP `Host` field and
+   TLS server name that pass through the tunnel.
+8. Apply the same resolution and connection rule to an absolute-form HTTP request and to `CONNECT`.
+9. Re-resolve on a new connection, including after redirects, connection failure, proxy retry, and
+   keep-alive expiry. A previously admitted address does not admit a different address.
+10. Bound request headers, connection count, DNS time, connect time, idle time, and bytes buffered
+    before either side applies backpressure.
+11. Require absolute-form targets for ordinary HTTP. Treat the parsed target as the only authority,
+    and overwrite `Host` from that authority after admission.
+12. Reject conflicting or ambiguous `Content-Length`, `Transfer-Encoding`, and upgrade framing.
+    Remove proxy credentials and hop-by-hop headers before forwarding. Preserve only the one valid
+    WebSocket upgrade shape.
+13. Emit typed refusal details without returning resolved private addresses to the remote caller.
+
+The browser launch must use the fixed proxy as its only network route. It must set
+`--proxy-bypass-list="<-loopback>"`; an empty bypass list retains Chromium's implicit direct rules
+for localhost, link-local, and unspecified addresses. Chromium documents `<-loopback>` as the
+subtractive rule for those implicit bypasses in
+[Proxy support in Chrome](https://chromium.googlesource.com/chromium/src/+/master/net/docs/proxy.md#proxy-config-url-patterns_subtract-implicit-rules).
+The launch must also disable
```

---

### Incident Patch 3: `0c22a408` (2026-11-30)
**Commit Message**: fix(capture): preserve native profiler and log process ownership (#5254)

* fix(capture): preserve native profiler and log process ownership

* fix(capture): retain failed handoffs and distinguish log write failures

* refactor(capture): share retryable app-log cleanup steps

* fix(capture): keep finish-derived app-log handles internal

* fix(perf): use local admission when xctrace identity is unavailable

* test(smoke): exercise native Android profiler and simulator log stops

* test(android): run native profiler smoke on a root-capable emulator

* fix(android): use supported Simpleperf report options

**File**: `.github/actions/smoke-ios-run/action.yml` (modified, +3/-0)
```diff
@@ -82,6 +82,9 @@ runs:
         '
         node bin/agent-device.mjs prepare ios-runner --platform ios --udid "${{ inputs.simulator-udid }}" --timeout "$AGENT_DEVICE_IOS_PREPARE_TIMEOUT_MS" --json
       shell: bash
+    - name: Verify simulator app log capture and stop
+      shell: bash
+      run: bash scripts/smoke/ios-simulator-logs.sh "${{ inputs.simulator-udid }}"
     - name: Run iOS Settings replay smoke test
       run: |
         node bin/agent-device.mjs test test/integration/replays/ios/simulator/01-settings.ad --udid "${{ inputs.simulator-udid }}" --retries 2 --debug --artifacts-dir test/artifacts/replays-ios-simulator-smoke --report-junit test/artifacts/replays-ios-simulator-smoke.junit.xml
```

**File**: `.github/workflows/android.yml` (modified, +13/-0)
```diff
@@ -84,6 +84,19 @@ jobs:
         if: steps.impact.outputs.run != 'false'
         run: node --experimental-strip-types scripts/node-test-tmpdir.ts --test test/integration/smoke-android-emulator-coverage.test.ts
 
+      - name: Run native profiler smoke on a root-capable emulator
+        if: steps.impact.outputs.run != 'false'
+        uses: reactivecircus/android-emulator-runner@b530d96654c385303d652368551fb075bc2f0b6b # v2.35.0
+        with:
+          api-level: 36
+          arch: x86_64
+          profile: pixel_7
+          target: google_apis
+          avd-name: native-perf
+          emulator-options: -no-window -gpu swiftshader_indirect -no-snapshot -noaudio -no-boot-anim -no-metrics
+          script: |
+            bash scripts/smoke/android-native-perf.sh "$(adb get-serialno)" "${{ steps.fixture-app.outputs.apk-path }}" "${{ steps.fixture-app.outputs.app-id }}"
+
       - name: Setup Android system image
         if: steps.impact.outputs.run != 'false'
         uses: ./.github/actions/setup-android-system-image
```

**File**: `packages/capture-kit/src/app-log-live-handle.ts` (modified, +16/-0)
```diff
@@ -64,3 +64,19 @@ function assertConfirmedCleanup(outcome: CleanupOutcome, cause?: unknown): void
     cause,
   );
 }
+
+/** Runs cleanup in order and retains failed steps for retry. */
+export async function settleAppLogCleanupSteps(
+  steps: Set<() => Promise<void>>,
+): Promise<unknown[]> {
+  const failures: unknown[] = [];
+  for (const step of steps) {
+    try {
+      await step();
+      steps.delete(step);
+    } catch (error) {
+      failures.push(error);
+    }
+  }
+  return failures;
+}
```

**File**: `packages/capture-kit/src/app-log-pid-process.ts` (modified, +6/-16)
```diff
@@ -8,7 +8,10 @@ import type {
   AppLogProcessCommand,
   AppLogRuntimeHost,
 } from '@agent-device/contracts/app-log-runtime';
-import { createAppLogLiveHandleFromFinish } from './app-log-live-handle.ts';
+import {
+  createAppLogLiveHandleFromFinish,
+  settleAppLogCleanupSteps,
+} from './app-log-live-handle.ts';
 import { monitorPidScopedProcess } from './app-log-pid-monitor.ts';
 
 export type PidScopedAppLogProcessOptions = Readonly<{
@@ -56,7 +59,7 @@ export async function createPidScopedAppLogProcess(
       state = 'active';
     }
   } catch (error) {
-    await settleCleanupSteps(
+    await settleAppLogCleanupSteps(
       new Set([
         async () => await active?.terminate(),
         async () => {
@@ -122,7 +125,7 @@ async function finishPidScopedProcess(
     setState(state: AppLogLiveSnapshot['state']): void;
   }>,
 ) {
-  const failures = await settleCleanupSteps(input.cleanupSteps);
+  const failures = await settleAppLogCleanupSteps(input.cleanupSteps);
   if (failures.length > 0) {
     input.setState('failed');
     return {
@@ -141,16 +144,3 @@ async function finishPidScopedProcess(
     },
   } as const;
 }
-
-async function settleCleanupSteps(steps: Set<() => Promise<void>>): Promise<unknown[]> {
-  const failures: unknown[] = [];
-  for (const step of steps) {
-    try {
-      await step();
-      steps.delete(step);
-    } catch (error) {
-      failures.push(error);
-    }
-  }
-  return failures;
-}
```

**File**: `packages/capture-kit/src/capture-admission/perf-capture-session-resource.ts` (modified, +41/-0)
```diff
@@ -13,6 +13,11 @@ import type { DurableCaptureSessionBinding } from '../durable-capture/index.ts';
 import { createDurableCaptureResource } from './durable-capture-resource.ts';
 import type { DurableCaptureFinishIntent } from './durable-capture-resource.ts';
 import type { PerfCaptureAdmissionLedger } from './perf-capture-admission-ledger.ts';
+import type { AppError } from '@agent-device/kernel/errors';
+import {
+  decodeEncodedDescriptor,
+  createOpenResourceEnvelope,
+} from '../durable-resource-envelope.ts';
 import { perfCaptureResourceStore } from './perf-capture-resource-store.ts';
 
 export const perfCaptureDurableResource = createDurableCaptureResource<
@@ -51,6 +56,42 @@ export function adoptStartedPerfCapture(params: {
   return perfCaptureDurableResource.adoptStarted(params);
 }
 
+export function retainFailedPerfCaptureStart(
+  params: Pick<
+    Parameters<typeof adoptStartedPerfCapture>[0],
+    'admissionLedger' | 'binding' | 'device' | 'owner' | 'fence'
+  > & { resourcePath: string; failure: AppError },
+): void {
+  const { binding, device, owner, fence, failure, resourcePath, admissionLedger } = params;
+  const descriptor = decodeEncodedDescriptor(failure.details?.descriptor);
+  if (binding.canPersist() && descriptor) {
+    try {
+      const prior = perfCaptureResourceStore.read(resourcePath);
+      if (
+        prior.status === 'missing' ||
+        (prior.status === 'decoded' &&
+          prior.envelope.lifecycle === 'completed' &&
+          prior.envelope.fence.generation < fence.generation)
+      ) {
+        const envelope = createOpenResourceEnvelope('perf-capture', {
+          device,
+          owner,
+          input: { sessionId: binding.address, fence },
+          descriptor,
+        });
+        perfCaptureResourceStore.write(resourcePath, {
+          ...envelope,
+          metadata: { phase: 'cleanup-pending', cleanupStatus: 'cleanup-pending' },
+        });
+        return;
+      }
+    } catch {
+      // A failed publication still requires the process-local admission block.
+    }
+  }
+  admissionLedger.blockUndurableCleanup(device, failure.message);
+}
+
 export function finishLivePerfCapture(params: {
   binding: DurableCaptureSessionBinding<'perf-capture', PerfNativeCaptureLiveHandle>;
   intent: DurableCaptureFinishIntent;
```

**File**: `packages/capture-kit/src/durable-resource-envelope.ts` (modified, +1/-1)
```diff
@@ -165,7 +165,7 @@ function decodeFence(value: unknown): ResourceOwnershipFence | null {
   return Object.freeze({ token: value.token, generation: value.generation });
 }
 
-function decodeEncodedDescriptor(value: unknown): EncodedDurableDescriptor | null {
+export function decodeEncodedDescriptor(value: unknown): EncodedDurableDescriptor | null {
   if (
     !isObject(value) ||
     !isNonNegativeInteger(value.version) ||
```

**File**: `packages/capture-kit/src/index.ts` (modified, +1/-1)
```diff
@@ -8,7 +8,7 @@ export {
   createAppLogStartResult,
   decodeAppLogProcessMarker,
 } from './app-log-runtime.ts';
-export { createAppLogLiveHandle, createAppLogLiveHandleFromFinish } from './app-log-live-handle.ts';
+export { createAppLogLiveHandle, settleAppLogCleanupSteps } from './app-log-live-handle.ts';
 export { createHostAudioProbeCaptureOperations } from './audio-probe-runtime.ts';
 export { decodeDurableDescriptor } from './durable-descriptor-codec.ts';
 export { createRetryableCleanup } from '@agent-device/contracts/durable-resource';
```

**File**: `packages/daemon/src/resources/__tests__/app-log-session-resource.test.ts` (modified, +7/-15)
```diff
@@ -4,11 +4,7 @@ import path from 'node:path';
 import { expect, test, vi } from 'vitest';
 import type { CleanupOutcome } from '@agent-device/contracts/durable-resource';
 import { localRuntimeOwner } from '@agent-device/contracts/platform-runtime';
-import {
-  createAppLogLiveHandleFromFinish,
-  createAppLogStartResult,
-  createDurableResourceEnvelope,
-} from '@agent-device/capture-kit';
+import { createAppLogStartResult, createDurableResourceEnvelope } from '@agent-device/capture-kit';
 import { PendingTransferGuard } from '@agent-device/contracts/async-lifecycle';
 import { createTestAppLogLiveHandle, mkdtempForTestSync } from '@agent-device/test-kit';
 import { AppError } from '@agent-device/kernel/errors';
@@ -281,23 +277,19 @@ test('lost durable record during failed adoption installs a same-device process
   ).toThrow(/process-local/);
 });
 
-test('app-log disposes on a failed finish because its retry is that same finish and the log file survives it', async () => {
+test('app-log disposes after a failed finish and preserves the captured log', async () => {
   const directory = mkdtempForTestSync('app-log-failed-finish-');
   const logPath = path.join(directory, 'app.log');
   fs.writeFileSync(logPath, 'launch\n');
   const context = makeContext();
   const finishError = new Error('logcat stream stop could not be confirmed');
-  let finishAttempts = 0;
-  const handle = createAppLogLiveHandleFromFinish({
+  const forceCleanup = vi.fn(async () => ({ status: 'cleaned' }) as const);
+  const handle = createTestAppLogLiveHandle({
     inspect: () => ({ backend: 'android', state: 'active', startedAt: 1 }),
     finish: async () => {
-      finishAttempts += 1;
-      if (finishAttempts === 1) throw finishError;
-      return {
-        status: 'completed',
-        result: { backend: 'android', outputPath: logPath, completedAt: 2 },
-      };
+      throw finishError;
     },
+    forceCleanup,
   });
   const envelope = createDurableResourceEnvelope({
     resourceKind: 'app-log',
@@ -322,7 +314,7 @@ test('app-log disposes on a failed finish because its retry is that same finish
     }),
   ).rejects.toBe(finishError);
 
-  expect(finishAttempts).toBe(2);
+  expect(forceCleanup).toHaveBeenCalledOnce();
   expect(fs.readFileSync(logPath, 'utf8')).toBe('launch\n');
   expect(appLogResourceStore.read(context.resourcePath)).toMatchObject({
     status: 'decoded',
```

#### Recent Merged Pull Requests:
- **PR #5319** (2026-12-01): feat(cli)!: drive cloud sessions through installed plugin packages (@thymikee)
- **PR #5318** (2026-12-01): feat(revyl): drive booked sessions through hostedAttachment (@thymikee)
- **PR #5312** (closed): feat: show cloud device offers in catalog (@thymikee)
- **PR #5311** (2026-12-01): ci: use the Blacksmith checkout on Linux Blacksmith jobs (@thymikee)
- **PR #5310** (2026-12-01): ci: run the remaining pull request jobs on Blacksmith (@thymikee)
- **PR #5306** (2026-12-01): docs(security): design remote web network confinement (@thymikee)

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

## X. release): make the local iOS runner xctestrun portable

**RULE**:
When implementing operations in `scripts/__tests__/ios-local-runner-xctestrun.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in callstack/agent-device. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `af601582`: release): make the local iOS runner xctestrun portable. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/__tests__/ios-local-runner-xctestrun.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import assert from 'node:assert/strict';
import { test } from 'vitest';
import { portableXctestrunXml } from '../ios-local-runner-xctestrun.mjs';

const mainThreadChecker =
  '/var/run/com.apple.security.cryptexd/mnt/com.apple.iPhoneOS.SimulatorRuntime-v24.1.434.0.3hK1Gb/Library/Developer/CoreSimulator/Profiles/Runtimes/iOS 27.0.simruntime/Contents/Resources/RuntimeRoot/usr/lib/libMainThreadChecker.dylib';

const header = `<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
`;

// The layout `plutil -convert xml1` writes for the runner's Xcode 27.1 build-for-testing.
function xcode27Xml({
  sourceFile = 'AgentDeviceRunnerApp.m',
  testingEnvironment = '',
}: {
  sourceFile?: string;
  testingEnvironment?: string;
}) {
  return `${header}	<key>CodeCoverageBuildableInfos</key>
	<array>
		<dict>
			<key>Name</key>
			<string>AgentDeviceRunner.app</string>
			<key>SourceFiles</key>
			<array>
				<string>${sourceFile}</string>
			</array>
			<key>SourceFilesCommonPathPrefix</key>
			<string>/Users/runner/_work/agent-device/agent-device/apple/runner/AgentDeviceRunner/Ag
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `af601582` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

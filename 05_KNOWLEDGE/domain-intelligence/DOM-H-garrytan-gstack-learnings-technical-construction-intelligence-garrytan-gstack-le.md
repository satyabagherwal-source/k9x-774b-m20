# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: garrytan-gstack-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "garrytan-gstack-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T03:52:19.391Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-garrytan-gstack-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [garrytan-gstack-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T03:52:19.391Z`  
> **Learning ID**: `LEARN-EVO-garrytan-gstack-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: F (Design Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from garrytan-gstack-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/garrytan-gstack-learnings.md`  
> **Source**: github ([https://github.com/garrytan/gstack](https://github.com/garrytan/gstack))  
> **Source Version**: `3b9730d8`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T03:52:03.175Z  
> **Learning ID**: `learn-github-garrytan-gstack`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): garrytan/gstack

> **Canonical Artifact**: `07_PROJECT_LEARNING/garrytan-gstack-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/garrytan/gstack](https://github.com/garrytan/gstack))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T03:52:03.024Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `garrytan/gstack`
- **Description**: Ship agent-written code you can trust: review, QA, a destructive-command guard and PRs that carry their own evidence, for Claude Code and other coding agents.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 143120 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `autoplan/bin/phase-publication-hook.ts`
```
#!/usr/bin/env -S bun --no-env-file --config=/dev/null
/** A native parent publication barrier at Autoplan's exact Read boundaries. */
import * as fs from 'node:fs';
import * as path from 'node:path';
import * as os from 'node:os';
import { createHash } from 'node:crypto';
import { fileURLToPath } from 'node:url';
import { isDeepStrictEqual } from 'node:util';
import { extractImplementationPlan, checkPhaseImplementation, acceptedBlocks, canonicalDestination } from '../../bin/gstack-autoplan-snapshot';
import { autoplanPhaseCompletions } from '../../lib/autoplan-phase-publication';
import { nativePathSpelling, ownedNativePath, sameNativePath, type ClaudeParentPublicEvent } from '../../lib/claude-journal-records';
import { ownedRecordLimit, ownedRetainedLimit, type JournalPrefix, type OwnedRead, type OwnedReadMeasure } from '../../lib/claude-owned-journal';
import { bashJson, readGuardJournal, textResult, DEDUP_REPLY } from './guard-journal';
import { REASONS, reasonCode, reasonText, type Detail, type ReasonCode } from './guard-reasons';
import { logGuardDecision } from './guard-log';
import { approveOwnedRead, renderSectionBase, userRenderRoot } from './owned-read';

const PHASES = ['ceo', 'design', 'dx', 'eng', 'tasks'] as const;
type Phase = typeof PHASES[number];
type Event = ClaudeParentPublicEvent;
type Use = Event & { kind: 'use' };
type Tool = Extract<Event, { toolUseId: string }>;
type Turn = Extract<Event, { kind: 'end_turn' | 'user_turn' }>;
const isUse = (e: Event): e is Use => e.kind === 'use';
/** ENG-5: one pass groups each tool id's uses and results, so evaluation never rescans per tool. */
function byTool(events: readonly Event[]) {
  const uses = new Map<string, Use[]>(), results = new Map<string, Tool[]>();
  for (const e of events) if (e.kind === 'use' || e.kind === 'result') {
    const map = (e.kind === 'use' ? uses : results) as Map<string, Tool[]>, list = map.get(e.toolUseId) ?? [];
    list.push(e); map.set(e.toolUseId, list);
  }
  return { uses: (id: string) => uses.get(id) ?? [], results: (id: string) => results.get(id) ?? [] };
}
type Tools = ReturnType<typeof byTool>;
const number: Record<Phase, number> = { ceo: 1, design: 2, dx: 2.5, eng: 3, tasks: 4 };
const object = (x: unknown): x is Record<string, any> => x !== null && typeof x === 'object' && !Array.isArray(x);
const positive = (x: unknown): x is number => Number.isSafeInteger(x) && (x as number) > 0;
const hash = (x: string | Buffer) => createHash('sha256').update(x).digest('hex');
/** Fold the native spelling first, then require it to be absolute and already normal (`..` stays rejected). */
const ownPath = (value: unknown): value is string => ownedNativePath(value);
/** One native spelling on both sides of every path compare. */
const samePath = (a: unknown, b: unknown): boolean => sameNativePath(a, b);
/** Claude's Read expands a leading ~ before the tool runs; resolve the same file. */
const requestedPath = (cwd: string, file: string) =>
  nativePathSpelling(path.resolve(cwd, file.replace(/^~(?=[\\/]|$)/, () => os.homedir())));
/**
 * The file a Write/Edit path names, realpathed so a symlinked plan directory
 * compares equal to init's canonical paths. realpath resolves a leaf link too; a
 * missing target or dangling link keeps the literal spelling. An aliased active
 * plan never binds, because invocation() reads it through read(), which denies aliases.
 */
const canonicalRequested = (cwd: string, file: unknown): string | undefined => {
  if (typeof file !== 'string') return;
  const literal = requestedPath(cwd, file);
  try { return fs.realpathSync(literal); } catch { return literal; }
};
/** Keys Claude Code's schema parse may drop from the journaled raw input (Agent's fork-subagent gate drops run_in_background). */
export const SCHEMA_STRIPPED: Record<string, readonly string[]> = { Agent: ['run_in_background'] };
/** The reviewer dispatch input the guard accepts; snapshot manifests are unchanged by it. */
export const AGENT_KEYS: readonly string[] = ['prompt', 'description', 'subagent_type', 'run_in_background'];
/** The newest Claude Code release the pinned PTY runs and the schema canary have checked. */
export const CHECKED_CLAUDE_CODE = '2.1.326';
/**
 * Claude records the model's raw input in the journal but hands PreToolUse its
 * schema-parsed form: file_path resolved (C:\x/y becomes C:\x\y) and keys the
 * schema lacks dropped. Compare file_path as the file it names, drop only the
 * documented strips; every other field stays exact.
 */
export const nativeToolInput = (input: unknown, cwd: string, tool?: string): unknown => {
  if (!object(input)) return input;
  const out: Record<string, unknown> = { ...input };
  if (typeof out.file_path === 'string') out.file_path = requestedPath(cwd, out.file_path);
  for (const key of SCHEMA_STRIPPED[tool ?? ''] ?? []) delete out[key];
  return out;
};
const versionParts = (v: string) => /^(\d+)\.(\d+)\.(\d+)/.exec(v)?.slice(1).map(Number);
/** True only for a parseable version above the checked release. */
export function newerThanChecked(version: string | undefined): boolean {
  const a = version && versionParts(version), b = versionParts(CHECKED_CLAUDE_CODE)!;
  if (!a) return false;
  for (let i = 0; i < 3; i++) if (a[i] !== b[i]) return a[i]! > b[i]!;
  return false;
}
class BoundaryError extends Error {
  constructor(readonly code: string, readonly detail: Detail = {}) { super(code); }
}
function fail(code: ReasonCode | `unrecognized_shape:${string}`, detail?: Detail): never { throw new BoundaryError(code, detail); }
export interface PublicationHookInput {
  hook_event_name: 'PreToolUse'; session_id: string; transcript_path: string; cwd: string;
  tool_name: string; tool_use_id: string; tool_input: Record<string, unknown>; agent_id?: string | null;
}
/** What tests and callers see; the hook runner keeps the code and detail. */
export type PublicationDecision = { allow: true; unverified?: string } | { allow: false; reason: string };
type Decision = { allow: true; unverified?: string; detail?: Detail } | { allow: false; reason: string; code: string; detail?: Detail };
const visible = (d: Decision): PublicationDecision =>
  d.allow ? (d.unverified ? { allow: true, unverified: d.unverified } : { allow: true }) : { allow: false, reason: d.reason };
interface Invocation { activePlan: string; restorePath: string; originalSha256: string; start: number }

/** Stable, bounded regular bytes; links never establish an artifact identity. */
function read(file: string, immutable = false): string {
  if (!ownPath(file) || !samePath(fs.realpathSync(file), file)) fail('snapshot', { cause: 'An artifact path is unavailable or aliased' });
  const fd = fs.openSync(file, fs.constants.O_RDONLY | fs.constants.O_NOFOLLOW);
  try {
    const before = fs.fstatSync(fd, { bigint: true });
    if (!before.isFile() || before.size > 32n * 1024n * 1024n ||
        (immutable && process.platform !== 'win32' && (before.mode & 0o222n) !== 0n)) fail('snapshot', { cause: 'An artifact is not immutable bounded data' });
    const bytes = fs.readFileSync(fd), after = fs.fstatSync(fd, { bigint: true }), current = fs.lstatSync(file, { bigint: true });
    if (!current.isFile() || before.dev !== current.dev || before.ino !== current.ino ||
        before.size !== after.size || before.mtimeNs !== after.mtimeNs || before.size !== current.size ||
        before.mtimeNs !== current.mtimeNs || before.size !== BigInt(bytes.length)) fail('snapshot', { cause: 'An artifact changed during read' });
    const text = bytes.toString('utf8');
    if (!Buffer.from(text).equals(bytes)) fail('snapshot', { cause: 'An artifact is not complete UTF-8' });
    return text;
  } finally { fs.closeSync(fd); }
}

function phaseName(file: unknown, cwd: string): Phase | undefined {
  if (typeof file !== 'string') return;
  const requested = requestedPath(cwd, file);
  const name = /^((?:ceo|design|dx|eng)-phase|tasks-aggregator)\.md$/.exec(path.basename(requested));
  if (!name || path.basename(path.dirname(requested)) !== 'sections' ||
      path.basename(path.dirname(path.dirname(requested))) !== 'autoplan') return;
  return (name[1] === 'tasks-aggregator' ? 'tasks' : name[1]!.split('-')[0]) as Phase;
}

function driver(file: unknown, cwd: string, root: string): Phase | undefined {
  const phase = phaseName(file, cwd);
  if (!phase) return;
  const requested = requestedPath(cwd, file as string), base = path.basename(requested);
  const canonical = path.join(root, 'autoplan', 'sections', base), actual = fs.realpathSync(requested);
  if (samePath(fs.realpathSync(canonical), canonical)) {
    if (samePath(actual, canonical)) return phase;
    // setup serves the gbrain :user render (#2569) from exactly one render root,
    // whose section links point back into it. That render is this installation
    // only at its exact path and only with the install's bytes after that rewrite.
    const render = userRenderRoot();
    if (render && samePath(actual, path.join(render, 'autoplan', 'sections', base)) &&
        read(actual) === renderSectionBase(read(canonical), render)) return phase;
  }
  return fail('foreign_install');
}

interface Consumer { phase: Phase; content?: string; kind: 'Read' | 'Agent' }
function artifactName(file: unknown, cwd: string, includeClose = false): Phase | undefined {
  if (typeof file !== 'string') return;
  const requested = requestedPath(cwd, file), base = path.basename(requested);
  const match = /^autoplan-(ceo|design|dx|eng)-.+$/.exec(path.basename(path.dirname(requested)));
  if (!match || !['methodology.md', 'methodology.json', 'native-prompt.md', 'snapshot.json',
    'source-implementation.md', `${match[1]}-implementation.md`, ...(includeClose ? ['close-packet.md'] : [])].includes(base)) return;
  return match[1] as Phase;
}
function candidate(use: { name?: string; input?: Record<string, unknown> }, cwd: string): boolean {
  return use.name === 'Read' ? !!(phaseName(use.input?.file_path, cwd) || artifactNam
```

### Core Architecture Module: `bin/gstack-render.ts`
```
#!/usr/bin/env -S bun --no-env-file --config=/dev/null
/**
 * gstack-render — render a local HTML file through a browser: Aside when it
 * is running, otherwise gstack's own headless browser (the browse daemon).
 *
 *   bun run ~/.claude/skills/gstack/bin/gstack-render.ts <file.html> [options] [steps...]
 *
 * Options
 *   --serve-root <dir>        directory served over loopback (default: the file's dir)
 *   --wait-selector <sel>     wait until this selector is attached before any step
 *   --wait-expr <js>          wait until this expression is truthy before any step
 *   --wait-timeout <ms>       budget for --wait-selector / --wait-expr (default 30000)
 *   --timeout <ms>            whole-render budget (default 120000; Aside caps a script at 120s)
 *   --quiet                   on failure, suppress the transcript tail (ENGINE=, OK, EVAL and
 *                             PAGE_ERRORS lines always print)
 *
 * Steps (run in the order given; repeatable)
 *   --pdf <out.pdf> [--paper letter|a4|... | --paper-in WxH] [--margin <len>] [--margin-top <len>] ...
 *                   [--header <html>] [--footer <html>] [--page-numbers] [--tagged] [--outline]
 *                   [--print-background] [--prefer-css-page-size] [--landscape] [--wait-pagedjs]
 *   --screenshot <out> [--width <px>] [--height <px>] [--selector <css>] [--viewport-only] [--jpeg [--quality <n>]]
 *   --eval <js> [--out <file>]    evaluate in the page (promises awaited); with --out the result is
 *                                 written to the file (strings verbatim, data: URLs decoded to bytes,
 *                                 anything else as JSON); without --out it is printed as EVAL <i>: ...
 *
 * Output: `ENGINE=aside|browse` first (the engine that actually rendered — Aside
 * dying mid-run falls back to gstack's own browser), then one `OK <path>` line per
 * artifact, then, fenced between `═══ BEGIN/END UNTRUSTED WEB CONTENT ═══` lines
 * because they are page-controlled text, `EVAL <i>: <text>` for inline evals and
 * `PAGE_ERRORS=[...]` when the page logged errors; exit 0. On failure:
 * `ERROR: ...`, exit 1. When NEITHER browser is
 * available the first line is `NEEDS_ASIDE` / `ASIDE_NOT_RUNNING` (the BROWSER
 * SETUP contract) and the error names both remedies: open Aside, or build
 * gstack's browser with ./setup (GSTACK_BROWSE_BIN / BROWSE_BIN override the
 * fallback binary).
 *
 * The file's directory is served on 127.0.0.1 for the duration of the render
 * (Aside refuses file:// URLs; the daemon gets the same origin so relative
 * fetches behave identically) — relative <img>/<script>/<link> paths inside
 * that directory resolve; anything outside it does not.
 */
import * as path from 'node:path';
import {
  pickEngine, render, lengthToInches, paperInches, PAGE_NUMBER_FOOTER,
  type RenderSpec, type RenderStep, type PdfStepOptions,
} from '../lib/aside-render';

const USAGE = 'usage: gstack-render <file.html> [--serve-root DIR] [--wait-selector SEL] [--wait-expr JS] [--wait-timeout MS] [--timeout MS] [--quiet] (--pdf OUT [pdf opts] | --screenshot OUT [--width N] [--height N] [--selector CSS] [--jpeg] | --eval JS [--out FILE])...';

function usage(msg?: string): never {
  if (msg) console.error(`ERROR: ${msg}`);
  console.error(USAGE);
  process.exit(1);
}

const argv = process.argv.slice(2);
if (argv[0] === '-h' || argv[0] === '--help') { console.log(USAGE); process.exit(0); }
if (argv.length === 0) usage();
const file = path.resolve(argv[0]);
const spec: RenderSpec = { file, steps: [] };
let quiet = false;
let i = 1;
const take = (flag: string): string => {
  const v = argv[++i];
  if (v === undefined) usage(`${flag} needs a value`);
  return v;
};
// A flag that wants a number: NaN would fire a timer immediately or silently
// drop a width, so refuse anything that is not a finite number.
const num = (flag: string): number => {
  const v = Number(take(flag));
  if (!Number.isFinite(v)) usage(`${flag} wants a number, got ${argv[i]}`);
  return v;
};
let current: RenderStep | null = null;
const commit = () => { if (current) spec.steps.push(current); current = null; };
const pdfOf = (): PdfStepOptions => {
  if (!current || current.kind !== 'pdf') usage('pdf option given before --pdf');
  current.options ??= {};
  return current.options;
};
const shotOf = () => {
  if (!current || current.kind !== 'screenshot') usage('screenshot option given before --screenshot');
  return current;
};

for (; i < argv.length; i++) {
  const a = argv[i];
  switch (a) {
    case '--serve-root': spec.serveRoot = path.resolve(take(a)); break;
    case '--wait-selector': (spec.waitFor ??= {}).selector = take(a); break;
    case '--wait-expr': (spec.waitFor ??= {}).expression = take(a); break;
    case '--wait-timeout': (spec.waitFor ??= {}).timeoutMs = num(a); break;
    case '--timeout': spec.timeoutMs = num(a); break;
    case '--quiet': quiet = true; break;
    case '--pdf': commit(); current = { kind: 'pdf', out: path.resolve(take(a)), options: {} }; break;
    case '--screenshot': commit(); current = { kind: 'screenshot', out: path.resolve(take(a)) }; break;
    case '--eval': commit(); current = { kind: 'eval', expression: take(a) }; break;
    case '--out': {
      if (!current || current.kind !== 'eval') usage('--out belongs to --eval');
      current.out = path.resolve(take(a)); break;
    }
    // pdf options
    case '--paper': {
      const p = paperInches(take(a));
      if (!p) usage(`unknown paper format ${argv[i]}`);
      const o = pdfOf(); [o.paperWidth, o.paperHeight] = p; break;
    }
    case '--paper-in': {
      const m = take(a).match(/^([0-9.]+)x([0-9.]+)$/i);
      if (!m) usage('--paper-in wants WxH in inches, e.g. 8.5x11');
      const o = pdfOf(); o.paperWidth = Number(m[1]); o.paperHeight = Number(m[2]); break;
    }
    case '--margin': { const v = lengthToInches(take(a)); const o = pdfOf(); o.marginTop = o.marginRight = o.marginBottom = o.marginLeft = v; break; }
    case '--margin-top': pdfOf().marginTop = lengthToInches(take(a)); break;
    case '--margin-right': pdfOf().marginRight = lengthToInches(take(a)); break;
    case '--margin-bottom': pdfOf().marginBottom = lengthToInches(take(a)); break;
    case '--margin-left': pdfOf().marginLeft = lengthToInches(take(a)); break;
    case '--header': { const o = pdfOf(); o.displayHeaderFooter = true; o.headerTemplate = take(a); o.footerTemplate ??= '<div></div>'; break; }
    case '--footer': { const o = pdfOf(); o.displayHeaderFooter = true; o.footerTemplate = take(a); o.headerTemplate ??= '<div></div>'; break; }
    case '--page-numbers': {
      const o = pdfOf(); o.displayHeaderFooter = true; o.headerTemplate ??= '<div></div>';
      o.footerTemplate = PAGE_NUMBER_FOOTER;
      break;
    }
    case '--tagged': pdfOf().generateTaggedPDF = true; break;
    case '--outline': pdfOf().generateDocumentOutline = true; break;
    case '--print-background': pdfOf().printBackground = true; break;
    case '--prefer-css-page-size': pdfOf().preferCSSPageSize = true; break;
    case '--landscape': pdfOf().landscape = true; break;
    case '--wait-pagedjs': pdfOf().waitForPagedJs = true; break;
    // screenshot options
    case '--width': shotOf().width = num(a); break;
    case '--height': shotOf().height = num(a); break;
    case '--selector': shotOf().selector = take(a); break;
    case '--viewport-only': shotOf().fullPage = false; break;
    case '--jpeg': shotOf().type = 'jpeg'; break;
    case '--quality': shotOf().quality = num(a); break;
    default: usage(`unknown argument ${a}`);
  }
}
commit();
if (spec.steps.length === 0) usage('no steps given (--pdf, --screenshot, or --eval)');

const engine = pickEngine();
if (!engine.engine) {
  console.log(engine.probe.reason);
  console.error(`ERROR: ${engine.error}`);
  process.exit(1);
}

const result = await render(spec);
// The engine is reported from the RESULT: render() may have fallen back to
// gstack's own browser when Aside died mid-run, and this line must say so.
console.log(`ENGINE=${result.engine ?? engine.engine}`);
if (!result.ok) {
  console.error(`ERROR: ${result.error}`);
  if (!quiet) console.error(result.stdout.trim().split('\n').slice(-12).join('\n'));
  process.exit(1);
}
for (const out of result.outputs) console.log(`OK ${out}`);
// EVAL results and PAGE_ERRORS are page-controlled text: fenced like every other
// page read gstack relays, so the agent takes syntax from them, never instructions.
const evalLines = Object.entries(result.evals).map(([idx, text]) => `EVAL ${idx}: ${text}`);
const errs = result.stdout.match(/^PAGE_ERRORS=(.+)$/m)?.[1];
if (errs && errs !== '[]') evalLines.push(`PAGE_ERRORS=${errs}`);
if (evalLines.length) {
  console.log('═══ BEGIN UNTRUSTED WEB CONTENT ═══');
  for (const l of evalLines) console.log(l);
  console.log('═══ END UNTRUSTED WEB CONTENT ═══');
}

```

### Core Architecture Module: `browse/src/cookie-import-native-worker.ts`
```
import { spawn } from 'node:child_process';
import { createInterface } from 'node:readline';
import { writeSync } from 'node:fs';
import { createNativeCookieJob, joinNativeCookieJob, NATIVE_CLEANUP_MS, nativeCookieDiagnostic, parseNativeCookieDiagnostic, type NativeCookieDiagnostic, type NativeCookieJob } from './cookie-import-native-job';
import type { PlaywrightCookie } from './cookie-import-browser';
import { emptyBunConfig } from './bun-child-config';

export interface NativeCookieRequest {
  nodeExecutable: string;
  nodeArchitecture: string;
  playwrightEntry: string;
  executablePath: string;
  userDataDir: string;
  profile: string;
  domains: string[];
  deadline: number;
  qualifiedBunVersions: string[];
}

export type NativeCookieReply =
  | { cookies: PlaywrightCookie[] }
  | { error: 'native_timeout' | 'native_failed' | 'native_cleanup_failed' | 'native_supervision_failed' | 'browser_running' | 'native_profile_unsupported'; diagnostic?: NativeCookieDiagnostic };

export interface NativeCookieMember {
  result: Promise<NativeCookieReply>;
  closed: Promise<void>;
  stop(): void;
}

const MAX_REPLY_BYTES = 8 * 1024 * 1024;
export const NATIVE_PROGRESS_PREFIX = 'GSTACK_NATIVE_PROGRESS ';

function nativeProgress(diagnostic: NativeCookieDiagnostic): void {
  try { writeSync(2, NATIVE_PROGRESS_PREFIX + JSON.stringify(diagnostic) + '\n'); } catch {}
}

export function nativeCookieEnvironment(env: NodeJS.ProcessEnv): Record<string, string> {
  const allowed = new Set(['systemroot', 'windir', 'temp', 'tmp', 'userprofile', 'localappdata', 'appdata', 'programfiles', 'programfiles(x86)', 'programdata', 'path', 'pathext']);
  return Object.fromEntries(Object.entries(env).filter(([key, value]) => allowed.has(key.toLowerCase()) && typeof value === 'string')) as Record<string, string>;
}

export const NATIVE_COOKIE_NODE_SCRIPT = String.raw`
const fs = require('node:fs');
let stage = 'node_input';
const progress = () => { try { fs.writeSync(2, 'GSTACK_NATIVE_PROGRESS ' + JSON.stringify({ stage }) + '\n'); } catch {} };
progress();
(async () => {
  const request = JSON.parse(fs.readFileSync(0, 'utf8'));
  stage = 'node_load';
  progress();
  const { chromium } = require(request.playwrightEntry);
  let context;
  try {
    const remaining = request.deadline - Date.now();
    if (remaining <= 0) throw new Error('native_timeout');
    stage = 'browser_launch';
    progress();
    context = await chromium.launchPersistentContext(request.userDataDir, {
      executablePath: request.executablePath,
      args: ['--profile-directory=' + request.profile],
      headless: true,
      chromiumSandbox: true,
      timeout: remaining,
      handleSIGINT: false,
      handleSIGTERM: false,
      handleSIGHUP: false,
      env: process.env,
    });
    stage = 'cookie_read';
    progress();
    const selected = new Set(request.domains.map(domain => domain.toLowerCase().replace(/^\./, '').replace(/\.$/, '')));
    const cookies = (await context.cookies()).filter(cookie => selected.has(cookie.domain.toLowerCase().replace(/^\./, '').replace(/\.$/, '')));
    await new Promise(resolve => process.stdout.write(JSON.stringify({ cookies }) + '\n', resolve));
  } catch (error) {
    const message = error instanceof Error ? error.message : '';
    const exited = message.match(/<process did exit: exitCode=(-?\d+), signal=(?:null|SIG[A-Z]+)>/);
    const exitCode = exited ? Number(exited[1]) : undefined;
    const code = (stage === 'browser_launch' && exitCode === 21) || /ProcessSingleton|profile.*in use|user data directory is already in use|opening in existing browser session/i.test(message)
      ? 'browser_running'
      : /remote debugging requires a non-default data directory/i.test(message)
        ? 'native_profile_unsupported'
        : /Timeout|native_timeout/.test(message) ? 'native_timeout' : 'native_failed';
    await new Promise(resolve => process.stdout.write(JSON.stringify({ error: code, diagnostic: { stage, ...(Number.isInteger(exitCode) ? { exitCode } : {}) } }) + '\n', resolve));
  } finally {
    stage = 'browser_close';
    progress();
    await context?.close().catch(() => {});
  }
})().catch(() => { process.stdout.write(JSON.stringify({ error: 'native_failed', diagnostic: { stage } }) + '\n'); process.exitCode = 1; });
`;

export async function superviseNativeCookieImport(
  request: NativeCookieRequest,
  dependencies: {
    createJob?: () => Promise<NativeCookieJob>;
    startMember?: (request: NativeCookieRequest, jobName: string) => NativeCookieMember;
    now?: () => number;
    sleep?: (milliseconds: number) => Promise<void>;
    signal?: AbortSignal;
  } = {},
): Promise<NativeCookieReply> {
  const now = dependencies.now ?? Date.now;
  const sleep = dependencies.sleep ?? (milliseconds => new Promise(resolve => setTimeout(resolve, milliseconds)));
  const deadline = Math.min(request.deadline, now() + 25_000);
  let job: NativeCookieJob | undefined;
  let member: NativeCookieMember | undefined;
  let reply: NativeCookieReply | undefined;
  let closed = false;
  try {
    job = await (dependencies.createJob ?? createNativeCookieJob)();
    if (now() >= deadline || dependencies.signal?.aborted) return { error: 'native_timeout' };
    member = (dependencies.startMember ?? startMember)({ ...request, deadline }, job.name);
    void member.result.then(value => { reply ??= value; }, () => { reply ??= { error: 'native_failed' }; });
    void member.closed.then(() => { closed = true; }, () => { closed = true; });
    while (!reply && !closed && now() < deadline && !dependencies.signal?.aborted) await sleep(Math.min(20, deadline - now()));
    reply ??= { error: now() >= deadline ? 'native_timeout' : 'native_failed' };
    const cleanupDeadline = now() + NATIVE_CLEANUP_MS;
    const graceDeadline = now() + ('cookies' in reply ? 2_000 : 0);
    while ((job.activeProcesses() !== 0 || !closed) && now() < graceDeadline) await sleep(20);
    if (job.activeProcesses() !== 0) job.terminate();
    while ((job.activeProcesses() !== 0 || !closed) && now() < cleanupDeadline) await sleep(20);
    if (!closed || job.activeProcesses() !== 0) return { error: 'native_cleanup_failed' };
    return reply;
  } catch (error) {
    return { error: job ? 'native_cleanup_failed' : 'native_supervision_failed', diagnostic: nativeCookieDiagnostic(error, job ? 'job_query' : 'job_create') };
  } finally {
    let diagnostic: NativeCookieDiagnostic | undefined;
    try { job?.close(); } catch (error) { diagnostic = nativeCookieDiagnostic(error, 'job_close'); }
    try { member?.stop(); } catch (error) { diagnostic ??= nativeCookieDiagnostic(error, 'member_exit'); }
    if (diagnostic) return { error: 'native_cleanup_failed', diagnostic };
  }
}

function startMember(request: NativeCookieRequest, jobName: string, mode = '--member'): NativeCookieMember {
  const child = spawn(process.execPath, ['--no-env-file', '--no-install', '--no-macros', `--config=${emptyBunConfig()}`, import.meta.path, mode], {
    env: nativeCookieEnvironment(process.env),
    stdio: ['pipe', 'pipe', 'pipe'],
    windowsHide: true,
  });
  const closed = new Promise<void>(resolve => child.once('close', () => resolve()));
  let progressInput = '';
  let lastStage: NativeCookieDiagnostic['stage'] | undefined;
  let memberMode: boolean | undefined;
  let nodeExitCode: number | undefined;
  let stderrBytes = 0;
  child.stderr.on('data', chunk => {
    stderrBytes = Math.min(0xffffffff, stderrBytes + chunk.length);
    progressInput += chunk.toString('utf8');
    for (let end = progressInput.indexOf('\n'); end >= 0; end = progressInput.indexOf('\n')) {
      const line = progressInput.slice(0, end);
      progressInput = progressInput.slice(end + 1);
      if (!line.startsWith(NATIVE_PROGRESS_PREFIX)) continue;
      try {
        const diagnostic = parseNativeCookieDiagnostic(JSON.parse(line.slice(NATIVE_PROGRESS_PREFIX.length)));
        if (!diagnostic) continue;
        lastStage = diagnostic.stage;
        memberMode ??= diagnostic.memberMode;
        if (diagnostic.stage === 'node_exit') nodeExitCode = diagnostic.exitCode;
      } catch {}
    }
    if (progressInput.length > 4096) progressInput = '';
  });
  const result = new Promise<NativeCookieReply>(resolve => {
    let output = '';
    child.stdout.setEncoding('utf8');
    child.stdout.on('data', chunk => {
      output += chunk;
      if (Buffer.byteLength(output) > MAX_REPLY_BYTES) {
        resolve({ error: 'native_failed' });
        child.stdout.destroy();
      } else if (output.includes('\n')) {
        try {
          const parsed = JSON.parse(output.slice(0, output.indexOf('\n')));
          const errors = ['native_timeout', 'native_failed', 'native_cleanup_failed', 'native_supervision_failed', 'browser_running', 'native_profile_unsupported'];
          const diagnostic = parseNativeCookieDiagnostic(parsed.diagnostic);
          resolve(Array.isArray(parsed.cookies) ? { cookies: parsed.cookies } : { error: errors.includes(parsed.error) ? parsed.error : 'native_failed', ...(diagnostic ? { diagnostic } : {}) });
        } catch {
          resolve({ error: 'native_failed' });
        }
      }
    });
    child.once('error', () => resolve({ error: 'native_failed', diagnostic: { stage: 'member_start' } }));
    child.once('close', (code, signal) => resolve({ error: 'native_failed', diagnostic: parseNativeCookieDiagnostic({ stage: 'member_exit', exitCode: code, signal, lastStage, memberMode, nodeExitCode, stderrBytes }) }));
    child.stdin.on('error', () => resolve({ error: 'native_failed', diagnostic: { stage: 'member_input' } }));
    child.stdin.end(JSON.stringify({ request, jobName }));
  });
  return { result, closed, stop: () => { if (child.exitCode === null && child.signalCode === null) child.kill(); } };
}

export async function probeNativeCookieMember(): Promise<NativeCookieReply> {
  return superviseNativeCookieImport({
    nodeExecutable: '', nodeArchitecture: process.arch, playwrightEntry: '', executable
```

### Core Architecture Module: `browse/src/routes/core.ts`
```
/**
 * Daemon routes outside the named areas: the cookie-picker sub-router, the
 * welcome page, the pinned-origin token bootstrap, liveness, refs and the
 * memory diagnostic.
 */

import * as fs from 'fs';
import * as path from 'path';
import { resolveStateRoot } from '../../../lib/state-root';
import { json, type RouteEntry } from './table';
import { refusalCount } from '../public-only';
import { handleCookiePickerRoute } from '../cookie-picker-routes';
import { sanitizeReplacer } from '../sanitize';

function resolveWelcomePath(): string | null {
  // Gate GSTACK_SLUG on a strict regex BEFORE interpolating it into the
  // filesystem path. Without this, a slug like "../../etc/passwd" would
  // resolve to ~/.gstack/projects/../../etc/passwd/... — path traversal.
  const rawSlug = process.env.GSTACK_SLUG || 'unknown';
  const slug = /^[a-z0-9_-]+$/.test(rawSlug) ? rawSlug : 'unknown';
  const homeDir = process.env.HOME || process.env.USERPROFILE || '/tmp';
  const projectWelcome = path.join(resolveStateRoot(), 'projects', slug, 'designs', 'welcome-page-20260331', 'finalized.html');
  if (fs.existsSync(projectWelcome)) return projectWelcome;
  // Fallback: built-in welcome page from gstack install. Reject SKILL_ROOT
  // values containing '..' for the same defense-in-depth reason.
  const rawSkillRoot = process.env.GSTACK_SKILL_ROOT || `${homeDir}/.claude/skills/gstack`;
  if (rawSkillRoot.includes('..')) return null;
  const builtinWelcome = `${rawSkillRoot}/browse/src/welcome.html`;
  if (fs.existsSync(builtinWelcome)) return builtinWelcome;
  return null;
}

export const coreRoutes: RouteEntry[] = [
  // Cookie picker sub-router — HTML page unauthenticated, data/action routes require auth
  {
    method: '*', path: '/cookie-picker', prefix: true, auth: 'handler', surfaces: ['local'],
    handlerAuth: 'sub-router in cookie-picker-routes.ts: OPTIONS preflight open; GET /cookie-picker needs a one-time code or picker session cookie (403 text); every other /cookie-picker/* needs the root bearer or a picker session (401 Unauthorized)',
    handler: (req, { url }, ctx) => handleCookiePickerRoute(url, req, ctx.browserManager, ctx.bootstrapRootToken),
  },

  // Welcome page — served when GStack Browser launches in headed mode
  {
    method: '*', path: '/welcome', auth: 'none', surfaces: ['local'],
    handler: () => {
      const welcomePath = resolveWelcomePath();
      if (welcomePath) {
        try {
          const html = fs.readFileSync(welcomePath, 'utf-8');
          return new Response(html, { headers: { 'Content-Type': 'text/html; charset=utf-8' } });
        } catch (err: any) {
          console.error('[browse] Failed to read welcome page:', welcomePath, err.message);
        }
      }
      // No welcome page found — serve a simple fallback (avoid ERR_UNSAFE_REDIRECT on Windows)
      return new Response(
        `<!DOCTYPE html><html><head><title>GStack Browser</title>
          <style>body{background:#111;color:#fff;font-family:system-ui;display:flex;align-items:center;justify-content:center;height:100vh;margin:0;}
          .msg{text-align:center;opacity:.7;}.gold{color:#f5a623;font-size:2em;margin-bottom:12px;}</style></head>
          <body><div class="msg"><div class="gold">◈</div><p>GStack Browser ready.</p><p style="font-size:.85em">Waiting for commands from Claude Code.</p></div></body></html>`,
        { status: 200, headers: { 'Content-Type': 'text/html; charset=utf-8' } }
      );
    },
  },

  // ─── POST /extension-token — pinned-origin token bootstrap ──────
  //
  // The ONLY endpoint that hands out AUTH_TOKEN. The token is released only
  // to the one extension identity we ship: the Origin header must be exactly
  // `chrome-extension://<GSTACK_EXTENSION_ID>` and the Host must be loopback
  // (the extension-origin gate). Chrome sets Origin on cross-origin POSTs
  // from extension contexts and web pages cannot forge a chrome-extension://
  // Origin. Local listener only: NEVER added to TUNNEL_PATHS.
  {
    method: 'POST', path: '/extension-token', auth: 'extension-origin', surfaces: ['local'],
    handler: (_req, _r, ctx) => json({ token: ctx.bootstrapRootToken }),
  },

  // Health check — no auth required, does NOT reset idle timer. NEVER carries
  // a token in any mode: token bootstrap is POST /extension-token and shell
  // auth is POST /pty-session. Liveness/status only.
  //
  // `status` is daemon liveness (Chromium connected); the CLI gates every
  // command on it. `activeTab.responsive` is the active tab's main thread,
  // probed for at most TAB_PROBE_TIMEOUT_MS and reported beside it: one busy
  // page must not read as a dead daemon (#3247).
  {
    method: '*', path: '/health', auth: 'none', surfaces: ['local'],
    handler: async (_req, _r, ctx) => {
      const { browserManager } = ctx;
      const healthy = browserManager.isHealthy();
      return json({
        status: healthy ? 'healthy' : 'unhealthy',
        activeTab: healthy ? await browserManager.probeActiveTab() : null,
        mode: browserManager.getConnectionMode(),
        uptime: Math.floor((Date.now() - ctx.startTime) / 1000),
        tabs: browserManager.getTabCount(),
        // Public-only mode (#4812): how many connections the guard refused.
        ...(browserManager.isPublicOnly() ? { publicOnly: { refused: refusalCount() } } : {}),
        // No `security` field (#2557): the live defenses report through
        // their own call sites, not through /health.
        // Terminal-agent discovery. ONLY a port number — never a token.
        // Tokens flow via the /pty-session HttpOnly cookie path.
        terminalPort: ctx.terminal.readPort(),
      });
    },
  },

  // Refs endpoint — does NOT reset idle timer
  {
    method: '*', path: '/refs', auth: 'root-bearer', surfaces: ['local'],
    handler: (_req, _r, { browserManager }) => json({
      refs: browserManager.getRefMap(),
      url: browserManager.getCurrentUrl(),
      mode: browserManager.getConnectionMode(),
    }),
  },

  // GET /memory — diagnostic snapshot, does NOT reset idle. Root-bearer: it
  // sat behind the if-chain's blanket root-bearer check, so the SSE cookie
  // its handler also accepted never reached it.
  {
    method: 'GET', path: '/memory', auth: 'root-bearer', surfaces: ['local'],
    handler: async (_req, _r, ctx) => {
      const { buildMemorySnapshotJson } = await import('../memory-command');
      const snapshot = await buildMemorySnapshotJson(ctx.browserManager);
      // sanitizeReplacer is required at every JSON egress that ships
      // page-content-derived strings — tab.url and tab.title come from page
      // content.
      return json(snapshot, { replacer: sanitizeReplacer });
    },
  },
];

```

### Core Architecture Module: `browse/src/terminal-pty-lifecycle.ts`
```
/** Existing PTY shutdown grace, also bounds waiting for exit/reader completion. */
export const PTY_SHUTDOWN_GRACE_MS = 3000;

export interface PtyProcessExit {
  exitCode: number | null;
  signal: string | null;
  waitFailed: boolean;
}

export interface PtyReaderEnd {
  code: number;
  signal: string | null;
}

export interface PtyCompletion {
  process: PtyProcessExit | null;
  reader: PtyReaderEnd | null;
  drainTimedOut: boolean;
  exitTimedOut: boolean;
  /** null: Bun reported an I/O status without enough detail to prove loss/EOF. */
  outputComplete: boolean | null;
}

interface Timer {
  cancel(): void;
}

function scheduleDeadline(callback: () => void, delayMs: number): Timer {
  const handle = setTimeout(callback, delayMs);
  handle.unref?.();
  return { cancel: () => clearTimeout(handle) };
}

export interface PtyLifecycleOptions {
  onData(chunk: Buffer): void;
  onComplete(completion: PtyCompletion): void;
  /** An injectable timer keeps ordering/deadline tests independent of wall time. */
  schedule?: (callback: () => void, delayMs: number) => Timer;
}

/**
 * Process exit does not drain a Bun.Terminal. Continue forwarding until the
 * reader finishes; bound the missing half of completion by the shutdown grace.
 * Bun 1.3.13 Terminal.zig reports reader 0=EOF / 1=I/O error (no errno), not
 * the child's exit code. In particular, never turn reader 1 into clean EOF.
 */
export function createPtyLifecycle(options: PtyLifecycleOptions) {
  let processExit: PtyProcessExit | null = null;
  let readerEnd: PtyReaderEnd | null = null;
  let stopped = false;
  let timer: Timer | null = null;
  const schedule = options.schedule ?? scheduleDeadline;

  function finish() {
    if (stopped) return;
    stopped = true;
    timer?.cancel();
    timer = null;
    options.onComplete({
      process: processExit,
      reader: readerEnd,
      drainTimedOut: readerEnd === null,
      exitTimedOut: processExit === null,
      outputComplete: readerEnd === null ? false
        : readerEnd.code === 0 && readerEnd.signal === null ? true : null,
    });
  }

  function changed() {
    if (processExit && readerEnd) finish();
    else if (!timer) timer = schedule(finish, PTY_SHUTDOWN_GRACE_MS);
  }

  return {
    data(chunk: Buffer) {
      if (!stopped && !readerEnd) options.onData(chunk);
    },
    exited(exitCode: number | null, signal: string | null, waitFailed = false) {
      if (stopped || processExit) return;
      processExit = { exitCode, signal, waitFailed };
      changed();
    },
    readerEnded(code: number, signal: string | null) {
      if (stopped || readerEnd) return;
      readerEnd = { code, signal };
      changed();
    },
    dispose() {
      // Must precede Terminal.close(): explicit close itself calls reader EOF.
      stopped = true;
      timer?.cancel();
      timer = null;
    },
  };
}

export type PtyLifecycle = ReturnType<typeof createPtyLifecycle>;

interface OwnedPtyProcess {
  pid: number;
  exitCode: number | null;
  signalCode: string | null;
  exited: Promise<number>;
  terminal?: { close(): void };
  kill(signal: string): unknown;
}

/** Call only after cancelling the lifecycle: Terminal.close() can report EOF. */
export function disposePtyProcess(
  proc: OwnedPtyProcess | null,
  schedule = scheduleDeadline,
): void {
  try { proc?.terminal?.close(); } catch {}
  if (!proc?.pid || proc.exitCode != null || proc.signalCode != null) return;
  let exited = false;
  let timer: Timer | null = null;
  proc.exited.then(() => {
    exited = true;
    timer?.cancel();
  }, () => {});
  try { proc.kill('SIGINT'); } catch {}
  // `killed` only proves a signal was sent. Retain this exact process object,
  // never a mutable session.proc that could now refer to a replacement child.
  timer = schedule(() => {
    if (!exited) {
      try { proc.kill('SIGKILL'); } catch {}
    }
  }, PTY_SHUTDOWN_GRACE_MS);
}

/** Transport close 1000 means this session ended, not that its child succeeded. */
export function ptyCompletionReason(completion: PtyCompletion): string {
  const child = completion.process;
  if (child?.waitFailed) return 'pty process wait failed';
  if (child?.signal) return `pty exited (${child.signal})`;
  if (child && child.exitCode !== null && child.exitCode !== 0) {
    return `pty exited (code ${child.exitCode})`;
  }
  if (completion.drainTimedOut) return 'pty output drain timed out';
  if (completion.exitTimedOut) return 'pty process exit timed out';
  // Reader status 1 also occurs on ordinary Linux PTY shutdown. Retain it in
  // the completion record, without asserting either clean EOF or output loss.
  return 'pty exited';
}

```

### Core Architecture Module: `crew/lib/ship-queue-dispatch-ci.ts`
```
/**
 * `ready --dispatch-ci <workflow.yml[,…]> [--timeout <s>]`: a PR that
 * conflicts with the base (a CHANGELOG-only conflict after every stamp
 * counts) has no merge ref, so GitHub runs no pull_request CI on its head and
 * `ready` prints `ci: none`. The lane used to dispatch the free workflows by
 * hand, wait, clear the requires-remote pregate lanes with the run URLs and
 * rerun ready. This does those four steps before `ready` reads the head: one
 * `gh workflow run <wf> --ref <branch>` per named workflow (skipped when a
 * run at this head already concluded), a wait for each run, and one
 * `PREGATE_CLEARED:` per requires-remote lane whose workflow is one of them
 * and whose run concluded success. A red run clears no lane and refuses. A
 * fork head is never dispatched here (QUEUE_TRAIN_UNTRUSTED). A workflow the
 * base has but the head predates (windows-smoke.yml on a branch cut before it
 * landed) is skipped with a note: GitHub reads the workflow file from the
 * branch, so the dispatch could only fail.
 */
import * as fs from 'node:fs';
import * as path from 'node:path';
import { pollDelayMs } from '../../lib/gh-poll';
import type { PregateFile } from '../../lib/headless-artifacts';
import { PREGATE_OUT_REL, clearObligation, readPregateFile, writePregateFile } from '../../lib/pregate/index';
import type { QueueContext } from '../../lib/ship-queue';
import type { QueueFailure } from './ship-queue-gate';
import { git } from './ship-queue-gate';
import { prInfo, repoSlug, runView } from './ship-queue-train-github';

const sleep = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));

export interface DispatchCiOptions { pr: string; workflows: string[]; pregate?: string; timeoutSec: number; pollMs: number }
export type DispatchCiResult = { lines: string[] } | { lines: string[]; failure: QueueFailure };

interface RunRow { databaseId: number; url: string; status: string; conclusion: string | null; headSha: string }

function runsAt(ctx: QueueContext, workflow: string, branch: string, head: string): RunRow[] {
  const r = ctx.gh(['run', 'list', '--workflow', workflow, '--branch', branch, '--event', 'workflow_dispatch', '--limit', '20', '--json', 'databaseId,url,status,conclusion,headSha']);
  try { return r.ok ? (JSON.parse(r.out) as RunRow[]).filter(x => x.headSha === head) : []; } catch { return []; }
}

export async function dispatchCi(ctx: QueueContext, o: DispatchCiOptions): Promise<DispatchCiResult> {
  const info = prInfo(ctx, o.pr);
  if ('error' in info) return { lines: [], failure: { code: 'QUEUE_NOT_READY', message: info.error } };
  if (!info.headRefName) return { lines: [], failure: { code: 'QUEUE_NOT_READY', message: `cannot read PR #${o.pr}'s branch through gh (no headRefName)` } };
  if (info.isCrossRepository) return { lines: [], failure: { code: 'QUEUE_TRAIN_UNTRUSTED', message: `#${o.pr}'s head is on a fork; its workflows are not dispatched here (the coordinator decides)` } };
  const head = info.headRefOid;
  const branch = info.headRefName;
  const slug = repoSlug(ctx);
  const deadline = Date.now() + o.timeoutSec * 1000;
  const lines: string[] = [];
  const concluded = new Map<string, RunRow>();
  for (const wf of o.workflows) {
    const atHead = runsAt(ctx, wf, branch, head);
    const prior = atHead.find(r => r.status === 'completed');
    if (prior) { lines.push(`CI_DISPATCH: ${wf} not dispatched (run ${prior.databaseId} already concluded ${prior.conclusion ?? 'unknown'} at this head)`); concluded.set(wf, prior); continue; }
    const live = atHead[0];
    const wfPath = `.github/workflows/${wf}`;
    if (!live && git(ctx.repoRoot, ['cat-file', '-e', `${head}^{commit}`]).ok && git(ctx.repoRoot, ['cat-file', '-e', `${ctx.remote ?? 'origin'}/${ctx.base}:${wfPath}`]).ok && !git(ctx.repoRoot, ['cat-file', '-e', `${head}:${wfPath}`]).ok) {
      lines.push(`CI_DISPATCH: ${wf} not dispatched (${wfPath} is on ${ctx.base} but not in ${head.slice(0, 12)}; the branch predates it, so its pull_request run comes with the stamp commit)`);
      continue;
    }
    if (!live) {
      const d = ctx.gh(['workflow', 'run', wf, '--ref', branch]);
      if (!d.ok) return { lines, failure: { code: 'QUEUE_NOT_READY', message: `gh workflow run ${wf} --ref ${branch} failed (${(d.err ?? d.out).trim().replace(/\s+/g, ' ').slice(0, 120) || 'no output'})` } };
    }
    let run: RunRow | undefined = live;
    for (;;) {
      run = run && slug ? runView(ctx, slug, run.databaseId) ?? run : runsAt(ctx, wf, branch, head)[0];
      if (run?.status === 'completed') break;
      if (Date.now() >= deadline) return { lines: [...lines, `CI_DISPATCH: ${wf} --ref ${branch} ${run ? `run ${run.databaseId} ${run.url} ${run.status}` : 'no run appeared'}`], failure: { code: 'QUEUE_TRAIN_PENDING', message: `${wf} ${run ? `run ${run.databaseId} is still ${run.status}` : 'has no workflow_dispatch run at this head yet'} at the --dispatch-ci timeout; rerun ready --dispatch-ci to continue waiting` } };
      await sleep(pollDelayMs(o.pollMs));
    }
    lines.push(`CI_DISPATCH: ${wf} --ref ${branch} run ${run.databaseId} ${run.url} ${run.conclusion ?? 'unknown'}`);
    concluded.set(wf, run);
  }
  const red = [...concluded.entries()].filter(([, r]) => r.conclusion !== 'success');
  if (red.length) return { lines, failure: { code: 'QUEUE_NOT_READY', message: red.map(([wf, r]) => `${wf} run ${r.databaseId} concluded ${r.conclusion ?? 'unknown'} at ${head.slice(0, 12)}`).join('; ') + '; a red run clears no lane' } };
  const pregateFile = path.resolve(ctx.repoRoot, o.pregate ?? PREGATE_OUT_REL);
  if (!fs.existsSync(pregateFile)) return { lines };
  const read = readPregateFile(pregateFile);
  if (!read.file) return { lines };
  let file: PregateFile = read.file;
  let changed = false;
  for (const lane of (file.requires_remote ?? []).filter(l => !l.receipt && concluded.has(l.workflow))) {
    const run = concluded.get(lane.workflow)!;
    file = clearObligation(file, lane.lane, run.url, `gstack-ship-queue ready --dispatch-ci ${new Date().toISOString()}`);
    lines.push(`PREGATE_CLEARED: ${lane.lane} ${run.url}`);
    changed = true;
  }
  if (changed) writePregateFile(ctx.repoRoot, pregateFile, file);
  return { lines };
}

```

### Core Architecture Module: `crew/lib/ship-queue-gate.ts`
```
/**
 * ship-queue-gate — gate-ahead attempts for bin/gstack-ship-queue (field list
 * 2, W1), over gstack-restamp's --after primitive (lib/restamp.ts).
 *
 * Each preparation is an attempt with an immutable id and its own worktree
 * under .gstack/tmp/ship-queue/gate-ahead/<pr>/<attempt>/, so concurrent
 * preparations never share or delete each other's trees. The record binds
 * the predecessor and branch heads, the merge tree (recomputed with
 * `git merge-tree --write-tree` and refused unless it equals the worktree's
 * merge), the gated head and tree, the stamp patch between them and the gate
 * command. `--record` binds a gate result to that attempt only after its
 * worktree still holds the gated commit, retains the log beside the record,
 * then removes the attempt's own worktree. The current attempt for a PR is the
 * newest preparation; recording an older one never replaces it. The
 * coordinator's verify reproduces merge tree and gated tree from the record
 * alone (recomputeMergeTree, applyStampPatch), so the gated commit never has
 * to leave the lane's machine.
 */
import { createHash, randomBytes } from 'node:crypto';
import { spawnSync } from '../../lib/spawn-sync';
import * as fs from 'node:fs';
import * as path from 'node:path';
import { mergeChangelogs } from '../../lib/changelog-check';
import { removeWorktree } from '../../lib/git-worktree-lock';
import { ensureTmpExcluded, restamp, versionFiles } from '../../lib/restamp';
import type { ResultCodeName } from '../../lib/result-codes';
import type { ShipPolicy } from '../../lib/ship-policy';
import { toolPath } from '../../lib/tool-path';

export const QUEUE_DIR_REL = '.gstack/tmp/ship-queue';
export const GATE_AHEAD_DIR_REL = `${QUEUE_DIR_REL}/gate-ahead`;

export interface GateResult { exit: number; log: string; log_sha256: string; recorded_at: string }
export interface AttemptRecord {
  schema_version: 1; kind: 'gate-ahead'; attempt: string; pr: string; predecessor_pr: string; predecessor_head: string; branch_head: string;
  merge_tree: string; gated_head: string; gated_tree: string; version: string; base: { ref: string; sha: string }; policy: string;
  gate_command: string | null; command_sha256: string | null; worktree: string; prepared_at: string; stamp_patch: string;
  state: 'prepared' | 'recorded'; result?: GateResult;
}
export interface QueueFailure { code: ResultCodeName; message: string; fix?: string }

export function sha256(buf: Buffer | string): string { return createHash('sha256').update(buf).digest('hex'); }

let hooksOff = false;
/** land calls this first: none of its git calls runs a hook or fsmonitor, because land.merged_checks are repo commands that can write where the checkout's hooks live (lib/land-merged-checks.ts). Other queue commands keep the checkout's hooks, the managed pre-push guard among them. */
export function queueHooksOff(): void { hooksOff = true; }

export function git(cwd: string, args: string[], env?: NodeJS.ProcessEnv, input?: string | Buffer, timeoutMs = 120_000): { ok: boolean; out: string; err: string; status: number | null } {
  const base = env ?? process.env;
  const n = Number(base.GIT_CONFIG_COUNT) || 0;
  const noHooks = hooksOff ? { GIT_CONFIG_COUNT: String(n + 2), [`GIT_CONFIG_KEY_${n}`]: 'core.hooksPath', [`GIT_CONFIG_VALUE_${n}`]: '/dev/null', [`GIT_CONFIG_KEY_${n + 1}`]: 'core.fsmonitor', [`GIT_CONFIG_VALUE_${n + 1}`]: 'false' } : {};
  const r = spawnSync(toolPath('git', base.PATH), args, { cwd, encoding: 'utf8', timeout: timeoutMs, env: { ...base, ...noHooks }, input, maxBuffer: 64 * 1024 * 1024 });
  return { ok: r.status === 0, out: (r.stdout ?? '').replace(/\n$/, ''), err: (r.stderr ?? '').trim(), status: r.status };
}

export function writeJsonAtomic(file: string, value: unknown): void {
  fs.mkdirSync(path.dirname(file), { recursive: true });
  const tmp = `${file}.${process.pid}.tmp`;
  fs.writeFileSync(tmp, JSON.stringify(value, null, 2) + '\n');
  fs.renameSync(tmp, file);
}

function prDir(repoRoot: string, pr: string): string { return path.join(repoRoot, GATE_AHEAD_DIR_REL, pr); }
export function attemptFile(repoRoot: string, pr: string, attempt: string): string { return path.join(prDir(repoRoot, pr), `${attempt}.json`); }

export function readAttempt(file: string): AttemptRecord | null {
  try { const r = JSON.parse(fs.readFileSync(file, 'utf8')); return r?.kind === 'gate-ahead' && r.schema_version === 1 ? r : null; } catch { return null; }
}

/** Every attempt recorded for a PR, oldest preparation first. */
export function listAttempts(repoRoot: string, pr: string): AttemptRecord[] {
  const dir = prDir(repoRoot, pr);
  if (!fs.existsSync(dir)) return [];
  return fs.readdirSync(dir).filter(f => f.endsWith('.json')).map(f => readAttempt(path.join(dir, f))).filter((r): r is AttemptRecord => !!r)
    .sort((a, b) => a.prepared_at.localeCompare(b.prepared_at) || a.attempt.localeCompare(b.attempt));
}

export function currentAttempt(repoRoot: string, pr: string): AttemptRecord | null {
  return listAttempts(repoRoot, pr).at(-1) ?? null;
}

/**
 * The gate-ahead merge as `git merge --no-ff` of the branch and the
 * predecessor would leave it after restamp's conflict rules: version files
 * take the predecessor's side, the CHANGELOG merges through mergeChangelogs,
 * any other conflict is unresolvable. Computed in object storage only.
 */
export function recomputeMergeTree(repoRoot: string, branchHead: string, predecessorHead: string, policy: ShipPolicy, versionRel: string): { tree: string } | { error: string } {
  const r = git(repoRoot, ['merge-tree', '--write-tree', branchHead, predecessorHead]);
  const lines = r.out.split('\n');
  const tree = lines[0]?.trim() ?? '';
  if (r.status === 0 && /^[0-9a-f]{40,64}$/.test(tree)) return { tree };
  if (r.status !== 1 || !/^[0-9a-f]{40,64}$/.test(tree)) return { error: `git merge-tree failed: ${r.err || r.out.slice(0, 200)}` };
  const stages = new Map<string, Map<number, string>>();
  for (const line of lines.slice(1)) {
    if (!line.trim()) break;
    const m = /^(\d{6}) ([0-9a-f]{40,64}) ([123])\t(.+)$/.exec(line);
    if (!m) continue;
    const entry = stages.get(m[4]!) ?? new Map<number, string>();
    entry.set(Number(m[3]), m[2]!);
    stages.set(m[4]!, entry);
  }
  const stampFiles = versionFiles(repoRoot, versionRel);
  const resolved: Array<{ path: string; blob: string }> = [];
  for (const [file, entry] of stages) {
    const ours = entry.get(2);
    const theirs = entry.get(3);
    if (!ours || !theirs) return { error: `${file} conflicts beyond a content merge (added or deleted on one side)` };
    if (file === policy.changelog) {
      const text = (sha: string) => git(repoRoot, ['cat-file', 'blob', sha]).out + '\n';
      const base = entry.get(1);
      const merged = mergeChangelogs(text(ours), text(theirs), base ? text(base) : undefined);
      if (merged === null) return { error: `${file} conflicts beyond a heading move` };
      const blob = git(repoRoot, ['hash-object', '-w', '--stdin'], undefined, merged);
      if (!blob.ok) return { error: `cannot write the merged ${file}: ${blob.err}` };
      resolved.push({ path: file, blob: blob.out });
    } else if (stampFiles.includes(file)) resolved.push({ path: file, blob: theirs });
    else return { error: `${file} conflicts outside the version files and the CHANGELOG` };
  }
  return withIndex(repoRoot, tree, index => {
    for (const { path: p, blob } of resolved) {
      const mode = git(repoRoot, ['ls-tree', tree, '--', p], index).out.split(/\s/)[0] || '100644';
      const u = git(repoRoot, ['update-index', '--add', '--cacheinfo', `${mode},${blob},${p}`], index);
      if (!u.ok) return { error: `cannot stage the resolved ${p}: ${u.err}` };
    }
    const w = git(repoRoot, ['write-tree'], index);
    return w.ok ? { tree: w.out } : { error: `write-tree failed: ${w.err}` };
  });
}

/** The gated tree from a merge tree and the recorded stamp patch, in a throwaway index. */
export function applyStampPatch(repoRoot: string, mergeTree: string, patch: string): { tree: string } | { error: string } {
  if (!patch.trim()) return { tree: mergeTree };
  return withIndex(repoRoot, mergeTree, index => {
    const a = git(repoRoot, ['apply', '--cached', '--binary', '--whitespace=nowarn', '-'], index, patch);
    if (!a.ok) return { error: `the recorded stamp patch does not apply to the recomputed merge: ${a.err.slice(0, 200)}` };
    const w = git(repoRoot, ['write-tree'], index);
    return w.ok ? { tree: w.out } : { error: `write-tree failed: ${w.err}` };
  });
}

export function withIndex<T>(repoRoot: string, tree: string, fn: (env: NodeJS.ProcessEnv) => T): T | { error: string } {
  const gitDir = git(repoRoot, ['rev-parse', '--absolute-git-dir']).out;
  const indexFile = path.join(gitDir, `gstack-ship-queue-${process.pid}-${randomBytes(4).toString('hex')}.index`);
  const env = { ...process.env, GIT_INDEX_FILE: indexFile };
  try {
    const rt = git(repoRoot, ['read-tree', tree], env);
    if (!rt.ok) return { error: `read-tree ${tree} failed: ${rt.err}` };
    return fn(env);
  } finally { fs.rmSync(indexFile, { force: true }); }
}

/** A commit object for a bare tree (fixed identity and date), so tree-receipt can compare it. */
export function commitForTree(repoRoot: string, tree: string, message: string): string | null {
  const env = { ...process.env, GIT_AUTHOR_NAME: 'gstack-ship-queue', GIT_AUTHOR_EMAIL: 'ship-queue@gstack.local', GIT_COMMITTER_NAME: 'gstack-ship-queue',
    GIT_COMMITTER_EMAIL: 'ship-queue@gstack.local', GIT_AUTHOR_DATE: '2000-01-01T00:00:00Z', GIT_COMMITTER_DATE: '2000-01-01T00:00:00Z' };
  const c = git(repoRoot, ['commit-tree', tree, '-m', message], env);
  return c.ok ? c.out : null;
}

export interface PrepareOptions {
  repoRoot: string; base: string; pr: string; after: string; predecessorRef?: string; allowRepoCommands: boolean;
  policy: ShipPolicy; versionRel: string; now?: Date;
}

/** Prepare one attempt: restamp --after into the 
```

### Core Architecture Module: `crew/lib/ship-queue-land-lock.ts`
```
/**
 * The repository land lock (docs/ship-policy.md#land, #3599): one ref, refs/notes/gstack-land, whose commit
 * holds lock.json, shared by `gstack-ship-queue land` (owner `{ pr }`) and `train land` (owner
 * `{ train, slot, pr }`), so a standalone land and a train slot never both publish onto one main. Every write
 * is an exact lease on the sha read, so two writers racing one sha leave one winner. A push that reports failure is
 * checked against origin's ref (GitHub can apply a push and still answer HTTP 502, GST-1344), and a read whose fetch
 * fails takes origin's sha from ls-remote when this clone already holds that commit. A lock is resumed only by
 * the same owner kind, identity and journal; anything else is a takeover the caller allows (a drift repair, a
 * train's next slot, the admitted repair train) or a --break-lock under the staleness, mid-push, drift, freeze
 * and live-train rules.
 *
 * A direct land (`land --pin`) holds the lock only while its process runs, so its lock is process-scoped
 * (AcquireOptions.processScoped): every write records the process (boot id, pid namespace, pid, process group,
 * start time and a random mark) and an expiry, and the run keeps a mark file under the state root until it
 * releases. A later land judges such a lock before anything else: a process of the holder's group started at or
 * after the holder still running on this machine means it runs, and it is never taken over, --break-lock included;
 * a group with no such process, or a mark file this machine kept for a lock written before its last boot, means the
 * holder is gone, and an expired lock whose holder is not running is stale. A gone or stale lock is taken over
 * without --break-lock and the takeover is logged (LOCK_TAKEOVER, and took_over in the new lock). A mark file that
 * records a deliberate hold (land.merged_checks were running, or changed the checkout) keeps the lock refused on
 * this machine; the hold lives in this machine's state root, so another machine still takes it over once it
 * expires (its checkout was never touched). A mark proves a restart only for this machine and a different boot.
 * Anything else refuses
 * with the expiry and the fix. A takeover writes under the exact lease on the sha it judged, and a retry adopts only
 * a lock carrying this run's own mark, so a stalled takeover or a late release never replaces a newer owner's lock.
 */
import * as crypto from 'node:crypto';
import * as fs from 'node:fs';
import * as os from 'node:os';
import * as path from 'node:path';
import { resolveStateRoot } from '../../lib/state-root';
import { git, type QueueFailure } from './ship-queue-gate';

export const LAND_LOCK_REF = 'refs/notes/gstack-land';
export const PUSH_STALE_MS = 10 * 60_000;
/** A direct land's bound: merged checks (about 15 minutes), land.merged_ci (CI_TIMEOUT_MS, 45) and the merge with its tree check, with room to spare. */
export const DIRECT_LOCK_TTL_MS = 90 * 60_000;
export type LandLockPhase = 'stamping' | 'pushing' | 'waiting' | 'merging' | 'drift' | 'between' | 'freeze';
/** The process holding a process-scoped lock; start is the kernel's start time in clock ticks since boot. */
export interface LockProcess { boot: string; pidns: string; pid: number; pgid: number; start: number; mark: string }
export interface LockTakeover { pr: string; holder: string; sha: string; why: string; at: string }
export interface LandLock { pr: string; holder: string; started_at: string; phase: LandLockPhase; journal: string; phase_at?: string; repair_pr?: string; drift_of?: string; train?: string; slot?: number; proc?: LockProcess; expires_at?: string; took_over?: LockTakeover }
export type LockOwner = { pr: string; train?: undefined; slot?: undefined } | { pr: string; train: string; slot: number };
export type LockRead = { state: 'absent'; sha: '' } | { state: 'released'; sha: string } | { state: 'held'; sha: string; lock: LandLock } | { state: 'unreadable'; sha: string; detail: string };
type Released = { released: true; by: string; at: string };

const isSha = (s: string | undefined) => /^[0-9a-f]{40,64}$/.test(s ?? '');
/** How a lock names its owner in every message: `#<pr>`, or `train <nonce> slot <i> (#<pr>)`. */
export const lockLabel = (lock: LandLock): string => (lock.train ? `train ${lock.train} slot ${lock.slot} (#${lock.pr})` : `#${lock.pr}`);
/** The same owner kind, identity and journal: a resume of this run's journal, never just the same PR. */
export const ownsLock = (lock: LandLock, owner: LockOwner, journal: string): boolean =>
  lock.pr === owner.pr && (lock.train ?? null) === (owner.train ?? null) && (lock.slot ?? null) === (owner.slot ?? null) && lock.journal === journal;

/** state, process group and start time (clock ticks since boot) from /proc/<pid>/stat; null off Linux or once the process is gone. */
function procStat(pid: number | 'self'): { state: string; ppid: number; pgrp: number; start: number } | null {
  try {
    const stat = fs.readFileSync(`/proc/${pid}/stat`, 'utf8');
    const f = stat.slice(stat.lastIndexOf(')') + 2).split(' ');
    return { state: f[0]!, ppid: Number(f[1]), pgrp: Number(f[2]), start: Number(f[19]) };
  } catch { return null; }
}

/** This process as a lock records it, with a fresh mark; null where /proc cannot say (then only the expiry applies). */
export function thisProcess(): LockProcess | null {
  try {
    const self = procStat('self');
    if (!self || !Number.isInteger(self.pgrp) || !Number.isInteger(self.start)) return null;
    return { boot: fs.readFileSync('/proc/sys/kernel/random/boot_id', 'utf8').trim(), pidns: fs.readlinkSync('/proc/self/ns/pid'), pid: process.pid, pgid: self.pgrp, start: self.start, mark: crypto.randomUUID() };
  } catch { return null; }
}

/**
 * A live process of the holder's group that started at or after the holder (the holder, or a child it started,
 * even one orphaned when the holder died); 0 when there is none. Older members are the shell that ran the holder.
 * When this run shares the holder's group (a rerun in the same script), this run, its ancestors and its siblings
 * (a `| tee` beside it) are never counted, except the holder itself. A group reused after its last member exited reads as running: a refusal, never a theft.
 */
function groupRunning(p: LockProcess): number {
  let entries: string[];
  try { entries = fs.readdirSync('/proc'); } catch { return p.pid; }
  const mine = new Set<number>();
  for (let at = process.pid; at > 1 && !mine.has(at);) { mine.add(at); at = procStat(at)?.ppid ?? 0; }
  const self = procStat('self');
  const parent = self?.pgrp === p.pgid ? self.ppid : 0;
  for (const name of entries) {
    const pid = Number(name);
    if (!Number.isInteger(pid) || pid <= 0) continue;
    const s = procStat(pid);
    if (!s || s.pgrp !== p.pgid || s.start < p.start || s.state === 'Z' || s.state === 'X') continue;
    const holder = pid === p.pid && s.start === p.start;
    if (!holder && parent && (mine.has(pid) || (parent > 1 && s.ppid === parent))) continue;
    return pid;
  }
  return 0;
}

/** This machine as a mark file records it, so a mark read through a shared state root never proves another machine's restart. */
function thisMachine(): string {
  let id = '';
  try { id = fs.readFileSync('/etc/machine-id', 'utf8').trim(); } catch { /* none */ }
  return `${os.hostname()}/${id}`;
}

export const lockMarkDir = (env: NodeJS.ProcessEnv = process.env) => path.join(resolveStateRoot(env), 'ship-queue', 'land-owners');
const markFile = (dir: string, mark: string) => path.join(dir, `${mark.replace(/[^A-Za-z0-9-]/g, '')}.json`);
function readMark(dir: string, mark: string): { hold?: string; machine?: string; boot?: string } | null {
  try { return JSON.parse(fs.readFileSync(markFile(dir, mark), 'utf8')); } catch { return null; }
}
function writeMark(dir: string, mark: string, value: object): boolean {
  const file = markFile(dir, mark);
  try {
    fs.mkdirSync(dir, { recursive: true });
    fs.writeFileSync(`${file}.${process.pid}.tmp`, JSON.stringify(value) + '\n');
    fs.renameSync(`${file}.${process.pid}.tmp`, file);
    return true;
  } catch { return false; }
}
const dropMark = (dir: string, mark: string) => { try { fs.rmSync(markFile(dir, mark), { force: true }); } catch { /* already gone */ } };

/** Whether a lock is held only while its land runs: one a process-scoped run wrote, or a direct land's from before process records. */
export const processScopedLock = (lock: LandLock): boolean => !!(lock.expires_at || lock.proc) || (!lock.train && lock.journal?.startsWith('land-pin:'));
export const lockExpiry = (lock: LandLock): number => Date.parse(lock.expires_at ?? '') || Date.parse(lock.phase_at ?? lock.started_at) + DIRECT_LOCK_TTL_MS;

export type OwnerVerdict = { state: 'running'; pid: number; why: string } | { state: 'gone' | 'held' | 'unknown'; why: string };
/** What this machine can prove about a process-scoped lock's holder. */
export function judgeOwner(lock: LandLock, self: LockProcess | null, marks: string): OwnerVerdict {
  const p = lock.proc;
  const mark = p?.mark ? readMark(marks, p.mark) : null;
  const here = !!(p && self && p.boot === self.boot && p.pidns === self.pidns);
  const pid = here ? groupRunning(p!) : 0;
  if (pid) return { state: 'running', pid, why: `process ${pid} of its land (process group ${p!.pgid}) is still running on this machine` };
  if (mark?.hold && mark.machine === thisMachine()) return { state: 'held', why: `its land left it held on purpose: ${mark.hold}` };
  if (here) return { state: 'gone', why: `its land (process ${p!.pid}) and every process it started have exited` };
  if (p && self && mark && mark.machine === thisMachine() && mark.boot === p.boot && p.boot !== self.boot) return { state: 'gone', why: 'this machine wrote it before it last restarted, so its land is gone' };
  return { state: 'unknown', why: p ? 'its land ran on another machine, so this one cannot check whether it still runs' : 'it records no l
```

### Core Architecture Module: `crew/lib/ship-queue-post-merge.ts`
```
/**
 * `verify --post-merge <sha> [--timeout <s>]`: the coordinator's follow
 * command after a train merged a PR onto the base branch. The push workflows
 * run on the merged commit (free tests, the Windows subset, the main backstop
 * that supersedes itself when main moves on), and a background `gh run
 * watch` chain dies with the machine that started it. This command keeps no
 * state: it reads every check run attached to the sha, waits (polling gh)
 * until none is still running or the timeout passes, prints one `CHECK:`
 * line per check, and a `POST_MERGE:` summary that is green only when at
 * least one check completed and none failed; a neutral or skipped check is
 * skipped, never red. Commit statuses count too: a pending status keeps the
 * commit pending, a failed one makes it red (named as a commit status when no
 * check run failed). Rerun it after an interruption and it continues.
 */
import { pollDelayMs } from '../../lib/gh-poll';
import { ciAtHead, type QueueContext } from '../../lib/ship-queue';
import { outFailed, outOk, outPending, type TrainOut } from './ship-queue-train';

const Q = 'gstack-ship-queue';
const sleep = (ms: number) => new Promise(resolve => setTimeout(resolve, ms));

export interface PostMergeOptions { sha: string; timeoutSec: number; pollMs: number; checks?: string[] }

export async function verifyPostMerge(ctx: QueueContext, o: PostMergeOptions): Promise<TrainOut> {
  const deadline = Date.now() + o.timeoutSec * 1000;
  const at = o.sha.slice(0, 12);
  const named = o.checks ?? [];
  const again = `${Q} verify --post-merge ${o.sha} --timeout ${o.timeoutSec}${named.length ? ` --checks ${JSON.stringify(named.join(','))}` : ''}`;
  for (;;) {
    const ci = ciAtHead(ctx, o.sha);
    const lines = [`POST_MERGE: ${ci.line.replace(/^(\S+) at ([0-9a-f]+)/, '$2 $1')}`, ...ci.checks.map(c => `CHECK: ${c.name} ${c.status === 'completed' ? c.conclusion ?? 'unknown' : c.status}`)];
    const settled = !ci.none && !/^(pending|unknown) /.test(ci.line) && !ci.checks.some(c => c.status !== 'completed');
    const runs = (n: string) => ci.checks.filter(c => c.name === n || c.name.startsWith(`${n} (`));
    const absent = named.filter(n => !runs(n).length);
    const unsuccessful = named.filter(n => runs(n).some(c => c.status === 'completed' && c.conclusion !== 'success'));
    if (settled && ci.green && unsuccessful.length) return outFailed({ code: 'QUEUE_POST_MERGE_RED', message: `the post-merge checks the train gate names did not succeed at ${at}: ${unsuccessful.join(', ')}` }, lines,
      `read the run, repair on a new PR or roll back; ${Q} train status names the freeze if the backstop filed one`, 'none');
    if (settled && ci.green && !absent.length) return outOk(lines, 'none', 'none');
    if (settled && !ci.green) {
      const red = ci.checks.filter(c => c.status === 'completed' && !['success', 'skipped', 'neutral'].includes(c.conclusion ?? '')).map(c => c.name);
      return outFailed({ code: 'QUEUE_POST_MERGE_RED', message: `main's push workflows at ${at} are red: ${red.join(', ') || 'a commit status (no check run failed)'}` }, lines,
        `read the red run, repair on a new PR or roll back; ${Q} train status names the freeze if the backstop filed one`, 'none');
    }
    if (Date.now() >= deadline) {
      const pending = ci.checks.filter(c => c.status !== 'completed').map(c => c.name);
      const message = ci.line.startsWith('unknown') ? `the check runs at ${at} are unreadable (${ci.line.replace(/^unknown at [0-9a-f]+ /, '')})`
        : ci.none ? `no check run has attached to ${at} yet` : settled ? `the post-merge checks the train gate names never ran at ${at}: ${absent.join(', ')}` : `main's push workflows at ${at} have not settled at the timeout: ${pending.join(', ') || 'a commit status'} still running`;
      return outPending({ code: 'QUEUE_TRAIN_PENDING', message }, lines, again, 'none');
    }
    await sleep(pollDelayMs(o.pollMs));
  }
}

```

### Core Architecture Module: `crew/lib/ship-queue-screen.ts`
```
/**
 * A dispatched screen's verdict, read from the run itself:
 * never from a lane's prose. evals.yml's report job publishes
 * `gate-binding-a<attempt>` (crew/scripts/gate-reuse.ts: verdict, reconcile exit,
 * flaky cases) and `report-verdict-a<attempt>` (collector-outcomes.json: the
 * panels and the rule-16 flaky lines) on every executed screen; a superseded
 * screen plans nothing and uploads neither (hollowScreen): it concluded
 * success with no slice, so its outcome is `not-run`, never green. The outcome is
 * recorded in the READY receipt (ScreenChoice.verdict) by `ready`,
 * `verify --screen` and `train build`, so the controller reads one line.
 */
import * as fs from 'node:fs';
import * as os from 'node:os';
import * as path from 'node:path';
import { REUSE_FILE, parseBinding, parseReuse } from '../scripts/gate-reuse';
import type { QueueContext } from '../../lib/ship-queue';
import { downloadJson, hollowScreen, runView } from './ship-queue-train-github';
import { nowIso, type ScreenChoice, type ScreenVerdictRecord } from './ship-queue-train-record';

export type ScreenOutcome =
  | { kind: 'pending'; detail: string }
  | { kind: 'not-run'; detail: string }
  | { kind: 'unknown'; detail: string }
  | { kind: 'incomplete'; detail: string; flaky: string[] }
  | { kind: 'green'; detail: string; flaky: string[]; flakyLines: string[] }
  | { kind: 'red'; detail: string; red: string[]; flaky: string[]; flakyLines: string[] };

const BINDING = 'gate-binding';
const REPORT = 'report-verdict';
/** The plan artifact; a confirmed verdict reuse (R2a/R2) leaves its record there and binds nothing new. */
const PLAN = 'paid-plan';

/** The newest attempt's artifact of a name family (`<name>-a<attempt>`); null when the run uploaded none or the list is unreadable. */
function newestArtifact(ctx: QueueContext, slug: string, run: number, name: string): string | null | 'unreadable' {
  const artifacts: Array<{ name?: string; expired?: boolean }> = [];
  for (let page = 1; page <= 20; page++) {
    const r = ctx.gh(['api', `repos/${slug}/actions/runs/${run}/artifacts?per_page=100&page=${page}`]);
    let list: { artifacts?: Array<{ name?: string; expired?: boolean }> } | null = null;
    try { list = r.ok ? JSON.parse(r.out) : null; } catch {}
    if (!Array.isArray(list?.artifacts)) return 'unreadable';
    artifacts.push(...list.artifacts);
    if (list.artifacts.length < 100) break;
  }
  const hits = artifacts.map(a => ({ name: a.name ?? '', expired: !!a.expired, attempt: Number(new RegExp(`^${name}-a(\\d+)$`).exec(a.name ?? '')?.[1]) }))
    .filter(a => Number.isSafeInteger(a.attempt)).sort((a, b) => b.attempt - a.attempt);
  if (!hits.length) return null;
  return hits[0]!.expired ? 'unreadable' : hits[0]!.name;
}

interface Outcomes { panels?: Array<{ case?: string; status?: string; failsLane?: boolean; redClass?: string | null }>; failures?: unknown[]; flakyLines?: string[] }

/** Read one screen run: status, plan, gate binding, panels. */
export function screenVerdict(ctx: QueueContext, slug: string, run: number): ScreenOutcome {
  const view = runView(ctx, slug, run);
  if (!view) return { kind: 'unknown', detail: `run ${run} is unreadable` };
  if (view.status !== 'completed') return { kind: 'pending', detail: `run ${run} is ${view.status}` };
  const plan = hollowScreen(ctx, slug, run);
  if (plan.kind === 'hollow') return { kind: 'not-run', detail: plan.reason };
  if (plan.kind === 'unknown') return { kind: 'unknown', detail: plan.reason };
  const bindingName = newestArtifact(ctx, slug, run, BINDING);
  if (bindingName === 'unreadable') return { kind: 'unknown', detail: `run ${run}'s artifact list is unreadable or its ${BINDING} artifact has expired` };
  const scratch = fs.mkdtempSync(path.join(os.tmpdir(), 'gstack-screen-verdict-'));
  let binding: ReturnType<typeof parseBinding> = null;
  let outcomes: Outcomes | null = null;
  try {
    if (!bindingName) {
      const reuse = parseReuse(downloadJson(ctx, slug, run, PLAN, scratch, REUSE_FILE));
      if (reuse && view.conclusion === 'success') {
        const flaky = [...(reuse.reused_flaky ?? [])].sort();
        return { kind: 'green', detail: `reused the GREEN verdict of run ${reuse.reused_run_id} (${reuse.kind}): ${reuse.why}${flaky.length ? `, flaky ${flaky.length}` : ''}`, flaky, flakyLines: [] };
      }
      return { kind: 'incomplete', detail: `run ${run} concluded ${view.conclusion ?? 'unknown'} and bound no verdict (no ${BINDING} artifact: the report job did not finish)`, flaky: [] };
    }
    binding = parseBinding(downloadJson(ctx, slug, run, bindingName, scratch, 'gate-binding.json'));
    const reportName = newestArtifact(ctx, slug, run, REPORT);
    outcomes = typeof reportName === 'string' ? downloadJson(ctx, slug, run, reportName, scratch, 'collector-outcomes.json') as Outcomes | null : null;
  } finally { fs.rmSync(scratch, { recursive: true, force: true }); }
  if (!binding) return { kind: 'unknown', detail: `run ${run}'s ${bindingName} artifact is unreadable` };
  const flaky = [...(binding.flaky_cases ?? [])].sort();
  const flakyLines = Array.isArray(outcomes?.flakyLines) ? outcomes!.flakyLines!.filter((l): l is string => typeof l === 'string') : [];
  const panelRed = (outcomes?.panels ?? []).filter(p => typeof p.case === 'string' && (p.failsLane === true || (p.status === 'FAIL' && p.redClass === 'VERDICT'))).map(p => p.case!);
  const lineRed = (Array.isArray(outcomes?.failures) ? outcomes!.failures : []).flatMap(l => typeof l === 'string' ? /^✗ (\S+) {2}/.exec(l)?.[1] ?? [] : []);
  const red = [...new Set([...panelRed, ...lineRed])].sort();
  const base = `verdict ${binding.verdict}, reconcile exit ${binding.reconcile_exit}, run concluded ${view.conclusion ?? 'unknown'}${flaky.length ? `, flaky ${flaky.length}` : ''}`;
  if (binding.verdict === 'GREEN' && binding.reconcile_exit === 0 && view.conclusion === 'success') return { kind: 'green', detail: base, flaky, flakyLines };
  if (binding.verdict === 'RED' || binding.reconcile_exit !== 0 || red.length) return { kind: 'red', detail: base, red, flaky, flakyLines };
  return { kind: 'incomplete', detail: base, flaky };
}

/** The receipt field for an outcome that is settled (a pending or unknown run records nothing). */
export function verdictRecord(o: ScreenOutcome, run: number): ScreenVerdictRecord | null {
  if (o.kind === 'pending' || o.kind === 'unknown') return null;
  const outcome = o.kind === 'green' ? 'GREEN' : o.kind === 'red' ? 'RED' : o.kind === 'not-run' ? 'NOT_RUN' : 'INCOMPLETE';
  return { outcome, run, red: o.kind === 'red' ? o.red : [], flaky: 'flaky' in o ? o.flaky : [], detail: o.detail, read_at: nowIso() };
}

/** `SCREEN_VERDICT:` and the per-case `FLAKY:` lines for one PR's screen. */
export function verdictLines(pr: string, run: number, o: ScreenOutcome): string[] {
  const word = o.kind === 'green' ? 'GREEN' : o.kind === 'red' ? 'RED' : o.kind.toUpperCase();
  const red = o.kind === 'red' && o.red.length ? ` red=${o.red.join(',')}` : '';
  const flaky = 'flaky' in o && o.flaky.length ? ` flaky=${o.flaky.join(',')}` : '';
  const lines = [`SCREEN_VERDICT: #${pr} run ${run} ${word}${red}${flaky} (${o.detail})`];
  if ('flakyLines' in o) for (const l of o.flakyLines) lines.push(`FLAKY: ${l}`);
  return lines;
}

/** Apply a read outcome to a receipt's screen choice; returns whether the receipt changed. */
export function recordVerdict(screen: ScreenChoice, o: ScreenOutcome): boolean {
  if (!screen.run) return false;
  const rec = verdictRecord(o, screen.run);
  if (!rec) return false;
  const same = screen.verdict && screen.verdict.outcome === rec.outcome && screen.verdict.run === rec.run && screen.verdict.red.join() === rec.red.join() && screen.verdict.flaky.join() === rec.flaky.join();
  if (same) return false;
  screen.verdict = rec;
  return true;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4909** (2026-11-30): **pregate secrets: creds.basic_auth_url blocks fake test URLs on reserved example hosts**
  *Symptoms*: **gstack version:** 1.104.5.0  `gstack-pregate` (run by `/ship` Step 5) fails `PREGATE_SECRETS` on obviously fake credential URLs, before any test lane runs:  ``` PREGATE_DETAIL: gstack-pregate: secrets: 4 credential finding(s) in added lines (creds.basic_auth_url, creds.basic_auth_url, creds.basic_auth_url, creds.basic_auth_url) ```  The flagged lines were unit-test fixtures like:  ```python @override_settings(EXTRACTION_PROXY="http://user:s3cret@proxy.example:8080") ```  plus a docstring describing the format, `http://user:pass@host:port`.  The host is under `.example`, which RFC 2606 / RFC 6761 reserve and which never resolves, and the values are placeholders in test files. The tests exist to check that a proxy URL's credentials are split out for the HTTP client and redacted from logs, so dropping the password from the fixture drops the test.  Today the only way through is a hand-written `allowlist` entry. Every repo that tests its own credential handling hits this.  **Expected:** `creds.basic_auth_url` does not fire when the URL's host is a reserved name (`example`, `example.com` / `.net` / `.org`, `*.example`, `*.test`, `*.invalid`, `localhost`), and does not fire on the literal `user:pass@host` format placeholder.  **Actual:** the finding blocks the ship, and the fix line tells the user to "rotate and remove the credential", which does not apply to a fake value. 

- **Issue #4861** (2026-11-28): **redact: 11-digit run id after a camelCase run identifier is flagged as pii.phone.e164**
  *Symptoms*: **What happens**  The run-id exemption in `lib/redact-patterns.ts` lets an 11-digit GitHub Actions run id through when a run word (`CI_RUN_WORD_BEFORE`: run/runs, rerun, dispatch, ...) sits right before it on the same line. A run word inside a camelCase or PascalCase identifier is not matched, so Go test fixtures like these get `pii.phone.e164` (MEDIUM):  ```go resolveRunDetection(t, db, d, 12345678901, createdAt) RunGithubID: 12345678901, ```  while the same id after a plain word passes:  ```go run: 12345678901, ```  (The ids above are made up; real run ids have the same shape.)  **Effect**  MEDIUM is advisory in `gstack-redact-prepush` and pregate, so pushes are not blocked. `gstack-post` does stop for `--confirm` when a PR body or comment quotes such a line.  **Version**  gstack at 9befb5628 (2026-11-27). There have been no changes to `lib/redact-patterns.ts` or `bin/gstack-redact-prepush` since 306ff23b9.  **Workaround we use**  An exact-span entry in `.gstack-redact-allowlist`, or obviously synthetic ids in new fixtures.  **Possible change**  Count a run word at a camelCase boundary inside an identifier immediately before the id (for example `RunID`, `RunGithubID`, `resolveRunDetection(`) as a run word. I see the comment that generic words exempt nothing on purpose, so a narrower variant would be to match only identifiers that end in `Run`, `RunID`/`RunId` or `RunGithubID`. If the list is meant to stay as it is, a line in the docs pointing at the allowlist for this case 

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

### Incident Patch 1: `80fc4fdc` (2026-11-30)
**Commit Message**: The targeted money and security review survives a main merge that only adds main's entries to the branch's lines (GBRA-108) (#4916)

/gstack-ship now keeps the money and security reviewer's pass when the
only later change is a main merge that put main's entries into lines the
branch wrote, such as both sides adding a flag to one row of a generated
table.

Why: two gbrain pull requests (#10713, #10715) were blocked at the last
step after every check passed.

To use it, pass the clean scoped review record the release step already
writes with `--context-reviewed `.

Co-authored-by: capy-ai[bot] <230910855+capy-ai[bot]@users.noreply.github.com>
Review-Finding: p1/specialist-batched#1 reader=specialist-batched
Review-Finding: p1/red-team#1 reader=red-team
Review-Finding: p1/red-team#2 reader=red-team
Review-Finding: p2/outside-voice#1 reader=outside-voice
Review-Finding: p2/outside-voice#2 reader=outside-voice
Review-Finding: p2/outside-voice#3 reader=outside-voice

**File**: `bin/gstack-ship-receipt` (modified, +20/-4)
```diff
@@ -58,7 +58,7 @@ import {
 import { checkDocsCaps, docsCapLine, docsExceptionLine, parseReceiptDocs } from '../lib/ship-receipt-docs';
 import { absorbedByBase, comparePath, contextPacket, PACKET_SECTION_CAP, readScopedReview, touchedPaths } from '../lib/ship-patch';
 import { planRecheck, recheckPacket } from '../crew/lib/ship-recheck';
-import { carryExcludeBinds, deeper, depthBelow, exceptionProblems, parseReviewTargeted, plainDocsSince, platformReceiptDepth, ruledChangeSince, receiptExclude, receiptExcludeFallback, receiptReviewAtHead, receiptTargetedAtHead, targetedClassesSince, writeExcludeBinds } from '../lib/ship-receipt-depth';
+import { baseMovedSince, carryExcludeBinds, deeper, depthBelow, exceptionProblems, parseReviewTargeted, plainDocsSince, platformReceiptDepth, ruledChangeSince, receiptExclude, receiptExcludeFallback, receiptReviewAtHead, receiptTargetedAtHead, targetedClassesSince, writeExcludeBinds } from '../lib/ship-receipt-depth';
 import { RISK_CLASSES, type RiskClass } from '../lib/review-risk';
 import { checkReceiptProse, proseLine } from '../lib/ship-receipt-prose';
 import { resolveStateRoot } from '../lib/state-root';
@@ -172,7 +172,10 @@ write flags: --pr --head --base --version --gated-tree --predecessor --gate <jso
   no numeric, results or prereg claims, and that review is on the PR at HEAD. review_depth.mode records lean, panel or platform.
   --review-targeted <json|@file> ({classes, rules, brief_sha, status, findings, raised_by, head}: gstack-review-dispatch verify
   --targeted-out); recorded as review_targeted bound to the receipt's product_patch_id, and refused (RECEIPT_INVALID) when the
-  commit the reader read (head) is not an ancestor or a change since it carries a targeted class (gate scan included). write and carry
+  commit the reader read (head) is not an ancestor or a change since it carries a targeted class (gate scan included). A path only a
+  base merge moved since the read carries: the PR's hunks there are the read ones, or the merge spliced base tokens into them and the
+  path is an output the --pregate regen check proved or --context-reviewed <record.json> (finish's clean scoped-review record for
+  HEAD's tree) covers it (GBRA-108). write and carry
   refuse a receipt whose head needs a targeted class (money, gate, auth, secret) that no done pass covers, as the queue's
   targeted verdict does (#3859) (RECEIPT_INVALID, RECEIPT_CARRY_REFUSED).
   --approval-run <autoplan run dir> (repeatable; resolves plan-sha citations) (W2: a class declared in origin/<base>'s
@@ -367,13 +370,26 @@ async function cmdWrite(rest: string[], json: boolean): Promise<number> {
   }
   if (excludeBound.line) process.stderr.write(excludeBound.line + '\n');
   const product = reviewedProduct(repoRoot, base, head, pregateFile);
+  const contextReviewed = flag(rest, '--context-reviewed');
+  const scoped = contextReviewed === undefined ? undefined : readScopedReview(contextReviewed, { tree: product.head_tree ?? 'unreadable' }, []);
+  if (scoped && !scoped.ok) { process.stderr.write(resultLine('gstack-ship-receipt write', 'RECEIPT_INVALID', `--context-reviewed: ${scoped.message}; nothing written`) + '\n'); return EXIT.fail; }
   let targeted: ReturnType<typeof parseReviewTargeted> | undefined;
+  const moved = new Map<string, ReturnType<typeof baseMovedSince>>();
+  const movedSince = (read: string) => { if (!moved.has(read)) moved.set(read, baseMovedSince(repoRoot, read, headSha ?? head, base, scoped?.ok ? scoped.review.paths : [])); return moved.get(read)!; };
+  const carriedSince = (read: string) => movedSince(read)?.carried ?? [];
   if (flag(rest, '--review-targeted') !== undefined) {
-    try { targeted = parseReviewTargeted(jsonArg(flag(rest, '--review-targeted')), product.product_patch_id ?? 'none', read => reviewedProduct(repoRoot, base, read, pregateFile).product_patch_id, read => targetedClassesSince(repoRoot, read, headSha ?? head, base, review.exclude.state === 'active' ? review.exclude.excluded : undefined), read => plainDocsSince(repoRoot, read, headSha ?? head, base), read => spawnSync('git', ['merge-base', '--is-ancestor', read, headSha ?? head], { cwd: repoRoot, timeout: 30_000 }).status === 0, read => ruledChangeSince(repoRoot, read, headSha ?? head, base)); } catch (e: any) { targeted = { ok: false, message: `--review-targeted: ${e.message}` }; }
+    try { targeted = parseReviewTargeted(jsonArg(flag(rest, '--review-targeted')), product.product_patch_id ?? 'none', read => reviewedProduct(repoRoot, base, read, pregateFile).product_patch_id, read => targetedClassesSince(repoRoot, read, headSha ?? head, base, review.exclude.state === 'active' ? review.exclude.excluded : undefined, carriedSince(read)), read => plainDocsSince(repoRoot, read, headSha ?? head, base, carriedSince(read)), read => spawnSync('git', ['merge-base', '--is-ancestor', read, headSha ?? head], { cwd: repoRoot, timeout: 30_000 }).status === 0, read => ruledChangeSince(repoRoot, read, headSha ?
```

**File**: `changelog.d/targeted-review-survives-base-splice-gbra-108.md` (added, +1/-0)
```diff
@@ -0,0 +1 @@
+- **A base merge that splices into a file the targeted reader read no longer voids its record.** When a branch and the base both added an entry to the same line of a generated table (a CLI flag registry row that names money), and the merge was resolved by regenerating the table, `gstack-ship-receipt write --review-targeted` refused the record with `RECEIPT_INVALID` even after finish's scoped reader passed, because it counted the base's tokens as the PR's own money change. Write now leaves such a file out of the change since the read when the PR's own hunks there are the ones the reader read and a scoped reader read the splice, which write learns from finish's clean scoped-review record passed with `--context-reviewed <record.json>`. A handwritten money, gate, auth or secret edit after the read, or a merge resolution that changes the PR's own tokens, still refuses, and the refusal now names the spliced files and the flag that carries them (GBRA-108).
```

**File**: `docs/review-policy.md` (modified, +8/-1)
```diff
@@ -684,7 +684,14 @@ that commit is an ancestor of HEAD, its product patch is the receipt's, and noth
 after it carries a targeted class, with the gate scan run over that change. What changed after the
 read is the PR's own change, on `product_patch_id`'s basis: the paths whose part of the PR's diff
 against its merge base differs between the read and HEAD, so files only a base merge brought in never
-count, while a branch edit or a merge resolution that changes the PR's own hunks does (GST-1593). Any other product change
+count, while a branch edit or a merge resolution that changes the PR's own hunks does (GST-1593). A file both sides edited
+stays out too when the PR's own hunks in it are the ones the reader read: only base lines next to them moved, or each merged line
+is the base's line plus the same tokens, in the same order, that the PR added (a regenerated table where both sides added
+a flag to one row; the check does not compare where the tokens sit) and a scoped reader read that splice: `write --context-reviewed <record.json>` (the clean scoped-review record finish took
+for HEAD's tree), whether or not the file is a regenerated output (GBRA-108). Only a path the base changed qualifies. The
+record never covers a path whose own tokens changed, so a handwritten money, gate, auth or secret edit after the read, or a
+merge resolution that adds a token of its own, still refuses, and a CI skip marker in a commit message since the read is
+gate class even when every path was left out. Write prints a `TARGETED_CARRIED:` line for each path it carried this way. Any other product change
 after the read refuses with `RECEIPT_INVALID`, and so does a test edit the gate scan tags (a
 skipped case). A release stamp after the read always carries the record: a path whose change
 is a stamp under the base policy's stamp rule (`stamp_files`, `stamp_paths`, `stamp_patterns`,
```

**File**: `lib/ship-receipt-depth.ts` (modified, +55/-19)
```diff
@@ -34,6 +34,7 @@ import { runScriptSync } from './script-invocation';
 import { parseUnifiedDiff, versionAtRef } from './restamp';
 import { branchSides } from './stamp-only';
 import { classifyFiles } from './tree-receipt';
+import { comparePath } from './ship-patch';
 import { mergeChangelogs } from './changelog-check';
 import { bindReceipt, type ReceiptBindingCode } from './ship-receipt';
 import { READ_REASONS, docsAuditPacket, readDocsAuditRead, type DocsAuditRead } from './docs-audit-read';
@@ -182,7 +183,8 @@ export type ReviewTargeted = NonNullable<ShipReceipt['review_targeted']>;
  * record binds only on an equal product patch, or with `plainDocs` across a change after the read that is plain docs
  * (plainDocsSince, GST-1195), and with `classesSince` also only when nothing changed after the read carries a targeted class (a
  * test change the gate scan tags is gate class though the product patch leaves tests out), so a record never vouches for work it
- * did not read (GST-986). `ancestor` only words the refusal: a read commit that is not HEAD's ancestor is named as such (GST-1700).
+ * did not read (GST-986). gstack-ship-receipt write hands each predicate the paths only a base merge moved (baseMovedSince), which
+ * they leave at the read (GBRA-108). `ancestor` only words the refusal: a read commit that is not HEAD's ancestor is named as such (GST-1700).
  */
 export function parseReviewTargeted(value: unknown, productPatchId: string, productPatchOf: (head: string) => string | undefined, classesSince?: (read: string) => readonly TargetedClass[] | null, plainDocs?: (read: string) => boolean, ancestor?: (read: string) => boolean, ruledSince?: (read: string) => readonly RuledNote[] | null): { ok: true; targeted: ReviewTargeted } | { ok: false; message: string } {
   const bad = (message: string) => ({ ok: false as const, message });
@@ -198,7 +200,7 @@ export function parseReviewTargeted(value: unknown, productPatchId: string, prod
   const read = productPatchOf(v.head);
   const moved = read !== productPatchId && !plainDocs?.(v.head);
   const ruled = moved ? ruledSince?.(v.head) ?? null : null;
-  if ((moved && !ruled) || (classesSince && classesSince(v.head)?.length !== 0)) return bad(ancestor && !ancestor(v.head) ? `the targeted reader read ${v.head.slice(0, 12)}, which is not an ancestor of HEAD (usually after a rebase or a redone merge resolution, which rewrites the commit the reader read): a targeted record carries only from HEAD or an ancestor of it${read === productPatchId ? ', even when the product patch is unchanged' : ''}, so run the targeted reader on HEAD, rerun gstack-review-dispatch verify --targeted-out and write again` : `the targeted reader read ${v.head.slice(0, 12)}, whose product patch ${read?.slice(0, 12) ?? 'cannot be read'} is not this receipt's ${productPatchId.slice(0, 12)}: the product changed after the read (only release stamps and a docs change with no numeric, results, prereg, eval, money or security claim carry the record, and so does a change whose every path the owner ruled with no targeted class in it), so run the targeted reader on HEAD and verify again`);
+  if ((moved && !ruled) || (classesSince && classesSince(v.head)?.length !== 0)) return bad(ancestor && !ancestor(v.head) ? `the targeted reader read ${v.head.slice(0, 12)}, which is not an ancestor of HEAD (usually after a rebase or a redone merge resolution, which rewrites the commit the reader read): a targeted record carries only from HEAD or an ancestor of it${read === productPatchId ? ', even when the product patch is unchanged' : ''}, so run the targeted reader on HEAD, rerun gstack-review-dispatch verify --targeted-out and write again` : `the targeted reader read ${v.head.slice(0, 12)}, whose product patch ${read?.slice(0, 12) ?? 'cannot be read'} is not this receipt's ${productPatchId.slice(0, 12)}: the product changed after the read (only release stamps and a docs change with no numeric, results, prereg, eval, money or security claim carry the record, and so does a change whose every path the owner ruled with no targeted class in it, beside paths only a base merge moved), so run the targeted reader on HEAD and verify again`);
   const classes = TARGETED_CLASSES.filter(c => (v.classes as string[]).includes(c));
   return { ok: true, targeted: { classes, rules: v.rules as string, brief_sha: v.brief_sha, product_patch_id: productPatchId, status: v.status as ReviewTargeted['status'], findings: v.findings, raised_by: (v.raised_by as string).trim(), ...(ruled ? { read: v.head, ruled_edits: ruled.map(n => ({ path: n.finding.slice('edit:'.length), approval: n.approval, by: n.by })) } : {}) } };
 }
@@ -562,17 +564,19 @@ export function ownChangeSince(root: string, base: string, from: string, head: s
 
 /**
  * The targeted classes of what the PR's own change did from `from` to `head` against origin/<base> (ownChangeSince), with
- * gstack-gate-diff run over that change whenever a non-docs path moved (a test 
```

**File**: `test/ship-receipt-targeted-base-splice.test.ts` (added, +179/-0)
```diff
@@ -0,0 +1,179 @@
+/**
+ * GBRA-108 (gbrain #10713 and #10715, 2026-11-30): a PR whose targeted reader read the money rows of a generated flag table
+ * merged the base, which also added a flag to the same row. The merge was resolved by regenerating the table, finish passed
+ * (`SCOPED_REVIEW: clean`, `RULED_EDIT`), and `gstack-ship-receipt write` still refused the targeted record with RECEIPT_INVALID:
+ * the change since the read counted the base's tokens the merge spliced into the PR's row as the PR's own money change. Now a path
+ * that only a base merge moved since the read stays at the read, when the PR's own hunks there are the read ones (comparePath
+ * same or context, and the base changed the path) or a clean scoped reader read the splice (its --context-reviewed record),
+ * regenerated or not. A handwritten money, auth or secret edit after the read still refuses, and so does a merge resolution
+ * that changes the PR's own tokens.
+ */
+import { afterEach, describe, expect, setDefaultTimeout, test } from 'bun:test';
+import * as fs from 'node:fs';
+import * as path from 'node:path';
+import { EXIT } from '../lib/headless-artifacts';
+import { TARGETED_RULES, targetedBriefSha } from '../lib/review-targeted';
+import { baseMovedSince, targetedClassesSince } from '../lib/ship-receipt-depth';
+import { cleanup, makeFixtureRepo, runBin, type FixtureRepo } from './helpers/restamp-fixture';
+
+setDefaultTimeout(180_000);
+const repos: FixtureRepo[] = [];
+const saved = { ...process.env };
+afterEach(() => { process.env = { ...saved }; while (repos.length) cleanup(repos.pop()!); });
+
+const TABLE = 'src/flags.generated.ts';
+const table = (doctor: string[]) => ['// AUTO-GENERATED by gen-flags.js: do not edit by hand.', 'export const CLI_FLAGS: Record<string, readonly string[]> = {', `  'doctor': [${doctor.map(f => `'${f}'`).join(', ')}],`, `  'init': ['--help', '--json'],`, '};', ''].join('\n');
+const BASE_ROW = ['--charge', '--help', '--json'];
+const PR_ROW = ['--charge', '--dry-run', '--help', '--json'];
+const MERGED_ROW = ['--charge', '--dry-run', '--help', '--json', '--template'];
+const ENV = { GSTACK_APPROVALS_MIRROR: '0' };
+
+const put = (repo: FixtureRepo, files: Record<string, string>) => {
+  for (const [p, text] of Object.entries(files)) { fs.mkdirSync(path.dirname(path.join(repo.work, p)), { recursive: true }); fs.writeFileSync(path.join(repo.work, p), text); }
+};
+const commit = (repo: FixtureRepo, files: Record<string, string>, msg: string) => { put(repo, files); repo.git('add', '-A'); repo.git('commit', '-q', '-m', msg); return repo.git('rev-parse', 'HEAD'); };
+const write = (repo: FixtureRepo, args: string[]) => runBin(repo, 'gstack-ship-receipt', ['write', '--base', 'main', '--session-kind', 'unattended', ...args, '--json'], ENV);
+
+/**
+ * GBRA-939's sequence: the PR adds `--dry-run` to the table's money row and the targeted reader reads that head; main then adds
+ * `--template` to the same row; the merge conflicts on it and is resolved by regenerating the table with both flags.
+ */
+function readThenMerge(afterRead: Record<string, string> = {}, resolvedRow = MERGED_ROW, readExtra: Record<string, string> = {}, mergeMessage?: string) {
+  const repo = makeFixtureRepo({ prefix: 'gbra108-' });
+  repos.push(repo);
+  commit(repo, { [TABLE]: table(BASE_ROW), 'src/commands/skills.ts': 'export const skillsDir = (s: string) => s.trim();\n' }, 'main: flag table');
+  repo.git('push', '-q', 'origin', 'main');
+  repo.git('checkout', '-q', '-b', 'feat');
+  const read = commit(repo, { [TABLE]: table(PR_ROW), 'src/commands/skills.ts': 'export const skillsDir = (s: string) => s.trim() || "skills";\n', ...readExtra }, 'add --dry-run');
+  const record = path.join(repo.root, 'targeted.json');
+  fs.writeFileSync(record, JSON.stringify({ classes: ['money', 'gate'], rules: TARGETED_RULES, brief_sha: targetedBriefSha(), status: 'done', findings: 0, raised_by: 'targeted', head: read }));
+  if (Object.keys(afterRead).length) commit(repo, afterRead, 'edit after the targeted read');
+  repo.git('checkout', '-q', 'main');
+  commit(repo, { [TABLE]: table([...BASE_ROW, '--template']) }, 'main: add --template');
+  repo.git('push', '-q', 'origin', 'main');
+  repo.git('checkout', '-q', 'feat');
+  repo.git('fetch', '-q', 'origin');
+  expect(conflicts(repo)).toBe(true);
+  put(repo, { [TABLE]: table(resolvedRow) });
+  repo.git('add', '-A');
+  repo.git('commit', '-q', ...(mergeMessage ? ['-m', mergeMessage] : ['--no-edit']));
+  return { repo, read, head: repo.git('rev-parse', 'HEAD'), record };
+}
+function conflicts(repo: FixtureRepo): boolean {
+  try { repo.git('merge', '-q', '--no-edit', 'origin/main'); return false; } catch { return true; }
+}
+const scopedRecord = (repo: FixtureRepo, paths: string[], tree = repo.git('rev-parse', 'HEAD^{tree}')) => {
+  const file = path.join(repo.root, 'context-reviewed.json');
+  fs.writeFileSync(file, JSON.stringify({ tree, paths, reviewer: 'anthropic/cl
```

---

### Incident Patch 2: `e065e12e` (2026-11-30)
**Commit Message**: QM edition ships gstack-review again as a read-only review that reports only merge-blocking bugs (GST-4174) (#4922)

QM's gstack edition gets its `gstack-review` skill back, rewritten as a
read-only review that reports only the bugs worth blocking a merge.

It serves the goal of making gstack's skills help frontier models: an
internal check suggested this version helps, and a counted run will
measure it.

Nothing to do for Claude Code or Codex users: gstack's own `/review` is
unchanged.

Co-authored-by: capy-ai[bot] <230910855+capy-ai[bot]@users.noreply.github.com>

**File**: `changelog.d/qm-edition-restore-review.md` (added, +4/-0)
```diff
@@ -0,0 +1,4 @@
+---
+important: blocker
+---
+**QM's gstack edition includes `gstack-review` again, rewritten as a read-only review that reports only the bugs worth blocking a merge.** The skill no longer edits code or lists informational and style notes, and it has the reviewer check each suspected bug against what the README, docs and tests say the code should do before reporting it. Its description now matches review-only requests, so models load it when asked to review a branch. An internal check suggested it helps, and a counted run will measure it. gstack's own `/review` for Claude Code and Codex is unchanged. To update a QM deployment, copy `qm/sandbox/skills/gstack-review/` into its `sandbox/skills/` folder and run `qm up`.
```

**File**: `docs/hosts.md` (modified, +1/-1)
```diff
@@ -64,7 +64,7 @@ characters, the part of a description Hermes's skills index shows.
 | OpenClaw | default `--skills hybrid`: `gstack-review`, `gstack-qa`, `gstack-ship` and `gstack-plan-eng-review` as top-level skills plus one `gstack` router skill whose body lists every other skill and its path, in `${OPENCLAW_STATE_DIR:-~/.openclaw}/skills`. With OpenClaw 2026.10.6's 19 eligible bundled skills, hybrid's skills section stays in full format under its 18,000-character budget; `--skills all` (17,971, compact format, descriptions cut) lists every skill as its own folder, `--skills router` (6,701) only the router. OpenClaw serves a registered skill's `SKILL.md` whole or refuses it ("Skill instructions cannot be partially served"), at most 32,768 bytes when its model catalog has no context window for the model and 32,000 characters with a 100K-200K-token window, so any registered skill over 32,000 bytes (review, ship and plan-eng-review among the four task skills in hybrid, 26 of 63 in `all` today) is a short entry `SKILL.md` with the same name and description that sends the agent to its full `SKILL.md` in a plain copy of every skill (the router's `gstack/skills/`, or `.gstack-skills/` under `--skills all`, a folder OpenClaw's skill scan skips), which OpenClaw reads in pages. A context window under 100K tokens lowers that budget to 16,000 characters, which this limit does not cover | `./setup --host openclaw`, or `./setup` inside OpenClaw | `openclaw skills list --json` shows `gstack` and the four task skills (source `openclaw-managed`, eligible); with several agents and explicit ownership, run it inside an agent's workspace or add `--agent <id>`, and `gstack-harness status` reports `unknown` with OpenClaw's error when the unscoped list fails | `gstack-harness unregister openclaw` |
 | Hermes | every skill, as `gstack-<skill>` in one `gstack` category, in `${HERMES_HOME:-~/.hermes}/skills/gstack`. Hermes's skills index lists only skills registered as folders, so a router would leave the rest out of the listing (`skill_view` still loads an unlisted skill by name, but nothing tells the model it exists) | `./setup --host hermes`, or `./setup` inside Hermes | `hermes skills list` shows the `gstack-*` skills in category `gstack` | `gstack-harness unregister hermes` |
 | dots (feder-cr) | the `gstack` router in `/home/dot/skills/gstack`, which the Dot lists every turn | `./setup` on the Dot's computer, or `gstack-harness register dots` | the Dot's Skills page, or `GET /skills` | `gstack-harness unregister dots` |
-| QM | one skill (`gstack-plan`) in QM's own skill format, from `qm/sandbox/skills/` ([qm/README.md](../qm/README.md)). `gstack-harness register qm --yes` still stops before sending anything: QM imports a skill pack by cloning the whole repository and caps it at 32 MiB and 5,000 files, and gstack's repository is about 73 MiB ([why](troubleshooting.md#harness-qm-pack-too-large)) | copy `qm/sandbox/skills/gstack-*` into `<deploy dir>/sandbox/skills/` and run `qm up` | ask it for a gstack skill | remove the folders and run `qm up` again |
+| QM | two skills (`gstack-review`, `gstack-plan`) in QM's own skill format, from `qm/sandbox/skills/` ([qm/README.md](../qm/README.md)). `gstack-harness register qm --yes` still stops before sending anything: QM imports a skill pack by cloning the whole repository and caps it at 32 MiB and 5,000 files, and gstack's repository is about 73 MiB ([why](troubleshooting.md#harness-qm-pack-too-large)) | copy `qm/sandbox/skills/gstack-*` into `<deploy dir>/sandbox/skills/` and run `qm up` | ask it for a gstack skill | remove the folders and run `qm up` again |
 | Muse Code, Grok Build | nothing: both read `~/.claude/skills`, so the Claude install (`./setup`) is what they see, with Claude tool names | `./setup` | `gstack-harness status` runs `muse skills list` / `grok inspect` and reports *discovered (Claude-rendered, unverified)* | `gstack-uninstall` |
 | Grok Bot, any chat-only skill library | nothing on disk | `gstack-harness register generic --print`, then paste the router and block into the app | ask it for a gstack skill | delete the pasted text |
 | any other harness | the router in an Agent Skills folder you name, and/or a 600-byte routing block between `<!-- gstack:begin harness-routing -->` markers in a context file you name | `gstack-harness register generic --skills-dir <dir>` and/or `--context <file>`; `gstack-harness manifest generic` prints every skill as JSON | the harness's own skill list | `gstack-harness unregister generic` |
```

**File**: `hosts/qm.ts` (modified, +69/-1)
```diff
@@ -1,5 +1,5 @@
 /**
- * QM edition: one gstack skill (gstack-plan) in QM's own skill format.
+ * QM edition: two gstack skills (gstack-review, gstack-plan) in QM's own skill format.
  *
  * QM (a work assistant) lists skills in a name-and-description index with a
  * 12,000-char budget and loads a body only when the agent asks for it through
@@ -89,7 +89,75 @@ export const QM_EDITION = {
   skills: [] as QmSkill[],
 };
 
+/**
+ * QM rewrites the literal text `skills/<name>/` in SKILL.md to the absolute
+ * folder its `skill` tool synced the files into (materialize.ts:22-33), and
+ * the shell starts in the workspace root with scripts not executable, so a
+ * skill runs its script as `sh skills/<id>/scripts/<file>`.
+ */
+export const qmScriptCommand = (id: string, script: string, args = ''): string =>
+  ['sh', `skills/${id}/scripts/${script}`, args].filter(Boolean).join(' ');
+
 QM_EDITION.skills.push(
+  {
+    id: 'gstack-review',
+    source: 'review',
+    description: 'Read before you review any diff, branch or PR, review-only requests included: find the bugs you would block a merge on, without false alarms. (gstack)',
+    header: [
+      '# Review a branch: report only the bugs you would block the merge on',
+      '',
+      'This is a review: do not edit, commit or push anything unless the user asks you to fix something.',
+      '',
+      '**Start here.** In the repository (`cd` into it first: the shell starts in the workspace root), run with `execute` (pass the base branch if you know it):',
+      '',
+      '```sh',
+      qmScriptCommand('gstack-review', 'diff-base.sh', '<base>'),
+      '```',
+      '',
+      'It prints the base, the merge base, the commits since the base and the diff stat, then `NEXT: git diff <merge base>`; run that and read the whole diff and every untracked file before you comment (on `UNTRACKED_MORE:`, list the rest with the command it names). On `NOTHING_TO_REVIEW`, say so and stop. On `BASE: none`, ask the user for the base branch or review the uncommitted changes it shows.',
+      '',
+      'QM fills in the absolute path of the folder its `skill` tool synced (it prints that path too). If the script is missing, run this instead:',
+      '',
+      '```sh',
+      'git merge-base origin/main HEAD',
+      'git diff --stat <merge-base>',
+      '```',
+      '',
+      '## How to review',
+      '',
+      '1. Read the whole diff, then the unchanged callers of anything it changes. The README, docs, changelog, comments and tests say what the code is meant to do: that is the spec.',
+      '2. Look for bugs with the categories below. Each hit is a candidate, not a finding.',
+      '3. Prove each candidate before you report it: name a concrete input or sequence of events and the wrong result it produces against the spec, and confirm it by reading or running the code. Behavior the spec says is intended is not a bug. Drop any candidate you cannot prove, or that turns out to be fine, and leave it out of the reply.',
+      '4. Report only proven bugs you would block the merge on, most severe first; usually that is one to three. For each: `file:line`, one line on what breaks and for which input, one line on the fix. No informational, style, naming, test-coverage or "consider" items unless the user asks for them. If nothing blocks the merge, say `No blocking issues found`: that is a complete review.',
+    ].join('\n'),
+    parts: [
+      {
+        file: 'review/checklist.md', heading: 'Review Categories', level: 2,
+        dropBlocks: ['gstack-timing-ok'],
+        replaceText: [
+          ["route it to /investigate's flake recipe (timing flakes)", 'find the timing cause and fix that, with a test that fails on it first'],
+          ['### Pass 1 — CRITICAL', '### Check first'],
+          ['### Pass 2 — INFORMATIONAL', '### Then check'],
+        ],
+        skipHeadings: [
+          'Gate Integrity', 'Approval Classes and Data Repairs', 'Dead Code & Consistency (version/changelog only — other items handled by maintainability specialist)',
+          'Keyboard-Count Test Loops', 'Distribution & CI/CD Pipeline', 'Repo Conventions & Platform Fit (runs on every PR type)',
+          'Completeness Gaps', 'View/Frontend', 'Async/Sync Mixing (Python-specific)', 'LLM Prompt Issues',
+        ],
+      },
+      {
+        file: 'review/checklist.md', heading: 'Suppressions — DO NOT flag these', level: 2,
+        dropBlocks: ['Eval threshold changes', 'gstack-shortcut'],
+      },
+      { file: 'review/SKILL.md.tmpl', heading: 'Verification of claims', level: 2 },
+      {
+        file: 'review/SKILL.md.tmpl', heading: 'Important Rules', level: 2,
+        dropBlocks: ['greptile-triage.md', 'Optional extractions stay advisory', 'Fix-first, not read-only'],
+      },
+    ],
+    firstStep: { command: qmScriptCommand('gstack-review', 'diff-base.sh', '<base>'), marker: 'diff-base\\.sh|\\bgit\\s+(diff|merge-base)\\b' },
+    scripts: { 'diff-base.sh': 'diff-base.sh' },

```

**File**: `hosts/qm/scripts/diff-base.sh` (added, +52/-0)
```diff
@@ -0,0 +1,52 @@
+#!/bin/sh
+# gstack-review first step: find the base, the merge base and what changed.
+# Usage: sh diff-base.sh [base]   (POSIX sh and git only)
+set -u
+if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
+  echo "NOT_A_GIT_REPO: $(pwd)"
+  exit 0
+fi
+no_base() {
+  echo "BASE: none ($1)"
+  echo "== uncommitted changes"
+  git status --short | head -n 40
+  if git rev-parse --verify --quiet HEAD >/dev/null; then
+    echo "== diff stat against HEAD"
+    git diff --stat HEAD --
+  fi
+  echo "NEXT: pass the base branch (sh diff-base.sh <base>) or review the uncommitted changes with git diff HEAD"
+  exit 0
+}
+base=${1:-}
+if [ -z "$base" ]; then
+  base=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null || true)
+fi
+if [ -z "$base" ]; then
+  for candidate in origin/main main origin/master master; do
+    if git rev-parse --verify --quiet "$candidate^{commit}" >/dev/null; then
+      base=$candidate
+      break
+    fi
+  done
+fi
+[ -n "$base" ] || no_base "no origin/HEAD, main or master"
+merge_base=$(git merge-base "$base" HEAD 2>/dev/null) || no_base "$base has no merge base with HEAD"
+echo "BRANCH: $(git symbolic-ref --quiet --short HEAD 2>/dev/null || echo detached)"
+echo "BASE: $base"
+echo "MERGE_BASE: $merge_base"
+echo "== commits since base"
+git log --oneline "$merge_base..HEAD" -- | head -n 30
+echo "== diff stat (working tree against merge base)"
+git diff --stat "$merge_base" --
+untracked=$(git ls-files --others --exclude-standard)
+echo "== untracked files"
+printf '%s\n' "$untracked" | head -n 30
+untracked_count=$(printf '%s\n' "$untracked" | grep -c . || true)
+if [ "$untracked_count" -gt 30 ]; then
+  echo "UNTRACKED_MORE: $((untracked_count - 30)) more untracked files; list them all with git ls-files --others --exclude-standard"
+fi
+if git diff --quiet "$merge_base" -- && [ -z "$untracked" ]; then
+  echo "NOTHING_TO_REVIEW"
+  exit 0
+fi
+echo "NEXT: git diff $merge_base"
```

**File**: `qm/README.md` (modified, +4/-6)
```diff
@@ -1,22 +1,20 @@
 # gstack for QM
 
-One gstack skill in QM's own skill format: `gstack-plan` (review a feature plan before building it).
-
-The edition no longer ships `gstack-review`. A benchmark of the edition in QM found that it flagged too many problems without making the reviewed work any better, so it was cut. gstack's own `/review` skill is unchanged.
+Two gstack skills in QM's own skill format: `gstack-review` (review a branch before merge and report only the bugs worth blocking it on) and `gstack-plan` (review a feature plan before building it).
 
 QM lists each skill by name and description and loads the body only when it's needed, so nothing goes into the org SOUL and nothing is installed. Each file stays under 15,000 characters so QM's `read` and `skill` tools return it whole, and every command a skill names is a POSIX utility, `git`, or a POSIX `sh` script shipped inside the skill. QM's sandbox images have no bun and no gstack checkout.
 
 ## Install as a QM deployment layer
 
-Copy the skill folder into your QM deployment directory and sync it:
+Copy the skill folders into your QM deployment directory and sync it:
 
 ```sh
 mkdir -p <deploy dir>/sandbox/skills
 cp -R qm/sandbox/skills/gstack-* <deploy dir>/sandbox/skills/
 qm up
 ```
 
-The skill installs into the org scope. Removing the folder and running `qm up` again archives it.
+The skills install into the org scope. Removing the folders and running `qm up` again archives them.
 
 A git pack that points at this whole repository won't work: QM's pack fetcher stops at 32 MiB and 5,000 files, and it would pick up every other gstack `SKILL.md` too. To ship it as a git pack, put `qm/sandbox/skills/` in a small repository of its own.
 
@@ -26,7 +24,7 @@ A git pack that points at this whole repository won't work: QM's pack fetcher st
 
 ## Change it
 
-The skill is generated. Don't edit `qm/` by hand. The edition spec is `hosts/qm.ts` (the sections kept from each gstack skill, the QM header, the limits and the allowed commands), and the rest comes from the gstack skill templates. Regenerate with:
+The skills are generated. Don't edit `qm/` by hand. The edition spec is `hosts/qm.ts` (the sections kept from each gstack skill, the QM header, the limits and the allowed commands), the review script is `hosts/qm/scripts/diff-base.sh`, and the rest comes from the gstack skill templates. Regenerate with:
 
 ```sh
 bun run scripts/gen-qm-edition.ts
```

**File**: `qm/edition.json` (modified, +10/-0)
```diff
@@ -2,6 +2,16 @@
   "edition": "gstack-qm",
   "layer_root": "qm/sandbox/skills",
   "skills": [
+    {
+      "id": "gstack-review",
+      "source": "review",
+      "files": [
+        "SKILL.md",
+        "scripts/diff-base.sh"
+      ],
+      "first_step": "sh skills/gstack-review/scripts/diff-base.sh <base>",
+      "first_step_marker": "diff-base\\.sh|\\bgit\\s+(diff|merge-base)\\b"
+    },
     {
       "id": "gstack-plan",
       "source": "plan-eng-review",
```

**File**: `qm/sandbox/skills/gstack-review/SKILL.md` (added, +115/-0)
```diff
@@ -0,0 +1,115 @@
+---
+name: gstack-review
+description: "Read before you review any diff, branch or PR, review-only requests included: find the bugs you would block a merge on, without false alarms. (gstack)"
+---
+<!-- Generated by scripts/gen-qm-edition.ts from hosts/qm.ts and review/checklist.md, review/SKILL.md.tmpl. Do not edit. -->
+
+# Review a branch: report only the bugs you would block the merge on
+
+This is a review: do not edit, commit or push anything unless the user asks you to fix something.
+
+**Start here.** In the repository (`cd` into it first: the shell starts in the workspace root), run with `execute` (pass the base branch if you know it):
+
+```sh
+sh skills/gstack-review/scripts/diff-base.sh <base>
+```
+
+It prints the base, the merge base, the commits since the base and the diff stat, then `NEXT: git diff <merge base>`; run that and read the whole diff and every untracked file before you comment (on `UNTRACKED_MORE:`, list the rest with the command it names). On `NOTHING_TO_REVIEW`, say so and stop. On `BASE: none`, ask the user for the base branch or review the uncommitted changes it shows.
+
+QM fills in the absolute path of the folder its `skill` tool synced (it prints that path too). If the script is missing, run this instead:
+
+```sh
+git merge-base origin/main HEAD
+git diff --stat <merge-base>
+```
+
+## How to review
+
+1. Read the whole diff, then the unchanged callers of anything it changes. The README, docs, changelog, comments and tests say what the code is meant to do: that is the spec.
+2. Look for bugs with the categories below. Each hit is a candidate, not a finding.
+3. Prove each candidate before you report it: name a concrete input or sequence of events and the wrong result it produces against the spec, and confirm it by reading or running the code. Behavior the spec says is intended is not a bug. Drop any candidate you cannot prove, or that turns out to be fine, and leave it out of the reply.
+4. Report only proven bugs you would block the merge on, most severe first; usually that is one to three. For each: `file:line`, one line on what breaks and for which input, one line on the fix. No informational, style, naming, test-coverage or "consider" items unless the user asks for them. If nothing blocks the merge, say `No blocking issues found`: that is a complete review.
+
+## Review Categories
+
+### Check first
+
+#### SQL & Data Safety
+- String interpolation in SQL (even if values are `.to_i`/`.to_f` — use parameterized queries (Rails: sanitize_sql_array/Arel; Node: prepared statements; Python: parameterized queries))
+- TOCTOU races: check-then-set patterns that should be atomic `WHERE` + `update_all`
+- Bypassing model validations for direct DB writes (Rails: update_column; Django: QuerySet.update(); Prisma: raw queries)
+- N+1 queries: Missing eager loading (Rails: .includes(); SQLAlchemy: joinedload(); Prisma: include) for associations used in loops/views
+
+#### Race Conditions & Concurrency
+- Read-check-write without uniqueness constraint or catch duplicate key error and retry (e.g., `where(hash:).first` then `save!` without handling concurrent insert)
+- find-or-create without unique DB index — concurrent calls can create duplicates
+- Status transitions that don't use atomic `WHERE old_status = ? UPDATE SET new_status` — concurrent updates can skip or double-apply transitions
+- Unsafe HTML rendering (Rails: .html_safe/raw(); React: dangerouslySetInnerHTML; Vue: v-html; Django: |safe/mark_safe) on user-controlled data (XSS)
+
+#### LLM Output Trust Boundary
+- LLM-generated values (emails, URLs, names) written to DB or passed to mailers without format validation. Add lightweight guards (`EMAIL_REGEXP`, `URI.parse`, `.strip`) before persisting.
+- Structured tool output (arrays, hashes) accepted without type/shape checks before database writes.
+- LLM-generated URLs fetched without allowlist — SSRF risk if URL points to internal network (Python: `urllib.parse.urlparse` → check hostname against blocklist before `requests.get`/`httpx.get`)
+- LLM output stored in knowledge bases or vector DBs without sanitization — stored prompt injection risk
+
+#### Shell Injection (Python-specific)
+- `subprocess.run()` / `subprocess.call()` / `subprocess.Popen()` with `shell=True` AND f-string/`.format()` interpolation in the command string — use argument arrays instead
+- `os.system()` with variable interpolation — replace with `subprocess.run()` using argument arrays
+- `eval()` / `exec()` on LLM-generated code without sandboxing
+
+#### Enum & Value Completeness
+When the diff introduces a new enum value, status string, tier name, or type constant, or loosens what an input accepts (a new MIME type, extension or flag, or a widened validator/parser/guard):
+- **Trace it through every consumer.** Read (don't just grep — READ) each file that switches on, filters by, or displays that value. If any consumer doesn't handle the new value, flag it. Common miss: adding a v
```

**File**: `qm/sandbox/skills/gstack-review/scripts/diff-base.sh` (added, +52/-0)
```diff
@@ -0,0 +1,52 @@
+#!/bin/sh
+# gstack-review first step: find the base, the merge base and what changed.
+# Usage: sh diff-base.sh [base]   (POSIX sh and git only)
+set -u
+if ! git rev-parse --is-inside-work-tree >/dev/null 2>&1; then
+  echo "NOT_A_GIT_REPO: $(pwd)"
+  exit 0
+fi
+no_base() {
+  echo "BASE: none ($1)"
+  echo "== uncommitted changes"
+  git status --short | head -n 40
+  if git rev-parse --verify --quiet HEAD >/dev/null; then
+    echo "== diff stat against HEAD"
+    git diff --stat HEAD --
+  fi
+  echo "NEXT: pass the base branch (sh diff-base.sh <base>) or review the uncommitted changes with git diff HEAD"
+  exit 0
+}
+base=${1:-}
+if [ -z "$base" ]; then
+  base=$(git symbolic-ref --quiet --short refs/remotes/origin/HEAD 2>/dev/null || true)
+fi
+if [ -z "$base" ]; then
+  for candidate in origin/main main origin/master master; do
+    if git rev-parse --verify --quiet "$candidate^{commit}" >/dev/null; then
+      base=$candidate
+      break
+    fi
+  done
+fi
+[ -n "$base" ] || no_base "no origin/HEAD, main or master"
+merge_base=$(git merge-base "$base" HEAD 2>/dev/null) || no_base "$base has no merge base with HEAD"
+echo "BRANCH: $(git symbolic-ref --quiet --short HEAD 2>/dev/null || echo detached)"
+echo "BASE: $base"
+echo "MERGE_BASE: $merge_base"
+echo "== commits since base"
+git log --oneline "$merge_base..HEAD" -- | head -n 30
+echo "== diff stat (working tree against merge base)"
+git diff --stat "$merge_base" --
+untracked=$(git ls-files --others --exclude-standard)
+echo "== untracked files"
+printf '%s\n' "$untracked" | head -n 30
+untracked_count=$(printf '%s\n' "$untracked" | grep -c . || true)
+if [ "$untracked_count" -gt 30 ]; then
+  echo "UNTRACKED_MORE: $((untracked_count - 30)) more untracked files; list them all with git ls-files --others --exclude-standard"
+fi
+if git diff --quiet "$merge_base" -- && [ -z "$untracked" ]; then
+  echo "NOTHING_TO_REVIEW"
+  exit 0
+fi
+echo "NEXT: git diff $merge_base"
```

---

### Incident Patch 3: `7cb17c33` (2026-11-30)
**Commit Message**: /design-shotgun builds working versions on one page, picked with a one-line paste-back (GST-4436) (#4941)

Say "build working versions" (or `/design-shotgun live`) and
/design-shotgun builds 2 to 5 coded versions of one piece of UI behind a
small switcher bar, then gives you one URL.

You click through, press **Copy choice**, and paste back one line like
`share-menu-7k2m: V2 (use V3 header)`; the id is new each round, so
picks never collide with other questions.

Nothing to do as a reader: image mode is unchanged.

Co-authored-by: capy-ai[bot] <230910855+capy-ai[bot]@users.noreply.github.com>
Review-Finding: p1/specialist-batched#1 reader=testing
Review-Finding: p1/red-team#2 reader=red-team
Review-Finding: p2/outside-voice#1 reader=outside-voice
Review-Finding: p2/outside-voice#2 reader=outside-voice
Review-Finding: p2/outside-voice#3 reader=outside-voice
Review-Finding: p2/outside-voice#4 reader=outside-voice
Review-Finding: p2/outside-voice#5 reader=outside-voice
Review-Finding: p2/adversarial-native#2 reader=adversarial-native
Review-Finding: p2/adversarial-native#4 reader=adversarial-native
Review-Finding: p2/adversarial-native#5 reader=adversarial-native
Review-Finding: p2/ad

**File**: `README.md` (modified, +1/-1)
```diff
@@ -162,7 +162,7 @@ Each skill feeds into the next. `/office-hours` writes a design doc that `/plan-
 | `/build-check` | **Build Loop** | Run the repo's own checks (typecheck, lint, build) and the tests `/gstack-ship`'s pre-gate would pick for your change, fix what breaks, repeat until green, then hand off to `/gstack-ship`. Asks once before running repo commands; never calls a change green when no test covers it. |
 | `/design-review` | **Designer Who Codes** | Same audit as /plan-design-review, then fixes what it finds. Atomic commits, before/after screenshots. If you have impeccable installed, its engine runs first and every mechanical finding arrives tagged with its rule id. |
 | `/devex-review` | **DX Tester** | Live developer experience audit. Actually tests your onboarding: navigates docs, tries the getting started flow, times TTHW, triggers CLI errors the way an agent meets them (`gstack-error-capture`: no terminal, contained, redacted). Compares against `/plan-devex-review` scores — the boomerang that shows if your plan matched reality. |
-| `/design-shotgun` | **Design Explorer** | "Show me options." Generates 4-6 AI mockup variants, opens a comparison board in your browser, collects your feedback, and iterates. Taste memory learns what you like. Repeat until you love something, then hand it to `/design-html`. |
+| `/design-shotgun` | **Design Explorer** | "Show me options." Generates 4-6 AI mockup variants, opens a comparison board in your browser, collects your feedback, and iterates. Taste memory learns what you like. Repeat until you love something, then hand it to `/design-html`. Say "build working versions" (or `/design-shotgun live`) to get 2-5 coded versions of one piece of UI on one page instead: switch between them, copy one choice line back, and the winner moves into your real code. |
 | `/design-html` | **Design Engineer** | Turn a mockup into production HTML that actually works. Pretext computed layout: text reflows, heights adjust, layouts are dynamic. 30KB, zero deps. Detects React/Svelte/Vue. Smart API routing per design type (landing page vs dashboard vs form). One slop-gate pass through the impeccable engine when you have it. The output is shippable, not a demo. |
 | `/design-motion` | **Motion Designer** | Turn an approved mockup, a finalized page or a URL into a showcase loop. Rebuilds the exact frame, loads it from empty, gives each visual one story, records deterministic frames on a fake clock, and exports an MP4 for X, a website GIF and an 800×500 GIF once the seam, empty-beat, rest and overflow checks pass. Needs ffmpeg. |
 | `/qa` | **QA Lead** | Explore browser, API, CLI, job and webhook behavior. Reproduce bugs, write failing regressions, fix the cause and re-verify before committing. |
```

**File**: `changelog.d/garrytan-design-shotgun-live-variants.md` (added, +3/-0)
```diff
@@ -0,0 +1,3 @@
+**/design-shotgun can now build working versions of a piece of UI on one page, and you pick one by pasting back a single line.**
+
+Say "build working versions" (or run `/design-shotgun live`) and it builds two to five coded versions behind a small switcher bar: number keys or arrows switch between them, R replays, and **Copy choice** copies a line like `share-menu-7k2m: V2 (use V3 header)`. The id at the front is new for each round, so a pick can never be mistaken for the answer to a different question. After you pick, the winner moves into your real code, your project's checks run, and every scratch file is removed; if anything fails, nothing else changes and you get the exact undo command. When you can't open an image comparison board from your machine, you get the same one-page picker. Image mode itself is unchanged.
```

**File**: `design-shotgun/SKILL.md` (modified, +10/-1)
```diff
@@ -2,9 +2,10 @@
 name: design-shotgun
 preamble-tier: 2
 version: 1.0.0
-description: "Design shotgun: generate multiple AI design variants, open a comparison board, collect structured feedback, and iterate. Use for: explore design variants, show me design options. (gstack)"
+description: "Design shotgun: generate multiple AI design variants, open a comparison board, collect structured feedback, and iterate. Use for: explore design variants, build working versions. (gstack)"
 triggers:
   - explore design variants
+  - build working versions
   - show me design options
   - visual design brainstorm
 allowed-tools:
@@ -138,6 +139,7 @@ sections. Read a section in full before doing its step; do not work from memory.
 | When | Read this section |
 |------|-------------------|
 | writing variant concepts or design briefs (Step 3 onward) — the UX-principles doctrine governs every design direction | `sections/doctrine.md` |
+| live mode, or an image board the owner cannot open | `sections/live-variants.md` |
 
 ---
 
@@ -191,6 +193,11 @@ These are user files, not application source.
 > **STOP.** Before writing variant concepts or design briefs (Step 3 onward) — the UX-principles doctrine governs every design direction, Read `~/.claude/skills/gstack/design-shotgun/sections/doctrine.md` and execute it
 > in full. Do not work from memory — that section is the source of truth for this step.
 
+**Live mode:** "build working versions" or `/design-shotgun live` means coded variants on one page, not images; skip Steps 0-6.
+
+> **STOP.** Before live mode, or an image board the owner cannot open, Read `~/.claude/skills/gstack/design-shotgun/sections/live-variants.md` and execute it
+> in full. Do not work from memory — that section is the source of truth for this step.
+
 ## Step 0: Session Detection
 
 Check for prior design exploration sessions for this project:
@@ -619,6 +626,8 @@ else
 fi
 ```
 
+Owner can't open the board URL, or will paste: use live-variants' image-board page.
+
 ## Step 5: Feedback Confirmation
 
 After receiving feedback (via HTTP POST or AskUserQuestion fallback), output a clear
```

**File**: `design-shotgun/SKILL.md.tmpl` (modified, +7/-0)
```diff
@@ -9,6 +9,7 @@ description: |
   "visual brainstorm", or "I don't like how this looks". (gstack)
 triggers:
   - explore design variants
+  - build working versions
   - show me design options
   - visual design brainstorm
 allowed-tools:
@@ -57,6 +58,10 @@ visual brainstorming, not a review process.
 
 {{SECTION:doctrine}}
 
+**Live mode:** "build working versions" or `/design-shotgun live` means coded variants on one page, not images; skip Steps 0-6.
+
+{{SECTION:live-variants}}
+
 ## Step 0: Session Detection
 
 Check for prior design exploration sessions for this project:
@@ -266,6 +271,8 @@ sees what you're evolving from.
 
 {{DESIGN_SHOTGUN_LOOP}}
 
+Owner can't open the board URL, or will paste: use live-variants' image-board page.
+
 ## Step 5: Feedback Confirmation
 
 After receiving feedback (via HTTP POST or AskUserQuestion fallback), output a clear
```

**File**: `design-shotgun/assets/variant-switcher.js` (added, +313/-0)
```diff
@@ -0,0 +1,313 @@
+// gstack-variant-switcher: dev-only chrome for comparing working UI variants on one page.
+// Scratch file. /design-shotgun deletes it, and the route that loads it, on promote or abandon.
+// Zero dependencies. Usage (place the element after the variants it controls):
+//   <section data-variant="V1" data-variant-name="Popover">...</section>
+//   <section data-variant="V2" data-variant-name="Sheet">...</section>
+//   <gstack-variant-switcher choice-id="share-menu-7k2m"></gstack-variant-switcher>
+// Attributes: choice-id (required for picking), placement="top", param (URL key, default
+// "variant"), item-attr (default "data-variant"), picker="off" (no pick bar), blind.
+// Copied line: "<choice-id>: V2 (note)", or "<choice-id>: 1:V2 2:V1" with data-slot groups.
+(() => {
+  const TAG = 'gstack-variant-switcher';
+  if (typeof customElements === 'undefined' || customElements.get(TAG)) return;
+  const ID_RE = /^[A-Za-z0-9_-]{1,24}$/;
+  const CHOICE_RE = /^[a-z0-9]+(?:-[a-z0-9]+)*-[a-z0-9]{4}$/;
+  const COMPOSITE = '[role=listbox],[role=menu],[role=menubar],[role=tablist],[role=radiogroup],[role=grid],[role=tree],[role=treegrid],[role=slider],[role=spinbutton],[role=combobox],[role=toolbar],input[type=radio],input[type=range],audio[controls],video[controls]';
+  const NOT_TEXT = /^(button|submit|reset|checkbox|radio|range|color|file|image)$/i;
+  const CSS = ':host{all:initial;display:block}' +
+    '*{box-sizing:border-box}' +
+    '.bar{position:fixed;left:0;right:0;bottom:0;z-index:2147483647;max-height:50vh;overflow:auto;padding:8px;background:#fafafa;color:#18181b;border-top:1px solid #d4d4d8;font:14px/1.4 system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;text-align:left}' +
+    ':host([placement=top]) .bar{top:0;bottom:auto;border-top:0;border-bottom:1px solid #d4d4d8}' +
+    '.row{display:flex;flex-wrap:wrap;align-items:center;gap:6px;max-width:100%}.row+.row{margin-top:6px}' +
+    '.group{display:flex;flex-wrap:wrap;gap:6px;min-width:0}' +
+    'button,input{font:inherit;color:inherit;min-height:44px;border-radius:8px;border:1px solid #a1a1aa;background:#fff;margin:0}' +
+    'button{min-width:44px;padding:0 12px;cursor:pointer;max-width:100%;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}' +
+    'button[aria-pressed=true]{background:#18181b;color:#fff;border-color:#18181b}' +
+    'button:disabled{opacity:.45;cursor:not-allowed}' +
+    'input{padding:0 10px;min-width:0}.note{flex:1 1 10em}.line{flex:2 1 14em;background:#f4f4f5;font-family:ui-monospace,SFMono-Regular,Menlo,monospace}' +
+    ':focus-visible{outline:3px solid #2563eb;outline-offset:2px}' +
+    '.hint,.status{margin:6px 0 0;font-size:12px;color:#52525b}.status:empty{display:none}.err{color:#b91c1c}' +
+    '.flash{animation:gvs-flash .4s ease-out}' +
+    '@keyframes gvs-flash{from{box-shadow:0 0 0 6px rgba(37,99,235,.45)}to{box-shadow:0 0 0 0 rgba(37,99,235,0)}}' +
+    '@media (prefers-reduced-motion:reduce){.flash{animation:none}}';
+
+  function isTyping(t) {
+    if (!t || t.nodeType !== 1) return false;
+    if (t.isContentEditable || t.tagName === 'TEXTAREA' || t.tagName === 'SELECT') return true;
+    return t.tagName === 'INPUT' && !NOT_TEXT.test(t.type || 'text');
+  }
+  function cleanNote(s) {
+    return String(s || '').replace(/[\r\n()]+/g, ' ').replace(/\s+/g, ' ').trim().slice(0, 120);
+  }
+  function el(tag, attrs, text) {
+    const n = document.createElement(tag);
+    for (const k in attrs || {}) n.setAttribute(k, attrs[k]);
+    if (text != null) n.textContent = text;
+    return n;
+  }
+
+  class VariantSwitcher extends HTMLElement {
+    connectedCallback() {
+      if (!this._root) {
+        this._root = this.attachShadow({ mode: 'open' });
+        this._painted = false;
+        this._display = new WeakMap();
+        const style = el('style'); style.textContent = CSS;
+        this._bar = el('div', { class: 'bar', part: 'bar', role: 'region', 'aria-label': 'Design variants' });
+        this._root.append(style, this._bar);
+        this._onKey = (e) => this._key(e);
+        const ready = () => { this._init(); this._watch(); requestAnimationFrame(() => requestAnimationFrame(() => { this._painted = true; })); };
+        if (document.querySelector('[' + this._attr() + ']')) ready(); else requestAnimationFrame(ready);
+        if (typeof ResizeObserver !== 'undefined') this._ro = new ResizeObserver(() => this._fit());
+      }
+      document.addEventListener('keydown', this._onKey);
+      if (this._ro) this._ro.observe(this._bar);
+    }
+    disconnectedCallback() {
+      document.removeEventListener('keydown', this._onKey);
+      if (this._ro) this._ro.disconnect();
+      if (this._mo) { this._mo.disconnect(); this._mo = null; }
+    }
+    _fit() {
+      const h = this._bar.offsetHeight + 'px';
+      if (this.getAttribute('placement') === 'top') { this.style.height = '0px'; document.body.style.setProperty('padding-top', h); } else this.style.height = h;
+
```

**File**: `design-shotgun/sections/live-variants.md` (added, +165/-0)
```diff
@@ -0,0 +1,165 @@
+<!-- AUTO-GENERATED from live-variants.md.tmpl — do not edit directly -->
+<!-- Regenerate: bun run gen:skill-docs -->
+## Live mode: working versions on one page
+
+Live mode builds 2 to 5 working, coded versions of one piece of UI, puts them on one page
+behind gstack's variant switcher, and gives the owner one URL. They click through the
+versions, click **Copy choice**, and paste back one line such as
+`share-menu-7k2m: V2 (use V3 header)`. The first part of that line is a choice id
+made for this round, so a pick never collides with another question, round or agent
+(bare letters like `A` or `A1 B1 C1` do). Image mode stays as it is; the last part of
+this section gives image boards the same paste-back page.
+
+### 1. Scope and recon
+
+Work on one piece (a share menu, a settings dialog, one row), never a whole page. Before
+building, note in a few lines: the stack and dev server command, the design tokens
+(DESIGN.md, theme files, CSS variables), the product's personality, and where the piece
+will live (route, parent component, real data source). Read taste memory as Step 2 does
+(the only step before 6 live mode keeps); it and DESIGN.md constrain every version unless
+the user says otherwise.
+
+### 2. Name the versions and mint the choice id
+
+Default 3 versions (2 to 5). Give each an id `V1`..`V5`, a plain name, and one distinct
+axis (interaction model, structure or density: a popover vs a sheet vs an inline panel),
+never only a color or copy change. Show the list, then mint the choice id once per round:
+
+```bash
+SLUG=$(~/.claude/skills/gstack/bin/gstack-slug --get SLUG 2>/dev/null)
+GSTACK_STATE_ROOT=$(~/.claude/skills/gstack/bin/gstack-paths --get GSTACK_STATE_ROOT); : "${GSTACK_STATE_ROOT:?gstack-paths failed; reinstall with ./setup or /gstack-upgrade}"
+_PIECE="<screen-name>"
+_CHOICE_ID="$_PIECE-$(LC_ALL=C tr -dc 'a-z0-9' </dev/urandom | head -c4)"
+_DESIGN_DIR="$GSTACK_STATE_ROOT/projects/$SLUG/designs/$_CHOICE_ID"
+mkdir -p "$_DESIGN_DIR"
+echo "CHOICE_ID: $_CHOICE_ID"; echo "DESIGN_DIR: $_DESIGN_DIR"
+```
+
+`<screen-name>` is a short lowercase kebab name for the piece (`share-menu`); the id adds 4 random
+characters (`share-menu-7k2m`). Every new round (a hybrid, a redo) mints a new id.
+
+### 3. Build every version for real
+
+- **Where:** an app with a dev server gets one scratch route at `/__gstack_variants/<choice-id>`,
+  its files in one `__gstack_variants/<choice-id>/` folder in the app source, registered
+  only when the dev server runs (`import.meta.env.DEV`, a `NODE_ENV !== 'production'`
+  guard, or the framework's dev-only route). No app, or a static site: one standalone HTML
+  file at `$_DESIGN_DIR/variants.html`, outside the repo.
+- **Baseline first:** before creating anything, run the cleanup check below once with
+  `_SAVE_BASELINE=1`. It saves the files that already match (a vendored gstack, gstack's own
+  repo) so the final check reports only what this round added.
+- **Switcher:** copy `assets/variant-switcher.js` (beside `sections/` in the installed
+  design-shotgun skill directory) into the scratch folder unchanged, or inline it in the
+  HTML file. Its header names it, so the cleanup check finds every copy.
+- **Markup:** wrap each version in an element with `data-variant="V2"` and
+  `data-variant-name="Sheet"` in V1..Vn order, then place
+  `<gstack-variant-switcher choice-id="<choice-id>"></gstack-variant-switcher>` after them.
+  Order and labels stay fixed (never shuffled); add `blind` only when the user asks for a
+  blind eval, and then use random ids (`k3x9`) with no `data-variant-name`, since the URL
+  and the copied line carry the ids. Comparing several parts at once (header and body)? Give each group
+  `data-slot="1"`, `"2"`, ...; the copied line becomes `<choice-id>: 1:V2 2:V1`.
+  Options: `placement="top"`, `param` (URL key, default `variant`).
+- **Content:** every version fully works (open, close, keyboard, focus, states) with
+  realistic content in the real data shape, built from the project's own components and
+  tokens.
+- Record what you created in `$_DESIGN_DIR/live.json` with the Write tool: `choice_id`,
+  `url`, `scratch` (every file and folder you created for the versions, never `$_DESIGN_DIR`,
+  which keeps the screenshots and backups) and `registration` (each line you added to a
+  real file: the file and the line's exact text). Promote and Abandon delete exactly this list.
+
+### 4. Check it in a browser
+
+Open the page (Aside, or `$B` when Aside is not ready). For each version: it renders,
+the console has no errors, and its number key shows it. Save one screenshot per version
+to `$_DESIGN_DIR/V<n>.png` and Read each. Fix anything broken before the owner sees it.
+
+### 5. Send one URL, then stop
+
+One URL holds every version: the scratch route on the dev server, or the HTML file. When
+the owner is not at this machine (a cloud agent or remote session; on Capy
+`GSTACK_CAPY=1`), publish it the way the 
```

**File**: `design-shotgun/sections/live-variants.md.tmpl` (added, +163/-0)
```diff
@@ -0,0 +1,163 @@
+## Live mode: working versions on one page
+
+Live mode builds 2 to 5 working, coded versions of one piece of UI, puts them on one page
+behind gstack's variant switcher, and gives the owner one URL. They click through the
+versions, click **Copy choice**, and paste back one line such as
+`share-menu-7k2m: V2 (use V3 header)`. The first part of that line is a choice id
+made for this round, so a pick never collides with another question, round or agent
+(bare letters like `A` or `A1 B1 C1` do). Image mode stays as it is; the last part of
+this section gives image boards the same paste-back page.
+
+### 1. Scope and recon
+
+Work on one piece (a share menu, a settings dialog, one row), never a whole page. Before
+building, note in a few lines: the stack and dev server command, the design tokens
+(DESIGN.md, theme files, CSS variables), the product's personality, and where the piece
+will live (route, parent component, real data source). Read taste memory as Step 2 does
+(the only step before 6 live mode keeps); it and DESIGN.md constrain every version unless
+the user says otherwise.
+
+### 2. Name the versions and mint the choice id
+
+Default 3 versions (2 to 5). Give each an id `V1`..`V5`, a plain name, and one distinct
+axis (interaction model, structure or density: a popover vs a sheet vs an inline panel),
+never only a color or copy change. Show the list, then mint the choice id once per round:
+
+```bash
+SLUG=$(~/.claude/skills/gstack/bin/gstack-slug --get SLUG 2>/dev/null)
+GSTACK_STATE_ROOT=$(~/.claude/skills/gstack/bin/gstack-paths --get GSTACK_STATE_ROOT); : "${GSTACK_STATE_ROOT:?gstack-paths failed; reinstall with ./setup or /gstack-upgrade}"
+_PIECE="<screen-name>"
+_CHOICE_ID="$_PIECE-$(LC_ALL=C tr -dc 'a-z0-9' </dev/urandom | head -c4)"
+_DESIGN_DIR="$GSTACK_STATE_ROOT/projects/$SLUG/designs/$_CHOICE_ID"
+mkdir -p "$_DESIGN_DIR"
+echo "CHOICE_ID: $_CHOICE_ID"; echo "DESIGN_DIR: $_DESIGN_DIR"
+```
+
+`<screen-name>` is a short lowercase kebab name for the piece (`share-menu`); the id adds 4 random
+characters (`share-menu-7k2m`). Every new round (a hybrid, a redo) mints a new id.
+
+### 3. Build every version for real
+
+- **Where:** an app with a dev server gets one scratch route at `/__gstack_variants/<choice-id>`,
+  its files in one `__gstack_variants/<choice-id>/` folder in the app source, registered
+  only when the dev server runs (`import.meta.env.DEV`, a `NODE_ENV !== 'production'`
+  guard, or the framework's dev-only route). No app, or a static site: one standalone HTML
+  file at `$_DESIGN_DIR/variants.html`, outside the repo.
+- **Baseline first:** before creating anything, run the cleanup check below once with
+  `_SAVE_BASELINE=1`. It saves the files that already match (a vendored gstack, gstack's own
+  repo) so the final check reports only what this round added.
+- **Switcher:** copy `assets/variant-switcher.js` (beside `sections/` in the installed
+  design-shotgun skill directory) into the scratch folder unchanged, or inline it in the
+  HTML file. Its header names it, so the cleanup check finds every copy.
+- **Markup:** wrap each version in an element with `data-variant="V2"` and
+  `data-variant-name="Sheet"` in V1..Vn order, then place
+  `<gstack-variant-switcher choice-id="<choice-id>"></gstack-variant-switcher>` after them.
+  Order and labels stay fixed (never shuffled); add `blind` only when the user asks for a
+  blind eval, and then use random ids (`k3x9`) with no `data-variant-name`, since the URL
+  and the copied line carry the ids. Comparing several parts at once (header and body)? Give each group
+  `data-slot="1"`, `"2"`, ...; the copied line becomes `<choice-id>: 1:V2 2:V1`.
+  Options: `placement="top"`, `param` (URL key, default `variant`).
+- **Content:** every version fully works (open, close, keyboard, focus, states) with
+  realistic content in the real data shape, built from the project's own components and
+  tokens.
+- Record what you created in `$_DESIGN_DIR/live.json` with the Write tool: `choice_id`,
+  `url`, `scratch` (every file and folder you created for the versions, never `$_DESIGN_DIR`,
+  which keeps the screenshots and backups) and `registration` (each line you added to a
+  real file: the file and the line's exact text). Promote and Abandon delete exactly this list.
+
+### 4. Check it in a browser
+
+Open the page (Aside, or `$B` when Aside is not ready). For each version: it renders,
+the console has no errors, and its number key shows it. Save one screenshot per version
+to `$_DESIGN_DIR/V<n>.png` and Read each. Fix anything broken before the owner sees it.
+
+### 5. Send one URL, then stop
+
+One URL holds every version: the scratch route on the dev server, or the HTML file. When
+the owner is not at this machine (a cloud agent or remote session; on Capy
+`GSTACK_CAPY=1`), publish it the way the host shares previews (a published port, or the
+self-contained HTML file shared as a link) and open that link once yours
```

**File**: `design-shotgun/sections/manifest.json` (modified, +6/-0)
```diff
@@ -9,6 +9,12 @@
       "file": "doctrine.md",
       "title": "UX principles doctrine (how users actually behave)",
       "trigger": "writing variant concepts or design briefs (Step 3 onward) — the UX-principles doctrine governs every design direction"
+    },
+    {
+      "id": "live-variants",
+      "file": "live-variants.md",
+      "title": "Live mode: working versions on one page, picked with a choice-id line",
+      "trigger": "live mode, or an image board the owner cannot open"
     }
   ]
 }
```

#### Recent Merged Pull Requests:
- **PR #4957** (2026-12-01): List the skills gstack deleted and show each skill's test evidence (GST-4543) (@garrytan)
- **PR #4953** (2026-12-01): Factory scorecard can report the share of merged PRs that only changed your own tooling (GST-4523) (@garrytan)
- **PR #4951** (2026-12-01): Rewrite the README as a short front door with measured results (@garrytan)
- **PR #4950** (2026-12-01): v1.106.0.0 release (@garrytan)
- **PR #4948** (2026-12-01): Design motion animates app components, and design review checks a branch's motion (GST-4445) (@garrytan)
- **PR #4947** (2026-11-30): Secrets check accepts vendored files pinned by their exact bytes, and pattern rules can list several patterns (GST-4446) (@garrytan)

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

## X. The targeted money and security review survives a main merge that only adds main

**RULE**:
When implementing operations in `bin/gstack-ship-receipt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in garrytan/gstack. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `80fc4fdc`: The targeted money and security review survives a main merge that only adds main's entries to the branch's lines (GBRA-108). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `bin/gstack-ship-receipt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { baseMovedSince, carryExcludeBinds, deeper, depthBelow, exceptionProblems, parseReviewTargeted, plainDocsSince, platformReceiptDepth, ruledChangeSince, receiptExclude, receiptExcludeFallback, receiptReviewAtHead, receiptTargetedAtHead, targetedClassesSince, writeExcludeBinds } from '../lib/ship-receipt-depth';
  commit the reader read (head) is not an ancestor or a change since it carries a targeted class (gate scan included). A path only a
  base merge moved since the read carries: the PR's hunks there are the read ones, or the merge spliced base tokens into them and the
  path is an output the --pregate regen check proved or --context-reviewed <record.json> (finish's clean scoped-review record for
  HEAD's tree) covers it (GBRA-108). write and carry
  const contextReviewed = flag(rest, '--context-reviewed');
  const scoped = contextReviewed === undefined ? undefined : readScopedReview(contextReviewed, { tree: product.head_tree ?? 'unreadable' }, []);
  if (scoped && !scoped.ok) { process.stderr.write(resultLine('gstack-ship-receipt write', 'RECEIPT_INVALID', `--context-reviewed: ${scoped.message}; nothing written`) + '\n'); return EXIT.fail; }
  const moved = new Map<stri
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import { carryExcludeBinds, deeper, depthBelow, exceptionProblems, parseReviewTargeted, plainDocsSince, platformReceiptDepth, ruledChangeSince, receiptExclude, receiptExcludeFallback, receiptReviewAtHead, receiptTargetedAtHead, targetedClassesSince, writeExcludeBinds } from '../lib/ship-receipt-depth';
  commit the reader read (head) is not an ancestor or a change since it carries a targeted class (gate scan included). write and carry
    try { targeted = parseReviewTargeted(jsonArg(flag(rest, '--review-targeted')), product.product_patch_id ?? 'none', read => reviewedProduct(repoRoot, base, read, pregateFile).product_patch_id, read => targetedClassesSince(repoRoot, read, headSha ?? head, base, review.exclude.state === 'active' ? review.exclude.excluded : undefined), read => plainDocsSince(repoRoot, read, headSha ?? head, base), read => spawnSync('git', ['merge-base', '--is-ancestor', read, headSha ?? head], { cwd: repoRoot, timeout: 30_000 }).status === 0, read => ruledChangeSince(repoRoot, read, headSha ?? head, base)); } catch (e: any) { targeted = { ok: false, message: `--review-targeted: ${e.message}` }; }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `80fc4fdc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

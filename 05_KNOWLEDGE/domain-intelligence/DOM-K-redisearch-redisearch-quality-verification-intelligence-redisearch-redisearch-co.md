# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: RediSearch/RediSearch Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "RediSearch/RediSearch",
  "source_url": "https://github.com/RediSearch/RediSearch",
  "source_version": "ccb1c859",
  "license": "NOASSERTION",
  "timestamp": "2026-12-03T21:22:38.401Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-redisearch-redisearch",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [RediSearch/RediSearch](https://github.com/RediSearch/RediSearch) (Revision: `ccb1c859`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-03T21:22:38.401Z`  
> **Learning ID**: `learn-github-redisearch-redisearch`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from RediSearch/RediSearch:

# Forensic Learning Record (Deep Inspection): RediSearch/RediSearch

> **Canonical Artifact**: `07_PROJECT_LEARNING/redisearch-redisearch-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/RediSearch/RediSearch](https://github.com/RediSearch/RediSearch))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T21:22:36.632Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RediSearch/RediSearch`
- **Description**: A query and indexing engine for Redis, providing secondary indexing, full-text search, vector similarity search and aggregations.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 6246 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `.amp/plugins/rust-port/core/checks.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/**
 * Running a stage's checks: each command in its own process group, its output in a log, and a
 * problem when it exits non-zero or its profile judge rejects its log.
 */
import { execa } from 'execa';
import { readFile, writeFile } from 'node:fs/promises';
import { join } from 'node:path';
import { stripVTControlCharacters } from 'node:util';
import type { Plan } from './plan.ts';
import type { Judge, Vcs } from './ports.ts';

export const ENV = { GIT_EDITOR: 'true', GIT_TERMINAL_PROMPT: '0', NO_COLOR: '1' };

export interface Check {
  kind: string;
  command: string;
}

export interface CheckResult extends Check {
  exitCode: number | null;
  /** Milliseconds since the epoch. */
  started: number;
  ms: number;
  log: string;
  /** Why the check failed: its exit code, or what its log shows. */
  problem?: string;
  /** Markdown saved with the candidate's evidence and included in its PR. */
  report?: string;
  /**
   * The statistic a benchmark judge gates on, per benchmark, lower meaning faster; what a
   * performance claim is measured by.
   */
  measurements?: Record<string, number>;
}

/** Where checks and trials run: the checkout, a directory for their logs, and the claim's signal and environment. */
export interface CheckEnv {
  root: string;
  dir: string;
  vcs: Vcs;
  signal: AbortSignal;
  vars: Record<string, string>;
  /** The plan the checks run under, as the judges read it. */
  plan: Plan<any>;
  judges: Record<string, Judge<any>>;
  debug: (message: string) => void;
}

export const readLog = async (path: string) =>
  stripVTControlCharacters(await readFile(path, 'utf8').catch(() => ''));

/**
 * Runs each group serially, because builds share the cargo lock. Reports the whole failing group
 * before stopping, so cheap failures are fixed together before expensive checks run.
 */
export async function runChecks(run: CheckEnv, groups: Check[][]): Promise<CheckResult[]> {
  const results: CheckResult[] = [];
  const { root, plan } = run;
  for (const group of groups) {
    let failed = false;
    for (const check of group) {
      const log = join(run.dir, `check-${results.length}-${check.kind}.log`);
      const started = Date.now();
      const exitCode = run.signal.aborted ? null : await execute(run, check.command, log);
      const result: CheckResult = { ...check, exitCode, started, ms: Date.now() - started, log };
      const verdict =
        exitCode === null
          ? { problem: 'timed out' }
          : exitCode !== 0
            ? { problem: `exited ${exitCode}` }
            : await run.judges[check.kind]?.({
                check: result,
                log: await readLog(log),
                root,
                plan,
              });
      Object.assign(result, verdict);
      run.debug(
        `check \`${check.command}\` ${result.problem ?? 'passed'} in ${result.ms}ms: ${log}`,
      );
      results.push(result);
      failed ||= !!result.problem;
    }
    if (failed) break;
  }
  return results;
}

async function execute(run: CheckEnv, command: string, log: string) {
  // Both streams append to one log, so their output interleaves as it happened.
  await writeFile(log, '');
  // A process group of its own, so aborting also kills the redis-servers and compilers it starts.
  const child = execa('bash', ['-o', 'pipefail', '-c', command], {
    cwd: run.root,
    env: { ...ENV, ...run.vars },
    detached: true,
    reject: false,
    stdin: 'ignore',
    stdout: { file: log, append: true },
    stderr: { file: log, append: true },
  });
  const kill = () => {
    try {
      process.kill(-child.pid!, 'SIGKILL');
    } catch {}
  };
  run.signal.addEventListener('abort', kill, { once: true });
  // An abort before the listener existed would otherwise leave the check running.
  if (run.signal.aborted) kill();
  const { exitCode } = await child;
  run.signal.removeEventListener('abort', kill);
  return run.signal.aborted ? null : (exitCode ?? null);
}

/**
 * Whether checks' logs show the test `name` ran: a line naming it, module path included, that
 * does not report it ignored or skipped. Another check may still skip it, say under Miri.
 */
export function testRan(logs: string, name: string): boolean {
  const named = new RegExp(`(?<!\\w)${name.replace(/[.*+?^${}()|[\]\\]/g, '\\$&')}(?!\\w)`);
  return logs
    .split('\n')
    .some((line) => named.test(line) && !/\b(ignored|skip(ped)?)\b/i.test(line));
}

```

### Core Architecture Module: `.amp/plugins/rust-port/core/confirm.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/**
 * Confirming reviewer proposals by trying them: a proposal blocks only when its failing test
 * fails, its deletion keeps every test passing, or it cites a repository rule.
 */
import { readFile } from 'node:fs/promises';
import { join } from 'node:path';
import { readLog, runChecks, type Check, type CheckResult, type CheckEnv } from './checks.ts';
import { parseDiff } from './diff.ts';
import { hash, type NewFinding, type Repro } from './job.ts';
import type { Profile, Stage } from './ports.ts';
import { resolveLocation, checkRefs } from './refs.ts';
import { runnerList, type Proposal, type Review } from './review.ts';

/** Deletions tried per assessment; each runs the stage's test checks. */
const MAX_DELETIONS = 3;

type Rules = Pick<
  Profile,
  'classify' | 'stripTests' | 'disabledTestPattern' | 'testRunners' | 'isTestCommand'
>;

/** The finding a checked proposal becomes; `verdict` says what the plugin confirmed. */
export function toFinding(
  r: Review,
  p: Proposal,
  o: {
    stage: Stage;
    candidate: string;
    blocking: boolean;
    verdict: string;
    proof?: string;
    repro?: Repro;
    deletion?: string;
    link?: string;
  },
): NewFinding {
  return {
    // Identical findings from several reviewers share a key, so they merge into one.
    key: `review:${hash(o.stage, o.candidate, p.location, p.scenario, p.correction)}`,
    source: 'review',
    stage: o.stage,
    revision: o.candidate,
    blocking: o.blocking,
    title: `${r.label} · ${p.location}`,
    body: [`Problem: ${p.scenario}`, `Fix: ${p.correction}`, `Evidence: ${o.verdict}`, o.proof]
      .filter(Boolean)
      .join('\n'),
    repro: o.repro,
    deletion: o.deletion,
    reviewer: { label: r.label, thread: r.thread },
    links: o.link ? [o.link] : [],
  };
}

/** What trying a reviewer's patch showed, and what the plugin ran, for the worker to reuse. */
interface Trial {
  confirmed: boolean;
  outcome: string;
  proof?: string;
}
const no = (outcome: string): Trial => ({ confirmed: false, outcome });

/** Applies a patch, runs `checks` with it, and takes it out again; a string if it does not apply. */
export async function withPatch(
  run: CheckEnv,
  patch: string,
  checks: Check[][],
): Promise<CheckResult[] | string> {
  const text = patch.endsWith('\n') ? patch : `${patch}\n`;
  if (!(await run.vcs.applyPatch(text))) return 'its patch does not apply';
  try {
    return await runChecks(run, checks);
  } finally {
    if (!(await run.vcs.applyPatch(text, { reverse: true })))
      throw new Error('A reviewer patch could not be taken out again');
  }
}

/** Runs a reproduction's command, with its test patched in unless the candidate already has it. */
export async function runReproduction(run: CheckEnv, repro: Repro, kind: string) {
  const check = [{ kind, command: repro.command }];
  // Present only verbatim: a weakened test of the same name must not stand in for it.
  const added = parseDiff(repro.patch).find((f) => f.path === repro.path)?.added ?? [];
  const text = await readFile(join(run.root, repro.path), 'utf8').catch(() => undefined);
  const present = text !== undefined && added.length > 0 && added.every((l) => text.includes(l));
  return present
    ? (await runChecks(run, [check]))[0]
    : withPatch(run, repro.patch, [check]).then((r) => (typeof r === 'string' ? r : r[0]));
}

/**
 * Confirms a finding by its failing test: one test runner whose command passes without the test
 * and fails with it, naming it. Anything else may be the patch failing to compile or an unrelated
 * test.
 */
async function confirmReproduction(
  run: CheckEnv,
  rules: Rules,
  repro: Repro,
  n: number,
): Promise<Trial> {
  const files = parseDiff(repro.patch).map((f) => f.path);
  if (!files.includes(repro.path) || files.some((f) => rules.classify(f) !== 'test'))
    return no(`its patch must add ${repro.path} and touch only test sources`);
  if (!rules.isTestCommand(repro.command))
    return no(`its command must be one of ${runnerList(rules)}`);
  const [before] = await runChecks(run, [[{ kind: `repro-${n}-before`, command: repro.command }]]);
  if (before.exitCode !== 0) return no(`its command fails without the test (${before.log})`);
  const after = await runReproduction(run, repro, `repro-${n}`);
  if (typeof after === 'string') return no(after);
  if (after.exitCode === null) return no('its command timed out');
  if (after.exitCode === 0) return no('its test passes');
  if (!(await readLog(after.log)).includes(repro.test))
    return no(`its command fails, but its log never names ${repro.test}`);
  return {
    confirmed: true,
    outcome: `reproduced: \`${repro.command}\` exits ${after.exitCode} (${after.log})`,
    proof: `Reproduction (${repro.command}):\n${repro.patch}`,
  };
}

/**
 * Whether a deletion removes or disables tests, which proves nothing: a test file, an added line
 * that switches a test off, or a line of a source that appears only inside its tests. `read`
 * gives the candidate's text of a file.
 */
export async function deletesTests(
  rules: Pick<Rules, 'classify' | 'stripTests' | 'disabledTestPattern'>,
  patch: string,
  read: (path: string) => Promise<string>,
) {
  for (const f of parseDiff(patch)) {
    if (rules.classify(f.path) === 'test' || f.added.some((l) => rules.disabledTestPattern.test(l)))
      return true;
    const text = await read(f.path).catch(() => '');
    const production = rules.stripTests?.(f.path, text) ?? text;
    if (f.removed.some((line) => line.trim() && text.includes(line) && !production.includes(line)))
      return true;
  }
  return false;
}

/** Confirms that code is not needed: every test check passes without it. */
async function confirmDeletion(
  run: CheckEnv,
  rules: Rules,
  patch: string,
  tests: Check[],
  n: number,
): Promise<Trial> {
  const net = parseDiff(patch).reduce((sum, f) => sum + f.removed.length - f.added.length, 0);
  const read = (path: string) => readFile(join(run.root, path), 'utf8');
  if (net <= 0 || (await deletesTests(rules, patch, read)))
    return no('its patch must remove more than it adds, outside tests');
  const checks = tests.map((c) => ({ ...c, kind: `${c.kind}-deletion-${n}` }));
  const results = await withPatch(run, patch, [checks]);
  if (typeof results === 'string') return no(results);
  const failed = results.find((r) => r.problem);
  if (failed) return no(`\`${failed.command}\` fails without it`);
  return {
    confirmed: true,
    outcome: `every test check passes without it (−${net} lines)`,
    proof: `Deletion:\n${patch}`,
  };
}

/**
 * The proposals of `r` with a location and a scenario whose references hold, and that cite
 * something unless they may be `uncited`; the rest are dropped.
 */
async function heldProposals(
  root: string,
  r: Review,
  debug: (message: string) => void,
  refs: 'cited' | 'uncited',
): Promise<Proposal[]> {
  const held = [];
  for (const p of r.proposals) {
    const problems = !(typeof p.location === 'string' && p.location && p.scenario)
      ? ['it has no location or scenario']
      : refs === 'cited' && !p.refs.length
        ? ['it cites nothing']
        : await checkRefs(root, p.refs);
    if (problems.length) debug(`${r.label}: dropped ${p.location}: ${problems.join('; ')}`);
    else held.push(p);
  }
  return held;
}

/**
 * Turns proposals into findings. Those whose references do not hold are dropped; the rest block
 * only if their test fails, their deletion keeps the tests passing, or they cite a rule. Proposals
 * resolving to one line are one finding, and a confirmed one replaces a suggestion there.
 */
export async function confirmProposals(
  run: CheckEnv,
  rules: Rules,
  reviews: Review[],
  o: { stage: Stage; candidate: string; tests: Check[]; link: (thread: string) => string },
): Promise<NewFinding[]> {
  const findings: NewFinding[] = [];
  const kept = new Map<string, number>();
  let n = 0;
  let deletions = 0;
  for (const r of reviews)
    for (const p of await heldProposals(run.root, r, run.debug, 'cited')) {
      const id = await resolveLocation(run.root, p.location);
      const earlier = kept.get(id);
      if (earlier !== undefined && findings[earlier].blocking) continue;
      let result: Trial | undefined;
      if (p.repro) result = await confirmReproduction(run, rules, p.repro, ++n);
      else if (p.deletion && deletions++ < MAX_DELETIONS)
        result = await confirmDeletion(run, rules, p.deletion.patch, o.tests, ++n);
      const rule = p.refs.find((ref) => rules.classify(ref.path) === 'rule');
      const blocking = !!result?.confirmed || !!rule;
      const verdict = result?.confirmed
        ? result.outcome
        : rule
          ? `breaks the rule at ${rule.path}${rule.line ? `:${rule.line}` : ''}`
          : `unconfirmed${result ? `, ${result.outcome}` : ''}`;
      const finding = toFinding(r, p, {
        ...{ stage: o.stage, candidate: o.candidate, blocking, verdict },
        proof: result?.confirmed ? result.proof : undefined,
        repro: result?.confirmed ? p.repro : undefined,
        deletion: result?.confirmed && !p.repro ? p.deletion?.patch : undefined,
        link: r.thread && o.link(r.thread),
      });
      if (earlier === undefined) kept.set(id, findings.push(finding) - 1);
      else if (blocking) findings[earlier] = finding;
    }
  return findings;
}

/**
 * Whether keeping code is faster than deleting it: every measurement with it below every one
 * without, or the reverse. Overlapping measurements are inconclusive, however their means fall.
 */
export function performanceVerdict(
  kept: number[],
  removed: number[],
): 'faster' | 'slower' | 'inconclusive' {
  if (Math.max(...kept) < Math.min(...removed)) return 'fa
```

### Core Architecture Module: `.amp/plugins/rust-port/core/diff.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/**
 * What a change is: the files of a diff, the lines each adds and removes, and the measures the
 * gates take of them.
 */
import { hash } from './job.ts';
import type { Profile } from './ports.ts';

const GIT_FILE = 'diff --git ';
const SIZE_NOTES = {
  M: 'Every line costs a reviewer attention; before claiming again, delete what the port does not need.',
  L: 'Reviewers will push back on a stage this big. Stop adding: cut first, and question every file the stage touches.',
  XL: 'Too large to review: the stage cannot be admitted until it adds at most 1000 lines.',
};

export interface FileChange {
  path: string;
  added: string[];
  removed: string[];
  /** The file before and after, where the caller read them. */
  texts?: [before: string | undefined, after: string | undefined];
}

/**
 * The files a unified diff changes, with the lines it adds and removes in each. A file starts at
 * its `---`/`+++` pair; hunk line counts are ignored, because a model's are often wrong. Where the
 * diff has `diff --git` lines, a file starts at its own, so one without hunks, binary or empty,
 * still counts, and a `---`/`+++` pair is a header only before the file's first hunk, so hunk
 * content that looks like one is not one.
 */
export function parseDiff(diff: string): FileChange[] {
  const files: FileChange[] = [];
  const lines = diff.split('\n');
  const fromGit = lines.some((line) => line.startsWith(GIT_FILE));
  const clean = (path: string) => path.replace(/^[ab]\//, '');
  const start = (path: string) => files.push({ path: clean(path), added: [], removed: [] });
  let inHeader = false;
  for (let i = 0; i < lines.length; i++) {
    const line = lines[i];
    const file = files.at(-1);
    const mayBeHeader = !fromGit || inHeader;
    if (fromGit && line.startsWith(GIT_FILE)) {
      // Both sides name the same path, `a/<path> b/<path>`, unless the file was renamed, when a
      // `rename to` or `+++` line below names it.
      const sides = line.slice(GIT_FILE.length);
      start(sides.slice(0, (sides.length - 1) / 2));
      inHeader = true;
    } else if (inHeader && line.startsWith('rename to ')) {
      file!.path = line.slice('rename to '.length);
    } else if (mayBeHeader && line.startsWith('--- ') && lines[i + 1]?.startsWith('+++ ')) {
      const [from, to] = [line, lines[++i]].map((l) => l.slice(4).split('\t')[0].trim());
      const path = to === '/dev/null' ? from : to;
      if (fromGit) file!.path = clean(path);
      else start(path);
    } else if (line.startsWith('@@')) inHeader = false;
    else if (file && !inHeader && line[0] === '+') file.added.push(line.slice(1));
    else if (file && !inHeader && line[0] === '-') file.removed.push(line.slice(1));
  }
  return files;
}

/** Equal for the same change rebased: line numbers and blob IDs aside, whitespace kept. */
export const patchId = (diff: string) =>
  hash(diff.split('\n').filter((line) => !/^(index |@@)/.test(line)));

/** Lines added and removed per file, as reviewers skim a change. */
export const diffStat = (files: FileChange[]) =>
  files.map((f) => `${f.path} | +${f.added.length} -${f.removed.length}`).join('\n');

export interface Size {
  /** Lines added, Markdown and `.gitignore` aside as the PR size label counts. */
  lines: number;
  /**
   * Lines of code added minus deleted, tests and generated files aside: the growth floor. In a
   * file whose texts are known and whose language holds tests in sources, only production lines
   * count.
   */
  code: number;
  files: number;
}

export function measureSize(
  files: FileChange[],
  profile: Pick<Profile, 'classify' | 'stripTests'>,
): Size {
  const size = { lines: 0, code: 0, files: 0 };
  const lines = (text: string) => text.split('\n').filter((line) => line.trim()).length;
  for (const { path, added, removed, texts } of files) {
    if (path.endsWith('.md') || path.endsWith('.gitignore')) continue;
    size.lines += added.length;
    size.files++;
    if (['test', 'generated'].includes(profile.classify(path))) continue;
    const [before, after] = (texts ?? []).map((t) => profile.stripTests?.(path, t ?? ''));
    size.code +=
      before !== undefined && after !== undefined
        ? lines(after) - lines(before)
        : added.length - removed.length;
  }
  return size;
}

/**
 * Pushback by lines added, which grows with them; nothing up to 250. The classes end where the PR
 * size label's do, and XL blocks. Deletions do not count: the classes counter bloat.
 */
export function sizeClass(lines: number): { label: string; note: string } | undefined {
  if (lines <= 250) return;
  const label = lines <= 500 ? 'M' : lines <= 1000 ? 'L' : 'XL';
  return { label, note: SIZE_NOTES[label] };
}

/** Files changed only in blank lines; other whitespace may matter, in a string or in Python. */
export function blankOnlyFiles(files: FileChange[]): string[] {
  const blank = (lines: string[]) => lines.length && lines.every((line) => !line.trim());
  return files.filter((f) => blank([...f.added, ...f.removed])).map((f) => f.path);
}

/** The files that lie outside every one of `paths`, each a file or a directory. */
export function filesOutside(files: string[], paths: string[]): string[] {
  const dirs = paths.map((p) => p.replace(/\/*$/, '/'));
  return files.filter((f) => !paths.includes(f) && !dirs.some((d) => f.startsWith(d)));
}

```

### Core Architecture Module: `.amp/plugins/rust-port/core/engine.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/**
 * The engine runs one job: a module ported as stacked PRs, one per stage of the profile.
 *
 * The worker drives it through the operations: it records a plan, then claims each stage with a
 * committed revision. A claim passes the gates, which cost nothing, then pays for an assessment
 * (checks, then reviewers) unless passing evidence for the same revision exists. A stage nothing
 * holds back is admitted and its PR published. One worker thread owns the job from the plan to the
 * retrospective, so what it learned in one stage stays with it in the next. Everything left to do
 * is a finding; forge feedback becomes findings at the start of every turn. After each turn the
 * engine decides whether the worker continues on its own. Once every stage is admitted and nothing
 * is outstanding, a retrospective finishes the job.
 *
 * The sections below follow that story: operations, turns, claiming, publishing, feedback, and the
 * messages the worker reads.
 */
import { mkdir, writeFile } from 'node:fs/promises';
import { join } from 'node:path';
import { readLog, runChecks, testRan, type CheckEnv, type CheckResult } from './checks.ts';
import {
  confirmProposals,
  performanceVerdict,
  planFindings,
  runReproduction,
  withPatch,
} from './confirm.ts';
import { diffStat, parseDiff, patchId, sizeClass, type Size } from './diff.ts';
import { checkClaim } from './gates.ts';
import {
  addFindings,
  awaitsRuling,
  blocksAdmission,
  budget,
  closeFinding,
  done,
  evidenceKey,
  formatFindings,
  hash,
  isAdmitted,
  needsApproval,
  newState,
  outstanding,
  passed,
  previousStage,
  proposeDismissal,
  settleDispute,
  unchanged,
  progressMark,
  replaceFindings,
  repliesDue,
  repliesOwed,
  RETRO,
  reviewedEvidence,
  runReport,
  stopReason,
  takeNewFindings,
  TARGETS,
  validateRetro,
  type Evidence,
  type FileRef,
  type Finding,
  type Measurement,
  type NewFinding,
  type Retro,
  type State,
} from './job.ts';
import { citedTests, pullRequest, validatePlan, type Plan } from './plan.ts';
import type { Forge, Host, Profile, Stage, Vcs } from './ports.ts';
import { checkRefs } from './refs.ts';
import { disputeBrief, validateVerdict, reviewPlan, reviewStage, type Review } from './review.ts';
import { stateFile } from './state-file.ts';

/** How long one assessment's checks and reviewers may take. */
const ASSESSMENT_MINUTES = 90;
/** How long a reviewer may take to decide a disputed finding. */
const DISPUTE_MINUTES = 20;
/** Runs of a disputed benchmark with the code, and as many with its deletion. */
const MEASUREMENT_ROUNDS = 3;
/** A no-change reason that rests on speed, which then needs a measurement. */
const PERFORMANCE_CLAIM =
  /\b(perf(ormance)?|fast(er)?|speed(s|up)?|slow(er|down)?|vectori[sz]\w*|simd|hot ?path|benchmark\w*|latency|throughput|cache)\b/i;

const REF_SCHEMA = {
  type: 'object',
  properties: { path: { type: 'string' }, line: { type: 'number' }, test: { type: 'string' } },
};
const EVIDENCE_SCHEMA = {
  type: 'array',
  items: { ...REF_SCHEMA, properties: { ...REF_SCHEMA.properties, finding: { type: 'string' } } },
};
const RETRO_SCHEMA = Object.fromEntries(
  Object.entries(RETRO).map(([list, fields]) => [
    list,
    {
      type: 'array',
      items: {
        type: 'object',
        properties: {
          ...Object.fromEntries(
            fields.map((f) => [f, { type: 'string', ...(f === 'target' && { enum: TARGETS }) }]),
          ),
          evidence: EVIDENCE_SCHEMA,
        },
        required: [...fields, 'evidence'],
      },
    },
  ]),
);

/** Something the worker can do, which the host offers as a tool named by {@link Host.toolName}. */
export interface Operation {
  name: string;
  description: string;
  schema: { type: 'object'; properties: Record<string, object>; required?: string[] };
  run(input: Record<string, unknown>, thread: string, signal: AbortSignal): Promise<string>;
}

export interface EngineOptions<X> {
  /** The checkout the job works in. */
  root: string;
  /** Where the job's state, run logs and debug log live. */
  dir: string;
  profile: Profile<X>;
  host: Host;
  vcs: Vcs;
  forge: (repository: string) => Forge;
  /** The documents the worker follows, in order. */
  policy: string[];
  log: (message: string) => void;
  /** Called with the job's summary whenever its state is saved. */
  saved?: (summary: string) => void;
  /** Aborts every assessment, as when the host unloads the plugin. */
  disposed: AbortSignal;
}

export function engine<X extends object>(o: EngineOptions<X>) {
  const { root, profile, host, vcs } = o;
  const stages = profile.stages.map((s) => s.name);
  const { toolName: tool } = host;
  const prefix = `[${profile.name}]`;
  const quoted = o.policy.map((p) => `\`${p}\``);
  const policy =
    quoted.length > 1 ? `${quoted.slice(0, -1).join(', ')} and ${quoted.at(-1)}` : quoted[0];
  const follow = `Follow ${policy}`;
  // The job's stage order is the profile's: every plan is recorded in it, and a state written
  // before that rule is brought into it when loaded.
  const inStageOrder = (plan: Plan<X>) => {
    plan.stages = Object.fromEntries(stages.map((s) => [s, plan.stages[s]]));
  };
  const { debug, load, loadQuietly, save, enqueue, withOwnedJob } = stateFile<X>({
    ...{ dir: o.dir, name: profile.name, log: o.log },
    prepare: (state) => inStageOrder(state.job.plan),
    saved: (state) => o.saved?.(summary(state)),
  });

  // ## The worker's operations
  //
  // Every operation but `plan` acts on the job the calling thread owns, in the queue.

  const operations: Operation[] = [
    {
      name: 'plan',
      description: `Record or amend the plan ${policy} describe. Blocks while reviewers challenge its design, whose findings it returns. Amending invalidates every admission and keeps the budget.`,
      schema: { type: 'object', properties: { plan: { type: 'object' } }, required: ['plan'] },
      run: (input, thread, signal) =>
        enqueue(tool('plan'), async () => {
          const plan = input.plan as Plan<X>;
          const recorded = await load();
          if (recorded && recorded.job.owner !== thread)
            throw new Error('Another thread owns the job');
          const errors = validatePlan(plan, profile);
          let base = '';
          if (!errors.length) {
            inStageOrder(plan);
            const branches = stages.map((s) => `${plan.branchPrefix}-${s}`);
            const remote = { remote: plan.remote, branches, fresh: !recorded };
            errors.push(...(await o.forge(plan.repository).checkRemote(remote)));
            base = await vcs.fetchBranch(plan.remote, plan.baseBranch);
            errors.push(...((await profile.checkPlan?.(plan, { root, vcs, base })) ?? []));
          }
          if (errors.length) throw new Error(errors.join('\n'));
          const state = recorded ?? newState(thread, plan);
          const where = (p: Plan) => [p.repository, p.remote, p.baseBranch, p.branchPrefix];
          const moved = hash(where(state.job.plan)) !== hash(where(plan));
          if (Object.keys(state.job.prs).length && moved)
            throw new Error(
              'The stage PRs are open: repository, remote, baseBranch and branchPrefix are fixed',
            );
          state.job.plan = plan;
          state.job.planHash = hash(plan);
          // Recording the same plan again only reviews it if it never was, as for an older job.
          if (state.job.planReviewed !== state.job.planHash)
            await reviewDesign(state, base, signal);
          await save(state);
          return newFindingsMessage(state, `${follow}. ${summary(state)}`);
        }),
    },
    {
      name: 'claim',
      description: `Claim that a committed, checked-out revision completes a stage. Blocks while checks and the stage's reviewers run, opens or updates the stage PR on admission, and returns new findings.`,
      schema: {
        type: 'object',
        properties: {
          stage: { type: 'string', enum: stages },
          revision: {
            type: 'string',
            description: 'The checked-out commit; the tree must be clean',
          },
        },
        required: ['stage', 'revision'],
      },
      run: ({ stage, revision }, thread, signal) =>
        withOwnedJob(`${tool('claim')} ${stage} ${revision}`, thread, (state) =>
          claim(state, String(stage), String(revision), signal),
        ),
    },
    {
      name: 'blocked',
      description:
        'Report a blocker only a human can resolve, such as missing access or a plan that cannot work. Stops automatic continuation; your next claim clears it.',
      schema: { type: 'object', properties: { reason: { type: 'string' } }, required: ['reason'] },
      run: (input, thread) =>
        withOwnedJob(tool('blocked'), thread, async (state) => {
          state.job.blocked = String(input.reason);
          return 'Reported. Summarize where the work stands and end your turn.';
        }),
    },
    {
      name: 'close',
      description:
        "Close a reviewer finding or review comment: fixed, or no-change with the reason it does not apply, citing the files, lines or tests that show it. A no-change of a confirmed reviewer finding blocks while its reviewer decides; if the reviewer rejects it, the finding waits for a human's ruling. Failed checks and CI close themselves.",
      schema: {
        type: 'object',
        properties: {
          id: { type: 'string' },
          resolution: { type: 'string', enum: ['fixed', 'no-change'] },
          reason: {
            type: 'string',
            description:
              'Required for no-change and review threads, where it is the reply: one plain line of at mo
```

### Core Architecture Module: `.amp/plugins/rust-port/core/gates.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/** What rejects a claim before anything runs, so a rejection costs no assessment. */
import {
  blankOnlyFiles,
  measureSize,
  filesOutside,
  parseDiff,
  sizeClass,
  type Size,
} from './diff.ts';
import { reviewedEvidence, type State } from './job.ts';
import { citedTests } from './plan.ts';
import type { Profile, Stage, Vcs } from './ports.ts';
import { checkRefs } from './refs.ts';

/**
 * A house rule, as far as a pattern can catch it. Each is a ratchet: a file may not have more
 * violations at the candidate than at the base, so existing code is never blamed and nothing new
 * slips in.
 */
export interface Rule {
  applies(path: string): boolean;
  count(text: string): number;
  message: string;
}

/** What `path` breaks of `rules` that it did not already break at `before`. */
export function ruleViolations(
  rules: Rule[],
  path: string,
  before: string | undefined,
  after: string,
) {
  return rules
    .filter((r) => r.applies(path) && r.count(after) > (before === undefined ? 0 : r.count(before)))
    .map((r) => `${path} ${r.message}`);
}

/**
 * Why the candidate cannot be the stage, and its size: everything that rejects a claim before
 * anything runs, so a rejection costs no assessment.
 */
export async function checkClaim<X extends object>(o: {
  root: string;
  vcs: Vcs;
  profile: Profile<X>;
  state: State<X>;
  stage: Stage;
  base: string;
  candidate: string;
}): Promise<{ problems: string[]; size: Size }> {
  const { root, vcs, profile, state, stage, base, candidate } = o;
  const { plan } = state.job;
  const files = parseDiff(await vcs.diff(base, candidate));
  const own = files.filter((f) => profile.classify(f.path) !== 'generated');
  const { paths } = plan.stages[stage];
  // Without rename detection a moved file names both its paths, so neither escapes the scope.
  const stray = filesOutside(
    own.map((f) => f.path),
    paths,
  );
  if (stray.length)
    return {
      problems: [`it changes ${stray.join(', ')}, outside ${paths.join(', ')}; revert or amend`],
      size: { lines: 0, code: 0, files: 0 },
    };
  for (const f of files)
    f.texts = [await vcs.readFileAt(base, f.path), await vcs.readFileAt(candidate, f.path)];
  const size = measureSize(files, profile);
  const problems = blankOnlyFiles(own).map((p) => `${p} changes only blank lines; restore it`);
  const tooBig = sizeClass(size.lines);
  if (tooBig?.label === 'XL') problems.push(`it adds ${size.lines} lines: ${tooBig.note}`);
  // Once reviewed, a stage's code may not grow: a fix pays for itself in deleted code.
  const floor = Math.min(...reviewedEvidence(state, stage).map((e) => e.size.code));
  if (size.code > floor)
    problems.push(
      `it adds ${size.code} net lines of code (tests aside), its reviewed version ${floor}: ` +
        'a fix must delete as much code as it adds',
    );
  for (const { path, texts } of files) {
    const [before, after] = texts!;
    if (after !== undefined) problems.push(...ruleViolations(profile.rules, path, before, after));
  }
  const tests = citedTests(plan, stage).map((t) => ({ path: t.path, test: t.name }));
  problems.push(
    ...(await checkRefs(root, tests)),
    ...(await missingFixes(vcs, state, stage, candidate)),
    ...((await profile.checkClaim?.({ root, vcs, plan, stage, base, candidate, files })) ?? []),
  );
  return { problems, size };
}

/**
 * The stage's findings closed as fixed whose fix the candidate lacks: it changes none of the files
 * the fix cites since the revision the finding was raised on.
 */
async function missingFixes(vcs: Vcs, state: State, stage: Stage, candidate: string) {
  const problems = [];
  for (const f of Object.values(state.findings)) {
    if (f.stage !== stage || f.closed?.resolution !== 'fixed') continue;
    const paths = (f.closed.evidence ?? []).map((r) => r.path);
    // A revision this checkout never had cannot be compared, and is not held against it.
    const changed = await vcs.diff(f.revision, candidate, { paths }).catch(() => '?');
    if (!changed)
      problems.push(
        `${f.id} was closed as fixed, but nothing it cites changed since ${f.revision.slice(0, 10)}`,
      );
  }
  return problems;
}

```

### Core Architecture Module: `.amp/plugins/rust-port/core/git.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/** The {@link Vcs} on a git checkout. */
import { existsSync } from 'node:fs';
import { join } from 'node:path';
import { execa } from 'execa';
import { ENV } from './checks.ts';
import type { Vcs } from './ports.ts';

export async function git(cwd: string, args: string[], input = ''): Promise<string> {
  return (await execa('git', args, { cwd, env: ENV, input })).stdout;
}

/**
 * Tracks `branch@remote` when `root` is also a jj checkout. jj imports a branch pushed by git as
 * an untracked remote bookmark, and jj's default `immutable_heads()` makes those and all their
 * ancestors immutable, so the worker could no longer amend or rebase its own stages.
 */
export async function trackInJj(root: string, remote: string, branch: string): Promise<void> {
  if (!existsSync(join(root, '.jj'))) return;
  const jj = (args: string[]) => execa('jj', args, { cwd: root, env: ENV });
  await jj(['git', 'import']);
  await jj(['bookmark', 'track', `${branch}@${remote}`]);
}

export function gitVcs(root: string): Vcs {
  const sh = (args: string[], input?: string) => git(root, args, input);
  const dirty = async () => !!(await sh(['status', '--porcelain']));
  return {
    async currentRevision() {
      if (await dirty()) throw new Error('The working tree is dirty');
      return sh(['rev-parse', 'HEAD']);
    },
    resolveRevision: (revision) => sh(['rev-parse', '--verify', `${revision}^{commit}`]),
    fetchBranch: (remote, branch) =>
      sh(['fetch', remote, branch]).then(() => sh(['rev-parse', 'FETCH_HEAD'])),
    mergeBase: (a, b) => sh(['merge-base', a, b]),
    diff: (from, to, o) =>
      sh([
        ...['diff', '--no-ext-diff', o?.renames ? '--find-renames' : '--no-renames', from, to],
        ...(o?.paths ? ['--', ...o.paths] : []),
      ]),
    readFileAt: (revision, path) => sh(['show', `${revision}:${path}`]).catch(() => undefined),
    listFiles: async (revision) =>
      (await sh(['ls-tree', '-r', '--name-only', revision])).split('\n').filter(Boolean),
    // Hunk line counts written by a model are often off; --recount ignores them.
    applyPatch: (patch, o) =>
      sh(['apply', '--recount', ...(o?.reverse ? ['-R'] : [])], patch).then(
        () => true,
        () => false,
      ),
    async discardChanges() {
      if (!(await dirty())) return false;
      await sh(['restore', '--source=HEAD', '--staged', '--worktree', '--', '.']);
      await sh(['clean', '-fd']);
      return true;
    },
  };
}

```

### Core Architecture Module: `.amp/plugins/rust-port/core/github.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/** The {@link Forge} on GitHub: stage PRs pushed from the checkout, their review threads and CI. */
import { Octokit } from '@octokit/rest';
import { execa } from 'execa';
import { hash, type NewFinding, type FindingSource } from './job.ts';
import type { Forge, Stage } from './ports.ts';
import { git, trackInJj } from './git.ts';

// STALE is a check GitHub gave up on: it never passed.
const FAILED = 'FAILURE ERROR TIMED_OUT CANCELLED ACTION_REQUIRED STARTUP_FAILURE STALE'.split(' ');

/** The start of a GitHub remote URL, before the repository: HTTPS, SSH or scp-style. */
const REMOTE =
  /^(https:\/\/([^@/]+@)?github\.com\/|ssh:\/\/([^@/]+@)?github\.com\/|[^@/:]+@github\.com:)/i;

const FEEDBACK = `query($owner: String!, $name: String!, $number: Int!, $after: String) {
  repository(owner: $owner, name: $name) { pullRequest(number: $number) {
    state headRefOid url
    reviewThreads(first: 100, after: $after) { pageInfo { hasNextPage endCursor }
      nodes { id isResolved path line
      root: comments(first: 1) { nodes { databaseId } }
      comments(last: 20) { nodes { databaseId author { login } body url } } } }
    reviews(last: 50) { nodes { databaseId author { login __typename } body url
      comments { totalCount } } }
    comments(last: 50) { nodes { databaseId author { login __typename } body url } }
    commits(last: 1) { nodes { commit { statusCheckRollup { contexts(first: 100) { nodes {
      ... on CheckRun { name conclusion detailsUrl }
      ... on StatusContext { context state targetUrl } } } } } } }
  } }
}`;

const RESOLVE = `mutation($id: ID!) {
  resolveReviewThread(input: { threadId: $id }) { clientMutationId }
}`;

/** How the repository's CI reports: the check whose verdict decides, and checks that never block. */
export interface CI {
  gate: string;
  advisory: RegExp;
}

/** Bots wrap their comments in HTML comments and collapsed sections the worker never needs. */
function trimComment(body: string, max = 1500): string {
  const text = body
    .replace(/<!--[\s\S]*?-->/g, '')
    .replace(/<details>[\s\S]*?<\/details>/g, '')
    .replace(/\n{3,}/g, '\n\n')
    .trim();
  return text.length > max ? `${text.slice(0, max)}… (full text at the link)` : text;
}

/** Selects credentials with repository access before any write can be attempted. */
async function githubClient(cwd: string, owner: string, repo: string): Promise<Octokit> {
  const verified = async (auth: string) => {
    const client = new Octokit({ auth });
    await client.rest.repos.get({ owner, repo });
    return client;
  };
  const env = process.env.GH_TOKEN ?? process.env.GITHUB_TOKEN;
  const fill = env
    ? ''
    : await git(cwd, ['credential', 'fill'], 'protocol=https\nhost=github.com\n\n').catch(() => '');
  const token = env || fill.match(/^password=(.*)$/m)?.[1];
  let denied: unknown;
  if (token)
    try {
      return await verified(token);
    } catch (error) {
      if (![401, 403, 404].includes((error as { status?: number }).status ?? 0)) throw error;
      denied = error;
    }
  const auth = await execa('gh', ['auth', 'token', '--hostname', 'github.com'], {
    cwd,
    // Environment tokens override gh's stored login, which may have broader repository access.
    env: { GH_TOKEN: undefined, GITHUB_TOKEN: undefined, GH_PROMPT_DISABLED: '1' },
  })
    .then(({ stdout }) => stdout.trim())
    .catch(() => '');
  if (!auth)
    throw (
      denied ??
      new Error('No GitHub credentials available; run gh auth login or connect the GitHub App.')
    );
  return verified(auth);
}

/**
 * The review comments and the CI verdict of a stage PR, from the {@link FEEDBACK} query; nothing
 * once it merged. `posted` are the comments the plugin wrote; `head` is the revision it published.
 */
export function readFeedback(
  ci: CI,
  data: any,
  stage: Stage,
  number: number,
  posted: number[] = [],
  head?: string,
): { findings: NewFinding[]; pending: boolean } {
  const pr = data.repository.pullRequest;
  // The plugin posts with the operator's token, so only the IDs it recorded tell its replies apart.
  const ours = (comment: { databaseId: number }) => posted.includes(comment.databaseId);
  const finding = (
    source: FindingSource,
    key: string,
    title: string,
    body: string,
    url: string,
  ) => ({ source, key, title, body, stage, revision: pr.headRefOid, blocking: true, links: [url] });
  // A PR closed unmerged, or one whose head moved past what the job published, no longer carries
  // the assessed candidate, so its CI says nothing about it. Its comments are still heard. The
  // finding is raised against the published head: it is about that head, not an older one whose
  // CI a newer publication has yet to replace.
  const failed = (title: string, body: string, url = pr.url): NewFinding => ({
    ...finding('ci', `ci:${stage}`, title, body, url),
    revision: head ?? pr.headRefOid,
  });
  const stale =
    pr.state === 'CLOSED'
      ? failed(`PR #${number} was closed without merging`, 'Reopen it or publish the stage again.')
      : head && pr.headRefOid !== head
        ? failed(
            `PR #${number} head is ${pr.headRefOid.slice(0, 10)}, not the published ${head.slice(0, 10)}`,
            `Something else pushed ${pr.headRefOid.slice(0, 10)} to its branch; claim the stage again.`,
          )
        : undefined;

  const findings: NewFinding[] = [];
  const keys = new Set<string>();
  for (const t of pr.reviewThreads.nodes) {
    const thread = t.comments.nodes;
    const last = thread.at(-1);
    if (t.isResolved || !last || ours(last)) continue;
    const body = thread.map((c: any) => `${c.author?.login}: ${trimComment(c.body)}`).join('\n');
    // Keyed by content, not ID: a stacked PR repeats its ancestors' comments, on other lines. Two
    // threads on one PR with the same text are still two.
    const theirs = thread.filter((c: any) => !ours(c)).map((c: any) => c.body);
    let key = `comment:${hash(t.path, theirs)}`;
    if (keys.has(key)) key = `${key}:${t.id}`;
    keys.add(key);
    const title = `review comment on PR #${number} · ${t.path}:${t.line}`;
    // GitHub takes replies only to a thread's first comment.
    const replies = [{ pr: number, comment: t.root.nodes[0].databaseId, thread: t.id }];
    findings.push({ ...finding('comment', key, title, body, last.url), replies });
  }
  // People are always heard. Bots are heard in review threads only: their review bodies summarize
  // those threads, and their conversation comments are reports CI already covers. The body is part
  // of the key, so an edited comment is a new finding.
  const human = (c: any) => c.body.trim() && !ours(c) && c.author?.__typename !== 'Bot';
  for (const kind of ['review', 'comment'])
    for (const c of pr[`${kind}s`].nodes.filter(human)) {
      const key = `${kind}:${c.databaseId}:${hash(c.body)}`;
      const title = `${kind} by ${c.author?.login} on PR #${number}`;
      findings.push(finding('comment', key, title, trimComment(c.body), c.url));
    }

  if (stale) return { findings: [...findings, stale], pending: false };

  // The gate reports after the slowest check, so until then a failed check is reported at once
  // under the gate; once it reports, only an explicit success passes.
  const contexts = pr.commits.nodes[0]?.commit.statusCheckRollup?.contexts.nodes ?? [];
  const runs = contexts.map((c: any) => ({
    name: c.name ?? c.context,
    result: c.conclusion ?? c.state,
    url: c.detailsUrl ?? c.targetUrl,
  }));
  const gate = runs.find((r: any) => r.name === ci.gate);
  const pending = !gate || gate.result == null || ['PENDING', 'EXPECTED'].includes(gate.result);
  const failures = runs.filter(
    (r: any) => r !== gate && FAILED.includes(r.result) && !ci.advisory.test(r.name),
  );
  const list =
    failures.map((r: any) => `- ${r.name}: ${r.url}`).join('\n') || 'No failed check is listed.';
  if (pending ? failures.length > 0 : gate.result !== 'SUCCESS')
    findings.push(
      failed(
        `CI ${ci.gate} failed on PR #${number}`,
        `${list}\nRead the run log to find which stage the fix belongs in.`,
        gate?.url ?? failures[0]?.url ?? pr.url,
      ),
    );
  return { findings, pending };
}

/** The stage PRs of `repository` on GitHub, pushed from the checkout at `root`. */
export function github(o: { root: string; repository: string; ci: CI }): Forge {
  const { root, repository, ci } = o;
  const [owner, repo] = repository.split('/');
  // Made on first use, so inspecting a plan needs no credentials.
  let client: Promise<Octokit> | undefined;
  const api = () => (client ??= githubClient(root, owner, repo));
  const sh = (args: string[]) => git(root, args);

  return {
    async checkRemote({ remote, branches, fresh }) {
      const problems: string[] = [];
      const url = await sh(['remote', 'get-url', remote]).catch(() => '');
      const path = url.replace(REMOTE, '');
      if (
        path === url ||
        !new RegExp(`^${repository.replace(/\./g, '\\.')}(\\.git)?/?$`, 'i').test(path)
      )
        problems.push(`remote ${remote} is not github.com/${repository}, where the PRs open`);
      for (const branch of branches)
        await sh(['check-ref-format', '--branch', branch]).catch(() =>
          problems.push(`${branch} is not a valid branch name`),
        );
      if (!fresh || problems.length) return problems;
      const listed = await sh(['ls-remote', remote, ...branches.map((b) => `refs/heads/${b}`)]);
      for (const ref of listed.split('\n').filter(Boolean))
        problems.push(
          `${ref.split('\t')[1].slice('refs/heads/'.length)} already exists on ${remote}: choose another branchPrefix or delete it`,
        );
      return problem
```

### Core Architecture Module: `.amp/plugins/rust-port/core/job.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/**
 * The job and everything it remembers: the plan, the evidence of each assessment, and the
 * findings, which are everything left to do. Functions here only read and change that state.
 */
import { createHash } from 'node:crypto';
import type { CheckResult } from './checks.ts';
import type { Size } from './diff.ts';
import type { Plan } from './plan.ts';
import type { PR, Stage } from './ports.ts';

/** Assessments a job may run before an operator grants more. */
export const BUDGET = 30;

export const TARGETS = ['plugin', 'policy', 'skills', 'checks', 'reviewers'] as const;
/** Each retro list and the text fields its items need, besides their evidence. */
export const RETRO = {
  mistakes: ['what', 'cost', 'prevention'],
  cuts: ['what', 'lines'],
  improvements: ['problem', 'proposal', 'target'],
} as const;

export interface State<X = {}> {
  job: Job<X>;
  evidence: Record<string, Evidence>;
  findings: Record<string, Finding>;
}

export interface Job<X = {}> {
  /** The worker thread, which drives the job from its plan to its retrospective. */
  owner: string;
  plan: Plan<X>;
  /** Evidence and admissions hold only under the plan they were gathered under. */
  planHash: string;
  started: string;
  admitted: Partial<Record<Stage, { candidate: string; base: string; plan: string }>>;
  prs: Partial<Record<Stage, PR>>;
  /** Assessments run; grants extend {@link BUDGET}. */
  used: number;
  grants: { amount: number; at: string; by: string }[];
  /** Number of the last finding created, and of the last one shown to the worker. */
  created: number;
  delivered: number;
  /** IDs of the comments the plugin posted, which feedback collection leaves out. */
  posted: number[];
  /** A blocker the worker reported; its next claim clears it. */
  blocked?: string;
  /** The {@link Job.planHash} the reviewers last reviewed; no stage is claimed before it is current. */
  planReviewed?: string;
  /** The threads that reviewed the plan, asked again about each amendment. */
  planReviewers?: { reviewer: string; thread?: string }[];
  /** {@link progressMark} at the last automatic continuation. */
  continued?: string;
  retro?: Retro;
}

/** What one assessment of a candidate showed, bound to its stage, base and plan. */
export interface Evidence {
  stage: Stage;
  candidate: string;
  base: string;
  plan: string;
  /** {@link patchId} of the stage's diff: equal for the same change rebased. */
  patch: string;
  checks: CheckResult[];
  /** Empty when a check failed, because then the reviewers do not run. */
  reviewers: { reviewer: string; thread?: string }[];
  size: Size;
}

/** A file in the workspace, a line of it, or a test it names, as evidence the plugin checks. */
export interface FileRef {
  path: string;
  line?: number;
  test?: string;
}
export type Ref = FileRef | { finding: string };

/** A failing test as a patch adding it to `path`, and the command that runs it. */
export interface Repro {
  path: string;
  test: string;
  patch: string;
  command: string;
}

/**
 * Who closes a finding: the worker closes reviewer findings, plan review findings and review
 * comments; failed checks and CI close themselves once they pass. A plan finding also closes once
 * the plan is amended and its reviewer no longer raises it.
 */
export type FindingSource = 'review' | 'plan' | 'comment' | 'check' | 'ci';

export interface Finding {
  readonly id: string;
  /** Identity of what was reported; exact duplicates share it. */
  readonly key: string;
  readonly source: FindingSource;
  readonly stage: Stage;
  /** The revision it was raised against. */
  readonly revision: string;
  readonly blocking: boolean;
  readonly title: string;
  readonly body: string;
  /** The failing test that reproduced it, which every later claim re-runs. */
  readonly repro?: Repro;
  /** The deletion patch that confirmed it: every test check passed without the code. */
  readonly deletion?: string;
  /** The reviewer that raised it, whose thread decides a no-change of a confirmed finding. */
  readonly reviewer?: { label: string; thread?: string };
  /** The worker's no-change for a confirmed reviewer finding, until it is closed. */
  dispute?: Dispute;
  links: string[];
  /** The forge comments to answer and threads to resolve; each is dropped once done. */
  replies?: { pr: number; comment?: number; thread?: string }[];
  /** The PRs a reply was posted on. */
  answered?: number[];
  closed?: {
    /** `superseded`: the same failure was reported again on a newer revision. */
    resolution: 'fixed' | 'no-change' | 'passed' | 'superseded';
    reason?: string;
    evidence?: FileRef[];
    /** Who accepted the no-change of a confirmed reviewer finding: its reviewer or a human. */
    approvedBy?: string;
  };
}
export type NewFinding = Omit<Finding, 'id'>;

/**
 * A no-change the worker proposed for a confirmed reviewer finding. Its reviewer gets one
 * exchange; when it rejects or cannot answer, a human rules, and the finding blocks until then.
 */
export interface Dispute {
  reason: string;
  evidence: FileRef[];
  /** The plugin's measurement, when the reason is performance. */
  performance?: Measurement;
  /** Why a human must rule: the reviewer's rejection, or why it could not be asked. */
  escalated?: string;
  /** The human who ruled that the finding stands, so it must be fixed. */
  upheld?: string;
}

/**
 * A benchmark run alternately with the disputed code and with its confirmed deletion applied,
 * each value the statistic the benchmark gate judges, lower meaning faster.
 */
export interface Measurement {
  benchmark: string;
  /** Where the benchmark's input is, which the author says reaches the disputed code. */
  input: FileRef;
  kept: number[];
  removed: number[];
  verdict: 'faster' | 'slower' | 'inconclusive';
  logs: string[];
}

/** Whether a no-change needs its reviewer's or a human's approval: a confirmed reviewer finding. */
export const needsApproval = (f: Finding) =>
  (f.source === 'review' || f.source === 'plan') && f.blocking;

/** Whether a finding waits for a human to rule on its dispute. */
export const awaitsRuling = (f: Finding) =>
  !f.closed && !!f.dispute?.escalated && !f.dispute.upheld;

/** A postmortem about the next iteration: what went wrong, what to cut, what to change. */
export interface Retro {
  mistakes: { what: string; cost: string; prevention: string; evidence: Ref[] }[];
  cuts: { what: string; lines: string; evidence: Ref[] }[];
  improvements: {
    problem: string;
    proposal: string;
    target: (typeof TARGETS)[number];
    evidence: Ref[];
  }[];
}

/** A short digest of `parts`, independent of the order of keys in any object among them. */
export function hash(...parts: unknown[]): string {
  const sorted = (_: string, value: unknown) =>
    value && typeof value === 'object' && !Array.isArray(value)
      ? Object.fromEntries(Object.entries(value).sort(([a], [b]) => a.localeCompare(b)))
      : value;
  return createHash('sha256').update(JSON.stringify(parts, sorted)).digest('hex').slice(0, 16);
}

export function newState<X extends object>(owner: string, plan: Plan<X>): State<X> {
  const job: Job<X> = {
    ...{ owner, plan, planHash: hash(plan), started: new Date().toISOString() },
    ...{ admitted: {}, prs: {}, used: 0, grants: [], created: 0, delivered: 0, posted: [] },
  };
  return { job, evidence: {}, findings: {} };
}

export const budget = (job: Job) => job.grants.reduce((sum, g) => sum + g.amount, BUDGET);

/** Why the job may not go on without a human, if it may not. */
export function stopReason(job: Job): string | undefined {
  if (job.blocked) return `blocked: ${job.blocked}`;
  if (job.used >= budget(job)) return `the assessment budget (${budget(job)}) is used up`;
}

/** Changes whenever a turn moved the job: an assessment, a finding raised or closed, an admission. */
export function progressMark(state: State): string {
  const closed = Object.values(state.findings).filter((f) => f.closed).length;
  const { used, created, admitted, retro, planHash } = state.job;
  return hash(used, created, closed, admitted, !!retro, planHash);
}

/** The plan's stages, in the profile's order, which the engine keeps them in. */
export const stageOrder = (job: Job): Stage[] => Object.keys(job.plan.stages);

export const previousStage = (job: Job, stage: Stage): Stage | undefined =>
  stageOrder(job)[stageOrder(job).indexOf(stage) - 1];

/** Whether the stage was admitted with nothing to change, as its base. */
export const unchanged = (job: Job, stage: Stage): boolean =>
  !!job.admitted[stage] && job.admitted[stage].candidate === job.admitted[stage].base;

/** A stage stays admitted while the plan and the admitted stage it was built on are unchanged. */
export function isAdmitted(job: Job, stage: Stage): boolean {
  const admission = job.admitted[stage];
  const prev = previousStage(job, stage);
  if (admission?.plan !== job.planHash) return false;
  return !prev || (isAdmitted(job, prev) && admission.base === job.admitted[prev]!.candidate);
}

/** The key of an assessment's evidence in {@link State.evidence}. */
export const evidenceKey = (stage: Stage, o: { candidate: string; base: string; plan: string }) =>
  `${stage}:${o.candidate}:${o.base}:${o.plan}`;

export const passed = (evidence: Evidence) => evidence.checks.every((c) => !c.problem);

/** The stage's reviewed evidence under the current plan, oldest first. */
export const reviewedEvidence = (state: State, stage: Stage) =>
  Object.values(state.evidence).filter(
    (e) => e.stage === stage && e.plan === state.job.planHash && e.reviewers.length,
  );

/**
 * The replies due on review threads: a no-change answer at once, a fix once its stage
```

### Core Architecture Module: `.amp/plugins/rust-port/core/plan.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/**
 * The plan the worker records: what the port must keep, what it may change, and the stages, with
 * the prose reviewers and PRs show of it.
 */
import type { Check } from './checks.ts';
import type { Profile, Stage } from './ports.ts';

/** A test named as evidence: `name` is defined in the file at `path` from `stage` on. */
export interface Test {
  path: string;
  name: string;
  stage: Stage;
}

/** Where the new code behaves differently from the old; each language names one side. */
export interface Divergence {
  behavior: string;
  why: string;
  test: Test;
  [side: string]: unknown;
}

export type Plan<X = {}> = X & {
  repository: string;
  remote: string;
  baseBranch: string;
  /** Stage branches are `<branchPrefix>-<stage>`. */
  branchPrefix: string;
  /** Behavior callers rely on, and the tests that pin it. */
  contract: { behavior: string; tests: Test[] }[];
  /** For a human to accept on the PRs. */
  divergences: Divergence[];
  structure: string;
  interfaces: string;
  stages: Record<
    Stage,
    { deliverable: string; paths: string[]; checks: Check[][]; title: string; body: string }
  >;
};

type Languages = Profile['languages'];

const blank = (text: unknown) => typeof text !== 'string' || !text.trim();
const sides = (languages: Languages) => [languages.from, languages.to].map((l) => l.toLowerCase());

/** The tests the plan cites up to `stage`: a stage's candidate must contain them and run them. */
export function citedTests(plan: Plan, stage: Stage): Test[] {
  const stages = Object.keys(plan.stages);
  return [...plan.contract.flatMap((c) => c.tests), ...plan.divergences.map((d) => d.test)].filter(
    (t) => stages.indexOf(t.stage) <= stages.indexOf(stage),
  );
}

const testErrors = (t: Test | undefined, what: string, stages: readonly Stage[]): string[] =>
  blank(t?.path) || blank(t?.name) || !stages.includes(t?.stage ?? '')
    ? [`${what} needs a test: { path, name, stage }, stage one of ${stages.join(', ')}`]
    : [];

/** What is malformed in the parts of a plan every project has. */
export function validatePlan(
  plan: Plan,
  profile: Pick<Profile, 'stages' | 'languages' | 'checkGroups'>,
): string[] {
  const stages = profile.stages.map((s) => s.name);
  const errors = (['remote', 'baseBranch', 'branchPrefix', 'structure', 'interfaces'] as const)
    .filter((field) => blank(plan?.[field]))
    .map((field) => `${field} is required`);
  if (!/^[\w.-]+\/[\w.-]+$/.test(plan?.repository)) errors.push('repository must be owner/name');
  if (!plan.contract?.length) errors.push('contract needs at least one item');
  for (const [i, c] of (plan.contract ?? []).entries()) {
    if (blank(c?.behavior)) errors.push(`contract[${i}] needs a behavior`);
    if (!c?.tests?.length) errors.push(`contract[${i}] needs the tests that pin it`);
    for (const t of c?.tests ?? []) errors.push(...testErrors(t, `contract[${i}]`, stages));
  }
  if (!Array.isArray(plan.divergences)) errors.push('divergences is required, even if empty');
  const [from, to] = sides(profile.languages);
  for (const [i, d] of (plan.divergences ?? []).entries()) {
    if ([d?.behavior, d?.[from], d?.[to], d?.why].some(blank))
      errors.push(`divergences[${i}] needs behavior, ${from}, ${to} and why`);
    errors.push(...testErrors(d?.test, `divergences[${i}]`, stages));
  }
  for (const { name, checks } of profile.stages) {
    const s = plan.stages?.[name];
    if (blank(s?.deliverable)) errors.push(`${name} needs a deliverable`);
    if (!s?.paths?.length || s.paths.some(blank))
      errors.push(`${name} needs the paths it may change`);
    if (blank(s?.title) || blank(s?.body)) errors.push(`${name} needs a PR title and body`);
    if (
      !Array.isArray(s?.checks) ||
      !s.checks.length ||
      s.checks.some((g) => !Array.isArray(g) || !g.length)
    ) {
      errors.push(`${name} checks must be nonempty groups ordered by cost`);
      continue;
    }
    let previous = -1;
    for (const group of s.checks) {
      const ranks = group.map((c) => profile.checkGroups.findIndex((g) => g.includes(c.kind)));
      if (ranks.some((r) => r < 0 || r !== ranks[0] || r < previous))
        errors.push(
          `${name} checks must follow cost groups: ${profile.checkGroups.map((g) => g.join(', ')).join(' → ')}`,
        );
      previous = ranks[0];
      if (group.some((c) => c.kind === 'bench') && group.length !== 1)
        errors.push(`${name} bench checks must run alone, after every other check`);
    }
    // A check passes only if every command in it does.
    for (const c of s.checks.flat())
      if (/\|\||;|(^|[^&])&(?!&)/.test(c?.command ?? ''))
        errors.push(`${name} ${c.kind} check chains commands with something other than \`&&\``);
    for (const [kind, runs] of Object.entries(checks)) {
      const command = s.checks
        .flat()
        .filter((c) => c.kind === kind)
        .map((c) => c.command)
        .join(' && ');
      if (blank(command) || runs.some((r) => !command.includes(r)))
        errors.push(
          `${name} needs a ${kind} check${runs.map((r) => ` running \`${r}\``).join(' and')}`,
        );
    }
  }
  return errors;
}

const testName = (t: Test) => `\`${t.path}::${t.name}\``;

export function describeDivergences(plan: Plan, languages: Languages): string {
  const { from, to } = languages;
  if (!plan.divergences.length) return `None: the ${to} behaves like the ${from} everywhere.`;
  const [f, t] = sides(languages);
  const item = (d: Divergence) =>
    `- **${d.behavior}.** ${from}: ${d[f]} ${to}: ${d[t]} Why: ${d.why} Test: ${testName(d.test)}`;
  return plan.divergences.map(item).join('\n');
}

/**
 * The stage's PR. Every PR lists the divergences, so whoever reviews it can reject one, then, folded
 * away, the plan it was admitted under, so an amendment that widens a stage or weakens its checks
 * shows, and the `record` of the run.
 */
export function pullRequest<X extends object>(
  plan: Plan<X>,
  profile: Profile<X>,
  stage: Stage,
  record: string,
  reports = '',
) {
  const { title, body } = plan.stages[stage];
  return {
    title,
    body: `${body}

#### Behavior changes from ${profile.languages.from}

${describeDivergences(plan, profile.languages)}
${reports ? `\n${reports}\n` : ''}
<details><summary>How this port ran</summary>

${describePlan(plan, profile, false)}

${record}
</details>
`,
  };
}

/** The plan as reviewers read it; a PR shows the divergences on their own. */
export function describePlan<X extends object>(
  plan: Plan<X>,
  profile: Profile<X>,
  withDivergences = true,
): string {
  const stages = profile.stages.map(({ name }) => {
    const { paths, checks } = plan.stages[name];
    return `- \`${name}\` may change ${paths.map((p) => `\`${p}\``).join(', ')} and must pass ${checks.map((g) => `[${g.map((c) => `\`${c.command}\``).join(', ')}]`).join(' → ')}.`;
  });
  const contract = plan.contract.map(
    (c) => `- ${c.behavior} Tests: ${c.tests.map(testName).join(', ')}`,
  );
  const extra = profile.describePlan?.(plan);
  return `### Contract

${contract.join('\n')}
${withDivergences ? `\n### Divergences from ${profile.languages.from}\n\n${describeDivergences(plan, profile.languages)}\n` : ''}
### Stages

${stages.join('\n')}
${extra ? `\n${extra}\n` : ''}
### Structure, dependencies and handoffs

${plan.structure}

### Interfaces later stages rely on

${plan.interfaces}`;
}

```

### Core Architecture Module: `.amp/plugins/rust-port/core/ports.ts`
```
/*
 * Copyright (c) 2006-Present, Redis Ltd.
 * All rights reserved.
 *
 * Licensed under your choice of the Redis Source Available License 2.0
 * (RSALv2); or (b) the Server Side Public License v1 (SSPLv1); or (c) the
 * GNU Affero General Public License v3 (AGPLv3).
 */

/** Everything outside the workflow: the agent host, the forge, the VCS and the project. */
import type { CheckResult } from './checks.ts';
import type { FileChange } from './diff.ts';
import type { Rule } from './gates.ts';
import type { NewFinding } from './job.ts';
import type { Plan } from './plan.ts';
import type { Reviewer } from './review.ts';

export type Stage = string;

/** Where the worker and its reviewers run as threads. */
export interface Host {
  threadUrl(thread: string): string;
  /** The name the worker calls an operation by. */
  toolName(operation: string): string;
  /** A read-only reviewer thread under the worker `parent`, told it is `role`. */
  startReviewer(o: { parent: string; labels: string[]; role: string }): Promise<string>;
  sendMessage(thread: string, message: string): Promise<void>;
  /**
   * Sends `message` and waits for a validated tool submission. When it fails, times out or `signal` aborts, the
   * thread's turn is cancelled, so a retry never runs beside it.
   */
  ask<T>(
    thread: string,
    message: string,
    o: { signal: AbortSignal; timeoutMs: number; validate: (input: unknown) => T },
  ): Promise<T>;
}

export interface PR {
  number: number;
  url: string;
  head: string;
}

/** Where the stage PRs open, for one repository. */
export interface Forge {
  /**
   * What keeps the stage PRs from opening from `remote` on `branches`. For a `fresh` job that is
   * also a branch that exists already, since publication never overwrites what it did not push.
   */
  checkRemote(o: { remote: string; branches: string[]; fresh: boolean }): Promise<string[]>;
  /** Pushes `candidate` to `branch` and opens the PR from it into `base`, or updates `existing`. */
  publish(o: {
    remote: string;
    branch: string;
    base: string;
    candidate: string;
    title: string;
    body: string;
    existing?: PR;
  }): Promise<PR>;
  /**
   * Registers `prs`, the job's stage PRs bottom to top, as one stack into `base`. A stack the
   * forge cannot record is left unregistered: the PRs still chain through their bases.
   */
  linkStack(o: { base: string; prs: PR[] }): Promise<void>;
  /**
   * The review comments and the CI verdict of a stage PR. `posted` are the comments the plugin
   * wrote; `head` is the revision it published.
   */
  fetchFeedback(o: {
    stage: Stage;
    number: number;
    posted: number[];
    head: string;
  }): Promise<{ findings: NewFinding[]; pending: boolean }>;
  /** Replies to a review thread's first comment; the reply's ID. */
  replyToComment(pr: number, comment: number, body: string): Promise<number>;
  resolveThread(thread: string): Promise<void>;
}

/** The checkout the job works in. */
export interface Vcs {
  /** The checked-out revision; throws if the tree is dirty. */
  currentRevision(): Promise<string>;
  resolveRevision(revision: string): Promise<string>;
  /** Fetches `branch` from `remote`; the fetched revision. */
  fetchBranch(remote: string, branch: string): Promise<string>;
  mergeBase(a: string, b: string): Promise<string>;
  /**
   * The unified diff between two revisions, limited to `paths` if given. Renames show as a delete
   * and an add, so every path a change touches is named, unless `renames` asks for them as such.
   */
  diff(from: string, to: string, o?: { paths?: string[]; renames?: boolean }): Promise<string>;
  readFileAt(revision: string, path: string): Promise<string | undefined>;
  listFiles(revision: string): Promise<string[]>;
  applyPatch(patch: string, o?: { reverse: true }): Promise<boolean>;
  /** Puts back what the checks changed or created, ignored files aside; whether anything had. */
  discardChanges(): Promise<boolean>;
}

/** Judges a check that exited 0 from its log, or the files it wrote under `root`. */
export type Judge<X = {}> = (o: {
  check: CheckResult;
  log: string;
  root: string;
  plan: Plan<X>;
}) =>
  | Promise<Pick<CheckResult, 'problem' | 'report' | 'measurements'>>
  | Pick<CheckResult, 'problem' | 'report' | 'measurements'>;

/** What a project brings: its stages, layout, rules, runners, judges, reviewers and hooks. */
export interface Profile<X = {}> {
  /** Names the job in labels, messages and its state directory. */
  name: string;
  /** In order; each kind of check a stage's plan must have, and what it must run. */
  stages: { name: Stage; checks: Record<string, string[]> }[];
  /** Check kinds grouped from cheapest to most expensive. Bench checks run alone at the end. */
  checkGroups: string[][];
  /** Plugin-owned environment for checks and reviewer trials. */
  checkEnv?: Record<string, string>;
  /** The language ported from and to; the divergence fields are their lowercase names. */
  languages: { from: string; to: string };
  classify(path: string): 'build' | 'rule' | 'generated' | 'test' | 'source';
  /** The text outside the tests a source file holds, where its language puts tests there. */
  stripTests?(path: string, text: string): string | undefined;
  /** An added line that switches a test off. */
  disabledTestPattern: RegExp;
  rules: Rule[];
  /** The files of the {@link classify} `rule`, as reviewers read them. */
  ruleFiles: string;
  /** What a reproduction may run: a `*` stands for a word. */
  testRunners: string[];
  /** Whether a reproduction command only runs tests with one of {@link testRunners}. */
  isTestCommand(command: string): boolean;
  judges: Record<string, Judge<X>>;
  reviewers: Reviewer[];
  /** What the plan gets wrong about the repository at `base`, once it is well formed. */
  checkPlan?(plan: Plan<X>, o: { root: string; vcs: Vcs; base: string }): Promise<string[]>;
  /** What else rejects a claim before anything runs. */
  checkClaim?(o: {
    root: string;
    vcs: Vcs;
    plan: Plan<X>;
    stage: Stage;
    base: string;
    candidate: string;
    files: FileChange[];
  }): Promise<string[]>;
  /** What reviewers of a stage must look at in its diff that the core does not know. */
  describeChange?(files: FileChange[]): string | undefined;
  /** Sections of the plan the core does not know, as reviewers and PRs read them. */
  describePlan?(plan: Plan<X>): string;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #12458** (2026-11-29): **[BUG] Flex TAG INDEXEMPTY GC can add empty-valued documents to a nonempty TAG result**
  *Symptoms*: **Describe the bug**  On Redis Software Flex with Search on Flash, a TAG field declared with `INDEXEMPTY` returned an empty-valued HASH for a nonempty TAG query after native index GC. Before GC the query returned only the correct nonempty document; the HASH values did not change.  This was reproduced on Software/Flex only, not Redis Community. Please route to the appropriate Software/Flex component if the fix belongs outside this repository.  **Captured reproduction sequence**  These names are sanitized; no backend connection details or credentials are included.  1. On a dedicated empty Flex database with Search on Flash, create an `ON HASH` index for a unique prefix, schema `f TAG SEPARATOR <U+001F> CASESENSITIVE INDEXEMPTY`. 2. Write HASHes in this order: `empty` with `f=""`, `redis` with `f="redis"`, then `deleted` with `f="search"`. 3. Delete `deleted`. Before GC: `*` returns `empty, redis`; `@f:{redis}` returns only `redis`; `@f:{search}` returns no documents; `@f:{""}` returns only `empty`. 4. Run a native index GC cycle in the isolated test fixture. The captured GC invocation completed successfully. 5. After GC, `@f:{redis}` returns both `empty` and `redis`. `HGET empty f` still returns the empty string. The all-document query still returns the same two surviving HASHes; the deleted `search` value still has no match.  We have not established how frequently an ordinary workload reaches this state or reproduced it on a newer supported Software build.  **Expected behavior

- **Issue #12186** (2026-11-04): **[BUG] FLOAT32 COSINE search returns distance -1 for an identical nonzero subnormal vector**
  *Symptoms*: **Describe the bug**  A `FLOAT32` vector index using the `COSINE` distance metric returns a distance of `-1` when an identical, finite, nonzero subnormal vector is used as both the stored vector and the query vector.  For an identical nonzero vector, the cosine similarity should be `1` and the cosine distance should be `0`. Instead, the returned distance is `-1`, which is outside the expected cosine-distance range and can affect ranking and threshold filtering.  The input value is the smallest positive nonzero IEEE-754 float32 value:  ```text t = 1.401298464324817e-45 vector = [t, t] ```  The result was reproduced consistently.  **To Reproduce**  1. Start Redis Stack:  ```bash docker run --rm --name redis-cosine-repro -p 6379:6379 redis/redis-stack-server:latest ```  2. Install the Python client:  ```bash python -m pip install redis ```  3. Save and run the following script:  ```python import struct import uuid  import redis   client = redis.Redis(host="127.0.0.1", port=6379)  suffix = uuid.uuid4().hex[:8] index_name = f"idx_cosine_subnormal_{suffix}" key_prefix = f"cosine_subnormal_{suffix}:" point_key = f"{key_prefix}0"  # IEEE-754 binary32 bit pattern 0x00000001: # the smallest positive, nonzero float32 value. tiny = struct.unpack("<f", struct.pack("<I", 1))[0]  # The stored vector and query vector are identical. vector_blob = struct.pack("<ff", tiny, tiny)  try:     client.execute_command(         "FT.CREATE",         index_name,         "ON", "HASH",         "PREFIX", "1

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

### Incident Patch 1: `e5f5e44e` (2026-12-03)
**Commit Message**: [MOD-20694][MOD-12881] Stop the coordinator on memory pressure (#12388)

* Add a debug hook that times out one process's queries

FT.DEBUG FORCE_TIMEOUT AT_CALL <n> makes the n-th query that arms a clock
deadline on this process start already timed out, so a test can time out one
shard of a cluster and get the policy's genuine ON_TIMEOUT outcome. Only
queries whose timeout is a clock deadline are forced; the blocked-client
timeout is left to its own callback.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Stop the coordinator FT.SEARCH on memory pressure

The coordinator reads memory before it keeps each shard reply in the fan-out,
while it merges the replies, and before it replies. A stop in the fan-out
discards the replies that land after it and the reducer merges the ones
already kept. ON_OOM RETURN replies the rows merged so far with the
coordinator OOM warning, ON_OOM FAIL replies the OOM error, and a timeout
callback that owns the reply keeps its timeout outcome.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Stop coordinator FT.AGGREGATE shard streams on memory pressure

The coordinator reads memory before it takes each shard reply from the stream
and, on the

**File**: `src/coord/dist_aggregate.c` (modified, +13/-2)
```diff
@@ -324,6 +324,7 @@ static void rpnetCreateIterator(RPNet *nc) {
     .cbPrivateData = iterCtx,
     .cbPrivateDataDestructor = aggregateIteratorContext_Free,
     .commandModifier = cmdModifier,
+    .memoryCheckpoint = true,
   });
   nc->cmd = replyShape;
 
@@ -348,8 +349,9 @@ static int rpnetNext_Start(ResultProcessor *rp, SearchResult *r) {
   SyncPoint_WaitUntil(SYNC_POINT_BEFORE_RPNET_START, areq_timed_out, nc->areq);
 #endif
 
-  // Check if the request timed out before starting the iterator
-  if (QueryRequestLimits_IsBlockedClientTimedOut(&nc->areq->base.limits)) {
+  // Check if the request timed out or was stopped before starting the iterator
+  if (QueryRequestLimits_IsMemoryStopped(&nc->areq->base.limits) ||
+      QueryRequestLimits_IsBlockedClientTimedOut(&nc->areq->base.limits)) {
     return RS_RESULT_STOPPED;
   }
 
@@ -409,6 +411,15 @@ static void executeAggregateDeferred(void *arg) {
       qctx->totalResults = totalResults;
     }
 
+    // The plan may never read the iterator (LIMIT 0 0), so publish its memory stop here.
+    RPNet_MemoryShouldStop(nc);
+    // Such a plan ends EOF, which ApplyOomStop leaves as is, so a requested OOM stop puts its
+    // warning on the reply here. Under ON_OOM FAIL the buffering pipeline sees the stop and fails.
+    if (QueryRequestLimits_IsMemoryStopped(&r->base.limits) &&
+        r->base.reqConfig.oomPolicy != OomPolicy_Fail) {
+      QueryError_SetQueryOOMWarning(qctx->err);
+    }
+
     if (AREQ_RequestFlags(r) & QEXEC_F_IS_CURSOR) {
       // Cursor path: AREQ_StartCursor stashes the AREQ on the new Cursor and
       // emits the first chunk via runCursor. Not routed through executePlan
```

**File**: `src/coord/dist_utils.c` (modified, +59/-5)
```diff
@@ -21,8 +21,10 @@
 #include "redismodule.h"
 #include "rmr/rmr.h"
 #include "rmutil/rm_assert.h"
+#include "query_memory.h"
+#include "debug_commands.h"
 
-static bool getCursorCommand(long long cursorId, MRCommand *cmd, MRIteratorCtx *ctx, bool shardTimedOut);
+static bool getCursorCommand(long long cursorId, MRCommand *cmd, MRIteratorCtx *ctx, bool stopRead);
 
 // Helper function to extract total_results from a shard reply
 // Returns true if total_results was found, false otherwise
@@ -60,6 +62,34 @@ bool extractTotalResults(MRReply *rep, MRCommand *cmd, long long *out_total) {
   return false;
 }
 
+bool ShardReply_ReportsOom(const MRCommand *cmd, MRReply *rep) {
+  if (MRReply_Type(rep) == MR_REPLY_ERROR) {
+    return QueryError_GetCodeFromMessage(MRReply_String(rep, NULL)) ==
+           QUERY_ERROR_CODE_OUT_OF_MEMORY;
+  }
+  if (MRReply_Type(rep) == MR_REPLY_STRING || MRReply_Type(rep) == MR_REPLY_STATUS) {
+    const char *str = MRReply_String(rep, NULL);
+    return str && !strcmp(str, QUERY_WOOM_SHARD);
+  }
+  if (cmd->protocol != 3 || MRReply_Type(rep) != MR_REPLY_ARRAY) {
+    return false;
+  }
+  MRReply *meta = MRReply_ArrayElement(rep, 0);
+  if (meta && cmd->forProfiling && MRReply_Type(meta) == MR_REPLY_MAP) {
+    meta = MRReply_MapElement(meta, "results");  // profile has an extra level
+  }
+  MRReply *warnings =
+      meta && MRReply_Type(meta) == MR_REPLY_MAP ? MRReply_MapElement(meta, "warning") : NULL;
+  const size_t len = warnings ? MRReply_Length(warnings) : 0;
+  for (size_t i = 0; i < len; i++) {
+    const char *str = MRReply_String(MRReply_ArrayElement(warnings, i), NULL);
+    if (str && !strcmp(str, QUERY_WOOM_SHARD)) {
+      return true;
+    }
+  }
+  return false;
+}
+
 // Cursor callback for network responses.
 // Handles DEL commands, error replies, reply structure assertions,
 // cursor continuation, and reply fan-in to the channel.
@@ -80,6 +110,9 @@ void netCursorCallback(MRIteratorCallbackCtx *ctx, MRReply *rep) {
     const char* error = MRReply_String(rep, NULL);
     RedisModule_Log(RSDummyContext, "notice", "Coordinator got an error '%.*s' from a shard", GetRedisErrorCodeLength(error), error);
     RedisModule_Log(RSDummyContext, "verbose", "Shard error: %s", error);
+    // Before the push, so a reader that pops this reply sees the count.
+    if (ShardReply_ReportsOom(cmd, rep))
+      MRIterator_CountShardOomReply(MRIteratorCallback_GetIterator(ctx));
     MRIteratorCallback_AddReply(ctx, rep); // to be picked up by getNextReply
     MRIteratorCallback_Done(ctx, 1);
     return;
@@ -171,12 +204,31 @@ void netCursorCallback(MRIteratorCallbackCtx *ctx, MRReply *rep) {
     }
   }
 
+  // Without a cursor every reply is resent at once, so replies pile up in the channel while the
+  // reader is slower than the shards: read memory once per reply, and on pressure stop resending.
+  // This reply is kept; the reader stops its request.
+  MRIteratorCtx *itCtx = MRIteratorCallback_GetCtx(ctx);
+  if (cursorId != CURSOR_EOF && !cmd->forCursor && !cmd->forProfiling &&
+      MRIteratorCallback_HasMemoryCheckpoint(ctx) && !MRIteratorCallback_GetTimedOut(itCtx) &&
+      !MRIterator_IsMemoryStopped(MRIteratorCallback_GetIterator(ctx))) {
+#ifdef ENABLE_ASSERT
+    SyncPoint_Wait(SYNC_POINT_BEFORE_CURSOR_RESEND_CHECKPOINT);
+#endif
+    if (QueryMemory_CheckpointExact(NULL)) {
+      MRIteratorCallback_SetMemoryStopped(ctx);
+    }
+  }
+
+  // Before the push, as for an error reply.
+  if (ShardReply_ReportsOom(cmd, rep)) MRIterator_CountShardOomReply(MRIteratorCallback_GetIterator(ctx));
   // Push the reply down the chain, to be picked up by getNextReply
   MRIteratorCallback_AddReply(ctx, rep); // take ownership of the reply
 
   // rewrite and resend the cursor command if needed
   // should only be determined based on the cursor and not on the set of results we get
-  if (!getCursorCommand(cursorId, cmd, MRIteratorCallback_GetCtx(ctx), shardTimedOut)) {
+  if (!getCursorCommand(
+          cursorId, cmd, MRIteratorCallback_GetCtx(ctx),
+          shardTimedOut || MRIterator_IsMemoryStopped(MRIteratorCallback_GetIterator(ctx)))) {
     MRIteratorCallback_Done(ctx, 0);
   } else if (cmd->forCursor) {
     MRIteratorCallback_ProcessDone(ctx);
@@ -187,16 +239,18 @@ void netCursorCallback(MRIteratorCallbackCtx *ctx, MRReply *rep) {
 
 // Get cursor command using a cursor id and an existing aggregate command
 // Returns true if the cursor is not done (i.e., not depleted)
-static bool getCursorCommand(long long cursorId, MRCommand *cmd, MRIteratorCtx *ctx, bool shardTimedOut) {
+static bool getCursorCommand(long long cursorId, MRCommand *cmd, MRIteratorCtx *ctx,
+                             bool stopRead) {
   if (cursorId == CURSOR_EOF) {
     // Cursor was set to 0, end of reply chain. cmd->depleted will be set in `MRIteratorCallback_Done`.
     return false;
   }
 
   RS_LOG_ASSERT(cmd->num >= 2, "Invalid command?!");
 
-  // Check if the coordinator experience
```

**File**: `src/coord/dist_utils.h` (modified, +5/-0)
```diff
@@ -37,6 +37,11 @@ static inline bool isRespSchemaReply(const MRReply *rows) {
 // errors, and pushes replies onto the iterator channel.
 void netCursorCallback(MRIteratorCallbackCtx *ctx, MRReply *rep);
 
+// A shard reply that reports an OOM: an OOM error, a hybrid mapping-stage shard OOM warning
+// string, or a RESP3 reply whose warnings hold the shard OOM warning. RESP2 replies carry no
+// warnings.
+bool ShardReply_ReportsOom(const MRCommand *cmd, MRReply *rep);
+
 // Helper function to extract total_results from a shard reply.
 // Returns true if total_results was found, false otherwise.
 bool extractTotalResults(MRReply *rep, MRCommand *cmd, long long *out_total);
```

**File**: `src/coord/hybrid/hybrid_cursor_mappings.c` (modified, +15/-0)
```diff
@@ -38,6 +38,13 @@ static inline MRReply *clusterQueryErrorReply(void) {
   return MRReply_CreateError(CLUSTER_QUERY_ERROR, strlen(CLUSTER_QUERY_ERROR));
 }
 
+// Flags a shard's OOM on both read streams before it is pushed into them, as netCursorCallback
+// does for their row replies (see MRIterator_CountShardOomReply).
+static void flagShardOom(HybridArmingCtx *ctx) {
+  MRIterator_CountShardOomReply(ctx->searchIt);
+  MRIterator_CountShardOomReply(ctx->vsimIt);
+}
+
 // Forward mapping-stage warnings into the read streams, where each subquery's
 // RPNet folds them (see processHybridMappingWarning in rpnet.c). Pushed one
 // bare string reply per warning — a top-level string is unambiguous in a read
@@ -55,6 +62,10 @@ static void forwardWarnings(HybridArmingCtx *ctx, MRReply *warnings) {
       MRIterator_PushReply(target, warning);
       continue;
     }
+    if (QueryWarningCode_GetCodeFromMessage(warning_str) ==
+        QUERY_WARNING_CODE_OUT_OF_MEMORY_SHARD) {
+      flagShardOom(ctx);
+    }
     // Clone before pushing the original: a push hands ownership to the
     // reader, which may free it concurrently.
     MRReply *clone = MRReply_Clone(warning);
@@ -90,6 +101,10 @@ static void armShardReads(HybridArmingCtx *ctx, uint16_t shardIdx, long long sea
 // the resolving side's channel unblock cannot beat the error into the reader.
 // Consumes the error reply.
 static void failShardReads(HybridArmingCtx *ctx, uint16_t shardIdx, MRReply *error) {
+  if (QueryError_GetCodeFromMessage(MRReply_String(error, NULL)) ==
+      QUERY_ERROR_CODE_OUT_OF_MEMORY) {
+    flagShardOom(ctx);
+  }
   MRIterator_PushReply(ctx->searchIt, MRReply_Clone(error));
   MRIterator_PushReply(ctx->vsimIt, error);
   MRIterator_ResolveShard(ctx->searchIt, shardIdx, 1);
```

**File**: `src/coord/rmr/rmr.c` (modified, +42/-1)
```diff
@@ -23,6 +23,7 @@
 #include "reply_macros.h"
 #include "redismodule.h"
 #include "module.h"
+#include "query_memory.h"
 #include "cluster.h"
 #include "chan.h"
 #include "rq.h"
@@ -282,6 +283,14 @@ static void fanoutCallback(redisAsyncContext *c, void *r, void *privdata) {
 static void searchFanoutCallback(redisAsyncContext *c, void *r, void *privdata) {
   MRCtx *ctx = privdata;
   if (!MRCtx_IsAborted(ctx)) {
+    // Failed sends and error replies hold no rows; they reach the reducer as before.
+    // Every shard reply is held until the last one lands, so memory is read once per reply.
+    if (r && MRReply_Type(r) != MR_REPLY_ERROR &&
+        QueryMemory_CheckpointExact(&((searchRequestCtx *)ctx->privdata)->base.limits)) {
+      // The reducer still owns the reply: count this one as errored and complete as usual.
+      MRReply_Free(r);
+      r = NULL;
+    }
     fanoutCallback(c, r, privdata);
     return;
   }
@@ -630,6 +639,9 @@ struct MRIteratorCtx {
   short pending;    // Number of shards with more results (not depleted)
   short inProcess;  // Number of currently running commands on shards
   bool timedOut;    // whether the coordinator experienced a timeout
+  bool memoryCheckpoint;
+  bool memoryStopped;        // set by the IO thread or the reader, read by both
+  uint32_t shardOomReplies;  // counted on the IO thread, read by the reader
   // reference counter of the iterator.
   // When it reaches 0, both readers and the writer agree that the iterator can be released
   int8_t itRefCount;
@@ -707,6 +719,30 @@ bool MRIteratorCallback_GetTimedOut(MRIteratorCtx *ctx) {
   return __atomic_load_n(&ctx->timedOut, __ATOMIC_ACQUIRE);
 }
 
+bool MRIteratorCallback_HasMemoryCheckpoint(MRIteratorCallbackCtx *ctx) {
+  return ctx->it->ctx.memoryCheckpoint;
+}
+
+void MRIterator_SetMemoryStopped(MRIterator *it) {
+  __atomic_store_n(&it->ctx.memoryStopped, true, __ATOMIC_RELAXED);
+}
+
+void MRIteratorCallback_SetMemoryStopped(MRIteratorCallbackCtx *ctx) {
+  MRIterator_SetMemoryStopped(ctx->it);
+}
+
+bool MRIterator_IsMemoryStopped(MRIterator *it) {
+  return __atomic_load_n(&it->ctx.memoryStopped, __ATOMIC_RELAXED);
+}
+
+void MRIterator_CountShardOomReply(MRIterator *it) {
+  __atomic_add_fetch(&it->ctx.shardOomReplies, 1, __ATOMIC_RELAXED);
+}
+
+uint32_t MRIterator_ShardOomReplies(MRIterator *it) {
+  return __atomic_load_n(&it->ctx.shardOomReplies, __ATOMIC_RELAXED);
+}
+
 void MRIteratorCallback_SetTimedOut(MRIteratorCtx *ctx) {
   // Atomically set the timedOut field of the ctx
   __atomic_store_n(&ctx->timedOut, true, __ATOMIC_RELAXED);
@@ -753,6 +789,10 @@ MRIterator *MRIteratorCallback_GetIterator(MRIteratorCallbackCtx *ctx) {
 
 void MRIteratorCallback_AddReply(MRIteratorCallbackCtx *ctx, MRReply *rep) {
   MRChannel_Push(ctx->it->ctx.chan, rep);
+#ifdef ENABLE_ASSERT
+  // Hit-count only (armed with a short auto-release): tells a test every shard reply is queued.
+  SyncPoint_Wait(SYNC_POINT_SHARD_REPLY_QUEUED);
+#endif
 }
 
 void *MRIteratorCallback_GetPrivateData(MRIteratorCallbackCtx *ctx) {
@@ -878,7 +918,7 @@ void MRIterator_ArmShardCursorRead(MRIterator *it, uint16_t shardIdx, long long
   char buf[24];
   int buf_len = snprintf(buf, sizeof(buf), "%lld", cursorId);
   MRCommand_ReplaceArg(&cbx->cmd, 3, buf, buf_len);
-  if (MRIteratorCallback_GetTimedOut(&it->ctx)) {
+  if (MRIteratorCallback_GetTimedOut(&it->ctx) || MRIterator_IsMemoryStopped(it)) {
     MRCommand_ReplaceArg(&cbx->cmd, 1, "DEL", 3);
     cbx->cmd.rootCommand = C_DEL;
   }
@@ -976,6 +1016,7 @@ static MRIterator *createIterator(MRCommand cmd, const MRIteratorConfig *config)
       .ioRuntime = ioRuntime,
       .privateDataDestructor = config->cbPrivateDataDestructor,
       .commandModifier = config->commandModifier,
+      .memoryCheckpoint = config->memoryCheckpoint,
     },
     .cbxs = rm_new(MRIteratorCallbackCtx),
     .len = 1,
```

**File**: `src/coord/rmr/rmr.h` (modified, +27/-1)
```diff
@@ -10,6 +10,7 @@
 #pragma once
 
 #include <stdbool.h>
+#include <stdint.h>
 #include "util/rs_atomic.h"
 
 #ifdef __cplusplus
@@ -55,7 +56,8 @@ typedef void (*MRCtxFreePrivDataCB)(struct MRCtx *ctx);
 int MR_Fanout(struct MRCtx *ctx, MRReduceFunc reducer, MRCommand cmd);
 
 /* Search fanout uses the caller's blocked client and MRCtx_SetReduceFunction callback,
- * discarding replies after the MRCtx_SetAbortFlag flag is set. */
+ * discarding replies after the MRCtx_SetAbortFlag flag is set, or once the query's memory limit
+ * stops it. The MRCtx private data must be the searchRequestCtx. */
 int MR_FanoutSearch(struct MRCtx *ctx, MRCommand cmd);
 
 /* Initialize the MapReduce engine with a given number of I/O threads and connections per each node in the Cluster */
@@ -196,6 +198,8 @@ typedef void (*MRCommandModifier)(MRCommand *cmd, size_t numShards, void *privat
  *                               other's state (see MRIterator_ArmShardCursorRead)
  *                               must share a runtime so those touches stay on one
  *                               IO thread.
+ * @param memoryCheckpoint       The per-reply callback reads memory before it resends a
+ *                               command (see MRIteratorCallback_HasMemoryCheckpoint).
  */
 typedef struct {
   MRIteratorCallback successCB;
@@ -204,6 +208,7 @@ typedef struct {
   void (*cbPrivateDataDestructor)(void *);
   MRCommandModifier commandModifier;
   IORuntimeCtx *ioRuntime;
+  bool memoryCheckpoint;
 } MRIteratorConfig;
 
 // Trigger all the commands in the iterator to be sent.
@@ -275,6 +280,27 @@ void MRIteratorCallback_SetTimedOut(MRIteratorCtx *ctx);
 
 void MRIteratorCallback_ResetTimedOut(MRIteratorCtx *ctx);
 
+/* Whether the iterator was created with MRIteratorConfig.memoryCheckpoint. */
+bool MRIteratorCallback_HasMemoryCheckpoint(MRIteratorCallbackCtx *ctx);
+
+/* Memory ran short while shard replies were landing: called on the IO thread, which has no
+ * request to stop. No command is resent: shard cursors are deleted as on a timeout. The reader
+ * polls MRIterator_IsMemoryStopped and stops its request. Sticky. The reader's own memory stop
+ * sets the same flag (MRIterator_SetMemoryStopped). */
+void MRIteratorCallback_SetMemoryStopped(MRIteratorCallbackCtx *ctx);
+void MRIterator_SetMemoryStopped(MRIterator *it);
+bool MRIterator_IsMemoryStopped(MRIterator *it);
+
+/* A shard replied an OOM error, or a reply that carries the shard OOM warning (see
+ * ShardReply_ReportsOom). The IO thread counts it before pushing that reply, so a reader that pops
+ * the reply, or any reply pushed after it, also sees the count (the channel lock orders them).
+ * MRIterator_ShardOomReplies covers every such reply received, the ones the reader already consumed
+ * included; a reader that counts the ones it popped can tell those still queued. A count, not a
+ * flag: RETURN warns only for OOM replies a cursor read has not read yet, so queued and read OOM
+ * replies must be told apart. */
+void MRIterator_CountShardOomReply(MRIterator *it);
+uint32_t MRIterator_ShardOomReplies(MRIterator *it);
+
 void MRIteratorCallback_Done(MRIteratorCallbackCtx *ctx, int error);
 
 void MRIteratorCallback_ProcessDone(MRIteratorCallbackCtx *ctx);
```

**File**: `src/coord/rpnet.c` (modified, +98/-8)
```diff
@@ -16,6 +16,7 @@
 
 #include "value_ffi.h"
 #include "rpnet.h"
+#include "query_memory.h"
 #include "rmr/reply.h"
 #include "rmr/rmr.h"
 #include "coord/dist_utils.h"
@@ -121,6 +122,8 @@ static const struct timespec *getAbsTimeout(const RPNet *nc) {
   return QueryRequestLimits_GetClockDeadline(&nc->areq->base.limits);
 }
 
+static int settleShardOom(RPNet *nc);
+
 // Process warnings from nc->current.meta (RESP3 only), then free reply and reset state.
 // Warning handling requires nc->current.meta to be set. Cleanup is done regardless of protocol.
 //
@@ -132,7 +135,8 @@ static const struct timespec *getAbsTimeout(const RPNet *nc) {
 //     coord's own deadline (handled by the strict timeout callback) is the
 //     authoritative stop signal.
 //   - TimeoutPolicy_Return / TimeoutPolicy_Fail: a shard timeout
-//     bails the coord pipeline early by returning RS_RESULT_STOPPED.
+//     bails the coord pipeline early by returning RS_RESULT_STOPPED, or
+//     RS_RESULT_ERROR when a shard's OOM outranks it (see settleShardOom).
 static int processWarningsAndCleanup(RPNet *nc, bool is_resp3) {
   bool shard_timed_out = false;
   // Check for warnings (resp3 only)
@@ -169,12 +173,39 @@ static int processWarningsAndCleanup(RPNet *nc, bool is_resp3) {
   RPNet_resetCurrent(nc);
 
   if (shard_timed_out && nc->areq->base.limits.timeout.config.timeoutPolicy != TimeoutPolicy_ReturnStrict) {
-    return RS_RESULT_STOPPED;
+    return settleShardOom(nc);
   }
 
   return RS_RESULT_OK;
 }
 
+// Whether a shard's OOM outranks a shard timeout read under ON_OOM FAIL: judged on every reply
+// received so far (MRIterator_ShardOomReplies), whether still queued or already consumed.
+static bool shardOomFails(const RPNet *nc) {
+  return nc->it && nc->areq->base.reqConfig.oomPolicy == OomPolicy_Fail &&
+         MRIterator_ShardOomReplies(nc->it) > 0;
+}
+
+// A shard's timeout warning ends the stream, but an OOM any shard replied outranks it: under
+// ON_OOM FAIL the request fails with the OOM error. Under RETURN the OOM warning is kept next to
+// the timeout one for an OOM reply still queued; one already popped warned in the chunk that read
+// it, and shard OOM warnings are per chunk. Returns RS_RESULT_ERROR when the request failed, else
+// RS_RESULT_STOPPED.
+static int settleShardOom(RPNet *nc) {
+  if (!nc->it || nc->areq->base.reqConfig.oomPolicy == OomPolicy_Ignore) {
+    return RS_RESULT_STOPPED;
+  }
+  QueryError *err = AREQ_QueryProcessingCtx(nc->areq)->err;
+  if (shardOomFails(nc)) {
+    QueryError_SetCode(err, QUERY_ERROR_CODE_OUT_OF_MEMORY);
+    return RS_RESULT_ERROR;
+  }
+  if (MRIterator_ShardOomReplies(nc->it) > nc->shardOomRepliesPopped) {
+    QueryError_SetQueryOOMWarning(err);
+  }
+  return RS_RESULT_STOPPED;
+}
+
 // True when a popped reply is a mapping-stage warning injected into a hybrid
 // stream by the arming fan-out callback (see forwardWarnings in
 // hybrid_cursor_mappings.c): a bare warning string. The stream's other replies
@@ -210,6 +241,10 @@ static int processHybridMappingWarning(RPNet *nc, const char *warning_str) {
     case QUERY_WARNING_CODE_TIMED_OUT:
       nc->areq->stateflags |= QEXEC_S_SHARD_TIMED_OUT_WARNING;
       if (nc->areq->base.limits.timeout.config.timeoutPolicy == TimeoutPolicy_Fail) {
+        if (shardOomFails(nc)) {
+          QueryError_SetCode(err, QUERY_ERROR_CODE_OUT_OF_MEMORY);
+          return RS_RESULT_ERROR;
+        }
         return RS_RESULT_STOPPED;
       }
       break;
@@ -409,6 +444,7 @@ int getNextReply(RPNet *nc) {
     accumulateSince(&nc->breakdown.waitTime, &waitStart);
     if (root) nc->breakdown.replies++;
   }
+  if (root && ShardReply_ReportsOom(&nc->cmd, root)) nc->shardOomRepliesPopped++;
 
   if (root == NULL) {
     RPNet_resetCurrent(nc);
@@ -506,8 +542,8 @@ int getNextReply(RPNet *nc) {
     RedisModule_Log(RSDummyContext, "verbose", "An empty reply was received from a shard");
     int ret = processWarningsAndCleanup(nc, nc->cmd.protocol == 3);
 
-    if (ret == RS_RESULT_STOPPED) {
-      return RS_RESULT_STOPPED;
+    if (ret != RS_RESULT_OK) {
+      return ret;
     }
   }
 
@@ -583,6 +619,25 @@ void RPNet_resetCurrent(RPNet *nc) {
     nc->current.meta = NULL;
 }
 
+// Memory, before each fetch of a shard reply: the IO thread's read (MRIterator_IsMemoryStopped)
+// or this one. Requests the memory stop and wakes its channel. A hybrid subquery stop is mapped
+// by HybridRequest_ApplyOomStop; FT.PROFILE's profile collection ends its drain on the stop.
+bool RPNet_MemoryShouldStop(RPNet *nc) {
+  QueryRequestLimits *limits = &nc->areq->base.limits;
+  if (!nc->it || QueryRequestLimits_IsMemoryStopped(limits) ||
+      QueryRequestLimits_IsBlockedClientTimedOut(limits)) {
+    return false;
+  }
+  if (MRIterator_IsMemoryStopped(nc->it)) {
+    QueryRequestLimits_RequestMemoryStop(limits);
+  } else if (!QueryMemory_CheckpointExact(limits)) {
+    return false;
+  }
+  // Every stop requester wakes the channel, whoever p
```

**File**: `src/coord/rpnet.h` (modified, +9/-0)
```diff
@@ -58,6 +58,10 @@ typedef struct {
   // finishSendChunk.
   bool withCount;
 
+  // The popped replies that reported a shard OOM (ShardReply_ReportsOom), counted against
+  // MRIterator_ShardOomReplies to tell whether one is still queued.
+  uint32_t shardOomRepliesPopped;
+
   // Drain-only mode: rpnetNext pops already-queued replies without blocking
   // and treats an empty channel as EOF. Set by RETURN-STRICT main-thread
   // serialization after BG has exited the pipeline, so a plain bool is safe.
@@ -103,6 +107,11 @@ void RPNet_resetCurrent(RPNet *nc);
 int rpnetNext(ResultProcessor *self, SearchResult *r);
 int rpnetNext_EOF(ResultProcessor *self, SearchResult *r);
 
+// Requests the memory stop when memory is under pressure and wakes the request's channel.
+// Returns true only when this call requested the stop; false if already memory-stopped or the
+// blocked client timed out. The WITHCOUNT worker calls it too (a LIMIT 0 0 pager never reads).
+bool RPNet_MemoryShouldStop(RPNet *nc);
+
 #ifdef ENABLE_ASSERT
 // Exercises the decoder's validation and mapping with synthetic shard chunks.
 bool RPNet_DebugPrepareRespSchema(RPNet *nc, MRReply *chunk, uint16_t maxColumns);
```

---

### Incident Patch 2: `01329343` (2026-12-03)
**Commit Message**: Speed up Miri test fixtures (#12740)

* Reduce Miri test harness and fixture overhead

Split iterator integration suites to avoid recompiling unrelated test modules
for every Miri nextest case. Keep exhaustive resume matrices as independent
cases and shrink interpreted fixtures around the same semantic boundaries.

Use bulk byte checks and linear split-edge fixture discovery, and bound
redundant numeric fixture repetition. Preserve native inputs, test limits,
Miri checks, and existing exclusions.

Co-authored-by: Amp <[REDACTED_EMAIL]>
Amp-Thread-ID: https://ampcode.com/threads/T-01a23731-8252-714f-b986-59afeb4747c0

* Share resume matrix and preserve Miri harness lint settings

Reuse the same child position/outcome template without recompiling it in unrelated test binaries. Distinguish integration binary names from their modules and retain the previous Miri-only unused-helper expectations in the moved inverted-index suite.

Co-authored-by: Amp <[REDACTED_EMAIL]>
Amp-Thread-ID: https://ampcode.com/threads/T-01a23731-8252-714f-b986-59afeb4747c0

* Consolidate iterator resume comparison fixtures

Use one comparison of the transition outcome, published aggregate and unread tail for un

**File**: `src/redisearch_rs/inverted_index/src/test_utils.rs` (modified, +44/-0)
```diff
@@ -14,6 +14,50 @@ use rqe_core::FieldMask;
 
 use index_result::{RSIndexResult, RSOffsetSlice};
 
+/// Use the real codec with smaller blocks so interpreted fixtures can cross the same
+/// block boundaries without filling production-sized blocks.
+#[cfg(miri)]
+pub struct SmallBlocks<E, const ENTRIES: u16>(std::marker::PhantomData<E>);
+
+#[cfg(miri)]
+impl<E: crate::Encoder, const ENTRIES: u16> SmallBlocks<E, ENTRIES> {
+    /// Keep the fixture's encoded blocks but use the original codec's index type,
+    /// so readers that require a concrete encoding can read it too.
+    /// Only for fixture construction: the returned index has a fresh identity.
+    pub fn into_inner(index: crate::InvertedIndex<Self>) -> crate::InvertedIndex<E> {
+        let mut inner = crate::InvertedIndex::new(index.flags);
+        inner.blocks = index.blocks;
+        inner.n_unique_docs = index.n_unique_docs;
+        inner.gc_marker = index.gc_marker;
+        inner.expiration = index.expiration;
+        inner
+    }
+}
+
+#[cfg(miri)]
+impl<E: crate::Encoder, const ENTRIES: u16> crate::Encoder for SmallBlocks<E, ENTRIES> {
+    type Delta = E::Delta;
+    const ALLOW_DUPLICATES: bool = E::ALLOW_DUPLICATES;
+    const RECOMMENDED_BLOCK_ENTRIES: u16 = ENTRIES;
+
+    fn encode<W: std::io::Write + std::io::Seek>(
+        writer: W,
+        delta: Self::Delta,
+        record: &RSIndexResult,
+    ) -> std::io::Result<usize> {
+        E::encode(writer, delta, record)
+    }
+
+    fn delta_base(block: &crate::IndexBlock) -> crate::DocId {
+        E::delta_base(block)
+    }
+}
+
+#[cfg(miri)]
+impl<E: crate::DecodedBy, const ENTRIES: u16> crate::DecodedBy for SmallBlocks<E, ENTRIES> {
+    type Decoder = E::Decoder;
+}
+
 /// Wrapper around `index_result::RSIndexResult` ensuring the offsets
 /// pointer used internally stays valid for the duration of the test or bench.
 #[derive(Debug)]
```

**File**: `src/redisearch_rs/inverted_index/src/tests/expiration_bit.rs` (modified, +9/-5)
```diff
@@ -14,10 +14,14 @@
 //! are agnostic to how producers derive it; they check that reads (sequential and
 //! seek) and GC re-encoding recover the right bit per entry.
 
+#[cfg(not(miri))]
+use crate::codec::numeric::Numeric;
 use crate::codec::{
-    doc_ids_only::DocIdsOnly, fields_only::FieldsOnly, numeric::Numeric,
-    raw_doc_ids_only::RawDocIdsOnly,
+    doc_ids_only::DocIdsOnly, fields_only::FieldsOnly, raw_doc_ids_only::RawDocIdsOnly,
 };
+// Cross byte boundaries in each bitset, and keep the block count unchanged.
+#[cfg(miri)]
+type Numeric = crate::test_utils::SmallBlocks<crate::codec::numeric::Numeric, 10>;
 use crate::{IndexReader, InvertedIndex, RepairContext, index::ExpirationBits};
 use ffi::{
     IndexFlags_Index_DocIdsOnly, IndexFlags_Index_StoreFieldFlags, IndexFlags_Index_StoreNumeric,
@@ -122,7 +126,7 @@ fn first_expiration_covers_earlier_blocks() {
 
 /// Add records with the given (doc_id, has_expiration) and assert a sequential
 /// read recovers both, for an encoder built from `build`.
-fn assert_sequential_roundtrip<E: crate::Encoder + crate::Decoder>(
+fn assert_sequential_roundtrip<E: crate::Encoder + crate::DecodedBy>(
     flags: ffi::IndexFlags,
     entries: &[(DocId, bool)],
     build: impl Fn(DocId, bool) -> RSIndexResult<'static>,
@@ -459,8 +463,8 @@ fn numeric(doc_id: DocId, has_exp: bool) -> RSIndexResult<'static> {
 #[test]
 fn numeric_seek_reports_expiration_bit_across_blocks() {
     let mut ii = InvertedIndex::<Numeric>::new(IndexFlags_Index_StoreNumeric);
-    // Six blocks' worth of docs, small enough for miri. Every third doc in the upper half has a
-    // TTL, so the lower three blocks have no bitset and the upper three do.
+    // Every third doc in the upper half has a TTL, so the lower three blocks have no
+    // bitset and the upper three do.
     let per_block = DocId::from(<Numeric as crate::Encoder>::RECOMMENDED_BLOCK_ENTRIES);
     let last = 6 * per_block;
     let has_exp = |doc_id: DocId| doc_id > last / 2 && doc_id.is_multiple_of(3);
```

**File**: `src/redisearch_rs/inverted_index/tests/integration/codec/numeric.rs` (modified, +17/-9)
```diff
@@ -745,25 +745,33 @@ fn decimal_decodes_the_same_with_and_without_trailing_bytes() {
             let (record, delta, value) = handmade_decimal(delta_bytes, mantissa_bytes);
             // Every length from the record alone to enough for the widest load. The trailing
             // bytes are all ones, so any of them leaking into a field changes the result.
-            for trailing in 0..=16 {
+            // Under Miri keep every field width, but only the empty/full tail and both
+            // sides of the 16-byte load boundary (the header is read separately).
+            let first_full_window = 17 - record.len();
+            for trailing in (0..=16).filter(|&n| {
+                !cfg!(miri)
+                    || n == 0
+                    || n == 16
+                    || n == first_full_window
+                    || n + 1 == first_full_window
+            }) {
                 let mut buf = record.clone();
                 buf.resize(record.len() + trailing, 0xff);
                 let mut cursor = Cursor::new(buf.as_slice());
 
                 let decoded =
                     Numeric::decode_new(&mut cursor, base).expect("to decode numeric record");
 
-                let case = format!(
+                assert_eq!(
+                    (
+                        decoded.doc_id,
+                        decoded.as_numeric().unwrap().to_bits(),
+                        cursor.position(),
+                    ),
+                    (base + delta, value.to_bits(), record.len() as u64),
                     "delta bytes: {delta_bytes}, mantissa bytes: {mantissa_bytes}, \
                      trailing bytes: {trailing}"
                 );
-                assert_eq!(decoded.doc_id, base + delta, "{case}");
-                assert_eq!(
-                    decoded.as_numeric().unwrap().to_bits(),
-                    value.to_bits(),
-                    "{case}"
-                );
-                assert_eq!(cursor.position(), record.len() as u64, "{case}");
             }
         }
     }
```

**File**: `src/redisearch_rs/rqe_iterators/tests/integration/contract_checker.rs` (modified, +16/-0)
```diff
@@ -28,6 +28,22 @@ use rqe_iterators_test_utils::{
     ContractChecker, MockContext, assert_current_contract, assert_current_contract_via_skip_to,
 };
 
+const CONTRACT_DOCS: [DocId; 5] = [10, 20, 30, 50, 80];
+
+#[test]
+fn mock_upholds_current_contract() {
+    let mut it = crate::utils::Mock::new(CONTRACT_DOCS);
+    assert_eq!(assert_current_contract(&mut it), CONTRACT_DOCS);
+    assert_current_contract_via_skip_to(&mut it, 81);
+}
+
+#[test]
+fn mock_vec_upholds_current_contract() {
+    let mut it = crate::utils::MockVec::new(CONTRACT_DOCS.to_vec());
+    assert_eq!(assert_current_contract(&mut it), CONTRACT_DOCS);
+    assert_current_contract_via_skip_to(&mut it, 81);
+}
+
 #[test]
 fn well_behaved_iterator_passes_transparently() {
     let mut it = ContractChecker::new(IdListSorted::new(vec![10, 20, 30, 50, 80]));
```

**File**: `src/redisearch_rs/rqe_iterators/tests/integration/id_list.rs` (modified, +2/-0)
```diff
@@ -170,6 +170,8 @@ fn skip_to(#[case] case: &[u64]) {
 /// Skip between any (ordered) pair of IDs in the list, testing all combinations
 #[apply(id_cases)]
 fn skip_between_any_pair(#[case] case: &[u64]) {
+    #[cfg(miri)]
+    let case = &case[..case.len().min(16)];
     if case.len() < 2 {
         return;
     }
```

**File**: `src/redisearch_rs/rqe_iterators/tests/integration/intersection.rs` (modified, +25/-135)
```diff
@@ -1494,6 +1494,8 @@ fn revalidate_at_eof_ignores_a_substituted_result() {
 
 mod via_resume {
     use super::*;
+    use crate::resume::{Outcome, assert_paths_agree, children};
+    use crate::utils::drain_doc_ids as drain;
     use rqe_iterators::{ResumeOutcome, TypeErasedRQEIterator};
     use rqe_iterators_test_utils::{ResumeOutcomeExt, revalidate_via_resume};
 
@@ -2592,47 +2594,6 @@ mod via_resume {
         );
     }
 
-    /// The outcome shape the legacy and resume paths share, for the differential
-    /// tests below.
-    #[derive(Debug, PartialEq, Eq)]
-    enum Outcome {
-        Ok,
-        Moved,
-        Aborted,
-        Failed,
-    }
-
-    /// Read `it` to completion, collecting the doc ids it yields.
-    fn drain<'index>(it: &mut impl RQEIterator<'index>) -> Vec<DocId> {
-        let mut seen = Vec::new();
-        while let Some(doc) = it.read().expect("read failed") {
-            seen.push(doc.doc_id);
-        }
-        seen
-    }
-
-    /// What an intersection publishes as its `current()` right after the
-    /// transition — the result a parent emits on `Moved` or keeps on `Ok`
-    /// without reading.
-    #[derive(Debug, PartialEq, Eq)]
-    struct Published {
-        doc_id: DocId,
-        freq: u32,
-        field_mask: rqe_core::FieldMask,
-        entries: usize,
-        metrics: usize,
-    }
-
-    fn published<'index>(it: &mut impl RQEIterator<'index>) -> Option<Published> {
-        it.current().map(|r| Published {
-            doc_id: r.doc_id,
-            freq: r.freq,
-            field_mask: r.field_mask,
-            entries: r.as_aggregate().map_or(0, |aggregate| aggregate.len()),
-            metrics: r.metrics.len(),
-        })
-    }
-
     /// The states a child error or an in-place move leaves behind, where
     /// `revalidate` refreshes or re-seeks: `resume` must take the same
     /// decision and publish the same result.
@@ -2712,103 +2673,32 @@ mod via_resume {
         );
     }
 
-    /// Drive `build()` through the legacy `revalidate` and through
-    /// `suspend`/`resume`, and require both to agree on the outcome, on the
-    /// result published at the new position, *and* on everything read
-    /// afterwards. `what` names the scenario in the failure.
-    #[track_caller]
-    fn assert_paths_agree<'index>(
-        what: &str,
-        guard: &index_spec::IndexSpecReadGuard<'index>,
-        build: impl Fn() -> Box<Intersection<'index, TypeErasedRQEIterator<'index>>>,
-    ) {
-        use rqe_iterators::{RQEIteratorBoxed, RQESuspendedIterator};
-
-        let mut legacy = build();
-        let legacy_outcome = match legacy.revalidate(guard) {
-            Ok(RQEValidateStatus::Ok) => Outcome::Ok,
-            Ok(RQEValidateStatus::Moved { .. }) => Outcome::Moved,
-            Ok(RQEValidateStatus::Aborted) => Outcome::Aborted,
-            Err(_) => Outcome::Failed,
-        };
-        // An aborted or failed iterator is dropped rather than used, so there is
-        // nothing left to read on either path.
-        let (legacy_published, legacy_tail) = match legacy_outcome {
-            Outcome::Ok | Outcome::Moved => (published(&mut *legacy), drain(&mut *legacy)),
-            Outcome::Aborted | Outcome::Failed => (None, Vec::new()),
-        };
-
-        let (resumed_outcome, resumed_published, resumed_tail) = match build()
-            .suspend()
-            .resume(guard)
-        {
-            Ok(ResumeOutcome::Ok(mut it)) => (Outcome::Ok, published(&mut *it), drain(&mut *it)),
-            Ok(ResumeOutcome::Moved(mut it)) => {
-                (Outcome::Moved, published(&mut *it), drain(&mut *it))
-            }
-            Ok(ResumeOutcome::Aborted) => (Outcome::Aborted, None, Vec::new()),
-            Err(_) => (Outcome::Failed, None, Vec::new()),
-        };
-
-        assert_eq!(
-            legacy_outcome, resumed_outcome,
-            "{what}: the two paths disagree on the outcome",
-        );
-        assert_eq!(
-            legacy_published, resumed_published,
-            "{what}: the two paths disagree on the published result",
-        );
-        assert_eq!(
-            legacy_tail, resumed_tail,
-            "{what}: the two paths disagree on what is read afterwards",
-        );
-    }
-
     /// `revalidate` and `resume` must agree on every child outcome at every
     /// position; the position matters because the error teardown splits the
     /// children at the failing index.
-    #[test]
-    fn revalidate_and_resume_agree_on_every_child_outcome() {
-        let outcomes = [
-            MockRevalidateResult::Ok,
-            MockRevalidateResult::Move,
-            MockRevalidateResult::Abort,
-            MockRevalidateResult::TimedOut,
-        ];
-        for position in 0..3 {
-            for outcome in outcomes {
-                let mock_ctx = rqe_iterators_test_utils::MockContext::new(0, 0);
-                let guard = mock_ctx.spec_read();
-                let build = || {
-             
```

**File**: `src/redisearch_rs/rqe_iterators/tests/integration/inverted_index/numeric.rs` (modified, +4/-2)
```diff
@@ -161,12 +161,14 @@ fn numeric_type() {
 #[test]
 /// test reading from Numeric iterator
 fn numeric_read() {
-    let test = NumericBaseTest::new(100);
+    let n_docs = if cfg!(miri) { 8 } else { 100 };
+    let test = NumericBaseTest::new(n_docs);
+    assert_eq!(test.test.ii.number_of_blocks(), 2);
     let mut it = ContractChecker::new(test.create_iterator());
     test.test.read(&mut it, test.test.docs_ids_iter());
 
     // same but using a passthrough filter
-    let test = NumericBaseTest::new(100);
+    let test = NumericBaseTest::new(n_docs);
     let filter = NumericFilter::default();
     let reader = test.test.ii.reader();
     let reader = FilterNumericReader::new(filter, reader);
```

**File**: `src/redisearch_rs/rqe_iterators/tests/integration/inverted_index/tag.rs` (modified, +19/-3)
```diff
@@ -525,10 +525,18 @@ fn tag_parked_across_a_write<'index>(
 }
 
 fn new_tag_index(n_docs: DocId) -> *mut inverted_index::InvertedIndex<DocIdsOnly> {
+    #[cfg(not(miri))]
     let mut ii = inverted_index::InvertedIndex::<DocIdsOnly>::new(IndexFlags_Index_DocIdsOnly);
+    #[cfg(miri)]
+    let mut ii = inverted_index::InvertedIndex::<
+        inverted_index::test_utils::SmallBlocks<DocIdsOnly, 8>,
+    >::new(IndexFlags_Index_DocIdsOnly);
     for doc_id in 1..=n_docs {
-        append(doc_id)(&mut ii);
+        ii.add_record(&TagBaseTest::expected_record(doc_id))
+            .expect("append failed");
     }
+    #[cfg(miri)]
+    let ii = inverted_index::test_utils::SmallBlocks::into_inner(ii);
     Box::into_raw(Box::new(ii))
 }
 
@@ -607,7 +615,11 @@ fn tag_revalidate_after_write_to_a_later_block_reads_on() {
 
     // One past a full block, so the index spans two and the reader parks in the
     // first while the append lands in the second.
-    let n = DocId::from(DocIdsOnly::RECOMMENDED_BLOCK_ENTRIES) + 1;
+    let n = if cfg!(miri) {
+        8
+    } else {
+        DocId::from(DocIdsOnly::RECOMMENDED_BLOCK_ENTRIES)
+    } + 1;
     let mock_ctx = MockContext::new(n, n as usize);
     let ii = new_tag_index(n);
 
@@ -684,7 +696,11 @@ fn tag_resume_after_write_reads_through_a_live_pointer() {
 fn tag_resume_after_write_to_a_later_block_reads_on() {
     use inverted_index::Encoder;
 
-    let n = DocId::from(DocIdsOnly::RECOMMENDED_BLOCK_ENTRIES) + 1;
+    let n = if cfg!(miri) {
+        8
+    } else {
+        DocId::from(DocIdsOnly::RECOMMENDED_BLOCK_ENTRIES)
+    } + 1;
     let mock_ctx = MockContext::new(n, n as usize);
     let ii = new_tag_index(n);
 
```

---

### Incident Patch 3: `0e151bde` (2026-12-03)
**Commit Message**: rust-port: allow explicitly opted-in empty Miri suites (#12694)

Allow explicitly opted-in empty Miri suites

The phonetic-manager port retains the vendored Double Metaphone C backend.
After removing redundant tests of safe input/prefix helpers, every remaining
behavior test calls that backend and is excluded under Miri, which cannot
execute foreign C. The reviewed check therefore uses --no-tests=pass and
nextest reports a successful zero-test run. The plugin still rejected that
summary, blocking the swap and pressuring the worker to add tests solely
to satisfy the gate.

Honor the reviewed command's explicit empty-suite opt-in while still
requiring a nextest summary and rejecting slow tests. Since the opt-in is
read from the whole command, an empty run must be its command's only
nextest run. It must also not narrow what it builds or lists (filtersets,
Cargo target options), and must skip nothing: nextest counts tests left out
by a name filter or `ignore` as skipped. Only a package that compiles no
tests under Miri then passes, not a command that selected nothing. Give the
missing-opt-in case its own message. Cover both accepted option forms,
missing output, filtered, narrowed and 

**File**: `.amp/plugins/rust-port/c-to-rust/cargo.ts` (modified, +38/-6)
```diff
@@ -19,13 +19,45 @@ import type { Judge } from '../core/ports.ts';
 
 const ESTIMATES = /^(.+)[\\/](?:c|rust)[\\/]new[\\/]estimates\.json$/;
 
+/** Cargo target selection and filtersets, which can leave tests out without nextest skipping any. */
+const NARROWING =
+  /(?:^|\s)(?:-E|--filterset|--filter-expr|--lib|--bins?|--tests?|--examples?|--bench(?:es)?|--all-targets)(?=[=\s'"]|$)/;
+
 /**
- * Fails a Miri run that ran nothing, such as `true # miri`, or had a test nextest marked slow:
- * CI's runners are slower and time it out.
+ * Requires a nextest summary. An empty suite must be the command's only nextest run, and needs
+ * its explicit opt-in, no
+ * [`NARROWING`] option, and no skipped tests: nextest counts tests that a name filter or `ignore`
+ * left out as skipped. Together these leave a zero meaning the package compiles no tests under
+ * Miri. Slow tests still fail: CI's runners are slower and time them out.
  */
-export function judgeMiri(log: string): string | undefined {
-  if (!Number(log.match(/Summary \[[^\]]*\] (\d+) tests? run/)?.[1]))
-    return 'ran no tests under Miri: nextest reported no summary of tests run';
+export function judgeMiri(log: string, command = ''): string | undefined {
+  const summaries = [...log.matchAll(/Summary \[[^\]]*\] (\d+) tests? run:([^\n]*)/g)];
+  if (!summaries.length) return 'ran no tests under Miri: nextest reported no summary of tests run';
+  const summary = summaries.find((s) => Number(s[1]) === 0);
+  if (summary) {
+    // The opt-in and options below are read from the whole command, so they only describe the
+    // empty run when it is the only one.
+    if (summaries.length > 1)
+      return (
+        `ran 0 tests under Miri in one of ${summaries.length} nextest runs. Give an empty suite ` +
+        'its own check, with no other nextest run in its command.'
+      );
+    if (!/(?:^|\s)--no-tests(?:=|\s+)pass(?:\s|$)/.test(command))
+      return 'ran 0 tests under Miri without opting into an empty suite with `--no-tests=pass`';
+    const narrowing = command.match(NARROWING)?.[0].trim();
+    if (narrowing)
+      return (
+        `ran 0 tests under Miri with \`${narrowing}\`, which can leave tests out unseen. An empty ` +
+        'suite must run every target of its packages, with only `-p` selecting them.'
+      );
+    const skipped = Number(summary[2].match(/(\d+) skipped/)?.[1] ?? 0);
+    if (skipped)
+      return (
+        `ran 0 tests under Miri and skipped ${skipped}, so the command selected nothing rather ` +
+        'than the crate having no tests Miri can run. Drop the test filter, or exclude tests ' +
+        'that need foreign C with `cfg(not(miri))` instead of `ignore`.'
+      );
+  }
   const slow = new Set(
     [...log.matchAll(/ SLOW \[[^\]]*\] \([^)]*\) (.+)$/gm)].map((m) => m[1].trim()),
   );
@@ -139,7 +171,7 @@ ${rows.join('\n')}
  * be at most `slowdownPercent` slower than C.
  */
 export const cargoJudges = (workspace: string, slowdownPercent: number): Record<string, Judge> => ({
-  miri: ({ log }) => ({ problem: judgeMiri(log) }),
+  miri: ({ log, check }) => ({ problem: judgeMiri(log, check.command) }),
   mutants: ({ log }) => ({ problem: judgeMutants(log) }),
   bench: async ({ check, root }) =>
     judgeBenchmarks(await criterionDirs(root, workspace), check.started, slowdownPercent),
```

**File**: `.amp/plugins/rust-port/c-to-rust/test/cargo.test.ts` (modified, +69/-1)
```diff
@@ -11,7 +11,15 @@ import { mkdir, mkdtemp, utimes, writeFile } from 'node:fs/promises';
 import { tmpdir } from 'node:os';
 import { join } from 'node:path';
 import { test } from 'node:test';
-import { benchFilter, judgeBenchmarks, judgeMiri, judgeMutants, isTestCommand } from '../cargo.ts';
+import type { Plan } from '../../core/plan.ts';
+import {
+  benchFilter,
+  cargoJudges,
+  judgeBenchmarks,
+  judgeMiri,
+  judgeMutants,
+  isTestCommand,
+} from '../cargo.ts';
 
 const RUNNERS = ['cargo test', 'cargo nextest run', './build.sh RUN_*'];
 
@@ -28,6 +36,66 @@ ${summary}`;
   assert.match(judgeMiri('')!, /ran no tests/);
 });
 
+test('an empty Miri suite needs explicit nextest opt-in and a real summary', async () => {
+  const summary = '     Summary [   0.000s] 0 tests run: 0 passed, 0 skipped';
+  const judge = (command: string, log = summary) =>
+    cargoJudges('', 5).miri({
+      check: { kind: 'miri', command, exitCode: 0, started: 0, ms: 0, log: '' },
+      log,
+      root: '',
+      plan: {} as Plan,
+    });
+  const command = 'cargo +nightly miri nextest run -p foreign_backend';
+  for (const option of ['--no-tests=pass', '--no-tests pass']) {
+    assert.equal((await judge(`${command} ${option}`)).problem, undefined, option);
+    assert.match((await judge(`${command} ${option}`, '')).problem!, /ran no tests/);
+    assert.match(
+      (await judge(`${command} ${option}`, ` SLOW [> 10.000s] (1/1) suite::test\n${summary}`))
+        .problem!,
+      /marked slow/,
+    );
+  }
+  for (const option of ['', '--no-tests=warn', '--no-tests=fail', '--no-tests=passing'])
+    assert.match((await judge(`${command} ${option}`)).problem!, /without opting into/, option);
+  // Filtered-out or ignored tests count as skipped: the command selected nothing.
+  const filtered = '     Summary [   0.000s] 0 tests run: 0 passed, 3 skipped';
+  assert.match((await judge(`${command} typo --no-tests=pass`, filtered)).problem!, /skipped 3/);
+  // Target selection and filtersets can leave tests out without counting them as skipped.
+  for (const option of [
+    "-E 'binary(typo)'",
+    '--filterset=package(other)',
+    '--lib',
+    '--test integration',
+    '--bins',
+    '--all-targets',
+  ])
+    assert.match(
+      (await judge(`${command} ${option} --no-tests=pass`)).problem!,
+      /can leave tests out/,
+      option,
+    );
+  // The opt-in and options are read from the whole command, so they cannot vouch for one of
+  // several runs.
+  const full = '     Summary [   1.000s] 2 tests run: 2 passed, 0 skipped';
+  for (const log of [`${full}\n${summary}`, `${summary}\n${full}`])
+    assert.match(
+      (await judge(`${command} && ${command}_b --no-tests=pass`, log)).problem!,
+      /one of 2 nextest runs/,
+    );
+  // Without a skipped count, nothing was skipped.
+  assert.equal(
+    (await judge(`${command} --no-tests=pass`, '     Summary [   0.000s] 0 tests run: 0 passed'))
+      .problem,
+    undefined,
+  );
+  // A non-empty run may skip tests and narrow its targets.
+  assert.equal(
+    (await judge(`${command} --lib`, '     Summary [   1.000s] 2 tests run: 2 passed, 3 skipped'))
+      .problem,
+    undefined,
+  );
+});
+
 test('a mutation run that finds no mutants covers nothing, so it fails', () => {
   assert.match(judgeMutants(' INFO No mutants to filter')!, /found no mutants/);
   assert.match(judgeMutants('')!, /found no mutants/);
```

**File**: `.amp/plugins/rust-port/dist/plugin.js` (modified, +30/-5)
```diff
@@ -16673,13 +16673,38 @@ function engine(o) {
  * checks of commands and paths a plan names.
  */
 const ESTIMATES = /^(.+)[\\/](?:c|rust)[\\/]new[\\/]estimates\.json$/;
+/** Cargo target selection and filtersets, which can leave tests out without nextest skipping any. */
+const NARROWING = /(?:^|\s)(?:-E|--filterset|--filter-expr|--lib|--bins?|--tests?|--examples?|--bench(?:es)?|--all-targets)(?=[=\s'"]|$)/;
 /**
- * Fails a Miri run that ran nothing, such as `true # miri`, or had a test nextest marked slow:
- * CI's runners are slower and time it out.
+ * Requires a nextest summary. An empty suite must be the command's only nextest run, and needs
+ * its explicit opt-in, no
+ * [`NARROWING`] option, and no skipped tests: nextest counts tests that a name filter or `ignore`
+ * left out as skipped. Together these leave a zero meaning the package compiles no tests under
+ * Miri. Slow tests still fail: CI's runners are slower and time them out.
  */
-function judgeMiri(log) {
-    if (!Number(log.match(/Summary \[[^\]]*\] (\d+) tests? run/)?.[1]))
+function judgeMiri(log, command = '') {
+    const summaries = [...log.matchAll(/Summary \[[^\]]*\] (\d+) tests? run:([^\n]*)/g)];
+    if (!summaries.length)
         return 'ran no tests under Miri: nextest reported no summary of tests run';
+    const summary = summaries.find((s) => Number(s[1]) === 0);
+    if (summary) {
+        // The opt-in and options below are read from the whole command, so they only describe the
+        // empty run when it is the only one.
+        if (summaries.length > 1)
+            return (`ran 0 tests under Miri in one of ${summaries.length} nextest runs. Give an empty suite ` +
+                'its own check, with no other nextest run in its command.');
+        if (!/(?:^|\s)--no-tests(?:=|\s+)pass(?:\s|$)/.test(command))
+            return 'ran 0 tests under Miri without opting into an empty suite with `--no-tests=pass`';
+        const narrowing = command.match(NARROWING)?.[0].trim();
+        if (narrowing)
+            return (`ran 0 tests under Miri with \`${narrowing}\`, which can leave tests out unseen. An empty ` +
+                'suite must run every target of its packages, with only `-p` selecting them.');
+        const skipped = Number(summary[2].match(/(\d+) skipped/)?.[1] ?? 0);
+        if (skipped)
+            return (`ran 0 tests under Miri and skipped ${skipped}, so the command selected nothing rather ` +
+                'than the crate having no tests Miri can run. Drop the test filter, or exclude tests ' +
+                'that need foreign C with `cfg(not(miri))` instead of `ignore`.');
+    }
     const slow = new Set([...log.matchAll(/ SLOW \[[^\]]*\] \([^)]*\) (.+)$/gm)].map((m) => m[1].trim()));
     if (slow.size)
         return (`has tests nextest marked slow, which CI's slower runners time out: ${[...slow].join(', ')}. ` +
@@ -16778,7 +16803,7 @@ ${rows.join('\n')}
  * be at most `slowdownPercent` slower than C.
  */
 const cargoJudges = (workspace, slowdownPercent) => ({
-    miri: ({ log }) => ({ problem: judgeMiri(log) }),
+    miri: ({ log, check }) => ({ problem: judgeMiri(log, check.command) }),
     mutants: ({ log }) => ({ problem: judgeMutants(log) }),
     bench: async ({ check, root }) => judgeBenchmarks(await criterionDirs(root, workspace), check.started, slowdownPercent),
 });
```

**File**: `.amp/plugins/rust-port/redisearch/policy.md` (modified, +7/-2)
```diff
@@ -156,8 +156,13 @@ Group checks in this order: `fmt`/`lint`/`clippy`, `test`/`mutants`, `miri`, the
   measures coverage (`COV=1`).
 - **`miri`** (`rust` and `swap`): the tests of every crate the stage adds or changes, on the
   nightly toolchain `.rust-nightly` pins, as CI does. Use the invocation in the example with
-  `-p <crate>` for each crate and no other options; the plugin sets parallelism. A test nextest
-  reports as `SLOW` fails the check.
+  `-p <crate>` for each crate and no other options except the empty-suite opt-in below; the
+  plugin sets parallelism. A test nextest reports as `SLOW` fails the check. If every test needs
+  foreign C that Miri cannot execute, exclude them with `cfg(not(miri))`, explain that in the
+  plan, and opt into an empty suite with `--no-tests=pass` in a check of its own. That run must
+  still report a nextest summary, skip no tests, be the command's only nextest run, and select
+  packages only with `-p`: a test filter, a filterset, a Cargo target option such as `--lib`, or
+  `ignore` fails the check.
 - **`mutants`** (`rust`, and `swap` if it adds Rust that is not an `unsafe extern` export). A
   run that finds no mutants fails, because it covers nothing.
 - **`lint`:** `make lint`, `make fmt CHECK=1` and both `cargo hakari` commands.
```

#### Recent Merged Pull Requests:
- **PR #12784** (2026-12-03): Answer the Redis Flex native backup capture events (@JoanFM)
- **PR #12783** (2026-12-03): [MOD-21908] Fix removal of case-distinct aliases (@GuyAv46)
- **PR #12780** (closed): [MOD-21902] review-tier: floor a change inside an RDB save or load function at T3 (@eyalrund)
- **PR #12773** (2026-12-03): [MOD-21902] review-tier: stop asking for the before-merge checklist in the tier comment (@eyalrund)
- **PR #12772** (closed): [MOD-17183] Reject disk FLAT vector searches in MULTI/EXEC and Lua (@dor-forer)
- **PR #12770** (closed): [MOD-17183] Cap disk FLAT batch requests at 131072 (@dor-forer)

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

## X. [MOD-20694][MOD-12881] Stop the coordinator on memory pressure

**RULE**:
When implementing operations in `src/coord/dist_aggregate.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RediSearch/RediSearch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e5f5e44e`: [MOD-20694][MOD-12881] Stop the coordinator on memory pressure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/coord/dist_aggregate.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    .memoryCheckpoint = true,
  // Check if the request timed out or was stopped before starting the iterator
  if (QueryRequestLimits_IsMemoryStopped(&nc->areq->base.limits) ||
      QueryRequestLimits_IsBlockedClientTimedOut(&nc->areq->base.limits)) {
    // The plan may never read the iterator (LIMIT 0 0), so publish its memory stop here.
    RPNet_MemoryShouldStop(nc);
    // Such a plan ends EOF, which ApplyOomStop leaves as is, so a requested OOM stop puts its
    // warning on the reply here. Under ON_OOM FAIL the buffering pipeline sees the stop and fails.
    if (QueryRequestLimits_IsMemoryStopped(&r->base.limits) &&
        r->base.reqConfig.oomPolicy != OomPolicy_Fail) {
      QueryError_SetQueryOOMWarning(qctx->err);
    }

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  // Check if the request timed out before starting the iterator
  if (QueryRequestLimits_IsBlockedClientTimedOut(&nc->areq->base.limits)) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e5f5e44e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

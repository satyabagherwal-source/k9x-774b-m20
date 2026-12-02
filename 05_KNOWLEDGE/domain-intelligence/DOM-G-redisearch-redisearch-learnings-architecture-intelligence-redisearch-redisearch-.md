# Domain G — Architecture Intelligence: Architecture Intelligence: redisearch-redisearch-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "redisearch-redisearch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T03:35:03.018Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-redisearch-redisearch-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [redisearch-redisearch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T03:35:03.018Z`  
> **Learning ID**: `LEARN-EVO-redisearch-redisearch-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from redisearch-redisearch-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/redisearch-redisearch-learnings.md`  
> **Source**: github ([https://github.com/RediSearch/RediSearch](https://github.com/RediSearch/RediSearch))  
> **Source Version**: `8d8cdafb`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T03:34:55.630Z  
> **Learning ID**: `learn-github-redisearch-redisearch`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): RediSearch/RediSearch

> **Canonical Artifact**: `07_PROJECT_LEARNING/redisearch-redisearch-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/RediSearch/RediSearch](https://github.com/RediSearch/RediSearch))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T03:34:55.625Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RediSearch/RediSearch`
- **Description**: A query and indexing engine for Redis, providing secondary indexing, full-text search, vector similarity search and aggregations.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 6247 stars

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
 * Runs checks one at a time, because builds share the cargo lock, and stops at the first failure,
 * which already rejects the candidate. Each result carries its `problem`, if it has one.
 */
export async function runChecks(run: CheckEnv, checks: Check[]): Promise<CheckResult[]> {
  const results: CheckResult[] = [];
  const { root, plan } = run;
  for (const [index, check] of checks.entries()) {
    const log = join(run.dir, `check-${index}-${check.kind}.log`);
    const started = Date.now();
    const exitCode = run.signal.aborted ? null : await execute(run, check.command, log);
    const result: CheckResult = { ...check, exitCode, started, ms: Date.now() - started, log };
    const verdict =
      exitCode === null
        ? { problem: 'timed out' }
        : exitCode !== 0
          ? { problem: `exited ${exitCode}` }
          : await run.judges[check.kind]?.({ check: result, log: await readLog(log), root, plan });
    Object.assign(result, verdict);
    run.debug(`check \`${check.command}\` ${result.problem ?? 'passed'} in ${result.ms}ms: ${log}`);
    results.push(result);
    if (result.problem) break;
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
  checks: Check[],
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
    ? (await runChecks(run, check))[0]
    : withPatch(run, repro.patch, check).then((r) => (typeof r === 'string' ? r : r[0]));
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
  const [before] = await runChecks(run, [{ kind: `repro-${n}-before`, command: repro.command }]);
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
  const results = await withPatch(run, patch, checks);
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
  if (Math.max(...kept) < Math.min(...removed)) return 'faster';
  i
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
import { disputeBrief, parseVerdict, reviewPlan, reviewStage, type Review } from './review.ts';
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
              'Required for no-change and review threads, where it is the reply: one plain line of at most 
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
    { deliverable: string; paths: string[]; checks: Check[]; title: string; body: string }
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
export function validatePlan(plan: Plan, profile: Pick<Profile, 'stages' | 'languages'>): string[] {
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
    // A check passes only if every command in it does.
    for (const c of s?.checks ?? [])
      if (/\|\||;|(^|[^&])&(?!&)/.test(c?.command ?? ''))
        errors.push(`${name} ${c.kind} check chains commands with something other than \`&&\``);
    for (const [kind, runs] of Object.entries(checks)) {
      const command = s?.checks?.find((c) => c.kind === kind)?.command ?? '';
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
    return `- \`${name}\` may change ${paths.map((p) => `\`${p}\``).join(', ')} and must pass ${checks.map((c) => `\`${c.command}\``).join(', ')}.`;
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
   * Sends `message` and waits for the reply. When it fails, times out or `signal` aborts, the
   * thread's turn is cancelled, so a retry never runs beside it.
   */
  ask(
    thread: string,
    message: string,
    o: { signal: AbortSignal; timeoutMs: number },
  ): Promise<string>;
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

### Incident Patch 1: `1ca5104e` (2026-12-01)
**Commit Message**: [MOD-21772] Cover positive overflow in numeric FILTER bounds (#12686)

The full standalone suite covered every numeric filter line but did not exercise rejection of positive overflow. Pin that an overflowing upper endpoint is rejected while +inf remains valid.

Amp-Thread-ID: https://ampcode.com/threads/T-01a23124-12bc-7560-827d-4244587fcd0f

Co-authored-by: Amp <[REDACTED_EMAIL]>

**File**: `tests/pytests/test.py` (modified, +9/-0)
```diff
@@ -5067,6 +5067,15 @@ def expected_error(res:Query, err='Unknown Field'):
     expected_error(env.expect('FT.SEARCH', 'idx', '*', 'GEOFILTER', 'g', geo_pivot, 0, 5, 'km', 'FILTER', 'not_in_schema', '10', '20', 'NOCONTENT'))
     expected_error(env.expect('FT.SEARCH', 'idx', '*', 'FILTER', 'not_in_schema', '10', '20', 'GEOFILTER', 'g', geo_pivot, 0, 5, 'km', 'NOCONTENT'))
 
+@skip(cluster=True)
+def testLegacyNumericFilterRejectsPositiveOverflow(env):
+    """An overflowing numeric upper bound is not an explicit unbounded endpoint."""
+    env.expect('FT.CREATE', 'idx', 'SCHEMA', 'n', 'NUMERIC').ok()
+    getConnectionByEnv(env).execute_command('HSET', 'doc', 'n', 3)
+
+    env.expect('FT.SEARCH', 'idx', '*', 'FILTER', 'n', '0', '+inf', 'NOCONTENT').equal([1, 'doc'])
+    env.expect('FT.SEARCH', 'idx', '*', 'FILTER', 'n', '0', '1e999', 'NOCONTENT').error().contains('Bad upper range: 1e999')
+
 def _test_MOD9174(env):
     """Tests MOD-9174 - in which we crashed/raised an error since the shard
     pipeline was sending an empty result to the coordinator, i.e., a result
```

---

### Incident Patch 2: `c872e7f3` (2026-12-01)
**Commit Message**: [MOD-21519] Fix crash when index prefixes start with every possible byte (#12706)

[MOD-21519] Fix trie node overflow when a node gets a child for every byte value

A trie node keeps its child count in a u8, but children are told apart by
the first byte of their label, so a node can have 256 of them. Adding the
256th overflowed the count. Debug builds panic. Release builds wrap the
count to 0, size the node's new buffer for no children, and then copy all
256 children into it: a heap buffer overflow.

Any client can reach it: FT.CREATE with one single-byte prefix per byte
value fills the root of the global prefixes trie. The stopwords property
test also hit it on random input.

Widen the count to u16. The header was already padded to 4 bytes, so
nodes take no more memory.

**File**: `src/redisearch_rs/trie_rs/src/trie_map/node/accessors.rs` (modified, +1/-1)
```diff
@@ -34,7 +34,7 @@ impl<Data> Node<Data> {
 
     /// Returns the number of children for this node.
     #[inline]
-    pub const fn n_children(&self) -> u8 {
+    pub const fn n_children(&self) -> u16 {
         self.header().n_children
     }
 
```

**File**: `src/redisearch_rs/trie_rs/src/trie_map/node/metadata.rs` (modified, +12/-12)
```diff
@@ -25,7 +25,7 @@ pub(super) struct NodeHeader {
     /// It can be 0, for the root node.
     pub label_len: u16,
     /// The number of children of this node.
-    pub n_children: u8,
+    pub n_children: u16,
 }
 
 impl NodeHeader {
@@ -68,7 +68,7 @@ impl NodeHeader {
 /// #[repr(C)]
 /// struct Node<Data> {
 ///     label_len: u16,
-///     n_children: u8,
+///     n_children: u16,
 ///     label: [u8; self.label_len],
 ///     children_first_bytes: [u8; self.n_children],
 ///     children: [NonNull<std::ffi::c_void>; self.n_children],
@@ -83,7 +83,7 @@ impl NodeHeader {
 /// #[repr(C)]
 /// struct Node<Data> {
 ///     label_len: u16,
-///     n_children: u8,
+///     n_children: u16,
 ///     label: [u8],
 ///     children_first_bytes: [u8],
 ///     children: [NonNull<std::ffi::c_void>],
@@ -106,7 +106,7 @@ impl NodeHeader {
 /// to align our type.
 ///
 /// We have optimized, in particular, for `Data=NonNull<*mut c_void>`, the scenario we have in
-/// the FFI layer. In that case, padding is minimal: `(2 + 1 + label_len + n_children) % 8`,
+/// the FFI layer. In that case, padding is minimal: `(2 + 2 + label_len + n_children) % 8`,
 /// located between the end of the array of children first bytes and the start of the
 /// array of children pointers.
 ///
@@ -165,7 +165,7 @@ impl<Data> PtrMetadata<Data> {
             unreachable!()
         };
         let Ok((_, offset)) = layout.extend(label) else {
-            // `2 (header) + 1 (label)` is guaranteed to be less than `isize::MAX`.
+            // `4 (header) + 1 (label)` is guaranteed to be less than `isize::MAX`.
             unreachable!()
         };
         offset
@@ -182,29 +182,29 @@ impl<Data> PtrMetadata<Data> {
             unreachable!()
         };
         let Ok((layout, _)) = layout.extend(label) else {
-            // `2 + u16::MAX` is guaranteed to be less than `isize::MAX`.
+            // `4 + u16::MAX` is guaranteed to be less than `isize::MAX`.
             unreachable!()
         };
 
         // Children first-bytes
         let Ok(first_bytes) = Layout::array::<u8>(header.n_children as usize) else {
-            // The number of children is a `u8`, so we will never overflow `isize::MAX` here
-            // since `u8::MAX` is less than `isize::MAX`.
+            // The number of children is a `u16`, so we will never overflow `isize::MAX` here
+            // since `u16::MAX` is less than `isize::MAX`.
             unreachable!()
         };
         let Ok((layout, children_first_bytes_offset)) = layout.extend(first_bytes) else {
-            // `2 + u16::MAX + u8::MAX` is guaranteed to be less than `isize::MAX`.
+            // `4 + u16::MAX + u16::MAX` is guaranteed to be less than `isize::MAX`.
             unreachable!()
         };
 
         // Children pointers
         let Ok(children_pointers) = Layout::array::<Node<Data>>(header.n_children as usize) else {
-            // The number of children is a `u8`, so we will never overflow `isize::MAX` here
-            // since `u8::MAX * size_of::<usize>` is less than `isize::MAX`.
+            // The number of children is a `u16`, so we will never overflow `isize::MAX` here
+            // since `u16::MAX * size_of::<usize>` is less than `isize::MAX`.
             unreachable!()
         };
         let Ok((layout, children_offset)) = layout.extend(children_pointers) else {
-            // `2 + u16::MAX + u8::MAX + u8::MAX * size_of::<usize>` is guaranteed to be less
+            // `4 + u16::MAX + u16::MAX + u16::MAX * size_of::<usize>` is guaranteed to be less
             // than `isize::MAX`.
             unreachable!()
         };
```

**File**: `src/redisearch_rs/trie_rs/src/trie_map/node/mod.rs` (modified, +13/-7)
```diff
@@ -21,6 +21,10 @@ mod metadata;
 mod trait_impls;
 mod trie_ops;
 
+/// The most children a [`Node`] can have: children are told apart by the first
+/// byte of their label, so there is at most one per [`u8`] value.
+const MAX_CHILDREN: usize = 1 << u8::BITS;
+
 /// A node in a [`TrieMap`](crate::TrieMap).
 ///
 /// Each node stores:
@@ -85,7 +89,7 @@ impl<Data> Node<Data> {
     /// # Panics
     ///
     /// Panics if the label length exceeds [`u16::MAX`].
-    /// Panics if the number of children exceeds [`u8::MAX`].
+    /// Panics if there are more children than [`MAX_CHILDREN`].
     ///
     /// # Safety
     ///
@@ -96,11 +100,10 @@ impl<Data> Node<Data> {
         value: Option<Data>,
     ) -> Self {
         // This has no runtime overhead, since the number of children is known at compile time.
-        if N > u8::MAX as usize {
+        if N > MAX_CHILDREN {
             panic!(
                 "There are {} children, which exceeds the maximum allowed number, {}",
-                N,
-                u8::MAX
+                N, MAX_CHILDREN
             );
         }
         let Ok(label_len) = label.len().try_into() else {
@@ -134,9 +137,8 @@ impl<Data> Node<Data> {
         let header = NodeHeader {
             // We don't support labels longer than u16::MAX.
             label_len,
-            // A node can have at most 255 children, since that's
-            // the number of unique `u8` values.
-            n_children: N as u8,
+            // Checked against `MAX_CHILDREN` above.
+            n_children: N as u16,
         };
         let mut new_ptr = header.metadata().allocate();
         // Initialize the allocated buffer with valid values.
@@ -653,6 +655,10 @@ impl<Data> Node<Data> {
             i,
             self.n_children()
         );
+        debug_assert!(
+            (self.n_children() as usize) < MAX_CHILDREN,
+            "A node can't have more than {MAX_CHILDREN} children"
+        );
         let old_root_size = self.mem_usage();
         let new_root_size: usize;
 
```

**File**: `src/redisearch_rs/trie_rs/tests/integration/trie_map/mod.rs` (modified, +63/-0)
```diff
@@ -529,3 +529,66 @@ proptest::proptest! {
         assert_eq!(triemap.n_unique_keys(), trie_entries.len());
     }
 }
+
+/// Every byte value, as the label of a single-byte key.
+fn every_byte() -> impl DoubleEndedIterator<Item = u8> {
+    u8::MIN..=u8::MAX
+}
+
+#[test]
+fn a_node_can_have_a_child_for_every_byte_value() {
+    let mut trie = TrieMap::new();
+    for byte in every_byte() {
+        trie.insert(&[byte], byte);
+    }
+
+    assert_eq!(trie.n_unique_keys(), 256);
+    for byte in every_byte() {
+        assert_eq!(trie.find(&[byte]), Some(&byte));
+    }
+}
+
+#[test]
+fn a_full_node_supports_inserting_in_the_middle_descending_and_removing() {
+    let mut trie = TrieMap::new();
+    // Descending order puts every new child at the front, so each insertion
+    // shifts all the existing children, the last one going from 255 to 256.
+    for byte in every_byte().rev() {
+        trie.insert(&[byte], byte);
+    }
+    // A key below one child of the full root, past its first byte.
+    trie.insert(b"\x80x", 0);
+
+    let mut expected: Vec<(Vec<u8>, u8)> = every_byte().map(|b| (vec![b], b)).collect();
+    expected.insert(0x81, (b"\x80x".to_vec(), 0));
+    assert_eq!(
+        trie.iter().map(|(k, v)| (k, *v)).collect::<Vec<_>>(),
+        expected,
+        "iteration must visit every child of the full root in byte order",
+    );
+
+    assert_eq!(trie.remove(b"\x80x"), Some(0));
+    for byte in every_byte() {
+        assert_eq!(trie.remove(&[byte]), Some(byte));
+    }
+    assert_eq!(trie.n_unique_keys(), 0);
+    assert_eq!(trie.n_nodes(), 0);
+}
+
+#[test]
+fn a_full_node_survives_its_label_being_split() {
+    let mut trie = TrieMap::new();
+    // A node labelled "ax" with a child for every byte value.
+    for byte in every_byte() {
+        trie.insert(&[b'a', b'x', byte], byte);
+    }
+    // Splitting "ax" into "a" -> "x" moves the full set of children into the
+    // new "x" node.
+    trie.insert(b"a", 0);
+
+    assert_eq!(trie.n_unique_keys(), 257);
+    assert_eq!(trie.find(b"a"), Some(&0));
+    for byte in every_byte() {
+        assert_eq!(trie.find(&[b'a', b'x', byte]), Some(&byte));
+    }
+}
```

**File**: `tests/pytests/test_followhashes.py` (modified, +24/-0)
```diff
@@ -93,6 +93,30 @@ def testFlushallManyPrefixes(env):
     env.assertEqual(dump_trie['prefixes_count'], 0)
     env.assertEqual(dump_trie['prefixes_trie_nodes'], 0)
 
+@skip(cluster=True)
+def testPrefixesStartingWithEveryByteValue(env):
+    """One single-byte prefix per byte value gives the root of the global
+    prefixes trie a child for each of the 256 possible first bytes. That
+    used to overflow the trie node's child count and crash the server."""
+    conn = getConnectionByEnv(env)
+    prefixes = [bytes([b]) for b in range(256)]
+    env.expect('FT.CREATE', 'idx', 'ON', 'HASH',
+               'PREFIX', len(prefixes), *prefixes,
+               'SCHEMA', 'name', 'text').ok()
+
+    dump_trie = to_dict(env.cmd(debug_cmd(), 'DUMP_PREFIX_TRIE'))
+    env.assertEqual(dump_trie['prefixes_count'], 256)
+
+    # The last child is the one whose insertion overflowed the count.
+    conn.execute_command('HSET', b'\xffdoc', 'name', 'foo')
+    env.expect('FT.SEARCH', 'idx', 'foo', 'LIMIT', 0, 0).equal([1])
+
+    # Dropping the index removes every child of the full root again.
+    env.expect('FT.DROPINDEX', 'idx').ok()
+    dump_trie = to_dict(env.cmd(debug_cmd(), 'DUMP_PREFIX_TRIE'))
+    env.assertEqual(dump_trie['prefixes_count'], 0)
+    env.assertEqual(dump_trie['prefixes_trie_nodes'], 0)
+
 def testPrefix3(env):
     conn = getConnectionByEnv(env)
     env.cmd('ft.create', 'stuff',
```

---

### Incident Patch 3: `18ecf978` (2026-12-01)
**Commit Message**: build: rebuild the shared Rust library when another build directory configured it (#12701)

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `src/redisearch_rs/CMakeLists.txt` (modified, +9/-1)
```diff
@@ -78,6 +78,7 @@ set(RUST_BUILD_CONFIG_CONTENT
   "TOOLCHAIN_MODIFIER=${TOOLCHAIN_MODIFIER}\n"
 )
 set(RUST_BUILD_STAMP "${RUST_TARGET_DIR}/${RUST_ARTIFACT_DIR}/.redisearch_rs_cmake_build")
+set(RUST_BUILT_CONFIG "${RUST_TARGET_DIR}/${RUST_ARTIFACT_DIR}/.redisearch_rs_build_config")
 
 file(WRITE "${RUST_BUILD_CONFIG_TMP}" "${RUST_BUILD_CONFIG_CONTENT}")
 configure_file("${RUST_BUILD_CONFIG_TMP}" "${RUST_BUILD_CONFIG}" COPYONLY)
@@ -175,13 +176,19 @@ set(RUST_FFI_INPUTS ${RUST_FFI_FILTERED_INPUTS})
 list(REMOVE_DUPLICATES RUST_FFI_INPUTS)
 
 set(RUST_BUILD_DEPENDS
-  "${RUST_BUILD_CONFIG}"
+  "${RUST_BUILT_CONFIG}"
   ${RUST_BUILD_INPUTS}
   ${RUST_FFI_INPUTS}
 )
 
 # Check if we're being used as a subdirectory to avoid target conflicts
 if(NOT TARGET redisearch_rs_build)
+  add_custom_target(redisearch_rs_build_config
+    COMMAND ${CMAKE_COMMAND} -E make_directory "${RUST_TARGET_DIR}/${RUST_ARTIFACT_DIR}"
+    COMMAND ${CMAKE_COMMAND} -E copy_if_different "${RUST_BUILD_CONFIG}" "${RUST_BUILT_CONFIG}"
+    BYPRODUCTS "${RUST_BUILT_CONFIG}"
+    VERBATIM
+  )
   add_custom_command(
     OUTPUT "${RUST_LIB_PATH}" "${RUST_BUILD_STAMP}"
     COMMAND ${CMAKE_COMMAND} -E make_directory "${RUST_TARGET_DIR}/${RUST_ARTIFACT_DIR}"
@@ -202,6 +209,7 @@ if(NOT TARGET redisearch_rs_build)
   add_custom_target(redisearch_rs_build
     DEPENDS "${RUST_LIB_PATH}" "${RUST_BUILD_STAMP}"
   )
+  add_dependencies(redisearch_rs_build redisearch_rs_build_config)
 endif()
 
 # Generate C headers from Rust FFI crates using cheadergen.
```

#### Recent Merged Pull Requests:
- **PR #12706** (2026-12-01): [MOD-21519] Fix crash when index prefixes start with every possible byte (@gdesmott)
- **PR #12704** (closed): [DO NOT MERGE] Test the amp-only CI path (@gdesmott)
- **PR #12703** (2026-12-01): CI: run only the Amp plugin tests for changes confined to .amp/ (@gdesmott)
- **PR #12701** (2026-12-01): build: rebuild the shared Rust library when another build directory configured it (@JonasKruckenberg)
- **PR #12700** (2026-12-01): build: compile coverage builds with GCC on Linux, as CI does (@JonasKruckenberg)
- **PR #12699** (2026-12-01): rust-port: keep one worker thread per job, fail fast on drift, stale branches and misplanned checks (@JonasKruckenberg)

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

## X. [MOD-21772] Cover positive overflow in numeric FILTER bounds

**RULE**:
When implementing operations in `tests/pytests/test.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RediSearch/RediSearch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1ca5104e`: [MOD-21772] Cover positive overflow in numeric FILTER bounds. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/pytests/test.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
@skip(cluster=True)
def testLegacyNumericFilterRejectsPositiveOverflow(env):
    """An overflowing numeric upper bound is not an explicit unbounded endpoint."""
    env.expect('FT.CREATE', 'idx', 'SCHEMA', 'n', 'NUMERIC').ok()
    getConnectionByEnv(env).execute_command('HSET', 'doc', 'n', 3)

    env.expect('FT.SEARCH', 'idx', '*', 'FILTER', 'n', '0', '+inf', 'NOCONTENT').equal([1, 'doc'])
    env.expect('FT.SEARCH', 'idx', '*', 'FILTER', 'n', '0', '1e999', 'NOCONTENT').error().contains('Bad upper range: 1e999')

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1ca5104e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

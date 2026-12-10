# Domain G — Architecture Intelligence: Architecture Intelligence: redisearch-redisearch-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "redisearch-redisearch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T06:03:29.424Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-redisearch-redisearch-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [redisearch-redisearch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T06:03:29.424Z`  
> **Learning ID**: `LEARN-EVO-redisearch-redisearch-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from redisearch-redisearch-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/redisearch-redisearch-learnings.md`  
> **Source**: github ([https://github.com/RediSearch/RediSearch](https://github.com/RediSearch/RediSearch))  
> **Source Version**: `c9b6c9ea`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T06:03:21.315Z  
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
> **Harvest Timestamp**: 2026-12-10T06:03:21.310Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RediSearch/RediSearch`
- **Description**: A query and indexing engine for Redis, providing secondary indexing, full-text search, vector similarity search and aggregations.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 6248 stars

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
  /** The operator who let this failed check's {@link slowdown} through, and why; it still failed. */
  waived?: { by: string; at: string; reason: string };
}

/** Whether a check holds its stage back: it failed, and no operator waived the failure. */
export const fails = (c: CheckResult) => !!c.problem && !c.waived;

/**
 * Whether a check failed only because a benchmark judge found Rust too slow: it measured every
 * benchmark, so the failure is a regression an operator may waive, not a broken run.
 */
export const slowdown = (c: CheckResult) => c.kind === 'bench' && !!c.problem && !!c.measurements;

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
  /** The operator's waiver of a failed check's slowdown, if one covers it. */
  waive?: (result: CheckResult) => CheckResult['waived'];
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
      if (slowdown(result)) {
        const waived = run.waive?.(result);
        if (waived) result.waived = waived;
      }
      run.debug(
        `check \`${check.command}\` ${result.problem ?? 'passed'}${result.waived ? ` (waived by ${result.waived.by})` : ''} in ${result.ms}ms: ${log}`,
      );
      results.push(result);
      failed ||= fails(result);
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
import { reviewerLabel, runnerList, type Proposal, type Review } from './review.ts';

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
    title: `${reviewerLabel(r.stage, r.role)} · ${p.location}`,
    body: [`Problem: ${p.scenario}`, `Fix: ${p.correction}`, `Evidence: ${o.verdict}`, o.proof]
      .filter(Boolean)
      .join('\n'),
    repro: o.repro,
    deletion: o.deletion,
    reviewer: { role: r.role, thread: r.thread },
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
    if (problems.length)
      debug(`${reviewerLabel(r.stage, r.role)}: dropped ${p.location}: ${problems.join('; ')}`);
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
      else if (!r.fresh && p.deletion && deletions++ < MAX_DELETIONS)
        result = await confirmDeletion(run, rules, p.deletion.patch, o.tests, ++n);
      const rule = !r.fresh && p.refs.find((ref) => rules.classify(ref.path) === 'rule');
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
        link: o.link(r.thread),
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
): 'faster' | 'slower' 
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

const GIT_FILE = 'diff --git ';

export interface FileChange {
  path: string;
  oldPath?: string;
  added: string[];
  removed: string[];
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
    } else if (inHeader && line.startsWith('rename from ')) {
      file!.oldPath = line.slice('rename from '.length);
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
import {
  fails,
  readLog,
  runChecks,
  slowdown,
  testRan,
  type CheckEnv,
  type CheckResult,
} from './checks.ts';
import {
  confirmProposals,
  performanceVerdict,
  planFindings,
  runReproduction,
  withPatch,
} from './confirm.ts';
import { diffStat, parseDiff, patchId } from './diff.ts';
import { countTokens, measureSize, sizeBand, sizeLimits, sizePressure } from './size.ts';
import { checkClaim } from './gates.ts';
import {
  addFindings,
  awaitsRuling,
  blocksAdmission,
  budget,
  closeFinding,
  done,
  evidenceFor,
  formatFindings,
  hash,
  isAdmitted,
  stagePlanHash,
  needsApproval,
  newState,
  outstanding,
  passed,
  previousStage,
  proposeDismissal,
  settleDispute,
  sizeGranted,
  unchanged,
  progressMark,
  replaceFindings,
  repliesDue,
  repliesOwed,
  RETRO,
  pendingWaiver,
  growthFloor,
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
import {
  citedTests,
  planChange,
  pullRequest,
  validatePlan,
  type Amendment,
  type Plan,
} from './plan.ts';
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
  const guidance = (skill: string) => `Load ${profile.name}:${skill}.`;
  // The job's stage order is the profile's: every plan is recorded in it, and a state written
  // before that rule is brought into it when loaded.
  const inStageOrder = (plan: Plan<X>) => {
    plan.stages = Object.fromEntries(stages.map((s) => [s, plan.stages[s]]));
  };
  const { debug, load, loadQuietly, save, enqueue } = stateFile<X>({
    ...{ dir: o.dir, log: o.log },
    prepare: (state) => {
      inStageOrder(state.job.plan);
      // Whole-plan evidence from a running job also proves each prefix of that same plan.
      for (const stage of stages) {
        const admission = state.job.admitted[stage];
        if (admission?.plan === state.job.planHash)
          admission.plan = stagePlanHash(state.job, stage);
      }
      for (const evidence of state.evidence)
        if (evidence.plan === state.job.planHash)
          evidence.plan = stagePlanHash(state.job, evidence.stage);
    },
    saved: (state) => o.saved?.(summary(state)),
  });

  /** Initial plans and amendments pass the same local, remote and project checks. */
  async function checkPlan(plan: Plan<X>, fresh: boolean, recorded?: Plan<X>): Promise<string> {
    const errors = validatePlan(plan, profile);
    if (errors.length) throw new Error(errors.join('\n'));
    inStageOrder(plan);
    errors.push(
      ...(await o.forge(plan.repository).checkRemote({
        remote: plan.remote,
        branches: stages.map((s) => `${plan.branchPrefix}-${s}`),
        fresh,
      })),
    );
    const base = await vcs.fetchBranch(plan.remote, plan.baseBranch);
    errors.push(...((await profile.checkPlan?.(plan, { root, vcs, base, recorded })) ?? []));
    if (errors.length) throw new Error(errors.join('\n'));
    return base;
  }

  /** Failed operations retain role threads, but never an unreviewed plan or evidence. */
  async function withState<T>(state: State<X>, fn: () => Promise<T>): Promise<T> {
    try {
      const result = await fn();
      await save(state);
      return result;
    } catch (error) {
      const recorded = await load();
      if (recorded && hash(recorded.job.reviewers) !== hash(state.job.reviewers)) {
        recorded.job.reviewers = state.job.reviewers;
        await save(recorded);
      }
      throw error;
    }
  }

  function withOwnedJob<T>(name: string, thread: string, fn: (state: State<X>) => Promise<T>) {
    return enqueue(name, async () => {
      const state = await load();
      if (state?.job.owner !== thread)
        throw new Error(`This thread does not own a ${profile.name} job`);
      return withState(state, () => fn(state));
    });
  }

  // ## The worker's operations
  //
  // Every operation but `plan` acts on the job the calling thread owns, in the queue.

  const operations: Operation[] = [
    {
      name: 'plan',
      description: `${guidance('planning')} Record the plan once. Blocks for design review and returns findings. Use amend for later changes.`,
      schema: { type: 'object', properties: { plan: { type: 'object' } }, required: ['plan'] },
      run: (input, thread, signal) =>
        enqueue(tool('plan'), async () => {
          const plan = input.plan as Plan<X>;
          const recorded = await load();
          if (recorded && recorded.job.owner !== thread)
            throw new Error('Another thread owns the job');
          if (recorded) throw new Error('A plan is recorded; amend it.');
          const base = await checkPlan(plan, true);
          const state = newState(thread, plan);
          for (const path of new Set(profile.sizeSources(plan))) {
            const text = await vcs.readFileAt(base, path);
            if (text === undefined) throw new Error(`The module source ${path} is missing`);
            state.job.sourceTokens += await countTokens(text, path);
          }
          await reviewDesign(state, base, signal);
          await save(state);
          return newFindingsMessage(state, `${summary(state)} ${guidance('claiming')}`);
        }),
    },
    {
      name: 'amend',
      description: `${guidance('planning')} Amend the recorded plan with a one-line reason and whole replacement parts: header is every field except stages; stages names the complete stage parts to replace. Reviews only the changed parts. Invalidates the first changed part and every stage after it.`,
      schema: {
        type: 'object',
        properties: {
          reason: { type: 'string' },
          header: { type: 'object' },
          stages: {
            type: 'object',
            properties: Object.fromEntries(stages.map((s) => [s, { type: 'object' }])),
            additionalProperties: false,
          },
        },
        required: ['reason'],
      },
      run: (input, thread, signal) =>
        withOwnedJob(tool('amend'), thread, async (state) => {
          const { jo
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
import { blankOnlyFiles, filesOutside, parseDiff } from './diff.ts';
import type { State } from './job.ts';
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

/** Why the candidate cannot be the stage, before spending an assessment. */
export async function checkClaim<X extends object>(o: {
  root: string;
  vcs: Vcs;
  profile: Profile<X>;
  state: State<X>;
  stage: Stage;
  base: string;
  candidate: string;
}): Promise<string[]> {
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
    return [`it changes ${stray.join(', ')}, outside ${paths.join(', ')}; revert or amend`];
  const problems = blankOnlyFiles(own).map((p) => `${p} changes only blank lines; restore it`);
  for (const { path } of files) {
    const before = await vcs.readFileAt(base, path);
    const after = await vcs.readFileAt(candidate, path);
    if (after !== undefined) problems.push(...ruleViolations(profile.rules, path, before, after));
  }
  const tests = citedTests(plan, stage).map((t) => ({ path: t.path, test: t.name }));
  problems.push(
    ...(await checkRefs(root, tests)),
    ...(await missingFixes(vcs, state, stage, candidate)),
    ...((await profile.checkClaim?.({ root, vcs, plan, stage, base, candidate, files })) ?? []),
  );
  return problems;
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
    state headRefOid url mergeable baseRefName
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

  // GitHub reports UNKNOWN while it computes mergeability; only a known conflict is raised. As a
  // CI finding it holds no admission, so the rebased stage can still publish, and it closes once
  // the PR merges cleanly again.
  if (pr.state === 'OPEN' && pr.mergeable === 'CONFLICTING')
    findings.push({
      ...finding(
        'ci',
        `conflict:${stage}`,
        `PR #${number} conflicts with ${pr.baseRefName}`,
        `Rebase the stack onto ${pr.baseRefName}, resolve each conflict in the stage it belongs to, then claim the stages again from the first.`,
        pr.url,
      ),
      revision: head ?? pr.headRefOid,
    });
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
import { fails, type CheckResult } from './checks.ts';
import type { Band } from './size.ts';
import { planParts, type Amendment, type Plan } from './plan.ts';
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
  /** Completed assessments in order; retries append rather than replacing earlier attempts. */
  evidence: Evidence[];
  findings: Record<string, Finding>;
}

export interface Job<X = {}> {
  /** The worker thread, which drives the job from its plan to its retrospective. */
  owner: string;
  plan: Plan<X>;
  /** Hash of the last successfully reviewed plan; empty until the first review completes. */
  planHash: string;
  /** Frozen before the first stage; amendments cannot buy more room, only {@link sizeGrants}. */
  sourceTokens: number;
  /** Tokens operators added to every size limit. */
  sizeGrants: { tokens: number; at: string; by: string }[];
  /**
   * Revisions operators let grow past their reviewed stage's floor, once each. `applied` is set
   * when the waived revision is admitted: its size becomes the stage's floor, lowered only by
   * reviews from the `evidence` count on.
   */
  floorWaivers: {
    stage: Stage;
    candidate: string;
    at: string;
    by: string;
    applied?: { tokens: number; evidence: number };
  }[];
  /**
   * Benchmark slowdowns operators accepted, each for one bench `command` of one revision of a
   * stage, with the failure they saw. Claiming that revision again runs every check, and lets that
   * command's slowdown through, as a failure, to the cited tests, reproductions and reviewers.
   */
  benchWaivers: {
    stage: Stage;
    candidate: string;
    command: string;
    problem: string;
    reason: string;
    at: string;
    by: string;
  }[];
  /** The last claim the floor refused, which an operator may waive. */
  floorRefusal?: { stage: Stage; candidate: string; tokens: number; floor: number };
  /** The size band of the last measured claim, refused or not, and how often it repeated. */
  pressure?: { band: Band; repeats: number; stage: Stage; tokens: number };
  started: string;
  admitted: Partial<Record<Stage, { candidate: string; base: string; plan: string }>>;
  prs: Partial<Record<Stage, PR>>;
  /**
   * Admitted stages whose PR merged into the base branch, by the commit that brought them in, with
   * the size they carried, which the stages after them still count.
   */
  merged?: Partial<Record<Stage, { number: number; commit: string; tokens: number }>>;
  /** PR heads pushed outside the plugin that an operator accepted as published. */
  adopted?: { stage: Stage; head: string; replaced: string; at: string; by: string }[];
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
  /** One thread per reviewer role, shared by plan reviews and every stage of this job. */
  reviewers?: Record<string, string>;
  amendments?: Amendment[];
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
  /** Historical thread links, not the job's current role registry. Empty when checks failed. */
  reviewers: string[];
  /** Number of amendments the reviewers had seen for this assessment. */
  amendments?: number;
  tokens: number;
  /** The stage's own growth over its base, which its growth floor bounds. */
  stageTokens?: number;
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
  readonly reviewer?: { role: string; thread?: string };
  /** The worker's no-change for a confirmed reviewer finding, until it is closed. */
  dispute?: Dispute;
  links: string[];
  /** The forge comments to answer and threads to resolve; each is dropped once done. */
  replies?: { pr: number; comment?: number; thread?: string }[];
  /** The PRs a reply was posted on. */
  answered?: number[];
  closed?: {
    /**
     * `superseded`: the same failure was reported again on a newer revision. `waived`: the check
     * failed again, but an operator, `approvedBy`, accepted its slowdown for the `reason` given.
     */
    resolution: 'fixed' | 'no-change' | 'passed' | 'superseded' | 'waived';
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
    ...{ owner, plan, planHash: '', started: new Date().toISOString() },
    ...{ sourceTokens: 0, sizeGrants: [], floorWaivers: [], benchWaivers: [] },
    ...{ admitted: {}, prs: {}, used: 0, grants: [], created: 0, delivered: 0, posted: [] },
  };
  return { job, evidence: [], findings: {} };
}

export const budget = (job: Job) =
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
import { isDeepStrictEqual } from 'node:util';
import type { Profile, Stage } from './ports.ts';

/** A test named as evidence: `name` is defined in the file at `path` from `stage` on. */
export interface Test {
  path: string;
  name: string;
  stage: Stage;
}

/** Behavior callers rely on, and the tests that pin it. */
export interface ContractItem {
  behavior: string;
  tests: Test[];
  /**
   * Set, with the reason, when only the boundary between the two languages can observe the
   * behavior, such as a memory layout, a callback or who frees an allocation. The profile may
   * then accept tests of the boundary layer alone.
   */
  boundary?: string;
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
  contract: ContractItem[];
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

/** The whole header and the ordered stage parts; every non-stage field belongs to the header. */
export function planParts(plan: Plan): Record<string, unknown> {
  const { stages, ...header } = plan;
  return { header, ...stages };
}

/** A replacement-part amendment, retained for reviewers and the PR record. */
export interface Amendment {
  reason: string;
  parts: string[];
  diff: string;
}

/** Only changed parts, with unchanged leading and trailing lines omitted from each diff. */
export function planChange(before: Plan, after: Plan, reason: string): Amendment {
  const old = planParts(before);
  const next = planParts(after);
  const parts = Object.keys(next).filter((part) => !isDeepStrictEqual(old[part], next[part]));
  const diff = parts
    .map((part) => {
      const a = JSON.stringify(old[part], null, 2).split('\n');
      const b = JSON.stringify(next[part], null, 2).split('\n');
      let start = 0;
      while (start < a.length && start < b.length && a[start] === b[start]) start++;
      let endA = a.length;
      let endB = b.length;
      while (endA > start && endB > start && a[endA - 1] === b[endB - 1]) {
        endA--;
        endB--;
      }
      return [
        `--- ${part}`,
        `+++ ${part}`,
        `@@ -${start + 1},${endA - start} +${start + 1},${endB - start} @@`,
        ...a.slice(start, endA).map((line) => `-${line}`),
        ...b.slice(start, endB).map((line) => `+${line}`),
      ].join('\n');
    })
    .join('\n\n');
  return { reason, parts, diff };
}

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
    (c) =>
      `- ${c.behavior} Tests: ${c.tests.map(testName).join(', ')}` +
      (c.boundary === undefined ? '' : ` Boundary only: ${c.boundary}`),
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
  /** Alerts the operator without feeding private measurements back to the worker. */
  notify(message: string): Promise<void>;
  /** The name the worker calls an operation by. */
  toolName(operation: string): string;
  /** A read-only reviewer thread under the worker `parent`, told it is `role`. */
  startReviewer(o: { parent: string; labels: string[]; role: string }): Promise<string>;
  /** Latest reviewer input context estimate, including cached tokens. */
  reviewerTokens(thread: string): Promise<number>;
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
  /**
   * PR `number`'s head now, or the head it merged and the commit that brought it into its base,
   * which a squash or rebase makes a new one.
   */
  pull(number: number): Promise<{ head: string; merged?: string }>;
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
  /** Original module files whose syntax determines the port's private size allowance. */
  sizeSources(plan: Plan<X>): string[];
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
  /**
   * What the plan gets wrong about the repository at `base`, once it is well formed. `recorded` is
   * the plan an amendment replaces, absent for a new plan, so rules added after a job was planned
   * can spare what the amendment leaves unchanged.
   */
  checkPlan?(
    plan: Plan<X>,
    o: { root: string; vcs: Vcs; base: string; recorded?: Plan<X> },
  ): Promise<string[]>;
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
- **Issue #12532** (2026-12-07): **[BUG] Search on Flash: TAG compaction fails with "operand's last doc id is not greater than previous operands'" and the shard aborts (SIGABRT) while indexing ~100M HASHes**
  *Symptoms*: **Describe the bug**  On Redis Software Flex with Search on Flash, building a new index over about 100M existing HASHes crashed the shard. The Search log showed an inverted-index merge-order error:  ``` operand's last doc id is not greater than previous operands' ```  A failed TAG column-family compaction and a Search panic followed. Redis exited with SIGABRT (signal 6) and restarted inside the same container. There were no OOM or OOM-kill events.  This is filed separately from #12458, which mentions this abort only as possibly related. A shard abort is a different symptom from wrong TAG membership, and no shared cause is established.  **To Reproduce** (one full-scale run; no minimal reproduction yet)  1. Dedicated Flex database: one shard, Search on Flash, 12 GiB Flex RAM cache, 24 GiB container memory limit, persistence off. 2. One client writes 99,997,497 HASHes under one prefix (105 fields, the ClickBench `hits` table), taking about 3 h 40 min. 3. Create `FT.CREATE … ON HASH … SKIPINITIALSCAN` with 77 `NUMERIC` and 28 `TAG SEPARATOR "\x1f" CASESENSITIVE INDEXEMPTY` attributes, with no `SORTABLE`. 4. Feed existing HASHes to the index by rewriting one field with its existing value, in batches of up to 256 keys via a Redis Function. This comes from our client code at the commit used; the run did not log it separately. 5. Indexing ran at about 3,770 documents/s. The last sample before the abort showed 1,584,640 indexed documents and zero indexing failures.  After restart, the

- **Issue #12458** (2026-11-29): **[BUG] Flex TAG INDEXEMPTY GC can add empty-valued documents to a nonempty TAG result**
  *Symptoms*: **Describe the bug**  On Redis Software Flex with Search on Flash, a TAG field declared with `INDEXEMPTY` returned an empty-valued HASH for a nonempty TAG query after native index GC. Before GC the query returned only the correct nonempty document; the HASH values did not change.  This was reproduced on Software/Flex only, not Redis Community. Please route to the appropriate Software/Flex component if the fix belongs outside this repository.  **Captured reproduction sequence**  These names are sanitized; no backend connection details or credentials are included.  1. On a dedicated empty Flex database with Search on Flash, create an `ON HASH` index for a unique prefix, schema `f TAG SEPARATOR <U+001F> CASESENSITIVE INDEXEMPTY`. 2. Write HASHes in this order: `empty` with `f=""`, `redis` with `f="redis"`, then `deleted` with `f="search"`. 3. Delete `deleted`. Before GC: `*` returns `empty, redis`; `@f:{redis}` returns only `redis`; `@f:{search}` returns no documents; `@f:{""}` returns only `empty`. 4. Run a native index GC cycle in the isolated test fixture. The captured GC invocation completed successfully. 5. After GC, `@f:{redis}` returns both `empty` and `redis`. `HGET empty f` still returns the empty string. The all-document query still returns the same two surviving HASHes; the deleted `search` value still has no match.  We have not established how frequently an ordinary workload reaches this state or reproduced it on a newer supported Software build.  **Expected behavior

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

### Incident Patch 1: `b35a6dc4` (2026-12-09)
**Commit Message**: rust-port: let operators waive a benchmark regression (#12867)

A stage whose bench check measures Rust slower than C could never be
admitted, even when a maintainer accepts the regression and judges
performance with macro benchmarks instead.

The operator-only command 'Waive a benchmark regression' offers the
latest claim that failed only on a measured slowdown, never a crashed or
incompletely measured bench, and records the operator's reason. The
waiver covers one stage, one exact revision and one bench command.
Claiming that revision again runs every check; the bench stays recorded
as failed, its finding closes as waived rather than passed, and the
cited tests, reproductions, reviewers and admission go on as usual.
Reviewers and the stage PR are told it failed and why it was waived.
A new revision needs another waiver.

Amp-Thread-ID: https://ampcode.com/threads/T-0bedf2fc-45be-46d5-863d-7ff3f947472c

Co-authored-by: Amp <[REDACTED_EMAIL]>

**File**: `.amp/plugins/rust-port/README.md` (modified, +10/-1)
```diff
@@ -80,7 +80,16 @@ and changed-part diff. A claim under an unreviewed plan is refused. Each
    floor withdraws the refusal from waiving.
 2. **Checks**, in cost-ordered groups, one at a time: every check in a group runs and its failures
    are reported together, stopping before the next group if any failed. Bench runs alone, last;
-   then every fixed finding's reproduction.
+   then every fixed finding's reproduction. A maintainer who accepts a benchmark slowdown, say to
+   judge it with macro benchmarks instead, has an operator run **rust-port: Waive a benchmark
+   regression** in the worker's thread. It offers the latest claim of a stage that failed only
+   because a bench check measured Rust too slow, never a bench that crashed or measured
+   incompletely, and records the reason given. Claiming that exact revision again runs every
+   check; that bench command's slowdown stays a failure in the evidence, its finding closes as
+   `waived`, not `passed`, and the cited tests, reproductions, reviewers and admission go on as
+   usual. Reviewers and the PR are told it failed and why it was waived. A waiver covers one
+   revision and one bench command: any other failure still holds the claim back, and a fix in
+   a new revision, even a rebase, needs another.
 3. **Reviewers**, if all passed: one thread per role for the whole job, including the plan and
    its amendments. Threads rotate near 200k context tokens with their role's open and closed
    findings. A finding blocks only if its failing test fails, its deletion keeps the tests
```

**File**: `.amp/plugins/rust-port/amp/plugin.ts` (modified, +26/-0)
```diff
@@ -398,6 +398,32 @@ export default async function (amp: PluginAPI) {
     },
   );
 
+  command(
+    'waive-bench',
+    'Waive a benchmark regression',
+    "Operator-only: accept one revision's benchmark slowdown, with the reason, so its claim goes on",
+    async (ctx) => {
+      const refusal = await port.benchRefusal();
+      if (!refusal) return ctx.ui.notify('No claim is held back only by a benchmark slowdown');
+      const { stage, candidate, command, problem } = refusal;
+      const WAIVE = `Waive it for ${stage} at ${candidate.slice(0, 10)}`;
+      const choice = await ctx.ui.select({
+        title: 'Waive the benchmark regression?',
+        message: `${stage} at ${candidate}: \`${command}\` failed: ${problem}\n\nA waiver lets this exact revision's slowdown in this check through, recorded as a failure with your reason on its PR. Claiming it again runs every check, the cited tests, reproductions and reviewers; any other failure still holds it back. A new revision needs a new waiver.`,
+        options: [WAIVE, 'Keep the benchmark gate'],
+        requireHuman: true,
+      });
+      if (choice !== WAIVE) return;
+      const reason = await ctx.ui.input({
+        title: 'Why is this regression accepted?',
+        helpText: 'Recorded with the waiver and shown on the stage PR.',
+        requireHuman: true,
+      });
+      if (!reason?.trim()) return ctx.ui.notify('No reason given, so nothing was waived');
+      await port.waiveBench(refusal, reason, amp.system.user?.email ?? 'unknown');
+    },
+  );
+
   command(
     'settle',
     'Settle a disputed finding',
```

**File**: `.amp/plugins/rust-port/core/checks.ts` (modified, +19/-2)
```diff
@@ -40,8 +40,19 @@ export interface CheckResult extends Check {
    * performance claim is measured by.
    */
   measurements?: Record<string, number>;
+  /** The operator who let this failed check's {@link slowdown} through, and why; it still failed. */
+  waived?: { by: string; at: string; reason: string };
 }
 
+/** Whether a check holds its stage back: it failed, and no operator waived the failure. */
+export const fails = (c: CheckResult) => !!c.problem && !c.waived;
+
+/**
+ * Whether a check failed only because a benchmark judge found Rust too slow: it measured every
+ * benchmark, so the failure is a regression an operator may waive, not a broken run.
+ */
+export const slowdown = (c: CheckResult) => c.kind === 'bench' && !!c.problem && !!c.measurements;
+
 /** Where checks and trials run: the checkout, a directory for their logs, and the claim's signal and environment. */
 export interface CheckEnv {
   root: string;
@@ -53,6 +64,8 @@ export interface CheckEnv {
   plan: Plan<any>;
   judges: Record<string, Judge<any>>;
   debug: (message: string) => void;
+  /** The operator's waiver of a failed check's slowdown, if one covers it. */
+  waive?: (result: CheckResult) => CheckResult['waived'];
 }
 
 export const readLog = async (path: string) =>
@@ -84,11 +97,15 @@ export async function runChecks(run: CheckEnv, groups: Check[][]): Promise<Check
                 plan,
               });
       Object.assign(result, verdict);
+      if (slowdown(result)) {
+        const waived = run.waive?.(result);
+        if (waived) result.waived = waived;
+      }
       run.debug(
-        `check \`${check.command}\` ${result.problem ?? 'passed'} in ${result.ms}ms: ${log}`,
+        `check \`${check.command}\` ${result.problem ?? 'passed'}${result.waived ? ` (waived by ${result.waived.by})` : ''} in ${result.ms}ms: ${log}`,
       );
       results.push(result);
-      failed ||= !!result.problem;
+      failed ||= fails(result);
     }
     if (failed) break;
   }
```

**File**: `.amp/plugins/rust-port/core/engine.ts` (modified, +107/-18)
```diff
@@ -24,7 +24,15 @@
  */
 import { mkdir, writeFile } from 'node:fs/promises';
 import { join } from 'node:path';
-import { readLog, runChecks, testRan, type CheckEnv, type CheckResult } from './checks.ts';
+import {
+  fails,
+  readLog,
+  runChecks,
+  slowdown,
+  testRan,
+  type CheckEnv,
+  type CheckResult,
+} from './checks.ts';
 import {
   confirmProposals,
   performanceVerdict,
@@ -596,6 +604,11 @@ export function engine<X extends object>(o: EngineOptions<X>) {
       job.used++;
       evidence = result.evidence;
       state.evidence.push(evidence);
+      // A waived slowdown failed again: its finding closes as waived, never as passed.
+      for (const c of evidence.checks.filter((c) => c.waived))
+        for (const f of outstanding(state))
+          if (f.stage === stage && f.key === checkKey(stage, c))
+            f.closed = { resolution: 'waived', reason: c.waived!.reason, approvedBy: c.waived!.by };
       replaceFindings(state, stage, 'check', await checkFailures(evidence));
       addFindings(state, result.findings);
       // Saved before the forge is asked, so a forge failure cannot lose the evidence.
@@ -744,6 +757,12 @@ export function engine<X extends object>(o: EngineOptions<X>) {
     const env: CheckEnv = {
       ...{ root, dir, vcs, signal: stop, plan: job.plan, judges: profile.judges, debug },
       vars: { ...profile.checkEnv, CLAIM_BASE: base, CLAIM_CANDIDATE: candidate },
+      waive: (c) => {
+        const w = job.benchWaivers.find(
+          (w) => w.stage === stage && w.candidate === candidate && w.command === c.command,
+        );
+        return w && { by: w.by, at: w.at, reason: w.reason };
+      },
     };
     const planned = job.plan.stages[stage].checks;
     const checks: CheckResult[] = await runChecks(env, planned);
@@ -755,7 +774,7 @@ export function engine<X extends object>(o: EngineOptions<X>) {
       });
     // A failed check already rejects the candidate, and the checks after it ran none of their
     // tests, so neither the cited tests nor the fixes' reproductions are looked at.
-    const rejected = checks.some((c) => c.problem);
+    const rejected = checks.some(fails);
     if (!rejected) {
       const logs = (await Promise.all(checks.map((c) => readLog(c.log)))).join('\n');
       const unrun = citedTests(job.plan, stage).filter((t) => !testRan(logs, t.name));
@@ -776,7 +795,7 @@ export function engine<X extends object>(o: EngineOptions<X>) {
     }
 
     const earlier = reviewedEvidence(state, stage);
-    const failing = checks.some((c) => c.problem);
+    const failing = checks.some(fails);
     const same = failing
       ? undefined
       : earlier.find((e) => e.patch === patch && e.plan === stagePlanHash(job, stage));
@@ -796,6 +815,7 @@ export function engine<X extends object>(o: EngineOptions<X>) {
         amendments: job.amendments?.slice(prior?.amendments ?? 0),
         stat: diffStat(parseDiff(text)),
         notes: profile.describeChange?.(parseDiff(text)),
+        waived: checks.filter((c) => c.waived),
         ...{ signal: stop, timeoutMs, debug },
       });
     }
@@ -815,26 +835,33 @@ export function engine<X extends object>(o: EngineOptions<X>) {
     return { evidence, findings };
   }
 
-  /** Failed checks, as findings that only a later passing assessment closes. */
+  /**
+   * Failed checks, as findings that only a later passing assessment, or the operator's waiver of
+   * the same revision's slowdown, closes.
+   */
   async function checkFailures(evidence: Evidence): Promise<NewFinding[]> {
     const { stage, candidate } = evidence;
     return Promise.all(
-      evidence.checks
-        .filter((c) => c.problem)
-        .map(async (c) => {
-          const tail = (await readLog(c.log)).trimEnd().split('\n').slice(-20).join('\n');
-          return {
-            ...{ key: `check:${stage}:${c.kind}:${c.command}`, source: 'check' as const, stage },
-            ...{ revision: candidate, blocking: true, title: `${c.kind} check ${c.problem}` },
-            body: [c.log && `Log: ${c.log}`, 'Fix the failure and claim again.', tail]
-              .filter(Boolean)
-              .join('\n'),
-            links: [],
-          };
-        }),
+      evidence.checks.filter(fails).map(async (c) => {
+        const tail = (await readLog(c.log)).trimEnd().split('\n').slice(-20).join('\n');
+        const waivable =
+          slowdown(c) &&
+          `Only an operator can accept this slowdown for this exact revision, with ${profile.name}: Waive a benchmark regression; if a maintainer accepted it, report that with ${tool('blocked')}.`;
+        return {
+          ...{ key: checkKey(stage, c), source: 'check' as const, stage },
+          ...{ revision: candidate, blocking: true, title: `${c.kind} check ${c.problem}` },
+          body: [c.log && `Log: ${c.log}`, 'Fix the failure and claim again.', waivable, tail]
+            .filter(Boolean)
+            .join('\n'),
+          links: [],
+        };
+      }
```

**File**: `.amp/plugins/rust-port/core/job.ts` (modified, +28/-6)
```diff
@@ -12,7 +12,7 @@
  * findings, which are everything left to do. Functions here only read and change that state.
  */
 import { createHash } from 'node:crypto';
-import type { CheckResult } from './checks.ts';
+import { fails, type CheckResult } from './checks.ts';
 import type { Band } from './size.ts';
 import { planParts, type Amendment, type Plan } from './plan.ts';
 import type { PR, Stage } from './ports.ts';
@@ -57,6 +57,20 @@ export interface Job<X = {}> {
     by: string;
     applied?: { tokens: number; evidence: number };
   }[];
+  /**
+   * Benchmark slowdowns operators accepted, each for one bench `command` of one revision of a
+   * stage, with the failure they saw. Claiming that revision again runs every check, and lets that
+   * command's slowdown through, as a failure, to the cited tests, reproductions and reviewers.
+   */
+  benchWaivers: {
+    stage: Stage;
+    candidate: string;
+    command: string;
+    problem: string;
+    reason: string;
+    at: string;
+    by: string;
+  }[];
   /** The last claim the floor refused, which an operator may waive. */
   floorRefusal?: { stage: Stage; candidate: string; tokens: number; floor: number };
   /** The size band of the last measured claim, refused or not, and how often it repeated. */
@@ -155,8 +169,11 @@ export interface Finding {
   /** The PRs a reply was posted on. */
   answered?: number[];
   closed?: {
-    /** `superseded`: the same failure was reported again on a newer revision. */
-    resolution: 'fixed' | 'no-change' | 'passed' | 'superseded';
+    /**
+     * `superseded`: the same failure was reported again on a newer revision. `waived`: the check
+     * failed again, but an operator, `approvedBy`, accepted its slowdown for the `reason` given.
+     */
+    resolution: 'fixed' | 'no-change' | 'passed' | 'superseded' | 'waived';
     reason?: string;
     evidence?: FileRef[];
     /** Who accepted the no-change of a confirmed reviewer finding: its reviewer or a human. */
@@ -226,7 +243,7 @@ export function hash(...parts: unknown[]): string {
 export function newState<X extends object>(owner: string, plan: Plan<X>): State<X> {
   const job: Job<X> = {
     ...{ owner, plan, planHash: '', started: new Date().toISOString() },
-    ...{ sourceTokens: 0, sizeGrants: [], floorWaivers: [] },
+    ...{ sourceTokens: 0, sizeGrants: [], floorWaivers: [], benchWaivers: [] },
     ...{ admitted: {}, prs: {}, used: 0, grants: [], created: 0, delivered: 0, posted: [] },
   };
   return { job, evidence: [], findings: {} };
@@ -299,7 +316,8 @@ export const evidenceFor = (
       e.stage === stage && e.candidate === o.candidate && e.base === o.base && e.plan === o.plan,
   );
 
-export const passed = (evidence: Evidence) => evidence.checks.every((c) => !c.problem);
+/** Whether nothing in the evidence holds the stage back; a waived slowdown still shows as failed. */
+export const passed = (evidence: Evidence) => !evidence.checks.some(fails);
 
 /** The stage's reviewed evidence, including before amendments, oldest first. */
 export const reviewedEvidence = (state: State, stage: Stage) =>
@@ -539,7 +557,11 @@ export function runReport(state: State): string {
     `- ${assessed.join('; ')}.`,
     `- ${findings.length} findings: ${tally((f) => f.source, ['review', 'plan', 'comment', 'check', 'ci'])}. ` +
       `${reviewed.filter((f) => f.blocking).length} of ${reviewed.length} reviewer findings confirmed or citing a rule.`,
-    `- Closed: ${tally((f) => f.closed?.resolution, ['fixed', 'no-change', 'passed', 'superseded'])}.`,
+    `- Closed: ${tally((f) => f.closed?.resolution, ['fixed', 'no-change', 'passed', 'superseded', 'waived'])}.`,
+    ...job.benchWaivers.map(
+      (w) =>
+        `- \`${w.stage}\` at ${w.candidate.slice(0, 10)}: benchmark regression waived by ${w.by} on ${w.at}: ${w.reason} The check \`${w.command}\` failed: ${w.problem}`,
+    ),
     ...Object.entries(job.merged ?? {}).map(
       ([s, m]) => `- \`${s}\` merged as #${m!.number} in ${m!.commit.slice(0, 10)}.`,
     ),
```

**File**: `.amp/plugins/rust-port/core/review.ts` (modified, +5/-1)
```diff
@@ -11,6 +11,7 @@
  * Reviewer threads: what they are told, how a stage's reviewers run, and the proposals they reply
  * with, which {@link confirmProposals} then tries.
  */
+import type { CheckResult } from './checks.ts';
 import type { FileRef, Finding, Measurement, Repro } from './job.ts';
 import { describePlan, type Amendment, type Plan } from './plan.ts';
 import type { Host, Profile, Stage } from './ports.ts';
@@ -82,6 +83,8 @@ interface StageReview<X extends object> {
   stat: string;
   /** What the profile asks reviewers to look at in this diff. */
   notes?: string;
+  /** Checks that failed on a slowdown an operator waived, so reviewers are not told they passed. */
+  waived?: CheckResult[];
 }
 
 const at = (r: { path: string; line?: number }) => `${r.path}${r.line ? `:${r.line}` : ''}`;
@@ -142,9 +145,10 @@ ${o.stat}
 
 These checks passed: ${checks
     .flat()
+    .filter((c) => !o.waived?.some((w) => w.command === c.command))
     .map((c) => `\`${c.command}\``)
     .join(', ')}.
-${o.notes ? `\n${o.notes}\n` : ''}
+${(o.waived ?? []).map((w) => `\`${w.command}\` failed: ${w.problem} ${w.waived!.by} waived it: ${w.waived!.reason}\n`).join('')}${o.notes ? `\n${o.notes}\n` : ''}
 Repository rules are in ${o.profile.ruleFiles}.
 
 ## The plan
```

**File**: `.amp/plugins/rust-port/core/state-file.ts` (modified, +1/-0)
```diff
@@ -54,6 +54,7 @@ export function stateFile<X>(o: {
     }
     state.job.sizeGrants ??= [];
     state.job.floorWaivers ??= [];
+    state.job.benchWaivers ??= [];
     for (const finding of Object.values(state.findings) as any[]) {
       const reviewer = finding.reviewer;
       if (reviewer?.label) {
```

**File**: `.amp/plugins/rust-port/core/test/engine.test.ts` (modified, +89/-0)
```diff
@@ -231,6 +231,95 @@ test('an operator waiver lets one refused revision past the floor, then bounds l
   assert.match(await run('claim', { stage: 'a', revision: same }), /Stage a admitted/);
 });
 
+/** Stage `a` with bench checks that read `files`: a log saying `slow` measures Rust 1.12x C. */
+async function benching(files = ['a/speed.txt']) {
+  const benched = structuredClone(plan);
+  for (const file of files)
+    benched.stages.a.checks.push([{ kind: 'bench', command: `cat ${file}` }]);
+  const judges: Profile['judges'] = {
+    bench: ({ log }) =>
+      log.includes('slow')
+        ? {
+            measurements: { chinese: 1.12 },
+            problem: 'is too slow compared with C: chinese 1.12x.',
+          }
+        : { measurements: { chinese: 0.9 } },
+  };
+  const fake = fakeHost();
+  return { ...fake, ...(await setup(fake.host, judges, benched)) };
+}
+
+test('a benchmark slowdown holds admission until an operator waives that revision, then the claim goes on', async () => {
+  const { port, run, commit, state, published, started, sent } = await benching();
+  const slow = await commit({ 'a/t.txt': 'pins\n', 'a/speed.txt': 'slow\n' });
+  assert.match(await run('claim', { stage: 'a', revision: slow }), /was not admitted/);
+  let saved = await state();
+  const [finding] = Object.values(saved.findings).filter((f) => f.source === 'check');
+  assert.match(finding.body, /Waive a benchmark regression/);
+  await assert.rejects(
+    run('close', { id: finding.id, resolution: 'no-change', reason: 'macro', evidence: [] }),
+    /closes itself once it passes/,
+  );
+  assert.equal(started.length, 0);
+  assert.equal(published.length, 0);
+  // Claiming the same revision again without a waiver fails the same way.
+  assert.match(await run('claim', { stage: 'a', revision: slow }), /was not admitted/);
+  assert.equal(isAdmitted((await state()).job, 'a'), false);
+
+  const refusal = (await port.benchRefusal())!;
+  assert.deepEqual(refusal, {
+    ...{ stage: 'a', candidate: slow, command: 'cat a/speed.txt' },
+    problem: 'is too slow compared with C: chinese 1.12x.',
+  });
+  await port.waiveBench(refusal, 'Macro benchmarks will judge it.', 'op@example.com');
+  assert.equal(await port.benchRefusal(), undefined);
+  assert.match(sent.at(-1)!.message, /op@example.com waived the benchmark regression of a/);
+
+  assert.match(await run('claim', { stage: 'a', revision: slow }), /Stage a admitted/);
+  saved = await state();
+  const bench = saved.evidence.at(-1)!.checks.find((c) => c.kind === 'bench')!;
+  assert.equal(bench.problem, 'is too slow compared with C: chinese 1.12x.');
+  assert.deepEqual(
+    { ...bench.waived, at: undefined },
+    { by: 'op@example.com', reason: 'Macro benchmarks will judge it.', at: undefined },
+  );
+  const closed = Object.values(saved.findings)
+    .filter((f) => f.source === 'check')
+    .map((f) => f.closed);
+  assert.deepEqual(closed.at(-1), {
+    ...{ resolution: 'waived', reason: 'Macro benchmarks will judge it.' },
+    approvedBy: 'op@example.com',
+  });
+  assert.ok(!closed.some((c) => c?.resolution === 'passed'));
+  // The reviewers ran, told the bench failed and was waived rather than that it passed.
+  assert.equal(started.length, 1);
+  const brief = sent.find((m) => m.thread === started[0].id)!.message;
+  assert.match(brief, /These checks passed: `echo pins`\./);
+  assert.match(brief, /`cat a\/speed.txt` failed: is too slow .* op@example.com waived it/);
+  assert.match(published.at(-1)!.body, /Benchmark regression waived.*Macro benchmarks/);
+  assert.match(published.at(-1)!.body, /benchmark regression waived by op@example.com/);
+});
+
+test('a benchmark waiver covers one revision and one bench command, never a broken bench', async () => {
+  const { port, run, commit } = await benching(['a/speed.txt', 'a/other.txt']);
+  const broken = await commit({ 'a/t.txt': 'pins\n' });
+  assert.match(await run('claim', { stage: 'a', revision: broken }), /was not admitted/);
+  assert.equal(await port.benchRefusal(), undefined);
+
+  const slow = await commit({ 'a/speed.txt': 'slow\n', 'a/other.txt': 'slow\n' });
+  await run('claim', { stage: 'a', revision: slow });
+  await port.waiveBench((await port.benchRefusal())!, 'Accepted.', 'op@example.com');
+  // The second bench command now runs, and its slowdown is not waived.
+  assert.match(await run('claim', { stage: 'a', revision: slow }), /was not admitted/);
+  const second = (await port.benchRefusal())!;
+  assert.deepEqual([second.candidate, second.command], [slow, 'cat a/other.txt']);
+
+  const fix = await commit({ 'a/t.txt': 'pins fixed\n' });
+  assert.match(await run('claim', { stage: 'a', revision: fix }), /was not admitted/);
+  const next = (await port.benchRefusal())!;
+  assert.deepEqual([next.candidate, next.command], [fix, 'cat a/speed.txt']);
+});
+
 test('a refusal is no longer offered for waiving once a later revision passes the floor', async () => {
   const { port, run, com
```

---

### Incident Patch 2: `54eb4ba8` (2026-12-09)
**Commit Message**: [MOD-21902] review-tier: count code lines and apply the procedure's small-fix and T1 rules (#12845)

* Count code lines for the review procedure's small-fix limit

The procedure now measures its small-fix limit in code lines: product
source without tests, mocks, inline Rust test modules, comments, or
blank lines. The floor reports that count next to the raw and counted
totals, so the review-tier session and the PR comment can show it.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Teach review-tier the procedure's small-fix and T1 rules

The procedure page now has a soft small-fix limit in code lines, a T1
small fix for error and breach paths, a narrower general T3 rule, and a
contract definition for INFO metrics. The skill measures all three line
counts, checks each T1 small-fix condition by name, and treats lock or
lifetime wording in a PR description as a reason to inspect the code
rather than as a T3 verdict.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Count pointer writes as code and settle the soft small-fix limit

A line starting with `*` was always a comment, so `*err = 1;` dropped
out of the code count and out of the T3 hunk rules. Treat `*` as a
block-c

**File**: `.github/scripts/review_tier.py` (modified, +69/-5)
```diff
@@ -61,6 +61,9 @@ class FileDiff:
     new_path: str | None  # None for a deleted file
     # Each hunk line with its prefix: " " context, "-" removed, "+" added.
     lines: list[str] = field(default_factory=list)
+    # The text git prints after a hunk's `@@` header (the enclosing item),
+    # keyed by the index in `lines` of the hunk's first line.
+    hunk_context: dict[int, str] = field(default_factory=dict)
 
     @property
     def path(self) -> str:
@@ -169,6 +172,7 @@ def parse_diff(diff: str) -> list[FileDiff]:
             old_count, new_count = m.groups()
             old_left = 1 if old_count is None else int(old_count)
             new_left = 1 if new_count is None else int(new_count)
+            cur.hunk_context[len(cur.lines)] = text[m.end() :].strip()
     return files
 
 
@@ -211,7 +215,24 @@ def any_glob(*patterns: str) -> Callable[[str], bool]:
 )
 # Matches the `*.txt` test-data glob, but defines test targets, so it counts.
 is_build_file = any_glob("**/CMakeLists.txt")
-COMMENT = re.compile(r"^\s*(//|/\*|\*)")
+# A block comment's continuation `*` is followed by a space or the line end, which
+# a dereference such as `*err = 1;` never is.
+COMMENT = re.compile(r"^\s*(//|/\*|\*/|\*(\s|$))")
+# Test doubles and test-support crates that live outside the test directories.
+is_test_support = any_glob(
+    "**/redis_mock/**",
+    "**/mock/**",
+    "**/mock.rs",
+    "**/mock_*.rs",
+    "**/*_test_utils/**",
+    "**/*_bencher/**",
+    "**/tracing_assert/**",
+)
+CFG_TEST = re.compile(r"^\s*#\[cfg\(test\)\]\s*$")
+RUST_ATTR = re.compile(r"^\s*#\[")
+INLINE_MOD = re.compile(r"^(\s*)(?:pub(?:\([^)]*\))?\s+)?mod\s+\w+\s*\{\s*$")
+# A hunk header names only the enclosing item, not its `#[cfg(test)]`.
+TEST_MOD_CONTEXT = re.compile(r"^(?:pub(?:\([^)]*\))?\s+)?mod\s+\w*tests?\w*\s*\{")
 
 
 Matcher = Callable[[Sequence[FileDiff]], Iterator[tuple[str, str]]]
@@ -407,19 +428,61 @@ def generated(path: str, exists: Callable[[str], bool]) -> bool:
     return p.name in ("parser.c", "parser.h") and exists(str(p.with_name("parser.y")))  # Lemon
 
 
+def code_lines(f: FileDiff) -> int:
+    """Added and removed lines that are neither blank nor comments, outside
+    inline Rust test modules.
+
+    A test module is a `mod name {` right after `#[cfg(test)]`, up to the `}`
+    at its indentation, or a hunk whose header names a `mod tests {`. Each
+    hunk starts outside a test module unless its header says otherwise, and
+    both sides of the diff share one walk, so this is an estimate.
+    """
+    rust = f.path.endswith(".rs")
+    pending = False
+    test_mod_end: str | None = None  # the line that closes the test module
+    n = 0
+    for i, line in enumerate(f.lines):
+        text = line[1:]
+        if rust and i in f.hunk_context:
+            # Lines between hunks are unseen, so each hunk starts from its header alone.
+            pending = False
+            test_mod_end = "}" if TEST_MOD_CONTEXT.match(f.hunk_context[i]) else None
+        if rust and test_mod_end is None:
+            if CFG_TEST.match(text):
+                pending = True
+            elif pending and not RUST_ATTR.match(text):
+                if m := INLINE_MOD.match(text):
+                    test_mod_end = m.group(1) + "}"
+                pending = False
+        in_tests = test_mod_end is not None
+        if in_tests and text.rstrip() == test_mod_end:
+            test_mod_end = None
+        if line[:1] in "+-" and not in_tests and text.strip() and not COMMENT.match(text):
+            n += 1
+    return n
+
+
 def changed_lines(files: Sequence[FileDiff], exists: Callable[[str], bool]) -> dict[str, int]:
+    """Changed lines three ways: `raw`; `counted`, without generated files and
+    test data, for the T1 and split limits; and `code`, product source only,
+    for the small-fix limit."""
     in_diff = {p for f in files for p in f.paths}
 
     def known(p: str) -> bool:
         return p in in_diff or exists(p)
 
-    raw = counted = 0
+    raw = counted = code = 0
     for f in files:
         n = sum(1 for _ in f.changed())
         raw += n
-        if not (generated(f.path, known) or (is_test_data(f.path) and not is_build_file(f.path))):
+        if generated(f.path, known):
+            continue
+        if not (is_test_data(f.path) and not is_build_file(f.path)):
             counted += n
-    return {"raw": raw, "counted": counted}
+        excluded = is_test(f.path) or is_test_support(f.path) or is_vendored(f.path)
+        if is_source(f.path) and not excluded:
+            code += code_lines(f)
+    return {"raw": raw, "counted": counted, "code": code}
 
 
 def compute_floor(diff: str, exists: Callable[[str], bool] = lambda p: Path(p).exists()) -> dict:
@@ -515,7 +578,8 @@ def decide(
         lines.append(f"\n**Floor `{floor_tier.label}`:** no rule in the diff matched.")
     cl = floor.get("changed_lines")
     if cl:
-        lines.append(f"Changed lines: {cl['counted']} counted, {cl['raw'
```

**File**: `.github/scripts/tests/test_review_tier.py` (modified, +96/-5)
```diff
@@ -60,7 +60,7 @@ def test_docs_only_diff_is_t0(self) -> None:
         result = floor(modified("docs/guide.md", " intro", "-old", "+new"))
         self.assertEqual(result["tier"], "T0")
         self.assertEqual(result["findings"], [])
-        self.assertEqual(result["changed_lines"], {"raw": 2, "counted": 2})
+        self.assertEqual(result["changed_lines"], {"raw": 2, "counted": 2, "code": 0})
 
     def test_t3_path(self) -> None:
         result = floor(modified("src/gc/gc.c", "-int a;", "+int b;"))
@@ -199,7 +199,7 @@ def test_mode_only_change(self) -> None:
         diff = "diff --git a/src/gc/gc.c b/src/gc/gc.c\nold mode 100644\nnew mode 100755\n"
         result = floor(diff)
         self.assertEqual(rules(result), {("T3 path", "src/gc/gc.c")})
-        self.assertEqual(result["changed_lines"], {"raw": 0, "counted": 0})
+        self.assertEqual(result["changed_lines"], {"raw": 0, "counted": 0, "code": 0})
 
     def test_rename_with_an_edit(self) -> None:
         diff = (
@@ -228,14 +228,96 @@ def test_generated_files_are_not_counted(self) -> None:
             modified("src/redisearch_rs/headers/foo.h", "+x"),
             modified("tests/cpptests/vecsim/unit/data/v.bin", "+x"),
         )
-        self.assertEqual(result["changed_lines"], {"raw": 8, "counted": 2})
+        self.assertEqual(result["changed_lines"], {"raw": 8, "counted": 2, "code": 0})
 
     def test_test_cmakelists_is_counted(self) -> None:
         result = floor(
             modified("tests/cpptests/CMakeLists.txt", "-a", "+b"),
             modified("tests/pytests/data/words.txt", "+x"),
         )
-        self.assertEqual(result["changed_lines"], {"raw": 3, "counted": 2})
+        self.assertEqual(result["changed_lines"], {"raw": 3, "counted": 2, "code": 0})
+
+    def test_code_lines_skip_tests_comments_and_blank_lines(self) -> None:
+        result = floor(
+            modified(
+                "src/query.c",
+                " int a;",
+                "-int b = 1;",
+                "+int b = 2;",
+                "+",
+                "+// why",
+                "+/* start",
+                "+ * more",
+                "+ *",
+                "+ */",
+            ),
+            modified("tests/pytests/test_query.py", "+def test_fix(env):", "+    pass"),
+            modified("tests/cpptests/test_cpp_query.cpp", "+TEST_F(Q, Fix) {}"),
+            modified("src/redisearch_rs/redis_mock/src/call.rs", "+fn mocked() {}"),
+            modified(
+                "src/redisearch_rs/rqe_iterators_test_utils/src/mock_context.rs", "+fn m() {}"
+            ),
+            modified("src/redisearch_rs/geo_bencher/build.rs", "+fn main() {}"),
+            modified("deps/rmutil/util.c", "+int x;"),
+        )
+        self.assertEqual(result["changed_lines"]["code"], 2)
+        self.assertEqual(result["changed_lines"]["counted"], 15)
+
+    def test_code_lines_count_a_pointer_write(self) -> None:
+        result = floor(modified("src/query.c", "+  *err = 1;", "+  *(char**)out = s;"))
+        self.assertEqual(result["changed_lines"]["code"], 2)
+
+    def test_pointer_write_matches_a_hunk_rule(self) -> None:
+        result = floor(modified("src/query.c", "+*lock = pthread_mutex_lock(&m);"))
+        self.assertEqual(result["tier"], "T3")
+
+    def test_code_lines_skip_an_inline_rust_test_module(self) -> None:
+        result = floor(
+            modified(
+                "src/redisearch_rs/foo/src/lib.rs",
+                "-fn f() -> u8 { 1 }",
+                "+fn f() -> u8 { 2 }",
+                " ",
+                "+#[cfg(test)]",
+                "+mod tests {",
+                "+    #[test]",
+                "+    fn fixed() {",
+                "+        assert_eq!(super::f(), 2);",
+                "+    }",
+                "+}",
+                "+fn g() {}",
+            )
+        )
+        # `#[cfg(test)]` itself counts: it sits outside the module.
+        self.assertEqual(result["changed_lines"]["code"], 4)
+
+    def test_code_lines_skip_a_hunk_inside_mod_tests(self) -> None:
+        diff = (
+            "diff --git a/src/redisearch_rs/foo/src/lib.rs b/src/redisearch_rs/foo/src/lib.rs\n"
+            "--- a/src/redisearch_rs/foo/src/lib.rs\n+++ b/src/redisearch_rs/foo/src/lib.rs\n"
+            "@@ -1,1 +1,1 @@ impl Foo {\n-    let a = 1;\n+    let a = 2;\n"
+            "@@ -40,1 +40,2 @@ mod tests {\n     #[test]\n+    fn more() {}\n"
+        )
+        result = review_tier.compute_floor(diff, exists=lambda _: False)
+        self.assertEqual(result["changed_lines"]["code"], 2)
+
+    def test_code_lines_resume_in_the_hunk_after_a_test_module(self) -> None:
+        path = "src/redisearch_rs/foo/src/lib.rs"
+        diff = (
+            f"diff --git a/{path} b/{path}\n--- a/{path}\n+++ b/{path}\n"
+            "@@ -1,2 +1,3 @@\n #[cfg(test)]\n mod tests {\n+    fn helper() {}\n"
+            "@@ -90,1 +91,2 @@ fn later() {\n     let a = 1;\n+    let b = 2;\n"
+        )
+        result =
```

**File**: `.skills/review-tier/SKILL.md` (modified, +50/-10)
```diff
@@ -39,11 +39,23 @@ authoritative and may be wrong.
 
 ## Step 2: Measure the change
 
-Count changed lines (additions plus deletions) without generated files and test data, because
-the size limits exclude them. In RediSearch, generated files include
-`src/redisearch_rs/headers/*.h`, `Cargo.lock`, `src/query_parser/v2/parser.c` (from
-`parser.y`), and `src/aggregate/expr/lexer.c` and other Ragel output (from `.rl`). Report both
-numbers: the raw total and the counted total.
+The page's size limits don't all count lines the same way, so measure three numbers and report
+all three:
+- **Raw:** additions plus deletions.
+- **Counted:** raw without generated files and test data, for the T1 limit and the split
+  guideline. In RediSearch, generated files include `src/redisearch_rs/headers/*.h`,
+  `Cargo.lock`, `src/query_parser/v2/parser.c` (from `parser.y`), and
+  `src/aggregate/expr/lexer.c` and other Ragel output (from `.rl`).
+- **Code:** for the small-fix limit, only lines in product source (C, C++, Rust). Tests, test
+  mocks and support crates (`redis_mock`, `mock/`, `mock.rs`, `mock_*.rs`, `*_test_utils/`,
+  `*_bencher/`, `tracing_assert/`), inline Rust test modules (`#[cfg(test)] mod`), comments,
+  blank lines, and vendored `deps/` don't count.
+
+The small-fix limit is soft: a code owner can accept a fix above it and say why. You can't see
+that acceptance, so a fix over the limit doesn't qualify for a small-fix route in your verdict.
+Give the tier it gets without the route, and say that a code owner can still accept it.
+The page says the limit keeps features and refactors out of the route, so a change that is
+mostly a feature or a refactor doesn't belong in the route at any size.
 
 Also note which modules the PR touches. "Inside one module" is part of the T1 test.
 
@@ -75,7 +87,20 @@ limits), apply it to every file, including files on no list. Small diffs often f
 Read the PR description and commit messages for the reason behind the change, because authors
 often state the concurrency reason there and not in the code. Phrases like "without the spec
 read lock", "outlive a lock release", "dangling", "another thread", or a new `unsafe` block
-justified by lock state all mean the change is about shared state, whatever its size.
+justified by lock state send you to check the code for shared state. They don't decide the tier:
+the change is T3 when it adds or reorders a lock or changes what threads share, whatever its
+size.
+
+The general rule covers shared logic and behavior other code relies on. A fix that only makes
+one code path do what is already defined (documented behavior, an existing test, or what the
+sibling path or the original C code does) follows the normal tier rules, unless it touches a
+listed T3 path. Concurrency is on that list, so a fix that adds or reorders a lock stays T3 even
+when the sibling path already takes that lock. Name what defines the behavior when you apply
+this, because "already defined" is the claim a reviewer will check.
+
+For `INFO` and other reported metrics, apply the page's contract definition. Renaming,
+removing, or redefining a field is a contract change. Fixing a counter to match its documented
+meaning is a bug fix.
 
 ## Step 4: Check the T2 triggers
 
@@ -85,7 +110,8 @@ These raise a PR to at least T2 whatever its size:
 - It changes agent instruction files: `.skills/`, `.claude/`, `AGENTS.md`, `CLAUDE.md`,
   `.cursor/`, `.github/copilot-instructions.md`, `.amp/` policy and prompt files, and similar
   files. Markdown here is still T2.
-- It changes features or behavior in query, indexing, result-processing, or cluster code.
+- It changes features or behavior in query, indexing, result-processing, or cluster code, unless
+  it is a T1 small fix (see Step 6).
 
 ## Step 5: Check the experimental exception
 
@@ -118,9 +144,20 @@ the PR's current `risk:` label, if it has one. An author's label can be raised b
 lowered, so if the label is higher than your result, keep the label and say that the author
 chose it.
 
-When two rows of the tier table both match and the page doesn't say which wins (for example,
-a 40-line bug fix in result-processing code fits both T1's size test and T2's "behavior
-change"), pick the higher tier and name the gap in the page.
+A fix in query, indexing, result-processing, or cluster code can be a T1 small fix rather than
+a T2 behavior change. Check each condition the page sets, and say which ones the PR meets:
+- It is within the small-fix limit, in code lines.
+- It adds a regression test that fails on the base commit. Name the test. If you can't tell
+  that it fails on base, say so; don't assume it does.
+- It acts only on an error or breach path, meaning code that runs only when an operation fails
+  or hits a limit. Name the condition that guards the changed code.
+- It changes no contract. Fewer rows after a stop, under a policy that already promises a
+  partial reply, is not a contract change.
+
+If any of them 
```

---

### Incident Patch 3: `c9b6c9ea` (2026-12-09)
**Commit Message**: CI: skip builds and tests for documentation-only pull requests (#12871)

* CI: skip builds and tests for documentation-only pull requests

A pull request that changed only Markdown still built the module and
ran unit tests, coverage, sanitizer and VecSim checks, because those
jobs were gated only on the Amp-only signal.

Add ONLY_DOCS_CHANGED, true when every changed file is Markdown,
reStructuredText, AsciiDoc, docs/**, or agent instructions under
.skills/ or .claude/. It has its own allowlist instead of reusing
CODE_CHANGED, whose ignore list also drops *.txt build and test
inputs. basic-test, coverage, sanitize, vecsim, miri and rust-valgrind
skip on it, enforce:* labels still force them, and pr-validation
accepts the skipped VecSim job.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* CI: fail closed when the docs-only check sees no changed files

changed-files turns a failed initial diff into an empty file list with
only a warning, so "nothing outside the docs allowlist changed" alone
would read as docs-only and skip every build. Also require a match
inside the allowlist. Correct the workflow comment: lint and amp-tests
still run for docs under .github/workflows/, action

**File**: `.github/workflows/event-pull_request.yml` (modified, +18/-10)
```diff
@@ -6,7 +6,11 @@ name: Pull Request Flow
 # coverage, sanitize). Each pipeline runs its own build and its own test jobs
 # (unit + Rust + standalone flow + coordinator flow), so e.g. basic-test's
 # tests never wait on the sanitize build. MIRI runs as its own top-level job,
-# untethered from the build artifact since it compiles its own tests.
+# untethered from the build artifact since it compiles its own tests. A
+# documentation-only change (ONLY_DOCS_CHANGED in task-check-changes.yml) skips
+# basic-test, coverage, sanitize, vecsim, miri and rust-valgrind. Docs under
+# .github/workflows/, actions/ or scripts/ still count as a workflow change, so
+# lint and amp-tests run for them.
 
 # Floor, not a grant: every job below declares what it needs, so this only
 # stops a job added later from silently inheriting the repository default.
@@ -70,8 +74,9 @@ jobs:
 
   basic-test:
     needs: [check-what-changed, get-latest-redis-tag, spellcheck]
-    # A change confined to .amp/ runs only the Amp plugin tests, unless the label asks for more.
-    if: ${{ (needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' || contains(github.event.pull_request.labels.*.name, 'enforce:test')) && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
+    # A change confined to .amp/ runs only the Amp plugin tests, and a documentation-only change
+    # runs none, unless the label asks for more.
+    if: ${{ ((needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' && needs.check-what-changed.outputs.ONLY_DOCS_CHANGED != 'true') || contains(github.event.pull_request.labels.*.name, 'enforce:test')) && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
     permissions:
       contents: read
       packages: write
@@ -93,8 +98,9 @@ jobs:
 
   coverage:
     needs: [check-what-changed, get-latest-redis-tag, spellcheck]
-    # Skipped as a whole for a change confined to .amp/: it has no C, Rust or Python lines to cover.
-    if: ${{ vars.ENABLE_CODE_COVERAGE != 'false' && needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
+    # Skipped as a whole for a change confined to .amp/ or to documentation: it has no C, Rust or
+    # Python lines to cover.
+    if: ${{ vars.ENABLE_CODE_COVERAGE != 'false' && needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' && needs.check-what-changed.outputs.ONLY_DOCS_CHANGED != 'true' && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
     permissions:
       contents: read
       packages: write
@@ -116,8 +122,9 @@ jobs:
 
   sanitize:
     needs: [check-what-changed, get-latest-redis-tag, spellcheck]
-    # A change confined to .amp/ runs only the Amp plugin tests, unless the label asks for more.
-    if: ${{ (needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' || contains(github.event.pull_request.labels.*.name, 'enforce:sanitize')) && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
+    # A change confined to .amp/ runs only the Amp plugin tests, and a documentation-only change
+    # runs none, unless the label asks for more.
+    if: ${{ ((needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' && needs.check-what-changed.outputs.ONLY_DOCS_CHANGED != 'true') || contains(github.event.pull_request.labels.*.name, 'enforce:sanitize')) && !contains(needs.*.result, 'failure') && !contains(needs.*.result, 'cancelled') }}
     permissions:
       contents: read
       packages: write
@@ -191,7 +198,7 @@ jobs:
 
   vecsim:
     needs: check-what-changed
-    if: ${{ needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' }}
+    if: ${{ needs.check-what-changed.outputs.ONLY_AMP_CHANGED != 'true' && needs.check-what-changed.outputs.ONLY_DOCS_CHANGED != 'true' }}
     permissions:
       contents: read
       actions: read
@@ -233,6 +240,7 @@ jobs:
           profile: administrator
           profile-region: us-east-1
           async: true
-      # VecSim must have run and passed, except for a change confined to .amp/, which skips it.
-      - if: (needs.vecsim.result != 'success' && !(needs.vecsim.result == 'skipped' && needs.check-what-changed.outputs.ONLY_AMP_CHANGED == 'true')) || contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
+      # VecSim must have run and passed, except for a change confined to .amp/ or to
+      # documentation, which skips it.
+      - if: (needs.vecsim.result != 'success' && !(needs.vecsim.result == 'skipped' && (needs.check-what-changed.outputs.ONLY_AMP_CHANGED == 'true' || needs.check-what-changed.outputs.ONLY_DOCS_CHANGED == 'true'))) || contains(needs.*.result, 'failure') || contains(needs.*.result, 'cancelled')
         run: exit 1
```

**File**: `.github/workflows/task-check-changes.yml` (modified, +41/-2)
```diff
@@ -37,12 +37,18 @@ on:
           Safe signal to run only the Amp plugin tests and skip the C/C++, Rust and
           Python suites.
         value: ${{ jobs.change-checks.outputs.ONLY_AMP_CHANGED }}
+      ONLY_DOCS_CHANGED:
+        description: >-
+          Indicates every changed file is documentation (Markdown, reStructuredText,
+          AsciiDoc, docs/**, or agent instructions under .skills/ and .claude/). Safe
+          signal to skip every build and test suite.
+        value: ${{ jobs.change-checks.outputs.ONLY_DOCS_CHANGED }}
       MIRI_RELEVANT:
         description: >-
           False only when the change is confined to a category MIRI can't be affected
           by (it only interprets the Rust workspace, src/redisearch_rs): pure C/C++ unit
-          test edits, or pure Python flow test edits.
-        value: ${{ jobs.change-checks.outputs.ONLY_CPP_TESTS_CHANGED != 'true' && jobs.change-checks.outputs.ONLY_PY_TESTS_CHANGED != 'true' }}
+          test edits, pure Python flow test edits, or documentation.
+        value: ${{ jobs.change-checks.outputs.ONLY_CPP_TESTS_CHANGED != 'true' && jobs.change-checks.outputs.ONLY_PY_TESTS_CHANGED != 'true' && jobs.change-checks.outputs.ONLY_DOCS_CHANGED != 'true' }}
 
 jobs:
   change-checks:
@@ -87,6 +93,11 @@ jobs:
           steps.check-cmake.outputs.changed != 'true' &&
           steps.check-workflows.outputs.changed != 'true'
         }}
+      # Its own allowlist rather than "not CODE_CHANGED": check-code also ignores *.txt,
+      # which covers build and test inputs (deps/stemmers/modules.txt, include_bytes! data).
+      # Requires a docs match as well as no other match: changed-files turns a failed diff
+      # into an empty file list with only a warning, which would otherwise read as docs-only.
+      ONLY_DOCS_CHANGED: ${{ steps.check-docs.outputs.changed == 'true' && steps.check-non-docs.outputs.changed != 'true' }}
     steps:
       - name: Checkout
         uses: actions/checkout@d23441a48e516b6c34aea4fa41551a30e30af803 # v6.1.0
@@ -205,6 +216,34 @@ jobs:
         with:
           files: |
                 .amp/**
+      - name: Check if documentation was changed
+        id: check-docs
+        uses: redislabsdev/redisearch-ci-common/.github/actions/changed-paths@v1
+        with: # Keep in sync with check-non-docs' files_ignore.
+          files: |
+                docs/**
+                .skills/**
+                **/.skills/**
+                **/.claude/**
+                **/*.md
+                **/*.markdown
+                **/*.rst
+                **/*.adoc
+      - name: Check if anything other than documentation was changed
+        id: check-non-docs
+        uses: redislabsdev/redisearch-ci-common/.github/actions/changed-paths@v1
+        with: # No Markdown here is compiled (no include_str! of a .md) or read by the PR pipeline.
+          files: |
+                **
+          files_ignore: |
+                docs/**
+                .skills/**
+                **/.skills/**
+                **/.claude/**
+                **/*.md
+                **/*.markdown
+                **/*.rst
+                **/*.adoc
       - name: Check if rust micro-benchmarks were changed
         id: check-micro-benchmarks
         uses: redislabsdev/redisearch-ci-common/.github/actions/changed-paths@v1
```

#### Recent Merged Pull Requests:
- **PR #12871** (2026-12-09): CI: skip builds and tests for documentation-only pull requests (@eyalrund)
- **PR #12870** (2026-12-09): rust-port: keep the pure crate out of the swap and follow the base past skipped stages (@gdesmott)
- **PR #12869** (closed): ci: shard the coverage standalone flow tests and MIRI further (@gdesmott)
- **PR #12867** (2026-12-09): rust-port: let operators waive a benchmark regression (@gdesmott)
- **PR #12866** (2026-12-09): Require docs on every Rust struct field and enum variant (@gdesmott)
- **PR #12861** (2026-12-09): [MOD-17755] Bind vector yield keys through typed iterator APIs (@gdesmott)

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

## X. rust-port: let operators waive a benchmark regression

**RULE**:
When implementing operations in `.amp/plugins/rust-port/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RediSearch/RediSearch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b35a6dc4`: rust-port: let operators waive a benchmark regression. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.amp/plugins/rust-port/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
   then every fixed finding's reproduction. A maintainer who accepts a benchmark slowdown, say to
   judge it with macro benchmarks instead, has an operator run **rust-port: Waive a benchmark
   regression** in the worker's thread. It offers the latest claim of a stage that failed only
   because a bench check measured Rust too slow, never a bench that crashed or measured
   incompletely, and records the reason given. Claiming that exact revision again runs every
   check; that bench command's slowdown stays a failure in the evidence, its finding closes as
   `waived`, not `passed`, and the cited tests, reproductions, reviewers and admission go on as
   usual. Reviewers and the PR are told it failed and why it was waived. A waiver covers one
   revision and one bench command: any other failure still holds the claim back, and a fix in
   a new revision, even a rebase, needs another.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
   then every fixed finding's reproduction.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b35a6dc4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

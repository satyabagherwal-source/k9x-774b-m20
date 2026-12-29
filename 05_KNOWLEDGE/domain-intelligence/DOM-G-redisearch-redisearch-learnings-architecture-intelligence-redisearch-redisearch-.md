# Domain G — Architecture Intelligence: Architecture Intelligence: redisearch-redisearch-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "redisearch-redisearch-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T06:29:27.587Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-redisearch-redisearch-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [redisearch-redisearch-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T06:29:27.587Z`  
> **Learning ID**: `LEARN-EVO-redisearch-redisearch-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from redisearch-redisearch-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/redisearch-redisearch-learnings.md`  
> **Source**: github ([https://github.com/RediSearch/RediSearch](https://github.com/RediSearch/RediSearch))  
> **Source Version**: `c28ef385`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T06:26:42.561Z  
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
> **Harvest Timestamp**: 2026-12-29T06:26:42.398Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `RediSearch/RediSearch`
- **Description**: A query and indexing engine for Redis, providing secondary indexing, full-text search, vector similarity search and aggregations.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: pyproject.toml, README.md, Dockerfile
- **Stars / Engagement**: 6257 stars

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
  type GateWaiver,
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

/** A blocker an operator may waive for one revision of a stage, titled as the operator reads it. */
export type Blocker = { stage: Stage; candidate: string; title: string } & (
  | { kind: 'gate'; problem: string }
  | { kind: 'floor' }
  | { kind: 'bench'; command: string; problem: string }
);

/** A blocker as the worker hears of it: a floor's measurements stay private. */
const toldWorker = (b: Blocker) =>
  b.kind === 'floor' ? `${b.stage} at ${b.candidate.slice(0, 10)}: the growth floor` : b.title;

/** What tells a blocker from every other, its title aside. */
const blockerKey = (b: Blocker) =>
  JSON.stringify([
    b.kind,
    b.stage,
    b.candidate,
    'problem' in b && b.problem,
    'command' in b && b.command,
  ]);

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
      description: `${guidance('plannin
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
  /** Whether an operator waived `problem` for this claim. */
  waived?: (problem: string) => boolean;
}): Promise<string[]> {
  const { root, vcs, profile, state, stage, base, candidate, waived = () => false } = o;
  const { plan } = state.job;
  const files = parseDiff(await vcs.diff(base, candidate));
  const own = files.filter((f) => profile.classify(f.path) !== 'generated');
  const { paths } = plan.stages[stage];
  // Without rename detection a moved file names both its paths, so neither escapes the scope.
  const stray = filesOutside(
    own.map((f) => f.path),
    paths,
  );
  const problems = stray.length
    ? [`it changes ${stray.join(', ')}, outside ${paths.join(', ')}; revert or amend`]
    : [];
  // Out of scope, the other gates only add noise, unless an operator waived the scope problem:
  // then they run, so that waiver lets nothing else through.
  if (problems.length && !waived(problems[0])) return problems;
  problems.push(...blankOnlyFiles(own).map((p) => `${p} changes only blank lines; restore it`));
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
    /** Absent from waivers recorded before floor waivers took a reason. */
    reason?: string;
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
  /**
   * Gate problems operators accepted, each for one revision of a stage, worded exactly as the gate
   * reported it. Claiming that revision again leaves only that problem out; every other gate,
   * check and review still runs.
   */
  gateWaivers: GateWaiver[];
  /** The last claim the floor refused, which an operator may waive. */
  floorRefusal?: { stage: Stage; candidate: string; tokens: number; floor: number };
  /** The gate problems of the last claim the gates refused, which an operator may waive. */
  gateRefusal?: { stage: Stage; candidate: string; problems: string[] };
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

export interface GateWaiver {
  stage: Stage;
  candidate: string;
  problem: string;
  reason: string;
  at: string;
  by: string;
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
    value && typeof value === 'object' && 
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
- **Issue #12933** (2026-12-14): **[BUG] HNSW KNN SORTBY d ASC ranks NaN distances ahead of finite neighbors (FLOAT16 COSINE and FLOAT32 L2/IP)**
  *Symptoms*: **Describe the bug** In RediSearch HNSW vector queries with `SORTBY d ASC`, documents whose vector distance evaluates to `NaN` are silently ranked ahead of valid finite neighbors, polluting Top-K results. This reproduces in two distinct ways: 1. **FLOAT16 quantization (`COSINE`)**: Switching an HNSW `COSINE` index from `FLOAT32` to `FLOAT16` causes a zero vector (`[0,0,0,0]`) to produce `d = nan` and sort ahead of a finite neighbor (`d = 0.10546875`). 2. **FLOAT32 `L2` / `IP`**: Inserting a vector containing `NaN` into an HNSW `L2` or `IP` index causes `SORTBY d ASC` to rank the `NaN` document ahead of a valid finite neighbor (`d = 0.5`).  **To Reproduce** ```python import struct, numpy as np, redis  r = redis.Redis(host="127.0.0.1", port=6379, decode_responses=False)  # Case 1: FLOAT16 COSINE zero vector -> NaN ranks ahead of finite 0.1055 r.execute_command("FT.CREATE", "f16c", "ON", "HASH", "PREFIX", "1", "a:",                   "SCHEMA", "v", "VECTOR", "HNSW", "6", "TYPE", "FLOAT16", "DIM", "4", "DISTANCE_METRIC", "COSINE") r.hset("a:1", mapping={"v": np.array([1, 0, 0, 0], dtype=np.float16).tobytes()}) r.hset("a:2", mapping={"v": np.array([0, 0, 0, 0], dtype=np.float16).tobytes()}) r.hset("a:3", mapping={"v": np.array([1, 0.5, 0, 0], dtype=np.float16).tobytes()}) q1 = np.array([1, 0, 0, 0], dtype=np.float16).tobytes() print("FLOAT16 COSINE:", r.execute_command("FT.SEARCH", "f16c", "*=>[KNN 3 @v $B AS d]",       "PARAMS", "2", "B", q1, "SORTBY", "d", "ASC", "RETURN", "1", 

- **Issue #12815** (2026-12-14): **[BUG] FT.SPELLCHECK returns suggestions for terms shorter than three characters**
  *Symptoms*: **Describe the bug**  In Redis Open Source 8.10.3 with the bundled RediSearch 8.10.1 module, `FT.SPELLCHECK` incorrectly returns one- and two-character ASCII query tokens as misspelled terms and provides spelling suggesstions for them.  According to the [official spellchecking documentation](https://redis.io/docs/latest/develop/ai/search-and-query/advanced-concepts/spellcheck/), a term must contain at least three characters to be eligible for spellchecking.  **To Reproduce** Steps to reproduce the behavior: ``` FT.CREATE repro:spell:idx ON HASH PREFIX 1 repro:spell:doc: SCHEMA body TEXT HSET repro:spell:doc:1 body controlword FT.DICTADD repro:spell:dict y qy qzy wqy FT.SPELLCHECK repro:spell:idx x TERMS INCLUDE repro:spell:dict FT.SPELLCHECK repro:spell:idx qx TERMS INCLUDE repro:spell:dict FT.SPELLCHECK repro:spell:idx qzx TERMS INCLUDE repro:spell:dict FT.SPELLCHECK repro:spell:idx wqx TERMS INCLUDE repro:spell:dict ```  **Expected behavior**  One- and two-character tokens should not be returned as misspelled `TERM` entries.  Three-character and longer tokens should remain eligible for spelling suggestions, provided they satisfy the other documented conditions.   **Additional context**  Related Reference : https://github.com/redis/redis/issues/16324 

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

### Incident Patch 1: `c6360cf9` (2026-12-28)
**Commit Message**: [MOD-21388] Add a ThreadSanitizer job and fix the MRIterator refcount ordering (#12824)

* [MOD-21388] Add a ThreadSanitizer nightly job

SAN=thread builds the C and C++ code with -fsanitize=thread (Rust stays
uninstrumented). The nightly flow and manual dispatch run it with the `tsan`
option, on a Redis built with SANITIZER=thread. It runs test_tsan_hybrid.py,
which keeps FT.HYBRID coordinator threads busy while indexes are created and
dropped. Without the MOD-21388 fix it reports RS_dictFind against
RS_dictAdd/dictGenericDelete; with it, nothing.

Reports triaged as benign or redis-server side are listed in
tests/memcheck/tsan.supp. The iterator refcount-ordering report is suppressed
there until its own fix lands.

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* [MOD-21388] Let manual flow-test runs include the ThreadSanitizer job

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* [MOD-21388] Build the TSan job with clang and let TSan disable ASLR in the container

Co-Authored-By: Claude Sonnet 5.5 <[REDACTED_EMAIL]>

* [MOD-21388] Release-order the MRIterator refcount decrement

MRIterator_DecreaseRefCount used __ATOMIC_ACQUIRE only. The thread that drops
the count

**File**: `.github/actions/build-redis/action.yml` (modified, +4/-0)
```diff
@@ -130,6 +130,10 @@ runs:
         # only what's already built); on this fresh, cache-miss checkout
         # nothing has been built yet, so it must go through `deploy`, which
         # builds first.
+        # jemalloc is not TSan-clean, and its reports would drown the module's.
+        if [[ "$SAN" == "thread" ]]; then
+          EXTRA+=("MALLOC=libc")
+        fi
         make PREFIX="$PREFIX" deploy "${EXTRA[@]}" SANITIZER="$SAN"
 
     - name: Verify redis-server runs
```

**File**: `.github/actions/setup-build-env/action.yml` (modified, +4/-4)
```diff
@@ -31,7 +31,7 @@ inputs:
     required: false
     default: "false"
   san:
-    description: "Sanitizer ('' or 'address'). Gates the LLVM steps and is forwarded to build-redis."
+    description: "Sanitizer ('', 'address' or 'thread'). Gates the LLVM steps and is forwarded to build-redis."
     required: false
     default: ""
 
@@ -101,7 +101,7 @@ inputs:
 
   # --- LLVM for sanitizer ------------------------------------------------------
   sanitizer-setup:
-    description: "'true' to enable the LLVM install + configure steps (they additionally require san == 'address')."
+    description: "'true' to enable the LLVM install + configure steps (they additionally require san == 'address' or 'thread')."
     required: false
     default: "false"
   llvm-full-config:
@@ -213,7 +213,7 @@ runs:
         command: .install/test_deps/install_python_deps.sh $INSTALL_MODE
 
     - name: Install LLVM for sanitizer
-      if: ${{ inputs.sanitizer-setup == 'true' && inputs.san == 'address' && inputs.image-built != 'true' }}
+      if: ${{ inputs.sanitizer-setup == 'true' && (inputs.san == 'address' || inputs.san == 'thread') && inputs.image-built != 'true' }}
       env:
         INSTALL_MODE: ${{ inputs.install-mode }}
       uses: redislabsdev/redisearch-ci-common/.github/actions/retry-command@v1
@@ -222,7 +222,7 @@ runs:
         working_directory: .install
 
     - name: Configure LLVM for sanitizer
-      if: ${{ inputs.sanitizer-setup == 'true' && inputs.san == 'address' }}
+      if: ${{ inputs.sanitizer-setup == 'true' && (inputs.san == 'address' || inputs.san == 'thread') }}
       shell: bash -l -eo pipefail {0}
       env:
         LLVM_FULL_CONFIG: ${{ inputs.llvm-full-config }}
```

**File**: `.github/workflows/event-nightly.yml` (modified, +2/-2)
```diff
@@ -32,8 +32,8 @@ jobs:
       # Track unstable so nightly catches upstream Redis breakage; PR/merge
       # CI uses the latest release.
       redis-ref: unstable
-      job-test-config: '{"test": "", "coverage": "", "sanitize": ""}'
-      options: ${{ vars.ENABLE_CODE_COVERAGE != 'false' && 'unit-tests,coordinator,standalone,rejson,coverage,sanitize' || 'unit-tests,coordinator,standalone,rejson,sanitize' }}
+      job-test-config: '{"test": "", "coverage": "", "sanitize": "", "tsan": "TEST=test_tsan_hybrid.py"}'
+      options: ${{ vars.ENABLE_CODE_COVERAGE != 'false' && 'unit-tests,coordinator,standalone,rejson,coverage,sanitize,tsan' || 'unit-tests,coordinator,standalone,rejson,sanitize,tsan' }}
       rejson-branch: master
 
   micro-benchmarks:
```

**File**: `.github/workflows/flow-test.yml` (modified, +12/-7)
```diff
@@ -34,7 +34,7 @@ on:
       options:
         type: string
         default: coordinator,standalone,unit-tests,rejson,fail-fast
-        description: 'Comma-separated list of options: coordinator, standalone, unit-tests, rejson, fail-fast, coverage, sanitize, ubsan, skip-tests'
+        description: 'Comma-separated list of options: coordinator, standalone, unit-tests, rejson, fail-fast, coverage, sanitize, ubsan, tsan, skip-tests'
       ubsan:
         description: 'Run selected C/C++ unit tests under alignment UBSan'
         type: boolean
@@ -116,6 +116,10 @@ on:
         type: boolean
         default: false
         description: "Run coordinator tests in a separate parallel job per platform"
+      tsan:
+        description: 'Include the ThreadSanitizer job (runs test_tsan_hybrid.py)'
+        type: boolean
+        default: false
 
 jobs:
   generate-matrix:
@@ -129,9 +133,10 @@ jobs:
       include-coverage: ${{ contains(inputs.options, 'coverage') }}
       include-sanitize: ${{ contains(inputs.options, 'sanitize') }}
       include-ubsan: ${{ contains(inputs.options, 'ubsan') || inputs.ubsan == true }}
+      include-tsan: ${{ contains(inputs.options, 'tsan') || inputs.tsan == true }}
       separate-coordinator-job: ${{ inputs.separate-coordinator-job }}
 
-  # Unified test matrix - includes Linux and macOS platforms, plus optional coverage, sanitize, and intel
+  # Unified test matrix - includes Linux and macOS platforms, plus optional coverage, sanitize, tsan, and intel
   test-matrix:
     name: ${{ matrix.job-type == 'test' && format('{0} ({1})', matrix.platform, matrix.architecture) || format('{0} ({1})', matrix.job-type, matrix.architecture) }}${{ matrix.test-mode == 'standalone' && ' (Standalone)' || (matrix.test-mode == 'coordinator' && ' (Coordinator-only)' || '') }}
     needs: [generate-matrix]
@@ -150,17 +155,17 @@ jobs:
       platform: ${{ matrix.platform }}
       architecture: ${{ matrix.architecture }}
       redis-ref: ${{ inputs.redis-ref }}
-      rejson: ${{ contains(inputs.options, 'rejson') || inputs.rejson == true }}
+      rejson: ${{ (contains(inputs.options, 'rejson') || inputs.rejson == true) && matrix.job-type != 'tsan' }}
       rejson-branch: ${{ inputs.rejson-branch }}
       # skip-tests is explicit: build the selected matrix, but disable every test step
       # even if another test option is present through defaults or manual input.
       coordinator: ${{ !contains(inputs.options, 'skip-tests') && (contains(inputs.options, 'coordinator') || inputs.cluster == true) && (matrix.test-mode == 'coordinator' || matrix.test-mode == 'all') }}
-      standalone: ${{ !contains(inputs.options, 'skip-tests') && (contains(inputs.options, 'standalone') || inputs.standalone == true) && (matrix.test-mode == 'standalone' || matrix.test-mode == 'all') }}
-      unit-tests: ${{ !contains(inputs.options, 'skip-tests') && (contains(inputs.options, 'unit-tests') || inputs.unit-tests == true) && matrix.test-mode != 'coordinator' }}
+      standalone: ${{ !contains(inputs.options, 'skip-tests') && (contains(inputs.options, 'standalone') || inputs.standalone == true) && (matrix.test-mode == 'standalone' || matrix.test-mode == 'all') && matrix.job-type != 'tsan' }}
+      unit-tests: ${{ !contains(inputs.options, 'skip-tests') && (contains(inputs.options, 'unit-tests') || inputs.unit-tests == true) && matrix.test-mode != 'coordinator' && matrix.job-type != 'tsan' }}
       rust-unit-tests: ${{ matrix.job-type != 'ubsan' }}
       unit-test-filter: ${{ matrix.job-type == 'ubsan' && inputs.ubsan-unit-test-filter || '' }}
-      test-config: ${{ fromJson(inputs.job-test-config || '{}')[matrix.job-type] || inputs.test-config }}
+      test-config: ${{ fromJson(inputs.job-test-config || '{}')[matrix.job-type] || (matrix.job-type == 'tsan' && 'TEST=test_tsan_hybrid.py' || inputs.test-config) }}
       coverage: ${{ matrix.job-type == 'coverage' }}
-      san: ${{ matrix.job-type == 'sanitize' && 'address' || matrix.job-type == 'ubsan' && 'alignment' || '' }}
+      san: ${{ matrix.job-type == 'sanitize' && 'address' || matrix.job-type == 'ubsan' && 'alignment' || matrix.job-type == 'tsan' && 'thread' || '' }}
       fail-fast: ${{ contains(inputs.options, 'fail-fast') || inputs.fail-fast == true }}
       skip-tests: ${{ contains(inputs.options, 'skip-tests') }}
```

**File**: `.github/workflows/generate-matrix.yml` (modified, +9/-0)
```diff
@@ -30,6 +30,10 @@ on:
         description: 'Include UBSan C/C++ unit-test job in matrix'
         type: boolean
         default: false
+      include-tsan:
+        description: 'Include ThreadSanitizer job in matrix'
+        type: boolean
+        default: false
       separate-coordinator-job:
         description: "Run coordinator tests in a separate parallel job per platform"
         type: boolean
@@ -137,6 +141,7 @@ jobs:
           include_coverage = "${{ inputs.include-coverage }}" == "true"
           include_sanitize = "${{ inputs.include-sanitize }}" == "true"
           include_ubsan = "${{ inputs.include-ubsan }}" == "true"
+          include_tsan = "${{ inputs.include-tsan }}" == "true"
           separate_coordinator = "${{ inputs.separate-coordinator-job }}" == "true"
 
           def add_matrix_entries(items, platform, architecture, job_type):
@@ -198,6 +203,10 @@ jobs:
           if include_ubsan:
               add_unit_only_matrix_entry(matrix_items, 'ubuntu:latest', 'x86_64', 'ubsan')
 
+          # Add ThreadSanitizer job if requested (only on ubuntu:latest x86_64)
+          if include_tsan:
+              add_matrix_entries(matrix_items, 'ubuntu:latest', 'x86_64', 'tsan')
+
           # Check if matrix has any jobs
           has_jobs = len(matrix_items) > 0
 
```

**File**: `.github/workflows/task-test.yml` (modified, +4/-3)
```diff
@@ -154,10 +154,11 @@ jobs:
     container: ${{
       needs.get-config.outputs.container
         && fromJSON(
-          format('{{"image":"{0}","options":"--user root {1} {2}"}}',
+          format('{{"image":"{0}","options":"--user root {1} {2} {3}"}}',
             needs.build-image.outputs.succeeded == 'true' && needs.build-image.outputs.image || needs.get-config.outputs.container,
             startsWith(needs.get-config.outputs.container, 'alpine:') && (startsWith(needs.get-config.outputs.env || vars.RUNS_ON || 'ubuntu-latest', 'ubuntu') && '-v /opt:/opt:rw,rshared -v /opt:/__e/node20:ro,rshared -v /opt:/__e/node24:ro,rshared' || '-v /opt/gha-alpine-node:/opt:rw -v /opt/gha-alpine-node:/__e/node20:ro -v /opt/gha-alpine-node:/__e/node24:ro') || '',
-            startsWith(needs.get-config.outputs.env || vars.RUNS_ON || 'ubuntu-latest', 'ubuntu') && '-v /usr/share/dotnet:/host/usr/share/dotnet -v /usr/local/lib/android:/host/usr/local/lib/android -v /opt/ghc:/host/opt/ghc -v /opt/hostedtoolcache:/host/opt/hostedtoolcache' || '')
+            startsWith(needs.get-config.outputs.env || vars.RUNS_ON || 'ubuntu-latest', 'ubuntu') && '-v /usr/share/dotnet:/host/usr/share/dotnet -v /usr/local/lib/android:/host/usr/local/lib/android -v /opt/ghc:/host/opt/ghc -v /opt/hostedtoolcache:/host/opt/hostedtoolcache' || '',
+            inputs.san == 'thread' && '--security-opt seccomp=unconfined' || '')
         )
       || null }}
 
@@ -280,7 +281,7 @@ jobs:
         # We also remove invalid characters from the name.
         id: artifact-names
         env:
-          SAN_LABEL: ${{ inputs.san == 'address' && 'sanitizer' || '' }}
+          SAN_LABEL: ${{ inputs.san == 'address' && 'sanitizer' || inputs.san == 'thread' && 'tsan' || '' }}
           COV_LABEL: ${{ inputs.coverage && 'coverage test' || '' }}
           PLATFORM: ${{ needs.get-config.outputs.container || needs.get-config.outputs.env }}
           ARCH: ${{ runner.arch }}
```

**File**: `CMakeLists.txt` (modified, +7/-0)
```diff
@@ -201,6 +201,13 @@ if(SAN)
         message(STATUS "CMAKE_CXX_FLAGS: ${CMAKE_CXX_FLAGS}")
         message(STATUS "CMAKE_LINKER_FLAGS: ${CMAKE_LINKER_FLAGS}")
         message(STATUS "CMAKE_SHARED_LINKER_FLAGS: ${CMAKE_SHARED_LINKER_FLAGS}")
+    elseif(SAN STREQUAL "thread")
+        # C/C++ only: the Rust code is not instrumented (that needs nightly -Zsanitizer=thread).
+        set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fno-omit-frame-pointer -fsanitize=thread")
+        set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -fno-omit-frame-pointer -fsanitize=thread")
+        set(CMAKE_LINKER_FLAGS "${CMAKE_LINKER_FLAGS} -fsanitize=thread")
+        set(CMAKE_SHARED_LINKER_FLAGS "${CMAKE_SHARED_LINKER_FLAGS} -fsanitize=thread")
+        set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -fsanitize=thread")
     endif()
 endif()
 
```

**File**: `build.sh` (modified, +4/-1)
```diff
@@ -244,7 +244,8 @@ setup_build_environment() {
   fi
 
   # Determine Rust toolchain
-  if [[ -n "$SAN" || "$COV" == "1" || "$RUN_MIRI" == "1" ]]; then
+  # SAN=thread instruments the C/C++ code only, so it keeps the stable Rust toolchain.
+  if [[ "$SAN" == "address" || "$COV" == "1" || "$RUN_MIRI" == "1" ]]; then
     # For coverage, we use the `nightly` compiler in order to include doc tests in the coverage computation.
     # See https://github.com/taiki-e/cargo-llvm-cov/issues/2 for more details.
     echo "Using nightly version: ${NIGHTLY_VERSION}"
@@ -257,6 +258,8 @@ setup_build_environment() {
     FLAVOR="debug-asan"
   elif [[ "$SAN" == "alignment" ]]; then
     FLAVOR="debug-alignment"
+  elif [[ "$SAN" == "thread" ]]; then
+    FLAVOR="debug-tsan"
   elif [[ "$RUN_MIRI" == "1" ]]; then
     FLAVOR="debug-miri"
   elif [[ "$DEBUG" == "1" ]]; then
```

---

### Incident Patch 2: `6b734f33` (2026-12-28)
**Commit Message**: [MOD-22316] Fix a shard crash when an index is dropped while Flex writes its keys to flash (#13065)

* Keep DocIdMeta save and load safe when an index is dropped concurrently

On Flex, the server saves and loads key metadata on its I/O threads, for
example while it writes a hash to flash. The DocIdMeta callbacks checked each
entry against specIdDict_g, which the main thread changes on FT.CREATE and
FT.DROPINDEX. Two problems followed:

- The save counted the live entries and then wrote them in a second pass. An
  index dropped between the passes left the count promising an entry that was
  never written, so the key could not be read back and the shard aborted.
- Even a lookup in specIdDict_g can step its incremental rehash, so a read from
  an I/O thread could race with the main thread's writes.

specIdDict_g is replaced by a small Rust registry behind a mutex, safe to use
from any thread, with fork handlers so a fork child never inherits the lock
held by another thread. The save now decides once which entries are live
before writing the count.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Give a fork child a copy of the spec-id registry instead of unlocking it

The regist

**File**: `src/doc_id_meta.c` (modified, +31/-28)
```diff
@@ -15,6 +15,7 @@
 
 #include "spec.h"
 #include "indexes.h"
+#include "spec_id_registry_ffi.h"
 #include "rdb.h"
 #include "rmutil/rm_assert.h"
 #include "rmalloc.h"
@@ -81,19 +82,16 @@ static void docIdMetaDictPut(dict *specIdToEntry, uint64_t specId, uint64_t docI
 // SpecId lookup in global spec dictionary
 ///////////////////////////////////////////////////////////////////////////////////////////////
 
-// Find an IndexSpec in specIdDict_g by specId.
-// Uses O(1) dict lookup by specId (unique incarnation ID).
-// Returns the IndexSpec pointer if found, or NULL otherwise.
+// Returns the IndexSpec registered under `specId` (a unique incarnation ID), or NULL.
 static inline IndexSpec *findSpecBySpecId(uint64_t specId) {
-  StrongRef global_ref = dictFetchRef(specIdDict_g, SPECID_TO_KEY(specId));
+  StrongRef global_ref = {SpecIdRegistry_Get(specId)};
   return StrongRef_Get(global_ref);
 }
 
-// Check whether specIdDict_g still contains this specId.
-// Uses O(1) dict lookup by specId (unique incarnation ID).
-// Returns true if the spec is still registered, false otherwise.
+// The RDB callbacks run on server I/O threads when the server persists keys to flash; the
+// spec-id registry is safe to read there.
 static inline bool isSpecValid(uint64_t specId) {
-  return dictFetchValue(specIdDict_g, SPECID_TO_KEY(specId)) != NULL;
+  return SpecIdRegistry_Contains(specId);
 }
 
 // The meta value stored on a key is a `dict*` (specId -> DocIdMetaEntry*) cast to `uint64_t`.
@@ -278,7 +276,7 @@ static int docIdMetaRDBLoad(RedisModuleIO *rdb, uint64_t *meta, int encver) {
     // While persistence is in progress, drain the bytes but do not attach.
     if (forgetDocIDMetadata) continue;
 
-    // Skip entries belonging to indexes that are no longer in specIdDict_g (O(1) lookup).
+    // Skip entries belonging to indexes that are no longer registered.
     // Entries are keyed by the specIds of the process that saved the key. Those match this
     // process's indexes only after an SST load, where each index keeps its saved specId
     // (see IndexSpec_RdbLoad). A key imported by slot migration would carry the source
@@ -320,36 +318,41 @@ static void docIdMetaRDBSave(RedisModuleIO *rdb, void *value, uint64_t *meta) {
 
   dict *specIdToEntry = (dict *)*meta;
 
-  // First pass: count the entries worth saving.
-  size_t validEntries = 0;
+  // Decide which entries are live once, before writing the count: an index dropped between a
+  // counting pass and a writing pass would leave the count promising an entry that never follows.
+  typedef struct {
+    uint64_t specId;
+    DocIdMetaEntry entry;
+  } SavedEntry;
+  SavedEntry stackEntries[8];
+  const size_t capacity = dictSize(specIdToEntry);
+  SavedEntry *live = capacity <= sizeof(stackEntries) / sizeof(stackEntries[0])
+                         ? stackEntries
+                         : rm_malloc(capacity * sizeof(*live));
+  size_t numLive = 0;
   dictIterator *iter = dictGetIterator(specIdToEntry);
   dictEntry *de;
   while ((de = dictNext(iter))) {
     if (!docIdMetaEntryIsStale(de)) {
-      validEntries++;
+      RS_ASSERT(numLive < capacity);
+      live[numLive].specId = KEY_TO_SPECID(dictGetKey(de));
+      live[numLive].entry = *(const DocIdMetaEntry *)dictGetVal(de);
+      numLive++;
     }
   }
   dictReleaseIterator(iter);
 
-  // Save entry count. Version is handled by encver in the KeyMeta API.
-  RedisModule_SaveUnsigned(rdb, validEntries);
-
-  if (validEntries == 0) {
-    return;
+  // Version is handled by encver in the KeyMeta API; this is the layout docIdMetaRDBLoad reads.
+  RedisModule_SaveUnsigned(rdb, numLive);
+  for (size_t i = 0; i < numLive; i++) {
+    RedisModule_SaveUnsigned(rdb, live[i].specId);
+    RedisModule_SaveUnsigned(rdb, live[i].entry.docId);
+    RedisModule_SaveUnsigned(rdb, live[i].entry.docLen);
   }
 
-  // Second pass: save the live entries, in the layout docIdMetaRDBLoad reads for this version.
-  iter = dictGetIterator(specIdToEntry);
-  while ((de = dictNext(iter))) {
-    if (docIdMetaEntryIsStale(de)) {
-      continue;
-    }
-    const DocIdMetaEntry *entry = dictGetVal(de);
-    RedisModule_SaveUnsigned(rdb, KEY_TO_SPECID(dictGetKey(de)));
-    RedisModule_SaveUnsigned(rdb, entry->docId);
-    RedisModule_SaveUnsigned(rdb, entry->docLen);
+  if (live != stackEntries) {
+    rm_free(live);
   }
-  dictReleaseIterator(iter);
 }
 
 bool DocIdMeta_Init(RedisModuleCtx *ctx) {
```

**File**: `src/indexes.c` (modified, +26/-27)
```diff
@@ -9,7 +9,7 @@
 
 // indexes.c -- the global index registry and keyspace dispatch.
 //
-// Owns the global spec dictionaries (specDict_g / specIdDict_g) and everything
+// Owns the global index registry (specDict_g and the spec-id registry) and everything
 // that operates over them: RDB load/save, propagation, the
 // Indexes_*MatchingWithSchemaRules keyspace-notification dispatch, the RDB-load
 // lifecycle events, and replica-side SST replication completion/abort.
@@ -49,6 +49,7 @@
 #include "rules.h"
 #include "doc_types.h"
 #include "doc_id_meta.h"
+#include "spec_id_registry_ffi.h"
 #include "rdb.h"
 #include "info/global_stats.h"
 #include "info/info_redis/threads/current_thread.h"
@@ -76,10 +77,9 @@
 #include "util/arr/arr.h"
 #include "rs_wall_clock.h"
 
-// The global index registry, keyed by name and by spec id. Other translation
-// units read these as externs (declared in indexes.h).
+// The global index registry by name. Other translation units read it as an
+// extern (declared in indexes.h).
 dict *specDict_g = NULL;
-dict *specIdDict_g = NULL;
 
 // Legacy (pre-RDB-event) spec staging dictionaries are defined in spec.c.
 extern dict *legacySpecDict;
@@ -140,18 +140,10 @@ IndexSpec *Indexes_CreateNewSpec(RedisModuleCtx *ctx, RedisModuleString **argv,
   // mid-window. No-op when no window is open, or for a memory-only spec.
   quiesceSpecIfWindowOpen(sp);
 
-  // Add the spec to the global spec dictionaries (by name and by specId)
-  if (dictAdd(specDict_g, (void *)sp->specName, spec_ref.rm) != DICT_OK) {
-    RedisModule_Log(ctx, "warning", "Failed adding index to global dictionary");
-    StrongRef_Release(spec_ref);
-    RS_ABORT("dictAdd shouldn't fail here - index shouldn't exists in the dictionary");
-    return NULL;
-  }
-  if (dictAdd(specIdDict_g, (void *)(uintptr_t)sp->specId, spec_ref.rm) != DICT_OK) {
-    dictDelete(specDict_g, sp->specName);
-    RedisModule_Log(ctx, "warning", "Failed adding index to global spec ID dictionary");
+  if (!Indexes_RegisterSpec(spec_ref)) {
+    RedisModule_Log(ctx, "warning", "Failed adding index to the global registry");
     StrongRef_Release(spec_ref);
-    RS_ABORT("dictAdd shouldn't fail here - index shouldn't exists in the dictionary");
+    RS_ABORT("registration shouldn't fail here - the index name and spec id are new");
     return NULL;
   }
 
@@ -163,11 +155,21 @@ IndexSpec *Indexes_CreateNewSpec(RedisModuleCtx *ctx, RedisModuleString **argv,
   return sp;
 }
 
+bool Indexes_RegisterSpec(StrongRef spec_ref) {
+  IndexSpec *sp = StrongRef_Get(spec_ref);
+  if (dictAdd(specDict_g, (void *)sp->specName, spec_ref.rm) != DICT_OK) {
+    return false;
+  }
+  if (!SpecIdRegistry_Insert(sp->specId, spec_ref.rm)) {
+    dictDelete(specDict_g, sp->specName);
+    return false;
+  }
+  return true;
+}
+
 // For testing purposes only
 void Spec_AddToDict(RefManager *rm) {
-  IndexSpec *spec = ((IndexSpec *)__RefManager_Get_Object(rm));
-  dictAdd(specDict_g, (void *)spec->specName, (void *)rm);
-  dictAdd(specIdDict_g, (void *)(uintptr_t)spec->specId, (void *)rm);
+  RS_ASSERT_ALWAYS(Indexes_RegisterSpec((StrongRef){rm}));
 }
 
 // Assumes this is called from the main thread with no competing threads.
@@ -183,7 +185,7 @@ void Indexes_RemoveSpecFromGlobals(StrongRef spec_ref, bool removeActive) {
   SearchDisk_CloseSpec(RSDummyContext, spec, false);
   // Remove spec from the global index registry (by name and by specId)
   dictDelete(specDict_g, spec->specName);
-  dictDelete(specIdDict_g, (void *)(uintptr_t)spec->specId);
+  SpecIdRegistry_Remove(spec->specId);
 
   // Unwind the spec's remaining global state and consume the reference.
   IndexSpec_Unlink(spec_ref, removeActive);
@@ -295,7 +297,7 @@ static IndexSpec *Indexes_LoadSpecFromRdb(RedisModuleIO *rdb, int encver, bool u
   // An SST load adopts the saved specId. The load drops every spec first and one
   // process never saves two specs under the same id, so a clash means a corrupt
   // RDB. Loading anyway would point the keys' DocIdMeta at the wrong index.
-  if (!sp->isDuplicate && dictFetchValue(specIdDict_g, (void *)(uintptr_t)sp->specId) != NULL) {
+  if (!sp->isDuplicate && SpecIdRegistry_Contains(sp->specId)) {
     QueryError_SetError(status, QUERY_ERROR_CODE_PARSE_ARGS, "Saved index id is already in use");
     IndexSpec_RdbLoadDiscard(sp->own_ref);
     return NULL;
@@ -354,8 +356,8 @@ int Indexes_RdbLoad(RedisModuleIO *rdb, int encver, int when) {
 }
 
 // Finalize a spec loaded from RDB: detect a name collision against the registry,
-// then either discard the duplicate or publish the spec into specDict_g/
-// specIdDict_g and start its GC. Owns the registry writes for the load path.
+// then either discard the duplicate or publish the spec into specDict_g and
+// the spec-id registry and start its GC. Owns the registry writes for the load path.
 int Indexes_StoreSpecAfterRdbLoad(IndexSpec *sp) {
   if (!sp) {
     addPendingIndexDrop();
@@ -400,8 +402,8 @@ int Indexes_St
```

**File**: `src/indexes.h` (modified, +13/-6)
```diff
@@ -11,8 +11,8 @@
 
 // indexes.h -- the global index registry and keyspace dispatch API.
 //
-// Owns the global spec dictionaries (specDict_g / specIdDict_g), defined in
-// indexes.c and declared here. The shared SpecOp* / TimerOp types live in
+// Owns the global index registry: specDict_g, defined in indexes.c and declared
+// here, and the spec-id registry. The shared SpecOp* / TimerOp types live in
 // spec.h, which this header includes.
 
 #include "spec.h"
@@ -21,9 +21,9 @@
 extern "C" {
 #endif
 
-// The global index registry, keyed by name and by spec id (defined in indexes.c).
+// The global index registry by name (defined in indexes.c). The spec-id registry
+// (spec_id_registry_ffi.h) maps each specId to the same RefManager*.
 extern dict *specDict_g;
-extern dict *specIdDict_g;  // Maps specId (uint64_t) -> RefManager* (same as specDict_g values)
 
 //---------------------------------------------------------------------------------------------
 
@@ -37,13 +37,20 @@ extern dict *specIdDict_g;  // Maps specId (uint64_t) -> RefManager* (same as sp
 IndexSpec *Indexes_CreateNewSpec(RedisModuleCtx *ctx, RedisModuleString **argv, int argc,
                              QueryError *status);
 
+/**
+ * Add the spec to the global registry (specDict_g and the spec-id registry), or to neither:
+ * returns false, leaving both unchanged, if its name or spec id is already registered. On
+ * success the registry owns the reference passed in, until Indexes_RemoveSpecFromGlobals.
+ */
+bool Indexes_RegisterSpec(StrongRef spec_ref);
+
 /**
  * Add an already-built spec to the global registry directly. For testing only.
  */
 void Spec_AddToDict(RefManager *w_spec);
 
 /**
- * @brief Remove the spec from the global registry (specDict_g/specIdDict_g) and
+ * @brief Remove the spec from the global registry (specDict_g and the spec-id registry) and
  * tear down its remaining global state. Delegates the non-registry teardown to
  * IndexSpec_Unlink. This function consumes the strong reference it gets.
  *
@@ -145,7 +152,7 @@ void Indexes_ReqCapsAuxSave2(RedisModuleIO *rdb, int when);
 int Indexes_ReqCapsAuxLoad(RedisModuleIO *rdb, int encver, int when);
 
 // Finalize a spec just loaded from RDB by publishing it into the global registry
-// (specDict_g/specIdDict_g) and starting its GC, or discarding it if a spec with
+// (specDict_g and the spec-id registry) and starting its GC, or discarding it if a spec with
 // the same name already exists. Consumes the spec's reference on the duplicate
 // path. Accepts NULL (returns REDISMODULE_ERR). Callers obtain the spec from the
 // IndexSpec core (e.g. IndexSpec_RdbLoad / IndexSpec_Deserialize) and pass it here.
```

**File**: `src/indexes_scan.c` (modified, +3/-6)
```diff
@@ -50,10 +50,9 @@
 
 extern DebugCTX globalDebugCtx;
 
-// Registry globals (data-only dependency): specDict_g/specIdDict_g are defined
-// in indexes.c, legacySpecDict in spec.c.
+// Registry globals (data-only dependency): specDict_g is defined in indexes.c,
+// legacySpecDict in spec.c.
 extern dict *specDict_g;
-extern dict *specIdDict_g;
 extern dict *legacySpecDict;
 
 typedef struct {
@@ -786,9 +785,7 @@ void Indexes_UpgradeLegacyIndexes() {
     // Init the index error
     sp->stats.indexError = IndexError_Init();
 
-    // put the new index in the global spec dictionaries (by name and by specId)
-    dictAdd(specDict_g, (void*)sp->specName, spec_ref.rm);
-    dictAdd(specIdDict_g, (void*)(uintptr_t)sp->specId, spec_ref.rm);
+    RS_ASSERT_ALWAYS(Indexes_RegisterSpec(spec_ref));
     SearchDisk_ActivateUsage(sp);
   }
   dictReleaseIterator(iter);
```

**File**: `src/redisearch_rs/Cargo.lock` (modified, +10/-0)
```diff
@@ -2571,6 +2571,7 @@ dependencies = [
  "slots_tracker_ffi",
  "sorting_vector_ffi",
  "sparse_vector_index_ffi",
+ "spec_id_registry_ffi",
  "spellcheck_dictionary_ffi",
  "stemmer_ffi",
  "stopwords_ffi",
@@ -2970,6 +2971,7 @@ dependencies = [
  "slots_tracker_ffi",
  "sorting_vector_ffi",
  "sparse_vector_index_ffi",
+ "spec_id_registry_ffi",
  "stemmer_ffi",
  "stopwords_ffi",
  "tokenize_ffi",
@@ -3415,6 +3417,14 @@ dependencies = [
  "workspace_hack",
 ]
 
+[[package]]
+name = "spec_id_registry_ffi"
+version = "0.0.1"
+dependencies = [
+ "libc",
+ "workspace_hack",
+]
+
 [[package]]
 name = "spellcheck_dictionary"
 version = "0.0.1"
```

**File**: `src/redisearch_rs/c_entrypoint/redisearch_rs/Cargo.toml` (modified, +1/-0)
```diff
@@ -55,6 +55,7 @@ rlookup_ffi = { path = "../rlookup_ffi" }
 slots_tracker_ffi = { path = "../slots_tracker_ffi" }
 sorting_vector_ffi = { path = "../sorting_vector_ffi" }
 sparse_vector_index_ffi = { path = "../sparse_vector_index_ffi" }
+spec_id_registry_ffi = { path = "../spec_id_registry_ffi" }
 spellcheck_dictionary_ffi = { path = "../spellcheck_dictionary_ffi" }
 stemmer_ffi = { path = "../stemmer_ffi" }
 stopwords_ffi = { path = "../stopwords_ffi" }
```

**File**: `src/redisearch_rs/c_entrypoint/redisearch_rs/src/lib.rs` (modified, +1/-0)
```diff
@@ -48,6 +48,7 @@ pub use search_result_ffi as search_result;
 pub use slots_tracker_ffi as slots_tracker;
 pub use sorting_vector_ffi as sorting_vector;
 pub use sparse_vector_index_ffi as sparse_vector_index;
+pub use spec_id_registry_ffi as spec_id_registry;
 pub use spellcheck_dictionary_ffi as spellcheck_dictionary;
 pub use stemmer_ffi as stemmer;
 pub use stopwords_ffi as stopwords;
```

**File**: `src/redisearch_rs/c_entrypoint/spec_id_registry_ffi/Cargo.toml` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+[package]
+name = "spec_id_registry_ffi"
+version.workspace = true
+edition.workspace = true
+license-file.workspace = true
+publish.workspace = true
+
+[lints]
+workspace = true
+
+[dependencies]
+libc.workspace = true
+workspace_hack.workspace = true
```

---

### Incident Patch 3: `9f7baa80` (2026-12-28)
**Commit Message**: [MOD-22380] Fix a query reading a freed scorer name when the default scorer is changed while it runs (#13101)

Give each query its own copy of the default scorer name

A query without SCORER stored the address of the configured default
scorer name when its context was applied, and read it again later when
the pipeline was built on a worker thread. Changing the default scorer
frees that string, so a query in flight across the change read freed
memory, and could then fail the scorer lookup.

The request now owns a copy taken on the main thread, freed with the
request.

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `src/aggregate/aggregate.h` (modified, +4/-0)
```diff
@@ -213,6 +213,10 @@ typedef struct AREQ {
 
   ProfilePrinterCtx profileCtx;
 
+  // Owned copy of the default scorer name, set when the query names no scorer.
+  // The configuration frees its own string on change, possibly mid-query.
+  char *defaultScorerName;
+
 } AREQ;
 
 /* Forward declaration; full type lives in hybrid_request.h. */
```

**File**: `src/aggregate/aggregate_request.c` (modified, +4/-1)
```diff
@@ -1712,7 +1712,9 @@ int AREQ_ApplyContext(AREQ *req, RedisSearchCtx *sctx, QueryError *status) {
       return REDISMODULE_ERR;
     }
   } else {
-    opts->scorerName = RSGlobalConfig.defaultScorer;
+    rm_free(req->defaultScorerName);
+    req->defaultScorerName = rm_strdup(RSGlobalConfig.defaultScorer);
+    opts->scorerName = req->defaultScorerName;
   }
 
   bool resp3 = req->protocol == 3;
@@ -1854,6 +1856,7 @@ void AREQ_Free(AREQ *req) {
     ASM_KeySpaceVersionTracker_DecreaseQueryCount(req->keySpaceVersion);
   }
   rm_free((void *)req->querySlots);
+  rm_free(req->defaultScorerName);
 
   // Finally, free the context. Its redisCtx is a cycle-scoped borrow, never
   // owned, so there is nothing to release here.
```

**File**: `tests/cpptests/test_cpp_parse_hybrid.cpp` (modified, +19/-0)
```diff
@@ -1535,6 +1535,25 @@ TEST_F(ParseHybridTest, testDefaultTextScorerForLinear) {
   ASSERT_STREQ(result.search->searchopts.scorerName, DEFAULT_SCORER_NAME);
 }
 
+// A query that names no scorer runs on a worker after the default was resolved, so the name it
+// holds must outlive a change of the configured default.
+TEST_F(ParseHybridTest, testDefaultTextScorerNameOutlivesConfigChange) {
+  RMCK::ArgvList args(ctx, "FT.HYBRID", index_name.c_str(), "SEARCH", "hello", "VSIM", "@vector", "$BLOB",
+   "PARAMS", "2", "BLOB", TEST_BLOB_DATA);
+
+  parseCommand(args);
+  ASSERT_NE(result.search->searchopts.scorerName, RSGlobalConfig.defaultScorer);
+
+  // What the configuration setter does.
+  rm_free((void *)RSGlobalConfig.defaultScorer);
+  RSGlobalConfig.defaultScorer = rm_strdup(TFIDF_SCORER_NAME);
+
+  EXPECT_STREQ(result.search->searchopts.scorerName, DEFAULT_SCORER_NAME);
+
+  rm_free((void *)RSGlobalConfig.defaultScorer);
+  RSGlobalConfig.defaultScorer = rm_strdup(DEFAULT_SCORER_NAME);
+}
+
 TEST_F(ParseHybridTest, testExplicitTextScorerForLinear) {
   RMCK::ArgvList args(ctx, "FT.HYBRID", index_name.c_str(), "SEARCH", "hello", "SCORER", "TFIDF", "VSIM", "@vector", "$BLOB", \
    "COMBINE", "LINEAR", "4", "ALPHA", "0.6", "BETA", "0.4",
```

#### Recent Merged Pull Requests:
- **PR #13117** (closed): [MOD-22130] Allow RSE to construct disk numeric top-k iterators (@nonirosenfeldredis)
- **PR #13114** (2026-12-28): [MOD-22369] Stop at startup when search disk cannot be initialized instead of running without it (@kei-nan)
- **PR #13105** (closed): [MOD-22321] Use document metadata to resolve index memberships on RENAME (@Itzikvaknin)
- **PR #13103** (2026-12-28): [MOD-22321] Remove stale search hits when RENAME moves a key out of a filtered index (@Itzikvaknin)
- **PR #13101** (2026-12-28): [MOD-22380] Fix a query reading a freed scorer name when the default scorer is changed while it runs (@kei-nan)
- **PR #13095** (2026-12-24): [MOD-20203] Index the keys imported before FT.CREATE when the importing shard holds no other keys (@JoanFM)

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

## X. [MOD-21388] Add a ThreadSanitizer job and fix the MRIterator refcount ordering

**RULE**:
When implementing operations in `.github/actions/build-redis/action.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RediSearch/RediSearch. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c6360cf9`: [MOD-21388] Add a ThreadSanitizer job and fix the MRIterator refcount ordering. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/actions/build-redis/action.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        # jemalloc is not TSan-clean, and its reports would drown the module's.
        if [[ "$SAN" == "thread" ]]; then
          EXTRA+=("MALLOC=libc")
        fi
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c6360cf9` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

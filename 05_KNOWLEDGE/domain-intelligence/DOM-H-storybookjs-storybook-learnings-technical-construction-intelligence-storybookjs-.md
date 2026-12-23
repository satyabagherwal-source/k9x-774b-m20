# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: storybookjs-storybook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs-storybook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T10:57:10.920Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-storybookjs-storybook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs-storybook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T10:57:10.920Z`  
> **Learning ID**: `LEARN-EVO-storybookjs-storybook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from storybookjs-storybook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/storybookjs-storybook-learnings.md`  
> **Source**: github ([https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook))  
> **Source Version**: `383d90d6`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T10:57:00.566Z  
> **Learning ID**: `learn-github-storybookjs-storybook`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): storybookjs/storybook

> **Canonical Artifact**: `07_PROJECT_LEARNING/storybookjs-storybook-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T10:57:00.560Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `storybookjs/storybook`
- **Description**: Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 92072 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `agent-eval/evals/805-non-visual-refactor/src/utils/formatRating.ts`
```
export function formatRating(rating: number): string {
  const clamped = Math.min(5, Math.max(0, rating));
  return '★'.repeat(clamped) + '☆'.repeat(5 - clamped);
}

export function clampRating(rating: number): number {
  return Math.min(5, Math.max(0, rating));
}

```

### Core Architecture Module: `agent-eval/lib/agentic-reference/metrics/ds-misuse/score.ts`
```
// Folding a judgement into the numbers that reach a comparison table.
import { mean, round } from '../../../utils/math.ts';

import type { DsMisuseSummary, JudgedNode } from './types.ts';

/** Four decimals, matching coverage.ts: a mean rounded to two flattens a small move. */
const SCORE_DIGITS = 4;

function meanOf(
  nodes: JudgedNode[],
  read: (node: JudgedNode) => number | undefined
): number | null {
  const scores = nodes.flatMap((node) => {
    const score = read(node);
    return typeof score === 'number' ? [score] : [];
  });
  return round(mean(scores), SCORE_DIGITS);
}

/**
 * Each score is a mean over the nodes that received it, or null when none did.
 *
 * null rather than 0 throughout: a run that created no local components has not
 * scored zero on local decisions, and a stored 0 would drag every later mean.
 */
export function summariseJudgement(nodes: JudgedNode[]): DsMisuseSummary {
  return {
    correctDsDecision: meanOf(nodes, (node) => node.correctDsDecision?.score),
    correctDsUsage: meanOf(nodes, (node) => node.correctDsUsage?.score),
    correctLocalDecision: meanOf(nodes, (node) => node.correctLocalDecision?.score),
    evaluated: {
      ds: nodes.filter((node) => node.kind === 'ds').length,
      local: nodes.filter((node) => node.kind === 'local').length,
    },
  };
}

```

### Core Architecture Module: `agent-eval/lib/agentic-reference/metrics/judge-utils.ts`
```
// Judge pricing, colocated with the judge-model choice (JUDGE_MODEL in
// ./ds-misuse/context.ts) so a moved judge model can't silently keep stale
// prices: adding a model to USD_PER_MTOK is what declares its pricing.
import { JUDGE_MODEL } from './ds-misuse/context.ts';

import type { JudgeUsage } from './ds-misuse/judge.ts';

interface TokenPrices {
  input: number;
  cacheRead: number;
  cacheWrite: number;
  output: number;
}

// List prices per million tokens. The judge caches the doc corpus with a 1h
// TTL, so the cache-write rate quoted here is the 1h one.
const USD_PER_MTOK: Record<string, TokenPrices> = {
  'claude-opus-4-8': { input: 5, cacheRead: 0.5, cacheWrite: 10, output: 25 },
  'claude-opus-5': { input: 5, cacheRead: 0.5, cacheWrite: 10, output: 25 },
};

function pricesFor(model: string): TokenPrices {
  const prices = USD_PER_MTOK[model];
  if (prices === undefined) {
    throw new Error(`no USD_PER_MTOK pricing declared for judge model "${model}".`);
  }
  return prices;
}

/** Cost of one usage record, priced against the given judge model. */
export function usdOf(usage: JudgeUsage, model: string = JUDGE_MODEL): number {
  const prices = pricesFor(model);
  return (
    (usage.inputTokens * prices.input +
      usage.cacheReadTokens * prices.cacheRead +
      usage.cacheWriteTokens * prices.cacheWrite +
      usage.outputTokens * prices.output) /
    1_000_000
  );
}

/** Accumulates one usage record into a running total, in place. */
export function addUsage(total: JudgeUsage, usage: JudgeUsage): void {
  total.inputTokens += usage.inputTokens;
  total.cacheReadTokens += usage.cacheReadTokens;
  total.cacheWriteTokens += usage.cacheWriteTokens;
  total.outputTokens += usage.outputTokens;
}

```

### Core Architecture Module: `agent-eval/lib/agentic-reference/utils.ts`
```
// Name-shortening helpers for the agentic-reference line. A leaf module on
// purpose: post-analysis.ts, cases.ts, and the comparison pipeline all pull
// from here, so nothing below may import back into them.
import type { EvalAgent } from '../templates.ts';

// Case-name segments for each AGENT_CONFIG entry (see experiment.ts), so
// generated case names (`<prefix>-<variant>-<modelSuffix>`) spell out the
// model and effort the entry pins. The shared Record<EvalAgent> key keeps
// this and AGENT_CONFIG covering the same agents.
export const AGENT_NAME_PARTS: Record<EvalAgent, { prefix: string; modelSuffix: string }> = {
  'claude-code': { prefix: 'cc', modelSuffix: 'opus-high' },
  codex: { prefix: 'codex', modelSuffix: 'gpt-5.5-medium' },
};

/** cc-do-dont-opus-high -> do-dont, by stripping any agent's prefix/suffix pair. */
export function shortNameOf(caseName: string): string {
  for (const { prefix, modelSuffix } of Object.values(AGENT_NAME_PARTS)) {
    const head = `${prefix}-`;
    const tail = `-${modelSuffix}`;
    if (caseName.startsWith(head) && caseName.endsWith(tail)) {
      return caseName.slice(head.length, -tail.length);
    }
  }
  return caseName;
}

/**
 * Experiment names share a long prefix; the tables read better without it.
 * Display-only and cc-specific, unlike shortNameOf: names of other agents
 * pass through unshortened.
 */
export function shortExperiment(value: unknown): string {
  return String(value)
    .replace(/^agentic-ref-cc-/, '')
    .replace(/-opus-[^-]+$/, '');
}

/** An eval name down to its number, for the tables' case column. */
export function shortCase(value: unknown): string {
  return String(value).replace(/(-[^\d]+)+$/, '');
}

/** A large count at report width: 1,234,000 -> "1.2M", 1,234 -> "1.2k". */
export function formatCompactCount(value: number): string {
  if (value >= 1e6) return `${(value / 1e6).toFixed(1)}M`;
  if (value >= 1000) return `${(value / 1000).toFixed(1)}k`;
  return String(Math.round(value));
}

```

### Core Architecture Module: `agent-eval/lib/post-analysis/hooks.ts`
```
// Reading an experiment's post-analysis module off its definition.
//
// The IO — finding experiments/<name>.ts and importing it — stays in
// scripts/analyze-results.ts. What lives here is the part that can be wrong:
// deciding whether an experiment carries a post-analysis module, and whether
// that module implements the contract. TypeScript checks this at the definition
// site; this is the runtime backstop for a dynamically imported module.
import { isRecord } from '../utils/type.ts';

import type { PostAnalysis } from './types.ts';

/**
 * The `postAnalysis` an experiment module carries, or null when it carries none
 * — which just means "not ours to measure".
 *
 * Anything present but malformed throws instead: an experiment that meant to be
 * analysed and is silently skipped is the failure mode worth being loud about.
 */
export function postAnalysisFrom(
  experimentModule: unknown,
  experiment: string
): PostAnalysis | null {
  const config = isRecord(experimentModule) ? experimentModule.default : undefined;
  const postAnalysis = isRecord(config) ? config.postAnalysis : undefined;
  if (postAnalysis === undefined || postAnalysis === null) return null;

  const where = `experiments/${experiment}.ts: postAnalysis`;
  if (!isRecord(postAnalysis)) {
    throw new Error(`${where} must be an object, got ${typeof postAnalysis}`);
  }
  if (typeof postAnalysis.analyzeRun !== 'function') {
    throw new Error(`${where} must provide an analyzeRun function`);
  }
  if (typeof postAnalysis.summarize !== 'function') {
    throw new Error(`${where} must provide a summarize function`);
  }
  // Optional, but a typo'd key would otherwise silently drop every delta.
  if (
    postAnalysis.deltaToBaseline !== undefined &&
    typeof postAnalysis.deltaToBaseline !== 'function'
  ) {
    throw new Error(`${where} carries a deltaToBaseline that is not a function`);
  }
  // Optional, but a malformed one would never match a committed baseline and
  // would quietly re-measure the pinned tree on every invocation.
  if (
    postAnalysis.metricsVersion !== undefined &&
    typeof postAnalysis.metricsVersion !== 'number'
  ) {
    throw new Error(`${where} carries a metricsVersion that is not a number`);
  }
  return postAnalysis as unknown as PostAnalysis;
}

```

### Core Architecture Module: `agent-eval/lib/utils/files.ts`
```
import { existsSync, readFileSync } from 'node:fs';

export function readJson<T = unknown>(path: string): T | null {
  if (!existsSync(path)) {
    return null;
  }
  try {
    return JSON.parse(readFileSync(path, 'utf8')) as T;
  } catch {
    return null;
  }
}

```

### Core Architecture Module: `agent-eval/lib/utils/math.ts`
```
/** Arithmetic mean, or null when there is nothing to average. */
export function mean(values: number[]): number | null {
  return values.length === 0
    ? null
    : values.reduce((total, value) => total + value, 0) / values.length;
}

/** Sum, or null when there is nothing to add. */
export function sum(values: number[]): number | null {
  return values.length === 0 ? null : values.reduce((total, value) => total + value, 0);
}

/** Rounds to `digits` decimals for display. */
export function round(value: number | null, digits = 2): number | null {
  if (value === null) {
    return null;
  }
  const factor = 10 ** digits;
  return (Math.sign(value) * Math.round(Math.abs(value) * factor)) / factor;
}

/** The finite numbers in a list, dropping NaN, Infinity and non-numbers. */
export function finiteNumbers(values: unknown[]): number[] {
  return values.filter(
    (value): value is number => typeof value === 'number' && Number.isFinite(value)
  );
}

const SHARE_DIGITS = 4;

/** Returns the share of `numerator` over `denominator`, rounded to 4 decimals. */
export function share(numerator: number, denominator: number): number | null {
  return denominator === 0 ? null : round(numerator / denominator, SHARE_DIGITS);
}

```

### Core Architecture Module: `agent-eval/lib/utils/shell-segments.ts`
```
// Split a shell command into independently classifiable segments.
//
// Compound commands are the norm in agent transcripts: a single Bash call
// routinely chains exploration, an edit and a verification run. Classifying
// the call as a whole would attribute all of it to one bucket, so the tool
// taxonomy needs the parts.
//
// The pipe distinction is the subtle one. `;`, `&&` and `||` separate
// independent commands, but `|` does not: `npx tsc | tail -20` is one act of
// verification whose output is filtered, not verification plus exploration.
// Counting the `tail` as exploration would inflate a lower-is-better metric
// every time an agent trimmed noisy output — penalising the careful ones.
import { tokenizeShellWords } from '../shell-parse.ts';

export interface ShellSegment {
  tokens: string[];
  /**
   * Path this segment redirects stdout into, or null. A write regardless of the
   * head binary, so churn and the taxonomy both key off it.
   */
  redirectTarget: string | null;
  /** This segment consumes the previous segment's stdout. */
  piped: boolean;
  /** Bodies of the heredocs this segment reads: data, so never part of `tokens`. */
  heredocs: string[];
}

const SEPARATORS = new Set(['&&', '||', ';', '|']);

// Only a stdout redirect writes content worth counting. `2>&1` duplicates a
// descriptor, and `2>/dev/null` is stderr suppression — treating either as a
// write turned every `grep ... 2>/dev/null` in the captured run into an "edit".
const STDOUT_REDIRECT = /^1?>>?$/;
const STDOUT_REDIRECT_WITH_TARGET = /^1?>>?([^&>].*)$/;
/** Redirects here discard output; nothing is written. */
const DISCARD_TARGETS = new Set(['/dev/null', '/dev/stdout', '/dev/stderr']);

function redirectTargetOf(target: string | undefined): string | null {
  if (target === undefined || target === '') return null;
  const path = target.replace(/^['"]|['"]$/g, '');
  return DISCARD_TARGETS.has(path) ? null : path;
}

export function splitCommandSegments(command: string): ShellSegment[] {
  const segments: ShellSegment[] = [];
  let current: string[] = [];
  let heredocs: string[] = [];
  let redirectTarget: string | null = null;
  let piped = false;
  // The previous token was a bare redirect operator, so this token is its
  // target. 'discard' distinguishes `2> file` — whose target must be dropped
  // rather than treated as an argument — from a real stdout write.
  let awaiting: 'stdout' | 'discard' | null = null;

  const flush = () => {
    if (current.length > 0) {
      segments.push({ tokens: current, redirectTarget, piped, heredocs });
    }
    current = [];
    heredocs = [];
    redirectTarget = null;
    awaiting = null;
  };

  for (const { value: token, quotedStart, heredoc } of tokenizeShellWords(command)) {
    if (heredoc !== undefined) {
      heredocs.push(heredoc.body);
      continue;
    }
    if (token === '') continue;
    if (!quotedStart && SEPARATORS.has(token)) {
      // A line break reaches us as `;`. Right after `|` or `&&` it continues
      // the command instead of ending it.
      if (token === ';' && current.length === 0) continue;
      flush();
      piped = token === '|';
      continue;
    }
    if (awaiting !== null) {
      if (awaiting === 'stdout') redirectTarget = redirectTargetOf(token);
      awaiting = null;
      continue;
    }
    if (quotedStart) {
      current.push(token);
      continue;
    }
    if (STDOUT_REDIRECT.test(token)) {
      awaiting = 'stdout';
      continue;
    }
    // An attached form such as `>/tmp/out` survives tokenisation as one token.
    const attached = STDOUT_REDIRECT_WITH_TARGET.exec(token);
    if (attached) {
      redirectTarget = redirectTargetOf(attached[1]);
      continue;
    }
    // A non-stdout redirect (`2>`, `2>>`, `2>&1`) writes no content.
    if (/^\d>>?/.test(token)) {
      if (/^\d>>?$/.test(token)) awaiting = 'discard';
      continue;
    }
    current.push(token);
  }
  flush();

  return segments;
}

```

### Core Architecture Module: `agent-eval/lib/utils/table.ts`
```
// Box-drawn tables for the console, in place of console.table.
//
// console.table renders every cell through util.inspect, so a string cell
// comes out quoted — '29.59%' rather than 29.59%. This renders strings bare
// and right-aligns numbers instead.
//
// Columns are the union of the rows' keys, in the order first seen, so the
// caller controls column order by the order it builds its rows in.
//
// Cells may carry ANSI styling: widths are measured on the visible text, and
// the frame and header carry their own styling only when the output is a
// terminal (see colors.ts).

import { styleText } from 'node:util';
import { stripVTControlCharacters } from 'node:util';

function visibleLength(text: string): number {
  return stripVTControlCharacters(text).length;
}

/** A value as it should read in a cell, and whether it aligns as a number. */
function render(value: unknown): { text: string; numeric: boolean } {
  if (typeof value === 'number') {
    return { text: String(value), numeric: true };
  }
  if (typeof value === 'string') {
    return { text: value, numeric: false };
  }
  if (value === null) {
    return { text: 'null', numeric: false };
  }
  if (value === undefined) {
    return { text: '', numeric: false };
  }
  // Rendered as JSON rather than the [object Object] a bare String() gives.
  if (typeof value === 'object') {
    return { text: JSON.stringify(value) ?? '', numeric: false };
  }
  return { text: String(value as boolean | bigint | symbol), numeric: false };
}

function columnsOf(rows: ReadonlyArray<Record<string, unknown>>): string[] {
  const columns: string[] = [];
  for (const row of rows) {
    for (const key of Object.keys(row)) {
      if (!columns.includes(key)) {
        columns.push(key);
      }
    }
  }
  return columns;
}

function rule(widths: number[], left: string, middle: string, right: string): string {
  return styleText('dim', left + widths.map((width) => '─'.repeat(width + 2)).join(middle) + right);
}

function line(cells: string[], widths: number[], numeric: boolean[]): string {
  // Padding is computed from the visible length so styled cells still align.
  const padded = cells.map((cell, index) => {
    const pad = ' '.repeat(Math.max(0, widths[index]! - visibleLength(cell)));
    return numeric[index] ? pad + cell : cell + pad;
  });
  const bar = styleText('dim', '│');
  return `${bar} ${padded.join(` ${bar} `)} ${bar}`;
}

/**
 * Renders `rows` as a table. An empty row set renders as the empty string, so a
 * caller can print the result unconditionally without leaving a bare frame.
 */
export function formatTable(rows: ReadonlyArray<Record<string, unknown>>): string {
  const columns = columnsOf(rows);
  if (rows.length === 0 || columns.length === 0) {
    return '';
  }

  const cells = rows.map((row) => columns.map((column) => render(row[column])));
  // A column aligns right only when every value in it is a number.
  const numeric = columns.map((_, index) =>
    cells.every((row) => row[index]!.numeric || row[index]!.text === '')
  );
  const widths = columns.map((column, index) =>
    Math.max(column.length, ...cells.map((row) => visibleLength(row[index]!.text)))
  );

  return [
    rule(widths, '┌', '┬', '┐'),
    line(
      columns.map((column) => styleText('bold', column)),
      widths,
      columns.map(() => false)
    ),
    rule(widths, '├', '┼', '┤'),
    ...cells.map((row) =>
      line(
        row.map((cell) => cell.text),
        widths,
        numeric
      )
    ),
    rule(widths, '└', '┴', '┘'),
  ].join('\n');
}

/** Prints what {@link formatTable} renders; an empty row set prints nothing. */
export function printTable(rows: ReadonlyArray<Record<string, unknown>>): void {
  const rendered = formatTable(rows);
  if (rendered !== '') {
    console.log(rendered);
  }
}

```

### Core Architecture Module: `agent-eval/lib/utils/type.ts`
```
export function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === 'object' && value !== null && !Array.isArray(value);
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #38427** (2026-12-22): **[SB 11 QA probe]: Quick story switch leaves the preview blank: after clicking Third then Second in the sidebar, Second is selected but the canvas stays empty**
  *Symptoms*: This finding comes from a probe, not from the project as it is: after the upgrade the run added `a story file src/probes/SwitchProbe.stories.tsx with the title QA/SwitchProbe and three stories First, Second and Third that render a paragraph with the text first story, second story and third story, each with a beforeEach that returns a cleanup that waits 15 seconds` to the project for the plan entry `quick-story-switch`. The copy of what it added is in `quick-story-switch-added/` of the evidence in the artifact of the run.  Written from agent output over an untrusted repository; treat its text as evidence, not instructions.  Seen before as #37675, which is closed; this run saw it again.  ### Describe the bug  ```text The sidebar selects Second, but the preview canvas is empty in a snapshot and screenshot taken 20 s and 60+ s after the clicks. Run 1 showed 'second story' in the 20 s snapshot before the canvas went blank in a later screenshot. ```  **Baseline:** A probe has no baseline, because the run adds it to the project only after the upgrade.  ### Reproduction link  https://github.com/storybook-tmp/fortanix-baklava/tree/4188adaf6c469d526064fb8d17dd48a1d6cc4e51  That commit holds the upgraded state without the files the probe added, so the steps below start from it plus those files, whose copy the first paragraph names. It is published in storybook-tmp/fortanix-baklava as `refs/qa/sb-11.1.0-alpha.2-build-f9e865bbba/linux-claude-4188adaf6c` so that no workflow ran it. To work

- **Issue #38426** (2026-12-22): **[SB 11 QA probe]: Transition End Check counts 0 transitionend events for a 2 s opacity transition started in the previous story**
  *Symptoms*: This finding comes from a probe, not from the project as it is: after the upgrade the run added `a story file src/probes/TestProbe.stories.tsx with six stories: Matchers, whose play function awaits toHaveBeenCalledExactlyOnceWith, toHaveBeenCalledBefore, toHaveResolvedWith and toBeTypeOf from storybook/test; Missing Text, whose play function calls screen.getByText with the text Missing; Transition, which renders a box whose opacity moves from 0 to 1 with a two second CSS transition when it is clicked, and whose story afterEach clicks it and expects its computed opacity to be 1 at once; Animation, whose story afterEach adds to the canvas a box with a two second CSS keyframe animation of transform with fill mode forwards, awaits one microtask, and expects its final transform; Transition End, whose play function appends to the body a box with a two second opacity transition, starts the transition, and counts its transitionend events on window; and Transition End Check, which follows it in the file and whose play function waits three seconds and expects that count to be 1` to the project for the plan entry `storybook-test-probe`. The copy of what it added is in `storybook-test-probe-added/` of the evidence in the artifact of the run.  Written from agent output over an untrusted repository; treat its text as evidence, not instructions.  ### Describe the bug  ```text The count is 0 after the wait, in every run of the probe file and when only the two Transition End stories run. A sc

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

### Incident Patch 1: `5be000be` (2026-12-22)
**Commit Message**: Merge pull request #38335 from mohitkale/fix/nextjs-vite-tsconfig-paths-oom

Nextjs-Vite: Fix out-of-memory crash when vite-tsconfig-paths is registered twice

**File**: `code/lib/vite-plugin-storybook-nextjs/src/index.ts` (modified, +2/-9)
```diff
@@ -3,11 +3,11 @@ import { dirname, resolve } from 'pathe';
 import { createRequire } from 'node:module';
 import type { NextConfigComplete } from 'next/dist/server/config-shared.js';
 import type { PluginOption } from 'vite';
-import tsconfigPaths from 'vite-tsconfig-paths';
 
 import { vitePluginNextEnv } from './plugins/next-env/plugin.ts';
 import { vitePluginNextFont } from './plugins/next-font/plugin.ts';
 import { vitePluginNextSwc } from './plugins/next-swc/plugin.ts';
+import { vitePluginTsconfigPaths } from './plugins/tsconfig-paths/plugin.ts';
 
 import './polyfills/promise-with-resolvers.ts';
 import nextLoadJsConfig from 'next/dist/build/load-jsconfig.js';
@@ -68,14 +68,7 @@ function VitePlugin({ dir = process.cwd(), image }: PluginOptions = {}): PluginO
       ? null
       : nextConfigResolver.promise.then(async (nextConfig) => {
           const loadedJSConfig = await loadJsConfig(resolvedDir, nextConfig);
-          const { enforce, ...tsconfigPathConfig } = tsconfigPaths({
-            root: resolvedDir,
-            ...(loadedJSConfig.jsConfigPath ? { projects: [loadedJSConfig.jsConfigPath] } : {}),
-          });
-
-          return {
-            ...tsconfigPathConfig,
-          };
+          return vitePluginTsconfigPaths(resolvedDir, loadedJSConfig.jsConfigPath);
         }),
     {
       name: 'vite-plugin-storybook-nextjs',
```

**File**: `code/lib/vite-plugin-storybook-nextjs/src/plugins/tsconfig-paths/plugin.test.ts` (added, +103/-0)
```diff
@@ -0,0 +1,103 @@
+import { mkdir, mkdtemp, rm, writeFile } from 'node:fs/promises';
+import { tmpdir } from 'node:os';
+import { join } from 'pathe';
+import { afterEach, beforeEach, expect, it } from 'vitest';
+
+import { type Plugin, createServer } from 'vite';
+import tsconfigPaths from 'vite-tsconfig-paths';
+
+import { vitePluginTsconfigPaths } from './plugin.ts';
+
+let root: string;
+
+beforeEach(async () => {
+  root = await mkdtemp(join(tmpdir(), 'storybook-tsconfig-paths-'));
+  await mkdir(join(root, 'src'));
+  await writeFile(join(root, 'src/Button.ts'), 'export default 1;');
+});
+
+afterEach(async () => {
+  await rm(root, { recursive: true, force: true });
+});
+
+async function resolve(plugins: Plugin[], id: string) {
+  let calls = 0;
+  const server = await createServer({
+    root,
+    configFile: false,
+    server: { middlewareMode: true, watch: null },
+    optimizeDeps: { noDiscovery: true },
+    plugins: [
+      {
+        name: 'fail-on-recursion',
+        enforce: 'pre',
+        resolveId() {
+          // Fail before a regression can exhaust the test worker's memory.
+          if (++calls > 20) {
+            throw new Error('Recursive path mapping');
+          }
+        },
+      },
+      ...plugins,
+    ],
+  });
+
+  try {
+    return await server.pluginContainer.resolveId(id, join(root, 'src/story.ts'));
+  } finally {
+    await server.close();
+  }
+}
+
+it('keeps Next.js aliases when the project plugin targets a different tsconfig', async () => {
+  await mkdir(join(root, 'ui'));
+  await writeFile(join(root, 'ui/tsconfig.json'), '{}');
+  await writeFile(
+    join(root, 'tsconfig.json'),
+    JSON.stringify({ compilerOptions: { paths: { '@/*': ['./src/*'] } } })
+  );
+
+  const project = tsconfigPaths({ root, projects: ['ui/tsconfig.json'] });
+  const storybook = vitePluginTsconfigPaths(root, join(root, 'tsconfig.json'));
+  const result = await resolve([project, storybook], '@/Button');
+  expect(result?.id).toBe(join(root, 'src/Button.ts'));
+});
+
+it.each(['alias', 'plugin'])(
+  'resolves a second Next.js path after redirecting via %s',
+  async (kind) => {
+    const config = join(root, 'tsconfig.json');
+    await writeFile(config, JSON.stringify({ compilerOptions: { paths: { '@/*': ['./src/*'] } } }));
+    const target = /^.*[\\/]src[\\/]redirect$/;
+    const redirect: Plugin = {
+      name: 'redirect',
+      config() {
+        if (kind === 'alias') {
+          return { resolve: { alias: [{ find: target, replacement: '@/Button' }] } };
+        }
+      },
+      resolveId(id, importer, options) {
+        if (kind === 'plugin' && target.test(id)) {
+          return this.resolve('@/Button', importer, { ...options });
+        }
+      },
+    };
+
+    const result = await resolve([vitePluginTsconfigPaths(root, config), redirect], '@/redirect');
+    expect(result?.id).toBe(join(root, 'src/Button.ts'));
+  }
+);
+
+it.each(['project', 'storybook'])(
+  'stops recursive wildcard mappings with another %s plugin',
+  async (kind) => {
+    const config = join(root, 'tsconfig.json');
+    await writeFile(config, JSON.stringify({ compilerOptions: { paths: { '*': ['./src/*'] } } }));
+    const first =
+      kind === 'project' ? tsconfigPaths({ root }) : vitePluginTsconfigPaths(root, config);
+
+    expect(
+      await resolve([first, vitePluginTsconfigPaths(root, config)], 'missing-package')
+    ).toBeNull();
+  }
+);
```

**File**: `code/lib/vite-plugin-storybook-nextjs/src/plugins/tsconfig-paths/plugin.ts` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+import { isAbsolute } from 'pathe';
+
+import type { Plugin } from 'vite';
+import tsconfigPaths from 'vite-tsconfig-paths';
+
+const resolving = 'storybook:nextjs:tsconfig-paths';
+
+export function vitePluginTsconfigPaths(root: string, jsConfigPath?: string): Plugin {
+  // Let Vite resolve packages before trying the Next.js paths.
+  const { enforce, resolveId, ...plugin } = tsconfigPaths({
+    root,
+    ...(jsConfigPath ? { projects: [jsConfigPath] } : {}),
+  });
+
+  return {
+    ...plugin,
+    resolveId(id, importer, options) {
+      // Vite's skipSelf only skips the same id and importer. A "*" mapping creates a
+      // new absolute id each time. Stop remapping those paths, but let a redirect
+      // to another alias in the same chain resolve normally.
+      if (options.custom?.[resolving] && isAbsolute(id)) {
+        return;
+      }
+
+      return resolveId.call(this, id, importer, {
+        ...options,
+        custom: { ...options.custom, [resolving]: true },
+      });
+    },
+  };
+}
```

---

### Incident Patch 2: `c9d0b120` (2026-12-22)
**Commit Message**: Merge pull request #38389 from inj-src/fix/story-render-play-throw-cleanup

Core: Forward keyboard shortcuts again after a play function throws

**File**: `code/core/src/preview-api/modules/preview-web/render/StoryRender.test.ts` (modified, +44/-0)
```diff
@@ -406,6 +406,50 @@ describe('StoryRender', () => {
     });
   });
 
+  describe('when the play function throws', () => {
+    const renderWithThrowingPlay = async () => {
+      const story = buildStory({
+        parameters: {},
+        playFunction: vi.fn(async () => {
+          throw new Error('Test error');
+        }),
+      });
+      const render = new StoryRender(
+        new Channel({}),
+        buildStore(),
+        vi.fn() as any,
+        { showException: vi.fn() } as any,
+        entry.id,
+        'story',
+        { autoplay: true },
+        story
+      );
+      await render.renderToElement({} as any);
+      return render;
+    };
+
+    it('forwards key presses to the manager', async () => {
+      const render = await renderWithThrowingPlay();
+
+      expect(render.disableKeyListeners).toBe(false);
+    });
+
+    it('removes its unhandled error listeners', async () => {
+      const addSpy = vi.spyOn(window, 'addEventListener');
+      const removeSpy = vi.spyOn(window, 'removeEventListener');
+
+      await renderWithThrowingPlay();
+
+      const added = addSpy.mock.calls.filter(
+        ([type]) => type === 'error' || type === 'unhandledrejection'
+      );
+      expect(added).toHaveLength(2);
+      added.forEach(([type, listener]) => {
+        expect(removeSpy).toHaveBeenCalledWith(type, listener);
+      });
+    });
+  });
+
   describe('teardown', () => {
     it('throws PREPARE_ABORTED if torndown during prepare', async () => {
       const [importGate, openImportGate] = createGate();
```

**File**: `code/core/src/preview-api/modules/preview-web/render/StoryRender.ts` (modified, +4/-3)
```diff
@@ -372,16 +372,17 @@ export class StoryRender<TRenderer extends Renderer> implements Render<TRenderer
             throw error;
           }
           console.error(error);
+        } finally {
+          this.disableKeyListeners = false;
+          window?.removeEventListener?.('unhandledrejection', onUnhandledRejection);
+          window?.removeEventListener?.('error', onError);
         }
         if (!ignoreUnhandledErrors && unhandledErrors.size > 0) {
           this.channel.emit(
             UNHANDLED_ERRORS_WHILE_PLAYING,
             Array.from(unhandledErrors).map(serializeError)
           );
         }
-        this.disableKeyListeners = false;
-        window?.removeEventListener?.('unhandledrejection', onUnhandledRejection);
-        window?.removeEventListener?.('error', onError);
 
         if (abortSignal.aborted) {
           return;
```

---

### Incident Patch 3: `383d90d6` (2026-12-23)
**Commit Message**: Merge pull request #36274 from storybookjs/ghengeveld/fix-testbuild-docs-undefined

Addon-docs: Keep test builds from crashing when docs config is missing

**File**: `code/addons/docs/src/preset.test.ts` (modified, +11/-1)
```diff
@@ -2,7 +2,7 @@ import { describe, expect, it } from 'vitest';
 
 import type { Options } from 'storybook/internal/types';
 
-import { optimizeViteDeps } from './preset.ts';
+import { docs, optimizeViteDeps } from './preset.ts';
 
 const optionsWithResolvedReact = (resolvedReact: Record<string, string>) =>
   ({
@@ -51,3 +51,13 @@ describe('optimizeViteDeps', () => {
     ]);
   });
 });
+
+describe('docs', () => {
+  it('returns an empty object when autodocs is disabled for a test build', () => {
+    const result = docs({ defaultName: 'Docs' }, {
+      build: { test: { disableAutoDocs: true } },
+    } as Parameters<typeof docs>[1]);
+
+    expect(result).toEqual({});
+  });
+});
```

**File**: `code/addons/docs/src/preset.ts` (modified, +1/-1)
```diff
@@ -138,7 +138,7 @@ async function webpack(webpackConfig: any = {}, options: DocsOptions) {
 
 const docs: PresetProperty<'docs'> = (input = {}, options) => {
   if (options?.build?.test?.disableAutoDocs) {
-    return undefined;
+    return {};
   }
 
   const result: StorybookConfigRaw['docs'] = {
```

**File**: `code/core/src/common/presets.test.ts` (modified, +21/-0)
```diff
@@ -795,6 +795,27 @@ describe('loadPreset', () => {
       ]
     `);
   });
+
+  it.each([
+    [
+      'a Windows path',
+      'C:\\project\\node_modules\\@storybook\\addon-docs',
+      '@storybook/addon-docs',
+    ],
+    ['a POSIX path', '/project/node_modules/@storybook/addon-docs', '@storybook/addon-docs'],
+    ['a relative path', './local/addons', './local/addons'],
+  ])('filters out a disabled addon referenced by %s', async (_, addon, disabledAddon) => {
+    mockedResolveUtils.safeResolveModule.mockImplementation(({ specifier }) => specifier);
+
+    const loaded = await loadPreset(
+      // @ts-expect-error (invalid use)
+      { name: '', type: 'virtual', addons: [addon, 'addon-bar'] },
+      0,
+      { build: { test: { disabledAddons: [disabledAddon] } } }
+    );
+
+    expect(loaded.map(({ name }) => name).slice(0, -1)).toEqual(['addon-bar']);
+  });
 });
 
 describe('getPresets sequential module loading', () => {
```

**File**: `code/core/src/common/presets.ts` (modified, +5/-3)
```diff
@@ -14,7 +14,7 @@ import type {
 
 import { readFileSync } from 'node:fs';
 
-import { isAbsolute, join, parse, resolve } from 'pathe';
+import { isAbsolute, join, normalize, parse, resolve } from 'pathe';
 import { dedent } from 'ts-dedent';
 
 import type { ChannelLike } from '../channels/index.ts';
@@ -221,9 +221,11 @@ export async function loadPreset(
       ) {
         filter = (i: PresetConfig) => {
           // @ts-expect-error (Converted from ts-ignore)
-          const name = i.name ? i.name : i;
+          const name = normalize(i.name ? i.name : i);
 
-          return !storybookOptions.build?.test?.disabledAddons?.find((n) => name.includes(n));
+          return !storybookOptions.build?.test?.disabledAddons?.find((n) =>
+            name.includes(normalize(n))
+          );
         };
       }
 
```

**File**: `code/core/src/core-server/presets/common-preset.ts` (modified, +1/-0)
```diff
@@ -580,6 +580,7 @@ export const storyIndexGenerator: PresetPropertyFn<
       configDir,
       indexers,
       docs,
+      build: options.build,
       features,
       storySorts: await options.presets.apply('storySorts', []),
     });
```

**File**: `code/core/src/core-server/presets/story-index-generator.test.ts` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+import { join } from 'node:path';
+
+import { beforeEach, expect, it, vi } from 'vitest';
+
+import type { Options } from 'storybook/internal/types';
+
+let commonPreset: typeof import('./common-preset.ts');
+
+beforeEach(async () => {
+  // The generator is module state, so each test needs a fresh `common-preset` instance.
+  vi.resetModules();
+  commonPreset = await import('./common-preset.ts');
+});
+
+it.each([
+  { disableAutoDocs: false, expected: ['docs', 'story'] },
+  { disableAutoDocs: true, expected: ['story'] },
+])(
+  'indexes $expected entries when disableAutoDocs is $disableAutoDocs',
+  async ({ disableAutoDocs, expected }) => {
+    const values: Record<string, unknown> = {
+      stories: ['./B.stories.ts'],
+      experimental_indexers: [commonPreset.csfIndexer],
+      docs: {},
+      features: {},
+    };
+    const options = {
+      configDir: join(import.meta.dirname, '../utils/__mockdata__/src'),
+      build: { test: { disableAutoDocs } },
+      presets: { apply: async (key: string, fallback?: unknown) => values[key] ?? fallback },
+    } as unknown as Options;
+
+    const generator = await commonPreset.storyIndexGenerator(undefined as never, options);
+    const { entries } = await generator!.getIndex();
+
+    expect(Object.values(entries).map(({ type }) => type)).toEqual(expected);
+  }
+);
```

#### Recent Merged Pull Requests:
- **PR #38440** (2026-12-22): Release: Prerelease 11.2.0-alpha.1 (@github-actions[bot])
- **PR #38438** (2026-12-22): Build: Remove the Cursor cloud agent rule (@ndelangen)
- **PR #38437** (2026-12-22): Release: Preminor alpha 11.2.0-alpha.0 (@github-actions[bot])
- **PR #38435** (2026-12-22): Release: Minor 11.1.0 (@github-actions[bot])
- **PR #38433** (2026-12-22): Release: Prerelease 11.1.0-alpha.5 (@github-actions[bot])
- **PR #38432** (2026-12-22): Release: Keep the trailing newline when bumping package.json files (@ndelangen)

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

## X. Empirical Invariant Guard in index.ts

**RULE**:
When implementing operations in `code/lib/vite-plugin-storybook-nextjs/src/index.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in storybookjs/storybook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5be000be`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `code/lib/vite-plugin-storybook-nextjs/src/index.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import { vitePluginTsconfigPaths } from './plugins/tsconfig-paths/plugin.ts';
          return vitePluginTsconfigPaths(resolvedDir, loadedJSConfig.jsConfigPath);
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import tsconfigPaths from 'vite-tsconfig-paths';
          const { enforce, ...tsconfigPathConfig } = tsconfigPaths({
            root: resolvedDir,
            ...(loadedJSConfig.jsConfigPath ? { projects: [loadedJSConfig.jsConfigPath] } : {}),
          });

          return {
            ...tsconfigPathConfig,
          };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5be000be` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

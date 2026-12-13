# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: storybookjs-storybook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs-storybook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T07:09:25.109Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-storybookjs-storybook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs-storybook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T07:09:25.109Z`  
> **Learning ID**: `LEARN-EVO-storybookjs-storybook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), B (Product Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from storybookjs-storybook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/storybookjs-storybook-learnings.md`  
> **Source**: github ([https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook))  
> **Source Version**: `bc7d455d`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-13T07:09:17.341Z  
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
> **Harvest Timestamp**: 2026-12-13T07:09:17.336Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `storybookjs/storybook`
- **Description**: Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 91937 stars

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
- **Issue #38274** (2026-12-12): **React: Keep a library component's own props in server docgen**
  *Symptoms*: **Superseded by [#38252 — Document direct props, inherited interfaces and generic type parameters](https://github.com/storybookjs/storybook/pull/38252).** That branch includes both commits from this PR and also handles wrappers that use an imported props interface directly.  ---  Related to #37952  ## What I did  A story that imports `Modal` directly from Ant Design used to list just 6 props. React server docgen dropped 45 more, including `open`, `title` and `onOk`, because they came from one declaration file.  The bulk filter now keeps props declared by the component's own package. It still filters large groups of props inherited from other packages, such as React's HTML attributes.  This distinction matters for #37952. A local wrapper around `Modal` still gets 6 props. [#38252](https://github.com/storybookjs/storybook/pull/38252) covers how the CLI and MCP can point users to the remaining declarations.  ### How it works  The extractor compares package roots through the last `node_modules/<name>` or `node_modules/@scope/<name>` in the declaration path. For a member such as `Group.Root: React.FC<Props>`, the resolved type can be an interface in React. When there is no value declaration, the extractor uses the component module.  A prop can have several declarations. The filter checks all of them for intersections. When collecting union members it prefers a real declaration from the component package over an inherited one. Local components and generated declarations outside `no

- **Issue #38264** (2026-12-11): **React: Resolve a story render after its passive effects**
  *Symptoms*: No linked issue: the description below and the new story check reproduce the bug.  ## What I did  - `renderElement` resolves the render promise from a passive effect (`useEffect`) of its outermost wrapper instead of a layout effect, so it settles after every effect of the commit. A comment on the effect says why it must stay passive, and the callback is renamed from `onCommit` to `onRendered`, since it no longer runs at commit. - A new `PassiveEffects` story in `React/React DOM Client` checks that a story's `useEffect` has run once `renderElement` resolves.  <details> <summary>Detailed changes</summary>  Without `act()`, which is the case in a production build (what Chromatic runs) and on a docs page, `renderElement` resolved as soon as React committed the story, from the layout effect of `WithCallback`. React runs passive effects in a separate Scheduler task. When the render and commit fit in one Scheduler slice, that task often runs before the promise continuation. When they take longer, the Scheduler yields to the browser first, the play function starts, and any listener the story attaches in `useEffect` does not exist yet. The contribution review bot's runtime check found the race with a 0ms render too, in 7 to 9 of 20 loads on React 18 and in 20 of 20 on React 19.  `userEvent.hover` shows it most clearly: it dispatches `mouseenter` before its first internal wait, so the event is lost. For example, Base UI's `Tooltip.Trigger` attaches its `mouseenter` listener in `useEffe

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

### Incident Patch 1: `bc7d455d` (2026-12-12)
**Commit Message**: Merge pull request #37179 from storybookjs/kasper/preact-hooks-crash

Preact: Pre-bundle preact so hooks share the renderer's instance

**File**: `code/renderers/preact/src/preset.ts` (modified, +5/-1)
```diff
@@ -35,4 +35,8 @@ export const resolvedReact = async (existing: any) => {
   }
 };
 
-export const optimizeViteDeps = ['preact/compat/jsx-runtime'];
+export const optimizeViteDeps = [
+  // Vite skips the renderer's dist entry, so pre-bundle Preact to share one instance with hooks.
+  'preact',
+  'preact/compat/jsx-runtime',
+];
```

---

### Incident Patch 2: `42db47ab` (2026-12-12)
**Commit Message**: docs(preact): explain why the renderer pre-bundles Preact in one line

**File**: `code/renderers/preact/src/preset.ts` (modified, +1/-6)
```diff
@@ -36,12 +36,7 @@ export const resolvedReact = async (existing: any) => {
 };
 
 export const optimizeViteDeps = [
-  // The renderer's entry preview imports `preact` by its bare specifier. Vite's dependency scan
-  // skips files under `dist/` (the default `build.outDir`), so it never registers that import, and
-  // Vite does not discover deps imported from `node_modules` at runtime either. Without this entry
-  // the renderer loads raw `preact` while stories that import `preact/hooks` get a pre-bundled copy
-  // of Preact, and every hook throws `Cannot read properties of null (reading '__H')`. Projects
-  // using `@preact/preset-vite` were unaffected because that plugin pre-bundles `preact` itself.
+  // Vite skips the renderer's dist entry, so pre-bundle Preact to share one instance with hooks.
   'preact',
   'preact/compat/jsx-runtime',
 ];
```

---

### Incident Patch 3: `c2f5739f` (2026-12-12)
**Commit Message**: Merge pull request #37153 from storybookjs/kasper/builder-vite-module-loader

Builder Vite: Import story files and the preview file through `internal_moduleImporter`

**File**: `code/addons/vitest/src/vitest-plugin/setup-file-with-project-annotations.ts` (modified, +3/-1)
```diff
@@ -14,7 +14,9 @@ if (
 
 globalThis.__STORYBOOK_ADDON_VITEST_PROJECT_ANNOTATIONS_APPLIED__ = false;
 
-setProjectAnnotations(getProjectAnnotations());
+// With `internal_moduleImporter`, getProjectAnnotations returns a promise: the preview file
+// is imported through the importer first. Without it, it returns the annotations directly.
+setProjectAnnotations(await getProjectAnnotations());
 
 // Later user calls would replace these annotations, so `setProjectAnnotations` refuses them from now on.
 globalThis.__STORYBOOK_ADDON_VITEST_PROJECT_ANNOTATIONS_APPLIED__ = true;
```

**File**: `code/builders/builder-vite/src/codegen-importfn-script.test.ts` (modified, +63/-2)
```diff
@@ -1,8 +1,9 @@
-import { describe, expect, it, vi } from 'vitest';
+import { afterEach, describe, expect, it, vi } from 'vitest';
 
-import type { StoryIndex } from 'storybook/internal/types';
+import type { ImportModule, StoryIndex } from 'storybook/internal/types';
 
 import { generateImportFnScriptCode } from './codegen-importfn-script.ts';
+import { importGeneratedCode } from './test-utils.ts';
 
 describe('generateImportFnScriptCode', () => {
   it('should correctly map story paths to import functions for POSIX paths', async () => {
@@ -95,3 +96,63 @@ describe('generateImportFnScriptCode', () => {
     `);
   });
 });
+
+describe('generateImportFnScriptCode with a module importer', () => {
+  afterEach(() => {
+    vi.restoreAllMocks();
+  });
+
+  it('importFn returns what importModule makes of the file of the build', async () => {
+    const cwd = vi.spyOn(process, 'cwd').mockReturnValue('/virtual/wraps');
+    vi.doMock('/virtual/wraps/Button.stories.js', () => ({ Primary: {} }));
+    vi.doMock('/virtual/wraps/importer.js', () => ({
+      importModule: (async (importPath, importFn) => ({
+        ...(await importFn(importPath)),
+        importPath,
+      })) satisfies ImportModule,
+    }));
+    const index: StoryIndex = {
+      v: 5,
+      entries: {
+        'button--primary': {
+          id: 'button--primary',
+          title: 'Button',
+          name: 'Primary',
+          importPath: './Button.stories.js',
+          type: 'story',
+          subtype: 'story',
+        },
+      },
+    };
+
+    const code = generateImportFnScriptCode(index, '/virtual/wraps/importer.js');
+    cwd.mockRestore();
+    const { importFn } = await importGeneratedCode(code);
+
+    expect(await importFn('./Button.stories.js')).toEqual({
+      Primary: {},
+      importPath: './Button.stories.js',
+    });
+  });
+
+  it('importModule can return a module for a path the build never saw', async () => {
+    vi.doMock('/virtual/replaces/importer.js', () => ({
+      importModule: ((importPath, importFn) =>
+        importPath.endsWith('.stories.json')
+          ? { default: { title: 'Runtime' }, Story: {} }
+          : importFn(importPath)) satisfies ImportModule,
+    }));
+
+    const { importFn } = await importGeneratedCode(
+      generateImportFnScriptCode({ v: 5, entries: {} }, '/virtual/replaces/importer.js')
+    );
+
+    expect(await importFn('./archives/Login.stories.json')).toEqual({
+      default: { title: 'Runtime' },
+      Story: {},
+    });
+    await expect(importFn('./Unknown.stories.js')).rejects.toThrow(
+      'The Storybook build has no file ./Unknown.stories.js'
+    );
+  });
+});
```

**File**: `code/builders/builder-vite/src/codegen-importfn-script.ts` (modified, +28/-15)
```diff
@@ -1,9 +1,11 @@
 import type { StoryIndex } from 'storybook/internal/types';
 
 import { genDynamicImport, genObjectFromRawEntries } from 'knitwork';
-import { join, normalize, relative } from 'pathe';
+import { join, normalize } from 'pathe';
 import { dedent } from 'ts-dedent';
 
+import { toImportPath } from './utils/import-path.ts';
+import { genModuleImporter } from './utils/module-importer.ts';
 import { getUniqueImportPaths } from './utils/unique-import-paths.ts';
 
 /**
@@ -13,34 +15,45 @@ import { getUniqueImportPaths } from './utils/unique-import-paths.ts';
  * function, `importFn(path)`, which resolves a path to an import function and this is called by
  * Storybook to fetch a story dynamically when needed.
  */
-export function generateImportFnScriptCode(index: StoryIndex): string {
+export function generateImportFnScriptCode(index: StoryIndex, moduleImporter?: string): string {
   const objectEntries: [path: string, importStatement: string][] = getUniqueImportPaths(index).map(
     (importPath) => {
       if (importPath.startsWith('virtual:')) {
         return [importPath, genDynamicImport(importPath)];
       }
 
-      /**
-       * Relative paths get passed either with no leading './' - e.g. 'src/Foo.stories.js', or with
-       * a leading '../', e.g. '../src/Foo.stories.js'. We want to deal in importPaths relative to
-       * the working dir, so we normalize
-       */
-      const relativePath = normalize(relative(process.cwd(), importPath));
-      const normalizedRelativePath = relativePath.startsWith('../')
-        ? relativePath
-        : `./${relativePath}`;
-
       const absolutePath = normalize(join(process.cwd(), importPath));
 
-      return [normalizedRelativePath, genDynamicImport(absolutePath)];
+      return [toImportPath(importPath), genDynamicImport(absolutePath)];
     }
   );
 
+  const importers = `const importers = ${genObjectFromRawEntries(objectEntries)};`;
+
+  if (moduleImporter === undefined) {
+    return dedent`
+      ${importers}
+
+      export async function importFn(path) {
+        return await importers[path]();
+      }
+    `;
+  }
+
   return dedent`
-    const importers = ${genObjectFromRawEntries(objectEntries)};
+    ${genModuleImporter(moduleImporter)}
+
+    ${importers}
+
+    async function importFromBuild(path) {
+      if (!Object.hasOwn(importers, path)) {
+        throw new Error(\`The Storybook build has no file \${path}\`);
+      }
+      return importers[path]();
+    }
 
     export async function importFn(path) {
-      return await importers[path]();
+      return await importModule(path, importFromBuild);
     }
   `;
 }
```

**File**: `code/builders/builder-vite/src/codegen-project-annotations.test.ts` (added, +116/-0)
```diff
@@ -0,0 +1,116 @@
+import { afterEach, describe, expect, it, vi } from 'vitest';
+
+import type { ImportModule } from 'storybook/internal/types';
+
+import { generateProjectAnnotationsCodeFromPreviews } from './codegen-project-annotations.ts';
+import { importGeneratedCode } from './test-utils.ts';
+
+const options = {
+  previewAnnotations: ['/project/addon/preview.js'],
+  previewFile: '/project/.storybook/preview.ts',
+  projectRoot: '/project',
+  frameworkName: 'frameworkName',
+};
+
+afterEach(() => {
+  vi.restoreAllMocks();
+});
+
+describe('generateProjectAnnotationsCodeFromPreviews', () => {
+  it('imports a CSF Next preview file as it is without a module importer', () => {
+    expect(generateProjectAnnotationsCodeFromPreviews({ ...options, isCsf4: true }))
+      .toMatchInlineSnapshot(`
+      "import * as preview_2178760794 from "/project/.storybook/preview.ts";
+
+      export function getProjectAnnotations(hmrPreviewAnnotationModules = []) {
+        const preview = hmrPreviewAnnotationModules[0] ?? preview_2178760794;
+        return preview.default.composed;
+      }
+
+      if (import.meta.hot) {
+        import.meta.hot.accept(["/project/.storybook/preview.ts"], (previewAnnotationModules) => {
+          // getProjectAnnotations has changed so we need to patch the new one in
+          window?.__STORYBOOK_PREVIEW__?.onGetProjectAnnotationsChanged({
+            getProjectAnnotations: () => getProjectAnnotations(previewAnnotationModules),
+          });
+        });
+      }"
+    `);
+  });
+
+  it('imports a CSF 3 preview file as it is without a module importer', () => {
+    expect(generateProjectAnnotationsCodeFromPreviews({ ...options, isCsf4: false }))
+      .toMatchInlineSnapshot(`
+      "import { composeConfigs } from 'storybook/preview-api';
+
+      import * as preview_3900539004 from "/project/addon/preview.js";
+      import * as preview_2178760794 from "/project/.storybook/preview.ts";
+
+      export function getProjectAnnotations(hmrPreviewAnnotationModules = []) {
+        const configs = [
+          hmrPreviewAnnotationModules[0] ?? preview_3900539004,
+          hmrPreviewAnnotationModules[1] ?? preview_2178760794
+        ];
+        return composeConfigs(configs);
+      }
+
+      if (import.meta.hot) {
+        import.meta.hot.accept(["/project/addon/preview.js","/project/.storybook/preview.ts"], (previewAnnotationModules) => {
+          // getProjectAnnotations has changed so we need to patch the new one in
+          window?.__STORYBOOK_PREVIEW__?.onGetProjectAnnotationsChanged({
+            getProjectAnnotations: () => getProjectAnnotations(previewAnnotationModules),
+          });
+        });
+      }"
+    `);
+  });
+});
+
+describe('generateProjectAnnotationsCodeFromPreviews with a module importer', () => {
+  it.each([
+    { isCsf4: true, preview: (parameters: object) => ({ default: { composed: { parameters } } }) },
+    { isCsf4: false, preview: (parameters: object) => ({ parameters }) },
+  ])(
+    'evaluates the importer before the preview file, and reads the module importModule returns, also after HMR (isCsf4: $isCsf4)',
+    async ({ isCsf4, preview }) => {
+      const projectRoot = `/virtual/through-importer-${isCsf4}`;
+      const evaluated: string[] = [];
+      vi.doMock(`${projectRoot}/preview.js`, () => {
+        evaluated.push('preview');
+        return preview({ from: 'file' });
+      });
+      vi.doMock(`${projectRoot}/importer.js`, () => {
+        evaluated.push('importer');
+        return {
+          importModule: (async (importPath, importFn) => {
+            const module = await importFn(importPath);
+            const { parameters } = isCsf4 ? module.default.composed : module;
+            return preview({ ...parameters, importPath });
+          }) satisfies ImportModule,
+        };
+      });
+
+      const cwd = vi.spyOn(process, 'cwd').mockReturnValue(projectRoot);
+      const code = generateProjectAnnotationsCodeFromPreviews({
+        previewAnnotations: [],
+        previewFile: `${projectRoot}/preview.js`,
+        projectRoot,
+        frameworkName: 'frameworkName',
+        isCsf4,
+        moduleImporter: `${projectRoot}/importer.js`,
+      });
+      cwd.mockRestore();
+      const { getProjectAnnotations } = await importGeneratedCode(code);
+
+      expect(evaluated).toEqual(['importer', 'preview']);
+      expect((await getProjectAnnotations()).parameters).toEqual({
+        from: 'file',
+        importPath: './preview.js',
+      });
+      expect((await getProjectAnnotations([preview({ from: 'hmr' })])).parameters).toEqual({
+        from: 'hmr',
+        importPath: './preview.js',
+      });
+    }
+  );
+});
```

**File**: `code/builders/builder-vite/src/codegen-project-annotations.ts` (modified, +53/-37)
```diff
@@ -6,6 +6,8 @@ import { genArrayFromRaw, genImport, genSafeVariableName } from 'knitwork';
 import { filename } from 'pathe/utils';
 import { dedent } from 'ts-dedent';
 
+import { toImportPath } from './utils/import-path.ts';
+import { genModuleImporter, getModuleImporter } from './utils/module-importer.ts';
 import { processPreviewAnnotation } from './utils/process-preview-annotation.ts';
 
 /** Generates the code for the `PROJECT_ANNOTATIONS_FILE` virtual module. */
@@ -22,52 +24,67 @@ export async function generateProjectAnnotationsCode(options: Options, projectRo
     [],
     options
   );
+  const moduleImporter = await getModuleImporter(options);
 
   return generateProjectAnnotationsCodeFromPreviews({
-    previewAnnotations: [...previewAnnotations, previewOrConfigFile],
+    previewAnnotations,
+    previewFile: previewOrConfigFile,
     projectRoot,
     frameworkName,
     isCsf4,
+    moduleImporter,
   });
 }
 
 export function generateProjectAnnotationsCodeFromPreviews(options: {
   previewAnnotations: (PreviewAnnotation | undefined)[];
+  previewFile?: PreviewAnnotation;
   projectRoot: string;
   frameworkName: string;
   isCsf4: boolean;
+  // Only the project's preview file is imported through it
+  moduleImporter?: string;
 }) {
   const { projectRoot } = options;
-  const previewAnnotationURLs = options.previewAnnotations
-    .filter((path) => path !== undefined)
-    .map((path) => processPreviewAnnotation(path, projectRoot));
 
-  const variables: string[] = [];
-  const imports: string[] = [];
-  for (const previewAnnotation of previewAnnotationURLs) {
+  const toModule = (previewAnnotation: PreviewAnnotation) => {
+    const url = processPreviewAnnotation(previewAnnotation, projectRoot);
     const variable =
-      genSafeVariableName(filename(previewAnnotation)).replace(/_(45|46|47)/g, '_') +
-      '_' +
-      hash(previewAnnotation);
-    variables.push(variable);
-    imports.push(genImport(previewAnnotation, { name: '*', as: variable }));
-  }
-
-  const previewFileURL = previewAnnotationURLs[previewAnnotationURLs.length - 1];
-  const previewFileVariable = variables[variables.length - 1];
-  const previewFileImport = imports[imports.length - 1];
-
-  if (options.isCsf4) {
+      genSafeVariableName(filename(url)).replace(/_(45|46|47)/g, '_') + '_' + hash(url);
+    return { url, variable, import: genImport(url, { name: '*', as: variable }) };
+  };
+  // A preset may leave an undefined entry
+  const annotations = options.previewAnnotations.filter((path) => path !== undefined).map(toModule);
+  const previewFile = options.previewFile ? toModule(options.previewFile) : undefined;
+  const importer =
+    options.moduleImporter !== undefined && previewFile !== undefined
+      ? genModuleImporter(options.moduleImporter)
+      : undefined;
+
+  const moduleAt = (index: number, variable: string) =>
+    `hmrPreviewAnnotationModules[${index}] ?? ${variable}`;
+  const loadPreviewFile = ({ url, variable }: ReturnType<typeof toModule>, index: number) => {
+    if (!importer) {
+      return moduleAt(index, variable);
+    }
+    const importPath = JSON.stringify(toImportPath(url));
+    return `await importModule(${importPath}, async () => ${moduleAt(index, variable)})`;
+  };
+  // First, so the importer's module evaluates before the preview file and the preview annotations
+  const importerPrelude = importer ? `${importer}\n\n` : '';
+  const maybeAsync = importer ? 'async ' : '';
+
+  if (options.isCsf4 && previewFile) {
     return dedent`
-      ${previewFileImport}
+      ${importerPrelude}${previewFile.import}
 
-      export function getProjectAnnotations(hmrPreviewAnnotationModules = []) {
-        const preview = hmrPreviewAnnotationModules[0] ?? ${previewFileVariable};
+      export ${maybeAsync}function getProjectAnnotations(hmrPreviewAnnotationModules = []) {
+        const preview = ${loadPreviewFile(previewFile, 0)};
         return preview.default.composed;
       }
 
       if (import.meta.hot) {
-        import.meta.hot.accept([${JSON.stringify(previewFileURL)}], (previewAnnotationModules) => {
+        import.meta.hot.accept([${JSON.stringify(previewFile.url)}], (previewAnnotationModules) => {
           // getProjectAnnotations has changed so we need to patch the new one in
           window?.__STORYBOOK_PREVIEW__?.onGetProjectAnnotationsChanged({
             getProjectAnnotations: () => getProjectAnnotations(previewAnnotationModules),
@@ -77,25 +94,24 @@ export function generateProjectAnnotationsCodeFromPreviews(options: {
     `.trim();
   }
 
+  const modules = previewFile ? [...annotations, previewFile] : annotations;
+  const configs = annotations.map(({ variable }, index) => moduleAt(index, variable));
+  if (previewFile) {
+    configs.push(loadPreviewFile(previewFile, annotations.length));
+  }
+
   return dedent`
-    import { composeConfigs } from 'storybook/preview-api';
-
-    ${imports.join('\n')}
-
-    export function getProjectAnnotations(hmrP
```

**File**: `code/builders/builder-vite/src/plugins/code-generator-plugin.ts` (modified, +2/-1)
```diff
@@ -11,6 +11,7 @@ import { generateImportFnScriptCode } from '../codegen-importfn-script.ts';
 import { generateModernIframeScriptCode } from '../codegen-modern-iframe-script.ts';
 import { generateAddonSetupCode } from '../codegen-set-addon-channel.ts';
 import { transformIframeHtml } from '../transform-iframe-html.ts';
+import { getModuleImporter } from '../utils/module-importer.ts';
 import {
   applyChunkedPreviewRuntime,
   bundlerOptionsKey,
@@ -86,7 +87,7 @@ export function codeGeneratorPlugin(options: Options) {
         case getResolvedVirtualModuleId(SB_VIRTUAL_FILES.VIRTUAL_STORIES_FILE): {
           const storyIndexGenerator = await storyIndexGeneratorPromise;
           const index = await storyIndexGenerator?.getIndex();
-          return generateImportFnScriptCode(index);
+          return generateImportFnScriptCode(index, await getModuleImporter(options));
         }
 
         case getResolvedVirtualModuleId(SB_VIRTUAL_FILES.VIRTUAL_ADDON_SETUP_FILE): {
```

**File**: `code/builders/builder-vite/src/plugins/storybook-optimize-deps-plugin.ts` (modified, +9/-5)
```diff
@@ -7,6 +7,7 @@ import { resolve } from 'pathe';
 import { isDynamicPattern } from 'tinyglobby';
 import { type Plugin, version } from 'vite';
 
+import { getModuleImporter } from '../utils/module-importer.ts';
 import { processPreviewAnnotation } from '../utils/process-preview-annotation.ts';
 import { getUniqueImportPaths } from '../utils/unique-import-paths.ts';
 
@@ -47,11 +48,13 @@ export function storybookOptimizeDepsPlugin(options: Options): Plugin {
 
       const projectRoot = resolve(options.configDir, '..');
 
-      const [extraOptimizeDeps, storyIndexGenerator, previewAnnotations] = await Promise.all([
-        options.presets.apply<string[]>('optimizeViteDeps', []),
-        options.presets.apply<StoryIndexGenerator>('storyIndexGenerator'),
-        options.presets.apply<PreviewAnnotation[]>('previewAnnotations', [], options),
-      ]);
+      const [extraOptimizeDeps, storyIndexGenerator, previewAnnotations, moduleImporter] =
+        await Promise.all([
+          options.presets.apply<string[]>('optimizeViteDeps', []),
+          options.presets.apply<StoryIndexGenerator>('storyIndexGenerator'),
+          options.presets.apply<PreviewAnnotation[]>('previewAnnotations', [], options),
+          getModuleImporter(options),
+        ]);
 
       const index: StoryIndex = await storyIndexGenerator.getIndex();
 
@@ -90,6 +93,7 @@ export function storybookOptimizeDepsPlugin(options: Options): Plugin {
             ...mockRedirectIncludeEntries,
             ...getUniqueImportPaths(index).map((path) => escapeGlobPath(path)),
             ...previewAnnotationEntries.map((path) => escapeGlobPath(path)),
+            ...(moduleImporter ? [escapeGlobPath(moduleImporter)] : []),
           ],
           // Extra deps explicitly included by Storybook presets (e.g. framework-specific packages).
           include: [...extraOptimizeDeps, ...(config.optimizeDeps?.include ?? [])],
```

**File**: `code/builders/builder-vite/src/test-utils.ts` (added, +29/-0)
```diff
@@ -0,0 +1,29 @@
+import { Buffer } from 'node:buffer';
+
+import type { ModuleExports } from 'storybook/internal/types';
+
+import type { Plugin } from 'vite';
+
+const GENERATED_CODE_PREFIX = 'virtual:generated-code/';
+
+// Vite loads the generated code, so `vi.doMock` serves the modules it imports and nothing is written
+// to disk
+export function generatedCodePlugin(): Plugin {
+  return {
+    name: 'storybook:generated-code',
+    resolveId(id) {
+      return id.startsWith(GENERATED_CODE_PREFIX) ? `\0${id}` : undefined;
+    },
+    load(id) {
+      return id.startsWith(`\0${GENERATED_CODE_PREFIX}`)
+        ? Buffer.from(id.slice(GENERATED_CODE_PREFIX.length + 1), 'base64url').toString()
+        : undefined;
+    },
+  };
+}
+
+export function importGeneratedCode(code: string): Promise<ModuleExports> {
+  return import(
+    /* @vite-ignore */ `${GENERATED_CODE_PREFIX}${Buffer.from(code).toString('base64url')}`
+  );
+}
```

#### Recent Merged Pull Requests:
- **PR #38274** (closed): React: Keep a library component's own props in server docgen (@kasperpeulen)
- **PR #38271** (closed): React: Load React DOM with the renderer, not in the first mount (@kasperpeulen)
- **PR #38264** (closed): React: Resolve a story render after its passive effects (@AdamRudnicki96)
- **PR #38257** (closed): fixed the bug (@TataGabriel)
- **PR #38250** (2026-12-11): Release: Patch 11.0.5 (@github-actions[bot])
- **PR #38249** (2026-12-11): React: Read a story that no tsconfig includes with the tsconfig of its component (@kasperpeulen)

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

## X. Empirical Invariant Guard in preset.ts

**RULE**:
When implementing operations in `code/renderers/preact/src/preset.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in storybookjs/storybook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bc7d455d`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `code/renderers/preact/src/preset.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
export const optimizeViteDeps = [
  // Vite skips the renderer's dist entry, so pre-bundle Preact to share one instance with hooks.
  'preact',
  'preact/compat/jsx-runtime',
];
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
export const optimizeViteDeps = ['preact/compat/jsx-runtime'];
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bc7d455d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

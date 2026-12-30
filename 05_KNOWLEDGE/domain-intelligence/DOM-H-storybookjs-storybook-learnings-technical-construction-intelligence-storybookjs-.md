# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: storybookjs-storybook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs-storybook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T14:47:58.274Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-storybookjs-storybook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs-storybook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T14:47:58.274Z`  
> **Learning ID**: `LEARN-EVO-storybookjs-storybook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from storybookjs-storybook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/storybookjs-storybook-learnings.md`  
> **Source**: github ([https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook))  
> **Source Version**: `dbfc7139`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T14:42:48.282Z  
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
> **Harvest Timestamp**: 2026-12-30T14:42:48.069Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `storybookjs/storybook`
- **Description**: Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 92112 stars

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
- **Issue #38555** (2026-12-29): **CLI: Scan vitest.workspace.* files in vitest-setup-file automigration**
  *Symptoms*: Closes #37351  ## What I did  - Included `vitest.workspace.{js,ts,mjs,cjs,mts,cts}` in `CONFIG_FILE_PATTERNS` in `code/lib/cli-storybook/src/automigrate/fixes/vitest-setup-file.ts` so projects configuring `@storybook/addon-vitest/vitest-plugin` via a Vitest workspace file are detected and migrated. - Added unit tests in `code/lib/cli-storybook/src/automigrate/fixes/vitest-setup-file.test.ts` covering both plain array exports and `defineWorkspace([...])` in `vitest.workspace.ts`.  <details> <summary>Detailed changes</summary>  `vitest-setup-file` previously only searched for `vitest.config.*` and `vite.config.*`. When a project registered `storybookTest` and `setupFiles` in `vitest.workspace.ts` without `@storybook/addon-vitest` listed in `.storybook/main`, `check()` saw neither a matching config file nor the addon and returned `null`, leaving `setProjectAnnotations(...)` in `.storybook/vitest.setup.ts`.  Because `extractSetupFileEntries` and `removeSetupFileEntries` already inspect each object in a top-level workspace array as an independent config object, adding `vitest.workspace.{js,ts,mjs,cjs,mts,cts}` to `CONFIG_FILE_PATTERNS` allows both `check()` and `run()` to detect the plugin, clean up `.storybook/vitest.setup.ts`, and drop the `setupFiles` entry from `vitest.workspace.*`.  </details>  ## Checklist for Contributors  ### Testing  #### The changes in this PR are covered in the following automated tests:  - [ ] stories - [x] unit tests - [ ] integration tests - [ ] end-

- **Issue #38539** (2026-12-29): **Addon-Docs: Keep docs pages mounted when globals change**
  *Symptoms*: Closes #37105  <!-- If your PR is related to an issue, provide the number(s) above; if it resolves multiple issues, be sure to break them up (e.g. "closes #1000, closes #1001"). -->  <!--  Thank you for contributing to Storybook! Please submit all PRs to the `next` branch unless they are specific to the current release. Storybook maintainers cherry-pick bug and documentation fixes into the `main` branch as part of the release process, so you shouldn't need to worry about this. For additional guidance: https://github.com/storybookjs/storybook/blob/next/docs/contribute/index.mdx  -->  ## What I did  - Stop remounting the docs tree on every docs render, so a toolbar global change no longer tears down inline stories. - Recover the docs error boundary after a render error without giving it a new React key. - Reset the docs heading slugger on each `DocsContainer` render, so heading anchors stay the same when the page re-renders.  <details> <summary>Detailed changes</summary>  `DocsRenderer` wrapped the docs page in an `ErrorBoundary` keyed with `Math.random()`. Every `render()` therefore remounted the whole MDX tree. That is what made docs pages flicker when a global changed (#37105).  This PR keeps the error boundary mounted. After it catches an error, the next render bumps `resetKey`, and `getDerivedStateFromProps` clears `hasError`. A globals re-render reuses the same `DocsContext` instance, so the docs page stays mounted and inline stories keep their state. When another docs pa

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

### Incident Patch 1: `fd2f0da5` (2026-12-29)
**Commit Message**: fix(addon-docs): keep the selected option of a mapped control

Controls got mapped values after a globals change. A different inline story now also gets its own element, so the last one's cleanup can't blank it.

**File**: `code/addons/docs/src/DocsRenderer.test.tsx` (modified, +35/-1)
```diff
@@ -4,12 +4,18 @@ import { afterEach, describe, expect, it, vi } from 'vitest';
 import React from 'react';
 
 import { Channel } from 'storybook/internal/channels';
-import type { DocsContextProps, Parameters, Renderer } from 'storybook/internal/types';
+import type {
+  DocsContextProps,
+  Parameters,
+  PreparedStory,
+  Renderer,
+} from 'storybook/internal/types';
 
 import { DocsRenderer } from './DocsRenderer.tsx';
 import { DocsContainer } from './blocks/blocks/DocsContainer.tsx';
 import { Heading } from './blocks/blocks/Heading.tsx';
 import { Subheading } from './blocks/blocks/Subheading.tsx';
+import { Story } from './blocks/components/Story.tsx';
 
 // Minimal stand-in for `DocsContainer`, which needs a full docs context the tests do not have.
 const TestContainer = ({ children }: React.PropsWithChildren) => <>{children}</>;
@@ -198,4 +204,32 @@ describe('DocsRenderer', () => {
     heading = 'Hola';
     expect(await renderToc()).toEqual(['#hola']);
   });
+
+  it('renders another story into a new element', async () => {
+    let id = 'button--one';
+    const elements: HTMLElement[] = [];
+    const renderStoryToElement = (_story: unknown, element: HTMLElement) => {
+      elements.push(element);
+      return async () => {};
+    };
+    const { renderer, element } = setup();
+    const context = createContext();
+    const page = docsParameter(() => (
+      <Story
+        story={{ id, parameters: {} } as PreparedStory}
+        inline
+        primary={false}
+        autoplay={false}
+        forceInitialArgs={false}
+        renderStoryToElement={renderStoryToElement}
+      />
+    ));
+
+    await renderer.render(context, page, element);
+    id = 'button--two';
+    await renderer.render(context, page, element);
+
+    await vi.waitFor(() => expect(elements).toHaveLength(2));
+    expect(elements[1]).not.toBe(elements[0]);
+  });
 });
```

**File**: `code/addons/docs/src/blocks/blocks/useArgs.ts` (modified, +2/-2)
```diff
@@ -38,8 +38,8 @@ export const useArgsIfDefined = (
     return () => context.channel.off(STORY_ARGS_UPDATED, onArgsUpdated);
   }, [storyId, context.channel]);
   useEffect(() => {
-    // Args with an `if` on a global come and go with it.
-    const onGlobalsUpdated = () => story && setArgs(context.getStoryContext(story).args);
+    // An arg with an `if` on a global can be missing from the first args.
+    const onGlobalsUpdated = () => story && setArgs(context.getStoryContext(story).unmappedArgs);
     context.channel.on(GLOBALS_UPDATED, onGlobalsUpdated);
     return () => context.channel.off(GLOBALS_UPDATED, onGlobalsUpdated);
   }, [story, context]);
```

**File**: `code/addons/docs/src/blocks/blocks/useGlobals.test.ts` (modified, +4/-4)
```diff
@@ -12,7 +12,7 @@ import { useGlobals } from './useGlobals.ts';
 const story = { id: 'button--primary' } as PreparedStory;
 
 const setup = () => {
-  const storyContext = { args: {}, globals: { locale: 'en', theme: 'dark' } };
+  const storyContext = { args: {}, unmappedArgs: {}, globals: { locale: 'en', theme: 'dark' } };
   const context = {
     channel: new Channel({}),
     getStoryContext: () => storyContext,
@@ -35,13 +35,13 @@ describe('when globals change', () => {
     expect(result.current).toEqual([{ locale: 'es', theme: 'dark' }]);
   });
 
-  it('useArgs includes an arg that a global makes available', () => {
+  it('useArgs includes the option of an arg that a global makes available', () => {
     const { context, updateGlobals } = setup();
     const { result } = renderHook(() => useArgs(story, context));
     expect(result.current[0]).toEqual({});
 
-    updateGlobals({ args: { greeting: 'Hola' } });
+    updateGlobals({ args: { icon: { mapped: true } }, unmappedArgs: { icon: 'ArrowRight' } });
 
-    expect(result.current[0]).toEqual({ greeting: 'Hola' });
+    expect(result.current[0]).toEqual({ icon: 'ArrowRight' });
   });
 });
```

**File**: `code/addons/docs/src/blocks/components/Story.tsx` (modified, +2/-1)
```diff
@@ -142,7 +142,8 @@ const Story: FunctionComponent<StoryProps> = (props) => {
   return (
     <div id={storyBlockIdFromId(props)} className="sb-story sb-unstyled" data-story-block="true">
       {inline ? (
-        <InlineStory {...(props as InlineStoryProps)} />
+        // Another story needs its own element, because the last one may still be cleaning up.
+        <InlineStory key={story.id} {...(props as InlineStoryProps)} />
       ) : (
         <IFrameStory {...(props as IFrameStoryProps)} />
       )}
```

---

### Incident Patch 2: `465cd1eb` (2026-12-29)
**Commit Message**: fix(core): remount once for overlapping globals changes

A second change during a story's cleanup started its loaders again. Effects without dependencies also no longer run twice when a renderer calls the story twice.

**File**: `code/core/src/preview-api/modules/addons/hooks.ts` (modified, +2/-0)
```diff
@@ -198,6 +198,8 @@ export const applyHooks =
       hooks.mountedDecorators = new Set([storyFn, ...decorators]);
       hooks.currentContext = context;
       hooks.hasUpdates = false;
+      // A renderer can call the story more than once before its effects run.
+      hooks.currentEffects = [];
       let result = decorated(context);
       numberOfRenders = 1;
       while (hooks.hasUpdates) {
```

**File**: `code/core/src/preview-api/modules/preview-web/PreviewWeb.test.ts` (modified, +21/-0)
```diff
@@ -1049,6 +1049,27 @@ describe('PreviewWeb', () => {
         expect(played).toHaveBeenCalledOnce();
       });
 
+      it('remounts once for changes while the story is cleaned up', async () => {
+        const [gate, openGate] = createGate();
+        const { played } = await renderPlayingStory(() => {}, {
+          beforeEach: async () => () => gate,
+        });
+        await wait(20);
+        emitter.emit(UPDATE_GLOBALS, { globals: { a: 'd' } });
+        emitter.emit(UPDATE_GLOBALS, { globals: { a: 'e' } });
+        openGate();
+        await wait(100);
+
+        expect(componentOneExports.default.loaders[0]).toHaveBeenCalledTimes(2);
+        expect(played).toHaveBeenCalledTimes(2);
+        expect(projectAnnotations.renderToCanvas).toHaveBeenLastCalledWith(
+          expect.objectContaining({
+            storyContext: expect.objectContaining({ globals: expect.objectContaining({ a: 'e' }) }),
+          }),
+          'story-element'
+        );
+      });
+
       it('remounts for a change after a running play function was replaced', async () => {
         const [playGate, openPlayGate] = createGate();
         const [loadGate, openLoadGate] = createGate();
```

**File**: `code/core/src/preview-api/modules/preview-web/render/StoryRender.ts` (modified, +4/-0)
```diff
@@ -477,6 +477,10 @@ export class StoryRender<TRenderer extends Renderer> implements Render<TRenderer
   // Remounting a pending render can reload the page, and a play function that causes the update
   // would restart itself.
   async remountAfterUpdate() {
+    // Whatever waits for this teardown renders with the latest globals.
+    if (this.teardownPromise) {
+      return;
+    }
     const isDocs = this.viewMode === 'docs';
     const isPlaying = this.playSignal && !this.playSignal.aborted;
     if (isPlaying && !isDocs) {
```

**File**: `code/core/src/preview-api/modules/store/hooks.test.ts` (modified, +12/-0)
```diff
@@ -98,6 +98,18 @@ describe('Preview hooks', () => {
       ]);
       expect(effect).toHaveBeenCalledTimes(1);
     });
+    it('triggers the effect once if the renderer calls the story twice', () => {
+      const effect = vi.fn();
+      const storyFn = () => {
+        useEffect(effect);
+      };
+      const on = vi.spyOn(mockChannel, 'on').mockImplementation(() => {});
+      run(storyFn, [], { id: 'story' });
+      run(storyFn, [], { id: 'story' });
+      on.mockRestore();
+      hooks.renderListener('story');
+      expect(effect).toHaveBeenCalledTimes(1);
+    });
     it('retriggers the effect if no deps array is provided', () => {
       const effect = vi.fn();
       const storyFn = () => {
```

---

### Incident Patch 3: `fc0b6d64` (2026-12-29)
**Commit Message**: fix(react): let a story recover from a render error on a re-render

The error boundary kept its error until the story was remounted, so a story that crashed for one global value stayed broken after switching back.

**File**: `code/renderers/react/src/renderToCanvas.test.tsx` (modified, +21/-0)
```diff
@@ -147,6 +147,27 @@ describe('renderToCanvas', () => {
     expect(showMain).toHaveBeenCalledOnce();
   });
 
+  it('recovers from a render error on a re-render without remount', async () => {
+    const showMain = vi.fn();
+    const showException = vi.fn();
+    const Broken: FC = () => {
+      throw new Error('boom');
+    };
+
+    teardown = await renderToCanvas(
+      makeRenderContext(Broken, { showMain, showException }),
+      canvasElement
+    );
+    expect(showException).toHaveBeenCalledOnce();
+
+    teardown = await renderToCanvas(
+      makeRenderContext(() => <div>fixed</div>, { showMain, showException, forceRemount: false }),
+      canvasElement
+    );
+    expect(canvasElement.textContent).toBe('fixed');
+    expect(showMain).toHaveBeenCalledOnce();
+  });
+
   describe('portable stories', () => {
     // Portable stories render without the keyed ErrorBoundary, so a full unmount is what
     // guarantees per-run isolation: reconciling in place would leak component state from one
```

**File**: `code/renderers/react/src/renderToCanvas.tsx` (modified, +10/-3)
```diff
@@ -46,10 +46,13 @@ const Wrapper = FRAMEWORK_OPTIONS?.strictMode ? StrictMode : Fragment;
 const actQueue: (() => Promise<void>)[] = [];
 let isActing = false;
 
-// Tracks how many times each canvas element was force-remounted, so the story subtree below
+// Tracks how many times each canvas element was force-remounted or crashed, so the story subtree below
 // can be given a fresh key per remount (see the forceRemount comment in renderToCanvas).
 const remountCounts = new WeakMap<ReactRenderer['canvasElement'], number>();
 
+const renewStoryKey = (canvasElement: ReactRenderer['canvasElement']) =>
+  remountCounts.set(canvasElement, (remountCounts.get(canvasElement) ?? 0) + 1);
+
 const processActQueue = async () => {
   if (isActing || actQueue.length === 0) {
     return;
@@ -91,7 +94,7 @@ export async function renderToCanvas(
       // still the way to guarantee fresh component instances.
       unmountElement(canvasElement);
     } else {
-      remountCounts.set(canvasElement, (remountCounts.get(canvasElement) ?? 0) + 1);
+      renewStoryKey(canvasElement);
     }
   }
 
@@ -101,7 +104,11 @@ export async function renderToCanvas(
     <ErrorBoundary
       key={`${storyContext.id}-${remountCounts.get(canvasElement) ?? 0}`}
       showMain={showMain}
-      showException={showException}
+      showException={(err) => {
+        // An ErrorBoundary that caught an error renders nothing until it is replaced.
+        renewStoryKey(canvasElement);
+        showException(err);
+      }}
     >
       <Story {...storyContext} />
     </ErrorBoundary>
```

#### Recent Merged Pull Requests:
- **PR #38555** (closed): CLI: Scan vitest.workspace.* files in vitest-setup-file automigration (@SankalpPandey-56)
- **PR #38539** (closed): Addon-Docs: Keep docs pages mounted when globals change (@bartschriever)
- **PR #38534** (closed): Docs: Clarify `registerService` idempotency in architecture guideline (@MicroMilo)
- **PR #38530** (closed): Docs: Align handle-pr-comments commit rule with pr skill (@MicroMilo)
- **PR #38521** (2026-12-28): Docs: Correct the project requirements for Storybook 11 (@ndelangen)
- **PR #38520** (2026-12-28): Docs: Clarify CsfObject.getValue diagnostics behavior in architecture guideline (@MicroMilo)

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

## X. addon-docs): keep the selected option of a mapped control

**RULE**:
When implementing operations in `code/addons/docs/src/DocsRenderer.test.tsx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in storybookjs/storybook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fd2f0da5`: addon-docs): keep the selected option of a mapped control. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `code/addons/docs/src/DocsRenderer.test.tsx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import type {
  DocsContextProps,
  Parameters,
  PreparedStory,
  Renderer,
} from 'storybook/internal/types';
import { Story } from './blocks/components/Story.tsx';

  it('renders another story into a new element', async () => {
    let id = 'button--one';
    const elements: HTMLElement[] = [];
    const renderStoryToElement = (_story: unknown, element: HTMLElement) => {
      elements.push(element);
      return async () => {};
    };
    const { renderer, element } = setup();
    const context = createContext();
    const page = docsParameter(() => (
      <Story
        story={{ id, parameters: {} } as PreparedStory}
        inline
        primary={false}
        autoplay={false}
        forceInitialArgs={false}
        renderStoryToElement={renderStoryToElement}
      />
    ));

    await renderer.render(context, page, element);
    id = 'button--two';
    await renderer.render(context, page, element);

    await vi.waitFor(() => expect(elements).toHaveLength(2));
    expect(elements[1]).not.toBe(elements[0]);
  });
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import type { DocsContextProps, Parameters, Renderer } from 'storybook/internal/types';
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fd2f0da5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

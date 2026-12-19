# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: storybookjs-storybook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs-storybook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T21:47:04.873Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-storybookjs-storybook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs-storybook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T21:47:04.873Z`  
> **Learning ID**: `LEARN-EVO-storybookjs-storybook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), C (Market & Business Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 92%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from storybookjs-storybook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/storybookjs-storybook-learnings.md`  
> **Source**: github ([https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook))  
> **Source Version**: `3318858d`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-19T21:46:11.657Z  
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
> **Harvest Timestamp**: 2026-12-19T21:46:11.652Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `storybookjs/storybook`
- **Description**: Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 92005 stars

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
- **Issue #38377** (2026-12-18): **Telemetry: Report the framework when the main config cannot load**
  *Symptoms*: Closes SB-2773  ## What I did  - Add `getFrameworkInfoFromSource` to read the framework name from the main config AST when `loadMainConfig` fails. - Spread `getFrameworkInfoFromSource` into `computeStorybookMetadata` when `mainConfig` is unavailable. - Extract `getFrameworkPackageInfo` from `getStorybookInfo` to resolve framework, renderer, and builder from built-in registries without installed dependencies. - Update `getFrameworkPackageName` to accept `Pick<StorybookConfigRaw, 'framework'> | undefined`. - Add 30 unit tests covering `defineMain` configs for all registered frameworks, missing or invalid configs, and `ERR_MODULE_NOT_FOUND` metadata fallbacks.  <details> <summary>Detailed changes</summary>  ### Problem  Since commit `ef1a365bed3`, `storybook init` writes a main config with a runtime `defineMain` import (for example, `import { defineMain } from '@storybook/sveltekit/node'`). Tools such as `sv create ... --add storybook` run `create-storybook@latest --skip-install --no-dev` and install packages afterwards. When telemetry runs `loadMainConfig`, Node throws `ERR_MODULE_NOT_FOUND`. `getStorybookMetadata` catches the error and sends the `init` event without `framework`, `renderer`, or `builder`.  ### Approach  Telemetry now falls back to a static AST read of the main config when `loadMainConfig` fails. Passing the framework from `create-storybook` into telemetry was rejected because it fixes only the `init` event and adds a new data channel between packages. A static 

- **Issue #38356** (2026-12-17): **Docgen: Extract the components of a build in one call, and follow the tsconfig's customConditions**
  *Symptoms*: Closes #38333  Supersedes #38334 by @binhpv, whose commits and tests are part of this branch.  > **Direction (2-PR stack): fast builds and a much faster, lighter dev server** > > Server docgen currently extracts one component at a time and keeps a live TypeScript program pinned in memory (~430 MB–1+ GB on large repos). Both slow `storybook build` (#38333) and heavy `storybook dev` memory/latency come from the same root cause: no layer can ask for a set of components in one call. > > 1. **This PR (#38356 — foundation + `11.0.x` build fix):** Makes **a list of components** the unit of docgen across every layer (providers, worker, extraction service, renderers) and adds an explicit `ctx.isStaticBuild` flag on `LoadCtx` / `CommandCtx`. Fixes the quadratic `storybook build` slowdown and `customConditions` resolution immediately, with byte-for-byte identical output. > 2. **Stacked follow-up (#38365 — faster, low-memory `storybook dev`):** Builds directly on this list API to cache extracted payloads (~10–25 MB) server-side, background-sweep the active `tsconfig` in one batch pass while TypeScript is warm, check freshness against disk, and **terminate the worker process** — cutting steady-state Chromatic dev memory by **44–53%** (and **80–85%** on synthetic large repos).  ## What I did  This PR makes the list the unit of docgen so a caller that wants several components asks for them in one call, and providers do their shared work once:  - **Providers take a list:** `DocgenProvider` a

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

### Incident Patch 1: `5c97520f` (2026-12-18)
**Commit Message**: Build: Deduplicate TypeScript 7 in the lockfile, now that 7.1.2 satisfies ^7.0.2

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `yarn.lock` (modified, +1/-212)
```diff
@@ -10465,13 +10465,6 @@ __metadata:
   languageName: node
   linkType: hard
 
-"@typescript/typescript-aix-ppc64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-aix-ppc64@npm:7.0.2"
-  conditions: os=aix & cpu=ppc64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-aix-ppc64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-aix-ppc64@npm:7.1.2"
@@ -10486,265 +10479,132 @@ __metadata:
   languageName: node
   linkType: hard
 
-"@typescript/typescript-darwin-arm64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-darwin-arm64@npm:7.0.2"
-  conditions: os=darwin & cpu=arm64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-darwin-arm64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-darwin-arm64@npm:7.1.2"
   conditions: os=darwin & cpu=arm64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-darwin-x64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-darwin-x64@npm:7.0.2"
-  conditions: os=darwin & cpu=x64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-darwin-x64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-darwin-x64@npm:7.1.2"
   conditions: os=darwin & cpu=x64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-freebsd-arm64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-freebsd-arm64@npm:7.0.2"
-  conditions: os=freebsd & cpu=arm64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-freebsd-arm64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-freebsd-arm64@npm:7.1.2"
   conditions: os=freebsd & cpu=arm64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-freebsd-x64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-freebsd-x64@npm:7.0.2"
-  conditions: os=freebsd & cpu=x64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-freebsd-x64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-freebsd-x64@npm:7.1.2"
   conditions: os=freebsd & cpu=x64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-arm64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-arm64@npm:7.0.2"
-  conditions: os=linux & cpu=arm64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-arm64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-arm64@npm:7.1.2"
   conditions: os=linux & cpu=arm64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-arm@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-arm@npm:7.0.2"
-  conditions: os=linux & cpu=arm
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-arm@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-arm@npm:7.1.2"
   conditions: os=linux & cpu=arm
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-loong64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-loong64@npm:7.0.2"
-  conditions: os=linux & cpu=loong64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-loong64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-loong64@npm:7.1.2"
   conditions: os=linux & cpu=loong64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-mips64el@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-mips64el@npm:7.0.2"
-  conditions: os=linux & cpu=mips64el
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-mips64el@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-mips64el@npm:7.1.2"
   conditions: os=linux & cpu=mips64el
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-ppc64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-ppc64@npm:7.0.2"
-  conditions: os=linux & cpu=ppc64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-ppc64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-ppc64@npm:7.1.2"
   conditions: os=linux & cpu=ppc64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-riscv64@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-riscv64@npm:7.0.2"
-  conditions: os=linux & cpu=riscv64
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-riscv64@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-riscv64@npm:7.1.2"
   conditions: os=linux & cpu=riscv64
   languageName: node
   linkType: hard
 
-"@typescript/typescript-linux-s390x@npm:7.0.2":
-  version: 7.0.2
-  resolution: "@typescript/typescript-linux-s390x@npm:7.0.2"
-  conditions: os=linux & cpu=s390x
-  languageName: node
-  linkType: hard
-
 "@typescript/typescript-linux-s390x@npm:7.1.2":
   version: 7.1.2
   resolution: "@typescript/typescript-linux-s390x@npm:7.
```

---

### Incident Patch 2: `e41872f7` (2026-12-17)
**Commit Message**: Svelte: Fix TypeScript 7.1 defaults, lazy tsconfig refresh, and mapper warning

- Remove runtime typescript compiler API usage in api-description.ts so defaults containing // (such as URLs) do not crash on TypeScript 7.1, and print bigint literal defaults with typeToString instead of JSON.stringify.
- Re-read NativeProject command lines lazily on demand instead of spawning tsc --showConfig on every created/deleted file event.
- Fall back to a fresh snapshot in NativeProject.refreshImports so newly created .svelte imports resolve without a file watcher.
- Warn once per tsconfig when SvelteContentMapperMissingError occurs and align docs/configure/integration/typescript.mdx with that behavior.
- Fix the unused-component test assertion for the TS 6 compiler API and scope the 4,500-file buffer test to the native API.

**File**: `code/lib/component-meta-typescript/src/native/native-project.ts` (modified, +71/-23)
```diff
@@ -39,6 +39,8 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
   private fileMtimes = new Map<string, number | undefined>();
   private readonly refusedImports = new Set<string>();
   private readonly createdAt = Date.now();
+  private commandLineStale = false;
+  private readonly deletedRoots = new Set<string>();
   protected disposed = false;
 
   constructor(
@@ -60,6 +62,7 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
   }
 
   getCommandLine(): NativeCommandLine {
+    this.syncCommandLine();
     return this.commandLine;
   }
 
@@ -68,6 +71,7 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
   }
 
   getSourceFilePaths(): string[] {
+    this.syncCommandLine();
     return filterSourceFilePaths(this.project.program.getSourceFileNames());
   }
 
@@ -85,6 +89,7 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
   }
 
   ensureFiles(fileNames: string[]): void {
+    this.syncCommandLine();
     const missing = fileNames.filter(
       (fileName) => !this.rootFiles.has(fileName) && !this.hasSourceFile(fileName)
     );
@@ -161,10 +166,12 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
           getTypeChecker: () => this.getChecker(),
         }),
         ensureFresh: (fileNames) => this.ensureFresh(fileNames),
-        // Without a snapshot, the resolver reads the disk as it is now, including files created since.
+        // Without a snapshot, the resolver reads the disk as it is now, including files created
+        // since; a content mapper's extensions exist only on a snapshot of its configured project.
         resolve: (specifier, file) =>
           this.getModuleResolver().resolveModuleName(specifier.text, dirname(file.fileName))
-            .resolvedModule?.resolvedFileName,
+            .resolvedModule?.resolvedFileName ??
+          this.resolveWithFreshSnapshot(specifier.text, dirname(file.fileName)),
         retry: (_, found) =>
           this.onFilesChanged(found.map((filePath) => ({ filePath, type: 'created' }))),
         refused: this.refusedImports,
@@ -186,6 +193,17 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
     }).resolvedModule?.resolvedFileName;
   }
 
+  private resolveWithFreshSnapshot(importId: string, containingDir: string): string | undefined {
+    const fresh = this.snapshot.update({ fileNotifications: {} });
+    try {
+      return this.getModuleResolver().resolveModuleName(importId, containingDir, undefined, {
+        snapshot: fresh,
+      }).resolvedModule?.resolvedFileName;
+    } finally {
+      fresh.dispose();
+    }
+  }
+
   private applyFileChanges(changes: FileChange[]): boolean {
     const byType = (type: FileChange['type']) =>
       changes.filter((change) => change.type === type).map((change) => change.filePath);
@@ -194,49 +212,79 @@ export abstract class NativeProject implements ComponentMetaProjectBase {
     const changed = byType('changed');
     const known = changes.some((change) => this.hasSourceFile(change.filePath));
 
-    let commandLine = this.commandLine;
-    let rootFiles = this.rootFiles;
-    if ((created.length > 0 || deleted.length > 0) && this.getCommandLineFn) {
-      commandLine = this.getCommandLineFn();
-      rootFiles = new Set([
-        ...this.rootFiles,
-        ...(commandLine.rootFileNames ?? commandLine.fileNames),
-      ]);
-      for (const fileName of deleted) {
-        rootFiles.delete(fileName);
+    const rootFiles = new Set(this.rootFiles);
+    let rootsChanged = false;
+    for (const fileName of deleted) {
+      this.deletedRoots.add(fileName);
+      if (rootFiles.delete(fileName)) {
+        rootsChanged = true;
       }
     }
-    const rootsChanged =
-      rootFiles.size !== this.rootFiles.size ||
-      [...rootFiles].some((fileName) => !this.rootFiles.has(fileName));
+    for (const fileName of created) {
+      this.deletedRoots.delete(fileName);
+    }
+    if ((created.length > 0 || deleted.length > 0) && this.getCommandLineFn) {
+      this.commandLineStale = true;
+    }
 
     const reachesProgram = known || rootsChanged || created.length > 0;
     if (reachesProgram) {
-      const changes: CreateSnapshotParams = {
+      const snapshotChanges: CreateSnapshotParams = {
         fileNotifications: { changed, created, deleted },
         ensurePrograms: true,
       };
       this.replaceSnapshot(
         this.snapshot.update(
-          rootsChanged ? this.programSource.retarget(rootFiles, commandLine, changes) : changes
+          rootsChanged
+            ? this.programSource.retarget(rootFiles, this.commandLine, snapshotChanges)
+            : snapshotChanges
         )
       );
+      if (rootsChanged) {
+        this.rootFiles = rootFiles;
+      }
       for (const fileName of [...changed, ...created]) {
         this.fileMtimes.set(fileName, modifiedTime(fileName));
       }
       for (const fileName o
```

**File**: `code/lib/component-meta-typescript/src/native/native-typescript.test.ts` (modified, +37/-1)
```diff
@@ -1,4 +1,4 @@
-import { afterEach, beforeAll, beforeEach, describe, expect, it } from 'vitest';
+import { afterEach, beforeAll, beforeEach, describe, expect, it, vi } from 'vitest';
 
 import ts from 'typescript';
 
@@ -8,6 +8,7 @@ import {
   createCompilerDocgenTypeScript,
 } from '../docgen-typescript.ts';
 import { loadTestNativeTypeScriptModules } from '../testing.ts';
+import { type NativeCommandLine, NativeProject } from './native-project.ts';
 import { type NativeTypeScriptModules, createNativeDocgenTypeScript } from './native-typescript.ts';
 
 const MEMBERS = [
@@ -221,3 +222,38 @@ describe.each([
     });
   });
 });
+
+class TestNativeProject extends NativeProject {}
+
+describe('NativeProject', () => {
+  it('re-reads its command line once on demand after a burst of file creation and deletion events', () => {
+    const api = new modules.sync.API({ cwd: process.cwd() });
+    apis.push(api);
+    const typescript = createNativeDocgenTypeScript(modules, api);
+    const initial: NativeCommandLine = { fileNames: [], options: {} };
+    const refreshed: NativeCommandLine = { fileNames: ['/project/src/New.ts'], options: {} };
+    const getCommandLine = vi.fn(() => refreshed);
+    const project = new TestNativeProject(
+      api,
+      typescript,
+      initial,
+      '/project/tsconfig.json',
+      getCommandLine
+    );
+
+    try {
+      for (let index = 0; index < 10; index++) {
+        project.onFilesChanged([{ filePath: `/project/tmp-${index}.txt`, type: 'created' }]);
+      }
+      project.onFilesChanged([{ filePath: '/project/tmp-0.txt', type: 'deleted' }]);
+
+      expect(getCommandLine).not.toHaveBeenCalled();
+      expect(project.getCommandLine()).toBe(refreshed);
+      expect(getCommandLine).toHaveBeenCalledTimes(1);
+      expect(project.getCommandLine()).toBe(refreshed);
+      expect(getCommandLine).toHaveBeenCalledTimes(1);
+    } finally {
+      project.dispose();
+    }
+  });
+});
```

**File**: `code/renderers/svelte/src/docgen/component-docgen/api-description/api-description.test.ts` (modified, +28/-0)
```diff
@@ -138,6 +138,34 @@ describe('buildApiDescription', () => {
     expect(result).toContain("sizes?: string[] = [ 'sm', 'https://x', ]; // bind:sizes={...}");
   });
 
+  it('keeps URLs and block comments inside defaults intact', () => {
+    const result = buildApiDescription(
+      'Link',
+      docgen({
+        props: [
+          prop({
+            name: 'href',
+            typeText: 'string | undefined',
+            optional: true,
+            defaultValue: { text: '"https://storybook.js.org"' },
+          }),
+          prop({
+            name: 'config',
+            typeText: '{ url: string } | undefined',
+            optional: true,
+            defaultValue: {
+              text: "{\n  /* // kept */\n  url: 'https://example.com', // trailing\n}",
+            },
+          }),
+        ],
+      })
+    );
+    expect(result).toContain('href?: string = "https://storybook.js.org";');
+    expect(result).toContain(
+      "config?: { url: string } = { /* // kept */ url: 'https://example.com', };"
+    );
+  });
+
   it('prints no `@default` when the extractor found a default it cannot print, as the props table does', () => {
     const result = buildApiDescription(
       'Field',
```

**File**: `code/renderers/svelte/src/docgen/component-docgen/api-description/api-description.ts` (modified, +35/-13)
```diff
@@ -1,5 +1,3 @@
-import ts from 'typescript';
-
 import type { HiddenProps } from '@storybook/component-meta-typescript';
 
 import { type Docgen, type PropInfo, UNPRINTABLE_DEFAULT } from '../svelte2tsx/extract-docgen.ts';
@@ -115,18 +113,42 @@ function withoutComments(code: string): string {
   if (!code.includes('//')) {
     return code;
   }
-  const file = ts.createSourceFile('default.ts', `(${code})`, ts.ScriptTarget.Latest, true);
-  const [statement] = file.statements;
-  if (
-    file.statements.length !== 1 ||
-    !ts.isExpressionStatement(statement) ||
-    !ts.isParenthesizedExpression(statement.expression)
-  ) {
-    return code;
+  let result = '';
+  let quote: string | undefined;
+  let inBlockComment = false;
+  for (let index = 0; index < code.length; index++) {
+    const character = code[index];
+    if (inBlockComment) {
+      result += character;
+      if (character === '*' && code[index + 1] === '/') {
+        inBlockComment = false;
+        result += code[++index];
+      }
+    } else if (quote) {
+      result += character;
+      if (character === '\\' && index + 1 < code.length) {
+        result += code[++index];
+      } else if (character === quote) {
+        quote = undefined;
+      }
+    } else if (character === '/' && code[index + 1] === '/') {
+      const lineEnd = code.indexOf('\n', index + 2);
+      if (lineEnd === -1) {
+        break;
+      }
+      index = lineEnd - 1;
+    } else if (character === '/' && code[index + 1] === '*') {
+      inBlockComment = true;
+      result += '/*';
+      index++;
+    } else {
+      if (character === '"' || character === "'" || character === '`') {
+        quote = character;
+      }
+      result += character;
+    }
   }
-  return ts
-    .createPrinter({ removeComments: true })
-    .printNode(ts.EmitHint.Expression, statement.expression.expression, file);
+  return result.trimEnd();
 }
 
 function docComment(member: PropInfo): string[] {
```

**File**: `code/renderers/svelte/src/docgen/component-docgen/build-docgen.test.ts` (modified, +36/-1)
```diff
@@ -4,8 +4,11 @@ import { tmpdir } from 'node:os';
 import { dirname, join } from 'node:path';
 import { fileURLToPath } from 'node:url';
 
+import { once } from 'storybook/internal/node-logger';
+import { SvelteContentMapperMissingError } from 'storybook/internal/server-errors';
+
 import { loadTestTypeScript } from '@storybook/component-meta-typescript/testing';
-import { expect, it, vi } from 'vitest';
+import { afterEach, expect, it, vi } from 'vitest';
 
 import { buildDocgenPayload } from './build-docgen.ts';
 import { SvelteComponentMetaManager } from './component-meta/svelte-project-manager.ts';
@@ -70,3 +73,35 @@ it('gives a subcomponent a path inside a symlinked story folder', async () => {
     join(linked, 'Icon.svelte').replaceAll('\\', '/')
   );
 });
+
+afterEach(() => {
+  once.clear();
+  vi.restoreAllMocks();
+});
+
+it('warns with one message per tsconfig when the Svelte content mapper is missing', async () => {
+  once.clear();
+  const warn = vi.spyOn(once, 'warn').mockImplementation(() => undefined);
+  const componentMetaManager = new SvelteComponentMetaManager(typescript);
+  const tsconfig = '/app/tsconfig.json';
+  vi.spyOn(componentMetaManager, 'generateDocgen')
+    .mockImplementationOnce((componentPath) => {
+      throw new SvelteContentMapperMissingError({ componentPath, tsconfig });
+    })
+    .mockImplementationOnce(() => {
+      throw new SvelteContentMapperMissingError({
+        componentPath: '/app/src/Card.svelte',
+        tsconfig,
+      });
+    });
+
+  const story = join(fixtures, 'subcomponents/svelte-csf.stories.svelte');
+  const first = await payloadFor(story, componentMetaManager);
+  await payloadFor(story, componentMetaManager);
+
+  expect(first?.error?.message).toContain('@sveltejs/ts-content-mapper');
+  expect(warn).toHaveBeenCalledTimes(2);
+  expect(warn.mock.calls[0][0]).toContain('@sveltejs/ts-content-mapper');
+  expect(warn.mock.calls[0][0]).toContain(tsconfig);
+  expect(warn.mock.calls[1][0]).toBe(warn.mock.calls[0][0]);
+});
```

**File**: `code/renderers/svelte/src/docgen/component-docgen/build-docgen.ts` (modified, +17/-1)
```diff
@@ -13,6 +13,8 @@ import {
   getComponentIdFromEntry,
   getStoryImportPathFromEntry,
 } from 'storybook/internal/common';
+import { once } from 'storybook/internal/node-logger';
+import { SvelteContentMapperMissingError } from 'storybook/internal/server-errors';
 
 import { buildApiDescription } from './api-description/api-description.ts';
 import { createServerArgTypes } from './arg-types/create-server-arg-types.ts';
@@ -78,6 +80,18 @@ const failure = (error: unknown) => ({
   message: error instanceof Error ? error.message : String(error),
 });
 
+const warnIfContentMapperMissing = (error: unknown) => {
+  if (!(error instanceof SvelteContentMapperMissingError)) {
+    return;
+  }
+  const tsconfig =
+    error.data.tsconfig ?? 'the tsconfig.json that includes the component, or create one that does';
+  once.warn(
+    `TypeScript 7.1 reads Svelte components only through the Svelte content mapper. ` +
+      `Install \`@sveltejs/ts-content-mapper\` and add \`"contentMappers": [{ "package": "@sveltejs/ts-content-mapper" }]\` to ${tsconfig}.`
+  );
+};
+
 const basePayload = (input: DocgenProviderInput, path: string) => ({
   id: getComponentIdFromEntry(input.entry),
   name: titleName(input),
@@ -126,7 +140,8 @@ export async function buildDocgenPayload(
           ...(await readDocs(subcomponent.componentPath)),
           ...componentProps(subcomponent.componentPath, name, path, context),
         };
-      } catch {
+      } catch (error) {
+        warnIfContentMapperMissing(error);
         continue;
       }
     }
@@ -137,6 +152,7 @@ export async function buildDocgenPayload(
       ...(Object.keys(subcomponents).length ? { subcomponents } : {}),
     };
   } catch (error) {
+    warnIfContentMapperMissing(error);
     return {
       ...base,
       ...docs,
```

**File**: `code/renderers/svelte/src/docgen/component-docgen/component-meta/svelte-project-manager.test.ts` (modified, +51/-15)
```diff
@@ -488,6 +488,23 @@ describe('SvelteComponentMetaManager', () => {
     }
   );
 
+  it('documents a bigint constant default value', () => {
+    const root = project({
+      'tsconfig.json': TSCONFIG,
+      'src/Counter.svelte': `<script lang="ts">
+  const INITIAL = 123n;
+  let { id = INITIAL }: { id?: bigint } = $props();
+</script>
+`,
+    });
+    const componentMetaManager = new SvelteComponentMetaManager(typescript);
+    const [prop] = componentMetaManager.generateDocgen(join(root, 'src/Counter.svelte'), {
+      server: true,
+    }).props;
+
+    expect(prop).toMatchObject({ name: 'id', defaultValue: { text: '123n' } });
+  });
+
   it.runIf(DOCGEN_TS_API === 'native')(
     'asks for the content mapper when the tsconfig has none',
     () => {
@@ -776,20 +793,23 @@ describe('SvelteComponentMetaManager program rooted on the stories', () => {
     expect(labelType('b')).toBe('number');
   });
 
-  it('reads a component of a tsconfig that lists more than a megabyte of file names', () => {
-    const root = project({
-      'tsconfig.json': TSCONFIG,
-      'src/Button.svelte': component('{ label: string }'),
-    });
-    mkdirSync(join(root, 'src/many'));
-    for (let index = 0; index < 4500; index++) {
-      writeFileSync(join(root, 'src/many', `${String(index).padStart(230, 'x')}.svelte`), '');
-    }
+  it.runIf(DOCGEN_TS_API === 'native')(
+    'reads a component of a tsconfig that lists more than a megabyte of file names',
+    () => {
+      const root = project({
+        'tsconfig.json': TSCONFIG,
+        'src/Button.svelte': component('{ label: string }'),
+      });
+      mkdirSync(join(root, 'src/many'));
+      for (let index = 0; index < 4500; index++) {
+        writeFileSync(join(root, 'src/many', `${String(index).padStart(230, 'x')}.svelte`), '');
+      }
 
-    expect(
-      propNames(new SvelteComponentMetaManager(typescript), join(root, 'src/Button.svelte'))
-    ).toEqual(['label']);
-  });
+      expect(
+        propNames(new SvelteComponentMetaManager(typescript), join(root, 'src/Button.svelte'))
+      ).toEqual(['label']);
+    }
+  );
 
   it('leaves the components that no story reaches out of the program', () => {
     const root = project({
@@ -800,10 +820,12 @@ describe('SvelteComponentMetaManager program rooted on the stories', () => {
     });
     const manager = new SvelteComponentMetaManager(typescript);
     const button = join(root, 'src/Button.svelte');
+    const unused = join(root, 'src/Unused.svelte');
     manager.generateDocgen(button, { server: true }, join(root, 'src/Button.stories.ts'));
 
-    const files = manager.getProjectForFile(button).getSourceFilePaths();
-    expect(files.some((file) => file.endsWith('/Unused.svelte'))).toBe(false);
+    const configured = manager.getProjectForFile(button);
+    expect(configured.hasSourceFile(button)).toBe(true);
+    expect(configured.hasSourceFile(unused)).toBe(false);
   });
 
   it('keeps a global type from a .d.ts file nothing imports', () => {
@@ -865,4 +887,18 @@ describe('SvelteComponentMetaManager program rooted on the stories', () => {
       )
     ).toBe('string');
   });
+
+  it('reads an imported component created after the first request without a file watcher', () => {
+    const root = project({
+      'tsconfig.json': TSCONFIG,
+      'src/Wrapper.svelte': `<script lang="ts">\n  import type { ComponentProps } from 'svelte';\n  import Inner from './Inner.svelte';\n  let { ...rest }: ComponentProps<typeof Inner> = $props();\n</script>\n`,
+    });
+    const manager = new SvelteComponentMetaManager(typescript);
+    const wrapper = join(root, 'src/Wrapper.svelte');
+    expect(propNames(manager, wrapper)).toEqual([]);
+
+    write(join(root, 'src/Inner.svelte'), component('{ label: string }'));
+
+    expect(propNames(manager, wrapper)).toEqual(['label']);
+  });
 });
```

**File**: `code/renderers/svelte/src/docgen/component-docgen/svelte2tsx/extract-docgen.ts` (modified, +3/-1)
```diff
@@ -179,8 +179,10 @@ function initializerToDefaultValue(
     const type = checker.getTypeAtLocation(expr);
     if (type.flags & typescript.TypeFlags.EnumLiteral) {
       return { text: checker.typeToString(type) };
-    } else if (type.isLiteral()) {
+    } else if (type.isStringLiteral() || type.isNumberLiteral()) {
       return { text: JSON.stringify(type.value) };
+    } else if (type.isLiteral()) {
+      return { text: checker.typeToString(type) };
     } else if (type.flags & typescript.TypeFlags.Null) {
       return { text: 'null' };
     } else if (type.flags & typescript.TypeFlags.BooleanLiteral) {
```

---

### Incident Patch 3: `b02ffc5d` (2026-12-18)
**Commit Message**: Build: Let the React and TypeScript 7 sandboxes install TypeScript 7.1.2 past the age gate

Without the TypeScript 7.1 gate, `storybook init` adds or upgrades to `typescript@^7.1` in React
projects with no TypeScript, TypeScript 7.0 or the 7.1 release candidate. The sandboxes' 7-day age
gate holds back 7.1.2 until 24 December 2026, so init failed in react-vite/default-js,
react-vite/default-ts and react-vite/typescript-7-ts.

Exempt typescript and its platform packages in the create-vite React templates and both
TypeScript 7 templates until then. The TypeScript 7 templates now install `^7.1` instead of the
release candidate. Sandbox generation now passes a template's exemptions to the install that
`storybook init` runs, as the sandbox task already does.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `code/lib/cli-storybook/src/sandbox-templates.test.ts` (modified, +5/-3)
```diff
@@ -96,7 +96,9 @@ describe('React prerelease sandboxes', () => {
         'react-dom': 'npm:react-dom@canary',
       },
     });
-    expect(vite.minAgeGateExemptions).toEqual(['react', 'react-dom', 'scheduler']);
+    expect(vite.minAgeGateExemptions).toEqual(
+      expect.arrayContaining(['react', 'react-dom', 'scheduler'])
+    );
 
     expect(webpack.script).toBe(
       'npx create-webpack5-react {{beforeDir}} --version-react="canary" --version-react-dom="canary"'
@@ -139,7 +141,7 @@ describe('TypeScript 7.1 sandboxes', () => {
 
   it('install TypeScript 7.1 as typescript for React', () => {
     expect(allTemplates['react-vite/typescript-7-ts'].modifications).toMatchObject({
-      extraDevDependencies: expect.arrayContaining(['typescript@7.1.1-rc']),
+      extraDevDependencies: expect.arrayContaining(['typescript@^7.1']),
       mainConfig: { features: { componentsManifest: true, docgenServer: true } },
     });
   });
@@ -148,7 +150,7 @@ describe('TypeScript 7.1 sandboxes', () => {
     expect(allTemplates['angular-vite/typescript-7-ts'].modifications).toMatchObject({
       extraDependencies: expect.arrayContaining([
         'typescript@^6',
-        '@typescript/native@npm:typescript@7.1.1-rc',
+        '@typescript/native@npm:typescript@^7.1',
       ]),
       mainConfig: {
         features: { componentsManifest: true, docgenServer: true },
```

**File**: `code/lib/cli-storybook/src/sandbox-templates.ts` (modified, +11/-7)
```diff
@@ -146,6 +146,11 @@ type BaseTemplates = Template & {
     | 'TypeScript'})`;
 };
 
+// TEMPORARY: `storybook init` installs `typescript@^7.1` in React projects without a TypeScript that
+// docgen can use, and the 7-day age gate holds back TypeScript 7.1.2 until 24 December 2026. Remove
+// these exemptions after that date.
+const TYPESCRIPT_7_1_EXEMPTIONS = ['typescript', '@typescript/typescript-*'];
+
 export const baseTemplates = {
   'nextjs/15-ts': {
     name: 'Next.js v15 (Webpack | TypeScript)',
@@ -280,6 +285,7 @@ export const baseTemplates = {
   'react-vite/default-js': {
     name: 'React Latest (Vite | JavaScript)',
     script: 'npm create vite --yes {{beforeDir}} -- --template react',
+    minAgeGateExemptions: TYPESCRIPT_7_1_EXEMPTIONS,
     expected: {
       framework: '@storybook/react-vite',
       renderer: '@storybook/react',
@@ -300,6 +306,7 @@ export const baseTemplates = {
   'react-vite/default-ts': {
     name: 'React Latest (Vite | TypeScript)',
     script: 'npm create vite --yes {{beforeDir}} -- --template react-ts',
+    minAgeGateExemptions: TYPESCRIPT_7_1_EXEMPTIONS,
     expected: {
       framework: '@storybook/react-vite',
       renderer: '@storybook/react',
@@ -336,7 +343,7 @@ export const baseTemplates = {
     // still has to live on before-storybook so later installs under the 7-day gate can
     // resolve those packages. `@types/react` has no canary dist-tag, so types stay on
     // `@latest`. `scheduler` ships in lockstep with React releases.
-    minAgeGateExemptions: ['react', 'react-dom', 'scheduler'],
+    minAgeGateExemptions: ['react', 'react-dom', 'scheduler', ...TYPESCRIPT_7_1_EXEMPTIONS],
     expected: {
       framework: '@storybook/react-vite',
       renderer: '@storybook/react',
@@ -1007,18 +1014,14 @@ const replaceTypeScript6 = (dependencies: string[], replacements: string[]) =>
 const reactVite = baseTemplates['react-vite/default-ts'];
 const angularVite = baseTemplates['angular-vite/default-ts'];
 
-// The sandboxes' age gate holds back TypeScript 7.1.2 until 24 December 2026, and `^7.1` matches no
-// earlier release, so they install the release candidate until then.
-const TYPESCRIPT_7_1 = '7.1.1-rc';
-
 const typeScript7Templates = {
   'react-vite/typescript-7-ts': {
     ...reactVite,
     name: 'React with TypeScript 7.1 (Vite | TypeScript)',
     modifications: {
       ...reactVite.modifications,
       extraDevDependencies: replaceTypeScript6(reactVite.modifications.extraDevDependencies, [
-        `typescript@${TYPESCRIPT_7_1}`,
+        'typescript@^7.1',
       ]),
       mainConfig: {
         ...reactVite.modifications.mainConfig,
@@ -1036,12 +1039,13 @@ const typeScript7Templates = {
   'angular-vite/typescript-7-ts': {
     ...angularVite,
     name: 'Angular CLI with TypeScript 7.1 (Vite | TypeScript)',
+    minAgeGateExemptions: [...angularVite.minAgeGateExemptions, ...TYPESCRIPT_7_1_EXEMPTIONS],
     modifications: {
       ...angularVite.modifications,
       // Angular's compiler needs TypeScript 6.
       extraDependencies: replaceTypeScript6(angularVite.modifications.extraDependencies, [
         'typescript@^6',
-        `@typescript/native@npm:typescript@${TYPESCRIPT_7_1}`,
+        '@typescript/native@npm:typescript@^7.1',
       ]),
       mainConfig: {
         ...angularVite.modifications.mainConfig,
```

**File**: `scripts/sandbox/generate.ts` (modified, +4/-2)
```diff
@@ -114,12 +114,14 @@ const addStorybook = async ({
   flags = [],
   debug,
   env = {},
+  minAgeGateExemptions,
 }: {
   baseDir: string;
   localRegistry: boolean;
   flags?: string[];
   debug?: boolean;
   env?: Record<string, unknown>;
+  minAgeGateExemptions?: string[];
 }) => {
   const beforeDir = join(baseDir, BEFORE_DIR_NAME);
   const afterDir = join(baseDir, AFTER_DIR_NAME);
@@ -138,7 +140,7 @@ const addStorybook = async ({
     // The locally published
     // Storybook packages are seconds old and can never satisfy it, so they are
     // allowlisted by name rather than the gate being switched off.
-    await preapproveLocallyPublishedPackages(tmpDir);
+    await preapproveLocallyPublishedPackages(tmpDir, minAgeGateExemptions);
 
     // Adding Storybook necessarily rewrites the lockfile this template now
     // ships, and `sbInit` forces `CI=true`, which makes Yarn immutable by
@@ -391,7 +393,7 @@ const runGenerators = async (
           await rm(join(beforeDir, '.git'), { recursive: true, force: true });
 
           try {
-            await addStorybook({ baseDir, localRegistry, flags, debug, env });
+            await addStorybook({ baseDir, localRegistry, flags, debug, env, minAgeGateExemptions });
           } catch (error) {
             const message = `❌ Failed to initialize Storybook in template: ${name} (${dirName})`;
             if (isCI) {
```

#### Recent Merged Pull Requests:
- **PR #38387** (closed): Sidebar: Restore link behaviour on story and docs rows (@samupitto)
- **PR #38377** (2026-12-18): Telemetry: Report the framework when the main config cannot load (@JReinhold)
- **PR #38376** (2026-12-18): CLI: Treat TypeScript 7.1 as stable for React and Svelte docgen (@JReinhold)
- **PR #38356** (2026-12-17): Docgen: Extract the components of a build in one call, and follow the tsconfig's customConditions (@kasperpeulen)
- **PR #38353** (2026-12-16): Core: Tell agents not to write storybook.lock with a script (@JReinhold)
- **PR #38352** (closed): Preview API: Keep the story rendered when render selections overlap (@ndelangen)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

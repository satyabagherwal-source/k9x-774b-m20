# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: storybookjs-storybook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "storybookjs-storybook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:57:23.210Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-storybookjs-storybook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [storybookjs-storybook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:57:23.210Z`  
> **Learning ID**: `LEARN-EVO-storybookjs-storybook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), F (Design Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from storybookjs-storybook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/storybookjs-storybook-learnings.md`  
> **Source**: github ([https://github.com/storybookjs/storybook](https://github.com/storybookjs/storybook))  
> **Source Version**: `8de8df39`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T09:55:17.212Z  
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
> **Harvest Timestamp**: 2026-12-09T09:55:17.205Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `storybookjs/storybook`
- **Description**: Storybook is the industry standard workshop for building, documenting, and testing UI components in isolation
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 91945 stars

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
- **Issue #38185** (2026-12-09): **Svelte: Say what drawing typed markup throws, and keep the spaces of a string in a story's code**
  *Symptoms*: Part of Linear SB-2741 (Svelte). Targets the integration branch `kasper/live-editing`, not `next`. Found by the shadcn-svelte example (#38177).  ## What I did  Two bugs of Svelte's live editing:  1. **A render error showed no message.** Svelte calls a boundary's `onerror` with the error and a `reset` function. `TypedMarkup.svelte` handed both to the preview's `onError(error, said)`, whose second argument is the message, so the message under the code was the `reset` function. Now it hands on the error only, and the message says what was thrown: "This does not render: currency is not defined". 2. **The shown code changed the text of a string that spans lines.** A story's code drops the indentation its lines share. It dropped it from every line, also from a line inside a string, a template literal or an attribute's value, where those spaces are part of the value. In shadcn-svelte's Code Block "Destructive" the markup is indented with tabs and the error text inside `` code={`…`} `` with four spaces; one space of each line of the text was dropped. Now a line that starts inside such a value keeps its spaces, and the indentation is that of the other lines, also where the story wraps its children in its component.  ![A render error says what was thrown](https://github.com/user-attachments/assets/251183fa-174a-4be0-9fa3-a30016119575)  Production lines: +64 −18 (net +46). Tests: +85 −1.  ## What is not fixed here  The round-trip check of the example also reports Trace "Whole Turn" as d

- **Issue #38183** (2026-12-09): **CSF: Read the JSDoc above a CSF factories meta as the component's description**
  *Symptoms*: Targets the integration branch `kasper/live-editing`, not `next`. Found by the shadcn example (#38143), whose stories are CSF factories with the component's description as JSDoc above the meta and no MDX.  ## What I did  A JSDoc block above a CSF3 meta (`export default { … }`, or `const meta = { … }; export default meta`) is the component's description: on its docs page, and in what the docgen server says of the component. Above a CSF factories meta, `const meta = preview.meta({ … })`, it was not read at all.  Every reader finds that JSDoc through `CsfFile._metaStatement`: the docs description in `enrichCsfMeta`, and the component description of the docgen server for React (`buildReactComponentDocgen`), Vue 3 and Web Components (their `build-docgen.ts`). `CsfFile` set it only for `export default`. Now it also sets it for a factories meta, to the top-level statement around the `preview.meta(…)` call, so both readers take the same path as for CSF3, without a second mechanism.  | Before | After | | -- | -- | | ![The Accordion docs page before: no description under the title](https://github.com/user-attachments/assets/392c3a35-03c6-4b5a-9376-d92563536cf6) | ![The Accordion docs page after: the meta's JSDoc under the title](https://github.com/user-attachments/assets/c48369cf-1ae7-4b06-82fc-6025aadcd7a8) |  The docgen server's `core/docgen` service and `manifests/components.json` of the same builds: Accordion's `description` is absent before, and "A vertically stacked set of intera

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

### Incident Patch 1: `939d1eee` (2026-12-08)
**Commit Message**: Core: Give the ack window a grace tick past 10 ms of lateness

A block that ended 1-50 ms after the deadline still rejected, because the
grace tick needed the last tick to be a whole tick late. It now only has to
be later than ordinary timer jitter.

The blocked-requester tests now block the thread with clock.jump, so the
window's tick fires late, and forward the ack in a task that starts after
the block, as the manager does. Each case fails on the code it covers: the
single timer, the chain without grace, the 50 ms threshold and two ticks.

**File**: `code/core/src/shared/open-service/service-command-transport.test.ts` (modified, +33/-19)
```diff
@@ -264,11 +264,22 @@ describe('remote command requester (no local handler)', () => {
   });
 
   it.each([
-    { name: 'from the start of the window', blockAtMs: 0 },
-    { name: 'over the end of the window', blockAtMs: REMOTE_COMMAND_ACK_TIMEOUT_MS - 10 },
-  ])('resolves when the requester is blocked $name', async ({ blockAtMs }) => {
+    { name: 'from the start of the window', blocks: [[0, 400]], ackSentAtMs: 100 },
+    { name: 'over the end of the window', blocks: [[260, 700]], ackSentAtMs: 270 },
+    { name: 'until just after the end of the window', blocks: [[260, 340]], ackSentAtMs: 270 },
+    {
+      name: 'several times in a row',
+      blocks: [
+        [0, 200],
+        [280, 400],
+        [420, 520],
+      ],
+      ackSentAtMs: 430,
+    },
+  ])('resolves when the requester is blocked $name', async ({ blocks, ackSentAtMs }) => {
     vi.useFakeTimers();
-    const blockMs = 400;
+    // `jump` blocks the thread: timers due meanwhile fire once, late, when the block ends.
+    const { clock } = setTimeout as unknown as { clock: { jump: (ms: number) => void } };
 
     const channel = createTestChannel();
     installTestChannel(channel);
@@ -278,21 +289,24 @@ describe('remote command requester (no local handler)', () => {
     promise.catch(() => {});
 
     const { callId } = emittedCalls(channel, SERVICE_COMMAND_INVOKE)[0][1] as CommandInvokePayload;
-    await vi.advanceTimersByTimeAsync(blockAtMs);
-
-    // Fake timers cannot block the thread: jump the wall clock (pending timers keep their relative
-    // order), and queue the ack that arrived during the block right behind the window's deadline.
-    vi.setSystemTime(Date.now() + blockMs);
-    const ackDelayMs = REMOTE_COMMAND_ACK_TIMEOUT_MS - blockAtMs;
-    setTimeout(() => {
-      channel.emitExternal(SERVICE_COMMAND_ACK, {
-        serviceId: remoteOnlyServiceDef.id,
-        callId,
-        runtimeId: 'peer',
-      });
-    }, ackDelayMs);
-
-    await vi.advanceTimersByTimeAsync(ackDelayMs);
+    const startedAt = Date.now();
+
+    for (const [blockStartMs, blockEndMs] of blocks) {
+      await vi.advanceTimersByTimeAsync(blockStartMs - (Date.now() - startedAt));
+      clock.jump(blockEndMs - blockStartMs);
+      if (ackSentAtMs >= blockStartMs && ackSentAtMs < blockEndMs) {
+        // The ack sent during the block is forwarded (manager -> preview) by a task that only starts
+        // once the block is over, after the window's overdue tick has run.
+        setTimeout(() => {
+          channel.emitExternal(SERVICE_COMMAND_ACK, {
+            serviceId: remoteOnlyServiceDef.id,
+            callId,
+            runtimeId: 'peer',
+          });
+        }, 0);
+      }
+    }
+    await vi.advanceTimersByTimeAsync(0);
 
     channel.emitExternal(SERVICE_COMMAND_RESULT, {
       serviceId: remoteOnlyServiceDef.id,
```

**File**: `code/core/src/shared/open-service/service-transport.ts` (modified, +7/-4)
```diff
@@ -83,6 +83,9 @@ const REMOTE_COMMAND_ACK_TICK_MS = 50;
 /** Number of chained ticks the remote command ack window is split into. */
 const REMOTE_COMMAND_ACK_TICKS = 6;
 
+/** Lateness of the last tick that counts as a blocked thread rather than ordinary timer jitter. */
+const REMOTE_COMMAND_ACK_LATE_MS = 10;
+
 /**
  * Window for a requester to receive a `services:command-ack` before rejecting as unhandled.
  *
@@ -105,9 +108,9 @@ const REMOTE_COMMAND_ACK_TICKS = 6;
  * The requester's own thread can starve the window the same way: an ack that arrives while it is
  * blocked waits behind the expired timer. The window is therefore counted in chained ticks of
  * {@link REMOTE_COMMAND_ACK_TICK_MS}, so a long block usually costs one tick and the queued ack runs
- * before the next one. A last tick that fires more than a tick late gets one more tick, so a long
- * block over the end of the window is covered too. This is best-effort: it relies on the ack being
- * handled within a tick of the block ending.
+ * before the next one. A last tick that fires more than {@link REMOTE_COMMAND_ACK_LATE_MS} late gets
+ * one more tick, so a block over the end of the window is covered too. This is best-effort: it relies
+ * on the ack being handled within a tick of the block ending.
  */
 export const REMOTE_COMMAND_ACK_TIMEOUT_MS = REMOTE_COMMAND_ACK_TICK_MS * REMOTE_COMMAND_ACK_TICKS;
 
@@ -740,7 +743,7 @@ function startNoAckWindow(onExpire: () => void): () => void {
       }
       // A late last tick means this thread was blocked and an ack may be queued behind it.
       // Only once, so a runtime whose timers always run late (hidden tab) still rejects.
-      if (!graceTickUsed && Date.now() - dueAt > REMOTE_COMMAND_ACK_TICK_MS) {
+      if (!graceTickUsed && Date.now() - dueAt > REMOTE_COMMAND_ACK_LATE_MS) {
         graceTickUsed = true;
         armTick(1);
         return;
```

---

### Incident Patch 2: `c01ee435` (2026-12-08)
**Commit Message**: Build: Upgrade react-aria-components to 1.23

From 1.23.0 on, `TreeItem` passes `hasChildItems` on to `useTreeItem`. The
sidebar needs that to keep a collapsed branch expandable while its rows are
out of the collection.

react-aria and react-stately are published in lockstep with it, so their
resolutions move to 3.54.0 and 3.52.0. The five packages of that release are
six days old, one day short of the age gate, so `.yarnrc.yml` preapproves
those exact versions.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `.yarnrc.yml` (modified, +7/-0)
```diff
@@ -24,6 +24,13 @@ npmMinimalAgeGate: 10080
 npmPreapprovedPackages:
   - "typescript"
   - "@typescript/typescript-*"
+  # react-aria-components 1.23.0 and the packages published with it on 2 December 2026. The age
+  # gate lets them through by itself from 9 December 2026 on, and these entries then do nothing.
+  - "react-aria-components@1.23.0"
+  - "react-aria@3.54.0"
+  - "react-stately@3.52.0"
+  - "@internationalized/number@3.6.10"
+  - "@react-types/shared@3.37.1"
 
 npmPublishAccess: public
 
```

**File**: `code/core/package.json` (modified, +3/-3)
```diff
@@ -399,13 +399,13 @@
     "pretty-hrtime": "^1.0.3",
     "qrcode.react": "^4.2.0",
     "react": "^18.2.0",
-    "react-aria": "^3.52.1",
-    "react-aria-components": "^1.21.1",
+    "react-aria": "^3.54.0",
+    "react-aria-components": "^1.23.0",
     "react-dom": "^18.2.0",
     "react-helmet-async": "^1.3.0",
     "react-inspector": "^6.0.0",
     "react-router-dom": "6.15.0",
-    "react-stately": "^3.50.0",
+    "react-stately": "^3.52.0",
     "react-syntax-highlighter": "^15.4.5",
     "react-textarea-autosize": "^8.3.0",
     "react-transition-state": "^2.3.1",
```

**File**: `package.json` (modified, +2/-2)
```diff
@@ -63,9 +63,9 @@
     "playwright-core": "1.58.2",
     "polka@npm:1.0.0-next.28/@polka/url": "1.0.0-next.29",
     "react": "^18.2.0",
-    "react-aria": "3.52.1",
+    "react-aria": "3.54.0",
     "react-joyride/type-fest": "~2.19",
-    "react-stately": "3.50.0",
+    "react-stately": "3.52.0",
     "rxjs": "^7.8.2",
     "typescript": "^6.0.3",
     "valibot": "^1.4.0"
```

**File**: `yarn.lock` (modified, +48/-31)
```diff
@@ -3371,12 +3371,12 @@ __metadata:
   languageName: node
   linkType: hard
 
-"@internationalized/number@npm:^3.6.8":
-  version: 3.6.8
-  resolution: "@internationalized/number@npm:3.6.8"
+"@internationalized/number@npm:^3.6.10":
+  version: 3.6.10
+  resolution: "@internationalized/number@npm:3.6.10"
   dependencies:
     "@swc/helpers": "npm:^0.5.0"
-  checksum: 10c0/c43ed927ef718be6caebfbcb3e5bb7dbb84ad49028a4433c704eacdf810b48da22d889efadb1eddcd995fd83102089a8b53e143a9cd23694b2d00d73032cd8c3
+  checksum: 10c0/6c893546f5336bddd231d14167801b7d83a052f86bac0f2a1d7493becf29ae52d1a3d298e6275dae7dca4f7de4d217a425c946d97f4839e73d875e54c43eda4c
   languageName: node
   linkType: hard
 
@@ -6733,12 +6733,16 @@ __metadata:
   languageName: node
   linkType: hard
 
-"@react-types/shared@npm:^3.34.0, @react-types/shared@npm:^3.36.1":
-  version: 3.36.1
-  resolution: "@react-types/shared@npm:3.36.1"
+"@react-types/shared@npm:^3.34.0, @react-types/shared@npm:^3.37.1":
+  version: 3.37.1
+  resolution: "@react-types/shared@npm:3.37.1"
   peerDependencies:
+    "@types/react": ^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0
     react: ^16.8.0 || ^17.0.0-rc.1 || ^18.0.0 || ^19.0.0-rc.1
-  checksum: 10c0/377e9287025f046f3b088e73655a53813ce60f08d569094c098fd46f45d4eac1d288c5005bcb8a5a388aa9d1245763ef11e6fa86c00a2355b43f24fde447ca54
+  peerDependenciesMeta:
+    "@types/react":
+      optional: true
+  checksum: 10c0/3adc34223221a9253f3e4c24b53cc08afefb6d745ac1d3dda13c2dbb8d5092baac1f6bb37e3126da07981d2fddb42691721f4271ec0ad6b7e6e9dbbac2021f15
   languageName: node
   linkType: hard
 
@@ -25492,41 +25496,50 @@ __metadata:
   languageName: node
   linkType: hard
 
-"react-aria-components@npm:^1.21.1":
-  version: 1.21.1
-  resolution: "react-aria-components@npm:1.21.1"
+"react-aria-components@npm:^1.23.0":
+  version: 1.23.0
+  resolution: "react-aria-components@npm:1.23.0"
   dependencies:
     "@internationalized/date": "npm:^3.12.4"
     "@internationalized/string": "npm:^3.2.10"
-    "@react-types/shared": "npm:^3.36.1"
+    "@react-types/shared": "npm:^3.37.1"
     "@swc/helpers": "npm:^0.5.0"
     client-only: "npm:^0.0.1"
-    react-aria: "npm:3.52.1"
-    react-stately: "npm:3.50.0"
+    react-aria: "npm:3.54.0"
+    react-stately: "npm:3.52.0"
+    use-sync-external-store: "npm:^1.6.0"
   peerDependencies:
+    "@types/react": ^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0
     react: ^16.8.0 || ^17.0.0-rc.1 || ^18.0.0 || ^19.0.0-rc.1
     react-dom: ^16.8.0 || ^17.0.0-rc.1 || ^18.0.0 || ^19.0.0-rc.1
-  checksum: 10c0/ce719a2f97909eb670760cc0143e9d63f70fb0458c931984803e7598db8e405b2e11f8327b35fac2334d9e93b95208647459920a98925403f926a4b0a2991909
+  peerDependenciesMeta:
+    "@types/react":
+      optional: true
+  checksum: 10c0/49ddacabbc4654f2ad519f8cca295651141e083d7c1edc623109b3bc8953653b67bc61b0040643495c1360b1baf29ff0166cab50a7b181ad86f38df5e4b6e20f
   languageName: node
   linkType: hard
 
-"react-aria@npm:3.52.1":
-  version: 3.52.1
-  resolution: "react-aria@npm:3.52.1"
+"react-aria@npm:3.54.0":
+  version: 3.54.0
+  resolution: "react-aria@npm:3.54.0"
   dependencies:
     "@internationalized/date": "npm:^3.12.4"
-    "@internationalized/number": "npm:^3.6.8"
+    "@internationalized/number": "npm:^3.6.10"
     "@internationalized/string": "npm:^3.2.10"
-    "@react-types/shared": "npm:^3.36.1"
+    "@react-types/shared": "npm:^3.37.1"
     "@swc/helpers": "npm:^0.5.0"
     aria-hidden: "npm:^1.2.3"
     clsx: "npm:^2.0.0"
-    react-stately: "npm:3.50.0"
+    react-stately: "npm:3.52.0"
     use-sync-external-store: "npm:^1.6.0"
   peerDependencies:
+    "@types/react": ^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0
     react: ^16.8.0 || ^17.0.0-rc.1 || ^18.0.0 || ^19.0.0-rc.1
     react-dom: ^16.8.0 || ^17.0.0-rc.1 || ^18.0.0 || ^19.0.0-rc.1
-  checksum: 10c0/cb03653bbbfb047e4ffb4ba0ec63d64878261f6695c6cdff112ff6f19f95c22a20ea9893ae454c1782119ad98763f8f76d86e00334ca93d39dd53e7105ff8d1b
+  peerDependenciesMeta:
+    "@types/react":
+      optional: true
+  checksum: 10c0/9980ac3b4698b603828ecb5e426649ab77eb4b390045bc1eefaa418c24861c64a7ef0634e19592975c3a78ee18b5cb80d99c1b178ff1618f81b4f28f5b0d57c2
   languageName: node
   linkType: hard
 
@@ -25794,19 +25807,23 @@ __metadata:
   languageName: node
   linkType: hard
 
-"react-stately@npm:3.50.0":
-  version: 3.50.0
-  resolution: "react-stately@npm:3.50.0"
+"react-stately@npm:3.52.0":
+  version: 3.52.0
+  resolution: "react-stately@npm:3.52.0"
   dependencies:
     "@internationalized/date": "npm:^3.12.4"
-    "@internationalized/number": "npm:^3.6.8"
+    "@internationalized/number": "npm:^3.6.10"
     "@internationalized/string": "npm:^3.2.10"
-    "@react-types/shared": "npm:^3.36.1"
+    "@react-types/shared": "npm:^3.37.1"
     "@swc/helpers": "npm:^0.5.0"
     use-sync-external-store: "npm:^1.6.0"
   peerDependencies:
+    "@types/react": ^16.8.0 || ^17.0.0 || ^18.0.0 || ^19.0.0
     react: ^16.8.0 || ^17.0.0-rc.1 || ^18.0.0 || ^19.0.0-rc.1
-  checksum: 10c0/878a
```

---

### Incident Patch 3: `5d114642` (2026-12-08)
**Commit Message**: Merge pull request #38090 from storybookjs/julien/osa_ack_timeout

Core: Split the remote command ack window into chained ticks

**File**: `code/core/src/shared/open-service/README.md` (modified, +5/-3)
```diff
@@ -931,9 +931,11 @@ calls through the manager, or implement the command on a directly-connected peer
 
 If no peer emits `services:command-ack` within a short window, the requester
 rejects with `OpenServiceRemoteCommandUnhandledError` — the common case in a static build when a
-query's `load` calls a server-only command. Once a peer acknowledges, the requester waits for
-`services:command-result` or `services:command-error` as before. Unregistering the service still
-rejects outstanding calls with `OpenServiceRemoteCommandDisconnectedError`.
+query's `load` calls a server-only command. The window runs as chained short ticks, so a requester
+whose own thread was blocked past it usually still handles an ack that arrived meanwhile. Once a
+peer acknowledges, the requester waits for `services:command-result` or `services:command-error` as
+before. Unregistering the service still rejects outstanding calls with
+`OpenServiceRemoteCommandDisconnectedError`.
 
 A peer that receives an invoke it cannot dispatch does not stay silent: a non-delegated runtime
 replies `services:command-unhandled` — per-service when it hosts the service but lacks that
```

**File**: `code/core/src/shared/open-service/service-command-transport.test.ts` (modified, +55/-0)
```diff
@@ -263,6 +263,61 @@ describe('remote command requester (no local handler)', () => {
     await expect(promise).resolves.toBe('done');
   });
 
+  it.each([
+    { name: 'from the start of the window', blocks: [[0, 400]], ackSentAtMs: 100 },
+    { name: 'over the end of the window', blocks: [[260, 700]], ackSentAtMs: 270 },
+    { name: 'until just after the end of the window', blocks: [[260, 340]], ackSentAtMs: 270 },
+    {
+      name: 'several times in a row',
+      blocks: [
+        [0, 200],
+        [280, 400],
+        [420, 520],
+      ],
+      ackSentAtMs: 430,
+    },
+  ])('resolves when the requester is blocked $name', async ({ blocks, ackSentAtMs }) => {
+    vi.useFakeTimers();
+    // `jump` blocks the thread: timers due meanwhile fire once, late, when the block ends.
+    const { clock } = setTimeout as unknown as { clock: { jump: (ms: number) => void } };
+
+    const channel = createTestChannel();
+    installTestChannel(channel);
+
+    const service = registerService(remoteOnlyServiceDef);
+    const promise = service.commands.doThing({ value: 'hi' });
+    promise.catch(() => {});
+
+    const { callId } = emittedCalls(channel, SERVICE_COMMAND_INVOKE)[0][1] as CommandInvokePayload;
+    const startedAt = Date.now();
+
+    for (const [blockStartMs, blockEndMs] of blocks) {
+      await vi.advanceTimersByTimeAsync(blockStartMs - (Date.now() - startedAt));
+      clock.jump(blockEndMs - blockStartMs);
+      if (ackSentAtMs >= blockStartMs && ackSentAtMs < blockEndMs) {
+        // The ack sent during the block is forwarded (manager -> preview) by a task that only starts
+        // once the block is over, after the window's overdue tick has run.
+        setTimeout(() => {
+          channel.emitExternal(SERVICE_COMMAND_ACK, {
+            serviceId: remoteOnlyServiceDef.id,
+            callId,
+            runtimeId: 'peer',
+          });
+        }, 0);
+      }
+    }
+    await vi.advanceTimersByTimeAsync(0);
+
+    channel.emitExternal(SERVICE_COMMAND_RESULT, {
+      serviceId: remoteOnlyServiceDef.id,
+      callId,
+      result: 'done',
+      runtimeId: 'peer',
+    });
+
+    await expect(promise).resolves.toBe('done');
+  });
+
   it('rejects in-flight remote calls when the service is unregistered', async () => {
     const channel = createTestChannel();
     installTestChannel(channel);
```

**File**: `code/core/src/shared/open-service/service-transport.ts` (modified, +61/-17)
```diff
@@ -77,6 +77,15 @@ import type { ServiceId } from './types.ts';
 /** A runtime command as seen by the transport layer: `(input) => Promise<result>`. */
 type RuntimeCommand = (input: unknown) => Promise<unknown>;
 
+/** Length of one tick of the remote command ack window. */
+const REMOTE_COMMAND_ACK_TICK_MS = 50;
+
+/** Number of chained ticks the remote command ack window is split into. */
+const REMOTE_COMMAND_ACK_TICKS = 6;
+
+/** Lateness of the last tick that counts as a blocked thread rather than ordinary timer jitter. */
+const REMOTE_COMMAND_ACK_LATE_MS = 10;
+
 /**
  * Window for a requester to receive a `services:command-ack` before rejecting as unhandled.
  *
@@ -95,8 +104,15 @@ type RuntimeCommand = (input: unknown) => Promise<unknown>;
  * guarantee: on an async channel the emitted ack needs an event-loop turn, which the responder's
  * own handler can starve for the length of its synchronous prefix. Deferring handler execution to
  * a macrotask (see `onInvoke`) is what keeps acks inside the window regardless of the handler.
+ *
+ * The requester's own thread can starve the window the same way: an ack that arrives while it is
+ * blocked waits behind the expired timer. The window is therefore counted in chained ticks of
+ * {@link REMOTE_COMMAND_ACK_TICK_MS}, so a long block usually costs one tick and the queued ack runs
+ * before the next one. A last tick that fires more than {@link REMOTE_COMMAND_ACK_LATE_MS} late gets
+ * one more tick, so a block over the end of the window is covered too. This is best-effort: it relies
+ * on the ack being handled within a tick of the block ending.
  */
-export const REMOTE_COMMAND_ACK_TIMEOUT_MS = 300;
+export const REMOTE_COMMAND_ACK_TIMEOUT_MS = REMOTE_COMMAND_ACK_TICK_MS * REMOTE_COMMAND_ACK_TICKS;
 
 /** A reply, or this much silence, clears the one outstanding `sync-request` per service. */
 export const SYNC_REQUEST_SILENCE_MS = 1000;
@@ -105,7 +121,7 @@ type PendingRemoteCommand = {
   commandName: string;
   resolve: (value: unknown) => void;
   reject: (error: unknown) => void;
-  noAckTimer: ReturnType<typeof setTimeout>;
+  cancelNoAckWindow: () => void;
 };
 
 /** The shared bits both helpers need: which service, who we are, and our sync state. */
@@ -414,7 +430,7 @@ export function connectCommandTransport(context: {
       return;
     }
     pending.delete(callId);
-    clearTimeout(entry.noAckTimer);
+    entry.cancelNoAckWindow();
     apply(entry);
   };
 
@@ -503,7 +519,7 @@ export function connectCommandTransport(context: {
       return;
     }
 
-    clearTimeout(entry.noAckTimer);
+    entry.cancelNoAckWindow();
   };
 
   // Only for a delegated requester is one peer's report authoritative (the attached Storybook is
@@ -536,19 +552,22 @@ export function connectCommandTransport(context: {
     return new Promise<unknown>((resolve, reject) => {
       // Reject if no peer acknowledges in time. See REMOTE_COMMAND_ACK_TIMEOUT_MS for the
       // best-effort semantics: a slow peer may still execute the command after we reject here.
-      const noAckTimer = setTimeout(() => {
-        settle(callId, (entry) =>
-          entry.reject(
-            new OpenServiceRemoteCommandUnhandledError({
-              serviceId,
-              commandName: entry.commandName,
-              delegated,
-            })
+      pending.set(callId, {
+        commandName,
+        resolve,
+        reject,
+        cancelNoAckWindow: startNoAckWindow(() =>
+          settle(callId, (entry) =>
+            entry.reject(
+              new OpenServiceRemoteCommandUnhandledError({
+                serviceId,
+                commandName: entry.commandName,
+                delegated,
+              })
+            )
           )
-        );
-      }, REMOTE_COMMAND_ACK_TIMEOUT_MS);
-
-      pending.set(callId, { commandName, resolve, reject, noAckTimer });
+        ),
+      });
       channel.emit(SERVICE_COMMAND_INVOKE, {
         serviceId,
         commandName,
@@ -577,7 +596,7 @@ export function connectCommandTransport(context: {
 
       // Fail any still-pending remote calls so awaiters don't hang forever past teardown.
       for (const [, entry] of pending) {
-        clearTimeout(entry.noAckTimer);
+        entry.cancelNoAckWindow();
         entry.reject(new OpenServiceRemoteCommandDisconnectedError({ serviceId }));
       }
       pending.clear();
@@ -710,3 +729,28 @@ export function connectServiceToChannel(
     },
   };
 }
+
+/** Runs the no-ack window in chained ticks and returns a function that cancels it. */
+function startNoAckWindow(onExpire: () => void): () => void {
+  let timer: ReturnType<typeof setTimeout>;
+  let graceTickUsed = false;
+  const armTick = (ticksLeft: number): void => {
+    const dueAt = Date.now() + REMOTE_COMMAND_ACK_TICK_MS;
+    timer = setTimeout(() => {
+      if (ticksLeft > 1) {
+        armTick(ticksLeft - 1);
+        return;
+      }
+      // A late last tick means this thread was blocked and an ack may
```

#### Recent Merged Pull Requests:
- **PR #38185** (2026-12-09): Svelte: Say what drawing typed markup throws, and keep the spaces of a string in a story's code (@kasperpeulen)
- **PR #38183** (2026-12-09): CSF: Read the JSDoc above a CSF factories meta as the component's description (@kasperpeulen)
- **PR #38182** (2026-12-09): Vue: Keep what the components of a typed template hold from one edit to the next (@kasperpeulen)
- **PR #38180** (2026-12-09): CI: Keep the jobs live editing broke green (@kasperpeulen)
- **PR #38176** (2026-12-09): Preview: Draw the first edit of a story's code in place, and drop the replay it needed (@kasperpeulen)
- **PR #38174** (2026-12-09): Docs: Send a story's markup ready to fill, and drop what no one reads (@kasperpeulen)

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

## X. Core: Give the ack window a grace tick past 10 ms of lateness

**RULE**:
When implementing operations in `code/core/src/shared/open-service/service-command-transport.test.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in storybookjs/storybook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `939d1eee`: Core: Give the ack window a grace tick past 10 ms of lateness. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `code/core/src/shared/open-service/service-command-transport.test.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    { name: 'from the start of the window', blocks: [[0, 400]], ackSentAtMs: 100 },
    { name: 'over the end of the window', blocks: [[260, 700]], ackSentAtMs: 270 },
    { name: 'until just after the end of the window', blocks: [[260, 340]], ackSentAtMs: 270 },
    {
      name: 'several times in a row',
      blocks: [
        [0, 200],
        [280, 400],
        [420, 520],
      ],
      ackSentAtMs: 430,
    },
  ])('resolves when the requester is blocked $name', async ({ blocks, ackSentAtMs }) => {
    // `jump` blocks the thread: timers due meanwhile fire once, late, when the block ends.
    const { clock } = setTimeout as unknown as { clock: { jump: (ms: number) => void } };
    const startedAt = Date.now();

    for (const [blockStartMs, blockEndMs] of blocks) {
      await vi.advanceTimersByTimeAsync(blockStartMs - (Date.now() - startedAt));
      clock.jump(blockEndMs - blockStartMs);
      if (ackSentAtMs >= blockStartMs && ackSentAtMs < blockEndMs) {
        // The ack sent during the block is forwarded (manager -> preview) by a task that only starts
        // once the block is over, after the window's overdue tick has run.
        setTimeout(() => {
          chann
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    { name: 'from the start of the window', blockAtMs: 0 },
    { name: 'over the end of the window', blockAtMs: REMOTE_COMMAND_ACK_TIMEOUT_MS - 10 },
  ])('resolves when the requester is blocked $name', async ({ blockAtMs }) => {
    const blockMs = 400;
    await vi.advanceTimersByTimeAsync(blockAtMs);

    // Fake timers cannot block the thread: jump the wall clock (pending timers keep their relative
    // order), and queue the ack that arrived during the block right behind the window's deadline.
    vi.setSystemTime(Date.now() + blockMs);
    const ackDelayMs = REMOTE_COMMAND_ACK_TIMEOUT_MS - blockAtMs;
    setTimeout(() => {
      channel.emitExternal(SERVICE_COMMAND_ACK, {
        serviceId: remoteOnlyServiceDef.id,
        callId,
        runtimeId: 'peer',
      });
    }, ackDelayMs);

    await vi.advanceTimersByTimeAsync(ackDelayMs);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `939d1eee` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

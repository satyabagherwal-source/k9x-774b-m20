# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: seo-skills-seo-audit-skill-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "seo-skills-seo-audit-skill-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T21:43:41.244Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-seo-skills-seo-audit-skill-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [seo-skills-seo-audit-skill-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T21:43:41.244Z`  
> **Learning ID**: `LEARN-EVO-seo-skills-seo-audit-skill-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from seo-skills-seo-audit-skill-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/seo-skills-seo-audit-skill-learnings.md`  
> **Source**: github ([https://github.com/seo-skills/seo-audit-skill](https://github.com/seo-skills/seo-audit-skill))  
> **Source Version**: `e313e429`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T21:43:24.080Z  
> **Learning ID**: `learn-github-seo-skills-seo-audit-skill`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): seo-skills/seo-audit-skill

> **Canonical Artifact**: `07_PROJECT_LEARNING/seo-skills-seo-audit-skill-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/seo-skills/seo-audit-skill](https://github.com/seo-skills/seo-audit-skill))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-12T21:43:23.967Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `seo-skills/seo-audit-skill`
- **Description**: A comprehensive SEO audit command-line tool with 332 audit rules across 20 categories. Analyze any website for SEO best practices, Core Web Vitals, security headers, structured data, accessibility, and more.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 1242 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src/browser-render.ts`
```
/**
 * Decide which browser work an audit does, from what the caller asked for.
 *
 * The browser render (headless Chrome, for Core Web Vitals, the rendered DOM
 * and the page's sub-resources) is the slow part of an audit: 8.6s with a cold
 * browser and 1.3s warm on a local page that audits in 0.4s without it, and
 * once per page under `--crawl`. So it runs only when asked for.
 *
 * The CLI (`--cwv`, `--mobile`, `--simulate-interaction`) and the dashboard's
 * run API both resolve their flags here. They used to decide separately, and
 * disagreed: the CLI rendered by default while the run form did not.
 */

/** What the caller asked for */
export interface BrowserRenderRequest {
  /**
   * Three states on purpose: `true` is `--cwv`, `false` is `--no-cwv`, and
   * `undefined` means the caller said nothing either way.
   */
  cwv?: boolean;
  /** `--mobile`: also render at a mobile viewport for the parity rules */
  mobile?: boolean;
  /** `--simulate-interaction`: click and scroll so INP can be measured */
  simulateInteraction?: boolean;
}

/** What the audit will actually do */
export interface BrowserRender {
  /** Render the page in a browser and measure Core Web Vitals */
  measureCwv: boolean;
  /** Render a second time at a mobile viewport. Never true without measureCwv. */
  mobile: boolean;
  /** Drive a synthetic interaction during the render. Never true without measureCwv. */
  simulateInteraction: boolean;
}

export function resolveBrowserRender(request: BrowserRenderRequest): BrowserRender {
  // `--mobile` and `--simulate-interaction` only mean something inside a render,
  // so asking for either asks for the render too. That keeps `audit --mobile`
  // doing what it did through 7.0.0. An explicit `--no-cwv` still wins.
  const wantsRenderedCheck = request.mobile === true || request.simulateInteraction === true;
  const measureCwv = request.cwv ?? wantsRenderedCheck;
  return {
    measureCwv,
    mobile: measureCwv && request.mobile === true,
    simulateInteraction: measureCwv && request.simulateInteraction === true,
  };
}

```

### Core Architecture Module: `src/render/axe.ts`
```
import type { RenderProbe } from './probes.js';

/** One axe rule that found problems on the page */
export interface AxeViolation {
  id: string;
  impact: 'minor' | 'moderate' | 'serious' | 'critical' | null;
  /** WCAG tags, such as wcag2aa or wcag143 */
  tags: string[];
  help: string;
  helpUrl: string;
  /** Elements affected */
  nodes: number;
  /** CSS selectors of the first few */
  targets: string[];
}

export interface AxeResult {
  version: string;
  violations: AxeViolation[];
}

let source: string | undefined;

/**
 * Runs axe-core in the rendered page: every rule except experimental and
 * deprecated ones, reporting violations only. "Needs review" results are
 * left out; they are noise as findings.
 */
export const AXE_PROBE: RenderProbe = {
  id: 'axe',
  family: 'accessibilityEngine',
  timeoutMs: 15_000,
  script: async () => {
    // Loaded on the first render only: 1.4 MB of script a static run never needs
    if (source === undefined) {
      // CommonJS: wrapped in `default` under ESM, bare under a CJS bundle
      const loaded = (await import('axe-core')) as unknown as { default?: { source: string }; source?: string };
      source = loaded.default?.source ?? loaded.source ?? '';
    }
    return `${source};
(async () => {
  const ids = axe.getRules()
    .filter((rule) => !rule.tags.includes('experimental') && !rule.tags.includes('deprecated'))
    .map((rule) => rule.ruleId);
  const result = await axe.run(document, { runOnly: { type: 'rule', values: ids }, resultTypes: ['violations'] });
  return {
    version: axe.version,
    violations: result.violations.map((v) => ({
      id: v.id,
      impact: v.impact || null,
      tags: v.tags.filter((tag) => /^wcag/.test(tag)),
      help: v.help,
      helpUrl: v.helpUrl,
      nodes: v.nodes.length,
      targets: v.nodes.slice(0, 5).map((node) => [].concat(node.target).join(' ')),
    })),
  };
})()`;
  },
};

```

### Core Architecture Module: `src/render/coverage.ts`
```
/**
 * How much of each script and stylesheet a page used during load.
 *
 * Read from Chromium's coverage through Playwright. Only the per-resource
 * totals travel on: a page's script sources are large and nothing downstream
 * needs them.
 */

export interface ResourceCoverage {
  url: string;
  /** Characters in the resource, a close stand-in for its uncompressed bytes */
  totalBytes: number;
  unusedBytes: number;
}

export interface CodeCoverage {
  js: ResourceCoverage[];
  css: ResourceCoverage[];
}

interface V8Range {
  startOffset: number;
  endOffset: number;
  count: number;
}

/**
 * Unused characters in a script from V8 block coverage.
 *
 * Ranges nest: a function's range holds its blocks' ranges, and a character's
 * state is the count of the innermost range around it. Sorted outer-first, a
 * stack of open ranges walks the script once.
 */
export function unusedFromBlockCoverage(functions: Array<{ ranges: V8Range[] }>): number {
  const ranges = functions
    .flatMap((f) => f.ranges)
    .sort((a, b) => a.startOffset - b.startOffset || b.endOffset - a.endOffset);
  let unused = 0;
  let position = 0;
  const open: V8Range[] = [];
  const credit = (range: V8Range, from: number, to: number) => {
    if (range.count === 0 && to > from) unused += to - from;
  };
  for (const range of ranges) {
    while (open.length > 0 && open[open.length - 1].endOffset <= range.startOffset) {
      const done = open.pop()!;
      credit(done, position, done.endOffset);
      position = Math.max(position, done.endOffset);
    }
    if (open.length > 0) credit(open[open.length - 1], position, range.startOffset);
    position = Math.max(position, range.startOffset);
    open.push(range);
  }
  while (open.length > 0) {
    const done = open.pop()!;
    credit(done, position, done.endOffset);
    position = Math.max(position, done.endOffset);
  }
  return unused;
}

/** Characters of a stylesheet no rule on the page matched */
export function unusedFromCssRanges(text: string, ranges: Array<{ start: number; end: number }>): number {
  const sorted = [...ranges].sort((a, b) => a.start - b.start);
  let used = 0;
  let reached = 0;
  for (const range of sorted) {
    const start = Math.max(range.start, reached);
    if (range.end > start) used += range.end - start;
    reached = Math.max(reached, range.end);
  }
  return Math.max(0, text.length - used);
}

```

### Core Architecture Module: `src/render/image-sizing.ts`
```
import type { RenderProbe } from './probes.js';

/** One rendered image: its natural pixels and the box it is shown in */
export interface ImageSizingEntry {
  /** `currentSrc`: the resource the browser chose, srcset included */
  src: string;
  naturalWidth: number;
  naturalHeight: number;
  /** Displayed box, CSS pixels */
  width: number;
  height: number;
}

/**
 * Reads every loaded, displayed <img>. Images not loaded yet (naturalWidth 0)
 * and those with no box are left out: there is nothing to compare.
 */
export const IMAGE_SIZING_PROBE: RenderProbe = {
  id: 'imageSizing',
  family: 'imageSizing',
  timeoutMs: 5000,
  script: `(() => {
    const out = [];
    for (const img of Array.from(document.images)) {
      if (!img.naturalWidth || !img.naturalHeight) continue;
      const box = img.getBoundingClientRect();
      if (box.width < 1 || box.height < 1) continue;
      const style = getComputedStyle(img);
      if (style.display === 'none' || style.visibility === 'hidden') continue;
      out.push({
        src: img.currentSrc || img.src,
        naturalWidth: img.naturalWidth,
        naturalHeight: img.naturalHeight,
        width: Math.round(box.width),
        height: Math.round(box.height),
      });
      if (out.length >= 500) break;
    }
    return out;
  })()`,
};

```

### Core Architecture Module: `src/render/probes.ts`
```
/**
 * Render probes: scripts run inside the rendered page that return JSON.
 *
 * Some checks need what only a browser knows: an image's displayed size, the
 * accessibility tree. A probe is a script string, so the CLI (Playwright's
 * `page.evaluate`) and the desktop app (`webContents.executeJavaScript`) run
 * the same code. Each result lands on `context.probes[id]`; a missing result
 * means the rule is not measured.
 */

import { IMAGE_SIZING_PROBE } from './image-sizing.js';
import { AXE_PROBE } from './axe.js';

/** What a fetcher can measure in the page; the web and desktop run pages show these */
export type ProbeFamily = 'imageSizing' | 'accessibilityEngine';

export interface RenderProbe {
  id: string;
  family: ProbeFamily;
  /**
   * JavaScript evaluated in the page; its value (a Promise is awaited) is the
   * result. A function supplies it lazily, for a script too large to build
   * when no render runs.
   */
  script: string | (() => Promise<string>);
  timeoutMs: number;
}

/** Every probe a render runs, in order */
export const RENDER_PROBES: RenderProbe[] = [IMAGE_SIZING_PROBE, AXE_PROBE];

/** Results by probe id; a probe that threw or timed out is absent */
export type ProbeResults = Record<string, unknown>;

/**
 * Run each probe through `evaluate`, one at a time, each within its timeout.
 * A failure leaves that probe's result out and the others still run.
 */
export async function runProbes(
  evaluate: (script: string) => Promise<unknown>,
  probes: RenderProbe[] = RENDER_PROBES
): Promise<ProbeResults> {
  const results: ProbeResults = {};
  for (const probe of probes) {
    let timer: ReturnType<typeof setTimeout> | undefined;
    try {
      const script = typeof probe.script === 'function' ? await probe.script() : probe.script;
      const value = await Promise.race([
        evaluate(script),
        new Promise((_, reject) => {
          timer = setTimeout(() => reject(new Error(`probe ${probe.id} timed out`)), probe.timeoutMs);
        }),
      ]);
      // Plain JSON only: what a rule reads must survive storage and IPC
      results[probe.id] = JSON.parse(JSON.stringify(value ?? null));
    } catch {
      // Absent: the rules that need it report not measured
    } finally {
      clearTimeout(timer);
    }
  }
  return results;
}

```

### Core Architecture Module: `src/rules/content/unrendered-markup.ts`
```
import type { AuditContext } from '../../types.js';
import { defineRule, pass, warn } from '../define-rule.js';
import { collectVisibleText } from './utils/visible-text.js';

/** Markdown that reached the reader as characters instead of formatting. */
const MARKDOWN = [
  /\*\*[^*\n]{1,120}\*\*/,
  /__[^_\n]{1,120}__/,
  /\[[^\]\n]{1,120}\]\((?:https?:\/\/|\/)[^)\s]+\)/,
  /!\[[^\]]*\]\([^)\s]+\)/,
];

const SAMPLE_LIMIT = 3;

/**
 * Rule: Unrendered Markdown in visible text
 *
 * A CMS that prints a Markdown field as text leaves **bold** and
 * [label](url) on the page. Text inside code and pre is ignored.
 */
export const unrenderedMarkupRule = defineRule({
  id: 'content-unrendered-markup',
  name: 'Unrendered Markup',
  description: 'Checks visible text for Markdown that was printed instead of rendered',
  category: 'content',
  weight: 6,
  run: (context: AuditContext) => {
    const samples: string[] = [];

    for (const chunk of collectVisibleText(context.$)) {
      const match = MARKDOWN.map((pattern) => chunk.match(pattern)?.[0]).find(Boolean);
      if (!match) continue;
      samples.push(match);
      if (samples.length >= SAMPLE_LIMIT) break;
    }

    if (samples.length === 0) {
      return pass('content-unrendered-markup', 'No unrendered Markdown in visible text', {
        samples: [],
      });
    }

    return warn(
      'content-unrendered-markup',
      `Visible text contains unrendered Markdown: ${samples.join('; ')}`,
      {
        samples,
        recommendation:
          'Render the field as HTML before publishing, or stop storing Markdown in a plain-text slot.',
      }
    );
  },
});

```

### Core Architecture Module: `src/rules/content/utils/pixel-width.ts`
```
/**
 * Approximate pixel width of text at standard SERP font size (~16px Arial)
 * Based on average character width measurements
 */
export function estimatePixelWidth(text: string): number {
  let width = 0;
  for (const char of text) {
    if (char === ' ') {
      width += 4;
    } else if (char >= 'A' && char <= 'Z') {
      width += 9.5;
    } else if (char >= 'a' && char <= 'z') {
      width += 7.5;
    } else if (char >= '0' && char <= '9') {
      width += 7.5;
    } else if (
      char === '.' ||
      char === ',' ||
      char === ':' ||
      char === ';' ||
      char === '!' ||
      char === '|' ||
      char === 'i' ||
      char === 'l' ||
      char === '1'
    ) {
      width += 4;
    } else if (
      char === 'm' ||
      char === 'w' ||
      char === 'M' ||
      char === 'W'
    ) {
      width += 11;
    } else {
      width += 7.5;
    }
  }
  return Math.round(width);
}

```

### Core Architecture Module: `src/rules/content/utils/stopwords.ts`
```
/**
 * Common English stopwords to exclude from keyword analysis
 * These words are too common to indicate keyword stuffing
 */
export const STOPWORDS = new Set([
  // Articles
  'a',
  'an',
  'the',
  // Conjunctions
  'and',
  'or',
  'but',
  'nor',
  'so',
  'yet',
  'for',
  // Prepositions
  'in',
  'on',
  'at',
  'to',
  'of',
  'with',
  'by',
  'from',
  'as',
  'into',
  'through',
  'during',
  'before',
  'after',
  'above',
  'below',
  'between',
  'under',
  'over',
  'out',
  'up',
  'down',
  'about',
  'against',
  'among',
  'around',
  // Pronouns
  'i',
  'me',
  'my',
  'myself',
  'we',
  'our',
  'ours',
  'ourselves',
  'you',
  'your',
  'yours',
  'yourself',
  'yourselves',
  'he',
  'him',
  'his',
  'himself',
  'she',
  'her',
  'hers',
  'herself',
  'it',
  'its',
  'itself',
  'they',
  'them',
  'their',
  'theirs',
  'themselves',
  'what',
  'which',
  'who',
  'whom',
  'this',
  'that',
  'these',
  'those',
  // Common verbs
  'is',
  'are',
  'was',
  'were',
  'be',
  'been',
  'being',
  'have',
  'has',
  'had',
  'having',
  'do',
  'does',
  'did',
  'doing',
  'will',
  'would',
  'could',
  'should',
  'may',
  'might',
  'must',
  'can',
  'shall',
  // Other common words
  'all',
  'each',
  'every',
  'both',
  'few',
  'more',
  'most',
  'other',
  'some',
  'such',
  'no',
  'not',
  'only',
  'own',
  'same',
  'than',
  'too',
  'very',
  'just',
  'also',
  'now',
  'here',
  'there',
  'when',
  'where',
  'why',
  'how',
  'any',
  'if',
  'then',
  'because',
  'while',
  'although',
  'though',
  'once',
  'until',
  'unless',
  'however',
  'therefore',
  // Numbers and misc
  'one',
  'two',
  'three',
  'first',
  'second',
  'new',
  'get',
  'make',
  'like',
  'even',
  'still',
  'well',
  'back',
  'way',
  'much',
  'many',
]);

/**
 * Interface chrome and technical tokens that leak into extracted body text.
 *
 * These are not prose and must never count as keywords. Sources include icon
 * font ligatures (`<i class="material-icons">settings</i>` renders its glyph
 * name as a text node), navigation labels, and file extensions.
 *
 * Deliberately excludes ambiguous words that are genuine topics for some sites
 * ("image", "search", "content", "video") — those are handled by the topical
 * term allowance in the keyword stuffing rule, not by filtering.
 */
export const WEB_BOILERPLATE = new Set([
  // URL and file fragments
  'com', 'www', 'http', 'https', 'html', 'htm', 'php', 'aspx',
  'svg', 'png', 'jpg', 'jpeg', 'gif', 'webp', 'ico', 'pdf',
  // Icon font ligatures and markup leftovers
  'icon', 'icons', 'logo', 'img', 'div', 'span', 'href', 'src',
  // Navigation and control chrome
  'menu', 'nav', 'navbar', 'navigation', 'sidebar', 'breadcrumb',
  'toggle', 'dropdown', 'modal', 'popup', 'overlay', 'widget',
  'login', 'logout', 'signin', 'signup', 'register', 'submit',
  'button', 'close', 'expand', 'collapse', 'skip',
  // Boilerplate footer and consent text
  'cookie', 'cookies', 'copyright', 'reserved', 'disclaimer',
  'newsletter', 'subscribe', 'unsubscribe',
]);

/**
 * Check if a word is a stopword
 */
export function isStopword(word: string): boolean {
  return STOPWORDS.has(word.toLowerCase());
}

/**
 * Filter words down to those eligible for keyword frequency analysis.
 *
 * Stricter than getContentWords: also drops interface chrome and enforces a
 * minimum length, since 1-2 character tokens are almost always markup noise.
 */
export function getKeywordWords(words: string[], minLength = 3): string[] {
  return words.filter((word) => {
    const w = word.toLowerCase();
    return w.length >= minLength && !STOPWORDS.has(w) && !WEB_BOILERPLATE.has(w);
  });
}

/**
 * Remove stopwords from an array of words
 */
export function removeStopwords(words: string[]): string[] {
  return words.filter((word) => !isStopword(word));
}

/**
 * Filter words to only include content words (non-stopwords)
 * Also filters out very short words (< 2 chars)
 */
export function getContentWords(words: string[]): string[] {
  return words.filter((word) => word.length >= 2 && !isStopword(word));
}

```

### Core Architecture Module: `src/rules/content/utils/syllable-counter.ts`
```
/**
 * Count syllables in a word using simplified English rules
 * Based on CMU pronunciation dictionary heuristics
 */
export function countSyllables(word: string): number {
  word = word.toLowerCase().trim();

  // Handle empty or very short words
  if (word.length === 0) return 0;
  if (word.length <= 3) return 1;

  // Remove trailing 'e' (silent e)
  let processed = word;
  if (processed.endsWith('e') && !processed.endsWith('le')) {
    processed = processed.slice(0, -1);
  }

  // Handle -le endings (e.g., "table" has 2 syllables)
  if (word.endsWith('le') && word.length > 2) {
    const charBeforeLe = word[word.length - 3];
    if (!/[aeiouy]/.test(charBeforeLe)) {
      // consonant + le = extra syllable
      processed = word.slice(0, -2);
    }
  }

  // Handle -ed endings
  if (word.endsWith('ed') && word.length > 3) {
    const charBeforeEd = word[word.length - 3];
    // -ted, -ded add a syllable; others are silent
    if (charBeforeEd !== 't' && charBeforeEd !== 'd') {
      processed = word.slice(0, -2);
    }
  }

  // Count vowel groups
  const vowelGroups = processed.match(/[aeiouy]+/g);
  let count = vowelGroups ? vowelGroups.length : 1;

  // Adjust for le ending we handled earlier
  if (word.endsWith('le') && word.length > 2) {
    const charBeforeLe = word[word.length - 3];
    if (!/[aeiouy]/.test(charBeforeLe)) {
      count++;
    }
  }

  // Minimum 1 syllable per word
  return Math.max(1, count);
}

/**
 * Calculate Flesch-Kincaid Reading Ease score
 * Score = 206.835 - 1.015 * (words/sentences) - 84.6 * (syllables/words)
 *
 * Score interpretation:
 * - 90-100: Very Easy (5th grade)
 * - 80-90: Easy (6th grade)
 * - 70-80: Fairly Easy (7th grade)
 * - 60-70: Standard (8th-9th grade) - TARGET
 * - 50-60: Fairly Difficult (10th-12th grade)
 * - 30-50: Difficult (college)
 * - 0-30: Very Difficult (college graduate)
 */
export function calculateFleschKincaid(
  words: string[],
  sentenceCount: number
): number {
  if (words.length === 0 || sentenceCount === 0) return 0;

  const totalSyllables = words.reduce(
    (sum, word) => sum + countSyllables(word),
    0
  );

  const avgSentenceLength = words.length / sentenceCount;
  const avgSyllablesPerWord = totalSyllables / words.length;

  const score =
    206.835 - 1.015 * avgSentenceLength - 84.6 * avgSyllablesPerWord;

  // Clamp to 0-100 range
  return Math.max(0, Math.min(100, score));
}

/**
 * Get reading level description based on Flesch-Kincaid score
 */
export function getReadingLevelDescription(score: number): string {
  if (score >= 90) return 'Very Easy (5th grade)';
  if (score >= 80) return 'Easy (6th grade)';
  if (score >= 70) return 'Fairly Easy (7th grade)';
  if (score >= 60) return 'Standard (8th-9th grade)';
  if (score >= 50) return 'Fairly Difficult (10th-12th grade)';
  if (score >= 30) return 'Difficult (college level)';
  return 'Very Difficult (college graduate)';
}

```

### Core Architecture Module: `src/rules/content/utils/text-extractor.ts`
```
import type { CheerioAPI } from 'cheerio';

/** Elements that are not the page's main content: code, chrome, hidden copy */
export const NON_CONTENT_SELECTOR =
  'script, style, noscript, nav, footer, header, aside, ' +
  '[role="navigation"], [role="banner"], [role="contentinfo"], ' +
  '[aria-hidden="true"], .nav, .navigation, .footer, .header, .sidebar';

/**
 * Extract readable text content from page body
 * Excludes: scripts, styles, navigation, headers, footers
 */
export function extractMainContent($: CheerioAPI): string {
  // Clone to avoid modifying original
  const body = $('body').clone();

  // Remove non-content elements
  body.find(NON_CONTENT_SELECTOR).remove();

  return body.text().trim();
}

/**
 * Matches URLs, bare domains and email addresses.
 *
 * Tokenizing these produces meaningless fragments: "dailyadvent.com" becomes
 * ["dailyadvent", "com"], which inflates "com" into a top keyword on any page
 * that prints its own domain a few times.
 */
const URL_PATTERN =
  /\bhttps?:\/\/\S+|\bwww\.\S+|\b[a-z0-9][a-z0-9-]*(?:\.[a-z0-9-]+)*\.(?:com|org|net|io|co|ai|app|dev|tv|me|info|biz|edu|gov|mil|int|eu|uk|de|fr|es|it|nl|ru|jp|cn|br|in|au|ca|ch|se|no|fi|dk|pl|tr)\b(?:\/\S*)?/gi;

const EMAIL_PATTERN = /\b[^\s@]+@[^\s@]+\.[a-z]{2,}\b/gi;

/**
 * Remove URLs, bare domains and emails from text.
 *
 * Only used for keyword frequency analysis — word counts and readability
 * scores still count URLs as text, which is the correct behaviour there.
 */
export function stripUrls(text: string): string {
  return text.replace(EMAIL_PATTERN, ' ').replace(URL_PATTERN, ' ');
}

/**
 * Tokenize text into words
 *
 * A word is a run of letters, combining marks, digits or `_`, in any script.
 * `\w` is ASCII-only in JavaScript, so the old `[^\w\s]` deleted every
 * Cyrillic letter and cut accented words in two: a 400-word Russian page
 * counted as 18 words (issue #17). Plain ASCII text tokenizes exactly as before.
 */
export function tokenize(text: string): string[] {
  return text
    .toLowerCase()
    .replace(/[^\p{L}\p{M}\p{N}_\s]/gu, ' ')
    .split(/\s+/)
    .filter((word) => word.length > 0);
}

/** The page's declared language (`<html lang>`), lowercased, or null */
export function declaredLanguage($: CheerioAPI): string | null {
  const lang = ($('html').attr('lang') ?? '').trim().toLowerCase();
  return lang || null;
}

/** Share of words below which a page is not read as English */
const ENGLISH_ASCII_SHARE = 0.9;

/**
 * Whether measures calibrated for English apply to this page: the Flesch
 * reading-ease formula and the English stopword list.
 *
 * A declared language other than English (`ru`, `es`, `pt-BR`) settles it.
 * Otherwise the words decide: English text is almost entirely ASCII, so a page
 * is read as English when at least 90% of its words are. That also catches a
 * Russian page whose template says `lang="en"`.
 */
export function readsAsEnglish($: CheerioAPI, words: string[]): boolean {
  const lang = declaredLanguage($);
  if (lang && lang !== 'en' && !lang.startsWith('en-')) return false;
  if (words.length === 0) return true;
  const ascii = words.filter((word) => /^[\x00-\x7f]+$/.test(word)).length;
  return ascii / words.length >= ENGLISH_ASCII_SHARE;
}

/**
 * Count words in text
 */
export function countWords(text: string): number {
  return tokenize(text).length;
}

/**
 * Count sentences in text
 * Splits on sentence-ending punctuation
 */
export function countSentences(text: string): number {
  const sentences = text.split(/[.!?]+/).filter((s) => s.trim().length > 0);
  return Math.max(1, sentences.length);
}

/**
 * Calculate word frequency map
 * Returns map of word -> count
 */
export function getWordFrequency(words: string[]): Map<string, number> {
  const frequency = new Map<string, number>();
  for (const word of words) {
    const count = frequency.get(word) || 0;
    frequency.set(word, count + 1);
  }
  return frequency;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #20** (2026-12-09): **[CHORE] drop unused scripts and stale comments**
  *Symptoms*: 

- **Issue #17** (2026-12-05): **Word count / readability ignore non-Latin text: Cyrillic pages reported as 'extremely thin' (18 words)**
  *Symptoms*: **Version:** @seomator/seo-audit 8.0.1  **Problem** `tokenize()` in `src/rules/content/utils/text-extractor.ts` strips everything matched by `/[^\w\s]/g`. In JavaScript `\w` is ASCII-only, so every Cyrillic letter is removed and Russian words disappear entirely. Accented Latin letters (á, é, ñ, ü) are removed too, so Spanish/French/German words get split in two.  **Effect on a real site** Russian pages with 400-500 words of body text are reported by `content-word-count` as "Extremely thin content: 18 words" (only the Latin tokens like "AI", "CRM", "SEO" survive). The same tokenizer feeds `content-thin-vs-site`, reading level and keyword density, so those are wrong for any non-English page.  **Suggested fix** Use Unicode-aware classes:  ```js function tokenize(text) {   return text.toLowerCase().replace(/[^\p{L}\p{N}\s]/gu, " ").split(/\s+/).filter(Boolean); } ```  (and the same `\p{L}` approach anywhere else `\w` is used to detect words).  **Repro** `seomator audit https://bookedlocalai.com/ru/services --format llm` -> `content-word-count` fails with 18 words; the page has ~400 Russian words.  Thanks for the tool!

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

### Incident Patch 1: `3b17ab00` (2026-12-09)
**Commit Message**: fix(desktop): load a blank page before setting the render window's viewport

A new hidden window has no renderer until its first navigation, and
enabling device emulation on it crashed the main process the moment a
desktop audit with Core Web Vitals rendered its first page. The window
now loads about:blank first, then sets the 1280x720 viewport, which
holds through the navigation to the audited page.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +6/-0)
```diff
@@ -7,6 +7,12 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ## [Unreleased]
 
+### Fixed
+
+- **Desktop audits with Core Web Vitals on no longer close the app.** The
+  window that renders a page set its viewport before it had loaded anything;
+  it now loads a blank page first.
+
 ## [8.1.0] - 2026-12-08
 
 ### Added
```

**File**: `electron/main/electron-fetcher.ts` (modified, +15/-10)
```diff
@@ -49,18 +49,23 @@ export async function fetchPageWithBrowserWindow(
       backgroundThrottling: false,
     },
   });
-  // The layout Playwright renders: 1280x720 at a pixel ratio of 1, whatever
-  // the display, so axe and the image-size probe see the same boxes
-  win.webContents.enableDeviceEmulation({
-    screenPosition: 'desktop',
-    screenSize: { width: 1280, height: 720 },
-    viewPosition: { x: 0, y: 0 },
-    viewSize: { width: 1280, height: 720 },
-    deviceScaleFactor: 1,
-    scale: 1,
-  });
 
   try {
+    // A new window has no renderer until its first navigation, and setting
+    // emulation on a window with no renderer crashes Electron 40's main
+    // process. A blank page gives it one before the viewport is set.
+    await win.loadURL('about:blank');
+    // The layout Playwright renders: 1280x720 at a pixel ratio of 1, whatever
+    // the display, so axe and the image-size probe see the same boxes
+    win.webContents.enableDeviceEmulation({
+      screenPosition: 'desktop',
+      screenSize: { width: 1280, height: 720 },
+      viewPosition: { x: 0, y: 0 },
+      viewSize: { width: 1280, height: 720 },
+      deviceScaleFactor: 1,
+      scale: 1,
+    });
+
     const startTime = performance.now();
 
     // Navigate to the URL
```

---

### Incident Patch 2: `6e7fd3f7` (2026-12-10)
**Commit Message**: fix(rules): reword seven rule names

core-canonical-external, core-canonical-multiple, crawl-canonical-loop,
crawl-hreflang-disallowed-target, i18n-hreflang-incoming-invalid,
i18n-hreflang-x-default and js-description-modified get new display
names, and the rules reference follows. Rule IDs, checks and scoring are
unchanged. The 8.1.0 section is dated today and lists the desktop fix.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +8/-7)
```diff
@@ -7,13 +7,7 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ## [Unreleased]
 
-### Fixed
-
-- **Desktop audits with Core Web Vitals on no longer close the app.** The
-  window that renders a page set its viewport before it had loaded anything;
-  it now loads a blank page first.
-
-## [8.1.0] - 2026-12-08
+## [8.1.0] - 2026-12-10
 
 ### Added
 
@@ -50,6 +44,9 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
 
 ### Fixed
 
+- **Desktop audits with Core Web Vitals on no longer close the app.** The
+  window that renders a page set its viewport before it had loaded anything;
+  it now loads a blank page first.
 - **The Mac app's window controls are round again** on macOS 26 and later.
   The app no longer moves them to a fixed position, which assumed the smaller
   controls of earlier macOS and drew them out of round. The mounted disk image
@@ -76,6 +73,10 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
   446px, so nothing scrolls. The desktop app, which cannot run mobile parity or
   simulated interaction, says so in one line instead of two disabled options.
   The same form serves the desktop app and the `seomator serve` dashboard.
+- **Seven rule names are reworded**, for example `crawl-canonical-loop` is now
+  "Circular Canonical Chain" and `core-canonical-multiple` "Canonical Declared
+  More Than Once". Rule IDs, checks and scoring are unchanged, so configs and
+  CI gates keep working; only the names shown in reports differ.
 - **The crawler's User-Agent** now links to the npm page:
   `SEOmatorBot/3.0 (+https://www.npmjs.com/package/@seomator/seo-audit)`.
   A firewall rule matching the old GitHub URL needs updating.
```

**File**: `docs/SEO-AUDIT-RULES.md` (modified, +7/-7)
```diff
@@ -118,9 +118,9 @@ Essential SEO checks for meta tags, canonical URLs, H1 headings, and indexing di
 | `core-canonical-to-noindex` | Canonical and Noindex Conflict | 7 | warn | Warns when a noindex page has a canonical pointing to a different URL |
 | `core-canonical-outside-head` | Canonical Outside Head | 8 | fail | Detects `<link rel="canonical">` elements placed outside the `<head>` |
 | `core-canonical-attributes` | Canonical Attributes | 7 | warn/fail | Checks canonical elements carry only `rel` and `href` attributes |
-| `core-canonical-multiple` | Multiple Canonical Tags | 6 | warn/fail | Detects multiple canonical elements in the HTML and whether they agree |
+| `core-canonical-multiple` | Canonical Declared More Than Once | 6 | warn/fail | Detects multiple canonical elements in the HTML and whether they agree |
 | `core-robots-directive-mismatch` | Robots Directive Mismatch | 5 | warn/fail | Checks robots directives in meta tags and the X-Robots-Tag header are consistent |
-| `core-canonical-external` | Canonical Points To External URL | 1 | pass only | Reports when the canonical URL points to a different host (insight; legitimate for syndication) |
+| `core-canonical-external` | Canonical on Another Host | 1 | pass only | Reports when the canonical URL points to a different host (insight; legitimate for syndication) |
 | `core-unavailable-after` | Unavailable-After Date | 10 (advisory) | warn/fail | Checks robots `unavailable_after` dates: a past date removes the page from search results |
 | `core-obsolete-robots-directives` | Obsolete Robots Directives | 2 (advisory) | warn | Flags robots directives no search engine reads any more (`noodp`, `noydir`) |
 | `core-canonical-fragment` | Canonical Without Fragment | 5 (advisory) | warn | Checks that the canonical URL has no `#fragment`, which search engines ignore |
@@ -704,10 +704,10 @@ The cross-page rules (`crawl-sitemap-orphan-urls`, `crawl-pagination-isolated`,
 | `crawl-canonical-to-noindex` | Canonical Points To Noindex URL | 8 | fail | Canonical target is itself noindex (requires --crawl) |
 | `crawl-canonical-to-disallowed` | Canonical Points To Disallowed URL | 8 | fail | Canonical target is disallowed by robots.txt (requires --crawl) |
 | `crawl-canonical-chain` | Canonical Chain | 6 | warn | Canonical target is itself canonicalized elsewhere (requires --crawl) |
-| `crawl-canonical-loop` | Canonical Loop | 8 | fail | Canonical targets form a loop with no final destination (requires --crawl) |
+| `crawl-canonical-loop` | Circular Canonical Chain | 8 | fail | Canonical targets form a loop with no final destination (requires --crawl) |
 | `crawl-hreflang-to-noindex` | Hreflang To Noindex URLs | 8 | fail | Outgoing hreflang annotations point to noindex URLs (requires --crawl) |
 | `crawl-hreflang-to-disallowed` | Hreflang To Disallowed URLs | 7 | fail | Outgoing hreflang annotations point to robots.txt-disallowed URLs (requires --crawl) |
-| `crawl-hreflang-disallowed-target` | Disallowed URL Has Incoming Hreflang | 7 | fail | Other pages point hreflang at this robots.txt-disallowed page (requires --crawl) |
+| `crawl-hreflang-disallowed-target` | Hreflang Points at a Robots-Blocked Page | 7 | fail | Other pages point hreflang at this robots.txt-disallowed page (requires --crawl) |
 | `crawl-hreflang-incoming-conflict` | Conflicting Incoming Hreflang Annotations | 7 | fail | Other crawled pages annotate this URL with different hreflang codes (requires --crawl) |
 | `crawl-hreflang-reciprocity` | Hreflang Reciprocity | 6 | warn | Crawled hreflang targets do not annotate this page in return (requires --crawl) |
 | `crawl-isolated-url` | Isolated URL | 8 | fail | URL reachable only via canonicals, redirects, the sitemap, noindex,follow paths, or other isolated URLs (requires --crawl) |
@@ -1025,7 +1025,7 @@ Compares the served HTML with the DOM after JavaScript runs, and checks the rend
 | `js-canonical-mismatch` | Canonical Mismatch (Raw vs Rendered) | 10 | fail | Canonical differs between HTML source and rendered DOM (requires render; not measured without --cwv) |
 | `js-noindex-mismatch` | Noindex/Nofollow Mismatch (Raw vs Rendered) | 10 | fail | Noindex or nofollow in `<meta name="robots">` differs between source and rendered DOM (requires render; not measured without --cwv) |
 | `js-title-modified` | Title Modified by JavaScript | 8 | warn | JavaScript modifies title after initial load (requires render; not measured without --cwv) |
-| `js-description-modified` | Meta Description Modified by JavaScript | 7 | warn | JavaScript modifies description after initial load (requires render; not measured without --cwv) |
+| `js-description-modified` | Meta Description Changed After Rendering | 7 | warn | JavaScript modifies description after initial load (requires render; not measured without --cwv) |
 | `js-h1-modified` | H1 Modified by JavaScript | 7 | warn | JavaScript modifies H1 after initial load (requires render; not measured without --cwv)
```

**File**: `src/rules/core/canonical-external.ts` (modified, +1/-1)
```diff
@@ -3,7 +3,7 @@ import { defineRule, pass } from '../define-rule.js';
 
 export const canonicalExternalRule = defineRule({
   id: 'core-canonical-external',
-  name: 'Canonical Points To External URL',
+  name: 'Canonical on Another Host',
   description:
     'Reports when the canonical URL points to a different host (legitimate for syndication, worth verifying)',
   category: 'core',
```

**File**: `src/rules/core/canonical-multiple.ts` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ function normalizeUrl(url: string): string {
 
 export const canonicalMultipleRule = defineRule({
   id: 'core-canonical-multiple',
-  name: 'Multiple Canonical Tags',
+  name: 'Canonical Declared More Than Once',
   description: 'Checks for multiple <link rel="canonical"> elements in the HTML and whether they agree',
   category: 'core',
   weight: 6,
```

**File**: `src/rules/crawl/canonical-loop.ts` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ import { walkCanonical } from './site-page-utils.js';
 
 export const canonicalLoopRule = defineRule({
   id: 'crawl-canonical-loop',
-  name: 'Canonical Loop',
+  name: 'Circular Canonical Chain',
   description: 'Checks that following canonical targets does not loop back to a visited URL',
   category: 'crawl',
   weight: 8,
```

**File**: `src/rules/crawl/hreflang-disallowed-target.ts` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ import { getOwnPageInfo } from './site-page-utils.js';
 
 export const hreflangDisallowedTargetRule = defineRule({
   id: 'crawl-hreflang-disallowed-target',
-  name: 'Disallowed URL Has Incoming Hreflang',
+  name: 'Hreflang Points at a Robots-Blocked Page',
   description: 'Checks that no other page points hreflang annotations at this robots.txt-disallowed page',
   category: 'crawl',
   weight: 7,
```

**File**: `src/rules/i18n/hreflang-incoming-invalid.ts` (modified, +1/-1)
```diff
@@ -4,7 +4,7 @@ import { isHreflangCode } from './language-tag.js';
 
 export const hreflangIncomingInvalidRule = defineRule({
   id: 'i18n-hreflang-incoming-invalid',
-  name: 'Invalid Incoming Hreflang Annotations',
+  name: 'Hreflang to This Page Uses Invalid Codes',
   description:
     'Checks that hreflang annotations from other crawled pages targeting this URL use valid language/region codes',
   category: 'i18n',
```

**File**: `src/rules/i18n/hreflang-x-default.ts` (modified, +1/-1)
```diff
@@ -3,7 +3,7 @@ import { defineRule, pass } from '../define-rule.js';
 
 export const hreflangXDefaultRule = defineRule({
   id: 'i18n-hreflang-x-default',
-  name: 'Hreflang Annotation Also X-Default',
+  name: 'Language Alternate Same as x-default',
   description:
     'Reports when an hreflang language annotation targets the same URL as x-default',
   category: 'i18n',
```

---

### Incident Patch 3: `ef3bf3bf` (2026-12-11)
**Commit Message**: fix(mobile): read an image's width attribute as its size, and count each image once

Without a render, mobile-horizontal-scroll took width="1200" on an
<img> for an image drawn 1,200 px wide unless an inline style said
otherwise. Next.js <Image> writes the file's width and height and a
srcset, and the stylesheet keeps the image inside the screen, so on a
3,900-page Next.js crawl the rule failed 575 pages and warned on 3,267
while a 390 px render of six templates showed no page wider than the
screen. A width and height on an image reserve its space while it loads
(web.dev, "Optimize Cumulative Layout Shift").

An image with a srcset or sizes is now read as a responsive image and
not flagged. Wide images and iframes were also counted twice, once among
all [width] elements and again by their own checks, so two images
reached the fail line; the generic check now leaves them to their own.
A wide image with no srcset, sizes or inline max-width is still flagged,
and a render, when one runs, still measures the page's real width.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `CHANGELOG.md` (modified, +8/-0)
```diff
@@ -38,6 +38,14 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0
   after the crawl had finished. The text is unchanged. A report written with
   `-o` goes to a temporary file first and is renamed into place, so a run that
   fails part way leaves no cut-off report.
+- **`mobile-horizontal-scroll` no longer fails pages for images that only
+  state their size.** Without a browser render, an image with a `srcset` or
+  `sizes` is read as a responsive image: its `width` attribute is the file's
+  size, which reserves its space while it loads, and the stylesheet sets how
+  wide it is drawn. Next.js `<Image>` writes both, so every such page was
+  flagged. Each wide image or iframe was also counted twice, so two images
+  failed a page; each is now counted once. A render, when one runs, still
+  measures the page's real width.
 
 ## [8.1.0] - 2026-12-10
 
```

**File**: `src/rules/mobile/horizontal-scroll.ts` (modified, +10/-4)
```diff
@@ -60,8 +60,9 @@ export const horizontalScrollRule = defineRule({
       }
     });
 
-    // Check width attributes on elements
-    $('[width]').each((_, el) => {
+    // Check width attributes on elements. Images and iframes have checks of
+    // their own below; counting them here as well put each one in twice.
+    $('[width]').not('img, iframe').each((_, el) => {
       const $el = $(el);
       const width = $el.attr('width');
 
@@ -87,11 +88,16 @@ export const horizontalScrollRule = defineRule({
       const style = $el.attr('style') || '';
       const width = $el.attr('width');
 
-      // Check if image has responsive constraint
+      // Check if image has responsive constraint. An image with a srcset or
+      // sizes is a responsive image: its width attribute is the file's size,
+      // given so the page can reserve the space (web.dev, "Optimize
+      // Cumulative Layout Shift"), and its drawn width comes from the
+      // stylesheet, which this rule cannot read.
       const hasMaxWidth = style.includes('max-width');
       const hasWidth100 = style.includes('width: 100%') || style.includes('width:100%');
+      const isResponsiveImage = $el.attr('srcset') !== undefined || $el.attr('sizes') !== undefined;
 
-      if (!hasMaxWidth && !hasWidth100) {
+      if (!hasMaxWidth && !hasWidth100 && !isResponsiveImage) {
         // Check if image has fixed large width
         if (width && !width.includes('%')) {
           const numWidth = parseInt(width, 10);
```

**File**: `src/rules/mobile/mobile.regression-1.test.ts` (added, +66/-0)
```diff
@@ -0,0 +1,66 @@
+// Regression: mobile-horizontal-scroll failed pages whose images only state their size
+// Found on a 3,900-page Next.js site crawl, 2026-12-10
+//
+// Next.js <Image> writes the image's intrinsic width="1200" height="800" and a
+// srcset, and the site's CSS keeps the image inside the screen. Read from the
+// HTML alone, the rule took each such image for one wider than a phone, and
+// counted it twice: once among all [width] elements and again among images.
+// Two images reached the "3 critical issues" fail line, so 575 pages failed
+// and 3,267 warned, while a 390 px render of six templates showed no page
+// wider than the screen. A width and height on an image are how a page
+// reserves its space before it loads (web.dev, "Optimize Cumulative Layout
+// Shift"), not a request to draw it at that width.
+import { describe, it, expect } from 'vitest';
+import { createTestContext } from '../test-context.js';
+import { horizontalScrollRule } from './horizontal-scroll.js';
+
+function page(body: string): string {
+  return `<html><head><meta name="viewport" content="width=device-width, initial-scale=1"></head><body>${body}</body></html>`;
+}
+
+async function run(body: string) {
+  return horizontalScrollRule.run(createTestContext(page(body)));
+}
+
+const NEXT_IMAGE = (name: string) =>
+  `<img alt="${name}" width="1200" height="800" decoding="async" style="color:transparent" ` +
+  `srcset="/_next/image?url=%2F${name}.png&w=1200&q=75 1x, /_next/image?url=%2F${name}.png&w=3840&q=75 2x" ` +
+  `src="/_next/image?url=%2F${name}.png&w=3840&q=75">`;
+
+describe('mobile-horizontal-scroll reads an image width as its size, not its drawn width', () => {
+  it('passes a page of Next.js images that carry a srcset', async () => {
+    const result = await run(NEXT_IMAGE('hero') + NEXT_IMAGE('feature') + NEXT_IMAGE('logo-wall'));
+    expect(result.status).toBe('pass');
+  });
+
+  it('passes an image whose srcset and sizes let the browser pick its width', async () => {
+    const result = await run(
+      '<img src="a.jpg" width="1600" height="900" srcset="a-640.jpg 640w, a-1600.jpg 1600w" sizes="100vw" alt="a">'
+    );
+    expect(result.status).toBe('pass');
+  });
+
+  it('still flags a wide image with no srcset or sizes, once', async () => {
+    const result = await run('<img src="big.jpg" width="1200">');
+    expect(result.status).toBe('warn');
+    expect(result.details?.totalIssues).toBe(1);
+  });
+
+  it('counts a wide iframe once', async () => {
+    const result = await run('<iframe src="https://www.youtube.com/embed/x" width="800" height="450"></iframe>');
+    expect(result.status).toBe('warn');
+    expect(result.details?.totalIssues).toBe(1);
+  });
+
+  it('does not fail two wide images without srcset that it used to count four times', async () => {
+    const result = await run('<img src="a.jpg" width="1200"><img src="b.jpg" width="1200">');
+    expect(result.status).toBe('warn');
+    expect(result.details?.totalIssues).toBe(2);
+  });
+
+  it('still flags other elements with a wide width attribute', async () => {
+    const result = await run('<table width="900"><tr><td>wide</td></tr></table>');
+    expect(result.status).toBe('warn');
+    expect((result.details?.issues as Array<{ cause: string }>)[0].cause).toBe('width="900"');
+  });
+});
```

#### Recent Merged Pull Requests:
- **PR #20** (2026-12-09): [CHORE] drop unused scripts and stale comments (@oguz3)
- **PR #16** (2026-11-19): fix: resolve dashboard and fix queue QA findings (@aeelbeyoglu)
- **PR #15** (2026-11-18): v8.0.0 Audits you can gate CI and agents on: polite crawls, real broken-link checks, internal link strength and your own checks, in the new SEOmator look (@aeelbeyoglu)
- **PR #13** (2026-09-04): chore(release): 4.0.0 (@aeelbeyoglu)
- **PR #12** (2026-09-04): docs: document the dashboard in CLAUDE.md, correct where ui/ lives (@aeelbeyoglu)
- **PR #11** (2026-09-04): Release 2: the visual pass, and six defects it uncovered (@aeelbeyoglu)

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

## X. desktop): load a blank page before setting the render window's viewport

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in seo-skills/seo-audit-skill. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3b17ab00`: desktop): load a blank page before setting the render window's viewport. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
### Fixed

- **Desktop audits with Core Web Vitals on no longer close the app.** The
  window that renders a page set its viewport before it had loaded anything;
  it now loads a blank page first.

```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3b17ab00` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

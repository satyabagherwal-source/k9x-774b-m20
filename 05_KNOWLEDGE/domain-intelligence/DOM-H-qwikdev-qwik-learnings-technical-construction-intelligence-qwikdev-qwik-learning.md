# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: qwikdev-qwik-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "qwikdev-qwik-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T23:08:30.661Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-qwikdev-qwik-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [qwikdev-qwik-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T23:08:30.661Z`  
> **Learning ID**: `LEARN-EVO-qwikdev-qwik-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from qwikdev-qwik-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/qwikdev-qwik-learnings.md`  
> **Source**: github ([https://github.com/QwikDev/qwik](https://github.com/QwikDev/qwik))  
> **Source Version**: `06cb7ae7`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T23:08:21.163Z  
> **Learning ID**: `learn-github-qwikdev-qwik`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): QwikDev/qwik

> **Canonical Artifact**: `07_PROJECT_LEARNING/qwikdev-qwik-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/QwikDev/qwik](https://github.com/QwikDev/qwik))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T23:08:21.038Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `QwikDev/qwik`
- **Description**: Instant-loading web apps, without effort
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 22083 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, Cargo.toml, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `e2e/adapters-e2e/src/routes/service-worker.ts`
```
import { greeting } from '~/greeting';

export declare const self: ServiceWorkerGlobalScope;

self.addEventListener('message', (event) => {
  event.ports[0].postMessage(greeting());
});

```

### Core Architecture Module: `e2e/adapters-e2e/src/routes/worker/index.tsx`
```
import { component$, useSignal, useTask$ } from '@qwik.dev/core';
import { type DocumentHead } from '@qwik.dev/router';
import { worker$ } from '@qwik.dev/core/worker';

const serverWorker = worker$(() => {
  return 'hello from worker';
});

export default component$(() => {
  const result = useSignal('pending');

  useTask$(async () => {
    result.value = await serverWorker();
  });

  return (
    <>
      <h1>Worker page</h1>
      <div id="worker-server-result">{result.value}</div>
    </>
  );
});

export const head: DocumentHead = {
  title: 'Worker page',
};

```

### Core Architecture Module: `e2e/preloader-e2e/utils/app.ts`
```
import { readFileSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath } from 'node:url';
import { brotliCompressSync } from 'node:zlib';

export const APP_DIR = join(
  dirname(fileURLToPath(import.meta.url)),
  '../../qwik-e2e/apps/preloader-test'
);
export const PORT = 4318;
export const ORIGIN = `https://localhost:${PORT}`;

type Manifest = {
  preloader?: string;
  bundleGraphAsset?: string;
  bundles: Record<string, { origins?: string[]; symbols?: string[]; imports?: string[] }>;
  symbols: Record<string, { ctxName?: string; ctxKind?: string; displayName?: string }>;
  mapping: Record<string, string>;
};

let manifest: Manifest | undefined;

export const getManifest = (): Manifest =>
  (manifest ||= JSON.parse(readFileSync(join(APP_DIR, 'dist/q-manifest.json'), 'utf8')));

export const getCoreBundle = () => {
  const { bundles } = getManifest();
  const coreBundle = Object.keys(bundles).find((file) =>
    bundles[file].origins?.some((origin) => /\/core(\.prod|\.min)?\.qwik\.mjs$/.test(origin))
  );
  if (!coreBundle) {
    throw new Error('No bundle in q-manifest.json holds core');
  }
  return coreBundle;
};

const SYMBOL_HASH = /_[A-Za-z0-9]{11}\.js$/;

const labelOrigin = (origin: string) =>
  origin
    .replace(/^src\/components\/fixtures\//, '')
    .replace(/^src\//, '')
    .replace(SYMBOL_HASH, '');

export const bundleFile = (url: string) => new URL(url).pathname.replace(/^\/build\//, '');

export const labelRequest = (url: string) => {
  const { pathname, search } = new URL(url);
  if (pathname.endsWith('-bundle-graph.json')) {
    return 'bundle-graph.json';
  }
  if (!pathname.startsWith('/build/')) {
    return `${pathname}${search}`;
  }
  const file = bundleFile(url);
  const origins = getManifest().bundles[file]?.origins;
  if (!origins?.length || !origins.every((origin) => origin.startsWith('src/'))) {
    return file;
  }
  return [...new Set(origins.map(labelOrigin))].sort().join(' + ');
};

export const chunkComesFrom = (url: string, paths: string[]) => {
  const origins = getManifest().bundles[bundleFile(url)]?.origins ?? [];
  return origins.some((origin) => paths.some((path) => origin.startsWith(path)));
};

export const chunkHoldsModule = (url: string, path: string) =>
  !!getManifest().bundles[bundleFile(url)]?.origins?.includes(path);

export const chunkHoldsSegmentsFrom = (url: string, paths: string[]) =>
  chunkComesFrom(url, paths) && !!getManifest().bundles[bundleFile(url)]?.symbols?.length;

const chunkHasSymbolOf = (url: string, ctxName: string) => {
  const manifest = getManifest();
  return (manifest.bundles[bundleFile(url)]?.symbols ?? []).some(
    (symbol) => manifest.symbols[symbol]?.ctxName === ctxName
  );
};

export const chunkHasScopedStyles = (url: string) => chunkHasSymbolOf(url, 'useStylesScoped$');

export const chunkHasComponent = (url: string) => chunkHasSymbolOf(url, 'component$');

export const chunkHasVisibleTask = (url: string) => chunkHasSymbolOf(url, 'useVisibleTask$');

export const chunkHasClickHandler = (url: string) => chunkHasSymbolOf(url, 'onClick$');

export type ChunkKind = 'handler' | 'other-qrl' | 'component';

export const chunkKind = (url: string): ChunkKind | undefined => {
  const manifest = getManifest();
  const symbols = (manifest.bundles[bundleFile(url)]?.symbols ?? [])
    .map((symbol) => manifest.symbols[symbol])
    .filter((symbol) => !!symbol);
  if (!symbols.length) {
    return undefined;
  }
  if (symbols.some((symbol) => symbol.ctxKind !== 'function')) {
    return 'handler';
  }
  return symbols.every((symbol) => /^(component|useStyles)/.test(symbol.ctxName ?? ''))
    ? 'component'
    : 'other-qrl';
};

export const chunkHoldsTaskFrom = (url: string, file: string) =>
  (getManifest().bundles[bundleFile(url)]?.origins ?? []).some(
    (origin) => origin.startsWith(`${file}_`) && origin.includes('_useTask_')
  );

/** The chunks holding `path`'s modules, with everything they import statically. */
export const chunkUrlsNeededToRun = (path: string) => {
  const { bundles } = getManifest();
  const needed = new Set<string>();
  const pending = Object.keys(bundles).filter((file) =>
    bundles[file].origins?.some((origin) => origin.startsWith(path))
  );
  while (pending.length) {
    const file = pending.pop()!;
    if (!needed.has(file)) {
      needed.add(file);
      pending.push(...(bundles[file]?.imports ?? []));
    }
  }
  return new Set([...needed].map((file) => `${ORIGIN}/build/${file}`));
};

export const brotliKb = (url: string) =>
  brotliCompressSync(readFileSync(join(APP_DIR, 'dist/build', bundleFile(url)))).length / 1024;

export const chunkUrlsFrom = (path: string) =>
  Object.entries(getManifest().bundles)
    .filter(([, bundle]) => bundle.origins?.some((origin) => origin.startsWith(path)))
    .map(([file]) => `${ORIGIN}/build/${file}`);

```

### Core Architecture Module: `e2e/preloader-e2e/utils/fixtures.ts`
```
export const PRIMITIVE_STEPS = {
  'jsx-binding': 0,
  render: 1,
  'store-chain': 3,
  'task-chain': 3,
  'computed-chain': 3,
  'async-computed-chain': 3,
  'mixed-computed-chain': 3,
  'visible-task-chain': 3,
  all: 9,
};

export const SETUP_LEVELS = { single: 1, tree: 3, 'tree-context': 3, conditional: 3 };

const STARTS_WHEN_VISIBLE = 'visible-task-chain';

export type Fixture = {
  id: string;
  path: string;
  sources: string[];
  expected?: string;
  warmRoundTrips?: number;
  startsWhenVisible?: boolean;
};

export const MATRIX: Fixture[] = Object.entries(SETUP_LEVELS).flatMap(([setup, levels]) =>
  Object.entries(PRIMITIVE_STEPS).map(([primitive, steps]) => ({
    id: `${setup}/${primitive}`,
    path: `/${setup}/${primitive}/`,
    sources: [
      `src/components/fixtures/${setup}/${primitive}/`,
      `src/routes/${setup}/${primitive}/`,
    ],
    expected: String(1 + levels * steps),
    startsWhenVisible: primitive === STARTS_WHEN_VISIBLE && setup !== 'conditional',
  }))
);

export const MODAL: Fixture = {
  id: 'modal',
  path: '/modal/',
  sources: ['src/components/fixtures/modal/', 'src/routes/modal/'],
  expected: '3',
};

export const USER_IMPORT: Fixture = {
  id: 'user-import',
  path: '/user-import/',
  sources: ['src/components/fixtures/user-import/', 'src/routes/user-import/', 'src/vendor-lib/'],
  warmRoundTrips: 1,
};

export const SHARED_HELPER: Fixture = {
  id: 'shared-helper',
  path: '/shared-helper/',
  sources: ['src/components/fixtures/shared-helper/', 'src/routes/shared-helper/'],
  expected: '1 clicks',
};

const handWritten = (name: string, expected: string): Fixture => ({
  id: name,
  path: `/${name}/`,
  sources: [`src/components/fixtures/${name}/`, `src/routes/${name}/`],
  expected,
});

export const SLOT = handWritten('slot', '1');
export const CONDITIONAL_MODAL = handWritten('conditional-modal', 'ready');
export const EMPTY_LIST = handWritten('empty-list', '1');
export const TASKS_IN_PARENT_AND_CHILD = handWritten('tasks/parent-child', '2');
export const TASKS_IN_SIBLINGS = handWritten('tasks/siblings', '2');
export const SCOPED_STYLES = handWritten('scoped-styles', 'styled');
export const QRL_PROP = handWritten('qrl-prop', '42');
export const SYNC = handWritten('sync', 'done');
export const BARREL = handWritten('barrel', 'alpha 1.0');
export const STREAMING = handWritten('streaming', '1');

export const DASHBOARD_MODAL: Fixture = {
  id: 'dashboard-modal',
  path: '/dashboard-modal/',
  sources: ['src/components/fixtures/dashboard-modal/', 'src/routes/dashboard-modal/'],
};

const overPreloading = (name: string): Fixture => ({
  id: `over-preloading/${name}`,
  path: `/over-preloading/${name}/`,
  sources: [`src/routes/over-preloading/${name}/`],
  expected: 'theme-dark',
});

export const CLICK_RUNS_COMPUTED = overPreloading('click-computed');
export const CLICK_RUNS_TASK = overPreloading('click-task');
export const CLICK_RUNS_TASK_CALLING_QRL = overPreloading('click-task-calling-qrl');
export const VISIBLE_TASK_RUNS_COMPUTED = overPreloading('visible-task-computed');
export const VISIBLE_TASK_RUNS_TASK = overPreloading('visible-task-task');
export const VISIBLE_TASK_RUNS_TASK_CALLING_QRL = overPreloading('visible-task-task-calling-qrl');

export const CONDITIONAL_CHAIN: Fixture = {
  id: 'conditional-chain',
  path: '/conditional-chain/',
  sources: ['src/components/fixtures/conditional-chain/', 'src/routes/conditional-chain/'],
  expected: '2 items',
};

export const READ_ONLY_STORE: Fixture = {
  id: 'read-only-store',
  path: '/read-only-store/',
  sources: ['src/components/fixtures/read-only-store/', 'src/routes/read-only-store/'],
  expected: 'theme: light',
};

export const IMPORT_CHAIN: Fixture = {
  id: 'harness/import-chain',
  path: '/harness/import-chain/',
  sources: ['src/components/fixtures/harness/', 'src/routes/harness/'],
  expected: 'done',
};

export const VISIBLE_ABOVE: Fixture = {
  id: 'visible/above',
  path: '/visible/above/',
  sources: ['src/components/fixtures/visible/above.tsx', 'src/routes/visible/above/'],
  expected: '4',
};

export const PRIORITY: Fixture = {
  id: 'priority',
  path: '/priority/',
  sources: ['src/components/fixtures/priority/page-load.tsx', 'src/routes/priority/'],
  expected: '1',
};

export const VISIBLE_BELOW: Fixture = {
  id: 'visible/below',
  path: '/visible/below/',
  sources: ['src/components/fixtures/visible/below.tsx', 'src/routes/visible/below/'],
  expected: '4',
};

const visibleStrategy = (strategy: string): Fixture => ({
  id: `visible/${strategy}`,
  path: `/visible/${strategy}/`,
  sources: [`src/components/fixtures/visible/${strategy}.tsx`, `src/routes/visible/${strategy}/`],
  expected: '4',
});

export const VISIBLE_DOCUMENT_READY = visibleStrategy('document-ready');
export const VISIBLE_DOCUMENT_IDLE = visibleStrategy('document-idle');

export const fixtureById = (id: string) => {
  const fixture = MATRIX.find((candidate) => candidate.id === id);
  if (!fixture) {
    throw new Error(`No fixture has the id ${id}`);
  }
  return fixture;
};

export const CLICKABLE_ON_ALL_AT_ONCE: Fixture[] = [...MATRIX, USER_IMPORT, MODAL].map(
  (fixture) => ({ ...fixture, path: '/all-at-once/' })
);

const JSX_ONLY =
  'one round trip on main: the signal is only read in JSX, so the click only needs its handler';
const COMPUTEDS_WITH_HANDLER =
  'one round trip on main: the computed chunks go out with the click handler';
const NO_HANDLER_TO_FETCH =
  'one round trip: a scroll has no handler to fetch first, and every visible task chunk goes out at once';
const TASKS_WITH_HANDLER =
  "one round trip on main: the click handler's chunk also holds the component's tasks";
const TASKS_FOUND_LEVEL_BY_LEVEL =
  "over the 2-round-trip cap on main: each component's tasks are only found once the level above has run";
const RENDER_FOUND_AFTER_TASK =
  "over the 2-round-trip cap on main: the modal's task loads first, and its render chunk is only found once the task has run";

export type RoundTripsOnMain = { roundTrips: number; reason: string };

export const ROUND_TRIPS_ON_MAIN: Record<string, RoundTripsOnMain> = {
  'single/jsx-binding': { roundTrips: 1, reason: JSX_ONLY },
  'tree/jsx-binding': { roundTrips: 1, reason: JSX_ONLY },
  'tree-context/jsx-binding': { roundTrips: 1, reason: JSX_ONLY },
  'single/computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'tree/computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'tree-context/computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'single/visible-task-chain': { roundTrips: 1, reason: NO_HANDLER_TO_FETCH },
  'tree/visible-task-chain': { roundTrips: 1, reason: NO_HANDLER_TO_FETCH },
  'tree-context/visible-task-chain': { roundTrips: 1, reason: NO_HANDLER_TO_FETCH },
  'single/async-computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'single/mixed-computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'tree/mixed-computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'tree-context/mixed-computed-chain': { roundTrips: 1, reason: COMPUTEDS_WITH_HANDLER },
  'single/store-chain': { roundTrips: 1, reason: TASKS_WITH_HANDLER },
  'single/task-chain': { roundTrips: 1, reason: TASKS_WITH_HANDLER },
  'single/all': { roundTrips: 1, reason: TASKS_WITH_HANDLER },
  'tree/store-chain': { roundTrips: 3, reason: TASKS_FOUND_LEVEL_BY_LEVEL },
  'tree/task-chain': { roundTrips: 3, reason: TASKS_FOUND_LEVEL_BY_LEVEL },
  'tree-context/store-chain': { roundTrips: 3, reason: TASKS_FOUND_LEVEL_BY_LEVEL },
  'tree-context/task-chain': { roundTrips: 3, reason: TASKS_FOUND_LEVEL_BY_LEVEL },
  'tree/all': { roundTrips: 3, reason: TASKS_FOUND_LEVEL_BY_LEVEL },
  'tree-context/all': { roundTrips: 3, reason: TASKS_FOUND_LEVEL_BY_LEVEL },
  modal: { roundTrips: 3, reason: RENDER_FOUND_AFTER_TASK },
};

export const NAVIGATION_SOURCES = ['src/components/fixtures/navigation/', 'src/routes/navigation/'];

```

### Core Architecture Module: `e2e/preloader-e2e/utils/gate.ts`
```
import type { Locator, Page, Request, Route } from '@playwright/test';
import { chunkHoldsSegmentsFrom, getManifest, labelRequest, ORIGIN } from './app';

export const FILLER = 'src/components/filler/';

const QUIET_MS = 250;
const MAX_ROUND_TRIPS = 20;
const DOWNLOAD_LIMIT_MS = 30_000;
const NETWORK_IDLE_LIMIT_MS = 60_000;

export type Gate = {
  page: Page;
  mode: 'pass' | 'hold';
  held: Route[];
  holdWhilePassing?: (url: string) => boolean;
};

export type RoundTrip = {
  urls: string[];
};

export type PreloaderLink = { href: string; speculative: boolean };

type PreloaderWindow = Window & {
  __preloaderLinks?: PreloaderLink[];
  __speculativeInFlight?: number;
  __maxSpeculativeInFlight?: number;
  __preloadHints?: PreloadHint[];
  /** Qwik's own hint queue (preloader/bridge.ts), not a test hook. */
  qPreloadQueue?: [item: string | string[], priority?: number, isPageToRender?: boolean][];
};

export type PreloadHint = {
  item: string | string[];
  priority?: number;
  isPageToRender?: boolean;
};

export const recordPreloadHints = (page: Page) =>
  page.addInitScript(() => {
    const win = window as PreloaderWindow;
    const hints: PreloadHint[] = (win.__preloadHints = []);
    let preload:
      | ((item: string | string[], priority?: number, isPageToRender?: boolean) => void)
      | undefined;
    Object.defineProperty(win, 'qPreload', {
      configurable: true,
      get: () =>
        preload &&
        ((item: string | string[], priority?: number, isPageToRender?: boolean) => {
          hints.push({ item, priority, isPageToRender });
          preload!(item, priority, isPageToRender);
        }),
      set: (value) => {
        // The preloader drains the hints queued before it loaded without calling the getter
        if (win.qPreloadQueue) {
          for (const [item, priority, isPageToRender] of win.qPreloadQueue) {
            hints.push({ item, priority, isPageToRender });
          }
        }
        preload = value;
      },
    });
  });

export const preloadHints = (page: Page) =>
  page.evaluate(() => (window as PreloaderWindow).__preloadHints ?? []);

/** Chunks hinted at the highest priority so far, also those waiting for the preloader to load. */
export const chunksHintedAtHighestPriority = (page: Page) =>
  page.evaluate(() => {
    const win = window as PreloaderWindow;
    const hints = [
      ...(win.__preloadHints ?? []),
      ...(win.qPreloadQueue ?? []).map(([item, priority]) => ({ item, priority })),
    ];
    return hints.filter((hint) => hint.priority === 1).flatMap((hint) => hint.item);
  });

export const recordSpeculativePreloads = (page: Page, preloaderFile = getManifest().preloader!) =>
  page.addInitScript((preloaderFile) => {
    const win = window as PreloaderWindow;
    win.__preloaderLinks = [];
    win.__speculativeInFlight = 0;
    win.__maxSpeculativeInFlight = 0;
    const appendChild = Node.prototype.appendChild;
    Node.prototype.appendChild = function <T extends Node>(this: Node, node: T): T {
      if (node instanceof HTMLLinkElement && /preload/i.test(node.rel)) {
        const speculative =
          node.getAttribute('fetchpriority') === 'low' &&
          new Error().stack!.includes(preloaderFile);
        win.__preloaderLinks!.push({ href: node.href, speculative });
        if (speculative) {
          win.__speculativeInFlight!++;
          win.__maxSpeculativeInFlight = Math.max(
            win.__maxSpeculativeInFlight!,
            win.__speculativeInFlight!
          );
          const settled = () => win.__speculativeInFlight!--;
          node.addEventListener('load', settled, { once: true });
          node.addEventListener('error', settled, { once: true });
        }
      }
      return appendChild.call(this, node) as T;
    };
  }, preloaderFile);

export const maxSpeculativeInFlight = (page: Page) =>
  page.evaluate(() => (window as PreloaderWindow).__maxSpeculativeInFlight ?? 0);

export const preloaderLinks = (page: Page) =>
  page.evaluate(() => (window as PreloaderWindow).__preloaderLinks ?? []);

export const speculativePreloads = async (page: Page) =>
  new Set((await preloaderLinks(page)).filter((link) => link.speculative).map((link) => link.href));

export const createGate = async (page: Page): Promise<Gate> => {
  const gate: Gate = { page, mode: 'pass', held: [] };
  await page.route(`${ORIGIN}/**`, (route) => {
    const request = route.request();
    const holds =
      gate.mode === 'hold'
        ? !request.isNavigationRequest()
        : gate.holdWhilePassing?.(request.url());
    if (!holds) {
      return route.continue();
    }
    gate.held.push(route);
  });
  return gate;
};

export const settle = async (page: Page, gate: Gate, quietMs = QUIET_MS) => {
  let lastCount = -1;
  let stableRounds = 0;
  while (stableRounds < 2) {
    await page.evaluate(
      () => new Promise((resolve) => requestIdleCallback(() => resolve(null), { timeout: 2000 }))
    );
    await page.waitForTimeout(quietMs);
    if (gate.held.length === lastCount) {
      stableRounds++;
    } else {
      stableRounds = 0;
      lastCount = gate.held.length;
    }
  }
};

const failAfter = (ms: number, message: string) => {
  let timer: ReturnType<typeof setTimeout> | undefined;
  const failure = new Promise<never>((_, reject) => {
    timer = setTimeout(() => reject(new Error(message)), ms);
  });
  return { failure, cancel: () => clearTimeout(timer) };
};

const releaseUntilDownloaded = async (route: Route) => {
  await route.continue().catch(() => {});
  const url = route.request().url();
  const deadline = failAfter(DOWNLOAD_LIMIT_MS, `${url} did not finish downloading`);
  try {
    await Promise.race([
      route
        .request()
        .response()
        .then((response) => response?.finished())
        .catch(() => {}),
      deadline.failure,
    ]);
  } finally {
    deadline.cancel();
  }
};

export const release = async (routes: Route[]) => {
  await Promise.all(routes.map(releaseUntilDownloaded));
};

export const waitForNetworkIdle = async (
  page: Page,
  action: () => Promise<unknown>,
  quietMs = 1000
) => {
  const pending = new Set<Request>();
  let lastActivity = Date.now();
  const onRequest = (request: Request) => {
    pending.add(request);
    lastActivity = Date.now();
  };
  const onDone = (request: Request) => {
    pending.delete(request);
    lastActivity = Date.now();
  };
  page.on('request', onRequest);
  page.on('requestfinished', onDone);
  page.on('requestfailed', onDone);
  try {
    await action();
    const startedAt = Date.now();
    while (pending.size || Date.now() - lastActivity < quietMs) {
      if (Date.now() - startedAt > NETWORK_IDLE_LIMIT_MS) {
        const urls = [...pending].map((request) => request.url());
        throw new Error(`The network never went idle; still pending: ${urls.join(', ')}`);
      }
      await page.waitForTimeout(100);
    }
  } finally {
    page.off('request', onRequest);
    page.off('requestfinished', onDone);
    page.off('requestfailed', onDone);
  }
};

export const releaseAll = async (gate: Gate, heldBack: Route[] = []) => {
  gate.mode = 'pass';
  await release([...gate.held.splice(0), ...heldBack.splice(0)]);
};

export const waitForQwikloader = (page: Page) =>
  page.waitForFunction(() => (window as any)._qwikEv?.roots, null, { timeout: 15_000 });

const urlsOf = (routes: Route[]) => routes.map((route) => route.request().url());

export const withoutSpeculativePreloads = (path: string) => {
  const url = new URL(path, ORIGIN);
  url.searchParams.set('maxIdlePreloads', '0');
  return url.pathname + url.search;
};

export const openCold = async (page: Page, gate: Gate, path: string) => {
  await waitForNetworkIdle(page, async () => {
    await page.goto(withoutSpeculativePreloads(path));
    await waitForQwikloader(page);
    await page.waitForFunction(() => typeof (globalThis as any).qPreload === 'function', null, {
      timeout: 15_000,
    });
  });
  gate.mode = 'hold';
};

export const openWarm = async (page: Page, gate: Gate, path: string) => {
  await waitForNetworkIdle(page, async () => {
    await page.goto(path);
    await waitForQwikloader(page);
    await page.waitForFunction(() => typeof (globalThis as any).qPreload === 'function', null, {
      timeout: 15_000,
    });
  });
  gate.mode = 'hold';
};

export const countRoundTrips = async (
  page: Page,
  gate: Gate,
  action: () => Promise<unknown>,
  isDone: () => Promise<boolean>,
  heldBack: Route[] = []
) => {
  gate.mode = 'hold';
  await action();
  const roundTrips: RoundTrip[] = [];
  for (;;) {
    await settle(page, gate);
    if (await isDone()) {
      return roundTrips;
    }
    const routes = gate.held.length ? gate.held.splice(0) : heldBack.splice(0);
    if (!routes.length) {
      throw new Error(`Not done and nothing requested after ${roundTrips.length} round trips`);
    }
    if (roundTrips.length === MAX_ROUND_TRIPS) {
      throw new Error(`More than ${MAX_ROUND_TRIPS} round trips`);
    }
    roundTrips.push({ urls: urlsOf(routes) });
    await release(routes);
  }
};

export const resultIsDone = (result: Locator) => () =>
  result.evaluateAll((elements) =>
    elements.some((element) => element.hasAttribute('data-done') && element.checkVisibility())
  );

export const formatRoundTrips = (
  roundTrips: RoundTrip[],
  { segmentsFrom }: { segmentsFrom?: string[] } = {}
) =>
  roundTrips
    .map(({ urls }, index) => ({
      number: index + 1,
      urls: segmentsFrom ? urls.filter((url) => chunkHoldsSegmentsFrom(url, segmentsFrom)) : urls,
    }))
    .filter(({ urls }) => urls.length)
    .map(({ number, urls }) => {
      const labels = [...new Set(urls.map(labelRequest))].sort();
      return [`round trip ${number}:`, ...labels.map((label) => `  ${label}`)].join('\n');
    })
    .join('\n') + '\n';

export const collectUntilQuiet = async (page: Page, gate: Gate, action: () => Promise<unknown>) => {
  gate.mode = 'hold';
  await action();
  const urls: strin
```

### Core Architecture Module: `e2e/preloader-e2e/utils/long-tasks.ts`
```
import type { Browser, Page } from '@playwright/test';

const LONG_TASK_MS = 50;
const PRELOADER_LIMIT_MS = LONG_TASK_MS / 2;
const MID_TIER_PHONE_INDEX = 400;
const SLOW_NETWORK = {
  offline: false,
  latency: 40,
  downloadThroughput: (1.6 * 1024 * 1024) / 8,
  uploadThroughput: (750 * 1024) / 8,
};

// Adapted from Lighthouse's computeBenchmarkIndex (core/lib/page-functions.js, Apache-2.0).
const computeBenchmarkIndex = () => {
  const benchmarkIndexGC = () => {
    const start = Date.now();
    let iterations = 0;
    while (Date.now() - start < 500) {
      let s = '';
      for (let j = 0; j < 10000; j++) {
        s += 'a';
      }
      if (s.length === 1) {
        throw new Error('unreachable');
      }
      iterations++;
    }
    return Math.round(iterations / 10 / ((Date.now() - start) / 1000));
  };
  const benchmarkIndexNoGC = () => {
    const arrA: number[] = [];
    const arrB: number[] = [];
    for (let i = 0; i < 100000; i++) {
      arrA[i] = arrB[i] = i;
    }
    const start = Date.now();
    let iterations = 0;
    while (iterations % 10 !== 0 || Date.now() - start < 500) {
      const src = iterations % 2 === 0 ? arrA : arrB;
      const tgt = iterations % 2 === 0 ? arrB : arrA;
      for (let j = 0; j < src.length; j++) {
        tgt[j] = src[j];
      }
      iterations++;
    }
    return Math.round(iterations / 10 / ((Date.now() - start) / 1000));
  };
  return (benchmarkIndexGC() + benchmarkIndexNoGC()) / 2;
};

const measureCpuRate = async (page: Page) => {
  const indexes: number[] = [];
  for (let i = 0; i < 3; i++) {
    indexes.push(await page.evaluate(computeBenchmarkIndex));
  }
  const median = indexes.sort((a, b) => a - b)[1];
  return Math.max(1, median / MID_TIER_PHONE_INDEX);
};

export const throttleLikeAMidTierPhone = async (page: Page) => {
  const cdp = await page.context().newCDPSession(page);
  await page.goto('about:blank');
  const cpuRate = await measureCpuRate(page);
  await cdp.send('Network.enable');
  await cdp.send('Network.emulateNetworkConditions', SLOW_NETWORK);
  await cdp.send('Emulation.setCPUThrottlingRate', { rate: cpuRate });
  return cpuRate;
};

export type TraceEvent = {
  name: string;
  ph: string;
  ts: number;
  dur?: number;
  tts?: number;
  tdur?: number;
  pid: number;
  tid: number;
  args?: {
    name?: string;
    fileName?: string;
    data?: { url?: string; fileName?: string; functionName?: string; lineNumber?: number };
  };
};

export type LongTask = {
  durationMs: number;
  preloaderMs: number;
  scripts: string[];
  longestEvents: { name: string; source: string; wallMs: number; cpuMs: number }[];
};

const SCRIPT_EVENTS = new Set([
  'FunctionCall',
  'EvaluateScript',
  'v8.compile',
  'v8.compileModule',
  'v8.evaluateModule',
]);

const GC_EVENTS = new Set(['MajorGC', 'MinorGC']);
const LONGEST_EVENTS_KEPT = 8;

const urlOf = (event: TraceEvent) =>
  event.args?.data?.url ?? event.args?.fileName ?? event.args?.data?.fileName ?? '';

const hasThreadTime = (event: TraceEvent) => event.tts !== undefined && event.tdur !== undefined;

const cpuDuration = (event: TraceEvent) => event.tdur ?? event.dur!;

const wallInterval = (event: TraceEvent): [number, number] => [event.ts, event.ts + event.dur!];

const cpuInterval = (event: TraceEvent): [number, number] => [event.tts!, event.tts! + event.tdur!];

const toMs = (microseconds: number) => Math.round(microseconds / 100) / 10;

const describeEvent = (event: TraceEvent) => {
  const { functionName = '', lineNumber } = event.args?.data ?? {};
  const file = urlOf(event).split('/').pop();
  const line = lineNumber === undefined ? '' : `:${lineNumber}`;
  return {
    name: event.name,
    source: `${functionName} ${file}${line}`.trim(),
    wallMs: toMs(event.dur!),
    cpuMs: toMs(cpuDuration(event)),
  };
};

const mergedDuration = (intervals: [number, number][]) => {
  let total = 0;
  let end = -Infinity;
  for (const [from, to] of intervals.sort((a, b) => a[0] - b[0])) {
    if (to > end) {
      total += to - Math.max(from, end);
      end = to;
    }
  }
  return total;
};

const findRendererMainThread = (events: TraceEvent[]) => {
  const candidates = events.filter(
    (event) => event.name === 'thread_name' && event.args?.name === 'CrRendererMain'
  );
  let best: TraceEvent | undefined;
  let bestCount = -1;
  for (const candidate of candidates) {
    const count = events.filter(
      (event) =>
        event.pid === candidate.pid && event.tid === candidate.tid && event.name === 'RunTask'
    ).length;
    if (count > bestCount) {
      best = candidate;
      bestCount = count;
    }
  }
  return best;
};

export const findLongTasks = (
  events: TraceEvent[],
  preloaderUrl: string,
  preloadedUrls: Set<string>
): LongTask[] => {
  const main = findRendererMainThread(events);
  if (!main) {
    throw new Error('The trace has no renderer main thread to measure');
  }
  const onMain = events.filter(
    (event) => event.pid === main.pid && event.tid === main.tid && event.ph === 'X' && event.dur
  );
  return onMain
    .filter((event) => event.name === 'RunTask' && cpuDuration(event) >= LONG_TASK_MS * 1000)
    .map((task) => {
      const inTheTask = onMain.filter(
        (event) =>
          event !== task && event.ts >= task.ts && event.ts + event.dur! <= task.ts + task.dur!
      );
      const scripts = inTheTask.filter((event) => SCRIPT_EVENTS.has(event.name));
      const isPreloaderWork = (event: TraceEvent) =>
        urlOf(event) === preloaderUrl ||
        (event.name.startsWith('v8.compile') && preloadedUrls.has(urlOf(event)));
      const preloaderEvents = scripts.filter(isPreloaderWork);
      const intervalOf = preloaderEvents.every(hasThreadTime) ? cpuInterval : wallInterval;
      return {
        durationMs: Math.round(cpuDuration(task) / 1000),
        preloaderMs: Math.round(mergedDuration(preloaderEvents.map(intervalOf)) / 1000),
        scripts: [
          ...new Set(scripts.map((event) => `${event.name} ${urlOf(event).split('/').pop()}`)),
        ],
        longestEvents: inTheTask
          .filter((event) => SCRIPT_EVENTS.has(event.name) || GC_EVENTS.has(event.name))
          .sort((a, b) => b.dur! - a.dur!)
          .slice(0, LONGEST_EVENTS_KEPT)
          .map(describeEvent),
      };
    });
};

export const longTasksFromThePreloader = (tasks: LongTask[]) =>
  tasks.filter((task) => task.preloaderMs >= PRELOADER_LIMIT_MS);

export const traceLongTasks = async (
  browser: Browser,
  page: Page,
  run: () => Promise<void>,
  preloaderUrl: () => string,
  preloadedUrls: () => Promise<Set<string>>
) => {
  await browser.startTracing(page, {
    categories: ['devtools.timeline', 'disabled-by-default-devtools.timeline', 'v8', 'v8.execute'],
  });
  await run();
  const trace = JSON.parse((await browser.stopTracing()).toString());
  return findLongTasks(trace.traceEvents ?? trace, preloaderUrl(), await preloadedUrls());
};

```

### Core Architecture Module: `e2e/preloader-e2e/utils/scenarios.ts`
```
import { expect, type Page } from '@playwright/test';
import type { Fixture } from './fixtures';
import {
  countRoundTrips,
  createGate,
  openCold,
  openWarm,
  recordSpeculativePreloads,
  releaseAll,
  resultIsDone,
  type Gate,
} from './gate';

export type OpenFixture = {
  page: Page;
  fixture: Fixture;
  gate: Gate;
};

export const fixtureRoot = (page: Page, fixture: Fixture) =>
  page.locator(`[data-fixture="${fixture.id}"]`);

export const fixtureResult = (page: Page, fixture: Fixture) =>
  fixtureRoot(page, fixture).locator('[data-testid=result]');

export const expectResult = async (page: Page, fixture: Fixture) => {
  const result = fixtureResult(page, fixture).filter({ visible: true });
  await expect(result).toHaveAttribute('data-done');
  if (fixture.expected) {
    await expect(result).toHaveText(fixture.expected);
  }
};

export const openFixture = async (
  page: Page,
  fixture: Fixture,
  state: 'cold' | 'warm'
): Promise<OpenFixture> => {
  await recordSpeculativePreloads(page);
  const gate = await createGate(page);
  await (state === 'cold' ? openCold : openWarm)(page, gate, fixture.path);
  return { page, fixture, gate };
};

export const countFixtureRoundTrips = (
  { page, gate }: OpenFixture,
  action: () => Promise<unknown>,
  isDone: () => Promise<boolean>
) => countRoundTrips(page, gate, action, isDone);

export const startFixture = (page: Page, fixture: Fixture) =>
  fixture.startsWhenVisible
    ? fixtureRoot(page, fixture).scrollIntoViewIfNeeded()
    : fixtureRoot(page, fixture).locator('[data-testid=trigger]').click();

export const clickTrigger = (opened: OpenFixture) =>
  countFixtureRoundTrips(
    opened,
    () => fixtureRoot(opened.page, opened.fixture).locator('[data-testid=trigger]').click(),
    resultIsDone(fixtureResult(opened.page, opened.fixture))
  );

export const scrollIntoView = (opened: OpenFixture) =>
  countFixtureRoundTrips(
    opened,
    () => fixtureRoot(opened.page, opened.fixture).scrollIntoViewIfNeeded(),
    resultIsDone(fixtureResult(opened.page, opened.fixture))
  );

const clickOnce = async (page: Page, fixture: Fixture, state: 'cold' | 'warm') => {
  const opened = await openFixture(page, fixture, state);
  const roundTrips = await clickTrigger(opened);
  await releaseAll(opened.gate);
  await expectResult(page, fixture);
  return roundTrips;
};

export const coldClick = (page: Page, fixture: Fixture) => clickOnce(page, fixture, 'cold');

export const warmClick = (page: Page, fixture: Fixture) => clickOnce(page, fixture, 'warm');

```

### Core Architecture Module: `e2e/qwik-cli-e2e/utils/index.ts`
```
import { ChildProcess, exec, execSync } from 'child_process';
import { existsSync, mkdirSync, readFileSync, rmSync, writeFileSync } from 'fs';
import { yellow } from 'kleur/colors';
import { dirname, join, resolve } from 'path';
import { dirSync } from 'tmp';
import treeKill from 'tree-kill';
import { promisify } from 'util';
import { createDocument } from '../../../packages/qwik/src/testing/document';

export type QwikProjectType = 'playground' | 'library' | 'empty';
export function scaffoldQwikProject(type: QwikProjectType): {
  tmpDir: string;
  cleanupFn: () => void;
} {
  const tmpHostDirData = getTmpDirSync(
    process.env.TEMP_E2E_PATH ? `${process.env.TEMP_E2E_PATH}/${type}` : undefined
  );
  const cleanupFn = () => {
    if (!tmpHostDirData.overridden) {
      cleanup(tmpHostDirData.path);
    } else {
      log('Custom E2E test path was used, skipping the removal of test folder');
    }
  };
  try {
    const tmpDir = runCreateQwikCommand(tmpHostDirData.path, type);
    log(`Created test application at "${tmpDir}"`);
    replacePackagesWithLocalOnes(tmpDir);
    return { cleanupFn, tmpDir };
  } catch (error) {
    cleanupFn();
    throw error;
  }
}

function cleanup(tmpDir: string) {
  log(`Removing tmp dir "${tmpDir}"`);
  rmSync(tmpDir, { recursive: true });
}

function getTmpDirSync(tmpDirOverride?: string) {
  if (tmpDirOverride) {
    tmpDirOverride = resolve(workspaceRoot, tmpDirOverride);
  }

  if (tmpDirOverride && !existsSync(tmpDirOverride)) {
    throw new Error(`"${tmpDirOverride}" does not exist.`);
  }
  if (tmpDirOverride) {
    const p = join(tmpDirOverride, 'qwik_e2e');
    if (existsSync(p)) {
      log(`Removing project folder "${p}" (will be recreated).`);
      rmSync(p, { recursive: true });
    }
    mkdirSync(p);
    return { path: p, overridden: true };
  }
  return { path: dirSync({ prefix: 'qwik_e2e' }).name, overridden: false };
}

function runCreateQwikCommand(tmpDir: string, type: 'playground' | 'library' | 'empty'): string {
  const appDir = 'e2e-app';
  execSync(
    `node "${workspaceRoot}/packages/create-qwik/create-qwik.mjs" ${type} "${join(tmpDir, appDir)}"`
  );
  return join(tmpDir, appDir);
}

function replacePackagesWithLocalOnes(tmpDir: string) {
  const tarballConfig = JSON.parse(
    readFileSync(join(workspaceRoot, 'temp/tarballs/paths.json'), 'utf-8')
  );
  for (const { name, absolutePath } of tarballConfig) {
    patchPackageJsonForPlugin(tmpDir, name, absolutePath);
  }
  writeFileSync(
    join(tmpDir, 'pnpm-workspace.yaml'),
    "packages:\n  - .\nallowBuilds:\n  '@parcel/watcher': true\n  sharp: true\n"
  );
  execSync('pnpm i', {
    cwd: tmpDir,
    // only output errors
    stdio: ['ignore', 'inherit', 'inherit'],
  });
}

function patchPackageJsonForPlugin(tmpDirName: string, npmPackageName: string, distPath: string) {
  const path = join(tmpDirName, 'package.json');
  const json = JSON.parse(readFileSync(path, 'utf-8'));
  json.devDependencies[npmPackageName] = `file:${distPath}`;
  writeFileSync(path, JSON.stringify(json));
}

export function registerExecutedChildProcess(process: ChildProcess) {
  if (typeof global !== 'undefined') {
    (global.pIds ??= []).push(process.pid);
    log(`Registered a process with id "${process.pid}"`);
  } else {
    throw new Error('"global" is not defined');
  }
}

export function runCommandUntil(
  command: string,
  tmpDir: string,
  criteria: (output: string) => boolean,
  env?: Record<string, string>
): Promise<ChildProcess> {
  const p = exec(command, {
    cwd: tmpDir,
    encoding: 'utf-8',
    env: env && { ...process.env, ...env },
  });
  registerExecutedChildProcess(p);
  return new Promise<ChildProcess>((res, rej) => {
    let output = '';
    let complete = false;

    function checkCriteria(c: any) {
      output += c.toString();
      console.warn(output);
      if (criteria(stripConsoleColors(output)) && !complete) {
        complete = true;
        res(p);
      }
    }

    p.stdout?.on('data', checkCriteria);
    p.stderr?.on('data', checkCriteria);
    p.on('exit', (code) => {
      if (!complete) {
        rej(`Exited with ${code}`);
      } else {
        res(p);
      }
    });
  });
}

function stripConsoleColors(log: string): string {
  return log.replace(
    // eslint-disable-next-line no-control-regex
    /[\u001b\u009b][[()#;?]*(?:[0-9]{1,4}(?:;[0-9]{0,4})*)?[0-9A-ORZcf-nqry=><]/g,
    ''
  );
}

export async function getPageHtml(pageUrl: string): Promise<Document> {
  const res = await fetch(pageUrl, { headers: { accept: 'text/html' } }).then((r) => r.text());
  return createDocument({ html: res });
}

export async function assertHostUnused(host: string): Promise<void> {
  try {
    const response = await fetch(host, { headers: { accept: 'text/html' } });
  } catch (error) {
    // TODO: test this in different environments
    if (error.cause.code === 'ECONNREFUSED') {
      return;
    }
  }
  throw new Error(`Host ${host} is already in use!`);
}

// promisify fails to get the proper type overload, so manually enforcing the type
const _promisifiedTreeKill = promisify(treeKill) as (pid: number, signal: string) => Promise<void>;

export const promisifiedTreeKill = async (pid: number, signal: string) => {
  try {
    return await _promisifiedTreeKill(pid, signal);
  } catch (error) {
    // Don't treat process termination failures as test failures
    // This is especially important on Windows where processes may already be gone
    // or may not be properly terminated with tree-kill
    log(`Process ${pid} could not be killed, but continuing: ${error.message}`);
    return Promise.resolve();
  }
};

export async function killAllRegisteredProcesses() {
  const pIds = (global?.pIds as number[]) ?? [];
  const result = await Promise.allSettled(pIds.map((pId) => promisifiedTreeKill(pId, 'SIGKILL')));
  const stringifiedResult = JSON.stringify(
    result.map((v, i) => ({
      pId: pIds[i],
      status: v.status === 'fulfilled' ? 'success' : 'failure',
    }))
  );
  log('Cleaned up processes invoked by e2e test: ' + stringifiedResult);
}

export const workspaceRoot = _computeWorkspaceRoot(process.cwd());

function _computeWorkspaceRoot(cwd: string) {
  if (dirname(cwd) === cwd) {
    return process.cwd();
  }

  const packageJsonAtCwd = join(cwd, 'package.json');
  if (existsSync(packageJsonAtCwd)) {
    const content = JSON.parse(readFileSync(packageJsonAtCwd, 'utf-8'));
    if (content.name === 'qwik-monorepo') {
      return cwd;
    }
  }
  return _computeWorkspaceRoot(dirname(cwd));
}

export function log(text: string) {
  // eslint-disable-next-line no-console
  console.log(yellow('E2E: ' + text));
}

export const DEFAULT_TIMEOUT = process.env.CI ? 120000 : 30000;

```

### Core Architecture Module: `e2e/qwik-cli-e2e/utils/setup.ts`
```
import { execSync } from 'child_process';
import { existsSync, readFileSync, writeFileSync } from 'fs';
import { join } from 'path';
import { workspaceRoot } from '.';

const OPTIMIZER_PACKAGE = '@qwik.dev/optimizer';
const CORE_PACKAGE = '@qwik.dev/core';
const corePackagePath = join(workspaceRoot, 'packages/qwik/package.json');

const packageCfg: Record<string, { packagePath: string; distPath: string }> = {
  '@qwik.dev/optimizer': {
    packagePath: 'packages/optimizer',
    distPath: 'packages/optimizer/dist',
  },
  '@qwik.dev/core': {
    packagePath: 'packages/qwik',
    distPath: 'packages/qwik/dist',
  },
  '@qwik.dev/router': {
    packagePath: 'packages/qwik-router',
    distPath: 'packages/qwik-router/lib',
  },
  'eslint-plugin-qwik': {
    packagePath: 'packages/eslint-plugin-qwik',
    distPath: 'packages/eslint-plugin-qwik/dist',
  },
};
function ensurePackageBuilt() {
  for (const [name, cfg] of Object.entries(packageCfg)) {
    if (!existsSync(join(workspaceRoot, cfg.distPath))) {
      throw new Error(`Looks like package "${name}" has not been built yet.`);
    }
  }
  // The scaffolded starters use the Rust optimizer, which needs prebuilt bindings.
  if (!existsSync(join(workspaceRoot, 'packages/optimizer/bindings'))) {
    throw new Error(
      `Missing ${OPTIMIZER_PACKAGE} bindings. Run "pnpm build.rust" (needs the Rust toolchain) or "pnpm build.platform.copy" (downloads the published bindings) first.`
    );
  }
}
function packPackages() {
  const tarballPaths: { name: string; absolutePath: string }[] = [];
  const tarballOutDir = join(workspaceRoot, 'temp', 'tarballs');
  const originalCorePackageJson = readFileSync(corePackagePath, 'utf-8');

  try {
    for (const [name, cfg] of Object.entries(packageCfg)) {
      if (name === CORE_PACKAGE) {
        const optimizerTarball = tarballPaths.find((pkg) => pkg.name === OPTIMIZER_PACKAGE);
        if (!optimizerTarball) {
          throw new Error(`Missing packed ${OPTIMIZER_PACKAGE} package.`);
        }
        updateCoreOptimizerDependency(optimizerTarball.absolutePath);
      }

      tarballPaths.push({
        name,
        absolutePath: packPackage(join(workspaceRoot, cfg.packagePath), tarballOutDir),
      });
    }
  } finally {
    writeFileSync(corePackagePath, originalCorePackageJson);
  }

  writeFileSync(join(tarballOutDir, 'paths.json'), JSON.stringify(tarballPaths));
}

function packPackage(packagePath: string, tarballOutDir: string) {
  const out = execSync(`pnpm pack --json --pack-destination=${tarballOutDir}`, {
    cwd: packagePath,
    encoding: 'utf-8',
  });
  const json = JSON.parse(out);
  return json.filename;
}

function updateCoreOptimizerDependency(optimizerTarballPath: string) {
  const packageJson = JSON.parse(readFileSync(corePackagePath, 'utf-8'));
  packageJson.dependencies = {
    ...packageJson.dependencies,
    [OPTIMIZER_PACKAGE]: `file:${optimizerTarballPath.replace(/\\/g, '/')}`,
  };
  writeFileSync(corePackagePath, `${JSON.stringify(packageJson, null, 2)}\n`);
}

ensurePackageBuilt();
packPackages();

```

### Core Architecture Module: `e2e/qwik-e2e/apps/e2e/src/components/events/events-lifecycle.tsx`
```
import { $, component$, useOnDocument, useSignal } from '@qwik.dev/core';

export const EventsLifecycle = component$(() => {
  const count = useSignal(0);

  useOnDocument(
    'qinit',
    $(async () => {
      await new Promise<void>((resolve) => {
        (window as any).releaseQinit = resolve;
      });
      document.getElementById('init-state')!.textContent = 'done';
    })
  );

  return (
    <div>
      <p id="init-state">pending</p>
      <button id="lifecycle-counter" onClick$={() => count.value++}>
        Count {count.value}
      </button>
    </div>
  );
});

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #9771** (2026-12-15): **[🐞] Minor, dev only: Click-to-Source notice sets aria-hidden as a property**
  *Symptoms*: **Which component is affected?** Qwik Vite plugin (dev tools)  A tiny one I tripped over while chasing a flaky dev-mode test. It's dev only and very low impact, so please feel free to close it if it isn't worth the churn. I've included the one-line fix in case it's handy.  **What happens**  In `packages/qwik-vite/src/plugins/dev/click-to-component.js`, line 10 sets `popup['aria-hidden'] = 'true'`. That creates a plain JS property rather than the attribute, so the "Click-to-Source: Alt" notice stays in the accessibility tree until it fades out, about 3 s after load. The overlay a few lines down already uses `setAttribute`, and the original markup (before 6019cbc62) had `aria-hidden="true"`, so I think it just slipped through in that refactor.  **Impact (small)**  - Dev server only. Production and preview builds never include the notice. - It isn't announced on its own (no live region), so a screen reader user would only hit it by reaching the end of the page in those first few seconds. - Whole-page accessibility snapshots (for example Playwright `ariaSnapshot`) against a dev server can include it or not depending on timing. That's how we noticed it. We've already adjusted our tests, so nothing on our side is waiting on this.  **Fix**  ```diff -      popup['aria-hidden'] = 'true'; +      popup.setAttribute('aria-hidden', 'true'); ```  Quick check on any dev page: `document.getElementById('qwik-inspector-info-popup').getAttribute('aria-hidden')` returns `null` today and `"true"`

- **Issue #9716** (2026-12-08): **[🐞] `createDOM`'s `userEvent` gives events no `target`, and a `target` in the payload throws**
  *Symptoms*: ### Which component is affected?  Qwik Runtime  ### Describe the bug  `userEvent()` from `@qwik.dev/core/testing` (and `trigger`) builds a plain `Event` and calls the handlers itself, without dispatching it through the DOM. So:  1. `event.target` is `null` in every handler. 2. A `target` in the payload throws `TypeError: Cannot set property target of #<Event> which has only a getter`: `trigger` copies the payload onto the event with `Object.assign`, and `target` is a getter on `Event.prototype`. Qwik 1's `trigger` accepted it.  So a test can't check a handler that reads `event.target`, such as a `focusout` handler that compares `event.target` with `event.relatedTarget`.  Expected: `event.target` is the element the event fired on, as in a browser, and a `target` in the payload replaces it.  ### Reproduction  ```tsx import { component$, useSignal } from '@qwik.dev/core'; import { createDOM } from '@qwik.dev/core/testing'; import { expect, it } from 'vitest';  const SaveButton = component$(() => {   const targetId = useSignal('');   return (     <button       id="save"       onClick$={(event) => {         targetId.value = (event.target as Element | null)?.id ?? 'no target';       }}     >       {targetId.value}     </button>   ); });  it('gives a click the element it fired on as its target', async () => {   const { render, screen, userEvent } = await createDOM();   await render(<SaveButton />);   await userEvent('#save', 'click');   expect(screen.querySelector('#save')?.textCont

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

### Incident Patch 1: `050f12e6` (2026-12-14)
**Commit Message**: fix(qwikloader): keep pending handlers from delaying other clicks (#9754)

* fix(qwikloader): keep pending handlers from delaying other clicks

Keep deferred events in order while chunks load. Once a handler starts, only later handlers in the same dispatch need to wait for its result.

* fix(testing): preserve ready handler order during event propagation

Awaiting every resolved QRL let a parent read child state between two synchronous handlers. Defer the first chunk lookup and await later lookups only when they are pending.

* docs(agents): clarify when to rebuild core for router tests

* fix(testing): preserve microtasks between lazy event handlers

Resolve chunks in propagation order so trigger() matches loader timing without blocking other elements on pending handler results.

* test(qwikloader): clarify the event order test name

* test(qwikloader): distinguish repeated clicks from handlers within one click

**File**: `.agents/skills/qwik-core-development/SKILL.md` (modified, +3/-1)
```diff
@@ -13,7 +13,9 @@ Use this skill for `packages/qwik/**` work. Keep the normal repo-wide instructio
 2. Read the smallest relevant source and tests before making changes.
 3. Find the invariant that must stay true across SSR, resume, client render, and serialization when
    the touched code crosses those boundaries.
-4. After implementation changes, immediately run the closest focused Vitest file with `pnpm vitest run <path>`. Do not use `pnpm test.unit`.
+4. Run the closest focused Vitest file with `pnpm vitest run <path>`. After editing
+   `packages/qwik/src/testing/`, run `pnpm build.core.dev` before testing Router consumers.
+   Core tests resolve `@qwik.dev/core/testing` to source, but Router tests use the last build.
 5. If touching Rust optimizer code, load `qwik-optimizer-development` instead of treating the change as TypeScript-only.
 
 ## When to Load Detailed Notes
```

**File**: `.agents/skills/qwik-core-development/references/core-notes.md` (modified, +1/-1)
```diff
@@ -309,7 +309,7 @@ Use e2e only when unit/spec tests cannot cover the behavior, such as real browse
 streaming, navigation, or integration with fixture apps. For Qwik e2e, load
 `qwik-e2e-verification`.
 
-Never use `pnpm test.unit` for agent verification in this repo.
+Reserve `pnpm test.unit` for the PR checks in `AGENTS.md`.
 
 ## Catch (experimental `catchBoundary`)
 
```

**File**: `.changeset/independent-click-handlers.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'@qwik.dev/core': patch
+---
+
+fix: prevent pending async handlers from delaying clicks and link navigation on other elements
```

**File**: `e2e/qwik-e2e/apps/e2e/src/components/events/events.tsx` (modified, +1/-4)
```diff
@@ -109,10 +109,7 @@ const EventsParent = component$(() => {
         <div
           id="hover-order-red"
           style="width:80px;height:80px;background:#d44"
-          onMouseLeave$={$(async () => {
-            await new Promise<void>((resolve) => {
-              setTimeout(resolve, 60);
-            });
+          onMouseLeave$={$(() => {
             store.hoverOrderLog = store.hoverOrderLog
               ? `${store.hoverOrderLog}|red mouse out`
               : 'red mouse out';
```

**File**: `e2e/qwik-e2e/tests/qwikrouter/nav.e2e.ts` (modified, +21/-0)
```diff
@@ -1,4 +1,5 @@
 import { expect, test, type Locator, type Page } from '@playwright/test';
+import { waitForQwikloader } from '../e2e-helpers';
 import {
   assertPage,
   getScrollHeight,
@@ -81,6 +82,26 @@ test.describe('nav', () => {
       await expect(increment).toHaveText('Click me 1');
     });
 
+    test('a Link navigates while another button is still fetching data', async ({ page }) => {
+      await page.goto('/qwikrouter-test/products/hat/');
+      await waitForQwikloader(page);
+      let release!: () => void;
+      const pending = new Promise<void>((resolve) => (release = resolve));
+      await page.route('**/products/hat/', async (route) => {
+        await pending;
+        await route.continue();
+      });
+      try {
+        const request = page.waitForRequest('**/products/hat/');
+        await page.getByRole('button', { name: /fetch/ }).click();
+        await request;
+        await page.locator('[data-test-link="products-jacket"]').click();
+        await expect(page.locator('h1')).toHaveText('Product: jacket', { timeout: 5000 });
+      } finally {
+        release();
+      }
+    });
+
     test('should update history and render immediately during SPA nav', async ({ page }) => {
       let releaseRoute!: () => void;
       let markRouteRequested!: () => void;
```

**File**: `packages/qwik/src/core/tests/events.spec.tsx` (modified, +83/-72)
```diff
@@ -1,26 +1,11 @@
 import { domRender, ssrRenderToDom, trigger } from '@qwik.dev/core/testing';
 import { describe, expect, it, onTestFinished } from 'vitest';
-import {
-  $,
-  component$,
-  Fragment as Component,
-  inlinedQrl,
-  useSignal,
-  type QRL,
-} from '@qwik.dev/core';
+import { $, component$, Fragment as Component, useSignal } from '@qwik.dev/core';
 import { ErrorProvider } from '../../testing/rendering.unit-util';
 
 const debug = false; //true;
 Error.stackTraceLimit = 100;
 
-const delayQrl = <T extends Function>(qrl: QRL<T>): QRL<T> => {
-  return inlinedQrl(
-    Promise.resolve((qrl as any).resolve()),
-    'd_' + (qrl as any).$symbol$,
-    (qrl as any).$captures$ as any
-  ) as any;
-};
-
 const settlesWithin = (promise: Promise<unknown>, ms = 50) =>
   Promise.race([
     promise.then(() => 'settled'),
@@ -387,7 +372,7 @@ describe.each([
     expect(await settlesWithin(trigger(document.body, '#no-handler', 'click'))).toBe('settled');
   });
 
-  it("a deferred handler keeps event order: a click's second handler runs after an earlier click's pending handler", async () => {
+  it('a second button runs both click handlers while the first button is still pending', async () => {
     (globalThis as any).logs = [];
     holdPendingClick();
     const Cmp = component$(() => {
@@ -403,7 +388,9 @@ describe.each([
           <button
             id="deferred"
             onClick$={[
-              $(async () => {}),
+              $(async () => {
+                (globalThis as any).logs.push('first');
+              }),
               $(() => {
                 (globalThis as any).logs.push('deferred');
               }),
@@ -417,69 +404,93 @@ describe.each([
     const pending = trigger(document.body, '#pending', 'click');
     const deferred = trigger(document.body, '#deferred', 'click');
 
-    expect(await settlesWithin(deferred)).toBe('still pending');
-    expect((globalThis as any).logs).toEqual([]);
+    expect(await settlesWithin(deferred)).toBe('settled');
+    expect((globalThis as any).logs).toEqual(['first', 'deferred']);
 
     (globalThis as any).releasePendingClick();
-    await Promise.all([pending, deferred]);
-    expect((globalThis as any).logs).toEqual(['pending', 'deferred']);
+    await pending;
+    expect((globalThis as any).logs).toEqual(['first', 'deferred', 'pending']);
     (globalThis as any).logs = undefined;
   });
-});
-
-// delayed handlers can be only for ssr
-it('preserves mouseleave and mouseover execution order when delayed qrls resolve out of order', async () => {
-  (globalThis as any).logs = [];
-  (globalThis as any).leavePromise = new Promise<void>((resolve) => {
-    (globalThis as any).resolveLeave = resolve;
-  });
-  (globalThis as any).overPromise = new Promise<void>((resolve) => {
-    (globalThis as any).resolveOver = resolve;
-  });
 
-  const leaveQrl = delayQrl(
-    $(async () => {
-      await (globalThis as any).leavePromise;
-      (globalThis as any).logs.push('red mouse out');
-    })
-  );
-  const overQrl = delayQrl(
-    $(async () => {
-      await (globalThis as any).overPromise;
-      (globalThis as any).logs.push('blue mouse in');
-    })
-  );
-
-  const Cmp = component$(() => {
-    return (
-      <div>
-        <div onMouseLeave$={leaveQrl}></div>
-        <div onMouseOver$={overQrl}></div>
+  it('awaits handlers in the same onClick$ array in order', async () => {
+    holdPendingClick();
+    const Cmp = component$(() => (
+      <div
+        onClick$={(_, parent) => {
+          parent.setAttribute('seen', 'true');
+        }}
+      >
+        <button
+          onClick$={[
+            $(() => (globalThis as any).pendingClick),
+            $((_, button) => {
+              button.textContent = 'done';
+            }),
+          ]}
+        />
       </div>
-    );
+    ));
+
+    const { document } = await render(<Cmp />, { debug });
+    const button = document.querySelector('button')!;
+    const click = trigger(document.body, button, 'click');
+    await expect.poll(() => button.parentElement!.getAttribute('seen')).toBe('true');
+    expect(await settlesWithin(click)).toBe('still pending');
+    expect(button.textContent).toBe('');
+
+    (globalThis as any).releasePendingClick();
+    await click;
+    expect(button.textContent).toBe('done');
   });
+});
+
+it('runs both synchronous child click handlers before the parent reads their result', async () => {
+  const Cmp = component$(() => (
+    <div
+      onClick$={(event, parent) => {
+        parent.setAttribute('seen', (event.target as Element).textContent!);
+      }}
+    >
+      <button
+        onClick$={[
+          $((_, button) => {
+            button.textContent = 'first';
+          }),
+          $((_, button) => {
+            button.textContent += ' second';
+          }),
+        ]}
+      />
+    </div>
+  ));
+
+  const { document } = await ssrRenderToDom(<Cmp />, { debug });
+  expect(document.querySelector('button')!.getAttribute('q-e:c
```

**File**: `packages/qwik/src/core/tests/use-resource.spec.tsx` (modified, +17/-18)
```diff
@@ -370,24 +370,23 @@ describe.each([
       </Component>
     );
     await trigger(container.element, 'button', 'click');
-    await waitForDrain(container);
-    await waitForDrain(container);
-
-    expect(vNode).toMatchVDOM(
-      <Component ssr-required>
-        <Fragment ssr-required>
-          <button>
-            <Signal ssr-required>1</Signal>
-          </button>
-          <InlineComponent ssr-required>
-            <Fragment ssr-required>
-              <div>11</div>
-              <input value="11" />
-            </Fragment>
-          </InlineComponent>
-        </Fragment>
-      </Component>
-    );
+    await expect
+      .poll(() => vNode)
+      .toMatchVDOM(
+        <Component ssr-required>
+          <Fragment ssr-required>
+            <button>
+              <Signal ssr-required>1</Signal>
+            </button>
+            <InlineComponent ssr-required>
+              <Fragment ssr-required>
+                <div>11</div>
+                <input value="11" />
+              </Fragment>
+            </InlineComponent>
+          </Fragment>
+        </Component>
+      );
   });
 
   it('should track subscription', async () => {
```

**File**: `packages/qwik/src/qwikloader.behavior.unit.ts` (modified, +117/-41)
```diff
@@ -49,7 +49,9 @@ function createEventTarget() {
   };
 }
 
-function bootLoader(document: any, window: any) {
+const importHandler = (href: string) => import(/* @vite-ignore */ href.replace('%2C', ','));
+
+function bootLoader(document: any, window: any, load: typeof importHandler) {
   const loaderScript = qwikLoader.replace(/\bimport\(/g, '__import__(');
   const CustomEventImpl = class<T = unknown> {
     type: string;
@@ -84,18 +86,10 @@ function bootLoader(document: any, window: any) {
     'performance',
     '__import__',
     loaderScript
-  )(
-    window,
-    document,
-    CustomEventImpl,
-    IntersectionObserverImpl,
-    CSSImpl,
-    { now: () => 1 },
-    (href: string) => import(/* @vite-ignore */ href.replace('%2C', ','))
-  );
+  )(window, document, CustomEventImpl, IntersectionObserverImpl, CSSImpl, { now: () => 1 }, load);
 }
 
-function createLoaderEnvironment(initialEvents: QwikEventItem[]) {
+function createLoaderEnvironment(initialEvents: QwikEventItem[], load = importHandler) {
   const doc = createEventTarget() as any;
   doc.readyState = 'loading';
   doc.baseURI = 'http://qwik.dev/';
@@ -107,7 +101,7 @@ function createLoaderEnvironment(initialEvents: QwikEventItem[]) {
   win.requestIdleCallback = undefined;
   win.setTimeout = vi.fn();
 
-  bootLoader(doc, win);
+  bootLoader(doc, win, load);
 
   return { doc, win };
 }
@@ -1053,39 +1047,121 @@ describe('qwikloader behavior', () => {
     }
   });
 
-  test('keeps browser event order while an earlier async click handler is still running', async () => {
-    const { doc } = createLoaderEnvironment(['e:click']);
+  test('preserves event order when chunks load out of order', async () => {
     const logs: string[] = [];
-    const previousLogs = (globalThis as any).__qwikLoaderStopLogs;
-    let finishFirst!: () => void;
+    let loadLeave!: () => void;
+    const leave = new Promise<void>((resolve) => (loadLeave = resolve));
+    let finishLeave!: () => void;
+    const pending = new Promise<void>((resolve) => (finishLeave = resolve));
+    const load = vi.fn(async (href: string) => {
+      if (href.endsWith('leave.js')) {
+        await leave;
+        return {
+          run: async () => {
+            logs.push('leave');
+            await pending;
+            logs.push('finished');
+          },
+        };
+      }
+      return { run: () => logs.push('over') };
+    });
+    const { doc } = createLoaderEnvironment(['e:mouseleave', 'e:mouseover'], load);
     const container = createMockElement(null, { 'q:container': 'resumed', 'q:base': './' });
-    const first = createMockElement(
-      container,
-      {},
-      () =>
-        new Promise<void>((resolve) => {
-          finishFirst = () => {
-            logs.push('first');
-            resolve();
-          };
-        }),
-      'e:click'
-    );
-    const second = createMockElement(container, { 'q-e:click': stopLogHandlerQrl('second') });
+    const red = createMockElement(container, { 'q-e:mouseleave': 'leave.js#run#' });
+    const blue = createMockElement(container, { 'q-e:mouseover': 'over.js#run#' });
 
-    (globalThis as any).__qwikLoaderStopLogs = logs;
-    try {
-      getSingleListener(doc, 'click').handler(createMockEvent(first));
-      getSingleListener(doc, 'click').handler(createMockEvent(second));
-      await new Promise((resolve) => setTimeout(resolve, 50));
-      expect(logs).toEqual([]);
+    getSingleListener(doc, 'mouseleave').handler(createMockEvent(red, 'mouseleave'));
+    getSingleListener(doc, 'mouseover').handler(createMockEvent(blue, 'mouseover'));
+    await flushQueuedTasks();
+    expect(load).toHaveBeenCalledTimes(2);
+    expect(logs).toEqual([]);
 
-      finishFirst();
-      await vi.waitFor(() => {
-        expect(logs).toEqual(['first', 'second']);
+    loadLeave();
+    await vi.waitFor(() => expect(logs).toEqual(['leave', 'over']));
+    finishLeave();
+    await vi.waitFor(() => expect(logs).toEqual(['leave', 'over', 'finished']));
+  });
+
+  test('a second click on the same button can finish before the first click', async () => {
+    const { doc } = createLoaderEnvironment(['e:click']);
+    let finish!: () => void;
+    const pending = new Promise<void>((resolve) => (finish = resolve));
+    const completed: number[] = [];
+    const button = createMockElement(null, {});
+    button._qDispatch = {
+      'e:click': [
+        async (event: MouseEvent) => {
+          if (event.detail === 1) {
+            await pending;
+          }
+        },
+        (event: MouseEvent) => completed.push(event.detail),
+      ],
+    };
+    const click = getSingleListener(doc, 'click').handler;
+
+    click(createMockEvent(button, 'click', { detail: 1 }));
+    click(createMockEvent(button, 'click', { detail: 2 }));
+    await flushQueuedTasks();
+    expect(completed).toEqual([2]);
+
+    finish();
+    await flushQueuedTasks();
+    expect(completed).toEqual([2, 1]);
+  });
+
+  test('sync$ can prevent default while anoth
```

---

### Incident Patch 2: `09b4f6ae` (2026-12-13)
**Commit Message**: perf(docs): reuse the REPL's transform of unchanged core between builds

Core became a Qwik library, so every REPL build ran the optimizer over it
again, adding about 2.5s to each edit.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017cSLFeJ8yAcbfRq8QbpJuk

**File**: `packages/docs/src/repl/bundler/repl-bundler-worker.ts` (modified, +2/-0)
```diff
@@ -11,6 +11,7 @@ import * as pathe from 'pathe';
 import type { PkgUrls, ReplInputOptions, ReplModuleOutput, ReplResult } from '../types';
 import { replCss, replMinify, replResolver, replWorkerQrlChunks } from './rolldown-plugins';
 import { QWIK_PKG_NAME_V1 } from '../repl-constants';
+import { cacheTransforms } from './transform-cache';
 
 // Worker message types
 interface MessageBase {
@@ -212,6 +213,7 @@ async function loadOptimizer(rustOptimizer: boolean) {
 
     qwikOptimizerModule = await import(/* @vite-ignore */ optimizerDeps['/dist/index.mjs']);
   }
+  qwikOptimizerModule = cacheTransforms(qwikOptimizerModule!);
 
   // A worker has no import map, so shim the entry's bare imports.
   const optimizerEntryUrl = qwikDeps['/dist/optimizer.mjs'];
```

**File**: `packages/docs/src/repl/bundler/transform-cache.ts` (added, +40/-0)
```diff
@@ -0,0 +1,40 @@
+import type { TransformOutput } from '@qwik.dev/optimizer';
+
+type OptimizerModule = typeof import('@qwik.dev/optimizer');
+
+const MIN_CACHED_LENGTH = 50_000;
+
+/**
+ * Every build transforms core again, which takes seconds, so reuse transforms of unchanged input.
+ * The optimizer's output depends only on its options, which include the code.
+ */
+export const cacheTransforms = (optimizerModule: OptimizerModule, maxSize = 8): OptimizerModule => {
+  const cache = new Map<string, TransformOutput>();
+  return {
+    ...optimizerModule,
+    createOptimizer: async (...args) => {
+      const optimizer = await optimizerModule.createOptimizer(...args);
+      const transformModules = optimizer.transformModules.bind(optimizer);
+      optimizer.transformModules = async (opts) => {
+        // App files transform in milliseconds; caching them would crowd out core.
+        if (opts.input.every((input) => input.code.length < MIN_CACHED_LENGTH)) {
+          return transformModules(opts);
+        }
+        const key = JSON.stringify(opts);
+        let output = cache.get(key);
+        if (output) {
+          cache.delete(key);
+        } else {
+          output = await transformModules(opts);
+          if (cache.size >= maxSize) {
+            cache.delete(cache.keys().next().value!);
+          }
+        }
+        cache.set(key, output);
+        // The plugin may change the modules it gets.
+        return structuredClone(output);
+      };
+      return optimizer;
+    },
+  };
+};
```

**File**: `packages/docs/src/repl/bundler/transform-cache.unit.ts` (added, +81/-0)
```diff
@@ -0,0 +1,81 @@
+import { describe, expect, test, vi } from 'vitest';
+import type { TransformModulesOptions, TransformOutput } from '@qwik.dev/optimizer';
+import { cacheTransforms } from './transform-cache';
+
+// Inputs as large as core; app files are small enough to transform every time.
+const core = 'core'.padEnd(60_000);
+const edit = (n: number) => `edit ${n}`.padEnd(60_000);
+
+const transformOpts = (code: string, isServer = false) =>
+  ({ input: [{ path: 'core.qwik.mjs', code }], isServer }) as TransformModulesOptions;
+
+const createOptimizerModule = () => {
+  const transformModules = vi.fn(
+    async (opts: TransformModulesOptions) =>
+      ({ modules: [{ code: `out:${opts.input[0].code.trim()}` }] }) as unknown as TransformOutput
+  );
+  const optimizerModule = {
+    createOptimizer: async () => ({ sys: {}, transformModules }),
+  } as unknown as typeof import('@qwik.dev/optimizer');
+  return { optimizerModule, transformModules };
+};
+
+describe('cacheTransforms', () => {
+  test('reuses a transform across optimizers: a second build of unchanged core skips the optimizer', async () => {
+    const { optimizerModule, transformModules } = createOptimizerModule();
+    const cached = cacheTransforms(optimizerModule);
+
+    const first = await (await cached.createOptimizer({})).transformModules(transformOpts(core));
+    const second = await (await cached.createOptimizer({})).transformModules(transformOpts(core));
+
+    expect(transformModules).toHaveBeenCalledTimes(1);
+    expect(second).toEqual(first);
+  });
+
+  test('transforms again when the input changes: edited code or another target', async () => {
+    const { optimizerModule, transformModules } = createOptimizerModule();
+    const optimizer = await cacheTransforms(optimizerModule).createOptimizer({});
+
+    await optimizer.transformModules(transformOpts(edit(1)));
+    await optimizer.transformModules(transformOpts(edit(2)));
+    await optimizer.transformModules(transformOpts(edit(2), true));
+
+    expect(transformModules).toHaveBeenCalledTimes(3);
+  });
+
+  test('hands out copies: changing a returned module leaves the cached one intact', async () => {
+    const { optimizerModule } = createOptimizerModule();
+    const optimizer = await cacheTransforms(optimizerModule).createOptimizer({});
+
+    const first = await optimizer.transformModules(transformOpts(core));
+    first.modules[0].code = 'changed';
+    const second = await optimizer.transformModules(transformOpts(core));
+
+    expect(second.modules[0].code).toBe('out:core');
+  });
+
+  test('transforms small inputs every time: an app file skips the cache', async () => {
+    const { optimizerModule, transformModules } = createOptimizerModule();
+    const optimizer = await cacheTransforms(optimizerModule).createOptimizer({});
+
+    await optimizer.transformModules(transformOpts('export const app = 1;'));
+    await optimizer.transformModules(transformOpts('export const app = 1;'));
+
+    expect(transformModules).toHaveBeenCalledTimes(2);
+  });
+
+  test('keeps a bounded number of transforms: the least recently used one is dropped', async () => {
+    const { optimizerModule, transformModules } = createOptimizerModule();
+    const optimizer = await cacheTransforms(optimizerModule, 2).createOptimizer({});
+
+    await optimizer.transformModules(transformOpts(core));
+    await optimizer.transformModules(transformOpts(edit(1)));
+    await optimizer.transformModules(transformOpts(core));
+    await optimizer.transformModules(transformOpts(edit(2)));
+    await optimizer.transformModules(transformOpts(core));
+    expect(transformModules).toHaveBeenCalledTimes(3);
+
+    await optimizer.transformModules(transformOpts(edit(1)));
+    expect(transformModules).toHaveBeenCalledTimes(4);
+  });
+});
```

---

### Incident Patch 3: `81dea0fe` (2026-12-13)
**Commit Message**: fix(docs): build input that changes while a REPL build runs

A build request made during SSR found the build running and was dropped;
only the preview reload happened to pick it up.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017cSLFeJ8yAcbfRq8QbpJuk

**File**: `packages/docs/src/repl/repl-instance.ts` (modified, +4/-4)
```diff
@@ -87,10 +87,6 @@ export class ReplInstance {
           isLoading: false,
         };
       });
-
-      if (this.dirtyBundle) {
-        setTimeout(() => this.ensureBuilt(), 50);
-      }
     }
   }
 
@@ -132,6 +128,10 @@ export class ReplInstance {
         })
         .finally(() => {
           this.buildPromise = null;
+          // Requests made during the build found it running and were dropped.
+          if (this.dirtyBundle && this.input.version) {
+            setTimeout(() => this.ensureBuilt(), 50);
+          }
           clearTimeout(showLoader);
           this.store.isLoading = false;
           console.log(
```

#### Recent Merged Pull Requests:
- **PR #9775** (2026-12-15): ci: give the triage token write access to pull requests (@maiieul)
- **PR #9773** (2026-12-15): fix(qwik-vite): hide the Click-to-Source notice from screen readers (@rapporian)
- **PR #9769** (2026-12-15): docs(agents): title, label and group a tracker (@maiieul)
- **PR #9768** (2026-12-14): docs(agents): mark a tracked issue with its tracker (@maiieul)
- **PR #9759** (2026-12-14): docs(agents): lay out trackers in the issues skill (@maiieul)
- **PR #9758** (2026-12-14): ci: triage new issues and fork PRs in a workflow (@maiieul)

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

## X. qwikloader): keep pending handlers from delaying other clicks

**RULE**:
When implementing operations in `.agents/skills/qwik-core-development/SKILL.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in QwikDev/qwik. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `050f12e6`: qwikloader): keep pending handlers from delaying other clicks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.agents/skills/qwik-core-development/SKILL.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
4. Run the closest focused Vitest file with `pnpm vitest run <path>`. After editing
   `packages/qwik/src/testing/`, run `pnpm build.core.dev` before testing Router consumers.
   Core tests resolve `@qwik.dev/core/testing` to source, but Router tests use the last build.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
4. After implementation changes, immediately run the closest focused Vitest file with `pnpm vitest run <path>`. Do not use `pnpm test.unit`.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `050f12e6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

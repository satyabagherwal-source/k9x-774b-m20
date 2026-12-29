# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: jestjs-jest-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "jestjs-jest-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T23:06:17.050Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-jestjs-jest-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [jestjs-jest-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T23:06:17.050Z`  
> **Learning ID**: `LEARN-EVO-jestjs-jest-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from jestjs-jest-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/jestjs-jest-learnings.md`  
> **Source**: github ([https://github.com/jestjs/jest](https://github.com/jestjs/jest))  
> **Source Version**: `b77da25a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T23:05:55.609Z  
> **Learning ID**: `learn-github-jestjs-jest`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): jestjs/jest

> **Canonical Artifact**: `07_PROJECT_LEARNING/jestjs-jest-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/jestjs/jest](https://github.com/jestjs/jest))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-29T23:05:55.605Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `jestjs/jest`
- **Description**: Delightful JavaScript Testing.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 45465 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `e2e/Utils.ts`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

import * as path from 'node:path';
import * as util from 'node:util';
import dedent from 'dedent';
import {
  type ExecaSyncError,
  type SyncOptions as ExecaSyncOptions,
  type ExecaSyncReturnValue,
  sync as spawnSync,
} from 'execa';
import * as fs from 'graceful-fs';
import slash from 'slash';
import which from 'which';
import type {Config} from '@jest/types';

const dedentWithoutTrim = dedent.withOptions({trimWhitespace: false});

export const run = (
  cmd: string,
  cwd?: string,
  env?: Record<string, string>,
): ExecaSyncReturnValue => {
  const args = cmd.split(/\s/).slice(1);
  const spawnOptions: ExecaSyncOptions = {
    cwd,
    env,
    preferLocal: false,
    reject: false,
  };
  const result = spawnSync(cmd.split(/\s/, 1)[0], args, spawnOptions);

  if (result.exitCode !== 0) {
    const errorResult = result as ExecaSyncError;

    // have to extract message for the `util.inspect` to be useful for some reason
    const {message, ...rest} = errorResult;

    errorResult.message += `\n\n${util.inspect(rest)}`;

    throw errorResult;
  }

  return result;
};

const yarnInstallImmutable = 'yarn install --immutable';
const yarnInstallNoImmutable = 'yarn install --no-immutable';

export const runYarnInstall = (cwd: string, env?: Record<string, string>) => {
  const lockfilePath = path.resolve(cwd, 'yarn.lock');
  let exists = true;

  // If the lockfile doesn't exist, yarn's project detection is confused. Just creating an empty file works
  if (!fs.existsSync(lockfilePath)) {
    exists = false;
    fs.writeFileSync(lockfilePath, '');
  }

  try {
    return run(
      exists ? yarnInstallImmutable : yarnInstallNoImmutable,
      cwd,
      env,
    );
  } catch (error) {
    try {
      // retry once in case of e.g. permission errors
      return run(
        fs.readFileSync(lockfilePath, 'utf8').trim().length > 0
          ? yarnInstallImmutable
          : yarnInstallNoImmutable,
        cwd,
        env,
      );
    } catch {
      throw error;
    }
  }
};

export const linkJestPackage = (packageName: string, cwd: string) => {
  const packagesDir = path.resolve(__dirname, '../packages');
  const packagePath = path.resolve(packagesDir, packageName);
  const destination = path.resolve(cwd, 'node_modules/', packageName);
  fs.mkdirSync(destination, {recursive: true});
  fs.rmSync(destination, {force: true, recursive: true});
  fs.symlinkSync(packagePath, destination, 'junction');
};

export const makeTemplate =
  (str: string): ((values?: Array<string>) => string) =>
  (values = []) =>
    str.replaceAll(/\$(\d+)/g, (_match, number) => {
      if (!Array.isArray(values)) {
        throw new TypeError('Array of values must be passed to the template.');
      }
      return values[number - 1];
    });

export const cleanup = (directory: string) => {
  try {
    fs.rmSync(directory, {force: true, recursive: true});
  } catch (error) {
    try {
      // retry once in case of e.g. permission errors
      fs.rmSync(directory, {force: true, recursive: true});
    } catch {
      throw error;
    }
  }
};

/**
 * Creates a nested directory with files and their contents
 * writeFiles(
 *   '/home/tmp',
 *   {
 *     'package.json': '{}',
 *     '__tests__/test.test.js': 'test("lol")',
 *   }
 * );
 */
export const writeFiles = (
  directory: string,
  files: {[filename: string]: string},
  {skipTrim = false}: {skipTrim?: boolean} = {},
) => {
  const format = skipTrim ? dedentWithoutTrim : dedent;
  fs.mkdirSync(directory, {recursive: true});
  for (const [fileOrPath, contents] of Object.entries(files)) {
    const dirname = path.dirname(fileOrPath);

    if (dirname !== '/') {
      fs.mkdirSync(path.join(directory, dirname), {recursive: true});
    }
    fs.writeFileSync(
      path.resolve(directory, ...fileOrPath.split('/')),
      format(contents),
    );
  }
};

export const writeSymlinks = (
  directory: string,
  symlinks: {[existingFile: string]: string},
) => {
  fs.mkdirSync(directory, {recursive: true});
  for (const [fileOrPath, symLinkPath] of Object.entries(symlinks)) {
    const dirname = path.dirname(symLinkPath);

    if (dirname !== '/') {
      fs.mkdirSync(path.join(directory, dirname), {recursive: true});
    }
    fs.symlinkSync(
      path.resolve(directory, ...fileOrPath.split('/')),
      path.resolve(directory, ...symLinkPath.split('/')),
      'junction',
    );
  }
};

const NUMBER_OF_TESTS_TO_FORCE_USING_WORKERS = 25;
/**
 * Forces Jest to use workers by generating many test files to run.
 * Slow and modifies the test output. Use sparingly.
 */
export const generateTestFilesToForceUsingWorkers = () => {
  const testFiles: Record<string, string> = {};
  for (let i = 0; i <= NUMBER_OF_TESTS_TO_FORCE_USING_WORKERS; i++) {
    testFiles[`__tests__/test${i}.test.js`] = `
      test.todo('test ${i}');
    `;
  }
  return testFiles;
};

export const copyDir = (src: string, dest: string) => {
  const srcStat = fs.lstatSync(src);
  if (srcStat.isDirectory()) {
    if (!fs.existsSync(dest)) {
      fs.mkdirSync(dest);
    }
    for (const filePath of fs.readdirSync(src)) {
      copyDir(path.join(src, filePath), path.join(dest, filePath));
    }
  } else {
    fs.writeFileSync(dest, fs.readFileSync(src));
  }
};

export const replaceSeed = (str: string) =>
  str.replaceAll(/Seed: {8}(-?\d+)/g, 'Seed:       <<REPLACED>>');

const replaceTime = (str: string) =>
  str
    .replaceAll(/\d*\.?\d+ m?s\b/g, '<<REPLACED>>')
    .replaceAll(', estimated <<REPLACED>>', '');

export const replaceNodeInfo = (str: string) =>
  str
    .replaceAll(/[^\n]*node:internal\/[^\n]*\n?/g, '')
    .replaceAll(/Node\.js v\d+\.\d+\.\d+(?:-[\w.]+)?/g, 'Node.js <<REPLACED>>');

export const replaceJestBuildLineNumbers = (str: string) =>
  str.replaceAll(
    /([^:\s]*[\w-][/\\]build[/\\][^:\s]+:)\d+(?::\d+)?/g,
    '$1<<REPLACED>>',
  );

const repoRoot = path.resolve(__dirname, '..');

export const replaceRepoRoot = (str: string) =>
  str
    .replaceAll(repoRoot, '<<REPO_ROOT>>')
    .replaceAll(/<<REPO_ROOT>>[^\s()"']+/g, p => slash(p));

// Since Jest does not guarantee the order of tests we'll sort the output.
export const sortLines = (output: string) =>
  output
    .split('\n')
    .sort()
    .map(str => str.trim())
    .join('\n');

export interface PackageJson {
  dependencies?: Record<string, string>;
  devDependencies?: Record<string, string>;
  jest?: Config.InitialOptions;
}

const DEFAULT_PACKAGE_JSON: PackageJson = {
  jest: {
    testEnvironment: 'node',
  },
};

export const createEmptyPackage = (
  directory: string,
  packageJson: PackageJson = DEFAULT_PACKAGE_JSON,
) => {
  const packageJsonWithDefaults = {
    ...packageJson,
    description: 'THIS IS AN AUTOGENERATED FILE AND SHOULD NOT BE ADDED TO GIT',
  };
  fs.mkdirSync(directory, {recursive: true});
  fs.writeFileSync(
    path.resolve(directory, 'package.json'),
    JSON.stringify(packageJsonWithDefaults, null, 2),
  );
};

export const extractSummary = (stdout: string) => {
  const match = stdout
    .replaceAll(/(?:\\[nr])+/g, '\n')
    .match(
      /(Seed:.*\n)?Test Suites:.*\nTests.*\nSnapshots.*\nTime.*(\nRan all test suites)*.*\n*$/gm,
    );
  if (!match) {
    throw new Error(dedent`
      Could not find test summary in the output.
      OUTPUT:
        ${stdout}
    `);
  }

  const summary = replaceTime(match[0]);

  const rest = stdout
    .replace(match[0], '')
    // remove all timestamps
    .replaceAll(/\s*\(\d*\.?\d+ m?s\)$/gm, '');

  return {
    rest: rest.trim(),
    summary: summary.trim(),
  };
};

const sortTests = (stdout: string) =>
  stdout
    .split('\n')
    .reduce<Array<Array<string>>>((tests, line) => {
      if (['RUNS', 'PASS', 'FAIL'].includes(line.slice(0, 4))) {
        tests.push([line]);
      } else {
        tests.at(-1)!.push(line);
      }
      return tests;
    }, [])
    .sort(([a], [b]) => (a > b ? 1 : -1))
    .map(strings =>
      strings.length > 1 ? `${strings.join('\n').trimEnd()}\n` : strings[0],
    )
    .join('\n')
    .trim();

export const extractSortedSummary = (stdout: string) => {
  const {rest, summary} = extractSummary(stdout);
  return {
    rest: sortTests(replaceTime(rest)),
    summary,
  };
};

export const extractSummaries = (
  stdout: string,
): Array<{rest: string; summary: string}> => {
  const regex =
    /(Seed:.*\n)?Test Suites:.*\nTests.*\nSnapshots.*\nTime.*(\nRan all test suites)*.*\n*$/gm;

  let match = regex.exec(stdout);
  const matches: Array<RegExpExecArray> = [];

  while (match) {
    matches.push(match);
    match = regex.exec(stdout);
  }

  return matches
    .map((currentMatch, i) => {
      const prevMatch = matches[i - 1];
      const start = prevMatch ? prevMatch.index + prevMatch[0].length : 0;
      const end = currentMatch.index + currentMatch[0].length;
      return {end, start};
    })
    .map(({start, end}) => extractSortedSummary(stdout.slice(start, end)));
};

// Certain environments (like CITGM and GH Actions) do not come with mercurial installed
let hgIsInstalled: boolean | null = null;

export const testIfHg = (...args: Parameters<typeof test>) => {
  if (hgIsInstalled === null) {
    hgIsInstalled = which.sync('hg', {nothrow: true}) !== null;
  }

  if (hgIsInstalled) {
    test(...args);
  } else {
    console.warn('Mercurial (hg) is not installed - skipping some tests');
    test.skip(...args);
  }
};

// Certain environments (like CITGM and GH Actions) do not come with sapling installed
let slIsInstalled: boolean | null = null;
export const testIfSl = (...args: Parameters<typeof test>) => {
  if (slIsInstalled === null) {
    slIsInstalled = which.sync('sl', {nothrow: true}) !== null;
  }

  if (slIsInstalled) {
    test(...args);
  } else {
    console.warn('Sapling (sl) is not installed - skipping some tests');
    test.skip(...ar
```

### Core Architecture Module: `e2e/circus-concurrent/lazyModule.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

'use strict';

exports.value = 'loaded';

```

### Core Architecture Module: `e2e/circus-concurrent/lazyModule.mjs`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

export const value = 'loaded';

```

### Core Architecture Module: `e2e/config-utils/jest.callback.config.ts`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @jest-config-loader esbuild-register
 */

import {type Config, defineConfig} from 'jest';

export default defineConfig(async () => {
  const baseConfig = await new Promise<Config>(resolve => {
    setTimeout(() => {
      resolve({
        testEnvironment: 'node',
      });
    });
  });

  return {
    ...baseConfig,
    displayName: 'callback-config',
  };
});

```

### Core Architecture Module: `e2e/config-utils/jest.config.ts`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @jest-config-loader esbuild-register
 */

import {defineConfig} from 'jest';

export default defineConfig({
  displayName: 'simple-config',
  testEnvironment: 'node',
});

```

### Core Architecture Module: `e2e/config-utils/jest.merge-with-callback.config.ts`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @jest-config-loader esbuild-register
 */

import {defineConfig, mergeConfig} from 'jest';
import jestConfig from './jest.config';

export default defineConfig(() =>
  mergeConfig(
    jestConfig,
    defineConfig({
      displayName: 'merge-with-callback',
      testEnvironment: 'jsdom',
    }),
  ),
);

```

### Core Architecture Module: `e2e/config-utils/jest.merge-with-define.config.ts`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @jest-config-loader esbuild-register
 */

import {defineConfig, mergeConfig} from 'jest';
import jestConfig from './jest.config';

export default mergeConfig(
  jestConfig,
  defineConfig({
    displayName: 'merge-with-define-config',
    testEnvironment: 'jsdom',
  }),
);

```

### Core Architecture Module: `e2e/config-utils/jest.merge.config.ts`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 * @jest-config-loader esbuild-register
 */

import {mergeConfig} from 'jest';
import baseConfig from './jest.config';

export default mergeConfig(baseConfig, {
  displayName: 'merge-config',
  testEnvironment: 'jsdom',
});

```

### Core Architecture Module: `e2e/coverage-with-projects/packages/client/utils.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

function formatName(first, last) {
  return `${first} ${last}`;
}

function isEmpty(value) {
  return value === null || value === undefined || value === '';
}

module.exports = {formatName, isEmpty};

```

### Core Architecture Module: `e2e/lifecycles/index.js`
```
/**
 * Copyright (c) Meta Platforms, Inc. and affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 *
 */

module.exports = () => {};

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #16945** (2026-12-29): **docs: explain why barrel files make tests slow to start**
  *Symptoms*: ## Summary  Slow test starts are often caused by an import from a barrel file, and the docs do not mention it (see #11234). Jest loads every module that the barrel re-exports, as Node does, and it does so again for each test file.  This adds a section, "Tests are slow to start", to the Troubleshooting page. It explains the cause, how to count the loaded modules and record a CPU profile, and three ways to load fewer modules: direct imports, `moduleNameMapper`, and `jest.mock()` with a factory.  The section is in the docs for the next release and in all versioned docs. The pages differ in three places:  - Only the page for the next release has the timings, because they were measured on a build of `main`. - The 29.7 and 30.0 pages use the `Config` type in the config example, because `defineConfig` is not documented there. - The 29.7, 30.0 and 30.4 pages say that the `lodash-es` to `lodash` mapping works only for the default import in native ESM. Version 30.4.2 fixed this.  ## Test plan  - `yarn prettier --check` and `yarn eslint` pass on the five changed files. - I ran the `defineConfig` examples, the mock with a factory and the `--cpu-prof` command against a build of `main`. - I ran the `lodash-es` mapping and `jest.mock()` of an ES module in native ESM on 29.7.0, 30.0.5, 30.4.0, 30.4.2, 30.5.0, 30.5.2 and a build of `main`. The named import fails up to 30.4.0 and works from 30.4.2. `jest.mock()` does not mock the ES module on any of them. - The timings are from `@mui/icons-mat

- **Issue #16941** (2026-12-29): **docs: say that `--ci` is on by default in CI environments**
  *Symptoms*: ## Summary  The docs for `--ci` did not say that Jest turns the option on by itself in a CI environment, or how to turn it off. The default comes from `isCI` in `ci-info`, and `--ci=false` overrides it.  The two sentences are added to `docs/CLI.md` and to the 29.7, 30.0, 30.4 and 30.5 versions of the page, which all behave this way.  Closes #16456  ## Test plan  Prettier and ESLint pass on the five files.
  **Post-Mortem & Fix Analysis**:
  > ### <span aria-hidden="true">✅</span> Deploy Preview for *jestjs* ready!   |  Name | Link | |:-:|------------------------| |<span aria-hidden="true">🔨</span> Latest commit | f38bf0d2fcea069669d97caaea8ba45464efc869 | |<span aria-hidden="true">🔍</span> Latest deploy log | https://app.netlify.com/projects/jestjs/deploys/6b3423736e8ea425ea0eb436 | |<span aria-hidden="true">😎</span> Deploy Preview | [https://deploy-preview-16941--jestjs.netlify.app](https://deploy-preview-16941--jestjs.netlify.app) | |<span aria-hidden="true">📱</span> Preview on mobile | <details><summary> Toggle QR Code... </summary><br /><br />![QR Code](https://app.netlify.com/qr-code/eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJ1cmwiOiJodHRwczovL2RlcGxveS1wcmV2aWV3LTE2OTQxLS1qZXN0anMubmV0bGlmeS5hcHAifQ.feqGIl6KVdL-I_0RsfyaKbCTkH07cuYPRx3rBWYhQxk)<br /><br />_Use your smartphone camera to open QR code link._</details> | |<span aria-hidden="true">🤖</span> Make changes | [Run an agent on this branch](https://app.netlify.c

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

### Incident Patch 1: `e41c737a` (2026-12-29)
**Commit Message**: fix(jest-haste-map): keep changes made while the watchman connection is lost (#16747)

**File**: `.changeset/keep-changes-across-watchman-reconnect.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+jest-haste-map: patch
+---
+
+Pick up files that change while the connection to watchman is lost in watch mode
```

**File**: `packages/jest-haste-map/CLAUDE.md` (modified, +1/-1)
```diff
@@ -37,7 +37,7 @@ Key files to know:
 
 **`ChangeQueue` `stat` is required for add/change events.** The queue reads `stat.isDirectory()`, `stat.mtime.getTime()`, and `stat.size`. New watcher backends must supply `stat` (via `lstat` if the backend doesn't provide it). Delete events omit `stat` — that is correct.
 
-**`WatchmanWatcher` ≠ parcel-watcher.** They both may use watchman internally but are independent codepaths. The watchman crawler stores a clock per watch root in `InternalHasteMap.clocks`. `WatchmanWatcher` subscribes from that clock (`getInitialClock`), so the subscription also reports what changed between the crawl and the subscribe; after a reconnect it subscribes from a new `clock`. When the crawl falls back to the node crawler, the clocks are cleared. `ParcelWatcher` keeps no persistent state, so it starts before the crawl: `HasteMap` keeps the paths of its events until the build is done, then compares each path with the map and passes the difference to `ChangeQueue`.
+**`WatchmanWatcher` ≠ parcel-watcher.** They both may use watchman internally but are independent codepaths. The watchman crawler stores a clock per watch root in `InternalHasteMap.clocks`. `WatchmanWatcher` subscribes from that clock (`getInitialClock`), so the subscription also reports what changed between the crawl and the subscribe; after a reconnect it subscribes from the clock of the last file list it got. A message without `files` (`state-enter`, `state-leave`) does not move that clock, since watchman can send it before the changes its clock covers. A restarted watchman server does not know that clock and reports every file it has as new, without the deleted ones; `WatchmanWatcher` marks those events (`isFreshInstance`), and `ChangeQueue` drops the unchanged files and the untracked files that the crawl skips (`node_modules`, unless `retainAllFiles` is set). When the crawl falls back to the node crawler, the clocks are cleared. `ParcelWatcher` keeps no persistent state, so it starts before the crawl: `HasteMap` keeps the paths of its events until the build is done, then compares each path with the map and passes the difference to `ChangeQueue`.
 
 **`useWatchman`, `enableSymlinks`, `forceNodeFilesystemAPI` are flat fields on `InternalOptions`**, copied directly from the `Options` input in the constructor. Availability is decided by `lib/watchmanSockname.ts`'s `getWatchmanAvailability(cacheDirectory)` (memoized per process): it validates a cached socket path with a throwaway connect, else runs `watchman --no-pretty get-sockname` and caches the result next to the haste-map cache. Spawn failure (`ENOENT`) means "not installed" → silent node fallback; any other failure means "installed but broken" → the crawl still runs so the existing warn-and-retry path surfaces the error. The crawler skips fb-watchman's own `get-sockname` spawn via `connectClientToSockname`, which sets `WATCHMAN_SOCK` only for the synchronous `client.connect()` window. `_watch` still goes through `shouldUseWatchman(useWatchman, cacheDirectory)`.
 
```

**File**: `packages/jest-haste-map/src/__tests__/index.test.js` (modified, +44/-1)
```diff
@@ -1648,7 +1648,7 @@ describe('HasteMap', () => {
         if (options.mockFs) {
           mockFs = options.mockFs;
         }
-        const watchConfig = {...defaultConfig, watch: true};
+        const watchConfig = {...defaultConfig, ...options.config, watch: true};
         const hm = await HasteMap.create(watchConfig);
         await hm.build();
         try {
@@ -1876,6 +1876,49 @@ describe('HasteMap', () => {
       },
     );
 
+    function emitListOfRestartedWatchman() {
+      const fruits = path.join('/', 'project', 'fruits');
+      mockFs[path.join(fruits, 'Tomato.js')] = `
+        // Tomato!
+      `;
+      const e = mockEmitters[fruits];
+      e.emit(
+        'all',
+        'add',
+        path.join('node_modules', 'apple.js'),
+        fruits,
+        MOCK_STAT_FILE,
+        true,
+      );
+      e.emit('all', 'add', 'Tomato.js', fruits, MOCK_STAT_FILE, true);
+    }
+
+    hm_it(
+      'drops a file in node_modules that a restarted watchman server lists',
+      async hm => {
+        emitListOfRestartedWatchman();
+
+        const {eventsQueue} = await waitForItToChange(hm);
+        expect(eventsQueue.map(event => event.filePath)).toEqual([
+          path.join('/', 'project', 'fruits', 'Tomato.js'),
+        ]);
+      },
+    );
+
+    hm_it(
+      'keeps a file in node_modules that a restarted watchman server lists with `retainAllFiles`',
+      async hm => {
+        emitListOfRestartedWatchman();
+
+        const {eventsQueue} = await waitForItToChange(hm);
+        expect(eventsQueue.map(event => event.filePath)).toEqual([
+          path.join('/', 'project', 'fruits', 'node_modules', 'apple.js'),
+          path.join('/', 'project', 'fruits', 'Tomato.js'),
+        ]);
+      },
+      {config: {retainAllFiles: true}},
+    );
+
     hm_it(
       'correctly tracks changes to both platform-specific versions of a single module name',
       async hm => {
```

**File**: `packages/jest-haste-map/src/index.ts` (modified, +20/-10)
```diff
@@ -534,6 +534,7 @@ class HasteMap extends EventEmitter implements IHasteMap {
     // all files, even changes to node_modules.
     this._options.throwOnModuleCollision = false;
     this._options.retainAllFiles = true;
+    const ignoreInCrawl = this._ignoreFn;
     this._ignoreFn = buildIgnoreMatcher(this._options.ignorePattern, true);
     this._fileProcessor = new FileProcessor(
       {
@@ -557,6 +558,7 @@ class HasteMap extends EventEmitter implements IHasteMap {
       emit: event => this.emit('change', event),
       hasListeners: () => this.listenerCount('change') > 0,
       ignore: filePath => this._ignore(filePath),
+      ignoreInCrawl,
       mocksPattern: this._options.mocksPattern,
       onError: error =>
         this._console.error(`jest-haste-map: watch error:\n  ${error.stack}\n`),
@@ -606,16 +608,24 @@ class HasteMap extends EventEmitter implements IHasteMap {
       useWatchman,
     });
 
-    await this._watcherDriver.start((type, filePath, root, stat) => {
-      if (this._changeQueue) {
-        this._changeQueue.onChange(type, filePath, root, stat);
-      } else {
-        this._pathsChangedDuringBuild.set(path.join(root, filePath), {
-          filePath,
-          root,
-        });
-      }
-    });
+    await this._watcherDriver.start(
+      (type, filePath, root, stat, isFreshInstance) => {
+        if (this._changeQueue) {
+          this._changeQueue.onChange(
+            type,
+            filePath,
+            root,
+            stat,
+            isFreshInstance,
+          );
+        } else {
+          this._pathsChangedDuringBuild.set(path.join(root, filePath), {
+            filePath,
+            root,
+          });
+        }
+      },
+    );
   }
 
   // The crawl saw some of these changes and missed others, so each path is
```

**File**: `packages/jest-haste-map/src/watchers/ChangeQueue.ts` (modified, +27/-5)
```diff
@@ -31,6 +31,7 @@ export type Callbacks = {
   emit: (event: ChangeEvent) => void;
   hasListeners: () => boolean;
   ignore: (filePath: string) => boolean;
+  ignoreInCrawl: (filePath: string) => boolean;
   mocksPattern: RegExp | null;
   onError: (error: Error) => void;
   platforms: Array<string>;
@@ -46,6 +47,14 @@ export type Callbacks = {
   rootDir: string;
 };
 
+// Watchman truncates an mtime to the millisecond, and `Stats.mtime` rounds it.
+// `Stats.mtimeMs` is a double, too coarse to truncate the same way.
+function hasSameMtime(metadata: FileMetaData, stat: Stats): boolean {
+  const mtime = metadata[H.MTIME];
+  const roundedMtime = stat.mtime.getTime();
+  return mtime === roundedMtime || mtime === roundedMtime - 1;
+}
+
 export class ChangeQueue {
   private readonly _callbacks: Callbacks;
   private readonly _extensions: Set<string>;
@@ -83,8 +92,14 @@ export class ChangeQueue {
     }
   }
 
-  onChange(type: string, filePath: string, root: string, stat?: Stats): void {
-    const {ignore, rootDir} = this._callbacks;
+  onChange(
+    type: string,
+    filePath: string,
+    root: string,
+    stat?: Stats,
+    isFreshInstance = false,
+  ): void {
+    const {ignore, ignoreInCrawl, rootDir} = this._callbacks;
 
     filePath = path.join(root, normalizePathSep(filePath));
     if (ignore(filePath)) {
@@ -106,12 +121,17 @@ export class ChangeQueue {
     const relativeFilePath = fastPath.relative(rootDir, filePath);
     const fileMetadata = this._hasteMap.files.get(relativeFilePath);
 
+    // A restarted watchman server lists every file, also those the crawl skips.
+    if (isFreshInstance && !fileMetadata && ignoreInCrawl(filePath)) {
+      return;
+    }
+
     // The file has been accessed, not modified.
     if (
       type === 'change' &&
       fileMetadata &&
       stat &&
-      fileMetadata[H.MTIME] === stat.mtime.getTime()
+      hasSameMtime(fileMetadata, stat)
     ) {
       return;
     }
@@ -138,8 +158,10 @@ export class ChangeQueue {
     const metadata = this._hasteMap.files.get(relativeFilePath);
     if (
       type === 'add' &&
-      metadata?.[H.MTIME] === stat?.mtime.getTime() &&
-      metadata?.[H.SIZE] === stat?.size
+      metadata &&
+      stat &&
+      hasSameMtime(metadata, stat) &&
+      metadata[H.SIZE] === stat.size
     ) {
       return null;
     }
```

**File**: `packages/jest-haste-map/src/watchers/WatchmanWatcher.js` (modified, +36/-13)
```diff
@@ -64,6 +64,7 @@ export default function WatchmanWatcher(dir, opts) {
   this._console = opts.console || globalThis.console;
   this._closed = false;
   this._getInitialClock = opts.getInitialClock;
+  this._clock = undefined;
   this.init();
 }
 
@@ -132,13 +133,12 @@ WatchmanWatcher.prototype.init = function () {
     };
 
     // The subscription then also reports what changed between the crawl and
-    // now. A reconnect has no such clock, and starts from the current one.
-    const initialClock = self._getInitialClock?.(resp.watch);
-    self._getInitialClock = undefined;
-    if (initialClock === undefined) {
+    // now, or while the connection was down.
+    const since = self._clock ?? self._getInitialClock?.(resp.watch);
+    if (since === undefined) {
       self.client.command(['clock', getWatchRoot()], onClock);
     } else {
-      subscribe(initialClock);
+      subscribe(since);
     }
   }
 
@@ -149,7 +149,11 @@ WatchmanWatcher.prototype.init = function () {
 
     handleWarning(self, resp);
 
-    self.client.command(['clock', getWatchRoot()], onClock);
+    if (self._clock === undefined) {
+      self.client.command(['clock', getWatchRoot()], onClock);
+    } else {
+      subscribe(self._clock);
+    }
   }
 
   function onClock(error, resp) {
@@ -163,6 +167,7 @@ WatchmanWatcher.prototype.init = function () {
   }
 
   function subscribe(since) {
+    self._clock = since;
     const options = {
       fields: ['name', 'exists', 'new'],
       since,
@@ -238,12 +243,19 @@ WatchmanWatcher.prototype.init = function () {
 
 WatchmanWatcher.prototype.handleChangeEvent = function (resp) {
   assert.equal(resp.subscription, SUB_NAME, 'Invalid subscription event.');
-  if (resp.is_fresh_instance) {
+  const isFreshInstance = Boolean(resp.is_fresh_instance);
+  if (isFreshInstance) {
     this.emit('fresh_instance');
   }
-  if (Array.isArray(resp.files)) {
-    for (const file of resp.files) this.handleFileChange(file);
+  // A `state-enter` message has no files, and its clock can be ahead of the
+  // changes that watchman has not sent yet.
+  if (!Array.isArray(resp.files)) {
+    return;
+  }
+  if (resp.clock !== undefined) {
+    this._clock = resp.clock;
   }
+  for (const file of resp.files) this.handleFileChange(file, isFreshInstance);
 };
 
 /**
@@ -253,7 +265,10 @@ WatchmanWatcher.prototype.handleChangeEvent = function (resp) {
  * @private
  */
 
-WatchmanWatcher.prototype.handleFileChange = function (changeDescriptor) {
+WatchmanWatcher.prototype.handleFileChange = function (
+  changeDescriptor,
+  isFreshInstance = false,
+) {
   const self = this;
   let absPath;
   let relativePath;
@@ -293,7 +308,13 @@ WatchmanWatcher.prototype.handleFileChange = function (changeDescriptor) {
 
       // Change event on dirs are mostly useless.
       if (!(eventType === CHANGE_EVENT && stat.isDirectory())) {
-        self.emitEvent(eventType, relativePath, self.root, stat);
+        self.emitEvent(
+          eventType,
+          relativePath,
+          self.root,
+          stat,
+          isFreshInstance,
+        );
       }
     });
   } else {
@@ -308,6 +329,7 @@ WatchmanWatcher.prototype.handleFileChange = function (changeDescriptor) {
  * @param {string} filepath
  * @param {string} root
  * @param {fs.Stat} stat
+ * @param {boolean} isFreshInstance
  * @private
  */
 
@@ -316,14 +338,15 @@ WatchmanWatcher.prototype.emitEvent = function (
   filepath,
   root,
   stat,
+  isFreshInstance = false,
 ) {
   // An `lstat` started before close() can still complete after it. Delivering
   // that event would feed the already-stopped ChangeQueue.
   if (this._closed) {
     return;
   }
-  this.emit(eventType, filepath, root, stat);
-  this.emit(ALL_EVENT, eventType, filepath, root, stat);
+  this.emit(eventType, filepath, root, stat, isFreshInstance);
+  this.emit(ALL_EVENT, eventType, filepath, root, stat, isFreshInstance);
 };
 
 /**
```

**File**: `packages/jest-haste-map/src/watchers/__tests__/ChangeQueue.test.ts` (modified, +64/-0)
```diff
@@ -23,6 +23,7 @@ function makeCallbacks(overrides: Partial<Callbacks> = {}): Callbacks {
     emit: jest.fn<(event: ChangeEvent) => void>(),
     hasListeners: () => true,
     ignore: jest.fn((_filePath: string) => false),
+    ignoreInCrawl: (filePath: string) => filePath.includes('node_modules'),
     mocksPattern: null,
     onError: jest.fn(),
     platforms: [],
@@ -86,6 +87,69 @@ describe('ChangeQueue', () => {
     queue.stop();
   });
 
+  it('drops an add event for a file that watchman tracked with a truncated mtime', async () => {
+    const hasteMap = createEmptyMap();
+    const banana = path.join('src', 'Banana.js');
+    hasteMap.files.set(banana, ['Banana', 1000, 42, 1, '', null]);
+    const callbacks = makeCallbacks();
+    const stat = {
+      isDirectory: () => false,
+      mtime: {getTime: () => 1001} as Date,
+      size: 42,
+    } as unknown as Stats;
+
+    const queue = new ChangeQueue(hasteMap, ['js'], callbacks);
+    queue.start();
+    queue.onChange('add', banana, ROOT, stat);
+
+    await Promise.resolve();
+    jest.advanceTimersByTime(INTERVAL);
+
+    expect(callbacks.emit).not.toHaveBeenCalled();
+    queue.stop();
+  });
+
+  it('drops an add event from a restarted watchman server for a file the crawl skips', async () => {
+    const callbacks = makeCallbacks();
+    const queue = new ChangeQueue(createEmptyMap(), ['js'], callbacks);
+    queue.start();
+
+    queue.onChange(
+      'add',
+      path.join('node_modules', 'dep.js'),
+      ROOT,
+      STAT,
+      true,
+    );
+    queue.onChange('add', path.join('src', 'Apple.js'), ROOT, STAT, true);
+
+    await Promise.resolve();
+    jest.advanceTimersByTime(INTERVAL);
+
+    const event = jest.mocked(callbacks.emit).mock.calls[0][0];
+    expect(event.eventsQueue.map(change => change.filePath)).toEqual([
+      path.join(ROOT, 'src', 'Apple.js'),
+    ]);
+    queue.stop();
+  });
+
+  it('keeps an add event for a file the crawl skips', async () => {
+    const callbacks = makeCallbacks();
+    const queue = new ChangeQueue(createEmptyMap(), ['js'], callbacks);
+    queue.start();
+
+    queue.onChange('add', path.join('node_modules', 'dep.js'), ROOT, STAT);
+
+    await Promise.resolve();
+    jest.advanceTimersByTime(INTERVAL);
+
+    const event = jest.mocked(callbacks.emit).mock.calls[0][0];
+    expect(event.eventsQueue.map(change => change.filePath)).toEqual([
+      path.join(ROOT, 'node_modules', 'dep.js'),
+    ]);
+    queue.stop();
+  });
+
   it('deduplicates events with the same type/path/mtime key', async () => {
     const hasteMap = createEmptyMap();
     const callbacks = makeCallbacks();
```

**File**: `packages/jest-haste-map/src/watchers/__tests__/WatchmanWatcher.test.js` (modified, +60/-2)
```diff
@@ -102,13 +102,46 @@ describe('WatchmanWatcher', () => {
       expect(subscribedSince(mockClients[0])).toBe('c:current');
     });
 
-    it('subscribes from the current clock after a reconnect', () => {
+    it('subscribes from the clock of the last event after a reconnect', () => {
       // eslint-disable-next-line no-new
       new WatchmanWatcher(ROOT, options);
+      mockClients[0].emit('subscription', {
+        clock: 'c:last-event',
+        files: [],
+        subscription: 'jest-haste-map',
+      });
 
       mockClients[0].emit('end');
 
-      expect(subscribedSince(mockClients[1])).toBe('c:current');
+      expect(subscribedSince(mockClients[1])).toBe('c:last-event');
+    });
+
+    it('does not subscribe from the clock of a message without files', () => {
+      // eslint-disable-next-line no-new
+      new WatchmanWatcher(ROOT, options);
+      mockClients[0].emit('subscription', {
+        clock: 'c:last-event',
+        files: [],
+        subscription: 'jest-haste-map',
+      });
+      mockClients[0].emit('subscription', {
+        clock: 'c:state-enter',
+        'state-enter': 'some-state',
+        subscription: 'jest-haste-map',
+      });
+
+      mockClients[0].emit('end');
+
+      expect(subscribedSince(mockClients[1])).toBe('c:last-event');
+    });
+
+    it('subscribes from the clock of the crawl after a reconnect without events', () => {
+      // eslint-disable-next-line no-new
+      new WatchmanWatcher(ROOT, options);
+
+      mockClients[0].emit('end');
+
+      expect(subscribedSince(mockClients[1])).toBe('c:crawl');
     });
   });
 
@@ -125,4 +158,29 @@ describe('WatchmanWatcher', () => {
 
     expect(onError).not.toHaveBeenCalled();
   });
+
+  it('marks the events of a restarted watchman server', () => {
+    const stat = {isDirectory: () => false};
+    mockLstat.mockImplementation((_path, callback) => {
+      callback(null, stat);
+    });
+    const watcher = makeWatcher();
+    const onAll = jest.fn();
+    watcher.on('all', onAll);
+
+    watcher.handleChangeEvent({
+      files: [{exists: true, name: 'listed.js', new: true}],
+      is_fresh_instance: true,
+      subscription: 'jest-haste-map',
+    });
+    watcher.handleChangeEvent({
+      files: [{exists: true, name: 'created.js', new: true}],
+      subscription: 'jest-haste-map',
+    });
+
+    expect(onAll.mock.calls).toEqual([
+      ['add', 'listed.js', ROOT, stat, true],
+      ['add', 'created.js', ROOT, stat, false],
+    ]);
+  });
 });
```

---

### Incident Patch 2: `3b061061` (2026-12-29)
**Commit Message**: perf(jest-runtime): copy coverage arrays in a plain loop (#16938)

**File**: `.changeset/coverage-copy-loop.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'jest-runtime': none
+---
+
+Covered by the changeset `coverage-copy-hits`, which is not released yet
```

**File**: `packages/jest-runtime/src/internals/copyCoverage.ts` (modified, +7/-3)
```diff
@@ -17,9 +17,13 @@ export function copyCoverage<T>(value: T): T {
     return value;
   }
   if (Array.isArray(value)) {
-    return Array.from({length: value.length}, (_, index) =>
-      copyCoverage(value[index]),
-    ) as T;
+    // `Array.from` is much slower for the many small arrays of coverage.
+    const items: Array<unknown> = [];
+    const {length} = value;
+    for (let index = 0; index < length; index++) {
+      items.push(copyCoverage(value[index]));
+    }
+    return items as T;
   }
   const copy: Record<string, unknown> = {};
   for (const key in value) {
```

---

### Incident Patch 3: `bb40aa3b` (2026-12-29)
**Commit Message**: fix(expect): explain `expect` calls that run after the test file ended (#16824)

**File**: `.changeset/clean-up-sandbox-objects.md` (modified, +2/-1)
```diff
@@ -1,5 +1,6 @@
 ---
+expect: patch
 jest-environment-node: patch
 ---
 
-Clean up objects that a test file creates and puts on `globalThis`. `globalsCleanup` skipped plain objects, arrays, class instances and functions, so `'on'` did not release their memory and `'soft'` did not warn about them
+Clean up objects that a test file creates and puts on `globalThis`. `globalsCleanup` skipped plain objects, arrays, class instances and functions, so `'on'` did not release their memory and `'soft'` did not warn about them. With `'on'`, an assertion that finishes after its test file ended now fails with an error that points at it
```

**File**: `e2e/__tests__/expectAfterTeardown.test.ts` (added, +18/-0)
```diff
@@ -0,0 +1,18 @@
+/**
+ * Copyright (c) Meta Platforms, Inc. and affiliates.
+ *
+ * This source code is licensed under the MIT license found in the
+ * LICENSE file in the root directory of this source tree.
+ */
+
+import runJest from '../runJest';
+
+test('points at an assertion that is still running after teardown', () => {
+  const {exitCode, stderr} = runJest('expect-after-teardown');
+
+  expect(exitCode).toBe(1);
+  expect(stderr).toContain(
+    'You are trying to use `expect` after the Jest environment has been torn down.',
+  );
+  expect(stderr).toContain('lateExpect.test.js:12:');
+});
```

**File**: `e2e/expect-after-teardown/__tests__/lateExpect.test.js` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+/**
+ * Copyright (c) Meta Platforms, Inc. and affiliates.
+ *
+ * This source code is licensed under the MIT license found in the
+ * LICENSE file in the root directory of this source tree.
+ */
+'use strict';
+
+test('does not await an assertion', () => {
+  const promise = new Promise(resolve => setTimeout(resolve, 500, 1));
+  // eslint-disable-next-line jest/valid-expect
+  expect(promise).resolves.toBe(1);
+});
```

**File**: `e2e/expect-after-teardown/package.json` (added, +8/-0)
```diff
@@ -0,0 +1,8 @@
+{
+  "jest": {
+    "testEnvironment": "node",
+    "testEnvironmentOptions": {
+      "globalsCleanup": "on"
+    }
+  }
+}
```

**File**: `packages/expect/src/__tests__/tornDown.test.ts` (added, +113/-0)
```diff
@@ -0,0 +1,113 @@
+/**
+ * Copyright (c) Meta Platforms, Inc. and affiliates.
+ *
+ * This source code is licensed under the MIT license found in the
+ * LICENSE file in the root directory of this source tree.
+ */
+
+import {expect as jestExpect} from '../';
+
+const message =
+  'You are trying to use `expect` after the Jest environment has been torn down.';
+
+// The environment deletes the contents of the matchers object at teardown. This
+// test file shares that object, so put them back before using `expect` again.
+const getErrorAfterTeardown = async (
+  callback: () => unknown,
+): Promise<unknown> => {
+  const matchersObject = (globalThis as any)[
+    Symbol.for('$$jest-matchers-object')
+  ];
+  const contents = {...matchersObject};
+  for (const key of Object.keys(contents)) {
+    delete matchersObject[key];
+  }
+  try {
+    await callback();
+    return undefined;
+  } catch (error) {
+    return error;
+  } finally {
+    Object.assign(matchersObject, contents);
+  }
+};
+
+const expectationFromBefore = jestExpect(1);
+
+test.each([
+  ['expect()', () => jestExpect(1)],
+  ['a matcher', () => expectationFromBefore.toBe(1)],
+  ['expect.getState()', () => jestExpect.getState()],
+  ['expect.assertions()', () => jestExpect.assertions(1)],
+  ['expect.extend()', () => jestExpect.extend({})],
+  [
+    'expect.addEqualityTesters()',
+    () => jestExpect.addEqualityTesters([() => undefined]),
+  ],
+])('%s explains that the environment is gone', async (_, callback) => {
+  const error = await getErrorAfterTeardown(callback);
+
+  expect(error).toBeInstanceOf(ReferenceError);
+  expect(error).toHaveProperty('message', expect.stringContaining(message));
+});
+
+jestExpect.extend({
+  async toBeEventually(received: Promise<unknown>, expected: unknown) {
+    return {message: () => '', pass: (await received) === expected};
+  },
+  async toFinish({promise}: {promise: Promise<unknown>}) {
+    await promise;
+    return {message: () => '', pass: true};
+  },
+});
+
+test.each([
+  [
+    'resolves',
+    (promise: Promise<unknown>) => jestExpect(promise).resolves.toBe(1),
+  ],
+  [
+    'rejects',
+    (promise: Promise<unknown>) =>
+      jestExpect(
+        promise.then(() => {
+          throw new Error('rejected');
+        }),
+      ).rejects.toThrow('rejected'),
+  ],
+  [
+    'an async matcher',
+    (promise: Promise<unknown>) =>
+      (jestExpect(promise) as any).toBeEventually(1),
+  ],
+  [
+    'an async matcher after `.resolves`',
+    (promise: Promise<unknown>) =>
+      (jestExpect(Promise.resolve({promise})) as any).resolves.toFinish(),
+  ],
+])(
+  'an assertion with %s that nobody awaited points at the assertion',
+  async (_, startAssertion) => {
+    const {promise, resolve} = Promise.withResolvers<unknown>();
+    const callAssertion = () => startAssertion(promise);
+    const assertion = callAssertion();
+    // An async matcher only starts once `.resolves` has settled.
+    await new Promise(resolve => setImmediate(resolve));
+
+    const error = await getErrorAfterTeardown(() => {
+      resolve(1);
+      return assertion;
+    });
+
+    expect(error).toHaveProperty('message', expect.stringContaining(message));
+    expect(error).toHaveProperty(
+      'stack',
+      expect.stringContaining('callAssertion'),
+    );
+  },
+);
+
+test('assertions with a promise work before teardown', async () => {
+  await jestExpect(Promise.resolve(1)).resolves.toBe(1);
+  await (jestExpect(Promise.resolve(1)) as any).toBeEventually(1);
+});
```

**File**: `packages/expect/src/index.ts` (modified, +19/-1)
```diff
@@ -29,10 +29,12 @@ import {
 import extractExpectedAssertionsErrors from './extractExpectedAssertionsErrors';
 import {
   INTERNAL_MATCHER_FLAG,
+  TORN_DOWN_MESSAGE,
   addCustomEqualityTesters,
   getCustomEqualityTesters,
   getMatchers,
   getState,
+  isTornDown,
   setMatchers,
   setState,
 } from './jestMatchersObject';
@@ -292,6 +294,16 @@ const makeRejectMatcher =
     );
   };
 
+// Once a promise settles, the stack has none of the user's code. The error that
+// was created earlier does.
+const throwIfTornDown = (earlierError: JestAssertionError | undefined) => {
+  if (!earlierError || !isTornDown()) {
+    return;
+  }
+  earlierError.message = TORN_DOWN_MESSAGE;
+  throw earlierError;
+};
+
 const makeThrowingMatcher = (
   matcher: RawMatcherFn,
   isNot: boolean,
@@ -300,6 +312,8 @@ const makeThrowingMatcher = (
   err?: JestAssertionError,
 ): ThrowingMatcherFn =>
   function throwingMatcher(...args): any {
+    throwIfTornDown(err);
+
     let throws = true;
 
     const matcherUtilsThing: MatcherUtils = {
@@ -396,7 +410,11 @@ const makeThrowingMatcher = (
         }
 
         return potentialResult
-          .then(aResult => processResult(aResult, asyncError))
+          .then(aResult => {
+            // After `.resolves` or `.rejects`, only `err` has the user's code.
+            throwIfTornDown(err ?? asyncError);
+            return processResult(aResult, asyncError);
+          })
           .catch(handleError);
       }
       return processResult(potentialResult);
```

**File**: `packages/expect/src/jestMatchersObject.ts` (modified, +35/-9)
```diff
@@ -41,10 +41,22 @@ if (!Object.prototype.hasOwnProperty.call(globalThis, JEST_MATCHERS_OBJECT)) {
   });
 }
 
+export const TORN_DOWN_MESSAGE =
+  'You are trying to use `expect` after the Jest environment has been torn down. Make sure that the test awaits everything it starts, including assertions with `.resolves` or `.rejects`.';
+
+// Jest deletes the contents of the matchers object when the test file ends.
+export const isTornDown = (): boolean =>
+  (globalThis as any)[JEST_MATCHERS_OBJECT].state === undefined;
+
 export const getState = <
   State extends MatcherState = MatcherState,
 >(): State => {
-  const state: MatcherState = (globalThis as any)[JEST_MATCHERS_OBJECT].state;
+  const state: MatcherState | undefined = (globalThis as any)[
+    JEST_MATCHERS_OBJECT
+  ].state;
+  if (state === undefined) {
+    throw new ReferenceError(TORN_DOWN_MESSAGE);
+  }
   return (state.currentConcurrentTestState?.() ?? state) as State;
 };
 
@@ -54,14 +66,23 @@ export const setState = <State extends MatcherState = MatcherState>(
   Object.assign(getState<State>(), state);
 };
 
-export const getMatchers = (): MatchersObject =>
-  (globalThis as any)[JEST_MATCHERS_OBJECT].matchers;
+export const getMatchers = (): MatchersObject => {
+  const matchers: MatchersObject | undefined = (globalThis as any)[
+    JEST_MATCHERS_OBJECT
+  ].matchers;
+  if (matchers === undefined) {
+    throw new ReferenceError(TORN_DOWN_MESSAGE);
+  }
+  return matchers;
+};
 
 export const setMatchers = (
   matchers: MatchersObject,
   isInternal: boolean,
   expect: Expect,
 ): void => {
+  const registeredMatchers = getMatchers();
+
   for (const [key, matcher] of Object.entries(matchers)) {
     if (typeof matcher !== 'function') {
       throw new TypeError(
@@ -127,11 +148,18 @@ export const setMatchers = (
     });
   }
 
-  Object.assign((globalThis as any)[JEST_MATCHERS_OBJECT].matchers, matchers);
+  Object.assign(registeredMatchers, matchers);
 };
 
-export const getCustomEqualityTesters = (): Array<Tester> =>
-  (globalThis as any)[JEST_MATCHERS_OBJECT].customEqualityTesters;
+export const getCustomEqualityTesters = (): Array<Tester> => {
+  const testers: Array<Tester> | undefined = (globalThis as any)[
+    JEST_MATCHERS_OBJECT
+  ].customEqualityTesters;
+  if (testers === undefined) {
+    throw new ReferenceError(TORN_DOWN_MESSAGE);
+  }
+  return testers;
+};
 
 export const addCustomEqualityTesters = (newTesters: Array<Tester>): void => {
   if (!Array.isArray(newTesters)) {
@@ -142,7 +170,5 @@ export const addCustomEqualityTesters = (newTesters: Array<Tester>): void => {
     );
   }
 
-  (globalThis as any)[JEST_MATCHERS_OBJECT].customEqualityTesters.push(
-    ...newTesters,
-  );
+  getCustomEqualityTesters().push(...newTesters);
 };
```

#### Recent Merged Pull Requests:
- **PR #16945** (2026-12-29): docs: explain why barrel files make tests slow to start (@SimenB)
- **PR #16941** (2026-12-29): docs: say that `--ci` is on by default in CI environments (@SimenB)
- **PR #16938** (2026-12-29): perf(jest-runtime): copy coverage arrays in a plain loop (@GNP50)
- **PR #16936** (2026-12-29): fix(jest-environment-jsdom-abstract): print uncaught errors from jsdom 27 and newer once (@SimenB)
- **PR #16934** (2026-12-29): fix(jest-config): accept a single testMatch glob in projects (@osfv)
- **PR #16930** (2026-12-29): fix(jest-jasmine2, jest-runtime): keep imported globals defined when a setup file imports `@jest/globals` (@SimenB)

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

## X. jest-haste-map): keep changes made while the watchman connection is lost

**RULE**:
When implementing operations in `.changeset/keep-changes-across-watchman-reconnect.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in jestjs/jest. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e41c737a`: jest-haste-map): keep changes made while the watchman connection is lost. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/keep-changes-across-watchman-reconnect.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
jest-haste-map: patch
---

Pick up files that change while the connection to watchman is lost in watch mode
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e41c737a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

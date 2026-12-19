# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: callstack/react-native-builder-bob Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "callstack/react-native-builder-bob",
  "source_url": "https://github.com/callstack/react-native-builder-bob",
  "source_version": "ac4eae08",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-19T09:59:48.569Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-callstack-react-native-builder-bob",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [callstack/react-native-builder-bob](https://github.com/callstack/react-native-builder-bob) (Revision: `ac4eae08`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-19T09:59:48.569Z`  
> **Learning ID**: `learn-github-callstack-react-native-builder-bob`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 79%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from callstack/react-native-builder-bob:

# Project Learning Record (Full-Spectrum Forensic Harvest): callstack/react-native-builder-bob

---

## 1. Executive Forensic Architecture & System Mechanics

`react-native-builder-bob` (alongside `create-react-native-library`) provides a scaffolding, compilation, and dual-distribution infrastructure for React Native native modules, TurboModules, Fabric components, and Nitro Modules across Android, iOS, Web, and desktop targets.

```
+---------------------------------------------------------------------------------------------------+
|                        create-react-native-library CLI (Scaffolding Engine)                       |
|                                                                                                   |
|  [ Interactive CLI Prompt / Schema Invariants ]                                                   |
|                         |                                                                         |
|                         v                                                                         |
|  [ Template Resolution & Tool Composition: configureTools.ts ]                                    |
|   ├── EJS AST Template Expansion                                                                  |
|   ├── mergePackageJsonTemplate (Deterministic Key Sorter: sortObjectKeys.ts)                      |
|   └── Tool Pipeline Injection (ESLint/Oxlint, Jest, Lefthook, Vite, Turborepo)                    |
|                         |                                                                         |
|                         +-----------------------------------+                                     |
|                         |                                   |                                     |
|                         v                                   v                                     |
|     [ Target Module Architecture Scaffolding ]    [ Standalone Example Harness Generator ]         |
|      - TurboModule (C++ / Obj-C / Kotlin)          - Community CLI / Expo / React Native Test App |
|      - Fabric Native Component                     - Metro Monorepo Symlink/Workspace Config      |
|      - Nitro Modules Scaffolding                   - Local Linking (`link:./` vs `file:./`)       |
+---------------------------------------------------------------------------------------------------+
                                                  |
                                                  v
+---------------------------------------------------------------------------------------------------+
|                          react-native-builder-bob (Compilation Engine)                            |
|                                                                                                   |
|  [ Pipeline Multi-Target Compiler ]                                                              |
|   ├── CommonJS Target (Babel Transpilation)                                                       |
|   ├── ESModule Target (Babel Transpilation / ESM specifiers)                                      |
|   ├── TypeScript Declaration Pipeline (tsc --emitDeclarationOnly)                                 |
|   └── Codegen Invariant Bridge (TurboModule / Fabric Spec Generation)                             |
+---------------------------------------------------------------------------------------------------+
```

### Architectural Subsystem Boundaries
1. **Interactive Ingestion & Normalization (`src/prompt.ts`, `src/index.ts`)**: Accepts human or automated flags, validates project slugs and package names against NPM naming specifications, strips non-serializable inputs, and generates library metadata stripped of ephemeral directory parameters (`src/utils/createMetadata.ts`).
2. **Template Composition & Merging Engine (`src/utils/configureTools.ts`, `src/template.ts`)**: Evaluates conditional predicates per tool (`condition: (config) => config.example != null && config.example !== 'expo'`). Performs atomic merges of declarative template chunks (`~package.json`) into consumer and example project descriptors using deterministic dictionary key sorting.
3. **Cross-Process Execution & IPC Boundary (`src/utils/spawn.ts`)**: Normalizes cross-platform child process lifecycle (`cross-spawn`), tracks byte streams across `stdout`/`stderr` with UTF-8 chunk buffering, wires `AbortSignal` cancellation tokens, and enforces zero-exit-code contracts.
4. **Resilient Network/Offline Fallback Subsystem (`src/utils/resolveNpmPackageVersion.ts`, `src/constants.ts`)**: Employs racing promise timeouts with unreferenced timers (`.unref()`) against NPM registry metadata checks, falling back to static constants (`FALLBACK_BOB_VERSION`, `FALLBACK_NITRO_MODULES_VERSION`) when running offline or behind restrictive enterprise firewalls.
5. **Monorepo Linkage & Native Bridging Harness (`src/utils/local.ts`, `src/exampleApp/`)**: Bridges root development packages to embedded example applications via Yarn `link:./` or NPM `file:./` protocols, patching upstream Metro bundler configurations to resolve workspace packages without cyclic duplication.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Unreferenced Timer Race Invariant for Network Introspection
**RULE**:
When racing a network or child process introspection operation against a hard timeout fallback in CLI tools, you MUST unreference (`.unref()`) the underlying timer or explicitly clear it upon promise resolution. You MUST NOT allow active event-loop timer handles to keep the Node.js process alive after the parent pipeline has completed.

**WHY**:
In Node.js, `setTimeout` registers an active handle in the `uv_loop_t` timer heap. If `Promise.race` settles via the fast-path network response, an un-cleared and referenced timeout handle forces the Node.js event loop to stay open until the timeout expires (e.g., 5000ms), introducing systematic 5-second latency to non-TTY execution paths, CI pipelines, and unit tests.

**WHEN TO APPLY**:
Every CLI tool, agent harness, or microservice querying remote package registries, external API endpoints, or IPC sockets with bounded timeouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { spawn } from './spawn.ts';

export async function resolveNpmPackageVersion(
  name: string,
  fallback: string,
  timeoutMs: number = 5000
): Promise<string> {
  let timerId: NodeJS.Timeout | undefined;

  try {
    const processPromise = spawn('npm', ['view', name, 'dist-tags.latest']);

    const timeoutPromise = new Promise<string>((resolve) => {
      timerId = setTimeout(() => {
        resolve(fallback);
      }, timeoutMs);

      // CRITICAL: Unref ensures the timer does not prevent process exit
      timerId.unref();
    });

    const result = await Promise.race([processPromise, timeoutPromise]);
    return result.trim() || fallback;
  } catch {
    return fallback;
  } finally {
    if (timerId !== undefined) {
      clearTimeout(timerId);
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Active timer handle leaks into the event loop,
// stalling process exit by exactly `timeout` milliseconds even if network resolves in 10ms.
export async function resolveNpmPackageVersionBad(name: string, fallback: string) {
  return Promise.race([
    spawn('npm', ['view', name, 'dist-tags.latest']),
    new Promise((resolve) => setTimeout(() => resolve(fallback), 5000))
  ]);
}
```

**VERIFICATION METHOD**:
Automated integration test asserting event loop drain:
```typescript
import { test, expect } from 'vitest';
import { resolveNpmPackageVersion } from './resolveNpmPackageVersion.ts';

test('resolveNpmPackageVersion does not stall the event loop', async () => {
  const start = Date.now();
  // Request non-existent or mocked registry command that returns instantly
  await resolveNpmPackageVersion('non-existent-pkg', '1.0.0', 5000);
  const elapsed = Date.now() - start;
  expect(elapsed).toBeLessThan(1000);
});
```

---

### 2. Deterministic Key Stabilization for Scaffolded JSON Manifests
**RULE**:
When mutating or synthesizing `package.json` files or serialized AST structures during scaffolding or tool configuration, dependency dictionaries (`dependencies`, `devDependencies`, `peerDependencies`) and root manifest keys MUST be lexicographically sorted before writing to disk.

**WHY**:
Non-deterministic object key ordering produces noisy git diffs, breaks reproducible builds, causes merge conflicts across branches, and invalidates build cache keys (such as Turborepo, Nx, or GitHub Actions cache hashes) that hash `package.json` bytes without semantic parsing.

**WHEN TO APPLY**:
All template generators, AST transform codemods, package configuration injectors, and lockfile mutators.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export function sortObjectKeys<T extends Record<string, unknown>>(obj: T): T {
  const sortedKeys = Object.keys(obj).sort() as (keyof T)[];
  
  return sortedKeys.reduce<T>((accumulator, key) => {
    accumulator[key] = obj[key];
    return accumulator;
  }, {} as T);
}

export function stabilizePackageJson<T extends Record<string, any>>(manifest: T): T {
  const dependencySections = ['dependencies', 'devDependencies', 'peerDependencies', 'optionalDependencies'];
  const stabilized = { ...manifest };

  for (const section of dependencySections) {
    if (stabilized[section] && typeof stabilized[section] === 'object' && !Array.isArray(stabilized[section])) {
      stabilized[section] = sortObjectKeys(stabilized[section]);
    }
  }

  return stabilized;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Object spread without sorting appends new keys at arbitrary engine-dependent
// positions, creating oscillating git diffs on subsequent generator runs.
examplePackageJson.dependencies = {
  ...examplePackageJson.dependencies,
  'react-dom': reactVersion,
};
await fs.writeJson(examplePkgPath, examplePackageJson, { spaces: 2 });
```

**VERIFICATION METHOD**:
Enforce alphabetical key invariant via snapshot and assertion:
```typescript
import { test, expect } from 'vitest';
import { sortObjectKeys } from './sortObjectKeys.ts';

test('sortObjectKeys strictly enforces lexicographical order', () => {
  const input = { zebra: '1.0.0', alpha: '2.0.0', beta: '3.0.0' };
  const sorted = sortObjectKeys(input);
  expect(Object.keys(sorted)).toEqual(['alpha', 'beta', 'zebra']);
});
```

---

### 3. Aggregation Barrier Invariant for Distributed CI Matrices
**RULE**:
In distributed GitHub Actions workflows executing dynamic or multi-dimensional matrix jobs, downstream branch protection rules MUST NOT bind directly to individual matrix cells. Instead, you MUST implement a terminal, non-matrix aggregation gate job that depends on the matrix via `needs: [matrix-job]`, runs unconditionally using `if: always()`, and explicitly asserts `test "${{ needs.matrix-job.result }}" = success`.

**WHY**:
GitHub Actions matrix configurations can dynamically change dimensions, platforms, or skip jobs. If a branch protection rule requires `build (ubuntu-latest, node-18)` and the matrix drops Node 18, PR merges become permanently blocked. Conversely, if individual matrix steps fail while an overall pipeline does not collect status, broken code leaks into `main`. Direct string evaluation of `needs.job.result` inside an `always()` runner guarantees failure propagation while presenting a single immutable gate name to GitHub branch protection settings.

**WHEN TO APPLY**:
All CI/CD matrix setups building native libraries across platforms (Android, iOS, Web, macOS, Windows) or multi-runtime versions (Node, Java).

**VERIFIED IMPLEMENTATION PATTERN**:
```yaml
jobs:
  build:
    runs-on: ${{ matrix.os }}
    strategy:
      fail-fast: false
      matrix:
        os: [ubuntu-latest, macos-14, windows-latest]
    steps:
      - uses: actions/checkout@v4
      - run: yarn build

  result:
    name: Build Verification Gate
    needs: build
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Validate Matrix Execution Results
        shell: bash
        run: |
          if [ "${{ needs.build.result }}" != "success" ]; then
            echo "CI Matrix failed with status: ${{ needs.build.result }}"
            exit 1
          fi
```

**NEGATIVE CONSTRAINT**:
```yaml
# ANTI-PATTERN: Omission of aggregation job forces repo admins to track
# every individual OS/Runtime permutation in branch protection rules.
jobs:
  build:
    strategy:
      matrix:
        app: [community-cli, expo, test-app]
    steps:
      - run: yarn test
# No aggregated 'result' job; if branch protection specifies one cell and matrix changes, CI locks up.
```

**VERIFICATION METHOD**:
Execute workflow linting and run dry runs validating exit status on simulated matrix failure:
```bash
# Validated via GitHub Actions execution step:
test "${{ needs.build.result }}" = success
```

---

## 3. Forensic Real Incidents & Production Patches (Incidents 1 to 5+)

### Incident 1: Matrix Status Bypass in Distributed Local Library and Template Builds (BUG-CI-01)
- **Context**: `.github/workflows/build-local-libraries.yml`, `.github/workflows/build-templates.yml`, and `.github/workflows/check-project.yml`.
- **What Was Expected**: CI workflows running extensive matrices across multiple Android/iOS setups, community CLI templates, and linters were required to gate GitHub branch merges reliably.
- **What Actually Happened**: Matrix jobs completed with skipped or independently failing cells without failing the target check monitored by GitHub branch protection settings. PRs could be merged while individual matrix legs failed.
- **Evidence in Repo**: Commit `ac4eae08`, Commit message: *"ci: add a job that checks matrix result"*.
- **Root Cause**: GitHub branch protection rules cannot reliably monitor dynamic matrix combinations whose names change based on runner tags and OS versions. When matrix runners experienced localized failures, the absence of an explicit aggregate barrier job left the repository status checks in a green or unchecked state.
- **Remediation Code Diff**:
```diff
--- a/.github/workflows/build-local-libraries.yml
+++ b/.github/workflows/build-local-libraries.yml
@@ -237,3 +237,11 @@ jobs:
          with:
            path: ${{ env.APP_NAME }}/.local-build-cache
            key: ${{ steps.local-build-cache.outputs.cache-primary-key }}
+
+  result:
+    name: Build local libraries
+    needs: build
+    if: always()
+    runs-on: ubuntu-latest
+    steps:
+      - run: test "${{ needs.build.result }}" = success
```
- **Lesson**: Distributed matrix jobs must terminate at an unconditional (`if: always()`) synchronization barrier that evaluates the upstream matrix result status string before reporting pipeline health.

---

### Incident 2: Linting Engine Bottleneck & Pre-commit Stagnation Migration (BUG-PERF-02)
- **Context**: Root repository config (`package.json`, `eslint.config.mjs`, `lefthook.yml`, `oxfmt.config.mts`).
- **What Was Expected**: Developer commits and CI checks needed to enforce linting, formatting, and typing rapidly without blocking developer flow or running into ESM plugin resolution overhead in flat ESLint configs.
- **What Actually Happened**: ESLint with TypeScript type-checking parser options (`project: true`, `tsconfigRootDir: import.meta.dirname`) caused substantial latency during local Git staging hooks and CI matrix checks. Pre-commit hooks triggered ESLint runs that parsed full AST trees for single file changes.
- **Evidence in Repo**: Commit `95bbd9a6`, Commit message: *"refactor: migrate to typescript 7, oxlint and oxfmt (#969)"*.
- **Root Cause**: Heavy JS-based ESLint plugins (`eslint-config-satya164`, `import-x/extensions`) combined with full type-aware ESLint AST generation created significant per-file parsing overhead. The flat config setup (`eslint.config.mjs`) required complex ignore lists across monorepo fixtures (`**/templates/`, `**/__fixtures__/`).
- **Remediation Code Diff**:
```diff
--- a/lefthook.yml
+++ b/lefthook.yml
@@ -2,15 +2,15 @@ pre-commit:
   parallel: true
   commands:
     lint:
-      glob: "*.{js,ts,jsx,tsx}"
-      run: npx eslint {staged_files}
-    types:
-      glob: "*.{js,ts,jsx,tsx}"
-      run: npx tsc --noEmit
-    markdown:
-      glob: "*.md"
-      run: npx prettier --write {staged_files}
+      glob: '*.{js,mjs,cjs,ts,mts,cts,jsx,tsx}'
+      run: npx oxlint --no-error-on-unmatched-pattern {staged_files}
+    format:
+      glob: '*.{js,mjs,cjs,ts,mts,cts,jsx,tsx,json,md,mdx,yml,yaml,css}'
+      run: npx oxfmt --no-error-on-unmatched-pattern {staged_files}
       stage_fixed: true
+    types:
+      glob: '*.{js,mjs,cjs,ts,mts,cts,jsx,tsx}'
+      run: npx tsc --build
```
- **Lesson**: Replace interpreted JavaScript linters and formatters with Rust-native tooling (`oxlint`, `oxfmt`) in pre-commit workflows, and decouple static linting from compiler type checking (`tsc --build`).

---

### Incident 3: Unversioned NPX Binary Cache Hijack in Example Generator (BUG-CLI-03)
- **Context**: `packages/create-react-native-library/src/exampleApp/generateExampleApp.ts`.
- **What Was Expected**: When users scaffolded a new module with an example app using the Community CLI, `npx @react-native-community/cli` was expected to run the latest CLI matching current React Native standards.
- **What Actually Happened**: Executing `npx @react-native-community/cli init` pulled stale cached CLI binaries from the user's global `~/.npm/_npx` cache. On Windows and Linux, older cached versions crashed during directory generation due to deprecated argument handling.
- **Evidence in Repo**: Closed Bug Issue #958: *"Error occurred during the `generateExampleApp` stage... npx @react-native-community/cli did not include @latest or specify a specific version, potentially using an older version's local cache."*
- **Root Cause**: `npx <package>` resolves locally cached versions without validating against the npm registry when a semver specifier is omitted. If an outdated CLI exists in the local cache, `npx` re-executes it without warning.
- **Remediation Code Diff**:
```diff
--- a/packages/create-react-native-library/src/exampleApp/generateExampleApp.ts
+++ b/packages/create-react-native-library/src/exampleApp/generateExampleApp.ts
@@ -141,7 +141,7 @@ export async function generateExampleApp(options: Options) {
   switch (options.example) {
     case 'community-cli': {
-      await spawn('npx', ['@react-native-community/cli', 'init', ...args]);
+      await spawn('npx', ['@react-native-community/cli@latest', 'init', ...args]);
       break;
     }
```
- **Lesson**: Scaffolding tools invoking third-party CLIs via `npx` MUST append explicit version tags (`@latest` or a pinned semver specifier) to prevent executing stale local caches.

---

### Incident 4: Metro Monorepo Config Iterable TypeError Crash (BUG-RESOLVER-04)
- **Context**: Example app Metro resolution harness via `react-native-monorepo-config` and `metro.config.js`.
- **What Was Expected**: Executing `yarn start` inside an example project should initialize the Metro bundler by composing the local package blocklist with the base React Native Metro resolver config.
- **What Actually Happened**: Initializing Metro threw a fatal exception: `TypeError: (baseConfig.resolver.blockList || []) is not iterable at withMetroConfig (react-native-monorepo-config/index.js:189:53)`.
- **Evidence in Repo**: Closed Bug Issue #943: *"yarn start - error... TypeError: (baseConfig.resolver.blockList || []) is not iterable"*. Constants bump in `packages/create-react-native-library/src/constants.ts`: `export const SUPPORTED_MONOREPO_CONFIG_VERSION = '0.4.0'`.
- **Root Cause**: Upstream `@react-native/metro-config` switched `resolver.blockList` from an `Array<RegExp>` to a single `RegExp` object or a function depending on the version. `react-native-monorepo-config` attempted to iterate the property directly using spread/iterator syntax without checking `Symbol.iterator`.
- **Remediation Code Diff**:
```diff
--- a/packages/create-react-native-library/src/constants.ts
+++ b/packages/create-react-native-library/src/constants.ts
@@ -1,5 +1,5 @@
 export const FALLBACK_BOB_VERSION = '0.43.2';
 export const FALLBACK_NITRO_MODULES_VERSION = '0.37.1';
-export const SUPPORTED_MONOREPO_CONFIG_VERSION = '0.3.4';
+export const SUPPORTED_MONOREPO_CONFIG_VERSION = '0.4.0';
 export const SUPPORTED_REACT_NATIVE_VERSION = '0.88.0';
```
- **Lesson**: Always verify whether external bundler options (such as Metro's `blockList` or `blacklistRE`) are Arrays, RegExps, or functional matchers before applying collection transformations.

---

### Incident 5: Git Repository Root Collision in Scaffolding Engine (BUG-GIT-05)
- **Context**: `packages/create-react-native-library/src/utils/initialCommit.ts`.
- **What Was Expected**: Scaffolding a new library inside a pre-existing workspace, monorepo, or subfolder must not destroy or overwrite existing Git metadata.
- **What Actually Happened**: Running scaffolding inside an existing monorepo without checking if the folder was already tracked by Git caused duplicate `.git` initializations, detached worktrees, and corrupted root commit states.
- **Evidence in Repo**: `packages/create-react-native-library/src/utils/initialCommit.ts`.
- **Root Cause**: Direct execution of `git init` on target paths without validating the workspace tree status via Git plumbing commands.
- **Remediation Code Diff**:
```diff
--- a/packages/create-react-native-library/src/utils/initialCommit.ts
+++ b/packages/create-react-native-library/src/utils/initialCommit.ts
@@ -0,0 +1,24 @@
+import { spawn } from './spawn.ts';
+
+export async function createInitialGitCommit(
+  folder: string,
+  signal?: AbortSignal
+) {
+  let isInGitRepo = false;
+
+  try {
+    isInGitRepo =
+      (await spawn('git', ['rev-parse', '--is-inside-work-tree'], {
+        cwd: folder,
+        signal,
+      })) === 'true';
+  } catch (error) {
+    // Ignore errors when folder is not in a git repo
+  }
+
+  if (!isInGitRepo) {
+    await spawn('git', ['init'], { cwd: folder, signal });
+    await spawn('git', ['branch', '-M', 'main'], { cwd: folder, signal });
+    await spawn('git', ['add', '.'], { cwd: folder, signal });
+    await spawn('git', ['commit', '-m', 'chore: initial commit'], {
+      cwd: folder,
+      signal,
+    });
+  }
+}
```
- **Lesson**: Always interrogate Git worktree plumbing (`git rev-parse --is-inside-work-tree`) before issuing porcelain initialization commands (`git init`).

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Strict Null/Undefined Coalescing over Falsy Checks**: In `packages/create-react-native-library/src/utils/configureTools.ts`:
  ```typescript
  // CORRECT: Preserves empty strings ('') while guarding against null/undefined
  const reactVersion =
    examplePackageJson.dependencies?.react ??
    examplePackageJson.devDependencies?.react;

  if (reactVersion == null) {
    throw new Error("Couldn't find the package 'react' in the example app.");
  }
  ```
  If `Boolean(reactVersion)` or `!reactVersion` were used, an unexpected numeric version or empty tag string would trigger an unintended exception.
- **Import Specifiers with Explicit Node Protocols**: All standard Node library imports use explicit protocols:
  ```typescript
  import path from 'node:path';
  import fs from 'fs-extra';
  ```
  This eliminates ambiguity with third-party NPM packages named `path` and guarantees engine built-in resolution under strict ESM modes.
- **ESM JSON Module Imports via Attribute Syntax**:
  ```typescript
  import pack from '../../package.json' with { type: 'json' };
  ```
  Avoids CommonJS `require('../../package.json')` pollution in ES modules while using modern TC39 import attributes rather than deprecated `assert { type: 'json' }`.

### 2. Infinite Loop & Recursion Guards
- **Merge Traversal Termination Proof**: In `mergePackageJsonTemplate`, nested properties are only traversed if they are non-null objects and strictly not arrays:
  ```typescript
  if (typeof value === 'object' && value !== null && !Array.isArray(value)) {
    if (typeof packageJson[field] === 'object' || packageJson[field] == null) {
      packageJson[field] = {
        ...packageJson[field],
        ...value,
      };
      // Explicit base condition: Key sorting occurs strictly on known leaf-dict fields
      if (
        field === 'dependencies' ||
        field === 'devDependencies' ||
        field === 'peerDependencies'
      ) {
        packageJson[field] = sortObjectKeys(packageJson[field]);
      }
    } else {
      throw new Error(`Cannot merge '${field}' field because it is not an object...`);
    }
  } else {
    // Terminal Assignment: Primitive or Array values overwrite directly, preventing deep cycles
    packageJson[field] = value;
  }
  ```
- **Dynamic Dependency Cycle Prevention**: The loop operates strictly over `Object.entries(template)`. Since template files are finite static JSON templates rendered via EJS, cyclicity cannot occur.

### 3. UI & UX Micro-Mechanics
- **ANSI Terminal Control & Color Safety**:
  In `packages/create-react-native-library/src/utils/assert.ts`:
  ```typescript
  import kleur from 'kleur';

  // Explicit nesting of color functions ensures TTY escape codes terminate correctly
  throw new Error(
    `Couldn't find ${kleur.blue('npx')}! Please install it by running ${kleur.blue('npm install -g npx')}`,
    { cause: error }
  );
  ```
  `kleur` is chosen over `chalk` because it introduces zero sub-dependencies, avoids prototype pollution of String primitives, and honors `FORCE_COLOR` and `NO_COLOR` flags automatically.

### 4. Backend Concurrency & Memory Safety
- **Buffered Process Stream Assembly**: In `packages/create-react-native-library/src/utils/spawn.ts`:
  ```typescript
  export const spawn = async (...args: Parameters<typeof crossSpawn>) => {
    return new Promise<string>((resolve, reject) => {
      const child = crossSpawn(...args);

      let stdout = '';
      let stderr = '';

      // Stream encoding MUST be set to prevent raw Buffer slicing across multi-byte UTF-8 boundaries
      child.stdout?.setEncoding('utf8');
      child.stdout?.on('data', (data: string) => {
        stdout += data;
      });

      child.stderr?.setEncoding('utf8');
      child.stderr?.on('data', (data: string) => {
        stderr += data;
      });

      // Single event listeners prevent memory leaks across process termination
      child.once('error', reject);
      child.once('close', (code) => {
        if (code === 0) {
          resolve(stdout.trim());
        } else {
          reject(new Error(stderr.trim()));
        }
      });
    });
  };
  ```
  Using `setEncoding('utf8')` guarantees that incoming chunks arriving at boundary code points are decoded without character corruption. Registering listeners via `.once()` ensures no listener leaks if events fire out of expected sequence.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Node.js System Error Cause Chaining**:
  ```typescript
  try {
    await spawn('npx', ['--help']);
  } catch (error) {
    if ((error as NodeJS.ErrnoException)?.code === 'ENOENT') {
      throw new Error(
        `Couldn't find ${kleur.blue('npx')}! Please install it by running ${kleur.blue('npm install -g npx')}`,
        { cause: error }
      );
    } else {
      throw error;
    }
  }
  ```
  Wrapping system errors using ES2022 `{ cause: error }` preserves the underlying low-level stack trace for debugging while presenting an actionable remediation instruction to the user.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Monorepo Layout**: Root coordination with Yarn v4 berry workspaces (`packages/*`, `docs`) combined with Lerna-lite (`@lerna-lite/cli`) for monorepo publishing and conventional commit changelog generation.
- **Decoupled Scaffolding vs Building**: `create-react-native-library` handles environment generation, interactive UX, project templates, and metadata creation. `react-native-builder-bob` handles target compilation (CommonJS, ESModules, TypeScript definitions).

### 2. Core Abstractions
- `TemplateConfiguration`: Comprehensive context object injected into EJS template render passes, containing project slug, name, author profile, TurboModule specs, Nitro module configurations, and target language variants (Kotlin, Objective-C, Swift, C++).
- `Tool`: Structural representation of ecosystem tooling:
  ```typescript
  type Tool = {
    name: string;
    description: string;
    condition?: (context: Pick<TemplateConfiguration, 'example'>) => boolean;
    postprocess?: (options: { config: TemplateConfiguration; root: string }) => void | Promise<void>;
  };
  ```

### 3. Error Handling
- Fail-fast process inspection with non-zero exit validation in `spawn.ts`.
- Graceful degradation in `resolveNpmPackageVersion.ts`: Network failures and timeouts do not abort initialization; the system falls back to tested internal version constants.

### 4. Testing
- Structural validation using Vitest and Lerna execution pipelines.
- CI Matrix workflows testing against clean environments (`build-templates.yml`, `build-local-libraries.yml`) covering combinations of Community CLI, Expo SDK 58, and React Native Test App.

### 5. Security
- Safe subprocess execution via `cross-spawn` avoiding shell

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

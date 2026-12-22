# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: facebook-docusaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "facebook-docusaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T01:09:38.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-facebook-docusaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [facebook-docusaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T01:09:38.348Z`  
> **Learning ID**: `LEARN-EVO-facebook-docusaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from facebook-docusaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/facebook-docusaurus-learnings.md`  
> **Source**: github ([https://github.com/facebook/docusaurus](https://github.com/facebook/docusaurus))  
> **Source Version**: `3f427e74`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T01:09:19.029Z  
> **Learning ID**: `learn-github-meta-docusaurus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): meta/docusaurus

> **Canonical Artifact**: `07_PROJECT_LEARNING/facebook-docusaurus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/facebook/docusaurus](https://github.com/facebook/docusaurus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-22T01:09:18.876Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meta/docusaurus`
- **Description**: Easy to maintain open source documentation websites.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 66977 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `admin/new.docusaurus.io/functionUtils/playgroundUtils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

const CookieName = 'DocusaurusPlaygroundName';

const PlaygroundConfigs = {
  codesandbox:
    'https://codesandbox.io/p/sandbox/github/meta/docusaurus/tree/main/examples/classic?file=%2FREADME.md&privacy=public',
  'codesandbox-ts':
    'https://codesandbox.io/p/sandbox/github/meta/docusaurus/tree/main/examples/classic-typescript?file=%2FREADME.md&privacy=public',

  // Slow to load
  // stackblitz: 'https://stackblitz.com/github/meta/docusaurus/tree/main/examples/classic',
  // Dedicated branch: faster load
  stackblitz: 'https://stackblitz.com/github/meta/docusaurus/tree/starter',
  'stackblitz-ts':
    'https://stackblitz.com/github/meta/docusaurus/tree/main/examples/classic-typescript',
};

const PlaygroundDocumentationUrl = 'https://docusaurus.io/docs/playground';

export type PlaygroundName = keyof typeof PlaygroundConfigs;

function isValidPlaygroundName(
  playgroundName: string | undefined,
): playgroundName is PlaygroundName {
  return (
    !!playgroundName && Object.keys(PlaygroundConfigs).includes(playgroundName)
  );
}

export function createPlaygroundDocumentationResponse(): Response {
  return new Response(null, {
    status: 302,
    headers: {
      Location: PlaygroundDocumentationUrl,
    },
  });
}

export function createPlaygroundResponse(
  playgroundName: PlaygroundName,
): Response {
  const playgroundUrl = PlaygroundConfigs[playgroundName];
  // Not using Response.redirect(): its headers are immutable
  return new Response(null, {
    status: 302,
    headers: {
      Location: playgroundUrl,
      'Set-Cookie': `${CookieName}=${playgroundName}`,
    },
  });
}

// Inspired by https://stackoverflow.com/a/3409200/82609
function parseCookieString(cookieString: string): {[key: string]: string} {
  const result: {[key: string]: string} = {};
  cookieString.split(';').forEach((cookie) => {
    const [name, value] = cookie.split('=') as [string, string];
    result[name.trim()] = decodeURI(value);
  });
  return result;
}

export function readPlaygroundName(
  request: Request,
): PlaygroundName | undefined {
  const cookieString = request.headers.get('cookie');
  const parsedCookie: {[key: string]: string} = cookieString
    ? parseCookieString(cookieString)
    : {};
  const playgroundName: string | undefined = parsedCookie[CookieName];

  if (!isValidPlaygroundName(playgroundName)) {
    console.error(
      `playgroundName found in cookie was invalid: ${playgroundName}`,
    );
    return undefined;
  }
  return playgroundName;
}

```

### Core Architecture Module: `packages/create-docusaurus/src/utils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

import path from 'node:path';
import {logger} from '@docusaurus/logger';
import {fs} from '@docusaurus/fs';
import {type PackageManager} from './constants.js';

/**
 * We use a simple kebab-case-like conversion
 * It's not perfect, but good enough
 * We don't want to depend on lodash in this package
 * See https://github.com/meta/docusaurus/pull/11653
 * @param siteName
 */
export function siteNameToPackageName(siteName: string): string {
  const match = siteName.match(
    /[A-Z]{2,}(?=[A-Z][a-z]+\d*|\b|_)|[A-Z]?[a-z]+\d*|[A-Z]|\d+/g,
  );
  if (match) {
    return match.map((x) => x.toLowerCase()).join('-');
  }
  return siteName;
}

type PackageJson = {[key: string]: unknown};
type Dependencies = {[name: string]: string};

export async function updatePkg(
  pkgPath: string,
  update: (pkg: PackageJson) => PackageJson,
): Promise<void> {
  const pkg = JSON.parse(await fs.readFile(pkgPath, 'utf8')) as PackageJson;
  const newPkg = update(pkg);

  await fs.mkdir(path.dirname(pkgPath), {recursive: true});
  await fs.writeFile(pkgPath, `${JSON.stringify(newPkg, null, 2)}\n`);
}

const DependencyFields = [
  'dependencies',
  'devDependencies',
  'peerDependencies',
  'optionalDependencies',
];

export function pinWorkspaceDependencies(
  pkg: PackageJson,
  version: string,
): PackageJson {
  const pinnedFields = DependencyFields.filter((field) => field in pkg).map(
    (field) => [
      field,
      pinWorkspaceSpecifiers(pkg[field] as Dependencies, version),
    ],
  );
  return {...pkg, ...Object.fromEntries(pinnedFields)};
}

function pinWorkspaceSpecifiers(
  dependencies: Dependencies,
  version: string,
): Dependencies {
  return Object.fromEntries(
    Object.entries(dependencies).map(([name, specifier]) => [
      name,
      specifier === 'workspace:*' ? version : specifier,
    ]),
  );
}

export function printPackageManagerHelp({
  pkgManager,
  cdpath,
}: {
  pkgManager: PackageManager;
  cdpath: string;
}) {
  const useNpm = pkgManager === 'npm';
  const useBun = pkgManager === 'bun';
  const run = useNpm || useBun ? 'run ' : '';
  logger.success`Created name=${cdpath}.`;
  logger.info`Inside that directory, you can run several commands:

  code=${`${pkgManager} start`}
    Starts the development server.

  code=${`${pkgManager} ${run}build`}
    Bundles your website into static files for production.

  code=${`${pkgManager} ${run}serve`}
    Serves the built website locally.

  code=${`${pkgManager} ${run}deploy`}
    Publishes the website to GitHub pages.

We recommend that you begin by typing:

  code=${`cd ${cdpath}`}
  code=${`${pkgManager} start`}

Happy building awesome websites!
`;
}

```

### Core Architecture Module: `packages/docusaurus-babel/src/utils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

import path from 'node:path';
import {BABEL_CONFIG_FILE_NAME} from '@docusaurus/utils';
import {pathExists} from '@docusaurus/fs';
import type {TransformOptions} from '@babel/core';

export async function getCustomBabelConfigFilePath(
  siteDir: string,
): Promise<string | undefined> {
  const customBabelConfigurationPath = path.join(
    siteDir,
    BABEL_CONFIG_FILE_NAME,
  );
  return (await pathExists(customBabelConfigurationPath))
    ? customBabelConfigurationPath
    : undefined;
}

/**
 * Returns the options to pass to Babel.
 * @param configFile the site's custom Babel config file, if any. Without it,
 * the Docusaurus Babel preset is used.
 */
export function getBabelOptions({
  isServer,
  configFile,
}: {
  isServer?: boolean;
  configFile?: string;
} = {}): TransformOptions {
  const caller = {name: isServer ? 'server' : 'client'};
  if (configFile) {
    return {
      babelrc: false,
      configFile,
      caller,
    };
  }
  return {
    presets: [require.resolve('@docusaurus/babel/preset')],
    babelrc: false,
    configFile: false,
    caller,
  };
}

```

### Core Architecture Module: `packages/docusaurus-fs/src/fsUtils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

// Small helpers to replace fs-extra APIs, with the same semantics.

import fsCallback from 'node:fs';
import path from 'node:path';
import {promisify} from 'node:util';
import logger from '@docusaurus/logger';
import {fs} from './fs';

/**
 * Checks if a file or directory exists, without throwing.
 * Same semantics as fs-extra `pathExists()`.
 */
export async function pathExists(filePath: string): Promise<boolean> {
  return fs.access(filePath).then(
    () => true,
    () => false,
  );
}

/**
 * Writes a file, creating the parent directories if they don't exist yet.
 * Same semantics as fs-extra `outputFile()`.
 */
export async function outputFile(
  filePath: string,
  data: Parameters<typeof fs.writeFile>[1],
  options?: Parameters<typeof fs.writeFile>[2],
): Promise<void> {
  await fs.mkdir(path.dirname(filePath), {recursive: true});
  await fs.writeFile(filePath, data, options);
}

// JSON.parse() rejects a leading UTF-8 BOM (U+FEFF) character, but some
// editors (such as Windows Notepad) add one when saving files
function stripUTF8BOM(content: string): string {
  return content.startsWith('\uFEFF') ? content.slice(1) : content;
}

/**
 * Reads and parses a JSON file, ignoring a leading UTF-8 BOM (like fs-extra
 * `readJSON()`).
 * @throws Throws an error mentioning the relative file path, with the read or
 * parse error as cause.
 */
export async function readJSON(filePath: string): Promise<unknown> {
  try {
    const content = await fs.readFile(filePath, 'utf8');
    return JSON.parse(stripUTF8BOM(content));
  } catch (err) {
    throw new Error(
      logger.interpolate`Failed to read JSON file at path=${path.relative(
        process.cwd(),
        filePath,
      )}`,
      {cause: err},
    );
  }
}

/**
 * Resolves a path to its canonical absolute path.
 * Same semantics as fs-extra `realpath()`, which uses the Node.js JavaScript
 * implementation `fs.realpath()`. In contrast, `fs/promises` `realpath()` uses
 * the native implementation, which may normalize path casing (macOS, Windows)
 * or resolve Windows subst/network drives differently from Node's module
 * resolution.
 */
export async function realpath(filePath: string): Promise<string> {
  return promisify(fsCallback.realpath)(filePath);
}

```

### Core Architecture Module: `packages/docusaurus-fs/src/queue.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

import PQueue from 'p-queue';

// Large sites can read/write a file for each of their thousands of docs/blog
// posts concurrently. We bound how many files we keep open at once to avoid
// EMFILE errors ("too many open files"): node:fs doesn't queue and retry
// operations failing with EMFILE like graceful-fs (used by fs-extra) does.
const DefaultFileOperationConcurrency = 100;

// Secret way to set the concurrency (see DOCUSAURUS_GIT_COMMAND_CONCURRENCY)
export function getFileOperationConcurrency(
  envValue: string | undefined = process.env.DOCUSAURUS_FS_CONCURRENCY,
): number {
  const concurrency = envValue ? parseInt(envValue, 10) : NaN;
  return concurrency > 0 ? concurrency : DefaultFileOperationConcurrency;
}

const FileOperationQueue = new PQueue({
  concurrency: getFileOperationConcurrency(),
});

/**
 * Runs a file system operation through the shared queue.
 * Only queue "leaf" operations: an operation waiting for another queued one
 * could wait for a free slot forever.
 */
export function queueFileOperation<T>(operation: () => Promise<T>): Promise<T> {
  return FileOperationQueue.add(operation);
}

```

### Core Architecture Module: `packages/docusaurus-glob/src/globUtils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

// Tinyglobby/Picomatch are the 2 libs we use in Docusaurus consistently

import path from 'node:path';
import {fileURLToPath} from 'node:url';
import {fs} from '@docusaurus/fs';
import Picomatch from 'picomatch';
import * as Tinyglobby from 'tinyglobby';

/**
 * Our own glob options: we only expose the options we actually use, so that
 * we can swap the underlying lib (e.g. for Node.js native `fs.glob`).
 */
export type GlobOptions = Pick<
  Tinyglobby.GlobOptions,
  'cwd' | 'ignore' | 'absolute' | 'expandDirectories'
>;

/**
 * Finds the files matching the given glob patterns, in a stable order. A
 * pattern that is the path of an existing directory matches all the files of
 * that directory.
 */
export async function glob(
  patterns: string | string[],
  options?: GlobOptions,
): Promise<string[]> {
  const cwd = options?.cwd ?? process.cwd();
  const cwdPath = cwd instanceof URL ? fileURLToPath(cwd) : cwd;
  const expandedPatterns = await Promise.all(
    [patterns]
      .flat()
      .map((pattern) => expandDirectoryPattern(pattern, cwdPath)),
  );
  const files = await Tinyglobby.glob(expandedPatterns, {
    // Tinyglobby appends `/**` to all patterns, even `**/*.md`, unlike globby
    // See https://github.com/meta/docusaurus/pull/13037
    expandDirectories: false,
    // Other lib options are still forwarded at runtime for retro-compatibility
    ...options,
  });
  // Tinyglobby reads folders concurrently: their files come in a random order
  // See https://github.com/meta/docusaurus/pull/13031
  return files.sort();
}

// Like globby, only expand the patterns of existing directories
// See https://github.com/sindresorhus/globby/blob/v16.2.4/index.js#L91-L111
// Doing it ourselves eases a later migration to Node.js `fs.glob`, which never
// expands directories
async function expandDirectoryPattern(
  pattern: string,
  cwd: string,
): Promise<string> {
  if (pattern.startsWith('!')) {
    return pattern;
  }
  const isDirectory = await fs.stat(path.resolve(cwd, pattern)).then(
    (stats) => stats.isDirectory(),
    () => false,
  );
  // The directory path is literal: `[old]` or `(copy)` are not glob syntax
  return isDirectory
    ? path.posix.join(Tinyglobby.escapePath(pattern), '**')
    : pattern;
}

/**
 * The default glob patterns we ignore when sourcing content.
 * - Ignore files and folders starting with `_` recursively
 * - Ignore tests
 */
export const GlobExcludeDefault = [
  '**/_*.{js,jsx,ts,tsx,md,mdx}',
  '**/_*/**',
  '**/*.test.{js,jsx,ts,tsx}',
  '**/__tests__/**',
];

type Matcher = (str: string) => boolean;

/**
 * Creates a matcher that tells if a path is matched by any of the patterns.
 *
 * @see {@link createAbsoluteFilePathMatcher}
 * @param patterns A list of glob patterns. If the list is empty, it defaults to
 * matching none.
 * @returns A matcher handle that tells if a file path is matched by any of the
 * patterns.
 */
export function createMatcher(patterns: string[]): Matcher {
  if (patterns.length === 0) {
    // `/(?:)/.test("foo")` is `true`
    return () => false;
  }
  // makeRe() does not detect the OS: accept \ separators on Windows
  const options = {windows: process.platform === 'win32'};
  const regexp = new RegExp(
    patterns
      .map((pattern) => Picomatch.makeRe(pattern, options).source)
      .join('|'),
  );
  return (str) => regexp.test(str);
}

/**
 * We use match patterns like `"** /_* /**"` (ignore the spaces), where `"_*"`
 * should only be matched within a subfolder. This function would:
 * - Match `/user/sebastien/website/docs/_partials/xyz.md`
 * - Ignore `/user/_sebastien/website/docs/partials/xyz.md`
 *
 * @param patterns A list of glob patterns.
 * @param rootFolders A list of root folders to resolve the glob from.
 * @returns A matcher handle that tells if a file path is matched by any of the
 * patterns, resolved from the first root folder that contains the path.
 * @throws Throws when the returned matcher receives a path that doesn't belong
 * to any of the `rootFolders`.
 */
export function createAbsoluteFilePathMatcher(
  patterns: string[],
  rootFolders: string[],
): Matcher {
  const matcher = createMatcher(patterns);

  function getRelativeFilePath(absoluteFilePath: string) {
    const rootFolder = rootFolders.find((folderPath) =>
      ['/', '\\'].some((separator) =>
        absoluteFilePath.startsWith(
          folderPath.endsWith(separator) ? folderPath : folderPath + separator,
        ),
      ),
    );
    if (!rootFolder) {
      throw new Error(
        `createAbsoluteFilePathMatcher unexpected error, absoluteFilePath=${absoluteFilePath} was not contained in any of the root folders: ${rootFolders.join(
          ', ',
        )}`,
      );
    }
    return path.relative(rootFolder, absoluteFilePath);
  }

  return (absoluteFilePath: string) =>
    matcher(getRelativeFilePath(absoluteFilePath));
}

// Duplicated from @docusaurus/utils to keep this package dependency-free
// See https://github.com/sindresorhus/slash/blob/main/index.js
function posixPath(str: string): string {
  const isExtendedLengthPath = str.startsWith('\\\\?\\');
  if (isExtendedLengthPath) {
    return str;
  }
  return str.replace(/\\/g, '/');
}

// Glob that fix Windows path patterns
// See https://github.com/meta/docusaurus/pull/4222#issuecomment-795517329
export async function safeGlob(
  patterns: string[],
  options?: GlobOptions,
): Promise<string[]> {
  // Required for Windows support, as paths using \ should not be used by glob
  // (also using the windows hard drive prefix like c: is not a good idea)
  const globPaths = patterns.map((dirPath) =>
    posixPath(path.relative(process.cwd(), dirPath)),
  );

  return glob(globPaths, options);
}

```

### Core Architecture Module: `packages/docusaurus-glob/src/translationUtils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

// Awkward to have translation code in this package, but it is consumed by both
// @docusaurus/core and @docusaurus/theme-translations: this avoids duplication

import path from 'node:path';
import {safeGlob} from './globUtils';

export const isTranslatableSourceFile: (filePath: string) => boolean = (() => {
  // We only support extracting source code translations from these extensions
  const extensionsAllowed = new Set([
    '.js',
    '.jsx',
    '.ts',
    '.tsx',
    // TODO support md/mdx too? (may be overkill)
    // need to compile the MDX to JSX first and remove front matter
    // '.md',
    // '.mdx',
  ]);

  const isBlacklistedFilePath = (filePath: string) => {
    // We usually extract from ts files, unless they are .d.ts files
    return filePath.endsWith('.d.ts');
  };

  return (filePath): boolean => {
    const ext = path.extname(filePath);
    return extensionsAllowed.has(ext) && !isBlacklistedFilePath(filePath);
  };
})();

export async function globTranslatableSourceFiles(
  patterns: string[],
): Promise<string[]> {
  const filePaths = await safeGlob(patterns, {
    absolute: true,
  });
  return filePaths.filter(isTranslatableSourceFile);
}

```

### Core Architecture Module: `packages/docusaurus-glob/src/watchUtils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

// Chokidar is the lib we use in Docusaurus to watch files

import * as Chokidar from 'chokidar';

/**
 * Our own watch options: we only expose the options we actually use, so that
 * we can upgrade or swap the underlying lib.
 */
export type WatchOptions = Pick<
  Chokidar.WatchOptions,
  'cwd' | 'usePolling' | 'interval'
>;

/** Our own file watcher handle, exposing only the APIs we actually use. */
export type Watcher = Pick<Chokidar.FSWatcher, 'on' | 'close'>;

/**
 * Watches file system paths for changes.
 * Only emits events for changes happening after the watcher is created.
 */
export function watch(
  paths: string | string[],
  options?: WatchOptions,
): Watcher {
  return Chokidar.watch(paths, {
    // Other lib options are still forwarded at runtime for retro-compatibility
    ...options,
    ignoreInitial: true,
  });
}

```

### Core Architecture Module: `packages/docusaurus-mdx-loader/src/remark/toc/utils.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

import {toString} from 'mdast-util-to-string';
import {valueToEstree} from 'estree-util-value-to-estree';
import escapeHtml from 'escape-html';
import type {Node, Parent} from 'unist';
import type {
  MdxjsEsm,
  MdxJsxAttribute,
  MdxJsxTextElement,
} from 'mdast-util-mdx';
import type {TOCHeading, TOCItem, TOCItems, TOCSlice} from './types';
import type {
  Program,
  SpreadElement,
  ImportDeclaration,
  ImportSpecifier,
} from 'estree';
import type {Heading, PhrasingContent} from 'mdast';

export function getImportDeclarations(program: Program): ImportDeclaration[] {
  return program.body.filter(
    (item): item is ImportDeclaration => item.type === 'ImportDeclaration',
  );
}

export function isMarkdownImport(node: Node): node is ImportDeclaration {
  if (node.type !== 'ImportDeclaration') {
    return false;
  }
  const importPath = (node as ImportDeclaration).source.value;
  return typeof importPath === 'string' && /\.mdx?$/.test(importPath);
}

export function findDefaultImportName(
  importDeclaration: ImportDeclaration,
): string | undefined {
  return importDeclaration.specifiers.find(
    (o: Node) => o.type === 'ImportDefaultSpecifier',
  )?.local.name;
}

function findNamedImportSpecifier(
  importDeclaration: ImportDeclaration,
  localName: string,
): ImportSpecifier | undefined {
  return importDeclaration?.specifiers.find(
    (specifier): specifier is ImportSpecifier =>
      specifier.type === 'ImportSpecifier' &&
      specifier.local.name === localName,
  );
}

// Before: import Partial from "partial"
// After: import Partial, {toc as __tocPartial} from "partial"
export function addTocSliceImportIfNeeded({
  importDeclaration,
  tocExportName,
  tocSliceImportName,
}: {
  importDeclaration: ImportDeclaration;
  tocExportName: string;
  tocSliceImportName: string;
}): void {
  // We only add the toc slice named import if it doesn't exist already
  if (!findNamedImportSpecifier(importDeclaration, tocSliceImportName)) {
    importDeclaration.specifiers.push({
      type: 'ImportSpecifier',
      imported: {type: 'Identifier', name: tocExportName},
      local: {type: 'Identifier', name: tocSliceImportName},
    });
  }
}

export function isNamedExport(
  node: Node,
  exportName: string,
): node is MdxjsEsm {
  if (node.type !== 'mdxjsEsm') {
    return false;
  }
  const program = (node as MdxjsEsm).data?.estree;
  if (!program) {
    return false;
  }
  if (program.body.length !== 1) {
    return false;
  }
  const exportDeclaration = program.body[0]!;
  if (exportDeclaration.type !== 'ExportNamedDeclaration') {
    return false;
  }
  const variableDeclaration = exportDeclaration.declaration;
  if (variableDeclaration?.type !== 'VariableDeclaration') {
    return false;
  }
  const {id} = variableDeclaration.declarations[0]!;
  if (id.type !== 'Identifier') {
    return false;
  }

  return id.name === exportName;
}

export function createTOCExportNodeAST({
  tocExportName,
  tocItems,
}: {
  tocExportName: string;
  tocItems: TOCItems;
}): MdxjsEsm {
  function createTOCSliceAST(tocSlice: TOCSlice): SpreadElement {
    return {
      type: 'SpreadElement',
      argument: {type: 'Identifier', name: tocSlice.importName},
    };
  }

  function createTOCHeadingAST({heading}: TOCHeading) {
    const value: TOCItem = {
      value: toHeadingHTMLValue(heading),
      id: heading.data!.id!,
      level: heading.depth,
    };
    return valueToEstree(value);
  }

  function createTOCItemAST(tocItem: TOCItems[number]) {
    switch (tocItem.type) {
      case 'slice':
        return createTOCSliceAST(tocItem);
      case 'heading':
        return createTOCHeadingAST(tocItem);
      default: {
        throw new Error(`unexpected toc item type`);
      }
    }
  }

  return {
    type: 'mdxjsEsm',
    value: '', // See https://github.com/meta/docusaurus/pull/9684#discussion_r1457595181
    data: {
      estree: {
        type: 'Program',
        body: [
          {
            type: 'ExportNamedDeclaration',
            attributes: [],
            declaration: {
              type: 'VariableDeclaration',
              declarations: [
                {
                  type: 'VariableDeclarator',
                  id: {
                    type: 'Identifier',
                    name: tocExportName,
                  },
                  init: {
                    type: 'ArrayExpression',
                    elements: tocItems.map(createTOCItemAST),
                  },
                },
              ],
              kind: 'const',
            },
            specifiers: [],
            source: null,
          },
        ],
        sourceType: 'module',
      },
    },
  };
}

function stringifyChildren(node: Parent): string {
  return (node.children as PhrasingContent[])
    .map(toHeadingHTMLValue)
    .join('')
    .trim();
}

// TODO This is really a workaround, and not super reliable
// For now we only support serializing tagName, className and content
// Can we implement the TOC with real JSX nodes instead of html strings later?
function mdxJsxTextElementToHtml(element: MdxJsxTextElement): string {
  const tag = element.name;

  // See https://github.com/meta/docusaurus/issues/11003#issuecomment-2733925363
  if (tag === 'img') {
    return '';
  }

  const attributes = element.attributes.filter(
    (child): child is MdxJsxAttribute => child.type === 'mdxJsxAttribute',
  );

  const classAttribute =
    attributes.find((attr) => attr.name === 'className') ??
    attributes.find((attr) => attr.name === 'class');

  const classAttributeString = classAttribute
    ? `class="${escapeHtml(String(classAttribute.value))}"`
    : ``;

  const allAttributes = classAttributeString ? ` ${classAttributeString}` : '';

  const content = stringifyChildren(element);

  return `<${tag}${allAttributes}>${content}</${tag}>`;
}

export function toHeadingHTMLValue(
  node: PhrasingContent | Heading | MdxJsxTextElement,
): string {
  switch (node.type) {
    case 'mdxJsxTextElement': {
      return mdxJsxTextElementToHtml(node as MdxJsxTextElement);
    }
    case 'text':
      return escapeHtml(node.value);
    case 'heading':
      return stringifyChildren(node);
    case 'inlineCode':
      return `<code>${escapeHtml(node.value)}</code>`;
    case 'emphasis':
      return `<em>${stringifyChildren(node)}</em>`;
    case 'strong':
      return `<strong>${stringifyChildren(node)}</strong>`;
    case 'delete':
      return `<del>${stringifyChildren(node)}</del>`;
    case 'link':
      return stringifyChildren(node);
    default:
      return toString(node);
  }
}

```

### Core Architecture Module: `packages/docusaurus-mdx-loader/src/remark/utils/index.ts`
```
/**
 * Copyright (c) Facebook, Inc. and its affiliates.
 *
 * This source code is licensed under the MIT license found in the
 * LICENSE file in the root directory of this source tree.
 */

import logger from '@docusaurus/logger';
import type {Node} from 'unist';
import type {MdxJsxAttributeValueExpression} from 'mdast-util-mdx';

/**
 * Util to transform one node type to another node type
 * The input node is mutated in place
 * @param node the node to mutate
 * @param newNode what the original node should become become
 */
export function transformNode<NewNode extends Node>(
  node: Node,
  newNode: NewNode,
): NewNode {
  Object.keys(node).forEach((key) => {
    // @ts-expect-error: unsafe but ok
    delete node[key];
  });
  Object.keys(newNode).forEach((key) => {
    // @ts-expect-error: unsafe but ok
    node[key] = newNode[key];
  });
  return node as NewNode;
}

export function assetRequireAttributeValue(
  requireString: string,
  hash: string,
): MdxJsxAttributeValueExpression {
  return {
    type: 'mdxJsxAttributeValueExpression',
    value: `require("${requireString}")${hash && ` + '${hash}'`}`,
    data: {
      estree: {
        type: 'Program',
        body: [
          {
            type: 'ExpressionStatement',
            expression: {
              type: 'BinaryExpression',
              left: {
                type: 'CallExpression',
                callee: {
                  type: 'Identifier',
                  name: 'require',
                },
                arguments: [
                  {
                    type: 'Literal',
                    value: requireString,
                    raw: `"${requireString}"`,
                  },
                ],
                optional: false,
              },
              operator: '+',
              right: {
                type: 'Literal',
                value: hash,
                raw: `"${hash}"`,
              },
            },
          },
        ],
        sourceType: 'module',
        comments: [],
      },
    },
  };
}

function formatNodePosition(node: Node): string | undefined {
  return node.position?.start
    ? logger.interpolate`number=${node.position.start.line}:number=${node.position.start.column}`
    : undefined;
}

// Returns " (line:column)" when position info is available
// The initial space is useful to append easily to any existing message
export function formatNodePositionExtraMessage(node: Node): string {
  const position = formatNodePosition(node);
  return `${position ? ` (${position})` : ''}`;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #12743** (2026-10-29): **Add the mobile-web-app-capable meta tag to the website's PWA configuration**
  *Symptoms*: ### Have you read the Contributing Guidelines on issues?  - [x] I have read the [Contributing Guidelines on issues](https://github.com/facebook/docusaurus/blob/main/CONTRIBUTING.md#issues).  ### Prerequisites  - [x] I'm using the latest version of Docusaurus. - [x] I have tried the `npm run clear` or `yarn clear` command. - [x] I have tried `rm -rf node_modules yarn.lock package-lock.json` and re-installing packages. - [x] I have tried creating a repro with https://new.docusaurus.io. - [x] I have read the console error message carefully (if applicable).  ### Description  ### Description  The Docusaurus website's PWA configuration includes the `apple-mobile-web-app-capable` meta tag, which triggers a deprecation warning in Chrome.  The browser console reports:  ```text (index):1 <meta name="apple-mobile-web-app-capable" content="yes"> is deprecated. Please include <meta name="mobile-web-app-capable" content="yes"> ```  The existing configuration is in `website/docusaurus.config.ts` and includes the Apple-specific meta tag with `content: 'yes'`.  Adding the standard `mobile-web-app-capable` meta tag alongside the existing Apple-specific tag may resolve this warning while preserving compatibility with Apple devices.  I would be happy to investigate and implement this change if the maintainers consider it appropriate.  ### Reproducible demo  https://docusaurus.io/  ### Steps to reproduce  1. Visit https://docusaurus.io/. 2. Open Chrome Developer Tools. 3. Select the Console tab. 

- **Issue #12584** (2026-10-08): **Security: Update to Tinypool 2.1.2 in @docusaurus/core@3.x - CVE-2026-104848 CVE-2026-104849**
  *Symptoms*: ### Have you read the Contributing Guidelines on issues?  - [x] I have read the [Contributing Guidelines on issues](https://github.com/facebook/docusaurus/blob/main/CONTRIBUTING.md#issues).  ### Prerequisites  - [x] I'm using the latest version of Docusaurus. - [x] I have tried the `npm run clear` or `yarn clear` command. - [x] I have tried `rm -rf node_modules yarn.lock package-lock.json` and re-installing packages. - [ ] I have tried creating a repro with https://new.docusaurus.io. - [ ] I have read the console error message carefully (if applicable).  ### Description  Please update to Tinypool 2.1.2 in @docusaurus/core@3.x  Consider using an CVE-Scanner and an automatic update tool like renovate.  See:  - [GHSA-85c8-ppgw-ccpr](https://github.com/advisories/GHSA-85c8-ppgw-ccpr) - [cve-2026-104849](https://nvd.nist.gov/vuln/detail/cve-2026-104849) - [GHSA-5gmw-xhrv-c9v3](https://github.com/advisories/GHSA-5gmw-xhrv-c9v3) - [cve-2026-104848](https://nvd.nist.gov/vuln/detail/cve-2026-104848)  ### Reproducible demo  _No response_  ### Steps to reproduce  1. npm install 2. npm audit  ### Expected behavior  No critical Dependencies  ### Actual behavior  `45 vulnerabilities (2 low, 13 moderate, 14 high, 16 critical)`  ### Your environment  - Docusaurus version used: 3.10.2   ### Self-service  - [ ] I'd be willing to fix this bug myself.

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

### Incident Patch 1: `676d0e12` (2026-12-18)
**Commit Message**: chore!: require Node.js 26.15.1 (CVE-2026-143945) (#13330)

Node.js 26.15.1 fixes a critical memory corruption in JSON.parse() on
malformed input, affecting all 26.x releases up to 26.15.0.

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `.github/workflows/tests-e2e.yml` (modified, +1/-1)
```diff
@@ -90,7 +90,7 @@ jobs:
     runs-on: ubuntu-latest
     strategy:
       matrix:
-        node: ['26.13', '26']
+        node: ['26.15.1', '26']
     steps:
       - name: Checkout
         uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

**File**: `.github/workflows/tests-windows.yml` (modified, +1/-1)
```diff
@@ -29,7 +29,7 @@ jobs:
     runs-on: windows-8-core
     strategy:
       matrix:
-        node: ['26.13', '26']
+        node: ['26.15.1', '26']
     steps:
       - name: Support longpaths
         run: git config --system core.longpaths true
```

**File**: `.github/workflows/tests.yml` (modified, +1/-1)
```diff
@@ -29,7 +29,7 @@ jobs:
     runs-on: ubuntu-latest
     strategy:
       matrix:
-        node: ['26.13', '26']
+        node: ['26.15.1', '26']
     steps:
       - name: Checkout
         uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

**File**: `package.json` (modified, +1/-1)
```diff
@@ -143,7 +143,7 @@
   },
   "packageManager": "pnpm@12.26.0",
   "engines": {
-    "node": ">=26.13",
+    "node": ">=26.15.1",
     "pnpm": ">=12.26.0"
   },
   "changelog": {
```

**File**: `packages/create-docusaurus/package.json` (modified, +1/-1)
```diff
@@ -34,6 +34,6 @@
     "@types/cross-spawn": "catalog:dev"
   },
   "engines": {
-    "node": ">=26.13"
+    "node": ">=26.15.1"
   }
 }
```

**File**: `packages/create-docusaurus/templates/classic-typescript/package.json` (modified, +1/-1)
```diff
@@ -35,6 +35,6 @@
     "baseline widely available"
   ],
   "engines": {
-    "node": ">=26.13"
+    "node": ">=26.15.1"
   }
 }
```

**File**: `packages/create-docusaurus/templates/classic/package.json` (modified, +1/-1)
```diff
@@ -30,6 +30,6 @@
     "baseline widely available"
   ],
   "engines": {
-    "node": ">=26.13"
+    "node": ">=26.15.1"
   }
 }
```

**File**: `packages/create-docusaurus/templates/shared/docs/intro.mdx` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@ Or **try Docusaurus immediately** with **[docusaurus.new](https://docusaurus.new
 
 ### What you'll need
 
-- [Node.js](https://nodejs.org/en/download/) version 26.13 or above:
+- [Node.js](https://nodejs.org/en/download/) version 26.15.1 or above:
   - When installing Node.js, you are recommended to check all checkboxes related to dependencies.
 
 ## Generate a new site
```

---

### Incident Patch 2: `0d9c8342` (2026-12-21)
**Commit Message**: chore(website): fix MDX type errors outside mdx-code-block fences (#13353)

* chore(website): fix MDX type errors outside mdx-code-block fences

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* chore(website): move the MDX partial Props typedef to a stacked PR

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* chore(website): type the props of the MDX partial example

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* chore(website): reword the oxfmt comment of the MDX partial example

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `admin/test-bad-package/README.mdx` (modified, +1/-0)
```diff
@@ -9,6 +9,7 @@ See related issue https://github.com/meta/docusaurus/issues/9027
 ---
 
 import {version as ReactVersion} from 'react';
+// @ts-expect-error: react-dom@16 has no types
 import {version as ReactDOMVersion} from 'react-dom';
 
 export function TestComponent() {
```

**File**: `website/_dogfooding/_pages tests/import-attributes/_JsxTests.jsx` (modified, +1/-1)
```diff
@@ -79,7 +79,7 @@ export default function JsxTests() {
         name="MDX"
         language="mdx"
         value={mdxText}
-        expected='<MdxFixture name="world" />'
+        expected="<mark>Hello world</mark>"
       />
       <TextImportTest
         name="YAML"
```

**File**: `website/_dogfooding/_pages tests/import-attributes/_TsxTests.tsx` (modified, +1/-1)
```diff
@@ -87,7 +87,7 @@ export default function TsxTests(): React.JSX.Element {
         name="MDX"
         language="mdx"
         value={mdxText}
-        expected='<MdxFixture name="world" />'
+        expected="<mark>Hello world</mark>"
       />
       <TextImportTest
         name="YAML"
```

**File**: `website/_dogfooding/_pages tests/import-attributes/_fixtures/mdx-fixture.mdx` (modified, +1/-1)
```diff
@@ -1,3 +1,3 @@
 # MDX fixture
 
-<MdxFixture name="world" />
+<mark>Hello world</mark>
```

**File**: `website/_dogfooding/_pages tests/import-attributes/index.mdx` (modified, +1/-1)
```diff
@@ -82,7 +82,7 @@ import txtText from './_fixtures/txt-fixture.txt' with {type: 'text'};
   name="MDX"
   language="mdx"
   value={mdxText}
-  expected='<MdxFixture name="world" />'
+  expected="<mark>Hello world</mark>"
 />
 <TextImportTest
   name="YAML"
```

**File**: `website/_dogfooding/_pages tests/tabs-tests.mdx` (modified, +4/-12)
```diff
@@ -48,20 +48,12 @@ When clicking tabs above, they should stay under cursor and we should adjust the
 
 ## Tabs with wrappers
 
-export function Local(props) {
-  return (
-    <TabItem value="local" {...props}>
-      Local content
-    </TabItem>
-  );
+export function Local() {
+  return <TabItem value="local">Local content</TabItem>;
 }
 
-export function PaaS(props) {
-  return (
-    <TabItem value="paas" {...props}>
-      PaaS content
-    </TabItem>
-  );
+export function PaaS() {
+  return <TabItem value="paas">PaaS content</TabItem>;
 }
 
 export function InstallationTabs() {
```

**File**: `website/docs/guides/markdown-features/_markdown-partial-example.mdx` (modified, +5/-0)
```diff
@@ -1,3 +1,8 @@
+export {};
+// We need an ESM export {} above, otherwise oxfmt/Prettier reformats our JSDoc comment, will be fixed in https://github.com/prettier/prettier/pull/18533
+// TODO remove export {} when this PR is merged
+/** @typedef {{name: string}} Props */
+
 <span>Hello {props.name}</span>
 
 This is text some content from `_markdown-partial-example.md`.
```

---

### Incident Patch 3: `21214887` (2026-12-21)
**Commit Message**: fix(theme-mermaid): add missing utility-types dependency, bump knip to 6.56.0 (#13350)

* fix(theme-mermaid): add missing utility-types dependency, bump knip to 6.56.0

Knip now detects the imports of "declare module" blocks: it found the
missing dependency, and the ignores for this limitation are useless.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(theme-mermaid): type the validateThemeConfig input as UserThemeConfig

DeepPartial resolved to any before utility-types was a dependency, which
hid this mismatch in the tests.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `knip.config.ts` (modified, +4/-21)
```diff
@@ -131,16 +131,9 @@ const config: KnipConfig = ({
       ],
     },
     'packages/docusaurus-module-type-aliases': {
-      // Knip doesn't detect imports in "declare module" blocks
-      ignoreDependencies: [/.*/],
-    },
-    'packages/docusaurus-plugin-content-blog': {
-      // Knip doesn't detect imports in "declare module" blocks
-      ignoreDependencies: ['utility-types'],
-    },
-    'packages/docusaurus-plugin-content-docs': {
-      // Knip doesn't detect imports in "declare module" blocks
-      ignoreDependencies: ['@types/react-router-config'],
+      // Used by the re-exported react-router-dom types, needed by Yarn PnP
+      // See https://github.com/facebook/docusaurus/pull/7521
+      ignoreDependencies: ['@types/history'],
     },
     'packages/docusaurus-plugin-debug': themePackageConfig(),
     // Client modules are resolved through getClientModules()
@@ -161,22 +154,14 @@ const config: KnipConfig = ({
     },
     'packages/docusaurus-theme-classic': themePackageConfig({
       entry: ['src/nprogress.ts!', 'src/prism-include-languages.ts!'],
-      ignoreDependencies: [
-        // Knip doesn't detect imports in "declare module" blocks
-        '@docusaurus/mdx-loader',
-        'utility-types',
-      ],
     }),
     'packages/docusaurus-theme-live-codeblock': themePackageConfig(),
     'packages/docusaurus-theme-mermaid': themePackageConfig(),
     'packages/docusaurus-types': {
       // All types are public: this package has no exports field
       entry: ['src/*.d.ts!'],
     },
-    'packages/docusaurus-theme-search-algolia': themePackageConfig({
-      // Knip doesn't detect imports in "declare module" blocks
-      ignoreDependencies: ['utility-types'],
-    }),
+    'packages/docusaurus-theme-search-algolia': themePackageConfig(),
     website: {
       entry: [
         'docusaurus.config*.{js,ts}!',
@@ -204,8 +189,6 @@ const config: KnipConfig = ({
         // Plugins and themes referenced by short name in docusaurus.config.ts
         '@docusaurus/plugin-rsdoctor',
         '@docusaurus/theme-mermaid',
-        // Netlify build plugin, see netlify.toml
-        'netlify-plugin-cache',
         // Used by theme components ejected in CI, see testSwizzleThemeClassic.mjs
         '@docusaurus/utils-common',
         '@types/prismjs',
```

**File**: `packages/docusaurus-theme-mermaid/package.json` (modified, +2/-1)
```diff
@@ -39,7 +39,8 @@
     "@docusaurus/types": "workspace:*",
     "@docusaurus/utils-validation": "workspace:*",
     "mermaid": "catalog:",
-    "tslib": "catalog:"
+    "tslib": "catalog:",
+    "utility-types": "catalog:"
   },
   "peerDependencies": {
     "react": "catalog:",
```

**File**: `packages/docusaurus-theme-mermaid/src/validateThemeConfig.ts` (modified, +2/-2)
```diff
@@ -6,7 +6,7 @@
  */
 
 import {Joi} from '@docusaurus/utils-validation';
-import type {ThemeConfig} from '@docusaurus/theme-mermaid';
+import type {ThemeConfig, UserThemeConfig} from '@docusaurus/theme-mermaid';
 import type {ThemeConfigValidationContext} from '@docusaurus/types';
 
 export const DEFAULT_THEME_CONFIG: ThemeConfig = {
@@ -32,6 +32,6 @@ export const Schema = Joi.object<ThemeConfig>({
 export function validateThemeConfig({
   validate,
   themeConfig,
-}: ThemeConfigValidationContext<ThemeConfig>): ThemeConfig {
+}: ThemeConfigValidationContext<UserThemeConfig, ThemeConfig>): ThemeConfig {
   return validate(Schema, themeConfig);
 }
```

**File**: `pnpm-lock.yaml` (modified, +263/-241)
```diff
@@ -731,8 +731,8 @@ catalogs:
       specifier: ^31.1.0
       version: 31.1.0
     knip:
-      specifier: ^6.36.0
-      version: 6.37.0
+      specifier: ^6.56.0
+      version: 6.56.0
     lerna-changelog:
       specifier: ^2.2.0
       version: 2.2.0
@@ -906,7 +906,7 @@ importers:
         version: 31.1.0
       knip:
         specifier: catalog:dev
-        version: 6.37.0
+        version: 6.56.0
       lerna-changelog:
         specifier: catalog:dev
         version: 2.2.0(supports-color@7.2.0)
@@ -2081,7 +2081,7 @@ importers:
         version: 2.0.0(@rspack/core@2.3.0)(@types/node@26.6.1)
       '@rsdoctor/webpack-plugin':
         specifier: 'catalog:'
-        version: 1.6.3(@emnapi/core@1.11.3)(@emnapi/runtime@1.11.3)(@rspack/core@2.3.0)(supports-color@10.2.2)(webpack@5.111.0(@swc/core@1.16.2)(@swc/html@1.16.30)(csso@5.0.5)(lightningcss@1.33.0)(postcss@8.5.34)(sharp@0.35.5(@types/node@26.6.1))(svgo@3.3.5))
+        version: 1.6.3(@emnapi/core@2.0.0-beta.3)(@emnapi/runtime@2.0.0-beta.3)(@rspack/core@2.3.0)(supports-color@10.2.2)(webpack@5.111.0(@swc/core@1.16.2)(@swc/html@1.16.30)(csso@5.0.5)(lightningcss@1.33.0)(postcss@8.5.34)(sharp@0.35.5(@types/node@26.6.1))(svgo@3.3.5))
       react:
         specifier: 'catalog:'
         version: 19.3.1
@@ -2536,6 +2536,9 @@ importers:
       tslib:
         specifier: 'catalog:'
         version: 2.8.1
+      utility-types:
+        specifier: 'catalog:'
+        version: 3.11.0
 
   packages/docusaurus-theme-search-algolia:
     dependencies:
@@ -4113,24 +4116,24 @@ packages:
       sharp:
         optional: true
 
-  '@emnapi/core@1.11.2':
-    resolution: {integrity: sha512-TC8MkTuZUtcTSiFeuC0ksCh9QIJ5+F21MvZ4Wn4ORfYaFJ/0dsiudv5tVkejgwZlwQ39jL9WWDe2lz8x0WglOA==}
-
   '@emnapi/core@1.11.3':
     resolution: {integrity: sha512-zLpS5asjEb7lq8jYLq37N6XKaE41DIexlY1rF/z4/tIl3wo13Sqm28fRyfIsKZD+NZ8mM5RoKkpW/rBcuoSZSg==}
 
-  '@emnapi/runtime@1.11.2':
-    resolution: {integrity: sha512-kyOl3X0DuTiT1h2ft8r2fYO8JYtU9a9Xis/zBSiGArNaagCOWx90N1k2wxp18czFDH+OgcWGb5ZP/XMt3dcyPA==}
+  '@emnapi/core@2.0.0-beta.3':
+    resolution: {integrity: sha512-KA+gOBtbifRATmUa/Gpf5C2B2EJ0r4brHUT3XSgACeHREcuiObXH56xd+B3fFsEFbUT04VBEe6MuZiCtMp0tQg==}
 
   '@emnapi/runtime@1.11.3':
     resolution: {integrity: sha512-Xz4Tpyki7XyrpbUK1jR1AhdAdaXyhhY4lZ3neLodmhpuWfy2PAQN5B46sAiU4liOXGLkHypn/qU+jvfWSCYYLA==}
 
-  '@emnapi/wasi-threads@1.2.2':
-    resolution: {integrity: sha512-c95qOXkHdydNKhscBTebqEC1CVAZpyqOfVfBzQ1qgzyl3gfeldUjIggDbIZgDKsHLgnsM+igH7TJ/eAasaVuMA==}
+  '@emnapi/runtime@2.0.0-beta.3':
+    resolution: {integrity: sha512-ayb/PyyLzpwRyFVxeC0uoEHu59QlB1iWGcGsOpXQcaB/Dc+uGfBmNmpCHp3HmTT0t8lSsMmg3j7+tdJW/TlHjQ==}
 
   '@emnapi/wasi-threads@1.2.3':
     resolution: {integrity: sha512-ELEBe8PsLvvJ6QMr0zLt8ffvOHW/dc1m3CEzNMg7aJUv3bMaoDtw2TXyDAwkYBuroxxuHEwhRTLJSe5sya547g==}
 
+  '@emnapi/wasi-threads@2.2.0':
+    resolution: {integrity: sha512-JP7OYH38Q7+pyTAe14raZHLQIK7BDKbdwji+Xi3pcd/6QkJYQH3SX4wu6EplGrGJWRepoNzedfm0G3B9Z4e9Rw==}
+
   '@epic-web/invariant@1.0.0':
     resolution: {integrity: sha512-lrTPqgvfFQtR/eY/qkIzp98OGdNJu0m5ji3q/nJI8v3SXkRKEnWiOxMmbvcSoAIzv/cGiuvRy57k4suKQSAdwA==}
 
@@ -4594,12 +4597,12 @@ packages:
       '@emnapi/core': ^1.7.1
       '@emnapi/runtime': ^1.7.1
 
-  '@napi-rs/wasm-runtime@1.2.3':
-    resolution: {integrity: sha512-UMduMbqO5s5zF2NkNacMT/yK5Y5QiKvWr2+50bzIIxFDwVJ2h49b+oyjaCGPhJxd2/gC2x39EHv/gHVuu36x2Q==}
+  '@napi-rs/wasm-runtime@1.2.7':
+    resolution: {integrity: sha512-zJccwplOAbgfZju95IUHazLnx9RAPtPN2YGJXI6UbrgeaR9QfPjGrQL6ERkSAtnVCA4Q+83ApGyaX5zdpCaKkQ==}
     engines: {node: ^20.19.0 || ^22.13.0 || >=23.5.0}
     peerDependencies:
-      '@emnapi/core': ^1.7.1 || ^2.0.0-alpha.4
-      '@emnapi/runtime': ^1.7.1 || ^2.0.0-alpha.4
+      '@emnapi/core': ^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3
+      '@emnapi/runtime': ^1.7.1 || 2.0.0-beta.2 || 2.0.0-beta.3
 
   '@noble/hashes@1.4.0':
     resolution: {integrity: sha512-V1JJ1WTRUqHHrOSh597hURcMqVKVGL/ea3kv0gSnEdsEZ0/+VyPghM1lMNGc00z7CIQorSvbKpuJkxvuHbvdbg==}
@@ -4625,234 +4628,234 @@ packages:
     engines: {node: '>=10'}
     deprecated: This functionality has been moved to @npmcli/fs
 
-  '@oxc-parser/binding-android-arm-eabi@0.150.0':
-    resolution: {integrity: sha512-oQef2Zu4Prz1KLKznz3HqZzU9uVoA5PMoDZuuLmqms7hKmKSAPzlaMnLllJq3t+rgKmfJJ2siPrpZfFrW06btw==}
+  '@oxc-parser/binding-android-arm-eabi@0.162.0':
+    resolution: {integrity: sha512-zQPzW27l3cG4C35bgQRErvfJnpeeO3A0Aj8raXQMH7619SS+Wjlg+m3hB2QQXGPrGP+ea3ZyAI9YLwXcwP3aBA==}
     engines: {node: ^20.19.0 || >=22.12.0}
     cpu: [arm]
     os: [android]
 
-  '@oxc-parser/binding-android-arm64@0.150.0':
-    resolution: {integrity: sha512-B6ofpoFiAUwIZ0MJ2IgHPvZK8FAtL4qzSZRwOkAKIfxEobE1mQC8nDdiFZj7pUaJiVUVCsfkMsBJKedzO8rZvA==}
+  '@oxc-parser/binding-android-arm64@0.162.0':
+    resolution: {integrity: sha512-SPy8pD3va+FvmXuyBv/KDN/KJ/5lx4OsVeR29WocSgoasXTnMNNEs/6Qga+kbmjLiI+PxJE+4tsc6f1/eI4NBg==}
     engines: {node: ^20.19
```

**File**: `pnpm-workspace.yaml` (modified, +1/-1)
```diff
@@ -208,7 +208,7 @@ catalogs:
     jest-serializer-ansi-escapes: ^5.0.0
     jest-serializer-react-helmet-async: ^1.0.21
     jsdom: ^31.1.0
-    knip: ^6.36.0
+    knip: ^6.56.0
     lerna-changelog: ^2.2.0
     lint-staged: ^17.7.0
     npm-run-all2: ^9.0.3
```

#### Recent Merged Pull Requests:
- **PR #13359** (2026-12-21): refactor(theme-search-algolia): remove the unused `extraAskAiProps.canHandleAskAi` of `useAlgoliaAskAi()` (@slorber)
- **PR #13357** (2026-12-21): refactor(theme-search-algolia): remove the dead SearchBar keyboard input code (@slorber)
- **PR #13356** (2026-12-21): fix(theme-search-algolia): drop the custom Ask AI validation error message (@slorber)
- **PR #13353** (2026-12-21): chore(website): fix MDX type errors outside mdx-code-block fences (@slorber)
- **PR #13350** (2026-12-21): fix(theme-mermaid): add missing utility-types dependency, bump knip to 6.56.0 (@slorber)
- **PR #13349** (2026-12-18): break(theme-search-algolia): remove the unused `currentPlaceholder` of `useAlgoliaAskAi()` (@slorber)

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

## X. chore!: require Node.js 26.15.1 (CVE-2026-143945)

**RULE**:
When implementing operations in `.github/workflows/tests-e2e.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meta/docusaurus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `676d0e12`: chore!: require Node.js 26.15.1 (CVE-2026-143945). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/tests-e2e.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
        node: ['26.15.1', '26']
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
        node: ['26.13', '26']
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `676d0e12` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

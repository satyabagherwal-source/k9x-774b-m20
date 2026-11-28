# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: facebook-docusaurus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "facebook-docusaurus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-28T18:27:43.849Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-facebook-docusaurus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [facebook-docusaurus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-28T18:27:43.849Z`  
> **Learning ID**: `LEARN-EVO-facebook-docusaurus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from facebook-docusaurus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/facebook-docusaurus-learnings.md`  
> **Source**: github ([https://github.com/facebook/docusaurus](https://github.com/facebook/docusaurus))  
> **Source Version**: `f42dfa23`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-28T18:27:34.047Z  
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
> **Harvest Timestamp**: 2026-11-28T18:27:34.042Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meta/docusaurus`
- **Description**: Easy to maintain open source documentation websites.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 66820 stars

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

export async function updatePkg(
  pkgPath: string,
  obj: {[key: string]: unknown},
): Promise<void> {
  const pkg = JSON.parse(await fs.readFile(pkgPath, 'utf8')) as {
    [key: string]: unknown;
  };
  const newPkg = Object.assign(pkg, obj);

  await fs.mkdir(path.dirname(pkgPath), {recursive: true});
  await fs.writeFile(pkgPath, `${JSON.stringify(newPkg, null, 2)}\n`);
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

### Incident Patch 1: `85dca001` (2026-11-26)
**Commit Message**: fix(types): use a semver range for the @types/react dependency (#13119)

@docusaurus/types, @docusaurus/theme-common and @docusaurus/module-type-aliases
pinned @types/react to exactly 19.3.0. Since @types/react 19.3.1 was released,
new TypeScript sites install a second copy, and tsc fails on the SVG imports of
the classic-typescript template: two copies of @types/react are never
compatible (unique symbol declarations).

Use the catalog range (^19.3.0) so that package managers dedupe it with the
site's @types/react, and remove the Syncpack exception for the exact version.

Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `.syncpackrc.ts` (modified, +0/-11)
```diff
@@ -43,17 +43,6 @@ export default {
       specifierTypes: ['alias'],
     },
 
-    {
-      label: 'Ignore the exact @types/react version in type-alias packages',
-      packages: [
-        '@docusaurus/module-type-aliases',
-        '@docusaurus/theme-common',
-        '@docusaurus/types',
-      ],
-      dependencies: ['@types/react'],
-      isIgnored: true,
-    },
-
     {
       label: 'Ignore broad ESLint peerDep range in ESLint plugin',
       packages: ['@docusaurus/eslint-plugin'],
```

**File**: `packages/docusaurus-module-type-aliases/package.json` (modified, +1/-1)
```diff
@@ -14,7 +14,7 @@
   "dependencies": {
     "@docusaurus/types": "workspace:*",
     "@types/history": "catalog:",
-    "@types/react": "19.3.0",
+    "@types/react": "catalog:",
     "@types/react-dom": "catalog:",
     "@types/react-router-config": "catalog:",
     "@types/react-router-dom": "catalog:",
```

**File**: `packages/docusaurus-theme-common/package.json` (modified, +1/-1)
```diff
@@ -35,7 +35,7 @@
     "@docusaurus/utils": "workspace:*",
     "@docusaurus/utils-common": "workspace:*",
     "@types/history": "catalog:",
-    "@types/react": "19.3.0",
+    "@types/react": "catalog:",
     "@types/react-router-config": "catalog:",
     "clsx": "catalog:",
     "parse-numeric-range": "catalog:",
```

**File**: `packages/docusaurus-types/package.json` (modified, +1/-1)
```diff
@@ -16,7 +16,7 @@
     "@mdx-js/mdx": "catalog:",
     "@types/history": "catalog:",
     "@types/mdast": "catalog:",
-    "@types/react": "19.3.0",
+    "@types/react": "catalog:",
     "commander": "catalog:",
     "joi": "catalog:",
     "mdast-util-directive": "catalog:",
```

**File**: `pnpm-lock.yaml` (modified, +3/-3)
```diff
@@ -1560,7 +1560,7 @@ importers:
         specifier: 'catalog:'
         version: 4.7.11
       '@types/react':
-        specifier: 19.3.0
+        specifier: 'catalog:'
         version: 19.3.0
       '@types/react-dom':
         specifier: 'catalog:'
@@ -2407,7 +2407,7 @@ importers:
         specifier: 'catalog:'
         version: 4.7.11
       '@types/react':
-        specifier: 19.3.0
+        specifier: 'catalog:'
         version: 19.3.0
       '@types/react-router-config':
         specifier: 'catalog:'
@@ -2636,7 +2636,7 @@ importers:
         specifier: 'catalog:'
         version: 4.0.4
       '@types/react':
-        specifier: 19.3.0
+        specifier: 'catalog:'
         version: 19.3.0
       commander:
         specifier: 'catalog:'
```

---

### Incident Patch 2: `f42dfa23` (2026-11-27)
**Commit Message**: break(search): upgrade Algolia DocSearch packages, require DocSearch 4.6+, drop v3 support (#11917)

* do cleanup of v3 retrocompatibility code

* remove unused translation key

* fix DocSearchTranslations so that it becomes exhaustive

* keep DocSearch v4 labels, remove remaining v3 workarounds

- restore the "Powered by" and no-results labels still used by DocSearch 4.7
- remove the v3 type workarounds in SearchBar and useAlgoliaAskAi
- remove the unused placeholder key from the az/mk locales

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

* remove the website DocSearch version check and its unused deps

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `packages/docusaurus-theme-search-algolia/src/client/useAlgoliaAskAi.ts` (modified, +3/-8)
```diff
@@ -6,7 +6,6 @@
  */
 
 import {useCallback, useMemo, useState} from 'react';
-import {version as docsearchVersion} from '@docsearch/react/version';
 import translations from '@theme/SearchTranslations';
 import {useAlgoliaContextualFacetFiltersIfEnabled} from './useAlgoliaContextualFacetFilters';
 import {mergeFacetFilters} from './utils';
@@ -18,7 +17,6 @@ import type {
 import type {FacetFilters} from 'algoliasearch/lite';
 
 // The minimal props the hook needs from DocSearch v4 props
-// TODO Docusaurus v4: cleanup after we drop support for DocSearch v3
 interface DocSearchV4PropsLite {
   indexName: string;
   apiKey: string;
@@ -29,8 +27,6 @@ interface DocSearchV4PropsLite {
   askAi?: AskAiConfig;
 }
 
-const isV4 = docsearchVersion.startsWith('4.');
-
 type UseAskAiResult = {
   canHandleAskAi: boolean;
   isAskAiActive: boolean;
@@ -81,10 +77,9 @@ export function useAlgoliaAskAi(props: DocSearchV4PropsLite): UseAskAiResult {
 
   const canHandleAskAi = Boolean(askAi);
 
-  const currentPlaceholder =
-    isAskAiActive && isV4
-      ? translations.modal?.searchBox?.placeholderTextAskAi
-      : translations.modal?.searchBox?.placeholderText || props?.placeholder;
+  const currentPlaceholder = isAskAiActive
+    ? translations.modal?.searchBox?.placeholderTextAskAi
+    : translations.modal?.searchBox?.placeholderText || props?.placeholder;
 
   const onAskAiToggle = useCallback((askAiToggle: boolean) => {
     setIsAskAiActive(askAiToggle);
```

**File**: `packages/docusaurus-theme-search-algolia/src/docSearchVersion.ts` (removed, +0/-12)
```diff
@@ -1,12 +0,0 @@
-/**
- * Copyright (c) Facebook, Inc. and its affiliates.
- *
- * This source code is licensed under the MIT license found in the
- * LICENSE file in the root directory of this source tree.
- */
-
-import {version as docSearchVersion} from '@docsearch/react';
-
-// TODO Docusaurus v4: upgrade to DocSearch v4
-//  drop v3 compat, remove this file?
-export const docSearchV3: boolean = docSearchVersion.startsWith('3.');
```

**File**: `packages/docusaurus-theme-search-algolia/src/index.ts` (modified, +0/-21)
```diff
@@ -12,7 +12,6 @@ import {
   createOpenSearchHeadTags,
   shouldCreateOpenSearchFile,
 } from './opensearch';
-import {docSearchV3} from './docSearchVersion';
 
 import type {LoadContext, Plugin} from '@docusaurus/types';
 import type {ThemeConfig} from '@docusaurus/theme-search-algolia';
@@ -66,26 +65,6 @@ export default function themeSearchAlgolia(context: LoadContext): Plugin<void> {
       }
       return {};
     },
-
-    configureWebpack() {
-      // TODO Docusaurus v4: remove after dropping DocSearch v3 support
-      if (docSearchV3) {
-        // These aliases ensure DocSearch v3 imports are compatible with
-        // the newly added DocSearch v4 entry points
-        // See https://github.com/algolia/docsearch/pull/2764
-        const docSearchV3Entry = require.resolve('@docsearch/react');
-        return {
-          resolve: {
-            alias: {
-              '@docsearch/react/version': docSearchV3Entry,
-              '@docsearch/react/useDocSearchKeyboardEvents': docSearchV3Entry,
-              '@docsearch/react/useTheme': docSearchV3Entry,
-            },
-          },
-        };
-      }
-      return undefined;
-    },
   };
 }
 
```

**File**: `packages/docusaurus-theme-search-algolia/src/theme-search-algolia.d.ts` (modified, +1/-15)
```diff
@@ -5,11 +5,6 @@
  * LICENSE file in the root directory of this source tree.
  */
 
-// TODO Docusaurus v4: remove after we drop support for DocSearch v3
-declare module '@docsearch/react/button';
-declare module '@docsearch/react/useDocSearchKeyboardEvents';
-declare module '@docsearch/react/version';
-
 declare module '@docusaurus/theme-search-algolia' {
   import type {DeepPartial, Overwrite, Optional} from 'utility-types';
 
@@ -95,15 +90,6 @@ declare module '@theme/SearchBar' {
 declare module '@theme/SearchTranslations' {
   import type {DocSearchTranslations} from '@docsearch/react';
 
-  const translations: DocSearchTranslations & {
-    placeholder: string;
-    // TODO Docusaurus v4: cleanup after we drop support for DocSearch v3
-    modal?: {
-      searchBox?: {
-        placeholderText?: string;
-        placeholderTextAskAi?: string;
-      };
-    };
-  };
+  const translations: DocSearchTranslations;
   export default translations;
 }
```

**File**: `packages/docusaurus-theme-search-algolia/src/theme/SearchBar/index.tsx` (modified, +9/-23)
```diff
@@ -31,7 +31,6 @@ import type {
   DocSearchTransformClient,
   DocSearchHit,
   DocSearchTranslations,
-  UseDocSearchKeyboardEventsProps,
 } from '@docsearch/react';
 
 import type {AutocompleteState} from '@algolia/autocomplete-core';
@@ -40,24 +39,15 @@ import type {ThemeConfigAlgolia} from '@docusaurus/theme-search-algolia';
 
 type DocSearchProps = Omit<
   DocSearchModalProps,
-  'onClose' | 'initialScrollY'
+  'onClose' | 'initialScrollY' | 'indexName' | 'askAi' | 'translations'
 > & {
+  indexName: string;
   contextualSearch?: string;
   externalUrlRegex?: string;
   searchPagePath: boolean | string;
-  askAi?: Exclude<
-    (DocSearchModalProps & {askAi: unknown})['askAi'],
-    string | undefined
-  >;
-};
-
-// extend DocSearchProps for v4 features
-// TODO Docusaurus v4: cleanup after we drop support for DocSearch v3
-interface DocSearchV4Props extends Omit<DocSearchProps, 'askAi'> {
-  indexName: string;
   askAi?: ThemeConfigAlgolia['askAi'];
   translations?: DocSearchTranslations;
-}
+};
 
 let DocSearchModal: typeof DocSearchModalType | null = null;
 
@@ -189,9 +179,9 @@ function useSearchParameters({
   };
 }
 
-function DocSearch({externalUrlRegex, ...props}: DocSearchV4Props) {
+function DocSearch({externalUrlRegex, ...props}: DocSearchProps) {
   const navigator = useNavigator({externalUrlRegex});
-  const searchParameters = useSearchParameters({...props} as DocSearchProps);
+  const searchParameters = useSearchParameters(props);
   const transformItems = useTransformItems(props);
   const transformSearchClient = useTransformSearchClient();
 
@@ -249,11 +239,7 @@ function DocSearch({externalUrlRegex, ...props}: DocSearchV4Props) {
     searchButtonRef,
     isAskAiActive: isAskAiActive ?? false,
     onAskAiToggle: onAskAiToggle ?? (() => {}),
-  } satisfies UseDocSearchKeyboardEventsProps & {
-    // TODO Docusaurus v4: cleanup after we drop support for DocSearch v3
-    isAskAiActive: boolean;
-    onAskAiToggle: (askAiToggle: boolean) => void;
-  } as UseDocSearchKeyboardEventsProps);
+  });
 
   return (
     <>
@@ -309,11 +295,11 @@ function DocSearch({externalUrlRegex, ...props}: DocSearchV4Props) {
   );
 }
 
-export default function SearchBar(props: Partial<DocSearchV4Props>): ReactNode {
+export default function SearchBar(props: Partial<DocSearchProps>): ReactNode {
   const {siteConfig} = useDocusaurusContext();
 
-  const docSearchProps: DocSearchV4Props = {
-    ...(siteConfig.themeConfig.algolia as DocSearchV4Props),
+  const docSearchProps: DocSearchProps = {
+    ...(siteConfig.themeConfig.algolia as DocSearchProps),
     // Let props override theme config
     // See https://github.com/meta/docusaurus/pull/11581
     ...props,
```

**File**: `packages/docusaurus-theme-search-algolia/src/theme/SearchTranslations/index.ts` (modified, +9/-89)
```diff
@@ -7,64 +7,16 @@
 
 import {translate} from '@docusaurus/Translate';
 
-import type {DocSearchTranslations} from '@docsearch/react';
+import type {ButtonTranslations, ModalTranslations} from '@docsearch/react';
 
-// TODO Docusaurus v4: require DocSearch v4
-//  This needs to be cleaned after the upgrade
-//  Docusaurus v3 was made compatible with both DocSearch v3 and v4
-//  This implies that labels have been kept retro-compatible with v3
-//  Once we upgrade, we should be able to rely on v4 types only
-//  and remove v3 retro-compatibility labels that do not exist anymore in v4
-const translations: DocSearchTranslations & {
-  placeholder: string;
-  modal: {
-    searchBox: {
-      placeholderText: string;
-      placeholderTextAskAi: string;
-      placeholderTextAskAiStreaming: string;
-      enterKeyHintAskAi: string;
-      searchInputLabel: string;
-      backToKeywordSearchButtonText: string;
-      backToKeywordSearchButtonAriaLabel: string;
-      enterKeyHint: string;
-      clearButtonTitle: string;
-      clearButtonAriaLabel: string;
-      closeButtonText: string;
-      resetButtonTitle: string;
-      resetButtonAriaLabel: string;
-      cancelButtonText: string;
-      cancelButtonAriaLabel: string;
-      closeButtonAriaLabel: string;
-    };
-    startScreen: {
-      recentConversationsTitle: string;
-      removeRecentConversationButtonTitle: string;
-    };
-    resultsScreen: {
-      askAiPlaceholder: string;
-    };
-    askAiScreen: {
-      disclaimerText: string;
-      relatedSourcesText: string;
-      thinkingText: string;
-      copyButtonText: string;
-      copyButtonCopiedText: string;
-      copyButtonTitle: string;
-      likeButtonTitle: string;
-      dislikeButtonTitle: string;
-      thanksForFeedbackText: string;
-      preToolCallText: string;
-      duringToolCallText: string;
-      afterToolCallText: string;
-    };
-    footer: {
-      submitQuestionText: string;
-      poweredByText: string;
-      backToSearchText: string;
-      searchByText: string;
-    };
-  };
-} = {
+// We use our own type because the exported one is Partial<>
+// TS should ensure we have translated everything exhaustively
+type DocSearchTranslations = {
+  button: ButtonTranslations;
+  modal: ModalTranslations;
+};
+
+const translations: DocSearchTranslations = {
   button: {
     buttonText: translate({
       id: 'theme.SearchBar.label',
@@ -79,28 +31,6 @@ const translations: DocSearchTranslations & {
   },
   modal: {
     searchBox: {
-      resetButtonTitle: translate({
-        id: 'theme.SearchModal.searchBox.resetButtonTitle',
-        message: 'Clear the query',
-        description: 'The label and ARIA label for search box reset button',
-      }),
-      resetButtonAriaLabel: translate({
-        id: 'theme.SearchModal.searchBox.resetButtonTitle',
-        message: 'Clear the query',
-        description: 'The label and ARIA label for search box reset button',
-      }),
-      cancelButtonText: translate({
-        id: 'theme.SearchModal.searchBox.cancelButtonText',
-        message: 'Cancel',
-        description: 'The label and ARIA label for search box cancel button',
-      }),
-      cancelButtonAriaLabel: translate({
-        id: 'theme.SearchModal.searchBox.cancelButtonText',
-        message: 'Cancel',
-        description: 'The label and ARIA label for search box cancel button',
-      }),
-
-      // v4
       clearButtonTitle: translate({
         id: 'theme.SearchModal.searchBox.resetButtonTitle',
         message: 'Clear the query',
@@ -333,11 +263,6 @@ const translations: DocSearchTranslations & {
         message: 'Powered by',
         description: "The 'Powered by' text for footer",
       }),
-      searchByText: translate({
-        id: 'theme.SearchModal.footer.searchByText',
-        message: 'Powered by',
-        description: "The 'Powered by' text for footer",
-      }),
       backToSearchText: translate({
         id: 'theme.SearchModal.footer.backToSearchText',
         message: 'Back to search',
@@ -367,11 +292,6 @@ const translations: DocSearchTranslations & {
       }),
     },
   },
-  placeholder: translate({
-    id: 'theme.SearchModal.placeholder',
-    message: 'Search docs',
-    description: 'The placeholder of the input of the DocSearch pop-up modal',
-  }),
 };
 
 export default translations;
```

**File**: `packages/docusaurus-theme-search-algolia/src/validateThemeConfig.ts` (modified, +1/-14)
```diff
@@ -6,7 +6,6 @@
  */
 
 import {Joi} from '@docusaurus/utils-validation';
-import {docSearchV3} from './docSearchVersion';
 import type {ThemeConfigValidationContext} from '@docusaurus/types';
 import type {
   ThemeConfig,
@@ -129,23 +128,11 @@ const Schema = Joi.object<ThemeConfig>({
     .unknown(),
 });
 
-// TODO Docusaurus v4: remove this check when we drop DocSearch v3
-function ensureAskAISupported(themeConfig: ThemeConfig) {
-  // enforce DocsSearch v4 requirement when AskAI is configured
-  if (themeConfig.algolia.askAi && docSearchV3) {
-    throw new Error(
-      'The askAi feature is only supported in DocSearch v4. ' +
-        'Please upgrade to DocSearch v4 by installing "@docsearch/react": "^4.0.0" ' +
-        'or remove the askAi configuration from your theme config.',
-    );
-  }
-}
-
 export function validateThemeConfig({
   validate,
   themeConfig: themeConfigInput,
 }: ThemeConfigValidationContext<ThemeConfig>): ThemeConfig {
   const themeConfig = validate(Schema, themeConfigInput);
-  ensureAskAISupported(themeConfig);
+
   return themeConfig;
 }
```

**File**: `packages/docusaurus-theme-translations/locales/ar/theme-search-algolia.json` (modified, +0/-1)
```diff
@@ -29,7 +29,6 @@
   "theme.SearchModal.noResultsScreen.reportMissingResultsLinkText": "Let us know.",
   "theme.SearchModal.noResultsScreen.reportMissingResultsText": "Believe this query should return results?",
   "theme.SearchModal.noResultsScreen.suggestedQueryText": "Try searching for",
-  "theme.SearchModal.placeholder": "Search docs",
   "theme.SearchModal.resultsScreen.askAiPlaceholder": "Ask AI: ",
   "theme.SearchModal.searchBox.backToKeywordSearchButtonAriaLabel": "Back to keyword search",
   "theme.SearchModal.searchBox.backToKeywordSearchButtonText": "Back to keyword search",
```

---

### Incident Patch 3: `36f73dde` (2026-11-27)
**Commit Message**: break(infima): drop system-ui from the base font stack (#13148)

* fix(infima): drop system-ui from the base font stack

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* ci(argos): render sans-serif with DejaVu Sans

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* Revert the Argos workflow change, #13149 is closed

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* docs(infima): explain each font of the base font stack

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* docs(infima): explain each font of the font stacks

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* refactor(infima): remove the unreachable fonts after sans-serif

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(infima): keep Arial, which renders Arabic and Hebrew in Chrome on macOS

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix(infima): keep Arial, which renders Arabic and Hebrew in Chrome on macOS

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* refactor(infima): add BlinkMacSystemFont after -apple-system

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* refactor(infima): add Ubuntu Sans and Adwaita Sans, the UI fonts of Ubuntu and GNOME 48+

Co-Authored-By:

**File**: `packages/docusaurus-infima/styles/common/variables.css` (modified, +4/-3)
```diff
@@ -139,7 +139,8 @@
   --ifm-font-color-base: var(--ifm-color-content);
   --ifm-font-color-base-inverse: var(--ifm-color-content-inverse);
   --ifm-font-color-secondary: var(--ifm-color-content-secondary);
-  /* system-ui: the font of the operating system UI */
+  /* No system-ui: Windows in Chinese, Japanese or Korean resolves it to a UI font that ignores lang */
+  /* Details: https://github.com/meta/docusaurus/pull/13148 */
   /* -apple-system: Safari and Firefox on macOS and iOS */
   /* BlinkMacSystemFont: Chrome and Edge on macOS, which ignore -apple-system */
   /* 'Segoe UI': Windows */
@@ -156,8 +157,8 @@
   /* 'Segoe UI Symbol': Windows symbols */
   /* 'Noto Color Emoji': Linux emojis */
   --ifm-font-family-base:
-    system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Ubuntu Sans',
-    Ubuntu, 'Adwaita Sans', Cantarell, 'Noto Sans', Roboto, Arial, sans-serif,
+    -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Ubuntu Sans', Ubuntu,
+    'Adwaita Sans', Cantarell, 'Noto Sans', Roboto, Arial, sans-serif,
     'Apple Color Emoji', 'Segoe UI Emoji', 'Segoe UI Symbol', 'Noto Color Emoji';
   /* ui-monospace: SF Mono in Safari */
   /* SFMono-Regular: SF Mono, when installed */
```

#### Recent Merged Pull Requests:
- **PR #13164** (closed): refactor(infima): add DejaVu Sans, the default font of Linux without a desktop font (@slorber)
- **PR #13163** (closed): refactor(infima): add Ubuntu Sans and Adwaita Sans, the UI fonts of Ubuntu and GNOME 48+ (@slorber)
- **PR #13162** (2026-11-27): refactor(infima): add BlinkMacSystemFont after -apple-system (@slorber)
- **PR #13161** (2026-11-27): docs(agents): post visual diffs in PRs, as inline images (@slorber)
- **PR #13159** (2026-11-27): refactor(infima): refactor the font stacks before dropping system-ui (@slorber)
- **PR #13158** (closed): feat(infima): render symbols as color emojis on Linux with Noto Color Emoji (@slorber)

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

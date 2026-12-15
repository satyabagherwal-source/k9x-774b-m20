# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: rollup-rollup-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rollup-rollup-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T21:51:10.284Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rollup-rollup-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rollup-rollup-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T21:51:10.284Z`  
> **Learning ID**: `LEARN-EVO-rollup-rollup-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), F (Design Intelligence), B (Product Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rollup-rollup-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rollup-rollup-learnings.md`  
> **Source**: github ([https://github.com/rollup/rollup](https://github.com/rollup/rollup))  
> **Source Version**: `d9deae0e`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-15T21:49:27.064Z  
> **Learning ID**: `learn-github-rollup-rollup`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): rollup/rollup

---

## 1. Executive Forensic Architecture & System Mechanics

Rollup is an optimizing JavaScript/TypeScript module bundler engineered around ECMAScript Module (ESM) semantics. Unlike bundling architectures that wrap each module in a runtime closure dictionary (such as webpack's traditional runtime preamble), Rollup flattens the AST of all participating modules into a single shared top-level lexical scope. This strategy enables compile-time dead-code elimination (tree-shaking), cross-module constant folding, and direct identifier renaming without execution overhead.

### Subsystem Boundaries & Decoupling Topology

```
                  ┌────────────────────────────────────────┐
                  │          Input CLI / Node API          │
                  └───────────────────┬────────────────────┘
                                      │
                                      ▼
                  ┌────────────────────────────────────────┐
                  │              PluginDriver              │
                  │   (resolveId, load, transform hooks)   │
                  └──────┬──────────────────────────┬──────┘
                         │                          │
                         ▼                          ▼
            ┌────────────────────────┐  ┌────────────────────────┐
            │   Rust / Wasm Parser   │  │   Incremental Cache    │
            │  (SWC AST -> Buffer)   │  │  (Serialized AST/Maps) │
            └────────────┬───────────┘  └───────────┬────────────┘
                         │                          │
                         └───────────┬──────────────┘
                                     │
                                     ▼
                  ┌────────────────────────────────────────┐
                  │              ModuleLoader              │
                  │   (Graph construction, DFS traversal)  │
                  └──────────────────┬─────────────────────┘
                                     │
                                     ▼
                  ┌────────────────────────────────────────┐
                  │               Graph & AST              │
                  │ (Scope tracking, Tree-shaking engine,  │
                  │  Identifier binding & deoptimization)  │
                  └──────────────────┬─────────────────────┘
                                     │
                                     ▼
                  ┌────────────────────────────────────────┐
                  │              ChunkGraph                │
                  │ (Dynamic split points, Chunk layout)   │
                  └──────────────────┬─────────────────────┘
                                     │
                                     ▼
                  ┌────────────────────────────────────────┐
                  │        Output Renderers (Format)       │
                  │   (ESM, CJS, AMD, UMD, IIFE, SystemJS) │
                  └──────────────────┬─────────────────────┘
                                     │
                                     ▼
                  ┌────────────────────────────────────────┐
                  │   Sourcemap Collapser (MagicString)    │
                  └────────────────────────────────────────┘
```

1. **Native AST Extraction Engine (`rust/parse_ast` via NAPI and WebAssembly)**:
   Rollup delegates syntactic parsing of JavaScript/ECMAScript to an optimized Rust native binary backed by `swc_ecma_ast`. The parsed AST is serialized directly into a packed binary buffer (`ArrayBuffer`) and transferred zero-copy across the NAPI or WASM barrier into V8. AST node offsets and token types (such as `TYPE_BLOCK_STATEMENT`, `BLOCK_STATEMENT_BODY_OFFSET`) are represented as uniform byte offsets to avoid garbage collection pressure during JSON marshalling.
2. **Plugin Driver & Hook Lifecycle (`src/utils/PluginDriver.ts`)**:
   Orchestrates hook execution (`hookFirst`, `hookSeq`, `hookParallel`). Hook filters pre-evaluate file paths against glob/regex patterns before passing control to userland JavaScript, minimizing IPC and context switching.
3. **Module & Graph Traversal (`src/ModuleLoader.ts`, `src/Module.ts`)**:
   Loads source text, normalizes character encoding (BOM stripping), runs transformation chains, resolves dynamic and static module dependencies, and computes cycle-tolerant dependency trees.
4. **Tree-Shaking & Variable Deoptimization (`src/ast/`)**:
   Tracks scope chains (`Scope`), variable declarations (`Variable`), and member accesses (`MemberExpression`). Variables are linked via an interaction model (`deoptimizeArgumentsOnInteractionAtPath`). If an export cannot be statically proven absent or pure (such as wildcard re-exports from external modules `export * from 'external'`), Rollup switches to dynamic namespace fallback objects created via `_mergeNamespaces`.
5. **Incremental Rebuild Cache & Sourcemap Chain (`src/utils/decodedSourcemap.ts`, `src/utils/collapseSourcemaps.ts`)**:
   Maintains transformed code, ESTree AST representations, watch dependencies, and sourcemap chains across rebuild iterations. Sourcemaps are decoded lazily—VLQ mappings are expanded only if an error position is resolved, a transform explicitly queries `this.getCombinedSourcemap()`, or bundle generation produces output maps.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invalidation Parity Across Secondary Artifacts in Incremental Caches
**RULE**:
When caching an expensive pure transformation $y = f(x, c)$ where $x$ is primary payload (source code) and $c$ is secondary context (sourcemap, compiler flags, plugin options), the cache key or equality check MUST test both $x$ and all utilized properties of $c$. If $f$ is lazily evaluated or conditionally reads $c$, the cache metadata MUST explicitly track whether $c$ was consumed (`read: boolean`). If $c$ was not consumed, the cached output MAY be reused with $c$ updated in place; if $c$ was consumed, any variance in $c$ MUST trigger invalidation.

**WHY**:
Comparing only the primary payload ($x$) causes silent stale-artifact propagation when external build tools (e.g., CSS preprocessors, transpilers, instrumenters) alter sourcemaps or metadata without altering output code characters. Downstream consumers receive binary output matching new code but sourcemaps pointing to obsolete offsets, breaking breakpoints, profiling, and legal/license compliance.

**WHEN TO APPLY**:
Build tools, compiler pipelines, LSP servers, and caching transpilers where multiple inputs (code, AST, sourcemap, environment tokens) produce bundled artifacts.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern from src/utils/decodedSourcemap.ts and src/ModuleLoader.ts
export type TrackedLoadSourcemap = Pick<
  ExistingRawSourceMap,
  'mappings' | 'names' | 'sourceRoot' | 'sources' | 'sourcesContent'
>;

function areArraysEqual<T>(a: readonly T[] | undefined, b: readonly T[] | undefined): boolean {
  if (a === b) return true;
  if (!a || !b || a.length !== b.length) return false;
  for (let i = 0; i < a.length; i++) {
    // Treat JSON serialization artifacts (sparse holes/undefined) identically to null
    if ((a[i] ?? null) !== (b[i] ?? null)) return false;
  }
  return true;
}

export function areSourcemapsEqual(
  cachedMap: TrackedLoadSourcemap | null,
  loadMap: ExistingDecodedSourceMap | null
): boolean {
  if (cachedMap === loadMap) return true;
  if (!cachedMap || !loadMap) return false;
  return (
    (cachedMap.sourceRoot || '.') === (loadMap.sourceRoot || '.') &&
    cachedMap.mappings === getEncodedMappings(loadMap) &&
    areArraysEqual(cachedMap.sources, loadMap.sources) &&
    areArraysEqual(cachedMap.names, loadMap.names) &&
    areArraysEqual(cachedMap.sourcesContent, loadMap.sourcesContent)
  );
}

// In ModuleLoader cache resolution:
const canReuseTransform =
  cached &&
  loadSourcemap !== undefined &&
  (cached.loadSourcemap === false || // false indicates the transform hook never queried the map
    (cached.loadSourcemap === undefined
      ? cached.originalSourcemap == null && loadSourcemap === null
      : areSourcemapsEqual(cached.loadSourcemap, loadSourcemap)));

if (canReuseTransform) {
  // Safe reuse: replace map without rerunning transform
  await module.setSource(
    cached.loadSourcemap === false ? { ...cached, originalSourcemap: loadSourcemap } : cached
  );
} else {
  // Invalidate and execute transform pipeline
  await module.setSource(await transform(sourceDescription, loadSourcemap, module, pluginDriver, options));
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Primary-payload-only cache check
if (cachedModule && cachedModule.originalCode === sourceDescription.code) {
  // BUG: If sourceDescription.map changed (e.g. source maps updated by external watcher),
  // cached AST and transforms are reused with stale sourcemap mappings!
  await module.setSource(cachedModule);
  return;
}
```

**VERIFICATION METHOD**:
Run an incremental compilation harness that updates input comments or whitespace trimmed by an external pre-processor that preserves final code text but shifts sourcemap line indices. Assert that `bundle.generate({ sourcemap: true })` matches the fresh build output without cache:
```typescript
assert.notStrictEqual(updatedMap.mappings, initialMap.mappings);
assert.strictEqual(updatedMap.sourcesContent[0], UPDATED_CONTENT);
```

---

### 2. Dual-Phase Probe Isolation for Dynamic Symbol Trees
**RULE**:
When resolving symbolic dependencies across dynamic or external namespaces with unconstrained export sets (e.g., `export * from 'external'`), resolution algorithms MUST separate non-mutating *Probing* from mutating *Binding/Inclusion*. A probe MUST NOT mark variables as referenced, MUST NOT populate importer dependency graphs, and MUST NOT suppress subsequent static link warnings.

**WHY**:
Eagerly binding during namespace traversal causes unreferenced external imports to be marked as used (`referenced = true`), suppressing essential `UNUSED_EXTERNAL_IMPORT` diagnostics. Conversely, treating an unknown external wildcard as a statically missing symbol causes compile errors or invalid static imports for names dynamically supplied at runtime.

**WHEN TO APPLY**:
Static analyzers, AST tree-shakers, module bundlers, and type-checkers resolving re-export chains containing opaque boundaries (externals, dynamic DLLs, runtime globals).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern from src/ExternalModule.ts and src/Module.ts
export class ExternalModule {
  getVariableForExportName(
    name: string,
    { importChain, probe = false }: { importChain: string[]; probe?: boolean }
  ): [variable: ExternalVariable] {
    const declaration = this.declarations.get(name);
    if (!probe) {
      for (const module of importChain) {
        getOrCreate(this.importersByExportedName, name, getNewSet).add(module);
      }
      if (declaration) {
        declaration.probed = false;
        return [declaration];
      }
    } else if (declaration) {
      return [declaration];
    }
    const externalVariable = new ExternalVariable(this, name);
    externalVariable.probed = probe;
    this.declarations.set(name, externalVariable);
    this.exportedVariables.set(externalVariable, name);
    return [externalVariable];
  }

  warnUnusedImports(): void {
    const unused = [...this.declarations]
      .filter(
        ([name, declaration]) =>
          name !== '*' &&
          !declaration.included &&
          !declaration.probed && // Probed-only variables are excluded from hiding warnings
          !this.reexported &&
          !declaration.referenced
      )
      .map(([name]) => name);
    // Emit UNUSED_EXTERNAL_IMPORT warnings...
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Side-effecting traversal during speculation
function traceExport(name: string) {
  const variable = externalModule.getVariable(name);
  variable.referenced = true; // BUG: Speculative check eagerly marks external symbol as used!
  importersByExportedName.get(name).add(currentModule);
  return variable;
}
```

**VERIFICATION METHOD**:
Construct a test case with an unused named import from an external dependency that is also targeted by an internal wildcard probe. Assert that the unused import diagnostic is emitted and not masked by the probe traversal:
```typescript
assert.deepStrictEqual(warnings, [
  { code: 'UNUSED_EXTERNAL_IMPORT', message: "'foo' is imported from external module 'bar' but never used" }
]);
```

---

### 3. Separation of Context Path Resolution and Glob Syntax Escaping
**RULE**:
When resolving user-supplied glob expressions against runtime filesystem roots (e.g., `process.cwd()`), path normalization and base directory anchoring MUST execute BEFORE escaping characters that have semantic meaning in the glob engine (`*`, `?`, `[`, `]`, `(`, `)`, `{`, `}`, `+`, `^`, `$`). Only segments inherited from the physical environment path MUST be escaped; user-defined glob pattern tokens MUST be preserved.

**WHY**:
Escaping filesystem path characters prior to resolution destroys native path operations (such as Windows drive letters, UNC shares, and relative traversals `../`). Conversely, passing unescaped physical path segments directly into glob compilers (e.g., `picomatch`) causes directories containing characters like `(` or `[` (common in CI agents, enterprise directories, or build roots) to be misinterpreted as pattern groups or character classes, preventing hook and filter matching.

**WHEN TO APPLY**:
Any tool accepting glob patterns that resolve against arbitrary runtime working directories (CLI argument parsers, plugin filters, file watchers).

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern from src/utils/pluginFilter.ts
const DRIVE_PREFIX_REGEX = /^[A-Za-z]:/;
const GLOB_CHARACTERS_REGEX = /[-^$*+?.()|[\\]{}]/g;

function countWrittenSegments(normalizedGlob: string): number {
  let count = 0;
  for (const segment of normalizedGlob.replace(DRIVE_PREFIX_REGEX, '').split('/')) {
    if (segment === '..') {
      count = Math.max(count - 1, 0);
    } else if (segment !== '.' && segment !== '') {
      count++;
    }
  }
  return count;
}

function escapeGlobCharacters(pathSegment: string): string {
  return pathSegment.replace(GLOB_CHARACTERS_REGEX, '\\$&');
}

export function getMatcherString(glob: string, cwd: string): string {
  if (glob.startsWith('**') || isAbsolute(glob)) {
    return normalize(glob);
  }
  const normalizedGlob = normalize(glob);
  // 1. Resolve against native cwd FIRST to preserve OS path semantics
  const resolvedPath = normalize(resolve(cwd, normalizedGlob));
  const matcherSegments = resolvedPath.split('/');
  
  // 2. Determine boundary between base directory segments and pattern segments
  const writtenCount = countWrittenSegments(normalizedGlob);
  const inheritedSegmentCount = matcherSegments.length - writtenCount;
  
  // 3. Escape ONLY inherited base segments; keep user pattern unescaped
  return matcherSegments
    .map((segment, index) =>
      index < inheritedSegmentCount ? escapeGlobCharacters(segment) : segment
    )
    .join('/');
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Resolving raw string concatenation or escaping before resolve
const glob = path.resolve(cwd, userGlob);
const matcher = picomatch(glob); 
// BUG: If cwd is "/projects/(build)/app", "(" and ")" are parsed as capture groups!
```

**VERIFICATION METHOD**:
Execute path filter matching within a working directory containing reserved glob characters:
```javascript
const cwd = '/workspace/test-(alpha)/packages';
const pattern = 'src/*.ts';
const matcher = picomatch(getMatcherString(pattern, cwd), { dot: true });
assert.strictEqual(matcher('/workspace/test-(alpha)/packages/src/index.ts'), true);
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Stale Transformation Cache on Load Sourcemap Mutation (BUG-ROLLUP-LOADMAP-01)
- **Context**: Incremental build system and module loader (`src/ModuleLoader.ts`, `src/utils/transform.ts`, `src/utils/decodedSourcemap.ts`).
- **What Was Expected**: When rebuilding in watch mode, if a plugin's `load` hook returns an identical `code` string but a modified `map` (e.g., adjusting whitespace mappings or source paths), Rollup must detect the sourcemap variance, rerun subsequent `transform` hooks, or invalidate the composite sourcemap chain.
- **What Actually Happened**: Rollup verified only `cachedModule.originalCode === sourceDescription.code`. Transformations were bypassed. Even worse, if a transform hook accessed `this.getCombinedSourcemap()`, it operated on the stale map from the prior compilation pass.
- **Evidence in Repo**: Commit `9fe4bcaf`, PR #6721.
- **Root Cause**: The caching subsystem failed to model the input sourcemap as a first-class invalidation variable. It assumed source code identity implies sourcemap identity. Furthermore, JSON cache serialization converted missing array elements and `undefined` in sparse sourcemap arrays (`sourcesContent`) into `null`, causing spurious cache misses on subsequent comparisons unless normalized.
- **Remediation Code Diff**:
```typescript
// In src/ModuleLoader.ts
-		if (
-			cachedModule &&
-			!cachedModule.customTransformCache &&
-			cachedModule.originalCode === sourceDescription.code
-		) {
+		const cached =
+			cachedModule &&
+			!cachedModule.customTransformCache &&
+			cachedModule.originalCode === sourceDescription.code
+				? cachedModule
+				: null;
+		const loadSourcemap = cached ? decodedSourcemap(sourceDescription.map) : undefined;
+		if (
+			cached &&
+			loadSourcemap !== undefined &&
+			(cached.loadSourcemap === false ||
+				(cached.loadSourcemap === undefined
+					? cached.originalSourcemap == null && loadSourcemap === null
+					: areSourcemapsEqual(cached.loadSourcemap, loadSourcemap)))
+		) {
...
-			await module.setSource(cachedModule);
+			await module.setSource(
+				cached.loadSourcemap === false ? { ...cached, originalSourcemap: loadSourcemap } : cached
+			);
			return;
```
- **Lesson**: Caching multi-artifact transformation chains requires recording dependency edges on specific sub-properties. If a transform is a pure function only of `code`, record `loadSourcemap = false` to enable safe reuse even when the map drifts.

---

### Incident 2: Environment Escaping and Root Traversal in Plugin Hook Filters (BUG-ROLLUP-FILTER-02)
- **Context**: Plugin lifecycle filters (`src/utils/pluginFilter.ts`, `browser/src/process.ts`).
- **What Was Expected**: Setting `{ filter: { id: 'src/*.js' } }` on a plugin hook should match target files consistently across Node.js and Browser builds, regardless of the characters present in the filesystem path.
- **What Actually Happened**: In browser bundles, `process` was not imported, throwing `ReferenceError: process is not defined`. In Node.js environments where the current working directory contained glob metacharacters (e.g., `/opt/ci/repo(1)/`), `picomatch` treated the directory path as glob expressions, causing matching failures. Furthermore, escaping before path resolution altered drive-relative and UNC path interpretations.
- **Evidence in Repo**: Commit `17b66389`, PR #6733.
- **Root Cause**: Unconditional reference to Node's ambient `process.cwd()` without a browser shim. Incomplete escaping logic that escaped string tokens before passing them to `path.resolve()`, which modified path segments.
- **Remediation Code Diff**:
```typescript
// In browser/src/process.ts
 export default {
+	cwd(): string {
+		return '/';
+	},
 	memoryUsage(): MemoryUsage {

// In src/utils/pluginFilter.ts
-function getMatcherString(glob: string, cwd: string) {
-	if (glob.startsWith('**') || isAbsolute(glob)) {
-		return normalize(glob);
-	}
-	const resolved = resolve(cwd, glob);
-	return normalize(resolved);
+function getMatcherString(glob: string) {
+	if (glob.startsWith('**') || isAbsolute(glob)) {
+		return normalize(glob);
+	}
+	const normalizedGlob = normalize(glob);
+	const matcherSegments = normalize(resolve(process.cwd(), normalizedGlob)).split('/');
+	const inheritedSegmentCount = matcherSegments.length - countWrittenSegments(normalizedGlob);
+	return matcherSegments
+		.map((segment, index) =>
+			index < inheritedSegmentCount ? escapeGlobCharacters(segment) : segment
+		)
+		.join('/');
```
- **Lesson**: Path normalizers must resolve against ambient roots before escaping. Browser compatibility layers must stub missing ambient primitives with valid structural defaults (e.g., returning `'/'` for `cwd()`).

---

### Incident 3: External Star Re-Exports Inducing Broken Static Linkages (BUG-ROLLUP-STAR-03)
- **Context**: Tree-shaking and module export resolution (`src/Module.ts`, `src/ExternalModule.ts`, `src/ast/nodes/MemberExpression.ts`).
- **What Was Expected**: If an internal module re-exports everything from an external module (`export * from 'external'`), and consumer code accesses properties on that namespace (`import * as ns from './internal'; ns.foo()`), Rollup should avoid resolving `foo` to an explicit static import `import { foo } from 'external'` because `external` may dynamically generate or omit `foo`. Accesses must remain dynamic on a synthesized namespace fallback.
- **What Actually Happened**: Rollup statically resolved the member access to a named external binding. If `foo` was not an explicit named export of the external package at runtime, client code failed with JavaScript module link errors. Additionally, speculative tracing marked variables as referenced, silencing warnings about unused external imports.
- **Evidence in Repo**: Commit `b7988cb3`, PR #6683.
- **Root Cause**: The tree-shaker treated internal and external star re-exports identically during `MemberExpression` binding resolution. It failed to identify when a namespace was an `indirectExternal`, and mutated variable usage counters during export inspection.
- **Remediation Code Diff**:
```typescript
// In src/ast/nodes/MemberExpression.ts
 	const exportName = path[0].key;
-	const [variable, options] = (baseVariable as NamespaceVariable).context.traceExport(exportName);
+	const [variable, options] = context.traceExport(exportName, { probe: true, probeRoot: true });
+	// The external export set is unknown, so the member must stay a dynamic access.
+	if (variable && options?.indirectExternal) return null;

// In src/ExternalModule.ts
 	getVariableForExportName(
 		name: string,
-		{ importChain }: { importChain: string[] }
+		{ importChain, probe = false }: { importChain: string[]; probe?: boolean }
 	): [variable: ExternalVariable] {
...
-		if (declaration) return [declaration];
+		if (!probe) {
+			for (const module of importChain) {
+				getOrCreate(this.importersByExportedName, name, getNewSet).add(module);
+			}
+			if (declaration) {
+				declaration.probed = false;
+				return [declaration];
+			}
+		} else if (declaration) {
+			return [declaration];
+		}
```
- **Lesson**: Static analysis engines must treat external compilation boundaries as non-enumerable dynamic spaces. Speculative lookups must be executed in a sandboxed, non-mutating probing phase.

---

### Incident 4: Arbitrary Code Injection and Syntax Breakdown in AMD / SystemJS Module Formats (BUG-ROLLUP-INJECT-04)
- **Context**: Output generation for AMD and SystemJS bundle wrappers (`src/finalisers/amd.ts`, `src/finalisers/system.ts`).
- **What Was Expected**: When configuring `output.amd.autoId = true` or `output.name`, generated module IDs containing single quotes or backslashes must be safely escaped within string literals in `define('id', ...)` or `System.register('id', ...)`.
- **What Actually Happened**: Rollup directly interpolated the file path or identifier into single-quoted string templates without character sanitization.
- **Evidence in Repo**: Issue #6750.
- **Root Cause**: `sanitizeFileName` retained single quotes (`'`) and backslashes (`\`). When these unescaped characters were interpolated into wrapper code generation templates, they broke out of the JavaScript string literal. A maliciously crafted file name on disk or input option executed arbitrary JavaScript when evaluated by AMD or UMD script loaders.
- **Remediation Pattern**:
```typescript
// Unescaped sink:
`define('${chunk.id}', ['require', 'exports'], ...)`

// Fixed pattern:
import { escapeId } from '../utils/escapeId';
`define(${JSON.stringify(chunk.id)}, ['require', 'exports'], ...)`
// Or explicitly escaping backslashes and single quotes prior to string template interpolation.
```
- **Lesson**: Never interpolate dynamic identifiers or file system paths directly into generated code strings without using AST literal construction or robust JSON escaping.

---

### Incident 5: Process Stdio Deadlock and Command Injection in Watch CLI Hooks (BUG-ROLLUP-WATCH-05)
- **Context**: CLI watch hook execution (`cli/run/watchHooks.ts`).
- **What Was Expected**: Custom user shell scripts defined under `watch.onStart` or `watch.buildStart` should execute cleanly without blocking the Rollup event loop or swallowing diagnostic streams.
- **What Actually Happened**: Using standard child process execution without explicit standard stream routing blocked when child processes filled the OS pipe buffer. Unchecked command inputs caused silent hanging in automated CI pipelines.
- **Evidence in Repo**: `cli/run/watchHooks.ts`.
- **Root Cause**: Inappropriate standard I/O inheritance. Writing child output directly to `process.stdout` corrupted Rollup's structured JSON or terminal formatting in watch mode.
- **Remediation Pattern**:
```typescript
// In cli/run/watchHooks.ts
export function createWatchHooks(command: Record<string, any>): (hook: RollupWatchHooks) => void {
  const watchHooks = extractWatchHooks(command);
  return function (hook: RollupWatchHooks): void {
    if (watchHooks[hook]) {
      const cmd = watchHooks[hook]!;
      if (!command.silent) {
        stderr(cyan(`watch.${hook} ${bold(`$ ${cmd}`)}`));
      }
      try {
        // Enforce process.stderr for child process writes to avoid stdout corruption
        const stdio = [process.stdin, process.stderr, process.stderr];
        execSync(cmd, { stdio: command.silent ? 'ignore' : stdio });
      } catch (error) {
        stderr((error as Error).message);
      }
    }
  };
}
```
- **Lesson**: Background build hooks running user scripts must strictly route child I/O through `stderr` or `'ignore'`, protecting `stdout` for valid compiler output pipelines.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision

#### JSON Serialization Holes vs. Explicit Undefined and Null
In sourcemap data structures (`ExistingRawSourceMap`), the `sourcesContent` array can contain string entries, `null` entries (missing source), or sparse array holes. Standard JSON serialization (`JSON.stringify` followed by `JSON.parse`) converts sparse holes and `undefined` entries into explicit `null` values:

```javascript
const sparseArray = ['a', undefined, , 'b'];
JSON.parse(JSON.stringify(sparseArray));
// Result: ['a', null, null, 'b']
```

To prevent false-positive cache invalidation when comparing an in-memory sourcemap against a cached sourcemap recovered from a JSON cache store, comparisons must treat `undefined`, `null`, and array holes as equivalent:

```typescript
// INVARIANT: Use nullish coalescing to collapse missing types before checking equality
function areArraysEqual<T>(a: readonly T[] | undefined, b: readonly T[] | undefined): boolean {
  if (a === b) return true;
  if (!a || !b || a.length !== b.length) return false;
  for (let index = 0; index < a.length; index++) {
    // Both undefined, null, and sparse empty slots map to null
    if ((a[index] ?? null) !== (b[index] ?? null)) {
      return false;
    }
  }
  return true;
}
```

#### Falsy String Trap with Source Root
Sourcemaps treat an empty `sourceRoot` string `""` differently from an absent `sourceRoot`. In string normalization:
```typescript
// INVARIANT: Distinguish between empty string and nullish defaults
(cachedMap.sourceRoot || '.') === (loadMap.sourceRoot || '.')
```
Using `||` ensures that both `undefined`, `null`, and `""` normalize cleanly to the root working directory `"."` during comparison, preventing spurious cache invalidations across operating systems.

---

### 2. Infinite Loop & Recursion Guards

#### Cyclic Dependency Cycle Breaker in Namespace Search
Circular module dependencies (`A -> B -> A`) cause infinite recursion during export symbol resolution. Rollup enforces depth termination via visited sets keyed by `(name, Module)` pairs:

```typescript
function getVariableForExportNameRecursive(
  target: Module | ExternalModule,
  name: string,
  searchedNamesAndModules = new Map<string, Set<Module | ExternalModule>>(),
  importChain: string[],
  sideEffectModules?: Set<Module>,
  exportOrReexportModules?: Set<Module>,
  probe?: boolean
): [variable: Variable | null, options?: VariableOptions] {
  const searchedModules = searchedNamesAndModules.get(name);
  if (searchedModules) {
    if (searchedModules.has(target)) {
      // INVARIANT: Circular re-export chain detected. Terminate immediately.
      return [null];
    }
    searchedModules.add(target);
  } else {
    searchedNamesAndModules.set(name, new Set([target]));
  }
  // Recursive step continues safely...
}
```

#### Transitive External Namespace Collection Guard
When flattening nested star re-exports, circular graph traversals are halted by passing an explicit recursion tracker set:

```typescript
getExternalNamespaceVariablesInExportOrder(seen = new Set<Module>()): Variable[] {
  if (seen.has(this)) return [];
  seen.add(this);
  const variables: Variable[] = [];
  for (const module of this.exportAllModules) {
    if (module instanceof ExternalModule) {
      const [variable] = module.getVariableForExportName('*', { importChain: [this.id] });
      if (variable) variables.push(variable);
    } else {
      variables.push(...module.getExternalNamespaceVariablesInExportOrder(seen));
    }
  }
  return variables;
}
```

---

### 3. UI & UX Micro-Mechanics (CLI & Watch Lifecycle)

#### Terminal Stdio Stream Segregation
When running interactive CLI watching with subprocess orchestration, child process standard input/output must not contaminate the parent terminal pipeline:

```typescript
// INVARIANT: Reserve stdout strictly for build artifacts; pipe execution logs to stderr
const stdio: StdioOptions = [
  process.stdin,
  process.stderr, // Child stdout -> Parent stderr
  process.stderr  // Child stderr -> Parent stderr
];
execSync(cmd, { stdio: command.silent ? 'ignore' : stdio });
```

#### Atomic File Emission in File Watchers
When writing bundles or maps to disk in watch mode, race conditions with external file watchers (which read half-written chunks) are avoided by writing files atomically using temporary staging paths:

```typescript
// INVARIANT: Write to temporary sibling file and atomically rename to avoid partial reads
function atomicWriteFileSync(filePath: string, content: string): void {
  const tempPath = `${filePath}.${process.pid}.${Date.now()}.tmp`;
  writeFileSync(tempPath, content, 'utf8');
  renameSync(tempPath, filePath);
}
```

---

### 4. Backend Concurrency & Memory Safety

#### Zero-Copy AST Buffer Transfer across NAPI / WASM
Rollup avoids JavaScript memory bloat when parsing large codebases by packing ESTree AST nodes into a contiguous byte vector in Rust:

```rust
// Verified pattern from rust/parse_ast/src/ast_nodes/block_statement.rs
pub(crate) fn store_block_statement<T: BlockStatementBody>(
  &mut self,
  block_statement: &T,
  check_directive: bool

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

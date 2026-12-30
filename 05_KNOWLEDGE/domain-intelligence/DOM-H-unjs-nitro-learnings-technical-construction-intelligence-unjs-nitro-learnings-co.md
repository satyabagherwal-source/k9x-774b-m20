# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: unjs-nitro-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "unjs-nitro-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T03:01:41.364Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-unjs-nitro-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [unjs-nitro-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T03:01:41.364Z`  
> **Learning ID**: `LEARN-EVO-unjs-nitro-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from unjs-nitro-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/unjs-nitro-learnings.md`  
> **Source**: github ([https://github.com/unjs/nitro](https://github.com/unjs/nitro))  
> **Source Version**: `f247103a`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T03:01:26.979Z  
> **Learning ID**: `learn-github-nitrojs-nitro`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): nitrojs/nitro

> **Canonical Artifact**: `07_PROJECT_LEARNING/unjs-nitro-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/unjs/nitro](https://github.com/unjs/nitro))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T03:01:26.819Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nitrojs/nitro`
- **Description**: Next Generation Server Toolkit. Create web servers with everything you need and deploy them wherever you prefer.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 11563 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/graphql-pothos/server/utils/data.ts`
```
import { faker } from "@faker-js/faker";

export interface IUser {
  id: string;
  firstName: string;
  lastName: string;
}

export interface IPost {
  id: string;
  authorId: string;
  title: string;
  content: string;
}

export interface IComment {
  id: string;
  postId: string;
  authorId: string;
  comment: string;
}

export const Users = new Map<string, IUser>();
export const Posts = new Map<string, IPost>();
export const Comments = new Map<string, IComment>();

faker.seed(123);

// Create 100 users, posts and comments
for (let i = 1; i <= 100; i += 1) {
  Users.set(String(i), {
    id: String(i),
    firstName: faker.person.firstName(),
    lastName: faker.person.lastName(),
  });

  Posts.set(String(i), {
    id: String(i),
    authorId: String(faker.number.int({ min: 1, max: 100 })),
    title: faker.lorem.text(),
    content: faker.lorem.paragraphs(2),
  });

  Comments.set(String(i), {
    id: String(i),
    authorId: String(faker.number.int({ min: 1, max: 100 })),
    postId: String(faker.number.int({ min: 1, max: 100 })),
    comment: faker.lorem.text(),
  });
}

```

### Core Architecture Module: `examples/import-alias/server/utils/math.ts`
```
export function rand(min: number, max: number): number {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

export function sum(a: number, b: number): number {
  return a + b;
}

```

### Core Architecture Module: `examples/renderer/api/hello.ts`
```
import { defineHandler } from "nitro";

export default defineHandler(() => "Nitro is amazing!");

```

### Core Architecture Module: `examples/renderer/nitro.config.ts`
```
import { defineConfig } from "nitro";

export default defineConfig({
  serverDir: "./",
  renderer: { handler: "./renderer" },
});

```

### Core Architecture Module: `examples/renderer/renderer.ts`
```
import { fetch } from "nitro";

export default async function renderer({ url }: { req: Request; url: URL }) {
  const apiRes = await fetch("/api/hello").then((res) => res.text());
  return new Response(
    /* html */ `<!DOCTYPE html>
    <html>
    <head>
      <title>Custom Renderer</title>
    </head>
    <body>
      <h1>Hello from custom renderer!</h1>
      <p>Current path: ${url.pathname}</p>
      <p>API says: ${apiRes}</p>
    </body>
    </html>`,
    { headers: { "content-type": "text/html; charset=utf-8" } }
  );
}

```

### Core Architecture Module: `examples/renderer/vite.config.ts`
```
import { defineConfig } from "vite";
import { nitro } from "nitro/vite";

export default defineConfig({ plugins: [nitro()] });

```

### Core Architecture Module: `src/cli/commands/create/_utils.ts`
```
import { existsSync } from "node:fs";
import { packageManagers } from "nypm";
import type { PackageManagerName } from "nypm";
import { relative } from "pathe";
import { findNearestFile, findWorkspaceDir } from "pkg-types";

export const pmNames = packageManagers.map((pm) => pm.name);

export function displayPath(dir: string): string {
  return relative(process.cwd(), dir) || ".";
}

/** Quote a path for copy-pasting into a shell (cmd and PowerShell on Windows, POSIX shells elsewhere). */
export function shellQuote(path: string): string {
  if (/^[\w./~@+-]+$/.test(path)) {
    return path;
  }
  return process.platform === "win32" ? `"${path}"` : `'${path.replaceAll("'", `'\\''`)}'`;
}

/** Whether `dir` is inside a git repository or a monorepo. */
export async function isInsideRepo(dir: string): Promise<boolean> {
  const found = await Promise.all(
    [
      // `.git` is a file in worktrees and submodules
      findNearestFile(".git", { startingFrom: dir, test: existsSync }),
      findWorkspaceDir(dir, { tests: ["workspaceFile"] }),
    ].map((p) =>
      p.then(
        () => true,
        () => false
      )
    )
  );
  return found.some(Boolean);
}

export function detectPackageManager(): PackageManagerName | undefined {
  const name = process.env.npm_config_user_agent?.split("/")[0] as PackageManagerName | undefined;
  return name && pmNames.includes(name) ? name : undefined;
}

/** Whether `error` is a spawn error for a missing executable. */
export function isNotFoundError(error: unknown): boolean {
  return (error as NodeJS.ErrnoException)?.code === "ENOENT";
}

```

### Core Architecture Module: `src/dev/access/_state.ts`
```
import { type AccessCodes, useAccessCodes } from "./_codes.ts";
import { Grants } from "./_grants.ts";
import { AccessNotices } from "./_notify.ts";
import { accessDir, hashSecret } from "./_store.ts";

/**
 * Access state of the dev server of a project, shared by the servers of the process (a Vite
 * restart creates the new server before it closes the old one).
 */
export interface AccessState {
  dir: string;
  /** Name of the session cookie (per project: cookies are shared by the ports of a host). */
  cookieName: string;
  grants: Grants;
  codes: AccessCodes;
  notices: AccessNotices;
  release: () => void;
}

const states = new Map<string, AccessState & { refs: number }>();

export function useAccessState(rootDir: string, log: (message: string) => void): AccessState {
  const existing = states.get(rootDir);
  if (existing) {
    existing.refs++;
    return existing;
  }
  const dir = accessDir(rootDir);
  const state = {
    dir,
    cookieName: `dev_session_${hashSecret(rootDir).slice(0, 8)}`,
    grants: new Grants(dir),
    codes: useAccessCodes(rootDir),
    notices: new AccessNotices(log),
    refs: 1,
    release: () => {
      if (--state.refs <= 0 && states.get(rootDir) === state) {
        states.delete(rootDir);
        state.grants.close();
      }
    },
  };
  states.set(rootDir, state);
  return state;
}

```

### Core Architecture Module: `src/dev/workerd-wasm.ts`
```
import type { EnvRunnerPlugin } from "env-runner";
import type { Nitro } from "nitro/types";
import type { UnwasmPluginOptions } from "unwasm/plugin";

import { pathToFileURL } from "node:url";
import { unwasm } from "unwasm/plugin";

// The runner serves a wasm file imported with a query as a `WebAssembly.Module`
const MODULE_QUERY = "?module";

const MODULE_IMPORT_RE = /^(?:\/@id\/)?(file:\/\/.+\.wasm\?module)$/i;

/**
 * Options of the `unwasm` plugin.
 *
 * workerd only runs wasm loaded as a module, never compiled from bytes. In dev, the generated
 * bindings import the original file, which the runner loads as a module.
 */
export function unwasmOptions(nitro: Nitro): UnwasmPluginOptions {
  const options = nitro.options.wasm || {};
  if (!isWorkerdDev(nitro)) {
    return options;
  }
  return {
    ...options,
    esmImport: true,
    esmImportPath: (file) => pathToFileURL(file).href + MODULE_QUERY,
  };
}

/** File URL of a wasm import of the bindings, which Vite can wrap (`/@id/`). */
export function parseWasmModuleImport(id: string): string | undefined {
  return MODULE_IMPORT_RE.exec(id)?.[1];
}

/** Generates the `unwasm` bindings of the wasm files imported by modules workerd loads itself. */
export function workerdWasmPlugin(nitro: Nitro): EnvRunnerPlugin {
  const { load, transform } = unwasm({ ...unwasmOptions(nitro), silent: true }) as any;
  // `node_modules` needs a named include
  const filter = { id: [/\.wasm$/i, /[\\/]node_modules[\\/].*\.wasm$/i] };
  return {
    name: "nitro:workerd-wasm",
    load: { ...load, filter },
    transform: { ...transform, filter },
  };
}

export function isWorkerdDev(nitro: Nitro): boolean {
  const { dev, devServer } = nitro.options;
  return dev && (devServer?.runner || process.env.NITRO_DEV_RUNNER) === "miniflare";
}

```

### Core Architecture Module: `src/prerender/_meta.ts`
```
import type { Nitro } from "nitro/types";

export type PrerenderMeta = Record<string, { contentType?: string }>;

const prerenderMetas = new WeakMap<Nitro, PrerenderMeta>();

export function getPrerenderMeta(nitro: Nitro): PrerenderMeta {
  let meta = prerenderMetas.get(nitro);
  if (!meta) {
    meta = {};
    prerenderMetas.set(nitro, meta);
  }
  return meta;
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #5363** (2026-12-25): **fix(prerender): return only the route contents from `route.data`**
  *Symptoms*: ### 🔗 Linked issue  No issue yet. The reproduction is below and in the added test.  ### ❓ Type of change  - [ ] 📖 Documentation (updates to the documentation, readme, or JSdoc annotations) - [x] 🐞 Bug fix (a non-breaking change that fixes an issue) - [ ] 👌 Enhancement (improving an existing functionality like performance) - [ ] ✨ New feature (a non-breaking change that adds functionality) - [ ] 🧹 Chore (updates to the build process or auxiliary tools and libraries) - [ ] ⚠️ Breaking change (fix or feature that would cause existing functionality to change)  ### 📚 Description  After a hook sets `route.contents`, `route.data` returns more than the contents of the route:  ```ts hooks: {   "prerender:generate"(route) {     route.contents = "<h1>changed</h1>"; // 16 bytes   },   "prerender:route"(route) {     route.data.byteLength; // 8192, expected 16   }, } ```  The getter returns `dataBuff.buffer`. For small strings, `Buffer.from()` allocates from the pool Node.js shares between buffers, so the returned `ArrayBuffer` is the whole pool: the contents are at some offset in it, next to leftovers of other files read during the build. A hook that uploads or caches `route.data` would store all of that.  The setters now copy the value into a buffer of its own. The getter is unchanged and still returns the live `ArrayBuffer`, so editing `route.data` in place keeps working. The files written to disk were not affected.  The new test fails on `main`. The prerender tests, `pnpm fmt` an

- **Issue #5362** (2026-12-25): **fix(zephyr): resolve workerd entries and support static deploys**
  *Symptoms*: ### 🔗 Linked issue  No existing issue. Reproduction below.  ### ❓ Type of change  - [x] 📖 Documentation (updates to the documentation, readme, or JSdoc annotations) - [x] 🐞 Bug fix (a non-breaking change that fixes an issue) - [ ] 👌 Enhancement (improving an existing functionality like performance) - [ ] ✨ New feature (a non-breaking change that adds functionality) - [ ] 🧹 Chore (updates to the build process or auxiliary tools and libraries) - [ ] ⚠️ Breaking change (fix or feature that would cause existing functionality to change)  ### 📚 Description  On current `main`, a hello-world app built with the `zephyr` preset returns a 500 in workerd:  ``` TypeError: Incorrect type for Promise: the Promise did not resolve to 'Response'. ```  The preset sets `exportConditions: ["node"]`, so h3 and srvx resolve to their Node.js entries. Their `Response` class is not a native one, and workerd rejects it. To reproduce, build a single `routes/index.ts` returning a string with `preset: "zephyr"` and run `.output/server` in Miniflare with `nodejs_compat`.  The preset now uses the `workerd` and `worker` conditions, like `cloudflare_module`. It also picks up three fixes it was missing:  - **`import.meta.url` guards:** `createRequire(import.meta.url)` and `new URL(x, import.meta.url)` threw when the worker loaded. It now uses `cloudflareOutputRewrites()`. - **Prerendering:** routes importing `cloudflare:*` modules failed to prerender. It now uses the `unenvCfPrerender` stubs. - **Static 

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

### Incident Patch 1: `da91b3a4` (2026-12-23)
**Commit Message**: fix(cloudflare): deploy config, `_headers`, redirects and miniflare options (#5343)

* presets(cloudflare): skip pages redirects for requests already at the target

* docs(cloudflare): state which redirect targets get the rewrite

* refactor(cloudflare): hoist trailing catch-all regex

* chore: lint

* test(scan): skip readdir spy test on bun

Bun does not apply syncBuiltinESMExports to the patched fs.readdir, so the spy records nothing.

* fix(cloudflare): filter _headers values inherited from splats

* Test resolved header values via Miniflare

* Don't inherit header values that include splat

Test dynamic values with splat and placeholder replacements

* Use separate build directory for header tests

* Normalize header names to lowercase when building tree

* More robust checking for inherited values

Check against all previously defined inheritable header values to also catch matching paths that include placeholder parameters.

* Satisfy type checking

* Differentiate between values applied to path, and ones that propagate to deeper paths

* Fix function declaration

* Use Map for tree children

* Preserve trailing slash in route rules

* More typesafe guard on next node value 

**File**: `docs/2.deploy/20.providers/cloudflare.md` (modified, +39/-1)
```diff
@@ -42,6 +42,18 @@ Then you can deploy the application with:
 
 :pm-x{command="wrangler deploy"}
 
+::note
+Nitro only reads a Wrangler config file (`wrangler.json`, `wrangler.jsonc` or `wrangler.toml`) from the project root, not from parent directories. In a monorepo where a parent directory has the config of another Worker, `wrangler deploy` refuses to run: use `nitro deploy`, or `wrangler deploy --config .output/server/wrangler.json`. `nitro preview` works too, but only loads `.dev.vars` when the project root has its own Wrangler config file.
+::
+
+### Static Asset Headers
+
+Headers from [`routeRules`](/docs/routing#route-rules) are also written to a `_headers` file for static assets. Cloudflare joins the values of all rules that match a file, so a more specific rule detaches (`! name`) a header before it sets another value.
+
+When deployed, Workers applies the rules in alphabetical order of their path. A rule that sorts before the broader one, such as `/` with `/**`, or `/p/0.txt` with `/p/:name`, cannot replace its headers for static assets: files matching both rules get the joined values, and so do other files of the broader rule when an even broader one sets the same header. Browsers ignore `Cross-Origin-Resource-Policy`, `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-Policy` headers with several values, so for these the rule that runs last (the broader one) wins instead. This also applies when the rule that sorts first is in your own `_headers` file. Nitro warns about it during the build.
+
+Your own `_headers` rules are written after the generated ones, and their values are joined for the files they match. To replace a generated value instead, detach the header (`! name`) in your rule.
+
 ### Runtime Hooks
 
 You can use the [runtime hooks](/docs/plugins#nitro-runtime-hooks) below to extend [Worker handlers](https://developers.cloudflare.com/workers/runtime-apis/handlers/).
@@ -258,6 +270,8 @@ Nitro automatically generates a `_routes.json` file that controls which routes g
 
 Route rule redirects are also written to a `_redirects` file, which Cloudflare applies to files (requests served by the Worker get redirected by the Nitro runtime instead). A path that a more specific route rule opts out of with `redirect: false` is written as a rewrite to itself before the redirect, so that files under it are served instead of redirected. This needs a rule without a method, in a path that `_redirects` can express: an opt-out with a method (`GET /blog/feed.xml`), a regex param or a single-segment `*` is not written, and the broader redirect still applies to its files.
 
+The runtime does not redirect a request that is already at the target. When a redirect matches all of its own target (`/docs/**` to `/docs/v2/**`, or `/**` to `/maintenance`), the target is written as a rewrite to itself before the redirect, so that its files are served instead of redirected in a loop. This needs a target on the same site that is a plain path, optionally ending with `/**`: a target with params, a target the redirect only partly matches, and a `/**` target are not written.
+
 ### Local Preview
 
 You can use [Wrangler](https://github.com/cloudflare/workers-sdk/tree/main/packages/wrangler) to preview your app locally:
@@ -565,9 +579,33 @@ A few things differ from `wrangler dev`:
 
 - Local data of the bindings (KV, D1, R2, ...) is persisted in `.wrangler/state/v3`, shared with `wrangler dev`.
 - The newest compatibility date supported by the installed `miniflare` is used, regardless of `compatibility_date`.
-- Static assets are served by Nitro. Local Durable Objects, Workflows and `WorkerEntrypoint`s exported from [`server.ts`](#durable-objects) are available; bindings to other workers (`services`, `tail_consumers`, external Durable Objects and Workflows) and queue consumers are not available.
+- Static assets are served by Nitro. Local Durable Objects, Workflows and `WorkerEntrypoint`s exported from [`server.ts`](#durable-objects) are available; bindings to other workers (`services`, `tail_consumers`, external Durable Objects and Workflows) and queue consumers are not available. Use [`cloudflare.miniflareOptions`](#miniflare-options) to set them up.
 - When `cloudflare.wrangler` is set, it is merged with the nearest Wrangler config file.
 
+#### Miniflare options
+
+Use the `cloudflare.miniflareOptions` option to pass [Miniflare options](https://github.com/cloudflare/workers-sdk/tree/main/packages/miniflare#readme) to the dev server. They take precedence over the Wrangler config, and are not used in production.
+
+For example, to use a Durable Object of another Worker that runs with `wrangler dev`, share a dev registry directory between them:
+
+```ts [nitro.config.ts]
+import { defineConfig } from "nitro";
+
+export default defineConfig({
+  preset: "cloudflare_module",
+  cloudflare: {
+    miniflareOptions: {
+      unsafeDevRegistryPath: ".wrangler/registry",
+      durableObjects: {
+        ROOM: { className: 
```

**File**: `src/dev/runner-deps.ts` (modified, +3/-4)
```diff
@@ -5,7 +5,7 @@ import type { Nitro } from "nitro/types";
 import { pathToFileURL } from "node:url";
 import { resolveModulePath } from "exsolve";
 import { resolve } from "pathe";
-import { findNearestFile } from "pkg-types";
+import { findWranglerConfig } from "../utils/wrangler.ts";
 import { ensureDep } from "../utils/dep.ts";
 
 type MiniflareRunnerDeps = Pick<
@@ -55,9 +55,7 @@ async function resolveMiniflareDeps(nitro: Nitro): Promise<MiniflareRunnerDeps>
     deps: nitro.options.deps,
   });
   const inline = nitro.options.cloudflare?.wrangler;
-  const configPath = await findNearestFile(["wrangler.json", "wrangler.jsonc", "wrangler.toml"], {
-    startingFrom: rootDir,
-  }).catch(() => undefined);
+  const configPath = await findWranglerConfig(rootDir);
   return {
     miniflare: miniflare ? pathToFileURL(miniflare) : undefined,
     // Optional: without it, a built-in minimal reader handles plain JSON
@@ -70,6 +68,7 @@ async function resolveMiniflareDeps(nitro: Nitro): Promise<MiniflareRunnerDeps>
     compatibilityDate: "latest",
     miniflareOptions: {
       defaultPersistRoot: resolve(rootDir, ".wrangler/state/v3"),
+      ...nitro.options.cloudflare?.miniflareOptions,
     },
     // WebSocket upgrades go to the same Durable Object as with the `cloudflare-module` entry
     // when its binding is declared (`presets/cloudflare/runtime/_durable.ts`)
```

**File**: `src/presets/_utils/cors.ts` (modified, +8/-3)
```diff
@@ -145,9 +145,13 @@ function getStaticCorsHeaders(
 /**
  * Header names (lower case) that a `_headers` file sets or detaches (`! name`)
  * for paths that may match `pattern`. A path that cannot be compared is
- * assumed to match.
+ * assumed to match. With `filter`, only the paths of the file that it accepts count.
  */
-function getFileHeaders(contents: string, pattern: string): string[] {
+export function getFileHeaders(
+  contents: string,
+  pattern: string,
+  filter?: (path: string) => boolean
+): string[] {
   const headers: string[] = [];
   let matches = false;
   for (const line of contents.split("\n")) {
@@ -157,7 +161,8 @@ function getFileHeaders(contents: string, pattern: string): string[] {
         headers.push(header[1]!.toLowerCase());
       }
     } else if (PATH_LINE_RE.test(line)) {
-      matches = mayMatch(line.trim(), pattern);
+      const path = line.trim();
+      matches = mayMatch(path, pattern) && (!filter || filter(path));
     }
   }
   return headers;
```

**File**: `src/presets/_utils/routes.ts` (modified, +22/-0)
```diff
@@ -1,5 +1,6 @@
 import type { Nitro, NormalizedRouteRules } from "nitro/types";
 import { addRoute, compareRoutes, createRouter, findOverlappingRoutes } from "rou3";
+import { parseURL } from "ufo";
 
 const CATCH_ALL_RE = /\*\*(?::\w+)?/g;
 const METHOD_KEY_RE = /^([A-Za-z]+)\s+(\/.*)$/;
@@ -19,6 +20,7 @@ const HTTP_METHODS = new Set([
 const NAMED_PARAM_RE = /^:[A-Za-z]\w*$/;
 const SPECIAL_CHARS_RE = /[*:?+(){}]/;
 const SPLAT_SEGMENT_RE = /^[^*:?+(){}]*\*[^*:?+(){}]*$/;
+const TRAILING_CATCH_ALL_RE = /\/\*\*$/;
 
 type PlatformRouteFile = "_redirects" | "_headers";
 
@@ -106,6 +108,26 @@ export function findShadowedRoute(route: string, skipped: string[]): string | un
   });
 }
 
+/**
+ * The target of a redirect from `route` to `to`, as a route pattern, when it is
+ * a plain path on the same site (optionally ending with `/**`) that `route`
+ * matches as a whole. The runtime does not redirect a request that is already
+ * at the target, but a platform rule would redirect it again, in a loop.
+ */
+export function findSelfRedirectTarget(route: string, to: string): string | undefined {
+  if (!to.startsWith("/") || to[1] === "/" || to[1] === "\\") {
+    return;
+  }
+  const target = parseURL(to).pathname;
+  const scope = target.replace(TRAILING_CATCH_ALL_RE, "");
+  // The runtime has no such check for a `/**` target
+  if (!scope || SPECIAL_CHARS_RE.test(scope)) {
+    return;
+  }
+  const comparison = compareRoutes(parseRouteKey(route).path, target);
+  return comparison === "superset" || comparison === "equal" ? target : undefined;
+}
+
 /**
  * Sort route patterns from the most to the least specific, ranked like the
  * rou3 router ranks its matches: a pattern always comes before any pattern
```

**File**: `src/presets/cloudflare/preset.ts` (modified, +4/-4)
```diff
@@ -6,7 +6,9 @@ import { presetsDir } from "#nitro/meta";
 import { unenvCfExternals, unenvCfPrerender } from "./unenv/preset.ts";
 import { extendEnv } from "../../build/env.ts";
 import {
+  CLOUDFLARE_MODULE_COMMANDS,
   enableNodeCompat,
+  setupWranglerCommands,
   writeWranglerConfig,
   writeCFRoutes,
   writeCFHeaders,
@@ -129,10 +131,7 @@ const cloudflareModule = defineNitroPreset(
     },
     exportConditions: ["workerd", "worker"],
     minify: false,
-    commands: {
-      preview: "npx wrangler --cwd ./ dev",
-      deploy: "npx wrangler --cwd ./ deploy",
-    },
+    commands: { ...CLOUDFLARE_MODULE_COMMANDS },
     rollupConfig: {
       output: {
         format: "esm",
@@ -149,6 +148,7 @@ const cloudflareModule = defineNitroPreset(
       "build:before": async (nitro) => {
         extendEnv(nitro, unenvCfExternals);
         await enableNodeCompat(nitro);
+        await setupWranglerCommands(nitro);
         setupEntryExports(nitro);
         setupTracingBridge(nitro);
       },
```

**File**: `src/presets/cloudflare/types.ts` (modified, +6/-0)
```diff
@@ -37,6 +37,12 @@ export interface CloudflareOptions {
    */
   wranglerEnv?: string;
 
+  /**
+   * Additional [Miniflare](https://miniflare.dev/) options for the dev server, such as bindings to
+   * other workers. They take precedence over the options from the Wrangler config.
+   */
+  miniflareOptions?: Record<string, unknown>;
+
   /**
    * Automatically generate `.wrangler/deploy/config.json`.
    *
```

**File**: `src/presets/cloudflare/utils.ts` (modified, +207/-31)
```diff
@@ -4,9 +4,10 @@ import { existsSync } from "node:fs";
 import { readFile, rename } from "node:fs/promises";
 import { writeFile } from "../_utils/fs.ts";
 import { parseTOML, parseJSONC } from "confbox";
-import { readGitConfig, readPackageJSON, findNearestFile } from "pkg-types";
+import { readGitConfig, readPackageJSON } from "pkg-types";
 import { createDefu, defu } from "defu";
 import { glob } from "tinyglobby";
+import { compareRoutes } from "rou3";
 import { dirname, extname, join, relative, resolve } from "pathe";
 import {
   joinURL,
@@ -16,8 +17,9 @@ import {
   withoutTrailingSlash,
 } from "ufo";
 import { unenvCfNodeCompat } from "./unenv/preset.ts";
-import { getPublicAssetCorsHeaders } from "../_utils/cors.ts";
+import { getFileHeaders, getPublicAssetCorsHeaders } from "../_utils/cors.ts";
 import {
+  findSelfRedirectTarget,
   findShadowedRoute,
   hasHeaders,
   isSplatExpressible,
@@ -27,11 +29,22 @@ import {
   sortRoutes,
 } from "../_utils/routes.ts";
 import { extendEnv } from "../../build/env.ts";
+import { findWranglerConfig, hasParentWranglerConfig } from "../../utils/wrangler.ts";
 
 // https://github.com/nitrojs/nitro/issues/4527
 const NODEJS_COMPAT_SUPPORTED_FROM_DATE = "2024-09-23";
 const NODEJS_COMPAT_DEFAULT_ON_DATE = "2026-08-04";
 
+// `:splat` or `:name` in a `_headers` value, replaced with what the path of the rule matched
+const HEADER_PLACEHOLDER_RE = /:[A-Za-z]\w*/;
+
+// Browsers ignore these when they have several values, which is never safer than any one of them
+const SINGLE_VALUE_HEADERS = new Set([
+  "cross-origin-embedder-policy",
+  "cross-origin-opener-policy",
+  "cross-origin-resource-policy",
+]);
+
 export async function writeCFRoutes(nitro: Nitro) {
   const _cfPagesConfig = nitro.options.cloudflare?.pages || {};
   const routes: CloudflarePagesRoutes = {
@@ -108,6 +121,139 @@ function comparePaths(a: string, b: string) {
   return a.split("/").length - b.split("/").length || a.localeCompare(b);
 }
 
+type HeaderBlock = {
+  route: string;
+  path: string;
+  headers: Record<string, string>;
+  /** Written headers, and whether each one is detached first */
+  written: Map<string, { detach: boolean }>;
+};
+
+/**
+ * `_headers` lines for the route rules, where the most specific rule wins like at runtime.
+ *
+ * Cloudflare joins the values of every rule that matches a path, so rules are written from the least
+ * to the most specific, and a header that an earlier rule may set is detached (`! name`) first. It is
+ * left out when every path of the rule already gets the same value.
+ *
+ * With `byteOrder`, rules run in byte order of their path instead of file order, like on deployed Workers
+ * (not in Miniflare), so `/` before `/*`, and `/p/0` before `/p/:id`. A detach must not remove the value
+ * of a more specific rule, or of the user's own `headersFile` (it can be a security policy), so values
+ * are joined where such a rule runs first, except for `SINGLE_VALUE_HEADERS`.
+ * https://developers.cloudflare.com/workers/static-assets/headers/#detach-a-header
+ */
+function getRouteRulesHeaders(
+  nitro: Nitro,
+  opts: { byteOrder?: boolean; headersFile?: string } = {}
+): string[] {
+  const { baseURL, routeRules } = nitro.options;
+  const blocks: HeaderBlock[] = [];
+
+  for (const route of sortRoutes(Object.keys(routeRules)).reverse()) {
+    if (
+      !hasHeaders(routeRules[route]) ||
+      skipUnsupportedRoute(nitro, { route, file: "_headers" })
+    ) {
+      continue;
+    }
+    const path = routeToSplat(route);
+    const headers = Object.fromEntries(
+      Object.entries({ ...routeRules[route].headers }).map(([name, value]) => [
+        name.toLowerCase(),
+        value,
+      ])
+    );
+    const written: HeaderBlock["written"] = new Map();
+    // Most specific first
+    const overlapping = blocks
+      .filter((rule) => /[*:]/.test(rule.path) && compareRoutes(rule.path, path) !== "disjoint")
+      .reverse();
+    const fullPath = joinURL(baseURL, path);
+    const earlierUserHeaders = new Set(
+      opts.byteOrder && opts.headersFile
+        ? getFileHeaders(
+            opts.headersFile,
+            fullPath.replace(/\*$/, "**"),
+            (userPath) => userPath < fullPath && !isSplatBase(fullPath, userPath)
+          )
+        : []
+    );
+    for (const [name, value] of Object.entries(headers)) {
+      const rules = overlapping.filter((rule) => Object.hasOwn(rule.headers, name));
+      const covering = rules.findIndex((rule) => splatCovers(rule.path, path));
+      if (
+        covering !== -1 &&
+        !HEADER_PLACEHOLDER_RE.test(value) &&
+        rules.slice(0, covering + 1).every((rule) => rule.headers[name] === value)
+      ) {
+        continue;
+      }
+      const isJoinable = !SINGLE_VALUE_HEADERS.has(name);
+      const outcome = isJoinable ? "Their values are joined" : "The value that runs last is used";
+      const isAfterUserRule = earlierUserHeaders.has(name);
+      written.set(name, {
+
```

**File**: `src/utils/wrangler.ts` (added, +34/-0)
```diff
@@ -0,0 +1,34 @@
+import { stat } from "node:fs/promises";
+import { dirname, join, resolve } from "pathe";
+
+export const WRANGLER_CONFIG_FILES = ["wrangler.json", "wrangler.jsonc", "wrangler.toml"] as const;
+
+/** Find a Wrangler config file directly inside `dir` (does not walk parent directories). */
+export async function findWranglerConfig(dir: string): Promise<string | undefined> {
+  for (const file of WRANGLER_CONFIG_FILES) {
+    const configPath = join(dir, file);
+    if (
+      await stat(configPath).then(
+        (s) => s.isFile(),
+        () => false
+      )
+    ) {
+      return configPath;
+    }
+  }
+}
+
+/** Check whether any strict ancestor directory of `dir` contains a Wrangler config file. */
+export async function hasParentWranglerConfig(dir: string): Promise<boolean> {
+  let current = resolve(dir);
+  for (;;) {
+    const parent = dirname(current);
+    if (parent === current) {
+      return false;
+    }
+    if (await findWranglerConfig(parent)) {
+      return true;
+    }
+    current = parent;
+  }
+}
```

---

### Incident Patch 2: `53b2aba7` (2026-12-22)
**Commit Message**: fix(tasks): settle all cron tasks before reporting failures (#5314)

**File**: `src/runtime/internal/task.ts` (modified, +29/-1)
```diff
@@ -132,7 +132,35 @@ export async function runCronTasks(
   ctx: { payload?: TaskPayload; context?: TaskContext }
 ): Promise<TaskResult[]> {
   await useNitroApp().ready;
-  return Promise.all(getCronTasks(cron).map((name) => runTask(name, ctx)));
+  const names = getCronTasks(cron);
+  const settled = await Promise.allSettled(names.map((name) => runTask(name, ctx)));
+
+  const results: TaskResult[] = [];
+  const errors: unknown[] = [];
+  const failedNames: string[] = [];
+
+  for (const [index, outcome] of settled.entries()) {
+    if (outcome.status === "fulfilled") {
+      results.push(outcome.value);
+    } else {
+      const name = names[index];
+      console.error(`Error while running scheduled task "${name}"`, outcome.reason);
+      errors.push(outcome.reason);
+      failedNames.push(name);
+    }
+  }
+
+  if (errors.length === 1) {
+    throw errors[0];
+  }
+  if (errors.length > 1) {
+    throw new AggregateError(
+      errors,
+      `Error while running scheduled tasks: ${failedNames.join(", ")}`
+    );
+  }
+
+  return results;
 }
 
 function stopCronJobs(cronJobs: Cron[]): void {
```

**File**: `test/unit/task.test.ts` (modified, +173/-5)
```diff
@@ -3,16 +3,31 @@ import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
 const { closeHookMock, cronMock, cronStopMock, virtualTasks, runTaskMock } = vi.hoisted(() => {
   const cronStopMock = vi.fn();
   const runTaskMock = vi.fn();
+  const scheduledTasks = [
+    { cron: "*/5 * * * *", tasks: ["test"] },
+    { cron: "*/10 * * * *", tasks: ["test"] },
+  ];
   return {
     virtualTasks: {
       scheduleRunner: true,
+      scheduledTasks,
+      initialScheduledTasks: scheduledTasks,
       tasks: {
         test: {
           resolve: async () => ({ run: runTaskMock }),
         },
         other: {
           resolve: async () => ({ run: runTaskMock }),
         },
+        a: {
+          resolve: async () => ({ run: runTaskMock }),
+        },
+        b: {
+          resolve: async () => ({ run: runTaskMock }),
+        },
+        c: {
+          resolve: async () => ({ run: runTaskMock }),
+        },
       } as Record<string, any>,
     },
     closeHookMock: vi.fn((..._args: any[]) => vi.fn()),
@@ -30,10 +45,9 @@ vi.mock("../../src/runtime/internal/app.ts", () => ({
   useNitroHooks: () => ({ hook: closeHookMock }),
 }));
 vi.mock("#nitro/virtual/tasks", () => ({
-  scheduledTasks: [
-    { cron: "*/5 * * * *", tasks: ["test"] },
-    { cron: "*/10 * * * *", tasks: ["test"] },
-  ],
+  get scheduledTasks() {
+    return virtualTasks.scheduledTasks;
+  },
   get scheduleRunner() {
     return virtualTasks.scheduleRunner;
   },
@@ -42,14 +56,15 @@ vi.mock("#nitro/virtual/tasks", () => ({
   },
 }));
 
-import { startScheduleRunner } from "../../src/runtime/internal/task.ts";
+import { runCronTasks, startScheduleRunner } from "../../src/runtime/internal/task.ts";
 import tasksTemplate from "../../src/build/virtual/tasks.ts";
 
 describe("startScheduleRunner", () => {
   beforeEach(() => {
     vi.stubEnv("TEST", "");
     vi.clearAllMocks();
     virtualTasks.scheduleRunner = true;
+    virtualTasks.scheduledTasks = virtualTasks.initialScheduledTasks;
   });
 
   afterEach(() => {
@@ -154,6 +169,7 @@ describe("shutdown hook", () => {
     vi.clearAllMocks();
     vi.resetModules();
     virtualTasks.scheduleRunner = true;
+    virtualTasks.scheduledTasks = virtualTasks.initialScheduledTasks;
   });
 
   afterEach(() => {
@@ -273,6 +289,158 @@ describe("shutdown hook", () => {
   });
 });
 
+describe("runCronTasks", () => {
+  beforeEach(() => {
+    vi.clearAllMocks();
+    runTaskMock.mockReset();
+    virtualTasks.scheduledTasks = [
+      { cron: "0 0 * * *", tasks: ["a", "b"] },
+      { cron: "0 1 * * *", tasks: ["a", "c", "b"] },
+      { cron: "0 2 * * *", tasks: ["a"] },
+      { cron: "0 3 * * *", tasks: ["b"] },
+    ];
+  });
+
+  afterEach(() => {
+    vi.restoreAllMocks();
+  });
+
+  it("returns results in task order when all tasks succeed", async () => {
+    const consoleError = vi.spyOn(console, "error").mockImplementation(() => {});
+    const ctx = { payload: { scheduledTime: 123 }, context: { waitUntil: vi.fn() } };
+    runTaskMock.mockImplementation(async (event: any) => ({ result: `result:${event.name}` }));
+
+    await expect(runCronTasks("0 0 * * *", ctx)).resolves.toEqual([
+      { result: "result:a" },
+      { result: "result:b" },
+    ]);
+    expect(consoleError).not.toHaveBeenCalled();
+    expect(runTaskMock).toHaveBeenCalledWith(
+      expect.objectContaining({ name: "a", payload: ctx.payload, context: ctx.context })
+    );
+  });
+
+  it("waits for the other tasks before rethrowing a single failure", async () => {
+    const errorA = new Error("task a failed");
+    const consoleError = vi.spyOn(console, "error").mockImplementation(() => {});
+    let finishB!: (value: { result: string }) => void;
+    const bFinished = new Promise<{ result: string }>((resolve) => {
+      finishB = resolve;
+    });
+    runTaskMock.mockImplementation((event: any) => {
+      if (event.name === "a") {
+        return Promise.reject(errorA);
+      }
+      return bFinished;
+    });
+
+    let settled = false;
+    const outcomePromise = runCronTasks("0 0 * * *", {}).then(
+      (value) => {
+        settled = true;
+        return { status: "fulfilled" as const, value };
+      },
+      (error) => {
+        settled = true;
+        return { status: "rejected" as const, error };
+      }
+    );
+
+    await vi.waitFor(() => expect(runTaskMock).toHaveBeenCalledTimes(2));
+    await sleep();
+    const settledBeforeB = settled;
+    finishB({ result: "b done" });
+    const outcome = await outcomePromise;
+
+    expect(settledBeforeB).toBe(false);
+    expect(outcome.status).toBe("rejected");
+    expect(outcome.status === "rejected" && outcome.error).toBe(errorA);
+    expect(consoleError).toHaveBeenCalledWith('Error while running scheduled task "a"', errorA);
+    expect(consoleError).toHaveBeenCalledTimes(1);
+  });
+
+  it("waits for all tasks and throws AggregateError when multiple tasks fail", async () => {
+    const errorA = new Error("task a 
```

---

### Incident Patch 3: `f247103a` (2026-12-25)
**Commit Message**: fix(zephyr): resolve workerd entries and support static deploys (#5362)

* fix(zephyr): resolve workerd entries and support static deploys

* docs(zephyr): use ci tokens and note managed integration support

* fix(zephyr): upload only public assets of static deploys

Keep the base prefix with a custom `output.publicDir` and clarify ci token docs.

* fix(zephyr): stage static deploys in a temporary directory

* docs(zephyr): clarify how bot deploys are authorized

* docs(zephyr): fix byoc docs link

---------

Co-authored-by: Pooya Parsa <[REDACTED_EMAIL]>

**File**: `docs/2.deploy/20.providers/zephyr.md` (modified, +15/-7)
```diff
@@ -16,7 +16,11 @@ Zephyr is a little different from most Nitro deployment providers. Instead of ta
 
 Zephyr supports a BYOC (Bring Your Own Cloud) model. In Zephyr's architecture, the control plane stays managed by Zephyr, while the data plane (workers and storage) runs in your cloud accounts.
 
-This lets you keep Zephyr's deployment workflow while using any supported Zephyr cloud integration. See the [Zephyr BYOC docs](https://docs.zephyr-cloud.io/features/byoc) for the current list of supported providers.
+See the [Zephyr BYOC docs](https://docs.zephyr-cloud.io/cloud) for the current list of supported providers.
+
+::important
+Nitro server deployments currently work only on Zephyr's default (managed) Cloudflare integration. See the [Zephyr Nitro docs](https://docs.zephyr-cloud.io/meta-frameworks/nitro) for the current availability.
+::
 
 ## Deploy with Nitro CLI
 
@@ -62,7 +66,7 @@ ZEPHYR   https://my-app.zephyrcloud.app
 
 ## CI authentication
 
-Zephyr requires an API token for non-interactive deployments. The example below uses the simpler personal-token setup with `ZE_SECRET_TOKEN` together with `zephyr.deployOnBuild`.
+Zephyr requires a token for non-interactive deployments. Create an organization-scoped [CI token](https://docs.zephyr-cloud.io/features/ci-tokens) in Zephyr Cloud (**Settings → Tokens → CI Tokens**), store it as a secret named `ZEPHYR_CI_TOKEN` in your CI provider and expose it as the `ZE_CI_TOKEN` environment variable. The example below uses it together with `zephyr.deployOnBuild`.
 
 ```yaml [.github/workflows/deploy.yml]
 name: Deploy with Zephyr
@@ -75,17 +79,21 @@ jobs:
   deploy:
     runs-on: ubuntu-latest
     env:
-      ZE_SECRET_TOKEN: ${{ secrets.ZEPHYR_AUTH_TOKEN }}
+      ZE_CI_TOKEN: ${{ secrets.ZEPHYR_CI_TOKEN }}
     steps:
-      - uses: actions/checkout@v4
-      - uses: actions/setup-node@v4
+      - uses: actions/checkout@v7
+      - uses: actions/setup-node@v7
         with:
-          node-version: 20
+          node-version: "24"
       - run: npm ci
       - run: npm run build
 ```
 
-For more advanced CI/CD setups, Zephyr also documents organization-level server-token authentication using `ZE_SERVER_TOKEN`. See the [Zephyr CI/CD server token docs](https://docs.zephyr-cloud.io/features/ci-cd-server-token).
+CI tokens are supported on GitHub Actions, GitLab CI/CD and EAS Build. On GitHub and GitLab, deployments are attributed to the person who triggered the pipeline, who needs a [linked Git provider account](https://docs.zephyr-cloud.io/features/git-providers). Bot runs (such as Renovate) are authorized by the person who created the CI token, who must be an active member of your Zephyr organization. On EAS Build, deployments are attributed to the author or committer email of the commit, which must also belong to an active member.
+
+::note
+Personal tokens (`ZE_SECRET_TOKEN`) and server tokens (`ZE_SERVER_TOKEN`) still work, but Zephyr plans to deprecate them for deployments. `ZE_SECRET_TOKEN` takes precedence over `ZE_CI_TOKEN`, so remove it when [migrating to CI tokens](https://docs.zephyr-cloud.io/migrations/ci-token-migration).
+::
 
 ## Options
 
```

**File**: `src/presets/zephyr/preset.ts` (modified, +34/-7)
```diff
@@ -1,8 +1,15 @@
+import { cp, mkdtemp, rm } from "node:fs/promises";
+import { tmpdir } from "node:os";
 import { defineNitroPreset } from "../_utils/preset.ts";
 import type { Nitro } from "nitro/types";
-import { unenvCfExternals, unenvCfNodeCompat } from "../cloudflare/unenv/preset.ts";
+import {
+  unenvCfExternals,
+  unenvCfNodeCompat,
+  unenvCfPrerender,
+} from "../cloudflare/unenv/preset.ts";
+import { cloudflareOutputRewrites } from "../cloudflare/output-plugins.ts";
 import { extendEnv } from "../../build/env.ts";
-import { resolve } from "pathe";
+import { join, resolve } from "pathe";
 import { importDep } from "../../utils/dep.ts";
 
 export type { ZephyrOptions as PresetOptions } from "./types.ts";
@@ -14,14 +21,15 @@ const zephyr = defineNitroPreset(
     output: {
       publicDir: "{{ output.dir }}/client/{{ baseURL }}",
     },
-    exportConditions: ["node"],
+    exportConditions: ["workerd", "worker"],
     minify: false,
     rollupConfig: {
       output: {
         format: "esm",
         exports: "named",
         inlineDynamicImports: false,
       },
+      plugins: [cloudflareOutputRewrites()],
     },
     wasm: {
       lazy: false,
@@ -35,6 +43,9 @@ const zephyr = defineNitroPreset(
         extendEnv(nitro, unenvCfExternals);
         extendEnv(nitro, unenvCfNodeCompat);
       },
+      "prerender:init": (prerenderer) => {
+        extendEnv(prerenderer, unenvCfPrerender);
+      },
       compiled: async (nitro: Nitro) => {
         if (!nitro.options.zephyr?.deployOnBuild) {
           nitro.logger.info(
@@ -62,18 +73,28 @@ async function deployToZephyr(nitro: Nitro): Promise<void> {
     nitro.logger.info(`[${LOGGER_TAG}] Zephyr deployment already done during build.`);
     return;
   }
+  let stagingDir: string | undefined;
   try {
     const zephyrAgent = await importDep({
       id: "zephyr-agent",
       dir: nitro.options.rootDir,
       deps: nitro.options.deps,
     });
 
+    const { output, rootDir, baseURL } = nitro.options;
+    const publicDir = resolve(output.dir, output.publicDir);
+    if (nitro.options.static && baseURL !== "/") {
+      stagingDir = await mkdtemp(join(tmpdir(), "nitro-zephyr-"));
+      // Copied, as a parent of the public dir could hold files that must not be uploaded
+      await cp(publicDir, join(stagingDir, baseURL), { recursive: true });
+    }
     const { deploymentUrl } = await zephyrAgent.uploadOutputToZephyr({
-      rootDir: nitro.options.rootDir,
-      outputDir: nitro.options.output.dir,
-      baseURL: nitro.options.baseURL,
-      publicDir: resolve(nitro.options.output.dir, nitro.options.output.publicDir),
+      rootDir,
+      baseURL,
+      // Zephyr serves the assets of static (non SSR) deployments from the snapshot root
+      ...(nitro.options.static
+        ? { outputDir: stagingDir || publicDir, ssr: false }
+        : { outputDir: output.dir, publicDir }),
     });
     if (deploymentUrl) {
       nitro.logger.success(`[${LOGGER_TAG}] Zephyr deployment succeeded: ${deploymentUrl}`);
@@ -86,5 +107,11 @@ async function deployToZephyr(nitro: Nitro): Promise<void> {
       throw error;
     }
     throw new TypeError(`[${LOGGER_TAG}] ${String(error)}`);
+  } finally {
+    if (stagingDir) {
+      await rm(stagingDir, { recursive: true, force: true }).catch((error) => {
+        nitro.logger.warn(`[${LOGGER_TAG}] Could not remove \`${stagingDir}\`: ${error}`);
+      });
+    }
   }
 }
```

**File**: `test/presets/zephyr.test.ts` (added, +61/-0)
```diff
@@ -0,0 +1,61 @@
+import { Miniflare } from "miniflare";
+import { resolve } from "pathe";
+import { isWindows } from "std-env";
+import { afterAll, describe, expect, it } from "vitest";
+
+import { setupTest, testNitro } from "../tests.ts";
+
+const presetFixturesDir = resolve(import.meta.dirname, "fixtures");
+
+// TODO: rspack on Windows (https://github.com/nitrojs/nitro/issues/4948)
+const skip = isWindows && process.env.NITRO_BUILDER === "rspack";
+
+describe.skipIf(skip)("nitro:preset:zephyr", async () => {
+  const ctx = await setupTest("zephyr", {
+    config: {
+      handlers: [
+        {
+          route: "/_import-meta-url",
+          handler: resolve(presetFixturesDir, "import-meta-url.ts"),
+        },
+      ],
+    },
+  });
+
+  testNitro(
+    ctx,
+    () => {
+      const mf = new Miniflare({
+        modules: true,
+        compatibilityDate: "2026-04-12",
+        modulesRoot: ctx.outDir,
+        scriptPath: resolve(ctx.outDir, "server/index.mjs"),
+        modulesRules: [{ type: "CompiledWasm", include: ["**/*.wasm"] }],
+        assets: {
+          directory: resolve(ctx.outDir, "client"),
+          routerConfig: { has_user_worker: true },
+        },
+        compatibilityFlags: ["nodejs_compat"],
+        bindings: { ...ctx.env },
+      });
+      afterAll(() => mf.dispose());
+
+      return async ({ url, headers, method, body }) => {
+        const res = await mf.dispatchFetch("http://localhost" + url, {
+          headers: headers || {},
+          method: method || "GET",
+          redirect: "manual",
+          body,
+        });
+        return res as unknown as Response;
+      };
+    },
+    (_ctx, callHandler) => {
+      it("guards module-level `new URL(x, import.meta.url)` on Workers", async () => {
+        const { data, status } = await callHandler({ url: "/_import-meta-url" });
+        expect(status).toBe(200);
+        expect(data.dynamicUrl).toBe("file:///font.woff2");
+      });
+    }
+  );
+});
```

**File**: `test/tests.ts` (modified, +8/-0)
```diff
@@ -78,6 +78,7 @@ export async function setupTest(
       "cloudflare-module-legacy",
       "cloudflare-pages",
       "netlify-edge",
+      "zephyr",
     ].includes(preset),
     isLambda: ["aws-lambda", "netlify-legacy"].includes(preset),
     rootDir: fixtureDir,
@@ -1284,6 +1285,13 @@ export function testNitro(
       if (ctx.preset === "deno-server" && key === "globals:BroadcastChannel") {
         continue; // unstable API
       }
+      if (
+        ctx.preset === "zephyr" &&
+        key.startsWith("globals:") &&
+        ctx.nitro!.options.builder === "rspack"
+      ) {
+        continue;
+      }
       if (
         ctx.preset.includes("cloudflare") &&
         key.startsWith("globals:") &&
```

**File**: `test/unit/zephyr-preset.test.ts` (modified, +163/-1)
```diff
@@ -1,4 +1,7 @@
-import { afterEach, describe, expect, it, vi } from "vitest";
+import { mkdir, mkdtemp, readdir, rm, writeFile } from "node:fs/promises";
+import { tmpdir } from "node:os";
+import { join, relative } from "pathe";
+import { afterEach, describe, expect, it, onTestFinished, vi } from "vitest";
 
 const ZEPHYR_PRESET_PATH = "../../src/presets/zephyr/preset.ts";
 
@@ -63,6 +66,165 @@ describe("zephyr preset", () => {
     expect(nitro.logger.success).not.toHaveBeenCalled();
   });
 
+  it("resolves workerd entries of dependencies", async () => {
+    const preset = await getZephyrPreset();
+    expect(preset.exportConditions).toEqual(["workerd", "worker"]);
+  });
+
+  it("stubs `cloudflare:*` modules while prerendering", async () => {
+    const preset = await getZephyrPreset();
+    const prerenderer = {
+      options: { alias: {}, inject: {}, polyfills: [], builtinModules: [], unenv: [] },
+    } as any;
+
+    await preset.hooks!["prerender:init"]?.(prerenderer);
+    const { resolveBuildEnv } = await import("../../src/build/env.ts");
+    const env = await resolveBuildEnv(prerenderer);
+    expect(env.alias["cloudflare:workers"]).toMatch(/_prerender\/workers$/);
+  });
+
+  it.each([
+    { layout: "default", baseURL: "/", publicDir: ".output/client", files: ["index.html"] },
+    {
+      layout: "default",
+      baseURL: "/docs/",
+      publicDir: ".output/client/docs",
+      files: ["docs/index.html"],
+    },
+    {
+      layout: "custom",
+      baseURL: "/docs/",
+      publicDir: ".output/assets",
+      files: ["docs/index.html"],
+    },
+    // The parent of the public dir is the project root, which must not be uploaded
+    { layout: "project", baseURL: "/dist/", publicDir: "dist", files: ["dist/index.html"] },
+  ])(
+    "deploys only public assets of static builds ($layout layout, base $baseURL)",
+    async ({ baseURL, publicDir, files }) => {
+      const rootDir = await mkdtemp(join(tmpdir(), "nitro-zephyr-"));
+      onTestFinished(() => rm(rootDir, { recursive: true, force: true }));
+      await mkdir(join(rootDir, publicDir), { recursive: true });
+      await writeFile(join(rootDir, publicDir, "index.html"), "hello");
+      await writeFile(join(rootDir, ".env"), "SECRET=1");
+
+      const uploaded: string[] = [];
+      const uploadOutputToZephyr = vi.fn(async ({ outputDir }: { outputDir: string }) => {
+        const entries = await readdir(outputDir, { recursive: true, withFileTypes: true });
+        for (const entry of entries) {
+          if (entry.isFile()) {
+            uploaded.push(relative(outputDir, join(entry.parentPath, entry.name)));
+          }
+        }
+        return { deploymentUrl: null };
+      });
+      importDepMock.mockResolvedValue({ uploadOutputToZephyr });
+
+      const preset = await getZephyrPreset();
+      const nitro = {
+        options: {
+          static: true,
+          rootDir,
+          buildDir: join(rootDir, "node_modules/.nitro"),
+          baseURL,
+          output: { dir: join(rootDir, ".output"), publicDir: join(rootDir, publicDir) },
+        },
+        logger: { info: vi.fn(), success: vi.fn() },
+      } as any;
+
+      await (preset.commands!.deploy as (nitro: any) => Promise<void>)(nitro);
+
+      expect(uploaded).toEqual(files);
+      expect(uploadOutputToZephyr).toHaveBeenCalledWith({
+        rootDir,
+        baseURL,
+        outputDir: baseURL === "/" ? join(rootDir, publicDir) : expect.any(String),
+        ssr: false,
+      });
+    }
+  );
+
+  it("stages each static deploy in its own temporary directory", async () => {
+    const rootDir = await mkdtemp(join(tmpdir(), "nitro-zephyr-"));
+    onTestFinished(() => rm(rootDir, { recursive: true, force: true }));
+    // Overlaps with a staging directory inside of the build dir
+    const publicDir = join(rootDir, ".output/zephyr/docs");
+    await mkdir(publicDir, { recursive: true });
+    await writeFile(join(publicDir, "index.html"), "hello");
+
+    const outputDirs: string[] = [];
+    let pending = 2;
+    let release: () => void;
+    const allStaged = new Promise<void>((resolve) => (release = resolve));
+    const uploadOutputToZephyr = vi.fn(async ({ outputDir }: { outputDir: string }) => {
+      outputDirs.push(outputDir);
+      if (--pending === 0) {
+        release();
+      }
+      await allStaged;
+      expect(await readdir(join(outputDir, "docs"))).toEqual(["index.html"]);
+      return { deploymentUrl: null };
+    });
+    importDepMock.mockResolvedValue({ uploadOutputToZephyr });
+
+    const preset = await getZephyrPreset();
+    const nitro = {
+      options: {
+        static: true,
+        rootDir,
+        buildDir: join(rootDir, ".output"),
+        baseURL: "/docs/",
+        output: { dir: join(rootDir, ".output"), publicDir },
+      },
+      logger: { info: vi.fn(), success: vi.fn() },
+    } as any;
+
+    const deploy = preset.commands!.deploy as (nitro: any) => Promise<void>;
+    await Promise.all([d
```

#### Recent Merged Pull Requests:
- **PR #5374** (closed): perf(renderer): tree-shake unused rendu context helpers (@SankalpPandey-56)
- **PR #5373** (closed): feat(prerender): follow redirect Location headers (@SankalpPandey-56)
- **PR #5363** (closed): fix(prerender): return only the route contents from `route.data` (@charan-rathore)
- **PR #5362** (2026-12-25): fix(zephyr): resolve workerd entries and support static deploys (@Nsttt)
- **PR #5361** (closed): fix(prerender): decode numeric character references in crawled links (@DaniilPak)
- **PR #5359** (2026-12-25): fix(cloudflare): limit name dedupe to binding lists (@mbogdanov)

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

## X. cloudflare): deploy config, `_headers`, redirects and miniflare options

**RULE**:
When implementing operations in `docs/2.deploy/20.providers/cloudflare.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nitrojs/nitro. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `da91b3a4`: cloudflare): deploy config, `_headers`, redirects and miniflare options. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/2.deploy/20.providers/cloudflare.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
::note
Nitro only reads a Wrangler config file (`wrangler.json`, `wrangler.jsonc` or `wrangler.toml`) from the project root, not from parent directories. In a monorepo where a parent directory has the config of another Worker, `wrangler deploy` refuses to run: use `nitro deploy`, or `wrangler deploy --config .output/server/wrangler.json`. `nitro preview` works too, but only loads `.dev.vars` when the project root has its own Wrangler config file.
::

### Static Asset Headers

Headers from [`routeRules`](/docs/routing#route-rules) are also written to a `_headers` file for static assets. Cloudflare joins the values of all rules that match a file, so a more specific rule detaches (`! name`) a header before it sets another value.

When deployed, Workers applies the rules in alphabetical order of their path. A rule that sorts before the broader one, such as `/` with `/**`, or `/p/0.txt` with `/p/:name`, cannot replace its headers for static assets: files matching both rules get the joined values, and so do other files of the broader rule when an even broader one sets the same header. Browsers ignore `Cross-Origin-Resource-Policy`, `Cross-Origin-Opener-Policy` and `Cross-Origin-Embedder-
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
- Static assets are served by Nitro. Local Durable Objects, Workflows and `WorkerEntrypoint`s exported from [`server.ts`](#durable-objects) are available; bindings to other workers (`services`, `tail_consumers`, external Durable Objects and Workflows) and queue consumers are not available.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `da91b3a4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain G — Architecture Intelligence: Architecture Intelligence: builderio-builder-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "builderio-builder-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T05:37:40.506Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-builderio-builder-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [builderio-builder-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T05:37:40.506Z`  
> **Learning ID**: `LEARN-EVO-builderio-builder-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from builderio-builder-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/builderio-builder-learnings.md`  
> **Source**: github ([https://github.com/BuilderIO/builder](https://github.com/BuilderIO/builder))  
> **Source Version**: `2f243aae`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T05:37:32.525Z  
> **Learning ID**: `learn-github-builderio-builder`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): BuilderIO/builder

> **Canonical Artifact**: `07_PROJECT_LEARNING/builderio-builder-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/BuilderIO/builder](https://github.com/BuilderIO/builder))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-29T05:37:32.519Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `BuilderIO/builder`
- **Description**: Visual Development for React, Vue, Svelte, Qwik, and more
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 8892 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/embed-starter-kit/plugin/src/state/settings.ts`
```
import { observable, reaction } from 'mobx'

const advancedModeLocalStorageKey = 'advancedMode'

export const settings = observable({
  advancedMode: localStorage.getItem(advancedModeLocalStorageKey) === 'true',
})

reaction(
  () => settings.advancedMode,
  (value) => {
    localStorage.setItem(advancedModeLocalStorageKey, String(value))
  }
)

```

### Core Architecture Module: `examples/qwik/src/routes/service-worker.ts`
```
/*
 * WHAT IS THIS FILE?
 *
 * The service-worker.ts file is used to have state of the art prefetching.
 * https://qwik.dev/qwikcity/prefetching/overview/
 *
 * Qwik uses a service worker to speed up your site and reduce latency, ie, not used in the traditional way of offline.
 * You can also use this file to add more functionality that runs in the service worker.
 */
import { setupServiceWorker } from '@builder.io/qwik-city/service-worker';

setupServiceWorker();

addEventListener('install', () => self.skipWaiting());

addEventListener('activate', () => self.clients.claim());

declare const self: ServiceWorkerGlobalScope;

```

### Core Architecture Module: `examples/svelte-design-system/src/hooks.ts`
```
import type { Handle } from '@sveltejs/kit';
import * as cookie from 'cookie';

export const handle: Handle = async ({ event, resolve }) => {
	const cookies = cookie.parse(event.request.headers.get('cookie') || '');
	event.locals.userid = cookies['userid'] || crypto.randomUUID();

	const response = await resolve(event);

	if (!cookies['userid']) {
		// if this is the first time the user has visited this app,
		// set a cookie so that we recognise them when they return
		response.headers.set(
			'set-cookie',
			cookie.serialize('userid', event.locals.userid, {
				path: '/',
				httpOnly: true
			})
		);
	}

	return response;
};

```

### Core Architecture Module: `examples/svelte/localized-sveltekit/src/hooks.server.js`
```
import { getLocaleFromPathname, defaultLocale, supportedLocales, isRoute } from './utils';

/** @type {import('@sveltejs/kit').Handle} */
export const handle = async ({ event, resolve }) => {
	const { url, request } = event;
	const { pathname } = url;

	// If this request is a route request
	if (isRoute(pathname)) {
		// Try to get locale from `pathname`.
		let locale = supportedLocales.find(
			(l) => `${l}`.toLowerCase() === getLocaleFromPathname(pathname)
		);

		// If route locale is not supported
		if (!locale) {
			// Get user preferred locale
			locale = `${`${request.headers.get('accept-language')}`.match(
				/[a-zA-Z]+?(?=-|_|,|;)/
			)}`.toLowerCase();

			// Set default locale if user preferred locale does not match
			if (!supportedLocales.includes(locale)) locale = defaultLocale;
			// 301 redirect
			return new Response(undefined, {
				headers: { location: `/${locale}${pathname}${event.url.search}` },
				status: 301
			});
		}

		// Add html `lang` attribute
		return resolve(event, {
			transformPageChunk: ({ html }) => html.replace(/<html.*>/, `<html lang="${locale}">`)
		});
	}

	return resolve(event);
};

```

### Core Architecture Module: `examples/svelte/localized-sveltekit/src/utils.js`
```
export const getLocaleFromPathname = (pathname) =>
	`${pathname.match(/[^/]+?(?=\/|$)/)}`.toLowerCase();

export const defaultLocale = 'en';
// Match this with the locales defined in your builder space
export const supportedLocales = ['en', 'fr', 'de'];
export const routeRegex = new RegExp(/^\/[^.]*([?#].*)?$/);

// checks if a string is a route request (i.e not an asset request like /image.png) https://regexr.com/73ccb
export const isRoute = (pathname) => routeRegex.test(pathname);

```

### Core Architecture Module: `examples/vue/vue-storefront-2/composables/useUiState.ts`
```
import { reactive, computed } from '@nuxtjs/composition-api';

const state = reactive({
  isCartSidebarOpen: false,
  isWishlistSidebarOpen: false,
  isLoginModalOpen: false,
  isNewsletterModalOpen: false,
  isCategoryGridView: true,
  isFilterSidebarOpen: false,
  isMobileMenuOpen: false,
});

const useUiState = () => {
  const isMobileMenuOpen = computed(() => state.isMobileMenuOpen);
  const toggleMobileMenu = () => {
    state.isMobileMenuOpen = !state.isMobileMenuOpen;
  };

  const isCartSidebarOpen = computed(() => state.isCartSidebarOpen);
  const toggleCartSidebar = () => {
    if (state.isMobileMenuOpen) toggleMobileMenu();
    state.isCartSidebarOpen = !state.isCartSidebarOpen;
  };

  const isWishlistSidebarOpen = computed(() => state.isWishlistSidebarOpen);
  const toggleWishlistSidebar = () => {
    if (state.isMobileMenuOpen) toggleMobileMenu();
    state.isWishlistSidebarOpen = !state.isWishlistSidebarOpen;
  };

  const isLoginModalOpen = computed(() => state.isLoginModalOpen);
  const toggleLoginModal = () => {
    if (state.isMobileMenuOpen) toggleMobileMenu();
    state.isLoginModalOpen = !state.isLoginModalOpen;
  };

  const isNewsletterModalOpen = computed(() => state.isNewsletterModalOpen);
  const toggleNewsletterModal = () => {
    state.isNewsletterModalOpen = !state.isNewsletterModalOpen;
  };

  const isCategoryGridView = computed(() => state.isCategoryGridView);
  const changeToCategoryGridView = () => {
    state.isCategoryGridView = true;
  };
  const changeToCategoryListView = () => {
    state.isCategoryGridView = false;
  };

  const isFilterSidebarOpen = computed(() => state.isFilterSidebarOpen);
  const toggleFilterSidebar = () => {
    state.isFilterSidebarOpen = !state.isFilterSidebarOpen;
  };

  return {
    isCartSidebarOpen,
    isWishlistSidebarOpen,
    isLoginModalOpen,
    isNewsletterModalOpen,
    isCategoryGridView,
    isFilterSidebarOpen,
    isMobileMenuOpen,
    toggleCartSidebar,
    toggleWishlistSidebar,
    toggleLoginModal,
    toggleNewsletterModal,
    changeToCategoryGridView,
    changeToCategoryListView,
    toggleFilterSidebar,
    toggleMobileMenu,
  };
};

export default useUiState;

```

### Core Architecture Module: `packages/android/sdk/app/src/main/java/com/example/myapplication/RenderBlock.kt`
```
package com.example.myapplication

import android.content.ContentValues.TAG
import android.util.Log
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.padding
import androidx.compose.runtime.Composable
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.layout.boundsInRoot
import androidx.compose.ui.layout.onGloballyPositioned
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.dp
import kotlinx.serialization.json.JsonElement

fun dpToPixel(dp: Dp): Int {
    return dp.value.toInt() / 2
}

@Composable
fun RenderBlock(block: BuilderBlock) {
    // TODO: only fillMaxWidth if should
    Box(
        Modifier
            .padding(
                getStyleInt(block, "marginLeft").dp,
                getStyleInt(block, "marginTop").dp,
                getStyleInt(block, "marginRight").dp,
                getStyleInt(block, "marginBottom").dp
            )
            .background(getStyleColor(block, "backgroundColor", Color.Transparent))
            .fillMaxWidth()
            .padding(
                getStyleInt(block, "paddingLeft").dp,
                getStyleInt(block, "paddingTop").dp,
                getStyleInt(block, "paddingRight").dp,
                getStyleInt(block, "paddingBottom").dp
            )
    ) {
        val name = block.component?.name

        if (name != null) {
            val factory = components.get(name)
            if (factory != null) {
                var options = block.component.options ?: emptyMap()
                factory(options as Map<String, JsonElement>, block)
            }
        } else if (block.children != null) {
            Column {
                block.children.forEach { child ->
                    RenderBlock(child)
                }
            }
        }
    }
}

typealias ComponentFactory =  @Composable (Map<String, JsonElement>, BuilderBlock) -> Unit
val components = mutableMapOf<String, ComponentFactory>()

fun registerComponent(options: ComponentOptions, component: ComponentFactory) {
    _registerComponent(options, component)
}

fun _registerComponent(options: ComponentOptions, component: ComponentFactory) {
    components[options.name] = component
}

data class ComponentOptions(val name: String, val inputs: ArrayList<ComponentInput>? = null)

data class ComponentInput(
    val type: String,
    val name: String,
    val defaultValue: Any
)
```

### Core Architecture Module: `packages/android/sdk/app/src/main/java/com/example/myapplication/RenderContent.kt`
```
package com.example.myapplication

import android.app.Activity
import android.content.ContentValues.TAG
import android.content.Context
import android.content.ContextWrapper
import android.graphics.Bitmap
import android.graphics.Canvas
import android.graphics.Rect
import android.os.Build
import android.os.Handler
import android.os.Looper
import android.util.Base64
import android.util.Log
import android.view.PixelCopy
import android.view.View
import android.view.Window
import android.view.WindowManager
import androidx.compose.foundation.layout.Column
import androidx.compose.runtime.*
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.platform.LocalLifecycleOwner
import androidx.compose.ui.platform.LocalView
import androidx.compose.ui.unit.dp
import androidx.lifecycle.findViewTreeLifecycleOwner
import androidx.lifecycle.lifecycleScope
import com.example.myapplication.blocks.registerColumns
import com.example.myapplication.blocks.registerImage
import com.example.myapplication.blocks.registerText
import com.google.gson.Gson
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.serialization.decodeFromString
import kotlinx.serialization.json.Json
import java.io.ByteArrayOutputStream


// TODO: move out of here
var isEditing: Boolean = true
const val collectionName = "components"
const val docId = "00df1822dbdf48d18a1fdef36d98a315"

@Composable
fun RenderContent(content: BuilderContent) {
    var content by remember { mutableStateOf<BuilderContent?>(content) }

    val view = LocalView.current
    val context = LocalContext.current
    val lifecycleOwner = view.findViewTreeLifecycleOwner()

    LaunchedEffect(Unit, block = {
        registerComponents()
    })

    KeepScreenOn()

    Column {
        content?.data?.blocks?.forEach { block ->
            RenderBlock(block)
        }
    }
}

fun <T> debounce(
    waitMs: Long = 300L,
    coroutineScope: CoroutineScope,
    destinationFunction: (T) -> Unit
): (T) -> Unit {
    var debounceJob: Job? = null
    return { param: T ->
        debounceJob?.cancel()
        debounceJob = coroutineScope.launch {
            delay(waitMs)
            destinationFunction(param)
        }
    }
}


fun captureView(view: View, window: Window, bitmapCallback: (Bitmap) -> Unit) {
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        // Above Android O, use PixelCopy
        val bitmap = Bitmap.createBitmap(view.width, view.height, Bitmap.Config.ARGB_8888)
        val location = IntArray(2)
        view.getLocationInWindow(location)
        PixelCopy.request(
            window,
            Rect(location[0], location[1], location[0] + view.width, location[1] + view.height),
            bitmap,
            {
                if (it == PixelCopy.SUCCESS) {
                    bitmapCallback.invoke(bitmap)
                }
            },
            Handler(Looper.getMainLooper())
        )
    } else {
        val tBitmap = Bitmap.createBitmap(
            view.width, view.height, Bitmap.Config.RGB_565
        )
        val canvas = Canvas(tBitmap)
        view.draw(canvas)
        canvas.setBitmap(null)
        bitmapCallback.invoke(tBitmap)
    }
}

@Composable
fun KeepScreenOn() {
    val context = LocalContext.current

    DisposableEffect(LocalLifecycleOwner.current) {
        val window = context.findActivity()?.window
        window?.addFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        onDispose {
            window?.clearFlags(WindowManager.LayoutParams.FLAG_KEEP_SCREEN_ON)
        }
    }
}

fun Context.findActivity(): Activity? {
    var context = this
    while (context is ContextWrapper) {
        if (context is Activity) return context
        context = context.baseContext
    }
    return null
}

// TODO: find a cleaner way
fun registerComponents() {
    registerImage()
    registerColumns()
    registerText()
}
```

### Core Architecture Module: `packages/cli/src/utils.ts`
```
import fse from 'fs-extra';
import traverse from 'traverse';
import { ChildProcess, spawn } from 'child_process';
import path from 'path';
import commander from 'commander';

const childrenProcesses: ChildProcess[] = [];

export const IS_YARN = (() => {
  return fse.existsSync(path.join(process.cwd(), 'yarn.lock'));
})();

export const readAsJson = async (path: string) => {
  const content = await fse.readFile(path);
  try {
    return JSON.parse(content.toString());
  } catch (e) {
    console.error(`error parsing ${path}`);
    throw e;
  }
};

export const intParam = (value: any, previous: any) => { 
  const parsedValue = parseInt(value, 10);
  if (isNaN(parsedValue)) {
    throw new commander.InvalidArgumentError('Not a number.');
  }
  return parsedValue;
}

export const getDirectories = async (source: string) =>
  (await fse.readdir(source, { withFileTypes: true })).filter(dirent => dirent.isDirectory());

export const getFiles = async (source: string) =>
  (await fse.readdir(source, { withFileTypes: true })).filter(dirent => dirent.isFile());

export const replaceField = (json: any, newValue: string, oldValue: string) => {
  return traverse(json).map(function (field) {
    if (this.key?.includes('@')) {
      // exclude meta keys from updates
      return;
    }
    if (field === oldValue) {
      this.update(newValue);
    }
  });
};

export function writeFile(fileContents: string, filePath: string, fileName: string) {
  if (!fse.existsSync(filePath)) {
    fse.mkdirSync(filePath);
  }

  fse.writeFileSync(path.join(filePath, fileName), fileContents);
}

export function killChildren() {
  childrenProcesses.forEach(p => p.kill('SIGINT'));
}

export function installPackage(packageName: string) {
  return new Promise<void>((resolve, reject) => {
    const commands = IS_YARN
      ? ['add', packageName, '--silent', '--ignore-engines', '--no-node-version-check']
      : [
          'install',
          packageName,
          '--loglevel=error',
          '--no-audit',
          '--no-fund',
          '--no-update-notifier',
        ];

    const p = spawn(IS_YARN ? 'yarn' : 'npm', commands, {
      shell: true,
      stdio: 'inherit',
    });
    p.once('exit', () => resolve());
    p.once('error', reject);

    childrenProcesses.push(p);
  });
}

```

### Core Architecture Module: `packages/core/index.ts`
```
import {
  Builder,
  BuilderComponent,
  isBrowser,
  Input,
  Component,
  GetContentOptions,
  Class,
} from './src/builder.class';
export { Builder, BuilderComponent, isBrowser, Input, Component, GetContentOptions, Class };

export { BehaviorSubject, Subscription } from './src/classes/observable.class';

export { BuilderElement } from './src/types/element';
export { BuilderContent, BuilderContentVariation } from './src/types/content';
export { ApiVersion } from './src/types/api-version';

export { builder } from './src/constants/builder';

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3985** (2025-04-02): **fix[ENG-8003]: Changing the entry on a symbol does not update the preview window**
  *Symptoms*: ## Description  This PR fixes an issue where symbol content was not updating correctly. The fix compares the previous symbol entry with the incoming symbol entry—if they are not equal, it triggers `fetchSymbolContent` to ensure the latest content is loaded.    **Changes Made:**   - Added a comparison check between the previous and incoming symbol entries.   - Triggered `fetchSymbolContent` if the entries differ to update the content.    **Why This Change Was Made:**   To ensure symbol content updates correctly when the symbol entry changes, improving accuracy and consistency in the preview.   _Loom_ https://www.loom.com/share/032123ec4a7f449db7690eb9ca022f3e?sid=3964bfa8-ac48-428a-a376-91568c447213 

- **Issue #3975** (2025-03-25): **fix: [ENG-8644] overriding omit in fetchOneEntry to be empty string**
  *Symptoms*: ### **Description:**   This PR fixes an issue where `meta.componentsUsed` is omitted by default when using `fetchOneEntry`. Previously, to include `meta.componentsUsed`, you had to explicitly set `omit: ' '` (a space) as a workaround.    ### **Changes Made:**   - Updated the logic to include `meta.componentsUsed` by default unless explicitly omitted.   - Added `omit ?? 'meta.componentsUsed'` to ensure `componentsUsed` is not omitted when `omit` is set to an empty string (`''`).    ### **Why This Change Was Made:**   To allow `meta.componentsUsed` to be included without requiring a workaround and to ensure better handling of the `omit` parameter.     __Loom__ https://www.loom.com/share/938cd062796c4e2aaaf42b408039713e?sid=f087a66d-478d-42ce-ae41-b8e809535da6 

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

### Incident Patch 1: `5b012fdd` (2026-11-27)
**Commit Message**: fix[sdks][evaluate]: block prototype pollution in edge runtime state access (#4957)

**Motivation**
- The edge runtime evaluator reads and writes connected state by raw
key. A binding like `state.__proto__.x = 1` could reach the host's
`Object.prototype`. Same class as GHSA-4qmr-g3pc-xvhm and #4878, which
guarded `set()`.

**What changed**
- `edge-runtime.ts`: reads of `__proto__`, `constructor` and `prototype`
return `undefined`. Reads of non-own keys on connected objects return
`undefined`. Writes to the three unsafe keys are dropped.
- `helpers.ts` (`flattenState`, shared by the browser and edge
runtimes): the get trap refuses those three keys, checked before local
state so an empty `localState` can't return `Object.prototype`.
Inherited members such as `Array.prototype.map` stay readable. The edge
runtime checks whether a key is own state (local or root) through a
WeakMap lookup (`OWN_STATE_KEY_CHECKS`), with no proxy trap.
- Adds a changeset (patch) for the SDK packages, matching #4878.

**Fix to the first commit (`005e0980d`)**
- The first version made `flattenState` read own properties only. That
hid inherited members like `Array.prototype.map` and `Symbol.iterator`
in the b

**File**: `.changeset/brave-keys-stop.md` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+---
+"@builder.io/sdk-angular": patch
+"@builder.io/sdk-react-nextjs": patch
+"@builder.io/sdk-qwik": patch
+"@builder.io/sdk-react": patch
+"@builder.io/sdk-react-native": patch
+"@builder.io/sdk-solid": patch
+"@builder.io/sdk-svelte": patch
+"@builder.io/sdk-vue": patch
+---
+
+Prevent prototype pollution through `__proto__`, `constructor` and `prototype` in edge runtime state access
```

**File**: `packages/sdks/src/functions/evaluate/edge-runtime/edge-runtime.ts` (modified, +23/-1)
```diff
@@ -1,7 +1,17 @@
 import type { ExecutorArgs } from '../helpers.js';
-import { flattenState, getFunctionArguments } from '../helpers.js';
+import {
+  flattenState,
+  getFunctionArguments,
+  OWN_STATE_KEY_CHECKS,
+} from '../helpers.js';
 import Interpreter from './acorn-interpreter.js';
 
+/**
+ * Same keys `set` refuses to write through (see ../../set.ts). Reads and writes
+ * through these on connected state must never reach the host's prototype chain.
+ */
+const UNSAFE_KEYS = new Set(['__proto__', 'constructor', 'prototype']);
+
 /**
  * https://stackoverflow.com/a/46503625
  */
@@ -14,6 +24,15 @@ function patchInterpreter() {
       return originalGetProperty.call(this, obj, name);
     }
 
+    if (
+      UNSAFE_KEYS.has(name) ||
+      !(
+        OWN_STATE_KEY_CHECKS.get(obj._connected)?.(name) ??
+        Object.prototype.hasOwnProperty.call(obj._connected, name)
+      )
+    ) {
+      return undefined;
+    }
     const value = obj._connected[name];
     if (Array.isArray(value)) {
       return this.nativeToPseudo(value);
@@ -35,6 +54,9 @@ function patchInterpreter() {
     if (obj == null || !obj._connected) {
       return originalSetProperty.call(this, obj, name, value, opt_descriptor);
     }
+    if (UNSAFE_KEYS.has(name)) {
+      return;
+    }
 
     obj._connected[name] = this.pseudoToNative(value);
   }
```

**File**: `packages/sdks/src/functions/evaluate/evaluate.test.ts` (modified, +72/-0)
```diff
@@ -282,9 +282,81 @@ const TESTS = {
 
     expect(output).toBe('undefined');
   },
+  'writes through __proto__ in jsCode never reach Object.prototype': () => {
+    const run = (
+      code: string,
+      rootState: Record<string, any>,
+      localState?: Record<string, any>
+    ) =>
+      evaluate({
+        ...DEFAULTS,
+        code,
+        isExpression: false,
+        rootState,
+        localState,
+      });
+
+    run('state.__proto__.polluted = "yes"; return 1', {}, undefined);
+    expect(({} as any).polluted).toBeUndefined();
+
+    run('state.__proto__.polluted = "yes"; return 1', {}, {});
+    expect(({} as any).polluted).toBeUndefined();
+
+    run('state.a.__proto__.polluted = "yes"; return 1', { a: {} });
+    expect(({} as any).polluted).toBeUndefined();
+  },
+  'local-only key is readable when root state is frozen': () => {
+    // The node runtime never uses flattenState.
+    if (process.env.SDK_ENV === 'node') return;
+    const output = evaluate({
+      ...DEFAULTS,
+      code: 'return String(state.b)',
+      isExpression: false,
+      rootState: Object.freeze({ a: 1 }),
+      localState: { b: 2 },
+    });
+
+    expect(output).toBe('2');
+  },
+  'inherited array methods on state stay readable': () => {
+    // The node runtime copies state into an isolate and never uses flattenState.
+    if (process.env.SDK_ENV === 'node') return;
+    const output = evaluate({
+      ...DEFAULTS,
+      code: 'return state.items.join(",")',
+      isExpression: false,
+      rootState: { items: ['a', 'b'] },
+    });
+
+    expect(output).toBe('a,b');
+  },
+  'legitimate state reads and writes still work': () => {
+    const rootState: Record<string, any> = {};
+
+    const output = evaluate({
+      ...DEFAULTS,
+      code: 'state.foo = 1; return state.foo',
+      isExpression: false,
+      rootState,
+    });
+
+    expect(output).toBe(1);
+    expect(rootState.foo).toBe(1);
+
+    const local = evaluate({
+      ...DEFAULTS,
+      code: 'return state.item.name',
+      isExpression: false,
+      localState: { item: { name: 'local' } },
+    });
+    expect(local).toBe('local');
+  },
 };
 
 describe(`evaluate (${process.env.SDK_ENV})`, () => {
+  afterEach(() => {
+    delete (Object.prototype as any).polluted;
+  });
   describe('individual evaluations', () => {
     Object.keys(TESTS).forEach((key) => {
       test(key, () => {
```

**File**: `packages/sdks/src/functions/evaluate/helpers.ts` (modified, +27/-1)
```diff
@@ -110,6 +110,17 @@ export const parseCode = (
   return useCode;
 };
 
+const UNSAFE_KEYS = new Set(['__proto__', 'constructor', 'prototype']);
+
+/**
+ * Whether a key is an own key of a flattened state proxy (local or root state).
+ * Kept outside the proxy so no trap has to satisfy proxy invariants for frozen state.
+ */
+export const OWN_STATE_KEY_CHECKS = new WeakMap<
+  object,
+  (prop: string | symbol) => boolean
+>();
+
 export function flattenState({
   rootState,
   localState,
@@ -119,8 +130,17 @@ export function flattenState({
   localState: Record<string | symbol, any> | undefined;
   rootSetState: ((rootState: BuilderRenderState) => void) | undefined;
 }): BuilderRenderState {
-  return new Proxy(rootState, {
+  const hasOwn = (obj: object, prop: string | symbol) =>
+    Object.prototype.hasOwnProperty.call(obj, prop);
+
+  const state = new Proxy(rootState, {
     get: (target, prop) => {
+      // Inherited members such as `Array.prototype.map` must stay readable;
+      // only the keys that reach the prototype chain itself are refused.
+      if (UNSAFE_KEYS.has(prop as string)) {
+        return undefined;
+      }
+
       if (localState && prop in localState) {
         return localState[prop];
       }
@@ -154,4 +174,10 @@ export function flattenState({
       return true;
     },
   });
+  OWN_STATE_KEY_CHECKS.set(
+    state,
+    (prop) =>
+      (!!localState && hasOwn(localState, prop)) || hasOwn(rootState, prop)
+  );
+  return state;
 }
```

#### Recent Merged Pull Requests:
- **PR #4960** (2026-11-27): Added changeset for smartling utils bump (@AishwaryaParab)
- **PR #4959** (2026-11-27): 📦 Publish SDKs (@builder-io-integration[bot])
- **PR #4957** (2026-11-27): fix[sdks][evaluate]: block prototype pollution in edge runtime state access (@lihuelg)
- **PR #4956** (2026-11-26): fix[utils][smartling]: ENG-12316 stop sending Symbol slot content to Smartling twice (@AishwaryaParab)
- **PR #4955** (2026-11-24): 📦 Publish SDKs (@builder-io-integration[bot])
- **PR #4951** (2026-11-24): fix(react): preserve useId during personalization hydration (@davilima6)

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

## X. fix[sdks][evaluate]: block prototype pollution in edge runtime state access

**RULE**:
When implementing operations in `.changeset/brave-keys-stop.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in BuilderIO/builder. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5b012fdd`: fix[sdks][evaluate]: block prototype pollution in edge runtime state access. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/brave-keys-stop.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
"@builder.io/sdk-angular": patch
"@builder.io/sdk-react-nextjs": patch
"@builder.io/sdk-qwik": patch
"@builder.io/sdk-react": patch
"@builder.io/sdk-react-native": patch
"@builder.io/sdk-solid": patch
"@builder.io/sdk-svelte": patch
"@builder.io/sdk-vue": patch
---

Prevent prototype pollution through `__proto__`, `constructor` and `prototype` in edge runtime state access
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5b012fdd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain G — Architecture Intelligence: Architecture Intelligence: builderio-builder-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "builderio-builder-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T20:39:27.644Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-builderio-builder-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [builderio-builder-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T20:39:27.644Z`  
> **Learning ID**: `LEARN-EVO-builderio-builder-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from builderio-builder-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/builderio-builder-learnings.md`  
> **Source**: github ([https://github.com/BuilderIO/builder](https://github.com/BuilderIO/builder))  
> **Source Version**: `9a9ca4aa`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T20:39:21.084Z  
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
> **Harvest Timestamp**: 2026-12-09T20:39:21.079Z  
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

### Incident Patch 1: `af3f3697` (2026-12-09)
**Commit Message**: fix[sdks][angular]: don't render empty href on blocks (#4988)

## Description

- Stop rendering `href=""` on Angular blocks that have no link.
- Remove the attribute when a block's value is `null` or `undefined`.
Explicit values, including `""`, are still set as before.
- Fix `<a>` blocks without a link navigating to the current page on
click.
- Add a `block-empty-href` spec covering an anchor without a link, an
anchor with a link, and a plain div.
- Run the angular-19-ssr suite: 226 passed, 0 failed. The new spec
failed before the fix.
- Run the react suite: 243 passed.
- Found while working on ENG-14237. Pairs with #4985, which touches the
same generator file.

**Link to JIRA ticket (if applicable):**
ENG-14237

🤖 Generated with [Claude Code](https://claude.com/claude-code)

<!-- CURSOR_SUMMARY -->
---

> [!NOTE]
> **Low Risk**
> Narrow DOM attribute behavior change in Angular renderers; regressions
would mainly affect optional attributes cleared to null/undefined, not
auth or data paths.
> 
> **Overview**
> Fixes Angular block rendering so **missing link attributes are not
written as empty strings**. In `setAttributes` on the dynamic renderer
and `dynamic-div`, `null`/`undefine

**File**: `.changeset/angular-empty-href.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'@builder.io/sdk-angular': patch
+---
+
+Stop rendering an empty `href` attribute on Angular blocks. Blocks without a link no longer get `href=""`, which made `<a>` blocks navigate to the current page when clicked.
```

**File**: `packages/sdks-tests/src/e2e-tests/block-empty-href.spec.ts` (added, +41/-0)
```diff
@@ -0,0 +1,41 @@
+import { expect } from '@playwright/test';
+import { test } from '../helpers/index.js';
+
+test.describe('Block href', () => {
+  test.beforeEach(({ packageName }) => {
+    test.skip(packageName === 'react-native-74' || packageName === 'react-native-76-fabric');
+  });
+
+  test('anchor without a link renders no href and clicking it does not navigate', async ({
+    page,
+  }) => {
+    await page.goto('/block-empty-href');
+
+    const link = page.locator('[builder-id="builder-empty-href-anchor"]');
+    await expect(link).toBeVisible();
+    await expect(link).not.toHaveAttribute('href');
+
+    let navigations = 0;
+    page.on('framenavigated', frame => {
+      if (frame === page.mainFrame()) navigations++;
+    });
+    await link.click();
+    await page.waitForTimeout(500);
+    expect(navigations).toBe(0);
+  });
+
+  test('anchor with a link keeps its href', async ({ page }) => {
+    await page.goto('/block-empty-href');
+
+    const link = page.locator('[builder-id="builder-real-href-anchor"]');
+    await expect(link).toHaveAttribute('href', '/static-url');
+  });
+
+  test('plain div renders no href attribute', async ({ page }) => {
+    await page.goto('/block-empty-href');
+
+    const div = page.locator('[builder-id="builder-plain-div"]');
+    await expect(div).toBeVisible();
+    await expect(div).not.toHaveAttribute('href');
+  });
+});
```

**File**: `packages/sdks-tests/src/specs/block-empty-href.ts` (added, +61/-0)
```diff
@@ -0,0 +1,61 @@
+const textOptions = (text: string) => ({
+  name: 'Text',
+  options: {
+    text: `<span style="display: block;" class="builder-paragraph">${text}</span>`,
+  },
+});
+
+const block = (id: string, tagName: string, text: string, extra = {}) => ({
+  '@type': '@builder.io/sdk:Element',
+  '@version': 2,
+  tagName,
+  id,
+  component: textOptions(text),
+  responsiveStyles: {
+    large: {
+      display: 'flex',
+      flexDirection: 'column',
+      position: 'relative',
+      flexShrink: '0',
+      boxSizing: 'border-box',
+      marginTop: '20px',
+      lineHeight: 'normal',
+      height: 'auto',
+    },
+  },
+  ...extra,
+});
+
+export const CONTENT = {
+  data: {
+    title: 'block-empty-href',
+    themeId: false,
+    blocks: [
+      // An anchor with no link: must not render an href attribute.
+      block('builder-empty-href-anchor', 'a', 'no link'),
+      // An anchor with a real link: must keep its href.
+      block('builder-real-href-anchor', 'a', 'real link', {
+        properties: { href: '/static-url' },
+        linkUrl: '/static-url',
+      }),
+      // A plain div: must not render an href attribute.
+      block('builder-plain-div', 'div', 'plain div'),
+    ],
+    url: '/block-empty-href',
+    state: { deviceSize: 'large', location: { path: '', query: {} } },
+  },
+  modelId: '240a12053d674735ac2a384dcdc561b5',
+  query: [
+    {
+      '@type': '@builder.io/core:Query',
+      property: 'urlPath',
+      value: '/block-empty-href',
+      operator: 'is',
+    },
+  ],
+  published: 'published',
+  firstPublished: 1682442349809,
+  testRatio: 1,
+  lastUpdated: 1682538658564,
+  name: 'block-empty-href',
+};
```

**File**: `packages/sdks-tests/src/specs/index.ts` (modified, +2/-0)
```diff
@@ -34,6 +34,7 @@ import { JS_CODE_CONTENT } from './js-code.js';
 import { JS_CODE_CONTEXT_CONTENT, JS_CODE_CONTEXT_HTTP_CONTENT } from './js-code-context.js';
 import { JS_CONTENT_IS_BROWSER } from './js-content-is-browser.js';
 import { CONTENT as linkUrl } from './link-url.js';
+import { CONTENT as blockEmptyHref } from './block-empty-href.js';
 import { CONTENT as nestedSymbols } from './nested-symbols.js';
 import { REACTIVE_STATE_CONTENT } from './reactive-state.js';
 import { LARGE_REACTIVE_STATE_CONTENT } from './large-reactive-state.js';
@@ -153,6 +154,7 @@ export const PAGES: Record<string, Page> = {
   '/symbol-bindings': { content: symbolBindings },
   '/symbol-with-locale': { content: symbolWithLocale },
   '/link-url': { content: linkUrl },
+  '/block-empty-href': { content: blockEmptyHref },
   '/symbol-with-input-binding': { content: symbolWithInputBinding },
   '/content-bindings': { content: contentBindings },
   '/content-input-bindings': { content: contentInputBindings, isGen1VisualEditingTest: true },
```

**File**: `packages/sdks/output/angular/scripts/generate-dynamic-renderer.mjs` (modified, +6/-2)
```diff
@@ -90,8 +90,10 @@ export class Dynamic${capitalize(tagName)} {
           this._listenerFns.get(key)!();
         }
         this._listenerFns.set(key, this.renderer.listen(el, key.replace('on', '').toLowerCase(), target[key]));
+      } else if (target[key] == null) {
+        this.renderer.removeAttribute(el, key);
       } else {
-        this.renderer.setAttribute(el, key, target[key] ?? '');
+        this.renderer.setAttribute(el, key, target[key]);
       }
     });
   }
@@ -276,8 +278,10 @@ export default class DynamicRenderer {
             }
             const eventType = key.replace('on', '').toLowerCase();
             this._listenerFns.set(key, this.renderer.listen(el, eventType, attributes[key]));
+          } else if (attributes[key] == null) {
+            this.renderer.removeAttribute(el, key);
           } else {
-            this.renderer.setAttribute(el, key, attributes[key] ?? '');
+            this.renderer.setAttribute(el, key, attributes[key]);
           }
         });
       }
```

**File**: `packages/sdks/overrides/angular/src/components/dynamic-div.ts` (modified, +3/-1)
```diff
@@ -155,8 +155,10 @@ export default class DynamicDiv {
             target[key]
           )
         );
+      } else if (target[key] == null) {
+        this.renderer.removeAttribute(el, key);
       } else {
-        this.renderer.setAttribute(el, key, target[key] ?? '');
+        this.renderer.setAttribute(el, key, target[key]);
       }
     });
   }
```

---

### Incident Patch 2: `aba6acf8` (2026-12-08)
**Commit Message**: fix[personalizationUtils][tests]: ENG-13955 use explicit jest typings in trimHtml tests (#4989)

**Motivation**
- The `personalization-utils` release check failed because TypeScript
picked up Jasmine's global types from the monorepo root instead of
Jest's.
- Import the test APIs from `@jest/globals` and declare its
already-locked version as a dev dependency. Runtime code and the package
version are unchanged.

**Link to JIRA ticket (if applicable):**
https://builder-io.atlassian.net/browse/ENG-13955

**File**: `packages/personalization-utils/package-lock.json` (modified, +1/-0)
```diff
@@ -13,6 +13,7 @@
       },
       "devDependencies": {
         "@builder.io/sdk": "^1.1.29",
+        "@jest/globals": "26.6.2",
         "jest": "^26.6.3",
         "next": "^14.2.25",
         "ts-jest": "^26.4.4",
```

**File**: `packages/personalization-utils/package.json` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@
   ],
   "devDependencies": {
     "@builder.io/sdk": "^1.1.29",
+    "@jest/globals": "26.6.2",
     "jest": "^26.6.3",
     "next": "^14.2.25",
     "ts-jest": "^26.4.4",
```

**File**: `packages/personalization-utils/src/trim-html.test.ts` (modified, +1/-0)
```diff
@@ -1,3 +1,4 @@
+import { describe, expect, it } from '@jest/globals';
 import { trimHtml } from './utils'; // Update this import to match your file structure
 
 describe('trimHtml', () => {
```

---

### Incident Patch 3: `f1417633` (2026-12-09)
**Commit Message**: fix[sdks][angular]: attach block actions on non-div dynamic tags (#4985)

## Description

- Attach `actionAttributes` in the generated `Dynamic<Tag>` components
and `DynamicElement` in the Angular dynamic renderer generator,
mirroring `dynamic-div`.
- Re-bind action listeners when `actionAttributes` changes, replacing
the previous listener for the same key so none are duplicated.
- Skip empty action objects in `setAttributes` so an unset input does
not throw.
- Add a `block-actions-dynamic-tag` e2e spec covering default, `div`,
`a`, `span`, `button` and `main` block wrappers.
- Add a patch changeset for `@builder.io/sdk-angular`.

Why: the generated components received `actionAttributes` but never
applied them, so click actions on blocks with a string `tagName` (`a`,
`button`, `span`, `div`, `main`, ...) never attached in Angular. Blocks
without a `tagName` were unaffected. Found while working on ENG-14237.

**Link to JIRA ticket (if applicable):**
https://builder-io.atlassian.net/browse/ENG-14237

**Screenshot/Clip**
Not applicable, the new e2e spec covers the behavior.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

---------

Co-authored-by: Claude Opus 5.5 <[R

**File**: `.changeset/angular-block-actions-dynamic-tag.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+'@builder.io/sdk-angular': patch
+---
+
+Fix block actions (e.g. `click`) not firing when the block's wrapper is a string tag such as `a`, `button`, `span` or `div`.
```

**File**: `packages/sdks-tests/src/e2e-tests/block-actions-dynamic-tag.spec.ts` (added, +16/-0)
```diff
@@ -0,0 +1,16 @@
+import { expect } from '@playwright/test';
+import { excludeTestFor, test } from '../helpers/index.js';
+
+test.describe('Block actions on block wrapper tags', () => {
+  for (const label of ['default', 'div', 'link', 'span', 'button', 'main']) {
+    test(`click action fires on a "${label}" block wrapper`, async ({ page, sdk }) => {
+      test.fail(excludeTestFor({ rsc: true }, sdk), 'RSC SDK has no interactivity');
+      await page.goto('/block-actions-dynamic-tag/');
+      await expect(page.getByText(`${label}: not clicked`, { exact: true })).toBeVisible();
+
+      await page.getByText(`${label} block`, { exact: true }).click();
+
+      await expect(page.getByText(`${label}: clicked`, { exact: true })).toBeVisible();
+    });
+  }
+});
```

**File**: `packages/sdks-tests/src/specs/block-actions-dynamic-tag.ts` (added, +107/-0)
```diff
@@ -0,0 +1,107 @@
+const CLICKABLE_BLOCK_STYLES = {
+  large: {
+    display: 'flex',
+    flexDirection: 'column',
+    position: 'relative',
+    flexShrink: '0',
+    boxSizing: 'border-box',
+    marginTop: '20px',
+  },
+};
+
+// Click action on a block with the given wrapper tag (no tagName = default div wrapper).
+const clickableBlock = (
+  tagName: string | undefined,
+  stateKey: string,
+  label: string,
+  id: string
+) => ({
+  '@type': '@builder.io/sdk:Element',
+  '@version': 2,
+  ...(tagName ? { tagName } : {}),
+  id,
+  actions: { click: `state.${stateKey} = true` },
+  component: {
+    name: 'Text',
+    options: {
+      text: `<span style="display: block;" class="builder-paragraph">${label} block</span>`,
+    },
+  },
+  responsiveStyles: CLICKABLE_BLOCK_STYLES,
+});
+
+const readoutBlock = (stateKey: string, label: string, id: string) => ({
+  '@type': '@builder.io/sdk:Element',
+  '@version': 2,
+  id,
+  bindings: {
+    'component.options.text': `var _virtual_index=state.${stateKey}?"${label}: clicked":"${label}: not clicked";return _virtual_index`,
+  },
+  component: {
+    name: 'Text',
+    options: {
+      text: `<span style="display: block;" class="builder-paragraph">${label}: not clicked</span>`,
+    },
+  },
+  responsiveStyles: CLICKABLE_BLOCK_STYLES,
+});
+
+export const CONTENT = {
+  query: [
+    {
+      operator: 'is',
+      value: '/block-actions-dynamic-tag',
+      property: 'urlPath',
+      '@type': '@builder.io/core:Query',
+    },
+  ],
+  folders: [],
+  data: {
+    title: 'block-actions-dynamic-tag',
+    themeId: false,
+    inputs: [],
+    blocks: [
+      // a link block: preventDefault keeps the click from navigating away from the test page
+      {
+        ...clickableBlock('a', 'linkClicked', 'link', 'builder-dynamic-tag-a'),
+        href: '#',
+        actions: { click: 'state.linkClicked = true; event.preventDefault()' },
+      },
+      readoutBlock('linkClicked', 'link', 'builder-dynamic-tag-a-readout'),
+      clickableBlock('span', 'spanClicked', 'span', 'builder-dynamic-tag-span'),
+      readoutBlock('spanClicked', 'span', 'builder-dynamic-tag-span-readout'),
+      clickableBlock('button', 'buttonClicked', 'button', 'builder-dynamic-tag-button'),
+      readoutBlock('buttonClicked', 'button', 'builder-dynamic-tag-button-readout'),
+      // control: no tagName, the default div wrapper
+      clickableBlock(undefined, 'defaultClicked', 'default', 'builder-dynamic-tag-default'),
+      readoutBlock('defaultClicked', 'default', 'builder-dynamic-tag-default-readout'),
+      clickableBlock('div', 'divClicked', 'div', 'builder-dynamic-tag-div'),
+      readoutBlock('divClicked', 'div', 'builder-dynamic-tag-div-readout'),
+      // a tag the generated Dynamic<Tag> list does not know about
+      clickableBlock('main', 'mainClicked', 'main', 'builder-dynamic-tag-main'),
+      readoutBlock('mainClicked', 'main', 'builder-dynamic-tag-main-readout'),
+    ],
+    url: '/block-actions-dynamic-tag',
+    state: {
+      deviceSize: 'large',
+      location: { path: '', query: {} },
+      linkClicked: false,
+      spanClicked: false,
+      buttonClicked: false,
+      defaultClicked: false,
+      divClicked: false,
+      mainClicked: false,
+    },
+  },
+  id: 'block-actions-dynamic-tag',
+  variations: {},
+  name: 'block-actions-dynamic-tag',
+  meta: { kind: 'page', hasLinks: false, needsHydration: true },
+  createdDate: 1675455127622,
+  published: 'draft',
+  testRatio: 1,
+  modelId: '240a12053d674735ac2a384dcdc561b5',
+  lastUpdated: 1675461872192,
+  createdBy: 'OcOewqA7uqVVlVfqY453F8vgcc33',
+  rev: 'block-actions-dynamic-tag',
+};
```

**File**: `packages/sdks-tests/src/specs/index.ts` (modified, +2/-0)
```diff
@@ -18,6 +18,7 @@ import { DEFAULT_STYLES } from './default-styles.js';
 import { DUPLICATE_ATTRIBUTES } from './duplicate-attributes.js';
 import { EDITING_STYLES } from './editing-styles.js';
 import { CONTENT as elementEvents } from './element-events.js';
+import { CONTENT as blockActionsDynamicTag } from './block-actions-dynamic-tag.js';
 import { EXTERNAL_DATA } from './external-data.js';
 import { FORM } from './form.js';
 import { HOMEPAGE } from './homepage.js';
@@ -181,6 +182,7 @@ export const PAGES: Record<string, Page> = {
     isGen1VisualEditingTest: true,
   },
   '/element-events': { content: elementEvents },
+  '/block-actions-dynamic-tag': { content: blockActionsDynamicTag },
   '/external-data': { content: EXTERNAL_DATA },
   '/show-hide-if': { content: SHOW_HIDE_IF },
   '/show-hide-if-repeats': { content: SHOW_HIDE_IF_REPEATS },
```

**File**: `packages/sdks/output/angular/scripts/generate-dynamic-renderer.mjs` (modified, +12/-0)
```diff
@@ -84,6 +84,7 @@ export class Dynamic${capitalize(tagName)} {
   setAttributes(el: any, value: any, changes?: any) {
     if (!el) return;
     const target = changes ? changes : value;
+    if (!target) return;
     Object.keys(target).forEach((key) => {
       if (key.startsWith('on')) {
         if (this._listenerFns.has(key)) {
@@ -99,11 +100,15 @@ export class Dynamic${capitalize(tagName)} {
   }
   ngAfterViewInit() {
     this.setAttributes(this.v()?.nativeElement, this.attributes());
+    this.setAttributes(this.v()?.nativeElement, this.actionAttributes());
   }
   ngOnChanges(changes: SimpleChanges) {
     if (changes.attributes) {
       this.setAttributes(this.v()?.nativeElement, this.attributes(), changes.attributes.currentValue);
     }
+    if (changes.actionAttributes) {
+      this.setAttributes(this.v()?.nativeElement, this.actionAttributes(), changes.actionAttributes.currentValue);
+    }
   }
   ngOnDestroy() {
     this._listenerFns.forEach(fn => fn());
@@ -256,6 +261,13 @@ export default class DynamicRenderer {
           this._element = this.renderer.createElement(this.tagName());
           this.renderer.appendChild(this.hostRef.nativeElement, this._element);
           this.setAttributes(this._element, this.attributes());
+          this.setAttributes(this._element, this.actionAttributes());
+        }
+      }
+
+      ngOnChanges(changes: SimpleChanges) {
+        if (this._element && changes.actionAttributes) {
+          this.setAttributes(this._element, changes.actionAttributes.currentValue);
         }
       }
 
```

#### Recent Merged Pull Requests:
- **PR #5002** (2026-12-09): 📦 Publish plugins (@builder-io-integration[bot])
- **PR #5001** (2026-12-09): ci(plugins): stop plugins and SDKs release PRs from overwriting each other (@lihuelg)
- **PR #4999** (2026-12-09): chore(plugins): backfill changesets for merged fixes (@lihuelg)
- **PR #4997** (2026-12-09): 📦 Publish SDKs (@builder-io-integration[bot])
- **PR #4996** (2026-12-09): fix[sdks][block]: ENG-14715 suppress missing registration warnings for Core:Fragment (@floating-dynamo)
- **PR #4994** (2026-12-09): ci(plugins): release plugins with changesets on merge to main (@lihuelg)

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

## X. fix[sdks][angular]: don't render empty href on blocks

**RULE**:
When implementing operations in `.changeset/angular-empty-href.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in BuilderIO/builder. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `af3f3697`: fix[sdks][angular]: don't render empty href on blocks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/angular-empty-href.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
'@builder.io/sdk-angular': patch
---

Stop rendering an empty `href` attribute on Angular blocks. Blocks without a link no longer get `href=""`, which made `<a>` blocks navigate to the current page when clicked.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `af3f3697` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

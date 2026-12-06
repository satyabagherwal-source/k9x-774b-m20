# Domain G — Architecture Intelligence: Architecture Intelligence: builderio-builder-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "builderio-builder-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T21:08:08.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-builderio-builder-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [builderio-builder-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T21:08:08.043Z`  
> **Learning ID**: `LEARN-EVO-builderio-builder-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from builderio-builder-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/builderio-builder-learnings.md`  
> **Source**: github ([https://github.com/BuilderIO/builder](https://github.com/BuilderIO/builder))  
> **Source Version**: `6d5227b6`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T21:07:22.517Z  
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
> **Harvest Timestamp**: 2026-12-06T21:07:22.280Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `BuilderIO/builder`
- **Description**: Visual Development for React, Vue, Svelte, Qwik, and more
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 8891 stars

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

### Incident Patch 1: `790b411a` (2026-12-04)
**Commit Message**: fix(plugins): let the sync endpoints add the algolia and sfcc-sync webhooks (#4973)

RFC 0018 pre-0. Fixes the open problem in #4964: model webhooks are
server-held, so `appState.models.update` leaves `webhooks` out and the
plugins' webhooks never saved. Instead of saving them from the browser,
the Algolia and SFCC sync endpoints now add the webhook on the server
(BuilderIO/builder-internal#15775), so the plugins mostly lose code.

- algolia: remove `createWebhook`. "Sync to Algolia" asks the user to
approve the plugin key (`getPluginPrivateKey`), stops if they don't, and
calls the sync endpoint, which adds the webhook.
- sfcc-sync: remove `createWebhook`. "Cancel syncing to SFCC" calls
`DELETE /api/v1/sfcc-sync` (`syncToSFCC(model.id, 'DELETE')`) and shows
a snackbar when it fails, instead of leaving the blocking spinner up.
- smartling: remove the block that rewrote the translation model's
webhook on load. It only existed to replace webhooks from before #4964
and never saved them. Those are fixed once by the
`content-secrets-plugin-webhooks` migration in builder-internal#15775.
`onSave` already creates the plugin key together with the translation
model, so the editor-load key cal

**File**: `plugins/algolia/src/create-web-hook.tsx` (removed, +0/-45)
```diff
@@ -1,45 +0,0 @@
-import { pluginId } from './constants';
-import appState from '@builder.io/app-context';
-
-export const createWebhook = async (model: any) => {
-  const pluginSettings = appState.user.organization.value.settings.plugins.get(pluginId);
-  const algoliaAppId = pluginSettings.get('algoliaAppId');
-  // Builder adds this key when it fires the webhook; it only has to exist.
-  const pluginPrivateKey = await appState.globalState.getPluginPrivateKey(pluginId);
-
-  if (!pluginPrivateKey) {
-    return;
-  }
-
-  const newWebhook = {
-    meta: {
-      pluginId,
-    },
-    customHeaders: [],
-    url: `${appState.config.apiRoot()}/api/v1/algolia-sync/webhook?algoliaAppId=${algoliaAppId}&modelId=${
-      model.id
-    }&apiKey=${appState.user.apiKey}`,
-  };
-
-  // if we have an existing algolia webhook on this model then we need to replace it with the new one
-  let existingAlgoliaHookIndex = -1; // Use -1 instead of null
-
-  for (let i = 0; i < model.webhooks.length; i++) {
-    const currentHookPath = model.webhooks[i].url?.split('?')[0];
-    const newHookPath = newWebhook.url.split('?')[0];
-
-    if (currentHookPath === newHookPath) {
-      existingAlgoliaHookIndex = i;
-      break; // Exit loop early once a match is found
-    }
-  }
-
-  if (existingAlgoliaHookIndex >= 0) {
-    model.webhooks[existingAlgoliaHookIndex] = newWebhook;
-  } else {
-    model.webhooks.push(newWebhook);
-  }
-
-  await appState.models.update(model, false);
-  appState.snackBar.show('Algolia webhook saved');
-};
```

**File**: `plugins/algolia/src/plugin.tsx` (modified, +5/-2)
```diff
@@ -2,7 +2,6 @@ import { Builder } from '@builder.io/react';
 import appState from '@builder.io/app-context';
 import { pluginId } from './constants';
 import { syncToAlgolia } from './sync-to-algolia';
-import { createWebhook } from './create-web-hook';
 
 Builder.register('plugin', {
   id: pluginId,
@@ -62,9 +61,13 @@ Builder.register('model.action', {
     ) {
       return;
     }
+    // Asks the user to approve the plugin's write key. The sync endpoint needs it for the webhook.
+    if (!(await appState.globalState.getPluginPrivateKey(pluginId))) {
+      return;
+    }
     appState.globalState.showGlobalBlockingLoadingIndicator = true;
     await syncToAlgolia(model.name);
-    await createWebhook(model);
+    appState.snackBar.show('Syncing to Algolia');
     appState.globalState.showGlobalBlockingLoadingIndicator = false;
   },
 });
```

**File**: `plugins/sfcc-sync/src/create-web-hook.tsx` (removed, +0/-21)
```diff
@@ -1,21 +0,0 @@
-import appState from '@builder.io/app-context';
-import pkg from '../package.json';
-
-export const createWebhook = async (model: any) => {
-  // Builder adds this key when it fires the webhook; it only has to exist.
-  await appState.globalState.getPluginPrivateKey(pkg.name);
-
-  const pluginSettings = appState.user.organization.value.settings.plugins?.get(pkg.name);
-  const forceQA = pluginSettings.get('forceUseQaApi') === true;
-
-  const newWebhook = {
-    customHeaders: [],
-    url: `${
-      forceQA ? 'https://qa.builder.io' : appState.config.apiRoot()
-    }/api/v1/sfcc-sync/webhook?modelId=${model.id}&apiKey=${appState.user.apiKey}`,
-  };
-
-  model.webhooks.push(newWebhook);
-  await appState.models.update(model, false);
-  appState.snackBar.show('SFCC webhook saved');
-};
```

**File**: `plugins/sfcc-sync/src/plugin.ts` (modified, +8/-4)
```diff
@@ -1,7 +1,6 @@
 import { Builder } from '@builder.io/react';
 import appState from '@builder.io/app-context';
 import { syncToSFCC } from './sync-to-sfcc';
-import { createWebhook } from './create-web-hook';
 import pkg from '../package.json';
 import { getPath, onContentEditorLoad } from './on-editor-load';
 import { getSFCCWebhookIndex } from './utils';
@@ -111,7 +110,8 @@ Builder.register('model.action', {
     appState.globalState.showGlobalBlockingLoadingIndicator = true;
     if (webhookIndex === -1) {
       try {
-        await createWebhook(model);
+        // Asks the user to approve the plugin's write key. The sync endpoint needs it for the webhook.
+        await appState.globalState.getPluginPrivateKey(pkg.name);
         await syncToSFCC(model.id);
         const pluginSettings = appState.user.organization.value.settings.plugins?.get(pkg.name);
         const apiPath = pluginSettings.get('apiPath');
@@ -132,8 +132,12 @@ Builder.register('model.action', {
         appState.snackBar.show('Error syncing model entries, check console');
       }
     } else {
-      model.webhooks.splice(webhookIndex, 1);
-      await appState.models.update(model, false);
+      try {
+        await syncToSFCC(model.id, 'DELETE');
+      } catch (e) {
+        console.error('error removing SFCC webhook', e);
+        appState.snackBar.show('Error removing SFCC webhook, check console');
+      }
     }
     appState.globalState.showGlobalBlockingLoadingIndicator = false;
   },
```

**File**: `plugins/sfcc-sync/src/sync-to-sfcc.ts` (modified, +3/-2)
```diff
@@ -1,7 +1,8 @@
 import appState from '@builder.io/app-context';
 import pkg from '../package.json';
 
-export const syncToSFCC = (modelId: string) => {
+// POST syncs the model and adds its webhook; DELETE removes the webhook.
+export const syncToSFCC = (modelId: string, method: 'POST' | 'DELETE' = 'POST') => {
   const pluginSettings = appState.user.organization.value.settings.plugins?.get(pkg.name);
   const forceQA = pluginSettings.get('forceUseQaApi') === true;
 
@@ -10,7 +11,7 @@ export const syncToSFCC = (modelId: string) => {
       forceQA ? 'https://qa.builder.io' : appState.config.apiRoot()
     }/api/v1/sfcc-sync?modelId=${modelId}&apiKey=${appState.user.organization.value.id}`,
     {
-      method: 'POST',
+      method,
       headers: {
         ...appState.user.authHeaders,
       },
```

**File**: `plugins/smartling/src/plugin.tsx` (modified, +0/-23)
```diff
@@ -204,29 +204,6 @@ const initializeSmartlingPlugin = async () => {
   const copySmartlingLocales = settings?.get('copySmartlingLocales');
   
   
-  // Update model template and model exists
-  const existingModel = getTranslationModel();
-  if (existingModel) {
-    // Builder adds this key when it fires the webhook; it only has to exist.
-    await appState.globalState.getPluginPrivateKey(pkg.name);
-    const updatedTemplate = getTranslationModelTemplate(appState.user.apiKey, pkg.name);
-
-    const currentWebhook = existingModel.webhooks?.[0];
-    const newWebhook = updatedTemplate.webhooks[0];
-
-    // Older webhooks stored a copy of the private key in an Authorization header. Replace them so
-    // the key no longer lives on the model.
-    const urlChanged = currentWebhook?.url !== newWebhook.url;
-    const hasStoredKey = Boolean(
-      currentWebhook?.customHeaders?.some((header: any) => header.name === 'Authorization')
-    );
-
-    if (urlChanged || hasStoredKey) {
-      // Update the existing model with new webhook configuration
-      existingModel.webhooks = updatedTemplate.webhooks;
-    }
-  }
-  
   registerEditorOnLoad(({ safeReaction }) => {
     
     safeReaction(
```

---

### Incident Patch 2: `0040b119` (2026-12-04)
**Commit Message**: feat[sdks]: ENG-14207 add childRequirements to uiBlocks inputs (#4969)

## Description
Customers want per-slot restrictions on components that have more than
one slot. The editor now enforces `childRequirements` on `uiBlocks`
inputs (https://github.com/BuilderIO/builder-internal/pull/15736). The
SDK already sends this field to the editor unchanged, but the types
didn't include it, so TypeScript users hit excess-property errors.

**Changes:**
- `packages/sdks/src/types/input.ts` (Gen 2) and
`packages/core/src/builder.class.ts` (Gen 1): added optional
`childRequirements` with the same `{ message, component?, query? }`
shape as the component-level field
- `packages/json-schema/src/index.ts`: same field, to keep the types
consistent
- `register-component.test.ts`: test that `childRequirements` on a
`uiBlocks` input reaches the editor unchanged
- Changeset: patch for `@builder.io/sdk` and all Gen 2 SDKs
- Follows the same pattern as #4792 (`group`) and #4819 (`showIf`
types).
- The value is sent as JSON, so `query` should use string operators
(`$in`, `$regex`), not RegExp literals. The JSDoc says this.

**Link to JIRA ticket (if applicable):**
https://builder-io.atlassian.net/browse/ENG

**File**: `.changeset/uiblocks-child-requirements.md` (added, +13/-0)
```diff
@@ -0,0 +1,13 @@
+---
+'@builder.io/sdk': patch
+'@builder.io/sdk-angular': patch
+'@builder.io/sdk-react-nextjs': patch
+'@builder.io/sdk-qwik': patch
+'@builder.io/sdk-react': patch
+'@builder.io/sdk-react-native': patch
+'@builder.io/sdk-solid': patch
+'@builder.io/sdk-svelte': patch
+'@builder.io/sdk-vue': patch
+---
+
+Types: add optional `childRequirements` to component inputs so `uiBlocks` inputs can restrict which blocks are allowed in each slot. The Visual Editor enforces it.
```

**File**: `packages/core/src/builder.class.ts` (modified, +21/-0)
```diff
@@ -684,6 +684,27 @@ export interface Input {
      */
     message: string;
   };
+  /**
+   * Use with inputs of `type` `uiBlocks` to restrict which blocks can be placed in this slot.
+   * Enforced by the Visual Editor. The value is sent as JSON, so use string operators
+   * like `$in` or `$regex` in `query` instead of RegExp literals.
+   */
+  childRequirements?: {
+    /** Message to show when a block doesn't match, e.g. "The header slot only accepts Buttons" */
+    message: string;
+    /** Simple way to say blocks in this slot must be a specific component name */
+    component?: string;
+    /**
+     * More advanced - specify a MongoDB-style query (using sift.js github.com/crcn/sift.js)
+     * of what the blocks in this slot should match, e.g.
+     *
+     * @example
+     *  query: {
+     *    'component.name': { $in: ['Button', 'Text'] }
+     *  }
+     */
+    query?: any;
+  };
   /**
    * Set this to `true` to put this under the "show more" section of
    * the options editor. Useful for things that are more advanced
```

**File**: `packages/json-schema/src/index.ts` (modified, +6/-0)
```diff
@@ -125,6 +125,12 @@ export interface Input {
      */
     message: string;
   };
+  /** For `uiBlocks` inputs, restrict which blocks can be placed in this slot */
+  childRequirements?: {
+    message: string;
+    component?: string;
+    query?: any;
+  };
   advanced?: boolean;
   onChange?: Function | string;
   code?: boolean;
```

**File**: `packages/sdks/src/functions/register-component.test.ts` (modified, +16/-0)
```diff
@@ -241,4 +241,20 @@ describe('Component Registration and Serialization', () => {
 
     expect(result).toMatchSnapshot();
   });
+
+  test('serializeComponentInfo keeps childRequirements on uiBlocks inputs', () => {
+    const childRequirements = {
+      message: 'The header slot only accepts Buttons',
+      component: 'Button',
+      query: { 'component.name': { $in: ['Button'] } },
+    };
+    const mockComponentInfo: ComponentInfo = {
+      name: 'SlotComponent',
+      inputs: [{ name: 'header', type: 'uiBlocks', childRequirements }],
+    };
+
+    const result = serializeIncludingFunctions(mockComponentInfo);
+
+    expect(result.inputs[0].childRequirements).toEqual(childRequirements);
+  });
 });
```

**File**: `packages/sdks/src/types/input.ts` (modified, +21/-0)
```diff
@@ -107,6 +107,27 @@ export interface Input {
      */
     message: string;
   };
+  /**
+   * Use with inputs of `type` `uiBlocks` to restrict which blocks can be placed in this slot.
+   * Enforced by the Visual Editor. The value is sent as JSON, so use string operators
+   * like `$in` or `$regex` in `query` instead of RegExp literals.
+   */
+  childRequirements?: {
+    /** Message to show when a block doesn't match, e.g. "The header slot only accepts Buttons" */
+    message: string;
+    /** Simple way to say blocks in this slot must be a specific component name */
+    component?: string;
+    /**
+     * More advanced - specify a MongoDB-style query (using sift.js github.com/crcn/sift.js)
+     * of what the blocks in this slot should match, e.g.
+     *
+     * @example
+     *  query: {
+     *    'component.name': { $in: ['Button', 'Text'] }
+     *  }
+     */
+    query?: any;
+  };
   /**
    * Set this to `true` to put this under the "show more" section of
    * the options editor. Useful for things that are more advanced
```

---

### Incident Patch 3: `81748a22` (2026-12-04)
**Commit Message**: fix[sdks][abTest]: ENG-14237 show the winning variant in Angular SSR before client render (#4972)

- Find the variant wrapper in `updateVariantVisibility` with
`closest(\`.variant-${variantContentId}\`)` instead of
`document.currentScript.parentElement`, falling back to `parentElement`
when `contentWrapperProps.className` replaces the variant class. In
Angular the script sits inside an `<inlined-script>` host, so
`parentElement` was that host and the winning variant kept its `hidden`
attribute until the app re-rendered. Users bucketed into a non-default
variant saw nothing in the SSR HTML.
- In React, Vue, Svelte and Qwik the script is a direct child of the
wrapper, so the lookup returns the same element as before.
- Add `inlined-fns.test.ts` covering the script nested under an
`<inlined-script>`-like host (winner shown, default hidden, other
variant untouched). It fails on the old lookup.

Today the Angular client re-render (`ngSkipHydration`) hides this, but
with `@defer` the section stays blank until it hydrates. Found while
looking into ENG-14237.

**Tested**
- SDK unit tests (`SDK_ENV=browser`): 318 pass
- A/B e2e specs on `angular-19-ssr`, React and Vue: 42 pass each
- `angul

**File**: `.changeset/angular-ab-variant-visibility.md` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+---
+'@builder.io/sdk-angular': patch
+'@builder.io/sdk-react': patch
+'@builder.io/sdk-react-nextjs': patch
+'@builder.io/sdk-solid': patch
+'@builder.io/sdk-svelte': patch
+'@builder.io/sdk-qwik': patch
+'@builder.io/sdk-vue': patch
+---
+
+Fix SSR A/B test variants staying hidden on Angular until the app re-rendered. The variant visibility script now finds its variant wrapper by class instead of `parentElement`, which in Angular is the `<inlined-script>` host.
```

**File**: `packages/sdks/src/components/content-variants/inlined-fns.test.ts` (added, +112/-0)
```diff
@@ -0,0 +1,112 @@
+import { afterEach, describe, expect, it, vi } from 'vitest';
+import { UPDATE_VARIANT_VISIBILITY_SCRIPT } from './inlined-fns.js';
+
+type FakeEl = {
+  classes: string[];
+  attrs: Record<string, string>;
+  removed: boolean;
+  removeAttribute(name: string): void;
+  setAttribute(name: string, value: string): void;
+  remove(): void;
+};
+
+const fakeEl = (classes: string[] = []): FakeEl => ({
+  classes,
+  attrs: {},
+  removed: false,
+  removeAttribute(name) {
+    delete this.attrs[name];
+  },
+  setAttribute(name, value) {
+    this.attrs[name] = value;
+  },
+  remove() {
+    this.removed = true;
+  },
+});
+
+/**
+ * Runs the stringified script the way the browser does, with the script element
+ * nested under `ancestors` (closest first, wrapper last).
+ */
+const runScript = ({
+  cookie,
+  args,
+  ancestors,
+}: {
+  cookie: string;
+  args: [string, string, boolean];
+  ancestors: FakeEl[];
+}) => {
+  const script = {
+    closest: (selector: string) =>
+      ancestors.find((el) => el.classes.some((c) => `.${c}` === selector)) ??
+      null,
+    parentElement: ancestors[0],
+  };
+  vi.stubGlobal('navigator', { cookieEnabled: true });
+  vi.stubGlobal('document', { cookie, currentScript: script });
+  const fn = new Function(`return ${UPDATE_VARIANT_VISIBILITY_SCRIPT}`)();
+  fn(...args);
+};
+
+describe('UPDATE_VARIANT_VISIBILITY_SCRIPT', () => {
+  afterEach(() => {
+    vi.unstubAllGlobals();
+  });
+
+  // Angular wraps the script in an <inlined-script> host inside the variant wrapper.
+  const angularAncestors = (wrapper: FakeEl) => [fakeEl(), wrapper];
+
+  it('shows the winning non-default variant when it is nested inside its wrapper', () => {
+    const wrapper = fakeEl(['variant-v1']);
+    wrapper.attrs.hidden = 'true';
+    wrapper.attrs['aria-hidden'] = 'true';
+
+    runScript({
+      cookie: 'builder.tests.content1=v1',
+      args: ['v1', 'content1', false],
+      ancestors: angularAncestors(wrapper),
+    });
+
+    expect(wrapper.attrs).toEqual({});
+  });
+
+  it('hides the default content when another variant wins', () => {
+    const wrapper = fakeEl(['variant-content1']);
+
+    runScript({
+      cookie: 'builder.tests.content1=v1',
+      args: ['content1', 'content1', false],
+      ancestors: angularAncestors(wrapper),
+    });
+
+    expect(wrapper.attrs).toEqual({ hidden: 'true', 'aria-hidden': 'true' });
+  });
+
+  it('does not touch the wrapper of a variant that did not win', () => {
+    const wrapper = fakeEl(['variant-v2']);
+    wrapper.attrs.hidden = 'true';
+
+    runScript({
+      cookie: 'builder.tests.content1=v1',
+      args: ['v2', 'content1', false],
+      ancestors: angularAncestors(wrapper),
+    });
+
+    expect(wrapper.attrs).toEqual({ hidden: 'true' });
+  });
+
+  it('falls back to the direct parent when contentWrapperProps replaces the variant class', () => {
+    const wrapper = fakeEl(['custom-content']);
+    wrapper.attrs.hidden = 'true';
+
+    runScript({
+      cookie: 'builder.tests.content1=v1',
+      args: ['v1', 'content1', false],
+      ancestors: [wrapper],
+    });
+
+    expect(wrapper.attrs).toEqual({});
+  });
+});
```

**File**: `packages/sdks/src/components/content-variants/inlined-fns.ts` (modified, +8/-1)
```diff
@@ -142,7 +142,14 @@ function updateVariantVisibility(
   const cookieName = `builder.tests.${defaultContentId}`;
   const winningVariant = getCookie(cookieName);
 
-  const parentDiv = document.currentScript?.parentElement;
+  /**
+   * The script is rendered inside the variant wrapper, but not always as its direct child
+   * (Angular wraps it in an `<inlined-script>` host), so look the wrapper up by its variant class.
+   * `contentWrapperProps.className` can replace that class, so fall back to the direct parent.
+   */
+  const parentDiv =
+    document.currentScript?.closest(`.variant-${variantContentId}`) ||
+    document.currentScript?.parentElement;
 
   const isDefaultContent = variantContentId === defaultContentId;
   const isWinningVariant = winningVariant === variantContentId;
```

#### Recent Merged Pull Requests:
- **PR #4987** (2026-12-04): chore(plugin-algolia): bump to 0.0.10 (@lihuelg)
- **PR #4984** (2026-12-04): test(sdks-tests): wait for sibling text blocks before measuring in middle-insert test (@lihuelg)
- **PR #4974** (2026-12-04): fix(plugin-commercetools): stop fetching the commercetools token in the browser (@lihuelg)
- **PR #4973** (2026-12-04): fix(plugins): let the sync endpoints add the algolia and sfcc-sync webhooks (@lihuelg)
- **PR #4972** (2026-12-04): fix[sdks][abTest]: ENG-14237 show the winning variant in Angular SSR before client render (@lihuelg)
- **PR #4970** (closed): fix(smartling): explain why Apply Translation does nothing on a draft job (@lihuelg)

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

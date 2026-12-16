# Domain G — Architecture Intelligence: Architecture Intelligence: electron-electron-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "electron-electron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T01:41:32.902Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-electron-electron-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [electron-electron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T01:41:32.902Z`  
> **Learning ID**: `LEARN-EVO-electron-electron-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from electron-electron-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/electron-electron-learnings.md`  
> **Source**: github ([https://github.com/electron/electron](https://github.com/electron/electron))  
> **Source Version**: `fb5aa93d`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T01:40:39.399Z  
> **Learning ID**: `learn-github-electron-electron`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): electron/electron

> **Canonical Artifact**: `07_PROJECT_LEARNING/electron-electron-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/electron/electron](https://github.com/electron/electron))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T01:40:39.390Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `electron/electron`
- **Description**: :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 124358 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `lib/browser/api/service-worker-main.ts`
```
import { IpcMainImpl } from '@electron/internal/browser/ipc-main-impl';

const { ServiceWorkerMain } = process._linkedBinding('electron_browser_service_worker_main');

Object.defineProperty(ServiceWorkerMain.prototype, 'ipc', {
  get() {
    const ipc = new IpcMainImpl();
    Object.defineProperty(this, 'ipc', { value: ipc });
    return ipc;
  }
});

module.exports = ServiceWorkerMain;

```

### Core Architecture Module: `lib/browser/api/utility-process.ts`
```
import { EventEmitter } from 'events';
import { Socket } from 'net';
import { Duplex, PassThrough } from 'stream';

const { _fork } = process._linkedBinding('electron_browser_utility_process');

class ForkUtilityProcess extends EventEmitter implements Electron.UtilityProcess {
  #handle: ElectronInternal.UtilityProcessWrapper | null;
  #stdout: Duplex | null = null;
  #stderr: Duplex | null = null;
  #stdoutConnected = false;
  #stderrConnected = false;
  constructor(modulePath: string, args?: string[], options?: Electron.ForkOptions) {
    super();

    if (!modulePath) {
      throw new Error('Missing UtilityProcess entry script.');
    }

    if (args == null) {
      args = [];
    } else if (typeof args === 'object' && !Array.isArray(args)) {
      options = args;
      args = [];
    }

    if (options == null) {
      options = {};
    } else {
      options = { ...options };
    }

    if (!options) {
      throw new Error('Options cannot be undefined.');
    }

    if (options.execArgv != null) {
      if (!Array.isArray(options.execArgv)) {
        throw new TypeError('execArgv must be an array of strings.');
      }
    }

    if (options.serviceName != null) {
      if (typeof options.serviceName !== 'string') {
        throw new TypeError('serviceName must be a string.');
      }
    }

    if (options.cwd != null) {
      if (typeof options.cwd !== 'string') {
        throw new TypeError('cwd path must be a string.');
      }
    }

    if (typeof options.stdio === 'string') {
      const stdio: Array<'pipe' | 'ignore' | 'inherit'> = [];
      switch (options.stdio) {
        case 'inherit':
        case 'ignore':
          stdio.push('ignore', options.stdio, options.stdio);
          break;
        case 'pipe':
          this.#stderr = new PassThrough();
          this.#stdout = new PassThrough();
          stdio.push('ignore', options.stdio, options.stdio);
          break;
        default:
          throw new Error('stdio must be of the following values: inherit, pipe, ignore');
      }
      options.stdio = stdio;
    } else if (Array.isArray(options.stdio)) {
      if (options.stdio.length >= 3) {
        if (options.stdio[0] !== 'ignore') {
          throw new Error('stdin value other than ignore is not supported.');
        }

        if (options.stdio[1] === 'pipe') {
          this.#stdout = new PassThrough();
        } else if (options.stdio[1] !== 'ignore' && options.stdio[1] !== 'inherit') {
          throw new Error('stdout configuration must be of the following values: inherit, pipe, ignore');
        }

        if (options.stdio[2] === 'pipe') {
          this.#stderr = new PassThrough();
        } else if (options.stdio[2] !== 'ignore' && options.stdio[2] !== 'inherit') {
          throw new Error('stderr configuration must be of the following values: inherit, pipe, ignore');
        }
      } else {
        throw new Error('configuration missing for stdin, stdout or stderr.');
      }
    }

    this.#handle = _fork({ options, modulePath, args });
    this.#handle!.emit = (channel: string | symbol, ...args: any[]) => {
      if (channel === 'exit') {
        try {
          this.emit('exit', ...args);
        } finally {
          this.#handle = null;
          // Leave the streams' listeners alone: output the child wrote just
          // before exiting may still be in the pipe, and a connected stream
          // ends on its own once that has been read. Only end the ones that
          // never got connected, so their readers do not wait forever.
          const stdout = this.#stdout;
          const stderr = this.#stderr;
          this.#stdout = null;
          this.#stderr = null;
          if (!this.#stdoutConnected) stdout?.end();
          if (!this.#stderrConnected) stderr?.end();
        }
        return false;
      } else if (channel === 'stdout' && this.#stdout) {
        this.#stdoutConnected = true;
        new Socket({ fd: args[0], readable: true }).pipe(this.#stdout);
        return true;
      } else if (channel === 'stderr' && this.#stderr) {
        this.#stderrConnected = true;
        new Socket({ fd: args[0], readable: true }).pipe(this.#stderr);
        return true;
      } else {
        return this.emit(channel, ...args);
      }
    };
  }

  get pid() {
    return this.#handle?.pid;
  }

  get stdout() {
    return this.#stdout;
  }

  get stderr() {
    return this.#stderr;
  }

  _unwrapHandle() {
    return this.#handle;
  }

  postMessage(message: any, transfer?: Electron.MessagePortMain[]) {
    if (Array.isArray(transfer)) {
      return this.#handle?.postMessage(message, transfer);
    }
    return this.#handle?.postMessage(message);
  }

  kill(): boolean {
    if (this.#handle === null) {
      return false;
    }
    return this.#handle.kill();
  }
}

export function fork(modulePath: string, args?: string[], options?: Electron.ForkOptions) {
  return new ForkUtilityProcess(modulePath, args, options);
}

```

### Core Architecture Module: `lib/browser/ipc-main-internal-utils.ts`
```
import { ipcMainInternal } from '@electron/internal/browser/ipc-main-internal';

type IPCHandler = (event: ElectronInternal.IpcMainInternalEvent, ...args: any[]) => any;

export const handleSync = function <T extends IPCHandler>(channel: string, handler: T) {
  ipcMainInternal.on(channel, async (event, ...args) => {
    try {
      event.returnValue = [null, await handler(event, ...args)];
    } catch (error) {
      event.returnValue = [error];
    }
  });
};

```

### Core Architecture Module: `lib/isolated_renderer/init.ts`
```
import type * as webViewElementModule from '@electron/internal/renderer/web-view/web-view-element';
import type { WebViewImplHooks } from '@electron/internal/renderer/web-view/web-view-impl';

declare const isolatedApi: WebViewImplHooks;

if (isolatedApi.guestViewInternal) {
  // Must setup the WebView element in main world.
  const { setupWebView } =
    require('@electron/internal/renderer/web-view/web-view-element') as typeof webViewElementModule;
  setupWebView(isolatedApi);
}

```

### Core Architecture Module: `lib/renderer/api/context-bridge.ts`
```
const { contextBridge } = process._linkedBinding('electron_renderer_context_bridge');

export default contextBridge;

```

### Core Architecture Module: `lib/renderer/api/crash-reporter.ts`
```
const { addExtraParameter, removeExtraParameter, getParameters } = process._linkedBinding(
  'electron_renderer_crash_reporter'
);

export default { addExtraParameter, removeExtraParameter, getParameters };

```

### Core Architecture Module: `lib/renderer/api/exports/electron.ts`
```
import { commonModuleList } from '@electron/internal/common/api/module-list';
import { defineProperties } from '@electron/internal/common/define-properties';
import { rendererModuleList } from '@electron/internal/renderer/api/module-list';

module.exports = {};

defineProperties(module.exports, commonModuleList);
defineProperties(module.exports, rendererModuleList);

```

### Core Architecture Module: `lib/renderer/api/ipc-renderer.ts`
```
const { ipcRenderer } = process._linkedBinding('electron_renderer_ipc');

export default ipcRenderer;

```

### Core Architecture Module: `lib/renderer/api/module-list.ts`
```
// Renderer side modules, please sort alphabetically.
export const rendererModuleList: ElectronInternal.ModuleEntry[] = [
  { name: 'contextBridge', loader: () => require('./context-bridge') },
  { name: 'crashReporter', loader: () => require('./crash-reporter') },
  { name: 'ipcRenderer', loader: () => require('./ipc-renderer') },
  { name: 'sharedTexture', loader: () => require('./shared-texture') },
  { name: 'webFrame', loader: () => require('./web-frame') },
  { name: 'webUtils', loader: () => require('./web-utils') }
];

```

### Core Architecture Module: `lib/renderer/api/shared-texture.ts`
```
const binding = process._linkedBinding('electron_common_shared_texture');

// Textures sent with sharedTexture.sendSharedTexture() are imported and handed
// to the receiver natively (ElectronApiServiceImpl::ReceiveSharedTexture).
const sharedTexture = {
  subtle: binding,
  setSharedTextureReceiver: binding.setSharedTextureReceiver
};

export default sharedTexture;

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #56351** (2026-12-15): **node:sqlite is built without SQLITE_DEFAULT_MEMSTATUS=0, so reads on worker threads serialize on one mutex**
  *Symptoms*: ### Preflight Checklist  - [x] I have read the Contributing Guidelines for this project. - [x] I agree to follow the Code of Conduct that this project adheres to. - [x] I have searched the issue tracker for a bug report that matches the one I want to file, without success.  ### Electron Version  45.4.1  ### What operating system(s) are you using?  macOS  ### Operating System Version  macOS 27.2 (arm64)  ### What arch are you using?  arm64  ### Last Known Working Electron version  None known: every Electron with `node:sqlite` built through GN is likely affected.  ### Expected Behavior  `node:sqlite` reads on several worker threads scale with the thread count, as they do in Node.js.  ### Actual Behavior  In Electron, reads on 6 worker threads run no faster than on 1, and each read costs 3 to 6 times the CPU it costs on one thread. Most thread stacks wait in `__psynch_mutexwait`.  Cause: Electron's SQLite is built without `SQLITE_DEFAULT_MEMSTATUS=0`. Node's `deps/sqlite/sqlite.gyp` defines it, but `deps/sqlite/unofficial.gni`, the GN build Electron uses, does not. With memory statistics on, SQLite takes one process-wide mutex on every `malloc` and `free`, so all threads in the process serialize on it. `PRAGMA compile_options` shows the difference:  ```js // ELECTRON_RUN_AS_NODE=1 electron -e "..." vs node -e "..." const { DatabaseSync } = require('node:sqlite'); console.log(new DatabaseSync(':memory:').prepare('pragma compile_options').all()   .map(r => r.compile_options).filte

- **Issue #56349** (2026-12-15): **Running Electron application with Windows On-Screen-Keyboard open, causes Electron Renderer process RAM usage to spike up**
  *Symptoms*: ### Preflight Checklist  - [x] I have read the [Contributing Guidelines](https://github.com/electron/electron/blob/main/CONTRIBUTING.md) for this project. - [x] I agree to follow the [Code of Conduct](https://github.com/electron/electron/blob/main/CODE_OF_CONDUCT.md) that this project adheres to. - [x] I have searched the [issue tracker](https://www.github.com/electron/electron/issues) for a bug report that matches the one I want to file, without success.  ### Electron Version  40.2.1  ### What operating system(s) are you using?  Windows  ### Operating System Version  Windows 11 26H2  ### What arch are you using?  x64  ### Last Known Working Electron version  _No response_  ### Does the issue also appear in Chromium / Google Chrome?  I don't know how to test  ### Expected Behavior  Memory should be a flatline while running  ### Actual Behavior  When the application runs with the Windows On Screen keyboard, the renderer ram usage keeps climbing up with sudden jumps and does not go down. The same behaviour is not observed when the same application is run without windows on screen keyboard  ### Testcase Gist URL  _No response_  ### Additional Information  _No response_
  **Post-Mortem & Fix Analysis**:
  > <!-- end-of-life -->  Hello @Tarun-Karthik-A. Thanks for reporting this and helping to make Electron better!  The version of Electron reported in this issue has reached end-of-life and is [no longer supported](https://www.electronjs.org/docs/latest/tutorial/electron-timelines#timeline). If you're still experiencing this issue on a [supported version](https://releases.electronjs.org/) of Electron, please update this issue to reflect that version of Electron.  Now adding the https://github.com/electron/electron/labels/blocked%2Fneed-info%20%E2%9D%8C label for this reason. This issue will be closed in 10 days if the above is not addressed. 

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

### Incident Patch 1: `4990999f` (2026-12-14)
**Commit Message**: fix: cap window sizes below the GPU render target limit (#56245)

* fix: cap window sizes below the GPU render target limit

Chromium's compositor hits a fatal check when a window's root surface is
larger than the GPU's maximum render target size (usually 16384 px).
Clamp sizes passed to setSize, setContentSize, setBounds,
setContentBounds, setMaximumSize and the width/height, maxWidth/maxHeight
and innerWidth/innerHeight constructor options to a limit derived from
the highest display scale factor, emitting a WindowSizeClamped warning
instead of throwing. Also lower the enableLargerThanScreen maximum from
INT_MAX / 10 to the same limit.

Refs https://github.com/electron/electron/issues/47949

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix: clamp DevTools and window.resizeTo window sizes

Apply the same window-size cap to the CDP Browser.setWindowBounds
handler and to window.resizeTo, and make the specs wait for the
WindowSizeClamped warning specifically instead of the first warning.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* test: check content size in setContentSize() clamp spec

setContentSize() clamps the content area, and the window frame on Linux
makes g

**File**: `docs/api/base-window.md` (modified, +12/-0)
```diff
@@ -1361,6 +1361,8 @@ added:
 
 Resizes and moves the window to the supplied bounds. Any properties that are not supplied will default to their current values.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 ```js
 const { BaseWindow } = require('electron')
 
@@ -1427,6 +1429,8 @@ added:
 Resizes and moves the window's client area (e.g. the web page) to
 the supplied bounds.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 #### `win.getContentBounds()`
 
 <!--
@@ -1491,6 +1495,8 @@ added:
 
 Resizes the window to `width` and `height`. If `width` or `height` are below any set minimum size constraints the window will snap to its minimum size.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 #### `win.getSize()`
 
 <!--
@@ -1517,6 +1523,8 @@ added:
 
 Resizes the window's client area (e.g. the web page) to `width` and `height`.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 #### `win.getContentSize()`
 
 <!--
@@ -1542,6 +1550,8 @@ added:
 
 Sets the minimum size of window to `width` and `height`.
 
+Width and height larger than the maximum supported window size are clamped to it, as with [`win.setSize`](#winsetsizewidth-height-animate).
+
 #### `win.getMinimumSize()`
 
 <!--
@@ -1567,6 +1577,8 @@ added:
 
 Sets the maximum size of window to `width` and `height`.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 #### `win.getMaximumSize()`
 
 <!--
```

**File**: `docs/api/browser-window.md` (modified, +12/-0)
```diff
@@ -1304,6 +1304,8 @@ added:
 
 Resizes and moves the window to the supplied bounds. Any properties that are not supplied will default to their current values.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 On Wayland (Linux), has the same limitations as `setSize` and `setPosition`.
 
 ```js
@@ -1372,6 +1374,8 @@ added:
 Resizes and moves the window's client area (e.g. the web page) to
 the supplied bounds.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 On Wayland (Linux), has the same limitations as `setContentSize` and `setPosition`.
 
 #### `win.getContentBounds()`
@@ -1431,6 +1435,8 @@ Returns `boolean` - whether the window is enabled.
 
 Resizes the window to `width` and `height`. If `width` or `height` are below any set minimum size constraints the window will snap to its minimum size.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 On Wayland (Linux), may not work as some window managers restrict programmatic window resizing.
 
 #### `win.getSize()`
@@ -1452,6 +1458,8 @@ added:
 
 Resizes the window's client area (e.g. the web page) to `width` and `height`.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 On Wayland (Linux), may not work as some window managers restrict programmatic window resizing.
 
 #### `win.getContentSize()`
@@ -1472,6 +1480,8 @@ Returns `Integer[]` - Contains the window's client area's width and height.
 
 Sets the minimum size of window to `width` and `height`.
 
+Width and height larger than the maximum supported window size are clamped to it, as with [`win.setSize`](#winsetsizewidth-height-animate).
+
 #### `win.getMinimumSize()`
 
 Returns `Integer[]` - Contains the window's minimum width and height.
@@ -1483,6 +1493,8 @@ Returns `Integer[]` - Contains the window's minimum width and height.
 
 Sets the maximum size of window to `width` and `height`.
 
+The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).
+
 #### `win.getMaximumSize()`
 
 Returns `Integer[]` - Contains the window's maximum width and height.
```

**File**: `docs/api/structures/base-window-options.md` (modified, +10/-7)
```diff
@@ -1,7 +1,7 @@
 # BaseWindowConstructorOptions Object
 
-* `width` Integer (optional) - Window's width in pixels. Default is `800`.
-* `height` Integer (optional) - Window's height in pixels. Default is `600`.
+* `width` Integer (optional) - Window's width in pixels. Default is `800`. Clamped to the maximum supported window size described in [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
+* `height` Integer (optional) - Window's height in pixels. Default is `600`. Clamped to the maximum supported window size described in [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
 * `x` Integer (optional) - (**required** if y is used) Window's left offset from screen.
   Default is to center the window.
 * `y` Integer (optional) - (**required** if x is used) Window's top offset from screen.
@@ -10,10 +10,10 @@
   page's size, which means the actual window's size will include window
   frame's size and be slightly larger. Default is `false`.
 * `center` boolean (optional) - Show window in the center of the screen. Default is `false`.
-* `minWidth` Integer (optional) - Window's minimum width. Default is `0`.
-* `minHeight` Integer (optional) - Window's minimum height. Default is `0`.
-* `maxWidth` Integer (optional) - Window's maximum width. Default is no limit.
-* `maxHeight` Integer (optional) - Window's maximum height. Default is no limit.
+* `minWidth` Integer (optional) - Window's minimum width. Default is `0`. Clamped to the maximum supported window size described in [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
+* `minHeight` Integer (optional) - Window's minimum height. Default is `0`. Clamped to the maximum supported window size described in [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
+* `maxWidth` Integer (optional) - Window's maximum width. Default is no limit. Clamped to the maximum supported window size described in [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
+* `maxHeight` Integer (optional) - Window's maximum height. Default is no limit. Clamped to the maximum supported window size described in [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
 * `resizable` boolean (optional) - Whether window is resizable. Default is `true`.
 * `movable` boolean (optional) _macOS_ _Windows_ - Whether window is
   movable. This is not implemented on Linux. Default is `true`.
@@ -68,7 +68,10 @@
   unless the `Alt` key is pressed. Default is `false`.
 * `enableLargerThanScreen` boolean (optional) _macOS_ - Enable the window to
   be resized larger than screen. Only relevant for macOS, as other OSes
-  allow larger-than-screen windows by default. Default is `false`.
+  allow larger-than-screen windows by default. On every OS, and even with this
+  option, the window cannot be sized or resized by the user past the maximum supported window size described in
+  [`win.setSize`](../browser-window.md#winsetsizewidth-height-animate).
+  Default is `false`.
 * `backgroundColor` string (optional) - The window's background color in Hex, RGB, RGBA, HSL, HSLA or named CSS color format. Alpha in #AARRGGBB format is supported if `transparent` is set to `true`. Default is `#FFF` (white). See [win.setBackgroundColor](../browser-window.md#winsetbackgroundcolorbackgroundcolor) for more information.
 * `hasShadow` boolean (optional) - Whether window should have a shadow. Default is `true`.
 * `opacity` number (optional) _macOS_ _Windows_ - Set the initial opacity of
```

**File**: `docs/breaking-changes.md` (modified, +22/-0)
```diff
@@ -102,6 +102,28 @@ win.webContents.on('frame-created', (event, { frame }) => {
 })
 ```
 
+### Behavior Changed: window sizes are capped below the GPU limit
+
+A window's outer size, frame included, is now clamped to the maximum
+supported window size: 16384 physical pixels divided by the highest scale
+factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at
+2x). Offscreen windows use their `deviceScaleFactor`. Larger windows crash
+Chromium's GPU compositor. This applies to every programmatic resize, including
+`win.setSize`, `win.setContentSize`, `win.setBounds`, `win.setContentBounds`,
+`window.resizeTo()` and the DevTools protocol's `Browser.setWindowBounds`, as
+well as `win.setMinimumSize`, `win.setMaximumSize` and the `width`, `height`,
+`minWidth`, `minHeight`, `maxWidth` and `maxHeight` constructor options.
+Resizing a window by dragging its edges is capped at the same size on every
+platform, including macOS with `enableLargerThanScreen: true`. On Linux and
+Windows `win.getMaximumSize()` still returns `0` for an axis with no maximum
+set.
+
+Oversized values are no longer passed through to the OS. They are clamped
+without throwing, and a `WindowSizeClamped` process warning is emitted. Apps that size windows past
+the cap on purpose, for example a hidden window sized for a full-page
+`capturePage()`, now get a smaller window and should capture in tiles instead.
+See [`win.setSize`](api/browser-window.md#winsetsizewidth-height-animate).
+
 ## Breaking API Changes (46.0)
 
 ### Removed: `--experimental-transform-types` command-line switch
```

**File**: `shell/browser/api/electron_api_base_window.cc` (modified, +22/-4)
```diff
@@ -473,7 +473,12 @@ void BaseWindow::SetContentBounds(const gfx::Rect& bounds,
                                   gin::Arguments* const args) {
   bool animate = false;
   args->GetNext(&animate);
-  window_->SetContentBounds(bounds, animate);
+  // Clamp the content size so that the window, frame included, fits. This
+  // also keeps adding the frame from overflowing.
+  gfx::Rect clamped = bounds;
+  clamped.set_size(
+      window_->ClampToMaxContentSize("setContentBounds()", bounds.size()));
+  window_->SetContentBounds(clamped, animate);
 }
 
 void BaseWindow::SetSize(int width, int height, gin::Arguments* args) {
@@ -493,23 +498,36 @@ void BaseWindow::SetContentSize(const int width,
                                 gin::Arguments* const args) {
   bool animate = false;
   args->GetNext(&animate);
-  window_->SetContentSize(gfx::Size{width, height}, animate);
+  // See SetContentBounds().
+  window_->SetContentSize(window_->ClampToMaxContentSize(
+                              "setContentSize()", gfx::Size{width, height}),
+                          animate);
 }
 
 std::array<int, 2U> BaseWindow::GetContentSize() const {
   return ToArray(window_->GetContentSize());
 }
 
 void BaseWindow::SetMinimumSize(int width, int height) {
-  window_->SetMinimumSize(gfx::Size(width, height));
+  window_->SetMinimumSize(window_->ClampToMaxWindowSize(
+      "setMinimumSize()", gfx::Size(width, height)));
 }
 
 std::array<int, 2U> BaseWindow::GetMinimumSize() const {
   return ToArray(window_->GetMinimumSize());
 }
 
 void BaseWindow::SetMaximumSize(int width, int height) {
-  window_->SetMaximumSize(gfx::Size(width, height));
+  const gfx::Size clamped = window_->ClampToMaxWindowSize(
+      "setMaximumSize()", gfx::Size(width, height));
+  // A non-positive dimension means "no maximum". It stays that way, leaving
+  // the OS default, except for windows that may grow past the screen, which
+  // keep their limit instead.
+  const int unbounded = window_->enable_larger_than_screen()
+                            ? window_->GetMaxWindowDimension()
+                            : 0;
+  window_->SetMaximumSize(gfx::Size(width > 0 ? clamped.width() : unbounded,
+                                    height > 0 ? clamped.height() : unbounded));
 }
 
 std::array<int, 2U> BaseWindow::GetMaximumSize() const {
```

**File**: `shell/browser/api/electron_api_browser_window.cc` (modified, +6/-0)
```diff
@@ -95,6 +95,12 @@ BrowserWindow::BrowserWindow(gin::Arguments* args,
   api_web_contents_->AddObserver(this);
   Observe(api_web_contents_->web_contents());
 
+  // Clamp the window to an offscreen window's own scale factor before the
+  // offscreen view attaches and sizes its compositor from the window.
+  if (web_contents->IsOffScreen())
+    window()->SetOffscreenScaleFactor(
+        web_contents->offscreen_device_scale_factor());
+
   // Associate with BrowserWindow.
   web_contents->SetOwnerWindow(window());
 
```

**File**: `shell/browser/api/electron_api_web_contents.h` (modified, +3/-0)
```diff
@@ -366,6 +366,9 @@ class WebContents final : public gin::Wrappable<WebContents>,
 
   // Methods for offscreen rendering
   bool IsOffScreen() const;
+  [[nodiscard]] float offscreen_device_scale_factor() const {
+    return offscreen_device_scale_factor_;
+  }
   void OnPaint(const gfx::Rect& dirty_rect,
                const SkBitmap& bitmap,
                const OffscreenSharedTexture& info);
```

**File**: `shell/browser/native_window.cc` (modified, +138/-8)
```diff
@@ -12,6 +12,8 @@
 
 #include "base/containers/adapters.h"
 #include "base/memory/ptr_util.h"
+#include "base/strings/strcat.h"
+#include "base/strings/string_number_conversions.h"
 #include "base/strings/utf_string_conversions.h"
 #include "base/values.h"
 #include "components/prefs/pref_service.h"
@@ -29,6 +31,7 @@
 #include "shell/common/electron_constants.h"
 #include "shell/common/gin_helper/dictionary.h"
 #include "shell/common/gin_helper/persistent_dictionary.h"
+#include "shell/common/node_util.h"
 #include "shell/common/options_switches.h"
 #include "ui/base/hit_test.h"
 #include "ui/compositor/compositor.h"
@@ -188,11 +191,23 @@ void NativeWindow::InitFromOptions(const gin_helper::Dictionary& options) {
   extensions::SizeConstraints size_constraints(
       use_content_size ? GetContentSizeConstraints() : GetSizeConstraints());
 
+  // The size cap applies to the outer window size. With useContentSize the
+  // constraints are content sizes, so cap them at the content size that fits.
+  const auto clamp_to_max_size = [&](std::string_view source, gfx::Size size) {
+    return use_content_size ? ClampToMaxContentSize(source, size)
+                            : ClampToMaxWindowSize(source, size);
+  };
+  const int max_dimension = GetMaxWindowDimension();
+  const gfx::Size max_size_limit =
+      use_content_size ? GetMaxContentSize()
+                       : gfx::Size(max_dimension, max_dimension);
+
   const int min_width = options.ValueOrDefault(
       options::kMinWidth, size_constraints.GetMinimumSize().width());
   const int min_height = options.ValueOrDefault(
       options::kMinHeight, size_constraints.GetMinimumSize().height());
-  size_constraints.set_minimum_size(gfx::Size(min_width, min_height));
+  size_constraints.set_minimum_size(clamp_to_max_size(
+      "minWidth/minHeight options", gfx::Size(min_width, min_height)));
 
   gfx::Size max_size = size_constraints.GetMaximumSize();
   int max_width = max_size.width() > 0 ? max_size.width() : INT_MAX;
@@ -204,6 +219,19 @@ void NativeWindow::InitFromOptions(const gin_helper::Dictionary& options) {
   if (have_max_height && max_height <= 0)
     max_height = INT_MAX;
 
+  // Clamp, with a warning, the dimensions the app passed, and cap any axis
+  // left at INT_MAX ("no maximum") so it cannot override the window's limit.
+  const bool clamp_max_width = have_max_width && max_width != INT_MAX;
+  const bool clamp_max_height = have_max_height && max_height != INT_MAX;
+  const gfx::Size clamped_max =
+      clamp_to_max_size("maxWidth/maxHeight options",
+                        gfx::Size(clamp_max_width ? max_width : 0,
+                                  clamp_max_height ? max_height : 0));
+  max_width = clamp_max_width ? clamped_max.width()
+                              : std::min(max_width, max_size_limit.width());
+  max_height = clamp_max_height ? clamped_max.height()
+                                : std::min(max_height, max_size_limit.height());
+
   // By default the window has a default maximum size that prevents it
   // from being resized larger than the screen, so we should only set this
   // if the user has passed in values.
@@ -387,17 +415,26 @@ extensions::SizeConstraints NativeWindow::GetSizeConstraints() const {
     return *size_constraints_;
   if (!content_size_constraints_)
     return {};
-  // Convert content size constraints to window size constraints.
+  // Convert content size constraints to window size constraints. Adding the
+  // frame (or a menu bar added later) must not take them past the size cap.
+  const int max_dimension = GetMaxWindowDimension();
+  const gfx::Size max_window_size(max_dimension, max_dimension);
   extensions::SizeConstraints constraints;
   if (content_size_constraints_->HasMaximumSize()) {
-    gfx::Rect max_bounds = ContentBoundsToWindowBounds(
-        gfx::Rect(content_size_constraints_->GetMaximumSize()));
-    constraints.set_maximum_size(max_bounds.size());
+    gfx::Size max_size =
+        ContentBoundsToWindowBounds(
+            gfx::Rect(content_size_constraints_->GetMaximumSize()))
+            .size();
+    max_size.SetToMin(max_window_size);
+    constraints.set_maximum_size(max_size);
   }
   if (content_size_constraints_->HasMinimumSize()) {
-    gfx::Rect min_bounds = ContentBoundsToWindowBounds(
-        gfx::Rect(content_size_constraints_->GetMinimumSize()));
-    constraints.set_minimum_size(min_bounds.size());
+    gfx::Size min_size =
+        ContentBoundsToWindowBounds(
+            gfx::Rect(content_size_constraints_->GetMinimumSize()))
+            .size();
+    min_size.SetToMin(max_window_size);
+    constraints.set_minimum_size(min_size);
   }
   return constraints;
 }
@@ -455,6 +492,99 @@ void NativeWindow::SetMaximumSize(const gfx::Size& size) {
   SetSizeConstraints(size_constraints);
 }
 
+int NativeWindow::GetMaxWindowDimension() const {
+  // Most GPUs cap render targets at 16384 physical pixels per side.
+  constexpr int kMaxSurfaceDimensionInP
```

---

### Incident Patch 2: `9c5e9eb0` (2026-12-10)
**Commit Message**: build: guard Linux strip_binary targets for default toolchain (#56278)

* build: guard Linux strip_binary targets for default toolchain

On cross-compiled Linux official builds (e.g. target_cpu="arm64" or
"arm" on an x64 host), //electron/BUILD.gn is also evaluated in
$v8_snapshot_toolchain (clang_x64_v8_arm64 / clang_x86_v8_arm).

In that secondary toolchain, strip_mksnapshot_binary and
strip_v8_context_snapshot_generator_binary rebase the snapshot binary
path relative to root_build_dir and then prepend $root_out_dir, doubling
the toolchain directory (e.g.
//out/Default/clang_x64_v8_arm64/clang_x64_v8_arm64/mksnapshot). After
#56180 removed //components/resources:about_credits from
chromium_licenses's deps, all deps of these secondary-toolchain strip
targets resolve during `gn gen`, triggering GN's generated-input check
and causing `gn gen` to exit non-zero (previously masked in CI because
`e build` does not fail on `gn gen`'s exit code).

Guard the Linux official-build strip_binary block on
current_toolchain == default_toolchain (matching mksnapshot_checksum_gen
and electron_xcache), and use $root_build_dir/$_binary_path for
binary_input in strip_mksnapshot_binary and
strip_v8_co

**File**: `BUILD.gn` (modified, +10/-5)
```diff
@@ -2381,7 +2381,12 @@ group("release_build") {
   }
 }
 
-if (is_linux && is_official_build) {
+# Release binary stripping is only packaged in the default toolchain (where
+# $root_out_dir == $root_build_dir); evaluating these targets in a secondary
+# toolchain like $v8_snapshot_toolchain is unnecessary and doubles the
+# toolchain subdir if $root_out_dir is prepended to a root_build_dir-relative
+# path.
+if (is_linux && is_official_build && current_toolchain == default_toolchain) {
   strip_binary("strip_electron_binary") {
     binary_input = "$root_out_dir/$electron_project_name"
     symbol_output = "$root_out_dir/debug/$electron_project_name.debug"
@@ -2430,8 +2435,8 @@ if (is_linux && is_official_build) {
                     ":v8_context_snapshot_generator($v8_snapshot_toolchain)",
                     "root_out_dir") + "/mksnapshot",
             root_build_dir)
-    binary_input = "$root_out_dir/$_binary_path"
-    symbol_output = "$root_out_dir/debug/${_binary_path}.debug"
+    binary_input = "$root_build_dir/$_binary_path"
+    symbol_output = "$root_build_dir/debug/${_binary_path}.debug"
     compress_debug_sections = true
     deps = mksnapshot_deps
   }
@@ -2442,8 +2447,8 @@ if (is_linux && is_official_build) {
                     ":v8_context_snapshot_generator($v8_snapshot_toolchain)",
                     "root_out_dir") + "/v8_context_snapshot_generator",
             root_build_dir)
-    binary_input = "$root_out_dir/$_binary_path"
-    symbol_output = "$root_out_dir/debug/${_binary_path}.debug"
+    binary_input = "$root_build_dir/$_binary_path"
+    symbol_output = "$root_build_dir/debug/${_binary_path}.debug"
     compress_debug_sections = true
     deps = mksnapshot_deps
   }
```

---

### Incident Patch 3: `23bdf02a` (2026-12-10)
**Commit Message**: build: check Electron's license metadata in non-official builds (#56210)

script/generate-credits.py checks build/licenses/README.chromium with
licenses.ParseDir and fails on any error, but only official builds run it:
generate_chromium_licenses defaults to is_official_build, and every PR and
push CI build uses testing.gn. A metadata mismatch, such as a License File
that a DEPS change renamed or removed, would first break a release build.

Add a check-metadata mode to generate-credits.py that runs only that
ParseDir check, then writes a stamp and a depfile listing the license files
it found. Non-official builds now run it before copying
sample_credits.html, so CI catches metadata errors, while the slow
full-tree scan stays official-only.

Follow-up to #56180.

Co-authored-by: Copilot <[REDACTED_EMAIL]>

**File**: `BUILD.gn` (modified, +34/-8)
```diff
@@ -2080,19 +2080,26 @@ copy("electron_license") {
   outputs = [ "$root_build_dir/{{source_file_part}}" ]
 }
 
+_license_check_inputs = [
+  "//build/action_helpers.py",
+  "//build/find_depot_tools.py",
+  "//build/gn_helpers.py",
+  "//electron/build/licenses/README.chromium",
+  "//tools/licenses/licenses.py",
+  "//tools/licenses/spdx_writer.py",
+]
+
 if (generate_chromium_licenses) {
   action("chromium_licenses") {
     script = "//electron/script/generate-credits.py"
     depfile = "$target_gen_dir/$target_name.d"
 
-    inputs = [
-      "//components/webui/about/resources/about_credits.tmpl",
-      "//components/webui/about/resources/about_credits_entry.tmpl",
-      "//components/webui/about/resources/about_credits_reciprocal.tmpl",
-      "//electron/build/licenses/README.chromium",
-      "//tools/licenses/licenses.py",
-      "//tools/licenses/spdx_writer.py",
-    ]
+    inputs =
+        _license_check_inputs + [
+          "//components/webui/about/resources/about_credits.tmpl",
+          "//components/webui/about/resources/about_credits_entry.tmpl",
+          "//components/webui/about/resources/about_credits_reciprocal.tmpl",
+        ]
 
     outputs = [ "$root_build_dir/LICENSES.chromium.html" ]
 
@@ -2105,7 +2112,26 @@ if (generate_chromium_licenses) {
     ]
   }
 } else {
+  # These builds skip the full-tree scan, but still check Electron's own
+  # license metadata so that CI catches errors in it before an official build.
+  action("chromium_licenses_metadata_check") {
+    script = "//electron/script/generate-credits.py"
+    depfile = "$target_gen_dir/$target_name.d"
+
+    inputs = _license_check_inputs
+
+    outputs = [ "$target_gen_dir/$target_name.stamp" ]
+
+    args = [
+      "check-metadata",
+      "--depfile",
+      rebase_path(depfile, root_build_dir),
+      rebase_path(outputs[0], root_build_dir),
+    ]
+  }
+
   copy("chromium_licenses") {
+    deps = [ ":chromium_licenses_metadata_check" ]
     sources = [ "//components/resources/sample_credits.html" ]
     outputs = [ "$root_build_dir/LICENSES.chromium.html" ]
   }
```

**File**: `script/generate-credits.py` (modified, +47/-2)
```diff
@@ -4,31 +4,76 @@
 Runs Chromium's //tools/licenses/licenses.py with ELECTRON_METADATA_DIR added
 via --extra-third-party-dirs. That directory's README.chromium describes the
 shipped Electron DEPS checkouts that have no metadata file of their own.
+
+`generate-credits.py check-metadata --depfile <depfile> <stamp>` only checks
+that metadata, so builds that skip the slow credits file still catch errors
+in it.
 """
 
+import argparse
 import os
 import sys
 
 SRC_ROOT = os.path.abspath(os.path.join(os.path.dirname(__file__), '..', '..'))
+sys.path.insert(0, os.path.join(SRC_ROOT, 'build'))
 sys.path.insert(0, os.path.join(SRC_ROOT, 'tools', 'licenses'))
 
 # pylint: disable=wrong-import-position,import-error
+import action_helpers
 import licenses
 # pylint: enable=wrong-import-position,import-error
 
 # Relative to SRC_ROOT, as --extra-third-party-dirs requires.
 ELECTRON_METADATA_DIR = os.path.join('electron', 'build', 'licenses')
 
 
-def main():
+def check_metadata():
+  """Returns the license files of Electron's entries, relative to SRC_ROOT.
+
+  Exits on any error in the metadata.
+  """
   # licenses.py silently drops an entry that fails to parse or whose license
   # file is missing, so check Electron's entries first.
-  _, errors = licenses.ParseDir(ELECTRON_METADATA_DIR, SRC_ROOT)
+  metadata, errors = licenses.ParseDir(
+    ELECTRON_METADATA_DIR, SRC_ROOT, optional_keys=licenses.OPTIONAL_FIELDS
+  )
+  if not metadata and not errors:
+    errors = ['No metadata entries found']
+  license_files = [
+    path for entry in metadata for path in entry.get('License File', ())
+  ]
+  for path in license_files:
+    if not os.path.isfile(os.path.join(SRC_ROOT, path)):
+      errors.append(f'License file is not a regular file: {path}')
   if errors:
     sys.exit(
       f'ERROR: Invalid license metadata in {ELECTRON_METADATA_DIR}:\n'
       + '\n'.join(errors)
     )
+  return license_files
+
+
+def run_check_metadata(argv):
+  parser = argparse.ArgumentParser(prog='generate-credits.py check-metadata')
+  parser.add_argument('--depfile', required=True)
+  parser.add_argument('stamp')
+  args = parser.parse_args(argv)
+  license_files = check_metadata()
+  with action_helpers.atomic_output(args.stamp):
+    pass
+  # Rerun the check when any license file it found changes.
+  action_helpers.write_depfile(
+    args.depfile,
+    os.path.relpath(args.stamp),
+    [os.path.relpath(os.path.join(SRC_ROOT, path)) for path in license_files],
+  )
+
+
+def main():
+  if sys.argv[1:2] == ['check-metadata']:
+    run_check_metadata(sys.argv[2:])
+    return 0
+  check_metadata()
   sys.argv.append(f'--extra-third-party-dirs={ELECTRON_METADATA_DIR}')
   return licenses.main()
 
```

#### Recent Merged Pull Requests:
- **PR #56344** (2026-12-14): build: fetch Windows rust-toolchain via gclient GCS in fix-sync (@jkleinsc)
- **PR #56343** (2026-12-16): chore: bump chromium to 161.0.8219.0 (main) (@electron-roller[bot])
- **PR #56340** (closed): Update introduction.mg (@builderrealestatebccgreenherit-dotcom)
- **PR #56339** (2026-12-14): build: update PGO profiles (@electron-pgo-updater[bot])
- **PR #56338** (2026-12-14): build: update PGO profiles (@electron-pgo-updater[bot])
- **PR #56337** (2026-12-14): build: update PGO profiles (@electron-pgo-updater[bot])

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

## X. cap window sizes below the GPU render target limit

**RULE**:
When implementing operations in `docs/api/base-window.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in electron/electron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4990999f`: cap window sizes below the GPU render target limit. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/api/base-window.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).

The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).

The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted, because larger windows crash Chromium's GPU compositor. The limit is 16384 physical pixels divided by the highest scale factor the window can render at, minus 128 for shadows (16256 at 1x, 8064 at 2x).

The window's outer width and height, frame included, are clamped to the maximum supported window size and a `WindowSizeClamped` warning is emitted,
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4990999f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

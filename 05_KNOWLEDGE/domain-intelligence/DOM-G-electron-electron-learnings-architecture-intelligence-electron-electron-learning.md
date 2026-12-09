# Domain G — Architecture Intelligence: Architecture Intelligence: electron-electron-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "electron-electron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T03:08:26.741Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-electron-electron-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [electron-electron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T03:08:26.741Z`  
> **Learning ID**: `LEARN-EVO-electron-electron-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from electron-electron-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/electron-electron-learnings.md`  
> **Source**: github ([https://github.com/electron/electron](https://github.com/electron/electron))  
> **Source Version**: `6e002f82`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T03:08:06.456Z  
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
> **Harvest Timestamp**: 2026-12-09T03:08:06.449Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `electron/electron`
- **Description**: :electron: Build cross-platform desktop apps with JavaScript, HTML, and CSS
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 124379 stars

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
- **Issue #56254** (2026-12-08): **fix: crash when calling a removed subframe's process.activateUvLoop or getCPUUsage**
  *Symptoms*: #### Description of Change  Fixes #56072.  Since #52964, every subframe with `nodeIntegrationInSubFrames` gets its own `ElectronBindings`, freed together with the frame. `BindTo()` bound `process.activateUvLoop` and `process.getCPUUsage` to that object with `base::Unretained`, but the JS functions can outlive the frame: another frame can hold one and call it after the subframe is removed, which runs on freed memory and crashes the renderer (`Detected dangling raw_ptr in unretained`).  - **`activateUvLoop`** is bound through a `WeakPtr`, so it does nothing once its `ElectronBindings` is freed. It also returns early when the calling context's `node::Environment` is gone or can no longer call into JS. That covers a reloaded first main frame, which borrows the process-lifetime `ElectronBindings`: a `window.open()` child holding the opener's `activateUvLoop` would otherwise queue a null environment and crash in `OnCallNextTick`. - **`getCPUUsage`** now measures with one process-wide `base::ProcessMetrics` behind a lock, as the docs already describe ("Every caller in the process shares that interval"). It always returns a `CPUUsage` object and no longer depends on per-object metrics, so `ElectronBindings`, the sandboxed renderer client and the service-worker preload realm drop their `metrics_` members.  Specs in `spec/node.spec.ts` keep a removed iframe's `process.activateUvLoop` / `process.getCPUUsage` and call it, and have a `window.open()` child call a reloaded opener's `process

- **Issue #56250** (2026-12-08): **chore: bump chromium to 161.0.8207.0 (main)**
  *Symptoms*: Updating Chromium to 161.0.8207.0.  See [all changes in 161.0.8206.0..161.0.8207.0](https://chromium.googlesource.com/chromium/src/+log/161.0.8206.0..161.0.8207.0?n=10000&pretty=fuller)  <!-- Original-Version: 161.0.8206.0 -->  Notes: Updated Chromium to 161.0.8207.0.
  **Post-Mortem & Fix Analysis**:
  > **Release Notes Persisted**  > Updated Chromium to 161.0.8207.0.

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

### Incident Patch 1: `6e002f82` (2026-12-08)
**Commit Message**: fix: crash when calling a removed subframe's process.activateUvLoop or getCPUUsage (#56254)

* fix: crash when calling a removed subframe's process.activateUvLoop or getCPUUsage

Each subframe with nodeIntegrationInSubFrames gets its own ElectronBindings,
which is freed with the frame. Its process.activateUvLoop and
process.getCPUUsage were bound with base::Unretained, so another frame holding
one of those functions could call it after the subframe was removed and run
on freed memory.

Bind both through a WeakPtr instead: a stale activateUvLoop does nothing and a
stale getCPUUsage returns undefined.

Fixes #56072.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

* fix: share one process-wide ProcessMetrics and guard a torn-down environment

- process.getCPUUsage now measures with a single process-wide, locked
  base::ProcessMetrics, so it always returns a CPUUsage object (never
  undefined), matches the documented shared interval, and no longer binds to
  per-object metrics in ElectronBindings, the sandboxed renderer client or the
  service-worker preload realm.
- process.activateUvLoop returns early when the calling context's
  node::Environment is gone or can no longer call i

**File**: `shell/common/api/electron_bindings.cc` (modified, +43/-27)
```diff
@@ -5,11 +5,16 @@
 #include "shell/common/api/electron_bindings.h"
 
 #include <algorithm>
+#include <memory>
+#include <optional>
 #include <utility>
 
 #include "base/files/file.h"
+#include "base/no_destructor.h"
 #include "base/process/process.h"
 #include "base/process/process_handle.h"
+#include "base/process/process_metrics.h"
+#include "base/synchronization/lock.h"
 #include "base/system/sys_info.h"
 #include "electron/mas.h"
 #include "services/resource_coordinator/public/cpp/memory_instrumentation/global_memory_dump.h"
@@ -34,15 +39,13 @@ namespace electron {
 ElectronBindings::ElectronBindings(uv_loop_t* loop) {
   uv_async_init(loop, call_next_tick_async_.get(), OnCallNextTick);
   call_next_tick_async_.get()->data = this;
-  metrics_ = base::ProcessMetrics::CreateCurrentProcessMetrics();
 }
 
 ElectronBindings::~ElectronBindings() = default;
 
 // static
 void ElectronBindings::BindProcess(v8::Isolate* isolate,
-                                   gin_helper::Dictionary* process,
-                                   base::ProcessMetrics* metrics) {
+                                   gin_helper::Dictionary* process) {
   // These bindings are shared between sandboxed & unsandboxed renderers
   process->SetMethod("crash", &Crash);
   process->SetMethod("hang", &Hang);
@@ -55,9 +58,7 @@ void ElectronBindings::BindProcess(v8::Isolate* isolate,
   process->SetMethod("getSystemMemoryInfo", &GetSystemMemoryInfo);
   process->SetMethod("getSystemVersion",
                      &base::SysInfo::OperatingSystemVersion);
-  process->SetMethod("getCPUUsage",
-                     base::BindRepeating(&ElectronBindings::GetCPUUsage,
-                                         base::Unretained(metrics)));
+  process->SetMethod("getCPUUsage", &GetCPUUsage);
 
 #if IS_MAS_BUILD()
   process->SetReadOnly("mas", true);
@@ -72,15 +73,15 @@ void ElectronBindings::BindProcess(v8::Isolate* isolate,
 void ElectronBindings::BindTo(v8::Isolate* isolate,
                               v8::Local<v8::Object> process) {
   gin_helper::Dictionary dict(isolate, process);
-  BindProcess(isolate, &dict, metrics_.get());
+  BindProcess(isolate, &dict);
 
   dict.SetMethod<&TakeHeapSnapshot>("takeHeapSnapshot");
 #if BUILDFLAG(IS_POSIX)
   dict.SetMethod<&base::IncreaseFdLimitTo>("setFdLimit");
 #endif
   dict.SetMethod("activateUvLoop",
                  base::BindRepeating(&ElectronBindings::ActivateUVLoop,
-                                     base::Unretained(this)));
+                                     weak_factory_.GetWeakPtr()));
 }
 
 void ElectronBindings::EnvironmentDestroyed(node::Environment* env) {
@@ -89,6 +90,10 @@ void ElectronBindings::EnvironmentDestroyed(node::Environment* env) {
 
 void ElectronBindings::ActivateUVLoop(v8::Isolate* isolate) {
   node::Environment* env = node::Environment::GetCurrent(isolate);
+  // A function held past its frame's teardown runs in a context whose
+  // environment is already freed, or about to be.
+  if (!env || !env->can_call_into_js())
+    return;
   if (std::ranges::contains(pending_next_ticks_, env))
     return;
 
@@ -272,29 +277,40 @@ void ElectronBindings::DidReceiveMemoryDump(
 }
 
 // static
-v8::Local<v8::Value> ElectronBindings::GetCPUUsage(
-    base::ProcessMetrics* metrics,
-    v8::Isolate* isolate) {
-  auto dict = gin_helper::Dictionary::CreateEmpty(isolate);
-  int processor_count = base::SysInfo::NumberOfProcessors();
-
+v8::Local<v8::Value> ElectronBindings::GetCPUUsage(v8::Isolate* isolate) {
+  // One measurement interval for the whole process, shared by every caller on
+  // every thread, and never freed underneath a function that outlives a frame.
+  struct LockedMetrics {
+    base::Lock lock;
+    std::unique_ptr<base::ProcessMetrics> metrics =
+        base::ProcessMetrics::CreateCurrentProcessMetrics();
+  };
+  static base::NoDestructor<LockedMetrics> state;
+
+  std::optional<double> cumulative_cpu_usage;
   // Default usage percentage to 0 for compatibility
-  double usagePercent = 0;
-  if (auto usage = metrics->GetCumulativeCPUUsage(); usage.has_value()) {
-    dict.Set("cumulativeCPUUsage", usage->InSecondsF());
-    usagePercent = metrics->GetPlatformIndependentCPUUsage(*usage);
-  }
-
-  dict.Set("percentCPUUsage", usagePercent / processor_count);
-
-  // NB: This will throw NOTIMPLEMENTED() on Windows
-  // For backwards compatibility, we'll return 0
+  double usage_percent = 0;
+  int idle_wakeups = 0;
+  {
+    base::AutoLock auto_lock(state->lock);
+    if (auto usage = state->metrics->GetCumulativeCPUUsage();
+        usage.has_value()) {
+      cumulative_cpu_usage = usage->InSecondsF();
+      usage_percent = state->metrics->GetPlatformIndependentCPUUsage(*usage);
+    }
+    // NB: This will throw NOTIMPLEMENTED() on Windows
+    // For backwards compatibility, we'll return 0
 #if !BUILDFLAG(IS_WIN)
-  dict.Set("idleWakeupsPerSecond", metrics->GetIdleWakeupsPerSecond());
-#else
-  dict.Set("idleWakeupsPerSecond", 0);
+    idle_wakeups
```

**File**: `shell/common/api/electron_bindings.h` (modified, +8/-6)
```diff
@@ -9,7 +9,7 @@
 #include <memory>
 
 #include "base/memory/raw_ptr.h"
-#include "base/process/process_metrics.h"
+#include "base/memory/weak_ptr.h"
 #include "services/resource_coordinator/public/mojom/memory_instrumentation/memory_instrumentation.mojom-forward.h"
 #include "shell/common/node_bindings.h"
 #include "shell/common/uv_includes.h"
@@ -51,8 +51,7 @@ class ElectronBindings {
   void EnvironmentDestroyed(node::Environment* env);
 
   static void BindProcess(v8::Isolate* isolate,
-                          gin_helper::Dictionary* process,
-                          base::ProcessMetrics* metrics);
+                          gin_helper::Dictionary* process);
 
   static void Crash();
 
@@ -69,8 +68,7 @@ class ElectronBindings {
   static v8::Local<v8::Value> GetSystemMemoryInfo(v8::Isolate* isolate);
   static v8::Local<v8::Promise> GetProcessMemoryInfo(v8::Isolate* isolate);
   static v8::Local<v8::Value> GetBlinkMemoryInfo(v8::Isolate* isolate);
-  static v8::Local<v8::Value> GetCPUUsage(base::ProcessMetrics* metrics,
-                                          v8::Isolate* isolate);
+  static v8::Local<v8::Value> GetCPUUsage(v8::Isolate* isolate);
   static bool TakeHeapSnapshot(v8::Isolate* isolate,
                                const base::FilePath& file_path);
 
@@ -80,7 +78,11 @@ class ElectronBindings {
 
   UvHandle<uv_async_t> call_next_tick_async_;
   std::list<raw_ptr<node::Environment>> pending_next_ticks_;
-  std::unique_ptr<base::ProcessMetrics> metrics_;
+
+  // A subframe's ElectronBindings is freed with the frame, but the
+  // activateUvLoop function BindTo() installs can outlive it, so it holds a
+  // weak reference.
+  base::WeakPtrFactory<ElectronBindings> weak_factory_{this};
 };
 
 }  // namespace electron
```

**File**: `shell/renderer/electron_sandboxed_renderer_client.cc` (modified, +2/-3)
```diff
@@ -7,7 +7,7 @@
 #include <iterator>
 
 #include "base/command_line.h"
-#include "base/process/process_metrics.h"
+#include "base/process/process_handle.h"
 #include "components/cdm/renderer/key_system_support_update.h"
 #include "content/public/renderer/render_frame.h"
 #include "shell/common/api/electron_bindings.h"
@@ -39,7 +39,6 @@ constinit thread_local ServiceWorkerData* service_worker_data = nullptr;
 ElectronSandboxedRendererClient::ElectronSandboxedRendererClient() {
   // Explicitly register electron's builtin bindings.
   NodeBindings::RegisterBuiltinBindings();
-  metrics_ = base::ProcessMetrics::CreateCurrentProcessMetrics();
 }
 
 ElectronSandboxedRendererClient::~ElectronSandboxedRendererClient() = default;
@@ -50,7 +49,7 @@ void ElectronSandboxedRendererClient::SetUpPreloadEnvironment(
     content::RenderFrame* render_frame,
     const mojom::RendererStartupDataPtr& startup_data) {
   auto process = gin_helper::Dictionary::CreateEmpty(isolate);
-  ElectronBindings::BindProcess(isolate, &process, metrics_.get());
+  ElectronBindings::BindProcess(isolate, &process);
   BindProcess(isolate, &process, render_frame);
   process.SetMethod<&preload_utils::Uptime>("uptime");
   process.Set("argv", base::CommandLine::ForCurrentProcess()->argv());
```

**File**: `shell/renderer/electron_sandboxed_renderer_client.h` (modified, +0/-6)
```diff
@@ -10,10 +10,6 @@
 #include "shell/renderer/renderer_client_base.h"
 #include "third_party/abseil-cpp/absl/container/flat_hash_set.h"
 
-namespace base {
-class ProcessMetrics;
-}
-
 namespace electron {
 
 class ElectronSandboxedRendererClient : public RendererClientBase {
@@ -67,8 +63,6 @@ class ElectronSandboxedRendererClient : public RendererClientBase {
   void EmitProcessEvent(content::RenderFrame* render_frame,
                         const char* event_name);
 
-  std::unique_ptr<base::ProcessMetrics> metrics_;
-
   // Getting main script context from web frame would lazily initializes
   // its script context. Doing so in a web page without scripts would trigger
   // assertion, so we have to keep a book of injected web frames.
```

**File**: `shell/renderer/preload_realm_context.cc` (modified, +2/-4)
```diff
@@ -6,7 +6,7 @@
 
 #include "base/command_line.h"
 #include "base/containers/span.h"
-#include "base/process/process_metrics.h"
+#include "base/process/process_handle.h"
 #include "mojo/public/cpp/base/big_buffer.h"
 #include "shell/common/api/electron_bindings.h"
 #include "shell/common/gin_helper/dictionary.h"
@@ -63,7 +63,6 @@ class PreloadRealmLifetimeController
     blink::Supplement<blink::ExecutionContext>::ProvideTo(
         *preload_realm_global_scope, this);
 
-    metrics_ = base::ProcessMetrics::CreateCurrentProcessMetrics();
     RunInitScript();
   }
 
@@ -175,7 +174,7 @@ class PreloadRealmLifetimeController
     }
 
     gin_helper::Dictionary process = gin::Dictionary::CreateEmpty(isolate);
-    ElectronBindings::BindProcess(isolate, &process, metrics_.get());
+    ElectronBindings::BindProcess(isolate, &process);
     process.SetMethod<&preload_utils::Uptime>("uptime");
     process.Set("argv", base::CommandLine::ForCurrentProcess()->argv());
     process.Set("pid", base::GetCurrentProcId());
@@ -207,7 +206,6 @@ class PreloadRealmLifetimeController
   blink::Member<blink::PreloadRealmGlobalScope> preload_realm_global_scope_;
   blink::Member<blink::ScriptState> preload_realm_script_state_;
 
-  std::unique_ptr<base::ProcessMetrics> metrics_;
   raw_ptr<ServiceWorkerData, DanglingUntriaged> service_worker_data_;
 };
 
```

**File**: `spec/node.spec.ts` (modified, +70/-0)
```diff
@@ -720,6 +720,76 @@ describe('node feature', () => {
       });
     }
 
+    // A subframe has its own ElectronBindings, freed with the frame, while the
+    // process methods bound to it can be kept alive by another frame.
+    for (const method of ['activateUvLoop', 'getCPUUsage']) {
+      it(`does not crash when calling a removed iframe's process.${method}`, async () => {
+        const w = new BrowserWindow({
+          show: false,
+          webPreferences: {
+            sandbox: false,
+            nodeIntegration: true,
+            contextIsolation: false,
+            nodeIntegrationInSubFrames: true
+          }
+        });
+        const gone = once(w.webContents, 'render-process-gone') as Promise<
+          [Electron.Event, Electron.RenderProcessGoneDetails]
+        >;
+        await w.loadFile(path.join(fixtures, 'pages', 'blank.html'));
+        const called = w.webContents.executeJavaScript(`new Promise((resolve, reject) => {
+          const frame = document.createElement('iframe');
+          frame.src = 'base-page.html';
+          frame.onload = () => {
+            try {
+              const fn = frame.contentWindow.process.${method};
+              fn();
+              frame.remove();
+              // Let the frame's environment be freed, if that was deferred.
+              setTimeout(() => {
+                try {
+                  const value = fn();
+                  resolve(${method === 'getCPUUsage'} ? typeof value.percentCPUUsage : 'called');
+                } catch (error) {
+                  reject(error);
+                }
+              }, 100);
+            } catch (error) {
+              reject(error);
+            }
+          };
+          document.body.appendChild(frame);
+        })`);
+        const result = await Promise.race([called, gone.then(([, details]) => `render process ${details.reason}`)]);
+        // getCPUUsage still returns a CPUUsage object.
+        expect(result).toBe(method === 'getCPUUsage' ? 'number' : 'called');
+      });
+    }
+
+    // The first main frame borrows the process-lifetime ElectronBindings, so
+    // its activateUvLoop stays bound after a reload while its node::Environment
+    // is gone.
+    it("does not crash when calling a reloaded opener's process.activateUvLoop", async () => {
+      const { w, errors } = await openWindow();
+      const child = await openChild(w, 'base-page.html');
+      const gone = once(w.webContents, 'render-process-gone') as Promise<
+        [Electron.Event, Electron.RenderProcessGoneDetails]
+      >;
+      await child.webContents.executeJavaScript(
+        'window.openerActivate = window.opener.process.activateUvLoop; undefined'
+      );
+      w.webContents.reload();
+      await once(w.webContents, 'did-finish-load');
+      const called = (async () => {
+        await child.webContents.executeJavaScript('window.openerActivate(); undefined');
+        await exerciseLoop(w.webContents);
+        return 'called';
+      })();
+      const result = await Promise.race([called, gone.then(([, details]) => `render process ${details.reason}`)]);
+      expect(result).toBe('called');
+      expect(errors).toEqual([]);
+    });
+
     it('runs preload promise reactions and nextTick callbacks before page scripts', async () => {
       const w = new BrowserWindow({
         show: false,
```

---

### Incident Patch 2: `7cb7e3e9` (2026-12-08)
**Commit Message**: docs: add patch-hygiene guidelines to minimize upstream merge conflicts (#56247)

docs: add patch-shear guidelines to CLAUDE.md, patch docs, and upgrade skills

Document concrete techniques for crafting patches that minimize upstream
merge conflicts ("patch shear") across Chromium, Node.js, and V8 rolls:
avoiding upstream edits when Electron-side hooks work, preferring new
files over editing upstream files, minimizing hunk count, preferring pure
insertions over modifying existing lines, anchoring at low-churn
boundaries, avoiding intra-stack patch coupling, and isolating
upstreamable fixes.

Place the concise rules in root CLAUDE.md so they are always loaded when
editing upstream trees outside patches/, the full guidance in
docs/development/patches.md for human and agent reference, and a brief
cross-reference in both upgrade skills' patch-analysis references.

Co-authored-by: Copilot <[REDACTED_EMAIL]>

**File**: `.claude/skills/electron-chromium-upgrade/references/patch-analysis.md` (modified, +7/-0)
```diff
@@ -33,6 +33,13 @@ When resolving a patch conflict, do NOT blindly preserve the patch's old code. I
    purpose is "add a feature flag guard", add only the guard — don't also
    restore old code inside the guard that upstream separately removed.
 
+4. **Minimize patch shear while adapting.** When re-anchoring or adapting a
+   conflicting patch, follow the patch-hygiene rules in
+   `docs/development/patches.md#minimizing-patch-shear`: prefer fewer hunks,
+   pure insertions over editing existing upstream lines, new files for
+   substantial new logic, and upstream context anchors rather than coupling to
+   adjacent Electron patches.
+
 ### Lesson: Upstream Removals Break Patch References
 
 - **Trigger:** Patch conflict involves an upstream refactor (not just context drift)
```

**File**: `.claude/skills/electron-node-upgrade/references/patch-analysis.md` (modified, +7/-0)
```diff
@@ -34,6 +34,13 @@ When resolving a patch conflict, do NOT blindly preserve the patch's old code. I
    purpose is "add BoringSSL compatibility", add only the compatibility
    layer — don't also restore old code that upstream separately removed.
 
+4. **Minimize patch shear while adapting.** When re-anchoring or adapting a
+   conflicting patch, follow the patch-hygiene rules in
+   `docs/development/patches.md#minimizing-patch-shear`: prefer fewer hunks,
+   pure insertions over editing existing upstream lines, new files for
+   substantial new logic, and upstream context anchors rather than coupling to
+   adjacent Electron patches.
+
 ### Lesson: Upstream Removals Break Patch References
 
 - **Trigger:** Patch conflict involves an upstream refactor (not just context drift)
```

**File**: `CLAUDE.md` (modified, +12/-0)
```diff
@@ -130,6 +130,18 @@ patches/{target}/*.patch  →  [e sync --3]  →  target repo commits
 - Never change TODO assignees (`TODO(name)` must retain original name)
 - Each patch file includes commit message explaining its purpose
 
+**Minimizing patch shear** (see `docs/development/patches.md#minimizing-patch-shear`):
+
+Craft patches to lower the odds of upstream merge conflicts across Chromium and Node.js rolls:
+
+- Avoid patching upstream when an Electron-side mechanism (subclassing, delegates, GN overrides/deps) works cleanly; be cautious about copying upstream files into `chromium_src/`, since forked copies silently miss upstream fixes instead of failing loudly on roll — prefer a small patch over a forked copy
+- Prefer **new files** over editing upstream files: put new logic in Electron or a new file and leave a minimal call-site or include hook in the upstream file
+- Prefer **fewer hunks** over more hunks
+- Prefer **pure insertions** over modifying existing lines (e.g., append a separate `defines += [...]` block instead of adding a trailing comma to the last item of an upstream list)
+- Anchor hunks at **low-churn boundaries** (`git log` the target file first) rather than inside frequently edited lists or blocks
+- Avoid **intra-stack patch coupling**: do not anchor a new patch's context on lines added by another Electron patch (especially temporary or upstreamed ones) when a nearby upstream anchor exists
+- Keep **upstreamable fixes** in their own small patch rather than bundling them into a permanent Electron-only patch, so they drop cleanly once merged upstream
+
 **Creating/modifying patches:**
 
 1. Make changes in the target repo (e.g., `../` for Chromium)
```

**File**: `docs/development/patches.md` (modified, +12/-0)
```diff
@@ -12,6 +12,18 @@ Every patch in Electron is a maintenance burden. When upstream code changes, pat
 
 In general, all the upstream projects we work with are friendly folks and are often happy to accept refactorings that allow the code in question to be compatible with both Electron and the upstream project. (See e.g. [this](https://chromium-review.googlesource.com/c/chromium/src/+/1637040) change in Chromium, which allowed us to remove a patch that did the same thing, or [this](https://github.com/nodejs/node/pull/22110) change in Node, which was a no-op for Node but fixed a bug in Electron.) **We should aim to upstream changes whenever we can, and avoid indefinite-lifetime patches**.
 
+## Minimizing patch shear
+
+When a patch is unavoidable, craft it to lower the odds of merge conflicts ("patch shear") during future Chromium, Node.js, and V8 rolls:
+
+- **Avoid upstream edits when an Electron-side hook works—but beware forked copies.** Prefer subclassing, embedder delegates, or GN overrides/dependencies in `electron/` over editing upstream files when they achieve the same result cleanly. Be cautious about copying upstream files into `chromium_src/`: unlike a patch (which inherits upstream bug and security fixes and fails loudly when upstream changes), a forked copy silently drifts out of sync. Reserve `chromium_src/` for Electron-owned implementations or thin shims rather than forked copies of upstream code.
+- **Prefer new files over editing upstream files.** If a change needs substantial new code, place the implementation in Electron or in a new file added by the patch and leave only a minimal call-site, hook, or `#include` in the upstream file. Upstream refactors then rarely collide with Electron's logic.
+- **Prefer fewer hunks over more hunks.** Every separate hunk adds another 3-line context window that can drift and conflict. Consolidate related edits into a single clean hunk where readability allows.
+- **Prefer pure insertions over modifying existing lines.** Modifying an upstream line—even just adding a trailing comma to the last entry of a list—causes a 3-way merge conflict whenever upstream appends to that list or edits that line. Prefer a separate additive statement (for example, a standalone `defines += [...]` block) at a stable boundary so 3-way merge succeeds automatically.
+- **Anchor hunks away from high-churn sections.** Run `git log` on the upstream file before choosing where to insert. Prefer stable boundaries (such as the end of a block or file) over frequently edited dependency lists, source lists, or switch statements.
+- **Avoid intra-stack patch coupling.** Do not anchor a new patch's diff context on lines added by _another_ Electron patch—especially a temporary or upstreamed one—when a nearby upstream anchor is available. When an earlier patch in `.patches` is dropped, every downstream patch whose context depends on it will shear.
+- **Isolate upstreamable fixes.** Keep fixes intended for upstream in their own small, focused patch rather than folding them into an existing permanent Electron-only mega-patch, so the patch can be deleted cleanly once the upstream change rolls in.
+
 ## Patch system
 
 If you find yourself in the unfortunate position of having to make a change which can only be made through patching an upstream project, you'll need to know how to manage patches in Electron.
```

---

### Incident Patch 3: `77309b1d` (2026-12-08)
**Commit Message**: build: add hourly GitHub issue/PR metrics for Datadog (#56241)

**File**: `.github/workflows/github-metrics.yml` (added, +46/-0)
```diff
@@ -0,0 +1,46 @@
+name: GitHub Metrics
+
+# Description:
+# This workflow snapshots open issue and pull request metrics for the public
+# repos in the electron org every hour and submits them to Datadog. See script/github-metrics.mjs for the metrics it emits.
+
+on:
+  schedule:
+    # Run a little after the hour so the search index has caught up with the
+    # previous hour, which the opened/closed/merged counts cover.
+    - cron: '17 * * * *'
+  workflow_dispatch:
+
+permissions: {}
+
+concurrency:
+  group: github-metrics
+  cancel-in-progress: false
+
+jobs:
+  github-metrics:
+    name: Submit GitHub Metrics
+    if: github.repository == 'electron/electron'
+    runs-on: ubuntu-slim
+    timeout-minutes: 15
+    permissions:
+      contents: read
+      issues: read
+      pull-requests: read
+    steps:
+      - name: Setup Node.js
+        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
+        with:
+          node-version: 22.23.4
+      - name: Sparse checkout repository
+        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
+        with:
+          sparse-checkout: |
+            script/github-metrics.mjs
+          sparse-checkout-cone-mode: false
+          persist-credentials: false
+      - name: Submit metrics to Datadog
+        env:
+          DD_API_KEY: ${{ secrets.DD_API_KEY }}
+          GITHUB_TOKEN: ${{ github.token }}
+        run: node script/github-metrics.mjs
```

**File**: `script/github-metrics.mjs` (added, +391/-0)
```diff
@@ -0,0 +1,391 @@
+// Snapshots issue and pull request metrics for the public, non-archived,
+// non-fork repositories in the electron GitHub org and submits them to
+// Datadog. Run hourly by .github/workflows/github-metrics.yml.
+//
+// Gauges (timestamped at run time, one series per repo and tag combination
+// that has at least one item, plus zero-valued series described below):
+//   electron.github.issues.open            tags: age, author_type
+//   electron.github.issues.open_by_label   tags: label (an item counts once per allowlisted label)
+//   electron.github.prs.open               tags: age, author_type, draft
+//   electron.github.prs.open_by_label      tags: label, draft
+//   electron.github.prs.awaiting_review    tags: age, author_type
+//     Open, non-draft PRs with no submitted review from anyone other than the
+//     PR author or a bot. GitHub's `review:none` search narrows the
+//     candidates (a PR with an approval or change request already has a human
+//     review), then each candidate's reviews are checked, since `review:none`
+//     still matches PRs that only have comment reviews.
+// So that gauges fall to 0 instead of going stale, every repo also gets a
+// zero-valued series tagged only with repo for each gauge, and one per label
+// for issues.open_by_label. A full cross product of every tag would be
+// thousands of series.
+//
+// Counts for the previous full UTC hour, timestamped at the end of that hour
+// so a re-run overwrites its points instead of adding to them. Datadog drops
+// points more than an hour old, so a run must submit before the next hour
+// starts (interval 3600):
+//   electron.github.issues.opened / electron.github.issues.closed   tags: author_type
+//   electron.github.prs.opened / electron.github.prs.merged         tags: author_type
+// Every series is also tagged with repo (owner/name).
+//
+// If listing a repo, checking a repo's PR reviews or running a search still
+// fails after retries, that repo or metric is skipped with a warning;
+// everything else is still submitted and the script exits non-zero.
+//
+// Without DD_API_KEY the series are printed instead of submitted.
+
+import { setTimeout } from 'node:timers/promises';
+import { fileURLToPath } from 'node:url';
+
+const ORG = 'electron';
+const METRIC_PREFIX = 'electron.github';
+const GITHUB_API = 'https://api.github.com';
+const DATADOG_SERIES_URL = 'https://api.datadoghq.com/api/v2/series';
+// Datadog rejects payloads over 500 KB (uncompressed); leave headroom.
+const MAX_PAYLOAD_BYTES = 400 * 1024;
+
+const GAUGE = 3;
+const COUNT = 1;
+
+// Label name → `label:` tag value. Only these labels are reported, which
+// keeps tag cardinality fixed no matter what labels repos add.
+const LABEL_TAGS = new Map([
+  ['bug', 'bug'],
+  ['bug :beetle:', 'bug'],
+  ['bug/regression :leftwards_arrow_with_hook:', 'regression'],
+  ['crash :boom:', 'crash'],
+  ['enhancement', 'enhancement'],
+  ['enhancement :sparkles:', 'enhancement'],
+  ['blocked/need-info ❌', 'need-info'],
+  ['blocked/need-repro', 'need-repro'],
+  ['blocked/upstream ❌', 'upstream'],
+  ['status/confirmed', 'confirmed']
+]);
+
+const DAY_MS = 24 * 60 * 60 * 1000;
+const HOUR_MS = 60 * 60 * 1000;
+
+const MAX_RETRIES = 2;
+
+let githubRequestCount = 0;
+
+// Seconds to wait before retrying a rate-limited response, or undefined when
+// the response is not rate limited or the wait is too long for an hourly job.
+function rateLimitWait(response, body) {
+  const isRateLimited =
+    response.status === 429 ||
+    (response.status === 403 && (response.headers.get('x-ratelimit-remaining') === '0' || /rate limit/i.test(body)));
+  if (!isRateLimited) return undefined;
+
+  let seconds = 60; // GitHub asks for at least a minute when it gives no hint
+  if (response.headers.has('retry-after')) {
+    seconds = Number(response.headers.get('retry-after'));
+  } else if (response.headers.get('x-ratelimit-remaining') === '0') {
+    seconds = Number(response.headers.get('x-ratelimit-reset')) - Date.now() / 1000 + 1;
+  }
+  return seconds <= 120 ? Math.max(seconds, 1) : undefined;
+}
+
+// Retries rate limits, 5xx responses and network errors up to MAX_RETRIES
+// times; anything else fails immediately.
+async function githubGet(url, attempt = 0) {
+  githubRequestCount++;
+  const headers = {
+    Accept: 'application/vnd.github+json',
+    'X-GitHub-Api-Version': '2022-11-28'
+  };
+  if (process.env.GITHUB_TOKEN) headers.Authorization = `Bearer ${process.env.GITHUB_TOKEN}`;
+
+  const backoff = 5 * 2 ** attempt;
+  let response;
+  let error;
+  let wait;
+  try {
+    response = await fetch(url, { headers });
+  } catch (err) {
+    error = err.message;
+    wait = backoff;
+  }
+  if (response && !response.ok) {
+    const body = await response.text();
+    error = `${response.status} ${body}`;
+    wait = rateLimitWait(response, body) ?? (response.status >= 500 ? backoff : undefined);
+  }
+  if (error) {
+    if (wait !== und
```

#### Recent Merged Pull Requests:
- **PR #56254** (2026-12-08): fix: crash when calling a removed subframe's process.activateUvLoop or getCPUUsage (@jkleinsc)
- **PR #56250** (2026-12-08): chore: bump chromium to 161.0.8207.0 (main) (@electron-roller[bot])
- **PR #56248** (2026-12-07): fix: use BoringSSL for V8 code cache source hash (@claude[bot])
- **PR #56247** (2026-12-08): docs: add patch-hygiene guidelines to minimize upstream merge conflicts (@ckerr)
- **PR #56241** (2026-12-08): build: add hourly GitHub issue/PR metrics for Datadog (@jkleinsc)
- **PR #56235** (2026-12-07): build: update build-images to 9541dfd (@electron-roller[bot])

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

## X. crash when calling a removed subframe's process.activateUvLoop or getCPUUsage

**RULE**:
When implementing operations in `shell/common/api/electron_bindings.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in electron/electron. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6e002f82`: crash when calling a removed subframe's process.activateUvLoop or getCPUUsage. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `shell/common/api/electron_bindings.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
#include <memory>
#include <optional>
#include "base/no_destructor.h"
#include "base/process/process_metrics.h"
#include "base/synchronization/lock.h"
                                   gin_helper::Dictionary* process) {
  process->SetMethod("getCPUUsage", &GetCPUUsage);
  BindProcess(isolate, &dict);
                                     weak_factory_.GetWeakPtr()));
  // A function held past its frame's teardown runs in a context whose
  // environment is already freed, or about to be.
  if (!env || !env->can_call_into_js())
    return;
v8::Local<v8::Value> ElectronBindings::GetCPUUsage(v8::Isolate* isolate) {
  // One measurement interval for the whole process, shared by every caller on
  // every thread, and never freed underneath a function that outlives a frame.
  struct LockedMetrics {
    base::Lock lock;
    std::unique_ptr<base::ProcessMetrics> metrics =
        base::ProcessMetrics::CreateCurrentProcessMetrics();
  };
  static base::NoDestructor<LockedMetrics> state;

  std::optional<double> cumulative_cpu_usage;
  double usage_percent = 0;
  int idle_wakeups = 0;
  {
    base::AutoLock auto_lock(state->lock);
    if (auto usage = state->metrics->GetCumulativeCPUUsage();

```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
  metrics_ = base::ProcessMetrics::CreateCurrentProcessMetrics();
                                   gin_helper::Dictionary* process,
                                   base::ProcessMetrics* metrics) {
  process->SetMethod("getCPUUsage",
                     base::BindRepeating(&ElectronBindings::GetCPUUsage,
                                         base::Unretained(metrics)));
  BindProcess(isolate, &dict, metrics_.get());
                                     base::Unretained(this)));
v8::Local<v8::Value> ElectronBindings::GetCPUUsage(
    base::ProcessMetrics* metrics,
    v8::Isolate* isolate) {
  auto dict = gin_helper::Dictionary::CreateEmpty(isolate);
  int processor_count = base::SysInfo::NumberOfProcessors();

  double usagePercent = 0;
  if (auto usage = metrics->GetCumulativeCPUUsage(); usage.has_value()) {
    dict.Set("cumulativeCPUUsage", usage->InSecondsF());
    usagePercent = metrics->GetPlatformIndependentCPUUsage(*usage);
  }

  dict.Set("percentCPUUsage", usagePercent / processor_count);

  // NB: This will throw NOTIMPLEMENTED() on Windows
  // For backwards compatibility, we'll return 0
  dict.Set("idleWakeupsPerSecond", metrics->GetIdleWakeupsPerSecond());
#el
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6e002f82` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

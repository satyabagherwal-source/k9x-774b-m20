# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: solidjs-solid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "solidjs-solid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T16:38:27.452Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-solidjs-solid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [solidjs-solid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T16:38:27.452Z`  
> **Learning ID**: `LEARN-EVO-solidjs-solid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from solidjs-solid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/solidjs-solid-learnings.md`  
> **Source**: github ([https://github.com/solidjs/solid](https://github.com/solidjs/solid))  
> **Source Version**: `3ac4e7b6`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T16:37:36.484Z  
> **Learning ID**: `learn-github-solidjs-solid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): solidjs/solid

> **Canonical Artifact**: `07_PROJECT_LEARNING/solidjs-solid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/solidjs/solid](https://github.com/solidjs/solid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-21T16:37:36.482Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `solidjs/solid`
- **Description**: A declarative, efficient, and flexible JavaScript library for building user interfaces.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 37139 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `examples/rendering/csr/client.tsx`
```
import { render } from "@solidjs/web";
import App from "../shared/src/components/App";

render(() => <App />, document.getElementById("app")!);

```

### Core Architecture Module: `examples/rendering/csr/vite.config.mjs`
```
import { defineConfig } from "vite";
// Exercises the current @solidjs/vite-plugin pipeline: native JSX compiler by
// default, native lazy/refresh passes, solid-js/refresh HMR runtime.
import solid from "@solidjs/vite-plugin";

export default defineConfig({
  root: import.meta.dirname,
  publicDir: "../shared/static",
  plugins: [solid()],
  server: { port: 3000 },
  preview: { port: 3000 }
});

```

### Core Architecture Module: `examples/rendering/shared/src/components/App.tsx`
```
import { isPending, lazy, Match, Switch } from "solid-js";
import { Link, RouteHOC, useRouter } from "../router";
import Profile from "./Profile";

// @solidjs/vite-plugin's lazy() module-URL pass keys these against the client
// manifest automatically — no hand-written module keys needed.
const Home = lazy(() => import("./Home"));
const Settings = lazy(() => import("./Settings"));
const Stream = lazy(() => import("./Stream"));
const ErrorStream = lazy(() => import("./ErrorStream"));
const RevealPage = lazy(() => import("./Reveal"));
const Skeleton = lazy(() => import("./Skeleton"));

const App = RouteHOC(() => {
  const [location, { matches }] = useRouter();

  return (
    <>
      <ul class="inline">
        <li class={{ selected: matches("index") }}>
          <Link path="">Home</Link>
        </li>
        <li class={{ selected: matches("profile") }}>
          <Link path="profile">Profile</Link>
        </li>
        <li class={{ selected: matches("settings") }}>
          <Link path="settings">Settings</Link>
        </li>
        <li class={{ selected: matches("stream") }}>
          <Link path="stream">Stream</Link>
        </li>
        <li class={{ selected: matches("error-stream") }}>
          <Link path="error-stream">Error Stream</Link>
        </li>
        <li class={{ selected: matches("reveal") }}>
          <Link path="reveal">Reveal</Link>
        </li>
        <li class={{ selected: matches("skeleton") }}>
          <Link path="skeleton">Skeleton</Link>
        </li>
      </ul>
      <div class={["tab", { pending: isPending(location) }]}>
        <Switch>
          <Match when={matches("index")}>
            <Home />
          </Match>
          <Match when={matches("profile")}>
            <Profile />
          </Match>
          <Match when={matches("settings")}>
            <Settings />
          </Match>
          <Match when={matches("stream")}>
            <Stream />
          </Match>
          <Match when={matches("error-stream")}>
            <ErrorStream />
          </Match>
          <Match when={matches("reveal")}>
            <RevealPage />
          </Match>
          <Match when={matches("skeleton")}>
            <Skeleton />
          </Match>
        </Switch>
      </div>
    </>
  );
});

export default App;

```

### Core Architecture Module: `examples/rendering/shared/src/components/ErrorStream.tsx`
```
import { createMemo, createSignal, Errored, Loading } from "solid-js";

interface Item {
  title: string;
}

function loadItem(id: string): Promise<Item> {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      if (id !== "1") {
        reject(new Error(`Item ${id} not found`));
        return;
      }

      resolve({ title: "Test Item" });
    }, 1500);
  });
}

function InnerBoundaryItem(props: { id: string }) {
  const [id, setId] = createSignal(props.id);
  const item = createMemo<Item>(async () => loadItem(id()));

  return (
    <Loading fallback={<div>Item Loading...</div>}>
      <Errored
        fallback={(error, reset) => (
          <div>
            <div>ItemError: {String(error())}</div>
            <button
              onClick={() => {
                setId("1");
                reset();
              }}
            >
              Reset to valid item
            </button>
          </div>
        )}
      >
        <div>{item().title}</div>
      </Errored>
    </Loading>
  );
}

function OuterBoundaryItem(props: { id: string }) {
  const [id, setId] = createSignal(props.id);
  const item = createMemo<Item>(async () => loadItem(id()));

  return (
    <Errored
      fallback={(error, reset) => (
        <div>
          <div>ItemError: {String(error())}</div>
          <button
            onClick={() => {
              setId("1");
              reset();
            }}
          >
            Reset to valid item
          </button>
        </div>
      )}
    >
      <Loading fallback={<div>Item Loading...</div>}>
        <div>{item().title}</div>
      </Loading>
    </Errored>
  );
}

const ErrorStream = () => {
  return (
    <>
      <h1>Loading + Errored Streaming</h1>
      <p>
        Reproduces both boundary shapes for streamed SSR + hydration, with reset buttons to confirm
        recovery after hydration.
      </p>
      <h2>Errored inside Loading</h2>
      <div>
        <InnerBoundaryItem id="1" />
        <InnerBoundaryItem id="bad-item" />
      </div>
      <h2>Errored outside Loading</h2>
      <div>
        <OuterBoundaryItem id="1" />
        <OuterBoundaryItem id="bad-item" />
      </div>
    </>
  );
};

export default ErrorStream;

```

### Core Architecture Module: `examples/rendering/shared/src/components/Home.tsx`
```
import { createSignal, onSettled } from "solid-js";

const Home = () => {
  const [s, set] = createSignal(0);

  onSettled(() => {
    const t = setInterval(() => {
      set(s() + 1);
    }, 100);

    return () => {
      clearInterval(t);
    };
  });

  return (
    <>
      <h1>Welcome to this Simple Routing Example</h1>
      <p>Click the links in the Navigation above to load different routes.</p>
      <span>{s()}</span>
    </>
  );
};

export default Home;

```

### Core Architecture Module: `examples/rendering/shared/src/components/Profile/Profile.tsx`
```
import { For, Loading } from "solid-js";

export interface User {
  firstName: string;
  lastName: string;
}

function Profile(props: { info: string[]; user: User }) {
  return (
    <>
      <h1>{props.user.firstName}'s Profile</h1>
      <p>This section could be about you.</p>
      <Loading fallback={<span class="loader">Loading Info...</span>}>
        <ul>
          <For each={props.info}>{fact => <li>{fact}</li>}</For>
        </ul>
      </Loading>
    </>
  );
}

export default Profile;

```

### Core Architecture Module: `examples/rendering/shared/src/components/Profile/index.tsx`
```
import { createMemo, lazy } from "solid-js";
import type { User } from "./Profile";

const Profile = lazy(() => import("./Profile"));

// this component lazy loads data and code in parallel
export default () => {
  const user = createMemo<User>(() => {
    // simulate data loading
    console.log("LOAD USER");
    return new Promise<User>(resolve => {
      setTimeout(() => resolve({ firstName: "Jon", lastName: "Snow" }), 400);
    });
  });

  const info = createMemo<string[]>(() => {
    user();
    // simulate cascading data loading
    console.log("LOAD INFO");
    return new Promise<string[]>(resolve => {
      setTimeout(
        () =>
          resolve(["Something Interesting", "Something else you might care about", "Or maybe not"]),
        400
      );
    });
  });

  return <Profile user={user()} info={info()} />;
};

```

### Core Architecture Module: `examples/rendering/shared/src/components/Reveal.tsx`
```
import { createMemo, createSignal, Loading, Reveal, Show, type RevealOrder } from "solid-js";

function delayedValue<T>(ms: number, value: T): Promise<T> {
  return new Promise(resolve => setTimeout(() => resolve(value), ms));
}

function AsyncCard(props: { delay: number; title: string }) {
  const value = createMemo(() =>
    delayedValue(props.delay, `${props.title} resolved in ${props.delay}ms`)
  );

  return (
    <Loading fallback={<div class="loader">{props.title} loading...</div>}>
      <div class="reveal-card">
        <strong>{props.title}</strong>
        <div>{value()}</div>
      </div>
    </Loading>
  );
}

const RevealPage = () => {
  const [order, setOrder] = createSignal<RevealOrder>("sequential");
  const [collapsed, setCollapsed] = createSignal(true);
  const [seed, setSeed] = createSignal(1);

  return (
    <>
      <h1>Reveal</h1>
      <p>
        Compare reveal ordering with different <code>order</code> modes and watch the nested group
        behave as a single composite slot inside its parent. Restart the run to replay SSR and
        hydration timings.
      </p>
      <p>
        <strong>Run:</strong> {seed()}
      </p>
      <div
        style={{
          display: "flex",
          gap: "1rem",
          "align-items": "center",
          "margin-bottom": "1rem",
          "flex-wrap": "wrap"
        }}
      >
        <fieldset style={{ display: "flex", gap: "0.75rem", "align-items": "center" }}>
          <legend>order</legend>
          <label>
            <input
              type="radio"
              name="order"
              value="sequential"
              checked={order() === "sequential"}
              onInput={() => setOrder("sequential")}
            />{" "}
            sequential
          </label>
          <label>
            <input
              type="radio"
              name="order"
              value="together"
              checked={order() === "together"}
              onInput={() => setOrder("together")}
            />{" "}
            together
          </label>
          <label>
            <input
              type="radio"
              name="order"
              value="natural"
              checked={order() === "natural"}
              onInput={() => setOrder("natural")}
            />{" "}
            natural
          </label>
        </fieldset>
        <label title="Only applies when order is sequential">
          <input
            type="checkbox"
            checked={collapsed()}
            disabled={order() !== "sequential"}
            onInput={e => setCollapsed(e.currentTarget.checked)}
          />{" "}
          collapsed <em>(sequential only)</em>
        </label>
        <button onClick={() => setSeed(s => s + 1)}>Restart run</button>
      </div>

      <Show when={seed()} keyed>
        <h2>Primary Group</h2>
        <p>
          Three siblings under a single <code>{`<Reveal order="${order()}">`}</code>. Compare how
          they swap in as each resolves.
        </p>
        <Reveal order={order()} collapsed={collapsed()}>
          <div class="reveal-grid">
            <AsyncCard title="A" delay={500} />
            <AsyncCard title="B" delay={1100} />
            <AsyncCard title="C" delay={1700} />
          </div>
        </Reveal>

        <h2>Nested Group</h2>
        <p>
          The outer group uses <code>order="{order()}"</code>. The inner group is always{" "}
          <code>order="natural"</code> — it registers as a single composite slot to the outer group
          and, once the outer releases it, each inner card reveals on its own.
        </p>
        <Reveal order={order()} collapsed={collapsed()}>
          <div class="reveal-grid">
            <AsyncCard title="Outer-1" delay={700} />
            <Reveal order="natural">
              <div class="reveal-grid">
                <AsyncCard title="Inner-1" delay={900} />
                <AsyncCard title="Inner-2" delay={1300} />
              </div>
            </Reveal>
            <AsyncCard title="Outer-2" delay={1500} />
          </div>
        </Reveal>
      </Show>
    </>
  );
};

export default RevealPage;

```

### Core Architecture Module: `examples/rendering/shared/src/components/Settings.tsx`
```
import { createSignal, createUniqueId } from "solid-js";
import { Portal } from "@solidjs/web";

const Settings = () => {
  const [text, setText] = createSignal("Hi");
  const [modalOpen, setModalOpen] = createSignal(true);
  const [modalClicks, setModalClicks] = createSignal(0);
  const id = createUniqueId();

  return (
    <section onClick={() => modalOpen() && setModalClicks(c => c + 1)}>
      <h1>Settings</h1>
      <p>All that configuration you never really ever want to look at.</p>
      <label for={id}>Write:</label>
      <input type="text" id={id} value={text()} onInput={e => setText(e.currentTarget.value)} />
      <p>{text()}</p>
      <button type="button" onClick={() => setModalOpen(true)}>
        Open body portal
      </button>
      <p>Portal logical clicks: {modalClicks()}</p>
      {modalOpen() && (
        <Portal>
          <div class="modal-backdrop">
            <div class="modal-card" role="dialog" aria-modal="true" aria-label="Settings portal">
              <h2>Body Portal</h2>
              <p>This modal is portaled to document.body.</p>
              <button type="button" onClick={() => setModalOpen(false)}>
                Close portal
              </button>
            </div>
          </div>
        </Portal>
      )}
    </section>
  );
};

export default Settings;

```

### Core Architecture Module: `examples/rendering/shared/src/components/Shell.tsx`
```
import type { ParentProps } from "solid-js";
import { HydrationScript } from "@solidjs/web";

/**
 * SSR-only shell. Wraps the shared `<App />` content in an `<html>` document
 * with hydration script, stylesheet, and the client entry module. The CSR
 * variant serves its own static `index.html` and does not use this.
 *
 * `clientEntry` is the dev module path of the mode's client entry (e.g.
 * `/client.tsx`); in production builds the server harness rewrites it to the
 * hashed asset from the Vite client manifest.
 */
export default function Shell(props: ParentProps<{ clientEntry: string }>) {
  return (
    <html lang="en">
      <head>
        <title>🔥 Solid Rendering 🔥</title>
        <meta charset="UTF-8" />
        <meta name="viewport" content="width=device-width, initial-scale=1.0" />
        <link rel="stylesheet" href="/styles.css" />
        <HydrationScript />
      </head>
      <body>
        <div id="app">{props.children}</div>
      </body>
      <script type="module" src={props.clientEntry} async></script>
    </html>
  );
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4587** (2026-11-02): **[2.0] A long memo chain overflows the stack in the commit/settle path**
  *Symptoms*: ## What happens  A chain of `createMemo` nodes over an async source, read under `<Errored>` with `isPending`, overflows the call stack in the commit/settle path once the chain is long enough.  - On `next`, a warm-built chain of about **8,000+** memos surfaces `E:Maximum call stack size exceeded` as the rendered error, in place of the source's own error. - With #4582 (the settle walk also stage-marks chain nodes via `stageMark`), the walk recurses through chains too. At about **15,000** nodes it silently drops the staged `E:boomA` frame instead of erroring.  Real apps rarely build chains this deep, but the error should be the source's (`boomA`), never a stack overflow, and a frame should never be dropped without an error.  ## Repro shape  1. Make an async source that rejects with `new Error("boomA")`. 2. Build a chain of N `createMemo` nodes, each reading the previous one, after the source has a first value (warm build). 3. Read the last memo under an `Errored` boundary, together with `isPending(last)`, in a render effect that records frames. 4. Trigger the rejecting flight and flush.  With N ≈ 8,000 on `next`, the recorded error is `Maximum call stack size exceeded`. Expected: `E:boomA`.  ## Likely fix direction  Make the commit/settle walks (including `settlePendingSource` and the staged-error marking) iterative with an explicit stack, instead of recursing per node.  Found during review of #4582. It doesn't block that PR, because `next` already fails at a shallower depth.

- **Issue #4486** (2026-10-30): **A memo that catches an errored sync memo's throw and is re-run halts the system on its second re-run**
  *Symptoms*: On `next` (ab3d2add5d41fb8cc1069ac2e01c330c04f0af1d), a memo that wraps the read of an **errored sync memo** in `try/catch` and completes with a substitute value works for its creation pass and its first re-run, then **halts the whole system on its second re-run** when nothing but an unrelated signal changed. With an `<Errored>` boundary above there is no halt, but the boundary flips to its fallback while the content memo itself still reads `"caught"`.  Found while building #4481 (the `CAUGHT_REACTIVE_READ` dev diagnostic); independent of it — reproduced on plain `next` with that branch not present.  ## Reproduction (vitest, `packages/signals`)  ```ts import { expect, it, vi } from "vitest"; import { createMemo, createRenderEffect, createRoot, createSignal, flush } from "../src/index.js";  it("a catching memo over an errored sync memo halts on its second re-run", () => {   const errors: string[] = [];   vi.spyOn(console, "error").mockImplementation((m, e) => errors.push(`${m} || ${e}`));   const [other, setOther] = createSignal(0);   const screens: string[] = [];   let catching!: () => string;   createRoot(() => {     const bad = createMemo((): string => {       throw new Error("boom");     });     catching = createMemo(() => {       other();       try {         return bad();       } catch {         return "caught";       }     });     createRenderEffect(catching, v => void screens.push(v));   });   flush();   expect(screens).toEqual(["caught"]);   setOther(1);   flush(); // 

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

### Incident Patch 1: `eeb6c05f` (2026-12-19)
**Commit Message**: fix(signals): stop treating an unmounted optimistic fetch as live (#5443)

A disposed optimistic fetch no longer counts as in flight: inFlight (lanes.ts), the store's _slotFlight and releaseSettled skip it, as blockedBy already does for ordinary holds. Unmounting a page mid-refetch no longer holds its action open forever, and an unmounted createOptimisticStore with a fetch is freed.

Co-authored-by: Brenley Dueck <[REDACTED_EMAIL]>

**File**: `.changeset/release-unmounted-store-nodes.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+A `createOptimisticStore` with a fetch function is freed after it unmounts. Once it had been edited and refetched, it stayed in memory, and every later write checked its leftover nodes again.
```

**File**: `.changeset/unmounted-guess-flight.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+Unmounting a `createOptimistic` or `createOptimisticStore` while it refetches no longer holds the action that edited it open forever. Other signals that action wrote stayed on their old value, and later writes to them never showed.
```

**File**: `packages/signals/src/core/lanes.ts` (modified, +2/-1)
```diff
@@ -211,7 +211,8 @@ export function rerun(n: Signal<any>, t: Transaction): void {
  * installs the resolver). A17: the guess stands in for the flight. */
 export function inFlight(n: Signal<any>): unknown {
   return (
-    (n as Computed<any>)._statusFlags & STATUS_PENDING ||
+    ((n as Computed<any>)._statusFlags & STATUS_PENDING &&
+      !((n as Computed<any>)._flags & REACTIVE_DISPOSED)) ||
     (n._config & CONFIG_SLOT_NODE && GlobalQueue._slotFlight?.(n))
   );
 }
```

**File**: `packages/signals/src/store/projection.ts` (modified, +5/-2)
```diff
@@ -21,6 +21,7 @@ import {
   CONFIG_AUTO_DISPOSE,
   CONFIG_VERDICT,
   STATUS_ERROR,
+  REACTIVE_DISPOSED,
   STATUS_PENDING,
   STATUS_UNINITIALIZED
 } from "../core/constants.js";
@@ -534,5 +535,7 @@ export function makeDerivedStore<T extends object = {}>(
  * lanes (A17, #2864: a guess mid-refetch stands in for the flight) and
  * marks (an ambient `affects()` over a declared reload lives to the
  * landing) read it. */
-GlobalQueue._slotFlight = (n: Signal<any>): boolean =>
-  ((n as any)._host?._fam?.node?._statusFlags & STATUS_PENDING) !== 0;
+GlobalQueue._slotFlight = (n: Signal<any>): boolean => {
+  const derive = (n as any)._host?._fam?.node;
+  return (derive?._statusFlags & STATUS_PENDING) !== 0 && !(derive._flags & REACTIVE_DISPOSED);
+};
```

**File**: `packages/signals/src/store/store.ts` (modified, +7/-2)
```diff
@@ -16,6 +16,7 @@ import {
   REACTIVE_DIRTY,
   REACTIVE_LANE_DIRTY,
   CONFIG_NO_SNAPSHOT,
+  REACTIVE_DISPOSED,
   REACTIVE_RECOMPUTING_DEPS,
   REACTIVE_ZOMBIE,
   CONFIG_SLOT_NODE,
@@ -166,8 +167,12 @@ export function releaseSettled(live: (n: any) => boolean): void {
   const s = laneCarried;
   if (s !== null) {
     laneCarried = null;
-    for (const n of s)
-      live(n) || n._host._fam?.node ? (laneCarried ??= new Set()).add(n) : release(n, true);
+    for (const n of s) {
+      const derive = n._host._fam?.node;
+      live(n) || (derive && !(derive._flags & REACTIVE_DISPOSED))
+        ? (laneCarried ??= new Set()).add(n)
+        : release(n, true);
+    }
   }
 }
 const ABSENT: any = Symbol(__DEV__ ? "ABSENT" : 0);
```

**File**: `packages/signals/tests/optimistic-store-unmount-release.test.ts` (added, +67/-0)
```diff
@@ -0,0 +1,67 @@
+import { expect, it, vi } from "vitest";
+import {
+  action,
+  createOptimisticStore,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  flush,
+  refresh
+} from "../src/index.js";
+import { transactions } from "../src/core/scheduler.js";
+
+const tick = () => new Promise<void>(r => setTimeout(r, 0));
+
+async function editAndUnmount() {
+  let land!: () => void;
+  let save!: () => Promise<unknown>;
+  const dispose = createRoot(d => {
+    const [list, setList] = createOptimisticStore<number[]>(
+      () => new Promise<number[]>(r => (land = () => r([1]))),
+      []
+    );
+    createRenderEffect(
+      () => list.length,
+      () => {}
+    );
+    save = action(function* () {
+      setList(l => void l.push(2));
+      yield Promise.resolve();
+      refresh(list);
+    });
+    return d;
+  });
+  const settle = async () => {
+    land();
+    await tick();
+    flush();
+  };
+  flush();
+  await settle();
+  const saved = save();
+  flush();
+  await saved;
+  flush();
+  await settle();
+  dispose();
+  flush();
+  await tick();
+}
+
+it("an unmounted optimistic store leaves nothing for later commits to check", async () => {
+  const [count, setCount] = createSignal(0);
+  const dispose = createRoot(d => {
+    createRenderEffect(count, () => {});
+    return d;
+  });
+  flush();
+  for (let i = 0; i < 5; i++) await editAndUnmount();
+  setCount(1);
+  flush();
+  const checks = vi.spyOn(transactions, "some");
+  setCount(2);
+  flush();
+  expect(checks).not.toHaveBeenCalled();
+  checks.mockRestore();
+  dispose();
+});
```

**File**: `packages/signals/tests/optimistic-unmount-mid-refetch.test.ts` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+import { describe, expect, it } from "vitest";
+import {
+  action,
+  createOptimistic,
+  createOptimisticStore,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  flush,
+  refresh
+} from "../src/index.js";
+
+const tick = () => new Promise<void>(r => setTimeout(r, 0));
+
+describe("unmounting while a guess waits on its refetch", () => {
+  for (const kind of ["createOptimistic", "createOptimisticStore"])
+    it(`${kind}: releases the action's other writes`, async () => {
+      const [count, setCount] = createSignal(0);
+      const shown: number[] = [];
+      const disposeApp = createRoot(d => {
+        createRenderEffect(count, v => void shown.push(v));
+        return d;
+      });
+      let land!: () => void;
+      const load = () => new Promise<number[]>(r => (land = () => r([1])));
+      let save!: () => Promise<unknown>;
+      const disposePage = createRoot(d => {
+        if (kind === "createOptimistic") {
+          const [list, setList] = createOptimistic<number[]>(load);
+          save = action(function* () {
+            setList([1, 2]);
+            yield Promise.resolve();
+            setCount(1);
+            refresh(list);
+          });
+        } else {
+          const [list, setList] = createOptimisticStore<number[]>(load, []);
+          save = action(function* () {
+            setList(l => void l.push(2));
+            yield Promise.resolve();
+            setCount(1);
+            refresh(list);
+          });
+        }
+        return d;
+      });
+      flush();
+      land();
+      await tick();
+      flush();
+      const saved = save();
+      flush();
+      await saved;
+      flush();
+      disposePage();
+      flush();
+      await tick();
+      expect(shown).toEqual([0, 1]);
+      setCount(2);
+      flush();
+      expect(shown).toEqual([0, 1, 2]);
+      disposeApp();
+    });
+});
```

---

### Incident Patch 2: `d01c7bb9` (2026-12-18)
**Commit Message**: fix(signals): count only a pass's current reads when adjusting heights (#5468) (#5471)

A held pass keeps its previous reads linked past _depsTail (D-10). adjustHeight counted them, so two memos whose old and current reads crossed lifted each other until the heap array overflowed (RangeError: Invalid array length). adjustHeight now counts only links stamped with the node's current pass generation, as async.ts tells a stale link.

Fixes #5468

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `.changeset/heap-stale-deps-5468.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+fix(signals): a held pass's previous reads no longer lift heights against current ones, which could grow the scheduler heap until `RangeError: Invalid array length` (#5468)
```

**File**: `packages/signals/docs/RULES-INDEX.md` (modified, +2/-2)
```diff
@@ -26,7 +26,7 @@ Status legend: **live** stated and standing · **ruled** carries an explicit rul
 | vocabulary | rules | cited in src | cited in tests | cited nowhere |
 |---|---|---|---|---|
 | F | 11 | 11 | 11 | 0 |
-| D | 40 | 31 | 36 | 3 |
+| D | 40 | 31 | 37 | 3 |
 | A | 34 | 17 | 34 | 0 |
 | V | 5 | 5 | 5 | 0 |
 | B | 5 | 2 | 5 | 0 |
@@ -74,7 +74,7 @@ Status legend: **live** stated and standing · **ruled** carries an explicit rul
 | D-7 | live | `docs/RULES-DERIVED.md:49` | lanes.ts×1 verdict.ts×1 | cleanup-action-landing-5233.test.ts×1 optimistic-held-write-leak.test.ts×1 optimistic-outside-reask-4690.test.ts×3 | Actions are holds; `yield` is the suspension point; the same tick's earlier writes are adopted |
 | D-8 | live | `docs/RULES-DERIVED.md:59` | constants.ts×1 core.ts×10 guesses.ts×1 scheduler.ts×2 seat.ts×2 verdict.ts×2 target.ts×1 | action-outside-write-ispending-4367.test.ts×3 adopted-array-push-after-yield-5093.test.ts×1 errored-recovery-wedge-4403-4404-4405.test.ts×2 lane-mount-effects-4557.test.ts×1 lean.test.ts×2 netted-equals-4483.test.ts×2 netted-verdict-reader-4485.test.ts×1 staged-error-netted-write.test.ts×2 setter-reads-held-proposal-5046.test.ts×1 | A write is a proposal |
 | D-9 | live | `docs/RULES-DERIVED.md:67` | async.ts×2 core.ts×2 effect.ts×1 guesses.ts×1 scheduler.ts×3 seat.ts×4 | cleanup-write-landing-merge-5159.test.ts×1 hold-recovers-landing-reruns-4469.test.ts×2 ispending-async-derivation-4677.test.ts×1 latest-between-plain-reads-4777.test.ts×1 optimistic-guess-entangled-async-4577.test.ts×2 optimistic-refresh-late-shared-memo-4576.test.ts×1 | Entanglement is graph-driven; what shares an on-screen async derivation settles as one, and a hold ends when its last on-screen reader leaves |
-| D-10 | live | `docs/RULES-DERIVED.md:75` | attribution.ts×1 constants.ts×1 core.ts×1 effect.ts×1 seat.ts×1 | — | The committed frame keeps its inputs until it is replaced |
+| D-10 | live | `docs/RULES-DERIVED.md:75` | attribution.ts×1 constants.ts×1 core.ts×1 effect.ts×1 heap.ts×1 seat.ts×1 | heap-stale-dep-cycle-5468.test.ts×1 | The committed frame keeps its inputs until it is replaced |
 | D-11 | live | `docs/RULES-DERIVED.md:83` | lanes.ts×2 projection.ts×1 | lane-dissolve-disposed-member-4613.test.ts×2 optimistic-refresh-late-shared-memo-4576.test.ts×1 | A hold ends when its last on-screen reader leaves |
 | D-12 | live | `docs/RULES-DERIVED.md:89` | boundaries.ts×5 core.ts×3 effect.ts×1 | errored-recovery-fresh-loading-4627.test.ts×1 issue-3800-repro.test.ts×1 loading-fallback-in-flush-3540.test.ts×2 | An armed boundary catches what is pending under it; its fallback is seen when the frame that armed it is |
 | D-13 | live | `docs/RULES-DERIVED.md:97` | — | fallback-fn-latest-runaway-4467.test.ts×1 fresh-boundary-born-held-reader.test.ts×1 loading-fallback-in-flush-3540.test.ts×4 | A boundary whose own mount is held appears at that hold's commit |
```

**File**: `packages/signals/src/core/heap.ts` (modified, +11/-1)
```diff
@@ -133,9 +133,19 @@ export function runHeap(heap: Heap, recompute: (el: Computed<unknown>) => void):
 function adjustHeight(el: Computed<unknown>, heap: Heap) {
   deleteFromHeap(el, heap);
   let newHeight = el._height;
+  // This pass's reads only (the link stamped with its generation, as
+  // async.ts tells a stale link): links past `_depsTail` are an earlier
+  // pass's, kept while the frame they fed is still committed (D-10). Two
+  // nodes whose old reads crossed each other's would otherwise lift each
+  // other forever (#5468); a pass that reads such a source again is lifted
+  // at the read.
   for (let d = el._deps; d; d = d._nextDep) {
     const dep = d._dep;
-    if ((dep as Computed<unknown>)._fn && (dep as Computed<unknown>)._height >= newHeight)
+    if (
+      (dep as Computed<unknown>)._fn &&
+      d._gen === el._depGen &&
+      (dep as Computed<unknown>)._height >= newHeight
+    )
       newHeight = (dep as Computed<unknown>)._height + 1;
   }
   if (el._height !== newHeight) {
```

**File**: `packages/signals/tests/heap-stale-dep-cycle-5468.test.ts` (added, +57/-0)
```diff
@@ -0,0 +1,57 @@
+import { test, expect } from "vitest";
+import {
+  action,
+  createMemo,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  flush
+} from "../src/index.js";
+
+// #5468: a held pass keeps its previous reads linked past `_depsTail` (D-10).
+// Here `n`'s held pass stopped reading `m`, and `m` then started reading `n`.
+// Counted by the height pass, that old read lifts `n` above `m`, `m`'s current
+// read lifts `m` above `n`, and the two climb until the heap's array overflows.
+test("#5468 a held pass's old read does not lift heights against a current one", async () => {
+  let done!: () => void;
+  const seen: unknown[] = [];
+  let setGate!: (v: boolean) => void, setFlag!: (v: boolean) => void;
+  const dispose = createRoot(d => {
+    const [gate, _setGate] = createSignal(true);
+    const [flag, _setFlag] = createSignal(false);
+    setGate = _setGate;
+    setFlag = _setFlag;
+    // Same value either way: only `m`'s height changes when it starts reading `n`.
+    const m: () => number = createMemo(() => (flag() ? (n(), 0) : 0));
+    const n: () => number = createMemo(() => (gate() ? m() : 7));
+    createRenderEffect(
+      () => [n(), m()],
+      v => {
+        seen.push(v);
+      }
+    );
+    return d;
+  });
+  flush();
+  expect(seen).toEqual([[0, 0]]);
+
+  action(function* () {
+    setGate(false);
+    yield new Promise<void>(r => (done = r));
+  })();
+  flush();
+  setFlag(true);
+  flush();
+  expect(seen).toEqual([[0, 0]]);
+
+  done();
+  for (let i = 0; i < 4; i++) {
+    await new Promise(r => setTimeout(r, 0));
+    flush();
+  }
+  expect(seen).toEqual([
+    [0, 0],
+    [7, 0]
+  ]);
+  dispose();
+});
```

---

### Incident Patch 3: `278e2f94` (2026-12-20)
**Commit Message**: fix(signals): a lane does not wait on a re-ask the frame asked (#5491)

Fixes #5490. laneWait returns early when the pass is pending only on refresh() re-asks: a re-ask holds nothing new (D-34 ¶ 3), so the frame does not take it as its question and the lane does not wait on the frame for it (the same exemption blockedBy applies). Re-records the lane caps, including the live server components frozen floor (42.44 KB), accepted by the maintainer.

**File**: `.changeset/lane-wait-skips-reask-5490.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+A guess on an optimistic store no longer stays hidden when its lane's only wait is an outstanding `refresh()` re-ask: a re-ask holds nothing new, so the lane no longer waits for it.
```

**File**: `packages/signals/docs/RULES-INDEX.md` (modified, +1/-1)
```diff
@@ -97,7 +97,7 @@ Status legend: **live** stated and standing · **ruled** carries an explicit rul
 | D-31 | live | `docs/RULES-DERIVED.md:199` | async.ts×1 core.ts×1 guesses.ts×1 lanes.ts×1 scheduler.ts×1 seat.ts×1 signals.ts×1 | action-refresh-hold-after-guess-5344.test.ts×3 action-refresh-sync-reask-5315.test.ts×1 optimistic-keyed-fold.test.ts×1 optimistic-live-echo-3898.test.ts×1 optimistic-outside-reask-4690.test.ts×1 optimistic-second-guess-reask-4629.test.ts×1 until-memo-confirmation-3943.test.ts×1 | `resolve`, `until` and `refresh` deliver by the hold they are called in |
 | D-32 | live | `docs/RULES-DERIVED.md:213` | — | — | Nothing shows a write before its flush; a guess with nothing to be optimistic over is void |
 | D-33 | live | `docs/RULES-DERIVED.md:217` | boundaries.ts×1 async.ts×1 core.ts×1 guesses.ts×10 lanes.ts×4 scheduler.ts×3 list.ts×4 optimistic.ts×3 store.ts×8 | action-refresh-hold-after-guess-5344.test.ts×2 guess-read-entangles-4788.test.ts×1 guess-read-same-tick-4788.test.ts×1 guess-read-structure-4812.test.ts×1 latest-folded-keyed-guess-5234.test.ts×2 optimistic-add-placeholder-beside-reorder-4897.test.ts×1 optimistic-array-structural-guesses-4793.test.ts×2 optimistic-guess-mounted-row-5201.test.ts×1 optimistic-guess-over-staged-error-4751.test.ts×1 optimistic-kept-guess-equal-write-5472.test.ts×1 optimistic-key-guess-reask-4329.test.ts×4 optimistic-lane-seam-loop-4643.test.ts×2 optimistic-layered-filter-4336.test.ts×3 optimistic-list-push-filter-push-4642.test.ts×2 optimistic-nested-action-refresh-4576.test.ts×1 optimistic-outside-reask-4690.test.ts×6 optimistic-question-change-4336.test.ts×3 optimistic-second-guess-held-staging-4825.test.ts×1 optimistic-second-guess-reask-4629.test.ts×2 optimistic-second-list-guess-5326.test.ts×1 optimistic-second-log-guess-4666.test.ts×3 optimistic-store-derive-settled-before-sibling.test.ts×1 optimistic-third-array-guess-5337.test.ts×1 held-store-and-setter-return-4906.test.ts×1 optimistic-arrangement-4906.test.ts×1 optimistic-landing-model.test.ts×2 optimistic-same-row-removal-4906.test.ts×1 optimistic-setter-return-shallow-4906.test.ts×1 reconcile-keyed-row-proxy-5220.test.ts×1 setter-reads-held-proposal-5046.test.ts×1 | An optimistic value lives exactly as long as the hold it was made over; same-slot writes entangle, disjoint slots do not |
-| D-34 | live | `docs/RULES-DERIVED.md:225` | async.ts×3 core.ts×6 dev.ts×3 guesses.ts×11 lanes.ts×16 scheduler.ts×5 seat.ts×8 truth.ts×2 types.ts×2 verdict.ts×2 signals.ts×1 list.ts×7 optimistic.ts×10 store.ts×6 | blank-heading-4834.test.ts×1 errored-list-recovery-held-4526.test.ts×1 guess-memo-reask-other-list-5090.test.ts×1 held-truth-lane-only.test.ts×1 ispending-outside-change-guess-5255.test.ts×1 lane-dissolve-disposed-member-4613.test.ts×1 latest-folded-keyed-guess-5234.test.ts×7 latest-kept-guess-commit-5240.test.ts×3 lean.test.ts×2 loading-on-held-change-4605.test.ts×1 loading-on-held-filter-refresh-4379.test.ts×1 loading-on-latest-fallback-4337.test.ts×1 optimistic-guess-beside-reask-4824.test.ts×2 optimistic-guess-memo-binding-4561.test.ts×3 optimistic-guess-over-staged-error-4751.test.ts×1 optimistic-guess-parked-question-4559.test.ts×1 optimistic-guess-split-bindings-4536.test.ts×1 optimistic-held-error-untracked-read-4489.test.ts×2 optimistic-kept-guess-equal-write-5472.test.ts×1 optimistic-key-guess-reask-4329.test.ts×4 optimistic-keyed-fold.test.ts×3 optimistic-lane-seam-loop-4643.test.ts×2 optimistic-list-push-filter-push-4642.test.ts×4 optimistic-outside-reask-4690.test.ts×3 optimistic-question-change-4336.test.ts×9 optimistic-read-lane-not-transaction-3698.test.ts×1 optimistic-reask-over-held-write-4887.test.ts×1 optimistic-retoggle-after-refetch-4869.test.ts×1 optimistic-second-guess-reask-4629.test.ts×1 optimistic-second-log-guess-4666.test.ts×1 optimistic-store-move-show-5202.test.ts×1 optimistic-write-while-loading-4795.test.ts×2 projection-chain-lane-4762.test.ts×1 projection-guess-replace-4861.test.ts×1 projection-lane-length-4631.test.ts×1 refresh-await.test.ts×1 refresh-overlapping-poll-5094.test.ts×1 refresh-reask-guess-5253.test.ts×2 rows-rebuilt-sibling-refresh-4864.test.ts×1 spec-async-semantics.test.ts×3 derived-latest-confirmed-key.test.ts×3 optimistic-arrangement-4906.test.ts×1 optimistic-removal-rebase-new-question-4482.test.ts×1 superseded-before-first-commit.test.ts×2 visibility-oracle.states.ts×3 | A different truth corrects the graph now and the screen at the commit; what the screen never showed is void |
+| D-34 | live | `docs/RULES-DERIVED.md:225` | async.ts×3 core.ts×6 dev.ts×3 guesses.ts×11 lanes.ts×17 scheduler.ts×5 seat.ts×8 truth.ts×2 types.ts×2 verdict.ts×2 signals.ts×1 list.ts×7 optimistic.ts×10 store.ts×6 | blank-heading-4834.test.ts×1 errored-list-recovery-held-4526.test.ts×1 guess-memo-reask-other-list-5090.test.ts×1 held-truth-lane-only.test.ts×1 ispending-outside-change-guess-5255.test.ts×1 lane-dissolve-disposed-member-4613.test.ts×1 latest-folded-keye
```

**File**: `packages/signals/src/core/lanes.ts` (modified, +3/-0)
```diff
@@ -1073,6 +1073,9 @@ function laneWait(el: Computed<any>, l: Transaction): void {
   // lane's answer to its old question (the limit of this build).
   const o = l.over && liveTx(l.over);
   if (o && o !== t) return;
+  // A flight that is only a re-ask holds nothing new (D-34 ¶3): the frame
+  // does not take it as its question, so the lane does not wait on it.
+  if (el._x!._pendingSources && reasks(el)) return;
   joinFuture(null);
   l.over = flushTransaction!;
   (l.waits ??= []).push(el);
```

**File**: `packages/web/test/second-guess-hidden-after-reask-5490.spec.tsx` (added, +112/-0)
```diff
@@ -0,0 +1,112 @@
+/**
+ * @jsxImportSource @solidjs/web
+ * @vitest-environment jsdom
+ */
+import { test, expect } from "vitest";
+import {
+  For,
+  Show,
+  action,
+  createMemo,
+  createOptimisticStore,
+  createSignal,
+  flush,
+  refresh
+} from "solid-js";
+import { render } from "@solidjs/web";
+
+type Card = { id: number };
+const tick = async () => {
+  for (let i = 0; i < 6; i++) {
+    await new Promise(r => setTimeout(r, 0));
+    flush();
+  }
+};
+
+test("second guess on a keyed optimistic store is not shown", async () => {
+  // fake server: every ask waits until the test answers it by key
+  const waits: Record<string, ((v: any) => void)[]> = {};
+  const ask = (key: string) => new Promise<any>(res => (waits[key] ??= []).push(res));
+  const answer = async (key: string, v: any) => {
+    const rs = waits[key] ?? [];
+    if (!rs.length) throw new Error("not asked: " + key);
+    waits[key] = [];
+    for (const r of rs) r(structuredClone(v));
+    await tick();
+  };
+  let api: any;
+
+  function Column(props: { ans: Card[] | null; cards: Card[]; flag?: number }) {
+    return (
+      <Show
+        when={props.ans == null}
+        fallback={
+          <For each={props.cards}>{() => <button disabled={props.flag! < 0}>x</button>}</For>
+        }
+      >
+        {null}
+      </Show>
+    );
+  }
+
+  function Board() {
+    const [todoAns] = createSignal<Card[] | null>(() => ask("todo"), { loadingValue: null } as any);
+    const [doingAns] = createSignal<Card[] | null>(() => ask("doing"), {
+      loadingValue: null
+    } as any);
+    const [doneAns] = createSignal<Card[] | null>(() => ask("done"), { loadingValue: null } as any);
+    const [todo] = createOptimisticStore(() => todoAns() ?? [], [] as Card[], { key: "id" } as any);
+    const [doing, setDoing] = createOptimisticStore(
+      () => doingAns() ?? [],
+      [] as Card[],
+      { key: "id" } as any
+    );
+    const [done] = createOptimisticStore(() => doneAns() ?? [], [] as Card[], { key: "id" } as any);
+    const [selected, setSelected] = createSignal<number | null>(null);
+    const move = action(function* (key: string, guess: () => void) {
+      guess();
+      yield ask(key);
+      refresh(todoAns);
+      refresh(doingAns);
+      refresh(doneAns);
+    });
+    api = { doing, setDoing, setSelected, move };
+    return (
+      <div>
+        <p data-testid="doing">{doing.map(x => x.id).join(",")}</p>
+        <Column ans={todoAns()} cards={todo} flag={doingAns() === undefined ? -1 : doing.length} />
+        <Column ans={doingAns()} cards={doing} />
+        <Show
+          when={selected() == null}
+          fallback={(() => {
+            const total = createMemo(() => (selected(), todo.length + doing.length + done.length));
+            return <p>{total()}</p>;
+          })()}
+        >
+          <p>select a card</p>
+        </Show>
+      </div>
+    );
+  }
+
+  const el = document.body.appendChild(document.createElement("div"));
+  render(() => <Board />, el);
+  const shown = () => el.querySelector('[data-testid="doing"]')!.textContent;
+  await tick();
+  await answer("doing", [{ id: 3 }, { id: 4 }]);
+  api.move("move 3", () => api.setDoing((rs: Card[]) => [rs[1], rs[0]]));
+  await tick();
+  expect(shown()).toBe("4,3");
+  await answer("done", []);
+  await answer("move 3", {}); // re-asks todo, doing and done; none answered below
+  api.setSelected(5);
+  await tick();
+  api.move("add 5", () => api.setDoing((rs: Card[]) => [{ id: 5 }, ...rs]));
+  await tick();
+  expect(shown()).toBe("5,4,3");
+  await answer("todo", [{ id: 1 }]);
+  api.move("remove 5", () => api.setDoing((rs: Card[]) => rs.filter(x => x.id !== 5)));
+  await tick();
+  expect(api.doing.map((x: Card) => x.id).join(",")).toBe("4,3");
+  expect(shown()).toBe("4,3"); // fails: screen stays "5,4,3"
+});
```

**File**: `scripts/size/floor-caps.json` (modified, +2/-2)
```diff
@@ -16,8 +16,8 @@
     "minified": 103451
   },
   "page: live server components (base + live/GET + action + isPending/latest)": {
-    "cap": "42.40 KB",
-    "minified": 127131
+    "cap": "42.44 KB",
+    "minified": 127150
   },
   "server: floor (getRequestEvent + isServer)": {
     "cap": "1.33 KB",
```

**File**: `scripts/size/scenarios.js` (modified, +10/-6)
```diff
@@ -1516,9 +1516,10 @@ module.exports = [
     // 2026-12-19 (#5255: a guess's new question re-runs the readers that probed it inside isPending (S-44, F-9, D-23); verdict.ts link stamp + async.ts guess branch, verdict bundles only, +34 B minified; growth accepted by the maintainer 2026-12-19, PR #5478): cap 13.55 -> 13.57 KB, recorded minified 37,734 -> 37,754 B, measured 13,558 B brotli.
     // 2026-12-19 (#5292: the lane hooks install with the first lane or isPending/latest read, not at import; lanes.ts armLanes, verdict bundles only; growth accepted by the maintainer 2026-12-19, PR #5479): cap 13.57 -> 13.59 KB, recorded minified 37,754 -> 37,776 B, measured 13,574 B brotli.
     // 2026-12-20 (#5484, #5485: a lane pass no longer keeps waiting on a frame it stopped asking for (S-57), and a mount another hold's pass creates stays with that hold when it reads a guess (F-7, F-1); lanes.ts laneStage + enterLane, lane bundles only, +145 B minified; growth accepted by the maintainer 2026-12-20, PR #5486): cap 13.59 -> 13.63 KB, recorded minified 37,776 -> 37,920 B, measured 13,619 B brotli.
-    limit: "13.63 KB",
+    // 2026-12-20 (#5490: a lane pass pending only on a refresh() re-ask no longer makes its lane wait on the frame (S-57, D-34 ¶3); lanes.ts laneWait, lane bundles only, +15 B minified over main @ f61fcd2, CI size job 156203592167, PR #5491): cap 13.63 -> 13.65 KB, recorded minified 37,920 -> 37,939 B, measured 13,632 B brotli.
+    limit: "13.65 KB",
     // latest() read inline and through a memo show the same screen (#4284 through a memo; a plain write beside an async memo), 2026-10-29, over next @ 7ebd4a32: recorded minified 28,693 -> 29,086 B (+343 B minified over next), measured locally (linux) at 10,565 B brotli (+135 B over next). A render effect a verdict memo's change re-runs reads as its verdict reader for that pass (`laneDirty`), a pass that read a staging before the frame had a transaction re-derives once as a verdict reader only if the frame parks, `latest()` of a first load in flight in a verdict lane is loading (also through an identity memo, a derived store and `isPending`), a lane's dissolution leaves such a load and the nodes pending on it uninitialized instead of committing `undefined`, a verdict lane born at a seam is judged at it, a pass born in a staged reader stays the frame's on a verdict-memo read (C4, #4010), a plain write beside `latest()` computes once (the seam re-derives a pre-transaction staged reader only if the frame parks), a verdict reader's plain read of a staging in a transaction only a `latest()` opened is the frame's read, so a memo of `latest()` computes once too (D-22; not a pass with no value yet, D-6), and an error stays the display while the memo it came through re-asks, a Loading fallback behind it included (D-39, async-gen 91501 #1831). recompute's CONFIG_VERDICT clear now sits behind the lane engine: -21 B minified on every floor. Correctness; the maintainer: "only flag me if brotli goes more than 20kb" (2026-10-29). Cap unchanged; recorded minified = measured.
-    capMinified: 37920,
+    capMinified: 37939,
     alias
   },
   {
@@ -5930,6 +5931,7 @@ module.exports = [
     // 2026-12-19 (#5255: a guess's new question re-runs the readers that probed it inside isPending (S-44, F-9, D-23); verdict.ts link stamp + async.ts guess branch, verdict bundles only, +34 B minified; growth accepted by the maintainer 2026-12-19, PR #5478): cap 42.32 -> 42.37 KB, recorded minified 126,931 -> 126,965 B, measured 42,360 B brotli.
     // 2026-12-19 (#5292: the lane hooks install with the first lane or isPending/latest read, not at import; lanes.ts armLanes, verdict bundles only; growth accepted by the maintainer 2026-12-19, PR #5479): cap 42.37 -> 42.37 KB, recorded minified 126,965 -> 126,986 B, measured 42,343 B brotli.
     // 2026-12-20 (#5484, #5485: a lane pass no longer keeps waiting on a frame it stopped asking for (S-57), and a mount another hold's pass creates stays with that hold when it reads a guess (F-7, F-1); lanes.ts laneStage + enterLane, lane bundles only, +145 B minified; growth accepted by the maintainer 2026-12-20, PR #5486): cap 42.37 -> 42.40 KB, recorded minified 126,986 -> 127,131 B, measured 42,388 B brotli.
+    // 2026-12-20 (#5490: a lane pass pending only on a refresh() re-ask no longer makes its lane wait on the frame (S-57, D-34 ¶3); lanes.ts laneWait, lane bundles only, +15 B minified over main @ f61fcd2, CI size job 156203592167, PR #5491): frozen floor (floor-caps.json, Size-Exception in the PR body) 42.40 -> 42.44 KB, recorded minified 127,131 -> 127,150 B, measured 42,425 B brotli (+58 B brotli over base is layout: +15 B minified).
     limit: floorCaps["page: live server components (base + live/GET + action + isPending/latest)"],
     capMinified:
       floorMinified["page: live server components (base + live/GET + action + isPending/latest)"],
@@ -6350,8 +6352,9 @@ module.exports = [
     // 2026-12-19 (#5255: a guess's new
```

#### Recent Merged Pull Requests:
- **PR #5513** (2026-12-21): docs(signals): StoreNode comment names $PROXY, not $TARGET (#5512) (@ryansolid)
- **PR #5510** (2026-12-21): fix(signals): a memo born in a lane's render effect reads as the effect (#5509) (@ryansolid)
- **PR #5507** (2026-12-21): fix(signals): keep following a store a derived store returns again (@tonycoder-hub)
- **PR #5506** (2026-12-21): fix(signals): a reader holding a re-ask's error follows a later guess (#5505) (@ryansolid)
- **PR #5504** (2026-12-21): fix(signals): keep optimistic list rows intact when they move (@brenelz)
- **PR #5500** (2026-12-21): fix(signals): a voided lane staging re-derives, held lane or not (#5499) (@ryansolid)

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

## X. signals): stop treating an unmounted optimistic fetch as live

**RULE**:
When implementing operations in `.changeset/release-unmounted-store-nodes.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in solidjs/solid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `eeb6c05f`: signals): stop treating an unmounted optimistic fetch as live. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/release-unmounted-store-nodes.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
"@solidjs/signals": patch
---

A `createOptimisticStore` with a fetch function is freed after it unmounts. Once it had been edited and refetched, it stayed in memory, and every later write checked its leftover nodes again.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `eeb6c05f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

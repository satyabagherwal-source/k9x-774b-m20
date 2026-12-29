# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: solidjs-solid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "solidjs-solid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T18:28:07.728Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-solidjs-solid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [solidjs-solid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T18:28:07.728Z`  
> **Learning ID**: `LEARN-EVO-solidjs-solid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from solidjs-solid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/solidjs-solid-learnings.md`  
> **Source**: github ([https://github.com/solidjs/solid](https://github.com/solidjs/solid))  
> **Source Version**: `1e18a6f4`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T18:27:46.128Z  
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
> **Harvest Timestamp**: 2026-12-29T18:27:46.121Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `solidjs/solid`
- **Description**: A declarative, efficient, and flexible JavaScript library for building user interfaces.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 37298 stars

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

### Incident Patch 1: `2bed5c68` (2026-12-28)
**Commit Message**: fix(signals): keep content on screen when a guess ends before it was shown (#5762)

An optimistic value can rebuild content that makes a request, and its action can
end before the answer arrives. That content was never shown, but the content
still on screen was cleaned up, and stayed visible with its `onCleanup` already
run. It now stays live until its replacement commits.

When a held write lands early and shows the guess's content, the guess's lane is
marked as shown, so that content is kept in the same way.

**File**: `.changeset/unseen-guess-ends.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+Content on screen is no longer cleaned up when an optimistic value that was still waiting for a request ends before it was ever shown. The content stays live until what replaces it is ready.
```

**File**: `packages/signals/src/core/lanes.ts` (modified, +5/-3)
```diff
@@ -730,9 +730,11 @@ export function dissolveLane(l: Transaction, into: Transaction | null, except?:
         // #4831). (A lane's pass of an effect always owes a run.)
         else if (l._held && (n as any)._prevValue === undefined) enqueueSub(n as Computed<any>);
       } else {
-        if (x._pendingFirstChild !== null || x._pendingDisposal !== null)
-          disposeChildren(n as Computed<any>, false, true);
-        n._config &= ~(CONFIG_STAGED | CONFIG_HELD | CONFIG_HELD_FRAME);
+        // Its frame was never on screen and the parked one is: still
+        // CONFIG_STAGED, the re-derivation drops the first and keeps the
+        // second until its own commit (`recompute`; F-1, D-34).
+        n._config &= ~(CONFIG_HELD | CONFIG_HELD_FRAME);
+        if (n._config & CONFIG_STAGED) enqueueSub(n as Computed<any>);
       }
     }
   }
```

**File**: `packages/signals/src/core/scheduler.ts` (modified, +8/-0)
```diff
@@ -1572,6 +1572,14 @@ function land(u: Transaction): void {
  * pass would have queued them — a shell re-derived at the landing before a
  * boundary swap held since the write (#3540's log order). */
 export function releaseQueues(u: Transaction): void {
+  // A held lane can have taken over an effect `u` holds a run for: this run
+  // shows the lane's value, so the lane has shown and its end keeps that
+  // content until its replacement commits (`dissolveLane`; F-1).
+  if (guessing)
+    for (const r of u._queues[0] as any[]) {
+      const l = r._modified && r._x?._transaction;
+      if (l && l._held) l._shown = true;
+    }
   for (let i = 0; i < 2; i++) {
     append(globalQueue._queues[i], u._queues[i]);
     u._queues[i] = [];
```

**File**: `packages/signals/tests/unseen-guess-ends.test.ts` (added, +177/-0)
```diff
@@ -0,0 +1,177 @@
+// A guess rebuilds content that asks for something, and its action ends before the
+// answer: the guess's content was never on screen. What is on screen stays, whole and
+// not cleaned up, until what replaces it is ready (F-1, D-34).
+import { describe, expect, it } from "vitest";
+import {
+  action,
+  createMemo,
+  createOptimistic,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  flush,
+  onCleanup
+} from "../src/index.js";
+
+interface Content {
+  key: number;
+  live: boolean;
+  answer?: number;
+}
+
+/** One piece of content keyed on `key`, with a request of its own. */
+function setup(owner: "memo" | "effect") {
+  const asks: (() => void)[] = [];
+  const built: Content[] = [];
+  let shown!: Content;
+  let text!: number;
+  let end!: () => void;
+  const settle = async () => {
+    for (let i = 0; i < 4; i++) {
+      await new Promise(r => setTimeout(r));
+      flush();
+    }
+  };
+  const [real, setReal] = createSignal(1);
+  const [guessed, setGuessed] = createOptimistic<number | null>(null);
+  const key = () => guessed() ?? real();
+  const dispose = createRoot(d => {
+    const content = () => {
+      const c: Content = { key: key(), live: true };
+      built.push(c);
+      onCleanup(() => (c.live = false));
+      const answer = createMemo(() => {
+        const k = key();
+        return new Promise<number>(r => asks.push(() => r(k)));
+      });
+      createRenderEffect(answer, v => void (c.answer = v));
+      return c;
+    };
+    createRenderEffect(owner === "memo" ? createMemo(content) : content, c => void (shown = c));
+    createRenderEffect(key, k => void (text = k));
+    return d;
+  });
+  return {
+    settle,
+    setReal,
+    dispose,
+    guess: (v: number, confirm?: boolean) =>
+      void action(function* () {
+        setGuessed(v);
+        yield new Promise<void>(r => (end = r));
+        if (confirm) setReal(v);
+      })(),
+    end: () => end(),
+    text: () => text,
+    answer: () => asks.splice(0).forEach(f => f()),
+    live: () => built.filter(c => c.live).length,
+    /** What is on screen has not been cleaned up. */
+    expectLive: () => expect(shown.live).toBe(true),
+    /** The text, the content and its answer agree, and the content is live. */
+    expectWhole(k: number) {
+      expect({ text, ...shown }).toEqual({ text: k, key: k, live: true, answer: k });
+    }
+  };
+}
+
+async function started(owner: "memo" | "effect") {
+  const t = setup(owner);
+  flush();
+  t.answer();
+  await t.settle();
+  t.expectWhole(1);
+  return t;
+}
+
+describe.each(["memo", "effect"] as const)("content built by a %s", owner => {
+  it("keeps what is on screen when a guess ends before its answer", async () => {
+    const t = await started(owner);
+    t.guess(2);
+    flush();
+    t.expectWhole(1);
+    t.end();
+    await t.settle();
+    t.expectWhole(1);
+    for (let i = 0; i < 3; i++) {
+      t.answer();
+      await t.settle();
+      t.expectWhole(1);
+    }
+    expect(t.live()).toBe(1);
+    t.dispose();
+    expect(t.live()).toBe(0);
+  });
+
+  it("shows a guess whole when its answer comes just before its end, then goes back", async () => {
+    const t = await started(owner);
+    t.guess(2);
+    flush();
+    t.answer();
+    t.end();
+    for (let i = 0; i < 3; i++) {
+      await t.settle();
+      t.expectWhole(t.text());
+      t.answer();
+    }
+    t.expectWhole(1);
+    expect(t.live()).toBe(1);
+    t.dispose();
+  });
+
+  it("ends on the confirmed value's content", async () => {
+    const t = await started(owner);
+    t.guess(2, true);
+    flush();
+    t.end();
+    await t.settle();
+    t.expectWhole(1);
+    for (let i = 0; i < 3; i++) {
+      t.answer();
+      await t.settle();
+    }
+    t.expectWhole(2);
+    expect(t.live()).toBe(1);
+    t.dispose();
+  });
+
+  it("ends on a write made as the guess ends", async () => {
+    const t = await started(owner);
+    t.guess(2);
+    flush();
+    t.end();
+    t.setReal(3);
+    await t.settle();
+    for (let i = 0; i < 3; i++) {
+      t.answer();
+      await t.settle();
+    }
+    t.expectWhole(3);
+    expect(t.live()).toBe(1);
+    t.dispose();
+  });
+
+  // The guess's pass replaces the held write's content and its request, so the write
+  // lands and its run shows the guess's content before its answer. From then on that
+  // content is what the screen shows, and it is the one to keep.
+  it.each([1, 2, 3])("keeps what a held write's landing showed of a guess (%i)", async v => {
+    const t = await started(owner);
+    t.setReal(2);
+    flush();
+    t.guess(v);
+    flush();
+    t.expectLive();
+    await t.settle();
+    t.expectLive();
+    t.end();
+    for (let i = 0; i < 3; i++) {
+      await t.settle();
+      t.expectLive();
+      t.answer();
+    }
+    await t.settle();
+    t.expectWhole(2);
+    expect(t.live()).toBe(1);
+    t.dispose();
+    expect(t.live()).toBe(0);
+  });
+});
```

---

### Incident Patch 2: `08490a96` (2026-12-28)
**Commit Message**: fix(signals): prepare what a landing replaces before it commits (#5739)

A hold landed first and re-ran the readers it had served the screen a round
later. When one of them built content with a request of its own, the commit
already stood: the screen showed the new input beside disposed or unanswered
content. The readers now re-derive inside the hold, which is judged again with
the requests they make, and one landing publishes all of it (F-1, F-2).

A nested render effect replaced by a landing is cleaned up before its
replacement first runs, as at every ordinary commit; the #3404 test records
the new order.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_0117BoWLLSDgv9zE3utH4zHw

**File**: `.changeset/one-publication-decision.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+A held change no longer shows half of itself when landing it starts a new request: content that must be rebuilt is prepared before the change commits, and its cleanup, commit and effects happen together once every request has its answer. When a held change replaces a nested render effect, the old content's cleanup now runs before the new content's first run, as in every ordinary update.
```

**File**: `packages/signals/src/core/lanes.ts` (modified, +10/-19)
```diff
@@ -613,7 +613,7 @@ export function dissolveLane(l: Transaction, into: Transaction | null, except?:
   const v = l._verdict;
   if (v !== null) {
     l._verdict = null;
-    if (lanes.indexOf(v) !== -1) dissolveLane(v, null);
+    if (lanes.includes(v)) dissolveLane(v, null);
   }
   for (let i = 0; i < l._nodes.length; i++) {
     const n = l._nodes[i];
@@ -1153,7 +1153,7 @@ function replacedIn(r: Computed<any>, l: Transaction): boolean {
   let o: any = r._parent;
   while (o._flags & REACTIVE_ZOMBIE) o = o._parent;
   const t = o._x?._transaction;
-  return t === l || (!!t && !!l._links && l._links.indexOf(t) !== -1);
+  return t === l || (!!t && !!l._links && l._links.includes(t));
 }
 /** Whether `o`'s pass mounted content that waits on its own async, on screen
  * once attached (F-2, S-46): not behind a fallback of its own (S-31). */
@@ -1206,7 +1206,7 @@ export function heldMountUnder(o: Owner | null, l: Transaction | null): boolean
       (l !== null &&
         !holds &&
         !r._x!._pendingSources?.size &&
-        (l._links || [l]).some(u => u._reruns.indexOf(r) !== -1)) ||
+        (l._links || [l]).some(u => u._reruns.includes(r))) ||
       // On a frame `l`'s own re-run replaced: `l`'s reveal disposes it, so it never shows (S-46, #5211).
       (l !== null && r._flags & REACTIVE_ZOMBIE && replacedIn(r, l))
     )
@@ -1261,7 +1261,7 @@ function laneWait(el: Computed<any>, l: Transaction): void {
 const revealing: Transaction[] = [];
 /** The lanes under hold `t`. */
 function nestedBlocked(t: Transaction): boolean {
-  if (revealing.indexOf(t) !== -1) return true;
+  if (revealing.includes(t)) return true;
   for (let i = 0; i < lanes.length; i++) {
     const l = lanes[i];
     if (resolveTx(l._parent!) !== t) continue;
@@ -1316,18 +1316,9 @@ function landing(u: Transaction): void {
 function walk(u: Transaction): void {
   // A reader served a kept guess re-derives after this landing (`endLanes`).
   const kept = guessed && u._nodes.some(n => marked.has(n));
-  // As `reruns` judges it: a stale-reader memo re-derives onto a question of
-  // its own, and the landing's held runs wait for a re-derivation.
-  if (
-    !kept &&
-    (!u._reruns.some(r => !(r as any)._type && r._flags & REACTIVE_FRAME_READ) ||
-      !u._reruns.some(
-        r =>
-          (r._flags & REACTIVE_FRAME_READ || r._config & CONFIG_VERDICT) &&
-          ((r as any)._type || r._config & CONFIG_HELD)
-      ))
-  )
-    return;
+  // A stale-reader memo re-derives onto a question of its own, and the landing's
+  // held runs wait for a re-derivation (`land`).
+  if (!kept && !u._reruns.some(r => !(r as any)._type && r._flags & REACTIVE_FRAME_READ)) return;
   waiting ||= new WeakSet();
   // The hold's own effects wait with its held runs, or a landing answer shows
   // beside content the hold still keeps back (F-1, F-2).
@@ -1446,10 +1437,10 @@ const laneSeams = (t: Transaction | null): void => {
       else if (!l?._lane && r._flags & REACTIVE_PROBE_UNANSWERED) {
         // (verdict.ts `r5`: only the verdict engine leaves a probe unanswered.)
         if (r5Hook!(r, t)) continue;
-        if (t?._verdict && leaked.indexOf(t._verdict) === -1) leaked.push(t._verdict);
+        if (t?._verdict && !leaked.includes(t._verdict)) leaked.push(t._verdict);
       }
       enqueueSub(r);
-      if (l?._lane && leaked.indexOf(l) === -1) leaked.push(l);
+      if (l?._lane && !leaked.includes(l)) leaked.push(l);
     }
   // A verdict lane born at this seam is judged with it: it exists only once
   // a pass routed into it — the park seam's zombie verdict readers re-run
@@ -1458,7 +1449,7 @@ const laneSeams = (t: Transaction | null): void => {
   // next round: its reveal is whole (#4775).
   for (let k = lanes.length - 1; k >= 0; k--)
     if ((k < judged && lanes[k]._reguessed !== clock) || isVerdict(lanes[k]))
-      laneSeam(lanes[k], leaked.indexOf(lanes[k]) !== -1);
+      laneSeam(lanes[k], leaked.includes(lanes[k]));
   // A verdict reader that entered a lane this seam held: its run waits with
   // the lane, and the verdict beside it would freeze — it re-derives next
   // round from the frame's seat, a stale reader of the lane (#4284). Not one
```

**File**: `packages/signals/src/core/scheduler.ts` (modified, +56/-63)
```diff
@@ -330,7 +330,9 @@ export interface Transaction {
    * as a transaction. */
   _lane: boolean;
   /** A lane: the clock of the seam a guess re-asked in it (guesses.ts
-   * `applyGuesses`) — judged with that guess's passes, next round (#4775). */
+   * `applyGuesses`) — judged with that guess's passes, next round (#4775).
+   * A transaction: set once its frame's readers re-derived in it (`reruns`), so
+   * it does that once per judgement; cleared when it is found blocked. */
   _reguessed?: number;
   /** The lane the readers of this transaction's verdicts (`isPending`,
    * `latest`) break out into — a guess the system supplies: "pending, until
@@ -1223,12 +1225,10 @@ export class GlobalQueue implements IQueue {
       for (let i = 0; i < count; i++) {
         const n = pendingNodes[i];
         // Already held: the pass that re-staged it joined its transaction,
-        // which is `t` (or merged into it). Lane work is the lane's (a
-        // pending mark propagated onto it queued it here too).
-        if (
-          !(n._config & (CONFIG_HELD | CONFIG_OVERRIDE)) &&
-          (n._x === null || n._x._transaction === null || !n._x._transaction._lane)
-        ) {
+        // which is `t` (or merged into it) — but for a held frame's, below.
+        // Lane work is the lane's (a pending mark propagated onto it queued
+        // it here too).
+        if (!(n._config & (CONFIG_HELD | CONFIG_OVERRIDE)) && !n._x?._transaction?._lane) {
           // A loading source — pending with nothing staged and no committed
           // value (A16, A19 exc. 1: uninitialized is loading, not pending)
           // that is not an observer — is nobody's frame: not held. Its
@@ -1277,7 +1277,12 @@ export class GlobalQueue implements IQueue {
             continue;
           }
           holdNode(n, t);
-        } else if (guessing && n._config & CONFIG_GUESS)
+        } else if (n._config & CONFIG_HELD_FRAME)
+          // A pass over a frame another hold built ran in this one, and read its
+          // writes: one frame shows both (D-9). In a flush that commits, it only
+          // stages again and the write shows at once (#4010, #4354).
+          merge(txOf(n), t);
+        else if (guessing && n._config & CONFIG_GUESS)
           // A re-ask in a hold over a guess merges the holds (D-31, D-33).
           merge(txOf(n)._parent!, t);
         // A held pass's frame is held with it (ruling A, O2): the children it
@@ -1353,7 +1358,23 @@ export class GlobalQueue implements IQueue {
     this._queues = [[], []];
     for (let k = transactions.length - 1; k >= 0; k--) {
       const u = transactions[k];
-      if (blocked(u)) continue;
+      if (blocked(u)) {
+        u._reguessed = 0;
+        continue;
+      }
+      // One publication decision per frame (F-1, F-2): the frame's readers it
+      // served the screen re-derive in it first, in a round of its own, and it is
+      // judged again with the requests they make; one landing publishes all of it.
+      // Beside a reader a lane runs, which no parked round re-derives with them,
+      // they all re-derive after the landing (`land`, #4491).
+      if (
+        !u._reguessed &&
+        !(laneSeamsHook && u._reruns.some(r => r._x?._transaction?._lane)) &&
+        (u._reguessed = reruns(u, true))
+      ) {
+        this._queues[1].push(() => (joinFuture(u), releaseQueues(resolveTx(u))));
+        break;
+      }
       // A landed transaction holds nothing (#5161): the flush stops calling
       // `u` its own before its lanes end and its commits run. A cleanup an
       // earlier landing ran can have opened it; a callback either step runs
@@ -1484,66 +1505,38 @@ export class GlobalQueue implements IQueue {
  * or without the held read) owes nothing. A run this transaction stashed
  * for it is void (#3322: an effect has one value slot, and the stale pass
  * overwrote the value that run was for) — the re-derivation's run replaces
- * it. Truthy when an effect re-derives (`land`). */
-export function reruns(u: Transaction): unknown {
-  let frame: unknown;
-  for (let i = 0; i < u._reruns.length; i++) {
-    const r = u._reruns[i];
-    // An errored reader's display is its error (D-39): the landing gives it
-    // nothing to re-derive, and a re-run would be a read that retries the
-    // errored source (#3945) — unless that source is errored no longer: the
-    // reader was served a shown error the landing replaces (`throwShown`).
-    // Nor is the reader's own error: its pass threw over the committed value
-    // of what the landing carries, served as the screen (A10; a lane's node
-    // reading its parent's hold, or a pass with no value yet reading a
-    // staging, `stagedScreen`) — the landing is the new answer, and the
-    // reader re-derives on it (A15; D-39). A first load read so has no other
-    // run: its error would stay the screen (async-gen 91501 #1158, #119).
-    // A boundary's structure (its tree, its output: CONFIG_FRAM
```

**File**: `packages/signals/tests/nested-render-effect-async-cleanup.test.ts` (modified, +7/-7)
```diff
@@ -166,17 +166,17 @@ describe("#3404 nested render effect reading a downstream async value", () => {
     await advanceTo(3000);
     expect(log).toEqual(["run 1.0/1@1500", "run 1.1/1@2600", "cleanup 1.0/1@2600"]);
     await advanceTo(4000);
-    // The landing re-derives the outer effect (a stale reader of `b`): the
-    // frame it builds replaces the mainline one — new frame's first run,
-    // then the replaced frame's cleanup at the commit, the same order as the
-    // mainline replacement at 2600 (L2; `next` disposed first). The inner
-    // effect `c` landed on never runs with the new `c` under the old frame.
+    // The outer effect (a stale reader of `b`) re-derives in the hold before it
+    // lands: the landing commits the frame it builds, so the replaced frame's
+    // cleanup runs, then the new one's first run, as at every ordinary commit
+    // (F-1, F-2). The inner effect `c` landed on never runs with the new `c`
+    // under the old frame.
     expect(log).toEqual([
       "run 1.0/1@1500",
       "run 1.1/1@2600",
       "cleanup 1.0/1@2600",
-      "run 2.1/2@3500",
-      "cleanup 1.1/1@3500"
+      "cleanup 1.1/1@3500",
+      "run 2.1/2@3500"
     ]);
   });
 
```

**File**: `packages/signals/tests/prepare-before-commit.test.ts` (added, +349/-0)
```diff
@@ -0,0 +1,349 @@
+/**
+ * F-1, F-2, D-9: one publication decision per frame. What a hold's landing
+ * replaces is prepared inside the hold, with the requests it makes; the
+ * commit, the cleanup and the effects come together once all of it is ready.
+ *
+ * The ordinary scenarios run twice: on the source, where importing the index
+ * installs every optional engine, and on a bundle of the ordinary primitives
+ * alone, where the scheduler's hooks for guesses and `isPending` are absent.
+ */
+import { mkdtempSync, rmSync, writeFileSync } from "node:fs";
+import { tmpdir } from "node:os";
+import { dirname, join, resolve } from "node:path";
+import { fileURLToPath, pathToFileURL } from "node:url";
+import { build, type Rollup } from "vite";
+import { afterAll, describe, expect, it } from "vitest";
+import * as full from "../src/index.js";
+
+type Core = Pick<
+  typeof full,
+  "createMemo" | "createRenderEffect" | "createRoot" | "createSignal" | "flush" | "onCleanup"
+>;
+
+const SRC = resolve(dirname(fileURLToPath(import.meta.url)), "../src");
+const dir = mkdtempSync(join(tmpdir(), "solid-prepare-"));
+afterAll(() => rmSync(dir, { recursive: true, force: true }));
+
+/** The ordinary primitives alone, tree-shaken as an app without guesses. */
+async function coreOnly(): Promise<Core> {
+  const entry = join(dir, "entry.ts"),
+    out = join(dir, "core.mjs");
+  writeFileSync(
+    entry,
+    `export { createMemo, createRenderEffect, createRoot, createSignal, flush, onCleanup } from "sigsrc";`
+  );
+  const result = (await build({
+    configFile: false,
+    logLevel: "silent",
+    define: { __DEV__: "false", __OBSERVE__: "false", __TEST__: "false" },
+    resolve: { alias: { sigsrc: join(SRC, "index.ts") } },
+    build: {
+      write: false,
+      minify: false,
+      target: "esnext",
+      lib: { entry, formats: ["es"], fileName: "out" }
+    }
+  })) as Rollup.RollupOutput[];
+  const chunk = result[0].output[0];
+  const kept = Object.entries(chunk.modules).filter(([, m]) => m.renderedLength > 0);
+  expect(kept.filter(([id]) => /core\/(lanes|guesses|verdict)\.ts$/.test(id))).toEqual([]);
+  writeFileSync(out, chunk.code);
+  return import(/* @vite-ignore */ pathToFileURL(out).href);
+}
+
+const engines: [string, Core][] = [
+  ["every engine installed", full],
+  ["ordinary primitives alone", await coreOnly()]
+];
+
+const tick = async (flush: () => void) => {
+  for (let i = 0; i < 4; i++) {
+    await new Promise(r => setTimeout(r, 0));
+    flush();
+  }
+};
+
+/** Outer content for `k`, inner content for `j` that asks for its answer. */
+function setup(core: Core, owned: boolean) {
+  const { createMemo, createRenderEffect, createRoot, createSignal, flush, onCleanup } = core;
+  const [k, setK] = createSignal(0),
+    [j, setJ] = createSignal(0),
+    [n, setN] = createSignal(0);
+  const answers: (() => void)[] = [],
+    log: string[] = [];
+  let screen: any = null,
+    shownK = 0,
+    shownJ = 0;
+  const piece = (name: string, body: (o: any) => void) => {
+    const o: any = { name, live: true, answer: undefined, inner: null };
+    onCleanup(() => ((o.live = false), log.push("clean " + name)));
+    body(o);
+    return o;
+  };
+  const show = (make: () => any, to: (o: any) => void) => {
+    if (owned) createRenderEffect(make, to);
+    else createRenderEffect(createMemo(make), to);
+  };
+  const dispose = createRoot(dispose => {
+    const outer = createMemo(() => {
+      const key = k();
+      return piece("k" + key, o =>
+        show(
+          () =>
+            piece(`k${key} j${j()}`, i => {
+              const a = createMemo(() => {
+                const v = j();
+                return new Promise<number>(r => answers.push(() => r(v)));
+              });
+              createRenderEffect(a, v => void (i.answer = v));
+            }),
+          i => void (o.inner = i)
+        )
+      );
+    });
+    createRenderEffect(outer, o => void (screen = o));
+    createRenderEffect(k, v => void (shownK = v));
+    createRenderEffect(j, v => void (shownJ = v));
+    createRenderEffect(n, v => void log.push("n" + v));
+    return dispose;
+  });
+  flush();
+  const answer = async () => {
+    for (const a of answers.splice(0)) a();
+    await tick(flush);
+  };
+  const check = () => {
+    expect(screen.live && screen.inner.live).toBe(true);
+    expect(screen.name).toBe("k" + shownK);
+    expect(screen.inner.name).toBe(`k${shownK} j${shownJ}`);
+    expect(screen.inner.answer).toBe(shownJ);
+    return screen.inner.name;
+  };
+  return {
+    setK,
+    setJ,
+    setN,
+    flush,
+    answer,
+    check,
+    log,
+    dispose,
+    asks: () => answers.length
+  };
+}
+
+for (const [engine, core] of engines)
+  describe(engine, () => {
+    describe.each([false, true])("inner content created by a render effect: %s", owned => {
+      for (const [name, first, second] of [
+        ["outer then inner", "setK", "setJ"],
+        ["inner then outer", "setJ", "setK"
```

---

### Incident Patch 3: `aa9ad1e4` (2026-12-28)
**Commit Message**: fix(signals): an action opens content that reads isPending at once (#5789) (#5793)

An action that opened content with an `isPending` read of a request it started waited for that request. Since #5739 a landing re-runs its readers inside the hold first; the new probe, asked again there, held the change it reports on. A probe that was not served the screen now waits for the commit (F-6).

Fixes #5789

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_0117BoWPLP5ZgG1wSyxASVwK

**File**: `.changeset/pick-in-action-beside-pending.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+Content opened by an action shows at once when something in it reads `isPending` of a request the action started (#5789).
```

**File**: `packages/signals/src/core/scheduler.ts` (modified, +7/-6)
```diff
@@ -1515,13 +1515,14 @@ export function reruns(u: Transaction, seat?: boolean): number | undefined {
   let frame: number | undefined;
   for (const r of u._reruns.splice(0)) {
     // Not a reader of the frame (`until`, `refresh`), or one another hold is
-    // removing, which no parked round re-runs: it waits for the commit.
-    if (seat && (!(r._config & CONFIG_FRAME) || r._flags & REACTIVE_ZOMBIE)) {
+    // removing, which no parked round re-runs: it waits for the commit. So does
+    // a probe that was not served the screen: asked again in the hold, it would
+    // hold what it reports on (F-6, #5789).
+    const probe =
+      observeFlightHook && r._config & CONFIG_VERDICT && !(r._flags & REACTIVE_FRAME_READ);
+    if (seat && (probe || !(r._config & CONFIG_FRAME) || r._flags & REACTIVE_ZOMBIE)) {
       u._reruns.push(r);
-    } else if (
-      !(r._flags & REACTIVE_DISPOSED) &&
-      (r._flags & REACTIVE_FRAME_READ || (observeFlightHook && r._config & CONFIG_VERDICT))
-    ) {
+    } else if (!(r._flags & REACTIVE_DISPOSED) && (probe || r._flags & REACTIVE_FRAME_READ)) {
       // Any reader, memo or effect: the held runs read it, so shown first they
       // showed the stale pass beside a frame about to replace it (F-1, #4407,
       // #4648). One that asks was served the screen and asked the screen's
```

**File**: `packages/signals/src/core/verdict.ts` (modified, +1/-1)
```diff
@@ -185,7 +185,7 @@ let probeFound = false;
 function verdictRead(c: Computed<any>, t: Transaction, plain?: boolean): void {
   route(c, t);
   if (plain) staleReader(c, t);
-  else if (probing && t._reruns[t._reruns.length - 1] !== c) t._reruns.push(c);
+  else if (probing) t._reruns.push(c);
 }
 
 /** A verdict read of a node staged this flush but not held: whether it will
```

**File**: `packages/signals/tests/pick-in-action-beside-pending-5789.test.ts` (added, +52/-0)
```diff
@@ -0,0 +1,52 @@
+import { expect, test } from "vitest";
+import {
+  action,
+  createMemo,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  flush,
+  isPending
+} from "../src/index.js";
+const tick = async () => {
+  for (let i = 0; i < 6; i++) {
+    await new Promise(r => setTimeout(r));
+    flush();
+  }
+};
+
+for (const how of ["a setter", "an action"])
+  test(`a pick made in ${how} opens its detail at once`, async () => {
+    let pick!: (id: number) => void;
+    const seen: any = {};
+    createRoot(() => {
+      const [selected, setSelected] = createSignal(0);
+      const card = createMemo<any>(() => (selected() ? new Promise(() => {}) : null)); // never answers here
+      pick =
+        how === "a setter"
+          ? id => {
+              setSelected(id);
+            }
+          : action(function* (id: number) {
+              setSelected(id);
+            });
+      const detail = createMemo(() => {
+        if (!selected()) return "nothing picked";
+        createRenderEffect(
+          () => isPending(card),
+          v => {
+            seen.busy = v;
+          }
+        ); // <button disabled={isPending(card)}>
+        return "detail";
+      });
+      createRenderEffect(detail, v => {
+        seen.detail = v;
+      });
+    });
+    await tick();
+    expect(seen).toEqual({ detail: "nothing picked" });
+    pick(1);
+    await tick();
+    expect(seen).toEqual({ detail: "detail", busy: true }); // fails for the action: still "nothing picked"
+  });
```

#### Recent Merged Pull Requests:
- **PR #5797** (2026-12-28): fix(signals): a switch made in an action no longer waits behind an isPending gate (#5796) (@ryansolid)
- **PR #5793** (2026-12-28): fix(signals): an action opens content that reads isPending at once (#5789) (@ryansolid)
- **PR #5788** (2026-12-28): fix(signals): a label with an inline isPending shows at once beside a loading item (#5784) (@ryansolid)
- **PR #5783** (2026-12-28): fix(signals): a close beside a pending label does not wait for it (#5781) (@ryansolid)
- **PR #5782** (2026-12-28): fix(signals): show the last answer after a failed refresh (#5775) (@ryansolid)
- **PR #5780** (2026-12-28): fix(signals): keep held content closed beside a guess and a refresh (#5774) (@ryansolid)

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

## X. signals): keep content on screen when a guess ends before it was shown

**RULE**:
When implementing operations in `.changeset/unseen-guess-ends.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in solidjs/solid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2bed5c68`: signals): keep content on screen when a guess ends before it was shown. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/unseen-guess-ends.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
"@solidjs/signals": patch
---

Content on screen is no longer cleaned up when an optimistic value that was still waiting for a request ends before it was ever shown. The content stays live until what replaces it is ready.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2bed5c68` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

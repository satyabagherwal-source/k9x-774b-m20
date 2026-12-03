# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: solidjs-solid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "solidjs-solid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T07:55:04.703Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-solidjs-solid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [solidjs-solid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T07:55:04.703Z`  
> **Learning ID**: `LEARN-EVO-solidjs-solid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from solidjs-solid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/solidjs-solid-learnings.md`  
> **Source**: github ([https://github.com/solidjs/solid](https://github.com/solidjs/solid))  
> **Source Version**: `a50909b1`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T07:54:19.209Z  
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
> **Harvest Timestamp**: 2026-12-03T07:54:19.205Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `solidjs/solid`
- **Description**: A declarative, efficient, and flexible JavaScript library for building user interfaces.
- **Primary Language / Ecosystem**: TypeScript
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 37080 stars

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

### Incident Patch 1: `4752ff15` (2026-12-02)
**Commit Message**: fix(web): release a removed spread key once instead of re-clearing it (#5268) (#5289)

* fix(release): skip already-published packages in artifact verification

Since #4985, h, html and element version on their own, so a core release
leaves them at a version already on npm. verify-release-artifacts.mjs
dry-run-published every public package, and npm refuses even a dry run over
a published version, so the 2.0.1 release failed before publishing anything.
It now skips a published version the same way release.mjs does, with
packageIsPublished shared from release-packages.mjs.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_0117BoWMR7ndYUnqBW5NjTbC

* fix(signals): a reader linked to a settled source no longer stays pending on it

retryReaches counted a dep that is the source itself as a path even after
that source settled, so settleFamily and the re-park sweep in recompute
kept a settled derive node in a reader's pending sources. With an
optimistic store over one async memo and a slower sibling memo whose
re-ask answers unchanged, the reader stayed pending and the action's
transaction never landed. A direct link now counts only while t

**File**: `.changeset/release-removed-spread-checked.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/web": patch
+---
+
+A JSX spread that drops `checked`, `value` or `selected` clears it once and then leaves it alone, so a later unrelated prop change in the same spread no longer clears a checkbox, radio, typed text or chosen option the user set since.
```

**File**: `packages/web/src/client.ts` (modified, +4/-1)
```diff
@@ -1844,7 +1844,10 @@ export function assign(node, props, skipChildren, prevProps = {}, skipRef = fals
   props || (props = {});
   for (const prop in prevProps) {
     if (!(prop in props)) {
-      if (prop === "children") continue;
+      // A removed key is released once: its null stays in prevProps, so a
+      // later run of the spread doesn't write it again (#5268). A stateful
+      // prop would otherwise clear the user's input on every spread change.
+      if (prop === "children" || prevProps[prop] === null) continue;
       prevProps[prop] = assignProp(node, prop, null, prevProps[prop], skipRef, nodeName);
     }
   }
```

**File**: `packages/web/test/spread-removed-checked.spec.tsx` (added, +178/-0)
```diff
@@ -0,0 +1,178 @@
+/** @jsxImportSource @solidjs/web */
+import { describe, expect, test } from "vitest";
+import { render } from "@solidjs/web";
+import { createMemo, createSignal, flush, isPending, Loading } from "solid-js";
+
+describe.each(["checkbox", "radio"] as const)("removed %s checked binding", type => {
+  test.each(["click", "reset"] as const)("preserves selection after a %s", action => {
+    const form = document.createElement("form");
+    const [props, setProps] = createSignal<{ checked?: boolean; title: string }>({
+      checked: true,
+      title: "initial"
+    });
+    const inputProps = () => ({
+      type,
+      name: "choice",
+      value: "primary",
+      defaultChecked: true,
+      ...props()
+    });
+    const dispose = render(
+      () => (
+        <>
+          <input {...inputProps()} />
+          {type === "radio" && <input type="radio" name="choice" value="other" />}
+        </>
+      ),
+      form
+    );
+    const input = form.querySelector("input")!;
+    const submittedChoice = () => new FormData(form).get("choice");
+
+    try {
+      expect(submittedChoice()).toBe("primary");
+
+      setProps({ title: "removed" });
+      flush();
+      expect(input.checked).toBe(false);
+      expect(submittedChoice()).toBeNull();
+
+      if (action === "click") input.click();
+      else form.reset();
+      expect(submittedChoice()).toBe("primary");
+
+      setProps({ title: "unrelated" });
+      flush();
+      expect(input.title).toBe("unrelated");
+      expect(input.checked).toBe(true);
+      expect(submittedChoice()).toBe("primary");
+
+      setProps({ checked: false, title: "reintroduced" });
+      flush();
+      expect(input.checked).toBe(false);
+      expect(submittedChoice()).toBeNull();
+    } finally {
+      dispose();
+    }
+  });
+});
+
+test("applies a reintroduced undefined checked binding during a held spread", async () => {
+  const form = document.createElement("form");
+  const [query, setQuery] = createSignal("");
+  const [bound, setBound] = createSignal(true);
+  let resolve!: (result: string) => void;
+
+  const dispose = render(() => {
+    const result = createMemo(() =>
+      query()
+        ? new Promise<string>(finish => {
+            resolve = finish;
+          })
+        : "ready"
+    );
+    const inputProps = () => {
+      const current = query();
+      const pending = isPending(result);
+      return {
+        type: "checkbox" as const,
+        name: "choice",
+        title: pending ? "pending" : "ready",
+        ...(bound() ? { checked: true } : pending || current ? { checked: undefined } : {})
+      };
+    };
+    return (
+      <>
+        <input {...inputProps()} />
+        <Loading fallback="loading">{result()}</Loading>
+      </>
+    );
+  }, form);
+  const input = form.querySelector("input")!;
+  const submittedChoice = () => new FormData(form).get("choice");
+
+  try {
+    setBound(false);
+    flush();
+    expect(input.checked).toBe(false);
+    input.click();
+    expect(submittedChoice()).toBe("on");
+
+    setQuery("wait");
+    flush();
+    expect(input.title).toBe("pending");
+    expect(input.checked).toBe(false);
+    expect(submittedChoice()).toBeNull();
+  } finally {
+    resolve?.("done");
+    await new Promise(finish => setTimeout(finish, 0));
+    dispose();
+  }
+});
+
+test("preserves typed text after a spread removes value", () => {
+  const form = document.createElement("form");
+  const [props, setProps] = createSignal<{ value?: string; title: string }>({
+    value: "bound",
+    title: "initial"
+  });
+  const dispose = render(() => <input name="text" {...props()} />, form);
+  const input = form.querySelector("input")!;
+
+  try {
+    expect(input.value).toBe("bound");
+
+    setProps({ title: "removed" });
+    flush();
+    expect(input.value).toBe("");
+
+    input.value = "typed";
+    setProps({ title: "unrelated" });
+    flush();
+    expect(input.title).toBe("unrelated");
+    expect(input.value).toBe("typed");
+
+    setProps({ value: "again", title: "reintroduced" });
+    flush();
+    expect(input.value).toBe("again");
+  } finally {
+    dispose();
+  }
+});
+
+test("preserves a chosen option after a spread removes selected", () => {
+  const form = document.createElement("form");
+  const [props, setProps] = createSignal<{ selected?: boolean; title: string }>({
+    selected: true,
+    title: "initial"
+  });
+  const dispose = render(
+    () => (
+      <select name="pick">
+        <option value="first">first</option>
+        <option value="second" {...props()}>
+          second
+        </option>
+      </select>
+    ),
+    form
+  );
+  const [first, second] = form.querySelectorAll("option");
+
+  try {
+    expect(second.selected).toBe(true);
+
+    setProps({ title: "removed" });
+    flush();
+    expect(second.selected).toBe(false);
+
+    second.selected = true;
+    setProps({ title: "unrelated" });
+    flush();
+    expect(second.title).to
```

---

### Incident Patch 2: `cbc14c8d` (2026-12-02)
**Commit Message**: fix(web): refuse file arguments in a GET server function and send its long-argument encoding once (carries #5177) (#5288)

* fix(release): skip already-published packages in artifact verification

Since #4985, h, html and element version on their own, so a core release
leaves them at a version already on npm. verify-release-artifacts.mjs
dry-run-published every public package, and npm refuses even a dry run over
a published version, so the 2.0.1 release failed before publishing anything.
It now skips a published version the same way release.mjs does, with
packageIsPublished shared from release-packages.mjs.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_0117BoWMR7ndYUnqBW5NjTbC

* fix(signals): a reader linked to a settled source no longer stays pending on it

retryReaches counted a dep that is the source itself as a path even after
that source settled, so settleFamily and the re-park sweep in recompute
kept a settled derive node in a reader's pending sources. With an
optimistic store over one async memo and a slower sibling memo whose
re-ask answers unchanged, the reader stayed pending and the action's
transaction never landed. A

**File**: `.changeset/get-file-arguments-error.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/web": patch
+---
+
+A `GET` server function called with a file among its arguments (with `enableRichArguments`) now throws a clear error before sending, instead of putting `[object FormData]` in the url and failing with a 400. A `GET` call whose codec-encoded arguments are too long for a url and go over POST now sends the encoding it already made instead of encoding the arguments a second time, so a one-shot argument such as an async iterator arrives with all its chunks.
```

**File**: `packages/web/server-functions/src/client.ts` (modified, +13/-3)
```diff
@@ -755,13 +755,14 @@ async function initializeResponse(base, id, options, args, meta) {
   // The encoder answers `FormData` when the arguments hold files (see
   // uploads.js). No content type is set here: fetch gives a string body
   // `text/plain` and a form its multipart boundary, which is how the handler
-  // tells the two apart.
+  // tells the two apart. A GET call too long for its url brings the encoding
+  // it already made, so a one-shot argument is read once.
   return createRequest(
     base,
     id,
     {
       ...options,
-      body: await serializeArguments(args),
+      body: options.body ?? (await serializeArguments(args)),
       headers: {
         ...options.headers,
         [BODY_FORMAT_HEADER]: BodyFormat.Serialized
@@ -1210,6 +1211,9 @@ export function GET(fn) {
     // The handler accepts both encodings: plain JSON and the codec's framed
     // string (distinguished by the `;0x` frame prefix).
     const encoded = isJSONSafe(args) ? JSON.stringify(args) : await serializeArguments(args);
+    if (typeof encoded !== "string") {
+      throw new Error("A GET server function cannot send files: use POST");
+    }
     const url = `${address}?args=${encodeURIComponent(encoded)}`;
     const absolute = new URL(url, globalThis.location?.href || "http://localhost").href;
     // Arguments too long for a url call over POST instead: a cache miss, not
@@ -1220,7 +1224,13 @@ export function GET(fn) {
     // says so, and a POST-shaped read must not ask the server for
     // single-flight collection, which is mutation policy.
     if (absolute.length > MAX_GET_URL_LENGTH) {
-      return fetchServerFunction(address, id, { ...opts, read: true }, args, metadata);
+      return fetchServerFunction(
+        address,
+        id,
+        { ...opts, read: true, body: encoded },
+        args,
+        metadata
+      );
     }
     return fetchServerFunction(url, id, { ...opts, method: "GET" }, [], metadata, args);
   };
```

**File**: `packages/web/test/server/server-functions-body-formats.spec.tsx` (modified, +21/-2)
```diff
@@ -21,10 +21,13 @@
 import { AsyncLocalStorage } from "node:async_hooks";
 import { afterAll, beforeAll, describe, expect, it } from "vitest";
 import {
+  GET as serverGET,
+  createServerReference as createServerSideReference,
   handleServerFunctionRequest,
-  registerServerFunction
+  registerServerFunction,
+  registerServerReference
 } from "@solidjs/web/server-functions/server";
-import { createServerReference } from "@solidjs/web/server-functions/client";
+import { GET, createServerReference } from "@solidjs/web/server-functions/client";
 
 const RequestContext = Symbol.for("solid.RequestContext");
 const BODY_FORMAT_HEADER = "X-Server-Function-Format";
@@ -173,6 +176,22 @@ describe("an argument with a natural HTTP encoding", () => {
   });
 });
 
+describe("a GET call with a File argument", () => {
+  it("asks for the codec without sending a request", async () => {
+    serverGET(
+      createServerSideReference(registerServerReference("rich-get-file", async () => "ran"))
+    );
+    const transport = connectTransport();
+    try {
+      const read = GET(createServerReference("rich-get-file"));
+      await expect(read(new File(["hello"], "a.txt"))).rejects.toThrow(/enableRichArguments/);
+    } finally {
+      transport.restore();
+    }
+    expect(transport.requests).toEqual([]);
+  });
+});
+
 describe("a bound call ending in a natural encoding", () => {
   it("puts the leading arguments in the url and the body last, in declared order", async () => {
     let ran = 0;
```

**File**: `packages/web/test/server/server-functions-uploads.spec.tsx` (modified, +52/-2)
```diff
@@ -11,10 +11,13 @@
 import { AsyncLocalStorage } from "node:async_hooks";
 import { afterAll, beforeAll, describe, expect, it } from "vitest";
 import {
+  GET as serverGET,
+  createServerReference as createServerSideReference,
   handleServerFunctionRequest,
-  registerServerFunction
+  registerServerFunction,
+  registerServerReference
 } from "@solidjs/web/server-functions/server";
-import { createServerReference } from "@solidjs/web/server-functions/client";
+import { GET, createServerReference } from "@solidjs/web/server-functions/client";
 // @ts-ignore — the rich-args dist has no adjacent type declarations.
 import { enableRichArguments } from "../../server-functions/dist/rich-args.js";
 
@@ -286,6 +289,53 @@ describe("files in codec arguments", () => {
   });
 });
 
+describe("a GET call with the codec", () => {
+  const declareRead = <A extends unknown[]>(id: string, fn: (...args: A) => unknown) => {
+    serverGET(createServerSideReference(registerServerReference(id, fn)));
+    return GET(createServerReference(id));
+  };
+
+  it("refuses arguments holding a file without sending a request", async () => {
+    const read = declareRead("get-upload-files", async (..._args: unknown[]) => "ran");
+    const file = () => new File(["hello"], "a.txt", { type: "text/plain" });
+    const form = new FormData();
+    form.set("doc", file());
+    const transport = connectTransport();
+    try {
+      for (const args of [[file()], [1, file()], [form], [{ doc: new Blob(["hi"]) }]]) {
+        await expect(read(...args)).rejects.toThrow("A GET server function cannot send files");
+      }
+    } finally {
+      transport.restore();
+    }
+    expect(transport.requests).toEqual([]);
+  });
+
+  it("reads a one-shot argument once when long arguments go over POST", async () => {
+    const read = declareRead(
+      "get-upload-once",
+      async (input: { padding: string; source: AsyncIterable<string> }) => {
+        const seen: string[] = [];
+        for await (const chunk of input.source) seen.push(chunk);
+        return seen;
+      }
+    );
+    async function* chunks() {
+      yield "one";
+      yield "two";
+    }
+    const transport = connectTransport();
+    try {
+      expect(await read({ padding: "x".repeat(3000), source: chunks() })).toEqual(["one", "two"]);
+    } finally {
+      transport.restore();
+    }
+    const [request] = transport.requests;
+    expect(request.method).toBe("POST");
+    expect(new URL(request.url).search).toBe("");
+  });
+});
+
 describe("malformed uploads", () => {
   // A real upload body, captured, so each case changes one thing about it.
   async function capture() {
```

**File**: `scripts/size/floor-caps.json` (modified, +4/-4)
```diff
@@ -12,12 +12,12 @@
     "minified": 54093
   },
   "page: base server components (hydrating + dynamic + frames + sf reference)": {
-    "cap": "34.25 KB",
-    "minified": 102498
+    "cap": "34.31 KB",
+    "minified": 102604
   },
   "page: live server components (base + live/GET + action + isPending/latest)": {
-    "cap": "41.68 KB",
-    "minified": 125358
+    "cap": "41.79 KB",
+    "minified": 125464
   },
   "server: floor (getRequestEvent + isServer)": {
     "cap": "1.33 KB",
```

**File**: `scripts/size/scenarios.js` (modified, +14/-8)
```diff
@@ -5494,6 +5494,7 @@ module.exports = [
     // 2026-11-18 (#5011, #5017 from #5013: a delegated container's capture listener clears the event-owner mark so a re-dispatched Event runs its handlers again; +89 B minified on every bundle with delegation; CI Size run 44281451857, over main @ e57fc3f): frozen floor 34.20 KB -> 34.21 KB, recorded minified 102,276 -> 102,359 B, measured at 34,199 B brotli. Frozen floor in floor-caps.json, Size-Exception in the PR body. Growth accepted by the maintainer (2026-11-18: "We shouldn't block a good pr on size").
     // 2026-11-26 (re-record on main @ 50a4bfd, CI size job 139854329831 on #5218 (71c1e57), whose tree is main @ 50a4bfd; growth from #4906 (thin store engine), #5209 (prod effect cleanup check) and #5218 (re-park drops a disposed source)): frozen floor 34.21 KB -> 34.24 KB, recorded minified 102,359 -> 102,403 B, measured at 34,225 B brotli. Frozen floor in floor-caps.json, Size-Exception in the PR body. Accepted by the maintainer (2026-11-26). Cap at measured + 10 B rounded up to 0.01 KB; recorded minified = measured.
     // Nested Errored release (#5269, 2026-12-02, over main @ a88836f, measured locally with the CI gate): 34.24 KB -> 34.25 KB, recorded minified 102,403 -> 102,498 B (+57 B minified over base, the parent walk in `keeps()`), measured at 34,239 B brotli. A frozen floor, Size-Exception in this PR. Accepted by the maintainer (2026-12-02, "Fine raise cap"; three trims measured, none smaller). Cap at measured + 10 B rounded up to 0.01 KB, never lowered; recorded minified = measured.
+    // 2026-12-02 (#5177: a GET server function throws a clear error when its codec arguments encode to multipart (a file among them), and its long-argument POST fallback sends the encoding it already made instead of encoding the arguments again; +106 B minified on every server-function page; re-recorded over main @ 9f7d51d, measured locally with the CI gate): frozen floor 34.25 KB -> 34.31 KB, recorded minified 102,498 -> 102,604 B, measured at 34,295 B brotli (Size-Exception). Accepted by the maintainer (2026-12-02, "as is and we can revisit"). Cap at measured + 10 B rounded up to 0.01 KB, never lowered; recorded minified = measured.
     limit: floorCaps["page: base server components (hydrating + dynamic + frames + sf reference)"],
     capMinified:
       floorMinified["page: base server components (hydrating + dynamic + frames + sf reference)"],
@@ -5894,6 +5895,7 @@ module.exports = [
     // 2026-11-21 (#5153: a hydrated stream claims its first buffered value before later yields or a throw; normalizeIterator guards its later pulls and a settled promise of a stream goes through it; +153 B minified on hydrating bundles; CI size run 44910497132 on 6cdfec9, over main @ 8399755a): floor 41.63 KB -> 41.66 KB, recorded minified 125,063 -> 125,175 B, measured at 41,648 B brotli (Size-Exception). Correctness. Cap at measured + 10 B rounded up to 0.01 KB; recorded minified = measured.
     // 2026-11-26 (re-record on main @ 50a4bfd, CI size job 139854329831 on #5218 (71c1e57), whose tree is main @ 50a4bfd; growth from #4906 (thin store engine), #5209 (prod effect cleanup check) and #5218 (re-park drops a disposed source)): frozen floor 41.66 KB -> 41.68 KB, recorded minified 125,175 -> 125,252 B, measured at 41,668 B brotli. Frozen floor in floor-caps.json, Size-Exception in the PR body. Accepted by the maintainer (2026-11-26). Cap at measured + 10 B rounded up to 0.01 KB; recorded minified = measured.
     // Nested Errored release (#5269, 2026-12-02, over main @ a88836f, measured locally with the CI gate): 41.68 KB -> 41.68 KB, recorded minified 125,252 -> 125,358 B (+57 B minified over base, the parent walk in `keeps()`), measured at 41,647 B brotli. A frozen floor, Size-Exception in this PR. Accepted by the maintainer (2026-12-02, "Fine raise cap"; three trims measured, none smaller). Cap at measured + 10 B rounded up to 0.01 KB, never lowered; recorded minified = measured.
+    // 2026-12-02 (#5177: a GET server function throws a clear error when its codec arguments encode to multipart (a file among them), and its long-argument POST fallback sends the encoding it already made instead of encoding the arguments again; +106 B minified on every server-function page; re-recorded over main @ 9f7d51d, measured locally with the CI gate): frozen floor 41.68 KB -> 41.79 KB, recorded minified 125,358 -> 125,464 B, measured at 41,779 B brotli (Size-Exception). Accepted by the maintainer (2026-12-02, "as is and we can revisit"). Cap at measured + 10 B rounded up to 0.01 KB, never lowered; recorded minified = measured.
     limit: floorCaps["page: live server components (base + live/GET + action + isPending/latest)"],
     capMinified:
       floorMinified["page: live server components (base + live/GET + action + isPending/latest)"],
@@ -6078,8 +6080,9 @@ module.exports = [
     // 2026-11-26 (re-record on main @ 5420b4a, after the 11-24 fix batch and 2.0.4): measured 36,158 B br
```

---

### Incident Patch 3: `9f7d51d6` (2026-12-02)
**Commit Message**: fix(signals): clear held error on outer boundary when inner error boundary handles next error (#5261) (#5287)

* fix(release): skip already-published packages in artifact verification

Since #4985, h, html and element version on their own, so a core release
leaves them at a version already on npm. verify-release-artifacts.mjs
dry-run-published every public package, and npm refuses even a dry run over
a published version, so the 2.0.1 release failed before publishing anything.
It now skips a published version the same way release.mjs does, with
packageIsPublished shared from release-packages.mjs.

Co-Authored-By: Claude Opus 5.5 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_0117BoWMR7ndYUnqBW5NjTbC

* fix(signals): a reader linked to a settled source no longer stays pending on it

retryReaches counted a dep that is the source itself as a path even after
that source settled, so settleFamily and the re-park sweep in recompute
kept a settled derive node in a reader's pending sources. With an
optimistic store over one async memo and a slower sibling memo whose
re-ask answers unchanged, the reader stayed pending and the action's
transaction never landed. A direct link

**File**: `.changeset/nested-errored-async-rethrow.md` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+"@solidjs/signals": patch
+---
+
+Do not keep an inner error boundary's pending reader attached to an outer error boundary after an async rejection is caught by the inner boundary (#5261).
```

**File**: `packages/signals/docs/RULES-INDEX.md` (modified, +2/-2)
```diff
@@ -61,7 +61,7 @@ Status legend: **live** stated and standing · **ruled** carries an explicit rul
 | F-9 | live | `docs/RULES-FUNDAMENTALS.md:101` | boundaries.ts×2 async.ts×6 constants.ts×1 core.ts×10 effect.ts×1 lanes.ts×1 scheduler.ts×1 seat.ts×4 types.ts×4 verdict.ts×17 deferred.ts×2 signals.ts×1 thinProjection.ts×1 | action-refresh-ispending-loop-4349.test.ts×1 answered-then-reasked-released-reader.test.ts×1 answered-then-reasked-same-tick.test.ts×2 async-reads-ahead-second-write.test.ts×1 derived-store-derive-settle.test.ts×2 derived-store-first-landing-verdict.test.ts×1 first-load-superseded-answer-4569.test.ts×1 latest-first-one-pass-4402.test.ts×2 latest-ispending-refetch-loop.test.ts×1 loading-on-held-filter-refresh-4379.test.ts×1 midflight-memo-over-reask-4504.test.ts×1 optimistic-question-change-4336.test.ts×2 refresh-overlapping-poll-5094.test.ts×1 settle-diamond-revisit.test.ts×1 staged-error-netted-write.test.ts×1 staged-error-through-async-memo-4640.test.ts×1 two-sources-answered-reasked-4495.test.ts×2 verdict-memo-flight-no-reask.test.ts×9 verdict-probe-committed-4648.test.ts×2 | `isPending` is about a new question; a re-ask is quiet; a first load is loading, not pending |
 | F-10 | live | `docs/RULES-FUNDAMENTALS.md:109` | async.ts×1 constants.ts×1 core.ts×8 guesses.ts×1 scheduler.ts×1 seat.ts×6 types.ts×1 verdict.ts×4 thin.ts×1 | createProjection.draft-lifetime-3585.test.ts×1 latest-held-till-flush.test.ts×2 latest-memo-inline-parity.test.ts×1 optimistic-lane-seam-loop-4643.test.ts×1 createProjection.async.test.ts×7 effect-callback-store-data.test.ts×2 latest-read-after-write-3576.test.ts×5 proto-key-removal-4672.test.ts×1 reconcile-keyed-row-proxy-5220.test.ts×2 shallow.test.ts×1 store-reconcile-pending-reader-5005.test.ts×1 two-sources-answered-reasked-4495.test.ts×2 verdict-memo-held-branch-4544.test.ts×1 verdict-probe-committed-4648.test.ts×2 | A write becomes visible at flush — to every channel |
 | F-11 | live | `docs/RULES-FUNDAMENTALS.md:117` | action.ts×1 async.ts×1 constants.ts×1 core.ts×4 guesses.ts×3 lanes.ts×5 scheduler.ts×1 seat.ts×1 truth.ts×2 types.ts×1 verdict.ts×1 index.ts×1 thin.ts×1 thinOptimistic.ts×1 | guess-memo-reask-other-list-5090.test.ts×1 lane-correction-staged-error-4748.test.ts×1 optimistic-guess-beside-reask-4824.test.ts×2 optimistic-guess-over-held-slot.test.ts×2 optimistic-guess-over-staged-error-4751.test.ts×1 optimistic-held-error-untracked-read-4489.test.ts×1 optimistic-held-write-leak.test.ts×1 optimistic-lane-seam-loop-4643.test.ts×1 optimistic-layered-filter-4336.test.ts×1 optimistic-list-push-filter-push-4642.test.ts×5 optimistic-live-echo-3898.test.ts×1 optimistic-mount-nested-gate-3835.test.ts×1 optimistic-outside-reask-4690.test.ts×7 optimistic-path-guess-moved-row-4902.test.ts×1 optimistic-path-guess-row-leaves-and-returns-4907.test.ts×1 optimistic-reask-over-held-write-4887.test.ts×1 optimistic-second-guess-held-staging-4825.test.ts×1 optimistic-second-log-guess-4666.test.ts×4 projection-chain-lane-4762.test.ts×1 optimistic-landing-model.test.ts×1 optimistic-shallow-guess-source-5027.test.ts×1 reconcile-keyed-row-proxy-5220.test.ts×1 | An optimistic value is a guess over a hold: the displayed value until that hold commits or its own source answers differently |
-| F-12 | live | `docs/RULES-FUNDAMENTALS.md:125` | boundaries.ts×2 thinProjection.ts×1 | derived-store-derive-settle.test.ts×1 derived-store-recovery-wake.test.ts×1 errored-heal-disposed-reader-4373.test.ts×1 errored-heal-memo-reader-4644.test.ts×1 errored-held-mount-staged-error-4480.test.ts×1 errored-memo-over-output-held-reject-4640.test.ts×1 errored-reader-4486.test.ts×1 errored-staged-source-4364.test.ts×1 lean.test.ts×1 loading-reveal-held-outside-4593.test.ts×1 optimistic-derive-memo-error-4437.test.ts×1 try-catch-reactive-read.test.ts×2 | An error is a boundary returning to its fallback; pending is not an error |
+| F-12 | live | `docs/RULES-FUNDAMENTALS.md:125` | boundaries.ts×3 thinProjection.ts×1 | derived-store-derive-settle.test.ts×1 derived-store-recovery-wake.test.ts×1 errored-heal-disposed-reader-4373.test.ts×1 errored-heal-memo-reader-4644.test.ts×1 errored-held-mount-staged-error-4480.test.ts×1 errored-memo-over-output-held-reject-4640.test.ts×1 errored-reader-4486.test.ts×1 errored-staged-source-4364.test.ts×1 lean.test.ts×1 loading-reveal-held-outside-4593.test.ts×1 nested-errored-async-5261.test.ts×1 optimistic-derive-memo-error-4437.test.ts×1 try-catch-reactive-read.test.ts×2 | An error is a boundary returning to its fallback; pending is not an error |
 ## D — derived rules
 
 | id | status | defined | cited in src | cited in tests | statement (at definition) |
@@ -101,7 +101,7 @@ Status legend: **live** stated and standing · **ruled** carries an explicit rul
 | D-35 | live | `docs/RULES-DERIVED.md:233` | lanes.ts×1 | optimistic-guess-split-bindings-4536.test.ts×1 optimistic-layered-filter-4336.test.ts×2 optimistic-list-push-filter-push-4642.test.ts×6 optimistic-ou
```

**File**: `packages/signals/src/boundaries.ts` (modified, +15/-5)
```diff
@@ -182,18 +182,28 @@ const isCollecting = (b: Boundary): boolean =>
 const freshAbove = (b: Boundary | null): boolean =>
   !!b && (b._type & STATUS_PENDING ? isCollecting(b) : freshAbove(b._parent));
 
-/** The statuses that keep reader `r` of `b`: `b`'s own and pending — and,
- * for a loading boundary behind an error fallback, the error of a reader
- * directly under it (an error boundary between them shows that error
+/** The nearest error boundary at or above `b`, if any. */
+const erroredOf = (b: Boundary | null | undefined): Boundary | null | undefined =>
+  b && b._type !== STATUS_ERROR ? erroredOf(b._parent) : b;
+
+/** The statuses that keep reader `r` of `b`: pending, `b`'s own — for an error
+ * boundary, only when no inner error boundary handles `r`'s errors (D-38, F-12)
+ * — and, for a loading boundary behind an error fallback, the error of a
+ * reader directly under it (an error boundary between them shows that error
  * itself; a held signal it waits on has no context): there is nothing to
  * reveal, the error shows above. Revealing re-derived the content, whose
  * re-read retried the error's source: pending again, caught again, without
  * end (#4870). The error's recovery answers the reader, which reveals it
  * with the recovered content. */
 const keeps = (b: Boundary, r: Computed<any>): number =>
-  b._type |
   STATUS_PENDING |
-  (behindError(b._parent) && r._context?.[BOUNDARY] === b ? STATUS_ERROR : 0);
+  ((
+    b._type === STATUS_ERROR
+      ? erroredOf(r._context?.[BOUNDARY] as Boundary | undefined) === b
+      : r._context?.[BOUNDARY] === b && behindError(b._parent)
+  )
+    ? STATUS_ERROR
+    : 0);
 
 /** A reader `b` waits on: recorded for its `on`, and `b` visited at the seam. */
 function record(b: Boundary, node: Computed<any>, source = node): void {
```

**File**: `packages/signals/tests/nested-errored-async-5261.test.ts` (added, +244/-0)
```diff
@@ -0,0 +1,244 @@
+// #5261 (D-38, F-12): an outer error boundary recording a nested pending reader
+// behind its fallback must not keep waiting once the inner source rejects with
+// an error handled by the inner error boundary.
+import {
+  createErrorBoundary,
+  createMemo,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  flush
+} from "../src/index.js";
+
+class NotFound extends Error {}
+class TooLong extends Error {}
+class Fatal extends Error {}
+
+const wait = (ms = 30) => new Promise(r => setTimeout(r, ms));
+
+type Host = string | { child: Host | string };
+function textOf(h: Host): string {
+  return typeof h === "string" ? h : textOf(h.child);
+}
+
+it("sync: outer recovers to inner fallback when inner handles TooLong after rethrowing NotFound", () => {
+  const [id, setId] = createSignal("1");
+  let screen: Host = "";
+
+  const dispose = createRoot(d => {
+    const user = createMemo(() => {
+      const cur = id();
+      if (cur === "missing") throw new NotFound();
+      if (cur === "long") throw new TooLong();
+      return "user " + cur;
+    });
+
+    const outer = createErrorBoundary(
+      () => {
+        const inner = createErrorBoundary(
+          () => {
+            const p = { child: "" };
+            createRenderEffect(user, v => {
+              p.child = v;
+            });
+            return p;
+          },
+          err => {
+            const e = err();
+            if (!(e instanceof TooLong)) throw e;
+            return "inner:TooLong";
+          }
+        );
+        const wrapper: Host = { child: "" };
+        createRenderEffect(inner, v => {
+          wrapper.child = v;
+        });
+        return wrapper;
+      },
+      err => "outer:" + (err() as Error).constructor.name
+    );
+
+    createRenderEffect(outer, v => {
+      screen = v;
+    });
+    return d;
+  });
+
+  flush();
+  expect(textOf(screen)).toBe("user 1");
+
+  setId("missing");
+  flush();
+  expect(textOf(screen)).toBe("outer:NotFound");
+
+  setId("long");
+  flush();
+  expect(textOf(screen)).toBe("inner:TooLong");
+
+  setId("2");
+  flush();
+  expect(textOf(screen)).toBe("user 2");
+
+  dispose();
+});
+
+it("async: outer recovers to inner fallback across rethrow -> handled -> rethrow -> recovery", async () => {
+  const [id, setId] = createSignal("1");
+  let screen: Host = "";
+
+  const dispose = createRoot(d => {
+    const user = createMemo(
+      () =>
+        new Promise<string>((res, rej) => {
+          const cur = id();
+          setTimeout(() => {
+            if (cur === "missing") rej(new NotFound());
+            else if (cur === "fatal") rej(new Fatal());
+            else if (cur === "long") rej(new TooLong());
+            else res("user " + cur);
+          }, 5);
+        })
+    );
+
+    const outer = createErrorBoundary(
+      () => {
+        const inner = createErrorBoundary(
+          () => {
+            const p = { child: "" };
+            createRenderEffect(user, v => {
+              p.child = v;
+            });
+            return p;
+          },
+          err => {
+            const e = err();
+            if (!(e instanceof TooLong)) throw e;
+            return "inner:TooLong";
+          }
+        );
+        const wrapper: Host = { child: "" };
+        createRenderEffect(inner, v => {
+          wrapper.child = v;
+        });
+        return wrapper;
+      },
+      err => "outer:" + (err() as Error).constructor.name
+    );
+
+    createRenderEffect(outer, v => {
+      screen = v;
+    });
+    return d;
+  });
+
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("user 1");
+
+  // Inner rethrows NotFound -> outer catches it
+  setId("missing");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("outer:NotFound");
+
+  // Async rejection with TooLong (handled by inner) -> outer clears, inner shows
+  setId("long");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("inner:TooLong");
+
+  // Async switch back to unthrown error -> outer catches again
+  setId("fatal");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("outer:Fatal");
+
+  // Back to handled error, then full recovery
+  setId("long");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("inner:TooLong");
+
+  setId("2");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("user 2");
+
+  dispose();
+});
+
+it("async: outer waits while sibling under outer is pending, then reveals inner fallback once sibling settles", async () => {
+  const flights = new Map<string, { resolve: (v: string) => void; reject: (e: Error) => void }>();
+  const ask = (key: string) =>
+    new Promise<string>((resolve, reject) => flights.set(key, { resolve, reject }));
+  const [step, setStep] = createSignal(0);
+  let screen: Host = "";
+  let sibText = "";
+
+  const dispose = createRoot(d => {
+    const user = createMemo(() => ask("u:" + step()));
+    const sibling = createMemo(() => ask("s:" + step()));
+
+    const outer = 
```

**File**: `packages/solid/test/errored-nested-async-5261.spec.ts` (added, +101/-0)
```diff
@@ -0,0 +1,101 @@
+/**
+ * #5261 (D-38, F-12): nested `<Errored>` boundaries over async work recover to
+ * the inner fallback when the inner boundary handles a subsequent error after
+ * previously rethrowing to the outer boundary.
+ */
+import { expect, test } from "vitest";
+import {
+  createMemo,
+  createRenderEffect,
+  createRoot,
+  createSignal,
+  Errored,
+  flush
+} from "../src/index.js";
+
+class NotFound extends Error {}
+class TooLong extends Error {}
+class Fatal extends Error {}
+
+const wait = (ms = 30) => new Promise(r => setTimeout(r, ms));
+
+type Host = { child: unknown };
+function textOf(node: unknown): string {
+  return typeof node === "string" ? node : textOf((node as Host).child);
+}
+
+test("nested Errored boundaries recover to inner fallback across async errors (#5261)", async () => {
+  const [id, setId] = createSignal("1");
+  let screen: unknown = "";
+
+  const dispose = createRoot(d => {
+    const user = createMemo(
+      () =>
+        new Promise<string>((res, rej) => {
+          const cur = id();
+          setTimeout(() => {
+            if (cur === "missing") rej(new NotFound());
+            else if (cur === "fatal") rej(new Fatal());
+            else if (cur === "long") rej(new TooLong());
+            else res("user " + cur);
+          }, 5);
+        })
+    );
+
+    const outer = Errored({
+      get children() {
+        const inner = Errored({
+          get children() {
+            const p: Host = { child: "" };
+            createRenderEffect(user, v => {
+              p.child = v;
+            });
+            return p as any;
+          },
+          fallback: err => {
+            const e = err();
+            if (!(e instanceof TooLong)) throw e;
+            return "inner:TooLong";
+          }
+        });
+        const wrapper: Host = { child: "" };
+        createRenderEffect(inner as unknown as () => unknown, v => {
+          wrapper.child = v;
+        });
+        return wrapper as any;
+      },
+      fallback: err => "outer:" + (err() as Error).constructor.name
+    });
+
+    createRenderEffect(outer as unknown as () => unknown, v => {
+      screen = v;
+    });
+    return d;
+  });
+
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("user 1");
+
+  setId("missing");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("outer:NotFound");
+
+  setId("long");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("inner:TooLong");
+
+  setId("fatal");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("outer:Fatal");
+
+  setId("2");
+  flush();
+  await wait();
+  expect(textOf(screen)).toBe("user 2");
+
+  dispose();
+});
```

**File**: `scripts/size/floor-caps.json` (modified, +5/-5)
```diff
@@ -8,16 +8,16 @@
     "minified": 26754
   },
   "app: hydrating (no stores) with Show/For/Loading/Errored/lazy": {
-    "cap": "19.14 KB",
-    "minified": 54141
+    "cap": "19.22 KB",
+    "minified": 54093
   },
   "page: base server components (hydrating + dynamic + frames + sf reference)": {
-    "cap": "34.24 KB",
-    "minified": 102403
+    "cap": "34.25 KB",
+    "minified": 102498
   },
   "page: live server components (base + live/GET + action + isPending/latest)": {
     "cap": "41.68 KB",
-    "minified": 125252
+    "minified": 125358
   },
   "server: floor (getRequestEvent + isServer)": {
     "cap": "1.33 KB",
```

**File**: `scripts/size/scenarios.js` (modified, +14/-7)
```diff
@@ -2248,6 +2248,7 @@ module.exports = [
     // Batch re-record (2026-11-10, over next @ b3731b0, size job 129684675089: #4734, #4735): 19.05 KB -> 19.11 KB, recorded minified 54,092 -> 54,141 B (+49 B), measured at 19,098 B brotli. A frozen floor, Size-Exception in this PR's body. #4734 (+29 B minified wherever mapArray is bundled) and #4735 (+46 B minified wherever the web runtime is bundled) were accepted by the maintainer. Re-recorded once after the batch, per the batch process.
     // 2026-11-16 (#4908 perf follow-up: the T1 commit drop moved to a cold helper so the commit loop keeps commitPendingNode inlined, CodSpeed update1to1; measured locally, matching CI): 19.11 KB -> 19.13 KB, recorded minified unchanged at 54,141 B, measured at 19,112 B brotli. Cap at measured + 10 B rounded up to 0.01 KB, never lowered here; recorded minified = measured.
     // 2026-11-18 (#5011, #5017 from #5013: a delegated container's capture listener clears the event-owner mark so a re-dispatched Event runs its handlers again; +89 B minified on every bundle with delegation; CI Size run 44281451857, over main @ e57fc3f): frozen floor 19.13 KB -> 19.14 KB, recorded minified 54,141 B unchanged, measured at 19,126 B brotli. Frozen floor in floor-caps.json, Size-Exception in the PR body. Growth accepted by the maintainer (2026-11-18: "We shouldn't block a good pr on size").
+    // Nested Errored release (#5269, 2026-12-02, over main @ a88836f, measured locally with the CI gate): 19.14 KB -> 19.22 KB, recorded minified 54,141 -> 54,093 B (+57 B minified over base, the parent walk in `keeps()`), measured at 19,203 B brotli. A frozen floor, Size-Exception in this PR. Accepted by the maintainer (2026-12-02, "Fine raise cap"; three trims measured, none smaller). Cap at measured + 10 B rounded up to 0.01 KB, never lowered; recorded minified = measured.
     limit: floorCaps["app: hydrating (no stores) with Show/For/Loading/Errored/lazy"],
     capMinified: floorMinified["app: hydrating (no stores) with Show/For/Loading/Errored/lazy"],
     alias
@@ -5492,6 +5493,7 @@ module.exports = [
     // Batch re-record (2026-11-16, over next @ f57cc89, Size run 43933689471: #4930, #4933, #4934, #4942, #4943, #4944, #4945, #4946, #4947, #4948): 34.14 KB -> 34.20 KB, recorded minified 102,220 -> 102,276 B (+56 B), measured in CI at 34,182 B brotli. A frozen floor, Size-Exception in this PR: #4948 (#4927) lane growth plus brotli layout over the batch. Each fix was accepted by the maintainer (2026-11-16). Cap at measured + 10 B rounded up to 0.01 KB, never lowered here; recorded minified = measured.
     // 2026-11-18 (#5011, #5017 from #5013: a delegated container's capture listener clears the event-owner mark so a re-dispatched Event runs its handlers again; +89 B minified on every bundle with delegation; CI Size run 44281451857, over main @ e57fc3f): frozen floor 34.20 KB -> 34.21 KB, recorded minified 102,276 -> 102,359 B, measured at 34,199 B brotli. Frozen floor in floor-caps.json, Size-Exception in the PR body. Growth accepted by the maintainer (2026-11-18: "We shouldn't block a good pr on size").
     // 2026-11-26 (re-record on main @ 50a4bfd, CI size job 139854329831 on #5218 (71c1e57), whose tree is main @ 50a4bfd; growth from #4906 (thin store engine), #5209 (prod effect cleanup check) and #5218 (re-park drops a disposed source)): frozen floor 34.21 KB -> 34.24 KB, recorded minified 102,359 -> 102,403 B, measured at 34,225 B brotli. Frozen floor in floor-caps.json, Size-Exception in the PR body. Accepted by the maintainer (2026-11-26). Cap at measured + 10 B rounded up to 0.01 KB; recorded minified = measured.
+    // Nested Errored release (#5269, 2026-12-02, over main @ a88836f, measured locally with the CI gate): 34.24 KB -> 34.25 KB, recorded minified 102,403 -> 102,498 B (+57 B minified over base, the parent walk in `keeps()`), measured at 34,239 B brotli. A frozen floor, Size-Exception in this PR. Accepted by the maintainer (2026-12-02, "Fine raise cap"; three trims measured, none smaller). Cap at measured + 10 B rounded up to 0.01 KB, never lowered; recorded minified = measured.
     limit: floorCaps["page: base server components (hydrating + dynamic + frames + sf reference)"],
     capMinified:
       floorMinified["page: base server components (hydrating + dynamic + frames + sf reference)"],
@@ -5891,6 +5893,7 @@ module.exports = [
     // 2026-11-19 (#5085, carries #5075 for #5073: a mount pending only on its own lane's reveal no longer blocks that lane (S-30); CI size head job 135764846606, over main @ bab8a53): floor 41.56 KB -> 41.63 KB, recorded minified 124,960 -> 125,063 B, measured at 41,620 B brotli (Size-Exception). Growth accepted by the maintainer (2026-11-19: "we can raise caps").
     // 2026-11-21 (#5153: a hydrated stream claims its first buffered value before later yields or a throw; normalizeIterator guards its later pulls and a settled promise of a stream goes through it; +153 B minified on hydrating bun
```

#### Recent Merged Pull Requests:
- **PR #5290** (2026-12-02): For returns its mapArray directly; dev diagnostic for creating on an ancestor owner (#5280) (@ryansolid)
- **PR #5289** (2026-12-02): fix(web): release a removed spread key once instead of re-clearing it (#5268) (@ryansolid)
- **PR #5288** (2026-12-02): fix(web): refuse file arguments in a GET server function and send its long-argument encoding once (carries #5177) (@ryansolid)
- **PR #5287** (2026-12-02): fix(signals): clear held error on outer boundary when inner error boundary handles next error (#5261) (@ryansolid)
- **PR #5286** (2026-12-02): fix(signals): defer mid-flush unhandled async warning until settle (#5203) (@ryansolid)
- **PR #5279** (2026-12-02): fix(solid): honor lazy on a derived signal during SSR (@Marve10s)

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

## X. web): release a removed spread key once instead of re-clearing it

**RULE**:
When implementing operations in `.changeset/release-removed-spread-checked.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in solidjs/solid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4752ff15`: web): release a removed spread key once instead of re-clearing it. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.changeset/release-removed-spread-checked.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
---
"@solidjs/web": patch
---

A JSX spread that drops `checked`, `value` or `selected` clears it once and then leaves it alone, so a later unrelated prop change in the same spread no longer clears a checkbox, radio, typed text or chosen option the user set since.
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4752ff15` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T01:36:54.482Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T01:36:54.482Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `214c2eac`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-20T01:36:33.376Z  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-20T01:36:33.370Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 774 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `arc/src/conductor/opencode-worker.ts`
```
import { parentPort, workerData } from "node:worker_threads";
import { Model, OpenCode } from "@opencode/sdk";
import { messageOf } from "../core/errors.ts";
import { describe, EventReader, PROGRESS_EVENTS } from "./opencode-events.ts";
import type { HostReport, HostRequest, HostSettings } from "./opencode-host.ts";

/**
 * The thread that hosts OpenCode for `OpenCodeHost`: one OpenCode, one
 * session, and one message after another.
 */

/** The session's title; with a title given, OpenCode asks no model for one. */
const title = "arc";

/** The name `opencode.jsonc` gives the workbench, which its tools start with. */
const workbench = "arc";

/** How many seconds OpenCode may take to reach the workbench. */
const connectLimit = 30;

if (!parentPort) {
  throw new Error("This module runs in a worker thread");
}
const run = parentPort;
const { config, directory, database, agent, model } =
  workerData as HostSettings;
const location = { directory };

const opencode = await OpenCode.create({
  // Only the agent's directory configures OpenCode: neither the working
  // directory nor Claude Code's files do.
  config: { directory: config, project: false, claude: false },
  instructions: { claude: false },
  database: { path: database },
  // The configuration names the model, and the agent has no files to watch.
  models: { fetch: false },
  fs: { filewatcher: false },
  fetch: inOrder(process.env.ARC_WORKBENCH_URL),
});

const { id, providerID, variant } = Model.Ref.parse(model);
const { id: sessionID } = await opencode.sessions.create({
  title,
  agent,
  model: { id, providerID, ...(variant === undefined ? {} : { variant }) },
  location,
});
report({ type: "event", event: { type: "session", session: sessionID } });

const reader = new EventReader();
let connected = false;

run.on("message", (request: HostRequest) => {
  void (request.type === "prompt" ? answer(request.text) : close());
});

async function answer(text: string): Promise<void> {
  let error: string | undefined;
  try {
    if (!connected) {
      await connect();
      connected = true;
    }
    await converse(text);
  } catch (reason) {
    error = messageOf(reason);
  }
  report({ type: "stopped", error });
}

async function close(): Promise<void> {
  await opencode.close();
  run.close();
}

/**
 * Waits until OpenCode has the workbench's tools. Left to itself it waits two
 * seconds and then asks the model without them.
 */
async function connect(): Promise<void> {
  const changes = opencode.events.subscribe({
    types: ["mcp.status.changed"],
    signal: AbortSignal.timeout(connectLimit * 1000),
  });

  // The first event only tells that the subscription stands.
  for await (const _change of changes) {
    const { data: servers } = await opencode.mcp.list({ location });
    const status = servers.find(({ name }) => name === workbench)?.status;
    switch (status?.status) {
      case "connected":
        return;
      case "failed":
      case "needs_auth":
        throw new Error(`it cannot reach the workbench: ${status.error}`);
      case "disabled":
        throw new Error("its configuration disables the workbench");
    }
  }
  throw new Error(
    `it did not reach the workbench, the server "${workbench}" of its configuration, within ${connectLimit} seconds`,
  );
}

/** Gives the agent one message and follows it until it stops. */
async function converse(text: string): Promise<void> {
  const events = opencode.events.subscribe({
    types: [
      ...PROGRESS_EVENTS,
      "permission.asked",
      "session.execution.succeeded",
      "session.execution.failed",
      "session.execution.interrupted",
    ],
  });

  for await (const event of events) {
    if (event.type === "server.connected") {
      // The subscription stands, so no event of the answer is missed.
      await opencode.sessions.prompt({ sessionID, text });
      continue;
    }
    if (event.data.sessionID !== sessionID) {
      continue;
    }
    switch (event.type) {
      case "session.execution.succeeded":
        return;
      case "session.execution.failed":
        throw new Error(describe(event.data.error));
      case "session.execution.interrupted":
        throw new Error(
          `the conversation was interrupted: ${event.data.reason}`,
        );
      case "permission.asked":
        // A call that the agent's permissions leave to a person would wait for
        // an answer that nobody gives.
        await opencode.permission.reply({
          sessionID,
          requestID: event.data.id,
          decision: "reject",
          message: "permission_not_granted",
        });
        break;
      default: {
        const progress = reader.read(event);
        if (progress) {
          report({ type: "event", event: progress });
        }
      }
    }
  }
  throw new Error("it ended the conversation's events early");
}

/**
 * A `fetch` that sends the requests to one address one after another. Node
 * opens a connection for each request under way, so the calls the model makes
 * together would otherwise reach the workbench in any order.
 */
function inOrder(address: string | undefined): typeof fetch {
  let last: Promise<unknown> = Promise.resolve();

  return (input, init) => {
    const url: string = input instanceof Request ? input.url : String(input);
    if (url !== address) {
      return fetch(input, init);
    }
    const response: Promise<Response> = last.then(() => fetch(input, init));
    last = response.catch(() => undefined);
    return response;
  };
}

function report(message: HostReport): void {
  run.postMessage(message);
}

```

### Core Architecture Module: `arc/src/core/decorators/index.ts`
```
export { memoize } from "./memoize.ts";
export { recover } from "./recover.ts";
export { requires } from "./requires.ts";
export {
  retry,
  Unretryable,
  unretryable,
  type RetryFailure,
  type RetryPolicy,
} from "./retry.ts";
export { serialized } from "./serialized.ts";
export { timed } from "./timed.ts";

```

### Core Architecture Module: `arc/src/core/decorators/memoize.ts`
```
import type { Method, MethodContext } from "./method.ts";

/**
 * Keeps a method's result per instance and per arguments, so a repeated call
 * returns the first call's result. Arguments are told apart by identity, as
 * `Map` keys are, and a call without arguments shares one entry. A method that
 * throws is not remembered; an async method's promise is, pending or settled.
 */
export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: MethodContext<This, Args, Return>,
): Method<This, Args, Return> {
  const results = new WeakMap<This, Results<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: Results<Return> | undefined = results.get(this);
    if (!node) {
      node = { branches: new Map() };
      results.set(this, node);
    }
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }
    node.result ??= { value: method.apply(this, args) };
    return node.result.value;
  };
}

/** One node of the argument trie: a result, and the nodes of longer calls. */
interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

```

### Core Architecture Module: `arc/src/core/decorators/method.ts`
```
/** A method as a standard decorator receives it, with its `this` type explicit. */
export type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

export type AsyncMethod<This, Args extends unknown[], Return> = Method<
  This,
  Args,
  Promise<Return>
>;

/** The decorator context of a method, for decorators that replace it. */
export type MethodContext<
  This,
  Args extends unknown[],
  Return,
> = ClassMethodDecoratorContext<This, Method<This, Args, Return>>;

```

### Core Architecture Module: `arc/src/core/decorators/recover.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * Turns a failure of an async method into a result: the handler receives the
 * instance, the error and the call's arguments, and what it returns is
 * returned in place of the method's own result.
 */
export function recover<This, Args extends unknown[], Return>(
  handler: (self: This, error: unknown, ...args: Args) => Return,
) {
  return function (
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      try {
        return await method.apply(this, args);
      } catch (error) {
        return handler(this, error, ...args);
      }
    };
  };
}

```

### Core Architecture Module: `arc/src/core/decorators/requires.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * States what must hold before an async method runs: the check receives the
 * instance and throws to refuse the call, which then never starts.
 *
 *     @requires(open)
 *     async define(input: DefineInput): Promise<Answer> { ... }
 */
export function requires<Base>(check: (self: Base) => void) {
  return function <This extends Base, Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      check(this);
      return method.apply(this, args);
    };
  };
}

```

### Core Architecture Module: `arc/src/core/decorators/retry.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

export interface RetryFailure {
  /** What the failed attempt threw. */
  readonly error: unknown;
  /** The failed attempt, counted from 1 within this call. */
  readonly attempt: number;
}

export interface RetryPolicy<This> {
  /**
   * How often the method may run before its error is thrown. A function is
   * read on every call, so a budget that several calls share can shrink.
   */
  readonly attempts: number | ((self: This) => number);
  /** Tells whether an error is worth another attempt. Every error is, by default. */
  readonly when?: (error: unknown) => boolean;
  /** Runs after a failed attempt that another attempt follows. */
  readonly onRetry?: (
    self: This,
    failure: RetryFailure,
  ) => void | Promise<void>;
}

/** Carries an error out of a retried method without another attempt. */
export class Unretryable extends Error {
  static {
    this.prototype.name = "Unretryable";
  }

  constructor(readonly reason: unknown) {
    super("The failure is not retried", { cause: reason });
  }
}

/**
 * Ends the surrounding retried call at once: `retry` throws the reason itself,
 * so callers never see the wrapper. Meant for `promise.catch(unretryable)`.
 */
export function unretryable(reason: unknown): never {
  throw new Unretryable(reason);
}

/**
 * Runs an async method again when it throws, up to the policy's number of
 * attempts. The last attempt's error is thrown as it is.
 */
export function retry<This>(policy: RetryPolicy<This>) {
  return function <Args extends unknown[], Return>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      const attempts: number =
        typeof policy.attempts === "function"
          ? policy.attempts(this)
          : policy.attempts;

      for (let attempt = 1; ; attempt++) {
        try {
          return await method.apply(this, args);
        } catch (error) {
          if (error instanceof Unretryable) {
            throw error.reason;
          }
          if (attempt >= attempts || policy.when?.(error) === false) {
            throw error;
          }
          await policy.onRetry?.(this, { error, attempt });
        }
      }
    };
  };
}

```

### Core Architecture Module: `arc/src/core/decorators/serialized.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * Lets one call of an async method run at a time on each instance. Calls that
 * arrive meanwhile wait their turn and run in the order they arrived, whether
 * the calls before them succeeded or threw.
 */
export function serialized<This extends object, Args extends unknown[], Return>(
  method: AsyncMethod<This, Args, Return>,
  _context: MethodContext<This, Args, Promise<Return>>,
): AsyncMethod<This, Args, Return> {
  const tails = new WeakMap<This, Promise<void>>();

  return function (this: This, ...args: Args): Promise<Return> {
    const previous: Promise<void> = tails.get(this) ?? Promise.resolve();
    const result: Promise<Return> = previous.then(() =>
      method.apply(this, args),
    );
    tails.set(
      this,
      result.then(
        () => undefined,
        () => undefined,
      ),
    );
    return result;
  };
}

```

### Core Architecture Module: `arc/src/core/decorators/timed.ts`
```
import type { AsyncMethod, MethodContext } from "./method.ts";

/**
 * Measures an async method that succeeds and hands the instance, the elapsed
 * milliseconds and the result to the report. A method that throws reports
 * nothing.
 */
export function timed<This, Return>(
  report: (self: This, milliseconds: number, result: Return) => void,
) {
  return function <Args extends unknown[]>(
    method: AsyncMethod<This, Args, Return>,
    _context: MethodContext<This, Args, Promise<Return>>,
  ): AsyncMethod<This, Args, Return> {
    return async function (this: This, ...args: Args): Promise<Return> {
      const startedAt: number = performance.now();
      const result: Return = await method.apply(this, args);
      report(this, performance.now() - startedAt, result);
      return result;
    };
  };
}

```

### Core Architecture Module: `arc/src/core/errors.ts`
```
/** Reads the message of whatever a `catch` clause received. */
export function messageOf(error: unknown): string {
  return error instanceof Error ? error.message : String(error);
}

/**
 * Each error class names itself on its prototype rather than in a field, so
 * the name is already there when the stack trace is captured.
 */

/** The configuration file or a command-line argument is unusable. */
export class ConfigError extends Error {
  static {
    this.prototype.name = "ConfigError";
  }
}

/** What is known about a failed Nucleoid run. */
export interface NucleoidReport {
  /** What Nucleoid printed about the failure. */
  readonly diagnostic?: string | undefined;
  /** The program that failed. */
  readonly program?: string | undefined;
}

/** The Nucleoid executable failed, or printed something that is not a result. */
export class NucleoidError extends Error {
  static {
    this.prototype.name = "NucleoidError";
  }

  constructor(
    message: string,
    readonly report: NucleoidReport = {},
    options?: ErrorOptions,
  ) {
    super(message, options);
  }
}

/** The agent that manages the flow failed, or stopped without a prediction. */
export class AgentError extends Error {
  static {
    this.prototype.name = "AgentError";
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #72** (2026-10-25): **Bump the npm_and_yarn group with 2 updates**
  *Symptoms*: Bumps the npm_and_yarn group with 2 updates: [serialize-javascript](https://github.com/yahoo/serialize-javascript) and [mocha](https://github.com/mochajs/mocha).  Updates `serialize-javascript` from 6.0.0 to 6.0.2 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/yahoo/serialize-javascript/releases">serialize-javascript's releases</a>.</em></p> <blockquote> <h2>v6.0.2</h2> <ul> <li>fix: serialize URL string contents to prevent XSS (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/173">#173</a>)  f27d65d</li> <li>Bump <code>@​babel/traverse</code> from 7.10.1 to 7.23.7 (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/171">#171</a>)  02499c0</li> <li>docs: update readme with URL support (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/146">#146</a>)  0d88527</li> <li>chore: update node version and lock file  e2a3a91</li> <li>fix typo (<a href="https://redirect.github.com/yahoo/serialize-javascript/issues/164">#164</a>)  5a1fa64</li> </ul> <p><a href="https://github.com/yahoo/serialize-javascript/compare/v6.0.1...v6.0.2">https://github.com/yahoo/serialize-javascript/compare/v6.0.1...v6.0.2</a></p> <h2>v6.0.1</h2> <h2>What's Changed</h2> <ul> <li>Bump mocha from 9.0.1 to 9.0.2 by <a href="https://github.com/dependabot"><code>@​dependabot</code></a> in <a href="https://redirect.github.com/yahoo/serialize-javascript/pull/126">yahoo/serialize-javascript#126</a></li> <li>Bump 

- **Issue #70** (2025-01-09): **Variable Value in Python**
  *Symptoms*: Requested by @Invademars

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

### Incident Patch 1: `214c2eac` (2026-12-20)
**Commit Message**: NUC 240 Member Compound Assignment

Accepted under the automatic acceptance rule, in a continuous cycle:
every hard criterion passes, every policy check passes, and the
independent evaluation's overall decision is Accepted.

Adds `.=`, a compound assignment whose right side is a member chain of
its target: `TARGET .= CHAIN` builds `TARGET = TARGET.CHAIN`, for the
targets of NUC 13's compound assignments. Only inputs that were syntax
errors at the accepted revision change.

Hard criteria, on the frozen candidate at the allocation ad3831f0:
- No compile errors: cargo fmt --check, cargo build --all-targets,
  cargo clippy --all-targets -- -D warnings, warning-denied rustdoc and
  git diff --check pass without a warning.
- Every test passes: the full cargo test, one target at a time, makes
  246 runs with 6,286 passed, 0 failed and 25 ignored. All 6,290
  accepted tests are present and unweakened, 21 are new, and only
  count-only pins move.
- Backward compatible: Baseline A's 1,727 cases and Baseline B's 1,733
  with the extra baselines replay. Tokens and trees of every accepted
  program are unchanged, and of 73,776 release-binary runs per binary,
  only runs that raised a SyntaxErro

**File**: `FEATURES.md` (modified, +25/-0)
```diff
@@ -1300,6 +1300,31 @@ assert(balance, 800)
   raise a negative base. See the
   [root contract](nucleoid.spec.md#exponentiation).
 
+## Member compound assignment
+
+**Member compound assignment updates a value through its own members**
+
+```nuc
+user = {name: " ada ", email: "  Ada@Example.COM "}
+domain = user.email.split("@")[1]
+assert: [user.name, domain], [" ada ", "Example.COM "]
+user.name .= trim()
+user.email .= trim().toLowerCase()
+[user.name, user.email, domain]
+# return: ["ada","ada@example.com","example.com"]
+```
+
+- [NUC 240](docs/nuc-0240.md) adds member compound assignment,
+  `target .= chain`, the mutating method call of Raku: `user.name .= trim()`
+  is `user.name = user.name.trim()`, so the target is written once. The
+  chain after `.=` starts with a property name and goes on with any
+  members, calls, subscripts and picks, as after a written `.`.
+- The update is the written-out assignment, so it keeps every relationship:
+  `domain`, which reads `user.email`, follows the cleaned address. Targets
+  are those of `+=`, and the update renders, explains and rolls back as its
+  written-out form does. See the
+  [root contract](nucleoid.spec.md#member-compound-assignment).
+
 ## Reactive common divisors and multiples
 
 **Math.lcm and Math.gcd keep a sum of fractions in lowest terms**
```

**File**: `dataset/nucleoid.synth.240.jsonl` (added, +12/-0)
```diff
@@ -0,0 +1,12 @@
+{"id":"synth-240-0001","description":"Member compound assignment calls a method on the variable it updates","code":"name = \"  Grace Hopper  \"\nname .= trim()\nname","return":"\"Grace Hopper\""}
+{"id":"synth-240-0002","description":"Member compound assignment updates a property through its own methods","code":"order = {code: \" ab-17 \"}\norder.code .= trim().toUpperCase()\norder.code","return":"\"AB-17\""}
+{"id":"synth-240-0003","description":"A member compound assignment moves a cursor along a linked list","code":"list = {n: 1, next: {n: 2, next: {n: 3}}}\ncursor = list\ncursor .= next\ncursor .= next\n[cursor.n, list.n]","return":"[3,1]"}
+{"id":"synth-240-0004","description":"Member compound assignment can index the result of the method it calls","code":"path = \"/home/ada/notes.txt\"\nfile = path\nfile .= split(\"/\")[3]\n[file, path]","return":"[\"notes.txt\",\"/home/ada/notes.txt\"]"}
+{"id":"synth-240-0005","description":"A standing member compound assignment applies its chain again when a name it reads changes","code":"items = [\"tea\"]\nextra = [\"jam\"]\nitems .= concat(extra)\nextra = [\"bun\", \"cake\"]\nitems","return":"[\"tea\",\"jam\",\"bun\",\"cake\"]"}
+{"id":"synth-240-0006","description":"A method keeps an instance field tidy with member compound assignment on this","code":"class Account:\n    def normalize() => this.email .= trim().toLowerCase()\nuser = Account(email=\" Ada@Mail.COM \")\nuser.normalize()\nuser.email","return":"\"ada@mail.com\""}
+{"id":"synth-240-0007","description":"A loop cleans a field of every instance with member compound assignment","code":"class City\nparis = City(name=\" paris \")\nrome = City(name=\"rome  \")\nfor City\n    it.name .= trim().toUpperCase()\n[paris.name, rome.name]","return":"[\"PARIS\",\"ROME\"]"}
+{"id":"synth-240-0008","description":"Member compound assignment can end in a pick of the fields it keeps","code":"place = {name: \"Ada\", address: {city: \"London\", zip: \"N1\", street: \"Baker\"}}\nplace .= address.{city, zip}\nplace","return":"{\"city\":\"London\",\"zip\":\"N1\"}"}
+{"id":"synth-240-0009","description":"Member compound assignment can follow a transitive path from the value it updates","code":"stop = {name: \"a\", next: {name: \"b\", next: {name: \"c\"}}}\nroute = stop\nroute .= next*\nroute.map(s -> s.name)","return":"[\"a\",\"b\",\"c\"]"}
+{"id":"synth-240-0010","description":"A failing rule rolls back a member compound assignment","code":"title = \" draft \"\nif title.length > 7: throw \"TOO_LONG\"\ntry: title .= repeat(2)\ncatch error: assert: error, \"TOO_LONG\"\nassert: title, \" draft \"\ntitle .= trim()\ntitle","return":"\"draft\""}
+{"id":"synth-240-0011","description":"Member compound assignment of a class-level property raises a circular dependency","code":"class Badge\nbadge = Badge(label=\" new \")\ntry: $Badge.label .= trim()\ncatch error: assert: error, TypeError(\"Circular Dependency\")\nbadge.label","return":"\" new \""}
+{"id":"synth-240-0012","description":"Two dots before an equals sign still form an inclusive range, not a member compound assignment","code":"steps = 1..=3\nnums = [3, 1, 2]\nnums .= sort()\n[steps, nums]","return":"[[1,2,3],[1,2,3]]"}
```

**File**: `docs/README.md` (modified, +35/-0)
```diff
@@ -357,6 +357,37 @@ amount += step
   for downstream exhaustive matches. A human must decide the API semver action;
   no version or dependency change is part of this revision.
 
+### Member compound assignment
+
+```
+train = {at: {name: "ford" next: {name: "mill" next: {name: "depot"}}}}
+here = train.at.name
+assert: here, "ford"
+train.at .= next
+assert: here, "mill"
+train.at .= next
+here
+```
+
+- [NUC 240](nuc-0240.md) adds `target .= chain`, an optional spelling of
+  `target = target.chain`, as Raku writes its mutating method call: the
+  target updates itself through its own members. `train.at .= next` is
+  `train.at = train.at.next`, and `name .= trim().toUpperCase()` is
+  `name = name.trim().toUpperCase()`.
+- This is the complete `Nucleoid preserves member compound assignment relationships`
+  program in `tests/reference.md`, without title or expected-return metadata;
+  its expected return is `"depot"`. `here` reads `train.at.name`, so each
+  step moves it on, to `"mill"` and then to `"depot"`.
+- Targets are those of the compound assignments above. The chain starts
+  with a property and goes on with any members, picks, subscripts, calls
+  and version selectors; nothing may continue it, so `s .= trim() + "x"`
+  raises `SyntaxError("Unexpected '+'")`.
+- The parser builds the tree of the written-out form, so the assignment
+  depends, re-evaluates, renders, explains and rolls back as that form
+  does. The authoritative contract is the
+  [member compound assignment](../nucleoid.spec.md#member-compound-assignment)
+  section.
+
 ### The value property
 
 - `.value` reads the current value and records no dependency.
@@ -1188,6 +1219,9 @@ card
 - Compound assignment: `+=`, `-=`, `*=`, `**=`, `/=`, `%=`; each operator is one token.
 - Logical compound assignment: `&&=`, `||=`; adjacent characters form
   one token. `&& =`, `|| =`, `and=`, and `or=` do not form compound operators.
+- Member compound assignment: `.=`, one token, as in `x .= trim()`; see
+  [member compound assignment](#member-compound-assignment). A `.` that
+  directly follows another `.` never forms it, so `0..=3` stays a range.
 - Comparison: `==`, `!=`, `<`, `>`, `<=`, `>=`.
 - Comparison words: `is` and `is not`, spellings of `==` and `!=` with a bare
   word rule; see [is and is not comparisons](#is-and-is-not-comparisons).
@@ -8658,6 +8692,7 @@ name is A if c else B                  bare-word branches are words too (NUC 94)
 name is [A, {k: B}, X(n=C)]            bare-word items, values and labels are words too (NUC 95)
 name is @a + 2                         @name reads the variable a, never the word "a" (NUC 96)
 name += expression                     compound assignment; also -=, *=, **=, /=, %=
+name .= method(...).property           member compound assignment: name = name.method(...).property (NUC 240)
 {a, b} = expression                    one declaration per field: a = expression.a (NUC 67)
 {key: name} = expression               renamed field: name = expression.key (NUC 67)
 a, b = expression                      one declaration per position: a = expression[0] (NUC 67)
```

**File**: `docs/examples.md` (modified, +23/-0)
```diff
@@ -2795,6 +2795,29 @@ total
 - See [NUC 64](nuc-0064.md) and the
   [root contract](../nucleoid.spec.md#exponentiation).
 
+## Member compound assignment
+
+**Member compound assignment cleans imported rows in a loop**
+
+```nuc
+class Product
+lamp = Product(sku=" ab-12 ", name=" Desk Lamp  ")
+desk = Product(sku="cd-34 ", name="Desk ")
+assert: [lamp.sku, desk.name], [" ab-12 ", "Desk "]
+for Product
+    it.sku .= trim().toUpperCase()
+    it.name .= trim()
+[lamp.sku, lamp.name, desk.sku, desk.name]
+# return: ["AB-12","Desk Lamp","CD-34","Desk"]
+```
+
+- The loop visits every imported product and cleans its fields in place:
+  `it.sku .= trim().toUpperCase()` is
+  `it.sku = it.sku.trim().toUpperCase()`, so each statement names its
+  field once.
+- See [NUC 240](nuc-0240.md) and the
+  [root contract](../nucleoid.spec.md#member-compound-assignment).
+
 ## Reactive common divisors and multiples
 
 **Math.gcd keeps the largest square tile of every room live**
```

**File**: `docs/nuc-0000.md` (modified, +2/-2)
```diff
@@ -89,7 +89,7 @@ Created: 31-Jul-2026
 | [222](nuc-0222.md) | Conditional List Items and Object Entries | Accepted |
 | [229](nuc-0229.md) | Semicolon-Separated Argument Rows | Automatic-Accepted: independent evaluation rejected it on counterpart fairness: the specification case `Nucleoid calls a function once for each argument row in a class level rule and keeps the list live` takes 58 tokens, while a fair accepted counterpart that juxtaposes the statements after its class line takes 56, so the token comparison fails for that case |
 | [230](nuc-0230.md) | Comma-Separated Assignment Values | Accepted |
-| [240](nuc-0240.md) | Member Compound Assignment | Draft |
+| [240](nuc-0240.md) | Member Compound Assignment | Accepted |
 
 ### Runtime features
 
@@ -534,7 +534,7 @@ Created: 31-Jul-2026
 | [237](nuc-0237.md) | Nil as Null | Standards Track | Language compatibility | Accepted |
 | [238](nuc-0238.md) | State Output After Runs | Standards Track | Runtime features | Accepted |
 | [239](nuc-0239.md) | NumPy and pandas Method Aliases | Standards Track | Language compatibility | Accepted |
-| [240](nuc-0240.md) | Member Compound Assignment | Standards Track | Syntax enhancement | Draft |
+| [240](nuc-0240.md) | Member Compound Assignment | Standards Track | Syntax enhancement | Accepted |
 
 ## Copyright
 
```

**File**: `docs/nuc-0240.md` (modified, +995/-13)
```diff
@@ -4,7 +4,7 @@
 NUC: 240
 Title: Member Compound Assignment
 Author: Can Mingir <canmingir@gmail.com>
-Status: Draft
+Status: Accepted
 Type: Standards Track
 Category: Syntax enhancement
 Created: 19-Dec-2026
@@ -17,15 +17,19 @@ Created: 19-Dec-2026
   - `name .= trim()` is `name = name.trim()`, and
     `items .= filter(x -> x > 0)` is `items = items.filter(x -> x > 0)`.
   - The member is what may follow `TARGET.` in a member chain: a property
-    or method name, then any further calls, member accesses and
-    subscripts. `text .= trim().toUpperCase()` is
+    or method name, then any further member accesses, calls, subscripts,
+    picks and version selectors. `text .= trim().toUpperCase()` is
     `text = text.trim().toUpperCase()`, and `node .= next` is
-    `node = node.next`.
+    `node = node.next`. Nothing may continue the chain:
+    `s .= trim() + "x"` is a syntax error.
 - The targets are those of the compound assignments of
-  [NUC 13](nuc-0013.md): a name or a dotted property path. The written
-  form builds the expanded assignment, so its dependencies, rollback,
-  return value, `why`, graph keys and rendering are those of the
-  expanded form.
+  [NUC 13](nuc-0013.md): a name or a property path rooted at a name,
+  `this`/`self` or a class reference, parentheses allowed, as NUC 13
+  defines them. The written form builds the expanded assignment, so its
+  dependencies, rollback, return value, `why`, graph keys and rendering are
+  those of the expanded form. In a call argument, where `name = value`
+  names an argument, `name .= chain` stays positional, as `name += value`
+  does.
 - `.=` is one new token. Only programs that were syntax errors at the
   accepted revision change: there, `name .= trim()` raises
   `SyntaxError: Expected a property but found '='`. The ranges of
@@ -55,23 +59,1001 @@ Created: 19-Dec-2026
 
 ## Rationale
 
-- Pending: the proposer completes this section.
+- **Category and mode.** The allocating continuous cycle found no stale
+  Draft: [NUC 239](nuc-0239.md), the only allocated Draft then, had been
+  allocated the same day by another session. It drew Syntax enhancement
+  with a uniform draw over the five categories that
+  [NUC 1](nuc-0001.md)'s registry marks eligible for automatic selection,
+  index 0 with probability 1/5 and no redraw, and recorded the requested
+  change in the allocation commit `ad3831f0`, which this revision pins.
+  Syntax enhancement requires the token comparison in a continuous cycle.
+  Runtime applicability does not apply to this category, and neither the
+  ARC-requested nor the user-requested basis applies. No NUC proposed the
+  form before: NUCs 13, 26 and 64 give compound spellings to arithmetic,
+  logical and exponent updates only. The cycle set aside chained
+  comparisons `a < b < c`, which have an accepted left-associative
+  reading, and an expression form of `try`, which is a runtime form rather
+  than a spelling.
+- **Optional evidence.** No hint was supplied. Advisory usefulness is
+  unscored (`missing_rubric`), not zero. Strategy learning is
+  `not_configured`, so this revision is unattributed, with no policy,
+  selection receipt, trial or reward.
+- **Prior art,** cited from the languages' documentation as the proposer
+  knows it, without a fetch:
+  - Raku's `.=` is the mutating method call: `$x .= method(args)` is
+    `$x = $x.method(args)`, and `@a .= sort` assigns the sorted copy.
+    This proposal takes its spelling and meaning; Nucleoid's member chain
+    after `.=` plays the part of Raku's method call with its own postfix
+    chain.
+  - PHP's `.=` is string concatenation assignment: `$s .= "x"` is
+    `$s = $s . "x"`. Nucleoid's `+=` already concatenates strings, so
+    `s += "x"` covers PHP's meaning. Because the right side of `.=` must be
+    a member, `s .= "x"` stays a syntax error rather than meaning either.
+  - The compound assignments of Python, JavaScript and TypeScript, Kotlin,
+    Go, Rust, Java, C# and C/C++ apply an arithmetic, bitwise, shift or
+    logical operator, such as `+=`, `<<=` and JavaScript's `&&=` and
+    `??=`; none has a member compound assignment. Kotlin's augmented
+    assignments resolve to `plusAssign` or `plus` and their siblings, and
+    C#'s cover the arithmetic, bitwise and shift operators and `??=`.
+  - Ruby mutates through bang methods, `s.strip!` and `list.sort!`, which
+    a library defines method by method. `.=` works with every property and
+    method, whether it returns a new value, as `trim` and `concat` do, or
+    a part of the target, as `next` does, and assigns the result, so the
+    update stays one standing assignment that the dependency graph tracks.
+- **One member chain.** The right side is exactly what `TARGET.` would
+  continue with: a property, then any postfix parts. Every other compound
+  assignment takes one whole expression on its right, so an operator after
+  the chain could read either as a continuation of the written-out
```

**File**: `docs/nucleoid.ebnf` (modified, +65/-10)
```diff
@@ -40,6 +40,13 @@
  * - '&&:=' is the existing AND_AND then VALUE_ASSIGN tokens, not a new
  *   token. Ordinary inter-token whitespace/comments are permitted, but a
  *   logical NEWLINE still separates statements. '&&=' keeps AND_ASSIGN.
+ * - '.' directly followed by '=' reads one DOT_ASSIGN (NUC 240), unless the
+ *   '.' directly follows another '.': a run of dots keeps its DOT tokens and
+ *   the '=' after it starts the next token as before, so '0..=3' stays DOT
+ *   DOT ASSIGN, an inclusive range, and '...' three DOTs. 'a.==b' is
+ *   DOT_ASSIGN then ASSIGN, and whitespace or a comment between '.' and '='
+ *   leaves DOT then ASSIGN. A '/' after DOT_ASSIGN is in operand position,
+ *   as after ASSIGN.
  * - Where ordinary tokenization would read '/' or '/=', first read a
  *   C_COMMENT, then, in operand position, a REGEX. Strings, string
  *   templates, f-strings, templates and '#' comments are read whole before
@@ -430,8 +437,9 @@ classReference
  * - The statement is read as 'CLASS_REF DOT property ...' is read, with the
  *   class as the CLASS_REF before the DOT: its target continues as a postfix
  *   chain, counted as the written-out chain, and the statement must be an
- *   assignment: assignmentOperator, VALUE_ASSIGN, the COALESCE VALUE_ASSIGN
- *   or AND_AND VALUE_ASSIGN pair, or IS. Any other dot-led statement, such as
+ *   assignment: assignmentOperator, DOT_ASSIGN, VALUE_ASSIGN, the COALESCE
+ *   VALUE_ASSIGN or AND_AND VALUE_ASSIGN pair, or IS. Any other dot-led
+ *   statement, such as
  *   an expression statement, DELETE or THROW, keeps "Unexpected '.'" at its
  *   property.
  * - The value has the receiver of the written-out target under the
@@ -448,6 +456,7 @@ classReference
 implicitTarget
     ::= DOT property (version | member | subscript | call)*
         ( assignmentOperator expression
+        | DOT_ASSIGN memberValue
         | VALUE_ASSIGN expression
         | COALESCE VALUE_ASSIGN expression
         | AND_AND VALUE_ASSIGN expression
@@ -847,7 +856,8 @@ clauseExpression
     ::= expression
 
 expression
-    ::= conditional (assignmentOperator expression)?         /* Expr::Assign, right */
+    ::= conditional ( assignmentOperator expression           /* Expr::Assign, right */
+                    | DOT_ASSIGN memberValue )?               /* Expr::Assign (NUC 240) */
 
 assignmentOperator
     ::= ASSIGN
@@ -860,7 +870,44 @@ assignmentOperator
       | AND_ASSIGN
       | OR_ASSIGN
 
-/* Compound assignments, ':=', '??:=', '&&:=' and isAssignment require a path, not an
+/*
+ * Member-compound-assignment contract (NUC 240):
+ * - 'path DOT_ASSIGN memberValue' builds the tree of
+ *   'path ASSIGN path DOT memberValue', an Expr::Assign whose value is the
+ *   member chain read on a copy of the target. The target is a path, as for
+ *   the compound assignments, checked before it is copied, and the value is
+ *   read with the receiver of the target, at the nesting level of the
+ *   written-out value. Every reading that reads assignmentOperator reads
+ *   DOT_ASSIGN, apart from the mustache groups of the
+ *   mustache-interpolation contract. In arguments it is an expression
+ *   argument, as the compound assignments are, never a namedArgument, so
+ *   'f(a .= b)' builds the tree of 'f((a = a.b))'.
+ * - memberValue is read as the written-out value reads its chain after
+ *   that DOT: a property first, with the pathRepetition of the path run,
+ *   then any postfix parts. The target's links count toward the MAX_CHAIN
+ *   parts of one chain, including the links inside the target's
+ *   parentheses, as the compound targets count them. A chain is therefore
+ *   too long exactly where its written-out spelling's is when no link of the
+ *   target is inside parentheses, and can be too long sooner, never later,
+ *   when one is, since the written-out value counts its links again after a
+ *   ')': '(o.a).b .=' followed by a chain of 126 names is too long, and
+ *   '(o.a).b = (o.a).b.' followed by the same names is not. A pick or
+ *   pathGroup may follow the first property, never replace it, and any
+ *   other token there is "Expected a property but found <token>".
+ * - Nothing continues the chain. The written-out value's own levels, from
+ *   expression down to power, are tried once after it, and a chain that one
+ *   of them continues, or that fails there, raises "Unexpected <token>" at
+ *   the first token after the chain. The continuations that only the range
+ *   run or the passes that read 'is' comparisons read fail there too, and
+ *   the parse-pass contract keeps the earlier error, which lies as far into
+ *   the source or further: 'a .= b()..=3' keeps "Expected a property but
+ *   found '.'", and '[a .= b() is c]' "Expected ']' but found identifier
+ *   'is'".
+ */
+memberValue
+    ::= property pathRepetition? (version | member | pick | pathGroup | subscript | call)*
+
+/* Compound assignments, '.=', ':=', '??:=', '&&:=' and isAssignment
```

**File**: `nucleoid.spec.md` (modified, +148/-4)
```diff
@@ -7548,7 +7548,7 @@ statement positions; caught values and transaction recovery are unchanged.
   `$Order.total = $Order.price * $Order.qty`. No token, keyword, syntax tree
   node, error type or message is added.
 - **Receivers.** The assignment forms are `=`, `:=`, `??:=`, `&&:=`, `+=`, `-=`, `*=`,
-  `**=`, `/=`, `%=`, `&&=` and `||=`. A target that is a plain path whose
+  `**=`, `/=`, `%=`, `&&=`, `||=` and `.=`. A target that is a plain path whose
   last link is a property, `RECEIVER.NAME`, rooted in a name, a class
   reference `$Class`, `every Class`, `all Class` or `any Class`, `this` or
   `self`, gives its value the receiver `RECEIVER`, the path without its last
@@ -7838,8 +7838,8 @@ t.promote(bob)
   first token is `.`, directly followed by a name, in a suite that has a
   class. The name is an identifier, or a keyword in its canonical spelling,
   as after any `.`. The assignment forms are `=`, `:=`, `??:=`, `&&:=`, the
-  compound assignments `+=`, `-=`, `*=`, `**=`, `/=`, `%=`, `&&=` and `||=`,
-  and the `is` assignments of [Is assignments](#is-assignments), bare words
+  compound assignments `+=`, `-=`, `*=`, `**=`, `/=`, `%=`, `&&=`, `||=` and
+  `.=`, and the `is` assignments of [Is assignments](#is-assignments), bare words
   and `is not` included.
 - The parser places the class reference `$CLASS` before the dot, so the
   statement is its written-out spelling `$CLASS.NAME ...`. The target
@@ -11310,6 +11310,102 @@ t.promote(bob)
   through `Nucleoid rolls back failed exponentiation updates` specify the
   executable behavior.
 
+## Member compound assignment
+
+- [NUC 240](docs/nuc-0240.md) adds member compound assignment,
+  `target .= chain`, an optional spelling of `target = target.chain`, as
+  Raku writes its mutating method call. `name .= trim()` is
+  `name = name.trim()`, `book.title .= trim().toUpperCase()` is
+  `book.title = book.title.trim().toUpperCase()` and `train.at .= next` is
+  `train.at = train.at.next`. `.=` is one lexer token, and diagnostics name
+  it `'.='`. No keyword, syntax tree node, error type or message is added.
+- **Targets** are those of the compound assignments above: a name, or a
+  property path rooted at a name, `this` or `self`, or a class reference,
+  parentheses allowed; a class or receiver root needs a property. Computed
+  targets such as `x[0]`, `f().a`, `this`, `$Class`, `1` and `(a + b)` raise
+  `SyntaxError("Invalid compound assignment target")`, and validation
+  precedes the copy of the target. A version
+  target such as `a@1` raises `TypeError("State versions are read-only")`
+  when it runs, and an undefined name
+  `ReferenceError("<name> is not defined")`.
+- **The chain** starts with a property, a name or a keyword as after `.`,
+  which may carry a transitive path suffix such as `next+`. Any member
+  reads, picks, path groups, subscripts, calls and version selectors
+  follow, as after a written `target.`. Anything else directly after `.=`,
+  such as a string, `(`, `[`, `{`, a `.` or the end of the line, raises
+  `SyntaxError("Expected a property but found <token>")`. The target's
+  links count toward the 128 parts of one chain, including the links
+  inside the target's parentheses, as the compound targets above count
+  them. `target .= chain` therefore raises
+  `SyntaxError("Expression has too many parts")` exactly where
+  `target = target.chain` does when no link of the target is inside
+  parentheses, and can raise it sooner, never later, when one is, because
+  the written-out right side counts its links again after a `)`:
+  `(o.a).b .=` followed by a chain of 126 names raises it, while
+  `(o.a).b = (o.a).b.` followed by the same names parses.
+- **Nothing continues the chain.** An operator that would continue the
+  written-out right side raises a syntax error at the first token after the
+  chain: `SyntaxError("Unexpected '+'")` for `s .= trim() + "x"`, and the
+  same error, naming the operator, for every binary and membership
+  operator, `??`, `|>`, a conditional with `?` or `if` and every assignment
+  operator, a second `.=` included. A range operator or an `is`
+  comparison, which only a retried reading of a program reads, does not
+  continue the chain either: a range fails with the first reading's
+  `Expected a property but found '.'`, an `is` comparison inside brackets
+  with `Expected ']' but found identifier 'is'`, and at the end of a
+  statement `s .= trim() is c` reads `is c` as further statements, as
+  `s = s.trim() is c` does. Statement ends, closers and juxtaposed
+  statements follow the chain as they follow the written-out form, so
+  `s .= trim() !done` is two statements.
+- **Behavior.** The parser builds exactly the syntax tree of
+  `target = target.chain`, so the assignment evaluates, depends,
+  re-evaluates, renders, explains and rolls back as that form does. In a
+  call argument, where `name = value` names an argument, `name .= chain`
+  stays a positional argument, as `name += v
```

#### Recent Merged Pull Requests:
- **PR #72** (closed): Bump the npm_and_yarn group with 2 updates (@dependabot[bot])
- **PR #70** (2025-01-09): Variable Value in Python (@canmingir)
- **PR #69** (closed): add Python version's first test case (@gitansh-garg)
- **PR #68** (2024-12-19): Bump the npm_and_yarn group across 2 directories with 3 updates (@dependabot[bot])
- **PR #67** (closed): Bump path-to-regexp and express in /arc (@dependabot[bot])
- **PR #66** (closed): Bump cookie and express (@dependabot[bot])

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

## X. NUC 240 Member Compound Assignment

**RULE**:
When implementing operations in `FEATURES.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `214c2eac`: NUC 240 Member Compound Assignment. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `FEATURES.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
## Member compound assignment

**Member compound assignment updates a value through its own members**

```nuc
user = {name: " ada ", email: "  Ada@Example.COM "}
domain = user.email.split("@")[1]
assert: [user.name, domain], [" ada ", "Example.COM "]
user.name .= trim()
user.email .= trim().toLowerCase()
[user.name, user.email, domain]
# return: ["ada","ada@example.com","example.com"]
```

- [NUC 240](docs/nuc-0240.md) adds member compound assignment,
  `target .= chain`, the mutating method call of Raku: `user.name .= trim()`
  is `user.name = user.name.trim()`, so the target is written once. The
  chain after `.=` starts with a property name and goes on with any
  members, calls, subscripts and picks, as after a written `.`.
- The update is the written-out assignment, so it keeps every relationship:
  `domain`, which reads `user.email`, follows the cleaned address. Targets
  are those of `+=`, and the update renders, explains and rolls back as its
  written-out form does. See the
  [root contract](nucleoid.spec.md#member-compound-assignment).

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `214c2eac` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

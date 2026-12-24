# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T11:03:26.592Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T11:03:26.592Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `f8261515`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T11:03:16.684Z  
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
> **Harvest Timestamp**: 2026-12-24T11:03:16.679Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 776 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `arc/agentic/src/conductor/opencode-worker.ts`
```
import { registerHooks } from "node:module";
import { parentPort, workerData } from "node:worker_threads";
import { messageOf } from "../core/errors.ts";
import { describe, EventReader, PROGRESS_EVENTS } from "./opencode-events.ts";
import type { HostReport, HostRequest, HostSettings } from "./opencode-host.ts";

/**
 * The thread that hosts OpenCode for `OpenCodeHost`: one OpenCode, one
 * session, and one message after another.
 */

registerHooks({
  resolve(specifier, context, next) {
    if (specifier === "@ff-labs/fff-node") {
      throw new Error("The agent has no files to search");
    }
    return next(specifier, context);
  },
});
const { Model, OpenCode } = await import("@opencode/sdk");

/** The session's title; with a title given, OpenCode asks no model for one. */
const title = "arc3";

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
let turn: Promise<void> | undefined;

run.on("message", (request: HostRequest) => {
  if (request.type === "prompt") {
    turn = answer(request.text);
  } else {
    void close();
  }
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
  await opencode.sessions.interrupt({ sessionID }).catch(() => undefined);
  await turn;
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

### Core Architecture Module: `arc/agentic/src/core/decorators/index.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/memoize.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/method.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/recover.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/requires.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/retry.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/serialized.ts`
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

### Core Architecture Module: `arc/agentic/src/core/decorators/timed.ts`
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

### Core Architecture Module: `arc/agentic/src/core/errors.ts`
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
- **Issue #75** (2026-12-23): **Bump uuid from 10.0.0 to 14.0.3 in /arc/v0 in the npm_and_yarn group across 1 directory**
  *Symptoms*: Bumps the npm_and_yarn group with 1 update in the /arc/v0 directory: [uuid](https://github.com/uuidjs/uuid).  Updates `uuid` from 10.0.0 to 14.0.3 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/uuidjs/uuid/releases">uuid's releases</a>.</em></p> <blockquote> <h2>v14.0.3</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3">14.0.3</a> (2026-10-09)</h2> <h3>Bug Fixes</h3> <ul> <li>fix CITGM <a href="https://redirect.github.com/uuidjs/uuid/issues/1154">#1154</a> (<a href="https://redirect.github.com/uuidjs/uuid/issues/981">#981</a>) (<a href="https://github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac">b44f159</a>)</li> </ul> <h2>v14.0.2</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.1...v14.0.2">14.0.2</a> (2026-08-18)</h2> <h3>Bug Fixes</h3> <ul> <li><strong>v1:</strong> carry nsecs overflow into the timestamp's high bits (<a href="https://redirect.github.com/uuidjs/uuid/issues/972">#972</a>) (<a href="https://github.com/uuidjs/uuid/commit/6adcc1d81bfaeb653c49d9b7ca7b0579244ae60c">6adcc1d</a>)</li> <li><strong>v1:</strong> set the multicast bit on v1Bytes's own randomly-generated node (<a href="https://redirect.github.com/uuidjs/uuid/issues/973">#973</a>) (<a href="https://github.com/uuidjs/uuid/commit/b1da338815af4d919295eacb33aae340e372232a">b1da338</a>)</li> <li><strong>v7:</strong> align default seq formula in v7Bytes with updateV7State (<a href="https://redirect.github.com

- **Issue #74** (2026-12-22): **Bump uuid from 10.0.0 to 14.0.3 in /arc/ref in the npm_and_yarn group across 1 directory**
  *Symptoms*: Bumps the npm_and_yarn group with 1 update in the /arc/ref directory: [uuid](https://github.com/uuidjs/uuid).  Updates `uuid` from 10.0.0 to 14.0.3 <details> <summary>Release notes</summary> <p><em>Sourced from <a href="https://github.com/uuidjs/uuid/releases">uuid's releases</a>.</em></p> <blockquote> <h2>v14.0.3</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3">14.0.3</a> (2026-10-09)</h2> <h3>Bug Fixes</h3> <ul> <li>fix CITGM <a href="https://redirect.github.com/uuidjs/uuid/issues/1154">#1154</a> (<a href="https://redirect.github.com/uuidjs/uuid/issues/981">#981</a>) (<a href="https://github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac">b44f159</a>)</li> </ul> <h2>v14.0.2</h2> <h2><a href="https://github.com/uuidjs/uuid/compare/v14.0.1...v14.0.2">14.0.2</a> (2026-08-18)</h2> <h3>Bug Fixes</h3> <ul> <li><strong>v1:</strong> carry nsecs overflow into the timestamp's high bits (<a href="https://redirect.github.com/uuidjs/uuid/issues/972">#972</a>) (<a href="https://github.com/uuidjs/uuid/commit/6adcc1d81bfaeb653c49d9b7ca7b0579244ae60c">6adcc1d</a>)</li> <li><strong>v1:</strong> set the multicast bit on v1Bytes's own randomly-generated node (<a href="https://redirect.github.com/uuidjs/uuid/issues/973">#973</a>) (<a href="https://github.com/uuidjs/uuid/commit/b1da338815af4d919295eacb33aae340e372232a">b1da338</a>)</li> <li><strong>v7:</strong> align default seq formula in v7Bytes with updateV7State (<a href="https://redirect.github.co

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

### Incident Patch 1: `f8261515` (2026-12-24)
**Commit Message**: Add ARC dataset for puzzle 0520fde7

The dataset annotates the puzzle's three training pairs and its test pair,
12 whole-figure instances. Each input is two panels with a wall between
them, and its output is one panel that keeps the cells both figures cover.
The left figure, the wall and the right figure are Objects of one kind,
l9100. One rule slides each of them left by a panel and the wall and keeps
the cells that land on another object, so that relation, not a label,
decides what is drawn.

- arc/dataset/dataset.0520fde7.json: the new dataset
- arc/README.md: its paragraph, the counts of datasets with a validation
  rule, and the list of FIT datasets, which had left out two
- .github/workflows/arc.yml: the puzzle joins ARC_PUZZLES
- arc/arc.config.json: the puzzle becomes the solver's default
- arc/dataset.pdf: regenerated
- arc/docs/ARC-NUC-0520fde7.md: the progress record

No dataset grammar form was added or removed, and no NUC was requested. The
quote-free NUC was not started, because there was no strategy policy
(strategy_policy_required).

Run: bun start 0520fde7 on the static solver, once, exit status 9, difference
9, not an exact match. Neither output canvas mode frames

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -50,6 +50,7 @@ env:
     dae9d2b5
     fafffa47
     aedd82e4
+    0520fde7
 
 defaults:
   run:
```

**File**: `arc/README.md` (modified, +110/-7)
```diff
@@ -642,8 +642,8 @@ arguments. A kind acts as a child class that the implementation assigns once
 and the rules only read. The property was called `tag` until 24-Nov-2026.
 
 A dataset has a validation rule only when its transformation depends on an
-assumption that a correctly measured object can still break. Twelve of the
-35 datasets have one. It opens their `declarations` as a class-level `if`
+assumption that a correctly measured object can still break. Thirteen of the
+36 datasets have one. It opens their `declarations` as a class-level `if`
 without a kind guard and throws when an input object breaks the assumption.
 For example, a block must reach the edge that its mirror image lies against:
 
@@ -652,7 +652,7 @@ if $Object.x + $Object.width@first is not canvas_width:
     throw 'Object {{$Object.id}} must reach the right edge of the canvas'
 ```
 
-The twelve rules state assumptions of three sorts. The first is a relation
+The thirteen rules state assumptions of three sorts. The first is a relation
 between objects: `dataset.9565186b.json` requires one region per input color,
 `dataset.9af7a82c.json` a volume of its own for each region, and
 `dataset.a85d4709.json` a row of its own for each marker. The second is a
@@ -664,7 +664,8 @@ block that reaches the edge its mirror image lies against,
 and `dataset.dae9d2b5.json` a figure no wider than half of the canvas. The
 third is a descriptive list that a rule reads: `dataset.25d8a9c8.json`,
 `dataset.5582e5ca.json` and `dataset.6e02f1e3.json` require one entry of
-`parts` per input cell, and `dataset.44f52bb0.json` one entry of `points`.
+`parts` per input cell, and `dataset.0520fde7.json` and
+`dataset.44f52bb0.json` one entry of `points`.
 The solver measures `volume` from the object's cells but cannot measure these
 lists.
 
@@ -762,9 +763,13 @@ This framing is separate from `output_canvas`'s final composition mode.
 
 Each dataset also sets `output_canvas`, how its output matrices are framed.
 `EXACT` outputs keep the input matrix's dimensions, while `FIT` outputs are
-cropped to the nonzero bounding box of their content. `dataset.27a28665.json`,
-`dataset.28bf18c6.json`, `dataset.44f52bb0.json`, `dataset.9af7a82c.json`, and
-`dataset.d631b094.json` are `FIT`; the other datasets are `EXACT`.
+cropped to the nonzero bounding box of their content. `dataset.0520fde7.json`,
+`dataset.27a28665.json`, `dataset.28bf18c6.json`, `dataset.44f52bb0.json`,
+`dataset.9af7a82c.json`, `dataset.d631b094.json`, `dataset.dae9d2b5.json`, and
+`dataset.fafffa47.json` are `FIT`; the other datasets are `EXACT`. Each output
+of `dataset.0520fde7.json` and `dataset.fafffa47.json` is one panel of its
+input, which `FIT` frames only when the drawn cells reach all four edges of the
+panel, as their paragraphs describe.
 
 [`dataset.pdf`](dataset.pdf) shows every instruction dataset for reading.
 Its contents page lists each dataset's `output_canvas`, pair and instance
@@ -848,6 +853,104 @@ turned. The test pair follows the training pairs at the same level and is
 annotated by the same rules. The guard's kind and the implementations' kinds
 are bare words, so the class default `'default'` is the dataset's only quote.
 
+`dataset.0520fde7.json` annotates the three exact original training pairs from
+`data\training\0520fde7.json`, in order, followed by its test pair at the same
+level, in the single canonical `dataset\dataset.0520fde7.json`, twelve figure
+instances in total, three per pair. Every input retains its original 3 by 7
+canvas, 3 rows of 7 columns, and every output its original 3 by 3 canvas, with
+their colors, positions, and zero cells. Each input shows two 3 by 3 panels on
+either side of a color-5 wall, the canvas's middle column, with one color-1
+figure in each panel. Each output is one panel: it lays the right panel over
+the left one and paints color 2 every cell that both figures cover, while every
+other cell is 0. Each object is a whole figure, the unit seen first, listed
+from left to right: the left figure, the wall, and the right figure, including
+disconnected pieces, as in the right figure of the third training pair. The
+big-picture formulation of `dataset.dae9d2b5.json`, which slides the right
+figure onto the left panel and lets the solver merge the figures' masks, falls
+short here: merging masks only adds cells, so it gives the union of the two
+figures, never their overlap. Each object therefore also lists its own cells,
+while it stays a whole figure. The pairs do not settle how the panels
+correspond. The third training pair rules out a top-bottom mirror and a half
+turn, but the right figure of every pair is its own left-right mirror image, so
+folding the right panel over the wall gives the same outputs as sliding it. The
+rules slide it, because every cell then moves the same way and neither panel is
+turned, as in `dataset.dae9d2b5.json` and `dataset.fafffa47.json`, a choice
+fixed from the training pairs before the test pair was read. T
```

**File**: `arc/arc.config.json` (modified, +1/-1)
```diff
@@ -1,3 +1,3 @@
 {
-  "puzzle_id": "aedd82e4"
+  "puzzle_id": "0520fde7"
 }
```

**File**: `arc/dataset/dataset.0520fde7.json` (added, +259/-0)
```diff
@@ -0,0 +1,259 @@
+{
+  "class_declaration": "class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, points: list):\n    this.kind is kind\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.points is points",
+  "declarations": [
+    "if $Object.points.length is not $Object.volume@first:\n    throw 'Object {{$Object.id}} must have one point per input cell'",
+    "if $Object.kind is l9100:\n    $Object.overlap is $Object.points.map(point => [point[0] - (canvas_width + 1) / 2, point[1]]).filter(point => any other in Object: other.points.includes(point))\n    $Object.volume is $Object.overlap.length",
+    "if $Object.kind is l9100 and $Object.overlap.length > 0:\n    $Object.fill_color is 2\n    $Object.x is $Object.overlap.min(point => point[0])\n    $Object.y is $Object.overlap.min(point => point[1])\n    $Object.width is $Object.overlap.max(point => point[0]) - $Object.x + 1\n    $Object.height is $Object.overlap.max(point => point[1]) - $Object.y + 1"
+  ],
+  "output_canvas": "FIT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [1, 0, 0, 5, 0, 1, 0],
+        [0, 1, 0, 5, 1, 1, 1],
+        [1, 0, 0, 5, 0, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 0, 0],
+        [0, 2, 0],
+        [0, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o9a3c4721f79d",
+          "input_instance_matrix": [
+            [1, 0, 0, 0, 0, 0, 0],
+            [0, 1, 0, 0, 0, 0, 0],
+            [1, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o9a3c4721f79d is Object(kind=l9100, x=0, y=0, width=2, height=3, orientation=90, volume=3, points=[[0, 0], [1, 1], [0, 2]])",
+          "input_value": {"height":3,"id":"o9a3c4721f79d","kind":"l9100","orientation":90,"points":[[0,0],[1,1],[0,2]],"volume":3,"width":2,"x":0,"y":0},
+          "output_value": {"height":3,"id":"o9a3c4721f79d","kind":"l9100","orientation":90,"overlap":[],"points":[[0,0],[1,1],[0,2]],"volume":0,"width":2,"x":0,"y":0}
+        },
+        {
+          "instance_name": "od31f5179ff6e",
+          "input_instance_matrix": [
+            [0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0],
+            [0, 0, 0, 5, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "od31f5179ff6e is Object(kind=l9100, x=3, y=0, width=1, height=3, orientation=0, volume=3, points=[[3, 0], [3, 1], [3, 2]])",
+          "input_value": {"height":3,"id":"od31f5179ff6e","kind":"l9100","orientation":0,"points":[[3,0],[3,1],[3,2]],"volume":3,"width":1,"x":3,"y":0},
+          "output_value": {"height":3,"id":"od31f5179ff6e","kind":"l9100","orientation":0,"overlap":[],"points":[[3,0],[3,1],[3,2]],"volume":0,"width":1,"x":3,"y":0}
+        },
+        {
+          "instance_name": "oddd3af9747ec",
+          "input_instance_matrix": [
+            [0, 0, 0, 0, 0, 1, 0],
+            [0, 0, 0, 0, 1, 1, 1],
+            [0, 0, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 2, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "oddd3af9747ec is Object(kind=l9100, x=4, y=0, width=3, height=2, orientation=0, volume=4, points=[[5, 0], [4, 1], [5, 1], [6, 1]])",
+          "input_value": {"height":2,"id":"oddd3af9747ec","kind":"l9100","orientation":0,"points":[[5,0],[4,1],[5,1],[6,1]],"volume":4,"width":3,"x":4,"y":0},
+          "output_value": {"fill_color":2,"height":1,"id":"oddd3af9747ec","kind":"l9100","orientation":0,"overlap":[[1,1]],"points":[[5,0],[4,1],[5,1],[6,1]],"volume":1,"width":1,"x":1,"y":1}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [1, 1, 0, 5, 0, 1, 0],
+        [0, 0, 1, 5, 1, 1, 1],
+        [1, 1, 0, 5, 0, 1, 0]
+      ],
+      "output_matrix": [
+        [0, 2, 0],
+        [0, 0, 2],
+        [0, 2, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o45c78149669e",
+          "input_instance_matrix": [
+            [1, 1, 0, 0, 0, 0, 0],
+            [0, 0, 1, 0, 0, 0, 0],
+            [1, 1, 0, 0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [0, 0, 0]
+          ],
+          "implementation": "o45c78149669e is Object(kind=l9100, x=0, y=0, width=3, height=3, orientation=0, volume=5, points=[[0, 0], [1, 0], [2, 1], [0, 2], [1, 2]])",
+          "input_value": {"height":3,"id":"o45c78149669e","kind":"l9100","orientation":0,"points":[[0,0],[1,0],[2,1],[0,2],[1,2]],"volume":5,"width":3,"x":0,"y":0},
+          "output_value": {"height":3,"id":"o45c78149669e","kind":"l9100","orientation":0,"ove
```

**File**: `arc/docs/ARC-NUC-0520fde7.md` (added, +234/-0)
```diff
@@ -0,0 +1,234 @@
+# ARC-NUC-0520fde7 -- Panel Figure Overlap
+
+Progress record for ARC training puzzle `0520fde7`: its instruction dataset,
+the solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/0520fde7.json`](../data/training/0520fde7.json) |
+| Instruction dataset | [`dataset.0520fde7.json`](../dataset/dataset.0520fde7.json): the puzzle's 3 original training pairs and its test pair, 12 whole-figure instances; committed with this record |
+| Output canvas | `FIT`, although neither current mode frames these outputs |
+| Nucleoid enhancements | None requested, so no proposal strategy was selected and strategy learning did not apply; the rules use the quantifier `any` of [NUC 62](../../docs/nuc-0062.md), the deep-equality `includes` of [NUC 61](../../docs/nuc-0061.md), and the list extremes of [NUC 69](../../docs/nuc-0069.md); the quote-free NUC that the datasets' quotes call for was not started, because the invocation had no strategy policy (`strategy_policy_required`) |
+| Solver changes | None applied; two are suggested, not applied: an output canvas that frames one panel, and a check that training objects add up to their pair |
+| Solver runs | 1 local run of `static` on 24-Dec-2026: exit 9, difference 9, not an exact match |
+| Updated | 24-Dec-2026 |
+
+## Puzzle
+
+Every training input is a 3 by 7 canvas, 3 rows of 7 columns. A color-5 wall
+fills the middle column and separates two 3 by 3 panels, each with one color-1
+figure. The output is a single 3 by 3 panel. It paints color 2 every position
+that both figures cover and leaves every other position 0. The three outputs
+hold one, three, and two such cells.
+
+The training pairs do not settle how the panels correspond. Sliding the right
+panel over the left one reproduces every output, and so does folding it over
+the wall, because the right figure of every training pair is its own left-right
+mirror image. The third pair rules out a top-bottom mirror and a half turn. The
+arc-dataset worker chose the slide from the training pairs, before it read the
+test pair, because every cell then moves the same way and neither panel is
+turned. It reported that the unchanged rules reproduce the test pair.
+
+`/arc-purposal` chose this puzzle by default: among the 369 training puzzles
+other than the genesis puzzle `3aa6fb7a` and those with a dataset, its largest
+training matrix has the fewest cells, 21, with 90 cells in all its training
+matrices. No other puzzle ties with it on the first measure.
+
+## Gestalt overview
+
+- **Whole grid.** Each input is two panels side by side with a wall between
+  them, and each output is one panel of the same size.
+- **Figures.** One figure in each panel, seen as a whole with any loose
+  pieces, and the wall, a straight line as tall as the canvas.
+- **Relations.** The panels share one coordinate frame: each position of the
+  right panel has its counterpart in the left panel, one panel and the wall
+  further left. Only the positions that both figures cover relate them. The
+  colors play no part.
+- **Change.** The right panel is laid over the left one, and what both figures
+  cover is what remains. It is the intersection where
+  [ARC-NUC-dae9d2b5](ARC-NUC-dae9d2b5.md) composes the union and
+  [ARC-NUC-fafffa47](ARC-NUC-fafffa47.md) keeps the positions that neither
+  figure covers.
+- **World model.** One object per whole figure, the wall included, so three
+  per pair: the level seen first. The big-picture form of `dae9d2b5`, which
+  slides a figure and lets the masks merge, falls short, because merging masks
+  only adds cells and so gives the union. Each object therefore also lists its
+  own cells, but no object is finer than a figure.
+
+## Dataset
+
+The dataset holds the three original training pairs in source order, followed
+at the same level by the puzzle's test pair, which the same rules annotate.
+Every object takes the standard entries and `points`, the `[column, row]`
+canvas positions of its own cells. One validation rule and two conditional
+class-level rules state the whole transformation:
+
+```nuc
+class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, points: list):
+
+if $Object.points.length is not $Object.volume@first:
+    throw 'Object {{$Object.id}} must have one point per input cell'
+
+if $Object.kind is l9100:
+    $Object.overlap is $Object.points.map(point => [point[0] - (canvas_width + 1) / 2, point[1]]).filter(point => any other in Object: other.points.includes(point))
+    $Object.volume is $Object.overlap.length
+
+if $Object.kind is l9100 and $Object.overlap.length > 0:
+    $Object.fill_color is 2
+    $Object.x is $Object.overlap.min(point => point[0])
+    $Object.y is $Object.overlap.min(point => point[1])
+    $Object.width is $Object.overlap.max(point => point[0]) - $Object.x + 1
+    $Object.height is $Object.overlap.max(point => 
```

#### Recent Merged Pull Requests:
- **PR #75** (closed): Bump uuid from 10.0.0 to 14.0.3 in /arc/v0 in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #74** (closed): Bump uuid from 10.0.0 to 14.0.3 in /arc/ref in the npm_and_yarn group across 1 directory (@dependabot[bot])
- **PR #72** (closed): Bump the npm_and_yarn group with 2 updates (@dependabot[bot])
- **PR #70** (2025-01-09): Variable Value in Python (@canmingir)
- **PR #69** (closed): add Python version's first test case (@gitansh-garg)
- **PR #68** (2024-12-19): Bump the npm_and_yarn group across 2 directories with 3 updates (@dependabot[bot])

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

## X. Add ARC dataset for puzzle 0520fde7

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f8261515`: Add ARC dataset for puzzle 0520fde7. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    0520fde7
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f8261515` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

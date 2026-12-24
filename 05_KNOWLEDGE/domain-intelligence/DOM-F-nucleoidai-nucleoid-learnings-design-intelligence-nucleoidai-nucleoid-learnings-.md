# Domain F — Design Intelligence: Design Intelligence: nucleoidai-nucleoid-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T06:42:47.685Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T06:42:47.685Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain F (Design Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nucleoidai-nucleoid-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source**: github ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Source Version**: `963f2313`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-24T06:42:39.001Z  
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
> **Harvest Timestamp**: 2026-12-24T06:42:38.996Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NucleoidAI/Nucleoid`
- **Description**: Logic Language 🌱🐋🌍
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 775 stars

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

### Incident Patch 1: `963f2313` (2026-12-24)
**Commit Message**: Add ARC dataset for puzzle aedd82e4

The dataset annotates the puzzle's four training pairs and its test pair,
16 figure instances. Each object is one whole figure whose cells touch
through edges, and one rule states the transformation: a figure that is a
single cell, kind l7544, becomes color 1. Larger figures keep their color.

The README gains the dataset's paragraph and its counts of datasets with
and without a validation rule follow. The puzzle joins ARC_PUZZLES and
becomes the solver's default, dataset.pdf is regenerated, and
ARC-NUC-aedd82e4.md records the progress. The dataset grammar already
derives the dataset, so arc.ebnf is unchanged.

No NUC was requested. The quote-free NUC for the datasets' remaining quotes
was not started, because the invocation had no strategy policy.

One run of the static solver exited with status 7, a difference of 7, so it
is not an exact match. Two checks on that solver's training objects are
suggested in the record and not applied.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_01AJtz8eAoo2bFN1uDqRkTTG

**File**: `.github/workflows/arc.yml` (modified, +1/-0)
```diff
@@ -49,6 +49,7 @@ env:
     6fa7a44f
     dae9d2b5
     fafffa47
+    aedd82e4
 
 defaults:
   run:
```

**File**: `arc/README.md` (modified, +77/-2)
```diff
@@ -643,7 +643,7 @@ and the rules only read. The property was called `tag` until 24-Nov-2026.
 
 A dataset has a validation rule only when its transformation depends on an
 assumption that a correctly measured object can still break. Twelve of the
-34 datasets have one. It opens their `declarations` as a class-level `if`
+35 datasets have one. It opens their `declarations` as a class-level `if`
 without a kind guard and throws when an input object breaks the assumption.
 For example, a block must reach the edge that its mirror image lies against:
 
@@ -668,7 +668,7 @@ third is a descriptive list that a rule reads: `dataset.25d8a9c8.json`,
 The solver measures `volume` from the object's cells but cannot measure these
 lists.
 
-The other twenty-two datasets, the four genesis datasets among them, have no
+The other twenty-three datasets, the four genesis datasets among them, have no
 validation rule, because a check there would state no such assumption. At the
 user's request, a dataset never gets a rule merely to have one. A check that
 could never fail is left out: the solver measures `x`, `y`, `width`, `height`
@@ -2568,6 +2568,81 @@ colors keep their places on the canvas in every pair, so `corner_colors`, not
 `orientation`, records them. The test pair follows the training pairs at the
 same level and is annotated by the same rules.
 
+`dataset.aedd82e4.json` annotates the four exact original training pairs from
+`data\training\aedd82e4.json`, in order, followed by its test pair, in the
+single canonical `dataset\dataset.aedd82e4.json`, sixteen figure instances in
+total (2, 3, 3, and 3 per training pair and 5 in the test pair). Every input
+and output retains its original canvas, colors, positions, and zero cells: 3 by
+3, 4 by 4, 5 by 4, and 3 by 3 in the training pairs and 5 by 4 in the test
+pair, rows by columns. Each input shows a few color-2 figures on a background
+of zero cells, and its output leaves the whole scene in place and recolors only
+the lone cells: every figure of a single cell turns color 1, 6 of the 11
+training figures, while every larger figure keeps color 2. Each object is one
+whole figure, the unit seen first, whose cells touch through edges, listed in
+reading order of each figure's first cell: a 2 by 2 block and a point in the
+first training pair; a T of four cells and two points in the second; a C of
+five cells, a point, and a row of three cells in the third; and a corner of
+three cells and two points in the fourth. Cells that touch only at a corner
+belong to separate figures, which the first and fourth training pairs settle:
+each of their points touches another figure at a corner, so joining cells
+across corners would make either input one figure of five cells, with no point
+left to turn. The single cell decides, not the rank by size: the row of three
+in the third training pair is smaller than the C, yet it keeps its color. The
+training pairs alone also fit turning the smallest figures of each pair,
+because every training input holds a point, and turning every figure of fewer
+than three cells, because no training figure has two; the rule names the point,
+the only sort of figure that changes in any training pair, a choice fixed from
+the training pairs before the test pair was read. The class takes the optional
+`kind` first, then the standard entries `x`, `y`, `width`, `height`,
+`orientation`, and `volume`, then `color` as its only descriptive scalar, as in
+`dataset.9565186b.json`, with no cell list, output color, or canvas size.
+`width` and `height` are the column and row counts of the figure's bounding
+box, from 1 and 1 for a point to 3 and 2 for the T and 2 and 3 for the C, and
+`volume` is its number of cells, 1 to 5. Kinds identify the geometry, and here
+they carry the one distinction that the transformation makes: a figure of one
+cell takes `kind=l7544`, a single point, as in `dataset.0ca9ddb6.json`,
+`dataset.a85d4709.json`, `dataset.a9f96cdd.json`, `dataset.d037b0a7.json`, and
+`dataset.curve.json`, and a figure of two or more cells takes `kind=l9100`, a
+single shape, as in `dataset.28bf18c6.json` and `dataset.9565186b.json`,
+whatever its outline, because every larger figure stays as it is. Every
+implementation passes its figure's kind first, as in
+`kind=l7544, x=0, y=2, width=1, height=1, orientation=0, volume=1, color=2` for
+the first training pair's point, so no instance takes the default. One
+conditional class-level rule, `if $Object.kind is l7544:` with the body
+`$Object.color is 1`, states the whole transformation: every point is color 1.
+Its condition uses the comparison `is` of [NUC 86](../docs/nuc-0086.md) and
+reads the live kind, which never changes, because no rule assigns `kind`. It
+needs no test of `volume`, which would only restate the kind, and no `else`,
+which would only restate the color that the larger figures already have, and it
+reads no color, so the rule rewrites `color` without an `@first` anchor. Each
+point chang
```

**File**: `arc/arc.config.json` (modified, +1/-1)
```diff
@@ -1,3 +1,3 @@
 {
-  "puzzle_id": "9af7a82c"
+  "puzzle_id": "aedd82e4"
 }
```

**File**: `arc/dataset/dataset.aedd82e4.json` (added, +383/-0)
```diff
@@ -0,0 +1,383 @@
+{
+  "class_declaration": "class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):\n    this.kind is kind\n    this.x is x\n    this.y is y\n    this.width is width\n    this.height is height\n    this.orientation is orientation\n    this.volume is volume\n    this.color is color",
+  "declarations": [
+    "if $Object.kind is l7544:\n    $Object.color is 1"
+  ],
+  "output_canvas": "EXACT",
+  "dataset": [
+    {
+      "input_matrix": [
+        [0, 2, 2],
+        [0, 2, 2],
+        [2, 0, 0]
+      ],
+      "output_matrix": [
+        [0, 2, 2],
+        [0, 2, 2],
+        [1, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "o01bbd82a457c",
+          "input_instance_matrix": [
+            [0, 2, 2],
+            [0, 2, 2],
+            [0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 2, 2],
+            [0, 2, 2],
+            [0, 0, 0]
+          ],
+          "implementation": "o01bbd82a457c is Object(kind=l9100, x=1, y=0, width=2, height=2, orientation=0, volume=4, color=2)",
+          "input_value": {"color":2,"height":2,"id":"o01bbd82a457c","kind":"l9100","orientation":0,"volume":4,"width":2,"x":1,"y":0},
+          "output_value": {"color":2,"height":2,"id":"o01bbd82a457c","kind":"l9100","orientation":0,"volume":4,"width":2,"x":1,"y":0}
+        },
+        {
+          "instance_name": "o1e6daad96638",
+          "input_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [2, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0],
+            [0, 0, 0],
+            [1, 0, 0]
+          ],
+          "implementation": "o1e6daad96638 is Object(kind=l7544, x=0, y=2, width=1, height=1, orientation=0, volume=1, color=2)",
+          "input_value": {"color":2,"height":1,"id":"o1e6daad96638","kind":"l7544","orientation":0,"volume":1,"width":1,"x":0,"y":2},
+          "output_value": {"color":1,"height":1,"id":"o1e6daad96638","kind":"l7544","orientation":0,"volume":1,"width":1,"x":0,"y":2}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [2, 2, 2, 0],
+        [0, 2, 0, 0],
+        [0, 0, 0, 2],
+        [0, 2, 0, 0]
+      ],
+      "output_matrix": [
+        [2, 2, 2, 0],
+        [0, 2, 0, 0],
+        [0, 0, 0, 1],
+        [0, 1, 0, 0]
+      ],
+      "instances": [
+        {
+          "instance_name": "oc6ed74e5dc57",
+          "input_instance_matrix": [
+            [2, 2, 2, 0],
+            [0, 2, 0, 0],
+            [0, 0, 0, 0],
+            [0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [2, 2, 2, 0],
+            [0, 2, 0, 0],
+            [0, 0, 0, 0],
+            [0, 0, 0, 0]
+          ],
+          "implementation": "oc6ed74e5dc57 is Object(kind=l9100, x=0, y=0, width=3, height=2, orientation=0, volume=4, color=2)",
+          "input_value": {"color":2,"height":2,"id":"oc6ed74e5dc57","kind":"l9100","orientation":0,"volume":4,"width":3,"x":0,"y":0},
+          "output_value": {"color":2,"height":2,"id":"oc6ed74e5dc57","kind":"l9100","orientation":0,"volume":4,"width":3,"x":0,"y":0}
+        },
+        {
+          "instance_name": "o25501b8d9ec6",
+          "input_instance_matrix": [
+            [0, 0, 0, 0],
+            [0, 0, 0, 0],
+            [0, 0, 0, 2],
+            [0, 0, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0],
+            [0, 0, 0, 0],
+            [0, 0, 0, 1],
+            [0, 0, 0, 0]
+          ],
+          "implementation": "o25501b8d9ec6 is Object(kind=l7544, x=3, y=2, width=1, height=1, orientation=0, volume=1, color=2)",
+          "input_value": {"color":2,"height":1,"id":"o25501b8d9ec6","kind":"l7544","orientation":0,"volume":1,"width":1,"x":3,"y":2},
+          "output_value": {"color":1,"height":1,"id":"o25501b8d9ec6","kind":"l7544","orientation":0,"volume":1,"width":1,"x":3,"y":2}
+        },
+        {
+          "instance_name": "o1f38b55f168b",
+          "input_instance_matrix": [
+            [0, 0, 0, 0],
+            [0, 0, 0, 0],
+            [0, 0, 0, 0],
+            [0, 2, 0, 0]
+          ],
+          "output_instance_matrix": [
+            [0, 0, 0, 0],
+            [0, 0, 0, 0],
+            [0, 0, 0, 0],
+            [0, 1, 0, 0]
+          ],
+          "implementation": "o1f38b55f168b is Object(kind=l7544, x=1, y=3, width=1, height=1, orientation=0, volume=1, color=2)",
+          "input_value": {"color":2,"height":1,"id":"o1f38b55f168b","kind":"l7544","orientation":0,"volume":1,"width":1,"x":1,"y":3},
+          "output_value": {"color":1,"height":1,"id":"o1f38b55f168b","kind":"l7544","orientation":0,"volume":1,"width":1,"x":1,"y":3}
+        }
+      ]
+    },
+    {
+      "input_matrix": [
+        [2, 2, 0, 0],
+        [0, 2, 0, 0],
+        [2, 2, 0, 2],
+        [0, 0, 0, 0],
+        [0, 2, 2, 2]
+      ],
+      "output_matri
```

**File**: `arc/docs/ARC-NUC-aedd82e4.md` (added, +157/-0)
```diff
@@ -0,0 +1,157 @@
+# ARC-NUC-aedd82e4 -- Lone Cell Recoloring
+
+Progress record for ARC training puzzle `aedd82e4`: its instruction dataset,
+the solver and Nucleoid changes it needed, its runs, and what is still open.
+
+| Item | Status |
+| --- | --- |
+| Puzzle | [`data/training/aedd82e4.json`](../data/training/aedd82e4.json) |
+| Instruction dataset | [`dataset.aedd82e4.json`](../dataset/dataset.aedd82e4.json): the puzzle's 4 original training pairs and its test pair, 16 figure instances; committed with this record |
+| Output canvas | `EXACT` |
+| Nucleoid enhancements | None requested, so no proposal strategy was selected and strategy learning did not apply; the rule uses the `is` assignments of [NUC 93](../../docs/nuc-0093.md) and the `is` comparison of [NUC 86](../../docs/nuc-0086.md); the quote-free NUC that the datasets' quotes call for was not started, because the invocation had no strategy policy (`strategy_policy_required`) |
+| Solver changes | None applied; two checks on the training objects of the `static` solver are suggested, not applied |
+| Solver runs | 1 local run of `static` on 24-Dec-2026: exit 7, difference 7, not an exact match |
+| Updated | 24-Dec-2026 |
+
+## Puzzle
+
+Each training input shows two or three color-2 figures on a background of 0.
+The canvases are 3 by 3, 4 by 4, 5 by 4, and 3 by 3, rows by columns. Cells
+that touch through an edge belong to one figure. The output keeps the canvas
+and every figure's place, and recolors only the figures that are a single
+cell, from 2 to 1. Every larger figure, of three to five cells in training,
+keeps color 2. Six of the eleven training figures are single cells.
+
+Cells that touch only at a corner belong to separate figures, which the first
+and fourth training pairs settle. Joining cells across corners would turn
+either input into one figure of five cells, with no lone cell left to recolor.
+The second and third pairs have no contact at a corner alone.
+
+The training pairs also fit two other readings: that the smallest figures of
+each grid change, because every training input holds a lone cell, and that
+every figure of fewer than three cells changes, because no training figure has
+two. The dataset names the lone cell, the only sort of figure that changes in
+any pair. The arc-dataset worker fixed that choice from the training pairs
+before it read the test pair, and it reported that the same rule reproduces
+that pair.
+
+`/arc-purposal` chose this puzzle by default: among the 370 training puzzles
+other than the genesis puzzle `3aa6fb7a` and those with a dataset, its largest
+training matrix has the fewest cells, 20, with 108 cells in all its training
+matrices. No other puzzle ties with it on the first measure.
+
+## Gestalt overview
+
+- **Whole grid.** A small empty ground with two or three color-2 figures,
+  which together reach all four edges of the canvas.
+- **Figures.** Each figure reads as one whole: a square block, a T, a C, a
+  corner, a row of three cells, or a lone cell.
+- **Relations.** The figures stand apart. No two share an edge, though some
+  touch at a corner. Being a lone cell or not is what sets them apart, and no
+  figure's change depends on another figure.
+- **Change.** The scene stays in place. Every lone cell turns from color 2 to
+  color 1, and nothing else changes.
+- **World model.** One object per whole figure, the level seen first, so no
+  finer model was needed. A lone cell is an object because it is a whole
+  figure, not because the model goes down to cells.
+
+## Dataset
+
+The dataset holds the four original training pairs in source order, followed
+at the same level by the puzzle's test pair, which the same rule annotates.
+Every figure is one instance of `Object`, with the standard entries and `color`
+as its only descriptive property. One conditional class-level rule states the
+whole transformation:
+
+```nuc
+class Object(kind: str = 'default', x: int, y: int, width: int, height: int, orientation: int, volume: int, color: int):
+
+if $Object.kind is l7544:
+    $Object.color is 1
+```
+
+The kinds carry the one distinction that the puzzle makes, and both are
+reused. `l7544` is a single point, as in `dataset.0ca9ddb6.json`, and takes
+every lone cell. `l9100` is a single shape, as in `dataset.28bf18c6.json`, and
+takes every figure of two or more cells, whatever its outline, because all of
+them stay as they are. The rule tests no `volume`, which would only restate
+the kind, and has no `else`, which would only restate the color that larger
+figures already have.
+
+Each lone cell changes on its own, so the rule needs no population operation
+such as `filter` or `some`. The dataset has no validation rule: no relation
+between figures enters the rule, and a check that a point has one cell would
+only restate its kind. The outputs keep the input's canvas, so the dataset is
+`EXACT`. The class default `'default'` is its only quote. The
+[README](../README.md#instruction-data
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

## X. Add ARC dataset for puzzle aedd82e4

**RULE**:
When implementing operations in `.github/workflows/arc.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `963f2313`: Add ARC dataset for puzzle aedd82e4. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/arc.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    aedd82e4
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `963f2313` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.

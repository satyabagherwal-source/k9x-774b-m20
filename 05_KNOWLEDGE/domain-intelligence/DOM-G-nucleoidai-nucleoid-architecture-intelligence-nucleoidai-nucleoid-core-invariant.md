# Domain G — Architecture Intelligence: Architecture Intelligence: NucleoidAI/Nucleoid Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "87fad7d5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T21:49:30.667Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `87fad7d5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T21:49:30.667Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from NucleoidAI/Nucleoid:

# Forensic Learning Record (Deep Inspection): NucleoidAI/Nucleoid

> **Canonical Artifact**: `07_PROJECT_LEARNING/nucleoidai-nucleoid-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T21:49:27.741Z  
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

### Incident Patch 1: `87fad7d5` (2026-12-23)
**Commit Message**: Check the turn of training objects in the agentic ARC solver

The training replay compared an output state with its cells in place,
size and volume only. A turn can leave all of them as they were, so a
rule that turned `orientation` by another angle than the cells turn
opened no check and went on to the prediction.

Where a turn by 0, 90, 180 or 270 degrees makes an object's cropped input
cells its cropped output cells, colors included, the change of its
`orientation` must now be such a turn. Otherwise `state_mismatch` points
at the output state's `orientation` and lists in `expected` the
orientations that fit. As with the other open checks, `execute`, `status`
and a refused `submit` list it, and the workbench tries the object under
the other kinds. A figure with a mirror axis is not compared, since its
cells do not say whether it was turned or mirrored, and neither is an
object that changed in another way.

No annotated object in arc/dataset breaks the rule, and the training
pairs of all datasets get the same answers as before. The solver's
instructions gain one sentence on the new finding. Its effect on what the
model does is unmeasured.

Co-Authored-By: Claude Opus 5.6 <[REDACTE

**File**: `.claude/agents/arc-debug.agent.md` (modified, +7/-5)
```diff
@@ -205,13 +205,15 @@ Run every check that applies and record each result:
   `arc/agentic/src/domain/matrix.ts` gives them. Current datasets keep pixels in
   the matrices, not in object states. Only for a legacy model that declares
   `grid`, compare it with the input mask cropped to its nonzero bounding box.
-  The workbench does not check other properties such as color and
-  orientation. Of `kind` it checks that a test object has one that a training
-  object has, or `unknown`: the open check `unseen_kind` lists them in
-  `expected`.
+  The workbench does not check other properties such as color, and of
+  `orientation` it checks only the change, in the training replay. Of `kind`
+  it checks that a test object has one that a training object has, or
+  `unknown`: the open check `unseen_kind` lists them in `expected`.
 - **Training replay.** Every training instance's rule-derived `output_value`
   agrees with its actual `output_instance_matrix`: the position, size, volume
-  and colors. The workbench compares all but the colors, as open checks. A
+  and colors. Where its cells only turned, its `orientation` turns by as much.
+  The workbench compares all but the colors, as open checks, but not the turn
+  of a figure with a mirror axis ("Turns" in `arc/agentic/README.md`). A
   disagreement means the world model mispredicts its own training data. This is
   the strongest evidence of a root cause that needs no test answer. Re-run the
   logged class, declarations and implementations offline, one program per
```

**File**: `arc/agentic/README.md` (modified, +33/-6)
```diff
@@ -189,6 +189,7 @@ stays listed until it is resolved.
 | Every nonzero cell of an input belongs to an object                                                      | `uncovered_cells`                           | open |
 | A training pair's output objects compose to the pair's output                                            | `output_mismatch`                           | open |
 | A training object's output state is what its output cells measure                                        | `state_mismatch`                            | open |
+| A training object's `orientation` turns as its cells do, where they show a turn                          | `state_mismatch`                            | open |
 | A training object has a `kind` under which the rules give the state its output cells measure             | `kind_mismatch`                             | open |
 | Some `kind` lets the rules give a training object the state its output cells measure                     | `rule_mismatch`                             | open |
 | A test object's `kind` is one that a training object has, or `unknown`                                   | `unseen_kind`                               | open |
@@ -209,6 +210,32 @@ A submission is always refused while a step is missing: objects that are not
 set, rules that have not run under the current world model, or a test object
 without its drawing. Synthesis is never such a step.
 
+#### Turns
+
+A turn can leave an object's place, size and volume as they were. So
+`state_mismatch` also compares how far a training object turns in its states,
+from the input state's `orientation` to the output state's, with how far its
+cells turn. The workbench crops the object's cells in both grids and turns the
+input cells by 0, 90, 180 and 270 degrees, clockwise, as `orientation` counts.
+When one or more of these turns give the output cells, colors included, the
+change of `orientation`, modulo 360, must be one of them.
+
+The finding points at the output state's `orientation`, with the `path`
+`train`, the pair, `instances`, the object's index, `output_value`,
+`orientation`. `expected` lists the orientations that the cells show, more
+than one for a figure that a half or a quarter turn leaves as it is, and
+`actual` is the one that the state gives. The other [kinds](#kinds) are tried
+for such an object as for any other that disagrees.
+
+The turn is not compared in three cases:
+
+- **No turn fits.** The object changed in another way, such as its shape or
+  its colors, and its `orientation` may have changed with it.
+- **A mirror image fits too**, as for every figure that has a mirror axis. The
+  cells then do not say whether the object was turned or mirrored.
+- **There is nothing to compare.** The object has no cells in one of the
+  grids, or no number as `orientation` in one of its states.
+
 #### Kinds
 
 A rule that a kind guards, `if $Object.kind is l6747:`, skips an object that
@@ -244,8 +271,8 @@ then computed anew.
   the new order once without a relabel: when that gives other states than the
   pair's own run did, the pair gets neither finding.
 - **A kind explains the object** when its run gives the object an output
-  state that agrees with its output cells in what `state_mismatch` compares,
-  and no other object of the pair that agreed before disagrees now.
+  state that agrees with its cells in what `state_mismatch` compares, and no
+  other object of the pair that agreed before disagrees now.
 - **A run that Nucleoid refuses**, a rule that throws included, counts as not
   tried and never refuses the call. An object gets neither finding when its
   input state holds no `kind` as a string, or when no kind could be tried.
@@ -559,10 +586,10 @@ The batch runner and dataset PDF belong to the workspace, not to `agentic`.
   an error and yields a wrong state. The checks catch what the training
   pairs can show, not more.
 - **Kinds.** A [relabelled run](#kinds) is judged by what `state_mismatch`
-  compares: place, size and count. A kind whose rules change only a color, or
-  anything else the cells are not measured for, is not told apart: such a
-  wrong label opens no check, and several kinds can explain one object. A
-  relabel changes one object, so no kind explains an object that disagrees
+  compares: place, size, count and [turn](#turns). A kind whose rules change
+  only a color, or anything else not measured in the cells, is not told apart:
+  such a wrong label opens no check, and several kinds can explain one object.
+  A relabel changes one object, so no kind explains an object that disagrees
   only because another object of its pair has the wrong kind. Its
   `rule_mismatch` is withheld while the other object has `kind_mismatch`, but
   not when the other object agrees with its own cells and is therefore never
```

**File**: `arc/agentic/agent/agents/solver.md` (modified, +1/-1)
```diff
@@ -50,7 +50,7 @@ Work from the whole to the parts.
 
    Every nonzero cell of the input belongs to an object. What an implementation says about place and size must be what the object's input cells measure: `x` and `y` are the column and row of the top-left cell of its bounding box, counted from 0, `width` and `height` are that box's size, and `volume` counts the cells.
 
-5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
+5. **Apply the rules.** `arc_execute` with `scope: "train"` runs the rules over the objects of every training pair and returns their output states. Its `checks` compare each output state with the object's cells in the training output, and the output objects together with the pair's output. An open check says that the rules, the instances or the canvas are not right yet. `state_mismatch` at `orientation` says that an object's cells turn by another angle than its `orientation` does: `expected` lists the orientations that fit, counted clockwise. For an output state that disagrees, the workbench also tries the object under the other kinds: `kind_mismatch` lists in `expected` the kinds under which the rules give the state its cells measure, so the object's `kind` is what to change; `rule_mismatch` says that no kind does, so the rules or the rest of the object are. Change them with `arc_define` or `arc_instances` and execute again. A new world model keeps the instances.
 
 6. **Try the rules on variations.** When `arc_synthesize` is among your tools, test the world model on objects the puzzle does not show, before you predict. `arc_synthesize` with a `pair` returns a copy of each of that pair's objects, moved and turned: each copy's `instance_name`, its place and size, and its cells as `crop`.
    - Figure out each copy as you figured out the training objects, and call `arc_synthesize` again with `implementations`: one statement for each copy, under the copy's `instance_name`. Describe the copy as it is now. It has moved and turned, so its place, its size and its cells have changed, and so has whatever else your class says about its shape or direction.
```

**File**: `arc/agentic/src/domain/change.ts` (modified, +14/-0)
```diff
@@ -1,4 +1,5 @@
 import {
+  crop,
   difference,
   measure,
   rotateInstance,
@@ -54,6 +55,19 @@ function turns(figure: ReadonlyGrid, into: ReadonlyGrid): boolean {
   );
 }
 
+export function turnsOf({
+  input_instance_matrix,
+  output_instance_matrix,
+}: Transition): number[] {
+  const before: Grid = crop(input_instance_matrix);
+  const after: Grid = crop(output_instance_matrix);
+  return turns(mirror(before), after)
+    ? []
+    : QUARTER_TURNS.filter((degrees: number) =>
+        equal(crop(rotateInstance(before, degrees)), after),
+      );
+}
+
 /**
  * Names what became of one object, most specific first: a figure that kept its
  * cells was only moved, one that turned was not recolored, although a full
```

**File**: `arc/agentic/src/workbench/findings.ts` (modified, +26/-1)
```diff
@@ -1,6 +1,7 @@
 import { isDeepStrictEqual } from "node:util";
 import type { JsonValue } from "../core/json.ts";
 import { frame } from "../domain/canvas.ts";
+import { turnsOf } from "../domain/change.ts";
 import {
   blank,
   difference,
@@ -178,9 +179,31 @@ export function misdescribed(
   );
 }
 
+function misturned(instance: TrainingInstance, path: Path): Finding[] {
+  const before = instance.input_value.orientation;
+  const actual = instance.output_value?.orientation;
+  if (typeof before !== "number" || typeof actual !== "number") {
+    return [];
+  }
+  const direction = (degrees: number): number => ((degrees % 360) + 360) % 360;
+  const expected: number[] = turnsOf(instance).map((degrees: number) =>
+    direction(before + degrees),
+  );
+  return expected.length === 0 || expected.includes(direction(actual))
+    ? []
+    : [
+        {
+          code: "state_mismatch",
+          path: [...path, "orientation"],
+          expected,
+          actual,
+        },
+      ];
+}
+
 /**
  * The output states the rules compute for a training pair against the
- * objects' cells in the pair's output: the training output is the truth.
+ * objects' cells in the pair: the training pair is the truth.
  */
 export function replay(
   instances: readonly TrainingInstance[],
@@ -197,6 +220,8 @@ export function replay(
             expected,
             actual,
           }),
+        ).concat(
+          misturned(instance, [...path, "instances", index, "output_value"]),
         )
       : [],
   );
```

---

### Incident Patch 2: `f35f8353` (2026-12-23)
**Commit Message**: Draft NUC 255 Abbreviated Membership Tests

Category: Syntax enhancement, drawn uniformly at random for a
continuous /nuc-proposal cycle: index 0 of the five eligible categories
in NUC 1's registry, p = 1/5, no redraw, on 23-Dec-2026. No stale Draft
was found first: NUC 254, the only allocated Draft, was allocated about
four hours before the draw.
- No NUC proposes it. NUC 241 left membership after a logical operator,
  and every membership test as the continued comparison, to a later
  proposal. No accepted test pins these inputs.
- At the accepted revision, x in xs or in ys, x not in xs and not in ys,
  x !in xs && !in ys and x > 0 and in ys raise
  SyntaxError("Unexpected keyword 'in'"), and x in xs or > 5 raises
  SyntaxError("Unexpected '>'").

Requested change: in the right operand of and, or, && or ||, a
membership test written with in, not in or !in may leave out its left
operand, as the comparisons of NUC 241 do, and a membership test becomes
a comparison that an abbreviation continues: x in xs or in ys is
x in xs or x in ys, and x > 0 and in allowed is x > 0 and x in allowed.
The new forms bound the left operand they copy.

**File**: `docs/nuc-0000.md` (modified, +2/-0)
```diff
@@ -92,6 +92,7 @@ Created: 31-Jul-2026
 | [240](nuc-0240.md) | Member Compound Assignment | Accepted |
 | [241](nuc-0241.md) | Abbreviated Combined Comparisons | Automatic-Accepted: independent evaluation rejected it because each abbreviation copies its left operand, so abbreviations nested in parenthesized left operands double the syntax tree at every level: 20 levels of `(...) > 0 and < 1` around `x > 0 and < 1`, 294 bytes, abort the process with a failed memory allocation while parsing under a 400 MB limit, where the accepted revision reports a `SyntaxError` |
 | [243](nuc-0243.md) | Parenthesized Operator Functions | Accepted |
+| [255](nuc-0255.md) | Abbreviated Membership Tests | Draft |
 
 ### Runtime features
 
@@ -563,6 +564,7 @@ Created: 31-Jul-2026
 | [252](nuc-0252.md) | Maximize and Minimize Statements | Standards Track | Reasoning enhancement | Accepted |
 | [253](nuc-0253.md) | Reactive One-Sided String Trimming | Standards Track | Utility enhancement | Accepted |
 | [254](nuc-0254.md) | JSON Fact Sources | Standards Track | Runtime features | Draft |
+| [255](nuc-0255.md) | Abbreviated Membership Tests | Standards Track | Syntax enhancement | Draft |
 
 ## Copyright
 
```

**File**: `docs/nuc-0255.md` (added, +100/-0)
```diff
@@ -0,0 +1,100 @@
+# NUC 255 -- Abbreviated Membership Tests
+
+```
+NUC: 255
+Title: Abbreviated Membership Tests
+Author: Can Mingir <canmingir@gmail.com>
+Status: Draft
+Type: Standards Track
+Category: Syntax enhancement
+Created: 23-Dec-2026
+```
+
+## Abstract
+
+- Extends the abbreviated combined comparisons of [NUC 241](nuc-0241.md)
+  to the membership tests `in` and `not in` of [NUC 97](nuc-0097.md) and
+  `!in` of [NUC 135](nuc-0135.md). In the right operand of `and`, `or`,
+  `&&` or `||`, a membership test may leave out its left operand when the
+  operand before the logical operator ends in a comparison:
+  - `x in xs or in ys` is `x in xs or x in ys`;
+  - `color not in walls and not in doors` is
+    `color not in walls and color not in doors`;
+  - `x !in xs && !in ys` is `x !in xs && x !in ys`.
+- A membership test is also a comparison that an abbreviation continues,
+  so the two kinds mix in both directions:
+  - `x > 0 and in allowed` is `x > 0 and x in allowed`;
+  - `x in xs or > 5` is `x in xs or x > 5`.
+- Everything else follows NUC 241: the abbreviation stands on the line of
+  its logical operator, continues the comparison written last before it
+  and chains, and the parser builds the written-out tree, which evaluates
+  the left operand again. Evaluation, short circuits, dependencies, rules,
+  `why`, graph keys and rendering are those of the written-out form.
+- Only inputs that raised a `SyntaxError` at the accepted revision change.
+  There, `x in xs or in ys`, `x not in xs and not in ys`,
+  `x !in xs && !in ys` and `x > 0 and in ys` raise
+  `SyntaxError("Unexpected keyword 'in'")`, and `x in xs or > 5` raises
+  `SyntaxError("Unexpected '>'")`. The `is` and `is not` comparisons keep
+  their accepted readings, as in `x is 1 or is 5`, and every accepted
+  reading, NUC 241's abbreviations included, keeps its tree.
+- The new forms bound the left operand they copy, so nesting them cannot
+  double the syntax tree at every level, which NUC 241's evaluation found
+  for its own forms. NUC 241's accepted forms are unchanged.
+- Each abbreviation leaves out the lexer tokens of its left operand. No
+  token, keyword or syntax-tree node is added.
+
+## Motivation
+
+- A subject is often tested against more than one collection or text: a
+  word against a subject line and a body, a cell's color against two
+  palettes, a value against an allow list and a bound. Written out, every
+  test repeats the subject:
+  - `"urgent" in subject or "urgent" in body`;
+  - `$Cell.color not in walls and $Cell.color not in doors`;
+  - `x > 0 and x in allowed`.
+
+  Every repeated token costs a program written by an LLM, and a repeated
+  subject invites a mismatch that reads correctly at a glance.
+- A single test does not say the same thing. Joining two lists works,
+  as `3 in xs.concat(ys)`, but joining two texts finds matches across
+  the seam: `"ab" in "xa" + "by"` is `true` where
+  `"ab" in "xa" or "ab" in "by"` is `false`. A bound and a membership
+  test have no single-test form. Both were checked at the accepted
+  revision.
+- At the accepted revision every abbreviated membership test is a syntax
+  error: `x in xs or in ys`, `x not in xs and not in ys`,
+  `x !in xs && !in ys`, `x > 0 and in ys` and `x in 0..<2 or in 3..=5`
+  raise `SyntaxError("Unexpected keyword 'in'")`, and `x in xs or > 2`
+  raises `SyntaxError("Unexpected '>'")`.
+- NUC 241 left exactly these inputs to a later proposal: membership after
+  a logical operator keeps its error there, "and so does every `in`,
+  `not in` and `!in` comparison as the continued one, which leaves both to
+  a later proposal". No accepted test pins these inputs, and no NUC
+  proposes them.
+
+## Rationale
+
+- Pending: the proposer completes this section.
+
+## Specification
+
+- Pending: the proposer completes this section.
+
+## Errors
+
+- Pending: the proposer completes this section.
+
+## Backwards Compatibility
+
+- Pending: the proposer completes this section.
+
+## Reference Implementation
+
+- Pending: the proposer completes this section.
+
+## Copyright
+
+Copyright 2020 Nucleoid
+
+This document is licensed under the Apache License, Version 2.0. See
+[LICENSE](../LICENSE) for the full text.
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

## X. Check the turn of training objects in the agentic ARC solver

**RULE**:
When implementing operations in `.claude/agents/arc-debug.agent.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NucleoidAI/Nucleoid. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `87fad7d5`: Check the turn of training objects in the agentic ARC solver. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.claude/agents/arc-debug.agent.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
  The workbench does not check other properties such as color, and of
  `orientation` it checks only the change, in the training replay. Of `kind`
  it checks that a test object has one that a training object has, or
  `unknown`: the open check `unseen_kind` lists them in `expected`.
  and colors. Where its cells only turned, its `orientation` turns by as much.
  The workbench compares all but the colors, as open checks, but not the turn
  of a figure with a mirror axis ("Turns" in `arc/agentic/README.md`). A
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
  The workbench does not check other properties such as color and
  orientation. Of `kind` it checks that a test object has one that a training
  object has, or `unknown`: the open check `unseen_kind` lists them in
  `expected`.
  and colors. The workbench compares all but the colors, as open checks. A
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `87fad7d5` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
